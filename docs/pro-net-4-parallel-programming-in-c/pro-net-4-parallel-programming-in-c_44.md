# 第 8 章

■ ■ ■

## 常见并行算法

本章介绍了 11 种使用 TPL 实现的常见并行算法。你可以从 [www.Apress.com](http://www.Apress.com) 下载所有这些算法的全部源代码。

这些是并行编程中使用最广泛的一些构建块，我将它们作为参考，供你在遇到问题时使用；当你需要快速答案时，它们可以节省时间；同时，它们也展示了我们在本书中介绍的 TPL 抽象如何允许用相对较少的代码行开发复杂而丰富的功能。

并行算法有很多变体。我选择了那些我认为应用最广泛且核心思想易于理解的算法。我尽可能保持实现的简单性，因此你需要自己处理异常、取消和并行度等问题；你可以在前面的章节中找到所需的一切。

## 排序、搜索和缓存

以下各节提供了排序和缓存方面挑战的解决方案。

### 使用并行快速排序

快速排序是一种非常适合并行化的排序算法。它包含三个步骤：

1.  从要排序的数据中选取一个元素，称为基准（pivot）
2.  重新排序数据，使得所有小于基准的元素都排在基准之前，所有大于基准的元素都排在基准之后。
3.  递归处理较小元素的子集和较大元素的子集。

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 第 8 章 ■ 常见并行算法

快速排序非常适合并行执行，因为数据元素集是独立处理的，这意味着我们不必担心数据争用。此实现对数组进行排序，并使用 `IComparer` 进行元素比较。我们将使用*原地*快速排序，这意味着我们在数组内部移动元素，而不是创建新数组来保存子集。



为了减少小规模工作并行化的开销，我们增加了对使用`System.Array.Sort()`方法中可用的顺序快速排序实现的支持，当达到给定的递归级别或子集中要排序的元素数量小于给定数量时，会使用该实现。

我根据在我的开发系统（一台四核机器）上进行的一些简单测试设置了这些值。使用这些值，并行实现的运行速度大约是顺序实现的两倍。

## 代码

以下代码说明了就地快速排序的使用：

```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

namespace Parallel_Sort {
    class Parallel_Sort<T> {
        public static void ParallelQuickSort(T[] data, IComparer<T> comparer, int maxDepth = 16, int minBlockSize = 10000) {
            // call the internal method
            doSort(data, 0, data.Length - 1, comparer, 0, maxDepth, minBlockSize);
        }

        internal static void doSort(T[] data, int startIndex, int endIndex, IComparer<T> comparer, int depth, int maxDepth, int minBlockSize) {
            if (startIndex < endIndex) {
                // if we have exceeded the depth threshold or there are
                // fewer items than we would like, then use sequential sort
                if (depth > maxDepth || endIndex - startIndex < minBlockSize) {
                    Array.Sort(data, startIndex, endIndex - startIndex + 1, comparer);
                } else {
                    // we need to parallelize
                    int pivotIndex = partitionBlock(data, startIndex, endIndex, comparer);

                    // recurse on the left and right blocks
                    Task leftTask = Task.Factory.StartNew(() => {
                        doSort(data, startIndex, pivotIndex - 1, comparer, depth + 1, maxDepth, minBlockSize);
                    });
                    Task rightTask = Task.Factory.StartNew(() => {
                        doSort(data, pivotIndex + 1, endIndex, comparer, depth + 1, maxDepth, minBlockSize);
                    });

                    // wait for the tasks to complete
                    Task.WaitAll(leftTask, rightTask);
                }
            }
        }

        internal static int partitionBlock(T[] data, int startIndex, int endIndex, IComparer<T> comparer) {
            // get the pivot value - we will be comparing all
            // of the other items against this value
            T pivot = data[startIndex];

            // put the pivot value at the end of block
            swapValues(data, startIndex, endIndex);

            // index used to store values smaller than the pivot
            int storeIndex = startIndex;

            // iterate through the items in the block
            for (int i = startIndex; i < endIndex; i++) {
                // look for items that are smaller or equal to the pivot
                if (comparer.Compare(data[i], pivot) <= 0) {
                    // move the value and increment the index
                    swapValues(data, i, storeIndex);
                    storeIndex++;
                }
            }

            swapValues(data, storeIndex, endIndex);
            return storeIndex;
        }

        internal static void swapValues(T[] data, int firstIndex, int secondIndex) {
            T holder = data[firstIndex];
            data[firstIndex] = data[secondIndex];
            data[secondIndex] = holder;
        }
    }
}
```

## 使用代码

要使用该算法，您必须有一个要排序的数组和一个`IComparer`的实现，该实现将比较数组类型的实例。以下代码展示了一个使用`int`数组的简单示例：

```csharp
using System;
using System.Collections.Generic;

namespace Parallel_Sort {
    class Use_Parallel_Sort {
        static void Main(string[] args) {
            // generate some random source data
            Random rnd = new Random();
            int[] sourceData = new int[5000000];
            for (int i = 0; i < sourceData.Length; i++) {
                sourceData[i] = rnd.Next(1, 100);
            }

            // perform the parallel sort
            Parallel_Sort<int>.ParallelQuickSort(sourceData, new IntComparer());
        }

        public class IntComparer : IComparer<int> {
            public int Compare(int first, int second) {
                return first.CompareTo(second);
            }
        }
    }
}
```

## 遍历并行树



## 并行树遍历与搜索

.NET Framework 类库中没有标准的 `Tree` 结构，部分原因在于实现树的方式有很多种。

### 代码实现

本示例创建了一个非常简单的 `Tree` 类型，它包含一个数据值和两个子节点。对于树中的每个节点，会在数据值上调用用户提供的 `System.Action()`，并创建 `Task` 来并行处理子节点。

```csharp
using System;
using System.Threading.Tasks;

namespace Parallel_Tree_Traverse {

    public class Tree<T> {
        public Tree<T> LeftNode, RightNode;
        public T Data;
    }

    class TreeTraverser {
        public static void TraverseTree<T>(Tree<T> tree, Action<T> action) {
            if (tree != null) {
                // invoke the action for the data
                action.Invoke(tree.Data);

                // start tasks to process the left and right nodes if they exist
                if (tree.LeftNode != null && tree.RightNode != null) {
                    Task leftTask = Task.Factory.StartNew(
                        () => TraverseTree(tree.LeftNode, action));
                    Task rightTask = Task.Factory.StartNew(
                        () => TraverseTree(tree.RightNode, action));

                    // wait for the tasks to complete
                    Task.WaitAll(leftTask, rightTask);
                }
            }
        }
    }
}
```

## 使用代码

以下示例创建了一个 `Tree<int>` 并用随机值填充它。`System.Action` 在树遍历过程中遇到偶数时将其打印出来。

```csharp
using System;

namespace Parallel_Tree_Traverse {
    class Use_Parallel_Tree_Traverse {

        static void Main(string[] args) {
            // create and populate a simple tree
            Tree<int> tree = populateTree(new Tree<int>(), new Random());

            // traverse the tree, print out the even values
            TreeTraverser.TraverseTree(tree, item => {
                if (item % 2 == 0) {
                    Console.WriteLine("Item {0}", item);
                }
            });

            // wait for input before exiting
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }

        internal static Tree<int> populateTree(Tree<int> parentNode,
            Random rnd, int depth = 0) {

            parentNode.Data = rnd.Next(1, 1000);
            if (depth < 10) {
                parentNode.LeftNode = new Tree<int>();
                parentNode.RightNode = new Tree<int>();
                populateTree(parentNode.LeftNode, rnd, depth + 1);
                populateTree(parentNode.RightNode, rnd, depth + 1);
            }
            return parentNode;
        }
    }
}
```

## 并行树搜索

并行树遍历示例可以轻松修改为并行树搜索。此实现使用 `CancellationToken` 来减少在找到结果后启动的 `Task` 数量。搜索通过一个函数执行，第一个使函数返回 `true` 的树节点被视为结果；后续匹配不再寻找。我们使用一个包装器来封装搜索结果，以避免 C# 泛型类型支持带来的复杂性。

### 代码实现

以下代码实现了并行树搜索：

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Parallel_Tree_Search {

    public class Tree<T> {
        public Tree<T> LeftNode, RightNode;
        public T Data;
    }

    class TreeSearch {

        public static T SearchTree<T>(Tree<T> tree, Func<T, bool> searchFunction) {
            // create the cancellation token source
            CancellationTokenSource tokenSource = new CancellationTokenSource();

            // search the tree
            TWrapper<T> result = performSearch(tree, searchFunction, tokenSource);
            return result == null ? default(T) : result.Value;
        }

        class TWrapper<T> {
            public T Value;
        }

        private static TWrapper<T> performSearch<T>(Tree<T> tree,
            Func<T, bool> searchFunction,
            CancellationTokenSource tokenSource) {

            // define the result
            TWrapper<T> result = null;

            // only proceed if we have something to search
        }
    }
}
```



```csharp
if (tree != null) {

    // 对当前树应用搜索函数
    if (searchFunction(tree.Data)) {

        // 取消令牌源
        tokenSource.Cancel();

        // 设置结果
        result = new TWrapper<T>() { Value = tree.Data };

    } else {

        // 尚未找到结果 - 继续搜索
        if (tree.LeftNode != null && tree.RightNode != null) {

            // 为左节点启动任务
            Task<TWrapper<T>> leftTask = Task<TWrapper<T>>.Factory.StartNew(
                () => performSearch(tree.LeftNode, searchFunction, tokenSource), tokenSource.Token);

            // 为右节点启动任务
            Task<TWrapper<T>> rightTask = Task<TWrapper<T>>.Factory.StartNew(
                () => performSearch(tree.RightNode, searchFunction, tokenSource), tokenSource.Token);

            try {

                // 根据任务结果设置结果
                result = leftTask.Result != null ?
                    leftTask.Result : rightTask.Result != null ?
                    rightTask.Result : null;

            } catch (AggregateException) { }
        }
    }
}

// 返回结果
return result;
```

## 使用代码

以下示例创建并填充了一个整数值的树，然后搜索值 183 的第一个实例。这里我稍微取巧，为随机数生成器提供了一个种子值，这样我就知道 183 会存在于树中。

```csharp
using System;

namespace Parallel_Tree_Search {
    class Use_TreeSearch {

        static void Main(string[] args) {

            // 创建并填充一个简单的树
            Tree<int> tree = populateTree(new Tree<int>(), new Random(2));

            // 遍历树，打印出偶数
            int result = TreeSearch.SearchTree(tree, item => {
                if (item == 183) Console.WriteLine("值 : {0}", item);
                return item == 183;
            });

            Console.WriteLine("搜索匹配？{0}", result);

            // 退出前等待输入
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }

        private static Tree<int> populateTree(Tree<int> parentNode, Random rnd, int depth = 0) {

            parentNode.Data = rnd.Next(1, 1000);

            if (depth < 10) {
                parentNode.LeftNode = new Tree<int>();
                parentNode.RightNode = new Tree<int>();
                populateTree(parentNode.LeftNode, rnd, depth + 1);
                populateTree(parentNode.RightNode, rnd, depth + 1);
            }

            return parentNode;
        }
    }
}
```

## 使用并行缓存

*缓存*是一种优化手段，用于复用昂贵函数的结果。该函数可能因多种原因而代价高昂——原始计算、网络带宽、时间等等。这个缓存非常简单，但演示了如何组合并行特性来构建出令人惊讶的实用功能。

缓存的构造函数接受一个工厂函数作为参数，当调用 `GetValue()` 方法时，如果某个键尚不存在对应的键值对，则会调用该工厂函数来创建新值。

该类中的所有繁重工作都由底层的 `ConcurrentDictionary` 类完成，它负责同步和数据管理。但是，`ConcurrentDictionary` 只关心确保其管理的键值对的完整性，并不考虑使用工厂函数的成本，这就引发了一个问题。

问题在于 `ConcurrentDictionary` 类中的 `GetOrAdd()` 方法，该方法尝试检索给定键的值。如果不存在键值对，则会调用工厂函数来创建值，将其添加到集合中，并作为方法调用的结果返回。不幸的是，`ConcurrentDictionary` 类在获取内部同步原语之前就会调用工厂函数，这可能导致：如果一个 `Task` 请求某个键，而另一个 `Task` 的请求尚未完成对应值的创建，那么工厂函数可能会被多次调用来为同一个键创建值。



