# 第 1 章

`result` 将不会设置该位。表 1-4 展示了一些 `And` 比较操作的操作数位。

*表 1-4. 部分 And 操作的位与结果* **数字**

**位**

`1 And 2 = 0`

`01 And 10 = 0` (假)

`3 And 12 = 0`

`0011 And 1100 = 0000` (假)

`3 And 11 = 3`

`0011 And 1011 = 0011` (真)

在你的代码中，如果你想检查，例如，第七位，第一个操作数必须是你要检查的数组元素 `ArrBitGameField(Y)`，第二个操作数必须包含位 `00000000 01000000`（总共 16 位，其中第七位被选中）。

如果你二进制功课学得好，你会记得，逐位设置位会得到 2 的幂：1, 2, 4, 8, 16 等等，对应 `00001`, `00010`, `00100`, `01000`, `10000` 等。计算 2 的幂最简单的方法就是向左移位；幸运的是，VB 提供了执行位移位的运算符（`<<` 用于左移，`>>` 用于右移）。

再看第二个 `if` 语句，现在一切都应该清楚了：

- `ArrBitGameField(Y)`: 游戏区域第 Y 行的 16 位。
- `1<<X`: 将一位移动到第 X 个位置。
- `ArrBitGameField(Y) And (1<< X)`: 如果数组元素的第 X 位被设置，则测试将返回一个非零数；任何其他被设置的位都不会影响结果，因为第二个操作数只有第 X 位被设置。

`CheckLines` 方法将使用相同的位数组来更轻松地检查一行是否被方块填满，我们接下来将讨论这一点。

## CheckLines 方法

在下一个 `GameField` 方法 `CheckLines` 中，你需要检查一行是否被完全填满（所有位都被设置），如果是，则擦除此行并将所有上方的行下移。

你不需要将空行（所有位都重置）逐行复制，但必须返回已清除的行数。为了提高代码的可读性，你为类定义了一些私有常量。

```
Private Const BitEmpty As Integer = &H0 '00000000 0000000
Private Const BitFull As Integer = &HFFFF '11111111 11111111
```

请参阅代码中的注释和以下解释来理解该函数。

```
Public Shared Function CheckLines() As Integer
    Dim CheckLines_result As Integer = 0
    '返回已完成的行数
    Dim Y As Integer = Height - 1
    While Y >= 0
        ' 当到达空白行时停止循环
        If ArrBitGameField(Y) = BitEmpty Then
            Y = 0
        End If
        ' 如果该行的所有位都被设置，则递增计数器以清除该行并将所有上方行下移
        If ArrBitGameField(Y) = BitFull Then
            CheckLines_result += 1
            ' 将所有后续行下移
            Dim Index As Integer
            For Index = Y To 0 Step -1
                ' 如果当前行不是游戏区域的第一行，则复制上一行
                If Index > 0 Then
                    ' 从上一行复制位
                    ArrBitGameField(Index) = ArrBitGameField((Index - 1))
                    ' 从上一行复制每个方块
                    Dim X As Integer
                    For X = 0 To Width - 1
                        ' 复制方块
                        ArrGameField(X, Index) = ArrGameField(X, Index - 1)
                        ' 更新方块的 Location 属性
                        If Not (ArrGameField(X, Index) Is Nothing) Then
                            ArrGameField(X, Index).Location = New _
                                Point(ArrGameField(X, Index).Location.X, _
                                ArrGameField(X, Index).Location.Y + SquareSize)
                        End If
                    Next X
                Else
                    ' 如果当前行是游戏区域的第一行，则直接清除该行
                    ArrBitGameField(Index) = BitEmpty
                    Dim X As Integer
                    For X = 0 To Width - 1
                        ArrGameField(X, Index) = Nothing
                    Next X
                End If
            Next Index
        Else
            Y -= 1
        End If
    End While
    Return CheckLines_result
End Function 'CheckLines
```

在 `CheckLines` 方法中，你可以看到为碰撞检测创建 `ArrBitGameField` 的真正好处：只需一次测试，使用你之前创建的 `BitFull` 和 `BitEmpty` 常量，就可以检查一行是否完全填满或为空，从而避免了为一行中的每个 `ArrGameField` 成员进行 16 次测试。下面的代码清单突出了这些测试：

```
If ArrBitGameField(Y) = BitFull Then '该行已满
If ArrBitGameField(Y) = BitEmpty Then '该行为空
```

下一节将讨论 `GameField` 类的最后两个方法。

## StopSquare 和 Redraw 方法

最后两个方法，`StopSquare`（当一个方块停止下落时设置数组）和 `Redraw`（重绘整个游戏区域），没有特别之处。

实现这些方法的代码如下所示：

```
Public Shared Sub StopSquare(ByVal Square As Square, ByVal X As Integer, _
    ByVal Y As Integer)
    ArrBitGameField(Y) = ArrBitGameField(Y) Or (1 << X)
    ArrGameField(X, Y) = Square
End Sub 'StopSquare

Public Shared Sub Redraw()
    Dim Y As Integer
    For Y = Height - 1 To 0 Step -1
        If ArrBitGameField(Y) <> BitEmpty Then
            Dim X As Integer
            For X = Width - 1 To 0 Step -1
                If Not (ArrGameField(X, Y) Is Nothing) Then
                    ArrGameField(X, Y).Show(WinHandle)
                End If
            Next X
        End If
    Next Y ' 清理游戏区域
End Sub 'Redraw
```

下一节将展示主程序最终版本的代码，完成你的游戏代码。

## 游戏引擎

现在所有基类都已编码完成，你将完成主要过程。

在游戏引擎的初稿中，你使用了窗体过程来调用基类中的方法，以便检查它们是否工作正常。现在，必须对游戏引擎进行编码，以实现本章前面游戏提案中定义的功能。回想一下游戏项目中定义的伪代码。

```
Form_Load
    创建一个方块类对象（命名为 CurrentBlock）
FormKeyPress
    如果按下左箭头，调用 CurrentBlock 的 Left 方法
    如果按下右箭头，调用 CurrentBlock 的 Right 方法
    如果按下上箭头，调用 CurrentBlock 的 Rotate 方法
    如果按下下箭头，调用 CurrentBlock 的 Down 方法
TimerTick
    如果 CurrentBlock 下方没有方块，
        并且 CurrentBlock 未到达屏幕底部，则
        调用 CurrentBlock 的 Down 方法
    否则
        停止该方块
        如果它在屏幕顶部，则
            游戏结束
        如果我们填满了任何水平行，则
            增加游戏分数
            擦除该行
        在屏幕顶部创建一个新方块
```



