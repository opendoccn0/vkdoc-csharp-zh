# 排版后的内容

我们的分区器目标是利用每个项目的预估耗时，创建处理时间相同的项目块。结果将得到长度各异的块。关注所需处理量的效果是，将工作负载均匀分布到系统中的各个核心上。

`清单 5-18` 展示了我们将如何使用名为 `ContextualPartitioner` 的分区器。为了创建并行循环的源数据，我们创建了一个 `System.Random` 实例，并用它生成 1 到 10 之间的伪随机值，这些值用于设置 10,000 个 `WorkItem` 实例的 `WorkDuration` 属性。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 5 章 ■ 并行循环

*清单 5-18\. 使用 `ContextPartitioner` 类*

```
class ContextTest {
    static void Main(string[] args) {
        // 创建一个随机数源
        Random rnd = new Random();
        // 创建源数据
        WorkItem[] sourceData = new WorkItem[10000];
        for (int i = 0; i < sourceData.Length; i++) {
            sourceData[i] = new WorkItem() { WorkDuration = rnd.Next(1, 11) };
        }
        // 创建上下文分区器
        Partitioner<WorkItem> cPartitioner = new ContexPartioner(sourceData, 100);
        // 创建并行循环
        Parallel.ForEach(cPartitioner, item => {
            // 执行工作项
            item.performWork();
        });
        // 退出前等待输入
        Console.WriteLine("Press enter to finish");
        Console.ReadLine();
    }
}
```

创建数据源后，我们接着创建分区器，传递给构造函数的参数是 `WorkItem` 数组和每个块的目标总处理时间。该示例指定的目标值为 `100`。分区器作为参数传递给 `Parallel.ForEach()` 循环，循环体仅调用每个被处理的 `WorkItem` 实例的 `performWork()` 方法。

现在你已经了解了 `WorkItem` 的定义以及分区器的使用方法，我们可以将注意力转向分区器本身。要创建分区器，必须重写 `表 5-8` 中列出的成员。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 5 章 ■ 并行循环

*表 5-8\. `Partitioner` 类需要重写的成员*

| 成员 | 描述 |
|--------|-------------|
| `SupportsDynamicPartitions` | 如果分区器支持动态分区，则返回 `true`。如果此属性返回 `false`，则在 `Parallel.ForEach()` 循环中使用分区器时将引发异常。 |
| `GetPartitions(int)` | 将数据分解为固定数量的分区。不会再请求更多分区；分区器可以自由地将数据分配到每个分区。 |
| `GetDynamicPartitions()` | 返回一个对象，当调用其 `GetEnumerator()` 方法时，该对象会创建新的分区。 |

完整的分区器类如 `清单 5-19` 所示。

*清单 5-19\. 上下文分区器*

```
class ContextPartitioner : Partitioner<WorkItem> {
    // 要分区的数据项集合
    protected WorkItem[] dataItems;
    // 每个块的目标总和值
    protected int targetSum;
    // 第一个未分块项的索引
    private long sharedStartIndex = 0;
    // 用于避免索引数据竞争的锁对象
    private object lockObj = new object();
    // 用于创建枚举器的对象
    private EnumerableSource enumSource;

    public ContextPartitioner(WorkItem[] data, int target) {
        // 从参数设置实例变量
        dataItems = data;
        targetSum = target;
        // 创建可枚举源
        enumSource = new EnumerableSource(this);
    }

    public override bool SupportsDynamicPartitions {
        get {
            // 并行 foreach 循环需要动态分区
            return true;
        }
    }

    public override IList<IEnumerator<WorkItem>> GetPartitions(int partitionCount) {
        // 创建将作为结果的列表
        IList<IEnumerator<WorkItem>> partitionsList = new List<IEnumerator<WorkItem>>();

        // 获取将生成动态分区的 IEnumerable
        IEnumerable<WorkItem> enumObj = GetDynamicPartitions();

        // 创建所需数量的分区
        for (int i = 0; i < partitionCount; i++) {
            partitionsList.Add(enumObj.GetEnumerator());
        }

        // 返回结果
        return partitionsList;
    }

    public override IEnumerable<WorkItem> GetDynamicPartitions() {
        return enumSource;
    }

    private Tuple<long, long> getNextChunk() {
        // 创建结果元组
        Tuple<long, long> result;

        // 执行此操作时获取独占锁
        lock (lockObj) {
            // 检查是否仍有可用数据
            if (sharedStartIndex < dataItems.Length) {
                int sum = 0;
                long endIndex = sharedStartIndex;

                while (endIndex < dataItems.Length && sum < targetSum) {
                    sum += dataItems[endIndex].WorkDuration;
                    endIndex++;
                }

                result = new Tuple<long, long>(sharedStartIndex, endIndex);
                sharedStartIndex = endIndex;
            } else {
                // 没有可用数据
                result = new Tuple<long, long>(-1, -1);
            }
        }
        // 锁定区域结束

        // 返回结果
        return result;
    }
}

class EnumerableSource : IEnumerable<WorkItem> {
    ContextPartitioner parentPartitioner;

    public EnumerableSource(ContextPartitioner parent) {
        parentPartitioner = parent;
    }

    IEnumerator IEnumerable.GetEnumerator() {
        return ((IEnumerable<WorkItem>)this).GetEnumerator();
    }
}
```


[www.it-ebooks.info](http://www.it-ebooks.info/)

# 第 5 章 ■ 并行循环

```csharp
IEnumerator<WorkItem> IEnumerable<WorkItem>.GetEnumerator() {
    return new ChunkEnumerator(parentPartitioner).GetEnumerator();
}
}

class ChunkEnumerator {
    private ContextPartitioner parentPartitioner;

    public ChunkEnumerator(ContextPartitioner parent) {
        parentPartitioner = parent;
    }

    public IEnumerator<WorkItem> GetEnumerator() {
        while (true) {
            // 获取下一个数据块的索引
            Tuple<long, long> chunkIndices = parentPartitioner.getNextChunk();

            // 检查是否有数据需要传递
            if (chunkIndices.Item1 == -1 && chunkIndices.Item2 == -1) {
                // 没有更多数据
                break;
            } else {
                // 进入循环以生成数据项
                for (long i = chunkIndices.Item1; i < chunkIndices.Item2; i++) {
                    yield return parentPartitioner.dataItems[i];
                }
            }
        }
    }
}
}
```

让我们逐段分析这个类，以便更好地理解其整体结构。构造函数（如清单 5-20 所示）接收 `WorkItems` 数组和我们的数据块处理目标，并分别将它们赋值给实例变量 `dataItems` 和 `targetSum`。它还创建了一个 `EnumerableSource` 实例，我们稍后会详细介绍。

## 清单 5-20. ContextPartitioner 类的构造函数和属性

```csharp
class ContextPartitioner : Partitioner<WorkItem> {
    // 要分区的数据项集合
    protected WorkItem[] dataItems;
    // 每个数据块的目标值总和
    protected int targetSum;
    // 第一个未分块的项
    private long sharedStartIndex = 0;
    // 用于避免索引数据竞争的锁对象
    private object lockObj = new object();
    // 用于创建枚举器的对象
    private EnumerableSource enumSource;

    public ContextPartitioner(WorkItem[] data, int target) {
        // 从参数设置实例变量
        dataItems = data;
        targetSum = target;
        // 创建可枚举源
        enumSource = new EnumerableSource(this);
    }

    public override bool SupportsDynamicPartitions {
        get {
            // 并行 foreach 循环需要动态分区
            return true;
        }
    }
```

对于在 `Parallel.For()` 循环中使用的分区器，`SupportsDynamicPartitions` 属性必须始终返回 `true`。不过，静态分区器也可以与 PLINQ 一起使用（详见第 6 章）。

`GetDynamicPartitions()` 方法返回一个实现 `IEnumerable<WorkItem>` 接口的对象，并且每次对其调用 `GetEnumerator()` 时都会创建一个新的分区。在我们的示例中（如清单 5-21 所示），我们返回在构造函数中创建的 `EnumerableSource` 类的实例。

## 清单 5-21. ContextPartitioner.GetDynamicPartitions() 方法

```csharp
public override IEnumerable<WorkItem> GetDynamicPartitions() {
    return enumSource;
}
```

`GetPartitions()` 方法用于生成静态分区；对于动态分区器来说，这项任务很简单，因为你可以直接创建所需数量的动态分区。`GetPartitions()` 方法返回一个 `IList`，其中包含 `IEnumerator<WorkItem>` 对象，每个对象都是一个静态分区。在我们的实现中（如清单 5-22 所示），你可以看到我们通过 `GetDynamicPartitions()` 方法的结果来实现这一点。

## 清单 5-22. ContextPartitioner.GetPartitions() 方法

```csharp
public override IList<IEnumerator<WorkItem>> GetPartitions(int partitionCount) {
    // 创建结果列表
    IList<IEnumerator<WorkItem>> partitionsList = new List<IEnumerator<WorkItem>>();
    // 获取将生成动态分区的 IEnumerable
    IEnumerable<WorkItem> enumObj = GetDynamicPartitions();
    // 创建所需数量的分区
    for (int i = 0; i < partitionCount; i++) {
        partitionsList.Add(enumObj.GetEnumerator());
    }
    // 返回结果
    return partitionsList;
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

# 第 5 章 ■ 并行循环

`ContextPartitioner` 类中最有趣的方法是 `getNextChunk()`，如清单 5-23 所示。这个方法实现了我们的分区策略，创建处理时间大致为目标时间的块。之所以说“大致”，是因为该方法会遍历数据项，直到超过目标时间，因此每个块的处理时间可能略多于目标时间。这种变化在我们的示例中是可以接受的，但如果需要，你可以做得更精确。

关于这个方法，有几个关键的设计决策需要注意。首先，请注意该方法的返回值是一个 `System.Tuple<long,long>`。`Tuple` 值表示块所代表的 `WorkItem` 数组的包含起始索引和排除结束索引。我们不会将数据复制到专用数组中，而是在各个分区之间共享主数组——你很快就会看到这是如何工作的。

其次，你会看到我们使用了 `sharedStartIndex` 变量来跟踪数据数组中第一个未分块的 `WorkItem` 的索引。我们使用同步来保护这个变量，以确保不会创建具有相同索引值的多个块，从而导致 `WorkItem` 被多次处理（为了简单起见，使用了 `lock` 关键字，但第 4 章讨论的任何原语都可以使用）。

## 清单 5-23. ContextPartitioner.getNextChunk() 方法


```
private Tuple<long, long> getNextChunk() {
    // 创建结果元组
    Tuple<long, long> result;
    // 执行此操作时获取独占锁
    lock (lockObj) {
        // 检查是否还有可用数据
        if (sharedStartIndex < dataItems.Length) {
            int sum = 0;
            long endIndex = sharedStartIndex;
            while (endIndex < dataItems.Length && sum < targetSum) {
                sum += dataItems[endIndex].WorkDuration;
                endIndex++;
            }
            result = new Tuple<long, long>(sharedStartIndex, endIndex);
            sharedStartIndex = endIndex;
        } else {
            // 没有可用数据
            result = new Tuple<long, long>(-1, -1);
        }
    }
    // 锁定区域结束
    // 返回结果
    return result;
}
```

如果没有剩余数据，我们返回一个值均为`-1`的`Tuple`，这向请求块的信号分区表明不再有数据。你将在稍后介绍`ChunkEnumerator`类时看到这是如何工作的。在此之前，我们必须介绍`EnumerableSource`类，如清单 5-24 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 5 章 ■ 并行循环

### 清单 5-24. `ContextPartitioner.EnumerableSource` 类

```
class EnumerableSource : IEnumerable<WorkItem> {
    ContextPartitioner parentPartitioner;

    public EnumerableSource(ContextPartitioner parent) {
        parentPartitioner = parent;
    }

    IEnumerator IEnumerable.GetEnumerator() {
        return ((IEnumerable<WorkItem>)this).GetEnumerator();
    }

    IEnumerator<WorkItem> IEnumerable<WorkItem>.GetEnumerator() {
        return new ChunkEnumerator(parentPartitioner).GetEnumerator();
    }
}
```

这个类除了作为`ContextPartitioner`和`ChunkEnumerator`之间的桥梁外，并没有做太多事情，但它存在的原因很重要。如果`ContextPartitioner`类实现了`IEnumerable<WorkItem>`接口，并在调用`GetDynamicPartitions()`方法时返回自身的实例，就会与`Parallel.ForEach()`方法产生歧义，因为该方法有接受派生自`Partitioner`的类和实现`IEnumerable<>`的类的不同版本。这种歧义要求`ContextPartitioner`的用户将类的实例强制转换为`Partitioner`。如果将`ContextPartitioner`强制转换为`IEnumerable<>`的实现，则默认分区器将用于对我们的分区器进行分区，这显然不是我们想要的效果。为此，`EnumerableSource`是`ContextPartitioner.CreateDynamicPartitions()`方法返回的结果，用于将基类与接口实现分开。

如表 5-8 所述，从`ContextPartitioner.CreateDynamicPartitions()`返回的对象必须在调用`GetEnumerator()`方法时创建新的分区。`EnumerableSource`通过创建`ChunkEnumerator`的新实例并返回其`GetEnumerator()`方法的结果来实现这一点。`ChunkEnumerator`类如清单 5-25 所示。

### 清单 5-25. `ContextPartitioner.ChunkEnumerator` 类

```
class ChunkEnumerator {
    private ContextPartitioner parentPartitioner;

    public ChunkEnumerator(ContextPartitioner parent) {
        parentPartitioner = parent;
    }

    public IEnumerator<WorkItem> GetEnumerator() {
        while (true) {
            // 获取下一个块的索引
            Tuple<long, long> chunkIndices = parentPartitioner.getNextChunk();
            // 检查是否有数据要提供
            if (chunkIndices.Item1 == -1 && chunkIndices.Item2 == -1) {
                // 没有更多数据
                break;
            } else {
                // 进入循环以生成数据项
                for (long i = chunkIndices.Item1; i < chunkIndices.Item2; i++) {
                    yield return parentPartitioner.dataItems[i];
                }
            }
        }
    }
}
```

这个类的工作方式非常简单。`GetEnumerator()`方法进入一个循环，通过`ContextPartitioner.getNextChunk()`方法请求块。如果它收到一个两个项都设置为`-1`的`Tuple`，则跳出循环。当没有未分块的数据时，就会发生这种情况。否则，使用`yield`关键字从主数据数组中返回项，使用从`getNextChunk()`返回的`Tuple`的索引值。

这就是我们的上下文分区器，以及如何通过扩展`Partitioner`类来实现自定义分区策略的解释。

### 编写可排序的上下文分区器

编写完常规分区器后，创建一个可排序版本就很简单了。我们不会逐一讲解这个示例的每个成员，因为它与之前的代码清单非常相似。实际上，只需更改四个关键点，就能将我们的`Partioner`转换为`OrderablePartitioner`。

第一处必须更改的是返回类型。我们不再返回`WorkItem`的枚举，而是需要围绕`KeyValuePair<long, WorkItem>`的实例进行操作，其中`long`值是与`WorkItem`值关联的键。在我们的场景中，这个键是源数据数组中的索引。

第二处更改在于需要重写的方法集。我们必须提供表 5-9 中描述的成员实现。这些方法的工作方式与基类中需要重写的方法相同，但它们操作的是包含索引信息的`KeyValuePairs`。

`OrderablePartition`类为基类`Partition`的`GetPartitions()`和`GetDynamicPartitions()`方法提供了默认实现；这些实现会调用`GetOrderablePartitions()`和`GetOrderableDynamicPartitions()`，并剥离索引信息以返回`WorkItem`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 5 章 ■ 并行循环

### 表 5-9. `Partitioner` 类需要重写的成员

| 成员 | 描述 |
| --- | --- |
| `SupportsDynamicPartitions` | 如果分区器支持动态分区，则返回`true`。如果此属性返回`false`，则在`Parallel.ForEach()`循环中使用该分区器将导致异常。 |
```


| `GetOrderablePartitions(int)` | 将数据拆分为固定数量的分区。之后不会再请求更多分区；分区器可以自由地将数据分配到每个分区。 |

| `GetOrderableDynamicPartitions()` | 返回一个对象，该对象在调用 `GetEnumerator()` 方法时创建新的分区。 |

第三处更改是将类的基类从 `Partitioner` 改为 `OrderablePartitioner`。这样做时，我们继承了一个新的构造函数，该构造函数要求我们在创建分区器的新实例时提供三个 `bool` 值。这些值与 `OrderablePartitioner` 类中的三个属性相关，如表 5-10 所述。

### 表 5-10. OrderablePartitioner 属性

| 属性 | 描述 |
| --- | --- |
| `KeysOrderedInEachPartition` | 如果分区内的元素按键值递增顺序排列，则返回 `true`。这是基类构造函数所需的第一个 `bool` 值。 |
| `KeysOrderedAcrossPartitions` | 如果跨分区的元素按键值递增顺序排列，则返回 `true`。这意味着第 *n* 个分区中的键小于第 (n + 1) 个分区中的键。这是基类构造函数所需的第二个 `bool` 值。 |
| `KeysNormalized` | 如果键值是不同的整数，则返回 `true`。这是基类构造函数所需的第三个 `bool` 值。 |

这些属性可以被分区的使用者使用，但在实现我们的策略时，它们不会直接影响我们。然而，正确设置这些值以反映你的策略非常重要，因为你的分区器可能会以你最初未预料到的方式被使用。

最后的更改在 `ChunkEnumerator` 类中，从操作 `WorkItems` 到操作 `KeyValuePair<long, WorkItem>` 的转变在此真正生效。我们现在必须 `yield` 返回项及其键，而不是仅返回项，而且我们可以轻松做到这一点，因为键就是数组索引，如下所示：`yield return new KeyValuePair<long, WorkItem>(i, parentPartitioner.dataItems[i]);` 这样我们就轻松地将 `Partitioner` 转换成了 `OrderablePartitioner`。当我能轻松确定数据源中的键值时，我倾向于默认创建 `OrderablePartitioners`，并且我建议你也这样做。代码清单 5-26 展示了转换后的分区器类。

[www.it-ebooks.info](http://www.it-ebooks.info/)
