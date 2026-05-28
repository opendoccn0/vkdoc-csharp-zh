## P/Invoke 与 ILAsm 概述

原始（非托管）`sscanf` 的可选参数应指向你希望在解析缓冲区字符串时填充的项（变量）的指针。这些指针的数量和基本类型根据格式规范字符串（`sscanf` 的第二个参数）定义。在此例中，给定格式规范字符串 `"%d"`，`sscanf` 将期望一个类型为 `int*` 的可选参数。当你调用 `sscanf` 的托管 thunk 时，你提供类型为 `int32*` 的可选参数，仅当你处理的是非 32 位 Intel 平台（例如 AMD 或 Intel 64 位平台）时，才可能需要封送到本机整数指针。

实现标志 `preservesig` 表示该方法的返回值需要保留。在 CLR 1.0、1.1 和 2.0 版本中，对于 `P/Invoke` 方法不需要此实现标志，因为只有 COM 方法会经历签名更改（详见第 18 章）。然而在 4.0 版本中，签名更改不知何故也扩展到了 `P/Invoke` 方法。

`P/Invoke` 机制非常有用，因为它使你能完全访问丰富且大量的本机库和平台 API。但不要高估 `P/Invoke` 的普适性。不同平台往往有不同的 API，因此过度使用 `P/Invoke` 很容易限制应用程序的可移植性。最好坚持使用 .NET Framework 类库，并宽慰地认为，到现在你已经能大致猜到该类库底层的实现。

现在我已经展示完源代码，请在 Apress 网站上找到示例文件 `Simple.il`，将其复制到你的工作目录，使用控制台命令 `ilasm simple` 编译（假设你已经安装了 .NET Framework 和平台软件开发工具包 [SDK]），然后尝试运行生成的 `Simple.exe`。

### 类的前向声明

本节仅适用于早期版本（1.0 和 1.1）的 `ILASM`，但我仍认为这是有用的信息。考虑到这些版本 .NET Framework 的安装基数，你很有可能会多次遇到旧版 `ILASM`。

如果你安装了旧版本的 .NET Framework，可以对示例代码做一个小实验。用任意文本编辑器打开源文件 `Simple.il`，将值类型 `CharArray8` 的声明移动到字段 `Format` 的声明之前，像这样修改：

```
{
    ...
}// End of namespace
.class public explicit CharArray8
              extends[mscorlib]System.ValueType { .size8  }
.field public static valuetype CharArray8 Format at FormatData
```

一切看起来似乎正常。但当你尝试重新编译该文件时，`ILAsm` 编译失败，并显示错误消息 `Unresolved MemberRef 'Format'`。

现在再次修改源文件，这次将值类型 `CharArray8` 的声明移动到命名空间 `Odd.or` 的声明之前：

```
.class public explicit CharArray8
              extends[mscorlib]System.ValueType { . size8  }
.namespace Odd.or {
    .class public auto ansi Even extends[mscorlib]System.Object {
        .field public static int32val
        .method public static void check( ) cil managed{
            ...
            ldsflda valuetype CharArray8 Format
            ...
        }// End of method
    }// End of class
}// End of namespace
.field public static valuetype CharArray8 Format at FormatData
```

现在保存源代码并尝试重新编译，一切恢复正常。这是怎么回事？

第一次修改后，当方法 `check` 中的 `ldsflda` 指令引用字段 `Format` 时，值类型 `CharArray8` 尚未声明，因此为其发出了相应的 `TypeRef`，而字段引用的签名将 `TypeRef` 作为其类型。

随后声明了值类型 `CharArray8`，并创建了新的 `TypeDef`。之后，当字段 `Format` 实际声明时，其类型被识别为本地声明的值类型，字段定义的签名将 `TypeDef` 作为其类型。但是，此模块中任何地方都没有声明名为 `Format` 且类型为 `TypeRef` 的字段。因此，你遇到了引用到定义的解析失败。

（此时很容易批评 `ILAsm` 编译器缺乏在实用层面上匹配签名的能力——即通过类型分析并按完整名称和解析范围将 `TypeRef` 与 `TypeDef` 匹配。不过，请耐心一点。）

第二次修改源代码后，值类型 `CharArray8` 被首先声明，这样无论在哪里引用它，都会将其作为 `TypeDef` 来引用。这是一个相当明显的解决方案。

当考虑两个类，它们的成员互相使用对方的类作为类型时，这个解决方案就不再那么明显了。哪个类应该先声明？实际上，两个都需要。

在“类声明”一节中，我提到了类修正技术，该技术基于 `ILAsm` 允许你重新打开类作用域以声明更多的类属性和成员。解决声明/引用问题的通用方法是首先为所有类指定空作用域的类定义。之后，你可以将所有类的完整定义（包括其属性和成员）作为修正来指定。“第一波”类声明应包含所有类标志、`extends` 子句和 `implements` 子句，并且应包含所有嵌套类（同样为空作用域）。所有成员声明应留待后续处理。

这种类前向声明技术可以防止声明/引用错误，并且作为副作用，可以减少元数据的大小，因为无需为本地定义的类发出冗余的 `TypeRef`。

（而对于之前对 `ILAsm` 编译器的批评，答案在于：只要你使用类前向声明，编译器就会以尽可能快的方式执行签名匹配，而不需要更复杂和更慢的方法。）

`ILAsm` 编译器的 2.0 版本已不再需要类前向声明。

### 总结

本章简要介绍了公共语言运行时和 `ILAsm` 最重要的特性。你现在（大致）了解了运行时如何运作，如何用 `ILAsm` 编写程序，以及如何定义基本组件（类、字段和方法）。你了解了托管代码如何与非托管（本机）代码互操作，以及公共语言运行时为促进这种互操作所做的工作。

在下一章中，你将继续使用简单的 OddOrEven 示例，学习运行时和 `ILAsm` 的一些高级特性。