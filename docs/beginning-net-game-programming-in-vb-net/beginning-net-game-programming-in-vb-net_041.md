# 第 2 章

`Case Sprite.CompassDirections.East`
`IncX = -1`

`Case Sprite.CompassDirections.South`
`IncY = -1`

`Case Sprite.CompassDirections.West`
`IncX = 1`

`Case Sprite.CompassDirections.North`
`IncY = 1`

`End Select`

`For I = 0 To NetterBodyLength - 1`
`X += IncX`
`Y += IncY`
`NetterBody(I).Location.X = X`
`NetterBody(I).Location.Y = Y`
`Next I`
`End Sub`

请注意，你只是设置了毛毛虫（头部）的位置以及每个身体部位的位置，但还没有进行绘制。绘制操作是在 `Draw` 过程（见下一个代码清单）中完成的，该过程会根据毛毛虫前进的方向来选择用于头部的位图，然后遍历 `NetterBody` 数组来绘制身体部位。

```
Public Shadows Sub Draw(ByVal WinHandle As System.IntPtr)
    Select Case Direction
        Case Sprite.CompassDirections.East
            MyBase.Draw(NetterHeadE, WinHandle)
        Case Sprite.CompassDirections.South
            MyBase.Draw(NetterHeadS, WinHandle)
        Case Sprite.CompassDirections.West
            MyBase.Draw(NetterHeadW, WinHandle)
        Case Sprite.CompassDirections.North
            MyBase.Draw(NetterHeadN, WinHandle)
    End Select
    Dim I As Integer
    For I = 0 To NetterBodyLength - 1
        NetterBody(I).Draw(WinHandle)
    Next I
End Sub
```

*.Netterpillars：人工智能与精灵*

`Netterpillar` 类的最后两个方法非常相似：`Move` 和 `EatAndMove`。`Move` 方法会根据游戏引擎作为参数传递的新 x 和 y 值更新头部位置，然后更新所有身体部位向前移动一步。你可以擦除并重新绘制所有内容，但由于所有身体部位看起来都一样，你只需擦除最后一个身体部位，将第一个身体部位复制到头部位置，然后在新的位置绘制头部，这比重新绘制整个身体要快得多。

```
Public Sub Move(X As Integer, Y As Integer, WinHandle As System.IntPtr)
    ' 移除身体的最后一部分
    NetterBody((NetterBodyLength - 1)).Remove(WinHandle)
    ' 更新整个身体的位置，然后是头部的位置
    Dim I As Integer
    For I = NetterBodyLength - 1 To 1 Step -1
        NetterBody(I).Location = NetterBody((I - 1)).Location
    Next I
    NetterBody(0).Location = Location
    Location = New Point(X, Y)
    ' 仅重新绘制身体的第一部分和头部
    NetterBody(0).Draw(WinHandle)
    ' 我们不需要移除毛毛虫的头部，因为身体会覆盖它
    Draw(WinHandle)
    ' 重置方向控制变量
    DirectionSet = False
End Sub
```

`EatAndMove` 方法与 `Move` 方法的主要区别在于，在前一个方法中，毛毛虫正在吃蘑菇并变大；因此你需要创建一个新的身体部位（调整 `NetterBody` 数组的大小），将其位置设置为最后一个身体部位的位置，然后重新定位所有其他身体部位，仅重新绘制第一个身体部位和头部。在第二个方法中，毛毛虫只会移动，采用类似的方法。

```
Public Sub EatAndMove(X As Integer, Y As Integer, WinHandle As System.IntPtr)
    ' 如果 NetterBody 数组已满，则分配更多空间
    If NetterBodyLength = NetterBody.Length Then
        Dim TempNetterBody(NetterBody.Length + 25 + 1) As NetterBody
        NetterBody.CopyTo(TempNetterBody, 0)
        NetterBody = TempNetterBody
    End If
    NetterBody(NetterBodyLength) = New NetterBody(IsComputer)
    NetterBody(NetterBodyLength).Location = _
        NetterBody((NetterBodyLength - 1)).Location
    ' 更新整个身体的位置，然后是头部的位置
    Dim I As Integer
    For I = NetterBodyLength - 1 To 1 Step -1
        NetterBody(I).Location = NetterBody((I - 1)).Location
    Next I
    NetterBody(0).Location = Location
    NetterBody(0).Draw(WinHandle)
    NetterBodyLength += 1
    ' 更新毛毛虫头部的位置
    Location = New Point(X, Y)
    ' 清除蘑菇
    Remove(WinHandle)
    ' 绘制毛毛虫头部
    Draw(WinHandle)
    ' 重置方向控制变量
    DirectionSet = False
End Sub
```

这里还有一个细节，你需要在吃蘑菇时将其擦除。只需在调用 `Netterpillar` 类的 `Draw` 方法之前调用 `Erase` 方法即可。

## 主程序和 GameEngine 类

为了测试你的 `Netterpillar` 类，你可以将 `MoveNetterpillars` 过程添加到 `GameEngine` 中，并改进 `FrmGameField` 的按键代码，以更新你的毛毛虫的方向。

为了使代码更具可读性，你将添加一个 `Player1` 属性，该属性将指向玩家控制的毛毛虫。你的毛毛虫暂时不会吃任何东西；你将在游戏最终版本中，在 `GameEngine` 类中编写碰撞检测代码后，再测试 `EatAndMove` 方法。

![Image 38](img/index-135_1.jpg)

```
Public NetterPillars(4) As Netterpillar
Public Player1 As Netterpillar
```

你可以更新 `GameEngine` 类的构造函数，添加四条新的毛毛虫，并将 `Player1` 属性指向第一条，添加以下代码行：

```
NetterPillars(0) = New Netterpillar(CInt(Me.Width / 3), _
    CInt(Me.Height) / 3, Sprite.CompassDirections.South, False)
NetterPillars(1) = New Netterpillar(CInt(Me.Width / 3), _
    CInt(Me.Height) / 3 * 2 - 1, Sprite.CompassDirections.East, True)
NetterPillars(2) = New Netterpillar(CInt(Me.Width / 3) * 2 - 1, _
    CInt(Me.Height) / 3 * 2 - 1, Sprite.CompassDirections.North, True)
NetterPillars(3) = New Netterpillar(CInt(Me.Width / 3) * 2 - 1, _
    CInt(Me.Height) / 3, Sprite.CompassDirections.West, True)
Player1 = NetterPillars(0)
```

**注意**

*请注意，你将毛毛虫彼此间隔一段距离放置，并将它们的初始方向设置为不同，这样它们在游戏开始后就不会立即相互碰撞。*

你的 `Move` 方法已准备好根据游戏引擎指定的方向移动毛毛虫，因此你将在 `GameEngine` 类中创建一个简单的 `MoveNetterpillars` 方法，该方法将根据每条毛毛虫的当前方向更新其 X 或 Y 位置。

```
Public Sub MoveNetterpillars()
    Dim IncX As Integer = 0
    Dim IncY As Integer = 0
    Dim I As Integer
    For I = 0 To NetterpillarNumber - 1
        ' 移动所有毛毛虫
        Select Case NetterPillars(I).Direction
            Case Sprite.CompassDirections.East
                IncX = 1
                IncY = 0
            Case Sprite.CompassDirections.West
```



