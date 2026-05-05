# 第 6 章

`OpponentShip.TestShip(PlayerShip)`

`OpponentShip.UpdatePosition(ElapsedTime)`

`OpponentShip.UpdateState(ElapsedTime)`

`TestShip`方法用于判断玩家是否与对手或对手的子弹发生碰撞。然后，你在`PlayerShip`上调用`UpdatePosition`，以便在碰撞后重置玩家位置。完成测试后，你更新对手的位置（`SetThrust`和`YawPitchRoll`命令的组合使飞船沿大圆圈飞行）。接着，你在对手飞船上调用`TestShip`，以检查它是否被玩家的子弹（或飞船）击中。

由于你只想测试碰撞检测，在单人游戏中你不会让对手飞船向你开火。

你还需要修改`InitializeDeviceObjects`方法，以支持创建玩家和对手飞船。完成后，你就可以运行程序，并希望向毫无防备的对手发射光子死亡射线。

## 步骤 8：添加显示以帮助寻找对手

如果你按照步骤 7 中的代码运行了几次，可能会发现自己偶尔会疯狂旋转，试图找到那艘难以捉摸的红色飞船。虽然在单人游戏中飞船相对较近，但很容易想象，在网络上，如果真实对手朝与你相反的方向飞走，很快就会变得难以找到。

许多飞行/太空游戏都有特殊的显示界面，帮助你在游戏区域中识别对手，通常位于屏幕的某个角落。

你将通过创建一个屏幕上的特殊方向指示器来实现同样的功能，即`BGPointer`（这是“Bad Guy Pointer”的缩写）。

真正有趣的部分是，渲染显示的这一部分也将使用`DirectX Sprite`类来创建视觉叠加层。如果你决定进一步扩展游戏功能，可以使用相同的技术创建其他叠加显示，例如带有功能仪表的模拟驾驶舱。

渲染`BGPointer`场景分为两部分。第一部分是渲染实际的指针，一个黄色箭头形状的网格，由`BGPointer`类处理。第二部分是渲染叠加层，在`GameClass`内部的渲染阶段处理。

`BGPointer`是`PositionedMesh`的一个非常简单的外壳。构造函数仅加载`arrow-yel`网格。然而，由于实际箭头尺寸相对于其他对象来说非常小，你将在构造期间通过缩放将箭头尺寸加倍。

```vbnet
Public Sub New(ByVal LocalDevice As Device)
    Me.ActualDevice = LocalDevice
    ArrowMesh = New PositionedMesh(LocalDevice, "Arrow-Yel.X")
    ArrowMesh.Position.Scale(2.0F, 2.0F, 2.0F)
End Sub 'New
```

`Point`方法更为复杂。你可能在代码的其他部分见过`Atan2`函数的使用，也许曾好奇：“这到底是什么？”别担心，亲爱的读者。对于那些对`Point`函数中三角函数部分感到好奇的人，请参见标题恰当的侧边栏“`Atan2`：这到底是什么？”。此方法将计算从玩家指向对手的向量。然后，它确定箭头在 x 轴和 y 轴上需要旋转多少，以便箭头始终指向对手（你不需要在 z 轴上旋转箭头）。

```vbnet
Public Sub Point(ByVal OurPosition As WorldPosition, _
                 ByVal OpponentWorldPosition As WorldPosition)
    ArrowMesh.Position.Move(OurPosition.Location.X, _
                            OurPosition.Location.Y, OurPosition.Location.Z)
    Dim PointVector As Vector3 = _
        Vector3.Subtract(OpponentWorldPosition.Location, OurPosition.Location)
    Dim XRot, YRot As Single
    XRot = CSng(Math.Atan2(-PointVector.Y, Math.Sqrt((PointVector.X * _
        PointVector.X + PointVector.Z * PointVector.Z))))
    YRot = CSng(Math.Atan2(PointVector.X, PointVector.Z))
    ArrowMesh.Position.Rotate(XRot, YRot, 0.0F)
End Sub 'Point
```

### `Atan2`：这到底是什么？

你面临的问题是需要将一个位于 3D 空间中的箭头转换为可以沿两个轴旋转的对象。事实证明，这个问题在几个世纪前就已经为你解决了，当时有人想出了如何将点从欧几里得坐标系转换为极坐标系。在极坐标系中，你有一个球坐标系，由纬度和经度以及到球心的距离定义。对于你的箭头，你只需计算纬度（`XRot`）和经度（`YRot`）。转换为极坐标首先需要知道被转换向量的距离（长度）。你已经计算出了这个值，因为你的`pointVector`正是从玩家到对手的距离。下一步非常简单。图 6-16 展示了发生的数学魔法。



