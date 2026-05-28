# 返回一个布尔值，指示此线程是否已启动（且尚未终止或中止）。

## `IsBackground`

获取或设置一个值，指示此线程是否为“后台线程”（稍后将详细介绍）。

## `Name`

允许你为线程设置一个友好的文本名称。

## `Priority`

获取或设置线程的优先级，其值可赋为 `ThreadPriority` 枚举中的某一项。

*(续)*

**表 15-3.** *(续)*

| **实例级成员** | **含义** |
|---------------------------|----------------------|
| `ThreadState` | 获取此线程的状态，其值可赋为 `ThreadState` 枚举中的某一项。 |
| `Abort()` | 指示 .NET Core 运行时尽快终止该线程。 |
| `Interrupt()` | 从适当的等待期间中断（例如唤醒）当前线程。 |
| `Join()` | 阻塞调用线程，直到指定线程（即调用 `Join()` 的线程）退出。 |
| `Resume()` | 恢复先前已挂起的线程。 |
| `Start()` | 指示 .NET Core 运行时尽快执行该线程。 |
| `Suspend()` | 挂起线程。如果线程已挂起，则调用 `Suspend()` 无效。 |

> **注意：** 中止或挂起活动线程通常被认为是不好的做法。这样做时，线程有可能（尽管可能性很小）在被打断或终止时“泄漏”其工作负载。

## 获取当前执行线程的统计信息

回想一下，可执行程序集的入口点（即顶级语句或 `Main()` 方法）在主执行线程上运行。为了说明 `Thread` 类型的基本用法，假设你有一个名为 `ThreadStats` 的新控制台应用程序项目。如你所知，静态的 `Thread.CurrentThread` 属性会检索一个代表当前正在执行线程的 `Thread` 对象。一旦获取了当前线程，你就可以打印出各种统计信息，如下所示：

```csharp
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

### `Name` 属性

请注意，`Thread` 类支持一个名为 `Name` 的属性。如果你不设置此值，`Name` 将返回一个空字符串。但是，一旦你为给定的 `Thread` 对象分配了一个友好的字符串名称，就可以大大简化调试工作。如果你使用的是 Visual Studio，可以在调试会话期间访问“线程”窗口（程序运行时，选择**调试** > **窗口** > **线程**）。从图 15-1 可以看出，你可以快速识别要诊断的线程。

**图 15-1.** 使用 Visual Studio 调试线程

### `Priority` 属性

接下来，请注意 `Thread` 类型定义了一个名为 `Priority` 的属性。默认情况下，所有线程的优先级级别都是 `Normal`。但是，你可以在线程生命周期的任何时刻使用 `Priority` 属性和相关的 `System.Threading.ThreadPriority` 枚举来更改它，如下所示：

```csharp
public enum ThreadPriority
{
    Lowest,
    BelowNormal,
    Normal, // 默认值。
    AboveNormal,
    Highest
}
```

如果你将线程的优先级级别设置为默认值（`ThreadPriority.Normal`）以外的值，请理解你无法直接控制线程调度程序何时在线程之间切换。线程的优先级级别向 .NET Core 运行时提示了线程活动的重要性。因此，优先级为 `ThreadPriority.Highest` 的线程并不一定保证被赋予最高优先级。

同样，如果线程调度程序正忙于处理某个给定任务（例如，同步对象、切换线程或移动线程），优先级级别很可能会相应改变。但是，在其他条件相同的情况下，.NET Core 运行时将读取这些值，并指示线程调度程序如何最佳地分配时间片。具有相同线程优先级的线程应该获得相同的时间来执行其工作。

在大多数情况下，你很少（如果有的话）需要直接更改线程的优先级级别。理论上，可以提高一组线程的优先级级别，从而阻止较低优先级的线程以其所需的级别执行（因此请谨慎使用）。

## 手动创建辅助线程

当你希望以编程方式创建额外的线程来执行某些工作单元时，在使用 `System.Threading` 命名空间中的类型时，请遵循以下可预测的流程：

1. 创建一个方法作为新线程的入口点。

2. 创建一个新的 `ParameterizedThreadStart`（或 `ThreadStart`）委托，并将步骤 1 中定义的方法的地址传递给构造函数。

3. 创建一个 `Thread` 对象，并将 `ParameterizedThreadStart`/`ThreadStart` 委托作为构造函数参数传递。

4. 建立任何初始线程特征（名称、优先级等）。

5. 调用 `Thread.Start()` 方法。这将尽快在步骤 2 中创建的委托所引用的方法处启动线程。

如步骤 2 所述，你可以使用两种不同的委托类型来“指向”辅助线程将要执行的方法。`ThreadStart` 委托可以指向任何不接受参数且不返回任何值的方法。当方法设计为在后台简单运行而无需进一步交互时，此委托非常有用。

`ThreadStart` 的局限性在于你无法传入参数进行处理。但是，`ParameterizedThreadStart` 委托类型允许传入一个 `System.Object` 类型的参数。鉴于任何内容都可以表示为 `System.Object`，你可以通过自定义类或结构传入任意数量的参数。但请注意，`ThreadStart` 和 `ParameterizedThreadStart` 委托只能指向返回 `void` 的方法。

### 使用 `ThreadStart` 委托

为了说明构建多线程应用程序的过程（并演示其有用性），假设你有一个名为 `SimpleMultiThreadApp` 的控制台应用程序项目，该项目允许最终用户选择应用程序是使用单个主线程执行其任务，还是使用两个独立的执行线程来分担其工作负载。

假设你已经导入了 `System.Threading` 命名空间，第一步是定义一个方法来执行（可能的）辅助线程的工作。为了专注于构建多线程程序的机制，此方法将简单地向控制台窗口打印一系列数字，每次循环暂停大约两秒钟。以下是 `Printer` 类的完整定义：

```csharp
namespace SimpleMultiThreadApp;

public class Printer
{
    public void PrintNumbers()
    {
        // 显示线程信息。
        Console.WriteLine("-> {0} 正在执行 PrintNumbers()",
            Thread.CurrentThread.Name);

        // 打印数字。
        Console.Write("你的数字: ");
        for(int i = 0; i < 10; i++)
        {
            Console.Write("{0}, ", i);
            Thread.Sleep(2000);
        }
        Console.WriteLine();
    }
}
```

# 多线程编程示例

现在，在 `Program.cs` 中，你将添加顶级语句，首先提示用户确定是使用一个线程还是两个线程来执行应用程序的工作。如果用户请求单个线程，你只需在主线程中调用 `PrintNumbers()` 方法。但如果用户指定两个线程，你将创建一个指向 `PrintNumbers()` 的 `ThreadStart` 委托，将此委托对象传递给新 `Thread` 对象的构造函数，并调用 `Start()` 通知 .NET Core 运行时该线程已准备好进行处理。以下是完整实现：

```csharp
using SimpleMultiThreadApp;

Console.WriteLine("***** 神奇的线程应用 *****\n");

Console.Write("你想要 [1] 个还是 [2] 个线程？ ");

string threadCount = Console.ReadLine();

// 命名当前线程。

Thread primaryThread = Thread.CurrentThread;

primaryThread.Name = "Primary";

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

backgroundThread.Name = "Secondary";

backgroundThread.Start();

break;

case "1":

p.PrintNumbers();

break;

default:

Console.WriteLine("我不知道你想要什么……你得到一个线程。");

goto case "1";

}

// 做一些额外的工作。

Console.WriteLine("这是主线程上的工作，我们已经完成了。");

Console.ReadLine();
```

现在，如果你使用单个线程运行此程序，你会发现直到整个数字序列打印到控制台后，最终的控制台输出才会显示消息。由于你在每个数字打印后显式暂停大约两秒钟，这将导致最终用户体验不佳。但是，如果你选择两个线程，消息框会立即显示，因为一个独立的 `Thread` 对象负责将数字打印到控制台。

## 使用 `ParameterizedThreadStart` 委托

回想一下，`ThreadStart` 委托只能指向返回 `void` 且不带参数的方法。虽然这在某些情况下可能适用，但如果你想将数据传递给在辅助线程上执行的方法，则需要使用 `ParameterizedThreadStart` 委托类型。为了说明这一点，创建一个名为 `AddWithThreads` 的新控制台应用程序项目。现在，鉴于 `ParameterizedThreadStart` 可以指向任何接受 `System.Object` 参数的方法，你将创建一个包含要相加数字的自定义类型，如下所示：

```csharp
namespace AddWithThreads;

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

接下来，在 `Program.cs` 文件中创建一个方法，该方法将接受一个 `AddParams` 参数并打印两个数字的和，如下所示：

```csharp
void Add(object data)
{
    if (data is AddParams ap)
    {
        Console.WriteLine("Add() 中线程的 ID：{0}",
            Environment.CurrentManagedThreadId);
        Console.WriteLine("{0} + {1} 等于 {2}",
            ap.a, ap.b, ap.a + ap.b);
    }
}
```

`Program.cs` 中的代码很简单。只需使用 `ParameterizedThreadStart` 而不是 `ThreadStart`，如下所示：

```csharp
using AddWithThreads;

Console.WriteLine("***** 使用线程对象进行加法 *****");
Console.WriteLine("Main() 中线程的 ID：{0}",
    Environment.CurrentManagedThreadId);

// 创建一个 AddParams 对象以传递给辅助线程。
AddParams ap = new AddParams(10, 10);
Thread t = new Thread(new ParameterizedThreadStart(Add));
t.Start(ap);

// 强制等待以让其他线程完成。
Thread.Sleep(5);

Console.ReadLine();
```

## `AutoResetEvent` 类

在前几个示例中，没有一种干净的方法来知道辅助线程何时完成其工作。在最后一个示例中，使用任意时间调用了 `Sleep` 以让其他线程完成。强制一个线程等待另一个线程完成的一种简单且线程安全的方法是使用 `AutoResetEvent` 类。

在需要等待的线程中，创建此类的一个实例，并向构造函数传入 `false` 以表示你尚未收到通知。然后，在你愿意等待的位置，调用 `WaitOne()` 方法。以下是对 `Program.cs` 类的更新，它将使用一个静态级别的 `AutoResetEvent` 成员变量来实现此操作：

```csharp
AutoResetEvent _waitHandle = new AutoResetEvent(false);

Console.WriteLine("***** Adding with Thread objects *****");

Console.WriteLine("ID of thread in Main(): {0}",
    Environment.CurrentManagedThreadId);

AddParams ap = new AddParams(10, 10);
Thread t = new Thread(new ParameterizedThreadStart(Add));
t.Start(ap);

// Wait here until you are notified!
_waitHandle.WaitOne();

Console.WriteLine("Other thread is done!");
Console.ReadLine();
```

当其他线程完成其工作负载时，它将在同一个 `AutoResetEvent` 类型的实例上调用 `Set()` 方法。

```csharp
void Add(object data)
{
    if (data is AddParams ap)
    {
        Console.WriteLine("ID of thread in Add(): {0}",
            Environment.CurrentManagedThreadId);
        Console.WriteLine("{0} + {1} is {2}",
            ap.a, ap.b, ap.a + ap.b);

        // Tell other thread we are done.
        _waitHandle.Set();
    }
}
```

## 前台线程与后台线程

现在你已经了解了如何使用 `System.Threading` 命名空间以编程方式创建新的执行线程，让我们正式区分前台线程和后台线程：

- **前台线程**可以阻止当前应用程序终止。.NET Core 运行时在所有前台线程结束之前，不会关闭应用程序（即卸载宿主 `AppDomain`）。

- **后台线程**（有时称为*守护线程*）被 .NET Core 运行时视为可随时忽略的可消耗执行路径（即使它们当前正在处理某个工作单元）。因此，如果所有前台线程都已终止，则当应用程序域卸载时，所有后台线程都会被自动终止。

需要注意的是，前台线程和后台线程*并不*等同于主线程和工作线程。默认情况下，通过 `Thread.Start()` 方法创建的每个线程都自动是前台线程。再次强调，这意味着 `AppDomain` 在所有执行线程完成其工作单元之前不会卸载。在大多数情况下，这正是你所需的行为。

# 第 15 章 ■ 多线程、并行与异步编程

然而，为了论证起见，假设你想在应作为后台线程的辅助线程上调用`Printer.PrintNumbers()`。这意味着由`Thread`类型（通过`ThreadStart`或`ParameterizedThreadStart`委托）指向的方法应能在所有前台线程完成工作后安全地停止。配置这样的线程只需将`IsBackground`属性设置为`true`。

创建一个名为`BackgroundThreads`的新控制台应用程序，并将`Printer.cs`文件复制到新项目中。将`Printer`类的命名空间更新为`BackgroundThreads`，如下所示：

```csharp
namespace BackgroundThreads;

public class Printer
{
    ...
}
```

将`Program.cs`文件更新为以下内容：

```csharp
using BackgroundThreads;

Console.WriteLine("***** Background Threads *****\n");

Printer p = new Printer();
Thread bgroundThread =
    new Thread(new ThreadStart(p.PrintNumbers));

// This is now a background thread.
bgroundThread.IsBackground = true;
bgroundThread.Start();
```

请注意，此代码*没有*调用`Console.ReadLine()`来强制控制台保持可见直到你按下回车键。因此，当你运行应用程序时，它会立即关闭，因为`Thread`对象已被配置为后台线程。鉴于应用程序的入口点（此处显示为顶级语句或`Main()`方法）会触发主前台线程的创建，一旦该前台线程结束，应用程序就会终止，从而杀死后台线程。

`foreground`线程，一旦入口点中的逻辑完成，`AppDomain`会在辅助线程完成其工作之前卸载。

然而，如果你注释掉设置`IsBackground`属性的那一行，你会发现每个数字都会打印到控制台，因为所有前台线程必须完成其工作后，`AppDomain`才会从宿主进程中卸载。

在大多数情况下，当工作线程正在执行非关键任务，且该任务在程序的主要任务完成后不再需要时，将线程配置为后台类型会很有帮助。例如，你可以构建一个应用程序，每隔几分钟轮询邮件服务器以获取新邮件、更新当前天气状况或执行其他非关键任务。

## 并发问题

当你构建多线程应用程序时，程序需要确保任何共享数据都受到保护，以防止多个线程更改其值。鉴于`AppDomain`中的所有线程都可以并发访问应用程序的共享数据，想象一下如果多个线程同时访问同一数据点会发生什么。由于线程调度器会随机强制线程暂停其工作，如果线程 A 在完全完成其工作之前被踢出，会发生什么？线程 B 现在正在读取不稳定的数据。

为了说明并发问题，让我们构建另一个名为`MultiThreadedPrinting`的控制台应用程序项目。该应用程序将再次使用之前创建的`Printer`类，但这次`PrintNumbers()`方法将强制当前线程暂停一段随机生成的时间。

```csharp
namespace MultiThreadedPrinting;

public class Printer
{
    public void PrintNumbers()
    {
        // Display Thread info.
        Console.WriteLine("-> {0} is executing PrintNumbers()",
            Thread.CurrentThread.Name);

        // Print out numbers.
        for (int i = 0; i < 10; i++)
        {
            // Put thread to sleep for a random amount of time.
            Random r = new Random();
            Thread.Sleep(1000 * r.Next(5));
            Console.Write("{0}, ", i);
        }

        Console.WriteLine();
    }
}
```

调用代码负责创建一个包含十个（唯一命名的）`Thread`对象的数组，每个对象都调用同一个`Printer`对象的`同一个实例`上的方法，如下所示：

```csharp
using MultiThreadedPrinting;

Console.WriteLine("*****Synchronizing Threads *****\n");

Printer p = new Printer();

// Make 10 threads that are all pointing to the same
// method on the same object.
Thread[] threads = new Thread[10];
for (int i = 0; i < 10; i++)
{
    threads[i] = new Thread(new ThreadStart(p.PrintNumbers))
    {
        Name = $"Worker thread #{i}"
    };
}

// Now start each one.
foreach (Thread t in threads)
{
    t.Start();
}

Console.ReadLine();
```

在查看一些测试运行之前，让我们回顾一下问题。此`AppDomain`中的主线程开始时生成了十个辅助工作线程。每个工作线程被告知调用`同一个` `Printer`实例上的`PrintNumbers()`方法。鉴于你没有采取任何措施来锁定此对象的共享资源（控制台），当前线程很有可能在`PrintNumbers()`方法能够打印完整结果之前被踢出。因为你不知道这种情况何时（或是否）会发生，所以必然会得到不可预测的结果。例如，你可能会看到如下输出：

```
*****Synchronizing Threads *****
-> Worker thread #3 is executing PrintNumbers()
-> Worker thread #0 is executing PrintNumbers()
-> Worker thread #1 is executing PrintNumbers()
-> Worker thread #2 is executing PrintNumbers()
-> Worker thread #4 is executing PrintNumbers()
-> Worker thread #5 is executing PrintNumbers()
-> Worker thread #6 is executing PrintNumbers()
-> Worker thread #7 is executing PrintNumbers()
-> Worker thread #8 is executing PrintNumbers()
-> Worker thread #9 is executing PrintNumbers()
0, 0, 0, 0, 1, 0, 1, 0, 1, 0, 0, 0, 1, 0, 1, 1, 2, 3, 1, 2, 2, 2, 1, 2, 1, 1, 2, 2, 3, 3, 4,
3, 3, 2, 2, 3, 4, 3, 4, 5, 4, 5, 4, 4, 3, 6, 7, 2, 3, 4, 4, 4, 5, 6, 5, 3, 5, 8, 9, 6, 7, 4, 5, 6, 6, 5, 5, 5, 8, 5, 6, 7, 8, 7, 7, 6, 6, 6, 8, 9, 8, 7, 7, 7, 7, 9, 6, 8, 9, 8, 9, 9, 9, 8, 8, 7, 8, 9, 9, 9
```

现在，再多运行几次应用程序并检查输出。每次运行的结果很可能都不同。

**注意：** 如果你无法生成不可预测的输出，请将线程数从 10 增加到 100（例如），或者在程序中引入另一个对 `Thread.Sleep()` 的调用。最终，你会遇到并发问题。

这里显然存在一些问题。当每个线程都在告诉 `Printer` 打印数值数据时，线程调度器正在后台愉快地切换线程。结果就是输出不一致。你需要一种方法，以编程方式强制实现对共享资源的同步访问。正如你所料，`System.Threading` 命名空间提供了多种以同步为中心的类型。C# 编程语言也提供了一个关键字，专门用于在多线程应用程序中同步共享数据。

### 使用 C# `lock` 关键字进行同步

你可以用来同步对共享资源访问的第一种技术是 C# 的 `lock` 关键字。此关键字允许你定义一个必须在线程之间同步的语句范围。通过这样做，进入的线程无法中断当前线程，从而防止当前线程未完成其工作。`lock` 关键字要求你指定一个令牌（一个对象引用），线程必须获取该令牌才能进入 `lock` 作用域。当你试图锁定一个私有实例级方法时，你可以简单地传入当前类型的一个引用，如下所示：

```csharp
private void SomePrivateMethod()
{
    // 使用当前对象作为线程令牌。
    lock(this)
    {
        // 此作用域内的所有代码都是线程安全的。
    }
}
```

然而，如果你要锁定公共成员中的一段代码，更安全（且是最佳实践）的做法是声明一个私有对象成员变量作为锁令牌，如下所示：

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

无论如何，如果你检查 `PrintNumbers()` 方法，你会发现线程们争相访问的共享资源是控制台窗口。将对 `Console` 类型的所有交互限定在 `lock` 作用域内，如下所示：

```csharp
public void PrintNumbers()
{
    // 使用私有对象锁令牌。
    lock (threadLock)
    {
        // 显示线程信息。
        Console.WriteLine("-> {0} is executing PrintNumbers()",
            Thread.CurrentThread.Name);

        // 打印数字。
        Console.Write("Your numbers: ");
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

这样做时，你实际上设计了一个允许当前线程完成其任务的方法。一旦线程进入 `lock` 作用域，锁令牌（在此例中，是当前对象的一个引用）在其他线程将无法访问，直到 `lock` 作用域退出后锁被释放。因此，如果线程 A 获得了锁令牌，其他线程将无法进入任何使用相同锁令牌的作用域，直到线程 A 释放该锁令牌。

**注意：** 如果你试图锁定静态方法中的代码，只需声明一个 `private static` 对象成员变量作为锁令牌。

现在如果你运行应用程序，你会看到每个线程都有充足的时间来完成其工作。

```
*****同步线程 *****
-> 工作线程 #0 正在执行 PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> 工作线程 #1 正在执行 PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> 工作线程 #3 正在执行 PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
```

-> 工作线程 #2 正在执行 `PrintNumbers()`

你的数字：0, 1, 2, 3, 4, 5, 6, 7, 8, 9,

-> 工作线程 #4 正在执行 `PrintNumbers()`

你的数字：0, 1, 2, 3, 4, 5, 6, 7, 8, 9,

-> 工作线程 #5 正在执行 `PrintNumbers()`

你的数字：0, 1, 2, 3, 4, 5, 6, 7, 8, 9,

-> 工作线程 #7 正在执行 `PrintNumbers()`

你的数字：0, 1, 2, 3, 4, 5, 6, 7, 8, 9,

-> 工作线程 #6 正在执行 `PrintNumbers()`

你的数字：0, 1, 2, 3, 4, 5, 6, 7, 8, 9,

-> 工作线程 #8 正在执行 `PrintNumbers()`

你的数字：0, 1, 2, 3, 4, 5, 6, 7, 8, 9,

-> 工作线程 #9 正在执行 `PrintNumbers()`

你的数字：0, 1, 2, 3, 4, 5, 6, 7, 8, 9,

## 使用 `System.Threading.Monitor` 类型进行同步

C# 的 `lock` 语句是使用 `System.Threading.Monitor` 类的一种简写形式。

经过 C# 编译器处理后，一个 `lock` 作用域会解析为以下代码（你可以使用 `ildasm.exe` 验证）：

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

首先，请注意 `Monitor.Enter()` 方法是你作为参数传递给 `lock` 关键字的线程令牌的最终接收者。其次，`lock` 作用域内的所有代码都被包裹在一个 `try` 块中。相应的 `finally` 块确保无论是否发生任何可能的运行时异常，线程令牌都会被释放（通过 `Monitor.Exit()` 方法）。如果你修改 `MultiThreadPrinting` 程序以直接使用 `Monitor` 类型（如上所示），你会发现输出是相同的。

现在，鉴于 `lock` 关键字似乎比显式使用 `System.Threading.Monitor` 类型所需的代码更少，你可能会想直接使用 `Monitor` 类型有什么好处。简而言之，答案是控制。如果你使用 `Monitor` 类型，你可以指示活动线程等待一段时间（通过静态 `Monitor.Wait()` 方法），在当前线程完成时通知等待中的线程（通过静态 `Monitor.Pulse()` 和 `Monitor.PulseAll()` 方法），等等。

正如你所料，在大多数情况下，C# 的 `lock` 关键字就能满足需求。然而，如果你有兴趣了解 `Monitor` 类的其他成员，请查阅 .NET Core 文档。

## 使用 `System.Threading.Interlocked` 类型进行同步

尽管很难相信，但在你查看底层 CIL 代码之前，赋值和简单的算术运算并非原子操作。因此，`System.Threading` 命名空间提供了一种类型，允许你以比 `Monitor` 类型更少的开销原子性地操作单个数据点。`Interlocked` 类定义了表 15-4 中所示的关键静态成员。

**表 15-4.** `System.Threading.Interlocked` 类型的部分静态成员

| 成员 | 含义 |
|--------|----------------|
| `CompareExchange()` | 安全地测试两个值是否相等，如果相等，则将其中一个值与第三个值交换 |
| `Decrement()` | 安全地将值减 1 |
| `Exchange()` | 安全地交换两个值 |
| `Increment()` | 安全地将值加 1 |

虽然一开始可能看不出来，但在多线程环境中，原子性地改变单个值的过程非常常见。假设你有代码递增一个名为 `intVal` 的整型成员变量。与其编写如下同步代码：

## 线程同步与定时器

```csharp
int intVal = 5;
object myLockToken = new();
lock(myLockToken)
{
    intVal++;
}
```

你可以通过静态的 `Interlocked.Increment()` 方法来简化代码。只需将要递增的变量按引用传递即可。请注意，`Increment()` 方法不仅会调整传入参数的值，还会返回新值。

`intVal = Interlocked.Increment(ref intVal);`

除了 `Increment()` 和 `Decrement()` 之外，`Interlocked` 类型还允许你原子性地赋值数值和对象数据。例如，如果你想将一个成员变量的值赋为 83，可以避免使用显式的 `lock` 语句（或显式的 `Monitor` 逻辑），而使用 `Interlocked.Exchange()` 方法，如下所示：

```
var myInt = 27;
Interlocked.Exchange(ref myInt, 83);
Console.WriteLine(myInt);
```

最后，如果你想以线程安全的方式测试两个值是否相等并更改比较点，可以利用 `Interlocked.CompareExchange()` 方法，如下所示：

```
// 如果 i 的当前值是 83，则将 myInt 改为 99。
Interlocked.CompareExchange(ref myInt, 99, 83);
```

## 使用定时器回调进行编程

许多应用程序需要按固定时间间隔调用特定方法。例如，你可能有一个应用程序需要通过给定的辅助函数在状态栏上显示当前时间。另一个例子是，你可能希望应用程序每隔一段时间调用一个辅助函数来执行非关键的后台任务，例如检查新电子邮件。对于此类情况，你可以使用 `System.Threading.Timer` 类型以及一个名为 `TimerCallback` 的相关委托。

为了说明这一点，假设你有一个控制台应用程序项目（`TimerApp`），它将每秒打印一次当前时间，直到用户按下键终止应用程序。第一个明显的步骤是编写将由 `Timer` 类型调用的方法。

```
Console.WriteLine("***** Working with Timer type *****\n");
Console.ReadLine();

static void PrintTime(object state)
{
    Console.WriteLine("Time is: {0}",
        DateTime.Now.ToLongTimeString());
}
```

注意，`PrintTime()` 方法有一个 `System.Object` 类型的参数，并且返回 `void`。这是不可选的，因为 `TimerCallback` 委托只能调用匹配此签名的方法。传递给 `TimerCallback` 委托目标的值可以是任何类型的对象（在电子邮件示例中，此参数可能表示在此过程中要与之交互的 Microsoft Exchange 服务器的名称）。还要注意，由于此参数确实是 `System.Object`，你可以使用 `System.Array` 或自定义类/结构体传入多个参数。

下一步是配置一个 `TimerCallback` 委托的实例，并将其传递给 `Timer` 对象。除了配置 `TimerCallback` 委托之外，`Timer` 构造函数还允许你指定要传递给委托目标的可选参数信息（定义为 `System.Object`）、轮询方法的间隔以及首次调用前的等待时间（以毫秒为单位）。示例如下：

```
Console.WriteLine("***** Working with Timer type *****\n");

// 为 Timer 类型创建委托。
TimerCallback timeCB = new TimerCallback(PrintTime);

// 建立定时器设置。
Timer t = new Timer(
    timeCB, // TimerCallback 委托对象。
    null,   // 要传递给被调用方法的任何信息（无信息则为 null）。
    0,      // 开始前的等待时间（以毫秒为单位）。
    1000);  // 调用之间的时间间隔（以毫秒为单位）。

Console.WriteLine("Hit Enter key to terminate...");
Console.ReadLine();
```

在这种情况下，`PrintTime()` 方法将大约每秒被调用一次，并且不会向该方法传递任何额外信息。以下是输出结果：

```
***** Working with Timer type *****
Hit key to terminate...
Time is: 6:51:48 PM
Time is: 6:51:49 PM
Time is: 6:51:50 PM
Time is: 6:51:51 PM
Time is: 6:51:52 PM
Press any key to continue . . .
```

如果你确实想发送一些信息供委托目标使用，只需将第二个构造函数参数的 `null` 值替换为适当的信息，如下所示：

```
// 建立定时器设置。
Timer t = new Timer(timeCB, "Hello From C# 10.0", 0, 1000);
```

然后你可以按如下方式获取传入的数据：

```
static void PrintTime(object state)
{
    Console.WriteLine("Time is: {0}, Param is: {1}",
        DateTime.Now.ToLongTimeString(), state.ToString());
}
```

## 使用独立弃元（C# 7.0 新特性）

在前面的示例中，`Timer` 变量在任何执行路径中都没有被使用，因此它可以被替换为一个弃元，如下所示：

```
_ = new Timer(
    timeCB,                 // TimerCallback 委托对象。
    "Hello from C# 10.0",   // 要传递给被调用方法的任何信息
                            // （无信息则为 null）。
    0,                      // 开始前的等待时间（以毫秒为单位）。
    1000);                  // 调用之间的时间间隔（以毫秒为单位）。
```

## 理解线程池

本章中你将研究的下一个与线程相关的主题是运行时线程池的作用。启动一个新线程是有成本的，因此为了效率，线程池会保留已创建但未激活的线程，直到需要时再使用。为了允许你与此等待线程池进行交互，`System.Threading` 命名空间提供了 `ThreadPool` 类类型。

如果你想将方法调用排队，以便由池中的工作线程处理，可以使用 `ThreadPool.QueueUserWorkItem()` 方法。此方法已被重载，允许你指定一个可选的 `System.Object` 作为自定义状态数据，以及一个 `WaitCallback` 委托的实例。

```
public static class ThreadPool
{
    ...
    public static bool QueueUserWorkItem(WaitCallback callBack);
    public static bool QueueUserWorkItem(WaitCallback callBack,
        object state);
}
```

`WaitCallback` 委托可以指向任何以 `System.Object` 作为其唯一参数（表示可选的状态数据）且不返回任何内容的方法。请注意，如果在调用 `QueueUserWorkItem()` 时没有提供 `System.Object`，.NET Core 运行时会自动传递一个 `null` 值。为了说明如何将方法排队以供 .NET Core 运行时线程池使用，请思考以下程序（位于名为 `ThreadPoolApp` 的控制台应用程序中），该程序再次使用了 `Printer` 类型（确保将命名空间更新为 `ThreadPoolApp`）。然而，在这种情况下，你不是手动创建 `Thread` 对象数组，而是将池中的成员分配给 `PrintNumbers()` 方法。

```
using ThreadPoolApp;

Console.WriteLine("***** Fun with the .NET Core Runtime Thread Pool *****\n");
Console.WriteLine("Main thread started. ThreadID = {0}",
    Environment.CurrentManagedThreadId);

Printer p = new Printer();
WaitCallback workItem = new WaitCallback(PrintTheNumbers);

// 将方法排队十次。
for (int i = 0; i < 10; i++)
{
    ThreadPool.QueueUserWorkItem(workItem, p);
}

Console.WriteLine("All tasks queued");
Console.ReadLine();

static void PrintTheNumbers(object state)
{
    Printer task = (Printer)state;
    task.PrintNumbers();
}
```

此时，你可能想知道使用 .NET Core 运行时维护的线程池是否比显式创建`Thread`对象更有利。考虑一下利用线程池的这些好处：

*   线程池通过最小化必须创建、启动和停止的线程数量来高效地管理线程。
*   通过使用线程池，你可以专注于业务问题，而不是应用程序的线程基础设施。

然而，在某些情况下，手动线程管理是首选。示例如下：

*   如果你需要前台线程或必须设置线程优先级。池中的线程*始终*是后台线程，具有默认优先级（`ThreadPriority.Normal`）。
*   如果你需要一个具有固定标识的线程来中止、挂起或按名称发现它。

至此，你对`System.Threading`命名空间的探究就结束了。可以肯定的是，理解