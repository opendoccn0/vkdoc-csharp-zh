# WPF 拼写检查器与命令架构

WPF API 内置了拼写检查器支持，该功能独立于 Microsoft Office 产品。这意味着你无需使用 COM 互操作层来调用 Microsoft Word 的拼写检查器；相反，只需几行代码即可轻松添加相同类型的支持。

你可能还记得，在定义 `TextBox` 控件时，你将 `SpellCheck.IsEnabled` 属性设置为 `true`。执行此操作后，拼写错误的单词会像在 Microsoft Office 中一样，用红色波浪线标出。更棒的是，底层编程模型允许你访问拼写检查引擎，从而获取拼写错误单词的建议列表。将以下代码添加到你的 `ToolsSpellingHints_Click()` 方法中：

```csharp
protected void ToolsSpellingHints_Click(object sender, RoutedEventArgs args)
{
    string spellingHints = string.Empty;
    // 尝试获取当前光标位置处的拼写错误。
    SpellingError error = txtData.GetSpellingError(txtData.CaretIndex);
    if (error != null)
    {
        // 构建拼写建议字符串。
        foreach (string s in error.Suggestions)
        {
            spellingHints += $"{s}\n";
        }
        // 显示建议并展开扩展器。
        lblSpellingHints.Content = spellingHints;
        expanderSpelling.IsExpanded = true;
    }
}
```

上述代码非常简单。你只需使用 `CaretIndex` 属性确定文本框中的当前光标位置，以提取 `SpellingError` 对象。如果该位置存在错误（即值不为 `null`），则使用命名恰当的 `Suggestions` 属性遍历建议列表。获取拼写错误单词的所有建议后，将数据连接到 `Expander` 中的 `Label`。

就是这样！仅需几行过程式代码（以及适量的 XAML），你就拥有了一个功能型文字处理器的雏形。理解控件命令有助于你为其增添更多亮点。

## 理解 WPF 命令

WPF 通过命令架构提供了对可视为控件无关事件的支持。典型的 .NET 事件在特定的基类中定义，并且只能由该类或其派生类使用。因此，普通的 .NET 事件与其定义的类紧密耦合。

相比之下，WPF 命令是独立于特定控件的事件类实体，并且在许多情况下，可以成功地应用于多种（看似无关的）控件类型。举例来说，WPF 支持复制、粘贴和剪切命令，你可以将这些命令应用于各种 UI 元素（例如菜单项、工具栏按钮和自定义按钮），以及键盘快捷键（例如 Ctrl+C 和 Ctrl+V）。

虽然其他 UI 工具包（例如 Windows Forms）为此类目的提供了标准事件，但使用它们通常会留下冗余且难以维护的代码。在 WPF 模型下，你可以使用命令作为替代方案。最终结果通常会产生更小、更灵活的代码库。

### 内置命令对象

WPF 附带了许多内置的控件命令，所有这些命令都可以配置关联的键盘快捷键（或其他输入手势）。从编程角度讲，WPF 命令是任何支持返回实现 `ICommand` 接口的对象的属性（通常称为 `Command`）的对象，如下所示：

```csharp
public interface ICommand
{
    // 当影响命令是否应执行的状态发生变化时发生。
    event EventHandler CanExecuteChanged;
    // 定义确定命令在其当前状态下是否可以执行的方法。
    bool CanExecute(object parameter);
    // 定义调用命令时要调用的方法。
    void Execute(object parameter);
}
```

WPF 提供了各种命令类，这些类开箱即用地公开了近 100 个命令对象。这些类定义了多个公开特定命令对象的属性，每个对象都实现了 `ICommand`。表 25-3 记录了一些可用的标准命令对象（请务必查阅 .NET Framework 4.7 SDK 文档以获取完整详细信息）。

**表 25-3. 内置 WPF 控件命令对象**

| WPF 类 | 命令对象 | 用途说明 |
| --- | --- | --- |
| `ApplicationCommands` | `Close`、`Copy`、`Cut`、`Delete`、`Find`、`Open`、`Paste`、`Save`、`SaveAs`、`Redo`、`Undo` | 各种应用程序级命令 |
| `ComponentCommands` | `MoveDown`、`MoveFocusBack`、`MoveLeft`、`MoveRight`、`ScrollToEnd`、`ScrollToHome` | UI 组件通用的各种命令 |
| `MediaCommands` | `BoostBase`、`ChannelUp`、`ChannelDown`、`FastForward`、`NextTrack`、`Play`、`Rewind`、`Select`、`Stop` | 各种媒体中心命令 |
| `NavigationCommands` | `BrowseBack`、`BrowseForward`、`Favorites`、`LastPage`、`NextPage`、`Zoom` | 与 WPF 导航模型相关的各种命令 |
| `EditingCommands` | `AlignCenter`、`CorrectSpellingError`、`DecreaseFontSize`、`EnterLineBreak`、`EnterParagraphBreak`、`MoveDownByLine`、`MoveRightByWord` | 与 WPF 文档 API 相关的各种命令 |

### 将命令连接到 Command 属性

如果你希望将任何 WPF 命令属性连接到支持 `Command` 属性的 UI 元素（例如 `Button` 或 `MenuItem`），你几乎不需要做什么工作。你可以通过更新当前菜单系统来了解如何操作，使其支持一个名为“编辑”的新顶级菜单项以及三个用于复制、粘贴和剪切文本数据的子项，如下所示：

请注意，“编辑”菜单上的每个子项都为其 `Command` 属性分配了一个值。这样做意味着菜单项会自动在菜单项 UI 中获得正确的名称和快捷键（例如，剪切操作为 Ctrl+C）；这也意味着应用程序现在无需任何过程式代码即可支持复制、剪切和粘贴操作！

如果你运行应用程序并选择一些文本，你可以直接使用新的菜单项。此外，你的应用程序还能够响应标准的右键单击操作，向用户显示相同的选项。

### 将命令连接到任意操作

如果你希望将命令对象连接到任意（特定于应用程序的）事件，则需要使用过程式代码。这样做并不复杂，但确实比在 XAML 中需要更多的逻辑。例如，假设你希望整个窗口响应 F1 键，以便最终用户按下此键时，将激活关联的帮助系统。另外，假设主窗口的代码文件定义了一个名为 `SetF1CommandBinding()` 的新方法，你在构造函数中调用 `InitializeComponent()` 之后调用该方法。

```csharp
public MainWindow()
{
    InitializeComponent();
    SetF1CommandBinding();
}
```

这个新方法将以编程方式创建一个新的 `CommandBinding` 对象，当你需要将命令对象绑定到应用程序中的给定事件处理程序时，可以使用该对象。在这里，你将 `CommandBinding` 对象配置为与 `ApplicationCommands.Help` 命令一起运行，该命令会自动感知 F1 键：

```csharp
private void SetF1CommandBinding()
{
    CommandBinding helpBinding = new CommandBinding(ApplicationCommands.Help);
    helpBinding.CanExecute += CanHelpExecute;
    helpBinding.Executed += HelpExecuted;
    CommandBindings.Add(helpBinding);
}
```

大多数 `CommandBinding` 对象都需要处理 `CanExecute` 事件（该事件允许你根据程序运行情况指定命令是否可执行）和 `Executed` 事件（该事件用于编写命令执行后应触发的逻辑）。请将以下事件处理程序添加到你的 `Window` 派生类型中（注意每个方法的格式，需符合相关委托的要求）：

```
private void CanHelpExecute(object sender, CanExecuteRoutedEventArgs e)
{
    // 此处，若想阻止命令执行，可将 CanExecute 设为 false。
    e.CanExecute = true;
}
private void HelpExecuted(object sender, ExecutedRoutedEventArgs e)
{
    MessageBox.Show("看，其实没那么难。只需输入一些内容！", "帮助");
}
```

在上述代码片段中，你实现了 `CanHelpExecute()` 方法，使其始终允许 F1 帮助启动；只需返回 `true` 即可实现。然而，如果存在某些不应显示帮助系统的情况，你可以据此判断并在必要时返回 `false`。你在 `HelpExecuted()` 中显示的“帮助系统”仅是一个消息框。此时，你可以运行应用程序。当按下键盘上的 F1 键时，你将看到消息框弹出。

## 使用打开和保存命令

为了完善当前示例，你将添加功能，将文本数据保存到外部文件，并打开 `*.txt` 文件进行编辑。如果你想走繁琐的路线，可以手动添加编程逻辑，根据 `TextBox` 中是否包含数据来启用或禁用新的菜单项。但同样，你可以使用命令来减轻负担。

首先，更新代表顶层“文件”菜单的 `MenuItem` 元素，添加两个使用 `Save` 和 `Open` `ApplicationCommands` 对象的新子菜单：

再次提醒，所有命令对象都实现了 `ICommand` 接口，该接口定义了两个事件（`CanExecute` 和 `Executed`）。现在，你需要启用整个窗口，以便它能检查当前是否适合触发这些命令；如果适合，你可以定义一个事件处理程序来执行自定义代码。

为此，你需要填充窗口维护的 `CommandBindings` 集合。在 XAML 中执行此操作需要使用属性元素语法来定义 `Window.CommandBindings` 作用域，并在其中放置两个 `CommandBinding` 定义。按如下方式更新你的 `Window`：

```
...
```

现在，在 XAML 编辑器中右键单击每个 `Executed` 和 `CanExecute` 属性，然后选择“导航到事件处理程序”菜单选项。正如你可能从第 24 章中回忆的那样，这将自动为事件生成存根代码。此时，你应在窗口的 C# 代码文件中拥有四个空处理程序。

`CanExecute` 事件处理程序的实现将通过设置传入的 `CanExecuteRoutedEventArgs` 对象的 `CanExecute` 属性，告知窗口可以随时触发相应的 `Executed` 事件。

```
private void OpenCmdCanExecute(object sender, CanExecuteRoutedEventArgs e)
{
    e.CanExecute = true;
}
private void SaveCmdCanExecute(object sender, CanExecuteRoutedEventArgs e)
{
    e.CanExecute = true;
}
```

相应的 `Executed` 处理程序执行实际工作，显示打开和保存对话框；它们还将 `TextBox` 中的数据发送到文件。首先，确保将 `System.IO` 和 `Microsoft.Win32` 命名空间导入到你的代码文件中。以下完成的代码非常直接：

```
private void OpenCmdExecuted(object sender, ExecutedRoutedEventArgs e)
{
    // 创建一个打开文件对话框，仅显示文本文件。
    var openDlg = new OpenFileDialog { Filter = "文本文件 |*.txt"};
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
    var saveDlg = new SaveFileDialog { Filter = "文本文件 |*.txt"};
    // 他们点击了“确定”按钮吗？
    if (true == saveDlg.ShowDialog())
    {
        // 将 TextBox 中的数据保存到指定文件。
        File.WriteAllText(saveDlg.FileName, txtData.Text);
    }
}
```

> **注意**
>
> 第 30 章将更深入地探讨 WPF 命令系统。届时，你将基于 `ICommand` 以及 `RelayCommands` 创建自定义命令。

至此，本示例以及你对 WPF 控件的初步了解就结束了。在这里，你学习了如何使用基本命令、菜单系统、状态栏、工具栏、嵌套面板以及一些基本的 UI 控件，例如 `TextBox` 和 `Expander`。下一个示例将使用一些更特殊的控件，同时研究几个重要的 WPF 服务。

#### 源代码

你可以在第 `25` 章的子目录中找到 MyWordPad 项目。

## 理解路由事件

你可能注意到了前面代码示例中的 `RoutedEventArgs` 参数，而不是 `EventArgs`。路由事件模型是对标准 CLR 事件模型的改进，旨在确保事件能够以适合 XAML 对象树描述的方式进行处理。假设你有一个名为 `WPFRoutedEvents` 的新 WPF 应用程序项目。现在，通过添加以下定义了复杂内容的 `Button` 控件来更新初始窗口的 XAML 描述：

```
<Button Click="btnClickMe_Clicked">
    <StackPanel>
        <Ellipse Fill="Green" Width="50" Height="50"/>
        <Label>花哨按钮！</Label>
        <Ellipse Fill="Yellow" Width="50" Height="50"/>
    </StackPanel>
</Button>
```

请注意，在 `Button` 的起始定义中，你通过指定事件触发时要调用的方法名称来处理 `Click` 事件。`Click` 事件使用 `RoutedEventHandler` 委托，该委托期望的事件处理程序以 `object` 作为第一个参数，以 `System.Windows.RoutedEventArgs` 作为第二个参数。按如下方式实现此处理程序：

```
public void btnClickMe_Clicked(object sender, RoutedEventArgs e)
{
    // 按钮被点击时执行某些操作。
    MessageBox.Show("点击了按钮");
}
```

如果你运行应用程序，无论点击按钮内容的哪个部分（绿色 `Ellipse`、黄色 `Ellipse`、`Label` 或 `Button` 表面），都会看到此消息框显示。这是一件好事。想象一下，如果你必须为每个子元素处理 `Click` 事件，WPF 事件处理将会变得多么繁琐。不仅为 `Button` 的每个方面创建单独的事件处理程序需要大量劳动，而且最终还会产生一些难以维护的糟糕代码。

值得庆幸的是，WPF 路由事件会自动确保无论点击按钮的哪个部分，都会调用你的单个 `Click` 事件处理程序。简而言之，路由事件模型会自动将事件沿对象树向上（或向下）传播，寻找合适的处理程序。

具体来说，路由事件可以使用三种路由策略。如果事件从起源点向上移动到对象树中的其他定义范围，则该事件被称为**冒泡事件**。相反，如果事件从最外层元素（例如 `Window`）向下移动到起源点，则该事件被称为**隧道事件**。最后，如果事件仅由起源元素引发和处理（这可以描述为普通的 CLR 事件），则被称为**直接事件**。

### 路由冒泡事件的作用

在当前示例中，如果用户点击内部的黄色椭圆，`Click` 事件会向外冒泡到下一级作用域（`Canvas`），然后到 `StackPanel`，最后到达 `Button`，在那里处理 `Click` 事件处理程序。类似地，如果用户点击 `Label`，事件会冒泡到 `StackPanel`，然后最终到达 `Button` 元素。

鉴于这种路由冒泡事件模式，您无需担心为复合控件的所有成员注册特定的 `Click` 事件处理程序。但是，如果您希望对同一对象树中的多个元素执行自定义点击逻辑，也可以这样做。

举例来说，假设您需要以独特的方式处理`outerEllipse`控件的点击。首先，处理此子元素的`MouseDown`事件（图形化渲染的类型，如`Ellipse`，不支持`Click`事件；但它们可以通过`MouseDown`、`MouseUp`等监视鼠标按钮活动）。

```
Fancy Button!
```

然后实现一个适当的事件处理程序，出于演示目的，该处理程序将简单地更改主窗口的`Title`属性，如下所示：

```
public void outerEllipse_MouseDown(object sender, MouseButtonEventArgs e)
{
    // Change title of window.
    this.Title = "You clicked the outer ellipse!";
}
```

这样，您现在可以根据最终用户点击的位置（即外椭圆和按钮作用域内的其他所有位置）采取不同的操作。

## 注意

路由冒泡事件始终从起点移动到下一个定义的作用域。因此，在此示例中，如果您点击`innerEllipse`对象，事件将冒泡到`Canvas`，而不是`outerEllipse`，因为它们都是`Canvas`作用域内的`Ellipse`类型。

### 继续或停止冒泡

当前，如果用户点击`outerEllipse`对象，它将触发为此`Ellipse`对象注册的`MouseDown`事件处理程序，此时事件会冒泡到按钮的`Click`事件。如果您想通知 WPF 停止向上冒泡对象树，可以将`EventArgs`参数的`Handled`属性设置为`true`，如下所示：

```
public void outerEllipse_MouseDown(object sender, MouseButtonEventArgs e)
{
    // Change title of window.
    this.Title = "You clicked the outer ellipse!";
    // Stop bubbling!
    e.Handled = true;
}
```

在这种情况下，您会发现窗口的标题已更改，但不会看到由`Button`的`Click`事件处理程序显示的`MessageBox`。简而言之，路由冒泡事件使得复杂的内容组既可以作为单个逻辑元素（例如`Button`）运行，也可以作为离散项（例如`Button`内的`Ellipse`）运行。

### 路由隧道事件的作用

严格来说，路由事件可以是冒泡的（如上所述），也可以是隧道式的。隧道事件（所有都以`Preview`前缀开头——例如`PreviewMouseDown`）从最顶层的元素向下钻取到对象树的内部作用域。总的来说，WPF 基类库中的每个冒泡事件都与一个相关的隧道事件配对，该隧道事件在冒泡对应事件之前触发。例如，在冒泡`MouseDown`事件触发之前，隧道`PreviewMouseDown`事件会先触发。

处理隧道事件看起来就像处理任何其他事件一样；只需在 XAML 中分配事件处理程序名称（或者，如果需要，在代码文件中使用相应的 C#事件处理语法），然后在代码文件中实现处理程序。为了说明隧道事件和冒泡事件的相互作用，首先为`outerEllipse`对象处理`PreviewMouseDown`事件，如下所示：

```
接下来，通过更新每个事件处理程序（针对所有对象），使用传入的事件`args`对象将当前事件的数据追加到名为`mouseActivity`的`string`成员变量中，从而改造当前的 C#类定义。这将允许您观察后台触发的事件流。

```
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
        MessageBox.Show(_mouseActivity, "Your Event Info");
        // Clear string for next round.
        _mouseActivity = "";
    }

    private void AddEventInfo(object sender, RoutedEventArgs e)
    {
        _mouseActivity += string.Format(
            "{0} sent a {1} event named {2}.\n", sender,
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

请注意，您没有停止任何事件处理程序的事件冒泡。如果您运行此应用程序，您将看到根据您点击按钮的位置显示一个独特的消息框。图 25-15 显示了点击外部`Ellipse`对象的结果。

![A340876_8_En_25_Fig15_HTML.jpg](img/A340876_8_En_25_Fig15_HTML.jpg)

**图 25-15.** 先隧道，后冒泡

那么，为什么 WPF 事件通常成对出现（一个隧道和一个冒泡）？答案是，通过预览事件，您可以在冒泡对应事件触发之前执行任何特殊逻辑（数据验证、禁用冒泡操作等）。例如，假设您有一个`TextBox`，它应该只包含数字数据。您可以处理`PreviewKeyDown`事件，如果发现用户输入了非数字数据，您可以通过将`Handled`属性设置为`true`来取消冒泡事件。

正如您所料，当您构建包含自定义事件的自定义控件时，您可以以这样一种方式编写事件，使其能够通过 XAML 树冒泡（或隧道）。出于本章的目的，我将不讨论如何构建自定义路由事件（然而，该过程与构建自定义依赖属性并没有太大不同）。如果您感兴趣，请查看.NET Framework 4.7 SDK 文档中的“路由事件概述”主题。您将在其中找到许多教程，帮助您入门。

**源代码**

您可以在`Chapter 25`子目录中找到`WPFRoutedEvents`项目。

## 深入了解 WPF API 和控件

本章的其余部分将让您有机会使用 Visual Studio 构建一个新的 WPF 应用程序。目标是创建一个包含一组选项卡的`TabControl`小部件的 UI。每个选项卡将展示一些新的 WPF 控件和您可能希望在软件项目中使用的有趣 API。在此过程中，您还将了解 Visual Studio WPF 设计器的其他功能。

### 使用 TabControl

首先，创建一个名为`WpfControlsAndAPIs`的新 WPF 应用程序。如前所述，您的初始窗口将包含一个带有三个不同选项卡的`TabControl`，每个选项卡展示一组相关的控件和/或 WPF API。将窗口的`Width`更新为 800，`Height`更新为 350。

在 Visual Studio 工具箱中找到`TabControl`控件，将一个拖放到您的设计器上，并将标记更新为以下内容：

您会注意到自动获得了两个选项卡项。要添加其他选项卡，您只需右键单击“文档大纲”窗口中的`TabControl`节点，然后选择“添加`TabItem`”菜单选项（您也可以右键单击设计器上的`TabControl`来激活相同的菜单选项），或者直接在 XAML 编辑器中开始键入。使用任一方法再添加一个选项卡。

现在，通过 XAML 编辑器更新每个 `TabItem` 控件，并修改每个选项卡的 `Header` 属性，将它们分别命名为 `Ink API`、`Data Binding` 和 `DataGrid`。此时，你的窗口设计器应如图 25-16 所示。

![A340876_8_En_25_Fig16_HTML.jpg](img/A340876_8_En_25_Fig16_HTML.jpg)

**图 25-16.** 选项卡系统的初始布局

请注意，当你选择某个选项卡进行编辑时，该选项卡会成为活动选项卡，你可以通过从工具箱窗口拖放控件来设计该选项卡。现在你已经定义了核心的 `TabControl`，接下来可以逐个选项卡地完善细节，并在此过程中学习 WPF API 的更多功能。

### 构建 Ink API 选项卡

第一个选项卡将用于展示 WPF 数字墨迹 API 的整体作用，该 API 允许你轻松地将绘图功能集成到程序中。当然，应用程序并不一定需要是绘图应用；你可以将此 API 用于多种用途，包括捕获手写输入。

> **注意：** 在本章剩余的大部分内容（以及接下来的 WPF 章节）中，我将直接编辑 XAML，而不是使用各种窗口。虽然拖放控件可以工作，但布局往往不是你想要的（Visual Studio 会根据你放置控件的位置添加边距和内边距），而且你最终还是要花大量时间清理 XAML。

首先，将 Ink API `TabItem` 下的 `Grid` 标签改为 `StackPanel`，并添加一个结束标签（确保从开始标签中移除 `"/"`）。你的标记应如下所示：

#### 设计工具栏

添加一个新的 `ToolBar` 控件（使用 XAML 编辑器），命名为 `InkToolbar`，高度设置为 `60`。

在 `Border` 控件内的 `WrapPanel` 中添加三个 `RadioButton` 控件，如下所示：

当 `RadioButton` 控件未放置在父面板控件中时，它的 UI 将与 `Button` 控件完全相同！这就是为什么我将 `RadioButton` 控件包裹在 `WrapPanel` 中。

接下来，添加一个 `Separator`，然后添加一个 `Width` 为 175、`Margin` 为 10,0,0,0 的 `ComboBox`。添加三个 `ComboBoxItem` 标签，内容分别为 `Red`、`Green` 和 `Blue`，并在整个 `ComboBox` 之后添加另一个 `Separator` 控件，如下所示：

#### RadioButton 控件

在此示例中，你希望这三个 `RadioButton` 控件互斥。在其他 GUI 框架中，要确保一组相关控件（如单选按钮）互斥，需要将它们放在同一个组框中。在 WPF 中则无需如此。相反，你只需将它们全部分配到同一个组名即可。这很有用，因为相关项不需要物理上集中在同一区域，而是可以位于窗口中的任何位置。

`RadioButton` 类包含一个 `IsChecked` 属性，当最终用户单击 UI 元素时，该属性会在 `true` 和 `false` 之间切换。此外，`RadioButton` 还提供了两个事件（`Checked` 和 `Unchecked`），你可以使用它们来拦截此状态变化。

#### 添加保存、加载和删除按钮

`ToolBar` 控件中的最后几个控件将是一个包含三个 `Button` 控件的 `Grid`。在最后一个 `Separator` 控件之后添加以下标记：

#### 添加 InkCanvas 控件

`TabControl` 的最后一个控件是 `InkCanvas` 控件。在结束的 `ToolBar` 标签之后、结束的 `StackPanel` 标签之前添加以下标记，如下所示：

### 预览窗口

此时，你可以测试程序了，按 F5 键即可。你现在应该看到三个互斥的单选按钮、一个包含三个选项的组合框以及三个按钮（见图 25-17）。

![A340876_8_En_25_Fig17_HTML.jpg](img/A340876_8_En_25_Fig17_HTML.jpg)

**图 25-17.** Ink API 选项卡的完整布局

### 处理 Ink API 选项卡的事件

Ink API 选项卡的下一步是处理每个 `RadioButton` 控件的 `Click` 事件。正如你在本书的其他 WPF 项目中所做的那样，只需单击 Visual Studio 属性编辑器的闪电图标即可输入事件处理程序的名称。使用此方法，将每个按钮的 `Click` 事件路由到同一个处理程序，命名为 `RadioButtonClicked`。处理完所有三个 `Click` 事件后，使用名为 `ColorChanged` 的处理程序处理 `ComboBox` 的 `SelectionChanged` 事件。完成后，你应该得到以下 C# 代码：

```csharp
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

### 向工具箱添加控件

你通过直接编辑 XAML 添加了 `InkCanvas` 控件。如果你想使用 UI 添加它，Visual Studio 工具箱默认不会显示所有可能的 WPF 组件。但你可以更新工具箱中显示的项。

为此，右键单击工具箱区域中的任意位置，然后选择“选择项”菜单选项。稍等片刻后，你将看到可以添加到工具箱的组件列表。就你的目的而言，你需要添加 `InkCanvas` 控件（见图 25-18）。

![A340876_8_En_25_Fig18_HTML.jpg](img/A340876_8_En_25_Fig18_HTML.jpg)

图 25-18. 向 Visual Studio 工具箱添加新组件

### InkCanvas 控件

只需添加 `InkCanvas` 即可在窗口中启用绘图功能。你可以使用鼠标，或者如果你有支持触摸的设备，也可以使用手指或数位笔。运行应用程序并在框中绘图（见图 25-19）。

![A340876_8_En_25_Fig19_HTML.jpg](img/A340876_8_En_25_Fig19_HTML.jpg)

图 25-19. 运行中的 `InkCanvas`

`InkCanvas` 不仅能绘制鼠标（或触控笔）笔划，还支持多种独特的编辑模式，这些模式由 `EditingMode` 属性控制。你可以将 `InkCanvasEditingMode` 枚举中的任何值分配给此属性。在此示例中，你感兴趣的是 `Ink` 模式（这是你刚刚看到的默认选项）、`Select` 模式（允许用户用鼠标选择一个区域以移动或调整大小）以及 `EraseByStroke` 模式（将删除之前的鼠标笔划）。

> **注意：** 笔划是在一次鼠标按下/鼠标松开操作期间进行的渲染。`InkCanvas` 将所有笔划存储在 `StrokeCollection` 对象中，你可以使用 `Strokes` 属性访问该对象。

使用以下逻辑更新你的 `RadioButtonClicked()` 处理程序，该逻辑根据选中的 `RadioButton` 将 `InkCanvas` 置于正确的模式：

```csharp
private void RadioButtonClicked(object sender, RoutedEventArgs e)
{
    // 根据发送事件的按钮，将 InkCanvas 置于独特的操作模式。
    switch((sender as RadioButton)?.Content.ToString())
    {
        // 这些字符串必须与每个 RadioButton 的 Content 值相同。
        case "Ink Mode!":
            this.MyInkCanvas.EditingMode = InkCanvasEditingMode.Ink;
            break;
        case "Erase Mode!":
            this.MyInkCanvas.EditingMode = InkCanvasEditingMode.EraseByStroke;
            break;
        case "Select Mode!":
            this.MyInkCanvas.EditingMode = InkCanvasEditingMode.Select;
            break;
    }
}
```

此外，在窗口的构造函数中将模式默认设置为 `Ink`。同时，为 `ComboBox` 设置一个默认选择（有关此控件的更多详细信息，请参见下一节），如下所示：

```csharp
public MainWindow()
{
    this.InitializeComponent();
    // 默认处于墨迹模式。
    this.MyInkCanvas.EditingMode = InkCanvasEditingMode.Ink;
    this.inkRadio.IsChecked = true;
    this.comboColors.SelectedIndex = 0;
}
```

现在按 `F5` 再次运行程序。进入墨迹模式并绘制一些数据。接着，进入擦除模式，移除之前输入的鼠标笔划（你会注意到鼠标图标自动变为橡皮擦形状）。最后，进入选择模式，用鼠标作为套索选中一些笔划。

圈选项目后，你可以在画布上移动它并调整其尺寸。图 25-20 展示了你的编辑模式的实际效果。

![A340876_8_En_25_Fig20_HTML.jpg](img/A340876_8_En_25_Fig20_HTML.jpg)

图 25-20. 运行中的 `InkCanvas` 及其编辑模式！

### ComboBox 控件

填充 `ComboBox` 控件（或 `ListBox`）后，有三种方法可以确定所选项目。首先，如果要查找所选项目的数值索引，可以使用 `SelectedIndex` 属性（该属性从零开始；值为 `-1` 表示未选择）。其次，如果要获取列表中被选中的对象，`SelectedItem` 属性可以满足需求。第三，`SelectedValue` 允许你获取所选对象的值（通常通过调用 `ToString()` 获得）。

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

现在回想一下，`ComboBox` 包含一个 `ComboBoxItems` 集合。如果查看生成的 XAML，你会看到以下定义：

当你调用 `SelectedItem` 时，会获取选中的 `ComboBoxItem`，它被存储为通用的 `Object`。将 `Object` 转换为 `ComboBoxItem` 后，你提取出 `Content` 的值，该值将是字符串 `Red`、`Green` 或 `Blue`。然后使用便捷的 `ColorConverter` 工具类将此 `string` 转换为 `Color` 对象。现在再次运行程序。你应该能够在渲染图像时切换颜色。

请注意，`ComboBox` 和 `ListBox` 控件也可以包含复杂内容，而不仅仅是文本数据列表。你可以通过打开窗口的 XAML 编辑器并更改 `ComboBox` 的定义来了解一些可能的功能，使其包含一组 `StackPanel` 元素，每个元素包含一个 `Ellipse` 和一个 `Label`（注意 `ComboBox` 的 `Width` 为 `175`）。

请注意，每个 `StackPanel` 都为其 `Tag` 属性赋值，这是一种简单、快速且方便的方法，用于发现用户选择了哪一组项目（有更好的方法，但目前这样就可以了）。经过此调整，你需要像这样更改 `ColorChanged()` 方法的实现：

```csharp
private void ColorChanged(object sender, SelectionChangedEventArgs e)
{
    // 获取所选 StackPanel 的 Tag。
    string colorToUse = (this.comboColors.SelectedItem
    as StackPanel).Tag.ToString();
    ...
}
```

现在再次运行程序，并留意你独特的 `ComboBox`（见图 25-21）。

![A340876_8_En_25_Fig21_HTML.jpg](img/A340876_8_En_25_Fig21_HTML.jpg)

**图 25-21.** 得益于 WPF 内容模型的自定义 `ComboBox`

## 保存、加载和清除 InkCanvas 数据

### 最后一个选项卡：保存、加载和清除数据

本选项卡的最后部分将让你能够保存和加载画布数据，并通过为工具栏中的按钮添加事件处理程序来清除所有内容。通过为按钮添加点击事件的标记来更新 XAML，如下所示：

接下来，将 `System.IO` 和 `System.Windows.Ink` 命名空间导入到你的代码文件中。实现处理程序，如下所示：

```csharp
private void SaveData(object sender, RoutedEventArgs e)
{
    // 将 InkCanvas 上的所有数据保存到本地文件。
    using (FileStream fs = new FileStream("StrokeData.bin", FileMode.Create))
    {
        this.MyInkCanvas.Strokes.Save(fs);
        fs.Close();
    }
}

private void LoadData(object sender, RoutedEventArgs e)
{
    // 从文件填充 StrokeCollection。
    using(FileStream fs = new FileStream("StrokeData.bin", FileMode.Open, FileAccess.Read))
    {
        StrokeCollection strokes = new StrokeCollection(fs);
        this.MyInkCanvas.Strokes = strokes;
    }
}

private void Clear(object sender, RoutedEventArgs e)
{
    // 清除所有笔触。
    this.MyInkCanvas.Strokes.Clear();
}
```

现在，你应该能够将数据保存到文件、从文件加载数据，并清除 `InkCanvas` 中的所有数据。这完成了 `TabControl` 的第一个选项卡，也结束你对 WPF 数字墨迹 API 的探究。可以肯定的是，这项技术还有更多内容可讲；不过，如果你感兴趣，你现在应该处于一个有利的位置，可以进一步深入研究这个主题。接下来，你将学习如何使用 WPF 数据绑定。

## 介绍 WPF 数据绑定模型

控件通常是各种数据绑定操作的目标。简单来说，数据绑定是将控件属性连接到可能在应用程序生命周期内发生变化的数据值的行为。这样做可以让用户界面元素显示代码中变量的状态。例如，你可以使用数据绑定来完成以下操作：

*   根据给定对象的布尔属性选中一个 `CheckBox` 控件
*   在 `DataGrid` 对象中显示来自关系数据库表的数据
*   将一个 `Label` 连接到一个表示文件夹中文件数量的整数

当你使用 WPF 内置的数据绑定引擎时，必须注意绑定操作的源和目标之间的区别。正如你所料，数据绑定操作的源是数据本身（例如，布尔属性或关系数据），而目标（Target）是使用数据内容的 UI 控件属性（例如，`CheckBox` 或 `TextBox` 控件上的属性）。

除了绑定到传统数据之外，WPF 还支持元素绑定，如前几个示例所述。这意味着你可以（例如）根据复选框的选中属性来绑定属性的可见性。你当然可以在 WinForms 中做到这一点，但必须通过代码来实现。WPF 框架提供了一个丰富的数据绑定生态系统，几乎可以完全在标记中处理。这也使你能够确保如果源或目标的值发生变化，它们能够保持同步。

## 构建数据绑定选项卡

使用文档大纲编辑器，将第二个选项卡的 `Grid` 更改为 `StackPanel`。现在，使用 Visual Studio 的工具箱和属性编辑器构建以下初始布局：

请注意，`ScrollBar` 对象（此处命名为 `mySB`）已配置了介于 `1` 和 `100` 之间的范围。目标是确保当你重新定位滚动条的滑块（或单击左/右箭头）时，`Label` 会自动更新为当前值。当前，`Label` 控件的 `Content` 属性设置为值 `"0"`；但是，你将通过数据绑定操作来更改它。

### 建立数据绑定

在 XAML 中定义绑定的关键要素是 `{Binding}` 标记扩展。虽然你可以通过 Visual Studio 定义绑定，但直接在标记中定义也同样简单。将名为 `labelSBThumb` 的 `Label` 的 `Content` 属性编辑为以下内容：

```xaml
<Label Content="{Binding ElementName=mySB, Path=Value}" />
```

请注意分配给 `Label` 的 `Content` 属性的值。`{Binding}` 语句表示一个数据绑定操作。`ElementName` 值代表数据绑定操作的源（`ScrollBar` 对象），而 `Path` 指示要绑定的属性，在本例中是滚动条的 `Value`。

如果你再次运行程序，你会发现当你移动滑块时，标签的内容会根据滚动条的值进行更新！

### DataContext 属性

你可以使用另一种格式在 XAML 中定义数据绑定操作，通过显式地将 `DataContext` 属性设置为绑定操作的源，来分解 `{Binding}` 标记扩展指定的值，如下所示：

```xaml
<StackPanel DataContext="{Binding ElementName=mySB}">
    <Label Content="{Binding Path=Value}" />
</StackPanel>
```

在当前示例中，如果你以这种方式修改标记，输出将是相同的。鉴于此，你可能会想知道何时需要显式设置 `DataContext` 属性。这样做很有用，因为子元素可以在标记树中继承其值。

通过这种方式，你可以轻松地为一系列控件设置相同的数据源，而不必向多个控件重复一堆冗余的 `"{Binding ElementName=X, Path=Y}"` XAML 值。例如，假设你向此选项卡的 `StackPanel` 添加了以下新的 `Button`（稍后你会明白它为什么这么大）：

```xaml
<Button x:Name="myButton" FontSize="{Binding ElementName=mySB, Path=Value}" Content="Click Me!" />
```

你可以使用 Visual Studio 为多个控件生成数据绑定，但不如尝试使用 XAML 编辑器手动输入修改后的标记，如下所示：

```xaml
<StackPanel DataContext="{Binding ElementName=mySB}">
    <Label Content="{Binding Path=Value}" />
    <Button x:Name="myButton" FontSize="{Binding Path=Value}" Content="Click Me!" />
</StackPanel>
```

在这里，你直接在 `StackPanel` 上设置了 `DataContext` 属性。因此，当你移动滑块时，你不仅会看到 `Label` 上的当前值，还会看到 `Button` 的字体大小根据相同的值相应地增大和缩小（图 25-22 显示了一种可能的输出）。

![A340876_8_En_25_Fig22_HTML.jpg](img/A340876_8_En_25_Fig22_HTML.jpg)

**图 25-22.** 将 `ScrollBar` 值绑定到 `Label` 和 `Button`

### 格式化绑定的数据

`ScrollBar` 类型使用 `double` 来表示滑块的值，而不是预期的整数（例如，整数）。因此，当你拖动滑块时，你会发现 `Label` 中显示了各种浮点数（例如，61.0576923076923）。最终用户会觉得这相当不直观，因为他们很可能期望看到整数（例如，61、62 和 63）。

如果你想格式化数据，可以添加一个 `ContentStringFormat` 属性，传入一个自定义字符串和一个 .NET 格式说明符，如下所示：

```xaml
<Label Content="{Binding ElementName=mySB, Path=Value}" ContentStringFormat="{}{0:N0}" />
```

如果格式规范中没有文本，那么你需要以一对空的花括号开头，这是 XAML 的转义序列。这可以让处理器知道接下来的字符是字面量，而不是绑定语句。以下是更新后的 XAML：

```xaml
```

<Label Content="{Binding ElementName=mySB, Path=Value}" ContentStringFormat="{}{0:N0}" />

> **注意：** 如果你正在绑定控件的 `Text` 属性，可以直接在绑定语句中添加一个 `StringFormat` 名称-值对。它只需要对 `Content` 属性单独设置。

## 使用 IValueConverter 进行数据转换

如果你需要做的不仅仅是格式化数据，你可以创建一个自定义类，实现 `System.Windows.Data` 命名空间中的 `IValueConverter` 接口。该接口定义了两个成员，允许你执行与目标和源之间的转换（在双向数据绑定的情况下）。定义此类后，你可以使用它来进一步限定数据绑定操作的处理。

你可以使用值转换器在 `Label` 控件中显示整数，而不是使用格式属性。为此，向项目类中添加一个名为 `MyDoubleConverter` 的新类。接下来，添加以下内容：

```csharp
class MyDoubleConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter, System.Globalization.CultureInfo culture)
    {
        // 将 double 转换为 int。
        double v = (double)value;
        return (int)v;
    }
    public object ConvertBack(object value, Type targetType, object parameter, System.Globalization.CultureInfo culture)
    {
        // 此处无需担心“双向”绑定，因此直接返回值。
        return value;
    }
}
```

当值从源（`ScrollBar`）传递到目标（`TextBox`的`Text`属性）时，会调用`Convert()`方法。你会收到许多传入参数，但在此转换中只需操作传入的`object`，即当前`double`的值。你可以使用此类型将类型转换为整数并返回新数字。

当值从目标传递到源时（如果启用了双向绑定模式），会调用`ConvertBack()`方法。此处只需直接返回值。这样做可以让你在`TextBox`中输入浮点数值（例如`99.9`），当用户通过 Tab 键移出控件时，该值会自动转换为整数值（例如`99`）。这种“免费”转换之所以发生，是因为在调用`ConvertBack()`之后，`Convert()`方法会再次被调用。如果你只是从`ConvertBack()`返回`null`，绑定就会看起来不同步，因为文本框仍会显示浮点数。

要在标记中使用此转换器，首先需要创建一个本地资源，代表你刚刚构建的自定义类。不必担心添加资源的机制；接下来的几章将深入探讨这个主题。在开头的`Window`标签之后添加以下内容：

接下来，将`Label`控件的绑定语句更新为以下内容：

现在运行应用时，你只会看到整数。

## 在代码中建立数据绑定

你也可以在代码中注册数据转换类。首先清理数据绑定选项卡中`Label`控件的当前定义，使其不再使用`{Binding}`标记扩展。

确保引入了`System.Windows.Data`的 using 指令；然后在窗口的构造函数中，调用一个名为`SetBindings()`的新私有辅助函数。在此方法中添加以下代码（并确保从构造函数中调用它）：

```csharp
private void SetBindings()
{
    // 创建一个 Binding 对象。
    Binding b = new Binding();
    // 注册转换器、源和路径。
    b.Converter = new MyDoubleConverter();
    b.Source = this.mySB;
    b.Path = new PropertyPath("Value");
    // 在 Label 上调用 SetBinding 方法。
    this.labelSBThumb.SetBinding(Label.ContentProperty, b);
}
```

此函数中可能看起来有点奇怪的部分是对`SetBinding()`的调用。注意第一个参数调用了`Label`类中名为`ContentProperty`的静态只读字段。正如你将在本章后面学到的，你正在指定一个所谓的依赖属性。目前只需知道，当你在代码中设置绑定时，第一个参数几乎总是要求你指定需要绑定的类名（此处为`Label`），然后调用带有`Property`后缀的底层属性。无论如何，运行应用程序表明`Label`只输出整数。

## 构建 DataGrid 选项卡

前面的数据绑定示例演示了如何配置两个（或更多）控件参与数据绑定操作。虽然这很有帮助，但也可以绑定来自 XML 文件、数据库数据和内存中对象的数据。为了完成此示例，你将设计选项卡控件的最后一个选项卡，使其显示从`AutoLot`数据库的`Inventory`表获取的数据。

与其他选项卡一样，首先将当前的`Grid`更改为`StackPanel`。通过使用 Visual Studio 直接更新 XAML 来执行此操作。现在在新的`StackPanel`中定义一个名为`gridInventory`的`DataGrid`控件，如下所示：

使用 NuGet 包管理器将 Entity Framework 添加到项目中。接下来，右键单击解决方案，选择“添加”➤“现有项目”，然后添加第 22 章中的 AutoLotDAL 项目。从 WpfControlsAndAPIs 项目添加对`AutoLotDAL`项目的引用。将连接字符串添加到`App.config`文件中。我的连接字符串如下：

打开窗口的代码文件，添加一个名为`ConfigureGrid()`的最终辅助函数；确保从构造函数中调用它。假设你确实导入了`AutoLotDAL`命名空间，只需添加几行代码，如下所示：

```csharp
using AutoLotDAL.Repos;

private void ConfigureGrid()
{
    using (var repo = new InventoryRepo())
    {
        // 构建一个 LINQ 查询，从 Inventory 表中获取一些数据。
        gridInventory.ItemsSource =
            repo.GetAll().Select(x => new { x.Id, x.Make, x.Color, x.PetName });
    }
}
```

LINQ 查询创建了一个新的匿名对象，排除了`Timestamp`属性，因为用户看到该字段没有任何价值。如果运行项目，你会看到数据填充到网格中。如果你想让网格更花哨一些，可以使用 Visual Studio 的“属性”窗口编辑网格，使其更具吸引力。

至此，当前示例结束。在后续章节中，你将看到其他一些控件的实际应用；不过，此时你应该已经熟悉了在 Visual Studio 中构建 UI 以及手动使用 XAML 和 C# 代码的过程。

### 源代码

你可以在第 `25` 章的子目录中找到 `WpfControlsAndAPIs` 项目。

## 理解依赖属性的作用

与任何 .NET API 一样，WPF 在其实现中使用了 .NET 类型系统的每个成员（类、结构、接口、委托、枚举）以及每个类型成员（属性、方法、事件、常量数据、只读字段等）。然而，WPF 还支持一种独特的编程概念，称为依赖属性。

与“普通”的 .NET 属性（在 WPF 文献中通常称为 CLR 属性）一样，依赖属性可以使用 XAML 声明式设置，也可以在代码文件中以编程方式设置。此外，依赖属性（与 CLR 属性一样）最终用于封装类的数据字段，并且可以配置为只读、只写或读写。

更有趣的是，在几乎所有情况下，你都不会意识到自己实际上设置（或访问）的是依赖属性而不是 CLR 属性！例如，WPF 控件从`FrameworkElement`继承的`Height`和`Width`属性，以及从`ControlContent`继承的`Content`成员，实际上都是依赖属性。

鉴于所有这些相似之处，为什么 WPF 要为这样一个熟悉的概念定义一个新术语呢？答案在于依赖属性在类中的实现方式。稍后你将看到一个编码示例；但从高层次来看，所有依赖属性都是按以下方式创建的：

- 首先，定义依赖属性的类必须在其继承链中包含`DependencyObject`。
- 单个依赖属性在类中表示为类型为`DependencyProperty`的公共静态只读字段。按照惯例，此字段的命名方式是在 CLR 包装器名称后加上`Property`后缀（参见最后一点）。
- `DependencyProperty`变量通过静态调用`DependencyProperty.Register()`进行注册，这通常发生在静态构造函数中，或者在声明变量时内联进行。

最后，该类将定义一个对 XAML 友好的 CLR 属性，该属性会调用 `DependencyObject` 提供的方法来获取和设置值。

一旦实现，依赖属性便提供了许多强大的功能，这些功能被各种 WPF 技术所使用，包括数据绑定、动画服务、样式、模板等。简而言之，依赖属性的动机是提供一种基于其他输入值来计算属性值的方法。以下是其中一些关键优势的列表，它们远远超出了 CLR 属性中简单的数据封装：

- 依赖属性可以从父元素的 XAML 定义中继承其值。例如，如果你在 `Window` 的开始标签中为 `FontSize` 属性定义了一个值，那么该 `Window` 中的所有控件默认都将具有相同的字体大小。
- 依赖属性支持由包含在其 XAML 作用域内的元素设置值，例如 `Button` 设置父级 `DockPanel` 的 `Dock` 属性。（回想一下，附加属性正是这样做的，因为附加属性是依赖属性的一种形式。）
- 依赖属性允许 WPF 基于多个外部值计算一个值，这对于动画和数据绑定服务非常重要。
- 依赖属性为 WPF 触发器提供基础结构支持（在处理动画和数据绑定时也经常使用）。

现在请记住，在许多情况下，你将以与普通 CLR 属性相同的方式与现有的依赖属性进行交互（这要归功于 XAML 包装器）。在上一节关于数据绑定的内容中，你看到如果需要在代码中建立数据绑定，则必须在作为操作目标的对象上调用 `SetBinding()` 方法，并指定它将操作的依赖属性，如下所示：

```csharp
private void SetBindings()
{
    Binding b = new Binding();
    b.Converter = new MyDoubleConverter();
    b.Source = this.mySB;
    b.Path = new PropertyPath("Value");
    // Specify the dependency property!
    this.labelSBThumb.SetBinding(Label.ContentProperty, b);
}
```

当你在第 27 章中学习如何在代码中启动动画时，你将看到类似的代码。

```csharp
// Specify the dependency property!
rt.BeginAnimation(RotateTransform.AngleProperty, dblAnim);
```

只有在编写自定义 WPF 控件时，才需要构建自己的自定义依赖属性。例如，如果你正在构建一个定义了四个自定义属性的 `UserControl`，并且希望这些属性能够很好地集成到 WPF API 中，那么你应该使用依赖属性逻辑来编写它们。

具体来说，如果你的属性需要成为数据绑定或动画操作的目标，如果属性必须在更改时广播，如果它必须能够作为 WPF 样式中的 `Setter` 工作，或者如果它必须能够从父元素接收其值，那么普通的 CLR 属性是不够的。如果你使用普通的 CLR 属性，其他程序员确实可以获取和设置值；但是，如果他们尝试在 WPF 服务的上下文中使用你的属性，事情将不会按预期工作。因为你永远无法知道其他人可能希望如何与你自定义的 `UserControl` 类的属性进行交互，所以在构建自定义控件时，你应该养成始终定义依赖属性的习惯。

## 检查现有的依赖属性

在了解如何构建自定义依赖属性之前，让我们先看看 `FrameworkElement` 类的 `Height` 属性在内部是如何实现的。相关代码如下所示（附有我的注释）：

```csharp
// FrameworkElement is-a DependencyObject.
public class FrameworkElement : UIElement, IFrameworkInputElement,
    IInputElement, ISupportInitialize, IHaveResources, IQueryAmbient
{
    ...
    // A static read-only field of type DependencyProperty.
    public static readonly DependencyProperty HeightProperty;

    // The DependencyProperty field is often registered
    // in the static constructor of the class.
    static FrameworkElement()
    {
        ...
        HeightProperty = DependencyProperty.Register(
            "Height",
            typeof(double),
            typeof(FrameworkElement),
            new FrameworkPropertyMetadata((double) 1.0 / (double) 0.0,
                FrameworkPropertyMetadataOptions.AffectsMeasure,
                new PropertyChangedCallback(FrameworkElement.OnTransformDirty)),
            new ValidateValueCallback(FrameworkElement.IsWidthHeightValid));
    }

    // The CLR wrapper, which is implemented using
    // the inherited GetValue()/SetValue() methods.
    public double Height
    {
        get { return (double) base.GetValue(HeightProperty); }
        set { base.SetValue(HeightProperty, value); }
    }
}
```

如你所见，依赖属性需要比普通 CLR 属性多得多的额外代码！实际上，依赖属性可能比这里看到的更复杂（幸运的是，许多实现比 `Height` 简单）。

首先，请记住，如果一个类想要定义依赖属性，它必须在继承链中拥有 `DependencyObject`，因为该类定义了 CLR 包装器中使用的 `GetValue()` 和 `SetValue()` 方法。由于 `FrameworkElement` 是 `DependencyObject`，因此满足此要求。

接下来，回想一下，保存属性实际值（在 `Height` 的情况下是 `double`）的实体被表示为 `DependencyProperty` 类型的公共静态只读字段。按照惯例，此字段的名称应始终通过在相关 CLR 包装器的名称后添加 `Property` 后缀来命名，如下所示：

# WPF 依赖属性详解

public static readonly DependencyProperty HeightProperty;

鉴于依赖属性被声明为静态字段，它们通常在该类的静态构造函数中创建（并注册）。`DependencyProperty` 对象是通过调用静态的 `DependencyProperty.Register()` 方法创建的。该方法已被多次重载；然而，在 `Height` 的情况下，`DependencyProperty.Register()` 的调用方式如下：

```csharp
HeightProperty = DependencyProperty.Register(
    "Height",
    typeof(double),
    typeof(FrameworkElement),
    new FrameworkPropertyMetadata((double)0.0,
        FrameworkPropertyMetadataOptions.AffectsMeasure,
        new PropertyChangedCallback(FrameworkElement.OnTransformDirty)),
    new ValidateValueCallback(FrameworkElement.IsWidthHeightValid));
```

`DependencyProperty.Register()` 的第一个参数是类上普通 CLR 属性的名称（在本例中为 `Height`），而第二个参数是其封装的底层数据类型（`double`）的类型信息。第三个参数指定此属性所属的类的类型信息（在本例中为 `FrameworkElement`）。虽然这看起来可能多余（毕竟 `HeightProperty` 字段已经在 `FrameworkElement` 类中定义），但这是 WPF 非常巧妙的一个方面，它允许一个类在另一个类上注册属性（即使该类定义已被密封！）。

在此示例中，传递给 `DependencyProperty.Register()` 的第四个参数才是真正赋予依赖属性独特风味的东西。这里传递了一个 `FrameworkPropertyMetadata` 对象，它描述了关于 WPF 应如何处理此属性的各种详细信息，包括回调通知（如果属性需要在值更改时通知其他对象）以及各种选项（由 `FrameworkPropertyMetadataOptions` 枚举表示），这些选项控制所讨论的属性会影响什么。（它是否与数据绑定一起工作？它可以被继承吗？）在这种情况下，`FrameworkPropertyMetadata` 的构造函数参数分解如下：

```csharp
new FrameworkPropertyMetadata(
    // 属性的默认值。
    (double)0.0,
    // 元数据选项。
    FrameworkPropertyMetadataOptions.AffectsMeasure,
    // 指向属性更改时调用的方法的委托。
    new PropertyChangedCallback(FrameworkElement.OnTransformDirty)
)
```

由于 `FrameworkPropertyMetadata` 构造函数的最后一个参数是一个委托，请注意其构造函数参数指向 `FrameworkElement` 类上一个名为 `OnTransformDirty()` 的静态方法。我不打算展示此方法背后的代码，但请注意，每当您构建自定义依赖项属性时，都可以指定一个 `PropertyChangedCallback` 委托，使其指向一个在属性值更改时被调用的方法。

这就引出了传递给 `DependencyProperty.Register()` 方法的最后一个参数，即类型为 `ValidateValueCallback` 的第二个委托，它指向 `FrameworkElement` 类上的一个方法，该方法被调用来确保分配给属性的值是有效的。

```csharp
new ValidateValueCallback(FrameworkElement.IsWidthHeightValid)
```

此方法包含您通常期望在属性的 set 块中找到的逻辑（下一节将对此进行更详细的说明）。

```csharp
private static bool IsWidthHeightValid(object value)
{
    double num = (double) value;
    return ((!DoubleUtil.IsNaN(num) && (num >= 0.0))
        && !double.IsPositiveInfinity(num));
}
```

在 `DependencyProperty` 对象注册之后，最后一项任务是将该字段包装在一个普通的 CLR 属性中（此处为 `Height`）。但请注意，`get` 和 `set` 作用域并非简单地返回或设置一个类级别的 double 成员变量，而是通过 `System.Windows.DependencyObject` 基类中的 `GetValue()` 和 `SetValue()` 方法间接完成，如下所示：

```csharp
public double Height
{
    get { return (double) base.GetValue(HeightProperty); }
    set { base.SetValue(HeightProperty, value); }
}
```

## 关于 CLR 属性包装器的重要说明

那么，简单回顾一下到目前为止的内容：当您在 XAML 或代码中获取或设置依赖项属性的值时，它们看起来就像普通的日常属性，但在幕后，它们是通过更复杂的编码技术实现的。请记住，经历此过程的全部原因是为了构建一个自定义控件，该控件具有需要与 WPF 服务（例如动画、数据绑定和样式）集成的自定义属性，而这些服务要求与依赖项属性进行通信。

尽管依赖项属性的实现部分包括定义一个 CLR 包装器，但您绝不应将验证逻辑放在 set 块中。就此而言，依赖项属性的 CLR 包装器除了调用 `GetValue()` 或 `SetValue()` 之外，不应执行任何其他操作。

原因是 WPF 运行时的构建方式使得当您编写看似设置属性的 XAML 时，例如：

```xaml
<Button Height="10" />
```

运行时将完全绕过 `Height` 属性的 set 块，并直接调用 `SetValue()`！这种奇怪行为的原因与一种简单的优化技术有关。如果 WPF 运行时调用 `Height` 属性的 set 块，它将不得不执行运行时反射来确定 `DependencyProperty` 字段（由 `SetValue()` 的第一个参数指定）的位置，在内存中引用它，等等。如果您编写检索 `Height` 属性值的 XAML，情况也是如此——`GetValue()` 将被直接调用。

既然如此，为什么还需要构建这个 CLR 包装器呢？嗯，WPF XAML 不允许您在标记中调用函数，因此以下标记将是一个错误：

```xaml
<Button Height="{x:Static ...}" />
```

实际上，当您在标记中使用 CLR 包装器设置或获取值时，可以将其视为告诉 WPF 运行时的一种方式：“嘿！去为我调用 `GetValue()`/`SetValue()`，因为我不能直接在标记中这样做！”那么，如果您在代码中像这样调用 CLR 包装器呢：

```csharp
Button b = new Button();
b.Height = 10;
```

在这种情况下，如果 `Height` 属性的 set 块包含除调用 `SetValue()` 之外的代码，它将会执行，因为 WPF XAML 解析器的优化并未涉及。

要记住的基本规则是：在注册依赖项属性时，使用 `ValidateValueCallback` 委托指向执行数据验证的方法。这确保了无论您使用 XAML 还是代码来获取/设置依赖项属性，都会发生正确的行为。

## 构建自定义依赖项属性

如果您在阅读本章节时感到有些头痛，这是完全正常的反应。构建依赖项属性需要一些时间来适应。然而，无论好坏，这是构建许多自定义 WPF 控件过程的一部分，所以让我们来看看如何构建一个依赖项属性。

首先创建一个名为 `CustomDepProp` 的新 WPF 应用程序。现在，使用“项目”菜单，激活“添加用户控件”菜单选项，并创建一个名为 `ShowNumberControl.xaml` 的控件。

> **注意**
> 您将在第 27 章中了解有关 WPF `UserControl` 的更多详细信息，所以现在只需按照所示进行操作即可。

与窗口一样，WPF `UserControl` 类型具有一个 XAML 文件和一个相关的代码文件。更新用户控件的 XAML，在 `Grid` 中定义一个单独的 `Label` 控件，如下所示：

```xaml
<UserControl x:Class="CustomDepProp.ShowNumberControl"
```

## 自定义控件的 XAML 定义

```xml
<UserControl
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <Grid>
        <Label x:Name="numberDisplay" />
    </Grid>
</UserControl>
```

## 控件代码文件与属性实现

在此自定义控件的代码文件中，创建一个普通的日常 .NET 属性，该属性包装一个 `int` 并使用新值设置 `Label` 的 `Content` 属性，如下所示：

```csharp
public partial class ShowNumberControl : UserControl
{
    public ShowNumberControl()
    {
        InitializeComponent();
    }

    // 一个普通的日常 .NET 属性。
    private int _currNumber = 0;
    public int CurrentNumber
    {
        get => _currNumber;
        set
        {
            _currNumber = value;
            numberDisplay.Content = CurrentNumber.ToString();
        }
    }
}
```

## 在窗口中使用自定义控件

现在，更新窗口的 XAML 定义，在 `StackPanel` 布局管理器中声明自定义控件的一个实例。由于您的自定义控件不是核心 WPF 程序集堆栈的一部分，您需要定义一个映射到您的控件的自定义 XML 命名空间。以下是所需的标记：

```xaml
<Window x:Class="CustomDepProp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:myCtrls="clr-namespace:CustomDepProp"
        Title="MainWindow" Height="200" Width="300">
    <StackPanel>
        <myCtrls:ShowNumberControl CurrentNumber="100" />
    </StackPanel>
</Window>
```

如您所见，Visual Studio 设计器似乎正确显示了您在 `CurrentNumber` 属性中设置的值（见图 25-23）。

![A340876_8_En_25_Fig23_HTML.jpg](img/A340876_8_En_25_Fig23_HTML.jpg)

**图 25-23.** 您的属性似乎按预期工作

## 尝试为属性添加动画

但是，如果您想将动画对象应用于 `CurrentNumber` 属性，以便该值在 `10` 秒内从 `100` 变为 `200` 呢？如果您想在标记中这样做，可以像这样更新您的 `myCtrls:ShowNumberControl` 作用域：

```xaml
<myCtrls:ShowNumberControl x:Name="myControl" CurrentNumber="100">
    <myCtrls:ShowNumberControl.Triggers>
        <EventTrigger RoutedEvent="myControl.Loaded">
            <BeginStoryboard>
                <Storyboard>
                    <DoubleAnimation Storyboard.TargetProperty="CurrentNumber"
                                     From="100" To="200" Duration="0:0:10" />
                </Storyboard>
            </BeginStoryboard>
        </EventTrigger>
    </myCtrls:ShowNumberControl.Triggers>
</myCtrls:ShowNumberControl>
```

如果您运行应用程序，动画对象找不到合适的目标，因此它被忽略。原因是 `CurrentNumber` 属性尚未注册为依赖项属性！

## 将属性转换为依赖项属性

要解决此问题，请返回自定义控件的代码文件，并完全注释掉当前的属性逻辑（包括私有支持字段）。现在，将鼠标光标定位在类的作用域内，并键入 `propdp` 代码片段。在您键入 `propdp` 后，按两次 Tab 键。您会发现该片段展开，为您提供依赖项属性的基本框架，如下所示：

```csharp
public int MyProperty
{
    get { return (int)GetValue(MyPropertyProperty); }
    set { SetValue(MyPropertyProperty, value); }
}

// 使用 DependencyProperty 作为 MyProperty 的后备存储。这启用了动画、样式、绑定等...
public static readonly DependencyProperty MyPropertyProperty =
    DependencyProperty.Register("MyProperty", typeof(int), typeof(ownerclass), new PropertyMetadata(0));
```

将输入的模板更新为以下代码：

```csharp
public int CurrentNumber
{
    get { return (int)GetValue(CurrentNumberProperty); }
    set { SetValue(CurrentNumberProperty, value); }
}

public static readonly DependencyProperty CurrentNumberProperty =
    DependencyProperty.Register("CurrentNumber", typeof(int), typeof(ShowNumberControl), new PropertyMetadata(0));
```

或者，使用表达式体语法：

```csharp
public int CurrentNumber
{
    get => (int)GetValue(CurrentNumberProperty);
    set => SetValue(CurrentNumberProperty, value);
}

public static readonly DependencyProperty CurrentNumberProperty =
    DependencyProperty.Register("CurrentNumber",
    typeof(int),
    typeof(ShowNumberControl),
    new UIPropertyMetadata(0));
```

## 依赖属性基础

这与你在 `Height` 属性的实现中看到的内容类似；不过，这段代码将属性注册内联完成，而不是在静态构造函数中（这完全没问题）。另外请注意，这里使用 `UIPropertyMetadata` 对象来定义整数的默认值（`0`），而不是更复杂的 `FrameworkPropertyMetadata` 对象。这是 `CurrentNumber` 作为依赖属性的最简单版本。

## 添加数据验证例程

虽然你现在有了一个名为 `CurrentNumber` 的依赖属性，但仍然看不到动画生效。你可能想做的下一步调整是指定一个函数来执行一些数据验证逻辑。在本例中，假设你需要确保 `CurrentNumber` 的值介于 `0` 和 `500` 之间。

为此，向 `DependencyProperty.Register()` 方法添加一个 `ValidateValueCallback` 类型的最终参数，该参数指向一个名为 `ValidateCurrentNumber` 的方法。

`ValidateValueCallback` 是一个委托，它只能指向返回 `bool` 类型且仅接受一个 `object` 参数的方法。这个 `object` 代表正在被赋值的新值。实现 `ValidateCurrentNumber`，如果传入的值在预期范围内，则返回 `true` 或 `false`。

```csharp
public static readonly DependencyProperty CurrentNumberProperty =
    DependencyProperty.Register("CurrentNumber",
    typeof(int),
    typeof(ShowNumberControl),
    new UIPropertyMetadata(100),
    new ValidateValueCallback(ValidateCurrentNumber));

public static bool ValidateCurrentNumber(object value)
{
    // 一个简单的业务规则。值必须在 0 到 500 之间。
    return Convert.ToInt32(value) >= 0 && Convert.ToInt32(value) <= 500;
}
```

## 响应属性更改

现在，你有了一个有效的数字，但仍然没有动画。你需要做的最后一项更改是，为 `UIPropertyMetadata` 的构造函数指定第二个参数，即一个 `PropertyChangedCallback` 对象。这个委托可以指向任何以 `DependencyObject` 作为第一个参数、以 `DependencyPropertyChangedEventArgs` 作为第二个参数的方法。首先，按如下方式更新你的代码：

```csharp
// 注意 UIPropertyMetadata 构造函数的第二个参数。
public static readonly DependencyProperty CurrentNumberProperty =
    DependencyProperty.Register("CurrentNumber", typeof(int), typeof(ShowNumberControl),
    new UIPropertyMetadata(100, new PropertyChangedCallback(CurrentNumberChanged)),
    new ValidateValueCallback(ValidateCurrentNumber));
```

在 `CurrentNumberChanged()` 方法中，你的最终目标是将 `Label` 的 `Content` 更改为 `CurrentNumber` 属性分配的新值。然而，你有一个大问题：`CurrentNumberChanged()` 方法是静态的，因为它必须与静态的 `DependencyProperty` 对象一起工作。那么，你该如何访问当前 `ShowNumberControl` 实例的 `Label` 呢？该引用包含在第一个 `DependencyObject` 参数中。你可以使用传入的事件参数来找到新值。以下是更改 `Label` 的 `Content` 属性所需的代码：

```csharp
private static void CurrentNumberChanged(DependencyObject depObj,
    DependencyPropertyChangedEventArgs args)
{
    // 将 DependencyObject 转换为 ShowNumberControl。
    ShowNumberControl c = (ShowNumberControl)depObj;
    // 获取 ShowNumberControl 中的 Label 控件。
    Label theLabel = c.numberDisplay;
    // 使用新值设置 Label。
    theLabel.Content = args.NewValue.ToString();
}
```

呼！为了更改一个标签的输出，这真是走了很长一段路。好处是，你的 `CurrentNumber` 依赖属性现在可以成为 WPF 样式、动画对象、数据绑定操作等的目标。如果你再次运行应用程序，现在应该会在执行过程中看到值的变化。

至此，你对 WPF 依赖属性的介绍就结束了。虽然我希望你现在对这些构造允许你做什么有了更好的了解，并且对如何创建自己的依赖属性有了更清晰的认识，但请注意，这里还有很多细节我没有涉及。

如果你发现自己正在构建大量支持自定义属性的自定义控件，请查阅 .NET Framework 4.7 SDK 文档中“WPF 基础”节点下的“属性”主题。在其中，你将找到更多关于构建依赖属性、附加属性、配置属性元数据的各种方法以及其他许多细节的示例。

## 源代码

你可以在第 `25` 章的 `Chapter` 子目录中找到 `CustomDepPropApp` 项目。

## 总结

本章探讨了 WPF 控件的几个方面，首先概述了控件工具包和布局管理器（面板）的作用。第一个示例让你有机会构建一个简单的文字处理应用程序，该应用程序展示了 WPF 集成的拼写检查功能，以及如何构建带有菜单系统、状态栏和工具栏的主窗口。

更重要的是，你学习了如何使用 WPF 命令。回顾一下，你可以将这些与控件无关的事件附加到 UI 元素或输入手势上，以自动继承开箱即用的服务（例如，剪贴板操作）。

你还学到了很多关于在 XAML 中构建复杂 UI 的知识，同时了解了 WPF 墨迹 API。你还初步了解了 WPF 数据绑定操作，包括如何使用 WPF `DataGrid` 类显示来自自定义 `AutoLot` 数据库的数据。

最后，你研究了 WPF 如何为传统的 .NET 编程原语（特别是属性和事件）赋予独特的含义。正如你所看到的，依赖属性允许你构建一个可以集成到 WPF 服务集（动画、数据绑定、样式等）中的属性。与此相关，路由事件提供了一种让事件在标记树中向上或向下流动的方式。

# 26. WPF 图形渲染服务

在本章中，你将研究 WPF 的图形渲染能力。正如你将看到的，WPF 提供了三种独立的方式来渲染图形数据：形状、图形和视觉对象。在了解了每种方法的优缺点之后，你将开始使用 `System.Windows.Shapes` 中的类学习交互式 2D 图形的世界。之后，你将看到图形和几何图形如何以更轻量级的方式渲染 2D 数据。最后但同样重要的是，你将了解视觉层如何为你提供最高级别的能力和性能。

在此过程中，你将探索许多相关主题，例如如何创建自定义画刷和画笔，如何将图形变换应用于渲染，以及如何执行命中测试操作。特别是，你将看到 Visual Studio 的集成工具以及一个名为 Inkscape 的附加工具如何简化你的图形编码工作。

> **注意**
> 图形是 WPF 开发的一个关键方面。即使你不是在构建图形密集型应用程序（例如视频游戏或多媒体应用程序），本章中的主题在处理控件模板、动画和数据绑定自定义等服务时也至关重要。

## 理解 WPF 的图形渲染服务

## WPF 图形渲染概述

WPF 使用一种称为**保留模式图形**的特定图形渲染风格。简单来说，这意味着由于您使用 XAML 或过程代码来生成图形渲染，WPF 负责持久化这些视觉元素，并确保它们以最佳方式被正确重绘和刷新。因此，当您渲染图形数据时，它始终存在，即使最终用户通过调整大小或最小化窗口、或用另一个窗口覆盖该窗口等方式隐藏了图像。

与此形成鲜明对比的是，以前的 Microsoft 图形渲染 API（包括 Windows Forms 的 GDI+）是**即时模式图形系统**。在这种模型中，程序员需要确保渲染的视觉元素在应用程序生命周期内被正确“记住”和更新。例如，在 Windows Forms 应用程序中，渲染一个矩形等形状需要处理 `Paint` 事件（或重写虚拟的 `OnPaint()` 方法），获取一个 `Graphics` 对象来绘制矩形，并且最重要的是，添加基础设施以确保当用户调整窗口大小时图像被持久化（例如，创建成员变量来表示矩形的位置，并在整个程序中调用 `Invalidate()`）。

从即时模式到保留模式图形的转变确实是一件好事，因为程序员需要编写和维护的底层图形代码大大减少。然而，我并不是说 WPF 图形 API 与早期的渲染工具包完全不同。例如，与 GDI+ 一样，WPF 支持各种画笔类型和笔对象、命中测试技术、裁剪区域、图形变换等。因此，如果您目前有 GDI+（或基于 C/C++ 的 GDI）背景，您已经对如何在 WPF 下执行基本渲染有了相当多的了解。

## WPF 图形渲染选项

与 WPF 开发的其他方面一样，除了决定通过 XAML 还是过程式 C# 代码（或两者的组合）来执行图形渲染之外，您还有多种选择。具体来说，WPF 提供了以下三种不同的方式来渲染图形数据：

- **形状**：WPF 提供了 `System.Windows.Shapes` 命名空间，该命名空间定义了一小部分用于渲染 2D 几何对象（矩形、椭圆、多边形等）的类。虽然这些类型使用简单且功能强大，但如果滥用，它们会带来相当大的内存开销。

- **绘图和几何图形**：WPF API 提供了第二种渲染图形数据的方式，即使用 `System.Windows.Media.Drawing` 抽象类的后代。使用诸如 `GeometryDrawing` 或 `ImageDrawing` 之类的类（以及各种几何对象），您可以以更轻量级（但功能较少）的方式渲染图形数据。

- **视觉对象**：在 WPF 下渲染图形数据最快、最轻量级的方式是使用视觉层，该层只能通过 C# 代码访问。使用 `System.Windows.Media.Visual` 的后代，您可以直接与 WPF 图形子系统通信。

提供不同方式来做同一件事（即渲染图形数据）的原因与内存使用以及最终的应用程序性能有关。由于 WPF 是一个图形密集型系统，应用程序在窗口表面上渲染数百甚至数千个不同的图像并非不合理，而实现方式（形状、绘图或视觉对象）的选择可能会产生巨大影响。

请理解，当您构建 WPF 应用程序时，您很可能会使用所有这三种选项。根据经验，如果您需要少量可由用户操作（接收鼠标输入、显示工具提示等）的交互式图形数据，您应该使用 `System.Windows.Shapes` 命名空间中的成员。

相比之下，当您需要使用 XAML 或 C# 建模复杂的、通常是非交互式的、基于矢量的图形数据时，绘图和几何图形更为合适。虽然绘图和几何图形仍然可以响应鼠标事件、命中测试和拖放操作，但您通常需要编写更多代码来实现这一点。

最后但同样重要的是，如果您需要以最快的方式渲染大量图形数据，视觉层是首选。例如，假设您正在使用 WPF 构建一个可以绘制数千个数据点的科学应用程序。使用视觉层，您可以以最优化方式渲染这些绘图点。正如您将在本章后面看到的，视觉层只能通过 C# 代码访问，并且对 XAML 不友好。

无论您采用哪种方法（形状、绘图和几何图形，或视觉对象），您都将使用常见的图形基元，例如画笔（填充内部）、笔（绘制外部）和变换对象（嗯，变换数据）。为了开始这段旅程，您将从使用 `System.Windows.Shapes` 的类开始。

> **注意**
> WPF 还附带了一个完整的 API，可用于渲染和操作 3D 图形，但本版文本中不涉及。如果您有兴趣将 3D 图形集成到您的应用程序中，请查阅 .NET Framework 4.7 SDK 文档。

## 使用形状渲染图形数据

`System.Windows.Shapes` 命名空间的成员提供了最直接、最交互、但也是最耗内存的方式来渲染二维图像。这个命名空间（定义在 `PresentationFramework.dll` 程序集中）非常小，仅包含六个继承自抽象 `Shape` 基类的密封类：`Ellipse`、`Rectangle`、`Line`、`Polygon`、`Polyline` 和 `Path`。

抽象 `Shape` 类继承自 `FrameworkElement`，而 `FrameworkElement` 又继承自 `UIElement`。这些类定义了处理大小、工具提示、鼠标光标等功能的成员。鉴于这个继承链，当您使用 `Shape` 派生类渲染图形数据时，这些对象在用户交互性方面几乎与 WPF 控件一样功能强大！

例如，确定用户是否点击了您渲染的图像，其复杂程度不亚于处理 `MouseDown` 事件。举个简单的例子，如果您在初始 `Window` 的 `Grid` 中编写了如下 `Rectangle` 对象的 XAML：

```xml
<Rectangle x:Name="myRect" Width="100" Height="100" Fill="Blue" MouseDown="myRect_MouseDown" />
```

您可以实现一个 C# 事件处理程序来处理 `MouseDown` 事件，该事件在点击时更改矩形的背景颜色，如下所示：

```csharp
private void myRect_MouseDown(object sender, MouseButtonEventArgs e)
{
    // 点击时更改 Rectangle 的颜色。
    myRect.Fill = Brushes.Pink;
}
```

与您可能使用过的其他图形工具包不同，您不需要编写大量基础设施代码来手动将鼠标坐标映射到几何图形、手动计算命中测试、渲染到屏幕外缓冲区等。`System.Windows.Shapes`的成员只是响应您注册的事件，就像典型的 WPF 控件（例如`Button`等）一样。

所有这些开箱即用功能的缺点是形状确实会占用相当多的内存。如果您正在构建一个在屏幕上绘制数千个点的科学应用程序，使用形状将是一个糟糕的选择（本质上，它大约与渲染数千个`Button`对象一样消耗内存！）。但是，当您需要生成交互式 2D 矢量图像时，形状是一个绝佳的选择。

除了从`UIElement`和`FrameworkElement`父类继承的功能之外，`Shape`还为每个子类定义了许多成员；其中一些更有用的成员如表 26-1 所示。

**表 26-1. `Shape`基类的关键属性**

| 属性 | 含义 |
| :--- | :--- |
| `Fill` | 获取或设置指定形状内部绘制方式的`Brush`。 |
| `Stroke` | 获取或设置指定形状轮廓绘制方式的`Brush`。 |
| `StrokeThickness` | 获取或设置形状轮廓的宽度。 |
| `Stretch` | 获取或设置一个`Stretch`枚举值，该值描述形状如何填充其布局空间。 |

`DefiningGeometry`
返回一个`Geometry`对象，表示当前形状的整体尺寸。该对象仅包含用于渲染数据的绘图点，且不保留`UIElement`或`FrameworkElement`的任何功能痕迹。

`Fill`
允许你指定一个画笔对象来填充形状的内部区域。

`GeometryTransform`
允许你在形状渲染到屏幕之前对其应用变换。继承的`RenderTransform`属性（来自`UIElement`）在形状渲染到屏幕后应用变换。

`Stretch`
描述如何在分配的空间内填充形状，例如其在布局管理器中的位置。这通过相应的`System.Windows.Media.Stretch`枚举来控制。

`Stroke`
定义一个画笔对象，或者在某些情况下定义一个钢笔对象（实际上是伪装的画笔），用于绘制形状的边框。

`StrokeDashArray`、`StrokeEndLineCap`、`StrokeStartLineCap`、`StrokeThickness`
这些（以及其他）与描边相关的属性控制绘制形状边框时线条的配置方式。在大多数情况下，这些属性将配置用于绘制边框或线条的画笔。

> **注意**
> 如果忘记设置`Fill`和`Stroke`属性，WPF 将提供“不可见”的画笔，因此形状在屏幕上将不可见！

---

## 向 Canvas 添加矩形、椭圆和线条

你将构建一个 WPF 应用程序，该应用程序可以使用 XAML 和 C# 渲染形状，并在此过程中了解一些命中测试的过程。创建一个名为`RenderingWithShapes`的新 WPF 应用程序，并将`MainWindow.xaml`的标题更改为“Fun with Shapes!”。更新`<Window>`的初始 XAML，将`Grid`替换为包含一个（目前为空的）`<ToolBar>`和一个`<Canvas>`的`<DockPanel>`。请注意，每个包含的项目都通过`Name`属性具有合适的名称。

现在，用一组`<RadioButton>`对象填充`<ToolBar>`，每个对象都包含一个特定的`Shape`派生类作为内容。请注意，每个`<RadioButton>`都分配给同一个`GroupName`（以确保互斥性），并且也赋予了合适的名称。

如你所见，在 XAML 中声明`Rectangle`、`Ellipse`和`Line`对象非常简单，无需过多注释。回想一下，`Fill`属性用于指定一个画笔来绘制形状的内部。当你需要纯色画笔时，只需指定一个已知值的硬编码字符串，底层的类型转换器将生成正确的对象。`Rectangle`类型的一个有趣特性是它定义了`RadiusX`和`RadiusY`属性，允许你渲染圆角。

`Line`使用`X1`、`X2`、`Y1`和`Y2`属性表示其起点和终点（因为高度和宽度在描述线条时意义不大）。在这里，你设置了一些额外的属性，用于控制如何渲染`Line`的起点和终点，以及如何配置描边设置。图 26-1 显示了通过 Visual Studio WPF 设计器看到的渲染后的工具栏。

![A340876_8_En_26_Fig1_HTML.jpg](img/A340876_8_En_26_Fig1_HTML.jpg)

**图 26-1.** 将形状用作一组 RadioButton 的内容

现在，使用 Visual Studio 的属性窗口，为`Canvas`处理`MouseLeftButtonDown`事件，并为每个`RadioButton`处理`Click`事件。在你的 C# 文件中，目标是在用户点击`Canvas`内部时渲染选定的形状（圆形、正方形或线条）。首先，在你的`Window`派生类中定义以下嵌套的`enum`（以及相应的成员变量）：

```csharp
public partial class MainWindow : Window
{
    private enum SelectedShape
    { Circle, Rectangle, Line }

    private SelectedShape _currentShape;
}
```

在每个`Click`事件处理程序中，将`currentShape`成员变量设置为正确的`SelectedShape`值，如下所示：

```csharp
private void circleOption_Click(object sender, RoutedEventArgs e)
{
    _currentShape = SelectedShape.Circle;
}

private void rectOption_Click(object sender, RoutedEventArgs e)
{
    _currentShape = SelectedShape.Rectangle;
}

private void lineOption_Click(object sender, RoutedEventArgs e)
{
    _currentShape = SelectedShape.Line;
}
```

在`Canvas`的`MouseLeftButtonDown`事件处理程序中，你将使用鼠标光标的 X、Y 位置作为起点，渲染出正确的形状（具有预定义的大小）。以下是完整的实现，随后进行分析：

```csharp
private void canvasDrawingArea_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
{
    Shape shapeToRender = null;

    // 配置要绘制的正确形状。
    switch (_currentShape)
    {
        case SelectedShape.Circle:
            shapeToRender = new Ellipse() { Fill = Brushes.Green, Height = 35, Width = 35 };
            break;
        case SelectedShape.Rectangle:
            shapeToRender = new Rectangle()
            { Fill = Brushes.Red, Height = 35, Width = 35, RadiusX = 10, RadiusY = 10 };
            break;
        case SelectedShape.Line:
            shapeToRender = new Line()
            {
                Stroke = Brushes.Blue,
                StrokeThickness = 10,
                X1 = 0, X2 = 50, Y1 = 0, Y2 = 50,
                StrokeStartLineCap = PenLineCap.Triangle,
                StrokeEndLineCap = PenLineCap.Round
            };
            break;
        default:
            return;
    }

    // 设置在画布中绘制的顶部/左侧位置。
    Canvas.SetLeft(shapeToRender, e.GetPosition(canvasDrawingArea).X);
```

## 从 Canvas 中移除矩形、椭圆和线条

由于`Canvas`维护着一个对象集合，你可能想知道如何动态移除一个项目，例如响应用户右键点击形状。你当然可以使用`System.Windows.Media`命名空间中的一个名为`VisualTreeHelper`的类来实现这一点。第 27 章将详细解释“可视化树”和“逻辑树”的作用。在此之前，你可以在`Canvas`对象上处理`MouseRightButtonDown`事件，并像这样实现相应的事件处理程序：

```csharp
private void canvasDrawingArea_MouseRightButtonDown(object sender, MouseButtonEventArgs e)
{
    // 首先，获取用户点击位置的 X、Y 坐标。
    Point pt = e.GetPosition((Canvas)sender);

    // 使用 VisualTreeHelper 的 HitTest() 方法检查用户是否点击了画布上的某个项目。
    HitTestResult result = VisualTreeHelper.HitTest(canvasDrawingArea, pt);

    // 如果结果不为 null，则他们确实点击了一个形状！
    if (result != null)
    {
        // 获取被点击的底层形状，并将其从画布中移除。
        canvasDrawingArea.Children.Remove(result.VisualHit as Shape);
    }
}
```

> **注意**
> 你可能会注意到，此方法中创建的`Ellipse`、`Rectangle`和`Line`对象具有与相应 XAML 定义相同的属性设置！如你所愿，你可以简化此代码，但这需要理解 WPF 对象资源，你将在第 27 章中学习。

如你所见，你正在测试`currentShape`成员变量以创建正确的`Shape`派生对象。之后，你使用传入的`MouseButtonEventArgs`在`Canvas`内设置左上角的值。最后但同样重要的是，你将新的`Shape`派生类型添加到由`Canvas`维护的`UIElement`对象集合中。如果现在运行程序，你应该能够点击画布中的任意位置，并在鼠标左键点击的位置看到选定的形状被渲染出来。

---

```csharp
Canvas.SetTop(shapeToRender, e.GetPosition(canvasDrawingArea).Y);

// 绘制形状！

canvasDrawingArea.Children.Add(shapeToRender);
}
```

该方法首先获取用户在`Canvas`中点击的精确 X、Y 坐标，并通过静态方法`VisualTreeHelper.HitTest()`执行命中测试操作。返回值是一个`HitTestResult`对象，如果用户未点击`Canvas`中的`UIElement`，则该值将被设置为`null`。如果`HitTestResult`不为`null`，则可以通过`VisualHit`属性获取被点击的底层`UIElement`，并将其转换为`Shape`派生对象（请记住，`Canvas`可以容纳任何`UIElement`，而不仅仅是形状！）。同样，你将在下一章中详细了解“可视化树”的具体含义。

**注意**

默认情况下，`VisualTreeHelper.HitTest()`返回被点击的最顶层`UIElement`，并且不提供该元素下方其他对象的信息（例如，按 Z 顺序重叠的对象）。

通过此修改，你应该能够通过鼠标左键单击将形状添加到画布，并通过鼠标右键单击从画布中删除项目！

到目前为止，一切顺利。至此，你已经使用`Shape`派生对象通过 XAML 在`RadioButton`上渲染内容，并使用 C#填充了`Canvas`。在探讨画笔和图形变换的作用时，你将为此示例添加更多功能。与此相关的是，本章中的另一个示例将演示`UIElement`对象的拖放技术。在此之前，让我们先了解`System.Windows.Shapes`中的其余成员。

## 使用`Polyline`和`Polygon`

当前示例仅使用了三个`Shape`派生类。其余的子类（`Polyline`、`Polygon`和`Path`）在没有工具支持（例如 Microsoft Blend——专为 WPF 开发人员设计的 Visual Studio 配套工具，或其他可创建矢量图形的工具）的情况下，很难正确渲染，因为它们需要大量的绘图点来表示其输出。你稍后将了解 Microsoft Blend 的作用，但在此之前，这里是对其余`Shapes`类型的概述。

`Polyline`类型允许你通过`Points`属性定义一组(x, y)坐标，以绘制一系列不需要连接端点的线段。`Polygon`类型类似，但其设计方式使其始终会闭合起点和终点，并使用指定的画笔填充内部区域。假设你在 Kaxaml 编辑器中编写了以下`<StackPanel>`：

图 26-2 显示了 Kaxaml 中的渲染输出。

![A340876_8_En_26_Fig2_HTML.jpg](img/A340876_8_En_26_Fig2_HTML.jpg)

**图 26-2.** 多边形和折线

## 使用`Path`

仅使用`Rectangle`、`Ellipse`、`Polygon`、`Polyline`和`Line`类型来绘制详细的二维矢量图像将极其复杂，因为这些基元不允许你轻松捕获曲线、重叠数据的并集等图形数据。最后一个`Shape`派生类`Path`提供了定义复杂二维图形数据的能力，这些数据表示为独立几何图形的集合。定义好这样的几何图形集合后，你可以将它们分配给`Path`类的`Data`属性，这些信息将用于渲染你的复杂二维图像。

`Data`属性接受一个`System.Windows.Media.Geometry`派生类，该类包含表 26-2 中描述的关键成员。

**表 26-2.** `System.Windows.Media.Geometry`类型的选择成员

| 成员 | 含义 |
| --- | --- |
| `Bounds` | 建立包含该几何图形的当前边界矩形。 |
| `FillContains()` | 确定给定的`Point`（或其他`Geometry`对象）是否位于特定`Geometry`派生类的边界内。这对于命中测试计算非常有用。 |
| `GetArea()` | 返回`Geometry`派生类型所占用的整个区域。 |
| `GetRenderBounds()` | 返回一个`Rect`，其中包含可用于渲染`Geometry`派生类的最小可能矩形。 |
| `Transform` | 为几何图形分配一个`Transform`对象以改变渲染效果。 |

扩展`Geometry`的类（见表 26-3）看起来与它们的`Shape`派生对应物非常相似。例如，`EllipseGeometry`具有与`Ellipse`相似的成员。最大的区别在于，`Geometry`派生类不知道如何直接渲染自身，因为它们不是`UIElement`。相反，`Geometry`派生类仅代表一组绘图点数据，这实际上是在说：“如果`Path`使用我的数据，我将这样渲染自己。”

**注意**

`Path`并不是 WPF 中唯一可以使用几何图形集合的类。例如，`DoubleAnimationUsingPath`、`DrawingGroup`、`GeometryDrawing`甚至`UIElement`都可以分别使用`PathGeometry`、`ClipGeometry`、`Geometry`和`Clip`属性来使用几何图形进行渲染。

**表 26-3.** `Geometry`派生类

| 几何图形类 | 含义 |
| --- | --- |
| `LineGeometry` | 表示一条直线 |
| `RectangleGeometry` | 表示一个矩形 |
| `EllipseGeometry` | 表示一个椭圆 |
| `GeometryGroup` | 允许你将多个`Geometry`对象组合在一起 |
| `CombinedGeometry` | 允许你将两个不同的`Geometry`对象合并成一个形状 |
| `PathGeometry` | 表示由线条和曲线组成的图形 |

以下是一个`Path`，它使用了几个`Geometry`派生类型。请注意，你将`Path`的`Data`属性设置为一个`GeometryGroup`对象，该对象包含其他`Geometry`派生对象，如`EllipseGeometry`、`RectangleGeometry`和`LineGeometry`。图 26-3 显示了输出结果。

![A340876_8_En_26_Fig3_HTML.jpg](img/A340876_8_En_26_Fig3_HTML.jpg)

**图 26-3.** 包含各种几何图形对象的`Path`

图 26-3 中的图像本可以使用前面介绍的`Line`、`Ellipse`和`Rectangle`类来渲染。然而，这会将各种`UIElement`对象放入内存。当你使用几何图形来建模要绘制内容的绘图点，然后将几何图形集合放入一个可以渲染数据的容器（本例中为`Path`）中时，你就减少了内存开销。

现在回想一下，`Path`与`System.Windows.Shapes`的任何其他成员具有相同的继承链，因此能够发送与其他`UIElement`相同的事件通知。因此，如果你在 Visual Studio 项目中定义相同的`<Path>`元素，只需处理鼠标事件，就可以确定用户是否点击了扫描线中的任何位置（请记住，Kaxaml 不允许你为已编写的标记处理事件）。

### `Path`建模“迷你语言”

在表 26-3 列出的所有类中，`PathGeometry`在 XAML 或代码方面配置起来最为复杂。这是因为`PathGeometry`的每个段都由包含各种段和图形的对象组成（例如，`ArcSegment`、`BezierSegment`、`LineSegment`、`PolyBezierSegment`、`PolyLineSegment`、`PolyQuadraticBezierSegment`等）。以下是一个`Path`对象的示例，其`Data`属性已设置为由各种图形和段组成的`<PathGeometry>`：

说实话，很少有程序员需要通过直接描述`Geometry`或`PathSegment`派生类来手动构建复杂的二维图像。在本章后面，你将学习如何将矢量图形转换为可在 XAML 中使用的路径语句。

即使有这些工具的帮助，定义复杂`Path`对象所需的 XAML 量也会非常庞大，因为数据包含各种`Geometry`或`PathSegment`派生类的完整描述。为了生成更简洁紧凑的标记，`Path`类被设计为能够理解一种专门的“迷你语言”。

例如，你可以将`Path`的`Data`属性设置为一个包含多个已知符号和定义要渲染形状的各种值的字符串字面量，而不是将其设置为`Geometry`和`PathSegment`派生类型的集合。下面是一个简单的示例，其输出结果如图 26-4 所示：

![A340876_8_En_26_Fig4_HTML.jpg](img/A340876_8_En_26_Fig4_HTML.jpg)

图 26-4.

路径迷你语言允许你紧凑地描述`Geometry`/`PathSegment`对象模型。

```
M 10,100 C 100,0 200,200 300,100 H 400
```

`M`命令（`move`的缩写）接受一个表示绘图起点的`X,Y`坐标。`C`命令接受一系列绘图点来渲染一条曲线（确切地说是三次贝塞尔曲线），而`H`则绘制一条水平线。

现在，老实说，你需要手动构建或解析包含路径迷你语言指令的字符串字面量的可能性微乎其微。但是，至少当你查看 XAML 生成的专用工具时，不会再感到惊讶。如果你有兴趣研究这种特定语法的细节，请在.NET Framework 4.7 SDK 文档中查找“Path Markup Syntax”。

## WPF 画刷和画笔

每个 WPF 图形渲染选项（形状、绘图和几何图形以及可视化元素）都广泛使用了画刷，它允许你控制二维表面内部的填充方式。WPF 提供了六种不同的画刷类型，它们都继承自`System.Windows.Media.Brush`。虽然`Brush`是抽象的，但表 26-4 中描述的子类可用于使用几乎任何可以想到的选项来填充区域。

表 26-4. WPF 画刷派生类型

| 画刷类型 | 含义 |
| :--- | :--- |
| `DrawingBrush` | 使用`Drawing`派生对象（`GeometryDrawing`、`ImageDrawing`或`VideoDrawing`）绘制区域 |
| `ImageBrush` | 使用图像（由`ImageSource`对象表示）绘制区域 |
| `LinearGradientBrush` | 使用线性渐变绘制区域 |
| `RadialGradientBrush` | 使用径向渐变绘制区域 |
| `SolidColorBrush` | 绘制单一颜色，通过`Color`属性设置 |
| `VisualBrush` | 使用`Visual`派生对象（`DrawingVisual`、`Viewport3DVisual`和`ContainerVisual`）绘制区域 |

`DrawingBrush`和`VisualBrush`类允许你基于现有的`Drawing`或`Visual`派生类构建画刷。这些画刷类在你使用 WPF 的其他两个图形选项（绘图或可视化元素）时使用，将在本章后面介绍。

顾名思义，`ImageBrush`允许你通过设置`ImageSource`属性来构建一个显示来自外部文件或嵌入应用程序资源的图像数据的画刷。其余的画刷类型（`LinearGradientBrush`和`RadialGradientBrush`）使用起来相当直接，尽管输入所需的 XAML 可能有点冗长。幸运的是，Visual Studio 支持集成的画刷编辑器，可以轻松生成风格化的画刷。

## 使用 Visual Studio 配置画刷

让我们更新你的 WPF 绘图程序`RenderingWithShapes`，以使用一些更有趣的画刷。到目前为止，你在工具栏上用于渲染数据的三个形状使用了简单的纯色，因此你可以使用简单的字符串字面量来捕获它们的值。为了增加一点趣味，你现在将使用集成的画刷编辑器。确保 IDE 中打开的是初始窗口的 XAML 编辑器，并选择`Ellipse`元素。现在，在属性窗口中，找到“Brush”类别，然后单击顶部的`Fill`属性（见图 26-5）。

![A340876_8_En_26_Fig5_HTML.jpg](img/A340876_8_En_26_Fig5_HTML.jpg)

图 26-5. 任何需要画刷的属性都可以使用集成的画刷编辑器进行配置

在画刷编辑器的顶部，你会看到一组所选项目“兼容画刷”的属性（即`Fill`、`Stroke`和`OpacityMask`）。在此之下，你会看到一系列选项卡，允许你配置不同类型的画刷，包括当前的纯色画刷。你可以使用颜色选择器工具以及 ARGB（Alpha、红、绿、蓝，其中“Alpha”控制透明度）编辑器来控制当前画刷的颜色。使用这些滑块和相关的颜色选择区域，你可以创建任何类型的纯色。使用这些工具更改`Ellipse`的`Fill`颜色，并查看生成的 XAML。你会注意到颜色以十六进制值存储，如下所示：

```xml
<Ellipse x:Name="myEllipse" Fill="#FFFFA500" ... />
```

更有趣的是，同一个编辑器允许你配置渐变画刷，这些画刷用于定义一系列颜色和过渡点。回想一下，这个画刷编辑器为你提供了一组选项卡，第一个选项卡允许你设置一个空画刷以不渲染输出。其他四个选项卡允许你设置纯色画刷（你刚刚检查过的）、渐变画刷、平铺画刷或图像画刷。

单击渐变画刷按钮，编辑器将显示一些新选项（见图 26-6）。左下角的三个按钮允许你选择线性渐变、选择径向渐变或反转渐变停止点。最底部的条带将显示每个渐变停止点的当前颜色，每个停止点由条带上的一个“拇指”标记。当你沿着渐变条拖动这些拇指时，你可以控制渐变偏移。此外，当你单击某个拇指时，你可以通过颜色选择器更改该特定渐变停止点的颜色。最后，如果你直接单击渐变条，则可以添加额外的渐变停止点。

花几分钟时间试用这个编辑器，构建一个包含三个渐变停止点的径向渐变画刷，并将其设置为你选择的颜色。图 26-6 显示了你刚刚构建的画刷，使用了三种不同的绿色阴影。

![A340876_8_En_26_Fig6_HTML.jpg](img/A340876_8_En_26_Fig6_HTML.jpg)

图 26-6. Visual Studio 画刷编辑器允许你构建基本的渐变画刷

完成后，IDE 将使用自定义画刷更新你的 XAML，并使用属性元素语法将其设置为兼容画刷的属性（本例中为`Ellipse`的`Fill`属性），如下所示：

```xml
<Ellipse x:Name="myEllipse">
    <Ellipse.Fill>
        <RadialGradientBrush>
            <GradientStop Color="#FF0A8C0A" Offset="0" />
            <GradientStop Color="#FF4CE64C" Offset="0.5" />
            <GradientStop Color="#FFE6FFE6" Offset="1" />
        </RadialGradientBrush>
    </Ellipse.Fill>
</Ellipse>
```

## 在代码中配置画刷

既然你已经为`Ellipse`的 XAML 定义构建了一个自定义画刷，那么相应的 C#代码就过时了，因为它仍然会渲染一个纯绿色的圆形。为了同步更新，请更新正确的`case`语句以使用你刚刚创建的同一个画刷。以下是必要的更新，它看起来比你预期的要复杂，仅仅是因为你通过`System.Windows.Media.ColorConverter`类将十六进制值转换为正确的`Color`对象（修改后的输出见图 26-7）：

```csharp
case "Circle":
    // 使用与 XAML 中相同的径向渐变画刷
    RadialGradientBrush brush = new RadialGradientBrush();
    brush.GradientStops.Add(new GradientStop(
        (Color)ColorConverter.ConvertFromString("#FF0A8C0A"), 0));
    brush.GradientStops.Add(new GradientStop(
        (Color)ColorConverter.ConvertFromString("#FF4CE64C"), 0.5));
    brush.GradientStops.Add(new GradientStop(
        (Color)ColorConverter.ConvertFromString("#FFE6FFE6"), 1));
    myEllipse.Fill = brush;
    break;
```

![A340876_8_En_26_Fig7_HTML.jpg](img/A340876_8_En_26_Fig7_HTML.jpg)

图 26-7. 绘制更具魅力的圆形！

```csharp
case SelectedShape.Circle:
    shapeToRender = new Ellipse() { Height = 35, Width = 35 };
    // 在代码中创建 RadialGradientBrush！
    RadialGradientBrush brush = new RadialGradientBrush();
    brush.GradientStops.Add(new GradientStop(
        (Color)ColorConverter.ConvertFromString("#FF77F177"), 0));
    brush.GradientStops.Add(new GradientStop(
        (Color)ColorConverter.ConvertFromString("#FF11E611"), 1));
```

## 配置 Pen

与画刷相比，`Pen` 是用于绘制几何图形边框的对象，对于 `Line` 或 `PolyLine` 类而言，则是用于绘制线条几何图形本身。具体来说，`Pen` 类允许你绘制指定粗细的线条，该粗细由 `double` 值表示。此外，`Pen` 还可以配置与 `Shape` 类中类似的属性，例如笔帽样式、点划线图案等。例如，你可以向形状添加以下标记来定义笔属性：

```xml

```

在许多情况下，你无需直接创建 `Pen` 对象，因为当你为属性（例如 `Shape` 派生类型以及其他 `UIElement` 的 `StrokeThickness`）赋值时，系统会间接完成此操作。然而，在处理 `Drawing` 派生类型（本章稍后介绍）时，构建自定义 `Pen` 对象会非常方便。Visual Studio 本身没有笔编辑器，但它允许你使用“属性”窗口配置所选项目的所有与描边相关的属性。

## 应用图形变换

为了结束关于使用形状的讨论，我们来谈谈变换这一主题。WPF 提供了许多扩展 `System.Windows.Media.Transform` 抽象基类的类。表 26-5 列出了许多关键的现成 `Transform` 派生类。

**表 26-5.** `System.Windows.Media.Transform` 类型的主要派生类

| 类型 | 用途 |
|------|----------------|
| `MatrixTransform` | 创建一个任意矩阵变换，用于在二维平面中操作对象或坐标系 |
| `RotateTransform` | 在二维 (x, y) 坐标系中，绕指定点顺时针旋转对象 |
| `ScaleTransform` | 在二维 (x, y) 坐标系中缩放对象 |
| `SkewTransform` | 在二维 (x, y) 坐标系中倾斜对象 |
| `TranslateTransform` | 在二维 (x, y) 坐标系中平移（移动）对象 |
| `TransformGroup` | 表示由其他 `Transform` 对象组成的复合 `Transform` |

变换可以应用于任何 `UIElement`（例如，`Shape` 的派生类以及 `Button` 控件、`TextBox` 控件等控件）。使用这些变换类，你可以按给定角度渲染图形数据；在表面上倾斜图像；以及以多种方式展开、缩小或翻转目标项。

> **注意：** 虽然变换对象可以在任何地方使用，但在处理 WPF 动画和自定义控件模板时，你会发现它们最为有用。正如你将在本章后面看到的，你可以使用 WPF 动画为自定义控件向最终用户提供视觉提示。

变换（或一组变换）可以通过两个常用属性 `LayoutTransform` 和 `RenderTransform` 分配给目标对象（例如 `Button`、`Path` 等）。

`LayoutTransform` 属性很有用，因为变换发生在元素被渲染到布局管理器之前，因此变换不会影响 z 轴排序操作（换句话说，变换后的图像数据不会重叠）。

另一方面，`RenderTransform` 属性发生在项目放入其容器之后，因此元素很可能以相互重叠的方式进行变换，具体取决于它们在容器中的排列方式。

### 初识变换

稍后你将向 `RenderingWithShapes` 项目添加一些变换逻辑。不过，要查看变换对象的实际效果，请打开 Kaxaml，在根 `Page` 或 `Window` 中定义一个简单的 `StackPanel`，并将 `Orientation` 属性设置为 `Horizontal`。现在，添加以下 `Rectangle`，它将使用 `RotateTransform` 对象以 45 度角绘制：

```xml

```

这是一个使用 `<SkewTransform>` 在表面上倾斜 20 度的 `<Button>`：

```xml

```

同样，这里有一个使用 `ScaleTransform` 缩放 20 度的 `Ellipse`（注意为初始 `Height` 和 `Width` 设置的值），以及一个应用了一组变换对象的 `TextBox`：

```xml

```

请注意，当应用变换时，你无需执行任何手动计算来正确响应命中测试、输入焦点等。WPF 图形引擎会为你处理这些任务。例如，在图 26-8 中，你可以看到 `TextBox` 仍然对键盘输入有响应。

![A340876_8_En_26_Fig8_HTML.jpg](img/A340876_8_En_26_Fig8_HTML.jpg)

**图 26-8.** 图形变换对象的结果

### 变换画布数据

现在，让我们将一些变换逻辑整合到你的 `RenderingWithShapes` 示例中。除了将变换对象应用于单个项目（例如 `Rectangle`、`TextBox` 等）之外，你还可以将变换对象应用于布局管理器，以变换所有内部数据。例如，你可以将主窗口的整个 `DockPanel` 以一定角度渲染。

```xml

...

```

对于这个示例来说，这有点极端，所以让我们添加最后一个（不那么激进的）功能，允许用户翻转整个 `Canvas` 及其包含的所有图形。首先，向你的 `ToolBar` 添加一个最终的 `ToggleButton`，定义如下：

```xml

```

在 `Click` 事件处理程序中，如果这个新的 `ToggleButton` 被点击，则创建一个 `RotateTransform` 对象，并通过 `LayoutTransform` 属性将其连接到 `Canvas` 对象。如果 `ToggleButton` 未被点击，则通过将同一属性设置为 `null` 来移除变换。

```csharp

private void flipCanvas_Click(object sender, RoutedEventArgs e)

{

    if (flipCanvas.IsChecked == true)

    {

        RotateTransform rotate = new RotateTransform(-180);

        canvasDrawingArea.LayoutTransform = rotate;

    }

    else

    {

        canvasDrawingArea.LayoutTransform = null;

    }

}

```

运行你的应用程序，并在画布区域添加大量图形，确保它们铺满边缘。如果你点击新按钮，你会发现形状数据会流出画布的边界！这是因为你尚未定义裁剪区域（见图 26-9）。

![A340876_8_En_26_Fig9_HTML.jpg](img/A340876_8_En_26_Fig9_HTML.jpg)

**图 26-9.** 哎呀！变换后你的数据流出了画布！

修复这个问题很简单。无需手动编写复杂的裁剪逻辑代码，只需将 `Canvas` 的 `ClipToBounds` 属性设置为 `true`，即可防止子元素在父元素边界之外渲染。如果你再次运行程序，你会发现数据不会溢出画布边界。

最后一个小修改与以下事实有关：当你按下切换按钮翻转画布，然后点击画布绘制新形状时，你点击的点并不是图形数据应用的点。相反，数据会渲染在鼠标光标上方。

要解决此问题，请在渲染发生之前（通过`RenderTransform`）将相同的变换对象应用于正在绘制的形状。以下是代码的关键部分：

```

private void canvasDrawingArea_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)

{

//omitted for brevity

if (flipCanvas.IsChecked == true)

{

RotateTransform rotate = new RotateTransform(-180);

shapeToRender.RenderTransform = rotate;

}

// Set top/left to draw in the canvas.

Canvas.SetLeft(shapeToRender, e.GetPosition(canvasDrawingArea).X);

Canvas.SetTop(shapeToRender, e.GetPosition(canvasDrawingArea).Y);

// Draw shape!

canvasDrawingArea.Children.Add(shapeToRender);

}

```

至此，你对`System.Windows.Shapes`、画笔和变换的探讨就结束了。在了解如何使用绘图和几何图形渲染图形之前，让我们看看如何利用 Visual Studio 简化原始图形的工作。

`源代码`

你可以在`Chapter` `26`子目录中找到`RenderingWithShapes`项目。

## 使用 Visual Studio 变换编辑器

在前面的示例中，你通过手动输入标记和编写一些 C# 代码来应用各种变换。虽然这确实很有用，但你会很高兴地知道，最新版本的 Visual Studio 附带了一个集成的变换编辑器。回想一下，任何 UI 元素都可以成为变换服务的接收者，包括包含各种 UI 元素的布局系统。为了说明 Visual Studio 变换编辑器的使用，创建一个名为`FunWithTransforms`的新 WPF 应用程序。

### 构建初始布局

首先，使用集成的网格编辑器将初始的`Grid`拆分为两列（具体大小无关紧要）。现在，在工具箱中找到`StackPanel`控件，并将其添加到`Grid`的第一列中，使其占据整个空间；然后向`StackPanel`中添加三个`Button`控件，如下所示：

将按钮的处理程序添加到代码页面，如下所示：

```

private void Skew(object sender, RoutedEventArgs e)

{

}

private void Rotate(object sender, RoutedEventArgs e)

{

}

private void Flip(object sender, RoutedEventArgs e)

{

}

```

为了完成 UI，在`Grid`的第二列中创建一个你选择的图形（使用本章讨论的任何技术）。示例中使用的标记如下所示：

图 26-10 显示了该示例的最终布局。

![A340876_8_En_26_Fig10_HTML.jpg](img/A340876_8_En_26_Fig10_HTML.jpg)

`图 26-10.` 变换示例的布局

### 在设计时应用变换

如前所述，Visual Studio 提供了一个集成的变换编辑器，可以在“属性”面板中找到。找到此区域，并确保展开“变换”部分以查看编辑器的`RenderTransform`和`LayoutTransform`部分（见图 26-11）。

![A340876_8_En_26_Fig11_HTML.jpg](img/A340876_8_En_26_Fig11_HTML.jpg)

`图 26-11.` 变换编辑器

与“画笔”部分类似，“变换”部分提供了许多选项卡，用于为当前选定的项目配置各种类型的图形变换。表 26-6 描述了每个变换选项，按从左到右评估每个选项卡的顺序列出。

`表 26-6.` Blend 变换选项

| 变换选项 | 含义 |
| --- | --- |
| `Translate` | 允许你在 X、Y 位置上偏移项目的位置。 |
| `Rotate` | 允许你在 360 度角度上旋转项目。 |
| `Scale` | 允许你在 X 和 Y 方向上按因子放大或缩小项目。 |
| `Skew` | 允许你在 X 和 Y 方向上按因子倾斜包含所选项目的边界框。 |
| `Center Point` | 当你旋转或翻转对象时，项目会相对于一个固定点移动，该点称为对象的中心点。默认情况下，对象的中心点位于对象的中心；但是，此变换允许你更改对象的中心点，以便围绕不同的点旋转或翻转对象。 |
| `Flip` | 基于 X 或 Y 中心点翻转所选项目。 |

我建议你使用自定义形状作为目标来测试这些变换中的每一个（只需按`Ctrl+Z`撤消上一个操作）。与“变换属性”面板的许多其他方面一样，每个变换部分都有一组独特的配置选项，随着你的尝试，这些选项应该会变得相当容易理解。例如，`Skew`变换编辑器允许你设置 X 和 Y 倾斜值，`Flip`变换编辑器允许你在 x 轴或 y 轴上翻转，等等。

### 在代码中变换画布

每个`Click`事件处理程序的实现将大致相同。你将配置一个变换对象并将其分配给`myCanvas`对象。然后，当你运行应用程序时，你可以单击一个按钮来查看应用变换的结果。以下是每个事件处理程序的完整代码（请注意，你正在设置`LayoutTransform`属性，以便形状数据保持相对于父容器的位置）：

```

private void Flip(object sender, System.Windows.RoutedEventArgs e)

{

myCanvas.LayoutTransform = new ScaleTransform(-1, 1);

}

private void Rotate(object sender, System.Windows.RoutedEventArgs e)

{

myCanvas.LayoutTransform = new RotateTransform(180);

}

private void Skew(object sender, System.Windows.RoutedEventArgs e)

{

myCanvas.LayoutTransform = new SkewTransform(40, -20);

}
```

# 源代码

你可以在`Chapter 26`子目录中找到`FunWithTransformations`项目。

## 使用绘图和几何图形渲染图形数据

虽然`Shape`类型允许你生成任何类型的交互式二维表面，但由于其丰富的继承链，它们会带来相当大的内存开销。尽管`Path`类可以通过使用包含的几何图形（而不是大量其他形状的集合）来帮助消除一些开销，但 WPF 提供了一个复杂的绘图和几何图形编程接口，可以渲染更轻量级的 2D 矢量图像。

此 API 的入口点是抽象的`System.Windows.Media.Drawing`类（位于`PresentationCore.dll`中），它本身除了定义一个用于保存渲染的边界矩形之外，几乎不做其他事情。`Drawing`类比`Shape`轻量得多，因为`UIElement`和`FrameworkElement`都不在其继承链中。

WPF 提供了各种扩展`Drawing`的类，每个类都代表一种特定的绘制内容的方式，如表 26-7 所述。

**表 26-7.** WPF Drawing 派生类型

| 类型 | 含义 |
| --- | --- |
| `DrawingGroup` | 用于将单独的`Drawing`派生对象的集合组合成一个单一的复合渲染。 |
| `GeometryDrawing` | 用于以非常轻量级的方式渲染 2D 形状。 |
| `GlyphRunDrawing` | 用于使用 WPF 图形渲染服务渲染文本数据。 |
| `ImageDrawing` | 用于将图像文件或几何图形集渲染到边界矩形中。 |
| `VideoDrawing` | 用于播放音频文件或视频文件。此类型只能通过过程代码充分利用。如果你想通过 XAML 播放视频，`MediaPlayer`类型是更好的选择。 |

## WPF 绘图与矢量图形

由于更加轻量级，`Drawing` 派生类型本身不支持处理输入事件，因为它们不是 `UIElements` 或 `FrameworkElements`（尽管可以通过编程方式执行命中测试逻辑）。

`Drawing` 派生类型与 `Shape` 派生类型的另一个关键区别在于，`Drawing` 派生类型无法自行渲染，因为它们并非派生自 `UIElement`！相反，派生类型必须放置在宿主对象（具体来说是 `DrawingImage`、`DrawingBrush` 或 `DrawingVisual`）中才能显示其内容。

`DrawingImage` 允许你将绘图和几何图形放置在 WPF `Image` 控件内部，该控件通常用于显示来自外部文件的数据。`DrawingBrush` 允许你基于绘图及其几何图形构建画笔，以便设置需要画笔的属性。最后，`DrawingVisual` 仅用于图形渲染的“视觉”层，该层完全由 C# 代码驱动。

尽管使用绘图比使用简单形状稍微复杂一些，但这种将图形组合与图形渲染解耦的方式使得 `Drawing` 派生类型比 `Shape` 派生类型更加轻量级，同时仍保留了关键服务。

## 使用几何图形构建 DrawingBrush

在本章前面部分，你使用一组几何图形填充了一个 `Path`，如下所示：

通过这样做，你从 `Path` 获得了交互性，但考虑到你的几何图形，它仍然相当轻量级。然而，如果你希望渲染相同的输出并且不需要任何（开箱即用的）交互性，你可以将相同的 `<GeometryGroup>` 放置在 `DrawingBrush` 内部，如下所示：

当你将一组几何图形放入 `DrawingBrush` 时，你还需要建立用于绘制边界的 `Pen` 对象，因为你不再从 `Shape` 基类继承 `Stroke` 属性。在这里，你创建了一个 `<Pen>`，其设置与之前 `Path` 示例中的 `Stroke` 和 `StrokeThickness` 值相同。

此外，由于你不再从 `Shape` 继承 `Fill` 属性，你还需要使用属性元素语法来定义一个画笔对象，用于 `<DrawingGeometry>`，这里是一个纯橙色画笔，就像之前的 `Path` 设置一样。

## 使用 DrawingBrush 进行绘制

现在你已经有了一个 `DrawingBrush`，你可以用它来设置任何需要画笔对象的属性的值。例如，如果你在 Kaxaml 中编写此标记，你可以使用属性元素语法将你的绘图绘制到整个 `Page` 表面，如下所示：

或者，你可以使用这个 `<DrawingBrush>` 来设置一个不同的、兼容画笔的属性，例如 `Button` 的 `Background` 属性。

无论你使用自定义的 `<DrawingBrush>` 设置哪个兼容画笔的属性，关键在于你正在渲染一个二维矢量图像，其开销远小于使用形状渲染的相同二维图像。

## 在 DrawingImage 中包含 Drawing 类型

`DrawingImage` 类型允许你将绘图几何图形插入到 WPF `<Image>` 控件中。请考虑以下内容：

在这种情况下，你的 `<GeometryDrawing>` 已被放置到 `<DrawingImage>` 中，而不是 `<DrawingBrush>` 中。使用这个 `<DrawingImage>`，你可以设置 `Image` 控件的 `Source` 属性。

## 处理矢量图像

你可能同意，对于图形艺术家来说，使用 Visual Studio 提供的工具和技术创建复杂的基于矢量的图像将非常具有挑战性。图形艺术家拥有自己的一套工具，可以生成令人惊叹的矢量图形。无论是 Visual Studio 还是其配套的 Expression Blend for Visual Studio，都不具备那种设计能力。在将矢量图像导入 WPF 应用程序之前，必须将它们转换为 `Path` 表达式。此时，你可以使用 Visual Studio 针对生成的对象模型进行编程。

> **注意**
> 你可以在下载文件的 `Chapter 26` 文件夹中找到所使用的图像 (`LaserSign.svg`) 以及导出的路径 (`LaserSign.xaml`) 数据。该图像最初来自维基百科，位于此文章：[`https://en.wikipedia.org/wiki/Hazard_symbol`](https://en.wikipedia.org/wiki/Hazard_symbol)。

### 将示例矢量图形文件转换为 XAML

在将复杂的图形数据（例如矢量图形）导入 WPF 应用程序之前，你需要将图形转换为路径数据。作为如何执行此操作的示例，从一个示例 `.svg` 图像文件开始，例如前面注意事项中引用的激光标志。然后下载并安装一个名为 Inkscape 的开源工具（位于 [`www.inkscape.org`](http://www.inkscape.org)）。使用 Inkscape，从章节下载文件中打开 `LaserSign.svg` 文件。系统可能会提示你升级格式。按图 26-12 所示填写选择。

![A340876_8_En_26_Fig12_HTML.jpg](img/A340876_8_En_26_Fig12_HTML.jpg)

**图 26-12.** 在 InkScape 中将 SVG 文件升级到最新格式

接下来的步骤起初看起来有点奇怪，但一旦你习惯了，这是一种将矢量图像转换为正确 XAML 的简单方法。当你对图像满意后，选择 **文件 ➤ 打印** 菜单选项。接下来，选择 **Microsoft XPS Document Writer** 作为打印机目标，然后点击 **打印**。在下一个屏幕上，输入文件名并选择文件保存位置；然后点击 **保存**。现在你有了一个完整的 `*.xps`（或 `*.oxps`）文件。

> **注意**
> 根据系统配置的多个变量，生成的文件将具有 `.xps` 或 `.oxps` 扩展名。无论哪种方式，过程都是相同的。

`*.xps` 和 `*.oxps` 格式实际上是 `.zip` 文件。将文件的扩展名重命名为 `.zip`，你就可以在文件资源管理器（或 7-zip，或你喜欢的存档工具）中打开该文件。你会看到它包含图 26-13 所示的层次结构。

![A340876_8_En_26_Fig13_HTML.jpg](img/A340876_8_En_26_Fig13_HTML.jpg)

**图 26-13.** 打印的 XPS 文件的文件夹层次结构

你需要的文件位于 `Pages` 目录（`Documents/1/Pages`）中，名为 `1.fpage`。使用文本编辑器打开该文件，并复制除 `<FixedPage>` 开始和结束标签之外的所有内容。然后可以将路径数据复制到 Kaxaml 中，并放置在主 `Window` 的 `Canvas` 内部。你的图像将显示在 XAML 窗口中！

### 将图形数据导入 WPF 项目

此时，创建一个名为 `InteractiveLaserSign` 的新 WPF 应用程序。将 `Window` 的大小调整为 `Height` 为 625，`Width` 为 675，并将 `Grid` 替换为 `Canvas`：

从 `1.fpage` 文件复制整个 XAML（不包括外部的 `FixedPage` 标签）并粘贴到 `Canvas` 控件中。在设计模式下查看 `Window`，你将看到该标志在你的应用程序中重现。

如果你查看 **文档大纲**，你会看到图像的每个部分都表示为一个 XAML `Path` 元素。如果你调整 `Window` 的大小，无论窗口变得多大，图像质量都保持不变。这是因为由 `Path` 元素表示的图像是使用绘图引擎和数学运算渲染的，而不是翻转像素。

### 与标志交互

回想一下，路由事件会进行隧道和冒泡，因此 `Canvas` 内部被点击的任何 `Path` 都可以由画布上的点击事件处理程序处理。将 `Canvas` 标记更新为以下内容：

```

<Canvas MouseLeftButtonDown="Canvas_MouseLeftButtonDown">

    <!-- Path 元素放在这里 -->

</Canvas>

使用以下代码添加事件处理程序：

```csharp
private void Canvas_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
{
    if (e.OriginalSource is Path p)
    {
        p.Fill = new SolidColorBrush(Colors.Red);
    }
}
```

现在，运行你的应用程序。点击线条以查看效果。

你现在已经了解了为复杂图形生成`Path`数据的过程，以及如何在代码中与图形数据进行交互。你可能也认同，专业图形设计师能够生成复杂的图形数据并将其导出为 XAML，这是非常强大的功能。一旦图形数据生成，开发者就可以导入标记并针对对象模型进行编程。

#### 源代码

你可以在`Chapter 26`子目录中找到`InteractiveLaserSign`项目。

## 使用视觉层渲染图形数据

使用 WPF 渲染图形数据的最后一种选择被称为视觉层。如前所述，你只能通过代码访问这一层（它不兼容 XAML）。虽然绝大多数 WPF 应用程序使用形状、图形和几何体就能很好地工作，但视觉层确实提供了渲染海量图形数据的最快可能方式。当你需要在大面积区域上渲染单个图像时，这个底层图形层也很有用。例如，如果你需要用一张纯静态图像填充窗口背景，视觉层是最快的方式。当你需要根据用户输入或其他条件快速切换窗口背景时，它也同样有用。

我不会花太多时间深入探讨 WPF 编程这一方面的细节，但让我们构建一个小示例程序来说明基础知识。

### 视觉基类及其派生子类

抽象的`System.Windows.Media.Visual`类类型提供了渲染图形所需的最小服务集（渲染、命中测试、变换），但它不支持额外的非视觉服务，这可能导致代码膨胀（输入事件、布局服务、样式和数据绑定）。`Visual`类是一个抽象基类。你需要使用其中一个派生类型来执行实际的渲染操作。WPF 提供了几个子类，包括`DrawingVisual`、`Viewport3DVisual`和`ContainerVisual`。

在本示例中，你将只关注`DrawingVisual`，这是一个轻量级的绘图类，用于渲染形状、图像或文本。

### 初探 DrawingVisual 类的使用

要使用`DrawingVisual`将数据渲染到表面上，你需要执行以下基本步骤：

1.  从`DrawingVisual`类获取一个`DrawingContext`对象。
2.  使用`DrawingContext`渲染图形数据。

这两个步骤是向表面渲染一些数据所需的最低要求。但是，如果你希望渲染的图形数据能够响应命中测试计算（这对于添加用户交互性很重要），你还需要执行以下额外步骤：

1.  更新你正在渲染的容器所维护的逻辑树和可视化树。
2.  重写`FrameworkElement`类中的两个虚方法，允许容器获取你创建的视觉数据。

稍后你将详细研究这最后两个步骤。首先，为了说明如何使用`DrawingVisual`类渲染 2D 数据，创建一个名为`RenderingWithVisuals`的新 WPF 应用程序。你的第一个目标是使用`DrawingVisual`动态地将数据分配给 WPF 的`Image`控件。首先更新窗口的 XAML 以处理`Loaded`事件，如下所示：

```xml
Title="Fun With Visual Layer" Height="350" Width="525"
Loaded="MainWindow_Loaded">
```

接下来，将`Grid`替换为`StackPanel`，并在`StackPanel`中添加一个`Image`，如下所示：

你的`<Image>`控件还没有`Source`值，因为这将在运行时发生。`Loaded`事件将使用`DrawingBrush`对象来完成构建内存中图形数据的工作。以下是`Loaded`事件处理程序的实现：

```csharp
private void MainWindow_Loaded(object sender, RoutedEventArgs e)
{
    const int TextFontSize = 30;
    // 创建一个 System.Windows.Media.FormattedText 对象。
    FormattedText text = new FormattedText("Hello Visual Layer!",
        new System.Globalization.CultureInfo("en-us"),
        FlowDirection.LeftToRight,
        new Typeface(this.FontFamily, FontStyles.Italic, FontWeights.DemiBold, FontStretches.UltraExpanded),
        TextFontSize,
        Brushes.Green,
        null,
        VisualTreeHelper.GetDpi(this).PixelsPerDip);

    // 创建一个 DrawingVisual，并获取 DrawingContext。
    DrawingVisual drawingVisual = new DrawingVisual();
    using(DrawingContext drawingContext = drawingVisual.RenderOpen())
    {
        // 现在，调用 DrawingContext 的任何方法来渲染数据。
        drawingContext.DrawRoundedRectangle(Brushes.Yellow, new Pen(Brushes.Black, 5),
            new Rect(5, 5, 450, 100), 20, 20);
        drawingContext.DrawText(text, new Point(20, 20));
    }

    // 使用 DrawingVisual 中的数据动态创建一个位图。
    RenderTargetBitmap bmp = new RenderTargetBitmap(500, 100, 100, 90, PixelFormats.Pbgra32);
    bmp.Render(drawingVisual);

    // 设置 Image 控件的 Source！
    myImage.Source = bmp;
}
```

## 使用视觉层进行渲染

这段代码引入了许多新的 WPF 类，我将在此简要说明（如果你感兴趣，请务必查看.NET Framework 4.7 SDK 文档以获取完整详细信息）。该方法首先创建一个新的`FormattedText`对象，该对象表示你正在构建的内存中图像的文本部分。如你所见，构造函数允许你指定许多属性，例如字体大小、字体系列、前景色和文本本身。

接下来，你通过对`DrawingVisual`实例调用`RenderOpen()`来获取必要的`DrawingContext`对象。在这里，你将一个带颜色的圆角矩形渲染到`DrawingVisual`中，然后渲染格式化的文本。在这两种情况下，你都是使用硬编码值将图形数据放入`DrawingVisual`中，这对于生产环境来说不一定是个好主意，但对于这个简单的测试来说是可以的。

> **注意**
>
> 请务必在.NET Framework 4.7 SDK 文档中查找`DrawingContext`类，以查看所有渲染成员。如果你过去使用过 Windows Forms 的`Graphics`对象，那么`DrawingContext`应该看起来很相似。

最后几条语句将`DrawingVisual`映射到一个`RenderTargetBitmap`对象，该对象是`System.Windows.Media.Imaging`命名空间的成员。这个类将获取一个视觉对象并将其转换为内存中的位图图像。之后，你设置`Image`控件的`Source`属性，果然，你将在图 26-14 中看到输出。

![A340876_8_En_26_Fig14_HTML.jpg](img/A340876_8_En_26_Fig14_HTML.jpg)

**图 26-14.** 使用视觉层渲染内存中的位图

> **注意**
>
> `System.Windows.Media.Imaging`命名空间包含许多额外的编码类，这些类允许你将内存中的`RenderTargetBitmap`对象以多种格式保存到物理文件中。有关更多信息，请查看`JpegBitmapEncoder`类（及其同类）。

### 将视觉数据渲染到自定义布局管理器

虽然使用`DrawingVisual`在 WPF 控件的背景上绘制很有趣，但更常见的做法是构建一个自定义布局管理器（`Grid`、`StackPanel`、`Canvas`等），该管理器在内部使用视觉层来渲染其内容。创建了这样的自定义布局管理器后，你可以将其插入到普通的`Window`（或`Page`或`UserControl`）中，让 UI 的一部分使用高度优化的渲染代理，而宿主`Window`的非关键方面则使用形状和图形来渲染剩余的图形数据。

如果你不需要专用布局管理器提供的额外功能，可以选择直接扩展`FrameworkElement`，它已具备包含可视化项的必要基础结构。为了演示如何实现，请在项目中插入一个名为`CustomVisualFrameworkElement`的新类。让此类继承自`FrameworkElement`，并导入`System.Windows`、`System.Windows.Input`和`System.Windows.Media`命名空间。

此类将维护一个`VisualCollection`类型的成员变量，其中包含两个固定的`DrawingVisual`对象（当然，你也可以通过鼠标操作向此集合添加新成员，但本示例将保持简单）。用以下新功能更新你的类：

```csharp
public class CustomVisualFrameworkElement : FrameworkElement
{
    // 我们正在构建的所有可视化对象的集合。
    VisualCollection theVisuals;

    public CustomVisualFrameworkElement()
    {
        // 用几个 DrawingVisual 对象填充 VisualCollection。
        // 构造函数参数表示可视化对象的所有者。
        theVisuals = new VisualCollection(this) { AddRect(), AddCircle() };
    }

    private Visual AddCircle()
    {
        DrawingVisual drawingVisual = new DrawingVisual();
        // 获取 DrawingContext 以创建新的绘图内容。
        using (DrawingContext drawingContext = drawingVisual.RenderOpen())
        {
            // 创建一个圆形并在 DrawingContext 中绘制它。
            Rect rect = new Rect(new Point(160, 100), new Size(320, 80));
            drawingContext.DrawEllipse(Brushes.DarkBlue, null, new Point(70, 90), 40, 50);
        }
        return drawingVisual;
    }

    private Visual AddRect()
    {
        DrawingVisual drawingVisual = new DrawingVisual();
        using (DrawingContext drawingContext = drawingVisual.RenderOpen())
        {
            Rect rect = new Rect(new Point(160, 100), new Size(320, 80));
            drawingContext.DrawRectangle(Brushes.Tomato, null, rect);
        }
        return drawingVisual;
    }
}
```

现在，在你可以在`Window`中使用这个自定义的`FrameworkElement`之前，必须重写之前提到的两个关键虚方法，这两个方法在渲染过程中由 WPF 内部调用。`GetVisualChild()`方法从子元素集合中返回指定索引处的子元素。只读属性`VisualChildrenCount`返回此可视化集合中的可视化子元素数量。这两个方法都很容易实现，因为你可以将实际工作委托给`VisualCollection`成员变量。

```csharp
protected override int VisualChildrenCount => theVisuals.Count;

protected override Visual GetVisualChild(int index)
{
    // 索引值必须大于零，因此进行合理性检查。
    if (index < 0 || index >= theVisuals.Count)
    {
        throw new ArgumentOutOfRangeException();
    }
    return theVisuals[index];
}
```

现在你已拥有足够的功能来测试自定义类。更新`Window`的 XAML 描述，将一个`CustomVisualFrameworkElement`对象添加到现有的`StackPanel`中。这样做需要你添加一个映射到.NET 命名空间的自定义 XML 命名空间。

运行程序时，你将看到如图 26-15 所示的结果。

![A340876_8_En_26_Fig15_HTML.jpg](img/A340876_8_En_26_Fig15_HTML.jpg)

**图 26-15.** 使用可视化层将数据渲染到自定义的`FrameworkElement`

### 响应命中测试操作

由于`DrawingVisual`不具备`UIElement`或`FrameworkElement`的任何基础结构，你需要以编程方式添加计算命中测试操作的能力。幸运的是，由于逻辑树和可视化树的概念，在可视化层中这相当容易实现。事实证明，当你编写一段 XAML 时，你实际上是在构建一个元素的逻辑树。然而，每个逻辑树背后都有一个更丰富的描述，称为可视化树，它包含更低级别的渲染指令。

第 27 章将更详细地探讨这些树，但现在只需理解：在你将这些自定义可视化对象注册到这些数据结构之前，你将无法执行命中测试操作。幸运的是，`VisualCollection`容器会为你处理这件事（这解释了为什么你需要将自定义`FrameworkElement`的引用作为构造函数参数传入）。

首先，更新`CustomVisualFrameworkElement`类，在类构造函数中使用标准 C#语法处理`MouseDown`事件，如下所示：

```csharp
```

this.MouseDown += CustomVisualFrameworkElement_MouseDown;

此处理程序的实现将调用`VisualTreeHelper.HitTest()`方法，以检查鼠标是否位于某个渲染可视化对象的边界内。为此，你需要向`HitTest()`指定一个`HitTestResultCallback`委托作为参数，该委托将执行计算。如果你点击一个可视化对象，你将在该可视化对象的倾斜渲染和原始渲染之间切换。将以下方法添加到你的`CustomVisualFrameworkElement`类中：

```csharp
void CustomVisualFrameworkElement_MouseDown(object sender, MouseButtonEventArgs e)
{
    // 确定用户点击的位置。
    Point pt = e.GetPosition((UIElement)sender);

    // 通过委托调用辅助函数，检查是否点击了某个可视化对象。
    VisualTreeHelper.HitTest(this, null,
        new HitTestResultCallback(myCallback), new PointHitTestParameters(pt));
}

public HitTestResultBehavior myCallback(HitTestResult result)
{
    // 如果点击了可视化对象，则在倾斜渲染和正常渲染之间切换。
    if (result.VisualHit.GetType() == typeof(DrawingVisual))
    {
        if (((DrawingVisual)result.VisualHit).Transform == null)
        {
            ((DrawingVisual)result.VisualHit).Transform = new SkewTransform(7, 7);
        }
        else
        {
            ((DrawingVisual)result.VisualHit).Transform = null;
        }
    }

    // 告诉 HitTest() 停止深入可视化树。
    return HitTestResultBehavior.Stop;
}
```

现在，再次运行你的程序。你应该能够点击任一渲染的可视化对象，并看到变换效果！虽然这只是一个使用 WPF 可视化层的简单示例，但请记住，你可以使用与处理 XAML 时相同的画笔、变换、画笔和布局管理器。因此，你已经对使用这些`Visual`派生类有了相当多的了解。

你可以在第 26 章的子目录中找到`RenderingWithVisuals`项目。

至此，我们对 Windows Presentation Foundation 图形渲染服务的研究就结束了。虽然你学到了许多有趣的主题，但事实上你只是触及了 WPF 图形能力的皮毛。我将留给你自己去深入探索形状、绘图、画笔、变换和可视化等主题（当然，在接下来的 WPF 章节中，你还会看到这些主题的一些额外细节）。

### 总结

由于 Windows Presentation Foundation 是一个图形密集型的 GUI API，因此我们拥有多种渲染图形输出的方式也就不足为奇了。本章首先研究了 WPF 应用程序可以做到这一点的三种方式（形状、绘图和可视化），并讨论了各种渲染基元，如画笔、画笔和变换。

请记住，当你需要构建交互式 2D 渲染时，形状使过程变得非常简单。然而，静态、非交互式的渲染可以通过使用绘图和几何图形以更优化的方式进行渲染，而可视化层（仅在代码中可访问）则为你提供了最大的控制和性能。

# 本章主题

本章将介绍三个重要且相互关联的主题，这些主题将加深你对 Windows Presentation Foundation (WPF) API 的理解。首先，你需要了解逻辑资源的作用。正如你将看到的，逻辑资源（也称为对象资源）系统是一种在 WPF 应用程序中命名和引用常用对象的方式。虽然逻辑资源通常用 XAML 编写，但也可以在过程代码中定义。

接下来，你将学习如何定义、执行和控制动画序列。无论你之前怎么想，WPF 动画并不仅限于视频游戏或多媒体应用程序。在 WPF API 下，动画可以非常微妙，例如让按钮在获得焦点时发光，或者扩展 `DataGrid` 中选中行的大小。理解动画是构建自定义控件模板的关键（本章后面会讲到）。

然后，你将探索 WPF 样式和模板的作用。就像使用 CSS 或 ASP.NET 主题引擎的网页一样，WPF 应用程序可以为一系列控件定义通用的外观和风格。你可以在标记中定义这些样式，并将其存储为对象资源以供以后使用，还可以在运行时动态应用它们。最后的示例将教你如何构建自定义控件模板。

## 理解 WPF 资源系统

你的第一个任务是研究嵌入和访问应用程序资源的主题。WPF 支持两种类型的资源。第一种是二进制资源，这类资源通常包括大多数程序员传统意义上认为的资源（嵌入的图像文件或声音剪辑、应用程序使用的图标等）。

第二种类型称为对象资源或逻辑资源，它表示一个命名的 .NET 对象，可以在整个应用程序中打包和重用。虽然任何 .NET 对象都可以打包为对象资源，但逻辑资源在处理任何类型的图形数据时特别有用，因为你可以定义常用的图形基元（画笔、钢笔、动画等），并在需要时引用它们。

## 处理二进制资源

在讨论对象资源之前，让我们快速了解一下如何将二进制资源（例如图标或图像文件，如公司徽标或动画图像）打包到应用程序中。如果你想跟着做，请创建一个名为 `BinaryResourcesApp` 的新 WPF 应用程序。更新初始窗口的标记以处理 `Window Loaded` 事件，并使用 `DockPanel` 作为布局根元素，如下所示：

```xml
Title="Fun with Binary Resources" Height="500" Width="649" Loaded="MainWindow_OnLoaded">
```

现在，假设你的应用程序需要根据用户输入在窗口的某个部分显示三个图像文件之一。WPF 的 `Image` 控件不仅可以显示典型的图像文件（`*.bmp`、`*.gif`、`*.ico`、`*.jpg`、`*.png`、`*.wdp` 或 `*.tiff`），还可以显示 `DrawingImage` 中的数据（如第 26 章所述）。你可以为窗口构建一个 UI，其中包含一个带有“上一张”和“下一张”按钮的简单工具栏的 `DockPanel`。在此工具栏下方，你可以放置一个 `Image` 控件，该控件当前未设置 `Source` 属性的值，如下所示：

接下来，添加以下空事件处理程序（除非你使用 Visual Studio 添加了处理程序，在这种情况下它们已经在你的代码文件中）：

```csharp
private void MainWindow_OnLoaded(object sender, RoutedEventArgs e)
{
}

private void btnPreviousImage_Click(object sender, RoutedEventArgs e)
{
}

private void btnNextImage_Click(object sender, RoutedEventArgs e)
{
}
```

当窗口加载时，图像将被添加到一个集合中，“上一张”和“下一张”按钮将循环浏览该集合。现在应用程序框架已经就绪，让我们研究一下实现此功能的不同选项。

## 在项目中包含松散资源文件

一种选择是将图像文件作为松散文件集放在应用程序安装路径的子目录中。首先，向项目添加一个新文件夹（命名为 `Images`）。右键单击该文件夹并选择“添加”➤“现有项”，将一些图像添加到该文件夹中。确保在“添加现有项”对话框中将文件筛选器更改为 `*.*`，以便显示图像文件。你可以添加自己的图像文件，或使用可下载代码中名为 `Deer.jpg`、`Dogs.jpg` 和 `Welcome.jpg` 的三个图像文件。

## 配置松散资源

要在项目生成时将 `\Images` 文件夹的内容复制到 `\bin\Debug` 文件夹，请先在解决方案资源管理器中选择所有图像。然后，在仍选中这些图像的情况下，右键单击并选择“属性”以打开“属性”窗口。将 `生成操作` 属性设置为 `内容`，并将 `复制到输出目录` 属性设置为 `始终复制`（见图 27-1）。

![A340876_8_En_27_Fig1_HTML.jpg](img/A340876_8_En_27_Fig1_HTML.jpg)

**图 27-1.** 配置图像数据以复制到输出目录

> **注意**
> 你也可以选择 `如果较新则复制`，如果你正在构建包含大量内容的大型项目，这将节省时间。对于此示例，`始终复制` 完全没问题。

如果你生成项目，现在可以单击解决方案资源管理器的“显示所有文件”按钮，并查看 `\bin\Debug` 目录下复制的 `Image` 文件夹（你可能需要单击“刷新”按钮）。

## 以编程方式加载图像

WPF 提供了一个名为 `BitmapImage` 的类，它属于 `System.Windows.Media.Imaging` 命名空间。此类允许你从图像文件加载数据，该文件的位置由 `System.Uri` 对象表示。添加一个 `List<BitmapImage>` 来保存所有图像，以及一个 `int` 来存储当前显示图像的索引。

```csharp
// 一个 BitmapImage 文件的列表。
List<BitmapImage> _images = new List<BitmapImage>();

// 列表中的当前位置。
private int _currImage = 0;
```

在窗口的 `Loaded` 事件中，填充图像列表，然后将 `Image` 控件的源设置为列表中的第一个图像。

```csharp
private void MainWindow_OnLoaded(object sender, RoutedEventArgs e)
{
    try
    {
        string path = Environment.CurrentDirectory;
        // 窗口加载时从磁盘加载这些图像。
        _images.Add(new BitmapImage(new Uri($@"{path}\Images\Deer.jpg")));
        _images.Add(new BitmapImage(new Uri($@"{path}\Images\Dogs.jpg")));
        _images.Add(new BitmapImage(new Uri($@"{path}\Images\Welcome.jpg")));
        // 显示列表中的第一个图像。
        imageHolder.Source = _images[_currImage];
    }
    catch (Exception ex)
    {
        MessageBox.Show(ex.Message);
    }
}
```

接下来，实现“上一张”和“下一张”处理程序以循环浏览图像。如果用户到达列表末尾，则从开头重新开始，反之亦然。

```csharp
private void btnPreviousImage_Click(object sender, RoutedEventArgs e)
{
    if (--_currImage = _images.Count)
    {
        _currImage = 0;
    }
    imageHolder.Source = _images[_currImage];
}
```

此时，你可以运行程序并浏览每张图片。

## 嵌入应用程序资源

如果你希望将图像文件作为二进制资源直接编译到 .NET 程序集中，请在解决方案资源管理器中选择图像文件（在 `\Images` 文件夹中，而不是在 `\bin\Debug\Images` 文件夹中）。将 `生成操作` 属性设置为 `资源`，并将 `复制到输出目录` 属性设置为 `不复制`（见图 27-2）。

![A340876_8_En_27_Fig2_HTML.jpg](img/A340876_8_En_27_Fig2_HTML.jpg)

**图 27-2.** 将图像配置为嵌入资源

现在，使用 Visual Studio 的“生成”菜单，选择“清理解决方案”选项以清除 `\bin\Debug\Images` 目录的当前内容，然后重新生成项目。刷新解决方案资源管理器，观察 `\bin\Debug\Images` 目录中数据已消失。使用当前的生成选项，你的图形数据不再复制到输出文件夹，而是嵌入到程序集本身中。这确保了资源的存在，但也会增加编译后程序集的大小。

你需要修改代码，通过从编译后的程序集中提取这些图像来将它们加载到列表中。

```csharp
// 从程序集中提取，然后加载图像
_images.Add(new BitmapImage(new Uri(@"/Images/Deer.jpg", UriKind.Relative)));
_images.Add(new BitmapImage(new Uri(@"/Images/Dogs.jpg", UriKind.Relative)));
_images.Add(new BitmapImage(new Uri(@"/Images/Welcome.jpg", UriKind.Relative)));
```

在这种情况下，你不再需要确定安装路径，只需按名称列出资源即可，这已经考虑了原始子目录的名称。另外请注意，在创建 `Uri` 对象时，你指定了 `UriKind` 值为 `Relative`。此时，你的可执行文件是一个独立的实体，可以从机器上的任何位置运行，因为所有编译后的数据都在二进制文件中。

#### 源代码

你可以在 `Chapter` `27` 子目录中找到 `BinaryResourcesApp`。

## 使用对象（逻辑）资源

在构建 WPF 应用程序时，通常会在窗口内的多个位置，或者跨多个窗口或项目，定义一段可复用的 XAML。例如，假设你创建了一个完美的线性渐变画笔，它由十行标记组成。现在，你想将该画笔用作项目中所有 `Button` 控件（共八个窗口）的背景色，总计十六个 `Button` 控件。

最糟糕的做法是将 XAML 复制粘贴到每个控件上。显然，这将是一场维护噩梦，因为每次想要调整画笔的外观和感觉时，都需要进行大量修改。

值得庆幸的是，对象资源允许你定义一段 XAML，为其命名，并将其存储在合适的字典中供以后使用。与二进制资源类似，对象资源通常会被编译到需要它们的程序集中。但是，你无需为此修改 `生成操作` 属性。只要将 XAML 放在正确的位置，编译器就会处理其余的事情。

使用对象资源是 WPF 开发的重要组成部分。你将看到，对象资源可能比自定义画笔复杂得多。你可以定义基于 XAML 的动画、3D 渲染、自定义控件样式、数据模板、控件模板等，并将每一个打包为可复用资源。

### Resources 属性的作用

如前所述，对象资源必须放置在合适的字典对象中，才能在应用程序中使用。目前，`FrameworkElement` 的每个派生类都支持一个 `Resources` 属性。该属性封装了一个 `ResourceDictionary` 对象，其中包含已定义的对象资源。`ResourceDictionary` 可以容纳任何类型的项，因为它基于 `System.Object` 类型操作，并且可以通过 XAML 或过程代码进行操作。

在 WPF 中，所有控件、`Window`、`Page`（用于构建导航应用程序时）和 `UserControl` 都继承自 `FrameworkElement`，因此几乎所有小部件都提供了对 `ResourceDictionary` 的访问。此外，`Application` 类虽然不继承 `FrameworkElement`，但也支持一个同名的 `Resources` 属性，用于相同的目的。

### 定义窗口级资源

为了开始探索对象资源的作用，创建一个名为 `ObjectResourcesApp` 的新 WPF 应用程序，并将初始的 `Grid` 更改为水平对齐的 `StackPanel` 布局管理器。在此 `StackPanel` 中，定义两个 `Button` 控件，如下所示（你实际上不需要太多内容来说明对象资源的作用，所以这样就可以了）：

现在，选择“确定”按钮，并使用集成的画笔编辑器（在第 26 章中讨论过）将 `Background` 颜色属性设置为自定义画笔类型。完成此操作后，请注意画笔是如何嵌入在 `<Button>` 和 `</Button>` 标签范围内的，如下所示：

为了让“取消”按钮也能使用此画笔，你应该将 `<RadialGradientBrush>` 的作用域提升到父元素的资源字典中。例如，如果将其移动到 `<StackPanel>` 中，则两个按钮都可以使用相同的画笔，因为它们都是布局管理器的子元素。更好的是，你可以将画笔打包到 `Window` 本身的资源字典中，这样窗口的所有内容都可以使用它。

当需要定义资源时，你使用属性元素语法来设置所有者的 `Resources` 属性。你还需要为资源项指定一个 `x:Key` 值，窗口的其他部分在引用该对象资源时将使用此值。请注意，`x:Key` 和 `x:Name` 是不同的！`x:Name` 属性允许你在代码文件中将对象作为成员变量访问，而 `x:Key` 属性允许你引用资源字典中的项。

Visual Studio 允许你使用其各自的“属性”窗口将资源提升到更高作用域。为此，首先找到包含要打包为资源的复杂对象的属性（在此示例中为 `Background` 属性）。在该属性的右侧有一个小方块，单击它会打开一个弹出菜单。从中选择“转换为新资源”选项（参见图 27-3）。

![A340876_8_En_27_Fig3_HTML.jpg](img/A340876_8_En_27_Fig3_HTML.jpg)

**图 27-3.** 将复杂对象移动到资源容器中

系统会要求你为资源命名（`myBrush`）并指定放置位置。对于此示例，保留当前文档的默认选择（参见图 27-4）。

![A340876_8_En_27_Fig4_HTML.jpg](img/A340876_8_En_27_Fig4_HTML.jpg)

**图 27-4.** 命名对象资源

完成后，你将看到画笔已移动到 `Window.Resources` 标签内。

并且 `Button` 控件的 `Background` 已更新为使用新资源。

```
创建资源向导会将新资源创建为 `DynamicResource`。稍后你将在文本中了解 `DynamicResource`，但现在，请将其更改为 `StaticResource`，如下所示：
```

要查看其好处，请将“取消”`Button` 的 `Background` 属性更新为相同的 `StaticResource`，你就可以看到复用的效果。

```
{StaticResource} 标记扩展
```

`{StaticResource}` 标记扩展仅应用一次资源（在初始化时），并在应用程序的生命周期内保持与原始对象的“连接”。某些属性（例如渐变停止点）会更新，但例如，如果你创建了一个新的 `Brush`，控件将不会更新。要查看实际效果，请为每个 `Button` 控件添加 `Name` 和 `Click` 事件处理程序，如下所示：

接下来，将以下代码添加到 `Ok_OnClick()` 事件处理程序中：

```
private void Ok_OnClick(object sender, RoutedEventArgs e)
{
    // 获取画笔并进行更改。
    var b = (RadialGradientBrush)Resources["myBrush"];
    b.GradientStops[1] = new GradientStop(Colors.Black, 0.0);
}
```

**注意**

你正在使用 `Resources` 索引器按名称定位资源。但请注意，如果找不到资源，这将引发运行时异常。你也可以使用 `TryFindResource()` 方法，该方法不会引发运行时错误；如果找不到指定资源，它只会返回 `null`。

运行程序并点击确定 `Button`，你会看到渐变效果相应变化。现在，将以下代码添加到 `Cancel_OnClick()` 事件处理程序中：

```
private void Cancel_OnClick(object sender, RoutedEventArgs e)
{
    // 将一个全新的画刷放入 myBrush 槽中。
    Resources["myBrush"] = new SolidColorBrush(Colors.Red);
}
```

再次运行程序，点击取消 `Button`，但什么也没发生！

## `{DynamicResource}` 标记扩展

属性也可以使用 `DynamicResource` 标记扩展。为了查看区别，将取消 `Button` 的标记更改为以下内容：

```
<Button Background="{DynamicResource myBrush}" Content="Cancel" />
```

这次，当你点击取消 `Button` 时，取消 `Button` 的背景会改变，但确定 `Button` 的背景保持不变。这是因为 `{DynamicResource}` 标记扩展能够检测底层键控对象是否已被新对象替换。正如你可能猜到的，这需要一些额外的运行时基础设施，因此通常应坚持使用 `{StaticResource}`，除非你知道某个对象资源将在运行时被替换为不同的对象，并且希望所有使用该资源的项都得到通知。

## 应用程序级资源

当窗口的资源字典中包含对象资源时，窗口中的所有项都可以自由使用它，但应用程序中的其他窗口则不能。在应用程序中共享资源的解决方案是在应用程序级别（而非窗口级别）定义对象资源。在 Visual Studio 中无法自动完成此操作，因此只需将当前画刷对象从 `<Windows.Resources>` 范围中剪切出来，并将其放置到 `App.xaml` 文件中的 `<Application.Resources>` 范围内。

现在，应用程序中的任何其他窗口或控件都可以自由使用同一个画刷。如果你想设置控件的 `Background` 属性，应用程序级资源可供选择，如图 27-5 所示。

![A340876_8_En_27_Fig5_HTML.jpg](img/A340876_8_En_27_Fig5_HTML.jpg)

图 27-5. 应用应用程序级资源

## 定义合并资源字典

应用程序级资源通常已经足够好，但它们无助于跨项目重用。在这种情况下，你需要定义所谓的合并资源字典。可以将其视为 WPF 资源的类库；它只不过是一个包含资源集合的 `.xaml` 文件。单个项目可以根据需要拥有任意数量的此类文件（一个用于画刷，一个用于动画等），每个文件都可以通过“项目”菜单激活的“添加新项”对话框插入（见图 27-6）。

![A340876_8_En_27_Fig6_HTML.jpg](img/A340876_8_En_27_Fig6_HTML.jpg)

图 27-6. 插入新的合并资源字典

在新的 `MyBrushes.xaml` 文件中，剪切 `Application.Resources` 范围内的当前资源，并将它们移动到你的字典中，如下所示：

```xml
<ResourceDictionary
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
    <LinearGradientBrush x:Key="myBrush">
        <GradientStop Offset="0.0" Color="Yellow" />
        <GradientStop Offset="0.5" Color="Red" />
        <GradientStop Offset="1.0" Color="Blue" />
    </LinearGradientBrush>
</ResourceDictionary>
```

尽管此资源字典是你的项目的一部分，但所有资源字典都必须合并（通常在应用程序级别）到现有的资源字典中才能使用。为此，请在 `App.xaml` 文件中使用以下格式（请注意，可以通过在 `<ResourceDictionary.MergedDictionaries>` 范围内添加多个 `<ResourceDictionary>` 元素来合并多个资源字典）：

```xml
<Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <ResourceDictionary Source="MyBrushes.xaml" />
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
</Application.Resources>
```

这种方法的问题在于，每个资源文件都必须添加到需要这些资源的每个项目中。共享资源的更好方法是定义一个 .NET 类库在项目之间共享，接下来你将执行此操作。

## 定义纯资源程序集

构建纯资源程序集的最简单方法是从一个 WPF 用户控件库项目开始。通过 Visual Studio 的“添加”➤“新建项目”菜单选项，将这样一个项目（命名为 `MyBrushesLibrary`）添加到当前解决方案中（见图 27-7）。

![A340876_8_En_27_Fig7_HTML.jpg](img/A340876_8_En_27_Fig7_HTML.jpg)

图 27-7. 添加用户控件库作为纯资源库的起点

现在，从项目中删除 `UserControl1.xaml` 文件。接下来，将 `MyBrushes.xaml` 文件拖放到你的 `MyBrushesLibrary` 项目中，并将其从 `ObjectResourcesApp` 项目中删除。最后，在 `MyBrushesLibrary` 项目中打开 `MyBrushes.xaml`，并将文件中的 `x:local` 命名空间更改为 `clr-namespace:MyBrushesLibrary`。你的 `MyBrushes.xaml` 文件应如下所示：

```xml
<ResourceDictionary
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="clr-namespace:MyBrushesLibrary">
    <LinearGradientBrush x:Key="myBrush">
        <GradientStop Offset="0.0" Color="Yellow" />
        <GradientStop Offset="0.5" Color="Red" />
        <GradientStop Offset="1.0" Color="Blue" />
    </LinearGradientBrush>
</ResourceDictionary>
```

编译你的用户控件库项目。接下来，使用“添加引用”对话框从 `ObjectResourcesApp` 项目引用此库。现在，将这些二进制资源合并到 `ObjectResourcesApp` 项目的应用程序级资源字典中。然而，这样做需要一些相当奇特的语法，如下所示：

```xml
<Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <ResourceDictionary Source="MyBrushesLibrary;component/MyBrushes.xaml" />
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
</Application.Resources>
```

首先，请注意此字符串对空格敏感。如果分号或正斜杠周围有多余的空格，将会产生错误。字符串的第一部分是外部库的友好名称（无文件扩展名）。在分号之后，键入单词 `Component`，后跟已编译二进制资源的名称，该名称将与原始 XAML 资源字典相同。

至此，对 WPF 资源管理系统的探讨就结束了。你将在大多数（如果不是全部）应用程序中充分利用这些技术。接下来，让我们研究一下 Windows Presentation Foundation 的集成动画 API。

### 源代码

你可以在 `Chapter` `27` 子目录中找到 `ObjectResourcesApp` 项目。

## 理解 WPF 的动画服务

除了你在第 26 章中研究的图形渲染服务之外，WPF 还提供了一个支持动画服务的编程接口。*动画*一词可能会让人联想到旋转的公司徽标、一系列旋转的图像资源（以提供运动错觉）、在屏幕上弹跳的文本，或特定类型的程序，如视频游戏或多媒体应用程序。

虽然 WPF 的动画 API 当然可以用于此类目的，但任何时候你想为应用程序增添额外的魅力时，都可以使用动画。例如，你可以为屏幕上的按钮构建一个动画，当鼠标光标悬停在其边界内时，按钮会稍微放大（一旦鼠标光标移出边界，按钮就会缩小回原样）。或者，你可以为窗口设置动画，使其以特定的视觉外观关闭，例如慢慢淡出为透明。更侧重于业务应用程序的用途是淡入应用程序屏幕上的错误消息，以改善用户体验。事实上，WPF 的动画支持可以用于任何类型的应用程序（业务应用程序、多媒体程序、视频游戏等），只要你希望提供更具吸引力的用户体验。

# WPF 动画概述

与 WPF 的许多其他方面一样，构建动画的概念本身并不新鲜。新鲜的是，与您过去可能使用过的其他 API（包括 Windows Forms）不同，开发人员无需手动编写必要的基础设施。在 WPF 下，无需创建用于推进动画序列的后台线程或计时器，无需定义自定义类型来表示动画，无需擦除和重绘图像，也无需处理繁琐的数学计算。与 WPF 的其他方面一样，您可以完全使用 XAML、完全使用 C# 代码或结合使用两者来构建动画。

> **注意**
>
> Visual Studio 不支持使用 GUI 动画工具来创作动画。如果您使用 Visual Studio 创作动画，则需要直接键入 XAML。然而，Blend for Visual Studio（随 Visual Studio 2017 一起提供的配套产品）确实内置了动画编辑器，可以大大简化您的工作。

## 动画类类型的作用

要理解 WPF 的动画支持，您必须首先研究 `System.Windows.Media.Animation` 命名空间（位于 `PresentationCore.dll` 中）中的动画类。在这里，您会发现超过 100 种不同的类类型，它们都使用 `Animation` 标记命名。

所有这些类都可以分为三大类。首先，任何遵循 `DataType` `Animation` 命名约定的类（例如 `ByteAnimation`、`ColorAnimation`、`DoubleAnimation`、`Int32Animation` 等）都允许您处理线性插值动画。这使您能够随时间平滑地将值从起始值更改为最终值。

其次，遵循 `DataType` `AnimationUsingKeyFrames` 命名约定的类（例如 `StringAnimationUsingKeyFrames`、`DoubleAnimationUsingKeyFrames`、`PointAnimationUsingKeyFrames` 等）代表“关键帧动画”，它允许您在一段时间内循环遍历一组定义的值。例如，您可以使用关键帧通过循环遍历一系列单个字符来更改按钮的标题。

最后，遵循 `DataType` `AnimationUsingPath` 命名约定的类（例如 `DoubleAnimationUsingPath`、`PointAnimationUsingPath` 等）是基于路径的动画，允许您沿着定义的路径动画化对象。举例来说，如果您正在构建一个 GPS 应用程序，您可以使用基于路径的动画沿着到达用户目的地的最快行驶路线移动一个项目。

现在，显然，这些类并非用于以某种方式直接将动画序列提供给特定数据类型的变量（毕竟，您如何使用 `Int32Animation` 来动画化值“9”呢？）。

例如，考虑 `Label` 类型的 `Height` 和 `Width` 属性，它们都是包装 `double` 的依赖属性。如果您想定义一个动画来增加标签的高度，您可以将 `DoubleAnimation` 对象连接到 `Height` 属性，并让 WPF 负责执行实际动画的细节。再举一个例子，如果您想在五秒钟内将画笔类型的颜色从绿色过渡到黄色，您可以使用 `ColorAnimation` 类型来实现。

需要明确的是，这些 `Animation` 类可以连接到给定对象的任何匹配基础类型的依赖属性。如第 25 章所述，依赖属性是一种特殊形式的属性，许多 WPF 服务（包括动画、数据绑定和样式）都需要它。

按照惯例，依赖属性被定义为类的静态只读字段，并通过在常规属性名称后添加 `Property` 后缀来命名。例如，`Button` 的 `Height` 属性的依赖属性在代码中使用 `Button.HeightProperty` 访问。

## `To`、`From` 和 `By` 属性

所有 `Animation` 类都定义了以下一些关键属性，用于控制执行动画的起始值和结束值：

*   `To`：此属性表示动画的结束值。
*   `From`：此属性表示动画的起始值。
*   `By`：此属性表示动画改变其起始值的总量。

尽管所有 `Animation` 类都支持 `To`、`From` 和 `By` 属性，但它们并非通过基类的虚拟成员来接收这些属性。原因是这些属性包装的基础类型差异很大（整数、颜色、`Thickness` 对象等），使用单个基类来表示所有可能性会导致复杂的编码结构。

与此相关，您可能还想知道为什么没有使用 .NET 泛型来定义一个带有单个类型参数的泛型动画类（例如 `Animate<T>`）。同样，由于用于动画化依赖属性的基础数据类型非常多（颜色、向量、`int`、`string` 等），这不会像您期望的那样成为一个干净的解决方案（更不用说 XAML 对泛型类型的支持有限）。

## `Timeline` 基类的作用

尽管没有使用单个基类来定义虚拟的 `To`、`From` 和 `By` 属性，但 `Animation` 类确实共享一个公共基类：`System.Windows.Media.Animation.Timeline`。此类型提供了许多附加属性来控制动画的节奏，如下表 27-1 所述。

**表 27-1. `Timeline` 基类的关键成员**

| 属性 | 含义 |
| :--- | :--- |
| `AccelerationRatio`、`DecelerationRatio`、`SpeedRatio` | 这些属性可用于控制动画序列的整体节奏。 |
| `AutoReverse` | 此属性获取或设置一个值，该值指示时间线在完成正向迭代后是否反向播放（默认值为 `false`）。 |
| `BeginTime` | 此属性获取或设置此时间线应开始的时间。默认值为 0，表示动画立即开始。 |
| `Duration` | 此属性允许您设置播放时间线的持续时间。 |
| `FillBehavior`、`RepeatBehavior` | 这些属性用于控制时间线完成后应发生什么（重复动画、不执行任何操作等）。 |

## 在 C# 代码中创作动画

具体来说，您将构建一个包含 `Button` 的 `Window`，该按钮具有一个奇特的行为：每当鼠标进入其表面区域时，它就会（基于左上角）旋转。首先创建一个名为 `SpinningButtonAnimationApp` 的新 WPF 应用程序。将初始标记更新为以下内容（请注意，您正在处理按钮的 `MouseEnter` 事件）：

```xml
<Window x:Class="SpinningButtonAnimationApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Spinning Button" Height="200" Width="300">
    <Grid>
        <Button x:Name="btnSpinner" Width="100" Height="50"
                MouseEnter="btnSpinner_MouseEnter"
                Click="btnSpinner_OnClick">
            Spin Me!
        </Button>
    </Grid>
</Window>
```

# 动画编程指南

在代码隐藏文件中，导入 `System.Windows.Media.Animation` 命名空间，并在窗口的 C# 代码文件中添加以下代码：

```csharp
using System.Windows.Media.Animation;
using System.Windows.Media;

namespace SpinningButtonAnimationApp
{
    public partial class MainWindow : Window
    {
        private bool _isSpinning = false;

        private void btnSpinner_MouseEnter(object sender, MouseEventArgs e)
        {
            if (!_isSpinning)
            {
                _isSpinning = true;
                // 创建一个 DoubleAnimation 对象，并注册 Completed 事件。
                var dblAnim = new DoubleAnimation();
                dblAnim.Completed += (o, s) => { _isSpinning = false; };
                // 设置起始值和结束值。
                dblAnim.From = 0;
                dblAnim.To = 360;
                // 现在，创建一个 RotateTransform 对象，并将其设置到按钮的 RenderTransform 属性。
                var rt = new RotateTransform();
                btnSpinner.RenderTransform = rt;
                // 现在，动画化 RotateTransform 对象。
                rt.BeginAnimation(RotateTransform.AngleProperty, dblAnim);
            }
        }

        private void btnSpinner_OnClick(object sender, RoutedEventArgs e)
        {
        }
    }
}
```

该方法的第一个主要任务是配置一个 `DoubleAnimation` 对象，该对象将从值 0 开始，到值 360 结束。请注意，您还需要处理此对象的 `Completed` 事件，以切换一个类级别的 `bool` 变量，该变量用于确保如果当前正在执行动画，则不会“重置”它重新开始。

接下来，您创建一个 `RotateTransform` 对象，该对象连接到 `Button` 控件（`btnSpinner`）的 `RenderTransform` 属性。最后但同样重要的是，您通知 `RenderTransform` 对象使用 `DoubleAnimation` 对象开始对其 `Angle` 属性进行动画处理。当您在代码中编写动画时，通常通过调用 `BeginAnimation()` 并传入您想要动画化的底层依赖属性（请记住，按照约定，这是类上的静态字段），然后传入相关的动画对象。

让我们向程序添加另一个动画，该动画将在单击按钮时使按钮淡出至不可见。首先，在 `Click` 事件处理程序中添加以下代码：

```csharp
private void btnSpinner_Click(object sender, RoutedEventArgs e)
{
    var dblAnim = new DoubleAnimation
    {
        From = 1.0,
        To = 0.0
    };
    btnSpinner.BeginAnimation(Button.OpacityProperty, dblAnim);
}
```

在这里，您正在更改 `Opacity` 属性值以使按钮淡出视图。然而，目前这很难做到，因为按钮旋转得非常快！那么，您如何控制动画的速度呢？问得好。

## 控制动画的速度

默认情况下，动画大约需要一秒钟的时间在分配给 `From` 和 `To` 属性的值之间进行过渡。因此，您的按钮有一秒钟的时间旋转完整 360 度，而按钮（在单击时）将在一秒钟内淡出至不可见。

如果您想为动画的过渡定义自定义时间量，可以通过动画对象的 `Duration` 属性来实现，该属性可以设置为 `Duration` 对象的实例。通常，时间跨度是通过将 `TimeSpan` 对象传递给 `Duration` 的构造函数来建立的。考虑以下更新，它将给按钮整整四秒钟的时间进行旋转：

```csharp
private void btnSpinner_MouseEnter(object sender, MouseEventArgs e)
{
    if (!_isSpinning)
    {
        _isSpinning = true;
        // Make a double animation object, and register
        // with the Completed event.
        var dblAnim = new DoubleAnimation();
        dblAnim.Completed += (o, s) => { _isSpinning = false; };
        // Button has four seconds to finish the spin!
        dblAnim.Duration = new Duration(TimeSpan.FromSeconds(4));
        ...
    }
}
```

通过此调整，您应该有机会在按钮旋转时单击它，此时它将淡出。

> **注意**
> `Animation` 类的 `BeginTime` 属性也接受一个 `TimeSpan` 对象。请记住，可以设置此属性以在开始动画序列之前建立等待时间。

## 反转和循环动画

您还可以告诉 `Animation` 对象在动画序列完成时反向播放动画，方法是将 `AutoReverse` 属性设置为 `true`。例如，如果您希望按钮在淡出后重新出现，可以编写以下代码：

```csharp
private void btnSpinner_OnClick(object sender, RoutedEventArgs e)
{
    DoubleAnimation dblAnim = new DoubleAnimation
    {
        From = 1.0,
        To = 0.0
    };
    // Reverse when done.
    dblAnim.AutoReverse = true;
    btnSpinner.BeginAnimation(Button.OpacityProperty, dblAnim);
}
```

如果您希望动画重复一定次数（或一旦激活就永不停止），可以使用 `RepeatBehavior` 属性，该属性是所有 `Animation` 类共有的。如果您向构造函数传递一个简单的数值，则可以指定要重复的硬编码次数。另一方面，如果您向构造函数传递一个 `TimeSpan` 对象，则可以建立动画应重复的时间量。最后，如果您希望动画无限循环，只需指定 `RepeatBehavior.Forever`。考虑以下可以更改此示例中使用的任一 `DoubleAnimation` 对象的重复行为的方式：

```csharp
// Loop forever.
dblAnim.RepeatBehavior = RepeatBehavior.Forever;

// Loop three times.
dblAnim.RepeatBehavior = new RepeatBehavior(3);

// Loop for 30 seconds.
dblAnim.RepeatBehavior = new RepeatBehavior(TimeSpan.FromSeconds(30));
```

至此，您已经了解了如何使用 C# 代码和 WPF 动画 API 对对象的各个方面进行动画处理。接下来，您将学习如何使用 XAML 执行相同的操作。

#### 源代码

您可以在 `Chapter 27` 子目录中找到 `SpinningButtonAnimationApp` 项目。

# 在 XAML 中编写动画

在标记中编写动画与在代码中编写动画类似，至少对于简单、直接的动画序列是如此。当您需要捕获更复杂的动画（可能涉及同时更改多个属性的值）时，标记量可能会显著增加。即使您使用工具生成基于 XAML 的动画，了解动画在 XAML 中的表示方式的基础知识也很重要，因为这将使您更容易修改和调整工具生成的内容。

> **注意**
> 您可以在可下载源代码的 `XamlAnimations` 文件夹中找到许多 XAML 文件。在阅读接下来的几页时，请将这些标记文件复制到您的自定义 XAML 编辑器或 Kaxaml 编辑器中以查看结果。

在大多数情况下，创建动画与您之前看到的类似。您仍然配置一个 `Animation` 对象并将其关联到对象的属性。然而，一个很大的区别是 WPF 对函数调用不友好。因此，您不是调用 `BeginAnimation()`，而是使用情节提要作为间接层。

让我们逐步完成一个完整的示例，该示例以 XAML 定义动画，然后进行详细分解。以下 XAML 定义将显示一个包含单个标签的窗口。一旦 `Label` 对象加载到内存中，它就会开始一个动画序列，其中字体大小在四秒内从 12 点增加到 100 点。只要 `Window` 对象加载在内存中，动画就会重复。您可以在 `GrowLabelFont.xaml` 文件中找到此标记，因此将其复制到 Kaxaml（确保按 F5 显示窗口）并观察行为。

现在，让我们一点一点地分解这个示例。

## 情节提要的作用

从最内层的元素向外看，您首先遇到 `<DoubleAnimation>` 元素，它使用了您在过程代码中设置的相同属性（`From`、`To`、`Duration` 和 `RepeatBehavior`）。

如前所述，`Animation` 元素被放置在 `<Storyboard>` 元素内，该元素用于通过 `TargetProperty` 属性将动画对象映射到父类型上的给定属性，在本例中为 `FontSize`。`<Storyboard>` 始终包装在名为 `<BeginStoryboard>` 的父元素中。

## 事件触发器的作用

在定义了 `<BeginStoryboard>` 元素之后，您需要指定某种将导致动画开始执行的操作。WPF 有几种不同的方式可以在标记中响应运行时条件，其中一种称为触发器。从高层次来看，您可以将触发器视为一种在 XAML 中响应事件条件的方式，而无需过程代码。

通常，在 C# 中响应事件时，你会编写自定义代码，这些代码会在事件发生时执行。然而，触发器只是一种在特定事件条件发生时获得通知的方式（例如：“我已加载到内存中！”、“鼠标悬停在我上方！”或“我获得了焦点！”）。

一旦你收到事件条件已发生的通知，就可以启动情节提要。在此示例中，你正在响应 `Label` 加载到内存中的事件。由于你感兴趣的是 `Label` 的 `Loaded` 事件，因此 `<EventTrigger>` 被放置在 `Label` 的触发器集合中。

让我们看另一个在 XAML 中定义动画的示例，这次使用的是关键帧动画。

## 使用离散关键帧的动画

与线性插值动画对象不同，线性插值动画对象只能在起点和终点之间移动，而关键帧动画对象允许你为动画创建一个特定值的集合，这些值将在特定时间点生效。

为了说明离散关键帧类型的使用，假设你想构建一个 `Button` 控件，该控件对其内容进行动画处理，以便在三秒内逐字符显示值“OK!”。你可以在 `AnimateString.xaml` 文件中找到以下标记。将此标记复制到你的 `MyXamlPad.exe` 程序（或 Kaxaml）中并查看结果：

首先，请注意你为按钮定义了一个事件触发器，以确保当按钮加载到内存中时，你的情节提要能够执行。`StringAnimationUsingKeyFrames` 类负责通过 `Storyboard.TargetProperty` 值更改按钮的内容。

在 `<StringAnimationUsingKeyFrames>` 元素的作用域内，你定义了四个 `DiscreteStringKeyFrame` 元素，这些元素在两秒内更改按钮的 `Content` 属性（请注意，`StringAnimationUsingKeyFrames` 建立的持续时间为总共三秒，因此你会在最后的 `!` 和循环的 `O` 之间看到轻微的停顿）。

现在你已经对如何在 C# 代码和 XAML 中构建动画有了更好的理解，让我们来看看 WPF 样式的作用，它大量使用了图形、对象资源和动画。

#### 源代码

你可以在 `Chapter 27` 的 `XamlAnimations` 子目录中找到这些松散的 XAML 文件。

## 理解 WPF 样式的作用

在构建 WPF 应用程序的 UI 时，一组控件通常需要共享相同的外观和感觉。例如，你可能希望所有按钮类型都具有相同的高度、宽度、背景颜色以及字符串内容的字体大小。虽然你可以通过将每个按钮的各个属性设置为相同的值来处理此问题，但这种方法会使后续的更改变得困难，因为每次更改都需要在多个对象上重置相同的属性集。

幸运的是，WPF 提供了一种简单的方法，可以使用样式来约束相关控件的外观和感觉。简而言之，WPF 样式是一个维护属性-值对集合的对象。从编程角度来说，单个样式使用 `System.Windows.Style` 类表示。该类有一个名为 `Setters` 的属性，它公开了一个 `Setter` 对象的强类型集合。正是 `Setter` 对象允许你定义属性-值对。

除了 `Setters` 集合之外，`Style` 类还定义了一些其他重要的成员，这些成员允许你合并触发器、限制样式的应用位置，甚至基于现有样式创建新样式（可以将其视为“样式继承”）。特别要注意 `Style` 类的以下成员：

- `Triggers`：公开一个触发器对象集合，允许你在样式内捕获各种事件条件
- `BasedOn`：允许你基于现有样式构建新样式
- `TargetType`：允许你限制样式的应用位置

# 定义与应用样式

在绝大多数情况下，`Style` 对象都会被打包为对象资源。与任何对象资源一样，你可以将其打包在窗口或应用程序级别，也可以放在专用的资源字典中（这非常棒，因为它使得 `Style` 对象在整个应用程序中易于访问）。现在回想一下，目标是定义一个 `Style` 对象，该对象（至少）用一组属性-值对填充 `Setters` 集合。

让我们构建一个样式，用于捕获应用程序中控件的基本字体特征。首先创建一个名为 `WpfStyles` 的新 WPF 应用程序。打开 `App.xaml` 文件并定义以下命名样式：

请注意，你的 `BasicControlStyle` 向内部集合添加了三个 `Setter` 对象。现在，让我们将此样式应用于主窗口中的几个控件。由于此样式是一个对象资源，想要使用它的控件仍然需要使用 `{StaticResource}` 或 `{DynamicResource}` 标记扩展来定位该样式。当它们找到该样式时，会将资源项设置为同名的 `Style` 属性。将默认的 `Grid` 控件替换为以下标记：

如果在 Visual Studio 设计器中查看 `Window`（或运行应用程序），你会发现这两个控件都支持相同的光标、高度和字体大小。

# 覆盖样式设置

虽然你的两个控件都选择了该样式，但如果某个控件想要应用样式然后更改某些已定义的设置，那也是可以的。例如，`Button` 现在将使用 `Help` 光标（而不是样式中定义的 `Hand` 光标）。

```
样式在使用该样式的控件的各个属性设置之前被处理；因此，控件可以逐个案例地“覆盖”设置。
```

# `TargetType` 对样式的影响

目前，你的样式定义方式使得任何控件都可以采用它（并且必须通过设置控件的 `Style` 属性来显式地这样做），因为每个属性都由 `Control` 类限定。对于一个定义了数十个设置的程序来说，这将导致大量重复代码。稍微清理此样式的一种方法是使用 `TargetType` 属性。当你将此属性添加到 `Style` 的开始元素时，你可以精确地标记一次它可以在哪里应用（在此示例中，在 `App.XAML` 中）。

> **注意**
> 当你构建一个使用基类类型的样式时，如果你为派生类型不支持的依赖属性赋值，则无需担心。如果派生类型不支持给定的依赖属性，该属性将被忽略。

这有些帮助，但你仍然有一个可以应用于任何控件的样式。当你想要定义一个只能应用于特定类型控件的样式时，`TargetType` 属性会更有用。将以下新样式添加到应用程序的资源字典中：

此样式仅适用于 `Button` 控件（或 `Button` 的子类）。如果你将其应用于不兼容的元素，将会出现标记和编译器错误。添加一个使用此新样式的新 `Button`，如下所示：

```
你将看到如图 27-8 所示的输出。
```

![A340876_8_En_27_Fig8_HTML.jpg](img/A340876_8_En_27_Fig8_HTML.jpg)

**图 27-8.** 具有不同样式的控件

`TargetType` 的另一个效果是，只要 `x:Key` 属性不存在，该样式将应用于样式定义范围内该类型的所有元素。

以下是另一个应用程序级别的样式，它将自动应用于当前应用程序中的所有 `TextBox` 控件：

现在你可以定义任意数量的 `TextBox` 控件，它们将自动获得定义的外观。如果某个 `TextBox` 不想要这种默认外观和感觉，它可以通过将 `Style` 属性设置为 `{x:Null}` 来选择退出。例如，`txtTest` 将获得默认的未命名样式，而 `txtTest2` 则自行其是。

## 对现有样式进行子类化

您还可以通过 `BasedOn` 属性，基于现有样式构建新样式。被扩展的样式必须在字典中拥有一个正确的 `x:Key`，因为派生样式将通过名称，使用 `{StaticResource}` 或 `{DynamicResource}` 标记扩展来引用它。以下是一个基于 `BigGreenButton` 的新样式，它将按钮元素旋转了 20 度：

要使用这个新样式，请将按钮的标记更新为以下内容：

```
```

这将把外观更改为图 27-9 所示的图像。

![A340876_8_En_27_Fig9_HTML.jpg](img/A340876_8_En_27_Fig9_HTML.jpg)

图 27-9. 使用派生样式

## 使用触发器定义样式

WPF 样式还可以通过在 `Style` 对象的 `Triggers` 集合中封装 `Trigger` 对象来包含触发器。在样式中使用触发器，允许您以这样一种方式定义某些 `<Setter>` 元素：它们仅在给定的触发器条件为 `true` 时才会被应用。例如，您可能希望在鼠标悬停在按钮上时增大字体大小。或者，您可能希望确保当前获得焦点的文本框以特定颜色高亮显示。触发器在这些情况下非常有用，因为它们允许您在属性发生变化时执行特定操作，而无需在代码隐藏文件中编写显式的 C# 代码。

以下是对 `TextBox` 样式的更新，它确保当 `TextBox` 获得输入焦点时，其背景色变为黄色：

如果您测试此样式，您会发现当您在各个 `TextBox` 对象之间切换 Tab 键时，当前选中的 `TextBox` 会有一个亮黄色的背景（前提是它没有通过将 `{x:Null}` 赋值给 `Style` 属性来选择退出）。

属性触发器也非常智能，当触发器的条件不满足时，属性会自动接收默认的赋值。因此，一旦 `TextBox` 失去焦点，它也会自动恢复为默认颜色，无需您做任何额外工作。相比之下，事件触发器（在您学习 WPF 动画时会接触到）不会自动恢复到先前的状态。

## 使用多重触发器定义样式

触发器也可以设计成这样一种方式：当多个条件同时为 `true` 时，定义的 `<Setter>` 元素才会被应用。假设您希望仅当 `TextBox` 同时拥有活动焦点并且鼠标悬停在其边界内时，才将其背景设置为 `Yellow`。为此，您可以使用 `<MultiTrigger>` 元素来定义每个条件，如下所示：

## 动画样式

样式还可以包含触发动画序列的触发器。以下是最后一个样式，当应用于 `Button` 控件时，它会使控件在鼠标位于按钮表面区域内时放大和缩小：

在这里，`Triggers` 集合正在监视 `IsMouseOver` 属性是否返回 `true`。当这种情况发生时，您定义一个 `<Trigger.EnterActions>` 元素来执行一个简单的演示图板，该图板强制按钮在两秒钟内增长到 `200` 的 `Height` 值（然后返回到 `40` 的 `Height` 值）。如果您想执行其他属性更改，您还可以定义一个 `<Trigger.ExitActions>` 范围，以定义当 `IsMouseOver` 变为 `false` 时要执行的任何自定义操作。

## 以编程方式分配样式

回想一下，样式也可以在运行时应用。如果您希望让最终用户选择其 UI 的外观和感觉，或者您需要根据安全设置（例如，`DisableAllButton` 样式）或其他因素来强制实施某种外观和感觉，这将非常有用。

在此项目中，您已经定义了许多样式，其中许多可以应用于 `Button` 控件。因此，让我们重新设计主窗口的 UI，以允许用户通过在 `ListBox` 中选择名称来从这些样式中挑选。根据用户的选择，您将应用相应的样式。以下是 `<Window>` 元素的新（也是最终的）标记：

`ListBox` 控件（名为 `lstStyles`）将在窗口的构造函数中动态填充，如下所示：

```
public MainWindow()
{
    InitializeComponent();

    // 用所有按钮样式填充列表框。
    lstStyles.Items.Add("GrowingButtonStyle");
    lstStyles.Items.Add("TiltButton");
    lstStyles.Items.Add("BigGreenButton");
    lstStyles.Items.Add("BasicControlStyle");
}
```

最后一项任务是在相关的代码文件中处理 `SelectionChanged` 事件。请注意以下代码中，您如何使用继承的 `TryFindResource()` 方法按名称提取当前资源：

```
private void comboStyles_Changed(object sender, SelectionChangedEventArgs e)
{
    // 从列表框中获取选定的样式名称。
    var currStyle = (Style)TryFindResource(lstStyles.SelectedValue);
    if (currStyle == null) return;

    // 设置按钮类型的样式。
    this.btnStyle.Style = currStyle;
}
```

当您运行此应用程序时，您可以即时从这四种按钮样式中选择一种。图 27-10 显示了您完成的应用程序。

![A340876_8_En_27_Fig10_HTML.jpg](img/A340876_8_En_27_Fig10_HTML.jpg)

图 27-10. 具有不同样式的控件

## 源代码

您可以在第 `27` 章的 `Chapter` 子目录中找到 `WpfStyles` 项目。

## 逻辑树、可视化树和默认模板

既然您已经了解了样式和资源，那么在开始学习如何构建自定义控件之前，还需要研究几个预备主题。具体来说，您需要了解逻辑树、可视化树和默认模板之间的区别。当您在 Visual Studio 或诸如 `kaxaml.exe` 之类的工具中输入 XAML 时，您的标记是 XAML 文档的逻辑视图。同样，如果您编写 C# 代码向布局控件添加新项，您就是在向逻辑树中插入新项。本质上，逻辑视图表示您的内容将如何在主 `Window`（或其他根元素，如 `Page` 或 `NavigationWindow`）的各种布局管理器中定位。

然而，在每个逻辑树背后，都有一个更为详细的表示形式，称为可视化树，WPF 在内部使用它来正确地将元素渲染到屏幕上。在任何可视化树中，都将包含用于渲染每个对象的模板和样式的完整详细信息，包括任何必要的绘图、形状、可视元素和动画。

理解逻辑树和可视化树之间的区别很有用，因为当您构建自定义控件模板时，您本质上是在替换控件的全部或部分默认可视化树，并插入您自己的内容。因此，如果您希望一个 `Button` 控件被渲染成星形，您可以定义一个新的星形模板并将其插入到 `Button` 的可视化树中。从逻辑上讲，该 `Button` 仍然是 `Button` 类型，并且它按预期支持所有属性、方法和事件。但在视觉上，它呈现出了全新的外观。仅凭这一点就使 WPF 成为一个极其有用的 API，因为其他工具包需要您构建一个新类来制作星形按钮。而使用 WPF，您只需定义新的标记即可。

**注意：** WPF 控件通常被描述为 *无外观* 的。这指的是 WPF 控件的外观和感觉与其行为完全独立（且可自定义）。

### 以编程方式检查逻辑树

虽然在运行时分析窗口的逻辑树并不是一项非常常见的 WPF 编程活动，但值得一提的是，`System.Windows` 命名空间定义了一个名为 `LogicalTreeHelper` 的类，它允许您在运行时检查逻辑树的结构。为了说明逻辑树、可视化树和控件模板之间的联系，请创建一个名为 `TreesAndTemplatesApp` 的新 WPF 应用程序。

将 `Grid` 替换为包含两个 `Button` 控件和一个启用了滚动条的大型只读 `TextBox` 的以下标记。确保使用 IDE 处理每个按钮的 `Click` 事件。以下 XAML 即可满足要求：

在 C# 代码文件中，定义一个名为 `_dataToShow` 的 `string` 成员变量。现在，在 `btnShowLogicalTree` 对象的 `Click` 处理程序中，调用一个递归调用自身的辅助函数，以便用 `Window` 的逻辑树填充该字符串变量。为此，您将调用 `LogicalTreeHelper` 的静态 `GetChildren()` 方法。代码如下：

```csharp
private string _dataToShow = string.Empty;

private void btnShowLogicalTree_Click(object sender, RoutedEventArgs e)
{
    _dataToShow = "";
    BuildLogicalTree(0, this);
    txtDisplayArea.Text = _dataToShow;
}

void BuildLogicalTree(int depth, object obj)
{
    // Add the type name to the dataToShow member variable.
    _dataToShow += new string(' ', depth) + obj.GetType().Name + "\n";

    // If an item is not a DependencyObject, skip it.
    if (!(obj is DependencyObject))
        return;

    // Make a recursive call for each logical child.
    foreach (var child in LogicalTreeHelper.GetChildren((DependencyObject)obj))
    {
        BuildLogicalTree(depth + 5, child);
    }
}
```

如果运行应用程序并单击第一个按钮，您将在文本区域中看到一棵树状打印结果，它几乎就是原始 XAML 的精确副本（参见图 27-11）。

![A340876_8_En_27_Fig11_HTML.jpg](img/A340876_8_En_27_Fig11_HTML.jpg)

图 27-11. 运行时查看逻辑树

### 以编程方式检查可视化树

也可以使用 `System.Windows.Media` 命名空间中的 `VisualTreeHelper` 类在运行时检查 `Window` 的可视化树。以下是第二个 `Button` 控件（`btnShowVisualTree`）的 `Click` 实现，它执行类似的递归逻辑来构建可视化树的文本表示：

```csharp
using System.Windows.Media;

private void btnShowVisualTree_Click(object sender, RoutedEventArgs e)
{
    _dataToShow = "";
    BuildVisualTree(0, this);
    txtDisplayArea.Text = _dataToShow;
}

void BuildVisualTree(int depth, DependencyObject obj)
{
    // Add the type name to the dataToShow member variable.
    _dataToShow += new string(' ', depth) + obj.GetType().Name + "\n";

    // Make a recursive call for each visual child.
    for (int i = 0; i < VisualTreeHelper.GetChildrenCount(obj); i++)
    {
        BuildVisualTree(depth + 1, VisualTreeHelper.GetChild(obj, i));
    }
}
```

如图 27-12 所示，可视化树公开了许多底层渲染代理，例如 `ContentPresenter`、`AdornerDecorator`、`TextBoxLineDrawingVisual` 等。

![A340876_8_En_27_Fig12_HTML.jpg](img/A340876_8_En_27_Fig12_HTML.jpg)

图 27-12. 运行时查看可视化树

### 以编程方式检查控件的默认模板

回想一下，WPF 使用可视化树来理解如何渲染 `Window` 及其所有包含的元素。每个 WPF 控件都将其自身的渲染命令集存储在其默认模板中。从编程角度讲，任何模板都可以表示为 `ControlTemplate` 类的实例。此外，您可以通过使用恰如其名的 `Template` 属性来获取控件的默认模板，如下所示：

```csharp
// Get the default template of the Button.
Button myBtn = new Button();
ControlTemplate template = myBtn.Template;
```

同样，您可以在代码中创建一个新的 `ControlTemplate` 对象，并将其插入到控件的 `Template` 属性中，如下所示：

```csharp
// Plug in a new template for the button to use.
Button myBtn = new Button();
ControlTemplate customTemplate = new ControlTemplate();
// Assume this method adds all the code for a star template.
MakeStarTemplate(customTemplate);
myBtn.Template = customTemplate;
```

虽然您可以在代码中构建新模板，但更常见的是在 XAML 中执行此操作。然而，在开始构建自己的模板之前，让我们先完成当前示例，并添加在运行时查看 WPF 控件默认模板的功能。这可能是查看模板整体组成的一种非常实用的方法。使用一个新的`StackPanel`控件更新窗口的标记，该控件停靠在主`DockPanel`的左侧，定义如下（放置在`<TextBox>`元素之前）：

为`btnTemplate_Click`事件添加一个空的事件处理函数，如下所示：

```csharp
private void btnTemplate_Click(object sender, RoutedEventArgs e)
{
}
```

左上角的文本区域允许您输入位于`PresentationFramework.dll`程序集中的 WPF 控件的完全限定名称。加载库后，您将动态创建该对象的一个实例，并将其显示在左下角的大方块中。最后但同样重要的是，控件的默认模板将显示在右侧的文本区域中。首先，向您的 C#类添加一个类型为`Control`的新成员变量，如下所示：

```csharp
private Control _ctrlToExamine = null;
```

以下是其余代码，这需要您导入`System.Reflection`、`System.Xml`和`System.Windows.Markup`命名空间：

```csharp
private void btnTemplate_Click(object sender, RoutedEventArgs e)
{
    _dataToShow = "";
    ShowTemplate();
    txtDisplayArea.Text = _dataToShow;
}

private void ShowTemplate()
{
    // Remove the control that is currently in the preview area.
    if (_ctrlToExamine != null)
        stackTemplatePanel.Children.Remove(_ctrlToExamine);

    try
    {
        // Load PresentationFramework, and create an instance of the
        // specified control. Give it a size for display purposes, then add to the
        // empty StackPanel.
        Assembly asm = Assembly.Load("PresentationFramework, Version=4.0.0.0," +
            "Culture=neutral, PublicKeyToken=31bf3856ad364e35");
        _ctrlToExamine = (Control)asm.CreateInstance(txtFullName.Text);
        _ctrlToExamine.Height = 200;
        _ctrlToExamine.Width = 200;
        _ctrlToExamine.Margin = new Thickness(5);
        stackTemplatePanel.Children.Add(_ctrlToExamine);

        // Define some XML settings to preserve indentation.
        var xmlSettings = new XmlWriterSettings{Indent = true};
        // Create a StringBuilder to hold the XAML.
        var strBuilder = new StringBuilder();
        // Create an XmlWriter based on our settings.
        var xWriter = XmlWriter.Create(strBuilder, xmlSettings);
        // Now save the XAML into the XmlWriter object based on the ControlTemplate.
        XamlWriter.Save(_ctrlToExamine.Template, xWriter);
        // Display XAML in the text box.
        _dataToShow = strBuilder.ToString();
    }
    catch (Exception ex)
    {
        _dataToShow = ex.Message;
    }
}
```

# WPF 控件模板

大部分工作只是对编译后的 BAML 资源进行微调，将其映射为 XAML `string`。图 27-13 显示了您的最终应用程序的运行情况，展示了 `System.Windows.Controls.DatePicker` 控件的默认模板。图像显示了通过单击控件右侧的按钮访问的 `Calendar`。

![A340876_8_En_27_Fig13_HTML.jpg](img/A340876_8_En_27_Fig13_HTML.jpg)

图 27-13. 运行时调查 `ControlTemplate`

太好了！您现在应该对逻辑树、可视化树和控件默认模板如何协同工作有了更好的了解。现在，您可以使用本章剩余的时间学习如何构建自定义模板和用户控件。

#### 源代码

您可以在 `Chapter` `27` 子目录中找到 `TreesAndTemplatesApp` 项目。

当你为控件构建自定义模板时，完全可以仅使用 C# 代码来实现。采用这种方法，你需要将数据添加到 `ControlTemplate` 对象中，然后将其赋值给控件的 `Template` 属性。不过，大多数情况下，你会使用 XAML 来定义 `ControlTemplate` 的外观，并添加少量代码（或者可能相当多的代码）来驱动运行时行为。

在本章的剩余部分，你将学习如何使用 Visual Studio 构建自定义模板。在此过程中，你将了解 WPF 触发器框架和可视化状态管理器（VSM），并学习如何使用动画为用户提供视觉提示。仅使用 Visual Studio 构建复杂模板可能需要大量的输入和繁重的工作。可以肯定的是，生产级别的模板将受益于 Blend for Visual Studio 的使用，这是 Visual Studio 附带的（现在）免费配套应用程序。然而，鉴于本书这一版本不包含 Blend 的相关内容，是时候卷起袖子，开始编写标记代码了。

## 创建 ButtonTemplate 项目

首先，创建一个名为 `ButtonTemplate` 的新 WPF 应用程序。对于这个项目，你更关心创建和使用模板的机制，因此请将 `Grid` 替换为以下标记：

在 `Click` 事件处理程序中，只需显示一个消息框（通过 `MessageBox.Show()`）来显示一条确认点击控件的消息。请记住，当你构建自定义模板时，控件的行为是恒定的，但外观可能会有所不同。

目前，这个 `Button` 是使用默认模板渲染的，正如前面的示例所示，该模板是给定 WPF 程序集中的 BAML 资源。当你想要定义自己的模板时，你实际上是用自己的创建替换了这个默认的可视化树。首先，更新 `<Button>` 元素的定义，使用属性元素语法指定一个新模板。这个模板将使控件呈现圆形外观。

在这里，你定义了一个模板，其中包含一个命名的 `Grid` 控件，该控件包含一个命名的 `Ellipse` 和一个 `Label`。因为你的 `Grid` 没有定义行或列，所以每个子元素都堆叠在前一个控件之上，从而使内容居中。如果你现在运行应用程序，你会注意到 `Click` 事件仅在鼠标光标位于 `Ellipse` 边界内时才会触发！这是 WPF 模板架构的一个很棒的特性：你不需要重新计算命中测试、边界检查或任何其他低级细节。因此，如果你的模板使用 `Polygon` 对象来渲染一些奇怪的几何形状，你可以放心，鼠标命中测试的细节是相对于控件的形状，而不是更大的边界矩形。

## 将模板作为资源

目前，你的模板嵌入到了特定的 `Button` 控件中，这限制了复用性。理想情况下，你应该将模板放入资源字典中，以便在项目之间复用你的圆形按钮模板，或者至少将其移动到应用程序资源容器中，以便在此项目内复用。让我们通过将模板定义从 `Button` 中剪切并粘贴到 `App.xaml` 文件的 `Application.Resources` 标签中，将本地 `Button` 资源移动到应用程序级别。添加一个 `Key` 和一个 `TargetType`，如下所示：

将 `Button` 标记更新为以下内容：

现在，由于此资源对整个应用程序可用，你可以通过简单地应用模板来定义任意数量的圆形按钮。创建两个额外的 `Button` 控件，使用此模板进行测试（无需处理这些新项的 `Click` 事件）。

## 使用触发器整合视觉提示

当你定义自定义模板时，默认模板的所有视觉提示也会被移除。例如，默认按钮模板包含的标记会告知控件在发生某些 UI 事件时如何显示，例如当它获得焦点、被鼠标点击、被启用（或禁用）等。用户非常习惯这类视觉提示，因为它给控件带来了一种触觉响应。然而，你的 `RoundButtonTemplate` 没有定义任何此类标记，因此无论鼠标活动如何，控件的外观都是相同的。理想情况下，你的控件在被点击时应该看起来略有不同（可能通过颜色变化或投影），以让用户知道视觉状态已改变。

这可以通过使用触发器来实现，正如你已经学到的。对于简单的操作，触发器工作得非常好。还有其他方法可以实现这一点，但这些超出了本书的范围，更多信息请访问 [`https://docs.microsoft.com/en-us/dotnet/framework/wpf/controls/customizing-the-appearance-of-an-existing-control`](https://docs.microsoft.com/en-us/dotnet/framework/wpf/controls/customizing-the-appearance-of-an-existing-control)。

作为示例，用以下标记更新你的 `RoundButtonTemplate`，其中添加了两个触发器。第一个触发器会在鼠标悬停在控件表面时，将控件颜色更改为蓝色，前景色更改为黄色。第二个触发器会在控件被鼠标按下时，缩小 `Grid`（以及所有子元素）的大小。

## `{TemplateBinding}` 标记扩展的作用

控件模板的问题在于，每个按钮看起来都一样，并且显示相同的内容。将标记更新为以下内容没有效果：

这是因为控件的默认属性（如 `Background` 和 `Content`）在模板中被覆盖了。要启用它们，必须将它们映射到模板中的相关属性。你可以通过在构建模板时使用 `{TemplateBinding}` 标记扩展来解决这些问题。这允许你捕获使用你的模板的控件所定义的属性设置，并用它们来设置模板本身的值。

以下是 `RoundButtonTemplate` 的重新设计版本，它现在使用此标记扩展将 `Button` 的 `Background` 属性映射到 `Ellipse` 的 `Fill` 属性；它还确保 `Button` 的 `Content` 确实传递给了 `Label` 的 `Content` 属性：

通过此更新，你现在可以创建各种颜色和文本值的按钮（见图 27-14）。图 27-14 显示了更新后的 XAML 的结果。

![A340876_8_En_27_Fig14_HTML.jpg](img/A340876_8_En_27_Fig14_HTML.jpg)

图 27-14. 模板绑定允许值传递到内部控件

## `ContentPresenter` 的作用

当你设计模板时，你使用了一个 `Label` 来显示控件的文本值。与 `Button` 一样，`Label` 支持一个 `Content` 属性。因此，鉴于你使用了 `{TemplateBinding}`，你可以定义一个包含比简单字符串更复杂内容的 `Button`。

但是，如果你需要将复杂内容传递给一个没有 `Content` 属性的模板成员，该怎么办？当你想要在模板中定义一个通用的内容显示区域时，你可以使用 `ContentPresenter` 类，而不是特定类型的控件（`Label` 或 `TextBlock`）。对于这个示例，没有必要这样做；然而，这里有一些简单的标记，说明了如何构建一个使用 `ContentPresenter` 来显示使用该模板的控件的 `Content` 属性值的自定义模板：

## 将模板整合到样式中

目前，你的模板仅定义了 `Button` 控件的基本外观。然而，建立控件基本属性（内容、字号、字重等）的过程是 `Button` 自身的职责。

如果需要，你可以在模板中设定这些值。通过这样做，你可以有效地创建默认外观。正如你可能已经意识到的，这是 WPF 样式的任务。当你构建一个样式（用于处理基本属性设置）时，你可以在样式内部定义模板！以下是你在 `App.xaml` 中更新后的应用程序资源，它已被重新键控为 `RoundButtonStyle`：

通过此更新，你现在可以通过设置 `Style` 属性来创建按钮控件，如下所示：

```
```

# 28. WPF 通知、验证、命令和 MVVM

虽然按钮的渲染和行为完全相同，但将模板嵌套在样式中的好处在于，你可以为常见属性提供一组预设值。至此，关于如何使用 Visual Studio 和触发器框架为控件构建自定义模板的介绍就结束了。虽然 Windows Presentation Foundation API 还有更多内容未被探讨，但你应该已经具备了进一步学习的坚实基础。

## 源代码

你可以在`Chapter 27`子目录中找到`ButtonTemplate`项目。

## 总结

本章的第一部分探讨了 WPF 的资源管理系统。你首先了解了如何使用二进制资源，然后研究了对象资源的作用。正如你所了解的，对象资源是命名的 XAML 数据块，可以存储在不同位置以便重用内容。

接下来，你学习了 WPF 的动画框架。在此，你有机会使用 C#代码以及 XAML 创建了一些动画。你了解到，如果在标记中定义动画，则需要使用`<Storyboard>`元素和触发器来控制执行。然后，你研究了大量使用图形、对象资源和动画的 WPF 样式机制。

你考察了逻辑树和可视化树之间的关系。逻辑树基本上是你编写的用于描述 WPF 根元素的标记的一对一映射。在这个逻辑树背后，是一个包含详细渲染指令的、更深层次的可视化树。

随后，我们考察了默认模板的作用。请记住，当你构建自定义模板时，本质上是在移除控件可视化树的全部（或部分）内容，并用你自己的自定义实现来替换它。

## 介绍 Model-View-ViewModel

在深入探讨 WPF 中的通知、验证和命令之前，最好先了解本章的最终目标，即 Model-View-ViewModel 模式（MVVM）。MVVM 源自 Martin Fowler 的 Presentation Model 模式，它利用了本章讨论的 XAML 特定功能，使你的 WPF 开发更快、更简洁。该名称本身描述了该模式的主要组件：模型、视图、视图模型。

### 模型

模型是数据的对象表示。在 MVVM 中，模型在概念上与数据访问层（DAL）中的模型相同。有时它们是同一个物理类，但对此没有要求。当你阅读本章时，你将学习如何决定是使用你的 DAL 模型，还是需要创建新的模型。

模型通常通过数据注解和`INotifyDataErrorInfo`接口利用内置（或自定义）验证，并被配置为可观察的，以便接入 WPF 通知系统。你将在本章后面看到所有这些内容。

### 视图

视图是应用程序的 UI，其设计非常轻量。可以把它想象成免下车餐厅的菜单板。菜单板显示菜单项和价格，并有一个机制让用户与后端系统通信。然而，除非是特定的用户界面逻辑（例如，天黑时打开灯光），否则菜单板本身没有任何智能。

MVVM 视图的开发应遵循相同的目标。任何智能都应构建在应用程序的其他地方。代码隐藏文件（例如`MainWindow.xaml.cs`）中的唯一代码应直接与操作 UI 相关。它不应基于业务规则或任何需要持久化以供将来使用的内容。虽然这不是 MVVM 的主要目标，但开发良好的 MVVM 应用程序通常在代码隐藏中只有很少的代码。

### 视图模型

在 WPF 和其他 XAML 技术中，视图模型有两个用途。

*   视图模型为视图所需的所有数据提供了一个单一入口。这并不意味着视图模型负责获取实际数据；相反，它只是一个将数据从数据存储传输到视图的传输机制。通常，视图和视图模型之间存在一对一的对应关系，但存在架构差异，你的情况可能会有所不同。
*   第二个作用是充当视图的控制器。就像菜单板一样，视图模型接收用户的指令，并将该调用转发给相关代码，以确保执行正确的操作。通常，这些代码以自定义命令的形式存在。

### 贫血模型还是贫血视图模型

在 WPF 早期，当开发者仍在摸索如何最好地实现 MVVM 模式时，关于在哪里实现诸如验证和 Observable 模式之类的内容，曾有过激烈（有时甚至是激烈的）讨论。一方（贫血模型阵营）认为所有这些都应该放在视图模型中，因为将这些功能添加到模型会破坏关注点分离。另一方（贫血视图模型阵营）则认为所有这些都应该放在模型中，因为这减少了代码重复。

当然，真正的答案是：视情况而定。当`INotifyPropertyChanged`、`IDataErrorInfo`和`INotifyDataErrorInfo`在模型类上实现时，这确保了相关代码靠近代码的目标（正如你将在本章中看到的），并且每个模型只实现一次。话虽如此，有时你的`view model`类本身也需要被开发为可观察对象。归根结底，你需要确定什么对你的应用程序最有意义，而不要过度复杂化你的代码或牺牲 MVVM 的优势。

**注意**