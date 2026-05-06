# 当你从 `Task` 切换到另一个 `Task` 时，代码窗口会显示当前 `Task` 的源代码语句。调用堆栈会切换为该 `Task` 所发出的调用；局部变量窗口会显示当前 `Task` 的数据，依此类推。

通过使用新的并行窗口，你可以轻松地在 `Task` 之间驱动调试器。你可以看到调试器中断时每个 `Task` 正在执行的操作，查看每个 `Task` 的局部数据，并在代码执行时逐个 `Task` 地逐步执行。与笨拙的并发可视化工具不同，并行调试器功能快速而优雅，并且允许你深入挖掘并行程序的细节。

## 处理异常

在调试代码时，有一个小问题需要注意，即当你处理代码中由 `Task` 抛出的异常时。例如，请参见清单 7-5。

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 第 7 章 ■ 测试与调试

*清单 7-5. 一个处理任务异常的程序*

```
using System;
using System.Threading.Tasks;

namespace Listing_05 {
    class Listing_05 {
        static void Main(string[] args) {

            Task[] tasks = new Task[2];

            for (int i = 0; i < tasks.Length; i++) {
                tasks[i] = Task.Factory.StartNew(() => {
                    for (int j = 0; j < 5000000; j++) {
                        if (j == 500) {
                            throw new Exception("Value is 500");
                        }
                        Math.Pow(j, 2);
                    }
                });
            }

            // 等待任务完成并捕获所有异常
            try {
                Task.WaitAll(tasks);
            } catch (AggregateException ex) {
                ex.Handle(innerEx => {
                    Console.WriteLine("异常消息为 {0}", innerEx.Message); return true;
                });
            }
        }
    }
}
```

当正常运行此代码时，每个 `Task` 都会抛出一个异常，这些异常被包装在 `System.AggregateException` 的实例中，并由 `Task.WaitAll()` 方法周围的 `try...catch` 代码块处理。

然而，当你在调试器中运行此代码时，调试器会中断并将这些异常标记为未处理。要解决此问题，请从 Visual Studio 的“调试”菜单中选择“选项和设置”，然后取消选中“启用仅我的代码”选项，如图 7-9 所示。这允许在调试器中正确处理 `Task` 异常处理。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图 15](img/index-285_1.png)

### 第 7 章 ■ 测试与调试

*图 7-9. 取消选中“启用仅我的代码”调试器选项*

## 检测死锁

调试器最有用的功能之一是能够检测应用程序中的死锁。

当两个或多个 `Task` 相互等待对方完成，或者持有其他 `Task` 继续执行所需的资源（例如对基元的锁）时，就会发生死锁。调试器查找和报告死锁的能力令人印象深刻。清单 7-6 展示了一个简单的程序，它创建了许多 `Task`，这些 `Task` 共同构成了一个死锁，因为数组中的每个 `Task` 都等待下一个 `Task` 完成。

*清单 7-6. 一个循环死锁*

```
using System.Diagnostics;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_06 {
    class Listing_06 {
        static void Main(string[] args) {

            // 指定任务数量
            int taskCount = 10;

            // 创建一个倒计时事件，以便
            // 我们可以在所有任务创建完成之前等待
            CountdownEvent cdEvent = new CountdownEvent(taskCount);

            // 创建任务集
            Task[] tasks = new Task[taskCount];
            for (int i = 0; i < taskCount; i++) {
                tasks[i] = Task.Factory.StartNew((stateObj) => {
                    // 发出倒计时事件信号
                    cdEvent.Signal();
                    // 等待数组中的下一个任务
                    tasks[(((int)stateObj) + 1) % taskCount].Wait();
                }, i);
            }

            // 等待倒计时事件
            cdEvent.Wait();

            // 如果附加了调试器则中断
            if (Debugger.IsAttached) {
                Debugger.Break();
            }
        }
    }
}
```

与前面的示例一样，清单 7-5 使用 `CountDownEvent` 来确保所有 `Task` 都已创建并调度。这次，我们使用 `System.Diagnostics.Debugger` 类在代码中中断调试器。图 7-10 显示了清单 7-5 中断时的“并行任务”调试器窗口。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图 16](img/index-287_1.png)

### 第 7 章 ■ 测试与调试

*图 7-10. 检测死锁*

你可以看到所有 `Task` 都被标识为死锁状态。如果将鼠标悬停在每个 `Task` 上，你可以看到该 `Task` 正在等待什么。调试器并不总能检测到复杂的死锁，但大多数时候它做得相当不错。

## 总结

在本章中，你已经了解了如何衡量性能以及如何追踪并行错误。Visual Studio 2010 工具非常有用，但要充分利用它们，你需要对可能出现的问题类型有很好的理解。在本书的各个章节中，我列出了一些最常见的问题，但你会发现，你的个人编码风格会导致你创建出需要追踪和修复的问题模式。我能给你的最好建议是不要放弃。花几个小时追踪一个间歇性问题可能会非常痛苦，但在此过程中你会学到很多东西。随着时间的推移，你会对问题背后的原因有所感觉，定位和修复并行缺陷的能力也会大大提高——而且，有时你会发现，追查一个特别难以捉摸的错误甚至可能是一种乐趣。

[www.it-ebooks.info](http://www.it-ebooks.info/)

[www.it-ebooks.info](http://www.it-ebooks.info/)

