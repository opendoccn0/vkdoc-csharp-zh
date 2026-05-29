# Windows 10 UWP 中的主题、面板和控件

主题为应用中的所有页面提供一致的显示效果。控件为用户提供与应用交互的方式。面板则用于承载控件。三者共同帮助你定义用户界面。本章将快速浏览主题选项，然后深入探讨 Windows 10 UWP 应用开箱即用的面板和控件。

## 选择主题

Windows 10 UWP 应用默认使用浅色主题。对于基于平板的应用，使用深色主题通常更有利于用户和电池续航。然而，根据你的应用，浅色主题可能会带来更好的用户体验。

理解主题的最佳方式是实际观察它们的效果。为此，请打开 Visual Studio 并选择“新建项目” ➤ “Windows 通用” ➤ “空白应用（通用 Windows）”。将项目命名为 `Controls1`，如图 3-1 所示。

![A305665_2_En_3_Fig1_HTML.jpg](img/A305665_2_En_3_Fig1_HTML.jpg)

**图 3-1** Visual Studio 中的新建项目

在 Windows 8 中，可以通过在 `App.xaml` 中指定 `RequestedTheme="Light || Dark"` 来更改应用主题，如下代码所示：

```
RequestedTheme="Light || Dark"
```

在 Windows 10 UWP 应用中，在 `App.xaml` 中设置 `RequestedTheme` 会更改前景主题，但不会更改面板的背景主题。

要查看深色和浅色主题的实际效果，请在 `MainPage.xaml` 的 `Grid` 中添加一个 `TextBlock`，为 `HeaderTextBlockStyle` 添加样式，并将文本设置为 `"Hello, World"`。生成的代码如下所示：

```
<TextBlock Text="Hello, World" Style="{StaticResource HeaderTextBlockStyle}" />
```

运行程序时，`"Hello, World"` 将以浅色文本显示在深色背景上，如图 3-2 所示。

![A305665_2_En_3_Fig2_HTML.jpg](img/A305665_2_En_3_Fig2_HTML.jpg)

**图 3-2** 使用默认深色主题的文本块

在 `App.xaml` 中，将 `RequestedTheme="Light"` 添加到 `<Application />` 标签以切换到浅色主题：

```
<Application RequestedTheme="Light" ... />
```

再次运行程序时，只会显示一个深色屏幕。这是因为控件被设置为使用浅色主题。在浅色主题中，控件期望使用浅色背景，因此它们被配置为使用深色字体。面板（将在下一节介绍）必须将其背景设置为使用 `ApplicationPageBackgroundThemeBrush`，`RequestedTheme` 才能生效。

为此，请更改 `Grid` 以使其使用 `ApplicationPageBackgroundThemeBrush`，如下代码所示：

```
<Grid Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
```

再次运行应用程序，你将看到浅色背景上的深色文本，如图 3-3 所示。

![A305665_2_En_3_Fig3_HTML.jpg](img/A305665_2_En_3_Fig3_HTML.jpg)

**图 3-3** 使用浅色主题且网格已配置为使用请求主题的文本块

## 使用面板

在讨论控件之前，必须先讨论面板。面板是一种特殊的 UI 控件，用于“承载”其他控件，提供放置控件的位置，并帮助管理布局。面板对 Windows 10 UWP 来说并不新鲜；自 WPF 和 Silverlight 以来，它们就一直存在于 XAML 中。面板的类型决定了所包含控件的行为（下文将描述）。从概念上讲，它们与 ASP.NET 占位符控件非常相似，因为它们都包含其他控件，并且都可以在运行时通过代码添加控件。然而，虽然 ASP.NET 占位符控件只是创建 UI 的另一种选择，但 XAML 容器是创建 UI 的关键组件。Windows 10 提供了多种开箱即用的面板类型，其中最重要的是：

*   `Canvas`

*   `Grid`

*   `StackPanel`

*   `RelativePanel`

### Canvas 控件

`Canvas` 控件主要用于游戏和其他需要精确（到像素）控制应用中每个对象位置的应用。我们将展示如何使用 `Canvas`，但本书后续部分将不再涉及，因为我们的重点不是游戏。

首先，打开 `MainPage.xaml` 并移除 `Grid` 和 `TextBlock`。接下来，添加一个 `Canvas`。同样，要添加 `Canvas`（或任何其他控件），你可以从工具箱将其拖到设计图面或 XAML 中，或者通过键入以下内容手动输入（替换原来 `Grid` 的位置）：

```
<Canvas>
</Canvas>
```

#### 添加控件的方法

根据你向页面添加控件的方式，生成的 XAML 可能会有很大不同。如果你通过将控件从工具箱直接拖到 XAML 编辑器中来添加，生成的 XAML 将非常简洁：

```
<Button Content="Click Me" />
```

如果你通过将控件从工具箱拖到 Visual Studio 的设计图面上来添加，控件上会设置更多属性，因为设计图面会解释控件被放置的位置。例如，在我的测试应用中，将一个控件拖到设计图面上会生成以下 XAML：

```
<Button Content="Click Me" HorizontalAlignment="Left" Margin="10,10,0,0" VerticalAlignment="Top" Width="100"/>
```

不同的添加控件方法各有利弊。最好的方法是全部尝试一下，然后确定哪种方法最适合你。

你将把控件放置在 `Canvas` 控件内部（即开始和结束标签之间）。如果你将一个 `Ellipse` 拖到设计图面上，Visual Studio 会为你填充许多属性，以便 `Ellipse` 可见：

```
<Ellipse Fill="#FFF4F4F5" Height="100" Width="100" Canvas.Left="205" Canvas.Top="111"/>
```

将 `Height` 和 `Width` 设置为相同的值（此处为 100）会使 `Ellipse` 变成一个圆形。`Canvas.Left` 和 `Canvas.Top` 属性设置了 `Ellipse` 相对于 `Canvas` 左边界和上边界的位置。在此例中，`Ellipse` 位于左边距右侧 205 像素，上边界下方 111 像素处。

将 `Fill` 属性更改为 `"Red"` 可以更清晰地看到圆形。

你可以将任意数量的对象放置到 `Canvas` 上。尝试以下 XAML：

```
<Canvas>
    <Rectangle Fill="Blue" Height="100" Width="100" Canvas.Left="50" Canvas.Top="50"/>
    <Rectangle Fill="Green" Height="100" Width="100" Canvas.Left="100" Canvas.Top="100"/>
    <Ellipse Fill="Red" Height="100" Width="100" Canvas.Left="75" Canvas.Top="75" Canvas.ZIndex="1"/>
</Canvas>
```

结果如图 3-4 所示。

![A305665_2_En_3_Fig4_HTML.jpg](img/A305665_2_En_3_Fig4_HTML.jpg)

**图 3-4** 两个矩形和一个椭圆

通常情况下，这会创建两个矩形和一个椭圆（由于高度和宽度设置为相同值，因此显示为圆形）。第二个矩形会部分覆盖椭圆，因为它在 XAML 中是在椭圆之后声明的。然而，在此例中，椭圆遮挡了矩形，因为椭圆的 `ZIndex` 设置得更高（将椭圆“置于”矩形“之上”）。`ZIndex` 决定了图层顺序，就像形状位于三维表面上一样，如图 3-5 所示。

![A305665_2_En_3_Fig5_HTML.jpg](img/A305665_2_En_3_Fig5_HTML.jpg)

**图 3-5** ZIndex

`Canvas` 控件在处理动画时才能真正发挥其作用，但这超出了本书的讨论范围。

### Grid 控件

`Grid` 控件是 Windows 10 UWP 的主力面板。它非常常用，以至于微软将其设为新窗口的默认面板。

#### 定义行和列

可以想见，网格由行和/或列组成。你可以使用各种度量单位来定义它们。最常见的方法是定义实际大小：

```
<Grid.RowDefinitions>
    <RowDefinition Height="50"/>
    <RowDefinition Height="100"/>
</Grid.RowDefinitions>
```

或者定义两行或多行的相对大小：

```
<Grid.RowDefinitions>
    <RowDefinition Height="1*"/>
    <RowDefinition Height="2*"/>
</Grid.RowDefinitions>
```

这段代码表示第二行将是第一行的两倍大（并将占据可用空间的三分之二）。单独的星号表示 `1*`。

最后一种定义方法是声明大小为 `"Auto"`，在这种情况下，它将根据该行或列中最大的对象来调整大小。

为了全面了解其工作原理，创建一个名为 `Controls2` 的新项目，并在提供的 `Grid` 中添加以下代码：

```
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="1*"/>
        <RowDefinition Height="2*"/>
    </Grid.RowDefinitions>
    <Rectangle Fill="Red" Height="40" Grid.Row="0"/>
    <Rectangle Fill="Green" Height="40" Grid.Row="1"/>
    <Rectangle Fill="Blue" Height="40" Grid.Row="2"/>
</Grid>
```

请注意，所有矩形的大小相同（`Height="40"`），但行的大小不同。结果如图 3-6 所示。

![A305665_2_En_3_Fig6_HTML.jpg](img/A305665_2_En_3_Fig6_HTML.jpg)

**图 3-6** 具有不同高度的 Grid

在`Figure [3-6]`中需要注意以下几点：第一个矩形位于一个高度为 100 像素的行中，并居中对齐。第二行根据矩形的大小自动调整高度。接下来的两行按 1:2 的比例分配剩余空间，矩形在各行中居中对齐。为了更清晰地展示这些效果，图片已进行了裁剪。

请注意，设计界面边框上显示了相对尺寸（例如`100`、`1*`、`2*`等），以便于查看和调整大小。

在此示例中，我们将所有内容放置在第一列以节省图片空间。

## 对齐、边距和内边距

在`Grid`的行和列中放置对象时，通常需要更精细地控制其位置。首先可以设置的属性是`horizontalAlignment`和`VerticalAlignment`。这些是枚举常量，如`Figure [3-7]`所示。

![A305665_2_En_3_Fig7_HTML.jpg](img/A305665_2_En_3_Fig7_HTML.jpg)

**Figure 3-7** 设置`VerticalAlignment`

边距用于进一步微调对象在网格单元格中的位置。您可以设置以下三种类型的边距值：

*   **单个值**：如果在 XAML 中将边距设置为单个值，则所有四个边距（上、左、下、右）都将设置为该值。

*   **一对值**：如果将边距设置为一对值，则左右边距将设置为第一个数字，上下边距将设置为第二个数字。

*   **四个值**：最后，如果将边距设置为四个数字，则它们将按左、上、右、下的顺序分配。这与 Web 开发中的层叠样式表（CSS）不同，CSS 中的顺序是上、右、下、左。

因此，如果您设置：

```
Margin ="5"
```

则会在对象周围创建一个 5 像素的边距。但如果您设置：

```
Margin = "10, 20"
```

则会在左右两侧创建 10 像素的边距，在上下两侧创建 20 像素的边距。最后，如果您设置：

```
Margin = "5, 10, 0, 20"
```

则会在左侧创建 5 像素、顶部 10 像素、右侧 0 像素、底部 20 像素的边距。

`Padding`指的是控件内部边框与其内容之间的空间。当您创建一个按钮并设置`Padding`时，可以看到内边距的效果——内容与边缘的距离会增大。在`Controls2a`中，我们创建了三个按钮，第二个按钮的`Padding`设置得非常小，第三个按钮的`Padding`设置得非常大：

结果如`Figure [3-8]`所示。

![A305665_2_En_3_Fig8_HTML.jpg](img/A305665_2_En_3_Fig8_HTML.jpg)

**Figure 3-8** `Padding`

从`Figure [3-8]`中可以看出，`Padding`会影响内容周围的间距，但仅限于按钮内部，不会影响按钮之间的间距（按钮间距由`Margin`控制）。

## `StackPanel`控件

`StackPanel`控件既简单又实用。它允许您将一个对象“堆叠”在另一个对象之上，或者将一个对象放在另一个对象的右侧（水平堆叠）。对象之间默认没有间距，但您可以通过设置`Margin`轻松添加空间。您可以在堆栈中添加任何控件，包括另一个堆栈。

例如，创建一个新应用程序（`Controls3`）并添加以下代码：

这里有两个`StackPanel`实例——一个外部`StackPanel`和一个内部`StackPanel`。外部`StackPanel`由一个`Rectangle`和一个`Ellipse`上下堆叠组成。内部`StackPanel`的`Orientation`属性设置为`Horizontal`（默认值为`Vertical`），内部`StackPanel`中包含两个稍小的椭圆。

结果如`Figure [3-9]`所示。

![A305665_2_En_3_Fig9_HTML.jpg](img/A305665_2_En_3_Fig9_HTML.jpg)

**Figure 3-9** `StackPanel`对象

## `RelativePanel`控件

`RelativePanel`控件允许您相对于彼此排列元素。使用此面板可以精确控制元素的位置。例如，我们可以使用以下 XAML 创建一个类似旗帜的图案：

在`Figure [3-10]`中，您会看到一个白色框和交替的蓝色与红色线条，所有这些都位于一个黄色框之上。

![A305665_2_En_3_Fig10_HTML.jpg](img/A305665_2_En_3_Fig10_HTML.jpg)

**Figure 3-10** 旗帜设计

## `Border`控件

`Border`控件是一个容器，可以在一个或多个其他对象周围绘制边框、背景，或两者兼有。从技术上讲，`Border`控件（与许多其他控件一样）只能包含一个对象作为其内容，但该对象可以是`StackPanel`之类的控件，而`StackPanel`又可以包含多个对象，这大大提高了`Border`的实用性。创建另一个名为`Controls4`的项目，并将以下 XAML 添加到主页：

在`Figure [3-11]`中，两个正方形之间有 10 像素的间距。这是因为每个正方形都声明了 5 像素的边距，并且上方矩形的底部边距与下方矩形的顶部边距相加（5 + 5）。

![A305665_2_En_3_Fig11_HTML.jpg](img/A305665_2_En_3_Fig11_HTML.jpg)

**Figure 3-11** `Border`控件

## 使用控件

除了各种面板之外，Windows 10 UWP 工具箱还包含大量用于收集或显示信息以及与最终用户交互的控件。您可以通过多种方式将控件添加到页面：

*   打开 Blend 并将控件拖到设计图面上。

*   打开 Blend 并在 XAML 中手动创建控件。

*   打开 Visual Studio 并将控件拖到设计图面上。

*   打开 Visual Studio 并将控件拖到 XAML 中。

*   打开 Visual Studio 并在 XAML 中手动创建控件。

选择几乎太多了。为简单起见，我们假设您正在使用 Visual Studio。Blend 是用于 XAML 设计工作（如布局控件等）的强大工具，我们强烈建议您了解一下，但设计工作通常最好在 Blend 中完成。

将控件从工具箱拖到设计图面或直接拖到 XAML 源代码中，是向页面添加控件的好方法。如果您的控件需要特殊的命名空间，Visual Studio 会在您将控件拖入时自动添加。如果您通过手动输入 XAML 来添加控件，则需要手动添加命名空间。

本章介绍了一些更重要的控件和面板，但并非详尽无遗。一些控件（如`GridView`）将在本书后面详细讨论。

## `TextBlock`和`TextBox`

有许多简单的控件用于向用户显示数据或从用户处检索数据。例如，文本通常使用`TextBlock`控件显示，并使用`TextBox`控件从用户处检索。在`Controls5`中，我们创建了一个非常简单的数据输入表单，如下所示：

我们首先为`Grid`设置三行两列，然后用`TextBlock`和`TextBox`控件填充生成的单元格。请注意，控件的默认位置是`Grid.Row="0"`和`Grid.Cell="0"`，因此我们只需要在需要不同行或单元格时进行指定。虽然最佳编程实践是同时指定默认值，但通常如果未指定，则假定单元格或行为 0，我们在此处也这样展示。

此代码的结果如`Figure [3-12]`所示。

![A305665_2_En_3_Fig12_HTML.jpg](img/A305665_2_En_3_Fig12_HTML.jpg)

**Figure 3-12** 简单的数据输入表单

数据输入表单中的文本框在用户开始输入后，右侧会显示一个 X，允许用户删除文本并重新开始，如`Figure [3-13]`所示。

![A305665_2_En_3_Fig13_HTML.jpg](img/A305665_2_En_3_Fig13_HTML.jpg)

**Figure 3-13** 文本框中用于删除的 X