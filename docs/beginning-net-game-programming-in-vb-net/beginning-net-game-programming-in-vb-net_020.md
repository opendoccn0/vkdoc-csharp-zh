# 第 1 章

`Private Sub CmdStart_Click(ByVal Sender As Object, ByVal E As System.EventArgs) Handles CmdStart.Click`

`CurrentBlock = New Block(New Point(GameField.SquareSize * 6, 50), Block.BlockTypes.Undefined)`

`CurrentBlock.Show(PicBackground.Handle)`

`End Sub 'CmdStart_Click`

`Private Sub NetTrix_KeyDown(ByVal Sender As Object, ByVal E As System.Windows.Forms.KeyEventArgs) Handles MyBase.KeyDown`

`Select Case E.KeyCode`

`Case Keys.Right`

`CurrentBlock.Right()`

`Case Keys.Left`

`CurrentBlock.Left()`

`Case Keys.Up`

`CurrentBlock.Rotate()`

`Case Keys.Down`

`CurrentBlock.Down()`

`Case Else`

`End Select`

`End Sub 'NetTrix_KeyDown`

**注意**

.NET Framework 中的所有常量都组织在枚举中。这种方法允许更直观的组织，因此在帮助功能中更容易找到所需内容。Visual Studio 的智能感知也得到了改进，提供了更多提示并降低了学习曲线。在前面的示例代码中，你使用了 `Keys` 枚举来获取键码（`Left`、`Down`、`Up` 和 `Right`）。还有一些修饰符用于测试 `Shift`、`Ctrl` 和 `Alt` 键是否被按下。`Keys` 枚举的命名空间可以在 `System.Windows.Forms` 中找到。

要测试程序，只需运行它，单击“开始”按钮，然后按各种键来移动方块：向下箭头键使方块向下移动，向上箭头键旋转方块，向右和向左箭头键水平移动方块。再次单击“开始”按钮将创建一个新方块，因此你可以测试不同方块类型的随机生成。示例屏幕如图 1-31 所示。

在下一节中，你将实现碰撞检测和主程序逻辑，完成你的游戏。

![图 20](img/index-73_1.jpg)

4010ch01.qxd 8/20/04 1:29 PM 第 51 页

*.Nettrix：GDI+ 与碰撞检测*

*图 1-31. 测试 Block 类*

**最终版本：编写 GameField 类和游戏引擎**

要完成你的程序，你需要完成游戏引擎和 `GameField` 类的代码，如下几节所示。

*GameField 类*

检查实现 `GameField` 类的公共属性和方法的代码，如游戏项目中定义的那样。

```
Public Class GameField

Public Width As Integer = 16
Public Height As Integer = 30
Public SquareSize As Integer = 10
Public Shared WinHandle As System.IntPtr
Public Shared BackColor As Color
Private Shared ArrGameField(Width, Height) As Square

Public Shared Function IsEmpty(X As Integer, Y As Integer) As Boolean
End Function 'IsEmpty

Public Shared Function CheckLines() As Integer
End Function 'CheckLines
```

4010ch01.qxd 8/20/04 1:29 PM 第 52 页

## 第 1 章

```
Public Shared Sub StopSquare(Square As Square, X As Integer, Y As Integer)
End Sub 'StopSquare

Public Shared Sub Redraw()
End Sub 'Redraw

Public Shared Sub Reset()
End Sub 'Reset

End Class 'GameField
```

前面代码中显示的 `GameField` 接口，其成员（属性和方法）已在游戏项目提出的类图中定义，再加上你之前创建的存根中定义的新属性和方法。尽管在实际项目中发生此类更改并不罕见，但在开始编码之前，定义清晰且全面的项目应该是你的目标之一。请记住，更改项目比更改和调整代码要容易得多（也便宜得多）；如果代码有太多不可预测的更改，项目往往更容易出错且更难维护。（我们称之为*弗兰肯斯坦综合症*：项目将不再是一个单一且有组织的代码片段，而是许多缝合得不太好的部分。）

关于这个类的一个有趣点是，每个成员都被声明为 `Shared`！换句话说，你可以在不创建任何对象的情况下访问该类的任何方法或属性。这不是使用静态/`Shared` 属性或方法的建议方式；通常，当你需要在类中创建许多对象，并且需要一些信息（例如已创建对象的计数器，或一旦设置就会影响所有已创建对象的属性）时，你才会创建 `Shared` 类成员。

接下来的几节将讨论 `GameField` 类的方法，从 `IsEmpty` 方法开始。

*IsEmpty 方法*

第一个类方法 `IsEmpty` 必须检查游戏数组（`ArrGameField`）的给定 `X`、`Y` 位置是否为空。下一个方法 `CheckLines` 必须检查数组的每一行，看是否有任何一行充满了方块，并移除任何这样的行。

由于 `ArrGameField` 是一个 `Square` 对象的数组，你可以通过一个简单的测试来检查任何位置是否被分配了一个方块。

```
Public Shared Function IsEmpty(ByVal X As Integer, ByVal Y As Integer) As Boolean
    Return ArrGameField(X, Y) Is Nothing
End Function 'IsEmpty
```

4010ch01.qxd 8/20/04 1:29 PM 第 53 页

*.Nettrix：GDI+ 与碰撞检测*

还应进行一些额外的测试，以查看 `X` 或 `Y` 位置是否超出数组边界。

虽然在这个游戏中你不需要高速计算，但你可以使用改进的碰撞检测算法，这样你就可以看到使用这些算法的实际示例。

你可以使用位数组来计算碰撞，从而提高 `IsEmpty` 和 `CheckLines` 函数的性能。由于你的游戏场地宽 16 个方块，你可以创建一个新的整数数组，其中每个位必须设置（如果有一个方块与之关联）。你仍然必须维护 `ArrGameField` 数组，因为当一行被擦除或整个游戏场地必须重绘时（例如，当窗口在另一个窗口下方获得焦点时），它将用于重绘方块。

保存每行位的数组必须具有与 `ArrGameField` 相同的 `Height`，并且只有一个维度，因为 `Width` 将由每个整数中的位给出（每个元素 16 位）。当一个方块在游戏场地内停止时，将设置一个位（在 `StopSquare` 方法内部），指示一个方块占据该位置。数组定义如下代码行所示：

```
Private Shared ArrBitGameField(Height) As Integer
```

而 `IsEmpty` 函数如下：

```
Public Shared Function IsEmpty(ByVal X As Integer, ByVal Y As Integer) As Boolean
    ' 如果 Y 或 X 超出游戏场地，则返回 False
    If Y < 0 Or Y >= Height Or (X < 0 Or X >= Width) Then
        Return False
    ' 测试游戏场地第 Y 行的第 X 位
    Else
        If (ArrBitGameField(Y) And (1 << X)) <> 0 Then
            Return False
        End If
    End If
    Return True
End Function 'IsEmpty
```

在此示例代码中，第一个 `if` 语句检查 `X` 和 `Y` 参数是否在游戏场地范围内。第二个 `if` 语句值得仔细研究：`ArrBitGameField(Y) And (1 << X)` 应该测试什么？简单来说，它只是检查 `ArrBitGameField(Y)` 字节的第 x 位。

这段代码之所以有效，是因为比较运算符以二进制方式工作。`And` 运算符执行逐位比较，然后返回两个操作数的组合结果。如果两个操作数中的同一位都被设置，则该位将在结果中被设置；如果只有一个操作数或没有操作数设置了该位，则结果中该位不会被设置。53

4010ch01.qxd 8/20/04 1:29 PM 第 54 页



