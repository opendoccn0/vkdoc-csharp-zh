# Task 类与并行处理

`Task` 类允许你在辅助线程上轻松调用方法，可作为异步委托的简单替代方案。按如下方式更新 `Button` 控件的 `Click` 事件处理程序：

```csharp
private void cmdProcess_Click(object sender, EventArgs e)
{
    this.Title = $"正在启动...";
    // 启动新"任务"来处理文件
    Task.Factory.StartNew(() => ProcessFiles());
    // 也可以这样写
    //Task.Factory.StartNew(ProcessFiles);
}
```

`Task` 的 `Factory` 属性返回一个 `TaskFactory` 对象。调用其 `StartNew()` 方法时，需传入一个指向异步调用方法的 `Action<T>` 委托（此处通过合适的 lambda 表达式隐藏）。经过此小幅更新，你会发现窗口标题将显示线程池中哪个线程正在处理指定文件，更棒的是，由于 UI 线程不再被阻塞，文本区域能够接收输入。

## 处理取消请求

当前示例可改进之处在于，通过第二个（恰如其名）`Cancel` 按钮为用户提供停止图像数据处理的方式。值得庆幸的是，`Parallel.For()` 和 `Parallel.ForEach()` 方法均支持通过*取消令牌*实现取消操作。当调用 `Parallel` 的方法时，可以传入一个 `ParallelOptions` 对象，该对象又包含一个 `CancellationTokenSource` 对象。

首先，在 `Form` 派生类中定义以下新的私有成员变量，类型为 `CancellationTokenSource`，命名为 `_cancelToken`：

```csharp
public partial class MainWindow : Window
{
    // 新的窗口级变量
    private CancellationTokenSource _cancelToken = new CancellationTokenSource();
    ...
}
```

将 `Cancel` 按钮的 `Click` 事件更新为以下代码：

```csharp
private void cmdCancel_Click(object sender, EventArgs e)
{
    // 这将用于通知所有工作线程停止！
    _cancelToken.Cancel();
}
```

现在，真正的修改需要在 `ProcessFiles()` 方法中进行。请参考最终实现：

```csharp
private void ProcessFiles()
{
    // 使用 ParallelOptions 实例存储 CancellationToken
    ParallelOptions parOpts = new ParallelOptions();
    parOpts.CancellationToken = _cancelToken.Token;
    parOpts.MaxDegreeOfParallelism = System.Environment.ProcessorCount;

    // 加载所有 *.jpg 文件，并为修改后的数据创建新文件夹
    string[] files = Directory.GetFiles(@".\TestPictures", "*.jpg", SearchOption.AllDirectories);
    string outputDirectory = @".\ModifiedPictures";
    Directory.CreateDirectory(outputDirectory);

    try
    {
        // 以并行方式处理图像数据！
        Parallel.ForEach(files, parOpts, currentFile =>
        {
            parOpts.CancellationToken.ThrowIfCancellationRequested();
            string filename = Path.GetFileName(currentFile);
            Dispatcher?.Invoke(() =>
            {
                this.Title = $"正在线程 {Environment.CurrentManagedThreadId} 上处理 {filename}";
            });

            using (Bitmap bitmap = new Bitmap(currentFile))
            {
                bitmap.RotateFlip(RotateFlipType.Rotate180FlipNone);
                bitmap.Save(Path.Combine(outputDirectory, filename));
            }
        });

        Dispatcher?.Invoke(() => this.Title = "完成！");
    }
    catch (OperationCanceledException ex)
    {
        Dispatcher?.Invoke(() => this.Title = ex.Message);
    }
}
```

请注意，方法开始时配置了一个 `ParallelOptions` 对象，将 `CancellationToken` 属性设置为使用 `CancellationTokenSource` 令牌。同时注意，调用 `Parallel.ForEach()` 方法时，将 `ParallelOptions` 对象作为第二个参数传入。

在循环逻辑范围内，对令牌调用 `ThrowIfCancellationRequested()` 方法，这将确保如果用户点击 `Cancel` 按钮，所有线程都会停止，并通过运行时异常通知你。捕获 `OperationCanceledException` 错误后，将主窗口文本设置为错误消息。

> **注意：** C# 10 新增了 `Parallel` 类的异步方法 `ForEachAsync()`。本章后续将介绍此方法。

## 使用 Parallel 类实现任务并行

除了数据并行之外，TPL 还可以通过 `Parallel.Invoke()` 方法轻松触发任意数量的异步任务。这种方法比使用 `System.Threading` 中的成员更直接；但是，如果你需要对任务执行方式有更多控制，可以放弃使用 `Parallel.Invoke()`，直接使用 `Task` 类，就像你在上一个示例中所做的那样。

为了说明任务并行，创建一个名为 `MyEBookReader` 的新控制台应用程序，并确保在 `Program.cs` 顶部导入 `System.Text` 和 `System.Net` 命名空间（此示例是对 .NET Core 文档中一个有用示例的修改）。在这里，你将从 Project Gutenberg（[www.gutenberg.org](http://www.gutenberg.org)）获取一本公开的电子书，然后并行执行一组耗时任务。

该书在 `GetBook()` 方法中下载，如下所示：

```
# 使用 WebClient 下载电子书

```csharp
using System.Net;
using System.Text;

string _theEBook = "";
GetBook();
Console.WriteLine("Downloading book...");
Console.ReadLine();

void GetBook()
{
    //NOTE: The WebClient is obsolete.
    //We will revisit this example using HttpClient when we discuss async/await
    using WebClient wc = new WebClient();
    wc.DownloadStringCompleted += (s, eArgs) =>
    {
        _theEBook = eArgs.Result;
        Console.WriteLine("Download complete.");
        GetStats();
    };

    // The Project Gutenberg EBook of A Tale of Two Cities, by Charles Dickens
    // You might have to run it twice if you've never visited the site before, since the first
    // time you visit there is a message box that pops up, and breaks this code.
    wc.DownloadStringAsync(new Uri("http://www.gutenberg.org/files/98/98-0.txt"));
}
```

`WebClient`类是`System.Net`的成员。该类提供了向 URI 标识的资源发送数据和从中接收数据的方法。事实证明，其中许多方法都有异步版本，例如`DownloadStringAsync()`。此方法会自动从 .NET Core Runtime 线程池中启动一个新线程。当`WebClient`完成数据获取后，它会触发`DownloadStringCompleted`事件，你在这里使用 C# lambda 表达式处理该事件。如果你调用此方法的同步版本（`DownloadString()`），则“Downloading”消息在下载完成之前不会显示。

`注意`：`WebClient`已过时，已被`HttpClient`取代。我们将在本章的“使用 async/await 进行异步调用”部分中，使用`HttpClient`类重新讨论此示例。

接下来，实现`GetStats()`方法来提取`_theEBook`变量中包含的单个单词，然后将字符串数组传递给几个辅助函数进行处理，如下所示：

```csharp
void GetStats()
{
    // Get the words from the ebook.
    string[] words = _theEBook.Split(new char[]
    { ' ', '\u000A', ',', '.', ';', ':', '-', '?', '/' },
    StringSplitOptions.RemoveEmptyEntries);

    // Now, find the ten most common words.
    string[] tenMostCommon = FindTenMostCommon(words);

    // Get the longest word.
    string longestWord = FindLongestWord(words);

    // Now that all tasks are complete, build a string to show all stats.
    StringBuilder bookStats = new StringBuilder("Ten Most Common Words are:\n");
    foreach (string s in tenMostCommon)
    {
        bookStats.AppendLine(s);
    }
    bookStats.AppendFormat("Longest word is: {0}", longestWord);
    bookStats.AppendLine();
    Console.WriteLine(bookStats.ToString(), "Book info");
}
```

`FindTenMostCommon()`方法使用 LINQ 查询来获取字符串数组中出现频率最高的字符串对象列表，而`FindLongestWord()`则找出最长的单词。

```csharp
string[] FindTenMostCommon(string[] words)
{
    var frequencyOrder = from word in words
                         where word.Length > 6
                         group word by word into g
                         orderby g.Count() descending
                         select g.Key;

    string[] commonWords = (frequencyOrder.Take(10)).ToArray();
    return commonWords;
}

string FindLongestWord(string[] words)
{
    return (from w in words orderby w.Length descending select w).FirstOrDefault();
}
```

如果运行此项目，根据机器的 CPU 核心数和整体处理器速度，执行所有任务可能需要大量时间。最终，您应该会看到如下所示的输出：

```
Downloading book...
Download complete.
Ten Most Common Words are:
Defarge
himself
Manette
through
nothing
business
another
looking
prisoner
Cruncher
Longest word is: undistinguishable
```

您可以通过并行调用`FindTenMostCommon()`和`FindLongestWord()`方法，帮助确保应用程序使用主机上的所有可用 CPU。为此，请按如下方式修改`GetStats()`方法：

```csharp
void GetStats()
{
    // Get the words from the ebook.
    string[] words = _theEBook.Split(
        new char[] { ' ', '\u000A', ',', '.', ';', ':', '-', '?', '/' },
        StringSplitOptions.RemoveEmptyEntries);
    string[] tenMostCommon = null;
    string longestWord = string.Empty;

    Parallel.Invoke(
        () =>
        {
            // Now, find the ten most common words.
            tenMostCommon = FindTenMostCommon(words);
        },
        () =>
        {
            // Get the longest word.
            longestWord = FindLongestWord(words);
        });

    // Now that all tasks are complete, build a string to show all stats.
    ...
}
```

`Parallel.Invoke()`方法期望一个`Action<>`委托的参数数组，您已通过 lambda 表达式间接提供了该数组。同样，虽然输出相同，但好处是 TPL 现在将尽可能使用机器上的所有处理器来并行调用每个方法。

## 并行 LINQ 查询（PLINQ）

在结束对 TPL 的探讨之前，请注意，还有另一种方法可以将并行任务整合到您的.NET Core 应用程序中。如果您愿意，可以使用一组扩展方法，这些方法允许您构建一个 LINQ 查询，该查询将尽可能并行执行其工作负载。恰如其分地，设计为并行运行的 LINQ 查询被称为`PLINQ查询`。
```

与使用`Parallel`类编写的并行代码一样，PLINQ 在必要时可以选择忽略并行处理集合的请求。PLINQ 框架已通过多种方式进行了优化，包括确定查询是否实际上以同步方式执行得更快。

在运行时，PLINQ 会分析查询的整体结构，如果查询可能从并行化中受益，它将并发运行。但是，如果并行化查询会损害性能，PLINQ 将按顺序运行查询。如果 PLINQ 在可能昂贵的并行算法或廉价的顺序算法之间进行选择，则默认选择顺序算法。

必要的扩展方法位于`System.Linq`命名空间的`ParallelEnumerable`类中。表 15-5 记录了一些有用的 PLINQ 扩展。

`表 15-5.` `ParallelEnumerable`类的选定成员

| 成员 | 含义 |
|------|------|
| `AsParallel()` | 指定查询的其余部分应尽可能并行化 |
| `WithCancellation()` | 指定 PLINQ 应定期监视所提供的取消令牌的状态，并在请求时取消执行 |
| `WithDegreeOfParallelism()` | 指定 PLINQ 用于并行化查询的最大处理器数量 |
| `ForAll()` | 允许并行处理结果，而无需先合并回使用者线程，就像使用`foreach`关键字枚举 LINQ 结果时那样 |

要查看 PLINQ 的实际效果，请创建一个名为`PLINQDataProcessingWithCancellation`的控制台应用程序。处理开始时，程序将启动一个新的`Task`，该任务执行一个 LINQ 查询，该查询调查一个大型整数数组，仅查找`x % 3 == 0`为`true`的项。以下是该查询的非并行版本：

```csharp
Console.WriteLine("Start any key to start processing");
Console.ReadKey();
Console.WriteLine("Processing");
Task.Factory.StartNew(ProcessIntData);
```

`Console.ReadLine();`

```csharp
void ProcessIntData()
{
    // 获取一个非常大的整数数组。
    int[] source = Enumerable.Range(1, 10_000_000).ToArray();

    // 找出满足 num % 3 == 0 的数字，并按降序返回。
    int[] modThreeIsZero = (
        from num in source
        where num % 3 == 0
        orderby num descending
        select num).ToArray();

    Console.WriteLine($"找到 { modThreeIsZero.Count()} 个符合查询条件的数字！");
}
```

## 选择加入 PLINQ 查询

如果你希望告知 TPL 尽可能并行执行此查询（如果可能），可以像下面这样使用 `AsParallel()` 扩展方法：

```csharp
int[] modThreeIsZero = (
    from num in source.AsParallel()
    where num % 3 == 0
    orderby num descending select num).ToArray();
```

请注意，LINQ 查询的整体格式与你之前章节中看到的完全相同。然而，通过调用 `AsParallel()`，TPL 将尝试将工作负载分配给任何可用的 CPU。

## 取消 PLINQ 查询

还可以使用 `CancellationTokenSource` 对象，在满足特定条件时（通常是由于用户干预）通知 PLINQ 查询停止处理。声明一个名为 `_cancelToken` 的类级别 `CancellationTokenSource` 对象，并更新顶层语句方法以接收用户输入。以下是相关的代码更新：

```csharp
CancellationTokenSource _cancelToken =
    new CancellationTokenSource();

do
{
    Console.WriteLine("按任意键开始处理");
    Console.ReadKey();
    Console.WriteLine("正在处理");
    Task.Factory.StartNew(ProcessIntData);
    Console.Write("输入 Q 退出：");
    string answer = Console.ReadLine();

    // 用户是否想退出？
    if (answer.Equals("Q",
        StringComparison.OrdinalIgnoreCase))
    {
        _cancelToken.Cancel();
        break;
    }
}
while (true);

Console.ReadLine();
```

现在，通过链式调用 `WithCancellation()` 扩展方法并传入令牌，告知 PLINQ 查询应留意传入的取消请求。此外，你需要将此 PLINQ 查询包装在适当的 `try/catch` 作用域中，并处理可能出现的异常。以下是 `ProcessIntData()` 方法的最终版本：

```csharp
void ProcessIntData()
{
    // 获取一个非常大的整数数组。
    int[] source = Enumerable.Range(1, 10_000_000).ToArray();

    // 找出满足 num % 3 == 0 的数字，并按降序返回。
    int[] modThreeIsZero = null;
    try
    {
        modThreeIsZero = (from num in source.AsParallel().WithCancellation(_cancelToken.Token)
                          where num % 3 == 0
                          orderby num descending
                          select num).ToArray();
        Console.WriteLine();
        Console.WriteLine($"找到 {modThreeIsZero.Count()} 个符合查询条件的数字！");
    }
    catch (OperationCanceledException ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

运行时，你需要快速按下 Q 并回车，才能看到取消令牌发出的消息。在我的开发机器上，我只有不到一秒的时间来退出，否则查询就会自行完成。你可以添加对 `Thread.Sleep()` 的调用，以便更容易地取消该过程：

```csharp
try
{
    Thread.Sleep(3000);
    modThreeIsZero = (from num in source.AsParallel().WithCancellation(_cancelToken.Token)
                      where num % 3 == 0
                      orderby num descending
                      select num).ToArray();
    Console.WriteLine();
    Console.WriteLine($"找到 {modThreeIsZero.Count()} 个符合查询条件的数字！");
}
```

### 使用 async/await 模式的异步调用

在本章（篇幅相当长）中，我已经涵盖了大量内容。可以肯定的是，在任何框架中，构建、调试和理解复杂的多线程应用程序都具有挑战性。虽然 TPL、PLINQ 和委托类型可以在一定程度上简化问题（尤其是与其他平台和语言相比），但开发人员仍然需要了解各种高级技术的来龙去脉。

自 .NET 4.5 发布以来，C# 编程语言已通过两个新关键字进行了更新。