# 太空甜甜圈：精灵再探

你可能已经注意到，`BasicSprite` 类中的 `Draw`、`Update` 和 `BoundaryCheck` 方法被声明为虚方法。这允许你在继承自 `BasicSprite` 的类中修改这些方法。`BulletSprite` 类就是一个很好的例子，它重写了 `BoundaryCheck` 方法。

这是因为子弹击中屏幕边界时必须修改其角度，因为子弹精灵需要旋转（与飞船精灵看起来旋转的方式不同）。

`SpriteManager` 中最复杂的方法是 `CollisionTest` 方法。这个方法实际上相当简单，它遍历精灵列表，并对列表中的所有其他精灵进行 `AABB` 碰撞检测。（如果你忘记了如何进行 `AABB` 碰撞检测，请返回并阅读第 1 章。）然而，精灵只有在满足两个条件时才会进行碰撞检测：它们必须是可见的，并且两个精灵不能都被标记为可碰撞。这个标志用于指示系统在通过碰撞测试后是否需要采取行动。在太空甜甜圈的例子中，飞船和子弹可以与那些不与其他物体碰撞的物体（目标）发生碰撞。目标精灵（甜甜圈、金字塔、立方体和球体）彼此之间不会碰撞，因此永远不会进行碰撞检测。此外，你也不希望子弹与你的飞船碰撞，这就是为什么如果两个精灵都被标记为可碰撞，就不进行碰撞检测的原因。

如果碰撞检测结果为真，你会看到对这个方法的调用：`OnCollisionDetected(Sprite1, Sprite2)`

但是 `OnCollisionDetected` 方法却神秘地从 `SpriteManager` 类中缺失了。这是怎么回事？

线索在于 `SpriteManager` 类开头的这两行代码：

```
Delegate Sub HandleCollision(Sprite1 As BasicSprite, Sprite2 As BasicSprite)
Event OnCollisionDetected As HandleCollision
```

这两行声明了一个委托和一个事件，这是 `VB` 中两个重要的语言特性。`委托` 是 `VB` 中一种类型安全的函数指针。它定义了实现函数必须支持的签名（返回值和参数）。`HandleCollision` 事件允许多个类“监听”被触发的事件，然后调用委托的实现。

好吧，这听起来可能令人困惑。让我们用自行车比赛的比喻来解释。

委托可以类比为 `RideYourBike`（骑你的自行车），事件可以类比为 `StartRacing`（开始比赛）。每个骑手都有自己的自行车，但它必须符合自行车的概念（即，不能是汽车、摩托车等）。然后每个骑手监听 `StartRacing` 事件，一旦事件启动，每个骑手都会执行自己的 `RideYourBike` 方法。

以上就是你需要了解的关于 `SpriteManager` 和 `BasicSprite` 类的细节。现在让我们“蹬车”前往 `Main` 类。

4010ch04.qxd 8/20/04 2:27 PM 第 234 页

## 第 4 章

### 主事件

基本上，整个游戏逻辑都封装在 `Main` 类中大约 500 行的 `VB` 代码里。更棒的是，其中大部分代码你已经很熟悉了，所以学习剩余部分会相当轻松。

除少数例外情况外，游戏的设置与你目前学过的其他技术类似。`Initialize` 方法的第一部分由你熟悉的 `DirectX` 设置方法组成，这些内容已在上一章中介绍过。

完成上述步骤后，你需要为每种精灵设置独立的图块集。如果你查看完整的图块表位图，会看到所有用到的图像，以及一个护盾开启状态的飞船图块集（在本版本游戏中我们未演示如何使用它——欢迎你自行添加）。

```
DonutTexture = TextureLoader.FromFile(Device, _
MediaUtilities.FindFile(TileSetFileName), 1024, 1024, 1, 0, _
Format.A8R8G8B8, Pool.Managed, Filter.Point, Filter.Point,)
DonutTileSet = New TileSet(DonutTexture, 0, 0, 6, 5, 32, 32)
PyramidTileSet = New TileSet(DonutTexture, 0, 384, 4, 10, 16, 16)
SphereTileSet = New TileSet(DonutTexture, 0, 512, 2, 20, 8, 8)
CubeTileSet = New TileSet(DonutTexture, 0, 544, 2, 20, 8, 8)
ShipTileSet = New TileSet(DonutTexture, 0, 576, 4, 10, 16, 16)
NixiesTileSet = New TileSet(DonutTexture, 0, 832, 1, 14, 8, 8)
BulletTileSet = New TileSet(DonutTexture, 304, 832, 1, 1, 8, 2)
```

创建图块集相对简单。只需指向正确的纹理（位图），指定起始 `X` 和 `Y` 坐标、行数和列数，并设置范围即可。你会注意到 `BulletTileSet` 的范围不是方形的。

还记得我们之前提到过，子弹必须朝其移动方向旋转吗？这是因为子弹具有固定的角度方向。

`Initialize` 方法的下一部分只是为声音设备和键盘设备创建设备。对于键盘设备，你将使用本章前面用过的相同机制：创建设备并为 `DirectInput` 设备设置协作级别标志。

```
' 设置 DirectInput 键盘设备...
Kbd = New DI.Device(SystemGuid.Keyboard)
Kbd.SetCooperativeLevel(Me, DI.CooperativeLevelFlags.Background Or _
DI.CooperativeLevelFlags.NonExclusive)
Kbd.Acquire()
```

我们将向你介绍一种不同的声音处理机制；这是下一章中 `Spacewar` 游戏代码复用的一个例子。这个声音处理器出现在 Eric Gunnerson 最初的 `Spacewar` 游戏中，我们认为它同样适用于本游戏。（谢谢，Eric！）

每个声音都与一个唯一的 `SoundBuffer` 实例相关联，并且可以通过一个标志来创建，该标志指示它是否为持续循环播放的声音（直到被关闭）。`SoundHandler` 的工作方式与 `SpriteManager` 非常相似；它本质上是一个 `SoundBuffer` 的 `ArrayList`，并带有一个 `Play` 方法来播放所有当前已开启的声音。声音的开启和关闭通过巧妙命名的 `Sounds` 枚举类型来控制，该枚举在内部被当作一组二进制标志来处理（这种标志机制通过 `<Flags()>` 属性启用）。

在 `Initialize` 方法的末尾，你会看到这行代码：

```
AddHandler Sm.OnCollisionDetected, AddressOf Me.CollisionHandler
```

还记得 `SpriteManager` 中的事件声明吗？上面这行代码就是将 `Main` 类中的 `CollisionHandler` 方法与 `SpriteManager` 的 `HandleCollision` 事件关联起来。稍后你会看到 `CollisionHandler` 方法。`Initialize` 方法中剩下的工作就是启动高精度计时器，然后游戏就运行起来了（记住，一旦 `Initialize` 完成，`OnPaint` 事件处理器会自动被调用）。

最后，你将启动高精度计时器的实例。`Initialize` 方法完成后，应用程序会自动执行 `OnPaint` 方法，从而开始主游戏循环。

### 游戏循环

主游戏循环的代码分为两个清晰的部分。第一部分负责更新游戏状态，而第二部分负责渲染游戏画面。让我们详细看看第一部分。

```
' 更新游戏状态。
If TotalTargets = 0 Then
    NewLevel()
End If

If (GameSounds Or ShipSounds) <> 0 Then
    SoundHandler.Play((GameSounds Or ShipSounds))
    ShipSounds = Sounds.ShipHum
    GameSounds = 0
End If

DeltaTime = Hrt.ElapsedTime
ProcessInputState(DeltaTime) ' 获取键盘输入。
Sm.Update(DeltaTime)
Sm.CollisionTest()
```