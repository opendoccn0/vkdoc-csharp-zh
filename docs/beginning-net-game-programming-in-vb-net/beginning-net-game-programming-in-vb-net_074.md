# 第 4 章

游戏首次启动时，`TotalTargets` 值被设为 0，因此会调用 `NewLevel` 方法。该方法有五个关键任务：

1.  显示玩家即将开始的关卡编号。
2.  清除现有精灵（移除可能仍在屏幕上飞行的子弹）。
3.  在屏幕中央创建一个新的飞船对象。
4.  创建目标精灵（每个关卡编号对应一个甜甜圈精灵）。
5.  重置游戏计时器。

现在我们来看这个方法。

```
Private Sub NewLevel()
    GameLevel += 1

    ' 重置游戏音效。
    ShipSounds = Sounds.ShipHum
    GameSounds = Sounds.LevelStart
    SoundHandler.Play((ShipSounds Or GameSounds))

    DisplayLevel(GameLevel)

    ' 从精灵管理器列表中移除所有精灵。
    Sm.Clear()

    ' 创建新实体。
    NewShip()

    Dim I As Integer
    For I = 0 To GameLevel - 1
        S = New DonutSprite(DonutTileSetDonutTileSet)
        S.CollisionxExtent = 24 ' 缩小碰撞框。
        S.CollisionyExtent = 24
        S.PositionY = Rnd.Next(DonutTileSetDonutTileSet.ExtentY * 4, Me.Height - _
            DonutTileSetDonutTileSet.ExtentY * 4)
        S.PositionX = Rnd.Next(DonutTileSetDonutTileSet.ExtentX * 4, Me.Width - _
            DonutTileSetDonutTileSet.ExtentX * 4)
        S.Angle = CSng(Rnd.Next(10, 350))
        S.Velocity = CSng(Rnd.Next(75, 150))
        S.CanCollide = False
        TotalTargets += 1
        Sm.AddSprite(S)
    Next I

    Hrt.Reset()
End Sub 'NewLevel
```

我们稍后会讨论 `DisplayLevel` 方法，但先来看看其余代码。`SpriteManager` 的 `Clear` 方法只是重置数组列表，从而移除列表中所有现有的精灵。对 `NewShip` 方法的调用非常简单，只是在屏幕中央创建一个飞船（飞船本身是 `Main` 类中的一个对象，如下面代码的第一行所示）。实际上，每当你创建一个新精灵时，都会看到这个过程重复出现：创建一个新的 `Sprite` 对象，设置其位置、速度、碰撞标志等，然后将其添加到 `SpriteManager` 中。

```
Private Ship As ShipSprite
' 对飞船的引用。

Private Sub NewShip()
    TotalLives -= 1
    Ship = New ShipSprite(ShipTileSet)
    Ship.CollisionxExtent = 8 ' 缩小碰撞框。
    Ship.CollisionyExtent = 8
    Ship.PositionY = CSng(Me.Height) / 2
    Ship.PositionX = CSng(Me.Width) / 2
    Ship.Velocity = 0F
    Ship.CanCollide = True
    Ship.Angle = 0
    Ship.StartDelay = 2F ' 延迟启动 2 秒。
    Ship.AnimationSpeed = 0F ' 飞船仅通过用户输入移动。
    Ship.Frame = 10 ' 将飞船方向对齐到 0 弧度。
    Sm.AddSprite(Ship)
End Sub 'NewShip
```

将注意力转回 `NewLevel` 方法，你会看到一个简单的循环，它为每个关卡创建一个 `Donut` 精灵，创建方式与创建飞船非常相似。最后，你调用高精度计时器的 `Reset` 方法，以便事件计时器从 0 重新开始（如果不这样做，你会遇到非常奇怪的行为）。

我们通过查看 `DisplayLevel` 方法来结束对 `NewLevel` 方法的分析。由于 `DisplayLevel` 和 `WriteScore` 方法（稍后展示）相似，我们只回顾 `DisplayLevel` 方法。

`DisplayLevel` 方法本身实际上就是一个精灵渲染场景。事实上，当你渲染关卡显示时，你会将场景颜色改为黑色，以便在清除 Direct3D 设备时呈现不同的外观。你将使用数码管图块集来创建显示（如果你对它们感到好奇，请参阅侧边栏“什么是数码管？”）。你的图块集包含数字 0 到 9、字母 L、E 和 V，以及一个声音图标（在本版本游戏中你不会用到）。你希望在屏幕中央附近显示单词 *LEVEL*，后面跟着一些数字，显示即将开始的特定关卡。你设置了 `NixieSprite` 类，以支持使用这个枚举类型和 `Draw` 方法轻松生成字母，你将在 `DisplayLevel` 方法中使用它们：

```
Public Enum NixieCharacters
    Zero
    One
    Two
    Three
    Four
    Five
    Six
    Seven
    Eight
    Nine
    L
    E
    V
    Mute
End Enum 'NixieCharacters

Sub Draw(D3dSprite As Sprite, Nixie As NixieCharacters, _
    DisplayPosition As Vector3)
    NixiePosition.X = Tiles.XOrigin + (CInt(Nixie) Mod Tiles.NumberFrameColumns) * _
        tiles.ExtentX * 2
    D3dSprite.Draw(Tiles.Texture, NixiePosition, New Vector3(), DisplayPosition, _
        Color.FromArgb(255, 255, 255, 255))
End Sub 'Draw
```

**什么是数码管？**

1954 年，宝来公司推出了数字指示实验管：NIX-I，被亲切地称为 *数码管*。它本质上是一个真空管，内部有形状像数字的金属网，一个接一个地堆叠。当对其中一个金属网施加电压时，数字会迅速亮起。数码管在 70 年代被发光二极管（LED）取代，但最近在时钟中又出现了一股怀旧复兴。更多详情，请访问 `http://www.nixieclock.net`。本书作者之一 David Weller 在早期军旅生涯中不得不修理许多使用数码管的计算机系统，因此他决定将简单的数字图块精灵命名为数码管。

要在游戏中显示一个数码管字符，你只需设置要显示字符的位置，然后按如下方式调用数码管精灵：

```
// 显示字母 L。
Nixie.Draw(D3dSprite, NixieSprite.NixieCharacters.L, DisplayPosition)
```

`DisplayLevel` 的最后一部分写入一个最多三位数的关卡编号。它使用一个循环来连续除以关卡编号，分别写出百位、十位和个位数字。最后，你让主类的线程休眠三秒钟，以便玩家能够读取关卡编号并准备好开始新关卡。

这涵盖了 `NewLevel` 方法中的所有细节。让我们来看看 `OnPaint` 方法更新阶段的其余部分。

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

更新阶段的下一个部分是播放游戏中已设置的声音，无论是通过飞船动作还是游戏事件（甜甜圈爆炸等）。播放完声音后，你记录经过的时间，并将其用于接下来的两个方法。

`ProcessInputState` 方法使用 DirectInput 来控制用户操作。例如，发射飞船的武器（使用空格键）会向 `SpriteManager` 的列表中添加一个新的 `BulletSprite`。现在我们来看代码。

```
If K = Key.Space And Ship.Visible Then
    ' 发射武器。
    LastBullet += Delta
    If LastBullet > BulletSpacing Then
        Dim Bullet As New BulletSprite(BulletTileSet)
        ' 计算子弹起始位置，在飞船边界之外。
        Dim RadAngle As Single = Geometry.DegreeToRadian(Ship.Angle)
        Dim YOffset As Integer = CInt(BulletFireRadius * Math.Sin(CDbl(RadAngle)))
```



