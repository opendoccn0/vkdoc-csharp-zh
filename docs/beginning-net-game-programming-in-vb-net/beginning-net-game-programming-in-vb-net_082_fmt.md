# 第 6 章

`Public Sub New()`

此时首先调用 `GraphicsSample` 的构造函数。

`Me.MinimumSize = New Size(200,100)`

`Me.Text = "Direct3DTestVB"`

`Audio = New AudioClass(Me)`

`Play = New PlayClass(Me)`

`Input = New InputClass(Me, audio, play)`

`DrawingFont = New GraphicsFont("Arial", System.Drawing.FontStyle.Bold)`

`End Sub`

一旦你在 `Main` 类中调用 `CreateGraphicsSample`，事情就开始变得复杂了。另请注意，`CreateGraphicsSample` 是在 `GraphicsSample` 类中实现的。让我们看看这里发生了什么：

`Public Function CreateGraphicsSample() As Boolean`

`EnumerationSettings.ConfirmDeviceCallback = New D3DEnumeration.ConfirmDeviceCallbackType(AddressOf Me.ConfirmDevice)`

`EnumerationSettings.Enumerate()`

`If OurRenderTarget.Cursor Is Nothing Then`

`' 设置默认光标`

`OurRenderTarget.Cursor = System.Windows.Forms.Cursors.Default`

`End If`

`' 如果我们的渲染目标是主窗口，并且我们尚未设置忽略菜单，则添加我们的菜单`

`If OurRenderTarget Is Me And IsUsingMenus Then`

`Me.Menu = MnuMain`

`End If`

`Try`

`ChooseInitialSettings()`

`' 初始化应用程序计时器`

`DXUtil.Timer(DirectXTimer.Start)`

`' 初始化应用程序的自定义场景内容`

`OneTimeSceneInitialization()`

`' 为应用程序初始化 3D 环境`

`InitializeEnvironment()`

`Catch D3de As SampleException`

`HandleSampleException(D3de, ApplicationMessage.ApplicationMustExit)`

`Return False`

`Catch`

`HandleSampleException(New SampleException(), _`

`ApplicationMessage.ApplicationMustExit)`

`Return False`

`End Try`

`' 应用程序已准备就绪`

`Ready = True`

`Return True`

`End Function 'CreateGraphicsSample`

你首先应该认识到的是此应用程序中委托的使用。第一行将一个方法赋值给 `D3DEnumeration` 类中定义的 `ConfirmDeviceCallback` 委托，`D3DEnumeration` 是一个辅助类，用于查找可用的适配器和设备。

`GraphicsClass` 有八个可重写（虚拟）方法，允许你自定义应用程序需求。这八个方法位于 `GraphicsClass` 的开头附近，如下所示：

```vb
' 应用程序创建的 3D 场景的可重写函数
Protected Overridable Function ConfirmDevice
(ByVal Caps As Caps, ByVal VertexProcessingType As VertexProcessingType, ByVal AdapterFormat As Format, ByVal BackBufferFormat As Format) As Boolean
    Return True
End Function 'ConfirmDevice

Protected Overridable Sub OneTimeSceneInitialization()
    ' 不执行任何操作
End Sub 'OneTimeSceneInitialization

Protected Overridable Sub InitializeDeviceObjects()
    ' 不执行任何操作
End Sub 'InitializeDeviceObjects

Protected Overridable Sub RestoreDeviceObjects
(ByVal Sender As System.Object, ByVal E As System.EventArgs)
    ' 不执行任何操作
End Sub 'RestoreDeviceObjects

Protected Overridable Sub FrameMove()
    ' 不执行任何操作
End Sub 'FrameMove

Protected Overridable Sub Render()
    ' 不执行任何操作
End Sub 'Render

Protected Overridable Sub InvalidateDeviceObjects
(ByVal Sender As System.Object, ByVal E As System.EventArgs)
    ' 不执行任何操作
End Sub 'InvalidateDeviceObjects

Protected Overridable Sub DeleteDeviceObjects
(ByVal Sender As System.Object, ByVal E As System.EventArgs)
    ' 不执行任何操作
End Sub 'DeleteDeviceObjects
```

正如你在“不执行任何操作”部分所看到的，如果你不重写提供的方法，你的应用程序将不会发生任何事情。但是，`ConfirmDevice` 方法默认返回 `true`，因为该方法需要返回一个值。如果你没有在其中放置 `Return True`，程序将无法编译。稍后你将重新审视这些方法中的大部分，并实现所需的方法。让我们回到 `CreateGraphicsSample` 方法。

`CreateGraphicsSample` 中令人感兴趣的部分在 `try` 块中。`ChooseInitialSettings` 方法依次调用两个方法：`FindBestFull-screenMode` 和 `FindBestWindowedMode`。我们不打算深入探讨每个方法的细节，但我们会指出两者高度相似，并且都像我们在第 3 章早期所做的那样检查 DirectX 设备和适配器值。

下一步是启动计时器，然后调用 `OneTimeSceneInitialization` 方法。你会记得 `OneTimeSceneInitialization` 是一个默认不执行任何操作的虚拟方法。你不会使用此方法，但如果你有一些与视觉场景相关的特殊设置例程，那么这就是要实现的方法。

最后，在从 `CreateGraphicsSample` 返回“true”值之前，你将调用 `InitializeEnvironment`。它的工作是设置呈现参数、初始化 Direct3D 设备以及设置设备的事件处理程序。`InitializeEnvironment` 方法类似于 Space Donuts 中的 `Initialize` 方法，但在涵盖可用不同设置方面更加彻底，因此我们也将跳过此方法的细节（我们相信你无论如何都希望尽快开始查看游戏代码）。

此时，假设在 `CreateGraphicsSample` 方法期间没有引发异常，则所有设置都已就绪，可以启动主游戏循环，该循环在 `Main` 类的最后一行通过调用 `graphics.Run()` 来启动。`Run` 方法的核心应该看起来非常熟悉，因为它看起来与第 3 章中的渲染循环类型几乎相同。

```vb
MainWindow.Show()
While MainWindow.Created
    FullRender()
    System.Windows.Forms.Application.DoEvents()
End While
```

尽管这种方法不同于 Space Donuts 中使用的 `OnPaint` 方法，但它同样有效，并且你应该习惯在未来看到这两种方法。实际上还有其他几种处理游戏循环的方法，但这两种可能是最常见的方法。

当然，你应该很快认识到循环的核心在于 `FullRender` 方法，如果你查看 `FullRender` 方法，你会发现它本质上是对 `Render3DEnvironment` 方法调用的一个简单包装。

# 第 6 章

`Render3DEnvironment` 调用首先测试设备是否丢失，并尝试在可能的情况下恢复它。然后它会记录经过的时间，并在渲染未暂停时调用 `FrameMove` 方法。在演示程序中，`FrameMove` 没有实现，因为场景中没有物体在移动。

你很快就会看到程序如何响应键盘输入。与此同时，你的下一步是调用虚拟方法 `Render`，该方法在 `GraphicsClass` 代码中实现。

```
Protected Overrides Sub Render()
    Input.GetInputState()
    '将后台缓冲区清除为蓝色
    Device.Clear(ClearFlags.Target Or ClearFlags.ZBuffer, Color.Blue, 1.0F, 0)
    '开始场景
    Device.BeginScene()
    Device.Lights(0).Enabled = True
    ' 设置世界、视图和投影矩阵
    Dim M As New Matrix()
    If (Destination.Y <> 0) Then
        Y += DXUtil.Timer(DirectXTimer.GetElapsedTime) * (Destination.Y * 25)
    End If
    If (Destination.X <> 0) Then
        X += DXUtil.Timer(DirectXTimer.GetElapsedTime) * (Destination.X * 25)
    End If
    M = Matrix.RotationY(Y)
    M = Matrix.Multiply(M, Matrix.RotationX(X))
    Device.Transform.World = M
    Device.Transform.View = Matrix.LookAtLH(New Vector3(0.0F, 3.0F, -5.0F), _
        New Vector3(0.0F, 0.0F, 0.0F), New Vector3(0.0F, 1.0F, 0.0F))
    Device.Transform.Projection = Matrix.PerspectiveFovLH(Math.PI / 4, _
        1.0F, 1.0F, 100.0F)
    ' 渲染茶壶。
    Teapot.DrawSubset(0)
    Device.EndScene()
End Sub
```

对 `Input.GetInputState()` 的调用应该很熟悉，因为它遵循了你在 Space Donuts 中使用 DirectInput 时遵循的相同模式。

不同之处在于，`DirectInput` 状态并非直接返回给您的 `GraphicsClass`，而是传输给 `DirectPlay` 会话中的所有侦听器。如果您在向导中没有勾选 `DirectPlay` 选项，那么目标值本应是调用 `GetInputState` 时的返回值。对于 `GraphicsClass` 而言，该侦听器是 `MessageArrived` 方法，它会设置目标值，并可选地播放一些音频缓冲区。

其余代码与早期的 DirectX 示例类似，但有两个例外：

- 多个 `Transform` 坐标空间

- 对 `Teapot.DrawSubset(0)` 的调用

在深入探讨不同的坐标空间之前，最好先研究一下对 `Teapot.DrawSubset` 的调用。本质上，一个网格可以由多个子集组成，每个子集都与一个纹理和材质相关联（材质值决定了模型反射光线的外观）。在本例中，茶壶只有一个子集，即顶层子集，其索引始终为零。通过调用 `Teapot.DrawSubset`，您是在告诉 DirectX 渲染该特定网格中定义的所有多边形。

## 变换坐标空间

`Direct3DTest` 应用程序的最后一个主题是变换坐标空间。您会注意到设备中存在三种不同的空间。它们是：

- **世界空间：** 这是程序运行时所有渲染对象所在的坐标空间。网格最初存在于它们自己的坐标空间（称为*局部空间*或*模型空间*）中，因此对网格要做的第一件事就是将其变换到世界空间，通常通过平移、旋转和缩放来实现。

- **观察空间：** 这是您观察世界的方向性空间，有时也称为*摄像机空间*。它决定了您在世界空间中观察事物的方式。

- **投影空间：** 该空间描述了裁剪后的视景体。它源自观察空间，但也决定了诸如视野、观察深度和透视畸变等因素。可以将投影空间想象成相机上的镜头（一般来说）。

还有另外两个空间，即裁剪空间和屏幕空间，但本书中我们只关注最初提到的三个空间。

## 添加第二个模型

让我们看看茶壶和盒子这两个模型是如何被变换和观察，从而使茶壶看起来放在盒子上的。您会注意到，这两个模型在其局部空间中的坐标范围大致相同。为方便起见，我们在 `Spacewar3D` 媒体目录中包含了茶壶和盒子的 `.x` 网格文件的文本可读版本。盒子在 `x`、`y` 和 `z` 坐标上占据 -1.0 到 1.0 的范围。茶壶在局部空间中也大致占据相同的坐标范围。

现在，让我们修改 `Direct3DTest` 代码以同时容纳这两个模型。在您的 `GraphicsClass` 中像这样声明一个盒子：

```
Private Teapot As Mesh = Nothing
Private Box As Mesh = Nothing
```

然后在 `InitializeDeviceObects` 方法中创建盒子。您将为其指定大小为 1.5，以便更清楚地看到两者如何重叠。

```
Teapot = Mesh.Teapot(Device)
Box = Mesh.Box(Device, 1.5f, 1.5f, 1.5f)
```

最后一步是将盒子添加到您的 `Render` 方法中。

```
Teapot.DrawSubset(0)
Box.DrawSubset(0)
```

当您运行程序时，会看到两个对象彼此重叠渲染，如图 6-5 所示。这显然是不理想的。相反，您希望茶壶看起来放在盒子上。这就是变换重要的原因。让我们看看如何通过修改世界变换来创建这种外观。

两个未经变换的模型在渲染时，其原点基本上都在每个模型的中心。由于盒子高 1.5 个单位，您将把盒子向下移动该量，并将茶壶向上移动相同的量。让我们看看使用新的矩阵变换代码后渲染效果会是什么样子。

```
M = Matrix.Translation(0.0F, 1.5F, 0.0F)
M = Matrix.RotationY(Y)
M = Matrix.Multiply(M, Matrix.RotationX(X))
Device.Transform.World = M
' 渲染茶壶。
Teapot.DrawSubset(0)

M = New Matrix
M = Matrix.Translation(0.0F, -1.5F, 0.0F)
M = Matrix.Multiply(M, Matrix.RotationY(Y))
M = Matrix.Multiply(M, Matrix.RotationX(X))
Device.Transform.World = M
' 渲染盒子。
Box.DrawSubset(0)
```

完成这些更改后，您会看到茶壶看起来放在盒子顶部，并且两个模型似乎作为一个整体旋转，如图 6-6 所示。

您会注意到，您将矩阵平移添加为矩阵变换的第一部分。这实际上违背了我们在第 4 章中指出的“经验法则”，即矩阵平移最后执行。这是因为您希望模型随着光标输入而移动。如果您像以下代码那样最后进行平移，您会发现模型会“原地”旋转，而不是看起来像一个整体旋转：

```
M = Matrix.Multiply(M, Matrix.RotationX(X))
M = Matrix.Multiply(M, Matrix.RotationY(Y))
M = Matrix.Translation(0.0F, -1.5F, 0.0F)
```

## 设置观察空间与投影空间

设置观察空间相对简单。在此示例中，您创建了一个左手系“观察”矩阵，该矩阵接受三个 `Vector3` 参数。

```
Device.Transform.View = Matrix.LookAtLH( new Vector3( 0.0f, 3.0f,-5.0f ), _
    New Vector3( 0.0f, 0.0f, 0.0f ), New Vector3( 0.0f, 1.0f, 0.0f ) )
```

第一个参数告诉您的摄像机它在世界坐标中的位置。第二个参数告诉摄像机指向哪个方向。最后一个参数是一个单位向量，告诉摄像机哪个方向是“上”。在本例中，摄像机位于原点稍上方，距离原点五个单位，朝向您（观察者）。然后摄像机直接指向原点，并定向为摄像机的“上”方向沿 `y` 轴正方向。

最后一个变换，即投影空间，设置了您的摄像机将拥有的视野（FOV）。

```
Device.Transform.Projection = Matrix.PerspectiveFovLH( _
    CSng(Math.PI) / 4, 1.33f, 1.0f, 100.0f )
```

投影只有四个简单的参数。第一个参数设置视野，即被观察空间的“宽度”。它以弧度表示，通常为 45 度视角（`1/4 * Math.PI`）。第二个参数指定视图的宽高比。这通常是窗口宽度除以窗口高度（在标准显示器上，比值为 `1.33`）。第三个参数定义近平面。任何渲染时比近平面更靠近摄像机的对象都会被丢弃。第四个参数，即远平面，与之类似。它会丢弃超出远平面的对象。这四个参数严格定义了一个三维形状，称为*视锥体*。任何不在视锥体内的对象在渲染开始前就会被丢弃。这可以在渲染期间节省大量时间，因为只有从摄像机视角可能可见的对象才会被渲染。

图 6-7 粗略展示了如何将两个模型平移到世界空间中。