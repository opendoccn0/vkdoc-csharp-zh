# 第 4 章 ■ 协调任务

```csharp
class BankAccount {
    public int Balance {
        get;
        set;
    }
}
```

```csharp
class Listing_03 {
    static void Main(string[] args) {
        Task<BankAccount> rootTask = new Task<BankAccount>(() => {
            // 创建一个新的银行账户
            BankAccount account = new BankAccount();
            // 进入循环
            for (int i = 0; i < 1000; i++) {
                // 增加账户余额
                account.Balance++;
            }
            // 返回银行账户
            return account;
        });

        // 创建第二代任务，将前驱任务的余额翻倍
        Task<int> continuationTask1
            = rootTask.ContinueWith<int>((Task<BankAccount> antecedent) => {
                Console.WriteLine("中间余额 1: {0}", antecedent.Result.Balance);
                return antecedent.Result.Balance * 2;
            });

        // 创建第三代任务，打印结果
        Task continuationTask2
            = continuationTask1.ContinueWith((Task<int> antecedent) => {
                Console.WriteLine("最终余额 1: {0}", antecedent.Result);
            });

        // 一步创建第二代和第三代任务
        rootTask.ContinueWith<int>((Task<BankAccount> antecedent) => {
            Console.WriteLine("中间余额 2: {0}", antecedent.Result.Balance);
            return antecedent.Result.Balance / 2;
        }).ContinueWith((Task<int> antecedent) => {
            Console.WriteLine("最终余额 2: {0}", antecedent.Result);
        });

        // 启动任务
        rootTask.Start();

        // 等待输入后退出
        Console.WriteLine("按回车键结束");
        Console.ReadLine();
    }
}
```

## 创建选择性延续

默认情况下，当先行`Task`完成时，延续`Tasks`会自动被调度。我们可以通过在使用`Task.ContinueWith()`方法时指定`System.Threading.Tasks.TaskContinuationOptions`枚举的值，来选择性地调度延续。表 4-2 详细列出了该枚举的值。

*表 4-2. `System.Threading.Tasks.TaskContinuationOptions`枚举的关键值*

| 枚举值 | 描述 |
| --- | --- |
| `None` | 相当于不指定任何值；即延续将在先行任务完成时被调度执行。 |
| `OnlyOnRanToCompletion` | 如果先行任务成功完成（即未被取消且未引发未处理的异常），则调度延续。 |
| `NotOnRanToCompletion` | 如果先行任务被取消或引发了未处理的异常，则调度延续。 |
| `OnlyOnFaulted` | 如果先行任务引发了未处理的异常，则调度延续。 |
| `NotOnFaulted` | 如果先行任务未引发未处理的异常，则调度延续。 |
| `OnlyOnCancelled` | 如果先行任务被取消，则调度延续。 |
| `NotOnCancelled` | 如果先行任务未被取消，则调度延续。 |

清单 4-4 演示了如何使用`OnlyOnFaulted`和`NotOnFaulted`值。先行`Task`中包含一条会引发`System.Exception`的代码语句。如果该语句被注释掉，则第二个延续`Task`会在先行任务完成时被调度。如果该行保持激活状态，则会引发`Exception`，并且第一个延续`Task`会被调度。

*清单 4-4. 基于异常的延续*

```csharp
using System;
using System.Threading.Tasks;

namespace Listing_04 {
    class Listing_04 {
        static void Main(string[] args) {
            // 创建第一代任务
            Task firstGen = new Task(() => {
                Console.WriteLine("来自第一代任务的消息");
                // 注释掉此行以停止故障
                throw new Exception();
            });

            // 创建第二代任务——仅在发生异常时运行
            Task secondGen1 = firstGen.ContinueWith(antecedent => {
                // 输出包含前驱异常的消息
                Console.WriteLine("前驱任务出错，异常类型为: {0}", antecedent.Exception.GetType());
            }, TaskContinuationOptions.OnlyOnFaulted);

            // 创建第二代任务——仅在无异常时运行
            Task secondGen2 = firstGen.ContinueWith(antecedent => {
                Console.WriteLine("前驱任务未出错");
            }, TaskContinuationOptions.NotOnFaulted);

            // 启动第一代任务
            firstGen.Start();

            // 等待输入后再退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

> **提示** 仅在 `OnlyOnFaulted` 条件下运行的延续任务会读取前驱任务的 `Exception` 属性。如果不是这样，异常将保持未处理状态。有关延续链中异常的更多信息，请参阅“处理异常”部分。

## 创建多对一和任意对一的延续

到目前为止，我们看到的延续都是一对一或一对多的；也就是说，一个前驱任务有一个或多个延续任务。你还可以使用 `System.Threading.Tasks.TaskFactory` 类的 `ContinueWhenAll()` 和 `ContinueWhenAny()` 方法执行多对一的延续。

你可以通过静态属性 `Task.Factory` 获取 `TaskFactory` 的实例。

`ContinueWhenAll()` 和 `ContinueWhenAny()` 方法都接受一个 `Tasks` 数组作为参数。

`ContinueWhenAll()` 会安排一个延续任务，当数组中的所有 `Tasks` 都完成时执行；而 `ContinueWhenAny()` 会安排一个延续任务，当数组中的任意一个 `Task` 完成时执行。清单 4-5 演示了一个简单的多任务延续，应用于上一章中的隔离示例。

*清单 4-5. 多任务延续*

```csharp
using System;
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
            // 创建银行账户实例
            BankAccount account = new BankAccount();

            // 创建一个任务数组
            Task<int>[] tasks = new Task<int>[10];

            for (int i = 0; i < 10; i++) {
                // 创建一个新任务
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
            }

            // 设置一个多任务延续
            Task continuation = Task.Factory.ContinueWhenAll<int>(tasks, antecedents => {
                // 遍历并汇总各个余额
                foreach (Task<int> t in antecedents) {
                    account.Balance += t.Result;
                }
            });

            // 启动前驱任务
            foreach (Task t in tasks) {
                t.Start();
            }

            // 等待延续任务完成
            continuation.Wait();

            // 输出计数值
            Console.WriteLine("预期值 {0}, 余额: {1}", 10000, account.Balance);

            // 等待输入后再退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

在该清单中，有十个前驱`Task`，每个都更新自己独立的隔离银行账户余额。`TaskFactory.ContinueWhenAll()`方法用于创建一个多任务延续，该延续会在所有前驱任务完成时被调度执行。在清单 4-5 中，延续`Task`读取每个前驱`Task`的`Result`属性，并将其累加到账户余额中。

### `ContinueWhenAll()`方法的语法

如果使用 lambda 表达式，`ContinueWhenAll()`方法的语法会略显笨拙，因为前置`Task`数组出现了两次：一次作为方法的第一个参数，另一次作为 lambda 表达式的输入。

`ContinueWhenAll()`语法的另一个奇特之处在于指定前置`Task`结果以及后续`Task`所需结果的方式。其格式如下：

```
Task<TAType>[] antecedents;
Task<TCType> continuation;
continuation = Task<TCType>.Factory.ContinueWhenAll<TAType>(antecedents, antecedentsParam => {
    ... task body...
});
```

[www.it-ebooks.info](http://www.it-ebooks.info/)