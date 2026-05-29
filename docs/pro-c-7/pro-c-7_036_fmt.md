总的来说，`System.Threading.Tasks` 命名空间中的类型被称为任务并行库（TPL）。TPL 会利用 CLR 线程池，自动将应用程序的工作负载动态分配到可用的 CPU 上。TPL 负责处理工作分区、线程调度、状态管理以及其他底层细节。最终结果是，你可以在屏蔽直接处理线程所带来的许多复杂性的同时，最大化 .NET 应用程序的性能（见图 19-2）。

![A340876_8_En_19_Fig2_HTML.jpg](img/A340876_8_En_19_Fig2_HTML.jpg)

图 19-2. `System.Threading.Tasks` 命名空间的成员

### Parallel 类的作用

TPL 的一个关键类是 `System.Threading.Tasks.Parallel`。该类支持多种方法，允许你以并行方式遍历数据集合（具体来说，是实现了 `IEnumerable<T>` 的对象）。如果你查阅 .NET Framework 4.7 SDK 文档中的 `Parallel` 类，你会发现该类支持两个主要的静态方法：`Parallel.For()` 和 `Parallel.ForEach()`，每个方法都定义了大量的重载版本。

这些方法允许你编写一组将以并行方式处理的代码语句。从概念上讲，这些语句与你通常在普通循环结构（通过 C# 的 `for` 或 `foreach` 关键字）中编写的逻辑相同。其优势在于，`Parallel` 类会代表你从线程池中提取线程（并管理并发性）。

这两个方法都要求你指定一个兼容 `IEnumerable` 或 `IEnumerable<T>` 的容器，该容器保存你需要以并行方式处理的数据。这个容器可以是一个简单的数组、一个非泛型集合（如 `ArrayList`）、一个泛型集合（如 `List<T>`），或者是一个 LINQ 查询的结果。

此外，你需要使用 `System.Func<T>` 和 `System.Action<T>` 委托来指定将被调用来处理数据的目标方法。你在第 12 章研究 LINQ to Objects 时已经遇到过 `Func<T>` 委托。回想一下，`Func<T>` 代表一个可以有给定返回值以及可变数量参数的方法。`Action<T>` 委托与 `Func<T>` 类似，它允许你指向一个接受一定数量参数的方法。然而，`Action<T>` 指定的方法只能返回 `void`。

虽然你可以调用 `Parallel.For()` 和 `Parallel.ForEach()` 方法并传递一个强类型的 `Func<T>` 或 `Action<T>` 委托对象，但通过使用合适的 C# 匿名方法或 lambda 表达式，你可以简化编程。

### 使用 Parallel 类进行数据并行

使用 TPL 的第一种方式是执行数据并行。简单来说，这个术语指的是使用 `Parallel.For()` 或 `Parallel.ForEach()` 方法以并行方式遍历数组或集合的任务。假设你需要执行一些劳动密集型的文件 I/O 操作。具体来说，你需要将大量 `*.jpg` 文件加载到内存中，将它们上下翻转，然后将修改后的图像数据保存到一个新位置。

.NET Framework 4.7 SDK 文档提供了一个基于控制台的示例来演示这种情况；然而，你将看到如何使用图形用户界面来执行相同的总体任务，以便你可以检查使用“匿名委托”来允许辅助线程更新主用户界面线程（即 UI 线程）的方法。

**注意**

当你构建多线程图形用户界面（GUI）应用程序时，辅助线程永远不能直接访问用户界面控件。原因是控件（按钮、文本框、标签、进度条等）与创建它们的线程具有线程关联性。在下面的示例中，我将说明一种允许辅助线程以线程安全的方式访问 UI 项的方法。当你研究 C# 的 `async` 和 `await` 关键字时，你会看到一个更简化的方法。

为了说明这一点，创建一个名为 `DataParallelismWithForEach` 的新 Windows Presentation Foundation 应用程序（模板缩写为 WPF App (.NET Framework)）。

**注意**

Windows Presentation Foundation (WPF) 将在第 24 章到第 26 章中详细介绍。如果你没有使用过 WPF，本示例所需的一切都已在此列出。如果你更愿意直接使用一个已完成的解决方案，可以在第 `19` 章的文件夹中找到 `DataParallismWithForEach`。

在解决方案资源管理器中双击 `MainWindow.xaml` 文件，并将所有 XAML 替换为以下内容：

```
<Window x:Class="DataParallelismWithForEach.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="MainWindow" Height="350" Width="525">
    <Grid>
        <TextBox Name="txtInput" AcceptsReturn="True" 
                 VerticalScrollBarVisibility="Auto" 
                 Margin="10,10,10,60">
            处理图像时，请随意在此处输入...
        </TextBox>
        <Button Name="cmdCancel" Content="取消" 
                Width="75" Height="23" 
                HorizontalAlignment="Left" 
                VerticalAlignment="Bottom" 
                Margin="10,0,0,10" 
                Click="cmdCancel_Click"/>
        <Button Name="cmdProcess" Content="点击翻转你的图像！" 
                Width="150" Height="23" 
                HorizontalAlignment="Right" 
                VerticalAlignment="Bottom" 
                Margin="0,0,10,10" 
                Click="cmdProcess_Click"/>
    </Grid>
</Window>
```

再次强调，不要担心这些标记的含义或工作原理；你很快就会花大量时间学习 WPF。该应用程序的 GUI 由一个多行 `TextBox` 和一个 `Button`（名为 `cmdProcess`）组成。文本区域的作用是允许你在后台执行工作时输入数据，从而说明并行任务的非阻塞特性。

双击 `MainWindow.xaml.cs` 文件（你可能需要展开 `MainWindow.xaml` 节点），并在文件顶部添加以下 `using` 语句：

```
// 确保你包含了这些命名空间！
using System.Drawing;
using System.Threading.Tasks;
using System.Threading;
using System.IO;
```

**注意**

你应该更新以下 `Directory.GetFiles()` 方法调用中传递的字符串，使其指向你计算机上包含一些图像文件的路径（例如，存放家庭照片的个人文件夹）。为了方便起见，我在 `Solution` 目录中包含了一些示例图像（随 Windows 操作系统提供）。或者，你可以将 `TestPictures` 目录复制到该项目下的 `bin\Debug` 目录中，并保持字符串不变。

# C# 多线程编程示例

```csharp
public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
    }

    private void cmdCancel_Click(object sender, EventArgs e)
    {
        // 稍后将更新此方法
    }

    private void cmdProcess_Click(object sender, EventArgs e)
    {
        ProcessFiles();
    }

    private void ProcessFiles()
    {
        // 加载所有 *.jpg 文件，并为修改后的数据创建一个新文件夹。
        string[] files = Directory.GetFiles(@".\TestPictures", "*.jpg", SearchOption.AllDirectories);
        string newDir = @".\ModifiedPictures";
        Directory.CreateDirectory(newDir);

        // 以阻塞方式处理图像数据。
        foreach (string currentFile in files)
        {
            string filename = Path.GetFileName(currentFile);
            using (Bitmap bitmap = new Bitmap(currentFile))
            {
                bitmap.RotateFlip(RotateFlipType.Rotate180FlipNone);
                bitmap.Save(Path.Combine(newDir, filename));

                // 打印处理当前图像的线程 ID。
                this.Title = $"正在处理 {filename}，线程 ID: {Thread.CurrentThread.ManagedThreadId}";
            }
        }
    }
}
```

请注意，`ProcessFiles()` 方法将旋转指定目录下的每个 `*.jpg` 文件，该目录当前包含十个文件（再次提醒，请根据需要更新传递给 `Directory.GetFiles()` 的路径）。目前，所有工作都在可执行文件的主线程上执行。因此，如果单击该按钮，程序将看起来像挂起一样。此外，窗口的标题也会报告同一个主线程正在处理文件，因为我们只有一个执行线程。

为了在尽可能多的 CPU 上处理文件，你可以将当前的 `foreach` 循环重写为使用 `Parallel.ForEach()`。回想一下，这个方法已被多次重载；不过，在最简单的形式中，你必须指定一个包含待处理项的 `IEnumerable<T>` 兼容对象（即 `files` 字符串数组），以及一个指向执行工作的方法的 `Action<T>` 委托。

以下是相关更新，使用 C# lambda 运算符代替了字面量的 `Action<T>` 委托对象。请注意，你当前注释掉了显示处理当前图像文件的线程 ID 的那行代码。请参阅下一节了解原因。

```csharp
// 以并行方式处理图像数据！
Parallel.ForEach(files, currentFile =>
{
    string filename = Path.GetFileName(currentFile);
    using (Bitmap bitmap = new Bitmap(currentFile))
    {
        bitmap.RotateFlip(RotateFlipType.Rotate180FlipNone);
        bitmap.Save(Path.Combine(newDir, filename));
        // 这行代码现在是个问题！请参阅下一节。
        // this.Title = $"Processing {filename} on thread {Thread.CurrentThread.ManagedThreadId}"
        // Thread.CurrentThread.ManagedThreadId);
    }
}
);
```

### 在辅助线程上访问 UI 元素

你会注意到，我注释掉了之前更新主窗口标题以显示当前执行线程 ID 的那行代码。如前所述，GUI 控件与创建它们的线程具有“线程关联性”。如果辅助线程试图访问它们未直接创建的控件，在调试软件时必然会遇到运行时错误。另一方面，如果你运行应用程序（通过 `Ctrl+F5`），可能根本不会发现原始代码有任何问题。

**注意**

让我重申一下之前的观点：当你调试（`F5`）多线程应用程序时，Visual Studio 通常能够捕获辅助线程“触碰”主线程上创建的控件时出现的错误。然而，通常当你运行（`Ctrl+F5`）应用程序时，应用程序可能看起来运行正常（或者可能立即出错）。在你采取预防措施（将在下一节中介绍）之前，你的应用程序在这种情况下有可能引发运行时错误。

你可以用来让这些辅助线程以线程安全的方式访问控件的一种方法是另一种以委托为中心的技术，具体来说是匿名委托。WPF 中的 `Control` 父类定义了一个 `Dispatcher` 对象，它管理线程的工作项。该对象有一个名为 `Invoke()` 的方法，该方法接受一个 `System.Delegate` 作为输入。当你在涉及辅助线程的编码上下文中时，可以调用此方法，以提供一种线程安全的方式来更新给定控件的 UI。现在，虽然你可以直接编写所有必需的委托代码，但大多数开发人员使用匿名委托作为简单的替代方案。以下是之前注释掉的代码语句的相关内容更新：

```csharp
using (Bitmap bitmap = new Bitmap(currentFile))
{
    bitmap.RotateFlip(RotateFlipType.Rotate180FlipNone);
    bitmap.Save(Path.Combine(newDir, filename));
    // 哎呀！这不再起作用了！
    //this.Title = $"Processing {filename} on thread {Thread.CurrentThread.ManagedThreadId}";
    // 在 Form 对象上调用 Invoke，以允许辅助线程以线程安全的方式访问控件。
    this.Dispatcher.Invoke((Action)delegate
    {
        this.Title = $"Processing {filename} on thread {Thread.CurrentThread.ManagedThreadId}";
    }
    );
}
```

现在，如果你运行程序，TPL 确实会将工作负载分配给线程池中的多个线程，尽可能多地使用 CPU。但是，你将看不到窗口标题显示每个唯一线程的名称，并且在所有图像处理完成之前，如果你在文本框中输入内容，也看不到任何内容！原因是主 UI 线程仍然被阻塞，等待所有其他线程完成它们的工作。

### Task 类

`Task` 类允许你轻松地在辅助线程上调用方法，并且可以作为使用异步委托的简单替代方案。按如下方式更新 `Button` 控件的 `Click` 处理程序：

```csharp
private void cmdProcess_Click(object sender, EventArgs e)
{
    // 启动一个新的“任务”来处理文件。
    Task.Factory.StartNew(() => ProcessFiles());
}
```

`Task` 的 `Factory` 属性返回一个 `TaskFactory` 对象。当你调用其 `StartNew()` 方法时，你传入一个 `Action<T>` 委托（此处用一个合适的 lambda 表达式隐藏），该委托指向要以异步方式调用的方法。通过这个小小的更新，你现在会发现窗口标题将显示线程池中的哪个线程正在处理给定文件，更好的是，文本区域能够接收输入，因为 UI 线程不再被阻塞。

### 处理取消请求

你可以对当前示例进行的一项改进是，通过第二个（恰当地命名为）Cancel 按钮，为用户提供一种停止处理图像数据的方法。幸运的是，`Parallel.For()` 和 `Parallel.ForEach()` 方法都通过使用取消令牌来支持取消。当你在 `Parallel` 上调用方法时，你可以传入一个 `ParallelOptions` 对象，该对象又包含一个 `CancellationTokenSource` 对象。

首先，在你的 `Form` 派生类中定义以下新的私有成员变量，类型为 `CancellationTokenSource`，命名为 `cancelToken`：

```csharp
public partial class MainWindow :Window
{
    // 新的窗口级变量。
    private CancellationTokenSource cancelToken = new CancellationTokenSource();
    ...
}
```

将 `Click` 事件更新为以下代码：

```csharp
private void cmdCancel_Click(object sender, EventArgs e)
{
    // 这将用于通知所有工作线程停止！
    cancelToken.Cancel();
}
```

现在，真正的修改需要在 `ProcessFiles()` 方法中进行。请考虑最终实现：

```csharp
private void ProcessFiles()
{
    // 使用 ParallelOptions 实例来存储 CancellationToken。
    ParallelOptions parOpts = new ParallelOptions();
    parOpts.CancellationToken = cancelToken.Token;
    parOpts.MaxDegreeOfParallelism = System.Environment.ProcessorCount;

    // 加载所有 *.jpg 文件，并为修改后的数据创建一个新文件夹。
    string[] files = Directory.GetFiles(@".\TestPictures", "*.jpg", SearchOption.AllDirectories);
    string newDir = @".\ModifiedPictures";
    Directory.CreateDirectory(newDir);

    try
    {
        // 以并行方式处理图像数据！
        Parallel.ForEach(files, parOpts, currentFile =>
        {
            parOpts.CancellationToken.ThrowIfCancellationRequested();
            string filename = Path.GetFileName(currentFile);
            using (Bitmap bitmap = new Bitmap(currentFile))
            {
                bitmap.RotateFlip(RotateFlipType.Rotate180FlipNone);
                bitmap.Save(Path.Combine(newDir, filename));
                this.Invoke((Action)delegate
                {
                    this.Title = $"Processing {filename} on thread {Thread.CurrentThread.ManagedThreadId}";
                }
                );
            }
        }
        );
        this.Invoke((Action)delegate
        {
            this.Title = "Done!";
        });
    }
    catch (OperationCanceledException ex)
    {
        this.Invoke((Action)delegate
        {
            this.Title = ex.Message;
        });
    }
}
```

请注意，你通过配置一个 `ParallelOptions` 对象开始该方法，将 `CancellationToken` 属性设置为使用 `CancellationTokenSource` 令牌。还要注意，当你调用 `Parallel.ForEach()` 方法时，你将 `ParallelOptions` 对象作为第二个参数传入。

在循环逻辑的范围内，你会在 token 上调用 `ThrowIfCancellationRequested()`，这将确保如果用户点击“取消”按钮，所有线程都会停止，并且你会通过运行时异常收到通知。当你捕获到 `OperationCanceledException` 错误时，你会将主窗口的文本设置为该错误消息。

### 源代码

你可以在 `Chapter` `19` 子目录中找到 `DataParallelismWithForEach` 项目。

## 使用 Parallel 类的任务并行

除了数据并行，TPL 还可以使用 `Parallel.Invoke()` 方法轻松触发任意数量的异步任务。这种方法比使用委托或 `System.Threading` 中的成员更直接；然而，如果你需要对任务的执行方式有更多控制，你可以放弃使用 `Parallel.Invoke()`，而像上一个示例那样直接使用 `Task` 类。

为了说明任务并行，创建一个名为 `MyEBookReader` 的新控制台应用程序，并确保在 `Program.cs` 顶部导入了 `System.Threading`、`System.Threading.Tasks` 和 `System.Net` 命名空间（此示例是对 .NET Framework SDK 文档中一个有用示例的修改）。在这里，你将从一个公开的电子书网站 Project Gutenberg（`www.gutenberg.org`）获取一本电子书，然后并行执行一组耗时的任务。

这本书在 `GetBook()` 方法中下载，如下所示：

```csharp
static void GetBook()
{
WebClient wc = new WebClient();
wc.DownloadStringCompleted += (s, eArgs) =>
{
theEBook = eArgs.Result;
Console.WriteLine("下载完成。");
GetStats();
};
// Project Gutenberg 的电子书《双城记》，作者查尔斯·狄更斯
// 如果你之前从未访问过该网站，可能需要运行两次，因为第一次访问时会弹出一个消息框，从而中断此代码。
wc.DownloadStringAsync(new Uri("http://www.gutenberg.org/files/98/98-8.txt"));
}
```

`WebClient` 类是 `System.Net` 的成员。这个类提供了许多用于向 URI 标识的资源发送数据和从中接收数据的方法。事实证明，这些方法中有许多都有异步版本，例如 `DownloadStringAsync()`。这个方法会自动从 CLR 线程池中启动一个新线程。当 `WebClient` 完成数据获取后，它会触发 `DownloadStringCompleted` 事件，你在这里使用 C# lambda 表达式处理该事件。如果你调用此方法的同步版本（`DownloadString()`），那么“正在下载”消息要等到下载完成后才会显示。

接下来，实现 `GetStats()` 方法来提取 `theEBook` 变量中包含的单个单词，然后将字符串数组传递给几个辅助函数进行处理，如下所示：

## 并行 LINQ 查询 (PLINQ)

为了结束对 TPL 的探讨，请注意还有另一种方法可以将并行任务整合到你的 .NET 应用程序中。如果你愿意，可以使用一组扩展方法来构建一个 LINQ 查询，该查询将（如果可能）并行执行其工作负载。相应地，设计为并行运行的 LINQ 查询被称为 PLINQ 查询。

就像使用 `Parallel` 类编写的并行代码一样，PLINQ 在必要时可以选择忽略你对并行处理集合的请求。PLINQ 框架已经过多种方式的优化，包括确定查询是否实际上以同步方式执行会更快。

在运行时，PLINQ 会分析查询的整体结构，如果查询可能从并行化中受益，它将并发运行。然而，如果并行化查询会损害性能，PLINQ 只会按顺序运行该查询。如果 PLINQ 在可能昂贵的并行算法或廉价的顺序算法之间做出选择，它默认会选择顺序算法。

必要的扩展方法位于 `System.Linq` 命名空间的 `ParallelEnumerable` 类中。表 19-5 记录了一些有用的 PLINQ 扩展。

**表 19-5.** `ParallelEnumerable` 类的部分成员

| 成员 | 含义 |
| --- | --- |
| `AsParallel()` | 指定查询的其余部分应尽可能并行化 |
| `WithCancellation()` | 指定 PLINQ 应定期监视所提供的取消令牌的状态，并在请求时取消执行 |
| `WithDegreeOfParallelism()` | 指定 PLINQ 应用于并行化查询的最大处理器数量 |
| `ForAll()` | 允许并行处理结果，而无需像使用 `foreach` 关键字枚举 LINQ 结果时那样先合并回使用者线程 |

### PLINQ 数据并行处理与取消

### 创建控制台应用程序

要查看 PLINQ 的实际效果，请创建一个名为 `PLINQDataProcessingWithCancellation` 的控制台应用程序，并导入 `System.Threading` 和 `System.Threading.Tasks` 命名空间（如果尚未导入）。当处理开始时，程序将启动一个新的 `Task`，该任务执行一个 LINQ 查询，调查一个大型整数数组，仅查找满足 `x % 3 == 0` 为 `true` 的项。以下是该查询的非并行版本：

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Start any key to start processing");
        Console.ReadKey();
        Console.WriteLine("Processing");
        Task.Factory.StartNew(() => ProcessIntData());
        Console.ReadLine();
    }
    static void ProcessIntData()
    {
        // Get a very large array of integers.
        int[] source = Enumerable.Range(1, 10_000_000).ToArray();
        // Find the numbers where num % 3 == 0 is true, returned
        // in descending order.
        int[] modThreeIsZero = (from num in source where num % 3 == 0
                                orderby num descending select num).ToArray();
        Console.WriteLine($"Found { modThreeIsZero.Count()} numbers that match query!");
    }
}
```

### 选择 PLINQ 查询

如果您希望告知 TPL 尽可能并行执行此查询，您需要使用 `AsParallel()` 扩展方法，如下所示：

```csharp
static void ProcessIntData()
{
    // Get a very large array of integers.
    int[] source = Enumerable.Range(1, 10_000_000).ToArray();
    // Find the numbers where num % 3 == 0 is true, returned
    // in descending order.
    int[] modThreeIsZero = (from num in source.AsParallel() where num % 3 == 0
                            orderby num descending select num).ToArray();
    Console.WriteLine($"Found { modThreeIsZero.Count()} numbers that match query!");
}
```

### 源代码

你可以在 `Chapter` `19` 子目录中找到 `MyEBookReader` 项目。

```csharp
static void GetStats()
{
    // 从电子书中获取单词。
    string[] words = theEBook.Split(new char[]
    { ' ', '\u000A', ',', '.', ';', ':', '-', '?', '/' },
    StringSplitOptions.RemoveEmptyEntries);
    // 现在，找出最常见的十个单词。
    string[] tenMostCommon = FindTenMostCommon(words);
    // 获取最长的单词。
    string longestWord = FindLongestWord(words);
    // 现在所有任务都完成了，构建一个字符串来显示所有统计信息。
    StringBuilder bookStats = new StringBuilder("最常见的十个单词是：\n");
    foreach (string s in tenMostCommon)
    {
        bookStats.AppendLine(s);
    }
    bookStats.AppendFormat("最长的单词是：{0}", longestWord);
    bookStats.AppendLine();
    Console.WriteLine(bookStats.ToString(), "书籍信息");
}
```

`FindTenMostCommon()` 方法使用 LINQ 查询来获取在 `string` 数组中出现频率最高的 `string` 对象列表，而 `FindLongestWord()` 方法则用于查找最长的单词。

```csharp
private string[] FindTenMostCommon(string[] words)
{
    var frequencyOrder = from word in words
                         where word.Length > 6
                         group word by word into g
                         orderby g.Count() descending
                         select g.Key;
    string[] commonWords = (frequencyOrder.Take(10)).ToArray();
    return commonWords;
}
private string FindLongestWord(string[] words)
{
    return (from w in words orderby w.Length descending select w).FirstOrDefault();
}
```

如果你运行这个项目，执行所有任务所需的时间可能会相当长，具体取决于你机器的 CPU 数量和整体处理器速度。最终，你应该会看到如图 19-3 所示的输出。

![A340876_8_En_19_Fig3_HTML.jpg](img/A340876_8_En_19_Fig3_HTML.jpg)

**图 19-3.** 已下载电子书的统计信息

你可以通过并行调用 `FindTenMostCommon()` 和 `FindLongestWord()` 方法来帮助确保你的应用程序使用主机上所有可用的 CPU。为此，请按如下方式修改你的 `GetStats()` 方法：

```csharp
static void GetStats()
{
    // 从电子书中获取单词。
    string[] words = theEBook.Split(
        new char[] { ' ', '\u000A', ',', '.', ';', ':', '-', '?', '/' },
        StringSplitOptions.RemoveEmptyEntries);
    string[] tenMostCommon = null;
    string longestWord = string.Empty;
    Parallel.Invoke(
        () =>
        {
            // 现在，找出最常见的十个单词。
            tenMostCommon = FindTenMostCommon(words);
        },
        () =>
        {
            // 获取最长的单词。
            longestWord = FindLongestWord(words);
        });
    // 现在所有任务都完成了，构建一个字符串来显示所有统计信息。
    ...
}
```

`Parallel.Invoke()` 方法期望一个 `Action<>` 委托的参数数组，你通过 lambda 表达式间接提供了这些委托。再次强调，虽然输出是相同的，但好处在于 TPL 现在将尽可能使用机器上的所有处理器来并行调用每个方法。

```markdown
## 取消 PLINQ 查询

还可以使用 `CancellationTokenSource` 对象来告知 PLINQ 查询在适当条件下停止处理（通常是由于用户干预）。声明一个类级别的 `CancellationTokenSource` 对象，命名为 `cancelToken`，并更新 `Main()` 方法以接收用户输入。以下是相关的代码更新：

```csharp
class Program
{
    static CancellationTokenSource cancelToken = new CancellationTokenSource();
    static void Main(string[] args)
    {
        do
        {
            Console.WriteLine("Start any key to start processing");
            Console.ReadKey();
            Console.WriteLine("Processing");
            Task.Factory.StartNew(() => ProcessIntData());
            Console.Write("Enter Q to quit: ");
            string answer = Console.ReadLine();
            // Does user want to quit?
            if (answer.Equals("Q", StringComparison.OrdinalIgnoreCase))
            {
                cancelToken.Cancel();
                break;
            }
        } while (true);
        Console.ReadLine();
    }
```

现在，通过链式调用 `WithCancellation()` 扩展方法并传入令牌，告知 PLINQ 查询应留意传入的取消请求。此外，您需要将此 PLINQ 查询包装在适当的 `try`/`catch` 作用域中，并处理可能的异常。以下是 `ProcessIntData()` 方法的最终版本：

```csharp
static void ProcessIntData()
{
    // Get a very large array of integers.
    int[] source = Enumerable.Range(1, 10_000_000).ToArray();
    // Find the numbers where num % 3 == 0 is true, returned
    // in descending order.
    int[] modThreeIsZero = null;
    try
    {
        modThreeIsZero = (from num in source.AsParallel().WithCancellation(cancelToken.Token)
                          where num % 3 == 0
                          orderby num descending
                          select num).ToArray();
        Console.WriteLine();
        Console.WriteLine($"Found {modThreeIsZero.Count()} numbers that match query!");
    }
    catch (OperationCanceledException ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

运行时，您需要快速按下 Q 和回车键，才能实际看到取消令牌的消息。在我的开发机器上，我大约有 1 秒的时间退出，然后它就会自行完成。

## 源代码

您可以在 `第 19 章` 子目录中找到 `PLINQDataProcessingWithCancellation` 项目。

## 使用 async 关键字进行异步调用

我在这个（相当冗长的）章节中涵盖了许多简洁的内容。可以肯定的是，在任何框架中，构建、调试和理解复杂的多线程应用程序都具有挑战性。虽然 TPL、PLINQ 和委托类型可以在一定程度上简化问题（尤其是与其他平台和语言相比），但开发人员仍然需要相当精通各种高级技术的细节。

自 .NET 4.5 发布以来，C# 编程语言（以及 VB 编程语言）已更新了两个新关键字，进一步简化了编写异步代码的过程。与本章中的所有示例相比，当您使用新的 `async` 和 `await` 关键字时，编译器将代表您生成大量线程代码，使用 `System.Threading` 和 `System.Threading.Tasks` 命名空间的众多成员。

### 初识 C# async 和 await 关键字

C# 的 `async` 关键字用于限定方法、lambda 表达式或匿名方法应自动以异步方式调用。是的，没错。只需使用 `async` 修饰符标记方法，CLR 就会创建一个新的执行线程来处理手头的任务。此外，当您调用 `async` 方法时，`await` 关键字将自动暂停当前线程的任何进一步活动，直到任务完成，从而使调用线程可以自由地继续其工作。

为了说明这一点，创建一个名为 `FunWithCSharpAsync` 的控制台应用程序，并将 `System.Threading` 和 `System.Threading.Tasks` 命名空间导入到 `Program.cs` 中。添加一个名为 `DoWork()` 的方法，该方法强制调用线程等待五秒钟。同时，将 `Main()` 方法更改为 `async`，返回类型为 `Task`（稍后将解释这些内容）。以下是目前的情况：

```csharp
class Program
{
    static async Task Main(string[] args)
    {
        Console.WriteLine(" Fun With Async ===>");
        //This is to prompt Visual Studio to upgrade project to C# 7.1
        List l = default;
        Console.WriteLine(DoWork());
        Console.WriteLine("Completed");
        Console.ReadLine();
    }
    static string DoWork()
    {
        Thread.Sleep(5_000);
        return "Done with work!";
    }
}
```

> **注意**：为此，您的项目必须配置为 C# 7.1。然而，在撰写本文时，Visual Studio 不会将此更改视为有效，因此您必须手动配置项目，或者将另一个 7.1 功能添加到代码中，以便 Visual Studio 进行更改。

首先，请注意 `Main()` 方法已使用 `async` 关键字标记。这将该方法标记为要以非阻塞方式调用的成员。您稍后将了解更多相关信息。

现在，根据您在本章中的工作，您知道如果运行该程序，您需要等待五秒钟才能进行其他任何操作。如果这是一个图形应用程序，整个屏幕将被锁定，直到工作完成。

如果您使用本章中展示的任何先前技术来使程序更具响应性，您将面临大量工作。然而，自 .NET 4.5 以来，您可以编写以下 C# 代码：
```

```markdown
# C# 异步编程详解

```csharp
static async Task Main(string[] args)
{
    //ommitted for brevity
    string message = await DoWorkAsync();
    Console.WriteLine(message);
    //ommitted for brevity
}
static string DoWork()
{
    Thread.Sleep(5_000);
    return "Done with work!";
}
static async Task DoWorkAsync()
{
    return await Task.Run(() =>
    {
        Thread.Sleep(5_000);
        return "Done with work!";
    });
}
```

请注意在命名将以异步方式调用的方法之前的 `await` 关键字。这一点很重要：如果您使用 `async` 关键字修饰方法，但内部没有至少一个 `await` 中心方法调用，那么您实际上构建的是一个同步方法调用（实际上，您将收到一个编译器警告）。

现在请注意，你需要使用 `System.Threading.Tasks` 命名空间中的 `Task` 类，将 `DoWork()` 方法重构为 `DoWorkAsync()` 方法。基本上，你不再直接返回一个具体的返回值（在当前示例中是一个 `string` 对象），而是返回一个 `Task<T>` 对象，其中泛型类型参数 `T` 是底层实际的返回值（到目前为止能理解吗？）。

`DoWorkAsync()` 的实现现在直接返回一个 `Task<T>` 对象，也就是 `Task.Run()` 的返回值。`Run()` 方法接受一个 `Func<>` 或 `Action<>` 委托，正如你在本文中目前所了解的，你可以通过使用 lambda 表达式来简化工作。基本上，你的新版本 `DoWorkAsync()` 本质上是在表达以下意思：

```
当你调用我时，我会运行一个新任务。这个任务会使调用线程休眠五秒钟，任务完成后，它会给我一个字符串返回值。我会将这个字符串放入一个新的 Task 对象中，并将其返回给调用者。
```

将 `DoWorkAsync()` 的这个新实现翻译成更自然（更富诗意）的语言后，你会对 `await` 关键字的真正作用有更深入的理解。这个关键字总是会修饰一个返回 `Task` 对象的方法。当逻辑流程到达 `await` 关键字时，调用线程会在该方法中被挂起，直到调用完成。如果你运行这个版本的应用程序，你会发现 `Completed` 消息会显示在 `Done with work!` 消息之前。如果这是一个图形界面应用程序，用户在 `DoWorkAsync()` 方法执行期间可以继续使用用户界面。

### 异步方法的命名约定

当然，你注意到了方法名从 `DoWork()` 改为了 `DoWorkAsync()`，但为什么要改呢？假设新版本的方法仍然命名为 `DoWork()`；然而，调用代码却像下面这样实现：

```
//糟糕！这里没有 await 关键字！
string message = DoWork();
```

请注意，你确实用 `async` 关键字标记了该方法，但你在 `DoWork()` 方法调用之前忽略了使用 `await` 关键字作为修饰符。此时，你将遇到编译器错误，因为 `DoWork()` 的返回值是一个 `Task` 对象，而你正试图将其直接赋值给一个字符串变量。请记住，`await` 关键字负责提取 `Task` 对象中包含的内部返回值。由于你没有使用这个关键字，就导致了类型不匹配。

> **注意**
> “可等待”方法简单来说就是返回 `Task<T>` 的方法。

鉴于返回 `Task` 对象的方法现在可以通过 `async` 和 `await` 关键字以非阻塞方式调用，微软建议（作为最佳实践）任何返回 `Task` 的方法都应加上 `Async` 后缀。这样一来，了解此命名约定的开发者会得到一个视觉提示：如果他们打算在异步上下文中调用该方法，就需要使用 `await` 关键字。

> **注意**
> 使用 `async` / `await` 关键字的 GUI 控件事件处理程序（例如按钮的 `Click` 处理程序）不遵循此命名约定（按照约定——请原谅这种冗余说法！）。

### 返回 Void 的异步方法

目前，你的 `DoWorkAsync()` 方法返回一个 `Task`，其中包含调用者将通过 `await` 关键字透明获取的“真实数据”。但是，如果你想构建一个返回 void 的异步方法呢？在这种情况下，你可以使用非泛型的 `Task` 类并省略任何 `return` 语句，如下所示：

```
static async Task MethodReturningVoidAsync()
{
    await Task.Run(() => { /* 在这里做一些工作... */
        Thread.Sleep(4_000);
    });
    Console.WriteLine("Void 方法完成");
}
```

该方法的调用者将像这样使用 `await` 和 `async` 关键字：

```
await MethodReturningVoidAsync();
Console.WriteLine("Void 方法完成");
```

### 包含多个 Await 的异步方法

单个异步方法在其实现中包含多个 `await` 上下文是完全允许的。以下代码是完全可接受的：

```
static async Task MultiAwaits()
{
    await Task.Run(() => { Thread.Sleep(2_000); });
    Console.WriteLine("第一个任务完成！");
    await Task.Run(() => { Thread.Sleep(2_000); });
    Console.WriteLine("第二个任务完成！");
    await Task.Run(() => { Thread.Sleep(2_000); });
    Console.WriteLine("第三个任务完成！");
}
```

同样，这里每个任务除了让当前线程暂停一段时间外，并没有做太多事情；然而，这些任务可以代表任何工作单元（调用 Web 服务、读取数据库等等）。

### 从非异步方法调用异步方法

前面的每个示例都使用了 `async` 关键字，以便在 `async` 方法执行时将线程返回给调用代码。回顾一下，你只能在标记为 `async` 的方法中使用 `await` 关键字。如果你不能（或不想）将方法标记为 `async` 怎么办？

幸运的是，还有其他调用异步方法的方式。如果你只是不使用 `await` 关键字，那么该方法中的代码会在 `async` 方法之后继续执行，而不会返回给调用者。如果你需要实际等待异步方法完成（这正是使用 `await` 关键字时发生的情况），你可以调用该方法的 `Result` 属性。这是 `Task` 对象的一个属性；它会等待执行完成，然后返回 `Task` 的底层数据。例如，你可以像这样调用 `DoWorkAsync()` 方法：

```
Console.WriteLine(DoWorkAsync().Result);
```

要暂停执行直到返回 `void` 返回类型的异步方法完成，只需在 `Task` 上调用 `Wait()` 方法，如下所示：

```
MethodReturningVoidAsync().Wait();
```

### 在 catch 和 finally 块中使用 Await

C# 6 引入了在 `catch` 和 `finally` 块中使用 `await` 调用的能力。要这样做，方法本身必须是 `async` 的。以下代码示例演示了此功能：

```
static async Task MethodWithTryCatch()
{
    try
    {
        //做一些工作
        return "Hello";
    }
    catch (Exception ex)
    {
        await LogTheErrors();
        throw;
    }
    finally
    {
        await DoMagicCleanUp();
    }
}
```

### 泛化异步返回类型（新增）

在 C# 7 之前，`async` 方法唯一可用的返回类型是 `Task`、`Task<T>` 和 `void`。C# 7 允许使用其他返回类型，只要它们遵循 `async` 模式。一个具体的例子是 `ValueTask`，它位于 `System.Threading.Tasks.Extensions` NuGet 包中。要安装该包，请打开包管理器控制台（从“视图” ➤ “其他窗口”），然后输入以下命令：
```

## 局部函数（新增）

```
install-package System.Threading.Tasks.Extensions
```

安装该包后，你可以创建如下代码：

```
static async ValueTask ReturnAnInt()
{
    await Task.Delay(1_000);
    return 5;
}
```

所有相同的规则都适用；它只是值类型的 `Task`，而不是强制在堆上分配对象。

局部函数在第 4 章中引入，并在第 8 章中与迭代器一起使用。它们对于异步方法也很有用。为了演示其好处，你需要先看到问题所在。添加一个名为 `MethodWithProblems()` 的新方法，并添加以下代码：

```
static async Task MethodWithProblems(int firstParam, int secondParam)
{
    Console.WriteLine("进入");
    await Task.Run(() =>
    {
        //调用长时间运行的方法
        Thread.Sleep(4_000);
        Console.WriteLine("第一个完成");
        //调用另一个长时间运行的方法，但由于第二个参数超出范围而失败
        Console.WriteLine("发生了不好的事情");
    });
}
```