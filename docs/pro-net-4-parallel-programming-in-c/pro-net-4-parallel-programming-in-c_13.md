# 排版后的内容

```
// 检查任务是否被取消
token.ThrowIfCancellationRequested();

// 输出一条消息
Console.WriteLine("任务 1 - 整数值 {0}", i);

// 让任务休眠 1 秒
token.WaitHandle.WaitOne(1000);
}
Console.WriteLine("任务 1 完成");
}, token);

Task task2 = new Task(() => {
Console.WriteLine("任务 2 完成");
}, token);

// 启动任务
task1.Start();
task2.Start();

// 等待任务完成
Console.WriteLine("正在等待任务完成。");
int taskIndex = Task.WaitAny(task1, task2);
Console.WriteLine("任务已完成。索引：{0}", taskIndex);

// 等待输入后再退出
Console.WriteLine("主方法执行完毕。按回车键结束。");
Console.ReadLine();
}
}
}
```

## 处理任务中的异常

TPL 引入的另一个有用的标准化领域是异常处理。无论我们如何精心设计、编写和测试代码，仍然需要处理异常。

抛出并被处理的异常称为*已处理异常*。抛出但未被处理的异常称为*未处理异常*。在常规编程中应避免未处理异常，但在使用 TPL 时它们尤其危险，因为默认情况下，它们会导致程序不可预测地退出。

TPL 提供了一致的模型来处理任务执行期间发生的异常，以下各节将描述该模型的不同方面，并向您展示如何将所有异常保持未处理状态，以及如何覆盖处理未处理异常的默认策略。

`表 2-7` 提供了处理任务异常的快速指南。

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 2 章 ■ 任务编程

*表 2-7. 处理任务异常*

| 问题 | 解决方案 | 代码清单 |
|------|----------|----------|
| 处理任务抛出的异常 | 调用触发成员（`Task.Wait()`、`Task.WaitAll()`、`Task.WaitAny()`、`Task.Result`），并捕获 `System.AggregateException`。通过调用 `AggregateException.InnerExceptions` 获取抛出的异常的可枚举集合。 | 2-19 |
| 使用异常处理程序 | 调用 `AggregateException.Handle()` 方法，提供一个委托，该委托接受 `System.Exception` 参数，如果异常已被处理则返回 `true`，如果需要升级处理则返回 `false`。 | 2-20 |
| 读取 `Task` 属性 | 调用 `Task` 类的 `IsCompleted`、`IsFaulted`、`IsCancelled` 和 `Exception` 属性。 | 2-21 |
| 设置自定义升级策略 | 向 `System.Threading.Tasks.TaskScheduler.UnobservedTaskException` 注册事件处理程序。 | 2-22 |

## 处理基本异常

`Task` 抛出（且未被捕获）的任何异常都会被 .NET Framework 隐藏起来，直到您调用触发成员（如 `Task.Wait()`、`Task.WaitAll()`、`Task.WaitAny()` 或 `Task.Result`），此时触发成员会抛出 `System.AggregateException` 的实例。

`AggregateException` 类型用于包装一个或多个异常，这非常有用，因为像 `WaitAll()` 这样的方法会协调多个 `Task`，可能需要向您呈现多个异常。此功能对于 `Task` 链式调用也很有用，这将在下一章中描述。即使只抛出了一个异常，触发方法也总是会抛出 `AggregateException`。

示例始终是最好的说明方式，因此 `代码清单 2-19` 创建了三个 `Task`，其中两个会抛出异常。主线程启动这些任务，然后调用静态方法 `WaitAll()`，捕获 `AggregateException` 并打印出各个 `Task` 抛出的异常的详细信息。

*代码清单 2-19. 基本异常处理*

```
using System;
using System.Threading.Tasks;

namespace Listing_19 {
    class Listing_19 {
        static void Main(string[] args) {
```

36

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 2 章 ■ 任务编程



```csharp
// 创建任务
Task task1 = new Task(() => {
    ArgumentOutOfRangeException exception = new ArgumentOutOfRangeException();
    exception.Source = "task1";
    throw exception;
});

Task task2 = new Task(() => {
    throw new NullReferenceException();
});

Task task3 = new Task(() => {
    Console.WriteLine("Hello from Task 3");
});

// 启动任务
task1.Start(); task2.Start(); task3.Start();

// 等待所有任务完成
// 并将方法包裹在 try...catch 块中
try {
    Task.WaitAll(task1, task2, task3);
} catch (AggregateException ex) {
    // 枚举已聚合的异常
    foreach (Exception inner in ex.InnerExceptions) {
        Console.WriteLine("来自 {1} 的异常类型 {0}", inner.GetType(), inner.Source);
    }
}

// 等待输入后再退出
Console.WriteLine("主方法执行完毕。按回车键结束。");
Console.ReadLine();
```

要获取已聚合的异常，可以调用 `AggregateException` 的 `InnerExceptions` 属性，该属性返回一个可枚举的异常集合。

在代码清单中，任务 `task1` 和 `task2` 抛出了异常，这些异常被捆绑到 `AggregateException` 的实例中。当我们调用 `Task.WaitAll()` 触发方法时，会抛出此异常。这种异常处理方法的一个缺点是，没有明显的方式将抛出的异常与抛出该异常的任务关联起来。在代码清单中，使用了 `Exception.Source` 属性来表明 `task1` 是 `ArgumentOutOfRangeException` 的来源。

## 使用迭代处理程序

通常，你需要区分预期内的异常和预期外的异常，后者需要你进行传播。`AggregateException` 类提供了 `Handle()` 方法，该方法允许你指定一个函数委托，该委托会为每个异常被调用。如果该异常是你能够处理的，你的函数或 lambda 表达式应返回 `true`，否则返回 `false`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 2 章 ■ 任务编程

本章的“取消任务”一节解释了，你应该抛出一个 `OperationCanceledException` 的实例来确认取消请求。这种类型的异常很可能是你最常需要处理的。清单 2-20 展示了如何使用 `AggregateException.Handle()` 方法来区分因取消而抛出的异常和其他类型的异常。

*清单 2-20. 使用迭代异常处理程序*

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_20 {
    class Listing_20 {
        static void Main(string[] args) {
            // 创建取消令牌源和令牌
            CancellationTokenSource tokenSource = new CancellationTokenSource();
            CancellationToken token = tokenSource.Token;

            // 创建一个等待取消令牌的任务
            Task task1 = new Task(() => {
                // 永远等待，直到令牌被取消
                token.WaitHandle.WaitOne(-1);
                // 抛出异常以确认取消
                throw new OperationCanceledException(token);
            }, token);

            // 创建一个抛出异常的任务
            Task task2 = new Task(() => {
                throw new NullReferenceException();
            });

            // 启动任务
            task1.Start(); task2.Start();

            // 取消令牌
            tokenSource.Cancel();

            // 等待任务并捕获任何异常
            try {
                Task.WaitAll(task1, task2);
            } catch (AggregateException ex) {
                // 使用 Handle 方法遍历内部异常
                ex.Handle((inner) => {
                    if (inner is OperationCanceledException) {
                        // ...处理任务取消...
                        return true;
                    } else {
                        // 这是我们不知道如何处理的异常
                        return false;
                    }
                });
            }

            // 等待输入后再退出
            Console.WriteLine("主方法执行完毕。按回车键结束。");
            Console.ReadLine();
        }
    }
}
```



// 待处理，因此返回 false

`return false;`

}

});

**// 等待输入后再退出**

`Console.WriteLine("Main method complete. Press enter to finish.");` `Console.ReadLine();`

}

}

}

如果编译并运行清单 2-20 中的代码，你会看到其中一个异常——`NullReferenceException`——被报告为未处理。这当然是因为异常处理程序仅将 `OperationCanceledExceptions` 标记为已处理。

## 读取任务属性

捕获异常的一种替代方法是使用 `Task` 类的属性，特别是 `IsCompleted`、`IsFaulted`、`IsCancelled` 和 `Exception` 属性。当你调用任何触发方法时，仍然必须捕获 `AggregateException`，但你可以使用这些属性来确定任务是否已完成、是否引发了异常或已被取消，并且如果引发了异常，你可以获取异常的详细信息。清单 2-21 展示了如何使用 `Task` 属性。

*清单 2-21. 使用任务属性进行异常处理*

```
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_21 {
    class Listing_21 {
        static void Main(string[] args) {
            CancellationTokenSource tokenSource = new CancellationTokenSource();

            // 创建一个会引发异常的任务
            Task task1 = new Task(() => {
                throw new NullReferenceException();
            });

            Task task2 = new Task(() => {
                // 等待直到被取消
                tokenSource.Token.WaitHandle.WaitOne(-1);
                throw new OperationCanceledException();
            }, tokenSource.Token);

            // 启动任务
            task1.Start();
            task2.Start();

            // 取消令牌
            tokenSource.Cancel();

            // 等待任务完成，忽略异常
            try {
                Task.WaitAll(task1, task2);
            } catch (AggregateException) {
                // 忽略异常
            }

            // 输出任务异常的详细信息
            Console.WriteLine("Task 1 completed: {0}", task1.IsCompleted);
            Console.WriteLine("Task 1 faulted: {0}", task1.IsFaulted);
            Console.WriteLine("Task 1 cancelled: {0}", task1.IsCanceled);
            Console.WriteLine(task1.Exception);

            // 输出任务异常的详细信息
            Console.WriteLine("Task 2 completed: {0}", task2.IsCompleted);
            Console.WriteLine("Task 2 faulted: {0}", task2.IsFaulted);
            Console.WriteLine("Task 2 cancelled: {0}", task2.IsCanceled);
            Console.WriteLine(task2.Exception);

            // 等待输入后再退出
            Console.WriteLine("Main method complete. Press enter to finish.");
            Console.ReadLine();
        }
    }
}
```

清单中的代码创建了两个任务：一个会引发异常，另一个则等待 `CancellationToken` 被取消。任务启动后，我们取消令牌并调用 `Task.WaitAll()` 以允许任务完成。我们通过捕获并丢弃 `AggregateException` 来忽略所有异常，然后将 `Task` 属性的值输出到控制台，得到以下结果：

```
Task 1 completed: True
Task 1 faulted: True
Task 1 cancelled: False
System.AggregateException: One or more errors occurred. ---> System.NullReferenceException:
... 异常详细信息...
Task 2 completed: True
Task 2 faulted: False
Task 2 cancelled: True
Main method complete. Press enter to finish.
```

如果 `Task` 已完成，`IsCompleted` 属性将返回 `true`，否则返回 `false`。如果 `Task` 引发了异常，`IsFaulted` 属性返回 `true`；如果未引发异常或 `Task` 已被取消，则返回 `false`。如果 `Task` 已被取消，`IsCanceled` 属性返回 `true`。

## 使用自定义升级策略



## 任务编程

如果在调用触发方法时未捕获 `AggregateException`，.NET Framework 会升级这些异常。默认情况下，这意味着未处理的异常会在 `Task` 完成时再次抛出，并导致程序终止。由于无法预知终结器何时被调用，因此也无法预测异常何时会发生。

但是，如果你决定不使用前面章节描述的技术来处理异常，则可以覆盖升级策略，并提供自己的代码在异常升级时调用。为此，你需要向静态成员 `System.Threading.Tasks.TaskScheduler.UnobservedTaskException` 添加一个事件处理程序，如清单 2-22 所示。无需担心 `TaskScheduler` 类的其他成员；它们将在第 4 章中介绍。

清单 2-22 展示了如何实现一个将异常类型写入控制台的升级策略。

### 清单 2-22. 自定义升级策略

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_22 {
    class Listing_22 {
        static void Main(string[] args) {

            // 创建新的升级策略
            TaskScheduler.UnobservedTaskException +=
            (object sender, UnobservedTaskExceptionEventArgs eventArgs) =>
            {
                // 将异常标记为已处理
                eventArgs.SetObserved();

                // 获取聚合异常并处理其内容
                ((AggregateException)eventArgs.Exception).Handle(ex => {
                    // 将异常类型写入控制台
                    Console.WriteLine("异常类型: {0}", ex.GetType());
                    return true;
                });
            };

            // 创建会抛出异常的任务
            Task task1 = new Task(() => {
                throw new NullReferenceException();
            });

            Task task2 = new Task(() => {
                throw new ArgumentOutOfRangeException();
            });

            // 启动任务
            task1.Start(); task2.Start();

            // 等待任务完成——但不调用任何触发成员
            // 以便异常保持未处理状态
            while (!task1.IsCompleted || !task2.IsCompleted) {
                Thread.Sleep(500);
            }

            // 等待输入后退出
            Console.WriteLine("按回车键完成并终结任务");
            Console.ReadLine();
        }
    }
}
```

每当未处理的异常升级时，.NET Framework 都会调用该事件处理程序。请注意，调用了 `UnobservedTaskExceptionEventArgs.SetObserved()` 方法来告知 .NET Framework 该异常已被处理，不应再进一步升级。如果省略对 `SetObserved()` 的调用，异常将使用默认策略进行升级。你可以通过调用 `UnobservedTaskExceptionEventArgs.Exception` 属性来获取异常，该属性会返回 `AggregateException` 的实例。有关如何处理此类型的示例，请参阅前面的章节。

## 获取任务的状态

并行编程的另一个标准化领域是 `Task.Status` 属性提供的状态信息，该属性返回 `System.Threading.Tasks.TaskStatus` 枚举中的一个值。

枚举成员如表 2-8 所示。

### 表 2-8. TaskStatus 枚举的成员

| 成员 | 描述 |
|--------|-------------|
| `Created` | 任务已初始化但尚未调度。 |
| `WaitingForActivation` | 任务正在等待调度，或已调度并等待执行。 |
| `WaitingToRun` | 任务正在等待调度，或已调度并等待执行。 |
| `Running` | 任务正在运行。 |
| `WaitingForChildrenToComplete` | 任务正在等待子任务（将在下一章介绍）完成。 |
| `RanToCompletion` | 任务已完成，未被取消且未抛出异常。 |
| `Canceled` | 任务已被取消（参见本章“取消任务”部分）。 |
| `Faulted` | 任务抛出了异常（参见本章“处理任务中的异常”部分）。 |



