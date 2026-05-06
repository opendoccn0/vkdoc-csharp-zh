# 第 3 章：钢笔和画笔

在绘制图形时，*钢笔*和*画笔*是基本的绘图工具。GDI+有两个类分别代表这两种基本绘图工具。你使用`Pen`类来绘制线条、曲线和形状的轮廓。你使用`Brush`类来用颜色和图案填充形状。如果你已经阅读了本书的前两章，你应该已经看到过使用`Pen`和`Brush`类来演示 GDI+其他概念的示例。

这两个类非常灵活，提供了许多影响其操作方式的选项。通过理解这些选项及其方法的精确语义，你将能够充分利用它们所提供的全部功能和强大能力。本章将介绍`Pen`和`Brush`类的功能，并提供大量使用示例。

首先，我们将研究`Pen`类。具体来说，我们将探讨不同宽度的钢笔、绘制虚线的钢笔、带有箭头或其他形状线帽的钢笔，以及连接线条的不同方式。我们还将介绍`Pens`类，它提供了预定义的钢笔供你使用。然后，我们将继续研究`Brush`类。我们将探讨纹理画笔、线性渐变画笔和阴影画笔，以及`Brushes`类中的预定义画笔。



接下来，你将看到如何使用画笔（`Brush`）来创建钢笔（`Pen`）。这是一种允许你使用画笔类型的样式来执行钢笔类型操作的技术，为你能实现的效果类型提供了极大的额外灵活性。最后，我将简要说明 `Pen` 和 `Brush` 对象的实例化会如何影响应用程序的性能。

### 使用 `Pen` 对象绘图

你使用 GDI+ 的 `Pen` 类来创建自定义钢笔。在构造 `Pen` 对象时，你可以指定钢笔的 `Color` 和 `Width` 属性。实际上，`Pen` 类还提供了许多其他属性，例如 `StartCap` 和 `EndCap` 属性，它们允许你在线条的起点或终点添加形状；以及 `DashStyle` 属性，它允许你绘制虚线和点线。你可以在 `Pen` 对象实例化后的任何时间，通过更改这些属性的值来调整其行为。我们将在本节中探讨所有这些功能。

#### `Pen` 类

最简单的钢笔是宽度为 1 像素的实心钢笔。在这种情况下，你只需指定钢笔的颜色。因此，要实例化这样一支钢笔，你可以像这样使用类构造函数：`Pen p = new Pen(Color.Black);`

**39**

![Image 8](img/index-59_1.png)

**40**

第 3 章 ■ 钢笔与画笔

以下示例创建了这样一支钢笔，然后使用它从像素点 `(0, 0)` 到像素点 `(100, 100)` 绘制一条线，最后调用 `Pen` 对象的 `Dispose` 方法来释放 `Pen` 对象所使用的资源：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);
    Pen p = new Pen(Color.Black);
    g.DrawLine(p, 0, 0, 100, 100);
    p.Dispose();
}
```

图 3-1 显示了生成的线条。

**图 3-1.** *一条对角线*

> **注意** 这里的 `FillRectangle` 方法仅仅是将窗口的背景（客户矩形）涂成白色；如你所见，它使用了一个画笔来完成此操作。我加入这个操作只是为了使得渲染的示例看起来更整洁一些。我们将在本章后面详细讨论画笔。

实际上，`Pen` 类有四个构造函数：两个构造函数允许你指定一个 `Brush` 对象而不是颜色，另外两个构造函数允许你选择指定钢笔的宽度。这四个构造函数如下所示：

```
// 指定颜色，默认宽度（1px）
Pen p1 = new Pen(myColor);
// 指定颜色，指定宽度（px）
Pen p2 = new Pen(myColor, myWidth);
// 指定画笔，默认宽度（1px）
Pen p3 = new Pen(myBrush);
// 指定画笔，指定宽度（px）
Pen p4 = new Pen(myBrush, myWidth);
```

在这些代码行中，`myColor` 代表一个 `Color` 对象（以第 2 章讨论的任何方式指定），`myWidth` 是一个 `Float` 类型的值，`myBrush` 是一个 `Brush` 对象。随着本章内容的深入，你将看到所有这些构造函数的示例。我们将在本章末尾，在讨论完画笔之后，考虑使用构造函数来结合钢笔和画笔的功能（通过指定一个 `Brush` 对象）。

GDI+ 的 `Pen` 类有许多属性，为你提供了大量控制 `Pen` 对象绘制图形元素的方式。接下来，我们将介绍 `Pen` 类一些最常用的属性。

### 钢笔的宽度

首先，也是最明显需要掌握的事情，就是如何控制钢笔的宽度。在 GDI+ 中，钢笔的*宽度*与现实生活中的含义大致相同：细钢笔绘制细线，粗钢笔绘制粗线。但还有一些额外的细微差别需要考虑。

首先，让我们用宽度为 1 像素的钢笔绘制一个矩形：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);
    Pen p = new Pen(Color.Black);
    g.DrawRectangle(p, 3, 3, 8, 7);
    p.Dispose();
}
```



图 3-2 展示了生成的矩形。该矩形的左上角坐标为(3, 3)，长度为 8 像素，深度为 7 像素。

**图 3-2.** *宽度为 1 像素的画笔*

■**注意** 在本文的插图中，网格代表客户端矩形（的一部分），网格左上角的单元格代表像素点(0, 0)。

![Image 10](img/index-61_1.png)

**42**

第 3 章 ■ 画笔与画刷

如本例所示，不将画笔宽度作为参数的构造函数会创建一个宽度为 1 像素的画笔。当然，你也可以创建宽度大于 1 像素的画笔。

为此，只需使用`Pen`类的另一个构造函数。让我们重新绘制矩形，这次使用 3 像素宽的画笔：

```
Graphics g = e.Graphics;
Pen p = new Pen(Color.Black, 3);
p.Alignment = PenAlignment.Center;
g.DrawRectangle(p, 3, 3, 8, 7);
p.Dispose();
```

图 3-3 展示了这段代码的运行结果。请注意该矩形的两个特点。首先，不出所料，矩形的各边均为 3 像素宽。其次，尽管矩形的左上角定义为像素点(3, 3)，但可以看到矩形的*实际*角点位于像素点(2, 2)。这是因为画笔宽度大于 1 像素（此处为 3 像素），因此在这种情况下，与像素点(3, 3)相邻的所有像素也被绘制为黑色。

**图 3-3.** *宽度为 3 像素的画笔*

此示例使用`Pen`对象的`Alignment`属性来精确控制画笔在绘图表面上呈现其宽度的方式。它将此属性设置为`Center`，这意味着绘制形状时，画笔的*中心*线将描绘该形状。理解这一点的最佳方式是观察将`Alignment`属性值更改为`Inset`时会发生什么：

```
Graphics g = e.Graphics;
Pen p = new Pen(Color.Black, 3);
p.Alignment = PenAlignment.Inset;
g.DrawRectangle(p, 3, 3, 8, 7);
p.Dispose();
```

图 3-4 展示了结果。这次，矩形的左上角(3, 3)是最外层的点，形状的绘制方式如同画笔的*外侧*描绘了该形状（即画笔沿着形状的*内侧*运行）。

![Image 11](img/index-62_1.png)

![Image 12](img/index-62_2.png)

第 3 章 ■ 画笔与画刷

**43**

**图 3-4.** *使用 Inset 对齐方式绘制的线条*

此处使用的`PenAlignment`枚举是`System.Drawing.Drawing2D`命名空间的一部分。该枚举还有另外三个值：`Outset`、`Left`和`Right`。在我的测试中，我发现它们的工作方式与`Center`非常相似，尽管微软的文档表明每个值都有其独特的效果（`Outset`与`Inset`效果相反，而`Left`和`Right`则分别创建一种左阴影和右阴影的效果）。

最后，请注意，如果你不设置`Alignment`属性，其默认值为`Center`。

#### 虚线

对于某些应用程序，你可能需要绘制虚线。例如，如果你正在创建一个绘图程序，你可能想使用虚线来指示绘图空间中的某个对象已被选中。你有几种不同的方法可以创建虚线和虚线形状。

最简单的方法是将`Pen`对象的`DashStyle`属性设置为`DashStyle`枚举提供的值之一，如下所示：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);
    Pen p = new Pen(Color.Black, 1);
    p.DashStyle = DashStyle.Dash;
    g.DrawLine(p, 3, 3, 100, 3);
    p.Dispose();
}
```

图 3-5 展示了此代码生成的虚线。

**图 3-5.** *一条虚线*

![Image 13](img/index-63_1.png)

**44**

第 3 章 ■ 画笔与画刷

`DashStyle`枚举由`System.Drawing.Drawing2D`命名空间提供，它提供了五种预定义样式：`Solid`、`Dash`、`DashDot`、`DashDotDot`和`Dot`。以下是一个使用所有这些预定义样式的示例：

```
p.DashStyle = DashStyle.Solid;
g.DrawLine(p, 3, 2, 100, 2);
p.DashStyle = DashStyle.Dash;
g.DrawLine(p, 3, 6, 100, 6);
```



`p.DashStyle = DashStyle.DashDot;`

`g.DrawLine(p, 3, 10, 100, 10);`

`p.DashStyle = DashStyle.DashDotDot;`

`g.DrawLine(p, 3, 14, 100, 14);`

`p.DashStyle = DashStyle.Dot;`

`g.DrawLine(p, 3, 18, 100, 18);`

`p.Dispose();`

图 3-6 展示了每种样式绘制的线条。

**图 3-6.** *各种虚线和点线样式*

##### 自定义虚线

预定义的虚线样式可能很有用，但如果你在高分辨率下查看上述代码片段的结果，可能会发现很难区分它们。因此，你可能更倾向于创建自己的自定义虚线样式。你可以通过使用一个整数数组来实现，该数组描述虚线的像素长度以及它们之间的间距。示例如下：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.FillRectangle(Brushes.White, this.ClientRectangle);
    Pen p = new Pen(Color.Black, 1);

    // 以下代码创建自定义虚线模式：
    float[] f = {15, 5, 10, 5};
    p.DashPattern = f;
    g.DrawRectangle(p, 10, 10, 80, 100);
    p.Dispose();
}
```

在此示例中，虚线模式由数组 `{15, 5, 10, 5}` 指定。它使用了一个四元素数组，因此虚线模式将有一个四段循环：一段 15 像素的虚线，接着一段 5 像素的空白，然后一段 10 像素的虚线，再一段 5 像素的空白。该模式从左下角开始，如图 3-7 所示。

**图 3-7.** *一条自定义虚线*

当你为 `Pen` 对象的 `DashPattern` 属性赋值时，其 `DashStyle` 属性会自动设置为 `DashStyle.Custom`。

##### 更宽的虚线

如果笔的宽度设置为大于 1 像素的值，则每个虚线和空白的实际长度是通过将数组中指定的值乘以笔的宽度来计算的。例如，让我们尝试将之前的自定义虚线与宽度为 2 像素的笔一起使用：

```
Pen p = new Pen(Color.Black, 2);

// 以下代码创建自定义虚线模式：
float[] f = {15, 5, 10, 5};
p.DashPattern = f;
g.DrawRectangle(p, 10, 10, 80, 100);
p.Dispose();
```

现在，模式数组 `{15, 5, 10, 5}` 生成了交替的长度为 30 和 20 的虚线，它们之间由长度为 10 像素的空白分隔。通过比较图 3-8 与图 3-7 所示的结果，你可以看到这一点。

**图 3-8.** *更宽的自定义虚线*

这种行为意味着线条中的虚线和空白是相对于笔的宽度而言的。如果你正在创建一个允许用户放大和缩小绘图的绘图程序，你会希望实现这种效果。如果没有这种行为，当用户放大时，你精心设计的虚线将不会以相同的方式显示为虚线。

#### 箭头和其他线帽

你可以通过使用*线帽*来指定 GDI+ 如何装饰线条的起点和终点。在实践中，这意味着为 `Pen` 对象的 `StartCap` 和 `EndCap` 属性赋值。以下代码绘制了一条 `StartCap` 为 `LineCap.Round`、`EndCap` 为 `LineCap.ArrowAnchor` 的线条：

```
private void Form1_Paint(object sender,
    System.Windows.Forms.PaintEventArgs e)
{
    Graphics g = e.Graphics;
    g.SmoothingMode = SmoothingMode.AntiAlias;
    g.FillRectangle(Brushes.White, this.ClientRectangle);

    Pen p = new Pen(Color.Black, 10);
    p.StartCap = LineCap.Round;
    p.EndCap = LineCap.ArrowAnchor;
    g.DrawLine(p, 30, 30, 80, 30);
    p.Dispose();
}
```

请注意，当你使用宽度大于 1 像素的笔时，会获得最佳效果。此示例使用了 10 像素宽的笔，创建了非常有效的圆角端点，如下所示：

表 3-1 列出了可用的线帽及其外观。

**表 3-1.** *可用的线帽*



