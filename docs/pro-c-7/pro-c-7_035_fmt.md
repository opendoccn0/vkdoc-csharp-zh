# 19. 多线程、并行和异步编程

没有人喜欢使用一个执行缓慢的应用程序。此外，没有人喜欢在应用程序中启动一个任务（可能是通过单击工具栏项发起的），却导致程序的其他部分无法尽可能快地响应。在 .NET 发布之前，构建能够执行多个任务的应用程序通常需要编写使用 Windows 线程 API 的复杂 C++ 代码。值得庆幸的是，.NET 平台提供了多种方式，让你能够构建可以在独立执行路径上执行复杂操作的软件，而且痛点少得多。

本章首先定义“多线程应用程序”的整体性质。接下来，你将重新审视 .NET 委托类型，以研究其对异步方法调用的内在支持。正如你将看到的，这种技术允许你在辅助执行线程上调用方法，而无需手动创建或配置线程本身。

接下来，你将了解自 .NET 1.0 以来就存在的原始线程命名空间，特别是 `System.Threading`。在这里，你将考察许多类型（`Thread`、`ThreadStart` 等），它们允许你显式创建额外的执行线程并同步你的共享资源，这有助于确保多个线程能够以非易失性的方式共享数据。

本章的其余部分将考察 .NET 开发人员可以用来构建多线程软件的三种较新技术，特别是任务并行库 (TPL)、并行 LINQ (PLINQ) 以及 C# 中新的（自 C# 6 起）内在异步关键字（`async` 和 `await`）。正如你将看到的，这些特性可以极大地简化构建响应式多线程软件应用程序的方式。

## 进程/AppDomain/上下文/线程关系

在第 17 章中，线程被定义为可执行应用程序内的一条执行路径。虽然许多 .NET 应用程序可以愉快且高效地以单线程方式运行，但程序集的主线程（当 `Main()` 执行时由 CLR 生成）可以在任何时候创建辅助执行线程来执行额外的工作单元。通过创建额外的线程，你可以构建响应更快的（但在单核机器上不一定执行得更快）应用程序。

`System.Threading` 命名空间随 .NET 1.0 发布，提供了一种构建多线程应用程序的方法。`Thread` 类可能是核心类型，因为它代表一个给定的线程。如果你想以编程方式获取对当前正在执行某个成员的线程的引用，只需调用静态的 `Thread.CurrentThread` 属性，如下所示：

```csharp
static void ExtractExecutingThread()
{
    // Get the thread currently
    // executing this method.
    Thread currThread = Thread.CurrentThread;
}
```

在 .NET 平台下，应用程序域和线程之间不存在直接的一对一对应关系。实际上，一个给定的 `AppDomain` 在任何时候都可以有多个线程在其中执行。此外，一个特定的线程在其生命周期内并不局限于单个应用程序域。线程可以自由地跨越应用程序域边界，具体由 Windows OS 线程调度器和 .NET CLR 决定。

尽管活动线程可以在 `AppDomain` 边界之间移动，但一个给定的线程在任何时间点都只能在一个应用程序域内执行（换句话说，一个线程不可能同时在多个 `AppDomain` 中工作）。当你想要以编程方式获取托管当前线程的 `AppDomain` 时，可以调用静态的 `Thread.GetDomain()` 方法，如下所示：

```csharp
static void ExtractAppDomainHostingThread()
{
    // Obtain the AppDomain hosting the current thread.
    AppDomain ad = Thread.GetDomain();
}
```

单个线程也可能在任何时候被移入特定的上下文，并且可能根据 CLR 的意愿被重新定位到新的上下文中。当你想要获取线程当前正在执行的上下文时，可以使用静态的 `Thread.CurrentContext` 属性（它返回一个 `System.Runtime.Remoting.Contexts.Context` 对象），如下所示：

```csharp
static void ExtractCurrentThreadContext()
{
    // Obtain the context under which the
    // current thread is operating.
    Context ctx = Thread.CurrentContext;
}
```

再次强调，CLR 是负责将线程移入（和移出）应用程序域和上下文的实体。作为 .NET 开发者，你通常可以愉快地忽略给定线程最终会去哪里（或者它何时被放入新的边界）。尽管如此，你应该了解获取底层原语的多种方式。

## 并发问题

多线程编程的众多“乐趣”（读作：痛苦之处）之一在于，你几乎无法控制底层操作系统或 CLR 如何使用其线程。例如，如果你编写了一段创建新执行线程的代码，你无法保证该线程会立即执行。相反，这样的代码只是指示操作系统/CLR 尽快执行该线程（通常是在线程调度器轮到它的时候）。

此外，鉴于线程可以根据 CLR 的要求在应用程序和上下文边界之间移动，你必须注意应用程序的哪些方面是线程易变的（例如，受多线程访问影响）以及哪些操作是原子的（线程易变操作是危险的！）。

为了说明这个问题，假设一个线程正在调用某个特定对象的方法。现在假设该线程被线程调度器指示暂停其活动，以允许另一个线程访问同一个对象的同一个方法。

如果原始线程尚未完全完成其操作，那么第二个传入的线程可能会看到一个处于部分修改状态的对象。此时，第二个线程基本上是在读取虚假数据，这必然会导致极其奇怪（且难以发现）的 bug，这些 bug 甚至更难以重现和调试。

另一方面，原子操作在多线程环境中总是安全的。遗憾的是，.NET 基类库中很少有保证是原子的操作。即使是给成员变量赋值这样的操作也不是原子的！除非 .NET Framework 4.7 SDK 文档特别说明某个操作是原子的，否则你必须假定它是线程易变的并采取预防措施。

## 线程同步的作用

至此，应该清楚多线程程序本身是相当不稳定的，因为众多线程可以（或多或少）同时对共享资源进行操作。为了保护应用程序的资源免受可能的破坏，.NET 开发者必须使用任意数量的线程原语（例如锁、监视器、`[Synchronization]` 属性或语言关键字支持）来控制执行线程之间的访问。

尽管 .NET 平台无法完全消除构建健壮多线程应用程序的困难，但这个过程已经大大简化了。通过使用 `System.Threading` 命名空间中定义的类型、任务并行库（TPL）以及 C# 的 `async` 和 `await` 语言关键字，你可以以最小的麻烦来使用多个线程。

在深入探讨 `System.Threading` 命名空间、TPL 以及 C# 的 `async` 和 `await` 关键字之前，你将首先研究 .NET 委托类型如何用于以异步方式调用方法。虽然可以肯定，自 .NET 4.6 以来，新的 C# `async` 和 `await` 关键字为异步委托提供了一种更简单的替代方案，但了解如何与使用这种方法的代码进行交互仍然很重要（相信我；生产环境中有大量代码使用异步委托）。

## .NET 委托简要回顾

回顾一下，.NET 委托本质上是一个类型安全、面向对象的函数指针。当你定义一个 .NET 委托类型时，C# 编译器会构建一个派生自 `System.MulticastDelegate`（而 `System.MulticastDelegate` 又派生自 `System.Delegate`）的密封类。这些基类为每个委托提供了维护一个方法地址列表的能力，所有这些方法都可以在以后调用。考虑以下在第 10 章中首次定义的 `BinaryOp` 委托：

```csharp
// A C# delegate type.
public delegate int BinaryOp(int x, int y);
```

根据其定义，`BinaryOp` 可以指向任何接受两个整数（按值传递）作为参数并返回一个整数的方法。一旦编译，定义的程序集现在包含一个完整的类定义，该定义基于委托声明在构建项目时动态生成。对于 `BinaryOp`，这个类大致如下所示（以伪代码形式展示）：

```csharp
public sealed class BinaryOp : System.MulticastDelegate
{
    public BinaryOp(object target, uint functionAddress);
    public int Invoke(int x, int y);
    public IAsyncResult BeginInvoke(int x, int y,
        AsyncCallback cb, object state);
    public int EndInvoke(IAsyncResult result);
}
```

回顾一下，生成的 `Invoke()` 方法用于以同步方式调用由委托对象维护的方法。因此，调用线程（例如应用程序的主线程）被迫等待，直到委托调用完成。还要注意，在 C# 中，`Invoke()` 方法不需要在代码中直接调用，而是在应用“正常”方法调用语法时，在底层间接触发。

考虑以下控制台应用程序（`SyncDelegateReview`），它以同步（即阻塞）方式调用静态的`Add()`方法（确保将`System.Threading`命名空间导入到你的 C#代码文件中，因为你将调用`Thread.Sleep()`方法）：

```csharp
namespace SyncDelegateReview
{
    public delegate int BinaryOp(int x, int y);
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("***** Synch Delegate Review *****");
            // 打印执行线程的 ID。
            Console.WriteLine("Main() invoked on thread {0}.",
                Thread.CurrentThread.ManagedThreadId);
            // 以同步方式调用 Add()。
            BinaryOp b = new BinaryOp(Add);
            // 也可以写成 b.Invoke(10, 10);
            int answer = b(10, 10);
            // 在 Add() 方法完成之前，这些代码不会执行。
            Console.WriteLine("Doing more work in Main()!");
            Console.WriteLine("10 + 10 is {0}.", answer);
            Console.ReadLine();
        }
        static int Add(int x, int y)
        {
            // 打印执行线程的 ID。
            Console.WriteLine("Add() invoked on thread {0}.",
                Thread.CurrentThread.ManagedThreadId);
            // 暂停以模拟耗时操作。
            Thread.Sleep(5000);
            return x + y;
        }
    }
}
```

在`Add()`方法中，你调用了静态的`Thread.Sleep()`方法来暂停调用线程大约五秒钟，以模拟一个耗时的任务。由于你是以同步方式调用`Add()`方法，`Main()`方法在`Add()`方法完成之前不会打印操作结果。

接下来，注意`Main()`方法通过`Thread.CurrentThread`获取当前线程的访问权限，并通过`ManagedThreadId`属性打印线程 ID。同样的逻辑也在静态的`Add()`方法中重复。正如你可能猜测的那样，由于此应用程序中的所有工作都完全由主线程执行，你会在控制台中看到相同的 ID 值。

```
***** Synch Delegate Review *****
Main() invoked on thread 1.
Add() invoked on thread 1.
Doing more work in Main()!
10 + 10 is 20.
Press any key to continue . . .
```

当你运行这个程序时，你应该会注意到在`Main()`中的最终`Console.WriteLine()`逻辑执行之前，会有五秒钟的延迟。尽管许多（如果不是大多数）方法可以同步调用而不会产生不良影响，但.NET 委托可以在必要时被指示异步调用它们的方法。

### 委托的异步特性

如果你是多线程编程的新手，你可能想知道异步方法调用到底是什么。毫无疑问，你很清楚某些编程操作需要时间。虽然之前的`Add()`方法纯粹是说明性的，但想象一下，你构建了一个单线程应用程序，它正在调用远程 Web 服务操作的方法、执行长时间运行的数据库查询、下载大型文档或向外部文件写入 500 行文本。在执行这些操作时，应用程序可能会在一段时间内看起来挂起。直到手头的任务处理完毕，程序的所有其他方面（如菜单激活、工具栏点击或控制台输出）都会被暂停（这可能会激怒用户）。

因此，问题在于，如何告诉委托在单独的线程上调用方法，以模拟多个任务“同时”执行？好消息是，每个.NET 委托类型都自动具备这种能力。更好的消息是，你不需要直接深入`System.Threading`命名空间的细节来实现这一点（尽管这些实体可以很自然地协同工作）。

#### `BeginInvoke()`和`EndInvoke()`方法

当 C#编译器处理`delegate`关键字时，动态生成的类会定义两个名为`BeginInvoke()`和`EndInvoke()`的方法。根据`BinaryOp`委托的定义，这些方法的原型如下：

```csharp
public sealed class BinaryOp : System.MulticastDelegate
{
    ...
    // 用于异步调用方法。
    public IAsyncResult BeginInvoke(int x, int y,
        AsyncCallback cb, object state);
    // 用于获取被调用方法的返回值。
    public int EndInvoke(IAsyncResult result);
}
```

传入`BeginInvoke()`的第一组参数将基于 C#委托的格式（在`BinaryOp`的情况下是两个整数）。最后两个参数始终是`System.AsyncCallback`和`System.Object`。稍后你将研究这些参数的作用；目前，我将为每个参数提供`null`。还要注意，`EndInvoke()`的返回值是一个整数，基于`BinaryOp`的返回类型，而该方法的单个参数始终是`IAsyncResult`类型。

#### `System.IAsyncResult`接口

`BeginInvoke()`方法总是返回一个实现`IAsyncResult`接口的对象，而`EndInvoke()`需要一个`IAsyncResult`兼容的类型作为其唯一参数。从`BeginInvoke()`返回的`IAsyncResult`兼容对象基本上是一种耦合机制，允许调用线程稍后通过`EndInvoke()`获取异步方法调用的结果。`IAsyncResult`接口（定义在`System`命名空间中）定义如下：

```csharp
public interface IAsyncResult
{
    object AsyncState { get; }
    WaitHandle AsyncWaitHandle { get; }
    bool CompletedSynchronously { get; }
    bool IsCompleted { get; }
}
```

在最简单的情况下，你可以避免直接调用这些成员。你所要做的就是缓存由`BeginInvoke()`返回的`IAsyncResult`兼容对象，并在准备好获取方法调用的结果时将其传递给`EndInvoke()`。正如你将看到的，当你想要“更深入地参与”获取方法返回值的过程时，你可以调用`IAsyncResult`兼容对象的成员。

> **注意**：如果你异步调用一个返回`void`的方法，你可以简单地“发射后不管”。在这种情况下，你永远不需要缓存`IAsyncResult`兼容对象或调用`EndInvoke()`（因为没有返回值需要检索）。

#### 异步调用方法

为了指示`BinaryOp`委托异步调用`Add()`，你将修改之前项目中的逻辑（可以随意向现有项目添加代码；但在你的实验下载中，你会找到一个名为`AsyncDelegate`的新控制台应用程序项目）。更新之前的`Main()`方法如下：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Async Delegate Invocation *****");
    // 打印执行线程的 ID。
    Console.WriteLine("Main() invoked on thread {0}.",
        Thread.CurrentThread.ManagedThreadId);
    // 在辅助线程上调用 Add()。
    BinaryOp b = new BinaryOp(Add);
    IAsyncResult ar = b.BeginInvoke(10, 10, null, null);
    // 在主线程上执行其他工作...
    Console.WriteLine("Doing more work in Main()!");
    // 在准备好时获取 Add() 方法的结果。
    int answer = b.EndInvoke(ar);
    Console.WriteLine("10 + 10 is {0}.", answer);
    Console.ReadLine();
}
```

如果你运行这个应用程序，你会发现显示了两个唯一的线程 ID，因为当前`AppDomain`中实际上有多个线程在工作。

```
***** Async Delegate Invocation *****
Main() invoked on thread 1.
Doing more work in Main()!
Add() invoked on thread 3.
10 + 10 is 20.
```

#### 源代码

你可以在第 19 章子目录中找到`SyncDelegateReview`项目。

除了唯一的 ID 值之外，在运行应用程序时，你还会注意到`Doing more work in Main()!`消息会立即显示，而辅助线程则忙于处理其任务。

### 同步调用线程

如果你仔细思考当前`Main()`的实现，可能会意识到调用`BeginInvoke()`和`EndInvoke()`之间的时间跨度明显少于五秒。因此，一旦`Doing more work in Main()!`打印到控制台，调用线程就会被阻塞，等待辅助线程完成，然后才能获取`Add()`方法的结果。因此，你实际上是在进行又一次同步调用。

```
static void Main(string[] args)
{
...
BinaryOp b = new BinaryOp(Add);
// 一旦处理完下一条语句，
// 调用线程就会被阻塞，直到
// BeginInvoke() 完成。
IAsyncResult ar = b.BeginInvoke(10, 10, null, null);
// 这次调用远少于五秒！
Console.WriteLine("Doing more work in Main()!");
// 现在我们再次等待其他线程完成！
int answer = b.EndInvoke(ar);
...
}
```

显然，如果调用线程在各种情况下都有可能被阻塞，异步委托就会失去吸引力。为了让调用线程能够发现异步调用的方法是否已完成其工作，`IAsyncResult`接口提供了`IsCompleted`属性。使用这个成员，调用线程能够在调用`EndInvoke()`之前确定异步调用是否确实已完成。

如果方法尚未完成，`IsCompleted`返回`false`，调用线程可以自由地继续其工作。如果`IsCompleted`返回`true`，调用线程就能以“最小阻塞方式”获取结果。思考以下对`Main()`方法的更新：

```
static void Main(string[] args)
{
...
BinaryOp b = new BinaryOp(Add);
IAsyncResult ar = b.BeginInvoke(10, 10, null, null);
// 这条消息将持续打印，直到
// Add() 方法完成。
while(!ar.IsCompleted)
{
Console.WriteLine("Doing more work in Main()!");
Thread.Sleep(1000);
}
// 现在我们知道 Add() 方法已经完成。
int answer = b.EndInvoke(ar);
...
}
```

在这里，你进入一个循环，该循环将持续执行`Console.WriteLine()`语句，直到辅助线程完成。完成后，你就可以获取`Add()`方法的结果，并且完全确定该方法确实已经完成。对于这个特定应用程序的正常运行来说，调用`Thread.Sleep(1000)`并非必需；然而，通过强制主线程在每次迭代中等待大约一秒钟，可以防止同一条消息打印数百次。以下是输出结果（根据机器速度和线程启动时间，你的输出可能略有不同）：

```
***** 异步委托调用 *****
Main() 在线程 1 上被调用。
Doing more work in Main()!
Add() 在线程 3 上被调用。
Doing more work in Main()!
Doing more work in Main()!
Doing more work in Main()!
Doing more work in Main()!
Doing more work in Main()!
10 + 10 等于 20。
```

除了`IsCompleted`属性之外，`IAsyncResult`接口还提供了`AsyncWaitHandle`属性，用于更灵活的等待逻辑。该属性返回一个`WaitHandle`类型的实例，该类型公开了一个名为`WaitOne()`的方法。`WaitHandle.WaitOne()`的好处是你可以指定最大等待时间。如果超过了指定的时间，`WaitOne()`返回`false`。思考以下更新后的`while`循环，它不再使用对`Thread.Sleep()`的调用：

```
while (!ar.AsyncWaitHandle.WaitOne(1000, true))
{
Console.WriteLine("Doing more work in Main()!");
}
```

虽然`IAsyncResult`的这些属性确实提供了一种同步调用线程的方法，但它们并不是最高效的方式。在很多方面，`IsCompleted`属性就像一个非常烦人的经理（或同学），不停地问：“你完成了吗？” 幸运的是，委托提供了许多其他（更优雅的）技术来获取异步调用方法的结果。

#### 源代码

你可以在第 19 章子目录中找到`AsyncDelegate`项目。

### AsyncCallback 委托的作用

与其轮询委托来确定异步调用的方法是否已完成，更有效的方式是让辅助线程在任务完成时通知调用线程。当你想要启用这种行为时，需要提供一个`System.AsyncCallback`委托的实例作为`BeginInvoke()`的参数，而到目前为止这个参数一直是`null`。然而，当你确实提供了一个`AsyncCallback`对象时，委托会在异步调用完成时自动调用指定的方法。

> **注意**
>
> 回调方法将在辅助线程上被调用，而不是主线程。在图形用户界面（WPF 或 Windows Forms）中使用线程时，这一点有重要影响，因为控件具有线程关联性，这意味着它们只能由创建它们的线程来操作。在本章后面研究任务并行库（TPL）以及 C# 的`async`和`await`关键字时，你将看到一些在 GUI 中处理线程的示例。

像任何委托一样，`AsyncCallback`只能调用匹配特定模式的方法，在这种情况下，该方法以`IAsyncResult`作为唯一参数，并且不返回任何值。

```
// AsyncCallback 的目标必须匹配以下模式。
void MyAsyncCallbackMethod(IAsyncResult iar)
```

假设你有另一个控制台应用程序项目（`AsyncCallbackDelegate`），它使用了`BinaryOp`委托。但这一次，你不会轮询委托来确定`Add()`方法是否已完成。相反，你将定义一个名为`AddComplete()`的静态方法，用于接收异步调用完成的通知。此外，此示例使用了一个类级别的静态`bool`字段，该字段将用于让`Main()`中的主线程持续运行一个任务，直到辅助线程完成。

> **注意**
>
> 严格来说，此示例中使用这个布尔变量并不是线程安全的，因为有两个不同的线程可以访问它的值。对于当前示例，这是允许的；然而，作为一个非常好的经验法则，你必须确保可以在多个线程之间共享的数据被锁定。你将在本章后面看到如何做到这一点。

```
namespace AsyncCallbackDelegate
{
public delegate int BinaryOp(int x, int y);
class Program
{
private static bool isDone = false;
static void Main(string[] args)
{
Console.WriteLine("***** AsyncCallbackDelegate 示例 *****");
Console.WriteLine("Main() 在线程 {0} 上被调用。",
Thread.CurrentThread.ManagedThreadId);
BinaryOp b = new BinaryOp(Add);
IAsyncResult ar = b.BeginInvoke(10, 10,
new AsyncCallback(AddComplete), null);
// 假设在此处执行其他工作...
while (!isDone)
{
Console.WriteLine("工作中....");
Thread.Sleep(1000);
}
Console.ReadLine();
}
static int Add(int x, int y)
{
Console.WriteLine("Add() 在线程 {0} 上被调用。",Thread.CurrentThread.ManagedThreadId);
Thread.Sleep(5000);
return x + y;
}
static void AddComplete(IAsyncResult iar)
{
Console.WriteLine("AddComplete() 在线程 {0} 上被调用。",Thread.CurrentThread.ManagedThreadId);
Console.WriteLine("你的加法已完成");
isDone = true;
}
}
}
```

同样，当 `Add()` 方法完成时，`AsyncCallback` 委托将调用静态的 `AddComplete()` 方法。如果你运行这个程序，可以确认是辅助线程在调用 `AddComplete()` 回调。

```
***** AsyncCallbackDelegate 示例 *****
Main() 在线程 1 上被调用。
Add() 在线程 3 上被调用。
工作中....
工作中....
工作中....
工作中....
工作中....
AddComplete() 在线程 3 上被调用。
你的加法已完成
```

与本章节中的其他示例类似，你的输出可能略有不同。实际上，你可能会在加法完成后看到最后一次 `Working...` 打印输出。这仅仅是 `Main()` 中强制延迟一秒钟的副产品。

### AsyncResult 类的作用

目前，`AddComplete()` 方法并未打印操作的实际结果（两个数相加）。原因是 `AsyncCallback` 委托的目标（本例中为 `AddComplete()`）无法访问在 `Main()` 作用域中创建的原始 `BinaryOp` 委托；因此，你无法从 `AddComplete()` 内部调用 `EndInvoke()`！

虽然你可以简单地将 `BinaryOp` 变量声明为类中的静态成员变量，以便两个方法都能访问同一个对象，但更优雅的解决方案是使用传入的 `IAsyncResult` 参数。

传入 `AsyncCallback` 委托目标的 `IAsyncResult` 参数实际上是定义在 `System.Runtime.Remoting.Messaging` 命名空间中的 `AsyncResult` 类的一个实例（注意没有 `I` 前缀）。`AsyncDelegate` 属性返回一个指向在其他地方创建的原始异步委托的引用。

因此，如果你想获取在 `Main()` 中分配的 `BinaryOp` 委托对象的引用，只需将 `AsyncDelegate` 属性返回的 `System.Object` 强制转换为 `BinaryOp` 类型即可。此时，你就可以按预期触发 `EndInvoke()` 了。

```csharp
// 别忘了导入
// System.Runtime.Remoting.Messaging 命名空间！
static void AddComplete(IAsyncResult iar)
{
    Console.WriteLine("AddComplete() 在线程 {0} 上被调用。", Thread.CurrentThread.ManagedThreadId);
    Console.WriteLine("你的加法已完成");
    // 现在获取结果。
    AsyncResult ar = (AsyncResult)iar;
    BinaryOp b = (BinaryOp)ar.AsyncDelegate;
    Console.WriteLine("10 + 10 的结果是 {0}。", b.EndInvoke(iar));
    isDone = true;
}
```

### 传递和接收自定义状态数据

关于异步委托，你需要处理的最后一个方面是 `BeginInvoke()` 方法的最后一个参数（到目前为止该参数一直是 `null`）。此参数允许你从主线程向回调方法传递额外的状态信息。由于该参数的原型是 `System.Object`，因此只要回调方法知道预期类型，你就可以传入任何类型的数据。为了演示，假设主线程想要向 `AddComplete()` 方法传递一条自定义文本消息，如下所示：

```csharp
static void Main(string[] args)
{
    ...
    IAsyncResult ar = b.BeginInvoke(10, 10, new AsyncCallback(AddComplete),
        "Main() 感谢你相加这些数字。");
    ...
}
```

要在 `AddComplete()` 的作用域内获取此数据，请使用传入的 `IAsyncResult` 参数的 `AsyncState` 属性。请注意，需要进行显式强制转换；因此，主线程和辅助线程必须就 `AsyncState` 返回的底层类型达成一致。

```csharp
static void AddComplete(IAsyncResult iar)
{
    ...
    // 检索信息对象并将其强制转换为字符串。
    string msg = (string)iar.AsyncState;
    Console.WriteLine(msg);
    isDone = true;
}
```

以下是最终迭代的输出：

```
***** AsyncCallbackDelegate 示例 *****
Main() 在线程 1 上被调用。
Add() 在线程 3 上被调用。
Working....
Working....
Working....
Working....
Working....
AddComplete() 在线程 3 上被调用。
你的加法已完成
10 + 10 的结果是 20。
Main() 感谢你相加这些数字。
```

既然你已经了解了如何使用 .NET 委托自动生成辅助执行线程来处理异步方法调用，接下来你可以将注意力转向使用 `System.Threading` 命名空间直接与线程交互。回想一下，该命名空间是自 1.0 版本以来随附的原始 .NET 线程 API。

#### 源代码

你可以在第 19 章子目录中找到 `AsyncCallbackDelegate` 项目。

## `System.Threading` 命名空间

在 .NET 平台下，`System.Threading` 命名空间提供了多种类型，用于直接构建多线程应用程序。除了提供允许与特定 CLR 线程交互的类型外，该命名空间还定义了允许访问 CLR 维护的线程池的类型、一个简单的（非 GUI 的）`Timer` 类，以及许多用于提供对共享资源的同步访问的类型。表 19-1 列出了该命名空间的一些重要成员。（请务必查阅 .NET Framework 4.7 SDK 文档以获取完整详细信息。）

**表 19-1.** `System.Threading` 命名空间的核心类型

| 类型 | 含义 |
| --- | --- |
| `Interlocked` | 此类型为多个线程共享的变量提供原子操作。 |
| `Monitor` | 此类型使用锁和等待/信号提供线程对象的同步。C# 的 `lock` 关键字在底层使用了 `Monitor` 对象。 |
| `Mutex` | 此同步基元可用于应用程序域边界之间的同步。 |
| `ParameterizedThreadStart` | 此委托允许线程调用接受任意数量参数的方法。 |
| `Semaphore` | 此类型允许你限制可以同时访问某个资源或特定类型资源的线程数量。 |
| `Thread` | 此类型表示在 CLR 内执行的线程。使用此类型，你可以在原始 `AppDomain` 中生成额外的线程。 |
| `ThreadPool` | 此类型允许你在给定进程中与 CLR 维护的线程池进行交互。 |
| `ThreadPriority` | 此枚举表示线程的优先级级别（`Highest`、`Normal` 等）。 |
| `ThreadStart` | 此委托用于指定要为给定线程调用的方法。与 `ParameterizedThreadStart` 委托不同，`ThreadStart` 的目标必须始终具有相同的原型。 |
| `ThreadState` | 此枚举指定线程可能采用的有效状态（`Running`、`Aborted` 等）。 |
| `Timer` | 此类型提供了一种按指定时间间隔执行方法的机制。 |
| `TimerCallback` | 此委托类型与 `Timer` 类型结合使用。 |

### `System.Threading.Thread` 类

`System.Threading` 命名空间中所有类型中最基本的是 `Thread`。此类表示特定 `AppDomain` 内给定执行路径的面向对象包装器。此类型还定义了许多方法（包括静态方法和实例方法），允许你在当前 `AppDomain` 中创建新线程，以及挂起、停止和销毁特定线程。请考虑表 19-2 中的核心静态成员列表。

**表 19-2.** `Thread` 类型的关键静态成员

| 静态成员 | 含义 |
| --- | --- |
| `CurrentContext` | 此只读属性返回线程当前正在运行的上下文。 |
| `CurrentThread` | 此只读属性返回对当前正在运行的线程的引用。 |
| `GetDomain()` / `GetDomainID()` | 这些方法返回对当前 `AppDomain` 的引用，或当前线程正在运行的域的 ID。 |
| `Sleep()` | 此方法将当前线程挂起指定的时间。 |

`Thread` 类还支持多个实例级成员，其中一些如表 19-3 所示。

**表 19-3.** `Thread` 类型的部分实例级成员

| 实例级成员 | 含义 |
| --- | --- |

# Thread类详解

| `IsAlive` | 返回一个布尔值，指示此线程是否已启动（并且尚未终止或中止）。 |
| --- | --- |
| `IsBackground` | 获取或设置一个值，指示此线程是否为“后台线程”（稍后将详细介绍）。 |
| `Name` | 允许你为线程设置一个友好的文本名称。 |
| `Priority` | 获取或设置线程的优先级，可以从 `ThreadPriority` 枚举中分配一个值。 |
| `ThreadState` | 获取此线程的状态，可以从 `ThreadState` 枚举中分配一个值。 |
| `Abort()` | 指示 CLR 尽快终止线程。 |
| `Interrupt()` | 从适当的等待期间中断（例如，唤醒）当前线程。 |
| `Join()` | 阻塞调用线程，直到指定的线程（调用 `Join()` 的线程）退出。 |
| `Resume()` | 恢复先前已挂起的线程。 |
| `Start()` | 指示 CLR 尽快执行线程。 |
| `Suspend()` | 挂起线程。如果线程已挂起，则调用 `Suspend()` 无效。 |

**注意：** 中止或挂起活动线程通常被认为是一个坏主意。这样做时，线程在被干扰或终止时有可能（尽管很小）“泄漏”其工作负载。

## 获取当前执行线程的统计信息

回想一下，可执行程序集的入口点（即 `Main()` 方法）在主执行线程上运行。为了说明 `Thread` 类型的基本用法，假设你有一个名为 `ThreadStats` 的新控制台应用程序项目。如你所知，静态的 `Thread.CurrentThread` 属性会检索一个表示当前正在执行的线程的 `Thread` 对象。一旦获得了当前线程，你就可以打印出各种统计信息，如下所示：

```csharp
// 确保导入 System.Threading 命名空间。
static void Main(string[] args)
{
    Console.WriteLine("***** 主线程统计信息 *****\n");

    // 获取并命名当前线程。
    Thread primaryThread = Thread.CurrentThread;
    primaryThread.Name = "ThePrimaryThread";

    // 显示宿主 AppDomain/Context 的详细信息。
    Console.WriteLine("当前 AppDomain 的名称: {0}",
        Thread.GetDomain().FriendlyName);
    Console.WriteLine("当前 Context 的 ID: {0}",
        Thread.CurrentContext.ContextID);

    // 打印此线程的一些统计信息。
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
当前 AppDomain 的名称: ThreadStats.exe
当前 Context 的 ID: 0
线程名称: ThePrimaryThread
线程是否已启动?: True
优先级级别: Normal
线程状态: Running
```

### `Name` 属性

虽然这段代码或多或少是不言自明的，但请注意 `Thread` 类支持一个名为 `Name` 的属性。如果你不设置此值，`Name` 将返回一个空的 `string`。但是，一旦你为给定的 `Thread` 对象分配了一个友好的字符串名称，就可以大大简化调试工作。如果你使用的是 Visual Studio，则可以在调试会话期间访问“线程”窗口（程序运行时选择“调试”➤“窗口”➤“线程”）。从图 19-1 中可以看出，你可以快速识别要诊断的线程。

![A340876_8_En_19_Fig1_HTML.jpg](img/A340876_8_En_19_Fig1_HTML.jpg)

**图 19-1.** 使用 Visual Studio 调试线程

### `Priority` 属性

接下来，请注意 `Thread` 类型定义了一个名为 `Priority` 的属性。默认情况下，所有线程的优先级级别都是 `Normal`。但是，你可以在线程生命周期的任何时候使用 `ThreadPriority` 属性和相关的 `System.Threading.ThreadPriority` 枚举来更改它，如下所示：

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

如果你将线程的优先级设置为默认值（`ThreadPriority.Normal`）以外的值，请理解你无法直接控制线程调度器何时在线程之间切换。实际上，线程的优先级只是向 CLR 提示线程活动的重要性。因此，优先级为 `ThreadPriority.Highest` 的线程并不一定保证获得最高优先级。

同样，如果线程调度器正忙于处理某个任务（例如，同步对象、切换线程或移动线程），优先级很可能会相应调整。但在其他条件相同的情况下，CLR 会读取这些值，并指示线程调度器如何最佳地分配时间片。具有相同线程优先级的线程应获得相同的时间来执行其工作。

在大多数情况下，你很少（如果有的话）需要直接更改线程的优先级。理论上，可以提高一组线程的优先级，从而阻止低优先级线程以所需级别执行（因此请谨慎操作）。

### 源代码

你可以在第 `19` 章的 `Chapter` 子目录中找到 `ThreadStats` 项目。

## 手动创建辅助线程

当你希望以编程方式创建额外的线程来执行某些工作时，在使用 `System.Threading` 命名空间的类型时，请遵循以下可预测的流程：

1.  创建一个方法作为新线程的入口点。

2.  创建一个新的 `ParameterizedThreadStart`（或 `ThreadStart`）委托，并将步骤 1 中定义的方法的地址传递给构造函数。

3.  创建一个 `Thread` 对象，并将 `ParameterizedThreadStart`/`ThreadStart` 委托作为构造函数参数传递。

4.  设置任何初始线程特性（名称、优先级等）。

5.  调用 `Thread.Start()` 方法。这会尽快启动线程，执行步骤 2 中创建的委托所引用的方法。

如步骤 2 所述，你可以使用两种不同的委托类型来“指向”辅助线程将要执行的方法。`ThreadStart` 委托可以指向任何不接受参数且不返回任何值的方法。当方法设计为在后台简单运行而无需进一步交互时，此委托非常有用。

`ThreadStart` 的明显限制是你无法传入参数进行处理。然而，`ParameterizedThreadStart` 委托类型允许传入一个 `System.Object` 类型的参数。由于任何内容都可以表示为 `System.Object`，你可以通过自定义类或结构传入任意数量的参数。但请注意，`ParameterizedThreadStart` 委托只能指向返回 `void` 的方法。

## 使用 ThreadStart 委托

为了说明构建多线程应用程序的过程（并演示其有用性），假设你有一个控制台应用程序项目（`SimpleMultiThreadApp`），它允许最终用户选择应用程序是使用单个主线程执行任务，还是使用两个独立的执行线程来分担工作负载。

假设你已经导入了 `System.Threading` 命名空间，第一步是定义一个方法来执行（可能的）辅助线程的工作。为了专注于构建多线程程序的机制，此方法将简单地向控制台窗口打印一系列数字，每次循环暂停大约两秒钟。以下是 `Printer` 类的完整定义：

### `AutoResetEvent`类

在前几个示例中，您使用了一些粗略的方法来通知主线程等待，直到辅助线程完成。在异步委托的探讨中，您使用了一个简单的`bool`变量作为切换标志；然而，这并不是推荐的解决方案，因为两个线程可能同时访问同一数据点，这可能导致数据损坏。一种更安全但仍不理想的替代方案是调用`Thread.Sleep()`固定一段时间。问题在于，您不希望等待超过必要的时间。

一种简单且线程安全的方式来强制一个线程等待另一个线程完成，是使用`AutoResetEvent`类。在需要等待的线程（例如`Main()`方法）中，创建此类的实例，并向构造函数传递`false`以表示您尚未收到通知。然后，在您准备等待的地方，调用`WaitOne()`方法。以下是对`Program`类的更新，它将使用一个静态级别的`AutoResetEvent`成员变量来实现此功能：

```csharp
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

现在，在`Main()`中，你将首先提示用户确定是使用一个还是两个线程来执行应用程序的工作。如果用户请求单个线程，你将简单地在主线程中调用`PrintNumbers()`方法。但是，如果用户指定两个线程，你将创建一个指向`PrintNumbers()`的`ThreadStart`委托，将此委托对象传递给新`Thread`对象的构造函数，并调用`Start()`来通知CLR此线程已准备好进行处理。

首先，设置对`System.Windows.Forms.dll`程序集的引用（并导入`System.Windows.Forms`命名空间），并在`Main()`中使用`MessageBox.Show()`显示一条消息（运行程序后你将看到这样做的意义）。以下是`Main()`的完整实现：

```csharp
static void Main(string[] args)
{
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
            Console.WriteLine("我不知道你想要什么...你得到一个线程。");
            goto case "1";
    }
    // 做一些额外的工作。
    MessageBox.Show("我很忙！", "主线程上的工作...");
    Console.ReadLine();
}
```

现在，如果你使用单个线程运行此程序，你会发现最终的消息框在数字序列全部打印到控制台之前不会显示消息。由于你在每个数字打印后显式暂停大约两秒钟，这将导致不太理想的最终用户体验。但是，如果你选择两个线程，消息框会立即显示，因为一个唯一的`Thread`对象负责将数字打印到控制台。

### 源代码

你可以在第`19`章的`Chapter`子目录中找到`SimpleMultiThreadApp`项目。

### 使用 ParameterizedThreadStart 委托

回想一下，`ThreadStart`委托只能指向返回`void`且不接受参数的方法。虽然这在某些情况下可能适用，但如果你希望将数据传递给在辅助线程上执行的方法，则需要使用`ParameterizedThreadStart`委托类型。为了说明这一点，让我们重新创建本章前面创建的`AsyncCallbackDelegate`项目的逻辑，这次使用`ParameterizedThreadStart`委托类型。

首先，创建一个名为`AddWithThreads`的新控制台应用程序项目，并导入`System.Threading`命名空间。现在，由于`ParameterizedThreadStart`可以指向任何接受`System.Object`参数的方法，你将创建一个包含要相加的数字的自定义类型，如下所示：

```csharp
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

接下来，在`Program`类中创建一个静态方法，该方法将接受一个`AddParams`参数并打印所涉及的两个数字的总和，如下所示：

```csharp
static void Add(object data)
{
    if (data is AddParams)
    {
        Console.WriteLine("Add() 中线程的 ID: {0}",
            Thread.CurrentThread.ManagedThreadId);
        AddParams ap = (AddParams)data;
        Console.WriteLine("{0} + {1} 等于 {2}",
            ap.a, ap.b, ap.a + ap.b);
    }
}
```

`Main()`中的代码很简单。只需使用`ParameterizedThreadStart`而不是`ThreadStart`，如下所示：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Adding with Thread objects *****");
    Console.WriteLine("ID of thread in Main(): {0}",
        Thread.CurrentThread.ManagedThreadId);
    // Make an AddParams object to pass to the secondary thread.
    AddParams ap = new AddParams(10, 10);
    Thread t = new Thread(new ParameterizedThreadStart(Add));
    t.Start(ap);
    // Force a wait to let other thread finish.
    Thread.Sleep(5);
    Console.ReadLine();
}
```

### 源代码

您可以在`Chapter 19`子目录中找到`AddWithThreads`项目。

### 前台线程与后台线程

现在您已经了解了如何使用`System.Threading`命名空间以编程方式创建新的执行线程，让我们正式区分前台线程和后台线程。

*   前台线程能够阻止当前应用程序终止。CLR 不会关闭应用程序（即卸载宿主`AppDomain`），直到所有前台线程都已结束。

*   后台线程（有时称为守护线程）被 CLR 视为可丢弃的执行路径，可以在任何时间点被忽略（即使它们当前正在处理某个工作单元）。因此，如果所有前台线程都已终止，当应用程序域卸载时，任何及所有后台线程都会被自动终止。

需要注意的是，前台线程和后台线程并不等同于主线程和工作线程。默认情况下，您通过`Thread.Start()`方法创建的每个线程自动是一个前台线程。再次强调，这意味着`AppDomain`不会卸载，直到所有执行线程都完成其工作单元。在大多数情况下，这正是您所需的行为。

然而，为了论证起见，假设您想在一个应表现为后台线程的辅助线程上调用`Printer.PrintNumbers()`。再次强调，这意味着由`Thread`类型（通过`ThreadStart`或`ParameterizedThreadStart`委托）指向的方法，应能在所有前台线程完成其工作后安全地停止。配置这样一个线程只需将`IsBackground`属性设置为`true`，如下所示：

```
static void Main(string[] args)
{
    Console.WriteLine("***** Background Threads *****\n");
    Printer p = new Printer();
    Thread bgroundThread =
        new Thread(new ThreadStart(p.PrintNumbers));
    // This is now a background thread.
    bgroundThread.IsBackground = true;
    bgroundThread.Start();
}
```

请注意，此`Main()`方法没有调用`Console.ReadLine()`来强制控制台保持可见，直到您按下 Enter 键。因此，当您运行应用程序时，它会立即关闭，因为`Thread`对象已被配置为后台线程。鉴于`Main()`方法触发了主前台线程的创建，一旦`Main()`中的逻辑完成，`AppDomain`会在辅助线程能够完成其工作之前卸载。

然而，如果您注释掉设置`IsBackground`属性的那一行，您会发现每个数字都会打印到控制台，因为所有前台线程必须完成其工作后，`AppDomain`才会从宿主进程中卸载。

在大多数情况下，将线程配置为后台类型，当所涉及的工作线程正在执行非关键任务，且程序的主要任务完成后不再需要该任务时，这会很有帮助。例如，您可以构建一个应用程序，每隔几分钟轮询电子邮件服务器以获取新邮件、更新当前天气状况或执行其他非关键任务。

### 并发问题

当您构建多线程应用程序时，您的程序需要确保任何共享数据都受到保护，以防止多个线程更改其值。鉴于`AppDomain`中的所有线程都可以并发访问应用程序的共享数据，想象一下如果多个线程同时访问同一数据点会发生什么。由于线程调度器会随机强制线程暂停其工作，如果线程 A 在完全完成其工作之前被中断，会发生什么？线程 B 现在正在读取不稳定的数据。

为了说明并发问题，让我们构建另一个名为`MultiThreadedPrinting`的控制台应用程序项目。此应用程序将再次使用之前创建的`Printer`类，但这次`PrintNumbers()`方法将强制当前线程暂停一段随机生成的时间。

```
public class Printer
{
    public void PrintNumbers()
    {
        ...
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

`Main()`方法负责创建一个包含十个（唯一命名的）`Thread`对象的数组，每个对象都在调用同一个`Printer`对象实例上的方法，如下所示：

```
class Program
{
    static void Main(string[] args)
    {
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
            t.Start();
        Console.ReadLine();
    }
}
```

在查看一些测试运行之前，让我们回顾一下问题。此`AppDomain`内的主线程开始时生成了十个辅助工作线程。每个工作线程被告知在同一个`Printer`实例上调用`PrintNumbers()`方法。鉴于你没有采取任何措施来锁定该对象的共享资源（控制台），当前线程很有可能在`PrintNumbers()`方法能够打印完整结果之前被抢占。因为你不知道这种情况何时（或是否）会发生，所以你必然会得到不可预测的结果。例如，你可能会看到如下所示的输出：

```
class Program
{
    private static AutoResetEvent waitHandle = new AutoResetEvent(false);
    static void Main(string[] args)
    {
        Console.WriteLine("***** Adding with Thread objects *****");
        Console.WriteLine("ID of thread in Main(): {0}",
            Thread.CurrentThread.ManagedThreadId);
        AddParams ap = new AddParams(10, 10);
        Thread t = new Thread(new ParameterizedThreadStart(Add));
        t.Start(ap);
        // Wait here until you are notified!
        waitHandle.WaitOne();
        Console.WriteLine("Other thread is done!");
        Console.ReadLine();
    }
    ...
}
```

当另一个线程完成其工作负载时，它将在`AutoResetEvent`类型的同一实例上调用`Set()`方法。

```
static void Add(object data)
{
    if (data is AddParams)
    {
        Console.WriteLine("ID of thread in Add(): {0}",
            Thread.CurrentThread.ManagedThreadId);
        AddParams ap = (AddParams)data;
        Console.WriteLine("{0} + {1} is {2}",
            ap.a, ap.b, ap.a + ap.b);
        // Tell other thread we are done.
        waitHandle.Set();
    }
}
```

# C#多线程同步：使用 `lock` 关键字

```
*****Synchronizing Threads *****
-> Worker thread #1 is executing PrintNumbers()
Your numbers: -> Worker thread #0 is executing PrintNumbers()
-> Worker thread #2 is executing PrintNumbers()
Your numbers: -> Worker thread #3 is executing PrintNumbers()
Your numbers: -> Worker thread #4 is executing PrintNumbers()
Your numbers: -> Worker thread #6 is executing PrintNumbers()
Your numbers: -> Worker thread #7 is executing PrintNumbers()
Your numbers: -> Worker thread #8 is executing PrintNumbers()
Your numbers: -> Worker thread #9 is executing PrintNumbers()
Your numbers: Your numbers: -> Worker thread #5 is executing PrintNumbers()
Your numbers: 0, 0, 0, 0, 1, 0, 0, 1, 1, 1, 2, 2, 2, 3, 3, 3, 2, 1, 0, 0, 4, 3,
4, 1, 2, 4, 5, 5, 5, 6, 6, 6, 2, 7, 7, 7, 3, 4, 0, 8, 4, 5, 1, 5, 8, 8, 9,
2, 6, 1, 0, 9, 1,
6, 2, 7, 9,
2, 1, 7, 8, 3, 2, 3, 3, 9,
8, 4, 4, 5, 9,
4, 3, 5, 5, 6, 3, 6, 7, 4, 7, 6, 8, 7, 4, 8, 5, 5, 6, 6, 8, 7, 7, 9,
8, 9,
8, 9,
9,
9,
```

现在再运行应用程序几次。这是另一种可能性（你的结果肯定会不同）：

```
*****Synchronizing Threads *****
-> Worker thread #0 is executing PrintNumbers()
-> Worker thread #1 is executing PrintNumbers()
-> Worker thread #2 is executing PrintNumbers()
Your numbers: -> Worker thread #4 is executing PrintNumbers()
Your numbers: -> Worker thread #5 is executing PrintNumbers()
Your numbers: Your numbers: -> Worker thread #6 is executing PrintNumbers()
Your numbers: -> Worker thread #7 is executing PrintNumbers()
Your numbers: Your numbers: -> Worker thread #8 is executing PrintNumbers()
Your numbers: -> Worker thread #9 is executing PrintNumbers()
Your numbers: -> Worker thread #3 is executing PrintNumbers()
Your numbers: 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 2, 2,
2, 2, 2, 2, 2, 2, 2, 2, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 4, 4, 4, 4, 4, 4, 4, 4, 4,
4, 5, 5, 5, 5, 5, 5, 5, 5, 5, 5, 6, 6, 6, 6, 6, 6, 6, 6, 6, 6, 7, 7, 7, 7, 7, 7
7, 7, 7, 7, 8, 8, 8, 8, 8, 8, 8, 8, 8, 8, 9,
9,
9,
9,
9,
9,
9,
9,
9,
9,
```

> **注意**：如果你无法生成不可预测的输出，请将线程数从 10 增加到 100（例如），或者在程序中引入另一个对`Thread.Sleep()`的调用。最终，你会遇到并发问题。

这里显然存在一些问题。当每个线程告诉`Printer`打印数字数据时，线程调度器正在后台愉快地交换线程。结果是输出不一致。你需要一种方法来以编程方式强制对共享资源进行同步访问。正如你所猜测的，`System.Threading`命名空间提供了许多同步相关的类型。C#编程语言也提供了一个特定的关键字，用于在多线程应用程序中同步共享数据。

## 使用 C# `lock` 关键字进行同步

你可以用来同步对共享资源的访问的第一种技术是 C# `lock`关键字。此关键字允许你定义一个必须在线程之间同步的语句范围。通过这样做，传入的线程无法中断当前线程，从而防止它完成其工作。`lock`关键字要求你指定一个令牌（一个对象引用），线程必须获取该令牌才能进入锁定范围。当你试图锁定一个私有实例级方法时，你可以简单地将当前类型的引用传递进去，如下所示：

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

但是，如果你正在锁定公共成员中的代码区域，则更安全（并且是最佳实践）的做法是声明一个私有`object`成员变量作为锁定令牌，如下所示：

```csharp
public class Printer
{
    // 锁定令牌。
    private object threadLock = new object();

    public void PrintNumbers()
    {
        // 使用锁定令牌。
        lock (threadLock)
        {
            ...
        }
    }
}
```

无论如何，如果你检查`PrintNumbers()`方法，你可以看到线程竞争访问的共享资源是控制台窗口。因此，如果你将所有与`Console`类型的交互都限定在锁定范围内，如下所示：

```csharp
public void PrintNumbers()
{
    // 使用私有对象锁定令牌。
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

你就有效地设计了一个允许当前线程完成其任务的方法。一旦线程进入锁定范围，锁定令牌（在本例中是对当前对象的引用）在锁定范围退出并释放锁之前，其他线程无法访问它。因此，如果线程 A 获得了锁定令牌，其他线程就无法进入任何使用相同锁定令牌的范围，直到线程 A 释放该锁定令牌。

> **注意**：如果你试图锁定静态方法中的代码，只需声明一个私有的静态对象成员变量作为锁定令牌。

如果你现在运行应用程序，你可以看到每个线程都有充足的机会完成其业务。

# 线程同步

```
*****Synchronizing Threads *****
-> Worker thread #0 is executing PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> Worker thread #1 is executing PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> Worker thread #3 is executing PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> Worker thread #2 is executing PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> Worker thread #4 is executing PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> Worker thread #5 is executing PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> Worker thread #7 is executing PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> Worker thread #6 is executing PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> Worker thread #8 is executing PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
-> Worker thread #9 is executing PrintNumbers()
Your numbers: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9,
```

## 源代码

你可以在`Chapter` `19`子目录中找到`MultiThreadedPrinting`项目。

### 使用 `System.Threading.Monitor` 类型进行同步

C# `lock`语句实际上只是使用`System.Threading.Monitor`类的一种简写形式。一旦被 C#编译器处理，一个锁定范围实际上会解析为以下内容（你可以使用`ildasm.exe`验证）：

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

首先，请注意 `Monitor.Enter()` 方法是你作为 `lock` 关键字参数指定的线程令牌的最终接收者。其次，锁定范围内的所有代码都被包裹在一个 `try` 块中。相应的 `finally` 子句确保无论是否发生任何可能的运行时异常，线程令牌都会被释放（通过 `Monitor.Exit()` 方法）。如果你修改 `MultiThreadPrinting` 程序以直接使用 `Monitor` 类型（如上所示），你会发现输出是相同的。

现在，鉴于 `lock` 关键字似乎比显式使用 `System.Threading.Monitor` 类型所需的代码更少，你可能会想直接使用 `Monitor` 类型有什么好处。简而言之，答案是控制。如果你使用 `Monitor` 类型，你可以指示活动线程等待一段时间（通过静态 `Monitor.Wait()` 方法），在当前线程完成时通知等待的线程（通过静态 `Monitor.Pulse()` 和 `Monitor.PulseAll()` 方法），等等。

正如你所料，在大多数情况下，C# 的 `lock` 关键字就能满足需求。但是，如果你有兴趣了解 `Monitor` 类的其他成员，请查阅 .NET Framework 4.7 SDK 文档。

### 使用 `System.Threading.Interlocked` 类型进行同步

虽然在你查看底层 CIL 代码之前很难相信，但赋值和简单的算术运算并不是原子性的。因此，`System.Threading` 命名空间提供了一种类型，允许你以原子方式操作单个数据点，其开销比 `Monitor` 类型更小。`Interlocked` 类定义了表 19-4 中所示的关键静态成员。

**表 19-4.** `System.Threading.Interlocked` 类型的选择性静态成员

| 成员 | 含义 |
| --- | --- |
| `CompareExchange()` | 安全地测试两个值是否相等，如果相等，则将其中一个值与第三个值交换 |
| `Decrement()` | 安全地将值减 1 |
| `Exchange()` | 安全地交换两个值 |
| `Increment()` | 安全地将值加 1 |

虽然一开始可能看起来不明显，但在多线程环境中，原子性地更改单个值的过程非常常见。假设你有一个名为 `AddOne()` 的方法，它递增一个名为 `intVal` 的整数成员变量。与其编写如下同步代码：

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

除了 `Increment()` 和 `Decrement()` 之外，`Interlocked` 类型还允许你原子性地分配数值和对象数据。例如，如果你想将成员变量的值赋值为 `83`，你可以避免使用显式的 `lock` 语句（或显式的 `Monitor` 逻辑），而使用 `Interlocked.Exchange()` 方法，如下所示：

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
    // 如果 i 的当前值是 83，则将 i 改为 99。
    Interlocked.CompareExchange(ref i, 99, 83);
}
```

### 使用 `[Synchronization]` 特性进行同步

这里讨论的最后一个同步原语是 `[Synchronization]` 特性，它是 `System.Runtime.Remoting.Contexts` 命名空间的成员。本质上，这个类级别的特性有效地锁定了对象的所有实例成员代码，以实现线程安全。当 CLR 分配带有 `[Synchronization]` 特性的对象时，它会将该对象放置在一个同步上下文中。正如你可能从第 17 章中回忆的那样，不应从上下文边界移除的对象应派生自 `ContextBoundObject`。因此，如果你想使 `Printer` 类类型线程安全（而无需在类成员中显式编写线程安全代码），你可以按如下方式更新定义：

```markdown
### 使用定时器回调进行编程

许多应用程序需要按固定时间间隔调用特定方法。例如，你可能有一个应用程序需要通过给定的辅助函数在状态栏上显示当前时间。再比如，你可能希望你的应用程序每隔一段时间调用一个辅助函数来执行非关键的后台任务，例如检查新电子邮件。对于此类情况，你可以使用 `System.Threading.Timer` 类型以及一个名为 `TimerCallback` 的相关委托。

为了说明这一点，假设你有一个控制台应用程序项目（`TimerApp`），它将每秒打印一次当前时间，直到用户按下某个键终止应用程序。第一个明显的步骤是编写将由 `Timer` 类型调用的方法（请确保在你的代码文件中导入 `System.Threading`）。

```csharp
class Program
{
    static void PrintTime(object state)
    {
        Console.WriteLine("时间是: {0}",
            DateTime.Now.ToLongTimeString());
    }
    static void Main(string[] args)
    {
    }
}
```

请注意，`PrintTime()` 方法有一个 `System.Object` 类型的参数并返回 `void`。这是必须的，因为 `TimerCallback` 委托只能调用与此签名匹配的方法。传递给 `TimerCallback` 委托目标的值可以是任何类型的对象（在电子邮件示例中，此参数可能表示在此过程中要与之交互的 Microsoft Exchange 服务器的名称）。另外请注意，由于此参数确实是一个 `System.Object`，你可以使用 `System.Array` 或自定义类/结构来传递多个参数。

下一步是配置一个 `TimerCallback` 委托的实例，并将其传递给 `Timer` 对象。除了配置 `TimerCallback` 委托之外，`Timer` 构造函数还允许你指定要传递给委托目标的可选参数信息（定义为 `System.Object`）、轮询方法的间隔时间，以及在首次调用之前等待的时间（以毫秒为单位）。示例如下：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Working with Timer type *****\n");
    // 为 Timer 类型创建委托。
    TimerCallback timeCB = new TimerCallback(PrintTime);
    // 设置计时器参数。
    Timer t = new Timer(
        timeCB,     // TimerCallback 委托对象。
        null,       // 要传递给被调用方法的任何信息（无信息则传 null）。
        0,          // 启动前等待的时间（毫秒）。
        1000);      // 调用之间的时间间隔（毫秒）。
    Console.WriteLine("Hit Enter key to terminate...");
    Console.ReadLine();
}
```

在此示例中，`PrintTime()` 方法大约每秒被调用一次，且不会向该方法传递任何额外信息。输出如下：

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

如果你确实想发送一些信息供委托目标使用，只需将第二个构造函数参数的 `null` 值替换为相应的信息，如下所示：

```csharp
// 设置计时器参数。
Timer t = new Timer(timeCB, "Hello From Main", 0, 1000);
```

然后，你可以按如下方式获取传入的数据：

```csharp
static void PrintTime(object state)
{
    Console.WriteLine("Time is: {0}, Param is: {1}",
        DateTime.Now.ToLongTimeString(), state.ToString());
}
```

### 使用独立弃元

在前面的示例中，`Timer` 变量在任何执行路径中都没有被使用，因此可以将其替换为弃元，如下所示：

```csharp
var _ = new Timer(
    timeCB,     // TimerCallback 委托对象。
    null,       // 要传递给被调用方法的任何信息（无信息则传 null）。
    0,          // 启动前等待的时间（毫秒）。
    1000);      // 调用之间的时间间隔（毫秒）。
```

#### 源代码

你可以在第 `19` 章的 `Chapter` 子目录中找到 `TimerApp` 项目。

### 理解 CLR 线程池

本章中你将探讨的下一个线程相关主题是 CLR 线程池的作用。当你使用委托类型（通过 `BeginInvoke()` 方法）异步调用方法时，CLR 并不会真正创建一个新线程。出于效率考虑，委托的 `BeginInvoke()` 方法会利用运行时维护的一个工作线程池。为了让你能够与此等待线程池进行交互，`System.Threading` 命名空间提供了 `ThreadPool` 类类型。

如果你想将方法调用排队，以便由池中的工作线程处理，可以使用 `ThreadPool.QueueUserWorkItem()` 方法。该方法已被重载，允许你指定一个可选的 `System.Object` 作为自定义状态数据，以及一个 `WaitCallback` 委托实例。

```csharp
public static class ThreadPool
{
    ...
    public static bool QueueUserWorkItem(WaitCallback callBack);
    public static bool QueueUserWorkItem(WaitCallback callBack,
        object state);
}
```

`WaitCallback` 委托可以指向任何以 `System.Object` 作为唯一参数（表示可选的状态数据）且不返回任何值的方法。请注意，如果在调用 `QueueUserWorkItem()` 时未提供 `System.Object`，CLR 会自动传递一个 `null` 值。为了说明如何将方法排队供 CLR 线程池使用，请思考以下程序，该程序再次使用了 `Printer` 类型。不过，在此示例中，你并非手动创建 `Thread` 对象数组，而是将池中的成员分配给 `PrintNumbers()` 方法。

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** Fun with the CLR Thread Pool *****\n");
        Console.WriteLine("Main thread started. ThreadID = {0}",
            Thread.CurrentThread.ManagedThreadId);
        Printer p = new Printer();
        WaitCallback workItem = new WaitCallback(PrintTheNumbers);
        // 将方法排队十次。
        for (int i = 0; i < 10; i++)
        {
            ThreadPool.QueueUserWorkItem(workItem, p);
        }
        Console.WriteLine("All tasks queued");
        Console.ReadLine();
    }
    static void PrintTheNumbers(object state)
    {
        Printer task = (Printer)state;
        task.PrintNumbers();
    }
}
```

此时，你可能会想，使用 CLR 维护的线程池是否比显式创建 `Thread` 对象更有优势。请考虑利用线程池的以下好处：

* 线程池通过最小化必须创建、启动和停止的线程数量来高效管理线程。
* 通过使用线程池，你可以专注于业务问题，而不是应用程序的线程基础设施。

然而，在某些情况下，手动线程管理更受青睐。示例如下：

* 如果你需要前台线程或必须设置线程优先级。池中的线程始终是后台线程，具有默认优先级（`ThreadPriority.Normal`）。
* 如果你需要一个具有固定标识的线程，以便中止、挂起或按名称查找它。

## 源代码

你可以在第 `19` 章的 `Chapter` 子目录中找到 `ThreadPoolApp` 项目。

至此，我们对 `System.Threading` 命名空间的探讨就结束了。可以肯定的是，理解本章迄今为止介绍的主题（尤其是在研究并发问题时）对于创建多线程应用程序将极具价值。基于此基础，你现在将把注意力转向一些仅在 .NET 4.0 及更高版本中可用的新线程相关主题。首先，你将研究一种称为 `TPL` 的替代线程模型的作用。

### 使用任务并行库进行并行编程

在本章的这个阶段，你已经研究了两种编程技术（使用异步委托和通过 `System.Threading` 的成员），它们允许你构建多线程软件。回想一下，这两种方法在任何版本的 .NET 平台上都能工作。

从 .NET 4.0 版本开始，微软引入了一种新的多线程应用程序开发方法，即使用名为任务并行库（`TPL`）的并行编程库。通过使用 `System.Threading.Tasks` 中的类型，你可以构建细粒度、可扩展的并行代码，而无需直接处理线程或线程池。

然而，这并不意味着在使用 `TPL` 时你不会使用 `System.Threading` 中的类型。实际上，这两个线程工具包可以非常自然地协同工作。尤其因为 `System.Threading` 命名空间仍然提供了你之前研究过的大部分同步原语（`Monitor`、`Interlocked` 等）。话虽如此，你很可能更倾向于使用 `TPL` 而不是原始的 `System.Threading` 命名空间，因为相同的一组任务可以用更直接的方式完成。

> **注意**
> 与此相关的是，请注意 C# 的 `async` 和 `await` 关键字使用了 `System.Threading.Tasks` 命名空间中的各种成员。

#### System.Threading.Tasks 命名空间