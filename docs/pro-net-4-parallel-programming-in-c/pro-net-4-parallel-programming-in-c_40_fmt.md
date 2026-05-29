# 排版后的内容

`var result1 = sourceData.AsParallel().AsOrdered().Select(item => item);`

```csharp
// 枚举结果
foreach (var v in result1) {
    Console.WriteLine("AsOrdered() - {0}", v);
}
```

```csharp
// 创建一个 OrderBy() 查询
var result2 = sourceData.AsParallel()
    .OrderBy(item => item)
    .Select(item => item);
```

```csharp
// 枚举结果
foreach (var v in result2) {
    Console.WriteLine("OrderBy() - {0}", v);
}
```

### 顺序筛选

在将现有的 LINQ 筛选查询适配到 PLINQ 时，一个常见的错误是将 `AsParallel()` 方法应用于筛选表达式的结果，而不是应用于源数据。这意味着筛选是顺序执行的，而查询的其余部分是并行执行的，而不是整个查询并行执行。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 6 章 ■ 并行 LINQ

#### 解决方案

将 `AsParallel()` 方法应用于源数据。

#### 示例

以下示例演示了在原本并行的查询中无意中进行了顺序筛选：

```csharp
using System;
using System.Linq;

namespace Sequential_Filtering {
    class Sequential_Filtering {
        static void Main(string[] args) {
            // 创建一些源数据
            int[] source1 = new int[100];
            for (int i = 0; i < source1.Length; i++) {
                source1[i] = i;
            }

            // 执行查询——但请注意
            // AsParallel 调用的位置
            var result = source1
                .Where(item => item % 2 == 0)
                .AsParallel()
                .Select(item => item);

            // 等待输入后再退出
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

## 总结

PLINQ 与并行循环一样，让您能够以最小的程序设计变更来利用并行编程。当然，正如您在本章中所学到的，其中也存在一些陷阱，但您能够如此轻松地将 LINQ to Objects 查询并行化，这确实令人赞叹。我已经非常喜欢 LINQ，以至于为此写了一本书，而看到 PLINQ 中新增的并行执行支持，就像收到了一份礼物。

如果您已经在使用 LINQ，您会发现 PLINQ 会很快渗透到您的项目中。而且，如果您尚未使用 LINQ，我强烈建议您仔细研究本章中的示例，并思考如何应用此功能来简化和并行化以数据为中心的应用程序。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 7 章 ■ 测试与调试

### 清单 7-1. 一个简单的死锁

```csharp
using System;
using System.Threading.Tasks;
using System.Diagnostics;

namespace Listing_01 {
    class Listing_01 {
        static void Main(string[] args) {
            Task[] tasks = new Task[2];

            tasks[0] = Task.Factory.StartNew(() => {
                tasks[1].Wait();
            });

            tasks[1] = Task.Factory.StartNew(() => {
                tasks[0].Wait();
            });

            Console.WriteLine("等待任务完成。");
            Task.WaitAll(tasks);
        }
    }
}
```

### 当一切出错时如何改善局面

并行编程可能会产生复杂的问题。有时，问题与性能有关（“太慢了”），有时则与正确性有关（“结果错了”）。本章简要概述了可用的工具，帮助您了解应用程序的性能和行为。

我之所以说“简要”概述，是因为修复性能和正确性问题在很大程度上取决于问题的性质以及并行应用程序的设计。解决这些问题最大的助力之一，恰恰是先前解决类似问题的经验；在您积累足够的调试时间之前，可能很难理解问题出在哪里。您应该能够识别清单 7-1 中的问题，但在实际项目中，问题很少会如此容易发现。

[www.it-ebooks.info](http://www.it-ebooks.info/)