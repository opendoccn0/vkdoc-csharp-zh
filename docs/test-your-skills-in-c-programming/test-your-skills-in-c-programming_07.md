# 1. .NET 与 C# 基础

欢迎来到本书的第一章！在深入阅读之前，让我快速提醒你，在每一章中，我将重点介绍一些特定主题，这些主题对于你掌握 C# 编程至关重要。此外，你可能知道 C# 严重依赖于 .NET。因此，在回顾你的 C# 编程技能之前，我将先回顾一些 .NET 基础知识。本章涵盖以下主题：

*   .NET 中的重要概念

*   C# 中的基本编程结构

*   一些有用数据类型的使用，包括 `var` 类型

*   一些有用运算符和显式转换的使用

*   选择语句和 case guard 的使用

*   迭代语句的使用

*   跳转语句的使用

*   三元运算符的使用

现在让我们开始吧。

## 理论概念

本节包含关于 C# 编程基础知识的问答，并定义了 Microsoft .NET 中的常见术语。

### 常见 .NET 术语

**1.T1 .NET 是什么意思？**

**答案：**

.NET 是一个通用术语，指代 .NET Standard 以及所有 .NET 实现和工作负载。建议你在所有未来的开发中使用它，即 .NET 5（及 .NET Core）及更高版本。它是 .NET 的一个跨平台、高性能、开源实现。

需要注意的是，版本号后的加号表示“及更新版本”。例如，`.NET 5+` 应解释为 .NET 5 及其后续版本。

**作者注：** 最初，本书基于 .NET 6。但当我在完成初稿时，C# 11 预览版发布了。因此，后来我用 C# 11 和 .NET 7 测试了其中的许多程序。在本书的第 15 章中，你还会看到一些预览版特性。

**1.T2 在上一个答案中，你提到了** ***跨平台*** **这个词。这个词是什么意思？**

**答案：**

我们使用术语*跨平台*来表示开发者可以制作一个能在不同操作系统（如 Windows 或 Linux）上使用的应用程序。因此，开发者可以避免为每个特定平台编写新代码。

这种便利节省了时间和精力。在编程术语中，我们说开发者可以在应用程序和平台之间重用代码。

**1.T3 什么是 CLR 和 Core CLR？**

**答案：**

CLR 代表公共语言运行时（Common Language Runtime）。Core CLR 被用作 .NET Core、.NET 5 及更新版本的 CLR。因此，确切含义取决于上下文，取决于你指的是 .NET Framework 还是 .NET 5+。如果你指的是 .NET Framework，那么 CLR 实现仅针对 Windows；否则，它针对跨平台支持。

CLR 是一个虚拟机，它使用即时（JIT）编译器动态生成和编译代码。它还处理内存分配。简单来说，你可以说它是一个存在于操作系统之上并处理 .NET 应用程序执行的中间层。程序必须通过 CLR，这样就不会与操作系统直接通信。

**1.T4 JIT 编译器是什么意思？**

**答案：**

CLR 使用即时（JIT）编译器将中间语言（IL）代码编译为本机可执行代码，例如，编译成 `.exe` 或 `.dll`（这些代码必须是特定于机器和操作系统的）。之后，CLR 会重用相同的已编译副本，从而避免重复编译时间。

当我们调用一个函数时，IL 到本机代码的转换会即时发生，而在任何特定运行中未使用的部分则永远不会被转换。微软文档（`https://docs.microsoft.com/en-us/dotnet/standard/glossary#implementation-of-net`）指出：

> 由于 JIT 编译发生在应用程序执行期间，编译时间是运行时的一部分。因此，JIT 编译器必须在花费时间优化代码与由此产生的代码所能带来的节省之间取得平衡。但 JIT 了解实际硬件，并且可以使开发者免于发布不同的实现。

**1.T5 IL 是什么意思？**

**答案：**

IL 是中间语言（Intermediate Language）。有时，我们也称其为 MSIL（微软的 IL）或 CIL（公共 IL）。像 C# 这样的高级 .NET 语言首先会编译成 IL 代码，该代码与操作系统和硬件无关。这种代码对于每种 .NET 语言都是相似的，因此我们可以用它建立跨语言关系。

公共语言运行时（CLR）使用 JIT 编译器将此 IL 代码转换为特定于机器的代码。图 1-1 描述了整个过程。

![](img/527480_1_En_1_Fig1_HTML.jpg)



### 代码转换过程

代码转换过程的流程图。它从`Code C`或`F`井号符号或任何其他`.NET`语言开始，通过特定于语言的编译器（如`C`或`F`井号符号编译器或其他编译器）生成`IL`代码。随后通过`CLR`使用`JIT`编译器生成特定于机器的代码`1010`省略号`001`。

**图 1-1**

`C#`代码转换为特定于机器代码的过程

## 1.T6 .NET Core 与 .NET Framework 有何不同？

**答案：**

.NET Framework 仅在 Windows 上运行。它包括`CLR`、基类库（`BCL`）以及应用程序框架库，例如 Windows Forms 和 WPF。另一方面，.NET Core 支持跨平台，并且它是 .NET 的早期版本，我们已经在 1.T1 中讨论过。为了澄清，以下是官方站点的一些要点：

- 跳过了 4.x 版本号，以避免与 .NET Framework 4.x 混淆。
- 他们从名称中删除了“Core”，以强调这是 .NET 未来的主要实现。
- .NET 5 支持更多类型的应用和更多平台。它是 .NET Core 3.1 之后的下一个主要版本。

## 1.T7 什么是 .NET Native？

**答案：**

它是一个编译器工具链，可以提前生成原生代码（`AOT`）。

## 1.T8 AOT 编译器与 JIT 编译器有何不同？

**答案：**

这两种编译器都将`IL`代码转换为原生代码。但你已经知道，对于`JIT`编译器来说，编译时间也是运行时的一部分，因为这种编译发生在程序运行时。

相反，`AOT`编译通常发生在程序执行之前的不同机器上。因此，`AOT`工具链可以完全专注于代码优化，而不是编译时间。

## 1.T9 什么是程序集？

**答案：**

它是一个`.dll`或`.exe`文件，可能包含一组 API 集合，可供应用程序（或其他程序集）使用。

**注意**

我在之前的问答中已经涵盖了最常见的术语。但还有许多其他术语，你可能想了解它们。因此，我建议你访问[`https://docs.microsoft.com/en-us/dotnet/standard/glossary#implementation-of-net`](https://docs.microsoft.com/en-us/dotnet/standard/glossary%2523implementation-of-net)。在这里你还会看到 .NET 始终完全大写，从不写成“.Net”。

## C# 中的初步概念

## 1.T10 你能区分项目和解决方案吗？

**答案：**

项目包含可执行文件和库（通常）以构成一个应用程序或模块。在 C# 中，其扩展名为`.csproj`（例如，控制台应用程序、类库、Windows 窗体应用程序等）。

解决方案是一个占位符，包含不同但逻辑相关的项目。其扩展名为`.sln`。（例如，一个解决方案可以同时包含一个控制台应用程序项目和一个 Windows 窗体项目）。

## 1.T11 `using System` 有什么意义？

**答案：**

它允许你访问`System`命名空间中定义的所有类（但不包括其子命名空间中的类）。

## 1.T12 如何在`float`、`double`和`decimal`数据类型之间进行选择？

**答案：**

如果你在应用程序（例如处理财务计算或利率的应用程序）中需要更高的精度，请使用`decimal`数据类型。但是，当优化性能或最小化存储比精度更重要时，你可以使用`double`（或`float`）数据类型。

[`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types)上的在线文档说明如下：

> *然而，除了计算最密集的应用程序外，任何性能差异都不会被注意到。避免使用 decimal 的另一个可能原因是为了最小化存储需求。例如，ML.NET 使用 float，因为对于非常大的数据集，4 字节和 16 字节之间的差异会累积起来。*

**作者注：** C# 类型`float`、`double`和`decimal`分别代表 .NET 类型`System.Single`、`System.Double`和`System.Decimal`。所有这些浮点数值类型都用于表示实数，其默认值为 0。

## 1.T13 “如果你在应用程序（例如处理财务计算或利率的应用程序）中需要更高的精度，请使用`decimal`数据类型。”你能用一个程序解释这个说法吗？

**答案：**

`float`和`double`数据类型最适合以 2 为基数的数字。但`decimal`数据类型用于以 10 为基数的数字。因此，如前所述，当你的计算（例如财务计算）对舍入误差非常敏感时，你应该选择 decimal。为了理解这一点，请考虑以下代码：

```
var b = 6;
decimal flag1 =(decimal) 10.0 / b;
double flag2 = 10.0/ b;
float flag3 = (float)10.0 / b;
Console.WriteLine(flag1);
Console.WriteLine(flag2);
Console.WriteLine(flag3);
```

现在编译并运行此代码。你将看到以下输出：

```
1.6666666666666666666666666667
1.6666666666666667
1.6666666
```

## 1.T14 条件运算符是左结合还是右结合？

**答案：**

它是右结合的。因此，`e1 ? e2 : e3 ? e4 : e5`类型的表达式被计算为`e1 ? e2 : (e3 ? e4 : e5)`。

## 1.T15 请说出 C# 中不同类型的迭代语句。为什么我们需要这些语句？

**答案：**

`while`、`do`、`for`和`foreach`是 C# 中迭代语句的例子。

这些语句对于创建循环很有用。或者，它们帮助你重复执行一个代码块。

## 1.T16 你如何区分`while`循环和`do-while`循环？

**答案：**

对于`do-while`循环，条件在循环结束时检查。因此，即使条件为假，`do-while`循环也至少执行一次。相反，如果条件为假，`while`循环根本不会执行。所以，你可以说`do-while`循环执行一次或多次，而`while`循环执行零次或多次。

考虑以下程序并注意输出以理解它们之间的区别：



```csharp
Console.WriteLine("***示例：do-while 循环***");
int j = 1;
do
{
Console.WriteLine($"循环内部：j 现在是 {j}");
j++;
} while (j < 1);
Console.WriteLine($"循环外部：j 的最终值是 {j}");
Console.WriteLine("\n***示例：while 循环***");
j = 1;
while (j < 1)
{
Console.WriteLine($"循环内部：j 现在是 {j}");
j++;
};
Console.WriteLine($"循环外部：j 的最终值是 {j}");
```

当你运行这段代码时，会得到以下输出：

```
***示例：do-while 循环***
循环内部：j 现在是 1
循环外部：j 的最终值是 2
***示例：while 循环***
循环外部：j 的最终值是 1
```

## 要点记忆

有时 `do-while` 循环也被称为 `do` 循环。但我想让你注意，如果你使用了 `do{..}` 而没有 `while{..}`，C# 编译器会引发以下错误：`CS1003 Syntax error, 'while' expected`。

## 1.T17 什么是 `foreach` 循环？

**答案：**

我们使用 `foreach` 语句来遍历可枚举对象中的每个元素。简单来说，这意味着我们考虑的是实现了 `System.Collections.IEnumerable` 或 `System.Collections.Generic.IEnumerable<T>` 接口的类型。例如，字符串数据类型就是可枚举的。因此，我们可以枚举字符串中的字符。以下是一个示例代码：

```csharp
string text = "hello";
Console.WriteLine($"字符串 \"hello\" 包含以下字符：");
foreach (char c in text)
{
Console.WriteLine(c);
}
```

这段代码可以产生以下输出：

```
字符串 "hello" 包含以下字符：
h
e
l
l
o
```

**作者注：** 字符串数据类型将在第 2 章中详细讨论。你可能已经注意到我是如何使用转义序列（反斜杠后跟双引号）在控制台中打印双引号的。

## 1.T18 如何在 `for` 循环和 `foreach` 循环之间进行选择？

**答案：**

我看到过一些讨论，开发者声称 `for` 循环稍快一些。然而，为了简化区分，以下是我的观点：

* 如果你在处理集合并且不想操心索引，请使用 `foreach` 循环。它更容易编写，并且你不需要为操作设置任何边界。
* 如果你想使用、打印或访问每隔一个或两个的元素（或任何类似的操作），`for` 循环会更方便。
* `for` 循环可以处理其他数据，并且不限于集合。

为了理解这些建议，让我们检查以下代码段：

```csharp
List list = new () { 1, 2, 3,4,5 };
Console.WriteLine("执行 'foreach' 循环：");
foreach (int index in list)
{
Console.WriteLine("\t" + index);
}
Console.WriteLine("执行 'for' 循环：");
for (int index = 0; index < list.Count; index++)
{
Console.WriteLine("\t" + list[index]);
}
```

这段代码产生以下输出：

```
执行 'foreach' 循环：

执行 'for' 循环：

```

你可以看到我使用 `for` 循环和 `foreach` 循环创建了类似的操作。现在请注意，如果你想打印像 1,3,5 这样的值（或任何你喜欢的特定顺序），使用 `for` 循环编写代码更容易，我只需要更改 `for` 循环的增量部分，如下所示（即，使用 `i+=2` 代替 `i++`）：

```csharp
for (int i = 0; i < list.Count; i+=2)
```

> **注意：** 集合是高级概念。如果你对此没有任何概念，最好暂时跳过这个问题。你可以稍后学习集合再回到这里。

## 1.T19 请说出 C# 中不同类型的跳转语句。为什么我们需要这些语句？

**答案：**

`break`、`continue`、`return`、`goto` 和 `throw` 是 C# 中的跳转语句。这些语句用于无条件地转移控制权。

## 编程技能

通过以下问题，你可以测试自己在 C# 中的编程技能。请注意，如果我没有提及命名空间，则假定程序的所有部分都属于同一个命名空间。



### 基础编程概念

**1.P1 你能编译以下代码吗？**

```
Console.WriteLine("Hello");
class A
{
// 一些代码
}
class A
{
// 一些代码
}
```

**答案：**

不能。你会收到以下编译时错误：

```
CS0101   命名空间“”已包含“A”的定义
```

**解释：**

在同一个命名空间中，你不能声明多个同名的类。如果你想为类使用相同的名称，可以将它们放在不同的命名空间中。示例如下：

```
Console.WriteLine("Hello");
class A
{
// 一些代码
}
namespace AnotherNamespace
{
class A
{
// 一些代码
}
}
```

**1.P2 预测以下代码段的输出：**

```
int flag1 = 1, flag2 = 1;
Console.WriteLine($"当前，flag1 的值为：{flag1++}");
Console.WriteLine($"当前，flag2 的值为：{++flag2}");
```

**答案：**

这段代码可以成功编译并运行。你会得到以下输出：

```
当前，flag1 的值为：1
当前，flag2 的值为：2
```

**解释：**

你已经看到了单目运算符的用法：前缀递增和后缀递增。`++flag` 的结果是操作后 `flag` 的值（即先递增，因此称为前递增），而 `flag++` 的结果是操作前 `flag` 的值（即后递增，因此称为后递增）。

**1.P3 预测以下代码段的输出：**

```
Console.WriteLine($"int 的最大值为：{int.MaxValue}");
Console.WriteLine($"int 的最小值为：{int.MinValue}");
int flag = int.MaxValue;
Console.WriteLine($"当前，flag 的值为：{flag}");
flag++;
Console.WriteLine($"后递增后，flag 的值为：{flag}");
```

**答案：**

你会得到以下输出：

```
int 的最大值为：2147483647
int 的最小值为：-2147483648
当前，flag 的值为：2147483647
后递增后，flag 的值为：-2147483648
```

**解释：**

此示例中的 `MaxValue` 和 `MinValue` 帮助你验证 `int` 类型的最大和最小可能值。因此，输出的前两行很容易理解。但当你注意到输出的最后一行时，情况就变得有趣了。

为什么会发生这种情况？答案是，对整数类型进行算术运算的结果可能会静默溢出，而你可能对此毫无察觉，因为你没有看到任何异常消息。这里我演示了这样一个案例：当一个整数值已经包含最大可能值时，我将其增加了 1。这个加法运算的结果导致你得到了最小的可能 `int` 值。

那么，如果你想小心处理，应该怎么做呢？你可以像下面这样使用 `checked` 关键字：

```
// 前面的代码已省略
int flag = int.MaxValue;
Console.WriteLine($"当前，flag 的值为：{flag}");
checked
{
flag++;
Console.WriteLine($"后递增后，flag 的值为：{flag}");
}
```

结果，当你执行前面的代码段时，你会看到异常，如下所示：

```
当前，flag 的值为：2147483647
未处理的异常。System.OverflowException: 算术运算导致溢出。
```

**作者注：** `unchecked` 运算符可用于相反的目的。

**1.P4 在前面的代码中**（1.P3 **），我看到默认情况下没有异常消息。所以，我不理解为什么需要 `unchecked` 运算符。你能解释一下吗？**

**答案：**

官方文档在 [`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/checked`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/checked) 中确认，溢出检查可以通过编译器选项、环境配置或 `checked` 关键字启用。因此，当你在 **Visual Studio 的高级生成设置** 中使用编译器选项时，如图 1-2 所示，你会在类似上下文中默认对所有可能的表达式启用溢出检查。

![](img/527480_1_En_1_Fig2_HTML.jpg)

页面某部分的截图。左侧面板显示了一个展开的生成部分，其中高级选项被高亮显示。在主页面中，一个箭头指向算术溢出部分的复选框。其下方是确定性部分的复选框。

图 1-2

为程序中的算术表达式启用溢出检查

现在假设你需要对少量表达式禁用溢出检查。那么，与其对所有表达式禁用溢出检查，不如对这些少数表达式使用 `unchecked` 运算符。

**1.P5 你能编译以下代码吗？**

```
byte flag1 = 1;
byte flag2 = 2;
byte flag3 = flag1 + flag2;
Console.WriteLine($"flag3 的值为：{flag3}");
```

**答案：**

不能。你会收到以下编译时错误：

```
CS0266   无法将类型“int”隐式转换为“byte”。存在一个显式转换（是否缺少强制转换？）
```

**解释：**

请参阅官方说明 [`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types)。你可以看到 `byte` 是“无符号 8 位整数”，而 `int` 是“有符号 32 位整数”。小尺寸整数（8 位和 16 位整数类型）没有自己的算术运算符。如果需要，C# 可以隐式地将它们转换为更大的类型以支持操作。但是，如果你尝试将结果赋值回小整数类型，你会看到编译时错误。

关于 C# 中的算术运算符，官方文档在 [`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/arithmetic-operators`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/arithmetic-operators) 中说明如下：

> *对于整数类型，这些运算符（除 ++ 和 -- 运算符外）是为 int、uint、long 和 ulong 类型定义的。当操作数是其他整数类型（sbyte、byte、short、ushort 或 char）时，它们的值会转换为 int 类型，这也是操作的结果类型。*

那么，对于 1.P5 中的代码，补救措施是什么？你可以像下面这样应用显式强制转换：

```
byte flag3 = (byte)(flag1 + flag2); // 正确
```

**作者注：** 官方文档还指出，当操作数是不同的整数或浮点类型时，如果存在最接近的包含类型，它们的值会转换为该类型。这些信息有助于你理解某些代码段。

**1.P6 你能编译以下代码段吗？**

```
Console.WriteLine($"5.25/0.0 = {5.25 / 0.0}");
Console.WriteLine($"1.27/-0 = {1.27 / -0.0}");
Console.WriteLine($"0/-2.5 = {0 / -2.5}");
Console.WriteLine($"0.0/0.0 = {0.0 / 0.0}");
Console.WriteLine($"0/5 = {0/5}");
Console.WriteLine($"-0.0 = {-0.0}");
Console.WriteLine($"-0.0f = {-0.0f}");
Console.WriteLine($"double.PositiveInfinity = {double.PositiveInfinity}");
Console.WriteLine($"-5*PositiveInfinity = {-5 * double.PositiveInfinity}");
Console.WriteLine($"float.PositiveInfinity = {float.PositiveInfinity}");
```

**答案：**

是的，这段代码可以成功编译并运行。你会得到以下输出：

```
5.25/0.0 = ∞
1.27/-0 = -∞
0/-2.5 = -0
0.0/0.0 = NaN
0/5 = 0
-0.0 = -0
-0.0f = -0
double.PositiveInfinity = ∞
-5*PositiveInfinity = -∞
float.PositiveInfinity = ∞
```

**解释：**



我已经展示了这个例子，以提醒你可以在程序输出中看到负无穷大或负零。在 C# 编程中，`float`和`double`类型可以有一些特殊值：`NaN`（非数字）、`+∞`、`-∞`和`-0`。某些操作可以产生这些特殊值。你已经看到了一些这样的操作。例如，你可以看到用非零数除以零会产生一个无穷值。在这种情况下，只有当分子和分母符号相同时，结果符号才为正。你还可以看到常量`-0.0`和`-0.0f`都显示了特殊值`-0`。

现在，图 1-3 显示了 Visual Studio IDE 中`Double`类的部分快照，以便你可以看到它用于这些特殊值的一些常量。

![](img/527480_1_En_1_Fig3_HTML.jpg)

一个窗口显示了`E`、`Epsilon`、`MaxValue`、`MinValue`、`NaN`、`NegativeInfinity`、`NegativeZero`、`Pi`、`PositiveInfinity`和`Tau`的特殊值。

**图 1-3** C# 内置`Double`类中的特殊值

你可以看到`Double`类具有特定的常量，例如`NaN`、`PositiveInfinity`、`NegativeInfinity`等。注意`float`和`double`类型遵循 IEEE 754 格式类型的规范对你很有用。从图 1-3 的下半部分，通过查看命名约定，你可以得到这个提示。

**1.P7 你能编译以下代码吗？**

```
Console.WriteLine($"5/0 = {5 / 0}");
```

**答案：**

不能。你将收到以下编译时错误：

```
CS0020   Division by constant zero
```

**1.P8 你能编译以下代码吗？**

```
int b = 0;
Console.WriteLine($"5/0 = {5 / b}");
```

**答案：**

这段代码可以编译，但你会得到以下运行时错误：

```
Unhandled exception. System.DivideByZeroException: Attempted to divide by zero.
```

**作者注：** 如果你将`b`声明为常量，那么你可以在编译时捕获此错误（类似于 1.P7）。第 8 章专门讨论异常处理。

### 选择语句

**1.P9 预测以下代码段的输出：**

```
Console.WriteLine("---Use of an if-else chain.---");
int input = 7;
if (input % 2 == 0)
{
Console.WriteLine($"{input} is an even number.");
}
else
{
Console.WriteLine($"{input} is an odd number.");
}
```

**答案：**

你已经看到了`if-else`链的简单用法。在这种情况下，你将得到以下输出：

```
---Use of an if-else chain.---
7 is an odd number.
```

**1.P10 你能编译以下代码吗？**

```
CheckNumber(25.5);
CheckNumber(125.5);
CheckNumber(10.000);
void CheckNumber(double number)
{
switch (number)
{
case double.NaN:
Console.WriteLine($"{number} is not a number.");
break;
case = 10.0:
Console.WriteLine($"{number} is greater than or
equal to 10.0");
break;
}
}
```

**答案：**

可以，这段代码可以编译并成功运行。但你会看到以下警告：

```
CS0162   Unreachable code detected
```

一旦你运行这段代码，你将得到以下输出：

```
25.5 is greater than or equal to 10.0
125.5 is greater than or equal to 10.0
10 is greater than or equal to 10.0
```

**解释：**

这个程序演示了以下重要点：

*   你不应该假设`default` case 必须放在`switch`块的末尾。然而，这是一种标准做法，因为（如果需要）这个 case 会在最后被评估。官方文档（[`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements)）也这样说：

> *`default` case 可以出现在`switch`语句中的任何位置。无论其位置如何，`default` case 总是最后被评估，并且仅当所有其他 case 模式都不匹配时才会被评估。*

*   为什么你会看到警告？对于数字`10.000`，`default` case 和`case >= 10.0`都满足匹配条件。但根据语言文档，`default` case 仅在其他 case 模式不匹配时才被评估。所以，你看到的是对应于 case 模式`case >= 10.0`的输出语句。

因此，如果你从这个 case 中移除等号（`=`）并使用`case > 10.0`而不是`case >= 10.0`，你将不会看到这个警告，并且输出的最后一行将会改变。这是因为这次提供的数字仅满足`default` case 的条件。以下是相应的输出：

```
25.5 is greater than or equal to 10.0
125.5 is greater than or equal to 10.0
```

**10 is equal to 10.0**

**1.P11 你能编译以下程序吗？**

```
CheckNumbers(5,23);
CheckNumbers(12,5+7);
CheckNumbers(-7,239);
void CheckNumbers(int num1,int num2)
{
switch (num1,num2)
{
case ( > 0, > 0) when num1 != num2:
Console.WriteLine($"{num1} and {num2} are unequal
positive numbers.");
break;
case ( > 0, > 0):
Console.WriteLine($"{num1} and {num2} are the same
positive numbers.");
break;
default:
Console.WriteLine($"At least one of {num1} or
{num2} is 0 or negative.");
break;
}
}
```

**答案：**

可以，这个程序可以编译并成功运行。你将得到以下输出：

```
5 and 23 are unequal positive numbers.
12 and 12 are the same positive numbers.
At least one of -7 or 239 is 0 or negative.
```

**解释：**

这里你看到了一个在`switch`块内使用 case guard（它是一个布尔表达式）的例子。当 case 模式不足以表达条件时，这很有用。基本上，这是一个必须与匹配模式一起满足的附加条件。你可以在`when`关键字之后指定一个 case guard，如此程序所示。

**1.P12 你能编译以下代码吗？**

```
EvaluateNumber(5);
EvaluateNumber(125);
EvaluateNumber(-2);
void EvaluateNumber(int num)
{
switch (num)
{
case >100:
Console.WriteLine($"{num} is greater than 100.");
break;
case > 5:
Console.WriteLine($"{num} is greater than 5.");
// break;
default:
Console.WriteLine($"{num} is less than 5.");
break;
}
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS0163   Control cannot fall through from one case label ('case > 5:') to another
```

**解释：**

在撰写本文时，C# 编译器不允许控制权在`switch`语句中从一个`switch`部分贯穿到下一个部分。通常你在每个`switch`部分的末尾使用`break`语句。有时你也会看到使用`return`、`goto`和`throw`语句将控制权传递出`switch`语句。

**1.P13 你能编译以下代码吗？**

```
ShowNumber(5);
ShowNumber(125);
ShowNumber(-2);
void ShowNumber(int num)
{
switch (num)
{
case < 5:
case < 50:
case < 100:
Console.WriteLine($"{num} is less than 100.");
break;
default:
Console.WriteLine($"{num} is greater than or equal
to 100.");
break;
}
}
```

**答案：**

可以，这段代码可以编译并成功运行。你将得到以下输出：

```
5 is less than 100.
125 is greater than or equal to 100.
-2 is less than 100.
```

**解释：**

你不应该将其与前一个程序混淆。C# 编译器允许你为一个`switch`语句的一个部分指定多个 case 模式。因此，这个程序可以编译并运行。但是，如果你使用类似下面的代码（更改部分以粗体显示）：

```
// The previous code skipped
void ShowNumber(int num)
{
switch (num)
{
case < 5:
case < 50: Console.WriteLine("Some statements.");
case < 100:
Console.WriteLine($"{num} is less than 100.");
break;
default:
Console.WriteLine($"{num} is greater than or equal
to 100.");
break;
}
}
```

你将看到编译时错误：

```
CS0163   Control cannot fall through from one case label ('case < 50:') to another
```



### 三元运算符

**1.P14 预测以下代码段的输出结果：**

```
int flag = 7;
string output= flag<3?"less than 3":"greater than 3";
Console.WriteLine($"{flag} is {output}");
```

**答案：**

你已经看到了条件运算符（`?:`）的简单用法。它也被称为三元运算符，因为它需要三个操作数。它计算一个布尔表达式，并根据该表达式的结果是 `true` 还是 `false`，返回两个表达式之一的结果。使用时，采用以下形式：

`expression? true_case: false_case`

这里，如果 `expression` 的条件为 `true`，则计算 `true_case`；否则，计算 `false_case`。

由于该程序中的布尔表达式结果为 `false`，你将得到以下输出：

```
7 is greater than 3
```

**作者注：** 条件表达式随着时间的推移变得越来越有用。例如，从 C# 7.2 开始，条件 `ref` 表达式更加灵活：你可以使用此类表达式有条件地分配 `ref local` 或 `ref readonly` 局部变量。从 C# 9.0 开始，条件表达式也支持目标类型推断。本书才刚刚开始，我们尚未涉及高级概念。因此，我倾向于在此跳过这些讨论。如果你感兴趣，可以快速浏览一下条件表达式的这些新功能，详见 [`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/conditional-operator`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/conditional-operator)。

### 迭代语句

**1.P15 以下是一个使用 `while` 循环的代码段：**

```
int i = 0;
while (i < 3)
{
Console.WriteLine($"The current value: {i}");
i++;
}
```

**你能写出一个等价的 `for` 循环吗？**

**答案：**

示例如下：

```
for (int j = 0; j < 3; j++)
{
Console.WriteLine($"The current value: {j}");
}
```

在每种情况下，你都会看到以下输出：

```
The current value: 0
The current value: 1
The current value: 2
```

**1.P16 以下代码能编译通过吗？**

```
for (int k1 = 0; ; k1++)
{
Console.WriteLine($"The current value: {k1}");
}
```

**答案：**

可以，但你会陷入无限循环。

**1.P17 以下代码能编译通过吗？**

```
for (int k2 = 0; k2 < 3; )
{
Console.WriteLine($"The current value: {k2}");
}
```

**答案：**

可以，但你会再次陷入无限循环。

**1.P18 预测以下代码段的输出结果：**

```
for (int k = 0; k < 8; k+=3)
{
Console.WriteLine($"The current value: {k}");
}
```

**答案：**

这段代码可以成功编译并运行。你将得到以下输出：

```
The current value: 0
The current value: 3
The current value: 6
```

**解释：**

每次循环执行时，`k` 的值增加 3。上限设置为 8。因此，你会看到这些值：`0`、`0+3=3`、`3+3=6`。

**1.P19 以下代码能编译通过吗？**

```
int i = 5;
while (i)
{
Console.WriteLine($"i is now {i}");
i++;
}
```

**答案：**

不能。在 C# 编程中，不允许这种编码方式。你将收到以下编译时错误：

```
CS0029   Cannot implicitly convert type 'int' to 'bool'
```

**1.P20 以下代码能编译通过吗？**

```
int i = 5;
while ()
{
Console.WriteLine($"i is now {i}");
i++;
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS1525   Invalid expression term ')'
```

**1.P21 以下代码能编译通过吗？**

```
int j = 0, m = 0;
while (true)
{
Console.WriteLine($"j is now {j}");
m++;
}
```

**答案：**

可以，但你会再次陷入无限循环。

**解释：**

`while` 语句的布尔表达式始终为 `true`，因此循环无法终止。

**1.P22 以下代码能编译通过吗？**

```
int flag = 1;
while (flag != 3)
{
Console.WriteLine($"flag is now {flag}");
flag++;
if (flag == 2)
goto level_1;
}
flag = 50;
Console.WriteLine($"flag is now {flag}");
level_1:
flag = 100;
Console.WriteLine($"flag is now {flag}");
```

**答案：**

这段代码可以成功编译并运行。你将得到以下输出：

```
flag is now 1
flag is now 100
```

**解释：**

当变量 `flag` 变为 2 时，它会跳转到 `level_1`。在那里，它为 `flag` 变量设置了一个新值 (100)，并最终打印此信息。因此，你在这里看到了一个 `goto` 语句的示例。

**1.P23 以下是一个使用 `while` 循环的代码段：**

```
int i = 0;
while (i < 3)
{
Console.WriteLine($"The current value: {i}");
i++;
}
```

**你能使用 `goto` 语句写出一个等价的程序吗？**

**答案：**

示例如下：

```
int k = 0;
level_2:
Console.WriteLine($"The current value: {k}");
k++;
if (k < 3) goto level_2;
```

在每种情况下，你都会看到以下输出：

```
The current value: 0
The current value: 1
The current value: 2
```



### 跳转语句

**1.P24 以下代码能编译通过吗？**

```
DummyMethod(true);
void DummyMethod(bool b)
{
b = false;
goto level_3;
}
level_3:
Console.WriteLine("Reached to the level_3");
```

**答案：**

不能。你会收到以下编译时错误：

```
CS0159   No such label 'level_3' within the scope of the goto statement
```

**解释：**

当 `goto` 语句引用的标签 `level_3` 未放置在 `goto` 语句的作用域内时，就会出现此编译时错误。

**注意事项**

要跳出嵌套循环或在 `switch` 语句内部转移控制权，可以使用 `goto` 语句。但通常，我会尽量避免在程序中使用这些语句。微软也向 C++ 和 C# 程序员推荐同样的做法。对于 C++ 程序员，微软指出（参见 [`https://docs.microsoft.com/en-us/cpp/cpp/goto-statement-cpp?view=msvc-170`](https://docs.microsoft.com/en-us/cpp/cpp/goto-statement-cpp%253Fview%253Dmsvc-170) ）：

> *良好的编程风格是尽可能使用 break、continue 和 return 语句，而不是 goto 语句。然而，由于 break 语句只能退出循环的一层，你可能需要使用 goto 语句来退出深层嵌套的循环。*

对于 C# 程序员，微软指出（参见 [`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/statements/jump-statements#the-goto-statement`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/statements/jump-statements#the-goto-statement) ）：

> *在处理嵌套循环时，考虑将不同的循环重构为不同的方法。这可能会产生更简单、更易读的代码，而无需使用 goto 语句。*

**1.P25 如何区分 `break` 语句和 `continue` 语句？**

**答案：**

`break` 语句终止最近的封闭迭代语句（或 `switch` 语句），而 `continue` 语句则开始最近的封闭迭代语句的新一次迭代。为了更好地理解这一点，让我们运行一个程序。首先，我们将使用 `break` 语句。在下次运行时，我们将用 `continue` 语句替换 `break` 语句。以下是代码片段：

```
Console.WriteLine("***Illustration: break vs continue ***");
int i = 1;
while (i != 5)
{
Console.WriteLine($"Now, i= {i}");
i++;
if (i == 4)
{
Console.WriteLine(" Entered inside if loop");
break;
//continue;
}
}
```

运行此代码时，你将看到以下输出：

```
***Illustration: break vs continue ***
Now, i= 1
Now, i= 2
Now, i= 3
Entered inside if loop
```

现在，将 `break` 语句替换为 `continue` 语句并再次运行程序。这次你将看到以下输出（注意粗体部分的变化）：

```
***Illustration: break vs continue ***
Now, i= 1
Now, i= 2
Now, i= 3
Entered inside if loop
Now, i= 4
```

**作者注：** `throw` 语句的使用将在第 8 章讨论。`return` 语句的使用将在本书的多个代码片段中展示。因此，本节不再单独讨论它们。

### `var` 关键字的使用

**1.P26 以下代码能编译通过吗？**

```
var i = 25;
var j1 = 25.5f;
var j2 = 25.5;
var j3 = 25.5M;
var k = 'c';
var l = "hello";
Console.WriteLine($"The type of i is {i.GetType()}");
Console.WriteLine($"The type of j1 is {j1.GetType()}");
Console.WriteLine($"The type of j2 is {j2.GetType()}");
Console.WriteLine($"The type of j3 is {j3.GetType()}");
Console.WriteLine($"The type of k is {k.GetType()}");
Console.WriteLine($"The type of l is {l.GetType()}");
```

**答案：**

可以，这段代码可以成功编译并运行。你将得到以下输出：

```
The type of i is System.Int32
The type of j1 is System.Single
The type of j2 is System.Double
The type of j3 is System.Decimal
The type of k is System.Char
The type of l is System.String
```

**解释：**

你已经看到了 `var` 类型的用法。你可以用它来声明一个隐式类型变量，该变量根据初始值指定变量的类型。这个程序也展示了 `var` 类型声明可用于确定隐式类型的局部变量。请记住以下几点：

*   对于 `double` 类型变量，我们使用不带后缀或带 `d` 或 `D` 后缀的字面量。
*   对于 `float` 类型变量，我们使用带 `f` 或 `F` 后缀的字面量。
*   对于 `decimal` 类型变量，我们使用带 `m` 或 `M` 后缀的字面量。
*   `float` 是 .NET 类型 `System.Single` 的别名。

