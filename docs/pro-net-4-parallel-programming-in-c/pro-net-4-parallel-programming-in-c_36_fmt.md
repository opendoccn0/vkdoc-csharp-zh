# 排版后的内容

`int[] sourceData = new int[10];`

```csharp
for (int i = 0; i < sourceData.Length; i++) {
    sourceData[i] = i;
}

// preserve order with the AsOrdered() method
IEnumerable<double> results =
    from item in sourceData.AsParallel().AsOrdered()
    select Math.Pow(item, 2);

// enumerate the results of the parallel query
foreach (double d in results) {
    Console.WriteLine("Parallel result: {0}", d);
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 6 章 ■ 并行 LINQ

```csharp
// wait for input before exiting
Console.WriteLine("Press enter to finish");
Console.ReadLine();
```

编译并运行清单 6-4 中的代码，会得到与顺序查询相同顺序的结果，但享受了并行执行的好处。嗯，差不多是这样。

在最初的 PLINQ 查询中，我们丢失了顺序，因为数据被分区以提高性能，因此，使用 `AsOrdered()` 方法恢复顺序会带来性能开销。

只有当结果相对于源数据的顺序很重要时（即，你需要第 *n* 个结果项是处理第 *n* 个源项的结果），才应使用 `AsOrdered()` 方法。在这种情况下，创建一个保留这种关系的动态类型通常更高效。清单 6-6 展示了 `AsOrdered()` 的常见误用以及一种更高效的替代方案。

*清单 6-6. 误用 `AsOrdered()` 扩展方法*

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Listing_06 {
    class Listing_06 {
        static void Main(string[] args) {
            // create some source data
            int[] sourceData = new int[5];
            for (int i = 0; i < sourceData.Length; i++) {
                sourceData[i] = i;
            }

            // preserve order with the AsOrdered() method
            IEnumerable<double> results1 =
                from item in sourceData.AsParallel().AsOrdered()
                select Math.Pow(item, 2);

            // create an index into the source array
            int index = 0;

            // enumerate the results
            foreach (double d in results1) {
                Console.WriteLine("Bad result {0} from item {1}", d, index++);
            }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 6 章 ■ 并行 LINQ

```csharp
            // perform the query without ordering the results
            var results2 =
                from item in sourceData.AsParallel()
                select new {
                    sourceValue = item,
                    resultValue = Math.Pow(item, 2)
                };

            // enumerate the results
            foreach (var v in results2) {
                Console.WriteLine("Better result {0} from item {1}", v.resultValue, v.sourceValue);
            }

            // wait for input before exiting
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

编译并运行清单 6-6 中的代码，会得到以下结果。你可以看到，使用动态类型可以在不强制排序的情况下保留源数据项与结果数据项之间的关系。

```
Bad result 0 from item 0
Bad result 1 from item 1
Bad result 4 from item 2
Bad result 9 from item 3
Bad result 16 from item 4
Better result 0 from item 0
Better result 4 from item 2
Better result 9 from item 3
Better result 16 from item 4
Better result 1 from item 1
Press enter to finish
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 6 章 ■ 并行 LINQ

> **提示** 必须确保使用 `AsOrdered()` 的一种情况是：当你修改现有代码以并行化 LINQ 查询，并且结果的消费者期望结果按顺序排列时。

### 使用有序子查询

一旦调用了 `AsOrdered()`，后续执行的每个 PLINQ 操作都会保留顺序，这意味着在多步骤查询的每个部分中，顺序会丢失然后重建，并伴随相关的性能损失。

你可以通过结合使用 `AsOrdered()` 和 `AsUnordered()` 扩展方法，来控制查询中不同部分的数据排序。`AsUnordered()` 方法与 `AsOrdered()` 的作用完全相反，它告诉 PLINQ 无需保留顺序。

清单 6-7 展示了具体做法。在该示例中，调用 `AsParallel()` 方法后，先从数据源中取出前十个元素。对于这部分查询，元素是有序的。随后，这些取出的元素被用作 `Select()` 调用的基础，而 `Select()` 操作可以在无序状态下执行，因此我们调用了 `AsUnordered()` 方法。

*清单 6-7. 组合有序查询与无序查询*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Listing_07 {
    class Listing_07 {
        static void Main(string[] args) {

            // 创建一些源数据
            int[] sourceData = new int[10000];
            for (int i = 0; i < sourceData.Length; i++) {
                sourceData[i] = i;
            }

            // 定义一个包含有序子查询的查询
            var result =
                sourceData.AsParallel().AsOrdered()
                .Take(10).AsUnordered()
                .Select(item => new {
                    sourceValue = item,
                    resultValue = Math.Pow(item, 2)
                });

            foreach (var v in result) {
                Console.WriteLine("Source {0}, Result {1}",
                    v.sourceValue, v.resultValue);
            }

            // 等待输入后再退出
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();

        }
    }
}
```

调用`AsOrdered()`或`AsUnordered()`的效果会延续到后续的子查询中，因此在清单 6-6 的情况下，任何后续的子查询都将是无序的。

## 执行无结果查询

`ForAll()`扩展方法会对`ParallelQuery`中的每个元素执行一个`System.Action`。这看起来与并行循环有些重复，事实也确实如此。但这一特性意味着你可以利用 PLINQ 的其他功能，例如筛选。清单 6-8 演示了如何使用`ForAll()`将偶数值数据项及其平方值输出到控制台。

*清单 6-8. 使用 `ForAll()` 扩展方法*

```
using System;
using System.Linq;

namespace Listing_08 {
    class Listing_08 {
        static void Main(string[] args) {

            // 创建一些源数据
            int[] sourceData = new int[50];
            for (int i = 0; i < sourceData.Length; i++) {
                sourceData[i] = i;
            }

            // 筛选数据并调用 ForAll()
            sourceData.AsParallel()
                .Where(item => item % 2 == 0)
                .ForAll(item => Console.WriteLine("Item {0} Result {1}",
                    item, Math.Pow(item, 2)));

            // 等待输入后再退出
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();

        }
    }
}
```

`ForAll()`方法是一种非常实用的方式，可以在并行代码中充分利用丰富的 LINQ 特性；其主要限制在于，你无法从`ForAll()`调用的`Action`中返回结果。

## 管理延迟查询执行

PLINQ 查询只有在需要结果时才会执行，这被称为*延迟执行*或*惰性执行*。这与 LINQ 的模型相同，其理念是：如果你不使用查询结果，就不必承担执行查询的开销。清单 6-9 演示了其工作原理。

*清单 6-9. PLINQ 的延迟执行*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;

namespace Listing_09 {
    class Listing_09 {
        static void Main(string[] args) {

            // 创建一些源数据
            int[] sourceData = new int[10];
            for (int i = 0; i < sourceData.Length; i++) {
                sourceData[i] = i;
            }

            Console.WriteLine("Defining PLINQ query");
            // 定义查询
            IEnumerable<double> results =
                sourceData.AsParallel().Select(item => {
                    Console.WriteLine("Processing item {0}", item);
                    return Math.Pow(item, 2);
                });
```