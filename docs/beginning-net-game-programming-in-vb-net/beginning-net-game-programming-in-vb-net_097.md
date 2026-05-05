# 第 6 章

从注释中可以看出，在等待游戏开始时，你也会将对手的飞船置入循环。如果你打算为更精致的游戏版本实现此功能，建议移除这个特性，因为这是在等待对手连接时刷分的绝佳方式。

在`Render`循环中，你还需要添加额外的字体绘制程序来显示分数和状态信息（例如“玩家正在加入游戏”等）。然而，`GameClass`最大的变化是新增了五个支持网络通信的方法。我们不会深入所有方法的代码细节，因为大多数相对简单，但以下是每个方法及其功能的列表：

- `RemotePlayerJoined`：设置一个标志位表示远程玩家已加入，并设置`statusMessage`显示玩家已加入。
- `RemotePlayerLeft`：功能与`RemotePlayerJoined`相反。
- `SendPoint`：通知对手玩家已得分。
- `SendMyPlayerUpdate`：向对手发送玩家飞船位置、射击位置及飞船当前状态信息。
- `DataReceived`：这是主要消息处理方法，稍后将深入讲解。本质上，它是前四个方法的反向操作。`DataReceived`方法处理来自远程玩家的消息。

`DataReceived`方法是步骤 9 中最后一个值得关注的方法。它处理来自对手的四类不同消息：`PlayerUpdateID`、`Add1ToScore`、`GamePaused`和`GameRunning`。我们将重点分析复杂度较高的`PlayerUpdateID`。

当收到`PlayerUpdateID`消息时，该方法首先获取传入玩家的飞船信息，以及对手所有射击的相关信息。

```
Dim Update As PlayerUpdate = _
    CType(Rea.Message.ReceiveData.Read(GetType(PlayerUpdate)), PlayerUpdate)
Dim ShotUpdate As New ShotUpdate
ShotUpdate.ShotPosition = New Vector3(Constants.NumShots)
ShotUpdate.ShotAge = New Single(Constants.NumShots)
ShotUpdate.ShotAlive = New Boolean(Constants.NumShots)
Dim I As Integer
For I = 0 To Constants.NumShots - 1
    ShotUpdate.ShotPosition(I) = _
        CType(Rea.Message.ReceiveData.Read(GetType(Vector3)), Vector3)
    ShotUpdate.ShotAge(I) = CInt(Rea.Message.ReceiveData.Read(GetType(Integer)))
    ShotUpdate.ShotAlive(I) = _
        CBool(Rea.Message.ReceiveData.Read(GetType(Boolean)))
Next I
```

然后锁定`opponentShip`实例，将临时消息信息转移到用于渲染和`FrameUpdate`的永久`opponentShip`状态中。

```
SyncLock OpponentShip
    OpponentShip.Position.WorldMatrix = Update.WorldMatrix
    OpponentShip.Score = Update.Score
    OpponentShip.Sounds = CType(Update.Sounds, Sounds)
    OpponentShip.WaitCount = Update.WaitCount
    OpponentShip.SetState(CType(Update.State, ShipState))
    Dim ShotArray As Photon() = OpponentShip.ShotHandler.GetShotArray()
    For I = 0 To Constants.NumShots - 1
        ShotArray(I).Location = ShotUpdate.ShotPosition(I)
        ShotArray(I).Age = ShotUpdate.ShotAge(I)
        ShotArray(I).Alive = ShotUpdate.ShotAlive(I)
    Next I
    OpponentShip.ShotHandler.SetShotArray(ShotArray)
End SyncLock
```

这个处理过程实际上非常简单，但如果没有这一步，双方玩家都无法感知对方的存在。

现在你应该能够运行网络游戏了。我们建议你找一位朋友（或敌人，取决于你的心情）帮你测试游戏。你可以尝试不同的游戏常量来寻找最佳效果，但最重要的是……玩得开心！

