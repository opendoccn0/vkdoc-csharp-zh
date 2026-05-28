# 5. 并行 LINQ

语言集成查询 (LINQ) 是 .NET 的一个重要补充。并行 LINQ (PLINQ) 是其并行实现，是并行编程不可或缺的一部分。本章将尝试为您简化这一主题。

## 预备知识

在本节中，我将阐明 PLINQ 的一些重要特性。仔细学习本节将帮助您更好地理解该主题。

### 命令式编程与声明式编程

对于 PLINQ 用户来说，理解命令式编程风格和声明式编程风格之间的区别非常有用。如果您已经了解它们，可以跳过本节。否则，请继续阅读。

命令式编程风格（也称为算法式编程）通过定义一系列命令或操作来描述*如何*解决问题。这种编程风格的特点是显式的控制流和可变状态。例如，有人可能会建议：“先做这一步，然后做那一步，最后得到结果。”命令式编程是一种逐步执行的方法。诸如 C#、C++、Visual Basic 和 Java 等面向对象的编程语言主要设计用于支持命令式编程。这就是为什么我假设您熟悉这种编码风格。

相比之下，声明式编程侧重于结果，而不试图控制程序的流程。开发人员不描述如何获得结果，而是关注*需要做什么*。更具体地说，在声明式编程中，开发人员专注于定义期望的结果，而不是指定逐步的指令，并让语言或框架处理实现细节。这就是为什么声明式编程通常与更高级别的抽象（如函数或表达式）相关联，并且它鼓励不变性和数据驱动的方法。像 SQL、HTML/CSS 以及 Haskell 和 F# 等函数式编程语言都是声明式编程的典范。

好消息是，虽然 C# 主要是面向对象的，但它也支持函数式编程。它有许多函数式特性，其中一些也很常见。为了遵循声明式编程，函数式程序员使用表达式，而不是语句。如果您熟悉 LINQ，您之前应该已经见过这种情况。由于函数式编程仅仅是声明式编程的一种形式，您可以说 C# 也支持声明式编程。

### PLINQ 支持声明式编程

现在，如果您需要进行并行编程，您可能希望将工作划分为多个任务，在不同的线程上执行这些任务，然后合并结果。好消息是，所有这些都由 PLINQ 使用的底层框架完成。这就是为什么它是声明式的，而不是命令式的。

### 理解 LINQ 大有裨益

微软文档说明如下（参见 [`https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/introduction-to-plinq`](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/introduction-to-plinq)）：

> *PLINQ 将全套 LINQ 标准查询运算符作为扩展方法实现到 `System.Linq` 命名空间中，并具有用于并行操作的附加运算符。PLINQ 将 LINQ 语法的简单性和可读性与并行编程的强大功能结合在一起。*

因此，LINQ 可以帮助您轻松学习和使用 PLINQ。让我详细说明：

*   LINQ 遵循函数式编码风格。它本质上是声明式的，对内存中的 `IEnumerable` 或 `IEnumerable<T>` 数据源进行操作，并支持延迟执行。**PLINQ 延续了这一传统：它做同样的事情。**

*   那么 LINQ 和 PLINQ 有何不同？PLINQ 代表您完成实现并行性所必需的工作：它将数据源划分为多个段，并使用多个处理器在单独的线程上并行地对每个段执行查询。这就是为什么特定的并行查询可能比相应的顺序查询快得多。

## 走向并行之路

如果您熟悉 LINQ 查询，那么您可以轻松地为其施加并行性。怎么做？您只需使用扩展方法 `AsParallel` 作为 PLINQ 的入口点。

为了说明，让我们考虑以下代码。给定一个数字列表，此代码选出能被 5 整除的数字：

```csharp
using static System.Console;
const int count = 30;
var numbers = Enumerable.Range(0, count);
// Using LINQ
var divisibleByFive=
numbers
.Where(x => x % 5 == 0);
WriteLine("\nNumbers divisible by 5 are:");
foreach(var x in divisibleByFive)
{
Write($"{x}\t");
}
```

毫不意外，此代码可以产生以下输出：

```
Numbers divisible by 5 are:
0       5       10      15      20      25
```

### 使用 AsParallel 将 LINQ 转换为 PLINQ

如果您想使用 PLINQ 查询，可以在之前的 LINQ 查询中使用 `AsParallel` 扩展方法，如下所示：

```csharp
var divisibleByFive=
numbers
.AsParallel()
.Where(x => x % 5 == 0);
// There is no other change in the previous program
```

执行时，此修改后的代码可能会产生不同的输出。以下是一个示例：

```
Numbers divisible by 5 are:
0       10      20      25      5       15
```

注意

您可以放心地假设输出在您的计算机上会有所不同。

### 使用 ParallelEnumerable 类

由于我在之前的程序中使用了 `Enumerable` 类，因此我使用了 `AsParallel()` 来使其并行化。由于 `ParallelEnumerable` 类是 `Enumerable` 的并行等效类，我也可以直接使用 `ParallelEnumerable` 类。例如，我可以编写如下代码：

```csharp
numbers = ParallelEnumerable
.Range(0, 30)
.Where(x => x % 5 == 0);
// 之前的程序没有其他变化
```

执行此查询后，我的计算机产生以下输出：

```
Numbers divisible by 5 are:
0       5       10      20      25      15
```

执行类似的代码时，你可能会期望在并行环境中看到无序的输出。这是正常的。但是，你必须注意，**顺序输出并不表示相应的代码没有并行执行。此外，PLINQ 查询也有可能遵循顺序执行**。为什么？微软声明如下（参见 [`https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/introduction-to-plinq#parallel-vs-sequential-queries`](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/introduction-to-plinq%2523parallel-vs-sequential-queries)）：

> *如果 PLINQ 在可能昂贵的并行算法或廉价的顺序算法之间进行选择，它会默认选择顺序算法。*

因此，计算机可以为查询生成有序输出以及无序输出。但是，如果你确信以并行模式运行查询是有益的，则可以通过使用 `WithExecutionMethod` 来指示 PLINQ 强制并行。PLINQ 还可以帮助你控制并行度。这在处理 I/O 密集型操作时很有帮助。我稍后会讨论这一点。

注意

你可以下载项目 `Demo_LinqToPlinq` 来比较不同的方法及其对应的结果。

### 介绍 ForAll

请注意，当你使用 `Enumerable.Range(0, count);` 时，`Range` 方法返回一个 `IEnumerable<int>`。但是当你使用 `ParallelEnumerable.Range(0, count);` 时，`Range` 方法返回 `ParallelQuery<int>`。你应该记住这一点。事实上，如果你研究以下查询：

```csharp
divisibleByFive =
numbers
.AsParallel()
.Where(x => x % 5 == 0);
```

你会发现 `AsParallel` 方法也返回一个 `ParallelQuery<int>`，这是一个重要的类。请参考 [`https://learn.microsoft.com/en-us/dotnet/api/system.linq.parallelquery-1?view=net-8.0`](https://learn.microsoft.com/en-us/dotnet/api/system.linq.parallelquery-1%253Fview%253Dnet-8.0)，其中指出 `ParallelQuery<Tsource>` 表示一个并行序列，并且此类继承自 `ParallelQuey` 和 `IEnumerable<TSource>`。在那里你还会找到许多有用的方法和扩展方法。

在这些方法中，我经常喜欢在我的代码中使用 `ForAll` 扩展方法。让我在下面的程序中编写一个简单的查询：

```csharp
using static System.Console;
const int count = 30;
WriteLine("\nNumbers divisible by 5 are:");
ParallelEnumerable
.Range(0, count)
.Where(x => x % 5 == 0)
.ForAll(num=>Write($"{num}\t"));
```

以下是此程序的一些示例输出：

```
Numbers divisible by 5 are:
0       10      25      5       20      15
```

**作者注：** 当你下载 `Demo_LinqToPlinq` 时，你可以看到这段代码。

作为一名 C# 开发人员，你对 `foreach` 和 `for` 循环很熟悉。你还在第 3 章中了解了它们的并行版本。这次你看到了 `ForAll` 方法，并了解到该方法也帮助你并行地为源中的每个元素调用指定的操作。

现在，你可能想知道是使用 `ForAll` 还是 `Foreach` 或 `For`。让我们参考 [`https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/potential-pitfalls-with-plinq#prefer-forall-to-foreach-when-it-is-possible`](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/potential-pitfalls-with-plinq%2523prefer-forall-to-foreach-when-it-is-possible) 来了解微软对此的看法。文档建议如下：

> *使用 `ForAll` 方法使每个线程能够输出自己的结果。*

### 问答环节

**问 5.1 为什么微软建议使用 `ForAll` 而不是 `ForEach`？**

当你在 `foreach` 循环中使用并行查询结果时，查询结果需要合并回一个线程，并由枚举器串行访问。虽然这一步在某些情况下是必要的，但并非在所有情况下都是强制性的。因此，你明白通过避免合并步骤，可以提高性能。`ForAll` 做了同样的事情，但它不需要最后的合并步骤。

这就是为什么微软这样说（参见 [`https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/potential-pitfalls-with-plinq`](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/potential-pitfalls-with-plinq)）：

> *同样的问题也适用于 `Parallel.ForEach`。换句话说，应该强烈推荐使用 `source.AsParallel().Where().ForAll(...)` 而不是 `Parallel.ForEach(source.AsParallel().Where(), ...)`。*

## 熟悉 PLINQ

现在让我们更详细地探索 PLINQ。你理解到，虽然 LINQ 支持声明式编程，但执行是顺序的。但是当你处理大量数据时，你可能对并行执行感兴趣。PLINQ 就是为此而生的。所以，是时候进行更多编码了。让我们开始吧。

### 第一个程序

在下面的程序中，我使用 `Enumerable` 的 `Range` 方法生成一些数字。之后，你将看到一个 PLINQ 查询，它检查一个数字是否能被 5 整除。如果可以，它将数字增加 100。此查询还将向你显示过程中涉及的不同任务 ID。最后，我使用传统的 `foreach` 循环显示这些数字。

注意

稍后你会看到我使用 `ForAll` 函数而不是 `foreach` 循环或 `ForEach` 函数。由于这只是开始，让我们慢慢学习。

#### 演示 1

以下是完整的程序：

```csharp
using static System.Console;
WriteLine("Introduction to PLINQ.");
var numbers = Enumerable.Range(1, 27);
// The query to get the new numbers.
var newNumbers =
numbers
.AsParallel()
.Where(x => x % 5 == 0)
.Select(num =>
{
WriteLine($" Processing: {num} ID:{Task.CurrentId}");
return num + 100;
});
WriteLine("The changed numbers are as follows:");
foreach (var number in newNumbers)
{
Write($"{number}\t");
}
```

#### 输出

以下是一些示例输出：

```
Introduction to PLINQ.
The changed numbers are as follows:
Processing: 15 ID:4
Processing: 10 ID:3
Processing: 25 ID:5
Processing: 5 ID:2
Processing: 20 ID:4
110     115     125     105     120
```

#### 分析

你可以看到 PLINQ 查询并行处理了这些数字。请注意，更新了五个数字，并且此过程涉及四个不同的任务（ID 2、3、4 和 5）。

如果你再次执行该程序，你可能会注意到这些数字以不同的顺序出现。这没问题。因为你无法提前预测处理顺序。

#### 问答环节

**问 5.2 上一个输出的最后一行显示元素是无序的。我理解在并行环境下，这是预期的输出。但我很好奇，在使用 PLINQ 时，是否可以控制输出中元素的顺序？**

可以。如果你使用 `AsOrdered()` 更新查询，如下所示：

```csharp
var newNumbers =
numbers
.AsParallel()
.AsOrdered()
.Where(x => x % 5 == 0)
.Select(num =>
{
WriteLine($" 处理中: {num} ID:{Task.CurrentId}");
return num + 100;
});
```

你可以看到输出如下（注意最后一行元素是有序的）：

```
// 为聚焦讨论，未显示之前的输出行
105     110     115     120     125
```

**问 5.3 为什么“更改后的数字如下”这段文本会打印在“处理中...”之前，尽管在代码中它写在上面？**

这是因为你观察到了**延迟执行**，即我们不会计算表达式，直到需要实际值时才计算。微软对此有如下说明（参见 [`https://learn.microsoft.com/en-us/dotnet/standard/linq/deferred-execution-lazy-evaluation`](https://learn.microsoft.com/en-us/dotnet/standard/linq/deferred-execution-lazy-evaluation)）：

> *当你需要操作大型数据集合时，延迟执行可以极大地提高性能，尤其是在包含一系列链式查询或操作的程序中。*

然而，某些查询运算符（及其对应的方法语法函数）会促进**立即执行**。在此上下文中，微软声明如下：

> *立即执行意味着数据源被读取一次，操作执行一次。所有返回标量结果的标准查询运算符都会立即执行。你可以使用 `Enumerable.ToList` 或 `Enumerable.ToArray` 方法强制查询立即执行。立即执行提供的是查询结果的重用，而非查询声明的重用。结果被检索一次，然后存储起来供将来使用。*

因此，如果你想执行立即执行，可以更新查询，追加 `ToList()`，如下所示：

```csharp
var newNumbers =
numbers
.AsParallel()
.Where(x => x % 5 == 0)
.Select(num =>
{
WriteLine($" 处理中: {num} ID:{Task.CurrentId}");
return num + 100;
})
.ToList();
```

做出此更改后，你可以再次运行程序，得到如下输出：

```
PLINQ 简介。
处理中: 10 ID:3
处理中: 25 ID:5
处理中: 5 ID:2
处理中: 15 ID:4
处理中: 20 ID:4
更改后的数字如下：
105     110     115     120     125
```

请注意，为了获得有序输出，我并没有使用 `AsOrdered` 扩展方法。

### 并行查询是否比顺序查询运行得更快？

有趣的一点是，尝试进行并行查询并不能保证它比相应的顺序查询更快。事实上，如果你使用昂贵的分区策略，它可能会显著减慢执行速度。因此，在尝试并行化查询之前，理解查询的复杂性非常重要。

为了进一步说明这一点，让我展示一些示例程序。请阅读接下来的三个程序（演示 2 到演示 4）。

### 演示 2

这里我测量了三个等效代码段的执行时间。给定一些数字，每个部分显示那些能被 5 整除的数字。第一个代码段使用传统的 `foreach` 循环，下一个代码段使用一个 LINQ 查询，最后一个使用一个 PLINQ 查询，如下所示：

```csharp
using System.Diagnostics;
using static System.Console;
var numbers = Enumerable.Range(0, 31);
Stopwatch sw;
sw = Stopwatch.StartNew();
WriteLine("能被 5 整除的数字（使用 foreach 循环）：");
foreach (int num in numbers)
{
if (num % 5 == 0)
{
Write($"{num}\t");
}
}
sw.Stop();
WriteLine($"耗时:{sw.ElapsedMilliseconds} ms");
sw = Stopwatch.StartNew();
WriteLine("\n 能被 5 整除的数字（使用 LINQ 和 ForEach 函数）：");
numbers
.Where(num => num % 5 == 0)
.ToList()
.ForEach(num => Write($"{num}\t"));
sw.Stop();
WriteLine($"耗时:{sw.ElapsedMilliseconds} ms");
sw = Stopwatch.StartNew();
WriteLine("\n 能被 5 整除的数字（使用 PLINQ 和 ForAll 函数）：");
numbers
.AsParallel()
.Where(num => num % 5 == 0)
.ForAll(num => Write($"{num}\t"));
sw.Stop();
WriteLine($"耗时:{sw.ElapsedMilliseconds} ms");
```

### 输出

在我的电脑上，大多数情况下，使用 PLINQ 查询的代码块比其他代码段花费了更多的执行时间。让我提供一个示例供你参考：

```
能被 5 整除的数字（使用 foreach 循环）：
0       5       10      15      20      25      30      耗时:12 ms
能被 5 整除的数字（使用 LINQ 和 ForEach 函数）：
0       5       10      15      20      25      30      耗时:3 ms
能被 5 整除的数字（使用 PLINQ 和 ForAll 函数）：
5       20      25      30      10      0       15      耗时:23 ms
```

### 分析

你可以很容易地推断这是由于并行处理带来的开销。然而，由于我的数据集非常小，当我选择并行处理时，无法获得太多好处。

**注意点**

我使用 `ElapsedMilliseconds` 来测量性能。[`https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/how-to-measure-plinq-query-performance`](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/how-to-measure-plinq-query-performance) 上的文档建议，为了进行更精细的测量，你应该使用 `ElapsedTicks` 而不是 `ElapsedMilliseconds`。它还声明如下：

> 要更深入、更丰富地了解查询线程之间以及与其他正在运行的进程的交互，请使用并发可视化工具。

本章的主要目标是理解 PLINQ 的基础知识。对并发可视化工具的讨论超出了本书的范围。

### 问答环节

**问 5.4** 在演示 2 中，PLINQ 查询使用了 `ForAll` 函数而不是 `ForEach`。这背后有什么特别的考虑吗？

由于我不需要在最后合并结果（参见问答环节 5.1），遵循微软的建议，我倾向于使用 `ForAll` 而不是 `ForEach`。

### 演示 3

现在考虑以下程序，它在 LINQ 中使用了一个耗时的 `GetResult` 方法：

```csharp
using System.Diagnostics;
using static System.Console;
Stopwatch sw = Stopwatch.StartNew();
var numbers = Enumerable.Range(0, 4);
var results =
numbers
.Select(x => GetResult(x + 1));
results
.ToList()
.ForEach(x => WriteLine(x + "\t"));
sw.Stop();
WriteLine($"耗时: {sw.ElapsedMilliseconds} ms");
static int GetResult(int number)
{
int waitTimeMs = number * 1000;
// 模拟延迟
Thread.Sleep(waitTimeMs);
return waitTimeMs;
}
```

### 输出

你可以很容易地预测执行时间不会少于 (1000+2000+3000+4000) ms。我为你提供了一些示例输出：

```
耗时: 10098 ms
```

### 启用并行化

如果你使用的是多核机器，等效的 PLINQ 查询可以提高性能。那么，让我们通过如下更新之前的查询来启用并行化：

```csharp
// 之前的代码没有变化
var results =
numbers
.AsParallel()
.Select(x => GetResult(x + 1));
// 其余代码没有变化
```

### 输出

再次执行程序。以下是一些示例输出：

```
耗时: 4075 ms
```

### 分析

可以看到，程序现在的运行速度几乎快了 2.5 倍。如果继续增加数字，不同方法之间的时间差异还会进一步扩大。

演示 2 和演示 3 还表明，某些 PLINQ 查询可以提升程序性能，但并非所有 PLINQ 查询都如此。

**注意** 在此背景下，我建议你阅读 Igor Ostrovsky 在[`https://devblogs.microsoft.com/pfxteam/plinq-queries-that-run-sequentially/`](https://devblogs.microsoft.com/pfxteam/plinq-queries-that-run-sequentially/)上的观点。

### 问答环节

**问 5.5** 在演示 3 中，你使用了以下代码段：

```csharp
var results =
numbers
.Select(x => GetResult(x+1));
results
.ToList()
.ForEach(x => WriteLine(x + "\t"));
```

但在我看来，你可以使用如下单个查询：

```csharp
numbers
.Select(x => GetResult(x + 1))
.ToList()
.ForEach(x => WriteLine(x + "\t"));
```

这背后有什么特殊原因吗？

观察得很仔细。`ToList` 方法会强制立即执行，但我选择了延迟执行。

**问 5.6** 在演示 3 中，你使用了 `ForEach` 函数而不是 `foreach` 循环。你认为 `ForEach` 比 `foreach` 更好吗？

不，实际上 `foreach` 可能比 `ForEach` 更具可读性。但我发现 `ForEach` 在某些场景下很有用，原因如下：

*   可以缩短代码长度。
*   一旦你开始使用方法链来组合函数，你会发现在长链的末尾使用它更具可读性。事实上，在并行编程中，你可能会注意到类似的编码风格。

在演示 3 中，既然你已经通过 `ToList()` 将结果转换为列表，那么使用 `ForEach` 是一个合理的选择。然而，如果你不需要转换为列表，并且希望对循环有更多控制，那么 `foreach` 可能是更好的选择。

**注意**

在演示 3 中，我没有更改 `ForEach` 函数，只是为了方便比较 LINQ 查询及其等效的 PLINQ 查询。不过，遵循微软的建议，我建议尽可能使用 `ForAll` 函数代替 `ForEach` 函数，特别是为了让每个线程都能输出自己的结果。

**问 5.7** `ForEach` 函数仅在 `List<T>` 类中定义。其他数据结构不支持类似功能。所以，在我看来它的用途有限。是这样吗？

你也可以定义扩展方法，为其他数据结构提供类似支持。如果有兴趣，可以下载项目 `Demo_TraversingDictionaryUsingForEach`，其中包含一个示例实现。

**作者注：** 我在另一本由 Apress 出版的《Introducing Functional Programming Using C#》一书中展示了这个程序。

### 强制并行与控制并行度

如前所述，在某些情况下，PLINQ 可能会顺序执行查询。但是，如果你确信以并行模式运行查询是有益的，可以指示 PLINQ 强制并行。PLINQ 还可以帮助你控制并行度。这在处理 I/O 密集型操作时很有用。让我们来探讨一下。

#### 演示 4

在演示 2 中，我们分析了三个等效代码段的性能。现在让我们在该演示中追加一个代码段。请注意，通过这段代码，我尝试使用两个有用的方法（`WithExecutionMode` 和 `WithDegreeOfParallelism`）来强制并行并控制并行度。这里我将以下代码段追加到演示 2 中，并再次测量执行时间：

```
// 之前的代码见演示 2
sw = Stopwatch.StartNew();
WriteLine("\n 能被 5 整除的数字（使用 PLINQ(dop-4)：");
numbers
.AsParallel()
.WithExecutionMode(ParallelExecutionMode.ForceParallelism)
.WithDegreeOfParallelism(4)
.Where(num => num % 5 == 0)
.ForAll(num => Write($"{num}\t"));
sw.Stop();
WriteLine($"耗时：{sw.ElapsedMilliseconds} 毫秒");
```

#### 输出

我的电脑显示，新增的代码段性能显著提升。以下是部分示例输出（请参见粗体部分）：

```
能被 5 整除的数字（使用 foreach 循环）：
0       5       10      15      20      25      30   耗时：14 毫秒
能被 5 整除的数字（使用 LINQ 和 ForEach 函数）：
0       5       10      15      20      25      30   耗时：1 毫秒
能被 5 整除的数字（使用 PLINQ 和 ForAll 函数）：
10      15      25      30      0       5       20   耗时：22 毫秒
能被 5 整除的数字（使用 PLINQ(dop-4)：
25      20      30      10      15      0       5    耗时：1 毫秒
```

**注意要点**

文档建议如下（参见 [`https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/introduction-to-plinq#parallel-vs-sequential-queries`](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/introduction-to-plinq#parallel-vs-sequential-queries)）：

> 在查询执行大量非计算密集型工作（如文件 I/O）的情况下，指定大于机器核心数的并行度可能是有益的。

我相信仔细研究本节内容能让你对 PLINQ 有基本了解。是时候进一步探索这个主题了。请继续阅读。

## 合并数据

在并发环境中，你会处理多个线程。通过执行并行查询，你可以将复杂工作划分为多个部分，并在不同线程中执行这些部分。完成后，你可能需要合并结果。简要来说，步骤如下：

*   将数据分区为多个部分。

*   多个线程处理这些部分并产生相应结果。

*   最后，收集这些结果并组合（即合并）它们。换句话说，消费者消费这些线程产生的结果。

最后一步很常见，但并非所有情况都必需。通常，这取决于你对应用程序执行的操作。

例如，你可能希望使用 `foreach` 循环在特定线程上消费这些结果。这种情况要求你在执行循环之前合并这些结果。但是，如果只关心显示输出，那么 `ForAll` 可能是更好的选择。

### 合并选项

现在的问题是：**如果需要，如何合并数据？** 这个问题的答案可以引导我们采用多种方法，例如：

*   在合并之前缓冲所有数据。然后将整个数据集传递给消费线程。

*   逐块缓冲数据，并定期将这些块传递给消费线程。

*   一旦元素可用就立即生成。请注意，在这种方法中，在将数据发送到消费线程之前，你不需要维护任何缓冲区。这类似于“流式”传输数据。

要使用这些选项，你可以使用 `WithMergeOptions` 方法。这是一个扩展方法，接受 `ParallelMergeOptions` 作为参数。进一步研究可以发现，`ParallelMergeOption` 是一个枚举类型，包含四个成员：`Default`、`NotBuffered`、`AutoBuffered` 和 `FullyBuffered`。展开 `Default` 成员，可以看到默认合并类型是自动缓冲。图 5-1 显示了一个供参考的示例截图。

![](img/617342_1_En_5_Fig1_HTML.jpg)

代码片段。命名空间 `System.Linq` 包含公共枚举 `ParallelMergeOptions`，其中包含 `Default = 0`, `NotBuffered = 1`, `AutoBuffered = 2`, `FullyBuffered = 3`。

图 5-1

`ParallelMergeOptions` 的成员

#### 演示 5

让我们来看一个演示。该演示的目标是练习不同的合并选项并观察其结果。

以下程序使用 PLINQ 查询生成一些数据。在生成数据时，它使用了 `FullyBuffered` 选项。你将看到以下查询：

```
var incrementedvalues =
numbers
.AsParallel()
.WithMergeOptions(ParallelMergeOptions.FullyBuffered)
.Select(x =>
{
var temp = Math.Pow(x,2);
Write($"[{temp}]");
return temp;
});
```

你可以看到，我使用了方括号（`[]`）来标记程序正在生成的数据。

随后，你将看到一个用于消费这些数据的 `foreach` 循环，如下所示：

```
foreach (var number in incrementedvalues)
{
Write($"{number} \t");
}
```

你明白这是一个遵循并行生产者-消费者模式的简单演示。让我们来看完整的程序：

```
using static System.Console;
List numbers = Enumerable.Range(1, 25).ToList();
WriteLine("正在计算平方。");
var incrementedvalues =
numbers
.AsParallel()
.WithMergeOptions(ParallelMergeOptions.FullyBuffered)
.Select(x =>
{
var temp = Math.Pow(x,2);
Write($"[{temp}]");
return temp;
});
foreach (var number in incrementedvalues)
{
Write($"{number} \t");
}
```

#### 输出

以下是部分示例输出：

```
正在计算平方。
[196][1][400][64][81][100][121][144][225][441][4][256][289][324][361][169][484][9][529][16][25][576][625][36][49]1     4        9       16      25      36      49      64      81      100     121     144     169     196     225     256    289      324     361     400     441     484     529     576     625
```

输出显示，在生成所有数据之后，程序才开始消费这些数据。现在将选项更改为 `NotBuffered`。以下是更新后的查询：

```
var incrementedvalues =
numbers
.AsParallel()
.WithMergeOptions(ParallelMergeOptions.NotBuffered)
.Select(x =>
{
var temp = Math.Pow(x,2);
Write($"[{temp}]");
return temp;
});
```

以下是此更改的部分示例输出：

```
正在计算平方。
[400][1][196][64][441][484][225][81][4][529][576][100][9][16]1  [121][256][289][324][361][144][625][25]64       [169][36]196    400     [49]4   81      225     441     9       100     256     484     16      121     289     529     25     144      324     576     36      169     361     625     49
```

输出显示，程序在所有数据生成完毕之前就开始消费数据（例如，可以看到 `1` 出现在 `[121]` 之前，`64` 出现在 `[169]` 之前，等等）。

### 建议

在结束本节之前，我希望你注意查询中使用的运算符。它们是所需缓冲区类型的重要指示器。例如，`Reverse` 或 `OrderBy` 在完整数据生成之前无法产生任何元素。相反，`ForAll` 可以立即产生元素，它不需要任何缓冲区。

### 问答环节

**问 5.8 我理解在某些特殊查询中，我可能需要在生成完整数据后才能产出结果。在这些情况下，我需要使用 `FullyBuffered` 选项。但是，如果我选择了不同的选项会怎样？例如，我想知道如果不选择 `FullyBuffered` 选项，而是选择 `NotBuffered` 这样的不同选项，会发生什么？会导致编译时错误吗？**

不会。在这些情况下，请求将被忽略。这里有一个例子。将前面程序中的 PLINQ 查询替换为以下内容（注意粗体部分的变化）：

```
var orderedList =
numbers
.AsParallel()
.WithMergeOptions(ParallelMergeOptions.NotBuffered)
.Select(x =>
{
var temp = Math.Pow(x, 2);
Write($"[{temp}]");
return temp;
})
.OrderDescending();
```

以下是此更改后的部分示例输出：

```
[1][196][225][256][289][400][441][484][529][576][625][324][361][4][9][16][25][64][36][49][81][100][121][144][169]625   576      529     484     441     400     361     324     289     256     225     196     169     144     121     100    81       64      49      36      25      16      9       4       1
```

你可以看到，数据消费仅在所有数据生成之后才开始。

请注意，由于 PLINQ 足够智能，在大多数情况下你无需指定合并选项。但通过测试和经验，你可能会决定在某些情况下选择非默认选项是有益的。例如，为了使用户界面响应更迅速，你可能会选择这些非默认选项。

## 管理特殊场景

在第 2 章中，你学习了在任务编程中处理异常和管理取消。这些概念同样适用于使用 PLINQ 的情况。让我们看一些案例研究。

### 处理异常

阅读以下要点以理解即将展示的程序：

*   首先，程序生成一些数字。

*   完成后，它使用一个 PLINQ 查询执行多项操作。

*   首先，它筛选出能被 10 整除的数字。

*   然后，它计算这些数字的平方。例如，一旦找到数字 10，就会将其计算为 `10*10=100`。

*   查询的最后一部分在控制台中显示计算出的值。

*   为了显示计算出的值，我使用了 `ForAll` 方法，因为我不需要对输出进行排序。

*   当转换后的数字大于 6400 时，我创建了一个异常情况。在这种情况下，程序抛出一个自定义异常。为了便于阅读，我将此异常命名为 `ExceedsCustomLimitException`。

现在要理解，由于 PLINQ 查询引发了异常，我需要处理这种情况。以下程序使用你在第 2 章中学到的概念来处理这种情况。这就是为什么你也会在这个程序中看到一个用于处理 `AggregateException` 的 `catch` 块。

#### 演示 6

以下是完整的程序：

```
using static System.Console;
using CustomExceptions;
var numbers = Enumerable.Range(0, 100);
try
{
numbers
.AsParallel()
.Where(x => x % 10 == 0)
.Select(
x =>
{
int temp = x * x;
if (temp > 6400)
throw new ExceedsCustomLimitException($"计算值 {temp} 超过了 6400");
WriteLine($"{x} 由任务:[{Task.CurrentId}] 处理");
return temp;
}
)
.ForAll(num => WriteLine($"计算出的数字是: {num}"));
}
catch (AggregateException ae)
{
// 方法-1
foreach (Exception e in ae.InnerExceptions)
{
WriteLine($"错误类型: {e.GetType().Name}, 消息: {e.Message}");
}
//// 方法-2
// ae.Handle(e =>
// {
//     WriteLine($"错误类型:{e.GetType().Name},
//     消息:{e.Message}");
//     return true;
// });
}
namespace CustomExceptions
{
public class ExceedsCustomLimitException : Exception
{
public ExceedsCustomLimitException()
{
// 其他代码（如果有）
}
public ExceedsCustomLimitException(string message)
: base(message)
{
// 其他代码（如果有）
}
public ExceedsCustomLimitException(string message, Exception inner): base(message, inner)
{
// 其他代码（如果有）
}
}
}
```

#### 输出

以下是部分示例输出：

```
30 由任务:[3] 处理
80 由任务:[5] 处理
计算出的数字是: 6400
50 由任务:[4] 处理
计算出的数字是: 2500
60 由任务:[4] 处理
计算出的数字是: 3600
0 由任务:[2] 处理
计算出的数字是: 900
70 由任务:[4] 处理
40 由任务:[3] 处理
计算出的数字是: 1600
计算出的数字是: 4900
计算出的数字是: 0
10 由任务:[2] 处理
计算出的数字是: 100
20 由任务:[2] 处理
计算出的数字是: 400
错误类型: ExceedsCustomLimitException, 消息: 计算值 8100 超过了 6400
```

### 处理取消操作

你也可以管理取消操作。其方法与你在第 2 章中看到的几乎相同。为了向你展示一个在 PLINQ 查询执行期间处理取消操作的示例案例，我现在将修改之前的程序（演示 6）。

由于此程序旨在同时处理异常和取消操作，我也稍微更新了逻辑。让我们回顾一下重要的更改。

在演示 6 中，每当计算出的数字大于 6400 时，我都会抛出一个自定义异常。这次我不仅检查计算出的数字，还会生成（并检查）一个随机数。如果这个随机数是偶数且计算值大于 6400，则抛出自定义异常。然而，如果随机数是奇数且计算值大于 6400，则触发取消操作。这就是为什么你会在接下来的程序中看到以下代码：

```
if (temp > 6400)
{
if (random % 2 == 0)
{
throw new ExceedsCustomLimitException($"计算值 {temp} 超过 6400");
}
else
{
cancellationTokenSource.Cancel();
}
}
```

为了处理取消场景，程序创建了一个 `CancellationToken` 实例。因此，你会看到以下几行代码：

```csharp
CancellationTokenSource cancellationTokenSource = new();
CancellationToken token = cancellationTokenSource.Token;
```

但最重要的部分是理解如何将 `CancellationToken` 实例关联到查询。你会看到扩展方法 `WithCancellation` 的使用，如下所示：

```csharp
numbers
.AsParallel()
.Where(x => x % 10 == 0)
.WithCancellation(token)
.Select(
x =>
{
// 此处为一些代码
}
);
```

这次你可能需要一个 `catch` 块来处理 `OperationCanceledException`。因此，你还会看到以下代码块：

```csharp
catch (OperationCanceledException oce)
{
WriteLine($"错误:{oce.Message}");
}
```

你应该能轻松理解程序的其余部分。现在让我们来看一下。

## 演示 7

以下是完整的程序。请注意以粗体显示的重要更改。

```csharp
using static System.Console;
using CustomExceptions;
var numbers = Enumerable.Range(0, 100);
CancellationTokenSource cancellationTokenSource = new();
CancellationToken token = cancellationTokenSource.Token;
try
{
numbers
.AsParallel()
.Where(x => x % 10 == 0)
.WithCancellation(token)
.Select(
x =>
{
int temp = x * x;
int random = new Random().Next(0, 2);
if (temp > 6400)
{
if (random % 2 == 0)
{
throw new ExceedsCustomLimitException($"计算值 {temp}
超过 6400");
}
else
{
cancellationTokenSource.Cancel();
}
}
WriteLine($"{x} 由任务:[{Task.CurrentId}]处理");
return temp;
}
)
.ForAll(num => WriteLine($"计算出的数字是: {num}"));
}
catch (AggregateException ae)
{
// 方法-1
foreach (Exception e in ae.InnerExceptions)
{
WriteLine($"错误类型: {e.GetType().Name}, 消息:{e.Message}");
}
//// 方法-2
// ae.Handle(e =>
// {
//     WriteLine($"错误类型:{e.GetType().Name}, 消息:{e.Message}");
//     return true;
// });
}
catch (OperationCanceledException oce)
{
WriteLine($"错误: {oce.Message}");
}
// CustomExceptions 命名空间相同。为避免重复，此处不再展示。
```

注意

你可以从 Apress 网站下载项目 `Demo7_ManagingCancellations` 以查看完整实现。它位于第 5 章文件夹中。

## 输出

以下是当触发取消操作时我得到的一些示例输出：

```
30 由任务:[3]处理
80 由任务:[5]处理
计算出的数字是: 6400
50 由任务:[4]处理
计算出的数字是: 2500
计算出的数字是: 900
60 由任务:[4]处理
0 由任务:[2]处理
计算出的数字是: 0
计算出的数字是: 3600
70 由任务:[4]处理
计算出的数字是: 4900
10 由任务:[2]处理
计算出的数字是: 100
90 由任务:[5]处理
40 由任务:[3]处理
计算出的数字是: 1600
计算出的数字是: 8100
20 由任务:[2]处理
计算出的数字是: 400
错误: 查询已通过提供给 WithCancellation 的令牌取消。
```

**作者注：** 每当程序引发另一个异常（`ExceedsCustomLimitException`）时，你应该会看到与演示 6 中类似的输出。因此，我不再重复展示输出。

## 问答环节

**Q5.9 如果我在用户代码中处理取消操作，是否需要在查询定义中使用 `WithCancellation` ？**

不需要。然而，微软并不希望你避免使用它。文档中说明如下（参见 [`https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/how-to-cancel-a-plinq-query`](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/how-to-cancel-a-plinq-query)）：

> *当你在用户代码中处理取消操作时，不必在查询定义中使用 `WithCancellation`。但我们建议你使用 `WithCancellation`，因为 `WithCancellation` 对查询性能没有影响，并且它使得查询运算符和你的用户代码都能处理取消操作。*

微软的建议

我建议你访问 [`https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/how-to-cancel-a-plinq-query`](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/how-to-cancel-a-plinq-query)。在那里你可以找到一些额外的信息以及关于此主题的有用指南。

## 练习聚合操作

聚合操作在编程中很常见。使用聚合函数，你可以从一组值中计算出一个单一值。LINQ 查询在这种情况下非常高效。让我展示几个代码片段来支持我的观点。

**示例 1：**

给定数字 1 到 10，以下代码创建每个数字的平方并计算这些平方的和：

```csharp
using static System.Console;
int sum = Enumerable
.Range(1, 10)
.Sum(x => x * x);
WriteLine($"平方和:{sum}");
```

**示例 2：**

给定这些数字，你也可以使用以下代码找到最大值：

```csharp
int max = Enumerable
.Range(1, 10)
.Max();
WriteLine($"最大值:{max}");
```

在这个示例中，如果你将 `Max` 函数替换为 `Average`，你也可以计算这些数字的平均值。

**你可能会注意到，`Sum`、`Max` 和 `Average` 方法不过是现成的扩展方法，用于帮助你执行聚合操作。**

### 顺序自定义聚合

除了使用专门的聚合方法，你还可以使用一个名为 `Aggregate` 的通用方法。此方法允许你执行自定义聚合。以下是一个示例，它也可以显示数字 1 到 10 的平方和（我选择了初始累加器值，即种子值 0）：

```csharp
int total = Enumerable
.Range(1, 10)
.Select(x => x * x)
.Aggregate(0, (subTotal, nxtNumber) => subTotal + nxtNumber);
WriteLine($"平方和: {total}");
```

如果你想查看中间值，我可以进一步修改查询如下：

```csharp
int total = Enumerable
.Range(1, 10)
.Select(x => x * x)
.Aggregate(0,(subTotal,nxtNumber) =>
{
int temp = subTotal+ nxtNumber;
WriteLine($"{subTotal}+{nxtNumber}={temp}");
return temp;
});
WriteLine($"平方和: {total}");
```

这次你可以看到以下非常清晰的输出：

```
0+1=1
1+4=5
5+9=14
14+16=30
30+25=55
55+36=91
91+49=140
140+64=204
204+81=285
285+100=385
平方和: 385
```

到目前为止，你已经看到了一些执行顺序执行的聚合操作。现在的问题是：我们如何在并行环境中执行自定义聚合？下一节将回答这个问题。

## 并行自定义聚合

在 `ParallelEnumerable` 类中，你会看到 `Aggregate` 方法的多个重载；见图 5-2。

![](img/617342_1_En_5_Fig2_HTML.jpg)

一段代码片段的截图。给出了一个命名空间 `System.Linq`，其中包含一个公共静态类。使用 `static` 关键字给出了几行代码。

图 5-2

聚合方法的重载

有趣的是，如果你查看这些方法，会发现一些在顺序实现中不可用的重载。让我选择一个特别为并行环境设计的复杂版本。如下所示：

```csharp
public static TResult Aggregate(
this ParallelQuery source,
TAccumulate seed,
Func updateAccumulatorFunc,
Func combineAccumulatorsFunc, Func resultSelector)
{
// 此处未显示实现
```

在我展示此方法的应用之前，建议你阅读方法定义，这在 Visual Studio 中很容易看到。该描述将帮助你理解此方法。简而言之，它的工作方式如下：

*   你选择一个种子值。

*   你将数据（源）划分为多个子分区，并对这些分区的每个元素应用一个累加器函数。

*   每个子分区将产生元素。另一个累加器函数将对这些产生的元素进行操作。

*   最终的累加器值将被转换为一个结果值。

在接下来的程序中，我保留了辅助注释，以帮助你匹配这些步骤。

### 演示 8

现在是另一个演示的时间，你将在并行环境中练习自定义聚合。上次你计算了 `1^(2)+2^(2)+ …+10.^(2)` 这次你在并行环境中计算相同的内容。以下是完整的程序：

```csharp
using static System.Console;
int parallelSum = ParallelEnumerable
.Range(1, 10)
.Select(x => x * x)
.Aggregate(
// 初始化小计/种子值。
0,
// 在每个线程上执行此操作
(subTotal, nxtNumber) =>
{
int temp = subTotal + nxtNumber;
WriteLine($"subTotal={subTotal}, next number={nxtNumber}, temp={temp} id:[{Task.CurrentId}]");
return temp;
},
// 聚合来自所有线程的小计
(total, subTotal) =>
{
int temp2 = total + subTotal;
WriteLine($"total={total},subTotal={subTotal},temp2={temp2}");
return temp2;
},
// 在返回之前处理最终结果（如果需要）
total => total
);
WriteLine($"平方和: {parallelSum}");
```

### 输出

与往常一样，输出在你的计算机上会有所不同。以下是在我的计算机上生成的一些示例输出：

```
subTotal=0, next number=16,temp=16 id:[3]
subTotal=0, next number=81,temp=81 id:[5]
subTotal=0, next number=49,temp=49 id:[4]
subTotal=0, next number=1,temp=1 id:[2]
subTotal=16, next number=25,temp=41 id:[3]
subTotal=81, next number=100,temp=181 id:[5]
subTotal=49, next number=64,temp=113 id:[4]
subTotal=1, next number=4,temp=5 id:[2]
subTotal=41, next number=36,temp=77 id:[3]
subTotal=5, next number=9,temp=14 id:[2]
total=14,subTotal=77,temp2=91
total=91,subTotal=113,temp2=204
total=204,subTotal=181,temp2=385
平方和: 385
```

### 分析

请注意，四个任务（ID 2、3、4 和 5）按如下方式执行计算：

*   任务 ID 2 将其最终小计计算为 14（参见 `id:[2]` 的最后一次出现）。

*   任务 ID 3 将其最终小计计算为 77。

*   任务 ID 4 将其最终小计计算为 113。

*   任务 ID 5 将其最终小计计算为 181。

随后，将这些小计相加，计算出最终的总和。

### 问答环节

**Q5.10 在上一个演示中，你没有在查询中使用 `AsParallel` 方法。这是故意的吗？**

你已经了解到 `ParallelEnumerable` 类是 `Enumerable` 的并行等价物。此外，请注意 `Enumerable.Range(1, 10)` 返回 `IEnumerable<int>`，但 `Enumerable.Range(1, 10).AsParallel()` 返回 `ParallelQuery<int>`。使用 `ParallelEnumerable.Range(1,10)`，你已经得到了一个 `ParallelQuery<int>`。由于我已经使用了 `ParallelEnumerable.Range`，因此不需要在查询中编写类似 `ParallelEnumerable.Range (1,10).AsParallel()` 的代码。但是，你可能会注意到，尽管有这种冗余调用，程序仍然可以工作。

## 练习

**E5.1** 从以下语句集中选出正确的语句：

1.  并行查询总是比顺序查询快。

2.  PLINQ 遵循声明式编程。

3.  `WithDegreeOfParallelism` 是一个扩展方法，可用于设置并行查询中的并行度。

4.  `ForAll` 扩展方法在最后不需要合并步骤。

5.  如果我们使用 `ForAll` 方法，执行顺序是确定的。

6.  如果你在 PLINQ 查询中指定了合并选项（如 `AutoBuffered`），系统可能会在必要时忽略该请求。

**E5.2** 你能编写一个使用 PLINQ 查询来查找 1 到 100 之间质数的程序吗？

**E5.3** 你能预测以下顺序查询的输出吗（注意这里有几行被注释掉了）？

```csharp
using static System.Console;
int numberAbove20ComesFirst =
Enumerable
.Range(1, 50)
// .AsParallel()
// .WithExecutionMode(ParallelExecutionMode.ForceParallelism)
// .WithDegreeOfParallelism(4)
.Where(x => x % 2 == 0)
.Aggregate
(
20,
(tempHighest, next) =>
{
if (tempHighest > 20)
{
return tempHighest;
}
else
{
int temp = tempHighest >= next ? tempHighest : next;
WriteLine($"seed={tempHighest}, next={next},temp={temp}");
return temp;
}
}
);
WriteLine($"第一个大于 20 的数字是: {numberAbove20ComesFirst}");
```

**E5.4** 取消注释上一个程序中的以下部分：

```csharp
// .AsParallel()
// .WithExecutionMode(ParallelExecutionMode.ForceParallelism)
// .WithDegreeOfParallelism(4)
```

你现在能预测输出吗？

**E5.5** 你能预测以下程序的输出吗？

```
using static System.Console;
var numbers = Enumerable.Range(0, 100);
CancellationTokenSource cts = new();
CancellationToken token = cts.Token;
var cancellationTask = Task.Run(() =>
{
    // 我们稍后将触发取消请求
    Thread.Sleep(300);
    cts.Cancel();
});
var anotherTask = Task.Run(SomeMethod, token);
anotherTask.Wait();
WriteLine("主线程结束。");
void SomeMethod()
{
    try
    {
        numbers
            .AsParallel()
            .Where(x => x % 10 == 0)
            .WithCancellation(token)
            .Select(
                x =>
                {
                    token.ThrowIfCancellationRequested();
                    Thread.Sleep(100);
                    return x;
                }
            )
            .ForAll(num=>WriteLine($"处理后的数字是: {num}"));
    }
    catch (AggregateException ae)
    {
        foreach (Exception e in ae.InnerExceptions)
        {
            WriteLine($"错误类型:{e.GetType().Name}, 消息:{e.Message}");
        }
    }
    catch (OperationCanceledException oce)
    {
        WriteLine($"错误:{oce.Message}");
    }
}
```

`E5.6` 你在本章中学习了并行自定义聚合。你能使用相同的概念计算 10 的阶乘吗？

## 总结

本章从一些有助于你更好理解 PLINQ 的预备知识讨论开始。然后向你展示了如何将顺序查询转换为并行查询。之后，讨论了 PLINQ 的不同方面。简而言之，它回答了以下问题：

*   为什么 PLINQ 是声明式的？
*   为什么某些 PLINQ 查询比顺序查询快（反之亦然）？
*   如何强制查询并行执行？
*   如何在输出结果之前使用不同的合并选项？
*   如何处理异常，以及在执行 PLINQ 查询时如何处理异常？
*   如何在并行环境中应用聚合？

## 练习解答

以下是本章练习的解答。

### E5.1

答案以粗体显示如下：

1.  并行查询总是比顺序查询更快。（**错误**）
2.  PLINQ 遵循声明式编程。（**正确**）
3.  `WithDegreeOfParallelism` 是一个扩展方法，可用于设置并行查询中的并行度。（**正确**）
4.  `ForAll` 扩展方法在末尾不需要合并步骤。（**正确**）
5.  如果使用 `ForAll` 方法，则执行顺序是确定的。（**错误**）
6.  如果在 PLINQ 查询中指定了合并选项（例如 `AutoBuffered`），系统在必要时可能会忽略该请求。（**正确**）

### E5.2

以下是一个示例程序：

```csharp
using static System.Console;
const int count = 100;
var numbers = Enumerable.Range(1, count);
var primes = numbers
    .AsParallel()
    .Where(x =>
    {
        if (x == 1) return false;
        if (x == 2) return true;
        var boundary = (int)Math.Floor(Math.Sqrt(x));
        for (int i = 2; i <= boundary; i++)
        {
            if (x % i == 0) return false;
        }
        return true;
    });
WriteLine("质数有：");
primes.ForAll(prime => Write(prime + "\t"));
```

该程序产生以下输出：

```
质数有：
2   3   5   7   11  13   17   19  23   29   31   37   41   43   47   53   59   61   67   71   73   79   83   89   97
```

**代码解释：** 如果一个数只能被 1 和它本身整除，那么它就是质数。例如，41 只能被 1 和 41 整除。这就是为什么检查一个数（比如 41）是否为质数时，你可以从 1 循环到 41，并发现你没有得到超过两个因数。但是，从数学上我们可以证明，不必循环到给定的数（比如 n），只需测试到 n 的平方根就足够了。这就是为什么我从 2 开始循环，并测试到给定数（即 100）的平方根。

### E5.3

该程序的输出是可预测的。最终值将始终是 22。以下输出清楚地表明控制流遵循了顺序执行：

```
seed=20, next=2,temp=20
seed=20, next=4,temp=20
seed=20, next=6,temp=20
seed=20, next=8,temp=20
seed=20, next=10,temp=20
seed=20, next=12,temp=20
seed=20, next=14,temp=20
seed=20, next=16,temp=20
seed=20, next=18,temp=20
seed=20, next=20,temp=20
seed=20, next=22,temp=22
第一个大于 20 的数是：22
```

### E5.4

经过此修改后，程序的输出变得不可预测。以下是我电脑上出现的一些示例输出：

```
seed=20, next=14,temp=20
seed=20, next=28,temp=28
第一个大于 20 的数是 28。
```

但是，请记住，由于我们执行的是不保留顺序的并行查询，因此数字可能以随机顺序处理。例如，当我在 SharpLab（[`https://sharplab.io`](https://sharplab.io)）上在线执行相同的程序时，我看到了以下输出：

```
seed=20, next=2,temp=20
seed=20, next=4,temp=20
seed=20, next=6,temp=20
seed=20, next=8,temp=20
seed=20, next=10,temp=20
seed=20, next=12,temp=20
seed=20, next=40,temp=40
第一个大于 20 的数是：40
```

### E5.5

同样，毫无疑问输出可能会变化。但我希望您注意此代码中如何处理取消请求。您可能会注意到我施加了一些强制延迟，以便在查询执行时触发取消操作。以下是我电脑上的一些示例输出：

```
已处理的数字是：0
已处理的数字是：80
已处理的数字是：30
已处理的数字是：90
已处理的数字是：40
已处理的数字是：10
已处理的数字是：20
错误：已通过提供给 WithCancellation 的令牌取消了查询。
主线程结束。
```

**注意事项**

请注意以下几点：

1.  要看到类似的输出，您可能需要调整休眠时间，以确保在查询开始执行时触发取消操作。
2.  请注意，主线程没有调用 `SomeMethod`。它是由一个单独的任务（另一个任务）调用的。这就是主线程没有受到任何未处理异常影响的原因。您还可以看到 `OperationCanceledException` 已经在 `SomeMethod` 内部被处理了。这就是为什么您可以立即捕获此异常。

**附加说明**：如果在 `SomeMethod` 内部缺少这个用于处理 `OperationCanceledException` 的 `catch` 块，可能会导致以下情况：`未处理的异常。System.AggregateException: 发生一个或多个错误。（一个任务被取消了。）` 这是因为这种情况要求您保护主线程内的 `Wait()` 调用。示例如下：

```csharp
// 前面的代码没有变化
var anotherTask = Task.Run(SomeMethod, token);
//anotherTask.Wait();
try
{
    anotherTask.Wait();
}
catch (AggregateException ae)
{
    foreach (Exception e in ae.InnerExceptions)
    {
        WriteLine($"错误类型：{e.GetType().Name}，消息：{e.Message}");
    }
}
// 其余代码没有变化
```

### E5.6

以下是一个示例程序。为了便于您理解，我保留了中间输出和任务 ID 的打印：

```csharp
using static System.Console;
int n = 10;
int factorial = ParallelEnumerable
```

# 6. 简化异步编程

就像准备早餐时你会并行执行许多活动一样，在编码世界中开发应用程序时，你也会希望开发能够并行执行任务的应用程序。这就是为什么如今你可以在手机上一边下载另一首歌，一边听你最喜欢的歌。没有人希望在等待一个任务完成时被阻塞而无法执行其他任务。我们都希望同时进行多项活动，而不是一个接一个地执行它们。快节奏的现代应用程序使用异步代码来匹配这样的现实世界场景。

那么，什么是异步编程呢？用编程术语来说，我们可以这样说：如果一个调用线程启动了一个长时间运行的任务，它不会等待该任务完成。相反，它会立即返回给调用者，以便调用者可以启动另一个任务（或继续剩余的工作）。与此同时，被启动的任务将继续运行。如果需要，最初的调用者可以再次回到之前的任务继续执行。这个过程可以一直持续，直到所有任务完成。

在过去，异步编程被认为是一项具有挑战性的活动，但现在事情变得简单了！C# 5.0 引入了两个有用的关键字来实现这一点：`async` 和 `await`。本章将讨论受益于使用它们的一些程序。

## async 和 await 简介

在早期版本的 C# 中，异步编程是可行的，但需要完成大量工作才能实现。尽管任务并行库（TPL）为我们简化了事情，但仍有改进的空间。`async` 和 `await` 关键字就是为了填补这些空白而引入的。

为了说明这一点，让我们考虑一个返回数字（比如 100）的同步方法：

```csharp
// 同步版本
static int GetHundred()
{
    WriteLine("方法正在编排数字。");
    Task.Delay(1500);
    WriteLine("方法恢复执行。");
    return 100;
}
```

它简单易懂。现在，让我展示一个使用 `async` 和 `await` 的异步版本。如下所示（注意粗体部分的更改）：

```csharp
// 异步版本
static async Task GetHundredAsync()
{
    WriteLine("方法正在编排数字。");
    await Task.Delay(1500);
    WriteLine("方法恢复执行。");
    return 100;
}
```

你可以看到以下更改：

*   方法名中添加了 `Async` 后缀。
*   返回类型现在是 `Task<int>`。
*   方法签名现在包含了 `async` 关键字。
*   该方法内部有一个 `await` 关键字。

你可能对这些更改感到疑惑。让我们逐一讨论。我稍后会讨论 `await` 关键字。首先，让我们检查一下 `async` 关键字。

**作者注：** 我经常看到 `await` 关键字、`await` 表达式、`await` 运算符和 `await` 语句在不同的文章/博客和资源中互换使用。例如，如果你想在 [`https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/) 查看 `await` 关键字的详细信息，你将被重定向到 [`https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/await`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/await)，其中使用了术语 `await` 运算符。

### 理解 async

你可以使用 `async` 修饰符来创建一个异步方法。在深入细节之前，让我们从命名约定开始。

#### 命名约定

文档说明如下（参见 [`https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/task-asynchronous-programming-model`](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/task-asynchronous-programming-model)）：

> 按照约定，异步方法的名称以 "Async" 后缀结尾。

你明白我对 `async` 方法遵循了这一命名约定。

#### 返回类型和参数

你可能对返回类型感到疑惑！你可能会想，既然异步方法（`GetHundredAsync`）的返回类型是 `Task<int>`，那么你必须在方法体中创建一个任务并返回它。但它没有返回 `Task<int>`，而是返回了 100，这是一个普通的 `int`。这怎么可能呢？这是可能的，因为我在方法签名中使用了 `async` 关键字。

通常，当你用 `async` 关键字标记一个方法时，该方法可以具有以下任何一种返回类型：

*   `Task<Result>`
*   `Task`
*   `void`

通常，在 `async` 方法内部，你也会看到 `await` 运算符。

注意要点

在你继续阅读之前，我希望你记住以下几点：

*   如果你使用 `void` 返回类型，则该方法不能被等待。因此，这个返回 `void` 的方法的调用者将无法捕获被调用方法可能抛出的任何异常。
*   此外，任何具有可访问的 `GetAwaiter` 方法的类型也可以用作返回类型。`ValueType<TResult>` 就是这样一个例子。我稍后会讨论它。
*   [`https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/async-return-types`](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/async-return-types) 上的文档讨论了几种更多的返回类型。例如，`IAsyncEnumerable<T>` 类型用于返回异步流的 `async` 方法。这个在线链接还讨论了其他类型，例如特定于 Windows 工作负载的 `IAsyncAction` 和 `IAsyncAction<TResult>`。现在，让我们尽可能简化事情，继续学习基础知识。

在结束本节之前，我希望你记住最后一点。如果你的 `async` 方法的返回类型是 `void` 或 `Task`，那么 `return` 语句只是 `return` 并且是可选的。例如，以下方法可以在没有 `return` 语句的情况下成功编译。

```csharp
static async Task SomeTaskAsync()
{
    WriteLine("SomeTaskAsync 被调用。");
    await Task.Delay(1000);
}
```

.Range(1, n)

.Aggregate(

// 初始化小计/种子值。

1,

// 在每个线程上执行此操作

(partialResult, nxtNumber) =>

{

int temp = partialResult * nxtNumber;

WriteLine($"部分值：{partialResult}，下一个数字：{nxtNumber}，临时值：{temp} id：[{Task.CurrentId}]");

return temp;

},

// 聚合所有线程的小计

(finalResult, individualResult) =>

{

int temp2 = finalResult * individualResult;

WriteLine($"最终结果：{finalResult}，单个结果：{individualResult}，temp2：{temp2}");

return temp2;

},

// 处理最终结果

total => total

);

WriteLine($"{n} 的阶乘是 {factorial}");

```

以下是一些示例输出：

```

部分值：1，下一个数字：4，临时值：4 id：[3]

部分值：1，下一个数字：9，临时值：9 id：[5]

部分值：1，下一个数字：1，临时值：1 id：[2]

部分值：1，下一个数字：7，临时值：7 id：[4]

部分值：7，下一个数字：8，临时值：56 id：[4]

部分值：9，下一个数字：10，临时值：90 id：[5]

部分值：1，下一个数字：2，临时值：2 id：[2]

部分值：2，下一个数字：3，临时值：6 id：[2]

部分值：4，下一个数字：5，临时值：20 id：[3]

部分值：20，下一个数字：6，临时值：120 id：[3]

最终结果：6，单个结果：120，temp2：720

最终结果：720，单个结果：56，temp2：40320

最终结果：40320，单个结果：90，temp2：3628800

10 的阶乘是 3628800

```

### Async 限制

在使用 `async` 方法时，你需要记住以下几个限制：

*   `async` 方法不能声明 `in`、`ref` 或 `out` 参数。但是，该方法可以调用具有此类参数的方法。
*   尽管 `async` 方法可以调用具有 `ref` 返回值的方法，但它不能通过引用返回值。

### 问答环节

**Q6.1 为什么 async 方法只支持有限的类型？**

通常，你使用 `async` 方法来等待一个长时间运行的操作。它允许调用者调用该方法并快速取回控制权。然而，通常情况下，当控制权返回时，`async` 方法尚未完成，并且你不知道最终结果。你明白，在这种情况下，未完成的方法需要恢复执行以产生最终值。因此，`async` 方法将 `Task` 或 `Task<TResult>` 视为返回类型是有道理的。此外，如果你不关心返回值，那么使用 `void` 返回类型也是有道理的。

## 理解 await

现在我们来讨论 `await` 关键字。使用它，你可以以非阻塞方式启动一个任务，**然后在该任务完成时继续执行**。微软对此有如下说明（参见 [`https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/await`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/await)）：

> *await 运算符会暂停其所在异步方法的求值，直到其操作数表示的异步操作完成。当异步操作完成时，await 运算符会返回该操作的结果（如果有的话）。*

之前，你看到了一个名为 `GetHundredAsync` 的异步方法。现在的问题是，你该如何使用这个方法？答案如下：`int result = await GetHundredAsync();`。

请注意，`GetHundredAsync` 方法返回的是 `Task<int>`，但 `result` 却是 `int` 类型。编译器是如何允许这种操作的？`await` 关键字通过将 `Task<int>` 解包为 `int` 实现了这个魔法。

下一个问题是，如果 `GetHundredAsync` 是一个耗时的方法，你如何编写更好的代码？请看下面的示例，它来自即将进行的演示：

```
Task getValue = GetHundredAsync();

WriteLine("主线程继续执行。");

// 消费返回值，该值为 int 类型

int result = await getValue;

WriteLine($"被调用的任务返回：{result}");
```

现在让我们来理解一下执行流程。首先，调用线程调用了 `GetHundredAsync`。因此，控制权转移到该方法并开始执行。进入该方法后，当它看到 `await Task.Delay(1500);` 这一行时，所在的 `async` 方法（即 `GetHundredAsync`）被挂起（当延迟结束后，控制权在此处恢复）。与此同时，控制权返回到调用线程。因此，调用线程变得空闲。

结果，调用线程开始再次执行，直到它需要 `GetHundredAsync` 的返回值。这就是为什么它现在可以处理 `WriteLine("主线程继续执行。");` 这一行。

接下来，调用线程看到下面这一行：

```
int result = await getValue;
```

由于这一行包含 `await` 运算符，这次调用线程需要等待 `getValue` 任务完成。一旦任务完成，调用线程就可以恢复执行。这意味着你不需要显式调用任务的 `Start` 方法（是的，它仍然是“热”的！）。

**记住要点**

如果你将一个方法标记为 `async`，你就可以应用 `await` 关键字。然后编译器会为你完成所有繁重的工作，确保该方法被拆分成更小的片段。换句话说，`await` 关键字帮助你标记方法中的一个点，在该点方法可以被挂起或拆分。

### 演示 1

是时候通过一个演示来交叉验证我们的理解了。以下是完整的程序：

```
using static System.Console;

WriteLine("主线程开始。");

Task getValue = GetHundredAsync();

WriteLine("主线程继续执行。");

// 消费返回值，该值为 int 类型

int result = await getValue;

WriteLine($"被调用的任务返回：{result}");

WriteLine("主线程结束。");

// 异步版本

static async Task GetHundredAsync()

{

WriteLine("方法正在准备数字。");

await Task.Delay(1500);

WriteLine("方法恢复执行。");

return 100;

}
```

### 输出

以下是示例输出：

```
主线程开始。

方法正在准备数字。

主线程继续执行。

方法恢复执行。

被调用的任务返回：100

主线程结束。
```

### 分析

让我提醒你，在异步编程的情况下，我们不希望调用线程被阻塞。如果调用线程没有被阻塞，被调用的方法（由调用线程调用）如何继续执行？你明白我们需要另一个线程来让被调用的方法继续执行。

为了探究这一点，让我们在这个程序中设置一些断点并进行分析。首先，在调试时，通过选择 **调试** 菜单，选择 **窗口**，然后选择 **线程** 来启动线程窗口，如图 6-1 所示。

![](img/617342_1_En_6_Fig1_HTML.jpg)

控制台调试下拉菜单的截图。从窗口下拉列表中选择了线程选项。其他菜单选项包括测试、分析、工具、扩展、窗口和帮助，右侧有一个搜索栏。

图 6-1

调试时启动线程窗口

请注意，当控制权（即指令指针）命中 `WriteLine($"被调用的任务返回：{result}");` 这一行时，下面的快照显示主线程和工作线程都在运行（见图 6-2）。

![](img/617342_1_En_6_Fig2_HTML.jpg)

代码编辑器截图，下方是线程窗口。指令指针位于代码编辑器中的 `WriteLine($"被调用的任务返回：{result}");` 这一行。线程表列出了 ID、托管 ID、类别、名称和位置，显示 ID 为 5580 和 2 个工作线程。

图 6-2

主线程与工作线程一起运行

图 6-2 显示，在程序执行期间，多个线程开始运行。

### 问答环节

**问 6.2 你所说的“热”任务是什么意思？**

如果你不需要在 `Task` 对象上调用 `Start` 方法，那么该任务就是*热*的。从技术上讲，这些任务已被启动，其任务状态是除 `TaskStatus.Created` 之外的枚举值。因此，它们是活动任务。

当你使用公共的 `Task` 构造函数创建 `Task` 实例时，这些是冷任务，因为它们仅在你对这些实例调用 `Start` 方法时才会被调度。

**问 6.3 我看到前面的程序中涉及了多个线程。这是否意味着异步编程本质上就是多线程？**

是的。

**问 6.4 什么时候应该优先使用** **void** **返回类型而不是** **Task** **返回类型（反之亦然）？**

请注意，返回的任务代表正在进行的工作。一个任务封装了关于进程状态所需的信息。了解最终结果通常很有用，因为任何进程都可能引发异常。为了说明这一点，请考虑以下程序：

```
using static System.Console;

WriteLine("主线程开始执行。");

Task getTask = SomeTaskAsync();

WriteLine("主线程恢复执行。");

await getTask;

static async Task SomeTaskAsync()

{

WriteLine("SomeTaskAsync 被调用。");

await Task.Delay(1000);

WriteLine("SomeTaskAsync 现在已完成。");

// 下面的 return 语句是可选的

// return;

}
```

以下是该程序的一些示例输出：

```
主线程开始执行。

SomeTaskAsync 被调用。

主线程恢复执行。

SomeTaskAsync 现在已完成。
```

你可以看到，程序让你知道被调用的任务（`SomeTaskAsync`）何时完成。这是因为你等待了返回的任务（参见 `await getTask;` 这一行）以了解最终结果。

**注意**
你可以下载 `Discussing_AsyncReturnTypes` 项目来练习这个程序。

然而，如果你选择 `void` 返回类型（而不是 `Task`），调用方可能无法知道被调用任务的最终结果。因此，当你不在乎结果，或者对了解方法是否成功执行不感兴趣时，`void` 返回类型很有用。这就是它很少被使用的原因。不过，`void` 返回类型对于可用作“发后不理”操作的事件处理程序很有用，例如启动一个 `async` 程序。

**要点提示**
Stephen Cleary 的博客是学习的好资源（参见 [`https://blog.stephencleary.com/2013/01/async-oop-0-introduction.html`](https://blog.stephencleary.com/2013/01/async-oop-0-introduction.html)）。虽然是很久以前写的，但我仍然相信阅读这些材料能对你大有帮助。你可能会注意到，他喜欢明智地使用“发后不理”这个术语。在回答 Stack Overflow 上的一个问题时（参见 [`https://stackoverflow.com/questions/17659603/async-void-asp-net-and-count-of-outstanding-operations/17660475#17660475`](https://stackoverflow.com/questions/17659603/async-void-asp-net-and-count-of-outstanding-operations/17660475#17660475)），他说道：“我个人从未对 `async void` 方法使用过这个短语。首先，错误处理语义绝对不符合‘发后不理’这个短语；我半开玩笑地将 `async void` 方法称为‘发了就崩’。一个真正的 `async` ‘发后不理’方法应该是一个 `async Task` 方法，你忽略返回的 `Task` 而不是等待它。”

### Await 限制

在代码中使用 `await` 关键字时，你需要记住以下限制：

**限制 1：在方法、Lambda 表达式或匿名方法中，你不能在没有 `async` 的情况下使用 `await`。** 例如，如果你编写如下代码：

```csharp
class Sample
{
    public void SomeMethod()
    {
        // 一些代码（如果有）
        await Task.Delay(1000); // 错误 CS4033
        // 其他代码（如果有）
    }
}
```

你会看到以下错误：

```
错误 CS4033：'await' 运算符只能在异步方法中使用。请考虑使用 'async' 修饰符标记此方法，并将其返回类型更改为 'Task'。
```

**限制 2：你不能在不安全的上下文中使用 `await`。** 例如，如果你编写如下代码：

```csharp
unsafe
{
    // 一些代码（如果有）
    await Task.Delay(1000); // 错误 CS4004
    // 一些代码
    // Task.Delay(1000); // 正确
}
```

你会看到以下错误：

```
错误 CS4004：无法在不安全的上下文中使用 await
```

**限制 3：你不能在 `lock` 内部使用 `await`。** 例如，如果你编写如下代码：

```csharp
class Foo
{
    private readonly object _padLock = new();

    public async void SomeMethod()
    {
        lock (_padLock)
        {
            // 执行同步操作（如果有）
            // 现在尝试执行异步操作
            await Task.Delay(1000); // 错误 CS1996
        }
    }
}
```

你会看到以下错误：

```
错误 CS1996：无法在 lock 语句体中使用 await
```

**最后，我希望你注意以下代码块：**

```csharp
try
{
    // 执行某些操作
    throw new Exception("强制异常。");
}
catch (Exception e)
{
    await Task.Delay(1000);
    // 执行其他操作
}
finally
{
    await Task.Delay(1000);
    // 执行其他操作
}
```

从 C# 6.0 开始，这段代码可以编译。然而，C# 5.0 会报错。

**注意**
你可以下载 `Await_Restrictions` 项目来练习这些代码片段。

### 问答环节

**问 6.5 我理解不能在 `lock` 内部使用 `await` 运算符。但是，我想知道是否有任何变通方法。**

你首先应该理解异步编程模型如何与 `async` 和 `await` 关键字协同工作。你可以尝试设计你的应用程序，以避免这种需求。否则，你可以尝试以下冗长的代码，其中我多次使用了 `lock` 语句并单独处理了异步代码（我保留了注释供你参考）：

```csharp
public async void SomeMethod()
{
    lock (_padLock)
    {
        // 执行同步操作
        // 并为异步操作做准备
    }
    // 现在执行异步操作
    await Task.Delay(1000);
    // 如果需要，再次加锁
    lock (_padLock)
    {
        // 执行剩余的同步操作
    }
}
```

### 状态机在幕后运作

考虑以下程序，其中使用了三个 `await` 关键字。其中一个位于文件开头，另外两个位于 `ExecuteLongTaskAsync()` 方法内部。

```csharp
using System;
using System.Threading.Tasks;
using static System.Console;

WriteLine("主线程启动。");
var getValue = ExecuteLongTaskAsync();
WriteLine("主线程继续执行。");
int result = await getValue;
WriteLine($"长时间运行的任务返回：{result}");
WriteLine("主线程结束。");

static async Task ExecuteLongTaskAsync()
{
    WriteLine("长时间运行的方法启动。");
    Random random = new();
    await Task.Delay(500);
    WriteLine("长时间运行的方法恢复执行。");
    await Task.Delay(700);
    WriteLine("长时间运行的方法再次恢复执行。");
    return random.Next(1, 100);
}
```

让我们研究一下 IL 代码。为了向你展示 IL 代码，我在这里使用了 **SharpLab** ([`https://sharplab.io/`](https://sharplab.io/))。首先，我希望你注意以下片段中的粗体部分（别担心，我稍后会向你展示更易读的代码）：

```il
// 前面的行未显示
.class nested private auto ansi sealed beforefieldinit '$>d__0'
    extends [System.Runtime]System.Object
    implements [System.Runtime]System.Runtime.CompilerServices.IAsyncStateMachine
{
    .custom instance void [System.Runtime]System.Runtime.CompilerServices.CompilerGeneratedAttribute::.ctor() = (
        01 00 00 00
    )
    // 字段
    .field public int32 '1__state'
    .field public valuetype [System.Runtime]System.Runtime.CompilerServices.AsyncTaskMethodBuilder 't__builder'
    .field public string[] args
    .field private class [System.Runtime]System.Threading.Tasks.Task`1 '5__1'
    .field private int32 '5__2'
    .field private int32 's__3'
    .field private valuetype [System.Runtime]System.Runtime.CompilerServices.TaskAwaiter`1 'u__1'

    // 方法
```

.method public hidebysig specialname rtspecialname

instance void .ctor () cil managed

{
    // 方法开始于 RVA 0x20e9
    // 代码大小 8 (0x8)
    .maxstack 8
    IL_0000: ldarg.0
    IL_0001: call instance void [System.Runtime]System.Object::.ctor()
    IL_0006: nop
    IL_0007: ret
} // 方法 '$>d__0'::.ctor 结束

// 剩余代码已跳过

在这段代码中，你注意到一个名为 `<<Main>$>d__0` 的密封类（但不是 `Main` 方法）。你还可以看到这个类继承自 `Object` 并实现了 `IAsyncStateMachine`。这意味着什么？这表明在幕后存在一个状态机。所以，首先要理解的是，编译器为你生成了一个临时对象。进一步研究后，你将理解以下几点：

*   这些字段对应于函数内部的变量。
*   这些状态将被保存在状态机上。

让我们了解一下 `IAsyncStateMachine` 接口。Visual Studio 显示以下详细信息：

```csharp
namespace System.Runtime.CompilerServices
{
    //
    // 摘要:
    //     表示为异步方法生成的状态机。
    //     此类型仅供编译器使用。
    public interface IAsyncStateMachine
    {
        //
        // 摘要:
        //     将状态机移动到其下一个状态。
        void MoveNext();
        //
        // 摘要:
        //     使用堆分配的副本配置状态机。
        //
        // 参数:
        //   stateMachine:
        //     堆分配的副本。
        void SetStateMachine(IAsyncStateMachine stateMachine);
    }
}
```

相关的注释不言自明。目前，我们的重点将放在反编译代码中的 `MoveNext` 方法上。

现在让我们研究其他细节。由于 IL 代码可读性不够，为了进一步研究，让我们在 SharpLab 的“反编译”选项下选择 C#（而不是 IL），如图 6-3 所示。

![](img/617342_1_En_6_Fig3_HTML.jpg)

Sharp Lab 中结果窗口的截图。下拉菜单在“反编译”下选择了 C Sharp，下方有“其他”和“实验性”选项。“反编译”也有 I L 和 J I T A s m 选项。

图 6-3

在 SharpLab 的“反编译”选项卡下选择 C# 选项而非 IL

这次你可以看到更易读的代码。让我们首先研究代码的入口点，你在这里看到了一个 `await` 表达式。图 6-4 显示了部分快照。你可以看到，在 `MoveNext` 方法中包含一个名为 `awaiter` 的 `TaskAwaiter<int>` 实例，如图 6-4 所示。

![](img/617342_1_En_6_Fig4_HTML.jpg)

私有结构体 main d o colon I A sync State machine 的代码片段，包含 public int 1 state、public A sync task Method Builder t builder、private task Awaiter int u 1 和 private void Move Next。Move Next 方法有一个 try 块，其中包含 Task Awaiter int awaiter。

图 6-4

`MoveNext` 方法内部存在一个 `TaskAwaiter<int>` 实例

现在关注 `ExecuteLongTaskAsync()` 方法，并注意图 6-5 中显示的箭头提示。

![](img/617342_1_En_6_Fig5_HTML.jpg)

Sharp Lab 中结果窗口的截图。私有密封类 main g Execute Long task A sync d colon I A A sync State Machine 包含 private void Move Next，其中在 try 块内包含 Task Awaiter awaiter 和 Task Awaiter awaiter 2。

图 6-5

`MoveNext` 方法内部存在两个 `TaskAwaiter<int>` 实例

你可以看到，这次在 `MoveNext()` 方法内部有两个 `TaskAwaiter` 实例（`awaiter` 和 `awaiter2`）。这两个实例反映了 `ExecuteLongTaskAsync` 方法内部有两个 `await` 关键字。

注意要点

现在你明白了，如果一个方法包含一个 `await` 关键字，该方法会被分成两部分。如果方法内部有多个 `await` 关键字，该方法会被相应地分成多个部分。

接下来，请参考图 6-6 中的箭头。

![](img/617342_1_En_6_Fig6_HTML.jpg)

代码片段。两行代码：Console dot Write Line double quotes Long running method resumes 和 Console dot Write Line double quotes Long running method resumes again，分别位于 awaiter 2 dot get result 和 awaiter dot get result 下方。

图 6-6

`ExecuteLongTaskAsync()` 方法通过 `awaiter2` 和 `awaiter` 被分割

图 6-6 揭示了以下观察结果：

*   注意你看到 `if` 块的代码段：`if (!awaiter2.IsCompleted){..}`。这表明如果 `awaiter2` 未完成，会有特定的逻辑确保一旦线程返回，它可以从预期的位置恢复执行。如果你向下滚动，你还会注意到 `awaiter` 也实现了类似的逻辑。无论如何，你明白这些是保存状态的方式，它们帮助线程从预期的位置恢复执行。

*   你可以看到 `Long running method resumes.` 这一行出现在 `awaiter2.GetResult()` 之后。你还可以看到 `Long running method resumes again.` 这一行出现在 `awaiter.GetResult()` 之后。这种代码格式表明，一旦特定的 `awaiter` 完成，你就可以获取结果并处理下一部分。

注意要点

前一个要点表明 `await` 关键字将方法分割成多个部分。

## 问答环节

### 问 6.6 如何区分异步编程和并行编程？

我们先来看一些现实世界的例子。假设你设立了一个办公室，负责向客户配送不同的产品。办公室里有一位客服专员。当客户拨打客服电话时，这位专员接起电话，听取问题，并尝试解决。现在设想一下，当多个客户几乎同时寻求帮助时会发生什么。显然，其中一位客户能接通专员，但其他人需要等待。你如何理解这种情况？毫无疑问，这对客户来说体验不佳。于是，你决定再雇佣一位客服专员来加快服务速度。例如，如果有两位专员，他们可以同时服务两位客户，也就是并行处理。这相当于在双核机器上进行并行编程。

现在想象一个略有不同的场景：客服专员听取问题，记下笔记，并向客户提供一个工单号。他还向客户保证，问题会尽快解决（或工单会得到处理），公司会通过电子邮件或电话通知客户处理结果。你可以看到，在这种情况下，虽然问题没有立即解决，但客服专员可以在特定时间内服务更多客户。这相当于异步编程。其好处显而易见：客户无需一直保持通话等待问题解决。因此，客户可以在公司专员尝试寻找解决方案的同时，处理其他工作。

这类场景中的另一个现实例子是，当你从杂货店订购商品后，开始查看电子邮件。你知道配送员会准时送达订单，无需在等待时停止工作。

因此，如果将这两种模式结合起来，响应时间可以非常快。例如，如果多位客服专员同时听取多位客户的问题，提供一些工单，并向他们保证会解决，客户的体验会更好。我们在编程中尝试实现这一点。事实上，异步编程和并行编程这两个术语是相互关联的。《Visual Studio Magazine》对此总结如下（参见 [`https://visualstudiomagazine.com/articles/2011/03/24/wccsp_asynchronous-programming.aspx`](https://visualstudiomagazine.com/articles/2011/03/24/wccsp_asynchronous-programming.aspx)）：

> 异步编程是一种并行编程方式，其中工作单元与主应用程序线程分开运行，并在完成、失败或进度更新时通知调用线程。

### 问 6.7 根据你的解释，我感觉在前面的章节中我们也实践了异步编程。是这样吗？

没错。事实上，当你从调用线程创建一个新线程并同时运行这两个线程时，你确实是在进行异步操作。但本章的重点是 `async` 和 `await` 关键字，特别是如何使用这些关键字简化异步编程。

**作者注：** C# 中的这种 `async-await` 编程模型在其他编程语言中可能有不同的叫法。例如，C++ 开发人员经常在类似语境中使用术语*协程*。维基百科页面 [`https://en.wikipedia.org/wiki/Coroutine`](https://en.wikipedia.org/wiki/Coroutine) 指出：

> C# 2.0 通过迭代器模式和 yield 关键字增加了半协程（生成器）功能。C# 5.0 包含了 await 语法支持。

## Task.Run 与 Task.Factory.StartNew

本节通过一些简短有效的代码片段来比较 `Task.Run` 和 `Task.Factory.StartNew` 方法。在这些代码片段中，我将重点关注返回类型。为了加快速度，我不使用 `var` 类型再通过 `GetType` 方法确定类型，而是直接在代码片段中显式展示类型。让我们开始吧。

### Task.Factory.StartNew 对普通 Lambda 和异步 Lambda 的处理不同

请注意，在代码片段 1 中，`task1` 的类型是 `Task<int>`。你可以看到返回类型 `int` 被额外包裹了一层。

**代码片段 1：**

```csharp
// 注意 task1 是一个 Task
Task task1 = Task.Factory.StartNew(
    () =>
    {
        return 100;
    }
);
```

**代码片段 2：**

现在我将 lambda 设为 `async`。结果，返回类型变成了 `Task<Task<int>>`。你可以看到返回类型 `int` 现在又多了一层包裹。

```csharp
// 注意 task2 是一个 Task> [ 因为应用了 async]
Task> task2 = Task.Factory.StartNew(
    async() =>
    {
        return 100;
    }
);
```

这些代码片段表明，`Task.Factory.StartNew` 对普通 lambda 和异步 lambda 的处理方式不同。

## Task.Run 对普通 Lambda 和异步 Lambda 的处理一致

现在开始用 `Task.Run` 方法分析类似的代码。例如，查看以下带有注释的代码片段（代码片段 3 和 4）。在这两种情况下，你都会看到返回类型是 `Task<int>`。

**代码片段 3：**

```csharp
// 注意 task3 是一个 Task。
Task task3 = Task.Run(
    () =>
    {
        return 100;
    }
);
```

**代码片段 4：**

```csharp
// 注意 task4 也是一个 Task。
Task task4 = Task.Run(
    async () =>
    {
        return 100;
    }
);
```

你可以看到，当你在 `Run` 方法中传入一个 `async` lambda 时，返回类型没有变化。

**要点说明**

代码片段 3 和 4 表明，`Task.Run` 对普通 lambda 和异步 lambda 的处理是一致的。

### 使用 Unwrap 方法解包

在使用 `StartNew` 方法时，你可以像下面这样应用 `Unwrap` 方法：

**代码片段 5：**

```csharp
Task task5 = Task.Factory.StartNew(
    async () =>
    {
        return 100;
    }
).Unwrap();
```

可以看到，你已经从 `Task<Task<int>>` 解包为 `Task<int>`。

### 使用 await 解包

你可以使用 `await` 作为解包器。例如，查看以下代码：

**代码片段 6：**

```csharp
// await 正在解包这一层
int task6 = await Task.Run(
    () =>
    {
        return 100;
    }
);
```

你可以看到，`task6` 现在是一个 `int`，而不是 `Task<int>`。

**代码片段 7：**

正如你已经看到的，`Run` 方法对普通 lambda 和异步 lambda 的处理是一致的。在以下代码中应用 `await` 可以帮助你再次获得返回类型 `int`。

```csharp
// await 正在解包这一层
int task7 = await Task.Run(
    async() =>
    {
        await Task.Delay(100);
        return 100;
    }
);
```

**注意**

你可以从 Apress 网站下载项目 `UnderstandingTaskDotRun` 来测试这些代码片段。

## 异步构造

在使用 `async` 和 `await` 关键字时，需要遵循某些限制。了解这些限制将帮助你轻松理解本节内容。让我们开始吧。

在接下来的讨论中，我将使用一个名为 `Repository` 的类，其定义如下：

```csharp
class Repository
{
    public static async Task GetDataAsync()
    {
        await Task.Delay(1000);
        return new Random().Next(1, 10);
    }
}
```

给定这段代码，**如果你在构造函数内部调用一个任务，C# 编译器不会报错，如下所示：**

```csharp
class Sample
{
    private int _flag;

    public Sample()
    {
        Task.Run(
            async () =>
            {
                _flag = await Repository.GetDataAsync();
                WriteLine($"The flag is set to {_flag} now");
            }
        );
    }
}
```

**有趣的是，C# 编译器也允许你从构造函数中调用异步方法**。这就是为什么以下代码也能编译通过（稍后你会看到，这并不推荐）：

```csharp
class Sample
{
    public int Flag { get; set; }

    private async void InitializeAsync()
    {
        Flag = await Repository.GetDataAsync();
        WriteLine($"The flag is set to {Flag} now");
    }

    public Sample()
    {
        InitializeAsync();
    }
}
```

**然而，C# 不允许你用 `async` 关键字标记构造函数。这意味着你也不能在构造函数中使用 `await` 关键字**。作为参考，请考虑以下无法编译的代码（你会看到这段代码有多个编译时错误）：

```csharp
class Sample
{
    public int Flag { get; set; }

    // 错误
    public async Sample()
    {
        Flag = await Repository.GetDataAsync();
        WriteLine($"The flag is set to {Flag} now");
    }
}
```

那么，如何执行异步初始化呢？让我们探讨一些可能的方法及其优缺点。

**要点提醒**

使用 `await` 运算符，你可以等待 `async` 操作完成。当 `async` 方法返回 `Task` 或 `Task<T>` 时，你可以轻松处理异常。由于不能在构造函数内部使用 `async` 和 `await` 运算符，异步初始化是一项具有挑战性的工作。本节将讨论几种可能处理这种情况的方法。

### 方法一

既然无法完全异步地构造对象，你可以尝试将异步初始化部分与同步部分分离。例如，调用构造函数执行常规初始化（针对同步部分），然后调用一个可以执行异步初始化的方法（针对异步部分）。

#### 演示 2

以下是一个示例演示：

**注意点**

我将 `InitializeAsync` 方法的返回类型设为 `Task<Sample>`。这是因为如果其返回类型是 `void`，你将无法对该方法使用 `await`。

```csharp
using static System.Console;

WriteLine("Examining an async initialization.");
Sample sample = new();

// 执行异步初始化并解包 Task 以获取 Sample 实例
sample = await sample.InitializeAsync();
sample.GetFlagValue();

class Sample
{
    private int _flag;

    public Sample()
    {
        // 在此处执行顺序构造
    }

    public async Task<Sample> InitializeAsync()
    {
        _flag = await Repository.GetDataAsync();
        WriteLine($"The flag is set to {_flag} now.");
        // 其他代码（如果有）
        return this;
    }

    public void GetFlagValue()
    {
        WriteLine($"The current flag value is {_flag}.");
    }
}

// 为避免重复，不再展示 Repository 类
```

#### 输出

以下是我电脑上的示例输出：

```
Examining an async initialization.
The flag is set to 1 now.
The current flag value is 1.
```

#### 分析

你可以看到，`Sample` 类的使用方式很麻烦。这是因为你需要同时使用传统构造函数和预期的方法来完成类的完整初始化。如果你忘记调用其中任何一个，就会看到非预期的结果。从某种意义上说，构造函数没有完成完整的初始化，这具有误导性。此外，在获得执行顺序初始化的 `Sample` 实例之前，你无法调用 `async` 初始化部分。因此，**这不是一种推荐的方法。**

### 方法二

你已经了解到，C# 编译器允许你从构造函数中调用异步方法。让我们在以下程序中使用这个概念并进行分析。

#### 演示 3

以下是一个示例程序：

```csharp
using static System.Console;

WriteLine("Examining an async initialization.");
Sample sample = new();
sample.GetFlagValue();
ReadKey();

class Sample
{
    private int _flag;

    public Sample()
    {
        InitializeAsync();
    }

    private async void InitializeAsync()
    {
        _flag = await Repository.GetDataAsync();
        WriteLine($"The flag is set to {_flag} now.");
    }

    public void GetFlagValue()
    {
        WriteLine($"The current flag value is {_flag}.");
    }
}
```

## 方法二（使用异步构造函数）

```csharp
WriteLine($"The flag is set to {_flag} now.");

}

public void GetFlagValue()

{

WriteLine($"The current flag value is {_flag}.");

}

}

// 为避免重复，不再展示 Repository 类
```

### 输出

以下是我电脑上的示例输出（在看到最后一行输出之前，我没有按任何键）：

```
Examining an async initialization.

The current flag value is 0.

The flag is set to 8 now.
```

### 分析

你可以看到，当调用 `GetFlagValue` 方法时，更新后的标志值（`_flag`）并未设置。这是因为当构造函数完成时，实例仍在进行异步初始化，而你并不知道异步初始化何时完成。

通过在调用 `GetFlagValue` 方法之前引入延迟，可以增加获得预期输出的可能性。为了说明这一点，当我在调用 `GetFlagValue` 方法之前引入两秒延迟，如下所示：

```csharp
using static System.Console;

WriteLine("Examining async initialization");

Sample sample = new();

Thread.Sleep(2000);

sample.GetFlagValue();

// 其余代码没有其他更改
```

我在电脑上看到了预期的输出。以下是一个供你参考的示例：

```
Examining an async initialization.

The flag is set to 7 now.

The current flag value is 7.
```

然而，你了解构造函数的目的。当构造函数调用返回时，你期望看到一个完全初始化的对象。而不应该是在未来的某个不确定时间点才获得完全初始化的对象。同时，你也期望初始化过程不会遇到异常。否则，你必须妥善处理它。

为了说明这一点，假设你将对象构造代码包裹在 `try-catch` 块中并执行代码，如下所示：

```csharp
WriteLine("Examining async initialization");

try

{

Sample sample = new();

Thread.Sleep(2000);

sample.GetFlagValue();

}

catch (Exception e)

{

WriteLine(e.Message);

}

ReadKey();

class Sample

{

private int _flag;

public Sample()

{

InitializeAsync();

}

private async void InitializeAsync()

{

_flag = await Repository.GetDataAsync();

WriteLine($"The flag is set to {_flag} now.");

// 调用线程无法捕获以下可能因某些逻辑而引发的异常

// throw new InvalidOperationException("Invalid ops!");

}

// 其余代码没有更改
```

这个 `try-catch` 块不足以处理 `InitializeAsync` 方法可能引发的异常（注意该异步方法的返回类型是 `void`）。你可以看到，在 `InitializeAsync` 方法内部处理异常是另一个问题。因此，**这也不是一种推荐的方法。**

现在让我们看看另一种方法。

### 方法三（使用静态方法，即工厂方法）

为了解决前两种方法的局限性，你可以采用工厂模式。让我们进一步分析它。

### 演示 4

该程序使用静态方法执行完整的初始化。以下是示例程序：

```csharp
using static System.Console;

WriteLine("检查异步初始化。");

// Sample sample = new(); // 现在会报错

// 执行异步初始化并将 Task 解包为 Sample

Sample sample = await Sample.InitializeAsync();

sample.GetFlagValue();

class Sample

{

private int _flag;

private Sample()

{

// 如有需要，在此处执行操作

}

// 在此处执行初始化工作

public static async Task InitializeAsync()

{

Sample sample = new()

{

_flag = await Repository.GetDataAsync()

};

WriteLine($"标志位现在设置为 {sample._flag}。");

return sample;

}

public void GetFlagValue()

{

WriteLine($"当前标志位值为 {_flag}。");

}

}

// 为避免重复，此处不再展示 Repository 类
```

### 输出

以下是示例输出：

```
检查异步初始化。

标志位现在设置为 2。

当前标志位值为 2。
```

### 分析

可以看到，这解决了之前方法存在的问题。请注意，在该程序中，`GetFlagValue` 方法始终显示 `flag` 变量（`_flag`）的更新值。此外，如果在主线程中使用 `try-catch` 块包裹以下代码：

```csharp
try

{

// 执行异步初始化并将 Task 解包为 Sample

Sample sample = await Sample.InitializeAsync();

sample.GetFlagValue();

}

catch (Exception e)

{

WriteLine(e.Message);

}
```

那么你可以捕获 `InitializeAsync` 方法可能引发的任何异常。这是异步构造的常见方法。

### 问答环节

**问 6.8 我发现你将构造函数设为私有。这是有意为之吗？**

是的。在这种情况下，我还想禁止直接使用构造函数，以便读者知道只有一种初始化方式。有趣的是，如果你熟悉单例设计模式，那么你已经熟悉这种方法了。

### 方法 4（延迟初始化）

如果对象创建是一项耗时或昂贵的操作，你可以延迟实例化过程。其理念是，除非你需要该对象，否则应避免构造过程。当你处理通常较大的共享资源时，这种策略非常有用。

### 理解 `Lazy<T>`

当然，你可以使用自定义逻辑来实现这一概念。不过，好消息是 `Lazy<T>` 类在此场景下能提供帮助。让我们快速了解一下它。

这次 `Sample` 类的结构如下：

```csharp
class Sample

{

public int Flag { get; init; }

public Sample(int  flag)

{

Flag = flag;

}

// 它还可以包含一些大数据，例如：

// public int[] Data = new int[5000];

}
```

你可以始终使用以下方法创建 `Foo` 对象：`var sample2 = new Foo(10);`。

当你希望延迟构造 `Foo` 对象时，你会看到多个构造函数。在撰写本文时，我可以看到如图 6-7 所示的内容。

![](img/617342_1_En_6_Fig7_HTML.jpg)

包含 `public Lazy`、`public Lazy bool is Thread Safe`、`public Lazy Func T value factory`、`public Lazy Lazy Thread Safety Mode mode`、`public Lazy T value`、`public Lazy Func T value Factory bool is Thread Safe` 和 `public Lazy Func T value Factory Lazy Thread Safety Mode mode` 的代码片段。

图 6-7

用于延迟初始化的可用构造函数

为了延迟实例化 `Sample` 对象，我们使用第三个构造函数，如下所示：

```csharp
var sample1 = new Lazy(

() => { return new Sample(5); }

);
```

**在这种情况下，大型对象（即 `sample1`）直到你访问 `Flag` 属性时才会被构造。通过在延迟初始化对象内部使用 `Value`（获取当前 `Lazy<T>` 实例的延迟初始化值），你可以访问类的属性（在此示例中为 `Flag`）。**

### 演示 5

让我们调试以下程序来验证这一点：

```csharp
using static System.Console;

var sample1 = new Lazy(

() => { return new Sample(5); }

);
```

var sample2 = new Sample(10);

ReadKey();

WriteLine(sample1.Value.Flag);

ReadKey();

class Sample
{
    public int Flag { get; init; }

    public Sample(int flag)
    {
        Flag = flag;
    }

    // 它还可以包含一些大数据，例如：
    // public int[] Data = new int[5000];
}

## 分析

图 6-8 显示了控制权在第 8 行命中断点时的状态。

![img/617342_1_En_6_Fig8_HTML.jpg](img/617342_1_En_6_Fig8_HTML.jpg)

代码编辑器截图，下方是监视窗口。代码编辑器中指示并高亮显示了第 8 行的 `ReadKey` 语句。监视 1 窗口列出了名称和值，其中 `sample1` 下的 `value` 参数为空，`sample2` 位于其下方。

图 6-8

`sample2` 实例已就绪，但 `sample1` 实例尚未就绪

可以看到，`sample2` 实例已创建，但 `sample1` 实例尚未就绪。此外，请注意此时 `sample1` 实例的 `Value` 属性为 `null`。

让我们继续执行。（由于我使用了 `ReadKey` 暂停执行，你需要按 F5 和任意键继续。）现在控制权在第 10 行命中断点。这次请注意如图 6-9 所示的监视窗口。

![img/617342_1_En_6_Fig9_HTML.jpg](img/617342_1_En_6_Fig9_HTML.jpg)

代码编辑器截图，下方是监视窗口。代码编辑器中指示并高亮显示了第 10 行的 `ReadKey` 语句。监视 1 窗口列出了名称和值，其中 `sample1` 下的 `value` 参数中 `flag` 为 5，`sample2` 位于其下方，`flag` 为 10。

图 6-9

`sample1` 实例的构造过程现已完成

可以看到，一旦你访问 `Value` 属性，`sample1` 实例就会被构造。这就是 `sample1` 实例的 `Value` 属性不再为 `null` 的原因。

### 使用 `Lazy<Task<T>>` 进行异步构造

你在之前的演示中看到了 `Lazy<Sample>`。但请注意，`Lazy<T>` 不支持异步初始化。当初始化涉及长时间运行的任务或 I/O 操作时，这会导致明显的问题。例如，从远程服务器下载大文件时，阻塞主线程肯定会造成糟糕的用户体验。

**为什么 `Lazy<T>` 不支持异步初始化？** 在 [`https://devblogs.microsoft.com/pfxteam/asynclazyt/`](https://devblogs.microsoft.com/pfxteam/asynclazyt/) 上，微软合作伙伴软件工程师 Stephen Toub 回答了这个问题：

> *`Lazy<T>` 的全部意义在于缓存一个值并同步多个试图获取该缓存值的线程，而我们在 .NET Framework 中有另一种类型专注于表示异步操作并使其结果在未来可用：`Task<T>`。与其将异步语义构建到 `Lazy<T>` 中，不如结合 `Lazy<T>` 和 `Task<T>` 的强大功能，从而获得两者的最佳效果！*

现在让我们使用 `Lazy<Task<Sample>>` 来实践异步初始化。在接下来的程序中，你将在 `Sample` 类中看到以下代码块：

```csharp
private static Lazy<Task<Sample>> InitializeAsync =
    new(
        async () =>
        {
            int data = await Repository.GetDataAsync();
            return new Sample(data);
        }
    );
```

**注意要点**

请注意，我返回了一个包装为 `Task<Sample>` 的 `Sample` 对象。为什么？这是因为存在一个 `async` lambda 表达式，它会执行此包装操作，这一点你已经了解过。换句话说，如果 lambda 表达式不是 `async` 的，那么程序将意图使用 `Lazy<Sample>`，而不是 `Lazy<Task<Sample>>`。

使用此代码块很简单。你将看到以下（位于 `Sample` 类内部的）`public` 方法，可以从客户端代码调用：

```csharp
public static async void GetFlagValue()
{
    var sample = await InitializeAsync.Value;
    WriteLine($"当前标志位值为 {sample._flag}。");
}
```

### 演示 6

以下是一个示例演示：

```csharp
using static System.Console;

WriteLine("Examining async lazy Initialization");
Sample.GetFlagValue();
ReadKey();

class Sample
{
    private int _flag;

    private Sample(int flag)
    {
        _flag = flag;
    }

    private static Lazy<Task<Sample>> InitializeAsync = new(
        async () =>
        {
            int data = await Repository.GetDataAsync();
            return new Sample(data);
        }
    );

    public static async void GetFlagValue()
    {
        var sample = await InitializeAsync.Value;
        WriteLine($"The current flag value is {sample._flag}.");
    }
}

// 为避免重复，此处不再展示 Repository 类。
```

### 输出

以下是一些示例输出：

```
Examining async lazy Initialization
The current flag value is 3.
```

### 使用 Nito.AsyncEx 库

如果你阅读过 Stephen Cleary 在 [`https://blog.stephencleary.com/2013/01/async-oop-2-constructors.html`](https://blog.stephencleary.com/2013/01/async-oop-2-constructors.html) 上的博客，或 Stephen Toub 在 [`https://devblogs.microsoft.com/pfxteam/asynclazyt/`](https://devblogs.microsoft.com/pfxteam/asynclazyt/) 上的文章，你会看到 `AsyncLazy<T>` 类型，它本质上简化了代码的“外观”。通过在代码库中添加 `Nito.AsyncEx` 命名空间（我使用的是 5.1.2 版本），我可以获得这样一个类型，并编写与 `InitializeAsync` 等效的代码如下（在此示例中，我添加了 *Nito* 前缀，以便你可以轻松比较 `InitializeAsync` 和 `NitoInitializeAsync`）：

```csharp
private static AsyncLazy<Sample> NitoInitializeAsync = new(
    async () =>
    {
        int data = await Repository.GetDataAsync();
        return new Sample(data);
    }
);
```

在这种情况下，我需要按如下方式更新以下方法（旧代码以注释形式显示，供比较参考）：

```csharp
public static async void GetFlagValue()
{
    //var sample = await InitializeAsync.Value;
    var sample = await NitoInitializeAsync;
    WriteLine($"The current flag value is {sample._flag}.");
}
```

完成这些更改后，如果你运行程序，将再次看到类似的输出。

> **注意**
> 请从 Apress 网站下载 `Demo6A_LazyInitializationAsyncUsingNito` 项目，以查看完整程序。

## 介绍 ValueTasks

从本书开头你就在学习任务；它们是异步编程的基础。`Task` 和 `Task<TResult>` 类在我们进行异步编程时提供了很大帮助。从 C# 5.0 开始，我们还拥有了 `async` 和 `await` 关键字。在描述 C# 5.0 主要特性时，[`https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-version-history#c-version-40`](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-version-history%2523c-version-40) 上的文档指出：

> *……async 和 await 是此版本真正的明星。*

本章展示了这些关键字如何使异步编程变得更加容易。

一个重要的改进出现在 C# 7.0 中，我们看到了 `ValueTask` 和 `ValueTask<TResult>` 的用法。`AsTask` 方法帮助你从 `ValueTask` 对象中检索 `Task` 对象。显然，`ValueTask<Result>` 的实例也可以被等待。

`Task` 类非常灵活，提供了许多好处。因此，你可能想知道为什么我们需要 `ValueTask` 实例。

在大多数情况下，通过调用异步操作，你将等待一个结果任务。就像你为功能有限的产品支付更少的费用一样，当你不需要 `Task` 类的所有功能时，你会使用 `ValueTask`。

不要忘记 `Task` 是一个类。因此，它是在堆上分配的。如果你创建大量 `Task` 实例，就会给垃圾回收器（GC）带来额外的分配和释放压力。这肯定会影响应用程序的性能。在这种情况下，你可能会注意到 `ValueTask` 是 `struct` 类型，而不是 `class` 类型。

考虑到以上几点，你可能会尝试实现缓存机制。然而，让我告诉你，并非在所有情况下都能缓存所有内容。

> **要点说明**
> 在此背景下，我建议你阅读微软推荐的文章“理解 ValueTask 的 Why、What 和 When”，网址为 [`https://devblogs.microsoft.com/dotnet/understanding-the-whys-whats-and-whens-of-valuetask/`](https://devblogs.microsoft.com/dotnet/understanding-the-whys-whats-and-whens-of-valuetask/)，以了解更多信息。

### 使用 ValueTasks

以下是一个返回 `ValueTask<int>` 的同步方法：

```csharp
// 同步方法
ValueTask SomeMethod()
{
    // 其他代码（如果有）
    return new ValueTask(50);
}
```

你可以按如下方式使用此方法：

```csharp
var task1 = SomeMethod();
WriteLine($"Received: {task1.Result}");
```

毫无疑问，你将看到以下输出：`Received: 50`。

你可以使用 `AsTask` 将 `ValueTask<Result>` 实例转换为 `Task<Result>` 实例。例如，以下代码：

```csharp
var task2 =
    SomeMethod()
    .AsTask()
    .ContinueWith
    (
        t => WriteLine($"The latest value is: {t.Result + 10}")
    );
task2.Wait();
```

可以产生以下输出：`The latest value is: 60`。

现在让我们考虑一个异步方法。以下方法也返回一个 `ValueTask<int>`：

```csharp
// 异步方法
async ValueTask SomeMethodAsync()
{
    await Task.Delay(100);
    //return new ValueTask(100); // 现在会报错
    return 100; // 正确
}
```

你可以按如下方式使用此方法：

```csharp
int result = await SomeMethodAsync();
WriteLine($"Got: {result}");
```

这可以产生以下输出：`Got: 100`。

> **注意**
> 你可以下载 `UnderstandingValueTask` 项目来运行这些代码片段并验证输出。

#### 问答环节

**问 6.9 我是否应该用 `ValueTask` 和 `ValueTask<TResult>` 替换我的异步 API 中的 `Task` 和 `Task<TResult>` ？**

不。默认情况下，你应该始终优先使用 `Task` 或 `Task<TResult>`。除非你确实关心性能，否则仍然首选 `Task` 或 `Task<TResult>`。

另请注意，在程序中使用 `ValueTask` 或 `ValueTask<TResult>` 时存在某些限制；否则，结果将是未定义的。

**问 6.10 在我的程序中使用 `ValueTask` 或 `ValueTask<TResult>` 有哪些限制？**

根据 [`https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1?view=net-8.0`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1%253Fview%253Dnet-8.0) 上的文档，如果你执行以下任何操作，结果将是未定义的：

*   多次等待该实例
*   多次调用 `AsTask`
*   在操作尚未完成时使用 `.Result` 或 `.GetAwaiter().GetResult()`，或多次使用它们
*   使用多种这些技术来使用该实例

**问 6.11 我应该在什么时候使用 `ValueTask` 或 `ValueTask<TResult>` ？**

我建议你遵循 Stephen Toub 的建议。经过长时间的讨论，他给出了如下简短规则（参见 [`https://devblogs.microsoft.com/dotnet/understanding-the-whys-whats-and-whens-of-valuetask/`](https://devblogs.microsoft.com/dotnet/understanding-the-whys-whats-and-whens-of-valuetask/)）：

> *对于 `ValueTask` 或 `ValueTask<TResult>`，你应该直接等待它（可选地使用 `.ConfigureAwait(false)`）或直接在其上调用 `AsTask()`，然后永远不要再使用它。*

## 审查异常

在结束本章之前，我想提醒你注意 `await` 表达式的一个特殊特性。我最初创建了下面这个包含两个几乎相同方法的类来演示这一点。不过，第一个是普通方法，第二个是 `async` 方法。让我们来看看这个类：

```csharp
class InvalidClass
{
    public static string UnknownUserDenied(string user)
    {
        throw new UnauthorizedAccessException($"{user} is unauthorized");
    }

    public static async Task UnknownUserDeniedAsync(string user)
    {
        await Task.Delay(1000);
        throw new UnauthorizedAccessException($"{user} is unauthorized");
    }
}
```

现在，让我们在主线程中执行以下代码：

```csharp
using static System.Console;

WriteLine("Reviewing Exceptions.");

try
{
    var validateTask = Task.Run(() =>
        InvalidClass.UnknownUserDenied("abc"));
    WriteLine(validateTask.Result);
}
catch (Exception e)
{
```

WriteLine($"Exception type: {e.GetType()}, Message: {e.Message}");

}

```

运行此程序后，你将看到以下输出：

```
Reviewing Exceptions.

Exception type: System.AggregateException, Message: One or more errors occurred. (abc is unauthorized)
```

我猜你并不感到惊讶。你已经看到了很多关于 `AggregateException` 的讨论，并且知道如何处理它。例如，如果你将现有的 `catch` 块替换为以下代码：

```csharp
catch (AggregateException ae)

{

    foreach (Exception e in ae.InnerExceptions)

    {

        WriteLine($"Exception type: {e.GetType()}, Message: {e.Message}");

    }

}
```

你将看到具体的异常，如下所示：

```
Reviewing Exceptions.

Exception type: System.UnauthorizedAccessException, Message: abc is unauthorized
```

现在，将之前的 `try-catch` 块替换为以下代码：

```csharp
try

{

    var validateAsyncTask = await

        InvalidClass.UnknownUserDeniedAsync("abc");

}

catch (Exception e)

{

    WriteLine($"Exception type: {e.GetType()}, Message: {e.Message}");

}
```

运行此程序后，你将看到以下输出：

```
Reviewing Exceptions.

Exception type: System.UnauthorizedAccessException, Message: abc is unauthorized
```

请注意，这次你直接看到了 `UnauthorizedAccessException`。这是怎么做到的呢？让我们看看微软对此的说明。在 [`https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/`](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/) 的文档中写道：

> *当代码等待一个出错的 task 时，`AggregateException.InnerExceptions` 集合中的第一个异常会被重新抛出。*

现在你明白了，这是 `await` 关键字施展的魔法！它帮助你挑选出 `AggregateException` 内部的第一个异常。

**注意**

下载 `Demo_ReviewingExceptions` 项目，查看包含所讨论代码段的完整程序。

恭喜你！你已经完成了本书的最后一章。是时候通过尝试以下练习来检验你的理解程度了。

**作者注：** 在我完成本书的写作后，发现 Stephen Toub 和 Scott Hanselman 最近在 [`https://www.youtube.com/watch?v=R-z2Hv-7nxk`](https://www.youtube.com/watch%253Fv%253DR-z2Hv-7nxk) 讨论了一些有用的内容。这是另一个学习 `async`/`await` 的好资源。

## 练习

通过尝试以下练习来检验你的理解程度：

**注意**

你可以假设，除了默认设置外，以下所有练习的开头都已添加了语句：`using static System.Console;`。

**E6.1** 你能预测以下代码的输出吗？

```csharp
var task1 = Task.Run(

    async () =>

    {

        await Task.Delay(1000);

        return "Hello";

    });

WriteLine(task1.Result);
```

**E6.2** 如果你将上一段代码中的 `Task.Run` 替换为 `Task.Factory.StartNew`，你会看到相同的输出吗？

**E6.3** 你能预测以下代码的输出吗？

```csharp
var task3A = new ValueTask(10);

var task3B = task3A.ContinueWith(

    (t) =>

    {

        int temp = task3A.Result;

        return ++temp;

    }

);

WriteLine($"The final result is: {task3B.Result}");
```

**E6.4** 你能预测以下代码的输出吗？

```csharp
string result = await GetWeatherReportAsync();

WriteLine(result);

async ValueTask GetWeatherReportAsync()

{

    await Task.Delay(100);

    return "This is a beautiful day!";

}
```

**E6.5** 你能预测以下代码的输出吗？

```csharp
var number= await GetNumberAsync().AsTask();

WriteLine($"Got the number: {number}");

async ValueTask GetNumberAsync()

{

    await Task.Delay(100);

    return new ValueTask(50);

}
```

**E6.6** 你能编译以下代码吗？

```csharp
var task6 = Task.Run(

    async () =>

    {

        await Task.Delay(1000);

        return new ValueTask(10);

    });

WriteLine($"Task 6 returns: {task6.GetAwaiter().GetResult()}");
```

**E6.7** 你能编译以下代码吗？

```csharp
var task7 = Task.Run(

    async () =>

    {

        await Task.Delay(1000);

        return new ValueTask(20).AsTask();

    });

WriteLine($"Task 7 returns: {await task7.GetAwaiter().GetResult()}");
```

**E6.8** 你能预测以下代码的输出吗？

```csharp
var task8 =

    Task.Factory.StartNew(

        async () =>

        {

            await Task.Delay(1000);

            return Task.Run(()=>"Hello");

        });

WriteLine($"Task 8 returns:{await await task8.Result}");
```

**E6.9** 演示 1 向你展示了一个使用 `async` 和 `await` 关键字的异步程序。你能编写一个使用基于任务的延续的等效程序吗？

**E6.10:** 编写一个请求网页内容的程序。确保你的程序展示了 `async` 和 `await` 关键字的强大功能。

**提示**：编写一个接受 URL 的 `async` 函数，该 URL 可以传递给 `GetStringAsync` 方法。在打印内容之前，确保调用线程在函数工作时不会被阻塞。你可能注意到，从 .NET 6 开始，`WebClient` 类已被弃用。因此，请尝试在此程序中使用 `HttpClient` 类。

**E6.11** 为上一个程序（E6.10）添加取消功能。

**E6.12** 你能总结一下使用 `async` 和 `await` 关键字的好处吗？

## 总结

引入 `Task` 类及其派生类 `Task<TResult>` 是为了简化异步编程。尽管如此，仍然存在一些挑战。为了克服这些挑战并让事情变得更简单，C# 5 引入了 `async` 和 `await` 关键字，而 C# 7.0 则推出了 `ValueTask` 和 `ValueTask<TResult>`。这些如今已成为异步编程不可或缺的一部分。本章通过各种代码片段和完整程序讨论了这些内容。完成本章后，你应该能够轻松回答以下问题：

*   `async` 和 `await` 关键字如何简化异步编程？
*   `async` 和 `await` 关键字有哪些相关限制？
*   `Task.Factory.StartNew` 和 `Task.Run` 方法如何处理普通 lambda 和异步 lambda？
*   应该如何执行异步初始化？
*   为什么引入 `ValueTasks`？它们有什么帮助？
*   如何消费 `ValueTasks`？
*   `ValueTasks` 有哪些相关限制？

## 练习解答

以下是本章练习的示例解答集。

### E6.1

你应该看到以下输出：`Hello`。

### E6.2

不会。这次你将看到以下内容：

```
System.Runtime.CompilerServices.AsyncTaskMethodBuilder`1+AsyncStateMachineBox`1[System.String,Program+c+$>b__0_1>d]
```

**提示：** 你已经看到 `Task.Factory.StartNew` 对异步 lambda 的处理方式不同。要看到输出 `Hello`，你可以使用 `Unwrap` 方法，如下所示：

```csharp
var task2 = Task.Factory.StartNew(
    async () =>
    {
        await Task.Delay(1000);
        return "Hello";
    }).Unwrap();
WriteLine(task2.Result);
```

或者，再使用一个 `await` 关键字，如下所示：

```csharp
var task2 = await Task.Factory.StartNew(
    async () =>
    {
        await Task.Delay(1000);
        return "Hello";
    });
WriteLine(task2.Result);
```

### E6.3

此程序无法编译。你将看到以下错误：

```
CS1061 'ValueTask' does not contain a definition for 'ContinueWith' and no accessible extension method 'ContinueWith' accepting a first argument of type 'ValueTask' could be found (are you missing a using directive or an assembly reference?)
```

**附加说明：** 你可以将以下代码行：

```csharp
var task3B = task3A.ContinueWith(  // Error CS1061
```

替换为使用 `AsTask` 方法的代码行：

```csharp
var task3B = task3A.AsTask().ContinueWith(  //OK
```

并得到如下输出：

```
The final result is: 11
```

### E6.4

你应该看到以下输出：`This is a beautiful day!`

### E6.5

此代码无法编译，因为方法实现不正确。以下是一些供你参考的示例输出：

```
CS4016 Since this is an async method, the return expression must be of type 'int' rather than 'ValueTask'
```

因此，如果你将现有方法替换为以下方法：

```csharp
async ValueTask GetNumberAsync()
{
    await Task.Delay(100);
    //return new ValueTask(50); // Error CS4016
    return 50; // OK
}
```

你可以看到以下输出：

`Got the number: 50`

### E6.6

是的。请注意，这次你在 `Task.Run` 方法内部传递了 `async` lambda 表达式，并且 `task6` 的类型是 `Task<ValueTask<int>>`。此代码将产生以下输出：

`Task 6 returns: 10`

你可能还会注意到，如果你编写如下代码：

```csharp
var task6 = Task.Run(
    async () =>
    {
        await Task.Delay(1000);
        return 10; // OK too
        //return new ValueTask(10); // OK
    });
```

你会看到相同的输出，但这次 `task6` 的类型是 `Task<int>`。

### E6.7

是的。此代码将产生以下输出：

```
Task 7 returns: 20
```

### E6.8

这次 `task8` 的类型是 `Task<Task<Task<string>>>`。因此，对于以下表达式中的两个 `await` 关键字，请不要感到惊讶：`await await task8.Result.` 通过使用它们，你可以将类型 `Task<Task<Task<string>>>` 解包两次，从而得到输出：

`Task 8 returns: Hello`

### E6.9

以下程序向你展示了一个基于任务的延续示例。它类似于演示 1。你可能会注意到，在这种情况下，你会看到一个略有不同的输出，其中 `"The method resumes."` 这一行出现在 `"The main thread continues."` 这一行之前。为什么？在这个程序中，我同步等待延续任务完成。

然而，在演示 1 中，控制权在遇到第一个 `await` 表达式时立即返回给调用线程（并且它没有等待方法完成）。为了方便比较，我保留了这两个代码段及其相关的输出。

```csharp
using static System.Console;

WriteLine("The main thread starts.");
WriteLine("-------------------------------------");

#region Calling the asynchronous code (Used in  demo 1)
Task getValue = GetHundredAsync();
WriteLine("The main thread continues.");
// Consuming the return value which is an int
int result1 = await getValue;
WriteLine($"The invoked task returns: {result1}");
#endregion

WriteLine("-------------------------------------");

#region Task-based asynchronous equivalent
Task result = GetHundred();
WriteLine("The main thread continues.");
var remainingTask = result.ContinueWith(
    t => WriteLine($"The invoked task returns: {t.Result}")
);
remainingTask.Wait();
#endregion

WriteLine("-------------------------------------");
WriteLine("The main thread ends.");
```

// Asynchronous version

static async Task `GetHundredAsync()`()

{

`WriteLine("The method is arranging the number.")`;

await `Task.Delay(1500)`;

`WriteLine("The method resumes.")`;

return 100;

}

// Synchronous version

static Task `GetHundred()`()

{

`WriteLine("The method is arranging the number.")`;

`Task.Delay(1500)`;

`WriteLine("The method resumes.")`;

return `Task.Run(() => 100)`;

}

此程序产生以下输出：

```
The main thread starts.
The method is arranging the number.
The main thread continues.
The method resumes.
The invoked task returns: 100
The method is arranging the number.
The method resumes.
The main thread continues.
The invoked task returns: 100
The main thread ends.
```

### E6.10

这是一个示例程序，我随意选择了 URL [`https://www.aboutamazon.in/what-we-do/amazon-pay`](https://www.aboutamazon.in/what-we-do/amazon-pay)：

```csharp
using static System.Console;

WriteLine("Exercise 6.10");

string url = "https://www.aboutamazon.in/what-we-do/amazon-pay";

var webContent = `PrintContents(url)`;

WriteLine("Shortly, you'll see the content...");

WriteLine(`webContent.Result`);

ReadKey();

static async Task `PrintContents(string url)`()

{

var client = new `HttpClient`();

var contents = await `client.GetStringAsync(url)`;

return contents;

}
```

由于输出较长，我对其进行了精简（我用粗体突出显示了一部分，以便你验证内容）：

```
Exercise 6.10
Shortly, you'll see the content...
// Intermediate output skipped
Amazon Pay simplifies daily life and fulfills the aspirations of every Indian by solving their payment and financial needs. It offers a trusted, convenient, and rewarding way for millions of cash customers to make digital payments, both on Amazon and at offline stores. It is also used by millions of merchants every day to provide their customers with a simple, safe, and reliable method to pay.
// Remaining output is skipped too
```

### E6.11

我把这个练习留给你。

提示：这次考虑使用 `GetStringAsync` 的一个重载版本，该版本同时接受 URL 和 `CancellationToken` 作为参数。

### E6.12

以下列表包含了此方法的一些主要优点：

*   你编写的代码更少。
*   你不需要基于匿名回调的延续。
*   使用 `async` 和 `await` 关键字的异步代码看起来与其对应的同步版本非常相似。
*   异常处理变得更加容易。

### 索引

**A**
`AddBlackCarModels` 方法
`Add` 方法
`AddNonBlackCarModels` 方法
`AddOrUpdate` 方法
`AggregateException` 聚合方法
聚合操作
`AsParallel` 方法
`AsTask` 方法
`async` 和 `await` 关键字
`async` 方法
异步-await 编程模型
异步构造
`async` 和 `await` 关键字
`await` 运算符
异步初始化
异步编程
分析
`await` 关键字
`await` 运算符
具有挑战性的活动
演示
文档
即发即弃操作
长时间运行的操作
命名约定
输出限制
`return` 语句
返回类型
类型 `void`
返回类型
工作线程正在运行
异步编程模型 (APM)
`AutoResetEvent` 类
`await` 表达式
`Await_Restrictions` 项目

**B**
`BlockingCollection<T>` 类
有界阻塞集合
`Break` 方法
内置函数

**C**
取消操作
取消场景
`CancellationToken`
C# 编译器
子任务
编码特性
编码风格
集合表达式
计算设备
`ConcurrentBag<T>` 类
并发集合
`BlockingCollection<T>` 类
`ConcurrentBag<T>` 类
`ConcurrentDictionary<TKey,TValue>` 类
`ConcurrentQueue<T>` 类
`ConcurrentStack<T>` 类
`IProducerConsumerCollection<T>` 接口
显著特性
并行编程
`System.Collections.Generic` 命名空间
`ConcurrentDictionary<TKey,TValue>` 类
`ConcurrentQueue<T>` 类
分析
代码片段
演示
`Enqueue` 方法
FIFO 集合
`Push` 和 `TryPop` 方法
`PushRange` 方法
示例输出
`TryDequeue` 方法
`TryPeek` 方法
`TryPopRange` 方法
`ConcurrentStack<T>` 类
`AddBlackCarModels` 方法
`addBlackCarModelsTask`
`AddNonBlackCarModels` 方法
`addNonBlackCarModelsTask`
分析
`Car` 类
并发栈
```csharp
ConcurrentStack<Car> cars = new ConcurrentStack<Car>()
```
演示，完整程序
LIFO 集合
`PushRange` 方法
`RemoveCarModels` 方法
示例输出
`TryPeek` 方法
`TryPop` 方法
`TryPopRange` 方法
延续任务
简单延续场景
专用延续场景
分析
集合表达式
`ContinueWhenAll` 方法
`ContinueWhenAny`
输出参数
程序
问答环节
`task1/task2`
TPL
`CountdownEvent` 类
自定义聚合
`CustomExceptions` 命名空间

**D**
数据并行
声明式编程
`Demo2_UsingLock`
`Demo3_InterlockedOps`
`Dictionary<TKey,TValue>`
`Dictionary<TKey,TValue>`
`Stack<T>`
`Dispose` 方法

**E**
`Employee` 类
`Enqueue` 方法
`EnqueueSlow` 方法
`Enumerable` 类
`Enumerable.Range(0, count)`
基于事件的异步模式 (EAP)
`EventResetMode` 类
`EventWaitHandle` 类
`ExceedsCustomLimitException`
异常处理
多个位置
`InsufficientMemoryException`
`InvokeTasks` 方法
输出
程序
单个位置
`ae.InnerExceptions`
`AggregateException` 类
`Database` 类
输出
程序
`Source` 属性
异常
`AggregateException`
`CheckUser` 方法
创建
错误详情
`InnerException`
`InvalidDataException`
输出
`Product` 类
设置
`System.AggregateException`
`Task.Run`
`task1.Wait()`
`UnauthorizedAccessException`
`validateUser`
`ExecuteLongTaskAsync()` 方法
扩展方法

**F**
定期存款 (FD)
`for` 循环
`ForAll` 方法
`foreach` 函数
`foreach` 循环
`foreach` 方法
函数式编程 (FP)

**G, H**
`GetFlagValue` 方法
`GetHundredAsync` 方法
`GetStringAsync` 方法
`GetType` 方法

**I, J, K**
`IAsyncStateMachine` 接口
`IDisposable` 接口
不可变类型
隐式全局引用
`InitializeAsync` 方法
`InputDomain`
实例化过程
异步初始化
构造过程
构造函数 `Foo`
`ReadKey`
值属性
`Interlocked` 类
`Invoke`
I/O 密集型任务
`IProducerConsumerCollection<T>` 接口
`IsCompleted`

**L**
语言集成查询 (LINQ)
`AsParallel`
扩展
函数式编码风格
PLINQ 查询
`List<T>`
无锁编程
锁定构造
`Lock` 语句
`LowestBreakIteration`

**M**
主线程
`ManualResetEvent` 类
`MaxDegreeOfParallelism`
合并数据方法
`foreach` 循环
PLINQ 查询
线程
Microsoft 文档
`MoveNext()` 方法
多核机器
多核处理器
多个取消令牌
`CreateLinkedTokenSource` 方法
演示
紧急取消
程序
Visual Studio 用户
多线程环境
多线程环境
`Mutex`

**N**
命名空间
嵌套任务
文档
任务实例
`TaskContinuationOptions`
分析
`AttachedToParent`
`ContinueWith` 方法
演示
成员
输出
问答环节
状态
`TaskCreationOptions`
任务实例
.NET Framework 4
.NET Framework 类
非阻塞同步构造

**O**
面向对象编程 (OOP)
在线课程
在线资源

**P**
`Parallel` 类
`Parallel`
自定义聚合
`ParallelEnumerable` 类
并行执行
案例研究
并行 `for` 循环
`Parallel.Foreach` 方法
`Parallel.For` 方法
`Parallel.For` 循环
并行框架扩展 (PFX)
组件
并行编程
分区策略
问答环节
并行 LINQ (PLINQ)
声明式编程
`Enumerable` 的 `Range` 方法
等效代码
强制并行
立即执行
命令式和声明式风格
非默认选项
并行性
处理顺序
查询式编程风格
使用 `WithExecutionMethod`
并行循环
微调
分区局部变量
线程局部变量
函数式风格
处理异常
`repeatedTask`
示例输出
管理取消
`ParallelOptions` 实例
`repeatedTask`
示例输出
`static System.Console`
`Wait(token)` 方法
并行 `foreach`
并行 `foreach` 循环
并行 `for` 循环
分析
演示
示例输出
并行 `Invoke` 循环
演示
输出
问答环节
并行性
`ParallelLoopState`
`ParallelMergeOptions`
并行处理
并行编程
并行查询
`ParallelQuery{TSource}`
参数
`Parallel.For`
`ParallelLoopState`
`Break`
`IsCompleted`
`LowestBreakIteration`
`stop`
`ParallelOptions`
分析
`CancellationToken`
演示
`MaxDegreeOfParallelism`
示例输出
`TaskScheduler`
父任务
分区策略
分区局部变量
生产者-消费者模式
`Push` 方法

**Q**
`Q&A_ParallelForWithCustomStep`
`Queue<T>`

**R**
`RemoveCarModels` 方法
`repeatedTask`
`Repository` 类
`Reset` 方法
`RetrieveSomeValue` 方法

**S**
`Sample` 类
`Semaphore`
`SemaphoreSlim`
`Set` 方法
信号
信号构造
单线程环境
`SomeTaskAsync`
`SortedDictionary<TKey,TValue>`
`SortedList<TKey,TValue>`
`Stack<T>`, `Queue<T>`
`StartNew()` 方法
`state.Break()`
`state.Stop()`
静态方法
`Stop` 方法
同步构造
锁定构造
非阻塞同步构造
信号构造
简单阻塞方法
错误程序
`Interlocked` 类
`lock` 语句
多线程环境
信号，`AutoResetEvent` 类
同步构造
`CountdownEvent`
演示
错误信息
方法
地铁站
下一代产品
输出
使用 `ManualResetEvent`
分析
实现
输出
问答环节
`ManualResetEventSlim`
演示
输出
问答环节
互斥体
`Account` 类
`Debit` 方法
定义
`Demo4_Mutex` 项目
文档
流程
启动应用程序
输出
程序
`ReleaseMutex` 方法
类型
`WaitOne` 方法
`SemaphoreSlim` 构造函数
医生预约
`initialCount` 参数
空间数量
顺序
输出
程序
问答环节
`Release` 方法
`WaitOne` 方法
顺序
`foreach` 循环
同步方法
`System.Collections.Concurrent` 命名空间
`System.Collections.Generic` 命名空间

**T**
基于任务的异步 (TAP) 模式
指南
关键点
输出
`PrintNumbers` 方法
`PrintNumbersAsync` 方法
程序
问答环节
基于任务的组合器
`task` 类
`TaskCompletionSource` 类
演示
详情
`init` 访问器
`job` 类
输出
要点
程序
`TrySetResult` 方法
`TaskFactory.StartNew` 方法
任务并行
任务并行库 (TPL)
内置支持
文档
重要性
命名空间
`Parallel` 类
目的
场景
`Task` 编程
`Task.Run` 方法
任务
子任务
代码片段
创建和执行方法
代码片段
委托
演示
输出
程序
问答环节
`Thread.Sleep` 方法
死锁
定义
示例
最终状态
父任务
传递和返回值
方法
代码
构造函数
演示
执行
输出
`PrintNumbersVersion2` 函数
问答环节
`StartNew` 方法
`Task` 类/`Result` 属性
Visual Studio
任务取消
`CancellationToken` 实例
取消令牌
`CancellationTokenSource`
`CancellationTokenSource.Cancel` 方法
演示
企业应用
最终状态，`Faulted`
指南
`if` 条件
监控
演示
注册
`WaitOne` 方法
在线文档
`OperationCanceledException` 类
选项
`RanToCompletion`
`Run` 方法
缩短代码
`StartNew` 方法
任务构造函数
任务定义
`ThrowIfCancellationRequested` 方法
`token`
`token2`
`var` 关键字
`Wait()` 方法
`TaskScheduler` 实例
`Task.Wait`
`ThreadLocal<T>` 类
线程局部变量
`ThreadPool` 类
线程安全集合
`Thread.Sleep`
`ThreadStaticAttribute` 类
耗时方法
`ToList` 方法
传统 `foreach` 循环
`TryAdd` 方法
`TryLocalPop`
`TryPeek` 方法
`TryPop` 方法
`TryRemove` 方法
`TrySteal` 方法
`TryTake` 方法
`TryXXX` 方法

**U**
`UnauthorizedAccessException`
`Unwrap` 方法
`await` `Run` 方法

**V**
`ValueTask`
Visual Studio
Visual Studio Magazine
`Volatile` 关键字

**W, X, Y, Z**
等待任务
`async/await` 编程
如何等待
取消令牌
延迟方法
`ReadKey()` 方法
`Sleep` 方法
`WaitAll` 方法
`WaitAny` 方法
`Wait` 方法
`WhenAny` 方法
`Sleep` 方法
`SpinUntil` 方法
`SpinWait` 方法
`WaitAny` 方法
`WhenAny` 方法
为什么等待
分析
演示
输出
等待机制
`Wait()` 方法
案例
转账流程
程序
`try-catch` 块
`Wait(token)` 方法
输出
`try` 块
*vs*. `Wait()` 方法
`WaitOne` 方法
网站
`WithDegreeOfParallelism`
`WithExecutionMode`
`WithMergeOptions` 方法
工作窃取算法