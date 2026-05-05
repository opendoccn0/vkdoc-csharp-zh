# 3. 探索同步与并发集合

在多线程环境中，管理共享数据是一项具有挑战性的活动。这是因为多个线程可能同时尝试执行读写操作。如果你不协调它们，可能会看到错误的结果。同步机制帮助你控制对共享数据的访问，以避免不一致或错误的结果。

本章讨论一些有用的同步技术。它还涵盖了在我们的应用程序中使用并发集合的内容。这些概念将帮助你构建能够在多线程环境中无缝工作的应用程序。由于并行编程是多线程的一个子集，理解这些概念将对你大有裨益。

## 同步

同步是一个庞大的主题，并且有许多有用的构造。根据具体情况，你可能会倾向于使用某一种构造而非另一种。我最喜欢的作者之一是 Joseph Albahari（《C# 5.0 袖珍参考》的作者）。他将同步构造分类如下（参见 [`​www.​albahari.​com/​threading/​part2.​aspx#_​Synchronization`](https://www.albahari.com/threading/part2.aspx%2523_Synchronization)）：

*   **简单的阻塞方法**：你已经见过这些方法。例如，`Thread.Sleep` 和 `Task.Wait` 属于这一类。

*   **锁定构造**：此类中的一些示例包括 `Mutex`、`Semaphore`、`SemaphoreSlim` 等的 `lock` 语句。这些进一步分为排他锁定和非排他锁定构造。例如，`lock` 和 `Mutex` 属于排他锁定构造，而 `Semaphore` 和 `SemaphoreSlim` 属于另一类。

*   **信号构造**：事件等待句柄，如 `AutoResetEvent`、`ManualResetEvent` 和 `CountDownEvent` 属于此类。

*   **非阻塞同步构造**：`Interlocked` 类和 `volatile` 关键字是此类中的常见示例。

要点说明

讨论所有这些构造会使本章变得不必要地臃肿。事实上，要理解本书其余部分的内容并完成练习，你可能只需要理解其中的几个。**因此，我决定从每个类别中至少涵盖一个构造。** 然而，如果你感兴趣，可以参考附录 A，那里有一些额外的材料。既然你已经看到我使用了 `Thread.Sleep` 和 `Task.Wait`，那么本章我们就重点关注其余类别。

### 理解为什么需要同步

在我讨论同步原语之前，我将展示一个有错误的程序，说明为什么我们需要同步技术。

#### 一个有错误的程序

以下程序试图模拟一个典型的银行场景，其中你会看到五个不同的任务执行一些常见操作：其中三个执行存款操作，两个执行取款操作。假设存款金额为 100 美元、200 美元和 300 美元，而取款金额为 500 美元和 100 美元。如果你逐个运行这些任务，初始余额和最终余额将是相同的。例如，如果初始余额为 0 美元，在执行这些操作后，最终余额也将是 0 美元。然而，当这些任务在多线程环境中运行时，情况是否如此呢？

#### 演示 1

让我们在多线程环境中运行以下程序并查看输出：

```
using static System.Console;
Account account = new();
var credit100 = Task.Run(() => account.Credit(100));
var debit500 = Task.Run(() => account.Debit(500));
var credit200 = Task.Run(() => account.Credit(200));
var credit300 = Task.Run(() => account.Credit(300));
var debit100 = Task.Run(() => account.Debit(100));
Task.WaitAll(credit100, credit200, credit300, debit500, debit100);
WriteLine($"The current balance is ${account.Balance}");
#region Non-synchronized version
class Account
{
public decimal Balance { get; set; }
public void Credit(decimal amount)
{
Balance += amount;
WriteLine($"The balance after the credit of ${amount} is ${Balance}");
}
public void Debit(decimal amount)
{
Balance -= amount;
WriteLine($"The balance after the debit of ${amount} is ${Balance}");
}
}
#endregion
```



#### 输出

每次执行程序时，你可能会看到不同的输出。然而，当我执行这个程序时，大多数情况下得到的是错误结果。在少数情况下，我看到最终余额为 $0，但即便如此，中间结果也是错误的。让我展示一个示例：

```
存入 $200 后的余额为 $-500
取出 $500 后的余额为 $-500
取出 $100 后的余额为 $-300
存入 $300 后的余额为 $-200
存入 $100 后的余额为 $-500
当前余额为 $-300
```

#### 分析

请注意，多个任务正在操作未同步的非原子操作。这使得多个线程能够进入代码的临界区，从而导致你看到这种错误结果。

#### 问答环节

**Q3.1 原子操作在多线程环境中是如何工作的？**

考虑这行代码：`Balance += amount;`。它做了什么？显然，它将 `Balance` 增加了 `amount`。然而，这可能不是一个单一操作，而是涉及多个步骤，如下所示：

*   **步骤 1：** 将 `Balance` 的当前值加载到寄存器中。

*   **步骤 2：** 将当前值增加指定金额（你也可以将结果存储在临时变量中）。

*   **步骤 3：** 将更新后的值存储/设置回 `Balance`。

现在考虑这样一种情况：一个线程（比如线程 A）开始执行这些步骤。假设它执行了步骤 1 和步骤 2，但在执行步骤 3 之前，被另一个线程（比如线程 B）抢占。再假设线程 B 在没有其他线程干扰的情况下完成了所有步骤。现在线程 A 恢复执行，并覆盖了 `Balance` 的最终值。这意味着线程 B 所做的更改丢失了。

**Q3.2 什么是临界区？**

简单来说，临界区是一段你希望在多线程环境中保护的代码。在这个区域/部分中，你协调对共享变量的访问，以产生正确的结果。稍后，我将使用 `lock` 语句在我的代码周围创建一个临界区。让我展示一个来自即将进行的演示的示例：

```
public void Credit(decimal amount)
{
lock (_balanceLock)
{
Balance += amount;
WriteLine($"存入 ${amount} 后的余额为 {Balance} $");
}
}
```

这里的 `lock` 关键字扮演了门卫的角色，只允许一个线程在临界区内工作。

### 使用 Lock 语句

当我们想要对共享资源进行独占访问时，通常会使用 Lock 语句。文档说明如下（参见 [`​learn.​microsoft.​com/​en-us/​dotnet/​csharp/​language-reference/​statements/​lock`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/lock)）。

> *lock 语句* *获取给定对象的互斥锁，执行一个语句块，然后释放锁。持有锁时，持有锁的线程可以再次获取并释放锁。任何其他线程都会被阻止获取锁，并等待直到锁被释放。lock 语句确保在任何时刻，最多只有一个线程执行其主体。*

#### 演示 2

前面的引用是不言自明的。它确保当一个线程在临界区中工作时，没有其他线程可以干扰它。因此，让我们按如下方式修改 `Account` 类：

```
#region 使用 lock 语句的同步版本
class Account
{
public decimal Balance { get; set; }
private readonly object _balanceLock = new();
public void Credit(decimal amount)
{
lock (_balanceLock)
{
Balance += amount;
WriteLine($"存入 ${amount} 后的余额为 ${Balance}");
}
}
public void Debit(decimal amount)
{
lock (_balanceLock)
{
Balance -= amount;
WriteLine($"取出 ${amount} 后的余额为 ${Balance}");
}
}
}
#endregion
```

注意

为避免重复，我没有展示完整的程序。但是，你可以下载项目 `Demo2_UsingLock` 来运行完整程序。

#### 输出

再次运行这个修改后的程序。以下是示例输出：

```
存入 $100 后的余额为 $100
存入 $200 后的余额为 $300
取出 $500 后的余额为 $-200
存入 $300 后的余额为 $100
取出 $100 后的余额为 $0
当前余额为 $0
```

你可能会看到不同的中间结果，但每次你都会看到最终余额肯定是 $0。

### 使用 Interlocked 类

通过使用 `lock` 语句，我解决了输出中不需要的条目。这是一种常见的方法。但是，你也可以采用不同的方法。为了说明这一点，这次我将向你展示如何使用 `Interlocked` 类，它为可能由多个线程共享的变量提供原子操作。通过使用它，你可以享受**无锁编程**。

`Interlocked` 是一个静态类，它有一些有用的方法，例如 `Add`、`Increment`、`Decrement`、`Exchange`、`CompareExchange` 等。你还会看到许多重载版本。图 3-1 显示了 `Add` 方法的四个重载。

![](img/617342_1_En_3_Fig1_HTML.jpg)

一个 8 行的 C 代码。它在 System.Threading 命名空间中定义了静态类 Interlocked，提供了用于向整数和长整型变量添加值的线程安全方法。它使用 ref 参数向整数和长整型变量添加值。

图 3-1
Interlocked 类中的重载 Add 方法

让我展开一个方法描述：

```
//
// 摘要:
//     将两个 32 位整数相加，并用和替换第一个整数，作为原子操作。
//
// 参数:
//   location1:
//     一个包含要添加的第一个值的变量。两个值的和存储在 location1 中。
//
//   value:
//     要添加到 location1 处整数的值。
//
// 返回:
//     此操作存储在 location1 处的新值。
//
// 异常:
//   T:System.NullReferenceException:
//     location1 的地址是空指针。
public static int Add(ref int location1, int value);
```

你可以看到这个方法可以原子地添加两个整数。但是，请注意 `ref` 参数的存在。因此，如果你在 `Account` 类中编写如下代码：

```
public void Credit(int amount)
{
Interlocked.Add(ref Balance, amount);
}
```

你会看到编译时错误：

```
CS0206 非 ref 返回的属性或索引器不能用作 out 或 ref 值
```

现在你明白了，如果你想使用 `Add` 方法，你需要对代码进行一些更改。

#### 演示 3

让我们修改 `Account` 类，并在其中引入一个后备字段，如下所示：

```
// Account 类的新面貌
class Account
{
// public decimal Balance { get; set; }
private int _balance;
public int Balance
{
get { return _balance; }
set { _balance = value; }
}
public void Credit(int amount)
{
Interlocked.Add(ref _balance, amount);
}
public void Debit(int amount)
{
Interlocked.Add(ref _balance, -amount);
}
}
```

注意

为避免重复，我没有展示完整的程序。但是，你可以下载项目 `Demo3_InterlockedOps` 来运行完整程序。

#### 输出

再次运行这个修改后的程序。你将始终看到以下输出：

```
当前余额为 $0
```

你可以看到这种方法将始终如一地产生正确的输出。



#### 问答环节

**问题 3.3 你在第** 1**章中展示了一些任务延续的示例。通过使用这种机制，我可以避免锁定吗？**

是的，任务延续确实可以在某些场景下消除使用锁或提供信号的必要性。然而，在很多情况下，使用其他同步构造会让你获益。使用 `lock` 语句和 `Interlocked` 类的演示就是这方面很好的例子。如果需要，你也可以在应用程序中组合使用不同的技术。

### 使用 AutoResetEvent 进行信号通知

考虑一个多线程环境，其中多个线程试图访问一个共享资源。现在假设这些线程中的任何一个获得了对该资源的访问权。一旦需求得到满足，该线程就会通知其他线程，告知它们现在可以使用这个资源了。这种通知被称为**信号通知**。本节将讨论一种信号通知构造，以演示不同的任务（更准确地说，是线程）如何协调它们的执行。

你已经熟悉锁定机制了，通过释放锁，一个线程通知另一个线程它可以继续执行。这也是一种信号通知。然而，本节描述了一种不同的构造（事件等待句柄），它使用了一种不同类型的信号通知。让我们来看看。

**注意要点**

我已经告诉过你，同步是一个庞大的主题。为了让你了解如何使用事件等待句柄进行信号通知，本章仅讨论 `AutoResetEvent` 类。关于 `ManualResetEvent` 和 `CountdownEvent` 类的讨论，请参见附录 A。

在我的城市，如果乘客想使用地铁服务，他需要购买一张代币形式的车票。（常旅客可以购买一张卡，并且也可以给卡充值。）地铁站台区域安保非常严格。乘客排成一队，通过扫描他们的代币依次进入限制区域。显然，如果多个乘客同时等待进入该区域，你需要形成（或维持）队列；否则，你会扰乱秩序并造成混乱。**然而，这个场景还有另一个特点：一旦有乘客通过，闸门会自动关闭。这类似于一个检票闸机，插入一张票只能让一位乘客通过，然后闸门自动关闭。** `AutoResetEvent` 完美地模拟了这些场景。文档对 `AutoResetEvent` 类的定义如下（参见 [`https://learn.microsoft.com/en-us/dotnet/api/system.threading.autoresetevent?view=net-8.0`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.autoresetevent%253Fview%253Dnet-8.0)）：

> *表示一个线程同步事件，当收到信号时，该事件会释放一个正在等待的线程，然后事件自动重置。如果没有线程在等待，则下一个进入等待状态的线程会立即被释放，并且事件自动重置。*

现在问题来了：如何使用 `AutoResetEvent`？很简单：你需要考虑以下方法：

*   **WaitOne**：一个线程调用此方法并进入等待（也称为阻塞）状态。

*   **Set**：一个未阻塞的线程（可以访问 `AutoResetEvent` 实例）在其上调用此方法，以释放一个被阻塞的线程。

别担心！接下来的例子会让你更清楚它们的用法。在我演示示例之前，**让我们看看如何创建一个 AutoResetEvent 实例。**

从 Visual Studio IDE 中，你可以获取以下内容：

```
namespace System.Threading
{
public sealed class AutoResetEvent : EventWaitHandle
{
public AutoResetEvent(bool initialState) : base(initialState,
EventResetMode.AutoReset) { }
}
}
```

这表明你可以像下面这样创建一个 `AutoResetEvent` 实例：

```
AutoResetEvent autoResetEvent = new(false);
```

由于 `AutoResetEvent` 类派生自 `EventWaitHandle` 类，你可以编写如下等效代码：

```
EventWaitHandle autoResetEvent = new AutoResetEvent(false);
```

有趣的是，`EventWaitHandle` 类有多个构造函数，每个构造函数都接受 `EventResetMode` 作为参数。下面是最简单的一个：

```
public EventWaitHandle(bool initialState, EventResetMode mode);
```

这个构造允许你编写另一个等效代码，如下所示：

```
EventWaitHandle autoResetEvent = new (false,EventResetMode.AutoReset);
```

最后，我想我不需要提醒你，你也可以使用 `var` 关键字。例如，下面这行代码也是有效的：

```
var autoResetEvent = new AutoResetEvent(false);
```

注意

你可能会注意到，在创建 `AutoResetEvent` 类的实例时，我向构造函数传递了 `false`。如果你向构造函数传递 `true`，则会立即调用其上的 `Set` 方法。换句话说，你从已信号状态开始，一个线程会立即被释放。但是，在我的示例中，我会选择传递 `false`。这是因为我没有见过哪个地铁站的官员允许第一位顾客不经检查就进入限制区域。

#### 演示 4

让我们考虑一个场景，三位潜在顾客想要进入一个购物中心（你也可以将其视为地铁站）。*假设两位顾客几乎同时到达入口。紧接着，第三位顾客也到达了这个购物中心的入口。*

顾客 1 或顾客 2 中的一位将首先进入商场，而顾客 3 应该是最后进入的。让我们看一个使用 `AutoResetEvent` 模拟此场景的程序。

```
using static System.Console;
var resetEvent = new AutoResetEvent(false);
WriteLine("两位顾客正在接近商场。");
Task.Run(VisitMall);
Task.Run(VisitMall);
// 施加一些延迟以模拟真实场景
Thread.Sleep(2000);
WriteLine("按任意键从主线程发出信号。");
ReadKey();
resetEvent.Set();
Thread.Sleep(1000);
// 不需要重置来关闭闸门
WriteLine("按任意键从主线程发出另一个信号。");
ReadKey();
resetEvent.Set();
Thread.Sleep(1000);
WriteLine("另一位顾客正在接近商场。");
Task.Run(VisitMall);
WriteLine("按任意键退出。");
ReadKey();
void VisitMall()
{
// 施加一个小延迟以模拟真实场景
Thread.Sleep(1000);
WriteLine($"顾客 {Task.CurrentId} 正在等待入场许可。");
resetEvent.WaitOne();
WriteLine($"顾客 {Task.CurrentId} 进入商场。");
}
```

#### 输出

以下是示例输出（我按下了 Enter 键来发出信号）：

```
两位顾客正在接近商场。
顾客 1 正在等待入场许可。
顾客 2 正在等待入场许可。
按任意键从主线程发出信号。
顾客 1 进入商场。
按任意键从主线程发出另一个信号。
顾客 2 进入商场。
另一位顾客正在接近商场。
按任意键退出。
顾客 3 正在等待入场许可。
```



#### 分析

此输出体现了以下特征：

*   该程序本质上演示了单向信号机制，其中工作线程等待主线程发送信号。

    **注意** 你可能会注意到反向流程也是可行的。在解决练习时，你将看到一个示例实现（参见练习 E3.6 的解答），该实现也演示了双向信号机制。

*   最初，顾客 1 和顾客 2 都在等待入场许可，但一旦主线程发出信号，只有顾客 1 获得了许可！**这说明了信号只能解除一个等待任务（即线程）的阻塞这一事实**。

*   **请注意，大门是自动关闭的。** 这就是为什么在顾客 1 进入商场后，没有其他顾客能自动进入商场。只有当主线程发出另一个信号时，第二位顾客才能进入商场。

*   现在就能理解为什么第三位顾客还不能进入商场了！当且仅当主线程发出另一个信号时，这位顾客才能进入。

**作者注：** 我希望你注意最后两点。在使用 `ManualResetEvent` 时，你会注意到这方面存在显著差异。让我展示一些示例输出。当我将下面这行代码 `var resetEvent = new AutoResetEvent(false);` 替换为 `var resetEvent = new ManualResetEvent(false);` 时，得到了以下示例输出（我按下了 Enter 键来发出信号）：

```
两位顾客正在接近商场。
顾客 1 正在等待入场许可。
顾客 2 正在等待入场许可。
按任意键从主线程发出信号。
顾客 1 进入商场。
顾客 2 进入商场。
按任意键从主线程发出另一个信号。
另一位顾客正在接近商场。
按任意键退出。
顾客 3 正在等待入场许可。
顾客 3 进入商场。
```

你注意到区别了吗？当主线程发出信号时，顾客 1 和顾客 2 都能够进入商场。此外，顾客 3 也能够进入商场，因为在此期间，大门并未通过调用 `Reset` 方法而关闭。不过，不用担心！你将在附录 A 中看到更多关于它们的讨论。

#### 问答环节

**Q3.4 在我看来，每次调用** **Set** **方法都会释放一个线程。这样理解正确吗？**

好问题。大多数情况下答案是肯定的；然而，也可能存在例外情况。在此背景下，微软声明如下（参见前面提到的链接）：

> *无法保证每次调用 Set 方法都会释放一个线程。如果两次调用间隔太近，以至于第二次调用发生在线程被释放之前，那么只会释放一个线程。就好像第二次调用没有发生过一样。*

**Q3.5 当一个线程在没有其他线程等待时调用** **Set** **方法，这会产生问题吗？**

这通常不会给你带来任何典型问题。在这种情况下，句柄会保持打开状态，直到另一个线程调用 `WaitOne`。

**Q3.6 “在这种情况下，句柄会保持打开状态，直到另一个线程调用** **WaitOne**。”这种设计选择背后有什么特定的考量吗？

考虑一个场景，两个线程参与到一个多线程环境中。一个线程调用 `Set` 方法，另一个线程同时调用 `WaitOne` 方法。然而，假设 `Set` 方法恰好在 `WaitOne` 方法之前执行。让我们假设，由于没有人在等待，你现在关闭了大门。但是，在此期间，另一个线程调用了 `WaitOne` 方法；因此它会无限期地等待下去。这就像你等待一扇门打开，但前面却没有队列的情况。现在你明白了，这种设计可以防止线程之间的竞态条件。

**Q3.7 我设想一个场景，多个线程将等待信号（并且我的代码使用** **AutoResetEvent**）。我是否可以提前多次调用 **Set** 方法来立即释放它们？

当我使用 `ManualResetEvent` 向你展示示例输出时，你看到这是可行的。但是，如果你的代码使用 `AutoResetEvent`，你需要记住以下几点。

如果在没有阻塞线程时调用 `Set` 方法，句柄会保持打开状态；但是，它不允许你提前发出多个信号。因此，无论你提前释放多少次信号都无关紧要；当这些线程出现时，只有一个线程会立即被释放。结果，其他线程将继续等待信号。

**作者注：** 练习 3.3 旨在演示此场景。

## 并发集合

并发集合是并行编程的重要组成部分。在多线程环境中，它们满足了线程安全集合的需求。事实上，它们针对高并发场景进行了优化。让我们开始讨论它们。

### System.Collections.Concurrent 命名空间

我假设你熟悉标准泛型集合，你在 `System.Collections.Generic` 命名空间中见过几种类型。然而，并发集合与那些普通集合不同。这里我们将重点介绍包含有限数量类型的 `System.Collections.Concurrent` 命名空间。在本节中，我将开始讨论 `IProducerConsumerCollection<T>` 接口。稍后，我将讨论以下类型：

*   `ConcurrentStack<T>`

*   `ConcurrentQueue<T>`

*   `ConcurrentDictionary<TKey,TValue>`

*   `ConcurrentBag<T>`

*   `BlockingCollection<T>`

你可以放心地认为 `ConcurrentStack<T>`、`ConcurrentQueue<T>` 和 `ConcurrentDictionary<TKey,TValue>` 是为其非并发版本 `Stack<T>`、`Queue<T>` 和 `Dictionary<TKey,TValue>` 而设计的。

然而，你可以看到还有两个额外的并发类，称为 `ConcurrentBag<T>` 和 `BlockingCollection<T>`。你将找不到它们的非并发等效类。

注意要点

`System.Collections.Concurrent` 命名空间还包含一些其他类型。我相信对上述类型的简要讨论将使你对并发集合的用法有一个清晰的认识。如果感兴趣，你可以从 [`​learn.​microsoft.​com/​en-us/​dotnet/​api/​system.​collections.​concurrent?​view=​net-8.​0`](https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent%253Fview%253Dnet-8.0) 了解其余类型。

相反，有些类在并发库中没有对应的类。`List<T>`、`SortedList<TKey,TValue>` 和 `SortedDictionary<TKey,TValue>` 就是这样的几个例子。



### IProducerConsumerCollection<T> 接口

该接口定义了用于生产者/消费者场景的线程安全集合的方法。在生产者/消费者集合中，生产者生成一些项（例如添加项），而消费者消费这些项（例如检索并移除项）。如果你熟悉栈和队列，应该已经理解这一点。

以下要点总结了生产者-消费者模式的一些重要特性：

*   开发者使用此模式来解耦生产项的过程与消费这些项的过程。
*   生产速率和消费速率可以不同。
*   通常，我们使用队列来存储项。这是因为最先生产的项通常也会被最先消费。

`ConcurrentQueue<T>`、`ConcurrentStack<T>` 和 `ConcurrentBag<T>` 类实现了 `IProducerConsumerCollection<T>` 接口。如果你在 Visual Studio 中查看，会看到图 3-2 所示的界面。

![](img/617342_1_En_3_Fig2_HTML.jpg)

一段 10 行的 C# 代码。它在 System.Collections.Concurrent 命名空间中定义了一个名为 IProducerConsumerCollection 的接口。该接口继承了多个接口，并提供了线程安全的方法，用于在并发集合中添加、移除、复制项以及将项转换为数组。

图 3-2
System.Collections.Concurrent 命名空间中的 IProducerConsumerCollection<T> 接口

你可以看到 `IProducerConsumerCollection<T>` 继承自另外三个接口，并包含四个方法：`CopyTo`、`ToArray`、`TryAdd` 和 `TryTake`。后两个方法对我们接下来的讨论很有用。我们来了解一下它们。

*   `TryAdd` 方法尝试向 `IProducerConsumerCollection<T>` 添加一个对象。如果对象添加成功，该方法返回 `true`；否则返回 `false`。
*   `TryTake` 方法尝试从 `IProducerConsumerCollection<T>` 中移除并返回一个对象。如果对象被成功移除并返回，该方法返回 `true`；否则返回 `false`。（你可能注意到，方法签名中的 `item` 参数用于存放被移除的对象。）

你知道，如果一个具体类实现了 `IProducerConsumerCollection<T>` 接口，它必须提供接口中成员的实现。（从 C# 8.0 开始，你可以拥有默认接口方法，这些方法可以包含一些默认实现。但我这里不讨论它们。）由于 `ConcurrentQueue<T>`、`ConcurrentStack<T>` 和 `ConcurrentBag<T>` 类实现了 `IProducerConsumerCollection<T>` 接口，它们必须提供 `TryAdd` 和 `TryTake` 方法的实现。

让我们看看 `ConcurrentStack<T>` 类是如何实现 `TryAdd` 方法的。从 Visual Studio 中，你可以看到以下显式实现：

```
bool IProducerConsumerCollection.TryAdd(T item)
{
Push(item);
return true;
}
```

其中 `Push` 方法进一步定义如下：

```
public void Push(T item)
{
Node newNode = new Node(item);
newNode._next = _head;
if (Interlocked.CompareExchange(ref _head, newNode, newNode._next) != newNode._next)
{
PushCore(newNode, newNode);
}
```

你可以看到，在栈的情况下，`TryAdd` 方法内部调用了 `Push` 方法。`Push` 方法中 `Interlocked` 操作的存在确保了在使用此方法时，你无需担心 `lock` 语句。

类似地，如果你研究 `ConcurrentQueue<T>` 类如何实现 `TryAdd` 方法，你会看到以下内容：

```
bool IProducerConsumerCollection.TryAdd(T item)
{
Enqueue(item);
return true;
}
```

你可以看到，在队列的情况下，`TryAdd` 方法内部调用了 `Enqueue` 方法。进一步研究，你会发现 `Enqueue` 方法定义如下：

```
public void Enqueue(T item)
{
if (!_tail.TryEnqueue(item))
{
EnqueueSlow(item);
}
}
```

然而，`EnqueueSlow` 方法使用了 `lock` 语句，如下所示：

```
private void EnqueueSlow(T item)
{
while (true)
{
ConcurrentQueueSegment tail = _tail;
// 尝试追加到现有尾部。
if (tail.TryEnqueue(item))
{
break;
}
lock (_crossSegmentLock)
{
// 其余代码未显示
```

注意要点

从这些代码片段中，你可以看到 `ConcurrentStack<T>` 和 `ConcurrentQueue<T>` 类显式实现了 `TryAdd` 方法，并通过特定命名的公共方法（如 `Push` 和 `Enqueue`）公开了相同的功能。你可能还会注意到，我是在 .NET 8 中执行程序时选取的这些代码片段。然而，如果你在 .NET 7 中查看相同的代码，你会看到许多辅助注释，这些注释可以帮助你更好地理解这些函数。

你从这些代码片段中是否还发现了其他重要的观察点？如果没有，别担心！你会在下一节中看到它们，届时我也会总结一些其他要点。现在，我们来谈谈 `TryTake` 方法。

在图 3-2 中，我向你展示了 Visual Studio IDE 中 `IProducerConsumerCollection<T>` 接口的详细信息。该图显示 `TryTake` 方法具有以下签名：

```
bool TryTake([MaybeNullWhen(false)] out T item);
```

你明白，`IProducerConsumerCollection<T>` 的实现者必须提供此方法的实现。我已经研究了 `ConcurrentStack<T>` 和 `ConcurrentQueue<T>` 类中的 `TryAdd` 方法。你可以重复类似的调查，并基本了解以下内容：

*   在栈的情况下，`TryTake` 方法移除最近添加的元素。
*   在队列的情况下，`TryTake` 方法移除最早添加的元素。
*   在包的情况下，`TryTake` 方法移除它能够最高效移除的任何元素。



### 显著特性

基于我们目前对并发集合的讨论，我来指出其显著特性。我建议你在进入下一节之前仔细阅读这些内容。

1.  **当你看到并发集合及其对应的非并发版本时，你会发现相似之处。** 显然，它们在访问机制上存在一些差异，但总体概念是相同的。例如，`ConcurrentQueue<T>` 和 `Queue<T>` 都支持先进先出机制。因此，如果你熟悉 `Queue<T>`，就能轻松理解 `ConcurrentQueue<T>`。

2.  **这些集合的使用者无需担心锁的问题。** 你可能会发现，这些结构内部已经提供了必要的锁语句。例如，当我在 `ConcurrentStack<T>` 和 `ConcurrentQueue<T>` 中展示 `TryAdd` 的实现时，你看到设计者已经在相应位置内部使用了 `lock` 和 `interlocked`。这暗示了微软通过在内部使用锁语句来使并发集合成为线程安全的。事实上，在讨论并发字典时，微软也确保了以下几点（参见 [`​learn.​microsoft.​com/​zh-cn/​dotnet/​api/​system.​collections.​concurrent.​concurrentdictio​nary-2?​view=​net-8.​0`](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.concurrent.concurrentdictionary-2%253Fview%253Dnet-8.0)）：

> *对于字典的修改和写入操作，`ConcurrentDictionary<TKey,TValue>` 使用细粒度锁来确保线程安全。*

**注意要点**

在此背景下，我也鼓励你阅读微软博客 [`​devblogs.​microsoft.​com/​pfxteam/​faq-are-all-of-the-new-concurrent-collections-lock-free/​`](https://devblogs.microsoft.com/pfxteam/faq-are-all-of-the-new-concurrent-collections-lock-free/) 以获取更多信息。不过，我建议你在熟悉这些并发集合的常见操作并掌握内存屏障的基本概念后再阅读这篇博客。

1.  在内置实现中（我在研究 `ConcurrentStack<T>` 和 `ConcurrentQueue<T>` 的 `TryAdd` 方法时展示过），**你还可以看到如何使用链表，这有利于实现无锁或低锁方案**。

2.  你看到 `ConcurrentStack<T>` 和 `ConcurrentQueue<T>` 类显式实现了 `TryAdd` 方法，并通过特定命名的公共方法（如 `Push` 和 `Enqueue`）暴露了相同的功能。**如果你研究** **TryTake** **方法，也会有类似的发现。唯一的区别是，这次你会看到** **TryPop** **（针对栈）和** **TryDequeue** **（针对队列）方法。**

3.  稍后，你将看到 `ConcurrentDictionary<TKey,TValue>` 类。它是唯一一个允许通过键访问特定项的并发集合。例如，如果一个字典包含 10 个元素，你可以使用键获取第五个元素（而不移除它）。

**注意要点**

你可能会注意到，`ConcurrentStack<T>`、`ConcurrentQueue<T>` 和 `ConcurrentBag<T>` 类也有一个 `TryPeek` 方法，你可以用它来查看集合中的下一个项而不移除它。然而，这些类中的 `TryPeek` 方法只允许我们查看集合中的一个项，而 `ConcurrentDictionary<Tkey,TValue>` 类则允许你使用键查看任何项。

1.  关于 `IProducerConsumerCollection<T>` 接口，官方文档说明如下（参见 [`​learn.​microsoft.​com/​zh-cn/​dotnet/​api/​system.​collections.​concurrent.​iproducerconsume​rcollection-1?​view=​net-8.​0`](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.concurrent.iproducerconsumercollection-1%253Fview%253Dnet-8.0)）：

> *定义用于操作专为生产者/消费者使用场景设计的线程安全集合的方法。此接口为生产者/消费者集合提供了统一表示，以便 `BlockingCollection<T>` 等更高级别的抽象可以将该集合用作底层存储机制。*

显然，`IProducerConsumerCollection<T>` 类型可以根据你的需求使用。此外，官方文档还指出，**当你将它们与** **BlockingCollection<T>** **类一起使用时，它们可以作为后备存储。**（我将在讨论 `BlockingCollection<T>` 类时进一步介绍这一点。）

#### 问答环节

**问 3.8 既然我们可以使用锁语句等常见同步技术来确保线程安全，为什么还需要并发集合？**

使用锁语句，你实际上是将多线程代码段转变为单线程代码段（至少在锁语句内部）。因此，你基本上抵消了使用多线程应用程序的相关优势。

**问 3.9 对于简单的应用程序，使用少量锁语句有关系吗？**

诚然，对于小型应用程序，使用少量锁语句影响不大。但企业级应用程序呢？如果你需要在多个地方使用 `lock` 语句，但不幸遗漏了其中一个，你将得到错误的输出。当多个开发人员在同一个代码库上工作时，这类问题很容易发生。这就是为什么尽管 `lock` 语句可以使你的代码线程安全，但它们并不总能提供理想的解决方案。

**问 3.10 既然如此，如何制定更好的解决方案？**

请注意，与其操作一个非线程安全的数据结构，并通过自己添加 `lock` 语句来保护其使用，不如直接操作线程安全的数据结构，因为设计者本身已经确保了线程安全。好消息是，微软通过提供并发集合为你提供了这种便利，这正是我们当前讨论的主题。



### ConcurrentStack<T>

本节演示如何在程序中使用 `ConcurrentStack<T>` 类。它是一个线程安全的后进先出（LIFO）集合。你已经知道，其非并发等效类是 `Stack<T>`。现在让我们进行一些编程练习。

以下代码创建了该类的实例：

```
var stack = new ConcurrentStack();
```

`Push` 方法将一个元素插入到栈顶。下面是一个示例，我按如下方式压入三个元素：

```
stack.Push(1);
stack.Push(2);
stack.Push(3);
```

现在栈中包含三个元素。让我们探讨另外两个有用的方法。

*   `TryPeek` 方法尝试返回栈顶元素，但不将其移除。

*   而 `TryPop` 方法则尝试移除栈顶元素。如果栈为空，它将返回 `false`。

让我们通过添加以下代码段来测试这些方法：

```
int top;
if (stack.TryPeek(out top))
WriteLine($"{top} is on top now.");
if (stack.TryPop(out top))
WriteLine($"{top} is popped now.");
if (stack.TryPeek(out top))
WriteLine($"{top} is on top now.");
```

此时，如果你运行此程序，你将看到以下输出：

```
3 is on top now.
3 is popped now.
2 is on top now.
```

输出证实 `TryPeek` 并未移除栈顶元素，而 `TryPop` 方法能够弹出栈顶元素（在我们的示例中是 3）。

有一种用于高效弹出的方法，名为 `TryPopRange`。此方法尝试以原子方式从 `ConcurrentStack<T>` 的顶部弹出并返回多个元素。此方法最简单的版本具有以下签名：

```
public int TryPopRange(T[] items)
```

你可以看到 `TryPopRange` 的返回类型不是布尔值，而是 `int`。记住这一点，你可以编写以下代码，尝试从栈顶弹出五个元素并显示结果（在此代码段中，`items` 是一个占位符，用于保存元素）：

```
var items = new int[5];
if (stack.TryPopRange(items) > 0)
{
foreach (int item in items)
{
Write($"{item}\t");
}
}
```

你可能会想，既然我们的栈现在只有两个元素，此时尝试弹出超过两个元素可能会导致异常。**然而，这个假设是不正确的！** 如果你运行这段代码，你不会收到任何异常；相反，你会看到以下输出：

```
2       1       0       0       0
```

你可以看到 2 和 1 被成功弹出。剩下的零是怎么回事？你猜对了！它们是数组单元格的默认值。

然而，`TryPopRange` 方法还有另一个重载，其签名如下：

```
public int TryPopRange(T[] items, int startIndex, int count)
```

这些参数具有其通常的含义（你可以在 [`​learn.​microsoft.​com/​en-us/​dotnet/​api/​system.​collections.​concurrent.​concurrentstack-1.​trypoprange?​view=​net-8.​0`](https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent.concurrentstack-1.trypoprange%253Fview%253Dnet-8.0) 了解它们）。使用此重载版本，如果你编写以下代码段：

```
var items = new int[5];
if (stack.TryPopRange(items, 1, 3) > 0)
{
foreach (int item in items)
{
Write($"{item}\t");
}
}
```

你将看到以下输出：

```
0       2       1       0       0
```

请注意，这次栈顶的三个元素被弹出，并且它们被放置在 `items` 数组中，起始索引为 1。

**注意点**

然而，在使用 `TryPopRange` 的这个重载版本时，你需要小心。如果 `startIndex + count` 大于 items 的长度，你将收到 `System.ArgumentException` 异常。

如果你需要向栈中添加许多元素，一次压入一个元素可能不是一个好主意。在这种情况下，你可以使用一个高效的方法，称为 `PushRange`。关于此方法，微软声明如下（参见 [`​learn.​microsoft.​com/​en-us/​dotnet/​api/​system.​collections.​concurrent.​concurrentstack-1.​pushrange?​view=​net-8.​0`](https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent.concurrentstack-1.pushrange%253Fview%253Dnet-8.0)）：

> ***…PushRange*** *保证所有元素将以原子方式添加，这意味着其他线程无法在正在压入的元素之间插入元素。items 数组中索引较低的元素将在索引较高的元素之前被压入。*

为了说明这一点，让我创建一个包含三个整数的数组，并按如下方式将它们压入当前栈：

```
var newElements = new int[] { 10, 11, 12 };
stack.PushRange(newElements);
```

如果你设置断点并调试代码，你将看到预期的结果（参见图 3-3）。

![](img/617342_1_En_3_Fig3_HTML.jpg)

一个运行 3 行 C 代码片段的工作区截图。它创建了一个值为 10、11 和 12 的整数数组，并使用 PushRange 方法将整个数组压入栈中。ReadKey 方法在终止程序前等待按键。

图 3-3

整数 10、11 和 12 被压入栈中

**注意**

你可以下载 `UnderstandingConcurrentStack` 项目来运行我迄今为止讨论的代码段。

我想你现在已经对并发栈有了概念。**既然你正在学习并行编程，现在让我们练习一个在多线程环境中涉及多个任务的程序**。在这个例子中，你将看到以下命名空间：

```
using System.Collections.Concurrent;
```

这是因为我们正在处理此命名空间中可用的类型。

**注意**

事实上，在本节的所有程序中，你都会看到这个命名空间。

接下来，你将看到我使用以下代码：

```
IProducerConsumerCollection cars = new ConcurrentStack();
```

你可以看到我在实例化 `ConcurrentStack<Car>` 的实例时使用了多态代码。或者，我可以这样实例化：`ConcurrentStack<Car> cars = new ConcurrentStack<Car>()``;`。这种方法可以让我在 `cars` 实例上调用类特定的方法，例如 `Push` 和 `TryPop`。然而，我没有选择这种方法，原因如下：

*   你可以轻松更改底层数据结构。例如，当我向你演示 `Queue` 类的并发版本时，我只会更改一行代码，如下所示：`IProducerConsumerCollection<Car> cars= new ConcurrentQueue<Car>();`。在该演示中不会有其他更改。

接下来，你将看到两个不同的任务（`addBlackCarModelsTask` 和 `addNonBlackCarModelsTask`）开始在单独的线程上运行。这些任务用于压入不同的 `Car` 实例，其中 `Car` 类定义如下：

```
class Car(string model, string color)
{
private string _model = model;
private string _color = color;
public override string ToString()
{
return $"[{_model},{_color}]";
}
}
```

**注意点**

我在此类中使用了主构造函数。此功能来自 C# 12。以下是在 `Car` 类中不使用主构造函数的等效代码：

```
class Car
{
private string _model;
private string _color;
public Car(string model, string color)
{
_model = model;
_color = color;
}
public override string ToString()
{
return $"[{_model},{_color}]";
}
}
```

你可以在 [`​learn.​microsoft.​com/​en-us/​dotnet/​csharp/​whats-new/​tutorials/​primary-constructors`](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/tutorials/primary-constructors) 了解更多关于主构造函数的信息。

为了使程序简短明了，我使用了三个简单的方法。它们如下所示：



*   `AddBlackCarModels` 方法用于添加黑色汽车。
*   `AddNonBlackCarModels` 方法用于添加非黑色汽车。
*   `RemoveCarModels` 方法用于从集合中移除汽车。

一旦汽车被添加到堆栈中，就会创建第三个名为 `removeCarsTask` 的任务来执行 `RemoveCarModels` 方法。现在，你应该能毫无困难地理解程序的其余部分了。

#### 演示 5

以下是完整的程序：

注意事项

我希望你注意以下几点：

*   为了演示不同集合的工作机制，我在本次演示及后续演示中只使用了少量汽车。因此，你无需担心这些示例中少量的代码重复。在实际场景中，你可以使用通用功能来避免代码重复。
*   为简单起见并避免过多输入，我交替使用了术语*汽车型号*和*汽车*。希望这不会给你带来太多困扰。

```
using static System.Console;
using System.Collections.Concurrent;
IProducerConsumerCollection cars = new ConcurrentStack();
var addBlackCarModelsTask = Task.Run(AddBlackCarModels);
var addNonBlackCarModelsTask = Task.Run(AddNonBlackCarModels);
Task.WaitAll(addBlackCarModelsTask, addNonBlackCarModelsTask);
WriteLine($"A total of {cars.Count} cars are added to the repository.");
WriteLine("Removing the items now...");
var removeCarsTask = Task.Run(RemoveCarModels);
removeCarsTask.Wait();
WriteLine($"A total of {cars.Count} cars are present in the repository now.");
void AddNonBlackCarModels()
{
Car car;
car = new("Hyundai Creta", "Pearl");
WriteLine($"Adding: {car}");
cars.TryAdd(car);
Thread.Sleep(1000);
car = new("Maruti Suzuki Alto 800", "Red");
WriteLine($"Adding: {car}");
cars.TryAdd(car);
Thread.Sleep(1000);
car = new("Toyota Fortuner Avant", "Bronze");
WriteLine($"Adding: {car}");
cars.TryAdd(car);
Thread.Sleep(1000);
}
void AddBlackCarModels()
{
Car car;
car = new("Toyota Fortuner Attitude", "Black");
WriteLine($"Adding: {car}");
cars.TryAdd(car);
Thread.Sleep(1000);
car = new("Hyundai Creta Abyss", "Black");
WriteLine($"Adding: {car}");
cars.TryAdd(car);
Thread.Sleep(1000);
}
void RemoveCarModels()
{
foreach (Car car in cars)
{
cars.TryTake(out Car result);
WriteLine($"Tried removing: {result}");
}
}
// Using primary constructor
class Car(string model, string color)
{
private string _model = model;
private string _color = color;
public override string ToString()
{
return $"[{_model}, {_color}]";
}
}
```

#### 输出

以下是示例输出：

```
Adding: [Toyota Fortuner Attitude, Black]
Adding: [Hyundai Creta, Pearl]
Adding: [Hyundai Creta Abyss, Black]
Adding: [Maruti Suzuki Alto 800, Red]
Adding: [Toyota Fortuner Avant, Bronze]
A total of 5 cars are added to the repository.
Removing the items now...
Tried removing: [Toyota Fortuner Avant, Bronze]
Tried removing: [Maruti Suzuki Alto 800, Red]
Tried removing: [Hyundai Creta Abyss, Black]
Tried removing: [Hyundai Creta, Pearl]
Tried removing: [Toyota Fortuner Attitude, Black]
A total of 0 cars are present in the repository now.
```

#### 分析

你可以看到，所有五种汽车型号都被添加到了堆栈中，但它们是以后进先出（LIFO）的方式被移除的。

### ConcurrentQueue<T>

`ConcurrentQueue<T>` 类是一个线程安全的先进先出（FIFO）集合。你已经知道，它的非并发等效类是 `Queue<T>`。我之前告诉过你，如果你熟悉 `Queue<T>`，就能轻松理解 `ConcurrentQueue<T>`。让我们验证一些使用该类有用方法的简单代码片段。

以下代码创建了该类的一个实例：

```
var queue = new ConcurrentQueue();
```

在讨论 `ConcurrentStack<T>` 类时，你使用了 `Push` 和 `TryPop` 方法。这次你将看到 `Enqueue` 和 `TryDequeue` 方法。`Enqueue` 方法在队列的末尾（通常称为*尾部*）添加一个元素。以下是添加三个元素的示例：

```
queue.Enqueue(1);
queue.Enqueue(2);
queue.Enqueue(3);
```

现在队列包含三个元素。让我们检查另外两个有用的方法。

*   `TryPeek` 方法尝试返回队列开头（通常称为*前端*）的元素，但不将其移除。
*   而 `TryDequeue` 方法则尝试从前端移除元素。否则，它将返回 `false`。

让我们通过追加以下代码片段来测试这些方法：

```
int front;
if (queue.TryPeek(out front))
WriteLine($"{front} is at the front now.");
if (queue.TryDequeue(out front))
WriteLine($"{front} is removed now.");
if (queue.TryPeek(out front))
WriteLine($"{front} is at the front now.");
```

此时，如果你运行此程序，可以看到以下输出：

```
1 is at the front now.
1 is removed now.
2 is at the front now.
```

输出证实 `TryPeek` 没有移除前端元素，而 `TryDequeue` 方法能够移除前端元素（在我们的示例中是 3）。

注意

你可以下载项目 `UnderstandingConcurrentQueue` 来运行我迄今为止讨论的这些代码片段。

现在让我们练习一个在多线程环境中涉及多个任务的程序。

#### 演示 6

在之前的演示中，你看到了以下代码行：

```
IProducerConsumerCollection cars = new ConcurrentStack();
```

将这行代码替换为以下内容（关键更改以粗体显示）：

```
IProducerConsumerCollection cars = new ConcurrentQueue();
```

此程序中没有其他更改。由于这是一个小改动，我不展示整个程序。你可以下载项目 `Demo6_ConcurrentQueueDemo` 来查看完整程序。

#### 输出

运行此程序后的示例输出如下：

```
Adding: [Hyundai Creta, Pearl]
Adding: [Toyota Fortuner Attitude, Black]
Adding: [Maruti Suzuki Alto 800, Red]
Adding: [Hyundai Creta Abyss, Black]
Adding: [Toyota Fortuner Avant, Bronze]
A total of 5 cars are added to the repository.
Removing the items now...
Tried removing: [Hyundai Creta, Pearl]
Tried removing: [Toyota Fortuner Attitude, Black]
Tried removing: [Maruti Suzuki Alto 800, Red]
Tried removing: [Hyundai Creta Abyss, Black]
Tried removing: [Toyota Fortuner Avant, Bronze]
A total of 0 cars are present in the repository now.
```

#### 分析

你可以看到，所有五种不同的汽车型号都被添加到了队列中，随后它们以先进先出（FIFO）的方式被移除。



### ConcurrentBag<T>

在前文中，你已经了解了栈和队列的并发版本。不过，如果你熟悉栈和队列数据结构的概念，可能会觉得有些乏味。这次，让我们来学习不保证顺序的并发包。它们既不是先进先出（FIFO），也不是后进先出（LIFO）。微软对此有如下说明（参见 [`​learn.​microsoft.​com/​en-us/​dotnet/​api/​system.​collections.​concurrent.​concurrentbag-1?​view=​net-8.​0`](https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent.concurrentbag-1%253Fview%253Dnet-8.0)）：

> *当顺序无关紧要时，包（Bag）适用于存储对象，并且与集合（Set）不同，包支持重复项。ConcurrentBag<T> 是一个线程安全的包实现，针对同一线程既生产又消费包中数据的场景进行了优化。ConcurrentBag<T> 接受 `null` 作为引用类型的有效值。*

在并发栈中，你看到了 `Push`、`TryPop` 和 `TryPeek` 方法。在并发队列中，你看到了 `Enqueue`、`TryDequeue` 和 `TryPeek` 方法。而在并发包中，你将在类似场景中看到 `Add`、`TryTake` 和 `TryPeek` 方法。

不过，在我展示演示之前，让我们先了解其基本工作机制。我要告诉你，这是一个复杂的算法。（如果你不同意，我建议你去看看内置方法 `TrySteal` 的实现。）然而，我将尝试通过一些简单的图表来为你简化这个算法，你马上就会看到。

在查看这些图表之前，请记住，在内部，每个线程都有自己独立的存储空间（更具体地说，是它自己的私有链表）。因此，在添加数据时，不会发生冲突。在图 3-4 中，两个线程在自己的线程区域中添加了一些项目（使用 `Add` 方法）。

![](img/617342_1_En_3_Fig4_HTML.jpg)

一个并发包的矩形块示意图。左侧为线程 A 的椭圆区域，包含三个项目 1、2 和 3；右侧为线程 B 的椭圆区域，包含两个项目 item 4 和 item 5。

图 3-4

线程 A 和线程 B 添加五个项目后并发包的状态

通过调用 `TryTake` 方法，线程可以从其存储区域中移除一个元素。假设线程 A 调用一次 `TryTake` 并移除了 Item-3。再假设线程 B 调用了两次 `TryTake` 方法。结果，Item 4 和 Item 5 都将（逐个）从其存储区域中被移除。图 3-5 描绘了这些移除操作后的情况。

![](img/617342_1_En_3_Fig5_HTML.jpg)

一个并发包的矩形块示意图。左侧为线程 A 的椭圆区域，包含两个项目 item 1 和 item 2，其中椭圆代表 item 3。右侧为线程 B 的空椭圆区域，顶部为 item 4，中心为 item 5。

图 3-5

移除 Item-3、Item-4 和 Item-5 后并发包的状态

假设线程 B 再次调用 `TryTake` 方法。由于它的线程区域中没有项目，现在它将尝试从邻居（即线程 A 的存储区域）中获取另一个项目（见图 3-6）。

![](img/617342_1_En_3_Fig6_HTML.jpg)

一个并发包的矩形块示意图。左侧为表示锁定区域的椭圆，包含两个项目 item 1 和 item 3。右侧为线程 B 的空椭圆区域，连接到锁定区域。

图 3-6

线程 B 正在从线程 A 窃取一个项目

在获取这个项目时，线程 A 的存储区域将被锁定（如果你查看 `TrySteal` 的实现，可以看到 `Interlocked` 操作）。因此，这次执行速度会变慢。在这个算法中，由于一个线程从另一个线程窃取项目，这通常被称为**工作窃取算法**。

在接下来的演示中，你会看到我使用 `TryTake` 方法。此方法尝试从并发包中移除并返回一个对象。如果你在 Visual Studio 中查看其实现，会看到以下内容：

```
public bool TryTake([MaybeNullWhen(false)] out T result)
{
WorkStealingQueue? queue =
GetCurrentThreadWorkStealingQueue(forceCreate: false);
return (
queue != null &&
queue.TryLocalPop(out result)) ||
TrySteal(out result, take: true);
}
```

进一步研究你会发现，`TryLocalPop` 从队列尾部移除一个项目，而 `TrySteal` 是一个本地辅助方法，用于从任何其他非空线程窃取项目。希望这些对你来说已经清晰了！

然而，大多数情况下，线程会向自己的存储区域添加项目，并从自己的存储区域移除项目。由于这些情况不需要使用锁，因此执行速度非常快。

我想你已经明白了！现在让我们来看演示。在之前的演示中，你看到了以下代码行：

```
IProducerConsumerCollection cars = new ConcurrentQueue();
```

这次你将看到以下内容（关键变化以粗体显示）：

```
IProducerConsumerCollection cars = new ConcurrentBag();
```

请注意，`ConcurrentBag<T>` 实现了 `IProducerConsumerCollection<T>` 接口的 `TryAdd` 方法，如下所示：

```
bool IProducerConsumerCollection.TryAdd(T item)
{
Add(item);
return true;
}
```

你可以看到 `TryAdd` 方法内部调用了 `Add` 方法。我在本次演示中使用 `TryAdd` 方法是为了使其与之前的程序相似。

不过，我对这些方法稍作修改。之前你看到的是 `AddBlackCarModels` 和 `AddNonBlackCarModels`。那时，这些 `AddXXX` 方法只执行添加操作；这次我将它们重命名为 `ProcessXXX`（即 `ProcessBlackCarModels` 和 `ProcessNonBlackCarModels`）。这是因为为了描述并发包的工作机制，我希望相应的任务同时执行添加和移除操作。此外，我还显示了任务 ID，以验证哪个任务执行了添加或移除操作。



#### 演示 7

以下是完整的程序。（`Car` 类没有变化，为避免重复，此处未显示。）

```
using static System.Console;
using System.Collections.Concurrent;
IProducerConsumerCollection cars = new ConcurrentBag();
var addBlackCars = Task.Run(ProcessBlackCarModels);
var addNonBlackCars = Task.Run(ProcessNonBlackCarModels);
Task.WaitAll(addBlackCars, addNonBlackCars);
WriteLine($"目前，仓库中包含 {cars.Count} 辆车。");
void ProcessNonBlackCarModels()
{
Car car;
car = new("现代 Creta", "珍珠白");
WriteLine($"正在添加：{car} 使用任务-{Task.CurrentId}");
cars.TryAdd(car);
Thread.Sleep(1000);
car = new("马鲁蒂铃木 Alto 800", "红色");
WriteLine($"正在添加：{car} 使用任务-{Task.CurrentId}");
cars.TryAdd(car);
Thread.Sleep(1000);
car = new("丰田 Fortuner Avant", "古铜色");
WriteLine($"正在添加：{car} 使用任务-{Task.CurrentId}");
cars.TryAdd(car);
Thread.Sleep(1000);
WriteLine($"任务-{Task.CurrentId} 现在将尝试移除一个项目。");
if (cars.Count > 0)
{
cars.TryTake(out Car removeCar);
WriteLine($"尝试移除：{removeCar} 使用任务-
{Task.CurrentId}");
}
}
void ProcessBlackCarModels()
{
Car car;
car = new("丰田 Fortuner Attitude", "黑色");
WriteLine($"正在添加：{car} 使用任务-{Task.CurrentId}");
cars.TryAdd(car);
Thread.Sleep(1000);
car = new("现代 Creta Abyss", "黑色");
WriteLine($"正在添加：{car} 使用任务-{Task.CurrentId}");
cars.TryAdd(car);
// 设置一个相对较长的休眠时间，以便另一个
// 任务可以在此期间完成。
Thread.Sleep(5000);
WriteLine($"任务-{Task.CurrentId} 现在将尝试移除三个项目。");
for (int i = 0; i  0)
{
cars.TryTake(out Car removeCar);
WriteLine($"尝试移除：{removeCar} 使用任务-
{Task.CurrentId}");
}
}
}
// Car 类没有变化，为避免重复，此处未显示。
```

#### 输出

以下是运行此程序后的示例输出：

```
正在添加：[丰田 Fortuner Attitude, 黑色] 使用任务-1
正在添加：[现代 Creta, 珍珠白] 使用任务-2
正在添加：[现代 Creta Abyss, 黑色] 使用任务-1
正在添加：[马鲁蒂铃木 Alto 800, 红色] 使用任务-2
正在添加：[丰田 Fortuner Avant, 古铜色] 使用任务-2
任务-2 现在将尝试移除一个项目。
尝试移除：[丰田 Fortuner Avant, 古铜色] 使用任务-2
任务-1 现在将尝试移除三个项目。
尝试移除：[现代 Creta Abyss, 黑色] 使用任务-1
尝试移除：[丰田 Fortuner Attitude, 黑色] 使用任务-1
尝试移除：[现代 Creta, 珍珠白] 使用任务-1
目前，仓库中包含 1 辆车。
```

#### 分析

请注意，`task-1` 添加了黑色车辆，而 `task-2` 添加了非黑色车辆。随后，`task-2` 移除了一辆车，`task-1` 又移除了三辆车。有趣的部分在于：在移除这些车辆时，这些任务会首先尝试移除由它们自己添加的车辆。例如，`task-2` 移除了车辆 [丰田 Fortuner Avant, 古铜色]，因为它在其私有存储中可用。然而，`task-1` 只添加了两辆黑色车辆。这就是为什么在移除时，它首先移除了那些黑色车辆，然后从相邻任务中取走了另一辆车并将其移除。

你是否注意到了另一个有趣的点？每个线程首先尝试移除它们最近添加到本地列表中的项目。然而，在从相邻列表移除项目时，`task-1` 移除了相邻列表中最久未添加的项目。

**作者注：** 关于移除过程，如果你感兴趣，可以查看在线讨论：[`​stackoverflow.​com/​questions/​78382286/​trytake-is-stealing-an-element-that-was-added-least-recently-on-another-thread/​78387452#78387452`](https://stackoverflow.com/questions/78382286/trytake-is-stealing-an-element-that-was-added-least-recently-on-another-thread/78387452%252378387452)。

#### 问答环节

**Q3.11 List<T> 与 ConcurrentBag<T> 有何不同？**

`List<T>` 是有序的，而 `ConcurrentBag<T>` 是无序的。然而，需要理解的重要一点是，`ConcurrentBag<T>` 是线程安全的，而另一个则不是线程安全的。在并发环境中，与其手动使用 `List<T>` 实现锁定机制，不如使用像 `ConcurrentBag<T>` 这样的内置线程安全构造，这通常更有利。



### BlockingCollection<T>

微软对 `BlockingCollection<T>` 类的说明如下（参见 [`​learn.​microsoft.​com/​en-us/​dotnet/​api/​system.​collections.​concurrent.​blockingcollecti​on-1?​view=​net-8.​0`](https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent.blockingcollection-1%253Fview%253Dnet-8.0)）：

> *为实现了 IProducerConsumerCollection<T> 的线程安全集合提供阻塞和边界功能。*

为什么我们需要阻塞和边界功能？让我提醒你，生产者-消费者模式的核心思想是生产者生产一些项目，消费者消费这些项目。然而，生产和消费的速率可能不同。因此，你需要为以下情况做好准备：

*   如果底层集合已满，则无法添加项目。
*   如果底层集合为空，则无法移除项目。

这就是为什么我们在生产者-消费者模式中需要阻塞和边界功能。

让我们回顾一下如何使用 `IProducerConsumerCollection<T>` 接口内置的 `TryAdd` 和 `TryTake` 方法。当 `TryXXX` 方法不成功时，它们会返回 `false`。（例如，在 `ConcurrentQueue<T>` 上调用 `TryTake` 方法，如果队列为空，则返回 `false`。）

然而，有时你希望消费者等待直到有项目可用，或者生产者等待直到有可用槽位来放置生产出的项目。如何实现这一点？你可能会倾向于创建这些方法的重载版本。但是，C# 的设计者让你的工作变得简单！他们设计了 `BlockingCollection<T>` 类型来支持这些场景。

现在的问题是：`BlockingCollection<T>` 如何提供帮助？它包装任何实现了 `IProducerConsumerCollection<T>` 的集合。因此，根据用户的选择，它可以包装以下任何类型：

*   `ConcurrentQueue<T>`
*   `ConcurrentStack<T>`
*   `ConcurrentBag<T>`

默认情况下，它使用 `ConcurrentQueue<T>`。因此，现在如果有项目可用，消费者可以从被包装的集合中取出一个项目。否则，消费者会被阻塞。类似地，通过限制集合的大小，你可以在集合满时阻塞生产者。以这种方式限制的集合被称为**有界阻塞集合**。

**注意要点**

阻塞集合本身并不是一个集合。它只是对实现了 `IProducerConsumerCollection<T>` 接口的底层集合的一个包装。

让我们看看如何使用 `BlockingCollection<T>` 类。在撰写本文时，该类具有以下构造函数：

```
public BlockingCollection();
public BlockingCollection(IProducerConsumerCollection collection);
public BlockingCollection(int boundedCapacity);
public BlockingCollection(IProducerConsumerCollection collection, int boundedCapacity);
```

你可以看到，你可以包装一个实现了 `IProducerConsumerCollection<T>` 的集合。同时，你也可以限制大小（参见 `boundedCapacity` 参数）。

在使用 `BlockingCollection<T>` 类时，你需要记住以下几点：

*   首先，实例化该类。你还可以指定底层集合及其大小。在接下来的演示中，我使用了以下代码行：`BlockingCollection<Car> cars = new(3);`，因此，在这种情况下，将实例化大小为 3 的 `ConcurrentQueue<Car>`。如果你想要一个并发包，你可以编写如下代码：`BlockingCollection<Car> cars = new(new ConcurrentBag<Car>(), 3);`。
*   要向底层集合添加（即生产）一个元素，你可以使用 `Add` 或 `TryAdd` 方法。在接下来的示例中，我使用了 `Add` 方法。此外，我调用了 `CompleteAdding` 方法来放置一个结束标记，之后就不能再向集合添加任何元素了。消费者可以监视 `IsCompleted` 属性，以了解此集合何时为空，或者是否不再接受添加操作。
*   类似地，要移除（即消费）一个元素，你可以使用 `Take` 或 `TryTake` 方法。然而，在消费项目时，我使用了 `GetConsumingEnumerable`，它帮助我在项目可用时进行消费。换句话说，如果没有元素可消费，你会阻塞任务，但当有元素可用时，你会恢复任务。

**BLOCKINGCOLLECTION<T>.ADD 与 BLOCKINGCOLLECTION<T>.TRYADD 对比**

[`​learn.​microsoft.​com/​en-us/​dotnet/​api/​system.​collections.​concurrent.​blockingcollecti​on-1.​add?​view=​net-8.​0`](https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent.blockingcollection-1.add%253Fview%253Dnet-8.0) 上的文档说明如下：

> *如果在初始化此 BlockingCollection<T> 实例时指定了有界容量，则调用 Add 可能会阻塞，直到有可用空间来存储所提供的项目。*

[`​learn.​microsoft.​com/​en-us/​dotnet/​api/​system.​collections.​concurrent.​blockingcollecti​on-1.​tryadd?​view=​net-8.​0`](https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent.blockingcollection-1.tryadd%253Fview%253Dnet-8.0) 上的文档说明如下：

> *尝试在指定的时间段内将指定的项目添加到 BlockingCollection<T>，同时观察取消令牌。*

你可以看到，`Add` 方法和 `TryAdd` 方法类似，区别在于后者可以使用超时参数。在 `Take` 和 `TryTake` 方法之间也可以观察到类似的区别。

现在，你应该能够毫无困难地理解以下程序，该程序生产 10 辆相同的汽车并并行消费它们。你可能会注意到，在这个程序中，生产率远高于消费率（生产最少需要 200 毫秒，而消费最少需要 500 毫秒）。

**注意要点**

`BlockingCollection<T>` 类内部还有一些更有趣的属性和方法。你也可以使用它们来管理不同的场景，例如取消和超时。在下面的程序中，我没有使用它们。但是，你可以在 [`​learn.​microsoft.​com/​en-us/​dotnet/​api/​system.​collections.​concurrent.​blockingcollecti​on-1.​-ctor?​view=​net-8.​0`](https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent.blockingcollection-1.-ctor%253Fview%253Dnet-8.0) 上了解其余这些构造。

#### 演示 8

以下是完整的程序（由于 `Car` 类没有变化，为避免重复，未显示）：

```
using static System.Console;
using System.Collections.Concurrent;
BlockingCollection cars = new(3);
var produceAndConsumeTask=Task.Run(ExerciseProducerConsumer);
produceAndConsumeTask.Wait();
WriteLine($"At present, the repository contains {cars.Count} car(s).");
void ExerciseProducerConsumer()
{
var producerTask = Task.Run(ProduceCars);
// 稍微提前激活生产者
Thread.Sleep(300);
var consumerTask = Task.Run(ConsumeCars);
try
{
Task.WaitAll(producerTask, consumerTask);
}
catch (Exception ex)
{
WriteLine(ex.ToString());
}
}
void ProduceCars()
{
Car car;
for(int i = 0;i<10;i++)
{
car = new($"{i}-Hyundai Creta", "Pearl");
cars.Add(car);
Thread.Sleep(200);
WriteLine($"Produced: {car}");
}
// 以下代码防止消费者的 foreach 循环挂起
cars.CompleteAdding();
WriteLine($"+++ Production completed. +++");
}
void ConsumeCars()
{
foreach (var car in cars.GetConsumingEnumerable())
{
WriteLine($"\tConsumed: {car}");
Thread.Sleep(500);
}
WriteLine($"--- Consumption completed. ---");
}
// Car 类没有变化。为避免重复，未显示。
```



#### 输出

运行此程序后的示例输出如下：

```
Produced: [0-Hyundai Creta, Pearl]
Consumed: [0-Hyundai Creta, Pearl]
Produced: [1-Hyundai Creta, Pearl]
Produced: [2-Hyundai Creta, Pearl]
Consumed: [1-Hyundai Creta, Pearl]
Produced: [3-Hyundai Creta, Pearl]
Produced: [4-Hyundai Creta, Pearl]
Consumed: [2-Hyundai Creta, Pearl]
Produced: [5-Hyundai Creta, Pearl]
Consumed: [3-Hyundai Creta, Pearl]
Produced: [6-Hyundai Creta, Pearl]
Consumed: [4-Hyundai Creta, Pearl]
Produced: [7-Hyundai Creta, Pearl]
Consumed: [5-Hyundai Creta, Pearl]
Produced: [8-Hyundai Creta, Pearl]
Consumed: [6-Hyundai Creta, Pearl]
Produced: [9-Hyundai Creta, Pearl]
+++ 生产完成。 +++
Consumed: [7-Hyundai Creta, Pearl]
Consumed: [8-Hyundai Creta, Pearl]
Consumed: [9-Hyundai Creta, Pearl]
--- 消费完成。 ---
目前，仓库中存有 0 辆汽车。
```

#### 分析

请注意，尽管生产速率远高于消费速率，但在消费开始之前，你永远不会看到超过三辆汽车被生产出来。**有界阻塞集合**在已有三个元素可供消费时，阻塞了生产者任务。

**作者注：** 如果生产速度非常快，在极少数情况下，你可能会看到在消费开始之前已经生产了超过三辆汽车。然而，在你看到“额外”的汽车被生产出来之前，消费其实已经开始了。理想情况下，在消费开始之前，你绝不应该看到更高数量的汽车（例如五辆、六辆或更多）。

### 微软的说明

由于 `BlockingCollection<T>` 实现了 `IDisposable` 接口，微软建议你在完成工作后释放该类型。要直接释放它，你可以在 `try/catch` 块内调用 `Dispose` 方法。你也可以通过语言构造 `using` 来间接释放该类型。但是，你应该记住 `Dispose` 方法不是线程安全的。为了使示例简短明了，我在这些程序中忽略了垃圾回收的概念。

### ConcurrentDictionary<TKey,TValue>

本节演示如何在程序中使用 `ConcurrentDictionary<TKey,TValue>` 类。它是一个线程安全的键/值对集合，多个线程可以同时对其进行操作。你已经知道，它的非并发等效类是 `Dictionary<TKey,TValue> Stack<T>`。

让我们创建一个包含拥有最多 FIFA 世界杯冠军头衔的国家的字典。以下代码创建了此类的一个实例：

```
var fifaWCTitles = new ConcurrentDictionary();
```

你将看到用于添加和删除元素的方法。但在此之前，我想提一下，你可以按如下方式为键索引赋值：

```
fifaWCTitles["Brazil"] = 5;
fifaWCTitles["Germany"] = 4;
fifaWCTitles["Argentina"] = 2; // 稍后将更新为 3
```

如果你调试代码，可以看到字典包含这三个元素。图 3-7 展示了一个示例。

![](img/617342_1_En_3_Fig7_HTML.jpg)

一张图表的截图列出了名称和值。它显示了 FIFA 世界杯冠军头衔的数据。FIFA W C 头衔数组包含 3 个条目。阿根廷有 2 个头衔，德国有 4 个头衔，巴西有 5 个头衔。这种结构化格式列出了每个列出国家的世界杯冠军次数。

图 3-7

字典包含三个元素。

要向字典添加元素，你也可以使用 `TryAdd` 方法。此方法尝试使用指定的键和值向字典添加一个元素。如果键已存在，此方法返回 `false`。目前，我们的字典没有键 `"Italy"`，因此，以下代码可以向字典添加一个项目：

```
fifaWCTitles.TryAdd("Italy", 4);
```

但是，由于阿根廷的记录已经添加，如果你编写如下代码：

```
fifaWCTitles.TryAdd("Argentina", 3); // 不会更新
```

它将不会更新阿根廷的值。

那么如何更新值呢？你可以尝试 `AddOrUpdate` 方法。以下代码使用了此方法，你可以在前两个参数中传递现有的键及其值，并将 lambda 表达式作为第三个参数传递：

```
fifaWCTitles.AddOrUpdate("Argentina", 2, (key, oldValue) => 3);
```

使用 Visual Studio 中的代码智能提示，你可以看到此 lambda 表达式用于根据键的现有值为现有键生成一个新值。

为了说明，如果你将上一行代码替换为以下代码段：

```
fifaWCTitles.AddOrUpdate(
"Argentina",
2,
(key, oldValue) =>
{
int newValue = 3;
WriteLine($"{key} 的旧值 {oldValue} 已更新为新值 {newValue}。");
return newValue;
}
);
```

执行此代码段，你可以看到以下输出：

```
Argentina 的旧值 2 已更新为新值 3。
```

让我们在调试模式下检查当前字典状态（见图 3-8）。

![](img/617342_1_En_3_Fig8_HTML.jpg)

一张图表的截图列出了 fifa W C 头衔，一个包含 4 个元素的数组。每个条目代表一个国家及其世界杯冠军头衔。阿根廷有 3 个头衔，意大利有 4 个，德国有 4 个，巴西有 5 个。它显示计数为 4，列出了国家及其各自的头衔。

图 3-8

字典包含四个元素，并且阿根廷的记录已更新

你可以看到字典现在包含四个元素，并且阿根廷的值已更新。

`GetOrAdd` 是另一个有用的方法。如果键不存在，使用此方法，你可以按如下方式向字典添加一个新元素：

```
fifaWCTitles.GetOrAdd("France", 2); // 成功
```

如果键存在，此方法返回该键的现有值；否则，它将返回该键的新值。因此，如果我需要检查返回值，我可以这样写：

```
int value=fifaWCTitles.GetOrAdd("France", 2); // 成功
WriteLine(value);
```

无论如何，你很容易理解，在添加了法国的详细信息之后，如果你现在编写以下代码：

```
fifaWCTitles.GetOrAdd("France", 3); // 不成功
```

它将不会更新记录。

好了，你已经了解了如何向并发字典添加元素或更新其中的元素。让我们也尝试一下删除操作。你猜对了！与 `TryAdd` 方法类似，还有一个 `TryRemove` 方法。`TryRemove` 方法尝试从字典中移除并返回具有指定键的值。在以下代码段中，我尝试删除法国和乌拉圭的记录：

```
TryRemovingCountryDetails("France");
TryRemovingCountryDetails("Uruguay");
void TryRemovingCountryDetails(string country)
{
var isRemoved = fifaWCTitles.TryRemove(country, out int removedValue);
if (isRemoved)
{
WriteLine($"{country} 及其 {removedValue} 个世界杯冠军头衔已被删除。");
}
else
{
WriteLine($"无法删除 {country} 的详细信息");
}
}
```

由于键 `"France"` 存在于我们的字典中，因此可以删除其记录。但是，字典中不包含关于键 `"Uruguay"` 的任何信息。因此，你将看到以下输出：

```
France 及其 2 个世界杯冠军头衔已被删除。
无法删除 Uruguay 的详细信息
```

注意

下载 `UnderstandingConcurrentDictionary` 项目以运行我迄今为止讨论的这些代码段。



#### 原子性和线程安全有保障吗？

对于更新（和写入）操作，并发字典使用细粒度锁定来确保线程安全。然而，文档对内置方法有如下说明（请参阅 [`​learn.​microsoft.​com/​en-us/​dotnet/​api/​system.​collections.​concurrent.​concurrentdictio​nary-2?​view=​net-8.​0`](https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent.concurrentdictionary-2%253Fview%253Dnet-8.0)）：

> *所有这些操作都是原子的，并且对于 `ConcurrentDictionary<TKey,TValue>` 类上的所有其他操作而言是线程安全的。唯一的例外是接受委托的方法，即 `AddOrUpdate` 和 `GetOrAdd`。对于字典的修改和写入操作，*

如果你继续向下滚动页面，还会看到以下警告信息：

> *`ConcurrentDictionary<TKey,TValue>` 的所有公共和受保护成员都是线程安全的，并且可以从多个线程同时使用。但是，通过 `ConcurrentDictionary<TKey,TValue>` 实现的某个接口（包括扩展方法）访问的成员，不保证是线程安全的，可能需要由调用方进行同步。*

在程序中使用并发字典时，请记住这些信息。

我想你现在对并发字典有了一些了解。既然你正在学习并行编程，那么让我们来练习一个在多线程环境中涉及多个任务的程序。

#### 演示 9

以下是完整的程序。（`Car` 类没有变化。为避免重复，此处未显示。）

```
using static System.Console;
using System.Collections.Concurrent;
ConcurrentDictionary cars = new();
var addBlackCarModelsTask = Task.Run(AddBlackCarModels);
var addNonBlackCarModelsTask = Task.Run(AddNonBlackCarModels);
Task.WaitAll(addBlackCarModelsTask, addNonBlackCarModelsTask);
WriteLine($"A total of {cars.Count} cars are added to the repository.");
WriteLine("\nTrying to remove one item at random now.");
int random = new Random().Next(1, 6);
var removeCarsTask = Task.Run(()=>RemoveOneCar(random));
removeCarsTask.Wait();
WriteLine($"\nA total of {cars.Count} cars are present in the repository now.");
WriteLine("\nHere is the current content of the dictionary:");
foreach (var car in cars)
{
WriteLine($"The key: {car.Key} has the value: {car.Value}");
}
void AddNonBlackCarModels()
{
Car car;
car = new("Hyundai Creta","Pearl");
WriteLine($"Adding: {car}");
cars.TryAdd(1,car.ToString());
Thread.Sleep(1000);
car = new("Maruti Suzuki Alto 800", "Red");
WriteLine($"Adding: {car}");
cars.TryAdd(2, car.ToString());
Thread.Sleep(1000);
car = new("Toyota Fortuner Avant", "Bronze");
WriteLine($"Adding: {car}");
cars.TryAdd(3, car.ToString());
Thread.Sleep(1000);
}
void AddBlackCarModels()
{
Car car;
car = new("Toyota Fortuner Attitude", "Black");
WriteLine($"Adding: {car}");
cars.TryAdd(4, car.ToString());
Thread.Sleep(1000);
car = new("Hyundai Creta Abyss", "Black");
WriteLine($"Adding: {car}");
cars.TryAdd(5, car.ToString());
Thread.Sleep(1000);
}
void RemoveOneCar(int key)
{
var isRemoved = cars.TryRemove(key, out string removedValue);
if (isRemoved)
{
WriteLine($"The key {key} with value: {removedValue} is deleted.");
}
else
{
WriteLine($"Could not remove the key: {key}");
}
}
// There is no change in the Car class. It is not shown to
// avoid the repetition.
```

#### 输出

以下是示例输出：

```
Adding: [Hyundai Creta, Pearl]
Adding: [Toyota Fortuner Attitude, Black]
Adding: [Hyundai Creta Abyss, Black]
Adding: [Maruti Suzuki Alto 800, Red]
Adding: [Toyota Fortuner Avant, Bronze]
A total of 5 cars are added to the repository.
Trying to remove one item at random now.
The key 4 with value: [Toyota Fortuner Attitude, Black] is deleted.
A total of 4 cars are present in the repository now.
Here is the current content of the dictionary:
The key: 1 has the value: [Hyundai Creta, Pearl]
The key: 2 has the value: [Maruti Suzuki Alto 800, Red]
The key: 3 has the value: [Toyota Fortuner Avant, Bronze]
The key: 5 has the value: [Hyundai Creta Abyss, Black]
```

#### 分析

你可以看到，一开始，两个不同的任务同时向字典中添加了五辆不同的汽车。随后，随机删除了其中一辆汽车（键为 4）。

#### 问答环节

**Q3.12 我应该总是优先使用并发集合而不是其对应的非并发集合吗？**

这取决于应用程序的需求。作为一般性指导，微软建议如下（请参阅 [`​learn.​microsoft.​com/​en-us/​dotnet/​standard/​collections/​thread-safe/​`](https://learn.microsoft.com/en-us/dotnet/standard/collections/thread-safe/)）：

> *编写新代码时，请使用并发集合类来让多个线程同时写入集合。如果你只是从共享集合中读取数据，那么可以使用 `System.Collections.Generic` 命名空间中的类。*

最后，为了使代码高效，你应该使用最能满足需求的方法。你可能还记得，并发集合有一些特殊的方法（例如 `TryPop` 方法），可以帮助你执行原子性的测试-操作，这在多线程环境中能为你带来好处。



## 练习

**E3.1** 你能预测以下代码的输出吗？

```
using static System.Console;
using System.Collections.Concurrent;
var colorBag = new ConcurrentDictionary();
colorBag.TryAdd(1, "Red");
colorBag.TryAdd(2, "Green");
string color=colorBag.GetOrAdd(2, "Blue");
WriteLine(color);
```

**E3.2** 你能预测以下代码的输出吗？

```
using static System.Console;
var resetEvent = new AutoResetEvent(true);
WriteLine("Two customers are approaching the mall.");
Task.Run(VisitMall);
Task.Run(VisitMall);
// Imposing some delay to mimic a real-world scenario
Thread.Sleep(2000);
WriteLine("Press any key to exit.");
ReadKey();
void VisitMall()
{
// Imposing a small delay to mimic a real-world scenario
Thread.Sleep(1000);
WriteLine($"The customer {Task.CurrentId} is waiting for
the entry pass.");
resetEvent.WaitOne();
WriteLine($"The customer {Task.CurrentId} enters the mall.");
}
```

**E3.3** 让我们对上一个程序（E3.2）进行如下修改（修改部分已在注释中显示）：

```
using static System.Console;
// For Exercise 3.2
// var resetEvent = new AutoResetEvent(true);
// For Exercise 3.3
var resetEvent = new AutoResetEvent(false);
// Invoking the set method twice in advance
resetEvent.Set();
resetEvent.Set();
// There is no other change in the remaining code
```

你可以看到主线程提前调用了两次 `Set` 方法。这会有助于立即释放两个即将到来的工作线程吗？

**E3.4** 你能预测以下代码的输出吗？

```
using static System.Console;
using System.Collections.Concurrent;
var stack = new ConcurrentStack();
for(int i=1;i 0)
{
foreach (int item in items)
{
Write($"{item}\t");
}
}
```

**E3.5** 假设一个组织想要填补其空缺职位。因此，它发布了一则广告，声称感兴趣的人可以通过填写在线表格来申请这些职位。但是，每位候选人需要向该组织的账户在线支付 5 美元。你明白很多人可以同时填写在线表格并支付所述金额。假设在某个特定时刻，有 1000 人尝试进行在线支付。结果，该组织的在线账户应该收到 5000 美元。你能编写一个程序来模拟这个场景并验证结果吗？

**E3.6** 演示 4 向你展示了一个单向信号传递的例子，其中工作线程等待主线程的信号。现在我希望你编写一个程序，使用 `AutoResetEvent` 处理双向信号传递。你可以考虑一个已知的场景：在计费过程中，任何客户都可以提出投诉。结果，计费过程暂停，直到问题解决。你能编写一个模拟此场景的程序吗？

**E3.7** 本章的演示 8 展示了如何使用阻塞集合。你能更新这个程序，使其也允许传递取消请求吗？

## 总结

本章从讨论同步开始。它将同步构造分为四类，并向你展示了每类中的示例，包括 `lock` 语句、`Interlocked` 类以及使用 `AutoResetEvent` 的信号传递。它还涵盖了各种程序段中的一些阻塞方法（这些也属于同步类别），例如 `Thread.Sleep` 和 `Task.Wait`。

然后，本章重点介绍了并发集合，并涵盖了重要的类型，例如 `ConcurrentStack<T>`、`ConcurrentQueue<T>`、`ConcurrentBag<T>`、`BlockingCollection<T>` 和 `ConcurrentDictionary<TKey,TValue>`。它还涵盖了 `IProducerConsumerCollection<T>` 接口，并讨论了生产者-消费者模式的可能实现。你可能会觉得本章有点冗长，但我真诚地相信这些讨论会对你大有帮助。

## 练习解答

以下是本章练习的示例解答集。

### E3.1

你将看到以下输出：

```
Green
```

**提示**：由于键 2 已经添加到字典中，你看到现有值为 `Green`，而不是 `Blue`。

### E3.2

此代码将只允许一位顾客进入商场。以下是示例输出：

```
Two customers are approaching the mall.
The customer 2 is waiting for the entry pass.
The customer 1 is waiting for the entry pass.
The customer 2 enters the mall.
Press any key to exit.
```

（**提示**：一位顾客被立即释放，因为 `AutoResetEvent` 已经处于信号状态。）

### E3.3

不会。以下是示例输出：

```
Two customers are approaching the mall.
The customer 2 is waiting for the entry pass.
The customer 1 is waiting for the entry pass.
The customer 2 enters the mall.
Press any key to exit.
```

（**提示**：无论你提前释放多少次信号，当线程出现时，只有一个线程会被立即释放。这个问题在问答环节中讨论过；请参见 Q3.7 的答案。）

### E3.4

你将看到以下异常：

```
Unhandled exception. System.ArgumentException: The sum of the startIndex and count arguments must be less than or equal to the collection's Count.
// Other details such as line numbers etc. are not shown
```

### E3.5

这是一个示例程序：

```
using static System.Console;
Account account = new();
var tasks = new List();
for(int i=0;i account.Credit(5))
);
}
Task.WaitAll([.. tasks]);
// Same as:
// Task.WaitAll(tasks.ToArray());
WriteLine($"The current balance is ${account.Balance}");
// The organization's account
class Account
{
private int _balance;
public int Balance
{
get { return _balance; }
set { _balance = value; }
}
public void Credit(int amount)
{
Interlocked.Add(ref _balance, amount);
}
// The following method is not used in this program
public void Debit(int amount)
{
Interlocked.Add(ref _balance, -amount);
}
}
```

此程序产生以下输出：

```
The current balance is $5000
```



### E3.6

以下是示例程序：

```
using static System.Console;
var billingEvent = new AutoResetEvent(false);
var complaintEventIfAny = new AutoResetEvent(false);
var billingTask = Task.Run(PrepareBill);
// 先让收银台开门。
Thread.Sleep(2000);
WriteLine("顾客拿起商品，走向收银台。");
// 增加一些延迟以模拟真实场景
Thread.Sleep(1000);
billingEvent.Set();
WriteLine("管理层等待是否有任何投诉。");
complaintEventIfAny.WaitOne();
WriteLine("管理层让顾客满意。");
billingTask.Wait();
// 本程序未考虑异常处理
void PrepareBill()
{
WriteLine("**收银台正在等待为顾客服务。**");
billingEvent.WaitOne();
WriteLine("**收银台开始工作...**");
int random = new Random().Next(1, 10);
if (random > 3)
{
WriteLine($"顾客投诉账单金额为 ${random}");
}
complaintEventIfAny.Set();
// 增加一个小延迟以模拟真实场景
Thread.Sleep(2000);
WriteLine("**账单已生成。**");
}
```

以下是顾客提出投诉时的示例输出：

```
**收银台正在等待为顾客服务。**
顾客拿起商品，走向收银台。
**收银台开始工作...**
管理层等待是否有任何投诉。
顾客投诉账单金额为 $9
管理层让顾客满意。
**账单已生成。**
```

以下是顾客未提出投诉时的更多示例输出：

```
**收银台正在等待为顾客服务。**
顾客拿起商品，走向收银台。
管理层等待是否有任何投诉。
**收银台开始工作...**
管理层让顾客满意。
**账单已生成。**
```

### E3.7

我希望你自己完成这个练习。

