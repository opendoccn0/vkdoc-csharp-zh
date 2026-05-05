# 第 4 章

`Dim XOffset As Integer = CInt(BulletFireRadius * Math.Cos(CDbl(RadAngle)))` `Bullet.PositionY = Ship.PositionY + ShipTileSet.ExtentY + YOffset`

' 下方的 -4 是为了让子弹居中的微小调整。

`Bullet.PositionX = Ship.PositionX + ShipTileSet.ExtentX + XOffset - 4`

`Bullet.Angle = Ship.Angle`

`Bullet.Velocity = 150F`

`Bullet.AnimationSpeed = 0F`

`Bullet.CanCollide = True`

`Bullet.LimitLifespan(2F)` ' 仅存活 2 秒。

`Sm.AddSprite(Bullet)`

`LastBullet = 0F`

`If TotalScore > 0 Then`

`TotalScore -= 1` ' 每发射一颗子弹扣一分。

`End If`

`ShipSounds = ShipSounds Or Sounds.ShipFire`

`End If`

`End If`

添加另一颗子弹的机制与你已见过的创建新飞船的方式类似。然而，由于 DirectInput 能快速传输按键信息，你必须设置一种机制来防止一次性创建数千个子弹精灵。为此，你需要设置一个 `BulletSpacing` 常量，它定义了子弹之间的时间间隔。当创建一颗新子弹时，会记录当前时间，并且在 `BulletSpacing` 指定的时间过去之前，无法创建另一颗子弹。此外，你会注意到子弹的存活时间被限制为 2 秒。否则，游戏会很快被到处乱飞的子弹填满。当然，出于娱乐目的，你可能想注释掉 `LimitLifespan` 设置，看看你的游戏最多能支持多少颗子弹。由于其他键盘命令相对直接，我们将它们留作练习供你完成。

更新阶段的最后一部分包含两个组件。第一个是对 `SpriteManager` 中 `Update` 方法的调用，该方法会遍历其精灵列表并调用每个精灵的更新方法（我们在讨论 `BasicSprite` 类时已经描述过）。

最后一部分是对 `SpriteManager` 的 `CollisionTest` 方法的调用，如果检测到碰撞，它将触发一个 `OnCollisionDetected` 事件，该事件在 `Main` 类的 `CollisionHandler` 方法中处理。我们现在就来展示这一点。

`CollisionHandler` 相对简单，如下面的实现所示：

```
Private Sub CollisionHandler(S1 As BasicSprite, S2 As BasicSprite)

' 检查是子弹还是飞船击中了目标对象。

Dim Collidable As BasicSprite

Dim Target As BasicSprite

If TypeOf S1 Is ShipSprite Or TypeOf S1 Is BulletSprite Then 240

4010ch04.qxd 8/20/04 2:27 PM Page 241

*太空甜甜圈：精灵再探*

Collidable = S1

Target = S2

Else

Collidable = S2

Target = S1

End If

' 将子弹/飞船从碰撞检测中移除，并从列表中删除。

Collidable.Visible = False ' 未来碰撞检测将忽略此对象。

Collidable.DurationOver = True ' 将在下一次更新时被移除。

' 如果是飞船，则扣除一条命并重新生成飞船。

If TypeOf Collidable Is ShipSprite Then

ShipSounds = Sounds.ShipExplode

Ship.Visible = False

' 从精灵管理器中移除飞船。

Ship.DurationOver = True

' 扣除一条命。

LivesRemaining -= 1

' 现在生成一艘新飞船。

NewShip()

End If

' 摧毁目标对象。

Destroy(Target)

End Sub 'CollisionHandler
```

它首先识别哪个精灵是可碰撞的（飞船或子弹），然后对碰撞采取行动。它首先将可碰撞对象的可见性标志设置为 `false`，并标记其为死亡状态（`DurationOver = true`）。如果是飞船，则扣除一条命，并使用 `NewShip` 方法（已描述）为玩家提供一艘新飞船。

然后，你通过调用目标精灵上的 `Destroy` 方法来对不可碰撞对象（目标）采取行动。

`Destroy` 方法处理所有目标对象的销毁。我们将展示当一个 `Donut` 精灵被销毁时会发生什么，因为对于每种类型的目标精灵，其操作相对类似。

```
If TypeOf Sprite Is DonutSprite Then

Dim I As Integer

For I = 0 To 2

S = New PyramidSprite(PyramidTileSet)

S.PositionY = Sprite.PositionY

S.PositionX = Sprite.PositionX

S.Angle = CSng(Rnd.Next(0, 359))

S.Velocity = CSng(Rnd.Next(30, 200))

Sm.AddSprite(S)

TotalTargets += 1

4010ch04.qxd 8/20/04 2:27 PM Page 242

## 第 4 章

GameSounds = GameSounds Or Sounds.DonutExplode

Next I

TotalScore += 10

End If
```

注意，这里也没有什么特别令人惊讶的地方。当你得知一个甜甜圈精灵被摧毁时，你会用三个金字塔精灵替换它。很简单。你增加分数，然后几乎就完成了——在 `Destroy` 方法的末尾，你需要确保被销毁的精灵也已被标记为死亡，方法是使其不可见并设置 `DurationOver` 标志。

至此，`OnPaint` 方法的更新阶段就结束了。渲染阶段与 `SimpleSprite` 项目几乎相同，唯一的区别是包含了调用 `WriteScore` 方法，该方法在屏幕底部写入游戏分数。由于我们已经讨论过 `DisplayLevel` 方法，它是 `WriteScore` 功能的超集，我们将跳过对该方法的描述。

```
// 渲染图像。

Device.Clear(ClearFlags.Target | ClearFlags.ZBuffer, Color.Blue, 1.0f, 0) Device.BeginScene()

Sm.Draw(Device)

WriteScore(Device, TotalScore)

Device.EndScene()

Device.Present()

Me.Invalidate()
```

现在到了本章最精彩的部分。你完成了！你现在拥有一个功能完整的类《爆破彗星》游戏，你可以玩上几个小时来享受乐趣。

## 进一步改进

当然，你还可以对游戏进行许多改进。也许可以创建一些更智能的目标，当子弹接近时会移动（使用你在《.NET 毛毛虫》中学到的一些技巧！），或者创建一个动态背景。你可以做上百件事让游戏更有趣；只需发挥你的想象力（和你的编码天赋）。

4010ch04.qxd 8/20/04 2:27 PM Page 243

*太空甜甜圈：精灵再探*

## 总结

在本章中，我们探索了许多新概念，包括：

- 面向对象编程和分析的中级概念
- Direct3D 精灵的基本概念，以及如何实现它们来解决游戏编程中不同挑战的思路
- 向量和三角函数的简单介绍
- 如何使用委托和事件来简化游戏的解耦
- 如何将 DirectInput 和 DirectSound 集成到游戏中

在下一章中，我们将通过经典的《太空大战》游戏介绍网络编程的基础知识。

## 致谢

作者要感谢 Scott Haynie，他协助审阅了《太空甜甜圈》部分。

![图片 84](img/index-265_1.jpg)

4010ch05.qxd 8/20/04 2:28 PM Page 245

