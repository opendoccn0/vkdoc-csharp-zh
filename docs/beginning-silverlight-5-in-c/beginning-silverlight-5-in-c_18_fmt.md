# Silverlight 中的布局管理

最终，这两种方法各有利弊。你需要根据具体的目的和目标，判断哪一种更适合你的应用程序。有关这些项目类型的更多信息，请参阅 MSDN 文档。

## 本章小结

本章介绍了 Visual Studio 2010 以及该版本提供的一些新功能，包括对多显示器和扩展管理的支持。此外，你还构建了自己的第一个 Silverlight 应用程序。

在下一章中，你将开始深入学习一些 Silverlight 控件，首先从布局管理控件开始。这些控件使你能够对 Silverlight 应用程序进行布局。

[www.it-ebooks.info](http://www.it-ebooks.info/)

# 第 3 章 Silverlight 中的布局管理

上一章概述了 Microsoft Visual Studio 2010，这是开发 Silverlight 应用程序的主要工具之一。在本章中，你将通过研究布局管理控件，开始深入进行一些 Silverlight 开发。

正如你所了解的，Silverlight 应用程序由许多由 XAML 定义的 Silverlight 对象组成。布局管理涉及描述这些对象在应用程序中的排列方式。Silverlight 包含五个布局管理控件：`Canvas`、`StackPanel`、`Grid`、`WrapPanel` 和 `DockPanel`。你将深入探讨每一个控件。到本章结束时，你应该能够很好地理解何时使用哪种布局控件。

## 布局管理

Silverlight 提供了一个非常灵活的布局管理系统，让你可以指定控件在 Silverlight 应用程序中的显示方式。你可以使用静态布局，也可以使用流式布局，后者允许你的布局在浏览器中调整 Silverlight 应用程序大小时自动调整。

Silverlight 提供的五个布局控件各有优缺点，如表 3-1 所示。

让我们从最基本的布局控件开始：`Canvas` 面板。

**表 3-1.** *布局控件的优缺点*

| 控件 | 描述 | 优点 | 缺点 |
|---------|-------------|------|------|
| `Canvas` | 基于控件的绝对位置。 | 布局非常简单。 | 要求每个控件都附加 `Canvas.Top` 和 `Canvas.Left` 属性来定义其在画布上的位置。 |
| `StackPanel` | 基于控件的水平或垂直“堆叠”。 | 允许快速创建动态布局。嵌套 `StackPanel` 控件可以实现一些有趣的布局。 | 布局仅限于项目的堆叠。间距仅限于向各个控件添加边距以及调整对齐方式（使用 `VerticalAlignment` 和 `HorizontalAlignment` 属性）。 |
| `Grid` | 模仿使用 HTML 中的表格元素来布局控件。 | 最灵活、最强大的布局控件。你可以使用 `Grid` 控件定义几乎任何类型的布局。 | 网格定义有时会变得相当复杂。嵌套 Grid 组件可能会令人困惑。 |
| `WrapPanel` | 基于控件的水平或垂直“堆叠”，当达到宽度或高度时自动换行到第二行或第二列。 | 与 `StackPanel` 非常相似，不同之处在于 `WrapPanel` 会自动将项目换行到第二行或第二列，因此非常适合包含未知数量项目的布局。 | 对布局的控制有限，因为当项目达到最大宽度或高度时会自动换行。 |
| `DockPanel` | 布局基于“停靠”的水平或垂直面板。 | 提供了一种创建基本布局的简单方法，以垂直或水平面板占用整个应用程序空间。 | 布局仅限于水平或垂直的“填充”面板，通常与其他嵌套布局控件结合使用。 |

## Canvas 面板

`Canvas` 面板是一个基本的布局控件，允许你使用相对于画布位置的显式坐标来定位 Silverlight 对象。你可以通过使用两个 XAML 附加属性 `Canvas.Left` 和 `Canvas.Top` 在 `Canvas` 面板中定位对象。图 3-1 显示了这些属性如何影响对象的位置。

**图 3-1.** *XAML 附加属性 `Canvas.Top` 和 `Canvas.Left` 允许你定位 Canvas 中的对象。*

`Canvas` 面板中的对象不受布局控件施加的任何布局策略的约束，并且当你的应用程序在浏览器中调整大小时，它们不会自动调整大小。

### 动手试一试：使用 Canvas 面板

让我们快速尝试一个使用 `Canvas` 面板的示例。

1. 打开 Visual Studio 2010，创建一个名为 `CanvasPanel` 的新 Silverlight 应用程序。让 Visual Studio 创建一个 Web 应用程序项目来托管该应用程序。

2. 创建项目后，你应该会看到 `MainPage.xaml` 文件。如果你没有看到 XAML 源代码，请切换到该视图，以便编辑 XAML。在主要的 `Grid` 元素内部，添加一个 `Canvas` 元素。为其分配 `Width` 属性为 300，`Height` 属性为 300。为了在应用程序中看到 `Canvas` 面板，还要将背景色设置为绿色。以下 XAML 添加了这个 `Canvas`：

```xml
<Grid x:Name="LayoutRoot" Background="White">
    <Canvas Background="Green" Width="300" Height="200">
    </Canvas>
</Grid>
```

3. 此时，你的 Silverlight 应用程序看起来并不令人兴奋。它只包含一个位于应用程序正中央的绿色矩形，如图 3-2 所示。

**图 3-2.** *带有绿色背景的默认 Canvas*

4. 让我们向这个 `Canvas` 面板添加一个按钮。添加以下代码来放置按钮，该按钮的标签为 `Button1`，`Width` 属性为 100，`Height` 属性为 30。（`Button` 控件将在第 4 章中详细介绍。）

```xml
<Grid x:Name="LayoutRoot" Background="White">
    <Canvas Background="Green" Width="300" Height="200">
        <Button Width="100" Height="30" Content="Button 1" />
    </Canvas>
</Grid>
```

5. 图 3-3 显示了画布中的按钮。

**图 3-3.** *画布中的单个按钮*

6. 让我们向 `Canvas` 添加另一个按钮，但这次通过设置其 `Canvas.Top` 和 `Canvas.Left` 作为附加属性，将其放置在第一个按钮的下方并稍微靠右的位置。给这个按钮的标签为 `Button 2`，如下所示：

```xml
<Grid x:Name="LayoutRoot" Background="White">
    <Canvas Background="Green" Width="300" Height="200">
        <Button Width="100" Height="30" Content="Button 1" />
        <Button Width="100" Height="30" Content="Button 2"
                Canvas.Left="10" Canvas.Top="40" />
    </Canvas>
</Grid>
```

7. 此时，画布中现在有两个按钮，但位于不同的位置，如图 3-4 所示。这仍然不是很令人兴奋，但这差不多就是 `Canvas` 所能达到的效果了。

**图 3-4.** *相对于画布定位的两个按钮*

8. 继续运行解决方案，查看最终结果在浏览器中的显示效果。输出如图 3-5 所示。

**图 3-5.** *在浏览器中看到的画布和两个按钮*

### 用你的应用程序填充整个浏览器窗口

默认情况下，在新的 Silverlight 项目中，根 `UserControl` 对象的宽度设置为 400，高度设置为 300。在某些情况下，你可能希望设置 Silverlight 应用程序在浏览器中的宽度和高度。然而，在其他时候，你可能希望 Silverlight 应用程序占据浏览器的整个窗口，并在浏览器调整大小时随之调整大小。这在 Silverlight 中非常容易实现。当你希望将宽度和高度设置为 100% 时，只需省略元素的 `Height` 和 `Width` 属性即可。

例如，以下源代码已针对 `Canvas` 面板和 Silverlight 应用程序进行调整，使其占据整个浏览器：

```
# StackPanel 控件

`StackPanel` 为开发者提供了一种快速定位对象的布局选项。`StackPanel` 控件允许你以更接近流式布局的方式定位 Silverlight 对象，将对象水平或垂直堆叠。图 3-7 展示了此布局控件的基本概念。

**图 3-7.** `StackPanel` 控件的方向

## 动手试一试：使用 StackPanel 控件

为了更好地理解 `StackPanel` 控件，让我们完成一个练习。

1.  在 Visual Studio 2010 中，创建一个名为 `StackPanel` 的新 Silverlight 应用程序，并允许 Visual Studio 创建一个网站项目来托管该应用程序。

2.  创建项目后，你应该会看到 `MainPage.xaml` 文件。如果你没有看到 XAML 源代码，请切换视图以便编辑 XAML。
    在主 `Grid` 元素内，添加一个 `StackPanel` 控件以及三个按钮，标签分别为 `Button 1`、`Button 2` 和 `Button 3`。为所有三个按钮设置宽度为 100，高度为 30。以下 XAML 添加了 `StackPanel` 控件和按钮（在所有练习中，新代码以粗体突出显示）：
    ```xml
    <Grid x:Name="LayoutRoot" Background="White">
        <StackPanel>
            <Button Width="100" Height="30" Content="Button 1"></Button>
            <Button Width="100" Height="30" Content="Button 2"></Button>
            <Button Width="100" Height="30" Content="Button 3"></Button>
        </StackPanel>
    </Grid>
    ```

3.  此时，你的应用程序应如图 3-8 所示。请注意，按钮是垂直堆叠的。这是因为 `StackPanel` 控件的默认堆叠方向是垂直的。
    **图 3-8.** 使用默认方向的 `StackPanel` 控件

4.  通过将 `Orientation` 属性设置为 `Horizontal`，将 `StackPanel` 控件的方向更改为水平，如下所示：
    ```xml
    <Grid x:Name="LayoutRoot" Background="White">
        <StackPanel Orientation="Horizontal">
            <Button Width="100" Height="30" Content="Button 1"></Button>
            <Button Width="100" Height="30" Content="Button 2"></Button>
            <Button Width="100" Height="30" Content="Button 3"></Button>
        </StackPanel>
    </Grid>
    ```

5.  通过这个简单的更改，按钮现在水平堆叠，如图 3-9 所示。

---

由于省略了 `UserControl` 和 `Canvas` 的 `Height` 和 `Width` 声明，当你运行 Silverlight 应用程序时，你会看到画布占据了浏览器窗口的 100%，如图 3-6 所示。它将随着浏览器大小的调整而调整大小。
**图 3-6.** 占据整个浏览器的 Silverlight 应用程序

如你所见，`Canvas` 面板是一个简单的布局控件。它可以在固定布局中非常有效地使用。然而，在大多数情况下，你会希望为应用程序使用静态布局。`StackPanel` 控件提供了一种更流畅的布局控件。

附：`UserControl` 与 `Canvas` 示例代码。
```xml
<UserControl x:Class="FillBrowser.MainPage"
    mc:Ignorable="d">
    <Grid x:Name="LayoutRoot" Background="White">
        <Canvas Background="Green">
        </Canvas>
    </Grid>
</UserControl>
```