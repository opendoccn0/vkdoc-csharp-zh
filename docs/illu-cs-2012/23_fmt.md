# 二十三、预处理器指令

*   什么是预处理器指令？
*   一般规则
*   `#define` 和 `#undef` 指令
*   条件编译
*   条件编译构造
*   诊断指令
*   行号指令
*   地区指令
*   `#pragma` 警告指令

## 什么是预处理器指令？

源代码指定了程序的定义。*预处理器指令*指示编译器如何处理源代码。例如，在某些情况下，您可能希望编译器忽略部分代码，而在其他情况下，您可能希望编译该代码。预处理器指令为您提供了这些选项和其他几个选项。

在 C 和 C++中，有一个实际的预处理器阶段，在这个阶段，预处理器检查源代码，并准备一个输出文本流，供随后的编译阶段处理。在 C# 中，没有真正的预处理器。“预处理器”指令由编译器处理。然而，这个术语仍然存在。

## 一般规则

预处理器指令的一些最重要的语法规则如下:

> *   预处理器指令必须与 C# 代码位于不同的行。
> *   与 C# 语句不同，预处理器指令不以分号结尾。
> *   每个包含预处理指令的行必须以 `#` 字符开头。
>     *   `#` 字符前可以有空格。
>     *   `#` 字符和指令之间可以有空格。
> *   允许行尾注释。
> *   在预处理器命令行中，允许使用定界注释，但不能使用 `/*` 和 `*/`。

以下代码说明了这些规则:

```
No semicolon
              ↓
#define PremiumVersion             // OK
Space before
   ↓
    #define BudgetVersion          // OK
#  define MediumVersion            // OK
   ↑
Space between                      Delimited comments are not allowed.
                                  ↓
#define PremiumVersion             /* all bells & whistles */

                                  End-of-line comments are fine.
                                  ↓
#define BudgetVersion              // Stripped-down version
```

表 23-1 列出了预处理器指令。

![Image](img/Solis42789tab2301.jpg)

## `#define` 和 `#undef` 指令

*编译符号*是只有两种可能状态的标识符。要么是*定义的*，要么是*未定义的*。编译符号具有以下特征:

> *   可以是除 `true` 或 `false` 之外的任何标识符。这包括 C# 关键字和在 C# 代码中声明的标识符——两者都可以使用。
> *   它没有值。与 C 和 C++ 不同，它不表示字符串。

如表 23-1 所示:

> `#define`
>
> `#undef`

```
#define PremiumVersion
#define EconomyVersion
   ...
#undef PremiumVersion
```

在列出任何 C# 代码之前，`#define` 和 `#undef` 指令只能用在源文件的顶部。C# 代码启动后，`#define` 和 `#undef` 指令就不能再使用了。

```
using System;                        // First line of C# code
#define PremiumVersion               // Error
namespace Eagle
{
   #define PremiumVersion            // Error
   ...
```

编译符号的范围仅限于单个源文件。重新定义一个已经定义的符号是完全可以的——当然，只要是在任何 C# 代码之前。

```
#define AValue
#define BValue
#define AValue                       // Redefinition is fine.
```

## 条件编译

条件编译允许您根据是否定义了特定的编译符号，将源代码的一部分标记为编译或跳过。

有四个指令用于指定条件编译:

> *   `#if`
> *   `#else`
> *   `#elif`
> *   `#endif`

一个*条件*是一个返回 `true` 或 `false` 的简单表达式。

> *   条件可以由单个编译符号或符号与运算符的表达式组成，如表 23-2 所示。子表达式可以用括号分组。
> *   单词 `true` 和 `false` 也可以在条件表达式中使用。

![Image](img/Solis42789tab2302.jpg)

以下是条件编译条件的示例:

```
Expression
    ↓
#if !DemoVersion
   ...
#endif

Expression
    ↓
#if (LeftHanded && OemVersion) || FullVersion
   ...
#endif

#if true   // The following code segment will always be compiled.
   ...
#endif
```

## 条件编译构造

`#if` 和 `#endif` 指令是条件编译结构的匹配分界。只要有一个 `#if` 指令，就必须有一个与之匹配的 `#endif`。

图 23-1 说明了 `#if` 和 `#if...#else` 构造。

> *   如果 `#if` 构造中的条件计算结果为 `true`，则编译后续的代码段。否则，将被跳过。
> *   在 `#if...#else` 构造中，如果条件计算结果为 `true`，则编译*代码段 1*。否则，编译*代码段 2*。

![Image](img/Solis42789fig2301.jpg)

***图 23-1** 。#if 和#else 结构*

例如，下面的代码演示了一个简单的 `#if...#else` 构造。如果定义了符号 `RightHanded`，则编译 `#if` 和 `#else` 之间的代码。否则，编译 `#else` 和 `#endif` 之间的代码。

```
...
#if RightHanded
```

# 预处理指令

## 条件编译

```csharp
// Code implementing right-handed functionality
...
#else
// Code implementing left-handed functionality
...
#endif
```

图 23-2 说明了`#if...#elif`和`#if...#elif...#else`构造。

> `#if...#elif`构造中的：
>
> *   如果`COND1`求值为`true`，则编译`Codesection1`，然后编译在`#endif`之后继续。
> *   否则，如果`cond2`求值为`true`，则编译`codesection2`，然后编译在`#endif`之后继续。
> *   这个过程持续进行，直到有一个条件求值为`true`，或者所有条件都返回`false`。如果是这种情况，构造中的任何代码部分都不会被编译，编译将在`#endif`之后继续。
>
> `#if...#elif...#else`构造的工作方式相同，只是如果没有条件为`true`，则会编译`#else`之后的代码段，编译将在`#endif`之后继续。

![Image](img/Solis42789fig2302.jpg)

**图 23-2。** `#if...#elif`构造（左）和`#if...#elif...#else`构造（右）

下面的代码演示了`#if...#elif...#else`构造。根据定义的编译符号，包含程序版本描述的字符串被设置为不同的值。

```csharp
#define DemoVersionWithoutTimeLimit
...
const int intExpireLength = 30;
string strVersionDesc     = null;
int    intExpireCount     = 0;
#if   DemoVersionWithTimeLimit
intExpireCount = intExpireLength;
strVersionDesc = "This version of Supergame Plus will expire in 30 days";
#elif DemoVersionWithoutTimeLimit
strVersionDesc = "Demo Version of Supergame Plus";
#elif OEMVersion
strVersionDesc = "Supergame Plus, distributed under license";
#else
strVersionDesc = "The original Supergame Plus!!";
#endif
Console.WriteLine( strVersionDesc );
...
```

## 诊断指令

诊断指令产生用户定义的编译时警告和错误信息。

以下是诊断指令的语法。消息是字符串，但是请注意，与普通的 C# 字符串不同，它们不必用引号括起来。

```csharp
#warning Message
#error Message
```

当编译器到达一个诊断指令时，它写出相关的消息。编译器会列出诊断指令消息以及编译器生成的任何警告和错误消息。

例如，下面的代码显示了一个`#error`指令和一个`#warning`指令。

> *   `#error`指令位于`#if`结构中，因此只有在`#if`指令的条件满足时才会生成。
> *   `#warning`指令用于提醒程序员回来清理一段代码。

```csharp
#define RightHanded
#define LeftHanded
#if RightHanded && LeftHanded
#error Can't build for both RightHanded and LeftHanded
#endif
#warning Remember to come back and clean up this code!
```

## 行号指令

行号指令可以做几件事，包括：

> *   更改编译器报告的警告和错误消息的显示行号。
> *   更改正在编译的源文件的显示文件名。
> *   从交互式调试器中隐藏一系列行。

`#line`指令的语法如下：

```csharp
#line integer              // 将下一行的行号设置为 integer 的值
#line "filename"           // 设置显示的文件名
#line default              // 恢复真实的行号和文件名
#line hidden               // 从单步调试器中隐藏后续代码
#line                      // 停止从调试器中隐藏
```

带有整数参数的`#line`指令使编译器认为该值是下一行代码的行号。基于该行号，继续对后续行进行编号。

> *   要更改显示的文件名，请使用双引号中的文件名作为参数。双引号是必需的。
> *   要返回真实的行号和真实的文件名，请使用`default`作为参数。
> *   要在交互式调试器的单步调试功能中隐藏一段代码，请使用`hidden`作为参数。要停止隐藏，请使用不带参数的命令。到目前为止，此功能主要用于 ASP.NET 和 WPF，以隐藏编译器生成的代码。

以下代码显示了行号指令的示例：

```csharp
#line 226
x = y + z; // 现在被编译器视为第 226 行
...
#line 330 "SourceFile.cs" // 更改报告的行号和文件名
var1 = var2 + var3;
...
#line default              // 恢复真实的行号和文件名
```

## 地区指令

`region`指令允许您标记并有选择地命名一段代码。一个区域由一个`#region`指令和它下面的一个`#endregion`指令组成。区域的特征如下：

# 区域与指令

## #region 指令

*   `#region` 指令放置在要标记的代码段的前一行，而 `#endregion` 指令放置在该区域最后一行代码之后。
*   `#region` 指令可以后跟一个可选的文本字符串，该字符串用作区域的名称。
*   其他区域可以嵌套在该区域内。
    *   区域可以嵌套在任意层级。
    *   `#endregion` 指令总是与上方第一个*不匹配*的 `#region` 指令配对。

虽然编译器会忽略区域指令，但是源代码工具可以使用它们。例如，`Visual Studio` 允许您轻松隐藏或显示区域。

例如，下面的代码有一个名为 `Constructors` 的区域，它包含了类 `MyClass` 的两个构造函数。在 `Visual Studio` 中，当您不想在代码中看到该区域时，可以将其折叠成一行，然后当您需要处理它或添加另一个构造函数时，再将其展开。

```
#region Constructors

      MyClass()

      {  ...

      }

      MyClass(string s)

      {  ...

      }

#endregion
```

区域可以嵌套，如图图 23-3 所示。

![Image](img/Solis42789fig2303.jpg)

图 23-3 。嵌套区域

### #pragma 警告指令

`#pragma warning` 指令允许您关闭和重新打开警告信息。

*   要关闭警告消息，请使用 `disable` 形式，并用逗号分隔要关闭的警告编号列表。
*   要重新打开警告消息，请使用 `restore` 形式列出要重新打开的警告编号。

例如，下面的代码关闭两条警告消息：618 和 414。在代码的下面，它打开 618 的消息，但关闭 414 的消息。

```
                    Warning messages to turn off
                         <ins>   ↓   </ins>
#pragma warning disable 618, 414
      ...      Messages for the listed warnings are off in this section of code.
#pragma warning restore 618
```

如果使用不带警告编号列表的任一形式，该命令将应用于所有警告。例如，下面的代码关闭并恢复所有警告消息。

```
#pragma warning disable
      ...      All warning messages are turned off in this section of code.
#pragma warning restore
      ...      All warning messages are turned back on in this section of code.
```