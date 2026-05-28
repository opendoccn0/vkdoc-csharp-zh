# 第 26 章 ■ WPF 控件、布局、事件与数据绑定

```csharp
// 一个普通的、日常的.NET 属性。
private int _currNumber = 0;

public int CurrentNumber
{
    get => _currNumber;
    set
    {
        _currNumber = value;
        numberDisplay.Content = CurrentNumber.ToString();
    }
}
```

现在，更新 `MainWindow.xml` 中的 XAML 定义，在 `StackPanel` 布局管理器中声明自定义控件的一个实例。由于自定义控件不属于核心 WPF 程序集栈，你需要定义一个映射到该控件的自定义 XML 命名空间。以下是所需的标记：

```xml
<Window x:Class="CustomDepPropApp.MainWindow"
        xmlns:myCtrls="clr-namespace:CustomDependencyProperty"
        mc:Ignorable="d"
        Title="简单依赖属性应用" Height="450" Width="450"
        WindowStartupLocation="CenterScreen">
    <StackPanel>
        <myCtrls:ShowNumberControl HorizontalAlignment="Left" x:Name="myShowNumberCtrl"
                                   CurrentNumber="100"/>
    </StackPanel>
</Window>
```

如你所见，Visual Studio 设计器似乎正确显示了你在 `CurrentNumber` 属性中设置的值（参见图 26-23）。

`图 26-23. 你的属性似乎按预期工作`

然而，如果你想对 `CurrentNumber` 属性应用动画对象，使其在 10 秒内从 100 变化到 200，该怎么办？如果要在标记中实现，你可以像这样更新 `myCtrls:ShowNumberControl` 的作用域：

```xml
<myCtrls:ShowNumberControl x:Name="myShowNumberCtrl" CurrentNumber="100">
    <myCtrls:ShowNumberControl.Triggers>
        <EventTrigger RoutedEvent="myCtrls:ShowNumberControl.Loaded">
            <EventTrigger.Actions>
                <BeginStoryboard>
                    <Storyboard TargetProperty="CurrentNumber">
                        <Int32Animation From="100" To="200" Duration="0:0:10"/>
                    </Storyboard>
                </BeginStoryboard>
            </EventTrigger.Actions>
        </EventTrigger>
    </myCtrls:ShowNumberControl.Triggers>
</myCtrls:ShowNumberControl>
```

如果运行应用程序，动画对象无法找到正确的目标，并会抛出异常。原因是 `CurrentNumber` 属性尚未注册为依赖属性！

要解决这个问题，请返回自定义控件的代码文件，并完全注释掉当前的属性逻辑（包括私有支持字段）。

现在，添加以下代码将 `CurrentNumber` 创建为依赖属性：

```csharp
public int CurrentNumber
{
    get => (int)GetValue(CurrentNumberProperty);
    set => SetValue(CurrentNumberProperty, value);
}

public static readonly DependencyProperty CurrentNumberProperty =
    DependencyProperty.Register("CurrentNumber",
        typeof(int),
        typeof(ShowNumberControl),
        new UIPropertyMetadata(0));
```

这与你在 `Height` 属性实现中看到的内容类似；不过，这段代码是内联注册属性，而不是在静态构造函数中（这也没问题）。同时注意，这里使用了 `UIPropertyMetadata` 对象来定义整数的默认值（0），而不是更复杂的 `FrameworkPropertyMetadata` 对象。这是 `CurrentNumber` 作为依赖属性的最简单版本。

## 添加数据验证例程

虽然你现在有了一个名为 `CurrentNumber` 的依赖属性（并且不再抛出异常），但动画仍然不会生效。你可能想要进行的下一步调整是指定一个函数来执行一些数据验证逻辑。在本例中，假设你需要确保 `CurrentNumber` 的值介于 0 到 500 之间。

为此，请在 `DependencyProperty.Register()` 方法中添加最后一个参数，类型为 `ValidateValueCallback`，该参数指向一个名为 `ValidateCurrentNumber` 的方法。

`ValidateValueCallback` 是一个委托，只能指向返回 `bool` 且仅接受一个 `object` 参数的方法。这个 `object` 表示正在被赋值的新值。实现 `ValidateCurrentNumber` 返回 `true` 或 `false`，如果传入的值在预期范围内。

```csharp
public static readonly DependencyProperty CurrentNumberProperty =
    DependencyProperty.Register("CurrentNumber",
        typeof(int),
        typeof(ShowNumberControl),
        new UIPropertyMetadata(100),
        new ValidateValueCallback(ValidateCurrentNumber));

// 只是一个简单的规则。值必须在 0 到 500 之间。
public static bool ValidateCurrentNumber(object value) =>
    Convert.ToInt32(value) >= 0 && Convert.ToInt32(value) <= 500;
```

## 响应属性更改

现在你有了一个有效的数字，但仍然没有动画。你需要做的最后一项更改是，为 `UIPropertyMetadata` 的构造函数指定第二个参数，即一个 `PropertyChangedCallback` 对象。这个委托可以指向任何以 `DependencyObject` 作为第一个参数、以 `DependencyPropertyChangedEventArgs` 作为第二个参数的方法。首先，按如下方式更新你的代码：

```csharp
// 注意 UIPropertyMetadata 构造函数的第二个参数。
public static readonly DependencyProperty CurrentNumberProperty =
    DependencyProperty.Register("CurrentNumber", typeof(int), typeof(ShowNumberControl),
        new UIPropertyMetadata(100, new PropertyChangedCallback(CurrentNumberChanged)),
        new ValidateValueCallback(ValidateCurrentNumber));
```

在`CurrentNumberChanged()`方法中，你的最终目标是将`Label`的`Content`更改为`CurrentNumber`属性分配的新值。然而，你有一个大问题：`CurrentNumberChanged()`方法是静态的，因为它必须与静态的`DependencyProperty`对象一起工作。那么，你该如何访问当前`ShowNumberControl`实例的`Label`呢？该引用包含在第一个`DependencyObject`参数中。你可以使用传入的事件参数来找到新值。以下是更改`Label`的`Content`属性所需的代码：

```csharp
private static void CurrentNumberChanged(DependencyObject
    depObj, DependencyPropertyChangedEventArgs args)
{
    // 将 DependencyObject 转换为 ShowNumberControl。
    ShowNumberControl c = (ShowNumberControl)depObj;

    // 获取 ShowNumberControl 中的 Label 控件。
    Label theLabel = c.numberDisplay;

    // 使用新值设置 Label。
    theLabel.Content = args.NewValue.ToString();
}
```

呼！为了仅仅更改一个标签的输出，这真是一段漫长的路。好处是，你的`CurrentNumber`依赖属性现在可以成为 WPF 样式、动画对象、数据绑定操作等的目标。如果你再次运行应用程序，现在应该能在执行期间看到值的变化。

## 第 26 章 WPF 控件、布局、事件和数据绑定

至此，我们对 WPF 依赖属性的介绍就结束了。虽然我希望你对这些构造能做什么以及如何创建自己的依赖属性有了更好的了解，但请注意，这里还有很多细节我没有涉及。

如果你发现自己正在构建许多支持自定义属性的自定义控件，请查阅.NET Framework 4.7 SDK 文档中“WPF Fundamentals”节点下的“Properties”主题。在其中，你将找到更多关于构建依赖属性、附加属性、配置属性元数据的各种方法以及其他许多细节的示例。

### 总结

本章探讨了 WPF 控件的几个方面，首先概述了控件工具包和布局管理器（面板）的作用。第一个示例让你有机会构建一个简单的文字处理应用程序，该应用程序演示了 WPF 集成的拼写检查功能，以及如何构建带有菜单系统、状态栏和工具栏的主窗口。

更重要的是，你学习了如何使用 WPF 命令。回想一下，你可以将这些与控件无关的事件附加到 UI 元素或输入手势上，以自动继承开箱即用的服务（例如，剪贴板操作）。

你还学习了如何在 XAML 中构建复杂的 UI，同时了解了 WPF Ink API。你还了解了 WPF 数据绑定操作，包括如何使用`WPF DataGrid`类来显示来自自定义`AutoLot`数据库的数据。

最后，你研究了 WPF 如何为传统的.NET Core 编程原语（特别是属性和事件）赋予独特的风格。正如你所见，依赖属性允许你构建一个可以集成到 WPF 服务集（动画、数据绑定、样式等）中的属性。与此相关的是，路由事件提供了一种让事件在标记树中向上或向下流动的方式。

## 第 27 章 WPF 图形渲染服务

在本章中，你将研究 WPF 的图形渲染能力。正如你将看到的，WPF 提供了三种独立的方式来渲染图形数据：形状、图形和视觉对象。在了解了每种方法的优缺点之后，你将开始使用`System.Windows.Shapes`中的类来学习交互式 2D 图形的世界。之后，你将看到图形和几何体如何允许你以更轻量级的方式渲染 2D 数据。最后，你将学习视觉层如何为你提供最高级别的能力和性能。

在此过程中，你将探索几个相关主题，例如如何创建自定义画笔和钢笔，如何将图形变换应用于渲染，以及如何执行命中测试操作。你将看到 Visual Studio 的集成工具以及一个名为 Inkscape 的附加工具如何简化你的图形编码工作。

> **注意** 图形是 WPF 开发的一个关键方面。即使你不在构建图形密集型应用程序（例如视频游戏或多媒体应用程序），本章中的主题在你处理诸如控件模板、动画和数据绑定自定义等服务时也至关重要。

### 理解 WPF 的图形渲染服务

WPF 使用一种特定风格的图形渲染，称为保留模式图形。简单来说，这意味着由于你使用 XAML 或过程代码来生成图形渲染，因此 WPF 有责任持久化这些视觉项目，并确保它们以最佳方式被正确重绘和刷新。因此，当你渲染图形数据时，它始终存在，即使最终用户通过调整窗口大小或最小化窗口、或用另一个窗口覆盖该窗口来隐藏图像也是如此。

与此形成鲜明对比的是，以前的 Microsoft 图形渲染 API（包括 Windows Forms 的 GDI+）是即时模式图形系统。在这种模式下，程序员有责任确保在应用程序的生命周期内正确“记住”和更新渲染的视觉对象。例如，在 Windows Forms 应用程序中，渲染一个形状（如矩形）涉及处理`Paint`事件（或重写虚拟的`OnPaint()`方法），获取一个`Graphics`对象来绘制矩形，并且最重要的是，添加基础设施以确保在用户调整窗口大小时图像被持久化（例如，创建成员变量来表示矩形的位置，并在整个程序中调用`Invalidate()`）。

从即时模式到保留模式图形的转变确实是一件好事，因为程序员需要编写和维护的底层图形代码要少得多。然而，我并不是说 WPF 图形 API 与早期的渲染工具包*完全*不同。例如，与 GDI+一样，WPF 支持各种画笔类型和钢笔对象、命中测试技术、裁剪区域、图形变换。

© Andrew Troelsen, Phil Japikse 2022

A. Troelsen and P. Japikse, *Pro C# 10 with .NET 6*, [`doi.org/10.1007/978-1-4842-7869-7_27`](https://doi.org/10.1007/978-1-4842-7869-7_27#DOI)

### WPF 图形渲染选项

与 WPF 开发的其他方面一样，除了决定是通过 XAML 还是过程式 C# 代码（或两者结合）进行渲染之外，你还有多种关于如何执行图形渲染的选择。具体来说，WPF 提供了以下三种不同的图形数据渲染方式：

- **形状（Shapes）**：WPF 提供了 `System.Windows.Shapes` 命名空间，其中定义了一小部分用于渲染 2D 几何对象（矩形、椭圆、多边形等）的类。虽然这些类型使用简单且功能强大，但如果滥用，会带来相当大的内存开销。

- **绘图和几何图形（Drawings and geometries）**：WPF API 提供了第二种渲染图形数据的方式，即使用 `System.Windows.Media.Drawing` 抽象类的派生类。通过使用诸如 `GeometryDrawing` 或 `ImageDrawing` 之类的类（以及各种几何对象），你可以以更轻量级（但功能较少）的方式渲染图形数据。

- **可视化对象（Visuals）**：在 WPF 中渲染图形数据最快、最轻量的方式是使用可视化层，该层只能通过 C# 代码访问。通过使用 `System.Windows.Media.Visual` 的派生类，你可以直接与 WPF 图形子系统进行通信。

提供不同方式来完成同一件事（即渲染图形数据）的原因与内存使用以及最终的应用程序性能有关。由于 WPF 是一个图形密集型系统，应用程序在窗口表面上渲染数百甚至数千个不同的图像并非不合理，而实现方式（形状、绘图或可视化对象）的选择可能会产生巨大影响。

请理解，在构建 WPF 应用程序时，你很可能会用到所有这三种选项。根据经验法则，如果你需要少量可由用户操作的*交互式*图形数据（接收鼠标输入、显示工具提示等），则应使用 `System.Windows.Shapes` 命名空间中的成员。

相比之下，当你需要使用 XAML 或 C# 建模复杂的、通常是非交互式的、基于矢量的图形数据时，绘图和几何图形更为合适。虽然绘图和几何图形仍然可以响应鼠标事件、命中测试和拖放操作，但通常需要编写更多代码才能实现。

最后但同样重要的是，如果你需要以最快的方式渲染大量图形数据，可视化层是首选。例如，假设你正在使用 WPF 构建一个可以绘制数千个数据点的科学应用程序。使用可视化层，你可以以最优化的方式渲染这些绘图点。正如你将在本章后面看到的，可视化层只能通过 C# 代码访问，并且不适用于 XAML。

无论你采用哪种方法（形状、绘图和几何图形，或可视化对象），你都将使用常见的图形基元，例如画笔（填充内部）、钢笔（绘制外部）和变换对象（嗯，用于变换数据）。为了开始这段旅程，你将首先使用 `System.Windows.Shapes` 中的类。

> **注意**：WPF 还附带了一个完整的 API，可用于渲染和操作 3D 图形，但本文不涉及此内容。

### 使用形状渲染图形数据

`System.Windows.Shapes` 命名空间的成员提供了最直接、交互性最强，但同时也是最耗内存的二维图像渲染方式。该命名空间（定义在 `PresentationFramework.dll` 程序集中）非常小，仅包含六个扩展了抽象 `Shape` 基类的密封类：`Ellipse`、`Rectangle`、`Line`、`Polygon`、`Polyline` 和 `Path`。

抽象 `Shape` 类继承自 `FrameworkElement`，而 `FrameworkElement` 又继承自 `UIElement`。这些类定义成员来处理大小调整、工具提示、鼠标光标等。鉴于这个继承链，当你使用 `Shape` 派生类渲染图形数据时，这些对象在用户交互性方面几乎与 WPF 控件一样功能完备！

例如，判断用户是否点击了你渲染的图像，并不比处理 `MouseDown` 事件更复杂。举个简单的例子，如果你在初始 `Window` 的 `Grid` 中编写了以下 `Rectangle` 对象的 XAML：

```xml
<Rectangle x:Name="myRect" Height="30" Width="30" Fill="Green" MouseDown="myRect_MouseDown"/>
```

你可以为 `MouseDown` 事件实现一个 C# 事件处理程序，在点击时更改矩形的背景颜色，如下所示：

```csharp
private void myRect_MouseDown(object sender, MouseButtonEventArgs e)
{
    // Change color of Rectangle when clicked.
    myRect.Fill = Brushes.Pink;
}
```

与你可能使用过的其他图形工具包不同，你*无需*编写大量基础设施代码来手动将鼠标坐标映射到几何图形、手动计算命中测试、渲染到离屏缓冲区等。`System.Windows.Shapes` 的成员只是响应你注册的事件，就像典型的 WPF 控件（例如 `Button` 等）一样。

所有这些开箱即用功能的缺点是，这些形状确实会占用相当多的内存。如果你正在构建一个在屏幕上绘制数千个点的科学应用程序，使用形状将是一个糟糕的选择（本质上，它的内存消耗与渲染数千个 `Button` 对象差不多！）。然而，当你需要生成交互式 2D 矢量图像时，形状是一个绝佳的选择。

除了从 `UIElement` 和 `FrameworkElement` 父类继承的功能之外，`Shape` 为其每个子类定义了许多成员；表 27-1 展示了一些更有用的成员。

**表 27-1.** `Shape` 基类的关键属性

| **属性** | **含义** |
| --- | --- |
| `DefiningGeometry` | 返回一个 `Geometry` 对象，表示当前形状的整体尺寸。该对象*仅*包含用于渲染数据的绘图点，并且没有 `UIElement` 或 `FrameworkElement` 的功能痕迹。 |
| `Fill` | 允许你指定一个画笔对象来填充形状的内部区域。 |
| `GeometryTransform` | 允许你在形状渲染到屏幕*之前*对其应用变换。继承的 `RenderTransform` 属性（来自 `UIElement`）在形状渲染到屏幕*之后*应用变换。 |
| `Stretch` | 描述如何在分配的空间内填充形状，例如其在布局管理器中的位置。这是通过相应的 `System.Windows.Media.Stretch` 枚举来控制的。 |
| `Stroke` | 定义一个画笔对象，或者在某些情况下定义一个钢笔对象（实际上是伪装的画笔），用于绘制形状的边框。 |
| `StrokeDashArray`、`StrokeEndLineCap`、`StrokeStartLineCap`、`StrokeThickness` | 这些（以及其他）与描边相关的属性控制在绘制形状边框时如何配置线条。在大多数情况下，这些属性将配置用于绘制边框或线条的画笔。 |

> **注意** 如果你忘记设置 `Fill` 和 `Stroke` 属性，WPF 会给你“不可见”的画笔，因此形状将不会在屏幕上可见！

## 向 `Canvas` 添加矩形、椭圆和线条

你将构建一个 WPF 应用程序，该应用程序可以使用 XAML 和 C# 渲染形状，并在此过程中了解一些关于命中测试的过程。创建一个名为 `RenderingWithShapes` 的新 WPF 应用程序，并将 `MainWindow.xaml` 的标题更改为“Fun with Shapes!”。然后更新 `<Window>` 的初始 XAML，将 `Grid` 替换为包含一个（目前为空的）`<ToolBar>` 和一个 `<Canvas>` 的 `<DockPanel>`。请注意，每个包含的项目都通过 `Name` 属性具有合适的名称。

```xml
<DockPanel LastChildFill="True">
    <ToolBar DockPanel.Dock="Top" Name="mainToolBar" Height="50">
    </ToolBar>
    <Canvas Background="LightBlue" Name="canvasDrawingArea"/>
</DockPanel>
```

现在，用一组 `<RadioButton>` 对象填充 `<ToolBar>`，每个 `<RadioButton>` 包含一个特定的 `Shape` 派生类作为内容。注意，每个 `<RadioButton>` 被分配到相同的 `GroupName`（以确保互斥性），并且也被赋予了一个合适的名称。

```xml
<ToolBar DockPanel.Dock="Top" Name="mainToolBar" Height="50">
    <RadioButton Name="circleOption" GroupName="shapeSelection" Click="CircleOption_Click">
        <Ellipse Fill="Green" Height="35" Width="35" />
    </RadioButton>
    <RadioButton Name="rectOption" GroupName="shapeSelection" Click="RectOption_Click">
        <Rectangle Fill="Red" Height="35" Width="35" RadiusY="10" RadiusX="10" />
    </RadioButton>
    <RadioButton Name="lineOption" GroupName="shapeSelection" Click="LineOption_Click">
        <Line Height="35" Width="35" StrokeThickness="10" Stroke="Blue" X1="10" Y1="10" Y2="25" X2="25" StrokeStartLineCap="Triangle" StrokeEndLineCap="Round" />
    </RadioButton>
</ToolBar>
```

![](img/index-1240_1.png)

## 第 27 章 ■ WPF 图形渲染服务

如你所见，在 XAML 中声明 `Rectangle`、`Ellipse` 和 `Line` 对象非常直接，几乎无需额外说明。回想一下，`Fill` 属性用于指定绘制形状内部的*画笔*。当你需要纯色画笔时，只需指定一个已知值的硬编码字符串，底层的类型转换器就会生成正确的对象。`Rectangle` 类型的一个有趣特性是它定义了 `RadiusX` 和 `RadiusY` 属性，允许你渲染圆角。

`Line` 使用 `X1`、`X2`、`Y1` 和 `Y2` 属性表示其起点和终点（因为*高度*和*宽度*在描述线条时意义不大）。这里你设置了一些额外的属性，用于控制如何渲染线条的起点和终点，以及如何配置描边设置。图 27-1 显示了通过 Visual Studio WPF 设计器看到的渲染后的工具栏。

**图 27-1.** 将形状用作一组 RadioButton 的内容

现在，使用 Visual Studio 的“属性”窗口，为 `Canvas` 处理 `MouseLeftButtonDown` 事件，并为每个 `RadioButton` 处理 `Click` 事件。在你的 C# 文件中，目标是在用户点击 `Canvas` 时渲染选中的形状（圆形、正方形或线条）。首先，在你的 `Window` 派生类中定义以下嵌套枚举（以及相应的成员变量）：

```csharp
public partial class MainWindow : Window
{
    private enum SelectedShape
    { Circle, Rectangle, Line }
    private SelectedShape _currentShape;
}
```

在每个 `Click` 事件处理程序中，将 `currentShape` 成员变量设置为正确的 `SelectedShape` 值，如下所示：

```csharp
private void CircleOption_Click(object sender, RoutedEventArgs e)
{
    _currentShape = SelectedShape.Circle;
}

private void RectOption_Click(object sender, RoutedEventArgs e)
{
    _currentShape = SelectedShape.Rectangle;
}

private void LineOption_Click(object sender, RoutedEventArgs e)
{
    _currentShape = SelectedShape.Line;
}
```

在`Canvas`的`MouseLeftButtonDown`事件处理程序中，你将使用鼠标光标的`X`、`Y`位置作为起点，渲染出正确的形状（具有预定义大小）。以下是完整的实现，后续将进行分析：

```csharp
private void CanvasDrawingArea_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
{
    Shape shapeToRender = null;

    // 配置要绘制的正确形状。
    switch (_currentShape)
    {
        case SelectedShape.Circle:
            shapeToRender = new Ellipse() { Fill = Brushes.Green, Height = 35, Width = 35 };
            break;
        case SelectedShape.Rectangle:
            shapeToRender = new Rectangle()
            { Fill = Brushes.Red, Height = 35, Width = 35, RadiusX = 10, RadiusY = 10 };
            break;
        case SelectedShape.Line:
            shapeToRender = new Line()
            {
                Stroke = Brushes.Blue,
                StrokeThickness = 10,
                X1 = 0, X2 = 50, Y1 = 0, Y2 = 50,
                StrokeStartLineCap = PenLineCap.Triangle,
                StrokeEndLineCap = PenLineCap.Round
            };
            break;
    }
```