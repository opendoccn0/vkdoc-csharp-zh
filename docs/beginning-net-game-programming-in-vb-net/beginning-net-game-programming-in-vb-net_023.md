# 第 1 章

`Private Sub NetTrix_KeyDown(ByVal Sender As Object, ByVal E As _`
`System.Windows.Forms.KeyEventArgs) Handles MyBase.KeyDown`
`Select Case E.KeyCode`
`Case Keys.Right`
`CurrentBlock.Right()`
`Case Keys.Left`
`CurrentBlock.Left()`
`Case Keys.Up`
`CurrentBlock.Rotate()`
`Case Keys.Down`
`CurrentBlock.Down()`
`Case Keys.Escape`
`TmrGameClock.Enabled = Not TmrGameClock.Enabled`
`If TmrGameClock.Enabled Then`
`Me.Text = ".NETTrix"`
`Else`
`Me.Text = ".NETTrix — 按'Esc'键继续"`
`End If`
`Case Else`
`End Select`
`Invalidate()`
`End Sub 'NetTrix_KeyDown`

在下一节中，我们将讨论如何改进游戏的图形部分。

## 编写窗口重绘代码

你的游戏有一个小问题：当 `.Nettrix` 窗口被其他窗口覆盖时，游戏区域不会被重绘。你可以通过在窗体的 `Activate` 事件中调用 `GameField` 的 `Redraw` 方法来解决这个问题（`Activate` 事件在窗体失去焦点后重新获得焦点时触发）。

```
Private Sub NetTrix_Activated(ByVal Sender As Object, ByVal E As _
System.Windows.Forms.EventArgs) Handles MyBase.Activated
'当窗口在失去焦点给其他窗口后重新获得焦点时触发此事件
'因此，我们重绘整个游戏区域
'清除游戏区域
PicBackground.Invalidate()
Application.DoEvents()
GameField.Redraw()
If Not (NextBlock Is Nothing) Then
NextBlock.Show(PicNextBlock.Handle)
End If
End Sub 'NetTrix_Activated
```

即使使用这种方法，在某些情况下窗口仍然无法正确重绘。为了达到最佳效果，你应该在计时器的 `Tick` 事件中调用 `Redraw` 方法，但由于这可能会影响游戏速度，请保持代码原样。

下一节将讨论一些关于未来游戏增强功能的建议。

## 进一步改进

你可以做的最后两项改进是为游戏创建关卡和制作配置界面，但这些我们将留给你自己完成。

要创建游戏关卡，你可以使用如下基本规则：每过 3 分钟，方块下落速度增加 10%，游戏关卡增加一级，每个方块获得的分数乘以当前关卡数。你只需调整计时器滴答过程，加入此规则的逻辑即可。

对于配置界面，你可以选择是否显示下一个方块图像（相应地设置 `picNextBlock` 的 `Visible` 属性），并调整屏幕上的方块大小，这样视力不佳的玩家可以使用大块方块，而喜欢像素级挑战的玩家则可以使用单像素方块。

由于整个游戏基于 `GameField.SquareSize` 常量，实现此功能只需创建配置窗口并根据所选方块大小调整屏幕尺寸即可。以下代码清单旨在强调最后这一点；只需将以下代码添加到过程中，即可在配置后调整屏幕大小：

```
'根据类常量调整窗体大小和位置
'在窗口高度上，加上窗口标题栏的高度
Height = GameField.Height * GameField.SquareSize + _
(Height - ClientSize.Height) + 3 '3=边框宽度
Width = GameField.Width * GameField.SquareSize + 120
PicBackground.Height = GameField.Height * GameField.SquareSize + 4
PicBackground.Width = GameField.Width * GameField.SquareSize + 4
PicNextBlock.Left = GameField.Width * GameField.SquareSize + 12
LblNextBlock.Left = GameField.Width * GameField.SquareSize + 12
LblScore.Left = GameField.Width * GameField.SquareSize + 12
LblScoreValue.Left = GameField.Width * GameField.SquareSize + 12
CmdStart.Left = GameField.Width * GameField.SquareSize + 12
```

你没有调整字体大小或按钮大小，因此要适应更小的尺寸，需要对代码进行一些更新。

在可下载的源代码中，代码位于窗体的 `Load` 事件中，因此你可以通过调整 `SquareSize` 常量并重新编译代码来尝试不同的尺寸。

最后，如果你想查看此游戏的更面向对象的实现，可以看看 Chris Sells 在他的 Wahoo 实现（`http://www.sellsbrothers.com/wahoo`）中是如何做的。它使用了类似的遮罩技术，但对方块的处理方式与本示例不同。

## 本章小结

在本章中，你创建了你的第一个游戏 `.Nettrix`，并探索了一些即使在复杂游戏中也会用到的重要概念，包括：

- 关于 GDI+ 和 VB 中新的 `Graphics` 对象的基本概念
- 关于碰撞检测的基本概念，以及如何在游戏中实现快速碰撞算法的一些建议
- 在 VB 中创建简单类和位运算符
- 基于游戏提案并在游戏项目支持下创建基本游戏引擎

在下一章中，我们将向你介绍人工智能的概念，如何创建具有计算机控制角色的游戏，以及如何使用 GDI+ 创建更快的图形例程。你还将学习一些关于面向对象编程的额外概念。

## 参考书目

James Arvo, “A Simple Method for Box-Sphere Intersection Testing,” in *Graphics* *Gems*, edited by Andrew S. Glassner (Academic Press, New York, 1990) 64

![图 23](img/index-87_1.jpg)

