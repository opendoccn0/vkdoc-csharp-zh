# 具有多个 Await 的异步方法

单个 `async` 方法在其实现中包含多个 `await` 上下文是完全允许的。以下示例展示了这一点：

```csharp
static async Task MultipleAwaits()
{
    await Task.Run(() => { Thread.Sleep(2_000); });
    Console.WriteLine("第一个任务完成！");
    await Task.Run(() => { Thread.Sleep(2_000); });
    Console.WriteLine("第二个任务完成！");
    await Task.Run(() => { Thread.Sleep(2_000); });
    Console.WriteLine("第三个任务完成！");
}
```

同样，这里每个任务除了暂时挂起当前线程外，并没有做太多事情；然而，这些任务可以代表任何工作单元（例如调用 Web 服务、读取数据库等）。

另一种选择是不对每个任务使用 `await`，而是将它们全部一起 `await`，并在所有任务完成时返回。这是一种更常见的场景，即有三件事（检查电子邮件、更新服务器、下载文件）必须成批完成，但可以并行执行。以下是使用 `Task.WhenAll()` 方法更新后的代码：

```csharp
static async Task MultipleAwaitsAsync()
{
    await Task.WhenAll(Task.Run(() =>
    {
        Thread.Sleep(2_000);
        Console.WriteLine("第一个任务完成！");
    }), Task.Run(() =>
    {
        Thread.Sleep(1_000);
        Console.WriteLine("第二个任务完成！");
    }), Task.Run(() =>
    {
        Thread.Sleep(1_000);
        Console.WriteLine("第三个任务完成！");
    }));
}
```

现在运行程序时，你会看到三个任务按照 `Sleep` 时间最短的顺序依次触发。

```
Fun With Async ===>
第二个任务完成！
第三个任务完成！
第一个任务完成！
已完成
```

还有一个 `WhenAny()` 方法，它表示其中一个任务已完成。该方法返回第一个完成的任务。为了演示 `WhenAny()`，将 `MultipleAwaitsAsync` 的最后一行改为：

```csharp
await Task.WhenAny(Task.Run(() =>
{
    Thread.Sleep(2_000);
    Console.WriteLine("第一个任务完成！");
}), Task.Run(() =>
{
    Thread.Sleep(1_000);
    Console.WriteLine("第二个任务完成！");
}), Task.Run(() =>
{
    Thread.Sleep(1_000);
    Console.WriteLine("第三个任务完成！");
}));
```

执行此操作后，输出将变为：

```
Fun With Async ===>
第二个任务完成！
已完成
第三个任务完成！
第一个任务完成！
```



```markdown
这些方法同样适用于任务数组。为了演示这一点，创建一个名为 `MultipleAwaitsTake2Async()` 的新方法。在该方法中，创建一个 `List<Task>`，将三个任务添加进去，然后调用 `Task.WhenAll()` 或 `Task.WhenAny()`：

```csharp
static async Task MultipleAwaitsTake2()
{
    var tasks = new List<Task>();
    tasks.Add(Task.Run(() =>
    {
        Thread.Sleep(2_000);
        Console.WriteLine("第一个任务完成！");
    }));
    tasks.Add(Task.Run(() =>
    {
        Thread.Sleep(1_000);
        Console.WriteLine("第二个任务完成！");
    }));
    tasks.Add(Task.Run(() =>
    {
        Thread.Sleep(1_000);
        Console.WriteLine("第三个任务完成！");
    }));
    //await Task.WhenAny(tasks);
    await Task.WhenAll(tasks);
}
```

## 从同步方法调用异步方法

前面的每个示例都使用了 `async` 关键字，以便在异步方法执行时将线程返回给调用代码。回顾一下，你只能在标记为 `async` 的方法中使用 `await` 关键字。如果你无法（或不想）将方法标记为 `async` 该怎么办？

幸运的是，在同步上下文中调用异步方法是有办法的。但不幸的是，大多数方法都不好。第一种选择是直接放弃使用 `await` 关键字，让原始线程继续执行，而异步方法在单独的线程上运行，并且永远不会返回给调用方。这类似于前面调用异步 `Task` 方法的示例。从方法返回的任何值都会丢失，异常也会被吞没。

这或许能满足你的需求，但如果不能，你还有三种选择。第一种是直接使用 `Task<T>` 上的 `Result` 属性或 `Task` 方法上的 `Wait()` 方法。如果方法失败，任何异常都会被包装在 `AggregateException` 中，这可能会使错误处理变得复杂。你也可以调用 `GetAwaiter().GetResult()`。它的行为与 `Wait()` 和 `Result` 调用相同，唯一的区别是不会将异常包装到 `AggregateException` 中。虽然 `GetAwaiter().GetResult()` 方法既适用于有返回值的方法，也适用于无返回值的方法，但它们在文档中被标记为“不供外部使用”，这意味着它们将来可能会更改或消失。

虽然这两种选择看起来可以无害地替代在异步方法中使用 `await`，但使用它们存在一个更严重的问题。调用 `Wait()`、`Result` 或 `GetAwaiter().GetResult()` 会阻塞调用线程，在另一个线程上处理异步方法，然后返回到调用线程，从而占用两个线程来完成工作。更糟糕的是，这些方法都可能导致死锁，尤其是当调用线程来自应用程序的 UI 时。

为了帮助发现和纠正不正确的 async/await 代码（以及命名约定），请将 `Microsoft.VisualStudio.Threading.Analyzers` 包添加到项目中。该包添加了分析器，当发现不正确的线程代码（包括错误的命名约定）时，会提供编译器警告。要查看实际效果，请将以下代码添加到顶级语句中：

```csharp
_ = DoWorkAsync().Result;
_ = DoWorkAsync().GetAwaiter().GetResult();
```

这会导致以下编译器警告：

```
VSTHRD002 同步等待任务或 awaiter 可能导致死锁。请改用 await 或
JoinableTaskFactory.Run。
```

不仅有编译器警告，还提供了推荐的解决方案！要使用 `JoinableTaskFactory` 类，你需要添加 `Microsoft.VisualStudio.Threading` NuGet 包，并在 `Program.cs` 文件顶部添加以下 `using` 语句：

```csharp
using Microsoft.VisualStudio.Threading;
```

`JoinableTaskFactory` 在构造函数中需要一个 `JoinableTaskContext`：

```csharp
JoinableTaskFactory joinableTaskFactory = new JoinableTaskFactory(new JoinableTaskContext());
```

有了这些，你就可以使用 `Run()` 方法从同步上下文安全地执行异步方法，例如 `DoWork()` 方法：

```csharp
string message2 = joinableTaskFactory.Run(async () => await DoWorkAsync());
```
```



