# WPF 图形渲染服务

## 从画布中移除矩形、椭圆和线条

由于 `Canvas` 维护着一个对象集合，你可能会想知道如何动态移除某个项目，例如响应用户右键点击形状的操作。当然，你可以使用 `System.Windows.Media` 命名空间中的 `VisualTreeHelper` 类来实现。第 28 章将详细解释“可视化树”和“逻辑树”的作用。在此之前，你可以在 `Canvas` 对象上处理 `MouseRightButtonDown` 事件，并像这样实现相应的事件处理程序：

```csharp
private void CanvasDrawingArea_MouseRightButtonDown(object sender, MouseButtonEventArgs e)
{
    // 首先，获取用户点击位置的 X,Y 坐标。
    Point pt = e.GetPosition((Canvas)sender);

    // 使用 VisualTreeHelper 的 HitTest() 方法检查用户是否点击了
    // 画布上的某个项目。
    HitTestResult result = VisualTreeHelper.HitTest(canvasDrawingArea, pt);

    // 如果结果不为 null，说明用户确实点击了一个形状！
    if (result != null)
    {
        // 获取被点击的底层形状，并将其从画布中移除。
        canvasDrawingArea.Children.Remove(result.VisualHit as Shape);
    }
}
```

此方法首先获取用户在 `Canvas` 中点击的确切 X,Y 坐标，并通过静态方法 `VisualTreeHelper.HitTest()` 执行命中测试。如果用户没有点击 `Canvas` 内的 `UIElement`，返回值（一个 `HitTestResult` 对象）将被设置为 `null`。如果 `HitTestResult` *不*为 `null`，你可以通过 `VisualHit` 属性获取被点击的底层 `UIElement`，并将其转换为 `Shape` 派生对象（请记住，`Canvas` 可以容纳任何 `UIElement`，而不仅仅是形状！）。同样，你将在下一章中详细了解“可视化树”究竟是什么。

**注意** 默认情况下，`VisualTreeHelper.HitTest()` 返回被点击的最顶层 `UIElement`，并且不提供该元素下方其他对象的信息（例如，按 Z 顺序重叠的对象）。

通过此修改，你应该能够通过鼠标左键点击向画布添加形状，并通过鼠标右键点击从画布中删除项目！

到目前为止，一切顺利。至此，你已经使用 `Shape` 派生对象通过 XAML 在 `RadioButton` 上渲染内容，并使用 C# 填充了 `Canvas`。在探讨画笔和图形变换的作用时，你将为此示例添加更多功能。与此相关，本章中的另一个示例将演示 `UIElement` 对象的拖放技术。在此之前，让我们先了解 `System.Windows.Shapes` 中的其余成员。

###### 使用折线和多边形

当前示例仅使用了三个 `Shape` 派生类。其余的子类（`Polyline`、`Polygon` 和 `Path`）在没有工具支持（例如 Microsoft Blend，它是专为 WPF 开发者设计的 Visual Studio 配套工具，或其他可以创建矢量图形的工具）的情况下，正确渲染起来极其繁琐，仅仅是因为它们需要大量的绘图点来表示其输出。以下是其余 `Shapes` 类型的概述。

`Polyline` 类型允许你定义一组 (x, y) 坐标（通过 `Points` 属性）来绘制一系列不需要连接端点的线段。`Polygon` 类型类似；然而，它的编程方式使其始终会闭合起点和终点，并使用指定的画笔填充内部。假设你在 Kaxaml 编辑器中编写了以下 `<StackPanel>`：

```xml
<!-- 折线不会自动连接端点。 -->
<Polyline Stroke="Red" StrokeThickness="20" StrokeLineJoin="Round" Points="10,10 40,40 10,90 300,50"/>

<!-- 多边形始终会闭合端点。 -->
<Polygon Fill="AliceBlue" StrokeThickness="5" Stroke="Green" Points="40,10 70,80 10,50" />
```

图 27-2 显示了 Kaxaml 中的渲染输出。

***图 27-2.** 多边形和折线*

###### 使用路径

仅使用 `Rectangle`、`Ellipse`、`Polygon`、`Polyline` 和 `Line` 类型来绘制详细的二维矢量图像将极其复杂，因为这些基本图形不允许你轻松捕获曲线、重叠数据的并集等图形数据。最后一个 `Shape` 派生类 `Path` 提供了定义复杂二维图形数据的能力，这些数据表示为独立*几何图形*的集合。在定义了一组这样的几何图形后，你可以将它们分配给 `Path` 类的 `Data` 属性，这些信息将用于渲染你的复杂二维图像。

`Data` 属性接受一个 `System.Windows.Media.Geometry` 派生类，该类包含表 27-2 中描述的关键成员。

***表 27-2.** System.Windows.Media.Geometry 类型的部分成员*

| 成员 | 含义 |
|--------|-----------------|
| `Bounds` | 建立包含该几何图形的当前边界矩形。 |
| `FillContains()` | 确定给定的 `Point`（或其他 `Geometry` 对象）是否位于特定 `Geometry` 派生类的边界内。这对于命中测试计算很有用。 |
| `GetArea()` | 返回 `Geometry` 派生类型所占用的整个区域。 |
| `GetRenderBounds()` | 返回一个 `Rect`，其中包含可用于渲染 `Geometry` 派生类的最小可能矩形。 |
| `Transform` | 为几何图形分配一个 `Transform` 对象以改变渲染效果。 |

扩展 `Geometry` 的类（见表 27-3）看起来与它们的 `Shape` 派生对应物非常相似。例如，`EllipseGeometry` 具有与 `Ellipse` 类似的成员。最大的区别在于，`Geometry` 派生类*不知道*如何直接渲染自身，因为它们不是 `UIElement`。相反，`Geometry` 派生类仅仅代表一组绘图点数据的集合，这相当于说“如果 `Path` 使用我的数据，这就是我渲染自己的方式。”

***表 27-3.** Geometry 派生类*

| Geometry 类 | 含义 |
|----------------|-----------------|
| `LineGeometry` | 表示一条直线 |
| `RectangleGeometry` | 表示一个矩形 |
| `EllipseGeometry` | 表示一个椭圆 |
| `GeometryGroup` | 允许你将多个 `Geometry` 对象分组 |
| `CombinedGeometry` | 允许你将两个不同的 `Geometry` 对象合并成一个形状 |
| `PathGeometry` | 表示由线条和曲线组成的图形 |

**注意** `Path` 并不是 WPF 中唯一可以使用几何图形集合的类。例如，`DoubleAnimationUsingPath`、`DrawingGroup`、`GeometryDrawing`，甚至 `UIElement` 都可以使用几何图形。



