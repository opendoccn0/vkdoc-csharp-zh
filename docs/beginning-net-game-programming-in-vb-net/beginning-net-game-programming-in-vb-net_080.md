# 第 5 章

在本节稍后部分，你将在 `GameClass` 中看到事件处理程序。现在，我们先来检查 `PlayClass` 中的消息发送函数。最初，游戏计划了四种不同的消息类型：游戏参数更新、暂停游戏状态、运行游戏状态以及玩家更新。不过，你希望添加单独的消息来支持更新游戏得分。所有这些方法都非常相似。它们首先确保你拥有一个网络会话，然后创建一个新的网络数据包。你写入网络数据包的第一个字节是消息类型，这样当你的 `DataReceived` 事件处理程序接收到数据包时，它就知道如何解码后续的消息。为了简化消息类型的发送，你创建了一个如下所示的枚举：

```
Public Enum MessageType As Byte
    PlayerUpdateID
    GameParamUpdateID
    GamePaused
    GameRunning
    Add1ToScore
    Add2ToScore
End Enum 'MessageType
```

你可以看到在 `SendGameParamUpdate()` 方法中是如何使用它的：

```
Public Sub SendGameParamUpdate(Update As GameParamUpdate)
    If InSession Then
        Dim Packet As New NetworkPacket()
        Packet.Write(MessageType.GameParamUpdateID)
        Packet.Write(Update)
        PeerObject.SendTo(CInt(PlayerID.AllPlayers), Packet, 0, SendFlags.Guaranteed Or SendFlags.NoLoopback)
    End If
End Sub 'SendGameParamUpdate
```

在写出 `MessageType` 字节后，实际的更新数据会被写入数据包。你添加了一个 `GameParamUpdate` 结构体，以便更容易地处理数据。该方法的最后一行指示 DirectPlay 发送消息。`SendTo()` 方法的第一个参数是接收者。你希望用新的游戏参数更新所有玩家，因此使用了 `PlayerID.AllPlayers`。

然后你指定了网络数据包、超时时间和发送标志。这里你使用了 `SendFlags.Guaranteed` 标志，因为你希望确保每个客户端都能收到游戏更新；同时使用了 `SendFlags.NoLoopback` 标志，因为你是主机——你已经知道了新的游戏参数。如果不包含这个标志，你会收到更新消息并处理它，因为你被包含在 `PlayerID.AllPlayers` 中。

*太空大战！*

当你发送得分更新时，只需要向远程玩家发送一个字节，告诉该玩家将其得分增加一分或两分。你的计分系统会在你的飞船每次被摧毁时，给其他所有玩家各加 1 分；如果某个玩家的射击击毁了你的飞船，则该玩家额外获得 2 分。下面你可以看到发送分数的这些方法：

```
Public Sub SendScorePointToAll()
    If InSession Then
        Dim Packet As New NetworkPacket()
        Packet.Write(MessageType.Add1ToScore)
        PeerObject.SendTo(CInt(PlayerID.AllPlayers), Packet, 0, _
            SendFlags.Guaranteed Or SendFlags.NoLoopback)
    End If
End Sub 'SendScorePointToAll

Public Sub SendTwoPointsToPlayer(Player As Integer)
    If InSession Then
        Dim Packet As New NetworkPacket()
        Packet.Write(MessageType.Add2ToScore)
        PeerObject.SendTo(Player, Packet, 0, SendFlags.Guaranteed)
    End If
End Sub 'SendTwoPointsToPlayer
```

现在你已经了解了如何发送消息，接下来让我们看看当你从另一个玩家那里收到更新时会发生什么。

当 `PlayClass` 收到一条消息时，它会生成一个 `DataReceived` 事件。在 `PlayClass` 的构造函数中，你指示它使用 `GameClass` 中的 `DataReceived` 事件处理程序来处理此事件。你要做的第一件事是检查是否在准备就绪之前收到了消息。如果是，则丢弃该消息并返回。

```
Public Sub DataReceived(Sender As Object, Rea As ReceiveEventArgs)
    Dim SenderID As Integer = Rea.Message.SenderID

    ' 忽略在初始化之前收到的消息。
    If GameState = GameStates.Loading Or GameState = GameStates.Config Then
        Rea.Message.ReceiveData.Dispose()
        Return
    End If
    ...
```

如果游戏正在运行，那么你需要确定收到了什么类型的消息，以便提取值并将它们分配给正确的字段。网络消息只不过是一个字节数组，因此如果你不知道收到了什么类型的消息，就无法知道如何解释该消息。这就是为什么你需要确保消息的第一个字节始终是 `MessageType`。下面你会看到从消息中读取 1 个字节的代码。然后你使用一个 `Case` 语句将执行路由到相应的代码块来解码消息。

```
...
Dim MType As Byte = CByte(Rea.Message.ReceiveData.Read(GetType(Byte)))
Dim MessageType As MessageType = CType(MType, MessageType)
Select Case MessageType
    Case MessageType.PlayerUpdateID
        Dim Update As PlayerUpdate = _
            CType(Rea.Message.ReceiveData.Read(GetType(PlayerUpdate)), _
            PlayerUpdate)
        Dim ShotUpdate As New ShotUpdate()
        ShotUpdate.ShotPosition = New Vector2(Constants.NumShots)
        ShotUpdate.ShotAge = New Integer(Constants.NumShots)
        Dim I As Integer
        For I = 0 To Constants.NumShots - 1
            ShotUpdate.ShotPosition(I) = _
                CType(Rea.Message.ReceiveData.Read(GetType(Vector2)), Vector2)
            ShotUpdate.ShotAge(I) = _
                CInt(Rea.Message.ReceiveData.Read(GetType(Integer)))
        Next I
        Rea.Message.ReceiveData.Dispose()
        SyncLock OtherPlayers
            Dim PlayerObject As Object = OtherPlayers(SenderID)
            If Nothing = PlayerObject Then
                Return
            End If
            Dim Player As RemotePlayer = CType(PlayerObject, RemotePlayer)
            Dim ShotArray(Constants.NumShots) As Shot
            Dim I As Integer
            For I = 0 To Constants.NumShots - 1
                ShotArray(I) = New Shot()
                ShotArray(I).Position = ShotUpdate.ShotPosition(I)
                ShotArray(I).Age = ShotUpdate.ShotAge(I)
            Next I
            Player.Ship.ShotHandler.SetShotArray(ShotArray)
            Player.Ship.Position = Update.ShipPosition
            Player.Ship.Outline = Update.Outline
            Player.Ship.Velocity = Update.ShipVelocity
            Player.Ship.State = Update.State
            Player.Ship.WaitCount = Update.WaitCount
            Player.Ship.DeathCount = Update.DeathCount
            Player.Ship.FlameIndex = Update.FlameIndex
            Player.Ship.Sounds = CType(Update.Sounds, Sounds)
            Player.Ship.Score = Update.Score
            Player.UpdateTime = DateTime.Now
            Player.Active = True
            OtherPlayers(SenderID) = Player
        End SyncLock
        Exit

    Case MessageType.GameParamUpdateID
        Dim Update As GameParamUpdate = _
            CType(Rea.Message.ReceiveData.Read(GetType(GameParamUpdate)), _
            GameParamUpdate)
        Rea.Message.ReceiveData.Dispose()
        Gravity = Update.Gravity
        GameSpeed = Update.GameSpeed
        If Update.BounceBack <> 0 Then
            BounceBack = True
        Else
            BounceBack = False
        End If
        If Update.InverseGravity <> 0 Then
            InverseGravity = True
        Else
            InverseGravity = False
        End If
        If Update.BlackHole <> 0 Then
            BlackHole = True
        Else
            BlackHole = False
        End If
        Dim NewWindowSize As Size = Update.WindowSize
        Dim NewBounds As New Rectangle(Me.WindowBounds.Location, _
            NewWindowSize)
        ' Initialize(NewBounds);
```



### 退出

情况 `MessageType.Add1ToScore`

`Rea.Message.ReceiveData.Dispose()`

`Ship.Score += 1`

退出

情况 `MessageType.Add2ToScore`

`Rea.Message.ReceiveData.Dispose()`

`Ship.Score += 2`

退出

情况 `MessageType.GamePaused`

`Rea.Message.ReceiveData.Dispose()`

`GameState = GameStates.Paused`

退出

情况 `MessageType.GameRunning`

`Rea.Message.ReceiveData.Dispose()`

如果 `GameState = GameStates.Paused` 则

`GameState = GameStates.Running`

结束如果

退出

结束选择

结束子程序 'DataReceived

尽管 `DataReceived` 事件是最常见的，但你也可以要求 DirectPlay 通知你其他一些事件。

每当有人加入会话时（包括你创建或加入会话时），都会生成一个 `PlayerCreated` 事件，因此你的 `PlayerCreated` 事件处理程序会测试新玩家是否是你的客户端。以下是来自 `GameClass` 的事件处理程序：

```
Public Sub PlayerCreated(Sender As Object, Pcea As PlayerCreatedEventArgs)
    Dim Peer As Peer = CType(Sender, Peer)
    Dim PlayerID As Integer = Pcea.Message.PlayerID
    Dim PlayerInfo As PlayerInformation = Peer.GetPeerInformation(PlayerID)

    ' 检查刚创建的玩家是否是你自己。
    If PlayerInfo.Local Then
        LocalPlayer.ID = PlayerID
        LocalPlayer.Name = PlayerInfo.Name
    ' 如果不是，则创建一个远程玩家。
    Else
        Dim NewShip As New Ship(Me)
        NewShip.HostName = PlayerInfo.Name.ToUpper()
        NewShip.State = CInt(ShipState.Normal)
        NewShip.ScreenBounds = Me.WindowBounds

        Dim NewPlayer As New RemotePlayer(PlayerID, PlayerInfo.Name, NewShip)
        SyncLock OtherPlayers
            OtherPlayers.Add(PlayerID, NewPlayer)
        End SyncLock
    End If
End Sub 'PlayerCreated
```

如果加入的是其他玩家而不是你，你会为他们设置一艘新飞船，并将其添加到其他玩家列表中。请注意，在添加之前需要锁定 `OtherPlayers` 列表。这样做是为了确保列表的线程安全性。

除非你特意将 DirectPlay 限制在单个线程上，否则它会创建自己的工作线程来处理传入和传出的网络消息。由于你无法预知在 `PlayerCreated` 消息到来时自己正在做什么，因此使用 `lock` 语句来确保同一时间只有一个线程访问 `OtherPlayers` 列表。

每当有人离开 DirectPlay 会话时，都会触发 `PlayerDestroyed` 事件。你只需测试离开会话的是否是你自己，如果不是，则将该玩家从列表中移除。

```
Public Sub PlayerDestroyed(Sender As Object, Pdea As PlayerDestroyedEventArgs)
    ' 从你的列表中移除此玩家。
    ' 此处锁定数据，因为它在多个线程间共享。
    Dim PlayerID As Integer = Pdea.Message.PlayerID
    If PlayerID <> LocalPlayer.ID Then
        SyncLock OtherPlayers
            OtherPlayers.Remove(PlayerID)
        End SyncLock
    End If
End Sub 'PlayerDestroyed
```

你在游戏中关心的最后一个事件是 `SessionTerminated` 事件。

当会话结束时，你只需将 `inSession` 和 `isHost` 的值更改为 `false`。

```
Private Sub SessionTerminated(Sender As Object, Stea As SessionTerminatedEventArgs)
    InSession = False
    IsHost = False
End Sub 'SessionTerminated
```

以上涵盖了此新版本的大部分主要更改，但通过查看完整的源代码可以学到很多东西。请务必加载不同版本并仔细查看。

![图 90](img/index-288_1.jpg)

## 第 5 章

### 调试提示

在结束本章之前，我们想为您提供一些调试 DirectX 应用程序的技巧。希望这些技巧能在您调试程序时节省一些时间（并减少挫败感）。它们不一定与 Spacewar 有关，但通常很有用。

- **启用非托管调试。**  
  尽管 DirectX9 具有托管接口，但除非您启用非托管调试，否则它仍然不会从 DirectX DLL 返回有用的错误代码。在 Visual Studio 中，从“项目”菜单中选择项目的属性。单击“配置属性”文件夹，然后选择“调试”。将 `启用非托管调试` 设置为 `true`。

- **使用调试版 DirectX 运行时，并提高调试输出级别。**  
  在 Windows 控制面板中，您会找到 DirectX 实用工具。启动该实用工具，然后单击 Direct3D 选项卡。选择 `使用 Direct3D 的调试版本` 选项，并移动滑块以提高调试输出级别。调试时，您将在输出窗口中看到 DirectX 消息。

  **注意** *这会显著影响性能，但有时这是确定 Direct3D 为何不渲染图形的唯一方法。找到错误后，请务必恢复这些设置。*

- **作为控制台应用程序运行。**  
  再次选择项目属性，单击“通用属性”文件夹，然后选择“常规”。将“输出类型”选项设置为“控制台应用程序”。由于您使用的是 Windows 窗体，程序仍会创建所有窗体，但运行时它会弹出一个控制台窗口，您可以使用 `Console.Write` 和 `WriteLine()` 方法访问该窗口。当您不想切换回开发环境查看输出窗口时，这对于调试非常有用。

- **使用属性网格。**  
  您可以创建一个带有属性网格的窗体，在调试时与应用程序一起运行。这对于尝试 `RenderStates`、`CullModes`、`Clipping Planes` 等非常有用。将 `propertyGrid.SelectedObject` 设置为您想要在运行时控制的任何对象，属性网格控件会为您完成所有工作。您只需调整值即可。非常方便。

### 总结

希望我们为您提供了一些可以在自己项目中使用的思路。如果您想用 Spacewar 代码做些有趣的事情，那就深入研究吧。有些错误可以修复，或者可以添加增强功能。以下是一些您可以尝试的事情：

- 添加启动画面，而不是从网络配置开始。
- 添加鼠标输入。
- 允许无需重启即可移动屏幕。
- 为飞船添加护盾。
- 创建 AI 玩家。
- 允许在会话终止后重新连接网络。
- 允许玩家自定义游戏按键。

有很多东西可以尝试——只需打开源代码，尽情享受吧！

### 致谢

作者感谢 Scott Haynie，他为本章做出了贡献，并重写了 Eric Gunnerson 最初的 C# Spacewar 代码。

![图 91](img/index-290_1.jpg)

## 第 6 章

### Spacewar3D：网格、缓冲区和纹理，天哪！

**到目前为止，本书的重点是**简单的 2D 图形，以帮助您构建进入 3D 游戏所需的基础知识。本章将带您从原始 Spacewar 游戏的“平面世界”进入第三维度（见图 6-1）。您将接触到许多新概念，但 Spacewar 游戏中的许多类将直接沿用至 3D 版本，几乎无需修改。

*图 6-1. Spacewar3D 启动画面*

当然，如果不了解 DirectX 的 3D 功能，就不可能一跃进入 3D 游戏世界，因此我们将花费 271

![图 92](img/index-291_1.jpg)



