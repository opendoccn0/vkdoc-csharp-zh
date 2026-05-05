```markdown
![](img/cover.jpeg)

**GDI+ 编程**  
**使用 C# 和 VB .NET**

尼克·西蒙兹

版权所有 © 2002 尼克·西蒙兹

保留所有权利。未经版权所有者及出版商事先书面许可，不得以任何形式或任何方式（包括电子、机械、影印、录制或其他信息存储检索系统）复制或传播本作品的任何部分。

ISBN（平装）：1-59059-035-X

在美国印刷并装订 12345678910

本书中可能出现商标名称。我们并非在每次出现商标名称时都使用商标符号，而仅以编辑方式使用这些名称，以利于商标所有者，并无意侵犯商标权。

技术审校：阿德里亚诺·巴廖尼

编辑总监：丹·艾普尔曼、彼得·布莱克本、加里·康奈尔、贾森·吉尔摩、凯伦·沃特森、约翰·祖科夫斯基

执行编辑：黄慧怡

项目经理与开发编辑：特蕾西·布朗·柯林斯  
文字编辑：妮可·勒克莱尔

制作编辑与校对：卡里·布鲁克斯  
排版：苏珊·格利纳特·史蒂文斯

美术与封面设计：库尔特·克拉梅斯

索引编制：瓦莱丽·佩里

生产经理：汤姆·德博尔斯基

市场营销经理：斯蒂芬妮·罗德里格斯

在美国，本书由 Springer-Verlag New York, Inc. 发行，地址：175 Fifth Avenue, New York, NY 10010；在美国以外，由 Springer-Verlag GmbH & Co. KG 发行，地址：Tiergartenstr. 17, 69112 Heidelberg, Germany。

在美国，电话 1-800-SPRINGER，电子邮件 orders@springer-ny.com，或访问 http://www.springer-ny.com。

在美国以外，传真 +49 6221 345229，电子邮件 orders@springer.de，或访问 http://www.springer.de。

有关翻译的信息，请直接联系 Apress：2560 9th Street, Suite 219, Berkeley, CA 94710。电话 510-549-5930，传真：510-549-5939，电子邮件 info@apress.com，或访问 http://www.apress.com。

本书中的信息按“原样”提供，不作任何保证。尽管在编写本作品时已采取一切预防措施，但作者和 Apress 均不对任何个人或实体因本书中包含的信息直接或间接引起或声称引起的任何损失或损害承担任何责任。

本书的源代码可在 http://www.apress.com 的下载区获取。

## 第 5 章

### 高级图形

*多洛雷斯轻盈地掠过她生活的水面，就像一块扁平的石头永远在平静的水面上跳跃，偶尔激起现实的涟漪，却始终对其浑然不觉，直到最终失去动力，沉入水底，并且由于童年时过量摄入氟化物，她永远躺在生活的水底，如阑尾般无用，又像无类固醇健身中心里五百磅重的杠铃般孤独。*

——琳达·弗农，加利福尼亚州纽瓦克（1990 年获奖者）

**你好，欢迎**来到第 5 章。

在第 4 章中，我带你了解了 `System.Drawing` 命名空间的大部分内容。该命名空间主要致力于 `Graphics` 类及其成员。本章将更深入地探讨笔和画笔的一些较为深奥的方面。同时，它也会更深入地讲解绘图本身。

在本章中，你将接触到一些更复杂的矢量图形绘制概念，例如：

- 矩阵变换
- 颜色混合
- 渐变
- 绘制并填充由 `Graphics` 路径构成的形状

虽然本章中的一些类来自 `System.Drawing` 命名空间，但本章大部分内容将专注于 `System.Drawing.Drawing2D` 命名空间。

**更多关于笔、线和画笔的内容**

第 4 章包含了不少关于笔和画笔的信息。然而，`Pen` 的一些成员有点过于基础，所以我决定将它们留到本章。我指的是以下 `Pen` 成员：

![Image 1](img/index-4_1.png)

- `Pen.LineJoin`
- `Pen.CustomEndCap`
- `Pen.CustomStartCap`

除了这些 `Pen` 成员，还有另外两个相关类：

- `CustomLineCap`
- `AdjustableArrowCap`

你可能已经猜到，这些方法、属性和类与笔在绘制线条或其他形状时的外观有关。让我们从 `LineJoin` 方法开始。

在 C# 或 VB 中启动一个新项目。将窗体大小设为 400×400。进入代码区，输入 `OnPaint` 方法的骨架。现在 `OnPaint` 方法应该已经深深印在你的脑海里了。毫无疑问，它是任何图形程序中最重要的方法。输入如清单 5-1 所示的代码。

**注意**

*请确保在你本章的所有代码中包含以下命名空间：`System.Drawing` 和 `System.Drawing.Drawing2D`。*

清单 5-1a. VB 中的不同 LineJoin 方法

```vbnet
Protected Overrides Sub OnPaint(ByVal e As PaintEventArgs)
    Dim G As Graphics = e.Graphics
    Dim PtsA As Point() = {New Point(10, 10), _
                           New Point(150, 150), _
                           New Point(400, 10)}
    Dim PtsB As Point() = {New Point(10, 40), _
                           New Point(150, 180), _
                           New Point(400, 40)}
    Dim PtsC As Point() = {New Point(10, 70), _
                           New Point(150, 210), _
                           New Point(400, 70)}
    Dim PtsD As Point() = {New Point(10, 100), _
                           New Point(150, 240), _
                           New Point(400, 100)}
    Dim P As Pen = New Pen(Color.Blue, 10)
    G.SmoothingMode = SmoothingMode.AntiAlias
    P.LineJoin = LineJoin.Bevel
    G.DrawLines(P, PtsA)
    P.LineJoin = LineJoin.Miter
    G.DrawLines(P, PtsB)
    P.LineJoin = LineJoin.MiterClipped
    G.DrawLines(P, PtsC)
    P.LineJoin = LineJoin.Round
    G.DrawLines(P, PtsD)
End Sub
```

清单 5-1b. C# 中的不同 LineJoin 方法

```csharp
protected override void OnPaint(PaintEventArgs e)
{
    Graphics G = e.Graphics;
    Point[] PtsA = { new Point(10, 10),
                     new Point(150, 150),
                     new Point(400, 10) };
    Point[] PtsB = { new Point(10, 40),
                     new Point(150, 180),
                     new Point(400, 40) };
    Point[] PtsC = { new Point(10, 70),
                     new Point(150, 210),
                     new Point(400, 70) };
    Point[] PtsD = { new Point(10, 100),
                     new Point(150, 240),
                     new Point(400, 100) };
    Pen P = new Pen(Color.Blue, 10);
    G.SmoothingMode = SmoothingMode.AntiAlias;
    P.LineJoin = LineJoin.Bevel;
    G.DrawLines(P, PtsA);
    P.LineJoin = LineJoin.Miter;
    G.DrawLines(P, PtsB);
    P.LineJoin = LineJoin.MiterClipped;
    G.DrawLines(P, PtsC);
    P.LineJoin = LineJoin.Round;
    G.DrawLines(P, PtsD);
}
```

![Image 2](img/index-6_1.png)
```

## 第 5 章

在这里，你将创建一组描述线段的点。然后将平滑模式设置为 `AntiAlias`，以便看到直线。接下来，你将根据 `LineJoin` 枚举绘制连接的线条。

`LineJoin` 枚举共有四种：

- `Bevel`：使用斜接面连接两条线，接合处外侧呈斜面。
- `Miter`：使用斜角接头连接两条线，该接头平分两条线的夹角。
- `MiterClipped`：如果斜接长度超过 `MiterLimit`，则使用斜角接头连接两条线；如果斜接长度在 `MiterLimit` 范围内，则使用斜面连接。
- `Round`：以平滑的圆角连接两条线。

运行代码清单 5-1 的结果如图 5-1 所示。

图 5-1. 不同拐角连接两条线的结果

回到第 4 章，我讨论了几种可以应用于线条的起点和终点线帽。这些线帽比普通的直边方头有趣得多。接下来，你将定义自己的起点和终点线帽。

你可以使用 `CustomLineCap` 类定义自定义线帽。该类有四个重载构造函数和五个属性。构造函数的参数如下：

### 高级图形

- `GraphicsPath` 定义填充。`GraphicsPath` 定义轮廓。
- `GraphicsPath` 定义填充。`GraphicsPath` 定义轮廓。`LineCap` 定义自定义线帽的基底。
- `GraphicsPath` 定义填充。`GraphicsPath` 定义轮廓。`LineCap` 定义自定义线帽的基底。`Inset` 定义线条与线帽之间的距离。

`CustomLineCap` 类的属性基本上由构造函数的各个参数构成。它们如下：

- `BaseCap`：该线帽所基于的 `LineCap` 枚举。
- `BaseInset`：线条末端与线帽之间的距离。
- `StrokeJoin`：决定线帽内部线条如何连接的 `LineJoin` 枚举。
- `WidthScale`：线帽相对于钢笔宽度的缩放因子。

代码清单 5-2 展示了如何创建自定义线帽的示例。新建一个项目，并在 `OnPaint` 方法中完成所有工作。

代码清单 5-2a. C# 中的 CustomLineCap 示例

```csharp
protected override void OnPaint ( PaintEventArgs e )
{
    Graphics G = e.Graphics;
    Pen P = new Pen(Color.Blue, 1 );
    Point[] Pts = { new Point( 10, 10 ),
        new Point( 15, 10 ),
        new Point( 20, 15 ),
        new Point( 20, 20 ),
        new Point( 15, 25 ),
        new Point( 10, 25 ),
        new Point( 5, 20 ),
        new Point( 5, 15 ),
        new Point( 10, 10 )};
    GraphicsPath Path = new GraphicsPath();
    Path.AddLines (Pts);
    G.SmoothingMode=SmoothingMode.AntiAlias;
    CustomLineCap Lc = new CustomLineCap( null, Path );
    Lc.BaseInset=0;
    Lc.WidthScale=1;
    Lc.StrokeJoin=LineJoin.Miter;
    P.CustomEndCap = Lc;
    P.CustomStartCap=Lc;
    G.DrawLine ( P, 50, 150, 200, 150 );
    G.DrawLine ( P, 150, 50, 150, 200 );
    Lc.Dispose();
    Path.Dispose();
    P.Dispose();
}
```

代码清单 5-2b. VB 中的 CustomLineCap 示例

```vbnet
Protected Overrides Sub OnPaint(ByVal e As PaintEventArgs)
    Dim G As Graphics = e.Graphics
    Dim P As Pen = New Pen(Color.Blue, 1)
    Dim Pts() As Point = {New Point(10, 10), _
        New Point(15, 10), _
        New Point(20, 15), _
        New Point(20, 20), _
        New Point(15, 25), _
        New Point(10, 25), _
        New Point(5, 20), _
        New Point(5, 15), _
        New Point(10, 10)}
    Dim Path As GraphicsPath = New GraphicsPath()
    Path.AddLines(Pts)
    G.SmoothingMode = SmoothingMode.AntiAlias
    Dim Lc As CustomLineCap = New CustomLineCap(Nothing, Path)
    Lc.BaseInset = 0
    Lc.WidthScale = 1
    Lc.StrokeJoin = LineJoin.Miter
    P.CustomEndCap = Lc
    P.CustomStartCap = Lc
    G.DrawLine(P, 50, 150, 200, 150)
    G.DrawLine(P, 150, 50, 150, 200)
    Lc.Dispose()
    Path.Dispose()
    P.Dispose()
End Sub
```

### 使用阴影画笔

到目前为止，你已经使用了 `SolidBrush` 和 `TextureBrush`。`SolidBrush` 是整个画笔笔触宽度为单一纯色的画笔。`TextureBrush` 的填充由提供的位图构成。`HatchBrush` 则由重复的图案构成。表 5-1 显示了 `HatchBrush` 可用的图案。该表包含 `HatchStyle` 枚举的成员。

表 5-1. HatchBrush 图案

| 样式 | 描述 |
|------|------|
| `BackwardDiagonal` | 从右上向左下对角线的图案。 |
| `Cross` | 指定交叉的水平线和垂直线。 |
| `DarkDownwardDiagonal` | 指定从顶部点向右下倾斜的对角线，线条间距比 `ForwardDiagonal` 近 50%，宽度为其两倍。该阴影图案不进行抗锯齿处理。 |
| `DarkHorizontal` | 指定水平线，线条间距比 `Horizontal` 近 50%，宽度为 `HatchStyleHorizontal` 的两倍。 |
| `DarkUpwardDiagonal` | 指定从顶部点向左下倾斜的对角线，线条间距比 `BackwardDiagonal` 近 50%，宽度为其两倍，但线条不进行抗锯齿处理。 |
| `DarkVertical` | 指定垂直线，线条间距比 `Vertical` 近 50%，宽度为其两倍。 |
| `DashedDownwardDiagonal` | 指定从顶部点向右下倾斜的虚线对角线。 |

## 第 5 章

### 高级图形

**表 5-1. HatchBrush 图案**

**样式** | **说明**
--- | ---
`DashedHorizontal` | 指定水平虚线。
`DashedUpwardDiagonal` | 指定从顶部点向左下倾斜的虚线对角线。
`DashedVertical` | 指定垂直虚线。
`DiagonalBrick` | 指定具有从顶部点向左下倾斜的层叠砖块外观的阴影图案。
`DiagonalCross` | 指定正向对角线和反向对角线交叉。线条经过抗锯齿处理。
`Divot` | 指定具有草皮（凹坑）外观的阴影图案。
`DottedDiamond` | 指定正向对角线和反向对角线，每条线均由交叉的点组成。
`DottedGrid` | 指定水平线和垂直线，每条线均由交叉的点组成。
`ForwardDiagonal` | 从左上到右下的对角线图案。
`Horizontal` | 水平线图案。
`HorizontalBrick` | 指定具有水平层叠砖块外观的阴影图案。
`LargeCheckerBoard` | 指定具有棋盘外观的阴影图案，方格大小为 `SmallCheckerBoard` 的两倍。
`LargeConfetti` | 指定具有五彩纸屑外观的阴影图案，纸屑块比 `SmallConfetti` 更大。
`LargeGrid` | 指定阴影样式 `Cross`。
`LightDownwardDiagonal` | 指定从左上到右下、间距比 `ForwardDiagonal` 更密的浅色对角线（原文此处无描述，保留空白）。
`LightHorizontal` | 指定水平线，间距比 `Horizontal` 紧密 50%。
`LightUpwardDiagonal` | 指定从顶部点向左下倾斜的对角线，间距比 `BackwardDiagonal` 紧密 50%，但不进行抗锯齿处理。
`LightVertical` | 指定垂直线，间距比 `Vertical` 紧密 50%。
`Max` | 指定阴影样式 `SolidDiamond`。
`Min` | 指定阴影样式。
`NarrowHorizontal` | 指定水平线，间距比 `Horizontal` 紧密 75%（或比 `LightHorizontal` 紧密 25%）。
`NarrowVertical` | 指定垂直线，间距比 `Vertical` 紧密 75%（或比 `LightVertical` 紧密 25%）。
`OutlinedDiamond` | 指定正向对角线和反向对角线交叉，但不进行抗锯齿处理。
`Percent05` | 指定 5% 阴影。前景色与背景色的比例为 5:100。
`Percent10` | 指定 10% 阴影。前景色与背景色的比例为 10:100。
`Percent20` | 指定 20% 阴影。前景色与背景色的比例为 20:100。
`Percent25` | 指定 25% 阴影。前景色与背景色的比例为 25:100。
`Percent30` | 指定 30% 阴影。前景色与背景色的比例为 30:100。
`Percent40` | 指定 40% 阴影。前景色与背景色的比例为 40:100。
`Percent50` | 指定 50% 阴影。前景色与背景色的比例为 50:100。
`Percent60` | 指定 60% 阴影。前景色与背景色的比例为 60:100。
`Percent70` | 指定 70% 阴影。前景色与背景色的比例为 70:100。
`Percent75` | 指定 75% 阴影。前景色与背景色的比例为 75:100。
`Percent80` | 指定 80% 阴影。前景色与背景色的比例为 80:100。
`Percent90` | 指定 90% 阴影。前景色与背景色的比例为 90:100。
`Plaid` | 指定具有格子呢材料外观的阴影图案。
`Shingle` | 指定具有从顶部点向右下倾斜的层叠木瓦外观的阴影图案。
`SmallCheckerBoard` | 指定具有棋盘外观的阴影图案。
`SmallConfetti` | 指定具有五彩纸屑外观的阴影图案。
`SmallGrid` | 指定交叉的水平线和垂直线，间距比阴影样式 `Cross` 紧密 50%。
`SolidDiamond` | 指定具有斜向棋盘外观的阴影图案。
`Sphere` | 指定具有相邻球体外观的阴影图案。
`Trellis` | 指定具有格架外观的阴影图案。
`Vertical` | 垂直线图案。
`Wave` | 指定由波浪号（~）组成的水平线。
`Weave` | 指定具有编织材料外观的阴影图案。
`WideDownwardDiagonal` | 指定从左上向右下倾斜的对角线，间距与阴影样式 `ForwardDiagonal` 相同，宽度为其三倍，但不进行抗锯齿处理。
`WideUpwardDiagonal` | 指定从顶部点向左下倾斜的对角线，间距与阴影样式 `BackwardDiagonal` 相同，宽度为其三倍，但不进行抗锯齿处理。
`ZigZag` | 指定由锯齿线组成的水平线。

*清单 5-3* 展示了一个使用 `HatchBrush` 在屏幕上绘图的 `OnPaint` 方法。

*清单 5-3a. C# 中的 HatchBrush*

```csharp
protected override void OnPaint ( PaintEventArgs e )
{
    HatchBrush h = new HatchBrush(HatchStyle.BackwardDiagonal, Color.Black,
        Color.Cyan);
    Pen P = new Pen(h, 20);
    e.Graphics.Clear(Color.AliceBlue);
    e.Graphics.SmoothingMode = SmoothingMode.AntiAlias; 
    e.Graphics.DrawLine(P, 80, 90, 80, 200 );
    e.Graphics.FillEllipse(h, 50, 50, 50, 30 );
    P.Dispose();
    h.Dispose();
}
```

*清单 5-3b. VB 中的 HatchBrush*

```vbnet
Protected Overrides Sub OnPaint(ByVal e As PaintEventArgs)
    Dim h As HatchBrush = New HatchBrush(HatchStyle.BackwardDiagonal, _
        Color.Black, _
        Color.Cyan)
    Dim P As Pen = New Pen(h, 20)
    e.Graphics.Clear(Color.AliceBlue)
    e.Graphics.SmoothingMode = SmoothingMode.AntiAlias
    e.Graphics.DrawLine(P, 80, 90, 80, 200)
    e.Graphics.FillEllipse(h, 50, 50, 50, 30)
    P.Dispose()
    h.Dispose()
End Sub
```

该程序的运行结果如图 5-2 所示。

![Image 3](img/index-14_1.png)

## 第 5 章

*图 5-2. HatchBrush 示例*

不难看出这种画笔具有广泛的可能性。还有另外两种与颜色混合相关的画笔，我认为它们是最酷的画笔。我将在下一节中详细解释它们。

### 颜色混合

在 GDI+中，基本上有两种混合类型：混合与阿尔法混合。

*阿尔法混合*是创建具有透明度属性的`Pen`、`Brush`或`Image`的过程。*混合*则是以从色谱一端开始到另一端结束的颜色绘制线条或填充形状的过程。

阿尔法混合的一个例子是：先在屏幕上创建一个图像，然后在图像上方绘制一个形状，但依然能让底层的图像透显出来。你可能会在某个建筑程序中这样做，该程序会在基础图纸上逐层叠加细节。

混合的一个例子是：绘制一个从蓝色开始到红色结束的填充椭圆。这种效果用在何处？可以用于热成像程序，该程序将物体中心显示为红色，边缘渐变为蓝色。

035c05.fm Page 177 Sunday, May 19, 2002 4:54 PM

### 高级图形

### 阿尔法混合

可以创建一种画笔，使其颜色与背景颜色混合。

`Pen`或`Image`也是如此。在有效使用此功能之前，你需要熟悉以下术语和概念：

- 阿尔法因子
- 合成模式
- 伽马校正

*阿尔法因子*决定颜色的透明度。这是一个 8 位值，范围从 0 到 255。0 表示完全透明，255 表示完全不透明。在本书到目前为止，你使用过的所有颜色的阿尔法因子都是 255，它们都是实色。

*合成模式*与阿尔法因子略有不同。它关乎图像以透明方式混合的方式，而非单一颜色。

`Graphics`类有一个名为`Graphics.CompositingMode`的枚举。该枚举包含两个值：

- `CompositingMode.SourceCopy`：定义源图像完全覆盖背景颜色。
- `CompositingMode.SourceOver`：定义源图像根据阿尔法混合因子与背景图像混合。

合成模式通常与阿尔法因子结合使用。合成模式用作开关，用于开启或关闭源图像的透明度。

.NET 的 MSDN 帮助将*伽马校正*定义为描述成像流程中一个或多个阶段的亮度传递函数形状。

*什么？！* 白话来说，伽马校正指的是图像的亮度。有效值范围大约从 0.1 到 5.0，但通常取值在 1.0 到 2.2 之间。

值为 1.0 表示“标准”。伽马值越低，图像越亮。

现在你了解了一些术语，来看个例子如何？这个例子不会像之前那样简单。它包含了.NET 程序的以下几个方面：

- 带有委托绑定到事件的几个控件
- 类本身的局部变量

177

![图像 4](img/index-16_1.png)

035c05.fm Page 178 Sunday, May 19, 2002 4:54 PM

## 第 5 章

- 构成控件的初始化代码
- 类局部对象的释放
- 用于处理局部对象释放的`Try`-`Finally`块

在 C#或 VB 中打开一个新的 Windows Forms 项目。我将其命名为`Blend`。

在窗体上放置两个水平滚动条。一个称为`AlphaScroll`，另一个称为`GammaScroll`。现在不要担心它们的位置，因为稍后会编写代码来正确放置这些滚动条。

将滚动条放置在屏幕上后，双击每一个，以便让代码向导为你生成滚动委托。你可以更改委托的名称，甚至将两者合并为一个，但暂且接受向导为你生成的代码。

此示例包含从磁盘读取图像的代码。我选择了彩色条带阴影图像，因为它在放大时仍然能显示多种不同的颜色而不模糊。我将此图像放在 D:盘的根目录下，以便于访问。你可以在.NET 附带的示例中找到此图像。

清单 5-4 显示了此示例所需的代码。我不会包含“Windows 窗体设计器生成的代码”部分。请确保包含`System.Drawing`、`System.Drawing.Drawing2D`和`System.Drawing.Imaging`命名空间。

**注**

*当然，完全可以在不添加命名空间引用的情况下编写本书所有示例的代码。但是，你需要对每个方法和类进行完全限定，这会导致代码过于冗长且令人困惑。*

*清单 5-4a. C#中的阿尔法混合、合成和伽马校正示例*

```csharp
using System;
using System.Drawing;
using System.Drawing.Imaging;
using System.Drawing.Drawing2D;
using System.Collections;
using System.ComponentModel;
using System.Windows.Forms;
using System.Data;

namespace Blend_c
{
    public class Form1 : System.Windows.Forms.Form
    {
        private System.Windows.Forms.HScrollBar AlphaScroll;

        /// <summary>
        /// 必需的设计器变量。
        /// </summary>
        private System.ComponentModel.Container components = null;
        private int AlphaFactor = 255;
        private float GammaFactor = 1.0f;
        private Rectangle R = new Rectangle(40, 20, 100, 100);
        private Image I = Image.FromFile("d:\\Colorbars.jpg");
        private int ImWidth;
        private int ImHeight;
        private System.Windows.Forms.HScrollBar GammaScroll;
        private ImageAttributes Ia = new ImageAttributes();

        public Form1()
        {
            //
            // 必需，以支持 Windows 窗体设计器
            //
            InitializeComponent();
            AlphaScroll.Minimum = 20;
            AlphaScroll.Maximum = 245;
            AlphaScroll.SmallChange = 5;
            AlphaScroll.LargeChange = 5;
            AlphaScroll.Left = R.Left;
            AlphaScroll.Width = R.Width;
            AlphaScroll.Top = R.Bottom;

            GammaScroll.Minimum = 1;
            GammaScroll.Maximum = 50;
            GammaScroll.SmallChange = 1;
            GammaScroll.LargeChange = 5;
            GammaScroll.Left = R.Left;
            GammaScroll.Top = R.Top - GammaScroll.Height;
            GammaScroll.Width = R.Width;

            ImWidth = I.Width;
            ImHeight = I.Height;
```

## 第 5 章

```csharp
AlphaScroll.Value = (AlphaScroll.Maximum - AlphaScroll.Minimum) / 2;
GammaScroll.Value = (GammaScroll.Maximum - GammaScroll.Minimum) / 2;
AlphaFactor = AlphaScroll.Value;

GammaFactor = (float)GammaScroll.Value / 10;
}

protected override void Dispose(bool disposing)
{
    if (disposing)
    {
        if (components != null)
        {
            components.Dispose();
        }
        if (I != null)
            I.Dispose();
        if (Ia != null)
            Ia.Dispose();
    }
    base.Dispose(disposing);
}

/// <summary>
/// The main entry point for the application.
/// </summary>
[STAThread]
static void Main()
{
    Application.Run(new Form1());
}

private void Form1_Load(object sender, System.EventArgs e)
{
}

protected override void OnPaint(PaintEventArgs e)
{
    AlphaBlend(e.Graphics);
    base.OnPaint(e);
}

private void AlphaBlend(Graphics G)
{
    // AlphaFactor is variable depeneding upon scroll bars
    Pen P = new Pen(Color.FromArgb(AlphaFactor, 200, 0, 100), 20);
    Bitmap bmp = new Bitmap(120, 120);
    Graphics G2 = Graphics.FromImage(bmp);
    Brush B = new SolidBrush(Color.FromArgb(AlphaFactor, 50, 200, 50));
    try
    {
        // Set the brightness while rendering image
        Ia.SetGamma(GammaFactor);
        G.DrawImage(I, R, 0, 0, ImWidth, ImHeight, GraphicsUnit.Pixel, Ia);
        // Draw transparent line on top of image
        G.DrawLine(P, 10, 100, 200, 100);
        // Draw inside the image contained in memory
        G2.FillEllipse(B, 0, 0, 75, 75);
        G.DrawImage(I, new Rectangle(140, 140, 120, 120));
        G.CompositingQuality = CompositingQuality.GammaCorrected;
        G.CompositingMode = CompositingMode.SourceOver;
        G.DrawImage(bmp, new Rectangle(150, 150, 150, 150));
    }
    finally
    {
        if (bmp != null)
            bmp.Dispose();
        if (G2 != null)
            G2.Dispose();
        if (B != null)
            B.Dispose();
        if (P != null)
            P.Dispose();
    }
}

private void AlphaScroll_Scroll(object sender, System.Windows.Forms.ScrollEventArgs e)
{
    AlphaFactor = AlphaScroll.Value;
    this.Refresh();
}

private void GammaScroll_Scroll(object sender, System.Windows.Forms.ScrollEventArgs e)
{
    GammaFactor = (float)GammaScroll.Value / 10;
    this.Refresh();
}
}
}
```

高级图形

```csharp
private void GammaScroll_Scroll(object sender, System.Windows.Forms.ScrollEventArgs e)
{
    GammaFactor = (float)GammaScroll.Value / 10;
    this.Refresh();
}
}
}
```

清单 5-4b. VB 中的 Alpha 混合、合成与伽马校正示例

```vbnet
Option Strict On

Imports System.Drawing
Imports System.Drawing.Drawing2D
Imports System.Drawing.Imaging

Public Class Form1
    Inherits System.Windows.Forms.Form

    Private AlphaFactor As Int32 = 255
    Private GammaFactor As Single = 1.0F
    Private R As Rectangle = New Rectangle(40, 20, 100, 100)
    Private I As Image = Image.FromFile("d:\\Colorbars.jpg")
    Private ImWidth As Int32
    Private ImHeight As Int32
    Private Ia As ImageAttributes = New ImageAttributes()

#Region " Windows Form Designer generated code "

    Public Sub New()
        MyBase.New()
        'This call is required by the Windows Form Designer.
        InitializeComponent()

        AlphaScroll.Minimum = 20
        AlphaScroll.Maximum = 245
        AlphaScroll.SmallChange = 5
        AlphaScroll.LargeChange = 5
        AlphaScroll.Left = R.Left
        AlphaScroll.Width = R.Width
        AlphaScroll.Top = R.Bottom

        GammaScroll.Minimum = 1
        GammaScroll.Maximum = 50
        GammaScroll.SmallChange = 1
        GammaScroll.LargeChange = 5
        GammaScroll.Left = R.Left
        GammaScroll.Top = R.Top - GammaScroll.Height
        GammaScroll.Width = R.Width

        ImWidth = I.Width
        ImHeight = I.Height

        AlphaScroll.Value = CType((AlphaScroll.Maximum - AlphaScroll.Minimum) / 2, _
            Int32)
        GammaScroll.Value = CType((GammaScroll.Maximum - GammaScroll.Minimum) / 2, _
            Int32)
        AlphaFactor = AlphaScroll.Value
        GammaFactor = CType(GammaScroll.Value, Single) / 10
    End Sub

    'Form overrides dispose to clean up the component list.
    Protected Overloads Overrides Sub Dispose(ByVal disposing As Boolean)
        If disposing Then
            If Not (components Is Nothing) Then
                components.Dispose()
            End If
            If Not I Is Nothing Then I.Dispose()
            If Not Ia Is Nothing Then Ia.Dispose()
        End If
        MyBase.Dispose(disposing)
    End Sub

    Friend WithEvents GammaScroll As System.Windows.Forms.HScrollBar
    Friend WithEvents AlphaScroll As System.Windows.Forms.HScrollBar

    'Required by the Windows Form Designer
    Private components As System.ComponentModel.IContainer

    'NOTE: The following procedure is required by the Windows Form Designer
    'It can be modified using the Windows Form Designer.
    'Do not modify it using the code editor.
    <System.Diagnostics.DebuggerStepThrough()> Private Sub InitializeComponent()
        …
    End Sub

#End Region

    Private Sub Form1_Load(ByVal sender As System.Object, _
        ByVal e As System.EventArgs) _
        Handles MyBase.Load
    End Sub

    Protected Overrides Sub OnPaint(ByVal e As PaintEventArgs)
        AlphaBlend(e.Graphics)
    End Sub

    Private Sub AlphaBlend(ByVal G As Graphics)
        'AlphaFactor is variable depeneding upon scroll bars
        Dim P As Pen = New Pen(Color.FromArgb(AlphaFactor, 200, 0, 100), 20)
        Dim bmp As Bitmap = New Bitmap(120, 120)
        Dim G2 As Graphics = Graphics.FromImage(bmp)
        Dim B As Brush = New SolidBrush(Color.FromArgb(AlphaFactor, 50, 200, 50))
        Try
            ' Set the brightness while rendering image
            Ia.SetGamma(GammaFactor)
            G.DrawImage(I, R, 0, 0, ImWidth, ImHeight, GraphicsUnit.Pixel, Ia)
            'Draw transparent line on top of image
            G.DrawLine(P, 10, 100, 200, 100)
            ' Draw inside the image contained in memory
            G2.FillEllipse(B, 0, 0, 75, 75)
            G.DrawImage(I, New Rectangle(140, 140, 120, 120))
            G.CompositingQuality = CompositingQuality.GammaCorrected
            G.CompositingMode = CompositingMode.SourceOver
            G.DrawImage(bmp, New Rectangle(150, 150, 150, 150))
        Finally
            If Not bmp Is Nothing Then bmp.Dispose()
            If Not G2 Is Nothing Then G2.Dispose()
            If Not B Is Nothing Then B.Dispose()
            If Not P Is Nothing Then P.Dispose()
        End Try
    End Sub
End Class
```

![图 5](img/index-23_1.png)

高级图形

```vbnet
Private Sub GammaScroll_Scroll(ByVal sender As System.Object, _
    ByVal e As System.Windows.Forms.ScrollEventArgs) _
    Handles GammaScroll.Scroll
    GammaFactor = CType(GammaScroll.Value / 10, Single)
    Me.Refresh()
End Sub

Private Sub AlphaScroll_Scroll(ByVal sender As System.Object, _
    ByVal e As System.Windows.Forms.ScrollEventArgs) _
    Handles AlphaScroll.Scroll
    AlphaFactor = AlphaScroll.Value
    Me.Refresh()
End Sub
End Class
```

编译并运行程序。初始屏幕应如图 5-3 所示。看到此界面后，开始滚动滚动条。

上方的滚动条用于顶部图像的伽马校正，下方的滚动条用于线条的 Alpha 混合。

**图 5-3. Alpha 与伽马图像**

![图 6](img/index-24_1.png)

## 第 5 章

如果将顶部滚动条一直向左滚动，顶部图像将几乎不可见，因为亮度会变得非常高。而将其一直向右滚动则会使图像变暗。

如果将底部滚动条一直向左滚动，直线将几乎不可见，下方图像中的圆圈也是如此。这是因为两者的不透明度都将接近于零。如果将底部滚动条一直向右滚动，你会看到顶部图像中的直线变得更不透明，同时下方图像中的圆圈也变得更不透明。图 5-4 显示了两个滚动条都处于最右侧时的窗体。

*图 5-4. 显示最大不透明度和亮度的窗体* 现在是时候稍微剖析一下代码了。

窗体的构造函数中包含设置滚动条并将其定位在屏幕上、位于顶部图像上方和下方的代码。完成后，我将两个滚动条的位置都设置为中间。同时，我将 gamma 值和 alpha 值设置为中间范围。这样做的效果是使滚动条半透明，而顶部图像具有正常亮度。

窗体的 `OnPaint` 方法调用了本示例中的 `AlphaBlend()` 方法。之后，它调用基类的 `OnPaint` 方法。你需要调用基类的 `OnPaint` 方法，因为你在此处重写了它。基类方法中可能包含一些你不知道的额外绘制或清理工作。

每当上方的滚动条被移动时，其委托 `GammaScroll_Scroll` 就会被调用。在此方法内部，我将 `GammaFactor` 变量设置为滚动条的位置除以 10。这使我能对 gamma 因子进行精细调整。完成后，我调用窗体的 `OnPaint` 方法。这样做当然会调用重写后的 `OnPaint` 方法，此时我会根据新的值重新绘制屏幕上的对象。

下方的滚动条与上方的基本相同，区别在于它会同时改变直线和圆圈的 alpha 混合因子。当调用 `OnPaint` 方法时，`CompositingMode` 被设置为 `SourceOver`，这会将正在绘制的图像与其绘制区域的背景进行混合。如果我将 `CompositingMode` 设置为 `SorceCopy`，圆圈的图像就会完全覆盖彩色条的背景图像。不信的话你可以试试！

在本示例中我做的最后一件事，是在窗体的 `Dispose` 方法中运行代码，该方法会调用类本地 `Image` 和 `ImageAttributes` 对象的 `Dispose` 方法。我想在本示例中这并非严格必要，因为程序结束后内存会被自动回收，但我始终认为主动清理自己的资源是明智之举。¹

你会注意到，在 C#和 VB 的代码示例中，我都使用了 `Try-Finally` 块来包含绘制代码。`Finally` 块中的代码会检查对象是否有效，然后对每个对象调用 `Dispose` 方法。你的代码应始终采用这种模式。正如我在前一章中提到的，C#有一个 `Using` 语句可以替代 `Finally` 代码块。我在这里没有这样做，是为了让你能够比较 C#代码和 VB 代码。

### 我的闪烁朋友

我认为现在是时候讨论在窗体上绘制形状的另一个方面了。我指的是速度。毫无疑问，你注意到了查看上一个示例时存在的问题：当你在滚动条上移动指针时，屏幕上会出现大量闪烁。这并不美观。

到目前为止，你只了解了强制窗体重绘的最简单方法，即调用窗体的 `Refresh` 方法。大多数其他控件也都有 `Refresh` 方法。各位 VB 程序员对这个方法非常熟悉，它是大多数 VB 6.0 控件的一部分。

在 VB 6.0 中，调用控件的 `Refresh` 方法来强制在屏幕上显示某些内容是很常见的。如你所见，每次需要在屏幕上显示内容时，我也一直在调用窗体的 `Refresh` 方法。

然而，调用窗体的 `Refresh` 方法存在一个问题。

调用窗体的 `Refresh` 方法会强制重绘该窗体上的所有内容。如果你有一个包含多个绘制形状的复杂窗体，而仅有一个区域需要重绘时，却对整个窗体调用 `Refresh` 方法，那将是浪费时间的。¹

我耳边一直回响着母亲的话：“自己收拾干净！”

## 第 5 章

并且常常会导致闪烁。那么问题来了，如何只重绘窗体上需要重绘的区域呢？你需要让窗体的某个特定区域失效。

### 使区域失效

每个控件（包括窗体）都有一个 `Invalidate` 方法。该 `Invalidate` 方法有六个重载形式：

- `Invalidate()`：使整个控件重绘
- `Invalidate(boolean)`：使整个控件重绘，并可选择是否同时重绘任何子控件
- `Invalidate(Rectangle)`：使控件中位于矩形内的区域重绘
- `Invalidate(Rectangle, boolean)`：使控件中位于矩形内的区域重绘，并可选择是否同时重绘任何子控件
- `Invalidate(Region)`：使控件中位于区域内的区域重绘
- `Invalidate(Region, boolean)`：使控件中位于区域内的区域重绘，并可选择是否同时重绘任何子控件

可以看到，使窗体失效有三种基本方式。使用矩形或区域可以让你精确指定要失效的区域。不带参数调用 `Invalidate` 本质上等同于调用 `Refresh`。使用区域失效是控制重绘窗体哪一部分最精细的方式。正如你在第 4 章中所了解的，区域可以由图形路径构成，而图形路径本身可以是你能想到的任何形状。如果你愿意，可以让屏幕上一块心形的区域失效。

假设你的窗体上有各种形状，而你只改变了其中一个形状的填充颜色。以下步骤演示了如何仅重绘窗体上的那个形状。这只是实现此目标的一种方式。

1. 创建形状，并记下每个形状在窗体上的坐标和尺寸。
2. 更改其中一个形状的填充颜色。
3. 根据记下的坐标和尺寸创建一个矩形。
4. 调用窗体的 `Invalidate` 方法，并传入该矩形。

这些步骤将导致单个形状（以及边界矩形内的任何其他内容）被重绘，而窗体的其余部分保持不变。请看以下代码片段：

```vbnet
Me.Invalidate(New Rectangle(New Point(10, 10), _
New Size(50, 50)))

Invalidate(New Rectangle(10, 10, 50, 50))

Me.Invalidate(New Region(New Rectangle(10, 10, 50, 50)))
```

```csharp
this.Invalidate( new Rectangle( new Point(10, 10), new Size(50, 50)));

Invalidate( new Rectangle( 10, 10, 50, 50 )); this.Invalidate( new Region( new Rectangle(10, 10, 50, 50)));
```

对 `Invalidate` 事件的这些调用都做了同一件事：使一个起始点为 (10,10)、宽度和高度均为 50 像素的矩形失效。从这段代码中你还可以看到，不需要用窗体标识来限定 `Invalidate` 事件。调用 `Invalidate` 等同于调用 VB 中的 `Me.Invalidate` 或 C# 中的 `this.Invalidate`。

那么这样就解决了吗？这样能消除闪烁吗？和大多数事情一样，答案也许是“有可能”。

如果你的失效区域足够小，并且所做的事情不复杂，那么这可能消除闪烁。然而，尽管此方法在解决问题上大有帮助，但还有更多方法可以让绘图过程更平滑。

### 使用控件样式减少闪烁

`ControlStyles` 枚举是一组位字段，它们的按位组合定义了屏幕的绘制方式。表 5-2 显示了这些位字段及其含义。

此枚举的成员相当多，表 5-2 仅列出了与绘制相关的成员。

*表 5-2. ControlStyles 枚举成员*

| 名称 | 描述 |
|------|------|
| `AllPaintingInWmPaint` | 忽略 `WM_ERASEBKGND` 消息以减少闪烁。 |
| `CacheText` | 控件保留文本的副本，而不是从文本句柄获取。 |
| `DoubleBuffer` | 在后缓冲区中完成绘制，然后发送到屏幕。 |
| `Opaque` | 控件绘制为不透明。不重绘背景。 |
| `ResizeRedraw` | 控件在调整大小时重绘。 |
| `SupportsTransparentBackColor` | 控件接受 Alpha 值小于 255 的 `BackColor`。 |
| `UserPaint` | 控件自行绘制，而不是由操作系统绘制。 |

如果设置了 `AllPaintingInWmPaint` 位，控件的 `OnPaint` 和 `OnPaintBackground` 方法会直接从 `WM_PAINT` 消息中调用。这可以大大减少闪烁。

双缓冲可能是减少闪烁的最佳方法。所有绘制都在模仿屏幕缓冲区的后台缓冲区中进行。后台绘制完成后，信息会被发送到前台。要完全启用双缓冲，你必须设置 `AllPaintingInWmPaint`、`DoubleBuffer` 和 `UserPaint` 这三个控件位。

设置这些位的方法是通过控件类的 `SetStyle` 和 `GetStyle` 成员。以下代码演示了如何操作：

```vbnet
Dim a As Boolean = Me.GetStyle(ControlStyles.AllPaintingInWmPaint)
Dim b As Boolean = Me.GetStyle(ControlStyles.DoubleBuffer)
Me.SetStyle(ControlStyles.AllPaintingInWmPaint, True)
Me.SetStyle(ControlStyles.DoubleBuffer, True)
```

2. 通常在垂直消隐中断期间发生。

![图 7](img/index-29_1.png)

```csharp
bool a = this.GetStyle(ControlStyles.AllPaintingInWmPaint);
bool b = this.GetStyle(ControlStyles.DoubleBuffer);
this.SetStyle ( ControlStyles.AllPaintingInWmPaint, true);
this.SetStyle ( ControlStyles.DoubleBuffer, true);
```

> **注意**  
> 此 `ControlStyles` 枚举仅对派生自 `System.Windows.Forms.Control` 类的对象有效。是的，Windows 窗体确实派生自该类，因此可以使用 `SetStyle` 和 `GetStyle` 成员。

下一个示例展示控件样式的实际应用。

### 绘制背景

最后还有一件事可以帮助消除闪烁。你可以仅绘制窗体的背景，而不触及前景图像。为什么要这样做？假设你需要根据用户偏好更改背景颜色。你可以通过重写 `OnPaintBackground` 方法来实现。

此方法可以像 `OnPaint` 委托那样被重写，并且同样接受 `PaintEventArgs` 参数。然而，此方法并不是真正的事件。不存在 `PaintBackground` 事件，派生类也不要求调用基类的 `OnPaintBackground` 方法。

那么如何调用此方法呢？你需要调用控件的 `InvokePaintBackground` 方法：

```
this.InvokePaintBackground(this, e );
```

以上就是加速绘图过程的方法。在第 6 章中，我将展示另一种加速绘图的方法：位块传输。

### 混合

你可能认为颜色混合就是将蓝色加入黄色得到绿色。虽然你确实可以在 .NET 中做到这一点（你很快会看到），但混合的真正威力在于：你用一种颜色开始填充形状，而用另一种颜色结束填充。起始颜色与结束颜色之间的整个填充区域……

## 第 5 章

均匀的颜色步进。例如，从浅蓝到红色的填充会经历所有蓝色调，经过紫色，一直到红色。

处理设置颜色混合的两个类如下：

- `Blend`
- `ColorBlend`

使用混合对象的两个类如下：

- `LinearGradientBrush`
- `PathGradientBrush`

使用这四个类，你可以创建一些真正令人印象深刻的绘图。

### 新的混合

`LinearGradientBrush` 是一种具有起始颜色和结束颜色的画笔。它还具有由屏幕上的起始点和结束点定义的重复模式。`LinearGradientBrush` 有八个重载构造函数，允许你将起始点和结束点指定为矩形或 `Point` 结构。这些构造函数中的每一个还允许你指定起始颜色和结束颜色。

画笔的线性渐变部分意味着颜色在起始颜色和结束颜色之间沿着重复模式的长度线性插值。

重复模式是为整个图形容器定义的。这意味着，使用 `LinearGradientBrush` 绘制的形状，其起始颜色将与画笔在该重复模式位置上的颜色相同。你感到困惑了吗？

换句话说，假设你制作了一个画笔，在点 (0,0) 处起始为蓝色，在点 (100,100) 处结束为红色。现在，假设你使用该画笔绘制一个起始于 (50,50) 的矩形。矩形的第一个颜色将是某种紫色。这是因为你在画笔从蓝色变为红色的位置开始了矩形的绘制。

这有点巧妙，但假设你想在模式重复之前使用三种或更多颜色呢？假设你想确定画笔在模式中的哪个位置改变颜色？`LinearGradientBrush` 类中的几个方法正好可以做到这一点：

- `Blend`
- `InterpolationColors`

### 高级图形

`Blend` 方法接受一个 `Blend` 对象作为参数。该对象由一组混合因子和混合位置组成。

*混合因子* 是在相应混合位置上使用的起始颜色和结束颜色的百分比。

*混合位置* 是浮点值，表示沿渐变线距离的百分比。混合因子和混合位置的组合允许你创建阶梯渐变，该渐变以离散步骤从起始颜色过渡到结束颜色。

`InterpolationColors` 是一个获取或设置 `ColorBlend` 对象的方法，该对象定义了渐变的形成方式。`ColorBlend` 对象包含一组颜色和位置。`ColorBlend` 对象类似于 `Blend` 对象，不同之处在于它不是定义颜色因子，而是定义在给定位置使用的实际颜色。使用 `InterpolationColors` 会使先前为画笔定义的任何颜色和位置失效。

下面的示例相当复杂，演示了如何做几件事情，例如：

- 使用带有默认值的 `LinearGradientBrush`
- 倾斜线性渐变画笔
- 沿渐变路径绘制多个形状
- 显示完整的渐变路径
- 更改双色渐变路径
- 更改 `LinearGradientBrush` 的 alpha 值
- 使用 `Invalidate` 方法加速重绘
- 使用 `ControlStyles` 加速重绘
- 使用 `ColorBlend` 对象定义一组渐变颜色和位置
- 使用 `InterpolationColors` 方法更改渐变
- 处理滚动条的事件

## 第 5 章

好了，现在启动一个新的 VB 或 C# Windows 项目。我的项目名为 `GradientBlend`。

执行以下步骤：

1. 将窗体大小调整为 400×400。
2. 将窗体的启动位置设置为屏幕居中。
3. 添加一个水平滚动条。将其命名为 `BlendWidth`。位置不重要。
4. 添加一个水平滚动条。将其命名为 `Skew`。位置不重要。
5. 添加一个按钮。将其命名为 `cmdDoubleBuffer`。位置不重要。

这些控件将通过代码移动，因此你将它们放在窗体上的什么位置并不重要。

接下来，双击控件以获取向导生成的滚动条和按钮点击事件处理程序。对于我的 C# 代码，我将 `Skew` 控件的事件处理程序更改为 `SkewColor`。`BlendWidth` 控件的事件处理程序称为 `BlendChange`。

我接受了 VB 代码的默认处理程序。现在进入代码窗格，输入清单 5-5 中所示的代码。此处显示的代码是整个程序的代码，除了窗体的 `InitializeComponent` 方法。该方法由向导生成，未被修改。

#### 清单 5-5a. VB 中的 LinearGradientBrush 示例

```vbnet
Option Strict On

Imports System
Imports System.Drawing
Imports System.Drawing.Imaging
Imports System.Drawing.Drawing2D

Public Class Form1
    Inherits System.Windows.Forms.Form

    Private BlWidth As Int32
    Private SkewVal As Int32
    Private EL1Rect As Rectangle
    Private EL2Rect As Rectangle
    Private EL1Region As Region
    Private EL2Region As Region
    Private EL3Region As Region

#Region " Windows Form Designer generated code "

    Public Sub New()
        MyBase.New()
        'This call is required by the Windows Form Designer.
        InitializeComponent()

        'Set up rectangles to draw ellipses in
        EL1Rect = New Rectangle(10, 10, 150, 50)
        EL2Rect = EL1Rect
        'I could make a new rectangle but I can offset without knowing
        'anything about the previous rectangle.
        EL2Rect.Offset(200, 0)

        'Set up Regions for invalidation
        EL1Region = New Region(EL1Rect)
        EL2Region = New Region(EL2Rect)
        EL3Region = New Region(New Rectangle(New Point(0, 65), _
            New Size(Me.Width, 50)))

        'Set up the blend scroll bar
        BlendWidth.Top = 120
        BlendWidth.Left = CType(Me.Width / 3, Int32)
        BlendWidth.Width = CType(Me.Width / 3, Int32)
        BlendWidth.Minimum = 10
        BlendWidth.Maximum = 200
        BlendWidth.SmallChange = 1
        BlendWidth.LargeChange = 10
        BlendWidth.Value = BlendWidth.Minimum

        'Set up the Skew Scroll Bar
        Skew.Top = 145
        Skew.Left = CType(Me.Width / 3, Int32)
        Skew.Width = CType(Me.Width / 3, Int32)
        Skew.Minimum = 10
        Skew.Maximum = 40
        Skew.SmallChange = 1
        Skew.LargeChange = 10
        Skew.Value = Skew.Minimum
```


## 第 5 章

```vbnet
'Set up the double buffer button
cmdDoubleBuffer.Top = Skew.Top + Skew.Height + 5
cmdDoubleBuffer.Width = Skew.Width
cmdDoubleBuffer.Left = Skew.Left
cmdDoubleBuffer.Text = "Allow Flicker"
BlWidth = BlendWidth.Value
SkewVal = Skew.Value

' Set up for double buffering.
'This, along with invalidating only those areas that need it, TOTALLY
'eliminates flicker in this program
Me.SetStyle(ControlStyles.AllPaintingInWmPaint, True) Me.SetStyle(ControlStyles.DoubleBuffer, True) Me.SetStyle(ControlStyles.UserPaint, True)
End Sub

'Form overrides dispose to clean up the component list.
Protected Overloads Overrides Sub Dispose(ByVal disposing As Boolean) If disposing Then
If Not (components Is Nothing) Then
components.Dispose()
End If
'Dispose of our own objects
EL1Region.Dispose()
EL2Region.Dispose()
EL3Region.Dispose()
End If
MyBase.Dispose(disposing)
End Sub

'Required by the Windows Form Designer
Private components As System.ComponentModel.IContainer

'NOTE: The following procedure is required by the Windows Form Designer
'It can be modified using the Windows Form Designer.
'Do not modify it using the code editor.
Friend WithEvents cmdDoubleBuffer As System.Windows.Forms.Button Friend WithEvents Skew As System.Windows.Forms.HScrollBar Friend WithEvents BlendWidth As System.Windows.Forms.HScrollBar

<System.Diagnostics.DebuggerStepThrough()> Private Sub InitializeComponent()
…
…
End Sub
```

*高级图形*

```vbnet
#End Region

Private Sub Form1_Load(ByVal sender As System.Object, _
ByVal e As System.EventArgs) _
Handles MyBase.Load
End Sub

Protected Overrides Sub OnPaint(ByVal e As PaintEventArgs) e.Graphics.SmoothingMode = SmoothingMode.AntiAlias StandardGradient(e.Graphics)
e.Graphics.DrawLine(Pens.Black, 0, cmdDoubleBuffer.Bottom + 10, Me.Width, _
cmdDoubleBuffer.Bottom + 10)
InterpolateGradient(e.Graphics)
MyBase.OnPaint(e)
End Sub

Private Sub StandardGradient(ByVal G As Graphics)
'This brush defines how the color is distributed across the whole
'graphics container. Any filled object that gets drawn in the container
'will pick up the color starting with the color gradient at that
'particular point on the screen.
Dim B As LinearGradientBrush = New LinearGradientBrush(New PointF(0, 20), _
New PointF(BlWidth, SkewVal), _
Color.Blue, _
Color.Red)
'Draw an image inside the second rectangle
G.DrawImage(Image.FromFile("D:\\Colorbars.jpg"), EL2Rect)
'Draw a line across the screen with the brush
'to show the repeating pattern
Dim P As Pen = New Pen(B, 15)
G.DrawLine(P, 0, 75, Me.Width, 75)
'Draw a filled ellipse to show how the colors are used G.FillEllipse(B, EL1Rect)
'Change the starting and ending colors
'Set the alpha so the image below shows through Dim c() As Color = {Color.FromArgb(100, Color.LightBlue), _
Color.FromArgb(100, Color.DarkBlue)}
B.LinearColors = c
P.Brush = B
G.DrawLine(P, 0, 100, Me.Width, 100)
G.FillEllipse(B, EL2Rect)
'Reclaim some memory
c = Nothing
If Not P Is Nothing Then
P.Dispose()
End If
If Not B Is Nothing Then
B.Dispose()
End If
End Sub

Private Sub InterpolateGradient(ByVal G As Graphics)
'Make a set of colors to use in the blend
Dim EndColors() As Color = {Color.Green, _
Color.Yellow, _
Color.Yellow, _
Color.Blue, _
Color.Red, _
Color.Red}
'These are the positions of the colors along the Gradient line Dim ColorPositions() As Single = {0.0F, 0.2F, 0.4F, 0.6F, 0.8F, 1.0F}
'Fill the blend object with the colors and their positions Dim C_Blend As ColorBlend = New ColorBlend() C_Blend.Colors = EndColors
C_Blend.Positions = ColorPositions
'Make the linear brush and assign the custom blend to it Dim B As LinearGradientBrush = New LinearGradientBrush(New Point(10, 110), _
New Point(140, 110), _
Color.White, _
Color.Black)
B.InterpolationColors = C_Blend
'Make a graphics path that we can fill and show custom blended fill Dim Pth As GraphicsPath = New GraphicsPath() Pth.AddEllipse(20, 210, 120, 50)
Pth.AddString("Filled String", New FontFamily("Impact"), _
CType(FontStyle.Italic, Int32), 30, New Point(200, 220), _
StringFormat.GenericDefault)
G.FillPath(B, Pth)
Dim P As Pen = New Pen(B, 20)
G.DrawLine(P, 0, 300, Me.Width, 300)
If Not P Is Nothing Then
P.Dispose()
End If
If Not B Is Nothing Then
B.Dispose()
End If
If Not Pth Is Nothing Then
Pth.Dispose()
End If
End Sub

Private Sub BlendWidth_Scroll(ByVal sender As System.Object, ByVal e As System.Windows.Forms.ScrollEventArgs) Handles BlendWidth.Scroll BlWidth = BlendWidth.Value
'Redraw the first ellipse
Me.Invalidate(EL1Region)
'Redraw the second ellipse
Me.Invalidate(EL2Region)
'Redraw the lines
Me.Invalidate(EL3Region)
End Sub

Private Sub Skew_Scroll(ByVal sender As System.Object, _
ByVal e As _
System.Windows.Forms.ScrollEventArgs) _
Handles Skew.Scroll
SkewVal = Skew.Value
'Redraw the first ellipse
Me.Invalidate(EL1Region)
'Redraw the second ellipse
Me.Invalidate(EL2Region)
'Redraw the lines
Invalidate(EL3Region)
End Sub

Private Sub cmdDoubleBuffer_Click(ByVal sender As System.Object, _
ByVal e As System.EventArgs) Handles cmdDoubleBuffer.Click If Me.GetStyle(ControlStyles.AllPaintingInWmPaint) And _
Me.GetStyle(ControlStyles.DoubleBuffer) And _
Me.GetStyle(ControlStyles.UserPaint) Then
cmdDoubleBuffer.Text = "Eliminate Flicker"
Me.SetStyle(ControlStyles.AllPaintingInWmPaint, False) Me.SetStyle(ControlStyles.DoubleBuffer, False) Else
cmdDoubleBuffer.Text = "Allow Flicker"
Me.SetStyle(ControlStyles.AllPaintingInWmPaint, True) Me.SetStyle(ControlStyles.DoubleBuffer, True) End If
End Sub

End Class
```

*清单 5-5b. C#中的 LinearGradientBrush 示例*

```csharp
using System;
using System.Drawing;
using System.Drawing.Imaging;
using System.Drawing.Drawing2D;
using System.Collections;
using System.ComponentModel;
using System.Windows.Forms;
using System.Data;

namespace GradientBlend_c
{
    /// <summary>
    /// Summary description for Form1.
    /// </summary>
    public class Form1 : System.Windows.Forms.Form
    {
        private System.Windows.Forms.HScrollBar BlendWidth; private System.ComponentModel.Container components = null; private System.Windows.Forms.HScrollBar Skew; private System.Windows.Forms.Button cmdDoubleBuffer; private int BlWidth;
        private int SkewVal;
        private Rectangle EL1Rect;
        private Rectangle EL2Rect;
        private Region EL1Region;
        private Region EL2Region;
        private Region EL3Region;

        public Form1()
        {
            //
            // Required for Windows Form Designer support
            //
            InitializeComponent();
            //Set up rectangles to draw ellipses in
            EL1Rect = new Rectangle(10, 10, 150, 50);
            EL2Rect = EL1Rect;
            //I could make a new rectangle but I can offset without knowing
            //anything about the previous rectangle.
            EL2Rect.Offset(200, 0);
            //Set up Regions for invalidation
            EL1Region = new Region(EL1Rect);
            EL2Region = new Region(EL2Rect);
            EL3Region = new Region( new Rectangle(new Point(0, 65), new Size(this.Width, 50)));
        }
    }
}
```


## 第 5 章

```csharp
//设置混合滚动条
BlendWidth.Top = 120;
BlendWidth.Left = this.Width/3;
BlendWidth.Width = this.Width/3;
BlendWidth.Minimum = 10;
BlendWidth.Maximum = 200;
BlendWidth.SmallChange = 1;
BlendWidth.LargeChange = 10;
BlendWidth.Value = BlendWidth.Minimum;

//设置倾斜滚动条
Skew.Top = 145;
Skew.Left = this.Width/3;
Skew.Width = this.Width/3;
Skew.Minimum = 10;
Skew.Maximum = 40;
Skew.SmallChange = 1;
Skew.LargeChange = 10;
Skew.Value = Skew.Minimum;

//设置双缓冲按钮
cmdDoubleBuffer.Top = Skew.Top + Skew.Height + 5; cmdDoubleBuffer.Width = Skew.Width;
cmdDoubleBuffer.Left = Skew.Left;
cmdDoubleBuffer.Text = "允许闪烁"; BlWidth = BlendWidth.Value;
SkewVal = Skew.Value;

// 设置双缓冲。
// 这与仅使需要重绘的区域失效相结合，完全消除了本程序中的闪烁问题
this.SetStyle ( ControlStyles.AllPaintingInWmPaint, true); this.SetStyle ( ControlStyles.DoubleBuffer, true); this.SetStyle ( ControlStyles.UserPaint, true);
}

/// <summary>
/// 清理所有正在使用的资源。
/// </summary>
protected override void Dispose( bool disposing )
{
    if( disposing )
    {
        if (components != null)
        {
            components.Dispose();
        }
        //释放自己的对象
        EL1Region.Dispose();
        EL2Region.Dispose();
        EL3Region.Dispose();
    }
    base.Dispose( disposing );
}

#region Windows 窗体设计器生成的代码

/// <summary>
/// 设计器支持所需的方法 - 不要使用代码编辑器修改此方法的内容。
/// </summary>
private void InitializeComponent()
{
    this.BlendWidth = new System.Windows.Forms.HScrollBar(); this.Skew = new System.Windows.Forms.HScrollBar(); this.cmdDoubleBuffer = new System.Windows.Forms.Button(); this.SuspendLayout();
    // 
    // BlendWidth
    // 
    this.BlendWidth.Location = new System.Drawing.Point(32, 224); this.BlendWidth.Name = "BlendWidth"; this.BlendWidth.Size = new System.Drawing.Size(192, 16); this.BlendWidth.TabIndex = 0;
    this.BlendWidth.Scroll += new
    System.Windows.Forms.ScrollEventHandler
    (this.BlendChange);
    // 
    // Skew
    // 
    this.Skew.Location = new System.Drawing.Point(192, 272); this.Skew.Name = "Skew";
    this.Skew.Size = new System.Drawing.Size(104, 16); this.Skew.TabIndex = 1;
    this.Skew.Scroll += new
    System.Windows.Forms.ScrollEventHandler
    (this.SkewColor);
    // 
    // cmdDoubleBuffer
    // 
    this.cmdDoubleBuffer.Location = new System.Drawing.Point(40, 304); this.cmdDoubleBuffer.Name = "cmdDoubleBuffer"; this.cmdDoubleBuffer.Size = new System.Drawing.Size(248, 24); this.cmdDoubleBuffer.TabIndex = 2;
    this.cmdDoubleBuffer.Text = "按钮 1"; this.cmdDoubleBuffer.Click += new
    System.EventHandler
    (this.cmdDoubleBuffer_Click);
    // 
    // Form1
    // 
    this.AutoScaleBaseSize = new System.Drawing.Size(5, 13); this.ClientSize = new System.Drawing.Size(392, 373); this.Controls.AddRange(new System.Windows.Forms.Control[]
    {this.cmdDoubleBuffer, this.Skew,
    this.BlendWidth});
    this.Name = "Form1";
    this.StartPosition = System.Windows.Forms.FormStartPosition.CenterScreen; this.Text = "Form1";
    this.Load += new System.EventHandler(this.Form1_Load); this.ResumeLayout(false);
}

#endregion

/// <summary>
/// 应用程序的主入口点。
/// </summary>
[STAThread]
static void Main()
{
    Application.Run(new Form1());
}

private void Form1_Load(object sender, System.EventArgs e)
{
}

protected override void OnPaint ( PaintEventArgs e )
{
    e.Graphics.SmoothingMode=SmoothingMode.AntiAlias; StandardGradient( e.Graphics );
    e.Graphics.DrawLine(Pens.Black, 0, cmdDoubleBuffer.Bottom+10, this.Width, cmdDoubleBuffer.Bottom+10);
    InterpolateGradient( e.Graphics );
    base.OnPaint(e);
}

private void StandardGradient( Graphics G )
{
    //此画笔定义了颜色在整个图形容器中的分布方式。
    //容器中绘制的任何填充对象都将拾取从屏幕上特定点开始的颜色渐变。
    LinearGradientBrush B = new LinearGradientBrush(new PointF(0, 20), new PointF(BlWidth, SkewVal),
    Color.Blue,
    Color.Red);
    //在第二个矩形内绘制图像
    G.DrawImage(Image.FromFile("D:\\Colorbars.jpg"), EL2Rect);
    //用画笔在屏幕上绘制一条线以显示重复图案
    Pen P = new Pen(B, 15);
    G.DrawLine ( P, 0, 75, this.Width, 75 );
    //绘制填充椭圆以显示颜色的使用方式 G.FillEllipse(B, EL1Rect);
    //更改起始和结束颜色
    //设置 alpha 值以使下面的图像透出 Color[] c = {Color.FromArgb(100, Color.LightBlue), Color.FromArgb(100, Color.DarkBlue)};
    B.LinearColors = c;
    P.Brush = B;
    G.DrawLine ( P, 0, 100, this.Width, 100 );
    G.FillEllipse(B, EL2Rect );
    //回收一些内存
    c = null;
    P.Dispose();
    B.Dispose();
}

private void InterpolateGradient ( Graphics G )
{
    //创建一组用于混合的颜色
    Color[] EndColors = {Color.Green,
    Color.Yellow,
    Color.Yellow,
    Color.Blue,
    Color.Red,
    Color.Red};
    //这些颜色在渐变线上的位置 float[] ColorPositions = {0.0f, .20f, .40f, .60f, .80f, 1.0f};
    //用颜色及其位置填充混合对象 ColorBlend C_Blend = new ColorBlend();
    C_Blend.Colors = EndColors;
    C_Blend.Positions = ColorPositions;
    //创建线性画笔并为其分配自定义混合 LinearGradientBrush B = new LinearGradientBrush ( new Point(10, 110), new Point(140, 110),
    Color.White,
    Color.Black );
    B.InterpolationColors = C_Blend;
    //创建可填充的图形路径以显示自定义混合填充 GraphicsPath Pth = new GraphicsPath();
    Pth.AddEllipse(20, 210, 120, 50);
    Pth.AddString("填充的字符串", new FontFamily("Impact"), (int)FontStyle.Italic, 30, new Point(200, 220), StringFormat.GenericDefault );
    G.FillPath(B, Pth);
    Pen P = new Pen(B, 20);
    G.DrawLine ( P, 0, 300, this.Width, 300 );
    if (P != null)
        P.Dispose();
    if (B != null)
        B.Dispose();
    if (Pth != null)
        Pth.Dispose();
}

private void BlendChange(object sender,
    System.Windows.Forms.ScrollEventArgs e)
{
    BlWidth = BlendWidth.Value;
    //重绘第一个椭圆
    this.Invalidate(EL1Region);
    //重绘第二个椭圆
    this.Invalidate(EL2Region);
    //重绘线条
    this.Invalidate(EL3Region);
}

private void SkewColor(object sender,
    System.Windows.Forms.ScrollEventArgs e)
{
    SkewVal = Skew.Value;
    //重绘第一个椭圆
    this.Invalidate(EL1Region);
    //重绘第二个椭圆
    this.Invalidate(EL2Region);
    //重绘线条
    Invalidate(EL3Region);
}
```


## 第 5 章

```
private void cmdDoubleBuffer_Click(object sender, System.EventArgs e)
{
    if ( this.GetStyle( ControlStyles.AllPaintingInWmPaint ) && this.GetStyle( ControlStyles.DoubleBuffer ) && this.GetStyle( ControlStyles.UserPaint ) )
    {
        cmdDoubleBuffer.Text = "Eliminate Flicker";
        this.SetStyle ( ControlStyles.AllPaintingInWmPaint, false);
        this.SetStyle ( ControlStyles.DoubleBuffer, false);
    }
    else
    {
        cmdDoubleBuffer.Text = "Allow Flicker";
        this.SetStyle ( ControlStyles.AllPaintingInWmPaint, true);
        this.SetStyle ( ControlStyles.DoubleBuffer, true);
    }
}
```

对于一个如此有限的示例来说，这段程序看起来似乎很大。真是这样吗？我本可以写一个标准的“使用默认设置绘制简单静态形状”的示例。不过我相信，从这个示例中你学到的将不仅仅是 GDI 编程，还将学到如何将多个概念编织在一起。我认为这跟概念本身同等重要。

顺便提一句，如果你不想手动输入代码，也可以从 Apress 网站（http://www.apress.com）的下载区下载。[³]

那么这个示例运行起来是什么样子呢？图 5-5 显示了启动时的屏幕画面。

可以看到，屏幕上有不少东西，并分为两个区域。首先看屏幕上半部分：上方的滚动条用于改变颜色图案的重复间距，下方的滚动条用于改变图案的倾斜度（图中图案向左倾斜）。滚动条下方的按钮可以改变一些绘制参数，以消除闪烁。

试着运行程序，操作滚动条和防闪烁按钮，效果很酷。你会注意到右上方的椭圆带有 Alpha 分量，它以透明图像的形式绘制在彩色条纹图案之上。图 5-6 展示了将混合滚动条向右拖、倾斜度调整为垂直后的画面，此时混合重复图案变长了许多。

[³]: 我鼓励你尽可能多地亲自输入代码。从错误中学到的东西远比不尝试要多得多。

![Image 8](img/index-47_1.png)

![Image 9](img/index-47_2.png)

*高级图形*

*图 5-5：LinearGradientBrush 示例启动画面*  
*图 5-6：更长的混合重复图案且无倾斜*

## 第 5 章

关闭防闪烁功能后，当你移动滚动条时，屏幕上半部分会出现闪烁。你还会发现下半部分的图像不会闪烁，这是因为我们只令屏幕上受滚动条影响的区域失效。打开防闪烁功能后，绘制会变得非常平滑，没有撕裂或闪烁。

屏幕下半部分只绘制一次。它使用了一个包含四种颜色图案的`LinearGradientBrush`，并且图案以不规则的间隔重复，形成有趣的渐变效果。字符串和椭圆属于同一个路径；填充该路径时，只需一次调用即可同时填充椭圆和字符串。

防闪烁功能是通过设置`ControlStyles`属性来启用双缓冲实现的。如你所见，效果非常好。

### 创建 PathGradientBrush

我提过要讨论最后两种画笔，到目前为止只介绍了其中之一：`LinearGradientBrush`。最后一种是`PathGradientBrush`。

`LinearGradientBrush`从起点的一种颜色渐变到终点的另一种颜色，而`PathGradientBrush`则从路径中心的颜色渐变到路径外边缘的另一颜色。

经典的例子是：一条线段从蓝色开始、以红色结束，与一个圆心为蓝色、外边缘为红色的圆进行对比。两种画笔都可以在起始色和结束色之间包含任意多种颜色，并且可以将这些颜色放置在渐变路径上的任意位置。

我个人认为`PathGradientBrush`是两者中更酷的一个，接下来的两个示例将展示它的一个应用场景。

不过眼下，最好还是详细解释一下这种画笔的行为。

`PathGradientBrush`有五个重载构造函数。所有构造函数都接受一个路径或一个点数组。由于路径可以由点数组构成，所以在此意义上二者是相同的。其中两个构造函数还接受一个额外参数——`WrapMode`。

什么是`WrapMode`？它本质上是一种告诉绘制方法当对象位于渐变区域之外时如何平铺渐变的方式。你会发现，渐变路径的大小可能与你要填充的形状大小不同。

![Image 10](img/index-49_1.png)

表 5-3 展示了`WrapMode`枚举并描述了每个成员的含义。

**表 5-3. WrapMode 枚举**

| 名称 | 描述 |
|------|------|
| `Clamp` | 将渐变钳制到填充形状的边缘 |
| `Tile` | 平铺渐变 |
| `TileFlipX` | 在 X 轴上反转渐变，然后平铺渐变 |
| `TileFlipY` | 在 Y 轴上反转渐变，然后平铺渐变 |
| `TileFlipXY` | 在两个轴上反转渐变，然后平铺渐变 |

`WrapMode`的默认值为`Clamp`。这意味着如果渐变填充区域小于你正在绘制的形状，那么形状超出渐变区域的任何部分都不会显示出来，这与剪切区域非常相似。

或许需要一个小例子来说明。图 5-7 展示了一个矩形，它定义了`PathGradientBrush`的大小。矩形内部是一个小圆，其颜色渐变从中间开始，均匀向外延伸到圆的边缘。矩形外部是一个大圆，大圆的填充展示了平铺方式的路径渐变。

*图 5-7：PathGradientBrush 的平铺 WrapMode*


## 第 5 章

我为此画笔使用的构造函数将 `WrapMode` 设置为 `WrapMode.Tile`。

这个小型示例的 C# 代码如清单 5-6 所示。所有操作都在空白窗体的 `OnPaint` 方法中完成。

*清单 5-6. 演示平铺 WrapMode 的 C# 代码*

```csharp
protected override void OnPaint( PaintEventArgs e )
{
    GraphicsPath Path = new GraphicsPath();
    Rectangle R = new Rectangle(10, 10, 50, 50);
    e.Graphics.DrawRectangle(Pens.Black,R);
    Path.AddRectangle(R);
    // PathGradientBrush B = new PathGradientBrush(Path.PathPoints);
    PathGradientBrush B = new PathGradientBrush(Path.PathPoints, WrapMode.Tile);
    Color[] c = { Color.Blue, Color.Aqua, Color.Red };
    B.CenterColor = Color.White;
    B.SurroundColors = c;
    //Small circle inside gradient path
    e.Graphics.FillEllipse(B, 15, 15, 30, 30);
    //Large circle outside gradient path
    e.Graphics.FillEllipse(B, 50, 50, 150, 150);
}
```

注释掉 `PathGradientBrush` 的构造函数，并取消清单 5-6 中那一行的注释。再次运行程序，你应该只会看到一个小圆形。`WrapMode` 默认为 `WrapMode.Clamp`，渐变区域之外的任何内容都不会显示。

正如你无疑已经推断出的那样，`PathGradientBrush` 用于从中心向外填充对象。`PathGradientBrush` 足够智能，能够计算出路径的形心。毕竟，并非所有图形都是矩形或椭圆形。有些路径可能确实相当复杂。想想计算由一行文本构成的路径中心所需的计算量！4

让我们更详细地了解一下 `PathGradientBrush`。一方面，它需要比构造函数参数所能提供的更多的设置。这与您到目前为止处理过的所有画笔和画笔截然不同。它们都只需一行代码即可构造。而 `PathGradientBrush` 至少需要 4 行。

好吧，我可以，但何必呢？

035c05.fm Page 213 Sunday, May 19, 2002 4:54 PM

*高级图形*

另外两个信息：中心颜色和通向外部颜色的颜色数组。

此画笔的几个属性可以极大地改变其行为方式：

- `Blend`
- `CenterColor`
- `CenterPoint`
- `FocusScales`
- `InterpolationColors`
- `Rectangle`
- `SurroundColors`
- `Transform`
- `WrapMode`

你已经见过 `WrapMode`。从清单 5-6 的示例中你也了解了 `CenterColor`。`Transform` 是你将在本章稍后处理的主题。

`Blend` 对象和 `InterpolationColors` 在上一节关于 `LinearGradientBrush` 的内容中已解释过。

`Rectangle` 对象定义了包围渐变路径的矩形。

即使路径可能复杂且曲折，此方法也会返回包围该路径的矩形结构。此矩形通常称为*边界矩形*。

`SurroundColors` 是一个颜色数组，与构成路径的点数组相对应。

`CenterPoint` 由对象本身根据构造时给定的路径计算得出。此属性也是可写的。你可以将中心点更改为世界坐标空间中的任何位置。是的，这意味着渐变路径的中心可以位于路径本身之外。你将在下一个示例中利用这一事实。

`FocusScales` 属性确实很有趣。它充当渐变中心上的一个透镜。它在原始渐变路径内部创建一个缩放后的路径，其颜色为中心颜色。`FocusScales` 属性是一个 `PointF` 结构，其第一个值是 X 方向上的缩放因子。第二个值是 Y 方向上的缩放因子。这两个值都是归一化的，范围从 0 到 1。

035c05.fm Page 214 Sunday, May 19, 2002 4:54 PM

## 第 5 章

使用 `FocusScales` 属性，你可以通过定义一个水平椭圆来创建猫眼效果，该椭圆的 `FocusScales` 属性在 Y 方向上的值大于 X 方向。MSDN 上关于 `PathGradients` 的帮助文档中有一个使用此属性的好例子。

现在你已经了解了 `PathGradientBrush` 背后的所有理论。我给你举了一个小的静态示例，在渐变外部绘制一个形状，看看会发生什么。

不过，正如你可能已经猜到的那样，我不太喜欢静态示例。你不会在整个职业生涯中都只画简单的图形。你还需要知道如何在我所讨论的一些内容中运用于交互式程序。`LinearGradientBrush` 示例是交互式的，并向你展示了如何在实际情况下有效使用 `OnPaint` 方法。

下一个示例也是交互式的。不过，它会稍微困难一些。正因如此，它也会非常酷。此示例包含两个形状对象。其中一个对象将包含在自己的类中。这就是 C++ 程序员所说的“包装器”。

为什么要将形状包装在类中？面向对象编程的要点之一是信息隐藏。这个类将完成一些复杂的事情，并且它也知道如何在屏幕上绘制自身。所有这些功能都隐藏在一个非常简单的接口后面。这个形状对象将在屏幕上移动并响应鼠标事件。未被包装在类中的形状是静态的。我始终在屏幕上的同一位置绘制它。只有一些属性会发生变化。这里不需要类。

那么，让我们开始吧。以下是您将在本程序中看到的一些功能：

- 自定义类
- 重载构造函数
- 读/写属性
- 只读属性
- 类方法
- 鼠标事件
- 鼠标跟踪
- `PathGradientBrush`
- 防闪烁重绘
- 形状对象形心的变化

![Image 11](img/index-53_1.png)

![Image 12](img/index-53_2.png)

035c05.fm Page 215 Sunday, May 19, 2002 4:54 PM

*高级图形*

启动一个新的 VB 或 C# 项目。我的示例名为 PathBlend-c 和 PathBlend-vb。此窗体没有任何控件，因此接受默认设置并直接进入代码窗格。

下一步是添加一个新类。有多种方法可以做到这一点——以下是其中一种方法：

1. 在解决方案资源管理器中右键单击项目名称。
2. 选择“添加”，然后选择“添加类”。
3. 将类命名为 `Centroid`。

此过程对于 VB 和 C# 相同。

**注意**

*我鼓励你同时输入此示例的两种语言版本的代码。此示例突出了两种语言之间的一些不同语法。看看 C# 和 VB 如何实现相同功能是很有趣的。*

你的解决方案资源管理器应该有一个窗体和一个类。它应该如图 5-8 所示。

*图 5-8. 清单 5-7 的解决方案资源管理器*

VB 类的扩展名为 `.vb`。

打开 `Centroid` 类并输入清单 5-7a 中所示的代码。此类是一个圆形的包装器，它将作为更大圆形的形心。

035c05.fm Page 216 Sunday, May 19, 2002 4:54 PM

## 第 5 章

### 代码清单 5-7a. 质心包装器类（C#）

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;

namespace PathBlend_c
{
    /// <summary>
    /// This class acts a centroid for another shape
    /// There is no Dispose() method for this class
    /// because it consumes
    /// no resources
    /// </summary>
    public class Centroid
    {
        const int w = 20;
        const int h = 20;
        private int m_StartX; // Top left X
        private int m_StartY; // Top left Y
        private Rectangle r; // Rectangle that holds the circle

        #region Constructors / Destructors
        public Centroid()
        {
            m_StartX = 10;
            m_StartY = 10;
            r.X = 10;
            r.Y = 10;
            r.Width = w;
            r.Height = h;
        }

        public Centroid( int X, int Y )
        {
            m_StartX = X;
            m_StartY = Y;
            r.X = X;
            r.Y = Y;
            r.Width = w;
            r.Height = h;
        }
        #endregion

        #region Properties
        public int X
        {
            get { return m_StartX; }
            set
            {
                m_StartX = value;
                r.X = value;
            }
        }

        public int Y
        {
            get { return m_StartY; }
            set
            {
                m_StartY = value;
                r.Y = value;
            }
        }

        public Rectangle Rect
        {
            get { return r; }
        }

        public Point Center
        {
            get { return (new Point((r.Left+r.Width/2), r.Top+r.Height/2)); }
        }
        #endregion

        #region Methods
        public void Draw( Graphics G )
        {
            G.FillEllipse(Brushes.Aqua, r);
        }

        public bool Relocate( System.Windows.Forms.MouseEventArgs e )
        {
            if ( e.Button == System.Windows.Forms.MouseButtons.Left )
            {
                if ( (e.X > r.Left) && (e.X < r.Right) && (e.Y > r.Top) && (e.Y < r.Bottom) )
                {
                    //Must make the center of the rectangle = x,y
                    //If you don't you will lose track of the ball r.X = e.X - r.Width/2;
                    m_StartX = r.X;
                    r.Y = e.Y - r.Height/2;
                    m_StartY = r.Y;
                    return(true);
                }
            }
            return(false);
        }
        #endregion
    }
}
```

### Visual Basic .NET 版本

```vbnet
Option Strict On

Imports System
Imports System.Drawing
Imports System.Drawing.Drawing2D

Public Class Centroid
    Const w As Int32 = 20
    Const h As Int32 = 20
    Private m_StartX As Int32 ' Top left X
    Private m_StartY As Int32 ' Top left Y
    Private r As Rectangle ' Rectangle that holds the circle

#Region "Constructor/Destructor"
    Public Sub New()
        m_StartX = 10
        m_StartY = 10
        r.X = 10
        r.Y = 10
        r.Width = w
        r.Height = h
    End Sub

    Public Sub New(ByVal X As Int32, ByVal Y As Int32)
        m_StartX = X
        m_StartY = Y
        r.X = X
        r.Y = Y
        r.Width = w
        r.Height = h
    End Sub
#End Region

#Region "Properties"
    Public Property X() As Int32
        Get
            Return m_StartX
        End Get
        Set(ByVal Value As Int32)
            m_StartX = Value
        End Set
    End Property

    Public Property Y() As Int32
        Get
            Return m_StartY
        End Get
        Set(ByVal Value As Int32)
            m_StartY = Value
        End Set
    End Property

    Public ReadOnly Property Center() As PointF
        Get
            Return (New PointF((r.Left + CInt(r.Width / 2)), _
                    r.Top + CInt(r.Height / 2)))
        End Get
    End Property

    Public ReadOnly Property Rect() As Rectangle
        Get
            Return r
        End Get
    End Property
#End Region

#Region "Methods"
    Public Sub Draw(ByVal G As Graphics)
        G.FillEllipse(Brushes.Aqua, r)
    End Sub

    Public Function Relocate(ByVal e As System.Windows.Forms.MouseEventArgs) _
        As Boolean
        If e.Button = System.Windows.Forms.MouseButtons.Left Then
            If ((e.X > r.Left) And (e.X < r.Right) And _
                (e.Y > r.Top) And (e.Y < r.Bottom)) Then
                'Must make the center of the rectangle = x,y
                'If you don't you will lose track of the ball r.X = e.X - CInt(r.Width / 2)
                m_StartX = r.X
                r.Y = e.Y - CInt(r.Height / 2)
                m_StartY = r.Y
                Return (True)
            End If
        End If
        Return (False)
    End Function
#End Region
End Class
```

这个类有两个重载构造函数。默认构造函数将质心放在屏幕上的固定位置。第二个构造函数接受 `x` 和 `y` 坐标，可以将质心放置在屏幕上的任何位置。

该类还包含几个访问器属性和两个方法。其中一个方法根据鼠标坐标让对象在屏幕上重新定位，另一个方法让对象绘制自身。

一旦能够成功编译这段代码，请切换回窗体的代码窗格。

所有动作都发生在这里。代码清单 5-7b 展示了该窗体的代码。这里包含了所有代码，包括向导生成的代码。

### 代码清单 5-7b. 主窗体代码（C#）

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
using System.Collections;
using System.ComponentModel;
using System.Windows.Forms;
using System.Data;

namespace PathBlend_c
{
    public class Form1 : System.Windows.Forms.Form
    {
        /// <summary>
        /// Required designer variable.
        /// </summary>
        private System.ComponentModel.Container components = null;
        private Point CenterPoint;
        private Rectangle R;
        private Centroid Moon = new Centroid(50, 50);

        public Form1()
        {
            InitializeComponent();
            Graphics G = Graphics.FromHwnd(this.Handle);
            G.SmoothingMode=SmoothingMode.AntiAlias;
            this.SetStyle(ControlStyles.AllPaintingInWmPaint, true);
            this.SetStyle(ControlStyles.DoubleBuffer, true);
            this.SetStyle(ControlStyles.UserPaint, true);
            //Rectangle R holds the ellipse
            R = new Rectangle( this.Width/6, this.Height/6, this.Width/3*2, this.Height/3*2 );
            CenterPoint.X = Moon.X;
            CenterPoint.Y = Moon.Y;
        }

        /// <summary>
        /// Clean up any resources being used.
        /// </summary>
        protected override void Dispose( bool disposing )
        {
            if( disposing )
            {
                if (components != null)
                {
                    components.Dispose();
                }
            }
            base.Dispose( disposing );
        }

        #region Windows Form Designer generated code
        /// <summary>
        /// Required method for Designer support - do not modify
        /// the contents of this method with the code editor.
        /// </summary>
        private void InitializeComponent()
        {
            //
            // Form1
            //
            this.AutoScaleBaseSize = new System.Drawing.Size(5, 13);
            this.ClientSize = new System.Drawing.Size(292, 273);
            this.MinimizeBox = false;
            this.Name = "Form1";
            this.SizeGripStyle = System.Windows.Forms.SizeGripStyle.Hide;
            this.StartPosition = System.Windows.Forms.FormStartPosition.CenterScreen;
            this.Text = "Moon Over Mars";
            this.Load += new System.EventHandler(this.Form1_Load);
            this.MouseMove += new System.Windows.Forms.MouseEventHandler(this.GetCoord);
        }
        #endregion

        /// <summary>
        /// The main entry point for the application.
        /// </summary>
        [STAThread]
        static void Main()
        {
            Application.Run(new Form1());
        }

        private void Form1_Load(object sender, System.EventArgs e)
        {
        }

        protected override void OnPaint( PaintEventArgs e)
        {
            GraphicsPath path = new GraphicsPath();
            path.AddEllipse( R );
            // Use the path to construct a path gradient brush.
            PathGradientBrush B = new PathGradientBrush(path);
            B.CenterColor = Color.Aqua;
            B.CenterPoint = CenterPoint;
            Color[] c = {Color.Red};
            B.SurroundColors = c;
            // Fill the path with the path gradient brush.
            e.Graphics.FillPath(B, path);
            Moon.Draw( e.Graphics );
        }

        private void GetCoord(object sender, System.Windows.Forms.MouseEventArgs e)
        {
            this.Invalidate(Moon.Rect);
            if ( Moon.Relocate(e) )
            {
                CenterPoint = Moon.Center;
                //Redraw the centroid
                this.Invalidate(Moon.Rect);
                //Redraw the main ellipse
                this.Invalidate( R );
            }
        }
    }
}
```

### VB

```vb
Option Strict On

Imports System
Imports System.Drawing
Imports System.Drawing.Drawing2D

Public Class Form1
    Inherits System.Windows.Forms.Form

    Private CenterPoint As PointF
    Private R As Rectangle
    Private Moon As Centroid = New Centroid(50, 50)

#Region " Windows Form Designer generated code "
    Public Sub New()
        MyBase.New()
        'This call is required by the Windows Form Designer.
        InitializeComponent()
        Dim G As Graphics = Graphics.FromHwnd(Me.Handle)
        G.SmoothingMode = SmoothingMode.AntiAlias
        Me.SetStyle(ControlStyles.AllPaintingInWmPaint, True)
        Me.SetStyle(ControlStyles.DoubleBuffer, True)
        Me.SetStyle(ControlStyles.UserPaint, True)
        'Rectangle R holds the ellipse
        R = New Rectangle(CInt(Me.Width / 6), CInt(Me.Height / 6), _
            CInt(Me.Width / 3 * 2), CInt(Me.Height / 3 * 2))
        CenterPoint.X = Moon.X
        CenterPoint.Y = Moon.Y
    End Sub

    'Form overrides dispose to clean up the component list.
    Protected Overloads Overrides Sub Dispose(ByVal disposing As Boolean)
        If disposing Then
            If Not (components Is Nothing) Then
                components.Dispose()
            End If
        End If
        MyBase.Dispose(disposing)
    End Sub

    'Required by the Windows Form Designer
    Private components As System.ComponentModel.IContainer

    'NOTE: The following procedure is required by the Windows Form Designer
    'It can be modified using the Windows Form Designer.
    'Do not modify it using the code editor.
    <System.Diagnostics.DebuggerStepThrough()> Private Sub InitializeComponent()
        '
        'Form1
        '
        Me.AutoScaleBaseSize = New System.Drawing.Size(5, 13)
        Me.ClientSize = New System.Drawing.Size(292, 273)
        Me.Name = "Form1"
        Me.StartPosition = System.Windows.Forms.FormStartPosition.CenterScreen
        Me.Text = "Moon Over Mars"
    End Sub
#End Region

    Private Sub Form1_Load(ByVal sender As System.Object, _
        ByVal e As System.EventArgs) Handles MyBase.Load
    End Sub

    Protected Overrides Sub OnPaint(ByVal e As PaintEventArgs)
        Dim path As GraphicsPath = New GraphicsPath()
        path.AddEllipse(R)
        ' Use the path to construct a path gradient brush.
        Dim B As PathGradientBrush = New PathGradientBrush(path)
        B.CenterColor = Color.Aqua
        B.CenterPoint = CenterPoint
        Dim c() As Color = {Color.Red}
        B.SurroundColors = c
        ' Fill the path with the path gradient brush.
        e.Graphics.FillPath(B, path)
        Moon.Draw(e.Graphics)
    End Sub

    Public Sub GetCoord(ByVal sender As Object, _
        ByVal e As System.Windows.Forms.MouseEventArgs) _
        Handles MyBase.MouseMove
        Me.Invalidate(Moon.Rect)
        If Moon.Relocate(e) Then
            CenterPoint = Moon.Center
            'Redraw the centroid
            Me.Invalidate(Moon.Rect)
            'Redraw the main ellipse
            Me.Invalidate(R)
        End If
    End Sub
End Class
```

## 第 5 章

这段窗体的代码设置了绘图参数，使得重绘窗体非常快。它还在窗体上绘制了一个大的红色圆形，并用 `PathGradientBrush` 填充。该画笔的中心由 `Moon` 的中心定义。

`Moon` 当然是由你新建的类构造出来的对象。

你可以在 `Moon` 边界内按下鼠标左键并拖动，将 `Moon` 移动到另一个位置。拖动 `Moon` 时，`PathGradientBrush` 的质心会随之改变，大圆形也会重新绘制以体现这一变化。最终效果是卫星对象在静止对象上的反射。

编译并运行程序。图 5-9 显示了窗体首次启动时的样子。

*图 5-9. 质心示例的起始位置* 226

![Image 13](img/index-64_1.png)

*高级图形*

试着抓住 `Moon`，在大圆形内部及其周围缓慢移动。你会看到颜色渐变随路径的中心点而变化。图 5-10 显示了将卫星移动到圆形外侧后的窗体。

*图 5-10. 卫星移动后的渐变效果*

这个例子是不是比一个普通的静态示例更有趣？虽然它本身有点巧妙，但你可能无法立刻看出它的某些应用。最终，当你开始真正编程时，你会需要经常处理一些事情，例如：

• 查找对象的中心  
• 基于多个参数响应鼠标事件  
• 在屏幕上移动对象⁵  
• 在屏幕上平滑绘图

5. 这可能是你在图形编程中最常做的事情之一。

### 更多变换

还记得那部名为《黑客帝国》的酷炫电影吗？本节讨论的是与图形空间变换相关的数学矩阵，它和那部电影可没什么关系。6

**矩阵**是按 *m* 行 *n* 列排列的一组数字。GDI+ 使用 3×3 矩阵来存储对应形状旋转和平移的值。

来点矩阵数学怎么样？线性变换也称为*旋转*。

它通过将点结构乘以一个 2×2 矩阵来实现。平移则是将点结构与一个 1×2 矩阵相加。假设你有一个点 (20, 45)，想将其旋转 90 度。计算过程如图 5-11 所示。

0   1

20 45  ×  =  -45 20

-1  0

*图 5-11. 1×2 矩阵乘以 2×2 矩阵的矩阵方程*  
单个点 (20, 45) 可视为一个 1×2 矩阵，变换矩阵是一个 2×2 矩阵，两者相乘得到变换后的点。那么如何进行乘法呢？用计算器……开个玩笑。

你需要计算点积，即取 `A` 矩阵的第 *i* 行乘以 `B` 矩阵的第 *j* 列。`A` 矩阵的列数必须等于 `B` 矩阵的行数。这些是我在学校里学的。用大白话解释如下：

- 首先，如果你要将矩阵 `m` 乘以另一个矩阵 `p`，那么 `m` 的列数必须等于 `p` 的行数。在前面的例子中，`m` 有两列，`p` 有两行。
- 将 `m` 列中的每个数字与 `p` 行中对应的数字相乘。
- 将所得的行 × 列乘积相加，得到结果矩阵。

6. *黑客帝国*是我最爱的电影之一，我满怀期待地等着续集。

*高级图形学*

前面例子的点积为 (20×0)+(45×-1), (20×1)+(45×0) = (-45, 20)。

好了，现在你知道如何变换一个点了。那如何平移一个点呢？平移到底是什么？*平移*就是将点沿 X 和/或 Y 方向移动。你在第 4 章的几个例子中已经做过平移。矩阵平移不是通过乘法，而是通过矩阵各元素的加法实现的。

一个点是一个 1×2 矩阵。将该点平移到另一点，相当于加上另一个点。假设你有一个点 (4, 5)，加上另一个点 (3, 0) 后得到 (7, 5)。你已将原始点沿 X 方向平移了 3。

线性变换（乘法）和平移（加法）是你在 GDI+ 空间中对点可做的两件事。变换和平移的组合称为*仿射变换*。

如果能用一个矩阵来表示仿射变换就太好了。GDI+ 提供了 `Matrix` 对象，它是一个表示仿射变换的 3×3 矩阵。

那么你可能会问，一个 3×3 矩阵如何能表示一个 1×2 矩阵乘以一个 2×2 矩阵，再加另一个 1×2 矩阵？答案是：平面上的点需要存储在一个带有虚拟第三坐标的 1×3 矩阵中。将原始点的第三坐标和平移点的第三坐标都设为 1 即可。

取点 (20, 45)。它由矩阵 [20 45 1] 表示，其中 1 是虚拟的第三坐标。现在假设你想将它旋转 90 度，再沿 X 方向平移 7、沿 Y 方向平移 12。仿射变换将如图 5-12 所示。

0   1   0

20 45 1  ×  -1  0   0  =  -38  32  1

7  12  1

*图 5-12. 点 (20, 45) 的仿射变换*  
添加虚拟的第三坐标确保了第一个矩阵的列数等于第二个矩阵的行数。仿射矩阵的第三列总是包含数字 (0, 0, 1)。

很自然会想到你要连续进行多次变换。例如，你可以将一点旋转 60 度，沿 Y 方向缩放 3 倍，然后再沿 X 方向平移 32。这一系列变换可以全部乘在一起，得到一个单一的 3×3 矩阵。这意味着变换序列也可以存储在 `Matrix` 对象中。

`Matrix` 类提供了几个方法，允许你对点结构执行特定操作。其中一些方法如下：

- `Multiply`
- `Rotate`
- `RotateAt`
- `Scale`
- `Shear`
- `TransformVectors`
- `TranslatePoints`

我猜你本以为要自己动手做这些矩阵运算。我刚才展示的矩阵数学只是线性代数的皮毛。不过我觉得了解一些幕后的原理还是有好处的。

`TransformVectors` 方法应用 3×3 矩阵乘法，但只影响变换部分。请记住，变换包括旋转和缩放，不包括平移。它通过忽略第三坐标来实现这一点。`TransformPoints` 方法应用 3×3 矩阵乘法，同时影响点的变换和平移。请看下面的例子，它应用仿射变换来模拟图 5-12 所示的公式。此例将点 (20, 45) 旋转 90 度，然后沿 X 方向平移 7、沿 Y 方向平移 12。

创建一个新的控制台应用程序，VB 或 C# 均可。我将其命名为 `Matrix`。创建好应用程序后，在解决方案资源管理器中添加对 `System.Drawing` 的引用。这样才能导入 `System.Drawing` 和 `System.Drawing.Drawing2D` 命名空间。清单 5-8 展示了该例的代码。

*清单 5-8a. 演示仿射变换的 C# 代码*

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;

namespace Matrix_c
{
    class Class1
    {
        [STAThread]
        static void Main(string[] args)
        {
            Matrix m = new Matrix();
            m.Rotate(90, MatrixOrder.Append);
            m.Translate(7, 12, MatrixOrder.Append);
            Point[] p = { new Point(20, 45) };
            Console.WriteLine(p.GetValue(0).ToString());
            m.TransformPoints(p);
            Console.WriteLine(p.GetValue(0).ToString());
            Console.ReadLine();
        }
    }
}
```

*清单 5-8b. 演示仿射变换的 VB 代码*

```vbnet
Option Strict On
Imports System.Drawing
Imports System.Drawing.Drawing2D

Module Module1
    Sub Main()
        Dim m As Matrix = New Matrix()
        m.Rotate(90, MatrixOrder.Append)
        m.Translate(7, 12, MatrixOrder.Append)
        Dim p() As Point = {New Point(20, 45)}
        Console.WriteLine(p.GetValue(0).ToString())
        m.TransformPoints(p)
        Console.WriteLine(p.GetValue(0).ToString())
        Console.ReadLine()
    End Sub
End Module
```

首先创建一个矩阵，将其元素设置为将点旋转 90 度并平移 (7, 12)。完成后，将原始点输出到屏幕，让 `Matrix` 对象变换这些点，再输出变换结果。运行该例的结果如下：

## 第 5 章

`{X=20,Y=45}`

`{X=-38,Y=32}`

您无需进行任何数学计算。现在您已经了解了矩阵数学和 `Matrix` 类，那么能用它做什么呢？以下列表详细说明了一些使用 `Matrix` 对象的类：

• `Pen.Transform`
• `Pen.MultiplyTransform`
• `Graphics.MultiplyTransform`
• `Graphics.Transform`
• `GraphicsPath.Flatten`
• `GraphicsPath.GetBounds`
• `GraphicsPath.Warp`
• `GraphicsPath.Widen`
• `LinearGradientBrush.Transform`
• `LinearGradientBrush.MultiplyTransform`
• `PathGradientBrush.Transform`
• `PathGradientBrush.MultiplyTransform`
• `TextureBrush.Transform`
• `TextureBrush.MultiplyTransform`
• `Region.Transform`

再来看一个如何在绘图场景中使用 `Matrix` 对象的例子？在 VB 或 C# 中新建一个项目。我的项目名为 `MatrixDraw`。

在窗体右侧放置一个垂直滚动条，将其命名为 `xlate`。在窗体底部放置一个水平滚动条，将其命名为 `rotate`。您的屏幕应如图 5-13 所示。

![Image 15](img/index-71_1.png)

*高级图形*

*图 5-13：MatrixDraw 窗体布局*

接下来，双击每个滚动条，以便生成相应的事件处理程序。此处使用默认处理程序即可。

进入代码窗格，输入清单 5-9 中的代码。VB 代码仅包含向导生成代码中的构造函数部分。其余向导代码未作更改，因此此处未列出。C# 代码不包含任何向导生成的代码。

*清单 5-9a：MatrixDraw 示例的 C# 代码*

```csharp
using System;
using System.Drawing;
using System.Drawing.Drawing2D;
using System.Collections;
using System.ComponentModel;
using System.Windows.Forms;
using System.Data;

namespace MatrixDraw_c
{
    public class Form1 : System.Windows.Forms.Form
    {
        internal System.Windows.Forms.HScrollBar rotate;
        internal System.Windows.Forms.VScrollBar xlate;

        /// <summary>
        /// Required designer variable.
        /// </summary>
        private System.ComponentModel.Container components = null;
        int XlateY;
        float Angle;
        Rectangle DrawingRect = new Rectangle(25, 25, 225, 225);

        public Form1()
        {
            //
            // Required for Windows Form Designer support
            //
            InitializeComponent();
            Angle = 0;
            XlateY = 0;
            xlate.Minimum = -50;
            xlate.Maximum = 50;
            xlate.SmallChange = 1;
            xlate.LargeChange = 5;
            xlate.Value = 0;
            rotate.Minimum = -180;
            rotate.Maximum = 180;
            rotate.SmallChange = 1;
            rotate.LargeChange = 10;
            rotate.Value = 0;
            this.SetStyle(ControlStyles.AllPaintingInWmPaint, true);
            this.SetStyle(ControlStyles.DoubleBuffer, true);
            this.SetStyle(ControlStyles.UserPaint, true);
        }

        /// <summary>
        /// Clean up any resources being used.
        /// </summary>
        protected override void Dispose( bool disposing )
        {
            if( disposing )
            {
                if (components != null)
                {
                    components.Dispose();
                }
            }
            base.Dispose( disposing );
        }

        #region Windows Form Designer generated code
        …
        #endregion

        /// <summary>
        /// The main entry point for the application.
        /// </summary>
        [STAThread]
        static void Main()
        {
            Application.Run(new Form1());
        }

        private void Form1_Load(object sender, System.EventArgs e)
        {
        }

        protected override void OnPaint(PaintEventArgs e)
        {
            Graphics G = e.Graphics;
            G.SmoothingMode = SmoothingMode.AntiAlias;
            // Create a graphics path, add a rectangle, set colors
            GraphicsPath Path = new GraphicsPath();
            Path.AddRectangle(new Rectangle(75, 100, 100, 75));
            PointF[] Pts = Path.PathPoints;
            PathGradientBrush B = new PathGradientBrush(Pts);
            B.CenterColor = Color.Aqua;
            Color[] SColor = {Color.Blue};
            B.SurroundColors = SColor;
            //We will translate the brush! NOT the rectangle!
            Matrix m = new Matrix();
            m.Translate(0, XlateY, MatrixOrder.Append);
            m.RotateAt(Angle, B.CenterPoint, MatrixOrder.Append);
            B.MultiplyTransform(m, MatrixOrder.Append);
            G.FillRectangle(B, DrawingRect);
            m.Dispose();
            B.Dispose();
            Path.Dispose();
        }

        private void xlate_Scroll(object sender, System.Windows.Forms.ScrollEventArgs e)
        {
            XlateY = xlate.Value;
            this.Invalidate(DrawingRect);
        }

        private void rotate_Scroll(object sender, System.Windows.Forms.ScrollEventArgs e)
        {
            Angle = rotate.Value;
            this.Invalidate(DrawingRect);
        }
    }
}
```

*清单 5-9b：MatrixDraw 示例的 VB 代码*

```vbnet
Option Strict On

Imports System.Drawing
Imports System.Drawing.Drawing2D

Public Class Form1
    Inherits System.Windows.Forms.Form

    Dim XlateY As Int32
    Dim Angle As Single
    Dim DrawingRect As Rectangle = New Rectangle(25, 25, 225, 225)

    #Region " Windows Form Designer generated code "

    Public Sub New()
        MyBase.New()
        'This call is required by the Windows Form Designer.
        InitializeComponent()
        Angle = 0
        XlateY = 0
        xlate.Minimum = -50
        xlate.Maximum = 50
        xlate.SmallChange = 1
        xlate.LargeChange = 5
        xlate.Value = 0
        rotate.Minimum = -180
        rotate.Maximum = 180
        rotate.SmallChange = 1
        rotate.LargeChange = 10
        rotate.Value = 0
        Me.SetStyle(ControlStyles.AllPaintingInWmPaint, True)
        Me.SetStyle(ControlStyles.DoubleBuffer, True)
        Me.SetStyle(ControlStyles.UserPaint, True)
    End Sub

    …
    …

    #End Region

    Private Sub Form1_Load(ByVal sender As System.Object, _
        ByVal e As System.EventArgs) _
        Handles MyBase.Load
    End Sub

    Protected Overrides Sub OnPaint(ByVal e As PaintEventArgs)
        Dim G As Graphics = e.Graphics
        G.SmoothingMode = SmoothingMode.AntiAlias
        ' Create a graphics path, add a rectangle, set colors
        Dim Path As New GraphicsPath()
        Path.AddRectangle(New Rectangle(75, 100, 100, 75))
        Dim Pts As PointF() = Path.PathPoints
        Dim B As New PathGradientBrush(Pts)
        B.CenterColor = Color.Aqua
        Dim SColor As Color() = {Color.Blue}
        B.SurroundColors = SColor
        'We will translate the brush! NOT the rectangle!
        Dim m As New Matrix()
        m.Translate(0, XlateY, MatrixOrder.Append)
        m.RotateAt(Angle, B.CenterPoint, MatrixOrder.Append)
        B.MultiplyTransform(m, MatrixOrder.Append)
        G.FillRectangle(B, DrawingRect)
    End Sub
End Class
```

![Image 16](img/index-76_1.png)

## 第 5 章

```vb
m.Dispose()
B.Dispose()
Path.Dispose()

End Sub

Private Sub xlate_Scroll(ByVal sender As System.Object, _
ByVal e As System.Windows.Forms.ScrollEventArgs) _
Handles xlate.Scroll
    Xlatey = xlate.Value
    Me.Invalidate(DrawingRect)
End Sub

Private Sub rotate_Scroll(ByVal sender As System.Object, _
ByVal e As System.Windows.Forms.ScrollEventArgs) _
Handles rotate.Scroll
    Angle = rotate.Value
    Me.Invalidate(DrawingRect)
End Sub

End Class
```

编译并运行程序。你应该会看到如图 5-14 所示的屏幕。

*图 5-14. MatrixDraw 启动界面*

![Image 17](img/index-77_1.png)

035c05.fm 第 239 页 2002 年 5 月 19 日星期日 16:54

### 高级图形

垂直滚动条沿 Y 方向平移图像；水平滚动条通过将图像旋转 –180 到 +180 度来变换图像。旋转的中心点是`PathGradientBrush`的中心。

尝试移动滚动条。如果一开始移动垂直滚动条，你会看到图像上下移动。使用水平滚动条旋转图像，然后再使用垂直滚动条移动它。你会看到图像沿旋转后的 Y 方向移动。

图 5-15 展示了将图像旋转 45 度并向上移动后的效果。

*图 5-15. 旋转并平移后的 MatrixDraw 图像*

为什么我要大费周章地讲这个？因为我根本没有移动图像！仔细看看代码，你会发现矩阵被应用到了`PathGradientBrush`上，*而不是*形状的矩形上。我改变的是画刷的矩形。我所填充的矩形的坐标从未改变。好好琢磨一下这个道理！

### 其他杂项

我已经带你了解了大部分你需要掌握的复杂绘图知识。本节接下来的内容将介绍一些收尾本章的杂项方法和类。它们数量不多，但确实很实用：

- `GetNearestColor` 方法
- `ColorTranslator` 类
- `GraphicsPathIterator`
- `RegionData`

`GetNearestColor`方法返回一个`Color`结构，该结构是指定颜色最接近的系统颜色。例如，你可以像这样指定一个颜色：

`Color MyColor = Color.FromArgb( 255, 100, 100 , 100);`

现在假设你想获取比它高一级的已知系统颜色。你可以这样做：

`Color ActualColor = e.Graphics.GetNearestColor(MyColor);`

#### 颜色转换

`ColorTranslator`类具有以下公共方法：

- `FromHtml()`
- `FromOle()`
- `FromWin32()`
- `ToHtml()`
- `ToOle()`
- `ToWin32()`

正如你可能猜到的，这个类允许你在一种颜色定义类型与另一种之间进行转换。什么时候会用到它？比如说，当你使用 COM 互操作与 .NET 类访问一个 COM 对象时？这个 COM 对象会传给你一个颜色，希望你的 .NET 客户端在渲染窗体时使用它。这时就可以用 `ColorTranslator.FromOle` 方法。这是因为在 COM 世界中，颜色被定义为 `OLECOLOR`。

#### 遍历路径

好了，你已经生成了一个由各种形状组成的复杂路径。现在你想遍历这个路径。为此，可以使用 `GraphicsPathIterator` 类。下一个示例将生成一个路径，并使用 `GraphicsPathIterator` 类来显示关于该路径的一些信息。这仅仅是 `GraphicsPathIterator` 类的用途之一。

新建一个 VB 或 C# 程序。我将其命名为 Misc2D。将窗体大小设为 300×400，然后放置一个列表框和三个标签到窗体上。接受默认名称。该项目的所有代码都放在 `OnPaint` 方法中。清单 5-10 展示了 VB 和 C# 的 `OnPaint` 方法。不要忘记添加命名空间 `System.Drawing` 和 `System.Drawing2D`。

*清单 5-10a. Misc2D 示例的 VB 代码*

```vb
Protected Overrides Sub OnPaint(ByVal e As PaintEventArgs)
    Dim G As Graphics = e.Graphics
    Dim p As GraphicsPath = New GraphicsPath()
    Dim pts() As PointF = {New PointF(50.0F, 50.0F), _
                           New PointF(150.0F, 25.0F), _
                           New PointF(200.0F, 50.0F)}
    p.AddCurve(pts)
    p.AddRectangle(New Rectangle(60, 60, 50, 50))
    p.AddPie(100, 100, 80, 80, 0, 35)
    G.DrawPath(Pens.Black, p)

    Dim iter As GraphicsPathIterator = New GraphicsPathIterator(p)
    label1.Text = "Num pts in path = " + iter.Count.ToString()
    label2.Text = "Num subpaths in path = " + iter.SubpathCount.ToString()
    label3.Text = "Path has curve = " + iter.HasCurve().ToString()

    Dim StartIndex As Int32
    Dim EndIndex As Int32
    Dim i As Int32
    Dim IsClosed As Boolean

    ' Rewind the Iterator.
    iter.Rewind()

    ' List the Subpaths.
    For i = 0 To iter.SubpathCount - 1
        iter.NextSubpath(StartIndex, EndIndex, IsClosed)
        listBox1.Items.Add("Start: " + StartIndex.ToString() + _
                           " End: " + EndIndex.ToString() + _
                           " IsClosed: " + IsClosed.ToString())
    Next
End Sub
```

*清单 5-10b. Misc2D 示例的 C# 代码*

```csharp
protected override void OnPaint(PaintEventArgs e)
{
    Graphics G = e.Graphics;
    GraphicsPath p = new GraphicsPath();
    PointF[] pts = { new PointF(50, 50),
                     new PointF(150, 25),
                     new PointF(200, 50) };
    p.AddCurve(pts);
    p.AddRectangle(new Rectangle(60, 60, 50, 50));
    p.AddPie(100, 100, 80, 80, 0, 35);
    G.DrawPath(Pens.Black, p);

    GraphicsPathIterator iter = new GraphicsPathIterator(p);
    label1.Text = "Num pts in path = " + iter.Count.ToString();
    label2.Text = "Num subpaths in path = " + iter.SubpathCount.ToString();
    label3.Text = "Path has curve = " + iter.HasCurve().ToString();

    int StartIndex;
    int EndIndex;
    int i;
    bool IsClosed;

    // Rewind the Iterator.
    iter.Rewind();

    // List the Subpaths.
    for (i = 0; i < iter.SubpathCount; i++)
    {
        iter.NextSubpath(out StartIndex, out EndIndex, out IsClosed);
        listBox1.Items.Add("Start: " + StartIndex.ToString() +
                           " End: " + EndIndex.ToString() +
                           " IsClosed: " + IsClosed.ToString());
    }
}
```

编译并运行程序。你的输出应与图 5-16 所示一致。

![Image 18](img/index-81_1.png)

035c05.fm 第 243 页 2002 年 5 月 19 日星期日 16:54

*图 5-16. Misc2D 示例的结果*

从这个例子可以看出，你生成了一个由三个形状组成的 `GraphicsPath`。这些形状中的每一个都被称为子路径。你还会看到，迭代器会告诉你形状是否闭合，以及起始索引和结束索引是什么。

`GraphicsPathIterator` 类还有更多的功能。这里我只展示了其中一小部分。遍历路径是你可能迟早要做的事情。我建议你通过 MSDN 文档进一步熟悉这个类。

#### 查看区域的数据

还记得第 4 章中的剪裁区域吗？你使用它们将绘图封装到屏幕的特定区域。在本章中，你还通过使屏幕的某些区域无效来加速绘图过程。

你可以使用 `RegionData` 类获取有关已创建的任何区域的信息。该类有一个成员：`Data`。该成员返回一个描述该区域的字节数组。以下代码片段演示了如何使用它：

035c05.fm 第 244 页 2002 年 5 月 19 日星期日 16:54

## 第 5 章

```
Rectangle regionRect = new Rectangle(20, 20, 100, 100); Region myRegion = new Region(regionRect);

RegionData Rd = myRegion.GetRegionData();

int RdLength = Rd.Data.Length;
```

你可以将 `RegionData` 对象保留在内存中，自行处理其数据，然后基于这些数据创建一个新区域。

### 小结

在本章中，你已经学到了不少内容。第 4 章介绍了一些基本的绘图功能，本章通过演示 GDI+ 的更多深层特性进行了拓展。以下是你学到的内容总结：

- `Pen` 和画笔端点：这些端点代表改变线条形状的一种新方式。
- `HatchBrush`：这种画笔由重复的阴影图案构成。
- Alpha 混合：关于形状、颜色和图像的透明度处理。
- Gamma 校正：指图像的亮度和对比度，以及如何调整它们。
- 闪烁：我花了较多篇幅讲解如何实现无闪烁绘图，包括使用 `ControlStyles` 枚举和使区域失效。
- `LinearGradientBrush`：这种画笔由起始颜色到结束颜色线性渐变构成的颜色组成。
- `PathGradientBrush`：这种画笔由从中心点向外到形状边缘另一种颜色渐变构成的颜色组成。我提供了关于渐变环绕和改变渐变重心的示例。
- 变换：我讲解了称为仿射变换的 3×3 矩阵。这使你能够旋转、缩放和平移图像或画笔。
- `GraphicsPathIterator`：此类允许你遍历图形路径并查找该路径的相关信息。

035c05.fm 第 245 页 2002 年 5 月 19 日星期日 16:54

### 高级图形

本章包含了大量需要消化的信息。希望我已提供了足够的示例，不仅让你明白如何使用其中的某些功能，也让你了解可以在哪些场景下使用它们。

下一章是关于图像处理的。你将学习位图、JPEG 文件等内容，以及如何操作它们。还记得卫星绕行星的那个例子吗？下一章将展示如何进一步加速这个程序。