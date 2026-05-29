# 八、形状和变换

Silverlight 的二维绘图支持是其许多更复杂功能的基础，如自定义绘制控件、交互式图形和动画。即使您不打算为您的应用创建定制的艺术，您也需要对 Silverlight 的绘图基础有一个坚实的理解。您将使用它来添加专业而直接的效果，如反射效果。您还需要它来增加图形的交互性，例如，使形状随着用户的动作而移动或改变。

Silverlight 支持来自 WPF 的绘图功能的惊人的大子集。在本章中，您将探索形状模型，它允许您用矩形、椭圆、直线和曲线来构造图形。您还将考虑变换和投影——可以通过缩放、旋转或倾斜来改变任何元素的视觉外观的专用对象。最后，您将看到如何将现有的矢量艺术转换为您需要的 XAML 格式，这使您可以重用现有的图形，而不是从头开始构建它们。

### 基本形状

在 Silverlight 用户界面中绘制二维图形内容的最简单方法是使用 *shapes* :表示简单线条、椭圆、矩形和多边形的专用类。从技术上讲，形状被称为绘图*原语*。您可以组合这些基本成分来创建更复杂的图形。

关于 Silverlight 中的形状，最重要的细节是它们都是从 `FrameworkElement` 派生的。因此，形状*是*元素。这有许多重要的后果:

*   *形状自己画*:你不需要管理失效和绘画过程。例如，当内容移动、页面大小调整或形状属性更改时，您不需要手动重新绘制形状。

*   *形状的组织方式与其他元素*相同:换句话说，你可以将一个形状放入你在[第三章](03.html#ch3)中学到的任何布局容器中。(画布显然是最有用的容器，因为它允许您将形状放置在特定的坐标上，这在您用多个部分构建复杂的绘图时非常重要。)

*   形状支持与其他元素相同的事件:这意味着你不需要做任何额外的工作来处理按键、鼠标移动和鼠标点击。您可以对任何元素使用相同的事件集。

Silverlight 使用了许多优化来尽可能快地绘制二维图形。例如，因为形状在复杂的绘图中经常重叠，Silverlight 使用复杂的算法来确定形状的一部分何时不可见，从而避免渲染它然后用另一个形状覆盖它的开销。

#### 形状类

每种形状都来自抽象系统。`Windows.Shapes.Shape` 类。[图 8-1](#fig_8_1) 显示了形状的继承层次。

![images](img/9781430234791_Fig08-01.jpg)

***图 8-1。**Silverlight 外形类*

如您所见，`Shape` 类派生了相对较少的一组类。直线、椭圆、矩形都很直观；折线是一系列相连的直线；多边形是由一系列相连的直线组成的闭合形状。最后，`Path` 类是一个多合一的超级功能，它可以在单个元素中组合基本形状。

尽管 `Shape` 类本身不能做任何事情，但它定义了一小组重要的属性，这些属性在[表 8-1](#tab_8_1) 中列出。

![Images](img/9781430234791_tab08-01.jpg)

![Images](img/9781430234791_tab08-01a.jpg)

#### 矩形和椭圆形

矩形和椭圆形是两种最简单的形状。若要创建任何一个，请设置熟悉的高度和宽度属性(从 `FrameworkElement` 继承)来定义形状的大小，然后设置填充或描边属性(或两者)来使形状可见。您还可以自由使用诸如 `MinHeight`、`MinWidth`、`HorizontalAlignment`、`VerticalAlignment` 和 `Margin` 等属性。

![Images](img/square.jpg) **注意**如果你没有为 `Stroke` 或 `Fill` 属性提供画笔，你的形状就不会出现。

这里有一个简单的例子，使用 `StackPanel` 在矩形上堆叠一个椭圆(见[图 8-2](#fig_8_2) ):

```xml
<StackPanel>
  <Ellipse Fill="Yellow" Stroke="Blue"
   Height="50" Width="100" Margin="5" HorizontalAlignment="Left"></Ellipse>
  <Rectangle Fill="Yellow" Stroke="Blue"
   Height="50" Width="100" Margin="5" HorizontalAlignment="Left"></Rectangle>
</StackPanel>
```

![images](img/9781430234791_Fig08-02.jpg)

***图 8-2。**两个简单的形状*

`Ellipse` 类不添加任何属性。`Rectangle` 类增加了两个:`RadiusX` 和 `RadiusY`。当设置为非零值时，这些属性允许您创建完美的圆角。

你可以认为 `RadiusX` 和 `RadiusY` 描述了一个用于填充矩形角的椭圆。例如，如果将这两个属性都设置为 10，Silverlight 将使用 10 像素宽的圆的边缘来绘制您的角。随着半径的增大，矩形的更多部分被圆角化。如果您增加的半径比半径 x 大，您的角沿左侧和右侧逐渐变圆，沿顶部和底部边缘变圆。如果增加 `RadiusX` 属性以匹配矩形的宽度，增加 `RadiusY` 以匹配其高度，最终会将矩形转换为普通的椭圆。

[图 8-3](#fig_8_3) 显示了几个圆角矩形。

![images](img/9781430234791_Fig08-03.jpg)

***图 8-3。**圆角*

#### 调整形状的大小和位置

正如你已经知道的，硬编码的尺寸通常不是创建用户界面的理想方法。它们限制了您处理动态内容的能力，并且使您的应用更难本地化为其他语言。

当你画形状时，这些问题并不总是适用。通常，您需要对形状放置进行更严格的控制。但是，在某些情况下，您可以通过比例大小调整使您的设计更加灵活。椭圆和矩形元素都有调整自身大小以填充可用空间的能力。

如果不提供 `Height` 和 `Width` 属性，形状将根据其容器调整大小。例如，您可以使用这个简化的标记来创建一个填充页面的椭圆:

```xml
<Grid>
  <Ellipse Fill="Yellow" Stroke="Blue"></Ellipse>
</Grid>
```

这里，网格包含一个按比例大小排列的行。椭圆填充整行，行填充网格，网格填充页面。

这种大小调整行为取决于 `Stretch` 属性的值(在 `Shape` 类中定义)。默认情况下，它被设置为 `Fill`，如果没有指定明确的大小，它会拉伸形状以填充其容器。表 8-2 列出了你所有的可能性。

T2】

[图 8-4](#fig_8_4) 显示了填充、均匀和均匀填充之间的区别。

![images](img/9781430234791_Fig08-04.jpg)

***图 8-4。**在网格中填充三个单元格*

通常，`Fill` 的拉伸值等同于将 `HorizontalAlignment` 和 `VerticalAlignment` 都设置为拉伸。如果您选择在形状上设置固定的宽度或高度值，就会出现这种差异。在这种情况下，将忽略 `HorizontalAlignment` 和 `VerticalAlignment` 值。但是拉伸设置仍然有一个效果:它决定你的形状内容如何在你给它的范围内调整大小。

![images](img/square.jpg) **提示**在大多数情况下，你会明确地调整一个形状的大小，或者让它伸展到合适的位置。你不能把两种方法结合起来。

到目前为止，您已经看到了如何确定矩形和椭圆的大小；但是把它们放在你想要的地方呢？Silverlight 形状使用与任何其他元素相同的布局系统。然而，一些布局容器并不合适。例如，`StackPanel`、`DockPanel` 和 `WrapPanel` 通常不是您想要的，因为它们被设计用来分隔元素。`Grid` 更灵活，因为它允许您在同一个单元格中放置任意多的元素(尽管它不允许您将它们放置在该单元格的不同部分)。理想的容器是画布，它迫使您使用附加的左、上、右和下属性来指定每个形状的坐标。这使您可以完全控制形状重叠的方式:

```xml
<Canvas>
  <Ellipse Fill="Yellow" Stroke="Blue" Canvas.Left="100" Canvas.Top="50"
    Width="100" Height="50"></Ellipse>
  <Rectangle Fill="Yellow" Stroke="Blue" Canvas.Left="30" Canvas.Top="40"
    Width="100" Height="50"></Rectangle>
</Canvas>
```

对于画布，标签的顺序很重要。在前面的例子中，矩形叠加在椭圆上，因为椭圆首先出现在列表中，所以首先被绘制(见[图 8-5](#fig_8_5) )。如果这不是您想要的，您可以重新排列标记或使用画布。将元素移动到特定层的附加属性。

![images](img/9781430234791_Fig08-05.jpg)

***图 8-5。**画布上重叠的形状*

记住，画布不需要占据整个页面。例如，没有理由不能创建一个在单元格中使用画布的网格。这为您提供了在动态、自由流动的用户界面中锁定固定的绘图逻辑位的完美方法。

#### 用视图框按比例调整形状

使用画布的唯一限制是您无法调整图形大小以适应更大或更小的窗口。这对于某些内容非常有意义（例如，当窗口扩展时，按钮通常不会改变大小），但对于其他内容就不一定了。例如，您可能创建了一个复杂的图形，希望它可以调整大小，以便利用可用空间。

在这种情况下，Silverlight 有一个简单的解决方案。如果您想将画布的精确控制与轻松调整大小结合起来，可以使用视图框。`Viewbox` 是一个简单的类，它根据您设置的拉伸行为（使用 `Stretch` 和 `StretchDirection` 属性）拉伸单个元素（在 `Child` 属性中提供）。你第一次看到它是在第三章，在那里它被用来创建一个可缩放的页面。

尽管您可以在视图框中放置一个单独的形状，但这并不能为您自然获得的行为提供任何优势。相反，当您需要包装组成绘图的一组形状时，视图框会发光。然后，将绘图的布局容器（通常是画布）放置在视图框中。

下面的例子将一个视图框放在网格的第二行。视图框获取行的完整高度和宽度。在呈现第一个自动调整大小的行后，该行会占用剩余的所有空间。下面是标记：

```xml
<Grid Margin="5">
  <Grid.RowDefinitions>
    <RowDefinition Height="Auto"></RowDefinition>
    <RowDefinition Height="*"></RowDefinition>
  </Grid.RowDefinitions>
  <TextBlock>The first row of a Grid.</TextBlock>
  <Viewbox Grid.Row="1" HorizontalAlignment="Left" >
    <Canvas Width="200" Height="150">
      <Ellipse Fill="Yellow" Stroke="Blue" Canvas.Left="10"  Canvas.Top="50"
        Width="100" Height="50" HorizontalAlignment="Left"></Ellipse>
      <Rectangle Fill="Yellow" Stroke="Blue" Canvas.Left="30"  Canvas.Top="40"
        Width="100" Height="50" HorizontalAlignment="Left"></Rectangle>
    </Canvas>
  </Viewbox>
</Grid>
```

[图 8-6](#fig_8_6) 显示了当窗口调整大小时，视图框如何自我调整。第一行不变。但是，第二行会扩展以填充额外的空间。如您所见，视图框中的形状随着页面的增长而成比例地变化。

![images](img/9781430234791_Fig08-06.jpg)

**图 8-6。** 用视图框调整大小

像所有的形状一样，`Viewbox` 有一个 `Stretch` 属性，它采用默认值 `Uniform`。然而，您可以使用[表 8-2](#tab_8_2) 中的任何其他值。您还可以通过使用 `StretchDirection` 属性获得更多的控制。默认情况下，该属性采用值 `Both`，但是您可以使用 `UpOnly` 创建可以增长但不会缩小到超出其原始大小的内容，并且可以使用 `DownOnly` 创建可以收缩但不能增长的内容。

![images](img/square.jpg) **注意** 调整形状大小时，Silverlight 会按比例调整其内部区域和边框的大小。这意味着你的形状越大，它的边界就越厚。

为了让视图框发挥它的魔力，它需要能够确定两条信息：你的内容将具有的普通大小（如果它不在视图框中）和你希望它具有的新大小。第二个细节——新尺寸——非常简单。`Viewbox` 根据其 `Stretch` 属性为内部内容提供所有可用的空间。这意味着观看框越大，内容就越多。

第一个细节——普通的非视图框大小隐含在您定义嵌套内容的方式中。在前面的示例中，画布的大小为 200×150 个单位。因此，视图框从该起始点开始缩放图像。例如，椭圆最初是 100 个单位宽，这意味着它占据了分配的画布绘图空间的一半。随着画布变大，视图框会考虑这些比例，椭圆会继续占据一半的可用空间。

但是，考虑一下如果从画布中移除宽度和高度属性会发生什么。现在，画布的大小为 0 乘 0 个单位，因此视图框不能调整它的大小，并且您的嵌套内容不会出现。（这与您自己拥有画布时得到的行为不同。这是因为即使画布的大小仍然是 0 乘 0，您的形状也可以在画布区域之外绘制。`Viewbox` 不能容忍这种错误。）

现在，考虑一下，如果您将画布包裹在网格中按比例大小排列的单元格内，并且没有指定画布的大小，会发生什么情况。如果您没有使用视图框，这种方法非常好——画布被拉伸以填充单元格，并且内部的内容是可见的。但是如果你把所有的内容都放在一个视图框中，这个策略就失败了。`Viewbox` 无法确定初始大小，因此无法适当地调整画布的大小。

您可以通过将某些形状（如矩形和椭圆形）直接放置在自动调整大小的容器（如网格）中来解决这个问题。然后，`Viewbox` 可以评估网格适合其内容所需的最小尺寸，然后将其放大以适合可用的内容。然而，在视图框中获得您真正想要的大小的最简单的方法是将您的内容包装在一个具有固定大小的元素中，无论它是画布、按钮还是其他东西。然后，这个固定大小成为视图框用于计算的初始大小。以这种方式硬编码大小不会限制布局的灵活性，因为视图框是根据可用空间及其布局容器按比例调整大小的。

### 线

线条形状表示连接一点和另一点的直线。起点和终点由四个属性设置：`X1` 和 `Y1`（用于第一个点）以及 `X2` 和 `Y2`（用于第二个点）。例如，这里有一条从（0，0）延伸到（10，100）的线：

```xml
<Line Stroke="Blue" X1="0" Y1="0" X2="10" Y2="100"></Line>
```

`Fill` 属性对线条没有影响。您必须设置 `Stroke` 属性。

您在线条中使用的坐标相对于该线所在的左上角。例如，如果将前一行放在 `StackPanel` 中，坐标（0，0）将指向 `StackPanel` 中放置该项的任何位置。它可能在页面的左上角，但很可能不是。如果 `StackPanel` 使用非零边距或者该行前面有其他元素，则该行从页面顶部向下一定距离的点（0，0）开始。

对一条线使用负坐标是完全合理的。您可以使用坐标将您的线条从分配的空间中取出，并绘制到页面的任何其他部分。这对于您目前看到的矩形和椭圆形元素是不可能的。但是，这种行为也有一个缺点：行不能使用流内容模型。这意味着没有必要在一行上设置像边距、水平对齐和垂直对齐这样的属性，因为它们没有任何作用。同样的限制也适用于折线和多边形形状。

如果在画布中放置一个 `Line` 元素，附加的位置属性（如 `Top` 和 `Left`）仍然适用。它们决定了线的起始位置。换句话说，两条线的坐标偏移了这个量。考虑这一行：

```xml
<Line Stroke="Blue" X1="0" Y1="0" X2="10" Y2="100"
  Canvas.Left="5" Canvas.Top="100"></Line>
```

它使用将画布上的点（5，100）视为（0，0）的坐标系，从（0，0）延伸到（10，100）。这使得它相当于不使用 `Top` 和 `Left` 属性的这行代码：

```xml
<Line Stroke="Blue" X1="5" Y1="100" X2="15" Y2="200"></Line>
```

在画布上画线时，是否使用位置属性取决于您。通常，你可以通过选择一个好的起点来简化你的线条画。您还可以更轻松地移动绘图的各个部分。例如，如果您在画布的特定位置绘制几条线和其他形状，最好相对于附近的点来绘制它们（通过使用相同的顶部和左侧坐标）。这样，您可以根据需要将绘图的整个部分移动到新的位置。

![images](img/square.jpg) **注意** 没有办法用直线或折线形状创建曲线。相反，你需要本章后面描述的更高级的 `Path` 类。

### 折线

`Polyline` 类允许您绘制一系列相连的直线。您可以使用 `Points` 属性提供 X 和 Y 坐标的列表。从技术上讲，`Points` 属性需要一个 `PointCollection` 对象，但是您可以在 XAML 使用基于字符串的简单语法来填充这个集合。您需要提供一个点列表，并在每个坐标之间添加一个空格或逗号。

多段线可以只有两个点。例如，这里有一条折线，它与您在本节中看到的第一条线重复，从（5，100）延伸到（15，200）：

```xml
<Polyline Stroke="Blue" Points="5 100 15 200"></Polyline>
```

为了提高可读性，在每个 X 和 Y 坐标之间使用逗号：

```xml
<Polyline Stroke="Blue" Points="5,100 15,200"></Polyline>
```

这是一条更复杂的折线，从（10，150）开始。点稳定地向右移动，在较高的 Y 值（如（50，160）和较低的 Y 值（如（70，130）之间摆动：

```xml
<Canvas>
  <Polyline Stroke="Blue" StrokeThickness="5" Points="10,150 30,140 50,160 70,130
```


90,170 110,120 130,180 150,110 170,190 190,100 210,240">

  </Polyline>

</Canvas>`

[图 8-7](#fig_8_7) 显示了最后一条线。

![images](img/9781430234791_Fig08-07.jpg)

***图 8-7。**一条有几段的线*

此时，您可能会想到，使用某种自动递增 X 和 Y 值的循环，以编程方式填充 `Points` 集合会更容易。如果您需要创建高度动态的图形，例如，根据从数据库中提取的一组数据改变其外观的图表，这是正确的。但是如果您想要构建一个固定的图形内容，您就不需要担心形状的具体坐标。相反，你(或设计师)将使用另一种工具，如表达式设计，来绘制适当的图形，然后将它们导出到 XAML。

#### 多边形

多边形实际上与折线相同。与折线类类似，多边形类也有一个 `Points` 集合，它接受一个坐标列表。唯一的区别是多边形增加了一条最后的线段连接终点和起点。您可以使用 `fill` 属性填充该形状的内部。[图 8-8](#fig_8_8) 将之前的折线显示为带有黄色填充的多边形。

`<Polygon Stroke="Blue" StrokeThickness="5" Points="10,150 30,140 50,160 70,130

90,170 110,120 130,180 150,110 170,190 190,100 210,240" Fill="Yellow">

</Polygon>`

![images](img/9781430234791_Fig08-08.jpg)

***图 8-8。**一个填充的多边形*

![Images](img/square.jpg) **注意**从技术上讲，你也可以设置折线类的填充属性。在这种情况下，折线会像多边形一样填充自身，换句话说，就像它有一条不可见的线段将最后一个点连接到第一个点。这种效果用处有限。

在线条从不交叉的简单形状中，很容易填充内部。然而，有时你有一个更复杂的多边形，不一定清楚哪些部分在形状的“内部”(应该被填充)，哪些部分在形状的外部。

例如，考虑[图 8-9](#fig_8_9) ，其中一条线与多条其他线交叉，在中心留下一个不规则区域，你可能想填充也可能不想填充。显然，您可以通过将该绘图分解为更小的形状来精确控制填充的内容。但是您可能不需要这样做。

![images](img/9781430234791_Fig08-09.jpg)

***图 8-9。**填充规则为偶数时确定填充区域*

每个多边形和折线都包含 `FillRule` 属性，该属性允许您使用 `FillRule` 枚举在两种不同的区域填充方法之间进行选择。默认情况下，`FillRule` 设置为 `EvenOdd`。为了决定是否填充某个区域，Silverlight 会计算到达形状外部必须穿过的线条数。如果这个数字是奇数，则填充该区域；如果是偶数，则该区域未被填充。在[图 8-9](#fig_8_9) 的中心区域，必须穿过两条线才能出形状，所以没有填充。

Silverlight 还支持非零填充规则，这有点复杂。本质上，对于非零值，Silverlight 遵循与 `EvenOdd` 相同的行计数过程，但是它考虑了每条线流动的方向。如果沿一个方向(比如从左到右)的行数等于沿相反方向(从右到左)的行数，则该区域不会被填充。如果这两个计数之间的差不为零，则填充该区域。在上例的形状中，如果将 `FillRule` 设置为非零值，内部区域将被填充。[图 8-10](#fig_8_10) 显示了原因。(在本例中，点按照绘制的顺序编号，箭头表示每条线的绘制方向。)

![images](img/9781430234791_Fig08-10.jpg)

***图 8-10。**当 `FillRule` 不为零时确定填充区域*

![Images](img/square.jpg) **注**如果有奇数行，两个计数之差不能为零。因此，非零填充规则总是填充至少与偶数规则一样多的空间，可能还会多一点。

非零的棘手之处在于，它的填充设置取决于*你如何*绘制形状，而不是形状看起来像什么。例如，您可以以不填充中心的方式绘制相同的形状(尽管这样做要困难得多，您可以从绘制内部区域开始，然后以相反的方向绘制外部尖峰)。

下面是画出[图 8-10](#fig_8_10) 中所示星形的标记:

`<Polygon Stroke="Blue" StrokeThickness="1" Fill="Yellow"

 Canvas.Left="10" Canvas.Top="175" FillRule="Nonzero"

 Points="15,200 68,70 110,200 0,125 135,125">

</Polygon>`

#### 线帽和线连接

当使用直线和折线元素进行绘制时，可以使用 `StrokeStartLineCap` 和 `StrokeEndLineCap` 属性选择绘制直线的起始边和结束边的方式。(这些属性对其他形状没有影响，因为这些形状是封闭的。)

通常，`StartLineCap` 和 `EndLineCap` 都设置为 `Flat`，这意味着直线立即在其最终坐标处结束。您的其他选择有圆形(使角变得柔和)、三角形(将线的两边画在一点上)和方形(以锐边结束线)。所有这些值都增加了线条的长度，它们使线条超出了原本应该结束的位置。额外的距离是线条粗细的一半。

![images](img/square.jpg) **注意**平的和方的唯一区别是，一条方边缘线延伸了这个额外的距离。在所有其他方面，优势看起来是一样的。

[图 8-11](#fig_8_11) 显示了线末端不同的线帽。

![images](img/9781430234791_Fig08-11.jpg)

***图 8-11。**线帽*

除了 `Line` 之外的所有形状类都允许您使用 `StrokeLineJoin` 属性调整它们的角的形状，该属性从 `PenLineJoin` 枚举中取值。有三种选择:默认值“斜接”使用锐边；斜角切断点边；圆圆轻轻的把它弄圆。[图 8-12](#fig_8_12) 显示了不同之处。

![images](img/9781430234791_Fig08-12.jpg)

***图 8-12。**线路连接*

当你使用粗线和小角度的斜接边缘时，尖角会延伸很长的距离。在这种情况下，您可以使用倒角或圆角来削掉拐角。或者，您可以使用 `StrokeMiterLimit` 属性，该属性会在边缘达到某个最大长度时自动斜切边缘。`StrokeMiterLimit` 是一个比率，它将用于斜接拐角的长度与线条粗细的一半进行比较。如果将此值设置为 1(默认值)，则拐角将延伸线条的一半粗细。如果将它设置为 3，则让角延伸到线条粗细的 1.5 倍。图 8-12 中的最后一行使用了一个较高的斜接限制，带有一个窄角。

#### 破折号

您可以绘制*虚线*-根据您指定的图案用空格分隔的线，而不是为形状的边框绘制无聊的实线。

当你在 Silverlight 中创建虚线时，你并不局限于特定的预设。相反，您可以通过设置 `StrokeDashArray` 属性来选择直线的实线部分的长度和断开(空白)部分的长度。例如，考虑这一行:

`<Polyline Stroke="Blue" StrokeThickness="14" StrokeDashArray="1 2"

  Points="10,30 60,0 90,40 120,10 350,10">

</Polyline>`

它的线值为 1，间隙值为 2。这些值相对于线条的粗细进行解释。因此，如果线条的粗细为 14 个像素(如本例所示)，则实线部分为 14 个像素，后面是 28 个像素的空白部分。该线在其整个长度上重复这种模式。

另一方面，如果你像这样交换这些值

`StrokeDashArray="2 1"`

你会得到一条由 28 像素的实线部分被 14 像素的空格分隔开的线。[图 8-13](#fig_8_13) 显示了两条线。你会注意到，当一条非常粗的线段落在一个角上时，它可能会不均匀地断裂。

![images](img/9781430234791_Fig08-13.jpg)

***图 8-13。**虚线*

没有理由需要坚持使用整数值。例如，这个 `StrokeDashArray` 是完全合理的:

`StrokeDashArray="5 0.2 3 0.2"`

它提供了一个更复杂的序列:一条 5×14 长的虚线，然后是一个 0.2×15 长的分隔符，接着是一条 3×14 的线和另一个 0.2×14 的分隔符。在该序列的末尾，该行从头开始重复该模式。

如果为 `StrokeDashArray` 提供奇数个值，会发生有趣的事情。以这个为例:

`StrokeDashArray="3 0.5 2"`

绘制此线时，Silverlight 以 3 倍粗细的线开始，后面是 0.5 倍粗细的空格，再后面是 2 倍粗细的线。但当它重复这个模式时，它以一个间隙开始，这意味着你得到一个 3 倍厚度的空间，然后是一条 0.5 倍厚度的线，以此类推。实质上，虚线在线段和空格之间交替变换其图案。


如果想从模式的中间开始，可以使用`StrokeDashOffset`属性，它是一个从 0 开始的索引号，指向`StrokeDashArray`中的一个值。例如，如果在前面的示例中将`StrokeDashOffset`设置为 1，则该行以 0.5 倍厚度的空格开始。将其设置为 2，线条以 2 倍厚度的线段开始。

最后，您可以控制如何封闭线的断裂边。通常，边是直的，但是您可以将`StrokeDashCap`设置为您在上一节中考虑的斜角、正方形和三角形值。请记住，所有这些设置会将一半的线条粗细添加到您的虚线末端。如果你不考虑这一点，你可能会得到一个又一个重叠的破折号。解决方法是增加额外的空间来补偿。

![images](img/square.jpg) **提示**当您对线条(不是形状)使用`StrokeDashCap`属性时，最好将`StartLineCap`和`EndLineCap`设置为相同的值。这使得线条看起来很一致。

### 路径和几何图形

到目前为止，您已经看到了许多从`Shape`派生的类，包括矩形、椭圆、直线、多边形和折线。然而，有一个形状派生类您还没有考虑到，它是迄今为止最强大的。`Path`类能够包含任何简单的形状、形状组以及更复杂的成分，如曲线。

`Path`类包含一个属性`Data`，该属性接受一个几何对象，该对象定义了路径包含的形状。您不能直接创建几何体对象，因为它是一个抽象类。相反，你需要使用[表 8-3](#tab_8_3) 中列出的一个派生类。所有这些类都可以在系统中找到。`Windows.Media`命名空间

![Images](img/9781430234791_tab08-03.jpg)

![Images](img/9781430234791_tab08-03a.jpg)

![Images](img/square.jpg) **注意** Silverlight 不包括 WPF 支持的所有几何类。值得注意的是缺少`CombinedGeometry`类，该类允许两个几何图形融合在一起(尽管可以用更强大的`PathGeometry`类复制这种效果)。还缺少`StreamGeometry`，它提供了`PathGeometry`的轻量级只读等价物。

你可能想知道路径和几何的区别。几何图形*定义了*一个形状。一条路径允许你*绘制*形状。因此，`Geometry`对象定义了形状的坐标和大小等细节，而`Path`对象提供了用于绘制形状的笔触和填充画笔。`Path`类还包括它从`UIElement`基础设施继承的特性，比如鼠标和键盘处理。

在接下来的部分中，您将探索从几何中派生的所有类。

#### 直线、矩形和椭圆几何图形

`LineGeometry`、`RectangleGeometry`和`EllipseGeometry`类直接映射到您在本章第一部分中了解到的线条、矩形和椭圆形状。例如，您可以转换使用`Rectangle`元素的标记

```xml
<Rectangle Fill="Yellow" Stroke="Blue"
  Width="100" Height="50"></Rectangle>
```

添加到使用`Path`元素的标记:

```xml
<Path Fill="Yellow" Stroke="Blue">
  <Path.Data>
    <RectangleGeometry Rect="0,0 100,50"></RectangleGeometry>
  </Path.Data>
</Path>
```

唯一真正的区别是矩形形状采用高度和宽度值，而`RectangleGeometry`采用四个数字来描述矩形的大小*和*位置。前两个数字描述左上角所在的 X 和 Y 坐标点，后两个数字设置矩形的宽度和高度。您可以从(0，0)开始矩形，以获得与普通矩形元素相同的效果，或者您可以使用不同的值偏移矩形。`RectangleGeometry`类还包括`RadiusX`和`RadiusY`属性，允许您圆角(如前所述)。

同样，您可以转换下面的代码行

```xml
<Line Stroke="Blue" X1="0" Y1="0" X2="10" Y2="100"></Line>
```

对于此线几何:

```xml
<Path Stroke="Blue">
  <Path.Data>
    <LineGeometry StartPoint="0,0" EndPoint="10,100"></LineGeometry>
  </Path.Data>
</Path>
```

你可以转换这个椭圆

```xml
<Ellipse Fill="Yellow" Stroke="Blue" Width="100" Height="50"></Ellipse>
```

对于这个椭圆几何:

```xml
<Path Fill="Yellow" Stroke="Blue">
  <Path.Data>
    <EllipseGeometry RadiusX="50" RadiusY="25" Center="50,25"></EllipseGeometry>
  </Path.Data>
</Path>
```

请注意，这两个半径值是宽度和高度值的一半。还可以使用`Center`属性来偏移椭圆的位置。在此示例中，中心位于椭圆边界框的正中间，因此它的绘制方式与椭圆形状完全相同。

总的来说，这些简单的几何图形与相应的形状工作方式相同。你得到了额外的能力来抵消矩形和椭圆形；但是，如果您将形状放在画布上，这就没有必要了，画布已经让您能够将形状放置在特定的位置。如果这是您对几何图形所能做的全部工作，您可能就不会费心使用`Path`元素了。当您决定在同一路径中组合多个几何体时，以及当您逐步处理更复杂的曲线时，就会出现差异，如以下部分所述。

#### 组合形状与几何组

组合几何图形最简单的方法是使用`GeometryGroup`并将其他几何图形派生的对象嵌套在其中。下面是一个将椭圆放在正方形旁边的示例:

```xml
<Path Fill="Yellow" Stroke="Blue" Margin="5" Canvas.Top="10" Canvas.Left="10">
  <Path.Data>
    <GeometryGroup>
      <RectangleGeometry Rect="0,0 100,100"></RectangleGeometry>
      <EllipseGeometry Center="150,50" RadiusX="35" RadiusY="25"></EllipseGeometry>
    </GeometryGroup>
  </Path.Data>
</Path>
```

该标记的效果与提供两个路径元素相同，一个使用`RectangleGeometry`，一个使用`EllipseGeometry`(这与使用矩形和椭圆形状相同)。然而，这种方法有一个优点:用一个元素(路径)代替了两个元素(矩形和椭圆形)，这意味着减少了用户界面的开销。一般来说，使用较少元素和更复杂几何图形的页面比使用大量元素和更简单几何图形的页面执行得更快。这种效果在只有几十个形状的页面中并不明显，但在需要成百上千个形状的页面中可能会变得很明显。

当然，在单个`Path`元素中组合几何图形也有一个缺点:您不能单独执行不同形状的事件处理。相反，`Path`元素触发所有鼠标事件。虽然 Silverlight 提供了一种方法来执行命中测试，以确定某个点是否在元素上(通过内置于所有元素中的`HitTest()`方法)，但它不包括命中测试几何的方法。

但是，即使在组合几何体时，您仍然能够独立操作嵌套的`RectangleGeometry`和`EllipseGeometry`对象。例如，每个几何图形都提供了一个变换属性，您可以设置该属性来拉伸、倾斜或旋转路径的该部分。

![images](img/square.jpg) **注意**与 WPF 不同，Silverlight 不允许你使用一个以上的路径来重用一个几何体对象。如果两个对象共享相同的几何体，则必须为每个对象创建不同的副本。

当图形相交时，几何组变得更加有趣。`GeometryGroup`不是将您的绘图视为实心形状的组合，而是使用其`FillRule`属性(如前所述，该属性可以是奇数或非零)来决定要填充的形状。考虑一下，如果像这样修改前面显示的标记，将椭圆放在正方形上，会发生什么情况:

```xml
<Path Fill="Yellow" Stroke="Blue" Margin="5" Canvas.Top="10" Canvas.Left="10">
  <Path.Data>
    <GeometryGroup>
      <RectangleGeometry Rect="0,0 100,100"></RectangleGeometry>
      <EllipseGeometry Center="50,50" RadiusX="35" RadiusY="25"></EllipseGeometry>
    </GeometryGroup>
  </Path.Data>
</Path>
```

该标记创建了一个带有椭圆形孔洞的正方形。如果将`FillRule`更改为非零值，将在实心矩形上得到实心椭圆，两者都具有相同的黄色填充。

您可以通过在正方形上叠加一个白色填充的椭圆来创建“带孔的正方形”效果。但是，如果下面有内容，`GeometryGroup` 类会变得更有用，这在复杂的绘图中很典型。因为椭圆被视为形状中的一个洞(而不是具有不同填充的另一个形状)，所以它下面的任何内容都会显示出来。例如，考虑一下，如果通过将这行文本放在标记中的路径之前，将其添加到带孔正方形的后面，会发生什么情况:

```
<TextBlock Canvas.Top="50" Canvas.Left="20" FontSize="25" FontWeight="Bold">
  Hello There</TextBlock>
```

现在，你得到了如图 8-14 所示的结果。

![images](img/9781430234791_Fig08-14.jpg)

**图 8-14。** 正文下一条路径

#### 带有路径几何图形的曲线和直线

路径几何是几何的超级力量。它可以画出其他几何图形所能画出的任何东西，甚至更多。唯一的缺点是语法更长(也更复杂)。

每个 `PathGeometry` 对象都是由一个或多个 `PathFigure` 对象(存储在 `PathGeometry` 中)构建的。人物集合)。路径图是一组连续的连接的直线和曲线，可以是闭合的，也可以是开放的。您可以根据需要提供任意多的线段，每个线段都从上一个线段的末端继续。如果图形中最后一条线的终点连接到第一条线的起点，则图形是闭合的。

`PathFigure` 类有四个关键属性，如[表 8-4](#tab_8_4) 所述。

![Images](img/9781430234791_tab08-04.jpg)

到目前为止，这听起来很简单。路径图是一种形状，使用由许多线段组成的连续线绘制。然而，诀窍在于有几种类型的段，所有的都是从 `PathSegment` 类派生的。有些很简单，像 `LineSegment`，画一条直线。其他的，像 `BezierSegment`，绘制曲线，相应地更复杂。

你可以自由混搭不同的片段，打造你的身材。[表 8-5](#tab_8_5) 列出了您可以使用的分段等级。

![Images](img/9781430234791_tab08-05.jpg)

##### 直线

使用 `LineSegment` 和 `PathGeometry` 类很容易创建简单的线。设置起点，并为线的每个部分添加一个线段。线段。点属性标识每个线段的终点。

例如，下面的标记从(10，100)开始，画一条直线到(100，100)，然后从该点到(100，50)画一条直线。因为路径图。`IsClosed` 属性设置为 `true`，则最后一条线段会添加从(100，50)到(10，100)的连接。最终结果是一个直角三角形:

```
<Path Stroke="Blue">
  <Path.Data>
    <PathGeometry>
      <PathFigure IsClosed="True" StartPoint="10,100">
        <LineSegment Point="100,100" />
        <LineSegment Point="100,50" />
      </PathFigure>
    </PathGeometry>
  </Path.Data>
</Path>
```

Silverlight 允许你在代码中操作数字。例如，您可以添加或移除路径段，或者通过修改现有线段或更改形状的起点来动态扭曲形状。你甚至可以使用动画来平滑和渐进地修改路径上的点，如第 10 章所述。

![images](img/square.jpg) **注意** 记住，每个 `PathGeometry` 对象可以包含无限个 `PathFigure` 对象。这意味着您可以创建几个单独的开放或封闭的图形，它们都被视为同一路径的一部分。

##### 弧

弧线比直线更有趣一点。使用弧段确定线的终点。点属性，就像处理线段一样。但是，路径图绘制了一条从起点(或前一段的终点)到圆弧终点的曲线。这条弯曲的连接线实际上是椭圆边缘的一部分。

显然，终点不足以绘制圆弧，因为许多曲线(一些平缓，一些更极端)可以连接两个点。您还需要指出用于绘制圆弧的假想椭圆的大小。使用弧段可以做到这一点。`Size` 属性，该属性提供椭圆的 X 半径和 Y 半径。假想的椭圆越大，其边缘弯曲得越平缓。

![images](img/square.jpg) **注意** 对于任意两点，椭圆都有一个实际的最大和最小尺寸。当您创建的椭圆太大，以至于您正在绘制的线段看起来很直时，就会出现最大值。增加尺寸超过这一点没有影响。当椭圆足够小以至于一个完整的半圆连接两点时，最小值出现。缩小尺寸超过这个点也没有效果。

下面是一个创建如图 8-15 所示的柔和弧线的例子:

```
<Path Stroke="Blue" StrokeThickness="3">
  <Path.Data>
    <PathGeometry>
      <PathFigure IsClosed="False" StartPoint="10,100">
        <ArcSegment Point="250,150" Size="200,300" />
      </PathFigure>
    </PathGeometry>
  </Path.Data>
</Path>
```

![images](img/9781430234791_Fig08-15.jpg)

**图 8-15。** 一个简单的弧线

到目前为止，弧线听起来很简单。但是事实证明，即使有了起点和终点以及椭圆的大小，您仍然没有明确绘制圆弧所需的所有信息。在前面的例子中，您依赖于两个默认值，这两个值可能不符合您的喜好。

为了理解这个问题，您需要考虑一条弧连接相同两点的其他方式。如果你画一个椭圆上的两点，很明显你可以用两种方式连接它们:绕短边或绕长边。[图 8-16](#fig_8_16) 说明了。

![images](img/9781430234791_Fig08-16.jpg)

**图 8-16。** 沿着椭圆描绘曲线的两种方式

你使用弧线段设置方向。`IsLargeArc` 属性，可以是 `true` 或 `false`。默认值为 `false`，这意味着您将获得两个弧中较短的一个。

即使在你设置了方向之后，还有一个不明确的地方:椭圆的位置。例如，假设您使用最短的弧线绘制了一条连接左侧点和右侧点的弧线。连接这两点的曲线可以向下拉伸，然后向上(如图 8-15 中的[所示)，或者可以翻转，使其向上弯曲，然后向下弯曲。您得到的弧取决于您在弧和弧段中定义两点的顺序。`SweepDirection` 属性，可以是逆时针(默认)或顺时针。](#fig_8_15)[图 8-17](#fig_8_17) 显示了不同之处。

![images](img/9781430234791_Fig08-17.jpg)

**图 8-17。** 翻转曲线的两种方式

##### 贝塞尔曲线

贝塞尔曲线使用一个复杂的数学公式连接两条线段，该公式结合了两个*控制点*来决定曲线的形状。贝塞尔曲线是几乎所有矢量绘图应用的组成部分，因为它们非常灵活。仅使用一个起点、一个终点和两个控制点，您就可以创建多种多样的平滑曲线(包括循环)。[图 8-18](#fig_8_18) 显示了一条经典的贝塞尔曲线。两个小圆圈表示控制点，一条虚线将每个控制点连接到它影响最大的线的末端。

![images](img/9781430234791_Fig08-18.jpg)

**图 8-18。** 贝塞尔曲线

即使不理解数学基础，也很容易理解贝塞尔曲线是如何工作的。本质上，这两个控制点完成了所有的魔术。它们以两种方式影响曲线:

*   在起始点，贝塞尔曲线与连接它和第一个控制点的直线平行。在终点，曲线与连接它和终点的直线平行。(在两者之间，它弯曲。)

*   曲率由到两个控制点的距离决定。如果一个控制点离得更远，它会施加更大的“拉力”

要在标记中定义贝塞尔曲线，需要提供三个点。前两点(`BezierSegment`。点 1 和 `BezierSegment`。点 2)是控制点。第三点(`BezierSegment`。点 3)是曲线的终点。和往常一样，起点是路径的起点或前一段停止的地方。

图 8-18 所示的例子包括三个独立的组件，每个组件使用不同的笔划，因此需要一个独立的路径元素。第一条路径创建曲线，第二条添加虚线，第三条应用指示控制点的圆。下面是完整的标记:

```
<Canvas>
  <Path Stroke="Blue" StrokeThickness="5" Canvas.Top="20">
    <Path.Data>
      <PathGeometry>
        <PathFigure StartPoint="10,10">
          <BezierSegment Point1="130,30" Point2="40,140"
           Point3="150,150"></BezierSegment>
        </PathFigure>
      </PathGeometry>
    </Path.Data>
  </Path>
```


`<Path Stroke="Green" StrokeThickness="2" StrokeDashArray="5 2" Canvas.Top="20">`

`<Path.Data>`

`<GeometryGroup>`

`<LineGeometry StartPoint="10,10" EndPoint="130,30"></LineGeometry>`

`<LineGeometry StartPoint="40,140" EndPoint="150,150"></LineGeometry>`

`</GeometryGroup>`

`</Path.Data>`

`</Path>`

`<Path Fill="Red" Stroke="Red" StrokeThickness="8" Canvas.Top="20">`

`<Path.Data>`

`<GeometryGroup>`

`<EllipseGeometry Center="130,30"></EllipseGeometry>`

`<EllipseGeometry Center="40,140"></EllipseGeometry>`

`</GeometryGroup>`

`</Path.Data>`

`</Path>`

`</Canvas>`

试图编码贝塞尔路径是一个费时费力的反复试验计算机编码的配方。你更有可能在一个专门的绘图程序中绘制你的曲线(和许多其他图形元素),这个程序有导出到 XAML 的功能或微软表达式混合。

![images](img/square.jpg) **提示**要了解更多关于贝塞尔曲线的算法，你可以在`[http://en.wikipedia.org/wiki/Bezier_curve](http://en.wikipedia.org/wiki/Bezier_curve)`阅读维基百科关于这个主题的文章。

#### 几何迷你语言

到目前为止，您看到的几何图形相对简洁，只有几个点。更复杂的几何图形在概念上是相同的，但可能很容易需要数百段。在复杂的路径中定义每一条直线、弧线和曲线是极其冗长和不必要的——毕竟，复杂的路径很可能是由设计工具生成的，而不是手写的，所以标记的清晰度并不那么重要。考虑到这一点，Silverlight 的创建者添加了一种更简洁的替代语法来定义几何图形，让您可以用更少的标记来表示详细的图形。这种语法通常被描述为*几何* *小型语言*(有时也称为*路径小型语言*，因为它与路径元素一起应用)。

要理解迷你语言，您需要认识到它本质上是一个包含一系列命令的长字符串。这些命令由类型转换器读取，然后创建相应的几何图形。每个命令都是一个字母，后面可以有几个由空格分隔的数字信息(如 X 和 Y 坐标)。每个命令也与前一个命令用空格隔开。

例如，先前您使用具有两条线段的闭合路径创建了一个基本三角形。下面是成功的标记:

```
<Path Stroke="Blue">
  <Path.Data>
    <PathGeometry>
      <PathFigure IsClosed="True" StartPoint="10,100">
        <LineSegment Point="100,100" />
        <LineSegment Point="100,50" />
      </PathFigure>
    </PathGeometry>
  </Path.Data>
</Path>
```

要使用迷你语言复制这个图形，您可以这样写:

`<Path Stroke="Blue" Data="M 10,100 L 100,100 L 100,50 Z"/>`

该路径使用一系列四个命令。第一个命令(`M`)创建 `PathFigure` 元素，并将起点设置为(10，100)。以下两个命令(`L`)创建线段。最后一个命令(`Z`)结束 `PathFigure` 并将 `IsClosed` 属性设置为 true。该字符串中的逗号是可选的，命令及其参数之间的空格也是可选的，但是相邻的参数和命令之间必须至少留一个空格。这意味着您可以将语法进一步简化为可读性更差的形式:

`<Path Stroke="Blue" Data="M10 100 L100 100 L100 50 Z"/>`

几何迷你语言很容易掌握。它使用相当少的一组命令，详见[表 8-6](#tab_8_6) 。参数以斜体显示。

![Images](img/9781430234791_tab08-06.jpg)

![Images](img/9781430234791_tab08-06a.jpg)

![Images](img/square.jpg) **提示**几何迷你语言又提供了一个窍门。如果希望相对于前一点而不是使用绝对坐标来计算命令的参数，可以使用小写的命令。

#### 用几何图形裁剪

如你所见，几何图形是创建形状的最有力的方法。但是，几何不限于 `Path` 元素。它们也可以用在任何需要提供形状的抽象定义的地方(而不是在页面上画一个真实的、具体的形状)。

几何图形还用于设置 `Clip` 属性，该属性由所有元素提供。`Clip` 属性允许您约束元素的外部边界以适合特定的几何图形。您可以使用 `Clip` 属性创建许多奇特的效果。虽然 `Clip` 属性通常用于修剪图像元素中的图像内容，但是您可以对任何元素使用该属性。唯一的限制是，如果你想看到任何东西，你需要一个封闭的几何图形——单独的曲线和线段没有多大用处。

下面的示例使用相同的几何剪辑两个元素:一个包含位图的图像元素和一个标准按钮元素。[图 8-19](#fig_8_19) 显示了结果。

![images](img/9781430234791_Fig08-19.jpg)

***图 8-19。**裁剪两个元素*

下面是这个例子的标记:

```
<Grid>
  <Grid.ColumnDefinitions>
    <ColumnDefinition></ColumnDefinition>
    <ColumnDefinition></ColumnDefinition>
  </Grid.ColumnDefinitions>
  <Button Content="A button">
    <Button.Clip>
      <GeometryGroup FillRule="Nonzero">
        <EllipseGeometry RadiusX="75" RadiusY="50" Center="100,150" />
        <EllipseGeometry RadiusX="100" RadiusY="25" Center="200,150" />
        <EllipseGeometry RadiusX="75" RadiusY="130" Center="140,140" />
      </GeometryGroup>
    </Button.Clip>
  </Button>
  <Image Grid.Column="1" Stretch="None" Source="creek.jpg">
    <Image.Clip>
      <GeometryGroup FillRule="Nonzero">
        <EllipseGeometry RadiusX="75" RadiusY="50" Center="100,150" />
        <EllipseGeometry RadiusX="100" RadiusY="25" Center="200,150" />
        <EllipseGeometry RadiusX="75" RadiusY="130" Center="140,140" />
      </GeometryGroup>
    </Image.Clip>
  </Image>
</Grid>
```

您设置的剪辑不考虑元素的大小。在本例中，这意味着如果按钮被放大，剪辑区域将保持在相同的位置，并显示按钮的不同部分。

### 变换

许多绘图任务可以通过使用*变换*来简化，这是一种通过秘密移动其使用的坐标系来改变形状或元素绘制方式的对象。在 Silverlight 中，转换由从 MustInherit 抽象系统派生的类表示。`Windows.Media.Transform` 类，如[表 8-7](#tab_8_7) 中所列。

![Images](img/9781430234791_tab08-07.jpg)

![Images](img/9781430234791_tab08-07a.jpg)


从技术上讲，所有的变换都使用矩阵数学来改变你的形状的坐标。但是使用预构建的转换类——`translate transform`、`RotateTransform`、`ScaleTransform`、`skew transform`——比使用`MatrixTransform`并尝试为您想要执行的操作计算出正确的矩阵要简单得多。当您使用`CompositeTransform`或`TransformGroup`执行一系列转换时，Silverlight 会将您的转换融合到单个`MatrixTransform`中，从而确保最佳性能。

![images](img/square.jpg) **注意**所有的转换都支持自动变更通知。如果您更改形状中正在使用的变换，形状会立即自行重绘。

转换是那些古怪的概念之一，在各种不同的上下文中非常有用。一些例子包括如下:

*   *调整形状角度*:使用`RotateTransform`，你可以转动你的坐标系来更容易地创建某些形状。

*   *重复一个形状*:很多图纸都是在几个不同的地方用一个相似的形状做出来的。使用变换，您可以选取一个形状，然后移动它、旋转它、调整它的大小等等。

![Images](img/square.jpg) **提示**要在多个地方使用同一个形状，您需要在标记中复制该形状(这并不理想)，使用代码(以编程方式创建该形状)，或者使用路径形状。正如您在本章前面所学的，路径形状接受几何对象，并且您可以将几何对象存储为资源，以便它可以在整个标记中重用。

*   *动态效果和动画*:在变换的帮助下，你可以创建许多复杂的效果，比如旋转一个形状，将它从一个地方移动到另一个地方，以及动态地扭曲它。

在第 10 章中，你将使用变换来构建强大的动画。但是现在，您将通过考虑如何将基本变换应用到普通形状来快速了解变换是如何工作的。

#### 变换形状

若要变换形状，请将`RenderTransform`属性指定给要使用的变换对象。根据你使用的变换对象，你需要填充不同的属性来配置它，详见[表 8-7](#tab_8_7) 。

例如，如果您正在旋转一个形状，您需要使用旋转变换并提供以度为单位的角度。下面是一个将矩形旋转 25 度的示例:

```
<Rectangle Width="80" Height="10" Stroke="Blue" Fill="Yellow"
  Canvas.Left="100" Canvas.Top="100">
  <Rectangle.RenderTransform>
    <RotateTransform Angle="25" />
  </Rectangle.RenderTransform>
</Rectangle>
```

以这种方式旋转形状时，会围绕形状的原点(左上角)旋转形状。[图 8-20](#fig_8_20) 显示了旋转同一个正方形 25 度、50 度、75 度，然后 100 度。

![images](img/9781430234791_Fig08-20.jpg)

***图 8-20。**旋转矩形四次*

有时，您会想要围绕不同的点旋转形状。`RotateTransform`与许多其他转换类一样，提供了一个`CenterX`属性和一个`CenterY`属性。您可以使用这些属性来指示应该围绕其执行旋转的中心点。下面是一个使用这种方法绕中心点旋转 25 度的矩形:

```
<Rectangle Width="80" Height="10" Stroke="Blue" Fill="Yellow"
  Canvas.Left="100" Canvas.Top="100">
  <Rectangle.RenderTransform>
    <RotateTransform Angle="25" CenterX="45" CenterY="5" />
  </Rectangle.RenderTransform>
</Rectangle>
```

[图 8-21](#fig_8_21) 显示了执行与[图 9-9](09.html#fig_9_9) 相同的旋转顺序的结果，但是是围绕指定的中心点。

![images](img/9781430234791_Fig08-21.jpg)

***图 8-21。**围绕中间旋转一个矩形*

使用`RotateTransform`的`CenterX`和`CenterY`属性有明显的限制。这些属性是使用绝对坐标定义的，这意味着您需要知道内容的准确中心点。如果您正在显示动态内容(例如，不同尺寸的图片或可以调整大小的元素)，这会带来一个问题。幸运的是，Silverlight 有一个带有`RenderTransformOrigin`属性的解决方案，所有形状都支持该属性。此属性使用在两个维度上从 0 延伸到 1 的比例坐标系来设置中心点。换句话说，点(0，0)被指定为左上角,( 1，1)是右下角。(如果形状区域不是正方形，坐标系会相应地拉伸。)

在`RenderTransformOrigin`属性的帮助下，您可以使用如下标记围绕任意形状的中心点旋转该形状:

```
<Rectangle Width="80" Height="10" Stroke="Blue" Fill="Yellow"
  Canvas.Left="100" Canvas.Top="100" RenderTransformOrigin="0.5,0.5">
  <Rectangle.RenderTransform>
    <RotateTransform Angle="25" />
  </Rectangle.RenderTransform>
</Rectangle>
```

这是因为点(0.5，0.5)指定了形状的中心，而不管其大小。实际上，`RenderTransformOrigin`通常比`CenterX`和`CenterY`属性更有用，尽管您可以根据需要使用其中一个(或两个)属性。

![images](img/square.jpg) **提示**在设置`RenderTransformOrigin`属性时，可以使用大于 1 或小于 0 的值来指定出现在形状边界框外的点。例如，您可以将此技术与`RotateTransform`一起使用，以围绕非常远的点(如(5，5 ))的大圆弧旋转形状。

#### 转换和布局容器

`RenderTransform`和`RenderTransformOrigin`属性不限于形状。`Shape`类从`UIElement`类继承它们，这意味着所有 Silverlight 元素都支持它们，包括按钮、文本框、`TextBlock`充满内容的整个布局容器；等等。令人惊讶的是，您可以旋转、倾斜和缩放 Silverlight 用户界面的任何部分(尽管在大多数情况下您不应该这样做)。

请务必注意，当您对布局容器中的元素应用转换时，转换是在布局之后执行的。对于使用基于坐标的布局的简单画布，这种区别不起作用。但是对于其他布局容器，基于其他元素的位置和大小相对于定位元素*，效果很重要。例如，考虑[图 8-22](#fig_8_22) ，它显示了一个包含旋转按钮的`StackPanel`。在这里，`StackPanel`布局两个按钮，就像第一个按钮正常放置一样，旋转就发生在按钮呈现之前。因此，旋转后的按钮会与下方的按钮重叠。*

![images](img/9781430234791_Fig08-22.jpg)

***图 8-22。**旋转按钮*

WPF 还能够使用布局转换，这是在布局通过之前应用的。这意味着布局容器在定位其他元素时使用元素的转换尺寸。然而，Silverlight 不提供这种能力。

![images](img/square.jpg) **提示**你也可以使用变换来改变各种各样的 Silverlight 元素，比如笔刷、几何图形和剪辑区域。

#### 一种反射效果

变换对于应用多种类型的效果非常重要。一个例子是反射效果，如[图 8-23](#fig_8_23) 所示。

![images](img/9781430234791_Fig08-23.jpg)

***图 8-23。**一种反射效果*

要在 Silverlight 中创建反射效果，首先要显式复制将使用该效果的内容。例如，要创建如图 8-23 所示的反射，你需要从两个相同的图像元素开始——一个显示原始图像，另一个显示反射的副本:

```
<Grid x:Name="LayoutRoot" Background="White">
  <Grid.RowDefinitions>
    <RowDefinition></RowDefinition>
    <RowDefinition></RowDefinition>
  </Grid.RowDefinitions>
  <Image Grid.Row="0" Source="harpsichord.jpg"></Image>
  <Image Grid.Row="1" Source="harpsichord.jpg"></Image>
</Grid>
```

因为这种技术迫使你复制你的内容，所以给控件添加反射效果通常是不实际的。但是有可能在`VideoBrush`类的帮助下创建一个现场视频回放的反射，这在第 12 章中有描述。

第二步是修改内容的副本，使它看起来更像一个反射。要实现这一点，您需要结合使用两种成分——一种是变换，它将图像翻转到位，另一种是不透明蒙版，它会使图像逐渐淡出视线。

```xml
<Image Grid.Row="1" Source="harpsichord.jpg" RenderTransformOrigin="0,0.4">
  <Image.RenderTransform>
    <ScaleTransform ScaleY="-0.8"></ScaleTransform>
  </Image.RenderTransform>
  <Image.OpacityMask>
    <LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
      <GradientStop Offset="0" Color="Transparent"></GradientStop>
      <GradientStop Offset="1" Color="#44000000"></GradientStop>
    </LinearGradientBrush>
  </Image.OpacityMask>
</Image>
```

这里，`ScaleTransform` 通过对 `ScaleY` 使用负值来翻转图像。要水平翻转图像，可以使用–1。使用分数值(在这种情况下为–0.8)会同时翻转图像并压缩它，因此它比原始图像短。要确保翻转的副本出现在正确的位置，您必须准确定位它(使用类似画布的布局容器)或使用 `RenderTransformOrigin` 属性，如下例所示。这里，图像围绕点(0，0.4)翻转。换句话说，它保持相同的左对齐(x = 0)，但向下移动(y = 0.4)。本质上，它是围绕一条比图像中点高一点的假想水平线翻转的。

此示例使用一个 `LinearGradientBrush`，它在完全透明的颜色和部分透明的颜色之间渐变，以使反射的内容更加渐变。因为图像是上下颠倒的，所以您必须以相反的顺序定义渐变光圈。

### 透视变换

Silverlight 不包含真正的三维绘图工具包。然而，它有一个叫做透视变换的特性，可以让你模拟一个三维表面。与普通变换非常相似，透视变换采用现有元素并操纵其视觉外观。但是通过透视变换，元素看起来像是在三维表面上。

透视变换可以派上用场，但它们离真正的三维还有很长的路要走。首先，也是最明显的，它们只给你一个单一的形状，本质上是一个扁平的矩形平面，就像一张纸，你可以在上面放置元素，然后将它们倾斜远离观众。相比之下，真正的三维框架允许你将微小的三角形融合在一起，构建更复杂的表面，从立方体和多面体到球体和整个地形图。真正的三维框架也使用复杂的数学来计算适当的光照和阴影，确定什么形状遮挡了其他形状，等等。(举个例子，想想 Silverlight 的老大哥，WPF，它有丰富的 3d 支持。)

![images](img/square.jpg) **注意**底线是这样的——如果你正在寻找一些技巧来创建一些 3d 视觉糖果，而不需要努力工作，你会喜欢 Silverlight 的透视变换功能。(透视变换在与动画结合时特别有用，你会在[第 10 章](10.html#ch10)中看到。)但如果你希望有一个全面的框架来模拟 3d 世界，你会非常失望。

就像 Silverlight 包含了一个抽象的 `Transform` 类，所有的转换都是从这个类派生出来的，它使用了一个抽象系统。所有投影从中派生的 `Windows.Media.Projection` 类。目前，Silverlight 只包括两个投影:您将在本章中使用的实用的 `PlaneProjection` 和复杂得多的 `Matrix3DProjection`，后者适合那些喜欢使用重型数学来构造和操作 3D 矩阵的人。`Matrix3DProjection` 超出了本书的范围。然而，如果你想试验它并探索底层数学，Charles Petzold 提供了一个很好的两部分介绍，在`http://tinyurl.com/m29v3q`和`http://tinyurl.com/laalp6`有示例代码。

#### 平面投影类

平面投影给你两个互补的能力。首先，您可以围绕 x 轴(左右)、y 轴(上下)或 z 轴(看起来像普通的旋转变换)旋转三维平面。[图 8-24](#fig_8_24) 显示了不同之处，围绕三个不同的轴旋转 45 度。

![images](img/9781430234791_Fig08-24.jpg)

***图 8-24。**用平面投影类旋转*

在[图 8-24](#fig_8_24) 中，图片围绕其中心点旋转。但是，通过设置 `CenterOfRotationX` 属性，可以明确选择围绕不同的点旋转元素。以下是如何:

*   对于 x 轴旋转，使用 `RotationX` 控制旋转量(从 0 到 360 度的角度)。使用 `CenterOfRotationX` 以相对方式设置中心点的 x 坐标，其中 0 为最左侧，1 为最右侧，0.5 为中间点(默认)。

*   对于 y 轴旋转，使用 `RotationY` 设置旋转角度。使用 `CenterOfRotationY` 设置中心点的 y 坐标，其中 0 为顶部，1 为底部，0.5 为中部(默认)。

*   对于 z 轴旋转，使用 `RotationZ` 设置旋转角度。使用 `CenterOfRotationZ` 设置中心点的 z 坐标，其中 0 是中间(默认)，正数在元素前面，负数在元素后面。

在许多情况下，旋转属性将是您想要使用的 `PlaneProjection` 的唯一部分。但是，您也可以向任何方向移动元素。有两种方法可以移动它:

*   使用 `GlobalOffsetX`、`GlobalOffsetY` 和 `GlobalOffsetZ` 属性，在应用投影前使用屏幕坐标*移动元素。*

*   使用 `LocalOffsetX`、`LocalOffsetY` 和 `LocalOffsetZ` 属性，在应用投影后的使用其转换属性*移动元素。*

例如，考虑没有旋转元素的情况。在这种情况下，全局和局部属性将具有相同的效果。增加 `GlobalOffsetX` 或 `LocalOffsetX` 会将元素向右移动。现在，考虑使用 `RotationY` 属性围绕 y 轴旋转元素的情况(如图 8-25 所示)。在这种情况下，增加 `GlobalOffsetX` 会将呈现的内容向右移动，就像元素没有旋转时一样。但是增加 `LocalOffsetX` 会沿着 x 轴移动内容，x 轴现在指向虚拟的 3d 方向。结果，内容看起来向右和向后移动。

![images](img/9781430234791_Fig08-25.jpg)

***图 8-25。**平面投影平移*

这两个细节——旋转和平移——包含了平面投影的所有功能。

#### 应用投影

Projections 几乎可以在任何 Silverlight 元素上工作，因为从 `UIElement` 派生的每个类都包含必需的 `Projection` 属性。若要向元素添加透视效果，可以在代码或 XAML 标记中创建一个 `PlaneProjection` 并使用它来设置 `Projection` 属性。

例如，下面是旋转[图 8-24](#fig_8_24) 中第一个图形的平面投影:

```xml
<Border BorderBrush="SlateGray" CornerRadius="2" BorderThickness="4">
  <Border.Projection>
    <PlaneProjection RotationY="45"></PlaneProjection>
  </Border.Projection>
  <Image Source="grandpiano.jpg"></Image>
</Border>
```

与普通变换一样，透视变换在布局之后执行。图 8-24 用一个阴影边框说明了这个事实，这个边框占据了转换后的元素的原始位置。即使元素现在在新的位置突出，阴影背景的边界也用于布局计算。与所有元素一样，如果有多个元素重叠，则在标记中最后声明的元素会放在最上面。(一些布局控件提供了更复杂的分层，就像画布在第三章中讨论的 `ZIndex` 属性一样。)

为了感受不同的平面投影属性是如何相互作用的，使用一个简单的测试应用会有所帮助，如图 8-26 所示。在这里，用户可以围绕 x 轴、y 轴或 z 轴(或任何组合)旋转元素。此外，可以使用前面描述的 `LocalOffsetX` 和 `GlobalOffsetX` 属性沿 x 轴局部或全局移动元素。

![images](img/9781430234791_Fig08-26.jpg)

***图 8-26。**三维旋转普通元素*

虽然您可以在任何元素上使用投影，但将其应用于某种容器通常很有用，如布局面板或边框元素，如下例所示。这样，你可以在里面放置更多的元素。这个例子特别有趣，因为在投影的元素中有交互式控件，比如按钮和文本框。这些控件继续以它们的标准方式工作，响应鼠标点击，允许聚焦和输入，等等，甚至当您旋转包含的边框元素时。

虽然您可以使用代码调整`PlaneProjection`对象，但是这个例子使用了您在第 2 章中了解到的数据绑定特性。但是，因为`PlaneProjection`不是元素，所以它不能使用绑定表达式。相反，您需要将绑定放在链接的滑块控件中，并使用双向绑定来确保当用户拖动选项卡时，新的角度被传递回投影。以下是 x 轴滑块的一个示例:

```xml
<TextBlock Margin="5">RotationX</TextBlock>
<Slider Grid.Column="1" Minimum="-180" Maximum="180"
Value="{Binding RotationX, Mode=TwoWay, ElementName=projection}"></Slider>
```

如果围绕 x 轴或 y 轴旋转一个元素足够远(超过 90 度)，就会开始看到它的背面。Silverlight 将所有元素视为透明背景，这意味着当您从后面查看时，元素的内容是相反的。这与 WPF 的 3d 支持明显不同，后者给所有形状一个空白(不可见)的背景，除非你明确地在那里放置内容。如果您以这种方式翻转交互元素，它们会继续工作，并继续捕获所有标准的鼠标事件。

### 导出剪贴画

在大多数情况下，您不会手工创建 Silverlight art。相反，你(或平面设计师)将使用设计工具来创建矢量艺术，然后将其导出到 XAML。您最终得到的导出的 XAML 文档实际上是一个包含形状元素组合的画布。您可以将该画布放在现有画布中来展示您的作品。

虽然许多绘图程序没有内置的 XAML 导出支持，但您仍然有许多选择来获得您需要的图形。以下几节概述了可用于从几乎任何应用中获取矢量艺术的选项。

#### 表情设计

微软的插图和图形设计程序`Expression Design`内置了 XAML 导出功能。它可以导入各种矢量艺术文件格式，包括 Adobe Illustrator(`.ai`)文件，并且可以导出到 XAML。

向 XAML 出口时，遵循以下步骤:

1.  从菜单中选择文件![Images](img/arrow.jpg)导出。

2.  In the Export dialog box, in the Save As Type list, choose XAML. Then, enter a file name, and click Save. The Export XAML window appears (see [Figure 8-27](#fig_8_27)), which shows you the image you're exporting and a preview of the XAML content it will create (click the XAML tab). ![images](img/9781430234791_Fig08-27.jpg)

    ***图 8-27。**创建 Silverlight 兼容的 XAML 文件*

3.  In the Document Format group of settings, click Silverlight to be sure you're creating a Silverlight-compatible XAML file. This ensures that XAML features that are supported in WPF but not in Silverlight aren't used.

    ![Images](img/square.jpg) **注意**通常，标准的 XAML 导出选项(`Canvas`)只需做很小的改动就能与 Silverlight 应用一起工作，比如手动删除一些不支持的属性。但是，资源字典导出选项会创建不支持 Silverlight 的 XAML 文件。这是因为该选项将图形存储在`DrawingBrush`资源的集合中，而不是画布中。这使得在 WPF 更容易有效地重用绘图，但在 Silverlight 中没有用，因为 Silverlight 不包括`drawing`或`DrawingBrush`类。

4.  单击导出保存文件。

生成的 XAML 文件包括一个根级画布元素。在画布中，您会发现许多路径元素，每个元素都位于画布中的特定位置，并有自己的数据和画笔。

您可以将整个标记块剪切并粘贴到任何 Silverlight 页面中，以重新生成图形。但是，如果您的页面包含大量复杂的图形，或者您需要在多个地方重用自定义图形，这种方法就不方便了。如果在这里使用剪切和粘贴的方法，您会将标记弄得乱七八糟，无法辨认，并创建重复的部分，以后调试或修改起来会困难得多。

理想情况下，您应该使用`App.xaml`文件中的`resources`集合来共享常用的图形。不幸的是，这种方法是不可能的，因为 Silverlight 不允许您存储和重用整个元素(比如带有图形内容的画布)，并且它不提供不使用元素来定义绘图的方法。最常见的解决方法是为每个重要图形创建一个单独的用户控件。然后，您可以将这些用户控件插入到其他页面中需要它们的任何位置。你会在第 10 章中看到这种技术的应用，这是一个简单的投弹游戏，它使用专门的用户控件来控制炸弹图形和标题标志。

#### 转换

Microsoft Expression Design 是本地支持 XAML 的设计工具的一个例子。然而，插件和转换工具可用于许多其他流行的格式。微软的布道者麦克·斯旺逊在`[http://blogs.msdn.com/mswanson/articles/WPFToolsAndControls.aspx](http://blogs.msdn.com/mswanson/articles/WPFToolsAndControls.aspx)`有一个旧的但仍然有用的页面，上面有许多免费转换器的链接，包括:

*   一个土坯插画工(`.ai`)至 XAML 转换器

*   一闪(`.swf`)到 XAML 转换器

*   用于导出 XAML 的 Visio 插件

你也可以在网上找到更多非免费的 XAML 转换工具。这些工具不一定能创建与 Silverlight 完全兼容的 XAML 内容。但是在大多数情况下，您只需要做一些小的编辑来修复标记错误。

#### 保存或打印到 XPS

XML Paper Specification (XPS)是一种 Microsoft 标准，用于创建固定的可打印文档。它类似于 Adobe PDF 标准，并且在 Office 和 Windows 的现代版本中包含支持。XPS 标准基于 XAML，这使得将内容从 XPS 文档传输到 Silverlight 页面成为可能。

例如，[图 8-28](#fig_8_28) 显示了在 Word 中执行剪贴画搜索并将矢量图像(一叠钱)拖到页面上之后的文档。您有两种方法将其转换为 XPS 文档。最简单的方法是使用文件![Images](img/arrow.jpg)另存为命令将该图形保存为 XPS 格式。(XPS 支持内置在 Office 2010 中，但 Office 2007 用户需要安装微软在`[http://tinyurl.com/y69y7g](http://tinyurl.com/y69y7g)`提供的免费另存为 PDF 或 XPS 插件。)

![images](img/9781430234791_Fig08-28.jpg)

***图 8-28。**通过 XPS 向 XAML 输出图片*

如果您使用的是 Windows Vista 或 Windows 7，您还有另一个选择—您可以选择将文档打印到 Microsoft XPS Document Writer 打印设备。这种方法不仅限于办公室。相反，它为您提供了一个方便的后门，让您可以从几乎任何 Windows 应用中获得 XAML 输出。

无论是保存还是打印到 XPS，最终都会得到一个扩展名为`.xps`的文件。这个文件实际上是一个 ZIP 存档文件（有点像 Silverlight 使用的 XAP 文件）。要提取内部的 XAML，首先需要将扩展名改为`.zip`并打开归档文件来查看里面的文件。位图作为单独的文件包含在 Resources 文件夹中。矢量艺术，就像图 8-28 中的钱堆一样，是在 `XAML Documents\1\Pages` 文件夹中的一页内定义的。在那里，您会发现文档中的每一页都有一个文件，文件名的格式为`[页码].fpage`。例如，在为前面的示例生成的 XPS 文件中，您会发现一个名为`1.fpage`的文件，它定义了带有货币图形的页面。

如果您提取该文件并在文本编辑器中打开它，您会看到它是合法的 XAML。根元素名为 `FixedPage`，这在 Silverlight 中无法识别。但是里面是一个普通的画布，你可以剪切并粘贴到 Silverlight 窗口中。对于图 8-28 所示的例子，画布保存了一系列定义形状不同部分的路径元素。将它粘贴到 Silverlight 页面后，您将得到如图[图 8-29](#fig_8_29) 所示的结果。

![images](img/9781430234791_Fig08-29.jpg)

**图 8-29。** Silverlight 中 XPS 文档的内容

当您将 XPS 标记粘贴到 Silverlight 页面中时，通常需要做一些小的更改。以下是一些例子：

*   **移除不支持的属性**：当你试图编译你的应用时，Visual Studio 会指出你的标记中的任何问题，并将它们标记为编译错误。

*   **用 `TextBlock` 替换 `Glyphs` 元素**：`Glyphs` 元素是显示文本的底层方式。与 `TextBlock` 不同，当您使用 `Glyphs` 元素时，您需要提供几个细节（包括一个字体文件），否则您的文本不会出现。当您创建包含文本的 XPS 文档时，它会使用 `Glyphs` 元素。但是要显示文本，您必须在 XPS 存档中找到字体文件，提取它，将其添加到项目中，并更改字形以匹配的 `FontUri` 属性。更简单的方法是用更高级别的 `TextBlock` 元素替换 `Glyphs` 元素，并使用 `Glyphs` 设置 `TextBlock` 的 `UnicodeString` 属性。

*   **改变变换**：有时候，导出的美工使用变换来调整图形的大小和位置。（当您在 Word 中使用“另存为 XPS”功能而不是在 Windows Vista 中使用 XPS 打印驱动程序时，这是最常见的情况。）通过删除或修改这些转换，您可以将图像从打印布局中释放出来，使其完全适合您的 Silverlight 页面。

### 最后一句话

在本章中，您详细了解了 Silverlight 对基本二维绘图的支持。您首先考虑简单的形状类，然后继续学习 `Path`，这是最复杂的形状类，允许您添加弧和曲线。你还学习了如何应用变换和三维投影来操纵形状——当你在第 10 章中处理动画时，这项技术将会非常方便。

但是你的旅程还没有结束。在下一章中，你将考虑如何通过使用正确的笔刷，控制不透明度和应用变换来创建更好的绘画。