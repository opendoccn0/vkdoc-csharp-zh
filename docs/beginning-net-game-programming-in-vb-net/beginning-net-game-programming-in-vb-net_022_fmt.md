# 第 1 章

在开始将这段伪代码翻译成 VB 之前，需要强调两点：

- 使用计时器对象来控制游戏并不常见。计时器对象不具备必要的精度或准确性（在处理小于 15 毫秒的时间帧时，你不能完全信赖它）。但对于像.Nettrix 这样的游戏，计时器所能提供的精度和准确度已经足够（请记住，你正试图让这款游戏的制作尽可能简单）。在下一章中，你将看到一个无需使用计时器、全速运行的 GDI+应用程序。
- 在游戏编程中，将游戏引擎代码放在窗体中并不常见。通常你会创建一个 `GameEngine` 类来处理所有的游戏物理和规则（正如你将在下一章中看到的）。

回顾伪代码，你会看到以下指令：`If it's at the top of the screen then`。这用于测试方块是否位于屏幕顶部。检查你的 `Block` 类，你会发现没有直接的方法来获取方块的 `Top` 位置，因此你必须测试组成该方块的每个小方格的 `Top` 位置。为了解决这个问题，对 `Block` 类进行最后的调整，添加一个新方法，如下一个代码清单所示：

```
Public Function Top() As Integer
    Return Math.Min(Square1.Location.Y, Math.Min(Square2.Location.Y, _
        Math.Min(Square3.Location.Y, Square4.Location.Y)))
End Function 'Top
```

现在你已经准备好完成你的程序了。基于前面的伪代码以及在游戏编码阶段所做的一些小改动，窗体的代码如下：

```
Private StillProcessing As Boolean = False
Private Score As Integer = 0
Private CurrentBlock As Block

Private Sub TmrGameClock_Tick(ByVal Sender As System.Object, _
    ByVal E As System.EventArgs) Handles TmrGameClock.Tick
    Dim ErasedLines As Integer

    If StillProcessing Then
        Return
    End If

    StillProcessing = True

    '管理下落方块
    If Not CurrentBlock.Down() Then
        If CurrentBlock.Top() = 0 Then
            TmrGameClock.Enabled = False
            CmdStart.Enabled = True
            MessageBox.Show("游戏结束", ".NETTRIX", MessageBoxButtons.OK, _
                MessageBoxIcon.Stop)
            StillProcessing = False
            Return
        End If

        '根据消除的行数增加分数
        ErasedLines = GameField.CheckLines()
        If ErasedLines > 0 Then
            Score += 100 * ErasedLines
            LblScoreValue.Text = Score.ToString()

            '清除游戏区域并强制窗口重绘
            PicBackground.Invalidate()
            Application.DoEvents()
            GameField.Redraw()
        End If

        '替换当前方块...
        CurrentBlock = New Block(New Point(GameField.SquareSize * 6, 0), _
            NextBlock.BlockType)
        CurrentBlock.Show(PicBackground.Handle)
    End If

    StillProcessing = False
End Sub 'TmrGameClock_Tick
```

将上面的代码清单与之前的伪代码进行比较，确保你理解了每一行代码。

窗体的 `Load` 事件、`KeyDown` 事件以及 `Start` 按钮的代码保持不变。.Nettrix 的最终版本现已编码完成。运行游戏时，它看起来就像图 1-32 所示的屏幕。

现在你可以玩自己制作的俄罗斯方块克隆版了，并准备根据下一节讨论的更改对其进行改进。

![Image 21](img/index-82_1.jpg)

*图 1-32. .Nettrix 的最终版本*

## 添加最后的润色

在玩了几分钟第一个版本的.Nettrix 后，每个玩家都会怀念几乎所有俄罗斯方块类型游戏都具备的两个重要功能：一个用于显示下一个将要出现的方块的功能，以及某种暂停游戏的方法，以应对紧急情况（比如你的老板穿过办公室朝你走来）。

既然你已经完成了所有基类，这很容易实现。接下来的几节将讨论这些功能以及其他一些改进你第一个游戏的方法。

### 编码下一个方块功能

为了显示下一个方块，你可以在窗体上创建一个新的 `PictureBox` 来容纳下一个方块的图像，并调整 `Start` 按钮的点击事件和 `Timer_Tick` 事件。你可以使用在 `Block` 构造函数中创建的可选参数，根据下一个方块的方块类型来创建新的方块。

要实现此功能，你需要在窗体的通用部分创建一个变量来保存下一个方块。

```
private Block NextBlock;
```

在 `CmdStart_Click` 事件的末尾，添加两行代码来创建下一个方块。

```
NextBlock = new Block(new Point(20, 10), Block.BlockTypes.Undefined);
NextBlock.Show(PicNextBlock.Handle);
```

![Image 22](img/index-83_1.jpg)

最后，调整计时器的 `Tick` 事件，以便在当前方块停止下落时创建一个新方块，并强制 `CurrentBlock` 的类型与 `NextBlock` 的类型相同。

```
'替换当前方块...
CurrentBlock = New Block(New Point(GameField.SquareSize * 6, 0), _
    NextBlock.BlockType)
CurrentBlock.Show(PicBackground.Handle)

'创建下一个方块
NextBlock.Hide(PicNextBlock.Handle)
NextBlock = New Block(New Point(20, 10), Block.BlockTypes.Undefined)
NextBlock.Show(PicNextBlock.Handle)
```

现在你可以运行游戏，看到下一个方块显示在你刚刚创建的图片框中，如图 1-33 所示。

*图 1-33. 显示下一个方块*

下一节将展示另一个改进：游戏暂停功能。

### 编码游戏暂停功能

要创建暂停功能，你只需要在按下特定键时停止计时器——在本例中，你使用 Escape (Esc) 键。在 `KeyDown` 事件中进行一个简单的调整，为 `Keys.Escape` 值添加一个额外的 `case` 子句，即可实现。