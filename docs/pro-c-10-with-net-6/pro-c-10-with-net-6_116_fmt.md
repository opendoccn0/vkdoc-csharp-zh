# Visual Studio 支持菜单系统、工具栏、状态栏和许多其他 UI 控件的可视化设计支持。如果右键单击`Menu`控件，您会注意到一个`Add MenuItem`选项。顾名思义，这会向`Menu`控件添加一个新的菜单项。添加一组顶层项目后，您可以添加子菜单项和分隔符，展开或折叠菜单本身，并通过第二次右键单击执行其他以菜单为中心的操作。

正如您在当前的`MyWordPad`示例的其余部分中所见，我通常会向您展示最终生成的`XAML`；但是，请花时间尝试使用可视化设计器来简化手头的任务。

## 第 26 章 ■ WPF 控件、布局、事件和数据绑定

### 构建工具栏

工具栏（在 WPF 中由`ToolBar`类表示）通常提供激活菜单选项的替代方式。在`Menu`定义的结束范围之后直接添加以下标记：

```xml
<!-- 将工具栏放在菜单下方 -->
<ToolBar DockPanel.Dock="Top">
    <Button Content="Exit" MouseEnter="MouseEnterExitArea"
            MouseLeave="MouseLeaveArea" Click="FileExit_Click"/>
    <Separator/>
    <Button Content="Check" MouseEnter="MouseEnterToolsHintsArea"
            MouseLeave="MouseLeaveArea" Click="ToolsSpellingHints_Click"
            Cursor="Help"/>
</ToolBar>
```

您的`ToolBar`控件由两个`Button`控件组成，它们恰好处理相同的事件，并由代码文件中的相同方法处理。使用此技术，您可以加倍使用处理程序来同时服务于菜单项和工具栏按钮。尽管此工具栏使用典型的按钮，但您应该理解`ToolBar`类型“是一个”`ContentControl`；因此，您可以自由地将任何类型嵌入到其表面（例如，下拉列表、图像和图形）。这里唯一值得注意的另一点是，`Check`按钮通过`Cursor`属性支持自定义鼠标光标。

> **注意**：您可以选择将`ToolBar`元素包装在`ToolBarTray`元素中，该元素控制一组`ToolBar`对象的布局、停靠和拖放操作。

### 构建状态栏

`StatusBar`控件将停靠到`DockPanel`的下部，并包含一个`TextBlock`控件，您在本章之前尚未使用过该控件。您可以使用`TextBlock`来保存支持多种文本注释的文本，例如粗体文本、下划线文本、换行符等。在前面的`ToolBar`定义之后直接添加以下标记：

```xml
<!-- 在底部放置一个状态栏 -->
<StatusBar DockPanel.Dock="Bottom" Background="Beige">
    <StatusBarItem>
        <TextBlock Name="statBarText" Text="Ready"/>
    </StatusBarItem>
</StatusBar>
```

### 完成 UI 设计

UI 设计的最后一个方面是定义一个可拆分的`Grid`，它定义了两列。在左侧，放置一个`Expander`控件，该控件将显示拼写建议列表，并包装在`StackPanel`内。在右侧，放置一个支持多行和滚动条并启用拼写检查的`TextBox`控件。您将整个`Grid`挂载到父`DockPanel`的左侧。在`StatusBar`标记下方直接添加以下`XAML`标记，以完成窗口 UI 的定义：

```xml
<Grid DockPanel.Dock="Left" Background="AliceBlue">
    <!-- 定义行和列 -->
    <Grid.ColumnDefinitions>
        <ColumnDefinition/>
        <ColumnDefinition/>
    </Grid.ColumnDefinitions>
    <GridSplitter Grid.Column="0" Width="5" Background="Gray"/>
    <StackPanel Grid.Column="0" VerticalAlignment="Stretch">
        <Label Name="lblSpellingInstructions" FontSize="14" Margin="10,10,0,0">拼写提示</Label>
        <Expander Name="expanderSpelling" Header="试试这些！" Margin="10,10,10,10">
            <!-- 这将通过编程方式填充 -->
            <Label Name="lblSpellingHints" FontSize="12"/>
        </Expander>
    </StackPanel>
    <!-- 这是输入区域 -->
    <TextBox Grid.Column="1"
             SpellCheck.IsEnabled="True"
             AcceptsReturn="True"
             Name="txtData" FontSize="14"/>
</Grid>
```

`BorderBrush ="Blue"`

`VerticalScrollBarVisibility="Auto"`

`HorizontalScrollBarVisibility="Auto"`

`</TextBox>`

`</Grid>`

### 实现 `MouseEnter`/`MouseLeave` 事件处理程序

至此，窗口的 UI 部分已经完成。剩下的任务就是为其余的事件处理程序提供实现。首先更新你的 C# 代码文件，让 `MouseEnter`、`MouseLeave` 和 `MouseExit` 这三个处理程序都能在状态栏的文本窗格中显示一条合适的消息，以帮助最终用户，如下所示：

```csharp
public partial class MainWindow : System.Windows.Window
{
    ...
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

现在，你可以运行应用程序了。你应该会看到，当你将鼠标悬停在不同的菜单项或工具栏按钮上时，状态栏的文本会随之改变。

### 实现拼写检查逻辑

WPF API 内置了拼写检查器支持，该功能独立于 Microsoft Office 产品。这意味着你无需使用 COM 互操作层来调用 Microsoft Word 的拼写检查器；相反，你只需几行代码就能轻松添加相同类型的支持。

你可能还记得，在定义 `TextBox` 控件时，你将 `SpellCheck.IsEnabled` 属性设置为了 `true`。这样做之后，拼写错误的单词会像在 Microsoft Office 中一样，被红色波浪线标出。更棒的是，底层编程模型允许你访问拼写检查引擎，从而获取拼写错误单词的建议列表。将以下代码添加到你的 `ToolsSpellingHints_Click()` 方法中：

## 代码示例与解释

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

上述代码非常简单。你只需使用 `CaretIndex` 属性确定文本框中当前光标的位置，并提取一个 `SpellingError` 对象。如果该位置存在错误（即值不为 `null`），则使用 `Suggestions` 属性遍历建议列表。获取拼写错误单词的所有建议后，将数据连接到 `Expander` 中的 `Label` 上。

就是这样！仅凭几行过程式代码（以及大量的 XAML），你就已经构建出了一个功能型文字处理器的雏形。理解控件命令可以帮助你为其增添更多亮点。

### 理解 WPF 命令

WPF 通过命令架构提供了对所谓控件无关事件的支持。典型的 .NET Core 事件是在特定的基类中定义的，并且只能由该类或其派生类使用。因此，普通的 .NET Core 事件与其定义的类是紧密耦合的。

相比之下，WPF 命令是类似于事件但独立于特定控件的实体，并且在许多情况下，可以成功地应用于多种（看似无关的）控件类型。举例来说，WPF 支持复制、粘贴和剪切命令，你可以将这些命令应用于各种 UI 元素（例如菜单项、工具栏按钮和自定义按钮），以及键盘快捷键（例如 `Ctrl+C` 和 `Ctrl+V`）。

虽然其他 UI 工具包（如 Windows Forms）为此类目的提供了标准事件，但使用