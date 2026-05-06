# WPF 命令与命令绑定

在 WPF 模型下，你可以使用命令来替代冗余且难以维护的代码。最终结果通常能产生更精简、更灵活的代码库。

## 内置命令对象

WPF 提供了大量内置控件命令，所有这些命令都可以配置关联的键盘快捷键（或其他输入手势）。从编程角度来说，WPF 命令是任何支持某个属性（通常名为 `Command`）的对象，该属性返回一个实现了 `ICommand` 接口的对象，如下所示：

```csharp
public interface ICommand
{
    // 当影响命令是否应执行的状态发生变化时发生。
    event EventHandler CanExecuteChanged;

    // 定义确定命令在其当前状态下是否可执行的方法。
    bool CanExecute(object parameter);

    // 定义在调用命令时要调用的方法。
    void Execute(object parameter);
}
```

WPF 提供了各种命令类，这些类开箱即用地公开了近 100 个命令对象。这些类定义了众多公开特定命令对象的属性，每个对象都实现了 `ICommand`。表 26-3 记录了一些可用的标准命令对象。

**表 26-3.** 内置 WPF 控件命令对象

| WPF 类 | 命令对象 | 用途说明 |
|-----------|-----------------|-----------------|
| `ApplicationCommands` | `Close`、`Copy`、`Cut`、`Delete`、`Find`、`Open`、`Paste`、`Save`、`SaveAs`、`Redo`、`Undo` | 各种应用程序级命令 |
| `ComponentCommands` | `MoveDown`、`MoveFocusBack`、`MoveLeft`、`MoveRight`、`ScrollToEnd`、`ScrollToHome` | UI 组件通用的各种命令 |
| `MediaCommands` | `BoostBase`、`ChannelUp`、`ChannelDown`、`FastForward`、`NextTrack`、`Play`、`Rewind`、`Select`、`Stop` | 各种媒体中心命令 |
| `NavigationCommands` | `BrowseBack`、`BrowseForward`、`Favorites`、`LastPage`、`NextPage`、`Zoom` | 与 WPF 导航模型相关的各种命令 |
| `EditingCommands` | `AlignCenter`、`CorrectSpellingError`、`DecreaseFontSize`、`EnterLineBreak`、`EnterParagraphBreak`、`MoveDownByLine`、`MoveRightByWord` | 与 WPF 文档 API 相关的各种命令 |

## 将命令连接到 Command 属性

如果你想将任何 WPF 命令属性连接到支持 `Command` 属性的 UI 元素（例如 `Button` 或 `MenuItem`），你几乎不需要做什么工作。你可以通过更新当前菜单系统来了解如何操作，使其支持一个名为 `Edit` 的新顶级菜单项，以及三个用于复制、粘贴和剪切文本数据的子项，如下所示：

```xml
<Menu DockPanel.Dock="Top" HorizontalAlignment="Left" Background="White" BorderBrush="Black">
    <MenuItem Header="_ 文件">
        <MenuItem Header="_ 退出" MouseEnter="MouseEnterExitArea" MouseLeave="MouseLeaveArea" Click="FileExit_Click"/>
    </MenuItem>
    <!-- 带有命令的新菜单项！ -->
    <MenuItem Header="_ 编辑">
        <MenuItem Command="ApplicationCommands.Copy" />
        <MenuItem Command="ApplicationCommands.Cut" />
        <MenuItem Command="ApplicationCommands.Paste" />
    </MenuItem>
    <MenuItem Header="_ 工具">
        <MenuItem Header="_ 拼写提示"
                  MouseEnter="MouseEnterToolsHintsArea"
                  MouseLeave="MouseLeaveArea"
                  Click="ToolsSpellingHints_Click" />
    </MenuItem>
</Menu>
```

请注意，`Edit` 菜单上的每个子项都为其 `Command` 属性分配了一个值。这样做意味着菜单项会自动在菜单项 UI 中获得正确的名称和快捷键（例如，剪切操作为 `Ctrl+C`）；这也意味着应用程序现在无需任何过程代码就能识别*复制、剪切和粘贴*操作！

如果你运行应用程序并选择一些文本，你可以直接使用新的菜单项。额外的好处是，你的应用程序还能够响应标准的右键单击操作，向用户呈现相同的选项。

## 将命令连接到任意操作

如果你想将命令对象连接到任意（特定于应用程序的）事件，你将需要编写过程代码。这样做并不复杂，但确实比在 XAML 中看到的逻辑要多一些。例如，假设你想让整个窗口响应 `F1` 键，以便当最终用户按下此键时，他将激活一个关联的帮助系统。另外，假设你的主窗口代码文件定义了一个名为 `SetF1CommandBinding()` 的新方法，你在构造函数中调用 `InitializeComponent()` 之后调用它。

```csharp
public MainWindow()
{
    InitializeComponent();
    SetF1CommandBinding();
}
```

这个新方法将以编程方式创建一个新的 `CommandBinding` 对象，当你需要将命令对象绑定到应用程序中的给定事件处理程序时，可以使用该对象。在这里，你将 `CommandBinding` 对象配置为与 `ApplicationCommands.Help` 命令一起运行，该命令会自动识别 `F1` 键：

```csharp
private void SetF1CommandBinding()
{
    CommandBinding helpBinding = new CommandBinding(ApplicationCommands.Help);
    helpBinding.CanExecute += CanHelpExecute;
    helpBinding.Executed += HelpExecuted;
    CommandBindings.Add(helpBinding);
}
```

大多数 `CommandBinding` 对象需要处理 `CanExecute` 事件（允许你根据程序的操作指定命令是否发生）和 `Executed` 事件（你可以在此处编写命令发生后应执行的内容）。将以下事件处理程序添加到你的 `Window` 派生类型中（注意每个方法的格式，这是相关委托所要求的）：

```csharp
private void CanHelpExecute(object sender, CanExecuteRoutedEventArgs e)
{
    // 在这里，如果你想阻止命令执行，可以将 CanExecute 设置为 false。
    e.CanExecute = true;
}

private void HelpExecuted(object sender, ExecutedRoutedEventArgs e)
{
    MessageBox.Show("看，这没那么难。只需输入一些内容！", "帮助！");
}
```

在前面的代码片段中，你实现了 `CanHelpExecute()`，使其始终允许 `F1` 帮助启动；你只需返回 `true` 即可。但是，如果你有某些情况不希望显示帮助系统，你可以考虑到这一点，并在必要时返回 `false`。你在 `HelpExecuted()` 中显示的“帮助系统”只不过是一个消息框。此时，你可以运行你的应用程序。当你按下键盘上的 `F1` 键时，你将看到你的消息框出现。

## 使用打开和保存命令

为了完成当前示例，你将添加功能，将文本数据保存到外部文件，并打开 `*.txt` 文件进行编辑。如果你想走一条更长的路，你可以手动添加编程逻辑，根据你的 `TextBox` 中是否有数据来启用或禁用新的菜单项。然而，你可以再次使用命令来减轻你的负担。

首先，通过添加两个使用 `Save` 和 `Open` `ApplicationCommands` 对象的新子菜单来更新代表顶级 `File` 菜单的 `MenuItem` 元素：

```xml
<MenuItem Header="_ 文件">
    <MenuItem Command="ApplicationCommands.Open"/>
    <MenuItem Command="ApplicationCommands.Save"/>
    <Separator/>
    <MenuItem Header="_ 退出"
              MouseEnter="MouseEnterExitArea"
              MouseLeave="MouseLeaveArea"
              Click="FileExit_Click"/>
</MenuItem>
```

再次记住，所有命令对象都实现了 `ICommand` 接口，该接口定义了两个事件（`CanExecute` 和 `Executed`）。现在你需要启用整个窗口，以便它可以检查当前是否可以触发这些命令；如果可以，你可以定义一个事件处理程序来执行自定义代码。你通过填充窗口维护的 `CommandBindings` 集合来实现这一点。在 XAML 中这样做要求你使用属性元素语法来定义一个 `Window.CommandBindings` 范围，在其中放置两个 `CommandBinding` 定义。像这样更新你的 `Window`：

```xml
<Window x:Class="MyWordPad.MainWindow"
```


```xml
<s="http://schemas.microsoft.com/winfx/2006/xaml/presentat"on"

xmlns"x="http://schemas.microsoft.com/winfx/2006/x"ml"

Tit"e="MySpellChec"er" Heig"t=""31" Wid"h=""08"

WindowStartupLocatio" ="CenterScr"en" >

—**-- 这将告知窗口在测试打开和保存命令时应调用哪些处理程序。 -->**

<Window.CommandBindings>

<CommandBinding Comma"d="ApplicationCommands.O"en"

Execut"d="OpenCmdExecu"ed"

CanExecu"e="OpenCmdCanExec"te"/>

<CommandBinding Comma"d="ApplicationCommands.S"ve"

Execut"d="SaveCmdExecu"ed"

CanExecu"e="SaveCmdCanExec"te"/>

</Window.CommandBindings>

—-- 此面板建立窗口的内容 -->

<DockPanel>

...

</DockPanel>

</Window>
```

现在，在 XAML 编辑器中右键单击每个 `Executed` 和 `CanExecute` 属性，然后选择“导航到事件处理程序”菜单选项。正如你可能从[第 25 章](https://doi.org/10.1007/978-1-4842-7869-7_25)中回忆的那样，这将自动为事件本身生成存根代码。此时，你应在窗口的 C# 代码文件中拥有四个空处理程序。

`CanExecute` 事件处理程序的实现将通过设置传入的 `CanExecuteRoutedEventArgs` 对象的 `CanExecute` 属性，告知窗口可以随时触发相应的 `Executed` 事件。

```csharp
private void OpenCmdCanExecute(object sender, CanExecuteRoutedEventArgs e)
{
    e.CanExecute = true;
}

private void SaveCmdCanExecute(object sender, CanExecuteRoutedEventArgs e)
{
    e.CanExecute = true;
}
```

## 第 26 章 ■ WPF 控件、布局、事件和数据绑定

相应的 `Executed` 处理程序执行显示打开和保存对话框的实际工作；它们还将 `TextBox` 中的数据发送到文件。首先，确保将 `System.IO` 和 `Microsoft.Win32` 命名空间导入到代码文件中。以下完成的代码非常直接：

```csharp
private void OpenCmdExecuted(object sender, ExecutedRoutedEventArgs e)
{
    // 创建一个打开文件对话框，并仅显示 XAML 文件。
    var openDlg = new OpenFileDialog { Filter = "文本文件 |*.txt" };

    // 他们点击了“确定”按钮吗？
    if (true == openDlg.ShowDialog())
    {
        // 加载所选文件的所有文本。
        string dataFromFile = File.ReadAllText(openDlg.FileName);

        // 在 TextBox 中显示字符串。
        txtData.Text = dataFromFile;
    }
}

private void SaveCmdExecuted(object sender, ExecutedRoutedEventArgs e)
{
    var saveDlg = new SaveFileDialog { Filter = "文本文件 |*.txt" };

    // 他们点击了“确定”按钮吗？
    if (true == saveDlg.ShowDialog())
    {
        // 将 TextBox 中的数据保存到指定文件。
        File.WriteAllText(saveDlg.FileName, txtData.Text);
    }
}
```

> **注意** [第 29 章](https://doi.org/10.1007/978-1-4842-7869-7_29)将更深入地探讨 WPF 命令系统。在其中，你将基于 `ICommand` 接口创建自定义命令，以及创建 `RelayCommands`。

至此，这个示例以及你对 WPF 控件的初步了解就结束了。在这里，你学习了如何使用基本命令、菜单系统、状态栏、工具栏、嵌套面板以及一些基本的 UI 控件，例如 `TextBox` 和 `Expander`。下一个示例将使用一些更特殊的控件，同时研究几个重要的 WPF 服务。

## 理解路由事件

你可能已经注意到前面代码示例中的 `RoutedEventArgs` 参数，而不是 `EventArgs`。路由事件模型是对标准 CLR 事件模型的改进，旨在确保事件能够以适合 XAML 描述对象树的方式进行处理。假设你有一个名为 `WpfRoutedEvents` 的新 WPF 应用程序项目。现在，通过在 `<Grid>` 中添加以下包含复杂内容的 `Button` 控件（为简洁起见，省略了 Window 和 Grid 元素），更新 `MainWindow.xaml` 文件的 XAML 定义：

```xml
<Button Name="btnClickMe" Height="75" Width = "250" Click ="btnClickMe_Clicked">
    <StackPanel Orientation ="Horizontal">
        <Label Height="50" FontSize ="20">花哨按钮！</Label>
    </StackPanel>
</Button>
```


```xml
<Canvas Height ="50" Width ="100" >
  <Ellipse Name = "outerEllipse" Fill ="Green"
           Height ="25" Width ="50" Cursor="Hand"
           Canvas.Left="25" Canvas.Top="12"/>
  <Ellipse Name = "innerEllipse" Fill ="Yellow"
           Height = "15" Width ="36"
           Canvas.Top="17" Canvas.Left="32"/>
</Canvas>
```

请注意，在`Button`的起始定义中，你通过指定事件触发时调用的方法名称来处理了`Click`事件。`Click`事件使用`RoutedEventHandler`委托，该委托要求事件处理程序将`object`作为第一个参数，将`System.Windows.RoutedEventArgs`作为第二个参数。按如下方式实现此处理程序：

```csharp
public void btnClickMe_Clicked(object sender, RoutedEventArgs e)
{
    // 按钮被点击时执行某些操作。
    MessageBox.Show("点击了按钮");
}
```

如果你运行应用程序，无论点击按钮内容的哪个部分（绿色`Ellipse`、黄色`Ellipse`、`Label`或`Button`表面），都会看到此消息框显示。这是一件好事。想象一下，如果你必须为这些子元素中的每一个都处理`Click`事件，WPF 事件处理将会变得多么繁琐。不仅为`Button`的每个方面创建单独的事件处理程序会耗费大量精力，而且最终还会产生一些非常糟糕的代码，难以维护。

值得庆幸的是，WPF 的*路由事件*负责确保无论点击按钮的哪个部分，都会自动调用你的单个`Click`事件处理程序。简而言之，路由事件模型会自动将事件沿对象树向上（或向下）传播，寻找合适的处理程序。

具体来说，路由事件可以利用三种*路由策略*。如果事件从起源点向上传播到对象树中其他定义的作用域，则该事件被称为*冒泡事件*。相反，如果事件从最外层元素（例如`Window`）向下传播到起源点，则该事件被称为*隧道事件*。最后，如果事件仅由发起元素引发和处理（这可以描述为普通的 CLR 事件），则被称为*直接事件*。

## 路由冒泡事件的作用

在当前示例中，如果用户点击内部的黄色椭圆，`Click`事件会冒泡到下一级作用域（`Canvas`），然后到`StackPanel`，最后到达处理`Click`事件处理程序的`Button`。类似地，如果用户点击`Label`，事件会冒泡到`StackPanel`，然后最终到达`Button`元素。

鉴于这种冒泡路由事件模式，你无需担心为复合控件的所有成员注册特定的`Click`事件处理程序。但是，如果你希望对同一对象树中的多个元素执行自定义的点击逻辑，也是可以的。

举例说明，假设你需要以独特的方式处理`outerEllipse`控件的点击。首先，处理此子元素的`MouseDown`事件（图形化渲染的类型，如`Ellipse`，不支持`Click`事件；但它们可以通过`MouseDown`、`MouseUp`等来监控鼠标按钮活动）。

```xml
<Button Name="btnClickMe" Height="75" Width = "250"
        Click ="btnClickMe_Clicked">
  <StackPanel Orientation ="Horizontal">
    <Label Height="50" FontSize ="20">花哨按钮！</Label>
    <Canvas Height ="50" Width ="100" >
      <Ellipse Name = "outerEllipse" Fill ="Green"
               Height ="25" MouseDown ="outerEllipse_MouseDown"
               Width ="50" Cursor="Hand" Canvas.Left="25" Canvas.Top="12"/>
      <Ellipse Name = "innerEllipse" Fill ="Yellow" Height = "15" Width ="36"
               Canvas.Top="17" Canvas.Left="32"/>
    </Canvas>
  </StackPanel>
</Button>
```

然后实现一个适当的事件处理程序，为了说明目的，该处理程序将简单地更改主窗口的`Title`属性，如下所示：

```csharp
public void outerEllipse_MouseDown(object sender, MouseButtonEventArgs e)
{
    // 更改窗口标题。
}
```



```markdown
`this.Title = "你点击了外部椭圆！";`

`}`

这样一来，你就可以根据最终用户点击的位置（即外部椭圆或按钮范围内的其他区域）采取不同的操作。

**注意：** 路由冒泡事件总是从事件源点移动到*下一个定义范围*。因此，在此示例中，如果你点击 `innerEllipse` 对象，事件将冒泡到 `Canvas`，*而不会*冒泡到 `outerEllipse`，因为它们在 `Canvas` 范围内都是 `Ellipse` 类型。

## 继续或停止冒泡

目前，如果用户点击 `outerEllipse` 对象，它将触发为此 `Ellipse` 对象注册的 `MouseDown` 事件处理程序，此时事件会冒泡到按钮的 `Click` 事件。如果你想通知 WPF 停止在对象树中向上冒泡，可以将 `EventArgs` 参数的 `Handled` 属性设置为 `true`，如下所示：

```csharp
public void outerEllipse_MouseDown(object sender, MouseButtonEventArgs e)
{
    // 更改窗口标题。
    this.Title = "你点击了外部椭圆！";
    // 停止冒泡！
    e.Handled = true;
}
```

在这种情况下，你会发现窗口标题被更改了，但不会看到由 `Button` 的 `Click` 事件处理程序显示的 `MessageBox`。简而言之，路由冒泡事件使得一组复杂的内容既可以作为一个单一的逻辑元素（例如，一个 `Button`）来运作，也可以作为离散的项（例如，`Button` 内的一个 `Ellipse`）来运作。

## 路由隧道事件的作用

严格来说，路由事件本质上可以是*冒泡*（如上所述）或*隧道*。隧道事件（所有事件都以 `Preview` 前缀开头；例如 `PreviewMouseDown`）从最顶层的元素向下深入到对象树的内部范围。总的来说，WPF 基类库中的每个冒泡事件都与一个相关的隧道事件配对，该隧道事件在冒泡事件*之前*触发。例如，在冒泡的 `MouseDown` 事件触发之前，隧道式的 `PreviewMouseDown` 事件会首先触发。

处理隧道事件看起来就像处理任何其他事件一样；只需在 XAML 中分配事件处理程序名称（或者，如果需要，在你的代码文件中使用相应的 C# 事件处理语法）并在代码文件中实现该处理程序。为了说明隧道事件和冒泡事件的相互作用，首先为 `outerEllipse` 对象处理 `PreviewMouseDown` 事件，如下所示：

```xml
<Ellipse Name = "outerEllipse" Fill ="Green" Height ="25"
    MouseDown ="outerEllipse_MouseDown"
    PreviewMouseDown ="outerEllipse_PreviewMouseDown"
    Width ="50" Cursor="Hand" Canvas.Left="25" Canvas.Top="12"/>
```

接下来，通过更新每个事件处理程序（针对所有对象），使用传入的事件参数对象，将当前事件的相关数据追加到一个名为 `mouseActivity` 的字符串成员变量中，来改造当前的 C# 类定义。这将使你能够观察到后台触发的事件流。

```csharp
public partial class MainWindow : Window
{
    string _mouseActivity = string.Empty;
    public MainWindow()
    {
        InitializeComponent();
    }

    public void btnClickMe_Clicked(object sender, RoutedEventArgs e)
    {
        AddEventInfo(sender, e);
        MessageBox.Show(_mouseActivity, "你的事件信息");
        // 为下一轮清除字符串。
        _mouseActivity = "";
    }

    private void AddEventInfo(object sender, RoutedEventArgs e)
    {
        _mouseActivity += string.Format(
            "{0} 发送了一个 {1} 事件，名为 {2}。\n", sender,
            e.RoutedEvent.RoutingStrategy,
            e.RoutedEvent.Name);
    }

    private void outerEllipse_MouseDown(object sender, MouseButtonEventArgs e)
    {
        AddEventInfo(sender, e);
    }

    private void outerEllipse_PreviewMouseDown(object sender, MouseButtonEventArgs e)
    {
        AddEventInfo(sender, e);
    }
}
```

请注意，你没有在任何事件处理程序中停止事件的冒泡。如果你运行此应用程序，你将看到一个基于你点击按钮位置而不同的独特消息框。图 26-15 显示了点击外部 `Ellipse` 对象的结果。

***图 26-15.** 隧道优先，冒泡其次*

那么，为什么 WPF 事件通常成对出现（一个隧道事件和一个冒泡事件）呢？答案是，通过预览事件，你可以在冒泡事件触发之前执行任何特殊逻辑（数据验证、禁用冒泡操作等）。举例来说，假设你有一个 `TextBox` 应该只包含数字数据。你可以处理 `PreviewKeyDown` 事件，如果你发现用户输入了非数字数据，你可以通过将 `Handled` 属性设置为 `true` 来取消冒泡事件。

正如你所料，当你构建一个包含自定义事件的自定义控件时，你可以设计事件使其能够通过 XAML 树进行冒泡（或隧道）。就本章而言，我不会探讨如何构建自定义路由事件（不过，这个过程与构建自定义依赖属性并没有太大不同）。如果你感兴趣，可以查阅 .NET Framework 4.7 SDK 文档中的“路由事件概述”主题。你会在其中找到许多教程，帮助你入门。

## 深入了解 WPF API 和控件

本章的剩余部分将让你有机会使用 Visual Studio 构建一个新的 WPF 应用程序。目标是创建一个包含 `TabControl` 小部件的 UI，该小部件包含一组选项卡。每个选项卡将展示一些你可能希望在软件项目中使用的新的 WPF 控件和有趣的 API。在此过程中，你还将学习 Visual Studio WPF 设计器的其他功能。首先，创建一个名为 `WpfControlsAndAPIs` 的新 WPF 应用程序。

### 使用 TabControl

如前所述，你的初始窗口将包含一个带有三个不同选项卡的 `TabControl`，每个选项卡展示一组相关的控件和/或 WPF API。将窗口的 `Width` 更新为 `800`，`Height` 更新为 `350`。在 Visual Studio 工具箱中找到 `TabControl` 控件，将一个拖放到你的设计器上，并将标记更新为以下内容：

```xml
<TabControl Name="MyTabControl" HorizontalAlignment="Stretch" VerticalAlignment="Stretch">
    <TabItem Header="TabItem">
        <Grid Background="#FFE5E5E5"/>
    </TabItem>
    <TabItem Header="TabItem">
        <Grid Background="#FFE5E5E5"/>
    </TabItem>
</TabControl>
```

你会注意到，系统会自动提供两个选项卡项。要添加额外的选项卡，你只需右键单击“文档大纲”窗口中的 `TabControl` 节点，然后选择 **添加 TabItem** 菜单选项（你也可以右键单击设计器上的 `TabControl` 来激活相同的菜单选项），或者直接在 XAML 编辑器中开始输入。使用任一方法添加一个额外的选项卡。

现在，通过 XAML 编辑器更新每个 `TabItem` 控件，更改每个选项卡的 `Header` 属性，将它们命名为 **Ink API**、**数据绑定** 和 **DataGrid**。此时，你的窗口设计器应该看起来像图 26-16 所示。

***图 26-16.** 选项卡系统的初始布局*

请注意，当你选择一个选项卡进行编辑时，该选项卡将成为活动选项卡，你可以通过从工具箱窗口拖放控件来设计该选项卡。现在你已经定义了核心的 `TabControl`，你可以逐个选项卡地处理细节，并在此过程中了解 WPF API 的更多特性。

### 构建 Ink API 选项卡

第一个选项卡将用于展示 WPF 数字 Ink API 的整体作用，该 API 允许你轻松地将绘画功能集成到程序中。当然，应用程序不一定非得是一个绘画应用程序；你可以将此 API 用于各种目的，包括捕获手写输入。
```


##### 排版后的内容

**注意**：在本章剩余的大部分内容（以及接下来的 WPF 章节）中，我将直接编辑 XAML，而不是使用各种设计器窗口。虽然拖放控件可以工作，但布局往往不是你想要的（Visual Studio 会根据你放置控件的位置添加边距和内边距），而且你最终会花费大量时间来清理 XAML。

首先，将 Ink API 选项卡下的 `Grid` 标签改为 `StackPanel`，并添加一个结束标签（确保从开始标签中删除“/”）。你的标记应如下所示：

```xml
<TabItem Header="Ink API">
    <StackPanel Background="#FFE5E5E5">
    </StackPanel>
</TabItem>
```

## 设计工具栏

在 `StackPanel` 中添加一个新的 `ToolBar` 控件（使用 XAML 编辑器），命名为 `InkToolbar`，高度为 60。

```xml
<ToolBar Name="InkToolBar" Height="60">
</ToolBar>
```

在 `ToolBar` 中添加三个 `RadioButton` 控件，它们位于 `WrapPanel` 内，`WrapPanel` 又位于 `Border` 控件内，如下所示：

```xml
<Border Margin="0,2,0,2.4" Width="280" VerticalAlignment="Center">
    <WrapPanel>
        <RadioButton x:Name="inkRadio" Margin="5,10" Content="Ink Mode!" IsChecked="True" />
        <RadioButton x:Name="eraseRadio" Margin="5,10" Content="Erase Mode!" />
        <RadioButton x:Name="selectRadio" Margin="5,10" Content="Select Mode!" />
    </WrapPanel>
</Border>
```

当 `RadioButton` 控件未放置在父面板控件内时，它的 UI 会变得和 `Button` 控件一样！这就是为什么我将 `RadioButton` 控件包裹在 `WrapPanel` 中。

接下来，添加一个 `Separator`，然后添加一个宽度为 175、边距为 `10,0,0,0` 的 `ComboBox`。添加三个 `ComboBoxItem` 标签，内容分别为 Red、Green 和 Blue，并在整个 `ComboBox` 后面再添加一个 `Separator` 控件，如下所示：

```xml
<Separator/>
<ComboBox x:Name="comboColors" Width="175" Margin="10,0,0,0">
    <ComboBoxItem Content="Red"/>
    <ComboBoxItem Content="Green"/>
    <ComboBoxItem Content="Blue"/>
</ComboBox>
<Separator/>
```

## RadioButton 控件

在此示例中，你希望这三个 `RadioButton` 控件互斥。在其他 GUI 框架中，要确保一组相关控件（如单选按钮）互斥，需要将它们放在同一个组框中。在 WPF 中则不需要这样做。相反，你可以简单地将它们全部分配给同一个*组名*。这很有用，因为相关项不需要物理上集中在同一区域，而是可以位于窗口中的任何位置。

`RadioButton` 类包含一个 `IsChecked` 属性，当最终用户单击 UI 元素时，该属性会在 `true` 和 `false` 之间切换。此外，`RadioButton` 提供了两个事件（`Checked` 和 `Unchecked`），你可以使用它们来拦截此状态更改。

## 添加 Save、Load 和 Delete 按钮

`ToolBar` 控件中的最后几个控件将是一个包含三个 `Button` 控件的 `Grid`。在最后一个 `Separator` 控件之后添加以下标记：

```xml
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto"/>
        <ColumnDefinition Width="Auto"/>
        <ColumnDefinition Width="Auto"/>
    </Grid.ColumnDefinitions>
    <Button Grid.Column="0" x:Name="btnSave" Margin="10,10" Width="70" Content="Save Data"/>
    <Button Grid.Column="1" x:Name="btnLoad" Margin="10,10" Width="70" Content="Load Data"/>
    <Button Grid.Column="2" x:Name="btnClear" Margin="10,10" Width="70" Content="Clear"/>
</Grid>
```

##### 添加 InkCanvas 控件

`TabControl` 的最后一个控件是 `InkCanvas` 控件。在结束的 `ToolBar` 标签之后和结束的 `StackPanel` 标签之前添加以下标记，如下所示：

```xml
<InkCanvas x:Name="MyInkCanvas" Background="#FFB6F4F1" />
```

##### 预览窗口

此时，你已经准备好测试程序，可以通过按 `F5` 键来完成。你现在应该看到三个互斥的单选按钮、一个包含三个选项的组合框以及三个按钮（参见图 26-17）。

***图 26-17.** Ink API 选项卡的完成布局*



##### 处理 Ink API 选项卡的事件

Ink API 选项卡的下一步是处理每个 `RadioButton` 控件的 `Click` 事件。正如你在本书的其他 WPF 项目中所做的那样，只需单击 Visual Studio 属性编辑器的闪电图标即可输入事件处理程序的名称。使用此方法，将每个按钮的 `Click` 事件路由到同一个处理程序，命名为 `RadioButtonClicked`。处理完所有三个 `Click` 事件后，使用名为 `ColorChanged()` 的处理程序处理 `ComboBox` 的 `SelectionChanged` 事件。完成后，你应该得到以下 C# 代码：

```
public partial class MainWindow : Window
{
    public MainWindow()
    {
        this.InitializeComponent();
        // 在此点下方插入对象创建所需的代码。
    }

    private void RadioButtonClicked(object sender, RoutedEventArgs e)
    {
        // TODO: 在此处添加事件处理程序实现。
    }

    private void ColorChanged(object sender, SelectionChangedEventArgs e)
    {
        // TODO: 在此处添加事件处理程序实现。
    }
}
```

你将在后续步骤中实现这些处理程序，因此暂时将它们留空。

##### 向工具箱添加控件

你通过直接编辑 XAML 添加了一个 `InkCanvas` 控件。如果你想使用 UI 添加它，Visual Studio 工具箱默认*不会*显示所有可能的 WPF 组件。但你可以更新工具箱中显示的项目。

为此，右键单击工具箱区域中的任意位置，然后选择 `Choose Items` 菜单选项。稍等片刻后，你将看到可以添加到工具箱的组件列表。就你的需求而言，你需要添加 `InkCanvas` 控件（参见图 26-18）。

![](img/index-1214_1.png)

![](img/index-1214_2.jpg)

**图 26-18.** 向 Visual Studio 工具箱添加新组件

> **注意** 墨迹控件与 Visual Studio 16.8.3 版本（撰写本文时的当前版本）或 Visual Studio 16.9 Preview 2 中的 XAML 设计器不兼容。这些控件仍然可以使用，只是不能通过设计器使用。

###### InkCanvas 控件

只需添加 `InkCanvas` 即可在窗口中启用绘图功能。你可以使用鼠标，或者如果你有支持触摸的设备，也可以使用手指或数位笔。运行应用程序并在框中绘图（参见图 26-19）。

**图 26-19.** 运行中的 InkCanvas

`InkCanvas` 不仅能绘制鼠标（或触控笔）笔划；它还支持多种独特的编辑模式，这些模式由 `EditingMode` 属性控制。你可以为此属性分配相关 `InkCanvasEditingMode` 枚举中的任何值。在此示例中，你感兴趣的是 `Ink` 模式（你刚刚看到的默认选项）；`Select` 模式，允许用户用鼠标选择一个区域以移动或调整大小；以及 `EraseByStroke` 模式，它将删除之前的鼠标笔划。

> **注意** *笔划* 是在单次鼠标按下/鼠标释放操作期间进行的渲染。`InkCanvas` 将所有笔划存储在 `StrokeCollection` 对象中，你可以使用 `Strokes` 属性访问该对象。

使用以下逻辑更新你的 `RadioButtonClicked()` 处理程序，该逻辑根据选中的 `RadioButton` 将 `InkCanvas` 置于正确的模式：

```
private void RadioButtonClicked(object sender, RoutedEventArgs e)
{
    // 根据发送事件的按钮，将 InkCanvas 置于独特的操作模式。
    this.MyInkCanvas.EditingMode = (sender as RadioButton)?.Content.ToString() switch
    {
        // 这些字符串必须与每个 RadioButton 的 Content 值相同。
        "Ink Mode!" => InkCanvasEditingMode.Ink,
        "Erase Mode!" => InkCanvasEditingMode.EraseByStroke,
        "Select Mode!" => InkCanvasEditingMode.Select,
        _ => this.MyInkCanvas.EditingMode
    };
}
```

此外，在窗口的构造函数中将模式默认设置为 `Ink`。同时，为 `ComboBox` 设置一个默认选择（下一节将详细介绍此控件），如下所示：

```
public MainWindow()
{
```


```csharp
this.InitializeComponent();

// 默认处于墨迹模式。
this.MyInkCanvas.EditingMode = InkCanvasEditingMode.Ink;
this.inkRadio.IsChecked = true;
this.comboColors.SelectedIndex = 0;
```

现在按 `F5` 再次运行程序。进入墨迹模式并绘制一些数据。接着，进入擦除模式并移除之前输入的鼠标笔划（你会注意到鼠标图标自动变为橡皮擦形状）。最后，进入选择模式，用鼠标像套索一样圈选一些笔划。圈选后，你可以在画布上移动它们并调整其尺寸。图 26-20 展示了你的编辑模式的实际效果。

![图 26-20](img/index-1216_1.jpg)

**图 26-20.** 运行中的 `InkCanvas` 及其编辑模式！

###### ComboBox 控件

填充 `ComboBox` 控件（或 `ListBox`）后，你有三种方法来确定选中的项。首先，如果要查找选中项的数值索引，可以使用 `SelectedIndex` 属性（从零开始；值为 -1 表示未选中）。其次，如果要获取列表中已选中的对象，`SelectedItem` 属性可以满足需求。第三，`SelectedValue` 允许你获取选中对象的值（通常通过调用 `ToString()` 获得）。

你需要为此选项卡添加最后一段代码，以更改在 `InkCanvas` 上绘制的笔划颜色。`InkCanvas` 的 `DefaultDrawingAttributes` 属性返回一个 `DrawingAttributes` 对象，该对象允许你配置笔尖的多个方面，包括其大小和颜色（以及其他设置）。用以下 `ColorChanged()` 方法的实现更新你的 C# 代码：

```csharp
private void ColorChanged(object sender, SelectionChangedEventArgs e)
{
    // 获取组合框中的选中值。
    string colorToUse =
        (this.comboColors.SelectedItem as ComboBoxItem)?.Content.ToString();

    // 更改用于渲染笔划的颜色。
    this.MyInkCanvas.DefaultDrawingAttributes.Color =
        (Color)ColorConverter.ConvertFromString(colorToUse);
}
```

现在回想一下，`ComboBox` 包含一个 `ComboBoxItem` 的集合。如果你查看生成的 XAML，会看到以下定义：

```xml
<ComboBox x:Name="comboColors" Width="100" SelectionChanged="ColorChanged">
    <ComboBoxItem Content="Red"/>
    <ComboBoxItem Content="Green"/>
    <ComboBoxItem Content="Blue"/>
</ComboBox>
```

当你调用 `SelectedItem` 时，会获取选中的 `ComboBoxItem`，它被存储为通用的 `Object`。将 `Object` 强制转换为 `ComboBoxItem` 后，你提取出 `Content` 的值，该值将是字符串 `Red`、`Green` 或 `Blue`。然后使用便捷的 `ColorConverter` 工具类将此字符串转换为 `Color` 对象。现在再次运行程序。你应该能够在渲染图像时切换颜色。

请注意，`ComboBox` 和 `ListBox` 控件也可以包含复杂内容，而不仅仅是文本数据列表。你可以通过打开窗口的 XAML 编辑器并更改 `ComboBox` 的定义来了解一些可能的功能，使其包含一组 `StackPanel` 元素，每个元素包含一个 `Ellipse` 和一个 `Label`（注意 `ComboBox` 的 `Width` 为 175）。

```xml
<ComboBox x:Name="comboColors" Width="175" Margin="10,0,0,0" SelectionChanged="ColorChanged">
    <StackPanel Orientation="Horizontal" Tag="Red">
        <Ellipse Fill="Red" Height="50" Width="50"/>
        <Label FontSize="20" HorizontalAlignment="Center"
               VerticalAlignment="Center" Content="Red"/>
    </StackPanel>
    <StackPanel Orientation="Horizontal" Tag="Green">
        <Ellipse Fill="Green" Height="50" Width="50"/>
        <Label FontSize="20" HorizontalAlignment="Center"
               VerticalAlignment="Center" Content="Green"/>
    </StackPanel>
    <StackPanel Orientation="Horizontal" Tag="Blue">
        <Ellipse Fill="Blue" Height="50" Width="50"/>
        <Label FontSize="20" HorizontalAlignment="Center"
               VerticalAlignment="Center" Content="Blue"/>
    </StackPanel>
</ComboBox>
```


请注意，每个 `StackPanel` 都为其 `Tag` 属性赋值，这是一种简单、快速且便捷的方式，用于发现用户选择了哪一组项目（虽然有更好的方法，但目前这样足矣）。经过此调整，你需要修改 `ColorChanged()` 方法的实现，如下所示：

```
private void ColorChanged(object sender, SelectionChangedEventArgs e)
{
    // 获取所选 StackPanel 的 Tag。
    string colorToUse = (this.comboColors.SelectedItem
        as StackPanel).Tag.ToString();
    ...
}
```

现在重新运行程序，并留意你独特的 `ComboBox`（见图 26-21）。

![](img/index-1218_1.jpg)

**图 26-21.** 得益于 WPF 内容模型的自定义 `ComboBox`

##### 保存、加载和清除 InkCanvas 数据

本选项卡的最后部分将让你能够保存和加载画布数据，并通过为工具栏中的按钮添加事件处理程序来清除所有内容。通过为点击事件添加标记来更新按钮的 XAML，如下所示：

```
<Button Grid.Column="0" x:Name="btnSave" Margin="10,10" Width="70" Content="保存数据"
    Click="SaveData"/>
<Button Grid.Column="1" x:Name="btnLoad" Margin="10,10" Width="70" Content="加载数据"
    Click="LoadData"/>
<Button Grid.Column="2" x:Name="btnClear" Margin="10,10" Width="70" Content="清除"
    Click="Clear"/>
```

接下来，将 `System.IO` 和 `System.Windows.Ink` 命名空间导入到你的代码文件中。实现这些处理程序，如下所示：

```
private void SaveData(object sender, RoutedEventArgs e)
{
    // 将 InkCanvas 上的所有数据保存到本地文件。
    using (FileStream fs = new FileStream("StrokeData.bin", FileMode.Create))
        this.MyInkCanvas.Strokes.Save(fs);
    fs.Close();
    MessageBox.Show("图像已保存","已保存");
}

private void LoadData(object sender, RoutedEventArgs e)
{
    // 从文件填充 StrokeCollection。
    using(FileStream fs = new FileStream("StrokeData.bin", FileMode.Open, FileAccess.Read))
        StrokeCollection strokes = new StrokeCollection(fs);
    this.MyInkCanvas.Strokes = strokes;
}

private void Clear(object sender, RoutedEventArgs e)
{
    // 清除所有笔触。
    this.MyInkCanvas.Strokes.Clear();
}
```

现在，你应该能够将数据保存到文件、从文件加载数据，并清除 `InkCanvas` 上的所有数据。至此，`TabControl` 的第一个选项卡以及你对 WPF 数字墨迹 API 的探讨就告一段落了。可以肯定的是，这项技术还有更多内容可讲；不过，如果你对此感兴趣，现在应该已经具备了进一步深入探讨的良好基础。接下来，你将学习如何使用 WPF 数据绑定。

##### 介绍 WPF 数据绑定模型

控件通常是各种数据绑定操作的目标。简单来说，*数据绑定* 就是将控件属性连接到可能在应用程序生命周期内发生变化的数据值的行为。这样做可以让用户界面元素显示代码中变量的状态。例如，你可以使用数据绑定来完成以下操作：

- 根据给定对象的布尔属性来选中 `CheckBox` 控件。
- 在 `DataGrid` 对象中显示来自关系数据库表的数据。
- 将 `Label` 连接到一个表示文件夹中文件数量的整数。

当你使用 WPF 内置的数据绑定引擎时，必须注意绑定操作的*源*和*目标*之间的区别。正如你所料，数据绑定操作的源是数据本身（例如，布尔属性或关系数据），而目标（目的地）是使用数据内容的 UI 控件属性（例如，`CheckBox` 或 `TextBox` 控件上的属性）。

除了绑定到传统数据之外，WPF 还支持元素绑定，如前几个示例所述。这意味着你可以（例如）根据复选框的选中属性来绑定某个属性的可见性。在 WinForms 中当然也可以做到这一点，但必须通过代码来实现。而 WPF


