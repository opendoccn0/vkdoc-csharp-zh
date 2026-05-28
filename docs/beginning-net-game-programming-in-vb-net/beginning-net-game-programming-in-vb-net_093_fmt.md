# 第 6 章 飞船控制与碰撞检测

为了改变飞船的方向，你需要调用`YawPitchRoll`方法，并传入偏航和俯仰的增量值。该方法本身非常简单。它首先检查偏航，确保输入值被限制以防止飞船转动过快。

```
Public Sub YawPitchRoll(ByVal YawAmount As Single, ByVal PitchAmount As _
Single, ByVal ElapsedTime As Single)

Dim AbsYaw As Single = Math.Abs(YawAmount)

If 0 <= AbsYaw And AbsYaw <= 30 Then

YawAmount = 0

Else

If 31 <= AbsYaw And AbsYaw <= 150 Then

YawAmount *= 1

Else

YawAmount *= 1.2F

End If

End If

Const Sensitivity As Single = 0.002F

Dim Yaw As Single = YawAmount * ElapsedTime * Sensitivity ' 计算出偏航后，对俯仰执行相同的过程。

Dim AbsPitch As Single = Math.Abs(PitchAmount)

If 0 <= AbsPitch And AbsPitch <= 30 Then

PitchAmount = 0

Else

If 31 <= AbsPitch And AbsPitch <= 150 Then

PitchAmount *= 1

Else

PitchAmount *= 1.2F

End If

End If

Dim Pitch As Single = PitchAmount * ElapsedTime * Sensitivity
Dim Roll As Single = 0

Me.Position.YawPitchRoll(Yaw, Pitch, Roll)

End Sub 'YawPitchRoll
```

最后一行调用了`WorldPosition`类中的`YawPitchRoll`方法。该方法简单地对飞船位置矩阵中每个发生变化的轴执行旋转。

### 碰撞检测

我们要介绍的最后一个方法是碰撞检测部分。该游戏在`TestShip`方法中使用了一种极其简单的距离测量技术。

```
Public Sub TestShip(ByVal OtherShip As Ship)

' 如果我们不存活，则不进行任何检测...

If ActualShipState <> ShipState.Normal Then

Return

End If ' 检测对方的子弹是否离我们足够近。

If OtherShip.ActualShots.TestShots(Me) Then

SetState(ShipState.Dying)

GameState.SendPoint()

End If

'检测与飞船或其死亡爆炸的碰撞
If OtherShip.ActualShipState = ShipState.Normal Or _
OtherShip.ActualShipState = ShipState.Dying Then

Dim Delta As Vector3 = Vector3.Subtract(Me.Position.Location, _
OtherShip.Position.Location)

If Vector3.Length(Delta) < Constants.ShipCollisionLimit Then
SetState(ShipState.Dying)

GameState.SendPoint()

End If

End If

End Sub 'TestShip
```

首先发生的有趣事情是调用了`TestShots`方法，该方法也执行简单的距离检测。

```
Public Function TestShots(ByVal Ship As Ship) As Boolean
Dim Count As Integer

For Count = 0 To Constants.NumShots - 1

If PhotonShotArray(Count).Alive Then

Dim Distance As Single = _
Vector3.Length(Vector3.Subtract(PhotonShotArray(Count).Location,_
Ship.Position.Location))

If Distance < Constants.ShotCollisionLimit Then

PhotonShotArray(Count).Alive = False

Return True

End If

End If

Next

Return False

End Function 'TestShots
```

在`TestShip`和`TestShots`两个方法中，你都会计算你的飞船与对方飞船或对方子弹之间的距离。你使用一个预定义的常量值来判断两者是否发生碰撞。如果它们处于设定的距离范围内，则发生碰撞，飞船状态将更改为`Dying`。