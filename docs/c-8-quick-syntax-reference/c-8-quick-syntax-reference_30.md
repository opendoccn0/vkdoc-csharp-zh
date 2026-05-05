# 30. 异步方法

*异步方法*是一种可以在执行完毕前就返回的方法。任何执行可能长时间运行任务（例如访问网络资源或读取文件）的方法，都可以通过异步化来提高程序的响应性。这在图形化应用程序中尤为重要，因为任何在用户界面线程上长时间执行的方法都会导致程序在等待该方法完成期间无响应。

## Async 和 Await 关键字

`async` 和 `await` 关键字于 C# 5.0 引入，允许以与同步（常规）方法相似的简单结构来编写异步方法。`async` 修饰符指定该方法是异步的，因此它可以包含一个或多个 `await` 表达式。`await` 表达式由 `await` 关键字后跟一个可等待的方法调用组成。

```
class MyApp
{
async void MyAsync()
{
System.Console.Write("A");
await System.Threading.Tasks.Task.Delay(2000);
System.Console.Write("C");
}
}
```

该方法将同步执行，直到遇到 `await` 表达式，此时该方法被挂起，执行权返回给调用方。被等待的任务被安排在同一个线程的后台运行。在此例中，该任务是一个定时延迟，将在 2000 毫秒后完成。任务完成后，异步方法的剩余部分将继续执行。

从 `Main` 方法调用该异步方法将输出 "A"，接着输出 "B"，然后在延迟后输出 "C"。请注意此处使用了 `ReadKey` 方法来防止控制台程序在异步方法完成前退出。

```
static void Main()
{
new MyApp().MyAsync();
System.Console.Write("B");
System.Console.ReadKey();
}
```

## 异步返回类型

在 C# 5.0 中，异步方法可以具有三种内置返回类型之一：`Task<T>`、`Task` 和 `void`。指定 `Task` 或 `void` 表示该方法不返回值，而 `Task<T>` 表示它将返回一个类型为 `T` 的值。与 `void` 相比，`Task` 和 `Task<T>` 类型是可等待的，因此调用方可以使用 `await` 关键字挂起自身，直到任务完成。`void` 类型主要用于定义异步事件处理程序，因为事件处理程序需要 `void` 返回类型。

## 自定义异步方法

为了异步调用一个方法，它必须被包装在另一个返回已启动任务的方法中。为了说明，以下方法定义、启动并返回一个任务，该任务需要 2000 毫秒执行，然后返回字母 "Y"。为简洁起见，此处通过 lambda 表达式定义任务。

```
using System.Threading.Tasks;
using System.Threading;
// ...
Task MyTask()
{
return Task.Run( () => {
Thread.Sleep(2000);
return "Y";
});
}
```

这个任务方法可以从一个异步方法中异步调用。这些方法的命名约定是在方法名后追加 "Async"。此示例中的异步方法等待任务的结果，然后打印它。

```
async void MyTaskAsync()
{
string result = await MyTask();
System.Console.Write(result);
}
```

异步方法的调用方式与常规方法相同，如下面的 `Main` 方法所示。程序的输出将是 "XY"。

```
static void Main()
{
new MyApp().MyTaskAsync();
System.Console.Write("X");
System.Console.ReadKey();
}
```

## 扩展的返回类型

C# 7.0 放宽了对异步方法返回类型的限制。当异步方法返回常量结果或可能同步完成时，这很有用，在这种情况下，额外分配一个 `Task` 对象可能会带来不必要的性能开销。条件是返回类型必须实现 `GetAwaiter` 方法，该方法返回一个 awaiter 对象。为了利用这个新特性，.NET 提供了 `ValueTask<T>` 类型，这是一个包含此方法的轻量级值类型。

举个例子，下面的 `PowTwo` 异步方法返回参数二次幂（a²）的结果。如果参数绝对值小于十，它会同步执行，因此返回 `ValueTask<double>` 类型，以避免在这种情况下分配 `Task` 对象。请注意，这里的 `Main` 方法具有 `async` 修饰符。从 C# 7.1 开始允许这样做，用于像这样 `Main` 方法直接调用异步方法的情况。

```
using System.Threading.Tasks;
public class MyAsyncValueTask
{
static async Task Main()
{
double d = await PowTwo(10);
System.Console.WriteLine(d); // "100"
}
private static async ValueTask PowTwo(double a)
{
if (a  -10) {
return System.Math.Pow(a, 2);
}
return await Task.Run(() => System.Math.Pow(a, 2));
}
}
```

要使用 `ValueTask` 类型，你需要向项目添加一个 NuGet 包。NuGet 是一个包管理器，为 Visual Studio 提供免费的开源扩展。通过右键单击解决方案资源管理器中的“引用”并选择“管理 NuGet 包”来添加该包。切换到“浏览”选项卡并搜索“Tasks”以找到 `System.Threading.Tasks.Extensions` 包。选择此包并单击安装。

## 异步流

异步流在 C# 8.0 中添加，允许异步方法返回多个结果。这拓宽了它们的可用性，使异步方法能够在数据可用时返回数据。异步流（生产者方法）使用 `yield return` 语句。这会将结果返回给调用方，然后继续执行该方法，允许该方法在每次产生结果之间进行异步调用。

```
using System.Collections.Generic;
using System.Threading.Tasks;
static async IAsyncEnumerable MyStream(int count)
{
int sum = 0;
for (int i = 0; i <= count; i++)
{
sum = sum + i;
yield return sum; // 返回一个结果
// 模拟等待更多数据
await Task.Delay(1000);
}
// 结束流
}
```

为了支持异步流，C# 8.0 添加了泛型枚举器接口的异步版本。这里使用 `IAsyncEnumerable<T>` 接口来返回一个流，该流可以使用 `await foreach` 循环进行消费。这种 `foreach` 循环的变体也是在 C# 8.0 中引入的。

```
static async Task Main()
{
await foreach (int data in MyStream(3))
{
System.Console.Write(data + " "); // "0 1 3 6"
}
}
```

