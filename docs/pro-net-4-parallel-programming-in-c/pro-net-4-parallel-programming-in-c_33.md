# 第 5 章 ■ 并行循环

*代码清单 5-26：一个可排序（且带上下文）的分区器*

```csharp
using System;
using System.Collections;
using System.Collections.Concurrent;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_26
{
    class ContextPartitioner : OrderablePartitioner<WorkItem>
    {
        // 待分区的数据项集合
        protected WorkItem[] dataItems;
        // 每个区块的目标值总和
        protected int targetSum;
        // 第一个未分区的项
        private long sharedStartIndex = 0;
        // 用于避免索引数据竞争的锁对象
        private object lockObj = new object();
        // 用于创建枚举器的对象
        private EnumerableSource enumSource;

        public ContextPartitioner(WorkItem[] data, int target) : base(true, false, true)
        {
            // 从参数设置实例变量
            dataItems = data;
            targetSum = target;
            // 创建可枚举源
            enumSource = new EnumerableSource(this);
        }

        public override bool SupportsDynamicPartitions
        {
            get
            {
                // 并行 foreach 循环需要动态分区
                return true;
            }
        }

        public override IList<IEnumerator<KeyValuePair<long, WorkItem>>>
            GetOrderablePartitions(int partitionCount)
        {
            // 创建结果列表
            IList<IEnumerator<KeyValuePair<long, WorkItem>>> partitionsList
                = new List<IEnumerator<KeyValuePair<long, WorkItem>>>();
            // 获取将生成动态分区的 IEnumerable
            IEnumerable<KeyValuePair<long, WorkItem>> enumObj
                = GetOrderableDynamicPartitions();
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 5 章 ■ 并行循环

```csharp
            // 创建所需数量的分区
            for (int i = 0; i < partitionCount; i++)
            {
                partitionsList.Add(enumObj.GetEnumerator());
            }
            // 返回结果
            return partitionsList;
        }

        public override IEnumerable<KeyValuePair<long, WorkItem>>
            GetOrderableDynamicPartitions()
        {
            return enumSource;
        }

        private Tuple<long, long> getNextChunk()
        {
            // 创建结果元组
            Tuple<long, long> result;
            // 执行此操作时获取独占锁
            lock (lockObj)
            {
                // 检查是否仍有可用数据
                if (sharedStartIndex < dataItems.Length)
                {
                    int sum = 0;
                    long endIndex = sharedStartIndex;
                    while (endIndex < dataItems.Length && sum < targetSum)
                    {
                        sum += dataItems[endIndex].WorkDuration;
                        endIndex++;
                    }
                    result = new Tuple<long, long>(sharedStartIndex, endIndex);
                    sharedStartIndex = endIndex;
                }
                else
                {
                    // 没有可用数据
                    result = new Tuple<long, long>(-1, -1);
                }
            }
            // 锁定区域结束
            // 返回结果
            return result;
        }

        class EnumerableSource : IEnumerable<KeyValuePair<long, WorkItem>>
        {
            ContextPartitioner parentPartitioner;

            public EnumerableSource(ContextPartitioner parent)
            {
                parentPartitioner = parent;
            }

            IEnumerator IEnumerable.GetEnumerator()
            {
                return ((IEnumerable<WorkItem>)this).GetEnumerator();
            }
```

212

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 5 章 ■ 并行循环

```csharp
            IEnumerator<KeyValuePair<long, WorkItem>>
                IEnumerable<KeyValuePair<long, WorkItem>>.GetEnumerator()
            {
                return new ChunkEnumerator(parentPartitioner).GetEnumerator();
            }
        }

        class ChunkEnumerator
        {
            private ContextPartitioner parentPartitioner;

            public ChunkEnumerator(ContextPartitioner parent)
            {
                parentPartitioner = parent;
            }

            public IEnumerator<KeyValuePair<long, WorkItem>> GetEnumerator()
            {
                while (true)
                {
                    // 获取下一个区块的索引
                    Tuple<long, long> chunkIndices = parentPartitioner.getNextChunk();
                    // 检查是否有数据需要传递
                    if (chunkIndices.Item1 == -1 && chunkIndices.Item2 == -1)
                    {
                        // 没有更多数据
                        break;
                    }
                    else
                    {
                        // 进入循环以生成数据项
                        for (long i = chunkIndices.Item1; i < chunkIndices.Item2; i++)
                        {
```


```csharp
yield return new KeyValuePair<long, WorkItem>(i, parentPartitioner.dataItems[i]);
}
}
}
}
}
}

class ContextTest {
    static void Main(string[] args) {
        // 创建随机数源
        Random rnd = new Random();
        // 创建源数据
        WorkItem[] sourceData = new WorkItem[10000];
        for (int i = 0; i < sourceData.Length; i++) {
            sourceData[i] = new WorkItem() { WorkDuration = rnd.Next(1, 11) };
        }
        // 创建结果数据数组
        WorkItem[] resultData = new WorkItem[sourceData.Length];

        // 创建上下文分区器
        OrderablePartitioner<WorkItem> cPartitioner = new ContextPartitioner(sourceData, 100);

        // 创建并行循环
        Parallel.ForEach(cPartitioner,
            (WorkItem item, ParallelLoopState loopState, long index) => {
                // 执行工作项
                item.performWork();
                // 将工作项放入结果数组
                resultData[index] = item;
            });

        // 比较源数据项与结果数据项
        for (int i = 0; i < sourceData.Length; i++) {
            if (sourceData[i].WorkDuration != resultData[i].WorkDuration) {
                Console.WriteLine("索引 {0} 处存在差异", i);
                break;
            }
        }

        // 退出前等待输入
        Console.WriteLine("按回车键结束");
        Console.ReadLine();
    }
}
```

我在清单 5-26 末尾添加了一些测试分区器项顺序的代码，以演示如何使用键，并确认分区器生成的键与源数组中数据项的固有顺序一致。

## 常见问题及其原因

请查看以下部分，了解并行循环的常见问题及其解决方案。

### 循环体中的同步

同步原语用于协调对共享变量（通常是结果）的访问。由于执行循环体的任务必须在每次循环体迭代时等待获取该原语，因此性能会显著降低。

**解决方案**

使用 TLS 代替同步原语，如清单 5-11 所示。

**示例**

以下示例使用 `lock` 关键字同步对 `double` 值的访问，该值用于保存在循环体各迭代之间共享的累计总和：

```csharp
using System;
using System.Threading.Tasks;

namespace Synchronization_in_Loop_Bodies {
    class Synchronization_in_Loop_Bodies {
        static void Main(string[] args) {
            // 创建共享数据值
            double total = 0;
            // 创建锁对象
            object lockObj = new object();

            // 执行并行循环
            Parallel.For(
                0,
                100000,
                item => {
                    // 获取共享值的锁
                    lock (lockObj) {
                        // 将当前值的平方
                        // 添加到累计总和
                        total += Math.Pow(item, 2);
                    }
                });
        }
    }
}
```

### 循环体中的数据竞争

前一个问题的变体是在循环体中*不*使用同步来共享数据。这虽然不会带来使用同步时的性能影响，但会导致数据竞争。

**解决方案**

使用 TLS，如清单 5-11 所示。

**示例**

以下示例展示了一个数据竞争，其中通过在循环体的各迭代之间共享数据值产生了意外结果。

```csharp
using System;
using System.Threading.Tasks;

namespace Loop_Body_Data_Races {
    class Loop_Body_Data_Races {
        static void Main(string[] args) {
            // 创建共享数据值
            double total = 0;

            // 执行并行循环
            Parallel.For(
                0,
                100000,
                item => {
                    // 将当前值的平方
                    // 添加到累计总和
                    total += Math.Pow(item, 2);
                });

            Console.WriteLine("预期结果：333328333350000");
            Console.WriteLine("实际结果：{0}", total);
        }
    }
}
```

### 使用标准集合


### 并行循环体生成的结果

并行循环体生成的结果会存放在普通集合中，而非 `System.Collections.Concurrent` 命名空间下的集合。在并行编程中使用这些集合容易遭遇数据争用，可能导致抛出异常或产生意外结果。

#### 解决方案

始终使用 `System.Collections.Concurrent` 命名空间下的集合。

#### 示例

以下示例通过循环体向 `System.Collections.Generic.List` 实例添加元素来演示此问题。运行该示例时，结果集合中的元素数量可能不符合预期，或者当两个 `Task` 同时修改列表状态时会抛出异常。

```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

namespace Using_Standard_Collections {
    class Using_Standard_Collections {
        static void Main(string[] args) {
            // 创建一些源数据
            int[] sourceData = new int[10000];
            for (int i = 0; i < sourceData.Length; i++) {
                sourceData[i] = i;
            }

            // 创建一个列表来保存结果
            List<int> resultData = new List<int>();

            Parallel.ForEach(sourceData, item => {
                resultData.Add(item);
            });

            Console.WriteLine("结果数量 {0}", resultData.Count);

            // 等待输入后退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

### 使用变化中的数据

并行循环用于消费仍在生成或修改中的数据。由于并非所有数据项都会被处理，或可能处理到意外值，因此会产生意外结果。

#### 解决方案

避免处理正在被其他操作修改的数据。如果需要在数据生成时进行处理，必须实现一个自定义分区器，该分区器会在数据可用时持续将数据推送给并行循环的 `Task`。

#### 示例

以下示例展示了一个 `Task` 定期向 `List` 添加元素。`Parallel.ForEach` 循环处理同一个 `List`。但由于并行循环启动时已对内容进行了分区，因此 `Task` 在此之后添加的任何元素都不会被处理。

```csharp
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

namespace Using_Changing_Data {
    class Using_Changing_Data {
        static void Main(string[] args) {
            // 创建一些源数据
            List<int> sourceData = new List<int>();
            for (int i = 0; i < 10; i++) {
                sourceData.Add(i);
            }

            // 启动一个任务向列表添加元素
            Task.Factory.StartNew(() => {
                int counter = 10;
                while (true) {
                    Thread.Sleep(250);
                    Console.WriteLine("添加元素 {0}", counter);
                    sourceData.Add(counter++);
                }
            });

            // 在列表上运行并行循环
            Parallel.ForEach(sourceData, item => {
                Console.WriteLine("处理元素 {0}", item);
            });

            // 等待输入后退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

## 总结

希望本章向您展示了并行循环是将并行性引入程序的有效方式。同时，也希望您已看到并行循环如何利用 TPL 构建出一套功能丰富、灵活、健壮且易于使用的特性。

关于新的并行编程特性，我最喜欢的一点是，无需深入细节就能完成大量工作。在下一章中，您将看到这一理念的另一个绝佳示例——并行 LINQ。

---

