# 第 1 章

*图 1-22. 最终类图*

`表 1-3`列出了新类的方法和属性，以及每个方法的简短说明。

*表 1-3. 游戏场地类成员*

| **类型** | **名称** | **描述** |
| --- | --- | --- |
| 属性 | `Width` 和 `Height` | 表示游戏场地的宽度和高度，以方格为单位。 |
| 属性 | `SquareSize` | 指示每个方格的大小，以便将像素转换为方格。 |
| 属性 | `ArrGameField` | 构成一个数组，用于存储所有已停止下落方块中的所有方格。 |
| 方法 | `CheckLines` | 检查是否存在完整的水平行，如果存在则将其擦除，并返回擦除的行数，以便主程序增加玩家的分数。 |
| 方法 | `IsEmpty` | 检查特定位置（给定的 X 和 Y 坐标）的方格是否为空，从而判断方块是否在移动中。 |
| 方法 | `Redraw` | 强制完全重绘游戏场地。当某一行被擦除或另一个窗口覆盖了你的窗口时，将使用此方法。 |

`4010ch01.qxd 8/20/04 1:29 PM 第 31 页`

*.Nettrix：GDI+与碰撞检测*

在实际项目中，你可能会在此基础上更进一步，细化所有方法以包含它们的接口（接收参数和返回值），并指定属性的数据类型，这可能会导致对类图进行另一次修订。但我们在这里已经给出了基本思路，这才是重点。

## 编码阶段

在编写任何项目的代码时，创建驱动程序和桩模块通常很有用，以便你可以分别测试每个组件。驱动程序是控制其他底层程序的程序，而桩模块是模拟底层程序行为的程序，允许测试更高级别的代码。为了展现真实的编码阶段，你有时会使用此类技术来逐步验证所编写的代码。

你将经历三个版本，从初稿到最终代码：

1.  初稿：编写`Square`类。
2.  第二稿：编写`Block`类。
3.  最终版本：编写`GameField`类和游戏引擎。

你从最低级别的类`Square`开始编码，下一节将进行介绍。

### 初稿：编写 Square 类

回顾游戏项目，你找到了类的基本结构，并创建了公共类接口。

```
Public Class Square

    Public Location As Point
    Public Size As Size
    Public ForeColor As Color
    Public BackColor As Color

    Public Sub Show(WinHandle As System.IntPtr)
    End Sub 'Show

    Public Sub Hide(WinHandle As System.IntPtr)
    End Sub 'Hide

End Class 'Square
```

`4010ch01.qxd 8/20/04 1:29 PM 第 32 页`

## 第 1 章

类方法将在下一节中展示。

### Show 和 Hide 方法

在`Show`方法中，你需要做的就是调整上一节中创建路径渐变矩形的代码。对于`Hide`方法，你可以用更简单的方式隐藏矩形：由于你将使用单色背景（目前没有纹理或位图），你可以简单地再次绘制矩形，这次使用纯色，即与背景相同的颜色。

为了创建可供任何程序员日后更新的通用代码，最好不要在程序中使用固定值。在此示例中，你最好从某个变量中读取游戏场地的背景颜色，这样如果以后将其更新为另一种颜色，你的`Hide`方法仍然可以正常工作。此颜色值应该是`GameField`类的一个属性，但由于此属性未出现在你的游戏项目中，你需要使用这个新属性来更新它。在实际项目中，某些细节（如此处所示）通常只有在编码阶段才会显现，因为项目通常无法预测所有可能的细节。

`Square`类的代码如下所示：

```
Public Class Square

    Public Location As Point
    Public Size As Size
    Public ForeColor As Color
    Public BackColor As Color

    ' 使用上述属性绘制一个带有渐变路径的矩形。
    Public Sub Show(WinHandle As System.IntPtr)
        Dim GameGraphics As Graphics
        Dim GraphPath As GraphicsPath
        Dim BrushSquare As PathGradientBrush
        Dim SurroundColor() As Color
        Dim RectSquare As Rectangle

        ' 获取背景图片的 Graphics 对象。
        GameGraphics = Graphics.FromHwnd(WinHandle)

        ' 创建一个由一个矩形组成的路径。
        GraphPath = New GraphicsPath()
        RectSquare = New Rectangle(Location.X, Location.Y, Size.Width, Size.Height)

        GraphPath.AddRectangle(rectSquare)

        ' 创建用于绘制方块的渐变画笔。
        ' 注意：有一个中心颜色和一个边框颜色数组。
        BrushSquare = New PathGradientBrush(graphPath)
        BrushSquare.CenterColor = ForeColor
        SurroundColor = BackColor
        BrushSquare.SurroundColors = surroundColor

        ' 最后绘制方块。
        GameGraphics.FillPath(brushSquare, graphPath)
    End Sub 'Show

    Public Sub Hide(WinHandle As System.IntPtr)
        Dim GameGraphics As Graphics
        Dim RectSquare As Rectangle

        ' 获取背景图片的 Graphics 对象。
        GameGraphics = Graphics.FromHwnd(WinHandle)

        ' 绘制方块。
        RectSquare = New Rectangle(Location.X, Location.Y, Size.Width, Size.Height)
        GameGraphics.FillRectangle(New SolidBrush(GameField.BackColor), RectSquare)
    End Sub 'Hide

End Class 'Square
```

`4010ch01.qxd 8/20/04 1:29 PM 第 33 页`

*.Nettrix：GDI+与碰撞检测*

**注意**

*在前面展示的`Hide`方法中，你可以看到`BackColor`属性的一个不寻常的用法：你直接从类定义中使用该属性，而不是通过此类中先前创建的对象。在这种情况下，你正在使用.NET 的一个新特性：共享属性和方法。将方法或属性定义为`Public Shared`，使其可以直接通过类名在程序的任何部分使用，而无需显式创建对象。重要的一点是，该属性或方法由从该类创建的所有对象实例共享。例如，你可以有一个`Shared`计数器属性，每个对象在创建时递增它，在销毁时递减它，任何对象都可以随时读取此计数器，以查看在任何给定时间有多少可用对象。*

`4010ch01.qxd 8/20/04 1:29 PM 第 34 页`

## 第 1 章



### 测试 `Square` 类

现在你可以测试程序了。为此，你需要创建一个驱动程序来调用该类（一个包含按钮和 `pictureBox` 的窗口即可），并为 `GameField` 类创建一个桩模块，因为你的 `Square` 类使用了该类的 `BackColor` 属性。

桩模块非常简单，只需创建一个新文件，包含下一个示例中所示的代码行：

```
Public Class GameField

public class GameField {

Public Shared Color BackColor As Color;

End Class}
```

在最终版本中，驱动程序将被主程序取代，因此你可以将其实现为游戏用户界面窗体上的代码。在这种情况下，你可以创建一个包含图片（`PicBackground`）和按钮（`CmdStart`）的简单窗体，并编写代码来创建对象、设置 `Square` 类的属性，然后调用 `Draw` 方法。

```
Private Sub CmdStart_Click(Eender As Object, E As System.EventArgs)
    Dim Square As New Square()
    Square.Location = New Point(40, 20)
    Square.Size = New Size(10, 10)
    Square.ForeColor = Color.Blue
    Square.BackColor = Color.Green
    ' 设置 GameField 类的背景属性。
    GameField.BackColor = PicBackground.BackColor
    ' 绘制方块。
    Square.Draw(PicBackground.Handle)
End Sub 'CmdStart_Click
```

运行代码，你就能看到劳动的成果：屏幕上绘制出一个漂亮的渐变彩色方块，如图 1-23 所示。

![Image 18](img/index-57_1.jpg)

*.Nettrix：GDI+ 与碰撞检测*

*图 1-23. 使用 GDI+ 的初步成果*

由于在游戏中方块不会改变颜色或大小，你可以在创建对象时分配这些值，并在 `Square` 类中创建一个新的构造函数来实现这一点，如下一个代码示例所示：

```
Public Sub New(ByVal InitialSize As Size, ByVal InitialBackColor As Color, _
    ByVal InitialForeColor As Color)
    Size = InitialSize
    BackColor = InitialBackColor
    ForeColor = InitialForeColor
End Sub 'New
```

因此，你的“开始”按钮的代码如下所示：

```
Private Sub CmdStart_Click(Sender As Object, E As System.EventArgs)
    ' 清理游戏区域。
    Dim MySquare As New Square(New Size(10, 10), Color.Blue, Color.Green)
    ' 设置方块的位置。
    MySquare.Location = New Point(40, 20)
    ' 设置 GameField 的背景属性。
    GameField.BackColor = PicBackground.BackColor
    ' 绘制方块。
    Square.Draw(PicBackground)
End Sub 'CmdStart_Click
```

## 第 1 章

现在一切运行正常，接下来通过查看 `Block` 类继续编码。

### 第二版草稿：编写 `Block` 类

你可以将游戏项目类图中定义的 `Block` 类映射到最终的类接口，包括属性的数据类型和方法的参数。建议的类接口如下一个代码清单所示：

```
Public Class Block
    ' 组成一个方块的四个小方块
    Public Square1 As Square
    Public Square2 As Square
    Public Square3 As Square
    Public Square4 As Square
    Private SquareSize As Integer = GameField.SquareSize
    Public Sub New(Location As Point, NewBlockType As BlockTypes)
    End Sub 'New
    Public Function Down() As Boolean
    End Function 'Down
    Public Function Right() As Boolean
    End Function 'Right
    Public Function Left() As Boolean
    End Function 'Left
    Public Sub Rotate()
    End Sub 'Rotate
    Public Sub Show(WinHandle As System.IntPtr)
    End Sub 'Show
    Public Sub Hide(WinHandle As System.IntPtr)
    End Sub 'Hide
End Class 'Block
```

*.Nettrix：GDI+ 与碰撞检测*

在游戏方案中，我们提到方块将由四个小方块组成（以所有可能的排列方式）。你可以从思考可能的组合开始编码，并为每种组合命名，如图 1-24 所示。

*图 1-24. 组成每个方块的小方块排列方式*

由于每个方块都有特定的小方块组合，你可以为类考虑三个新元素：一个 `BlockType` 属性、一个用于方块类型的枚举，以及一个构造函数，用于在所需位置创建小方块并设置每个小方块的颜色。为了给玩家提供视觉提示，每种方块类型的颜色必须固定，因此最好创建数组来保存每种类型的 `forecolor` 和 `backcolor`。类的额外定义如下一个代码清单所示：

```
Public Enum BlockTypes
    Undefined = 0
    Square = 1
    Line = 2
    J = 3
    L = 4
    T = 5
    Z = 6
    S = 7
End Enum 'BlockTypes

Private ActualBlockType As BlockTypes
public BlockTypes BlockType;

' 每种方块类型的颜色
Private BackColors As Color() = {Color.Empty, Color.Red, Color.Blue, Color.Red, _
    Color.Yellow, Color.Green, Color.White, Color.Black}
Private ForeColors As Color() = {Color.Empty, Color.Purple, Color.LightBlue, _
    Color.Yellow, Color.Red, Color.LightGreen, Color.Black, Color.White}
```

## 第 1 章



### 构造函数

构造函数将接收两个参数：方块类型和方块将要创建的位置。由于你需要随机生成方块类型，因此当你想随机创建方块时，可以为方块类型传递一个 `Undefined` 值。

你可能会疑惑，为什么一开始要允许方块类型使用 `Undefined` 以外的值，毕竟在游戏过程中方块都是随机生成的。原因在于，这能让测试变得极其简单——你可以在构建游戏时测试特定的方块类型，从而更精细地控制游戏的增量测试。实现此功能的代码如下所示：

```
Public Sub New(Location As Point, NewBlockType As BlockTypes)

    ' 创建新方块，必要时选择新类型。
    If NewBlockType = BlockTypes.Undefined Then
        BlockType = CType(random.Next(7), BlockTypes) + 1
    Else
        BlockType = NewBlockType
    End If

    ' 创建方块的每个小方格。
    ' 根据方块类型设置小方格颜色。
    Square1 = New Square(New Size(SquareSize, SquareSize), _
        BackColors(CInt(BlockType)), ForeColors(CInt(BlockType)))
    Square2 = New Square(New Size(SquareSize, SquareSize), _
        BackColors(CInt(BlockType)), ForeColors(CInt(BlockType)))
    Square3 = New Square(New Size(SquareSize, SquareSize), _
        BackColors(CInt(BlockType)), ForeColors(CInt(BlockType)))
    Square4 = New Square(New Size(SquareSize, SquareSize), _
        BackColors(CInt(BlockType)), ForeColors(CInt(BlockType)))

    ' 根据方块类型设置小方格位置。
    Select Case BlockType
        Case BlockTypes.Square
            ' 创建一个正方形方块
            .
        Case BlockTypes.Line
            ' 创建一个直线方块
            .
        Case BlockTypes.J
            ' 创建一个 J 形方块
            .
        Case BlockTypes.L
            ' 创建一个 L 形方块
            .
        Case BlockTypes.T
            ' 创建一个 T 形方块
            .
        Case BlockTypes.Z
            ' 创建一个 Z 形方块
            .
        Case BlockTypes.S
            ' 创建一个 S 形方块
            .
    End Select

End Sub 'New
```

在此示例中，每个 `Case` 语句内的代码必须根据图 1-24，基于每种方块类型来设置小方格的位置。例如，分析图 1-25 中描绘的 `Square` 方块类型。

*图 1-25. 正方形方块类型的小方格*

创建 `Square` 方块类型的代码如下所示：

```
Case BlockTypes.Square
    Square1.Location = New Point(Location.X, Location.Y)
    Square2.Location = New Point(Location.X + SquareSize, Location.Y)
    Square3.Location = New Point(Location.X, Location.Y + SquareSize)
    Square4.Location = New Point(Location.X + SquareSize, Location.Y + SquareSize)
```

至于 `Line` 方块类型，组成它的小方格如图 1-26 所示。

*图 1-26. 直线方块类型的小方格*

`Line` 方块类型的代码如下：

```
Case BlockTypes.Line
    Square1.Location = New Point(Location.X, Location.Y)
    Square2.Location = New Point(Location.X, Location.Y + SquareSize)
    Square3.Location = New Point(Location.X, Location.Y + 2 * SquareSize)
    Square4.Location = New Point(Location.X, Location.Y + 3 * SquareSize)
```

其他方块的代码遵循相同的思路。有关构造函数的完整代码，请查看可下载的源代码。

一旦方块创建完成，你就可以开始编写对它们进行移动操作的代码，如下一节所述。

### Down、Right 和 Left 方法

按照类图顺序，接下来的方法是 `Down`、`Right` 和 `Left`。这些方法相当简单，因为你只需要在指定方向上更新方块的位置，而无需考虑方块类型。`Down` 过程的基本代码可以简单如下：

```
Public Function Down() As Boolean

    ' 隐藏方块（在先前位置）
    Hide(GameField.WinHandle)

    ' 更新方块位置
    Square1.Location = New Point(Square1.Location.X, Square1.Location.Y + _
        SquareSize)
    Square2.Location = New Point(Square2.Location.X, Square2.Location.Y + _
        SquareSize)
    Square3.Location = New Point(Square3.Location.X, Square3.Location.Y + _
        SquareSize)
    Square4.Location = New Point(Square4.Location.X, Square4.Location.Y + _
        SquareSize)

    ' 在新位置绘制方块
    Show(GameField.WinHandle)

    Return True

End Function 'Down
```

由于每次调用这些方法时都需要隐藏并重绘方块，你可以通过在 `GameField` 类上创建一个新的 `Shared` 属性 `WinHandle`（已在上述代码中使用）来减少调用开销。此句柄是 `PicBackground` 句柄的副本，在窗体上用作游戏场地。通过这种方法，你可以在构造函数中设置此属性，并在每次绘图操作中使用它，而无需在每次调用时将句柄作为参数传递给绘图方法。

`Right` 和 `Left` 方法将与此类似，不同之处在于这次改变的是方块的横向位置——递增以向右移动方块，递减以向左移动方块。你使用 `SquareSize` 属性的默认值（在类定义中赋值为 10）来移动方块。这意味着方块将始终向下、向左或向右移动一个方格，因此你无需担心方格的排列对齐问题。

此过程中还需要包含一个细节：碰撞检测测试。如果路径上有任何小方格（或屏幕边界），方块就不能向下、向左或向右移动。由于方块本身无法知道是否有其他方块挡路，它必须询问 `GameField` 类是否可以朝这个方向移动。这在游戏项目中已经考虑到了：`GameField` 类的 `IsEmpty` 方法将检查游戏场地中的指定方格是否为空。

在 `Down` 方法中，你必须检查是否有任何方块挡路，如果方块碰到障碍物，则阻止其下落。当方块停止下落时，你必须通知 `GameField` 类，以便它更新其内部控制，确保 `IsEmpty` 方法能正常工作。你可以通过创建一个名为 `StopSquare` 的新方法来实现这一点，该方法将通知 `GameField` 某个特定方格现在不为空，并将该方格对象及其坐标作为参数传递。之后，`GameField` 类会将每个小方格彼此分开处理（不再作为方块整体），因为当一行被消除时，方块中的某些小方格可能被消除，而其他小方格则保留。

由于 `IsEmpty` 和 `StopSquare` 方法基于 `Squares` 数组 `ArrGameField`（如你的游戏项目中所定义），因此合乎逻辑的做法是让这些方法接收要使用的数组坐标。你可以通过简单地将每个小方格的 X 和 Y 位置除以方格大小，将屏幕坐标转换为数组位置。

`Down` 过程的最终代码如下所示：

```
Public Function Down() As Boolean

    ' 如果当前方块下方没有方块，则向下移动
    If GameField.IsEmpty(Square1.Location.X / SquareSize, _
        Square1.Location.Y / SquareSize + 1) AndAlso _
        GameField.IsEmpty(Square2.Location.X / SquareSize, _
        Square2.Location.Y / SquareSize + 1) AndAlso _
        GameField.IsEmpty(Square3.Location.X / SquareSize, _
        Square3.Location.Y / SquareSize + 1) AndAlso _
        GameField.IsEmpty(Square4.Location.X / SquareSize, _
        Square4.Location.Y / SquareSize + 1) Then

        ' 隐藏方块（在先前位置）
        Hide(GameField.WinHandle)

        ' 更新方块位置
        Square1.Location = New Point(Square1.Location.X, _
            Square1.Location.Y + SquareSize)
        Square2.Location = New Point(Square2.Location.X, _
            Square2.Location.Y + SquareSize)
        Square3.Location = New Point(Square3.Location.X, _
            Square3.Location.Y + SquareSize)
        Square4.Location = New Point(Square4.Location.X, _
            Square4.Location.Y + SquareSize)

        ' 在新位置绘制方块
        Show(GameField.WinHandle)

    End If

End Function 'Down
```



## 第 1 章

`Show(GameField.WinHandle)`

`Return True`

`Else`

`' 如果当前方块下方有方块，则不向下移动`

`' -> 将其放入控制游戏的数组并返回 FALSE`

`GameField.StopSquare(Square1, Square1.Location.X / SquareSize, _`

`Square1.Location.Y / SquareSize)`

`GameField.StopSquare(Square2, Square2.Location.X / SquareSize, _`

`Square2.Location.Y / SquareSize)`

`GameField.StopSquare(Square3, Square3.Location.X / SquareSize, _`

`Square3.Location.Y / SquareSize)`

`GameField.StopSquare(Square4, Square4.Location.X / SquareSize, _`

`Square4.Location.Y / SquareSize)`

`Return False`

`End If`

`End Function 'Down`

在此代码示例中，你再次使用了 `GameField` 类及其共享方法（未创建对象）。静态/共享属性和方法的概念已在本章前面部分解释过。

`Right` 和 `Left` 方法与该方法非常相似，细微差别在于，如果方块无法向右或向左移动，你不会将其停止。接下来展示 `Right` 方法的代码。`Left` 方法基于相同的基本结构构建。

```
Public Function Right() As Boolean

' 如果当前方块右侧没有方块，则向右移动
If GameField.IsEmpty(Square1.Location.X / SquareSize + 1, _
Square1.Location.Y / SquareSize) AndAlso _
GameField.IsEmpty(Square2.Location.X / SquareSize + 1, _
Square2.Location.Y / SquareSize) AndAlso _
GameField.IsEmpty(Square3.Location.X / SquareSize + 1, _
Square3.Location.Y / SquareSize) AndAlso _
GameField.IsEmpty(Square4.Location.X / SquareSize + 1, _
Square4.Location.Y / SquareSize) Then

' 隐藏方块（在先前位置）
Hide(GameField.WinHandle)

' 更新方块位置
Square1.Location = New Point(Square1.Location.X + SquareSize, _
Square1.Location.Y)
Square2.Location = New Point(Square2.Location.X + SquareSize, _
Square2.Location.Y)
Square3.Location = New Point(Square3.Location.X + SquareSize, _
Square3.Location.Y)
Square4.Location = New Point(Square4.Location.X + SquareSize, _
Square4.Location.Y)

' 在新位置绘制方块
Show(GameField.WinHandle)
Return True

Else
' 如果当前方块右侧有方块，
' 则不向右移动并返回 FALSE
Return False
End If

End Function 'Right
```

`Block` 类的下一个方法 `Rotate` 稍微复杂一些，因此我们将在下一节中对其进行更详细的介绍。

### Rotate 方法

尽管在前面讨论的方法中，你只需要更改方块所有方格的单个坐标（增加 Y 坐标向下移动，修改 X 坐标向右或向左移动），但在这种情况下，你需要逐个更改方格的位置，以实现旋转效果。旋转运动必须基于方块类型和方块的当前方向。

为了跟踪应用于方块的当前旋转状态，你需要一个新的属性。为可能的旋转状态创建一个新的枚举将使你的代码更具可读性。

```
Public Enum RotationDirections
North = 1
East = 2
South = 3
West = 4
End Enum 'RotationDirections
```

```
public enum RotationDirections {
```

`Private ActualStatusRotation As RotationDirections = RotationDirections.North`

为了使方法更简单，并避免计算两次旋转（一次测试空方格，一次旋转方块），你存储当前位置，旋转方块，然后测试新方块位置的方格是否为空。如果是，则只需在新位置绘制方块。如果不是，则恢复先前位置。

该方法的基本结构（不含每种方块类型的旋转代码）如下所示：

```
Public Sub Rotate()

' 存储当前方块位置
Dim OldPosition1 As Point = Square1.Location
Dim OldPosition2 As Point = Square2.Location
Dim OldPosition3 As Point = Square3.Location
Dim OldPosition4 As Point = Square4.Location
Dim OldStatusRotation As RotationDirections = StatusRotation

Hide(GameField.WinHandle)

' 旋转方块
Select Case BlockType
Case BlockTypes.Square
' 此处将放置旋转此方块类型的代码。
Case BlockTypes.Line
' 此处将放置旋转此方块类型的代码。
Case BlockTypes.J
' 此处将放置旋转此方块类型的代码。
Case BlockTypes.L
' 此处将放置旋转此方块类型的代码。
Case BlockTypes.T
' 此处将放置旋转此方块类型的代码。
Case BlockTypes.Z
' 此处将放置旋转此方块类型的代码。
Case BlockTypes.S
' 此处将放置旋转此方块类型的代码。
End Select

' 旋转方格后，测试它们是否与其他方格重叠。
' 如果重叠，则返回原始位置
If Not (GameField.IsEmpty(Square1.Location.X / SquareSize, _
Square1.Location.Y / SquareSize) AndAlso _
GameField.IsEmpty(Square2.Location.X / SquareSize, _
Square2.Location.Y / SquareSize) AndAlso _
GameField.IsEmpty(Square3.Location.X / SquareSize, _
Square3.Location.Y / SquareSize) AndAlso _
GameField.IsEmpty(Square4.Location.X / SquareSize, _
Square4.Location.Y / SquareSize)) Then
StatusRotation = OldStatusRotation
Square1.Location = OldPosition1
Square2.Location = OldPosition2
Square3.Location = OldPosition3
Square4.Location = OldPosition4
End If

Show(GameField.WinHandle)

End Sub 'Rotate
```

根据每种方块类型及其当前状态，你可以计算旋转。旋转将分为三种类型：

- **正方形方块：** 这些方块不做任何操作。正方形方块不需要旋转，因为旋转后它们看起来是一样的。
- **直线、S 和 Z 方块：** 这些方块只有两个可能的旋转方向：北和东。
- **T、J 和 L 方块：** 这些方块有四个不同的位置：北、东、南和西。

在任何情况下，你必须选择一个特定的方格保持固定，而其他方格围绕它旋转。在接下来的示例中，你将看到 `Rotate` 方法中每个 `Case` 语句必须包含的内容，从 `Line` 方块类型的旋转开始，如图 1-27 所示。

实现 `Line` 方块旋转的代码如下所示：

```
Select Case StatusRotation
Case RotationDirections.North
StatusRotation = RotationDirections.East
Square1.Location = New Point(Square2.Location.X - SquareSize, _
Square2.Location.Y)
Square3.Location = New Point(Square2.Location.X + SquareSize, _
Square2.Location.Y)
Square4.Location = New Point(Square2.Location.X + 2 * SquareSize, _
Square2.Location.Y)

Case RotationDirections.East
StatusRotation = RotationDirections.North
Square1.Location = New Point(Square2.Location.X, _
Square2.Location.Y - SquareSize)
Square3.Location = New Point(Square2.Location.X, _
Square2.Location.Y + SquareSize)
Square4.Location = New Point(Square2.Location.X, _
Square2.Location.Y + 2 * SquareSize)
End Select
```

请注意，新的方格位置都基于方块中第二个方格的位置；你只需增加或减少方格大小，即可上下移动方格（Y 坐标）或左右移动方格（X 坐标）。在每种情况下，你都要设置新的旋转状态。



