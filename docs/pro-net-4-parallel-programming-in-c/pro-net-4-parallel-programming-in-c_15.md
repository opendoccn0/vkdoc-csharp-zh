# 第 2 章 ■ 任务编程

```csharp
// 等待任务完成
Task.WaitAll(tasks);

// 等待输入后退出
Console.WriteLine("主方法执行完毕。按回车键结束。");
Console.ReadLine();
```

### 局部变量求值

假设你在一个 `for` 循环中创建了一系列 `Task`，并在 lambda 表达式中引用了循环计数器。由于 C# 变量作用域规则在 lambda 表达式中的应用方式，所有 `Task` 最终都会得到相同的值。

#### 解决方案

解决此问题的最简单方法是将循环计数器作为状态对象传递给 `Task`。

#### 示例

在以下示例中，五个 `Task` 打印出一条引用创建它们的循环计数器的消息，并且它们都打印出相同的值。另外五个 `Task` 执行相同的操作，但将它们的值作为状态对象获取，从而得到了预期的值。

```csharp
using System;
using System.Threading.Tasks;

namespace Local_Variable_Evaluation {
    class Local_Variable_Evaluation {
        static void Main(string[] args) {

            // 创建并启动“错误”的任务
            for (int i = 0; i < 5; i++) {
                Task.Factory.StartNew(() => {
                    // 输出一条使用循环计数器的消息
                    Console.WriteLine("任务 {0} 的计数器值为：{1}", Task.CurrentId, i);
                });
            }

            // 创建并启动“正确”的任务
            for (int i = 0; i < 5; i++) {
                Task.Factory.StartNew((stateObj) => {
                    // 将状态对象转换为 int
                    int loopValue = (int)stateObj;

                    // 输出一条使用循环计数器的消息
                    Console.WriteLine("任务 {0} 的计数器值为：{1}", Task.CurrentId, loopValue);
                }, i);
            }

            // 等待输入后退出
            Console.WriteLine("主方法执行完毕。按回车键结束。");
            Console.ReadLine();
        }
    }
}
```

### 过度自旋

许多程序员高估了 `Task` 等待（通过 `Thread.Sleep()` 或使用 `CancellationToken` 等待句柄）对性能的影响，转而使用自旋等待（通过 `Thread.SpinWait()` 方法或进入代码循环）。

对于除极短等待之外的任何情况，自旋等待和代码循环都会严重损害并行程序的性能，因为避免等待也意味着无法释放线程以供执行。

#### 解决方案

将自旋等待和代码循环的使用限制在你确信等待条件仅需几个 CPU 周期即可满足的场景中。如果必须避免完全等待，请优先使用自旋等待而非代码循环。

#### 示例

在以下示例中，一个 `Task` 进入代码循环以等待另一个 `Task` 被取消。另一个 `Task` 执行相同操作，但使用自旋等待。在我编写本书所用的四核机器上，此示例消耗了大约 30% 的可用 CPU，对于一个什么都不做的程序来说，这相当可观。如果你的核心数较少，结果可能会有所不同。

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Excessive_Spinning {
    class Excessive_Spinning {
        static void Main(string[] args) {

            // 创建一个取消令牌源
            CancellationTokenSource tokenSource =
                new CancellationTokenSource();

            // 创建第一个任务
            Task t1 = Task.Factory.StartNew(() => {
                Console.WriteLine("任务 1 正在等待取消");
                tokenSource.Token.WaitHandle.WaitOne();
                Console.WriteLine("任务 1 已取消");
                tokenSource.Token.ThrowIfCancellationRequested();
            }, tokenSource.Token);

            // 创建第二个任务，它将使用代码循环
            Task t2 = Task.Factory.StartNew(() => {
                // 进入循环，直到 t1 被取消
                while (!t1.Status.HasFlag(TaskStatus.Canceled)) {
                    // 什么都不做——这是一个代码循环
                }
                Console.WriteLine("任务 2 退出代码循环");
            });
        }
    }
}
```



