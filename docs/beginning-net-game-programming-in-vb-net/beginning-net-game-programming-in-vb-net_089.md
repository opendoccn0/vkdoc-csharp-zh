# 第 6 章

*第 5 步：在空间中移动*

这一次，你将迈出一小步，添加在空间中移动相机视点的能力。由于你的游戏区域是一个巨大的空心球体，你将在其中心放置一个飞船网格，以便在移动相机时有东西可看。此外，你还要在屏幕顶部添加一个便捷的文本字符串。这个字符串可用于任何符合你需求的目的，但在这里，你将用它来显示当前相机的位置。

让我们沿用第 4 步中向你展示的模式，先查看支持类，再研究 `GameClass` 的修改。但首先要问的问题是：“我需要做什么？”当然，你需要的是在游戏环境中创建一个视点（相机），然后以任意方式移动该视点。那么，让我们考虑一下你需要做什么：

-   在世界坐标空间内的任意位置创建相机。
-   沿所有三个轴移动相机，既可以基于相机当前位置进行相对移动，也可以直接将其定位到给定坐标进行绝对移动。
-   沿所有三个轴旋转相机，同样可以是相对旋转或绝对旋转。
-   让相机指向特定方向。

让我们思考一下。你需要编写一个类来追踪其在游戏空间中的位置和方向。用伟大的尤吉·贝拉的话来说：“这又是似曾相识的感觉！”没错，`Camera` 类与 `WorldPosition` 类有许多相似之处。不幸的是，它们之间的差异足够微妙，以至于创建一个通用类并不特别容易。

出于本游戏的目的，你将它们保留为独立的类。此外，由于你已经理解了 `WorldPosition` 类的功能，而 `Camera` 类是 `WorldPosition` 的功能近亲，因此本章将不再展示其源代码。

现在，你可以准备查看 `GameClass` 的修改了。同样，一旦构建好支持类，修改 `GameClass` 就很容易了。让我们再次回顾一下你希望在这个演示中实现的目标：

-   在游戏环境中放置相机，并观察位于世界坐标原点的一个物体。
-   移动相机。
-   以文本形式显示相机的位置和方向。

*Spacewar3D：网格、缓冲区和纹理，天哪！*

非常简单。首先，在 `GameClass` 的开头创建一个相机和飞船对象，并设置一个字符串来处理文本消息。你将其命名为 `debugText`，并使用一个特殊的调试标志，以便轻松开启或关闭它。

```
Private SpaceSphere As PositionedMesh = Nothing
Private PlayerShip As PositionedMesh = Nothing
Private CameraView As Camera = Nothing
Private ActualDebugText As String

Public Property DebugText() As String
    Get
        Return ActualDebugText
    End Get
    Set(ByVal Value As String)
        ActualDebugText = Value
    End Set
End Property

Private Debugging As Boolean = True
```

你还需要创建一个新的 `Camera` 类实例，并在 `GameClass` 构造函数内将其赋值给 `Camera` 对象，不过我们将跳过显示那一行代码。重要的工作将在你初始化并渲染场景时进行。

`InitializeDeviceObjects` 方法现在被修改为支持放置相机和创建飞船网格。

```
Protected Overrides Sub InitializeDeviceObjects()
    DrawingFont = New Direct3D.Font(Device, ActualFont)
    CameraView.Point(0, 5, -30, 0, 0, 0)
    SpaceSphere = New PositionedMesh(Device, "SpaceSphere.X")
    PlayerShip = New PositionedMesh(Device, "WhiteShip.X")
End Sub
```

除了修改 `InitializeDeviceObjects` 方法，你还包含了一个更复杂的 `RestoreDeviceObject`，它负责设置初始光照并定位你的 `PlayerShip` 模型。

```
Protected Overrides Sub RestoreDeviceObjects(ByVal Sender As System.Object, _
    ByVal E As System.EventArgs)
    Device.RenderState.Ambient = Color.FromArgb(150, 150, 150)
    Device.RenderState.SpecularEnable = True
    Device.Lights(0).Type = LightType.Directional
    Device.Lights(0).Direction = New Vector3(0, -1, -1)
    Device.Lights(0).Diffuse = Color.White
End Sub
```



