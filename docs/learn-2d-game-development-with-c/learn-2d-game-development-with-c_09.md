# 第 9 章

**构建你的第一个 2D 游戏**

完成本章后，你将能够：

• 开始设计一个 2D 游戏

• 列举并指定游戏中各个元素的功能


-   将游戏元素规范转换为 C# 类
-   理解并准确运用 `GameTime` 类所支持的精度
-   将前述元素整合为一款有趣的最终游戏
-   学会评估自己的游戏
-   开始研究发布最终游戏的流程

本章将介绍如何使用本书讨论的概念和技术来创建您自己的简单游戏，涵盖其过程和实现细节。它将展示如何利用您已有的代码，通过简单的努力来实现简单的游戏（例如本章描述的游戏）。事实上，本章所述的游戏是在一个周末内完成的。这种快速开发方式让您能够快速制作想法的原型，或者专注于为目标受众创造有趣且富有挑战性的体验。最后，本章末尾将讨论发布游戏时的一些注意事项，并提供进一步研究的相关参考。

## 简易游戏：鱼鱼大冒险

在本游戏中，玩家扮演一条鱼，沿着海床游动，努力游得尽可能远。在旅途中，鱼会遇到几条敌对鱼。玩家必须避开这些敌鱼才能继续沿海底前行。鱼在途中还会遇到蠕虫，吃掉它们可以增大体型。如果玩家的鱼被抓住，它会缩小一个体型等级；如果体型等级为一，游戏结束，并显示它游过的距离。玩家的鱼还可以向敌鱼发射气泡，使其眩晕几秒钟，以此帮助避开它们。

### Fish Food 项目

本项目的目的是演示如何利用和修改本书内容来创建一个简单游戏。在游戏中，玩家控制一个英雄角色，努力在被敌人抓住前游得尽可能远。

图 [9-1] 展示了该项目运行时的初始启动画面。

![](img/index-234_1.jpg)

第 9 章 ■ 构建你的第一个 2D 游戏

**图 9-1.** *运行 Fish Food 游戏*

项目的操作方式如下：

- **左摇杆（WSAD 键）**：移动英雄角色
- **A 键（K 键）**：发射气泡或开始游戏

本项目的目标如下：

- 体验一个非平凡游戏的完整开发流程
- 体验将游戏玩法描述映射到游戏元素规范
- 迭代并定义非平凡游戏中的所有元素
- 体验为每个游戏元素编写和修改类
- 通过 `GameState` 类整合所有游戏元素以支持实际游戏玩法

构建完整游戏的第一步实际上不是编程，而是设计。

对于 Fish Food 游戏，我们首先明确游戏的完整功能，然后列举游戏中每个元素的功能，包括游戏窗口、环境、英雄、食物、敌人和相机行为。这份完整的游戏规范称为游戏设计文档。该文档应完整描述游戏如何游玩。在开始实际编程之前，确保这份文档处于一致的状态至关重要，因为通过修改描述来改变游戏元素的行为比修改代码容易得多。

第 9 章 ■ 构建你的第一个 2D 游戏

在完成游戏设计的列举之后，创建项目的步骤如下：

1. 构建行为最简单的对象，在本例中是 `BubbleShot` 类。
2. 创建 `Hero` 类来表示玩家将控制的鱼。
3. 修改 `PatrolEnemy` 类，使敌人能够使用精灵表和其他自定义行为。
4. 创建敌人：`JellyFish`、`BlowFish` 和 `FightingFish` 类。


5. 创建 `PatrolEnemySet` 类，以便方便地处理敌人集合。

6. 创建 `FishFood` 类，用于喂养英雄鱼。

7. 创建 `EnvironmentGenerator` 类，用于构建游戏环境。

8. 修改 `GameState` 类，将前述所有元素整合到最终游戏的实现中。

在开始之前，将以下资源添加到你的内容项目中（这些资源可在 `Chapter9\SourceCode\Resources` 文件夹中找到）：

- `Break.xnb`
- `Bubble.xnb`
- `BUBBLE_1.xnb`
- `Chomp.xnb`
- `Eat.xnb`
- `ENEMY_1.xnb`
- `ENEMY_2.xnb`
- `ENEMY_3.xnb`
- `GAMEOVERSCREEN_1.xnb`
- `GROUND_1.xnb`
- `HERO_1.xnb`
- `Hit.xnb`
- `MindMeld.xnb`
- `SEAWEEDSMALL_1.xnb`
- `SEAWEEDTALL_1.xnb`
- `SIGN_1.xnb`
- `SPLASHSCREEN_1.xnb`
- `Stun.xnb`
- `Touch.xnb`
- `WORM_1.xnb`

第 9 章 ■ 构建你的第一个 2D 游戏

### 鱼食游戏设计

在创建或实现一个游戏或原型之前，最好先写下游戏的概念和功能。这份文档随后可以成为你游戏设计文档的基础。在开发游戏时拥有一份设计文档通常很重要，因为它能让你概览游戏对象及其相互之间的交互或行为。这对于较大的项目或有多个团队成员的项目尤其重要。就这个简单游戏项目而言，由于其规模和范围有限，一个简短的基本功能摘要和大纲就足以作为设计文档。

■ **注意** 请参考源代码第 9 章中的 `GameDesignDocTemplate.doc`，了解完整游戏设计文档模板的示例。

#### 游戏功能大纲

*目标与任务*：

- 尽可能游得更远
- 避免被其他鱼抓住
- 通过进食来增加英雄的体型

*游戏机制*：

- 无限向右横向卷轴
- 游得越远，生成的鱼越多，难度也随之增加
- 显示游过的距离和英雄的体型
- 提供开始和结束的启动画面

*环境*：

- 随着摄像机向右平移，重复使用海床和几片海草，生成简单的无限地形
- 每隔固定距离生成一个显示游过距离的标牌

*英雄（玩家控制）*：

- 可以上下左右移动
- 可以发射抛射物来击晕敌人
- 可以改变体型

*食物*：

- 以半随机的时间间隔周期性落向海床
- 英雄可以吃掉食物来增加体型

第 9 章 ■ 构建你的第一个 2D 游戏

*敌人*：

- 水母：可以向各个方向巡逻，触碰时会击晕英雄
- 河豚：垂直方向巡逻，触碰时会减小英雄的体型
- 斗鱼：水平方向巡逻，触碰时会减小英雄的体型，但当英雄体型较大时除外
- 所有敌人在被接近时都会追逐英雄

*摄像机*：

- 将英雄限制在屏幕内
- 当英雄越过屏幕中心时向右平移

你可以从创建最简单的对象开始。上述设计大纲指出，英雄角色可以发射抛射物。抛射物或气泡射击非常基础，其所有行为都继承自基类。

## 创建 `BubbleShot` 类

1. 首先创建一个名为 `BubbleShot` 的新类，使其继承自 `GameObject`。你可能还记得，之前实现的 `GameObject` 类为游戏对象提供了行为。为其大小和速度添加常量变量。初始化适当的变量，并使用提供的气泡图像。

```csharp
public class BubbleShot : GameObject
{
    private const float kBubbleShotWidth = 7f;
    private const float kBubbleShotHeight = 7f;
    private const float kBubbleShotSpeed = 1.8f;

    public BubbleShot(Vector2 position, int facing)
        : base("BUBBLE_1", position,
               new Vector2(kBubbleShotWidth, kBubbleShotHeight), null)
    {
        Speed = kBubbleShotSpeed;
        mVelocityDir = new Vector2(facing, 0);
    }
}
```

2. 现在，只需添加一个函数，利用之前创建的 `Camera` 类来返回 `BubbleShot` 当前是否在屏幕上。

```csharp
public bool IsOnScreen()
{
```

```csharp
// take advantage of the camera window bound check

Camera.CameraWindowCollisionStatus status = Camera.CollidedWithCameraWindow(this);

return (Camera.CameraWindowCollisionStatus.InsideWindow == status);

}
```

## 第 9 章 ■ 构建你的第一个 2D 游戏

### 创建`Hero`类

1. 创建一个名为`Hero`的新类，继承自`SpritePrimitive`。添加以下变量和函数，以使`Hero`具备粒子支持。

```csharp
public class Hero : SpritePrimitive
{
    #region Particle Stuff
    private const float kCollideParticleSize = 4f;
    private const int kCollideParticleLife = 20;
    ParticleSystem mCollisionEffect = new ParticleSystem();
    // to support particle system
    private ParticlePrimitive CreateParticle(Vector2 pos)
    {
        return new ParticlePrimitive(pos, kCollideParticleSize, kCollideParticleLife);
    }
    #endregion
    ...
}
```

2. 接下来，为英雄尺寸、射击间隔、射击偏移位置、英雄眩晕时间以及英雄最大成长尺寸添加以下常量。同时添加以下实例变量。注意，英雄尺寸的访问器也会重新计算尺寸。

```csharp
//Constants
private const float kHeroWidth = 20f;
private const float kTimeBetweenBubbleShot = 1.5f; // number of seconds between shots private const float kBubbleShotOffset = 0.35f * kHeroWidth;
private const float kStunTimer = 1.5f;
private const int kMaxHeroSize = 2;
private float mTimeSinceLastShot = 0;
private float mStunTimer;
private int mHeroCurrentSize;
public int HeroSize
{
    get { return mHeroCurrentSize; }
    set
    {
        mHeroCurrentSize = value;
        this.Size = new Vector2(
            kHeroWidth + kHeroWidth * (mHeroCurrentSize - 1) / 3,
            kHeroWidth + kHeroWidth * (mHeroCurrentSize - 1) / 3);
    }
}
```

3. 现在，为英雄的当前状态创建一个枚举，并为`BubbleShot`添加一个列表和访问器。

```csharp
private enum HeroState
{
    Playing,
    Stunned,
    Unstunnable,
    Lost
}
private HeroState mCurrentHeroState;
private List<BubbleShot> mBubbleShots;
public List<BubbleShot> AllBubbleShots() { return mBubbleShots; }
```

4. 现在，你可以创建一个构造函数来初始化所需的实例变量。记得传入正确的精灵表并将其初始化为起始帧。

```csharp
public Hero(Vector2 position)
    : base("HERO_1", position, new Vector2(kHeroWidth, kHeroWidth), 2, 2, 0)
{
    mHeroCurrentSize = 1;
    mStunTimer = 0;
    mCurrentHeroState = HeroState.Playing;
    mBubbleShots = new List<BubbleShot>();
    mTimeSinceLastShot = kTimeBetweenBubbleShot;
    SetSpriteAnimation(0, 0, 1, 1, 10);
    SpriteCurrentRow = 1;
}
```

5. 对于更新函数，创建一个 switch 语句，根据英雄的当前状态进行更新，如下所示。

```csharp
public void Update(GameTime gameTime, Vector2 delta, bool shootBubbleShot)
{
    switch(mCurrentHeroState)
    {
        case HeroState.Playing:
            UpdatePlayingState(gameTime, delta, shootBubbleShot);
            break;
        case HeroState.Stunned:
            UpdateStunnedState(gameTime);
            break;
        case HeroState.Unstunnable:
            UpdateUnstunnableState(gameTime);
            UpdatePlayingState(gameTime, delta, shootBubbleShot);
            break;
        case HeroState.Lost:
            mCurrentHeroState = HeroState.Lost;
            break;
        default:
            break;
    }
}
```

## 第 9 章 ■ 构建你的第一个 2D 游戏

6. 对于`HeroState.Playing`状态，创建并调用一个函数，该函数：  
   • 将英雄限制在屏幕内  
   • 将玩家输入应用到英雄位置上  
   • 将精灵和`BubbleShot`朝向正确的方向  
   • 更新粒子  
   • 计算射击间隔并在可以时发射泡泡  
   • 更新所有已发射的泡泡

```csharp
public void UpdatePlayingState(GameTime gameTime, Vector2 delta, bool shootBubbleShot)
{
    base.Update();
    // take advantage of the camera window bound check
    BoundObjectToCameraWindow();
    // Player control
    mPosition += delta;
    // Sprite facing direction
    if (delta.X > 0)
        SpriteCurrentRow = 1;
    else if (delta.X < 0)
        SpriteCurrentRow = 0;
    // BubbleShot direction
    int bubbleShotDir = 1;
    if (SpriteCurrentRow == 0)
        bubbleShotDir = -1;
    mCollisionEffect.UpdateParticles();
    float deltaTime = gameTime.ElapsedGameTime.Milliseconds;
    mTimeSinceLastShot += deltaTime / 1000;
```


```csharp
// Can the hero shoot a BubbleShot?
if (mTimeSinceLastShot >= kTimeBetweenBubbleShot)
{
    if (shootBubbleShot)
    {
        BubbleShot j = new BubbleShot(
            new Vector2(Position.X + kBubbleShotOffset * bubbleShotDir,
            Position.Y), bubbleShotDir);
        mBubbleShots.Add(j);
        mTimeSinceLastShot = 0;
        AudioSupport.PlayACue("Bubble");
    }
}

// now update all the BubbleShots out there ...
int count = mBubbleShots.Count;
for (int i = count - 1; i >= 0; i--)
{
    if (!mBubbleShots[i].IsOnScreen())
    {
        // outside now!
        mBubbleShots.RemoveAt(i);
    }
    else
        mBubbleShots[i].Update();
}
```

7. 对于 `HeroState.Stunned`，创建并调用一个实现眩晕定时器的函数。这很容易做到：每次更新时，将经过的时间累加到定时器上。眩晕英雄的效果源于调用此更新函数而非 `UpdatePlayingState()` 函数。

```csharp
public void UpdateStunnedState(GameTime gameTime)
{
    float deltaTime = gameTime.ElapsedGameTime.Milliseconds;
    mStunTimer += deltaTime / 1000;
    if (mStunTimer >= kStunTimer)
    {
        mStunTimer = 0;
        mCurrentHeroState = HeroState.Unstunnable;
    }
}
```

8. 对于 `HeroState.Unstunnable`，创建并调用一个将英雄从眩晕状态转换到游戏状态的函数。此状态是必需的，以确保英雄不会永久眩晕。可以通过复用眩晕定时器来实现，如下列代码所示。

```csharp
public void UpdateUnstunnableState(GameTime gameTime)
{
    float deltaTime = gameTime.ElapsedGameTime.Milliseconds;
    mStunTimer += deltaTime / 1000;
    if (mStunTimer >= kStunTimer)
    {
        mStunTimer = 0;
        mCurrentHeroState = HeroState.Playing;
    }
}
```

> **注意**：上述更新函数使用了 `GameTime` 类型的参数。该参数通过基类的更新函数提供。到目前为止，所有基于时间的计算都使用了更新滴答（即特定动作之间调用更新函数的次数）这一概念。虽然这种方法可行，但并非总是理想，因为每次更新函数调用之间的时间间隔可能不同。`GameTime` 通过提供获取 `ElapsedGameTime` 的能力来弥补更新函数调用之间时长可变的问题，从而精确计算调用间隔时间。有关 `GameTime` 的更多信息，请参阅 [Microsoft.Xna.Framework.GameTime](http://msdn.microsoft.com/library/microsoft.xna.framework.gametime(v=xnagamestudio.40).aspx)。

9. 现在可以通过重写基类的绘制函数来实现 `Draw()`，并绘制英雄、气泡和粒子。

```csharp
public override void Draw()
{
    base.Draw();
    foreach (var j in mBubbleShots)
        j.Draw();
    mCollisionEffect.DrawParticleSystem();
}
```

10. 最后，还需要一些函数来提供简单的功能，例如调整英雄大小、眩晕英雄、检查玩家是否失败以及喂食英雄。

这些函数的实现很直接，如下列代码所示。请记住，当英雄大小小于 1 时，将当前英雄的状态设置为失败（Lost）。

```csharp
public void AdjustSize(int incAdjustment)
{
    if (incAdjustment + HeroSize > kMaxHeroSize)
        return;
    HeroSize += incAdjustment;
    MathHelper.Clamp(HeroSize, 0, 3);
    if (HeroSize <= 0)
    {
        mCurrentHeroState = HeroState.Lost;
    }
}

public void StunHero()
{
    if (mCurrentHeroState != HeroState.Unstunnable && mCurrentHeroState != HeroState.Stunned)
    {
        mCurrentHeroState = HeroState.Stunned;
        AudioSupport.PlayACue("Stun");
        AdjustSize(-1);
    }
}

public bool HasLost()
{
    if (mCurrentHeroState == HeroState.Lost)
        return true;
    else
        return false;
}

public void Feed()
{
    AdjustSize(1);
    AudioSupport.PlayACue("Chomp");
}
```


## 完成英雄角色后，现在可以开始编写敌人的基类。在游戏设计概要中，每个敌人都有自己的巡逻方式；基于这一共性，一个经过大量修改的 `PatrolEnemy` 类可用作基类。修改的广泛性旨在让敌人能够使用精灵表（sprite sheets）及其他自定义行为。由于改动较多，我们将对整个类进行快速分解。

### 修改 `PatrolEnemy` 类

1. 回顾一下，`PatrolEnemy` 类在第 6 章中引入，用于支持半自主行为。首先，我们将 `PatrolEnemy` 类改为继承自 `SpritePrimitive` 类。然后，在 `PatrolState` 枚举中添加一个名为 `StunState` 的新状态。同时创建一个名为 `PatrolType` 的新枚举。

   ```csharp
   public class PatrolEnemy : SpritePrimitive
   {
       protected enum PatrolState
       {
           PatrolState,
           ChaseHero,
           StuntState
       }
       protected enum PatrolType
       {
           FreeRoam,
           LeftRight,
           UpDown
       }
       ...
   }
   ```

2. 现在，添加如下所示的常量和颜色变量，用于跟踪敌人的各种属性，例如速度、仇恨半径和大小。

   第 9 章 ■ 构建你的第一款 2D 游戏

   ```csharp
   // 常量 ...
   private const float kPatrolSpeed = 0.2f;
   private const float kCloseEnough = 20f; // 触发下一个巡逻目标的距离
   private const float kDistToBeginChase = 40f; // 触发敌人追击英雄的距离
   private const int kStateTimer = 60 * 5; // 大约 5 秒
   private const int kStunCycle = kStateTimer / 2; // 常规状态定时器的一半
   private const float kChaseSpeed = 0.3f;
   protected const float kEnemyWidth = 10f;
   protected const int kInitFishSize = 1;
   private Color kPatrolTint = Color.White;
   private Color kChaseTint = Color.OrangeRed;
   private Color kStuntTint = Color.LightCyan;
   ```

3. 现在可以添加用于状态定时器、销毁标志和鱼大小的实例变量及访问器。

   ```csharp
   private Vector2 mTargetPosition; // 我们正在移动的目标位置
   private PatrolState mCurrentState; // 当前状态
   protected PatrolType mCurrentPatrolType; // 当前巡逻类型
   protected EnemyType mCurrentEnemyType;
   protected bool mAllowRotate;
   private int mStateTimer; // 有趣的是，由于速度是“渐变”变化的，无法保证一定能到达 mTargetPosition
                           //（可能最终会绕着目标运动），因此我们设置一个定时器，
                           // 定时器结束后进行状态转换
   private bool mDestoryFlag;
   public bool DestoryFlag { get { return mDestoryFlag; } }
   protected int mFishSize;
   public int FishSize
   {
       get { return mFishSize; }
       set
       {
           mFishSize = value;
           this.Size = new Vector2(mFishSize * kEnemyWidth + kEnemyWidth,
                                   mFishSize * kEnemyWidth + kEnemyWidth);
       }
   }
   ```

   第 9 章 ■ 构建你的第一款 2D 游戏

4. 接下来是构造函数及其参数支持，用于通过基类初始化精灵表，并将变量初始化为默认值，如下代码所示。不要忘记设置精灵表的当前帧和帧速率。此外，许多显示的值将被继承自 `PatrolEnemy` 的类覆盖。

   ```csharp
   public PatrolEnemy(String image, Vector2 position, Vector2 size, int rowCounts, int columnCount, int padding) :
       base(image, position, size, rowCounts, columnCount, padding)
   {
       // 使更新状态总是切换到一个新状态
       mTargetPosition = Position = Vector2.Zero;
       Velocity = Vector2.UnitY;
       mTintColor = kPatrolTint;
       mCurrentPatrolType = PatrolType.FreeRoam;
       Position = RandomPosition(true);
       mDestoryFlag = false;
       mAllowRotate = false;
       SetSpriteAnimation(0, 0, 1, 1, 10);
       FishSize = kInitFishSize;
       mCurrentEnemyType = EnemyType.BlowFish;
   }
   ```

   第 9 章 ■ 构建你的第一款 2D 游戏

5. 现在可以实现更新函数。在该函数中，执行常见操作，例如更新位置、速度，以及当敌人未被击晕时更新敌人的面向方向。此外，使用 switch 语句调用敌人巡逻和追击英雄时的更新函数。

   ```csharp
   public bool UpdatePatrol(Hero hero, out Vector2 caughtPos)
   {
   ```

