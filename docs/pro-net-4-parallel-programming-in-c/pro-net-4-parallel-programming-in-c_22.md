# 第 3 章 ■ 共享数据

*表 3-9. `System.Collections.Concurrent.ConcurrentDictionary` 的关键成员* **成员说明**

**`TryAdd(TKey, TVal)`**

尝试向集合中添加新的键值对。若添加成功，返回 `true`。

**`TryGetValue(TKey, out TVal)`**

尝试获取与指定键关联的值。若成功获取值并将其放入 `out` 参数中，返回 `true`。

**`TryRemove(TKey, out TVal)`**

尝试从集合中移除键值对。值将被放入 `out` 参数中。若成功移除键值对，返回 `true`。

**`TryUpdate(TKey, TVal, TVal)`**

尝试更新与某个键关联的值。如果集合中当前的值等于第二个值参数，则使用第一个值参数来更新键值对。若值被成功更新，返回 `true`。

**`ContainsKey(TKey)`**

如果集合包含具有指定键的键值对，则返回 `true`。

请记住，在调用各个方法之间，集合的状态可能会发生变化。例如，如果你调用了 `ContainsKey()` 方法，然后使用你检查过的键调用 `TryGetValue()`，并不能保证该键仍然存在，因此你的方法调用可能会与另一个并行 `Task` 的方法调用交错进行。

清单 3-21 展示了如何使用 `ConcurrentDictionary` 类来实现数据隔离模式的一种变体，以允许多个 `Task` 跟踪各自的账户余额。

*清单 3-21. 使用 `ConcurrentDictionary` 类*

```
using System;
using System.Collections.Concurrent;
using System.Threading.Tasks;

namespace Listing_21 {

    class BankAccount {
        public int Balance {
            get;
            set;
        }
    }

    class Listing_21 {

        static void Main(string[] args) {

            // 创建银行账户实例
            BankAccount account = new BankAccount();

            // 创建一个共享字典
            ConcurrentDictionary<object, int> sharedDict
                = new ConcurrentDictionary<object, int>();

            // 创建任务来处理列表
            Task<int>[] tasks = new Task<int>[10];
            for (int i = 0; i < tasks.Length; i++) {

                // 将初始值放入字典
                sharedDict.TryAdd(i, account.Balance);

                // 创建新任务
                tasks[i] = new Task<int>((keyObj) => {

                    // 定义循环中使用的变量
                    int currentValue;
                    bool gotValue;

                    // 进入循环，进行 1000 次余额更新
                    for (int j = 0; j < 1000; j++) {
                        // 从字典中获取当前值
                        gotValue = sharedDict.TryGetValue(keyObj, out currentValue);
                        // 增加值并更新字典条目
                        sharedDict.TryUpdate(keyObj, currentValue + 1, currentValue);
                    }

                    // 定义最终结果
                    int result;
                    // 从字典中获取我们的结果
                    gotValue = sharedDict.TryGetValue(keyObj, out result);
                    // 如果获取到结果值，则返回
                    if (gotValue) {
                        return result;
                    } else {
                        // 没有可用的结果 - 我们遇到了问题
                        throw new Exception(
                            String.Format("键 {0} 没有可用的数据项", keyObj));
                    }

                }, i);

                // 启动新任务
                tasks[i].Start();
            }

            // 使用任务结果更新账户余额
            for (int i = 0; i < tasks.Length; i++) {
                account.Balance += tasks[i].Result;
            }

            // 输出计数值
            Console.WriteLine("期望值 {0}, 余额: {1}",
                10000, account.Balance);

            // 退出前等待输入
            Console.WriteLine("按回车键结束");
            Console.ReadLine();

        }
    }
}
```

使用第一代集合



第一代集合类是指自.NET 1.0 版本起就包含的那些类。这些类提供了两个有助于同步的特性，但两者都不理想，你应该尽可能使用新的并发集合。

第一个同步辅助方法是静态的`Synchronized`方法，它会为你的集合实例创建一个包装器。该包装器会同步集合的所有方法，类似于本章前面演示的声明式同步。清单 3-22 展示了如何对`System.Collections.Queue`使用`Synchronized`方法。

*清单 3-22. 同步一个第一代集合类*

```
using System;
using System.Collections;
using System.Threading.Tasks;

namespace Listing_22 {
    class Listing_22 {
        static void Main(string[] args) {

            // create a collection
            Queue sharedQueue = Queue.Synchronized(new Queue());

            // create tasks to process the list
            Task[] tasks = new Task[10];
            for (int i = 0; i < tasks.Length; i++) {
                // create the new task
                tasks[i] = new Task(() => {
                    for (int j = 0; j < 100; j++) {
                        sharedQueue.Enqueue(j);
                    }
                });
                // start the new task
                tasks[i].Start();
            }

            // wait for the tasks to complete
            Task.WaitAll(tasks);

            // report on the number of items enqueued
            Console.WriteLine("Items enqueued: {0}", sharedQueue.Count);

            // wait for input before exiting
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

在清单 3-22 中，`Synchronized`方法之所以有效，是因为我们用它来阻止多个入队操作发生冲突。但是，虽然每个方法都是同步的，但它不支持跨方法调用保持一致性。如果你需要对集合执行多个操作，例如检查队列中是否有元素然后移除其中一个，`Synchronized`方法将无济于事。

第二个同步辅助方法是`SyncRoot`实例成员，它返回一个对象，你可以使用该对象配合`lock`关键字执行锁定。清单 3-23 演示了`SyncRoot`的使用。

*清单 3-23. 手动同步一个第一代集合类*

```
using System;
using System.Collections;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_23 {
    class Listing_23 {
        static void Main(string[] args) {

            // create a collection
            Queue sharedQueue = new Queue();

            // populate the collection with items to process
            for (int i = 0; i < 1000; i++) {
                sharedQueue.Enqueue(i);
            }

            // define a counter for the number of processed items
            int itemCount = 0;

            // create tasks to process the list
            Task[] tasks = new Task[10];
            for (int i = 0; i < tasks.Length; i++) {
                // create the new task
                tasks[i] = new Task(() => {
                    while (sharedQueue.Count > 0) {
                        // get the lock using the collections sync root
                        lock (sharedQueue.SyncRoot) {
                            // check that there are still items
                            if (sharedQueue.Count > 0) {
                                // take an item from the queue
                                int queueElement = (int)sharedQueue.Dequeue();
                                // increment the count of items processed
                                Interlocked.Increment(ref itemCount);
                            }
                        }
                    }
                });
                // start the new task
                tasks[i].Start();
            }

            // wait for the tasks to complete
            Task.WaitAll(tasks);

            // report on the number of items processed
            Console.WriteLine("Items processed: {0}", itemCount);

            // wait for input before exiting
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

在清单 3-23 中，我们对`Count`属性进行了两次调用：一次是为了保持`Task`主体运行，另一次是为了在我们获得对临界区的独占访问后，检查队列中是否还有元素。



我们需要第二次调用，因为与并发类不同，第一代集合并非设计用于处理交错的并行请求。在`Task`之间共享第一代集合时，你必须在临界区内编写额外的检查，或者捕获当状态不一致时（例如，尝试从空队列出队）会抛出的异常。

第一代集合的另一个问题是它们不是类型安全的。我们必须将`Dequeue()`方法的结果强制转换为`int`，并处理如果集合中添加了`int`以外的类型时引发的异常。

### 使用泛型集合

泛型集合是来自`System.Collections.Generic`命名空间的集合。这些集合是类型安全的，但不提供同步支持。在共享这些类时，你必须使用本章前面描述的同步原语之一。尽可能使用并发集合。

## 常见问题及其原因

在`Task`之间安全地共享数据是并行编程中最容易出错的一个方面。当你逐渐掌握并行编程的细微差别并努力在性能与安全性之间取得平衡时，几乎肯定会犯错。本节描述并演示了四个最常见的问题，希望你能在问题出现时更快地确定其原因。

### 意外的可变性

被假定为不可变的类型，是由其状态被另一个`Task`改变的可变类型构建而成的。从状态改变发生的那一刻起，程序就会出现意外且不一致的结果。

#### 解决方案

对于“意外的可变性”反模式，没有程序化的解决方案。避免此问题的唯一方法是检查你所依赖的所有不可变类型的字段修饰符，以确保它们不能被更改。

#### 示例

C# 并不强制复杂类型的不可变性；可以将字段声明为`readonly`，但仍然可以修改分配给它的类型实例的成员。例如，下面的清单展示了`MyImmutableType`类型，它声明了一个`MyReferenceData`类型的`readonly`字段。`MyReferenceData`的`PI`字段不是`readonly`的，并且被程序的主线程更改，导致计算错误。

```
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Mistaken_Immutability {
    class MyReferenceData {
        public double PI = 3.14;
    }

    class MyImmutableType {
        public readonly MyReferenceData refData = new MyReferenceData();
        public readonly int circleSize = 1;
    }

    class MistakenImmutability {
        static void Main(string[] args) {
            // 创建不可变类型的新实例
            MyImmutableType immutable = new MyImmutableType();

            // 创建取消令牌源
            CancellationTokenSource tokenSource = new CancellationTokenSource();

            // 创建一个任务，用于计算半径为 1 的圆的周长并检查结果
            Task task1 = new Task(() => {
                while (true) {
                    // 执行计算
                    double circ = 2 * immutable.refData.PI * immutable.circleSize;
                    Console.WriteLine("周长: {0}", circ);

                    // 检查是否发生突变
                    if (circ == 4) {
                        // 已发生突变 - 跳出循环
                        Console.WriteLine("检测到突变");
                        break;
                    }

                    // 暂停片刻
                    tokenSource.Token.WaitHandle.WaitOne(250);
                }
            }, tokenSource.Token);

            // 启动任务
            task1.Start();

            // 等待，让任务开始工作
            Thread.Sleep(1000);

            // 执行突变
            immutable.refData.PI = 2;

            // 等待任务完成
            task1.Wait();

            // 退出前等待输入
        }
    }
}
```



`Console.WriteLine("Press enter to finish");`

`Console.ReadLine();`

`}`

`}`

`}`

### 多重锁

在多重锁场景中，多个临界区会修改同一份共享数据，并且每个临界区都有自己的锁或同步原语。虽然每个临界区的访问是同步的，但由于缺乏全局协调，仍然可能发生数据争用。

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 第 3 章 ■ 共享数据

#### 解决方案

确保每个进入临界区的`Task`都使用相同的引用来获取同步锁。

#### 示例

以下示例展示了使用两个锁来同步访问同一共享数据（本例中为银行账户余额）的临界区。程序创建了十个`Task`，分为两组，每组五个：第一组成员使用一个锁来同步余额更新，第二组则使用另一个锁。

```
using System;
using System.Threading.Tasks;

namespace Multiple_Locks {

    class BankAccount {
        public int Balance {
            get;
            set;
        }
    }

    class Multiple_Locks {

        static void Main(string[] args) {

            // 创建银行账户实例
            BankAccount account = new BankAccount();

            // 创建两个锁对象
            object lock1 = new object();
            object lock2 = new object();

            // 创建任务数组
            Task[] tasks = new Task[10];

            // 创建五个使用第一个锁对象的任务
            for (int i = 0; i < 5; i++) {
                // 创建新任务
                tasks[i] = new Task(() => {
                    // 进入循环，执行 1000 次余额更新
                    for (int j = 0; j < 1000; j++) {
                        lock (lock1) {
                            // 更新余额
                            account.Balance++;
                        }
                    }
                });
            }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 第 3 章 ■ 共享数据

```
            // 创建五个使用第二个锁对象的任务
            for (int i = 5; i < 10; i++) {
                // 创建新任务
                tasks[i] = new Task(() => {
                    // 进入循环，执行 1000 次余额更新
                    for (int j = 0; j < 1000; j++) {
                        lock (lock2) {
                            // 更新余额
                            account.Balance++;
                        }
                    }
                });
            }

            // 启动所有任务
            foreach (Task task in tasks) {
                task.Start();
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

### 锁获取顺序

如果在嵌套代码块中获取多个锁，但在两个或更多临界区中以不同顺序获取，则可能遇到锁获取顺序问题。以下代码片段演示了嵌套块：

```
lock (lockObj1) {
    lock (lockObj2) {
        ...临界区...
    }
}
```

如果重复这种嵌套获取方式来保护另一个临界区，但未按相同顺序获取锁（即先获取`lockObj2`再获取`lockObj1`），就会产生潜在的死锁，导致两个`Task`（或任何希望获取其中任一锁的其他`Task`）都无法继续执行。

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 第 3 章 ■ 共享数据

#### 解决方案

如果使用基于等待句柄的原语，最佳解决方案是采用本章“获取多个锁”一节中演示的`WaitAll()`方法。该方法能一步获取多个等待句柄上的锁，从而避免死锁。

如果使用其他类型的原语，唯一的解决方案是确保始终以相同顺序获取锁。一个简单的技巧是按顺序命名原语实例（如`lock1`、`lock2`等），并始终先获取编号最小的锁。确保代码中不重复使用原语实例名称，比调试死锁要容易得多。

#### 示例



以下示例创建了两个与`lock`关键字配合使用的对象。创建了两个`Task`，它们分别获取其中一个锁，等待 500 毫秒，然后获取第二个锁。每个`Task`的锁获取顺序不同，因此会发生死锁。

```
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Lock_Acquisition_Order {
    class Lock_Acquisition_Order {
        static void Main(string[] args) {
            // create two lock objects
            object lock1 = new object();
            object lock2 = new object();

            // create a task that acquires lock 1
            // and then lock 2
            Task task1 = new Task(() => {
                lock (lock1) {
                    Console.WriteLine("Task 1 acquired lock 1");
                    Thread.Sleep(500);
                    lock (lock2) {
                        Console.WriteLine("Task 1 acquired lock 2");
                    }
                }
            });

            // create a task that acquires lock 2
            // and then lock 1
            Task task2 = new Task(() => {
                lock (lock2) {
                    Console.WriteLine("Task 2 acquired lock 2");
                    Thread.Sleep(500);
                    lock (lock1) {
                        Console.WriteLine("Task 2 acquired lock 1");
                    }
                }
            });

            // start the tasks
            task1.Start();
            task2.Start();

            // wait for input before exiting
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

### 孤立锁

.NET 同步原语要求您显式地获取和释放锁。孤立锁是指已被获取，但由于异常或编程不良而永远不会被释放的锁。

由于锁从未被释放，任何尝试获取该锁的`Task`都将无限期等待。

#### 解决方案

确保在释放锁之前不要从方法返回，并通过在`try...catch...finally`序列的`finally`块中释放锁来处理异常。或者，使用`lock`关键字（尽管与轻量级同步原语相比，其性能可能较差）。

#### 示例

以下示例使用`Mutex`演示孤立锁。第一个创建的`Task`反复获取和释放`Mutex`。第二个`Task`获取`Mutex`，然后抛出异常，因此`Mutex`从未被释放。第一个`Task`在等待获取`Mutex`时发生死锁，无法继续执行。即使第二个`Task`已完成且其异常已被处理，`Mutex`仍然保持孤立状态。

```
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Orphaned_Locks {
    class Orphaned_Locks {
        static void Main(string[] args) {
            // create the sync primitive
            Mutex mutex = new Mutex();

            // create a cancellation token source
            CancellationTokenSource tokenSource = new CancellationTokenSource();

            // create a task that acquires and releases the mutex
            Task task1 = new Task(() => {
                while (true) {
                    mutex.WaitOne();
                    Console.WriteLine("Task 1 acquired mutex");
                    // wait for 500ms
                    tokenSource.Token.WaitHandle.WaitOne(500);
                    // exit the mutex
                    mutex.ReleaseMutex();
                    Console.WriteLine("Task 1 released mutex");
                }
            }, tokenSource.Token);

            // create a task that acquires and then abandons the mutex
            Task task2 = new Task(() => {
                // wait for 2 seconds to let the other task run
                tokenSource.Token.WaitHandle.WaitOne(2000);
                // acquire the mutex
                mutex.WaitOne();
                Console.WriteLine("Task 2 acquired mutex");
                // abandon the mutex
                throw new Exception("Abandoning Mutex");
            }, tokenSource.Token);

            // start the tasks
            task1.Start();
            task2.Start();

            // put the main thread to sleep
            tokenSource.Token.WaitHandle.WaitOne(3000);

            // wait for task 2
            try {
                task2.Wait();
            } catch (AggregateException ex) {
                ex.Handle((inner) => {
                    Console.WriteLine(inner);
                    return true;
                });
            }
        }
    }
}
```



[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 3 章 ■ 共享数据

```
// 等待输入后退出
Console.WriteLine("按回车键结束");
Console.ReadLine();
}
}
}
```

**总结**

在本章中，我们探讨了任务间共享数据这一难题。在编写并行程序时可能遇到的问题中，这类问题最为常见。花时间确保理解数据如何在任务间共享，可以节省大量调试时间。下一章，我们将研究如何协调多个任务，以构建更复杂的并行程序。

[www.it-ebooks.info](http://www.it-ebooks.info/)

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 4 章 ■ 协调任务

*代码清单 4-1：任务延续*

```
using System;
using System.Threading.Tasks;

namespace Listing_01 {
    class BankAccount {
        public int Balance {
            get;
            set;
        }
    }

    class Listing_01 {
        static void Main(string[] args) {
            Task<BankAccount> task = new Task<BankAccount>(() => {
                // 创建一个新的银行账户
                BankAccount account = new BankAccount();
                // 进入循环
                for (int i = 0; i < 1000; i++) {
                    // 增加账户总额
                    account.Balance++;
                }
                // 返回银行账户
                return account;
            });

            task.ContinueWith((Task<BankAccount> antecedent) => {
                Console.WriteLine("最终余额: {0}", antecedent.Result.Balance);
            });

            // 启动任务
            task.Start();
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 4 章 ■ 协调任务

```
            // 等待输入后退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

### 用任务做更多事

TPL 最有用的特性之一，是能以灵活的方式协调一组`Task`的行为，从而构建复杂的并行程序。本章将介绍协调任务的主要方法。

前两种方法是*任务延续*和*子任务*。延续允许你创建按顺序执行的`Task`链。子任务在另一个`Task`的主体中运行，让你能将工作分解成更小的部分，以增加并发性。代码清单 4-1 演示了一个简单的任务延续。

我们还将基于前一章的内容，应用你学到的同步知识；有一些高级同步原语可用于管理`Task`之间的交互。本章将描述这些原语，并展示如何使用它们。

许多并行程序的核心构建块是并行生产者/消费者模式，该模式中一组`Task`创建项目，然后由另一组`Task`处理这些项目。你会反复使用这个模式。.NET Framework 包含一个类，使得实现该模式变得非常简单，本章将展示如何创建和定制这一重要的编程模型——如果你只打算仔细阅读本章的一部分，那就读这一部分吧。

本章最后将展示如何实现自定义任务调度器。任务调度器负责接收你创建的`Task`，并让支撑 TPL 的经典线程来执行它们。这是本书中唯一涉及经典线程的部分，你需要了解它们的工作原理才能跟上。但这完全是一个可选（且高级）的主题。你可以在没有任何线程经验的情况下使用默认的 TPL 任务调度器，事实上，这正是我推荐的做法。

### 使用任务延续

任务延续允许你创建按顺序执行的`Task`链，因此当链中的一个`Task`完成时，下一个`Task`就开始执行。

在简单的延续中，链中的每个`Task`后面都跟着另一个`Task`，这虽然有用，但作用有限。延续的真正威力体现在多任务延续和选择性延续上。

*多任务延续*在一个任务完成时调度多个`Task`，或者在多个任务完成时调度一个`Task`。它们创造了细粒度并行的可能性，使得原本在较大`Task`主体中顺序执行的步骤现在可以并行执行。*选择性延续*允许你根据链中前一个`Task`的状态来调度`Task`，从而创建复杂但自然的`Task`集合，以表示复杂的应用程序状态。

以下各节将基于前一章所学内容（如表 4-1 所总结），展示如何创建和管理不同类型的延续。

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 4 章 ■ 协调任务

*表 4-1：任务延续*

| 问题 | 解决方案 | 代码清单 |
| --- | --- | --- |
| 创建简单延续。 | 对每个`Task`延续使用`Task.ContinueWith()`方法。 | 4-1 和 4-2 |
| 创建选择性延续。 | 使用`Task.ContinueWith()`方法，并指定`TaskContinuationOptions`枚举中的一个值。 | 4-4 |
| 创建多对一和任意对一延续。 | 使用`TaskFactory.ContinueWhenAll()`和`Task.Factory.ContinueWhenAny()`方法。 | 4-5 和 4-6 |
| 取消延续。 | 在使用`ContinueWith()`方法时使用`CancellationToken`，并可选择使用`TaskContinuationOptions`枚举中的`NotOnCanceled`值。 | 4-7 |
| 处理任务延续中的异常。 | 使用`TaskContinuationOptions`枚举中的`OnlyOnFaulted`和`NotOnFaulted`值进行选择性延续，或者通过在延续中处理并重新抛出异常来传播异常。 | 4-8 和 4-9 |

### 创建简单延续

本章开头的代码清单 4-1 演示了一个简单的任务延续。创建简单延续分为两步：

1. 创建一个新的`Task`实例。
2. 在新`Task`上调用`ContinueWith()`方法，并将`System.Action<Task>`委托作为方法参数传入。

> **注意** 在代码清单 4-1 及本章中，我们将使用 lambda 表达式来创建匿名`Action`委托。有关 lambda 表达式的更多信息，请参见第 2 章。

执行这些步骤会创建两个`Task`。第一个`Task`称为*前驱任务*。第二个`Task`由`ContinueWith()`方法返回，称为*延续任务*。

一旦两个`Task`都创建完毕，调用前驱任务的`Start()`方法会像往常一样调度该`Task`，并且当它完成后，会自动调度延续`Task`。请注意，我在这里使用了“调度”一词；在前驱`Task`完成和延续`Task`执行之间，可能会有其他`Task`被执行。

在代码清单 4-1 中，前驱任务递增`BankAccount`的余额，延续任务则打印出最终余额。但仔细看，你会发现一件有趣的事：前驱任务被定义为`Task<BankAccount>`，因此当`Task`完成时，其主体会返回`BankAccount`实例。

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 4 章 ■ 协调任务

`Task.ContinueWith()`方法接受一个`System.Action<Task>`参数，并利用它将前驱`Task`传递给延续任务，这意味着在延续代码中，你可以访问前驱`Task`的所有方法和属性。代码清单 4-1 利用这一特性，从前驱任务的`Result`属性中获取了`BankAccount`实例。



### 使用 `Task.ContinueWith<T>()` 创建返回结果的延续任务

使用 `Task.ContinueWith<T>()` 允许你创建返回结果的延续 `Task`，就像你在前一章中使用独立 `Task` 一样。延续的结果类型可以与前置任务的结果类型不同。清单 4-2 演示了一个延续，它从前置 `Task` 获取一个 `BankAccount` 实例，并返回 `Balance` 属性值的两倍作为自己的结果。请注意，为了从延续中获取结果，我们声明了一个 `Task<int>` 来保存 `Task.ContinueWith<int>()` 方法返回的结果，以便读取 `Result` 属性。

*清单 4-2. 使用延续任务返回结果*

```
using System;
using System.Threading.Tasks;

namespace Listing_02 {

    class BankAccount {
        public int Balance {
            get;
            set;
        }
    }

    class Listing_02 {
        static void Main(string[] args) {

            Task<BankAccount> task = new Task<BankAccount>(() => {
                // create a new bank account
                BankAccount account = new BankAccount();
                // enter a loop
                for (int i = 0; i < 1000; i++) {
                    // increment the account total
                    account.Balance++;
                }
                // return the bank account
                return account;
            });

            Task<int> continuationTask
                = task.ContinueWith<int>((Task<BankAccount> antecedent) => {
                    Console.WriteLine("Interim Balance: {0}", antecedent.Result.Balance);
                    return antecedent.Result.Balance * 2;
                });

            // start the task
            task.Start();

            Console.WriteLine("Final balance: {0}", continuationTask.Result);

            // wait for input before exiting
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

> **注意**：从 `Task.ContinueWith()` 方法返回的 `Task` 不能使用 `Task.Start()` 方法启动。它将在前置任务完成时被调度为延续任务运行。

`ContinueWith()` 方法有五个重载版本。最完整的版本接受四个参数：`ContinueWith(Action(Task), CancellationToken, TaskContinuationOptions, TaskScheduler)`。

`Action(Task)` 是任务主体，是所有方法版本必需的参数。`CancellationToken` 是可选的；详情请参阅本章后面的“取消延续”部分。

`TaskContinuationOptions` 枚举在表 4-2 中描述，允许你创建选择性延续。`TaskScheduler` 将在本章后面的“使用自定义任务调度器”部分中描述。使用较简单的重载时，`ContinuationOptions` 和 `TaskScheduler` 使用默认值，而 `CancellationToken` 被省略。

## 创建一对多延续

一个前置 `Task` 可以有多个延续；也就是说，当前置 `Task` 完成时，可以自动调度多个 `Task`。你需要为每个要创建的延续调用 `ContinueWith()`。你可以通过为每个延续再创建自己的延续来形成延续链。为此，只需在之前调用 `ContinueWith()` 返回的 `Task` 上再次调用 `ContinueWith()` 方法即可。

清单 4-3 通过银行账户示例的变体演示了多重和链式延续。前置任务创建一个 `BankAccount`，增加余额，并将其作为结果返回。创建了两个第二代延续：一个将前置任务的余额加倍，另一个将余额减半。每个第二代 `Task` 都有一个第三代延续，用于打印其前置任务的结果（在本例中为最终余额）。一组延续是分阶段构建的，而另一组则是在单个语句中创建的。

*清单 4-3. 使用多代延续*

```
using System;
using System.Threading.Tasks;

namespace Listing_03 {
```



[www.it-ebooks.info](http://www.it-ebooks.info/)

