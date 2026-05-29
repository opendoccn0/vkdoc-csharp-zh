# 第 3 章 ■ 共享数据

*表 3-1. 同步原语*

**问题 解决方案**

**清单**

## 序列化访问临界区

使用 `lock` 关键字或 `System.Threading.Monitor` 类，或使用 `System.Threading.SpinLock` 类。

| 3-6, 3-7 | 递增或递减数值 | 使用 `System.Threading.Interlocked` 类的静态成员。 |
|-----------|----------------|----------------------------------------------------|
| 3-8, 3-9  | 创建跨进程同步 | 使用 `System.Threading.Mutex` 类创建命名 `mutex`。 |
| 3-11      | 使用多个锁执行同步 | 使用扩展自 `System.Threading.WaitHandle` 的原语的 `WaitAll()` 方法。 |
| 3-12      | 同步类中的所有方法 | 使用声明式同步。 |
| 3-14      | 创建允许多个读取器的锁 | 使用读取器-写入器锁。 |
| 3-15, 3-16| 锁定与监视 |                                                                     |

## 锁定与监视

在 C# 中使用同步最简单的方式是使用 `lock` 关键字，这是一个两步过程。首先，你必须创建一个对所有 `Task` 可见的锁对象。其次，你必须使用该锁将临界区包裹在 `lock` 块中，如下所示：

```
lock (lockObj) {
    ...临界区代码...
}
```

清单 3-6 展示了将 `lock` 关键字应用于清单 3-1 中银行账户示例的临界区。

*清单 3-6. 应用 lock 关键字*

```
using System;
using System.Threading.Tasks;

namespace Listing_06 {
    class BankAccount {
        public int Balance {
            get;
            set;
        }
    }

    class Listing_06 {
        static void Main(string[] args) {
            // 创建银行账户实例
            BankAccount account = new BankAccount();

            // 创建任务数组
            Task[] tasks = new Task[10];

            // 创建锁对象
            object lockObj = new object();

            for (int i = 0; i < 10; i++) {
                // 创建新任务
                tasks[i] = new Task(() => {
                    // 进入循环进行 1000 次余额更新
                    for (int j = 0; j < 1000; j++) {
                        lock (lockObj) {
                            // 更新余额
                            account.Balance = account.Balance + 1;
                        }
                    }
                });
                // 启动新任务
                tasks[i].Start();
            }

            // 等待所有任务完成
            Task.WaitAll(tasks);

            // 输出计数器值
            Console.WriteLine("期望值 {0}, 余额: {1}", 10000, account.Balance);

            // 等待输入后退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

`lock` 关键字是使用 `System.Threading.Monitor` 类的 C# 快捷方式，`Monitor` 类是一个重量级原语。

```
lock (lockObj) {
    ...临界区代码...
}
```

上述片段等价于以下代码：

```
bool lockAcquired;
try {
    Monitor.Enter(lockObj, ref lockAcquired);
    ...临界区代码...
} finally {
    if (lockAcquired) Monitor.Exit(lockObj);
}
```

`Monitor` 类的成员是静态的，这就是为什么你必须提供一个 `lock` 对象——这告诉 `Monitor` 类某个 `Task` 正在尝试进入哪个临界区。

> **提示** 确保所有 `Task` 在进入给定临界区时使用相同的 `lock` 对象非常重要。有关更多详细信息，请参阅本章中关于“孤立锁引用”反模式的讨论。

`lock` 关键字通过自动调用 `Monitor.Enter()` 和 `Monitor.Exit()` 为你处理临界区锁的获取和释放。如果你决定直接使用 `Monitor` 类（我们稍后会讨论这样做的原因），你应该确保在 `finally` 块中调用 `Monitor.Exit()`，就像上面的片段一样。如果不这样做，你可能会遇到本章末尾描述的孤立锁问题。

`Monitor.Enter()` 接受一个锁对象和一个按引用传递的 `bool` 作为参数。当锁被获取时，该 `bool` 被设置为 `true`，并且在使用 `Monitor.Exit()` 释放锁之前应检查该值。

在某些情况下，你可能会尝试释放一个尚未获取的锁，从而引发风险。

当一个 `Task` 获取了锁之后，其他 `Task` 便无法进入临界区。对 `Monitor.Enter()` 的调用将会阻塞，直到第一个 `Task` 通过调用 `Monitor.Exit()` 释放锁为止。如果锁释放时已有 `Task` 在等待，`Monitor` 会选择其中一个并允许其获取锁。

`Task` 获取锁的顺序是任意的；`Task` 到达临界区的顺序并不能保证它们获取锁的顺序。

你可以通过调用 `Monitor.TryEnter()` 方法的重载来尝试获取锁，该方法允许你的 `Task` 尝试获取锁，而无需无限期地等待锁变为可用。

这些重载列于表 3-2 中。

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 3 章 ■ 共享数据

*表 3-2. System.Threading.Monitor.TryEnter 方法的重载*

| 重载 | 描述 |
| --- | --- |
| `Monitor.TryEnter(Object, Boolean)` | 尝试使用给定的锁对象获取锁。如果锁被获取，`Boolean` 参数被设置为 `true`，否则为 `false`。 |
| `Monitor.TryEnter(Object, Int32, Boolean)` | 尝试使用锁对象获取锁，最多等待 `Int32` 毫秒。如果锁被获取，`Boolean` 参数被设置为 `true`，否则为 `false`。 |
| `Monitor.TryEnter(Object, TimeSpan, Boolean)` | 尝试使用 `lock` 对象获取锁，等待 `TimeSpan` 时长以查看锁是否可用。如果锁被获取，`Boolean` 参数被设置为 `true`，否则为 `false`。 |

如前所述，对于给定的临界区，必须始终使用同一个锁对象。如果你希望保护两个相关的临界区（例如，因为它们更新相同的共享数据），则进入任一区域都应使用同一个对象。

清单 3-7 扩展了我们简单的银行账户示例，以序列化对临界区的访问。这里有两组 `Task`，一组想要增加余额，另一组想要减少余额。

通过使用同一个锁对象，我们确保在这对临界区中最多只有一个 `Task` 在工作。

*清单 3-7. 使用单个锁对象序列化对两个临界区的访问*

```csharp
using System;
using System.Threading.Tasks;

namespace Listing_07 {

    class BankAccount {
        public int Balance {
            get;
            set;
        }
    }

    class Listing_07 {
        static void Main(string[] args) {

            // 创建银行账户实例
            BankAccount account = new BankAccount();

            // 创建任务数组
            Task[] incrementTasks = new Task[5];
            Task[] decrementTasks = new Task[5];

            // 创建锁对象
            object lockObj = new object();

            for (int i = 0; i < 5; i++) {
                // 创建一个新任务
                incrementTasks[i] = new Task(() => {
                    // 进入循环，进行 1000 次余额更新
                    for (int j = 0; j < 1000; j++) {
                        lock (lockObj) {
                            // 增加余额
                            account.Balance++;
                        }
                    }
                });
                // 启动新任务
                incrementTasks[i].Start();
            }

            for (int i = 0; i < 5; i++) {
                // 创建一个新任务
                decrementTasks[i] = new Task(() => {
                    // 进入循环，进行 1000 次余额更新
                    for (int j = 0; j < 1000; j++) {
                        lock (lockObj) {
                            // 减少余额
                            account.Balance = account.Balance - 2;
                        }
                    }
                });
                // 启动新任务
                decrementTasks[i].Start();
            }

            // 等待所有任务完成
            Task.WaitAll(incrementTasks);
            Task.WaitAll(decrementTasks);

            // 输出计数值
            Console.WriteLine("Expected value: -5000");
            Console.WriteLine("Balance: {0}", account.Balance);

            // 等待输入后退出
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 3 章 ■ 共享数据

### 使用互锁操作

`System.Threading.Interlocked` 类提供了一组静态方法，这些方法利用操作系统和硬件的特殊功能来实现高性能的同步操作。`Interlocked` 中的所有方法都是静态且同步的。表 3-3 总结了关键成员。

*表 3-3. `System.Threading.Interlocked` 类的选定成员*

| 成员 | 描述 |
| --- | --- |
| `Exchange(ref Double, Double)` | 设置一个值。 |
| `Exchange(ref Int32, Int32)` | |
| `Exchange(ref Int64, Int64)` | |
| `Exchange(ref Single, Single)` | |
| `Exchange(ref Object, Object)` | |
| `Exchange<T>(ref T, T)` | |
| `Add(ref Int32, Int32)` | 将两个 32 位或 64 位整数相加 |
| `Add(ref Int64, Int64)` | |
| `Increment(ref Int32)` | 递增一个 32 位或 64 位整数。 |
| `Increment(ref Int64)` | |
| `Decrement(ref Int32)` | 递减一个 32 位或 64 位整数。 |
| `Decrement(ref Int64)` | |
| `CompareExchange(ref Double, Double, Double)` | 比较两个值，如果相等，则替换其中一个。 |
| `CompareExchange(ref Int32, Int32, Int32)` | |
| `CompareExchange(ref Int64, Int64, Int64)` | |
| `CompareExchange(ref Single, Single, Single)` | |
| `CompareExchange(ref Object, Object, Object)` | |
| `CompareExchange<T>(ref T, T, T)` | |

`Interlocked.Exchange()` 方法用于设置变量的值。以下语句在功能上是等价的，但使用不同的技术管理同步：

```csharp
int myval = 99;

lock (lockObj) {
    // 改变值
    myval = 100;
}

// 改变值 - 已同步
Interlocked.Exchange(ref myval, 101);
```

`Add()`、`Increment()` 和 `Decrement()` 方法在使用整数时是便捷的快捷方式，其工作方式符合预期。清单 3-8 展示了如何使用 `Interlocked.Increment()` 修复清单 3-1 中的数据争用。请注意，我们必须修改 `BankAccount` 类，将余额公开为整数，因为 `Interlocked` 方法要求参数使用 `ref` 关键字修饰，而属性的值不能与 `ref` 一起使用。

*清单 3-8. 使用 `Interlocked.Increment()`*

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_08 {

    class BankAccount {
        public int Balance = 0;
    }

    class Listing_08 {
        static void Main(string[] args) {

            // 创建银行账户实例
            BankAccount account = new BankAccount();

            // 创建任务数组
            Task[] tasks = new Task[10];

            for (int i = 0; i < 10; i++) {
                // 创建一个新任务
                tasks[i] = new Task(() => {
                    // 进入循环，进行 1000 次余额更新
                    for (int j = 0; j < 1000; j++) {
                        // 更新余额
                        Interlocked.Increment(ref account.Balance);
                    }
                });
                // 启动新任务
                tasks[i].Start();
            }

            // 等待所有任务完成
            Task.WaitAll(tasks);

            // 输出计数值
            Console.WriteLine("Expected value {0}, Balance: {1}", 10000, account.Balance);

            // 等待输入后退出
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 3 章 ■ 共享数据

`CompareExchange()` 方法会检查变量是否具有给定值，如果是，则更改变量的值。这并不像听起来那么晦涩，因为此方法允许你判断另一个 `Task` 是否已更新共享变量，并据此采取行动。使用 `CompareExchange` 可以让你混合隔离数据，然后将隔离的值与共享数据合并。

`Listing 3-9` 更新了之前的示例，使得每个独立的 `Task` 记录起始余额，并使用隔离的余额来执行更新。当它们计算出本地余额后，使用 `CompareExchange()` 来更新共享值。如果共享数据没有改变，则更新账户余额；否则，打印一条消息。在真实的程序中，与其简单地记录共享数据已更改，不如重复 `Task` 的计算或尝试不同的方法来更新共享数据。例如，在清单中，我们可以尝试将本地余额添加到共享值中。

### 清单 3-9. 使用 `Interlocked.CompareExchange()` 实现收敛隔离

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_09 {

    class BankAccount {
        public int Balance = 0;
    }

    class Listing_09 {

        static void Main(string[] args) {

            // 创建银行账户实例
            BankAccount account = new BankAccount();

            // 创建一个任务数组
            Task[] tasks = new Task[10];

            for (int i = 0; i < 10; i++) {
                // 创建一个新任务
                tasks[i] = new Task(() => {

                    // 获取共享数据的本地副本
                    int startBalance = account.Balance;
                    // 创建共享数据的本地工作副本
                    int localBalance = startBalance;

                    // 进入一个包含 1000 次余额更新的循环
                    for (int j = 0; j < 1000; j++) {
                        // 更新本地余额
                        localBalance++;
                    }

                    // 检查共享数据自我们开始以来是否已更改
                    // 如果没有，则用我们的本地值更新
                    int sharedData = Interlocked.CompareExchange(
                        ref account.Balance, localBalance, startBalance);

                    if (sharedData == startBalance) {
                        Console.WriteLine("共享数据更新成功");
                    } else {
                        Console.WriteLine("共享数据已更改");
                    }

                });

                // 启动新任务
                tasks[i].Start();
            }

            // 等待所有任务完成
            Task.WaitAll(tasks);

            // 输出计数器值
            Console.WriteLine("期望值 {0}, 余额: {1}", 10000, account.Balance);

            // 等待输入后再退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

### 使用自旋锁

我们在上一章中遇到了自旋。通常，在等待获取常规同步原语时，你的 `Task` 会从调度中移除，等待直到它获取到原语并可以再次运行。自旋采用了一种不同的方法；`Task` 进入一个紧密的执行循环，定期尝试获取原语。

自旋避免了重新调度 `Task` 的开销，因为它从不停止运行，但它不允许另一个 `Task` 取代它的位置。如果你预计等待获取原语的时间非常短，自旋是很有用的。

`System.Threading.Spinlock` 类是一个轻量级的、基于自旋的同步原语。它的结构与其他原语类似，依赖于 `Enter()`、`TryEnter()` 和 `Exit()` 方法来获取和释放锁。`Listing 3-10` 展示了使用 `SpinLock` 实现的银行账户示例。

### 清单 3-10. 使用 `SpinLock` 原语

```
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_10 {

    class BankAccount {
        public int Balance {
            get;
            set;
        }
    }

    class Listing_10 {

        static void Main(string[] args) {

            // 创建银行账户实例
            BankAccount account = new BankAccount();

            // 创建自旋锁
            SpinLock spinlock = new SpinLock();

            // 创建一个任务数组
            Task[] tasks = new Task[10];

            for (int i = 0; i < 10; i++) {
                // 创建一个新任务
                tasks[i] = new Task(() => {
                    // 进入一个包含 1000 次余额更新的循环
                    for (int j = 0; j < 1000; j++) {
```

```csharp
bool lockAcquired = false;

try {
    spinlock.Enter(ref lockAcquired);
    // 更新余额
    account.Balance = account.Balance + 1;
} finally {
    if (lockAcquired) spinlock.Exit();
}
});

// 启动新任务
tasks[i].Start();
}

// 等待所有任务完成
Task.WaitAll(tasks);

// 输出计数器值
Console.WriteLine("Expected value {0}, Balance: {1}", 10000, account.Balance);
```

`SpinLock` 的构造函数有一个重载，用于启用或禁用所有者跟踪，这简单来说就是该原语会记录哪个 `Task` 获取了锁。`SpinLock` 不支持递归锁定，因此如果你已经获取了锁，就不能再次尝试获取。如果启用了所有者跟踪，尝试递归锁定将抛出 `System.Threading.LockRecursionException` 异常。如果禁用了所有者跟踪并尝试递归锁定，则会发生死锁。`SpinLock` 有三个属性可以帮助你避免无意的递归锁定尝试，如表 3-4 所述。

*表 3-4. System.Threading.SpinLock 属性*

| 属性 | 描述 |
| --- | --- |
| `IsHeld` | 如果锁被任何线程持有，则返回 `true`。 |
| `IsHeldByCurrentThread` | 如果锁被执行当前 `Task` 的线程持有，则返回 `true`。 |
| `IsThreadOwnerTrackingEnabled` | 如果在创建原语实例时启用了所有者跟踪，则返回 `true`。 |

## 使用等待句柄和 Mutex 类

等待句柄是对 Windows 功能（称为*同步句柄*）的封装。有几种基于等待句柄的 .NET 同步原语，它们都派生自 `System.Threading.WaitHandle` 类。每个类都有略微不同的特性，我们将在下一章探讨协调 `Task` 时逐一介绍。

与避免数据竞争最相关的等待句柄类是 `System.Threading.Mutex`。清单 3-11 展示了使用 `Mutex` 类解决银行账户数据竞争问题的基本用法。通过调用 `WaitOne()` 方法获取 `Mutex` 上的锁，并通过调用 `ReleaseMutex()` 释放锁。

*清单 3-11. Mutex 类的基本用法*

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_11 {
    class BankAccount {
        public int Balance {
            get;
            set;
        }
    }

    class Listing_11 {
        static void Main(string[] args) {
            // 创建银行账户实例
            BankAccount account = new BankAccount();

            // 创建互斥锁
            Mutex mutex = new Mutex();

            // 创建任务数组
            Task[] tasks = new Task[10];

            for (int i = 0; i < 10; i++) {
                // 创建新任务
                tasks[i] = new Task(() => {
                    // 进入循环进行 1000 次余额更新
                    for (int j = 0; j < 1000; j++) {
                        // 获取互斥锁
                        bool lockAcquired = mutex.WaitOne();
                        try {
                            // 更新余额
                            account.Balance = account.Balance + 1;
                        } finally {
                            // 释放互斥锁
                            if (lockAcquired) mutex.ReleaseMutex();
                        }
                    }
                });
                // 启动新任务
                tasks[i].Start();
            }

            // 等待所有任务完成
            Task.WaitAll(tasks);

            // 输出计数器值
            Console.WriteLine("Expected value {0}, Balance: {1}", 10000, account.Balance);

            // 等待输入后退出
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

## 获取多个锁

所有继承自 `WaitHandle` 的类都继承了三种可用于获取锁的方法。你在清单 3-11 中已经看到了 `WaitOne()` 实例方法。此外，静态方法 `WaitAll()` 和 `WaitAny()` 允许你通过一次调用获取多个锁。清单 3-12 演示了 `WaitAll()` 方法，它会导致 `Task` 阻塞，直到所有锁都能被获取。

该清单创建了两个 `BankAccount` 和两个 `Mutex`。创建了两个 `Task`，分别修改其中一个账户的余额，每个 `Task` 通过 `Mutex` 获取其正在操作的账户的锁。

第三个 `Task` 同时修改两个账户的余额，因此需要从两个 `Mutex` 获取锁，以避免与其它 `Task` 发生数据竞争。

*清单 3-12. 使用 `Mutex.WaitAll()` 获取多个锁*

```
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_12 {
    class BankAccount {
        public int Balance {
            get;
            set;
        }
    }

    class Listing_12 {
        static void Main(string[] args) {
            // create the bank account instances
            BankAccount account1 = new BankAccount();
            BankAccount account2 = new BankAccount();

            // create the mutexes
            Mutex mutex1 = new Mutex();
            Mutex mutex2 = new Mutex();

            // create a new task to update the first account
            Task task1 = new Task(() => {
                // enter a loop for 1000 balance updates
                for (int j = 0; j < 1000; j++) {
                    // acquire the lock for the account
                    bool lockAcquired = mutex1.WaitOne();;
                    try {
                        // update the balance
                        account1.Balance++;
                    } finally {
                        if (lockAcquired) mutex1.ReleaseMutex();
                    }
                }
            });

            // create a new task to update the first account
            Task task2 = new Task(() => {
                // enter a loop for 1000 balance updates
                for (int j = 0; j < 1000; j++) {
                    // acquire the lock for the account
                    bool lockAcquired = mutex2.WaitOne();
                    try {
                        // update the balance
                        account2.Balance += 2;
                    } finally {
                        if (lockAcquired) mutex2.ReleaseMutex();
                    }
                }
            });

            // create a new task to update the first account
            Task task3 = new Task(() => {
                // enter a loop for 1000 balance updates
                for (int j = 0; j < 1000; j++) {
                    // acquire the locks for both accounts
                    bool lockAcquired = Mutex.WaitAll(new WaitHandle[] { mutex1, mutex2});
                    try {
                        // simulate a transfer between accounts
                        account1.Balance++;
                        account2.Balance--;
                    } finally {
                        if (lockAcquired) {
                            mutex1.ReleaseMutex();
                            mutex2.ReleaseMutex();
                        }
                    }
                }
            });

            // start the tasks
            task1.Start();
            task2.Start();
            task3.Start();

            // wait for the tasks to complete
            Task.WaitAll(task1, task2, task3);

            // write out the counter value
            Console.WriteLine("Account1 balance {0}, Account2 balance: {1}", account1.Balance, account2.Balance);

            // wait for input before exiting
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

`WaitAll()`方法继承自`WaitHandle`类，它接受一个`WaitHandle`数组作为要获取的锁集合。请注意，虽然你可以一步获取多个锁，但必须使用`Mutex.ReleaseMutex()`方法逐个释放它们。`WaitAny()`方法在获取到任意一个锁时返回，并返回一个`int`值，告诉你所获取的锁在作为参数传入的`WaitHandle`数组中的位置。

`WaitOne()`、`WaitAll()`和`WaitAny()`方法都被重载了，因此你可以尝试在指定时间段内获取一个锁或一组锁；详情请参阅.NET Framework 文档。

## 配置进程间同步

等待句柄可以在进程之间共享。前两个清单中的`Mutex`是*局部*的，这意味着它们只能在一个进程中使用；当你使用默认构造函数时，会创建一个局部`Mutex`。

你也可以创建一个*命名系统*`Mutex`，这种类型的`Mutex`可以在进程之间共享。

为此，你需要使用接受名称参数的重载构造函数。在使用命名`Mutex`时，检查你要查找的`Mutex`是否已经创建非常重要，因为有可能创建多个名称相同但彼此独立存在的`Mutex`。

你可以通过使用静态的`Mutex.OpenExisting()`方法来测试`Mutex`是否存在，该方法接受一个`string`参数作为你想要创建的`Mutex`的名称。如果存在一个你提供的名称的`Mutex`，`OpenExisting()`方法会将其返回。如果尚未创建具有该名称的`Mutex`，则会抛出`System.Threading.WaitHandleCannotBeOpenedException`异常。清单 3-13 展示了如何使用`OpenExisting()`方法和重载构造函数来测试、创建和使用共享的`Mutex`。要测试此清单，你必须运行编译后程序的两个或更多实例。每次你按下`Enter`键时，`Mutex`的控制权都会从一个进程转移到另一个进程。如果你编译并运行此清单中的代码，程序将无限循环，因此当你体验足够后，可以安全地关闭控制台窗口。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 3 章 ■ 共享数据

### 清单 3-13. 进程间 Mutex 的使用

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_13 {
    class Listing_13 {
        static void Main(string[] args) {

            // 声明我们将用于互斥体的名称
            string mutexName = "myApressMutex";

            // 声明互斥体
            Mutex namedMutext;

            try {
                // 测试命名互斥体是否已存在
                namedMutext = Mutex.OpenExisting(mutexName);
            } catch (WaitHandleCannotBeOpenedException) {
                // 互斥体不存在 - 我们必须创建它
                namedMutext = new Mutex(false, mutexName);
            }

            // 创建任务
            Task task = new Task(() => {
                while (true) {
                    // 获取互斥体
                    Console.WriteLine("等待获取互斥体");
                    namedMutext.WaitOne();
                    Console.WriteLine("已获取互斥体 - 按回车键释放");
                    Console.ReadLine();
                    namedMutext.ReleaseMutex();
                    Console.WriteLine("已释放互斥体");
                }
            });

            // 启动任务
            task.Start();

            // 等待任务完成
            task.Wait();
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 3 章 ■ 共享数据

**提示** 你必须小心地为你的`Mutex`选择一个独特的名称，以避免与同一台机器上运行的其他程序发生冲突。如果你与别人的应用程序共享一个`Mutex`，你会遇到一些非常奇怪的行为。

## 使用声明式同步

到目前为止，我已经向你展示了如何选择性地对临界区应用同步。另一种方法是，通过应用`Synchronization`属性来声明式地同步类中的所有字段和方法。你的类必须扩展`System.ContextBoundObject`并导入`System.Runtime.Remoting.Contexts`命名空间，才能使用`Synchronization`属性。

为了用我们的银行账户示例演示声明式同步，让我们修改`BankAccount`类，使得余额可以通过`GetBalance()`方法读取，并通过`IncrementBalance()`方法递增，如清单 3-14 所示。现在，所有代码语句都包含在一个类中，并且可以通过应用`Synchronization`属性并让`BankAccount`类扩展`ContextBoundObject`来进行同步。

### 清单 3-14. 使用声明式同步

```csharp
using System;
using System.Runtime.Remoting.Contexts;
using System.Threading.Tasks;

namespace Listing_14 {
```

### 同步

```csharp
class BankAccount : ContextBoundObject {

    private int balance = 0;

    public void IncrementBalance() {
        balance++;
    }

    public int GetBalance() {
        return balance;
    }
}

class Listing_14 {

    static void Main(string[] args) {

        // 创建银行账户实例
        BankAccount account = new BankAccount();

        // 创建任务数组
        Task[] tasks = new Task[10];

        for (int i = 0; i < 10; i++) {

            // 创建新任务
            tasks[i] = new Task(() => {

                // 进入循环，执行 1000 次余额更新
                for (int j = 0; j < 1000; j++) {

                    // 更新余额
                    account.IncrementBalance();
                }
            });

            // 启动新任务
            tasks[i].Start();
        }

        // 等待所有任务完成
        Task.WaitAll(tasks);

        // 输出计数器值
        Console.WriteLine("期望值 {0}, 余额: {1}", 10000, account.GetBalance());

        // 等待输入后退出
        Console.WriteLine("按回车键结束");
        Console.ReadLine();
    }
}
```

使用 `Synchronization` 属性的问题在于，类中的每个字段和方法（即使它们不修改共享数据）都会通过单个锁进行同步，这可能导致性能问题。声明式同步是一种避免数据竞争的粗放型方法，应谨慎使用。

## 使用读写锁

到目前为止讨论的同步原语都假设所有 `Task` 导致数据竞争的可能性相同。

这种想法是合理的，但在许多情况下并不成立。通常，会有大量 `Task` 只需要读取共享数据，而只有少数 `Task` 需要修改数据。多个 `Task` 可以同时读取数据值而不会导致数据竞争——只有修改数据才会引发问题。

读写锁是一种常见的性能优化手段，包含两个锁——一个用于读取数据，一个用于写入数据——并允许多个读取 `Task` 同时获取读锁。当写入者出现并请求写锁时，它必须等待所有活跃的读取者释放读锁后才能继续执行，此时写入者同时获取读锁和写锁，并独占临界区。这意味着任何读取者或写入者请求获取任一锁的操作都必须等待，直到活跃的写入者完成临界区操作并释放锁。

## 使用 ReaderWriterLockSlim 类

`System.Threading.ReaderWriterLockSlim` 类提供了读写锁的便捷实现，负责管理锁的获取与释放。该类是重量级 `System.Threading.ReaderWriter` 的轻量级替代方案，微软已不再推荐使用后者。轻量级版本使用更简单、性能更优，并能避免一些潜在的死锁问题。

通过调用 `EnterReadLock()` 和 `ExitReadLock()` 方法可以获取和释放 `ReaderWriterLockSlim` 的读锁。类似地，通过调用 `EnterWriteLock` 和 `ExitWriteLock()` 方法可以获取和释放写锁。`ReaderWriterLockSlim` 类仅提供同步原语，并不强制代码中读写操作的分离。你必须小心避免在仅获取读锁的 `Task` 中修改共享数据。清单 3-15 演示了 `ReaderWriterLockSlim` 类的使用。

### 清单 3-15. 使用 ReaderWriterLockSlim 类

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_15 {

    class Listing_15 {

        static void Main(string[] args) {

            // 创建读写锁
            `ReaderWriterLockSlim` rwlock = new `ReaderWriterLockSlim`();

            // 创建取消令牌源
            `CancellationTokenSource` tokenSource = new `CancellationTokenSource`();

            // 创建一个任务数组
            `Task`[] tasks = new `Task`[5];

            for (int i = 0; i < 5; i++) {
                // 创建一个新任务
                tasks[i] = new `Task`(() => {
                    while (true) {
                        // 获取读取锁
                        rwlock.`EnterReadLock`();
                        // 现在已获取锁
                        `Console.WriteLine`("已获取读取锁 - 计数: {0}", rwlock.`CurrentReadCount`);
                        // 等待 - 模拟读取操作
                        tokenSource.Token.`WaitHandle`.`WaitOne`(1000);
                        // 释放读取锁
                        rwlock.`ExitReadLock`();
                        `Console.WriteLine`("已释放读取锁 - 计数 {0}", rwlock.`CurrentReadCount`);
                        // 检查是否取消
                        tokenSource.Token.`ThrowIfCancellationRequested`();
                    }
                }, tokenSource.Token);

                // 启动新任务
                tasks[i].`Start`();
            }

            // 提示用户
            `Console.WriteLine`("按回车键获取写入锁");
            // 等待用户按下回车键
            `Console.ReadLine`();

            // 获取写入锁
            `Console.WriteLine`("正在请求写入锁");
            rwlock.`EnterWriteLock`();

            `Console.WriteLine`("已获取写入锁");
            `Console.WriteLine`("按回车键释放写入锁");
            // 等待用户按下回车键
            `Console.ReadLine`();
            // 释放写入锁
            rwlock.`ExitWriteLock`();

            // 等待 2 秒后取消任务
            tokenSource.Token.`WaitHandle`.`WaitOne`(2000);
            tokenSource.`Cancel`();

            try {
                // 等待所有任务完成
                `Task.WaitAll`(tasks);
            } catch (`AggregateException`) {
                // 不做任何处理
            }

            // 退出前等待输入
            `Console.WriteLine`("按回车键结束");
            `Console.ReadLine`();
        }
    }
}
```

该示例创建了五个 `Task`，它们获取读取锁，等待一秒钟，然后释放读取锁，重复此序列直到被取消。在获取和释放读取锁时，控制台会打印一条消息，该消息显示读取锁的持有者数量，可通过读取 `CurrentReadCount` 属性获取。

当您按下回车键时，主应用程序线程会获取写入锁，该锁会保持两秒钟，然后释放。从以下结果可以看出，一旦请求写入锁，持有读取锁的 `Task` 数量就开始下降。这是因为对 `EnterReadLock()` 的调用现在将等待，直到写入锁被释放，以确保写入器的独占性。

```
...
已释放读取锁 - 计数 4
已获取读取锁 - 计数: 5

正在请求写入锁
已释放读取锁 - 计数 4
已释放读取锁 - 计数 3
已释放读取锁 - 计数 2
已释放读取锁 - 计数 1
已释放读取锁 - 计数 0
已获取写入锁
按回车键释放写入锁

已获取读取锁 - 计数: 1
已获取读取锁 - 计数: 3
已获取读取锁 - 计数: 2
已获取读取锁 - 计数: 4
已获取读取锁 - 计数: 5
已释放读取锁 - 计数 4
...
```

如果您再次按下回车键，主应用程序线程会释放写入锁，从而允许 `Task` 再次继续其获取/释放序列。

## 使用递归和可升级读取锁

清单 3-15 将读取共享数据的代码与修改共享数据的代码分离开来。通常，您会希望读取数据，并且仅在满足某些条件时才进行更改。您可以获取写入锁来执行此操作，但这需要独占访问权限。由于您事先不知道是否确实需要进行更改，因此这可能会带来性能问题。

但您可能会想：“啊哈！我可以获取（非独占的）读取锁，执行测试，然后如果需要修改，再获取（独占的）写入锁。”在这种情况下，您将编写类似于以下片段的代码：

```csharp
`ReaderWriterLockSlim` rwlock = new `ReaderWriterLockSlim`();

rwlock.`EnterReadLock`();

if (needToWrite) {
    // 获取写入锁
    rwlock.`EnterWriteLock`();
    // ...执行写入操作...
    // 释放写入锁
    rwlock.`ExitWriteLock`();
}

// 释放读取锁
rwlock.`ExitReadLock`();
```

不幸的是，当你运行这段代码时，会收到以下异常：`Unhandled Exception: System.Threading.LockRecursionException: Write lock may not be acquired with read lock held. This pattern is prone to deadlocks. Please ensure that read locks are released before taking a write lock. If an upgrade is necessary, use an upgrade lock in place of the read lock. at System.Threading.ReaderWriterLockSlim.TryEnterWriteLockCore(Int32 millisecondsTimeout) ...`

在已持有锁的情况下再次获取同一基元上的锁，称为*锁递归*。`ReaderWriterLockSlim` 类默认不支持锁递归，因为锁递归可能导致死锁。相反，你应该使用*可升级读取锁*，它允许你读取共享数据、执行检查，并在需要时安全地获取独占写入权限。通过调用 `EnterUpgradeableReadLock()` 和 `ExitUpgradeableReadLock()` 方法来获取和释放可升级读取锁，然后像之前一样通过调用 `EnterWriteLock()` 和 `ExitWriteLock()` 来获取和释放写入锁（如果需要）。

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 3 章 ■ 共享数据

■ **注意** 虽然不推荐，但你可以通过使用重载构造函数在 `ReaderWriterLockSlim` 中启用锁递归。详情请参阅 .NET Framework 文档，但如果你的应用程序发生死锁，请不要感到意外。

一旦获取了可升级锁，对写入锁的请求以及对可升级读取锁的进一步请求都将阻塞，直到调用 `ExitUpgradeableReadLock()` 为止，但允许多个读取锁持有者。通过调用 `EnterWriteLock()` 升级锁时，会等待所有当前读取锁持有者调用 `ExitReadLock()` 后，才会授予写入锁。清单 3-16 演示了可升级读取锁的使用：五个 `Task` 读取共享数据，另外两个使用可升级读取锁进行修改。

*清单 3-16. 使用可升级读取锁避免锁递归*

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_16 {
    class Listing_16 {
        static void Main(string[] args) {
            // 创建读写锁
            ReaderWriterLockSlim rwlock = new ReaderWriterLockSlim();

            // 创建取消令牌源
            CancellationTokenSource tokenSource = new CancellationTokenSource();

            // 创建一些共享数据
            int sharedData = 0;

            // 创建任务数组
            Task[] readerTasks = new Task[5];

            for (int i = 0; i < readerTasks.Length; i++) {
                // 创建新任务
                readerTasks[i] = new Task(() => {
                    while (true) {
                        // 获取读取锁
                        rwlock.EnterReadLock();

                        // 现在已获取锁
                        Console.WriteLine("读取锁已获取 - 计数: {0}", rwlock.CurrentReadCount);

                        // 读取共享数据
                        Console.WriteLine("共享数据值 {0}", sharedData);

                        // 等待 - 放慢速度以使示例更清晰
                        tokenSource.Token.WaitHandle.WaitOne(1000);

                        // 释放读取锁
                        rwlock.ExitReadLock();
                        Console.WriteLine("读取锁已释放 - 计数 {0}", rwlock.CurrentReadCount);

                        // 检查是否取消
                        tokenSource.Token.ThrowIfCancellationRequested();
                    }
                }, tokenSource.Token);

                // 启动新任务
                readerTasks[i].Start();
            }

            Task[] writerTasks = new Task[2];
            for (int i = 0; i < writerTasks.Length; i++) {
                writerTasks[i] = new Task(() => {
                    while (true) {
                        // 获取可升级锁
                        rwlock.EnterUpgradeableReadLock();

                        // 模拟一个需要写入操作的分支
                        if (true) {
                            // 获取写入锁
                            rwlock.EnterWriteLock();

                            // 输出锁的详细信息
                            Console.WriteLine("已获取写入锁 - 等待读取数 {0}, 等待写入数 {1}, 等待升级数 {2}",
                                rwlock.WaitingReadCount, rwlock.WaitingWriteCount, rwlock.WaitingUpgradeCount);

                            // 修改共享数据
                            sharedData++;

                            // 等待 - 减慢示例速度以使过程更清晰
                            tokenSource.Token.WaitHandle.WaitOne(1000);

                            // 释放写入锁
                            rwlock.ExitWriteLock();
                        }

                        // 释放可升级锁
                        rwlock.ExitUpgradeableReadLock();

                        // 检查取消请求
                        tokenSource.Token.ThrowIfCancellationRequested();
                    }
                }, tokenSource.Token);

                // 启动新任务
                writerTasks[i].Start();
            }

            // 提示用户
            Console.WriteLine("按回车键取消任务");

            // 等待用户按下回车键
            Console.ReadLine();

            // 取消任务
            tokenSource.Cancel();

            try {
                // 等待所有任务完成
                Task.WaitAll(readerTasks);
            } catch (AggregateException agex) {
                agex.Handle(ex => true);
            }

            // 退出前等待输入
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

同一时刻只允许一个可升级锁持有者，这意味着你应该仔细划分锁请求，尽量减少对可升级锁和写入锁的请求次数。你可能会倾向于将读取和写入请求分开，即先释放读取锁，然后仅在需要修改时才尝试获取写入锁，如下代码片段所示：

```csharp
ReaderWriterLockSlim rwlock = new ReaderWriterLockSlim();
bool writeFlag = false;

rwlock.EnterReadLock();
if (needToWrite) {
    writeFlag = true;
}

// 释放读取锁
rwlock.ExitReadLock();

if (writeFlag) {
    // 获取写入锁
    rwlock.EnterWriteLock();

    // ...执行写入操作...

    // 释放写入锁
    rwlock.ExitWriteLock();
}
```

这会产生数据争用问题，因为在你释放读取锁和获取写入锁之间，另一个`Task`可能已经修改了共享数据，从而改变了你之前检查的条件。这种方法只有在只有一个`Task`能够修改共享数据时才有效。如果确实如此，使用可升级锁不会带来性能影响，因为不会有其他升级请求与之竞争。

## 使用并发集合

共享数据最常见的方式之一是通过集合类。通常，你会希望使用`Task`来并行处理集合中的内容，或者使用集合来收集`Task`产生的结果。在`Task`之间共享集合会产生与其他类型共享相同的数据争用问题。

清单 3-17 演示了一个集合数据争用问题。一个包含 1000 个元素的`System.Collections.Generic.Queue<int>`由十个`Task`处理。当集合中仍有元素时，`Task`会移除第一个元素并递增计数器，该计数器使用互锁操作进行同步。

*清单 3-17. 共享集合的数据争用*

```csharp
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_17 {
    class Listing_17 {
        static void Main(string[] args) {
            // 创建一个共享集合
            Queue<int> sharedQueue = new Queue<int>();

            // 向集合中填充待处理元素
            for (int i = 0; i < 1000; i++) {
                sharedQueue.Enqueue(i);
            }

            // 定义已处理元素数量的计数器
            int itemCount = 0;

            // 创建任务来处理列表
```

```csharp
Task[] tasks = new Task[10];

for (int i = 0; i < tasks.Length; i++) {
    // 创建新任务
    tasks[i] = new Task(() => {
        while (sharedQueue.Count > 0) {
            // 从队列中取出一个元素
            int item = sharedQueue.Dequeue();
            // 增加已处理元素计数
            Interlocked.Increment(ref itemCount);
        }
    });
    // 启动新任务
    tasks[i].Start();
}

// 等待所有任务完成
Task.WaitAll(tasks);

// 报告已处理的元素数量
Console.WriteLine("已处理元素数: {0}", itemCount);

// 等待输入后退出
Console.WriteLine("按回车键结束");
Console.ReadLine();
```

该示例引发了两种数据争用。第一种是计数器值超过 1,000，这是因为 `Queue.Dequeue()` 方法中的步骤未同步，导致多个任务多次从队列头部读取相同的值。第二种是 `System.InvalidOperationException` 异常，当队列为空时调用 `Queue.Dequeue()` 会抛出该异常；这是因为检查队列中是否还有元素（`sharedQueue.Count > 0`）与从队列中取出元素（`sharedQueue.Dequeue()`）这两个操作未在临界区内受到保护。

.NET Framework 中有三种集合类型，每种类型都需要采用不同的方法来实现安全共享。

## 使用 .NET 4 并发集合类

.NET 4 在 `System.Collections.Concurrent` 命名空间中包含一组集合类。这些类类型安全，并使用本章前面介绍的轻量级同步原语进行同步。在并行编程中需要共享集合时，应使用新的并发集合类，因为类型安全与轻量级同步的结合使其既安全又高效。表 3-5 总结了四种并发集合类，后续章节将详细介绍每个类。

> **注意** 还有第五个并发集合类 `BlockingCollection`。我们将在下一章讨论这个类。

*表 3-5. 并发集合类*

| 问题 | 解决方案 | 清单 |
|---------|----------|---------|
| 安全地按先进先出方式收集数据。 | 使用 `System.Threading.Tasks.ConcurrentQueue` 类。 | 3-18 |
| 安全地按先进后出方式收集数据。 | 使用 `System.Threading.Tasks.ConcurrentStack` 类。 | 3-19 |
| 安全地按无序方式收集数据。 | 使用 `System.Threading.Tasks.ConcurrentBag` 类。 | 3-20 |
| 安全地收集键值对。 | 使用 `System.Threading.Tasks.ConcurrentDictionary` 类。 | 3-21 |

> **提示** 每个并发集合类都实现了一组有用的扩展方法，从返回集合中元素数量的 `Count()` 方法，到计算平均值或搜索元素的方法。详情请参阅 .NET Framework 文档。

### ConcurrentQueue

`ConcurrentQueue` 类实现了一个先进先出（FIFO）队列，这意味着当你从队列中取出元素时，会按照它们被添加的顺序获取。要将元素放入 `ConcurrentQueue`，请调用 `Enqueue()` 方法。要取出队列中的第一个元素，请调用 `TryDequeue()`；要获取队列中的第一个元素但不取出它，请调用 `TryPeek()`。

`TryDequeue()` 和 `TryPeek()` 接受一个由 `out` 关键字修饰的集合类型参数，并返回一个 `bool` 结果。如果结果为 `true`，则该参数将包含数据元素。如果结果为 `false`，则无法获取数据元素。清单 3-18 展示了如何使用 `ConcurrentQueue` 类解决清单 3-17 中演示的数据争用问题。

*清单 3-18. 使用 ConcurrentQueue 类*

```csharp
using System;
using System.Collections.Concurrent;
```