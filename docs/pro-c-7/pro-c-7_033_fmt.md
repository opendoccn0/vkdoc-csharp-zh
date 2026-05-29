# CIL 概述

虽然确实很少有程序员会选择直接用 `CIL` 构建整个 `.NET` 应用程序（如果有的话！），但 `CIL` 仍然是一个极其有趣的知识领域。简单来说，你对 `CIL` 语法理解得越深，就越能进入高级 `.NET` 开发的领域。通过一些具体示例，掌握 `CIL` 的人能够做到以下几点：

- 反编译现有的 `.NET` 程序集，编辑 `CIL` 代码，并将更新后的代码库重新编译为修改过的 `.NET` 二进制文件。例如，在某些场景下，你可能需要修改 `CIL` 以便与某些高级 COM 功能进行互操作。
- 使用 `System.Reflection.Emit` 命名空间构建动态程序集。此 API 允许你生成内存中的 `.NET` 程序集，并可选择将其持久化到磁盘。对于需要即时生成程序集的工具开发者来说，这是一项有用的技术。
- 理解高级托管语言不支持但 `CIL` 层面确实存在的 `CTS` 的某些方面。可以肯定的是，`CIL` 是唯一允许你访问 `CTS` 所有方面的 `.NET` 语言。例如，使用原始 `CIL`，你可以定义全局级别的成员和字段（这在 `C#` 中是不允许的）。

再次强调，需要明确的是，如果你选择不关心 `CIL` 代码的细节，你仍然完全可以掌握 `C#` 和 `.NET` 基类库。在许多方面，了解 `CIL` 类似于 `C`（和 `C++`）程序员理解汇编语言。那些了解底层“粘合剂”来龙去脉的人，能够为手头的任务创建相当高级的解决方案，并对底层编程（和运行时）环境有更深入的理解。所以，如果你准备好迎接挑战，让我们开始研究 `CIL` 的细节吧。

> **注意**
> 请理解，本章并非旨在全面介绍 `CIL` 的语法和语义。如果你需要完整地研究这个主题，我建议从 ECMA 国际网站 ([www.ecma-international.org](http://www.ecma-international.org)) 下载官方的 ECMA 规范 (`ecma-335.pdf`)。

## 检查 CIL 指令、特性和操作码

当你开始研究诸如 `CIL` 之类的底层语言时，你肯定会为熟悉的概念找到新的（而且常常听起来令人生畏的）名称。例如，在本文的这一点上，如果向你展示以下一组项目：

```
{new, public, this, base, get, set, explicit, unsafe, enum, operator, partial}
```

你肯定会理解它们是 `C#` 语言的关键字（这是正确的）。然而，如果你更仔细地观察这组项目的成员，你可能会发现，虽然每个项目确实是 `C#` 关键字，但它们具有截然不同的语义。例如，`enum` 关键字定义了一个派生自 `System.Enum` 的类型，而 `this` 和 `base` 关键字分别允许你引用当前对象或对象的父类。`unsafe` 关键字用于建立一段不能由 `CLR` 直接监视的代码块，而 `operator` 关键字允许你构建一个隐藏的（特殊命名的）方法，当应用特定的 `C#` 运算符（例如加号）时会调用该方法。

与 `C#` 这样的高级语言形成鲜明对比的是，`CIL` 并不仅仅定义一组通用的关键字本身。相反，`CIL` 编译器理解的标记集根据语义被细分为以下三大类：

- `CIL` 指令
- `CIL` 特性
- `CIL` 操作码

每一类 `CIL` 标记都使用特定的语法表示，并且这些标记组合起来构建一个有效的 `.NET` 程序集。

### CIL 指令的作用

首先，有一组众所周知的 `CIL` 标记用于描述 `.NET` 程序集的整体结构。这些标记被称为 `指令`。`CIL` 指令用于告知 `CIL` 编译器如何定义将填充程序集的命名空间、类型和成员。

指令在语法上使用单个点 (`.`) 前缀表示（例如，`.namespace`、`.class`、`.publickeytoken`、`.method`、`.assembly` 等）。因此，如果你的 `*.il` 文件（包含 `CIL` 代码的文件的常规扩展名）包含一个 `.namespace` 指令和三个 `.class` 指令，`CIL` 编译器将生成一个定义单个 `.NET` 命名空间（包含三个 `.NET` 类类型）的程序集。

### CIL 特性的作用

在许多情况下，`CIL` 指令本身不足以完全描述给定 `.NET` 类型或类型成员的定义。鉴于此，许多 `CIL` 指令可以通过各种 `CIL` 特性进一步指定，以限定应如何处理该指令。例如，`.class` 指令可以用 `public` 特性（以建立类型可见性）、`extends` 特性（以显式指定类型的基类）和 `implements` 特性（以列出该类型支持的接口集）来修饰。

> **注意**
> 不要将 `.NET` 特性（见第 15 章）与 `CIL` 特性混淆，这是两个截然不同的概念。

### CIL 操作码的作用

一旦使用各种指令和相关特性在 `CIL` 层面定义了 `.NET` 程序集、命名空间和类型集，最后剩下的任务就是提供类型的实现逻辑。这是 `操作码` 的工作。遵循其他底层语言的传统，许多 `CIL` 操作码往往晦涩难懂，并且对于我们这些凡人来说完全无法发音。例如，如果你需要将一个 `string` 变量加载到内存中，你不会使用一个友好的名为 `LoadString` 的操作码，而是使用 `ldstr`。

现在，公平地说，一些 `CIL` 操作码确实与它们对应的 `C#` 操作码很自然地对应（例如，`box`、`unbox`、`throw` 和 `sizeof`）。正如你将看到的，`CIL` 的操作码总是在成员实现的作用域内使用，并且与 `CIL` 指令不同，它们从不以点前缀编写。

### CIL 操作码与 CIL 助记符的区别

正如刚才解释的，像 `ldstr` 这样的操作码用于实现给定类型的成员。然而，实际上，像 `ldstr` 这样的标记是实际二进制 `CIL` 操作码的 `CIL` 助记符。为了澄清这种区别，假设你在 `C#` 中编写了以下方法：

```
static int Add(int x, int y)
{
    return x + y;
}
```

两个数相加的操作使用 `CIL` 操作码 `0X58` 表示。类似地，两个数相减的操作使用操作码 `0X59` 表示，而在托管堆上分配新对象的操作使用 `0X73` 操作码实现。鉴于这一事实，需要理解的是，由 `JIT` 编译器处理的“`CIL` 代码”实际上只不过是一堆二进制数据。

值得庆幸的是，对于 `CIL` 的每个二进制操作码，都有一个对应的 `助记符`。例如，可以使用 `add` 助记符而不是 `0X58`，使用 `sub` 而不是 `0X59`，使用 `newobj` 而不是 `0X73`。鉴于这种操作码/助记符的区别，要意识到像 `ildasm.exe` 这样的 `CIL` 反编译器会将程序集的二进制操作码翻译成它们对应的 `CIL` 助记符。例如，以下是 `ildasm.exe` 为之前的 `C#` `Add()` 方法呈现的 `CIL`（你的确切输出可能因你的 `.NET` 版本而异）：

```
.method private hidebysig static int32 Add(int32 x,
int32 y) cil managed
{
    // Code size 9 (0x9)
    .maxstack 2
    .locals init ([0] int32 CS$1$0000)
    IL_0000: nop
    IL_0001: ldarg.0
    IL_0002: ldarg.1
    IL_0003: add
    IL_0004: stloc.0
    IL_0005: br.s IL_0007
    IL_0007: ldloc.0
    IL_0008: ret
}
```

## CIL 操作码与基于栈的处理

除非你在构建某些极其底层的 .NET 软件（例如自定义托管编译器），否则你永远无需关心 CIL 的字面数值二进制操作码。在实际应用中，当 .NET 程序员谈论“CIL 操作码”时，他们指的是友好的字符串助记符集合（正如我在本文及本章剩余部分所做的那样），而非底层的数值。

### 压栈与弹栈：CIL 的栈式本质

高级 .NET 语言（如 C#）会尽可能隐藏底层的 CIL 细节。.NET 开发中一个特别隐蔽的方面是：CIL 是一种基于栈的编程语言。回顾对集合命名空间的探讨（见第 9 章），`Stack<T>` 类可用于将值压入栈中，以及弹出栈顶值以供使用。当然，CIL 开发者不会使用 `Stack<T>` 类型的对象来加载和卸载待求值的值；然而，同样的压栈与弹栈思维模式仍然适用。

从形式上讲，用于保存一组待求值值的实体被称为 `虚拟执行栈`。如你所见，CIL 提供了许多用于将值压入栈的操作码；此过程称为 `加载`。同样，CIL 还定义了许多额外的操作码，这些操作码通过称为 `存储` 的过程，将栈顶值转移到内存中（例如局部变量）。

在 CIL 的世界中，无法直接访问数据点，包括局部定义的变量、传入的方法参数或类型的字段数据。相反，你必须显式地将项加载到栈上，然后才能将其弹出以供后续使用（请牢记这一点，因为它将有助于解释为什么某段 CIL 代码看起来可能有些冗余）。

**注意**

请记住，CIL 并非直接执行，而是按需编译。在 CIL 代码编译过程中，许多此类实现冗余会被优化掉。此外，如果你为当前项目启用了代码优化选项（使用 Visual Studio 项目属性窗口的“生成”选项卡），编译器也会移除各种 CIL 冗余。

为了理解 CIL 如何利用基于栈的处理模型，考虑一个简单的 C# 方法 `PrintMessage()`，它不接受参数并返回 `void`。在该方法的实现中，你只需将一个局部字符串变量的值打印到标准输出流，如下所示：

```
public void PrintMessage()
{
    string myMessage = "Hello.";
    Console.WriteLine(myMessage);
}
```

如果你检查 C# 编译器如何将此方法翻译成 CIL，首先会发现 `PrintMessage()` 方法使用 `.locals` 指令为局部变量定义了一个存储槽。然后，使用 `ldstr`（加载字符串）和 `stloc.0` 操作码（可理解为“将当前值存储在存储槽 0 的局部变量中”）将局部字符串加载并存储到该局部变量中。

接着，使用 `ldloc.0`（“加载索引 0 处的局部参数”）操作码将该值（同样位于索引 0）加载到内存中，供 `System.Console.WriteLine()` 方法调用使用（使用 `call` 操作码指定）。最后，函数通过 `ret` 操作码返回。以下是 `PrintMessage()` 方法的（带注释的）CIL 代码（为简洁起见，我已从列表中移除了 `nop` 操作码）：

```
.method public hidebysig instance void PrintMessage() cil managed
{
    .maxstack 1
    // 定义一个局部字符串变量（位于索引 0）。
    .locals init ([0] string myMessage)
    // 将值为 "Hello." 的字符串加载到栈上。
    ldstr " Hello."
    // 将栈上的字符串值存储到局部变量中。
    stloc.0
    // 加载索引 0 处的值。
    ldloc.0
    // 使用当前值调用方法。
    call void [mscorlib]System.Console::WriteLine(string)
    ret
}
```

**注意**

如你所见，CIL 支持使用双斜杠语法（以及 `/*...*/` 语法）编写代码注释。与 C# 一样，CIL 编译器会完全忽略代码注释。

现在你已经掌握了 CIL 指令、属性和操作码的基础知识，让我们来看一个 CIL 编程的实际应用，从往返工程的话题开始。

### 理解往返工程

你已经知道如何使用 `ildasm.exe` 查看 C# 编译器生成的 CIL 代码（见第 1 章）。然而，你可能不知道的是，`ildasm.exe` 允许你将加载到其中的程序集所包含的 CIL 转储到外部文件。一旦你获得了 CIL 代码，就可以自由地使用 CIL 编译器 `ilasm.exe` 编辑和重新编译代码库。

从形式上讲，这种技术被称为`往返工程`，在特定情况下可能非常有用，例如：

- 你需要修改一个已不再拥有源代码的程序集。

- 你正在使用一个不太完美的 .NET 语言编译器，它生成了低效（或完全错误）的 CIL 代码，并且你想修改代码库。

- 你正在构建一个 COM 互操作库，并希望处理在转换过程中丢失的一些 COM IDL 属性（例如 COM `[helpstring]` 属性）。

为了说明往返过程，首先使用简单的文本编辑器（如记事本）创建一个新的 C# 代码文件（`HelloProgram.cs`），并定义以下类类型。（如果你愿意，也可以使用 Visual Studio 创建一个新的控制台应用程序项目。但请务必删除 `AssemblyInfo.cs` 文件，以减少生成的 CIL 代码量。）

```
// 一个简单的 C# 控制台应用程序。
using System;
// 注意，我们没有将类包装在命名空间中，
// 以简化生成的 CIL 代码。
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Hello CIL code!");
        Console.ReadLine();
    }
}
```

将文件保存到方便的位置（例如 `C:\RoundTrip`），并使用 `csc.exe` 编译程序，如下所示：

```
csc HelloProgram.cs
```

现在，用 `ildasm.exe` 打开 `HelloProgram.exe`，并使用“文件 ➤ 转储”菜单选项，将原始 CIL 代码保存到与编译后的程序集相同的文件夹中，文件名为 `HelloProgram.il`（生成的对话框中的所有默认值均可接受）。

**注意**

`ildasm.exe` 在将程序集内容转储到文件时，还会生成一个 `*.res` 文件。本章中可以忽略（并删除）这些资源文件，因为你不会用到它们。该文件包含一些底层的 CLR 安全信息（以及其他内容）。

现在，你可以使用你喜欢的文本编辑器查看 `HelloProgram.il`。以下是（经过轻微重新格式化和注释的）结果：

```
// 引用的程序集。
.assembly extern mscorlib
{
.publickeytoken = (B7 7A 5C 56 19 34 E0 89 )
.ver 4:0:0:0
}
// 我们的程序集。
.assembly HelloProgram
{
/**** 为清晰起见，已移除 TargetFrameworkAttribute 数据！****/
.hash algorithm 0x00008004
.ver 0:0:0:0
}
.module HelloProgram.exe
.imagebase 0x00400000
.file alignment 0x00000200
.stackreserve 0x00100000
.subsystem 0x0003
.corflags 0x00000003
// Program 类的定义。
.class private auto ansi beforefieldinit Program
extends [mscorlib]System.Object
{
.method private hidebysig static void Main(string[] args) cil managed
{
// 将此方法标记为可执行文件的入口点。
.entrypoint
.maxstack 8
IL_0000: nop
IL_0001: ldstr "Hello CIL code!"
IL_0006: call void [mscorlib]System.Console::WriteLine(string)
IL_000b: nop
IL_000c: call string [mscorlib]System.Console::ReadLine()
IL_0011: pop
IL_0012: ret
}
// 默认构造函数。
.method public hidebysig specialname rtspecialname
instance void .ctor() cil managed
{
.maxstack 8
IL_0000: ldarg.0
IL_0001: call instance void [mscorlib]System.Object::.ctor()
IL_0006: ret
}
}
```

首先，请注意 `*.il` 文件以声明当前程序集所编译时引用的每个外部程序集开头。在这里，你可以看到一个为始终存在的 `mscorlib.dll` 设置的 `.assembly extern` 标记。当然，如果你的类库使用了其他被引用程序集中的类型，你还会发现额外的 `.assembly extern` 指令。

接下来，你会找到 `HelloProgram.exe` 程序集的正式定义，它被分配了一个默认版本号 `0.0.0.0`（因为你没有使用 `[AssemblyVersion]` 属性指定值）。该程序集还通过各种 CIL 指令（例如 `.module`、`.imagebase` 等）进行了进一步描述。

在记录了外部引用的程序集并定义了当前程序集之后，你会找到 `Program` 类型的定义。请注意，`.class` 指令具有各种属性（其中许多实际上是可选的），例如这里显示的 `extends`，它标记了该类型的基类：

```
.class private auto ansi beforefieldinit Program
extends [mscorlib]System.Object
{ ... }
```

CIL 代码的主体部分代表了类默认构造函数和 `Main()` 方法的实现，这两者都（部分地）使用 `.method` 指令进行定义。一旦使用正确的指令和属性定义了成员，它们就会使用各种操作码来实现。

理解这一点至关重要：在 CIL 中与 .NET 类型（例如 `System.Console`）交互时，你始终需要使用该类型的完全限定名称。此外，该类型的完全限定名称必须始终以定义该程序集的友好名称（放在方括号内）作为前缀。请考虑以下 `Main()` 的 CIL 实现：

```
.method private hidebysig static void Main(string[] args) cil managed
{
.entrypoint
.maxstack 8
IL_0000: nop
IL_0001: ldstr "Hello CIL code!"
IL_0006: call void [mscorlib]System.Console::WriteLine(string)
IL_000b: nop
IL_000c: call string [mscorlib]System.Console::ReadLine()
IL_0011: pop
IL_0012: ret
}
```

就 CIL 代码而言，默认构造函数的实现使用了另一个“以加载为中心”的指令（`ldarg.0`）。在这种情况下，加载到堆栈上的值不是你指定的自定义变量，而是当前对象的引用（稍后会详细介绍）。还要注意，默认构造函数显式调用了基类构造函数，如下所示（在本例中，基类是你的老朋友 `System.Object`）：

```
.method public hidebysig specialname rtspecialname
instance void .ctor() cil managed
{
.maxstack 8
IL_0000: ldarg.0
IL_0001: call instance void [mscorlib]System.Object::.ctor()
IL_0006: ret
}
```

### CIL 代码标签的作用

你肯定已经注意到，每一行实现代码都以 `IL_XXX:` 形式的标记作为前缀（例如 `IL_0000:`、`IL_0001:` 等）。这些标记被称为代码标签，你可以任意命名（只要在同一成员作用域内不重复即可）。当你使用 `ildasm.exe` 将程序集转储到文件时，它会自动生成遵循 `IL_XXX:` 命名约定的代码标签。但是，你可以将它们更改为更具描述性的标记。示例如下：

```
.method private hidebysig static void Main(string[] args) cil managed
{
.entrypoint
.maxstack 8
Nothing_1: nop
Load_String: ldstr "Hello CIL code!"
PrintToConsole: call void [mscorlib]System.Console::WriteLine(string)
Nothing_2: nop
WaitFor_KeyPress: call string [mscorlib]System.Console::ReadLine()
RemoveValueFromStack: pop
Leave_Function: ret
}
```

事实上，大多数代码标签完全是可选的。只有在编写使用各种分支或循环结构的 CIL 代码时，代码标签才是真正必需的，因为你可以通过这些代码标签指定逻辑流程的跳转目标。对于当前示例，你可以完全删除这些自动生成的标签，而不会产生任何不良影响，如下所示：

```
.method private hidebysig static void Main(string[] args) cil managed
{
.entrypoint
.maxstack 8
nop
ldstr "Hello CIL code!"
call void [mscorlib]System.Console::WriteLine(string)
nop
call string [mscorlib]System.Console::ReadLine()
pop
ret
}
```

### 与 CIL 交互：修改 `*.il` 文件

现在你已经对基本 CIL 文件的组成有了更好的理解，让我们来完成这个往返实验。这里的目标是按如下方式更新现有 `*.il` 文件中的 CIL：

1.  添加对 `System.Windows.Forms.dll` 程序集的引用。

2.  在 `Main()` 中加载一个本地字符串。

3.  使用该本地字符串变量作为参数调用 `System.Windows.Forms.MessageBox.Show()` 方法。

第一步是添加一个新的 `.assembly` 指令（使用 `extern` 属性限定），指定你的程序集需要 `System.Windows.Forms.dll` 程序集。为此，请在外部引用 `mscorlib` 之后，用以下逻辑更新 `*.il` 文件：

```
.assembly extern System.Windows.Forms
{
.publickeytoken = (B7 7A 5C 56 19 34 E0 89)
.ver 4:0:0:0
}
```

请注意，分配给 `.ver` 指令的值可能因开发机器上安装的 .NET 平台版本而异。在这里，你看到使用的是 `System.Windows.Forms.dll` 版本 `4.0.0.0`，其公钥令牌为 `B77A5C561934E089`。如果你打开 GAC（参见第 14 章）并找到你的 `System.Windows.Forms.dll` 程序集版本，你可以直接复制正确的版本和公钥令牌值。

接下来，你需要修改 `Main()` 方法的当前实现。在 `*.il` 文件中找到此方法，并删除当前的实现代码（`.maxstack` 和 `.entrypoint` 指令应保持不变），如下所示：

```
.method private hidebysig static void Main(string[] args) cil managed
{
.entrypoint
.maxstack 8
// ToDo: 编写新的 CIL 代码！
}
```

再次强调，这里的目标是将一个新的 `string` 推送到堆栈上，并调用 `MessageBox.Show()` 方法（而不是 `Console.WriteLine()` 方法）。回想一下，当你指定外部类型的名称时，必须使用该类型的完全限定名称（同时结合程序集的友好名称）。还要注意，在 CIL 中，每个方法调用都会记录完全限定的返回类型。牢记这些要点，按如下方式更新 `Main()` 方法：

```
.method private hidebysig static void Main(string[] args) cil managed
{
.entrypoint
.maxstack 8
ldstr "CIL is way cool"
call valuetype [System.Windows.Forms]
System.Windows.Forms.DialogResult
[System.Windows.Forms]
System.Windows.Forms.MessageBox::Show(string)
pop
ret
}
```

实际上，你刚刚更新了 CIL 代码，使其对应以下 C# 类定义：

```csharp
class Program
{
    static void Main(string[] args)
    {
        System.Windows.Forms.MessageBox.Show("CIL is way cool");
    }
}
```

### 使用 `ilasm.exe` 编译 CIL 代码

假设你已经保存了修改后的 `*.il` 文件，就可以使用 `ilasm.exe`（CIL 编译器）实用程序编译一个新的 .NET 程序集。虽然 CIL 编译器有大量命令行选项（所有选项均可通过指定 `-?` 选项查看），但表 18-1 显示了核心的常用标志。

**表 18-1.** 常用 `ilasm.exe` 命令行标志

| 标志 | 含义 |
| --- | --- |
| `/debug` | 包含调试信息（例如局部变量和参数名称，以及行号）。 |
| `/dll` | 生成 `*.dll` 文件作为输出。 |
| `/exe` | 生成 `*.exe` 文件作为输出。这是默认设置，可以省略。 |
| `/key` | 使用给定的 `*.snk` 文件以强名称编译程序集。 |
| `/output` | 指定输出文件名和扩展名。如果不使用 `/output` 标志，生成的文件名（不含扩展名）将与第一个源文件的名称相同。 |

要将更新后的 `HelloProgram.il` 文件编译为新的 .NET `*.exe`，你可以在开发人员命令提示符中发出以下命令：

```
ilasm /exe HelloProgram.il /output=NewAssembly.exe
```

如果一切顺利，你将看到如下所示的报告：

```
Microsoft (R) .NET Framework IL Assembler. Version 4.7.2528.0
Copyright (c) Microsoft Corporation. All rights reserved.
Assembling 'HelloProgram.il' to EXE --> 'NewAssembly.exe'
Source file is UTF-8
Assembled method Program::Main
Assembled method Program::.ctor
Creating PE file
Emitting classes:
Class 1: Program
Emitting fields and methods:
Global
Class 1 Methods: 2;
Emitting events and properties:
Global
Class 1
Writing PE file
Operation completed successfully
```

此时，你可以运行新的应用程序。果然，控制台窗口中不再显示消息，而是会弹出一个消息框显示你的消息。虽然这个简单示例的输出并不惊人，但它确实说明了在 CIL 往返编程中的一个实际用途。

### `peverify.exe` 的作用

当你使用 CIL 代码构建或修改程序集时，始终建议使用 `peverify.exe` 命令行工具验证编译后的二进制映像是否为格式良好的 .NET 映像，如下所示：

```
peverify NewAssembly.exe
```

该工具将检查指定程序集中的所有操作码，以确保其 CIL 代码有效。例如，就 CIL 代码而言，在退出函数之前，计算堆栈必须始终为空。如果你忘记弹出任何剩余值，`ilasm.exe` 编译器仍然会生成编译后的程序集（因为编译器只关心语法）。而 `peverify.exe` 则关心*语义*。如果你确实忘记在退出给定函数前清空堆栈，`peverify.exe` 会在你尝试运行代码库之前提醒你。

#### 源代码

你可以在第 `18` 章的 `RoundTrip` 子目录中找到该示例。

### 理解 CIL 指令和属性

现在你已经了解了如何使用 `ildasm.exe` 和 `ilasm.exe` 执行往返操作，可以开始研究 CIL 本身的语法和语义了。接下来的部分将引导你完成创建包含一组类型的自定义命名空间的过程。不过，为了简单起见，这些类型暂时不包含其成员的任何实现逻辑。在理解了如何创建空类型之后，你就可以将注意力转向使用 CIL 操作码定义“真正”成员的过程。

#### 在 CIL 中指定外部引用的程序集

使用你选择的编辑器创建一个名为 `CILTypes.il` 的新文件。CIL 项目的第一项任务是列出当前程序集使用的外部程序集集合。在此示例中，你只会使用 `mscorlib.dll` 中的类型。为此，需要使用 `external` 属性限定 `.assembly` 指令。当引用强名称程序集（如 `mscorlib.dll`）时，还需要指定 `.publickeytoken` 和 `.ver` 指令，如下所示：

```
.assembly extern mscorlib
{
.publickeytoken = (B7 7A 5C 56 19 34 E0 89 )
.ver 4:0:0:0
}
```

> **注意**
>
> 严格来说，你不需要显式地将 `mscorlib.dll` 作为外部引用，因为 `ilasm.exe` 会自动完成此操作。但是，对于 CIL 项目所需的每个外部 .NET 库，你都需要编写类似的 `.assembly extern` 指令。

#### 在 CIL 中定义当前程序集

接下来的任务是使用 `.assembly` 指令定义你感兴趣构建的程序集。在最简单的层面上，可以通过指定二进制文件的友好名称来定义程序集，如下所示：

```
// 我们的程序集。
.assembly CILTypes { }
```

虽然这确实定义了一个新的 .NET 程序集，但你通常会在程序集声明的范围内放置额外的指令。对于此示例，请更新程序集定义，使用 `.ver` 指令包含版本号 `1.0.0.0`（注意每个数字标识符用冒号分隔，而不是 C# 中使用的点号），如下所示：

```
// 我们的程序集。
.assembly CILTypes
{
.ver 1:0:0:0
}
```

鉴于 `CILTypes` 程序集是一个单文件程序集（参见第 `14` 章），你将使用以下单个 `.module` 指令完成程序集定义，该指令标记了 .NET 二进制文件 `CILTypes.dll` 的正式名称：

```
.assembly CILTypes
{
.ver 1:0:0:0
}
// 我们单文件程序集的模块。
.module CILTypes.dll
```

除了 `.assembly` 和 `.module` 之外，还有一些 CIL 指令可以进一步限定你正在编写的 .NET 二进制文件的整体结构。表 `18-2` 列出了一些更常见的程序集级别指令。

**表 18-2.** 其他以程序集为中心的指令

| 指令 | 含义 |
| --- | --- |
| `.mresources` | 如果你的程序集使用内部资源（例如位图或字符串表），此指令用于标识包含要嵌入资源的文件名。 |
| `.subsystem` | 此 CIL 指令用于建立程序集希望在其中执行的首选 UI。例如，值 `2` 表示程序集应在 GUI 应用程序中运行，而值 `3` 表示控制台可执行文件。 |

#### 在 CIL 中定义命名空间

现在你已经定义了程序集的外观（以及所需的外部引用），可以使用 `.namespace` 指令创建一个 .NET 命名空间（`MyNamespace`），如下所示：

```
// 我们的程序集有一个命名空间。
.namespace MyNamespace {}
```

与 C# 类似，CIL 命名空间定义可以嵌套在更深层的命名空间中。这里无需定义根命名空间；但为了便于讨论，假设你想创建以下名为 `MyCompany` 的根命名空间：

```
.namespace MyCompany
{
.namespace MyNamespace {}
}
```

与 C# 类似，CIL 允许你按如下方式定义嵌套命名空间：

```
// 定义嵌套命名空间。
.namespace MyCompany.MyNamespace {}
```

### 在 CIL 中定义类类型

空的命名空间没什么意思，现在我们来看看如何使用 CIL 定义类类型。毫不意外，`.class` 指令用于定义新类。不过，这个简单的指令可以附加许多额外的属性，以进一步限定类型的性质。为了说明，在你的命名空间中添加一个名为 `MyBaseClass` 的公共类。与 C# 一样，如果你没有指定显式基类，你的类型将自动派生自 `System.Object`。

```
.namespace MyNamespace
{
// 假定基类为 System.Object。
.class public MyBaseClass {}
}
```

当你构建一个派生自 `System.Object` 以外任何类的类类型时，需要使用 `extends` 属性。每当需要引用同一程序集中定义的类型时，CIL 要求你使用完全限定名称（但如果基类型在同一程序集中，可以省略程序集的友好名称前缀）。因此，以下尝试扩展 `MyBaseClass` 的操作会导致编译器错误：

```
// 这不会编译通过！
.namespace MyNamespace
{
.class public MyBaseClass {}
.class public MyDerivedClass
extends MyBaseClass {}
}
```

要正确定义 `MyDerivedClass` 的父类，必须按如下方式指定 `MyBaseClass` 的完整名称：

```
// 这样更好！
.namespace MyNamespace
{
.class public MyBaseClass {}
.class public MyDerivedClass
extends MyNamespace.MyBaseClass {}
}
```

除了 `public` 和 `extends` 属性外，CIL 类定义还可以使用许多额外的限定符来控制类型的可见性、字段布局等。表 `18-3` 展示了可与 `.class` 指令结合使用的一些（并非全部）属性。

**表 18-3.** 与 `.class` 指令结合使用的各种属性

| 属性 | 含义 |
| --- | --- |
| `public`、`private`、`nested assembly`、`nested famandassem`、`nested family`、`nested famorassem`、`nested public`、`nested private` | CIL 定义了多种用于指定给定类型可见性的属性。如你所见，原始 CIL 提供了比 C# 更多的可能性。如果你感兴趣，请参阅 ECMA 335 了解详情。 |

| `abstract`、`sealed` | 这两个属性可以附加到 `.class` 指令上，分别用于定义抽象类或密封类。 |
| --- | --- |
| `auto`、`sequential`、`explicit` | 这些属性用于指示 CLR 如何在内存中布局字段数据。对于类类型，默认布局标志（`auto`）是合适的。如果需要使用 P/Invoke 调用非托管 C 代码，更改此默认值可能会有所帮助。 |
| `extends`、`implements` | 这些属性允许你定义类型的基类（通过 `extends`）或在类型上实现接口（通过 `implements`）。 |

## 在 CIL 中定义类型

### 在 CIL 中定义和实现接口

尽管看起来有些奇怪，但接口类型在 CIL 中也是使用 `.class` 指令定义的。不过，当 `.class` 指令附加了 `interface` 属性时，该类型会被实现为 CTS 接口类型。一旦定义了接口，就可以使用 CIL 的 `implements` 属性将其绑定到类或结构类型，如下所示：

```
.namespace MyNamespace
{
// 接口定义。
.class public interface IMyInterface {}
// 一个简单的基类。
.class public MyBaseClass {}
// MyDerivedClass 现在实现了 IMyInterface，
// 并扩展了 MyBaseClass。
.class public MyDerivedClass
extends MyNamespace.MyBaseClass
implements MyNamespace.IMyInterface {}
}
```

**注意**

`extends` 子句必须位于 `implements` 子句之前。同样，`implements` 子句可以包含一个以逗号分隔的接口列表。

### 在 CIL 中定义类型

如您从第 9 章所回忆的，接口可以作为其他接口类型的基础接口，以构建接口层次结构。然而，与您可能认为的相反，`extends` 属性不能用于从接口 B 派生接口 A。`extends` 属性仅用于限定类型的基类。当您想要扩展一个接口时，您将再次使用 `implements` 属性。以下是一个示例：

```
// 在 CIL 中扩展接口。
.class public interface IMyInterface {}
.class public interface IMyOtherInterface
implements MyNamespace.IMyInterface {}
```

#### 在 CIL 中定义结构

如果类型扩展了 `System.ValueType`，则可以使用 `.class` 指令来定义 CTS 结构。此外，`.class` 指令必须使用 `sealed` 属性进行限定（因为结构永远不能作为其他值类型的基础结构）。如果您尝试其他操作，`ilasm.exe` 将发出编译器错误。

```
// 结构定义始终是密封的。
.class public sealed MyStruct
extends [mscorlib]System.ValueType{}
```

请注意，CIL 提供了一种简写符号来定义结构类型。如果您使用 `value` 属性，新类型将自动从 `[mscorlib]System.ValueType` 派生。因此，您可以如下定义 `MyStruct`：

```
// 声明结构的简写符号。
.class public sealed value MyStruct{}
```

#### 在 CIL 中定义枚举

.NET 枚举（如您所记得的）派生自 `System.Enum`，而 `System.Enum` 是一个 `System.ValueType`（因此也必须被密封）。当您想要用 CIL 定义枚举时，只需扩展 `[mscorlib]System.Enum`，如下所示：

```
// 一个枚举。
.class public sealed MyEnum
extends [mscorlib]System.Enum{}
```

与结构定义类似，枚举可以使用 `enum` 属性以简写符号定义。以下是一个示例：

```
// 枚举简写。
.class public sealed enum MyEnum{}
```

您稍后将看到如何指定枚举的名称-值对。

> **注意**：另一种基本的 .NET 类型——委托，也有特定的 CIL 表示。详情请参见第 10 章。

#### 在 CIL 中定义泛型

泛型类型在 CIL 语法中也有特定的表示。回顾第 9 章，给定的泛型类型或泛型成员可能有一个或多个类型参数。例如，`List<T>` 类型有一个类型参数，而 `Dictionary<TKey, TValue>` 有两个。在 CIL 中，类型参数的数量使用一个反斜杠单引号（`` ` ``）后跟一个表示类型参数数量的数值来指定。与 C# 一样，类型参数的实际值被括在尖括号中。

> **注意**：在大多数键盘上，您可以在 Tab 键上方（以及 1 键左侧）的键上找到 `` ` `` 字符。

例如，假设您想要创建一个 `List<T>` 变量，其中 `T` 是 `System.Int32` 类型。在 C# 中，您将输入以下内容：

```
void SomeMethod()
{
    List<int> myInts = new List<int>();
}
```

在 CIL 中，您将编写以下内容（可以出现在任何 CIL 方法作用域中）：

```
// 在 C# 中：List<int> myInts = new List<int>();
newobj instance void class [mscorlib]
System.Collections.Generic.List`1<int32>::.ctor()
```

请注意，这个泛型类被定义为 `` List`1<int32> ``，因为 `List<T>` 有一个类型参数。然而，如果您需要定义一个 `Dictionary<string, int>` 类型，您可以这样做：

```
// 在 C# 中：Dictionary<string, int> d = new Dictionary<string, int>();
newobj instance void class [mscorlib]
System.Collections.Generic.Dictionary`2<string, int32>::.ctor()
```

作为另一个示例，如果您有一个泛型类型，它使用另一个泛型类型作为类型参数，您将编写如下 CIL 代码：

```
// 在 C# 中：List<List<int>> myInts = new List<List<int>>();
newobj instance void class [mscorlib]
System.Collections.Generic.List`1<class [mscorlib]
System.Collections.Generic.List`1<int32>>::.ctor()
```

### 编译 CILTypes.il 文件

即使您尚未向您定义的类型添加任何成员或实现代码，您也可以将此 `*.il` 文件编译为 .NET DLL 程序集（您必须这样做，因为您尚未指定 `Main()` 方法）。打开命令提示符并输入以下命令给 `ilasm.exe`：

```
ilasm /dll CilTypes.il
```

完成此操作后，您现在可以在 `ildasm.exe` 中打开编译后的程序集，以验证每个类型的创建。确认程序集内容后，对其运行 `peverify.exe`，如下所示：

```
peverify CilTypes.dll
```

请注意，您会收到错误，因为您的所有类型都是完全空的。以下是部分输出：

```
Microsoft (R) .NET Framework PE Verifier. Version 4.0.30319.33440
Copyright (c) Microsoft Corporation. All rights reserved.
[MD]: Error: Value class has neither fields nor size parameter. [token:0x02000005]
[MD]: Error: Enum has no instance field. [token:0x02000006]
...
```

要了解如何用内容填充类型，您首先需要检查 CIL 的基本数据类型。

### .NET 基类库、C# 和 CIL 数据类型映射

表 18-4 说明了 .NET 基类类型如何映射到相应的 C# 关键字，以及每个 C# 关键字如何映射到原始 CIL。此外，表 18-4 记录了每种 CIL 类型的简写常量符号。正如您稍后将看到的，这些常量经常被众多 CIL 操作码引用。

**表 18-4. 将 .NET 基类类型映射到 C# 关键字，以及 C# 关键字映射到 CIL**

| .NET 基类类型 | C# 关键字 | CIL 表示 | CIL 常量符号 |
| --- | --- | --- | --- |

## 在 CIL 中定义类型成员

如您所知，.NET 类型可能支持各种成员。枚举有一组名称-值对。结构和类可能有构造函数、字段、方法、属性、静态成员等。在本书前 17 章中，您已经看到了前面提到的项的 CIL 部分定义，但尽管如此，这里还是快速回顾一下各种成员如何映射到 CIL 原语。

| `System.SByte` | `sbyte` | `int8` | `I1` |
| `System.Byte` | `byte` | `unsigned int8` | `U1` |
| `System.Int16` | `short` | `int16` | `I2` |
| `System.UInt16` | `ushort` | `unsigned int16` | `U2` |
| `System.Int32` | `int` | `int32` | `I4` |
| `System.UInt32` | `uint` | `unsigned int32` | `U4` |
| `System.Int64` | `long` | `int64` | `I8` |
| `System.UInt64` | `ulong` | `unsigned int64` | `U8` |
| `System.Char` | `char` | `char` | `CHAR` |
| `System.Single` | `float` | `float32` | `R4` |
| `System.Double` | `double` | `float64` | `R8` |
| `System.Boolean` | `bool` | `bool` | `BOOLEAN` |
| `System.String` | `string` | `string` | N/A |
| `System.Object` | `object` | `object` | N/A |
| `System.Void` | `void` | `void` | `VOID` |

> **注意**：`System.IntPtr` 和 `System.UIntPtr` 类型映射到本机 `int` 和本机 `unsigned int`（这很重要，因为许多 COM 互操作和 P/Invoke 场景广泛使用它们）。

### 在 CIL 中定义字段数据

枚举、结构和类都可以支持字段数据。在每种情况下，都将使用 `.field` 指令。例如，让我们为骨架 `MyEnum` 枚举注入一些生命，并定义以下三个名称-值对（请注意，值在括号内指定）：

```
.class public sealed enum MyEnum
{
.field public static literal valuetype
MyNamespace.MyEnum A = int32(0)
.field public static literal valuetype
MyNamespace.MyEnum B = int32(1)
.field public static literal valuetype
MyNamespace.MyEnum C = int32(2)
}
```