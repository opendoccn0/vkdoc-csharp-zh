# 将 .Nettrix 移植到 Pocket PC

## 更新至 Pocket PC：创建用于在后备缓冲区绘图的图形对象

`GraphBackground = Graphics.FromImage(PicBackground.Image)`  
`GraphNextBlock = Graphics.FromImage(PicNextBlock.Image)`  
`End Sub`

在下一节中，我们将讨论更新 `Square` 和 `Block` 类所需进行的修改。

## 更新 Square 类

`Square` 类需要进行两项更新：修改 `Draw` 和 `Hide` 方法的接口，使其接收要使用的 `Graphics` 对象，而非 `pictureBox` 的句柄；重写 `Draw` 方法，使其绘制实心方块而非渐变填充方块，因为 Pocket PC 版本的 `Graphics` 对象不支持此功能。

最终版本的代码（如下所示）比桌面版游戏的对应代码简单得多。请参考第 1 章以比较这两种实现。

```
Public Class ClsSquare

Public location As Point

Public size As size

Public forecolor As Color

Public backcolor As Color

' 更新：Pocket PC 上没有图形路径

' 因此我们绘制一个带边框的实心矩形

Public Sub Show(Graph As Graphics)

' 绘制方块

Graph.FillRectangle(New Drawing.SolidBrush(backcolor), _

location.X, location.Y, _

size.Width, size.Height)

' 绘制方块边框

Graph.DrawRectangle(New Pen(forecolor), _

location.X, location.Y, _

size.Width - 1, size.Height - 1)

End Sub

4010bonus.qxd 8/20/04 1:27 PM Page 363

*将 .Nettrix 移植到 Pocket PC*

Public Sub Hide(Graph As Graphics)

Dim rectSquare As Rectangle

' 由于我们在纯色背景上工作，只需绘制一个实心矩形即可“隐藏”当前方块 rectSquare = New Rectangle(location.X, location.Y, _

size.Width, size.Height)

Graph.FillRectangle(New SolidBrush(ClsGameField.backcolor), rectSquare) End Sub

Public Sub New(InitialSize As size, InitialBackcolor As Color, _

InitialForecolor As Color)

size = InitialSize

backcolor = InitialBackcolor

forecolor = InitialForecolor

End Sub

End Class
```

在下一节中，我们将介绍需要对 `Block` 类进行的修改。

## 更新 Block 类

`Block` 类有超过 300 行代码，包括八个方法、两个枚举和一系列属性。由于一切组织良好，我们只需要更新绘制和隐藏方块的两个方法，使它们接收 `Graphics` 对象作为参数，并在调用 `Square` 类的相应方法时使用该对象。以下代码展示了这些方法的新代码：

```
' 在游戏场上绘制方块的每个小方块

Public Sub Show(Graph As Graphics)

' 更新至 Pocket PC：Show 方法现在接收一个图形对象 square1.Show(Graph)

square2.Show(Graph)

square3.Show(Graph)

square4.Show(Graph)

End Sub

' 在游戏场上隐藏方块的每个小方块

Public Sub Hide(Graph As Graphics)

' 更新至 Pocket PC：Hide 方法现在接收一个图形对象 square1.Hide(Graph)

square2.Hide(Graph)

4010bonus.qxd 8/20/04 1:27 PM Page 364

*附加章节*

square3.Hide(Graph)

square4.Hide(Graph)

End Sub
```

除了这些修改之外，我们还需要更改 `Rotate`、`Down`、`Left` 和 `Right` 方法内部对这些方法的调用，传入来自 `GameField` 类的 `Graphics` 对象，如下一行代码所示：  
`Show(ClsGameField.GraphBackground)`

通过这些简单的更新，我们的 `Block` 类移植工作就完成了。请注意，整个碰撞检测算法（在 `Down`、`Left` 和 `Right` 方法中实现）以及 `Rotate` 方法中的复杂逻辑都不需要更新。

在下一节中，我们将讨论主游戏窗体所需的更新。

## 更新游戏窗体

更新游戏类之后，我们需要修改游戏窗体以适应这些更新。

我们需要更新窗体的 `Load` 事件、`Start` 按钮的 `Click` 事件以及计时器的 `Tick` 事件。除了这些更改之外，我们还需要为 Pocket PC 版本创建的额外界面按钮添加代码。

让我们逐一详细查看这些更新。



从窗体的 `Load` 事件开始，我们需要调用 `GameEngine` 类的 `Initialize` 方法，以便创建后台缓冲区以及用于这些缓冲区和窗体的 `Graphics` 对象，如下段代码所示：

```
' 更新至 Pocket PC：初始化函数将创建
' 用于屏幕绘制的缓冲区和 Graphics 对象
ClsGameField.Initialize(Me, PicBackground, PicNextBlock)
```

要更新 `Start` 按钮的代码，我们需要将窗体上 `pictureBoxes` 的 `Invalidate` 方法调用（用于在开始新游戏时清屏）替换为对 `GameEngine` 类的 `Clear` 方法的调用，该方法通过绘制黑色矩形来显式清除图像。

我们还需要更新对方块 `Show` 方法的调用，以使用正确的参数，并调用 `pictureBoxes` 的 `Invalidate` 方法，该方法会将绘制内容提交到屏幕。

`Start` 按钮的 `Click` 事件的最终代码如下所示：

```
Sub CmdStart_Click(sender As Object, e As EventArgs) Handles cmdStart.Click
    TmrGameClock.Enabled = True
    cmdStart.Enabled = False
    LblScoreValue.Text = 0

    ' 清除碰撞控制数组
    ClsGameField.Reset()

    ' 清除游戏区域
    ' 更新至 Pocket PC：我们必须绘制空白屏幕，而不是简单地
    ' 使图片框图像失效
    ClsGameField.Clear()

    ' 创建并显示当前方块和下一个方块
    CurrentBlock = New clsBlock(New Point(ClsGameField.SquareSize * 6, 50))
    CurrentBlock.Show(ClsGameField.GraphBackground)
    NextBlock = New clsBlock(New Point(20, 10))
    NextBlock.Show(ClsGameField.GraphNextBlock)

    ' 刷新所有内容（更新屏幕）
    PicBackground.Invalidate()
    PicNextBlock.Invalidate()
End Sub
```

在定时器的 `Tick` 事件中，我们将执行与上一段代码相同的更新：将对 `pictureBox` 的 `Invalidate` 方法的调用替换为对新的 `GameEngine` 的 `Clear` 方法的调用，并更新对 `Block` 类的 `Show` 和 `Hide` 方法的所有调用，以传递正确的参数。

`Tick` 事件的完整代码如下所示。代码中的更新已用注释“Update to Pocket PC”标记：

```
Sub tmrGameClock_Tick(sender As Object, e As EventArgs) Handles TmrGameClock.Tick
    Static stillProcessing As Boolean = False
    Dim ErasedLines As Integer

    Try
        ' 如果上一个滴答仍在处理中，则阻止代码运行
        If stillProcessing Then Exit Sub
        stillProcessing = True

        ' 控制方块下落
        If Not CurrentBlock.Down() Then
            ' 测试游戏是否结束
            If CurrentBlock.Top = 0 Then
                TmrGameClock.Enabled = False
                cmdStart.Enabled = True

                ' 更新至 Pocket PC - 不同的参数
                ' 在 MessageBox Show 方法中
                MessageBox.Show("游戏结束", ".NetTrix", _
                    MessageBoxButtons.OK, MessageBoxIcon.Hand, _
                    MessageBoxDefaultButton.Button1)
                stillProcessing = False
                Exit Sub
            End If

            ' 使用删除的行数增加分数（如果有）
            ErasedLines = ClsGameField.CheckLines()
            LblScoreValue.Text += 100 * ErasedLines

            ' 清除游戏区域
            If ErasedLines > 0 Then
                ' 更新至 Pocket PC - Clear 方法
                ClsGameField.Clear()
                ClsGameField.Redraw()
            End If

            ' 从内存中释放当前方块
            CurrentBlock = Nothing

            ' 创建新的当前方块
            CurrentBlock = New clsBlock(New Point(ClsGameField.SquareSize * 6, _
                0), NextBlock.BlockType)
            CurrentBlock.Show(ClsGameField.GraphBackground)

            ' 从内存中释放下一个方块
            NextBlock.Hide(ClsGameField.GraphNextBlock)
            NextBlock = Nothing

            ' 创建新的下一个方块
            NextBlock = New clsBlock(New Point(20, 10))
            NextBlock.Show(ClsGameField.GraphNextBlock)
        End If

        ' 更新至 Pocket PC - 使用 invalidate 重绘屏幕
        ' 刷新屏幕
        PicBackground.Invalidate()
        stillProcessing = False
    Catch ex As Exception
        MessageBox.Show(ex.Message)
    End Try
End Sub
```

在图 9 中，我们可以看到更新的结果：游戏已经可以开始玩了。

![Image 124](img/index-385_1.jpg)

*图 9. 只需少量更新，这就是 .Nettrix II。*

代码的最后更新是包含我们创建的新按钮的事件处理程序，这些按钮名为 `cmdUp`、`cmdDown`、`cmdLeft` 和 `cmdRight`。

这些按钮的代码非常简单——只需像我们在 `KeyPress` 事件中那样调用 `currentBlock` 变量的相应方法即可（该事件在第 1 章中编写，在此版本游戏中未做任何更新）。

下一个代码清单显示了这四个按钮的代码：

```
Sub cmdUp_Click(sender As Object, e As EventArgs) Handles cmdUp.Click
    CurrentBlock.Rotate()
End Sub

Sub cmdDown_Click(sender As Object, e As EventArgs) Handles cmdDown.Click
    CurrentBlock.Down()
End Sub

Sub cmdRight_Click(sender As Object, e As EventArgs) Handles cmdRight.Click
    CurrentBlock.Right()
End Sub

Sub cmdLeft_Click(sender As Object, e As EventArgs) Handles cmdLeft.Click
    CurrentBlock.Left()
End Sub
```

![Image 125](img/index-386_1.jpg)

如前所述，`KeyPress` 事件不需要任何更新。我们可以将其保留在窗体上，以便玩家在连接了键盘的移动设备上最终可以使用导航键进行游戏。

现在，我们可以在模拟器或真实设备上运行我们的游戏并玩 .Nettrix II，如图 10 所示。

*图 10. 我们的游戏运行良好，并且我们已经达到了“游戏结束”。*

这就是创建我们游戏移动版本所需做的全部工作。在下一节中，我们将进行一些微调。

## 添加最终润色

鉴于示例游戏的简单性，本章中几乎没有改进的空间，但我们总是可以为游戏添加一些额外的润色以提高可玩性。

在本章的示例游戏中，玩了数十次后，我们觉得使用 Pocket PC 按钮界面不如使用键盘简单，因为在键盘上我们可以同时用多个手指控制导航键来操控方块。

我们无法解决这个问题，但我们可以增加游戏奖励，这样即使玩家没有清除很多行，他们也会对得分感到更满意。为此，我们将改进计分方式，为每个落下的方块增加 5 分。回顾第 1 章，游戏分数仅在填满一行时增加（每行最多 100 分）；包含这些额外奖励将使游戏更令人上瘾。

在代码中，我们只需要在 `Tick` 事件中测试碰撞的 `If` 块内再添加一行代码，如下所示：

```
If Not CurrentBlock.Down() Then
    ' 每个方块落下时增加 5 分
    lblScoreValue.Text += 5
    . . .
```

本章的示例游戏到此为止！

## 总结

在本附加章节中，我们提供了一个简单的示例，展示了如何将基于 GDI+ 的游戏移植到另一个平台——在本例中是 Pocket PC。

尽管本章并未涵盖移植游戏时可能遇到的所有问题，但它至少为我们讨论的每类错误提供了一个很好的示例：

- 由于函数或事件接口修改导致的编译错误
- 由于目标平台缺少函数和事件导致的编译错误
- 由于兼容函数或对象初始化的行为差异导致的运行时错误
- 程序功能异常，其中没有可见错误，但由于兼容函数的行为略有不同，程序无法按预期工作

关于这次迁移最有趣的细节之一是，一旦我们将代码迁移到 Pocket PC，我们就可以将所有代码复制回桌面端。



