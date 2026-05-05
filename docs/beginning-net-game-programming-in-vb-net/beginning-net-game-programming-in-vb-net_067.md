# 第 4 章

好消息是 Managed DirectX 提供了一个 `Sprite` 类。它可以处理你在第 3 章中需要手动完成的许多底层基础工作。不幸的是，`Sprite` 类存在几个缺点。第一个问题是它实际上并非一个真正的 `Sprite` 类，而更像是一个 `Sprite Manager` 类。在本章中，你将把 Managed DirectX 的 `Sprite` 类的功能封装到一个名为 `SpriteManager` 的实际类中。另一个缺点是 `Sprite` 类并未设置成能为你处理所有事情。尽管它处理了底层细节，但它并不真正理解图块集或动画的概念，因此你仍需做一些工作。

在你能渲染一个简单的精灵之前，你必须学会如何将你的图块集切割成有意义的组成部分。你将创建一个名为 `TileSet` 的辅助类，它可以帮助你将图块集缩小为将要进行动画处理的图像块。

`TileSet` 类极其简单，因为它唯一的目的是维护信息，这些信息为构成单个精灵动画序列的图像划定边界。它还将保存关于精灵基本尺寸以及动画序列中行数和列数的信息。

你真正需要做的就是查看 `TileSet` 的构造函数，如下所示：

```
Public Sub New(ByVal Tex As Texture, ByVal StartX As Integer, ByVal StartY As _
Integer, ByVal RowCount As Integer, ByVal ColumnCount As Integer, _
ByVal XWidth As Integer, ByVal YHeight As Integer)
    ActualXOrigin = StartX
    ActualYOrigin = StartY
    ActualXExtent = XWidth
    ActualYExtent = YHeight
    ActualFrameRows = RowCount
    ActualFrameColumns = ColumnCount
    ActualTexture = Tex
End Sub 'New
```

既然你已经创建了一个 `TileSet`，接下来必须继续执行渲染精灵的任务。

## 渲染精灵

在编写游戏时，采取“小步快跑”的方式非常重要。没有什么比编写一个长程序却发现它无法运行更令人沮丧的了（这是所有作者都曾犯过的错误）。在这种情况下，你只需要在屏幕中央渲染精灵的第一帧。

## 太空甜甜圈：再探精灵

我们将通过查看 `Sprite` 类为你做了什么，然后讨论如何将 `TileSet` 类用作辅助工具，来向你展示如何做到这一点。

就 DirectX 类而言，`Sprite` 类是最简单的之一。精灵是在 DirectX 典型的渲染循环内部绘制的。`SimpleSprite` 项目包含了初始化和打开 DirectX 设备所需的所有代码（位于 `Step1.cs` 文件中）。由于精灵需要以特殊方式渲染，你需要在渲染循环中添加一些额外的代码，这些代码位于 `OnPaint` 事件中。一个简单的框架如下所示：

```
Device.Clear(ClearFlags.Target Or ClearFlags.ZBuffer, Color.Blue, 1.0F, 0)
Device.BeginScene()

Dim Sprite As New Sprite(Device)

Try
    Sprite.Begin(SpriteFlags.AlphaBlend)
    '在此处渲染精灵
    Sprite.End()
Finally
    Sprite.Dispose()
End Try

Device.EndScene()
Device.Present()
```

到现在为止，这看起来应该非常熟悉。除了 `Try/Finally` 块之外，这与上一章中的绘制循环是相同的。

然而，所有的魔法都发生在“在此处渲染精灵”部分（这有点像写着“需要组装”的盒子）。该部分使用了 `Sprite.Draw` 方法，该方法将绘制实际的精灵。为了确保你理解 `Sprite.Draw` 的所有参数，请查看此处显示的方法签名：

```
Public Sub Draw (Texture, Rectangle, Vector3, Vector3, Color)
```

以下是每个参数的预期含义：

- **Texture：** 这是一个 Direct3D `Texture` 对象，代表整个图块集。
- **Rectangle：** 这是一个来自 `System.Drawing.Rectangle` 的矩形。它指示要用于精灵的图块集部分。
- **Center（第一个 `Vector3` 参数）：** 这表示精灵的中心。默认情况下，中心是图块集的左上角。不要使用默认值——如果你尝试旋转精灵，会得到奇怪的结果。稍后会详细介绍。
- **Position（第二个 `Vector3` 参数）：** 这标识了精灵在屏幕坐标中的位置。
- **Color：** 这设置了精灵的颜色和 alpha 通道。一般来说，你会坚持使用默认值，即 `&HFFFFFFFF`（或者更简单地说，`Color.White(255, 255, 255, 255)`）。

这使得在调用 `Draw` 方法时相对简单。如果你想绘制图块集中第一个精灵的第一帧，你只需要执行几个步骤。首先，你设置一个指向你的第一个精灵集（恰好是一个甜甜圈）的 `TileSet`（此代码假设你已经创建了对图块集的引用）。

```
ActualTileSet = New TileSet(TileSheet, 0, 0, 6, 5, 32, 32)
```

这将你的 `DonutTileSet` 设置为从图块集的 `0,0` 开始。它还指示有六行甜甜圈，每行有五个甜甜圈帧，并且甜甜圈的尺寸（从中心到边缘的距离）在 x 和 y 方向上都是 32 位。

准备好甜甜圈图块集后，你接着创建一个矩形，定义甜甜圈图块集中的第一个“帧”，如下所示：

```
TilePosition = New Rectangle(TileSet.XOrigin, TileSet.YOrigin, _
TileSet.ExtentX*2, TileSet.ExtentY*2)
```

然后你创建一个表示精灵位置的向量并绘制精灵。

```
Dim SpritePosition As New Vector3(200, 200)
...
Dim Sprite As New Sprite(Device)

Try
    Sprite.Begin(SpriteFlags.AlphaBlend)
    Sprite.Draw(ActualTileSet.Texture, TilePosition, SpriteCenter, _
    SpritePosition, Color.White(255,255,255,255))
    Sprite.End()
Finally
    Sprite.Dispose()
End Try
```

如果一切顺利，当你编译并运行 `SimpleSprite` 项目时，你会看到你的“甜甜圈”悬浮在窗口左上角附近，如图 4-4 所示。如果你在更改代码时遇到问题，请从项目中排除 `Step1.cs`，并将 `Step2.cs` 添加到你的项目中。

![图 81](img/index-234_1.jpg)

**图 4-4.** 你的第一个精灵

## 组织你的文件

你可能已经注意到甜甜圈位图现在位于 `Media` 目录中。此外，你会注意到一个 `MediaUtilities` 类，它帮助你找到正确位置的文件，以及一个 `App.config` 文件，其中包含指向 `Media` 目录的键。该路径被设置为指向可执行文件默认位置（位于 `/bin` 目录中）的上一级。

```
<add key="MediaPath" value="..\\Media\\" />
```

这个类并没有什么真正的游戏魔法——它只是帮助你将所有媒体文件（图像、声音等）集中放在一个地方。

## 动画精灵

动画精灵的秘诀在于时间。没有时间的概念，动画从一帧到下一帧的进度完全取决于触发下一帧（或上一帧）。当然，有些精灵动画最好以这种方式处理。



