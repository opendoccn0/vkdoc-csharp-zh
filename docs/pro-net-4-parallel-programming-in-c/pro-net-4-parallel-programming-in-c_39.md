# 排版后的内容

### 清单 6-20：使用并行范围与重复序列

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Listing_20 {
    class Listing_20 {
        static void Main(string[] args) {

            // 使用 PLINQ 处理并行范围
            IEnumerable<double> result1 =
                from e in ParallelEnumerable.Range(0, 10)
                where e % 2 == 0
                select Math.Pow(e, 2);

            // 使用 PLINQ 处理并行重复序列
            IEnumerable<double> result2 =
                ParallelEnumerable.Repeat(10, 100)
                .Select(item => Math.Pow(item, 2));

            // 等待输入后退出
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

## 常见问题及其原因

请查看以下章节，了解常见的 PLINQ 问题及其解决方案。

### 忘记 PLINQ 基础知识

两个相关的问题：一是未对源数据调用 `AsParallel()` 以从 LINQ 切换到 PLINQ；二是定义了 PLINQ 查询但未枚举结果，这意味着查询从未被执行。我将这两个问题归为一类，因为我经常犯这类错误。在编写本章的过程中，我无数次未能获得预期的结果或性能，而问题最终都归结为缺乏并行性，或者更糟的是，根本没有处理任何数据。

#### 解决方案

我发现，在长时间编写代码时，每天服用复合维生素补充剂似乎有助于我保持注意力。否则，我认为最好的希望是找到某种方法，能够治愈衰老以及随之而来的健忘。

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 创建竞态条件

LINQ 的一个常见技巧是使用 `where` 子句从源数据中筛选项目，同时某个外部值具有指定值，并且该值在 `where` 子句内部被修改。这在 PLINQ 中会引发数据竞态，因为多个 `Task` 可能同时读取和修改该值。

#### 解决方案

在并行处理数据之前，先顺序执行筛选操作。或者，寻找一种能够安全地处理多线程的 PLINQ 方法（例如，对于此问题的示例代码，`Take()` 方法是一个合适的替代方案）。作为最后的手段，使用同步原语来控制对共享值的访问。

#### 示例

以下示例使用一个共享值来限制 `where` 子句筛选处理的项目数量，因此存在竞态条件：

```csharp
using System;
using System.Linq;

namespace Creating_Race_Conditions {
    class Creating_Race_Conditions {
        static void Main(string[] args) {

            // 创建一些源数据
            int[] sourceData = new int[10000];
            for (int i = 0; i < sourceData.Length; i++) {
                sourceData[i] = i;
            }

            // 创建一个计数器——该计数器将被共享
            int counter = 1000;

            // 创建一个使用共享值的 PLINQ 查询
            var result = from e in sourceData.AsParallel()
                         where (counter-- > 0)
                         select e;

            Console.WriteLine("Expected {0} items", counter);
            Console.WriteLine("Got {0} items", result.ToArray().Length);
        }
    }
}
```

### 混淆排序

一个常见的问题是混淆 `AsOrderable()` 和 `OrderBy()` 方法的使用。`AsOrderable()` 保留查询结果的顺序，使得第 *n* 个结果是处理源数据中第 *n* 个项目的结果。而 `OrderBy()` 方法是对项目进行排序，而不是保留它们的自然顺序。

[www.it-ebooks.info](http://www.it-ebooks.info/)

#### 解决方案

请密切关注如何对源数据进行排序。

#### 示例

以下示例演示了两种不同的排序技术：

```csharp
using System;
using System.Linq;

namespace Confusing_Ordering {
    class Confusing_Ordering {
        static void Main(string[] args) {

            string[] sourceData = new string[] {
                "an", "apple", "a", "day", "keeps",
                "the", "doctor", "away"};

            // 创建一个 AsOrdered() 查询
```



