# 第 6 章

图 6-16. 笛卡尔坐标到极坐标转换
`Atan2` 函数返回一个以弧度为单位的角度，该角度是两个输入值的商。请记住，正切函数的定义是三角形的对边除以邻边。当你需要将两点之间的距离转换为角度分量时，此函数非常有用。在此场景中，你需要将玩家与对手之间的距离进行转换。

最终结果是，你现在有了可供箭头网格使用的角度值，使其能够确定指向方向。

在 `GameClass` 内部，你将执行一些有趣的 `DirectX` 魔法来渲染 `BGPointer` 显示。此技术与某些游戏用于渲染后视镜显示、俯视地图显示，甚至是在模拟显示器上渲染实时视频源的技术完全相同。该技术的实现方式是将摄像机指向特定方向，然后将视图渲染到纹理表面而非屏幕上。完成后，你可以将新纹理放置在任何所需位置。

为了实现这种显示，你需要创建两个纹理：一个用于渲染箭头，另一个用于显示面板。你还需要创建一个特殊的 `RenderToSurface` 实例（类似于一个微型渲染引擎），以及一个 `Surface` 实例（可以将其视为通常渲染到的屏幕设备的替代品）。

```vb
Private BgPointerTexture As Texture = Nothing
Private VectorPanel As Texture = Nothing
Private Rts As RenderToSurface = Nothing
Private RenderSurface As Surface = Nothing
Private ActualBgPointer As BgPointer = Nothing
Private Range As Integer = 0
```

在 `InitializeDeviceObjects` 方法的末尾，你将创建 `BGPointer` 和 `RenderToSurface` 渲染器。你还需要创建一个特殊的纹理来保存面板图像。

Spacewar3D：网格、缓冲区和纹理，天哪！

```vb
ActualBgPointer = New BGPointer(Device)
VectorPanel = TextureLoader.FromFile(Device, _
    MediaUtilities.FindFile("VectorPanel.Png"))
Rts = New RenderToSurface(Device, 128, 128, Format.X8R8G8B8, _
    True, DepthFormat.D16)
```

`rts` 实例将具有固定的 128×128 单位大小（相对于世界空间，而非屏幕像素）。这表示你将用于渲染 `BGPointer` 箭头的空间。实际的渲染表面将在 `RestoreDeviceObjects` 方法中创建。

`Render` 方法包含两个新部分。第一部分是方法开始时对 `RenderBGPointer` 的调用，第二部分是渲染过程的最后一步，即将生成的纹理作为精灵渲染到屏幕空间。让我们先看看 `RenderBGPointer`。

```vb
Private Sub RenderBGPointer()
    Dim View As New Viewport
    View.Width = 128
    View.Height = 128
    View.MaxZ = 1.0F
    Dim CurrentViewMatrix As Matrix = Device.Transform.View
    Rts.BeginScene(RenderSurface, View)
    Device.Clear(ClearFlags.Target Or ClearFlags.ZBuffer, Color.Black, 1.0F, 0)
    If PlayerShip.State = ShipState.Normal And _
        OpponentShip.State = ShipState.Normal Then
        Dim PointerViewMatrix As Matrix = Matrix.Translation(0, 2, -15)
        PointerViewMatrix = Matrix.Multiply(PointerViewMatrix, _
            PlayerShip.Position.WorldMatrix)
        Device.Transform.View = Matrix.Invert(PointerViewMatrix)
        ActualBgPointer.Render()
        DrawingFont.DrawText(Nothing, "Range: " + Range.ToString(), _
            New Rectangle(2, 2, Me.Width, Me.Height), _
            DrawTextFormat.NoClip Or DrawTextFormat.ExpandTabs Or _
            DrawTextFormat.WordBreak, Color.LimeGreen)
    End If
    Rts.EndScene(Filter.Linear)
    Device.Transform.View = CurrentViewMatrix
End Sub 'RenderBGPointer
```

## 第 6 章 (续)

第一行创建了一个新的视口，这是供 `RenderToSurface` 实例 `rts` 使用的另一个投影空间。此处的渲染过程使用 `rts` 作为渲染引擎。`rts` 执行的所有渲染结果都会渲染到 `renderSurface` 上，这是你稍后在 `Render` 方法中将要使用的纹理。在此例中，你将箭头视图设置在稍微靠上且靠后的位置，就像使用追踪摄像机跟随飞船一样。设置好视图矩阵后，你同时渲染箭头和到对手飞船的距离。渲染完成后，你恢复原始视图矩阵并返回到 `Render` 方法。

最后一步是将整个指针“组件”渲染到屏幕的一部分上。你通过一个简单的精灵渲染块来完成此操作。

```vb
'渲染我们的瞄准指针
Dim PointerSprite As New Sprite(Device)
Try
    PointerSprite.Begin(SpriteFlags.AlphaBlend)
    PointerSprite.Draw(BgPointerTexture, New Rectangle(0, 0, 128, 128), _
        New Vector3(0, 0, 0), _
        New Vector3(42, Me.Height - 250, 0), Color.White)
    PointerSprite.Transform = Matrix.Identity
    PointerSprite.Draw(VectorPanel, New Rectangle(0, 0, 193, 173), _
        New Vector3(0, 0, 0), _
        New Vector3(10, Me.Height - 282, 0), Color.White)
    PointerSprite.End()
Finally
    PointerSprite.Dispose()
End Try
```

如你所见，最后一步非常简单。你渲染了两个独立的精灵纹理：`BGPointer` 的图像和面板图像。

现在运行程序，你应该会看到新的 `BGPointer` 显示，它将帮助你更轻松地让对手葬身火海，如图 6-17 所示。

### 步骤 9：完成游戏

要完成一个功能完整的游戏，你只需添加通过网络与另一名对手对战并计分的能力。这是另一个可以大量复用原始 `Spacewar` 游戏的领域。除了一些小的修改（将某些 2D 类型改为 3D 类型）之外，你可以完全复用 `GameStates`、`MessageType`、`PlayerUpdateStruct`、`ShotUpdateStruct` 和 `RemotePlayer` 类。网络代码的其他部分也基本保持不变。不过，你仍然需要对 `GameClass` 进行一些修改。

你需要做的第一件事是更新 `FrameMove`，使其能够感知对手玩家的存在。你首先要确保向对手发送了玩家当前状态的更新。

```
' 向远程玩家发送我们的飞船更新
`SendMyPlayerUpdate()`
' 如果没有远程玩家，则让另一艘飞船绕圈飞行作为靶子。
' 理想情况下，我们应该从 `Ship` 类派生一个 `AI` 控制的飞船并使用它。
If Not `RemotePlayerActive` Then
    `OpponentShip.SetThrust(True, ElapsedTime)`
    `OpponentShip.YawPitchRoll(250, 0, ElapsedTime)`
    `OpponentShip.TestShip(PlayerShip)`
End If
`OpponentShip.UpdatePosition(ElapsedTime)`
`OpponentShip.UpdateState(ElapsedTime)`
```

图 6-17. 使用 `BGPointer` 定位对手