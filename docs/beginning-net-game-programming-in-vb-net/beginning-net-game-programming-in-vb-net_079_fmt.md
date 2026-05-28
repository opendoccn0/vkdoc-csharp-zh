# 第 5 章

...

仅在未启用黑洞选项时绘制太阳。

```
If Not `BlackHole` Then
    `Sun.Draw(SurfaceSecondary)`
End If
`SurfacePrimary.Draw(SurfaceSecondary, DrawFlags.DoNotWait)`
`PlaySounds(OtherShipSounds)`
Catch `E` As `SurfaceLostException`
    ' 如果省电模式启动或出于其他任何原因，表面可能会丢失。
    `CreateSurfaces()`
End Try
```

主循环到此结束。接下来快速看一下你调用的用于处理输入的 `HandleKeys()` 方法。如果你曾使用 DirectX 向导启动过应用程序，可能会注意到它的结构与向导为你设置的方式略有不同。当你使用向导并勾选包含 DirectInput 的选项时，它会为你创建一个名为 `dinput.cs` 的类文件，并向你的主类添加一个委托，用于将输入消息发送到你的应用程序。

当以这种方式设置时，所有按键检查逻辑都放在 `InputClass` 中。更好的做法是在游戏类中进行按键检查，因此你将在 `InputClass` 中创建一个名为 `GetKBState()` 的公共方法，该方法将返回当前的键盘状态。

这样一来，所有按键检查都将位于游戏类的 `HandleKeys()` 方法中，而输入类则更加通用，可以在其他项目中使用。以下是 `GetKBState` 方法。注意你再次添加了 `Thread.Sleep(2)` 调用。这些调用可以防止你的游戏因过于频繁地尝试重新获取键盘设备而占用处理器资源。

```
Public Function GetKBState() As KeyboardState
    Dim State As KeyboardState = Nothing
    Try
        State = LocalDevice.GetCurrentKeyboardState()
    Catch
        Do
            Application.DoEvents()
            Try
                LocalDevice.Acquire()
            Catch
                Thread.Sleep(2)
                GoTo ContinueDo1
            End Try
            Exit Do
ContinueDo1:
        Loop While True
    End Try
    Return State
End Function 'GetKBState
```

`HandleKeys()` 只是一系列简单的条件判断，用于检查你关心的按键当前是否被按下。

```
Private Sub HandleKeys()
    Dim KeyboardState As KeyboardState = Input.GetKBState() '
    If KeyboardState Is Nothing Then
        Return
    End If
    If KeyboardState(Key.LeftArrow) Then
        Ship.RotateLeft()
    End If
    If KeyboardState(Key.RightArrow) Then
        Ship.RotateRight()
    End If
    Ship.SetThrust(KeyboardState(Key.UpArrow))
    If KeyboardState(Key.LeftControl) Or KeyboardState(Key.RightControl) Then
        Ship.Shoot()
    End If
    If KeyboardState(Key.Space) Then
        Ship.EnterHyper()
    End If
    ' 游戏配置/暂停键。如果连接到其他主机，则禁用配置控件。
    If KeyboardState(Key.F2) Then
        Pause()
        If Not NetPeer.InSession Or NetPeer.IsHost Then
            GameSettings.ControlsEnabled = True
        Else
            GameSettings.ControlsEnabled = False
        End If
        GameSettings.Show()
    End If
    ' 音效键
    If KeyboardState(Key.F5) Then
        Ship.Sounds = Ship.Sounds Or Sounds.Taunt
    End If
    If KeyboardState(Key.F6) Then
        Ship.Sounds = Ship.Sounds Or Sounds.Dude1
    End If
    If KeyboardState(Key.F7) Then
        Ship.Sounds = Ship.Sounds Or Sounds.Dude2
    End If
    If KeyboardState(Key.F8) Then
        Ship.Sounds = Ship.Sounds Or Sounds.Dude3
    End If
    If KeyboardState(Key.F9) Then
        Ship.Sounds = Ship.Sounds Or Sounds.Dude4
    End If
    If KeyboardState(Key.F10) Then
        Ship.Sounds = Ship.Sounds Or Sounds.Dude5
    End If
    '按下 Escape 键退出
    If KeyboardState(Key.Escape) Then
        EndGame()
    End If
End Sub 'HandleKeys
```

输入部分就这些内容。如果你想让游戏更用户友好，可以扩展 `GameSettings` 表单，允许用户更改控制键。你可以创建一个描述按键功能的枚举，并将默认按键映射到该枚举。假设你创建了一个名为 `ControlKeys` 的枚举。那么，不再使用以下代码：

```
If KeyboardState(Key.Space) Then
    Ship.EnterHyper()
End If
```

而是这样检查输入：

```
If KeyboardState(ControlKeys.HyperSpace) Then
    Ship.EnterHyper()
End If
```

允许可配置输入总是一个好主意，因为每个人对最佳按键设置都有不同的看法。你会注意到，此版本 Spacewar 中使用的按键与 Eric 原始版本中的不同。

## DirectPlay

升级中一项较大的改动是用 `DirectX.DirectPlay` 替换了 `System.Net.Sockets` 命名空间。DirectX 9 Visual C# 向导会为你创建 `PlayClass`，并将其配置为向 `Main` 类发送 1 字节的消息。以此为基础，你将 `PlayerCreated`、`PlayerDestroyed` 和 `MessageReceived` 事件处理程序移入 `GameClass`，并向 `PlayClass` 添加用于发送玩家和分数更新的方法。让我们看一下 `PlayClass` 的构造函数（位于 `dplay.cs` 中）：


```
Public Sub New(Game As GameClass)
    Me.Game = Game
    Me.PeerObject = PeerObject
    ' 初始化你的点对点网络对象。
    PeerObject = New Peer()
    ' 设置事件处理程序
    AddHandler PeerObject.PlayerCreated, AddressOf Game.PlayerCreated
    AddHandler PeerObject.PlayerDestroyed, AddressOf Game.PlayerDestroyed
    AddHandler PeerObject.Receive, AddressOf Game.DataReceived
    AddHandler PeerObject.SessionTerminated, AddressOf SessionTerminated
    ' 使用 DirectPlay 连接向导创建你的加入会话。
    Connect = New ConnectWizard(PeerObject, AppGuid, "SpacewarDX9")
    Connect.StartWizard() '
    InSession = Connect.InSession
    If InSession Then
        IsHost = Connect.IsHost
    End If
End Sub 'New
```

构造函数为你关心的事件设置了事件处理程序，然后调用了 DirectPlay 连接向导的 `StartWizard()` 方法。该向导负责枚举服务提供者和搜索主机，因此你只需检查是否已连接，如果已连接，则检查你是否是会话的主机。
