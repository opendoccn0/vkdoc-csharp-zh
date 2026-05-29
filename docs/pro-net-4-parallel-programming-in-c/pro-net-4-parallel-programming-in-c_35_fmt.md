# 第 6 章 ■ 并行 LINQ

`清单 6-3` 将 PLINQ 查询的结果类型定义为 `var`，这意味着我们希望编译器推断类型。这种技术常用于 LINQ，并且在动态生成类型时非常有用，如本章稍后的“排序查询结果”部分所示。为清晰起见，本章将显式指定 PLINQ 查询的结果类型。

## 使用 PLINQ 查询特性

你可能已经注意到，PLINQ 投影与并行循环之间几乎没有区别——数据源中的每个值都会被投影到对应的结果。

确实如此，但 PLINQ 的强大之处在于它基于 LINQ 丰富的功能集构建，允许你完成在并行循环中极其繁琐的操作。一个常见的例子是*筛选*，即处理源数据中的子集项。`清单 6-4` 演示了一个简单的 PLINQ 筛选查询，该查询仅对偶数结果进行投影。

*清单 6-4\. PLINQ 筛选查询*

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Listing_04 {
    class Listing_04 {
        static void Main(string[] args) {

            // 创建一些源数据
            int[] sourceData = new int[100000];
            for (int i = 0; i < sourceData.Length; i++) {
                sourceData[i] = i;
            }

            // 使用关键字定义筛选查询
            IEnumerable<double> results1
                = from item in sourceData.AsParallel()
                  where item % 2 == 0
                  select Math.Pow(item, 2);

            // 枚举结果
            foreach (var d in results1) {
                Console.WriteLine("Result: {0}", d);
            }

            // 使用扩展方法定义筛选查询
            IEnumerable<double> results2
                = sourceData.AsParallel()
                  .Where(item => item % 2 == 0)
                  .Select(item => Math.Pow(item, 2));

            // 枚举结果
            foreach (var d in results2) {
                Console.WriteLine("Result: {0}", d);
            }

            // 等待输入后退出
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

PLINQ 并非解决所有并行问题的万能方案，但它从 LINQ 继承的广泛功能使其在许多场景下值得考虑。特别有价值的是能够轻松并行化现有的 LINQ 查询，这是为现有 .NET 程序引入并行性的快捷方式。

## 排序查询结果

如果我们编译并运行 `清单 6-2` 中的代码，将得到以下结果：

```
Sequential result: 0
Sequential result: 1
Sequential result: 4
Sequential result: 9
Sequential result: 16
Sequential result: 25
Sequential result: 36
Sequential result: 49
Sequential result: 64
Sequential result: 81
Parallel result: 9
Parallel result: 36
Parallel result: 64
Parallel result: 0
Parallel result: 16
Parallel result: 49
Parallel result: 81
Parallel result: 1
Parallel result: 25
Parallel result: 4
Press enter to finish
```

可以看到，并行查询产生的结果顺序与顺序查询不同。与上一章介绍的并行循环类似，PLINQ 会分区源数据以提高后台用于执行查询的 `Task` 的效率，这打破了项目的自然顺序。

你可以通过使用 `AsOrdered()` 扩展方法在 PLINQ 查询中保留顺序，该方法会修改通过调用 `AsParallel()` 方法获得的 `ParallelQuery` 实例。`清单 6-5` 演示了这一特性。

*清单 6-5\. 在并行查询中保留顺序*

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace Listing_05 {
    class Listing_05 {
        static void Main(string[] args) {

            // 创建一些源数据
```