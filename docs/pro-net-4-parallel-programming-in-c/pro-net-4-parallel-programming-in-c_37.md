# 排版后的内容

`Console.WriteLine("Waiting...");`

`Thread.Sleep(5000);`

```
// sum the results - this will trigger
// execution of the query
Console.WriteLine("Accessing results");
double total = 0;
foreach (double d in results) {
    total += d;
}
Console.WriteLine("Total {0}", total);
// wait for input before exiting
Console.WriteLine("Press enter to finish");
Console.ReadLine();
}
}
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 6 章 ■ 并行 LINQ

编译并运行上述代码将产生如下所示的结果。查询已定义，但直到 `foreach` 循环开始读取结果时才会执行。

```
Defining PLINQ query
Waiting...
Accessing results
Processing item 0
...
Processing item 9
Total 285
Press enter to finish
```

在大多数情况下，延迟执行是可行的，但有时您希望确保查询在定义后立即执行。在这种情况下，您可以通过在 PLINQ 查询的最后一个元素处调用 `ToArray()`、`ToDictionary()` 或 `ToList()` 扩展方法来强制立即执行。清单 6-10 演示了如何将其应用于我们之前的示例。

### 清单 6-10. 强制立即执行查询

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;

namespace Listing_10 {
    class Listing_10 {
        static void Main(string[] args) {
            // create some source data
            int[] sourceData = new int[10];
            for (int i = 0; i < sourceData.Length; i++) {
                sourceData[i] = i;
            }

            Console.WriteLine("Defining PLINQ query");
            // define the query
            IEnumerable<double> results =
                sourceData.AsParallel().Select(item => {
                    Console.WriteLine("Processing item {0}", item);
                    return Math.Pow(item, 2);
                }).ToArray();
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 6 章 ■ 并行 LINQ

```
Console.WriteLine("Waiting...");
Thread.Sleep(5000);
// sum the results - this will trigger
// execution of the query
Console.WriteLine("Accessing results");
double total = 0;
foreach (double d in results) {
    total += d;
}
Console.WriteLine("Total {0}", total);
// wait for input before exiting
Console.WriteLine("Press enter to finish");
Console.ReadLine();
}
}
}
```

当我们编译并运行此代码时，会得到以下结果，这表明查询是立即执行的：

```
Defining PLINQ query
Processing item 0
...
Processing item 9
Waiting...
Accessing results
Total 285
Press enter to finish
```

## 控制并发

我在本章前面提到过，PLINQ 会分析您的查询以确定最佳执行方式，并可能因此决定顺序执行能提供更好的性能。与所有并行编程特性一样，创建和管理并发工作负载会带来一定的开销。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 6 章 ■ 并行 LINQ

通常，您应该让 PLINQ 自行决定最有效的策略，但如果您没有得到预期的性能（或者您就是无法放任不管），则有一些选项可用于控制执行查询时所使用的并发度。

### 强制并行

您可以通过使用 `WithExecutionMode()` 扩展方法来请求以并发方式执行查询，该方法接受 `ParallelExecutionMode` 枚举中的一个值作为参数。该枚举的值如表 6-3 所示。

#### 表 6-3. `System.Linq.ParallelExecutionMode` 枚举的值

| 枚举值 | 描述 |
|-------------------|-------------|
| `Default` | PLINQ 运行时将决定是顺序执行还是并行执行查询。 |
| `ForceParallelism` | 查询将被并行化，即使并行执行的开销可能超过并发带来的好处。 |



## PLINQ 查询控制方法

## 强制并行执行

`WithExecutionMode()` 方法用于修改 `ParallelQuery` 实例；清单 6-11 演示了此方法的使用。

*清单 6-11. 强制并行执行查询*

```
using System;
using System.Collections.Generic;
using System.Linq;

namespace Listing_11 {
    class Listing_11 {
        static void Main(string[] args) {

            // 创建一些源数据
            int[] sourceData = new int[10];
            for (int i = 0; i < sourceData.Length; i++) {
                sourceData[i] = i;
            }

            // 定义查询并强制并行
            IEnumerable<double> results =
                sourceData.AsParallel()
                .WithExecutionMode(ParallelExecutionMode.ForceParallelism)
                .Where(item => item % 2 == 0)
                .Select(item => Math.Pow(item, 2));

            // 枚举结果
            foreach (double d in results) {
                Console.WriteLine("Result {0}", d);
            }

            // 等待输入后退出
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

## 限制并行度

你可以使用 `WithDegreeOfParallelism()` 扩展方法来请求一个用于执行 LINQ 查询的 `Task` 数量的上限。PLINQ 引擎可能会选择使用比你通过此方法指定的更少的 `Task`。清单 6-12 演示了如何使用此方法指定最多两个 `Task`。

*清单 6-12. 限制查询的并行度*

```
using System;
using System.Collections.Generic;
using System.Linq;

namespace Listing_12 {
    class Listing_12 {
        static void Main(string[] args) {

            // 创建一些源数据
            int[] sourceData = new int[10];
            for (int i = 0; i < sourceData.Length; i++) {
                sourceData[i] = i;
            }

            // 定义查询并强制并行
            IEnumerable<double> results =
                sourceData.AsParallel()
                .WithDegreeOfParallelism(2)
                .Where(item => item % 2 == 0)
                .Select(item => Math.Pow(item, 2));

            // 枚举结果
            foreach (double d in results) {
                Console.WriteLine("Result {0}", d);
            }

            // 等待输入后退出
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

## 强制顺序执行

`AsSequential()` 扩展方法接受一个 `ParallelQuery` 并返回一个常规的顺序 `IEnumerable`。此方法是 `AsParallel()` 的逆操作。你可以使用 `AsSequential()` 在子查询中启用和禁用并行性，例如，当你希望显式避免多步骤查询中某一部分的并行执行开销时，此技术会很有用。清单 6-13 演示了此方法的使用。查询的第一部分并行计算源值的平方，第二部分（将平方值加倍）则顺序执行。

*清单 6-13. 使用 `AsSequential()` 扩展方法*

```
using System;
using System.Collections.Generic;
using System.Linq;

namespace Listing_13 {
    class Listing_13 {
        static void Main(string[] args) {

            // 创建一些源数据
            int[] sourceData = new int[10];
            for (int i = 0; i < sourceData.Length; i++) {
                sourceData[i] = i;
            }

            // 定义查询并强制并行
            IEnumerable<double> results =
                sourceData.AsParallel()
                .WithDegreeOfParallelism(2)
                .Where(item => item % 2 == 0)
                .Select(item => Math.Pow(item, 2))
                .AsSequential()
                .Select(item => item * 2);

            // 枚举结果
            foreach (double d in results) {
                Console.WriteLine("Result {0}", d);
            }

            // 等待输入后退出
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

## 处理 PLINQ 异常

PLINQ 查询中抛出的任何异常都将被打包到 `System.AggregateException` 中。有关如何处理 `AggregateException` 实例的详细信息，请参阅第 2 章。

`AggregateException` 在查询执行时抛出；这通常发生在枚举结果时，因为查询的执行通常是延迟到此时才进行的。如果你强制立即执行，或者使用了 `ForAll()` 方法，则异常将在代码中的这些点抛出。

清单 6-14 演示了当遇到特定源数据值时，如何捕获并处理 PLINQ 查询的 `select` 子句中抛出的异常。

*清单 6-14. 处理 PLINQ 查询中的异常*

```
using System;
using System.Collections.Generic;
using System.Linq;

namespace Listing_14 {
    class Listing_14 {
        static void Main(string[] args) {

            // 创建一些源数据
            int[] sourceData = new int[100];
            for (int i = 0; i < sourceData.Length; i++) {
                sourceData[i] = i;
            }

            // 定义查询并强制并行
            IEnumerable<double> results =
                sourceData.AsParallel()
                .Select(item => {
                    if (item == 45) {
                        throw new Exception();
                    }
                    return Math.Pow(item, 2);
                });

            // 枚举结果
            try {
                foreach (double d in results) {
                    Console.WriteLine("Result {0}", d);
                }
            } catch (AggregateException aggException) {
                aggException.Handle(exception => {
                    Console.WriteLine("Handled exception of type: {0}", exception.GetType());
                    return true;
                });
            }

            // 等待输入后退出
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

PLINQ 可能会在抛出异常后继续处理数据，这意味着你不应使用异常来手动终止 PLINQ 查询。

## 取消 PLINQ 查询

PLINQ 支持使用你在本书中多次看到的 `CancellationToken` 进行取消。你可以使用 `WithCancellation()` 扩展方法将令牌与查询关联。清单 6-15 演示了在枚举查询结果时，通过一个由 `Task` 取消的令牌来实现取消。

*清单 6-15. 取消 PLINQ 查询*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_15 {
    class Listing_15 {
        static void Main(string[] args) {

            // 创建一个取消令牌源
            CancellationTokenSource tokenSource
                = new CancellationTokenSource();

            // 创建一些源数据
            int[] sourceData = new int[1000000];
            for (int i = 0; i < sourceData.Length; i++) {
                sourceData[i] = i;
            }

            // 定义一个支持取消的查询
            IEnumerable<double> results = sourceData
                .AsParallel()
                .WithCancellation(tokenSource.Token)
                .Select(item => {
                    // 返回结果值
                    return Math.Pow(item, 2);
                });

            // 创建一个任务，等待 5 秒后取消令牌
            Task.Factory.StartNew(() => {
                Thread.Sleep(5000);
                tokenSource.Cancel();
                Console.WriteLine("Token source cancelled");
            });

            try {
                // 枚举查询结果
                foreach (double d in results) {
                    Console.WriteLine("Result: {0}", d);
                }
            } catch (OperationCanceledException) {
                Console.WriteLine("Caught cancellation exception");
            }

            // 等待输入后退出
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```



如果查询被取消，则会抛出`System.OperationCanceledException`，你应在导致查询执行的代码中捕获此异常。通常，这发生在枚举结果或调用`ForAll()`方法的语句中。PLINQ 在取消操作后可能仍会继续处理部分项，因此不能假定取消会立即终止查询。

## 设置合并选项

执行 PLINQ 查询时，会分配`Task`来处理源数据块以生成一系列结果，这些结果随后被使用——通常通过顺序枚举。你可以通过`ParallelQuery`实例上的`WithMergeOptions()`方法控制结果如何从`Task`传递给使用者。此方法接受`ParallelMergeOptions`枚举中的一个值，该枚举在表 6-4 中进行了总结。

**表 6-4. `System.Linq.ParallelMergeOptions` 枚举的值**

| 枚举值 | 描述 |
| --- | --- |
| `Default` | 使用默认合并选项，即缓冲由运行时通过`AutoBuffered`选择的一定数量的结果。 |
| `NotBuffered` | 每个结果一旦生成就立即传递给使用者。 |
| `FullyBuffered` | 所有结果生成后才传递给使用者。 |

当 PLINQ 查询生成每个结果项需要大量时间时，指定合并选项会很有用。使用默认或完全缓冲选项时，使用者在较长时间内不会收到任何结果。清单 6-16 展示了如何设置合并选项。

**清单 6-16. 完全缓冲的 PLINQ 查询**

```
using System;
using System.Collections.Generic;
using System.Linq;

namespace Listing_16 {
    class Listing_16 {
        static void Main(string[] args) {

            // create some source data
            int[] sourceData = new int[5];
            for (int i = 0; i < sourceData.Length; i++) {
                sourceData[i] = i;
            }

            // define a fully buffered query
            IEnumerable<double> results =
                sourceData.AsParallel()
                .WithMergeOptions(ParallelMergeOptions.FullyBuffered)
                .Select(item => {
                    double resultItem = Math.Pow(item, 2);
                    Console.WriteLine("Produced result {0}", resultItem);
                    return resultItem;
                });

            // enumerate the query results
            foreach (double d in results) {
                Console.WriteLine("Enumeration got result {0}", d);
            }

            // wait for input before exiting
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

编译并运行清单 6-16 中的代码会产生以下输出。可以看到，所有结果都是在`foreach`循环枚举之前生成的。

```
Produced result 16
Produced result 9
Produced result 0
Produced result 4
Produced result 1
Enumeration got result 0
Enumeration got result 1
Enumeration got result 4
Enumeration got result 9
Enumeration got result 16
Press enter to finish
```

## 使用自定义分区

PLINQ 使用与前一章相同的分区方法。你可以通过使用接受`System.Collections.Concurrent.Partitioner`类实例作为参数的`AsParallel()`方法版本来为 PLINQ 查询指定自定义分区器。前一章展示了如何创建自定义动态分区器，其中分区数量事先未知。并行循环仅支持动态分区器。PLINQ 支持更简单的静态分区器，这些分区器更容易编写，因为你可以简单地将数据分成块。清单 6-17 展示了一个适用于数组的简单静态分区器；有关实现分区器所需方法的详细信息，请参阅前一章。



