# 第 6 章

首先，让我们为游戏添加一艘可移动的飞船。在第 5 步中，你通过添加一个名为`PlayerShip`的`PositionedMesh`来实现。然而，你的飞船要做的事情远不止在太空中旋转。让我们思考一下你需要飞船实现的功能：

- 出现在太空中。
- 开火射击。
- 进入超空间模式，快速逃离迫在眉睫的死亡，并在新的随机位置重新出现。
- 根据玩家的输入改变朝向并移动。
- 判断是否与对手的飞船或子弹发生碰撞。
- 根据自身状态在场景中渲染。

敏锐的观察者会发现，这几乎与原始的 2D《太空大战》游戏功能如出一辙。事实上，你将尽可能多地复用原始类。然而，大部分复用将局限于复制`Ship`类的方法签名，因为 3D 版本的实现方式大相径庭。类方法仅做了少量修改：你舍弃了二维的`RotateLeft`和`RotateRight`方法，取而代之的是三维的`YawPitchRoll`方法；同时移除了`Draw`方法，改用命名更佳的`Render`方法，以便与`GameClass.Render`方法的术语保持一致。这些构成了从 2D 空间转向 3D 空间时`Ship`类方法名称的主要变化。但真正的挑战在于这些方法的实现。

自然，第一个要研究的方法是构造函数。在 2D 版本中，构造函数绘制了飞船的矢量轮廓。而在本版本中，你将运用网格知识创建一个完整的三维模型。

```
Public Sub New(ByVal Device As Device, ByVal GameClass As GameClass, _
                ByVal HullColor As HullColors)
    Me.Device = Device
    Me.GameState = GameClass
    ActualShots = New Shots(Device)
    If HullColor = HullColors.White Then
        ShipMesh = New PositionedMesh(Device, "WhiteShip.X")
        StartingPosition = New Vector3(10, 0, 10)
    Else
        ShipMesh = New PositionedMesh(Device, "RedShip.X")
        StartingPosition = New Vector3(-50, 0, -150)
    End If
    SetRandomPosition(True)
End Sub 'New
```

类型为`PositionedMesh`的`ShipMesh`变量是该类中的关键实例变量。请注意，你有两个模型可供选择：玩家的模型是白色飞船，而对手的模型（将在第 7 步中使用）是红色飞船。加载网格后，飞船会被放置在游戏区域的一个固定位置（如果你不想使用起始位置，可以向`SetRandomPosition`方法传递`false`值）。

`Render`方法比原始的`Draw`方法简单得多，但你仍会使用原始《太空大战》中定义的`ShipState`枚举。目前，`Render`方法仅处理飞船处于`Normal`状态的情况。

```
Public Sub Render()
    ActualShipState = ShipState.Normal
    Select Case Me.ActualShipState
        Case ShipState.Normal
            Device.RenderState.Lighting = True
            Device.RenderState.ZBufferEnable = True
            Device.Transform.World = ShipMesh.Position.WorldMatrix
            ShipMesh.Render()
            ActualShots.Render()
        Case ShipState.Dying
            ' 不执行任何操作
        Case Else
            Return
    End Select
End Sub 'Render
```

另外请注意，`Ship`类会为其发射的所有子弹调用`Render`方法。现在或许是讨论射击机制的好时机。`Ship`类有一个名为`shots`的实例变量，它是`Shots`类的一个实例，与 2D 版《太空大战》中的`Shots`类几乎相同。`Shots`类是`Photon`类多个实例的管理器（这与管理`Shot`类实例的《太空大战》不同）。该管理器负责创建、移除、渲染以及碰撞检测`Photon`实例。

`Photon`类是`Photon.x`网格的封装器，该网格是一个带有一些有趣特性的简单球体。首先，这个网格内置了一个来回旋转的动画。虽然你可以通过 DirectX 网格查看器工具轻松看到这个效果，但在《太空大战 3D》游戏中，它移动得太快、体积太小，难以察觉（我们原本打算用这个动画为游戏增加另一个特效，但最终决定将其省略）。



