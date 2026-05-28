# 使用 Visual Studio Code 和 Visual Studio 构建 WPF 应用

使用 Visual Studio Code 时，Visual Studio Code 没有任何用于构建 WPF 应用程序的设计器支持。而 Visual Studio 凭借其丰富的 XAML 支持，在构建 WPF 应用程序时是更高效的 IDE。

## 第 25 章 ■ 介绍 Windows Presentation Foundation 和 XAML

> **注意** 这里，我将指出使用 Visual Studio 构建 WPF 应用程序的一些关键特性。后续章节将在必要时说明 IDE 的其他方面。

## WPF 项目模板

Visual Studio 的“新建项目”对话框定义了一组 WPF 项目模板，包括 `WPF Application`、`WPF Class Library`、`WPF Custom Control Library` 和 `WPF User Control Library`。创建一个名为 `WpfTesterApp` 的新 WPF 应用程序项目。

> **注意** 从 Visual Studio 的“添加新项目”屏幕选择 WPF 项目时，请确保选择标题中不包含“(.NET Framework)”的 WPF 项目模板。如果选择了标题中包含“(.NET Framework)”的模板，您将使用 .NET Framework 4.x 构建应用程序。

检查项目文件，可以看到 SDK 设置为 `Microsoft.NET.Sdk`。`TargetFramework` 值设置为 `net6.0-windows`，该项目将构建一个使用 WPF 的可执行文件：

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net6.0-windows</TargetFramework>
    <UseWPF>true</UseWPF>
    <Nullable>disable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
</Project>
```

在撰写本文时，WPF 模板没有为隐式 using 语句或可为空引用类型设置标志。更新项目文件以启用隐式 using 语句并禁用可为空引用类型：

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net6.0-windows</TargetFramework>
    <UseWPF>true</UseWPF>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>disable</Nullable>
  </PropertyGroup>
</Project>
```

除了项目文件之外，该模板还提供了一个初始的 `Window` 和派生自 `Application` 的类，每个类都使用 XAML 和 C# 代码文件表示。

## 工具箱和 XAML 设计器/编辑器

Visual Studio 提供了一个工具箱（可以通过“视图”菜单打开），其中包含大量 WPF 控件。面板顶部包含最常用的控件，底部包含所有控件（见图 25-4）。

**图 25-4.** 工具箱包含可以放置在设计器表面上的 WPF 控件

使用标准的拖放操作，您可以将任何这些控件放置在窗口的设计器表面上，或者将控件拖放到设计器底部的 XAML 标记编辑器中。当您这样做时，初始 XAML 将为您自动生成。使用鼠标将 `Button` 控件和 `Calendar` 控件拖放到设计器表面上。完成后，请注意如何重新定位和调整控件大小（并务必检查根据您的编辑生成的 XAML）。

除了通过鼠标和工具箱构建 UI 之外，您还可以使用集成的 XAML 编辑器手动输入标记。如图 25-5 所示，您会获得 IntelliSense 支持，这有助于简化标记的编写。例如，尝试将 `Margin` 属性添加到 `<Calendar>` 元素。

**图 25-5.** WPF 窗口设计器

花一些时间直接在 XAML 编辑器中添加一些属性值。请务必花时间熟悉 WPF 设计器的这一方面。

## 使用属性窗口设置属性

将一些控件放置到设计器上（或在编辑器中手动定义它们）后，您可以使用“属性”窗口为所选控件设置属性值，以及为所选控件连接事件处理程序。作为一个简单测试，在设计器上选择您的 `Button` 控件。现在，使用“属性”窗口通过集成的画笔编辑器更改 `Button` 的 `Background` 颜色（见图 25-6；您将在第 27 章学习 WPF 图形时了解更多关于画笔编辑器的信息）。

**图 25-6.** 属性窗口可用于配置 WPF 控件的 UI

> **注意** 属性窗口顶部提供了一个搜索文本区域。输入您要设置的属性名称，以快速找到相关项。

完成画笔编辑器的调整后，查看生成的标记。它可能看起来像这样：

```xml
<Button Content="Button" HorizontalAlignment="Left" Margin="10,10,0,0"
        VerticalAlignment="Top" Width="75">
  <Button.Background>
    <LinearGradientBrush EndPoint="0.5,1" StartPoint="0.5,0">
      <GradientStop Color="Black" Offset="0"/>
      <GradientStop Color="#FFE90E0E" Offset="1"/>
      <GradientStop Color="#FF1F4CE3"/>
    </LinearGradientBrush>
  </Button.Background>
</Button>
```

## 使用属性窗口处理事件

如果您想处理给定控件的事件，也可以使用“属性”窗口，但这次需要单击属性窗口右上角的“事件”按钮（寻找闪电图标）。确保在设计器上选择了按钮，并找到 `Click` 事件。找到后，直接双击 `Click` 事件条目。这将导致 Visual Studio 自动构建一个事件处理程序，其形式如下：

`NameOfControl_NameOfEvent`

由于您没有重命名按钮，属性窗口显示它生成了一个名为 `Button_Click` 的事件处理程序（见图 25-7）。

**图 25-7.** 使用属性窗口处理事件

同时，Visual Studio 在窗口的代码文件中生成了相应的 C# 事件处理程序。在这里，您可以添加任何需要在按钮被点击时执行的代码。作为一个快速测试，只需输入以下代码语句：

```csharp
private void Button_Click(object sender, RoutedEventArgs e)
{
    MessageBox.Show("You clicked the button!");
}
```

## 在 XAML 编辑器中处理事件

您也可以直接在 XAML 编辑器中处理事件。例如，将鼠标放在 `<Window>` 元素内，输入 `MouseMove` 事件，后跟等号。完成后，您会看到 Visual Studio 显示代码文件中任何兼容的处理程序（如果存在），以及创建新事件处理程序的选项（见图 25-8）。

**图 25-8.** 使用 XAML 编辑器处理事件

让 IDE 创建 `MouseMove` 事件处理程序，输入以下代码，然后运行应用程序以查看结果：

```csharp
private void MainWindow_MouseMove(object sender, MouseEventArgs e)
{
    this.Title = e.GetPosition(this).ToString();
}
```

> **注意** 第 29 章介绍了 MVVM 和命令模式，这是在企业应用程序中处理点击事件的更好方法。但如果您只需要一个简单的应用程序，使用直接事件处理程序处理点击事件是完全可接受的。

## 文档大纲窗口

当你使用任何基于 XAML 的项目时，你一定会使用大量的标记来表示你的用户界面。当你开始处理更复杂的 XAML 时，将标记可视化以便在 Visual Studio 设计器中快速选择要编辑的项会非常有用。

目前，你的标记还比较简单，因为你只在初始的 `<Grid>` 中定义了几个控件。不过，请在你的 IDE 中找到 `文档大纲` 窗口，它默认位于 Visual Studio 的左侧（如果找不到，只需使用 `视图 ➤ 其他窗口` 菜单选项激活它即可）。

现在，确保你的 XAML 设计器是 IDE 中的活动窗口（而不是 C# 代码文件），你会注意到 `文档大纲` 窗口显示了嵌套的元素（见图 25-9）。

**图 25-9.** 通过文档大纲窗口可视化你的 XAML*

此工具还提供了一种在设计器上临时隐藏给定项（或一组项）的方法，以及锁定项以防止进行额外编辑的方法。在下一章中，你将看到 `文档大纲` 窗口还提供了许多其他功能，例如将选定的项分组到新的布局管理器中（以及其他功能）。

## 启用或禁用 XAML 调试器

当你运行应用程序时，你会在屏幕上看到 `MainWindow`。你还会看到交互式调试器，如图 25-10（最小化）和图 25-11（展开）所示。

![](img/index-1167_1.png)

![](img/index-1167_2.png)

**图 25-10.** XAML UI 调试器（最小化）*

**图 25-11.** XAML UI 调试器*

如果你想关闭它，可以在 `工具 ➤ 选项 ➤ 调试 ➤ XAML 热重载` 下找到 XAML 调试的条目。取消选中顶部的复选框，以防止调试器窗口覆盖你的窗口。图 25-12 显示了这些条目。

![](img/index-1168_1.png)

**图 25-12.** 启用/禁用 XAML UI 调试*

## 检查 App.xaml 文件

项目是如何知道要启动哪个窗口的？更有趣的是，如果你检查应用程序中的代码文件，你还会发现任何地方都没有 `Main()` 方法。你在本书中已经学到，应用程序必须有一个入口点，那么 .NET 是如何知道如何启动你的应用程序的呢？幸运的是，这两个底层细节都由 Visual Studio 模板和 WPF 框架为你处理好了。

为了解决启动哪个窗口的谜题，`App.xaml` 文件通过标记定义了一个应用程序类。除了命名空间定义之外，它还定义了应用程序属性，例如 `StartupUri`、应用程序范围的资源（在第 [28 章中介绍），以及](https://doi.org/10.1007/978-1-4842-7869-7_28)应用程序事件（如 `Startup` 和 `Exit`）的特定处理程序。`StartupUri` 指示启动时要加载哪个窗口。打开 `App.xaml` 文件并检查标记，如下所示：

```
<Application x:Class="WpfTesterApp.App"
    StartupUri="MainWindow.xaml" >
    <Application.Resources>
    </Application.Resources>
</Application>
```

使用 XAML 设计器和 Visual Studio 代码补全功能，为 `Startup` 和 `Exit` 事件添加处理程序。你更新后的 XAML 应该如下所示（注意粗体部分的变化）：

```
<Application x:Class="WpfTesterApp.App"
    StartupUri="MainWindow.xaml" Startup="App_OnStartup" Exit="App_OnExit" >
    <Application.Resources>
    </Application.Resources>
</Application>
```

如果你查看 `App.xaml.cs` 文件，它应该如下所示：

```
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

请注意，该类被标记为 `partial`。事实上，所有 XAML 文件的代码隐藏窗口都被标记为 `partial`。这是解开 `Main()` 方法所在位置之谜的关键。但首先，你需要了解 `msbuild.exe` 在处理 XAML 文件时发生了什么。

## 将窗口 XAML 标记映射到 C# 代码

当 `msbuild.exe` 处理你的 `*.csproj` 文件时，它会为项目中的每个 XAML 文件生成三个文件，其形式为 `*.g.cs`（其中 `g` 表示自动*生成*）、`*.g.i.cs`（其中 `i` 表示 IntelliSense）以及 `*.baml`（二进制应用程序标记语言）。这些文件保存在 `\obj\Debug` 目录中（可以通过在解决方案资源管理器中单击“显示所有文件”按钮来查看）。你可能需要在解决方案资源管理器中单击“刷新”按钮才能看到它们，因为它们不是实际项目的一部分，而是生成产物。

为了更清晰地理解这个过程，为你的控件命名会很有帮助。继续为 `Button` 和 `Calendar` 控件命名，如下所示：

```xml
<Button Name="ClickMe" Content="Button" HorizontalAlignment="Left" Margin="10,10,0,0"
VerticalAlignment="Top" Width="75" Click="Button_Click">
//omitted for brevity
</Button>
<Calendar Name="MyCalendar" HorizontalAlignment="Left" Margin="10,41,0,0"
VerticalAlignment="Top"/>
```

现在重新生成你的解决方案（或项目），并在解决方案资源管理器中刷新文件。如果你在文本编辑器中打开 `MainWindow.g.cs` 文件，你会发现一个名为 `MainWindow` 的类，它继承自 `Window` 基类。这个类的名称直接来源于 `<Window>` 开始标签中的 `x:Class` 属性。

该类定义了一个 `bool` 类型的私有成员变量（名为 `_contentLoaded`），这在 XAML 标记中并未直接体现。此数据成员用于确定（并确保）窗口的内容只被赋值一次。该类还包含一个 `System.Windows.Controls.Button` 类型的成员变量，名为 `ClickMe`。控件的名称基于 `<Button>` 开始声明中的 `x:Name`（或其简写形式 `Name`）属性值。你并没有看到 `Calendar` 控件的变量。这是因为 `msbuild.exe` 只为 XAML 中每个*已命名*且其代码隐藏中有相关代码的控件创建变量。如果没有相关代码，则不需要变量。更令人困惑的是，如果你没有命名 `Button` 控件，那么它也不会有变量。这是 WPF 魔力的一部分，并且与 `IComponentConnector` 接口的实现有关。

编译器生成的类还显式实现了定义在 `System.Windows.Markup` 命名空间中的 WPF `IComponentConnector` 接口。该接口定义了一个名为 `Connect()` 的单一方法，该方法已被实现，用于准备标记中定义的每个控件，并按照原始 `MainWindow.xaml` 文件中的指定来连接事件逻辑。你可以看到为 `ClickMe` 的 `click` 事件设置处理程序的过程。在该方法完成之前，`_contentLoaded` 成员变量被设置为 `true`。以下是该方法的要点：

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

为了展示未命名控件与代码结合的效果，为日历控件的 `SelectedDatesChanged` 事件添加一个事件处理程序。重新生成应用程序，刷新文件，并重新加载 `MainWindow.g.cs` 文件。在 `Connect()` 方法中，你现在会看到以下代码块：

```markdown
# WPF 应用程序的编译与运行机制

```csharp
#line 20 "..\..\MainWindow.xaml"
this.MyCalendar.SelectedDatesChanged += new
System.EventHandler<System.Windows.Controls.SelectionChangedEventArgs>(
this.MyCalendar_OnSelectedDatesChanged);
```

这告诉框架，XAML 文件第 20 行的控件具有 `SelectedDatesChanged` 事件处理程序。

如上代码所示，分配了事件处理程序（`event handler`）。

最后，`MainWindow` 类定义并实现了一个名为 `InitializeComponent()` 的方法。你可能会认为该方法包含通过设置各种属性（`Height`、`Width`、`Content` 等）来配置每个控件外观的代码。然而，事实并非如此！那么控件是如何获得正确的 UI 的呢？`InitializeComponent()` 的逻辑会解析一个嵌入式程序集资源的位置，该资源与原始的 `*.xaml` 文件同名，如下所示：

```csharp
public void InitializeComponent() {

    if (_contentLoaded) {

        return;

    }

    _contentLoaded = true;

    System.Uri resourceLocater = new System.Uri("/WpfTesterApp;component/mainwindow.xaml",

        System.UriKind.Relative);

    #line 1 "..\..\MainWindow.xaml"

    System.Windows.Application.LoadComponent(this, resourceLocater);

    #line default

    #line hidden

}
```

此时，问题就变成了：“这个嵌入式资源到底是什么？”

## BAML 的作用

正如你可能从名称中猜到的那样，二进制应用程序标记语言（BAML）是原始 XAML 数据的一种紧凑的二进制表示形式。这个 `*.baml` 文件作为资源（通过生成的 `*.g.resources` 文件）嵌入到编译后的程序集中。该 BAML 资源包含了建立 UI 控件外观所需的所有数据（同样，例如 `Height` 和 `Width` 属性）。

这里需要理解的重点是，WPF 应用程序在其内部包含了标记的二进制表示形式（即 BAML）。在运行时，这个 BAML 会从资源容器中被提取出来，用于确保所有窗口和控件都被初始化为正确的外观。

另外，请记住，这些二进制资源的名称与你编写的独立 `*.xaml` 文件的名称*完全相同*。然而，这绝不意味着你必须将松散的 `*.xaml` 文件与编译后的 WPF 程序一起分发。除非你构建的 WPF 应用程序会在运行时动态加载和解析 `*.xaml` 文件，否则你永远不需要分发原始的标记文件。

## 解开 Main() 的谜团

现在你已经了解了 MSBuild 过程的工作原理，请打开 `App.g.cs` 文件。在这里，你会找到自动生成的 `Main()` 方法，它负责初始化并运行你的应用程序对象。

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

回想一下，`Application` 类定义了一个名为 `Properties` 的属性，它允许你通过类型索引器定义一个名称-值对集合。由于该索引器被定义为操作 `System.Object` 类型，因此你可以在该集合中存储任何类型的项（包括你的自定义类），以便稍后使用友好的名称进行检索。使用这种方法，可以轻松地在 WPF 应用程序的所有窗口之间共享数据。

为了说明这一点，你将更新当前的 `Startup` 事件处理程序，以检查传入的命令行参数中是否包含名为 `/GODMODE` 的值（这是许多 PC 电子游戏中常见的作弊码）。如果找到此标记，你将在属性集合中建立一个设置为 `true` 的 `bool` 值（否则，将该值设置为 `false`）。

这听起来很简单，但如何将传入的命令行参数（通常从 `Main()` 方法获取）传递到你的 `Startup` 事件处理程序？一种方法是调用静态的 `Environment.GetCommandLineArgs()` 方法。然而，这些相同的参数会自动添加到传入的 `StartupEventArgs` 参数中，并可通过 `Args` 属性访问。以下是对当前代码库的第一次更新：

```csharp
private void App_OnStartup(object sender, StartupEventArgs e)
{
    Application.Current.Properties["GodMode"] = false;

    // 检查传入的命令行参数，看看是否
    // 指定了 /GODMODE 标志。
    foreach (string arg in e.Args)
    {
        if (arg.Equals("/godmode", StringComparison.OrdinalIgnoreCase))
        {
            Application.Current.Properties["GodMode"] = true;
            break;
        }
    }
}
```

应用程序范围内的数据可以从 WPF 应用程序中的任何位置访问。你只需要获取全局应用程序对象的访问点（通过 `Application.Current`）并检查该集合。例如，你可以像这样更新 `Button` 的 `Click` 事件处理程序：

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

这样，如果你在项目属性的“调试”选项卡中输入 `/godmode` 命令行参数，然后运行程序，你将会受到谴责，并且程序将退出。你也可以通过输入以下命令从命令行运行程序（打开命令提示符并导航到 `bin/debug` 目录）：

```
WpfAppAllCode.exe /godmode
```

你将在终止应用程序时看到显示那个令人羞愧的消息框。

**注意：** 请记住，你可以在 Visual Studio 中提供命令行参数。只需在解决方案资源管理器中双击属性图标，在生成的编辑器中单击“调试”选项卡，然后在“命令行参数”编辑器中输入 `/godmode`。

## 处理窗口对象的关闭

最终用户可以通过多种内置的系统级技术（例如，单击窗口框架上的 X 关闭按钮）或间接调用 `Close()` 方法来响应某些用户交互元素（例如，文件 ➤ 退出）来关闭窗口。无论哪种情况，WPF 都提供了两个你可以拦截的事件，以确定用户是否*真正*准备好关闭窗口并将其从内存中移除。第一个触发的事件是 `Closing`，它与 `CancelEventHandler` 委托协同工作。
```

# WPF 事件处理

该委托期望目标方法将 `System.ComponentModel.CancelEventArgs` 作为第二个参数。`CancelEventArgs` 提供了 `Cancel` 属性，当设置为 `true` 时，将阻止窗口实际关闭（当你询问用户是否真的想关闭窗口，或者他是否想先保存工作时，这很方便）。

如果用户确实想要关闭窗口，可以将 `CancelEventArgs.Cancel` 设置为 `false`（这是默认设置）。这将导致 `Closed` 事件触发（该事件与 `System.EventHandler` 委托协同工作），使其成为窗口即将永久关闭的时刻。

通过将以下代码语句添加到当前构造函数中，更新 `MainWindow` 类以处理这两个事件，如下所示：

```csharp
public MainWindow()
{
    InitializeComponent();
    this.Closed += MainWindow_Closed;
    this.Closing += MainWindow_Closing;
}
```

现在，像这样实现相应的事件处理程序：

```csharp
private void MainWindow_Closing(object sender, System.ComponentModel.CancelEventArgs e)
{
    // 查看用户是否真的想关闭此窗口。
    string msg = "是否要在不保存的情况下关闭？";
    MessageBoxResult result = MessageBox.Show(msg,
        "我的应用程序", MessageBoxButton.YesNo, MessageBoxImage.Warning);

    if (result == MessageBoxResult.No)
    {
        // 如果用户不想关闭，则取消关闭。
        e.Cancel = true;
    }
}

private void MainWindow_Closed(object sender, EventArgs e)
{
    MessageBox.Show("再见！");
}
```

现在，运行你的程序并尝试关闭窗口，可以通过点击窗口右上角的 `X` 图标，或点击按钮控件。你应该会看到一个确认对话框，询问你是否真的想离开。如果你回答 `Yes`，随后将看到告别消息。点击 `No` 按钮则会保持窗口在内存中。

## 拦截鼠标事件

WPF API 提供了多个可捕获的事件，用于与鼠标交互。具体来说，`UIElement` 基类定义了以鼠标为中心的事件，例如 `MouseMove`、`MouseUp`、`MouseDown`、`MouseEnter`、`MouseLeave` 等。

例如，考虑处理 `MouseMove` 事件。该事件与 `System.Windows.Input.MouseEventHandler` 委托配合使用，该委托要求其目标将 `System.Windows.Input.MouseEventArgs` 类型作为第二个参数。通过 `MouseEventArgs`，你可以提取鼠标的 `(x, y)` 位置以及其他相关细节。请参考以下部分定义：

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

**注意：** `XButton1` 和 `XButton2` 属性允许你与“扩展鼠标按钮”（例如某些鼠标控件上的“前进”和“后退”按钮）进行交互。这些按钮通常用于与浏览器的历史记录列表交互，以在访问过的页面之间导航。

`GetPosition()` 方法允许你获取相对于窗口中某个 UI 元素的 `(x, y)` 值。如果你希望捕获相对于活动窗口的位置，只需传入 `this`。在 `MainWindow` 类的构造函数中处理 `MouseMove` 事件，如下所示：

```csharp
public MainWindow(string windowTitle, int height, int width)
{
    ...
    this.MouseMove += MainWindow_MouseMove;
}
```

以下是一个 `MouseMove` 的事件处理程序，它将在窗口标题区域显示鼠标的位置（注意，你通过 `ToString()` 将返回的 `Point` 类型转换为文本值）：

```csharp
private void MainWindow_MouseMove(object sender,
    System.Windows.Input.MouseEventArgs e)
{
    // 将窗口标题设置为鼠标当前的 (x,y) 位置。
    this.Title = e.GetPosition(this).ToString();
}
```

## 拦截键盘事件

处理焦点窗口的键盘输入同样简单。`UIElement` 定义了你可以捕获的事件，以拦截活动元素上的键盘按键（例如 `KeyUp`、`KeyDown`）。

`KeyUp` 和 `KeyDown` 事件都与 `System.Windows.Input.KeyEventHandler` 委托配合使用，该委托要求目标的第二个事件处理程序类型为 `KeyEventArgs`，它定义了几个有用的公共属性，如下所示：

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

为了演示在 `MainWindow` 的构造函数中处理 `KeyDown` 事件（就像你对之前的事件所做的那样），实现以下事件处理程序，该程序将按钮的内容更改为当前按下的键：

```csharp
private void MainWindow0s_KeyDown(object sender, System.Windows.Input.KeyEventArgs e)
{
    // 在按钮上显示按键。
    ClickMe.Content = e.Key.ToString();
}
```

在本章的这个阶段，WPF 可能看起来不过是一个与 Windows Forms、MFC 或 VB6 提供（或多或少）相同服务的另一个 GUI 框架。如果事实确实如此，你可能会质疑为什么还需要另一个 UI 工具包。要真正理解 WPF 的独特之处，你需要了解基于 XML 的语法——XAML。