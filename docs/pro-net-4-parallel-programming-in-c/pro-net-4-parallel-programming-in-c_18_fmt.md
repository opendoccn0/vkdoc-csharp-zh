# 第 3 章：共享数据

## 不可变性

```csharp
class Listing_02 {
    static void Main(string[] args) {

        // 创建一个默认余额的银行账户
        ImmutableBankAccount bankAccount1 = new ImmutableBankAccount();
        Console.WriteLine("账户号码: {0}, 账户余额: {1}",
            ImmutableBankAccount.AccountNumber, bankAccount1.Balance);

        // 创建一个有初始余额的银行账户
        ImmutableBankAccount bankAccount2 = new ImmutableBankAccount(200);
        Console.WriteLine("账户号码: {0}, 账户余额: {1}",
            ImmutableBankAccount.AccountNumber, bankAccount2.Balance);

        // 等待输入后退出
        Console.WriteLine("按回车键结束");
        Console.ReadLine();
    }
}
```

不可变性在 C# 中并非广泛使用的解决方案，因为无法更改数据值是一个巨大的限制。在清单 3-2 中，我们最终得到了一个余额可读但不可更改的银行账户。然而，不可变性对于在可安全地在 `Task` 之间共享的不可变引用数据和必须使用不同技术保护的可变 `Task` 数据之间建立清晰界限非常有用。

> **提示** 请参阅本章末尾“理解常见问题及其原因”一节中的“意外的不可变性”示例，了解误用不可变性如何导致问题。

## 隔离执行

隔离通过为每个参与者提供各自的数据片段来解决共享数据问题。如果聚会上每个人都有自己的蛋糕，就无需共享。

我们可以使用第 2 章中描述的接受状态对象的重载构造函数，为 `Task` 提供隔离数据。清单 3-3 更新了我们简单的银行账户示例，使用了隔离。每个 `Task` 在创建时都会获得当前余额作为状态对象。数据是隔离的，因为每个 `Task` 只修改自己版本的余额。当所有 `Task` 完成后，我们读取结果并将其合并，以准确更新银行账户。

### 清单 3-3. 按约定隔离

```csharp
using System;
using System.Threading.Tasks;

namespace Listing_03 {
    class BankAccount {
        public int Balance {
            get;
            set;
        }
    }

    class Listing_03 {
        static void Main(string[] args) {

            // 创建银行账户实例
            BankAccount account = new BankAccount();

            // 创建任务数组
            Task<int>[] tasks = new Task<int>[10];

            for (int i = 0; i < 10; i++) {
                // 创建新任务
                tasks[i] = new Task<int>((stateObject) => {
                    // 获取状态对象
                    int isolatedBalance = (int)stateObject;

                    // 进入循环，进行 1000 次余额更新
                    for (int j = 0; j < 1000; j++) {
                        // 更新余额
                        isolatedBalance++;
                    }

                    // 返回更新后的余额
                    return isolatedBalance;
                }, account.Balance);

                // 启动新任务
                tasks[i].Start();
            }

            // 从每个任务获取结果并累加到余额中
            for (int i = 0; i < 10; i++) {
                account.Balance += tasks[i].Result;
            }

            // 输出计数值
            Console.WriteLine("期望值 {0}, 余额: {1}",
                10000, account.Balance);

            // 等待输入后退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

清单 3-3 中没有数据竞争，因为 `Task` 只关心自己本地的余额版本。这是一个*按约定隔离*的示例：代码编写方式使得 `Task` 在隔离状态下工作，但这种隔离并非由 .NET 运行时强制执行；我们必须注意确保 `Task` 不会错误地共享数据。

.NET 提供了 `System.Threading.ThreadLocal` 类，它创建了由 .NET Framework *强制*执行的隔离。`ThreadLocal` 代表一种特殊的数据，称为线程本地存储（TLS），其中单个 `ThreadLocal` 会导致访问该数据的每个线程获得自己的隔离实例。

TLS 可能有点难以理解，但可以这样思考——当我们声明一个 `ThreadLocal` 来保存，比如一个字符串时，我们进行以下调用：

`ThreadLocal<string> isolatedData = new ThreadLocal<string>();`

想象一下，.NET Framework 在后台创建了一个 `Dictionary<Thread, string>`，每当我们调用 `ThreadLocal.Value` 属性来获取或设置隔离数据值时，框架会将其转换为对 `Dictionary` 的查询，这样我们只能读取或写入与当前线程关联的值，并且每个线程都有自己的值。

TLS 实际上并不使用 `Dictionary`，但想象它使用有助于理解这个不寻常的概念。需要记住的重要一点是，每个线程都有自己的隔离数据值，并且不能读取或写入属于任何其他线程的值。

现在，请注意我们讨论的是线程而不是 `Task`，并且从第 1 章中记得，单个线程可用于执行多个 `Task`。为了确保使用 `Task` 时获得预期结果，请确保在 `Task` 主体开始时设置 `ThreadLocal.Value` 属性。清单 3-4 展示了 `ThreadLocal` 在我们简单的银行账户程序中的使用，隔离数据值在 `Task` 主体开始时设置。

### 清单 3-4. 使用 TLS

```
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_04 {
    class BankAccount {
        public int Balance {
            get;
            set;
        }
    }

    class Listing_04 {
        static void Main(string[] args) {

            // 创建银行账户实例
            BankAccount account = new BankAccount();

            // 创建任务数组
            Task<int>[] tasks = new Task<int>[10];

            // 创建线程本地存储
            ThreadLocal<int> tls = new ThreadLocal<int>();

            for (int i = 0; i < 10; i++) {
                // 创建新任务
                tasks[i] = new Task<int>((stateObject) => {

                    // 获取状态对象并使用它来设置 TLS 数据
                    tls.Value = (int)stateObject;

                    // 进入循环，进行 1000 次余额更新
                    for (int j = 0; j < 1000; j++) {
                        // 更新 TLS 余额
                        tls.Value++;
                    }

                    // 返回更新后的余额
                    return tls.Value;
                }, account.Balance);

                // 启动新任务
                tasks[i].Start();
            }

            // 从每个任务获取结果并累加到余额中
            for (int i = 0; i < 10; i++) {
                account.Balance += tasks[i].Result;
            }

            // 输出计数值
            Console.WriteLine("期望值 {0}, 余额: {1}",
                10000, account.Balance);

            // 等待输入后退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

尽管我们只创建了一个 `ThreadLocal<int>` 实例，但每个 `Task` 都能够使用状态对象初始化自己的数据隔离实例，并执行更新而无需担心数据竞争。`ThreadLocal` 提供了一个重载构造函数，以便您可以提供一个工厂委托来初始化隔离数据值。这个工厂委托是延迟初始化的，这意味着它直到 `Task` 首次调用 `ThreadLocal.Value` 属性时才会被调用。

在使用 TLS（或 C# 中的其他地方）进行惰性初始化时要小心；它可能会让你出错。工厂委托在变量首次被访问之前不会被调用，因此你所依赖的任何其他数据在那之前都不会被读取。还要记住，TLS 是基于线程而非 `Task` 工作的，因此值工厂只会在某个线程首次执行你的某个 `Task` 时被调用。请看清单 3-5，它展示了一个不明智的值工厂使用方式。

*清单 3-5. 一个产生意外结果的 TLS 值工厂*

```
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_05 {
    class BankAccount {
        public int Balance {
            get;
            set;
        }
    }

    class Listing_05 {
        static void Main(string[] args) {
            // create the bank account instance
            BankAccount account = new BankAccount();

            // create an array of tasks
            Task<int>[] tasks = new Task<int>[10];

            // create the thread local storage
            ThreadLocal<int> tls = new ThreadLocal<int>(() => {
                Console.WriteLine("Value factory called for value: {0}",
                account.Balance);
                return account.Balance;
            });

            for (int i = 0; i < 10; i++) {
                // create a new task
                tasks[i] = new Task<int>(() => {
                    // enter a loop for 1000 balance updates
                    for (int j = 0; j < 1000; j++) {
                        // update the TLS balance
                        tls.Value++;
                    }

                    // return the updated balance
                    return tls.Value;
                });

                // start the new task
                tasks[i].Start();
            }

            // get the result from each task and add it to
            // the balance
            for (int i = 0; i < 10; i++) {
                account.Balance += tasks[i].Result;
            }

            // write out the counter value
            Console.WriteLine("Expected value {0}, Balance: {1}", 10000, account.Balance);

            // wait for input before exiting
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

运行清单 3-5 会产生以下结果：

```
Value factory called for value: 0
Value factory called for value: 0
Value factory called for value: 0
Value factory called for value: 0
Expected value 10000, Balance: 29000
Press enter to finish
```

我们启动了十个`Task`，但值工厂只被调用了四次来初始化 TLS。你能猜到为什么吗？是的，代码运行在一台四核机器上，四个线程被用来执行这十个`Task`。结果，一个`Task`的最终余额被带到了另一个`Task`的初始余额中，最终我们得到了一个意外的总余额。如果谨慎使用，TLS 可以是一种有用的技术，但也会让粗心的人出错。

## 同步执行

如果说顺序执行意味着是派对上唯一的人，不可变性是拥有一个塑料蛋糕，隔离性是给每个人自己的蛋糕，那么同步性就是有很多客人和一个蛋糕，并请你的玛蒂尔达姑婆让每个人都表现得礼貌。玛蒂尔达通过让客人们轮流并友好相处，确保每个人都分到一块蛋糕。

同步性意味着让`Task`轮流执行，通过序列化对共享数据的访问来避免竞态，通常在任何给定时间只允许一个`Task`访问共享数据（尽管还有其他选项，我们将在第 4 章中介绍）。

理解同步性的两个关键要素是临界区和同步原语。用派对的术语来说，临界区就是蛋糕，或者是我们想要控制访问以避免问题的东西。同步原语扮演了姑婆的角色，或者说是我们强制执行秩序和礼貌的方式。

### 定义临界区

*临界区*是一个或多个 C# 语句，我们希望序列化对其的访问，以避免数据竞态。对于清单 3-1 中的银行账户示例，临界区是增加账户余额的语句，如下面的片段所示：

```
for (int j = 0; j < 1000; j++) {
    // update the balance
    account.Balance = account.Balance + 1; // <-- critical region
}
```

当然，更复杂的程序会有更大、更复杂的临界区。而且类可以有多个临界区。想象一下，我们为简单的`BankAccount`类型添加了读取和更新余额的新方法。我们必须序列化对*每个*方法内部语句的访问，并且还要*跨*方法进行序列化，这样调用一个方法的`Task`就不会与调用另一个方法的`Task`发生数据竞态。如果临界区的概念不能立即理解，请不要担心；本章以及本书其余部分中有大量示例会帮助你理解。

### 定义同步原语

*同步原语*是一种特殊的数据类型，用于协调`Task`对临界区（从而对共享数据）的访问。一个`Task`在其工作过程中到达需要访问临界区的点。该`Task`向同步原语检查临界区是否已被使用。如果临界区空闲，则它继续执行代码语句。如果另一个`Task`已经在使用临界区，则新到达的`Task`会被要求等待。当使用临界区的`Task`完成时，它会通知同步原语它已完成，以便允许另一个`Task`继续执行。

当一个原语授予对临界区的访问权限时，该`Task`被称为*获取*或*持有*锁。当一个`Task`通知原语它正在离开临界区时，它被称为*释放*或*退出*锁。

.NET Framework 中有三种同步原语：

- 轻量级原语

- 重量级（经典）原语

- 等待句柄

随着 .NET 4 的发布，微软引入了一些新的*轻量级*原语，之所以这样称呼，是因为它们比等效的经典线程类实现得更高效。它们只能在一个应用程序域内提供同步，但由于这通常是程序员所需要的，你会发现你最常使用这些原语。

*重量级*线程原语自 .NET 早期版本就已存在，并已广泛用于经典的 .NET 线程模型。它们的性能不如轻量级原语，但可以跨应用程序域使用。

*等待句柄*使用 Windows 操作系统的一个特性，可用于提供进程间的同步。等待句柄通常用于协调`Task`（我们将在下一章详细讨论），但它们也可以用于避免数据竞态。它们还可以用于提供跨不同进程的同步。

> **注意** 这条注释是特别针对你们这些注重细节的读者的。从第 1 章你们知道，任务是由线程执行的。.NET 同步原语实际上是在线程级别操作的，但由于线程在执行`Task`，我们将把同步讨论为在任务级别操作。这没有实际区别，并且将所有内容保持在任务级别可以使示例更清晰。

掌握同步是并行编程中最具挑战性的方面之一，每个人都会在某个时候遇到问题。当你遇到问题（几乎肯定会遇到）时，停下来思考你想要实现的目标，并问自己几个问题。我是否选择了正确的同步原语？我是否正确使用了它？十有八九，问题都可以从这两个问题的答案中找到。

## 明智地使用同步

在介绍不同的同步原语之前，让我先提出一些建议，如果你想编写有效的并行程序，应该考虑这些建议：

- 不要同步过多。

- 不要同步过少。

- 选择最轻量的工具来完成工作。

- 不要编写自己的同步原语。

[www.it-ebooks.info](http://www.it-ebooks.info/)