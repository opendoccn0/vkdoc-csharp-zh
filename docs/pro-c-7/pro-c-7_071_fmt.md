# Visual Studio 生成的事件处理代码

此外，Visual Studio 在窗口的代码文件中生成了相应的 C# 事件处理程序。在这里，你可以添加任何在按钮被点击时必须执行的代码。为了快速测试，只需输入以下代码语句：

```csharp
private void Button_Click(object sender, RoutedEventArgs e)
{
    MessageBox.Show("You clicked the button!");
}
```

## 在 XAML 编辑器中处理事件

你也可以直接在 XAML 编辑器中处理事件。举例来说，将鼠标放在`<Window>`元素内，输入`MouseMove`事件，后跟等号。完成后，你会看到 Visual Studio 显示代码文件中任何兼容的处理程序（如果存在），以及`Create method`选项（见图 24-9）。

![A340876_8_En_24_Fig9_HTML.jpg](img/A340876_8_En_24_Fig9_HTML.jpg)

图 24-9. 使用 XAML 编辑器处理事件

让 IDE 创建`MouseMove`事件处理程序，输入以下代码，然后运行应用程序查看最终结果：

```csharp
private void MainWindow_MouseMove (object sender, MouseEventArgs e)
{
    this.Title = e.GetPosition(this).ToString();
}
```

> **注意**：第 28 章介绍了 MVVM 和 Command 模式，这是在企业应用程序中处理点击事件的更好方式。但如果你只需要一个简单的应用程序，使用直接事件处理程序处理点击事件是完全可接受的。

## 文档大纲窗口

当你处理任何基于 XAML 的项目时，你肯定会使用大量的标记来表示 UI。当你开始处理更复杂的 XAML 时，可视化标记以便快速选择要在 Visual Studio 设计器中编辑的项目会非常有用。

目前，你的标记相当简单，因为你只在初始的`<Grid>`中定义了几个控件。不过，请找到 IDE 中的文档大纲窗口，它默认位于 Visual Studio 的左侧（如果找不到，只需使用“视图 ➤ 其他窗口”菜单选项激活它）。现在，确保你的 XAML 设计器是 IDE 中的活动窗口（而不是 C# 代码文件），你会注意到文档大纲窗口显示了嵌套元素（见图 24-10）。

![A340876_8_En_24_Fig10_HTML.jpg](img/A340876_8_En_24_Fig10_HTML.jpg)

图 24-10. 通过文档大纲窗口可视化 XAML

此工具还提供了一种在设计器上临时隐藏给定项目（或项目集）的方法，以及锁定项目以防止进一步编辑的方法。在下一章中，你将看到文档大纲窗口还提供了许多其他功能，用于将选定的项目分组到新的布局管理器中（以及其他功能）。

## 启用或禁用 XAML 调试器

当你运行应用程序时，你会看到`MainWindow`出现在屏幕上。你还会看到交互式调试器，如图 24-11 所示。

![A340876_8_En_24_Fig11_HTML.jpg](img/A340876_8_En_24_Fig11_HTML.jpg)

图 24-11. XAML UI 调试

如果你想关闭此功能，可以在“工具 ➤ 选项 ➤ 调试 ➤ 常规”下找到 XAML 调试的条目。取消选中这些框以防止调试器窗口覆盖你的窗口。图 24-12 显示了这些条目。

![A340876_8_En_24_Fig12_HTML.jpg](img/A340876_8_En_24_Fig12_HTML.jpg)

图 24-12. XAML UI 调试

## 检查 App.xaml 文件

项目如何知道要启动哪个窗口？更令人好奇的是，如果你检查应用程序中的代码文件，你还会发现任何地方都没有`Main()`方法。你在本书中已经了解到，应用程序必须有一个入口点，那么 .NET 如何知道如何启动你的应用程序？幸运的是，这两个底层细节都由 Visual Studio 模板和 WPF 框架为你处理。

为了解决启动哪个窗口的谜题，`App.xaml`文件通过标记定义了一个应用程序类。除了命名空间定义之外，它还定义了应用程序属性，例如`StartupUri`、应用程序范围的资源（在第 27 章中介绍）以及应用程序事件（如`Startup`和`Exit`）的特定处理程序。`StartupUri`指示启动时要加载哪个窗口。打开`App.xaml`文件并检查标记，如下所示：

使用 XAML 设计器和 Visual Studio 代码补全，为`Startup`和`Exit`事件添加处理程序。更新后的 XAML 应如下所示（注意粗体部分的变化）：

如果你查看`App.xaml.cs`文件，它应如下所示：

```csharp
public partial class App : Application
{
    private void App_OnStartup(object sender, StartupEventArgs e)
    {
    }
    private void App_OnExit(object sender, ExitEventArgs e)
    {
    }
}
```

请注意，该类被标记为`partial`。事实上，XAML 文件的所有代码隐藏窗口都被标记为`partial`。这是解决`Main()`方法所在位置之谜的关键。但首先，你需要检查`msbuild.exe`处理 XAML 文件时会发生什么。

## 将窗口 XAML 标记映射到 C# 代码

当`msbuild.exe`处理你的`*.csproj`文件时，它会为项目中的每个 XAML 文件生成三个文件，格式为`*.g.cs`（其中`g`表示自动生成）、`*.g.i.cs`（其中`i`表示 IntelliSense）和`*.baml`（二进制应用程序标记语言）。这些文件保存在`\obj\Debug`目录中（可以通过单击“显示所有文件”按钮在解决方案资源管理器中查看）。你可能需要单击解决方案资源管理器中的“刷新”按钮才能看到它们，因为它们不是实际项目的一部分，而是构建产物。

为了最好地理解这个过程，为控件提供名称会很有帮助。继续为`Button`和`Calendar`控件提供名称，如下所示：

```csharp
// 为简洁起见省略
```

现在重新构建你的解决方案（或项目）并刷新解决方案资源管理器中的文件。如果你在文本编辑器中打开`MainWindow.g.cs`文件，你会发现一个名为`MainWindow`的类，它扩展了`Window`基类。这个类的名称直接来自`<Window>`开始标签中的`x:Class`属性。

这个类定义了一个`bool`类型的私有成员变量（名为`_contentLoaded`），该变量在 XAML 标记中没有直接体现。此数据成员用于确定（并确保）窗口的内容只被分配一次。这个类还包含一个`System.Windows.Controls.Button`类型的成员变量，名为`ClickMe`。控件的名称基于`<Button>`声明中`x:Name`（或简写形式`Name`）属性的值。你没有看到的是`Calendar`控件的变量。这是因为`msbuild.exe`会为 XAML 中每个在代码隐藏中有相关代码的命名控件创建一个变量。如果没有代码，就不需要变量。更令人困惑的是，如果你没有命名`Button`控件，它也不会有变量。这是 WPF 魔法的一部分，并与`IComponentConnector`接口实现相关联。

编译器生成的类还显式实现了在`System.Windows.Markup`命名空间中定义的 WPF `IComponentConnector`接口。该接口定义了一个名为`Connect()`的单一方法，该方法已被实现为准备标记中定义的每个控件，并按照原始`MainWindow.xaml`文件中指定的方式设置事件逻辑。你可以看到为`ClickMe`点击事件设置的处理程序。在方法完成之前，`_contentLoaded`成员变量被设置为`true`。以下是该方法的要点：

```csharp
void System.Windows.Markup.IComponentConnector.Connect(int connectionId, object target)
{
    switch (connectionId)
    {
        case 1:
            this.ClickMe = ((System.Windows.Controls.Button)(target));
#line 11 "..\..\MainWindow.xaml"
            this.ClickMe.Click += new System.Windows.RoutedEventHandler(this.Button_Click);
#line default
#line hidden
            return;
    }
    this._contentLoaded = true;
}
```

为了展示未命名控件在代码中的效果，请为日历控件的 `SelectedDatesChanged` 事件添加一个事件处理程序。重新生成应用程序，刷新文件，并重新加载 `MainWindow.g.cs` 文件。在 `Connect()` 方法中，你现在会看到以下代码块：

```markdown
## BAML 的作用

正如你可能从名称中猜到的那样，二进制应用程序标记语言（`BAML`）是原始 `XAML` 数据的一种紧凑的二进制表示形式。这个 `*.baml` 文件通过生成的 `*.g.resources` 文件作为资源嵌入到编译后的程序集中。这个 `BAML` 资源包含了建立 `UI` 控件外观所需的所有数据（例如 `Height` 和 `Width` 属性）。

这里需要理解的关键点是，`WPF` 应用程序在其内部包含了标记的二进制表示形式（即 `BAML`）。在运行时，这个 `BAML` 会从资源容器中被提取出来，用于确保所有窗口和控件都被初始化为正确的外观。

另外，请记住，这些二进制资源的名称与你编写的独立 `*.xaml` 文件的名称相同。然而，这绝不意味着你必须将松散的 `*.xaml` 文件与编译后的 `WPF` 程序一起分发。除非你构建的 `WPF` 应用程序需要在运行时动态加载和解析 `*.xaml` 文件，否则你永远不需要分发原始的标记文件。

## 解开 `Main()` 的神秘面纱

现在你已经了解了 `MSBuild` 过程的工作原理，请打开 `App.g.cs` 文件。在这里，你会找到自动生成的 `Main()` 方法，它负责初始化并运行你的应用程序对象。

```csharp
public static void Main() {
    WpfTesterApp.App app = new WpfTesterApp.App();
    app.InitializeComponent();
    app.Run();
}
```

`InitializeComponent()` 方法配置应用程序属性，包括 `StartupUri` 以及 `Startup` 和 `Exit` 事件的事件处理程序。

```csharp
public void InitializeComponent() {
    #line 5 "..\..\App.xaml"
    this.Startup += new System.Windows.StartupEventHandler(this.App_OnStartup);
    #line default
    #line hidden
    #line 5 "..\..\App.xaml"
    this.Exit += new System.Windows.ExitEventHandler(this.App_OnExit);
    #line default
    #line hidden
    #line 5 "..\..\App.xaml"
    this.StartupUri = new System.Uri("MainWindow.xaml", System.UriKind.Relative);
    #line default
    #line hidden
}
```

## 与应用程序级数据进行交互

回想一下，`Application` 类定义了一个名为 `Properties` 的属性，它允许你通过类型索引器定义一组名称-值对。由于该索引器被定义为对 `System.Object` 类型进行操作，因此你可以在该集合中存储任何类型的项（包括你的自定义类），以便稍后使用友好的名称进行检索。使用这种方法，可以轻松地在 `WPF` 应用程序的所有窗口之间共享数据。

为了说明这一点，你将更新当前的 `Startup` 事件处理程序，以检查传入的命令行参数中是否包含名为 `/GODMODE` 的值（这是许多 `PC` 视频游戏中常见的作弊码）。如果找到此标记，你将在同名的属性集合中建立一个设置为 `true` 的 `bool` 值（否则，将该值设置为 `false`）。

这听起来很简单，但你将如何把传入的命令行参数（通常从 `Main()` 方法获取）传递给你的 `Startup` 事件处理程序呢？一种方法是调用静态的 `Environment.GetCommandLineArgs()` 方法。然而，这些相同的参数会自动添加到传入的 `StartupEventArgs` 参数中，并可以通过 `Args` 属性访问。话虽如此，以下是对当前代码库的第一次更新：

```csharp
private void App_OnStartup(object sender, StartupEventArgs e)
{
    Application.Current.Properties["GodMode"] = false;
    // 检查传入的命令行参数，看是否指定了 /GODMODE 标志。
    foreach (string arg in e.Args)
    {
        if (arg.Equals("/godmode",StringComparison.OrdinalIgnoreCase))
        {
            Application.Current.Properties["GodMode"] = true;
            break;
        }
    }
}
```

应用程序范围内的数据可以从 `WPF` 应用程序中的任何位置访问。你只需要获取全局应用程序对象的访问点（通过 `Application.Current`）并检查该集合即可。例如，你可以像这样更新 `Button` 的 `Click` 事件处理程序：

```csharp
private void Button_Click(object sender, RoutedEventArgs e)
{
    // 用户是否启用了 /godmode？
    if ((bool)Application.Current.Properties["GodMode"])
    {
        MessageBox.Show("作弊者！");
    }
}
```

这样，如果你在项目属性的“调试”选项卡中输入 `/godmode` 命令行参数，然后运行程序，你将会受到谴责，并且程序会退出。你也可以通过输入以下命令从命令行运行程序（打开命令提示符并导航到 `bin/debug` 目录）：

```
WpfAppAllCode.exe /godmode
```

当终止应用程序时，你会看到显示这个带有谴责意味的消息框。

> **注意：** 请记住，你可以在 `Visual Studio` 中提供命令行参数。只需在解决方案资源管理器中双击“属性”图标，在生成的编辑器中单击“调试”选项卡，然后在“命令行参数”编辑器中输入 `/godmode` 即可。

## 处理窗口对象的关闭

最终用户可以通过多种内置的系统级技术（例如，单击窗口框架上的 `X` 关闭按钮）来关闭窗口，或者通过间接调用 `Close()` 方法来响应用户交互元素（例如，文件 ➤ 退出）。无论哪种情况，`WPF` 都提供了两个事件，你可以拦截它们以确定用户是否真的准备好关闭窗口并将其从内存中移除。第一个触发的事件是 `Closing`，它与 `CancelEventHandler` 委托配合使用。

该委托期望目标方法将 `System.ComponentModel.CancelEventArgs` 作为第二个参数。`CancelEventArgs` 提供了 `Cancel` 属性，当该属性设置为 `true` 时，将阻止窗口实际关闭（当你询问用户是否真的想关闭窗口，或者他是否想先保存工作时，这非常方便）。

如果用户确实想要关闭窗口，可以将 `CancelEventArgs.Cancel` 设置为 `false`（这是默认设置）。这将导致触发 `Closed` 事件（该事件与 `System.EventHandler` 委托配合使用），此时窗口即将被永久关闭。
```

更新`MainWindow`类以处理这两个事件，在当前构造函数中添加以下代码语句，如下所示：

```csharp
public MainWindow()
{
    InitializeComponent();
    this.Closed += MainWindow_OnClosed;
    this.Closing += MainWindow_Closing;
}
```

现在，按如下方式实现相应的事件处理程序：

```csharp
private void MainWindow_Closing(object sender, System.ComponentModel.CancelEventArgs e)
{
    // See if the user really wants to shut down this window.
    string msg = "Do you want to close without saving?";
    MessageBoxResult result = MessageBox.Show(msg,
        "My App", MessageBoxButton.YesNo, MessageBoxImage.Warning);
    if (result == MessageBoxResult.No)
    {
        // If user doesn't want to close, cancel closure.
        e.Cancel = true;
    }
}

private void MainWindow_Closed(object sender, EventArgs e)
{
    MessageBox.Show("See ya!");
}
```

现在，运行程序并尝试关闭窗口，可以通过单击窗口右上角的 X 图标或单击按钮控件。您应该会看到确认对话框，询问您是否真的要离开。如果回答“是”，您将看到告别消息。单击“否”按钮将保持窗口在内存中。

## 拦截鼠标事件

WPF API 提供了许多事件，您可以捕获这些事件来与鼠标交互。具体来说，`UIElement`基类定义了许多以鼠标为中心的事件，例如`MouseMove`、`MouseUp`、`MouseDown`、`MouseEnter`、`MouseLeave`等。

例如，考虑处理`MouseMove`事件。此事件与`System.Windows.Input.MouseEventHandler`委托配合使用，该委托期望其目标将`System.Windows.Input.MouseEventArgs`类型作为第二个参数。使用`MouseEventArgs`，您可以提取鼠标的 (x, y) 位置和其他相关详细信息。请考虑以下部分定义：

```csharp
public class MouseEventArgs : InputEventArgs
{
    ...
    public Point GetPosition(IInputElement relativeTo);
    public MouseButtonState LeftButton { get; }
    public MouseButtonState MiddleButton { get; }
    public MouseDevice MouseDevice { get; }
    public MouseButtonState RightButton { get; }
    public StylusDevice StylusDevice { get; }
    public MouseButtonState XButton1 { get; }
    public MouseButtonState XButton2 { get; }
}
```

注意

`XButton1`和`XButton2`属性允许您与“扩展鼠标按钮”（例如某些鼠标控件上的“下一页”和“上一页”按钮）进行交互。这些按钮通常用于与浏览器的历史记录列表交互，以在访问过的页面之间导航。

`GetPosition()`方法允许您获取相对于窗口上 UI 元素的 (x, y) 值。如果您有兴趣捕获相对于活动窗口的位置，只需传入`this`。在`MainWindow`类的构造函数中处理`MouseMove`事件，如下所示：

```csharp
public MainWindow(string windowTitle, int height, int width)
{
    ...
    this.MouseMove += MainWindow_MouseMove;
}
```

这是一个用于`MouseMove`的事件处理程序，它将在窗口的标题区域显示鼠标的位置（请注意，您通过`ToString()`将返回的`Point`类型转换为文本值）：

```csharp
private void MainWindow_MouseMove(object sender,
    System.Windows.Input.MouseEventArgs e)
{
    // Set the title of the window to the current (x,y) of the mouse.
    this.Title = e.GetPosition(this).ToString();
}
```

## 拦截键盘事件

处理焦点窗口的键盘输入也很简单。`UIElement`定义了许多事件，您可以捕获这些事件来拦截活动元素上的键盘按键（例如`KeyUp`、`KeyDown`）。`KeyUp`和`KeyDown`事件都与`System.Windows.Input.KeyEventHandler`委托配合使用，该委托期望目标的第二个事件处理程序类型为`KeyEventArgs`，它定义了几个感兴趣的公共属性，如下所示：

```csharp
public class KeyEventArgs : KeyboardEventArgs
{
    ...
    public bool IsDown { get; }
    public bool IsRepeat { get; }
    public bool IsToggled { get; }
    public bool IsUp { get; }
    public Key Key { get; }
    public KeyStates KeyStates { get; }
    public Key SystemKey { get; }
}
```

为了说明在`MainWindow`的构造函数中处理`KeyDown`事件（就像您对之前的事件所做的那样），请实现以下事件处理程序，该处理程序使用当前按下的键更改按钮的内容：

```csharp
private void MainWindow_KeyDown(object sender, System.Windows.Input.KeyEventArgs e)
{
    // Display key press on the button.
    ClickMe.Content = e.Key.ToString();
}
```

在本章的这个阶段，WPF 可能看起来只不过是一个提供（或多或少）与 Windows Forms、MFC 或 VB6 相同服务的另一个 GUI 框架。如果事实确实如此，您可能会质疑是否需要另一个 UI 工具包。要真正了解 WPF 的独特之处，您需要理解基于 XML 的语法 XAML。

### 源代码

您可以在`Chapter 24`子目录中找到`WpfTesterApp`项目。

## 探索 WPF 文档

为了结束本章，我想指出 .NET 4.7 Framework SDK 文档提供了一个专门讨论 WPF 主题的完整部分。当您探索此 API 并阅读剩余的 WPF 相关章节时，如果您尽早并经常查阅帮助系统，您将受益匪浅。在这里，您将找到大量 XAML 示例以及关于各种主题的详细教程，范围从 3D 图形编程到复杂的数据绑定操作。

您可以通过 Docs ➤ .NET ➤ .NET Framework ➤ Windows Presentation Foundation 菜单访问 WPF 文档；它位于[`https://docs.microsoft.com/en-us/dotnet/framework/wpf/index`](https://docs.microsoft.com/en-us/dotnet/framework/wpf/index)。

### 总结

Windows Presentation Foundation (WPF) 是随 .NET 3.0 版本引入的用户界面工具包。WPF 的主要目标是将许多以前不相关的桌面技术（2D 图形、3D 图形、窗口和控件开发等）集成并统一到一个统一的编程模型中。除此之外，WPF 程序通常使用 XAML，它允许您通过标记声明 WPF 元素的外观和感觉。

回想一下，XAML 允许您使用声明性语法描述 .NET 对象的树。在本章对 XAML 的研究中，您接触到了几种新的语法，包括属性元素语法和附加属性，以及类型转换器和 XAML 标记扩展的作用。

XAML 是任何生产级 WPF 应用程序的关键方面。本章的最后一个示例让您有机会构建一个 WPF 应用程序，该应用程序展示了本章讨论的许多概念。接下来的章节将更深入地探讨这些概念，并介绍更多内容。

25. WPF 控件、布局、事件和数据绑定