# 第 2 章

■ ■ ■

## 任务编程

*清单 2-1. Hello Task*

```
using System;
using System.Threading.Tasks;

namespace Listing_01 {
    class Listing_01 {
        static void Main(string[] args) {
            Task.Factory.StartNew(() => {
                Console.WriteLine("Hello World");
            });
            // wait for input before exiting
            Console.WriteLine("Main method complete. Press enter to finish.");
            Console.ReadLine();
        }
    }
}
```

## Hello Task

你是否感到不同？你的大脑是否因新任务编程模型的多功能性、实用性和通用灵活性而迸发灵感？可能没有，但别失望。清单 2-1 展示了如何启动一个简单的任务，但它尚未开始展现`任务编程库`的强大之处。

本章将为你介绍基础知识。如果你曾使用过.NET 经典线程，你会发现，标准化创建和管理任务的基本构建块，能大幅减少编写并行应用程序所需的代码量。如果你是并行编程新手，那么请花时间仔细阅读每一节——这些技巧将贯穿你编写的每一个程序。

我们将从`Task`类开始，它是`任务编程库`（TPL）的核心。我将向你展示如何使用新的标准化特性来创建和启动不同类型的`Task`、取消它们、等待它们完成、读取其结果，以及如何处理异常。

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 2 章 ■ 任务编程

首先，快速浏览第一个代码清单；它包含了一些关键构建块，你将在本书中反复看到它们，并在自己的代码中使用。请注意导入的命名空间：`using System.Threading.Tasks;`

这个命名空间是我们将花费大量时间与之打交道的，你将在本书几乎所有示例中看到它；它包含了并行编程的关键类。另一个重要的命名空间是`System.Threading`，你可能知道它是经典.NET 线程类的大本营。该命名空间包含的类，我们将在第 4 章协调多个任务工作时使用。

第一个清单中最重要的部分如下：

```
Task.Factory.StartNew(() => {
    Console.WriteLine("Hello World");
});
```

这是你第一次见到`System.Threading.Tasks.Task`类，它是并行编程的基础类。我们使用静态方法`Task.Factory.StartNew()`来创建一个简单的`Task`，其主体向控制台打印一条消息。这是创建无需输入数据且不产生结果的任务的最简单方式。你将在后续章节中学习如何创建和启动更复杂的任务。

这就是我们的第一个（简单的）并行程序。运行该程序会产生以下结果：

```
Main method complete. Press enter to finish.
Hello World
```

## 创建和启动任务

要创建最简单的`Task`，你只需要一个任务主体，即一个代表你想要并行执行的工作负载的委托或操作。清单 2-1 中的`Task`有一个简单的主体，其工作负载包括向控制台打印一条消息。我们使用 lambda 表达式定义了`Task`主体，这也是本书中最常用的形式。表 2-1 总结了使用`Task`的不同方式以及本节中演示它们的清单。

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 2 章 ■ 任务编程

*表 2-1. 任务入门*

| 问题 | 解决方案 | 清单 |
|------|----------|------|
| 创建并启动一个简单任务 | 调用静态方法`Task.Factory.StartNew()`，并传入一个`Action`委托作为参数。 | 2-1 |
| 创建一个新的`Task`，以`Action`委托作为参数。在`Task`实例上调用`Start()`方法。 | 2-2 |
| 为任务提供状态 | 创建一个新的`Task`，以`Action<object>`委托和一个对象作为构造函数参数。 | 2-3 和 2-4 |
| 从任务获取结果 | 创建一个新的`Task<T>`，其中`T`是你想要的结果类型，并使用`Action`或`Action<object>`委托作为构造函数参数。在任务主体中使用`return`关键字创建结果。通过调用阻塞属性`Task.Result`来读取结果。 | 2-5 |
| 调用静态方法`Task.Factory.StartNew<T>()`（其中`T`是你想要的结果类型），并传入一个`Action`或`Action<object>`委托作为参数。在任务主体中使用`return`关键字创建结果。通过调用阻塞属性`Task.Result`来读取结果。 | 2-6 |

## 创建简单任务

要执行一个简单的`Task`，请创建一个新的`Task`类实例，并传入一个`System.Action`委托作为构造函数参数，该委托代表你想要执行的工作负载。你可以显式创建`Action`委托，使其引用一个命名方法，使用匿名函数，或使用 lambda 函数。创建`Task`实例后，调用`Start()`方法，你的`Task`就会被传递给*任务调度器*，该调度器负责分配线程来执行工作。我们将在第 4 章详细讨论任务调度器。清单 2-2 展示了创建和启动简单任务的不同方式。

简单的`Task`虽然通常很有用，但由于缺乏数据输入和结果输出而受到限制。TPL 提供了创建既有输入又有输出的`Task`的方法，我将在后续章节中向你展示所有可用选项。

*清单 2-2. 创建基本任务的四种方式*

```
using System;
using System.Threading.Tasks;

namespace Listing_02 {
    class Listing_02 {
        static void Main(string[] args) {
            // 使用 Action 委托和命名方法
            Task task1 = new Task(new Action(printMessage));

            // 使用匿名委托
            Task task2 = new Task(delegate {
                printMessage();
            });

            // 使用 lambda 表达式和命名方法
            Task task3 = new Task(() => printMessage());

            // 使用 lambda 表达式和匿名方法
            Task task4 = new Task(() => {
                printMessage();
            });

            task1.Start();
            task2.Start();
            task3.Start();
            task4.Start();

            // 等待输入后再退出
            Console.WriteLine("Main method complete. Press enter to finish.");
            Console.ReadLine();
        }

        static void printMessage() {
            Console.WriteLine("Hello World");
        }
    }
}
```

运行清单 2-2 中的代码，会得到调用`printMessage()`方法四次的结果，如下所示：

```
Main method complete. Press enter to finish.
Hello World
Hello World
Hello World
Hello World
```



清单 2-1 使用 `Task.Factory.StartNew()` 方法创建并启动一个 `Task`。清单 2-2 所示方法与 `Factory.StartNew()` 方法之间的差异很小，但微软建议对简单、短期的任务使用 `Factory.StartNew()`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 2 章 ■ 任务编程

**提示** 不能对已运行过的 `Task` 调用 `Start()` 方法。如果需要重复执行已完成 `Task` 的工作，必须创建另一个具有相同工作负载的 `Task` 实例。

## 设置任务状态

可以通过传入 `System.Action<object>` 实例和表示状态的对象作为命令行参数来为 `Task` 提供状态。设置 `Task` 状态可以让多个 `Task` 对不同数据执行相似的工作负载。例如，假设我们希望上一示例中的四个 `Task` 向控制台输出不同的消息，以便知道哪个技术输出了哪条消息。我们创建 `Action<object>` 实例来设置每个任务要输出的消息，并在创建 `Task` 时使用它们。清单 2-3 展示了如何实现。

*清单 2-3 添加任务状态*

```
using System;
using System.Threading.Tasks;

namespace Listing_03 {
    class Listing_03 {
        static void Main(string[] args) {

            // 使用 Action 委托和命名方法
            Task task1 = new Task(new Action<object>(printMessage),
                "First task");

            // 使用匿名委托
            Task task2 = new Task(delegate (object obj) {
                printMessage(obj);
            }, "Second Task");

            // 使用 Lambda 表达式和命名方法
            // 注意：如果只有一个参数，Lambda 表达式的参数无需加引号
            Task task3 = new Task((obj) => printMessage(obj), "Third task");

            // 使用 Lambda 表达式和匿名方法
            Task task4 = new Task((obj) => {
                printMessage(obj);
            }, "Fourth task");

            task1.Start();
            task2.Start();
            task3.Start();
            task4.Start();

            // 等待输入后退出
            Console.WriteLine("Main method complete. Press enter to finish.");
            Console.ReadLine();
        }

        static void printMessage(object message) {
            Console.WriteLine("Message: {0}", message);
        }
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

这个示例可能看起来没什么用，直到我们选择一种创建 `Task` 的技术，并利用状态特性一次性创建多个任务。清单 2-4 展示了如何以更清晰简洁的方式获得与清单 2-3 相同的效果。现在，我们可以创建多个 `Task`，每个任务的主体代码语句相同，但操作不同的状态数据。

*清单 2-4 使用任务状态创建多个任务*

```
using System;
using System.Threading.Tasks;

namespace Listing_04 {
    class Listing_04 {
        static void Main(string[] args) {

            string[] messages = { "First task", "Second task",
                "Third task", "Fourth task" };

            foreach (string msg in messages) {
                Task myTask = new Task(obj => printMessage((string)obj), msg);
                myTask.Start();
            }

            // 等待输入后退出
            Console.WriteLine("Main method complete. Press enter to finish.");
            Console.ReadLine();
        }

        static void printMessage(string message) {
            Console.WriteLine("Message: {0}", message);
        }
    }
}
```

请注意，我们显式地将状态数据转换为字符串，以便在清单 2-4 的 Lambda 表达式中调用 `printMessage()` 方法。向 `Task` 构造函数传递状态的唯一方法是使用 `Action<object>`，因此如果需要访问特定类型的成员，必须显式转换或强制转换。运行清单 2-4 中的代码会产生以下结果：

[www.it-ebooks.info](http://www.it-ebooks.info/)

```
Main method complete. Press enter to finish.
Message: Second task
```


### 消息：第四项任务

### 消息：第一项任务

### 消息：第三项任务

运行代码时，消息打印的顺序可能与这些结果中显示的顺序不同。任务调度器决定如何分配线程来执行`Task`，且顺序可能发生变化。

## 获取结果

要从`Task`获取结果，请创建`Task<T>`的实例，其中`T`是结果类型，并在`Task`主体中`return`该类型的实例。要读取结果，请调用所创建`Task`的`Result`属性。

这非常简单易行。清单 2-5 展示了两个返回结果的`Task`，其中一个使用了状态，另一个没有。

*清单 2-5. 从任务中获取结果*

```
using System;
using System.Threading.Tasks;

namespace Listing_05 {
    class Listing_05 {
        static void Main(string[] args) {

            // 创建任务
            Task<int> task1 = new Task<int>(() => {
                int sum = 0;
                for (int i = 0; i < 100; i++) {
                    sum += i;
                }
                return sum;
            });

            // 启动任务
            task1.Start();

            // 输出结果
            Console.WriteLine("Result 1: {0}", task1.Result);

            // 使用状态创建任务
            Task<int> task2 = new Task<int>(obj => {
                int sum = 0;
                int max = (int)obj;
                for (int i = 0; i < max; i++) {
                    sum += i;
                }
                return sum;
            }, 100);

            // 启动任务
            task2.Start();

            // 输出结果
            Console.WriteLine("Result 2: {0}", task2.Result);

            // 等待输入后退出
            Console.WriteLine("Main method complete. Press enter to finish.");
            Console.ReadLine();
        }
    }
}
```

读取`Result`属性会等待，直到调用该属性的`Task`完成。在清单 2-5 中，这意味着第二个`Task`要等到第一个`Task`完成后才会启动，因为我们在创建并启动第二个`Task`之前，先调用了第一个`Task`的`Result`属性。

在清单 2-1 中，我们可以使用静态方法`Task.Factory.StartNew()`来创建并启动一个新的`Task`。`Task.Factory`还包含`StartNew<T>`方法，该方法可以一步创建并启动`Task<T>`，如清单 2-6 所示。

*清单 2-6. 使用任务工厂获取结果*

```
using System;
using System.Threading.Tasks;

namespace Listing_06 {
    class Listing_06 {
        static void Main(string[] args) {

            // 创建任务
            Task<int> task1 = Task.Factory.StartNew<int>(() => {
                int sum = 0;
                for (int i = 0; i < 100; i++) {
                    sum += i;
                }
                return sum;
            });

            // 输出结果
            Console.WriteLine("Result 1: {0}", task1.Result);

            // 等待输入后退出
            Console.WriteLine("Main method complete. Press enter to finish.");
            Console.ReadLine();
        }
    }
}
```

## 指定任务创建选项

`Task`的某些构造函数重载允许指定`System.Threading.Tasks.TaskCreationOptions`枚举中的值。我们将在本书后面讨论这些选项所涉及的类，但为了完整性，表 2-2 列出了它们。

*表 2-2. TaskCreationOptions 枚举的成员*

| 成员 | 描述 |
|--------|-------------|
| `None` | 使用默认的任务创建选项 |
| `PreferFairness` | 请求任务调度器尽可能公平地调度任务（有关任务调度器的更多信息，请参见第 4 章。） |
| `LongRunning` | 指定任务将长时间运行，这是对任务调度器的一个提示（有关任务调度器的更多信息，请参见第 4 章。） |
| `AttachedToParent` | 指定子任务在任务层次结构中附加到父任务（有关子任务和父任务的更多信息，请参见第 4 章。） |

## 标识任务



`Task.CurrentId`属性返回一个唯一的`int`，用于标识当前`Task`。如果在`Task`主体外部调用此属性，它将返回`null`。

## 取消任务

TPL（任务并行库）中标准化的新领域之一是取消任务。这看起来可能是一件奇怪的事情，尤其是如果你习惯于使用经典的.NET 线程编写自己的取消代码。新方法使并行代码更简单、更一致，并降低了在执行取消操作时遇到一些最常见问题的风险，正如我们在本章后面讨论让线程休眠时所看到的那样。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 2 章 ■ 任务编程

创建一个可取消的`Task`需要四个步骤：

1. 创建一个新的`System.Threading.CancellationTokenSource`实例：`CancellationTokenSource tokenSource = new CancellationTokenSource()`
2. 调用`CancellationTokenSource.Token`属性以获取一个`System.Threading.CancellationToken`：`CancellationToken token = tokenSource.Token;`
3. 使用`Action`或`Action<object>`委托以及步骤 2 中的`CancellationToken`作为构造函数参数，创建一个新的`Task`或`Task<T>`：`Task task1 = new Task(new Action(myMethod), token);`
4. 像往常一样，在`Task`或`Task<T>`上调用`Start()`方法。

要取消一个`Task`，只需在步骤 1 中创建的`CancellationTokenSource`上调用`Cancel()`方法。

任务取消是*协作式*的，这意味着.NET Framework 不会强制你的任务结束；你必须监控用于创建任务的`CancellationToken`，并在检测到已请求取消时停止任务。将取消令牌传递给`Task`构造函数，允许.NET Framework 避免启动依赖于已被取消的令牌的任务。

表 2-3 提供了可用于取消任务的不同机制的快速总结，我将在以下各节中描述每一种机制。

*表 2-3. 取消任务*

| 问题 | 解决方案 | 列表 |
| --- | --- | --- |
| 创建一个可取消的任务 | 通过创建`System.Threading.CancellationTokenSource`的新实例并访问`Token`属性来获取`System.Threading.CancellationToken`。将该令牌作为`Task`类的构造函数参数使用。 | 2-7 |
| 取消一个任务 | 在`CancellationTokenSource`上调用`Cancel()`方法。 | 2-7 |
| 取消多个任务 | 在多个`Task`的构造函数中使用单个`CancellationToken`，并在`CancellationTokenSource`上调用`Cancel()`方法。 | 2-10 |
| 监控多个令牌 | 通过调用`CancellationTokenSource.CreateLinkedTokenSource()`方法创建一个复合取消源。 | 2-11 |
| 轮询任务取消 | 每次任务主体循环迭代时，检查`CancellationToken`的`IsCancellationRequested`属性。如果此属性返回`true`，则释放你正在使用的所有资源，并抛出一个`OperationCanceledException`实例。 | 2-7 |
| 轮询任务取消 | 调用`Token.ThrowIfCancellationRequested()`方法来检查取消，并在单个代码语句中抛出一个`OperationCanceledException`实例。 | 2-8 |

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 2 章 ■ 任务编程

| 问题 | 解决方案 | 列表 |
| --- | --- | --- |
| 使用委托进行任务取消 | 向`Token.Register()`方法传递一个`Action`委托。当调用`CancellationTokenSource.Cancel()`方法时，将调用该委托。 | 2-8 |
| 使用等待句柄进行任务取消 | 调用`Token.WaitHandle.WaitOne()`方法来阻塞调用线程，直到调用`CancellationTokenSource.Cancel()`方法。 | 2-9 |
| 确定任务是否被取消 | 读取`Task.IsCancelled`属性，如果`Task`被取消，该属性返回`true`。 | 2-12 |

## 通过轮询监控取消



许多任务主体包含循环以迭代处理数据。你可以利用循环迭代，通过轮询`CancellationToken`类的`IsCancellationRequested`属性来检查任务是否已被取消。如果该属性返回`true`，你需要跳出循环并释放所有持有的资源（如网络连接、事务容器等）。

你还必须在任务主体中抛出一个`System.Threading.OperationCanceledException`实例；这是你确认取消的方式，如果忘记这样做，任务的状态将无法正确设置。以下代码片段展示了轮询取消的任务主体循环的基本结构：

```
while (true) {
    if (token.IsCancellationRequested) {
        // tidy up and release resources
        throw new OperationCanceledException(token);
    } else {
        // do a unit of work
    }
}
```

如果你没有任何需要释放的资源，可以通过调用`CancellationToken.ThrowIfCancellationRequested()`方法来简化代码，该方法将一步完成取消检查并抛出异常。这会将循环结构修改如下：

```
while (true) {
    token.ThrowIfCancellationRequested();
    // do a unit of work
}
```

清单 2-7 演示了如何创建可取消的任务并通过轮询检查取消。

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 2 章 ■ 任务编程

*清单 2-7. 取消一个任务*

```
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_07 {
    class Listing_07 {
        static void Main(string[] args) {
            // create the cancellation token source
            CancellationTokenSource tokenSource
                = new CancellationTokenSource();
            // create the cancellation token
            CancellationToken token = tokenSource.Token;
            // create the task
            Task task = new Task(() => {
                for (int i = 0; i < int.MaxValue; i++) {
                    if (token.IsCancellationRequested) {
                        Console.WriteLine("Task cancel detected");
                        throw new OperationCanceledException(token);
                    } else {
                        Console.WriteLine("Int value {0}", i);
                    }
                }
            }, token);
            // wait for input before we start the task
            Console.WriteLine("Press enter to start task");
            Console.WriteLine("Press enter again to cancel task");
            Console.ReadLine();
            // start the task
            task.Start();
            // read a line from the console.
            Console.ReadLine();
            // cancel the task
            Console.WriteLine("Cancelling task");
            tokenSource.Cancel();
            // wait for input before exiting
            Console.WriteLine("Main method complete. Press enter to finish.");
            Console.ReadLine();
        }
    }
}
```

使用委托监控取消

你可以向`CancellationToken`注册一个委托，当调用`CancellationTokenSource.Cancel()`方法时，该委托将被调用。你可以将此作为清单 2-7 中检查取消方法的替代方案，这在你的任务依赖于其他异步操作（如 I/O 读取）时非常有用。你还可以利用委托功能在取消发生时收到通知；这在 UI 应用程序中很有用。清单 2-8 展示了如何使用委托功能。

*清单 2-8. 使用委托监控取消*

```
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_08 {
    class Listing_08 {
        static void Main(string[] args) {
            // create the cancellation token source
            CancellationTokenSource tokenSource
                = new CancellationTokenSource();
            // create the cancellation token
            CancellationToken token = tokenSource.Token;
            // create the task
            Task task = new Task(() => {
                for (int i = 0; i < int.MaxValue; i++) {
                    if (token.IsCancellationRequested) {
                        Console.WriteLine("Task cancel detected");
                        throw new OperationCanceledException(token);
                    } else {
                        Console.WriteLine("Int value {0}", i);
                    }
                }
            }, token);
```



## 任务编程

## 取消委托

```csharp
// 注册一个取消委托
token.Register(() => {
    Console.WriteLine(">>>>>> 委托已调用\n");
});
```

`清单 2-8` 与`清单 2-7`非常相似，不同之处在于它使用`CancellationToken`类的`Register()`方法注册了一个取消委托，如清单中加粗代码所示。`Register()`方法接受`Action`或`Action<object>`实例。后者允许你向委托传递一个状态对象，其方式与向任务委托传递状态时类似。当`Task`被取消时，你所指定的`Action`会被执行。在`清单 2-8`中，该操作是打印一条简单的消息。

```csharp
// 等待输入后再启动任务
Console.WriteLine("按回车键启动任务");
Console.WriteLine("再次按回车键取消任务");
Console.ReadLine();

// 启动任务
task.Start();

// 从控制台读取一行输入
Console.ReadLine();

// 取消任务
Console.WriteLine("正在取消任务");
tokenSource.Cancel();

// 退出前等待输入
Console.WriteLine("主方法执行完毕。按回车键结束。");
Console.ReadLine();
```

## 使用等待句柄监控取消

监控任务取消的第三种方法是调用`CancellationToken.WaitHandle`属性的`WaitOne()`方法。我将在本书后面深入介绍等待句柄，但就本章而言，只需知道：当你调用`WaitOne()`方法时，它会阻塞，直到创建该令牌（即你正在使用的等待句柄所属的令牌）的`CancellationTokenSource`上调用了`Cancel()`方法。

`清单 2-9`演示了如何使用等待句柄进行取消监控。创建了两个`Task`，其中`task2`调用了`WaitOne()`方法，该方法会阻塞，直到第一个`Task`被取消。

### 清单 2-9. 使用等待句柄进行取消监控

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_09 {
    class Listing_09 {
        static void Main(string[] args) {

            // 创建取消令牌源
            CancellationTokenSource tokenSource
                = new CancellationTokenSource();

            // 创建取消令牌
            CancellationToken token = tokenSource.Token;

            // 创建任务
            Task task1 = new Task(() => {
                for (int i = 0; i < int.MaxValue; i++) {
                    if (token.IsCancellationRequested) {
                        Console.WriteLine("检测到任务取消");
                        throw new OperationCanceledException(token);
                    } else {
                        Console.WriteLine("整数值 {0}", i);
                    }
                }
            }, token);

            // 创建第二个任务，该任务将使用等待句柄
            Task task2 = new Task(() => {
                // 等待句柄
                token.WaitHandle.WaitOne();
                // 输出一条消息
                Console.WriteLine(">>>>> 等待句柄已释放");
            });

            // 等待输入后再启动任务
            Console.WriteLine("按回车键启动任务");
            Console.WriteLine("再次按回车键取消任务");
            Console.ReadLine();

            // 启动任务
            task1.Start();
            task2.Start();

            // 从控制台读取一行输入
            Console.ReadLine();

            // 取消任务
            Console.WriteLine("正在取消任务");
            tokenSource.Cancel();

            // 退出前等待输入
            Console.WriteLine("主方法执行完毕。按回车键结束。");
            Console.ReadLine();
        }
    }
}
```

## 取消多个任务

在创建多个`Task`时，你可以使用单个令牌，并通过一次调用`CancellationTokenSource.Cancel()`方法将它们全部取消。`清单 2-10`展示了这一操作。

### 清单 2-10. 取消多个任务

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
```



```csharp
namespace Listing_10 {

class Listing_10 {

static void Main(string[] args) {

// 创建取消令牌源
CancellationTokenSource tokenSource
= new CancellationTokenSource();

// 创建取消令牌
CancellationToken token = tokenSource.Token;

// 创建任务
Task task1 = new Task(() => {
for (int i = 0; i < int.MaxValue; i++) {
token.ThrowIfCancellationRequested();
Console.WriteLine("任务 1 - 整数值 {0}", i);
}
}, token);

Task task2 = new Task(() => {
for (int i = 0; i < int.MaxValue; i++) {
token.ThrowIfCancellationRequested();
Console.WriteLine("任务 2 - 整数值 {0}", i);
}
}, token);

// 等待输入后再启动任务
Console.WriteLine("按回车键启动任务");
Console.WriteLine("再次按回车键取消任务");
Console.ReadLine();

// 启动任务
task1.Start();
task2.Start();

// 从控制台读取一行输入
Console.ReadLine();

// 取消任务
Console.WriteLine("正在取消任务");
tokenSource.Cancel();

// 等待输入后再退出
Console.WriteLine("Main 方法执行完毕。按回车键结束。");
Console.ReadLine();

}
}
}
```

## 创建复合取消令牌

你可以创建一个由多个 `CancellationToken` 组成的令牌，当其中任何一个底层令牌被取消时，该复合令牌也会被取消。通过调用 `System.Threading.CancellationTokenSource.CreateLinkedTokenSource()` 方法并传入你想要关联的 `CancellationToken` 即可实现。结果会返回一个新的 `CancellationToken`，你可以正常使用它。清单 2-11 演示了创建和使用复合取消令牌的过程。

*清单 2-11. 使用复合取消令牌*

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_11 {

class Listing_11 {

static void Main(string[] args) {

// 创建取消令牌源
CancellationTokenSource tokenSource1 = new CancellationTokenSource();
CancellationTokenSource tokenSource2 = new CancellationTokenSource();
CancellationTokenSource tokenSource3 = new CancellationTokenSource();

// 使用多个令牌创建复合令牌源
CancellationTokenSource compositeSource =
CancellationTokenSource.CreateLinkedTokenSource(
tokenSource1.Token, tokenSource2.Token, tokenSource3.Token);

// 使用复合令牌创建一个可取消的任务
Task task = new Task(() => {
// 等待令牌被取消
compositeSource.Token.WaitHandle.WaitOne();

// 抛出取消异常
throw new OperationCanceledException(compositeSource.Token);
}, compositeSource.Token);

// 启动任务
task.Start();

// 取消其中一个原始令牌
tokenSource2.Cancel();

// 等待输入后再退出
Console.WriteLine("Main 方法执行完毕。按回车键结束。");
Console.ReadLine();

}
}
}
```

## 判断任务是否已被取消

你可以通过检查 `IsCancelled` 属性来判断一个 `Task` 是否已被取消，如果该 `Task` 被取消，该属性将返回 `true`。清单 2-12 演示了此属性的用法。

*清单 2-12. 使用 Task.isCancelled 属性*

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_12 {

class Listing_12 {

static void Main(string[] args) {

// 创建取消令牌源
CancellationTokenSource tokenSource1 = new CancellationTokenSource();

// 创建取消令牌
CancellationToken token1 = tokenSource1.Token;

// 创建第一个任务，我们将让它完整运行
Task task1 = new Task(() => {
for (int i = 0; i < 10; i++) {
```



```csharp
token1.ThrowIfCancellationRequested();
Console.WriteLine("Task 1 - Int value {0}", i);
}
}, token1);

// 创建第二个取消令牌源
CancellationTokenSource tokenSource2 = new CancellationTokenSource();
// 创建取消令牌
CancellationToken token2 = tokenSource2.Token;
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 2 章 ■ 任务编程

```csharp
// 创建第二个任务，我们将取消它
Task task2 = new Task(() => {
    for (int i = 0; i < int.MaxValue; i++) {
        token2.ThrowIfCancellationRequested();
        Console.WriteLine("Task 2 - Int value {0}", i);
    }
}, token2);

// 启动所有任务
task1.Start();
task2.Start();

// 取消第二个令牌源
tokenSource2.Cancel();

// 输出每个任务的取消详情
Console.WriteLine("Task 1 cancelled? {0}", task1.IsCanceled);
Console.WriteLine("Task 2 cancelled? {0}", task2.IsCanceled);

// 等待输入后退出
Console.WriteLine("Main method complete. Press enter to finish.");
Console.ReadLine();

}
}
}
```

清单 2-12 中的代码创建了两个`Task`，每个任务都使用来自不同`CancellationTokenSource`的`CancellationToken`进行构造。第二个`Task`的`CancellationTokenSource`被取消，但第一个`Task`允许正常完成。每个任务的`IsCanceled`属性值会被打印出来。运行代码会产生类似以下的结果：

```
Task 1 cancelled? False
Task 2 cancelled? True
Task 1 - Int value 0
...
Task 1 - Int value 9
Main method complete. Press enter to finish.
```

## 等待时间流逝

让`Task`等待一段指定的时间可能很有用，例如，在继续执行`Task`之前，你需要定期轮询某个状态。让`Task`这样等待被称为*休眠*。你可以指定`Task`休眠的时间段，它会一直等待直到该时间段过去，此时`Task`将唤醒并继续执行。

*表 2-4. 让任务休眠*

| 问题 | 解决方案 | 清单 |
|---------|----------|---------|
| 使用等待句柄休眠。 | 创建一个`CancellationTokenSource`，并通过调用`CancellationToken.WaitHandle.WaitOne()`实例方法（指定休眠的毫秒数）来使用`CancellationToken`等待句柄。`Task`将休眠直到指定时间过去或令牌被取消。 | 2-13 |
| 使用经典.NET 线程休眠。 | 调用静态`Thread.Sleep()`方法，指定休眠的毫秒数。此方法不监视取消令牌。 | 2-14 |
| 使用自旋等待休眠。 | 调用静态`Thread.SleepWait()`方法，指定等待的 CPU 循环次数。请谨慎使用此技术。 | 2-15 |

### 使用取消令牌等待句柄

让`Task`休眠的最佳方法是使用`CancellationToken`的等待句柄，你在之前的“取消任务”部分已经见过。创建`CancellationTokenSource`的实例，并读取`Token`属性以获取`CancellationToken`实例。使用`WaitHandle`属性，并调用重载的`WaitOne()`方法。在“取消任务”部分，你看到了不带参数的版本，它会导致调用线程等待，直到调用`CancellationTokenSource.Cancel()`方法。

然而，此方法的其他重载允许你使用`Int32`或`TimeSpan`指定等待的时间段。当你指定一个时间段时，`WaitOne()`方法将使任务休眠指定的毫秒数，或者直到`CancellationToken`被取消，以先发生者为准。清单 2-13 演示了其工作原理。

*清单 2-13. 让任务休眠*

```csharp
using System;
using System.Threading;
```



`using System.Threading.Tasks;`

`namespace Listing_13 {`

`class Listing_13 {`

`static void Main(string[] args) {`

`// 创建取消令牌源`

`CancellationTokenSource tokenSource = new CancellationTokenSource();`

`// 创建取消令牌`

`CancellationToken token = tokenSource.Token;`

`// 创建第一个任务，我们将让它完全运行`

`Task task1 = new Task(() => {`
`for (int i = 0; i < Int32.MaxValue; i++) {`
`// 让任务休眠 10 秒`
`bool cancelled = token.WaitHandle.WaitOne(10000);`
`// 打印一条消息`
`Console.WriteLine("任务 1 - 整数值 {0}。已取消？{1}", i, cancelled);`
`// 检查是否已被取消`
`if (cancelled) {`
`throw new OperationCanceledException(token);`
`}`
`}`
`}, token);`

`// 启动任务`
`task1.Start();`

`// 等待输入后再退出`
`Console.WriteLine("按回车键取消令牌。");`
`Console.ReadLine();`

`// 取消令牌`
`tokenSource.Cancel();`

`// 等待输入后再退出`
`Console.WriteLine("主方法执行完毕。按回车键结束。");`
`Console.ReadLine();`
`}`
`}`
`}`

**清单 2-13** 创建了一个 `Task`，它会打印一条消息，然后使用 `WaitOne()` 方法休眠 10 秒。如果你运行这段代码，消息会持续打印，直到你按下回车键，此时 `CancellationToken` 会被取消，导致 `Task` 再次唤醒。请记住，`WaitOne()` 方法会一直等待，直到指定的时间过去或令牌被取消，以先发生者为准。如果令牌已被取消，`CancellationToken.WaitHandle.WaitOne()` 方法返回 `true`；如果时间已过，则返回 `false`，导致任务因指定时间已过而唤醒。

我更喜欢这种让任务休眠的技术，因为它能对令牌的取消做出即时响应。稍后你会看到，这是对经典线程模型的一种改进。

### 使用经典休眠方式

由于 TPL 在底层使用了经典的 .NET 线程支持，你可以使用经典的线程技术来让 `Task` 休眠。调用静态的 `Thread.Sleep()` 方法，并将时间间隔作为参数传入。**清单 2-14** 重新编写了之前的示例，以使用这种技术。

*清单 2-14. 使用经典线程休眠*

`using System;`
`using System.Threading;`
`using System.Threading.Tasks;`

`namespace Listing_14 {`
`class Listing_14 {`
`static void Main(string[] args) {`

`// 创建取消令牌源`
`CancellationTokenSource tokenSource = new CancellationTokenSource();`
`// 创建取消令牌`
`CancellationToken token = tokenSource.Token;`

`// 创建第一个任务，我们将让它完全运行`
`Task task1 = new Task(() => {`
`for (int i = 0; i < Int32.MaxValue; i++) {`
`// 让任务休眠 10 秒`
`Thread.Sleep(10000);`
`// 打印一条消息`
`Console.WriteLine("任务 1 - 整数值 {0}", i);`
`// 检查任务是否被取消`
`token.ThrowIfCancellationRequested();`
`}`
`}, token);`

`// 启动任务`
`task1.Start();`

`// 等待输入后再退出`
`Console.WriteLine("按回车键取消令牌。");`
`Console.ReadLine();`

`// 取消令牌`
`tokenSource.Cancel();`

`// 等待输入后再退出`
`Console.WriteLine("主方法执行完毕。按回车键结束。");`
`Console.ReadLine();`
`}`
`}`
`}`

这种技术的关键区别在于，取消令牌并不会立即取消任务，因为 `Thread.Sleep()` 方法会阻塞，直到指定的时间过去，然后才会检查取消状态。在这个简单的示例中，这意味着在令牌被取消后，任务最多还会继续存在（尽管处于休眠状态）长达 10 秒。



[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 2 章 ■ 任务编程

### 使用自旋等待

本章收录自旋等待技术是为了内容的完整性，但我建议不要使用它。当你使用另外两种休眠技术时，执行任务的线程在休眠时会放弃其在调度中的执行机会，从而让其他线程获得执行机会。负责管理任意时刻运行线程的调度器，需要执行一些工作来确定下一个应运行的线程并使其执行。你可以通过一种称为自旋等待的技术来避免调度器执行这些工作：线程不会放弃其执行机会，而是在 CPU 上进入一个非常紧凑的循环。清单 2-13 演示了如何使用`Thread.SpinWait()`方法执行自旋等待。

*清单 2-15\. 通过自旋等待休眠*

```
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_15 {
    class Listing_15 {
        static void Main(string[] args) {

            // 创建取消令牌源
            CancellationTokenSource tokenSource = new CancellationTokenSource();

            // 创建取消令牌
            CancellationToken token = tokenSource.Token;

            // 创建第一个任务，我们将让它完全运行
            Task task1 = new Task(() => {
                for (int i = 0; i < Int32.MaxValue; i++) {
                    // 让任务休眠 10 秒
                    Thread.SpinWait(10000);

                    // 输出一条消息
                    Console.WriteLine("任务 1 - 整数值 {0}", i);

                    // 检查任务是否被取消
                    token.ThrowIfCancellationRequested();
                }
            }, token);

            // 启动任务
            task1.Start();

            // 等待输入后再退出
            Console.WriteLine("按回车键取消令牌。");
            Console.ReadLine();

            // 取消令牌
            tokenSource.Cancel();

            // 等待输入后再退出
            Console.WriteLine("Main 方法执行完毕。按回车键结束。");
            Console.ReadLine();
        }
    }
}
```

传递给`Thread.SpinWait()`方法的整数参数是紧凑 CPU 循环应执行的次数，而所需的时间取决于系统的速度。自旋等待最常用于获取同步锁，这将在下一章中描述。自旋等待的问题在于，你的任务不会停止使用 CPU；它只是消耗指定数量的 CPU 周期。这种方法会扭曲调度过程的行为，如果你错误地使用自旋锁，应用程序可能会出现一些相当奇怪的行为。我的建议是避免使用自旋锁，因为它可能引发的问题远多于它解决的问题。很少有应用程序不能依赖更稳健且可预测的休眠技术。

## 等待任务

当我向你展示如何从`Task`获取结果时，你了解到调用`Task.Result`会等待任务完成。你也可以通过使用`Task`类中的其他方法来等待任务完成，而无需读取结果。如果你想等待一个不返回结果的`Task`，或者需要在任务之间进行一些基本的协调，这会很有用。你可以等待单个`Task`完成，等待多个`Task`完成，或者等待多个`Task`中的第一个完成。表 2-5 提供了等待任务技术的快速总结。

*表 2-5\. 等待任务*

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 等待单个任务。 | 调用`Task`实例上的`Wait()`方法，可以选择提供最大等待持续时间和一个在等待期间监视的`CancellationToken`。 | 2-16 |
| 等待一组任务。 | 调用静态的`Task.WaitForAll()`方法，提供一个`Task`数组作为参数，并可以选择指定最大等待持续时间和一个在等待期间监视的`CancellationToken`。 | 2-17 |
| 等待一组任务中的第一个。 | 调用静态的`Task.WaitAny()`方法，提供一个`Task`数组作为参数，并可以选择指定最大等待持续时间和一个在等待期间监视的`CancellationToken`。 | 2-18 |


## 任务编程

## 等待单个任务

您可以通过调用`Wait()`实例方法来等待单个`Task`完成。调用方法将不会返回，直到`Task`实例完成、被取消或抛出异常。有关如何处理异常的详细信息，请参阅下一节；有关取消任务的详细信息，请参阅上一节。您可以通过使用`Wait()`方法的重载版本来有条件地等待任务。表 2-6 显示了重载版本。

*表 2-6. `Task.Wait()`实例方法的重载版本*

| 方法 | 描述 |
|------|------|
| `Wait()` | 等待直到`Task`完成、被取消或抛出异常。 |
| `Wait(CancellationToken)` | 等待直到`CancellationToken`被取消，或`Task`完成、被取消或抛出异常。 |
| `Wait(Int32)` | 等待指定的毫秒数过去，或`Task`完成、被取消或抛出异常（以先发生者为准）。 |
| `Wait(TimeSpan)` | 等待指定的`TimeSpan`过去，或`Task`完成、被取消或抛出异常（以先发生者为准）。 |
| `Wait(Int32, CancellationToken)` | 等待指定的毫秒数过去，等待`CancellationToken`被取消，或等待`Task`完成、被取消或抛出异常（以先发生者为准）。 |

清单 2-16 演示了如何使用`Wait()`的一些重载版本。

*清单 2-16. 等待单个任务*

```
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_16 {
    class Listing_16 {
        static void Main(string[] args) {
            // create the cancellation token source
            CancellationTokenSource tokenSource = new CancellationTokenSource();
            // create the cancellation token
            CancellationToken token = tokenSource.Token;

            // create and start the first task, which we will let run fully
            Task task = createTask(token);
            task.Start();

            // wait for the task
            Console.WriteLine("Waiting for task to complete.");
            task.Wait();
            Console.WriteLine("Task Completed.");

            // create and start another task
            task = createTask(token);
            task.Start();

            Console.WriteLine("Waiting 2 secs for task to complete.");
            bool completed = task.Wait(2000);
            Console.WriteLine("Wait ended - task completed: {0}", completed);

            // create and start another task
            task = createTask(token);
            task.Start();

            Console.WriteLine("Waiting 2 secs for task to complete.");
            completed = task.Wait(2000, token);
            Console.WriteLine("Wait ended - task completed: {0} task cancelled {1}", completed, task.IsCanceled);

            // wait for input before exiting
            Console.WriteLine("Main method complete. Press enter to finish.");
            Console.ReadLine();
        }

        static Task createTask(CancellationToken token) {
            return new Task(() => {
                for (int i = 0; i < 5; i++) {
                    // check for task cancellation
                    token.ThrowIfCancellationRequested();
                    // print out a message
                    Console.WriteLine("Task - Int value {0}", i);
                    // put the task to sleep for 1 second
                    token.WaitHandle.WaitOne(1000);
                }
            }, token);
        }
    }
}
```

指定时间段的那些重载版本返回一个`Boolean`结果，如果`Task`在持续时间过去之前完成，则该结果为`true`，否则为`false`。

> **注意** 如果`Task`抛出异常，则在调用`Wait()`方法时会重新抛出该异常。有关更多详细信息，请参阅本章的“处理任务中的异常”部分。



## 任务编程

## 等待多个任务

您可以使用静态`Task.WaitAll()`方法等待多个任务完成。此方法在所有作为参数传递的任务完成、被取消或引发异常之前不会返回。`WaitAll()`方法被重载，并遵循与`Task.Wait()`实例方法相同的签名模式（详情见表 2-5）。清单 2-17 演示了如何等待多个任务。

> **提示**：使用此方法时，如果`Task`已完成其工作负载、被取消或引发异常，则视为完成。如果您的任务中有一个或多个引发了异常，`WaitAll()`方法将引发异常。有关详细信息，请参阅本章的“处理异常”部分。

*清单 2-17. 等待多个任务*

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_17 {
    class Listing_17 {
        static void Main(string[] args) {
            // 创建取消令牌源
            CancellationTokenSource tokenSource = new CancellationTokenSource();
            // 创建取消令牌
            CancellationToken token = tokenSource.Token;

            // 创建任务
            Task task1 = new Task(() => {
                for (int i = 0; i < 5; i++) {
                    // 检查任务是否被取消
                    token.ThrowIfCancellationRequested();
                    // 输出消息
                    Console.WriteLine("Task 1 - Int value {0}", i);
                    // 让任务休眠 1 秒
                    token.WaitHandle.WaitOne(1000);
                }
                Console.WriteLine("Task 1 complete");
            }, token);

            Task task2 = new Task(() => {
                Console.WriteLine("Task 2 complete");
            }, token);

            // 启动任务
            task1.Start();
            task2.Start();

            // 等待任务完成
            Console.WriteLine("Waiting for tasks to complete.");
            Task.WaitAll(task1, task2);
            Console.WriteLine("Tasks Completed.");

            // 等待输入后退出
            Console.WriteLine("Main method complete. Press enter to finish.");
            Console.ReadLine();
        }
    }
}
```

在清单中，我们创建了两个任务，其中一个比另一个花费更长时间完成。请注意，我们创建了可取消的任务，因为我们希望使用`CancellationToken`等待句柄通过让第一个任务休眠来减慢其执行速度。我们启动两个任务，然后调用`Task.WaitAll()`，该方法会阻塞，直到两个任务都完成。

## 等待多个任务中的任意一个

`Task.WaitAny()`方法等待一组任务中的任意一个完成，此方法有多个重载，所有重载都接受一个`Task`数组。该方法会等待直到指定的任意一个`Task`完成，并返回已完成`Task`的数组索引。如果您使用接受额外参数的重载，返回值`-1`表示在任意任务完成之前，时间已过期或`CancellationToken`已被取消。清单 2-18 演示了`WaitAny()`方法。

> **提示**：使用此方法时，如果`Task`已完成其工作负载、被取消或引发异常，则视为完成。如果您的任务中有一个或多个引发了异常，`WaitAny()`方法将引发异常。有关详细信息，请参阅本章的“处理异常”部分。

*清单 2-18. 使用 WaitAny 方法*

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

namespace Listing_18 {
    class Listing_18 {
        static void Main(string[] args) {
            // 创建取消令牌源
            CancellationTokenSource tokenSource = new CancellationTokenSource();
            // 创建取消令牌
            CancellationToken token = tokenSource.Token;

            // 创建任务
            Task task1 = new Task(() => {
                for (int i = 0; i < 5; i++) {
```



