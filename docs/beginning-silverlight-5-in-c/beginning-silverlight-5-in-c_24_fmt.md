# 第 3 章 — SILVERLIGHT 中的布局管理

3. 请注意，默认情况下，页面上已经添加了一个 `Grid` 控件。为了更好地观察情况，通过将 `ShowGridLines` 属性设置为 `true` 来打开网格线的显示。以下代码显示了这些添加内容。请记住，因为你没有指定网格的大小，它将自动占据父元素的整个大小，在此例中，即整个 Silverlight 应用程序。

```xml
<UserControl x:Class="GridPanel.MainPage"
             mc:Ignorable="d"
             d:DesignHeight="400" d:DesignWidth="600">
    <Grid ShowGridLines="True" x:Name="LayoutRoot" Background="White">
    </Grid>
</UserControl>
```

4. 接下来，在 `Grid` 控件中定义行和列。你可以使用 XAML 属性元素 `Grid.RowDefinitions` 和 `Grid.ColumnDefinitions` 来执行此操作。将以下 XAML 添加到你的新网格中：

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
</Grid>
```

5. 请注意，对于中间的行和列，你将 `Height` 和 `Width` 属性设置为 `"*"`。星号告诉行和列占据所有可用空间。当 `Grid` 控件随浏览器窗口调整大小时，这些列将被调整大小，以占据固定大小列未消耗的所有空间。添加这些行和列定义后，你的画布应如图 3-13 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/00240.jpeg)