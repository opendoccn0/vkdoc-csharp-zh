# 初探 C# 的 `async` 和 `await` 关键字

C# 的 `async` 关键字用于限定某个方法、Lambda 表达式或匿名方法应以异步方式*自动*调用。没错，事实就是如此。只需用 `async` 修饰符标记一个方法，CLR 就会创建一个新的执行线程来处理当前任务。此外，当调用一个 `async` 方法时，`await` 关键字会*自动*暂停当前线程的任何进一步活动，直到任务完成，从而使调用线程能够自由地继续执行其原有流程。

为了说明这一点，创建一个名为 `FunWithCSharpAsync` 的新 Windows 窗体应用程序，并将 `System.Threading` 命名空间导入到初始窗体的主代码文件中（我将初始窗体重命名为 `MainForm`）。完成此操作后，在设计器界面上放置一个 `Button` 控件（命名为 `btnCallMethod`）和一个 `TextBox` 控件（命名为 `txtInput`），并配置你想要的任何基本 UI 属性（颜色、字体、文本）。现在，处理 `Button` 控件的 `Click` 事件，并在事件处理程序中调用一个名为 `DoWork()` 的私有辅助方法，该方法会强制调用线程等待十秒钟。到目前为止的代码如下：

```
public partial class MainForm : Form
{
  public MainForm()
  {
    InitializeComponent();
  }

  private void btnCallMethod_Click(object sender, EventArgs e)
  {
    this.Text = DoWork();
  }

  private string DoWork()
  {
    Thread.Sleep(10000);
    return "Done with work!";
  }
}
```

现在，根据你在本章中的学习，你知道如果运行程序并单击此按钮，你需要等待 10 秒，文本框控件才能接收键盘输入。此外，主窗口的标题也需要等待十秒才能更新为 `"Done with work!"` 消息。

如果你使用本章之前展示的任何技术来使程序更具响应性，你将面临大量工作。然而，自 .NET 4.5 起，你可以编写以下 C# 代码：

```
public partial class MainForm : Form
{
  public MainForm()
  {
    InitializeComponent();
  }

  private async void btnCallMethod_Click(object sender, EventArgs e)
  {
    this.Text = await DoWork();
  }

  // 详见下方代码讲解...
  private Task<string> DoWork()
  {
    return Task.Run(() =>
    {
      Thread.Sleep(10000);
      return "Done with work!";
    });
  }
}
```

首先，请注意按钮的 `Click` 事件处理程序已用 `async` 关键字标记。这将该方法标记为以非阻塞方式调用的成员。另外请注意，事件处理程序的实现在将要调用的方法名称*之前*使用了 `await` 关键字。这一点很重要：如果你用 `async` 关键字修饰了一个方法，但内部没有至少一个以 `await` 为中心的方法调用，那么你实际上构建的是一个阻塞的同步方法调用（事实上，编译器会因此给出警告）。

现在，请注意你需要使用 `System.Threading.Tasks` 命名空间中的 `Task` 类来重构 `DoWork()` 方法，使其按预期工作。基本上，你不是直接返回一个特定的返回值（在当前示例中是一个 `string` 对象），而是返回一个 `Task<T>` 对象，其中泛型类型参数 `T` 是底层的实际返回值（到目前为止能理解吗？）。

`DoWork()` 的实现现在直接返回一个 `Task<T>` 对象，即 `Task.Run()` 的返回值。`Run()` 方法接受一个 `Func<>` 或 `Action<>` 委托，正如你在本书中目前所学到的，你可以通过使用 Lambda 表达式来简化工作。基本上，你的新版本 `DoWork()` 本质上是在表达以下意思：

```
当你调用我时，我将运行一个新任务。这个任务会使调用线程休眠 10 秒，任务完成后，它会给我一个字符串返回值。我会将这个字符串放入一个新的 Task<string> 对象中，并将其返回给调用者。
```

将 `DoWork()` 的这个新实现翻译成更自然（更诗意）的语言后，你对 `await` 标记的真正作用有了更深入的了解。这个关键字总是修饰一个返回 `Task` 对象的方法。当逻辑流程到达 `await` 标记时，调用线程会被挂起，直到调用完成。如果你运行这个版本的应用程序，你会发现你可以立即点击按钮并在文本区域内愉快地输入。十秒钟后，你的窗口标题会更新为完成消息通知。

## 异步方法的命名约定

现在，假设新版本的 `DoWork()` 与当前所示完全相同；然而，按钮的 `Click` 事件处理程序是这样实现的：

```
private async void btnCallMethod_Click(object sender, EventArgs e)
{
  // 哎呀！这里没有 await 关键字！
  this.Text = DoWork();
}
```

请注意，你确实用 `async` 关键字标记了该方法，但你在 `DoWork()` 方法调用之前忽略了使用 `await` 关键字作为修饰符。此时，你将遇到编译器错误，因为 `DoWork()` 的返回值是一个 `Task` 对象，而你正试图将其直接赋值给 `Text` 属性（该属性接受 `string` 数据类型）。请记住，`await` 标记负责提取 `Task` 对象中包含的内部返回值。由于你没有使用此标记，因此存在类型不匹配。

![Image](img/image01664.jpeg) **注意** “可等待”方法简单来说就是返回 `Task<T>` 的方法。

鉴于返回 `Task` 对象的方法现在可以通过 `async` 和 `await` 标记以非阻塞方式调用，微软建议（作为最佳实践）任何返回 `Task` 的方法都应使用 `Async` 后缀进行标记。这样，了解此命名约定的开发人员会得到一个视觉提示：如果他们打算在异步上下文中调用该方法，则需要使用 `await` 关键字。

![Image](img/image01664.jpeg) **注意** 使用 `async` / `await` 关键字的 GUI 控件事件处理程序（例如你的按钮 `Click` 处理程序）不遵循此命名约定（按照约定——请原谅这种冗余！）。

此外，`DoWork()` 方法也可以用 `async` 和 `await` 标记进行修饰（尽管对于当前示例并非严格必需）。基于这些要点，以下是当前示例的最终更新版本，它符合推荐的命名约定：

```
public partial class MainForm : Form
{
  public MainForm()
  {
    InitializeComponent();
  }
  private async void btnCallMethod_Click(object sender, EventArgs e)
  {
    this.Text = await DoWorkAsync();
  }

  private async Task<string> DoWorkAsync()
  {
    return await Task.Run(() =>
    {
      Thread.Sleep(10000);
      return "Done with work!";
    });
  }
}
```

## 返回 Void 的异步方法

目前，你的 `DoWork()` 方法返回一个 `Task`，其中包含调用者将通过 `await` 关键字透明获取的“真实数据”。但是，如果你想构建一个返回 void 的异步方法呢？在这种情况下，你使用非泛型的 `Task` 类并省略任何 `return` 语句，如下所示：

```
private async Task MethodReturningVoidAsync()
{
  await Task.Run(() => { /* 在此处执行一些工作... */
                         Thread.Sleep(4000);
                       });
}
```

此方法的调用者，例如第二个按钮的 `Click` 事件处理程序，将像这样使用 `await` 和 `async` 关键字：

```
private async void btnVoidMethodCall_Click(object sender, EventArgs e)
{
  await MethodReturningVoidAsync();
  MessageBox.Show("Done!");
}
```

## 包含多个 Await 的异步方法


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，将给定的英文文本翻译成中文。


一个单独的 `async` 方法在其实现中包含多个 `await` 上下文是完全允许的。假设你的应用程序现在有第三个按钮 `Click` 事件处理程序，它已经被标记了 `async` 关键字。在本例的前面部分中，`Click` 处理程序特意调用了一些运行底层 `Task` 的外部方法；然而，你可以通过一组 lambda 表达式内联此逻辑，如下所示：

```
private async void btnMutliAwaits_Click(object sender, EventArgs e)
{
  await Task.Run(() => { Thread.Sleep(2000); });
  MessageBox.Show("Done with first task!");

await Task.Run(() => { Thread.Sleep(2000); });
  MessageBox.Show("Done with second task!");

await Task.Run(() => { Thread.Sleep(2000); });
  MessageBox.Show("Done with third task!");
}
```

同样，这里的每个任务除了暂时挂起当前线程外，并没有做太多事情；然而，任何工作单元都可以由这些任务来表示（调用 Web 服务、读取数据库等等）。无论如何，让我们总结一下本例的要点，如下所示：

*   方法（以及 lambda 表达式或匿名方法）可以用 `async` 关键字标记，以使该方法能够以非阻塞方式工作。
*   用 `async` 关键字标记的方法（以及 lambda 表达式或匿名方法）将以*阻塞*方式运行，直到遇到 `await` 关键字。
*   一个单独的 `async` 方法可以有多个 `await` 上下文。
*   当遇到 `await` 表达式时，调用线程将被挂起，直到等待的任务完成。在此期间，控制权将返回给方法的调用者。
*   `await` 关键字会隐藏返回的 `Task` 对象，使其看起来像是直接返回底层的返回值。没有返回值的方法则直接返回 void。
*   作为命名约定，要异步调用的方法应使用 `Async` 后缀进行标记。

![Image](img/image01664.jpeg) **源代码** `FunWithCSharpAsync` 项目位于 `第 19 章` 子目录中。

## 使用 Async/Await 改造 AddWithThreads 示例

在本章的前面部分，你使用 .NET 平台的原始线程 API `System.Threading` 构建了一个名为 `AddWithThreads` 的示例。现在，让我们改造这个示例，使用 C# 的 `async` 和 `await` 关键字，以展示应用程序逻辑可以变得多么简洁。首先，让我提醒你 `AddWithThreads` 项目最初是如何工作的。

*   你创建了一个名为 `AddParams` 的自定义类，它表示要相加的数据。
*   你使用了 `Thread` 类和 `ParameterizedThreadStart` 委托来指向一个接收 `AddParams` 对象的 `Add()` 方法。
*   你使用了 `AutoResetEvent` 类来确保调用线程等待辅助线程完成。

总而言之，仅仅为了在辅助执行线程上计算两个数的加法，就需要付出相当大的努力！以下是同一个项目，现在使用正在讨论的技术进行了重构（我在这里没有重新打印 `AddParams` 类，但回想一下，它只有两个字段 `a` 和 `b` 来表示要相加的数据）：

```
class Program
{
  static void Main(string[] args)
  {
    AddAsync();
    Console.ReadLine();
  }

private static async Task AddAsync()
  {
    Console.WriteLine("***** Adding with Thread objects *****");
    Console.WriteLine("ID of thread in Main(): {0}",
      Thread.CurrentThread.ManagedThreadId);

AddParams ap = new AddParams(10, 10);
    await Sum(ap);

Console.WriteLine("Other thread is done!");
  }

static async Task Sum(object data)
  {
    await Task.Run(() =>
    {
      if (data is AddParams)
      {
        Console.WriteLine("ID of thread in Add(): {0}",
          Thread.CurrentThread.ManagedThreadId);

AddParams ap = (AddParams)data;
          Console.WriteLine("{0} + {1} is {2}",
            ap.a, ap.b, ap.a + ap.b);
      }
    });
  }
}
```

我想指出的第一点是，最初在 `Main()` 中的代码已被移到一个名为 `AddAsync()` 的新方法中。原因不仅是为了符合预期的命名约定，而且还引出了一个重要的点。

![Image](img/image01664.jpeg) **注意** 可执行文件的 `Main()` 方法不能使用 `async` 关键字标记。

请注意，`AddAsync()` 被标记了 `async` 标记，并定义了一个 `await` 上下文。同样，`Sum()` 方法正在启动一个新的 `Task` 来执行工作单元。无论如何，你瞧，当你运行程序时，你会发现 10 加 10 确实仍然是 20。但是请注意，你确实有两个唯一的线程 ID。

```
 ***** Adding with Thread objects *****
ID of thread in Main(): 1
ID of thread in Add(): 3
10 + 10 is 20
Other thread is done!
```

![Image](img/image01664.jpeg) **源代码** `AddWithThreadsAsync` 项目位于 `第 19 章` 子目录中。

所以，正如你所见，`async` 和 `await` 关键字可以简化在辅助执行线程上调用方法的过程。虽然你只学习了几个关于 C# 语言这方面功能的示例，但这已经为你进一步探索打下了良好的基础。

## 总结

本章首先研究了如何配置 .NET 委托类型以异步方式执行方法。如你所见，`BeginInvoke()` 和 `EndInvoke()` 方法允许你以最小的麻烦间接操作辅助线程。在此讨论中，你还了解了 `IAsyncResult` 接口和 `AsyncResult` 类类型。正如你所了解的，这些类型提供了各种方法来同步调用线程并获取可能的方法返回值。

本章的下一部分研究了 `System.Threading` 命名空间的作用。如你所知，当应用程序创建额外的执行线程时，结果是该程序能够（看起来是）同时执行多项任务。你还研究了保护线程敏感代码块的几种方法，以确保共享资源不会变成无用的虚假数据单元。

然后，本章研究了 .NET 4.0 引入的一些用于多线程开发的新模型，特别是任务并行库 (TPL) 和 PLINQ。最后，我通过介绍 `async` 和 `await` 关键字的作用来结束本章。如你所见，这些关键字在后台使用了 TPL 框架的许多类型；然而，编译器为你完成了大部分工作，以创建复杂的线程和同步代码。

