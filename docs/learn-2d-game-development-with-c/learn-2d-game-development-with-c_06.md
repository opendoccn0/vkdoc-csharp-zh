# 第 5 章 ■ 像素级精确碰撞

**注意** 在 C# 中，关键字 `out` 用作参数修饰符，表示参数通过引用传递。这与参数修饰符 `ref` 类似；不过，`out` 参数不需要事先初始化。

b. 在函数内部，首先检查两个图元的边界是否重叠。

如果不重叠，可以返回 `false`。但是，当图元边界重叠时，就需要检查纹理像素是否重叠。为此，创建 `while` 循环遍历图像中的每个像素，将每个像素变换到相机空间。然后确保所检查的像素不是透明的，并测试它是否与另一个图像发生碰撞。下面的代码展示了这一过程的示例。

注意，代码中会检查返回的像素索引是否在图像的边界内。

```
bool touches = PrimitivesTouches(otherPrim);

collidePoint = Position;

if (touches)
{
    bool pixelTouch = false;
    int i=0;
    while ( (!pixelTouch) && (i<mImage.Width) )
    {
        int j = 0;
        while ( (!pixelTouch) && (j<mImage.Height) )
        {
            collidePoint = IndexToCameraPosition(i, j);
            Color myColor = GetColor(i, j);
            if (myColor.A > 0)
            {
                Vector2 otherIndex =
                    otherPrim.CameraPositionToIndex(collidePoint);
                int xMin = (int)otherIndex.X;
                int yMin = (int)otherIndex.Y;
                if ((xMin >= 0) && (xMin < otherPrim.mImage.Width) &&
                    (yMin >= 0) && (yMin < otherPrim.mImage.Height))
                {
                    pixelTouch = (otherPrim.GetColor(xMin, yMin).A > 0);
                }
            }
            j++;
        }
        i++;
    }
    touches = pixelTouch;
}
return touches;
```

7. 最后，需要更新 `PrimitivesTouches()` 函数，使其执行简单的边界检查：

```
public bool PrimitivesTouches(TexturedPrimitive otherPrim)
{
    Vector2 myMin = MinBound;
    Vector2 myMax = MaxBound;
    Vector2 otherMin = otherPrim.MinBound;
    Vector2 otherMax = otherPrim.MaxBound;
    return
        ((myMin.X < otherMax.X) && (myMax.X > otherMin.X) &&
         (myMin.Y < otherMax.Y) && (myMax.Y > otherMin.Y));
}
```

现在只需修改 `GameState` 类，以支持 `TexturedPrimitive` 类的新功能。

## 修改 `GameState` 类

1. 首先，在 `UpdateGame()` 函数中添加以下代码，该代码通过注释分为两部分：

   a. 步骤 1a 部分通过手柄映射图元与摇杆的位置来处理图元移动。

   b. 步骤 1b 部分处理碰撞检测。注意，如前所述，这里使用 `mSmallTarget.PixelTouches` 目标而不是 `mLargeFlower.PixelTouches`，因为小目标比大花朵包含更少的像素。这意味着运行时复杂度为 O(100 × 100) 而不是 O(2413 × 2467)。

```
public void UpdateGame()
{
    #region Step 1a.
    mLargeFlower.Position += InputWrapper.ThumbSticks.Left;
    mSmallTarget.Position += InputWrapper.ThumbSticks.Right;
    #endregion

    #region Step 1b.
    mPrimitiveCollide = mLargeFlower.PrimitivesTouches(mSmallTarget);
    if (mPrimitiveCollide)
    {
        Vector2 p;
        mPixelCollide = mSmallTarget.PixelTouches(mLargeFlower, out p);
        mCollidePosition.Position = p;
    }
    else
    {
        mPixelCollide = false;
    }
    #endregion
}
```

2. 最后，通过各自的绘制函数绘制图像，并使用 `FontSupport` 类输出结果：

```
public void DrawGame()
{
    mLargeFlower.Draw();
    mSmallTarget.Draw();
    FontSupport.PrintStatus("Primitive Collide=" +
        mPrimitiveCollide + " PixelCollide=" + mPixelCollide, null);
    FontSupport.PrintStatusAt(mSmallTarget.Position,
        mSmallTarget.Position.ToString(), Color.Red);
    if (mPixelCollide)
        mCollidePosition.Draw();
}
```

![](img/index-138_1.jpg)

## 通用像素碰撞

在前一节中，你了解了实现像素级精确碰撞所需的基本操作。不过你可能已经注意到，之前的项目仅适用于纹理沿其 x、y 轴对齐的情况。这意味着该函数会忽略旋转图像之间的碰撞。例如，如果较大的花朵图像发生了旋转，碰撞检测算法将无法正常工作。
```


# 本节讲解如何在图像旋转时实现像素级精确碰撞。本项目的基本概念与上一个项目相同，但此版本稍显复杂，因为需要一些新的计算来确保算法对旋转图像的正确处理。

### 通用像素碰撞项目

本项目演示如何以像素级精度检测两个旋转图像之间的碰撞。在该项目中，用户可以根据下文详述的说明，通过按下相应按钮来旋转每个图像。与之前一样，当两个图像发生碰撞时，会出现一个足球（以及测试确认信息）。图 [5-4] 展示了该项目的运行示例。

***图 5-4.** 运行通用像素碰撞项目*

![](img/index-139_1.png)

项目的控制方式如下：

- **右摇杆（方向键）** 移动小纹理
- **左摇杆（WSAD 键）** 移动大纹理
- **按钮 A（K 键）** 顺时针旋转大花朵纹理
- **按钮 B（L 键）** 逆时针旋转大花朵纹理
- **按钮 X（J 键）** 顺时针旋转小目标纹理
- **按钮 Y（I 键）** 逆时针旋转小目标纹理

项目目标如下：

- 为旋转图像生成像素级精确的碰撞检测

创建项目的步骤如下：

1. 回顾向量分解。
2. 修改 `TexturedPrimitive` 类的像素级精确碰撞以支持旋转。
3. 修改 `GameState` 类以支持新的旋转行为。

#### 向量回顾：分量与分解

在继续之前，这里进行简要回顾，以便更好地理解向量分量以及如何将给定向量分解为其分量。首先，记住两个垂直方向可用于表示向量的分量。例如，图 [5-5] 中包含两个归一化向量，可用于表示向量 `V = (2, 3)`。归一化向量 `^i = (1, 0)` 表示向量 `V` 的 x 轴方向，归一化向量 `^j = (0, 1)` 表示向量 `V` 的 y 轴方向。

***图 5-5.** 向量 V 的归一化分量向量*

![](img/index-140_1.png)

基于此，给定归一化的垂直向量 `^L` 和 `^M` 以及任意向量 `V`，以下公式始终成立。图 [5-6] 展示了这一原理。

`V = ^i (V · ^i) + ^j (V · ^j)`

`V = ^L (V · ^L) + ^M (V · ^M)`

***图 5-6.** 旋转后的分量向量*

向量的分量与本项目相关，因为图像绕其轴旋转带来了新的挑战。在不旋转的情况下，标准正交基（归一化垂直集合）仅由沿默认 x 轴和 y 轴的向量组成。上一个项目中已处理过这种情况。图 [5-7] 展示了一个示例。

![](img/index-141_1.jpg)

***图 5-7.** 轴对齐纹理*

然而，图像旋转后，参考向量集不再位于 x、y 轴上。因此，碰撞计算必须考虑新旋转后的轴 `^L` 和 `^M`，如图 [5-8] 所示。

![](img/index-142_1.jpg)

***图 5-8.** 旋转纹理及其分量向量*

在下一步中，修改将发生在 `TexturePrimitivePixelCollide.cs` 文件中，该文件定义了 `TexturedPrimitive` 类的一部分。

### 修改 `TexturedPrimitive` 类

1.



## 第 5 章 ■ 像素级精确碰撞

首先调整 `IndexToCameraPosition()` 函数，将新的旋转轴考虑进来，以计算相机空间中的正确位置。为此，需要用传入的向量 `xDir` 和 `yDir` 修改向量 `r` 的返回值。在这里，`xDir` 和 `yDir` 就是 `ˆL` 和 `ˆM` 分量向量。如下代码所示：

```
private Vector2 IndexToCameraPosition(int i, int j, Vector2 xDir, Vector2 yDir)
{
    float x = i * Width / (float)(mImage.Width - 1);
    float y = j * Height / (float)(mImage.Height - 1);
    Vector2 r = Position + (x - (mSize.X * 0.5f)) * xDir - (y - (mSize.Y * 0.5f)) * yDir;
    return r;
}
```

2. 类似地，使用旋转轴调整相机空间到像素空间的函数。为此，用传入的向量 `xDir` 和 `yDir` 计算 `x` 和 `y` 偏移量，然后将它们应用到图像的宽度和高度上，如下代码所示：

```
private Vector2 CameraPositionToIndex(Vector2 p, Vector2 xDir, Vector2 yDir)
{
    Vector2 delta = p - Position;
    float xOffset = Vector2.Dot(delta, xDir);
    float yOffset = Vector2.Dot(delta, yDir);
    float i = mImage.Width * (xOffset / Width);
    float j = mImage.Height * (yOffset / Height);
    i += mImage.Width / 2;
    j = (mImage.Height / 2) - j;
    return new Vector2(i, j);
}
```

3. 最后，`PixelTouches()` 函数需要一些修改。接下来，在步骤 3a 中，由于知道旋转角度，并且知道初始的标准正交基（`x` 和 `y` 单位向量），就可以计算出旋转后的标准正交基（`ˆL`、`ˆM`）。然后，在步骤 3b 中，使用新计算出的标准正交基来计算偏移量或相机空间变换。

```
public bool PixelTouches(TexturedPrimitive otherPrim, out Vector2 collidePoint)
{
    bool touches = PrimitivesTouches(otherPrim);
    collidePoint = Position;
    if (touches)
    {
        bool pixelTouch = false;
        #region Step 3a.
        Vector2 myXDir = ShowVector.RotateVectorByAngle(Vector2.UnitX,
            RotateAngleInRadian);
        Vector2 myYDir = ShowVector.RotateVectorByAngle(Vector2.UnitY,
            RotateAngleInRadian);
        Vector2 otherXDir = ShowVector.RotateVectorByAngle(
            Vector2.UnitX, otherPrim.RotateAngleInRadian);
        Vector2 otherYDir = ShowVector.RotateVectorByAngle(
            Vector2.UnitY, otherPrim.RotateAngleInRadian);
        #endregion

        #region Step 3b.
        int i = 0;
        while ((!pixelTouch) && (i < mImage.Width))
        {
            int j = 0;
            while ((!pixelTouch) && (j < mImage.Height))
            {
                collidePoint = IndexToCameraPosition(i, j, myXDir, myYDir);
                Color myColor = GetColor(i, j);
                if (myColor.A > 0)
                {
                    Vector2 otherIndex = otherPrim.CameraPositionToIndex(
                        collidePoint, otherXDir, otherYDir);
                    int xMin = (int)otherIndex.X;
                    int yMin = (int)otherIndex.Y;
                    if ((xMin >= 0) && (xMin < otherPrim.mImage.Width) &&
                        (yMin >= 0) && (yMin < otherPrim.mImage.Height))
                    {
                        pixelTouch = (otherPrim.GetColor(xMin, yMin).A > 0);
                    }
                }
                j++;
            }
            i++;
        }
        #endregion

        touches = pixelTouch;
    }
    return touches;
}
```

## 修改 `GameState` 类

最后，修改更新函数以支持使用游戏手柄的 A、B、X、Y 按钮来旋转大小两个纹理。

```
public void UpdateGame()
{
    #region Step 1a. Select to work with PA or PB
    ...
    if (InputWrapper.Buttons.A == ButtonState.Pressed)
        mLargeFlower.RotateAngleInRadian += MathHelper.ToRadians(1f);
    if (InputWrapper.Buttons.B == ButtonState.Pressed)
        mLargeFlower.RotateAngleInRadian -= MathHelper.ToRadians(1f);
    if (InputWrapper.Buttons.X == ButtonState.Pressed)
        mSmallTarget.RotateAngleInRadian += MathHelper.ToRadians(1f);
    if (InputWrapper.Buttons.Y == ButtonState.Pressed)
        mSmallTarget.RotateAngleInRadian -= MathHelper.ToRadians(1f);
    #endregion
    ...
}
```

![](img/index-145_1.jpg)

## 简单物理

现在你已经学习了通用游戏对象交互的许多基础模块（例如碰撞），可以进一步学习更高级的游戏对象行为，包括加速度、重力（自由落体）、弹性和摩擦等概念。这些基本行为通常被认为是被称为*物理*的更大概念的一部分。


```markdown
尽管这些行为只能触及物理引擎所能包含的皮毛，但它们为理解如何在游戏中近似模拟这些行为提供了一个良好的起点。需要注意的是，正在实现的这些行为*并非*试图模仿真实世界。相反，它们只是试图通过近似玩家熟悉的行为来增强游戏体验。创建一个真实的物理引擎本身就需要一本书的篇幅。

### 简单物理项目

本项目演示了如何模拟球在重力作用下的下落（即自由落体），同时考虑球与物体碰撞时的弹性和摩擦力。图 5-9 展示了该项目运行时的示例。

**图 5-9.** 运行简单物理项目

### 第 5 章 ■ 像素级精确碰撞

项目的控制方式如下：

- **按住按钮 A（K 键）** 重生球体
- **释放按钮 A（K 键）** 释放球体

项目的目标如下：

- 模拟以下简单物理行为：
  - 旋转速度
  - 重力自由落体
  - 弹性
  - 摩擦力

创建项目的步骤如下：

1. 概览将要实现的简单物理原理。
2. 回顾计算圆弧所需的数学知识。
3. 添加重力常量变量。
4. 为球体创建一个`RotateObject`类。
5. 创建一个`Platform`类来与球体对象交互。
6. 修改`GameState`类以支持新对象。

#### 简单物理原理概览

以下是本项目中将实现的基本物理概念的快速概览：

- **速度：** 在每次更新时改变位置。
- **加速度：** 在每次更新时改变速度。
- **自由落体（重力）：** 这是一种向下的加速度，每次更新都会减小速度的 `y` 分量。
- **摩擦力：** 导致物体在水平表面上减速。减速的量近似为物体当前 `x` 速度的百分比。
- **弹性：** 决定碰撞后物体的弹跳程度。弹跳的量近似为物体当前 `y` 速度的百分比。

#### 弧长回顾

首先，让我们快速回顾一下计算圆周上一段弧长所需的数学知识。更具体地说，请看图 5-10。图中位于圆外缘的红线就是我们所关注的弧。

![](img/index-147_1.png)

![](img/index-147_2.png)

![](img/index-147_3.png)

### 第 5 章 ■ 像素级精确碰撞

**图 5-10.** 一段圆周被高亮显示的圆

回顾一下，圆的周长等于 `2 * π * r`：圆的半径 `r` 乘以圆所对的角度 `2 * π`。一般来说，弧长 `s` 等于 `r` 乘以角位移 `q`。如图 5-11 所示。

**图 5-11.** 计算圆周上弧长所需的数据

现在，为了模拟滚动的球，你需要在球移动的同时旋转纹理。例如，如果一个圆在平面上滚动，那么圆的移动速度由物体的 `x` 速度分量定义，该分量等于相应的旋转位移，即圆的弧长。如图 5-12 所示。

**图 5-12.** 圆在水平表面上滚动的位移

现在，利用你对下面等式的了解：

`s = r * q = Velocity.X`

你可以推导出：

```
s / r = (r * q) / r = Velocity.X / r
```

因此：

```
q = s / r = Velocity.X / r
```

#### 添加重力变量

在开始添加新行为之前，你首先需要将重力常量变量添加到`GameState`类中。
```


确保将变量定义为 `static` 和 `public`，以便在整个项目中访问它。

```
public class GameState
{
    // Global constant for simple world physical properties
    static public float sGravity = 0.01f;
    ....
}
```

创建 `RotateObject` 类

1. 创建一个名为 `RotateObject` 的新类，继承自 `GameObject` 类，并包含一个用于获取对象半径的访问器。

```
public class RotateObject : GameObject
{
    public RotateObject(String image, Vector2 center, float radius)
        : base(image, center, new Vector2(radius*2f, radius*2f))
    {
    }

    public float Radius {
        get { return mSize.X / 2f; }
        set { mSize.X = 2f * value; mSize.Y = mSize.X; }
    }
    ...
}
```

第 5 章 ■ 像素级精确碰撞

2. 在新建的 `RotateObject` 类中重写 `Update()` 函数，以便修改对象的行为。记得调用基类的 `Update()` 函数，这样才能应用速度。

过程如下：

a. 每次更新时，速度会被重力常量修改，以模拟自由落体状态。

b. 然后，通过前面推导的方程 `q` = `Velocity X` 的实现，根据 x 方向的速度旋转对象。
`r`

c. 最后，应用旋转方向（顺时针或逆时针）：

```
override public void Update()
{
    // Moves object by velocity
    base.Update();

    #region Step 2a.
    Vector2 v = Velocity;
    v.Y -= GameState.sGravity;
    Velocity = v;
    #endregion

    #region Step 2b.
    // Now rotate the object according to the speed in the x direction
    float angularDisplace = (v.X / Radius);
    #endregion

    #region Step 2c.
    // This assumes object is rolling "on top of" surfaces
    if (v.X > 0)
        mRotateAngle += angularDisplace;
    else
        mRotateAngle -= angularDisplace;
    #endregion
}
```

现在你已经有了一个可旋转的对象（或球体），可以为其创建一个平台，让它在上方弹跳。

创建 `Platform` 类

1. 创建一个名为 `Platform` 的新类，继承自 `TexturedPrimitive` 类。让其构造函数将参数传递给基类。此外，定义摩擦力和弹性的变量及访问器。参考以下代码：

```
public class Platform : TexturedPrimitive
{
    // Slows down by 2% at each update
    private float mFriction = 0.98f;
    // Retains 70% of velocity at each bounce
    private float mElasticity = 0.7f;

    public Platform(String image, Vector2 center, Vector2 size)
        : base(image, center, size)
    {
    }

    public float Friction { get { return mFriction; } set { mFriction = value; } }
    public float Elasticity { get { return mElasticity; } set { mElasticity = value; } }
    ...
}
```

2. 现在添加一个 `BounceObject()` 函数。该函数使与平台碰撞的对象弹起，并向对象施加摩擦力。将该函数设为 `virtual`，以便后续可以创建具有不同摩擦力和/或弹跳效果的子类。首先，检查是否发生碰撞，如果发生碰撞，则执行以下操作：
   a. 通过应用弹性和摩擦力变量来更新对象的速度。注意，摩擦力影响 x 方向速度，弹性影响 y 方向速度。
   b. 确保对象不会穿透并卡在平台中。通过检查对象是否已穿透平台来实现，如果穿透了，则将对象推出。

```
virtual public void BounceObject(GameObject obj)
{
    Vector2 collidePoint;
    if (obj.PixelTouches(this, out collidePoint))
    {
        #region Step 2a.
        // Limitation: Only collide from top/bottom, not from the sides
        Vector2 v = obj.Velocity;
        v.Y *= -1 * mElasticity;
        v.X *= mFriction;
        obj.Velocity = v;
        #endregion

        #region Step 2b.
        // Make sure object is not "stuck" inside the platform
        Vector2 p = obj.Position;
        if (p.Y > Position.Y)
            p.Y = Position.Y + Size.Y * 0.5f + obj.Size.Y * 0.5f;
        else
            p.Y = Position.Y - Size.Y * 0.5f - obj.Size.Y * 0.5f;
        obj.Position = p;
        #endregion
    }
}
```

第 5 章 ■ 像素级精确碰撞

修改 `GameState` 类

1. 回到 `GameState` 类，添加以下变量，用于旋转对象、平台和位置：

```
public class GameState
{
    ...
```



```csharp
private Vector2 kInitBallPosition = new Vector2(3f, 48f);

// 世界中的物体

Platform mSlowStone, mBrick, mStone;

RotateObject mBasket;

...

}
```

2. 接下来，在构造函数中初始化旋转物体（球）和三个平台。

为这三个平台提供不同的纹理、摩擦力和弹性。你可以在下面的代码中看到所使用的默认值：

```csharp
public GameState()
{
    // 创建平台
    mBrick = new Platform("BrickPlatform", new Vector2(15, 40), new Vector2(30f, 5f));
    // 物体减速的快慢：保留大部分速度
    mBrick.Friction = 0.999f;
    // 平台的弹性：90%
    mBrick.Elasticity = 0.85f;

    mStone = new Platform("StonePlatform", new Vector2(50, 30), new Vector2(30, 5f));
    // 物体减速的快慢：保留部分速度
    mStone.Friction = 0.99f;
    // 平台的弹性：略高于一半：60%
    mStone.Elasticity = 0.5f;

    mSlowStone = new Platform("StonePlatform", new Vector2(85, 20), new Vector2(30, 5));
    // 物体减速的快慢：非常快
    mSlowStone.Friction = 0.9f;
    // 平台的弹性：不太高
    mSlowStone.Elasticity = 0.2f;

    // 两者都在相机之外，因此都不会被绘制
    mBasket = new RotateObject("BasketBall", new Vector2(-1, -1), 3f);
}
```

## 第 5 章 ■ 像素级碰撞

3. 当用户按下 A 按钮时，你希望更新函数在初始位置创建一个具有随机速度的球。如果球在相机窗口内，则对其进行更新并对每个平台进行弹跳检测。代码如下：

```csharp
public void UpdateGame()
{
    if (InputWrapper.Buttons.A == ButtonState.Pressed)
    {
        mBasket.Position = kInitBallPosition;
        Vector2 v = new Vector2((float)(0.3f + (Game1.sRan.NextDouble()) * 0.1f), 0f);
        mBasket.Velocity = v;
    }

    if (mBasket.ObjectVisibleInCameraWindow())
    {
        mBasket.Update();
        mSlowStone.BounceObject(mBasket);
        mStone.BounceObject(mBasket);
        mBrick.BounceObject(mBasket);
    }
}
```

4. 最后，在 `DrawGame()` 函数中绘制平台。只有当球在相机窗口内时才绘制球。

```csharp
public void DrawGame()
{
    mSlowStone.Draw();
    mStone.Draw();
    mBrick.Draw();
    if (mBasket.ObjectVisibleInCameraWindow())
        mBasket.Draw();
}
```

## 小结

本章向你展示了如何为游戏对象提供比前几章更复杂的行为——具体来说，更精确的碰撞检测和基础物理，以创建对象之间更有趣的交互。你看到了这些行为的一些优缺点，因此可以评估你将来创建的游戏对象是否应该实现这些行为。

在实现像素级碰撞时，你首先处理了使用对齐纹理的基本情况。

实现之后，你又回头添加了对旋转纹理之间碰撞检测的支持。

先处理最简单的情况，可以让你测试并观察结果，并有助于确定解决更高级问题（本例中的旋转）可能需要什么。

本章展示的简单物理行为实现将功能性置于真实感之上。

这类行为让你能够相对轻松地创建从现实世界中汲取灵感的有趣行为。在下一章中，你将通过创建更高级的游戏对象状态，为游戏对象添加更专业和独特的行为。

第 5 章 ■ 像素级碰撞

## 快速参考

| 需求 | 操作 |
|------|------|
| 检测两个图元的边界是否重叠 | 调用 `PrimitivesTouches()` 函数。 |
| 检测两个 `TexturedPrimitive` 对象的像素是否有任何重叠 | 调用 `PixelTouches()` 函数。注意，出于效率考虑，始终根据所涉及图元的分辨率调用此函数：`smallTexture.PixelTrouches(largeTexture)`。 |
| 模拟旋转 | 根据物体的运动速度 `q` = `Speed` . `r` 来旋转物体。例如，要模拟水平方向的旋转，在每次更新时，将物体旋转 `q` = `Velocity X` . `r`。向右运动增加旋转角度，向左运动减小旋转角度。 |
| 近似重力自由落体 | 在每次更新时，将速度的 `y` 分量减少某个常数。 |
| 近似弹性 | 当两个物体碰撞时，减少速度的 `y` 分量。 |
| 近似摩擦力 | 当两个物体碰撞时，减少速度的 `x` 分量。 |

## 第 6 章

### 游戏对象状态与半自主行为

完成本章后，你将能够：

- 理解有限状态机的用途以及如何实现它
- 通过状态机创建自己的动态行为
- 理解如何在游戏中处理大量游戏对象

到目前为止，你添加到游戏对象中的行为一直相当直接，主要由单一状态组成。因此，游戏对象的行为不易受到会修改其初始行为的条件影响。在本章中，我们将向你展示如何为游戏对象创建更复杂、更动态的行为。这些行为包括对外部条件或触发（如玩家输入或计时器）做出自主反应的常见游戏行为。要实现这些灵活的行为，每个游戏对象都需要实现自己的有限状态机。

## 有限状态机回顾

有限状态机可以被视为添加到对象（在你的案例中，是游戏对象）上的一个模型或功能。根据定义，有限状态机具有有限数量的状态，且一次只能存在于一个状态中。状态之间的转换取决于状态机所需的行为，并由某个条件触发。

例如，看一下图 6-1 中的通用状态机。这个有限状态机可以简化为三个主要状态及其转换。如果你仔细观察该图，可以看到每个状态都被框出，并作为一个独立实体存在。通常必须满足某个条件才能引起状态之间的转换。这个转换条件在有限状态机中通常（但不一定需要）对每个状态都是唯一的。同样重要的是要注意，该状态机包含几个非法转换。例如，在此示例中，无法从状态 2 转换回状态 1。如果一个状态没有通过至少一个转换条件连接到状态机，那么它就不存在于状态机中，应该被移除。

![](img/index-155_1.png)

第 6 章 ■ 游戏对象状态与半自主行为

**图 6-1.** 一个包含三个状态的基本有限状态机图

## 创建旋转箭头

你将实现的第一个有限状态机围绕一个简单的旋转箭头展开。该项目中的箭头展示了三种不同的状态，以及从一个状态转换到下一个状态所需的条件。出于该项目的目的，每个状态只能转换到另一个状态。这意味着三个状态中的每一个都关联着一个条件或触发器。当且仅当该条件被满足时，状态之间的转换才会发生。

### 旋转箭头项目

该项目允许你通过移动英雄在屏幕上控制他。项目中包含一个箭头，它会一直旋转，直到英雄进入箭头的检测范围；当这种情况发生时，箭头会指向英雄。该项目还会在窗口的左上角显示箭头的当前状态。你可以在图 6-2 中看到该项目运行的示例。

![](img/index-156_1.jpg)

第 6 章 ■ 游戏对象状态与半自主行为

**图 6-2.** 运行中的旋转箭头项目

#### 箭头的有限状态机



# 第 6 章 ■ 游戏对象状态与半自主行为

本章项目与上一章项目相比，唯一引入的新概念是箭的有限状态机；因此，我们来详细了解一下其中的具体细节。箭刚开始时会加速旋转至最大速度。它会以最大速度持续旋转，直到检测到英雄角色进入范围。

当检测到英雄角色时，箭将停止旋转，并指向英雄的方向。英雄离开箭的检测范围后，箭再次开始旋转，从而回到初始状态。如图 6-3 所示。请注意，一旦箭的状态机启动，它就无法脱离状态循环，必须始终处于三个状态之一。

![](img/index-157_1.png)

第 6 章 ■ 游戏对象状态与半自主行为

图 6-3 旋转箭项目的有限状态机

如图 6-3 所示，箭的三个状态如下：

- **状态 1：箭头过渡** 开始旋转箭头。旋转速度持续增加直至达到最大值，之后箭头过渡到状态 2。
- **状态 2：箭头旋转** 保持箭头以最大速度旋转，直到检测到英雄，此时过渡到状态 3。
- **状态 3：箭头指向英雄** 停止箭头旋转，使其指向英雄的方向。当英雄移出检测范围时，过渡回状态 1。

本项目有一个控制项：

- **左摇杆（WSAD 键）** 移动英雄

项目目标如下：

- 实现一个简单的有限状态机
- 动态重新加载纹理

创建项目的步骤如下：

1. 创建 `SpinningArrow` 类。
2. 创建 `PlayerControlHero` 类。
3. 修改 `GameState` 类。

第 6 章 ■ 游戏对象状态与半自主行为

开始之前，请将以下资源（位于 `Chapter06\SourceCode\Resources` 文件夹内）添加到您的内容项目中：

- `KidLeft.png`
- `KidRight.png`
- `RightArrow.png`

`SpinningArrow` 类将包含箭的所有行为与功能。这包括三个可能状态、箭的当前状态以及旋转行为。

## 创建 SpinningArrow 类

1. 创建一个名为 `SpinningArrow` 的新类，继承自 `GameObject` 类：

```csharp
public class SpinningArrow : GameObject
{
    ...
}
```

2. 定义一个枚举类型，包含箭的每个可能状态。由于已经知道三个状态，这一步很直接。

```csharp
public enum SpinningArrowState
{
    ArrowTransition,
    ArrowSpinning,
    ArrowPointsToHero
};
```

3. 添加以下变量，用于跟踪箭的当前状态及其当前旋转速率。此外，添加所需的常量，用于定义箭触发英雄的距离、最大旋转速率以及旋转速率的变化量：

```csharp
private SpinningArrowState mArrowState = SpinningArrowState.ArrowTransition;
private float mSpinRate = 0f;

#region Constants
private const float kHeroTriggerDistance = 15f;
private const float kMaxSpinRate = (float) Math.PI / 10f;
private const float kDeltaSpin = kMaxSpinRate / 200f;
#endregion
```

4. 接下来，添加构造函数，使用 `GameObject` 基类和箭的初始朝向对箭进行初始化。另外，添加一个简单的公共访问器，用于返回箭的当前状态：

```csharp
public SpinningArrow(Vector2 position) :
    base("RightArrow", position, new Vector2(10, 4))
{
    InitialFrontDirection = Vector2.UnitX;
}
```

f

第 6 章 ■ 游戏对象状态与半自主行为

```csharp
public SpinningArrowState ArrowState
{
    get { return mArrowState; }
}
```

**注意** `Vector2.UnitX` 是一个默认提供的单位向量 (1, 0)。



5. 创建使箭头旋转的函数。你可以通过每次更新时逐渐增加箭头的旋转角度来轻松实现。确保检查角度是否大于 2π。如果是，则从箭头的旋转角度中减去 2π。这样做可以施加一个限制，使角度保持在 0 到 2π 之间。

```
private void SpinTheArrow()
{
    RotateAngleInRadian += mSpinRate;
    if (RotateAngleInRadian > (2 * Math.PI))
        RotateAngleInRadian -= (float)(2 * Math.PI);
}
```

6. 创建一个主更新函数，该函数根据箭头的当前状态负责调用相应的更新方法。`switch` 语句非常适合此目的。在下面的代码中，有三个更新函数，每个函数对应三种状态之一。要创建这些特定的更新函数，请按照后续步骤操作：

```
public void UpdateSpinningArrow(TexturedPrimitive hero)
{
    switch (mArrowState)
    {
        case SpinningArrowState.ArrowTransition:
            UpdateTransitionState();
            break;
        case SpinningArrowState.ArrowSpinning:
            UpdateSpinningState(hero);
            break;
        case SpinningArrowState.ArrowPointsToHero:
            UpdatePointToHero(hero.Position - Position);
            break;
    }
}
```

a. 创建箭头过渡状态的更新函数。在此函数中，先让箭头旋转，然后测试箭头是否已达到其最大旋转速率。如果是，将当前状态更改为 `ArrowSpinning`；如果不是，则增加当前旋转速率。

```
private void UpdateTransitionState()
{
    SpinTheArrow();
    if (mSpinRate < kMaxSpinRate)
        mSpinRate += kDeltaSpin;
    else
        // 过渡到旋转状态
        mArrowState = SpinningArrowState.ArrowSpinning;
}
```

b. 接下来，创建旋转状态的更新函数。在此更新中，让箭头旋转，然后检查英雄的位置是否已进入箭头的检测范围。如果是，则重置当前旋转速率并将当前状态更改为 `ArrowPointsToHero`。请注意，此条件会触发对 `ArrowPointsToHero` 状态的更新函数的调用。此调用会立即产生响应。

```
private void UpdateSpinningState(TexturedPrimitive hero)
{
    SpinTheArrow();
    Vector2 toHero = hero.Position - Position;
    if (toHero.Length() < kHeroTriggerDistance)
    {
        mSpinRate = 0f;
        mArrowState = SpinningArrowState.ArrowPointsToHero;
        UpdatePointToHero(toHero);
    }
}
```

c. 最后需要为 `ArrowPointsToHero` 状态创建一个更新函数。在此函数中，只要英雄的位置在 `kHeroTriggerDistance` 内，就继续将箭头指向英雄。如果英雄移出检测范围，则将状态改回 `ArrowTransition`。

```
private void UpdatePointToHero(Vector2 toHero)
{
    float dist = toHero.Length();
    if (dist < kHeroTriggerDistance)
    {
        FrontDirection = toHero;
    }
    else
        mArrowState = SpinningArrowState.ArrowTransition;
}
```

现在你可以创建用于控制英雄的类。`PlayerControlHero` 类将提供简单的行为：当使用左摇杆时移动英雄。此外，英雄的图像会根据其移动方向而切换。

创建 `PlayerControlHero` 类

1. 创建一个名为 `PlayerControlHero` 的新类，继承自 `GameObject` 类：

```
public class PlayerControlHero : GameObject
{
    ...
}
```

d

第 6 章 ■ 游戏对象状态与半自主行为

2. 创建一个构造函数，使用 `GameObject` 基类初始化英雄的图像、位置和大小：

```
public PlayerControlHero(Vector2 position) :
    base("KidLeft", position, new Vector2(7f, 8f))
{
    ...
}
```

3. 最后，添加一个更新函数。在此函数中，使用游戏手柄的左摇杆来修改英雄的当前位置。此外，你还可以通过检测摇杆的 x 轴是正还是负来改变英雄面向的方向。这是可行的，因为 MonoGame 会在第一次加载纹理时缓存它们。

```
public void UpdateHero()
{
    Vector2 delta = InputWrapper.ThumbSticks.Left;
    Position += delta;
    if (delta.X > 0)
        mImage = Game1.sContent.Load<Texture2D>("KidRight");
    else
```



```csharp
mImage = Game1.sContent.Load<Texture2D>("KidLeft");
}
```

剩下要做的就是在新类中使用 `GameState` 类中的这些类。

## 修改 `GameState` 类

1. 首先为箭头和英雄创建变量，并在构造函数中使用以下代码所示的值对它们进行初始化：

```csharp
PlayerControlHero mHero;
SpinningArrow mArrow;

public GameState()
{
    mArrow = new SpinningArrow(new Vector2(50, 40));
    mHero = new PlayerControlHero(new Vector2(5, 5));
}
```

2. 现在修改更新函数，使其调用英雄和箭头的相应更新方法：

```csharp
public void UpdateGame()
{
    mHero.UpdateHero();
    mArrow.UpdateSpinningArrow(mHero);
}
```

第 6 章 ■ 游戏对象状态与半自主行为

3. 最后，照常使用绘制函数来绘制游戏对象。记得通过 `FontSupport` 类输出项目的当前状态。

```csharp
public void DrawGame()
{
    mHero.Draw();
    mArrow.Draw();
    FontSupport.PrintStatus("Arrow State: " + mArrow.ArrowState.ToString(), null);
}
```

## 添加多个旋转箭头

完成 `SpinningArrow` 项目的有限状态机后，现在将项目中的箭头数量从 1 增加到 20。每个箭头的状态功能保持不变；不过你需要为每个箭头的状态添加视觉反馈。通过增加项目中箭头的数量，项目的复杂性将显著提高。添加多个箭头也有助于加深你对采用面向对象方法创建游戏对象的好处的理解。

### 多个旋转箭头项目

和之前一样，这个项目允许用户通过移动英雄在屏幕上控制它。项目中包含一组旋转的箭头，直到英雄进入某个箭头的检测范围时，该箭头才会停止旋转并指向英雄。此外，项目还会通过改变箭头的颜色来反映其状态变化。各状态的颜色如下：状态 1（箭头过渡）为灰色，状态 2（箭头旋转）为绿色，状态 3（箭头指向英雄）为红色。另外，每个箭头上还带有数量等于其当前状态编号的小黑色箭头。图 6-4 展示了该项目的运行示例。

![](img/index-163_1.jpg)

第 6 章 ■ 游戏对象状态与半自主行为

图 6-4. 运行多个旋转箭头项目

该项目有一个控制项：

- `左摇杆（WSAD 键）` 移动英雄

项目目标如下：

- 通过增加游戏对象的数量来提高复杂性
- 在运行时加载纹理

创建项目的步骤如下：

1. 修改 `SpinningArrow` 类以反映其状态的变化。
2. 创建 `SpinningArrowSet` 类以正确处理箭头。
3. 修改 `GameState` 类以使用新功能。

第 6 章 ■ 游戏对象状态与半自主行为

在开始之前，请将以下资源（位于 `Chapter06\SourceCode\Resources` 文件夹中）添加到你的内容项目中：

- `TransientArrow.png`
- `PointingArrow.png`

首先需要通过状态改变时切换到相应的图像来添加状态变化的视觉指示器。这可以通过修改 `SpinningArrow` 类来实现。

### 修改 `SpinningArrow` 类

1. 如果你还记得上一节的状态图，就会记起箭头从 `ArrowTransition` 状态开始。通过将构造函数中的图像替换为 `TransientArrow.png` 来支持此状态：

```csharp
public SpinningArrow(Vector2 position) :
base("TransientArrow", position, new Vector2(10, 4))
{
    // Arrow initially facing positive x direction
    InitialFrontDirection = Vector2.UnitX;
}
```

2. `ArrowSpinning` 状态是从 `ArrowTransition` 状态转换而来。因此，修改 `ArrowTransition` 的更新方法，在状态变更时使用 `RightArrow.png` 图像，如下所示：

```csharp
private void UpdateTransitionState()
{
    ...
    // Transition to Spin state
    mArrowState = SpinningArrowState.ArrowSpinning;
```



# Markdown 排版结果

`mImage = Game1.sContent.Load<Texture2D>("RightArrow");`

...

}

3. 下一个状态是 `ArrowPointsToHero`，它由 `ArrowSpinning` 状态转换而来。因此，修改 `ArrowSpinning` 的更新方法，在状态变更时使用 `PointingArrow.png` 图像。

```
private void UpdateSpinningState(TexturedPrimitive hero)
{
    ...
    // 转换到 ArrowPointsToHero 状态
    mSpinRate = 0f;
    mArrowState = SpinningArrowState.ArrowPointsToHero;
    mImage = Game1.sContent.Load<Texture2D>("PointingArrow");
    ...
}
```

第 6 章 ■ 游戏对象状态与半自主行为

4. 最后，由于状态机是一个循环，下一个状态是 `ArrowTransition`，它由 `ArrowPointsToHero` 状态转换而来。因此，修改 `ArrowPointsToHero` 的更新方法，在状态变更时使用 `TransientArrow.png` 图像。

```
private void UpdatePointToHero(Vector2 toHero)
{
    ...
    // 返回 TransitionState 以让箭头旋转起来
    mArrowState = SpinningArrowState.ArrowTransition;
    mImage = Game1.sContent.Load<Texture2D>("TransientArrow");
    ...
}
```

现在是时候创建箭头了。与其单独创建每个箭头或者创建一个数组，更好的方法是专门为箭头数组创建一个单独的类，并在 `GameState` 类内部实例化一次。你可以把 `SpinningArrowSet` 类想象成一叠扑克牌。要创建一叠扑克牌，你会创建一个牌类和一个包含 52 张牌数组（或集合）的牌堆类。

### 创建 `SpinningArrowSet` 类

1. 创建一个名为 `SpinningArrowSet` 的新类。添加一个常量变量用于表示箭头的行数和列数，以及一个用于保存整个箭头集合的列表：

```
public class SpinningArrowSet
{
    private const int kNumRows = 4;
    private const int kNumColumns = 5;
    private List<SpinningArrow> mTheSet = new List<SpinningArrow>();
    ...
}
```

2. 接下来，添加构造函数，以在屏幕上初始化箭头，并使它们之间的间距保持一致。为此，创建一个嵌套循环来创建箭头，每次迭代时增加 x 和 y 的位置，并将每个箭头添加到集合中。

```
public SpinningArrowSet()
{
    Vector2 min = Camera.CameraWindowLowerLeftPosition;
    Vector2 max = Camera.CameraWindowUpperRightPosition;
    Vector2 size = max - min;
    float deltaX = size.X / (float)(kNumColumns + 1);
    float deltaY = size.Y / (float)(kNumRows + 1);
    for (int r = 0; r < kNumRows; r++)
    {
        min.Y += deltaY;
        float useDeltaX = deltaX;
        for (int c = 0; c < kNumColumns; c++)
        {
            Vector2 pos = new Vector2(min.X + useDeltaX, min.Y);
            SpinningArrow arrow = new SpinningArrow(pos);
            mTheSet.Add(arrow);
            useDeltaX += deltaX;
        }
    }
}
```

3. 最后，你需要为箭头集合创建更新和绘制函数。使用简单的 `foreach` 循环即可轻松完成，调用集合中每个箭头的对应更新函数和绘制函数。记得为更新函数包含英雄参数。

```
public void UpdateSpinningSet(TexturedPrimitive hero)
{
    foreach (var arrow in mTheSet)
        arrow.UpdateSpinningArrow(hero);
}

public void DrawSet()
{
    foreach (var arrow in mTheSet)
        arrow.Draw();
}
```

现在，你可以在 `GameState` 类中使用刚刚创建的 `SpinningArrowSet` 类，而不是 `SpinningArrow` 类。

## 修改 `GameState` 类

1. 首先为箭头集合和英雄创建变量，并在构造函数中使用如下代码所示的值对它们进行初始化。注意 `GameState` 类的复杂度保持不变。

```
PlayerControlHero mHero;
SpinningArrowSet mArrows;

public GameState()
{
    mArrows = new SpinningArrowSet();
    mHero = new PlayerControlHero(new Vector2(5, 5));
}
```

2. 现在修改 `UpdateGame()` 函数，调用英雄和箭头集合的更新函数：

```
public void UpdateGame()
{
    mHero.UpdateHero();
    mArrows.UpdateSpinningSet(mHero);
}
```

![](img/index-167_1.jpg)

第 6 章 ■ 游戏对象状态与半自主行为

3. 最后，使用 `DrawGame()` 函数，通过调用游戏对象对应的绘制方法来绘制它们：

```
public void DrawGame()
{
    mHero.Draw();
```


## 创建巡逻敌人

巡逻敌人项目是有限状态机的另一个示例。与上一项目类似，巡逻敌人会在各个状态间循环，直到满足特定条件；不过在本项目中，状态本身会变得更加复杂。

### 巡逻敌人项目

在本项目中，用户依然通过移动英雄角色来控制其位置。游戏窗口中有一枚火箭，它会在多个不同的指定区域或范围内巡逻。英雄角色不会影响火箭的状态。图 6-5 展示了该项目运行时的示例。

***图 6-5.** 运行巡逻敌人项目*

第 6 章 ■ 游戏对象状态与半自主行为

该项目包含一个控制项，如下所示：

- **左摇杆（WSAD 键）**：移动英雄

项目目标如下：

- 实现一个更复杂的有限状态机示例
- 运用随机性并理解其应用场景
- 理解如何定义区域

创建项目的步骤如下：

1. 理解所需的有限状态机。
2. 创建包含状态机的 `PatrolEnemy` 类。
3. 修改 `GameState` 类以使用 `PatrolEnemy` 类。

在开始之前，请将以下资源添加到你的内容项目中，该资源位于 `Chapter06\SourceCode\Resources` 文件夹中：

- `PatrolEnemy.png`

#### 巡逻敌人的状态机

巡逻敌人开始时会在某个随机区域内随机选择一个生成位置；生成后，敌人会转换到下一个状态。当它在一个区域内的随机兴趣点生成时，“足够接近目标目的地”这一状态改变条件会立即满足，因此它必须立刻重新定位到另一个新的随机兴趣点。图 6-6 展示了一个示例：火箭在左下区域生成，然后选择左上区域内的新目标。

![](img/index-169_1.jpg)

第 6 章 ■ 游戏对象状态与半自主行为

***图 6-6.** 巡逻敌人项目中定义的区域及一个随机目标位置*

完成生成行为后，火箭会继续向新目标移动，直到足够接近，此时必须寻找下一个新目标。在图 6-7 中，你可以看到巡逻敌人所使用的有限状态机中这一行为的示例。可以看到，状态本身非常相似：向目标移动直到抵达，然后在下一个区域中找到新目标并继续向其移动。

![](img/index-170_1.png)

第 6 章 ■ 游戏对象状态与半自主行为

***图 6-7.** 巡逻敌人项目的有限状态机*

现在你已经理解了状态机，可以开始创建你的巡逻敌人了。`PatrolEnemy` 类是自包含的，因为它包含了自身的有限状态机，以及随机区域和随机目标的功能。

### 创建 `PatrolEnemy` 类

1. 创建一个名为 `PatrolEnemy` 的新类，继承自 `GameObject` 类。

此外，创建一个枚举，包含 `PatrolEnemy` 所有可能的状态；一个用于当前状态的变量；以及如下代码所示的其他变量，用于表示目标位置、巡逻速度以及触发新状态所需的与目标位置的距离阈值。

```
public class PatrolEnemy : GameObject
{
    protected enum PatrolState {
        TopLeftRegion,
        TopRightRegion,
        BottomLeftRegion,
        BottomRightRegion
    }

    // Target position we are moving toward
    private Vector2 mTargetPosition;

    // Current state
    private PatrolState mCurrentState;

    private const float kPatrolSpeed = 0.3f;
    private const float kCloseEnough = 1f;

    ...
}
```

2. 添加一个构造函数，用于初始化此 `PatrolEnemy` 的前进方向、目标位置和位置。记得调用 `GameObject` 基类。


a. 在构造函数中，随机选择一个区域，调用其对应的更新函数，并将敌人的位置设置为新随机生成的目标位置。你可以在以下代码中看到这一点。注意，`Game1.sRan.NextDouble();` 用于计算一个随机状态。该函数返回一个介于 0 和 1 之间的数字；你只需将状态划分为四等份即可。这样每个状态都有 25% 的几率被选中。

b. 请注意，该函数并未在区域内生成随机的目标位置。实际上，这将在更新函数中处理，稍后你会看到。

```csharp
public PatrolEnemy() :
    base("PatrolEnemy", Vector2.Zero, new Vector2(5f, 10f))
{
    InitialFrontDirection = Vector2.UnitY;
    // Causes update state to always change to a new state
    mTargetPosition = Position = Vector2.Zero;

    #region Generate a random state to begin
    double initState = Game1.sRan.NextDouble();
    if (initState < 0.25)
    {
        UpdateBottomLeftState();
    }
    else if (initState < 0.5)
    {
        UpdateBottomRightState();
    }
    else if (initState < 0.75)
    {
        UpdateTopLeftState();
    }
    else
    {
        UpdateTopRightState();
    }
    Position = mTargetPosition;
    #endregion
}
```

![](img/index-172_1.png)

## 第 6 章 ■ 游戏对象状态与半自主行为

3. 现在你可以创建主要的更新函数。该函数用于根据敌人当前的状态调用对应的更新函数。记得也要调用 `base.Update()`。

```csharp
public void UpdatePatrol()
{
    // Operation common to all states ...
    base.Update(); // Moves game object by velocity

    switch (mCurrentState)
    {
        case PatrolState.BottomLeftRegion:
            UpdateBottomLeftState();
            break;
        case PatrolState.BottomRightRegion:
            UpdateBottomRightState();
            break;
        case PatrolState.TopRightRegion:
            UpdateTopRightState();
            break;
        case PatrolState.TopLeftRegion:
            UpdateTopLeftState();
            break;
    }
}
```

4. 现在是时候创建每个状态的更新函数了。当敌人的位置足够接近目标位置时，就会应用对应的更新函数。这只需使用勾股定理计算两个位置之间的距离即可实现。在代码中，使用 `LengthSquared()` 函数来完成这一操作。你可以在下图看到一个示例。

## 第 6 章 ■ 游戏对象状态与半自主行为

5. 如果足够接近目标，就转换到下一个状态，在下一个状态的区域内生成新的随机目标位置，并计算新的位置和速度。请记住状态图中的状态是按顺时针方向转换的。

```csharp
private void UpdateBottomLeftState()
{
    if ((Position - mTargetPosition).LengthSquared() < kCloseEnough)
    {
        mCurrentState = PatrolState.TopLeftRegion;
        mTargetPosition = RandomBottomRightPosition();
        ComputePositionAndVelocity();
    }
}

private void UpdateBottomRightState()
{
    if ((Position - mTargetPosition).LengthSquared() < kCloseEnough)
    {
        mCurrentState = PatrolState.BottomLeftRegion;
        mTargetPosition = RandomTopRightPosition();
        ComputePositionAndVelocity();
    }
}

private void UpdateTopRightState()
{
    if ((Position - mTargetPosition).LengthSquared() < kCloseEnough)
    {
        mCurrentState = PatrolState.BottomRightRegion;
        mTargetPosition = RandomTopLeftPosition();
        ComputePositionAndVelocity();
    }
}

private void UpdateTopLeftState()
{
    if ((Position - mTargetPosition).LengthSquared() < kCloseEnough)
    {
        mCurrentState = PatrolState.TopRightRegion;
        mTargetPosition = RandomBottomLeftPosition();
        ComputePositionAndVelocity();
    }
}
```

![](img/index-174_1.jpg)

## 第 6 章 ■ 游戏对象状态与半自主行为

6. 现在添加一个计算敌人位置和速度的函数。首先，将对象的速度随机设置为 `kPatrolSpeed` 的 80% 到 120% 之间。然后将指向下一个位置的向量赋值给速度方向和前方方向。

```csharp
private void ComputePositionAndVelocity()
{
    Speed = kPatrolSpeed * (0.8f + (float)(0.4 * Game1.sRan.NextDouble()));
    Vector2 toNextPosition = mTargetPosition - Position;
    VelocityDirection = toNextPosition;
    FrontDirection = VelocityDirection;
}
```


### 7. 最后，你需要添加在每个区域内生成随机位置的函数。下图展示了左上、右上、右下、左下四个区域的定义位置。接下来的步骤将指导你完成这些区域的创建过程。

a. 首先创建一个 `ComputePoint()` 函数，该函数接收一个区域并返回其中的一个位置，如下方代码所示。注意每个区域占窗口大小的 45%，因此通过获取该 45% 范围内的随机位置，再加上区域的偏移量，即可得到随机位置。

```
private const float sBorderRange = 0.45f;

private Vector2 ComputePoint(double xOffset, double yOffset)
{
    Vector2 min = Camera.CameraWindowLowerLeftPosition;
    Vector2 max = Camera.CameraWindowUpperRightPosition;
    Vector2 size = max - min;
    float x = min.X + size.X * (float)(xOffset + (sBorderRange * Game1.sRan.NextDouble()));
    float y = min.Y + size.Y * (float)(yOffset + (sBorderRange * Game1.sRan.NextDouble()));
    return new Vector2(x, y);
}
```

b. 现在，通过传入正确的区域偏移量，为四个区域分别添加随机函数：

```
private Vector2 RandomBottomRightPosition()
{
    return ComputePoint(0.5, 0.0);
}

private Vector2 RandomBottomLeftPosition()
{
    return ComputePoint(0.0, 0.0);
}

private Vector2 RandomTopRightPosition()
{
    return ComputePoint(0.5, 0.5);
}

private Vector2 RandomTopLeftPosition()
{
    return ComputePoint(0.0, 0.5);
}
```

## 修改 `GameState` 类

现在你只需要修改 `GameState` 类。为英雄和敌人添加变量，并在构造函数中实例化它们。相应地调用英雄和巡逻敌人的 update 与 draw 函数，如下所示：

```
public class GameState
{
    PlayerControlHero mHero;
    PatrolEnemy mEnemy;

    public GameState()
    {
        mEnemy = new PatrolEnemy();
        mHero = new PlayerControlHero(new Vector2(5, 5));
    }

    public void UpdateGame()
    {
        mHero.UpdateHero();
        mEnemy.UpdatePatrol();
    }

    public void DrawGame()
    {
        mHero.Draw();
        mEnemy.Draw();
    }
}
```

![](img/index-176_1.jpg)

## 实现平滑转向

运行之前的项目后，你可能已经注意到火箭（或巡逻敌人）在状态之间转换时会突然改变方向。这种效果会显得很生硬——尤其是在快速连续发生时。本项目的目标是平滑这种前方方向的突变，使巡逻敌人的运动更加流畅。

### 平滑转向巡逻项目

和之前一样，你可以控制英雄在屏幕上移动。游戏窗口中有一个火箭，它在不同的指定区域之间巡逻。英雄角色不会影响火箭的状态。图 6-8 展示了该项目运行时的示例。

图 6-8. 运行平滑转向巡逻项目

本项目的控制方式如下：

- 左摇杆（WSAD 键）—— 移动英雄

本项目的目标如下：

- 集成自动导向功能，使巡逻对象逐渐转向最终目标方向。

本项目将通过一步完成：

1. 修改 `PatrolEnemy` 类以实现平滑转向行为。

在面向对象编程中，通常最佳实践是让游戏对象的行为尽可能自包含。这可以减少潜在的错误和项目的复杂度，同时提高可扩展性。由于你目前实现的面向对象结构，你只需要修改 `PatrolEnemy` 类，就能为巡逻敌人添加平滑转向行为。

### 修改 `PatrolEnemy` 类

1. 首先添加以下变量。假设更新函数每秒被调用 60 次，那么 `kStateTimer` 等于 5 秒。`mStateTimer` 用于倒计时。记得在构造函数中初始化 `mStateTimer`。

```csharp
public class PatrolEnemy : GameObject

{

    ...

    private const int kStateTimer = 60 * 5;
    private int mStateTimer;

    public PatrolEnemy() :
        base("PatrolEnemy", Vector2.Zero, new Vector2(5f, 10f))
    {
        mStateTimer = kStateTimer;
        ...
    }

    ...
}
```

2. 接下来，修改 `UpdatePatrol()` 函数，使其除了计算新的前方方向之外，还在每次更新时减少计时器。

```csharp
public void UpdatePatrol()
{
    base.Update();
    mStateTimer--;
    Vector2 toTarget = mTargetPosition - Position;
    float distToTarget = toTarget.Length();
    toTarget /= distToTarget;
    ComputeNewDirection(toTarget);

    switch (mCurrentState)
    {
        ...
    }
}
```

![](img/index-178_1.png)

第 6 章 ■ 游戏 objeCt 状态和半自主行为

3. 现在实现 `ComputeNewDirection()` 函数，该函数用于计算新的前方方向。首先计算当前前方方向与目标方向之间的夹角，如下图所示。回想一下，使用点积来求得这个夹角。如果两个方向之间的夹角不为零（`float.Epsilon`），则使用叉积判断旋转方向，然后按需要面对目标方向的总角度的一个百分比（此处为 3%）来更新前方方向。

**注意** ■ 由于这些计算处理的是浮点数，通常很难或不可能精确为零。为此，使用 `float.Epsilon`，因为它是大于零的最小单精度值。

```csharp
private void ComputeNewDirection(Vector2 toTarget)
{
    double cosTheta = Vector2.Dot(toTarget, FrontDirection);
    float theta = (float)Math.Acos(cosTheta);
    if (theta > float.Epsilon)
    {
        Vector3 frontDir3 = new Vector3(FrontDirection, 0f);
        Vector3 toTarget3 = new Vector3(toTarget, 0f);
        Vector3 zDir = Vector3.Cross(frontDir3, toTarget3);
        RotateAngleInRadian -= Math.Sign(zDir.Z) * 0.03f * theta;
        VelocityDirection = FrontDirection;
    }
}
```

第 6 章 ■ 游戏 objeCt 状态和半自主行为

4. 在每个状态对应的更新函数中，添加一个新条件来检查计时器是否到期（它逐渐递减至零）。如果计时器到期（变为零），则改变状态。

```csharp
private void UpdateBottomLeftState(float distToTarget)
{
    if ((mStateTimer < 0) || (distToTarget < kCloseEnough))
    {
        mCurrentState = PatrolState.BottomRightRegion;
        mTargetPosition = RandomBottomRightPosition();
        ComputeNewSpeedAndResetTimer();
    }
}

private void UpdateBottomRightState(float distToTarget)
{
    if ((mStateTimer < 0) || (distToTarget < kCloseEnough))
    {
        mCurrentState = PatrolState.TopRightRegion;
        mTargetPosition = RandomTopRightPosition();
        ComputeNewSpeedAndResetTimer();
    }
}

private void UpdateTopRightState(float distToTarget)
{
    if ((mStateTimer < 0) || (distToTarget < kCloseEnough))
    {
        mCurrentState = PatrolState.TopLeftRegion;
        mTargetPosition = RandomTopLeftPosition();
        ComputeNewSpeedAndResetTimer();
    }
}

private void UpdateTopLeftState(float distToTarget)
{
    if ((mStateTimer < 0) || (distToTarget < kCloseEnough))
    {
        mCurrentState = PatrolState.BottomLeftRegion;
        mTargetPosition = RandomBottomLeftPosition();
        ComputeNewSpeedAndResetTimer();
    }
}
```

5. 最后，添加一个新函数来计算巡逻速度并重置计时器：

```csharp
private void ComputeNewSpeedAndResetTimer()
{
    Speed = kPatrolSpeed * (0.8f + (float)(0.4 * Game1.sRan.NextDouble()));
    mStateTimer = (int) (kStateTimer * (0.8f + (float)(0.6 * Game1.sRan.NextDouble())));
}
```

![](img/index-180_1.jpg)

第 6 章 ■ 游戏 objeCt 状态和半自主行为

追逐的巡逻兵

“追逐的巡逻兵”项目与之前的项目类似，同样包含一个在游戏窗口内巡逻的火箭。然而，巡逻游戏对象增加了一个新状态，从而具备了额外功能。该新增状态决定了火箭游戏对象是处于巡逻状态还是追逐状态。

“追逐的巡逻兵”项目

5. 修改 `UpdatePatrol()` 函数，使其包含两个基本状态：巡逻与追逐。此外，添加一个布尔变量，当英雄被抓住时该变量变为 `true`：

```csharp
public bool UpdatePatrol(GameObject hero)
{
    bool caught = false;
```

r

# 第 6 章 ■ 游戏对象状态与半自主行为

```
base.Update();

mStateTimer--;

Vector2 toTarget = mTargetPosition - Position;

float distToTarget = toTarget.Length();

toTarget /= distToTarget;

ComputeNewDirection(toTarget);

switch (mCurrentState)
{
    case PatrolState.PatrolState:
        UpdatePatrolState(hero, distToTarget);
        break;
    case PatrolState.ChaseHero:
        caught = UpdateChaseHeroState(hero, distToTarget);
        break;
}

return caught;
}
```

6. 创建一个名为 `DetectHero` 的新函数，用于判断 `hero` 是否进入了火箭的探测范围。函数开始时，先计算火箭位置与英雄位置之间的向量。如果该向量的长度小于触发追逐状态的距离（`kDistToBeginChase`），则应将 `mStateTimer` 设置为 `kStateTimer` 的 120%，提高火箭的移动速度（`Speed`），并将当前状态（`mCurrentState`）改为追逐状态（`PatrolState.ChaseHero`）。此外，还需将 `mTargetPosition` 设置为英雄的位置，并更换 `mImage` 以反映状态变化。

```
private void DetectHero(GameObject hero)
{
    Vector2 toHero = hero.Position - Position;
    if (toHero.Length() < kDistToBeginChase)
    {
        mStateTimer = (int)(kStateTimer * 1.2f); // 追逐时间增加 1.2 倍
        Speed *= 2.5f; // 当前速度的 2.5 倍！
        mCurrentState = PatrolState.ChaseHero;
        mTargetPosition = hero.Position;
        mImage = Game1.sContent.Load<Texture2D>("AlertEnemy");
    }
}
```

7. 现在，你可以添加负责更新巡逻状态的函数。和之前一样，首先检查 `mStateTimer` 是否已超时，或者对象是否足够接近其 `mTargetPosition`。如果满足任一条件，则使用你创建的函数生成一个新的随机目标，然后通过 `ComputeNewSpeedAndResetTimer()` 函数重新计算速度并重置计时器。此外，在每次更新时调用 `DetectHero()` 函数。

```
private void UpdatePatrolState(GameObject hero, float distToTarget)
{
    if ((mStateTimer < 0) || (distToTarget < kCloseEnough))
    {
        RandomNextTarget();
        ComputeNewSpeedAndResetTimer();
    }
    DetectHero(hero);
}
```

8. 接下来，添加一个函数来更新追逐状态下的行为。`UpdateChaseHeroState()` 函数使用像素级精确碰撞检测来判断火箭是否触碰了英雄。你可以在下面的代码中看到这一点。如果 `PixelTouches()` 函数返回 `true` 或者计时器超时，则选择一个新的随机目标，将当前状态切换回巡逻状态。同样，加载新的图像以反映状态变化。

```
private bool UpdateChaseHeroState(GameObject hero, float distToHero)
{
    bool caught = false;
    Vector2 pos;
    caught = PixelTouches(hero, out pos);
    mTargetPosition = hero.Position;
    if (caught || (mStateTimer < 0))
    {
        RandomNextTarget();
        mImage = Game1.sContent.Load<Texture2D>("PatrolEnemy");
    }
    return caught;
}
```

## 修改 `GameState` 类

你需要对 `GameState` 类做的唯一修改是跟踪英雄被抓住的次数。在下面的代码中，添加了变量 `mNumCaught`，在更新函数中递增，并在绘制函数中打印：

```
public class GameState
{
    PlayerControlHero mHero;
    PatrolEnemy mEnemy;
    int mNumCaught = 0;

    public GameState()
    {
        mEnemy = new PatrolEnemy();
        mHero = new PlayerControlHero(new Vector2(5, 5));
    }

    public void UpdateGame()
    {
        mHero.UpdateHero();
        if (mEnemy.UpdatePatrol(mHero))
            mNumCaught++;
    }

    public void DrawGame()
    {
        mHero.Draw();
        mEnemy.Draw();
        FontSupport.PrintStatus("Caught=" + mNumCaught.ToString(), null);
    }
}
```

## 创建多个敌人

本节的项目类似于“多个旋转箭头”项目，都是增加可以追逐英雄的对象数量。与“多个旋转箭头”项目一样，这会增加整体复杂度；然而，敌人的功能与之前的项目保持一致。

### “多个敌人”项目

和之前一样，在这个项目中，你通过移动窗口中的英雄角色来控制它。游戏窗口中包含许多巡逻的火箭游戏对象。当英雄进入任何火箭的仇恨范围时，这些火箭就会开始追逐英雄。一旦某个火箭的追逐状态被激活，该火箭会持续追逐，直到它碰到英雄或追逐计时器超时。游戏会在左上角记录英雄被抓住的次数。图 [6-11] 展示了该项目运行的示例。

![](img/index-186_1.jpg)

**图 6-11.** *运行“多个敌人”项目*

该项目有一个控制方式：

- **左摇杆（WSAD 键）** 移动英雄

项目目标如下：

- 通过增加游戏对象的数量来提高复杂度。

创建项目的步骤如下：

1. 创建一个 `PatrolEnemySet` 类，用于管理一组敌人。
2. 修改 `GameState` 类，使用这个新集合类。

由于此项目在功能上与前一项目完全相同，你只需创建一个 `PatrolEnemySet` 类，该类负责一次性生成多个敌人。

## 创建 `PatrolEnemySet` 类

1. 创建一个名为 `PatrolEnemySet` 的新类。包含用于敌人列表的变量 `mTheSet` 和一个名为 `kDefaultNumEnemy` 的常量变量。

```
public class PatrolEnemySet
{
    private List<PatrolEnemy> mTheSet = new List<PatrolEnemy>();
    const int kDefaultNumEnemy = 15;
    ...
}
```

2. 添加两个构造函数，它们循环遍历并实例化敌人，然后将其添加到列表中。第一个构造函数创建默认数量的敌人；第二个构造函数创建由参数指定数量的敌人。注意，循环本身被提取到一个独立的函数 `CreateEnemySet()` 中，以避免代码重复。

```
public PatrolEnemySet()
{
    CreateEnemySet(kDefaultNumEnemy);
}

public PatrolEnemySet(int numEnemy)
{
    CreateEnemySet(numEnemy);
}

private void CreateEnemySet(int numEnemy)
{
    for (int i = 0; i < numEnemy; i++)
    {
        PatrolEnemy enemy = new PatrolEnemy();
        mTheSet.Add(enemy);
    }
}
```

3. 添加 `UpdateSet()` 函数，用于更新所有敌人对象。记得返回一个计数变量，以跟踪英雄被抓住的次数。

```
public int UpdateSet(GameObject hero)
{
    int count = 0;
    foreach (var enemy in mTheSet)
    {
        if (enemy.UpdatePatrol(hero))
            count++;
    }
    return count;
}
```

4. 最后，包含一个 `DrawSet()` 函数，循环遍历每个敌人并调用其绘制函数。

```
public void DrawSet()
{
    foreach (var enemy in mTheSet)
        enemy.Draw();
}
```

## 修改 `GameState` 类

在 `GameState` 类中需要实现的唯一更改是使用新的 `PatrolEnemySet` 类，而不是 `PatrolEnemy` 类。在下面的代码中，`mEnemies` 使用了 `PatrolEnemySet` 的构造函数、更新和绘制函数，替代了 `PatrolEnemy` 的函数。

```
public class GameState
{
    PlayerControlHero mHero;
    PatrolEnemySet mEnemies;
    int mNumCaught = 0;

    public GameState()
    {
        mEnemies = new PatrolEnemySet();
        mHero = new PlayerControlHero(new Vector2(5, 5));
    }

    public void UpdateGame()
    {
        mHero.UpdateHero();
        mNumCaught += mEnemies.UpdateSet(mHero);
    }

    public void DrawGame()
    {
        mHero.Draw();
        mEnemies.DrawSet();
        FontSupport.PrintStatus("Caught=" + mNumCaught.ToString(), null);
    }
}
```

## 小结

在本章中，你学习了如何使用有限状态机为游戏对象创建自主行为。通过将游戏对象的行为分解为一组规则（以状态和转换条件的形式表述），你可以应用这里描述的技术来实现任意数量的行为。

# 第 6 章 游戏对象状态与半自主行为

## 快速参考

**目的** | **操作**
--- | ---
支持游戏对象的半自主行为 | 定义一个有限状态机，步骤如下：<br>1. 确定该状态机的行为。<br>2. 将不同的行为分组到独立的状态中。<br>3. 定义状态之间转换的触发条件，以及触发的方式和时机。
实现有限状态机 | 1. 定义一个新类来封装行为。<br>2. 为每个状态定义一个`enum`枚举。<br>3. 定义一个`Update()`函数，其中包含针对每个状态的`switch`或`case`语句。<br>4. 为每个状态定义一个独立的状态服务函数。
为有限状态机引入不可预测性 | 例如在位置计算或状态持续时间中加入随机性。
支持具有有限状态机行为的多个对象实例 | 1. 定义一个新类，其中包含一个有限状态机对象的集合。<br>2. 在新类中实现`Update()`和`Draw()`函数，遍历集合并调用集合中每个有限状态机对象对应的`Update()`和`Draw()`函数。例如，`SpinningArrowSet`类包含了`SpinningArrow`对象的集合，其`Update()`和`Draw()`函数会遍历并调用集合中每个`SpinningArrow`对象的对应函数。
在区域之间巡逻 | 1. 将巡逻区域定义为状态。<br>2. 在每个区域内随机生成一个位置。<br>3. 将巡逻对象向新区域移动，直到足够接近边界。<br>4. 转换到新状态或新区域。
在巡逻中加入不可预测性 | 在生成每个区域的目标位置以及计算下一个状态时加入随机性。
巡逻区域间的平滑过渡 | 集成归航功能，使巡逻对象逐渐转向目标位置：<br>1. 计算从巡逻对象到目标位置的向量。<br>2. 计算该向量与巡逻对象前方方向向量的点积。<br>3. 根据两个向量叉积的符号，决定巡逻对象顺时针或逆时针转向。
确保巡逻的敌人不会围绕目标位置打转 | 加入一个倒计时器，强制转换到新状态。
让巡逻的敌人追逐英雄 | 支持一个使用英雄位置作为目标位置的状态。在此情况下，重要的是要记住：当英雄距离足够远时，要退出追逐英雄的状态。
创建多个巡逻敌人 | 定义一个敌人巡逻集合，其中包含多个巡逻敌人的实例。

## 第 7 章 精灵、相机、动作！

完成本章后，你将能够：

- 理解精灵表动画的组成部分
- 使用精灵表创建自己的动画
- 操控游戏相机
- 为游戏项目添加音乐和音效

本章将介绍许多常见的附加概念，这些概念对于创建功能完整、完备的游戏项目是必需的，但之前的章节并未涉及。这些概念包括：通过精灵表实现的动画、游戏中的相机操控，以及用于背景音乐和提示音效的音频。动画、相机操控和音频通常并非创建核心游戏机制所必需；然而，加入它们可以通过为游戏中的特定动作提供定制化的反馈，为最终用户带来更丰富的体验。

## 精灵动画

在游戏中，你常常希望角色或游戏对象看起来处于运动之中。虽然之前的章节介绍了如何在屏幕上移动游戏对象来制造运动感，但由于图像本身是静态的，它们可能仍会感觉有些呆板。为了解决这个问题，你可以使用动画。如你所知，动画是通过快速连续显示相关的图像来营造运动感——游戏中的动画也不例外。通常，动画用于简单的动作，如行走和奔跑，以及更复杂的动作，如战斗打击或舞蹈动作。本节将展示如何通过图像序列和精灵表为对象添加运动效果。

### 精灵动画项目

本项目演示如何让两个动画角色在屏幕上移动。你可以调整每个角色的动画速度，以便在屏幕上创造出更流畅的运动感。图[7-1]展示了本项目运行的一个示例。

![](img/index-191_1.jpg)

***图 7-1.** 精灵动画项目（放大视图）*

项目的控制方式如下：

- **右摇杆（方向键）** – 移动角色
- **左摇杆的 X 轴（A/D 键）** – 控制动画速度
- **按钮 A（K 键）** – 选择左侧角色
- **按钮 B（L 键）** – 选择右侧角色

项目的目标如下：

- 体验精灵动画所涉及的组件
- 理解 `MonoGame SpriteBatch` 对精灵动画提供的支持

创建项目的步骤如下：

1. 了解精灵表的概述。
2. 创建一个 `SpritePrimitive` 类。
3. 修改 `GameState` 类以包含新创建的精灵功能。

![](img/index-192_1.jpg)

![](img/index-192_2.png)

在开始之前，将以下资源添加到你的内容项目中，该资源可在 `Chapter07\SourceCode\Resources` 文件夹中找到：

- `SimpleSpriteSheet.png`

#### 精灵表概述

为了实现动画，游戏通常使用所谓的精灵，更具体地说，是*精灵表*。*精灵表*是一种图像，它将一个动画分割成一行或多行、一列或多列（*R* × *C*）。例如，在图[7-2]中，你可以看到一个 4×2 的精灵表，其中包含两个独立的动画。这些动画描绘了一个角色向右和向左行走。在这个例子中，动画被分成了不同的行；但实际情况并不总是如此。精灵表的组织方式通常由其创建者决定。

***图 7-2.** 描绘游戏角色向右和向左行走所需的各个帧*

举一个更具体的例子，请看图[7-2]中精灵表的顶行。这一行的图像描绘了角色向右行走。为了实现这一效果，必须按照从左到右、顺序 1、2、3、4 依次显示每个角色图像。在显示完最后一个角色图像后，动画会循环回该行的第一个图像。图[7-3]展示了一个示例。

***图 7-3.** 循环播放的精灵动画序列*


既然你已经了解了精灵表单的一般用途，下面快速了解一下实现此类行为所需的数学计算。假设精灵表单是 `4×2`，图像分辨率为 `256×128` 像素，可以推算出每个精灵的分辨率为 `256/4×128/2`，即 `64×64` 像素。

尽管这个公式对这个特定的精灵表单示例很有效，但你需要一个更通用的方程来实现一个能够处理包含不同数量和分辨率的精灵的精灵表单的类。

## 第 7 章 ■ 精灵、相机、动作！

不过，这仍然相当容易计算。假设精灵表单的像素分辨率为 `P`×`Q`，其中 `P` 表示像素宽度，`Q` 表示像素高度，那么表单中每个精灵的分辨率就等于 `P`/`R`×`Q`/`C`，其中 `R` 和 `C` 分别表示行数和列数。

例如，如果一个精灵表单的像素分辨率为 `256×256`，其行数和列数为 `4×4`，那么每个精灵的分辨率为 `256/4×256/2`，即 `64×64` 像素。通常，精灵表单由相同大小的精灵组成，以便于轻松定位每个精灵。但也存在包含不同大小精灵的精灵表单；不过，这时你需要更复杂的计算来单独提取每个精灵。

掌握了精灵表单的基础知识后，你现在可以着手创建精灵类了。

### 创建 `SpritePrimitive` 类

1. 首先创建一个名为 `SpritePrimitive` 的新类，继承自 `GameObject`。添加用于行数、列数、内边距以及精灵表单宽度和高度的实例变量。内边距变量用于定义每帧或每个精灵之间的间距（如果需要）。

   **注意** 精灵表单的内边距取决于其创建者。通常，精灵表单在所有边上都包含一致的内边距。

   ```csharp
   public class SpritePrimitive : GameObject
   {
       private int mNumRow, mNumColumn, mPaddings;
       private int mSpriteImageWidth, mSpriteImageHeight;

       #region Per Animation setting
       ...
       #endregion
       ...
   }
   ```

2. 现在创建以下变量以支持精灵动画：

   ```csharp
   private int mUserSpecifedTicks;
   private int mCurrentTick;
   private int mCurrentRow, mCurrentColumn;
   private int mBeginRow, mEndRow;
   private int mBeginCol, mEndCol;
   ```

   - `mUserSpecifedTicks` 记录切换到下一帧之前的机器滴答数。
   - `mCurrentTick` 用于记录自当前帧开始显示以来的滴答数。
   - `mCurrentRow` 和 `mCurrentColumn` 用于显示当前帧的行和列。
   - `mBeginRow`、`mEndRow`、`mBeginCol` 和 `mEndCol` 用于跟踪动画开始和结束的帧。

## 第 7 章 ■ 精灵、相机、动作！

3. 添加一个构造函数，将变量初始化为默认值。确保支持文件名、位置和大小的参数，以及精灵表单所含的行数、列数和内边距。

   ```csharp
   public SpritePrimitive(String image, Vector2 position, Vector2 size,
       int rowCounts, int columnCount, int padding) :
       base(image, position, size)
   {
       mNumRow = rowCounts;
       mNumColumn = columnCount;
       mPaddings = padding;
       mSpriteImageWidth = mImage.Width / mNumRow;
       mSpriteImageHeight = mImage.Height / mNumColumn;
       mUserSpecifedTicks = 1;
       mCurrentTick = 0;
       mCurrentRow = 0;
       mCurrentColumn = 0;
       mBeginRow = mBeginCol = mEndRow = mEndCol = 0;
   }
   ```

4. 现在为变量创建 get 和 set 访问器，如下代码所示：

   ```csharp
   public int SpriteBeginRow
   {
       get { return mBeginRow; }
       set { mBeginRow = value; mCurrentRow = value; }
   }

   public int SpriteEndRow
   {
       get { return mEndRow; }
       set { mEndRow = value; }
   }

   public int SpriteBeginColumn
   {
       get { return mBeginCol; }
       set { mBeginCol = value; mCurrentColumn = value; }
   }

   public int SpriteEndColumn
   {
       get { return mEndCol; }
       set { mEndCol = value; }
   }

   public int SpriteAnimationTicks
   {
       get { return mUserSpecifedTicks; }
       set { mUserSpecifedTicks = value; }
   }
   ```

## 第 7 章 ■ 精灵、相机、动作！


```csharp
5. 接下来，创建一个公共方法，用于设置动画的起始帧和结束帧。为此，你必须知道起始帧所在的行和列。

此外，还需允许修改滴答间隔（tick interval），该值指定动画切换帧的频率。滴答间隔越小，动画速度越快。

public void SetSpriteAnimation(int beginRow, int beginCol, int endRow, int endCol,
    int tickInterval)
{
    mUserSpecifedTicks = tickInterval;
    mBeginRow = beginRow;
    mBeginCol = beginCol;
    mEndRow = endRow;
    mEndCol = endCol;
    mCurrentRow = mBeginRow;
    mCurrentColumn = mBeginCol;
    mCurrentTick = 0;
}
```

6. 创建 `Update()` 函数。每次更新时，递增当前滴答数并检查滴答时间是否已到。如果已到，则重置当前滴答并移动到下一个精灵帧。当当前帧等于行内最后一帧时，将当前帧重置为行内第一帧。

```csharp
public override void Update()
{
    base.Update();
    mCurrentTick++;
    if (mCurrentTick > mUserSpecifedTicks)
    {
        mCurrentTick = 0;
        mCurrentColumn++;
        if (mCurrentColumn > mEndCol)
        {
            mCurrentColumn = mBeginCol;
            mCurrentRow++;
            if (mCurrentRow > mEndRow)
                mCurrentRow = mBeginRow;
        }
    }
}
```

7. 现在该创建 `Draw()` 函数了。首先，需要通过调用 `Camera` 类的 `ComputePixelRectangle()` 函数来创建显示图像的目标矩形。然后添加一个源矩形，指定精灵表单中将被映射到目标矩形的帧。这一步通过所需帧的左上角位置（考虑内边距）以及精灵图像的宽度和高度来实现。最后，定义旋转原点，并使用 `Game1.sSpriteBatch.Draw()` 函数调用绘制目标矩形。

第 7 章 ■ 精灵、相机、动作！

```csharp
public override void Draw()
{
    // 定义纹理的位置和大小
    Rectangle destRect = Camera.ComputePixelRectangle(Position, Size);
    int imageTop = mCurrentRow * mSpriteImageWidth;
    int imageLeft = mCurrentColumn * mSpriteImageHeight;

    // 定义从精灵表单中绘制的区域
    Rectangle srcRect = new Rectangle(
        imageLeft + mPaddings,
        imageTop + mPaddings,
        mSpriteImageWidth, mSpriteImageHeight);

    // 定义旋转原点
    Vector2 org = new Vector2(mSpriteImageWidth/2, mSpriteImageHeight/2);

    // 绘制纹理
    Game1.sSpriteBatch.Draw(
        mImage,
        destRect,                 // 像素空间中要绘制的区域
        srcRect,                  // 精灵表单上的矩形
        Color.White,              //
        mRotateAngle,             // 旋转角度（顺时针）
        org,                      // 图像参考位置
        SpriteEffects.None, 0f);

    if (null != Label)
        FontSupport.PrintStatusAt(Position, Label, LabelColor);
}
```

现在你将修改 `GameState` 类以使用 `SpritePrimitive` 类。

修改 `GameState` 类

1. 首先添加用于精灵动画速度、主要精灵原语以及当前选中的精灵原语的变量。

```csharp
const int kSpriteSpeedFactor = 10;   // 值 1 对应 10 个滴答的更新间隔
SpritePrimitive mHero, mAnotherHero;
SpritePrimitive mCurrent;
```

2. 然后修改构造函数，使用如下代码中的值初始化实例变量：

```csharp
public GameState()
{
    mHero = new SpritePrimitive(
        "SimpleSpriteSheet",
        new Vector2(20, 30), new Vector2(10, 10),
        4,        // 行数
        2,        // 列数
        0);       // 图像之间的内边距

    mAnotherHero = new SpritePrimitive(
        "SimpleSpriteSheet",
        new Vector2(80, 30), new Vector2(10, 10),
        4,        // 行数
        2,        // 列数
        0);       // 图像之间的内边距

    // 让 mHero 向左走，mAnotherHero 向右走
    mHero.SetSpriteAnimation(0, 0, 0, 3, 10);         // 慢速
    mAnotherHero.SetSpriteAnimation(1, 0, 1, 3, 5);   // 两倍速
    mCurrent = mAnotherHero;
}
```

![](img/index-197_1.jpg)

3. 请记住，`mHero.SetSpriteAnimation(0, 0, 0, 3, 10);` 表示该动画将……（原文在此截断）


从帧 `0, 0` 开始，一直延续到帧 `0, 3`。其中 `10` 表示切换至下一帧前的滴答数。下图直观展示了帧编号系统。

## 4. 接下来，在 `UpdateGame()` 函数中执行以下步骤：

a. 通过调用两个英雄的 `Update()` 函数来更新它们：

```csharp
public void UpdateGame()
{
    mHero.Update();
    mAnotherHero.Update();
    UserControlUpdate();
}
```

b. 实现 `UserControlUpdate()` 函数，具体包括：

- 通过 A 和 B 按钮切换当前选中的英雄
- 按下 X 或 Y 按钮时旋转图像
- 将右摇杆映射为当前英雄的位置移动
- 将左摇杆映射为英雄的动画速度

```csharp
private void UserControlUpdate()
{
    #region Selecting Hero
    if (InputWrapper.Buttons.A == ButtonState.Pressed)
        mCurrent = mHero;
    if (InputWrapper.Buttons.B == ButtonState.Pressed)
        mCurrent = mAnotherHero;
    mCurrent.Position += InputWrapper.ThumbSticks.Right;
    #endregion

    #region Specifying rotation
    if (InputWrapper.Buttons.X == ButtonState.Pressed)
        mCurrent.RotateAngleInRadian += MathHelper.ToRadians(1);
    if (InputWrapper.Buttons.Y == ButtonState.Pressed)
        mCurrent.RotateAngleInRadian += MathHelper.ToRadians(-1);
    #endregion

    #region spriteSheet Update
    if (InputWrapper.ThumbSticks.Left.X == 0)
    {
        mCurrent.SpriteEndColumn = 0; // Stops the animation
    }
    Else
    {
        float useX = InputWrapper.ThumbSticks.Left.X;
        mCurrent.SpriteEndColumn = 3;
        if (useX < 0)
        {
            mCurrent.SpriteBeginRow = 1;
            mCurrent.SpriteEndRow = 1;
            useX *= -1f;
        }
        else
        {
            mCurrent.SpriteBeginRow = 0;
            mCurrent.SpriteEndRow = 0;
        }
        mCurrent.SpriteAnimationTicks = (int)((1f - useX) * kSpriteSpeedFactor);
    }
    #endregion
}
```

![](img/index-199_1.jpg)

## 5. 最后，修改 `DrawGame()` 函数，使其能够同时绘制两个英雄：

```csharp
public void DrawGame()
{
    mHero.Draw();
    mAnotherHero.Draw();
}
```

## 精灵碰撞

在前面的项目中，你已经了解了如何利用精灵表原理制作动画。然而，如果在动画的不同阶段使用纹理，之前创建的像素级精确碰撞检测函数将无法正常工作。这是因为你的像素碰撞检测函数假定所使用的纹理是静态的。在本节中，你将学习如何为动画精灵实现像素级精确碰撞。

### 精灵碰撞项目

该项目演示了如何在屏幕上移动一个角色，并使其与其他几个对象进行像素级精确碰撞。角色本身将通过精灵表制作动画。项目会在屏幕左上角显示当前碰撞状态。图 7-4 展示了该项目的运行示例。

***图 7-4.** 正在运行的精灵碰撞项目；即使是精灵角色，该项目也能精确检测碰撞* 192

项目的控制方式如下：

- **右摇杆（方向键）** – 移动选中的对象
- **左摇杆（WSAD 键）** – 移动英雄
- **左右扳机（M 和 N 键）** – 旋转选中的对象
- **A 按钮（K 键）** – 选中花朵
- **B 按钮（L 键）** – 选中左下方的飞机（火箭状物体）

项目目标如下：

- 实现精灵图像的逐像素碰撞
- 为用于共享图像的颜色数据实现高效的存储系统

项目创建步骤如下：

1. 修改 `TexturedPrimitive` 类，添加新的访问器。
2. 修改 `SpritePrimitive` 类，添加新的访问器。
3. 修改 `TexturedPrimitivePixelCollide` 分部类，以支持逐像素碰撞。
4. 修改 `GameState` 类，使其应用上述项目中的更改。

在开始之前，将以下资源（位于 `Chapter07\SourceCode\Resources` 文件夹中）添加到你的内容项目中：

- `Flower.png`
- `Target.png`

### 修改 `TexturedPrimitive` 类


为了支持精灵的像素级精确碰撞检测，你需要修改 `TexturedPrimitive` 类。具体做法是为精灵在精灵表中的位置和大小添加访问器。默认情况下，将这些访问器设置为图像左上角和精灵表的大小。请注意，在以下代码中，这些访问器被定义为虚函数。

通过将它们定义为虚函数，你可以让那些继承自 `TexturedPrimitive` 类的子类重写这些访问器，从而返回它们所需的值。

```
protected virtual int SpriteTopPixel { get { return 0; } }

protected virtual int SpriteLeftPixel { get { return 0; } }

protected virtual int SpriteImageWidth { get { return mImage.Width; } }

protected virtual int SpriteImageHeight { get { return mImage.Height; } }
```

### 修改 `SpritePrimitive` 类

重写父类的访问器，以返回当前精灵在精灵表中正确的左上角位置和大小：

```
#region override to support per-pixel collision

protected override int SpriteTopPixel
{
    get { return mCurrentRow * mSpriteImageHeight; }
}

protected override int SpriteLeftPixel
{
    get { return mCurrentColumn * mSpriteImageWidth; }
}

protected override int SpriteImageWidth
{
    get { return mSpriteImageWidth; }
}

protected override int SpriteImageHeight
{
    get { return mSpriteImageHeight; }
}

#endregion
```

接下来，你将修改之前创建的 `TexturedPrimitivePixelCollide` 分部类（该类用于处理纹理的像素级精确碰撞），使其能够适应不同的精灵。

### 修改 `TexturedPrimitivePixelCollide` 分部类

1. 修改 `PixelTouches()` 函数，使用新创建的 `SpriteImageWidth` 和 `SpriteImageHeight` 变量。你可以在下面的代码中看到这一改动。函数的其余部分保持不变。

```
public bool PixelTouches(TexturedPrimitive otherPrim, out Vector2 collidePoint)
{
    ...
    if (touches)
    {
        ...
        int i = 0;
        while ( (!pixelTouch) && (i<SpriteImageWidth) )
        {
            int j = 0;
            while ( (!pixelTouch) && (j<SpriteImageHeight) )
            {
                ...
            }
            ...
        }
    }
    ...
}
```

2. 现在，在 `GetColor()` 函数中，你需要找到当前精灵帧在精灵表中的正确像素位置，以便返回正确的颜色。为此，使用 `SpriteTopPixel` 和 `SpriteLeftPixel`，如下面的代码所示：

```
private Color GetColor(int i, int j)
{
    return mTextureColor[((j+SpriteTopPixel) * mImage.Width) + i + SpriteLeftPixel];
}
```

3. 接下来，你需要更改坐标空间之间的转换方式。此转换的总体目的保持不变；但由于你不再需要整个图像，你可以引用精灵的大小而不是图像的大小。你可以在下面的代码中看到这一变化：

```
private Vector2 IndexToCameraPosition(int i, int j, Vector2 xDir, Vector2 yDir)
{
    float x = i * Width / (float)(SpriteImageWidth - 1);
    float y = j * Height / (float)(SpriteImageHeight- 1);
    Vector2 r = Position
        + (x - (mSize.X * 0.5f)) * xDir
        - (y - (mSize.Y * 0.5f)) * yDir;
    return r;
}

private Vector2 CameraPositionToIndex(Vector2 p, Vector2 xDir, Vector2 yDir)
{
    Vector2 delta = p - Position;
    float xOffset = Vector2.Dot(delta, xDir);
    float yOffset = Vector2.Dot(delta, yDir);
    float i = SpriteImageWidth * (xOffset / Width);
    float j = SpriteImageHeight * (yOffset / Height);
    i += SpriteImageWidth / 2;
    j = (SpriteImageHeight / 2) - j;
    return new Vector2(i, j);
}
```

4. 为了让多个图像共享相同的颜色数据，请使用字典数据结构。通过使用字典数据结构，同一个图像的多个实例可以共享相同的颜色信息，从而减少添加多个相同游戏对象实例所带来的部分性能影响。

■ **注意** `dictionary` 是一种数据结构，它为每个值包含一个唯一的键，从而在查找特定值时提供快速的查找。

```csharp
public partial class TexturedPrimitive
{
    ...
    #region Static support for sharing color data across same image
    static Dictionary<String, Color[]> sTextureData =
        new Dictionary<string, Color[]>();

    static private Color[] LoadColorInfo(String imageName, Texture2D image)
    {
        Color[] imageData = new Color[image.Width * image.Height];
        image.GetData(imageData);
        sTextureData.Add(imageName, imageData);
        return imageData;
    }
    #endregion
    ...
}
```

5. 最后，修改 `ReadColorData()` 函数，使其使用新创建的字典和 `LoadColorInfo()` 函数：

```csharp
private void ReadColorData()
{
    if (sTextureData.ContainsKey(mImageName))
        mTextureColor = sTextureData[mImageName];
    else
        mTextureColor = LoadColorInfo(mImageName, mImage);
}
```

最后，你将修改 `GameState` 类，以使用新创建的精灵碰撞。

## 修改 `GameState` 类

1. 首先，添加英雄精灵、花朵纹理、四个纹理平面、当前选中的纹理以及显示碰撞状态和位置所需的变量。你可以在下面的代码中看到这些变化：

```csharp
public class GameState
{
    const int kSpriteSpeedFactor = 10; // Value of 1 maps to updates of 10 ticks
    SpritePrimitive mHero; // Hero sprite
    const int kNumPlanes = 4;
    TexturedPrimitive[] mPlane; // The planes
    TexturedPrimitive mFlower; // The large background
    TexturedPrimitive mCurrentPrim; // Refer to either plane or flower

    // Support for displaying of collision
    TexturedPrimitive mHeroTarget; // Where latest hero pixel collision happened
    bool mHeroPixelCollision; // If there is a pixel collision for the hero
    bool mHeroBoundCollision; // If there is an image-bound collision for the hero
    public GameState()
    {
        ...
    }
    ...
}
```

2. 接下来，在构造函数中用下面的默认值初始化这些变量：

```csharp
public GameState()
{
    // Set up the flower ...
    mFlower = new TexturedPrimitive("Flower", new Vector2(50, 35), new Vector2(60, 60));

    // Planes
    mPlane = new TexturedPrimitive[kNumPlanes];
    mPlane[0] =
        new TexturedPrimitive("PatrolEnemy", new Vector2(10, 15), new Vector2(5, 10));
    mPlane[1] =
        new TexturedPrimitive("PatrolEnemy", new Vector2(90, 15), new Vector2(5, 10));
    mPlane[2] =
        new TexturedPrimitive("PatrolEnemy", new Vector2(90, 55), new Vector2(5, 10));
    mPlane[3] =
        new TexturedPrimitive("PatrolEnemy", new Vector2(10, 55), new Vector2(5, 10));
    mHeroTarget = new TexturedPrimitive("Target", new Vector2(0, 0), new Vector2(3, 3));
    mCurrentPrim = mPlane[0];
    mHeroBoundCollision = false;
    mHeroPixelCollision = false;
    mHero = new SpritePrimitive(
        "SimpleSpriteSheet",
        new Vector2(20, 30), new Vector2(10, 10),
        4, // Number of rows
        2, // Number of columns
        0); // Padding between images

    // Start Hero by walking left and AnotherHero by walking right
    mHero.SetSpriteAnimation(0, 0, 0, 3, 10);
}
```

3. 在更新函数中，调用即将实现的 `CollisionUpdate()` 函数：

```csharp
public void UpdateGame()
{
    mHero.Position += InputWrapper.ThumbSticks.Left;
    mHero.Update();
    CollisionUpdate();
    UserControlUpdate();
}
```

4. 现在创建 `CollisionUpdate()` 函数，用于处理游戏中不同对象之间的所有碰撞。注意，尽管英雄使用循环来检测自身与平面之间的碰撞，但循环内部的逻辑与花朵碰撞所使用的逻辑基本相同。

```csharp
private void CollisionUpdate()
{
    Vector2 pixelCollisionPosition = Vector2.Zero;

    #region Collide the hero with the flower
    mHeroBoundCollision = mHero.PrimitivesTouches(mFlower);
    mHeroPixelCollision = mHeroBoundCollision;
    if (mHeroBoundCollision)
    {
        mHeroPixelCollision =
            mHero.PixelTouches(mFlower, out pixelCollisionPosition);
        if (mHeroPixelCollision)
            mHeroTarget.Position = pixelCollisionPosition;
    }
    #endregion

    #region Collide the hero with planes
    int i = 0;
```

```csharp
while ((!mHeroPixelCollision) && (i < kNumPlanes))
{
    mHeroBoundCollision = mPlane[i].PrimitivesTouches(mHero);
    mHeroPixelCollision = mHeroBoundCollision;
    if (mHeroBoundCollision)
    {
        mHeroPixelCollision =
            mPlane[i].PixelTouches(mHero, out pixelCollisionPosition);
        if (mHeroPixelCollision)
            mHeroTarget.Position = pixelCollisionPosition;
    }
    i++;
}
#endregion
}
```

## 第 7 章 ■ SpriteS，摄像机，动作！

5. 现在可以修改`UserControlUpdate()`函数来处理英雄选择和英雄与花的旋转。在该函数中，映射英雄和花的控制。记得添加用于在所选对象之间切换的按钮。

```csharp
private void UserControlUpdate()
{
    #region Selecting Hero
    if (InputWrapper.Buttons.A == ButtonState.Pressed)
        mCurrentPrim = mFlower;
    if (InputWrapper.Buttons.B == ButtonState.Pressed)
        mCurrentPrim = mPlane[0];
    mCurrentPrim.Position += InputWrapper.ThumbSticks.Right;
    #endregion

    #region Specifying hero rotation
    if (InputWrapper.Buttons.X == ButtonState.Pressed)
        mHero.RotateAngleInRadian += MathHelper.ToRadians(1);
    if (InputWrapper.Buttons.Y == ButtonState.Pressed)
        mHero.RotateAngleInRadian += MathHelper.ToRadians(-1);
    #endregion

    #region Specifying flower rotation
    mCurrentPrim.RotateAngleInRadian += MathHelper.ToRadians(
        InputWrapper.Triggers.Left);
    mCurrentPrim.RotateAngleInRadian -= MathHelper.ToRadians(
        InputWrapper.Triggers.Right);
    #endregion

    #region Sprite Sheet Update
    ...
    #endregion
}
```

6. 最后，在`DrawGame()`函数中，调用每个游戏对象对应的`Draw()`函数，并将英雄当前的碰撞状态打印到屏幕上：

```csharp
public void DrawGame()
{
    mFlower.Draw();
    mHero.Draw();
    foreach (var p in mPlane)
        p.Draw();
    if (mHeroPixelCollision)
        mHeroTarget.Draw();
    FontSupport.PrintStatus("Collisions Bound(" + mHeroBoundCollision +
        ") Pixel(" + mHeroPixelCollision + ")", null);
}
```

![](img/index-207_1.jpg)

## 第 7 章 ■ SpriteS，摄像机，动作！

## 移动和缩放摄像机

在迄今为止构建的示例游戏中，摄像机视图一直保持静态位置和静态缩放级别。在本节中，你将学习如何向`Camera`类添加缩放和移动功能。通过创建功能更全面的`Camera`类，你将能够重现许多 2D 游戏中常见的摄像机效果。例如，缩放可以让用户将注意力集中在屏幕的特定部分。此外，你可以利用缩放来创建拉远效果，让玩家一次性在屏幕上看到更多的游戏世界。移动摄像机则可以提供平移到兴趣点以及将摄像机附着到英雄角色或游戏对象上的能力。通过将摄像机附着到英雄角色上，你可以轻松复现横向卷轴游戏和俯视角冒险游戏中常见的第一人称视角。

### 摄像机缩放移动项目

本项目演示了如何使用游戏手柄操纵摄像机的 position 和缩放级别。你将看到摄像机如何相对于大纹理和英雄角色进行移动。你可以控制英雄角色，摄像机将追随英雄角色，使其保持在游戏窗口内。图[7-5]展示了该项目运行的一个示例。

***图 7-5.** *摄像机缩放移动项目，放大了花朵游戏对象的一部分* 200

![](img/index-208_1.png)

项目的控制方式如下：

- **右摇杆（箭头键）** 移动摄像机窗口
- **左摇杆（WSAD 键）** 移动英雄
- **A 键（K 键）** 缩小
- **B 键（L 键）** 放大
- **X 和 Y 键（J 和 I 键）** 旋转英雄

项目的目标如下：

- 在`Camera`类中实现移动和缩放功能
- 理解如何将感兴趣的游戏对象保持在摄像机窗口内

创建项目的步骤如下：

1. 修改`Camera`类以容纳新功能。
2. 修改`GameState`类以使用摄像机的新功能。

修改`Camera`类

```markdown
1. 首先，在你的 `Camera` 类中，添加一个静态的 `move-camera` 函数，该函数接受位置变化并将其应用于相机的原点：

```csharp
static public void MoveCameraBy(Vector2 delta)
{
    sOrigin += delta;
}
```

2. 现在你可以创建相机的缩放功能了。先考虑下图所示的情况。该图展示了通过增大相机窗口尺寸来实现缩小效果所需的变量。

第 7 章 ■ 精灵、相机、动作！

请注意，内部的黑色矩形由标记为 `old` 的变量定义——具体来说是旧的原点、宽度和高度。要定义外部的红色矩形，你必须计算所有新值。你可以通过将宽度和高度的变化量加到相机的旧宽度和旧高度上，轻松地计算出新的宽度和高度。在图中，这个变化量被定义为 `dx` 和 `dy`。但由于矩形是居中的，总变化量是 `2dx` 和 `2dy`。有了这些新信息，你可以推导出以下公式：

`newW = oldW + 2 • ∆x`

`newH = oldH + 2 • ∆y`

因此，以下结论成立：

`∆x = (newW − oldW) / 2`

`∆y = (newH − oldH) / 2`

3. 现在你已理解所需的数学原理，可以为相机创建缩放函数了。通过传入期望的变化量，保存旧的宽度和高度，计算新的宽度和高度，然后将变化量应用到原点上。

你可以按照以下代码中定义的过程来实现：

```csharp
static public void ZoomCameraBy(float deltaX)
{
    float oldW = sWidth;
    float oldH = sHeight;
    sWidth = sWidth + deltaX;
    sRatio = -1f;
    cameraWindowToPixelRatio();
    float dx = 0.5f * (sWidth - oldW);
    float dy = 0.5f * (sHeight - oldH);
    sOrigin -= new Vector2(dx, dy);
}
```

现在你的 `Camera` 类已经支持所需的操作，你可以在 `GameState` 类中利用相机的新功能了。

## 修改 `GameState` 类

1. 首先修改构造函数，用下面的值初始化你的游戏对象。注意，花朵游戏对象被用作参考，以便你观察相机的变化。飞机对象用于演示游戏对象在屏幕外的行为。最后，英雄角色为相机提供了一个应该保持在屏幕上的目标。

第 7 章 ■ 精灵、相机、动作！

```csharp
public GameState()
{
    // 设置花朵 ...
    mFlower = new TexturedPrimitive("Flower",
        new Vector2(50, 35), new Vector2(350, 350));

    // 飞机
    mPlane = new TexturedPrimitive[kNumPlanes];
    mPlane[0] = new TexturedPrimitive("PatrolEnemy",
        new Vector2(20, -80), new Vector2(20, 40));
    mPlane[1] = new TexturedPrimitive("PatrolEnemy",
        new Vector2(150, -100), new Vector2(20, 40));
    mPlane[2] = new TexturedPrimitive("PatrolEnemy",
        new Vector2(150, 120), new Vector2(20, 40));
    mPlane[3] = new TexturedPrimitive("PatrolEnemy",
        new Vector2(20, 170), new Vector2(20, 40));

    mHeroTarget = new TexturedPrimitive("Target", new Vector2(0, 0), new Vector2(3, 3));
    mHeroBoundCollision = false;
    mHeroPixelCollision = false;
    mHero = new SpritePrimitive(
        "SimpleSpriteSheet",
        new Vector2(10, 10),
        new Vector2(10, 10),
        4, // 行数
        2, // 列数
        0); // 图像之间的间距

    // 让英雄角色向左行走，另一个英雄角色向右行走
    mHero.SetSpriteAnimation(0, 0, 0, 3, 10); // 慢速
}
```

2. 对象正确初始化后，将以下更改添加到更新函数中。

下面的代码显示，更新函数被分成了几个服务函数（防止函数变得过大且难以阅读）。

a. 首先使用游戏手柄的左摇杆来改变英雄角色的当前位置。

b. 检测英雄角色与花朵之间、英雄角色与飞机之间的任何碰撞。使用你之前创建的逐像素碰撞检测函数来完成。

c. 将你在 `Camera` 类中创建的相机操作绑定到游戏手柄的 A、B 按钮（用于放大和缩小）以及右摇杆（用于改变位置）上，从而应用这些相机操作。
```

```markdown
`d.` 你需要确保英雄角色始终保持在相机窗口内。为此，每当英雄到达屏幕边缘时，就需要移动相机。先前创建的相机窗口碰撞状态非常适合这一需求。通过检测英雄角色与相机边框的碰撞类型，你可以沿正确的方向移动相机位置，使英雄始终显示在屏幕上。

第 7 章 ■ 精灵、相机、动作！

`e.` 最后，记得支持英雄旋转，并根据英雄角色的移动方向应用正确的精灵动画。

```csharp
public void UpdateGame()
{
    // 通过拇指摇杆改变英雄位置
    Vector2 heroMoveDelta = InputWrapper.ThumbSticks.Left;
    mHero.Position += heroMoveDelta;
    mHero.Update();
    CollisionUpdate();

    // 将英雄从碰撞中推回！
    if (mHeroPixelCollision)
        mHero.Position -= heroMoveDelta;

    HeroMovingCameraWindow();
    UserControlUpdate();
}

private void HeroMovingCameraWindow()
{
    Camera.CameraWindowCollisionStatus status = Camera.CollidedWithCameraWindow(mHero);
    Vector2 delta = Vector2.Zero;
    Vector2 cameraLL = Camera.CameraWindowLowerLeftPosition;
    Vector2 cameraUR = Camera.CameraWindowUpperRightPosition;
    const float kChaseRate = 0.05f;
    float kBuffer = mHero.Width * 2f;

    switch (status)
    {
        case Camera.CameraWindowCollisionStatus.CollideBottom:
            delta.Y = (mHero.Position.Y - kBuffer - cameraLL.Y) * kChaseRate;
            break;
        case Camera.CameraWindowCollisionStatus.CollideTop:
            delta.Y = (mHero.Position.Y + kBuffer - cameraUR.Y) * kChaseRate;
            break;
        case Camera.CameraWindowCollisionStatus.CollideLeft:
            delta.X = (mHero.Position.X - kBuffer - cameraLL.X) * kChaseRate;
            break;
        case Camera.CameraWindowCollisionStatus.CollideRight:
            delta.X = (mHero.Position.X + kBuffer - cameraUR.X) * kChaseRate;
            break;
    }
    Camera.MoveCameraBy(delta);
}

private void UserControlUpdate()
{
    #region 指定英雄旋转
    ...
    #endregion

    第 7 章 ■ 精灵、相机、动作！

    #region 精灵表单更新
    ...
    #endregion

    #region 相机控制
    // 使用 A/B 按钮缩放
    if (InputWrapper.Buttons.A == ButtonState.Pressed)
        Camera.ZoomCameraBy(5);
    if (InputWrapper.Buttons.B == ButtonState.Pressed)
        Camera.ZoomCameraBy(-5);

    // 使用右拇指摇杆移动相机
    Camera.MoveCameraBy(InputWrapper.ThumbSticks.Right);
    #endregion
}
```

3. 最后，修改 `DrawGame()` 函数，绘制每个游戏对象并将当前碰撞状态输出到屏幕。

```csharp
public void DrawGame()
{
    mFlower.Draw();
    foreach (var p in mPlane)
        p.Draw();
    mHero.Draw();
    if (mHeroPixelCollision)
        mHeroTarget.Draw();

    FontSupport.PrintStatus("Collisions Bound(" +
        mHeroBoundCollision + ") Pixel(" +
        mHeroPixelCollision + ")", null);
}
```

## 添加音频

通常，游戏中使用的音频效果分为两类。第一类是*背景音频*，包括音乐或环境音效，常用于为游戏的不同部分营造氛围或情绪。第二类是*音效*。音效用途广泛，既可用于通知用户游戏中的动作，也可用于播放英雄角色的脚步声等。通常，音效代表一个特定的动作，由用户或游戏本身触发。这类音效常被视为*音频提示*。

这两类音频的一个重要区别在于控制方式。音效或提示一旦开始播放，就无法停止或调整音量；因此音效通常非常短。而背景音频则可以根据需要随时开始或停止，并且在播放期间可以调整音量。

这些功能对于根据当前 `GameState` 类淡入淡出背景音频，或者完全停止当前背景音轨并开始播放另一个音轨非常有用。

![](img/index-213_1.jpg)

第 7 章 ■ 精灵、相机、动作！

### 音频项目
```

## 在该项目中，与上一个项目一样，你可以移动英雄角色以及摄像机；不过，这个版本在执行各种操作时会触发音效。此外，项目启动时会播放一段背景音乐。图 7-6 展示了该项目运行的一个示例。

图 7-6. 运行音频项目；它看起来与上一个项目相同，但包含了背景音乐和音频提示

该项目的控制方式如下：

- 右摇杆（方向键）——移动摄像机窗口
- 左摇杆（WSAD 键）——移动英雄
- A 按钮（K 键）——拉远镜头
- B 按钮（L 键）——拉近镜头
- X 和 Y 按钮（J 和 I 键）——旋转英雄

该项目的目标如下：

- 理解如何在游戏项目中加入音频
- 理解所使用的两种音频类型之间的区别

## 第 7 章 ■ 精灵、摄像机、动作！

创建该项目的步骤如下：

1. 创建一个 `AudioSupport` 类，以提供所需的新音频功能。
2. 修改 `GameState` 类，加入新添加的音频。

与第 3 章介绍的字体资源类似，音频文件必须先转换成 `xnb` 格式，然后才能被包含到 MonoGame 项目中。我们再次使用 `XNAFormatter` 程序来转换 `Chapter07\SourceCode\Resources` 文件夹中的以下资源：

- `Bounce.wav`
- `Mind_Meld.mp3`
- `Wall.wav`

转换完成后，相应的 `xnb` 文件就可以被包含到 MonoGame 项目中。在 Content 文件夹上右键单击，选择“添加 ➤ 现有项”，或者直接将 `xnb` 文件拖放到 Content 文件夹中。

**注意：** 与图像和字体类似，如果选择将文件拖放到 Content 文件夹，必须记得打开每个音频资源的属性窗口，将“生成操作”字段改为“Content”，并将“复制到输出目录”改为“如果较新则复制”。

### 创建 `AudioSupport` 类

1. 创建一个名为 `AudioSupport` 的新类。将类设为静态，以便在整个项目中轻松访问。创建一个字典数据结构来存储所有音效或音频提示。最后，创建一个实例变量来跟踪背景音频。

```
static public class AudioSupport
{
    // 音效文件
    private static Dictionary<String, SoundEffect> sAudioEffects =
        new Dictionary<string,SoundEffect>();
    // 恒定背景音频
    private static SoundEffectInstance sBackgroundAudio = null;
    ...
}
```

2. 添加一个方法，以便查找所需的音频剪辑。通过名字在字典数据结构中搜索所需的音频剪辑来实现。如果在数据结构中找到剪辑，代码应返回它；否则，应先将缺失的剪辑加载到字典中，然后返回它。

```
static private SoundEffect FindAudioClip(String name)
{
    SoundEffect sound = null;
    if (sAudioEffects.ContainsKey(name))
        sound = sAudioEffects[name];
    else
    {
        sound = Game1.sContent.Load<SoundEffect>(name);
        if (null != sound)
            sAudioEffects.Add(name, sound);
    }
    return sound;
}
```

3. 现在可以创建一个播放音频提示的函数。为此，首先使用刚刚创建的函数找到音频提示，然后调用它的 `Play()` 函数。

```
static public void PlayACue(String cueName)
{
    SoundEffect sound = FindAudioClip(cueName);
    if (null != sound)
        sound.Play();
}
```

4. 添加启动和停止背景音频的功能。要启动剪辑，先找到背景音频，然后通过创建剪辑的新实例来初始化背景音频实例变量。此外，修改其设置并调用 `Play()` 函数。

要停止背景音频，调用它的 `Pause()` 和 `Stop()` 函数，将其音量重置为零，然后通过调用其 `Dispose()` 函数删除该剪辑。

```
static private void StartBg(String name, float level)
{
    SoundEffect bgm = FindAudioClip(name);
    sBackgroundAudio = bgm.CreateInstance();
    sBackgroundAudio.IsLooped = true;
    sBackgroundAudio.Volume = level;
```

```markdown
sBackgroundAudio.Play();

}

static private void StopBg()
{
    if (null != sBackgroundAudio)
    {
        sBackgroundAudio.Pause();
        sBackgroundAudio.Stop();
        sBackgroundAudio.Volume = 0f;
        sBackgroundAudio.Dispose();
    }
    sBackgroundAudio = null;
}
```

5. 接下来，添加一个播放背景音频的函数。该函数用于停止任何现有背景音频，然后以所需的音量级别启动一个新的背景音频文件。利用刚刚创建的函数即可轻松实现。

## 第 7 章 ■ SpriteS、相机、Action！

```
static public void PlayBackgroundAudio(String bgAudio, float level)
{
    StopBg();
    if (("" != bgAudio) || (null != bgAudio))
    {
        level = MathHelper.Clamp(level, 0f, 1f);
        StartBg(bgAudio, level);
    }
}
```

现在音频支持类已完成，你可以在 `GameState` 类中使用它，为各种动作播放音效。

## 修改 `GameState` 类

1. 在游戏初始化时启动背景音频。通过在构造函数中调用 `PlayBackgroundAudio()` 函数来实现：

```
public GameState()
{
    ...
    // 开始背景音频
    AudioSupport.PlayBackgroundAudio("Mind_Meld", 0.4f);
}
```

2. 为了让英雄角色与花朵碰撞时播放 `Bounce.wav` 音频提示，在发生花朵与英雄碰撞时调用 `AudioSupport.PlayACue("Bounce")`：

```
public void UpdateGame()
{
    ...
    // 英雄与花朵的碰撞检测
    mHeroBoundCollision = mHero.PrimitivesTouches(mFlower);
    mHeroPixelCollision = mHeroBoundCollision;
    if (mHeroBoundCollision)
    {
        mHeroPixelCollision = mHero.PixelTouches(mFlower, out pixelCollisionPosition);
        if (mHeroPixelCollision)
        {
            AudioSupport.PlayACue("Bounce");
        }
    }
    ...
}
```

## 第 7 章 ■ SpriteS、相机、Action！

3. 类似地，为了让英雄角色与火箭碰撞时播放 `Wall.wav` 提示，在发生英雄与火箭碰撞时调用 `AudioSupport.PlayACue("Wall")`：

```
public void UpdateGame()
{
    ...
    int i = 0;
    while ((!mHeroPixelCollision) && (i < kNumPlanes))
    {
        mHeroBoundCollision = mPlane[i].PrimitivesTouches(mHero);
        mHeroPixelCollision = mHeroBoundCollision;
        if (mHeroBoundCollision)
        {
            mHeroPixelCollision =
                mPlane[i].PixelTouches(mHero, out pixelCollisionPosition);
            if (mHeroPixelCollision)
            {
                AudioSupport.PlayACue("Wall");
            }
        }
        i++;
    }
    ...
}
```

## 总结

在本章中，你了解了如何为游戏项目添加动画、相机操控和音频。

通过实现这些概念，你可以为玩家在与游戏交互时提供更丰富的体验。动画让你能够通过遍历一系列图像为游戏对象赋予运动并增加真实感。动画为玩家提供诸如角色移动和动作等内容的视觉反馈。

此外，通过实现相机操控，你能够创建更大、更有趣的游戏世界，并引导玩家关注特定的游戏元素。你可以通过基本的移动和缩放功能来实现这一点。

最后，你了解了如何实现两种不同类型的音频：背景音乐和音频提示（即音效）。你可以使用背景音乐来设定游戏的情绪或氛围，并在运行时控制其播放。你可以使用音频提示或音效来增强玩家或游戏的特定动作。音频提示一旦开始播放，便无法修改。

## 第 7 章 ■ SpriteS、相机、Action！

## 快速参考

**目标**

**执行方法**

为对象创建简单动画

在精灵表上确定相应的起始和结束（行，列）位置。

实例化一个 `SpritePrimitive` 对象

1. 在项目中确定并包含所需的精灵表图像，并记下文件名。
2. 使用相应的文件名实例化一个 `SpritePrimitive` 游戏对象。
3. 定义该游戏对象的大小和位置。
4. 配置游戏对象，使其与精灵表上的行数、列数及内边距相对应。

使用 `SpritePrimitive` 定义精灵动画

调用 `SetSpriteAnimation()` 函数，如下所示：

1. 确定动画的起始和结束（行，列）。
2. 将动画的速度定义为随以下数量的函数
```


## `Update()` 函数调用

确保精灵动画显示

在 `GameState.UpdateGame()` 中调用 `SpritePrimitive` 对象的 `Update()` 函数。

为动画精灵支持像素级碰撞

重写 `TexturedPrimitive` 类的纹理尺寸和位置函数，使其返回单个精灵的相应信息。让 `TexturedPrimitivePixelCollide` 类引用这些新定义，即可为单个精灵提供像素级碰撞支持。

移动摄像机

调用 `Camera.MoveCameraBy(deltaMovement)`，其中 `deltaMovement` 表示摄像机位置在 x 和 y 方向上的移动量。

缩放摄像机

调用 `Camera.ZoomCameraBy(deltaSize)`，当 `deltaSize` 为正时摄像机拉远（看到更多游戏窗口内容），为负时摄像机拉近。

让摄像机跟随物体

持续检测物体与摄像机的碰撞（通过调用 `Camera.CollidedWithCameraWindow()`），并相应地移动摄像机位置。关于 `Camera.CollidedWithCameraWindow()` 的详细信息请参考第 3 章。

启动背景音频

调用 `AudioSupport.PlayBackgroundAudio("文件名", level)`。

停止背景音频

调用 `AudioSupport.PlayBackgroundAudio(null, 0)`。

播放音频提示

调用 `AudioSupport.PlayACue("cueName")`。

## 第 8 章

## 粒子系统

完成本章后，你将能够：

- 理解如何使用粒子系统创建简单的爆炸或火焰效果
- 区分处理粒子时的 Alpha 混合与加法混合效果
- 了解何时以及如何实现粒子发射器

本章演示如何实现你自己的基础粒子系统，从而创建各种粒子效果。在游戏中，粒子系统用途广泛，例如显示火焰、展示法术或爆炸效果，或为游戏对象创建拖尾轨迹。本章示例项目中的粒子系统由碰撞触发，但这并非唯一用途。例如，在一款水下游戏中，你可以实现一个附着于英雄角色的粒子系统，随时间不断产生气泡。本章的实现旨在作为一个基础示例，但你所实现的粒子系统足够灵活，应该能够为你自己的游戏进行定制。

## 粒子系统

在本节中，你将创建一个粒子系统，其中包含实现常见效果（如爆炸和法术效果）所需的基本功能。此外，你可以将效果初始化在特定位置，或将其添加到游戏对象中，并在需要时触发。你的实现还将包含使用混合效果的能力，使显示更加平滑。

### 粒子系统项目

该项目的游戏功能与上一章完全相同。但在这里，你将在碰撞点添加粒子效果。图 [8-1] 展示了该项目运行时的示例。

![](img/index-220_1.jpg)

***图 8-1.** 粒子系统项目，碰撞点显示粒子效果*

项目的控制方式如下：

- **右摇杆（方向键）** 移动摄像机窗口
- **左摇杆（WSAD 键）** 移动英雄
- **A 按钮（K 键）** 拉远
- **B 按钮（L 键）** 拉近
- **X 和 Y 按钮（J 和 I 键）** 旋转英雄

本项目的目标如下：

- 创建一个表示单个粒子的图元对象
- 实现随机性
- 理解 Alpha 混合与加法混合
- 理解并创建粒子系统
- 初始化并维护粒子集合
- 在需要时创建并绘制粒子

创建项目的步骤如下：

1. 了解粒子系统的组成部分。
2. 修改 `TexturedPrimitive` 类以支持色调颜色。
3. 创建 `ParticlePrimitive` 类以支持单个粒子。
4. 创建 `ParticleSystem` 类以支持 `ParticlePrimitive` 对象的集合。
5. 修改 `GameState` 类以包含新的粒子系统。

开始之前，将以下资源（位于 `Chapter08\SourceCode\Resources` 文件夹中）添加到你的内容项目中：

- `ParticleImage.png`

#### 理解粒子系统

最简单的粒子系统就是一个图元集合。粒子系统中的图元称为*粒子*。粒子系统中的所有粒子都有一组共同的属性，例如生命周期、大小、大小变化率和速度。通过以不同方式操控这些属性，可以实现各种效果。通常，每个粒子根据其属性执行行为，直到生命周期结束。

粒子系统的另一个重要方面是随机性。为了创建爆炸等效果，游戏开发者通常使用随机值来初始化粒子的属性。如果没有随机因素，粒子系统执行时往往会呈现出可察觉的模式。总的来说，你可以将粒子系统视为一组或一群粒子。通过随机化每个粒子的属性，你可以为各种目的创造出引人入胜的效果。

在基本理解粒子系统组成部分的基础上，你现在可以开始为即将实现的粒子类添加支持了。首先需要修改的是在 `TexturedPrimitive` 类中添加颜色着色支持。这样做可以让你为图像着色。

### 修改 `TexturedPrimitive` 类

1. 在 `TexturedPrimitive.cs` 中，添加 `mTintColor` 变量，并在 `InitPrimitive()` 函数中初始化它：

```csharp
protected Color mTintColor;

protected void InitPrimitive(String imageName, Vector2 position, Vector2 size, String label = null)
{
    ...
    mTintColor = Color.White;
    ...
}
```

2. 在 `Draw()` 函数中，找到 `SpriteBatch.Draw` 调用并修改它以包含色调颜色：

```csharp
Game1.sSpriteBatch.Draw(mImage,
    destRect,                 // 像素空间中绘制的区域
    null,                     //
    mTintColor,               //
    mRotateAngle,             // 旋转角度（顺时针）
    org,                      // 图像参考位置
    SpriteEffects.None, 0f);
```

### 创建 `ParticlePrimitive` 类

1. 创建一个名为 `ParticleSupport` 的新文件夹。然后创建一个继承自 `GameObject` 类的新类 `ParticlePrimitive`，并将其保存在刚创建的 `ParticleSupport` 文件夹中。向 `ParticlePrimitive` 类添加如下实例变量，以支持生命周期、大小变化和随机性：

```csharp
public class ParticlePrimitive : GameObject
{
    private float kLifeSpanRandomness = 0.4f;
    private float kSizeChangeRandomness = 0.5f;
    private float kSizeRandomness = 0.3f;
    private float kSpeedRandomness = 0.1f;

    // 粒子消失前更新的次数
    private int mLifeSpan;

    // 粒子大小变化的速率
    private float mSizeChangeRate;
    ...
}
```

2. 接下来，创建一个构造函数，接受粒子的位置、大小和生命周期。在本例中，在基类构造函数调用中传入 `ParticleImage.png` 图像名称。最后，将粒子属性设置为如下代码所示的默认值：

```csharp
public ParticlePrimitive(Vector2 position, float size, int lifeSpan) :
    base("ParticleImage", position, new Vector2(size, size))
{
    mLifeSpan = (int)(lifeSpan * Game1.RandomNumber(-kLifeSpanRandomness,
        kLifeSpanRandomness));
    mVelocityDir.X = Game1.RandomNumber(-0.5f, 0.5f);
    mVelocityDir.Y = Game1.RandomNumber(-0.5f, 0.5f);
    mVelocityDir.Normalize();
    mSpeed = Game1.RandomNumber(kSpeedRandomness);
    mSizeChangeRate = Game1.RandomNumber(kSizeChangeRandomness);
    mSize.X *= Game1.RandomNumber(1f - kSizeRandomness, 1 + kSizeRandomness);
    mSize.Y = mSize.X;
}
```


```csharp
## 3. 你需要重写基类中现有的 `update` 函数。在 `update` 函数中，首先调用基类的 `update`，然后减少生命周期、调整粒子大小并修改其色调颜色：

public override void Update()
{
    base.Update();
    mLifeSpan--; // 继续接近生命周期终点

    // 改变其大小
    mSize.X += mSizeChangeRate;
    mSize.Y += mSizeChangeRate;

    // 随机改变色调颜色
    Byte[] b = new Byte[3];
    Game1.sRan.NextBytes(b);
    mTintColor.R += b[0];
    mTintColor.G += b[1];
    mTintColor.B += b[2];
}

## 4. 最后，创建一个名为 `Expired` 的访问器，用于返回粒子当前的生命状态。

返回 `false` 表示粒子的生命周期已结束。

public bool Expired { get { return (mLifeSpan < 0); } }

现在你已经创建了粒子的类，接下来可以创建粒子系统本身了。

### 创建 `ParticleSystem` 类

1.  在 `ParticleSupport` 文件夹中创建一个名为 `ParticleSystem` 的新类。使用列表数据结构为粒子系统添加一个粒子集合。别忘了在构造函数中初始化粒子列表。

```csharp
public class ParticleSystem
{
    // 粒子集合
    private List<ParticlePrimitive> mAllParticles;

    public ParticleSystem()
    {
        mAllParticles = new List<ParticlePrimitive>();
    }

    ...
}
```

第 8 章 ■ 粒子系统

2.  现在添加一个函数，用于在指定位置创建粒子。只需传入所需的位置，然后创建一个粒子并将其添加到集合中即可轻松实现。

```csharp
public void AddParticleAt(Vector2 pos)
{
    ParticlePrimitive particle = new ParticlePrimitive(pos, 2f, 50);
    mAllParticles.Add(particle);
}
```

3.  接下来，创建一个函数来更新集合中的每个粒子。该函数应遍历列表中的每个粒子，调用其 `update` 函数。此外，检查粒子是否已过期；如果已过期，则将其从列表中移除。

```csharp
public void UpdateParticles()
{
    int particleCounts = mAllParticles.Count;
    for (int i = particleCounts - 1; i >= 0; i--)
    {
        mAllParticles[i].Update();
        if (mAllParticles[i].Expired)
            mAllParticles.RemoveAt(i); // 移除已过期的粒子
    }
}
```

4.  最后，创建一个绘制粒子系统的函数。通过绘制列表中的每个粒子来实现。此外，你可以对粒子应用 `Additive` 和 `AlphaBlend` 混合状态。两种混合状态的细节如下所示。

```csharp
public void DrawParticleSystem()
{
    // 1. 将混合模式切换为“Additive”
    Game1.sSpriteBatch.End();
    Game1.sSpriteBatch.Begin(SpriteSortMode.Immediate, BlendState.Additive);

    // 2. 绘制所有粒子
    foreach (var particle in mAllParticles)
        particle.Draw();

    // 3. 将混合模式切换回 AlphaBlend
    Game1.sSpriteBatch.End();
    Game1.sSpriteBatch.Begin(SpriteSortMode.Immediate, BlendState.AlphaBlend);
}
```

#### 理解 Alpha 混合与加法混合

*混合* 是一种将重叠颜色混合以产生新颜色的过程。混合过程包含三个关键部分：首先是 *源颜色*，即叠加在上层或顶部的颜色；其次是 *目标颜色*，即底部的颜色——源颜色下方的颜色；最后是 *混合颜色*，它是根据源颜色和目标颜色计算出的颜色。Alpha 混合和加法混合是计算混合颜色的两种不同方式。

![](img/index-225_1.png)

第 8 章 ■ 粒子系统

通常，Alpha 混合通过以下公式实现：

`输出颜色 = 源 Alpha *** 源颜色 + (1− 源 Alpha) *** 目标颜色`

观察此公式可发现，当源 Alpha 等于 1 时，`输出颜色` 等于 `源颜色`；当源 Alpha 等于 0 时，`输出颜色` 等于 `目标颜色`。这在逻辑上是合理的：如果源完全 opaque（Alpha 为 1），则背景颜色不会透出；如果源完全透明（Alpha 为 0），则背景颜色会原样透出。Alpha 值介于 0 和 1 之间时，将计算出源颜色与目标颜色的线性组合（混合）作为输出颜色。

MonoGame 使用以下公式实现加法混合：

`输出颜色 = 源 Alpha *** 源颜色 * 色调颜色 + 目标颜色`

观察此公式可发现，加法混合的方式与 Alpha 混合类似，但存在一些差异。第一个差异是 `色调颜色` 与 `源 Alpha` 一起出现；其次，目标颜色是直接相加，没有引用 `源 Alpha`。这意味着底部颜色被加到顶部或叠加的颜色上。

除了 Alpha 混合和加法混合，还有其他类型，如乘法混合。在游戏中应使用哪种混合类型，取决于你想要实现的效果。图 8-2 展示了 Alpha 混合和加法混合所产生的效果示例。

***图 8-2.** Alpha 混合与加法混合的区别*

现在你可以添加 `GameState` 类的修改，以便在游戏中使用粒子系统。

## 修改 `GameState` 类

1.  首先为粒子系统添加一个实例变量，并在构造函数中初始化它：

```csharp
ParticleSystem mParticleSystem;

public GameState()
{
    ...
    mParticleSystem = new ParticleSystem();
}
```

第 8 章 ■ 粒子系统

2.  接下来，在游戏状态的 `UpdateGame` 函数中调用粒子系统的 `UpdateParticles`。此外，当检测到碰撞时，在碰撞点创建粒子。通过在发生碰撞时调用 `AddParticleAt()` 函数来实现。请记住，碰撞检测逻辑已经拆分到独立的 `CollisionUpdate()` 函数中。

```csharp
public void UpdateGame()
{
    ...
    mParticleSystem.UpdateParticles();
}

private void CollisionUpdate()
{
    ...
    #region 英雄与花朵碰撞
    ...
    if (mHeroPixelCollision)
    {
        mParticleSystem.AddParticleAt(pixelCollisionPosition);
    }
    ...
    #endregion

    #region 英雄与飞机碰撞
    ...
    if (mHeroPixelCollision)
    {
        mParticleSystem.AddParticleAt(pixelCollisionPosition);
    }
    ...
    #endregion
}
```

3.  最后，只需在游戏状态的绘制函数中调用粒子系统的绘制函数来绘制它：

```csharp
public void DrawGame()
{
    mFlower.Draw();
    foreach (var p in mPlane)
        p.Draw();
    mHero.Draw();
    mParticleSystem.DrawParticleSystem();
    ...
}
```

## 粒子发射器

你刚刚创建的粒子系统对于生成粒子来说效果很好；然而，有用的粒子系统应该能够控制粒子创建的持续时间、粒子创建的位置以及已创建粒子的行为。这就是 *粒子发射器* 的用武之地。通过控制发射粒子的持续时间、位置和行为，只需简单地修改粒子的发射方式，你就可以创建出诸如火焰、爆炸和拖尾等有趣的效果。

### 粒子发射器项目

该项目允许你为粒子系统实现一个粒子发射器。此项目的功能与上一节中的完全相同；不过，在创建粒子系统之后，你将使用粒子发射器来控制粒子的发射。图 8-3 展示了该项目运行时的示例。
```

注意：原文中 `![](img/index-227_1.jpg)` 和 `p.Draw();` 之间的缩进问题已按原文处理，以及 `![](img/index-225_1.png)`、`![](img/index-227_1.jpg)` 等图片引用保留原样。代码块内的注释已翻译。另外，原文中的 `Chapter 8 ■ partiCle SyStemS` 中的拼写错误（partiCle）保留但翻译为“第 8 章 ■ 粒子系统”。链接引用（如 `#index_split_002.html#p225`）保留原样。

*图 8-3. 在碰撞点处产生大量粒子发射的粒子发射器项目* 221

## 第 8 章 ■ 粒子系统

项目的控制方式如下：

- **右摇杆（方向键）** – 移动相机窗口
- **左摇杆（WSAD 键）** – 移动英雄
- **A 键（K 键）** – 缩小视野
- **B 键（L 键）** – 放大视野
- **X 和 Y 键（J 和 I 键）** – 旋转英雄

项目的目标如下：

- 创建一个名为 `ReddishParticlePrimitive` 的新粒子类型
- 允许 `ParticleSystem` 类持续发射粒子

创建项目的步骤如下：

- 创建 `ReddishParticlePrimitive` 类
- 创建 `ParticleEmitter` 类以支持持续粒子发射
- 修改 `ParticleSystem` 类以支持粒子发射器
- 修改 `GameState` 类以支持新创建的发射器

### 创建 `ReddishParticlePrimitive` 类

1. 首先在 `ParticleSupport` 文件夹中创建一个名为 `ReddishParticlePrimitive` 的新类，令其继承自 `ParticlePrimitive`。

```csharp
public class ReddishParticlePrimitive : ParticlePrimitive
{
    ...
}
```

2. 在类构造函数中，设置粒子的速度方向使其向上运动，将粒子速度提高五倍，更改粒子大小及其随时间变化的速率，并将粒子颜色设为深橙色：

```csharp
public ReddishParticlePrimitive(Vector2 position, float size, int lifeSpan) :
    base(position, size, lifeSpan)
{
    mVelocityDir.Y = 5f * Math.Abs(mVelocityDir.Y);
    mVelocityDir.Normalize();
    mSpeed *= 5.25f;
    mSizeChangeRate *= 1.5f;
    mSize.X *= 0.7f;
    mSize.Y = mSize.X;
    mTintColor = Color.DarkOrange;
}
```

## 第 8 章 ■ 粒子系统

3. 接下来，重写更新函数，以便随时间修改粒子的着色颜色。以下代码在每次更新时分别修改 RGB 各分量的值：

```csharp
public override void Update()
{
    base.Update();
    Color s = mTintColor;
    if (s.R < 255)
        s.R += 1;
    if (s.G != 0)
        s.G -= 1;
    if (s.B != 0)
        s.B -= 1;
    mTintColor = s;
}
```

现在该创建 `ParticleEmitter` 类了。发射器类使您能够在有限时间内发射具有特定运动行为的粒子。

### 创建 `ParticleEmitter` 类

1. 首先在 `ParticleSupport` 文件夹中创建一个名为 `ParticleEmitter` 的类。  
   包含控制每个周期最少发射粒子数、发射器位置以及剩余待发射粒子数的实例变量。

```csharp
public class ParticleEmitter
{
    const int kMinToEmit = 5;
    protected Vector2 mEmitPosition;
    protected int mNumRemains;
    ...
}
```

2. 现在在构造函数中初始化变量，并提供一个访问器以便判断是否还有剩余粒子待发射：

```csharp
public ParticleEmitter(Vector2 pos, int n)
{
    mNumRemains = n;
    mEmitPosition = pos;
}

public bool Expired { get { return (mNumRemains <= 0); } }
```

3. 接下来，创建一个名为 `EmitParticles()` 的函数。该函数决定需要发射的粒子数量及类型。

   a. 函数首先计算应该发射多少个粒子。通过检查是应当发射所有剩余粒子（当剩余数量小于最小值时）还是发射剩余粒子中的随机比例来实现。确定数量后，将这些粒子发射到输入的 `allParticles` 粒子列表中。

   b. 计算出要发射的粒子数量后，本示例接下来会创建偏红色的粒子或普通（未修改）粒子；两者被创建的概率分别为 40% 和 60%。这为粒子生成增加了一些随机性，使视觉效果更加有趣。

```csharp
public void EmitParticles(List<ParticlePrimitive> allParticles)
{
    int numToEmit = 0;
    if (mNumRemains < kMinToEmit)
    {
        // 如果只剩下少量粒子，则全部发射
        numToEmit = mNumRemains;
    }
    else
    {
```

```csharp
// Otherwise, emits about 20% of what's left

numToEmit = (int)Game1.RandomNumber(0.2f * mNumRemains);

}

// Left for future emitting.

mNumRemains -= numToEmit;

for (int i = 0; i < numToEmit; i++)

{

ParticlePrimitive particle;

// 40% chance emitting simple particle,
// 60% chance emitting the new reddish particle

if (Game1.RandomNumber(1.0f) > 0.6f)

particle = new ParticlePrimitive(mEmitPosition, 2f, 30);

else

particle = new ReddishParticlePrimitive(mEmitPosition, 2f, 80);

allParticles.Add(particle);

}

}
```

### 修改 `ParticleSystem` 类

1. 现在修改 `ParticleSystem` 类，添加一个粒子发射器列表，并在构造函数中对其进行初始化：

```csharp
private List<ParticleEmitter> mAllEmitters;

public ParticleSystem()
{
    ...
    mAllEmitters = new List<ParticleEmitter>();
}
```

