# 第 8 章 ■ 常见并行算法

## 使用并行归约

映射操作从不远离其伴侣*归约*。在归约中，一系列源值通过一个函数被归约为单个值。归约的另一个术语是聚合——我们在第 6 章中见过，它是 PLINQ 的一个关键特性。

## 代码

以下示例创建了一个并行归约：

```csharp
using System;
using System.Linq;

namespace Parallel_Reduce {
    class Parallel_Reduce {
        public static TValue Reduce<TValue>(
            TValue[] sourceData,
            TValue seedValue,
            Func<TValue, TValue, TValue> reduceFunction) {

            // 执行归约
            return sourceData
                .AsParallel()
                .Aggregate(
                    seedValue,
                    (localResult, value) =>
                        reduceFunction(localResult, value),
                    (overallResult, localResult) =>
                        reduceFunction(overallResult, localResult),
                    overallResult => overallResult);
        }
    }
}
```

## 使用代码

以下示例使用加法对整数序列进行归约：

```csharp
using System;
using System.Linq;

namespace Parallel_Reduce {
    class Use_Parallel_Reduce {
        static void Main(string[] args) {

            // 创建一些源数据
            int[] sourceData = Enumerable.Range(0, 10).ToArray();

            // 创建聚合函数
            Func<int, int, int> reduceFunction = (value1, value2) => value1 + value2;

            // 执行归约
            int result = Parallel_Reduce.Reduce<int>(sourceData, 0, reduceFunction);

            // 输出结果
            Console.WriteLine("结果: {0}", result);

            // 等待输入后退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

## 使用并行 MapReduce

映射与归约集合中的最后一部分，是将 Map 算法和 Reduce 算法结合起来创建 MapReduce 算法。MapReduce 分为三个阶段。首先，一系列值被映射为一系列中间结果；通常每个源值会被映射为多个中间值，但并非总是如此。其次，中间值通过键进行分组。最后，每组中间值被归约为一个结果值。

## 代码

这个 MapReduce 实现使用了四种数据类型：源数据类型、中间结果类型、分组键类型和最终结果数据类型。许多实现只使用三种类型，省略了键类型和最终结果类型之间的区分。我发现四种类型的方法更有用，因为它允许将归约类型与分组类型分离。你可以在这里看到一个示例，我返回了一个`KeyValuePair`，它允许我将中间结果与最终结果值关联起来：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Parallel_MapReduce {
    class Parallel_MapReduce {
        public static IEnumerable<TOutput>
            MapReduce<TInput, TIntermediate, TKey, TOutput>(
                IEnumerable<TInput> sourceData,
                Func<TInput, IEnumerable<TIntermediate>> mapFunction,
                Func<TIntermediate, TKey> groupFunction,
                Func<IGrouping<TKey, TIntermediate>, TOutput> reduceFunction) {

            return sourceData
                .AsParallel()
                .SelectMany(mapFunction)
                .GroupBy(groupFunction)
                .Select(reduceFunction);
        }
    }
}
```

## 使用代码

以下代码计算整数序列中因子的出现频率。`map`函数接收一个`int`值，并返回一个包含该源值所有因子的`IEnumerable<int>`；这意味着在此 MapReduce 中，源数据类型和中间数据类型均为`int`。

由于我们需要统计结果的频率，`group`函数选择值本身——也就是说，所有相同的中间结果实例会被分组在一起。这意味着此 MapReduce 的键类型也是`int`。

`reduce`函数创建一个`KeyValuePair`，以因子值作为键，并对分组应用`Count()`方法的结果作为值，该结果表示此中间结果出现的频率。这意味着此 MapReduce 的结果类型为`KeyValuePair<int, int>`。

```
using System;
using System.Collections.Generic;
using System.Linq;

namespace Parallel_MapReduce {
    class Use_Parallel_MapReduce {
        static void Main(string[] args) {
            // 创建一个列出因子的函数
            Func<int, IEnumerable<int>> map = value => {
                IList<int> factors = new List<int>();
                for (int i = 1; i < value; i++) {
                    if (value % i == 0) {
                        factors.Add(i);
                    }
                }
                return factors;
            };

            // 创建分组函数 - 在此示例中
            // 我们希望将相同的结果分组在一起，
            // 因此我们选择值本身
            Func<int, int> group = value => value;

            // 创建归约函数 - 该函数简单地
            // 统计分组中的元素数量
            // 并返回一个键/值对，其中结果作为键，
            // 计数作为值
            Func<IGrouping<int, int>,
                KeyValuePair<int, int>> reduce =
                grouping => {
                    return new KeyValuePair<int, int>(
                        grouping.Key, grouping.Count());
                };

            // 创建一些源数据
            IEnumerable<int> sourceData = Enumerable.Range(1, 50);

            // 使用源数据以及 map、group 和 reduce 函数
            // 进行并行 MapReduce
            IEnumerable<KeyValuePair<int, int>> result =
                Parallel_MapReduce.MapReduce(
                    sourceData,
                    map,
                    group,
                    reduce);

            // 处理结果
            foreach (KeyValuePair<int, int> kvp in result) {
                Console.WriteLine("{0} 作为因子出现了 {1} 次",
                    kvp.Key,
                    kvp.Value);
            }
        }
    }
}
```

## 投机性处理

本节中的示例说明了投机性选择与缓存。

### 选择

*投机性选择*会并行执行多个能产生相同结果值的不同函数，并在其中一个函数“胜出”时立即返回结果。通常，当存在一个仅适用于特定值的快速算法，以及一个适用于所有值的较慢算法时，会使用此技术。

例如，假设要尝试猜测密码。一种算法从字典中随机尝试值，而另一种算法则尝试用户名的各种变体。在某些情况下，第二个函数会快速返回结果。在投机性选择中，你并行执行这两个函数，并从最先返回结果的函数中获取结果。

## 代码

此实现可接受任意数量的函数。并行执行的最大数量将受`Parallel.ForEach()`循环所使用的任务调度器限制，因此如果你有大量函数可供选择，应编写自定义调度器（参见第 4 章），或者更佳的做法是，对函数进行排序，使执行时间最短且成功概率最高的函数位于参数列表的开头。

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Speculative_Selection {
    static class Speculative_Selection {
        public static void Compute<TInput, TOutput>(
            TInput value,
            Action<long, TOutput> callback,
            params Func<TInput, TOutput>[] functions) {
            // 定义一个计数器，用于记录已产生的结果数量
            int resultCounter = 0;

            // 启动一个任务来执行并行循环，否则
            // 此方法将阻塞，直到找到结果
            // 并且当时正在运行的函数执行完毕，
            // 即使它们并未成功
            Task.Factory.StartNew(() => {
                // 执行并行 foreach
                Parallel.ForEach(functions,
                    (Func<TInput, TOutput> func,
                    ParallelLoopState loopState,
                    long iterationIndex) => {
                        // 计算结果
                        TOutput localResult = func(value);
                        // 递增计数器
                        if (Interlocked.Increment(ref resultCounter) == 1) {
                            // 我们是第一个产生结果的迭代
                            // 停止循环
                            loopState.Stop();
                            // 调用回调函数
                            callback(iterationIndex, localResult);
                        }
                    }
                );
            });
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)