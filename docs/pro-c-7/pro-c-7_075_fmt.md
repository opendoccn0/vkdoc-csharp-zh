# 在 `Grid` 面板中定位内容

在 WPF API 提供的所有面板中，`Grid` 无疑是最灵活的。类似于 HTML 表格，`Grid` 可以被划分成一组单元格，每个单元格提供内容。在定义 `Grid` 时，你需要执行三个步骤。

1. 定义并配置每一列。
2. 定义并配置每一行。
3. 使用附加属性语法将内容分配给网格的每个单元格。

> **注意：** 如果你没有定义任何行或列，`Grid` 默认为一个填充整个窗口表面的单元格。此外，如果你没有为 `Grid` 内的子元素分配单元格值（列和行），它会自动附加到第 0 列、第 0 行。

你通过使用 `Grid.ColumnDefinitions` 和 `Grid.RowDefinitions` 元素来实现前两个步骤（定义列和行），这两个元素分别包含 `ColumnDefinition` 和 `RowDefinition` 元素的集合。网格中的每个单元格确实是一个真正的 `.NET` 对象，因此你可以根据需要配置每个单元格的外观、感觉和行为。

以下是一个 `Grid` 定义（你可以在 `SimpleGrid.xaml` 文件中找到），它将你的 UI 内容排列成如图 25-6 所示：

```
<Grid>
  <Grid.ColumnDefinitions>
    <ColumnDefinition Width="100"/>
    <ColumnDefinition Width="200"/>
  </Grid.ColumnDefinitions>
  <Grid.RowDefinitions>
    <RowDefinition Height="50"/>
    <RowDefinition Height="100"/>
  </Grid.RowDefinitions>
  
  <Button Grid.Column="0" Grid.Row="0" Content="Top Left"/>
  <Button Grid.Column="1" Grid.Row="0" Content="Top Right"/>
  <Rectangle Grid.Column="0" Grid.Row="1" Fill="LightGreen"/>
  <Button Grid.Column="1" Grid.Row="1" Content="Bottom Right"/>
</Grid>
```

请注意，每个元素（包括为了增加效果而加入的浅绿色 `Rectangle` 元素）都使用 `Grid.Row` 和 `Grid.Column` 附加属性将自身连接到网格中的一个单元格。默认情况下，网格中单元格的排序从左上角开始，你使用 `Grid.Column="0" Grid.Row="0"` 来指定。鉴于你的网格定义了总共四个单元格，你可以使用 `Grid.Column="1" Grid.Row="1"` 来标识右下角的单元格。

![A340876_8_En_25_Fig6_HTML.jpg](img/A340876_8_En_25_Fig6_HTML.jpg)

**图 25-6.** `Grid` 面板的实际应用

## 调整 Grid 列和行的大小

网格中的列和行可以通过以下三种方式之一进行大小调整。

- 绝对大小（例如，100）
- 自动大小
- 相对大小（例如，3x）

绝对大小正如你所期望的那样；列（或行）被调整为特定数量的设备无关单位。自动大小根据列或行中包含的控件来调整每列或每行的大小。相对大小几乎等同于 CSS 中的百分比大小。相对大小列或行中数字的总和将被分配到总可用空间。

在以下示例中，第一行获得 25% 的空间，第二行获得 75% 的空间：

```
<Grid>
  <Grid.RowDefinitions>
    <RowDefinition Height="*"/>
    <RowDefinition Height="3*"/>
  </Grid.RowDefinitions>
</Grid>
```

## 带有 `GridSplitter` 类型的 Grid