# 第 4 章 ■ 让物体动起来

**注意：** 如需回顾或复习点积的概念，请参考 [`www.mathsisfun.com/algebra/vectors-dot-product.html`](http://www.mathsisfun.com/algebra/vectors-dot-product.html)。

此外，如果两个向量 `V` 和 `V` 都已归一化，则 `V ⋅ V = cos q`。你可以在图 4-10 中看到这一概念的强化。

![](img/index-123_1.png)

**图 4-10.** *两个向量之间的夹角（可通过点积求得）*

最后，认识到这一点也很重要：如果 `V ⋅ V = 0`，则这两个向量互相垂直。

#### 叉积

两个向量的叉积将生成一个同时垂直于这两个原始向量的向量。在二维游戏中，二维平面平铺于屏幕上，叉积产生的向量要么指向屏幕内，要么指向屏幕外。这似乎有些奇怪，因为在二维或 XY 空间中对两个向量求叉积，结果向量却落在第三维（即 Z 空间）中，这并不直观。

然而，这个向量对于判断游戏物体需要顺时针还是逆时针旋转至关重要。让我们仔细阅读以下陈述，以明确所涉及的数学原理。

已知：

`V1 = (X1, Y1)` 和 `V2 = (X2, Y2)`。

则有：

`(V1 × V2)` 等于一个同时垂直于 `V1` 和 `V2` 的向量。

**注意：** 如需回顾或复习叉积的概念，请参考 [`www.mathsisfun.com/algebra/vectors-cross-product.html`](http://www.mathsisfun.com/algebra/vectors-cross-product.html)。

此外，你知道 XY 空间中两个向量的叉积结果是一个沿 Z 方向的向量。

最后，当 `V1 × V2 > 0` 时，`V2` 相对于 `V1` 处于顺时针方向；类似地，当 `V1 × V2 < 0` 时，`V2` 处于逆时针方向。图 4-11 有助于阐明这一概念。

![](img/index-124_1.png)

**图 4-11.** *两个向量的叉积*

### 创建 `ChaserGameObject` 类

1. 创建一个名为 `ChaserGameObject` 的新类，并将其子类化为 `GameObject` 类：

```csharp
public class ChaserGameObject : GameObject
{
    ...
}
```

2. 添加以下三个变量用于追踪目标。其中一个是目标本身；另一个记录目标是否已被击中；最后一个保存一个值，表示追逐者以多快的速度接近目标。

```csharp
// 要前往的目标
protected TexturedPrimitive mTarget;

// 是否已击中目标
protected bool mHitTarget;

// 追逐者接近目标的速度
protected float mHomeInRate;
```

3. 创建一个构造函数，将变量初始化为以下默认值。记得使用 `GameObject` 的构造函数（即基类构造函数）。

```csharp
public ChaserGameObject(String imageName, Vector2 position, Vector2 size,
    TexturedPrimitive target) : base(imageName, position, size, null)
{
    Target = target;
    mHomeInRate = 0.05f;
    mHitTarget = false;
    mSpeed = 0.1f;
}
```

![](img/index-125_1.png)

4. 现在需要提供一个更新函数来调整追逐者的方向。下图展示了你试图实现的一个示例。该函数本身分为两个步骤。

    a. 第一步仅检查目标是否为空，并调用基类的更新函数：

```csharp
#region 步骤 4a.
if (null == mTarget)
    return;

// 沿速度方向移动 GameObject
base.Update();
#endregion
```

    b. 接下来，检查目标对象与追逐者之间的碰撞。如果两个对象尚未碰撞，则需要计算当前前进方向与目标方向之间的夹角。这通过点积完成。计算出两个向量之间的夹角后，再利用叉积



判断目标方向相对于前方方向向量是顺时针还是逆时针方向。

```csharp
#region Step 4b.

mHitTarget = PrimitivesTouches(mTarget);

if (!mHitTarget)
{
    #region Calculate angle

    Vector2 targetDir = mTarget.Position - Position;
    float distToTargetSq = targetDir.LengthSquared();
    targetDir /= (float) Math.Sqrt(distToTargetSq);
    float cosTheta = Vector2.Dot(FrontDirection, targetDir);
    float theta = (float) Math.Acos(cosTheta);

    #endregion
}
```

## 第 4 章 ■ 让物体移动

```csharp
#region Calculate rotation direction

if (theta > float.Epsilon)
{
    // Not quite aligned ...
    Vector3 fIn3D = new Vector3(FrontDirection, 0f);
    Vector3 tIn3D = new Vector3(targetDir, 0f);
    Vector3 sign = Vector3.Cross(tIn3D, fIn3D);
    RotateAngleInRadian += Math.Sign(sign.Z) * theta * mHomeInRate;
    VelocityDirection = FrontDirection;
}

#endregion
```

5. 最后，添加以下访问器，以便允许从类外部修改或访问 `ChaserGameObject` 的实例变量：

```csharp
public float HomeInRate { get { return mHomeInRate; } set { mHomeInRate = value; } }
public bool HitTarget { get { return mHitTarget; } }
public bool HasValidTarget { get { return null != mTarget; } }
public TexturedPrimitive Target
{
    get { return mTarget; }
    set
    {
        mTarget = value;
        mHitTarget = false;
        if (null != mTarget)
        {
            FrontDirection = mTarget.Position - Position;
            VelocityDirection = FrontDirection;
        }
    }
}
```

现在 `ChaserGameObject` 已经完成，剩下的就是更新 `GameState` 类以使用其行为。

## 修改 `GameState` 类

1. 首先添加以下变量。一个用于 `ChaserGameObject` 对象本身，另外两个用于记录追逐者击中或未击中的次数。

```csharp
ChaserGameObject mChaser;
// Simple game status
int mChaserHit, mChaserMissed;
```

## 第 4 章 ■ 让物体移动

2. 在构造函数中，使用以下值初始化追逐者，并将击中与未击中统计置为零：

```csharp
public GameState()
{
    ...
    mChaser = new ChaserGameObject("Chaser", Vector2.Zero, new Vector2(6f, 1.7f), null);
    // Initially facing in the negative x direction
    mChaser.InitialFrontDirection = -Vector2.UnitX;
    mChaser.Speed = 0.2f;
    mChaserHit = 0;
    mChaserMissed = 0;
}
```

3. 现在修改更新函数，实现以下行为。首先，检查是否存在有效目标。然后，如果目标有效，通过调用 `mChaser.ChaseTarget();` 进行追逐。根据追逐者是成功还是失败来增加击中或未击中变量。失败定义为与窗口边缘碰撞。此外，记住每当按下 `A` 按钮时重新初始化一个新的追逐者。

```csharp
public void UpdateGame()
{
    ...
    #region 3. Check/launch the chaser!
    if (mChaser.HasValidTarget)
    {
        mChaser.ChaseTarget();
        if (mChaser.HitTarget)
        {
            mChaserHit++;
            mChaser.Target = null;
        }
        if (Camera.CollidedWithCameraWindow(mChaser) !=
            Camera.CameraWindowCollisionStatus.InsideWindow)
        {
            mChaserMissed++;
            mChaser.Target = null;
        }
    }
    if (InputWrapper.Buttons.A == ButtonState.Pressed)
    {
        mChaser.Target = mRocket;
        mChaser.Position = mArrow.Position;
    }
    #endregion
}
```

## 第 4 章 ■ 让物体移动

4. 最后，修改绘制函数以绘制追逐者并输出击中与未击中的统计信息：

```csharp
public void DrawGame()
{
    mRocket.Draw();
    mArrow.Draw();
    if (mChaser.HasValidTarget)
        mChaser.Draw();
    // Print out text message to echo status
    FontSupport.PrintStatus("Chaser Hit=" + mChaserHit + " Missed=" + mChaserMissed, null);
}
```

### 观察

现在项目已完成，编译并运行程序。测试追逐对象是否按预期行为。此外，如果一切功能正常，尝试将追逐者中的 `mHomeInRate` 变量调整为更高或更低的值。调整此变量应使追逐者本身的准确度有所变化。

## 总结



本章介绍了处理旋转纹理的基本信息。现在你应该熟悉正负旋转方向、旋转参考位置（枢轴点）的操作，以及通过控制枢轴点位置来实现特定的旋转目标。

你还复习了二维空间中的向量。向量由其方向和长度（模）定义。向量非常适合描述确定的位移（速度）。你复习了一些基础的向量运算，包括向量的归一化，以及如何计算点积和叉积。你运用这些运算实现了正面朝向的功能，并创建了简单的自主行为，例如指向特定物体并追逐。

最后，与前几章一样，你看到通过将常见行为合理地抽象到游戏对象中，可以大大简化游戏实现的复杂度。在下一章中，你将继续研究更有趣的游戏对象行为，包括更精确的碰撞判定和简单的物理模拟。

## 快速参考

| 目标 | 操作方法 |
| --- | --- |
| 旋转一个 `TexturedPrimitive` 对象 | 确保旋转角度以弧度表示（调用 `MathHelper.ToRadians()` 函数将度数转换为弧度），然后通过 `TexturedPrimitive.RotateAngleInRadian` 设置旋转角度。 |
| 从位置 `P_a` 到 `P_b` 绘制向量 | 调用 `ShowVector.DrawFromTo(P_a, P_b)`。 |
| 在位置 `P_a` 处绘制向量 `V` | 调用 `ShowVector.DrawPointVector(P_a, V)`。 |
| 可视化向量 `V` 旋转 `theta` 角度后的结果 | 同样确保 `theta` 以弧度为单位，然后调用 `ShowVector.RotateVectorByAngle(V, theta)`。 |

（续）

第 4 章 ■ 让物体动起来

| 目标 | 操作方法 |
| --- | --- |
| 计算从位置 `P_a` 到 `P_b` 的向量 | 使用 `Vector2 v = P_b - P_a;`。 |
| 计算给定向量 `V` 的长度 | 使用 `float VectorSize = V.Length();`。 |
| 归一化给定向量 `V` | 使用 `V_a.Normalize();`。 |
| 计算向量 `V_a` 与 `V_b` 之间的夹角 | 使用以下代码：<br>```<br>V_a.Normalize(); // 记住向量必须先归一化<br>V_b.Normalize(); // 这样点积才能返回角度的余弦值<br>float angle = (float) Math.Acos(Vector2.dot(V_a, V_b));<br>``` |
| 计算向量 `V_a` 与 `V_b` 的叉积 | 使用以下代码：<br>```<br>Vector3 V_x = new Vector3(V_a, 0f); // 叉积在三维空间中计算<br>Vector3 V_y = new Vector3(V_b, 0f);<br>Vector3 crossResult = Vector3.Cross(V_x, V_y);<br>``` |
| 判断从 `V_a` 旋转到 `V_b` 应该顺时针还是逆时针 | 使用以下代码（接上一段代码）：<br>```<br>if (Math.Sign(crossResult.Z) > 0)  // 逆时针旋转<br>if (Math.Sign(crossResult.Z) < 0)  // 顺时针旋转<br>``` |
| 设置 `GameObject` 的初始正面朝向 | 设置 `GameObject.InitialFrontDirection`。 |
| 设置或获取 `GameObject` 当前的正面朝向 | 设置或获取 `GameObject.FrontDirection`。 |
| 设置或获取 `GameObject` 的速度 | 设置或获取 `GameObject.VelocityDirection` 和 `GameObject.Speed`。 |
| 实现自动追踪（归航） | 实例化 `ChaserGameObject` 并将 `ChaserGameObject.Target` 设置为合适的目标。 |

# 第 5 章 像素级精确碰撞

完成本章后，你将能够：

- 精确地进行纹理物体的碰撞检测
- 理解像素级精确碰撞的效率问题
- 有效且高效地编写像素级精确碰撞的程序
- 创建一个遵循几条简单物理规则的新游戏对象

正如你在前一章中所看到的，通过引入一些数学概念和软件架构原则，你可以在保持游戏实现简洁和结构化的同时，创建具有更高级、更有趣行为的游戏对象。本章延续这一思路，进一步强化游戏对象的行为，以应对更具体的需求。你将了解如何使纹理物体之间的碰撞检测更加精确，以及如何将简单的物理概念应用到游戏对象上，从而创造出更自然、更有趣的行为。



你可以将像素级精确碰撞和简单物理都视为游戏对象的属性。这些属性（以及我们将介绍的其他属性）为游戏对象提供了定义游戏的自定义行为。然而，添加过多属性或行为也会带来取舍。正如本章将要介绍的，为对象创建所有高级属性可能会对游戏产生不利影响，因为它会降低性能；因此，你应该清楚每种行为的利弊。

## 像素级精确碰撞

到目前为止，你都是通过检查两个图元（或本例中的矩形）是否重叠来处理所有碰撞。

尽管这对许多项目来说是一个不错的解决方案，但有时你需要更精确的碰撞检测。在本项目中，你将学习如何在两个独立的纹理之间实现像素级精确碰撞检测。但请记住，这并非万能方案。虽然碰撞检测本身更精确，但代价是可能牺牲性能。这种牺牲是因为当图像变得更大更复杂时，需要检查碰撞的像素也更多（相比之前示例中使用的简单图元计算）。

### 像素级精确碰撞项目

本项目演示如何检测一个大纹理和一个小纹理之间的碰撞。纹理本身在复杂度上差异很大。两种纹理都包含透明和不透明区域。只有当一种纹理的不透明像素与另一种的不透明像素重叠时，才发生碰撞。在本项目中，发生碰撞时，碰撞点会出现一个足球。图 [5-1] 展示了此项目的示例。

![](img/index-131_1.jpg)

**图 5-1.** 运行像素级精确碰撞项目

项目的控制方式如下：

- **右摇杆（方向键）** 移动小纹理
- **左摇杆（WASD 键）** 移动大纹理

项目的目标如下：

- 演示如何检测不透明像素重叠
- 理解使用像素级精确碰撞检测的利弊

创建项目的步骤如下：

1. 扩展带纹理的图元类以支持像素级精确碰撞。
2. 修改 `GameState` 类以使用新的碰撞检测。

![](img/index-132_1.jpg)

在继续之前，我们先定义两个带纹理图元之间碰撞所需的必要条件。

首先，纹理本身需要包含透明区域，这样才能通过这种碰撞检测提高精度。如果纹理中没有透明区域，你应该而且可以使用简单的基于图元的碰撞检测。如果一个或两个纹理包含透明区域，那么你需要处理两种碰撞情况。

第一种情况是检查两个图元的边界是否碰撞。如图 [5-2] 所示。

注意边界重叠，但没有不透明的彩色像素接触。

**图 5-2.** 仅图元发生碰撞的大纹理和小纹理

下一种情况是纹理的彩色（不透明）像素重叠。请看图 [5-3]。花朵纹理和目标纹理明显相互接触。

![](img/index-133_1.jpg)

**图 5-3.** 小纹理与大纹理之间发生像素碰撞

现在问题已明确，下面是实现此类行为所需的逻辑或伪代码：

```
给定两张图像 Image-A 和 Image-B

如果 Image-A 和 Image-B 的图元边界碰撞，则
    对于 Image-A 中的每个像素 Pixel-A
        pixelCameraSpace = 像素在相机空间中的位置
        将 pixelCameraSpace 转换到 Image-B 空间
        从 Image-B 读取 Pixel-B
        如果 Pixel-A 和 Pixel-B 并非都是完全透明的，则
            发生碰撞
```

需要将每个像素从 `pixelCameraSpace` 转换到 Image-B 空间，因为碰撞检查必须在相同的坐标空间内进行。另外，注意此行为的运行时需求。Image-A 中的每个像素都必须被检查，因此运行时间为 O(N)，其中 N 等于 Image-A 的像素数量，即 Image-A 的分辨率。为了减轻部分性能影响，你应该使用两张图像中较小的那张（本例中为目标图像）作为 Image-A。不过，至此你大概能理解为什么像素级精确碰撞的性能值得担忧。如果在每次更新时都检查屏幕上众多高分辨率纹理的碰撞，性能会迅速下降。

现在让我们看看如何为 `TexturedPrimitive` 类实现像素级精确碰撞。

### 扩展 `TexturedPrimitive` 类

1. 首先，在 `GraphicsSupport` 文件夹中新建一个文件，命名为 `TexturedPrimitivePixelCollide.cs`。该类将扩展原始的 `TexturedPrimitive` 类。为此，在现有的 `TexturedPrimitive` 类中添加关键字 `partial`，并将新创建的类命名为 `TexturedPrimitive`，使它们在代码中的名称匹配。如下所示：

```csharp
public partial class TexturedPrimitive
{
    ...
}
```

2. 创建一个数组，用于保存纹理中每个像素的颜色值。添加一个函数，用图像的适当尺寸和数据初始化该颜色数组。此外，添加一个访问器，返回图像中特定像素的颜色：

```csharp
private Color[] mTextureColor = null;

private void ReadColorData()
{
    mTextureColor = new Color[mImage.Width * mImage.Height];
    mImage.GetData(mTextureColor);
}

private Color GetColor(int i, int j)
{
    return mTextureColor[(j * mImage.Width) + i];
}
```

3. 你必须在 `InitPrimitive()` 函数中调用 `ReadColorData()` 函数。回想一下，`InitPrimitive()` 函数是在原始 `TexturedPrimitive.cs` 文件中定义的，因此你也必须在该文件中进行修改。

```csharp
protected void InitPrimitive(String imageName,
    Vector2 position, Vector2 size, String label = null)
{
    ...
    ReadColorData(); // 支持像素级碰撞
}
```

4. 添加一个函数，将索引转换到相机坐标空间。如下代码所示，其中 `i` 和 `j` 的索引值被转换成相机空间中的位置并返回。

```csharp
private Vector2 IndexToCameraPosition(int i, int j)
{
    float x = i * Width / (float)(mImage.Width - 1);
    float y = j * Height / (float)(mImage.Height - 1);
    return new Vector2(Position.X + x - (mSize.X * 0.5f),
        Position.Y - y + (mSize.Y * 0.5f));
}
```

5. 你还需要一个函数，将相机空间中的位置转换为图像中对应的像素索引。调用此函数时需要注意：由于相机空间通常比图像大，因此应首先检查返回的位置是否在图像边界内。注意以下代码是如何实现这一点的：

```csharp
private Vector2 CameraPositionToIndex(Vector2 p)
{
    Vector2 delta = p - Position;
    float i = mImage.Width * (delta.X / Width);
    float j = mImage.Height * (delta.Y / Height);
    i += mImage.Width / 2;
    j = (mImage.Height / 2) - j;
    return new Vector2(i, j);
}
```

6. 完成辅助函数后，现在可以构建像素级精确碰撞的主要函数。

    a. 创建一个名为 `PixelTouches()` 的函数，返回 `bool` 类型，并接受一个 `TexturedPrimitive` 参数和一个 `out Vector2` 参数。

```csharp
public bool PixelTouches(TexturedPrimitive otherPrim, out Vector2 collidePoint)
{
    ...
}
```


```markdown
