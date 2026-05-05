# 邻近算法

在前面的代码示例中，我们讨论了一种检测两个边界框是否邻近的简单方法。接下来，我们将展示其他计算圆形之间以及圆形与方形之间邻近关系的方法。

这类算法的基本思路是：计算两个物体中心之间的距离，然后根据一个近似描述物体形状的公式来比对数值。该方法的精度取决于用于近似物体形状的公式——例如，在台球模拟游戏中，使用正确的公式，你就能实现球体之间完美的碰撞检测。

一些最常见的公式用于计算方形、圆形和多边形之间的距离。

## 计算圆形物体的碰撞

图 1-13 展示了针对可近似为圆形的图形的下一个邻近算法。

*图 1-13. 圆形邻近*

处理圆形物体时，利用勾股定理可以实现完美计算。该定理允许你通过计算两条直角边平方和的平方根，来得出中心之间的距离（斜边）。

```
Dim Dx As Single = Math.Abs(Object1.CenterX - Object2.CenterX)
Dim Dy As Single = Math.Abs(Object1.CenterY - Object2.CenterY)
Dim Distance As Double = Math.Sqrt(Dx * Dx + Dy * Dy)
If (Distance > Object1.Radius + Object2.Radius) Then
    ' => 两个圆未碰撞。
Else
    ' => 两个圆重叠。
End If
```

如果你只是想将距离与一个常量值进行比较，则无需计算平方根，这样操作速度会更快。

## 计算圆形与方形之间的碰撞

下一个算法实际上是一个常用的公式，称为*阿沃算法*（以吉姆·阿沃命名，他是许多图形算法的先驱）。该算法基于与圆形邻近检测相似的原理，再次利用勾股定理来帮助你判断圆形和方形是否相交。

图 1-14 描绘了圆形和方形可能存在的几种不同类型的邻近关系。

*图 1-14. 方形/圆形邻近*

在展示该算法之前，先创建一个代码单元，即一个*类*，用于描述轴对齐边界框的结构。你将使用这个类来创建多个 AABB，这些 AABB 被称为*对象*。这是*面向对象编程*的核心概念，我们将在后续内容中更详细地介绍。

既然你应该已经具备 VB 语法的基础知识，那么你会发现这个类的描述非常熟悉。

```
Public Class AxisAlignedBoundingBox

    Private centerX, centerY As Single ' 方框的中心坐标
    Private extentX, extentY As Single ' X 和 Y 的延伸量（从中心算起的宽度）

    ' 构造函数
    Public Sub New(CenterX As Single, CenterY As Single, _
                   ExtentX As Single, ExtentY As Single)
        '构造函数的具体实现写在这里
    End Sub 'New

    Public ReadOnly Property MaxX() As Single
        Get
            Return CenterX + ExtentX
        End Get
    End Property

    Public ReadOnly Property MinX() As Single
        Get
            Return CenterX - ExtentX
        End Get
    End Property

    Public ReadOnly Property MaxY() As Single
        Get
            Return CenterY + ExtentY
        End Get
    End Property

    Public ReadOnly Property MinY() As Single
        Get
            Return CenterY - ExtentY
        End Get
    End Property

    Public Function CircleIntersect(CircleCenterX As Single, _
                                    CircleCenterY As Single, _
                                    Radius As Single) As Boolean
        '相交方法的具体实现写在这里
    End Function 'CircleIntersect

End Class 'AxisAlignedBoundingBox
```

现在你已经了解了这个类的简单描述，接下来更仔细地看看 `CircleIntersect` 方法。

```
Public Function CircleIntersect(CircleCenterX As Single, CircleCenterY As Single, _
                                Radius As Single) As Boolean

    Dim Dist As Single = 0

    ' 检查 X 轴。如果圆形在方框边界之外，则累加距离。
    If CircleCenterX < Me.MinX Then
        Dist += Math.Sqr(CircleCenterX - Me.MinX)
    Else
        If CircleCenterX > Me.MaxX Then
            Dist += Math.Sqr(CircleCenterX - Me.MaxX)
        End If
    End If

    ' 检查 Y 轴。如果圆形在方框边界之外，则累加距离。
    If CircleCenterY < Me.MinY Then
        Dist += Math.Sqr(CircleCenterY - Me.MinY)
    Else
        If CircleCenterY > Me.MaxY Then
            Dist += Math.Sqr(CircleCenterY - Me.MaxY)
        End If
    End If

    ' 现在距离已累加完毕，检查圆形半径的平方是否更长，并返回布尔结果。
    Return Radius * Radius < Dist

End Function 'CircleIntersect
```

图 1-15 展示了当一个圆形在角落附近与一个 AABB 相交时，计算过程会是什么样子。

如果你觉得这数学内容太多了，那么你可能应该把这本书放回去，去学点数学要求不那么高的东西，比如核物理！老实说，我们怎么强调数学在电脑游戏中的重要性都不为过。基础代数和几何对于简单的游戏来说是必不可少的，而且在你职业生涯中，很快你就会需要掌握线性代数和物理的高级知识，才能成为一名高效的游戏开发者。

在编写游戏时，超过 90% 的编程工作都与数学相关。（现在，你是不是希望自己当初在代数课上没有打瞌睡？*☺*）



