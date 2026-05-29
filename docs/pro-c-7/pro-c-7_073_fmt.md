# 在 `WrapPanel` 面板中定位内容

`WrapPanel` 允许你定义内容，这些内容会随着窗口大小的调整在面板中流动排列。在 `WrapPanel` 中定位元素时，你不需要像通常使用 `Canvas` 那样指定上、下、左、右的停靠值。然而，每个子元素都可以自由定义 `Height` 和 `Width` 值（以及其他属性值），以控制其在容器中的整体大小。

由于 `WrapPanel` 中的内容不会停靠到面板的特定边，因此声明元素的顺序非常重要（内容从第一个元素渲染到最后一个元素）。如果你加载 `SimpleWrapPanel.xaml` 文件中的 XAML 数据，你会发现它包含以下标记（包含在 `Page` 定义中）：

```
<Page xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
  <WrapPanel>
    <Button Content="Button 1" Width="100" Height="30"/>
    <Button Content="Button 2" Width="100" Height="30"/>
    <Button Content="Button 3" Width="100" Height="30"/>
  </WrapPanel>
</Page>
```

当你加载此标记时，内容看起来会有些杂乱，因为它从左到右在窗口中流动（见图 25-2）。

![A340876_8_En_25_Fig2_HTML.jpg](img/A340876_8_En_25_Fig2_HTML.jpg)

**图 25-2.** `WrapPanel` 中的内容行为类似于传统的 HTML 页面

默认情况下，`WrapPanel` 中的内容从左到右流动。但是，如果你将 `Orientation` 属性的值更改为 `Vertical`，则可以使内容从上到下换行。

你可以通过指定 `ItemWidth` 和 `ItemHeight` 值来声明 `WrapPanel`（以及其他一些面板类型），这些值控制每个项目的默认大小。如果子元素提供了自己的 `Height` 和/或 `Width` 值，它将相对于面板建立的大小进行定位。请考虑以下标记：

```
<WrapPanel ItemWidth="100" ItemHeight="50">
  <Button Content="Button 1"/>
  <Button Content="Button 2" Width="150"/>
  <Button Content="Button 3"/>
</WrapPanel>
```

渲染后的代码如图 25-3 所示（注意 `Button` 控件的大小和位置，它指定了唯一的 `Width` 值）。

![A340876_8_En_25_Fig3_HTML.jpg](img/A340876_8_En_25_Fig3_HTML.jpg)

**图 25-3.** `WrapPanel` 可以设置给定项目的宽度和高度

在查看图 25-3 之后，你可能会同意，`WrapPanel` 通常不是直接在窗口中排列内容的最佳选择，因为当用户调整窗口大小时，其元素可能会变得混乱。在大多数情况下，`WrapPanel` 会作为另一种面板类型的子元素，允许窗口的一小块区域在调整大小时换行其内容（例如，`ToolBar` 控件）。