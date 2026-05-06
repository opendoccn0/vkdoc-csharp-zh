# 第 7 章 ■ 测试与调试

## 测量不同的并发度

性能会随着并发度的不同而发生巨大变化——不仅仅是以拥有更多或更少核心这种显而易见的方式。同步的效果（或缺乏效果）会变得明显，不同类型的数据争用可能出现，关于程序结构和执行的假设也容易被推翻。

始终测量更改并发度带来的影响，特别是当你的目标平台配置与开发平台不同时。你可以通过配置任务调度器（参见第 4 章）或为并行循环和 PLINQ 设置选项（参见第 5 章和第 6 章）来改变并发度。

## 进行简单的性能比较

你经常需要比较解决同一问题的不同方法。例如，你可能想看看使用不同的同步原语如何改变性能，比较 PLINQ 与并行循环，或者改变并行程序的并发度。在这种情况下，`System.Diagnostics.Stopwatch`类是你的好帮手。

`Stopwatch`是一个非常精确的计时器，你可以用它来测量性能。表 7-1 总结了`Stopwatch`类的关键方法。



### 表 7-1. `System.Diagnostics.Stopwatch` 类的主要成员

**成员** | **说明**
--- | ---
`Start()` | 开始计时。
`StartNew()` | 此静态便捷方法返回一个新的 `Stopwatch` 实例，并已对其调用了 `Start()` 方法。
`Stop()` | 停止计时。
`Reset()` | 停止计时，并重置已用时间。
`Restart()` | 重置已用时间，并开始计时。
`IsRunning` | 如果 `Stopwatch` 当前正在计时，则返回 `true`。
`Elapsed` | 返回一个 `TimeSpan`，表示 `Stopwatch` 记录的已用时间。
`ElapsedMilliseconds` | 返回 `Stopwatch` 记录的已用毫秒数。
`ElapsedTicks` | 返回 `Stopwatch` 记录的计时器刻度数。

`Stopwatch` 类易于使用，并能很好地指示不同技术的相对性能。但是，你必须确保重复测量所执行的工作多次。如果只测量一次工作，你可能会将 .NET 运行时（如实时编译）相关的开销包含在内。清单 7-2 演示了如何使用 `Stopwatch` 类来测量并行循环中不同程度的并发。

### 清单 7-2. 使用 `Stopwatch` 测量并行循环并发度

```csharp
using System;
using System.Diagnostics;
using System.Threading.Tasks;

namespace Listing_02 {
    class Listing_02 {
        static void Main(string[] args) {

            // 创建一些源数据
            Random rnd = new Random();
            int[] sourceData = new int[100000000];
            for (int i = 0; i < sourceData.Length; i++) {
                sourceData[i] = rnd.Next(0, int.MaxValue);
            }

            // 定义测量变量
            int numberOfIterations = 10;
            int maxDegreeOfConcurrency = 16;

            // 定义用于更新共享结果的锁对象
            object lockObj = new object();

            // 外层循环为并发度
            for (int concurrency = 1;
                concurrency <= maxDegreeOfConcurrency;
                concurrency++) {

                // 为此并发度重置秒表
                Stopwatch stopWatch = Stopwatch.StartNew();

                // 为此并发度创建循环选项
                ParallelOptions options = new ParallelOptions()
                { MaxDegreeOfParallelism = concurrency };

                // 内层循环为相同并发度下的重复迭代
                for (int iteration = 0;
                    iteration < numberOfIterations;
                    iteration++) {

                    // 定义（共享的）结果
                    double result = 0;

                    // 执行工作
                    Parallel.ForEach(
                        sourceData,
                        options,
                        () => 0.0,
                        (int value,
                        ParallelLoopState loopState,
                        long index,
                        double localTotal) => {
                            return localTotal + Math.Pow(value, 2);
                        },
                        localTotal => {
                            lock (lockObj) {
                                result += localTotal;
                            }
                        });
                }

                // 停止秒表
                stopWatch.Stop();

                // 输出此并发度下每次迭代的时间
                Console.WriteLine("Concurrency {0}: Per-iteration time is {1} ms",
                    concurrency,
                    stopWatch.ElapsedMilliseconds/numberOfIterations);
            }

            // 等待输入后退出
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

为了平滑结果，每个并发度下的循环都执行了十次。图 7-1 显示了我的开发机器上获得的结果。

**图 7-1. 并行循环中变化的并发度**

![Image 8](img/index-274_1.png)

你可以看到，性能随着并发度的增加而提升，直到达到四个并发 `Task` 的极限。至此，你肯定已经猜到我的开发机器有四个核心。对于清单 7-2 中的并行循环，将并发度提高到这个水平以上并不会带来额外的性能提升。

## 使用 Visual Studio 进行并行分析

Visual Studio 2010 包含了并发可视化工具，它允许你检查并行程序的行为，尽管存在一些显著的局限性和令人沮丧之处。

要使用并发可视化工具，必须以管理员权限启动 Visual Studio。为此，请在“开始”菜单中找到 Visual Studio，右键单击它，然后选择“以管理员身份运行”。加载你的项目，然后从“调试”菜单中选择“启动性能分析”。

> **注意：** 如果你运行的是 64 位 Windows，系统会提示你禁用执行页面并在使用并发可视化工具之前重新启动。

当性能向导出现时，选择“并发”选项，并确保选中下方的两个复选框，如图 7-2 所示。

**图 7-2. 在探查器中选择并发选项**

单击“下一步”按钮；选择你想要分析的项目，然后再次单击“下一步”。确保选中“向导关闭后立即开始分析”选项，然后单击“完成”。Visual Studio 将运行并分析你的应用程序，然后生成报告并显示给你。

此时，你将遇到探查器的第一个令人沮丧之处。它很慢——启动慢，执行程序慢，分析结果也慢。然而，公平地说，它做了很多工作。并发可视化工具不是一个可以随意使用的工具；我倾向于启动它，然后去泡杯咖啡。等我磨好咖啡豆、烧开水、让咖啡渗透完毕，并发可视化工具通常也完成了——通常是这样的；有时候，我还能喝完咖啡、读本书，甚至办点小事。

清单 7-3 展示了一个存在问题的简单并行程序。我们将以此为基础，探索并发可视化工具可以生成的视图。

### 清单 7-3. 一个有问题的并行程序

```csharp
using System;
using System.Threading.Tasks;

namespace Listing_03 {
    class Listing_03 {

        static void Main(string[] args) {

            // 创建一个锁对象
            object lockObj = new object();

            // 创建一个任务序列，这些任务
            // 获取锁以反复执行
            // 一个耗时的函数
            Task[] tasks = new Task[10];
            for (int i = 0; i < tasks.Length; i++) {
                tasks[i] = Task.Factory.StartNew(() => {
                    // 获取锁
                    lock (lockObj) {
                        // 执行一些工作
                        for (int index = 0; index < 50000000; index++) {
                            Math.Pow(index, 2);
                        }
                    }
                });
            }

            // 等待所有任务完成
            Task.WaitAll(tasks);
        }
    }
}
```

在清单中，创建了十个 `Task` 来执行一个包含临界区的主体，该区域执行一系列计算。由于计算是在临界区内执行的，因此任何时刻只能有一个 `Task` 在执行工作。如果我们在清单 7-3 上运行并发可视化工具，会得到如图 7-3 所示的报告摘要。

**图 7-3. 可视化清单 7-3 的报告摘要**

![Image 9](img/index-276_1.png)
![Image 10](img/index-276_2.png)

我们关注三个详细报告，可以通过单击报告摘要屏幕上的“CPU 利用率”、“线程”和“核心”按钮来访问它们。让我们从 CPU 利用率开始，如图 7-4 所示。

**图 7-4. 清单 7-3 的 CPU 利用率报告**

![Image 11](img/index-277_1.png)



图表在打印页面上可能难以辨认，但占据图表底部四分之一的条纹区域是执行清单 7-3 所消耗的 CPU。其他区域表示系统和其它正在运行的进程（包括 Visual Studio）所消耗的 CPU。图表的大部分区域显示的是空闲 CPU 时间。这张图表展示了清单 7-3 的问题——我们没有充分利用可用的核心，因为同步使用不当导致程序变成了顺序执行。

并行程序应该使用多个核心，而且通常来说，核心越多越好。

使用核心最常见的限制是需要通过同步来协调 `Task`。即使是一个设计良好、编写得当的并行应用程序，如果需要同步，也很难充分利用所有可用核心的全部能力，而在大多数实际应用中，同步是必需的。因此，请谨慎使用此报告视图，不要期望达到 100% 的 CPU 利用率。

如果你点击图形窗口顶部的“线程”按钮，你会看到每个经典线程在分析期间所做工作的详细分解，如图 7-5 所示。这是并发可视化工具的第二个令人沮丧的地方——此报告视图并非以 `Task` 为中心，并且会显示与执行代码不直接相关的线程。此外，鉴于一个线程可用于执行多个 `Task`，要详细了解正在发生的事情可能是一个痛苦的过程。

然而，从宏观角度来看，一旦你排除了 .NET 为加载和执行你的类而创建的所有线程，这个视图会非常方便。在图 7-5 所示的报告中，我过滤掉了除用于执行清单 7-3 中 `Task` 的线程之外的所有内容。你可以通过点击一个水平条并查看“当前堆栈”选项卡，来查看特定线程在特定时刻的堆栈跟踪。你可以通过右键单击线程名称并选择“隐藏”来隐藏一个线程。

*图 7-5. 清单 7-3 的线程分析*

图 7-5 中的大块深色区域表示同步，较小的区域表示执行。

你可以看到，在任意给定时刻最多只有一个线程在执行——这再次表明我们在清单 7-3 中创建了一个实际上是顺序执行的程序。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图片 12](img/index-278_1.png)

## 第 7 章 ■ 测试与调试

核心报告视图显示了每个可用核心是如何执行线程的，如图 7-6 所示。例如，在编写自定义分区程序时，此视图有助于确保工作被均匀分配。

*图 7-6. 清单 7-3 的核心分析*

虽然并发可视化工具可能很有用，但在深入分析 TPL 程序性能时，它有一些主要限制。它是一个通用的 Windows 并发工具，并非专门针对面向任务的 .NET 编程而定制。不过，通过一些细心和努力，它仍可用于概览程序的执行情况。

## 寻找并行 Bug

调试并行程序的问题在于，你为了找出问题而做出的更改可能会改变问题出现的方式，这使得你学到的许多调试顺序应用程序的技巧变得不那么有用。

例如，使用 `Console.WriteLine()` 打印消息是一种非常常见的了解程序运行情况的方法；我经常这样做。问题在于，`WriteLine()` 方法调用的代码是同步的，以防止字符串同时写入而变得混乱。因此，使用 `Console.WriteLine()` 进行调试时，你会无意中引入一个同步原语，这会改变 `Task` 之间的交互方式，并可能改变或隐藏你正在寻找的问题——对于竞态条件尤其如此。



一个*稍好*的解决方案是使用解耦的控制台，例如下一章中展示的示例。这允许你编写调试消息，但通过使用并行生产者/消费者模式，减少了这样做对应用程序行为的影响。这个解决方案仍然不理想，但对于查找简单问题来说是可用的。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 7 章 ■ 测试与调试

### 调试程序状态

最佳方法是使用 Visual Studio 调试器，它包含一些非常有用的新并行特性来支持并行编程。

为了查看这些特性，我们将使用清单 7-4 中的代码。这个程序除了让多个`Task`调用多个方法来演示调试器特性外，没有其他实用价值。使用`CountDownEvent`是为了让主应用程序线程能够等待，直到所有`Task`都被创建并调度。包含`SemaphoreSlim`是为了让两个`Task`能够访问`TerminalMethodA()`和`TerminalMethodB()`中的临界区域。

清单 7-4 会抛出一个异常，因为我希望能够包含供你下载或复现的代码，这些代码的行为将完全按照此处描述的那样。通常，我会通过在 Visual Studio 中右键单击并选择“断点” ➤ “插入断点”来设置断点。

*清单 7-4. 练习并行调试器*

```
using System;
using System.Diagnostics;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_04 {
    class Listing_04 {
        static CountdownEvent cdEvent;
        static SemaphoreSlim semA, semB;

        static void Main(string[] args) {
            // 初始化信号量
            semA = new SemaphoreSlim(2);
            semB = new SemaphoreSlim(2);

            // 定义我们将使用的任务数量
            int taskCount = 10;

            // 初始化屏障
            cdEvent = new CountdownEvent(taskCount);

            Task[] tasks = new Task[10];
            for (int i = 0; i < taskCount; i++) {
                tasks[i] = Task.Factory.StartNew((stateObject) => {
                    InitialMethod((int)stateObject);
                }, i);
            }

            // 等待所有任务到达终端方法
            cdEvent.Wait();

            // 抛出一个异常以强制调试器中断
            throw new Exception();
        }

        static void InitialMethod(int argument) {
            if (argument % 2 == 0) {
                MethodA(argument);
            } else {
                MethodB(argument);
            }
        }

        static void MethodA(int argument) {
            if (argument < 5) {
                TerminalMethodA();
            } else {
                TerminalMethodB();
            }
        }

        static void MethodB(int argument) {
            if (argument < 5) {
                TerminalMethodA();
            } else {
                TerminalMethodB();
            }
        }

        static void TerminalMethodA() {
            // 发出倒计时事件信号
            cdEvent.Signal();
            // 获取此方法的锁
            semA.Wait();
            // 执行一些工作
            for (int i = 0; i < 500000000; i++) {
                Math.Pow(i, 2);
            }
            // 释放信号量
            semA.Release();
        }

        static void TerminalMethodB() {
            // 发出倒计时事件信号
            cdEvent.Signal();
            // 获取此方法的锁
            semB.Wait();
            // 执行一些工作
            for (int i = 0; i < 500000000; i++) {
                Math.Pow(i, 3);
            }
            // 释放信号量
            semB.Release();
        }
    }
}
```

要查看并行调试特性，请编译清单 7-4 中的代码，然后从“调试”菜单中选择“开始调试”。一旦`Task`被创建并到达所需点，主应用程序线程将抛出一个异常，调试器将中断。

第一个要查看的新特性是“并行任务”窗口，你可以通过从“调试” ➤ “窗口”菜单中选择“并行任务”来显示它。此窗口显示代码中的所有`Task`，如图 7-7 所示。



*图 7-7：并行任务调试器窗口*

对于清单 7-4，图 7-7 中列出了全部十个 `Task`，并显示了每个 `Task` 的 ID、当前状态及其他信息。当前查看的 `Task` 由黄色箭头指示（如果看不到黄色箭头，请双击列表中的第一个任务）；双击列表中的某个 `Task` 可将其设为当前 `Task`。当前查看的 `Task` 的调用堆栈会显示在“调用堆栈”调试器窗口中，同时也会在“并行堆栈”窗口中高亮显示，稍后您将看到这一点。

您可以通过右键单击列标题来选择要显示的列，以查看不同的 `Task` 信息。

表 7-2 描述了可用的列。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 7 章 ■ 测试与调试

*表 7-2：并行任务列*

**列名** **描述**

**标志**

右键单击标志图标可以标记或取消标记某个 `Task`。“并行堆栈”窗口允许您仅查看已标记的 `Task`，以简化显示。

**图标**

黄色箭头表示当前查看的 `Task`。白色箭头表示导致调试器中断的 `Task`。暂停图标表示某个 `Task` 已被冻结。

**ID**

这是 `Task` 的 ID，等同于 `Task.CurrentId` 属性的返回值。

**状态**

这是调试器中断前 `Task` 的状态。“运行中”表示 `Task` 正在执行。“等待中”表示 `Task` 正在等待获取同步基元或等待另一个 `Task` 完成。已计划的 `Task` 已被创建并等待执行。死锁的 `Task` 是指与另一个 `Task` 陷入死锁的 `Task`；详情请参阅本章后面的“检测死锁”部分。

**位置**

这是 `Task` 在调用堆栈中的位置。将鼠标悬停在此字段上可以查看整个调用堆栈。

**任务**

用于创建 `Task` 的初始方法和参数。

**父级**

如果存在父 `Task`，则显示其 ID。

**线程分配**

这是执行该 `Task` 的经典线程的名称。请注意，一个线程可用于执行多个 `Task`，并且一个 `Task` 可能以内联方式执行（有关内联执行的详细信息，请参阅第 4 章）。

您可以按任意列对列表中的 `Task` 进行分组，从而查看具有特定状态或在调试器中断时正在执行特定方法的所有 `Task`。当您使用调试器单步执行代码时，可以在各个 `Task` 之间切换。

您可以通过右键单击并选择“冻结线程”来冻结某个 `Task`。当您单步执行代码时，该 `Task` 将不再执行。但是，被冻结的是执行该 `Task` 的经典线程，而不仅仅是 `Task` 本身，因此使用此功能时应多加留意。

另一个新窗口是“并行堆栈”显示窗口，您可以从“调试”➤“窗口”菜单中选择它。图 7-8 显示了清单 7-4 对应的此窗口。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 14](img/index-283_1.png)

## 第 7 章 ■ 测试与调试

*图 7-8：并行堆栈调试器窗口*

请确保您已从窗口左上角的下拉列表中选择了 `Task`。此调试器窗口以图形方式显示所有 `Task`，并聚焦于它们所调用的方法。您可以看到，在清单 7-4 中创建的十个 `Task` 中，有五个调用了 `MethodA()`，五个调用了 `MethodB()`，并以此类推向下遍历调用堆栈。窗口顶部的按钮允许您仅显示在“并行任务”窗口中标记的 `Task`，并聚焦于某个特定方法，而不是显示整个调用树。如果将鼠标悬停在每个框的标题上，您将看到调用它的 `Task` 的详细信息，并且可以切换到其中任何一个。



