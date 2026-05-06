# StartCap 与 EndCap 值

**结果**

- `ArrowAnchor`
- `DiamondAnchor`
- `Flat`
- `Round`
- `RoundAnchor`
- `Square`
- `SquareAnchor`
- `Triangle`

要创建带端帽的线条，需要使用 `LineCap` 值，如下例所示：

```
p.StartCap = LineCap.DiamondAnchor;
p.EndCap = LineCap.DiamondAnchor;
```

![图 25](img/index-66_1.png)

可以看到，所有锚点线帽（`ArrowAnchor`、`DiamondAnchor`、`RoundAnchor` 和 `SquareAnchor`）都具有非常独特的外观，它们会在线条末端添加一个装饰性锚点。其他线帽则只是以某种方式“修剪”线条末端。所有这些值都属于 `LineCap` 枚举，该枚举位于 `System.Drawing.Drawing2D` 命名空间中。

如果你正在为某种特定风格的面相对象分析创建图表程序，你可能需要不同于默认提供的端帽。你可以通过实例化 `CustomLineCap` 类并设置 `Pen` 类的 `CustomStartCap` 和 `CustomEndCap` 属性来创建自定义线帽。要创建自定义线帽，你需要先创建一个包含所需线帽路径的 `GraphicsPath` 对象，然后使用该 `GraphicsPath` 对象实例化 `CustomLineCap` 类（这将在第 6 章中介绍）。你可以设置各种选项，例如缩放比例、线帽内线条的连接方式等。对于大多数自定义控件来说，构建自定义线帽并非必需，因此我们不会深入探讨这个主题，但了解这一点很有用：如果你的应用程序需要，你可以制作自己的线帽。

#### 连接线

假设你正在构建一个允许用户绘制代表电线导管的应用程序。一条导管线路由直线和弯头组成。你的 GDI+ 代码需要绘制多条在交汇处连接的直线。

每当执行涉及渲染连接线的单个操作时，你都可以设置线条的连接样式。为此，你需要使用 `System.Drawing.Drawing2D` 命名空间中 `LineJoin` 枚举的值，该枚举有四个值：`Miter`（默认值）、`Bevel`、`MiterClipped` 和 `Round`。`MiterClipped` 在编写自定义控件时并不常用，我们在本章的示例中一直使用 `Miter`（默认值）。因此，这里我们仅简要演示另外两个。

以下代码将 `Pen` 对象的 `LineJoin` 属性设置为 `LineJoin.Bevel`，然后使用它绘制一个矩形：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.SmoothingMode = SmoothingMode.AntiAlias;
    g.FillRectangle(Brushes.White, this.ClientRectangle);
    Pen p = new Pen(Color.Black, 10);
    p.LineJoin = LineJoin.Bevel;
    e.Graphics.DrawRectangle(p, 20, 20, 60, 60);
    p.Dispose();
}
```

不出所料，生成的矩形具有斜角，如下所示：

![图 26](img/index-67_1.png)

或者，你也可以将 `LineJoin` 属性设置为 `LineJoin.Round`：

```
Pen p = new Pen(Color.Black, 10);
p.LineJoin = LineJoin.Round;
e.Graphics.DrawRectangle(p, 20, 20, 60, 60);
p.Dispose();
```

那么矩形将具有圆角，如下所示：

再次强调，你可以看到，当笔触宽度相对较大时（但也不能大到无法辨认所绘制的形状！），此功能会产生更好的效果。这些图像是使用 10 像素宽的笔触绘制的。

#### 预定义画笔

在第 2 章中，你了解到 `Color` 结构提供了 141 种预定义颜色。为了方便起见，GDI+ 提供了一组预定义的 141 种彩色画笔。这些画笔的宽度均为 1 像素，并且 `Color` 结构中定义的每种颜色都有一个预构建的画笔。

要访问这些画笔，请使用 `Pens` 类，如下所示：

```
private void Form1_Paint (object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);
    g.DrawRectangle(Pens.MistyRose, 20, 20, 40, 40);
}
```



这段代码片段的结果是一个边缘宽度为 1 像素、略带粉红色的矩形。

通常来说，如果你的图形允许使用 `Pens` 类中的画笔，那么你应该这样做。因为它们已经构建好并可直接使用，能带来一些性能优势。我们将在本章末尾简要回顾性能这个话题。

请注意，当你使用 `Pens` 类创建 `Pen` 对象时，你并没有显式创建画笔，因此尝试调用生成的 `Pen` 对象的 `Dispose` 方法是错误的。如果你像下面的代码片段那样尝试这样做，就会引发异常。

```
Pen blackPen = Pens.Black;

g.DrawRectangle(blackPen, 20, 20, 40, 40);

blackPen.Dispose(); // 会生成一个异常
```

一般来说，要遵循的规则是：如果你创建了它，那么就由你来释放它。如果你没有创建它，那就别管它。附录 C 讨论了实现 `IDisposable` 接口的类的动态特性。

![Image 27](img/index-68_1.png)

## 使用 Brush 对象进行填充

在 GDI+ 中，你使用画刷来用颜色、图案和图像填充形状。GDI+ 的 `Brush` 类本身是一个抽象类，因此你不能直接实例化它。相反，GDI+ API 提供了表 3-2 中所示的五个类，它们扩展了 `Brush` 类并提供了具体的实现。

**表 3-2.** *GDI+ 画刷*

| 类 | 描述 |
| --- | --- |
| `SolidBrush` | 用纯色填充形状 |
| `TextureBrush` | 用基于光栅的图像（BMP、JPG 等）填充形状 |
| `LinearGradientBrush` | 用颜色渐变填充形状，该渐变在指定方向上、在两个指定的（平行）边界线之间，从一种颜色均匀地变化到另一种颜色 |
| `PathGradientBrush` | 用渐变填充形状，该渐变从路径定义的形状边界向形状中心移动时均匀变化 |
| `HatchBrush` | 用各种图案填充形状 |

在本节中，我们将更详细地了解这些画刷的一些特性。从其中最简单的 `SolidBrush` 开始似乎是合理的。

#### SolidBrush 类

以下代码创建了一个纯色画刷，然后使用它来填充一个矩形：

```
SolidBrush b = new SolidBrush(Color.Crimson);

g.FillRectangle(b, 20, 20, 40, 40);

b.Dispose();
```

这会渲染一个内部填充为深红色的矩形，如图 3-9 所示。

`SolidBrush` 只有一个构造函数，实例化后，无法设置任何选项。

**图 3-9.** *一个填充的矩形*

#### TextureBrush 类

`TextureBrush` 对象用基于光栅的图像填充形状。它使用来自图像文件（如 `.bmp`、`.jpg` 或 `.png` 文件）的图像。你可以通过使用 `Bitmap` 类（它是 `Image` 类的子类）从文件中获取这样的图像（我们将在第 5 章详细讨论 `Image` 类）。为此，请使用如下代码：

```
Bitmap bmp;

bmp = new Bitmap("alphabet.gif");
```

![Image 28](img/index-69_1.png)

![Image 29](img/index-69_2.png)

为了演示涉及 `TextureBrush` 类的几个简单示例，我们需要一个合适的图像——一个具有明显边界，并且在水平或垂直翻转（或镜像）时看起来明显不同的图像。因此，在这些示例中，我们将使用图像 `alphabet.gif`：

> **注意** 图像文件 `alphabet.gif` 作为本书示例代码的一部分包含在内，可从 `www.apress.com` 的下载部分获取。要使示例正常工作，你必须将图像文件放在与可执行文件相同的目录中。如果你在启用调试信息的情况下进行编译，那么 Visual Studio .NET 会将可执行文件放在项目目录的 `/bin/debug` 子目录中，因此你必须将图像放在那里。

作为第一个示例，让我们绘制一个简单的矩形，并使用此图案进行填充：

```
private void Form1_Paint(object sender,

System.Windows.Forms.PaintEventArgs e)

{

Graphics g = e.Graphics;

Bitmap bmp = new Bitmap("alphabet.gif");
```



```csharp
TextureBrush tb = new TextureBrush(bmp);
g.FillRectangle(tb, 20, 20, 200, 70);
bmp.Dispose();
tb.Dispose();
```

此处，我们首先将基于光栅的图像的名称和位置作为参数传递给 `Bitmap` 类构造函数，并在 `TextureBrush` 对象的构造函数中指定生成的 `Bitmap` 对象。最终得到一个 `TextureBrush` 对象，它会根据图像文件中的图案，使用平铺效果来填充形状。

一旦拥有了 `TextureBrush` 对象，就可以用它来创建一些填充形状。在本例中，我们绘制了一个填充矩形，如图 3-10 所示。

**图 3-10.** *使用 TextureBrush 填充的矩形*

![Image 30](img/index-70_1.png)

第 3 章 ■ 画笔和画刷

**51**

请注意，此处绘制的矩形左上角像素坐标为 (20, 20)。看到只有部分 `alphabet.gif` 图像位于矩形的左上角，你可能会有点惊讶。这是因为 `TextureBrush` 对象将图像用作图块，在绘图表面上排列图块（图像）的副本，从而填充矩形。当然，它需要一个平铺图案的起始点，除非你另行指定，否则它会从像素 (0, 0) 开始平铺图案。

基于此，矩形的左上角恰好落在一个图块的中间，因此你只能在该角看到图像的一部分。

**提示** `TextureBrush` 从像素 (0, 0) 开始平铺的行为是默认设置。你可以通过在 `TextureBrush` 对象上设置变换来覆盖此默认行为。有关变换的详细信息，请参阅第 8 章。

##### 重叠形状

`TextureBrush` 创建填充的方式允许你使用同一个画刷绘制大量形状，如果这些绘图操作重叠，构成绘图操作的位图将对齐。为了了解其工作原理，让我们在前一个示例中添加更多重叠形状。修改 `Paint` 事件以绘制另一个重叠矩形，如下所示：

```csharp
Graphics g = e.Graphics;
Bitmap bmp = new Bitmap("alphabet.gif");
TextureBrush tb = new TextureBrush(bmp);
g.FillRectangle(tb, 20, 20, 200, 70);
g.FillRectangle(tb, 45, 45, 70, 150);
bmp.Dispose();
tb.Dispose();
```

图 3-11 显示了重叠形状的外观。

**图 3-11.** *使用 TextureBrush 进行多重填充*

##### 从图像中选择作为图块

你可能有一个大型位图，但只想将其一部分用于画刷。`TextureBrush` 构造函数被重载，允许你选择图像的一部分，当 `TextureBrush` 进行填充时，这部分将用作图块。为了演示这一点，让我们调整前面的示例，使用重载的构造函数，如下所示：

![Image 31](img/index-71_1.png)

**52**

第 3 章 ■ 画笔和画刷

```csharp
Graphics g = e.Graphics;
Bitmap bmp = new Bitmap("alphabet.gif");
TextureBrush tb = new TextureBrush(bmp, new Rectangle(0, 0, 25, 25));
g.FillRectangle(tb, 20, 20, 200, 70);
g.FillRectangle(tb, 45, 45, 70, 150);
bmp.Dispose();
tb.Dispose();
```

如图 3-12 所示，此示例仅使用从 `alphabet.gif` 左上角截取的 25 像素正方形来平铺这两个矩形。

**图 3-12.** *使用图像中的选定区域*

##### 不同的平铺效果

你已经看到了 `TextureBrush` 实现的基本平铺效果。你可以使用 `TextureBrush` 对象的 `WrapMode` 属性来改变其使用图块的方式。GDI+ 再次提供了一个枚举 `WrapMode`，其值可以与 `TextureBrush.WrapMode` 属性结合使用，以产生不同的平铺效果，你将在以下示例中看到。

`WrapMode` 枚举是 `System.Drawing.Drawing2D` 命名空间的一部分，它包含五个值：`Tile`、`Clamp`、`TileFlipX`、`TileFlipY` 和 `TileFlipXY`。我们将通过依次使用它们来填充整个客户矩形，对它们进行简要比较。

首先，让我们看看将 `WrapMode` 属性设置为 `WrapMode.Tile` 的效果。这是默认设置，它会在整个绘图表面上平铺位图。

```csharp
private void Form1_Paint(object sender,
```


```csharp
System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    Bitmap bmp = new Bitmap("alphabet.gif");
    TextureBrush tb = new TextureBrush(bmp);
    tb.WrapMode = WrapMode.Tile;
    g.FillRectangle(tb, this.ClientRectangle);
    bmp.Dispose();
    tb.Dispose();
}
```

如图 3-13 所示，这里没有太多新内容值得注意，唯一的区别是我们填充的是*客户区矩形*，而不是填充一个指定了角点像素的较小矩形。

![Image 32](img/index-72_1.png)
![Image 33](img/index-72_2.png)
![Image 34](img/index-72_3.png)

**图 3-13.** *使用 WrapMode.Tile*

如果将 `WrapMode` 属性设置为 `WrapMode.Clamp`，纹理画笔将完全不会平铺形状。相反，它会将位图固定到绘图表面的原点。

```csharp
tb.WrapMode = WrapMode.Clamp;
g.FillRectangle(tb, this.ClientRectangle);
```

图 3-14 显示了结果。

**图 3-14.** *使用 WrapMode.Clamp*

如果使用固定画笔填充一个比画笔本身更大的矩形，则矩形中超出图像范围的任何部分都不会被绘制。

如果将 `WrapMode` 属性设置为 `WrapMode.TileFlipX`，纹理画笔会在绘图表面上平铺位图，并每隔一个水平位图进行水平翻转。

```csharp
tb.WrapMode = WrapMode.TileFlipX;
g.FillRectangle(tb, this.ClientRectangle);
```

你可以在图 3-15 中看到这种效果。

**图 3-15.** *使用 WrapMode.TileFlipX*

当将 `WrapMode` 属性设置为 `WrapMode.TileFlipY` 时，会产生类似的效果。

```csharp
tb.WrapMode = WrapMode.TileFlipY;
g.FillRectangle(tb, this.ClientRectangle);
```

如图 3-16 所示，这次纹理画笔会每隔一个*垂直*位图进行*垂直*翻转。

![Image 35](img/index-73_1.png)
![Image 36](img/index-73_2.png)

**图 3-16.** *使用 WrapMode.TileFlipY*

最后，将 `WrapMode` 属性设置为 `WrapMode.TileFlipXY` 的效果是前两种效果的结合，即在垂直和水平两个方向上都翻转位图。

```csharp
tb.WrapMode = WrapMode.TileFlipXY;
g.FillRectangle(tb, this.ClientRectangle);
```

图 3-17 显示了结果。

**图 3-17.** *使用 WrapMode.TileFlipXY*

##### 使用 TextureBrush 的图像属性规范

在我们继续学习其他 Brush 类之前，值得一提的是，GDI+ 允许你通过使用 `ImageAttributes` 类指定某些图像属性来影响图像的绘制方式。我们将在第 5 章更详细地探讨这些技术，但我现在提及它是因为 `TextureBrush` 可以利用这些技术。

GDI+ 允许你在创建 `TextureBrush` 对象时，将一个 `ImageAttributes` 对象传递给 `TextureBrush` 构造函数。`ImageAttributes` 对象可以包含影响画笔绘制图像方式的属性值。为了演示这一点，这里有一个快速示例，它使用 `ImageAttributes` 对象来操控绘制在屏幕上的 `alphabet.gif` 版本：

```csharp
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Bitmap bmp = new Bitmap("alphabet.gif");
    Graphics g = e.Graphics;

    // 使用颜色矩阵更改图像的颜色属性
    float[][] matrixItems = {
        new float[] {0.2f, 0, 0, 0, 0},
        new float[] {0, 0.8f, 0, 0, 0},
        new float[] {0, 0, 1, 0, 0},
        new float[] {0, 0, 0, 1, 0},
        new float[] {0, 0, 0, 0, 1}};
    ColorMatrix colorMatrix = new ColorMatrix(matrixItems);

    // 创建一个 ImageAttributes 对象并设置其颜色矩阵
    ImageAttributes imageAtt = new ImageAttributes();
    imageAtt.SetColorMatrix(
        colorMatrix,
        ColorMatrixFlag.Default,
        ColorAdjustType.Bitmap);

    // 使用 alphabet.gif 图像创建一个 TextureBrush 对象，
    // 并通过 ImageAttributes 对象中的属性进行调整
    TextureBrush tb = new TextureBrush(
        bmp,
        new Rectangle(0, 0, bmp.Width, bmp.Height),
        imageAtt);

    tb.WrapMode = WrapMode.Tile;
    g.FillRectangle(tb, this.ClientRectangle);

    bmp.Dispose();
    tb.Dispose();
}
```


所有这一切的效果是，`TextureBrush`基于图像`alphabet.gif`填充客户矩形，但其背景色为蓝色而非白色。不幸的是，在灰度图中颜色效果不佳，但图 3-18 能让你大致了解预期效果。此示例使用了属于`System.Drawing.Imaging`命名空间的对象和枚举。你将在第 5 章中了解更多关于颜色矩阵和`ImageAttributes`对象的内容。

**图 3-18.** *使用`ImageAttributes`的`TextureBrush`* **平铺与抗锯齿**

纹理画笔的行为也遵循第 2 章讨论的坐标系和抗锯齿规则。你可能还记得，GDI+的坐标系模型是这样的：坐标指向穿过像素中心水平或垂直运行的网格线。在像素一半的位置绘制图像意味着什么？如果开启了抗锯齿，并且你创建了一个纹理画笔，然后在整数坐标上绘制它，画笔位图的边缘将被抗锯齿处理。然而，只有边缘会被抗锯齿处理。位图的内部部分不受抗锯齿选项的影响。

话虽如此，使用抗锯齿绘制图像充其量是一种可疑的行为，你几乎永远不希望这样做。GDI+允许你尝试，但结果很可能不是你想要的。在绘制图像时，明确避免抗锯齿处理要好得多。

![Image 38](img/index-75_1.png)

**56**

第 3 章 ■ 画笔与画刷

**`LinearGradientBrush`类**

`LinearGradientBrush`对象使用线性*颜色渐变*填充形状。简单来说，颜色渐变是指在沿着一条趋向于指定角度的直线路径移动时，两种指定颜色之间的逐渐颜色变化。我们稍后将通过几个示例来演示这一点。

实际上，`LinearGradientBrush`类封装了双色渐变和多色渐变，你将在本节中看到。对于简单的*双色线性渐变*画笔，你可以通过一对点或一个矩形加一个角度来描述渐变线。`LinearGradientBrush`构造函数被重载以接受这些不同的可能性，你将在此处看到它们。

由两点描述的渐变

首先，让我们通过提供两个点（起点和终点）和两种颜色（起始色和结束色）来实例化一个`LinearGradientBrush`对象：
```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    LinearGradientBrush lgb = new LinearGradientBrush(
        new Point(0, 0),
        new Point(50, 10),
        Color.White,
        Color.Black);
    g.FillRectangle(lgb, this.ClientRectangle);
    lgb.Dispose();
}
```
图 3-19 显示了运行此应用程序时看到的内容。让我们考虑一下这是如何工作的。首先，注意指定的两个点描述了渐变线。这里，它从像素`(0, 0)`开始，到点`(50, 10)`结束。当然，你在图中*看不到*渐变线，但可以想象它。其次，注意在渐变线的起点（客户矩形的左上角），画笔绘制了起始色白色。在线条的终点，画笔绘制了结束色黑色。在两者之间，当你沿着这条假想线观察时，颜色从白色逐渐变为黑色。

**图 3-19.** *使用两个点通过`LinearGradientBrush`描述渐变*

![Image 39](img/index-76_1.png)

![Image 40](img/index-76_2.png)

第 3 章 ■ 画笔与画刷

**57**

最后，注意这种模式在两个方向上重复——不是水平和垂直，而是在平行和垂直于渐变线方向的方向上。效果是产生垂直于渐变线的条纹。

由矩形描述的渐变

定义渐变的另一种方法是指定一个矩形和一个以度为单位的角度。这是一个示例：
```
LinearGradientBrush lgb = new LinearGradientBrush(
    new Rectangle(0, 0, 50, 50),
    Color.White,
    Color.Black,
    75f);
g.FillRectangle(lgb, this.ClientRectangle);
lgb.Dispose();
```
图 3-20 显示了此示例产生的渐变。在这种情况下，第一种颜色用于矩形的左上角，第二种颜色用于矩形的右下角。在两者之间，颜色根据第四个参数指定的渐变变化，该参数表示渐变线与水平方向所成的角度。

**图 3-20.** *使用矩形通过`LinearGradientBrush`描述渐变* 注意，渐变线由第四个参数中的角度指定，*而不是*由矩形两个对角的位置指定！还要注意，指定的角度表示渐变线与水平方向所成的角度，单位为度。如果你指定角度为零，渐变线将是水平的，条纹看起来将是垂直的，如图 3-21 所示。

**图 3-21.** *角度为零的`LinearGradientBrush`* 多色渐变及其他`LinearGradientBrush`选项

在本节开头，我提到`LinearGradientBrush`对象可以创建双色和多色渐变。*多色渐变*就像一系列首尾相连的双色过渡，这些过渡在渐变线上的某些点处经过某些指定的颜色。你通过按顺序指定颜色并指示每种颜色在渐变线上出现的位置来描述这个序列。例如，你可以定义一个多色渐变来创建“铬合金”外观，就像你在闪亮的浴室水龙头上看到的效果。

如果你想尝试多色渐变填充，请查看`LinearGradientBrush`类的`SetInterpolationColors`方法。它需要一个渐变中的颜色数组、一个表示位置的数字数组，以及一个表示序列中设置颜色总数的整数计数。

在使用渐变画笔时，你可以设置其他选项。例如，你可以控制一种颜色如何过渡到另一种颜色。你还可以启用和禁用伽马校正。

这是一个复杂的主题，但其本质是你在两种颜色之间定义一个渐变，并且通过伽马校正，渐变在沿渐变线的所有点处具有相等的亮度外观。

这些效果相当高级，我在此不详细讨论。随着处理能力的提高以及用户对流畅、花哨外观期望的增加，你可以在构建自定义控件时很好地利用渐变。但请记住，这些效果可能被过度使用。通常，你应该遵循 Windows 用户界面的规范。Windows XP 外观包含一些渐变效果的良好示例，这些效果实现得巧妙而雅致。

**`PathGradientBrush`类**

`PathGradientBrush`对象也提供了一种用颜色渐变填充形状的画笔。在这种情况下，你指定一个路径和两种颜色。产生的颜色渐变从指定路径上的所有点开始，并在被认为是形状中心的点结束。这种渐变让我想起小学时给地图上色，我们会用比国家中心更深的颜色给国家轮廓上色。你稍后将看到一个示例。

为了有效使用`PathGradientBrush`类，你需要将其与`GraphicsPath`类结合使用。因此，在尝试`PathGradientBrush`示例之前，让我们快速了解一下`GraphicsPath`类，该类将在第 6 章中详细讨论。

你使用`GraphicsPath`类来描述由多个线段组成的形状。



我们称一个`GraphicsPath`对象是*闭合*的，如果该路径的终点与其起点相同；否则，我们称该`GraphicsPath`对象是*开放*的。你可以通过将最后一个点连接到第一个点，将一个开放的`GraphicsPath`对象转换为闭合的。你可以通过调用该对象的`CloseFigure`方法来显式地执行此操作。当你构建一个`GraphicsPath`对象时，首先构造它，然后向其中添加线段。你可以向路径中添加不同类型的线段。以下示例创建了一个`GraphicsPath`对象，添加了三条线段以创建一个开放路径，然后闭合该路径，最后用画笔绘制该路径。

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    GraphicsPath gp = new GraphicsPath();
    gp.AddLine(10, 10, 110, 15);
    gp.AddLine(110, 15, 100, 96);
    gp.AddLine(100, 96, 15, 110);
    gp.CloseFigure();
    g.FillRectangle(Brushes.White, this.ClientRectangle);
    g.DrawPath(Pens.Black, gp);
    gp.Dispose();
}
```

结果如图 3-22 所示。

**Figure 3-22.** *用`GraphicsPath`绘制的线条*

> **注意** 在`GraphicsPath`示例中，第二个`AddLine`方法调用——`gp.AddLine(110, 15, 100, 96);`——在技术上并非必要。如果你添加了两个不相连的线段，`GraphicsPath`类会自动添加一个线段来连接它们。在示例中，为了清晰起见，我展示了如何显式地添加所有线段，除了最后一个，它是由`CloseFigure`调用添加的。

就`GraphicsPath`类而言，这并非全部内容，但足以让你对`PathGradientBrush`类进行有意义的了解，如下例所示：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    GraphicsPath gp = new GraphicsPath();
    gp.AddLine(10, 10, 110, 15);
    gp.AddLine(110, 15, 100, 96);
    gp.AddLine(100, 96, 15, 110);
    gp.CloseFigure();
    g.FillRectangle(Brushes.White, this.ClientRectangle);
    g.SmoothingMode = SmoothingMode.AntiAlias;
    PathGradientBrush pgb = new PathGradientBrush(gp);
    pgb.CenterColor = Color.White;
    pgb.SurroundColors = new Color[]
    {
        Color.Blue
    };
    g.FillPath(pgb, gp);
    g.DrawPath(Pens.Black, gp);
    pgb.Dispose();
    gp.Dispose();
}
```

在这个例子中，我们将`GraphicsPath`对象传递给`PathGradientBrush`类的构造函数。然后我们需要设置`PathGradientBrush.CenterColor`属性。这里，我们将其设置为白色（使用`Color`类）。下一条语句很有趣：`pgb.SurroundColors = new Color[] { Color.Blue };`。我们为`SurroundColors`属性传递了一个颜色数组。在这种情况下，我们创建了一个只包含一种颜色的数组，因此当你运行应用程序时，`PathGradientBrush`在路径边缘绘制蓝色，并向中心过渡为白色。此代码绘制出的形状如图 3-23 所示。

**Figure 3-23.** *一个`PathGradientBrush`*

为了看到前面代码片段中颜色数组的全部效果，让我们修改示例，将`SurroundColors`属性设置为一个包含多种颜色的数组，如下所示：`pgb.SurroundColors = new Color[] { Color.Blue, Color.Red, Color.Green, Color.Yellow };`。你需要亲自尝试一下才能体会到效果，因为它在灰度图中显示得不太好。你会看到一个形状类似于图 3-23 所示的图形，其中心为白色，但图形边缘的颜色会变化。四个角（从左上角开始，顺时针方向）分别是蓝色、红色、绿色和黄色。

> **警告** 你不能将`SurroundColors`属性设置为一个包含的颜色数量超过`GraphicsPath`对象中线段数量的数组。如果这样做，将会引发异常。

### `HatchBrush`类



#### HatchBrush 类

`HatchBrush` 类提供了一种画笔，可以用多种图案填充形状。当打印到仅支持黑白打印的打印机时，阴影画笔尤其有用。例如，如果你正在绘制柱状图或地图，并用不同颜色填充相邻区域，但打印机只能打印灰度，那么相邻区域可能难以区分。此时，你可以改用阴影画笔，用一个区域填充交叉阴影线，另一个区域填充对角线，以此类推，这样它们就很容易区分了。

阴影画笔的图案始终是双色图案，基于 16x16 像素的重复单元。这是 .NET Framework 中阴影画笔功能的一个限制。你可以通过 `HatchStyle` 枚举来设置阴影样式，该枚举属于 `System.Drawing.Drawing2D` 命名空间。

以下代码将 `HatchStyle` 设置为 `Cross` 图案，然后填充窗口的客户区：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    HatchBrush hb = new HatchBrush(
        HatchStyle.Cross,
        Color.White,
        Color.Black);
    g.FillRectangle(hb, this.ClientRectangle);
    hb.Dispose();
}
```

运行时，该示例的效果如图 3-24 所示。

**图 3-24.** *使用 HatchStyle.Cross 的 HatchBrush*

创建阴影画笔时可以设置三个选项：前景色、背景色和阴影样式。共有 56 种不同的阴影样式——此处无法一一演示！

有关更多信息，请参阅 .NET Framework 文档中的 `System.Drawing.Drawing2D.HatchStyle` 枚举。

#### 预定义画笔

GDI+ 包含一个 `Brushes` 类，它（类似于前面讨论的 `Pens` 类）提供了一组预定义的 `SolidBrush` 对象。共有 141 种预定义画笔——每种预定义颜色对应一个。实际上，本章中你已经多次使用这个类来用白色填充窗口的客户区背景，就像这样：`g.FillRectangle(Brushes.White, this.ClientRectangle);`

![Image 44](img/index-81_1.png)

每次从 `Brushes` 类请求画笔时，你并没有*显式地*创建画笔，因此不应在其上调用 `Dispose` 方法。框架设计者的意图似乎是，框架在应用程序终止之前不会释放从 `Brushes` 类获取的纯色画笔。这些画笔通常在应用程序中频繁使用，且资源开销极小，因此尽可能消除创建/销毁的循环能提供更好的性能。

### 从画笔创建钢笔

既然我们已经讨论了钢笔和画笔的关键特性与区别，接下来让我们看看在使用很宽的钢笔绘制线条时，如何应用画笔类型的效果。例如，假设你有一张水的图像，并且希望创建这样的效果：无论你在哪里画线，都能让水的图像透出来。显然，如果你的线条只有 1 像素宽，这不会很有趣。相反，使用更宽的钢笔，你可以像用画笔填充钢笔描绘的标记一样工作，从而获得仅用画笔才能实现的效果。

在下面的示例中，我们将创建一个阴影画笔，然后从该画笔创建一支钢笔，再用这支钢笔绘制一个矩形。我们将用阴影画笔创建此效果，但同样可以轻松地用图像创建的画笔或任何其他类型的画笔来实现。我们将钢笔的宽度设为 8 像素，这足够宽，以确保我们能看清钢笔绘制时阴影画笔的图案：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);
    HatchBrush hb = new HatchBrush(
        HatchStyle.WideUpwardDiagonal,
        Color.White,
        Color.Black);
    Pen hp = new Pen(hb, 8);
    g.DrawRectangle(hp, 15, 15, 70, 70);
    hb.Dispose();
    hp.Dispose();
}
```

为了在此处创建 `Pen` 对象，我们使用了本章开头附近介绍的一个重载的 `Pen` 构造函数。该构造函数需要两个参数：第一个参数是一个 `Brush` 对象，第二个（可选）参数是一个指定钢笔宽度的整数。

运行时，该示例的效果如图 3-25 所示。

**图 3-25.** *使用画笔的钢笔*

### 关于性能的说明

大多数专业程序员在图形绘制领域都接触过钢笔和画笔。某些工具包，例如 GDI（GDI+ 的前身），提供了将钢笔的*绘制*形状任务和画笔的*填充*形状任务合并为单个操作的方法。

然而，正如你所见，在 GDI+ 中这些操作是完全分离的。如果你想绘制轮廓并填充其内部，你需要分两步独立操作。

这是一件非常好的事情。它使得绘制代码更清晰、更直接。它实际上并没有以任何方式限制你。它只是意味着，如果你想同时绘制形状的轮廓并填充该形状，你必须对库进行两次调用。

作为开发者，这种绘制和填充任务的分离可能会让你担心对性能的潜在影响，特别是如果你绘制的每个形状都需要两次调用 Windows API。事实证明，将额外调用封送到 Windows API 的开销是微不足道的，尤其是当你将其与更改钢笔和画笔等操作进行比较时。对 .NET Framework 的实验显示了类似的性能特征——与使用钢笔的绘制操作相比，更改钢笔的开销更大。

如果绘制和填充任务的分离能让你减少更改钢笔和画笔的频率，那么最终结果将是巨大的性能提升。此外，如果你组织代码，使得在切换到另一种颜色之前先绘制完所有给定颜色的线条，你的代码执行速度会快得多。填充区域或绘制文本也是如此。

#### 性能分析与代码优化的一课

当我需要在一个网格控件的某些绘制代码中显著提升性能时，我的第一个方法是实现一些复杂精妙的算法和数据结构。这些方法在绘制时消除了一些工作，我希望它们能带来期望的性能提升。这些优化有所帮助，但远未达到我想要的幅度。

沮丧之余，我花了一些时间分析底层工具包中各种操作的性能。就在那时，我意识到了问题所在：从一种钢笔或画笔切换到另一种的过程非常缓慢。于是，我对代码做了一个非常简单的修改：我安排代码先绘制网格中所有具有白色背景和黑色文本的单元格（这是最常见的情况），然后再绘制所有使用不同字体、颜色等的异常情况。我立即获得了近一个数量级的性能提升！

除了这个关于在 GDI+ 中更改钢笔和画笔的具体教训之外，我从这次经历中还得到了一个更广泛的教训：在分析和优化大量使用任何底层工具包（不仅仅是图形工具包）的代码时，要对工具包中各种方法的性能特征保持怀疑态度。

### 总结

本章涵盖了 GDI+ 中钢笔和画笔基本概念背后的关键细节。

在 GDI+ 中，你通常使用 `Pen` 对象来绘制形状。你已经看到，你可以指定钢笔绘制时的颜色，并且可以选择指示钢笔的宽度。你还看到，`Pens` 类提供了 141 种预定义颜色的钢笔，所有钢笔的宽度均为 1 像素。



