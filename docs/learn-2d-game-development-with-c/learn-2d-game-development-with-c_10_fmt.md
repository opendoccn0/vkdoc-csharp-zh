# 第 9 章 ■ 构建你的第一个 2D 游戏

```csharp
bool caught = false;

caughtPos = Vector2.Zero;

mStateTimer--;

// perform operation common to all states ...

if (mCurrentState != PatrolState.StuntState)
{
    base.Update();
    Vector2 toHero = hero.Position - Position;
    toHero.Normalize();
    Vector2 toTarget = mTargetPosition - Position;
    float distToTarget = toTarget.Length();
    toTarget /= distToTarget; // this is the same as normalization
    ComputeNewDirection(toTarget, toHero);
    switch (mCurrentState)
    {
        case PatrolState.PatrolState:
            UpdatePatrolState(hero, distToTarget);
            break;
        case PatrolState.ChaseHero:
            caught = UpdateChaseHeroState(hero, distToTarget, out caughtPos);
            break;
    }
}
else
{
    UpdateStuntState(hero);
}

return caught;
}
```

## a. 创建 `UpdatePatrolState()` 函数

该函数根据敌人的 `PatrolType` 更新其状态。如果已到达目标点或状态计时器到期，可以看到会根据 `PatrolType` 调用不同的目标生成函数。此外，还需要检查敌人是否应追逐英雄。

```csharp
private void UpdatePatrolState(GameObject hero, float distToTarget)
{
    if ((mStateTimer < 0) || (distToTarget < kCloseEnough))
    {
        switch (mCurrentPatrolType)
        {
            case PatrolType.FreeRoam:
                RandomNextTarget();
                break;
            case PatrolType.LeftRight:
                GenerateLeftRightTarget();
                break;
            case PatrolType.UpDown:
                GenerateUpDownTarget();
                break;
        }
    }
    DetectHero(hero); // check if we should transit to ChaseHero
}
```

## b. 创建 `UpdateChaseHeroState()` 函数

该函数处理敌人与英雄碰撞时的反应。可以看到，根据敌人类型的不同，会有不同的反应。对于 `BlowFish`，英雄尺寸减小且 `BlowFish` 被摧毁；对于 `JellyFish`，英雄被眩晕；对于 `FightingFish`，则进行大小比较，要么英雄吃掉 `FightingFish`，要么相反。另外，如果状态计时器到期且鱼未被捕获，则选择一个新的随机目标。

```csharp
private bool UpdateChaseHeroState(Hero hero, float distToHero, out Vector2 pos)
{
    bool caught = false;
    caught = PixelTouches(hero, out pos);
    mTargetPosition = hero.Position;
    if (caught)
    {
        switch (mCurrentEnemyType)
        {
            case EnemyType.BlowFish:
                hero.AdjustSize(-1);
                this.FishSize--;
                this.mDestoryFlag = true;
                break;
            case EnemyType.JellyFish:
                hero.StunHero();
                break;
            case EnemyType.FightingFish:
                if (hero.HeroSize > this.FishSize)
                {
                    this.FishSize--;
                    this.mDestoryFlag = true;
                    hero.Feed();
                }
                else if (hero.HeroSize <= this.FishSize)
                {
                    this.FishSize--;
                    this.mDestoryFlag = true;
                    hero.AdjustSize(-1);
                }
                break;
            default:
                break;
        }
    }
    else if (mStateTimer < 0)
        RandomNextTarget();
    return caught;
}
```

## c. 创建 `UpdateStuntState()` 函数

在 `UpdateStuntState()` 函数中，只需等待状态计时器到期，然后转换到追逐状态。

```csharp
private void UpdateStuntState(Hero hero)
{
    if (mStateTimer < 0)
        SetToChaseState(hero);
}
```

## 6. 添加用于状态切换的函数

这些函数只修改敌人的当前色调颜色、播放音频提示并设置当前状态。

```csharp
public void SetToStuntState()
{
    mTintColor = kStuntTint;
    mStateTimer = kStunCycle;
    mCurrentState = PatrolState.StuntState;
    AudioSupport.PlayACue("Stun");
}
```

## 7. 创建检测英雄的函数

创建一个简单的函数，用于检测英雄是否处于追逐距离内。如果是，则改变敌人的状态。

```csharp
private void DetectHero(GameObject hero)
{
    Vector2 toHero = hero.Position - Position;
    if (toHero.Length() < kDistToBeginChase)
        SetToChaseState(hero);
}
```

## 8. `ComputeNewSpeedAndResetTimer()` 函数

`ComputeNewSpeedAndResetTimer()` 函数与之前的巡逻敌人版本保持不变。

```csharp
private void ComputeNewSpeedAndResetTimer()
{
    Speed = kPatrolSpeed * (0.8f + (float)(0.4 * Game1.sRan.NextDouble()));
    // speed: ranges between 80% to 120
    mStateTimer = (int)(kStateTimer * (0.8f + (float)(0.6 * Game1.sRan.NextDouble())));
}
```

# 第 9 章 构建你的第一个 2D 游戏

## 9. `ComputeNewDirection()` 函数

在 `ComputeNewDirection()` 函数中，由于游戏的横向卷轴特性，如果允许敌人完全旋转，它们的面部会看起来很奇怪。为了避免这种情况，新增了一种情况，只允许敌人根据其朝向向左或向右看。这是通过利用精灵表（sprite sheet）实现的。对于像水母这样没有面部的敌人，现有代码仍然有效。

```csharp
private void ComputeNewDirection(Vector2 toTarget, Vector2 toHero)
{
    if (mAllowRotate)
    {
        // figure out if we should continue to adjust our direction ...
        double cosTheta = Vector2.Dot(toTarget, FrontDirection);
        float theta = (float)Math.Acos(cosTheta);
        if (theta > float.Epsilon)
        {
            Vector3 frontDir3 = new Vector3(FrontDirection, 0f);
            Vector3 toTarget3 = new Vector3(toTarget, 0f);
            Vector3 zDir = Vector3.Cross(frontDir3, toTarget3);
            RotateAngleInRadian -= Math.Sign(zDir.Z) * 0.03f * theta;
            // rotate 5% at a time towards final direction
            VelocityDirection = FrontDirection;
        }
    }
    else
    {
        VelocityDirection = toTarget;
        if (VelocityDirection.X > 0)
            SpriteCurrentRow = 1;
        else if (VelocityDirection.X < 0)
            SpriteCurrentRow = 0;
    }
}
```

## 10. 生成新的随机目标

下一组函数都与生成新的随机目标有关。在之前的 `PatrolEnemy` 版本中，你实现了 `RandomNextTarget()`，除了增加改变敌人色调颜色的功能外，该函数基本保持不变。然而，新增了该概念的两种变体：一种垂直生成目标，另一种水平生成目标。在这些函数中，如果你检查下面的代码，你会注意到引用了摄像机，以便让巡逻目标保持在屏幕上，除了向左和向右巡逻的情况。

```csharp
private void RandomNextTarget()
{
    mStateTimer = kStateTimer;
    mCurrentState = PatrolState.PatrolState;
    mTintColor = kPatrolTint;
    // Generate a random begin state
    double initState = Game1.sRan.NextDouble();
    ...
    ComputeNewSpeedAndResetTimer();
}

private void GenerateUpDownTarget()
{
    mStateTimer = kStateTimer;
    mCurrentState = PatrolState.PatrolState;
    mTintColor = kPatrolTint;
    float posY;
    float distToTopOfScreen = Camera.CameraWindowUpperLeftPosition.Y - PositionY;
    float distToBottomOfScreen = PositionY - Camera.CameraWindowLowerLeftPosition.Y;
    if (distToTopOfScreen >= distToBottomOfScreen)
    {
        posY = (float)Game1.sRan.NextDouble() *
            distToTopOfScreen / 2 * 0.80f + PositionY + distToTopOfScreen / 2;
    }
    else
    {
        posY = (float)Game1.sRan.NextDouble() *
            -distToBottomOfScreen / 2 * 0.80f + PositionY - distToBottomOfScreen / 2;
    }
    mTargetPosition = new Vector2(PositionX, posY);
    ComputeNewSpeedAndResetTimer();
}

private void GenerateLeftRightTarget()
{
    mStateTimer = kStateTimer;
    mCurrentState = PatrolState.PatrolState;
    mTintColor = kPatrolTint;
    float posX;
    if (Velocity.X <= 0)
    {
        posX = (float)Game1.sRan.NextDouble() * Camera.Width / 2 + PositionX;
    }
    else
    {
        posX = (float)Game1.sRan.NextDouble() * -Camera.Width / 2 + PositionX;
    }
    mTargetPosition = new Vector2(posX, PositionY);
    ComputeNewSpeedAndResetTimer();
}
```

## 11. `ComputePoint()` 函数

`ComputePoint()` 函数确保敌人可以在屏幕外生成目标。你会注意到 Y 值始终在摄像机边界内，而 X 值则根据敌人的位置而变化。

```csharp
private const float sBorderRange = 0.55f;
private Vector2 ComputePoint(double xOffset, double yOffset)
{
    Vector2 min = new Vector2(PositionX - Camera.Width / 2,
        Camera.CameraWindowLowerLeftPosition.Y);
    Vector2 max = new Vector2(PositionX + Camera.Width / 2,
        Camera.CameraWindowUpperLeftPosition.Y);
    Vector2 size = max - min;
    float x = min.X + size.X * (float)(xOffset + (sBorderRange * Game1.sRan.NextDouble()));
    float y = min.Y + size.Y * (float)(yOffset + (sBorderRange * Game1.sRan.NextDouble()));
    return new Vector2(x, y);
}
```

## 12. 随机位置函数

随机位置函数几乎都没有变化，或者变化很小。如下代码所示。

```csharp
const float kMinOffset = -0.05f;
private Vector2 RandomBottomRightPosition()
{
    return ComputePoint(0.5, kMinOffset);
}
...
```

## 13. 生成摄像机视野外的随机位置

最后一个需要实现的函数用于生成摄像机视野外用于生成敌人的随机位置。这很容易实现：先获取摄像机视野内的随机位置，再将该位置向右偏移。

# 第 9 章 构建你的第一个 2D 游戏

```csharp
public Vector2 RandomPosition(bool offCamera)
{
    Vector2 position;
    float posX = (float)Game1.sRan.NextDouble() * Camera.Width * 0.80f
                 + Camera.Width * 0.10f;
    float posY = (float)Game1.sRan.NextDouble() * Camera.Height * 0.80f
                 + Camera.Height * 0.10f;

    if (offCamera)
        posX += Camera.CameraWindowUpperRightPosition.X;
    position = new Vector2(posX, posY);
    return position;
}
```

现在，`PatrolEnemy`类已被修改为支持多种行为，它可以作为游戏中敌人类型的基类。在之前定义的游戏设计大纲中，有三种敌人类型，每种都有自己的行为。现在只需改变`PatrolEnemy`类中定义的`mCurrentEnemyType`变量的值，就可以轻松表示这三种敌人类型。

## 创建 `JellyFish`、`BlowFish` 和 `FightingFish` 类

1.  首先创建一个继承自`PatrolEnemy`的新类`JellyFish`。初始化以下变量以赋予`JellyFish`所需的行为。记得通过调用基类构造函数来使用正确的精灵表图像和对应设置。该精灵表包含两个精灵，因此行数设为 2，列数设为 1。

```csharp
public class JellyFish : PatrolEnemy
{
    public JellyFish() :
        base("ENEMY_3", Vector2.Zero,
            new Vector2(kInitFishSize * kEnemyWidth + kEnemyWidth,
                kInitFishSize * kEnemyWidth + kEnemyWidth), 2, 1, 0)
    {
        mAllowRotate = true;
        mInitFrontDir = Vector2.UnitY;
        mCurrentPatrolType = PatrolType.FreeRoam;
        FishSize = kInitFishSize;
        mCurrentEnemyType = EnemyType.JellyFish;
    }
}
```

2.  现在创建一个继承自`PatrolEnemy`的新类`BlowFish`。将其行为变量初始化为以下值。记得使用`BlowFish`的精灵表。注意在基类构造函数中，列数现在设为 2，因为`BlowFish`的精灵表包含四个精灵。

```csharp
public class BlowFish : PatrolEnemy
{
    public BlowFish() :
        base("ENEMY_1", Vector2.Zero,
            new Vector2(kInitFishSize * kEnemyWidth + kEnemyWidth,
                kInitFishSize * kEnemyWidth + kEnemyWidth), 2, 2, 0)
    {
        mAllowRotate = false;
        mInitFrontDir = Vector2.UnitX;
        mCurrentPatrolType = PatrolType.UpDown;
        FishSize = kInitFishSize;
        mCurrentEnemyType = EnemyType.BlowFish;
    }
}
```

3.  最后，创建一个继承自`PatrolEnemy`的新类`FightingFish`。将其行为初始化为以下值，并将正确的精灵表传递给基类构造函数。

```csharp
public class FightingFish : PatrolEnemy
{
    public FightingFish() :
        base("ENEMY_2", Vector2.Zero,
            new Vector2(kInitFishSize * kEnemyWidth + kEnemyWidth,
                kInitFishSize * kEnemyWidth + kEnemyWidth), 2, 2, 0)
    {
        mAllowRotate = false;
        mInitFrontDir = Vector2.UnitX;
        mCurrentPatrolType = PatrolType.LeftRight;
        FishSize = kInitFishSize;
        mCurrentEnemyType = EnemyType.FightingFish;
    }
}
```

现在所有敌人类型都已创建完毕，接下来可以实现在敌人创建和销毁时进行管理的类。与之前项目中的做法类似，通过创建一个包含敌人集合的类来实现。这种将对象组合成更复杂对象的概念在面向对象编程中称为组合。

## 创建 `PatrolEnemySet` 类

1.  创建一个名为`PatrolEnemySet`的新类。与`Hero`类似，添加用于支持粒子效果的静态变量和函数。然后添加一个常量，表示初始生成的敌人数量。最后，添加一个用于存放所有敌人的列表，以及一个间隔距离，用于控制新敌人的添加频率。

```csharp
public enum EnemyType
{
    BlowFish = 0,
    JellyFish = 1,
    FightingFish = 2
}

public class PatrolEnemySet
{
    #region Particles
    private const float kCollideParticleSize = 3f;
    private const int kCollideParticleLife = 80;

    private static ParticleSystem sCollisionEffect = new ParticleSystem();

    // 支持粒子系统
    static private ParticlePrimitive CreateRedParticle(Vector2 pos)
    {
        return new ParticlePrimitive(pos, kCollideParticleSize, kCollideParticleLife);
    }

    static private ParticlePrimitive CreateDarkParticle(Vector2 pos)
    {
        return new DarkParticlePrimitive(pos,
            kCollideParticleSize, kCollideParticleLife);
    }

    #endregion

    private List<PatrolEnemy> mTheSet = new List<PatrolEnemy>();
    private float mAddEnemyDistance = 100f;

    // 常量
    private const int kNumEnemies = 5;

    ...
}
```

**注意**：在`PatrolEnemySet`上方添加了一个名为`EnemyType`的枚举；这是为了在命名空间范围内提供对该类型的访问。另外请注意，每个类型都关联了一个不同的整数。

2.  接下来，在构造函数中，只需调用`SpawnRandomPatrolEnemy()`创建敌人，并将它们添加到集合中。

```csharp
public PatrolEnemySet()
{
    // 创建多个敌人...
    for (int i = 0; i < kNumEnemies; i++)
    {
        PatrolEnemy e = SpawnRandomPatrolEnemy();
        mTheSet.Add(e);
    }
}
```

3.  现在创建`SpawnRandomPatrolEnemy()`函数。你可以轻松地通过获取一个随机数，并根据其值实例化对应的敌人类型来实现。

```csharp
public PatrolEnemy SpawnRandomPatrolEnemy()
{
    int randNum = (int)(Game1.sRan.NextDouble() * 3);
    PatrolEnemy enemy = null;
    switch (randNum)
    {
        case (int)EnemyType.BlowFish:
            enemy = new BlowFish();
            break;
        case (int)EnemyType.JellyFish:
            enemy = new JellyFish();
            break;
        case (int)EnemyType.FightingFish:
            enemy = new FightingFish();
            break;
        default:
            break;
    }
    return enemy;
}
```

## 4. 创建更新函数

现在创建更新函数。在其中，首先计算是否应该添加额外的敌人，然后移除已摧毁的敌人、重生新敌人、更新现有敌人，并检查与英雄射出的气泡的碰撞。最后，记得更新粒子并重生摄像机视野外的敌人。

```csharp
public int UpdateSet(Hero hero)
{
    int count = 0;
    Vector2 touchPos;

    // 在 100 米处添加一个敌人，之后每 50 米添加一个
    // 是否应该添加额外的敌人？
    if (hero.PositionX / 20 > mAddEnemyDistance)
    {
        PatrolEnemy e = SpawnRandomPatrolEnemy();
        mTheSet.Add(e);
        mAddEnemyDistance += 50;
    }

    // 摧毁并重生，更新并与气泡碰撞
    for (int i = mTheSet.Count - 1; i >= 0; i--)
    {
        if (mTheSet[i].DestoryFlag)
        {
            mTheSet.Remove(mTheSet[i]);
            mTheSet.Add(SpawnRandomPatrolEnemy());
            continue;
        }

        if (mTheSet[i].UpdatePatrol(hero, out touchPos))
        {
            sCollisionEffect.AddEmitterAt(CreateRedParticle, touchPos);
            count++;
        }

        List<BubbleShot> allBubbleShots = hero.AllBubbleShots();
        int numBubbleShots = allBubbleShots.Count;
        for (int j = numBubbleShots - 1; j >= 0; j--)
        {
            if (allBubbleShots[j].PixelTouches(mTheSet[i], out touchPos))
            {
                mTheSet[i].SetToStuntState();
                allBubbleShots.RemoveAt(j);
                sCollisionEffect.AddEmitterAt(CreateRedParticle, touchPos);
            }
        }
    }

    sCollisionEffect.UpdateParticles();
    RespawnEnemies();
    return count;
}
```

## 5. 创建重生函数

创建一个函数来重生那些移出摄像机左侧的敌人。通过检查敌人的 X 坐标与摄像机左侧位置即可轻松实现。

```csharp
// 重生移出摄像机左侧的敌人
public void RespawnEnemies()
{
    for (int i = mTheSet.Count - 1; i >= 0; i--)
    {
        if (mTheSet[i].PositionX < (Camera.CameraWindowLowerLeftPosition.X - mTheSet[i].Width))
        {
            mTheSet.Remove(mTheSet[i]);
            mTheSet.Add(SpawnRandomPatrolEnemy());
        }
    }
}
```

## 6. 创建绘制函数

最后，创建绘制函数来绘制每个敌人以及粒子。

```csharp
public void DrawSet()
{
    foreach (var e in mTheSet)
        e.Draw();
    sCollisionEffect.DrawParticleSystem();
}
```

现在三种敌人类型都已创建完毕，最后一个需要的交互对象是食物。设计说明指出，食物可以被英雄鱼吃掉，并且会周期性地从屏幕顶部掉落。这种行为类似于第 5 章中的简单物理项目，你只需要对物体施加一个向下的垂直速度即可。