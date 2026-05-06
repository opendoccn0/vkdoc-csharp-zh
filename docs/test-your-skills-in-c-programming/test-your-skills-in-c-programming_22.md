# 14. 线程

在当今世界，多任务处理是一种常见活动。例如，在我撰写本章时，我也在后台听着一段平静的音乐。要在 C# 编程中实现这一概念，你需要学习线程；更准确地说，你需要熟悉多线程。

在本章中，我们将回顾多线程的基础知识。完成本章后，你将能够回答以下问题：

- 什么是线程，如何创建它们？
- 什么是多线程程序？它与单线程应用程序有何不同？
- 为什么 `ThreadStart` 和 `ParameterizedThreadStart` 委托在线程编程中很重要？
- 如何使用 `Sleep` 或 `Join` 方法阻塞线程？
- 如何在多线程程序中使用 lambda 表达式？
- 如何使用重要的 `Thread` 类成员？
- 前台线程与后台线程有何不同？
- 什么是同步，为什么需要它？
- 如何使用 `lock` 语句在 C# 中实现线程安全？
- 如何使用 `Monitor` 的 `Entry` 和 `Exit` 方法实现 `lock` 语句的替代方案？
- 什么是死锁，如何在系统中检测死锁？
- 使用 `ThreadPool` 类的目的是什么？使用它有哪些优缺点？
- 如何在托管环境中取消正在运行的线程？

现在，让我们回顾并测试你对这些主题的理解。

> **注意**  
> 一旦你理解了多线程，你应该学习异步编程。这两个概念密切相关。考虑到目标读者，我不会在本书中讨论异步编程。但如果你感兴趣，可以从同一出版社出版的《C# 设计模式》（第 2 版）一书中学习。该书包含一个大型章节，帮助你深入理解异步编程。

## 理论概念

本节包含关于 C# 多线程的理论问答。

### 线程基础

**14.T1 什么是线程？**

**答案：**  
到目前为止，你见过的大多数程序可能只有一个顺序的控制流。换句话说，一旦程序开始执行，它会顺序地执行所有语句直到结束。因此，在任何特定时刻，只有一条语句正在执行。线程类似于程序。它有一个单一的控制流。它也有一个介于起点和终点之间的主体，并顺序执行命令。所以，简而言之，你可以将线程定义为程序的一个独立执行路径。你可能注意到每个程序至少有一个线程。

**14.T2 使用多线程程序相比单线程程序的主要优势是什么？**

**答案：**  
由于你可以在独立的线程中执行独立的代码段，因此可以更快地完成任务。

在单线程环境中，如果线程阻塞，整个程序就会停止，而在多线程环境中则不会出现这种情况。此外，通过有效利用中央处理器（CPU），你可以减少总体空闲时间。例如，考虑通过网络发送大量数据的情况。在这种情况下，当程序的一部分正在通过网络发送一大块数据时，程序的另一部分可以接受用户输入，而程序的另一部分可以验证这些输入并准备下一块要发送的数据。

简而言之，由于独立的代码段互不影响，你可以并行运行它们以更快地完成工作。这是多线程的核心目标。

**14.T3 编程中的多线程是什么意思？**

**答案：**  
这是一种编程范式，将程序划分为多个可以并行实现的子程序（或部分）。但事实是，除非你将代码结构设计为在多个处理器上运行，否则你没有充分利用机器的计算潜力。为了直观理解这一点，你可以参考图 14-1。该图展示了一个多线程程序中的简单场景，其中父线程（称为*主线程*）创建了另外两个线程 `threadOne` 和 `threadTwo`，所有这些线程都在并发运行。

![](img/527480_1_En_14_Fig1_HTML.jpg)

一个多线程程序的示意图。三个圆圈分别标记为主线程、线程一和线程二。从主线程指向线程一和线程二的箭头标记为“开始流”。连接线程一和线程二的双向箭头标记为“上下文切换”。

**图 14-1**  
在多线程程序中，主线程创建了另外两个线程 `threadOne` 和 `threadTwo`。它们都在并发运行。

**14.T4 在图 14-1 中，我看到了术语*上下文切换*。它是什么意思？**

**答案：**  
通常，许多线程可以在你的计算机上并行运行。实际上，计算机允许一个线程在一个处理器上运行一段时间，然后它可以切换到另一个线程。这个决定是基于不同因素做出的。通常，所有线程具有相同的优先级，并且它们之间的切换是平滑进行的。线程之间的切换被称为*上下文切换*。它还使你能够存储当前线程（或进程）的状态，以便稍后从该点恢复执行。

**14.T5 你能解释一下多线程和多任务之间的区别吗？**

**答案：**  
简单来说，多处理涉及多个处理器，而多线程用于单个进程。当操作系统将处理器执行时间分配给不同的应用程序时，称为多任务；当操作系统将执行时间分配给单个应用程序内的不同线程时，称为多线程。这就是为什么多线程可以被视为多任务的一种特殊情况。

**14.T6 我有一台只有一个处理器的计算机。我可以用这台计算机编写多线程程序吗？**

**答案：**  
理论上，答案是肯定的。在这种情况下，处理器可以在这些子程序（或代码段）之间非常快速地切换。结果，在人眼看来，这些代码似乎是同时执行的。在早期，大多数计算机只有一个核心，在这些系统中，并发线程共享 CPU 周期，但实际上它们无法真正并行运行。

**14.T7 如果我有一个多核系统，多线程如何帮助我？**

**答案：**  
利用多线程的概念，你可以通过有效使用 CPU 来减少总体空闲时间。但如果你有多个处理器，你可以并发运行多个线程。因此，你可以进一步提高程序的速度。



### 线程安全

**14.T8 我经常听到*线程安全*这个术语。它是什么意思？**

**回答：**

当你有多个线程访问一个共享资源时，就需要确保线程安全。例如，考虑这样一种情况：一个线程正试图从文件中读取数据，而另一个线程仍在同一文件中写入或更新数据。如果你无法管理好正确的顺序，就可能会得到令人意外的结果。同步的概念在这种情况下就很有用。

**14.T9 你提到“如果你无法管理好正确的顺序，就可能会得到令人意外的结果。”能否再举一个例子来说明这一点？**

**回答：**

在 14.P9 中，你可以看到一个展示非同步程序问题的程序。现在，让我们考虑一个简单的例子来演示线程安全的重要性。

假设你有一个整型变量，其初始值为 0。进一步假设有两个线程；每个线程都会执行一些代码，将这个值增加 1 并保存结果。我们称这两个线程为`Thread-1`和`Thread-2`。由于这两个线程都对这个值进行递增操作，你期望看到这个整型变量中的最终值为 2。

现在，考虑以下可能产生不同值的情况：

*   `Thread-1`从变量中读取当前值，此时为 0。因此，它将该值递增到 1，并准备保存这个值。
*   在`Thread-1`保存这个值之前，`Thread-2`开始从变量中读取当前值（即上次保存的值，仍然是 0）。它也将该值递增到 1，并准备保存这个值。
*   `Thread-1`将新值（1）保存回变量。
*   现在，`Thread-2`也将新值（1）保存回变量。

结果，最终值为 1。

**要点记忆**

有多种方法可以协调多个线程的执行。在此上下文中，一些常用术语经常出现。为了便于你理解，我用简单的语言解释一下：你想要防止多个线程同时访问的代码段称为临界区。在任何给定时刻，你只允许一个线程在临界区内工作。这个原则被称为互斥。你可以通过同步对象（如互斥量或信号量）来强制执行此原则。你经常会看到使用锁来确保线程安全。锁是一种常见机制，用于避免因多个线程在共享位置同时访问而导致意外修改共享资源。可以说，互斥量强制执行了一种基于锁的机制，以提供对互斥的支持。

**14.T10 锁定机制如何确保线程安全？**

**回答：**

思路是这样的：当一个线程获得锁时，它可以进入临界区。一旦它的工作完成，它就会退出该区域并释放锁。现在，另一个线程可以获得锁并继续执行。在此期间，如果任何其他线程想要进入临界区，但发现该锁当前正被另一个线程持有，则它无法进入，并且会暂停其活动，直到锁被释放。

**14.T11 如何创建一个锁？**

**回答：**

这非常简单，通常通过同一个对象/类中的私有实例变量来完成，如下所示：

```
private object lockObject = new object();
```

你可能还会注意到，你可以根据自己的方便来创建锁。例如，如果你处理的是一个静态方法，你甚至可以编写如下代码：

```
private static StringBuilder strLock = new StringBuilder();
```

### 死锁

**14.T12 多个线程如何导致死锁？**

**回答：**

当多个线程相互等待对方完成某项工作，但没有任何一个线程能够完成工作时，你会观察到一种挂起状态。你可以称之为死锁。你可以将这种情况与以下现实生活中的例子进行比较：

*   没有经验就找不到工作，但没有工作又无法获得经验。
*   两个亲密朋友吵架后，每个人都期望对方先主动恢复友谊。

**作者注：** 在 14.P12 中，你会看到一个可能进入死锁状态的程序。

**要点记忆**

在编程中，如果没有适当的同步技术，你可能会注意到一些令人意外的输出（例如，你可能会注意到一些损坏的数据），但同步使用不当，情况可能会变得更糟：你可能会遇到死锁。



### ThreadPool 类

**14.T13 `ThreadPool` 类的用途是什么？**

**答案：**

在实际应用程序中，通常不鼓励直接创建线程。其背后的一些关键原因如下：

-   维护过多线程会带来高昂且代价沉重的操作。
-   大量时间浪费在上下文切换上，而不是执行实际工作。
-   当你启动一个线程时，为了使其正常工作，至少需要投入一定的时间。如果你使用预构建的线程，则可以节省这部分时间。

为了避免直接创建线程，C# 提供了使用内置 `ThreadPool` 类的功能。使用此类，你可以利用已有的、可被重用以满足你需求的线程。`ThreadPool` 类能有效地在你的应用程序中维护最佳线程数。它还可以帮助你编写高质量的异步程序。关于异步编程的讨论超出了本书的范围。尽管如此，我建议你注意微软在线文档中的以下内容（ [`docs.microsoft.com/en-us/dotnet/api/system.threading.threadpool?view=net-6.0`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.threadpool%253Fview%253Dnet-6.0) ）：

> *线程池通过向你的应用程序提供一个由系统管理的辅助线程池，使你能够更高效地使用线程。*

该文档还提到了以下示例：

-   你创建一个 `Task` 或 `Task<TResult>` 对象来异步执行某些任务，默认情况下，该任务会被调度到线程池线程上运行。
-   异步计时器使用线程池。
-   你使用已注册的等待句柄，系统线程会监视等待句柄的状态。当等待操作完成时，线程池中的一个辅助线程会执行相应的回调函数。
-   你调用 `QueueUserWorkItem` 方法将一个方法排队，以便在线程池线程上执行。（参见此上下文中的 14.P13。）

**14.T14 线程池的大小是多少？**

**答案：**

微软的在线文档说明如下（参见 [`docs.microsoft.com/en-us/dotnet/api/system.threading.threadpool?view=net-6.0`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.threadpool%253Fview%253Dnet-6.0) ）：

> *从 .NET Framework 4 开始，进程的线程池默认大小取决于多个因素，例如虚拟地址空间的大小。进程可以调用 `GetMaxThreads` 方法来确定线程数。线程池中的线程数可以通过使用 `SetMaxThreads` 方法来更改。每个线程使用默认堆栈大小并以默认优先级运行。*

该链接还说明如下：

> *线程池按需提供新的辅助线程或 I/O 完成线程，直到达到每个类别的最大值。当达到最大值时，线程池可以在该类别中创建额外的线程，或者等待直到某些任务完成。从 .NET Framework 4 开始，线程池会创建和销毁辅助线程以优化吞吐量，吞吐量定义为每单位时间内完成的任务数。线程太少可能无法最佳利用可用资源，而线程太多则可能增加资源争用。*

**14.T15 一个进程可以拥有多少个线程池？**

**答案：**

一个进程只能拥有一个线程池。

**14.T16 使用线程池有哪些缺点？**

**答案：**

以下是使用线程池的一些挑战：

-   你无法为池化线程设置名称。因此，如果出现问题，调试可能会很困难。
-   在托管线程池内部，线程是后台线程。这意味着一旦所有前台线程完成其任务，它们就会终止。（在 14.P8 中，你将看到一个区分前台和后台线程的程序。）

**作者注：** 你不应尝试更改线程池的内置工作机制。根据微软的说法，在大多数情况下，线程池使用其自身的线程分配算法性能更佳。

### 附加问答

**14.T17 `Yield()` 方法与 `Sleep()` 方法有何不同？**

**答案：**

`Yield()` 方法对当前处理器有用。它使当前线程允许其他线程完成其工作。但是，如果没有这样的候选线程，你的线程将很快被重新调度并继续执行任务。微软（ [`docs.microsoft.com/en-us/dotnet/api/system.threading.thread.yield?redirectedfrom=MSDN&view=net-6.0#System_Threading_Thread_Yield`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.thread.yield%253Fredirectedfrom%253DMSDN%2526view%253Dnet-6.0%2523System_Threading_Thread_Yield) ）通过以下说明确保了这一点：

> *让出（Yielding）仅限于执行调用线程的处理器。操作系统不会将执行切换到另一个处理器，即使该处理器空闲或正在运行优先级较低的线程。如果当前处理器上没有其他线程准备好执行，操作系统不会让出执行权，并且此方法返回 false。*

`Sleep` 方法有以下重载版本：

```
public static void Sleep(int millisecondsTimeout);
public static void Sleep(TimeSpan timeout);
```

它会使当前线程暂停指定的时间量。因此，与 `Yield()` 相比，它导致更低的 CPU 利用率。但你可能需要注意一个特殊情况，如下所述（ [`docs.microsoft.com/en-us/dotnet/api/system.threading.thread.sleep?redirectedfrom=MSDN&view=net-6.0#overloads`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.thread.sleep%253Fredirectedfrom%253DMSDN%2526view%253Dnet-6.0%2523overloads) ）：

> *如果 `millisecondsTimeout` 参数的值为零，则线程会将其时间片的剩余部分让给任何准备好运行的同等优先级的线程。如果没有其他同等优先级的线程准备好运行，则当前线程的执行不会被挂起。*

**14.T18 `Thread.Abort()` 是如何工作的？**

**答案：**

以前它用于终止线程。`Abort()` 方法有两个不同的重载版本，如下所示：

```
public void Abort();
public void Abort(object? stateInfo);
```

从 .NET 5 开始，如果你编写如下代码：

```
Thread.CurrentThread.Abort();
```

你将看到以下警告消息：

```
SYSLIB0006   'Thread.Abort()' is obsolete: 'Thread.Abort is not supported and throws PlatformNotSupportedException.'
```

那么，替代方案是什么？微软建议你使用 `CancellationToken`。你将在 14.P15 中看到一个示例。如果你想了解更多相关信息，我建议你阅读 [`docs.microsoft.com/en-us/dotnet/standard/threading/cancellation-in-managed-threads`](https://docs.microsoft.com/en-us/dotnet/standard/threading/cancellation-in-managed-threads) 上的在线文档。

**14.T19 什么是线程信号？**

**答案：**

考虑一个场景，其中一个线程等待直到收到另一个线程的通知。这被称为*线程信号*。你经常会看到在线程交互或线程信号的上下文中使用 `Mutex`、`Semaphore`（在 Windows 上）和 `EventWaitHandle`（在 Windows 上）。

**作者注：** 本章已经非常庞大。这里我简要介绍了线程同步。但对 `Semaphore` 和 `EventWaitHandle` 的详细讨论超出了本书的范围。

## 编程技能

通过以下问题，你可以测试自己在 C# 中的编程技能。请注意，如果我没有提及命名空间，则假定程序的所有部分都属于同一个命名空间。



### 基本概念

**14.P1 预测以下代码段的输出：**

```
Thread.CurrentThread.Name = "main";
Console.WriteLine($"The {Thread.CurrentThread.Name} thread has started.");
Thread threadOne = new(Sample.ExecuteMethod1);
threadOne.Name = "thread-one";
Thread threadTwo = new(Sample.ExecuteMethod2);
threadTwo.Name = "thread-two";
Console.WriteLine($"Starting {threadOne.Name} shortly.");
// threadOne starts
threadOne.Start();
Console.WriteLine($"Starting {threadTwo.Name} shortly.");
// threadTwo starts
threadTwo.Start();
Console.WriteLine("Control comes at the end of the Main method.");
class Sample
{
public static void ExecuteMethod1()
{
for (int i = 0; i < 5; i++)
{
Console.WriteLine($"The
{Thread.CurrentThread.Name} from ExecuteMethod1
prints {i}");
}
}
public static void ExecuteMethod2()
{
for (int i = -5; i < 0; i++)
{
Console.WriteLine($"The
{Thread.CurrentThread.Name} from ExecuteMethod2
prints {i}");
}
}
}
```

**答案：**

这段代码可以编译并成功运行，但你无法预测其输出。以下是我第一次执行该程序时的一些示例输出：

```
The main thread has started.
Starting thread-one shortly.
Starting thread-two shortly.
Control comes at the end of the Main method.
The thread-one from ExecuteMethod1 prints 0
The thread-one from ExecuteMethod1 prints 1
The thread-one from ExecuteMethod1 prints 2
The thread-one from ExecuteMethod1 prints 3
The thread-one from ExecuteMethod1 prints 4
The thread-two from ExecuteMethod2 prints -5
The thread-two from ExecuteMethod2 prints -4
The thread-two from ExecuteMethod2 prints -3
The thread-two from ExecuteMethod2 prints -2
The thread-two from ExecuteMethod2 prints -1
```

以下是我多次执行该程序后的另一组输出：

```
The main thread has started.
Starting thread-one shortly.
Starting thread-two shortly.
The thread-one from ExecuteMethod1 prints 0
The thread-one from ExecuteMethod1 prints 1
The thread-one from ExecuteMethod1 prints 2
The thread-one from ExecuteMethod1 prints 3
The thread-one from ExecuteMethod1 prints 4
Control comes at the end of the Main method.
The thread-two from ExecuteMethod2 prints -5
The thread-two from ExecuteMethod2 prints -4
The thread-two from ExecuteMethod2 prints -3
The thread-two from ExecuteMethod2 prints -2
The thread-two from ExecuteMethod2 prints -1
```

**分析：**

我展示了两种可能的输出，但在你的情况下，输出可能仍然不同。这在线程编程中很常见，因为你的操作系统会根据设计进行上下文切换。稍后你将看到，可以使用一些特殊机制来控制执行顺序。

我还想让你注意，以下几行代码是等价的：

```
Thread threadOne = new(Sample.ExecuteMethod1);
// 等同于
// Thread threadOne = new Thread(Sample.ExecuteMethod1);
// 也等同于
// Thread threadOne = new Thread(new ThreadStart(Sample.ExecuteMethod1));
```

**注意要点**

在许多上下文中（尤其是在 UI 应用程序中），你会看到术语*工作线程*。它用于描述与当前线程不同的另一个线程。从技术上讲，它是一个在后台运行的线程，尽管没有人声称这是其真正的定义。在 C# 的上下文中，微软是这样说的：默认情况下，.NET 程序启动时只有一个线程，通常称为*主线程*。然而，程序可以创建额外的线程来与主线程并行或并发地执行代码。这些线程通常被称为*工作线程*。（参见 [`https://docs.microsoft.com/en-us/dotnet/standard/threading/threads-and-threading`](https://docs.microsoft.com/en-us/dotnet/standard/threading/threads-and-threading)。）

### 理解 `Join()` 方法

**14.P2 预测以下代码段的输出：**

```
Thread.CurrentThread.Name = "main";
Console.WriteLine($"The {Thread.CurrentThread.Name} thread has started.");
Thread threadOne = new(Sample.ExecuteMethod1);
threadOne.Name = "thread-one";
Thread threadTwo = new(Sample.ExecuteMethod2);
threadTwo.Name = "thread-two";
Console.WriteLine($"Starting {threadOne.Name} shortly.");
// threadOne starts
threadOne.Start();
Console.WriteLine($"Starting {threadTwo.Name} shortly.");
// threadTwo starts
threadTwo.Start();
// Waiting for threadOne to finish
threadOne.Join();
// Waiting for threadtwo to finish
threadTwo.Join();
Console.WriteLine("Control comes at the end of the Main method.");
class Sample
{
public static void ExecuteMethod1()
{
for (int i = 0; i < 5; i++)
{
Console.WriteLine($"The
{Thread.CurrentThread.Name} from ExecuteMethod1
prints {i}");
Thread.Sleep(1);
}
}
public static void ExecuteMethod2()
{
for (int i = -5; i < 0; i++)
{
Console.WriteLine($"The
{Thread.CurrentThread.Name} from ExecuteMethod2
prints {i}");
Thread.Sleep(1);
}
}
}
```

**答案：**

这段代码可以编译并成功运行。以下是一些可能的输出：

```
The main thread has started.
Starting thread-one shortly.
Starting thread-two shortly.
The thread-one from ExecuteMethod1 prints 0
The thread-one from ExecuteMethod1 prints 1
The thread-two from ExecuteMethod2 prints -5
The thread-one from ExecuteMethod1 prints 2
The thread-one from ExecuteMethod1 prints 3
The thread-two from ExecuteMethod2 prints -4
The thread-one from ExecuteMethod1 prints 4
The thread-two from ExecuteMethod2 prints -3
The thread-two from ExecuteMethod2 prints -2
The thread-two from ExecuteMethod2 prints -1
Control comes at the end of the Main method.
```

以下是另一组可能的输出：

```
The main thread has started.
Starting thread-one shortly.
Starting thread-two shortly.
The thread-one from ExecuteMethod1 prints 0
The thread-one from ExecuteMethod1 prints 1
The thread-one from ExecuteMethod1 prints 2
The thread-two from ExecuteMethod2 prints -5
The thread-one from ExecuteMethod1 prints 3
The thread-two from ExecuteMethod2 prints -4
The thread-one from ExecuteMethod1 prints 4
The thread-two from ExecuteMethod2 prints -3
The thread-two from ExecuteMethod2 prints -2
The thread-two from ExecuteMethod2 prints -1
Control comes at the end of the Main method.
```

**解释：**

该程序最重要的变化是，在每个可能的输出末尾，你都会看到 `Control comes at the end of the Main method.` 这一行。

让我们来研究一下，并将此程序与第一个演示进行比较。在第一个演示中，你看到 `main` 线程在生成的线程之前完成。但在实际应用中，你可能不希望父线程在子线程之前完成。

在简单场景中，你可以使用 `Sleep(int millisecondsTimeout)` 方法。它是一个 `static` 方法，并且经常被使用。它会使当前正在执行的线程暂停指定的时间。`int` 参数提示你需要传递毫秒作为参数。因此，如果你希望当前线程暂停 1 秒，可以将 `1000` 作为参数传递给 `Sleep` 方法。但 `Sleep` 方法不如 `Join()` 方法有效，`Join()` 也定义在 `Thread` 类中。这是因为 `Join()` 方法可以帮助你阻塞一个线程，直到另一个线程完成其执行。在下面的演示中，我使用了这个方法，你看到了以下带有注释的代码行：

```
// 等待 threadOne 完成
threadOne.Join();
// 等待 threadTwo 完成
threadTwo.Join();
```

我将这些语句写在了 `Main()` 方法内部。因此，一旦原始线程执行到这些语句，它就会等待 `threadOne` 和 `threadTwo` 完成它们的工作，并有效地加入这些子线程的执行。我在 `Sample` 类的方法中使用了 sleep 语句，让它们暂停一小段时间。这有助于你轻松地在此程序中可视化多线程的效果。



### 处理参数化方法

**14.P3 你能编译以下代码吗？**

```
Thread.CurrentThread.Name = "main";
Console.WriteLine($"The {Thread.CurrentThread.Name} thread has started.");
Thread threadOne = new(Sample.ExecuteMethod1);
threadOne.Name = "thread-one";
Thread threadThree = new(Sample.ExecuteMethod3);
threadThree.Name = "thread-three";
Console.WriteLine($"Starting {threadOne.Name} shortly.");
// threadOne 启动
threadOne.Start();
Console.WriteLine($"Starting {threadThree.Name} shortly.");
// threadThree 启动
threadThree.Start(25);
// 等待 threadOne 完成
threadOne.Join();
// 等待 threadTwo 完成
threadThree.Join();
Console.WriteLine("End of the Main method.");
class Sample
{
public static void ExecuteMethod1()
{
for (int i = 0; i < 5; i++)
{
Console.WriteLine($"The
{Thread.CurrentThread.Name} from ExecuteMethod1
prints {i}");
Thread.Sleep(1);
}
}
public static void ExecuteMethod3(object? number)
{
int upperLimit = Convert.ToInt32(number);
for (int i = upperLimit-3; i < upperLimit; i++)
{
Console.WriteLine($"The
{Thread.CurrentThread.Name} from ExecuteMethod3
prints {i}");
Thread.Sleep(1);
}
}
}
```

**答案：**

是的，这段代码可以成功编译并运行。以下是可能的输出结果：

```
The main thread has started.
Starting thread-one shortly.
Starting thread-three shortly.
The thread-one from ExecuteMethod1 prints 0
The thread-one from ExecuteMethod1 prints 1
The thread-one from ExecuteMethod1 prints 2
The thread-one from ExecuteMethod1 prints 3
The thread-three from ExecuteMethod3 prints 22
The thread-one from ExecuteMethod1 prints 4
The thread-three from ExecuteMethod3 prints 23
The thread-three from ExecuteMethod3 prints 24
End of the Main method.
```

**解释：**

在前面的案例中，你已经看到了 `ThreadStart` 委托的用法。因此，你无法处理接受参数的方法。但带参数的方法在编程中非常常见。所以，这次你将看到 `ParameterizedThreadStart` 委托的使用。

感到困惑？好吧，让我从 Visual Studio IDE 中检索 `ParameterizedThreadStart` 委托的定义。如下所示：

```
//
// 摘要:
//     表示在 System.Threading.Thread 上执行的方法。
//
// 参数:
//   obj:
//     一个包含线程过程数据的对象。
public delegate void ParameterizedThreadStart(object? obj);
```

你可以看到这个委托接受一个 `object` 参数，并且其返回类型是 `void`。由于参数是 `object`，只要你能正确地将它转换为合适的类型，就可以将其用于任何类型。

现在你明白了 `ExecuteMethod3` 匹配这个委托的签名。因此，除了编写简写版本：

```
Thread threadThree = new(Sample.ExecuteMethod3);
```

你也可以编写以下代码：

```
Thread threadThree = new Thread(new
ParameterizedThreadStart(Sample.ExecuteMethod3)); // 正确
```

**14.P4 假设在前面的程序（** **14.P3** **）中，我将下面这一行：**

```
Thread threadThree = new(Sample.ExecuteMethod3);
```

**替换为下面这一行：**

```
Thread threadThree = new Thread(new
ThreadStart(Sample.ExecuteMethod3));
```

**现在你能编译这段代码吗？**

**答案：**

不能。你会收到以下编译时错误：

```
CS0123   “ExecuteMethod3”没有与委托“ThreadStart”匹配的重载
```

**解释：**

这个错误不言自明。`ExecuteMethod1` 匹配 `ThreadStart` 委托的签名，但 `ExecuteMethod3` 不匹配。由于 `ExecuteMethod3` 接受一个参数，你需要使用（或匹配）`ParameterizedThreadStart` 委托。

**14.P5 你能编译以下代码吗？**

```
Thread.CurrentThread.Name = "main";
Console.WriteLine($"The {Thread.CurrentThread.Name} thread has started.");
Thread threadOne = new(Sample.ExecuteMethod1);
threadOne.Name = "thread-one";
Thread threadFour= new(Sample.ExecuteMethod4);
threadFour.Name = "thread-four";
Console.WriteLine($"Starting {threadOne.Name} shortly.");
// threadOne 启动
threadOne.Start();
Console.WriteLine($"Starting {threadFour.Name} shortly.");
// threadFour 启动
threadFour.Start(new Boundaries(7, 11));
// 等待 threadOne 完成
threadOne.Join();
// 等待 threadTwo 完成
threadFour.Join();
Console.WriteLine("End of the Main method.");
class Boundaries
{
public int lowerLimit;
public int upperLimit;
public Boundaries(int lower, int upper)
{
lowerLimit = lower;
upperLimit = upper;
}
}
class Sample
{
public static void ExecuteMethod1()
{
for (int i = 0; i < 5; i++)
{
Console.WriteLine($"The
{Thread.CurrentThread.Name} from ExecuteMethod1
prints {i}");
Thread.Sleep(1);
}
}
public static void ExecuteMethod4(object? limits)
{
Boundaries? boundaries = limits as Boundaries;
if (boundaries != null)
{
int lowerLimit = boundaries.lowerLimit;
int upperLimit = boundaries.upperLimit;
if (lowerLimit <= upperLimit)
{
for (int i = lowerLimit; i < upperLimit; i++)
{
Console.WriteLine($"The
{Thread.CurrentThread.Name} from
ExecuteMethod4 prints {i}");
Thread.Sleep(1);
}
}
else
{
Console.WriteLine("The lower limit cannot be
greater than the upper limit.");
}
}
}
}
```

**答案：**

是的，这段代码可以成功编译并运行。以下是可能的输出结果：

```
The main thread has started.
Starting thread-one shortly.
Starting thread-four shortly.
The thread-one from ExecuteMethod1 prints 0
The thread-four from ExecuteMethod4 prints 7
The thread-one from ExecuteMethod1 prints 1
The thread-four from ExecuteMethod4 prints 8
The thread-four from ExecuteMethod4 prints 9
The thread-one from ExecuteMethod1 prints 2
The thread-four from ExecuteMethod4 prints 10
The thread-one from ExecuteMethod1 prints 3
The thread-one from ExecuteMethod1 prints 4
End of the Main method.
```

**附加说明：**

你可以看到有一个名为 `Boundaries` 的类。我创建了它的一个实例，并传入了 7 和 11 作为参数。类似地，你可以传递任意数量的参数来构造一个对象，然后将其传递给匹配 `ParameterizedThreadStart` 委托的方法。

与 `ExecuteMethod1` 相比，`ExecuteMethod4` 稍微大一些。这是因为我已经添加了一个防护措施来阻止一些无效数据。所以，如果你在输出中写入类似这样的代码：

```
threadFour.Start(new Boundaries(17, 11)); // 无效输入
```

你会看到下面这一行：

```
The lower limit cannot be greater than the upper limit.
```



### 使用 `Lambdas`

**14.P6 你能编译以下代码吗？**

```
Console.WriteLine("Handling a method(using lambda expression)
that accepts a parameter and returns an
int.");
Console.WriteLine("Running this method in a different thread.");
Thread.CurrentThread.Name = "main";
int input = 0; // A initial value
Console.WriteLine($"The initial value of the input is {input}");
Console.WriteLine($"Inside the {Thread.CurrentThread.Name}
thread, the ManagedThreadId is
{Environment.CurrentManagedThreadId}");
Thread threadOne = new(
(a) =>
{
Console.WriteLine($"The
{Thread.CurrentThread.Name} is executing now.");
// Do some activity if required
try
{
int temp = Convert.ToInt32(a);
input = temp + 5;
}
catch (Exception e)
{
Console.WriteLine($"Exception:{e}");
}
}
);
threadOne.Name = "thread-one";
Console.WriteLine($"Starting {threadOne.Name} shortly.");
// threadOne starts
threadOne.Start(10);
// Waiting for threadOne to finish
threadOne.Join();
Console.WriteLine($"The current value of the input is {input}");
Console.WriteLine($"End of the {Thread.CurrentThread.Name} thread.");
```

**答案：**

是的，这段代码可以成功编译并运行。以下是输出结果：

```
Handling a method(using lambda expression) that accepts a
parameter and returns an int.
Running this method in a different thread.
The initial value of the input is 0
Inside the main thread, the ManagedThreadId is 1
Starting thread-one shortly.
The thread-one is executing now.
The current value of the input is 15
End of the main thread.
```

**解释：**

在前面的示例中，你看到了如何在不同的线程上运行方法。但这些方法的返回类型都是 `void`。本程序向你展示了一种处理具有非 `void` 返回类型的方法的方式。你可以看到，在此上下文中我使用了 lambda 表达式。

另一点是，虽然下面这行代码完全是可选的，但我希望你能看到 `ManagedThreadId` 的用法：

```
Console.WriteLine($"Inside the {Thread.CurrentThread.Name}
thread, the ManagedThreadId is
{Environment.CurrentManagedThreadId}");
```

如果不使用 `Environment.CurrentManagedThreadId`，而是使用 `Thread.CurrentThread.ManagedThreadId` 并编写如下代码：

```
Console.WriteLine($"Inside the {Thread.CurrentThread.Name}
thread, the ManagedThreadId is
{Thread.CurrentThread.ManagedThreadId}"); // 不推荐
```

你会在 Visual Studio 中看到一条消息，内容如下：

```
CA1840   Use 'Environment.CurrentManagedThreadId' instead of 'Thread.CurrentThread.ManagedThreadId'
```

这是因为微软表示 `System.Environment.CurrentManagedThreadId` 是 `Thread.CurrentThread.ManagedThreadId` 模式的一种紧凑且高效的替代方案。你可以参考此上下文中的在线链接：[`https://docs.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca1840`](https://docs.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca1840)。

**14.P7 你能编译以下代码吗？**

```
Thread.CurrentThread.Name = "main";
Console.WriteLine($"The {Thread.CurrentThread.Name} thread
with priority {Thread.CurrentThread.Priority} is
executing now.");
Thread threadOne = new(
() =>
{
Console.WriteLine($"The {Thread.CurrentThread.Name}
with priority {Thread.CurrentThread.Priority} is
executing now.");
for (int i = 0; i < 5; i++)
{
// Some code
}
Console.WriteLine($"The {Thread.CurrentThread.Name} is
about to finish.");
}
);
threadOne.Name = "thread-one";
threadOne.Priority = ThreadPriority.Highest;
Console.WriteLine($"Starting {threadOne.Name} shortly.");
// threadOne starts
threadOne.Start();
Thread.Sleep(1);
Console.WriteLine($"The end of the {Thread.CurrentThread.Name} thread.");
```

**答案：**

是的，这段代码可以成功编译并运行。以下是 `main` 线程在 `thread-one` 之前完成的一种可能输出：

```
The main thread with priority Normal is executing now.
Starting thread-one shortly.
The end of the main thread.
The thread-one with priority Highest is executing now.
The thread-one is about to finish.
```

以下是 `main` 线程在 `thread-one` 之后完成的另一种可能输出：

```
The main thread with priority Normal is executing now.
Starting thread-one shortly.
The thread-one with priority Highest is executing now.
The thread-one is about to finish.
The end of the main thread.
```

**解释：**

在撰写本文时，C# 中的线程可以具有以下优先级：`Lowest`、`BelowNormal`、`Normal`、`AboveNormal` 和 `Highest`。从这些可能的输出之一可以看出，尽管我将子线程的优先级设置得比主线程高，但并不能保证子线程会在主线程之前完成。可能还有其他几个因素决定了这个输出。

从概念上讲，优先级决定了线程获得 CPU 时间的频率。理论上，优先级较高的线程比优先级较低的线程获得更多的 CPU 时间，并且在抢占式调度中，它们可以抢占优先级较低的线程。实际上，你需要考虑许多其他因素。考虑一种情况：低优先级线程执行一个非常短的任务，而高优先级线程执行一个长时间运行的任务。尽管高优先级线程有更多机会完成其任务，但低优先级线程也有可能获得一次执行机会并立即完成。最后，操作系统如何实现任务调度也很重要，因为 CPU 分配也取决于此。这就是为什么你不应该完全依赖优先级来预测输出。

### 前台线程与后台线程

**14.P8 你能预测以下代码段的输出吗？**

```
Thread.CurrentThread.Name = "main thread";
Console.WriteLine($"The {Thread.CurrentThread.Name} is
executing now.");
Thread childThread = new(
() =>
{
for (int i = 0; i < 5; i++)
{
Console.WriteLine($"The
{Thread.CurrentThread.Name} prints {i}");
Thread.Sleep(500);
}
Console.WriteLine($"The {Thread.CurrentThread.Name} is
about to finish.");
}
);
childThread.Name = "child thread";
Console.WriteLine($"Starting a {childThread.Name} shortly.");
// threadOne starts
childThread.Start();
childThread.IsBackground = true;
Console.WriteLine($"The end of the {Thread.CurrentThread.Name}.");
```

**答案：**

这段代码可以成功编译并运行。以下是可能的一种输出：

```
The main thread is executing now.
Starting a child thread shortly.
The end of the main thread.
```

**解释：**

默认情况下，线程是前台线程。但我通过将 `IsBackground` 属性设置为 `true`，将子线程转换为后台线程。但是，如果你在此示例中注释掉下面这行代码，如下所示：

```
// childThread.IsBackground = true;
```

你可能会收到以下输出：

```
The main thread is executing now.
Starting a child thread shortly.
The end of the main thread.
The child thread  prints 0
The child thread  prints 1
The child thread  prints 2
The child thread  prints 3
The child thread  prints 4
The child thread is about to finish.
```

这告诉你，当你不将子线程（也称为工作线程）设置为后台线程时，它能够完成其任务。这是因为这次即使在主线程完成执行后，它也能继续执行任务。

显然，如果你添加 `childThread.Join();` 这一行，主线程将等待子线程完成。



### 理解线程同步

**14.P9 你能预测以下代码段的输出吗？**

```
Console.WriteLine("Exploring a non-synchronized version.****");
Thread.CurrentThread.Name = "main thread";
Console.WriteLine($"The {Thread.CurrentThread.Name} is executing now.");
SharedResource sharedObject = new();
Thread threadOne = new(sharedObject.ExecuteSharedMethod);
threadOne.Name = "Child thread-1";
Thread threadTwo = new(sharedObject.ExecuteSharedMethod);
threadTwo.Name = "Child thread-2";
// 子线程-1 启动。
threadOne.Start();
// 子线程-2 启动。
threadTwo.Start();
// 等待子线程-1 结束。
threadOne.Join();
// 等待子线程-2 结束。
threadTwo.Join();
Console.WriteLine($"The {Thread.CurrentThread.Name} is about to finish.");
class SharedResource
{
public void ExecuteSharedMethod()
{
Console.WriteLine(Thread.CurrentThread.Name + " has
entered the shared location.");
Thread.Sleep(1000);
Console.WriteLine(Thread.CurrentThread.Name + " exits.");
}
}
```

**答案：**

这段代码可以编译并成功运行，但你无法预测输出消息的顺序。以下是可能的输出之一：

```
Exploring a non-synchronized version.****
The main thread is executing now.
Child thread-1 has entered the shared location.
Child thread-2 has entered the shared location.
Child thread-1 exits.
Child thread-2 exits.
The main thread is about to finish.
```

**作者注：** 在你的系统中，每次运行此输出都可能不同。要获得相同的输出，你可能需要多次执行该应用程序。

**注意要点**

从这段输出可以看出，`Child thread-2` 在 `Child thread-1` 完成执行之前就进入了共享位置。当你处理共享数据时，这种情况很危险。为什么？例如，假设一个线程正在写入某些数据，而另一个线程正在读取这些数据。结果，你可能会得到不一致的结果。

**14.P10 预测以下代码段的输出：**

```
Console.WriteLine("Exploring a synchronized version.");
Thread.CurrentThread.Name = "main thread";
Console.WriteLine($"The {Thread.CurrentThread.Name} is executing now.");
SharedResource sharedObject = new();
Thread threadOne = new(sharedObject.ExecuteSharedMethod);
threadOne.Name = "Child thread-1";
Thread threadTwo = new(sharedObject.ExecuteSharedMethod);
threadTwo.Name = "Child thread-2";
Random random = new();
if (random.Next() % 2 == 0)
{
// 子线程-1 启动。
threadOne.Start();
// 子线程-2 启动。
threadTwo.Start();
}
else
{
// 子线程-2 启动。
threadTwo.Start();
// 子线程-1 启动。
threadOne.Start();
}
// 等待子线程-1 结束。
threadOne.Join();
// 等待子线程-2 结束。
threadTwo.Join();
Console.WriteLine($"The {Thread.CurrentThread.Name} is about to finish.");
class SharedResource
{
private readonly object myLock = new();
public void ExecuteSharedMethod()
{
lock (myLock)
{
Console.WriteLine($"{Thread.CurrentThread.Name} has
entered the shared location.");
Thread.Sleep(1000);
Console.WriteLine($"{Thread.CurrentThread.Name} exits.");
}
}
}
```

**答案：**

这段代码可以编译并成功运行。以下是可能的输出之一：

```
Exploring a synchronized version.
The main thread is executing now.
Child thread-1 has entered the shared location.
Child thread-1 exits.
Child thread-2 has entered the shared location.
Child thread-2 exits.
The main thread is about to finish.
```

以下是另一种可能的输出：

```
Exploring a synchronized version.
The main thread is executing now.
Child thread-2 has entered the shared location.
Child thread-2 exits.
Child thread-1 has entered the shared location.
Child thread-1 exits.
The main thread is about to finish.
```

**解释：**

现在你看到了一个同步的程序。从这段输出可以看出，一旦一个线程进入共享位置并完成其工作，其他线程就无法再进入该位置。我引入了一个随机数生成器，以向你展示 `Child thread-1` 或 `Child thread-2` 都有可能首先进入共享位置。

**14.P11 在前一个程序（14.P10）中，如果你将以下代码块：**

```
lock (myLock)
{
Console.WriteLine($"{Thread.CurrentThread.Name} has entered
the shared location.");
Thread.Sleep(1000);
Console.WriteLine($"{Thread.CurrentThread.Name} exits.");
}
```

**替换为以下代码块：**

```
try
{
Monitor.Enter(myLock);
Console.WriteLine($"{Thread.CurrentThread.Name} has entered
the shared location.");
Thread.Sleep(1000);
Console.WriteLine($"{Thread.CurrentThread.Name} exits.");
}
finally
{
Monitor.Exit(myLock);
}
```

**输出会有什么变化？**

**答案：**

你会看到等效的代码。`Monitor` 类的成员也用于实现同步。你在 14.P10 中已经看到了 `lock` 的用法。因此，你明白它是 `Monitor` 的 `Entry` 和 `Exit` 方法结合 `try` 和 `finally` 块的快捷方式。

**注意要点**

`Monitor` 类有一些有用的方法。例如，在这个类中，你可以看到许多其他方法，如 `Pulse`、`PulseAll`、`Wait` 和 `TryEnter`。其中一些方法还有不同的重载版本。以下是其中一些方法的简单描述：

- `Wait()`：使用此方法，一个线程可以等待其他线程的通知。
- `Pulse()`：使用此方法，一个线程可以向另一个线程发送通知。
- `PulseAll()`：使用此方法，一个线程可以通知进程内的所有其他线程。
- `TryEnter(object obj)`：如果调用线程能够获得所需对象的独占锁，此方法返回布尔值 `true`；否则，它将返回 `false`。使用此方法的不同重载版本，你可以指定一个时间限制，在此时间内尝试获取所需对象的独占锁。



### 探索死锁

**14.P12 以下代码能编译吗？**

```
Console.WriteLine("探索潜在的死锁情况。");
Thread.CurrentThread.Name = "主线程";
Console.WriteLine("主线程已启动。");
SharedResource sharedObject = new();
Thread threadOne = new (sharedObject.MethodOne);
threadOne.Name = "子线程-1";
Thread threadTwo = new (sharedObject.MethodTwo);
threadTwo.Name = "子线程-2";
// 子线程-1 启动。
threadOne.Start();
// 子线程-2 启动。
threadTwo.Start();
// 等待子线程-1 结束。
threadOne.Join();
// 等待子线程-2 结束。
threadTwo.Join();
Console.WriteLine($"当前线程 {Thread.CurrentThread.Name} 已退出。");
class SharedResource
{
private object firstLock = new();
private object secondLock = new();
public void MethodOne()
{
lock (firstLock)
{
Console.WriteLine($"{Thread.CurrentThread.Name}
进入 MethodOne(第一部分)。");
Console.WriteLine($"{Thread.CurrentThread.Name}
退出 MethodOne(第一部分)。");
lock (secondLock)
{
Console.WriteLine($"{Thread.CurrentThread.Name}
已进入 MethodOne(第二部分)。");
Thread.Sleep(500);
Console.WriteLine($"{Thread.CurrentThread.Name}
退出 MethodOne(第二部分)。");
}
}
}
public void MethodTwo()
{
lock (secondLock)
{
Console.WriteLine($"{Thread.CurrentThread.Name}
进入 MethodTwo(第一部分)。");
Console.WriteLine($"{Thread.CurrentThread.Name}
退出 MethodTwo(第一部分)。");
lock (firstLock)
{
Console.WriteLine($"{Thread.CurrentThread.Name}
已进入 MethodTwo(第二部分)。");
Thread.Sleep(500);
Console.WriteLine($"{Thread.CurrentThread.Name}
退出 MethodTwo(第二部分)。");
}
}
}
}
```

**答案：**

这段代码可以编译。以下是可能的输出结果：

```
探索潜在的死锁情况。
主线程已启动。
子线程-1 进入 MethodOne(第一部分)。
子线程-1 退出 MethodOne(第一部分)。
子线程-1 已进入 MethodOne(第二部分)。
子线程-1 退出 MethodOne(第二部分)。
子线程-2 进入 MethodTwo(第一部分)。
子线程-2 退出 MethodTwo(第一部分)。
子线程-2 已进入 MethodTwo(第二部分)。
子线程-2 退出 MethodTwo(第二部分)。
主线程现在退出。
```

但当你运行此程序时，它可能会挂起（或冻结）。当程序挂起时，你只会在输出中看到以下行：

```
探索潜在的死锁情况。
主线程已启动。
子线程-1 进入 MethodOne(第一部分)。
子线程-1 退出 MethodOne(第一部分)。
子线程-2 进入 MethodTwo(第一部分)。
子线程-2 退出 MethodTwo(第一部分)。
```

**作者注：** 第一次运行时你可能不会遇到死锁。但持续执行程序，总会出现你一定会看到死锁的情况。在我的电脑上，平均每运行 10 次能看到 1 到 2 次。但当我将 `Thread.Sleep(500);` 替换为 `Thread.Yield();` 时，死锁出现得更加频繁。

**调查：**

一旦遇到死锁，请转到**调试**菜单并单击**全部中断**。现在分析线程窗口。（你可以在 Visual Studio 中通过选择“调试”菜单，指向“窗口”，然后选择“线程”来打开线程窗口。）参见图 14-2，并注意此图中的箭头。请注意，你电脑上的线程 ID 可能不同。从该图中，你可以看到以下内容：

![](img/527480_1_En_14_Fig2_HTML.jpg)

一个标记为“线程”的页面。下方是一个 7 列 6 行的表格。列标题为 ID、托管 ID、类别、名称和位置。第五行条目 21796、11、工作线程、子线程 1 被高亮显示。两个箭头指向“位置”列下展开的 14.P12.dll!SharedResource.MethodOne 和 MethodTwo 条目。

图 14-2

死锁情况：线程 15808 正在等待线程 21796 释放锁，反之亦然

```
子线程-1(ID 21796) 正在等待线程 15808 持有的锁，即等待子线程-2
```

以及以下内容：

```
子线程-2(ID 15808) 正在等待线程 21796 持有的锁，即等待子线程-1
```



### 使用线程池

**14.P13 你能编译以下代码吗？**

```
Thread.CurrentThread.Name = "main";
Console.WriteLine($"The {Thread.CurrentThread.Name} thread has started.");
Thread threadOne = new(Sample.ExecuteMethod1);
threadOne.Name = "thread-one";
Console.WriteLine($"Starting {threadOne.Name} shortly.");
// threadOne 启动
threadOne.Start();
ThreadPool.QueueUserWorkItem(Sample.ExecuteMethod3);
Console.WriteLine("Control comes at the end of the Main method.");
class Sample
{
public static void ExecuteMethod1()
{
for (int i = 0; i < 5; i++)
{
Console.WriteLine($"The
{Thread.CurrentThread.Name} from ExecuteMethod1
prints {i}");
Thread.Sleep(1);
}
}
public static void ExecuteMethod3(object? number)
{
int upperLimit = Convert.ToInt32(number);
for (int i = upperLimit - 3; i < upperLimit; i++)
{
Console.WriteLine($"The
{Thread.CurrentThread.Name} from ExecuteMethod3
prints {i}");
Thread.Sleep(1);
}
}
}
```

**答案：**

是的，这段代码可以成功编译并运行。以下是可能的输出结果：

```
The main thread has started.
Starting thread-one shortly.
Control comes at the end of the Main method.
The thread-one from ExecuteMethod1 prints 0
The thread-one from ExecuteMethod1 prints 1
The thread-one from ExecuteMethod1 prints 2
The thread-one from ExecuteMethod1 prints 3
The .NET ThreadPool Worker from ExecuteMethod3 prints -3
The .NET ThreadPool Worker from ExecuteMethod3 prints -2
The thread-one from ExecuteMethod1 prints 4
The .NET ThreadPool Worker from ExecuteMethod3 prints -1
```

**解释：**

在 14.T13 中，你已经了解了 `ThreadPool` 类的用途。为了避免直接创建线程，你可以使用这个内置类。这个类有助于在你的应用程序中维持最佳的线程数量。

通过进一步研究，你会发现 `ThreadPool` 是一个包含一些 `static` 方法的静态类。其中许多方法也有重载版本。为了方便你快速参考，我附上了 Visual Studio IDE 的部分截图，该截图一目了然地展示了 `ThreadPool` 类中的方法（见图 14-3）。

![](img/527480_1_En_14_Fig3_HTML.jpg)

一段 31 行的代码，列出了线程池类中的函数。其中一些包括：绑定句柄、获取可用线程、获取最大线程数、排队用户工作项等等。使用到的一些方法是：等待回调和等待句柄。

图 14-3

来自 Visual Studio 2022 IDE 的 `ThreadPool` 类截图

在这个程序中，我们的重点是 `QueueUserWorkItem` 方法。从之前的截图中可以注意到，该方法有以下三个重载版本：

```
public static bool QueueUserWorkItem(WaitCallback callBack);
public static bool QueueUserWorkItem(WaitCallback callBack,
object? state);
public static bool QueueUserWorkItem(Action
callBack, Tstate state, bool preferLocal);
```

现在，为了查看该方法的详细信息，让我们展开它的第一个重载版本。你会注意到以下内容：

```
// 摘要:
//     将方法排入队列以便执行。当线程池线程变为可用时，
//     该方法将执行。
//
// 参数:
//   callBack:
//     一个 System.Threading.WaitCallback，表示要执行的方法。
//
// 返回结果:
//     如果方法成功排入队列，则为 true；
//     如果工作项无法排入队列，则引发
//     System.NotSupportedException。
//
// 此处省略了异常和其他详细信息
public static bool QueueUserWorkItem(WaitCallback callBack);
```

如果你进一步研究该方法的参数，你会发现 `WaitCallBack` 是一个委托，其描述如下：

```
//
// 摘要:
//     表示将由线程池线程执行的回调方法。
//
// 参数:
//   state:
//     一个包含供回调方法使用的信息的对象。
public delegate void WaitCallback(object? state);
```

现在你明白了 `ExecuteMethod3()` 与此委托签名匹配。因此，你可以在程序中使用以下代码行：

```
ThreadPool.QueueUserWorkItem(Sample.ExecuteMethod3);
```

或者使用以下代码：

```
ThreadPool.QueueUserWorkItem(new WaitCallback( Sample.ExecuteMethod3));
```

其余代码很容易理解。*你可以看到，为了运行* `ExecuteMethod1` *方法，我创建了一个线程，但对于* `ExecuteMethod3` *方法，我使用了池化线程。*

由于你没有为 `ExecuteMethod3` 传递任何参数，它默认将 0 作为参数。你可以通过使用以下代码行来测试这一点：

```
Console.WriteLine(Convert.ToInt32(null)); // 输出 0
```

但如果你想传递任何其他有效参数，可以在程序中使用重载版本：

```
public static bool QueueUserWorkItem(WaitCallback callBack, object? state);
```

并将以下代码行：

```
ThreadPool.QueueUserWorkItem(Sample.ExecuteMethod3);
```

替换为如下不同的内容：

```
ThreadPool.QueueUserWorkItem(Sample.ExecuteMethod3,10);
```

以下是此更改的一些示例输出（注意加粗部分的更改）：

```
The main thread has started.
Starting thread-one shortly.
Control comes at the end of the Main method.
The thread-one from ExecuteMethod1 prints 0
The .NET ThreadPool Worker from ExecuteMethod3 prints 7
The .NET ThreadPool Worker from ExecuteMethod3 prints 8
The thread-one from ExecuteMethod1 prints 1
The .NET ThreadPool Worker from ExecuteMethod3 prints 9
The thread-one from ExecuteMethod1 prints 2
The thread-one from ExecuteMethod1 prints 3
The thread-one from ExecuteMethod1 prints 4
```

**14.P14 你能编译以下代码吗？**

```
Thread.CurrentThread.Name = "main";
Console.WriteLine($"The {Thread.CurrentThread.Name} thread has started.");
ThreadPool.QueueUserWorkItem(new WaitCallback(Sample.ExecuteMethod));
Console.WriteLine("Control comes at the end of the Main method.");
class Sample
{
public static void ExecuteMethod()
{
// 一些代码
}
}
```

**答案：**

不能。你将收到以下编译时错误：

CS0123 没有与委托 'WaitCallback' 匹配的 'ExecuteMethod' 重载

**解释：**

如果需要，请再次查看 14.P13 的解释。请注意，在此程序中，委托签名与方法签名不匹配。



### 托管线程取消

**14.P15 你能编译以下代码吗？（如有必要，可借助注释。）**

```
Thread.CurrentThread.Name = "main";
Console.WriteLine($"The {Thread.CurrentThread.Name} thread has started.");
CancellationTokenSource cts = new();
Thread threadThree = new(Sample.ExecuteMethod3);
threadThree.Name = "thread-three";
Console.WriteLine($"Starting {threadThree.Name} shortly.");
// threadThree 启动
threadThree.Start(cts.Token);
// 让 threadThree 运行一段时间
Thread.Sleep(1000);
Console.WriteLine("About to set the cancellation request.");
cts.Cancel();
Thread.Sleep(1000);
// CancellationTokenSource 实现了 IDisposable
// 因此，我们可以调用 Dispose() 方法
cts.Dispose();
Console.WriteLine("Control comes at the end of the Main method.");
class Sample
{
public static void ExecuteMethod3(object? token)
{
CancellationToken cToken = (CancellationToken)token;
for (int i = 0; i < 100000; i++)
{
if (cToken.IsCancellationRequested)
{
Console.WriteLine($"\tThe
{Thread.CurrentThread.Name} was executing
ExecuteMethod3.");
Console.WriteLine($"\tIn iteration {i+1},
the cancellation has been requested.");
// 一些清理操作
break;
}
// SpinWait 使线程等待由 iterations 参数
// 定义的次数。
Thread.SpinWait(500000);
}
}
}
```

**答案：**

是的，这段代码可以成功编译和运行。以下是可能的输出：

```
The main thread has started.
Starting thread-three shortly.
About to set the cancellation request.
The thread-three was executing ExecuteMethod3.
In iteration 33, the cancellation has been requested.
Control comes at the end of the Main method.
```

**附加说明：**

请注意以下几点：

*   你已经看到可以取消正在运行的线程。从 .NET 4 开始，这是取消正在运行线程的推荐方法。在 14.T18 中，你已经看到 `Thread.Abort()` 现已过时。

*   你现在已经熟悉了 `ThreadPool` 类。因此，你可以将以下代码：

    ```
    Thread threadThree = new(Sample.ExecuteMethod3);
    threadThree.Name = "thread-three";
    Console.WriteLine($"Starting {threadThree.Name}
    shortly.");
    // threadThree 启动
    threadThree.Start(cts.Token);
    // 让 threadThree 运行一段时间
    Thread.Sleep(1000);
    ```

    替换为以下代码以获得类似的结果：

*   在这种情况下，你会看到类似如下的输出（注意粗体部分的变化）：

    ```
    The main thread has started.
    About to set the cancellation request.
    The .NET ThreadPool Worker was executing ExecuteMethod3.
    In iteration 25, the cancellation has been requested.
    Control comes at the end of the Main method .
    ```

```
ThreadPool.QueueUserWorkItem(Sample.ExecuteMethod3,
cts.Token);
//ThreadPool.QueueUserWorkItem(new
//           WaitCallback(Sample.ExecuteMethod3),
//           cts.Token); // 也可以
Thread.Sleep(1000);
```

