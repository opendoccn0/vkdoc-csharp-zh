# 用于渲染的几何图形

用于渲染的几何图形，分别通过 `PathGeometry`、`ClipGeometry`、`Geometry` 和 `Clip` 属性实现。

以下是一个使用了若干 `Geometry` 派生类型的 `Path` 示例。请注意，你将 `Path` 的 `Data` 属性设置为一个 `GeometryGroup` 对象，该对象包含其他 `Geometry` 派生对象，例如 `EllipseGeometry`、`RectangleGeometry` 和 `LineGeometry`。图 27-3 展示了输出结果。

```
<!-- 一个 Path 包含一组几何对象，通过 Data 属性设置。 -->
<Path Fill = "Orange" Stroke = "Blue" StrokeThickness = "3">
  <Path.Data>
    <GeometryGroup>
      <EllipseGeometry Center = "75,70" RadiusX = "30" RadiusY = "30" />
      <RectangleGeometry Rect = "25,55 100 30" />
      <LineGeometry StartPoint="0,0" EndPoint="70,30" />
      <LineGeometry StartPoint="70,30" EndPoint="0,30" />
    </GeometryGroup>
  </Path.Data>
</Path>
```

**图 27-3.** 包含多个几何对象的 Path

##### 第 27 章：WPF 图形渲染服务

图 27-3 中的图像也可以使用前面介绍的 `Line`、`Ellipse` 和 `Rectangle` 类来渲染。然而，这会在内存中创建多个 `UIElement` 对象。当你使用几何图形来建模要绘制的点，然后将几何图形集合放入一个能够渲染数据的容器（此处为 `Path`）中时，就能减少内存开销。

现在回想一下，`Path` 与 `System.Windows.Shapes` 中的其他成员具有相同的继承链，因此能够像其他 `UIElement` 对象一样发送相同的事件通知。因此，如果你在 Visual Studio 项目中定义了这个相同的 `<Path>` 元素，只需处理鼠标事件，就能判断用户是否点击了扫描线中的任意位置（请记住，Kaxaml 不允许你处理已编写标记的事件）。

## Path 建模“迷你语言”

在表 27-3 列出的所有类中，`PathGeometry` 在 XAML 或代码方面的配置最为复杂。这是因为 `PathGeometry` 的每个*线段*都由包含各种线段和图形的对象组成（例如 `ArcSegment`、`BezierSegment`、`LineSegment`、`PolyBezierSegment`、`PolyLineSegment`、`PolyQuadraticBezierSegment` 等）。以下是一个 `Path` 对象的示例，其 `Data` 属性已设置为一个由各种图形和线段组成的 `<PathGeometry>`：

```
<Path Stroke="Black" StrokeThickness="1" >
  <Path.Data>
    <PathGeometry>
      <PathGeometry.Figures>
        <PathFigure StartPoint="10,50">
          <PathFigure.Segments>
            <BezierSegment
              Point1="100,0"
              Point2="200,200"
              Point3="300,100"/>
            <LineSegment Point="400,100" />
            <ArcSegment
              Size="50,50" RotationAngle="45"
              IsLargeArc="True" SweepDirection="Clockwise"
              Point="200,100"/>
          </PathFigure.Segments>
        </PathFigure>
      </PathGeometry.Figures>
    </PathGeometry>
  </Path.Data>
</Path>
```

坦率地说，很少有程序员需要通过直接描述 `Geometry` 或 `PathSegment` 派生类来手动构建复杂的 2D 图像。在本章后面，你将学习如何将矢量图形转换为可在 XAML 中使用的路径语句。

即使有这些工具的帮助，定义复杂 `Path` 对象所需的 XAML 量也会非常庞大，因为数据包含了对各种 `Geometry` 或 `PathSegment` 派生类的完整描述。为了生成更简洁紧凑的标记，`Path` 类被设计为能够理解一种专门的“迷你语言”。

例如，你可以不将 `Path` 的 `Data` 属性设置为 `Geometry` 和 `PathSegment` 派生类型的集合，而是将其设置为一个包含若干已知符号和定义要渲染形状的各种值的字符串字面量。以下是一个简单示例，输出结果如图 27-4 所示：

```
<Path Stroke="Black" StrokeThickness="3" Data="M 10,75 C 70,15 250,270 300,175 H 240" />
```



### **图 27-4.** Path 微语言允许你紧凑地描述 `Geometry`/`PathSegment` 对象模型

`M` 命令（*move* 的缩写）接受一个 X,Y 位置，代表绘图的起始点。

`C` 命令接受一系列绘图点来渲染一条*曲线*（准确来说是三次贝塞尔曲线），而 `H` 则绘制一条*水平*线。

说实话，你需要手动构建或解析包含 Path 微语言指令的字符串字面量的可能性微乎其微。不过，至少当你在查看 XAML 生成的专用工具时，不会再感到惊讶了。

### WPF 画刷与画笔

WPF 的每种图形渲染选项（形状、绘图与几何图形以及可视化对象）都广泛使用了*画刷*，它允许你控制二维表面内部区域的填充方式。WPF 提供了六种不同的画刷类型，它们都继承自 `System.Windows.Media.Brush`。虽然 `Brush` 是抽象类，但表 27-4 中描述的子类几乎可以用来填充任何你能想到的区域。

#### **表 27-4.** WPF 画刷派生类型

| **画刷类型** | **用途说明** |
| --- | --- |
| `DrawingBrush` | 使用 `Drawing` 派生对象（`GeometryDrawing`、`ImageDrawing` 或 `VideoDrawing`）绘制区域 |
| `ImageBrush` | 使用图像（由 `ImageSource` 对象表示）绘制区域 |
| `LinearGradientBrush` | 使用线性渐变绘制区域 |
| `RadialGradientBrush` | 使用径向渐变绘制区域 |
| `SolidColorBrush` | 使用 `Color` 属性设置的单色绘制区域 |
| `VisualBrush` | 使用 `Visual` 派生对象（`DrawingVisual`、`Viewport3DVisual` 和 `ContainerVisual`）绘制区域 |

`DrawingBrush` 和 `VisualBrush` 类允许你基于现有的 `Drawing` 或 `Visual` 派生类构建画刷。当你使用 WPF 的另外两种图形选项（绘图或可视化对象）时，会用到这些画刷类，本章稍后将对此进行介绍。

顾名思义，`ImageBrush` 允许你通过设置 `ImageSource` 属性，构建一个显示外部文件或嵌入应用程序资源中图像数据的画刷。其余的画刷类型（`LinearGradientBrush` 和 `RadialGradientBrush`）使用起来相当直接，尽管在 XAML 中输入所需代码可能略显冗长。幸运的是，Visual Studio 支持集成的画刷编辑器，可以轻松生成样式化的画刷。

###### 使用 Visual Studio 配置画刷

让我们更新你的 WPF 绘图程序 `RenderingWithShapes`，使用一些更有趣的画刷。到目前为止，你在工具栏上用于渲染数据的三个形状都使用了简单的纯色，因此你可以用简单的字符串字面量来捕获它们的值。为了增加一点趣味，你现在将使用集成的画刷编辑器。确保 IDE 中打开的是初始窗口的 XAML 编辑器，并选中 `Ellipse` 元素。然后，在属性窗口中，找到“画刷”类别，并点击顶部列出的 `Fill` 属性（见图 27-5）。

#### **图 27-5.** 任何需要画刷的属性都可以使用集成的画刷编辑器进行配置

在画刷编辑器的顶部，你会看到一组所选项目“兼容画刷”的属性（即 `Fill`、`Stroke` 和 `OpacityMask`）。在此之下，你会看到一系列选项卡，允许你配置不同类型的画刷，包括当前的纯色画刷。你可以使用颜色选择器工具以及 ARGB（Alpha、红、绿、蓝，其中“Alpha”控制透明度）编辑器来控制当前画刷的颜色。使用这些滑块和相关的颜色选择区域，你可以创建任何类型的纯色。使用这些工具更改 `Ellipse` 的 `Fill` 颜色，并查看生成的 XAML。你会注意到颜色以十六进制值存储，如下所示：

```xml
<Ellipse Fill="#FF47CE47" Height="35" Width="35" />
```

更有趣的是，同一个编辑器允许你配置渐变画刷，用于定义一系列颜色和过渡点。回想一下，这个画刷编辑器提供了一组选项卡，第一个选项卡允许你设置*空画刷*以不渲染输出。其他四个选项卡允许你设置纯色画刷（你刚刚查看过的）、渐变画刷、平铺画刷或图像画刷。

点击渐变画刷按钮，编辑器将显示一些新选项（见图 27-6）。

左下角的三个按钮允许你选择线性渐变、选择径向渐变或反转渐变停止点。最底部的条带会显示每个渐变停止点的当前颜色，每个停止点由条带上的一个“滑块”标记。当你在渐变条带上拖动这些滑块时，可以控制渐变偏移量。此外，当你点击某个滑块时，可以通过颜色选择器更改该特定渐变停止点的颜色。最后，如果你直接点击渐变条带，可以添加渐变停止点。

#### **图 27-6.** Visual Studio 画刷编辑器允许你构建基本的渐变画刷

花几分钟时间试用这个编辑器，构建一个包含三个渐变停止点的径向渐变画刷，并将其设置为你选择的颜色。图 27-6 显示了你刚刚构建的画刷，使用了三种不同的绿色调。

完成后，IDE 将使用属性元素语法，用自定义画刷更新你的 XAML，并将其设置到兼容画刷的属性（本例中为 `Ellipse` 的 `Fill` 属性）上，如下所示：

```xml
<Ellipse Height="35" Width="35">
    <Ellipse.Fill>
        <RadialGradientBrush>
            <GradientStop Color="#FF17F800"/>
            <GradientStop Color="#FF24F610" Offset="1"/>
            <GradientStop Color="#FF1A6A12" Offset="0.546"/>
        </RadialGradientBrush>
    </Ellipse.Fill>
</Ellipse>
```

###### 在代码中配置画刷

既然你已经为 `Ellipse` 的 XAML 定义构建了自定义画刷，相应的 C# 代码就过时了，因为它仍然会渲染一个纯绿色的圆形。为了同步更新，请修改正确的 case 语句，使用你刚刚创建的同一个画刷。以下是必要的更新，它看起来比你预期的要复杂一些，仅仅是因为你通过 `System.Windows.Media.ColorConverter` 类将十六进制值转换为正确的 `Color` 对象（修改后的输出见图 27-7）：

```csharp
case SelectedShape.Circle:
    shapeToRender = new Ellipse() { Height = 35, Width = 35 };

    // 在代码中创建 RadialGradientBrush！
    RadialGradientBrush brush = new RadialGradientBrush();
    brush.GradientStops.Add(new GradientStop(
        (Color)ColorConverter.ConvertFromString("#FF77F177"), 0));
    brush.GradientStops.Add(new GradientStop(
        (Color)ColorConverter.ConvertFromString("#FF11E611"), 1));
    brush.GradientStops.Add(new GradientStop(
        (Color)ColorConverter.ConvertFromString("#FF5A8E5A"), 0.545));
    shapeToRender.Fill = brush;
    break;
```

#### **图 27-7.** 绘制更具特色的圆形

顺便提一下，你可以通过使用 `Colors` 枚举作为第一个构造函数参数来构建 `GradientStop` 对象，该枚举会返回一个配置好的 `Color` 对象。

```csharp
GradientStop g = new GradientStop(Colors.Aquamarine, 1);
```

或者，如果你需要更精细的控制，可以传入一个配置好的 `Color` 对象，如下所示：

```csharp
Color myColor = new Color() { R = 200, G = 100, B = 20, A = 40 };
GradientStop g = new GradientStop(myColor, 34);
```

当然，`Colors` 枚举和 `Color` 类并不仅限于渐变画刷。任何时候你需要在代码中表示颜色值时，都可以使用它们。

###### 配置画笔



与画笔相比，**笔**（`Pen`）是用于绘制几何图形边框的对象，或者在`Line`或`PolyLine`类的情况下，用于绘制线条几何图形本身。具体来说，`Pen`类允许你绘制指定粗细的线条，该粗细由`double`值表示。此外，`Pen`可以配置与`Shape`类中类似的属性，例如起始和终止笔帽、点划线图案等。例如，你可以向形状添加以下标记来定义笔属性：

```xml
<Pen Thickness="10" LineJoin="Round" EndLineCap="Triangle" StartLineCap="Round" />
```

在许多情况下，你不需要直接创建`Pen`对象，因为当你为属性（例如`StrokeThickness`）赋值给`Shape`派生类型（以及其他`UIElement`）时，这会间接完成。然而，在处理`Drawing`派生类型（本章稍后介绍）时，构建自定义`Pen`对象非常有用。Visual Studio 本身没有笔编辑器（*per se*），但它允许你使用“属性”窗口配置所选项目的所有与描边相关的属性。

##### 应用图形变换

为了结束对形状使用的讨论，我们来谈谈**变换**（*transformations*）这一主题。WPF 提供了许多扩展自`System.Windows.Media.Transform`抽象基类的类。表 27-5 列出了许多关键的现成`Transform`派生类。

**表 27-5.** `System.Windows.Media.Transform` 类型的关键派生类

| 类型 | 含义 |
|------|------|
| `MatrixTransform` | 创建一个任意的矩阵变换，用于在二维平面中操作对象或坐标系 |
| `RotateTransform` | 在二维 (x, y) 坐标系中，绕指定点顺时针旋转对象 |
| `ScaleTransform` | 在二维 (x, y) 坐标系中缩放对象 |
| `SkewTransform` | 在二维 (x, y) 坐标系中倾斜对象 |
| `TranslateTransform` | 在二维 (x, y) 坐标系中平移（移动）对象 |
| `TransformGroup` | 表示由其他`Transform`对象组成的复合变换 |

第 27 章 ■ WPF 图形渲染服务

变换可以应用于任何`UIElement`（例如，`Shape`的后代以及`Button`控件、`TextBox`控件等）。使用这些变换类，你可以以特定角度渲染图形数据，在表面上倾斜图像，并以多种方式展开、缩小或翻转目标项。

> **注意**：虽然变换对象可以在任何地方使用，但在处理 WPF 动画和自定义控件模板时，你会发现它们最为有用。正如你将在本章后面看到的，你可以使用 WPF 动画为自定义控件向最终用户添加视觉提示。

变换（或一组变换）可以通过两个常用属性`LayoutTransform`和`RenderTransform`分配给目标对象（例如，`Button`、`Path`等）。

`LayoutTransform`属性很有用，因为变换发生在元素被渲染到布局管理器**之前**，因此变换不会影响 Z 轴排序操作（换句话说，变换后的图像数据不会重叠）。

另一方面，`RenderTransform`属性发生在项目放入其容器**之后**，因此元素很可能以相互重叠的方式被变换，具体取决于它们在容器中的排列方式。

###### 初识变换

稍后你将向`RenderingWithShapes`项目添加一些变换逻辑。不过，要查看变换对象的实际效果，请打开 Kaxaml，在根`Page`或`Window`中定义一个简单的`StackPanel`，并将`Orientation`属性设置为`Horizontal`。现在，添加以下`Rectangle`，它将使用`RotateTransform`对象以 45 度角绘制：

```xml
<!-- 一个带有旋转变换的 Rectangle -->
<Rectangle Height="100" Width="40" Fill="Red">
    <Rectangle.LayoutTransform>
        <RotateTransform Angle="45"/>
    </Rectangle.LayoutTransform>
</Rectangle>
```



</Rectangle>

以下是一个使用 `<SkewTransform>` 在表面上倾斜 20 度的 `<Button>`：

`<!-- 应用了倾斜变换的按钮。 -->`

```
<Button Content ="点击我" Width="95" Height="40">
  <Button.LayoutTransform>
    <SkewTransform AngleX ="20" AngleY ="20"/>
  </Button.LayoutTransform>
</Button>
```

此外，这里还有一个使用 `ScaleTransform` 缩放 20 度的 `Ellipse`（注意其初始 `Height` 和 `Width` 的设定值），以及一个应用了变换对象组的 `TextBox`：

`<!-- 一个被缩放 20% 的椭圆。 -->`

```
<Ellipse Fill ="蓝色" Width="5" Height="5">
  <Ellipse.LayoutTransform>
    <ScaleTransform ScaleX ="20" ScaleY ="20"/>
  </Ellipse.LayoutTransform>
</Ellipse>
```

`<!-- 一个经过旋转和倾斜的文本框。 -->`

```
<TextBox Text ="我也是！" Width="50" Height="40">
  <TextBox.LayoutTransform>
    <TransformGroup>
      <RotateTransform Angle ="45"/>
      <SkewTransform AngleX ="5" AngleY ="20"/>
    </TransformGroup>
  </TextBox.LayoutTransform>
</TextBox>
```

请注意，应用变换时，你无需手动进行任何计算来正确响应命中测试、输入焦点或其他操作。WPF 图形引擎会为你处理这些任务。例如，在图 27-8 中，你可以看到 `TextBox` 仍然能够响应键盘输入。

**图 27-8.** 图形变换对象的效果

###### 变换画布数据

现在，让我们将一些变换逻辑整合到 `RenderingWithShapes` 示例中。除了对单个元素（例如 `Rectangle`、`TextBox` 等）应用变换对象外，你还可以对布局管理器应用变换对象，以变换其所有内部数据。例如，你可以将主窗口的整个 `DockPanel` 渲染成一个角度。

```
<DockPanel LastChildFill="True">
  <DockPanel.LayoutTransform>
    <RotateTransform Angle="45"/>
  </DockPanel.LayoutTransform>
  ...
</DockPanel>
```

对于这个示例来说，这有点极端，所以让我们添加一个最终（不那么激进）的功能，允许用户翻转整个 `Canvas` 及其包含的所有图形。首先，在你的 `ToolBar` 中添加一个最终的 `ToggleButton`，定义如下：

```
<ToggleButton Name="flipCanvas" Click="FlipCanvas_Click" Content="翻转画布！"/>
```

在 `Click` 事件处理程序中，如果这个新的 `ToggleButton` 被点击，则创建一个 `RotateTransform` 对象，并通过 `LayoutTransform` 属性将其连接到 `Canvas` 对象。如果 `ToggleButton` 未被点击，则通过将该属性设置为 `null` 来移除变换。

```
private void FlipCanvas_Click(object sender, RoutedEventArgs e)
{
  if (flipCanvas.IsChecked == true)
  {
    RotateTransform rotate = new RotateTransform(-180);
    canvasDrawingArea.LayoutTransform = rotate;
  }
  else
  {
    canvasDrawingArea.LayoutTransform = null;
  }
}
```

运行你的应用程序，并在画布区域添加大量图形，确保它们延伸到边缘。如果你点击新按钮，你会发现形状数据会流出画布的边界！这是因为你尚未定义裁剪区域（见图 27-9）。

**图 27-9.** 哎呀！变换后你的数据流到了画布之外！

修复这个问题很简单。无需手动编写复杂的裁剪逻辑代码，只需将 `Canvas` 的 `ClipToBounds` 属性设置为 `true`，即可防止子元素在父元素边界之外渲染。如果你再次运行程序，你会发现数据不会溢出画布边界。

```
<Canvas ClipToBounds = "True" ... >
```

最后需要做的一个小修改与以下事实有关：当你按下切换按钮翻转画布，然后点击画布绘制新形状时，你点击的点*并非*图形数据应用的点。相反，数据会渲染在鼠标光标的上方。



##### 第 27 章：WPF 图形渲染服务

要解决此问题，请在渲染发生前（通过 `RenderTransform`）将相同的变换对象应用于正在绘制的形状。以下是代码的关键部分：

```
private void CanvasDrawingArea_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
{
    // 为简洁起见，省略部分代码
    if (flipCanvas.IsChecked == true)
    {
        RotateTransform rotate = new RotateTransform(-180);
        shapeToRender.RenderTransform = rotate;
    }

    // 设置在画布中绘制的左上角位置。
    Canvas.SetLeft(shapeToRender,
        e.GetPosition(canvasDrawingArea).X);
    Canvas.SetTop(shapeToRender,
        e.GetPosition(canvasDrawingArea).Y);

    // 绘制形状！
    canvasDrawingArea.Children.Add(shapeToRender);
}
```

至此，我们对 `System.Windows.Shapes`、画笔和变换的探讨就告一段落了。在了解如何使用图形和几何体进行渲染之前，我们先来看看如何利用 Visual Studio 简化基本图形的处理工作。

###### 使用 Visual Studio 变换编辑器

在前面的示例中，我们通过手动输入标记和编写一些 C# 代码来应用各种变换。虽然这确实很有用，但你会很高兴地了解到，最新版本的 Visual Studio 内置了一个集成的变换编辑器。回想一下，任何 UI 元素都可以成为变换服务的接收者，包括包含各种 UI 元素的布局系统。为了演示 Visual Studio 变换编辑器的使用，创建一个名为 `FunWithTransforms` 的新 WPF 应用程序。

###### 构建初始布局

首先，使用集成的网格编辑器将初始的 `Grid` 拆分为两列（具体大小无关紧要）。

现在，在工具箱中找到 `StackPanel` 控件，将其添加到 `Grid` 的第一列并占据整个空间；然后向 `StackPanel` 中添加三个 `Button` 控件，如下所示：

```
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="*"/>
        <ColumnDefinition Width="*"/>
    </Grid.ColumnDefinitions>
    <StackPanel Grid.Row="0" Grid.Column="0">
        <Button Name="btnSkew" Content="倾斜" Click="Skew"/>
        <Button Name="btnRotate" Content="旋转" Click="Rotate"/>
        <Button Name="btnFlip" Content="翻转" Click="Flip"/>
    </StackPanel>
</Grid>
```

将按钮的处理程序添加到代码页面，如下所示：

```
private void Skew(object sender, RoutedEventArgs e)
{
}

private void Rotate(object sender, RoutedEventArgs e)
{
}

private void Flip(object sender, RoutedEventArgs e)
{
}
```

为了完成 UI，在 `Grid` 的第二列中创建一个你选择的图形（使用本章讨论的任何技术）。示例中使用的标记如下：

```
<Canvas x:Name="myCanvas" Grid.Column="1" Grid.Row="0">
    <Ellipse HorizontalAlignment="Left" VerticalAlignment="Top"
             Height="186" Width="92" Stroke="Black"
             Canvas.Left="20" Canvas.Top="31">
        <Ellipse.Fill>
            <RadialGradientBrush>
                <GradientStop Color="#FF951ED8" Offset="0.215"/>
                <GradientStop Color="#FF2FECB0" Offset="1"/>
            </RadialGradientBrush>
        </Ellipse.Fill>
    </Ellipse>
    <Ellipse HorizontalAlignment="Left" VerticalAlignment="Top"
             Height="101" Width="110" Stroke="Black"
             Canvas.Left="122" Canvas.Top="126">
        <Ellipse.Fill>
            <LinearGradientBrush EndPoint="0.5,1" StartPoint="0.5,0">
                <GradientStop Color="#FFB91DDC" Offset="0.355"/>
                <GradientStop Color="#FFB0381D" Offset="1"/>
            </LinearGradientBrush>
        </Ellipse.Fill>
    </Ellipse>
</Canvas>
```

图 27-10 显示了该示例的最终布局。

![图 27-10](img/index-1257_1.jpg)
![图 27-10](img/index-1257_2.jpg)

**图 27-10.** *变换示例的布局*

###### 在设计时应用变换

如前所述，Visual Studio 提供了一个集成的变换编辑器，可以在属性面板中找到。找到该区域，并确保展开变换部分以查看编辑器的 `RenderTransform` 和 `LayoutTransform` 部分（见图 27-11）。

**图 27-11.** *变换编辑器*



与“画笔”部分类似，“变换”部分提供了多个选项卡，用于配置对当前选中项的各种图形变换。表 27-6 描述了每个变换选项，按从左到右评估每个选项卡的顺序列出。

**表 27-6. 混合变换选项**

| 选项 | 含义 |
|------|------|
| `Translate` | 允许你在 X、Y 位置上偏移项目的位置。 |
| `Rotate` | 允许你以 360 度角旋转项目。 |
| `Scale` | 允许你在 X 和 Y 方向上按比例放大或缩小项目。 |
| `Skew` | 允许你在 X 和 Y 方向上按比例倾斜包含所选项目的边界框。 |
| `Center Point` | 当你旋转或翻转对象时，项目会相对于一个固定点（称为对象的*中心点*）移动。默认情况下，对象的中心点位于对象的中心；然而，此变换允许你更改对象的中心点，以便围绕不同的点旋转或翻转对象。 |
| `Flip` | 基于 X 或 Y 中心点翻转所选项目。 |

我建议你使用自定义形状作为目标来测试这些变换（只需按`Ctrl+Z`即可撤销上一步操作）。与“变换属性”面板的许多其他方面一样，每个变换部分都有一组独特的配置选项，随着你的尝试，这些选项应该会变得相当容易理解。例如，`Skew`变换编辑器允许你设置 X 和 Y 的倾斜值，`Flip`变换编辑器允许你在 x 轴或 y 轴上进行翻转，等等。

###### 在代码中变换画布

每个`Click`事件处理程序的实现大致相同。你将配置一个变换对象并将其分配给`myCanvas`对象。然后，当你运行应用程序时，可以单击按钮以查看应用变换后的结果。以下是每个事件处理程序的完整代码（请注意，你正在设置`LayoutTransform`属性，因此形状数据相对于父容器保持定位）：

```csharp
private void Flip(object sender, System.Windows.RoutedEventArgs e)
{
    myCanvas.LayoutTransform = new ScaleTransform(-1, 1);
}

private void Rotate(object sender, System.Windows.RoutedEventArgs e)
{
    myCanvas.LayoutTransform = new RotateTransform(180);
}

private void Skew(object sender, System.Windows.RoutedEventArgs e)
{
    myCanvas.LayoutTransform = new SkewTransform(40, -20);
}
```

##### 使用图形和几何体渲染图形数据

虽然`Shape`类型允许你生成任何类型的交互式二维表面，但由于其丰富的继承链，它们会带来相当大的内存开销。尽管`Path`类可以通过使用包含的几何体（而不是大量其他形状的集合）来帮助消除部分开销，但 WPF 提供了一个复杂的图形和几何体编程接口，可以渲染更轻量级的 2D 矢量图像。

此 API 的入口点是抽象的`System.Windows.Media.Drawing`类（位于`PresentationCore.dll`中），它本身除了定义一个用于容纳渲染的边界矩形外，几乎不做其他事情。`Drawing`类比`Shape`轻量得多，因为`UIElement`和`FrameworkElement`都不在其继承链中。

WPF 提供了多个扩展`Drawing`的类，每个类都代表一种特定的内容绘制方式，如表 27-7 所述。

**表 27-7. WPF 的 Drawing 派生类型**

| 类型 | 含义 |
|------|------|
| `DrawingGroup` | 用于将多个独立的`Drawing`派生对象组合成一个复合渲染。 |
| `GeometryDrawing` | 用于以非常轻量级的方式渲染 2D 形状。 |
| `GlyphRunDrawing` | 用于使用 WPF 图形渲染服务渲染文本数据。 |
| `ImageDrawing` | 用于将图像文件或几何体集渲染到边界矩形中。 |
| `VideoDrawing` | 用于播放音频文件或视频文件。此类型只能在使用时充分利用 |



