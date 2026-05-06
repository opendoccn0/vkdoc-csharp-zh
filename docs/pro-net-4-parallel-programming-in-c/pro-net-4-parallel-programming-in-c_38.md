# 排版后的内容

### 清单 6-17. 一个简单的静态分区器

```csharp
using System;
using System.Collections;
using System.Collections.Concurrent;
using System.Collections.Generic;

namespace Listing_17 {
    public class StaticPartitioner<T> : Partitioner<T> {
        private T[] Data;

        public StaticPartitioner(T[] data) {
            Data = data;
        }

        public override bool SupportsDynamicPartitions {
            get {
                return false;
            }
        }

        public override IList<IEnumerator<T>> GetPartitions(int partitionCount) {
            // 创建用于保存枚举器的列表
            IList<IEnumerator<T>> list = new List<IEnumerator<T>>();
            // 确定每个枚举器处理多少项
            int itemsPerEnum = Data.Length / partitionCount;
            // 处理除最后一个分区外的所有分区
            for (int i = 0; i < partitionCount - 1; i++) {
                list.Add(CreateEnum(i * itemsPerEnum, (i + 1) * itemsPerEnum));
            }
            // 处理最后一个可能大小不规则的分区
            list.Add(CreateEnum((partitionCount - 1) * itemsPerEnum,
                Data.Length));
            // 返回列表作为结果
            return list;
        }

        IEnumerator<T> CreateEnum(int startIndex, int endIndex) {
            int index = startIndex;
            while (index < endIndex) {
                yield return Data[index++];
            }
        }
    }
}
```

`StaticPartitioner`类在清单 6-17 中将对象数组分解为大小大致相同的分区，以确保 PLINQ 分配给处理数据的每个`Task`接收到大致相同数量的数据。清单 6-18 演示了如何在 PLINQ 中使用自定义分区器。

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 6 章 ■ 并行 LINQ

我们不在源数据上调用`AsParallel()`，而是在分区器实例上调用它，本例中为清单 6-17 中的`StaticPartitioner`类。

### 清单 6-18. 使用自定义分区器

```csharp
using System;
using System.Collections;
using System.Collections.Concurrent;
using System.Collections.Generic;
using System.Linq;

namespace Listing_18 {
    class Listing_18 {
        static void Main(string[] args) {
            // 创建一些源数据
            int[] sourceData = new int[10];
            for (int i = 0; i < sourceData.Length; i++) {
                sourceData[i] = i;
            }

            // 创建分区器
            StaticPartitioner<int> partitioner = new StaticPartitioner<int>(sourceData);

            // 定义一个查询
            IEnumerable<double> results =
                partitioner.AsParallel()
                .Select(item => Math.Pow(item, 2));

            // 枚举查询结果
            foreach (double d in results) {
                Console.WriteLine("枚举得到结果 {0}", d);
            }

            // 等待输入后再退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

如果你希望使用自定义分区器保留 PLINQ 结果中的顺序，你的类必须派生自`OrderablePartitioner`；有关此类及其与`Partitioner`区别的详细信息，请参阅上一章。

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 6 章 ■ 并行 LINQ

## 使用自定义聚合

聚合是指处理多个数据项以产生单个结果的过程。某些聚合使用非常频繁，以至于有专门的 LINQ/PLINQ 方法来支持它们——`Sum()`、`Average()`、`Count()`等。

`ParallelEnumerable`类支持一个版本的`Aggregate()`扩展方法，该方法是 PLINQ 独有的，并为自定义并行聚合提供支持。PLINQ 的`Aggregate()`方法版本接受四个函数或 lambda 表达式作为参数。以下是这些函数的作用：

- **定义结果的初始值**：为聚合执行一次。
- **处理每个数据值**：当处理数据值时，该函数将当前`Task`的小计和当前数据项作为参数。为每个数据值执行一次。



## PLINQ 自定义聚合

- **处理每个任务的子总计**：当处理数据值时，将子总计和总计作为参数。这针对每个被分配执行聚合的`Task`执行。
- **处理最终结果**：这针对聚合执行一次。

理解`Aggregation()`的最佳方式是通过示例。清单 6-19 演示了一个简单的聚合，它计算前 10,000 个整数值的平方和的一半。

*清单 6-19. PLINQ 自定义聚合*

```csharp
using System;
using System.Linq;

namespace Listing_19 {
    class Listing_19 {
        static void Main(string[] args) {

            // 创建一些源数据
            int[] sourceData = new int[10000];
            for (int i = 0; i < sourceData.Length; i++) {
                sourceData[i] = i;
            }

            // 执行自定义聚合
            double aggregateResult = sourceData.AsParallel().Aggregate(
                // 第一个函数 - 初始化结果
                0.0,
                // 第二个函数 - 处理每个项和每个任务的子总计
                (subtotal, item) => subtotal += Math.Pow(item, 2),
                // 第三个函数 - 处理总体总计和每个任务的总计
                (total, subtotal) => total + subtotal,
                // 第四个函数 - 执行最终处理
                total => total/2);

            // 输出结果
            Console.WriteLine("总计: {0}", aggregateResult);

            // 等待输入后再退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

对于第一个函数，我们初始化结果，它是一个`double`。在清单中我们使用 lambda 表达式，因此要创建一个值为`0`的新`double`，只需调用：

```csharp
// 第一个函数 - 初始化结果
0.0,
```

第二个函数允许我处理每个数据值并将其添加到当前`Task`的累计总数中。如果要将当前数据值的平方添加到总数中，我们调用以下代码：

```csharp
// 第二个函数 - 处理每个项和每个任务的子总计
(subtotal, item) => subtotal += Math.Pow(item, 2),
```

`subtotal`是一个`double`（结果的类型），`item`是一个`int`（源数据数组的类型）。第三个函数在每个`Task`完成数据处理时被调用；它允许我们将每个`Task`生成的结果值与总体结果合并。我们希望将每个`Task`的结果求和，因此我们调用以下函数：

```csharp
// 第三个函数 - 处理总体总计和每个任务的总计
(total, subtotal) => total + subtotal,
```

参数`total`和`subtotal`都是`double`。最后，我们有机会在将总体结果作为聚合结果返回之前对其进行任何最终处理。在本例中，我们希望只返回总数的一半，因此我们调用：

```csharp
// 第四个函数 - 执行最终处理
total => total/2
```

如果你再次阅读该示例，你会发现它与并行循环中使用 TLS（线程本地存储）有一些共同特征；详情请参阅前一章。尽管创建自定义并行聚合乍看起来可能令人困惑，但这样做的能力可以成为一个有用且强大的工具——就像 PLINQ 整体一样。

## 生成并行范围

虽然创建`ParallelQuery`实例最常见的方式是通过`AsParallel()`扩展方法，但还有另外两种方式可用：`ParallelEnumerable.Range()`和`ParallelEnumerable.Repeat()`方法。`Range()`方法生成一个步进整数值序列，而`Repeat()`方法生成一个包含重复相同值的序列。这些方法的功能与`Enumerable`类中的等效方法相同，但由于它们返回`ParallelQuery`实例作为结果，因此你对它们执行的任何处理都将使用 PLINQ 处理。清单 6-20 演示了使用这些方法的 PLINQ 查询。



