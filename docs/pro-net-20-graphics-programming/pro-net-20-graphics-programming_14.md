# 表示一个单点，使用浮点精度表示。`PointF` 结构包含 `X` 和 `Y` 属性。

## `Size`

**结构**

表示一个大小，使用整数精度表示。`Size` 结构包含 `Width` 和 `Height` 属性。

## `SizeF`

**结构**

表示一个大小，使用浮点精度表示。`SizeF` 结构包含 `Width` 和 `Height` 属性。

## `Rectangle`

**结构**

表示一个矩形，使用整数精度表示。矩形通过位置和大小来描述（可以使用坐标和尺寸，或使用 `Point` 和 `Size` 对象来表示）。

## `RectangleF`

**结构**

表示一个矩形，使用浮点精度表示。

##### `GraphicsPath`

**类**

封装一系列相连的线条、曲线、弧线、饼形、多边形、矩形等。我们将在第 6 章探讨 `GraphicsPath` 类。

##### `Region`

**类**

描述由矩形和路径（`GraphicsPath` 对象）组成的图形形状的内部区域。我们将在第 6 章探讨 `Region` 类。

在本章中，我们将更详细地介绍 `Point`、`Size` 和 `Rectangle` 的基本数据类型，包括使这些结构易于使用的实用方法和运算符重载。`GraphicsPath` 和 `Region` 类则复杂得多，将在第 6 章中介绍。

##### `Point` 结构

你可以像这样构造一个 `Point` 结构：

```csharp
Point p = new Point(2, 1);
```

`Point` 结构提供了相当多的功能。表 2-5 列出了较常用的方法和运算符。

**表 2-5.** *常用的 `Point` 结构方法和运算符*

| 方法/运算符 | 描述 |
| --- | --- |
| `Offset(dx, dy)` | 将 `Point` 水平平移 `dx` 偏移量，垂直平移 `dy` 偏移量 |
| `+` 运算符 | 使用语法 `pt1 = pt0 + sz`，通过 `Size` 对象给定的水平和垂直距离平移 `Point` 对象 `pt0` |
| `–` 运算符 | 与 `+` 运算符类似，但向相反方向平移 |
| `==` 运算符 | 比较两个 `Point` 对象是否相等，返回 `true` 或 `false` |
| `!=` 运算符 | 比较两个 `Point` 对象是否不相等，返回 `true` 或 `false` |
| `(Size)` | 一个强制转换运算符，将给定的 `Point` 对象转换为 `Size` 对象 |

有一个显式转换可以将 `Point` 转换为 `PointF` 结构。你只需使用强制转换运算符：

```csharp
Point p = new Point(2, 4);
PointF pf = (PointF)p;
```

当从 `PointF` 转换为 `Point` 结构时，你有三种选择：

- `Ceiling` 方法将值向上舍入到下一个最大的整数。
- `Round` 方法将值舍入到最接近的整数。
- `Truncate` 方法截断小数点右侧的所有数字。

你可以通过运行以下代码来了解这三种方法的工作方式：

```csharp
PointF pf = new PointF(2.5f, 3.5f);
Point p1 = Point.Ceiling(pf);
Point p2 = Point.Round(pf);
Point p3 = Point.Truncate(pf);
Console.WriteLine("pf:" + pf);
Console.WriteLine("p1:" + p1);
Console.WriteLine("p2:" + p2);
Console.WriteLine("p3:" + p3);
```

结果输出如下：

```
pf:{X=2.5, Y=3.5}
p1:{X=3,Y=4}
p2:{X=2,Y=4}
p3:{X=2,Y=3}
```

##### `Size` 结构

你可以像这样构造一个 `Size` 对象：

```csharp
Size s = new Size(4, 3);
```

`Size` 结构提供了表 2-6 中列出的运算符。

**表 2-6.** *`Size` 结构运算符*

| 运算符 | 描述 |
| --- | --- |
| `+` 运算符 | 使用语法 `sz = sz0 + sz1`，返回一个 `Size` 对象，其高度和宽度是两个其他 `Size` 对象高度和宽度的总和 |
| `–` 运算符 | 使用语法 `sz = sz0 - sz1`，返回一个 `Size` 对象，其高度和宽度是两个其他 `Size` 对象高度和宽度的差值 |
| `==` 运算符 | 比较两个 `Size` 对象是否相等，返回 `true` 或 `false` |
| `!=` 运算符 | 比较两个 `Size` 对象是否不相等，返回 `true` 或 `false` |
| `(Point)` | 一个强制转换运算符，将给定的 `Size` 对象转换为 `Point` 对象 |

与 `Point` 类一样，当从 `SizeF` 转换为 `Size` 结构时，你可以使用 `Ceiling`、`Round` 或 `Truncate` 方法。

#### `Rectangle` 结构

你可以通过 `Point` 对象和 `Size` 对象来构造一个 `Rectangle` 对象，如下所示：

```csharp
Point p = new Point(2, 1);
Size s = new Size(4, 3);
Rectangle r1 = new Rectangle(p, s);
```

或者，你也可以通过显式指定左上角的 `X` 和 `Y` 坐标以及尺寸（宽度和高度）来构造一个 `Rectangle` 对象，如下所示：

```csharp
Rectangle r2 = new Rectangle(2, 1, 4, 3);
```

`Rectangle` 结构具有表 2-7 中列出的方法和运算符。

**表 2-7.** *`Rectangle` 结构方法和运算符*

| 方法/运算符 | 描述 |
| --- | --- |
| `Contains` | 确定指定的 `Point` 是否包含在矩形内 |
| `Inflate` | 创建并返回指定矩形的放大副本 |
| `Intersect` | 将当前矩形替换为其与第二个给定矩形的交集 |
| `IntersectsWith` | 确定当前矩形是否与给定矩形相交 |
| `Offset` | 平移矩形的位置 |
| `Union` | 返回一个包含两个指定矩形并集的矩形 |
| `==` 运算符 | 比较两个 `Rectangle` 对象是否相等 |
| `!=` 运算符 | 比较两个 `Rectangle` 对象是否不相等 |

与 `Point` 和 `Size` 类一样，当从 `RectangleF` 转换为 `Rectangle` 结构时，你可以使用 `Ceiling`、`Round` 和 `Truncate` 方法。

#### 浮点坐标

我们之前已经简要讨论过 GDI+ 使用浮点数表示坐标的能力。如果你使用浮点坐标，并且开启了抗锯齿功能，GDI+ 将使用抗锯齿来近似非整数坐标。例如，考虑一条从点 `(2, 2)` 到点 `(20, 3.4)` 的直线，你会期望看到一条略微向下倾斜的线。我们可以使用以下代码绘制这条线（开启抗锯齿）：

```csharp
Graphics g = e.Graphics;
g.FillRectangle(Brushes.White, this.ClientRectangle);
g.SmoothingMode = SmoothingMode.AntiAlias;
g.DrawLine(Pens.Black, 2f, 2f, 20f, 3.4f);
```

![Image 7](img/index-56_1.png)

图 2-17 显示了屏幕上以较高分辨率显示的线条（左侧），以及一个特写视图，以查看构成斜线的各个像素。

**图 2-17.** *抗锯齿线条*

诚然，当你查看特写视图时，很难在这里看到一条平缓的斜线！但是，当以高分辨率查看时，这些像素*确实*会呈现出略微向下倾斜的外观。这是因为左上角的像素比左下角的像素暗，而右下角的像素比右上角的像素稍暗。你可能已经注意到像素 `(2, 2)` 比像素 `(3, 2)` 稍亮。这是符合 GDI+ 所采用的抗锯齿算法的正确行为。

使用浮点运算处理坐标还有另一个很好的理由。当对一组坐标执行大量变换时，如果将这些坐标保持为整数，由于中间结果会四舍五入到最接近的整数，将会引入显著的舍入误差。你需要用高精度来表示中间坐标，以防止此类错误。

#### 坐标系原点

每个可以绘制的窗口或窗体都有自己的坐标空间。如果你创建了一个可以放入其他窗口的自定义控件，那么这个自定义控件拥有自己的坐标空间。

默认情况下，自定义控件的左上角像素是 `(0, 0)`，无论它在其父窗口中的位置如何。

但是，你可以通过使用变换来更改窗口的原点，我们将在第 8 章中详细探讨这一点。

### 总结

理解绘图表面的概念是掌握 GDI+ 的关键步骤之一。



