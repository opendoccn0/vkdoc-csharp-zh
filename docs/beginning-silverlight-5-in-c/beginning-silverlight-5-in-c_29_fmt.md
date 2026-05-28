输出结果如图 4-14 所示。请注意，正如预期的那样，你每次只能选中一个单选按钮，但可以点击任意数量的复选框。

## 扩展控件

当 Silverlight 应用程序部署时，它会打包成一个 `.xap` 文件。每个访问该 Silverlight 应用程序的客户端都需要下载这个文件。

Silverlight 的一大优势在于，这个 `.xap` 文件的大小被控制得非常小。文件之所以能保持小巧，其中一个原因是，最常用的控件已包含在 Silverlight 运行时中，而该运行时已存在于每台安装了 Silverlight 的机器上。

然而，除了这些常用控件集之外，Silverlight 还提供了许多其他控件。这些控件包含在两个独立的程序集中：`System.Windows.Controls.dll` 和 `System.Windows.Controls.Data.dll`。只有当开发者在应用程序中使用了这些扩展控件集中的某个控件时，这些动态链接库（DLL）才会被包含在应用程序的 `.xap` 文件中。

### 添加扩展控件

当开发者使用来自其他控件库的控件时，需要在 `UserControl` 定义中添加一个额外的 `xmlns` 声明。这个 `xmlns` 会关联一个前缀，随后将使用该前缀来引用各个控件。

例如，如果你在 Visual Studio 中向 Silverlight 应用程序添加一个 `DataGrid`，你的源代码将如下所示：

```xml
<UserControl
xmlns:data=
"clr-namespace:System.Windows.Controls;assembly=System.Windows.Controls.Data"
x:Class="SilverlightApplication1.Page"
Width="400" Height="300">
<Grid x:Name="LayoutRoot" Background="White">
<data:DataGrid></data:DataGrid>
</Grid>
</UserControl>
```

请注意，这里多了一个 `xmlns` 声明，它指向 `System.Windows.Controls.Data` 程序集中的 `System.Windows.Controls` 命名空间。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**提示：** 要查看哪些控件属于哪些程序集，请先创建一个新的 Silverlight 应用程序，并向根 `Grid` 添加一个 `DataGrid` 和一个 `GridSplitter`。然后，从 Visual Studio 主菜单中选择 **视图 ➤ 对象浏览器**。在对象浏览器的 **浏览** 下拉列表（位于左上角）中，选择 **我的解决方案**，并浏览三个程序集的列表：`System.Windows`、`System.Windows.Controls.Data` 和 `System.Windows.Controls`。在每个程序集中，向下钻取到 `System.Windows.Controls` 命名空间，即可查看该程序集中的所有控件。

现在，你将通过一个练习来使用 `System.Windows.Controls` 程序集中的某个控件。

### 动手试一试：使用 `GridSplitter`

`System.Windows.Controls` 程序集中的控件之一是 `GridSplitter`。该控件允许用户更改应用程序中列或行的宽度。如果使用得当，`GridSplitter` 可以极大地改善应用程序的外观和用户体验。在以下练习中，你将实现一个简单的 `GridSplitter`：

1. 在 Visual Studio 中创建一个名为 `GridSplitterControl` 的新 Silverlight 应用程序。让 Visual Studio 创建一个 Web 应用程序项目来承载该应用程序。

2. 在 `MainPage.xaml` 文件中，将根 `Grid` 分成两列。第一列宽度应为 150 像素，第二列应占据应用程序的剩余空间。为了能够看到网格中的情况，请将 `ShowGridLines` 设置为 `True`。同时，向应用程序添加两个 `TextBlock` 控件：一个放在第一列，另一个放在第二列。你的源代码应如下所示：

```xml
<Grid x:Name="LayoutRoot" Background="White">
<Grid.ColumnDefinitions>
<ColumnDefinition Width="150" />
<ColumnDefinition />
</Grid.ColumnDefinitions>
<TextBlock
Text="Apress, Inc." />
<TextBlock
Grid.Column="1"
Text="Beginning Silverlight: From Novice to Professional" />
</Grid>
```

3. 此时，你的 Silverlight 应用程序应如图 4-15 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00142.jpeg)

**图 4-15.** `GridSplitter` 示例的设置

4. 请注意，你无法看到第二列中的所有文本。让我们向应用程序添加一个 `GridSplitter` 控件，以便用户可以调整两列的大小，从而能够查看两列中的所有文本。

5. 在 XAML 中，将光标放在你添加的 `TextBlock` 定义下方。然后，在 Visual Studio 工具箱中，双击 `GridSplitter` 控件。这将向 `System.Windows.Controls` 程序集添加 `xmlns`，同时也会将 `GridSplitter` 添加到应用程序中。删除除 `Name` 属性之外的所有默认属性，然后将 `GridSplitter` 的 `Background` 属性设置为 `LightGray`。源代码显示如下：

```xml
<Grid x:Name="LayoutRoot" Background="White">
<Grid.ColumnDefinitions>
<ColumnDefinition Width="150" />
<ColumnDefinition />
</Grid.ColumnDefinitions>
<TextBlock
Text="Apress, Inc." />
<TextBlock
Grid.Column="1"
Text="Beginning Silverlight: From Novice to Professional" />
<sdk:GridSplitter Name="gridSplitter1" Background="LightGray" />
</Grid>
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00276.jpeg)

**提示：** 正如本节前面所讨论的，由于 `GridSplitter` 属于 Silverlight SDK 控件库而非标准控件库，因此你必须添加对 `sdk` 控件命名空间和程序集的引用。`UserControl` 定义中的条目如下：

```xml
[>](http://schemas.microsoft.com/winfx/2006/xaml/presentation/sdk)
```

因为你将引用命名为 `sdk`，所以在定义 `GridSplitter` 时使用的就是该前缀（`<sdk:GridSplitter>`）。

6. 运行应用程序。它看起来应该类似于图 4-16。请注意，你现在可以单击并拖动 `GridSplitter` 来调整两个 `Grid` 列的大小。

**图 4-16.** 完成的 `GridSplitter` 应用程序

[www.it-ebooks.info](http://www.it-ebooks.info/)

如你所见，使用 Silverlight 的 `GridSplitter` 控件，在应用程序中实现网格拆分器的丰富功能非常容易。

## 本章小结

在本章中，你简要了解了 Silverlight 提供的一些常见表单控件。本章仅作为对这些控件的介绍。在接下来的章节中，你将深入了解这些控件的更高级功能。

在下一章中，你将学习 Silverlight 列表控件：`ListBox` 和 `DataGrid`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00182.jpeg)