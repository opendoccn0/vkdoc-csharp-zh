# 第 6 章：并行 LINQ

*清单 6-1. 一个并行 LINQ 查询*

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Listing_01 {
    class Listing_01 {
        static void Main(string[] args) {
            int[] sourceData = new int[100];
        }
    }
}
```


```csharp
for (int i = 0; i < sourceData.Length; i++) {
    sourceData[i] = i;
}

IEnumerable<int> results =
    from item in sourceData.AsParallel()
    where item % 2 == 0
    select item;

foreach (int item in results) {
    Console.WriteLine("Item {0}", item);
}

// 等待输入后退出
Console.WriteLine("按回车键结束");
Console.ReadLine();
```

## LINQ 的并行版本

`语言集成查询`（`LINQ`，发音为“link”）为 `.NET` 添加了原生数据查询功能。

`并行 LINQ`（简称 `PLINQ`）是 `LINQ to Objects` 的并行实现，允许程序员并行执行 `LINQ` 查询，从而同时处理多个数据项。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 6 章 ■ 并行 LINQ

本章假设您已经了解如何使用 `LINQ`，而 `LINQ` 本身就是一个值得单独成书的话题。事实上，如果您不熟悉 `LINQ`，我建议您阅读我与 Joseph Rattz 合著的 *Pro LINQ: Language Integrated Query in C# 2010*（同样由 Apress 出版）。

`PLINQ` 与 `LINQ to Objects` 使用相同的数据源，即 `IEnumerable<>` 和 `IEnumerable`。`PLINQ` 并不作为其他类型 `LINQ`（如 `LINQ to XML` 和 `LINQ to SQL`）的并行等价物。然而，由于大多数 `LINQ` 查询的最终结果都是 `IEnumerable<>`，因此 `PLINQ` 可用于并行处理这些数据源上的查询结果。

如果您知道如何使用 `LINQ to Objects` 执行某种查询，那么您很可能能够轻松实现并行版本，甚至无需对代码进行太多修改。

例如，请看本章开头的清单 6-1，它展示了一个从整数数组中选取偶数的 `PLINQ` 查询。除了对数据源调用 `AsParallel()` 之外，这看起来就是一个普通的 `LINQ` 查询。

这种相似性可能具有迷惑性：它让熟悉 `LINQ` 的程序员能够快速轻松地编写并行查询。但细节中隐藏着陷阱，需要谨慎考虑才能让 `PLINQ` 查询正确执行并达到预期性能。

本章将介绍 `PLINQ` 的不同特性，演示如何创建不同类型的查询，以及如何控制和自定义查询的执行方式。表 6-1 总结了本章的主题。

*表 6-1. PLINQ 任务*

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 创建 `PLINQ` 查询。 | 使用 `AsParallel()` 扩展方法创建 `ParallelQuery` 实例，并应用 `LINQ` 功能。 | 6-1 至 6-4 |
| 保留 `PLINQ` 结果的顺序。 | 对 `ParallelQuery` 实例应用 `AsOrdered()` 扩展方法。 | 6-5 和 6-6 |
| 保留或丢弃 `PLINQ` 子查询的顺序。 | 对 `ParallelQuery` 实例应用 `AsOrdered()` 和 `AsUnordered()` 扩展方法。 | 6-7 |
| 执行无结果查询。 | 对 `ParallelQuery` 实例应用 `ForAll()` 方法。 | 6-8 |
| 强制立即执行查询。 | 使用 `ToArray()`、`ToDictionary()` 或 `ToList()` 扩展方法。 | 6-9 和 6-10 |
| 控制查询并发度。 | 使用 `WithExecutionMode()` 方法和/或 `WithDegreeOfParallelism()` 方法。 | 6-11 和 6-12 |
| 禁用查询并发。 | 使用 `AsSequential()` 扩展方法。 | 6-13 |
| 处理 `PLINQ` 异常。 | 在触发查询执行的代码中捕获 `System.AggregateException` 实例。 | 6-14 |
| 取消 `PLINQ` 查询。 | 使用 `WithCancellation()` 扩展方法。 | 6-15 |

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 6 章 ■ 并行 LINQ

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 控制结果提供给 `PLINQ` 使用者的速率。 | 使用 `WithMergeOptions()` 扩展方法。 | 6-16 |
| 使用自定义数据分区器。 | 使用接受 `System.Collections.Concurrent.Partitioner` 实例的 `AsParallel()` 方法重载。 | 6-17 和 6-18 |
| 创建自定义聚合。 | 使用 `PLINQ` 特有的 `Aggregate()` 方法。 | 6-19 |
| 创建并行范围或 | |


## 使用 `ParallelEnumeration.Range()` 或 `ParallelEnumeration.Repeat()` 方法

6-20 重复序列。

LINQ 的公共部分由 `System.Linq` 命名空间中的两种类型组成：`Enumerable` 类（包含对第二种类型进行操作的扩展方法）和 `IEnumerable` 接口。

（还有更多 LINQ 类，但它们隐藏在幕后，你不需要直接使用它们）。如果你不熟悉扩展方法，请参阅本章中的“使用自定义聚合”部分以获取简要概述。

C# 包含一些特定于 LINQ 的关键字，例如 `from`、`where` 和 `select`。这些关键字映射到 `Enumerable` 类中的扩展方法，因此像下面这样的查询：

```
IEnumerable<int> result =
    from item in sourceData
    where (item % 2 == 0)
    select item;
```

会被映射为类似下面的内容，其中直接调用了扩展方法：

```
IEnumerable<int> result =
    sourceData
    .Where(item => item % 2 == 0)
    .Select(item => item)
```

对于更复杂的查询，在代码中使用扩展方法而不是关键字会很方便，因为你可以使用完整的 lambda 表达式。这些扩展方法通常被称为标准查询运算符，使用它们被称为应用*点表示法*。

PLINQ 也有两个公共类：`ParallelEnumerable` 和 `ParallelQuery`。`ParallelEnumerable` 类包含对 `ParallelQuery` 类型进行操作的扩展方法。`ParallelEnumerable` 包含与 `Enumerable` 中每个方法相匹配的方法，以及一些其他方法，允许你从 `IEnumerable` 创建 `ParallelQuery` 的实例。

因为 `ParallelEnumerable` 中的方法是 `Enumerable` 中方法的并行实现，一旦你创建了 `ParallelQuery`，扩展方法的魔力意味着你的 LINQ 查询将使用 `ParallelEnumerable` 中的方法，而不是 `Enumerable`，并且你将使用 PLINQ。

这种简洁的集成扩展到了 C# 关键字。如果你将它们应用于 `ParallelQuery` 的实例，查询将使用 PLINQ 执行。我将在下一节中向你展示如何做到这一点。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 6 章 ■ 并行 LINQ

表 6-2 总结了 `ParallelEnumerable` 中的关键方法；这些是你将用于在 `IEnumerable` 和 `ParallelQuery` 之间转换以及控制 PLINQ 查询执行的方法。

`ParallelEnumerable` 中的所有其他方法都是 `Enumerable` 类中 LINQ 功能的并行实现。

*表 6-2. `System.Linq.ParallelEnumerable` 类的关键成员*

| 成员 | 描述 |
|------|------|
| `AsParallel()` | 从 `IEnumerable` 转换 `ParallelQuery`。 |
| `AsSequential()` | 从 `ParallelQuery` 转换 `IEnumerable`。 |
| `AsOrdered()` | 修改 `ParallelQuery` 以保留项目顺序。 |
| `AsUnordered()` | 修改 `ParallelQuery` 以丢弃项目顺序。 |
| `WithCancellation()` | 修改 `ParallelQuery` 以监视取消令牌。 |
| `WithDegreeOfParallelism()` | 修改 `ParallelQuery` 以设置用于执行查询的任务数量的上限。 |
| `WithExecutionMode()` | 修改 `ParallelQuery` 以指定强制并行执行，或由 PLINQ 决定选择并行还是顺序执行。 |
| `WithMergeOptions()` | 修改 `ParallelQuery` 以缓冲并行 `Task` 产生的结果。 |

第一个方法 `AsParallel()`，正如你将看到的，是使用 PLINQ 的关键。`AsSequential()` 是 `AsParallel()` 的对应方法，它允许我们在复杂查询中选择性地应用并行性。其余的方法配置由 `AsParallel()` 生成的 `ParallelQuery` 实例，以改变查询执行或行为的方式。以下各节将向你展示如何使用这些方法和其他技术来完全控制 PLINQ。

## 使用 PLINQ 查询



要使用 PLINQ，我们必须通过调用 `IEnumerable` 实例上的 `AsParallel()` 方法来创建一个 `ParallelQuery` 实例，并将其作为应用 LINQ 功能的基础。清单 6-2 展示了一个 LINQ 查询及其 PLINQ 替代方案。清单 6-2 中的查询是*投影*（projections）；集合中的每个项目都被处理以产生一个结果，结果值的数量与源数据项的数量相同。这些结果可在查询产生的 `IEnumerable<double>` 中获得。

**清单 6-2. LINQ 和 PLINQ 查询**

```
using System;
using System.Collections.Generic;
using System.Linq;

namespace Listing_02 {
    class Listing_02 {
        static void Main(string[] args) {

            // create some source data
            int[] sourceData = new int[10];
            for (int i = 0; i < sourceData.Length; i++) {
                sourceData[i] = i;
            }

            // define a sequential linq query
            IEnumerable<double> results1 =
                from item in sourceData
                select Math.Pow(item, 2);

            // enumerate the results of the sequential query
            foreach (double d in results1) {
                Console.WriteLine("Sequential result: {0}", d);
            }

            // define a parallel linq query
            IEnumerable<double> results2 =
                from item in sourceData.AsParallel()
                select Math.Pow(item, 2);

            // enumerate the results of the parallel query
            foreach (double d in results2) {
                Console.WriteLine("Parallel result: {0}", d);
            }

            // wait for input before exiting
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

你可以看到，只需一个小小的改动，就能从 LINQ 查询创建出 PLINQ 查询。通过使用 `AsParallel()` 扩展方法，我们请求 PLINQ 运行时考虑并发处理数据项。

请注意，我说的是我们*请求* PLINQ *考虑*并发。根据设计，LINQ 和 PLINQ 向程序员隐藏了许多复杂性。当你编写 PLINQ 表达式时，你指定的是*想要*发生什么；PLINQ 引擎会分析你的查询并决定*如何*执行它。在清单 6-2 中，我们实际上是将并行执行添加到了 PLINQ 在决定如何执行查询时可以考虑的选项范围中，但如果运行时认为顺序执行最佳，查询仍可能以顺序方式执行。PLINQ 会尽力避免出现并行化成本导致并行查询比顺序查询耗时更长的情况。在本章后面，我将向你展示如何强制并行执行，即使它可能带来较差的性能。

我提到过你可以直接调用 LINQ 和 PLINQ 扩展方法。这是我编写代码时使用 LINQ 和 PLINQ 的惯用方式。清单 6-3 展示了使用扩展方法表达的清单 6-1 中的查询。在本章的示例中，我会在两种方式之间自由切换，以使代码清单尽可能清晰。

**清单 6-3. 使用扩展方法创建查询**

```
using System;
using System.Collections.Generic;
using System.Linq;

namespace Listing_03 {
    class Listing_03 {
        static void Main(string[] args) {

            // create some source data
            int[] sourceData = new int[10];
            for (int i = 0; i < sourceData.Length; i++) {
                sourceData[i] = i;
            }

            // define a sequential linq query
            IEnumerable<double> results1 =
                sourceData.Select(item => Math.Pow(item, 2));

            // enumerate the results of the sequential query
            foreach (double d in results1) {
                Console.WriteLine("Sequential result: {0}", d);
            }

            // define a parallel linq query
            var results2 = sourceData.AsParallel()
                .Select(item => Math.Pow(item,2));

            // enumerate the results of the parallel query
            foreach (var d in results2) {
                Console.WriteLine("Parallel result: {0}", d);
            }

            // wait for input before exiting
            Console.WriteLine("Press enter to finish");
        }
    }
}
```



`Console.ReadLine();`

`}`

`}`

`}`

[www.it-ebooks.info](http://www.it-ebooks.info/)

