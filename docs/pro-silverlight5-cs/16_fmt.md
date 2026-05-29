# 十六、多线程操作

Silverlight 最意想不到的惊喜之一是它对*多线程*的支持——同时执行多段代码的艺术。这是全部的关键部分。这是用 WPF 和 Windows 窗体构建的富客户端应用中的一个常用功能。然而，多线程并没有出现在大多数基于浏览器的开发人员的工具包中，而且它在 JavaScript 和 Flash 中也是不存在的。

第二个惊喜是 Silverlight 的线程工具与完整版是多么的相似。NET 框架。和普通的一样。NET 编程，Silverlight 开发人员可以用 `Thread` 类创建新线程，用 `BackgroundWorker` 管理长时间运行的操作，甚至用 `ThreadPool` 向工作线程池提交任务。所有这些成分都完全仿照它们的对应物。NET Framework，所以已经编写了多线程客户端应用的开发人员将很快发现自己对 Silverlight 驾轻就熟。尽管有一些明显的限制，例如，你不能用 Silverlight 代码控制线程优先级，但是这些问题并没有阻止 Silverlight 线程的强大。

在这一章中，你将从看一看底层的 `Thread` 类开始，它给了你最灵活的方法来随意创建新的线程。在这个过程中，您将探索 Silverlight 线程模型以及它所强加的规则。然后，您将研究更高级别的 `BackgroundWorker` 类，它为您提供了一种处理后台任务的简便、实用的方法。

## 了解多线程

当您使用线程编程时，您编写代码时就好像每个线程都是独立运行的。在幕后，Windows 操作系统给每个线程一个短暂的时间单位(称为*时间片*)来执行一些工作，然后它将线程冻结在假死状态。稍后(可能只有几毫秒)，操作系统释放线程，允许它执行更多的工作。

这种持续中断的模式被称为*抢占式多任务*。它的发生完全不受你的程序控制。您的应用的行为(在大多数情况下)就好像它拥有的所有线程都在同时运行，并且每个线程都像一个独立的程序在执行某项任务一样继续运行。

![images](img/square.jpg) **注意**如果你有多个 CPU 或者一个双核 CPU，有可能两个线程会同时执行，但不一定可能——毕竟 Silverlight 插件、其他应用和服务以及客户端的操作系统也会争夺 CPU 的注意力。此外，使用 Silverlight 等编程平台执行的高级任务将被翻译成许多低级指令。在某些情况下，双核 CPU 可以同时执行多条指令，这意味着单个线程可以让多个 CPU 内核保持忙碌。

### 多线程的目标

多线程增加了复杂性。如果您决定使用多线程，您需要仔细编码，以避免可能导致以后神秘错误的小错误。在将应用拆分成单独的线程之前，您应该仔细考虑是否需要额外的工作。

在程序中使用多线程主要有三个原因:

*   *让客户端响应更快*:如果你在一个单独的线程上运行一个耗时的任务，用户仍然可以与你的应用的用户界面交互来执行其他任务。您甚至可以让用户能够在后台工作完成之前取消它。相比之下，单线程应用在主线程上执行耗时的工作时会锁定用户界面。

*   一次完成几项任务:多线程本身并不能提高典型的单 CPU 计算机的性能。(事实上，跟踪新线程所需的额外开销实际上会略微降低性能。)但是某些任务可能涉及高度的延迟，例如从外部源(网页、数据库或网络上的文件)获取数据或与远程组件通信。当这些任务正在进行时，CPU 实际上是空闲的。虽然你不能减少等待时间，但你可以利用这段时间来执行其他工作。例如，您可以同时向三个 web 服务发送请求以减少总时间，或者您可以在等待调用完成时执行 CPU 密集型工作。

*   *使服务器应用可伸缩*:服务器端应用需要能够处理任意数量的客户端。根据您使用的技术，这可能会自动完成(如果您正在创建一个 ASP.NET web 应用)。在其他情况下，您可能需要自己创建这个基础结构—例如，如果您正在使用。NET 网络类，在[第 23 章](23.html#ch23)中演示。这种类型的设计通常适用于。基于. NET 的服务器应用，而不是 Silverlight 应用。

在本章中，你将探索一个多线程很有意义的例子:在后台处理一个耗时的操作。您将看到如何保持应用的响应性，避免线程错误，并添加对进度通知和取消的支持。

![images](img/square.jpg) **提示**CPU 很少是 Silverlight 应用性能的限制因素。网络延迟、缓慢的 web 服务和磁盘访问是更常见的限制因素。因此，多线程很少能提高的整体性能，即使在双核 CPU 上也是如此。然而，通过提高响应能力，它可以让用户感觉应用的性能更好。

### 调度程序

在某些情况下，使用系统中的 `DispatcherTimer` 类可以完全避免线程问题。Windows.Threading 命名空间在第 11 章中，`DispatcherTimer` 被用来为一个简单的街机游戏中的投弹动画提供动力。

`DispatcherTimer` 不提供真正的多线程执行。相反，它会在主应用线程上触发一个周期性的滴答事件。这个事件会中断应用中正在发生的任何事情，让您有机会执行一些工作。但是如果您需要频繁地执行少量的工作(例如，每隔几分之一秒启动一组新的投弹动画)，`DispatcherTimer` 就像实际的多线程一样无缝地工作。

`DispatcherTimer` 的优点是 `Tick` 事件总是在主应用线程上执行，从而避免了同步问题和本章中要考虑的其他令人头疼的问题。然而，这种行为也引入了许多限制。例如，如果您的计时器事件处理代码执行一项耗时的任务，用户界面会一直锁定，直到它完成。因此，计时器不能帮助您提高用户界面的响应速度，也不允许您缩短高延迟操作的等待时间。为了获得这个功能，你需要本章中讨论的真正的多线程。

但是，在某些情况下，巧妙使用 `DispatcherTimer` 可以达到您需要的效果。例如，定期检查 web 服务的新数据是一个很好的方法。正如你在[第 19 章](19.html#ch19)中了解到的，所有的 web 服务调用都是异步的，并且是在后台线程上执行的。因此，您可以使用 `DispatcherTimer` 创建一个应用，该应用定期从慢速 web 服务下载数据。例如，它可能每五分钟触发一次，然后异步启动 web 服务调用，从而允许在后台线程上进行耗时的下载。

![images](img/square.jpg) **注意**dispatcher timer 的名字指的是 *dispatcher* ，它控制一个 Silverlight 应用中的主应用线程。在本章中，您将了解更多关于调度程序的内容。

## 线程类

创建多线程 Silverlight 应用最直接的方法是使用系统中的 `Thread` 类。线程命名空间。每个线程对象代表一个单独的执行线程。

要使用 `Thread` 类，首先要创建一个新的 `Thread` 对象，然后向要异步调用的方法提供一个委托。一个线程对象只能指向一个方法。这个方法的签名在几个方面受到限制。它不能有返回值，并且必须没有参数(在这种情况下，它匹配 `ThreadStart` 委托)或只有一个对象参数(在这种情况下，它匹配 `ParameterizedThreadStart` 委托)。

例如，如果您有这样一个方法:

```csharp
private void DoSomething()
{ ... }
```

您可以创建一个线程来使用它，如下所示:

```csharp
Thread thread = new Thread(DoSomething);
```

创建线程对象后，可以通过调用线程来启动它。`Start()`方法。如果你的线程接受一个对象参数，你就在这个时候传入它。

```csharp
thread.Start();
```

`Start()`方法立即返回，您的代码开始在新线程上异步执行。当方法结束时，线程被销毁，不能被重用。在这两者之间，您可以使用一小组属性和方法来控制线程的执行。表 16-1 列出了最重要的。

![images](img/t1601.jpg)

![images](img/square.jpg) **注**经验丰富。NET 程序员会注意到，Silverlight 版本的 `Thread` 类省略了一些细节。在 Silverlight 中，所有线程都是后台线程，不能设置线程优先级，也不能临时暂停然后恢复一个线程。类似地，尽管 `Thread` 类包含一个 `Abort()`方法，该方法终止一个具有未处理异常的线程，但该方法标记有 `SecurityCritical` 属性，因此只能由 Silverlight 插件调用，而不能由应用代码调用。

多线程编程的挑战在于后台线程和主应用线程之间的通信。在线程启动时向它传递信息非常容易(使用参数)。但是，在线程运行时尝试与它通信，并在它完成时尝试返回数据是两个更困难的任务。您可能需要使用锁定来确保相同的数据不会同时在两个线程上被访问(多线程编程的一个主要缺点)，并使用封送来确保您不会从后台线程访问用户界面元素(一个同样糟糕的错误)。更糟糕的是，线程错误不会导致编译时警告，也不一定会导致明显的错误。它们可能会导致更微妙的问题，这些问题只在偶然的、难以诊断的情况下才会出现。在接下来的几节中，您将学习如何安全地使用后台线程。

### 将代码封送到用户界面线程

很像.NET客户端应用（例如，WPF应用和Windows窗体应用），Silverlight支持一个*单线程单元*模型。在这个模型中，单个线程运行整个应用，并拥有代表用户界面元素的所有对象。此外，所有这些元素都有*线程关联*。创建它们的线程拥有它们，其他线程不能直接与它们交互。如果您违反了这条规则——例如，试图从后台线程访问用户界面对象——您肯定会立即导致异常、锁定或更微妙的问题。

为了保持应用平稳运行，Silverlight使用了一个*调度器*。调度程序拥有主应用线程，并管理工作项目队列。当您的应用运行时，`dispatcher`接受新的工作请求并一次执行一个。

![images](img/square.jpg) **注意**调度员是系统的一个实例。WPF引入的`Windows.Threading.Dispatcher`类。

您可以通过`dispatcher`属性从任何元素中检索调度程序。`dispatcher`类只包含两个成员：一个是`CheckAccess()`方法，允许您确定是否在正确的线程上与应用的用户界面进行交互；另一个是`BeginInvoke()`方法，允许您将代码封送到`Dispatcher`控制的主应用线程。

![images](img/square.jpg) **提示**调度员。`CheckAccess()`方法对Visual Studio IntelliSense隐藏。你可以在代码中使用它；你只是不会在弹出的成员列表中看到它。

例如，下面的代码通过创建一个新系统来响应按钮单击。线程。线程对象。然后，它使用该线程启动一小段代码来更改当前页面中的文本框：

```csharp
private void cmdBreakRules_Click(object sender, RoutedEventArgs e)
{
    Thread thread = new Thread(UpdateTextWrong);
    thread.Start();
}

private void UpdateTextWrong()
{
    // Simulate some work taking place with a five-second delay.
    Thread.Sleep(TimeSpan.FromSeconds(5));
    txt.Text = "Here is some new text.";
}
```

这段代码注定要失败。`UpdateTextWrong()`方法将在新线程上执行，该线程不允许访问Silverlight对象。结果是导致代码脱轨的未授权的`AccessException`。

若要更正此代码，您需要获取对拥有`TextBox`对象的调度程序的引用（该调度程序也是拥有页面和应用中所有其他Silverlight对象的调度程序）。当您可以访问调度程序时，您可以呼叫调度程序。`BeginInvoke()`将一些代码封送到调度程序线程。本质上，`BeginInvoke()`将您的代码调度为调度程序的任务。然后，调度程序执行该代码。

下面是更正后的代码：

```csharp
private void cmdFollowRules_Click(object sender, RoutedEventArgs e)
{
    Thread thread = new Thread(UpdateTextRight);
    thread.Start();
}

private void UpdateTextRight()
{
    // Simulate some work taking place with a five-second delay.
    Thread.Sleep(TimeSpan.FromSeconds(5));
    // Get the dispatcher from the current page, and use it to invoke
    // the update code.
    this.Dispatcher.BeginInvoke((ThreadStart) delegate()
        {
            txt.Text = "Here is some new text.";
        }
    );
}
```

调度员。`BeginInvoke()`方法接受一个参数：一个委托，它指向包含要执行的代码的方法。这可以是代码中其他地方的方法，也可以使用匿名方法来内联定义代码（如本例所示）。内联方法适用于简单的操作，比如这个单行更新。但是，如果您需要使用更复杂的过程来更新用户界面，最好将这些代码放入一个单独的方法中，如下所示：

```csharp
private void UpdateTextRight()
{
    // Simulate some work taking place with a five-second delay.
    Thread.Sleep(TimeSpan.FromSeconds(5));
    // Get the dispatcher from the current page, and use it to invoke
    // the update code.
    this.Dispatcher.BeginInvoke(SetText);
}

private void SetText()
{
    txt.Text = "Here is some new text.";
}
```

![images](img/square.jpg) **注意**`BeginInvoke()`方法也有一个返回值，在前面的例子中没有使用。`BeginInvoke()`返回`DispatcherOperation`对象，该对象允许您跟踪封送处理操作的状态，并确定代码何时执行。然而，`DispatcherOperation`很少有用，因为传递给`BeginInvoke()`的代码应该只需要很少的时间。

请记住，如果您正在执行一个耗时的后台操作，您需要在一个单独的线程上执行这个操作，然后*将它的结果发送给调度程序线程（此时您将更新用户界面或更改一个共享对象）。在传递给`BeginInvoke()`的方法中执行耗时的代码是没有意义的。例如，这个稍微重新安排的代码仍然有效，但是不切实际：*

```csharp
private void UpdateTextRight()
{
    // Get the dispatcher from the current page.
    this.Dispatcher.BeginInvoke((ThreadStart) delegate()
        {
            // Simulate some work taking place.
            Thread.Sleep(TimeSpan.FromSeconds(5));
            txt.Text = "Here is some new text.";
        }
    );
}
```

这里的问题是所有的工作都发生在dispatcher线程上。这意味着这段代码与非多线程应用一样绑定了调度程序。

#### 创建线程包装器

前面的示例展示了如何从后台线程直接更新用户界面。然而，这种方法并不理想。它创建了复杂的、紧密耦合的应用，将执行任务的代码与显示数据的代码混合在一起。结果是应用变得更加复杂，灵活性降低，并且难以更改。例如，如果您更改了上一个示例中文本框的名称，或者用不同的控件替换它，您还需要修改线程代码。

更好的方法是创建一个线程，将信息传递回主应用，并让应用处理显示细节。为了更容易使用这种方法，通常将线程代码和数据包装到一个单独的类中。然后，您可以为该类添加输入和输出信息的属性。这个自定义类通常被称为*线程包装器*。

在创建线程包装器之前，有必要将所有线程要素分解到一个基类中。这样，您可以使用相同的模式创建多个后台任务，而不必每次都重复相同的代码。

您将一部分一部分地研究`ThreadWrapperBase`类。首先，用`abstract`关键字声明`ThreadWrapperBase`，这样它就不能自己被实例化。相反，您需要创建一个派生类。

```csharp
public abstract class ThreadWrapperBase
{ ... }
```

`ThreadWrapperBase`定义了一个名为`Status`的公共属性，该属性从枚举中返回三个值之一（未启动、正在进行或已完成）：

```csharp
// Track the status of the task.
private StatusState status = StatusState.Unstarted;

public StatusState Status
{
    get { return status; }
}
```

`ThreadWrapperBase`包装一个线程对象。它公开了一个公共的`Start()`方法，当调用该方法时，创建线程并启动它：

```csharp
// This is the thread where the task is carried out.
private Thread thread;

// Start the new operation.
```

public void Start()
{
    if (status == StatusState.InProgress)
    {
        throw new InvalidOperationException("Already in progress.");
    }
    else
    {
        // Initialize the new task.
        status = StatusState.InProgress;
        // Create the thread.
        thread = new Thread(StartTaskAsync);
        // Start the thread.
        thread.Start();
    }
}

该线程执行一个名为 `StartTaskAsync()` 的私有方法。这个方法将工作外包给另外两个方法：`DoTask()` 和 `OnCompleted()`。`DoTask()` 执行实际的工作（计算质数）。`OnCompleted()` 触发一个完成事件或触发一个回调来通知客户端。这两个细节都特定于手头的特定任务，所以它们被实现为派生类将覆盖的抽象方法：

```csharp
private void StartTaskAsync()
{
    DoTask();
    status = StatusState.Completed;
    OnCompleted();
}

// Override this class to supply the task logic.
protected abstract void DoTask();

// Override this class to supply the callback logic.
protected abstract void OnCompleted();
```

这就完成了 `ThreadWrapperBase` 类。现在，您需要创建一个使用它的派生类。下一节给出了一个寻找素数的算法的实际例子。

### 创建工人类

任何多线程测试的基本要素都是一个耗时的过程。下面的例子使用了一种常见的算法，叫做厄拉多塞的筛，用于寻找给定范围内的素数，它是由厄拉多塞在大约公元前 240 年发明的。使用这种算法，首先要列出一系列数字中的所有整数。然后，删除所有小于或等于最大数平方根的素数的倍数。剩下的数字是质数。

在这个例子中，你不会考虑证明厄拉多塞筛子工作原理的理论，也不会考虑执行它的相当简单的代码。（同样，不要担心优化它或将其与其他技术进行比较。）但是，您将看到如何在后台线程上执行厄拉多塞算法的筛选。

本章的在线示例中提供了 `FindPrimesThreadWrapper` 类的完整代码。像任何从 `ThreadWrapperBase` 派生的类一样，它需要提供四样东西：

*   **存储初始数据的字段或属性**：在这个例子中，这些是描述搜索范围的 `from` 和 `to` 数字。
*   **存储最终数据的字段或属性**：在这个例子中，这是最终的素数表，它存储在一个数组中。
*   **一个执行实际操作**的被覆盖的 `DoTask()` 方法：它使用初始数据并设置最终结果。
*   **引发完成事件**的被覆盖的 `OnCompleted()` 方法：通常，这个完成事件使用一个提供最终数据的自定义 `EventArgs` 对象。在本例中，`FindPrimesCompletedEventArgs` 类包装了 `from` 和 `to` 数字以及素数列表数组。

以下是 `FindPrimesThreadWrapper` 的代码：

```csharp
public class FindPrimesThreadWrapper : ThreadWrapperBase
{
    // Store the input and output information.
    private int fromNumber, toNumber;
    private int[] primeList;

    public FindPrimesThreadWrapper(int from, int to)
    {
        this.fromNumber = from;
        this.toNumber = to;
    }

    protected override void DoTask()
    {
        // Find the primes between fromNumber and toNumber,
        // and return them as an array of integers.
        // (See the code in the downloadable examples.)
    }

    public event EventHandler<FindPrimesCompletedEventArgs> Completed;

    protected override void OnCompleted()
    {
        // Signal that the operation is complete.
        if (Completed != null)
            Completed(this,
              new FindPrimesCompletedEventArgs(fromNumber, toNumber, primeList));
    }
}
```

需要注意的是，`FindPrimesThreadWrapper` 类使用的数据 `from` 和 `to` 数字以及质数列表——是不公开的。这可以防止主应用线程在后台线程使用该信息时访问它，这是一个潜在的危险场景，可能会导致数据错误。使素数列表可用的一种方法是添加一个公共属性。然后，此属性可以检查 `ThreadWrapperBase` 的 `状态` 属性，并且仅当线程完成其处理时才返回主要列表。

更好的方法是用回调或事件通知用户，就像线程包装器中演示的完成事件一样。但是，重要的是要记住，从后台线程触发的事件会继续在该线程上执行，不管代码是在哪里定义的。因此，当处理 `Completed` 事件时，在尝试更新用户界面或当前页中的任何数据之前，仍需要使用封送处理代码将执行转移到主应用线程。

![images](img/square.jpg) **注意** 如果你真的需要将同一个对象暴露给两个可能同时使用它的线程，你必须用锁来保护对那个对象的访问。就像羽翼丰满的 .NET 应用中，可以使用 `lock` 关键字获得对内存中对象的独占访问。然而，锁定会使应用设计变得复杂，并引发其他潜在的问题。它会降低性能，因为其他线程必须等待访问锁定的对象，如果两个线程试图在相同的对象上实现锁定，它会导致死锁。

### 使用螺纹包装器

最后一个组件是使用 `FindPrimesThreadWrapper` 的 Silverlight 示例应用。图 16-1 显示了一个这样的例子。此页面允许用户选择要搜索的号码范围。当用户点击 Find Primes 时，搜索开始，但它发生在后台。搜索完成后，素数列表出现在一个列表中。

![images](img/9781430234791_Fig16-01.jpg)

**图 16-1。** 一个完整的素数搜索

支撑这个页面的代码很简单。当用户单击 Find Primes 按钮时，应用禁用该按钮（防止多个并发搜索，这是可能的，但可能会使用户感到困惑），并确定搜索范围。然后，它创建 `FindPrimesThreadWrapper` 对象，将事件处理程序挂接到已完成的事件，并调用 `Start()` 开始处理：

```csharp
private FindPrimesThreadWrapper threadWrapper;

private void cmdFind_Click(object sender, RoutedEventArgs e)
{
    // Disable the button and clear previous results.
    cmdFind.IsEnabled = false;
    lstPrimes.ItemsSource = null;

    // Get the search range.
    int from, to;
    if (!Int32.TryParse(txtFrom.Text, out from))
    {
        lblStatus.Text = "Invalid From value.";
        return;
    }
    if (!Int32.TryParse(txtTo.Text, out to))
    {
        lblStatus.Text = "Invalid To value.";
        return;
    }

    // Start the search for primes on another thread.
    threadWrapper = new FindPrimesThreadWrapper(from, to);
```

threadWrapper.Completed += threadWrapper_Completed;

threadWrapper.Start();

lblStatus.Text = "The search is in progress...";

}`

当任务正在进行中时，应用保持显著的响应。用户可以单击其他控件、在文本框中键入内容等等，而没有任何迹象表明 CPU 正在后台执行额外的工作。

当作业完成时，将触发 `Completed` 事件，并检索和显示主要列表:

```
private void threadWrapper_Completed(object sender, FindPrimesCompletedEventArgs e)

{

    FindPrimesThreadWrapper thread = (FindPrimesThreadWrapper)sender;

    this.Dispatcher.BeginInvoke(delegate()

        {

            if (thread.Status == StatusState.Completed)

            {

                int[] primes = e.PrimeList;

                lblStatus.Text = "Found " + primes.Length + " prime numbers.";

                lstPrimes.ItemsSource = primes;

            }

            cmdFind.IsEnabled = true;

        }

    );

}
```

#### 取消支持

现在您已经有了基本的基础设施，只需要再做一点工作来添加额外的特性，比如取消和进度通知。

例如，为了使取消生效，您的线程包装器需要一个字段，当该字段为真时，表示是时候停止处理了。您的工作代码可以定期检查该字段。下面是您可以添加到 `ThreadWrapperBase` 的代码，以使其成为一个标准功能:

```
// Flag that indicates a stop is requested.

private bool cancelRequested = false;

protected bool CancelRequested

{

    get { return cancelRequested; }

}

// Call this to request a cancel.

public void RequestCancel()

{

    cancelRequested = true;

}

// When cancelling, the worker should call the OnCancelled() method

// to raise the Cancelled event.

public event EventHandler Cancelled;

protected void OnCancelled()

{

    if (Cancelled != null)

      Cancelled(this, EventArgs.Empty);

}
```

这是 `FindPrimesThreadWrapper` 中修改过的一段工作代码。`DoWork()` 方法，它进行定期检查(在整个操作过程中大约检查 100 次)以查看是否请求了取消:

```
int iteration = list.Length / 100;

if (i % iteration == 0)

{

    if (CancelRequested)

    {

        return;

    }

}
```

您还需要修改 `ThreadWrapperBase`。`StartTaskAsync()` 方法，这样它可以识别操作结束的两种可能方式——正常完成或被取消请求中断:

```
private void StartTaskAsync()

{

    DoTask();

    if (CancelRequested)

    {

        status = StatusState.Cancelled;

        OnCancelled();

    }

    else

    {

        status = StatusState.Completed;

        OnCompleted();

    }

}
```

要在图 16-1 所示的例子中使用这个取消功能，你只需要在取消的事件上挂一个事件处理器，并添加一个新的取消按钮。以下代码启动对当前任务的取消请求:

```
private void cmdCancel_Click(object sender, RoutedEventArgs e)

{

    threadWrapper.RequestCancel();

}
```

下面是取消完成时运行的事件处理程序:

```
private void threadWrapper_Cancelled(object sender, EventArgs e)

{

    this.Dispatcher.BeginInvoke(delegate() {

        lblStatus.Text = "Search cancelled.";

        cmdFind.IsEnabled = true;

        cmdCancel.IsEnabled = false;

    });

}
```

请记住，Silverlight 线程不能用 `Abort()` 方法停止，所以您别无选择，只能请求一个礼貌的停止，工作代码可以选择接受或忽略它。

### 背景工作人员

到目前为止，您已经看到了多线程的简单方法——创建一个新系统。手动线程对象，提供你的异步代码，用线程启动它。`Start()` 方法。这种方法非常强大，因为线程对象没有任何阻碍。你可以随意创建几十个线程，随时向它们传递信息，用 `Thread` 暂时延迟它们。`Sleep()`，等等。但是，这种做法也有点危险。如果您访问共享数据，您需要使用锁定来防止细微的错误。如果频繁或大量地创建线程，将会产生额外的、不必要的开销。

系统提供了一种最简单、最安全的多线程处理方法。component model . background worker 组件，它最初是用。NET 2.0 来简化 Windows 窗体应用中的线程考虑事项。幸运的是，`BackgroundWorker` 在 Silverlight 中同样得心应手。`BackgroundWorker` 组件为您提供了一种在单独的线程上运行耗时任务的简单方法。它在幕后使用调度程序，并通过基于事件的模型抽象出封送问题。

正如您将看到的，`BackgroundWorker` 还支持两个多余的东西:进度事件和取消消息。在这两种情况下，线程细节都是隐藏的，便于编码。事实上，`BackgroundWorker` 是 Silverlight 多线程最实用的工具。

![images](img/square.jpg) **注意**如果您有一个从开始到结束在后台运行的异步任务，`BackgroundWorker` 是完美的(可选地支持进度报告和取消)。如果您有其他想法，例如，贯穿应用整个生命周期的异步任务，或者在应用工作时与应用通信的异步任务，您必须设计一个使用您已经看到的线程特性的定制解决方案。

#### 创建后台工作程序

若要使用 `BackgroundWorker`，首先要在代码中创建一个实例，并以编程方式附加事件处理程序。`BackgroundWorker` 的核心事件是 `DoWork`、`ProgressChanged` 和 `RunWorkerCompleted`。您将在下面的示例中考虑它们。

![images](img/square.jpg) **提示**如果您需要执行多个异步任务，您可以在需要时创建您的 `BackgroundWorker` 对象，并将它们存储在某种集合中以供跟踪。这里描述的示例只使用了一个 `BackgroundWorker`，它是在页面第一次实例化时用代码创建的。

下面是启用进度通知和取消支持并附加事件处理程序的初始化代码。这段代码放在名为 `BackgroundWorkerTest` 的页面的构造函数中:

```
private BackgroundWorker backgroundWorker = new BackgroundWorker();

public BackgroundWorkerTest()

{

    InitializeComponent();

    backgroundWorker.WorkerReportsProgress = true;

    backgroundWorker.WorkerSupportsCancellation = true;

    backgroundWorker.DoWork += backgroundWorker_DoWork;
```

#### 运行后台工作程序

将 `BackgroundWorker` 用于质数搜索示例的第一步是创建一个自定义类，该类允许您将输入参数传输到 `BackgroundWorker`。当您调用 `BackgroundWorker.RunWorkerAsync()` 时，您可以提供任何对象，该对象被传递给 `DoWork` 事件。但是，您只能提供一个对象，因此您需要将 to 和 from 数字包装到一个类中：

```csharp
public class FindPrimesInput
{
    public int From { get; set; }
    public int To { get; set; }

    public FindPrimesInput(int from, int to)
    {
        From = from;
        To = to;
    }
}
```

要启动 `BackgroundWorker`，您需要调用 `BackgroundWorker.RunWorkerAsync()` 方法，并传入 `FindPrimesInput` 对象。下面是当用户单击查找质数按钮时执行此操作的代码：

```csharp
private void cmdFind_Click(object sender, RoutedEventArgs e)
{
    // Disable this button and clear previous results.
    cmdFind.IsEnabled = false;
    cmdCancel.IsEnabled = true;
    lstPrimes.Items.Clear();

    // Get the search range.
    int from, to;
    if (!Int32.TryParse(txtFrom.Text, out from))
    {
        MessageBox.Show("Invalid From value.");
        return;
    }
    if (!Int32.TryParse(txtTo.Text, out to))
    {
        MessageBox.Show("Invalid To value.");
        return;
    }

    // Start the search for primes on another thread.
    FindPrimesInput input = new FindPrimesInput(from, to);
    backgroundWorker.RunWorkerAsync(input);
}
```

当 `BackgroundWorker` 开始执行时，它在一个单独的线程上触发 `DoWork` 事件。`BackgroundWorker` 从运行时线程池中借用了一个线程，而不是创建这个线程（这会导致一些开销）。当任务完成时，`BackgroundWorker` 将该线程返回到线程池，以便它可以被另一个任务重用。线程池线程也用于您在其他章节中看到的异步操作，例如接收 web 服务响应、下载网页和接受套接字连接。

![images](img/square.jpg) **注意** 虽然线程池有一组准备好的工作线程，但如果大量异步任务同时进行，它可能会耗尽，在这种情况下，后面的任务会排队，直到一个线程空闲。这可以防止计算机被淹没（比如，数百个独立的线程），此时管理线程的开销会妨碍 CPU 执行其他工作。

您处理 `DoWork` 事件并开始您耗时的任务。但是，您需要注意不要访问共享数据（比如页面类中的字段）或用户界面对象。工作完成后，`BackgroundWorker` 触发 `RunWorkerCompleted` 事件来通知您的应用。此事件在 dispatcher 线程上触发，这允许您访问共享数据和用户界面，而不会引发任何问题。

当 `BackgroundWorker` 获取线程时，它会触发 `DoWork` 事件。您可以处理此事件来调用工作线程 `FindPrimes()` 方法。`DoWork` 事件提供了一个 `DoWorkEventArgs` 对象，它是检索和返回信息的关键要素。您通过 `DoWorkEventArgs.Argument` 参数属性检索输入对象，并通过设置 `DoWorkEventArgs.Result` 属性返回结果：

```csharp
private void backgroundWorker_DoWork(object sender, DoWorkEventArgs e)
{
    // Get the input values.
    FindPrimesInput input = (FindPrimesInput)e.Argument;

    // Start the search for primes and wait.
    // This is the time-consuming part, but it won't freeze the
    // user interface because it takes place on another thread.
    int[] primes = Worker.FindPrimes(input.From, input.To);

    // Return the result.
    e.Result = primes;
}
```

当该方法完成时，`BackgroundWorker` 在调度程序线程上激发 `RunWorkerCompleted` 事件。此时，您可以从 `RunWorkerCompletedEventArgs.Result` 属性中检索结果。然后，您可以放心地更新界面和访问页面级变量：

```csharp
private void backgroundWorker_RunWorkerCompleted(object sender,
  RunWorkerCompletedEventArgs e)
{
    if (e.Error != null)
    {
        // An error was thrown by the DoWork event handler.
        MessageBox.Show(e.Error.Message);
    }
    else
    {
        int[] primes = (int[])e.Result;
        foreach (int prime in primes)
        {
            lstPrimes.Items.Add(prime);
        }
    }

    cmdFind.IsEnabled = true;
    cmdCancel.IsEnabled = false;
    progressBar.Width = 0;
}
```

请注意，您不需要任何锁定代码，也不需要使用调度程序 `BeginInvoke()` 方法。`BackgroundWorker` 会为您处理这些问题。

#### 跟踪进度

`BackgroundWorker` 还提供了对跟踪进度的内置支持，这对于让客户端了解长期运行的任务已经完成了多少工作非常有用。

要添加对进度的支持，您需要首先将 `BackgroundWorker.WorkerReportsProgress` 属性设置为 `true`。实际上，提供和显示进度信息是一件分两步走的事情。首先，`DoWork` 事件处理代码需要调用 `BackgroundWorker.ReportProgress()` 方法，并提供估计的完成百分比（从 0% 到 100%）。您可以根据自己的喜好，尽可能少或尽可能频繁地这样做。每次调用 `ReportProgress()` 时，`BackgroundWorker` 都会触发 `ProgressChanged` 事件。您可以对此事件做出反应，读取新的进度百分比并更新用户界面。因为 `ProgressChanged` 事件是从用户界面线程中触发的，所以不需要使用 `Dispatcher.BeginInvoke()`。

`FindPrimes()` 方法使用如下代码以 1% 的增量报告进度：

```csharp
int iteration = list.Length / 100;
for (int i = 0; i < list.Length; i++)
{
    ...
    // Report progress only if there is a change of 1%.
    // Also, don't bother performing the calculation if there
    // isn't a BackgroundWorker or if it doesn't support
    // progress notifications.
```

if ((i % iteration == 0) && (backgroundWorker != null))
{
    if (backgroundWorker.WorkerReportsProgress)
    {
        backgroundWorker.ReportProgress(i / iteration);
    }
}
```

![images](img/square.jpg) **注意** 为了设置这个系统，worker 代码需要访问 `BackgroundWorker` 对象，这样它就可以调用 `ReportProgress()` 方法。在此示例中，`FindPrimesWorker` 类有一个接受对 `BackgroundWorker` 对象的引用的构造函数。如果提供的话，`FindPrimesWorker` 使用 `BackgroundWorker` 进行进度通知和取消。要查看完整的工人代码，请参考本章的可下载示例。

在设置了 `BackgroundWorker` 之后。属性，可以通过处理 `ProgressChanged` 事件来响应这些进度通知。但是，Silverlight 不包含进度条控件，因此您可以决定如何显示进度信息。您可以在 `TextBlock` 中显示进度百分比，但用常见的 Silverlight 元素构建一个基本的进度条相当容易。这里有一个使用了两个矩形(一个用于背景，一个用于进度条)和一个在中间显示百分比的文本块。所有这三个元素都放在网格的同一个单元格中，因此它们会重叠。

```xml
<Rectangle x:Name="progressBarBackground" Fill="AliceBlue" Stroke="SlateBlue"
 Grid.Row="4" Grid.ColumnSpan="2" Margin="5" Height="30" />
<Rectangle x:Name="progressBar" Width="0" HorizontalAlignment="Left"
 Grid.Row="4" Grid.ColumnSpan="2" Margin="5" Fill="SlateBlue" Height="30" />
<TextBlock x:Name="lblProgress" HorizontalAlignment="Center" Foreground="White"
 VerticalAlignment="Center" Grid.Row="4" Grid.ColumnSpan="2" />
```

为了确保即使用户调整浏览器窗口的大小，进度条看起来也是正确的，下面的代码对 `SizeChanged` 事件作出反应，并拉伸进度条以适合当前页面:

```csharp
private double maxWidth;
private void UserControl_SizeChanged(object sender, SizeChangedEventArgs e)
{
    maxWidth = progressBarBackground.ActualWidth;
}
```

现在，您只需要处理 `BackgroundWorker`。`ProgressChanged` 事件，调整进度条的大小，并显示当前进度百分比:

```csharp
private void backgroundWorker_ProgressChanged(object sender,
 ProgressChangedEventArgs e)
{
    progressBar.Width = (double)e.ProgressPercentage/100 * maxWidth;
    lblProgress.Text = ((double)e.ProgressPercentage/100).ToString("P0");
}
```

除了进度百分比之外，还可以传递信息。`ReportProgress()` 方法还提供了一个接受两个参数的重载版本。第一个参数是完成的百分比，第二个参数是您想要用来传递附加信息的任何自定义对象。在素数搜索示例中，您可能希望使用第二个参数来传递关于到目前为止已经搜索了多少个数字或者已经找到了多少个素数的信息。下面是如何更改 worker 代码，以便它返回最近发现的素数及其进度信息:

```csharp
backgroundWorker.ReportProgress(i / iteration, i);
```

然后，您可以在 `ProgressChanged` 事件处理程序中检查此数据，如果存在，则显示它:

```csharp
if (e.UserState != null)
   lblStatus.Text = "Found prime: " + e.UserState.ToString() + "...";
```

[图 16-2](#fig_16_2) 显示了任务进行过程中的进度表。

![images](img/9781430234791_Fig16-02.jpg)

**图 16-2。** 跟踪异步任务的进度

### 支持取消

用 `BackgroundWorker` 添加对取消长期运行任务的支持也很容易。第一步是设置 `BackgroundWorker`。`WorkerSupportsCancellation` 属性设置为 `true`。

要请求取消，您的代码需要调用 `BackgroundWorker`。`CancelAsync()` 方法。在此示例中，当用户单击 Cancel 按钮时请求取消:

```csharp
private void cmdCancel_Click(object sender, RoutedEventArgs e)
{
    backgroundWorker.CancelAsync();
}
```

调用 `CancelAsync()` 时不会自动发生任何事情。相反，执行任务的代码需要显式地检查取消请求，执行任何必要的清理，然后返回。下面是 `FindPrimes()` 方法中的代码，它在报告进度之前检查取消请求:

```csharp
for (int i = 0; i < list.Length; i++)
{
    ...
    if ((i % iteration) && (backgroundWorker != null))
    {
        if (backgroundWorker.CancellationPending)
        {
            // Return without doing any more work.
            return;
        }
        if (backgroundWorker.WorkerReportsProgress)
        {
            backgroundWorker.ReportProgress(i / iteration);
        }
    }
}
```

您的 `DoWork` 事件处理程序中的代码也需要显式设置 `DoWorkEventArgs`。属性设置为 `true` 以完成取消。然后，您可以从该方法返回，而无需尝试构建素数串:

```csharp
private void backgroundWorker_DoWork(object sender, DoWorkEventArgs e)
{
    FindPrimesInput input = (FindPrimesInput)e.Argument;
    int[] primes = Worker.FindPrimes(input.From, input.To,
      backgroundWorker);
    if (backgroundWorker.CancellationPending)
    {
        e.Cancel = true;
        return;
    }
    // Return the result.
    e.Result = primes;
}
```

即使取消操作，`RunWorkerCompleted` 事件仍会触发。此时，您可以检查任务是否被取消，并相应地进行处理:

```csharp
private void backgroundWorker_RunWorkerCompleted(object sender,
  RunWorkerCompletedEventArgs e)
{
    if (e.Cancelled)
    {
        MessageBox.Show("Search cancelled.");
    }
    else if (e.Error != null)
    {
        // An error was thrown by the DoWork event handler.
        MessageBox.Show(e.Error.Message);
    }
    else
    {
        int[] primes = (int[])e.Result;
        foreach (int prime in primes)
```

```markdown
{
    lstPrimes.Items.Add(prime);
}

cmdFind.IsEnabled = true;
cmdCancel.IsEnabled = false;
progressBar.Value = 0;
}
```

现在，`BackgroundWorker`组件允许您开始搜索和提前结束搜索。

### 最后一句话

在本章中，您看到了两种将多线程合并到 Silverlight 应用中的强大方法。当然，您可以编写多线程 Silverlight 应用并不意味着您应该这样做。在深入研究多线程编程的复杂性之前，有必要考虑一下微软架构师的建议。由于深度多线程代码固有的复杂性，特别是当与截然不同的操作系统和硬件结合时，微软的官方指导是谨慎使用多线程。当然，您应该使用它将工作转移到后台，避免长时间的延迟，并创建响应更快的应用。但是，如果可能的话，最好使用简单的`BackgroundWorker`组件，而不是低级别的`Thread`类。当您需要使用`Thread`类时，最好只使用一两个后台线程。将线程设置为处理不同的信息孤岛也是一个好主意，这样可以避免锁定的复杂性和同步问题。
```