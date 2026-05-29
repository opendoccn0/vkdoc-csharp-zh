# 使用嵌套面板构建 WPF 应用程序

如前所述，典型的 WPF 窗口不会只使用单个面板控件，而是会将面板嵌套在其他面板中，以获得所需的布局系统。首先，创建一个名为 `MyWordPad` 的新 WPF 应用程序。

你的目标是构建一个布局，使主窗口拥有一个顶部的菜单系统、菜单系统下方的工具栏，以及一个固定在窗口底部的状态栏。状态栏将包含一个窗格，用于显示用户选择菜单项（或工具栏按钮）时的文本提示；而菜单系统和工具栏将提供 UI 触发器，用于关闭应用程序并在 `Expander` 控件中显示拼写建议。图 25-14 展示了你要实现的初始布局；它还展示了 WPF 中的拼写检查功能。

![A340876_8_En_25_Fig14_HTML.jpg](img/A340876_8_En_25_Fig14_HTML.jpg)

**图 25-14.** 使用嵌套面板构建窗口的 UI

要开始构建此 UI，请更新 `Window` 类型的初始 XAML 定义，使其使用 `DockPanel` 子元素，而不是默认的 `Grid`，如下所示：

## 构建菜单系统

WPF 中的菜单系统由 `Menu` 类表示，该类维护一个 `MenuItem` 对象的集合。在 XAML 中构建菜单系统时，你可以让每个 `MenuItem` 处理各种事件。这些事件中最值得注意的是 `Click` 事件，当最终用户选择一个子项时会发生该事件。在此示例中，你首先构建两个顶层菜单项（`文件`和`工具`；你将在本示例稍后构建`编辑`菜单），它们分别公开`退出`和`拼写提示`子项。

除了处理每个子项的 `Click` 事件外，你还需要处理 `MouseEnter` 和 `MouseExit` 事件，你将在后续步骤中使用这些事件来设置状态栏文本。在 `DockPanel` 作用域内添加以下标记：

请注意，你将菜单系统停靠到 `DockPanel` 的顶部。此外，你使用 `Separator` 元素在菜单系统中插入一条细水平线，直接位于`退出`选项之前。还要注意，每个 `MenuItem` 的 `Header` 值都包含一个嵌入的下划线标记（例如 `_Exit`）。你使用此标记来确定当最终用户按下 Alt 键时哪个字母会被加下划线（用于键盘快捷键）。这与 Windows Forms 中使用的 `&` 字符有所不同，因为 XAML 基于 XML，而 `&` 字符在 XML 中具有特殊含义。

到目前为止，你已经完成了菜单系统定义；接下来，你需要实现各种事件处理程序。首先，你有`文件`退出处理程序 `FileExit_Click()`，它简单地关闭窗口，由于这是你的顶层窗口，因此会终止应用程序。每个子项的 `MouseEnter` 和 `MouseExit` 事件处理程序最终将更新你的状态栏；但是，目前你只需提供空壳。最后，`工具`拼写提示菜单项的 `ToolsSpellingHints_Click()` 处理程序暂时也将保持为空壳。以下是代码隐藏文件的当前更新（包括为 `Microsoft.Win32` 和 `System.IO` 添加 `using` 语句）：

```
using Microsoft.Win32;
using System.IO;

public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
    }

    protected void FileExit_Click(object sender, RoutedEventArgs args)
    {
        // 关闭此窗口。
        this.Close();
    }

    protected void ToolsSpellingHints_Click(object sender, RoutedEventArgs args)
    {
    }

    protected void MouseEnterExitArea(object sender, RoutedEventArgs args)
    {
    }

    protected void MouseEnterToolsHintsArea(object sender, RoutedEventArgs args)
    {
    }

    protected void MouseLeaveArea(object sender, RoutedEventArgs args)
    {
    }
}
```

## 可视化构建菜单

虽然了解如何在 XAML 中手动定义项总是好的，但这可能有点繁琐。Visual Studio 为菜单系统、工具栏、状态栏和许多其他 UI 控件提供了可视化设计支持。如果你右键单击 `Menu` 控件，你会注意到一个`添加 MenuItem`选项。顾名思义，这会向 `Menu` 控件添加一个新的菜单项。添加一组顶层项后，你可以添加子菜单项和分隔符，展开或折叠菜单本身，并通过再次右键单击执行其他以菜单为中心的操作。

在你看到当前 `MyWordPad` 示例的其余部分时，我通常会向你展示最终生成的 XAML；但是，请花时间尝试使用可视化设计器来简化手头的任务。

## 构建工具栏

工具栏（在 WPF 中由 `ToolBar` 类表示）通常提供激活菜单选项的替代方式。在 `Menu` 定义的结束作用域之后直接添加以下标记：

你的 `ToolBar` 控件由两个 `Button` 控件组成，它们恰好处理相同的事件，并由代码文件中的相同方法处理。使用此技术，你可以使处理程序同时服务于菜单项和工具栏按钮。尽管此工具栏使用典型的按钮，但你应该理解 `ToolBar` 类型“是一个” `ContentControl`；因此，你可以自由地将任何类型嵌入到其表面（例如，下拉列表、图像和图形）。这里唯一值得注意的另一点是，Check 按钮通过 `Cursor` 属性支持自定义鼠标光标。

> **注意：** 你可以选择将 `ToolBar` 元素包装在 `ToolBarTray` 元素中，该元素控制一组 `ToolBar` 对象的布局、停靠和拖放操作。有关详细信息，请参阅 .NET Framework 4.7 SDK 文档。

## 构建状态栏

一个 `StatusBar` 控件将被停靠到 `DockPanel` 的较低部分，并包含一个 `TextBlock` 控件，你在本章之前尚未使用过该控件。你可以使用 `TextBlock` 来保存支持多种文本注释的文本，例如粗体文本、带下划线的文本、换行符等。在前一个 `ToolBar` 定义之后直接添加以下标记：

## 最终确定 UI 设计

UI 设计的最后一个方面是定义一个可拆分的 `Grid`，它定义了两列。在左侧，放置一个 `Expander` 控件，该控件将显示拼写建议列表，并包裹在 `StackPanel` 中。在右侧，放置一个 `TextBox` 控件，该控件支持多行和滚动条，并启用了拼写检查。你将整个 `Grid` 挂载到父级 `DockPanel` 的左侧。在 `StatusBar` 标记下方直接添加以下 XAML 标记，以完成窗口 UI 的定义：

```
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto" />
        <ColumnDefinition Width="*" />
    </Grid.ColumnDefinitions>
    <Expander Grid.Column="0" Header="拼写提示">
        <StackPanel>
            <!-- 拼写建议将放在这里 -->
        </StackPanel>
    </Expander>
    <TextBox Grid.Column="1" 
             AcceptsReturn="True" 
             VerticalScrollBarVisibility="Auto" 
             HorizontalScrollBarVisibility="Auto" 
             SpellCheck.IsEnabled="True" />
</Grid>
```

## 实现 MouseEnter/MouseLeave 事件处理程序

此时，窗口的 UI 已经完成。剩下的唯一任务是为其余的事件处理程序提供实现。首先更新你的 C# 代码文件，使每个 `MouseEnter`、`MouseLeave` 和 `MouseExit` 处理程序用合适的消息设置状态栏的文本窗格，以帮助最终用户，如下所示：

# 实现拼写检查逻辑

```csharp
public partial class MainWindow : System.Windows.Window
{
    // ...
    protected void MouseEnterExitArea(object sender, RoutedEventArgs args)
    {
        statBarText.Text = "退出应用程序";
    }

    protected void MouseEnterToolsHintsArea(object sender, RoutedEventArgs args)
    {
        statBarText.Text = "显示拼写建议";
    }

    protected void MouseLeaveArea(object sender, RoutedEventArgs args)
    {
        statBarText.Text = "就绪";
    }
}
```

此时，你可以运行你的应用程序。你应该会看到状态栏根据你鼠标悬停的菜单项/工具栏按钮更改其文本。