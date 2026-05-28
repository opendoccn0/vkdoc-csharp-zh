# 关于多线程的所有内容

```csharp
Thread.Sleep(1750);
Console.WriteLine("Thread 3 waiting for read lock");
rwlock.AcquireReaderLock(-1);
Console.WriteLine("Thread 3 has read lock");
foreach (int item in elements) {
    Console.WriteLine("Thread 3 Item (" + item + ")");
    Thread.Sleep(1000);
}
Console.WriteLine("Thread 3 releasing read lock");
rwlock.ReleaseLock();
Thread thread4 = new Thread(
    () => {
        Thread.Sleep(1500);
        Console.WriteLine("Thread 4 waiting for write lock");
        rwlock.AcquireWriterLock(-1);
        Console.WriteLine("Thread 4 has write Lock");
        elements.Add(30);
        Console.WriteLine("Thread 4 releasing write lock");
        rwlock.ReleaseLock();
    });
thread1.Start();
thread2.Start();
thread3.Start();
thread4.Start();
```

加粗的代码包含了所有对 `.NET` 读写锁类实现的引用。与 `lock` 关键字或 `Monitor` 类型不同，`ReaderWriterLock` 类型被实例化，并且该实例在线程之间共享。

获取读锁或写锁的代码有一个值为 `-1` 的参数，这意味着程序需要等待直到获取到锁。正值表示等待一定毫秒数，如果锁未被获取，则返回方法调用。如果确实使用了超时，在尝试操作共享代码之前，需要引用 `IsReaderLockHeld` 或 `IsWriterLockHeld` 属性以确保已获取锁。数据项获取读锁（在读线程中）后，它们被迭代。

> **注意**：前面的示例似乎违反了关于尽可能短时间持有锁的规则，因为它在迭代时持有锁。读写锁实现是一种特殊情况，因为我们操作的数据主要是被读取的，这意味着大多数情况下，我们将共享数据视为只读。对于那些程序写入共享数据的相对较少的实例，线程等待片刻是可以接受的。如果数据本质上不是只读的，那么读写锁就没有意义。在其他情况下，应使用 `Monitor` 方法，如前一节所述。

该示例演示了如何处理主要是读取的数据，因为它有三个读线程和一个写线程。但请确保不要在持有只读锁时进行写入操作。读写锁实现是一个指南；如果它对你的实现没有意义，你不必遵循此指南。

当我们运行代码时，它产生以下输出：

```
Thread 1 waiting for read lock
Thread 1 has read lock
Thread 1 Item (10)
Thread 2 waiting for read lock
Thread 2 has read lock
Thread 2 Item (10)
Thread 4 waiting for write lock
Thread 3 waiting for read lock
Thread 1 Item (20)
Thread 2 Item (20)
Thread 1 releasing read lock
Thread 2 releasing read lock
Thread 4 has write Lock
Thread 4 releasing write lock
Thread 3 has read lock
Thread 3 Item (10)
Thread 3 Item (20)
Thread 3 Item (30)
Thread 3 releasing read lock
```

在生成的输出中，事件顺序如下：

1. 线程 1 请求并获取只读锁。
2. 线程 1 输出集合中的第一个数字。
3. 线程 2 请求并获取另一个只读锁。
4. 线程 2 输出集合中的第一个数字。
5. 线程 4 请求写锁并被挂起。
6. 线程 3 请求只读锁，但由于线程 4 已请求写锁并排队，线程 3 被挂起。在此步骤中，线程 3 和 4 被挂起，等待线程 1 和 2 的只读锁释放。
7. 线程 1 和 2 输出集合中的剩余数字。
8. 线程 1 和 2 释放只读锁。
9. 线程 4 获得写锁，线程 3 仍被挂起。
10. 线程 4 写入集合并释放写锁。
11. 线程 3 获取只读锁并迭代各个数字，包括线程 4 添加的数字。

请注意，读写锁使读写事件序列有序，因此共享状态始终保持一致。读写锁不会阻止或消除死锁，如果你在代码中粗心大意，死锁仍可能发生。读写锁只关心用于管理数据的代码。

## 实现生产者/消费者架构

生产者/消费者架构很少被定义为一种类型，尽管它在许多多线程应用程序中被广泛使用。生产者/消费者架构背后的思想是将问题拆分为两个子问题。一方是数据、信息和任务的生产者。生产者将信息打包成要执行的任务。另一方是消费者，负责解包任务并对其进行处理。

### 使用隐藏的生产者/消费者实现

在 Windows 图形用户界面（GUI）中，如果多线程应用程序的线程不是创建 UI 元素的线程，则不允许访问 UI 组件。为了绕过此限制，`Windows.Forms` 库使用 `Invoke()` 方法。为了演示，我们将创建一个 GUI 应用程序，该应用程序使用另一个线程定期递增文本框中显示的计数器。

请按照以下步骤操作：

1. 创建一个新的 Windows Forms 应用程序并将其设置为启动项目（如果尚未设置，请右键单击其名称并选择“设置为启动项目”）。
2. 在设计窗口中将一个 `TextBox` 控件拖到 `Form1` 上。
3. 选择 `TextBox` 控件。如果“属性”窗口不可见，请右键单击该控件并选择“属性”。
4. 将 `TextBox` 的 `Name` 属性更改为 `txtMessage`。
5. 右键单击窗体并选择“查看代码”。
6. 添加以下代码：

```csharp
public partial class Form1: Form {
    public Form1() {
        InitializeComponent();
    }

    private int _counter;
    private void IncrementCounter() {
        txtMessage.Text = "Counter (" + _counter + ")";
        _counter++;
    }

    delegate void DelegateIncrementCounter();

    private void PeriodicIncrement() {
        while(1 == 1) {
            Invoke(new DelegateIncrementCounter(IncrementCounter));
            Thread.Sleep(1000);
        }
    }

    Thread _thread;
}
```

切换回设计视图并双击窗体，这应带你回到 `Form1_Load()` 方法的代码视图。

7. 将以下代码添加到 `Form1_Load()` 方法中：

```csharp
private void Form1_Load(object sender, EventArgs e) {
    _thread = new Thread(new ThreadStart(PeriodicIncrement));
    _thread.Start();
}
```

当 `Form1` 加载时，执行 `Form1_Load()` 方法，该方法实例化一个新线程，该线程又执行 `PeriodicIncrement()` 方法。`PeriodicIncrement()` 的实现创建了一个无限循环，该循环调用 `Form.Invoke()` 方法，并向其传递一个委托。该委托是 `IncrementCounter()` 方法，它递增计数器并将结果输出到文本框 `txtMessage`。

从用户的角度来看，直接从另一个线程（`_thread`）调用 `IncrementCounter()` 方法是合理的。然而，在 `Invoke()` 的实现中隐藏了一个生产者/消费者实现。生产者是 `Invoke()` 方法，它将需要调用的委托添加到队列中。消费者是 `Windows.Forms.Form` 类，它定期检查其 `Invoke()` 队列并执行其中包含的委托。