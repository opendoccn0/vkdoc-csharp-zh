# 15. 多线程、并行与异步编程
没有人喜欢使用一个运行迟缓的应用程序。更没有人喜欢在应用程序中启动一个任务（可能是通过单击工具栏项触发的），却导致程序的其他部分无法尽可能快地响应。在 .NET（和 .NET Core）发布之前，构建具有执行多任务能力的应用程序通常需要编写使用 Windows 线程 API 的复杂 C++ 代码。值得庆幸的是，.NET/.NET Core 平台提供了多种方式，让你能够构建在独立执行路径上执行复杂操作的软件，而且痛苦点要少得多。

本章首先定义“多线程应用程序”的整体性质。接下来，你将了解自 .NET 1.0 以来就存在的原始线程命名空间，特别是 `System.Threading`。在这里，你将研究许多类型（`Thread`、`ThreadStart` 等），这些类型允许你显式创建额外的执行线程并同步共享资源，这有助于确保多个线程能够以非易失的方式共享数据。

本章的其余部分将探讨 .NET Core 开发人员可以用来构建多线程软件的三种较新技术，特别是任务并行库 (TPL)、并行 LINQ (PLINQ) 以及 C# 中新增的（自 C# 6 起）内在异步关键字（`async` 和 `await`）。正如你将看到的，这些特性可以极大地简化构建响应式多线程软件应用程序的方式。

## 进程/AppDomain/上下文/线程的关系
在第 14 章中，*线程*被定义为可执行应用程序内的一条执行路径。虽然许多 .NET Core 应用程序可以愉快且高效地过着单线程的生活，但程序集的主线程（当 `Main()` 执行时由运行时生成）可以随时创建辅助执行线程来执行额外的工作单元。通过创建额外的线程，你可以构建响应更快的应用程序（但不一定在单核机器上执行得更快）。

`System.Threading` 命名空间随 .NET 1.0 一起发布，并提供了一种构建多线程应用程序的方法。`Thread` 类可能是核心类型，因为它代表一个给定的线程。如果你想以编程方式获取对当前正在执行某个成员的线程的引用，只需调用静态的 `Thread.CurrentThread` 属性，如下所示：
```
static void ExtractExecutingThread()
{
// 获取当前正在执行此方法的线程。
Thread currThread = Thread.CurrentThread;
}
```
在 .NET Core 平台下，应用程序域和线程之间*没有*直接的一一对应关系。事实上，一个给定的 `AppDomain` 在任何时候都可以有多个线程在其中执行。当你想要以编程方式访问托管当前线程的 `AppDomain` 时，可以调用静态的 `Thread.GetDomain()` 方法，如下所示：
```
static void ExtractAppDomainHostingThread()
{
// 获取托管当前线程的 AppDomain。
AppDomain ad = Thread.GetDomain();
}
```
单个线程也可能在任何时候被移入特定的执行上下文，并且可能根据 CoreCLR 的意愿被重新定位到新的执行上下文中。当你想要获取线程当前正在执行的执行上下文时，可以使用静态的 `Thread.CurrentThread.ExecutionContext` 属性，如下所示：
```
static void ExtractCurrentThreadExecutionContext()
{
// 获取当前线程正在操作的执行上下文。
ExecutionContext ctx =
Thread.CurrentThread.ExecutionContext;
}
```
再次强调，CoreCLR 是负责将线程移入（和移出）执行上下文的实体。作为 .NET Core 开发人员，你通常可以愉快地忽略给定线程最终会出现在哪里。尽管如此，你应该了解获取这些底层原语的各种方法。

## 并发问题
多线程编程的众多“乐趣”（读作：痛点）之一，在于你几乎无法控制底层操作系统或 CoreCLR 如何使用其线程。例如，如果你编写了一段创建新执行线程的代码，你无法保证该线程会立即执行。相反，这样的代码只是指示操作系统/CoreCLR 尽快执行该线程（通常是在线程调度器有空处理它的时候）。

此外，鉴于线程可能会根据 CoreCLR 的需要在应用程序边界和上下文边界之间移动，你必须留意应用程序的哪些方面是*线程易变的*（例如，容易受到多线程访问的影响），以及哪些操作是*原子的*（线程易变操作是危险的！）。

为了说明这个问题，假设一个线程正在调用某个特定对象的方法。现在假设该线程被线程调度器指示暂停其活动，以允许另一个线程访问同一个对象的同一个方法。

如果原始线程尚未完全完成其操作，那么第二个进入的线程可能会看到一个处于部分修改状态的对象。此时，第二个线程基本上是在读取虚假数据，这必然会导致极其怪异（且难以发现）的 bug，这些 bug 甚至更难以重现和调试。

另一方面，原子操作在多线程环境中始终是安全的。遗憾的是，.NET Core 基类库中很少有保证是原子的操作。即使是给成员变量赋值这样的操作也不是原子的！除非 .NET Core 文档特别说明某个操作是原子的，否则你必须假定它是线程易变的，并采取预防措施。

### 线程同步的作用
至此，应该清楚多线程程序本身是相当不稳定的，因为众多线程可以（或多或少）同时对共享资源进行操作。为了保护应用程序的资源免受可能的破坏，.NET Core 开发者必须使用任意数量的线程同步原语（例如锁、监视器、`[Synchronization]` 特性或语言关键字支持）来控制正在执行的线程之间的访问。

尽管 .NET Core 平台无法完全消除构建健壮的多线程应用程序的困难，但这个过程已经大大简化了。通过使用 `System.Threading` 命名空间中定义的类型、任务并行库 (TPL) 以及 C# 的 `async` 和 `await` 语言关键字，你能够以最小的麻烦和干扰来处理多个线程。

在深入探讨 `System.Threading` 命名空间、TPL 以及 C# 的 `async` 和 `await` 关键字之前，你将首先研究如何使用 .NET Core 委托类型以异步方式调用方法。虽然自 .NET 4.6 以来，新的 C# `async` 和 `await` 关键字确实为异步委托提供了一种更简单的替代方案，但了解如何使用这种方法与代码交互仍然很重要（相信我；生产环境中有大量代码使用了异步委托）。

## System.Threading 命名空间
在 .NET 和 .NET Core 平台下，`System.Threading` 命名空间提供了许多类型，用于直接构建多线程应用程序。除了提供允许你与特定 CoreCLR 线程交互的类型之外，该命名空间还定义了允许访问 CoreCLR 维护的线程池的类型、一个简单的（非 GUI 基础的）`Timer` 类，以及许多用于提供对共享资源的同步访问的类型。表 15-1 列出了该命名空间的一些重要成员。（请务必查阅 .NET Core SDK 文档以获取完整详细信息。）

**表 15-1.** System.Threading 命名空间的核心类型

| 类型 | 含义 |
| --- | --- |
| `Interlocked` | 此类型为多个线程共享的变量提供原子操作。 |
| `Monitor` | 此类型使用锁和等待/信号提供线程对象的同步。C# 的 `lock` 关键字在底层使用了 `Monitor` 对象。 |
| `Mutex` | 此同步原语可用于应用程序域边界之间的同步。 |
| `ParameterizedThreadStart` | 此委托允许线程调用接受任意数量参数的方法。 |
| `Semaphore` | 此类型允许你限制可以同时访问某个资源或特定类型资源的线程数量。 |
| `Thread` | 此类型表示在 CoreCLR 内执行的线程。使用此类型，你可以在原始 AppDomain 中生成额外的线程。 |
| `ThreadPool` | 此类型允许你在给定进程中与 CoreCLR 维护的线程池进行交互。 |
| `ThreadPriority` | 此枚举表示线程的优先级级别（`Highest`、`Normal` 等）。 |
| `ThreadStart` | 此委托用于指定要为给定线程调用的方法。与 `ParameterizedThreadStart` 委托不同，`ThreadStart` 的目标必须始终具有相同的原型。 |
| `ThreadState` | 此枚举指定线程可能采用的有效状态（`Running`、`Aborted` 等）。 |
| `Timer` | 此类型提供了一种按指定时间间隔执行方法的机制。 |
| `TimerCallback` | 此委托类型与 `Timer` 类型结合使用。 |

## System.Threading.Thread 类

`System.Threading` 命名空间中最基础的类型是 `Thread`。该类封装了特定 `AppDomain` 内执行路径的面向对象包装器。此类型还定义了许多方法（包括静态方法和实例方法），允许你在当前 `AppDomain` 中创建新线程，以及挂起、停止和销毁特定线程。请参考表 15-2 中列出的核心静态成员。

**表 15-2** `Thread` 类型的关键静态成员

| 静态成员 | 含义 |
| --- | --- |
| `ExecutionContext` | 此只读属性返回与逻辑执行线程相关的信息，包括安全、调用、同步、本地化和事务上下文。 |
| `CurrentThread` | 此只读属性返回对当前正在运行线程的引用。 |
| `Sleep()` | 此方法将当前线程挂起指定的时间。 |

`Thread` 类还支持多个实例级成员，其中部分成员如表 15-3 所示。

**表 15-3** `Thread` 类型的部分实例级成员

| 实例级成员 | 含义 |
| --- | --- |
| `IsAlive` | 返回一个布尔值，指示此线程是否已启动（且尚未终止或中止）。 |
| `IsBackground` | 获取或设置一个值，指示此线程是否为“后台线程”（稍后将详细介绍）。 |
| `Name` | 允许你为线程设置一个友好的文本名称。 |
| `Priority` | 获取或设置线程的优先级，可从 `ThreadPriority` 枚举中分配一个值。 |
| `ThreadState` | 获取此线程的状态，可从 `ThreadState` 枚举中分配一个值。 |
| `Abort()` | 指示 CoreCLR 尽快终止线程。 |
| `Interrupt()` | 中断（即唤醒）当前线程，使其从适当的等待期间恢复。 |
| `Join()` | 阻塞调用线程，直到指定线程（调用 `Join()` 的线程）退出。 |
| `Resume()` | 恢复先前已挂起的线程。 |
| `Start()` | 指示 CoreCLR 尽快执行线程。 |
| `Suspend()` | 挂起线程。如果线程已挂起，则调用 `Suspend()` 无效。 |

**注意**
中止或挂起活动线程通常被认为是不好的做法。这样做时，线程在受到干扰或终止时有可能（尽管可能性很小）“泄漏”其工作负载。

### 获取当前执行线程的统计信息

回想一下，可执行程序集的入口点（即 `Main()` 方法）在主执行线程上运行。为了说明 `Thread` 类型的基本用法，假设你有一个名为 `ThreadStats` 的新控制台应用程序项目。如你所知，静态的 `Thread.CurrentThread` 属性会检索一个表示当前正在执行线程的 `Thread` 对象。一旦获取了当前线程，你就可以打印出各种统计信息，如下所示：

```
// 确保导入 System.Threading 命名空间。
using System.Threading;
static void Main(string[] args)
{
Console.WriteLine("***** 主线程统计信息 *****\n");
// 获取并命名当前线程。
Thread primaryThread = Thread.CurrentThread;
primaryThread.Name = "ThePrimaryThread";
// 打印此线程的一些统计信息。
Console.WriteLine("当前线程 ID: {0}",
primaryThread.ManagedThreadId);
Console.WriteLine("线程名称: {0}",
primaryThread.Name);
Console.WriteLine("线程是否已启动?: {0}",
primaryThread.IsAlive);
Console.WriteLine("优先级级别: {0}",
primaryThread.Priority);
Console.WriteLine("线程状态: {0}",
primaryThread.ThreadState);
Console.ReadLine();
}
```

以下是当前输出：

```
***** 主线程统计信息 *****
当前线程 ID: 1
线程名称: ThePrimaryThread
线程是否已启动?: True
优先级级别: Normal
线程状态: Running
```

### Name 属性

虽然这段代码基本不言自明，但请注意 `Thread` 类支持一个名为 `Name` 的属性。如果你不设置此值，`Name` 将返回一个空 `string`。然而，一旦你为给定的 `Thread` 对象分配了一个友好的字符串名称，就可以大大简化调试工作。如果你使用 Visual Studio，可以在调试会话期间访问“线程”窗口（程序运行时选择“调试”➤“窗口”➤“线程”）。从图 15-1 中可以看出，你可以快速识别要诊断的线程。

![../images/340876_9_En_15_Chapter/340876_9_En_15_Fig1_HTML.jpg](img/340876_9_En_15_Fig1_HTML.jpg)

**图 15-1.** 使用 Visual Studio 调试线程

### Priority 属性

接下来，请注意 `Thread` 类型定义了一个名为 `Priority` 的属性。默认情况下，所有线程的优先级级别都是 `Normal`。但是，你可以在线程生命周期的任何时刻使用 `ThreadPriority` 属性和相关的 `System.Threading.ThreadPriority` 枚举来更改它，如下所示：

```
public enum ThreadPriority
{
Lowest,
BelowNormal,
Normal, // 默认值。
AboveNormal,
Highest
}
```

如果你将线程的优先级级别设置为默认值（`ThreadPriority.Normal`）以外的值，请注意你无法直接控制线程调度器何时在线程之间切换。实际上，线程的优先级级别只是向 CoreCLR 提示线程活动的重要性。因此，值为 `ThreadPriority.Highest` 的线程并不一定保证获得最高优先级。

同样，如果线程调度器正忙于处理某个任务（例如，同步对象、切换线程或移动线程），优先级级别很可能会相应改变。但是，在其他条件相同的情况下，CoreCLR 会读取这些值，并指示线程调度器如何最佳地分配时间片。具有相同线程优先级的线程应获得相同的时间来执行其工作。

在大多数情况下，你很少（如果有的话）需要直接更改线程的优先级级别。理论上，可以提高一组线程的优先级级别，从而阻止较低优先级的线程以所需级别执行（因此请谨慎使用）。

## 手动创建辅助线程

当您希望通过编程方式创建额外线程来执行某些工作任务时，在使用 `System.Threading` 命名空间中的类型时，请遵循以下可预测的流程：

1. 创建一个方法作为新线程的入口点。
2. 创建一个新的 `ParameterizedThreadStart`（或 `ThreadStart`）委托，并将步骤 1 中定义的方法的地址传递给构造函数。
3. 创建一个 `Thread` 对象，并将 `ParameterizedThreadStart/ThreadStart` 委托作为构造函数参数传递。
4. 设置任何初始线程特性（名称、优先级等）。
5. 调用 `Thread.Start()` 方法。这将尽快启动线程，执行步骤 2 中创建的委托所引用的方法。

如步骤 2 所述，您可以使用两种不同的委托类型来“指向”辅助线程将要执行的方法。`ThreadStart` 委托可以指向任何不接受参数且不返回任何值的方法。当方法设计为在后台简单运行而无需进一步交互时，此委托非常有用。

`ThreadStart` 的局限性在于您无法传入参数进行处理。然而，`ParameterizedThreadStart` 委托类型允许传入一个 `System.Object` 类型的参数。由于任何内容都可以表示为 `System.Object`，因此您可以通过自定义类或结构传入任意数量的参数。但请注意，`ThreadStart` 和 `ParameterizedThreadStart` 委托只能指向返回 `void` 的方法。

### 使用 ThreadStart 委托

为了说明构建多线程应用程序的过程（并演示其有用性），假设您有一个控制台应用程序项目（`SimpleMultiThreadApp`），它允许最终用户选择应用程序是使用单个主线程执行任务，还是使用两个独立的执行线程来分担工作负载。

假设您已导入 `System.Threading` 命名空间，第一步是定义一个方法来执行（可能的）辅助线程的工作。为了专注于构建多线程程序的机制，此方法将简单地在控制台窗口中打印一系列数字，每次循环暂停大约两秒钟。以下是 `Printer` 类的完整定义：

```
public class Printer
{
    public void PrintNumbers()
    {
        // 显示线程信息。
        Console.WriteLine("-> {0} 正在执行 PrintNumbers()",
            Thread.CurrentThread.Name);
        // 打印数字。
        Console.Write("您的数字：");
        for(int i = 0; i < 10; i++)
        {
            Console.Write("{0}, ", i);
            Thread.Sleep(2000);
        }
        Console.WriteLine();
    }
}
```

现在，在 `Main()` 方法中，您将首先提示用户确定使用一个还是两个线程来执行应用程序的工作。如果用户请求单个线程，您只需在主线程中调用 `PrintNumbers()` 方法。但是，如果用户指定两个线程，您将创建一个指向 `PrintNumbers()` 的 `ThreadStart` 委托，将此委托对象传递给新 `Thread` 对象的构造函数，并调用 `Start()` 来通知 CoreCLR 此线程已准备好进行处理。以下是 `Main()` 的完整实现：

```
static void Main(string[] args)
{
    Console.WriteLine("***** 神奇的线程应用程序 *****\n");
    Console.Write("您想要 [1] 个还是 [2] 个线程？ ");
    string threadCount = Console.ReadLine();
    // 命名当前线程。
    Thread primaryThread = Thread.CurrentThread;
    primaryThread.Name = "主线程";
    // 显示线程信息。
    Console.WriteLine("-> {0} 正在执行 Main()",
        Thread.CurrentThread.Name);
    // 创建工作类。
    Printer p = new Printer();
    switch(threadCount)
    {
        case "2":
            // 现在创建线程。
            Thread backgroundThread =
                new Thread(new ThreadStart(p.PrintNumbers));
            backgroundThread.Name = "辅助线程";
            backgroundThread.Start();
            break;
        case "1":
            p.PrintNumbers();
            break;
        default:
            Console.WriteLine("我不知道您想要什么……您将获得 1 个线程。");
            goto case "1";
    }
    // 执行一些额外的工作。
    Console.WriteLine("这是主线程上的消息，我们已完成。");
    Console.ReadLine();
}
```

现在，如果您使用单个线程运行此程序，您会发现最终的消息框要等到整个数字序列打印到控制台后才会显示消息。由于您在每次打印数字后显式暂停大约两秒钟，这将导致不太理想的最终用户体验。但是，如果您选择两个线程，消息框会立即显示，因为有一个独立的 `Thread` 对象负责将数字打印到控制台。

### 使用 `ParameterizedThreadStart` 委托

回想一下，`ThreadStart` 委托只能指向返回 `void` 且不接受参数的方法。虽然这在某些情况下可能适用，但如果您想将数据传递给在辅助线程上执行的方法，则需要使用 `ParameterizedThreadStart` 委托类型。为了说明这一点，创建一个名为 `AddWithThreads` 的新控制台应用程序项目，并导入 `System.Threading` 命名空间。现在，由于 `ParameterizedThreadStart` 可以指向任何接受 `System.Object` 参数的方法，您将创建一个包含要相加数字的自定义类型，如下所示：

```
class AddParams
{
    public int a, b;
    public AddParams(int numb1, int numb2)
    {
        a = numb1;
        b = numb2;
    }
}
```

接下来，在 `Program` 类中创建一个静态方法，该方法将接受一个 `AddParams` 参数并打印两个数字的和，如下所示：

```
static void Add(object data)
{
    if (data is AddParams ap)
    {
        Console.WriteLine("Add() 中线程的 ID：{0}",
            Thread.CurrentThread.ManagedThreadId);
        Console.WriteLine("{0} + {1} = {2}",
            ap.a, ap.b, ap.a + ap.b);
    }
}
```

`Main()` 中的代码很简单。只需使用 `ParameterizedThreadStart` 而不是 `ThreadStart`，如下所示：

```
static void Main(string[] args)
{
    Console.WriteLine("***** 使用线程对象进行加法运算 *****");
    Console.WriteLine("Main() 中线程的 ID：{0}",
        Thread.CurrentThread.ManagedThreadId);
    // 创建一个 AddParams 对象以传递给辅助线程。
    AddParams ap = new AddParams(10, 10);
    Thread t = new Thread(new ParameterizedThreadStart(Add));
    t.Start(ap);
    // 强制等待以让其他线程完成。
    Thread.Sleep(5);
    Console.ReadLine();
}
```

#### `AutoResetEvent` 类

在前几个示例中，并没有一种清晰的方式能够得知辅助线程何时完成其工作。在最后一个示例中，我们调用了 `Sleep` 并传入一个任意时长来让另一个线程完成。一种简单且线程安全的方式来强制一个线程等待直到另一个线程完成，是使用 `AutoResetEvent` 类。在需要等待的线程中（例如 `Main()` 方法），创建该类的一个实例，并向构造函数传入 `false` 以表示你尚未收到通知。然后，在你愿意等待的地方，调用 `WaitOne()` 方法。以下是 `Program` 类的更新版本，它将通过一个静态级别的 `AutoResetEvent` 成员变量来实现这一功能：

```
class Program
{
    private static AutoResetEvent _waitHandle =
        new AutoResetEvent(false);

    static void Main(string[] args)
    {
        Console.WriteLine("***** 使用 Thread 对象进行加法 *****");
        Console.WriteLine("Main() 中线程的 ID: {0}",
            Thread.CurrentThread.ManagedThreadId);
        AddParams ap = new AddParams(10, 10);
        Thread t = new Thread(new ParameterizedThreadStart(Add));
        t.Start(ap);
        // 在此处等待，直到收到通知！
        _waitHandle.WaitOne();
        Console.WriteLine("另一个线程已完成！");
        Console.ReadLine();
    }
    ...
}
```

当另一个线程完成其工作负载时，它将在同一个 `AutoResetEvent` 类型的实例上调用 `Set()` 方法。

```
static void Add(object data)
{
    if (data is AddParams ap)
    {
        Console.WriteLine("Add() 中线程的 ID: {0}",
            Thread.CurrentThread.ManagedThreadId);
        Console.WriteLine("{0} + {1} 等于 {2}",
            ap.a, ap.b, ap.a + ap.b);
        // 告诉另一个线程我们已完成。
        _waitHandle.Set();
    }
}
```

## 前台线程与后台线程

既然你已经了解了如何使用 `System.Threading` 命名空间以编程方式创建新的执行线程，现在让我们正式区分前台线程和后台线程：

*   前台线程有能力阻止当前应用程序终止。CoreCLR 在所有前台线程结束之前，不会关闭应用程序（即卸载承载的 `AppDomain`）。
*   后台线程（有时也称为守护线程）被 CoreCLR 视为可随时忽略的、可牺牲的执行路径（即使它们当前正在处理某个工作单元）。因此，如果所有前台线程都已终止，那么当应用程序域卸载时，任何及所有后台线程都会被自动终止。

需要注意的是，前台线程和后台线程并不等同于主线程和工作线程。默认情况下，你通过 `Thread.Start()` 方法创建的每个线程都自动是一个前台线程。再次强调，这意味着 `AppDomain` 在所有执行线程完成其工作单元之前不会卸载。在大多数情况下，这正是你所需的行为。

然而，为了讨论起见，假设你想在辅助线程上调用 `Printer.PrintNumbers()`，并且该线程应表现为后台线程。再次强调，这意味着 `Thread` 类型所指向的方法（通过 `ThreadStart` 或 `ParameterizedThreadStart` 委托）应该能够在所有前台线程完成其工作后安全地停止。配置这样一个线程非常简单，只需将 `IsBackground` 属性设置为 `true`，如下所示：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 后台线程 *****\n");
    Printer p = new Printer();
    Thread bgroundThread =
        new Thread(new ThreadStart(p.PrintNumbers));
    // 现在这是一个后台线程。
    bgroundThread.IsBackground = true;
    bgroundThread.Start();
}
```

请注意，这个 `Main()` 方法没有调用 `Console.ReadLine()` 来强制控制台保持可见直到你按下回车键。因此，当你运行应用程序时，它会立即关闭，因为 `Thread` 对象已被配置为后台线程。鉴于 `Main()` 方法触发了主前台线程的创建，一旦 `Main()` 中的逻辑完成，`AppDomain` 就会在辅助线程能够完成其工作之前卸载。

然而，如果你注释掉设置 `IsBackground` 属性的那一行，你会发现每个数字都会打印到控制台，因为所有前台线程必须完成其工作，`AppDomain` 才会从宿主进程中卸载。

在大多数情况下，当所涉及的工作线程正在执行一个非关键任务，并且该任务在程序的主要任务完成后不再需要时，将线程配置为后台类型会很有帮助。例如，你可以构建一个应用程序，每隔几分钟 ping 一次邮件服务器以检查新邮件、更新当前天气状况，或执行其他非关键任务。

## 并发问题

在构建多线程应用程序时，程序需要确保任何共享数据都能免受多个线程同时修改其值的风险。考虑到 `AppDomain` 中的所有线程都能并发访问应用程序的共享数据，想象一下如果多个线程同时访问同一个数据点会发生什么。由于线程调度器会随机强制线程暂停工作，如果线程 A 在完全完成工作之前被中断会发生什么？线程 B 此时读取到的就是不稳定数据。

为了说明并发问题，让我们再创建一个名为 `MultiThreadedPrinting` 的控制台应用程序项目。这个应用程序将再次使用之前创建的 `Printer` 类，但这次 `PrintNumbers()` 方法会强制当前线程暂停一段随机生成的时间。

```csharp
using System.Threading;
public class Printer
{
    public void PrintNumbers()
    {
        // 显示线程信息。
        Console.WriteLine("-> {0} 正在执行 PrintNumbers()",
            Thread.CurrentThread.Name);
        // 打印数字。
        for (int i = 0; i < 10; i++)
        {
            // 让线程休眠一段随机时间。
            Random r = new Random();
            Thread.Sleep(1000 * r.Next(5));
            Console.Write("{0}, ", i);
        }
        Console.WriteLine();
    }
}
```

`Main()` 方法负责创建一个包含十个（唯一命名的）`Thread` 对象的数组，每个线程都调用同一个 `Printer` 对象实例的方法，如下所示：

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("*****同步线程 *****\n");
        Printer p = new Printer();
        // 创建 10 个线程，全部指向同一个对象的同一个方法。
        Thread[] threads = new Thread[10];
        for (int i = 0; i < 10; i++)
        {
            threads[i] = new Thread(new ThreadStart(p.PrintNumbers))
            {
                Name = $"工作线程 #{i}"
            };
        }
        // 现在启动每个线程。
        foreach (Thread t in threads)
        {
            t.Start();
        }
        Console.ReadLine();
    }
}
```

在查看一些测试运行结果之前，让我们先回顾一下问题。这个 `AppDomain` 中的主线程启动时生成了十个辅助工作线程。每个工作线程都被指示调用同一个 `Printer` 实例上的 `PrintNumbers()` 方法。由于没有采取任何措施来锁定这个对象的共享资源（控制台），当前线程很有可能在 `PrintNumbers()` 方法打印完完整结果之前被中断。因为你无法确切知道这种情况何时（或是否）会发生，所以必然会得到不可预测的结果。例如，你可能会看到如下输出：

```
*****同步线程 *****
-> 工作线程 #3 正在执行 PrintNumbers()
-> 工作线程 #0 正在执行 PrintNumbers()
-> 工作线程 #1 正在执行 PrintNumbers()
-> 工作线程 #2 正在执行 PrintNumbers()
-> 工作线程 #4 正在执行 PrintNumbers()
-> 工作线程 #5 正在执行 PrintNumbers()
-> 工作线程 #6 正在执行 PrintNumbers()
-> 工作线程 #7 正在执行 PrintNumbers()
-> 工作线程 #8 正在执行 PrintNumbers()
-> 工作线程 #9 正在执行 PrintNumbers()
0, 0, 0, 0, 1, 0, 1, 0, 1, 0, 0, 0, 1, 0, 1, 1, 2, 3, 1, 2, 2, 2, 1, 2, 1, 1, 2, 2, 3, 3, 4, 3, 3, 2, 2, 3, 4, 3, 4, 5, 4, 5, 4, 4, 3, 6, 7, 2, 3, 4, 4, 4, 5, 6, 5, 3, 5, 8, 9,
6, 7, 4, 5, 6, 6, 5, 5, 5, 8, 5, 6, 7, 8, 7, 7, 6, 6, 6, 8, 9,
8, 7, 7, 7, 7, 9,
6, 8, 9,
8, 9,
9, 9,
8, 8, 7, 8, 9,
9,
9,
```

现在再运行几次应用程序并检查输出。每次的结果很可能都不同。

**注意**

如果你无法生成不可预测的输出，请将线程数从 10 增加到 100（例如），或者在程序中再引入一次对 `Thread.Sleep()` 的调用。最终，你会遇到并发问题。

这里显然存在一些问题。当每个线程都指示 `Printer` 打印数字数据时，线程调度器正在后台愉快地交换线程。结果就是输出不一致。你需要一种方法来以编程方式强制实现对共享资源的同步访问。正如你所料，`System.Threading` 命名空间提供了许多以同步为中心的类型。C# 编程语言也提供了一个特定的关键字，专门用于在多线程应用程序中同步共享数据。

### 使用 C# lock 关键字进行同步

你可以用来同步对共享资源访问的第一种技术是 C# `lock` 关键字。这个关键字允许你定义一个必须在线程之间同步的语句范围。通过这样做，进入的线程无法中断当前线程，从而防止当前线程无法完成其工作。`lock` 关键字要求你指定一个`令牌`（一个对象引用），线程必须获取该令牌才能进入锁范围。当你试图锁定一个`私有`实例级别的方法时，你可以简单地传入当前类型的引用，如下所示：

```csharp
private void SomePrivateMethod()
{
    // 使用当前对象作为线程令牌。
    lock(this)
    {
        // 此范围内的所有代码都是线程安全的。
    }
}
```

但是，如果你要锁定`公共`成员中的一段代码，更安全（并且是最佳实践）的做法是声明一个私有的 `object` 成员变量作为锁令牌，如下所示：

```csharp
public class Printer
{
    // 锁令牌。
    private object threadLock = new object();
    public void PrintNumbers()
    {
        // 使用锁令牌。
        lock (threadLock)
        {
            ...
        }
    }
}
```

无论如何，如果你检查 `PrintNumbers()` 方法，你会发现线程争相访问的共享资源是控制台窗口。因此，如果你将所有与 `Console` 类型的交互都限定在锁范围内，如下所示：

```csharp
public void PrintNumbers()
{
    // 使用私有对象锁令牌。
    lock (threadLock)
    {
        // 显示线程信息。
        Console.WriteLine("-> {0} 正在执行 PrintNumbers()",
            Thread.CurrentThread.Name);
        // 打印数字。
        Console.Write("你的数字: ");
        for (int i = 0; i < 10; i++)
        {
            Random r = new Random();
            Thread.Sleep(1000 * r.Next(5));
            Console.Write("{0}, ", i);
        }
        Console.WriteLine();
    }
}
```

你就有效地设计了一个允许当前线程完成其任务的方法。一旦线程进入锁范围，锁令牌（在本例中是对当前对象的引用）对其他线程来说就不可访问，直到锁范围退出后锁被释放。因此，如果线程 A 获得了锁令牌，其他线程就无法进入`任何`使用相同锁令牌的范围，直到线程 A 释放该锁令牌。

**注意**

如果你试图锁定静态方法中的代码，只需声明一个私有的静态对象成员变量作为锁令牌。

如果你现在运行该应用程序，你会看到每个线程都有充足的时间来完成其工作。

```
*****同步线程 *****
-> 工作线程 #0 正在执行 PrintNumbers()
你的数字: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> 工作线程 #1 正在执行 PrintNumbers()
你的数字: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> 工作线程 #3 正在执行 PrintNumbers()
你的数字: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> 工作线程 #2 正在执行 PrintNumbers()
你的数字: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> 工作线程 #4 正在执行 PrintNumbers()
你的数字: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> 工作线程 #5 正在执行 PrintNumbers()
你的数字: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> 工作线程 #7 正在执行 PrintNumbers()
你的数字: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> 工作线程 #6 正在执行 PrintNumbers()
你的数字: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> 工作线程 #8 正在执行 PrintNumbers()
你的数字: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> 工作线程 #9 正在执行 PrintNumbers()
你的数字: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
```

### 使用 `System.Threading.Monitor` 类型进行同步

C# 的 `lock` 语句实际上只是使用 `System.Threading.Monitor` 类的一种简写形式。经过 C# 编译器处理后，一个 `lock` 作用域实际上会解析为以下代码（你可以使用 `ildasm.exe` 验证）：

```csharp
public void PrintNumbers()
{
    Monitor.Enter(threadLock);
    try
    {
        // 显示线程信息。
        Console.WriteLine("-> {0} 正在执行 PrintNumbers()",
            Thread.CurrentThread.Name);
        // 打印数字。
        Console.Write("你的数字: ");
        for (int i = 0; i < 10; i++)
        {
            Random r = new Random();
            Thread.Sleep(1000 * r.Next(5));
            Console.Write("{0}, ", i);
        }
        Console.WriteLine();
    }
    finally
    {
        Monitor.Exit(threadLock);
    }
}
```

首先，请注意 `Monitor.Enter()` 方法是你作为参数传递给 `lock` 关键字的线程令牌的最终接收者。其次，`lock` 作用域内的所有代码都被包裹在一个 `try` 块中。相应的 `finally` 块确保无论发生任何可能的运行时异常，线程令牌都会被释放（通过 `Monitor.Exit()` 方法）。如果你修改 `MultiThreadPrinting` 程序以直接使用 `Monitor` 类型（如上所示），你会发现输出是相同的。

现在，鉴于 `lock` 关键字似乎比显式使用 `System.Threading.Monitor` 类型需要更少的代码，你可能会想直接使用 `Monitor` 类型有什么好处。简而言之，答案是控制。如果你使用 `Monitor` 类型，你可以指示活动线程等待一段时间（通过静态 `Monitor.Wait()` 方法），在当前线程完成时通知等待的线程（通过静态 `Monitor.Pulse()` 和 `Monitor.PulseAll()` 方法），等等。

正如你所料，在大多数情况下，C# 的 `lock` 关键字就能满足需求。但是，如果你有兴趣查看 `Monitor` 类的其他成员，请查阅 .NET Core 文档。

### 使用 `System.Threading.Interlocked` 类型进行同步

尽管很难相信，但在你查看底层 CIL 代码之前，赋值和简单的算术运算`并非原子操作`。因此，`System.Threading` 命名空间提供了一种类型，允许你以原子方式操作单个数据点，其开销比 `Monitor` 类型更小。`Interlocked` 类定义了表 15-4 中所示的关键静态成员。

**表 15-4.** `System.Threading.Interlocked` 类型的部分静态成员

| 成员 | 含义 |
| --- | --- |
| `CompareExchange()` | 安全地测试两个值是否相等，如果相等，则将其中一个值与第三个值交换 |
| `Decrement()` | 安全地将值减 1 |
| `Exchange()` | 安全地交换两个值 |
| `Increment()` | 安全地将值加 1 |

尽管一开始可能看起来并非如此，但在多线程环境中，原子性地更改单个值的过程非常常见。假设你有一个名为 `AddOne()` 的方法，它递增一个名为 `intVal` 的整数成员变量。与其编写如下同步代码：

```csharp
public void AddOne()
{
    lock(myLockToken)
    {
        intVal++;
    }
}
```

你可以通过静态 `Interlocked.Increment()` 方法简化代码。只需将要递增的变量按引用传递即可。请注意，`Increment()` 方法不仅会调整传入参数的值，还会返回新值。

```csharp
public void AddOne()
{
    int newVal = Interlocked.Increment(ref intVal);
}
```

除了 `Increment()` 和 `Decrement()` 之外，`Interlocked` 类型还允许你以原子方式分配数值和对象数据。例如，如果你想将成员变量的值赋值为 `83`，你可以避免使用显式的 `lock` 语句（或显式的 `Monitor` 逻辑），而使用 `Interlocked.Exchange()` 方法，如下所示：

```csharp
public void SafeAssignment()
{
    Interlocked.Exchange(ref myInt, 83);
}
```

最后，如果你想以线程安全的方式测试两个值是否相等并更改比较点，你可以利用 `Interlocked.CompareExchange()` 方法，如下所示：

```csharp
public void CompareAndExchange()
{
    // 如果 i 的当前值是 83，则将 i 更改为 99。
    Interlocked.CompareExchange(ref i, 99, 83);
}
```

## 使用定时器回调进行编程

许多应用程序需要按固定时间间隔调用特定方法。例如，你可能有一个应用程序需要通过给定的辅助函数在状态栏上显示当前时间。再比如，你可能希望你的应用程序每隔一段时间调用一个辅助函数来执行非关键的后台任务，例如检查新电子邮件。对于此类情况，你可以使用 `System.Threading.Timer` 类型以及一个名为 `TimerCallback` 的相关委托。

为了说明这一点，假设你有一个控制台应用程序项目（`TimerApp`），它将每秒打印一次当前时间，直到用户按下键终止应用程序。第一个明显的步骤是编写将由 `Timer` 类型调用的方法（确保在你的代码文件中导入 `System.Threading`）。

```csharp
class Program
{
    static void PrintTime(object state)
    {
        Console.WriteLine("当前时间是: {0}",
            DateTime.Now.ToLongTimeString());
    }
    static void Main(string[] args)
    {
    }
}
```

请注意，`PrintTime()` 方法有一个 `System.Object` 类型的参数并返回 `void`。这是必须的，因为 `TimerCallback` 委托只能调用与此签名匹配的方法。传递给 `TimerCallback` 委托目标的值可以是任何类型的对象（在电子邮件示例中，此参数可能代表过程中要与之交互的 Microsoft Exchange Server 的名称）。还要注意，由于此参数确实是一个 `System.Object`，你可以使用 `System.Array` 或自定义类/结构来传递多个参数。

下一步是配置一个 `TimerCallback` 委托的实例，并将其传递给 `Timer` 对象。除了配置 `TimerCallback` 委托之外，`Timer` 构造函数还允许你指定要传递给委托目标的可选参数信息（定义为 `System.Object`）、轮询方法的间隔以及首次调用前的等待时间（以毫秒为单位）。示例如下：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 使用 Timer 类型 *****\n");

    // 为 Timer 类型创建委托。
    TimerCallback timeCB = new TimerCallback(PrintTime);

    // 设置定时器参数。
    Timer t = new Timer(
        timeCB,     // TimerCallback 委托对象。
        null,       // 要传递给被调用方法的任何信息（null 表示无信息）。
        0,          // 开始前的等待时间（以毫秒为单位）。
        1000);      // 调用之间的时间间隔（以毫秒为单位）。

    Console.WriteLine("按 Enter 键终止...");
    Console.ReadLine();
}
```

在这种情况下，`PrintTime()` 方法将大约每秒被调用一次，并且不会向该方法传递任何额外信息。以下是输出：

```
***** 使用 Timer 类型 *****
按 Enter 键终止...
当前时间是: 6:51:48 PM
当前时间是: 6:51:49 PM
当前时间是: 6:51:50 PM
当前时间是: 6:51:51 PM
当前时间是: 6:51:52 PM
按任意键继续 . . .
```

如果你确实想发送一些信息供委托目标使用，只需将第二个构造函数参数的 `null` 值替换为适当的信息，如下所示：

```csharp
// 设置定时器参数。
Timer t = new Timer(timeCB, "来自 Main 的问候", 0, 1000);
```

然后你可以按如下方式获取传入的数据：

```csharp
static void PrintTime(object state)
{
    Console.WriteLine("当前时间是: {0}, 参数是: {1}",
        DateTime.Now.ToLongTimeString(), state.ToString());
}
```

### 使用独立弃元

在前一个示例中，`Timer` 变量未在任何执行路径中使用，因此可以将其替换为弃元，如下所示：

```csharp
var _ = new Timer(
timeCB,  // TimerCallback 委托对象。
null,    // 要传递给被调用方法的任何信息
//（若无信息则为 null）。
0,       // 启动前等待的时间（毫秒）。
1000);   // 调用之间的时间间隔（毫秒）。
```

### 理解线程池

本章接下来要探讨的线程相关主题是运行时线程池的作用。启动新线程需要一定成本，因此为了提高效率，线程池会保留已创建（但处于非活动状态）的线程，直到需要时再使用。为了让你能够与此等待线程池进行交互，`System.Threading` 命名空间提供了 `ThreadPool` 类类型。

如果要将某个方法调用排队，以便由池中的工作线程处理，可以使用 `ThreadPool.QueueUserWorkItem()` 方法。该方法已被重载，允许你指定一个可选的 `System.Object` 作为自定义状态数据，以及一个 `WaitCallback` 委托实例。

```csharp
public static class ThreadPool
{
...
public static bool QueueUserWorkItem(WaitCallback callBack);
public static bool QueueUserWorkItem(WaitCallback callBack,
object state);
}
```

`WaitCallback` 委托可以指向任何以 `System.Object` 作为唯一参数（表示可选的状态数据）且不返回任何值的方法。请注意，如果在调用 `QueueUserWorkItem()` 时未提供 `System.Object`，CoreCLR 会自动传递一个 null 值。为了演示如何将方法排队供 CoreCLR 线程池使用，请思考以下程序，该程序再次使用了 `Printer` 类型。不过，在此例中，你并非手动创建 `Thread` 对象数组，而是将池中的成员分配给 `PrintNumbers()` 方法。

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** 体验 CoreCLR 线程池 *****\n");
        Console.WriteLine("主线程已启动。线程 ID = {0}",
            Thread.CurrentThread.ManagedThreadId);
        Printer p = new Printer();
        WaitCallback workItem = new WaitCallback(PrintTheNumbers);
        // 将方法排队十次。
        for (int i = 0; i < 10; i++)
        {
            ThreadPool.QueueUserWorkItem(workItem, p);
        }
        Console.WriteLine("所有任务已排队");
        Console.ReadLine();
    }
    static void PrintTheNumbers(object state)
    {
        Printer task = (Printer)state;
        task.PrintNumbers();
    }
}
```

此时，你可能会想，使用 CoreCLR 维护的线程池是否比显式创建 `Thread` 对象更有优势。请考虑利用线程池的以下好处：

- 线程池通过最小化必须创建、启动和停止的线程数量来高效管理线程。

- 通过使用线程池，你可以专注于业务问题，而非应用程序的线程基础设施。

然而，在某些情况下，手动线程管理更受青睐。示例如下：

- 如果你需要前台线程，或者必须设置线程优先级。池中的线程始终是默认优先级（`ThreadPriority.Normal`）的后台线程。

- 如果你需要一个具有固定标识的线程，以便中止、挂起或按名称查找它。

至此，我们对 `System.Threading` 命名空间的探讨就告一段落了。可以肯定的是，理解本章迄今为止所介绍的主题（尤其是在探讨并发问题时）对于创建多线程应用程序将极具价值。基于此基础，现在我们将注意力转向 .NET 4.0 引入并延续至 .NET Core 的一系列新的线程相关主题。首先，我们将探讨另一种线程模型的作用：任务并行库。

## 使用任务并行库 (TPL) 进行并行编程

在本章的这个阶段，你已经了解了 `System.Threading` 命名空间中允许你构建多线程软件的对象。从 .NET 4.0 版本开始，微软引入了一种新的多线程应用程序开发方法，即使用名为任务并行库 (TPL) 的并行编程库。通过使用 `System.Threading.Tasks` 中的类型，你可以构建细粒度、可扩展的并行代码，而无需直接处理线程或线程池。

然而，这并不意味着在使用 TPL 时你不会用到 `System.Threading` 中的类型。实际上，这两个线程工具包可以非常自然地协同工作。尤其因为 `System.Threading` 命名空间仍然提供了你之前研究过的大部分同步原语（`Monitor`、`Interlocked` 等）。话虽如此，你很可能会发现，鉴于使用 TPL 可以更直接地完成相同的一组任务，你更倾向于使用 TPL 而非原始的 `System.Threading` 命名空间。

### System.Threading.Tasks 命名空间

总的来说，`System.Threading.Tasks` 中的类型被称为任务并行库。TPL 将使用运行时线程池，自动将应用程序的工作负载动态分配到可用的 CPU 上。TPL 负责处理工作分区、线程调度、状态管理以及其他底层细节。最终结果是，你可以在屏蔽直接处理线程的许多复杂性的同时，最大化 .NET Core 应用程序的性能。

### Parallel 类的作用

TPL 的一个关键类是 `System.Threading.Tasks.Parallel`。该类支持多种方法，允许你以并行方式遍历数据集合（具体来说，是实现 `IEnumerable<T>` 的对象）。该类支持两个主要的静态方法：`Parallel.For()` 和 `Parallel.ForEach()`，每个方法都定义了众多重载版本。

这些方法允许你编写一组将以并行方式处理的代码语句。从概念上讲，这些语句与你将在普通循环结构（通过 C# 的 `for` 或 `foreach` 关键字）中编写的逻辑类型相同。其好处在于，`Parallel` 类会代表你从线程池中提取线程（并管理并发性）。

这两个方法都要求你指定一个兼容 `IEnumerable` 或 `IEnumerable<T>` 的容器，该容器包含你需要以并行方式处理的数据。该容器可以是简单数组、非泛型集合（如 `ArrayList`）、泛型集合（如 `List<T>`），或者是 LINQ 查询的结果。

此外，你需要使用 `System.Func<T>` 和 `System.Action<T>` 委托来指定将被调用以处理数据的目标方法。你在第 13 章研究 LINQ to Objects 时已经遇到过 `Func<T>` 委托。回顾一下，`Func<T>` 表示一个可以有给定返回值以及可变数量参数的方法。`Action<T>` 委托与 `Func<T>` 类似，它允许你指向一个接受一定数量参数的方法。但是，`Action<T>` 指定的方法只能返回 `void`。

虽然你可以调用 `Parallel.For()` 和 `Parallel.ForEach()` 方法并传递强类型的 `Func<T>` 或 `Action<T>` 委托对象，但通过使用合适的 C# 匿名方法或 lambda 表达式，你可以简化编程。

## 使用 Parallel 类实现数据并行

使用 TPL 的第一种方式是执行数据并行。简单来说，这个术语指的是使用 `Parallel.For()` 或 `Parallel.ForEach()` 方法以并行方式遍历数组或集合的任务。假设你需要执行一些高强度的文件 I/O 操作。具体来说，你需要将大量 `*.jpg` 文件加载到内存中，将它们上下翻转，然后将修改后的图像数据保存到新位置。

在本例中，你将看到如何使用图形用户界面来执行相同的整体任务，以便你可以了解如何使用“匿名委托”让辅助线程更新主用户界面线程（即 UI 线程）。

**注意**

在构建多线程图形用户界面（GUI）应用程序时，辅助线程永远不能直接访问用户界面控件。原因是控件（按钮、文本框、标签、进度条等）与创建它们的线程具有线程关联性。在下面的示例中，我将说明一种允许辅助线程以线程安全的方式访问 UI 项的方法。当你学习 C# 的 `async` 和 `await` 关键字时，你会看到一个更简化的方法。

为了说明这一点，创建一个名为 `DataParallelismWithForEach` 的新 Windows Presentation Foundation 应用程序（模板缩写为 WPF App (.NET Core)）。

**注意**

Windows Presentation Foundation (WPF) 将在第 24 章至第 28 章中详细介绍。如果你没有使用过 WPF，本示例所需的一切内容都已列出。如果你更愿意直接使用已完成的解决方案，可以在第 `15` 章的文件夹中找到 `DataParallismWithForEach`。

在解决方案资源管理器中双击 `MainWindow.xaml` 文件，并将所有 XAML 替换为以下内容：

```
Feel free to type here while the images are processed...

Cancel

Click to Flip Your Images!
```

同样，不必担心标记的含义或工作原理；你很快就会花大量时间学习 WPF。该应用程序的 GUI 由一个多行 `TextBox` 和一个 `Button`（名为 `cmdProcess`）组成。文本区域的作用是让你在后台执行工作时输入数据，从而说明并行任务的非阻塞特性。

对于此示例，需要一个额外的 NuGet 包（`System.Drawing.Common`）。要将其添加到项目中，请在命令行（与解决方案文件相同的目录中）或 Visual Studio 的程序包管理器控制台中输入以下行（全部在一行内）：

```
dotnet add DataParallelismWithForEach package System.Drawing.Common
```

双击 `MainWindow.xaml.cs` 文件（你可能需要展开 `MainWindow.xaml` 节点），并在文件顶部添加以下 `using` 语句：

```
// 确保你已包含这些命名空间！（System.Threading.Tasks 应该已存在于默认模板中）
using System.Drawing;
using System.Threading.Tasks;
using System.Threading;
using System.IO;
```

**注意**

你应该更新传递给以下 `Directory.GetFiles()` 方法调用的字符串，使其指向你计算机上包含一些图像文件的路径（例如，存放家庭照片的个人文件夹）。为了方便起见，我在 `Solution` 目录中包含了一些示例图像（随 Windows 操作系统提供）。或者，你可以将 `TestPictures` 目录复制到此项目下的 `bin\Debug` 目录中，并保持字符串不变。

# 多线程图像处理示例

```csharp
public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
    }

    private void cmdCancel_Click(object sender, EventArgs e)
    {
        // 稍后将更新此方法
    }

    private void cmdProcess_Click(object sender, EventArgs e)
    {
        ProcessFiles();
        this.Title = "处理完成";
    }

    private void ProcessFiles()
    {
        // 加载所有 *.jpg 文件，并为修改后的数据创建一个新文件夹。
        // 获取文件执行的目录路径
        var basePath = Directory.GetCurrentDirectory();
        var pictureDirectory =
            Path.Combine(basePath, "TestPictures");
        var outputDirectory =
            Path.Combine(basePath, "ModifiedPictures");
        Directory.CreateDirectory(outputDirectory);

        string[] files = Directory.GetFiles(pictureDirectory,
            "*.jpg", SearchOption.AllDirectories);

        // 以阻塞方式处理图像数据。
        foreach (string currentFile in files)
        {
            string filename =
                System.IO.Path.GetFileName(currentFile);
            using (Bitmap bitmap = new Bitmap(currentFile))
            {
                bitmap.RotateFlip(RotateFlipType.Rotate180FlipNone);
                bitmap.Save(System.IO.Path.Combine(
                    outputDirectory, filename));
                // 输出处理当前图像的线程 ID。
                this.Title = $"正在线程 {Thread.CurrentThread.ManagedThreadId} 上处理 {filename}";
            }
        }
    }
}
```

**注意**

如果你收到错误，提示 `Path` 在 `System.IO.Path` 和 `System.Windows.Shapes.Path` 之间存在歧义引用，请删除 `System.Windows.Shapes` 的 `using` 语句，或者为 `Path` 添加 `System.IO` 前缀：`System.IO.Path.Combine(...)`。

请注意，`ProcessFiles()` 方法将旋转指定目录下的每个 `*.jpg` 文件，该目录当前包含三个文件（再次提醒，请务必根据需要更新传递给 `Directory.GetFiles()` 的路径）。目前，所有工作都在可执行文件的主线程上执行。因此，如果单击该按钮，程序将看起来像挂起一样。此外，由于我们只有一个执行线程，窗口的标题也会报告同一个主线程正在处理文件。

为了尽可能多地利用 CPU 来处理文件，你可以重写当前的 `foreach` 循环，改用 `Parallel.ForEach()`。回想一下，这个方法已被多次重载；然而，在最简单的形式中，你必须指定包含要处理项的 `IEnumerable<T>` 兼容对象（即 `files` 字符串数组），以及一个指向执行工作的方法的 `Action<T>` 委托。

以下是相关的更新，使用了 C# lambda 运算符来代替字面 `Action<T>` 委托对象。请注意，你目前*注释掉了*显示执行当前图像文件的线程 ID 的那行代码。请参阅下一节了解原因。

```csharp
// 以并行方式处理图像数据！
Parallel.ForEach(files, currentFile =>
{
    string filename = Path.GetFileName(currentFile);
    using (Bitmap bitmap = new Bitmap(currentFile))
    {
        bitmap.RotateFlip(RotateFlipType.Rotate180FlipNone);
        bitmap.Save(Path.Combine(outputDirectory, filename));
        // 这行代码现在有问题！请参阅下一节。
        // this.Title = $"正在线程 {Thread.CurrentThread.ManagedThreadId} 上处理 {filename}"
        // Thread.CurrentThread.ManagedThreadId);
    }
}
);
```

### 在辅助线程上访问 UI 元素

你会注意到，我注释掉了之前那行用当前执行线程 ID 更新主窗口标题的代码。如前所述，GUI 控件与创建它们的线程具有“线程关联性”。如果辅助线程试图访问它们未直接创建的控件，在调试软件时必然会遇到运行时错误。另一方面，如果你*运行*应用程序（通过 `Ctrl+F5`），可能根本不会发现原始代码有任何问题。

**注意：** 让我重申一下之前的观点：当你调试（`F5`）多线程应用程序时，Visual Studio 通常能够捕获辅助线程“触碰”主线程上创建的控件时出现的错误。然而，当你运行（`Ctrl+F5`）应用程序时，应用程序可能看起来运行正常（也可能立即出错）。在你采取预防措施（接下来会讨论）之前，你的应用程序在这种情况下有可能引发运行时错误。

你可以使用的一种方法是以线程安全的方式允许这些辅助线程访问控件，这又是另一种以委托为中心的技术，具体来说是*匿名委托*。WPF 中的 `Control` 父类定义了一个 `Dispatcher` 对象，它管理线程的工作项。该对象有一个名为 `Invoke()` 的方法，该方法接受一个 `System.Delegate` 作为输入。当你在涉及辅助线程的编码上下文中时，可以调用此方法，以提供一种线程安全的方式来更新给定控件的 UI。现在，虽然你可以直接编写所有必需的委托代码，但大多数开发人员使用表达式语法作为简单的替代方案。以下是对之前注释掉的代码语句的相关更新：

```csharp
using (Bitmap bitmap = new Bitmap(currentFile))
{
    bitmap.RotateFlip(RotateFlipType.Rotate180FlipNone);
    bitmap.Save(Path.Combine(outputDirectory, filename));
    // 哎呀！这不再起作用了！
    //this.Title = $"Processing {filename} on thread {Thread.CurrentThread.ManagedThreadId}";
    // 在 Form 对象上调用 Invoke，以允许辅助线程以线程安全的方式访问控件
    Dispatcher?.Invoke(() =>
    {
        this.Title =
            $"Processing {filename} on thread {Thread.CurrentThread.ManagedThreadId}";
    });
}
```

现在，如果你运行程序，TPL 确实会将工作负载分发给线程池中的多个线程，尽可能多地使用 CPU。但是，你将看不到窗口标题显示每个唯一线程的名称，并且在所有图像处理完成之前，如果你在文本框中输入内容，也看不到任何东西！原因是主 UI 线程仍然被阻塞，等待所有其他线程完成它们的工作。

### Task 类

`Task` 类允许你轻松地在辅助线程上调用方法，并且可以作为使用异步委托的简单替代方案。按如下方式更新 `Button` 控件的 `Click` 处理程序：

```csharp
private void cmdProcess_Click(object sender, EventArgs e)
{
    // 启动一个新的“任务”来处理文件。
    Task.Factory.StartNew(() => ProcessFiles());
    // 也可以这样写
    //Task.Factory.StartNew(ProcessFiles);
}
```

`Task` 的 `Factory` 属性返回一个 `TaskFactory` 对象。当你调用其 `StartNew()` 方法时，你传入一个 `Action<T>` 委托（此处用合适的 lambda 表达式隐藏），该委托指向要以异步方式调用的方法。通过这个小小的更新，你现在会发现窗口标题将显示线程池中的哪个线程正在处理给定文件，更好的是，文本区域能够接收输入，因为 UI 线程不再被阻塞。

### 处理取消请求

# 并行编程中的取消与任务并行

你可以对当前示例进行的一项改进是，通过第二个（恰当地命名为）Cancel 按钮，为用户提供一种停止处理图像数据的方法。值得庆幸的是，`Parallel.For()` 和 `Parallel.ForEach()` 方法都支持通过使用*取消令牌*来取消。当你在 `Parallel` 上调用方法时，你可以传入一个 `ParallelOptions` 对象，该对象又包含一个 `CancellationTokenSource` 对象。

首先，在你的 `Form` 派生类中定义以下新的私有成员变量，类型为 `CancellationTokenSource`，命名为 `_cancelToken`：

```csharp
public partial class MainWindow : Window
{
    // 新的窗口级变量。
    private CancellationTokenSource _cancelToken = new CancellationTokenSource();
    ...
}
```

将 Cancel 按钮的 `Click` 事件更新为以下代码：

```csharp
private void cmdCancel_Click(object sender, EventArgs e)
{
    // 这将用于通知所有工作线程停止！
    _cancelToken.Cancel();
}
```

现在，真正的修改需要在 `ProcessFiles()` 方法中进行。考虑最终实现：

```csharp
private void ProcessFiles()
{
    // 使用 ParallelOptions 实例来存储 CancellationToken。
    ParallelOptions parOpts = new ParallelOptions();
    parOpts.CancellationToken = _cancelToken.Token;
    parOpts.MaxDegreeOfParallelism = System.Environment.ProcessorCount;

    // 加载所有 *.jpg 文件，并为修改后的数据创建一个新文件夹。
    string[] files = Directory.GetFiles(@".\TestPictures", "*.jpg", SearchOption.AllDirectories);
    string outputDirectory = @".\ModifiedPictures";
    Directory.CreateDirectory(outputDirectory);

    try
    {
        // 以并行方式处理图像数据！
        Parallel.ForEach(files, parOpts, currentFile =>
        {
            parOpts.CancellationToken.ThrowIfCancellationRequested();
            string filename = Path.GetFileName(currentFile);
            using (Bitmap bitmap = new Bitmap(currentFile))
            {
                bitmap.RotateFlip(RotateFlipType.Rotate180FlipNone);
                bitmap.Save(Path.Combine(outputDirectory, filename));
                Dispatcher?.Invoke(() =>
                {
                    this.Title =
                        $"Processing {filename} on thread {Thread.CurrentThread.ManagedThreadId}";
                });
            }
        });
        Dispatcher?.Invoke(() => this.Title = "Done!");
    }
    catch (OperationCanceledException ex)
    {
        Dispatcher?.Invoke(() => this.Title = ex.Message);
    }
}
```

请注意，你通过配置一个 `ParallelOptions` 对象开始该方法，将 `CancellationToken` 属性设置为使用 `CancellationTokenSource` 令牌。还要注意，当你调用 `Parallel.ForEach()` 方法时，你将 `ParallelOptions` 对象作为第二个参数传入。

在循环逻辑的范围内，你在令牌上调用 `ThrowIfCancellationRequested()`，这将确保如果用户单击 Cancel 按钮，所有线程都将停止，并且你将通过运行时异常收到通知。当你捕获到 `OperationCanceledException` 错误时，你将把主窗口的文本设置为该错误消息。

### 使用 Parallel 类实现任务并行

除了数据并行，TPL 还可以通过 `Parallel.Invoke()` 方法轻松启动任意数量的异步任务。这种方法比使用 `System.Threading` 中的成员更直接；不过，如果你需要对任务的执行方式有更多控制，可以放弃使用 `Parallel.Invoke()`，像上一个示例那样直接使用 `Task` 类。

为了演示任务并行，创建一个名为 `MyEBookReader` 的新控制台应用程序，并确保在 `Program.cs` 文件顶部导入了 `System.Threading`、`System.Text`、`System.Threading.Tasks`、`System.Linq` 和 `System.Net` 命名空间（此示例是对 .NET Core 文档中一个实用示例的修改）。在这里，你将从一个名为 Project Gutenberg 的公共电子书网站（[`www.gutenberg.org`](http://www.gutenberg.org)）获取一本公开的电子书，然后并行执行一组耗时任务。

书籍通过 `GetBook()` 方法下载，如下所示：

```csharp
private static string _theEBook = "";
static void Main(string[] args)
{
    GetBook();
    Console.WriteLine("Downloading book...");
    Console.ReadLine();
}
static void GetBook()
{
    WebClient wc = new WebClient();
    wc.DownloadStringCompleted += (s, eArgs) =>
    {
        _theEBook = eArgs.Result;
        Console.WriteLine("Download complete.");
        GetStats();
    };
    // The Project Gutenberg EBook of A Tale of Two Cities, by Charles Dickens
    // You might have to run it twice if you’ve never visited the site before, since the first
    // time you visit there is a message box that pops up, and breaks this code.
    wc.DownloadStringAsync(new Uri("http://www.gutenberg.org/files/98/98-8.txt"));
}
```

`WebClient` 类是 `System.Net` 的成员。该类提供了多种方法，用于向 URI 标识的资源发送数据以及从该资源接收数据。实际上，这些方法中有许多都有异步版本，例如 `DownloadStringAsync()`。该方法会自动从 CoreCLR 线程池中启动一个新线程。当 `WebClient` 完成数据获取后，会触发 `DownloadStringCompleted` 事件，你在这里使用 C# lambda 表达式处理该事件。如果你调用的是该方法的同步版本（`DownloadString()`），那么“Downloading”消息要等到下载完成后才会显示。

接下来，实现 `GetStats()` 方法，用于提取 `_theEBook` 变量中包含的单个单词，然后将字符串数组传递给几个辅助函数进行处理，如下所示：

## 并行 LINQ 查询 (PLINQ)

在结束对 TPL 的探讨之前，请注意，还有另一种方法可以将并行任务整合到 .NET Core 应用程序中。如果愿意，你可以使用一组扩展方法，这些方法允许你构建一个 LINQ 查询，该查询将（在可能的情况下）以并行方式执行其工作负载。恰如其分地，设计为并行运行的 LINQ 查询被称为 `PLINQ` 查询。

与使用 `Parallel` 类编写的并行代码一样，PLINQ 在必要时可以选择忽略你对集合进行并行处理的请求。PLINQ 框架已通过多种方式进行了优化，其中包括判断查询是否实际上以同步方式执行会更快。

在运行时，PLINQ 会分析查询的整体结构，如果该查询可能从并行化中受益，它将并发运行。但是，如果并行化查询会损害性能，PLINQ 只会按顺序执行该查询。如果 PLINQ 需要在可能昂贵的并行算法或廉价的顺序算法之间进行选择，它默认会选择顺序算法。

所需的扩展方法位于 `System.Linq` 命名空间的 `ParallelEnumerable` 类中。表 15-5 记录了一些有用的 PLINQ 扩展。

**表 15-5.** `ParallelEnumerable` 类的部分成员

| 成员 | 含义 |
| --- | --- |
| `AsParallel()` | 指定查询的其余部分应尽可能并行化 |
| `WithCancellation()` | 指定 PLINQ 应定期监视所提供的取消令牌的状态，并在请求时取消执行 |
| `WithDegreeOfParallelism()` | 指定 PLINQ 应用于并行化查询的最大处理器数量 |
| `ForAll()` | 允许并行处理结果，而无需像使用 `foreach` 关键字枚举 LINQ 结果时那样，先将结果合并回使用者线程 |

要查看 PLINQ 的实际应用，请创建一个名为 `PLINQDataProcessingWithCancellation` 的控制台应用程序，并导入 `System.Linq`、`System.Threading` 和 `System.Threading.Tasks` 命名空间（如果尚未导入）。处理开始时，程序将启动一个新的 `Task`，该任务执行一个 LINQ 查询，该查询检查一个大型整数数组，仅查找其中 `x % 3 == 0` 为 `true` 的项。以下是该查询的*非并行*版本：

```
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("按任意键开始处理");
        Console.ReadKey();
        Console.WriteLine("正在处理");
        Task.Factory.StartNew(ProcessIntData);
        Console.ReadLine();
    }

    static void ProcessIntData()
    {
        // 获取一个非常大的整数数组。
        int[] source = Enumerable.Range(1, 10_000_000).ToArray();
        // 查找 num % 3 == 0 为 true 的数字，并按降序返回。
        int[] modThreeIsZero = (
            from num in source
            where num % 3 == 0
            orderby num descending
            select num).ToArray();
        Console.WriteLine($"找到 { modThreeIsZero.Count()} 个匹配查询的数字！");
    }
}
```

### 选择加入 PLINQ 查询

如果你想告知 TPL 尽可能并行执行此查询，则应使用 `AsParallel()` 扩展方法，如下所示：

```
static void ProcessIntData()
{
    // 获取一个非常大的整数数组。
    int[] source = Enumerable.Range(1, 10_000_000).ToArray();
    // 使用 AsParallel() 并行查找 num % 3 == 0 为 true 的数字，并按降序返回。
    int[] modThreeIsZero = (
        from num in source.AsParallel()
        where num % 3 == 0
        orderby num descending
        select num).ToArray();
    Console.WriteLine($"找到 { modThreeIsZero.Count()} 个匹配查询的数字！");
}
```

通过添加 `AsParallel()`，你已将 LINQ 查询转换为 PLINQ 查询。现在，TPL 将尝试并行化 `where`、`orderby` 和 `select` 子句的操作。与使用 `Parallel.For` 或 `Parallel.ForEach` 相比，PLINQ 提供了一种更简洁的并行化数据处理方式，特别是对于基于查询的操作。

### 取消 PLINQ 查询

PLINQ 查询也可以被取消。为此，你需要使用 `WithCancellation()` 扩展方法并提供一个 `CancellationToken`。以下是一个示例，展示了如何在用户按下某个键时取消长时间运行的 PLINQ 查询：

```
using System;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;

class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("按任意键开始处理，按 'C' 键取消。");
        Console.ReadKey();

        // 创建一个取消令牌源。
        var cts = new CancellationTokenSource();

        // 启动一个任务来处理数据。
        Task.Factory.StartNew(() => ProcessIntData(cts.Token));

        // 等待用户输入取消命令。
        while (true)
        {
            var key = Console.ReadKey(true);
            if (key.KeyChar == 'C' || key.KeyChar == 'c')
            {
                cts.Cancel();
                break;
            }
        }

        Console.WriteLine("处理已取消。");
        Console.ReadLine();
    }

    static void ProcessIntData(CancellationToken token)
    {
        int[] source = Enumerable.Range(1, 10_000_000).ToArray();

        try
        {
            int[] modThreeIsZero = (
                from num in source.AsParallel().WithCancellation(token)
                where num % 3 == 0
                orderby num descending
                select num).ToArray();

            Console.WriteLine($"找到 { modThreeIsZero.Count()} 个匹配查询的数字！");
        }
        catch (OperationCanceledException)
        {
            Console.WriteLine("查询已被取消。");
        }
    }
}
```

在这个例子中，`WithCancellation(token)` 方法将取消令牌传递给 PLINQ 查询。如果在查询执行期间调用了 `cts.Cancel()`，PLINQ 框架将抛出一个 `OperationCanceledException`，从而允许你优雅地处理取消操作。

### 控制并行度

你还可以使用 `WithDegreeOfParallelism()` 方法来控制 PLINQ 查询使用的最大处理器数量。这对于避免在资源有限的系统上过度消耗 CPU 或与其他进程竞争资源非常有用。

```
int[] modThreeIsZero = (
    from num in source.AsParallel().WithDegreeOfParallelism(4)
    where num % 3 == 0
    orderby num descending
    select num).ToArray();
```

在这个例子中，`WithDegreeOfParallelism(4)` 指定 PLINQ 最多使用 4 个处理器核心来并行执行查询。

### PLINQ 的优势与注意事项

PLINQ 的主要优势在于它能够自动并行化 LINQ 查询，从而简化并行编程模型。它特别适用于数据并行任务，其中对大型集合的每个元素执行相同的操作。

然而，需要注意的是，并非所有查询都适合并行化。对于小型集合或计算密集型操作，PLINQ 的并行化开销可能会超过其带来的性能收益。PLINQ 框架会尝试进行启发式分析，以决定是否并行化查询，但了解其工作原理有助于你编写更高效的代码。

此外，PLINQ 查询中操作的顺序可能与顺序执行时不同，特别是当使用 `AsOrdered()` 方法时。如果你需要保持结果的顺序，可以使用 `AsOrdered()` 扩展方法，但这可能会对性能产生一定影响。

总之，PLINQ 是 .NET 中并行编程工具箱中的一个强大工具，它通过将熟悉的 LINQ 语法与并行执行相结合，为开发者提供了一种高效处理大规模数据集的方法。

```
int[] modThreeIsZero = (
from num in source.AsParallel()
where num % 3 == 0
orderby num descending select num).ToArray();
```

请注意，LINQ 查询的整体格式与你之前看到的章节完全相同。但是，通过包含对 `AsParallel()` 的调用，TPL 将尝试将工作负载传递给可用的 CPU。

### 取消 PLINQ 查询

还可以使用 `CancellationTokenSource` 对象在适当条件下（通常是由于用户干预）通知 PLINQ 查询停止处理。声明一个名为 `_cancelToken` 的类级别 `CancellationTokenSource` 对象，并更新 `Main()` 方法以接收用户输入。以下是相关的代码更新：

```
class Program
{
    static CancellationTokenSource _cancelToken =
        new CancellationTokenSource();
    static void Main(string[] args)
    {
        do
        {
            Console.WriteLine("按任意键开始处理");
            Console.ReadKey();
            Console.WriteLine("正在处理");
            Task.Factory.StartNew(ProcessIntData);
            Console.Write("输入 Q 退出：");
            string answer = Console.ReadLine();
            // 用户想退出吗？
            if (answer.Equals("Q",
                StringComparison.OrdinalIgnoreCase))
            {
                _cancelToken.Cancel();
                break;
            }
        } while (true);
        Console.ReadLine();
    }
}
```

现在，通过链式调用 `WithCancellation()` 扩展方法并传入令牌，告知 PLINQ 查询应留意传入的取消请求。此外，你还需要将此 PLINQ 查询包装在适当的 `try`/`catch` 作用域中，并处理可能的异常。以下是 `ProcessIntData()` 方法的最终版本：

```
static void ProcessIntData()
{
    // 获取一个非常大的整数数组。
    int[] source = Enumerable.Range(1, 10_000_000).ToArray();
    // 查找 num % 3 == 0 为 true 的数字，并按降序返回。
    int[] modThreeIsZero = null;
    try
    {
        modThreeIsZero = (from num in source.AsParallel().WithCancellation(_cancelToken.Token)
                           where num % 3 == 0
                           orderby num descending
                           select num).ToArray();
        Console.WriteLine();
        Console.WriteLine($"找到 {modThreeIsZero.Count()} 个匹配查询的数字！");
    }
    catch (OperationCanceledException ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

运行时，你需要快速按下 Q 和回车键，才能实际看到来自取消令牌的消息。在我的开发机器上，我大约有 1 秒的时间来退出，然后它就会自行完成。

## 使用 async/await 进行异步调用（已更新至 7.0/7.1）

我在这个（相当长的）章节中涵盖了很多内容。可以肯定的是，在任何框架中，构建、调试和理解复杂的多线程应用程序都具有挑战性。虽然 TPL、PLINQ 和委托类型可以在一定程度上简化问题（尤其是与其他平台和语言相比），但开发人员仍然需要相当精通各种高级技术的来龙去脉。

自 .NET 4.5（及至 .NET Core）发布以来，C# 编程语言已更新了两个新关键字，进一步简化了编写异步代码的过程。与本章中的所有示例相比，当你使用新的 `async` 和 `await` 关键字时，编译器将使用 `System.Threading` 和 `System.Threading.Tasks` 命名空间中的众多成员，为你生成大量线程代码。

### 初探 C# 的 `async` 和 `await` 关键字

C# 的 `async` 关键字用于限定方法、Lambda 表达式或匿名方法应以异步方式*自动*调用。没错，事实就是如此。只需用 `async` 修饰符标记一个方法，CoreCLR 就会创建一个新的执行线程来处理当前任务。此外，当你调用一个 `async` 方法时，`await` 关键字会*自动*暂停当前线程的任何进一步活动，直到任务完成，同时让调用线程自由地继续执行其原有流程。

为了说明这一点，创建一个名为 `FunWithCSharpAsync` 的控制台应用程序，并将 `System.Threading`、`System.Threading.Tasks` 和 `System.Collections.Generic` 命名空间导入到 `Program.cs` 中。添加一个名为 `DoWork()` 的方法，该方法强制调用线程等待五秒钟。目前代码如下：

```
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine(" Fun With Async ===>");
        Console.WriteLine(DoWork());
        Console.WriteLine("Completed");
        Console.ReadLine();
    }
    static string DoWork()
    {
        Thread.Sleep(5_000);
        return "Done with work!";
    }
}
```

现在，根据你在本章学到的知识，你知道如果运行这个程序，你需要等待五秒钟才能进行其他任何操作。如果这是一个图形界面应用程序，整个屏幕将会被锁定，直到工作完成。

如果你使用本章之前展示的任何技术来使程序更具响应性，你将面临大量工作。然而，自 .NET 4.5 起，你可以编写以下 C# 代码：

```
static async Task Main(string[] args)
{
    ...
    string message = await DoWorkAsync();
    Console.WriteLine(message);
    ...
}
static string DoWork()
{
    Thread.Sleep(5_000);
    return "Done with work!";
}
static async Task DoWorkAsync()
{
    return await Task.Run(() =>
    {
        Thread.Sleep(5_000);
        return "Done with work!";
    });
}
```

> **注意**：能够用 `async` 修饰 `Main` 方法是 C# 7.1 的新特性。

请注意 `await` 关键字位于将要异步调用的方法名称*之前*。这一点很重要：如果你用 `async` 关键字修饰了一个方法，但内部没有至少一个以 `await` 为中心的方法调用，那么你实际上构建的是一个同步方法调用（事实上，编译器会因此给出一个警告）。

现在，请注意你需要使用 `System.Threading.Tasks` 命名空间中的 `Task` 类来重构你的 `Main()` 和 `DoWork()` 方法（后者被添加为 `DoWorkAsync()`）。基本上，与其直接返回一个特定的返回值（在当前示例中是 `string` 对象），不如返回一个 `Task<T>` 对象，其中泛型类型参数 `T` 是底层的实际返回值（到目前为止你能理解吗？）。如果方法没有返回值（如 `Main` 方法），那么你只需使用 `Task` 而不是 `Task<T>`。

`DoWorkAsync()` 的实现现在直接返回一个 `Task<T>` 对象，即 `Task.Run()` 的返回值。`Run()` 方法接受一个 `Func<>` 或 `Action<>` 委托，正如你在本文中目前所了解的，你可以通过使用 Lambda 表达式来简化工作。基本上，你的新版本 `DoWorkAsync()` 本质上是在表达以下内容：

> *当你调用我时，我将运行一个新任务。这个任务会使调用线程休眠五秒钟，任务完成后，它会给我一个字符串返回值。我会将这个字符串放入一个新的 `Task<string>` 对象中，并将其返回给调用者。*
```

# C# 异步编程详解

将 `DoWorkAsync()` 的这个新实现翻译成更自然（更具诗意）的语言后，你对 `await` 标记的真正作用有了更深入的了解。这个关键字总是修饰一个返回 `Task` 对象的方法。当逻辑流程到达 `await` 标记时，调用线程在此方法中被挂起，直到调用完成。如果你运行这个版本的应用程序，你会发现 `Completed` 消息会出现在 `Done with work!` 消息之前。如果这是一个图形界面应用程序，用户可以在 `DoWorkAsync()` 方法执行期间继续使用 UI。

### 异步方法的命名约定

当然，你注意到了方法名从 `DoWork()` 改为了 `DoWorkAsync()`，但为什么要改呢？假设新版本的方法仍然命名为 `DoWork()`；然而，调用代码是这样实现的：

```csharp
//哎呀！这里没有 await 关键字！
string message = DoWork();
```

注意，你确实用 `async` 关键字标记了该方法，但你忽略了在 `DoWork()` 方法调用前使用 `await` 关键字作为修饰符。此时，你将遇到编译器错误，因为 `DoWork()` 的返回值是一个 `Task` 对象，而你正试图将其直接赋值给一个字符串变量。请记住，`await` 标记负责提取 `Task` 对象中包含的内部返回值。由于你没有使用这个标记，就导致了类型不匹配。

> **注意**：“可等待”方法就是返回 `Task<T>` 的方法。

鉴于返回 `Task` 对象的方法现在可以通过 `async` 和 `await` 标记以非阻塞方式调用，微软建议（作为最佳实践）任何返回 `Task` 的方法都应标记上 `Async` 后缀。这样，了解此命名约定的开发人员会得到一个视觉提示：如果他们打算在异步上下文中调用该方法，则需要使用 `await` 关键字。

> **注意**：使用 `async`/`await` 关键字的 GUI 控件事件处理程序（例如按钮的 `Click` 处理程序）不遵循此命名约定（按照惯例——请原谅这种冗余说法！）。

### 返回 Void 的异步方法

目前，你的 `DoWorkAsync()` 方法返回一个 `Task`，其中包含调用者将通过 `await` 关键字透明获取的“真实数据”。但是，如果你想构建一个返回 void 的异步方法（如 `Main` 方法）呢？在这种情况下，你使用非泛型的 `Task` 类并省略任何 `return` 语句，如下所示：

```csharp
static async Task MethodReturningVoidAsync()
{
    await Task.Run(() => { /* 在此处执行一些工作... */
        Thread.Sleep(4_000);
    });
    Console.WriteLine("Void method completed");
}
```

此方法的调用者将像这样使用 `await` 和 `async` 关键字：

```csharp
await MethodReturningVoidAsync();
Console.WriteLine("Void method complete");
```

### 包含多个 Await 的异步方法

单个异步方法在其实现中包含多个 `await` 上下文是完全允许的。以下代码是完全可接受的：

```csharp
static async Task MultipleAwaits()
{
    await Task.Run(() => { Thread.Sleep(2_000); });
    Console.WriteLine("第一个任务完成！");
    await Task.Run(() => { Thread.Sleep(2_000); });
    Console.WriteLine("第二个任务完成！");
    await Task.Run(() => { Thread.Sleep(2_000); });
    Console.WriteLine("第三个任务完成！");
}
```

同样，这里的每个任务除了将当前线程挂起一段时间外，并没有做太多事情；然而，这些任务可以代表任何工作单元（例如调用 Web 服务、读取数据库等）。

另一种选择是不对每个任务使用 `await`，而是等待它们全部完成。这是一种更常见的情况：有三件事（检查邮件、更新服务器、下载文件）必须完成，它们可以并行执行，但必须作为一个批次全部完成。以下是使用 `Task.WhenAll()` 方法更新后的代码：

```csharp
static async Task MultipleAwaits()
{
    var task1 = Task.Run(() =>
    {
        Thread.Sleep(2_000);
        Console.WriteLine("第一个任务完成！");
    });
    var task2 = Task.Run(() =>
    {
        Thread.Sleep(1_000);
        Console.WriteLine("第二个任务完成！");
    });
    var task3 = Task.Run(() =>
    {
        Thread.Sleep(1_000);
        Console.WriteLine("第三个任务完成！");
    });
    await Task.WhenAll(task1, task2, task3);
}
```

现在运行程序时，你会看到三个任务按照 `Sleep` 时间最短的顺序触发。

```
Fun With Async ===>
工作完成！
Void 方法已完成
第二个任务完成！
第三个任务完成！
第一个任务完成！
已完成
```

还有一个 `WhenAny` 方法，它会返回最先完成的任务。为了演示 `WhenAny`，将 `MultipleAwaits` 方法的最后一行改为：

```csharp
await Task.WhenAny(task1, task2, task3);
```

执行此操作后，输出将变为：

```
Fun With Async ===>
工作完成！
Void 方法已完成
第二个任务完成！
已完成
第三个任务完成！
第一个任务完成！
```

### 从非异步方法调用异步方法

前面的每个示例都使用了 `async` 关键字，以便在 `async` 方法执行时将线程返回给调用代码。回顾一下，你只能在标记为 `async` 的方法中使用 `await` 关键字。如果你不能（或不想）将方法标记为 `async` 该怎么办？

幸运的是，还有其他调用异步方法的方式。如果你只是不使用 `await` 关键字，那么该方法中的代码会在 `async` 方法之后继续执行，而不会返回给调用者。如果你需要实际等待异步方法完成（这正是使用 `await` 关键字时发生的情况），有两种方法。

第一种是简单地使用 `Task<T>` 上的 `Result` 属性，或者 `Task`/`Task<T>` 方法上的 `Wait` 方法。（请记住，返回一个值的方法在异步时必须返回 `Task<T>`，而没有返回值的方法在异步时返回 `Task`）。如果方法失败，将返回一个 `AggregateException`。

你也可以调用 `GetAwaiter().GetResult()`，它实现的效果与异步方法中的 `await` 关键字相同，并且以与 `async`/`await` 相同的方式传播异常。然而，这些方法在文档中被标记为“不供外部使用”，这意味着它们将来可能会更改或消失。`GetAwaiter().GetResult()` 方法既适用于有返回值的方法，也适用于无返回值的方法。

**注意**

在 `Task<T>` 上使用 `Result` 还是 `GetAwaiter().GetResult()` 取决于你，大多数开发者会根据异常处理来决定。如果你的方法返回 `Task`，则必须使用 `GetAwaiter().GetResult()` 或 `Wait()`。

例如，你可以像这样调用 `DoWorkAsync()` 方法：

```csharp
Console.WriteLine(DoWorkAsync().Result);
Console.WriteLine(DoWorkAsync().GetAwaiter().GetResult());
```

要暂停执行直到返回 `void` 类型的异步方法完成，只需在 `Task` 上调用 `Wait()`，如下所示：

```csharp
MethodReturningVoidAsync().Wait();
```

### 在 catch 和 finally 块中使用 Await

C# 6 引入了在 `catch` 和 `finally` 块中使用 `await` 调用的能力。为此，方法本身必须是 `async` 的。以下代码示例演示了此功能：

```
static async Task MethodWithTryCatch()
{
    try
    {
        //执行一些工作
        return "Hello";
    }
    catch (Exception ex)
    {
        await LogTheErrors();
        throw;
    }
    finally
    {
        await DoMagicCleanUp();
    }
}
```

## 通用化异步返回类型（C# 7.0 新特性）

在 C# 7 之前，`async` 方法唯一可用的返回类型是 `Task`、`Task<T>` 和 `void`。C# 7 允许使用其他返回类型，只要它们遵循 `async` 模式即可。一个具体的例子是 `ValueTask`。要查看其实际效果，请创建如下代码：

```
static async ValueTask ReturnAnInt()
{
    await Task.Delay(1_000);
    return 5;
}
```

所有相同的规则都适用；它只是一个用于值类型的 `Task`，而不是强制在堆上分配对象。

## 局部函数（C# 7.0 新特性）

局部函数在第 4 章中引入，并在第 8 章中与迭代器一起使用。它们对于异步方法也很有用。为了演示其好处，你需要先看到问题所在。添加一个名为 `MethodWithProblems()` 的新方法，并添加以下代码：

```
static async Task MethodWithProblems(int firstParam, int secondParam)
{
    Console.WriteLine("进入");
    await Task.Run(() =>
    {
        //调用长时间运行的方法
        Thread.Sleep(4_000);
        Console.WriteLine("第一个完成");
        //调用另一个长时间运行的方法，但由于第二个参数超出范围而失败
        Console.WriteLine("发生了糟糕的事情");
    });
}
```

场景是第二个长时间运行的任务由于输入数据无效而失败。你可以在方法开头添加检查（并且应该这样做），但由于整个方法是异步的，因此无法保证检查何时执行。更好的做法是在调用代码继续执行之前立即进行检查。在以下更新中，检查以同步方式完成，然后私有函数以异步方式执行。

```
static async Task MethodWithProblemsFixed(int firstParam, int secondParam)
{
    Console.WriteLine("进入");
    if (secondParam < 0)
    {
        Console.WriteLine("错误数据");
        return;
    }
    await Task.Run(() =>
    {
        //调用长时间运行的方法
        Thread.Sleep(4_000);
        Console.WriteLine("第一个完成");
        //调用另一个长时间运行的方法，但由于第二个参数超出范围而失败
        Console.WriteLine("发生了糟糕的事情");
    });
}
```

## 取消异步/等待操作

在 async/await 模式中同样可以实现取消操作，而且比 `Parallel.ForEach` 简单得多。为了演示，我们将使用本章前面用过的同一个 WPF 项目。你可以重用该项目，也可以在解决方案资源管理器中右键单击解决方案名称，选择“添加”➤“项目”，并将其命名为 `PictureHandlerWithAsyncAwait`，从而向解决方案中添加一个新的 WPF 应用（.NET Core）。请确保通过右键单击新项目名称并选择“设为启动项目”，将新项目设置为启动项目。添加 `System.Drawing.Common` NuGet 包（以下命令行必须在一行内输入）：

```
dotnet add PictureHandlerWithAsyncAwait package System.Drawing.Common
```

将 XAML 替换为与之前 WPF 项目完全相同的内容，但将标题改为“Picture Handler with Async/Await”。

在 `MainWindow.xaml.cs` 文件中，确保已添加以下 using 指令：

```
using System;
using System.IO;
using System.Threading;
using System.Threading.Tasks;
using System.Windows;
using System.Drawing;
```

接下来，为 `CancellationToken` 添加一个类级变量，并添加取消按钮的事件处理程序：

```
private CancellationTokenSource _cancelToken = null;
private void cmdCancel_Click(object sender, EventArgs e)
{
    _cancelToken.Cancel();
}
```

处理过程与之前的示例相同：获取图片目录，创建输出目录，获取图片文件，旋转它们，并保存到新目录。这个新版本将使用异步方法来完成工作，而不是使用 `Parallel.ForEach`，并且方法签名接受一个 `CancellationToken` 作为参数。输入以下代码：

```
private async void cmdProcess_Click(object sender, EventArgs e)
{
    _cancelToken = new CancellationTokenSource();
    var basePath = Directory.GetCurrentDirectory();
    var pictureDirectory =
        Path.Combine(basePath, "TestPictures");
    var outputDirectory =
        Path.Combine(basePath, "ModifiedPictures");
    Directory.CreateDirectory(outputDirectory);
    string[] files = Directory.GetFiles(
        pictureDirectory, "*.jpg", SearchOption.AllDirectories);
    try
    {
        foreach(string file in files)
        {
            try
            {
                await ProcessFile(
                    file, outputDirectory,_cancelToken.Token);
            }
            catch (OperationCanceledException ex)
            {
                Console.WriteLine(ex);
                throw;
            }
        }
    }
    catch (OperationCanceledException ex)
    {
        Console.WriteLine(ex);
        throw;
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex);
        throw;
    }
    _cancelToken = null;
    this.Title = "Processing complete";
}
```

在初始设置之后，代码会遍历文件，并为每个文件异步调用 `ProcessFile`。对 `ProcessFile` 的调用被包裹在 try-catch 块中，并且 `CancellationToken` 被传递给 `ProcessFile` 方法。如果在 `CancellationTokenSource` 上执行了 `Cancel()`（例如当用户单击取消按钮时），则会抛出 `OperationCanceledException`。

`注意`

try-catch 代码可以位于调用链中的任何位置（你很快就会看到）。将其放在第一次调用处还是异步方法本身，纯粹取决于个人偏好和应用程序需求。

最后要添加的方法是 `ProcessFile` 方法。

```
private async Task ProcessFile(string currentFile,
string outputDirectory, CancellationToken token)
{
string filename = Path.GetFileName(currentFile);
using (Bitmap bitmap = new Bitmap(currentFile))
{
try
{
await Task.Run(() =>
{
bitmap.RotateFlip(RotateFlipType.Rotate180FlipNone);
bitmap.Save(
Path.Combine(outputDirectory, filename));
Dispatcher?.Invoke(() =>
{
this.Title = $"Processing {filename}";
});
}
,token);
}
catch (OperationCanceledException ex)
{
Console.WriteLine(ex);
throw;
}
}
}
```

此方法使用了 `Task.Run` 方法的另一个重载，该重载接受 `CancellationToken` 作为参数。`Task.Run` 调用被包裹在 `try-catch` 块中（就像调用代码一样），以防用户单击取消按钮。

## 异步流（C# 8.0 新特性）

C# 8.0 中的新特性，流（将在第 20 章中介绍）可以异步创建和使用。返回异步流的方法：

- 使用 `async` 修饰符声明
- 返回 `IAsyncEnumerable<T>`
- 包含 `yield return` 语句（将在第 8 章中介绍）以返回异步流中的连续元素

请看以下示例：

```csharp
public static async IAsyncEnumerable GenerateSequence()
{
for (int i = 0; i < 20; i++)
{
await Task.Delay(100);
yield return i;
}
}
```

该方法被声明为 `async`，返回 `IAsyncEnumerable<int>`，并使用 `yield return` 从序列中返回整数。要调用此方法，请将以下代码添加到你的 `Main` 方法中：

```csharp
await foreach (var number in GenerateSequence())
{
Console.WriteLine(number);
}
```

## 总结 async 和 await

本节包含大量示例；以下是本节的关键点：

- 方法（以及 lambda 表达式或匿名方法）可以使用 `async` 关键字标记，以使该方法能够以非阻塞方式执行工作。
- 使用 `async` 关键字标记的方法（以及 lambda 表达式或匿名方法）将同步运行，直到遇到 `await` 关键字。
- 单个 `async` 方法可以包含多个 `await` 上下文。
- 当遇到 `await` 表达式时，调用线程将被挂起，直到等待的任务完成。在此期间，控制权将返回给方法的调用者。
- `await` 关键字会隐藏返回的 `Task` 对象，使其看起来像是直接返回底层返回值。没有返回值的方法则直接返回 `void`。
- 参数检查和其他错误处理应在方法的主体部分完成，而实际的 `async` 部分应移至私有函数。
- 对于栈变量，`ValueTask` 比 `Task` 对象更高效，后者可能会导致装箱和拆箱。
- 按照命名约定，应异步调用的方法应使用 `Async` 后缀标记。

# 总结

本章首先考察了 `System.Threading` 命名空间的作用。正如你所了解的，当应用程序创建额外的执行线程时，结果是该程序能够（看起来是）同时执行多项任务。你还研究了保护线程敏感代码块的几种方法，以确保共享资源不会变成无法使用的垃圾数据单元。

然后，本章考察了 .NET 4.0 引入的用于多线程开发的一些新模型，特别是任务并行库（`TPL`）和 `PLINQ`。最后，我通过介绍 `async` 和 `await` 关键字的作用来结束本章。正如你所看到的，这些关键字在后台使用了 `TPL` 框架的许多类型；然而，编译器为你完成了大部分工作，以创建复杂的线程和同步代码。