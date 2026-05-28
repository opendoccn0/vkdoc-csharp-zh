# 第 9 章 ■ 构建你的首个 2D 游戏

## 创建 `FishFood` 类

1. 首先新建一个名为 `FishFood` 的类，继承自 `SpritePrimitive`。添加一个食物尺寸的常量，以及一个用于跟踪食物移动状态的 `bool` 标志。

```csharp
public class FishFood : SpritePrimitive
{
    private const float kFoodSize = 8;
    private bool mCanMove;
    ...
}
```

2. 现在添加构造函数，将必要变量初始化为下列值。使用提供的蠕虫精灵表。记得设置精灵动画的起始帧和计时器。

```csharp
public FishFood() :
    base("WORM_1", Vector2.Zero, new Vector2(kFoodSize, kFoodSize), 2, 1, 0)
{
    Position = RandomPosition(true);
    SetSpriteAnimation(0, 0, 1, 1, 10);
    mCanMove = true;
    Speed = 0.2f;
}
```

3. 接下来，创建它的 `Update()` 函数。在每次更新中，首先检查食物是否从屏幕右侧进入了摄像机视野。如果是，则施加向下方向的移动。然后，检查食物是否已从屏幕左侧离开。如果是，则将其移动到视野外的新位置。`Update()` 函数的最后一部分是检查碰撞。如果与英雄碰撞，则喂养英雄并在视野外重新生成食物。如果与海床或海草碰撞，则只需停止其移动。

```csharp
public void Update(Hero hero, List<Platform> floor, List<Platform> seaweed)
{
    if (Camera.CameraWindowUpperRightPosition.X > PositionX && mCanMove)
    {
        VelocityDirection = new Vector2(0, -1);
        Speed = 0.2f;
        base.Update();
    }
    if (Camera.CameraWindowUpperLeftPosition.X > PositionX)
    {
        Position = RandomPosition(true);
        mCanMove = true;
    }
    Vector2 vec;
    if (hero.PixelTouches(this, out vec))
    {
        Stop();
        hero.Feed();
        Position = RandomPosition(true);
        mCanMove = true;
    }
    for (int i = 0; i < floor.Count; i++)
    {
        if (floor[i].PixelTouches(this, out vec))
        {
            Stop();
        }
    }
    for (int i = 0; i < seaweed.Count; i++)
    {
        if (seaweed[i].PixelTouches(this, out vec))
        {
            Stop();
        }
    }
}
```

4. 添加一个函数，用于计算在视野外生成食物的随机位置。该函数类似于你在巡逻敌人类中创建的随机位置函数，区别在于由于你希望食物从屏幕顶部下落，Y 坐标始终设置为摄像机的最大 Y 值。

```csharp
private Vector2 RandomPosition(bool offCamera)
{
    Vector2 position;
    float posX = (float)Game1.sRan.NextDouble() * Camera.Width * 0.80f + Camera.Width *
        0.10f;
    float posY = Camera.CameraWindowUpperRightPosition.Y;
    if (offCamera)
        posX += Camera.CameraWindowUpperRightPosition.X + Camera.Width * 2;
    position = new Vector2(posX, posY);
    return position;
}
```

5. 最后需要的函数是 `Stop()` 函数；它只是禁止食物移动，直到在其他地方重新启用。

```csharp
private void Stop()
{
    mCanMove = false;
    Velocity = Vector2.Zero;
    Speed = 0;
}
```

创建完游戏中的所有对象后，现在需要一种方法来构建环境并在其中填充敌人。在游戏大纲中，指出环境将是无限延伸的。无限的概念乍一看可能令人生畏；然而在这样一个简单的游戏中，它可以相当容易地实现。

到目前为止，我们已经实现了英雄的自保机制（`BubbleShot`）、`Hero`、敌人行为（`PatrolEnemy`）、敌人（`JellyFish`、`BlowFish` 和 `FightingFish`）、敌人的集合集（`PatrolEnemySet`）以及英雄的食物（`FishFood`）。我们只需要定义背景（`EnvironmentGenerator`）和游戏逻辑（`GameState`）来将这些类整合在一起。

## 创建 `EnvironmentGenerator` 类

1. 首先创建一个名为 `EnvironmentGenerator` 的类。添加用于地面以及小型和高大海草的 `Platform` 对象列表。另外，添加用于指示牌、敌人和食物的变量。最后，创建如下代码所示的常量。

```csharp
public class EnvironmentGenerator
{
    private List<Platform> mTheFloorSet;
    private List<Platform> mTheSeaweedTallSet;
    private List<Platform> mTheSeaweedSmallSet;
    private Platform mTheSign;
    private PatrolEnemySet mEnemies;
    private FishFood mFishFood;
    private int mOffsetCounter;
    private const int kSectionSize = 800;
    private const int kFloorAndRoofSize = 40;
    private const int kSignSize = 30;
    private const int kInitialSignPosX = 100;
    private const int kSignUnitScaler = 20;
    ...
}
```

2. 现在创建一个构造函数，负责将环境设置为其初始状态。你可以通过创建地面、海草、敌人、标志和食物来实现这一点。注意，地面铺设在屏幕底部，五个高大和矮小的海草随机散布在地面上。

## 第 9 章 ■ 构建你的第一个 2D 游戏

```csharp
public void InitializeEnvironment()
{
    Camera.SetCameraWindow(Vector2.Zero, 300);
    mOffsetCounter = -20;
    mTheFloorSet = new List<Platform>();
    mTheSeaweedTallSet = new List<Platform>();
    mTheSeaweedSmallSet = new List<Platform>();
    mEnemies = new PatrolEnemySet();
    for (int i = 0; i < kSectionSize / kFloorAndRoofSize; i++)
    {
        mOffsetCounter += kFloorAndRoofSize;
        mTheFloorSet.Add(new Platform("GROUND_1",
            new Vector2(mOffsetCounter, 20),
            new Vector2(kFloorAndRoofSize, kFloorAndRoofSize)));
    }
    mTheSign = new Platform("SIGN_1",
        new Vector2(kInitialSignPosX, kFloorAndRoofSize / 2 + kSignSize / 2),
        new Vector2(kSignSize, kSignSize));
    float randNum;
    for (int i = 0; i < 5; i++)
    {
        randNum = (float)Game1.sRan.NextDouble() *
            mTheFloorSet[mTheFloorSet.Count - 1].PositionX + kInitialSignPosX * 2;
        mTheSeaweedTallSet.Add(new Platform("SEAWEEDTALL_1",
            new Vector2(randNum, kFloorAndRoofSize),
            new Vector2(kFloorAndRoofSize / 1.5f, kFloorAndRoofSize * 1.5f)));
    }
    for (int i = 0; i < 5; i++)
    {
        randNum = (float)Game1.sRan.NextDouble() *
            mTheFloorSet[mTheFloorSet.Count - 1].PositionX;
        mTheSeaweedSmallSet.Add(new Platform("SEAWEEDSMALL_1",
            new Vector2(randNum, kFloorAndRoofSize / 2 - 5),
            new Vector2(kFloorAndRoofSize / 2, kFloorAndRoofSize / 2)));
    }
    mFishFood = new FishFood();
}
```

现在你可以创建一个更新函数来支持地形的无限再生。

实现方式有多种，但最直接的方法之一就是将移出相机左侧的物体简单地替换到屏幕右侧的新离屏位置。地面的长度大于相机的宽度，当相机的右侧到达最后一个地面区块时，整个地面数组会向前移动。由于所有地面区块完全相同，这样做不会产生任何明显的瑕疵。最后，标志会沿着海底以不同的间隔重新放置。

```csharp
public void Update(Hero theHero)
{
    mFishFood.Update(theHero, mTheFloorSet, mTheSeaweedTallSet);
    mEnemies.UpdateSet(theHero);
    if (Camera.CameraWindowLowerRightPosition.X > mTheFloorSet[mTheFloorSet.Count - 1].Position.X)
    {
        for (int i = 0; i < mTheFloorSet.Count; i++)
        {
            mTheFloorSet[i].PositionX += kFloorAndRoofSize * 10;
        }
        float randNum;
        for (int i = 0; i < mTheSeaweedTallSet.Count; i++)
        {
            if (mTheSeaweedTallSet[i].PositionX < Camera.CameraWindowLowerLeftPosition.X - mTheSeaweedTallSet[i].Width)
            {
                randNum = (float)Game1.sRan.NextDouble() * kSectionSize / 2 + Camera.CameraWindowLowerRightPosition.X;
                mTheSeaweedTallSet[i].PositionX = randNum;
            }
        }
        for (int i = 0; i < mTheSeaweedSmallSet.Count; i++)
        {
            if (mTheSeaweedSmallSet[i].PositionX < Camera.CameraWindowLowerLeftPosition.X - mTheSeaweedTallSet[i].Width)
            {
                randNum = (float)Game1.sRan.NextDouble() * kSectionSize / 2 + Camera.CameraWindowLowerRightPosition.X;
                mTheSeaweedSmallSet[i].PositionX = randNum;
            }
        }
    }
    if ((Camera.CameraWindowLowerLeftPosition.X - mTheSign.Width) > mTheSign.PositionX)
    {
        if (mTheSign.PositionX == kInitialSignPosX)
            mTheSign.PositionX = 0;
        mTheSign.PositionX += 500;
    }
}
```

现在你可以创建绘制函数。这只需要调用该环境对象每个成员的 `Draw()` 方法，包括敌人和食物的。此外，注意标志的位置是通过其标签打印出来的。

```csharp
public void Draw()
{
    for (int i = 0; i < mTheFloorSet.Count; i++)
        mTheFloorSet[i].Draw();
    mTheSign.Draw();
    String msg = (mTheSign.Position.X / 20).ToString() + "m";
    FontSupport.PrintStatusAt(mTheSign.Position, msg, Color.Black);
    for (int i = 0; i < mTheSeaweedTallSet.Count; i++)
        mTheSeaweedTallSet[i].Draw();
    for (int i = 0; i < mTheSeaweedSmallSet.Count; i++)
        mTheSeaweedSmallSet[i].Draw();
    mEnemies.DrawSet();
    mFishFood.Draw();
}
```

现在游戏所需的所有对象都已创建完毕，是时候修改`GameState`来使用它们了。游戏状态将处理控制逻辑、平移相机以及游戏屏幕之间的切换。

### 修改`GameState`类

1. 首先为`GameState`对象的三种不同状态添加枚举。然后，为启动画面、环境生成器、主角和已行进距离添加实例变量。

# 第 9 章 ■ 构建你的第一个 2D 游戏

## GameState 类定义

```csharp
public class GameState
{
    public enum GameStates
    {
        StartScreen,
        Playing,
        Dead
    }

    private int mDistantTraveled = 0;
    private GameStates mCurrentGameState;
    private TexturedPrimitive mSplashScreen;
    private TexturedPrimitive mGameOverScreen;
    private EnvironmentGenerator mEnvironment;
    private Hero mHero;
    ...
}
```

## 构造函数与初始化

接下来，在构造函数中，将当前游戏状态设置为`StartScreen`，启动背景音乐，并初始化开始菜单。在开始菜单的初始化中，将启动画面的尺寸设置为相机的视野，并通知用户如何开始游戏。

```csharp
public GameState()
{
    mCurrentGameState = GameStates.StartScreen;
    AudioSupport.PlayBackgroundAudio("Mind_Meld", 0.5f);
    InitializeStartMenu();
}
```

### InitializeStartMenu 函数

```csharp
public void InitializeStartMenu()
{
    float centerX = Camera.CameraWindowUpperRightPosition.X - Camera.Width/2;
    float centerY = Camera.CameraWindowUpperRightPosition.Y- Camera.Height/2;
    mSplashScreen = new TexturedPrimitive("SPLASHSCREEN_1",
        new Vector2(centerX, centerY), new Vector2(Camera.Width, Camera.Height));
    String msg = "Press the 'K' key to start.";
    mSplashScreen.Label = msg;
    mSplashScreen.LabelColor = Color.Black;
}
```

## 游戏玩法与游戏结束画面初始化

接下来，创建初始化游戏玩法与游戏结束画面的函数。当初始化游戏玩法时，只需实例化主角和环境。当初始化游戏结束画面时，实例化游戏结束启动画面，并通知玩家他们已经行进了多远。

### InitializeGamePlay 与 InitializeGameOverScreen 函数

```csharp
public void InitializeGamePlay()
{
    mHero = new Hero(new Vector2(20f, 30f));
    mEnvironment = new EnvironmentGenerator();
}

public void InitializeGameOverScreen()
{
    float centerX = Camera.CameraWindowUpperRightPosition.X - Camera.Width/2;
    float centerY = Camera.CameraWindowUpperRightPosition.Y- Camera.Height/2;
    mGameOverScreen = new TexturedPrimitive("GAMEOVERSCREEN_1",
        new Vector2(centerX, centerY),
        new Vector2(Camera.Width, Camera.Height));
    String msg = mDistantTraveled + "m traveled. Press the 'K' key to try agian.";
    mGameOverScreen.Label = msg;
    mGameOverScreen.LabelColor = Color.Black;
}
```

## UpdateGame 函数

现在创建一个更新函数，根据游戏的当前状态来更新游戏。

```csharp
public void UpdateGame(GameTime gameTime)
{
    switch(mCurrentGameState)
    {
        case GameStates.StartScreen:
            UpdateStartScreen();
            break;
        case GameStates.Playing:
            UpdateGamePlay(gameTime);
            break;
        case GameStates.Dead:
            UpdateGameOverScreen();
            break;
    }
}
```

### UpdateStartScreen 函数

对于`UpdateStartScreen()`函数，轮询 A 按钮是否被按下。如果是，则更改当前游戏状态并初始化游戏玩法。

```csharp
public void UpdateStartScreen()
{
    if (InputWrapper.Buttons.A == ButtonState.Pressed)
    {
        mSplashScreen = null;
        mCurrentGameState = GameStates.Playing;
        InitializeGamePlay();
    }
}
```

### UpdateGameOverScreen 函数

`UpdateGameOverScreen()`函数的行为本质上与`UpdateStartScreen()`函数类似。实际上，可以很容易地从它们中提取另一个函数以减少冗余。

```csharp
public void UpdateGameOverScreen()
{
    if (InputWrapper.Buttons.A == ButtonState.Pressed)
    {
        mGameOverScreen = null;
        mCurrentGameState = GameStates.Playing;
        InitializeGamePlay();
    }
}
```

### UpdateGamePlay 函数

对于`UpdateGamePlay()`函数：

• 记录已行进距离

• 检查主角是否失败