# 第 2 章

我们展示这些细节是为了阐明一点：一个游戏项目，和其他任何项目一样，在开发过程中都会遇到问题。项目规划得越好，编码阶段出现意外行为的可能性就越小。尽管如此，也无法保证能一蹴而就。如果你认为修改能让游戏运行更快、更稳定或更容易添加新功能，那么不要羞于回头修正一切。

另一个需要特别小心的细节是设置游戏场地大小的代码：当你调整游戏场地大小时，游戏场地窗口也必须相应调整大小。你必须在`FrmGameField`窗口的`Load`事件中完成此操作。

```
Private Sub GameField_Load(ByVal Sender As System.Object, _
    ByVal E As System.EventArgs) Handles MyBase.Load
    PicGameField.Location = New Point(0, 0)
    PicGameField.Size = New Size(MainGame.NetterpillarGameEngine.Width * _
        Sprite.IMAGE_SIZE, MainGame.NetterpillarGameEngine.Height * _
        Sprite.IMAGE_SIZE)
    Me.ClientSize = PicGameField.Size
End Sub
```

完成这最后一点调整后，你的代码就能工作了。但你还没有游戏结束的代码。我们接下来会展示这部分。

## 为游戏结束编写代码

回顾游戏提案，你可以看到我们声明：“当所有玩家（电脑或人类玩家）死亡，或者最后一个蘑菇被吃掉时，游戏结束。”

由于你有一个属性用于判断玩家是否死亡，还有一个属性用于存储蘑菇数量（每次吃掉一个蘑菇时该数量会减少），你只需要在`Render`过程中包含代码来测试上述条件，并在满足任一条件时将`GameOver`属性设置为`True`。

```
public Sub Render()
    ' 移动毛毛虫。
    MoveNetterpillars()
    ' 如果所有毛毛虫都死亡 - 游戏结束。
    GameOver = true
    Dim I As Integer
    For I = 0 To NetterpillarNumber - 1
        If Not NetterPillars(I).IsDead Then
            GameOver = False
        End If
    Next I
    ' 如果所有蘑菇都被吃掉 - 游戏结束
    If MushroomNumber = 0 Then
        GameOver = True
    End If
```

你千万不要忘记移除在`FrmGameField`的键盘事件处理程序中通过按下`Esc`键强制游戏结束的代码，除非你希望在完成的游戏中保留此行为。

虽然游戏结束的代码运行良好，但如果你加入一个显示游戏统计信息（例如毛毛虫的大小）的界面，可以让玩家更清楚地了解自己的表现，从而得到改进。这样的界面将在“添加最终润色”部分添加；现在，让我们修改代码，加入一个真正的电脑控制对手。

## 最终版本：为毛毛虫编写 AI 代码

为了完成你的游戏，你需要编写`NetterpillarAI`类，并在`Main`过程中进行最终调整，如下几节所示。

### 毛毛虫 AI 类

正如你在游戏提案和游戏项目中所决定的，你只需要使用一种简单形式的人工智能。只需避开墙壁，并在附近有蘑菇时吃掉它们，仅此而已。

```
Public Class AINetterpillar
    Inherits GameEngine
    Private RandomPercent As Integer = 5
    Public Function ChooseNetterpillarDirection(CurrentLocation As Point, _
        CurrentDirection As Sprite.CompassDirections) As Sprite.CompassDirections
    Public Function RandomDirection(CurrentLocation As Point, _
        ChooseCompassDirections As Sprite.CompassDirections) _
        As Sprite.CompassDirections
End Class
```

```
4010ch02.qxd 8/20/04 2:25 PM Page 130
```



