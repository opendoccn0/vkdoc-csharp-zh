# 使用 `Parallel` 类的任务并行

除了数据并行，TPL 还可以用于通过 `Parallel.Invoke()` 方法轻松触发任意数量的异步任务。这种方法比使用委托或 `System.Threading` 中的成员更直接；然而，如果你需要对任务执行方式有更多控制，你可以放弃使用 `Parallel.Invoke()`，直接使用 `Task` 类，就像你在前面的示例中所做的那样。

为了说明任务并行，创建一个名为 `MyEBookReader` 的新 Windows Forms 应用程序，并确保导入了 `System.Threading.Tasks` 和 `System.Net` 命名空间。这个示例是对 .NET Framework 4.6 SDK 文档中一个有用示例的修改。在这里，你将从一个公开可用的电子书网站 Project Gutenberg（`www.gutenberg.org`）获取一本电子书，然后并行执行一组耗时的任务。

GUI 由一个多行 `TextBox` 控件（命名为 `txtBook`）和两个 `Button` 控件（`btnDownload` 和 `btnGetStats`）组成。设计好 UI 后，处理每个 `Button` 的 `Click` 事件，并在窗体的代码文件中声明一个类级别的 `string` 变量，命名为 `theEBook`。实现 `btnDownload` 的 `Click` 处理程序如下：

```csharp
private void btnDownload_Click(object sender, EventArgs e)
{
  WebClient wc = new WebClient();
  wc.DownloadStringCompleted += (s, eArgs) =>
  {
    theEBook = eArgs.Result;
    txtBook.Text = theEBook;
  };

  // Project Gutenberg 电子书《双城记》，作者查尔斯·狄更斯
  wc.DownloadStringAsync(new Uri("http://www.gutenberg.org/files/98/98-8.txt"));
}
```

`WebClient` 类是 `System.Net` 的一个成员。这个类提供了许多用于向 URI 标识的资源发送数据和从中接收数据的方法。事实证明，这些方法中有许多具有异步版本，例如 `DownloadStringAsync()`。这个方法会自动从 CLR 线程池中启动一个新线程。当 `WebClient` 完成数据获取后，它会触发 `DownloadStringCompleted` 事件，你在这里使用 C# lambda 表达式处理该事件。如果你调用这个方法的同步版本（`DownloadString()`），窗体将在相当长的时间内看起来无响应。

`btnGetStats Button` 控件的 `Click` 事件处理程序实现为提取 `theEBook` 变量中包含的单个单词，然后将字符串数组传递给几个辅助函数进行处理，如下所示：

```csharp
private void btnGetStats_Click(object sender, EventArgs e)
{
  // 从电子书中获取单词。
  string[] words = theEBook.Split(new char[]
    { ' ', '\u000A', ',', '.', ';', ':', '-', '?', '/' },
    StringSplitOptions.RemoveEmptyEntries);

  // 现在，找出最常见的十个单词。
  string[] tenMostCommon = FindTenMostCommon(words);

  // 获取最长的单词。
  string longestWord = FindLongestWord(words);

  // 现在所有任务都完成了，构建一个字符串以在消息框中显示所有统计信息。
  StringBuilder bookStats = new StringBuilder("Ten Most Common Words are:\n");
  foreach (string s in tenMostCommon)
  {
    bookStats.AppendLine(s);
  }

  bookStats.AppendFormat("Longest word is: {0}", longestWord);
  bookStats.AppendLine();
  MessageBox.Show(bookStats.ToString(), "Book info");
}
```

`FindTenMostCommon()` 方法使用 LINQ 查询来获取在字符串数组中出现频率最高的 `string` 对象列表，而 `FindLongestWord()` 则定位最长的单词。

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

![9781484213339_Fig19-03.jpg](img/image01784.jpeg)

图 19-3. 下载的电子书的统计信息

您可以通过并行调用 `FindTenMostCommon()` 和 `FindLongestWord()` 方法，确保应用程序利用主机上的所有可用 CPU。为此，请按如下方式修改 `btnGetStats_Click()` 方法：

```csharp
private void btnGetStats_Click(object sender, EventArgs e)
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

// 现在所有任务都已完成，构建一个字符串以在消息框中显示所有统计信息。
  ...
}
```

`Parallel.Invoke()` 方法需要一个 `Action<>` 委托的参数数组，您已通过 lambda 表达式间接提供了该数组。再次强调，虽然输出结果相同，但好处在于 TPL 现在将尽可能使用机器上的所有处理器来并行调用每个方法。

![Image](img/image01664.jpeg) `源代码` MyEBookReader 项目包含在 `第 19 章` 子目录中。

## 并行 LINQ 查询 (PLINQ)

在结束对 TPL 的探讨之前，请注意，还有另一种方法可以将并行任务整合到您的 .NET 应用程序中。如果您愿意，可以使用一组扩展方法，这些方法允许您构建一个 LINQ 查询，该查询将尽可能并行执行其工作负载。相应地，设计为并行运行的 LINQ 查询被称为 *PLINQ 查询*。

与使用 `Parallel` 类编写的并行代码一样，PLINQ 在必要时可以选择忽略您并行处理集合的请求。PLINQ 框架已通过多种方式进行了优化，包括确定查询是否实际上以同步方式执行得更快。

# PLINQ 与异步编程

## PLINQ 概述

在运行时，PLINQ 会分析查询的整体结构，如果查询可能从并行化中受益，它将并发运行。但是，如果并行化查询会损害性能，PLINQ 将仅按顺序运行查询。如果 PLINQ 在可能昂贵的并行算法或廉价的顺序算法之间进行选择，则默认选择顺序算法。

必要的扩展方法位于 `System.Linq` 命名空间的 `ParallelEnumerable` 类中。表 19-5 记录了一些有用的 PLINQ 扩展。

表 19-5. `ParallelEnumerable` 类的选定成员

| 成员 | 含义 |
| --- | --- |
| `AsParallel()` | 指定查询的其余部分应尽可能并行化。 |
| `WithCancellation()` | 指定 PLINQ 应定期监视所提供的取消令牌的状态，并在请求时取消执行。 |
| `WithDegreeOfParallelism()` | 指定 PLINQ 用于并行化查询的最大处理器数量。 |
| `ForAll()` | 允许并行处理结果，而无需像使用 `foreach` 关键字枚举 LINQ 结果时那样，先将结果合并回使用者线程。 |

## PLINQ 实际应用示例

要查看 PLINQ 的实际应用，请创建一个名为 `PLINQDataProcessingWithCancellation` 的最终 Windows Forms 应用程序，并导入 `System.Threading` 命名空间。这个简单的窗体只需要两个名为 `btnExecute` 和 `btnCancel` 的 `Button` 控件。然后，当单击 Execute 按钮时，您将启动一个新的 `Task`，该任务执行一个 LINQ 查询，该查询调查一个大型整数数组，仅查找 `x % 3 == 0` 为 `true` 的项。以下是该查询的*非并行*版本：

```csharp
public partial class MainForm : Form
{
...
  private void btnExecute_Click(object sender, EventArgs e)
  {
    // 启动一个新的“任务”来处理整数。
    Task.Factory.StartNew(() =>
    {
      ProcessIntData();
    });
  }

private void ProcessIntData()
  {
    // 获取一个非常大的整数数组。
    int[] source = Enumerable.Range(1, 10000000).ToArray();

// 查找 num % 3 == 0 为 true 的数字，并按降序返回。
    int[] modThreeIsZero = (from num in source where num % 3 == 0
           orderby num descending select num).ToArray();

MessageBox.Show(string.Format("找到 {0} 个匹配查询的数字！",
      modThreeIsZero.Count()));
  }
}
```

### 选择加入 PLINQ 查询

如果您想告知 TPL 尽可能并行执行此查询，您将需要使用 `AsParallel()` 扩展方法，如下所示：

```csharp
int[] modThreeIsZero = (from num in source.AsParallel() where num % 3 == 0
                        orderby num descending select num).ToArray();
```

请注意，LINQ 查询的整体格式与您在之前章节中看到的相同。但是，通过包含对 `AsParallel()` 的调用，TPL 将尝试将工作负载分配给可用的 CPU。

### 取消 PLINQ 查询

还可以使用 `CancellationTokenSource` 对象来告知 PLINQ 查询在正确条件下停止处理（通常是由于用户干预）。声明一个名为 `cancelToken` 的窗体级 `CancellationTokenSource` 对象，并实现 `btnCancel` 的 `Click` 处理程序以调用此对象的 `Cancel()` 方法。以下是相关的代码更新：

```csharp
public partial class MainForm : Form
{
  private CancellationTokenSource cancelToken = new CancellationTokenSource();

private void btnCancel_Click(object sender, EventArgs e)
  {
    cancelToken.Cancel();
  }
...
}
```

现在，通过链式调用 `WithCancellation()` 扩展方法并传入令牌，告知 PLINQ 查询应留意传入的取消请求。此外，您还需要将此 PLINQ 查询包装在适当的 `try`/`catch` 作用域中，并处理可能的异常。以下是 `ProcessIntData()` 方法的最终版本：

```csharp
private void ProcessIntData()
{
  // 获取一个非常大的整数数组。
  int[] source = Enumerable.Range(1, 10000000).ToArray();

// 查找 num % 3 == 0 为 true 的数字，并按降序返回。
  int[] modThreeIsZero = null;
  try
  {
    modThreeIsZero = (from num in
      source.AsParallel().WithCancellation(cancelToken.Token)
      where num % 3 == 0 orderby num descending
      select num).ToArray();
    MessageBox.Show(string.Format("找到 {0} 个匹配查询的数字！",
      modThreeIsZero.Count()));
  }
  catch (OperationCanceledException ex)
  {
    this.Invoke((Action)delegate
    {
      this.Text = ex.Message;
    });
  }
}
```

![Image](img/image01664.jpeg) **源代码** `PLINQDataProcessingWithCancellation` 项目位于 `第 19 章` 子目录中。

## 使用 async 关键字的异步调用

在本章（相当冗长）中，我已经涵盖了许多简洁的材料。可以肯定地说，在任何框架中，构建、调试和理解复杂的多线程应用程序都是一项挑战。虽然 TPL、PLINQ 和委托类型可以在一定程度上简化问题（尤其是与其他平台和语言相比），但开发人员仍然需要相当精通各种高级技术的来龙去脉。

自 .NET 4.5 发布以来，C# 编程语言（以及 VB 编程语言）已通过两个新关键字进行了更新，进一步简化了编写异步代码的过程。与本章中的所有示例相比，当您使用新的 `async` 和 `await` 关键字时，编译器将使用 `System.Threading` 和 `System.Threading.Tasks` 命名空间中的众多成员，为您生成大量线程代码。