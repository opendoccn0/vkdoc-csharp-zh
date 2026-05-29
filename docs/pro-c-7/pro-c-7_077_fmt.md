# 在 `DockPanel` 面板中定位内容

`DockPanel`通常用作容器，容纳任意数量的附加面板以对相关内容进行分组。`DockPanel`使用附加属性语法（如`Canvas`或`Grid`类型所示）来控制每个项目在`DockPanel`内的停靠位置。

`SimpleDockPanel.xaml`文件定义了以下简单的`DockPanel`定义，其输出如图 25-8 所示：

![A340876_8_En_25_Fig8_HTML.jpg](img/A340876_8_En_25_Fig8_HTML.jpg)

**图 25-8.** 一个简单的 `DockPanel`

> **注意：** 如果将多个元素添加到`DockPanel`的同一侧，它们将按照声明的顺序沿指定边缘堆叠。

使用`DockPanel`类型的好处在于，当用户调整窗口大小时，每个元素都保持连接到面板的指定侧（通过`DockPanel.Dock`）。另请注意，此示例中的开始`DockPanel`标签将`LastChildFill`属性设置为`true`。由于`Button`控件确实是容器中的“最后一个子元素”，因此它将在剩余空间中被拉伸。