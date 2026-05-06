# C# 异步编程进阶

## 进一步简化异步代码编写

`async`和`await`关键字进一步简化了异步代码的编写过程。与本章中的所有示例相比，当你使用新的`async`和`await`关键字时，编译器将自动为你生成大量线程处理代码，这些代码使用了`System.Threading`和`System.Threading.Tasks`命名空间中的众多成员。

## C# `async`和`await`关键字初探（更新至 7.1、9.0）

C#的`async`关键字用于限定方法、Lambda 表达式或匿名方法应以异步方式*自动*调用。是的，这是真的。只需使用`async`修饰符标记方法，.NET Core 运行时就会创建一个新的执行线程来处理当前任务。此外，当你调用异步方法时，`await`关键字将*自动*暂停当前线程的任何进一步活动，直到任务完成，从而使调用线程可以自由继续执行。

为了说明这一点，创建一个名为`FunWithCSharpAsync`的控制台应用程序，并添加一个名为`DoWork()`的方法，该方法强制调用线程等待五秒钟。以下是目前的代码：

```csharp
Console.WriteLine(" Fun With Async ===>");
Console.WriteLine(DoWork());
Console.WriteLine("Completed");
Console.ReadLine();

static string DoWork()
{
    Thread.Sleep(5_000);
    return "Done with work!";
}
```

根据本章的学习，你知道如果运行该程序，你需要等待五秒钟才能执行其他操作。如果这是一个图形应用程序，整个屏幕将被锁定，直到工作完成。

如果你使用本章之前展示的任何技术来使程序更具响应性，你将面临大量工作。然而，自 .NET 4.5 起，你可以编写以下 C# 代码：

```csharp
...
string message = await DoWorkAsync();
Console.WriteLine(message);
...

static async Task<string> DoWorkAsync()
{
    return await Task.Run(() =>
    {
        Thread.Sleep(5_000);
        return "Done with work!";
    });
}
```

如果你使用`Main()`方法作为入口点（而不是顶级语句），则需要将该方法标记为`async`，这是 C# 7.1 引入的特性。

```csharp
static async Task Main(string[] args)
{
    ...
    string message = await DoWorkAsync();
    Console.WriteLine(message);
    ...
}
```

> **注意**：使用`async`修饰`Main()`方法的能力是 C# 7.1 的新特性。C# 9.0 中添加的顶级语句隐式地是`async`的。

请注意`await`关键字位于将要异步调用的方法名称*之前*。这一点很重要：如果你使用`async`关键字修饰方法，但内部没有至少一个`await`中心的方法调用，那么你实际上构建的是一个同步方法调用（实际上，编译器会给出一个警告）。

现在，请注意你需要使用`System.Threading.Tasks`命名空间中的`Task`类来重构你的`Main()`（如果你使用`Main()`）和`DoWork()`方法（后者已重命名为`DoWorkAsync()`）。基本上，不是直接返回特定的返回值（在当前示例中是`string`对象），而是返回一个`Task<T>`对象，其中泛型类型参数`T`是底层实际的返回值。如果方法没有返回值（如`Main()`方法），则使用`Task`而不是`Task<T>`。

`DoWorkAsync()`的实现现在直接返回一个`Task<T>`对象，即`Task.Run()`的返回值。`Run()`方法接受一个`Func<>`或`Action<>`委托，正如你在本文中已经了解的，你可以使用 Lambda 表达式来简化操作。基本上，你的新版本`DoWorkAsync()`本质上是在说：

*当你调用我时，我将运行一个新任务。该任务将使调用线程休眠五秒钟，完成后返回一个字符串返回值。我将把这个字符串放入一个新的`Task<string>`对象中，并返回给调用者。*

将`DoWorkAsync()`的新实现翻译成更自然（诗意）的语言后，你对`await`标记的真正作用有了更深入的理解。该关键字总是修饰返回`Task`对象的方法。当逻辑流程到达`await`标记时，调用线程在此方法中被挂起，直到调用完成。如果这是一个图形应用程序，用户可以在`DoWorkAsync()`方法执行期间继续使用 UI。

## `SynchronizationContext`与`async/await`

`SynchronizationContext`的官方定义是一个基类，提供无同步的自由线程上下文。虽然这个初始定义不太明确，但官方文档进一步说明：

*此类实现的同步模型的目的是允许公共语言运行时的内部异步/同步操作能够与不同的同步模型正确配合。*

该声明，结合你对多线程的了解，阐明了问题。回想一下，GUI 应用程序（WinForms、WPF）不允许辅助线程直接访问控件，而必须委托该访问。我们已经在 WPF 示例中看到了`Dispatcher`对象。对于未使用 WPF 的控制台应用程序，此限制不存在。这些就是所指的不同同步模型。考虑到这一点，让我们更深入地研究`SynchronizationContext`。

`SynchronizationContext`是一种类型，它提供了一个虚拟的`Post`方法，该方法接受一个要异步执行的委托。这为框架提供了一种模式，以适当地处理异步请求（WPF/WinForms 的调度，非 GUI 应用程序的直接执行等）。它提供了一种将工作单元排队到上下文并跟踪未完成异步操作数量的方法。

正如我们之前讨论的，当委托排队异步执行时，它被调度到单独的线程上运行。此细节由 .NET Core 运行时处理。这通常使用 .NET Core 运行时托管线程池完成，但可以通过自定义实现进行覆盖。

虽然这些底层工作可以通过代码手动管理，但`async/await`模式完成了大部分繁重工作。当等待异步方法时，它会利用目标框架的`SynchronizationContext`和`TaskScheduler`实现。例如，如果你在 WPF 应用程序中使用`async/await`，WPF 框架会管理委托的调度，并在等待的任务完成时回调状态机，以便安全地更新控件。

## `ConfigureAwait`的作用

现在你对`SynchronizationContext`有了更好的理解，是时候介绍`ConfigureAwait()`方法的作用了。默认情况下，等待`Task`会导致使用同步上下文。在开发 GUI 应用程序（WinForms、WPF）时，这是你想要的行为。但是，如果你正在编写非 GUI 应用程序代码，则在不需要时排队原始上下文的开销可能会导致应用程序出现性能问题。

要查看实际效果，请将顶级语句更新为以下内容：

```csharp
Console.WriteLine(" Fun With Async ===>");
//Console.WriteLine(DoWork());
string message = await DoWorkAsync();
Console.WriteLine($"0 - {message}");

string message1 = await DoWorkAsync().ConfigureAwait(false);
Console.WriteLine($"1 - {message1}");
```

原始代码块使用了框架（在本例中为 .NET Core 运行时）提供的`SynchronizationContext`。它等同于调用`ConfigureAwait(true)`。第二个示例忽略了当前上下文和调度程序。

.NET Core 团队的建议是，在开发应用程序代码（WinForms、WPF）时，



