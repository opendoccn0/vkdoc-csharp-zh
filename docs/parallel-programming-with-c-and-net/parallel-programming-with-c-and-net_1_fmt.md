## 1. 理解任务

现代生活充满了工作。想想那些在去办公室之前需要完成大量家务的职场母亲。你可能会看到她们异步地执行所有这些活动。例如，她们开始准备早餐，然后从厨房回来为孩子上学做准备。接着她们回到厨房检查食物的状态，然后又离开厨房开始为自己上班做准备。你可以看到，通过这种方式，当她们开始一项任务时，并不会等待该任务完成；相反，她们会开始下一项任务，然后返回检查前一项任务的状态。这个过程一直持续到所有任务完成。主张一次只做一件事的心理学家可能不喜欢这种方法，但与此同时，我们不能忽视人们就是这样做事的事实。编程世界试图模拟现实世界的场景。在本书中，我们将使用 C# 和 .NET 探索这些可能性。

### 步入并行开发

你可能熟悉同步方法调用，你会看到调用方方法会被阻塞，直到被调用方方法完成其执行。为了说明这一点，请考虑以下代码段：

```csharp
// 之前的代码
int temp = RetrieveSomeValue(); // 第 1 行
int result = Process(temp);// 第 2 行
// 之后的代码
```

如果你在单线程环境中执行此代码，则无法在获取第 1 行的 `temp` 值之前执行第 2 行。为什么？调用 `RetrieveSomeValue` 方法会阻塞线程，直到该方法完成执行。我们可能都熟悉这种类型的编码。事实上，我们经常执行典型的阻塞式 .NET 调用。

然而，总是依赖阻塞调用并不是一个好主意。例如，考虑当你触发一个尝试下载大文件的方法时的情况。在下载进行期间，如果你无法做任何其他工作，那肯定是个问题。解决方案是什么？你猜对了：你将选择多线程环境并选择异步操作。

你可能还会注意到，计算设备正变得日益快速。多核 CPU 的作用是不可避免的。因此，无论使用何种编程语言，开发人员都希望利用它们。这就是为什么并行编程正在成为开发强大且高度响应软件的基本技术。

并行编程既有趣又充满挑战。毫无疑问，它很难，但在过去它更难。在那个年代，开发人员有以下选择：

*   直接创建和使用线程
*   使用 `ThreadPool` 类
*   使用基于事件的异步模式
*   使用 `AsyncResult` 模式
*   使用回调方法

这些现在都不是推荐的方法。我想从构成任务并行库（TPL）基础的任务开始讨论。为什么？一旦 .NET Framework 4 发布，微软就声明了以下内容（参见 [`https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/task-based-asynchronous-programming`](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/task-based-asynchronous-programming)）：

> *TPL 是在 .NET 中编写多线程、异步和并行代码的首选 API*

注意

同样有趣的是，在幕后，任务被排队到 `ThreadPool` 类，该类决定并调整线程数量。`ThreadPool` 类遵循一些算法来控制负载平衡，以获得最大吞吐量。

### 任务并行库简介

为什么 TPL 很重要？如前所述，处理并发程序以及为应用程序添加并行性都是极具挑战性的任务。毫无疑问，这些是编程中的高级概念。TPL 旨在通过提供一组公共类型和 API 来简化这些工作。你可以在以下命名空间中找到它们：

*   `System.Threading`
*   `System.Threading.Tasks`

**作者注：** 开发者通常将包含任务并行构造的 `Parallel` 类称为 TPL。你将在第 4 章中了解 `Parallel` 类。不过，现阶段你无需为此担心。我们将逐一学习这些构造。

#### TPL 有何帮助？

微软的文档中这样描述（参见 [`https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/task-parallel-library-tpl`](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/task-parallel-library-tpl)）：

> *TPL 的* *目的* *是通过简化向应用程序添加并行性和并发性的过程，来提高开发者的生产力。*

以下是 TPL 的一些实用场景：

*   高效管理多线程环境
*   扩展并发级别
*   支持任务取消
*   管理状态
*   划分工作

你很容易猜到我们将涵盖所有这些场景。目前，你只需理解 TPL 简化了多线程场景，并帮助你编写高性能代码，而无需担心线程或其它底层细节的细枝末节。

### 任务的概念

什么是任务？微软这样描述（参见 [`https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/task-based-asynchronous-programming`](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/task-based-asynchronous-programming)）：

> *任务并行库 (TPL) 基于任务的概念，任务代表一个异步操作。在某些方面，任务类似于线程或 ThreadPool 工作项，但抽象级别更高。术语“任务并行性”指的是一个或多个独立任务并发运行。*

一个*任务*是一个代表工作单元的代码块。你使用任务来通知调度器：这个代码块可以在主执行线程继续运行的同时，在另一个单独的线程上执行。例如，考虑以下代码段：

```csharp
static void PrintNumbers()
{
    WriteLine("开始执行任务 1。");
    // 执行一些工作
    Thread.Sleep(5);
    WriteLine("任务 1 已完成。");
}
```

这可以是一个工作单元，我们可以在一个单独的线程上执行它。任务的一些常见示例包括：

*   执行计算并显示结果。
*   使用或不使用提供的输入来计算一个值。
*   请求网络资源。
*   检查网站的健康状况，例如，ping 一个网站。

#### 创建和执行任务

你可以通过多种方式创建和执行任务。让我展示一个创建并开始执行任务的示例代码段：

```csharp
Task task1=new Task(PrintNumbers);
task1.Start();
```

从 C# 9 开始，你可以使用目标类型 new 表达式。因此，上述代码可以进一步简化为：

```csharp
Task task1=new (PrintNumbers);
task1.Start();
```

基本上，你通过提供一个封装了目标代码的委托来创建任务。这个委托可以表示为命名委托、匿名方法或 lambda 表达式。这就是为什么在下面的任务示例中，我将必要的代码封装在一个 lambda 表达式中：

```csharp
Task task1 = new(
    () =>
    {
        WriteLine("开始执行任务 1。");
        // 模拟延迟
        Thread.Sleep(1);
        WriteLine("任务 1 已完成。");
    }
);
```

现在我可以像这样启动这个任务：

```csharp
task1.Start();
```

注意

我使用 `Thread.Sleep` 方法引入了延迟。稍后，你还会看到我在类似上下文中使用 `Task.Delay`，特别是在第 6 章更深入地讨论异步编程时。

##### 替代方法

我告诉过你，你可以通过多种方式创建和执行任务。这里我再介绍两种方法。

**方法 2：** 你可以使用 `Task.Run` 方法在单个操作中创建并执行任务，如下所示：

```csharp
Task task2 = Task.Run(
    () =>
    {
        WriteLine("开始执行任务 2。");
        // 模拟延迟
        Thread.Sleep(1);
        WriteLine("任务 2 已完成。");
    }
);
```

**方法 3：** 你也可以使用 `TaskFactory.StartNew` 方法在单个操作中创建并执行任务。以下代码段演示了其用法：

```csharp
Task task3 =Task.Factory.StartNew(
    () =>
    {
        WriteLine("开始执行任务 3。");
        // 模拟延迟
        Thread.Sleep(1);
        WriteLine("任务 3 已完成。");
    }
);
```

你可以选择最适合你的方法。

注意

上述方法是**显式**创建和执行任务。还有其他方法。例如，你可以使用 **Parallel.Invoke** 方法**隐式**创建和执行任务。此外，**TaskCompletionSource<TResult>** 类也能帮助你创建适用于特定场景的特化任务。不过，让我们先逐一学习这些概念。本书中的代码示例和练习会使用所有这些方法来创建和执行任务，以帮助你熟悉它们。

##### 演示 1

以下程序演示了在三个不同的线程上创建并执行三个不同的任务。这里有两个显著特点：

你将看到我刚才讨论的三种不同的任务创建和执行方法。

此外，此示例还包含了以下几行代码，以确保这些任务在控制台模式应用程序结束前完成其工作。

```
task1.Wait();
task2.Wait();
task3.Wait();
```

现在让我们看看完整的程序。

## 需要记住的要点

从 .NET 6 开始，你可能会注意到新的 C# 项目中存在隐式全局指令。这有助于你使用这些命名空间中的类型，而无需指定完全限定名称或手动添加“using 指令”。你可以在 [`https://learn.microsoft.com/en-us/dotnet/core/project-sdk/overview#implicit-using-directives`](https://learn.microsoft.com/en-us/dotnet/core/project-sdk/overview%2523implicit-using-directives) 了解更多信息。

对于本书中的 C# 项目，我没有更改默认设置。因此，你不会看到我提及以下默认可用的命名空间：

```
System
System.Collections.Generic
System.IO
System.Linq
System.Net.Http
System.Threading
System.Threading.Tasks
```

```
using static System.Console;
WriteLine("主线程开始执行。");
// 方法-1
Task task1 = new(
() =>
{
WriteLine("任务-1 开始。");
for (int i = 100; i 
{
WriteLine("任务-2 开始。");
for (int i = 210; i 
{
WriteLine("任务-3 开始。");
for (int i = 320; i < 325; i++)
{
Write($"任务-3 打印 {i}\t");
// 模拟延迟
Thread.Sleep(1);
}
WriteLine("任务-3 已完成。");
}
);
WriteLine($"主线程正在执行其他工作...");
Thread.Sleep(10);
WriteLine($"主线程已完成。");
task1.Wait();
task2.Wait();
task3.Wait();
```

### 输出

以下是示例输出（实际输出可能因系统而异）。可以看到，所有不同线程/任务的输出混合在一起，效果不错。

```
主线程开始执行。
主线程正在执行其他工作...
任务-2 开始。
任务-2 打印 210       任务-1 开始。
任务-1 打印 100       任务-3 开始。
任务-3 打印 320       任务-2 打印 211       任务-2 打印 212       任务-3 打印 321       任务-1 打印 101      任务-3 打印 322        任务-1 打印 102       任务-2 打印 213       任务-2 打印 214       任务-1 打印 103      任务-3 打印 323        主线程完成。
任务-3 打印 324       任务-1 打印 104       任务-2 完成。
任务-1 完成。
任务-3 完成。
```

### 问答环节

**问题 1.1 使用任务相比线程有哪些优势？**

以下是一些常见优势：

*   任务相对轻量级。它们能帮助你实现**细粒度并行**。

*   稍后你会看到，通过使用任务的内置 API，你可以轻松执行诸如等待、取消、延续、自定义调度或健壮的异常处理等有用操作。因此，当你选择使用任务而非线程时，你将拥有**更强的程序控制能力**。

**问题 1.2 你向我展示了使用 `Run`、`Start` 和 `StartNew` 方法来创建和执行任务。我该如何决定哪种方法最适合我？**

如果你在 Visual Studio 中查看这些方法的定义，你会看到以下内容。

`Start` 方法启动 `System.Threading.Tasks.Task`，并将其调度到指定的 `System.Threading.Tasks.TaskScheduler` 上执行。`Run` 方法将指定的工作排队到线程池上运行，并返回一个表示该工作的 `System.Threading.Tasks.Task` 对象。这是 `StartNew` 方法的一个轻量级替代方案。它帮助你使用默认值启动一个任务。这表明 `Run` 方法使用默认的任务调度器，而不管当前线程关联的是哪个任务调度器。这就是微软提供以下建议的原因（参见 [`https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/task-based-asynchronous-programming`](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/task-based-asynchronous-programming)）：

*   当不需要对任务的创建和调度进行更多控制时，`Run` 方法是创建和启动任务的首选方式。

微软进一步指出，你可以在以下情况下使用 `StartNew()` 方法：

*   创建和调度不必分离，并且你需要额外的任务创建选项或使用特定的调度器。

*   你需要向任务传递额外的状态，并且可以通过其 `Task.AsyncState` 属性检索该状态。

**注意点**

稍后，你将学习子任务（或嵌套任务）。你将了解到，通过使用 `TaskCreationOptions.AttachedToParent`，你可以将子任务附加到父任务（如果父任务允许此操作）。此选项在 `StartNew` 方法的某些重载中可用。以下是这样一个重载：

```
public Task StartNew(
Action action,
CancellationToken cancellationToken,
TaskCreationOptions creationOptions,
TaskScheduler scheduler)
{
// 一些代码
}
```

你可以这样使用它：

```
var printHelloTask = Task.Factory.StartNew(
() =>
{
WriteLine("Hello!");
},
CancellationToken.None,
TaskCreationOptions.AttachedToParent,
TaskScheduler.Default
);
```

但是，如果你使用 `Run` 方法，则无法使用类似的选项。

## 传递和返回值

在本节中，我将讨论如何向任务传递值或从任务获取计算后的值。

### 向任务传递值

让我们开始讨论向任务传递值。考虑以下代码：

```
static void PrintNumbers(int limit)
{
for (int i = 0; i < limit; i++)
{
Write($"PrintNumbers 打印 {i}\n");
// 执行剩余操作（如果有）
Thread.Sleep(1);
}
}
```

如果你想在单独的线程上执行此方法，你需要从调用线程为 `limit` 参数传递一个有效的参数。如何做到这一点？你可以使用以下代码行：

```
var task1 = new Task(() => PrintNumbers(10));
task1.Start();
```

或者，你可以使用以下代码行：

```
var task2=Task.Factory.StartNew(() => PrintNumbers(10));
```

或以下代码行：

```
var task3 = Task.Run(() => PrintNumbers(10));
```

请注意，无论哪种情况，你都传递了 lambda 表达式：

```
() => PrintNumbers(10)
```

这说明了什么？这个 lambda 不接受任何参数，但我显式地传递了所需的参数。

让我们探讨另一种方法。在撰写本文时，`Task` 类的构造函数如图 1-1 所示。

![](img/617342_1_En_1_Fig1_HTML.jpg)

一段 10 行的 C 代码。该代码片段定义了一个实现 IAsyncResult 和 IDisposable 的任务类。它包含多个构造函数，用于创建带有操作委托、可选取消令牌、创建选项和状态对象的任务，从而实现灵活的任务管理和执行。

图 1-1

Task 构造函数的重载版本

注意高亮显示的构造函数：

```
public Task(Action action, object? state);
```

同样，你也可以研究 `StartNew` 方法。在撰写本文时，`TaskFactory` 类中的 `StartNew` 方法有 16 个重载，其中之一如下：

```
public Task StartNew(Action action, object? state)
{
// 其余代码未显示
}
```

前面的两段代码让你明白，你可以向它们传递一个 `object` 参数。因此，让我介绍另一个名为 `PrintNumbersVersion2` 的函数，它接受一个 `object` 参数并执行类似的操作。如下所示：

```
static void PrintNumbersVersion2(object? state)
{
int limit = Convert.ToInt32(state);
for (int i = 0; i < limit; i++)
{
Write($"PrintNumbers 打印 {i}\n");
// 执行剩余操作（如果有）
Thread.Sleep(1);
}
}
```

这次你可以编写以下代码：

```
var task3 = new Task(PrintNumbersVersion2,10);
task3.Start();
```

或者以下代码：

```
var task4 = Task.Factory.StartNew(PrintNumbersVersion2,10);
```

到目前为止，你已经看到了五种不同的传递状态的方法。让我们总结一下：

```
// 方法-1：
var task1 = new Task(() => PrintNumbers(10));
task1.Start();
// 方法-2：
var task2=Task.Factory.StartNew(() => PrintNumbers(10));
// 方法-3：
var task3 = Task.Run(() => PrintNumbers(10));
// 方法-4：
var task4 = new Task(PrintNumbersVersion2,10);
task4.Start();
// 方法-5：
var task5 = Task.Factory.StartNew(PrintNumbersVersion2,10);
```

你可以看到，在每种方法中，我都传递了一个 `int`。但请注意，在最后两种情况下，目标方法（`PrintNumbersVersion2`）期望的是一个 `object`。因此，这两种方法会受到装箱和拆箱的影响。相反，它们看起来比方法 1、2 或 3 更简洁。最终，如何组织取决于你。

**注意**

你可以下载项目 `Demo_PassingValues` 来体验到目前为止你所看到的不同方法。

#### 从任务中返回值

执行任务时，你可能需要访问其最终值。在这种情况下，你需要使用泛型版本的 `Task` 类和 `Result` 属性。示例如下：

```
var task1 = Task.Factory.StartNew(() => 100);
var result = task1.Result;
WriteLine(result);
```

不过，Visual Studio 会帮助你识别出类型参数可以被推断，因此你可以进一步简化代码如下：

```
var task1 = Task.Factory.StartNew(() => 100);
var result = task1.Result;
WriteLine(result);
```

类似地，给定以下方法：

```
static int Add(int number1, int number2) => number1 + number2;
```

你可以编写如下代码：

```
var task2 = Task.Factory.StartNew(() => Add(5, 7));
var result2 = task2.Result;
WriteLine(result2);
```

让我们来看一个完整的程序，其中你处理一些任务，向它们传递一些值，并最终检索计算结果。

#### 演示 2

在下面的演示中，我创建了两个任务：第一个任务计算一个整数（5）的阶乘，第二个任务将两个整数（25 和 17）相加。这些任务完成后，我检索计算结果并将其显示在控制台窗口中。现在让我们来看完整的程序。

注意

在此演示中，我也可以使用 `Task.Run`。然而，从第 2 章开始，本书将大量使用 `Task.Run`。在此之前，我特意在本章中使用 `Task.Factory.StartNew` 进行一些演示。这是因为我希望你对这两种方式都熟悉。

```
using static System.Console;
WriteLine("通过执行任务传递和返回值。");
static string CalculateFactorial(int number)
{
int temp = Enumerable
.Range(1, number)
.Aggregate((x, y) => x * y);
return $"{number} 的阶乘是 {temp}";
}
static int Add(int number1, int number2) => number1 + number2;
var task1 = Task.Factory.StartNew(() => CalculateFactorial(5));
var task2 = Task.Factory.StartNew(() => Add(25, 17));
var result1 = task1.Result;
WriteLine(result1);
var result2 = task2.Result;
WriteLine($"25 和 17 的和是 {result2}");
WriteLine($"主线程已完成。");
```

#### 输出

以下是输出结果：

```
通过执行任务传递和返回值。
5 的阶乘是 120
25 和 17 的和是 42
主线程已完成。
```

#### 问答环节

**问 1.3 我注意到在上一个演示中，你没有使用** **`task1.Wait();`** **和** **`task2.Wait();`** **这两行代码。这是故意的吗？**

当你想要从任务中获取结果时，你需要等待任务完成其执行。这意味着你需要调用一个阻塞操作。通过使用 `Result` 属性，我做了同样的事情：我阻塞了调用线程，直到这些任务完成。因此，我不需要单独使用 `task1.Wait()` 或 `task2.Wait()` 这两行代码。

## 延续任务

假设有两个任务，分别称为 Task-A 和 Task-B。如果你只想在 Task-A 之后才开始执行 Task-B，你可能会倾向于使用回调。但 TPL 让这变得简单。它通过延续任务（一种异步任务）提供了这一功能。思路是一样的：一旦前置任务完成，它就会调用你想要继续的下一个任务。**在我们的示例中，Task-A 是前置任务，Task-B 是延续任务。**

你明白延续就是任务链。当你想要从前置任务向延续任务传递数据（或执行某些逻辑）时，这非常有用。TPL 在这方面提供了许多内置支持。

*   你可以调用单个延续任务，也可以调用多个延续任务。

*   你可以控制延续。例如，如果有三个任务，分别称为 Task-A、Task-B 和 Task-C，你可以决定 Task-C 只有在 Task-A 和 Task-B 都完成执行后才继续。或者，你可以决定 Task-C 不必等待 Task-A 和 Task-B 都完成；相反，当其中任何一个完成执行时，它就应该继续。

*   你可以将数据以及异常传递给延续任务。

*   如果需要，你还可以取消延续任务。这在紧急情况下，或者当你发现应用程序执行过程中反复出现某个典型错误时，通常非常有用。

### 简单延续

假设一个人想邀请他的朋友来吃晚餐。从高层次来看，让我们将整个活动分为三个不同的任务，如下所示：

1.  点餐。

2.  邀请朋友。

3.  安排晚餐。

让我们从一个简单的延续场景开始，主人决定按顺序执行这些步骤，首先点餐。然后他邀请朋友，最后安排晚餐。由于过程从点餐开始，你会在开头看到以下任务：

```
var task1 =
Task.Factory.StartNew(() => WriteLine("正在点餐。"));
```

由于邀请任务在点餐之后，这次你会注意到使用了 `ContinueWith` 方法。此方法创建一个延续，该延续在目标任务完成时执行。在撰写本文时，此方法有 20 个重载。在此示例中，我使用了 `ContinueWith` 的最简单版本，它接受一个 `Action<Task>` 作为参数。这就是为什么你会看到以下代码：

```
var task2 =
task1.ContinueWith((t) => WriteLine("正在邀请朋友。"));
```

类似地，由于安排晚餐在第二个任务（`task2`）完成之后，你会看到以下代码：

```
var task3=
task2.ContinueWith((t) => WriteLine("正在安排晚餐。"));
```

最后，为了向你显示输出消息，我将等待最终任务（`task3`）完成。这就是为什么你会在程序末尾看到以下行：

```
task3.Wait();
```

#### 演示 3

以下是完整的演示：

# 特殊延续

在上一个演示中，`task3` 跟随 `task2`，而 `task2` 又跟随 `task1`。这个流程保证了 `task3` 不可能在 `task1` 之前完成。然而，如果 `task2` 独立运行并且不跟随 `task1`，则无法保证 `task3` 会在 `task1` 之后完成（这是因为 `task3` 跟随 `task2`，而不是 `task1`）。因此，如果你想确认 `task3` 应该始终在其他任务完成后才继续，你需要对延续过程有更多的控制。让我们通过一些案例研究来考察这种特殊延续。

## 案例研究 1

假设你想确认 `task3` 在 `task1` 和 `task2` 都完成执行后才执行。在这种情况下，你会看到我使用了 `ContinueWhenAll` 方法。和往常一样，这个方法有很多重载。我将要使用以下接受两个参数的重载。该方法具有以下形式：

```csharp
public Task ContinueWhenAll
(
Task[] tasks,
Action[]> continuationAction
)
{
// 方法体未显示
}
```

这里，第一个参数接受一个前置任务数组（这意味着在继续之前，这些任务需要完成），下一个参数是 `Action` 委托，当数组中的所有任务都完成时，该委托将执行。

这就是为什么你会看到以下行，它表明在开始延续任务之前，`task1` 和 `task2` 必须完成：

```csharp
var task3 = Task.Factory.ContinueWhenAll(
new [] { task1, task2 },
tasks =>
{
WriteLine("正在安排晚餐。");
}
);
```

## 演示 4

现在让我们来看完整的程序：

```csharp
var task1 = Task.Factory.StartNew(() => WriteLine("正在点餐。"));
var task2 = Task.Factory.StartNew(() => WriteLine("正在邀请朋友。"));
var task3 = Task.Factory.ContinueWhenAll(
new [] { task1, task2 },
tasks =>
{
WriteLine("正在安排晚餐。");
}
);
task3.Wait();
```

## 输出

以下是点餐先完成时的一种可能输出：

```
正在点餐。
正在邀请朋友。
正在安排晚餐。
```

以下是邀请先完成时的另一种可能输出：

```
正在邀请朋友。
正在点餐。
正在安排晚餐。
```

## 分析

在任何情况下，你都可以看到，只有在点餐任务和邀请任务都完成后，才会安排晚餐。

### 要点提示

你可能注意到，C# 12 中的“集合表达式”功能允许我们将 `task3` 重写如下（请注意加粗部分的变化，供你参考）：

```csharp
// 使用 C#12 的“集合表达式”功能
var task3 = Task.Factory.ContinueWhenAll(
[task1, task2],
tasks =>
{
WriteLine("正在安排晚餐。");
}
);
```

## 问答环节

**问 1.4 我发现你在以下代码中没有使用 lambda 参数** `tasks` **：**

```csharp
tasks =>
{
WriteLine("正在安排晚餐。");
}
```

**这表明你可以省略该参数。是这样吗？**

观察得很仔细。我被迫使用这个参数是为了获得内置构造的支持。如果你在此处不使用该参数，将会看到以下错误：

```
CS1593 委托“Action”不接受 0 个参数
```

但当你想要分析之前完成的各个任务时，这个参数就很有用了。例如，请看以下程序：

```csharp
#region 用于问答环节
var task1 = Task.Factory.StartNew(() => "正在点餐。");
var task2 = Task.Factory.StartNew(() => "正在邀请朋友。");
var task3 = Task.Factory.ContinueWhenAll(
new Task[] { task1, task2 },
//new [] { task1, task2 }, // 也可以
// [task1,task2], // 从 C#12 开始
tasks =>
{
foreach (var task in tasks)
{
WriteLine(task.Result);
}
WriteLine("正在安排晚餐。");
}
);
task3.Wait();
#endregion
```

这段代码可以产生以下输出：

```
正在点餐。
正在邀请朋友。
正在安排晚餐。
```

**作者注：** 如注释代码所示，C# 编译器也能推断出类型 `Task<string>`。从 C# 12 开始，你可以进一步简化代码，这也显示在注释行中。

注意

你可以从 Apress 网站下载项目 `Demo4_SpecializedContinuation` 来测试演示 4 和问答环节。

## 案例研究 2

让我们再分析一个案例研究，其中只要前序任务（例如 `task1` 或 `task2`）中的任何一个完成执行，你就继续执行一个任务（例如 `task3`）。在这种情况下，你可以使用 `ContinueWhenAny`（而不是 `ContinueWhenAll`）。例如，你可以在前面的代码中将 `ContinueWhenAll` 替换为 `ContinueWhenAny`，你将得到以下任何一种输出：

**可能输出 1：**

```
正在点餐。
正在安排晚餐。
```

**可能输出 2：**

```
正在邀请朋友。
正在安排晚餐。
```

**可能输出 3：**

```
正在点餐。
正在邀请朋友。
正在安排晚餐。
```

**可能输出 4：**

```
正在邀请朋友。
正在点餐。
正在安排晚餐。
```

如今的计算机速度非常快。因此，你可能看不到可能情况 1 或可能情况 2。所以，为了演示 `ContinueWhenAny` 的工作机制，让我在 `task1` 和 `task2` 内部模拟一些延迟。我假设点餐可以比邀请朋友更快。因此，我在 `task1` 内部引入 `Thread.Sleep(10)`，在 `task2` 内部引入 `Thread.Sleep(100)`。

## 演示 5

现在让我们来看完整的程序：

```csharp
using static System.Console;
var task1 = Task.Factory.StartNew(
() =>
{
Thread.Sleep(10);
WriteLine("正在点餐。");
}
);
var task2 = Task.Factory.StartNew(
() =>
{
Thread.Sleep(100);
WriteLine("正在邀请朋友。");
}
);
var task3 = Task.Factory.ContinueWhenAny(
new[] { task1, task2 },
// [task1, task2], // 从 C#12 开始
tasks =>
{
WriteLine("正在安排晚餐。");
}
);
task3.Wait();
```

## 输出

这次获得以下输出的概率非常高：

```
正在点餐。
正在安排晚餐。
```

**作者注：** 我希望你现在已经理解了任务延续的概念。我建议你练习一个程序，在继续新任务之前检查前置任务的结果。我把这个留作你的练习。

# 嵌套任务

以下代码创建了两个 `Task` 实例，分别称为 `parent` 和 `child`。请注意，`child` 任务是在 `parent` 任务内部创建的。

```csharp
using static System.Console;
var parent = Task.Factory.StartNew(
() =>
{
WriteLine("父任务已启动。");
var child = Task.Factory.StartNew(
() =>
{
WriteLine("子任务已启动。");
// 强制一些延迟
Thread.Sleep(1000);
WriteLine("子任务已完成。");
});
WriteLine("父任务现在已完成。");
}
);
parent.Wait();
```

以下是运行此程序后的一种可能输出：

```
父任务已启动。
父任务现在已完成。
子任务已启动。
```

# 父子任务与任务状态

请注意，此输出并未反映 `child` 任务是否完成。为什么？在以下文档中，微软提供了以下信息（请参阅 [`https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/attached-and-detached-child-tasks`](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/attached-and-detached-child-tasks)）：

> *子任务（或嵌套任务）是在另一个任务（称为父任务）的用户委托中创建的 `System.Threading.Tasks.Task` 实例。子任务可以是分离的或附加的。分离的子任务是独立于其父任务执行的任务。附加的子任务是使用 `TaskCreationOptions.AttachedToParent` 选项创建的嵌套任务，其父任务未明确或默认禁止其附加。一个任务可以创建任意数量的附加和分离子任务，仅受系统资源限制。*

## 使用 TaskCreationOptions

前面的信息是不言自明的。你理解到，在前面的代码中，主线程等待父任务完成，但它不等待子任务。为了创建父子关系，我们需要将子任务附加到父任务。现在的问题是：我们如何创建这样的关系？请看以下程序，它演示了如何使用 `StartNew` 方法的重载版本来接受以下参数：`TaskCreationOptions.AttachedToParent`。

### 演示 6

这是一个示例程序，关键更改以粗体显示：

```csharp
using static System.Console;
var parent =
Task.Factory.StartNew(
() =>
{
WriteLine("父任务已启动。");
var child = Task.Factory.StartNew(
() =>
{
WriteLine("子任务已启动。");
// 强制一些延迟
Thread.Sleep(1000);
WriteLine("子任务已完成。");
},TaskCreationOptions.AttachedToParent);
WriteLine("父任务现在已完成。");
}
);
parent.Wait();
```

### 输出

运行此程序并注意输出。你可以看到，这次子任务也完成了它的执行：

```
父任务已启动。
父任务现在已完成。
子任务已启动。
子任务已完成。
```

### 问答环节

**问题 1.5 在本次演示中，您编写了以下代码：**

```csharp
parent.Wait();
```

**这意味着您并没有等待子任务完成。因此，无法保证输出结果能反映子任务是否已完成。请问这样理解正确吗？**

不正确。微软在设计架构时规定，如果您创建了父子关系，那么等待父任务会强制您等待子任务完成。

**问题 1.6 在本节开始时，当子任务未附加到父任务时，我看到输出结果并未反映子任务是否完成执行。您解释该场景时提到，在那段代码中，您只等待了父任务，而没有等待子任务。那么，如果我将** `parent.Wait();` **这一行替换为** `Task.WaitAll(parent, child);` **，我就能看到子任务是否完成执行了，对吗？**

不对。在那个代码示例中，子任务是嵌套的，因此它不在作用域内。所以，您提议的代码会导致以下编译时错误：

```
CS0103 当前上下文中不存在名称“child”
```

## 使用 TaskContinuationOptions

您已经看过一个演示，其中父任务等待子任务完成。同时，我也在控制台中打印了一条消息，说明子任务已完成。但有一种更好的方法来检查任务是否已正确完成。例如，如果您想验证子任务的状态，可以引入另一个任务，该任务将在子任务之后继续执行，如下所示：

```csharp
var statusChecker = child.ContinueWith(
task =>
{
WriteLine($"任务 ID {task.Id} 的状态是 {task.Status}。");
}, TaskContinuationOptions.AttachedToParent);
```

在这个例子中，我使用了 `ContinueWith` 方法的一个重载版本，其中第一个参数接受一个 `Action<Task>`，下一个参数指示**何时调度延续以及其行为方式。** 图 1-2 展示了 Visual Studio 中的各种延续选项。

![](img/617342_1_En_1_Fig2_HTML.jpg)

一段 21 行的 C 代码。该代码片段在系统线程任务中定义了任务延续选项。它包括诸如无、优先公平、长时间运行等选项，并影响基于任务条件和结果的延续调度、附加、取消和执行方式。

图 1-2

`TaskContinuationOptions` 的成员

如果您展开这些选项，可以看到其中更详细的信息。例如，我可以展开 `AttachedToParent` 来获取图 1-3 所示的信息。

![](img/617342_1_En_1_Fig3_HTML.jpg)

一段摘要总结了以下内容。附加到父级选项使延续成为其父任务的子任务，从而同步它们。如果父任务使用了拒绝子任务附加，则子任务保持分离状态，忽略此设置。

图 1-3

`TaskContinuationOptions` 中 `AttachedToParent` 的详细信息

### 演示 7

让我们来看一个实现。以下程序是上一个演示的修改版本，我们使用 `Status` 属性来验证子任务的状态。请注意以粗体显示的关键更改。

注意

您可以看到我使用了 `Task.CurrentId` 来获取当前正在执行的任务的 ID。在并行环境中，您可以将其用于调试目的。

```csharp
using static System.Console;
var parent = Task.Factory.StartNew(
() =>
{
WriteLine($"父任务[ID:{Task.CurrentId}]已启动。");
var child = Task.Factory.StartNew(
() =>
{
WriteLine($"子任务[ID:{Task.CurrentId}]已启动。");
Thread.Sleep(1000);
WriteLine("子任务已完成。");
}, TaskCreationOptions.AttachedToParent);
var statusChecker = child.ContinueWith(
task =>
{
WriteLine($"任务 ID {task.Id} 的状态是 {task.Status}。");
},
TaskContinuationOptions.AttachedToParent);
WriteLine("父任务现在已完成。");
}
);
parent.Wait();
```

### 输出

以下是示例输出，重要更改以粗体显示：

```
父任务[ID:9]已启动。
父任务现在已完成。
子任务[ID:10]已启动。
子任务已完成。
任务 ID 10 的状态是 RanToCompletion。
```

### 分析

`Task` 实例的生命周期会经历多个阶段。`Status` 属性用于验证当前状态。通过研究，您会发现 `TaskStatus` 是一个 `enum` 类型，并且包含许多成员。图 1-4 展示了 Visual Studio 中的成员。

![](img/617342_1_En_1_Fig4_HTML.jpg)

一段 14 行的 C 代码。该代码片段描述了系统线程任务命名空间，该命名空间为基于任务的异步编程提供了类和枚举。它包括用于管理和执行任务、处理延续以及配置任务行为的功能。

图 1-4

`Task` 实例可能的不同状态

在并发环境中，有可能在您获取任务状态值时，状态已经发生了变化。有趣的一点是，一旦达到某个状态，它就不会再回到之前的状态。例如，一旦任务达到最终状态，它就不能再回到 `Created` 状态。值得注意的是，有以下三种可能的最终状态：

*   `RanToCompletion`

*   `Canceled`

*   `Faulted`

顾名思义，这些状态具有其通常的含义。例如，`RanToCompletion` 表示任务已成功完成。类似地，`Faulted` 表示任务因未处理的异常而完成。我想无需赘述，`Canceled` 表示任务已被取消，这可能是由于用户干预、超时或任何其他应用程序逻辑等原因造成的。我将在下一章讨论取消和异常。

现在您明白了，在上一个输出中，ID 为 10 的任务已成功完成。

### 问答环节

**问题 1.7 在上一个输出中，我看到父任务和子任务的 ID 分别是 9 和 10。看起来还有很多其他任务也在运行。这是正确的吗？**

是的，我在 Visual Studio 2022 中运行了这段代码，使用的是调试配置的默认设置，其中启用了热重载。我在[`https://stackoverflow.com/questions/77726578/vs2022-versus-vs2019-how-why-are-the-additional-tasks-being-created`](https://stackoverflow.com/questions/77726578/vs2022-versus-vs2019-how-why-are-the-additional-tasks-being-created)提出了同样的问题，并得到了答案。如果你在发布配置下运行相同的代码（或禁用“热重载”设置），你会看到以下输出：

```
The parent task[id:1] has started.
The parent task has finished now.
The child task[id:2] has started.
The child task has finished.
Task id 2's status is RanToCompletion.
```

**作者注：** 要选择你偏好的配置，可以按照以下步骤操作：**右键单击解决方案资源管理器，选择配置属性和配置，然后选择调试或发布配置。**

### 要点提示

我经常在调试模式下运行程序。因此，为了在输出中获得更低的任务 ID（例如 1、2、3 等），我通常会在禁用“热重载”设置的情况下运行这些程序。

### 问题 1.8

在你的示例中，子任务成功完成了。但你告诉我任务的最终状态可能不同。例如，子任务可能遇到异常，或者有人在它运行时取消了它。你如何处理这些情况？

你可以使用不同的分支来处理不同的场景。由于我还没有讨论任务取消和异常处理，所以我向你展示了一个可以轻松完成的示例。一旦你在第 2 章中学习了如何处理这些特殊场景，下面的程序对你来说就很容易理解了。现在，你可以专注于以下代码，它演示了两种可能的情况：如果用户没有立即按下 `C` 键（更具体地说，在子任务启动后的五秒内），子任务可以成功完成。否则，它将被取消。这就是为什么你会看到以下两个分支：

```
var successHandler = child.ContinueWith(
task =>
{
WriteLine($"Task id: {task.Id} finished successfully");
},
TaskContinuationOptions.AttachedToParent |
TaskContinuationOptions.OnlyOnRanToCompletion);
var cancelHandler = child.ContinueWith(
task =>
{
WriteLine($"Task id:{task.Id} was canceled.");
},
TaskContinuationOptions.AttachedToParent |
TaskContinuationOptions.OnlyOnCanceled);
```

### 演示 8

我包含这个程序只是为了回答你的问题。由于我还没有讨论取消操作，你可能无法理解这个程序中的所有代码行。现在，你可以专注于这两个分支：一个分支处理子任务的成功完成，另一个分支处理子任务的取消。不过，如果你觉得难以理解，可以在学习了如何取消任务（在第 2 章中讨论）之后再回到这里。

以下是完整的程序：

```
using static System.Console;
var tokenSource = new CancellationTokenSource();
var token = tokenSource.Token;
var parent = Task.Factory.StartNew(
() =>
{
WriteLine("The parent task has started.");
var child = Task.Factory.StartNew(
() =>
{
WriteLine($"The child task[id:
{Task.CurrentId}] has started.");
Thread.Sleep(5000);
token.ThrowIfCancellationRequested();
WriteLine("The child task has finished.");
},
token,
TaskCreationOptions.AttachedToParent,
TaskScheduler.Default
);
var successHandler = child.ContinueWith(
task =>
{
WriteLine($"Task id: {task.Id} finished
successfully.");
},
TaskContinuationOptions.AttachedToParent |
TaskContinuationOptions.OnlyOnRanToCompletion);
var cancelHandler = child.ContinueWith(
task =>
{
WriteLine($"Task id: {task.Id} was canceled.");
},
TaskContinuationOptions.AttachedToParent |
TaskContinuationOptions.OnlyOnCanceled);
WriteLine("The parent task has finished now.");
}
);
WriteLine("Press 'c' immediately to cancel the child task.");
char ch = ReadKey().KeyChar;
if (ch == 'c')
{
WriteLine("\nTask cancellation requested.");
tokenSource.Cancel();
}
parent.Wait();
```

### 输出

以下是用户未取消任务时的示例输出：

```
Press 'c' immediately to cancel the child task.
The parent task has started.
The parent task has finished now.
The child task[id:2] has started.
The child task has finished.
Task id: 2 finished successfully.
```

以下是用户请求取消子任务时的另一个示例输出：

```
Press 'c' immediately to cancel the child task.
The parent task has started.
The parent task has finished now.
The child task[id:2] has started.
c
Task cancellation requested.
Task id: 2 was canceled.
```

## 关于等待的讨论

当你执行一个任务并分析结果时，你必须等待任务完成。现在的问题是：你如何等待？为此，有各种内置的构造，通过使用其中任何一种，你都可以设计你的应用程序。在本章中，你已经看到我使用了其中一些构造。

在本节中，我将向你展示“等待”的必要性，并讨论一些实现这一想法的有用方法。

> **注意**
> 等待一个任务实际上会阻塞当前线程。因此，在并行执行环境中，在实现这个想法之前你必须小心谨慎。

### 为什么需要等待？

首先，让我们理解为什么需要等待机制。下面的演示将给你一个概念。

#### 演示 9

这是一个运行两个简单任务的程序。让我们执行以下程序并分析一些可能的输出：

```
using static System.Console;
WriteLine("The main thread starts.");
var task1 = Task.Run(
() =>
{
WriteLine("Task1 starts.");
WriteLine("Task1 ends.");
}
);
var task2 = Task.Run(
() =>
{
WriteLine("Task2 starts.");
WriteLine("Task2 ends.");
}
);
WriteLine("The end of main.");
```

#### 输出

以下是两种可能的输出。

**输出 1：**

```
The main thread starts.
The end of main.
```

**输出 2：**

```
The main thread starts.
The end of main.
Task1 starts.
```

#### 分析

这些输出反映了以下特点：

*   主线程在`task1`和`task2`完成执行之前就结束了。
*   这些输出都没有反映`task1`或`task2`是否完成了它们的工作。

### 如何等待？

要查看这些任务的最终状态，你可能需要等待。你如何做到这一点？有不同的方法。让我在下一节中向你展示其中一些方法。

## 使用 Sleep

最简单的解决方案之一就是阻塞主线程，直到其他任务完成。下面是一个示例，我将主线程阻塞了 1000 毫秒：

```
// 前面的代码相同
Thread.Sleep(1000);
WriteLine("主线程结束。");
```

这额外添加的一行代码，增加了在控制权离开主线程之前，看到反映 `task1` 和 `task2` 已完成执行的输出的概率。以下是可能的输出：

```
主方法开始。
Task2 开始。
Task1 开始。
Task1 结束。
Task2 结束。
主线程结束。
```

使用这种方法的优点显而易见。我们可以看到，当主线程休眠时，其他任务可以执行它们的工作。这表明在休眠期间，调度器可以调度其他任务。

相反，这种方法有一个明显的问题：你可能会不必要地阻塞线程一段额外的时间。例如，在我的电脑上，如果我只阻塞主线程 500 毫秒或更少，也能看到相同的输出。然而，问题在于，由于我们无法预测这些任务完成的确切时间，我需要阻塞一个合理的时间长度。尽管如此，如果其中任何一个任务由于其他因素需要更长时间才能完成，你可能在最终输出中看不到任何任务的完成消息。这肯定是个问题！

我们不希望不必要的等待。同时，我们也不想错过任何关键信息。从这个角度来看，这是一种低效的方法。事实上，如果你在一个试图阻塞 UI 的应用程序上工作，情况可能会更糟。这就是为什么依赖 `Sleep` 方法并不总是一个好主意。

## 使用 Delay

如果你将 `Thread.Sleep` 方法替换为 `Task.Delay` 方法，你可能会看到类似的输出。例如，在前面的代码中，让我将语句 `Thread.Sleep(1000);` 替换为 `Task.Delay(1000);` 并再次运行程序。同样，我的电脑显示了不同的可能输出，其中之一如下：

```
主线程开始。
Task1 开始。
Task1 结束。
主线程结束。
Task2 开始。
Task2 结束。
```

这个输出表明 `task1` 和 `task2` 完成了它们的工作。但是，请注意这次调用线程没有被阻塞。所以，你会看到 `主线程结束。` 这一行出现在 `Task2 开始。` 之前。

事实上，Visual Studio 指出，当你使用 `Delay` 方法时，该调用未被等待，调用线程可以在调用完成之前继续执行（参见图 1-5 中显示的消息）。

![](img/617342_1_En_1_Fig5_HTML.jpg)

一个运行 10 行 C 代码的工作区的屏幕截图。该代码使用 task dot run 创建任务 1，该任务启动一个任务来打印 task 1 开始，使用 task dot delay 等待 1 秒，然后打印 task 1 结束。一个箭头指向 C S 4014 调用未被等待，并继续执行当前方法。

图 1-5

Visual Studio 确认该调用未被等待

这给了你一个提示：你应该使用 `Sleep` 进行同步暂停，而应该优先使用 `Delay` 方法进行非阻塞延迟。在本书中，你还会看到我在许多演示中使用 `Delay` 方法（特别是在第 6 章，当我在程序中使用 `async` 和 `await` 关键字时）。原因是 `Task.Delay` 在异步编程中更合适。在回答问答环节中的问题 Q1.12 时，我将更详细地比较 `Sleep` 方法和 `Delay` 方法。

### 注意

使用 `async` 和 `await` 关键字简化了异步编程。它们将在第 6 章中解释。你现在不必担心它们。

## 使用 ReadKey()

有时你会看到程序中使用了 `ReadKey()`、`Read()` 或 `ReadLine()`。使用这些方法的基本思想是阻塞执行控制，直到用户提供所需的输入。例如，你可以等待 `task1` 和 `task2` 完成，然后从键盘按下一个键来获取最终输出。以下是一些示例代码：

```
// 前面的代码相同
ReadKey();
WriteLine("主线程结束");
```

## 使用 Wait

之前你看到，通过使用 `Result` 属性，我阻塞了调用线程，直到指定的任务完成。这意味着我在等待这些任务完成。并非每个场景都需要分析任务执行的结果。事实上，一个任务可能根本不返回值。那么，让我们寻找等待技术的替代方案。

首先，让我提醒你一下你已经见过的 `Wait` 方法。当在 `Task` 实例上调用 `Wait` 方法时，你可以等待它完成。以下是我分别在 `task1` 和 `task2` 上调用 `Wait` 的示例：

```
// 前面的代码相同
task1.Wait();
task2.Wait();
WriteLine("主线程结束。");
```

这是此更改后的一些示例输出：

```
主线程开始。
Task2 开始。
Task2 结束。
Task1 开始。
Task1 结束。
主线程结束。
```

## 使用 WaitAll

你可以等待一组任务完成，而不是等待单个任务完成。在这种情况下，你使用 `WaitAll` 方法，并将你想要等待的任务对象作为参数提供。以下是一个示例：

```
// 前面的代码相同
Task.WaitAll(task1, task2);
WriteLine("主线程结束。");
```

此更改也可以产生反映两个任务都完成执行的输出。

### 注意

你可以从 Apress 网站下载项目 `Demo9_DiscussionOnWaiting`，在你的电脑上运行并验证所有这些程序片段。

## 使用 WaitAny

假设有多个任务，但你希望等待其中任何一个完成。在这种情况下，你可以像下面这样使用 `WaitAny` 方法：

```
// 前面的代码相同
Task.WaitAny(task1, task2);
WriteLine("主线程结束。");
```

为了向你展示此更改的效果，让我在 `task2` 中引入一个小延迟，如下所示：

```
var task2 = Task.Run(
() =>
{
WriteLine("Task2 开始。");
// 这里引入一个小延迟
Thread.Sleep(10);
WriteLine("Task2 结束。");
}
);
```

现在运行程序。从这些输出中，你会看到当至少有一个任务完成其执行时，主线程就完成了。这里我包含了一些示例，显示当主线程完成时，`task1` 完成了执行，但 `task2` 未能完成。

**输出-1：**

```
主线程开始。
Task1 开始。
Task1 结束。
主线程结束。
Task2 开始。
```

**输出-2：**

```
主线程开始。
Task1 开始。
Task1 结束。
主线程结束。
```

### 要点提示

请记住以下几点：

*   在你的电脑上可能会看到不同的输出。

*   这些方法有各种重载。例如，在撰写本文时，`Wait` 方法有六种不同的重载。使用这些重载版本，你可以提供最长等待时间、一个 `CancellationToken` 实例，或者同时提供两者，以便在等待期间进行监控。

## 使用 WhenAny

再次观察之前的输出。你可以看到 `The end of main.` 这一行出现在 `task1` 执行完毕之后。如果你反复运行该程序，你永远不会看到这一行出现在任何任务完成执行之前。这是因为，在使用 `WaitAny` 时，调用线程会被阻塞，直到其中任何一个任务完成执行。有趣的是，还有另一个名为 `WhenAny` 的方法，它不会阻塞调用线程。

考虑以下代码，我将 `WaitAny` 替换为 `WhenAny`：

```
// 之前的代码相同
Task.WhenAny(task1, task2);
WriteLine("The end of main.");
```

以下是一个示例输出，你可以看到主线程在 `task1` 和 `task2` 之前完成：

```
The main thread starts.
Task1 starts.
The end of main.
Task1 ends.
Task2 starts.
```

为了更清晰地说明这个概念，让我对现有程序进行一些修改，如下所示：

```
// 之前的代码相同
var task=Task.WhenAny(task1, task2);
WriteLine("The end of main.");
WriteLine($"Task1's ID: {task1.Id} Task2's ID: {task2.Id}");
WriteLine($"Completed task id: {task.Result.Id}");
```

现在运行这个修改后的程序。以下输出证实了使用 `WhenAny` 不会阻塞调用线程。这就是为什么我包含一个可能的输出来向你展示 `The end of main.` 这一行出现在 `task1` 或 `task2` 完成执行之前。以下是一个示例输出：

```
The main thread starts.
The end of main.
Task1's ID: 1 Task2's ID: 2
Task1 starts.
Task1 ends.
Completed task ID: 1
Task2 starts.
```

注意

你可以从 Apress 网站下载项目 `Demo10_DiscussingWaitAnyAndWhenAny`，在你的计算机上运行并验证这些新的程序片段。

### 等待取消

在某些情况下，你需要为任务可能被取消做好准备。在这些情况下，你需要一个取消令牌。由于这个主题既重要又庞大，我将在下一章讨论它。

### 问答环节

`Q1.9` 在一些文章中，我看到使用了 `Thread.SpinWait` 而不是 `Thread.Sleep`。它们有何不同？

`SpinWait` 方法对于实现锁很有用，但不适用于普通应用程序。当你使用自旋等待时，调度程序不会将控制权传递给其他任务，这意味着它避免了上下文切换。文档在 [`https://learn.microsoft.com/en-us/dotnet/api/system.threading.thread.spinwait?view=net-7.0`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.thread.spinwait%253Fview%253Dnet-7.0) 中说明如下：

> 在极少数情况下，避免上下文切换是有利的，例如当你知道状态变化即将发生时，可以在循环中调用 `SpinWait` 方法。`SpinWait` 执行的代码旨在防止在多处理器计算机上可能发生的问题。例如，在采用超线程技术的多 Intel 处理器计算机上，`SpinWait` 可以在某些情况下防止处理器资源枯竭。

注意

.NET Framework 类（如 `Monitor` 和 `ReaderWriterLock`）在内部使用 `SpinWait` 方法。尽管如此，微软建议你使用内置的同步类来实现你的目的，而不是直接使用此方法。（我在第 3 章和附录 A 中讨论了不同的同步技术。）我也建议不要使用此方法，原因很简单：`SpinWait` 接受一个整数参数，该参数表示要执行的 CPU 循环迭代次数。因此，等待时间取决于处理器的速度。

值得注意的是，你也可以使用 `SpinUntil` 方法。在撰写本文时，此方法有三个重载版本。

```
SpinUntil(Func)
SpinUntil(Func, Int32)
SpinUntil(Func, TimeSpan)
```

让我向你展示如何使用最简单的版本，该版本会一直自旋直到指定条件满足。以下是一个示例，我等待直到 `task1` 正确完成其执行：

```
// 之前的代码相同。
SpinWait.SpinUntil(() => task1.Status == TaskStatus.RanToCompletion);
WriteLine("The end of main.");
```

对此程序进行此更改后，以下是可能的输出：

```
The main thread starts.
Task2 starts.
Task1 starts.
Task1 ends.
The end of main.
```

请注意，这次输出显示 `task1` 完成了执行，但并未反映 `task2` 是否完成了执行。因此，关键要点是存在不同的等待方式。你可以使用对你更方便的那一种。

要点说明

我只提及那些足以让你理解本书其余部分的方法。如前所述，这些方法也有各种重载版本。

`Q1.10` “这些方法也有各种重载版本。”我如何了解它们？

你可以遵循任何传统方法。例如，你可以使用 Visual Studio 的智能感知或阅读微软的文档来了解它们。例如，图 1-6 显示 `Sleep` 方法有两个重载版本，第一个版本接受一个 `int` 参数。

![](img/617342_1_En_1_Fig6_HTML.jpg)

一个包含 C 代码的工作区截图。`Thread.Sleep` 将当前线程挂起指定的毫秒数。它会暂停执行，允许其他具有相同优先级的线程在此期间运行。

图 1-6

`Sleep` 方法有两个重载版本

`Q1.11` 你能给我一个使用 `WhenAny` 或 `WaitAny` 的例子吗？在这两个方法之间，你更喜欢使用哪一个？

假设你正在处理两个不同的任务，每个任务处理不同的 URL。让我们进一步假设每个 URL 都可以帮助你测试网站的当前运行状况。你明白这些链接中的任何一个都足以检查网站的当前状态。因此，你的程序可以执行这些任务，并在获取数据后立即继续执行。在这种情况下，你可以使用 `WhenAny` 或 `WaitAny`。

除非有充分的理由，否则在这种情况下我会选择 `WhenAny`，因为它是非阻塞的。这是因为，如果一个任务等待从一组任务中获取通知，而由于某些不可预测的情况，这些任务都无法完成，那么使用 `WaitAny` 也可能导致死锁。

`Q1.12` 在 `Thread.Sleep` 和 `Task.Delay` 之间，你更喜欢哪一个？

`Sleep` 方法会挂起调用线程，这在某些场景下可能并不理想。这个问题已经讨论过，所以我在此不再赘述。然而，对于简单的演示，这个方法很方便；因此，我在其他演示中也使用了它。一旦你读完本书，我假设你将清楚地了解异步编程在并行执行环境中是如何工作的。在大多数情况下，你会希望使用 `Delay` 方法。显而易见的原因是，调用 `Delay` 方法不会导致调用线程被阻塞。这就是为什么使用 `Delay` 方法可以帮助你构建响应更快的 UI。

一旦你熟悉了 `async/await` 编程，你将学会可以编写如下代码：`await Task.Delay(1000)`；但是，你不能编写像 `await Task.Sleep(10);` 这样的代码。

在使用 `Delay` 方法时，你也可以将其分配给一个任务，并在稍后的时间点进行等待，如下所示：

```
Task task= Task.Delay(1000);
// 在此处执行某些操作
await task;
```

你还应该注意，`Delay` 方法有各种重载，其中许多接受 `CancellationToken` 作为参数（这将在下一章讨论）。使用此参数，你可以避免中止线程，并优雅地终止它。

## 练习

请尝试完成以下练习，以检验你的理解程度。

**要点提示**

如前所述，所有代码示例均在 Visual Studio 中启用了“隐式全局 using”功能。因此，你不会看到我提及以下默认可用的命名空间：

```
System
System.Collections.Generic
System.IO
System.Linq
System.Net.Http
System.Threading
System.Threading.Tasks
```

同样的说明也适用于本书中的所有练习。

**E1.1** 你能预测以下程序的输出吗？

```
using static System.Console;
Task printHelloTask = new (
() => WriteLine("Hello!")
);
WriteLine("End.");
```

**E1.2** 你能预测以下程序的输出吗？

```
using static System.Console;
Task printHelloTask = new(
() => WriteLine("Hello!")
);
printHelloTask.Start();
WriteLine("End.");
```

**E1.3** 你能预测以下程序的输出吗？

```
using static System.Console;
var saySomething = (string msg = "Hello") => msg;
var printHelloTask = Task.Factory.StartNew(
() =>
{
Thread.Sleep(1000);
WriteLine(saySomething());
}
);
printHelloTask.Wait();
WriteLine("End.");
```

**E1.4** 你能预测以下程序的输出吗？

```
using static System.Console;
var calculate = Task.Run(() => GetTotal(5));
WriteLine(calculate.Result);
WriteLine("End.");
static int GetTotal(int count)
{
int total = 0;
for (int i = 1; i <= count; i++)
{
total += i*2;
}
return total;
}
```

**E1.5** 从 C# 12 开始，我们可以将主构造函数定义为类声明的一部分。示例如下：

# 任务编程

## 代码示例

```csharp
class Employee( string name,int id)
{
private string _name=name;
private int _id = id;
public override string ToString()
{
return $"Name:{_name} Id:{_id}";
}
}
```

你可以按如下方式创建 `Employee` 类的实例：

```csharp
Employee emp = new("Bob", 1);
```

现在假设有两个任务，第一个任务将创建一个 `Employee` 实例。第二个任务将紧随第一个任务之后，并执行以下步骤：首先，它将验证第一个任务是否成功完成了流程。此外，它还将打印当前日期和时间。你能编写一个满足这些条件的程序吗？（本练习中，你无需处理异常或取消操作。）

## 练习

**E1.6** 考虑两个网站，例如 [`www.google.com`](http://www.google.com) 和 [`www.yahoo.com`](http://www.yahoo.com)。你可能知道，一个主机名可以关联多个 IP 地址。你能编写一个涉及多个任务的程序，其中一个任务打印与主机名关联的 IP 地址，另一个任务 ping 这些网站并显示结果吗？（假设你的计算机已连接到互联网。此外，本练习中你无需处理异常或取消操作。）

**E1.7** 你能预测以下程序的输出吗？

```csharp
using static System.Console;
var helloTask = Task.Run(() =>
{
WriteLine("Hello reader!");
var aboutTask = Task.Factory.StartNew(() =>
{
Task.Delay(1000);
WriteLine("How are you?");
}, TaskCreationOptions.AttachedToParent);
});
helloTask.Wait();
```

**E1.8** 判断 **对/错：**

1.  任务有三种可能的最终状态：`RanToCompletion`、`Canceled` 和 `Faulted`。

2.  当你在父任务内部创建子任务时，默认情况下它是分离的。

3.  父任务总是等待其子任务完成。

4.  等待任务完成会阻塞调用线程。

5.  `WaitAny` 方法会阻塞调用线程，但 `WhenAny` 方法不会阻塞调用线程。

## 总结

本章让你快速了解了任务编程。讨论从介绍 TPL 开始，并描述了任务创建和执行的各个方面。它还描述了实现任务完成等待机制的不同方法。

简而言之，本章回答了以下问题：

*   什么是任务，如何创建任务？

*   如何将值传入任务并从任务返回值？

*   如何实现简单的任务延续以及条件延续机制？

*   如何创建分支以使用条件延续机制？

*   如何检查当前任务的状态？

*   如何使用等待机制确保任务在应用程序结束前完成执行？

## 练习解答

以下是本章练习的参考答案集。

### E1.1

程序将输出以下内容：

```
End.
```

请注意，你已创建了任务，但尚未启动此任务。

### E1.2

程序可能显示不止一种输出。你可能认为它会打印以下内容：

```
Hello!
End.
```

但是，请注意你没有等待任务完成执行。因此，你可能会在看到 `Hello` 之前看到 `End.`。

```
End.
Hello!
```

输出中也有可能只看到 `End.`，如果任务需要额外的时间才能启动的话。为了验证这一点，你可以运行以下代码，通过在任务中引入一些延迟，我增加了主线程提前结束的可能性：

```csharp
using static System.Console;
Task printHelloTask = new(
() =>
{
Thread.Sleep(1000);
WriteLine("Hello!");
}
);
printHelloTask.Start();
WriteLine("End.");
```

### E1.3

C# 12 允许你为 lambda 表达式上的参数定义默认值。因此，代码将毫无问题地编译。结果，这次输出也是可预测的，因为主线程必须等待任务完成。所以，你将看到以下输出：

```
Hello!
End.
```

### E1.4

你将看到以下输出：

```
End.
[提示: 1*2+2*2+3*2+4*2+5*2=30]
```

### E1.5

以下是基于本章所学功能的示例程序：

```csharp
using static System.Console;
var createEmp = Task.Factory.StartNew(
() =>
{
Employee emp = new("Bob", 1);
WriteLine($"Created an employee with {emp}");
}
)
.ContinueWith(
task =>
{
WriteLine($"Was the previous task completed?
{task.IsCompletedSuccessfully}");
WriteLine($"Current time:{DateTime.Now}");
}
);
createEmp.Wait();
class Employee( string name,int id)
{
private string _name=name;
private int _id = id;
public override string ToString()
{
return $"Name: {_name} Id: {_id}";
}
}
```

以下是示例输出：

```
Created an employee with Name: Bob Id: 1
Was the previous task completed? True
Current time:12/24/2023 12:06:25 PM
```

### E1.6

以下是满足条件的示例程序：

```csharp
using System.Net;
using System.Net.NetworkInformation;
using static System.Console;
List websites = ["www.google.com", "www.yahoo.com"];
// 等同于:
// List websites = new() {
// "www.google.com", "www.yahoo.com" };
var task1= Task.Run(()=>PrintHostNameAndIPs(websites));
var task2 = Task.Run(() => PingAll(websites));
Task.WaitAll(task1, task2);
void PrintHostNameAndIPs(List urls)
{
urls.ForEach(url =>
{
IPAddress[] ips = Dns.GetHostAddresses(url);
WriteLine($"{url}'s IP addresses are:");
ips.ToList().ForEach(WriteLine);
WriteLine("--------------");
});
}
void PingAll(List urls)
{
urls
.Select(PingSite)
.ToList()
.ForEach(url => WriteLine($"{url.Address} ping
status: {url.Status}  "));
}
static PingReply PingSite(string url)
{
return new Ping().Send(url);
}
```

以下是示例输出：

```
www.google.com's IP addresses are:
2404:6800:4009:826::2004
142.250.183.196

www.yahoo.com's IP addresses are:
2406:8600:f040:1fa::3000
2406:8600:f040:1fa::2000
27.123.43.204
27.123.43.205

2404:6800:4009:826::2004 ping status: Success
2406:8600:f040:1fa::3000 ping status: Success
```

**要点提示**

我使用了 C# 12 中引入的“集合表达式”功能。此功能允许你按如下方式创建列表：

```csharp
List websites = ["www.google.com", "www.yahoo.com"];
```

这行代码等同于以下代码：

```csharp
List websites = new()
{
"www.google.com",
"www.yahoo.com"
};
```

#### 补充说明

所示程序更偏向函数式风格，而非面向对象。如果你倾向于 OOP，可以考虑以下替代方案，关键变更以**粗体**标出：

# 任务与并行编程示例

## 代码示例

```csharp
using System.Net;
using System.Net.NetworkInformation;
using static System.Console;
List websites = ["www.google.com", "www.yahoo.com"];
var task1 = Task.Run(() => PrintHostNameAndIPsOOP(websites));
var task2 = Task.Run(() => PingAllOOP(websites));
Task.WaitAll(task1, task2);
void PrintHostNameAndIPsOOP(List urls)
{
    foreach (string url in urls)
    {
        IPAddress[] ips = Dns.GetHostAddresses(url);
        WriteLine($"{url}'s IP addresses are:");
        foreach (IPAddress ip in ips)
        {
            WriteLine(ip);
        }
        WriteLine("--------------");
    }
}
void PingAllOOP(List urls)
{
    List pingReplies = new();
    foreach (string url in urls)
    {
        pingReplies.Add(PingSite(url));
    }
    foreach (PingReply reply in pingReplies)
    {
        WriteLine($"{reply.Address} ping status:\n{reply.Status}");
    }
}
static PingReply PingSite(string url)
{
    return new Ping().Send(url);
}
```

### E1.7

在我的计算机上，该程序显示以下输出：

```
Hello reader!
```

这是因为应用程序在 `aboutTask` 完成执行之前就终止了。使用 `ReadKey` 或 `ReadLine()` 方法，你可以控制程序，直到看到以下输出：

```
Hello reader!
How are you?
```

你可能会对此感到疑惑。请注意，我使用了 `Run` 方法，而不是 `StartNew` 方法。请实现以下变更（以粗体标出）：

```csharp
var helloTask = Task.Factory.StartNew(() =>
{
    WriteLine("Hello reader!");
    var aboutTask = Task.Factory.StartNew(() =>
    {
        Task.Delay(1000);
        WriteLine("How are you?");
    }, TaskCreationOptions.AttachedToParent);
});
helloTask.Wait();
```

你可以预期看到以下输出：

```
Hello reader!
How are you?
```

在此上下文中，我还建议你查看在线文档，其中说明如下（参见 [`https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.taskfactory.startnew?view=net-8.0`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.taskfactory.startnew%253Fview%253Dnet-8.0)）：

> 从 .NET Framework 4.5 开始，你可以使用 `Task.Run(Action)` 方法作为使用默认参数调用 `StartNew(Action)` 的快捷方式。但请注意，这两种方法在行为上存在差异：`Task.Run(Action)` 默认不允许使用 `TaskCreationOptions.AttachedToParent` 选项启动的子任务附加到当前 `Task` 实例，而 `StartNew(Action)` 则允许。

### E1.8

答案如下：

1.  任务有三种可能的最终状态：`RanToCompletion`、`Canceled` 和 `Faulted`。[正确]

2.  当你在父任务内部创建子任务时，默认情况下它是分离的。[正确]

3.  父任务总是等待其子任务完成。[错误]

    [提示：对于附加子任务，该陈述为真；但对于分离子任务，则为假。]

4.  等待任务完成会阻塞调用线程。[正确]

5.  `WaitAny` 方法会阻塞调用线程，但 `WhenAny` 方法不会阻塞调用线程。[正确]