# 第 1 章

`用于在指定窗口或控件中绘图，需提供其句柄。以下代码引用了一个名为`picSource`的`pictureBox`控件：`

```
Dim GameGraphics As Graphics
GameGraphics = Graphics.FromHwnd(PicSource.Handle)
```

`GameGraphics.FillRectangle(New SolidBrush(Color.Red), 10, 20, 13, 7)`

## 从图像创建图形对象

此处展示的`FromImage`方法可从指定图像创建`Graphics`对象：

```
Dim GameGraphics As Graphics
GameGraphics = Graphics.FromImage(PicSource.Image)
```

`GameGraphics.FillRectangle(New SolidBrush(Color.Red), 10, 20, 13, 7)`

请注意，仅当`pictureBox`控件中加载了有效的位图图像时，上述代码示例才能正常工作。如果尝试对空图片框执行此操作，或使用加载了索引像素格式图像（如 JPEG 图像）的图片框，则会收到错误，且`Graphics`对象将无法创建。

## 从设备上下文的指定句柄创建图形对象

与前述方法类似，`Graphics.FromHdc`方法可创建一个`Graphics`对象，允许程序在给定句柄的特定设备上下文中绘图。你可以使用`GetHdc`方法从另一个`Graphics`对象获取设备句柄，如下一个代码片段所示：

```
Public Sub FromHdc(E As PaintEventArgs)
    ' 获取设备上下文句柄
    Dim Hdc As IntPtr = E.Graphics.GetHdc()
    ' 使用设备上下文句柄创建新的图形对象
    Dim NewGraphics As Graphics = Graphics.FromHdc(Hdc)
    NewGraphics.FillRectangle(New SolidBrush(Color.Red), 10, 20, 13, 7)
    ' 释放设备上下文句柄
    E.Graphics.ReleaseHdc(Hdc)
End Sub
```

![图 9](img/index-29_1.jpg)

4010ch01.qxd 2004 年 8 月 20 日 下午 1:29 第 7 页

## .Nettrix：GDI+与碰撞检测

### 创建渐变

在上一节中，你看到了一些通过`SolidBrush`对象创建纯红色矩形的代码示例。GDI+允许程序员超越纯色，使用特殊的渐变画笔创建线性渐变和路径渐变，从而产生非常有趣的效果。

GDI+具有创建水平、垂直和对角线性渐变的功能。你可以创建颜色均匀变化的线性渐变（默认行为），也可以通过使用渐变画笔的`Blend`属性创建非均匀变化的渐变。

以下示例代码展示了如何创建均匀渐变画笔，并绘制一个从左上角到右下角颜色由红色渐变为蓝色的矩形：

```
Dim Graph as Graphics
Dim LinGrBrush As Drawing2D.LinearGradientBrush
Graph = Graphics.FromHwnd(PicSource.Handle)
LinGrBrush = New Drawing2D.LinearGradientBrush( _
    New Point(10, 20), ' 渐变起始点
    New Point(23, 27), ' 渐变结束点
    Color.FromArgb(255, 255, 0, 0), ' 红色
    Color.FromArgb(255, 0, 0, 255)) ' 蓝色
Graph.FillRectangle(LinGrBrush, 10, 20, 13, 7)
```

**注意**

*此示例代码最重要的部分是使用`Color`对象的`FromArgb`方法进行颜色定义。如你所见，GDI+中的每种颜色始终由四个值定义：经典 GDI 函数使用的红、绿、蓝（RGB）值，以及定义颜色透明度的 Alpha（A）值。在前面的示例中，两种颜色均使用 Alpha 值 255，因此它们将完全不透明。使用值 128，可以创建 50%透明的颜色，这样矩形下方的任何图形都会显示出来。将 Alpha 设置为零意味着颜色将 100%透明，即完全不可见。介于中间的值则允许不同程度的透明度。*

路径渐变允许你使用由指定路径定义的颜色模式来填充形状。该路径可以由点、椭圆和矩形组成，你可以为路径中心指定一种颜色，并为路径中的每个点指定不同的颜色，从而创建多种不同的效果。

![图 10](img/index-30_1.jpg)

4010ch01.qxd 2004 年 8 月 20 日 下午 1:29 第 8 页

## 第 1 章

要使用渐变路径绘制图像，必须基于一个由一系列线条、曲线和形状定义的`GraphicsPath`对象来创建`PathGradientBrush`对象。以下代码展示了如何使用渐变绘制与前例相同的矩形，该渐变从矩形中心的绿色开始，到边缘的蓝色结束：

```
Dim Graph As Graphics
Dim RectSquare As Rectangle
Dim GraphPath As Drawing2D.GraphicsPath
Dim BrushSquare As Drawing2D.PathGradientBrush
Graph = Graphics.FromHwnd(PicSource.Handle)
' 创建一个包含一个矩形的路径
GraphPath = New Drawing2D.GraphicsPath()
RectSquare = New Rectangle(10, 20, 23, 27)
GraphPath.AddRectangle(RectSquare)
BrushSquare = New Drawing2D.PathGradientBrush(GraphPath)
BrushSquare.CenterColor = Color.FromArgb(255, 0, 255, 0)
BrushSquare.SurroundColors = Color.FromArgb(255, 0, 0, 255)
' 从路径创建矩形
Graph.FillPath(BrushSquare, GraphPath)
```

**注意**

*此处我们不会详细讨论画笔和路径。有关如何使用这些功能的更多示例，请参阅.NET SDK 文档。有关此主题的完整概述，请在联机帮助中搜索“System.Drawing.Drawing2D Hierarchy”。*

在下一节中，我们将讨论碰撞检测，之后你将理解实现第一个游戏所需的所有基本概念。

## 碰撞检测

正如我们在本章开头所说，游戏开发中最重要的概念之一是碰撞检测算法。一些商业游戏之所以能获得显著的市场份额，仅仅是因为它们的碰撞检测例程更快，从而为图形例程留出更多时间，并实现更灵敏的游戏体验。

![图 11](img/index-31_1.jpg)

4010ch01.qxd 2004 年 8 月 20 日 下午 1:29 第 9 页

## .Nettrix：GDI+与碰撞检测

试想一下没有碰撞检测的游戏：弹球游戏中球不会反弹；3D 迷宫中玩家可以穿墙而过，子弹打不中敌人；冒险游戏中光标不知道是否悬停在屏幕上的特定对象上。没有碰撞检测，游戏就失去了任何可预测性或真实感。

碰撞检测是一个常见的研究课题，并且始终在精度与性能之间进行权衡。这里的主要目标是考察一些基本概念，以便你能够在本书的范围内使用它们，并为你提供碰撞检测中使用的基本工具和术语打下基础。

**注意**

*对于那些希望更深入研究此主题的人，只需在互联网上简单搜索，就会看到许多用于 2D 环境以及主要是 3D 环境中高级碰撞检测的改进算法。有关碰撞检测的其他书籍和论文，请参见附录 A。*

在接下来的几节中，你将看到一些常见的碰撞检测算法。

### 边界框

边界框算法是最常见的碰撞检测算法之一，它利用在对象周围创建框的思想，以最小的开销和（取决于对象）可接受的精度来测试碰撞。在图 1-7 中，你看到了一些需要测试碰撞的对象及其边界框。

*图 1-7. 弓箭手和怪物的边界框*

在游戏代码中，你必须测试框之间是否有任何重叠来检测碰撞，而不是测试图像中的每一个像素。例如，在图 1-7 中，如果箭头周围的框碰到了怪物周围的框，则视为命中。

在图 1-7 的示例中使用边界框可能会产生良好的结果，尽管通常最好为玩家使用更小的框。如果一颗子弹（或箭）仅差一个像素就击中怪物，而怪物却爆炸了，那么玩家

4010ch01.qxd 2004 年 8 月 20 日 下午 1:29 第 10 页



