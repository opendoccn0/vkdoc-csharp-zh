# 第 6 章

飞船从一个状态到另一个状态的转换由`SetState`方法处理，该方法在飞船状态切换时执行过渡性变化。由于`SetState`与原始《太空大战》中的`SetState`方法几乎完全相同，此处不再赘述其细节。

至此，我们已经涵盖了飞船移动、开火以及为游戏添加音效的大部分关键要点。剩下的工作就是了解如何获取鼠标输入，并查看你对`GameClass`所做的修改。

使用`DirectInput`处理鼠标输入非常简单。你需要创建一个名为`MouseInput`的类，并在构造函数中以非独占方式获取鼠标控制权。

```
Public Sub New(ByVal Parent As Control)

    ' 创建鼠标设备

    Device = New Device(SystemGuid.Mouse)

    Device.SetCooperativeLevel(Parent, CooperativeLevelFlags.Background Or _
        CooperativeLevelFlags.NonExclusive)

    Device.Properties.AxisModeAbsolute = False

    Device.Acquire()

End Sub 'New
```

这段代码应该让你感到非常熟悉，因为它与获取键盘设备的方式几乎完全相同。事实上，`DirectInput`的一大优点就是处理不同设备时的一致性。`MouseInput`中的主要方法是`UpdateInput`，每次在`GameClass`中调用`FrameMove`时，都会通过`Values`属性调用该方法。

```
Public Sub UpdateInput()

    Dim State As MouseState = Device.CurrentMouseState

    ActualMouseControlValues.Yaw = State.X

    ActualMouseControlValues.Pitch = State.Y

    Dim ButtonStatus As Byte() = State.GetMouseButtons()
    If ButtonStatus(0) <> 0 Then
        ActualMouseControlValues.FireButtonPushed = True
    Else
        ActualMouseControlValues.FireButtonPushed = False
    End If

    If ButtonStatus(1) <> 0 Then
        ActualMouseControlValues.ThrustButtonPushed = True
    Else
        ActualMouseControlValues.ThrustButtonPushed = False
    End If

End Sub 'UpdateInput
```

该方法仅报告鼠标在 X 轴和 Y 轴上的位置变化，以及左键或右键是否被按下。在此示例中，你将左键映射为开火动作，右键映射为推进动作。更高级的做法是允许用户输入配置数据，以便他们可以将动作映射到任意选择的按钮上。

在介绍`GameClass`之前，你需要了解每种摄像机模式的工作原理。请记住，我们提到了三种摄像机模式：

- **座舱视角：** 你仿佛置身于飞船内部来观察游戏环境。
- **追逐视角：** 你仿佛位于飞船后方上方来观察游戏环境。
- **固定视角：** 该视角位于游戏环境中心，始终指向玩家的飞船。

你将看到每种摄像机模式如何在`GameClass`中得到支持，这意味着是时候详细讨论`GameClass`了（太好了！）。你需要在类开头添加几个变量来支持键盘输入和鼠标追踪，但请注意，你将`PlayerShip`改为了`Ship`对象。

```
Private PlayerShip As Ship = Nothing '从 PositionedMesh 更改而来
```

你的构造函数还必须包含鼠标输入和音效处理程序。

```
Input = New InputClass(Me)

MouseInputControl = New MouseInput(Me)

AddHandler Me.MouseMove, AddressOf GameClass_MouseMove
CameraView = New Camera

SoundHandlerInstance = New SoundHandler(Me)
```

`GameClass.MouseMove`方法实际上会生成游戏所需的 X 轴和 Y 轴变化量，这些变化量在`FrameMove`方法中使用。当然，现在你应该对`FrameMove`的功能非常熟悉，并且同样能轻松理解该方法中的新变化。不过，我们仍想详细说明摄像机模式是如何支持的。摄像机模式在`FrameMove`方法末尾附近的一小段代码中处理。

```
Select Case CameraViewMode

    Case CameraMode.ChaseMode
        Dim ChaseMatrix As Matrix = Matrix.Translation(0, 6, -14)
        ChaseMatrix = Matrix.Multiply(ChaseMatrix, _
            PlayerShip.Position.WorldMatrix)
        ViewMatrix = Matrix.Invert(ChaseMatrix)
        SpaceSphereLocation = PlayerShip.Position.Location

    Case CameraMode.CockpitMode
        ViewMatrix = Matrix.Invert(PlayerShip.Position.WorldMatrix)
        SpaceSphereLocation = PlayerShip.Position.Location

    Case CameraMode.Fixed
        CameraView.Point(0, 0, 0, PlayerShip.Position.XPos, _
            PlayerShip.Position.YPos, PlayerShip.Position.ZPos)
        ViewMatrix = CameraView.ViewMatrix
        SpaceSphereLocation = New Vector3(0, 0, 0)

End Select
```

在`ChaseMode`中，你将摄像机设置在飞船上方 6 个单位、后方 14 个单位的位置。你还必须对矩阵进行求逆运算，以确保鼠标移动在视觉上与场景变化相对应。如果去掉矩阵求逆，你会得到一些非常奇怪的移动效果。

座舱模式类似，只是摄像机被放置在飞船模型内部。追逐模式和座舱模式的一个有趣之处在于，`SpaceSphere`以玩家当前位置为中心。这意味着当玩家在游戏环境中移动时，`SpaceSphere`会随飞船一起移动。这保证了玩家永远不会飞出模拟宇宙的边界。

`FixedMode`简单地将摄像机置于中心位置，并使用`Point`函数将摄像机指向玩家的当前位置。我们建议你额外添加几种摄像机模式，以便熟悉管理不同视角的方法。

至此，你已经完成了第 6 步。尽管`GameClass`还有一些其他变化，例如`ProcessInput`方法中的变化，但我们认为你现在应该已经足够熟悉这些较简单的改动，因此我们不再逐行解释代码中的每个变化。你现在几乎拥有一个可玩的游戏了，唯一缺少的就是一个对手，这将引导我们进入第 7 步。

## 第 7 步：为单人游戏添加一个简单的对手

在详细介绍如何启用网络支持之前，你首先需要创建一个对手来测试你在第 6 步中开发的代码。具体来说，你必须确保碰撞检测正常工作。让我们思考一下这一步需要做什么：

- 在游戏空间的某个位置创建一个对手飞船。
- 让对手飞船以简单的方式移动（嘿，射击不动的目标可没意思）。
- 验证玩家发射的炮弹能否击毁对手。
- 验证与对手相撞是否会导致双方飞船毁灭。

如果一切操作正确，你会看到红色的对手飞船发出爆炸声并消失（见图 6-15）。我们将把视觉爆炸效果留到下一章介绍。

**图 6-15.** 向对手开火

好消息是，这一步你不需要向游戏中添加任何新类。更好的消息是，为这一步添加一个对手飞船将非常简单。首先，在`GameClass`开头添加一个名为`opponentShip`的新`Ship`实例。同时，在这一步中将摄像机模式改为`ChaseMode`。虽然固定模式在视觉上很有趣，但用那种方式有效追击对手很困难。

唯一重要的变化在`FrameMove`方法中，你添加了一些额外功能来支持对手飞船。

```markdown
```
PlayerShip.TestShip(OpponentShip)

OpponentShip.SetThrust(True, ElapsedTime)

OpponentShip.YawPitchRoll(250, 0, ElapsedTime)
```
```