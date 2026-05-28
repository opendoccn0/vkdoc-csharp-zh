# 7. 函数式模式

模式在编程中很常见。你可能会有意或无意地使用它们。那么，什么是模式？简单来说，它是一种用于解决问题的描述或模板，可以应用于不同的场景。让我举个例子来帮助你理解识别模式的重要性。假设你有一个需求，要编写一个函数，能对列表执行一些有意义的操作。再进一步假设你成功解决了这个问题。接着，你又遇到了对其他数据结构（如数组或字典）的类似需求。这一次，你需要编写一个能适用于所有这些数据结构的函数。现在，你正在解决的是“问题的模式”，而不是问题本身。解决“问题的模式”能给你带来长期的好处。在详细讨论模式之前，这里有几个要点：

*   模式用于解决可能重复出现的常见问题。编程语言可以将许多此类模式实现为语言特性。

*   模式充当了通用词汇。了解它们有助于你理解相关的讨论。

*   理解模式能让你的编程生活更轻松。如果需要，你可以复制其思路来解决那些没有现成模式（或特性）支持的问题。例如，在 `List<T>` 类中，有一个名为 `ForEach` 的内置方法，它对 `List<T>` 的每个元素执行指定的操作。到目前为止，微软还没有为 `Dictionary` 类或其他实现了 `IEnumerable` 的数据结构提供类似的方法。如果你理解了其实现，就可以编写一个类似的函数来遍历其他数据结构。

*   一个模式可能有不同的名称。例如，你将在本章中学习 `Map`。在语言集成查询（LINQ）代码中，你可以看到它的一个实现，名为 `Select`。我还将在本章中讨论 Bind 模式。LINQ 也有它的实现；我们称之为 `SelectMany`。

注意

在你的函数式编程之旅中，我希望你熟悉隐式类型的局部变量。因此，在本章的许多地方，我使用了 `var` 关键字，而不是显式定义诸如 `List<int>` 这样的变量。

编程语言可能为某个模式提供了现成的实现，但可能用不同的名称来称呼它。一旦你理解了概念，名称上的差异对你来说就不那么重要了。例如，如果你的程序需要从名称列表中选取某些名称，你的工作是编写（或使用）正确的函数；无论你称它为 `Select` 还是 `Map`，都没有关系。

**作者注** 显然，如果你使用内置结构，你就只能使用那个名称。

本章将帮助你识别那些遵循函数式编程中一些常见模式的有用函数。

## Map 模式

在第 2 章中，我交替使用了 *函数* 和 *映射* 这两个词。现在我正在讨论 Map 设计模式。为了避免混淆，在类似的上下文中，我将使用 *转换* 一词来代替 *映射*。此外，为了使接下来的讨论更容易，我将使用箭头表示法。为了说明这些要点，让我给你举个例子：

不再编写下面这行代码：

假设有一个函数 `f`，它将一个 `int` 映射为一个 `string`。

我将编写如下内容：

假设有一个函数 `f`，它将一个 `int` 转换为一个 `string`。

为了更简洁，我将使用箭头表示法：

`f: int -> string`

以下示例可以让你了解如何使用箭头表示法表示函数签名：

*   `Func<int, string>` 类型的签名为 `int -> string`。

*   `Func<int, double, string>` 的签名为 `(int, double) -> string`。

*   在第 2 章中，你看到 `Action` 委托封装了具有 `void 返回类型` 的方法。因此，`Action<int, int>` 的签名为 `(int, int) -> ()`。

### 理解问题

为了说明 Map 模式的重要性，让我们看看下面这组问题：

**问题 1：** 给定一个数字列表，显示列表的内容。

**问题 2：** 给定一个数字列表，显示这些数字的平方。

**问题 3：** 将整数列表中的每个元素增加 3。

**问题 4：** 给定一个名称列表，以大写形式打印这些名称。

现在让我问你一个问题，你注意到这些任务中的任何共同模式了吗？

### 初始解决方案

我知道你能找到共同点：在每种情况下，你都需要处理一个列表，并应用所需的操作（使用一个执行转换的函数）。一旦你将函数应用于列表的每个元素，你可能希望将转换后的值存储到另一个列表中。

为了解决这些具体问题，你希望采用一个通用的解决方案，而不是编写单独的解决方案。因此，你可以编写以下扩展方法，并根据需要来使用它：

```csharp
public static List<T> Map<T, R>(
    this List<T> container, Func<T, R> f)
{
    List<R> output = new();
    foreach (var item in container)
    {
        output.Add(f(item));
    }
    return output;
}
```

你可以将 `foreach` 循环替换为 `ForEach` 函数，以提供更具函数式风格的外观，如下所示：

```csharp
public static List<R> Map<T, R>(
    this List<T> container, Func<T, R> f)
{
    List<R> output = new();
    container.ForEach(item => output.Add(f(item)));
    return outputList;
}
```

现在，你可以将所需的函数传递给初始/原始列表，以获得包含转换后值的新列表。以下是一个使用示例：

```csharp
List<int> input = Enumerable.Range(1, 5).ToList();
WriteLine("计算每个元素的平方：");
var newList = input.Map(x => x * x);
```

**那么，这样做有什么好处呢？** 你可以更改函数以满足新的需求。例如，要将原始列表中的每个数字增加 3，你可以使用以下代码行：

```csharp
newList = input.Map(x => x + 3);
```

恭喜你！你已经看到了 Map 模式的一个实现。维基百科（参见 [`https://en.wikipedia.org/wiki/Map_(higher-order_function)`](https://en.wikipedia.org/wiki/Map_%2528higher-order_function%2529)）将此模式定义如下：

> *在许多编程语言中，map 是一个高阶函数的名称，它将给定的函数应用于集合（例如列表或集合）的每个元素，并将结果返回到相同类型的集合中。当以函数形式考虑时，它通常被称为 apply-to-all。*

现在是时候进行演示，以阐明 Map 模式是否解决了我刚才讨论的那组问题。

#### 演示 1

以下是一个供你参考的示例程序。要查看完整程序，你可以从 Apress 网站下载项目 `Demo1_MapPattern`。

```csharp
using CustomLibrary;
using System.ComponentModel;
using static System.Console;

List<int> input = Enumerable.Range(1, 5).ToList();
WriteLine("原始列表包含：");
input.ForEach(x => WriteLine(x));

#region 使用 Map
WriteLine("计算每个元素的平方：");
input.Map(x => x * x)
    .ForEach(x => WriteLine(x));

WriteLine("将列表中的每个数字增加 3：");
input.Map(x => x + 3)
    .ForEach(x => WriteLine(x));

List<string> names = new() { "Sam", "Jack", "Joseph" };
WriteLine("大写形式的名称：");
names.Map(x => x.ToUpper())
    .ForEach(x => WriteLine(x));
#endregion

namespace CustomLibrary
{
    public static class Extensions
    {
        // Map 函数在此定义
    }
}
```

注意

为了更清晰，我使用了诸如 `input.ForEach(x => WriteLine(x));` 这样的语句。这可以通过移除 lambda 表达式并使用 `input.ForEach(WriteLine);` 来简化。在接下来的演示中，我将使用这种简化形式。

#### 输出

以下是程序的输出：

```
原始列表包含：

计算每个元素的平方：

将列表中的每个数字增加 3：

大写形式的名称：
SAM
JACK
JOSEPH
```

### 更优的解决方案

重新审视之前定义的 `Map` 函数。它是一个可作用于列表的扩展方法。我们知道 `List<T>` 是一个实现了 `IEnumerable<T>` 接口的类。我们也知道，面向接口编程始终是更优的选择。因此，我将向你展示 `Map` 的另一个版本，称为 `Map2`，如下所示（请注意粗体标出的关键变化）：

# Map2 函数与延迟执行

```csharp
public static IEnumerable<TResult> Map2<TSource, TResult>(
    this IEnumerable<TSource> container, Func<TSource, TResult> f)
{
    List<TResult> output = new();
    foreach (var item in container)
    {
        output.Add(f(item));
    }
    return output;
}
```

以下是 `Map2` 的示例用法：

```csharp
WriteLine("计算每个元素的平方：");
input.Map2(x => x * x)
    .ToList()
    .ForEach(x => WriteLine(x));
```

请注意，这次在调用 `ForEach` 之前，我需要先调用 `ToList()`。原因很明显：`ForEach` 函数适用于 `List<T>` 类，但不适用于 `IEnumerable<T>` 接口。不过，正如在第 2 章的演示 4 中提到的，你自己的 `ForEach` 版本展示了如何使用扩展方法创建一个自定义的 `ForEach` 来遍历字典元素。

**作者注** 同样的说明也适用于接下来的解决方案（当我使用 `Map3` 函数时）。

## 简洁的解决方案

由于 `Map2` 作用于 `IEnumerable<T>`，你可以使用 `yield return` 使解决方案更加简洁。这种构造提供了以下好处：

*   它允许你在不指定返回值类型的情况下，在函数体中返回值。
*   它促进了延迟执行。

以下是 `Map`（或 `Map2`）函数的另一个替代方案：

```csharp
public static IEnumerable<TResult> Map3<TSource, TResult>(
    this IEnumerable<TSource> container, Func<TSource, TResult> f)
{
    foreach (var item in container)
        yield return f(item);
}
```

这表明你可以用箭头符号来描述 `Map3`（或 `Map2`）函数的签名，如下所示：

```
Map3:(IEnumerable<TSource>,TSource->TResult)->IEnumerable<TResult>
```

### 问答环节

**7.1 为什么使用箭头符号来表示函数？这是强制性的吗？**

不是。但它使讨论变得简单。在数学中，你经常会看到这种表示函数的符号。对我来说，与 C# 类型相比，它更具可读性。此外，[`https://en.wikipedia.org/wiki/Function_(mathematics)#Arrow_notation`](https://en.wikipedia.org/wiki/Function_%2528mathematics%2528%2523Arrow_notation) 上的文档指出了以下优点：“箭头符号内联定义了函数的规则，无需为函数指定名称。”这就是为什么我也可以在讨论匿名函数或 lambda 表达式时使用这种符号。

**7.2 为什么你提倡使用 `yield return` 进行延迟执行？**

在提供了一些针对问题的自定义解决方案之后，我将向你展示如何使用 C# 中 `System.Linq` 命名空间的内置函数。这些函数促进了延迟执行。微软（参见 [`https://learn.microsoft.com/en-us/dotnet/standard/linq/deferred-execution-lazy-evaluation`](https://learn.microsoft.com/en-us/dotnet/standard/linq/deferred-execution-lazy-evaluation)`)` 指出：

> *LINQ 技术在核心 `System.Linq` 类的成员以及各种 LINQ 命名空间（例如 `System.Xml.Linq.Extensions`）的扩展方法中广泛使用了延迟执行。*

该链接继续说道：

> *在 C# 语言中，当在迭代器块中使用 `yield`（C# 参考）关键字（以 `yield-return` 语句的形式）时，直接支持延迟执行。这样的迭代器必须返回类型为 `IEnumerator` 或 `IEnumerator<T>`（或派生类型）的集合。*

**7.3 有没有办法可视化 `yield return` 如何延迟执行？**

这个答案需要我向你展示一些代码片段。在展示它们之前，请注意我在以下程序中使用了 `Map3` 和 `Map2` 函数。

> **注意**
> 由于你已经看过这些函数，我在这个答案中没有再次展示它们的定义。你可以从 Apress 网站下载完整的程序（`Demo_UnderstandingDeferredExecution.cs`）并验证答案。

```csharp
using CustomLibrary;
using static System.Console;

WriteLine("理解延迟执行。");
var input = Enumerable.Range(1, 5);
var output1 = input.Map3(x => x * x);
var output2 = input.Map2(x => x * x);
// output1 尚未计算
// 但 output2 已经计算完成。
foreach (int i in output1)
{
    WriteLine(i);
}
foreach (int j in output2)
{
    WriteLine(j);
}

namespace CustomLibrary
{
    public static class Extensions
    {
        // 其余代码已省略
        // Map2 和 Map3 在此处定义。
    }
}
```

现在，我在第 11 行（就在使用 `Map3` 和 `Map2` 之后，如图 7-1 所示）设置一个断点，并开始调试程序。在监视窗口中查看 `output1` 和 `output2` 的状态。

![img/603789_1_En_7_Fig1_HTML.jpg](img/603789_1_En_7_Fig1_HTML.jpg)

*图 7-1 使用 `yield return` 分析延迟执行*

请注意，`output2` 已经计算完成，而 `output1` 尚未计算。原因很明显：`output1` 在第 6 行使用，它调用了 `Map3` 函数，而 `Map3` 函数又使用了 `yield return` 语句。但 `output2` 没有发生这种情况，因为它使用了 `Map2` 函数，而 `Map2` 函数使用的是普通的 `return` 语句。

事实上，如果你在这些函数体中设置断点，你可以观察到，在控制权到达第 12 行之前，`Map2` 已经执行完毕。图 7-2 中的箭头演示了这种情况。

![img/603789_1_En_7_Fig2_HTML.jpg](img/603789_1_En_7_Fig2_HTML.jpg)

*图 7-2 控制权命中了第 24 行的断点。第 34 行的断点尚未命中*

> **要点记住**
> 使用 `yield return` 表示你正在使用迭代器代码块。如果错误地将 `Map3` 的返回类型从 `IEnumerable<TResult>` 更改为 `List<TResult>`，你将看到以下编译时错误：
> ```
> CS1624 “Extensions.Map3(IList<TSource>, Func<TSource, TResult>)”的主体不能是迭代器块，因为“List<TResult>”不是迭代器接口类型
> ```

## 选择即映射

`Select` 函数在 `System.Linq` 命名空间中有两个重载版本。我将选取最简单的定义供你参考。

```csharp
namespace System.Linq
{
    public static partial class Enumerable
    {
        public static IEnumerable<TResult> Select<TSource, TResult>(
            this IEnumerable<TSource> source,
            Func<TSource, TResult> selector)
        {
            // 其余代码已省略
```

> **注意**
> 我假设你知道如何查看（或调试）.NET 源代码。如果你不了解这项操作，可以从 [`https://learn.microsoft.com/en-us/aspnet/core/test/debug-aspnetcore-source?view=aspnetcore-7.0`](https://learn.microsoft.com/en-us/aspnet/core/test/debug-aspnetcore-source%253Fview%253Daspnetcore-7.0) 获取帮助。

因此，在这种情况下，我们可以用箭头符号将 `Select` 函数描述如下：

```
Select:(IEnumerable<TSource>,TSource->TResult)->IEnumerable<TResult>
```

请注意，`Map3` 和 `Select` 的签名是相同的。

> **要点提示**

C# 中的 LINQ 用户既可以使用查询语法，也可以使用方法语法。它们在语义上是相同的。许多人喜欢使用查询语法。但在本章中，我将使用方法语法。这是因为微软（参见 [`https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/query-syntax-and-method-syntax-in-linq`](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/query-syntax-and-method-syntax-in-linq)）指出：

> 然而，在代码编译时，查询语法必须被转换为方法调用，以供 .NET 公共语言运行时 (CLR) 执行。这些方法调用会调用标准查询运算符，其名称包括 `Where`、`Select`、`GroupBy`、`Join`、`Max` 和 `Average`。你可以直接使用方法语法而非查询语法来调用它们。

文档接着说明：

> 某些查询必须表示为方法调用。例如，你必须使用方法调用来表示一个检索匹配指定条件的元素数量的查询。

#### 演示 2

当你从 Apress 网站下载项目 `Demo1_MapPattern` 后，你将看到所有函数（`Map`、`Map2` 和 `Map3`）的用法。为了探究 `Select` 函数的工作原理，让我们将演示 1 中所有出现 `Map2`（或 `Map3`）的地方替换为 `Select`，如下所示：

```csharp
using static System.Console;
List input = Enumerable.Range(1, 5).ToList();
WriteLine("列表包含：");
input.ForEach(WriteLine);
WriteLine("对每个元素求平方：");
input.Select(x => x * x)
.ToList()
.ForEach(WriteLine);
WriteLine("将原始列表中的每个数字增加 3：");
input.Select(x => x + 3)
.ToList()
.ForEach(WriteLine);
List names = new() { "Sam", "Jack", "Joseph" };
WriteLine("大写形式的姓名：");
names.Select(x => x.ToUpper())
.ToList()
.ForEach(x => WriteLine(x.ToUpper()));
```

注意

我在演示 2 中使用了内置的 `Select` 函数。因此，无需创建（或使用）自定义扩展方法，例如 `Map`、`Map2` 或 `Map3`。

一旦运行此程序，你将看到与演示 1 相同的输出。此处不再重复。

#### 问答环节

**7.4 `Select` 是否支持延迟执行？**

是的。

**7.5 在微软的 `Select` 实现中，我看到一些额外的检查，例如：**

```csharp
public static IEnumerable Select(
this IEnumerable source,
Func selector)
{
if (source == null)
{
// 部分代码已省略
}
if (selector == null)
{
// 部分代码已省略
}
// 其余代码已省略
```

**但在你的实现中，我没有看到这些。有什么特殊原因吗？**

我向你展示的是易于理解的核心实现。如果需要考虑所有可能的边界情况，整体讨论会变得既枯燥又复杂。别忘了，在本章中，我最终会使用诸如 `Select`、`SelectMany` 和 `Where` 这样的内置函数。这些预定义函数能节省开发时间并提升性能。但正如本章开头所述，我希望你理解这些内置函数所遵循的模式，而不是盲目地将它们当作特性来使用。

### 介绍函子

在介绍函子之前，让我们回顾一下 `Map` 函数：

*   在函数式编程 (FP) 中，你经常会注意到 `Map` 被实现为高阶函数 (HOF)。

*   `Map` 函数至少有两个参数：一个数据容器和一个函数。

*   通常，该函数由委托（或 lambda 表达式）表示。

*   你将此函数应用于容器中的每个元素，并得到另一个包含转换后数据的容器。

拥有这种 `Map` 函数的容器被称为`函子`。

### 结论

你可以看到 `Select` 和 `Map3` 的行为是相同的。LINQ 程序员知道这一点。事实上，C# 开发者将 `Select` 视为 `Map` 模式的一种实现，并将 `Map` 和 `Select` 视为同义词。最重要的是，由于我在演示 2 中使用了内置的 `Select` 函数，因此无需创建扩展方法。结果，这个程序更短、更简单且易于维护。

要点提示

你经常会看到相同的结构有不同的名称。你已经看到了 `Map` 和 `Select` 函数等价的例子。除了像 `Select` 和 `Map` 这样的常见名称外，如果你注意到像 `Project` 这样的不同名称，也不必惊讶。这是因为你总是可以为你的函数选择一个有意义的名称。我之前告诉过你，不同的编程语言可以使用不同的名称来实现相同的模式。因此，当你听到 C# 开发者互换使用 `Select` 和 `Map` 这两个词时，不应感到奇怪。

#### 问答环节

**7.6 你已经探讨了针对 `IEnumerable<T>` 的 `Map` 函数。是否可以为这个函数定义一个通用的签名？**

是的。虽然我们探讨了针对 `IEnumerable<T>` 的 `Map` 函数，但这个函数也可以为其他类型定义。遵循 `Select`（或 `Map2` 或 `Map3`）的签名，你可以为 `Map` 模式定义一个通用且简洁的签名。怎么做呢？让我们将 `IEnumerable` 替换为 `C`（“容器”的首字母），将 `TSource` 替换为 `T`，将 `TResult` 替换为 `R`。这样，`Map` 函数的签名可以定义如下：

```
Map:(C,T->R)->C
```

你可能会注意到，`Map` 模式有一个简单的泛型定义。因此，泛型类型可以很容易地实现它。

**7.7 你能举一个函子的例子吗？**

你已经看到 `Select` 是一个 `Map` 函数，它被实现为 `IEnumerable<TSource>` 的扩展方法。因此，我们可以说 `IEnumerable` 是一个函子。

## 绑定模式

绑定是另一个重要的模式，但与 `Map` 相比，它稍微复杂一些。为了解释 `Map` 模式，我遵循了以下步骤：

1.  我从一组问题开始，帮助你理解识别模式的重要性。

2.  最初，我向你展示了一些自定义解决方案。

3.  最后，我使用了内置的 `Select` 函数，通过使用它，我使代码更短、更清晰。事实上，由于 `Select` 是一个内置函数，你可以期望它得到更优化的处理。

我将遵循类似的步骤来讨论绑定模式。

### 理解问题

让我们从一个问题开始。假设一家公司有多个部门，每个员工都有唯一的 ID。为了表示一个部门，我们定义以下类型：

```csharp
class Department
{
public string Name { get; set; }
public List Ids { get; set; }
}
```

请看以下代码片段，其中销售部门有两名员工，ID 分别为 `S1` 和 `S2`，生产部门有三名员工，ID 分别为 `P1`、`P2` 和 `P3`：

```csharp
var salesDept = new Department {
Name = "Sales",
Ids = new List { "S1", "S2" }
};
var productDept = new Department {
Name = "Production",
Ids =new List { "P1", "P2", "P3" }
};
```

为简单起见，我们假设公司只有这些部门。由于公司由这两个部门组成，你将在后续程序中看到以下代码：

```csharp
var company = new List { salesDept, productDept };
```

之前你使用 `Map` 模式解决了问题 1 到 4。这次我将给你另一个问题来解决。问题如下：

**问题 5：** 你能选出这家公司中所有员工的 ID 吗？

### 初始解决方案

你可以用多种方式解决这个问题。例如，开发者可以编写以下代码：

```csharp
// 命令式风格
var salesIds = salesDept.Ids;
var productIds = productDept.Ids;
var allIds=salesIds.Concat(productIds);
foreach(var id in allIds)
{
WriteLine(id);
}
```

但这不符合函数式编码风格。让我们寻找另一种解决方案。

### 基于函数式编程的解决方案

如果你想遵循函数式风格，可以编写以下扩展方法：

```
public static IEnumerable<TResult> Bind<T, TResult>(
this IEnumerable<T> container,
Func<T, IEnumerable<TResult>> f)
{
    foreach (var outerItem in container)
        foreach (var innerItem in f(outerItem))
            yield return innerItem;
}
```

注意

在我讨论 Map 模式的简洁解决方案时，你已经看到了使用 `yield return` 的优势。

使用方法如下：

```csharp
WriteLine("使用自定义函数-Bind");
company.Bind(x => x.Ids)
       .ToList()
       .ForEach(WriteLine);
```

让我们验证这个 `Bind` 函数是否能帮助我们解决问题。

### 演示 3

以下是一个供你参考的示例程序。要查看完整程序，你可以从 Apress 网站下载项目 `Demo3_BindPattern`。

```csharp
using CustomLibrary;
using static System.Console;

WriteLine("测试绑定模式。");

var salesDept = new Department {
    Name = "Sales",
    Ids = new List<string> { "S1", "S2" }
};

var productDept = new Department {
    Name = "Production",
    Ids = new List<string> { "P1", "P2", "P3" }
};

var company = new List<Department> { salesDept, productDept };

WriteLine("公司分配了以下 ID：");
company.Bind(x => x.Ids)
       .ToList()
       .ForEach(WriteLine);

class Department
{
    public string Name { get; set; }
    public List<string> Ids { get; set; }
}

namespace CustomLibrary
{
    public static class Extensions
    {
        // Bind 函数在此定义
    }
}
```

### 输出

以下是程序的输出：

```
Testing the bind pattern.
The company has assigned the following ids:
S1
S2
P1
P2
P3
```

## SelectMany 作为 Bind

以下是 `System.Linq` 命名空间中 `SelectMany` 函数的定义：

```csharp
public static IEnumerable<TResult> SelectMany<TSource, TResult>(
    this IEnumerable<TSource> source,
    Func<TSource, IEnumerable<TResult>> selector)
{
    //...
}
```

因此，在这种情况下，我们可以用箭头符号描述 `SelectMany` 函数如下：

```
SelectMany:(IEnumerable<TSource>,
TSource->IEnumerable<TResult>)->
IEnumerable<TResult>
```

注意 `Bind` 和 `SelectMany` 的签名是相同的。为了探究 `SelectMany` 函数的工作原理，让我们将演示 3 中的 `Bind` 函数替换为内置的 `SelectMany` 函数。

### 演示 4

以下是更新后的程序：

```csharp
using static System.Console;

WriteLine("测试绑定模式。");

var salesDept = new Department { Name = "Sales", Ids = new List<string> { "S1", "S2" } };
var productDept = new Department { Name = "Production", Ids = new List<string> { "P1", "P2", "P3" } };
var company = new List<Department> { salesDept, productDept };

WriteLine("公司分配了以下 ID：");
company.SelectMany(x => x.Ids)
       .ToList()
       .ForEach(x => WriteLine(x));

class Department
{
    public string Name { get; set; }
    public List<string> Ids { get; set; }
}
```

注意

我在演示 4 中使用了内置的 `SelectMany` 函数。因此，无需创建（或使用）扩展方法。

运行此程序后，你将看到与演示 3 相同的输出。此处不再重复。

## 关于单子（Monads）

在讨论 Map 模式之后，我讨论了函子（Functors）。

与 Map 和函子类似，你也会听到 Bind 和单子一起被提及。事实上，在许多书籍或文章中，你会在 Bind 模式之后看到关于单子的讨论。但我想在讨论单子之前先讨论一些关键概念。因此，我将单子的讨论放在单独的章节中（第 9 章）。

## 结论

`Bind` 和 `SelectMany` 的行为是相同的。事实上，C# 开发者将 `SelectMany` 视为 Bind 模式的一种实现，并将 `SelectMany` 和 `Bind` 视为同义词。最重要的是，由于我在演示 4 中使用了内置的 `SelectMany` 函数，因此无需创建扩展方法。这使得程序更简短、更简单。

在本节中，我讨论了 Bind 模式的展平（flattening）方面。你看到我使用名为 `SelectMany` 的内置函数演示了这种模式。我的目标是从嵌套列表中生成一维列表；换句话说，我“展平”了一个列表。这也是许多开发者更愿意将此模式称为 FlatMap 而非 Bind 的原因之一。

### 问答环节

**7.8 你探讨了针对 `IEnumerable<T>` 的 `Bind` 函数。是否可以为该函数定义通用签名？**

是的。虽然我们探讨了针对 `IEnumerable<T>` 的 `Bind` 函数，但该函数也可以为其他类型定义。遵循 `SelectMany` 的签名，我们可以为 Bind 模式定义一个通用且简洁的签名。如何做？让我们将 `IEnumerable` 替换为 `C`（“Container”的首字母），将 `TSource` 替换为 `T`，将 `TResult` 替换为 `R`。因此，`Bind` 函数的签名可以定义如下：

```
Bind:(C<T>,T->C<R>)->C<R>
```

**7.9 你提到了 Bind 模式的展平方面。这是否意味着 `SelectMany` 函数也可以用于不同的场景？**

是的。你可以用它来查找两个列表的笛卡尔积（交叉连接）。例如，考虑以下代码（`SelectMany` 函数的使用以粗体突出显示）：

```csharp
using static System.Console;

WriteLine("使用 SelectMany 函数进行列表连接。");

var setA = Enumerable.Range(1, 2).ToList();
var setB = Enumerable.Range(3, 3).ToList();

WriteLine("\n 集合 A 包含：");
setA.ForEach(x => Write(x+"\t"));

WriteLine("\n 集合 B 包含：");
setB.ForEach(x => Write(x+"\t"));

WriteLine("\n 笛卡尔积：");
setA.SelectMany(x => setB.Select(y =>$"({x},{y})"))
    .ToList()
    .ForEach(x=>Write(x+"\t"));
```

此代码产生以下输出：

```
Using the SelectMany function for joining lists.
The set A contains :
1       2
The set B contains:
3       4       5
The cartesian product:
(1,3)   (1,4)   (1,5)   (2,3)   (2,4)   (2,5)
```

注意

你可以从 Apress 网站下载文件 `Demo_SelectManyAsJoin.cs` 来测试此程序。

## 过滤模式

接下来要讨论的函数式模式称为 Filter。它是函数式编程中另一个有用的模式。

### 理解问题

之前，为了说明模式的重要性，我给你们提出了一些问题。我们使用 `Map` 模式解决了问题 1 到 4。你看到了使用 Bind 模式对问题 5 的解决方案。以下是另一组问题：

**问题 6：** 给定一个整数列表，显示其中的偶数。

**问题 7：** 给定一个浮点数数组，选出大于 50.2 的数。

**问题 8：** 给定一个名字列表，打印以“S”开头或包含超过三个字符的名字。

### 初始解决方案

你可以用多种方式解决这些问题。你是否注意到这些任务中有什么共同模式？如果没有，让我强调一下要点，如下所示：

*   这些问题都基于数组和列表。

# Filter 模式

*   每种情况都要求你过滤掉不需要的值。换句话说，你只接受满足特定条件的值。

*   上一步产生的值本质上是原始值的一个子集。

因此，与其编写代码来解决这些针对列表或数组的具体问题，不如采用一个通用的解决方案，使其能同时适用于两者。你可以编写以下扩展方法，并根据需要来使用它：

```csharp
public static IEnumerable<T> Filter<T>(this IEnumerable<T> container, Func<T, bool> f)
{
    foreach (var item in container)
    {
        if (f(item))
        {
            yield return item;
        }
    }
}
```

注意

在我讨论 Map 模式的简洁解决方案时，你已经看到了使用 `yield return` 的优势。

你可以按如下方式使用它（注意加粗的行）：

```csharp
WriteLine("\n 偶数有：");
integers
    .Filter(x => x % 2 == 0)
    .ToList()
    .ForEach(x => WriteLine(x));
```

让我们验证一下这个 `Filter` 函数是否能解决给定的问题。

### 演示 5

以下是完整的程序：

```csharp
using CustomLibrary;
using static System.Console;

var integers = Enumerable.Range(1, 5).ToList();
WriteLine("原始整数集合为：");
integers.ForEach(x => Write(x + "\t"));
WriteLine("\n 偶数有：");
integers
    .Filter(x => x % 2 == 0)
    .ToList()
    .ForEach(WriteLine);

double[] realNumbers = { 20.25, 30.37, 40.42, 50.57, 60.75 };
WriteLine("\n 原始实数集合为：");
realNumbers.ToList().ForEach(x => Write(x + "\t"));
WriteLine("\n 大于 50.2 的实数有：");
realNumbers
    .Filter(x => x > 50.2)
    .ToList()
    .ForEach(WriteLine);

var names = new() { "Sam", "Bob", "Jack", "Kate", "Joseph" };
WriteLine("\n 原始名字集合为：");
names.ForEach(x => Write(x + "\t"));
WriteLine("\n 以‘S’开头或包含超过 3 个字符的名字有：");
names
    .Filter(x => x.Length > 3 | x.StartsWith('S'))
    .ToList()
    .ForEach(WriteLine);

namespace CustomLibrary
{
    public static class Extensions
    {
        // Filter 函数在此定义
    }
}
```

### 输出

以下是程序的输出：

```
原始整数集合为：
1       2       3       4       5
偶数有：
2
4

原始实数集合为：
20.25   30.37   40.42   50.57   60.75
大于 50.2 的实数有：
50.57
60.75

原始名字集合为：
Sam     Bob     Jack    Kate    Joseph
以 ‘S’ 开头或包含超过 3 个字符的名字有：
Sam
Jack
Kate
Joseph
```

### Where 作为 Filter

以下是 `System.Linq` 命名空间中 `Where` 函数的定义：

```csharp
public static IEnumerable<TSource> Where<TSource>(
    this IEnumerable<TSource> source, Func<TSource, bool> predicate)
{
    // 剩余代码省略
}
```

因此，在这种情况下，你可以用箭头符号描述 `Where` 函数，如下所示：

```
Where:(IEnumerable<T>, T->bool)->IEnumerable<T>
```

供你参考，以下是演示 5 中 `Filter` 函数的定义：

```csharp
public static IEnumerable<T> Filter<T>(
    this IEnumerable<T> container,
    Func<T, bool> f)
{
    // 剩余代码省略
}
```

因此，在这种情况下，你可以用箭头符号描述 `Filter` 函数，如下所示：

```
Filter:(IEnumerable<T>, T->bool)->IEnumerable<T>
```

### 演示 6

注意，`Filter` 和 `Where` 的签名是相同的。为了探究 `Where` 函数的工作机制，让我们在另一个程序中将演示 5 中所有出现的 `Filter` 替换为 `Where` 并执行它。你将得到完全相同的输出。像往常一样，由于在此程序（演示 6）中使用了内置函数 `Where`，你无需创建自定义扩展方法。因此，与演示 5 相比，演示 6 会更简短、更简单。这次，我不会重复整个程序。你可以从 Apress 网站下载项目（`Demo6_UsingWhere`）。

### 结论

你可以看到，`Filter` 和 `Where` 的行为是相同的。同样，LINQ 用户可能已经知道这一点。这就是为什么 C# 开发者将 `Where` 视为 Filter 模式的一种实现，并且他们经常将 `Filter` 和 `Where` 视为同义词。像往常一样，当你使用内置的 `Where` 函数时，无需创建扩展方法。因此，程序也会更简短、更简单。

## 折叠模式

现在我将讨论另一个重要的函数式模式，称为 `Fold`。维基百科（[`https://en.wikipedia.org/wiki/Fold_(higher-order_function)`](https://en.wikipedia.org/wiki/Fold_%2528higher-order_function%2529)）对此有如下描述：

> *在函数式编程中，折叠（也称为 reduce、accumulate、aggregate、compress 或 inject）指的是一系列高阶函数，它们分析递归数据结构，并通过使用给定的组合操作，重新组合递归处理其组成部分的结果，从而构建一个返回值。*

例如，假设你有一个列表 `[1,2,3]`。要计算列表中元素的总和，你将执行操作 1+2+3。但你可以通过不同的方式逐步进行计算，而不是一次性得出结果。例如：

*   你可以先将前两个元素（1 和 2）相加，得到一个中间结果（3）。然后将第三个元素（3）与这个中间结果相加，计算出最终结果。用括号表示，可以写成 (1+2) +3。

*   或者，你可以先将后两个元素（2 和 3）相加，得到一个中间结果（5）。然后将第一个元素（1）与这个中间结果相加。用括号表示，可以写成 1+(2+3)。这就是为什么之前的在线链接提到：

> *在列表上，有两种明显的方式来实现这一点：要么将第一个元素与递归组合剩余元素的结果相结合（称为* ***右折叠**），要么将递归组合除最后一个元素之外的所有元素的结果与最后一个元素相结合（称为* ***左折叠**）。*

*   现在你理解了左折叠和右折叠的区别。例如，(((1+2)+3)+4) 是左折叠的一个例子，而 (1+(2+(3+4))) 是右折叠的一个例子。

这个概念并不仅限于整数加法。同样的概念可以应用于其他操作，例如连接字符串或数字相乘。例如，要计算一个数的阶乘，你可以应用此模式。为了说明这一点，让我展示一段代码片段，其中我使用 `Aggregate` 函数计算 6 的阶乘，如下所示：

```csharp
using static System.Console;

WriteLine("\n 计算 6 的阶乘。");
int factorial = Enumerable
    .Range(1, 6)
    .Aggregate((x, y) =>
    {
        // 显示中间值
        WriteLine($"当前值:{x}, 下一个值:{y}, 临时结果: {x*y}");
        return x * y;
    }
);
WriteLine($"6 的阶乘是:{ factorial}");
```

编译并运行此代码后，你将看到以下输出：

```
计算 6 的阶乘。
当前值:1, 下一个值:2, 临时结果: 2
当前值:2, 下一个值:3, 临时结果: 6
当前值:6, 下一个值:4, 临时结果: 24
当前值:24, 下一个值:5, 临时结果: 120
当前值:120, 下一个值:6, 临时结果: 720
6 的阶乘是:720
```

你可以看到，最初我将前两个元素（1 和 2）相乘，结果（2）再与第三个元素（3）相乘。同样的过程一直持续到最后。为了直观地展示这一点，我在 `当前值`、`下一个值` 和 `临时结果` 标题下显示了这些值。

# 折叠模式详解

从输出中可以确定一件事：内置的 `Aggregate` 函数执行的是左折叠。有趣的是，你找不到任何对右折叠的内置支持。但如果你曾经使用过 MoreLINQ，你会看到它支持右折叠。GitHub（[`https://github.com/morelinq/MoreLINQ`](https://github.com/morelinq/MoreLINQ)）对此描述如下：

> *对序列应用一个右结合的累加器函数。此运算符是 Aggregate LINQ 运算符的右结合版本。*

> *此方法有 3 个重载。*

**注意**

我在本书中没有使用 MoreLINQ。这是因为我所针对的主题已经很好地被 C# 的内置特性以及另外两个库 Curryfy 和 language-ext 所覆盖。但我必须说，MoreLINQ 是一个流行的库，许多 C# 开发人员经常使用它来获得有用的 LINQ 扩展。你可以在 [`https://morelinq.github.io/`](https://morelinq.github.io/) 找到关于它的更多信息。

在应用 `Fold` 模式时，初始值的选择通常很重要。例如，对于加法操作，选择 0 作为初始值是可以的。因为你可以将 `1 + (2 + (3 + (4 + (5 + 0))))` 视为右折叠的一个例子，并将 `((((0 + 1) + 2) + 3) + 4) + 5` 视为左折叠的例子。但是对于乘法操作，你不能选择 0 作为初始值。因此，在计算阶乘时，你会选择初始值 1，而不是 0。

为了说明这一点的重要性，我将再次使用 `Aggregate` 函数。在撰写本文时，它有三个重载。在其中两个重载版本中，你可以选择一个种子值。例如，要计算 **5 的阶乘的 10 倍**，你可以选择种子值 10。示例如下：

```csharp
WriteLine("\n 计算 5 的阶乘的 10 倍。");
int multiplicationResult = Enumerable
    .Range(1, 5).Aggregate(10,(x, y) =>
    {
        // 测试中间值
        WriteLine($"当前值:{x}, 下一个值:{y}, 临时结果: {x * y}");
        return x * y;
    }
);
WriteLine($"最终结果是: {multiplicationResult}");
```

编译并运行此代码后，你将看到以下输出：

```
计算 5 的阶乘的 10 倍。
当前值:10, 下一个值:1, 临时结果: 10
当前值:10, 下一个值:2, 临时结果: 20
当前值:20, 下一个值:3, 临时结果: 60
当前值:60, 下一个值:4, 临时结果: 240
当前值:240, 下一个值:5, 临时结果: 1200
最终结果是: 1200
```

你可以看到，种子值在开始时乘以 1，然后结果再乘以 2。类似的过程一直持续到我处理完最后一个元素（在本例中是 5）。我希望你现在对折叠模式有了概念。让我们通过一个完整的演示来探究此模式的更多用途。

## 理解问题

之前，为了说明模式的重要性，我给出了一些问题。我们使用 Map 模式、Bind 模式和 Filter 模式解决了问题 1 到 8。这次，考虑以下问题：

**问题 9：** 给定一个整数数组，找出这些整数的最大值、最小值和个数。

**问题 10：** 假设你有一个整数列表。对列表中的每个成员应用一个函数，并显示最大值（或最小值）。

**问题 11：** 假设你有一个整数列表。找出能被 3 整除的数字之和。

**问题 12：** 求给定数字的阶乘。（你已经看到了一个解决方案。）

## 使用内置函数的解决方案

你可以用多种方式解决这些问题。我再重复一个问题：你是否注意到这些问题中的共同模式？我猜你能找到。如果没找到，让我强调一下要点，如下所示：

*   这些问题基于数组和列表。

*   每种情况都要求你获取某个值，例如最大值、最小值或阶乘。简而言之，你需要获取一个值，而不是处理另一个列表（或数组）。因此，你需要依赖一些能够累积最终值的函数。这就是为什么这类函数也被称为**累积函数**。

*   上一点描述了这种模式：你将一个函数应用于序列（或集合，如列表或数组）的每个元素，然后该函数返回所需的值。在 .NET 世界中，这些函数也被称为**聚合函数**。

*   现在你明白了！使用折叠模式，你可以解决这些问题。

同样，你希望采用一种通用的解决方案，既能处理列表也能处理数组，而不是编写代码来解决这些针对特定列表或数组的问题。在前面的章节中，我向你展示了一些使用自定义函数的初步解决方案。这次我需要多个函数来解决这些问题。但 LINQ 提供了内置函数来解决这些问题。因此，这次我将使用这些内置函数，而不是用自定义函数来解决这些问题。这些内置函数有许多重载版本。你已经看到了 `Aggregate` 函数的两个重载。在接下来的程序中，我还会使用 `Max` 和 `Sum` 函数。它们有以下易于理解的描述：

*   `Max` 从给定序列中找出最大值。

*   `Sum` 计算给定序列的总和。

让我们看下一个演示。

### 演示 7

以下是完整的程序：

```csharp
using static System.Console;
WriteLine("Understanding the fold pattern.");
var integers = Enumerable.Range(1, 10).ToArray();
WriteLine("The original set of numbers is:");
integers
    .ToList()
    .ForEach(x => Write(x + " "));
WriteLine("\nThe highest number is:");
int highest = integers.Max();
WriteLine(highest);
WriteLine("\nFinding the total of original numbers:");
int total = integers.Sum();
WriteLine(total);
WriteLine("\nMultiplying each element by -5 and now the highest  number is:");
highest = integers.Max(x => x * (-5));
WriteLine(highest);
WriteLine("\nFinding the total of those numbers that are
divisible by 3:");
total = integers.Where(x => x % 3 == 0).Sum();
WriteLine(total);
WriteLine("\nFinding the factorial of 6.");
int factorial = Enumerable
    .Range(1, 6)
    .Aggregate((x, y) => x * y);
WriteLine($"The factorial of 6 is:{ factorial}");
```

### 输出

以下是程序的输出：

```
Understanding the fold pattern.
The original set of numbers is:
1 2 3 4 5 6 7 8 9 10
The highest number is:

Finding the total of original numbers:

Multiplying each element by -5 and now the highest number is:

Finding the total of those numbers that are divisible by 3:

Finding the factorial of 6.
The factorial of 6 is:720
```

## 结论

我已经向你展示了 `Max`、`Sum` 和 `Aggregate` 函数的使用。我之前提到过，在 .NET 世界中，这些被称为**聚合函数**。这类函数中还有许多内置函数，例如 `Min()`、`Count()` 和 `Average()`。它们具有通常的含义。你可以尝试使用这些函数。我倾向于把这个练习留给你。使用折叠模式，你可以创建这些聚合函数，因为它足够通用，可以通过所需的累加器进行配置。

### 问答环节

**7.10 没有对右折叠的内置支持。这是否意味着如果我需要右折叠，就必须使用第三方库，例如 MoreLINQ？**

不。请看下面的表达式：`(1+(2+(3+4)))`。这里你正在执行右折叠。但请注意，这个表达式可以写成如下形式：`(((4+3)+2)+1)`。我反转了数字列表，然后应用左折叠。如果需要，你可以复制这个思路。

之前你看到我使用遵循左折叠机制的 `Aggregate` 函数计算了 6 的阶乘。这次让我给你展示一个示例程序，其中我在调用 `Aggregate` 函数之前调用了 `Reverse` 函数（用于反转序列中元素的顺序），如下所示：

```
using static System.Console;
int factorial2 = Enumerable
.Range(1, 6)
.Reverse()
.Aggregate
(
(x, y) =>
{
// Showing the intermediate values
WriteLine($"Current:{x}, Next:{y}, Temp: {x * y}");
return x * y;
}
);
WriteLine($"The factorial of 6 is:{factorial2}");
```

该程序将产生以下输出：

```
Current:6, Next:5, Temp: 30
Current:30, Next:4, Temp: 120
Current:120, Next:3, Temp: 360
Current:360, Next:2, Temp: 720
Current:720, Next:1, Temp: 720
The factorial of 6 is:720
```

这就是你如何模拟右折叠的思路。你可能还会注意到，在这个程序中，我使用了语句 lambda 来向你展示中间值。如果你愿意，可以像下面这样缩短程序：

```
using static System.Console;
int factorial2 =
Enumerable
.Range(1, 6)
.Reverse()
.Aggregate((x, y) => x * y);
WriteLine($"The factorial of 6 is:{factorial2}");
```

有趣的是，这里有一个陷阱！我们在这里考虑的是乘法运算；所以一切顺利。但如果你考虑除法运算，结果可能会令人惊讶。例如：`(1/(2/3))` 不等于 `((3/2)/1)`。这就是为什么使用自定义扩展方法可以做出更好的解决方案。下面是一个示例：

```
public static TSource RightFold(
this IEnumerable<TSource> source,
Func<TSource, TSource, TSource> func)
{
return source.Reverse().Aggregate((a, b) => func(b, a));
}
```

使用这个扩展方法，你也可以像下面这样计算阶乘：

```
int factorial2 = Enumerable
.Range(1, 6)
.RightFold((x, y) => x * y);
```

## 重温 ForEach

让我们仔细看看我在本书中一直使用的 `ForEach` 函数。在撰写本文时，此函数仅在 `List<T>` 类中可用。因此，当我需要遍历 `List<T>` 之外的 `IEnumerable<T>` 时，我需要先调用 `ToList()` 获取一个列表，然后再使用 `ForEach` 函数。以下是本章演示 7 中的一个代码片段：

```
var integers = Enumerable.Range(1, 10).ToArray();
WriteLine("原始数字集合为：");
integers
.ToList()
.ForEach(x => Write(x + " "));
```

如果你进一步研究 `ForEach` 函数，你会在内置的 `List<T>` 类中看到以下代码：

```
public void ForEach(Action<T> action){
// 一些代码
}
```

这段代码片段提示你，`ForEach` 接受一个 `Action<T>` 并对其进行操作。这就是为什么我在第 2 章（参见问答 2.​3）中定义了以下扩展方法，以便为其他数据结构提供类似的支持：

```
namespace Extensions
{
public static class Extensions
{
public static void ForEach<T>(this IEnumerable<T>
sequence, Action<T> action)
{
if (action != null)
{
foreach (T item in sequence)
{
action(item);
}
}
}
}
}
```

如果你有这样的扩展方法，那么在为 `IEnumerable<T>` 调用 `ForEach` 之前，就无需调用 `ToList()`。因此，不要仅仅将 `ForEach` 视为一个语言特性，你可以尝试理解与之相关的底层模式。该模式指出，你可以将一个 `Action<T>` 实例应用于序列中的每个项。效果是什么？你会引起副作用！但这是一个理想的副作用。事实上，你可以将 `ForEach` 函数视为 `Map` 的一个产生副作用的变体。

这一章内容很多！我们涵盖了使用自定义函数和内置函数的核心函数式模式。如果你已经熟悉 LINQ，本章的内容可能看起来很容易理解。但请记住，正如我之前所说，本章的目标是让你熟悉能够满足常见需求的核心函数式模式。因此，不要仅仅将 `Select`、`SelectMany` 和其他函数视为函数，试着去理解它们所支持的底层模式。回报可能是巨大的。理解这些模式将使你的函数式编程之旅更轻松、更愉快。

## 练习

**E7.1** 你能展示一个表示 C# 类型 `()->()` 的函数的用法吗？

**E7.2** 你能展示一个表示 C# 类型 `(string, int)->string` 的函数的用法吗？

**E7.3** 你能编译以下代码吗？

```
using static System.Console;
using CustomLibrary;
WriteLine("练习 7.3");
var input = Enumerable.Range(10, 5);
input.Map(x => x + 5)
.ToList()
.ForEach(WriteLine);
namespace CustomLibrary
{
public static class Extensions
{
public static IEnumerable<TResult> Map<TSource, TResult>(
this IEnumerable<TSource> container,
Func<TSource, TResult> f)
{
return container.Select(f);
}
}
}
```

**E7.4** 你能根据内置函数 `SelectMany` 为 `IEnumerable<T>` 定义一个自定义的 bind 函数吗？

**E7.5** 你如何区分 Map 模式和 Filter 模式？

**E7.6** 你能预测以下程序的输出吗？

```
using static System.Console;
WriteLine("练习 7.6");
int result = Enumerable
.Range(1, 5)
.Where(x => x % 2 == 1)
.Aggregate(5, (x, y) => x * y);
WriteLine($"结果是：{result}");
```

**E7.7** 你能预测以下程序的输出吗？

```
using static System.Console;
WriteLine("练习 7.7");
var result = Enumerable.Range(1, 5)
.Select(x => Math.Pow(x, 3))
.Sum();
WriteLine($"结果是：{result}");
```

**E7.8** 你能预测以下程序的输出吗？

```
using static System.Console;
WriteLine("练习 7.8");
List<int> list1 = Enumerable.Range(1, 3).ToList();
List<int> list2 = Enumerable.Range(4, 2).ToList();
var result = list1.SelectMany(x => list2.Select(y => x * y));
result.ToList().ForEach(x=> WriteLine(x));
```

## 总结

理解模式及其正确用法是编程中不可或缺的部分。函数式编程也遵循一些常见模式。本章通过示例讨论了这些模式。简要来说，它涵盖了以下模式：

*   Map 模式

*   Bind 模式

*   Filter 模式

*   Fold 模式

*   ForEach 模式

## 练习解答

以下是解答。

### E7.1

注意没有输入或输出参数。因此，`Action` 可以表示 `()-> ()`。以下是一个示例用法：

```
using static System.Console;
Action action=() => WriteLine("Hello");
action();
```

这段代码将产生输出：`Hello`。

### E7.2

`(string, int)->string` 表示该函数接受一个字符串类型和一个 `int` 类型，并返回一个 `int`。因此，`Func<string, int, int>` 可以表示此函数类型。以下是一个示例用法：

# 练习解答

这段代码将产生输出 `这本书出版于 2023`。

## E7.3

可以。这段代码可以产生以下输出：

```
练习 7.3
```

这里你将列表中的每个元素增加了 5。这段代码表明，你可以根据内置函数 `Select` 定义一个自定义的 `Map` 函数。

## E7.4

可以。你可以使用演示 3 中的以下函数来验证结果：

```csharp
public static IEnumerable Bind(
    this IEnumerable container,
    Func<T, IEnumerable<R>> f)
{
    return container.SelectMany(f);
}
```

## E7.5

在问答 7.6 中，你看到 `Map` 函数的签名可以定义如下：

```
Map:(C, T->R)->C
```

注意 `T->R` 不一定是一个谓词函数（谓词函数返回一个布尔值：`true` 或 `false`）。但在 Filter 模式的情况下，你看到它使用了一个谓词函数。这就是为什么你在 `Where` 函数的签名中看到 `Func<T, bool>` 类型的存在。

## E7.6

该程序将产生输出：

```
练习 7.6
结果是：75
```

[提示：`5*1*3*5=75`]

## E7.7

该程序将产生以下输出：

```
练习 7.7
结果是：225
```

[提示：`1+8+27+64+125=225`]

## E7.8

该程序将产生以下输出：

```
练习 7.8
4 5 8 10 12 15
```

[提示：`1*4=4,1*5=5,2*4=8,2*5=10,3*4=12,3*5=15`]