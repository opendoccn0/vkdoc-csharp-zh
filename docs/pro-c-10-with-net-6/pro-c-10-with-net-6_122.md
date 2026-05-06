# WPF 图形渲染服务

`procedural code`。如果你希望通过 XAML 播放视频，`MediaPlayer` 类型是更好的选择。

由于 `Drawing` 派生类型更加轻量，它们本身不支持处理输入事件，因为它们不是 `UIElement` 或 `FrameworkElement`（尽管可以通过编程方式执行命中测试逻辑）。

`Drawing` 派生类型与 `Shape` 派生类型的另一个关键区别在于，`Drawing` 派生类型无法自行渲染，因为它们并非派生自 `UIElement`！相反，派生类型必须放置在宿主对象（具体为 `DrawingImage`、`DrawingBrush` 或 `DrawingVisual`）中才能显示其内容。

`DrawingImage` 允许你将绘图和几何图形放置在 WPF 的 `Image` 控件中，该控件通常用于显示外部文件中的数据。`DrawingBrush` 允许你基于绘图及其几何图形构建画笔，以设置需要画笔的属性。最后，`DrawingVisual` 仅用于图形渲染的“视觉”层，完全由 C# 代码驱动。

尽管使用绘图比使用简单形状稍显复杂，但这种将图形组合与图形渲染解耦的方式，使得 `Drawing` 派生类型比 `Shape` 派生类型更加轻量，同时仍保留了关键服务。

## 使用几何图形构建 DrawingBrush

在本章前面部分，你使用一组几何图形填充了一个 `Path`，如下所示：

```xml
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

通过这种方式，你从 `Path` 获得了交互性，同时由于使用了几何图形，仍然相当轻量。然而，如果你希望渲染相同的输出，并且不需要任何（开箱即用的）交互性，你可以将相同的 `<GeometryGroup>` 放置在 `DrawingBrush` 中，如下所示：

```xml
<DrawingBrush>
  <DrawingBrush.Drawing>
    <GeometryDrawing>
      <GeometryDrawing.Geometry>
        <GeometryGroup>
          <EllipseGeometry Center = "75,70" RadiusX = "30" RadiusY = "30" />
          <RectangleGeometry Rect = "25,55 100 30" />
          <LineGeometry StartPoint="0,0" EndPoint="70,30" />
          <LineGeometry StartPoint="70,30" EndPoint="0,30" />
        </GeometryGroup>
      </GeometryDrawing.Geometry>
      <!-- 用于绘制边框的自定义画笔。 -->
      <GeometryDrawing.Pen>
        <Pen Brush="Blue" Thickness="3"/>
      </GeometryDrawing.Pen>
      <!-- 用于填充内部的自定义画刷。 -->
      <GeometryDrawing.Brush>
        <SolidColorBrush Color="Orange"/>
      </GeometryDrawing.Brush>
    </GeometryDrawing>
  </DrawingBrush.Drawing>
</DrawingBrush>
```

当你将一组几何图形放入 `DrawingBrush` 时，还需要建立用于绘制边界的 `Pen` 对象，因为你不再从 `Shape` 基类继承 `Stroke` 属性。在这里，你创建了一个 `<Pen>`，其设置与之前 `Path` 示例中的 `Stroke` 和 `StrokeThickness` 值相同。

此外，由于你不再从 `Shape` 继承 `Fill` 属性，你还需要使用属性元素语法来定义一个画刷对象，用于 `<DrawingGeometry>`，这里是一个纯橙色画刷，与之前的 `Path` 设置相同。

## 使用 DrawingBrush 进行绘制

现在你有了一个 `DrawingBrush`，你可以用它来设置任何需要画刷对象的属性值。例如，如果你在 Kaxaml 中编写此标记，你可以使用属性元素语法将你的绘图绘制到整个 `Page` 表面，如下所示：

```xml
<Page>
  <Page.Background>
    <DrawingBrush>
      <!-- 与上面相同的 DrawingBrush。 -->
    </DrawingBrush>
  </Page.Background>
</Page>
```

或者你可以使用这个 `<DrawingBrush>` 来设置其他兼容画刷的属性，例如 `Button` 的 `Background` 属性：

```xml
<Page>
  <Button Height="100" Width="100">
    <Button.Background>
      <DrawingBrush>
```



**<!-- 与上文相同的 DrawingBrush。 -->**

```
</DrawingBrush>
</Button.Background>
</Button>
</Page>
```

无论你使用自定义的 `<DrawingBrush>` 设置哪个与画笔兼容的属性，归根结底，你都是在渲染一个二维矢量图像，其开销远低于使用形状渲染的相同二维图像。

## 在 DrawingImage 中包含绘图类型

`DrawingImage` 类型允许你将绘图几何图形插入到 WPF 的 `<Image>` 控件中。请看以下示例：

```
<Image>
  <Image.Source>
    <DrawingImage>
      <DrawingImage.Drawing>
        <!--与上文的 GeometryDrawing 相同-->
      </DrawingImage.Drawing>
    </DrawingImage>
  </Image.Source>
</Image>
```

在此例中，你的 `<GeometryDrawing>` 被放置到了 `<DrawingImage>` 中，而不是 `<DrawingBrush>` 中。使用这个 `<DrawingImage>`，你可以设置 `Image` 控件的 `Source` 属性。

## 处理矢量图像

你可能也同意，对于图形设计师来说，使用 Visual Studio 提供的工具和技术来创建复杂的基于矢量的图像是相当具有挑战性的。图形设计师有自己的一套工具，可以生成令人惊叹的矢量图形。无论是 Visual Studio 还是其配套的 Expression Blend for Visual Studio，都不具备那种设计能力。在将矢量图像导入 WPF 应用程序之前，必须先将它们转换为 `Path` 表达式。此时，你可以使用 Visual Studio 针对生成的对象模型进行编程。

> **注意** 你可以在下载文件的第 27 章文件夹中找到所使用的图像（`LaserSign.svg`）以及导出的路径（`LaserSign.xaml`）数据。该图像最初来自维基百科，网址为 [`en.wikipedia.org/wiki/Hazard_symbol`](https://en.wikipedia.org/wiki/Hazard_symbol)。

### 将示例矢量图形文件转换为 XAML

在将复杂的图形数据（例如矢量图形）导入 WPF 应用程序之前，你需要将图形转换为路径数据。作为操作示例，从一个示例 `.svg` 图像文件开始，比如前面注释中提到的激光标志。然后下载并安装一个名为 Inkscape 的开源工具（位于 [www.inkscape.org](http://www.inkscape.org)）。使用 Inkscape，从章节下载文件中打开 `LaserSign.svg` 文件。系统可能会提示你升级格式。按图 27-12 所示进行选择。

***图 27-12.** 在 Inkscape 中将 SVG 文件升级到最新格式*

接下来的步骤起初看起来可能有点奇怪，但一旦你习惯了，就会发现这是将矢量图像转换为正确 XAML 的简单方法。当图像达到你想要的效果后，选择 **文件 ➤ 打印** 菜单选项。接着，选择 **Microsoft XPS Document Writer** 作为打印机目标，然后点击 **打印**。在下一个屏幕上，输入文件名并选择文件保存位置，然后点击 **保存**。现在你就得到了一个完整的 `*.xps`（或 `*.oxps`）文件。

> **注意** 根据系统配置的多种变量，生成的文件扩展名可能是 `.xps` 或 `.oxps`。无论哪种情况，操作过程都是一样的。

`*.xps` 和 `*.oxps` 格式实际上是 `.zip` 文件。将文件的扩展名重命名为 `.zip`，你就可以在文件资源管理器（或 7-Zip，或你喜欢的归档工具）中打开该文件。你会看到它包含图 27-13 所示的层次结构。

***图 27-13.** 打印的 XPS 文件的文件夹层次结构*

你需要的文件位于 `Pages` 目录（`Documents/1/Pages`）中，文件名为 `1.fpage`。用文本编辑器打开该文件，复制除 `<FixedPage>` 开始和结束标签之外的所有内容。然后可以将路径数据复制到 Kaxaml 中，并放置在主 `Window` 的 `Canvas` 内。你的图像就会显示在 XAML 窗口中。



■ **注意**：Inkscape 的最新版本提供了将文件保存为 Microsoft XAML 的选项。但遗憾的是，在撰写本文时，该格式与 WPF 并不兼容。

## 将图形数据导入 WPF 项目

接下来，创建一个名为 `InteractiveLaserSign` 的新 WPF 应用程序。将 `Window` 的 `Height` 调整为 600，`Width` 调整为 650，并将 `Grid` 替换为 `Canvas`。

```xml
<Window x:Class="InteractiveLaserSign.MainWindow"
        mc:Ignorable="d"
        Title="MainWindow" Height="600" Width="650">
    <Canvas>
    </Canvas>
</Window>
```

从 `1.fpage` 文件中复制整个 XAML 内容（不包括外层的 `FixedPage` 标签），并将其粘贴到 `Canvas` 控件中。在设计模式下查看 `Window`，你将看到该标志已呈现在你的应用程序中。

如果查看文档大纲，你会发现图像的每个部分都表示为 XAML 的 `Path` 元素。当你调整 `Window` 大小时，无论窗口变得多大，图像质量都保持不变。这是因为由 `Path` 元素表示的图像是通过绘图引擎和数学计算渲染的，而不是通过翻转像素实现的。

## 与标志交互

回顾一下，路由事件会进行隧道和冒泡，因此 `Canvas` 内部被点击的任何 `Path` 都可以由画布上的点击事件处理程序处理。将 `Canvas` 标记更新为以下内容：

```xml
<Canvas MouseLeftButtonDown="Canvas_MouseLeftButtonDown">
```

使用以下代码添加事件处理程序：

```csharp
private void Canvas_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
{
    if (e.OriginalSource is Path p)
    {
        p.Fill = new SolidColorBrush(Colors.Red);
    }
}
```

现在，运行你的应用程序。点击线条即可查看效果。

你现在已经了解了为复杂图形生成 `Path` 数据的过程，以及如何在代码中与图形数据进行交互。正如你可能认同的那样，专业图形设计师能够生成复杂的图形数据并将其导出为 XAML，这一能力极为强大。一旦生成了图形数据，开发人员就可以导入标记并针对对象模型进行编程。

## 使用视觉层渲染图形数据

使用 WPF 渲染图形数据的最后一种方式被称为*视觉层*。如前所述，你只能通过代码访问该层（它不兼容 XAML）。虽然你的绝大多数 WPF 应用程序使用形状、图形和几何体就能正常工作，但视觉层提供了渲染海量图形数据的最快可能方式。当你需要在大面积区域上渲染单个图像时，这个底层图形层也很有用。例如，如果你需要用一张简单的静态图像填充窗口背景，视觉层就是最快的方式。当你需要根据用户输入或其他因素快速切换窗口背景时，它也同样有用。

我不会花太多时间深入探讨 WPF 编程这一方面的细节，但让我们构建一个小示例程序来说明基础知识。

### Visual 基类及其派生子类

抽象的 `System.Windows.Media.Visual` 类类型提供了渲染图形所需的最小服务集（渲染、命中测试、变换），但它不支持额外的非视觉服务，这可能导致代码膨胀（输入事件、布局服务、样式和数据绑定）。`Visual` 类是一个抽象基类。你需要使用其中一个派生类型来执行实际的渲染操作。WPF 提供了几个子类，包括 `DrawingVisual`、`Viewport3DVisual` 和 `ContainerVisual`。

在本示例中，你将只关注 `DrawingVisual`，这是一个轻量级的绘图类，用于渲染形状、图像或文本。

### 初步了解 DrawingVisual 类的使用

要使用 `DrawingVisual` 将数据渲染到表面上，你需要执行以下基本步骤：

1.  从 `DrawingVisual` 类获取一个 `DrawingContext` 对象。
2.  使用 `DrawingContext` 渲染图形数据。



这两个步骤代表了将数据渲染到界面所需的最低限度操作。然而，如果你希望渲染的图形数据能够响应命中测试计算（这对添加用户交互功能至关重要），你还需要执行以下额外步骤：

1. 更新渲染目标容器所维护的逻辑树和可视化树。
2. 重写 `FrameworkElement` 类中的两个虚方法，使容器能够获取你创建的可视化数据。

稍后你将详细研究最后这两个步骤。首先，为了演示如何使用 `DrawingVisual` 类渲染 2D 数据，请创建一个名为 `RenderingWithVisuals` 的新 WPF 应用程序。你的第一个目标是使用 `DrawingVisual` 动态地为 WPF 的 `Image` 控件分配数据。首先，更新窗口的 XAML 以处理 `Loaded` 事件，如下所示：

```xml
<Window x:Class="RenderingWithVisuals.MainWindow"
        <!--为简洁起见省略了部分内容 -->
        Title="Fun With Visual Layer" Height="450" Width="800"
        Loaded="MainWindow_Loaded">
```

接下来，将 `Grid` 替换为 `StackPanel`，并在 `StackPanel` 中添加一个 `Image`，如下所示：

```xml
<StackPanel Background="AliceBlue" Name="myStackPanel">
    <Image Name="myImage" Height="80"/>
</StackPanel>
```

你的 `<Image>` 控件目前还没有 `Source` 值，因为这将在运行时确定。`Loaded` 事件将使用 `DrawingBrush` 对象来构建内存中的图形数据。请确保 `MainWindow.cs` 文件顶部包含以下命名空间：

```csharp
using System;
using System.Windows;
using System.Windows.Media;
using System.Windows.Media.Imaging;
```

以下是 `Loaded` 事件处理程序的实现：

```csharp
private void MainWindow_Loaded(
    object sender, RoutedEventArgs e)
{
    const int TextFontSize = 30;

    // 创建一个 System.Windows.Media.FormattedText 对象。
    FormattedText text = new FormattedText(
        "Hello Visual Layer!",
        new System.Globalization.CultureInfo("en-us"),
        FlowDirection.LeftToRight,
        new Typeface(this.FontFamily, FontStyles.Italic,
            FontWeights.DemiBold, FontStretches.UltraExpanded),
        TextFontSize,
        Brushes.Green,
        null,
        VisualTreeHelper.GetDpi(this).PixelsPerDip);

    // 创建一个 DrawingVisual，并获取 DrawingContext。
    DrawingVisual drawingVisual = new DrawingVisual();
    using(DrawingContext drawingContext =
        drawingVisual.RenderOpen())
    {
        // 现在，调用 DrawingContext 的任何方法来渲染数据。
        drawingContext.DrawRoundedRectangle(
            Brushes.Yellow, new Pen(Brushes.Black, 5),
            new Rect(5, 5, 450, 100), 20, 20);
        drawingContext.DrawText(text, new Point(20, 20));
    }

    // 使用 DrawingVisual 中的数据动态创建位图。
    RenderTargetBitmap bmp = new RenderTargetBitmap(
        500, 100, 100, 90, PixelFormats.Pbgra32);
    bmp.Render(drawingVisual);

    // 设置 Image 控件的 Source 属性！
    myImage.Source = bmp;
}
```

这段代码引入了许多新的 WPF 类，我将在此简要说明。该方法首先创建一个新的 `FormattedText` 对象，它代表你正在构建的内存图像中的文本部分。如你所见，构造函数允许你指定许多属性，例如字体大小、字体系列、前景色以及文本本身。

接下来，你通过调用 `DrawingVisual` 实例上的 `RenderOpen()` 方法来获取必要的 `DrawingContext` 对象。在这里，你首先将一个带颜色的圆角矩形渲染到 `DrawingVisual` 中，然后渲染格式化的文本。在这两种情况下，你都是使用硬编码值将图形数据放入 `DrawingVisual` 中，这对于生产环境来说不一定是个好主意，但对于这个简单的测试来说已经足够了。

最后几条语句将 `DrawingVisual` 映射到一个 `RenderTargetBitmap` 对象，该对象是 `System.Windows.Media.Imaging` 命名空间的成员。这个类会接收一个可视化对象并将其转换为内存中的位图图像。在此之后，你设置 `Image` 控件的 `Source` 属性，果然，你将在图 27-14. 中看到输出结果。



***图 27-14.** 使用视觉层渲染内存中的位图*

## 第 27 章 ■ WPF 图形渲染服务

■ **注意** `System.Windows.Media.Imaging` 命名空间包含许多额外的编码类，可让你将内存中的 `RenderTargetBitmap` 对象以多种格式保存到物理文件中。请查阅 `JpegBitmapEncoder` 类（及其同类）以获取更多信息。

### 将视觉数据渲染到自定义布局管理器

虽然使用 `DrawingVisual` 在 WPF 控件的背景上绘制很有趣，但更常见的做法是构建一个自定义布局管理器（如 `Grid`、`StackPanel`、`Canvas` 等），在内部使用视觉层来渲染其内容。创建了这样的自定义布局管理器后，你可以将其嵌入到普通的 `Window`（或 `Page`、`UserControl`）中，让 UI 的一部分使用高度优化的渲染代理，而宿主 `Window` 的非关键部分则使用形状和绘图来处理剩余的图形数据。

如果你不需要专用布局管理器提供的额外功能，可以选择直接扩展 `FrameworkElement`，它本身就具备包含视觉项的必要基础结构。为了说明如何实现，请在项目中插入一个名为 `CustomVisualFrameworkElement` 的新类。让此类继承自 `FrameworkElement`，并导入 `System`、`System.Windows`、`System.Windows.Input`、`System.Windows.Media` 和 `System.Windows.Media.Imaging` 命名空间。

此类将维护一个 `VisualCollection` 类型的成员变量，其中包含两个固定的 `DrawingVisual` 对象（当然，你也可以通过鼠标操作向此集合添加新成员，但本示例将保持简单）。用以下新功能更新你的类：

```csharp
public class CustomVisualFrameworkElement : FrameworkElement
{
    // 我们正在构建的所有视觉对象的集合。
    VisualCollection theVisuals;

    public CustomVisualFrameworkElement()
    {
        // 用几个 DrawingVisual 对象填充 VisualCollection。
        // 构造函数参数表示视觉对象的所有者。
        theVisuals = new VisualCollection(this)
        {AddRect(),AddCircle()};
    }

    private Visual AddCircle()
    {
        DrawingVisual drawingVisual = new DrawingVisual();
        // 获取 DrawingContext 以创建新的绘图内容。
        using DrawingContext drawingContext =
            drawingVisual.RenderOpen()
        // 创建一个圆形并在 DrawingContext 中绘制它。
        drawingContext.DrawEllipse(Brushes.DarkBlue, null,
            new Point(70, 90), 40, 50);
        return drawingVisual;
    }

    private Visual AddRect()
    {
        DrawingVisual drawingVisual = new DrawingVisual();
        using DrawingContext drawingContext =
            drawingVisual.RenderOpen()
        Rect rect =
            new Rect(new Point(160, 100), new Size(320, 80));
        drawingContext.DrawRectangle(Brushes.Tomato, null, rect);
        return drawingVisual;
    }
}
```

现在，在你能在 `Window` 中使用这个自定义的 `FrameworkElement` 之前，必须重写之前提到的两个关键虚方法，WPF 在渲染过程中会在内部调用这两个方法。`GetVisualChild()` 方法从子元素集合中返回指定索引处的子元素。只读属性 `VisualChildrenCount` 返回此视觉集合中视觉子元素的数量。这两个方法都很容易实现，因为你可以将实际工作委托给 `VisualCollection` 成员变量。

```csharp
protected override int VisualChildrenCount
    => theVisuals.Count;

protected override Visual GetVisualChild(int index)
{
    // 值必须大于零，因此进行合理性检查。
    if (index < 0 || index >= theVisuals.Count)
    {
        throw new ArgumentOutOfRangeException();
    }
    return theVisuals[index];
}
```

现在你已拥有足够的功能来测试自定义类。更新 `Window` 的 XAML 描述，将一个 `CustomVisualFrameworkElement` 对象添加到现有的 `StackPanel` 中。这样做需要你添加一个映射到 .NET 命名空间的自定义 XML 命名空间。

```xml
<Window x:Class="RenderingWithVisuals.MainWindow"
```



**Title="视觉层趣味示例" Height="350" Width="525"**

`Loaded="Window_Loaded"` `WindowStartupLocation="CenterScreen"`

```
<StackPanel Background="AliceBlue" Name="myStackPanel">
    <Image Name="myImage" Height="80"/>
    <local:CustomVisualFrameworkElement/>
</StackPanel>
```

![](img/index-1269_1.png)

## 第 27 章 ■ WPF 图形渲染服务

运行程序后，您将看到如图 27-15 所示的结果。

***图 27-15.** 使用视觉层将数据渲染到自定义 FrameworkElement*

### 响应命中测试操作

由于 `DrawingVisual` 不具备 `UIElement` 或 `FrameworkElement` 的任何基础设施，您需要以编程方式添加计算命中测试操作的能力。幸运的是，由于*逻辑树*和*可视化树*的概念，这在视觉层中实现起来相当容易。事实证明，当您编写一段 XAML 时，本质上是在构建一个元素的逻辑树。然而，每个逻辑树背后都有一个更丰富的描述，称为*可视化树*，其中包含更低级别的渲染指令。

第 28 章将更详细地探讨这些树，但目前只需理解：在您将这些数据结构注册自定义视觉元素之前，将无法执行命中测试操作。

幸运的是，`VisualCollection` 容器会为您处理这些（这也解释了为什么需要将自定义 `FrameworkElement` 的引用作为构造函数参数传入）。

首先，更新 `CustomVisualFrameworkElement` 类，在类构造函数中使用标准 C# 语法处理 `MouseDown` 事件，如下所示：

```
this.MouseDown += CustomVisualFrameworkElement_MouseDown;
```

该处理程序的实现将调用 `VisualTreeHelper.HitTest()` 方法，以检查鼠标是否位于某个渲染视觉元素的边界内。为此，您需要向 `HitTest()` 方法传递一个 `HitTestResultCallback` 委托作为参数，该委托将执行计算。如果点击了某个视觉元素，您将在该视觉元素的倾斜渲染和原始渲染之间切换。将以下方法添加到 `CustomVisualFrameworkElement` 类中：

```
void CustomVisualFrameworkElement_MouseDown(object sender, MouseButtonEventArgs e)
{
    // 确定用户点击的位置。
    Point pt = e.GetPosition((UIElement)sender);

    // 通过委托调用辅助函数，检查是否点击了某个视觉元素。
    VisualTreeHelper.HitTest(this, null,
        new HitTestResultCallback(myCallback), new PointHitTestParameters(pt));
}
```

```
public HitTestResultBehavior myCallback(HitTestResult result)
{
    // 如果点击了视觉元素，则在倾斜渲染和正常渲染之间切换。
    if (result.VisualHit.GetType() == typeof(DrawingVisual))
    {
        if (((DrawingVisual)result.VisualHit).Transform == null)
        {
            ((DrawingVisual)result.VisualHit).Transform = new SkewTransform(7, 7);
        }
        else
        {
            ((DrawingVisual)result.VisualHit).Transform = null;
        }
    }

    // 告诉 HitTest() 停止深入可视化树。
    return HitTestResultBehavior.Stop;
}
```

现在，再次运行程序。您应该能够点击任意一个渲染的视觉元素，并看到变换效果！虽然这只是一个使用 WPF 视觉层的简单示例，但请记住，您使用的画笔、变换、笔和布局管理器与处理 XAML 时相同。因此，您已经对使用这些派生自 `Visual` 的类有了相当多的了解。

至此，我们对 Windows Presentation Foundation 图形渲染服务的探讨就告一段落了。虽然您学习了许多有趣的主题，但实际上您只触及了 WPF 图形能力的冰山一角。我将把深入探索形状、绘图、画笔、变换和视觉元素（当然，在后续的 WPF 章节中您还会看到这些主题的更多细节）的任务交给您。

#### 总结



