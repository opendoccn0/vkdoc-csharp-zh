# 15. 杂项

欢迎来到本书的最后一章。你已经看到了 C# 10 及其先前版本中的许多有趣特性。在撰写本文时，C# 11 预览版也已新近可用。那么，让我们来看看 C# 的一些最新特性。此外，我们还将涵盖一些不适合放在前面章节中的重要主题，这些主题可以帮助你在未来编写更好的程序。本章涵盖以下主题：

*   C# 中的一些最新变化（我将把讨论限制在本书前 14 章讨论过的主题内）

*   带有弃元模式的 `switch` 表达式

*   分部类和方法

*   运算符重载

*   记录类型的简要使用

现在让我们回顾并测试你对这些主题的理解。

## 理论概念

本节包含关于杂项主题的理论问题和答案。

### 预览概念

**15.T1 *预览* 功能是什么意思？**

**答案：**

预览功能并非正式发布供广泛使用。它们是为那些希望提前体验、进行一些实验并提供反馈的客户提供的。通常，在测试它们之前，你需要更改一些设置。如果预览功能的整体客户反馈不令人满意，该功能可能会在预览阶段停留更长时间。

例如，我在 15.P1 中使用了以下设置，你很快将在“编程技能”部分看到：

```
<Exe>
<net7.0>
<enable>
<preview>
<enable>
```

**15.T2 *预览通道* 是什么意思？**

**答案：**

在特定时间，你可能会在以下任一通道上工作：

*   预览通道

*   当前通道

*   长期支持通道 (LTSC)

需要在广泛使用前进行测试的即将推出的功能位于预览通道。当这些功能稳定后，它们会被移至当前通道。顾名思义，LTSC 使开发团队能够在特定时间内获得微软的支持。通常，这适用于那些无法像微软建议的那样快速为其客户采用产品更新的大型组织。具体来说，[`https://docs.microsoft.com/en-us/visualstudio/productinfo/vs-servicing`](https://docs.microsoft.com/en-us/visualstudio/productinfo/vs-servicing) 上的文档说明如下：

*   LTSC 使团队能够在发布后长达 18 个月内获得对某个次要版本的支持。

*   LTSC 版本会接收安全更新和错误修复，但不会添加额外的新功能。

### 运算符重载

**15.T3 你能在 C# 中重载运算符吗？**

**答案：**

是的。但需要遵循某些规则。请注意以下几点：

*   你使用 `operator` 关键字来声明一个运算符。关键字 `operator` 后跟运算符符号。示例如下：

    ```
    Class Sample
    {
    public static Sample operator ++(Sample sample)
    {
    // 一些代码
    }
    // 省略了一些其他代码
    }
    ```

*   运算符声明必须满足以下规则：

    *   必须同时包含 `public` 修饰符和 `static` 修饰符。

    *   运算符（一元和二元）的至少一个输入参数的类型必须为 `T` 或 `T?`，其中 `T` 是包含该运算符声明的类型。

*   此外，并非所有运算符都可以重载。让我列举一些你之前见过的。例如，你不能重载 `default`、`delegate`、`new`、`switch`、`typeof` 和 `with` 运算符。

*   某些运算符需要成对重载。例如：

    *   `==` 和 `!=` 运算符

    *   `<` 和 `>` 运算符

    *   `<=` 和 `>=` 运算符

注意

你可以从 [`https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/operator-overloading`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/operator-overloading) 了解更多关于运算符重载的信息。

**15.T4 在我看来，当有人使用运算符重载重载矛盾的操作时，任何人都可能滥用这个概念；例如，我可以使用 `++` 运算符来递减某些东西。这是正确的吗？**

**答案：**

这就是为什么你需要小心。你不应该实现任何此类操作而导致糟糕的设计。此外，你必须注意，C# 不允许我们重载所有运算符。

### 分部类与分部方法

**15.T5 什么是分部类？**

**答案：**

当你将一个类定义拆分为多个部分（或文件）时，就称之为*分部类*。对于方法、结构或接口，你也可以进行同样的操作。微软确保在编译应用程序时，所有部分都会被合并。

要拆分一个类定义，你需要使用 `partial` 关键字修饰符。以下代码展示了一个将 `Sample` 类拆分为两部分的示例：

```
namespace Container
{
public partial class Sample
{
public void Method1()
{
// 一些代码
}
}
public partial class Sample
{
public int Method2()
{
// 一些代码
}
}
}
```

**15.T6 为什么需要分部类？**

**答案：**

假设你正在处理一个大型项目，并且类定义相对较大。因此，如果你将类拆分到不同的文件中，多个程序员就可以协同工作。在这种情况下，微软确保 Visual Studio 在使用 Windows 窗体时会采用这种方法。让我们查看来自 `https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/partial-classes-and-methods` 的完整注释：

> *在处理自动生成的源代码时，可以将代码添加到类中，而无需重新创建源文件。Visual Studio 在创建 Windows 窗体、Web 服务包装代码等时会使用这种方法。你可以创建使用这些类的代码，而无需修改由 Visual Studio 创建的文件。*

简而言之，你可以划分“所有者边界”；例如，UI 设计代码可以与业务逻辑代码分离。这样一来，开发人员可以专注于其中任何一个领域，但又能协同工作。

**15.T7 为什么需要分部方法？**

**答案：**

实际上，其用途是有限的。假设你有一个分部类，并且你将这个类的一个方法拆分为两部分（即，你现在有了分部方法）。在这种情况下，类的一部分可以包含方法的签名，而实际的实现可以在另一部分中提供。显然，你也可以在同一部分中提供实现。在此上下文中，请注意，在以下情况下，提供分部方法实现是可选的：

*   方法返回 `void`。

*   方法没有 `out` 参数。

*   方法没有可访问性修饰符。

*   方法不使用以下任何修饰符：`virtual`、`new`、`override`、`sealed` 或 `extern`。

微软（参考 15.T6 中提到的链接）表示，分部方法对于源代码生成器（可以提供实现）和可以生成样板代码的模板非常有用。

**注意**

使用分部类和方法有许多限制。例如，你不能将 `partial` 关键字应用于构造函数、终结器、重载运算符、属性声明或事件声明。此外，在撰写本文时，`partial` 修饰符不能用于委托或枚举声明。在本章中，你将研究几个关于分部类和分部方法的案例研究。如果你感兴趣，可以从 `https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/partial-classes-and-methods` 了解更多信息。

**15.T8 我看到人们已经开始使用记录类型，但你在本书中没有讨论它。这有什么特殊原因吗？我应该在什么时候使用记录类型？**

**答案：**

本书回顾了 C# 中在日常编程中使用的大部分重要特性和概念。为了将本书控制在合理的页数范围内，本书没有讨论记录类型以及其他概念，如异步编程和 LINQ 查询。如果你喜欢这本书，你很可能会在更新版中看到许多这样的讨论。

为了快速回答，让我提醒你，类和对象是面向对象编程的基础。你使用类来关注对象的职责和行为。你使用结构类型来存储可以高效复制的小型数据。C# 9 引入了记录类型，这是一种新的引用类型。你将其用于基于值的相等性和比较。

从 C# 10 开始，你还可以创建记录结构类型，将记录定义为值类型。当你希望一个足够小、可以高效复制的类型具有记录的特性时，这非常有用。

## 编程技能

通过以下问题，你可以测试自己在 C# 中的编程技能。这里我们重点关注预览功能、运算符重载、分部类和方法。请注意，如果我没有提到命名空间，你可以假定程序的所有部分都属于同一个命名空间。

### 预览功能

当你阅读本书时，其中一些或全部预览功能将包含在当前频道中。如果你仔细阅读这些预览功能的讨论，你将更好地了解将来如何测试预览功能。

#### 原始字符串字面量

**15.P1 预测以下代码段的输出：**

```
string language = "C#";
string version = "11";
string message = $"""
Hello reader! How are you?
{language} {version} is about to be released.
Raw string literals are available in version: {version}.
""";
Console.WriteLine(message);
```

**答案：**

如果你不启用预览功能选项，你将看到以下编译时错误：

```
CS8652   The feature 'raw string literals' is currently in Preview and *unsupported*. To use Preview features, use the 'preview' language version.
```

一旦你按照 Visual Studio IDE 的建议操作，你将收到以下输出：

```
Hello reader! How are you?
C# 11 is about to be released.
Raw string literals are available in version: 11
```

**解释：**

你已经看到了一个使用原始字符串字面量的示例。该字面量以至少三个双引号（`"""`）开头，并以相同数量的双引号结尾。

这种字符串字面量可以包含任意文本，包括空格、换行符、嵌入的引号和其他特殊字符，而无需使用转义序列。你可以看到，我在此示例中对原始字符串应用了字符串内插。

**附加说明：**

根据关于 C# 语言版本控制的在线指南，我在项目中添加了 `<LangVersion>preview</LangVersion>` 来测试预览功能。

请注意，`<EnablePreviewFeatures>True</EnablePreviewFeatures>` 也可以帮助你在这种情况下测试预览功能。这意味着，如果你使用以下代码段，该项目也可以编译和运行：

```
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net7.0</TargetFramework>
    <EnablePreviewFeatures>True</EnablePreviewFeatures>
    <LangVersion>preview</LangVersion>
  </PropertyGroup>
</Project>
```

这个设置是如何工作的？请阅读 `https://docs.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca2252` 上的微软指南。

> 你也可以在程序集或模块级别选择启用预览功能。这向分析器表明，程序集中希望使用预览类型，因此，此规则不会产生任何错误。这是使用预览依赖项的首选方式。要在整个程序集中启用预览功能，请在 `.csproj` 文件中设置 `EnablePreviewFeatures` 属性。

### 字符串插值中的换行支持

**15.P2 以下代码能编译吗？**

```
//int? score = 75;
int? score = 40;
//int? score = null;
string message = $"Score: {score} Remarks:  {
score switch
{
>= 60 => "First division",
>= 40 => "Second division",
_ => "Failed.",
}
}";
Console.WriteLine(message);
```

**答案：**

这段代码可以成功编译并运行。你将得到以下输出：

```
Score: 40 Remarks:  Second division
```

**解释：**

`{` 和 `}` 内部的字符可以跨越多行。微软引入此特性是为了让包含较长 C# 表达式的字符串插值更易读。你经常能在 `switch` 表达式和 LINQ 查询中看到它。

从 C# 8.0 开始，你可以看到 `switch` 表达式的身影。如果你对此不熟悉，让我为你展示一个等效的程序，它在语句上下文中展示了类似 `switch` 的语义。

```
//CheckNumber(75);
CheckNumber(40);
//CheckNumber(27);
void CheckNumber(double score)
{
switch (score)
{
case >= 60:
Console.WriteLine($"Score: {score} Remarks: First
division.");
break;
case >= 40:
Console.WriteLine($"Score: {score} Remarks: Second
division.");
break;
default:
Console.WriteLine($"Score: {score} Remarks:
Failed.");
break;
}
}
```

**作者注：** 我保留了一些注释行以便测试其余情况。你可以从 Apress 网站下载源代码后进行测试。

那么，这两种风格有什么区别呢？在新风格（即前面展示的 `switch` 表达式）中，你可以看到以下几点：

- 变量名出现在 `switch` 关键字之前。因此，我没有使用 `switch(score)`，而是使用了 `score switch`。

- 我没有使用 `case >=40:`，而只使用了 `>=`。这意味着 `case` 和 `:` 元素被替换成了 `=>`。

- 默认情况也被替换成了下划线（`_`）字符。基本上，我在这里使用了弃元模式。所以，如果你使用 `int? score = null;` 而不是 `int? score = 40;`，你会看到以下输出：`Score: Remarks: Failed.`

简而言之，这种新的 `switch` 语法更易读。结合字符串插值中的换行支持，你的代码将更易于阅读。

**要点提示**

弃元用于未赋值的值，它们充当占位符。从 C# 7.0 开始，它们就得到了支持。但你必须注意，`_` 也是一个有效的标识符。在受支持的上下文之外，`_` 可以被视为一个有效的变量。如果作用域内已存在名为 `_` 的标识符，那么将 `_` 用作独立的弃元可能会导致意外结果。

### 自动默认结构体

**15.P3 以下代码能编译吗？**

```
struct Employee
{
public string Name;
public int Id;
public Employee(string name, int id)
{
Name = name;
}
public override string ToString()
{
string emp = Name + " has ID " + Id;
return emp;
}
}
```

**答案：**

这段代码在 3.​P20（第 3 章）中会产生编译时错误。但 Visual Studio 预览版 17.3.0（预览版 1.1）允许你编译此代码。请注意，在 `Employee` 构造函数内部，我们没有初始化 ID；尽管如此，这段代码仍然可以编译。但现在你会看到以下预期的警告：

```
CS0649   字段 'Employee.Id' 从未被赋值，将始终使用其默认值 0
```

**解释：**

自动默认结构体是 Visual Studio 2022 版本 17.3 中新增的一项功能。它确保如果构造函数未初始化结构体类型的所有字段（或自动属性），这些字段将被初始化为其默认值。如果你还记得第 3 章中 3.​P16 和 3.​P20 的讨论，这将对你有所帮助。

### 静态抽象接口成员

**15.P4 以下代码能编译吗？**

```
Test.Show();
interface ITest
{
static abstract void Show();
}
class Test : ITest
{
public static void Show()
{
Console.WriteLine("Implementing a static abstract
method in an interface.");
}
}
```

**答案：**

如果你不在预览模式下测试此代码，你将看到以下错误：

```
CS8703   修饰符 'abstract' 在 C# 10.0 中对此项无效。请使用语言版本 'preview' 或更高版本。
```

一旦你启用项目文件来测试预览功能，代码将编译成功，并产生以下输出：

```
Implementing a static abstract method in an interface.
```

**解释：**

以下是微软的建议（`https://docs.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-11#static-abstract-members-in-interfaces`）：

> 接口中的静态抽象成员是一项运行时预览功能。你必须在项目文件中添加 `<EnablePreviewFeatures>True</EnablePreviewFeatures>`。

接着说明如下：

> 你可以在接口中添加静态抽象成员，以定义包含可重载运算符、其他静态成员和静态属性的接口。此功能的主要场景是在泛型类型中使用数学运算符。

**作者注：** 在 6.​P27 中，你看到了一个类似的程序。我在这里添加这个程序是为了将这些预览功能放在一起讨论。

#### 测试警告波 7

**15.P5 以下代码能编译吗？**

```
Console.WriteLine("---15.P5---");
public class testingwarningwave
{
// Some Code
}
```

**答案：**

这段代码可以编译，但你可能会看到以下警告信息：

```
CS8981   类型名称 'testingwarningwave' 仅包含小写 ASCII 字符
```

要看到此警告，你需要在项目文件中使用 `AnalysisLevel` 元素启用警告波，示例如下：

```
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net7.0</TargetFramework>
    <RootNamespace>_15.P5</RootNamespace>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <AnalysisLevel>preview</AnalysisLevel>
  </PropertyGroup>
</Project>
```

如果你不希望它仅作为警告出现，而是同时包含元素 `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`，你将看到一个编译时错误，如图 15-1 所示。

![](img/527480_1_En_15_Fig1_HTML.jpg)

一个标记为“错误列表”的页面。从下拉菜单中，选择了“整个解决方案”。行中有 1 个错误和 0 个警告通知。右上角是 0 条消息的通知。下方是一个包含 5 列和 1 行的表格。表头是代码、描述和项目，第一列和第二列的虚线三角形除外。

**图 15-1** 生成了一个编译时错误 (`CS8981`)

**附加说明：**

你也可以通过 UI 设置 `AnalysisLevel` 的值：右键单击项目，选择 *属性*，选择 *代码分析*，然后选择 *.NET 分析器*，如图 15-2 所示。

![](img/527480_1_En_15_Fig2_HTML.jpg)

页面的一部分。左侧面板显示了一个展开的代码分析部分。所有分析器下方的 .NET 分析器选项被高亮显示。在主页面中，一个箭头指向设置为“预览”的分析级别部分。用于“在生成时强制执行代码样式（实验性）”的复选框未选中，而用于“启用 .NET 分析器”的复选框已选中。

**图 15-2** 通过 Visual Studio UI 设置分析级别

### 运算符重载

**15.P6** 预测以下代码段的输出：

```
Sample sample1 = new(5);
Sample sample2 = new(7);
Console.WriteLine($"The sample1 contains {sample1}");
Console.WriteLine($"The sample2 contains {sample2}");
Console.WriteLine("\nTesting the unary operator ++ now.");
sample1++;
Console.WriteLine($"The sample1 contains {sample1}");
Console.WriteLine("\nTesting the binary operator + now.");
Sample sample3=sample1 + sample2;
Console.WriteLine($"The sample3 contains {sample3}");
class Sample
{
int _flag;
public Sample(int flag)
{
_flag = flag;
}
public static Sample operator ++(Sample sample)
{
sample._flag++;
return sample;
}
public static Sample operator +(Sample sample1,
Sample sample2)
{
return new Sample(sample1._flag + sample2._flag);
}
public override string ToString()
{
return $"the value: {_flag}";
}
}
```

**答案：**

这段代码可以编译并成功运行。你将得到以下输出：

```
The sample1 contains the value: 5
The sample2 contains the value: 7
Testing the unary operator ++ now.
The sample1 contains the value: 6
Testing the binary operator + now.
The sample3 contains the value: 13
```

**解释：**

该程序展示了你可以重载一元运算符（`++`）以及二元运算符（`+`）。

**15.P7** 你能编译以下代码吗？

```
Sample sample1 = new(5);
Console.WriteLine($"Inside sample1, {sample1}");
class Sample
{
int _flag;
public Sample(int flag)
{
_flag = flag;
}
public static void operator ++(Sample sample)
{
sample._flag++;
}
public override string ToString()
{
return $"current value is {_flag}";
}
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS0448   The return type for ++ or -- operator must match the parameter type or be derived from the parameter type
```

**解释：**

微软官方说明如下（参见 [`https://docs.microsoft.com/en-us/dotnet/csharp/misc/cs0448?f1url=%3FappId%3Droslyn%26k%3Dk(CS0448)`](https://docs.microsoft.com/en-us/dotnet/csharp/misc/cs0448%253Ff1url%253D%253FappId%253Droslyn%2526k%253Dk%2528CS0448%2529) ）：

> 当你重写 `++` 或 `--` 运算符时，它们必须返回与包含类型相同的类型，或者返回一个派生自包含类型的类型。

**15.P8** 你能编译以下代码吗？

```
Console.WriteLine("---15.P8---");
// Some code
class Sample
{
int _flag;
public Sample(int flag)
{
_flag = flag;
}
public static void operator +(Sample sample1,
Sample sample2)
{
// Some code
}
public override string ToString()
{
return $"current value is {_flag}";
}
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS0590   User-defined operators cannot return void
```

### 分部类

**15.P9** 你能编译以下代码吗？

```
using Container1;
Sample sample = new();
sample.AboutMe();
Console.WriteLine($"12+7={sample.Add(12, 7)}");
namespace Container1
{
    public partial class Sample
    {
        public void AboutMe()
        {
            Console.WriteLine("Experimenting with the partial
class 'Sample'.");
        }
    }
    public partial class Sample
    {
        public int Add(int a, int b)
        {
            return a + b;
        }
    }
}
```

**答案：**

可以，这段代码可以编译并成功运行。你将得到以下输出：

```
Experimenting with the partial class 'Sample'.
12+7=19
```

**解释：**

你看到了一个分部类的示例。可以看到，尽管 `Sample` 类有两个部分，但你可以将它们一起使用。

**15.P10** 预测以下代码段的输出：

```
using Container1;
using Container2;
Sample sample = new();
sample.AboutMe();
Console.WriteLine($"12+7={sample.Add(12, 7)}");
namespace Container1
{
    public partial class Sample
    {
        public void AboutMe()
        {
            Console.WriteLine("Experimenting with the partial
class 'Sample'.");
        }
    }
}
namespace Container2
{
    public partial class Sample
    {
        public int Add(int a, int b)
        {
            return a + b;
        }
    }
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS0104   'Sample' is an ambiguous reference between 'Container1.Sample' and 'Container2.Sample'
```

**解释：**

该错误信息不言自明。要避免此错误，你可以将分部类定义放在同一个命名空间中。微软官方（参见 [`https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/partial-classes-and-methods`](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/partial-classes-and-methods) ）在此上下文中告诉我们：

> *所有旨在成为同一类型组成部分的分部类型定义，必须定义在同一个程序集和同一个模块（.exe 或 .dll 文件）中。分部定义不能跨越多个模块。*

### 分部方法

**15.P11 预测以下代码段的输出：**

```
using Container1;
Sample sample = new();
sample.SayHello();
namespace Container1
{
    public partial class Sample
    {
        internal partial void SayHello();
    }
    public partial class Sample
    {
        internal partial void SayHello()
        {
            Console.WriteLine("Hello, reader!");
        }
    }
}
```

**答案：**

此代码可以成功编译并运行。你将得到以下输出：

```
Hello, reader!
```

**解释：**

你看到了一个在分部类中使用分部方法的示例。

**15.P12 以下代码能否编译？**

```
Console.WriteLine("---9.P12---");
namespace Container1
{
    public class Sample
    {
        internal partial void SayHello();
    }
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS8795   分部方法“Sample.SayHello()”必须具有实现部分，因为它具有可访问性修饰符。
CS0751   分部方法必须在分部类型中声明
```

**解释：**

这些错误消息不言自明。在 15.T7 中，你看到了使用分部方法的一些限制。如果需要，可以重新阅读它们。因此，如果移除`internal`修饰符，`CS8795`将不会出现。以下代码没有这两个错误：

```
Console.WriteLine("---9.P12---");
namespace Container1
{
    public partial class Sample
    {
        // internal partial void SayHello();// 错误：CS8795
        // partial void SayHello();// 错误：CS0751，如果类不是分部类
        partial void SayHello(); // 无错误
    }
}
```

显然，对于此代码，你将看到警告，提示`Message IDE0051 私有成员“Sample.SayHello”未被使用`。

**15.P13 以下代码能否编译？**

```
Console.WriteLine("---9.P13---");
namespace Container1
{
    public partial class Sample
    {
        internal partial  void ShowNumber();
    }
    public partial class Sample
    {
        internal partial int ShowNumber()
        {
            return 5;
        }
    }
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS8817   两个分部方法声明必须具有相同的返回类型。
```

**附加说明：**

分部方法出现在分部类（或结构体）中，并且方法签名必须匹配，这对你来说应该不意外。

**15.P14 以下代码能否编译？**

```
Console.WriteLine("---15.P14---");
namespace Container
{
    public partial class Sample
    {
        abstract partial int ShowNumber(); // 错误 CS0750
    }
}
```

**答案：**

不能。你将收到以下编译时错误：

```
CS0750   分部方法不能具有“abstract”修饰符
```

**15.P15 以下代码能否编译？**

```
Container.Parent parent = new Container.Sample();
Console.WriteLine($"数字是：{parent.ShowNumber()}");
namespace Container
{
    public abstract class Parent
    {
        public abstract int ShowNumber();
    }
    public partial class Sample:Parent
    {
        public override partial int ShowNumber();
    }
    public partial class Sample
    {
        public override partial int ShowNumber()
        {
            return 5;
        }
    }
}
```

**答案：**

可以。如果你运行此代码，你将得到以下输出：

```
数字是：5
```

本书第三部分到此结束。本书帮助你学习和复习了大量 C# 构造和特性，以助你继续学习之旅。感谢阅读，祝你编码愉快！