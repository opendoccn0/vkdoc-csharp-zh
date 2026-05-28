# 第 2 章

现在，`GameEngine` 类框架已经完成，你需要创建一个 `Main` 过程，用于生成游戏引擎对象并调用 `Render` 方法，直到游戏结束（本例中按下 `Esc` 键时）。为此，请在解决方案中添加一个模块，并包含以下代码：

```
Class MainGame

Public Shared NetterpillarGameEngine As GameEngine

Public Overloads Shared Sub Main()

Main(System.Environment.GetCommandLineArgs())

End Sub

Overloads Public Shared Sub Main(args() As String)

' 创建游戏引擎对象。

NetterpillarGameEngine = New GameEngine()

WinGameField = New FrmGameField()

WinGameField.Show()

' 创建背景图像的副本，以便擦除精灵。

GameEngine.BackgroundImage = CType( _

WinGameField.PicGameField.Image.Clone(),Image)

While Not ObjGameEngine.GameOver

NetterpillarGameEngine.Render()

Application.DoEvents()

End While

WinGameField.Dispose()

NetterpillarGameEngine = Nothing

End Sub

End Class
```

为了完成初稿，需要捕获 `Esc` 键来结束游戏。这可以通过 `FrmGameField` 的 `KeyDown` 事件来实现。

```
Private Sub FrmGameField_KeyDown(Sender As Object, E As System.Windows.Forms.KeyEventArgs)

' 目前仅展示 Esc 键的行为。

Select Case E.KeyCode

Case Keys.Escape

MainGame.ObjGameEngine.GameOver = True

End Select

End Sub
```

现在运行程序，你会看到一个布满蘑菇的基本游戏场地，如图 2-14 所示。

![Image 37](img/index-129_1.jpg)

*图 2-14. 测试第一个基本类*

## 第二版：编写玩家角色代码

代码阶段的下一步是编写 `Netterpillar` 类的代码，并对主程序和游戏引擎的初稿进行所有必要的调整，以便玩家角色能够绘制在屏幕上，并通过键盘导航（方向）键由玩家控制。接下来的章节将展示并讨论实现此功能的代码。

### Netterpillar 类

现在你将查看 `Netterpillar` 类并开始为其编写代码。该类的主体部分如下所示。你将在后续的代码示例中查看属于它的方法。

```
Public Class Netterpillar

Inherits Sprite

Private NetterHeadN As Bitmap

Private NetterHeadS As Bitmap

Private NetterHeadE As Bitmap

Private NetterHeadW As Bitmap

Public NetterBody() As NetterBody

Public NetterBodyLength As Integer = 4

Public IsComputer As Boolean = True ' 默认为 AI 控制的 Netterpillar Public IsDead As Boolean = False

' 默认为存活的 Netterpillar。

Public Sub New(X As Integer, Y As Integer, InitialDirection As _

Sprite.CompassDirections, IsComputer As Boolean)

Public Sub EatAndMove(X As Integer, Y As Integer, _

WinHandle As System.IntPtr)

Public Sub Move(X As Integer, Y As Integer, WinHandle As System.IntPtr) Public Shadows Sub Draw(WinHandle As System.IntPtr) End Class
```

从类图推导代码接口时，如果项目不够详细，通常方法中参数很少甚至没有参数。上面展示的丰富接口（某些方法包含多个参数）是在编写每个方法的过程中逐步创建的。例如，构造函数中的参数 `IsComputerOpponent` 是在编码过程的后期添加的，因为你会发现每次调用构造函数后，都需要设置类的 `IsComputer` 属性，这明确表明你应该将此属性作为构造函数的参数。

另一个意外之处是 `NetterBody()` 数组。在绘制类图时，我们提到过 `Netterpillar` 的“身体部分”数组。但这里身体部分具体指什么？它可能是一个 `Point` 对象数组，用于存储身体位图必须绘制的位置。但这样一来，你就需要在 `Netterpillar` 类中创建复杂的逻辑来处理身体部分的绘制。相反，你应该创建一个新类 `NetterBody`，它将像 `Mushroom` 类一样简单（只是使用了不同的位图），这样你就可以使用 `Sprite` 基类的 `Location` 属性和 `Draw` 方法。

这是实现的最佳选择吗？没有正确答案。最佳选择是那些对你来说更容易创建，并且最重要的是更容易调试和更新的方案。

至于 `Netterpillar` 的图像，除了四个不同的头部位图（每个朝向一个方向）和一个身体位图外，你还需要两套不同的图像集，以便在视觉上区分玩家控制的 `Netterpillar` 和计算机控制的 `Netterpillar`。使用前缀“player”表示玩家位图，遵循图 2-15 所示的命名约定。

*图 2-15. Netterpillar 图像的命名*

牢记这些名称，你可以创建 `NetterBody` 类和 `Netterpillar` 类的构造函数。

```
Public Sub New(ByVal IsComputer As Boolean)

MyBase.New(Application.StartupPath + "\" + IMAGE_PATH + "\" _

+ IIf(IsComputer, "", "Player" + "NetterBody.Gif") End Sub
```

正如你在类属性中定义的，`Netterpillar` 身体的默认长度（`NetterBodyLength` 属性）为 4，因此 `Netterpillar` 以最小尺寸开始。由于构造函数将接收 `Netterpillar` 的初始方向，你将使用此方向将身体部分定位在头部后方（例如，如果 `Netterpillar` 朝东，身体部分将出现在头部的西侧，即 x 轴上的较小值）。以下代码示例计算了身体相对于头部的位置：

```
Public Sub New(X As Integer, Y As Integer, InitialDirection As _
    Sprite.CompassDirections, IsComputerControlled As Boolean)
    ' 从较大的长度开始，这样就不需要很快调整大小。
    NetterBody = New NetterBody(25 + 1)
    Dim IncX As Integer = 0
    Dim IncY As Integer = 0
    IsComputer = IsComputerControlled
    NetterHeadN = Load((Application.StartupPath + "\" + IMAGE_PATH + "\" + _
        IIf(IsComputer, "", "Player") + "NetterHeadN.Gif"))
    NetterHeadS = Load((Application.StartupPath + "\" + IMAGE_PATH + "\" + _
        IIf(IsComputer, "", "Player") + "NetterHeadS.Gif"))
    NetterHeadE = Load((Application.StartupPath + "\" + IMAGE_PATH + "\" + _
        IIf(IsComputer, "", "Player") + "NetterHeadE.Gif"))
    NetterHeadW = Load((Application.StartupPath + "\" + IMAGE_PATH + "\" + _
        IIf(IsComputer, "", "Player") + "NetterHeadW.Gif"))
    Dim I As Integer
    For I = 0 To NetterBodyLength - 1
        NetterBody(I) = New NetterBody(IsComputer)
    Next I
    ' 将 Netterpillar 定位在给定点上
    Direction = InitialDirection
    Location.X = X
    Location.Y = Y
    ' 定位每个身体部分
    Select Case Direction
```