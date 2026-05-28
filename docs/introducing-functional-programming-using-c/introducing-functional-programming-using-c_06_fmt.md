# 4. 使用流水线技术组合函数

理解函数式编程（FP）的构建块至关重要。但有效地使用它们同样重要。组合函数是函数式编程的一个组成部分。本章将讨论这个主题。

## 概述

组合函数意味着将多个函数组合成一个新函数。

在数学中，函数组合是一种运算 `o`，它接受两个函数 `f` 和 `g`，并产生一个函数 `h = f o g`，使得 `h(x) = f(g(x))`。在这个例子中，函数 `f` 应用于将函数 `g` 应用于 `x` 的结果。符号 `f o g` 通常被解读为“f of g”、“f after g”、“f following g”等。但最重要的一点是，你正在处理一个新函数 `h`，它是 `f` 和 `g` 的组合。因此，将 `h` 应用于值 `x` 等同于将 `g` 应用于同一个值 `x` 以获得一个中间结果，然后将 `f` 应用于该中间结果。

### 编码函数组合

本章重点介绍使用流水线技术进行函数组合，这只是一种组合模式。你会在函数式编程中大量注意到这种模式。本章的演示 3 展示了一个流水线技术的例子。在那里，你将看到以下代码中使用了三个整数变量 `a`、`b` 和 `c`：

```
result = Sample.Sum(a, b)
.IsGreater(c);
```

这段代码用于验证 `a` 和 `b` 的总和是否大于 `c`。你可以识别出使用这种方法的以下好处：

*   任何阅读此代码的人都可以推测出它试图做什么。因此，它足够具有表达力。

*   这些操作的顺序遵循我们自然的阅读方式。例如，你先计算数字的总和，然后开始分析它是否是一个更大的数字。

但是，有替代方法可以计算相同的结果。例如，给定以下代码：

```
Func add = (x,y) => x + y;
Func isGreater = (x, y) => x > y;
```

你可以编写类似下面的代码来获得相同的结果：

```
bool result2 = isGreater(add(a, b), c);
```

请注意，`add` 首先被应用，`isGreater` 在此函数之后被应用，但你是以相反的顺序阅读它们的。这里我只向你展示两个函数。如果你有更多函数会发生什么？显然，以相反的方向阅读更多函数会使代码更难阅读。

现在你明白了流水线模式提高了代码的可读性。但在你学习这种模式之前，我将讨论函数链式调用和扩展方法的使用。

**作者注** 你知道 OOP 开发者喜欢使用术语 `方法` 而不是 `函数`。因此，他们使用术语 `方法链` 来表示函数链式调用。事实上，我见过开发者在类似的上下文中使用术语 `方法链`、`函数链`、`函数式方法链` 或 `流畅 API`。在每种情况下，本质都是一样的：他们谈论的是将一些函数（又名方法）链接起来，并且你无需使用临时变量即可调用这些函数。

#### 问答环节

**4.1 本章重点通过示例讲解使用管道进行函数组合。是否还有其他函数组合的技术？**

是的。你可以通过不同方式组合函数。

*   可以创建高阶函数（HOF）。

*   可以使用管道。

*   可以使用柯里化。

每种技术都有其优缺点。但在 C# 中，管道可能优于其他技术。事实上，如果你询问 C# 开发者，他们可能会说更倾向于使用管道。因此，我首先通过管道来讨论函数组合。我将在第 5 章讨论柯里化。此外，高阶函数对你来说并不陌生。在第 2 章讨论函数的不同方面时，你已经见识过高阶函数的应用。

**4.2 函数组合有哪些好处？**

无需按特定顺序调用单个函数，你可以直接调用组合后的函数来获取结果。组合这些函数还能带来许多其他好处，例如代码更简洁、可读性更强。在第 5 章中，你将看到，如果一个函数有多个参数，通过应用柯里化技术，即使函数调用时并非所有必需参数都可用，你也可以部分调用该函数。例如，你可以将调用 `f(a,b,c)` 改为 `f(a)(b)(c)`。

**4.3 为什么在学习管道之前，我需要熟悉函数链（或方法链）？**

任何熟悉方法链的人都会明白，管道不过是编程世界中一个花哨的术语。在这里，我们形成了一条函数链，其中一个函数的输出成为下一个函数的输入，并持续这一过程。

**4.4 为什么在学习函数组合之前，我需要了解扩展方法？**

本章重点讲解使用管道进行函数组合。你已经看到，管道模式保留了自然的阅读方式，并帮助你编写更简洁的代码。像 F# 这样的函数式语言可能理解这一优势，因此它已经提供了管道运算符（`|`）来在类似上下文中提供支持。但 C# 主要是一种面向对象的语言，在撰写本文时，尚不存在这样的运算符。

此外，假设你创建了一个已在生产代码中且客户熟悉的类型。之后你想在不破坏现有功能的情况下增强其能力。在这种情况下，扩展方法提供了巨大的价值。让我们看看微软（[`https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods`](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods)）对此的说法。

> *扩展方法使你能够向现有类型“添加”方法，而无需创建新的派生类型、重新编译或以其他方式修改原始类型。扩展方法是静态方法，但调用方式如同它们是扩展类型上的实例方法。*

上述代码的最后一行表明，在输入点号后，你可以看到可用的扩展方法，这为开发者提供了极大的帮助。例如，在本章的演示 3 中，我使用了扩展方法 `IsGreater`。在调用一个兼容方法（本例中为 `Sum`）并输入点号后，我可以看到它的存在，如图 4-1 所示。

![](img/603789_1_En_4_Fig1_HTML.jpg)

截图显示了一个下拉框，其中列出了 Is Greater、To string、Try format、byte、char、s byte、short 和 unit。Is Greater 选项被选中。

图 4-1

演示 3 中使用的扩展方法（`IsGreater`）的示例用法

现在你明白了，我可以链式调用这个扩展方法来实现我的目的。简而言之，链式调用函数和使用扩展方法有助于你实现管道模式。

最后，我假设你了解 C# 中 LINQ 的函数式特性。你经常使用标准查询运算符（例如 `select`、`where` 等）并将它们链式调用。经过研究，你会明白这些都是扩展方法。在第 2 章中，我们研究了 `Where` 函数的签名，如下所示：

```
public static IEnumerable Where(
this IEnumerable source,
Func predicate
);
```

你可以看到这是一个高阶函数，因为它有一个函数（`Func<TSource, bool>`）类型的参数。但请注意，它也是 `IEnumerable<TSource>` 类型的扩展方法。

## 函数链的重要性

通常，我们是在缺乏某种技术时才体会到它的用处。一旦你看到一个未使用函数链的程序，其有用性便显而易见。因此，我们将从一个未使用函数链的程序开始讨论。

### 不使用函数链的程序

在本节中，你将看到一个用于组装个人电脑（PC）的 `PcAssembler` 类。为简单起见，我们做出以下假设：

*   有三个重要活动：配置主板、配置中央处理器（CPU）以及配置 PC 的其余部分。

*   这就是为什么你会在 `PcAssembler` 类中看到三个函数（`ConfigureMotherboard()`、`ConfigureCpu()` 和 `AddOtherParts()`）。为了简化，我在这些函数中只使用了控制台输出语句。示例如下：

    ```
    public void ConfigureMotherboard()
    {
    WriteLine("主板已添加。");
    IsMotherboardReady = true;
    }
    ```

*   此外，还有三个属性：`IsMotherboardReady`、`IsCpuReady` 和 `IsOtherpartsReady`。顾名思义，你可以假设这些属性用于检查主板、CPU 和其余部件是否已组装完毕。

*   当这三个部分都完成时，PC 就完全组装好了。我重写了 `ToString()` 方法，以显示 `PcAssembler` 的特定实例是否已完全组装。因此，以下代码对你来说应该不难理解（别担心，我们很快就会让它看起来更具功能性）：

    ```
    public override string ToString()
    {
    if (IsMotherboardReady
    && IsCpuReady
    && IsOtherpartsReady)
    {
    return " PC 现在已组装完成。";
    }
    else
    {
    return " PC 尚未准备就绪。";
    }
    }
    ```

#### 演示 1

以下是完整的程序。该程序没有对相应的函数进行链式调用。

# 使用函数链和流水线进行重构

## 初始程序

```csharp
using static System.Console;
WriteLine("正在组装一台 PC。");
PcAssembler assembler = new(false, false, false);
assembler.ConfigureMotherboard();
assembler.ConfigureCpu();
assembler.AddOtherParts();
WriteLine(assembler);
class PcAssembler
{
bool IsMotherboardReady { get; set; }
bool IsCpuReady { get; set; }
bool IsOtherpartsReady { get; set; }
public PcAssembler(bool motherBoard,
bool cpu,
bool otherParts)
{
IsMotherboardReady = motherBoard;
IsCpuReady = cpu;
IsOtherpartsReady = otherParts;
}
public void ConfigureMotherboard()
{
WriteLine("主板已添加。");
IsMotherboardReady = true;
}
public void ConfigureCpu()
{
WriteLine("CPU 已配置。");
IsCpuReady = true;
}
public void AddOtherParts()
{
WriteLine("所有部件（除 CPU 和主板外）均已配置。");
IsOtherpartsReady = true;
}
public override string ToString()
{
if (IsMotherboardReady
&& IsCpuReady
&& IsOtherpartsReady)
{
return "PC 现在已组装完成。";
}
else
{
return "PC 尚未准备就绪。";
}
}
}
```

### 输出

以下是程序的输出：

```
正在组装一台 PC。
主板已添加。
CPU 已配置。
所有部件（除 CPU 和主板外）均已配置。
PC 现在已组装完成。
```

### 分析

现在，我有以下问题要问你：

*   你是否注意到 `PcAssembler` 不是不可变的？

*   组装者可以改变步骤顺序；例如，有人可能想在配置主板之前先配置 CPU，反之亦然。你能为你的程序增加这种灵活性吗？

请看下一个程序。

## 使用函数链进行重构

接下来的程序使用了函数链的概念，使你的代码更具可读性。以下代码块演示了 PC 最初未准备就绪；然后你配置主板，接着配置 CPU，最后将其他部件组合在一起：

```csharp
PcAssembler assembler = new PcAssembler(false, false, false)
.ConfigureMotherboard()
.ConfigureCpu()
.AddOtherParts();
```

同样，如果你看到以下代码：

```csharp
PcAssembler assembler = new PcAssembler(false, false, false)
.ConfigureCpu()
.ConfigureMotherboard()
.AddOtherParts();
```

你可以很容易地推断出组装者在配置主板之前先配置了 CPU。这种技术被称为`方法链`。

> **注意**
> 方法链是一种技术，其中函数（也称为方法）按顺序被调用以形成一个链，并且每个函数都返回一个类的实例。你将这些函数链接在一起形成一个单独的语句，从而使代码更具可读性。

为了实现这种函数链的概念，你需要修改 `PcAssembler` 类并更改这些方法的返回类型。示例如下：

```csharp
public PcAssembler ConfigureMotherboard()
{
WriteLine("主板已添加。");
return new PcAssembler(true, IsCpuReady, IsOtherpartsReady);
}
```

前面函数中的 `return` 语句支持不可变性，这是函数式编程的另一个重要方面。让我们也通过移除 setter 来使 `PcAssembler` 类不可变，如下所示：

```csharp
bool IsMotherboardReady { get; }
bool IsCpuReady { get; }
bool IsOtherpartsReady { get; }
```

最后，Visual Studio IDE 希望你避免使用 `if-else` 语句，并建议将其转换为条件表达式。你也知道函数式编程世界希望你使用表达式而不是语句。因此，这次我将 `ToString` 方法重构如下：

```csharp
public override string ToString() =>
IsMotherboardReady
&& IsCpuReady
&& IsOtherpartsReady
? "PC 现在已组装完成。"
: "PC 尚未准备就绪。";
```

### 演示 2

为了演示我们到目前为止讨论的所有内容，以下程序已为你准备就绪：

```csharp
using static System.Console;
WriteLine("正在组装一台 PC。（使用方法链。）");
PcAssembler assembler = new PcAssembler(false, false, false)
.ConfigureMotherboard()
.ConfigureCpu()
.AddOtherParts();
WriteLine(assembler);
class PcAssembler
{
bool IsMotherboardReady { get; }
bool IsCpuReady { get; }
bool IsOtherpartsReady { get; }
public PcAssembler(bool motherBoard,
bool cpu, bool otherParts)
{
IsMotherboardReady = motherBoard;
IsCpuReady = cpu;
IsOtherpartsReady = otherParts;
}
public PcAssembler ConfigureMotherboard()
{
WriteLine("主板已添加。");
return new PcAssembler(true, IsCpuReady,
IsOtherpartsReady);
}
public PcAssembler ConfigureCpu()
{
WriteLine("CPU 已配置。");
return new PcAssembler(IsMotherboardReady, true,
IsOtherpartsReady);
}
public PcAssembler AddOtherParts()
{
WriteLine("所有部件（除 CPU 和主板外）均已配置。");
return new PcAssembler(IsMotherboardReady, IsCpuReady,
true);
}
public override string ToString() =>
IsMotherboardReady
&& IsCpuReady
&& IsOtherpartsReady
? "PC 现在已组装完成。"
: "PC 尚未准备就绪。";
}
```

#### 输出

以下是程序的输出：

```
正在组装一台 PC。（使用方法链。）
主板已添加。
CPU 已配置。
所有部件（除 CPU 和主板外）均已配置。
PC 现在已组装完成。
```

## 应用组合

一旦你熟悉了函数链（也称为方法链），你就会意识到流水线本质上就是方法链的一种实现。在流水线的情况下，你将处理多个函数，使得第一个函数的输出成为下一个函数的输入，依此类推。

### 使用流水线

让我们看一个符合流水线定义的演示应用程序。

#### 演示 3

在下面的演示中，`Sample` 类有一个名为 `Sum` 的方法，它接收两个整数作为输入并返回它们的总和。

```csharp
static class Sample
{
public static int Sum(int x, int y) => x + y;
}
```

假设你想验证这些数字的和是否大于另一个给定的数字。例如，10 和 20 的和大于 25。要以编程方式测试这一点，你可以引入一个扩展方法，如下所示：

```csharp
public static bool IsGreater(this int x, int y) => x > y;
```

为了测试 10 和 20 的和是否大于 25，客户端现在可以编写以下代码：

```csharp
int a=10, b=20, c=25;
var result = Sample.Sum(a, b)
.IsGreater(c);
```

这是一个演示：

# 函数组合与流水线

```
using ExtLibrary;
using static System.Console;
WriteLine("Experimenting pipelining.");
int a=10, b=20, c=25;
var result = Sample.Sum(a, b)
.IsGreater(c);
WriteLine($"Is {a}+{b} greater than {c}? {result}");
// Testing new values
a = 25;
b = 45;
c = 100;
result = Sample.Sum(a, b)
.IsGreater(c);
WriteLine($"Is {a}+{b} greater than {c}? {result}");
static class Sample
{
    public static int Sum(int x, int y) => x + y;
}
namespace ExtLibrary
{
    public static class Extensions
    {
        public static bool IsGreater(this int x, int y) => x > y;
    }
}
```

注意

在这个程序中，扩展方法位于同一个文件中。但你有没有注意到我为扩展方法使用了不同的命名空间？这是因为，在常见实践中，我们在其他程序集（我们称之为*类库*）中创建扩展方法。遵循这种方法，你可以在不同的项目中重用扩展方法。

### 输出

以下是程序的输出：

```
Experimenting pipelining.
Is 10+20 greater than 25? True
Is 25+45 greater than 100? False
```

### 分析

再看一下下面的代码片段：

```
int a=10, b=20, c=25;
var result = Sample.Sum(a, b)
.IsGreater(c);
```

你可以看到这很容易理解。任何阅读此代码的人都可以推断出，第一步，你计算两个整数的总和，下一步，你将它们与另一个整数进行比较。

这个概念并不新鲜，我假设你已经在 C# 的内置构造中多次使用过它。例如，你可以使用 `StringBuilder` 实例并逐个使用不同的函数，如下所示：

```
using System.Text;
using static System.Console;
StringBuilder builder = new("Hello, ");
int length = builder.Append("reader! How are you")
    .Insert(builder.Length, "?")
    .Length;
WriteLine($"The string is: {builder}");
WriteLine($"Its length is: {length}");
```

这段代码产生以下输出：

```
The string is: Hello, reader! How are you?
Its length is: 27
```

LINQ 用户非常习惯这种技术。以下是示例代码：

```
using static System.Console;
List numbers = new() { 10, 21, 6, 14, 9 };
WriteLine("Even numbers in increasing order:");
numbers.Where(i => i % 2 == 0)
    .OrderBy(x => x)
    .ToList()
    .ForEach(WriteLine);
```

这会产生以下输出：

```
Even numbers in increasing order:
6
10
14
```

你可以看到这段代码使用了扩展方法——`Where`、`OrderBy` 以及方法链的概念。

### 问答环节

**4.5 在演示 3 中，你展示了一个使用流水线模式进行函数组合的例子。你能展示一个使用 HOF 的等效程序吗？**

由于我在第 2 章中已经讨论过 HOF，这里就不再重复了。你可以查看演示 4，它将使用 HOF 生成函数组合。

### 使用 HOF

在下面的程序中，我将使用一个名为 `Compose` 的函数。它也是一个扩展方法，定义如下：

```
public static Func<T1, T2, T3> Compose<T1, T2, T3>(
    this Func<T1, T2> func1,
    Func<T2, T3> func2)
{
    return (x, y, z) => func2(func1(x, y), z);
}
```

这里有两点重要的观察：

*   这个函数接收一个函数参数并返回一个函数类型。

*   注意函数体。它包含两个函数，其中 `func1` 在 `func2` 之前应用。

让我们在演示 4 中看看 `Compose` 函数的用法。

### 演示 4

以下是完整的程序：

```
using ExtLibrary;
using static System.Console;
WriteLine("Composing functions using HOF.");
Func<int, int, int> sum = (x, y) => x + y;
Func<int, int, bool> isGreater = (x, y) => x > y;
var composedFunc = sum.Compose(isGreater);
int a = 10, b = 20, c = 25;
bool result = composedFunc(a,b,c);
WriteLine($"Is {a}+{b} greater than {c}? {result}");
// Testing new values
a = 25;
b = 45;
c = 100;
result = composedFunc(a, b, c);
WriteLine($"Is {a}+{b} greater than {c}? {result}");
static class Sample
{
    public static int Sum(int x, int y)
    {
        return x + y;
    }
}
namespace ExtLibrary
{
    public static class Extensions
    {
        public static Func<T1, T2, T3> Compose<T1, T2, T3>(
            this Func<T1, T2> func1,
            Func<T2, T3> func2)
        {
            return (x, y, z) => func2(func1(x, y), z);
        }
    }
}
```

### 输出

这个程序产生相同的输出，除了第一行，它表明这次你正在使用 HOF：

```
Composing functions using HOF.
Is 10+20 greater than 25? True
Is 25+45 greater than 100? False
```

### 分析

在这个演示中，你可以在组合函数时使用 lambda 表达式。例如，演示 4 中的以下行：

```
var composedFunc = sum.Compose(isGreater);
```

可以替换为以下行：

```
var composedFunc = sum.Compose((x, y) => x > y);
```

事实上，你可以使用 `Compose` 函数的泛型版本，如下所示：

```
public static Func<T1, T2, T3> GenericCompose<T1, T2, T3>(
    this Func<T1, T2> func1,
    Func<T2, T3> func2) where T : struct
{
    return (x, y, z) => func2(func1(x, y), z);
}
```

### 问答环节

**4.6 演示 3 和演示 4 显示了相同的输出。你更喜欢哪一个？**

虽然我们实现了相同的结果，但我更喜欢流水线而不是 HOF。对我来说，流水线提供了更好的可读性。

## 练习

**E4.1** 判断对错？流水线是一种组合模式，其中第一个函数的输出成为下一个函数的输入，并且链以此方式增长。

**E4.2** 假设你正在使用流水线组合多个函数，并且有一个函数匹配 `Action<int>` 类型。你能把这个函数放在链的中间吗？

**E4.3** 考虑以下程序并预测输出：

```
Func<int, int, int> makeTotal = (x, y) => x + y;
Func<int, int> makeCube = x => x * x * x;
int tempResult = makeTotal(2, 3);
int finalResult= makeCube(tempResult);
WriteLine($"Result: {finalResult}");
```

这个程序遵循命令式编码风格。你能使用 HOF 组合这些函数并重写程序使其成为函数式风格吗？

**E4.4** 考虑 E4.3 中显示的代码片段。你能使用流水线组合这些函数并重写程序使其成为函数式风格吗？

**E4.5** 演示 2 是演示 1 的修改版本。在那里，你使代码更具可读性，应用了方法链的概念，并使 `PcAssembler` 类不可变。遵循函数式范式，考虑到一个新需求，即要求你在组装器完成工作后显示服务费，你能增强实现吗？

你不需要为此程序编写单独的单元测试。展示一个正面用例（PC 完全组装好）和一个负面用例（PC 未准备好）就足够了。

## 总结

本章讨论了函数组合并回答了以下问题：

*   函数组合是什么意思？
*   函数组合的好处是什么？
*   组合有哪些不同类型？
*   如何使用方法链的概念？
*   如何使用流水线组合函数？
*   如何使用 HOF 组合函数？

## 练习解答

以下是解答。

### E4.1

正确。

### E4.2

不可以。`Action` 委托（及其重载形式）用于返回类型为 `void` 的函数。能够由 `Action` 委托表示的函数只能出现在链的末尾。

### E4.3

该程序产生以下输出：

```
Result: 125
```

以下程序演示了高阶函数（HOF）的使用，并产生相同的输出：

```
using FpLibrary;
using static System.Console;
WriteLine("Exercise 4.3");
Func makeTotal = (x, y) => x + y;
Func makeCube = x => x * x * x;
// 使用高阶函数
var combinedFunc = makeTotal.Compose(makeCube);
var result = combinedFunc(2, 3);
WriteLine($"Result: {result}");
namespace FpLibrary
{
    public static class Extensions
    {
        public static Func<(int, int), int> Compose(
            this Func<(int, int), int> total,
            Func<int, int> cube)
        {
            return (x, y) => cube(total(x, y));
        }
    }
}
```

和往常一样，你可以使用泛型版本的 `Compose` 函数，而不是非泛型版本，如下所示：

```
// 泛型版本
public static Func<T1, T2, TResult> GenericCompose<T1, T2, TIntermediate, TResult>(
    this Func<T1, T2, TIntermediate> total,
    Func<TIntermediate, TResult> cube)
{
    return (x, y) => cube(total(x,y));
}
```

或者，你可以将其编写得更简洁，如下所示：

```
public static Func<T1, T2, TResult> GenericCompose<T1, T2, TIntermediate, TResult>(
    this Func<T1, T2, TIntermediate> total, Func<TIntermediate, TResult> cube) =>
    (x, y) => cube(total(x, y));
```

### E4.4

以下程序演示了管道模式的使用，并产生相同的输出：

```
using FpLibrary;
using static System.Console;
WriteLine("Exercise 4.4");
// 使用管道模式
var result = 2.MakeTotal(3)
    .MakeCube();
WriteLine($"Result: {result}");
namespace FpLibrary
{
    public static class Extensions
    {
        public static int MakeTotal(this int a, int b) => a + b;
        public static int MakeCube(this int a) => a * a * a;
    }
}
```

### E4.5

你是否在 `PcAssembler` 内部引入了一个新函数？如果你这样想，请允许我提请你注意以下几点：

*   假设这个 `PcAssembler` 是由第三方编写的，你无法直接访问其代码。在这种情况下，你不能在 `PcAssembler` 内部引入这个新函数。
*   当你在现有类内部引入一个函数时，你违反了称为开闭原则的核心原则之一。

有没有更好的解决方案？我认为是有的。请看下面的程序，它使用了扩展方法：

```
static class PcAssemblerExtention
{
    public static PcAssembler GetServiceCharge(this
        PcAssembler assembler)
    {
        WriteLine("服务费已生成。");
        return assembler;
    }
}
```

以下是完整的演示：

```
using Extentions;
using static System.Console;
WriteLine("Exercise 4.5");
WriteLine("用例-1:");
PcAssembler assembler = new PcAssembler(false, false, false)
    .ConfigureMotherboard()
    .ConfigureCpu()
    .AddOtherParts()
    .GetServiceCharge();
WriteLine(assembler);
WriteLine("\n 用例-2:");
assembler = new PcAssembler(false, false, false)
    .ConfigureCpu()
    .AddOtherParts()
    .GetServiceCharge();
WriteLine(assembler);
class PcAssembler
{
    bool IsMotherboardReady { get; }
    bool IsCpuReady { get; }
    bool IsOtherpartsReady { get; }
    public PcAssembler(bool motherBoard,
        bool cpu,
        bool otherParts)
    {
        IsMotherboardReady = motherBoard;
        IsCpuReady = cpu;
        IsOtherpartsReady = otherParts;
    }
    public PcAssembler ConfigureMotherboard()
    {
        WriteLine("主板已添加。");
        return new PcAssembler(true, IsCpuReady,
            IsOtherpartsReady);
    }
    public PcAssembler ConfigureCpu()
    {
        WriteLine("CPU 已配置。");
        return new PcAssembler(IsMotherboardReady, true,
            IsOtherpartsReady);
    }
    public PcAssembler AddOtherParts()
    {
        WriteLine("所有部件（除 CPU 和主板外）已配置。");
        return new PcAssembler(IsMotherboardReady, IsCpuReady,
            true);
    }
    public override string ToString() =>
        IsMotherboardReady
        && IsCpuReady
        && IsOtherpartsReady
        ? "电脑现已组装完成。"
        : "电脑尚未准备就绪。";
}
namespace Extentions
{
    static class PcAssemblerExtention
    {
        public static PcAssembler GetServiceCharge(this
            PcAssembler assembler)
        {
            WriteLine("服务费已生成。");
            return assembler;
        }
    }
}
```

以下是程序的输出：

```
Exercise 4.5
用例-1:
主板已添加。
CPU 已配置。
所有部件（除 CPU 和主板外）已配置。
服务费已生成。
电脑现已组装完成。
用例-2:
CPU 已配置。
所有部件（除 CPU 和主板外）已配置。
服务费已生成。
电脑尚未准备就绪。
```