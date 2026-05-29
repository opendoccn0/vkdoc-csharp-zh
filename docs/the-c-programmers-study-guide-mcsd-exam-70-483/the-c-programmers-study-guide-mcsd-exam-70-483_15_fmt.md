# 8. 多线程、异步与并行编程

在本章中，我们将学习如何通过以下方式提高应用程序中复杂且耗时操作的性能：

1.  使用线程
2.  使用任务
3.  使 UI 响应（`async` 和 `await`）
4.  使用并行编程

## 使用线程

线程控制着可执行程序的流程。默认情况下，一个程序只有一个线程，称为主线程。当控制权进入 `Main` 方法时，主线程启动；当 `Main` 方法返回时，主线程终止。

如果程序的执行由多个线程控制，则称为多线程应用程序。这样的程序可以提高应用程序的性能和响应时间。在 C# 中，`System.Threading` 命名空间用于在多线程应用程序中创建和管理线程。可以使用 `System.Threading.Thread` 类创建线程。线程只能对方法进行操作。例如，`MainThread` 需要一个 `Main` 方法来控制程序的流程。

在 C# 程序中，线程可以处于以下任一状态：

**表 8-1.** 线程的状态

| 状态 | 说明 |
| --- | --- |
| `Unstarted` | 线程已创建但尚未启动 |
| `Running` | 线程正在执行程序 |
| `WaitSleepJoin` | 线程因 `Wait`、`Sleep` 或 `Join` 方法而阻塞 |
| `Suspended` | 线程已挂起 |
| `Stopped` | 线程已停止，无论是正常结束还是被中止 |

`System.Threading.Thread` 类包含以下常用方法和属性，有助于管理线程。

**表 8-2.** `Thread` 类的常用方法和属性

| 方法和属性 | 说明 |
| --- | --- |
| `Start()` | 将线程状态更改为 `Running` |
| `Join()` | 等待被调用线程执行完毕后再执行调用线程 |
| `Sleep()` | 将线程挂起指定的毫秒数 |
| `Resume()` | 恢复已挂起线程的执行 |
| `Abort()` | 终止线程的执行 |
| `CurrentThread` | 返回当前线程的引用 |
| `IsAlive` | 如果线程尚未终止或中止，则返回 `true` |
| `IsBackground` | 获取或设置一个值，指示线程是否为后台线程 |
| `Name` | 获取或设置线程的名称 |
| `ThreadState` | 返回线程的当前状态 |

### 创建并启动线程

在 `MainThread` 内部，可以使用 `System.Threading` 命名空间中的 `Thread` 类来初始化一个线程。当调用 `Thread.Start()` 方法时，线程可以开始执行。

**语法**

*   `ThreadStart` 是一个委托；它表示在 `Thread` 上执行的方法。

```
Thread variableName = new Thread(new ThreadStart(voidMethod));
```

或者

*   我们也可以在不显式使用 `ThreadStart` 委托的情况下，将 `voidMethod` 引用到线程。

```
Thread variableName = new Thread(voidMethod);
```

**代码片段**

```
class Program
{
    static void MyThreadMethod()
    {
        Console.WriteLine("Hello From My Custom Thread");
        for (int i = 0; i < 10; i++)
        {
            Console.Write("{0} ", i);
        }
        Console.WriteLine();
        Console.WriteLine("Bye From My Custom Thread");
    }
    static void Main(string[] args)
    {
        //实例化一个线程
        Thread myThread = new Thread(new ThreadStart(MyThreadMethod));
        //开始执行线程
        myThread.Start();
        //这是 Main 方法的一部分
        Console.WriteLine("Hello From Main Thread");
    }
}
//输出
Hello From Main Thread
Hello From My Custom Thread
1 2 3 4 5 6 7 8 9
Bye From My Custom Thread
```

**清单 8-1.** 创建并启动一个线程

**说明**

（在清单 8-1 中）主线程初始化 `mythread` 并打印 "Hello From Main Thread"。当 `mythread` 被初始化时，`myThread.Start()` 将其状态更改为运行状态，然后执行 `MyThreadMethod()`。"Hello From Main Thread" 是 `MainThread` 的一部分，并首先显示在屏幕上，因为 `myThread` 在将其状态更改为运行状态时需要时间。

![A430224_1_En_8_Fig1_HTML.jpg](img/A430224_1_En_8_Fig1_HTML.jpg)

**图 8-1.** `MainThread` 和 `myThread` 的工作流程

### `Thread.Join()`

`Thread.Join()` 方法用于使调用线程保持等待状态，直到被调用线程停止或其执行终止。

`Thread.Join()` 将调用线程的状态更改为 `ThreadState.WaitSleepJoin`。此外，不能对不处于 `ThreadState.Unstarted` 状态的线程调用 `Thread.Join()`。

**代码片段**

```
static void MyThreadMethod()
{
    Console.WriteLine("Hello From My Custom Thread");
    for (int i = 0; i < 10; i++)
    {
        Console.Write("{0} ", i);
    }
    Console.WriteLine();
    Console.WriteLine("Bye From My Custom Thread");
}
static void Main(string[] args)
{
    //实例化一个线程
    Thread myThread = new Thread(new ThreadStart(MyThreadMethod));
    //开始执行线程
    myThread.Start();
    //等待 mythread 终止
    myThread.Join();
    //其余部分都是主线程的内容。
    Console.WriteLine("Hello From Main Thread");
}
//输出
Hello From My Custom Thread
1 2 3 4 5 6 7 8 9
Bye From My Custom Thread
Hello From Main Thread
```

**清单 8-2.** 使用 `Thread.Join()` 暂停主线程的执行

**说明**

（在清单 8-2 中）这次，由于 `mythread.Join()` 方法，`MainThread`（调用线程）将最后打印 "Hello From Main Thread"，因为 `mythread.Join()` 方法强制 `MainThread`（调用线程）等待，直到 `mythread` 终止。

![A430224_1_En_8_Fig2_HTML.jpg](img/A430224_1_En_8_Fig2_HTML.jpg)

**图 8-2.** `Join` 方法让 `MainThread` 等待，直到 `myThread` 完成

### 前台线程与后台线程

C# 中有两种线程，即前台线程和后台线程。默认情况下，C# 中所有线程都被初始化为前台线程。应用程序必须等待所有前台线程执行完毕后才能终止。

后台线程与前台线程几乎完全相同。唯一的区别在于，如果主线程执行完毕，而应用程序中只剩下后台线程，那么主线程将终止应用程序，而不会等待后台线程执行完成。

**代码片段**

### 清单 8-3. 创建并启动一个前台线程

```csharp
static void MyThreadMethod()
{
    Console.WriteLine("Hello From My Custom Thread");
    for (int i = 0; i < 10; i++)
    {
        Console.Write("{0} ", i);
    }
    Console.WriteLine();
    Console.WriteLine("Bye From My Custom Thread");
}
static void Main(string[] args)
{
    //实例化一个线程
    Thread myThread = new Thread(new ThreadStart(MyThreadMethod));
    //默认情况下 Isbackgrount 值始终为 false
    myThread.IsBackground = false;
    //启动线程的执行
    myThread.Start();
    //其余部分均属于主线程
    Console.WriteLine("Hello From Main Thread");
}
//输出
Hello From Main Thread
Hello From My Custom Thread
1 2 3 4 5 6 7 8 9
Bye From My Custom Thread
```

**解释**

（在清单 8-3 中）默认情况下，`Thread.IsBackground = false;`，这使得它成为一个前台线程。即使 `MainThread` 在打印 `Hello From Main Thread` 之后没有其他命令，它也不会终止，直到前台线程 `mythread` 执行完毕或终止。

![A430224_1_En_8_Fig3_HTML.jpg](img/A430224_1_En_8_Fig3_HTML.jpg)

图 8-3. 主线程必须等待前台线程终止后才能终止

### 清单 8-4. 创建并启动一个后台线程

```csharp
static void MyThreadMethod()
{
    Console.WriteLine("Hello From My Custom Thread");
    for (int i = 0; i < 10; i++)
    {
        Console.Write("{0} ", i);
    }
    Console.WriteLine();
    Console.WriteLine("Bye From My Custom Thread");
}
static void Main(string[] args)
{
    //实例化一个线程
    Thread myThread = new Thread(new ThreadStart(MyThreadMethod));
    //现在该线程变为后台线程
    myThread.IsBackground = true;
    //启动线程的执行
    myThread.Start();
    //其余部分均属于主线程
    Console.WriteLine("Hello From Main Thread");
}
//输出
Hello From Main Thread
```

**解释**

（在清单 8-4 中）`Mythread` 现在是一个后台线程，因为它的 `Background` 属性值被设置为 `true`，这意味着 `MainThread` 在执行完最后一条打印 `Hello From Main Thread` 的命令后会立即终止，而不会等待 `mythread` 执行完毕或终止。

![A430224_1_En_8_Fig4_HTML.jpg](img/A430224_1_En_8_Fig4_HTML.jpg)

图 8-4. 主线程不会等待后台线程

### 向线程传递参数化方法

如果我们希望在一个单独的线程上执行一个参数化方法，该怎么办？为此，我们需要在 `Thread` 的构造函数中使用一个 `ParameterizedThreadStart` 委托。它持有一个以对象作为输入的方法的引用。

#### 清单 8-5. 向线程方法传递参数

```csharp
static void MyThreadMethod(object number)
{
    int count = (int)number;
    Console.WriteLine("Hello From My Custom Thread");
    for (int i = 0; i < count; i++)
    {
        Console.Write("{0} ", i);
    }
    Console.WriteLine();
    Console.WriteLine("Bye From My Custom Thread");
}
static void Main(string[] args)
{
    //实例化一个线程
    Thread myThread = new Thread(
        new ParameterizedThreadStart(MyThreadMethod));
    //启动线程的执行
    myThread.Start(5);
    //其余部分均属于主线程
    Console.WriteLine("Hello From Main Thread");
}
//输出
Hello From Main Thread
Hello From My Custom Thread
1 2 3 4
Bye From My Custom Thread
```

**解释**

`ParameterizedThreadStart` 是一个委托；它持有一个在 `Thread` 构造函数内部的方法的引用，该方法接受一个对象作为输入。

`Mythread.Start(5)` 启动 `mythread` 的执行，并将值 `5` 作为对象输入传递给 `MyThreadMethod`。

### Thread.Sleep(毫秒)

它用于将当前线程的执行挂起指定的毫秒数。

#### 清单 8-6. 在指定时间段内阻塞线程的执行

```csharp
static void MyThreadMethod()
{
    Console.WriteLine("Start of MyThread");
    for (int i = 0; i < 5; i++)
    {
        //将线程挂起 100 毫秒
        Thread.Sleep(100);
        Console.Write("{0} ", i);
    }
    Console.WriteLine();
    Console.WriteLine("End of MyThread");
}
static void Main(string[] args)
{
    Console.WriteLine("Start of Main Thread");
    //实例化一个线程
    Thread myThread = new Thread(new ThreadStart(MyThreadMethod));
    //启动线程的执行
    myThread.Start();
    //主线程等待直到 mythread 终止
    myThread.Join();
    Console.WriteLine("Main Method");
    for (int i = 0; i < 5; i++)
    {
        //将线程挂起 100 毫秒
        Thread.Sleep(100);
        Console.Write("{0} ", i);
    }
    Console.WriteLine();
    Console.WriteLine("End of Main Thread");
}
//输出
Start of Main Thread
Start of MyThread
1 2 3 4
End of MyThread
Main Method
1 2 3 4
End of Main Thread
```

### ThreadPriority

`ThreadPriority` 定义了线程在执行时将获得多少 CPU 时间。创建线程时，最初会为其分配 `Normal` 优先级。可以为线程分配以下任一优先级：

表 8-3. 线程优先级枚举

| 优先级 | 说明 |
| --- | --- |
| `High` | 线程将优先于任何其他优先级的线程进行调度 |
| `AboveNormal` | 线程将优先于 `Normal` 优先级的线程进行调度 |
| `Normal` | 将优先于 `BelowNormal` 优先级的线程进行调度 |
| `BelowNormal` | 线程将优先于 `Lowest` 优先级的线程进行调度 |
| `Lowest` | 将在 `BelowNormal` 优先级的线程之后进行调度 |

# 线程优先级与线程池

## 线程优先级

```csharp
static bool stop = false;
static void Main()
{
    Thread thread1 = new Thread(new ThreadStart(myMethod));
    thread1.Name = "Thread 1";
    thread1.Priority = ThreadPriority.Lowest;
    Thread thread2 = new Thread(new ThreadStart(myMethod));
    thread2.Name = "Thread 2";
    thread2.Priority = ThreadPriority.Highest;
    Thread thread3 = new Thread(new ThreadStart(myMethod));
    thread3.Name = "Thread 3";
    thread3.Priority = ThreadPriority.BelowNormal;
    thread1.Start();
    thread2.Start();
    thread3.Start();
    Thread.Sleep(10000);
    stop = true;
}
private static void myMethod()
{
    //获取当前线程的名称
    string threadName = Thread.CurrentThread.Name.ToString();
    //获取当前线程的优先级
    string threadPriority = Thread.CurrentThread.Priority.ToString();
    uint count = 0;
    while(stop != true)
    {
        count++;
    }
    Console.WriteLine("{0,-11} with {1,11} priority " +
        "has a count = {2,13}", Thread.CurrentThread.Name,
        Thread.CurrentThread.Priority.ToString(),
        count);
}
//输出
Thread 3 with BelowNormal Priority has a count = 3990463114
Thread 2 with AboveNormal Priority has a count = 4151716090
Thread 1 with Normal Priority has a count = 4139585342
```

**清单 8-7. 设置线程优先级**

### 解释

上述示例（清单 8-7）展示了线程的 CPU 时间取决于其优先级。在该示例中，线程 2 的优先级高于其他线程，因此它通过使用更多的 CPU 时间增加了更多的计数值。而线程 3 的优先级最低，因此其计数值增加量少于其他线程。

## `ThreadStatic`

`ThreadStatic` 是一个应用于静态字段的特性，用于使该字段在每个线程中拥有唯一（本地）的值。

### 代码片段

```csharp
using System;
using System.Threading;
class Program
{
    [ThreadStatic]
    static int _count = 0;
    static void Main()
    {
        Thread threadA = new Thread(() =>
        {
            for (int i = 0; i < 10; i++)
            {
                Console.WriteLine("ThreadA _count = {0} ", _count++);
            }
        });
        Thread threadB = new Thread(() =>
        {
            for (int i = 0; i < 10; i++)
            {
                Console.WriteLine("ThreadB _count = {0} ", _count++);
            }
        });
        threadA.Start();
        threadB.Start();
    }
}
//Output
ThreadA _count = 0
ThreadA _count = 1
ThreadA _count = 2
ThreadA _count = 3
ThreadA _count = 4
ThreadA _count = 5
ThreadA _count = 6
ThreadA _count = 7
ThreadA _count = 8
ThreadA _count = 9
ThreadB _count = 0
ThreadB _count = 1
ThreadB _count = 2
ThreadB _count = 3
ThreadB _count = 4
ThreadB _count = 5
ThreadB _count = 6
ThreadB _count = 7
ThreadB _count = 8
ThreadB _count = 9
```

**清单 8-8. 使用 `ThreadStatic`**

### 解释

在上述代码片段（清单 8-8）中，两个线程都拥有各自独立的 `_count` 本地值。两个线程都将 `_count` 的值递增了 10 次。最终结果不是 19，因为每个线程递增的是其本地 `_count` 变量副本的值。

![A430224_1_En_8_Fig5_HTML.jpg](img/A430224_1_En_8_Fig5_HTML.jpg)

**图 8-5. 每个线程拥有自己的 `_count` 变量副本**

### 代码片段

```csharp
using System;
using System.Threading;
class Program
{
    static int _count = 0;
    static void Main()
    {
        Thread threadA = new Thread(() =>
        {
            for (int i = 0; i < 10; i++)
            {
                Console.WriteLine("ThreadA _count = {0} ", _count++);
            }
        });
        Thread threadB = new Thread(() =>
        {
            for (int i = 0; i < 10; i++)
            {
                Console.WriteLine("ThreadB _count = {0} ", _count++);
            }
        });
        threadA.Start();
        threadB.Start();
    }
}
//Output
ThreadA _count = 0
ThreadA _count = 1
ThreadA _count = 2
ThreadA _count = 3
ThreadA _count = 4
ThreadA _count = 5
ThreadA _count = 6
ThreadA _count = 7
ThreadA _count = 8
ThreadA _count = 9
ThreadB _count = 10
ThreadB _count = 11
ThreadB _count = 12
ThreadB _count = 13
ThreadB _count = 14
ThreadB _count = 15
ThreadB _count = 16
ThreadB _count = 17
ThreadB _count = 18
ThreadB _count = 19
```

**清单 8-9. 向多个线程共享公共资源**

### 解释

在上述代码片段（清单 8-9）中，`_count` 变量没有标记 `ThreadStatic` 特性，因此两个线程共享同一个 `_count` 变量。当一个线程递增 `_count` 的值时，会影响另一个线程所使用的 `_count` 变量的值。

![A430224_1_En_8_Fig6_HTML.jpg](img/A430224_1_En_8_Fig6_HTML.jpg)

**图 8-6. 每个线程共享一个公共的 `_count`**

## 线程池

实例化一个托管线程的成本高于重用空闲线程。在 .NET 中，线程池有助于重用空闲线程。线程池是由系统创建的一组后台线程，可在需要时用于执行任何任务。

当程序需要一个额外的线程时，使用线程池中可用的空闲线程效率更高，因为这可以节省创建线程的成本。并且，当一个线程完成执行后，它可以返回线程池，以便其他程序可以再次重用该线程。

.NET 通过 `ThreadPool` 类实现了自己的线程池定义。它有一个方法 `QueueUserWorkItem`，用于将线程池中可用线程的执行排入队列。

### 代码片段

```csharp
using System;
using System.Threading;
class Program
{
    static void Main()
    {
        // 将线程排入队列。
        ThreadPool.QueueUserWorkItem(new WaitCallback(ThreadProc));
        Console.WriteLine("Hello From Main Thread.");
        // 线程池使用后台线程，因此保持主线程忙碌很重要，
        // 否则程序会在后台线程完成执行之前终止。
        Console.ReadLine(); //等待回车
        Console.WriteLine("Hello Again from Main Thread.");
        // 使用 Lambda 将线程排入队列
        ThreadPool.QueueUserWorkItem((s) =>
        {
            //s = state
            //没有为 s 赋值
            //所以 s 为 null
            Console.WriteLine("Hi I'm another free thread from thread pool");
        });
        Console.ReadLine(); //等待回车
    }
    // 此线程过程执行任务。
    static void ThreadProc(Object stateInfo)
    {
        // 没有向 QueueUserWorkItem 传递状态对象，因此
        // stateInfo 为 null。
        Console.WriteLine("Hello from the thread pool.");
    }
}
//Output
Hello From Main Thread.
Hello from the thread pool.
Hello Again from Main Thread.
Hi I'm another free thread from thread pool.
```

**Listing 8-10.** 从 `ThreadPool` 重用线程

## 解释

*   `WaitCallback` 是一个委托，表示将由线程池线程执行的回调方法。它所表示的方法接受一个对象。

*   `ThreadPool.QueueUserWorkItem` 将一个可用的后台线程排入执行队列。

*   `Console.ReadLine` 使主线程保持等待状态，直到用户按下“回车”。

## 线程池的局限性

![A430224_1_En_8_Fig7_HTML.jpg](img/A430224_1_En_8_Fig7_HTML.jpg)

**图 8-7.** 线程池中线程的生命周期

*   很难判断线程池中的线程何时完成执行。

*   没有“Start”方法，因此我们无法判断线程池中的线程何时开始执行，因为它由系统管理。

*   它无法管理返回值的线程。

## 使用任务

`Task` 是任务并行库的重要组成部分。它是一个轻量级对象，用于异步管理工作单元。`Task` 不会创建新线程，而是高效地管理线程池中的线程。任务由 `TaskScheduler` 执行，它将任务排入线程队列。

与线程和线程池相比，`Task` 提供了以下强大功能：

1.  `Task` 允许你返回结果。

2.  它提供了更好的编程控制来运行和等待任务。

3.  它减少了多个线程之间的切换时间。

4.  它能够将多个任务链接在一起，并通过使用 `ContinueWith()` 依次执行每个任务。

5.  当一个任务从另一个任务启动时，它可以创建父子关系。

6.  `Task` 可以通过使用取消令牌来取消其执行。

7.  `Task` 使 CLR 免于创建更多线程的开销；相反，它隐式地使用线程池中的线程。

8.  通过使用 `async` 和 `await` 关键字，在任务中实现异步变得容易。

9.  `Task` 会等待所有提供的 `Task` 对象完成执行。

### 创建并运行任务

若要创建一个不返回值的任务，我们使用 `System.Threading.Tasks` 命名空间中的 `Task` 类。它包含一些有助于管理任务操作的重要方法和属性。

**表 8-4.** `Task` 类的常用方法和属性

| 方法和属性 | 说明 |
| --- | --- |
| `Run()` | 返回一个 `Task`，将工作排队以在 `ThreadPool` 上运行 |
| `Start()` | 启动一个 `Task` |
| `Wait()` | 等待指定任务完成其执行 |
| `WaitAll()` | 等待所有提供的任务对象完成执行 |
| `WaitAny()` | 等待任意提供的任务对象完成执行 |
| `ContinueWith()` | 创建一个一个接一个运行的任务链 |
| `Status` | 获取当前任务的状态 |
| `IsCanceled` | 获取一个布尔值，以确定任务是否已取消 |
| `IsCompleted` | 获取一个布尔值，以确定任务是否已完成 |
| `IsFaulted` | 获取 `Task` 是否因未处理的异常而完成 |
| `Factory` | 提供工厂方法来创建和配置 `Task` |

`Task` 是异步编程的重要组成部分，它在线程池线程上执行。通常，使用 lambda 表达式来指定 `Task` 必须执行的工作。

**语法**

*   `actionMethod` 是一个返回类型为 `void` 且不接受输入参数的方法；换句话说，`Task` 构造函数的参数中有一个 `Action` 委托。

*   `Task` 总共有 8 个重载构造函数，但我们通常使用第一个重载构造函数，其输入参数中包含一个 `Action` 委托。

```
Task mytask = new Task(actionMethod);
```

**代码片段**

```csharp
using System;
using System.Threading.Tasks;
class Program
{
    static void Main()
    {
        //初始化 mytask 并以 'myMethod()' 的形式
        //分配一个工作单元
        Task myTask = new Task(myMethod);
        myTask.Start();// 开始执行 mytask
        myTask.Wait(); //等待直到 mytask 完成其工作
        //这是 Main 方法的一部分
        Console.WriteLine("来自主线程的再见");
    }
    private static void myMethod()
    {
        Console.WriteLine("来自我的任务的问候");
        for (int i = 0; i < 10; i++)
        {
            Console.Write("{0} ", i);
        }
        Console.WriteLine();
        Console.WriteLine("来自我的任务的再见");
    }
}
//输出
来自我的任务的问候
1 2 3 4 5 6 7 8 9
来自我的任务的再见
来自主线程的再见
```

**清单 8-11.** 创建并启动一个任务

**说明**

我们知道 `Task` 在线程池的后台线程上执行。因此（在清单 8-11 中），编写 `Wait()` 方法很重要，否则一旦主线程完成其执行，程序就会关闭。

**代码片段**

```csharp
using System;
using System.Threading.Tasks;
class Program
{
    static void Main()
    {
        //初始化并启动 mytask，并以 lambda 表达式主体
        //的形式分配一个工作单元
        Task mytask = Task.Factory.StartNew(new Action(myMethod));
        mytask.Wait(); //等待直到 mytask 完成其工作
        //这是 Main 方法的一部分
        Console.WriteLine("来自主线程的问候");
    }
    static void myMethod()
    {
        Console.WriteLine("来自我的任务的问候");
        for (int i = 0; i < 10; i++)
        {
            Console.Write("{0} ", i);
        }
        Console.WriteLine();
        Console.WriteLine("来自我的任务的再见");
    }
}
//输出
来自我的任务的问候
1 2 3 4 5 6 7 8 9
来自我的任务的再见
来自主线程的问候
```

**清单 8-12.** 通过使用 `Task.Factory.StartNew` 重用任务

**说明**

（在清单 8-12 中）通过调用 `StartNew` 方法创建任务并立即启动它。在 .NET 4.0 中，最好使用 `Task.Factory.StartNew` 来创建和启动任务，因为它节省了性能开销，而 `Task(…).Start()` 在创建和启动任务时会消耗更多性能开销。

**代码片段**

```
using System;
using System.Threading.Tasks;
class Program
{
    static void Main()
    {
        //初始化并运行 mytask，并以 'myMethod()' 的形式
        //分配一个工作单元
        Task mytask = Task.Run(new Action(myMethod));
        mytask.Wait(); //等待直到 mytask 完成其工作
        //这是 Main 方法的一部分
        Console.WriteLine("来自主线程的问候");
    }
    private static void myMethod()
    {
        Console.WriteLine("来自我的任务的问候");
        for (int i = 0; i < 10; i++)
        {
            Console.Write("{0} ", i);
        }
        Console.WriteLine();
        Console.WriteLine("来自我的任务的再见");
    }
}
//输出
来自我的任务的问候
1 2 3 4 5 6 7 8 9
来自我的任务的再见
来自主线程的问候
清单 8-13.
通过使用 Task.Run 重用任务
```

**说明**

（在清单 8-13 中）`Task.Run()` 通过以方法（`myMethod`）的形式分配一个工作单元来返回并运行一个任务。在 .NET 4.5 中，最好使用 `Task.Run`，因为它比 `Task.Factory.StartNew` 更高效地管理 `Task`。

**代码片段**

```
using System;
using System.Threading.Tasks;
class Program
{
    static void Main()
    {
        //初始化并运行 mytask，并以 lambda 表达式主体
        //的形式分配一个工作单元
        Task myTask = Task.Run(()=>
        {
            Console.WriteLine("来自我的任务的问候");
            for (int i = 0; i < 10; i++)
            {
                Console.Write("{0} ", i);
            }
            Console.WriteLine();
            Console.WriteLine("来自我的任务的再见");
        });
        myTask.Wait(); //等待直到 mytask 完成其工作
        //这是 Main 方法的一部分
        Console.WriteLine("来自主线程的问候");
    }
}
//输出
来自我的任务的问候
1 2 3 4 5 6 7 8 9
来自我的任务的再见
来自主线程的问候
清单 8-14.
使用 Lambda 表达式来使用 Task.Run
```

**说明**

（在清单 8-14 中）使用 `()=>{}` lambda 表达式将一个匿名方法分配给 `Task.Run()`。然后 `myTask` 将在单独的任务上执行该匿名方法。

**注意**

最常见的是，使用 lambda 表达式在 `Task.Run` 中分配一个工作单元。

### 创建并运行 `Task<Result>`

`Task<Result>` 用于那些返回值的异步操作。`Task<Result>` 类位于 `System.Threading.Task` 命名空间中，并继承自 `Task` 类。

**语法**

- `funcMethod` 是一个返回类型为 `TResult` 且不接受输入参数的方法；换句话说，`Task` 构造函数的参数中有一个 `Func<TResult>` 委托。

```
Task mytask = new Task(funcMethod);
```

**代码片段**

```
using System;
using System.Threading;
using System.Threading.Tasks;
class Program
{
    static void Main()
    {
        Task myTask = new Task(myMethod);
        myTask.Start(); //启动 myTask
        Console.WriteLine("Hello from Main Thread");
        //等待主线程，直到 myTask 完成
        //并从 myTask 操作（myMethod）中返回值
        int i = myTask.Result;
        Console.WriteLine("myTask has a return value = {0}", i);
        Console.WriteLine("Bye From Main Thread");
    }
    static int myMethod()
    {
        Console.WriteLine("Hello from myTask");
        Thread.Sleep(1000);
        return 10;
    }
}//输出
Hello from Main Thread
Hello from myTask
myTask has a return value = 10
Bye From Main Thread
清单 8-15.
使用 Task 从方法中获取值
```

**解释**

- `Task<int>` 指示任务操作返回一个整数值。

- `myTask.Result` 是一个属性，当任务完成时返回一个值，并阻塞调用线程（此处为主线程）的执行，直到任务执行完毕。

**代码片段**

```
using System;
using System.Threading;
using System.Threading.Tasks;
class Program
{
    static void Main()
    {
        Task myTask = Task.Factory.StartNew(myMethod);
        Console.WriteLine("Hello from Main Thread");
        //等待主线程，直到 myTask 完成
        //并从 myTask 操作（myMethod）中返回值
        int i = myTask.Result;
        Console.WriteLine("myTask has a return value = {0}", i);
        Console.WriteLine("Bye From Main Thread");
    }
    static int myMethod()
    {
        Console.WriteLine("Hello from myTask");
        Thread.Sleep(1000);
        return 10;
    }
}
//输出
Hello from Main Thread
Hello from myTask
myTask has a return value = 10
Bye From Main Thread
清单 8-16.
使用 Task.Factory.StartNew 从 Task 方法返回值
```

**解释**

（在清单 8-16 中）创建一个 `Task<T>` 并通过调用 `StartNew` 方法立即启动它。在 .NET 4.0 中，更推荐使用 `Task<T>.Factory.StartNew` 来创建和启动任务，因为它节省了性能开销，而 `Task<T>(…).Start()` 在创建和启动任务时会消耗更多性能。

**代码片段**

```
using System;
using System.Threading;
using System.Threading.Tasks;
class Program
{
    static void Main()
    {
        Task myTask = Task.Run(new Func(myMethod));
        Console.WriteLine("Hello from Main Thread");
        //等待主线程，直到 myTask 完成
        //并从 myTask 操作（myMethod）中返回值
        int i = myTask.Result;
        Console.WriteLine("myTask has a return value = {0}", i);
        Console.WriteLine("Bye From Main Thread");
    }
    static int myMethod()
    {
        Console.WriteLine("Hello from myTask");
        Thread.Sleep(1000);
        return 10;
    }
}
//输出
Hello from Main Thread
Hello from myTask
myTask has a return value = 10
Bye From Main Thread
清单 8-17.
使用 Task.Run 从 Task 的方法返回值
```

**解释**

- `Task.Run<int>()` 接受一个 `Func<int>` 委托来引用一个返回整数值的方法。该方法由任务执行，并通过使用 `Result` 属性返回值。

### 使用 Lambda 表达式从 Task 的方法返回值

```
using System;
using System.Threading;
using System.Threading.Tasks;
class Program
{
    static void Main()
    {
        Task myTask = Task.Run(()=>
        {
            Console.WriteLine("Hello from myTask");
            Thread.Sleep(1000);
            return 10;
        });
        Console.WriteLine("Hello from Main Thread");
        //等待主线程，直到 myTask 完成
        //并从 myTask 操作中返回值
        int i = myTask.Result;
        Console.WriteLine("myTask has a return value = {0}", i);
        Console.WriteLine("Bye From Main Thread");
    }
}
//输出
Hello from Main Thread
Hello from myTask
myTask has a return value = 10
Bye From Main Thread
```

**解释**

（在清单 8-18 中）Lambda 表达式可用于为 `Task<int>` 定义工作单元。并且，在 Lambda 表达式内部，其返回值必须与 `Task<T>` 的类型匹配。

### 使用 var 和 Task.Run 配合 Lambda 表达式从 Task 的方法返回值

```
using System;
using System.Threading;
using System.Threading.Tasks;
class Program
{
    static void Main()
    {
        var myTask = Task.Run(()=>
        {
            Console.WriteLine("Hello from myTask");
            Thread.Sleep(1000);
            return 10;
        });
        Console.WriteLine("Hello from Main Thread");
        //等待主线程，直到 myTask 完成
        //并从 myTask 操作中返回值
        int i = myTask.Result;
        Console.WriteLine("myTask has a return value = {0}", i);
        Console.WriteLine("Bye From Main Thread");
    }
}
//输出
Hello from Main Thread
Hello from myTask
myTask has a return value = 10
Bye From Main Thread
```

**解释**

在上面的代码片段（清单 8-19）中，没有定义 `Task<int>`，而是使用了 `var` 关键字。`var` 关键字通过查看右侧编写的 `Task<T>` 的类型（此处为 `Task<int>`）来检测 `Task<T>` 的类型。

### 使用 var 和 Task.Run 配合 Lambda 表达式从 Task 的方法返回值

```
using System;
using System.Threading;
using System.Threading.Tasks;
class Program
{
    static void Main()
    {
        var myTask = Task.Run(()=>
        {
            Console.WriteLine("Hello from myTask");
            Thread.Sleep(1000);
            return 10;
        });
        Console.WriteLine("Hello from Main Thread");
        //等待主线程，直到 myTask 完成
        //并从 myTask 操作中返回值
        int i = myTask.Result;
        Console.WriteLine("myTask has a return value = {0}", i);
        Console.WriteLine("Bye From Main Thread");
    }
}
//输出
Hello from Main Thread
Hello from myTask
myTask has a return value = 10
Bye From Main Thread
```

**解释**

在上面的代码片段（清单 8-20）中，两侧都没有定义 `Task<int>`。而是使用了 `var` 关键字。`var` 关键字通过查看 Lambda 表达式的返回值来检测 `Task<T>` 的类型。

### 等待一个或多个任务

任务在线程池线程上异步运行。线程池包含后台线程，因此当任务运行时，主线程可能会在任务完成之前终止应用程序。为了同步主线程和异步任务的执行，我们使用 `Wait` 方法。

`Wait` 方法会阻塞调用线程的执行，直到指定任务执行完毕。

以下是重要的等待方法，有助于同步主线程与任务。

1. `Task.Wait()`

2. `Task.Wait(milliseconds)`

3. `Task.WaitAll()`

4. `Task.WaitAll(milliseconds)`

5. `Task.WaitAny`

#### `Task.Wait()`

要等待单个任务完成，可以调用其 `Task.Wait` 方法。它会阻塞调用线程，直到指定任务完成其执行。

```
using System;
using System.Threading;
using System.Threading.Tasks;
class Program
{
    static void Main()
    {
        Task myTask = Task.Run(() =>
        {
            Thread.Sleep(1000);
            Console.WriteLine("Task completed after 1 Sec");
        });
        Console.WriteLine("Hello From Main Thread");
        myTask.Wait();// 等待直到 myTask 完成
        Console.WriteLine("Bye From Main Thread");
    }
}
//输出
Hello From Main Thread
Task completed after 1 Sec
Bye From Main Thread
```

#### `Task.Wait(milliseconds)`

`Task.Wait(milliseconds)`方法会阻塞调用线程的执行，直到指定的任务完成或超时间隔到期。

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        Task myTask = Task.Run(() =>
        {
            //等待 2 秒
            Thread.Sleep(2000);
            Console.WriteLine("myTask 在 2 秒后完成");
        });

        Task myTask2 = Task.Run(() =>
        {
            //等待半秒
            Thread.Sleep(500);
            Console.WriteLine("myTask2 在半秒后完成");
        });

        myTask.Wait(1000); // 等待 1 秒
        Console.WriteLine("来自主线程的问候");

        myTask2.Wait(1000); // 等待 1 秒
        Console.WriteLine("再次来自主线程的问候");

        Console.WriteLine("来自主线程的再见");
    }
}
//输出
myTask2 在半秒后完成
来自主线程的问候
再次来自主线程的问候
来自主线程的再见
```

**说明：**

- `myTask.Wait(1000)`阻塞执行 1 秒；`myTask`未在给定时间内完成执行，因此`myTask`被终止。

- `myTask2.Wait(1000)`同样阻塞执行 1 秒，但`myTask2`在 1 秒内完成了执行。因此，一旦`myTask2`完成，主线程立即恢复执行。

#### `Task.WaitAll()`

`Task.WaitAll`方法会阻塞调用线程的执行，直到所有指定的任务完成执行。`WaitAll`是`Task`类的静态方法。

所有任务对象必须引用在单个数组中，`WaitAll`方法需要该数组来阻塞调用线程的执行，直到数组中指定的所有任务都完成。

代码示例：

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        Task tsk1 = Task.Run(() =>
        {
            Thread.Sleep(100);
            Console.WriteLine("tsk1 完成");
        });

        Task tsk2 = Task.Run(() =>
        {
            Thread.Sleep(500);
            Console.WriteLine("tsk2 完成");
        });

        Task tsk3 = Task.Run(() =>
        {
            Thread.Sleep(1000);
            Console.WriteLine("tsk3 完成");
        });

        //将所有任务的引用存储在一个 Task 数组中
        Task[] allTasks = { tsk1, tsk2, tsk3 };

        //等待所有任务完成
        Task.WaitAll(allTasks);

        Console.WriteLine("来自主线程的再见");
    }
}
//输出
tsk1 完成
tsk2 完成
tsk3 完成
来自主线程的再见
```

*Listing 8-23. 使用`Task.WaitAll`等待主线程，直到所有指定任务执行完毕*

#### `Task.WaitAll(task[], milliseconds)`

`Task.WaitAll(task[], milliseconds)`方法会阻塞调用线程的执行，直到所有指定的任务完成或超时间隔到期。

代码示例：

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        Task tsk1 = Task.Run(() =>
        {
            Thread.Sleep(500);
            Console.WriteLine("tsk1 完成");
        });

        Task tsk2 = Task.Run(() =>
        {
            Thread.Sleep(2000);
            Console.WriteLine("tsk2 完成");
        });

        Task tsk3 = Task.Run(() =>
        {
            Thread.Sleep(1000);
            Console.WriteLine("tsk3 完成");
        });

        //将所有任务的引用存储在一个 Task 数组中
        Task[] allTasks = { tsk1, tsk2, tsk3 };

        //等待所有任务完成
        Task.WaitAll(allTasks, 1200);

        Console.WriteLine("来自主线程的再见");
    }
}
//输出
tsk1 完成
tsk3 完成
来自主线程的再见
```

*Listing 8-24. 使用`Task.WaitAll(task[], millisec)`让主线程等待指定时间，直到所有指定任务执行*

#### `Task.WaitAny()`

`Task.WaitAny`是`Task`类的静态方法。它会阻塞调用线程的执行，直到任务集合中的任意第一个任务完成执行。

代码示例：

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        Task tsk1 = Task.Run(() =>
        {
            Thread.Sleep(1000);
            Console.WriteLine("tsk1 完成");
        });

        Task tsk2 = Task.Run(() =>
        {
            Thread.Sleep(500);
            Console.WriteLine("tsk2 完成");
        });

        Task tsk3 = Task.Run(() =>
        {
            Thread.Sleep(2000);
            Console.WriteLine("tsk3 完成");
        });

        //将所有任务的引用存储在一个 Task 数组中
        Task[] allTasks = { tsk1, tsk2, tsk3 };

        //等待所有任务完成
        Task.WaitAny(allTasks);

        Console.WriteLine("来自主线程的再见");
    }
}
//输出
tsk2 完成
来自主线程的再见
```

*Listing 8-25. 使用`Task.WaitAny`等待主线程，直到任意第一个线程完成执行*

#### `Task.WaitAny(task[], milliseconds)`

`Task.WaitAny(task[], milliseconds)`方法会阻塞调用线程的执行，直到任务集合中的任意第一个任务完成或超时间隔到期。

代码示例：

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        Task tsk1 = Task.Run(() =>
        {
            Thread.Sleep(500);
            Console.WriteLine("tsk1 完成");
        });

        Task tsk2 = Task.Run(() =>
        {
            Thread.Sleep(2000);
            Console.WriteLine("tsk2 完成");
        });

        Task tsk3 = Task.Run(() =>
        {
            Thread.Sleep(1000);
            Console.WriteLine("tsk3 完成");
        });

        //将所有任务的引用存储在一个 Task 数组中
        Task[] allTasks = { tsk1, tsk2, tsk3 };

        //等待所有任务完成
        Task.WaitAny(allTasks, 1200);

        Console.WriteLine("来自主线程的再见");
    }
}
//输出
tsk1 完成
来自主线程的再见
```

*Listing 8-26. 使用`Task.WaitAny(task[], sec)`让主线程等待指定时间*

### 使用延续任务链式连接多个任务

`Task.ContinueWith`方法用于创建多个任务的链。链中的每个后续任务只有在当前任务成功完成、因未处理的异常而失败或因取消而提前退出时，才会被调度执行。

代码示例：

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        Task tsk1 = Task.Run(() =>
        {
            Thread.Sleep(100);
            Console.WriteLine("tsk1");
        });

        //一旦 tsk1 完成，立即运行 tsk2
        Task tsk2 = tsk1.ContinueWith((t) =>
        {
            Thread.Sleep(500);
            Console.WriteLine("tsk2");
        });

        tsk2.Wait();
    }
}
//输出
tsk1
tsk2
```

*Listing 8-27. 使用`Task.ContinueWith`将一个任务链接到另一个任务之后*

**说明：**

- `tsk1.ContinueWith((t)=>{..});`在`tsk1`完成执行后执行并返回一个新任务。这里`ContinueWith`方法的输入参数中的`t`是`tsk1`的引用。这个`t`可以在 lambda 表达式的主体中使用。例如，如果`tsk1`返回一个值，通过使用`t`，该返回值可以在 lambda 表达式的主体中使用。

- `tsk2.Wait();`将等待`tsk2`完成其执行，而`tsk2`的执行将在`tsk1`完成执行时开始。因此，`tsk2.Wait()`将等待所有与其链接的任务。

### 使用`Task<TResult>`与延续任务

`Task<TResult>`是一个返回`TResult`类型值的任务。`Task<TResult>`可以与延续任务一起使用。这样的`Task<TResult>`会返回一个值，以便链中的新任务可以使用它。

代码示例：

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

class Program
{
    static void Main()
    {
        Task tsk1 = Task.Run(() =>
        {
            Thread.Sleep(100);
            return "Ali";
        });

        //一旦 tsk1 完成，立即运行 tsk2
        Task tsk2 = tsk1.ContinueWith((t) =>
        {
            //等待 tsk1 并返回其值
            string name = t.Result;
            Console.WriteLine("我的名字是: {0}", name);
        });

        tsk2.Wait();
    }
}
//输出
我的名字是: Ali
```

*Listing 8-28. 通过使用`Task.Result`，在第二个任务的主体中返回第一个任务的结果*

**说明：**

- `t.Result;`等待`tsk1`完成执行并从中返回值。

### `TaskContinuationOption`

`TaskContinuationOption` 是一个枚举，用于指定 `ContinueWith` 链中的任务何时执行。以下是 `TaskContinuationOption` 最常用的一些枚举值：

- `OnlyOnFaulted` 指定仅当前置任务引发了未处理的异常时，才应计划延续任务。

- `NotOnFaulted` 指定如果前置任务未引发未处理的异常，则应计划延续任务。

- `OnlyOnCanceled` 指定仅当前置任务被取消时，才应计划延续任务。如果任务的 `Task.Status` 属性在完成时为 `TaskStatus.Canceled`，则该任务被取消。

- `NotOnCanceled` 指定如果前置任务未被取消，则应计划延续任务。

- `OnlyOnRanToCompletion` 指定如果前置任务成功运行完成，则应计划延续任务。

- `NotOnRanToCompletion` 指定如果前置任务未成功运行完成，则应计划延续任务。

**代码片段**

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
class Program
{
    static void Main()
    {
        Task tsk1 = Task.Run(() =>
        {
            throw new Exception();
            Console.WriteLine("tsk1 ran");
            Thread.Sleep(100);
            return "Ali";
        });
        Task tsk2 = tsk1.ContinueWith((t) =>
        {
            Console.WriteLine("tsk2 ran when tsk1 threw an exception");
        }, TaskContinuationOptions.OnlyOnFaulted);
        tsk2.Wait();
    }
}
//输出
tsk2 ran when tsk1 throws an exception
```

*清单 8-29. 使用`TaskContinuationOption`仅在满足某些条件时运行链式任务*

**解释**

在（清单 8-29）中，`tsk1.ContinueWith` 方法的第二个参数（`TaskContinuationOptions`）被指定为 `OnlyOnFaulted`，这意味着，仅当 `tsk1` 引发了未处理的异常时，`tsk2` 才能运行，否则将跳过 `tsk2` 的执行。

类似地，我们可以使用其他枚举值指定 `TaskContinuationOptions`，例如 `OnlyOnCanceled`、`NotOnFaulted` 等。

返回的 `Task` 将不会计划执行，直到当前任务完成。如果通过 `continuationOptions` 参数指定的延续条件未满足，则延续任务将被取消，而不是被计划执行。

关于延续任务何时被计划以及其行为的选项：

### 嵌套任务

嵌套任务只是一个在另一个任务的用户委托中创建的 `Task` 实例。子任务是使用 `AttachedToParent` 选项创建的嵌套任务。一个任务可以创建任意数量的子任务和/或嵌套任务，仅受系统资源限制。以下示例显示了一个创建简单嵌套任务的父任务。

#### 分离子任务

默认情况下，每个嵌套任务都是一个分离子任务。它独立于其父任务运行。

**代码片段**

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
class Program
{
    static void Main()
    {
        Task outer = Task.Run(() =>
        {
            Console.WriteLine("Hi I'm outer task ");
            Task inner = Task.Run(() =>
            {
                Console.WriteLine("Hi I'm inner task");
                Thread.Sleep(2000);
                Console.WriteLine("By from inner task");
            });
            Thread.Sleep(500);
            Console.WriteLine("By from outer task");
        });
        outer.Wait();
    }
}
//输出
Hi I'm outer task
HI I'm inner task
By from outer task
```

*清单 8-30. 创建嵌套任务*

**解释**

（清单 8-30）我们可以根据需要创建任意数量的内部任务。但是内部和外部任务将彼此独立运行。当外部任务完成其执行时，它将退出并与主线程同步。

#### 附加到父任务的子任务

嵌套子任务可以通过使用 `AttachedToParent` 选项附加到其父任务。父任务在其所有附加的子任务完成执行之前，不能终止其执行。

**代码片段**

```
using System;
using System.Threading;
using System.Threading.Tasks;
class Program
{
    static void Main()
    {
        Task outer = new Task(() =>
        {
            Console.WriteLine("Hi I'm outer task ");
            //AttachedToParent 仅适用于 new Task()
            Task inner = new Task(() =>
            {
                Console.WriteLine("HI I'm inner task");
                Thread.Sleep(2000);
                Console.WriteLine("By from inner task");
            }, TaskCreationOptions.AttachedToParent);
            inner.Start();
            Thread.Sleep(500);
            Console.WriteLine("By from outer task");
        });
        outer.Start();
        outer.Wait();
    }
}
//输出
Hi I'm outer task
Hi I'm inner task
By from outer task
By from inner task
```

清单 8-31. 使用 `AttachedToParent` 创建嵌套子任务

**解释**

（在清单 8-31）在创建依赖于其父任务的子任务时，不要使用 `Task.Run()` 这一点很重要。在上面的代码片段中，创建了一个新的嵌套任务，并通过使用 `AttachedToParent` 属性作为 `new Task()` 的第二个参数将其附加到其父任务。

### 多线程中的变量同步

在多线程环境中，同一个变量可能被两个或多个线程访问。如果对共享变量执行的操作是原子操作或线程安全的，则会产生准确的结果。如果操作是非原子操作或非线程安全的，则会产生不准确的结果。

在原子操作中，一次只有一个线程可以执行单个语句并产生准确的结果；而在非原子操作中，多个线程同时访问和操作共享变量的值，这会产生不准确的结果（例如，如果一个线程正在读取值，而另一个线程同时正在修改它）。

**代码片段**

```csharp
static void Main()
{
    int num = 0;
    int length = 500000;
    //在线程池的单独线程上运行
    Task tsk = Task.Run(() =>
    {
        for (int i = 0; i < length; i++)
        {
            num = num + 1;
        }
    });
    //在主线程上运行
    for (int i = 0; i < length; i++)
    {
        num = num - 1;
    }
    tsk.Wait();
    Console.WriteLine(num);
}
//输出
```

清单 8-32. 多个线程访问同一资源“变量”

**解释**

上面的代码片段（清单 8-32）给出了不准确的结果，因为两个线程同时访问和操作 `num` 的值。语句 `num = num + 1;` 实际上是多个语句的组合；它首先读取 `num` 的当前值，将其当前值加 1，然后将其赋值给 `num`。

想象一下，如果主线程读取了 `num = 6` 的值，但另一个线程读取了 `num = 3` 的值。当主线程递减 `num` 的值时，它变为 5。但另一个线程已经读取了 `num = 3` 的值；当它递增时，`num` 的值变为 4，这完全是错误的，因为另一个线程必须获取 `num` 的最新值，然后递增它，结果应该是 6。（如果在你的机器上运行此程序，输出可能会不同，因为它取决于 CPU 的执行周期。）

#### 处理多线程中的变量同步

以下是在多线程环境中处理同步变量的三种常见方法。

1. `Lock`

2. `Monitor`

3. `Interlock`

### `lock(object)`

`lock` 是一个 C# 关键字；它可以防止一个线程执行另一个线程正在执行的同一代码块。这样的代码块被称为锁定代码。因此，如果一个线程试图进入一个被锁定的代码，它将等待直到该对象被释放。`lock` 关键字在代码块开始时调用 `Enter`，在代码块结束时调用 `Exit`。

最佳实践是使用 `lock` 关键字配合一个私有对象，或者配合一个私有静态对象变量来保护所有实例共享的数据。

**代码片段**

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
class Program
{
}
//Output
```

清单 8-33. 使用 `lock` 使共享资源线程安全

**解释**

*   `lock(thislock){…}` 将阻止其他线程操作共享内存，即 `n`。当控制权离开该代码块时，共享内存便可供任何线程使用。

*   `thislock` 是在多个线程中使用的同一个变量，用于通知其他线程是否已有人使用它来锁定一个代码块。

*   因此，共享内存变得线程安全，程序会给出准确的结果。

### `Monitor`

`Monitor` 类同样确保没有其他线程能够执行同一段代码或访问同一块共享内存，直到该代码或内存被其锁持有者释放。

**代码片段**

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
class Program
{
    //This object is use to lock a block
    private static object thislock = new object();
    static void Main()
    {
        int num = 0;
        int length = 500000;
        //Run on separate thread of threadpool
        Task tsk = Task.Run(() =>
        {
            for (int i = 0; i < length; i++)
            {
                //lock the block of code
                Monitor.Enter(thislock);
                num = num + 1;
                //unlock the locked code
                Monitor.Exit(thislock);
            }
        });
        //Run on Main Thread
        for (int i = 0; i < length; i++)
        {
            //lock the block of code
            Monitor.Enter(thislock);
            num = num - 1;
            //unlock the locked code
            Monitor.Exit(thislock);
        }
        tsk.Wait();
        Console.WriteLine(num);
    }
}
//Output
```

清单 8-34. 使用 `Monitor.Enter` 使共享资源线程安全

**解释**

*   `Monitor.Enter` 或 `Monitor.TryEnter` 方法用于锁定一个代码块，阻止其他线程执行它。

*   `Monitor.Exit` 方法用于解锁被锁定的代码，允许其他线程执行它。

### `Interlocked`

`Interlocked` 类用于同步多个线程对共享内存对象的访问。

`Interlocked` 类提供了以下对共享内存的有用操作：

1.  `Increment` 和 `Decrement` 方法，用于递增或递减一个变量的值。

2.  `Add` 和 `Read` 方法，用于以原子操作的方式将一个整数值添加到一个变量，或读取一个 64 位整数值。

3.  `Exchange` 和 `CompareExchange` 方法，用于执行原子交换，通过返回一个值并用新值替换它，或者根据比较结果来决定是否交换。

**代码片段**

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
class Program
{
    static void Main()
    {
        int num = 0;
        int length = 500000;
        //Run on separate thread of threadpool
        Task tsk = Task.Run(() =>
        {
            for (int i = 0; i < length; i++)
            {
                Interlocked.Increment(ref num);
            }
        });
        //Run on Main Thread
        for (int i = 0; i < length; i++)
        {
            Interlocked.Decrement(ref num);
        }
        tsk.Wait();
        Console.WriteLine(num);
    }
}
//Output
```

清单 8-35. 使用 `Interlocked` 使共享资源线程安全

**解释**

*   `Interlocked.Increment` 接收一个共享内存的引用，即 `num`，并通过线程安全的方式将其递增。

*   `Interlocked.Decrement` 接收一个共享内存的引用，即 `num`，并通过线程安全的方式将其递减。

### 死锁

在多线程环境中，可能会发生死锁；它会冻结应用程序，因为两个或多个活动在互相等待对方完成。通常，当一个共享资源被一个线程锁定，而另一个线程正在等待访问它时，就会发生死锁。

代码片段

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
class Program
{
//used as lock objects
private static object thislockA = new object();
private static object thislockB = new object();
static void Main()
{
Task tsk1 = Task.Run(() =>
{
lock(thislockA)
{
Console.WriteLine("thislockA of tsk1");
lock(thislockB)
{
Console.WriteLine("thislockB of tsk2");
Thread.Sleep(100);
}
}
});
Task tsk2 = Task.Run(() =>
{
lock (thislockB)
{
Console.WriteLine("thislockB of tsk2");
lock (thislockA)
{
Console.WriteLine("thislockA of tsk2");
Thread.Sleep(100);
}
}
});
Task[] allTasks = { tsk1, tsk2 };
Task.WaitAll(allTasks); // Wait for all tasks
Console.WriteLine("Program executed succussfully");
}
}
//Output
thislockA of tsk1
thislockB of tsk2
/* Application Freezed */
Listing 8-36.
Create a dead lock
```

解释

以下是应用程序被冻结的过程：

1.  `Tsk1` 获取锁 `thislockA`。

2.  `Tsk2` 获取锁 `thislockB`。

3.  `Tsk1` 尝试获取锁 `thislockB`，但它已被 `Tsk2` 持有，因此 `Tsk1` 阻塞，直到 `thislockB` 被释放。

4.  `Tsk2` 尝试获取锁 `thislockA`，但它已被 `Tsk1` 持有，因此 `Tsk2` 阻塞，直到 `thislockA` 被释放。

此时，两个线程都被阻塞，永远不会被唤醒。因此，应用程序被冻结。

为了防止应用程序冻结，谨慎使用 `lock` 语句非常重要；否则，你将自食其果。

### `CancellationToken`

`CancellationToken` 向操作（如线程、线程池工作项或任务对象）传播取消通知。

当请求代码调用 `CancellationTokenSource.Cancel` 方法时，取消操作发生，然后用户委托终止该操作。然而，一个操作可以通过以下方式终止：

1.  简单地从委托中返回；

2.  调用 `CancellationTokenSource.Cancel` 方法。

以下是实现取消模型的一般步骤：

1.  实例化一个 `CancellationTokenSource`。

2.  从 `CancellationTokenSource.Token` 属性获取一个 `CancellationToken`。

3.  将 `CancellationToken` 传递给每个监听取消的任务或线程。

4.  为每个任务或线程提供响应取消的机制。

5.  调用 `CancellationTokenSource.Cancel` 方法来提供取消通知。

代码片段

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
class Program
{
static void Main()
{
//1 - Instantiate a cancellation token source
CancellationTokenSource source = new CancellationTokenSource();
//2 - Get token from CancellationTokenSource.Token property
CancellationToken token = source.Token;
//3 - Pass token to Task
Task tsk = Task.Run(()=>
{
Console.WriteLine("Hello from tsk");
while(true)
{
Thread.Sleep(1000);
Console.WriteLine("*");
if(token.IsCancellationRequested == true)
{
Console.WriteLine("Bye from tsk");
return;
}
}
}, token);
Console.WriteLine("Hello from main thread");
//Wait
Thread.Sleep(4000);
//4 - notify for cancellation
source.Cancel(); //IsCancellationRequested = true;
//Wait
Thread.Sleep(1000);
Console.WriteLine("Bye from main thread");
}
}
//Output
Hello from main thread
Hello from tsk
*
*
*
*
Bye from tsk
Bye from main thread
Listing 8-37.
Request a thread to cancel its execution
```

解释

*   `Task.Run()` 将继续其操作，直到 `IsCancellationRequested` 变为 `true`。

*   当主线程在 4 秒后调用 `source.Cancel()` 方法时，`IsCancellationRequested` 变为 `true`。

## 使 UI 响应式

在任何 .NET GUI 应用程序（Windows Form、WPF、ASP.NET 等）中，当事件处理期间执行复杂且耗时的操作时，用户界面（UI）会变得无响应。

UI（用户界面）线程负责管理 UI 控件（按钮、文本框等）的生命周期，通常用于处理用户输入并响应用户事件。

在深入探讨该主题之前，我们必须完成以下步骤：

![A430224_1_En_8_Fig8_HTML.jpg](img/A430224_1_En_8_Fig8_HTML.jpg)

图 8-8. 将按钮和标签拖到空白的 Windows 窗体应用上

1. 创建一个空的 C# Windows 窗体项目。（你可以创建任何 GUI 应用，例如 WPF、ASP.NET 等。）

2. 从工具箱中，将一个按钮和一个标签拖到主窗体上。

3. 双击按钮以生成点击事件的代码。

在按钮点击事件中，我们通过使用 `Thread.Sleep` 方法模拟了一个耗时操作。

```csharp
private void button1_Click(object sender, EventArgs e)
{
//等待 5 秒
Thread.Sleep(5000);
label1.Text = "Hello World";
}
```

清单 8-38. 在 UI 线程中执行耗时操作

当我们运行上述代码并点击 `button1` 时，应用程序会挂起。在 UI 线程忙于执行耗时命令期间，它无法响应任何其他用户命令，例如拖动应用程序窗口、点击关闭按钮等。

### 如何使用 Async 和 Await 使 UI 响应式

在 .NET Framework 4.5 中，引入了 `async` 和 `await` 关键字。它们使异步编程变得更加简单，并提供了一种更简单的方法来使 UI 响应式。

为了使 UI 响应式，关键是不在 UI 线程上执行复杂且耗时的操作。相反，这些耗时操作必须在由 `async` 和 `await` 关键字控制的单独任务上运行。这样做，UI 线程将变得空闲，并能够响应用户的任何输入。

异步执行任何方法都需要以下步骤：

1. 事件方法的返回类型不变。但普通方法的返回类型必须改为 `Task<return_type>`。

2. 必须在任何方法的 `return_type`/`Task<return_type>` 之前使用 `async` 关键字。

### 异步执行点击事件

找出哪些命令耗时较长很重要。将这些命令放在一个返回类型为 `Task`/`Task<int>` 的单独方法中。

接下来，在其签名上使用 `async` 关键字，并在调用类型为 `Task` 的方法之前编写 `await` 关键字。

语法

```
private async void button1_Click(object sender, EventArgs e)
{
    await DoComplicatedTaskAsync();
}
```

代码片段

```
private async void button1_Click(object sender, EventArgs e)
{
    label1.Text = "Hello World";
    await DoComplicatedTaskAsync();
    label1.Text = "Bye World";
}
private Task DoComplicatedTaskAsync()
{
    Task task = Task.Run(() =>
    {
        Thread.Sleep(5000);
    });
    return task;
}
```

清单 8-39. 在事件方法上使用 `async` 和 `await`

解释

（清单 8-39）UI 线程将在标签上显示“Hello World”，并等待 `DoComplicatedTaskAsync()` 执行完毕。在此期间，UI 线程保持对任何用户输入的响应。一旦 `DoComplicatedTaskAsync()` 完成，UI 线程将在标签上显示“Bye World”。

`DoComplicatedTaskAsync()` 是一个返回任务的方法，该任务运行一个耗时操作。按照惯例，异步方法的名称以“Async”后缀结尾。

`async` 用于将方法限定为异步方法。

`await` 类似于 `Wait` 方法，但它不会挂起 UI 线程，并且如果 `Task` 有任何要返回的值，它可以返回一个值。需要注意的是，`await` 关键字不能在未标记 `async` 关键字的方法中工作。

![A430224_1_En_8_Fig9_HTML.jpg](img/A430224_1_En_8_Fig9_HTML.jpg)

图 8-9. 异步方法的工作流程

### 异步执行普通方法

在任何普通方法中，找出哪些操作是耗时的并在单独的任务上执行它们很重要。

代码片段

```
private async void button1_Click(object sender, EventArgs e)
{
    label1.Text = "Hello World";
    await normal_methodAsync();
    label1.Text = "Bye World";
}
private async Task normal_methodAsync()
{
    await DoComplicatedTaskAsync();
}
private Task DoComplicatedTaskAsync()
{
    Task task = Task.Run(() =>
    {
        Thread.Sleep(3000);
    });
    return task;
}
```

清单 8-40. 在普通方法上使用 `async` 和 `await`

解释

（清单 8-39）UI 线程将在 `label1` 上显示“Hello World”，并等待 `normal_methodAsync()` 执行完毕。在此期间，UI 线程保持对任何用户输入的响应。`normal_methodAsync` 是一个异步方法；它在单独的任务上执行 `DoComplicatedTaskAsync` 并等待其完成。一旦它完成执行，`normal_methodAsync` 将返回到调用它的点击事件。然后 UI 线程在 `label1` 上显示“Bye World”。

重要提示

`normal_methodAsync()` 不返回任何值；使用 `Task` 作为返回类型。当 `async` 与普通方法一起使用时，不能使用 `void` 作为返回类型；我们将改用 `Task`。

`DoComplicatedTaskAsync()` 方法使用 `Task` 作为其返回类型。因此，在其主体中，该方法必须返回一个类型为 `Task` 的对象。

`normal_methodAsync` 和 `DoComplicatedTaskAsync` 两个方法的返回类型都是 `Task`。但在它们的主体中，只有 `DoComplicatedTaskAsync` 方法返回一个类型为 `Task` 的对象，因为其签名未标记 `async` 关键字。

### 使用 Await 从 Task<T> 获取值

`Await` 关键字的工作方式类似于 `Wait` 方法，但它也可以用于从 `Task<T>` 获取值。

代码片段

```
private async void button1_Click(object sender, EventArgs e)
{
    label1.Text = "Hello World";
    int value = await DoComplicatedTaskAsync();
    label1.Text = "Bye World" + value.ToString();
}
private Task DoComplicatedTaskAsync()
{
    Task task = Task.Run(() =>
    {
        Thread.Sleep(5000);
        return 15;
    });
    return task;
}
```

清单 8-41. 使用 `await` 从 `Task` 方法返回值

解释

`await` 关键字等待 `DoComplicatedTaskAsync` 完成。`DoComplicatedTaskAsync` 的方法签名是 `Task<int>`；该方法返回一个任务，该任务在等待 5 秒后返回一个值 `15`。`Await` 关键字从 `DoComplicatedTaskAsync()` 方法的任务中返回值 `15`。UI 线程将在 `label1` 上显示“Bye World15”。

### 使用异步 Lambda

`async` lambda 表达式有助于创建匿名异步方法。要使用异步 lambda 表达式，我们需要委托。其返回类型取决于委托类型。

语法

```
(async () =>
{
    await;
});
```

代码片段

```
private async void button1_Click(object sender, EventArgs e)
{
    label1.Text = "Hello World";
    Func asyncLambda = (async () =>
    {
        await myWait(5000);
    });
    await asyncLambda();
    label1.Text = "Bye World";
}
private Task myWait(int milisec)
{
    Task task = Task.Run(() =>
    {
        Thread.Sleep(milisec);
    });
    return task;
}
```

清单 8-42. 使用异步 lambda

解释

（清单 8-42）在异步 lambda 的主体中，必须使用 `await` 关键字。要运行异步 lambda，需要一个委托，例如 `Func<Task>`。`asyncLambda` 委托使用 `await` 关键字调用；在 `asyncLambda` 执行期间，UI 线程将等待并保持响应。

#### `Task.Delay(milisec)`

与 `Thread.Sleep` 不同，`Task.Delay` 不会阻塞当前线程。相反，它会在指定时间段内产生一个逻辑延迟。`Task.Delay` 旨在异步运行。`Await` 与 `Task.Delay` 一起使用，因为它返回一个 `Task`。

代码片段

```
private async void button1_Click(object sender, EventArgs e)
{
    label1.Text = "Hello World";
    await Task.Delay(3000);
    label1.Text = "Bye World";
}
```

清单 8-43. 使用 `Task.Delay` 暂停 `Task` 的执行

说明

（在清单 8-43 中）3 秒后，UI 线程将在 `label1.text` 上显示“Bye World”，但在此期间，它保持响应状态。

### 防止应用程序出现跨线程问题

在多线程环境中，只有 UI 线程可以更改 UI 控件（`button`、`label`、`textbox` 等）的值。如果另一个线程尝试更改 UI 控件的值，则会引发跨线程异常，因为运行时不允许任何线程直接操作另一个线程的数据。

```
private async button1_Click(object sender, EventArgs e)
{
Task task = Task.Run(() =>
{
label1.Text = "Hello World";
Thread.Sleep(3000);
label1.Text = "Bye World";
});
await task;
}
```

**清单 8-44.** 跨线程示例

当上述代码运行时，将引发一个异常，提示“跨线程操作无效”。

#### `this.BeginInvoke`

`BeginInvoke` 方法用于从其他线程更改 UI 控件的值。它以线程安全的方式执行此操作。它需要一个委托；该委托指示哪个 UI 控件需要更改其值。

```
private async void button1_Click(object sender, EventArgs e)
{
Task task = Task.Run(() =>
{
this.BeginInvoke(new Action(() =>
{
label1.Text = "Hello";
}));
});
await task;
}
```

**清单 8-45.** 使用锁来确保共享资源的线程安全

`label1.Text` 的值将更改为“Hello”，并且不会引发异常，因为这是一个线程安全的操作。

## 并行编程

在现代，计算机和工作站至少有两个或四个核心，有助于多个线程同时执行。.NET 提供了在多个核心上处理多个线程的简便方法。

在 .NET 中，你可以通过以下方式利用并行性：

1.  并发集合

2.  `Parallel.For` 和 `Parallel.Foreach`

3.  PLINQ

### 并发集合

在多线程环境中，多个线程可以同时访问相同的数据以进行读取/添加/编辑。此类数据不是线程安全的，并且容易受到多个线程的影响。

在 C# 中，我们有泛型集合。这些集合是类型安全的，这意味着在编译时我们可以创建任何类型的集合。但这些集合不是线程安全的。当多个线程可以同时操作相同的数据时，它们就会变得脆弱。

如果在适当的锁定语句中使用泛型集合，它们也可以变得线程安全，但为了添加/删除一个项目而锁定整个集合可能会对性能造成很大影响。.NET 有自己的线程安全集合，称为并发集合。它是在 .NET 4.0 中引入的。它包含以下在 `System.Collections.Concurrent` 命名空间中定义的线程安全集合。

1.  `ConcurrentDictionary<K,V>`：线程安全的键值对字典

2.  `ConcurrentQueue<T>`：线程安全的先进先出（FIFO）数据结构

3.  `ConcurrentStack<T>`：线程安全的后进先出（LIFO）数据结构

4.  `ConcurrentBag<T>`：无序集合的线程安全实现

5.  `BlockingCollection<T>`：提供经典的生产者-消费者模式

代码片段

```
using System.Collections.Generic;
using System.Threading.Tasks;
class Program
{
static void Main()
{
Dictionary dic = new Dictionary();
Task tsk1 = Task.Run(() =>
{
for(int i = 0; i 
{
for (int i = 0; i < 100; i++)
{
dic.Add(i + 1, i);
}
});
Task[] allTasks = { tsk1, tsk2 };
Task.WaitAll(allTasks); // 等待所有任务
}
}
//输出
/* 引发 System.AggregateException 异常，因为“已添加了具有相同键的项”。 */
```

**清单 8-46.** 在多线程中使用泛型集合

说明

（在清单 8-46 中）`Tsk1` 和 `Tsk2` 都试图操作字典的键，因此发生错误。

代码片段

```
using System.Collections.Concurrent;
using System.Threading.Tasks;
class Program
{
static void Main()
{
ConcurrentDictionary dic =
new ConcurrentDictionary();
Task tsk1 = Task.Run(() =>
{
for(int i = 0; i 
{
for (int i = 0; i < 100; i++)
{
dic.TryAdd(i + 1, i);
}
});
Task[] allTasks = { tsk1, tsk2 };
Task.WaitAll(allTasks); // 等待所有任务
System.Console.WriteLine("程序运行成功");
}
}
//输出
程序运行成功
```

**清单 8-47.** 使用并发集合防止多个线程同时访问资源

说明

`ConcurrentDictionary<K,V>` 是一个线程安全的集合；在上面的代码片段中，它防止多个线程处理同一个键值。如果另一个线程尝试添加一个已被其他线程添加的新键值，它将跳过该次迭代并将控制权转移到下一次迭代。这样，就不会发生冲突，因此程序将成功运行。

类似地，还有其他并发集合，例如：

1.  `ConcurrentQueue<T>`，它有 `Enque()` 方法用于将项目入队，以及 `TryDeque()` 方法用于移除并返回第一个项目。

2.  `ConcurrentStack<T>`，它有 `Push()` 方法用于将项目压栈，以及 `TryPop()` 方法用于移除并返回最后一个项目。

3.  `ConcurrentBag<T>`，它有 `Add()` 方法用于添加项目，以及 `TryTake()` 方法用于移除并返回项目。

但泛型集合不是线程安全的，这是程序员的责任。假设你有一个收集某些对象的列表。该列表在多个线程之间共享；那么如果两个线程试图在同一时间点访问该 `List`，例如同时从同一个列表添加/删除/迭代项目，则可能会发生危险。

线程安全可以通过锁定集合和其他类似方法来实现。但为了添加/删除一个项目而锁定整个列表，可能会根据情况对应用程序的性能造成很大影响。

### `Parallel.For` 和 `Parallel.Foreach`

`Parallel.For` 和 `Parallel.Foreach` 用于并行编程，以在多个线程上迭代语句。

#### `Parallel.For`

它用于在多个线程和处理器上迭代 `for` 循环。在大多数情况下，`Parallel.For` 循环比普通的 `for` 循环快得多。

语法

```
Parallel.For(fromInclusive, toExclusive, Action body);
```

代码片段

```
using System;
using System.Threading.Tasks;
class Program
{
static void Main()
{
Parallel.For(1, 5, (i) =>
{
Console.WriteLine(i);
});
}
}
//输出

/* 当你运行相同的代码时，输出会不同，因为在多线程环境中，调度程序决定哪个线程应该先运行 */
```

**清单 8-48.** 使用 `Parallel.For`

#### `Parallel.Foreach`

它用于在多个线程和处理器上迭代 `foreach` 循环。在大多数情况下，`Parallel.Foreach` 循环比普通的 `foreach` 循环快得多。

语法

```
Parallel.ForEach(collection data, Action body);
```

代码片段

```
using System;
using System.Threading.Tasks;
class Program
{
static void Main()
{
int[] data = { 1, 2, 3, 4, 5 };
Parallel.ForEach(data, (d) =>
{
Console.WriteLine(d);
});
}
}
//输出

/* 当你运行相同的代码时，输出会不同，因为在多线程环境中，调度程序决定哪个线程应该先运行 */
```

**清单 8-49.** 使用 `Parallel.Foreach`

### PLINQ

`PLINQ` 是 `LINQ` 的并行版本。这意味着可以通过将数据源分区成多个段，在多线程上执行查询。每个段在多个处理器上并行地在独立的工作线程上执行。通常，并行执行的速度明显快于顺序执行的 `LINQ`。然而，对于复杂的查询，并行化可能会降低执行速度。

它有以下常用的并行化方法：

1.  `AsParallel()` – 将数据源分割成多个段，分布在多个线程上

2.  `AsSequential()` – 指定查询应按顺序执行

3.  `AsOrdered()` – 指定查询应保留数据的顺序

4.  `AsUnordered()` – 指定查询不应保留数据的顺序

5.  `ForAll()` – 并行处理结果

### 代码片段

```csharp
using System;
using System.Linq;
class Program
{
    static void Main()
    {
        var data = Enumerable.Range(1, 50);
        //通过使用 AsParalletl() 与源 'data'
        //将源分割成多个段，分布在多个线程上
        var plinq = from d in data.AsParallel()
                    where d % 10 == 0
                    select d;
        foreach (var item in plinq)
        {
            Console.WriteLine(item);
        }
    }
}
//输出
```

**清单 8-50.**
通过使用 `AsParallel()` 并行运行 LINQ 查询

### 解释

上述代码片段（清单 8-50）说明了如何通过使用 `AsParallel()` 方法将源分割成多个段并分布在多个线程上，从而将顺序的 `LINQ` 转换为 `PLINQ`。毫无疑问，其速度比顺序的 `LINQ` 查询更快。

## 总结

*   `Monitor.Enter` 或 `Monitor.TryEnter` 方法用于为其他线程锁定一个代码块，并阻止其他线程执行它。

*   线程控制着可执行程序的流程。

*   默认情况下，一个程序有一个称为主线程的线程。当控制权进入 `Main` 方法时，主线程启动；当 `Main` 方法返回时，主线程终止。

*   应用程序有两种类型的线程：后台线程和前台线程。

*   后台线程不会阻止主线程完成其执行。如果主线程完成其执行，它将终止程序。

*   前台线程会阻止主线程终止程序，直到前台线程完成其执行。

*   `ThreadPriority` 定义了一个线程将拥有多少 CPU 时间来执行。

*   `ThreadStatic` 是一个应用于静态字段之上的属性，用于使其值对每个线程唯一（本地化）。

*   线程池是由系统创建的一组后台线程，可在需要时用于执行任何任务。

*   `Task` 不会创建新线程。相反，它高效地管理线程池中的线程。

*   `Task.Run` 比 `Task.Factory.StartNew` 更高效地管理 `Task`。

*   `Task.ContinueWith` 方法用于仅在满足指定条件时，以链式方式运行多个 `Task`。

*   `Lock` 是一个 C# 关键字；它阻止一个线程执行另一个线程正在执行的同一代码块。

*   `CancellationToken` 传播一个通知，表明应取消操作（线程、线程池工作项或任务对象）。

*   UI（用户界面）线程管理 UI 控件（按钮、文本框等）的生命周期，通常用于处理用户输入和响应用户事件。

*   `async` 和 `await` 关键字用于使应用程序的 UI 保持响应。

*   `async` lambda 表达式有助于创建匿名的异步方法。

*   `Task.Delay` 不会阻塞当前线程。相反，它会在指定时间段内产生一个逻辑延迟。对于异步操作，它比使用 `Thread.Sleep` 更好。

*   `this.BeginInvoke` 方法用于向 UI 线程的控件（按钮、文本框等）发送值。

*   并发集合是线程安全的集合。

*   `Parallel.For` 和 `Parallel.Foreach` 用于在多个线程和处理器上迭代循环。

*   `PLINQ` 是 `LINQ` 的并行版本。通过使用 `AsParallel` 方法，`LINQ` 查询将其数据源分布在多个线程上。

## 代码挑战

### 挑战 1：开发一个显示 HTML 的 Windows 窗体项目

用 C# 开发一个简单的 Windows 窗体项目，该项目获取“google.com”的 HTML 并将其显示在标签上。

应用程序必须包含以下 UI 控件：

1.  一个用于输入 URL 的文本框

2.  一个用于显示结果的标签

3.  一个用于下载 HTML 并将其显示在标签上的按钮

你的目标是：

1.  应用程序必须保持响应，并使用 `async` 和 `await`。

2.  下载一个 URL 的 HTML 并将其显示在标签上。

## 实践考试题

### 问题 1

假设一个应用程序有一个名为 `PrintAsterisk()` 的方法，该方法在屏幕上连续打印星号。该方法在一个与用户界面分离的 `Task` 上运行。该应用程序包含以下代码。（行号仅供参考。）

```csharp
01.   static void PrintAsterisk(CancellationToken token)
02.   {
03.       while(!token.IsCancellationRequested)
04.       {
05.           Thread.Sleep(100);
06.           Console.Write(" *");
07.       }
08.
09.   }
10.   private static void Main()
11.   {
12.       var tokenSource = new CancellationTokenSource();
13.       var task = Task.Run(() => PrintAsterisk(tokenSource.Token));
14.       Console.WriteLine("Press [Enter] to stop printing Asterisk");
15.       Console.ReadLine();
16.
17.       task.Wait();
18.   }
```

你需要确保当用户按下 Enter 键时，应用程序停止在屏幕上打印星号。你应该在第 16 行插入哪个代码段？

1.  `tokenSource.Token.Register( () => tokenSource.Cancel() );`

2.  `tokenSource.Cancel();` 答案

3.  `tokenSource.IsCancellationRequested = true;`

4.  `tokenSource.Dispose();`

### 问题 2

假设一个应用程序使用多个异步任务来优化性能。该应用程序将部署在分布式环境中。你需要从一个 Web 服务获取异步任务的结果。

这些数据稍后将由一个单独的任务进行解析。你应该使用哪个代码段？

```csharp
A)
protected async void StartTask()
{
    string result = await GetData();
    ...
}
public Task GetData()
{
    ...
}
B)
protected async void StartTask()
{
    string result = await GetData();
    ...
}
public async Task GetData()
{
    ...
}
C)
protected async void StartTask()
{
    string result = GetData();
    ...
}
public Task GetData()
{
    ...
}
D)
protected async void StartTask()
{
    string result = async GetData();
    ...
}
public Task GetData()
{
    ...
}
```

### 问题 3

识别实现锁定的正确方式。

```csharp
A)
//lockthis，是一个类型为 object 的私有静态变量。
lock (lockthis)
{
    ...
}
B)
lock (new object())
{
    ...
}
C)
lock ()
{
    ...
}
D)
lock (this)
{
    ...
}
```

### 问题 4

一个应用程序使用多个异步任务来优化性能。你使用以下代码段创建了三个任务。（行号仅供参考。）

```csharp
01.   private void MultipleTasks()
02.   {
03.       Task[] tasks = new Task[]
04.       {
05.           Task.Run(()=>Thread.Sleep(2000)),
06.           Task.Run(()=>Thread.Sleep(3000)),
07.           Task.Run(()=>Thread.Sleep(1000)),
08.       };
09.
10.       ...
11.    }
```

你需要确保 `MultipleTasks()` 方法等待所有三个任务完成后再继续。你应该在第 09 行插入哪个代码段？

1.  `task.WaitFor(3);`

2.  `tasks.Yield();`

3.  `tasks.WaitForCompletion();`

4.  `Task.WaitAll(tasks);`

### 问题 5

以下哪种方法用于并行运行 `LINQ` 查询？

1.  `AsParallel();`

2.  `RunParallel();`

3.  `ToParallel();`

4.  `Parallel();`

### 答案

1.  B

2.  B

3.  A

4.  D

5.  A