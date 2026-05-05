# 第 5 章

如果 `NetPeer.InSession` 则

如果 `NetPeer.IsHost` 则

`GameSettings.ControlsEnabled = True`

`NetPeer.SendGameState(GameStates.Running)`

否则

`GameSettings.ControlsEnabled = False`

结束如果

结束如果

`GameState = GameStates.Running`

结束子程序 'Initialize

在 `CreateSurfaces()` 方法中，你创建了两个表面：主表面（即可见部分）和辅助表面（用于累积所有正在绘制的对象）。当你进入渲染方法时，你会看到所有内容都绘制在辅助表面上，然后一次性将整个缓冲区绘制（复制）到主表面。

```
Private Sub CreateSurfaces()
    Dim Desc As New SurfaceDescription()
    Dim Caps As New SurfaceCaps()
    LocalClipper = New Clipper(LocalDevice)
    LocalClipper.Window = Owner
    Desc.SurfaceCaps.PrimarySurface = True
    If Nothing <> SurfacePrimary Then
        SurfacePrimary.Dispose()
    End If
    SurfacePrimary = New Surface(Desc, LocalDevice)
    SurfacePrimary.Clipper = LocalClipper
    Desc.Clear()
    Desc.SurfaceCaps.OffScreenPlain = True
    Desc.Width = SurfacePrimary.SurfaceDescription.Width
    Desc.Height = SurfacePrimary.SurfaceDescription.Height
    If Nothing <> SurfaceSecondary Then
        SurfaceSecondary.Dispose()
    End If
    SurfaceSecondary = New Surface(Desc, LocalDevice)
    SurfaceSecondary.FillStyle = 0
End Sub 'CreateSurfaces
```

![图片 89](img/index-275_1.jpg)

4010ch05.qxd 8/20/04 2:28 PM 第 255 页

*太空大战！*

*主游戏循环*

`MainLoop()` 是一个公共方法，由 `Main` 类的 `StartLoop()` 方法调用。所有逐帧逻辑都在这里发生。

它做的第一件事是检查自上一帧以来经过了多少时间。如果经过的时间不够，它就会返回。`DXUtil` 类有一个名为 `Timer` 的静态方法，可以非常轻松地跟踪帧时间。你早在 `GameClass` 构造函数中就启动了计时器，因此 `DXUtil.Timer(DirectXTimer.GetElapsedTime)` 将返回自上次调用 `GetElapsedTime` 以来经过的时间。帧之间的最小时间量可以通过 `GameSettings` 表单上的 `GameSpeedSlider` 控件进行调整。如果你不控制帧之间的时间，游戏中的所有飞船将以不同的速度移动和旋转。在速度快的机器上，飞船几乎无法控制。尝试将 `MinFrameTime` 设置为 0，亲自体验一下。

**注意** *限制帧率通常不是游戏中的最佳选择。基本上，你是在浪费本可用于其他事情的 CPU 和 GPU 时间，例如更多的 AI 计算、更好的物理效果、更高级的特效等。*

*但如果你不限制帧率，如何确保所有玩家都能以相同的速度移动？*

*秘诀是将所有移动和旋转乘以经过的时间。你不应该将飞船移动 x 个单位，而应该将其移动 x*elapsedTime 个单位。这样，如果某个玩家的机器速度很慢，该机器上帧之间的经过时间会更长，但该玩家仍然会与其他玩家移动相同的距离。拥有快速机器的玩家只会享受到更流畅的游戏体验。*

*话虽如此，在《太空大战》中限制帧率是最好的选择，因为你没有 AI，而且所有图形都基于将线条旋转固定的整数步数，而不是任意的浮点角度。*

以下是 `MainLoop()` 方法的第一部分：

```
Public Sub MainLoop()
    Dim MinFrameTime As Single = GameSettings.GameSpeed * 0.005F
    If LastFrameTime < MinFrameTime Then
        LastFrameTime += DXUtil.Timer(DirectXTimer.GetElapsedTime)
        Return
    End If
    LastFrameTime = 0F
    ...
```

4010ch05.qxd 8/20/04 2:28 PM 第 256 页

## 第 5 章

如果通过了帧时间检查，应用程序会将 `LastFrameTime` 设置为 0，然后确保游戏没有暂停。如果游戏暂停，它会在飞船名称附近显示“PAUSED”消息。然后你通过 `HandleKeys()` 方法检查输入，并清除飞船的声音标志。如果游戏处于除 `GameStates.Running` 之外的任何状态，你不需要更新屏幕，因此返回。如果游戏正在运行，你将缓冲区填充为黑色，并更新飞船的位置和状态。请注意，你将整个绘制部分包含在 `try/catch` 块中，以便捕获 `SurfaceLost` 异常。

```
Try
    If GameState = GameStates.Paused Then
        Dim Paused As New Word(PAUSED, Constants.LetterSize * 1.5F)
        Paused.Draw(SurfaceSecondary, Color.White.ToArgb(), _
            Constants.LetterSpacing * 2, New Point(WindowBounds.Left + 50, _
            WindowBounds.Top + 50))
        SurfacePrimary.Draw(SurfaceSecondary, DrawFlags.DoNotWait)
    End If

    ' 清除飞船声音标志。
    Ship.Sounds = 0

    ' 处理输入。
    HandleKeys()

    If GameState <> GameStates.Running Then
        Return
    End If

    SurfaceSecondary.ColorFill(Color.Black)
    SurfaceSecondary.DrawWidth = 1

    ' 更新我的位置，并告知其他人...
    Ship.UpdatePosition()

    ' 更新我的状态，并绘制自己...
    Ship.UpdateState()
```

接下来，你检查是否有网络会话，如果有，则将你的飞船数据发送给其他玩家。然后，你将分数、星空背景和你的飞船绘制到后台缓冲区。

```
    ' 如果有其他玩家，向他们发送你的飞船信息。
    If NetPeer.InSession And OtherPlayers.Count > 0 Then
        SendMyPlayerUpdate()
    End If

    WriteScores()
```

4010ch05.qxd 8/20/04 2:28 PM 第 257 页

*太空大战！*

```
    Stars.Draw(SurfaceSecondary)
    Dim ShipColor As Integer = Color.White.ToArgb()
    Dim ShotColor As Integer = Color.White.ToArgb()
    Ship.Draw(SurfaceSecondary, ShipColor, ShotColor)
```

现在你已经绘制了自己的飞船，需要遍历所有其他玩家的飞船，绘制它们，并执行碰撞检测例程。

```
    ' 处理其他飞船。
    ' 遍历所有其他玩家。
    For Each Player
        ' 1) 绘制飞船。
        ' 2) 检查其他飞船是否击杀了你。
        ' 3) 计算分数。
        ' 4) 检查是否需要让此飞船超时。
    Dim ShipIndex As Integer = 0
    Dim OtherShipSounds As Sounds = 0
    Dim Now As DateTime = DateTime.Now
    SyncLock OtherPlayers
        Dim Player As RemotePlayer
        For Each Player In OtherPlayers.Values
            If Not Player.Active Then
                GoTo ContinueForEach2
            End If
            Player.Ship.Draw(SurfaceSecondary, ShipColors(ShipIndex).ToArgb(), _
                ShotColor)
            ShipIndex = (ShipIndex + 1) Mod ShipColors.Length
            Ship.TestShip(Player)
            OtherShipSounds = OtherShipSounds Or Player.Ship.Sounds

            ' 如果有一段时间没有收到更新，
            ' 将该玩家标记为非活跃...
            Dim Delta As TimeSpan = Now - Player.UpdateTime
            If Delta.Seconds > Constants.RemoteTickTimeout Then
                Player.Active = False
            End If
ContinueForEach2:
        Next Player
    End SyncLock
```

在检查并绘制完所有其他玩家后，如果需要，你绘制太阳，然后将整个辅助缓冲区绘制到主缓冲区，以便你能看到它。

4010ch05.qxd 8/20/04 2:28 PM 第 258 页



