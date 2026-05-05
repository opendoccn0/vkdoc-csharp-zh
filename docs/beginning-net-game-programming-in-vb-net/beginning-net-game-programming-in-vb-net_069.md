# 第 4 章

`TilePosition.X = ActualTileSet.XOrigin + (CInt(Frame) Mod ActualTileSet.NumberFrameColumns) * ActualTileSet.ExtentX * 2`

`TilePosition.Y = ActualTileSet.YOrigin + (CInt(Frame) \ ActualTileSet.NumberFrameColumns) * ActualTileSet.ExtentY * 2`

`End Sub 'UpdateSprite`

另请注意，你开始为精灵维护越来越多的状态信息。现在必须跟踪当前帧以及自上一帧触发以来经过的时间。（你分别使用变量 `Frame` 和 `FrameTrigger` 来记录。）

编译并运行程序，你应该会看到一个缓慢旋转的甜甜圈，如图 4-5 所示。尝试为 `FrameRate` 设置不同的值，观察其行为表现。

*图 4-5. 旋转的甜甜圈*

## 移动与旋转

一般来说，移动精灵只需在调用 `Sprite.Draw()` 之前改变位置向量即可。出于后续章节将说明的原因，最好为精灵创建 X 和 Y 方向的速度。然而，如果不加控制，精灵很快就会飞出窗口边界，一去不复返！

4010ch04.qxd 8/20/04 2:27 PM 第 217 页

## 太空甜甜圈：再探精灵

现在，让我们花点时间追踪精灵相对于所在窗口的当前位置，并在精灵接近外部边界时实现“反弹”效果。这个反弹效果只需将精灵速度的 x 和 y 值取反即可实现。因此，你现在只需在精灵的 `Update()` 方法末尾添加一些额外的计算。

```
'更新精灵位置
SpritePosition.X += SpriteVelocity.X * DeltaTime
SpritePosition.Y += SpriteVelocity.Y * DeltaTime

'如果精灵试图移出窗口，则反弹
If SpritePosition.X > Me.Width Or SpritePosition.X < 0 Then
    SpriteVelocity.X *= -1
End If

If spritePosition.Y > Me.Height Or spritePosition.Y < 0 Then
    SpriteVelocity.Y *= -1
End If
```

现在一切正常。嗯，几乎正常。你会注意到精灵在底部和右侧会完全漂移出屏幕。这是因为精灵的中心仍然在精灵的原点计算，而不是精灵的视觉中心，因此必须调整最大高度和宽度的检查，以考虑精灵的尺寸。

```
'如果精灵试图移出窗口，则反弹
If SpritePosition.X > Me.Width - ActualTileSet.ExtentX * 2 Or _
    SpritePosition.X < 0 Then
    SpriteVelocity.X *= -1
End If

If spritePosition.Y > Me.Height - ActualTileSet.ExtentY * 2 Or _
    spritePosition.Y < 0 Then
    SpriteVelocity.Y *= -1
End If
```

现在屏幕上有了一个弹跳效果极佳的精灵，接下来需要关注精灵的旋转。`Sprite` 类有一个名为 `Transform` 的特殊属性，它包含一个特殊的变换矩阵。目前，我们不会深入探讨矩阵数学的细节，尽管它们对于 3D 计算机图形学至关重要。需要记住的重点是：变换操作以精灵的中心为基准。另一点需要牢记的是：矩阵变换操作对顺序极其敏感。（这里有一个在你未来的图形编程生涯中值得记住的好经验法则：矩阵平移总是最后执行。）在本例中，你需要先旋转精灵，然后将中心移动到精灵的位置。

![Image 83](img/index-239_1.jpg)

4010ch04.qxd 8/20/04 2:27 PM 第 218 页

## 第 4 章

因此，在你的渲染部分添加以下几行粗体代码：

```
Dim Sprite As New Sprite(Device)
Try
    Sprite.Begin(SpriteFlags.AlphaBlend)
    '设置精灵的旋转中心
    SpriteCenter.X = SpritePosition.X + ActualTileSet.ExtentX
    SpriteCenter.Y = SpritePosition.Y + ActualTileSet.ExtentY
    '旋转并平移
    Sprite.Transform = Matrix.Multiply(Matrix.RotationZ(Angle), _
        Matrix.Translation(SpriteCenter))
    Sprite.Draw(ActualTileSet.Texture, TilePosition, SpriteCenter, _
        SpritePosition, Color.White)
    Sprite.End()
Finally
    Sprite.Dispose()
End Try
```

现在，如图 4-6 所示，你拥有了一个旋转的精灵！如果想更清楚地观察旋转的精灵，可以通过将 `SpriteFlags.AlphaBlend` 改为 `SpriteFlags.None` 来关闭纹理的 Alpha 混合。这样你就能看到精灵实际区域的旋转。如果运行遇到问题，只需将 `Step4.cs` 设置为主窗体，它就能正常运行。

*图 4-6. Alpha 混合已关闭*

4010ch04.qxd 8/20/04 2:27 PM 第 219 页

## 太空甜甜圈：再探精灵

关于精灵的入门知识，这些基本就足够了。最好的学习方法就是动手实验！

## 输入与声音

没有输入命令能力的游戏算不上真正的游戏。大多数游戏如果没有声音也会相当乏味（除非老板恰好经过）。微软提供了另外两项技术来支持这些游戏的基本构建模块：DirectInput 和 DirectSound。这两项技术旨在简化对键盘、游戏控制器、摇杆、鼠标和声卡等硬件设备的底层访问。

### DirectInput

总的来说，DirectInput 易于使用。在编写太空甜甜圈游戏的下一步中，你将创建一个处理键盘输入的机制。鼠标和摇杆的处理将留到后面的章节。

首先，你需要手动将对 `Microsoft.DirectX.DirectInput` 的引用添加到引用的 DLL 中（如果你使用的是 SimpleSprite 项目，它应该已经包含在内）。然后，你需要添加一个 `Imports` 子句，以便能够访问 DirectInput 类。

```
Imports Microsoft.DirectX.DirectInput
```

在进行其他操作之前，先编译项目。你会注意到一个错误：“‘Device’ is an ambiguous reference”。这是因为 Direct3D 和 DirectInput 都有设备（Device）的概念。为了避免这个问题，你需要为每个命名空间创建一个别名，并在类名前面加上别名以消除歧义。你需要像这样为 Direct3D 和 DirectInput 命名空间都进行此操作：

```
Imports Microsoft.DirectX.DirectInput
Imports Microsoft.DirectX.Direct3D
Imports DI = Microsoft.DirectX.DirectInput
Imports D3D = Microsoft.DirectX.Direct3D
```

注意，你列出了两次命名空间。这是因为你正在设置系统，以便在发生冲突时使用别名。现在，你可以为你的 Direct3D 设备使用带别名的类名。

```
Private Device As D3D.Device
```

4010ch04.qxd 8/20/04 2:27 PM 第 220 页



## 第 4 章

或者，你可以跳过创建别名，直接使用完全限定名称，如下所示：

`Private Device As Microsoft.DirectX.Direct3D.Device`

不过，你会发现使用别名是一种便捷的机制，而且显然能省去大量输入工作！

现在你已经设置好别名，就可以声明一个用于处理键盘输入的 DirectInput 设备了。

`Private Kbd As DI.Device`

使用 DirectInput 设备的最后一步是创建设备并开始接收键盘输入。只需创建一个新设备，设置设备的协作级别，然后通知 DirectInput 获取该设备即可。

```
'设置 DirectInput 键盘设备...
Kbd = New DI.Device(DI.SystemGuid.Keyboard)
Kbd.SetCooperativeLevel(Me, DI.CooperativeLevelFlags.Background Or _
    DI.CooperativeLevelFlags.NonExclusive)
Kbd.Acquire()
```

在设置协作级别时，你应该让你的设备成为“好公民”，不要在游戏运行期间不必要地锁定其他应用程序。想象一下，如果你的游戏忽略了用于切换应用程序的 `Alt-Tab` 命令，会发生什么情况。如果游戏卡死，玩家可能无法终止程序。当然，在其他时候，你可能希望在游戏进行时忽略某些特殊键。协作级别标志有一个很好的特性：你可以添加 `NoWindowsKey` 标志，以防止应用程序在按下 Windows 键时意外退出游戏。

现在你已经设置好键盘设备，剩下的就是处理用户输入了。关于 DirectInput，需要注意的一点是，它可以同时处理多个按键（确切地说是五个），并且比 Windows 窗体中的 `OnKeyPressed` 事件提供更流畅的性能。处理输入的最简单方法是设置一个简单的 `foreach` 循环，遍历 DirectInput 设备中所有按下的键，然后处理每个结果。以下方法为演示程序添加了三个按键操作。左/右箭头键将使精灵旋转固定角度。（在此示例中，你将 `SpinRate` 设置为 `0.2`，但你可以尝试不同的值。只需记住角度值以弧度为单位，而非度数。如果你忘记了度数与弧度之间的区别，请参阅侧边栏“什么是弧度？”）最后，你添加了对 `Esc` 键的支持，该键将释放你对键盘设备的控制并结束应用程序。

*太空甜甜圈：精灵再探*

```
Protected Sub ProcessInputState()
    Dim K As DI.Key
    For Each K In Kbd.GetPressedKeys()
        If K = DI.Key.Left Then
            '逆时针旋转
            Angle -= SpinRate
        End If
        If K = DI.Key.Right Then
            '顺时针旋转
            Angle += SpinRate
        End If
        If K = DI.Key.Escape Then
            Kbd.Unacquire()  '释放键盘设备
            Kbd.Dispose()
            Application.Exit()
        End If
    Next K
End Sub 'ProcessInputState
```

对 `ProcessInputState()` 的调用应在渲染循环（`OnPaint`）中的某个时刻进行。一般来说，它通常放在循环的开头，但没有什么能阻止你在循环内部多次调用 `ProcessInputState()`（只要是在 Direct3D 的 `BeginScene()` 和 `EndScene()` 对之外调用即可！）。

**什么是弧度？**

弧度是进行三角函数运算时的基本计算单位。DirectX 也不例外。弧度只是一种角度测量单位，基于将半径长度缠绕在圆上时得到的路径（弧长）。事实证明，你可以沿着一个圆放置半径长度的次数大约是 6.28 次（或者更技术性地说，是 `2 * π`）。

如果你将一个圆分成 8 个相等的扇形，你会得到一个*单位圆*，如果你在几何课上没有打瞌睡，你就会知道它对于 `sin()` 和 `cos()` 函数的各种快速计算非常有用。

为什么在 DirectX 中进行三角函数运算时要使用弧度而不是度数？嗯，简单的答案是你不一定非得这样。如果你非常喜欢使用度数作为测量单位，DirectX 提供了一个特殊的类 `Microsoft.DirectX.Direct3D.Geometry`，它提供了各种便捷的实用工具。更具体地说，它包含了 `DegreesToRadians()` 和 `RadiansToDegrees()` 函数。然而，如果你试图寻找使用度数作为测量单位的 3D 图形文章，你会感到迷失。还是适应这个新现实吧。记住，弧度是我们的朋友。



### *DirectSound*

直言不讳地说：没有声音的游戏糟糕透顶。

当然，有些游戏没有声音也能正常运行，但大多数现代 3D 游戏都将声音作为玩家的情感线索。无论是随着动作强度变化音乐节奏，在虚拟 3D 空间中使用声音让玩家感知威胁的空间方位，还是运用环境音效增强游戏的真实感，毫无疑问，声音在现代游戏中扮演着至关重要的角色。

当然，由于这是一本入门书籍，我们不会深入探讨创建复杂音频线索或特殊 3D 音效所需的所有繁琐细节。但你会获得探索如何创建和管理声音的机会。学完本节后，你将能够应对编写适合发行的游戏时遇到的 90% 的声音挑战！

掌握 *DirectSound* 始于与 *Direct3D* 和 *DirectInput* 相同的概念：设备。*DirectSound* 中的设备代表计算机中的音频系统。它可以是计算机内置的简单声音处理器，也可以是高端声卡。然而，*DirectSound* 的真正魔力在于缓冲区。

*DirectSound* 缓冲区代表应用程序中的特定声音：哔哔声、喇叭声、碰撞声、爆炸声。每种声音都将潜伏在一个缓冲区中。*DirectSound* 实际上有两种缓冲区：`Buffer` 和 `SecondaryBuffer`。在本例中，你将坚持使用 `SecondaryBuffer`。

创建 `SecondaryBuffer` 只需要两个参数。第一个参数是实际的音频文件，必须是 WAV 格式。第二个参数就是 *DirectSound* 设备。

不过，就像你的 *DirectInput* 设备一样，在创建缓冲区之前，你必须先在设备上调用 `SetCooperativeLevel`。

让我们看看实现这一切魔法的代码。你将让精灵在碰到窗口边缘时发出“弹跳”声。首先，声明一个声音设备和缓冲区。

```
Private Snd As DS.Device
Private Bounce As DS.SecondaryBuffer
```

然后，在 `InitializeGraphics()` 方法中创建设备和缓冲区（是的，我们知道这与图形无关，但这里放这段逻辑很方便）。

```
'设置 DirectSound 设备和缓冲区
Snd = New DS.Device
Snd.SetCooperativeLevel(Me, DS.CooperativeLevel.Normal)
Bounce = New DS.SecondaryBuffer(MediaUtilities.FindFile("Bounce.Wav"), Snd)
```

这相当简单。现在你只需要在碰到窗口边缘时触发弹跳声音。这将在 `UpdateSprite()` 方法中完成。

新代码以粗体显示。

```
'如果精灵试图超出窗口范围，则反弹精灵
If SpritePosition.X > Me.Width - ActualTileSet.ExtentX * 2 Or _
   SpritePosition.X < 0 Then
    SpriteVelocity.X *= -1
    Bounce.Play(0, DS.BufferPlayFlags.Default)
End If

If SpritePosition.Y > Me.Height - ActualTileSet.ExtentY * 2 Or _
   SpritePosition.Y < 0 Then
    SpriteVelocity.Y *= -1
    Bounce.Play(0, DS.BufferPlayFlags.Default)
End If
```

现在编译并运行程序。如果遇到问题，请将 `Step6.cs` 文件设为主窗体，一切就会正常。你现在应该有一个漂亮的精灵在窗口中弹跳，并在碰到边缘时发出声音。

### 太空甜甜圈

既然你已经掌握了精灵编程的基础知识，是时候将它们整合到一个游戏中了。正如我们之前提到的，本章的游戏是类似《*Asteroids*》的《*Space Donuts*》。这个游戏可以在 *DirectX SDK* 版本 5 到 7 中找到。它最初是用 C++ 编写的，并使用了较旧的 *DirectDraw* API。

这个版本实际上使用了与原始《*Space Donuts*》相同的声音，但实现方式完全不同。除了使用 VB 编写外，它还采用了更面向对象的设计，并使用了 *Direct3D* 的 `Sprite` 类。

#### 游戏提案

有人可能会认为《*Asteroids*》这类游戏不需要正式的提案，但即使对于像《*Space Donuts*》这样简单的游戏，最好还是将游戏提案书面记录下来。

让我们看看游戏细节：

- 游戏的目标是使用你的飞船射击屏幕上的移动目标，从而获得尽可能高的分数。
- 游戏将以全屏模式运行，分辨率为 800×600。



## 第 4 章

-   初始的甜甜圈目标被击中后会分裂成三个金字塔目标，每个金字塔目标会分裂成三个立方体目标，而每个立方体目标则会分裂成两个球体目标。
-   击中目标可获得分数，发射子弹会扣除一分。分数显示在屏幕底部。
-   当所有目标被清除后，新的一局会开始，并出现更多初始目标。
-   如果飞船被某个目标击中，飞船会爆炸，玩家将损失一条命。当玩家损失三条命后，游戏结束。
-   飞船、目标和子弹都会在屏幕边缘反弹。
-   飞船有五个基本控制：推进（前进）、左转、右转、刹车（停止所有运动）和开火。

这款游戏没有本书中其他游戏那么具有挑战性，但它是学习如何将不同的 DirectX 技术整合到单个游戏中的绝佳途径。在本章末尾，我们会提及一些你可以用来改进游戏的不同方法。

## 游戏项目

这个游戏项目其实相当简单。你将复用本章前面已经介绍过的几个类，具体来说是 `HighResolutionTimer`、`MediaUtilities` 和 `TileSet` 类。你需要扩展精灵的功能以融入更多状态信息，并且需要构建一个精灵管理器来处理精灵的更新和碰撞检测的管理。

构建游戏时最大的挑战之一是找到一种有效的方法来解耦各个类。由于有太多东西在相互交互，在编写游戏时，构建一个完全解耦的系统并不总是那么容易。但这并不意味着努力不值得。无论是游戏还是其他系统，易于扩展和维护的优秀系统都表现出两个关键特征：高内聚和低耦合。

当我们谈到高内聚时，指的是一个类具有明确定义的职责；实际上，它遵循“做好一件事，并且把它做好”的原则。高内聚的类易于理解，而易于理解的类使得以后更容易复用它们。高内聚的一个反例是 Visual Studio 中 DirectX 应用程序向导生成的 `DXUtil` 类（截至 DirectX 9 Summer 2003 Update）。虽然该类主要包含计时函数，但它也整合了用于查找文件和设置目录分隔符的实用函数。我们在本章前面通过将功能拆分成两个高内聚的类解决了这个问题：`HighResolutionTimer` 类，其单一职责是提供计时函数；以及 `MediaUtilities` 类，它整合了文件查找功能。

低耦合指的是各个类之间相互依赖的程度。不依赖其他任何类的类被认为是非耦合的，理论上，每个类都应该以这种方式编写。然而，没有一个能运行的游戏可以完全由非耦合的类组成——迟早需要某些东西将所有部分连接起来才能让游戏运行起来。其理念是保持类之间的依赖关系数量最小化。这为面向对象系统带来了一个有趣的悖论——类继承实际上*增加*了耦合。我们稍后会进一步讨论这一点。

图 4-7 让你一窥游戏的结构。虚线表示存在继承关系的地方，实线表示简单的耦合。我们省略了一些连接线和所有对 DirectX 库的引用，但我们想让你大致了解代码中存在的依赖关系类型。

**图 4-7. Space Donuts 设计图**

## 第 4 章

你可以很快发现，这个游戏中的类比之前的游戏多得多。别担心，大多数都非常简单，有些情况下只有几行代码。我们将重点介绍三个关键类：`Main` 类（核心游戏引擎）、`SpriteManager` 类和 `BasicSprite` 类。我们也会简要展示其他一些类，但理解前面提到的三个类对于理解游戏设计至关重要。由于 `Main` 类最为复杂，我们先来看看精灵类和 `SpriteManager`。

## 管理精灵

你已经了解了精灵类的基础知识，但在游戏中，精灵只代表游戏实体的视觉方面。许多游戏模拟现实世界的物理（或“虚构世界”的物理），Space Donuts 也不例外。让我们来看看每个精灵，当被视为游戏实体时，通常必须具备或执行哪些事项：

-   知道使用哪个图块集
-   知道它指向哪个方向以及应该有多大
-   知道精灵应该显示哪一帧
-   知道它在游戏区域中的位置
-   知道它需要以多快的速度进行动画
-   知道何时出现/消失

因为你希望保持游戏简单，所以不会创建很多方法。相反，你将使用属性，这些属性允许你控制用户是否可以读取或更改精灵的值。在大多数情况下，你只需设置属性的内部值，但在少数情况下，你会在设置值之前进行一些逻辑测试或计算。要了解更多关于属性的信息，请参阅边栏“属性：不只是大富翁的专利”。

### 属性：不只是大富翁的专利

当微软创建通用中间语言（CIL）时，它希望有一种机制，看起来像是用户在访问对象的值，但允许在类的实现中执行特殊操作。

例如，假设你有一个带有公共值的类，如下所示：

```
Public Class Thing
...
Public Count As Integer
End Class
```

当 `Count` 以这种方式编写时，用户可以将其更改为他们想要的任何值。但如果你想将 `Count` 限制在 1 到 100 之间的值呢？在 Java 或 C++ 等语言中，你必须将 `count` 设为私有，然后创建专门命名的函数来获取和设置值。

```
Public Class Thing
Private ActualCount As Integer
Public Function GetCount() As Integer
Return ActualCount
End Function 'GetCount
Public Sub SetCount(NewCount As Integer)
If NewCount < 1 Or NewCount > 100 Then
Throw New Exception()
End If
ActualCount = NewCount
End Sub 'SetCount
End Class 'Thing
```

当你想要以这种方式获取或设置 `Count` 时，必须调用一个方法。

```
Dim T As New Thing
Dim CountValue As Integer = T.GetCount()
T.SetCount(55)
```

VB 通过属性简化了整个方法，属性的行为就像你直接更改值一样。属性的编写方式如下：

```
Public Class Thing
Private ActualCount As Integer
Public Property Count() As Integer
Get
Return ActualCount
End Get
Set
If Value < 1 Or Value > 100 Then
Throw New Exception()
End If
End Set
End Property
End Class
```



