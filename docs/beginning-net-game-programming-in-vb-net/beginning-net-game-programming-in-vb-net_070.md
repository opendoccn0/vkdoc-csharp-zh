# 第 4 章

`ActualCount = Value`

`End Set`

`End Property`

`End Class 'Thing`

在 VB 语法中，若要获取或设置计数，必须调用方法。

```
Dim T As New Thing
Dim CountValue As Integer = T.Count
T.Count = 55
```

总的来说，这使语法对用户来说稍微简洁了一些。此外，VB 中的属性在 CIL 中享有特殊处理，允许在将 CIL 编译为本机可执行代码时进行特殊优化。

`BasicSprite`类本质上是一个包含属性的精灵状态集合，可供调用的方法非常少。不过，你将沿用本章前面学到的经验，为你的精灵创建特殊方法，用于更新其帧位置并绘制自身。

```
Public Class BasicSprite

    Protected Tiles As TileSet ' 对精灵图块集的引用。
    Protected VisualAngle As Single = 0F ' 用于旋转精灵
    ' 指示精灵是否沿 visualAngle 旋转。
    Protected VisuallyRotates As Boolean = False
    Protected CurrentFrame As Integer = 0 ' 精灵的当前帧
    Protected Scale As Single = 1F ' 用于缩放精灵。
    Protected TilePosition As Rectangle
    Protected Center As New Vector3(0F, 0F, 0F)
    Protected Position As New Vector3(0F, 0F, 0F)
    Protected FrameRate As Single = 1F / 30F ' 每秒 30 次。
    Protected FrameTrigger As Single = 0F ' 到下一帧的时间。
    Protected AnimationSpeed As Single = 0F ' 显示帧的速度。
    Protected Velocity As New Vector2(0F, 0F)
    Protected IsVisible As Boolean = True
    Protected Delay As Single = 0F ' 设置精灵启动延迟。
    Protected Duration As Single = 0F ' 设置精灵生命周期（以秒为单位）。
    Protected LimitedDuration As Boolean = False ' 精灵具有有限的生命周期。
    Protected DurationEnded As Boolean = False ' 精灵的生命是否结束？

End Class 'BasicSprite
```

*太空甜甜圈：重访精灵*

这些并非`BasicSprite`的全部成员，但它们是实现`Draw`和`Update`方法所需的成员。我们先来看`Draw`方法。你会很快注意到，它与本章前面`SimpleSprite`项目中的`OnPaint`方法高度相似。

```
Public Overridable Sub Draw(D3dSprite As Sprite)
    If IsVisible Then
        ' 设置精灵的旋转中心。
        Center.X = Position.X + Tiles.ExtentX
        Center.Y = Position.Y + Tiles.ExtentY
        ' 旋转、平移、拉伸 :-)
        D3dSprite.Transform = Matrix.RotationZ(VisualAngle) * _
            Matrix.Translation(Center) * Matrix.Scaling(Scale, Scale, 1F)
        D3dSprite.Draw(Tiles.Texture, TilePosition, Center, Position, _
            Color.FromArgb(255, 255, 255, 255))
    End If
End Sub 'Draw
```

请注意，除了现在检查精灵的可见性标志外，它与前一个示例中`OnPaint`方法的核心部分几乎没有区别。如果标志未设置，则跳过绘制精灵。另外请注意，此类支持精灵缩放，但在本游戏中不会用到，因此缩放保持默认值 1。

`Update`方法与本章前面的`UpdateSprite`方法略有不同。首先，你将检测精灵是否与窗口边界碰撞的逻辑移到了一个单独的`BoundaryCheck`方法中。此外，你添加了对精灵生命周期的检查。如果精灵具有有限的生命周期，你会在更新过程中减去经过的时间，直到生命周期达到 0，然后设置一个标志，指示该精灵不再存活。不过，精灵不会自行删除。这由`SpriteManager`处理，你稍后会看到。现在，我们来看`Update`方法：

```
Public Overridable Sub Update(DeltaTime As Single)
    ' 处理设置的任何延迟时间。
    If Delay > 0F Then
        Delay -= DeltaTime
        If Delay <= 0F Then
            Delay = 0F
            IsVisible = True
        End If
    Else
        If LimitedDuration Then
            Duration -= DeltaTime
            If Duration <= 0F Then
                DurationEnded = True
                Return
            End If
        End If
        FrameTrigger += DeltaTime * AnimationSpeed
        ' 是否移动到下一帧？
        If FrameTrigger >= FrameRate Then
            NextFrame()
            FrameTrigger = 0F
        End If
        TilePosition.X = Tiles.XOrigin + (CInt(CurrentFrame) Mod _
            Tiles.NumberFrameColumns) * Tiles.ExtentX * 2
        TilePosition.Y = Tiles.YOrigin + CInt(CurrentFrame) \ _
            Tiles.NumberFrameColumns * Tiles.ExtentY * 2
        ' 现在应用运动。
        Position.X += Velocity.X * DeltaTime
        Position.Y += Velocity.Y * DeltaTime
    End If
End Sub 'Update
```

基本上，`Update`方法中没有什么神秘之处。看，编写游戏是多么容易？哦，等等……这还不是一个游戏。在继续讲解`SpriteManager`类之前，我们需要向你展示`BasicSprite`的`Velocity`属性，并回顾一些简单的三角学和向量数学原理。

当精灵在屏幕上移动时，它会被赋予一个速度向量。向量最简单的形式是一个双值属性，描述方向和大小。想象一下，你想给一个甜甜圈精灵一个大小为 100、方向为 55 度的速度。挑战在于，你必须将这个方向和大小转换为在屏幕上移动精灵的有意义的值，这意味着你必须将速度分解为独立的 x 和 y 速度分量。这就是三角学发挥作用的地方。

当你使用正弦和余弦函数来确定正确的值时，将向量分解为 x 和 y 分量是很容易的。只需创建一个假想的直角三角形，以速度大小作为斜边长度，以速度方向作为θ角。图 4-8 展示了你的直角三角形应该是什么样子。

*太空甜甜圈：重访精灵*

*图 4-8. 计算速度向量*

要得到 x 分量，只需取向量大小和方向的余弦；要得到 y 分量，则取正弦。每次速度改变时你都会这样做。因此，你的`Velocity`属性如下所示：

```
Public Property Velocity() As Single
    Get
        Return Velocity.Length()
    End Get
    Set
        Velocity.X = CSng(Math.Cos(ZAngle)) * Value
        Velocity.Y = CSng(Math.Sin(ZAngle)) * Value
    End Set
End Property
```

如果你忘记了三角学基础，不妨看看侧边栏“三角学 101”。计算这些值会得到必要的 x 和 y 速度值，这样你就不必在其他类中单独计算它们了。不过，此类也设计为允许直接操作 x 和 y 速度，而无需修改速度向量。

