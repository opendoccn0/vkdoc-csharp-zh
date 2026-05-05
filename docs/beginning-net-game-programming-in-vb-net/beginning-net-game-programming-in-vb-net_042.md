# 第 2 章

`IncX = -1`

`IncY = 0`

`Case Sprite.CompassDirections.North`

`IncX = 0`

`IncY = -1`

`Case Sprite.CompassDirections.South`

`IncX = 0`

`IncY = 1`

`End Select`

' 更新游戏场地 - 在网虫移动后清空场地
`ArrGameField(NetterPillars(I).NetterBody( _
(NetterPillars(I).NetterBodyLength - 1)).Location.X, _
NetterPillars(I).NetterBody((NetterPillars(I).NetterBodyLength _
- 1)).Location.Y) = GameObjects.Empty`

' 移动网虫
`NetterPillars(I).Move(NetterPillars(I).Location.X + IncX, _
NetterPillars(I).Location.Y + IncY, ScreenWinHandle)`

' 更新游戏场地 - 设置网虫头部
`ArrGameField(NetterPillars(I).Location.X, _
NetterPillars(I).Location.Y) = GameObjects.Netterpillar`
`Next I`

`End Sub`

要完成 `GameField` 类的第二版草稿，你需要在 `Render` 过程中调用 `MoveNetterpillars` 方法，如下所示：

```
Public Sub Render()
    MoveNetterpillars()
    Redraw()
End Sub
```

并更新 `Redraw` 方法，加入绘制网虫的代码行。

```
Dim I As Integer
For I = 0 To NetterpillarNumber - 1
    If Not NetterPillars(I).IsDead Then
        NetterPillars(I).Draw(ScreenWinHandle)
    End If
Next I
```

`4010ch02.qxd 8/20/04 2:25 PM Page 115`

*.Netterpillars：人工智能与精灵*

你的主程序不需要任何更新，但如果你想测试 `Move` 方法，则需要在键盘处理程序中添加一些新代码，根据按下的按键来更新玩家角色的方向。

```
Private Sub GameField_KeyDown(ByVal Sender As Object, ByVal E As System.Windows.Forms.KeyEventArgs) Handles MyBase.KeyDown
    ' 仅为玩家设置下一个方向。
    ' 我们不允许玩家从当前方向后退，
    ' 因为如果这样做，他会死亡，并且不明白自己为何死亡。
    Select Case E.KeyCode
        Case Keys.Right
            If MainGame.NetterpillarGameEngine.Player1.Direction <> _
                Sprite.CompassDirections.West Then
                MainGame.NetterpillarGameEngine.Player1.Direction = _
                    Sprite.CompassDirections.East
            End If
        Case Keys.Left
            If MainGame.NetterpillarGameEngine.Player1.Direction <> _
                Sprite.CompassDirections.East Then
                MainGame.NetterpillarGameEngine.Player1.Direction = _
                    Sprite.CompassDirections.West
            End If
        Case Keys.Up
            If MainGame.NetterpillarGameEngine.Player1.Direction <> _
                Sprite.CompassDirections.South Then
                MainGame.NetterpillarGameEngine.Player1.Direction = _
                    Sprite.CompassDirections.North
            End If
        Case Keys.Down
            If MainGame.NetterpillarGameEngine.Player1.Direction <> _
                Sprite.CompassDirections.North Then
                MainGame.NetterpillarGameEngine.Player1.Direction = _
                    Sprite.CompassDirections.South
            End If
    End Select
End Sub
```

在上述代码的键盘处理程序中，请注意条件语句：它们会测试当前玩家的方向，并阻止其向后移动，因为当你加入碰撞检测后，向后移动将导致网虫立即死亡。

![Image 39](img/index-138_1.jpg)

`4010ch02.qxd 8/20/04 2:25 PM Page 116`

## 第 2 章

图 2-16 展示了此代码草稿的测试结果。

*图 2-16. 测试网虫*

这次测试将非常迅速：因为你尚未实现碰撞检测，也没有实现人工智能，所以由计算机控制的网虫会径直穿过场地，并从屏幕边缘消失。游戏会在几秒钟后崩溃。

*第三版草稿：编写游戏引擎与碰撞检测*

在编码的最后部分，你将完成 `GameEngine` 类，并为计算机控制的网虫编写人工智能代码。你还需要添加代码，使配置屏幕能够正常工作。

*GameEngine 类*

要编写 `GameEngine` 类的接口，你必须参考游戏项目阶段创建的类图，并包含实现细节。

`GameEngine` 类的接口如下代码清单所示：

`4010ch02.qxd 8/20/04 2:25 PM Page 117`

*.Netterpillars：人工智能与精灵*

```
Public Class GameEngine
    Public Width As Integer = 25
    Public Height As Integer = 25
    Public Shared BackgroundImage As Image

    ' 此数组和枚举控制对象碰撞。
    Protected Shared GameField(,) As GameObjects

    Protected Enum GameObjects
        Mushroom = 0
        Empty = 1
        Branch = 3
        Netterpillar = 4
    End Enum

    Private ScreenWinHandle As System.IntPtr

    ' 游戏对象
    Private ObjBranches() As Branch
    Private ObjMushrooms As Mushroom
    Private MushroomNumber As Integer = 75
    Public NetterPillars(4) As Netterpillar
    Public NetterpillarNumber As Integer = 1
    Public Player1 As Netterpillar

    ' 控制游戏结束。
    Public GameOver As Boolean
    Public Paused As Boolean

    ' 这些属性被定义为属性过程，并且
    ' 它们使用上述枚举作为属性类型。
    Public Size As GameFieldSizes
    Public Mushrooms As MushroomQuantity

    Public Sub MoveNetterpillars()
    Public Sub KillNetterPillar(Netterpillar As Netterpillar)
    Public Sub Render()
    Public Sub CreateGameField(WinHandle As System.IntPtr)
    Public Sub Redraw()
End Class
```

`4010ch02.qxd 8/20/04 2:25 PM Page 118`



## 第 2 章

接下来，你开始编写碰撞检测代码。这通过让 `GameField` 数组容纳所有游戏对象来实现，并且在移动网虫（唯一移动的对象）之前，检查是否存在任何碰撞。

你在构造函数中填充该数组，包括在创建对象后立即设置数组的几行代码。此时，你可以对 `New` 和 `Draw` 过程进行一个简单的改进：无需创建数十个蘑菇对象，只需创建一个对象，并在需要绘制游戏场上的所有蘑菇时移动它即可。这对你的碰撞检测算法没有影响，因为你会使用 `GameField` 而非 `Mushroom` 对象来测试碰撞。

你只需在你之前编写的 `New` 过程中加入以下几行代码，从一个初始化循环开始，该循环会将数组中的所有对象设置为 `Empty`：

```
' 初始化游戏数组（用于碰撞检测）
Dim X As Integer
Dim Y As Integer
For X = 0 To Width - 1
    For Y = 0 To Height - 1
        ArrGameField(X, Y) = GameObjects.Empty
    Next Y
Next X
```

创建网虫后，你插入代码，将数组中每条网虫（头部和身体）的所有位置设置为 `Netterpillar` `GameObjects` 枚举成员。

```
' 用网虫填充数组
For I = 0 To NetterpillarNumber - 1
    ArrGameField(NetterPillars(I).Location.X, NetterPillars(I).Location.Y) = GameObjects.Netterpillar
    Dim J As Integer
    For J = 0 To (NetterPillars(I).NetterBodyLength) - 1
        ArrGameField(NetterPillars(I).NetterBody(J).Location.X, _
            NetterPillars(I).NetterBody(J).Location.Y) = GameObjects.Netterpillar
    Next J
Next I
```

由于树枝只是限制你的游戏场地，你可以简单地执行一些循环，将所有边界（`X = 0`、`Y = 0`、`X = Width – 1` 或 `Y = Height – 1` 的数组元素）设置为 `Branch` `GameObjects` 枚举成员。

```
For X = 0 To Width - 1
    ArrGameField(X, 0) = GameObjects.Branch
    ArrGameField(X, Height - 1) = GameObjects.Branch
Next X
For Y = 0 To Height
    ArrGameField(0, Y) = GameObjects.Branch
    ArrGameField(Width - 1, Y) = GameObjects.Branch
Next Y
```

至于蘑菇，你只需为每个新添加的蘑菇将数组位置设置为枚举元素 `Mushroom`。你还需要对你之前用作存根（stub）的代码进行两项改进：首先，检查所选随机数组位置是否没有对象，如果有，则选择另一个位置，直到找到一个 `Empty` 数组槽位。

其次，按照之前的计划，让我们通过只创建一个蘑菇来节省内存，并在需要绘制游戏场地时简单地将其从一个地方移动到另一个地方。蘑菇创建的最终代码如下：

```
ObjMushrooms = New Mushroom
Dim Randx, Randy As Integer
For I = 0 To MushroomNumber - 1
    ' 检查以确保我们不会在其他对象之上创建蘑菇
    Do
        Randx = Rand.Next(0, Me.Width - 2) + 1
        Randy = Rand.Next(0, Me.Height - 2) + 1
    Loop While ArrGameField(Randx, Randy) <> GameObjects.Empty
    ArrGameField(Randx, Randy) = GameObjects.Mushroom
Next I
```

请注意，你必须将 `ObjMushrooms` 属性定义更改为一个变量，而不是数组。在 `Redraw` 方法中绘制蘑菇的代码如下：

```
Dim X As Integer
For X = 0 To Width - 1
    Dim Y As Integer
    For Y = 0 To Height - 1
        If ArrGameField(X, Y) = GameObjects.Mushroom Then
            ObjMushrooms.Location = New Point(X, Y)
            ObjMushrooms.Draw(ScreenWinHandle)
        End If
    Next Y
Next X
```

## 第 2 章

通过这些修改，你的构造函数和 `Draw` 方法正在填充数组，这将帮助你进行碰撞检测。你现在需要更改 `MoveNetterpillars` 方法，以便在网虫移动时检查任何碰撞，并采取如下相应措施：

-   如果网虫撞到障碍物，则杀死它。
-   当网虫与蘑菇碰撞时，使其变大，调用 `Netterpillar` 类的 `EatAndMove` 方法；此时，你应该减少蘑菇数量计数器，以便知道何时所有蘑菇都被吃掉了。
-   当没有碰撞时，移动网虫。

在每种情况下，你都必须记住清空网虫之前访问过的每个位置的数组，以避免幽灵碰撞。你将需要把 `MoveNetterpillars` 中对 `Move` 方法的调用更改为一个考虑到上述操作的选择结构。记住，这段代码紧跟在设置 `incX` 和 `incY` 变量的代码之后；为了指向网虫将要占据的下一个位置，你必须测试当前位置加上这些增量变量。

```
Select Case ArrGameField(NetterPillars(I).Location.X + IncX, _
    NetterPillars(I).Location.Y + IncY)
    Case GameObjects.Empty
        ' 更新游戏场地 - 在网虫离开后清空场地
        ArrGameField(NetterPillars(I).NetterBody( _
            (NetterPillars(I).NetterBodyLength - 1)).Location.X, _
            NetterPillars(I).NetterBody((NetterPillars(I).NetterBodyLength – 1) _
            ).Location.Y) = GameObjects.Empty
        ' 移动网虫
        NetterPillars(I).Move(NetterPillars(I).Location.X + IncX, _
            NetterPillars(I).Location.Y + IncY, ScreenWinHandle)
        ' 更新游戏场地 - 设置网虫头部
        ArrGameField(NetterPillars(I).Location.X, NetterPillars(I).Location.Y) = _
            GameObjects.Netterpillar
    Case GameObjects.Mushroom
        ' 减少蘑菇数量
        MushroomNumber -= 1
        NetterPillars(I).EatAndMove(NetterPillars(I).Location.X + IncX, _
            NetterPillars(I).Location.Y + IncY, ScreenWinHandle)
        ' 更新游戏场地 - 设置网虫头部
        ArrGameField(NetterPillars(I).Location.X, NetterPillars(I).Location.Y) = _
            GameObjects.Netterpillar
    Case Else
        KillNetterPillar(NetterPillars(I))
End Select
```

现在测试你的程序所需要做的就是编写 `KillNetterpillar` 方法，该方法将从游戏场地中擦除网虫，并对 `Netterpillar` 对象和数组字段进行更新。

```
Public Sub KillNetterPillar(ByVal Netterpillar As Netterpillar)
    Netterpillar.IsDead = True
    ' 清空游戏场地
    ArrGameField(Netterpillar.Location.X, Netterpillar.Location.Y) = _
        GameObjects.Empty
    Netterpillar.Remove(ScreenWinHandle)
    Dim I As Integer
    For I = 0 To Netterpillar.NetterBodyLength - 1
        ArrGameField(Netterpillar.NetterBody(I).Location.X, _
            Netterpillar.NetterBody(I).Location.Y) = GameObjects.Empty
        Netterpillar.NetterBody(I).Remove(ScreenWinHandle)
    Next I
End Sub
```

在上面的代码中，你重置了头部和身体的数组元素，调用了 `Netterpillar` 类的 `Remove` 方法将其从视野中移除，最后将网虫的 `IsDead` 属性设置为 `true`。

此时，在编写完 `KillNetterpillar` 方法后，你可能注意到在你已经编写的方法中忘记做一件事：你忘记在 `MoveNetterpillars` 方法中移动网虫时以及在 `Redraw` 方法中绘制网虫时检查它是否还活着！好吧，别慌，你只需添加一个 `if` 语句来解决这个问题。`MoveNetterpillar` 方法将变成如下形式：

```
public Sub MoveNetterpillars()
    ...
    For I = 0 To NetterpillarNumber - 1
        If Not NetterPillars(I).IsDead Then
            ' 在此处放置 "MoveNeterpillar" 代码。
        End If
    Next i
End Sub
```



## 第 2 章

以下是更新后的 `Redraw` 过程代码：

```
...
Dim I As Integer
For I = 0 To NetterpillarNumber - 1
    If Not NetterPillars(I).IsDead Then
        NetterPillars(I).Draw(ScreenWinHandle)
    End If
Next I
...
```

这将防止已死亡的毛毛虫继续移动和被重新绘制。

现在你可以测试程序了。界面与第二版草稿相同，但现在你可以有效地吃掉蘑菇并变大，碰到障碍物时则会死亡。

### 第四版草稿：编写配置界面和游戏结束逻辑

在开始编写 AI 代码之前，我们先为游戏添加一些细节，包括配置界面的代码和游戏结束的检测逻辑。

#### 编写配置界面代码

查看配置界面的视觉原型，你会发现有两个属性无法直接映射为数字：游戏场地大小和屏幕上的蘑菇数量。为了更直接地将界面映射到游戏场地属性，我们添加两个属性过程：`Size`（用于设置宽度和高度属性）和 `Mushrooms`（用于根据当前游戏场地大小设置 `MushroomNumber` 属性），代码如下所示。

以下是 `Size` 属性：

```
Public Enum GameFieldSizes
    Small = 2
    Medium = 1
    Big = 0
End Enum

Private Actualsize As GameFieldSizes = GameFieldSizes.Medium

Public Property Size() As GameFieldSizes
    Get
        Return Actualsize
    End Get
    Set(ByVal Value As GameFieldSizes)
        Actualsize = Value
        Select Case Value
            Case GameFieldSizes.Small
                Width = 15
                Height = 15
            Case GameFieldSizes.Medium
                Width = 25
                Height = 25
            Case GameFieldSizes.Big
                Width = 40
                Height = 30
        End Select
    End Set
End Property
```

接下来是 `Mushroom` 属性：

```
Public Enum MushroomQuantity
    Few = 2
    JustRight = 1
    Many = 0
End Enum

Public Property Mushrooms() As MushroomQuantity
    Get
        Return TotalMushrooms
    End Get
    Set(ByVal Value As MushroomQuantity)
        TotalMushrooms = Value
        Select Case Value
            Case MushroomQuantity.Few
                MushroomNumber = 25
            Case MushroomQuantity.JustRight
                MushroomNumber = 75
            Case MushroomQuantity.Many
                MushroomNumber = 125
        End Select
        If Size = GameFieldSizes.Medium Then
            MushroomNumber *= 2
        Else
            If Size = GameFieldSizes.Big Then
                MushroomNumber *= 3
            End If
        End If
    End Set
End Property
```

你还需要调整构造函数，因为目前总是创建四条毛毛虫。应改用 `NetterpillarNumber` 属性，该属性将在配置窗口中设置。

由于你将创建一到四条毛毛虫，我们来定义每条毛毛虫的生成位置：

- 如果只有一条毛毛虫，则将其创建在屏幕中央。
- 如果有两条毛毛虫，则将其创建在 Y 轴（垂直方向）中央，X 轴（水平方向）的 1/3 和 2/3 处，这样毛毛虫与边界之间以及两条毛毛虫之间的距离保持恒定。最好让它们朝不同方向移动，因此一条朝北，另一条朝南。
- 如果有三条毛毛虫，则将其放置在 X 轴的 1/4、2/4 和 3/4 处，Y 轴中央，分别朝南、北、南方向移动。
- 如果有四条毛毛虫，则将其放置在一个正方形中，每条毛毛虫朝向下一个顶点方向。顶点位置分别为：垂直 1/3、水平 1/3；垂直 1/3、水平 2/3；垂直 2/3、水平 2/3；垂直 2/3、水平 1/3。

该逻辑的代码如下所示：

```
' 创建毛毛虫。
Select Case NetterpillarNumber
    Case 1
        NetterPillars(0) = New Netterpillar(CInt(Me.Width / 2), _
            CInt(Me.Height) / 2, Sprite.CompassDirections.South, False)
    Case 2
        NetterPillars(0) = New Netterpillar(CInt(Me.Width / 3), _
            CInt(Me.Height) / 2, Sprite.CompassDirections.South, False)
        NetterPillars(1) = New Netterpillar(CInt(Me.Width / 3) * 2, _
            CInt(Me.Height) / 2, Sprite.CompassDirections.North, True)
    Case 3
        NetterPillars(0) = New Netterpillar(CInt(Me.Width / 4), _
            CInt(Me.Height) / 2, Sprite.CompassDirections.South, False)
        NetterPillars(1) = New Netterpillar(CInt(Me.Width / 4) * 2, _
            CInt(Me.Height) / 2, Sprite.CompassDirections.North, True)
        NetterPillars(2) = New Netterpillar(CInt(Me.Width / 4) * 3, _
            CInt(Me.Height) / 2, Sprite.CompassDirections.South, True)
    Case 4
        NetterPillars(0) = New Netterpillar(CInt(Me.Width / 3), _
            CInt(Me.Height) / 3, Sprite.CompassDirections.South, False)
        NetterPillars(1) = New Netterpillar(CInt(Me.Width / 3), _
            CInt(Me.Height) / 3 * 2 - 1, Sprite.CompassDirections.East, True)
        NetterPillars(2) = New Netterpillar(CInt(Me.Width / 3) * 2 - 1, _
            CInt(Me.Height) / 3 * 2 - 1, Sprite.CompassDirections.North, True)
        NetterPillars(3) = New Netterpillar(CInt(Me.Width / 3) * 2 - 1, _
            CInt(Me.Height) / 3, Sprite.CompassDirections.West, True)
End Select
```

为了让你能够测试配置代码，需要在配置界面的 `Load` 事件和 `OK` 按钮中添加一些代码。

加载窗体时，必须将控件设置为 `ObjGameEngine` 每个配置属性的当前值。

```
Sub Config_Load(Sender As Object, E As System.EventArgs) Handles MyBase.Load
    UpdGameField.SelectedIndex = CInt(MainGame.NetterpillarGameEngine.Size)
    UpdNetterpillars.Value = MainGame.NetterpillarGameEngine.NetterpillarNumber
    UpdMushrooms.SelectedIndex = CInt(MainGame.NetterpillarGameEngine.Mushrooms)
End Sub
```

在 `OK` 点击过程中，执行相反操作，将 `ObjGameEngine` 属性设置为窗体上设置的值。

```
Sub CmdOK_Click(Sender As System.Object, E As System.EventArgs) _
    Handles CmdOK.Click
    MainGame.NetterpillarGameEngine.Size = _
        CType(UpdGameField.SelectedIndex, GameEngine.GameFieldSizes)
    MainGame.NetterpillarGameEngine.NetterpillarNumber = _
        CInt(System.Math.Round(UpdNetterpillars.Value))
    MainGame.NetterpillarGameEngine.Mushrooms = _
        CType(UpdMushrooms.SelectedIndex, GameEngine.MushroomQuantity)
End Sub
```

现在所有内容都已正确定位，但你需要在程序的某个时刻显示配置对话框，否则将无法更改配置设置。是时候回到 `Main` 过程，在其中包含主窗口，通过该窗口你可以更改配置、开始新游戏或退出游戏。该窗口将是项目阶段展示的视觉原型，其中包含一些代码，位于第 125 页。

![图 40](img/index-148_1.jpg)



