# 6. 敌人 AI 与算法

现在你可以在场景中控制角色移动了。角色能收集金币、出拳、奔跑和跳跃。不过，角色还不能被击中，也没有真正的障碍需要克服——这正是敌人派上用场的地方。你将拥有两种敌人类型，并在关卡末尾遭遇一个 Boss。

要理解基本的敌人逻辑，首先必须掌握如何实现它。针对你的角色，你使用了输入管理器来存储并保持按键输入，从而让它移动。而对于敌人，则需要运用条件和算法逻辑，使其正确运作。举个例子，你想让敌人先站立不动，一旦看见玩家才开始移动——你不能用 `KeyboardState` 结构体来实现这个功能，因为那毫无意义，也不是真正的 AI。

即使是制作像巡逻敌人这样的简单行为，你也需要理解并应用公式逻辑，将其融入条件语句中，从而驱动敌人移动。接下来你将学习几种关键的运动模式，并实现其中之一，以适配你的游戏逻辑。

图 6-1 展示了实现优秀敌人 AI 的目标分解。

![../images/508651_1_En_6_Chapter/508651_1_En_6_Fig1_HTML.png](img/508651_1_En_6_Fig1_HTML.png)

图 6-1 一个展示敌人 `class` 行为所需内容的示意图

## 游戏移动逻辑的基础数学知识

如果你玩过任何 2D 游戏，很可能遇到过几种不同变体的敌人逻辑模式。有些敌人沿简单的直线移动，有些呈上下波状运动，还有些呈现更复杂的模式，如圆形或菱形/方形运动。

先分解一些较为复杂的模式，看看它们在特定公式中是如何运作的。

### 正弦（Sine）

在数学中，正弦是角度的三角函数，等于三角形中对边与斜边的比值。正弦用于各种游戏开发运动模式以及 A* 寻路。那么正弦和敌人脚本有什么关系呢？你在代码中并没有计算任何三角形。

没错，你确实没有在代码里画三角形或做类似的事情。但在像你这样的基础 2D 游戏中，正弦对于提供多种运动模式有很大帮助。首先必须研究一下基本的正弦公式。

![../images/508651_1_En_6_Chapter/508651_1_En_6_Figa_HTML.png](img/508651_1_En_6_Figa_HTML.png)

正如在这个三角形中看到的，正弦是直角三角形的对边与斜边的比值。从基本形式来看，正弦在实际生活中的应用似乎不多。但在物理学领域，情况远非如此。假设你想精确计算出使敌人在波浪形线性运动中漂浮所需的力与重力的确切数值——你可以使用正弦来调整该波浪（即正弦波）的速率和阈值。

![../images/508651_1_En_6_Chapter/508651_1_En_6_Figb_HTML.png](img/508651_1_En_6_Figb_HTML.png)

其对应的公式如下：

![$$ y=A\ \mathit{\sin}\ \left(2\pi f\ t+\theta \right) $$](img/508651_1_En_6_Chapter_TeX_Equa.png)

我们来分解一下这个公式：

* `A` = 波的振幅

* `Ƒ` = 波的频率

* `Ø` = 三角形的角度

* `t` = 波长时间

在编程中使用这个公式时，你可以用一个速度变量和敌人的 `Vector2.Y` 来将其应用为移动模式。

幸运的是，在你的情况下，你不需要自行写出这个方程，因为 C# 已经通过以下命名空间内置了正弦公式：

```
using System;
```

所以你现在真正需要做的就是调用该公式，并以一种能让敌人按预期方式移动的方式来使用它。假设在飞行敌人的 `Update()` 方法中，你希望它快速向左做幅度较小的波浪运动。在这种情况下，你可以这样写：

```
Enemy.pos.X -= Enemy.speed;
Enemy.pos.Y = (float)MathF.Sin( (float)gameTime.TotalGameTime.TotalMilliseconds/100);
```

看这段代码：你已经在 `Enemy.speed` 变量中设置了一个速度值，用于向前移动。你传入了一个 `GameTime` 值作为振幅，并除以 100 以获得更高的频率。你不需要在任何地方声明 `ø`，因为 `MathF.Sin()` 会代为计算。请注意，你可能需要在这里或那里对一些变量进行类型转换，以避免编译器错误。

这种方法对于增加敌人种类非常有用，而且相比使用自己的公式，计算开销要小得多。你同样可以对 `enemy.pos.X` 设置相反的条件，并传入 `enemy.speed` 来实现垂直正弦波。

“但是其他物理运动呢？如何让物理行为呈现圆形？”很高兴你脑中产生了这个想法，接下来我们就来看看这些模式，首先从圆形开始。

### 利用正弦和余弦的圆周运动

如果说正弦有一个对立的孪生兄弟，那非余弦莫属。余弦用于计算邻边与斜边的比值。简而言之，它是正弦的反向。你甚至可以将上面代码中的 `MathF.Sin()` 改为 `MathF.Cos()`，得到类似的结果。但了解这一点为什么重要呢？因为通过组合两个三角形，你可以画出一个圆。请允许我们解释。

这里有一个单位圆：

![../images/508651_1_En_6_Chapter/508651_1_En_6_Figc_HTML.png](img/508651_1_En_6_Figc_HTML.png)

它是一个非常标准的形状，x 轴和 y 轴相等。现在我们在绿色和红色箭头之间画一条线。

![../images/508651_1_En_6_Chapter/508651_1_En_6_Figd_HTML.png](img/508651_1_En_6_Figd_HTML.png)

你画出了一个三角形。从这个三角形中你能得到什么？没错：斜边、对边和邻边！现在如果取这个三角形的正弦和余弦，它们将相同但波长相反。因此，如果你对余弦取正弦、对正弦取余弦，会得到相似的结果。

这意味着什么？如果你让你的两个 `Vector2` 浮点数（X, Y）分别使用正弦和余弦函数，就可以反转它们的振幅，从而得到一个圆周旋转！

下面是在 C#/MonoGame 中实现 X 的正弦函数和 Y 的余弦函数的样子：

```
public class Enemy {
Float speed = 2;
Vector2 position;
Public Enemy() {
Position = new Vector2(0,100)
}
Public void Update(GameTime gameTime){
Position.X -= (float)MathF.Cos((float)gameTime.TotalGameTime.TotalMilliseconds / 900) * speed;
Position.Y += (float)MathF.Sin( (float)gameTime.TotalGameTime.TotalMilliseconds / 900)  * speed;
}
}
```

现在你已经掌握了圆周运动和正弦波运动，接着来讨论一些简单的巡逻逻辑，你将把它用在自己的游戏中。它其实非常简单，你可以用它来驱动游戏中的所有简单敌人。

## 使用距离公式实现行为

该公式需要一些简单数学计算，并且在二维空间范围内非常容易调整。你将使用一个著名的公式——勾股定理：

`c`² = `a`² + `b`²

这个公式对于类似你游戏的 2D 横向卷轴游戏非常有帮助，因为它允许你计算两点之间的距离，从而为较简单的巡逻敌人提供平滑且可预测的行为。但你必须调整公式，以正确考虑玩家与敌人的位置之间的距离。结果会类似下面这样：

![$$ d=\sqrt{{\left({x}_2-{x}_1\right)}²+{\left({y}_2-{y}_1\right)}²} $$](img/508651_1_En_6_Chapter_TeX_Equb.png)

公式中的 `d` 代表距离。借助这个距离，你可以使用条件语句，在敌人的 `Update()` 方法中判断玩家是否正在朝玩家移动，从而返回计算结果。你可以使用两个已知点（例如来自玩家和敌人的 `Vector2`）来实现这个交互。所以你的最终公式会像这样：

![$$ \sqrt{{\left( player. pos.y- enemy. pos.y\right)}²+{\left( player. pos.x- enemy. pos.x\right)}²} $$](img/508651_1_En_6_Chapter_TeX_IEq1.png)

如你所见，你正在计算世界中玩家和敌人的位置，以求出它们之间的距离。你可以在游戏中进一步简化，只使用游戏对象的 `x` 坐标也能得到相同结果。这样，即使玩家跳得太高，敌人也不会停止移动。这也有助于优化代码。最终结果大致如下：

![$$ \sqrt{{\left( player. position.x- enemy. position.x\right)}²} $$](img/508651_1_En_6_Chapter_TeX_Equc.png)

利用这个公式，你可以让敌人类型仅在距离小于某个数值时进行巡逻。幸运的是，你不需要自己用 C# 代码编写这个公式。MonoGame 提供了一个 `MathHelper` 类，其中包含一个 `Distance()` 方法，该方法接收两个浮点数：

```
public static float Distance(float value1, float value2)
{
    return Math.Abs(value1 - value2);
}
```

你可以像下面这样使用该函数来表达玩家与红/蓝敌人之间的关系：

```
float distance = MathHelper.Distance(player.position.X, Position.X);
if (distance <= 100)
{
    ispatroling = true;
    Position.X -= speed;
}
```

对于蓝色敌人，你也会做同样的处理。你还需要更新 `GameRoot`，以便在此期间使用一个布尔值让敌人伴随动画移动：

```
if (redEnemy.ispatroling == true)
{
    redEnemy.anim = redAnimations[1];
}
```

还有一种运动类型你可以实现。你可以利用这一点，在其他任何形状（如正方形或矩形）中创造自己独特的运动。这需要稍微不同的逻辑，因为它更多地涉及原点，但依然会用到上面提到的 `Distance()` 方法。

## 其他非线性运动

假设你想让敌人的移动轨迹既不是直线也不是圆形。这相当简单。使用 `Distance()` 方法，你可以设置敌人的原点 `Vector2`（敌人所在的位置），然后获取每个原点的 `x` 和 `y` 值以及敌人当前位置的坐标，按照你的意愿操控它们的移动。比如说，你想要敌人从右侧向前移动，到达某个位置后向上移动，然后在空中再次向前移动。你可以通过 `Distance()` 公式做到这一点。图 6-2 对我们的解释进行了可视化。

![../images/508651_1_En_6_Chapter/508651_1_En_6_Fig2_HTML.png](img/508651_1_En_6_Fig2_HTML.png)

图 6-2 非线性运动

这看起来复杂，但实际上看代码却非常简单。你只需要在敌人的 `Update()` 方法中声明两个局部浮点变量，用于计算敌人位置与原点坐标之间的距离：

```
float distancebtwnX = MathHelper.Distance(Position.X, origin.X);
float distancebtwnY = MathHelper.Distance(Position.Y, origin.Y) ;
```

然后利用这些变量并结合条件语句，就能得到你游戏中想要的移动模式。下方代码让敌人像走楼梯一样从左到上再到左：

```
//Non-Linear Movement Script That makes a staircase motion
if (distancebtwnX = 199)
{
    Position.X -= speed + 2;
    Debug.WriteLine("Go Left Again");
}
```

如果你运行这段代码，敌人会从其原点位置出发，并根据原点与当前位置之间的距离不断更新行进方向。

以上便是我们将要介绍的所有基本敌人 AI 行为。非线性方法一开始可能有点难以理解，但只要弄清了距离逻辑的运作方式，你应该就能设计出一些不错的移动模式。为了便于你使用，我们已经注释了上述函数并说明了它们的作用。所有这些代码都会放在 `RedEnemy` 的 `Update()` 方法中，就在下方：

```
// Red Enemy's Update Method:
public void Update(GameTime gameTime)
{
    // Every function talked about in the book
    // Sinusoid Motion
    //Enemy.pos.X -= Enemy.speed;
    // Enemy.pos.Y = (float)MathF.Sin((float)gameTime.TotalGameTime.TotalMilliseconds / 100);
    // Circular Motion
    //Position.X -= (float)MathF.Cos((float)gameTime.TotalGameTime.TotalMilliseconds / 900) * speed;
    //Position.Y += (float)MathF.Sin((float)gameTime.TotalGameTime.TotalMilliseconds / 900) * speed;
    ////Non-Linear Movement Script That makes a staircase motion
    ///
    //float distancebtwnX = MathHelper.Distance(Position.X, origin.X);
    //float distancebtwnY = MathHelper.Distance(Position.Y, origin.Y) ;
    //Debug.WriteLine(distancebtwnX);
    //  Debug.WriteLine(distancebtwnY);
    //if (distancebtwnX = 199)
    //{
    //    Position.X -= speed + 2;
    //    Debug.WriteLine("Go Left Again");
    //}
    // Calculates the distance between player and Enemy
    float distance = MathHelper.Distance(player.position.X, Position.X) / (float)gameTime.TotalGameTime.TotalSeconds + 10;
    // Debug.WriteLine(distance);
    //Regular Movement
    if (distance <= 100)
    {
        ispatroling = true;
        Position.X -= speed;
        Debug.WriteLine(Position);
    }
    mainBody.X = (int)Position.X;
    mainBody.Y = (int)Position.Y;
    topofHead.X = (int)Position.X;
    topofHead.Y = (int)Position.Y;
    if(mainBody.Intersects(player.playerRect))
    {
        player.health--;
        Debug.WriteLine("Collision");
    }
    if (mainBody.Intersects(terrain.collisionRect[0]))
    {
        gravity = 0;
    }
    else
    {
        gravity = 2;
    }
    if (topofHead.Intersects(player.playerRect ) && player.hasjumped)
    {
        gravity = 0;
    }
    anim.Position = Position;
    anim.Update(gameTime);
    Position.Y += gravity;
}
}
```

现在，让我们来讨论如何为玩家的出拳攻击编写一个攻击函数，以便击败关卡中的蓝色敌人。

## 与玩家交互

为了让你的敌人能与玩家进行交互，必须使用 `GameRoot` 的 `Update()` 方法来实现。这是因为场景中的每个敌人只能通过 `GameRoot` 实例中对应的敌人版本来访问。有一种变通方法是在敌人的构造函数中引用 `GameRoot` 的实例，如下所示（以武士首领为例）：

```
public SamuraiBoss(GameRoot root)
{
    Position = new Vector2(875, 254);
}
```

现在你只需将这些敌人的实例设置到你的 `GameRoot` 构造函数中：

```
public GameRoot()
{
    Input = new InputManager(this);
    _graphics = new GraphicsDeviceManager(this);
    Content.RootDirectory = "Content";
    IsMouseVisible = true;
    coin = new Coins(this);
    redEnemy = new RedEnemy(this);
    blueEnemy = new BlueEnemy(this);
    samurai = new SamuraiBoss(this);
}
```

在 `GameRoot` 的 `HandleAnimations()` 方法中，下面的代码让你能够与敌人交互：

# 敌人与首领编程

```
if (player.playerRect.Intersects(redEnemy.mainBody))
{
    getHit.Play();
    //  player.health--;
    //player.anim = animations[4];
}
if (player.playerRect.Intersects(blueEnemy.topofHead))
{
    //player.health--;
    player.position.X -= player.speed * 1.5f;
    getHit.Play()
}
if(player.playerRect.Intersects(redEnemy.topofHead) && player.hasjumped)
{
    EnemyHitSound.Play();
    redEnemy.mainBody.Height = 0;
    redEnemy.mainBody.Width = 0;
    redEnemy.topofHead.Width = 0;
    redEnemy.topofHead.Height = 0;
    player.position.Y -= player.speed * 6;
    redEnemy.anim = redAnimations[2];
    redEnemy.speed = 0;
}
if (player.fistRect.Intersects(blueEnemy.mainBody) && Input.IsPressed(Keys.K))
{
    EnemyHitSound.Play();
    blueEnemy.ishit = true;
    player.fistRect.Width = 0;
    player.fistRect.Height = 0;
}
```

如你所见，敌人通过各自的独立矩形与玩家进行交互。每个条件语句都使得这些矩形让每个对象影响自己的基础矩形。如果运行游戏，你应该能看到，当你踩踏红色敌人或拳击蓝色敌人时，它们会消失。关于交互的内容就这些了。如你所见，敌人的行为可以简单，也可以复杂，全凭你的意愿。如果你有兴趣，我们推荐尝试以下挑战：

*   让一个敌人以某种方式与另一个敌人交互。
*   使用正弦、余弦和正切函数创造出独特的运动模式。
*   创建同一敌人的不同变体。

接下来我们来谈谈首领。首领到底有何不同？为简单起见，我们让你的首领只需移动、跳跃和攻击：可以说是一个更高级的巡逻单位，但多了一些额外步骤，比如“上下文相关”的模式和受控随机性。

## 首领与攻击模式

要给出一个极其简单的设计层面的解释，游戏中的首领是一个更难对付的敌人，它试图通过“随机”或多样化的攻击模式来击败玩家。首领的这些“随机”攻击模式其实并非真正的随机。实际上，它有点像转球彩票，但机器里只有五个球在转，而且你知道这些球的实际数字。唯一随机的是哪个球会出来。典型的敌人首领也是如此：从若干攻击动作中随机选出一个。参见图 [6-3]（#508651_1_En_6_Chapter.xhtml#Fig3），该图有助于直观理解。

![../images/508651_1_En_6_Chapter/508651_1_En_6_Fig3_HTML.png](img/508651_1_En_6_Fig3_HTML.png)

图 6-3 首领的动作

首领也可以是“上下文敏感的”，也就是说，可以设置某些条件语句，让首领触发特定的行为。如果玩家紧挨着首领、处于其攻击范围内，通过 `Distance()` 方法，你可以让首领用一记非常强力的攻击来惩罚站得太近的玩家。同理，如果玩家离得太远也可以这样处理。这需要更精心的设计，但相当直观，如图 [6-4]（#508651_1_En_6_Chapter.xhtml#Fig4）所示。

![../images/508651_1_En_6_Chapter/508651_1_En_6_Fig4_HTML.png](img/508651_1_En_6_Fig4_HTML.png)

图 6-4 上下文敏感的首领动作

通常这类首领拥有多种不同的远程攻击，以让玩家时刻保持警惕。由于你的首领所处的地形有坠落风险且活动空间有限，我们采用第二种方法，确保首领留在边界内并在玩家靠近时发起攻击。完整的类代码如下：

```
public class SamuraiBoss
{
    public bool isdead = false;
    public int health = 3;
    public SpriteAnimation anim;
    public Vector2 Position;
    public Rectangle mainBody, SamuraiSlash;
    public bool walking = false;
    public bool flip = false;
    public bool isattacking = false;
    public SamuraiBoss(GameRoot root)
    {
        Position = new Vector2(700, 230);
    }
    public void Initialize()
    {
        mainBody = new Rectangle((int)Position.X, (int)Position.Y, 100, 48);
        SamuraiSlash = new Rectangle((int)Position.X - 10, (int)Position.Y, 0, 0);
    }
    public void Update(GameTime gameTime)
    {
        if (health != 0)
        {
            WalkLeftAndRight(gameTime);
            Attack(gameTime);
        }
        if (health <= 0)
        {
            isattacking = false;
            walking = false;
            isdead = true;
            Position.Y += 2;
        }
        anim.Position = Position;
        anim.Update(gameTime);
    }
    public void WalkLeftAndRight(GameTime gametime)
    {
        float x = MathF.Cos(0.8f * (float)gametime.TotalGameTime.TotalSeconds) * 2;
        Debug.WriteLine(Position);
        Position.X -= x;
        walking = true;
        // Add Sprite Flipping Logic Here
        if (Position.X <= 685 )
        {
            flip = true;
        }
        else {
            flip = false;
        }
    }
    public void Attack(GameTime gameTime)
    {
        float distance = Vector2.Distance(Player.position, Position);
        Debug.WriteLine(distance);
        if (distance <= 1400)
        {
            walking = false;
            isattacking = true;
            SamuraiSlash.Width = 30;
            SamuraiSlash.Height = 30;
        }
    }
}
```

如你所见，你将首领攻击时的所有条件逻辑放入了单独的方法中。然后在这些方法中设置布尔值，用于在 `GameRoot` 的 `HandleAnimationCollisions()` 方法中更改动画和输入碰撞逻辑：

```
if (player.fistRect.Intersects(samurai.mainBody))
{
    Debug.WriteLine("Boss Hit");
    player.fistRect = Rectangle.Empty;
    EnemyHitSound.Play();
    samurai.health -= 1;
}
if (player.playerRect.Intersects(samurai.SamuraiSlash))
{
    Debug.WriteLine("Slashed");
    //player.health -= 1;
    player.position.X -= 3;
    hasHitPlayer = true;
}
if (samurai.isdead)
{
    samurai.anim = samuraiAnimations[3];
}
if (samurai.isattacking)
{
    samurai.anim = samuraiAnimations[2];
}
```

如果现在运行游戏并按下播放键，你应该能看到首领按照你的设定行动：四处跑动并按预期发起攻击。

## 小结

恭喜你，已经完成了敌人和首领的编程！虽然还有很多工作要做，但核心玩法已经完成。在本章中，你学到了：

*   如何实例化敌人 AI
*   不同的数学函数如何实现你想要的行为
*   如何使用不同的方法来塑造一个引人入胜的首领

在下一章中，你将学习游戏菜单和游戏手柄支持。