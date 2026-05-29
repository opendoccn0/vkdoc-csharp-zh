# 第 8 章 ■ 常见并行算法

## 使用代码

以下代码定义了两个计算相同结果的函数；唯一的区别在于函数在返回结果值之前的等待时间。定义了一个回调`Action`，用于输出结果以及获胜函数的索引，并对十个连续的整数值执行计算。

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Speculative_Selection {
    class Use_Speculative_Suggestion {
        static void Main(string[] args) {
            // 创建一些示例函数
            Func<int, double> pFunction = value => {
                Random rnd = new Random();
                Thread.Sleep(rnd.Next(1, 2000));
                return Math.Pow(value, 2);
            };

            // 创建一些示例函数
            Func<int, double> pFunction2 = value => {
                Random rnd = new Random();
                Thread.Sleep(rnd.Next(1, 1000));
                return Math.Pow(value, 2);
            };

            // 定义回调函数
            Action<long, double> callback = (index, result) => {
                Console.WriteLine("从函数 {1} 收到结果 {0}", result, index);
            };

            // 对某些值进行投机计算
            for (int i = 0; i < 10; i++) {
                Speculative_Selection.Compute<int, double>(
                    i,
                    callback,
                    pFunction, pFunction2);
            }

            // 等待输入后再退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)