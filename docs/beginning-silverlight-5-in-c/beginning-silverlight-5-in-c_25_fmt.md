# 第 3 章 — SILSilverlight 中的布局管理

**注意** 在前面的源代码中，你将行和列的高度与宽度设置为固定的像素值。你也可以使用星形大小设置高度和宽度，这表示该值将表示为可用空间的加权比例。例如，如果你有两行，第一行的高度设置为`*`，第二行的高度设置为`2*`，那么第一行将占据可用空间的三分之一，而第二行将占据三分之二。

**图 3-13.** 包含列和行的网格

6. 现在你可以向不同的网格单元格中添加对象。在四个角落的单元格中各放置一个按钮，并为按钮添加相应的标签：左上、右上、左下、右下。要放置按钮，请添加以下代码：

```xml
<Grid ShowGridLines="True" x:Name="LayoutRoot" Background="White">
    <Grid.RowDefinitions>
        <RowDefinition Height="70" />
        <RowDefinition Height="*" />
        <RowDefinition Height="70" />
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="150" />
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="150" />
    </Grid.ColumnDefinitions>
    <Button Width="100"
            Height="30"
            Content="Top Left"
            Margin="5"
            Grid.Row="0"
            Grid.Column="0"></Button>
    <Button Width="100"
            Height="30"
            Content="Top Right"
            Margin="5"
            Grid.Row="0"
            Grid.Column="2"></Button>
    <Button Width="100"
            Height="30"
            Content="Bottom Left"
            Margin="5"
            Grid.Row="2"
            Grid.Column="0"></Button>
    <Button Width="100"
            Height="30"
            Content="Bottom Right"
            Margin="5"
            Grid.Row="2"
            Grid.Column="2"></Button>
</Grid>
```

7. 添加按钮后，你的应用程序应如图 3-14 所示。

**图 3-14.** 四个角落带有按钮的网格

## 动手试一试：嵌套网格与跨列

接下来，你将在刚刚添加的`Grid`控件的中心单元格中嵌套另一个`Grid`控件。这将使应用程序布局变得有些复杂，但也能展示如何使用 XAML 定义`Grid`面板。

1. 在`GridPanel`项目的`MainPage.xaml`中，添加以下项目：
   - 一个位于`Grid.Column=1`和`Grid.Row=1`的`Grid`控件
   - 三个`RowDefinition`和两个`ColumnDefinition`元素
   - 在新`Grid`控件的四个角落放置按钮，就像你刚刚在外层`Grid`面板中所做的那样

2. 源代码应如下所示：

```xml
<Grid ShowGridLines="True" x:Name="LayoutRoot" Background="White">
    <Grid.RowDefinitions>
        <RowDefinition Height="70" />
        <RowDefinition Height="*" />
        <RowDefinition Height="70" />
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="150" />
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="150" />
    </Grid.ColumnDefinitions>
    <Button Width="100"
            Height="30"
            Content="Top Left"
            Margin="5"
            Grid.Row="0"
            Grid.Column="0"></Button>
    <Button Width="100"
            Height="30"
            Content="Top Right"
            Margin="5"
            Grid.Row="0"
            Grid.Column="2"></Button>
    <Button Width="100"
            Height="30"
            Content="Bottom Left"
            Margin="5"
            Grid.Row="2"
            Grid.Column="0"></Button>
    <Button Width="100"
            Height="30"
            Content="Bottom Right"
            Margin="5"
            Grid.Row="2"
            Grid.Column="2"></Button>
    <Grid Grid.Column="1" Grid.Row="1" ShowGridLines="True">
        <Grid.RowDefinitions>
            <RowDefinition Height="*" />
            <RowDefinition Height="*" />
            <RowDefinition Height="*" />
        </Grid.RowDefinitions>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="*" />
            <ColumnDefinition Width="*" />
        </Grid.ColumnDefinitions>
        <Button Width="100"
                Height="30"
                Content="Nested Top Left"
                Margin="5"
                Grid.Row="0"
                Grid.Column="0"></Button>
        <Button Width="100"
                Height="30"
                Content="Nested Top Right"
                Margin="5"
                Grid.Row="0"
                Grid.Column="2"></Button>
        <Button Width="100"
                Height="30"
                Content="Nested B. Left"
                Margin="5"
                Grid.Row="2"
                Grid.Column="0"></Button>
        <Button Width="100"
                Height="30"
                Content="Nested B. Right"
                Margin="5"
                Grid.Row="2"
                Grid.Column="2"></Button>
    </Grid>
</Grid>
```

进入`/path.to/xxx`目录，找到`xxx.json`。

在表达式`cvar = avar + bvar`中，加法运算符（`+`）将`avar`与`bvar`相加，得到它们的和`cvar`

在`List.of(arg0, arg1, arg2)`中，`List`接口的工厂方法`of()`接受一系列的元素，返回包含它们的只读列表。

之后我们这样调用`cmd`命令：`cmd arg0 arg1 arg2`。

```
if (condVar > someVal) {console.log("xxx")}
```

`Grid.Column="2"`>`</Button>`

`</Grid>`

`</Grid>`

此时，你的应用程序应如图 3-15 所示。现在，这是一个非常酷的布局。

图 3-15. 嵌套网格与按钮

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 3 章 SILVERLIGHT 布局管理

3. 请注意，你尚未在新网格中间行的两列中放置任何内容。接下来，你将添加一个跨越这两列的按钮，使该按钮出现在行的中央。为此，请向 `Grid` 控件添加一个新按钮，并将其 `Grid.ColumnSpan` 附加属性设置为 2。最内层 `Grid` 控件的源代码更改如下：

```
<Grid Grid.Column="1" Grid.Row="1" ShowGridLines="True">
    <Grid.RowDefinitions>
        <RowDefinition Height="*" />
        <RowDefinition Height="*" />
        <RowDefinition Height="*" />
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="*" />
    </Grid.ColumnDefinitions>
    <Button Width="100"
            Height="30"
            Content="Nested Top Left"
            Margin="5"
            Grid.Row="0"
            Grid.Column="0"></Button>
    <Button Width="100"
            Height="30"
            Content="Nested Top Right"
            Margin="5"
            Grid.Row="0"
            Grid.Column="2"></Button>
    <Button Width="100"
            Height="30"
            Content="Nested B. Left"
            Margin="5"
            Grid.Row="2"
            Grid.Column="0"></Button>
    <Button Width="100"
            Height="30"
            Content="Nested B. Right"
            Margin="5" Grid.Row="2"
            Grid.Column="2"></Button>
    <Button Width="100"
            Height="30"
            Content="Nested Center"
            Margin="5"
            Grid.Row="1"
            Grid.Column="0"
            Grid.ColumnSpan="2"></Button>
</Grid>
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00246.jpeg)

## 第 3 章 SILVERLIGHT 布局管理

4. 现在，你已将按钮添加到中间列，应用程序应如图 3-16 所示。请注意按钮如何跨越两列并显示在中央。对于习惯使用表格进行布局的经验丰富的 HTML 开发者来说，这种方法应该非常熟悉，因为它与 `<TD>` 标签的 `colspan` 属性用法非常相似。

图 3-16. 使用嵌套网格和按钮的最终应用程序

在此示例中，你了解了如何使用 `Grid` 控件创建相对复杂的布局。如你所见，对于 Silverlight 应用程序而言，这是一个非常强大且灵活的布局工具。

## WrapPanel 控件

`WrapPanel` 控件最初随 Silverlight 3 通过 Silverlight 工具包发布。它与 `StackPanel` 控件非常相似，但有一个主要区别：当 `WrapPanel` 中的项目无法适应控件的宽度或高度时，它们会自动换行到新行（水平方向）或新列（垂直方向）。这使得 `WrapPanel` 非常适合布局未知数量的项目，因为它们会自动换行以占据控件的整个空间。

例如，查看图 3-17，你将看到 `WrapPanel` 在设置为水平和垂直方向时如何处理六个项目的放置。在水平方向上，`WrapPanel` 将项目一个接一个地向右放置，直到控件宽度无法容纳更多项目。此时，它开始将项目放置在第一行正下方的新行中。垂直方向也是如此，只是项目会堆叠在前一个项目下方，直到控件高度无法容纳新项目，此时它们会被放置在前一行的正右侧。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00154.png)

## 第 3 章 SILVERLIGHT 布局管理

图 3-17. `WrapPanel` 控件方向

### 动手实践：使用 WrapPanel 控件

在本练习中，你将探索 `WrapPanel` 控件，以及如何使用它在垂直和水平方向上堆叠显示未知数量的项目。让我们开始吧。

1. 打开 Visual Studio 2010，创建一个名为 `WrapPanel` 的新 Silverlight 应用程序。允许 Visual Studio 创建一个 Web 应用程序来托管该应用程序。
2. 当项目创建后，`MainPage.xaml` 文件会自动创建并在 XAML 设计器中打开。您需要向根 `Grid` 控件添加两行，然后在第一行放置一个 `WrapPanel`，在第二行放置一个标签为 `Add New Item` 的按钮。
3. `WrapPanel` 不属于核心 Silverlight 控件集，而是 Silverlight Toolkit 的一部分。因此，您需要确保已下载并安装该 Toolkit。有关 Toolkit 的更多信息，请参阅第 6 章。要为 `WrapPanel` 添加正确的 XML 命名空间，请通过在 Visual Studio 的工具箱中双击该控件来添加它。这样 Visual Studio 会自动将 XML 命名空间添加到页面中。
4. 首次添加 `WrapPanel` 时，您会注意到它设置了一些您可能不需要的属性。

```xml
<toolkit:WrapPanel Height="100"
    HorizontalAlignment="Left"
    Margin="10,10,0,0"
    Name="wrapPanel1"
    VerticalAlignment="Top"
    Width="200" />
```

5. 在这种情况下，您希望 `WrapPanel` 占据 Grid 顶行的所有可用空间。您不需要设置 `HorizontalAlignment`、`Margin`、`VerticalAlignment` 或 `Width` 属性，因此您可以手动在源代码中删除这些属性，或者使用 Visual Studio 2010 中的功能来辅助。在设计器中，右键单击 `WrapPanel` 并选择 `Reset Layout` ➤ `All`，如图 3-18 所示。

图 3-18. 使用 Visual Studio 2010 重置元素布局
6. 然后您会注意到 `WrapPanel` 的定义简化为以下源代码：

```xml
<toolkit:WrapPanel Name="wrapPanel1" />
```

7. 添加 `WrapPanel` 后，您的 XAML 源代码应如下所示：

# 第 3 章 Silverlight 中的布局管理

## DockPanel 控件

`DockPanel` 控件最初通过 Silverlight Toolkit 在 Silverlight 3 中发布。它提供了在四个方向（顶部、底部、右侧和左侧）停靠控件的能力。请参考图 3-21，该图展示了使用 `DockPanel` 控件的一种可能布局，其中包含五个控件。前两个控件停靠在左侧面板；第三个控件停靠在顶部中央面板；第四个控件停靠在底部中央面板；第五个控件停靠在右侧面板。

`图 3-21.` 使用 `DockPanel` 的可能布局

如果不使用 `DockPanel` 来实现此布局，则需要嵌套布局控件或使用相当复杂的 `Grid` 控件。关键在于，对于某些特定情况，`DockPanel` 绝对是一个非常有效的控件。

### 试一试：使用 DockPanel 控件

在本练习中，您将探索 `DockPanel` 控件，以及如何使用它来布局停靠在不同方向的控件。

1.  打开 Visual Studio 2010，创建一个名为 `DockPanel` 的新 Silverlight 应用程序。允许 Visual Studio 创建一个 Web 应用程序来托管该应用程序。

2.  项目创建后，文件 `MainPage.xaml` 会自动创建并在 XAML 设计器中打开。您将向根 `Grid` 添加一个 `DockPanel`，然后添加停靠在不同位置的按钮。

3.  就像您在上一节中对 `WrapPanel` 所做的那样，为了为 `DockPanel` 添加正确的 XML 命名空间，请通过在 Visual Studio 的“工具箱”中双击该控件来添加它。这样，Visual Studio 将自动向页面添加 XML 命名空间和程序集引用。

添加面板后，您可以根据需要修改标签。

4.  默认的停靠行为是将控件停靠在左侧。但是，如果您想更改此行为，可以使用 `Dock` 附加属性来更改。例如，要将控件停靠在右侧，您需要向控件添加属性 `DockPanel.Dock="Right"`。（请注意，必须包含 `xmlns` 属性。）

5.  完成添加控件后，您的 XAML 应如下所示：

    ```xml
    <Grid x:Name="LayoutRoot" Background="White">
        <toolkit:DockPanel Name="dockPanel1">
            <Button Content="Left Button" toolkit:DockPanel.Dock="Left" />
            <Button Content="Right Button" toolkit:DockPanel.Dock="Right" />
            <Button Content="Bottom Button" toolkit:DockPanel.Dock="Bottom" />
        </toolkit:DockPanel>
    </Grid>
    ```

6.  此代码的结果应如图 3-22 所示。

    `图 3-22.` 放置在 `DockPanel` 中的按钮

7.  请注意，放置在 `DockPanel` 中的最后一个按钮会自动填充剩余空间。这是 `DockPanel` 的默认行为。但是，如果您不希望 `DockPanel` 这样做，只需将 `LastChildFill` 属性设置为 `False` 添加到 `DockPanel` 即可。

    ```xml
    <Grid x:Name="LayoutRoot" Background="White">
        <toolkit:DockPanel Name="dockPanel1" LastChildFill="False">
            <Button Content="Left Button" toolkit:DockPanel.Dock="Left" />
            <Button Content="Right Button" toolkit:DockPanel.Dock="Right" />
            <Button Content="Bottom Button" toolkit:DockPanel.Dock="Bottom" />
        </toolkit:DockPanel>
    </Grid>
    ```

8.  添加此属性后，结果应如图 3-23 所示。

    `图 3-23.` 未使用 `LastChildFill` 时放置在 `DockPanel` 中的按钮

9.  控件在 `DockPanel` 中的放置顺序决定了它们如何与其他控件一起停靠。例如，请注意，标记为 `Bottom Button` 的按钮停靠在左侧和右侧按钮周围，因为它们更早地添加到 `DockPanel` 中。但是，如果您在 `DockPanel` 的第一个按钮位置添加另一个按钮并将其停靠在顶部，它将占据控件的整个宽度。

现在您需要为按钮点击事件添加代码。右键单击 XAML 中的 `addItem_Click`，然后选择“Navigate to Event Handler”。这将带您进入 `MainPage.xaml` 的代码隐藏文件。在 `addItem_Click` 事件处理程序中添加以下代码：

```csharp
private void addItem_Click(object sender, RoutedEventArgs e)
{
    Rectangle newRect = new Rectangle();
    newRect.Width = 50;
    newRect.Height = 50;
    newRect.Margin = new Thickness(5);
    newRect.Fill = new SolidColorBrush(Color.FromArgb(255, 0, 0, 0));
    wrapPanel1.Children.Add(newRect);
}
```

现在您可以测试应用程序。应用程序出现后，开始按下 `Add New Item` 按钮，观察项目水平排列，并在新项目无法适应控件宽度时自动换行到新行。（见图 3-19。）

`图 3-19.` 完成的水平 WrapPanel

此时，您可以进入 `MainPage.xaml` 的 XAML 设计器，向 `WrapPanel` 添加属性 `Orientation="Vertical"`，然后再次测试应用程序。这次您会注意到项目垂直排列，并在达到最大高度时换行到新列，如图 3-20 所示。

`图 3-20.` 完成的垂直 WrapPanel

原始 XAML 代码：

```xml
<UserControl x:Class="WrapPanel.MainPage"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="400"
    xmlns:toolkit="http://schemas.microsoft.com/winfx/2006/xaml/presentation/toolkit">
    <Grid x:Name="LayoutRoot" Background="White">
        <Grid.RowDefinitions>
            <RowDefinition />
            <RowDefinition Height="50" />
        </Grid.RowDefinitions>
        <toolkit:WrapPanel Name="wrapPanel1" />
        <Button x:Name="addItem"
            Click="addItem_Click"
            Content="Add New Item"
            Grid.Row="1" />
    </Grid>
</UserControl>
```