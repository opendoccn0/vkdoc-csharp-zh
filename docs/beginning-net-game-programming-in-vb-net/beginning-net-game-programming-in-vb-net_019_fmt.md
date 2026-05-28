# 第 1 章

`图 1-27. 线条方块：围绕第二个方块旋转` 图 1-28 展示了 Z 型方块的旋转。S 型和 Z 型方块的旋转方式非常相似。

`图 1-28. Z 型方块旋转`

以下是 Z 型方块的代码；S 型方块遵循相同的逻辑。

```
Select Case StatusRotation
    Case RotationDirections.North
        StatusRotation = RotationDirections.East
        Square1.Location = New Point(Square2.Location.X, _
            Square2.Location.Y - SquareSize)
        Square3.Location = New Point(Square2.Location.X - SquareSize, _
            Square2.Location.Y)
        Square4.Location = New Point(Square2.Location.X - SquareSize, _
            Square2.Location.Y + SquareSize)
    Case RotationDirections.East
        StatusRotation = RotationDirections.North
        Square1.Location = New Point(Square2.Location.X - SquareSize, _
            Square2.Location.Y)
        Square3.Location = New Point(Square2.Location.X, _
            Square2.Location.Y + SquareSize)
        Square4.Location = New Point(Square2.Location.X + SquareSize, _
            Square2.Location.Y + SquareSize)
End Select
```

至于 T 型、J 型和 L 型方块，过程会稍长一些，因为涉及四个方向，但基本思路保持不变：所有方块都围绕一个固定方块旋转。我们将展示一些示例，首先从 `图 1-29` 中描绘的 T 型方块旋转开始。

`图 1-29. T 型方块旋转`

接下来的代码清单实现了 `图 1-29` 所示的旋转：

```
Select Case StatusRotation
    Case RotationDirections.North
        StatusRotation = RotationDirections.East
        Square1.Location = New Point(Square2.Location.X, _
            Square2.Location.Y - SquareSize)
        Square3.Location = New Point(Square2.Location.X, _
            Square2.Location.Y + SquareSize)
        Square4.Location = New Point(Square2.Location.X - SquareSize, _
            Square2.Location.Y)
    Case RotationDirections.East
        StatusRotation = RotationDirections.South
        Square1.Location = New Point(Square2.Location.X + SquareSize, _
            Square2.Location.Y)
        Square3.Location = New Point(Square2.Location.X - SquareSize, _
            Square2.Location.Y)
        Square4.Location = New Point(Square2.Location.X, _
            Square2.Location.Y - SquareSize)
    Case RotationDirections.South
        StatusRotation = RotationDirections.West
        Square1.Location = New Point(Square2.Location.X, _
            Square2.Location.Y + SquareSize)
        Square3.Location = New Point(Square2.Location.X, _
            Square2.Location.Y - SquareSize)
        Square4.Location = New Point(Square2.Location.X + SquareSize, _
            Square2.Location.Y)
    Case RotationDirections.West
        StatusRotation = RotationDirections.North
        Square1.Location = New Point(Square2.Location.X - SquareSize, _
            Square2.Location.Y)
        Square3.Location = New Point(Square2.Location.X + SquareSize, _
            Square2.Location.Y)
        Square4.Location = New Point(Square2.Location.X, _
            Square2.Location.Y + SquareSize)
End Select
```

J 型和 L 型方块的旋转代码与上述代码示例非常相似。主要区别在于，这些方块将围绕第三个方块旋转，如 `图 1-30` 所示的 J 型方块旋转。

`图 1-30. J 型方块旋转`

`Block` 类的最后两个方法将在下一节讨论。

## Show 和 Hide 方法

`Show` 和 `Hide` 方法的实现非常直接；对每个方块分别调用 `Show` 和 `Hide` 方法，如下所示：

```
' 在游戏场上绘制方块的每个小方块
Public Sub Show(ByVal WinHandle As System.IntPtr)
    Square1.Show(WinHandle)
    Square2.Show(WinHandle)
    Square3.Show(WinHandle)
    Square4.Show(WinHandle)
End Sub 'Show

' 在游戏场上隐藏方块的每个小方块
Public Sub Hide(ByVal WinHandle As System.IntPtr)
    Square1.Hide(WinHandle)
    Square2.Hide(WinHandle)
    Square3.Hide(WinHandle)
    Square4.Hide(WinHandle)
End Sub 'Hide
```

要查看 `Block` 类的完整代码，请参考可下载源代码中的示例。要测试你的新类，你需要为 `GameField` 类创建一个新的存根，并更新你的主程序，如下一节所示。

## 测试 Block 类

`GameField` 类的新存根必须包含 `Block` 类所访问的属性和方法，如下一个代码清单所示：

```
Public Class GameField
    Public Shared WinHandle As System.IntPtr
    Public Shared BackColor As Color
    Public Shared Function IsEmpty(ByVal X As Integer, ByVal Y As Integer) _
        As Boolean
        Return True '稍后替换为实际代码
    End Function 'IsEmpty
    Public Shared Function StopSquare(ByVal Square As Square, _
        ByVal X As Integer, ByVal Y As Integer)
    End Function 'StopSquare
End Class
```

`IsEmpty` 方法始终返回 `True`；你将在程序的最终版本中添加 `IsEmpty` 和 `StopSquare` 的代码。

下一个代码清单展示了测试`Block`类的逻辑，必须包含在游戏场窗体中：

```
Private CurrentBlock As Block
Private Sub NetTrix_Load(ByVal Sender As Object, ByVal E As System.EventArgs) _
    Handles MyBase.Load
    ' 设置 GameField 类的属性。
    GameField.BackColor = PicBackground.BackColor
    GameField.WinHandle = PicBackground.Handle
End Sub 'NetTrix_Load
```