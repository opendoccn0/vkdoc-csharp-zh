# 第 4 章 ■ 协调任务

表 4-3 展示了 `Task` 结果的主要组合，以及必须使用的 `Task` 和 `ContinueWhenAll()` 或 `ContinueWhenAny()` 的泛型版本，以便获取这些结果。

*表 4-3. 前置任务与后续任务类型调用*

| 前置任务结果 | 后续任务结果 | 泛型形式 |
|-------------------|---------------------|--------------|
| 无 | 无 | `Task.Factory.ContinueWhenAll()` / `Task.Factory.ContinueWhenAny()` |
| 无 | `TCType` | `Task<TCType>.Factory.ContinueWhenAll()` / `Task<TCType>.Factory.ContinueWhenAny()` |
| `TAType` | 无 | `Task.Factory.ContinueWhenAll<TAType>()` / `Task.Factory.ContinueWhenAny<TAType>()` |
| `TAType` | `TCType` | `Task<TCType>.Factory.ContinueWhenAll<TAType>()` / `Task<TCType>.Factory.ContinueWhenAny<TAType>()` |

`ContinueWhenAny()` 方法的工作方式与 `ContinueWhenAll()` 非常相似，区别在于后续 `Task` 会在任意一个前置 `Task` 完成后立即被调度执行。`ContinueWhenAny()` 方法的委托参数是首先完成的前置 `Task`。清单 4-6 演示了这种延续方式。一组十个前置 `Task` 使用随机数生成器等待一段时间，最先唤醒的 `Task` 完成，并成为后续 `Task` 的前置任务。

*清单 4-6. 使用 TaskFactory.ContinueWhenAny()*

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_06 {
    class Listing_06 {
        static void Main(string[] args) {
            // 创建一个任务数组
            Task<int>[] tasks = new Task<int>[10];
            // 创建一个取消令牌源
            CancellationTokenSource tokenSource = new CancellationTokenSource();
            // 创建随机数生成器
            Random rnd = new Random();

            for (int i = 0; i < 10; i++) {
                // 创建一个新任务
                tasks[i] = new Task<int>(() => {
                    // 定义睡眠间隔变量
                    int sleepInterval;
                    // 获取随机数生成器的独占访问权限并获取随机值
                    lock (rnd) {
                        sleepInterval = rnd.Next(500, 2000);
                    }
                    // 让任务线程按间隔休眠
                    tokenSource.Token.WaitHandle.WaitOne(sleepInterval);
                    // 检查当前任务是否已被取消
                    tokenSource.Token.ThrowIfCancellationRequested();
                    // 将睡眠间隔作为结果返回
                    return sleepInterval;
                }, tokenSource.Token);
            }

            // 设置一个“任意完成”的多任务延续
            Task continuation = Task.Factory.ContinueWhenAny<int>(tasks,
                (Task<int> antecedent) => {
                    // 使用前置任务结果输出一条消息
                    Console.WriteLine("第一个任务休眠了 {0} 毫秒",
                        antecedent.Result);
                });

            // 启动前置任务
            foreach (Task t in tasks) {
                t.Start();
            }

            // 等待延续任务完成
            continuation.Wait();

            // 取消其余任务
            tokenSource.Cancel();

            // 等待输入后退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

## 取消延续

上一章中介绍的针对单个 `Task` 的取消处理技术同样适用于延续操作。`Task.ContinueWith()`、`TaskFactory.ContinueWhenAll()` 和 `TaskFactory.ContinueWhenAny()` 方法都提供了接受 `CancellationToken` 的重载版本，你可以通过创建 `CancellationTokenSource` 实例来获取该令牌。

## 协调任务

`代码清单 4-7` 演示了如何取消延续操作。一个前置 `Task` 被创建，并通过 `CancellationToken` 等待句柄进行等待。当用户按下回车键时，`CancellationTokenSource` 被取消，因此前置 `Task` 也随之取消。

*代码清单 4-7. 取消延续操作*

```
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_07 {
    class Listing_07 {
        static void Main(string[] args) {

            // 创建一个取消令牌源
            CancellationTokenSource tokenSource
                = new CancellationTokenSource();

            // 创建前置任务
            Task task = new Task(() => {
                // 输出一条消息
                Console.WriteLine("前置任务正在运行");
                // 在令牌等待句柄上无限期等待
                tokenSource.Token.WaitHandle.WaitOne();
                // 处理取消异常
                tokenSource.Token.ThrowIfCancellationRequested();
            }, tokenSource.Token);

            // 创建一个选择性延续任务
            Task neverScheduled = task.ContinueWith(antecedent => {
                // 输出一条消息
                Console.WriteLine("此任务永远不会被调度");
            }, tokenSource.Token);

            // 创建一个错误的选择性延续任务
            Task badSelective = task.ContinueWith(antecedent => {
                // 输出一条消息
                Console.WriteLine("此任务永远不会被调度");
            }, tokenSource.Token, TaskContinuationOptions.OnlyOnCanceled,
                TaskScheduler.Current);

            // 创建一个正确的选择性延续任务
            Task continuation = task.ContinueWith(antecedent => {
                // 输出一条消息
                Console.WriteLine("延续任务正在运行");
            }, TaskContinuationOptions.OnlyOnCanceled);

            // 启动任务
            task.Start();

            // 提示用户，以便他们可以取消令牌
            Console.WriteLine("按回车键取消令牌");
            Console.ReadLine();

            // 取消令牌源
            tokenSource.Cancel();

            // 等待正确的延续任务完成
            continuation.Wait();

            // 退出前等待输入
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

这三个延续 `Task` 的行为各不相同。`neverScheduled` 任务在创建时使用了与前置任务相同的 `CancellationToken`，因此它永远不会被调度执行。

第二个名为 `badSelective` 的任务使用了 `TaskContinuationOptions` 枚举中的 `OnlyOnCanceled` 值创建。不幸的是，它使用了与前置任务相同的 `CancellationToken`，因此选项和令牌永远无法使该 `Task` 进入可调度状态。

依赖 `OnlyOnCanceled` 值的 `Task` 不应与其前置任务共享 `CancellationToken`。

最后一个名为 `continuation` 的任务展示了一个选择性延续任务，它会在前置任务被取消时正确运行。

### 等待延续任务

等待延续 `Task` 的方式与等待单个 `Task` 完全相同；你可以将 `ContinueWith()`、`ContinueWhenAll()` 和 `ContinueWhenAny()` 方法创建的 `Task` 实例与 `Task.Wait()` 和 `Task.WaitAll()` 方法一起使用。

等待一个 `Task` 并不意味着等待它的延续任务。每个 `Task` 都是独立调度的，对前置任务调用 `Task.Wait()` 会在前置任务本身完成时返回。如果你想等待整个延续链完成，应该等待该链中的最后一个延续任务。

## 处理异常

在延续链中传播异常并没有特殊的机制。延续链中任何 `Task` 抛出的异常都必须被处理，否则当 `Task` 的终结器执行时，这些异常将被视为未处理的异常。有关处理 `Task` 异常的详细信息，请参阅前一章。清单 4-8 展示了延续链中的异常问题。

*清单 4-8. 延续链中未处理的异常*

```
using System;
using System.Threading.Tasks;

namespace Listing_08 {
    class Listing_08 {
        static void Main(string[] args) {
            // 创建第一代任务
            Task gen1 = new Task(() => {
                // 输出一条消息
                Console.WriteLine("第一代任务");
            });

            // 创建第二代任务
            Task gen2 = gen1.ContinueWith(antecedent => {
                // 输出一条消息
                Console.WriteLine("第二代任务 - 抛出异常");
                throw new Exception();
            });

            // 创建第三代任务
            Task gen3 = gen2.ContinueWith(antecedent => {
                // 输出一条消息
                Console.WriteLine("第三代任务");
            });

            // 启动第一代任务
            gen1.Start();

            // 等待链中最后一个任务完成
            gen3.Wait();

            // 退出前等待输入
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

第二代 `Task` 抛出了一个异常，但第三代 `Task` 仍然运行。主线程等待链中最后一个 `Task` 完成，并提示用户按下 `Enter` 键。然后程序退出，导致终结器被调用，此时第二代延续中的异常被传播，产生以下输出：

第一代任务
第二代任务 - 抛出异常
第三代任务
按回车键结束

未处理的异常: `System.AggregateException`: 一个 `Task` 的异常未被观察到，
无论是通过等待该 `Task` 还是访问其 `Exception` 属性。因此，
未观察到的异常由终结器线程重新抛出。--->
`System.Exception`: 抛出了类型为 `'System.Exception'` 的异常。
   at `Listing_08.Listing_08.<Main>b__1(Task antecedent)`
   at `System.Threading.Tasks.Task.<>c__DisplayClassb.<ContinueWith>b__a(Object obj)`
   at `System.Threading.Tasks.Task.InnerInvoke()`
   at `System.Threading.Tasks.Task.Execute()`
   --- 内部异常堆栈跟踪结束 ---
   at `System.Threading.Tasks.TaskExceptionHolder.Finalize()`

处理此类问题的最佳方法是让每个延续 `Task` 检查前驱任务的状态并处理异常。你可以重新抛出相同的异常，使其在整个延续链中传播。这样做会导致链中的所有任务都被调度和执行，但确实减少了未处理异常的可能性。清单 4-9 演示了这种检查并传播的方法。

*清单 4-9. 沿延续链传播异常*

```csharp
using System;
using System.Threading.Tasks;

namespace Listing_09 {
    class Listing_09 {
        static void Main(string[] args) {
            // 创建第一代任务
            Task gen1 = new Task(() => {
                // 输出一条消息
                Console.WriteLine("第一代任务");
            });

            // 创建第二代任务
            Task gen2 = gen1.ContinueWith(antecedent => {
                // 输出一条消息
                Console.WriteLine("第二代任务 - 抛出异常");
                throw new Exception();
            });

            // 创建第三代任务
            Task gen3 = gen2.ContinueWith(antecedent => {
                // 检查前驱任务是否抛出了异常
                if (antecedent.Status == TaskStatus.Faulted) {
                    // 获取并重新抛出前驱异常
                    throw antecedent.Exception.InnerException;
                }

                // 输出一条消息
                Console.WriteLine("第三代任务");
            });

            // 启动第一代任务
            gen1.Start();

            try {
                // 等待链中最后一个任务完成
                gen3.Wait();
            } catch (AggregateException ex) {
                ex.Handle(inner => {
                    Console.WriteLine("已处理类型为 {0} 的异常", inner.GetType());
                    return true;
                });
            }

            // 退出前等待输入
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

通过让延续任务处理前驱任务抛出的异常，我们可以捕获链中最后一个 `Task` 抛出的异常，并确保避免未处理的异常。请注意，前驱任务的 `Exception` 属性返回的是 `AggregateException` 实例。在延续 `Task` 中读取 `InnerException` 属性是为了避免嵌套的 `AggregateException` 实例，在异常处理程序中解包嵌套也能达到同样效果。有关如何处理 `AggregateException` 实例的详细信息，请参阅前一章。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 4 章 ■ 协调任务

在执行多任务延续时也存在同样的问题。如果任何前驱 `Task` 抛出了未处理的异常，该异常将成为未处理异常，并会在后续引发问题。使用 `ContinueWhenAll()` 方法处理前驱异常只需检查每个前驱任务，例如以下代码片段：

```csharp
Task[] tasks;

Task.Factory.ContinueWhenAll(tasks, antecedents => {
    foreach (Task t in antecedents) {
        if (t.Status == TaskStatus.Faulted) {
            // ...处理或传播...
        }
    }
    //...任务延续代码...
});
```

使用 `ContinueWhenAny()` 方法处理异常则更为困难。延续任务只有一个前驱，但上一代的其他 `Task` 可能会抛出异常，而且这种情况很可能发生在延续任务执行之后。在这种情况下，避免未处理异常的最佳方法是将选择性的 `ContinueWhenAny()` 延续与专门用于处理异常的 `ContinueWhenAll()` 结合使用，如下所示：

```csharp
Task[] tasks;

Task.Factory.ContinueWhenAny(tasks, antecedent => {
    // ...任务延续代码...
}, TaskContinuationOptions.NotOnFaulted);

Task.Factory.ContinueWhenAll(tasks, antecedents => {
    foreach (Task t in antecedents) {
        if (t.Status == TaskStatus.Faulted) {
            // ...处理异常...
        }
    }
});
```

## 创建子任务

*子* `Task`（有时称为*嵌套* `Task`）是在另一个 `Task` 主体内部创建的 `Task`。创建子任务的 `Task` 称为*父任务*。子 `Task` 有两种类型——*分离式*和*附加式*。如清单 4-10 所示，分离式 `Task` 与其父任务没有特殊关系；子任务会被调度，可以与父任务并发执行，但对父任务本身没有影响。

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 第 4 章 ■ 协调任务

*表 4-4. 子任务*

| 问题 | 解决方案 | 清单 |
|---------|----------|---------|
| 创建分离式子 `Task`。 | 在现有 `Task` 的主体中创建一个新的 `Task`。 | 4-10 |
| 创建附加式子 `Task`。 | 在现有 `Task` 的主体中创建一个新的 `Task`，并指定 `TaskCreationOptions` 枚举中的 `AttachedToParent` 值。 | 4-11 |
| 创建附加子任务的延续。 | 调用附加子任务的 `ContinueWith()` 方法，并指定 `TaskContinuationOptions` 枚举中的 `AttachedToParent` 值。 | 4-11 |

*清单 4-10. 一个简单的子任务*

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_10 {
    class Listing_10 {
        static void Main(string[] args) {
            // 创建父任务
            Task parentTask = new Task(() => {
                // 创建第一个子任务
                Task childTask = new Task(() => {
                    // 输出一条消息并等待
                    Console.WriteLine("子任务正在运行");
                    Thread.Sleep(1000);
                    Console.WriteLine("子任务完成");
                    throw new Exception();
                });

                Console.WriteLine("正在启动子任务...");
                childTask.Start();
            });

            // 启动父任务
            parentTask.Start();

            // 等待父任务
            Console.WriteLine("正在等待父任务");
            parentTask.Wait();
            Console.WriteLine("父任务完成");

            // 退出前等待输入
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

附加式子任务则更有趣，它们与父任务确实存在特殊关系。这种关系包含三个方面：

- 父 `Task` 会等待所有附加子 `Task` 完成后才完成。

- 父 `Task` 会重新抛出由附加子 `Task` 抛出的任何异常。

- 父 `Task` 的状态取决于附加子 `Task` 的状态。

通过将 `System.Threading.Tasks.TaskCreationOptions` 枚举中的 `AttachedToParent` 值作为构造函数参数，即可创建附加子任务。这便建立了与父 `Task` 的关系。清单 4-11 演示了一个附加式子 `Task`。

*清单 4-11. 一个附加式子任务*

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_11 {
    class Listing_11 {
        static void Main(string[] args) {
            // 创建父任务
            Task parentTask = new Task(() => {
                // 创建第一个子任务
                Task childTask = new Task(() => {
                    // 输出一条消息并等待
                    Console.WriteLine("子任务 1 正在运行");
                    Thread.Sleep(1000);
                    Console.WriteLine("子任务 1 完成");
                    throw new Exception();
                }, TaskCreationOptions.AttachedToParent);

                // 创建一个附加延续
                childTask.ContinueWith(antecedent => {
                    // 输出一条消息并等待
                    Console.WriteLine("延续正在运行");
                    Thread.Sleep(1000);
                    Console.WriteLine("延续完成");
                },
                TaskContinuationOptions.AttachedToParent
                | TaskContinuationOptions.OnlyOnFaulted);

                Console.WriteLine("正在启动子任务...");
                childTask.Start();
            });

            // 启动父任务
            parentTask.Start();

            try {
                // 等待父任务
                Console.WriteLine("正在等待父任务");
                parentTask.Wait();
                Console.WriteLine("父任务完成");
            } catch (AggregateException ex) {
                Console.WriteLine("异常: {0}", ex.InnerException.GetType());
            }

            // 退出前等待输入
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

对父 `Task` 的 `Wait()` 调用将一直等到父任务及其所有附加子任务都完成后才返回。你会看到子 `Task` 抛出了一个异常，该异常被父 `Task` 打包并重新抛出，使我们能够在调用父任务的触发方法时捕获它。该异常将是一个嵌套的 `AggregateException`；换句话说，原始异常会被子任务打包成一个 `AggregateException`，然后该异常又会被父任务再次打包到另一个 `AggregateException` 中。关系的第三部分涉及 `Task` 状态。当父 `Task` 执行完毕并等待其附加子任务完成时，其状态将为 `TaskStatus.WaitingForChildrenToComplete`。

你可以通过使用 `TaskContinuationOptions.AttachedToParent` 值作为参数，在附加子 `Task` 上调用 `ContinueWith()` 方法，从而将附加子关系的范围扩展到 `Task` 延续。清单 4-11 演示了如何实现这一点，并展示了如何组合 `TaskContinuationOptions` 枚举中的值来创建既具有选择性又具有附加性的延续。

## 使用同步来协调任务

在本节中，我们将重新讨论同步基元这一主题，这次将使用它们来协调 `Task` 组之间的活动。

我们希望一组 `Task`（称为*主管*）对另一组 `Task`（称为*工作者*）施加一些指导。同步基元用于在这两组之间进行调解，并允许它们进行通信。主管与工作者之间的通信仅限于两条消息——继续和等待。

同步基元会跟踪一个*条件*。工作者 `Task` 向该基元检查条件是否已满足。如果已满足，它们被告知继续，并将继续其工作。如果条件尚未满足，它们将被强制等待，直到条件满足。

条件的细节因基元类型而异，但它们的共同点是，当主管*发出信号*给基元时，条件即被满足。实际上，工作者正在等待通过同步基元传递的主管信号。工作者 `Task` 通过调用基元的 `Wait()` 方法（或经典基元的 `WaitOne()` 方法）来等待信号。`Wait()` 方法会阻塞（不返回），直到收到预期的信号并且基元条件得到满足。当基元告知正在等待的工作者 `Task` 现在可以继续，因为条件已满足时，我们称该基元*唤醒*、*通知*或*释放*了等待中的 `Task`。

你可以编写自己的代码来允许主管向工作者发送信号，但我建议你不要这样做。首先，正确编写同步基元非常困难，除非你在并行编程方面非常有经验，否则很可能会出错。其次，.NET 类库中包含的基元涵盖了并行程序员遇到的大多数情况，并且使用广泛一致的接口实现。如果你需要基元管理的条件类型发生变化，从一个标准基元切换到另一个是相对简单的事情。表 4-5 总结了最常用基元的主要用途。

*表 4-5. 协调任务*

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 实现一个协作式多阶段算法。 | 使用 `System.Threading.Barrier` 类。 | 4-12、4-13 和 4-14 |
| 协调 `Task`，使得多个主管在释放工作者之前向基元发出信号。 | 使用 `System.Threading.CountDownEvent` 类。 | 4-15 |
| 协调 `Task`，使得一个信号释放所有工作者。 | 使用 `System.Threading.ManualResetEventSlim` 类。 | 4-16 |
| 协调 `Task`，使得一个信号释放一个工作者。 | 使用 `System.Threading.AutoResetEvent` 类。 | 4-17 |
| 协调 `Task`，使得一个信号释放指定数量的工作者。 | 使用 `System.Threading.SemaphoreSlim` 类。 | 4-18 |

对于某些基元，既有经典版本也有轻量级版本。轻量级版本的名称以“slim”结尾，例如 `ManualResetEventSlim`。与经典版本相比，轻量级版本在大多数使用场景下具有更好的性能特性，因为在轻量级基元上调用 `Wait()` 最初是通过自旋处理的，这非常适合短时间的等待。有关自旋的描述，请参见第 2 章。轻量级版本还支持使用 `CancellationToken` 进行等待，我发现这非常有用。我倾向于使用轻量级实现，并建议你也这样做。

## Barrier

使用 `System.Threading.Barrier` 基元时，主管和工作者是相同的 `Task`，这使得 `Barrier` 非常适合协调执行*多阶段并行算法*的 `Task`。

多阶段算法被分解为几个阶段（称为*阶段*），所有参与工作的 `Task` 必须都到达一个阶段的末尾，下一个阶段才能开始。如果一个阶段产生的结果需要作为下一阶段的输入，则此行为非常有用。

当一个 `Task` 调用 `SignalAndWait()` 方法时，基元被发出信号（就像 `Task` 是主管一样），并检查条件（就像 `Task` 是工作者一样）。当参与算法的所有 `Task` 都调用了 `SignalAndWait()` 方法时，`Barrier` 类的条件即被满足。如果一个 `Task` 在达到所需调用次数之前调用了该方法，它将被强制等待。调用次数在类构造函数中指定，并可以使用 `AddParticipant()` 和 `RemoveParticipant()` 方法进行更改。

执行算法的 `Task` 在到达一个阶段末尾时调用 `SignalAndWait()` 方法。`Barrier` 不仅会在当前阶段结束时释放任何等待中的 `Task`，还会*自动重置*，这意味着后续对 `SignalAndWait()` 的调用将使 `Task` 等待，直到计数器再次归零并且另一个阶段完成。

在创建 `Barrier` 的新实例时，你可以指定一个 `System.Action`，该操作将在每个阶段结束时、在通知 `Task` 开始下一阶段之前执行。你可以在下面的清单中看到这样的示例。表 4-6 总结了 `Barrier` 类的关键成员。

*表 4-6. `System.Threading.Barrier` 类的选定成员*

| 成员 | 描述 |
| --- | --- |
| `AddParticipant()` / `AddParticipants(int)` | 增加在一个阶段完成之前必须对 `SignalAndWait()` 进行的调用次数。 |
| `RemoveParticipant()` / `RemoveParticipants(int)` | 减少在一个阶段完成之前必须对 `SignalAndWait()` 进行的调用次数。 |
| `SignalAndWait()` | 向基元发出信号，表示当前 `Task` 已完成当前阶段，并无限期等待其他 `Task` 也完成。 |
| `SignalAndWait(CancellationToken)` / `SignalAndWait(Int32)` / `SignalAndWait(TimeSpan)` / `SignalAndWait(Int32, CancellationToken)` / `SignalAndWait(TimeSpan, CancellationToken)` | 功能类似于 `SignalAndWait()`，但如果其他 `Task` 未能在指定时间过去之前或指定的取消令牌被取消之前全部向基元发出信号，则放弃等待。 |
| `CurrentPhaseNumber` | 报告当前阶段编号，每次 `SignalAndWait()` 方法被调用的次数达到构造函数中指定的次数时递增。 |
| `ParticipantCount` | 返回将标记一个阶段结束并释放任何等待中的 `Task` 所需的 `SignalAndWait()` 方法调用次数。 |
| `ParticipantsRemaining` | 返回尚未调用 `SignalAndWait()` 的参与者数量。 |

信号结束当前阶段。

清单 4-12 演示了如何创建和使用`Barrier`类。创建`Barrier`实例时，提供了两个构造函数参数：在满足原始条件之前必须调用`SignalAndWait()`的`Task`数量，以及每次满足条件时都会调用的`System.Action(Barrier)`（该清单使用 lambda 表达式定义`System.Action`）。

在示例中，我们创建了一个`BankAccount`数组和一组`Task`，这些`Task`对账户执行一个简单的多阶段算法。在第一阶段，`Task`进入循环，向其操作的账户添加随机金额，然后向`Barrier`发出信号，表明它们已到达当前阶段的结束。

然后，`Barrier`执行构造函数`Action`，该操作将各个余额汇总到`totalBalance`变量中。算法的第二阶段开始，每个`Task`将其账户余额减少当前余额与总余额之间差额的 10%，这一过程在所有`Task`完成第一阶段之前是不可能实现的。在该阶段结束时，`Task`再次向`Barrier`发出信号，标志着第二阶段的结束，并再次触发构造函数操作。

*清单 4-12. 使用 Barrier 类*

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

            // create the array of bank accounts
            BankAccount[] accounts = new BankAccount[5];
            for (int i = 0; i < accounts.Length; i++) {
                accounts[i] = new BankAccount();
            }

            // create the total balance counter
            int totalBalance = 0;

            // create the barrier
            Barrier barrier = new Barrier(5, (myBarrier) => {
                // zero the balance
                totalBalance = 0;
                // sum the account totals
                foreach (BankAccount account in accounts) {
                    totalBalance += account.Balance;
                }
                // write out the balance
                Console.WriteLine("Total balance: {0}", totalBalance);
            });

            // define the tasks array
            Task[] tasks = new Task[5];

            // loop to create the tasks
            for (int i = 0; i < tasks.Length; i++) {
                tasks[i] = new Task((stateObj) => {

                    // create a typed reference to the account
                    BankAccount account = (BankAccount)stateObj;

                    // start of phase
                    Random rnd = new Random();
                    for (int j = 0; j < 1000; j++) {
                        account.Balance += rnd.Next(1, 100);
                    }
                    // end of phase

                    // tell the user that this task has has completed the phase
                    Console.WriteLine("Task {0}, phase {1} ended",
                        Task.CurrentId, barrier.CurrentPhaseNumber);

                    // signal the barrier
                    barrier.SignalAndWait();

                    // start of phase
                    // alter the balance of this Task's account using the total balance
                    // deduct 10% of the difference from the total balance
                    account.Balance -= (totalBalance - account.Balance) / 10;
                    // end of phase

                    // tell the user that this task has has completed the phase
                    Console.WriteLine("Task {0}, phase {1} ended",
                        Task.CurrentId, barrier.CurrentPhaseNumber);

                    // signal the barrier
                    barrier.SignalAndWait();

                },
                accounts[i]);
            }

            // start the task
            foreach (Task t in tasks) {
                t.Start();
            }

            // wait for all of the tasks to complete
            Task.WaitAll(tasks);

            // wait for input before exiting
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

在最后阶段结束时向`Barrier`发出信号并非必需；在清单 4-12 中，我想计算最终的总余额。清单 4-12 向你展示了如何使用`Barrier`类，但忽略了一个主要风险。如果某个`Task`因抛出异常而未向`Barrier`发出信号，则会发生死锁。当前阶段将永远不会结束，等待的`Task`将永远不会被释放。

在这种情况下，有两种处理异常的方法。第一种是放弃抛出异常的`Task`，但继续执行其他`Task`。你可以通过使用`OnlyOnFaulted`值创建选择性延续，并调用`RemoveParticipant()`方法来实现这一点，该方法会减少`Barrier`标记阶段结束所需的`SignalAndWait()`调用次数。只要你能在没有被放弃的`Task`本应提供的结果的情况下继续，这种方法就有效。清单 4-13 演示了这种技术。

*清单 4-13. 通过减少参与来处理异常*

```
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_13 {
    class Listing_13 {
        static void Main(string[] args) {

            // create a barrier
            Barrier barrier = new Barrier(2);

            // create a task that will complete
            Task.Factory.StartNew(() => {
                Console.WriteLine("Good task starting phase 0");
                barrier.SignalAndWait();
                Console.WriteLine("Good task starting phase 1");
                barrier.SignalAndWait();
                Console.WriteLine("Good task completed");
            });

            // create a task that will throw an exception
            // with a selective continuation that will reduce the
            // particpant count in the barrier
            Task.Factory.StartNew(() => {
                Console.WriteLine("Bad task 1 throwing exception");
                throw new Exception();
            }).ContinueWith(antecedent => {
                // reduce the particpant count
                Console.WriteLine("Reducing the barrier participant count");
                barrier.RemoveParticipant();
            }, TaskContinuationOptions.OnlyOnFaulted);

            // wait for input before exiting
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

第二种技术是在创建`Task`时使用`CancellationToken`，并使用接受`CancellationToken`作为参数的`Barrier.SignalAndWait()`方法版本。一个选择性延续`Task`会取消该令牌，这会导致对`SignalAndWait()`的调用抛出`OperationCancelledException`，从而阻止所有`Task`继续执行。如果你不希望在任何`Task`抛出异常时让任何`Task`继续执行，这种技术就有效。清单 4-14 演示了这种技术。请记住，最初抛出的异常是未处理的，必须使用第 2 章中描述的技术之一来处理。

*清单 4-14. 使用取消来处理异常*

```
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_14 {
    class Listing_14 {
        static void Main(string[] args) {

            // create a barrier
            Barrier barrier = new Barrier(2);

            // create a cancellation token source
            CancellationTokenSource tokenSource
                = new CancellationTokenSource();

            // create a task that will complete
            Task.Factory.StartNew(() => {
                Console.WriteLine("Good task starting phase 0");
                barrier.SignalAndWait(tokenSource.Token);
                Console.WriteLine("Good task starting phase 1");
                barrier.SignalAndWait(tokenSource.Token);
            }, tokenSource.Token);

            // create a task that will throw an exception
            // with a selective continuation that will reduce the
            // particpant count in the barrier
            Task.Factory.StartNew(() => {
                Console.WriteLine("Bad task 1 throwing exception");
                throw new Exception();
            });
```

```csharp
}, tokenSource.Token).ContinueWith(antecedent => {

// 减少参与者计数
Console.WriteLine("正在取消令牌");
tokenSource.Cancel();

}, TaskContinuationOptions.OnlyOnFaulted);

// 等待输入后再退出
Console.WriteLine("按回车键结束");
Console.ReadLine();

}
}
}
```

## `CountDownEvent`

`System.Threading.CountDownEvent`与`Barrier`类似，都需要对某个方法进行一定次数的调用才能满足基元条件。但与`Barrier`不同，`CountDownEvent`将信号发送与等待分离开来。

对`CountDownEvent.Wait()`方法的调用会阻塞，直到`Signal()`方法被调用的次数达到构造函数中指定的次数；每次调用`Signal()`都会递减一个计数器。当计数器归零时，所有正在等待的`Task`都会被释放。此时，由`CountDownEventClass`表示的事件被称为已*信号化*或*已设置*。

一旦事件被设置，对`Wait()`方法的调用将不会导致`Task`等待。`CountDownEvent`必须通过调用`Reset()`方法手动重置。事件重置后，过程重新开始。对`Wait()`的调用将阻塞，直到`Signal()`方法被调用了所需次数。

这与`Barrier`类形成对比，后者会自动重置。

你可以调用`AddCount()`或`TryAddCount()`方法来递增计数器，但前提是事件尚未被设置。如果在事件已设置后且未先调用`Reset()`的情况下调用`AddCount()`，则会抛出异常。表 4-7 详细列出了`CountDownEvent`类的关键成员。

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 第 4 章 ■ 协调任务

*表 4-7. `System.Threading.CountDownEvent`类的选定成员*

| 成员 | 描述 |
| --- | --- |
| `AddCount()` | 递增条件计数器。 |
| `AddCount(int)` | |
| `Reset()` | 使用原始计数器值或指定值重置事件。 |
| `Reset(int)` | |
| `Signal()` | 将条件计数器递减 1 或指定数量。 |
| `Signal(int)` | |
| `TryAddCount()` | 尝试递增条件计数器，如果计数器递增则返回`true`。 |
| `TryAddCount(int)` | |

| `Wait()` | 无限期等待事件被设置。 |
| `Wait(CancellationToken)` | 等待事件被设置、经过一段时间或取消令牌被取消。 |
| `Wait(int)` | |
| `Wait(TimeSpan)` | |
| `Wait(int, CancellationToken)` | |
| `Wait(TimeSpan, CancellationToken)` | |
| `CurrentCount` | 返回在事件被设置前必须调用`Signal()`的次数。 |
| `InitialCount` | 返回条件计数器的初始值。 |
| `IsSet` | 如果事件已设置则返回`true`；否则返回`false`。 |

清单 4-15 演示了如何使用`CountDownEvent`。创建了一组五个监督`Task`，每个任务随机休眠一段时间，然后调用`Signal()`。第六个`Task`（一个工作线程）调用`CountDownEvent.Wait()`方法，该方法会阻塞，直到每个`Task`都向`CountDownEvent`发送了信号，从而设置事件。

*清单 4-15. 使用`CountDownEvent`基元*

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_15 {
    class Listing_15 {
        static void Main(string[] args) {

            // 创建一个条件计数器为 5 的 CountDownEvent
            CountdownEvent cdevent = new CountdownEvent(5);

            // 创建一个随机数生成器，用于生成休眠间隔
            Random rnd = new Random();

            // 创建 5 个任务，每个任务将等待随机时间后发送事件信号
            Task[] tasks = new Task[6];
            for (int i = 0; i < tasks.Length; i++) {
                // 创建新任务
                tasks[i] = new Task(() => {
                    // 让任务休眠一段随机时间（最多 1 秒）
                    Thread.Sleep(rnd.Next(500, 1000));
                    // 发送事件信号
                    Console.WriteLine("任务 {0} 发出事件信号", Task.CurrentId);
                    cdevent.Signal();
                });
            };

            // 创建最终任务，该任务将使用倒计时事件与其他 5 个任务会合
            tasks[5] = new Task(() => {
                // 等待事件
                Console.WriteLine("会合任务正在等待");
                cdevent.Wait();
                Console.WriteLine("事件已被设置");
            });

            // 启动所有任务
            foreach (Task t in tasks) {
                t.Start();
            }

            Task.WaitAll(tasks);

            // 等待输入后再退出
            Console.WriteLine("按回车键结束");
            Console.ReadLine();
        }
    }
}
```

该示例展示了一个组（五个监督者）如何指导另一个组（单个工作者）的行为。工作者必须等待，直到所有监督者都达到指定状态并发出原语信号。值得注意的是，虽然我们创建了五个监督者，但通过让一个监督者调用五次`Signal()`也能达到相同效果。同步原语关心的是哪些方法被调用，而非调用的方式。

## ManualResetEventSlim

`System.Threading.ManualResetEventSlim`类提供了比`CountDownEvent`更简单的方法。单次调用`Set()`即可发出事件信号，所有正在等待的`Task`都会被释放。在调用`Reset()`方法之前，新的`Wait()`调用不会阻塞。表 4-8 总结了该原语的关键成员。

**表 4-8.** `System.Threading.ManualResetEvent`类的关键成员

| 成员 | 描述 |
|--------|-------------|
| `Set()` | 设置事件，释放所有正在等待的`Task`。当事件处于设置状态时，`Wait()`调用不会阻塞，直到调用`Reset()`方法。 |
| `Reset()` | 重置事件。 |
| `Wait()`<br>`Wait(CancellationToken)`<br>`Wait(int)`<br>`Wait(TimeSpan)`<br>`Wait(int, CancellationToken)`<br>`Wait(TimeSpan, CancellationToken)` | 调用此方法将阻塞，直到事件被设置、指定时间已过或指定令牌被取消。 |
| `IsSet` | 如果事件已设置则返回`true`，否则返回`false`。 |
| `SpinCount` | 获取和设置在正常等待发生之前，`Wait()`调用将产生的自旋次数。有关自旋的更多信息，请参见第 2 章。 |

> **注意** `ManualResetEventSlim`类是`System.Threading.ManualResetEvent`的轻量级等效类。

清单 4-16 演示了`ManualResetEventSlim`类的使用。创建了两个`Task`：一个工作者反复等待事件，一个监督者设置和取消设置事件。当事件处于设置状态时，`Wait()`方法调用不会阻塞，工作者`Task`无需等待即可继续执行。当事件被重置时，`Wait()`调用会阻塞，直到监督者再次设置事件。

> **提示** 默认构造函数会创建一个初始状态为未设置事件的`ManualResetEventSlim`实例，但您可以通过使用构造函数的重载版本来显式指定事件的初始状态。

**清单 4-16.** 使用`ManualResetEventSlim`类

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_16 {
    class Listing_16 {
        static void Main(string[] args) {

            // 创建原语
            ManualResetEventSlim manualResetEvent
                = new ManualResetEventSlim();

            // 创建取消令牌源
            CancellationTokenSource tokenSource
                = new CancellationTokenSource();

            // 创建并启动将等待事件的任务
            Task waitingTask = Task.Factory.StartNew(() => {
                while (true) {
                    // 等待原语
                    manualResetEvent.Wait(tokenSource.Token);
                    // 输出消息
                    Console.WriteLine("等待任务已激活");
                }
            }, tokenSource.Token);

            // 创建并启动发出信号的任务
            Task signallingTask = Task.Factory.StartNew(() => {
                // 为睡眠周期创建随机生成器
                Random rnd = new Random();

                // 循环执行，直到任务被取消
                while (!tokenSource.Token.IsCancellationRequested) {
                    // 随机休眠一段时间
                    tokenSource.Token.WaitHandle.WaitOne(rnd.Next(500, 2000));
                    // 设置事件
                    manualResetEvent.Set();
                    Console.WriteLine("事件已设置");
                }
            });
        }
    }
}
```

`// 再次休眠`

`tokenSource.Token.WaitHandle.WaitOne(rnd.Next(500, 2000));`

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 4 章 ■ 协调任务

`// 重置事件`

`manualResetEvent.Reset();`

`Console.WriteLine("事件已重置");`

`}`

`// 如果执行到此处，说明任务已被取消`

`tokenSource.Token.ThrowIfCancellationRequested();`

`}, tokenSource.Token);`

`// 在取消令牌并结束任务前，提示用户按回车键`

`Console.WriteLine("按回车键取消任务");`

`Console.ReadLine();`

`// 取消令牌源并等待任务结束`

`tokenSource.Cancel();`

`try {`

`Task.WaitAll(waitingTask, signallingTask);`

`} catch (AggregateException) {`

`// 忽略异常`

`}`

`// 退出前等待输入`

`Console.WriteLine("按回车键结束");`

`Console.ReadLine();`

`}`

`}`

`}`

## AutoResetEvent

`AutoResetEvent` 与 `ManualResetEventSlim` 类似，但每次调用 `Set()` 方法后事件会自动重置，并且每次设置事件时只会释放一个正在等待的工作 `Task`。`AutoResetEvent` 没有轻量级的替代方案，作为一个经典的基元，它没有允许使用 `CancellationToken` 进行等待的方法。表 4-9 描述了 `AutoResetEvent` 类的主要成员。

*表 4-9. System.Threading.AutoResetEvent 类的主要成员*

| 成员 | 描述 |
|--------|-------------|
| `Set()` | 设置事件，释放一个正在等待的 `Task`。 |
| `WaitOne()` | 等待直到事件被触发或指定的时间周期已过。 |
| `WaitOne(int)` | 等待直到事件被触发或指定的时间周期已过。 |
| `WaitOne(TimeSpan)` | 等待直到事件被触发或指定的时间周期已过。 |

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 4 章 ■ 协调任务

清单 4-17 演示了 `AutoResetEvent` 类的使用。构造函数要求你指定事件是否初始为已设置状态。我们创建了三个工作 `Task`，每个都调用 `AutoResetEvent` 的 `WaitOne()` 方法。第四个 `Task` 作为监督者，每 500 毫秒设置一次事件。每次设置事件时，会释放一个正在等待的工作 `Task`。如果运行该程序，你会看到长时间序列中某个工作 `Task` 从未被释放，或者似乎总是同一个 `Task` 被释放——`AutoResetEvent` 类不保证设置事件时会释放哪个等待的 `Task`，使用此类时，你应小心不要对工作 `Task` 的释放顺序做出任何假设。

*清单 4-17. 使用 AutoResetEvent 类*

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_17 {
    class Listing_17 {
        static void Main(string[] args) {
            // 创建基元
            AutoResetEvent arEvent = new AutoResetEvent(false);

            // 创建取消令牌源
            CancellationTokenSource tokenSource
                = new CancellationTokenSource();

            // 创建并启动等待事件的任务
            for (int i = 0; i < 3; i++) {
                Task.Factory.StartNew(() => {
                    while (!tokenSource.Token.IsCancellationRequested) {
                        // 等待基元
                        arEvent.WaitOne();
                        // 释放时打印消息
                        Console.WriteLine("任务 {0} 已释放", Task.CurrentId);
                    }
                    // 如果执行到此处，说明任务已被取消
                    tokenSource.Token.ThrowIfCancellationRequested();
                }, tokenSource.Token);
            }

            // 创建并启动信号任务
            Task signallingTask = Task.Factory.StartNew(() => {
                // 循环执行，直到任务被取消
                while (!tokenSource.Token.IsCancellationRequested) {
                    // go to sleep for a random period
                    tokenSource.Token.WaitHandle.WaitOne(500);

                    // set the event
                    arEvent.Set();

                    Console.WriteLine("Event set");
                }

                // if we reach this point, we know the task has been cancelled
                tokenSource.Token.ThrowIfCancellationRequested();

            }, tokenSource.Token);

            // ask the user to press return before we cancel
            // the token and bring the tasks to an end
            Console.WriteLine("Press enter to cancel tasks");
            Console.ReadLine();

            // cancel the token source and wait for the tasks
            tokenSource.Cancel();

            // wait for input before exiting
            Console.WriteLine("Press enter to finish");
            Console.ReadLine();
        }
    }
}
```

## `SemaphoreSlim`

`System.Threading.SemaphoreSlim` 类允许您指定在事件设置时释放多少个等待的工作 `Task`，这在您希望限制一组 `Task` 之间的并发程度时非常有用。主管通过调用 `Release()` 方法来释放工作线程。默认版本释放一个 `Task`，您可以通过提供一个 `integer` 参数来指定释放多少个 `Task`。构造函数要求您指定在事件首次重置之前可以调用 `Wait()` 方法的次数。指定 `0` 会立即重置事件，而任何其他值会初始设置事件，然后允许在事件重置之前调用指定次数的 `Wait()` 方法而不阻塞。

> **注意** `SemaphoreSlim` 类是 `System.Threading.Semaphore` 的轻量级等效类。表 4-10 描述了 `SemaphoreSlim` 的关键成员。

[www.it-ebooks.info](http://www.it-ebooks.info/)

### 第 4 章 ■ 协调任务

**表 4-10. `System.Threading.SemaphoreSlim` 类的关键成员**

| 成员 | 描述 |
|------|------|
| `Release()` | 释放一个或指定数量的 `Task`。 |
| `Release(int)` | |
| `Wait()` | 调用此方法会阻塞，直到事件被设置、指定的时间周期已过或指定的令牌被取消。 |
| `Wait(CancellationToken)` | |
| `Wait(int)` | |

| `Wait(TimeSpan)` | |

| `Wait(int, CancellationToken)` | |

| `Wait(TimeSpan, CancellationToken)` | |

| `CurrentCount` | 返回将被释放的`Task`数量，或者如果没有等待的`Task`，则返回在不阻塞的情况下可以调用`Wait()`的次数。 |

清单 4-18 演示了此类的使用。创建了十个工作`Task`，它们调用`SemaphoreSlim.Wait()`方法。一个主管`Task`通过调用`SemaphoreSlim.Release(2)`定期释放两个线程。

**清单 4-18. 使用`SemaphoreSlim`类**

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_18 {
    class Listing_18 {
        static void Main(string[] args) {

            // create the primtive
            SemaphoreSlim semaphore = new SemaphoreSlim(2);

            // create the cancellation token source
            CancellationTokenSource tokenSource
                = new CancellationTokenSource();

            // create and start the task that will wait on the event
            for (int i = 0; i < 10; i++) {
                Task.Factory.StartNew(() => {
                    while (true) {
                        semaphore.Wait(tokenSource.Token);
                        // print out a message when we are released
                        Console.WriteLine("Task {0} released", Task.CurrentId);
                    }
                }, tokenSource.Token);
            }

            // create and start the signalling task
            Task signallingTask = Task.Factory.StartNew(() => {
                // loop while the task has not been cancelled
                while (!tokenSource.Token.IsCancellationRequested) {
                    // go to sleep for a random period
                    tokenSource.Token.WaitHandle.WaitOne(500);
                    // signal the semaphore
                    semaphore.Release(2);
                    Console.WriteLine("Semaphore released");
                }
                // if we reach this point, we know the task has been cancelled
                tokenSource.Token.ThrowIfCancellationRequested();
            }, tokenSource.Token);

            // ask the user to press return before we cancel
```

```csharp
// 取消令牌并终止任务
Console.WriteLine("按回车键取消任务");
Console.ReadLine();

// 取消令牌源并等待任务完成
tokenSource.Cancel();

// 退出前等待输入
Console.WriteLine("按回车键结束");
Console.ReadLine();
```

当调用`Release()`方法时，无法保证哪个等待中的`Task`会被释放。如果你编译并运行这段代码，将会看到类似以下输出，这表明`Task`调用`Wait()`方法的顺序与它们被释放的顺序无关：

```
...
信号量已释放
任务 4 已释放
任务 3 已释放
信号量已释放
任务 6 已释放
任务 9 已释放
信号量已释放
任务 10 已释放
任务 7 已释放
信号量已释放
任务 2 已释放
任务 4 已释放
...
```

如果在调用`Release()`时没有`Task`在等待，该事件将保持设置状态，直到`Wait()`方法被调用。如果你通过提供整数参数指定了要释放的数量，该事件将保持设置状态，直到`Wait()`方法被调用了指定次数。

## 使用并行生产者/消费者模式

最常见的协调技术之一称为*生产者/消费者模式*。一组`Task`（*生产者*）创建数据项，由另一组`Task`（*消费者*）进行处理。

从生产者到消费者的工作流通过一个集合（通常是队列）进行中介：生产者将工作项放入集合中，以便消费者可以取出并处理它们。在任何给定时刻，集合中的内容代表未完成的工作项（即那些已生产但尚未被消费的项）。使用同步原语，以便生产者在有工作项可供处理时通知消费者。

这种集合与同步原语的组合非常有价值，因为它允许我们将生产与消费解耦。我们可以根据生产或消费一个项所花费的相对时间来调整生产者和消费者`Task`的比例。如果消费出现积压，我们可以利用未完成项的数量来调节生产。我们还可以利用集合来平滑等式一侧或另一侧的波峰和波谷效应。

`System.Collections.Concurrent.BlockingCollection`将集合和同步原语合并到一个类中，这使其成为实现生产者/消费者模式的理想选择。

### 创建模式

创建基本的生产者/消费者实现需要三样东西：生产者`Task`、消费者`Task`以及一个用于处理协调的`BlockingCollection`实例。清单 4-19 演示了如何创建和使用这三者。

**清单 4-19. 创建生产者/消费者实现**

```csharp
using System;
using System.Collections.Concurrent;
using System.Threading.Tasks;

namespace Listing_19 {
    class BankAccount {
        public int Balance {
            get;
            set;
        }
    }

    class Deposit {
        public int Amount {
            get;
            set;
        }
    }

    class Listing_19 {
        static void Main(string[] args) {
            // 创建阻塞集合
            BlockingCollection<Deposit> blockingCollection
                = new BlockingCollection<Deposit>();

            // 创建并启动生产者，它们将生成存款并将其放入集合中
            Task[] producers = new Task[3];
            for (int i = 0; i < 3; i++) {
                producers[i] = Task.Factory.StartNew(() => {
                    // 创建一系列存款
                    for (int j = 0; j < 20; j++) {
                        // 创建转账
                        Deposit deposit = new Deposit { Amount = 100 };
```