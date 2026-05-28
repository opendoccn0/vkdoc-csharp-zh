# 38. 高级 3D 移动

在本章中，我们将为玩家实现移动系统。这包括使用 WASD 键移动、按空格键跳跃，以及利用重力让玩家落回地面。在下一章中，我们还将实现墙壁跳跃机制，允许玩家在腾空时“蹬离”附近的墙壁，以获得额外的向上和向外冲力。

## 工作原理

在深入代码之前，我们先来概述一下这个系统预期的工作方式。该移动系统将运用一些与第一个项目中的玩家移动相似的概念：

*   按下 WASD 键的方向会产生动量。
*   当没有按下任何 WASD 键时，持续存在的动量会随时间衰减。
*   尝试逆着持续动量移动时，会获得更高的动量增益，以便玩家更容易地反转移动方向。

我们还将像第一个项目一样，使用 `CharacterController` 组件来执行移动。不过，这次我们必须考虑那个恼人的 Y 轴——玩家从平台边缘跑出去时必须下落，因此我们需要让玩家在空中时积累向下的动量。

为了使效果更真实，当玩家进入空中状态时（无论是通过跳跃还是从平台边缘掉落），我们将保留其所有持续动量。这意味着玩家通过移动获得的所有速度，在跳跃或踏出平台边缘后，将继续沿相同方向运动。只有当玩家再次落地时，速度才会开始衰减。由于这可能会感觉有点“粘滞”，我们仍允许玩家在空中通过 WASD 键影响移动，但会使用一个空中移动倍率来降低其有效性。我们希望玩家在跳错方向时能够拉回，或者在跳向墙壁角度不够正时能够向墙壁“蹭”过去，但我们不希望他们拥有与地面相同的控制力。

这次，我们必须让移动相对于玩家模型本身。在之前的项目中，我们的移动系统使用的是世界空间方向，因为摄像头从未旋转。而这次，玩家模型将始终面向玩家视线方向。WASD 键将不再提供固定方向的速度。它们必须相对于玩家的朝向。

我们可以通过几种不同的方式实现这一点。你的第一个想法可能是简单地将移动速度存储为相对于玩家的局部速度。我们可以采用与第一个项目非常相似的方式，维护一个 `movementVelocity` 变量，其中 Z 轴对应 W 和 S 键，X 轴对应 A 和 D 键。例如，如果我们直线向前移动，我们的 `movementVelocity` 可能是 `(0, 0, 26)`。这个向量表示每秒 26 个单位的向前（Z 轴）动量。

由于我们的 `CharacterController` 期望我们通过提供一个世界空间向量（而非相对于变换组件朝向的局部向量）来移动它，这意味着我们必须使我们的 `movementVelocity` 相对于模型持有者的朝向，然后将结果提供给 `CharacterController.Move` 方法。

例如，当我们的 `movementVelocity` 为 `(0, 0, 26)` 时，我们将其理解为“相对于模型持有者朝向的 26 个单位向前动量”。但我们看待它的方式并非 `CharacterController` 看待它的方式。`CharacterController.Move` 方法在世界空间中移动，因此它会将该向量视为“世界空间中向前 26 个单位”，这也可以理解为“向北”。它会忽略模型持有者的朝向，从而给玩家带来非常糟糕的体验。

因此，我们必须使用 `TransformDirection` 变换方法，将 `movementVelocity` 设为模型持有者的局部变量。该方法接收一个相对于变换的 `Vector3` 方向，然后将其作为世界空间方向返回。换句话说，它帮我们处理了从局部空间到世界空间的转换。如果我们在 `movementVelocity` 为 `(0, 0, 26)` 时将其从局部空间转换到世界空间，而我们的模型持有者实际上正朝后（南方），那么 `movementVelocity` 就会变成 `(0, 0, -26)`，从而带我们向南移动，而不是向北。无论模型持有者面向哪个方向，这个逻辑都适用。如果我们正朝右，它会变成 `(26, 0, 0)`；如果正朝左，则变成 `(-26, 0, 0)`，或者介于两者之间的任何值。

这种方法是可行的，并且按此操作也能生效。我们可以像第一个项目那样处理速度，唯一的区别在于，在将速度提供给 `CharacterController` 实际执行移动之前，必须使用 `TransformDirection` 将其从局部空间转换为世界空间。

但在处理从边缘坠落和跳跃等情况时，维护起来就没那么容易了。请记住，当移动方向相对于模型持有者的朝向时，玩家可以获得向前的动量，然后通过转动鼠标轻松控制方向。无论他们面向哪个方向，速度都会将他们带向那个方向。但一旦他们处于空中，我们希望他们不能再通过转动摄像机来调整动量。如果我们一直只操作局部速度，玩家就可以向前跑，跳入空中，然后转动鼠标完全改变方向。他们可以从边缘跳下，然后在空中转身，安全地落在起跳点。这会导致一个相当不真实的移动系统。

因此事情变得更复杂了。每当进入空中时，我们必须将 `movementVelocity` 转换为世界空间。这样，它就会被锁定在起跳时面对的世界方向上，并保持固定。但落地后会发生什么？更复杂了！落地后，世界速度必须转换回局部 `movementVelocity`，以便我们再次控制动量。

这给速度管理增加了一层复杂性，而且当你考虑到可能有外部速度作用于玩家（例如被某物推挤，或玩家执行了类似第一个项目中实现的“冲刺”动作），且这些速度不受最大移动速度限制时，情况会变得更加棘手。

为了简化问题，我们将采用不同的方法。我们不再关注每个单独轴上的移动量，而是关注所谓的 `worldVelocity` `Vector3` 的**模长**。向量的模长是一个数学公式，可以计算出向量所经过的“距离”。它有时也被称为向量的**长度**。我们可以直接使用 `Vector3.magnitude` 属性来获取向量的模长，它会返回一个浮点数。我们其实不需要知道具体的数学公式，因为用通俗的话解释更简单：它返回“向量移动了多远”。如果你将 `Vector3` “A” 加到 `Vector3` 位置 “B” 上，那么 “B” 将从其原始位置移动 `A.magnitude` 个单位的距离。

接下来是 `Vector3.normalized` 成员，这是一个属性，它返回一个新的向量，方向与原向量相同，但模长被缩放为 1。换句话说，它实际上是在“将向量转换为一个方向”。

我们在之前的项目中已经见过 `normalized` 成员——我们在 `(to - from).normalized` 这个公式中使用过它，这个公式用于获取从 `Vector3` 位置“from”指向另一个 `Vector3` 位置“to”的方向。例如，要获取从敌人指向玩家的方向，可以这样做：

```
(playerPosition - enemyPosition).normalized
```

方向仍然是一个 `Vector3`；只不过它的模长为 1。因此，它可以乘以一个浮点数，将模长缩放为该浮点数值。这就是为什么 `.normalized` 可以被视为将向量转换为方向。一旦你归一化了一个 `Vector3`，就可以将其乘以一个浮点数，得到一个在该方向上移动那么多单位的 `Vector3`。

我们将利用这些概念来编写移动系统的代码。我们的速度将存储在一个单一的向量中，该向量描述玩家当前的世界空间速度。这个速度*始终*以世界空间表示，并且永远不会在世界空间和局部空间之间来回转换，而是利用一些关于速度模长的巧妙技巧。

当我们检测 WASD 键的输入时，我们并不以“单位/秒”来管理速度。我们只获取移动键按下时对应的局部方向。例如，如果只按 W，局部方向是 `(0, 0, 1)`；如果同时按 D（右）和 S（后），局部方向是 `(1, 0, -1)`，以此类推。

然后，我们可以使用 `TransformDirection` 方法，结合模型持有者的引用，将这个局部方向转换为世界空间方向。模型持有者会随着玩家移动鼠标瞄准摄像机而转动。我们将每秒的速度增量（一个浮点数）沿世界空间方向应用到 `worldVelocity` 上。

为了将移动速度限制在最大值，我们将使用 `worldVelocity` 的模长。如果模长等于我们的 `movespeed` 变量，说明我们已经在当前移动方向上以 `movespeed` 单位/秒的速度移动——无论那个方向是什么——因此我们不允许玩家在该方向上移动得更快。

理论说得够多了——现在你已经大致了解了我们的流程将如何运作，以及它与我们第一个项目的主要区别，让我们开始将其整合起来，以便在实践中看到这些概念的应用。

## 玩家脚本

我们在上一章中已经设置好了玩家游戏对象，因此只需进行少量调整即可为移动功能的实现做好准备。

向根级**玩家**游戏对象添加一个 `CharacterController` 组件。将 `CharacterController` 的**中心**设置为 `(0, 3, 0)`，**高度**设置为 `6`，**半径**设置为 `1`，这将使其与我们之前添加到模型持有者中的胶囊体相匹配。

现在，在脚本文件夹中创建一个 `Player` 脚本。让我们先声明变量，并勾勒出拆分更新逻辑的方法框架：

# 玩家移动系统

```csharp
//变量
[Header("引用")]
[Tooltip("挂载了 Player 脚本的根级 Transform 的引用。")]
public Transform trans;
[Tooltip("模型持有者 Transform 的引用。移动将相对于此 Transform 的朝向进行。")]
public Transform modelHolder;
[Tooltip("CharacterController 组件的引用。")]
public CharacterController charController;
[Header("重力")]
[Tooltip("玩家因重力所能达到的最大向下动量。")]
public float maxGravity = 92;
[Tooltip("向下速度从 0 达到 maxGravity 所需的时间。")]
public float timeToMaxGravity = .6f;
//属性：获取每秒作为重力施加的向下动量：
public float GravityPerSecond
{
    get
    {
        return maxGravity / timeToMaxGravity;
    }
}
//Y 轴速度存储在一个单独的浮点数中，与速度向量分开：
private float yVelocity = 0;
[Header("移动")]
[Tooltip("正常移动时每秒的最大地面速度。")]
public float movespeed = 42;
[Tooltip("从静止达到最大速度所需的时间（秒）。")]
public float timeToMaxSpeed = .3f;
[Tooltip("从全速移动至静止所需的时间（秒）。")]
public float timeToLoseMaxSpeed = .2f;
[Tooltip("当逆着现有动量移动时，额外速度增益的倍率。例如，0 表示无额外速度，.5 表示增加 50%，以此类推。")]
public float reverseMomentumMulitplier = .6f;
[Tooltip("空中移动时速度影响的倍率。例如，.5 表示 50%的速度。大于 1 的值会使你在空中移动更快。")]
public float midairMovementMultiplier = .4f;
[Tooltip("撞墙后保留速度的倍率。例如，1 表示全速，.2 表示 20%。")]
[Range(0, 1)]
public float bounciness = .2f;
//移动方向，相对于模型持有者的朝向：
private Vector3 localMovementDirection = Vector3.zero;
//当前世界空间速度；仅使用 X 和 Z 轴：
private Vector3 worldVelocity = Vector3.zero;
//当前是否在地面上，false 表示在空中：
private bool grounded = false;
//每秒获得的速度。当未接地时应用 midairMovementMultiplier：
public float VelocityGainPerSecond
{
    get
    {
        if (grounded)
            return movespeed / timeToMaxSpeed;
        //如果未接地，则使用 midairMovementMultiplier：
        else
            return movespeed / timeToMaxSpeed * midairMovementMultiplier;
    }
}
//基于 movespeed 和 timeToLoseMaxSpeed 的每秒速度损失：
public float VelocityLossPerSecond
{
    get
    {
        return movespeed / timeToLoseMaxSpeed;
    }
}
[Header("跳跃")]
[Tooltip("跳跃时提供的向上速度。")]
public float jumpPower = 76;
//更新逻辑：
void Movement(){}
void VelocityLoss(){}
void Gravity(){}
void Jumping(){}
void ApplyVelocity(){}
//Unity 事件：
void Update()
{
    Movement();
    VelocityLoss();
    Gravity();
    Jumping();
    ApplyVelocity();
}
```

为了定义重力，我们声明了`maxGravity`（重力可施加的最大向下速度值）和`timeToMaxGravity`（达到该最大向下速度所需的时间，以秒为单位）。减小`timeToMaxGravity`变量，重力将更快地对玩家产生完全效果。增大它，玩家会感觉更“飘”，在跳跃或踏出边缘后需要更长时间才开始下落。

实际的 Y 轴速度存储为私有变量`yVelocity`（浮点数），而速度的 X 和 Z 轴将存储在`worldVelocity`（`Vector3`）中。这样我们就可以追踪向外移动速度的大小，而不受 Y 轴影响。当我们对速度应用移动时，就会更清楚为什么采用这种方式。

我们的移动变量与第一个项目中的类似。`movespeed` 是我们在接地移动时，在 X 和 Z 轴上所能达到的最大速度。外力可能使我们移动得更快，但如果只是接地移动，我们无法获得超过`movespeed`的速度。

我们还使用了`timeToMaxSpeed` 和 `timeToLoseMaxSpeed`，它们被用于`VelocityGainPerSecond`和`VelocityLossPerSecond`属性中，这与第一个项目的移动系统相同。

`reverseMomentumMultiplier` 的概念也与第一个项目相同，尽管实现方式略有不同。它是移动速度的一个倍率，当我们试图逆着现有速度移动时（例如，已经在向东移动时试图向西走），会作为额外速度添加。设置得越高，玩家切换方向就越快。

`midairMovementMultiplier` 用于防止玩家在空中移动时获得与地面移动相同的速度。我们在获取`VelocityGainPerSecond`属性时应用它，但仅在`grounded`为 `false`（即我们在空中）时生效。

`bounciness` 是一个新变量，用于决定玩家在空中撞到墙壁时的反弹力度。我们不希望玩家在空中撞到墙壁时沿着墙壁滑动。如果那样的话，他们会一直贴着墙滑动，一旦升到墙顶就会继续前进。因此，你可以跳向墙壁，脸贴墙停一下，然后升到墙顶继续向前，仿佛刚才没有撞墙一样。为了避免这种情况，我们会在玩家撞墙时将其动量重新导向。或者，你可以将`bounciness`设置为 0，使玩家在撞墙时完全停止向外移动——他们不会反弹，而是像一团湿纸一样啪地贴在墙上。

在变量下方，我们通过空方法勾勒出了处理流程：

*   `Movement()` 将检查玩家是否按下了 WASD 键，并根据按下的键更新`localMovementDirection` 向量。如果按下了任何键，它将根据模型持有者的朝向将局部移动方向转换为世界空间，然后在该方向上对`worldVelocity`应用`VelocityGainPerSecond`。由于这是第一个执行的方法，其他方法如果需要，可以使用`localMovementDirection`来检查按下了哪些移动键。

*   `VelocityLoss()` 在我们接地时，假设我们没有按下任何移动键，或者我们的速度大小大于`movespeed`，则会使当前速度“逐渐衰减”。

*   `Gravity()` 只要我们在空中，就会从`yVelocity`中减去速度，但前提是我们的向下速度未超过`maxGravity`。

*   `Jumping()` 检查接地时是否按下了空格键。如果是，则通过增加`yVelocity`来添加`jumpPower`的向上动量。

*   `ApplyVelocity()` 方法将我们的`worldVelocity`和`yVelocity`合并，并通过 `CharacterController` 将其作为每秒的移动量进行应用。我们会利用 `CharacterController` 提供的一些信息来判断在移动过程中是否接触地面，如果接触了，就将`grounded`设为 `true`；否则设为 `false`。反过来，我们还会检查在移动过程中是否撞到了头。如果撞到了，我们会失去向上的速度，这样在撞到头后就会立即开始下落，而不是在重力开始下拉之前一直贴着表面滑动。

为了确保一切准备就绪，请继续将 `Player` 脚本的一个实例添加到根级 Player 游戏对象上。设置好三个引用：`trans`应指向根级“Player”变换组件，模型持有者可以从层级视图中拖拽到对应字段上进行引用，而你刚刚添加到 Player 游戏对象上的 `CharacterController`，也可以通过同一个检视面板拖拽到“Char Controller”字段上。

## 移动速度

# 角色移动实现

让我们从基础的地面移动开始，并在此基础上逐步完善。首先，我们将填充 `Movement` 方法的代码，该方法将使我们的 WASD 键影响 `worldVelocity`：

```csharp
void Movement()
{
//每帧，我们将局部移动方向重置为零，并根据 WASD 键设置其 X 和 Z 分量：
localMovementDirection = Vector3.zero;
//右和左（D 和 A）：
if (Input.GetKey(KeyCode.D))
    localMovementDirection.x = 1;
else if (Input.GetKey(KeyCode.A))
    localMovementDirection.x = -1;
//前和后（W 和 S）：
if (Input.GetKey(KeyCode.W))
    localMovementDirection.z = 1;
else if (Input.GetKey(KeyCode.S))
    localMovementDirection.z = -1;
//如果本帧按下了任意移动键：
if (localMovementDirection != Vector3.zero)
{
    //将局部移动方向转换为世界方向，相对于模型持有者：
    Vector3 worldMovementDirection = modelHolder.TransformDirection(localMovementDirection.normalized);
    //我们将计算一个乘数，根据我们试图移动的方向来添加反向动量乘数。
    float multiplier = 1;
    //如果直接朝向现有速度方向移动，点积为 1；
    //如果垂直于现有速度方向移动，点积为 0；
    //如果直接背离现有速度方向移动，点积为 -1。
    float dot = Vector3.Dot(worldMovementDirection.normalized, worldVelocity.normalized);
    //如果我们正在以任何程度背离速度方向移动，
    if (dot < 0)
    {
        //我们将乘数设为 1 加上反向动量，这样当我们试图反向移动时，会获得额外的速度变化。
        multiplier = 1 + reverseMomentum;
    }
    //根据乘数计算新的速度：
    Vector3 newVelocity = worldVelocity + worldMovementDirection * movespeed * multiplier * Time.deltaTime;
    //如果我们已经以超过 'movespeed' 单位/秒的速度移动，
    if (worldVelocity.magnitude > movespeed)
        worldVelocity = Vector3.ClampMagnitude(newVelocity, worldVelocity.magnitude);
    //否则，如果我们尚未达到 'movespeed' 单位/秒的速度，
    //我们将把大小限制在最大 'movespeed'：
    else
        worldVelocity = Vector3.ClampMagnitude(newVelocity, movespeed);
}
}
```

首先，我们将 `localMovementDirection` 设置为指向玩家通过 WASD 键按下的方向。我们只使用 X 和 Z 轴，它们的值要么是 0、1，要么是 -1。这是玩家试图移动的方向，相对于模型持有者的朝向。

我们通过调用 `TransformDirection` 方法，将这个相对于模型持有者的局部方向转换为世界空间中的方向，并将结果存储在名为 `worldMovementDirection` 的变量中。这样，我们就知道了我们希望速度受移动影响而趋向的方向，并且由于它是世界空间中的方向，我们可以用它来添加到 `worldVelocity` 中。

当我们将 `localMovementDirection` 传入 `TransformDirection` 方法时，我们对其进行了归一化处理，这一点我们在本书第 20 章的第一个项目中实现冲刺机制时已经讨论过。严格来说，如果按下了两个移动键，我们的世界方向向量的大小并不正好是 1。例如，像 (1, 0, 1) 这样的向量，其大小不是 1，而是稍高一些——大约 1.41——因为它比像 (0, 0, 1) 或 (1, 0, 0) 这样的向量移动了稍远的距离。因此，如果我们直接使用它，斜向移动时速度会稍快一些，所以我们对其进行归一化。这样就能确保斜向移动不会比直接向前、向后、向左或向右移动“更高效”。

在使用那个世界方向应用速度变化之前，我们计算了 `multiplier` 变量，这就是我们应用反向动量影响的方式。这里使用了一个对我们来说全新的静态 `Vector3` 方法 `Dot`。它返回的是两个向量的所谓“点积”。该方法应传入两个归一化向量——即大小均为 1 的向量。正如注释所述，如果向量 A 与向量 B 指向相同方向，点积为 1；如果指向垂直方向（90 度角），点积为 0；如果指向完全相反的方向，点积为 -1。不过，它并不仅仅是这三个值之一——它可以是介于它们之间的任何分数值。因此，如果 A 与 B 指向几乎相同但并非完全一致的方向，它可能会返回一个略低于 1 的值，比如 0.9。

我们将使用“点积”来确定有多少“反向动量乘数”会被加到我们声明的“乘数”上。首先，检查“点积”是否小于 0。如果它大于 0，说明运动方向与世界速度方向之间的夹角不超过 90 度。因此，这并非真正的反向动量，所以我们不应用任何额外的乘数。由于我们声明“乘数”时默认值为 1，这意味着它完全不会影响运动。

然而，如果“点积”小于 0，我们会将“点积”作为分数，按比例将“反向动量乘数”加到乘数上。我们使用“-”运算符来翻转“点积”，使其范围变为 0 到 1 之间，而不是-1 到 0。如果不这样做，由于我们加的是一个负值，就会降低“乘数”的值。当然，你也可以不翻转“点积”，而是将代码行改为以下形式来直接减去该值：

```
multiplier -= dot * reverseMomentumMulitplier;
```

两种写法效果相同，只是实现方式略有差异。我坚持使用原始示例中的“+=”方式，因为在这个公式中乘数只会被增加，所以对我来说看到“+=”更符合直觉——但实际上，两种方式效果一样，所以不是什么大问题。

经过计算后，如果“反向动量乘数”保持默认值 0.6，我们的乘数范围将在 1.0 到 1.6 之间。

之后，我们会运用一些向量技巧来应用速度。首先，在一个单独的向量中计算新速度。具体做法是：从现有的“世界速度”出发，加上本帧想要增加的速度。我们使用之前计算出的世界移动方向，将其乘以每秒想要获得的速度；再加上我们刚计算出的“乘数”，并且一如既往地，再次出现 `Time.deltaTime`，因为我们希望这是“每秒获得的速度”。

在应用新速度时，我们必须确保速度不会超过其允许的最大值。由于我们不像第一个项目那样分别处理每个轴向，因此需要采用不同的方法。简单的解决方案是使用 `Vector3.ClampMagnitude` 静态方法。该方法接收一个 `Vector3` 向量和一个表示该向量允许最大幅度的浮点数。它会返回相同的向量，但如果向量的幅度大于该浮点数值，则会被缩放至该浮点数值；如果幅度没有更大，则原样返回向量。

我们以两种不同的方式限制幅度。如果幅度已经大于“移动速度”，这意味着可能有外力推了我们一把。我们不想一直将幅度限制在“移动速度”上，因为那样的话外力影响就不再可能了。如果我们持续将世界速度的幅度限制在“移动速度”上，那些比我们自身移动能力更强的外力所施加的推力会立即被削弱。相反，我们希望让外力带来的额外动量随时间逐渐衰减，这样玩家在这些情况下需要更长时间才能“滑行”停止。我们将在 `VelocityLoss` 方法中处理这种情况（目前该方法为空，但很快就会实现）。

但如果我们的移动速度没有超过“移动速度”，我们希望将幅度限制在“移动速度”的最大值，这样在正常奔跑时，我们就不会移动得过快。

这样，我们就能在应用速度时，根据移动方向调整动量，同时确保当前动量永远不会超过“移动速度”。当幅度大于“移动速度”时，同样的概念也适用。假设我们被某种东西推了一下，比如敌人攻击或力场推动。再假设我们的移动速度为 60，但由于外力作用，世界速度的幅度现在变成了 90。

如果我们逆着动量方向移动，那么幅度限制就不起作用了，因为逆着动量移动本身就会降低世界速度的幅度。我们是在对抗现有的动量，在改变方向的过程中将幅度降至 0。

但如果我们顺着同一方向移动，我们的移动不会增加速度，因为幅度被阻止超过当前值。

实际上，当“世界速度”的幅度高于“移动速度”时，我们保留了其现有幅度，同时仍然允许玩家逆着它移动来对抗动量。

## 应用移动

# 角色移动与物理实现

让我们将移动应用到玩家身上，以便观察其实际效果。我们将补全在 `Update` 中调用的最后一个方法——`ApplyVelocity` 方法的代码：

```csharp
void ApplyVelocity()
{
    //在地面时，施加微小的向下速度以保持正确的接地状态：
    if (grounded)
        yVelocity = -.1f;
    //计算本帧将接收的移动量：
    Vector3 movementThisFrame = (worldVelocity + (Vector3.up * yVelocity)) * Time.deltaTime;
    //计算未碰撞任何物体时移动后的预期位置：
    Vector3 predictedPosition = trans.position + movementThisFrame;
    //执行移动：
    charController.Move(movementThisFrame);
    //检查接地状态：
    if (!grounded && charController.collisionFlags.HasFlag(CollisionFlags.Below))
        grounded = true;
    else if (grounded && !charController.collisionFlags.HasFlag(CollisionFlags.Below))
        grounded = false;
    //在半空中碰到侧面时从墙壁弹回：
    if (!grounded && charController.collisionFlags.HasFlag(CollisionFlags.Sides))
    {
        worldVelocity = (trans.position - predictedPosition).normalized * (worldVelocity.magnitude * bounciness);
    }
    //如果正在上升且撞到上方物体，则失去 Y 轴速度：
    if (yVelocity > 0 && charController.collisionFlags.HasFlag(CollisionFlags.Above))
        yVelocity = 0;
}
```

因为我们将通过询问 `CharacterController`“上次调用 `Move()` 时是否碰到了下方的物体？”来判断是否接地，所以我们在接地时施加一个恒定的、可忽略不计的向下速度。这样，如果我们在接地时移动，就会稍微向下移动，从而接触到脚下的地面。如果不这样做，我们会直接向外移动，`CharacterController` 就不会认为我们接地了，因为我们的底部没有碰到任何东西。

我们将本帧要移动的向量存储在一个变量中，稍后将其传递给 `CharacterController` 的 `Move` 调用。速度的计算方法是：取 `worldVelocity`（即我们的 X 和 Z 轴速度），然后加上一个 `Vector3(0, yVelocity, 0)`。请记住，`Vector3.up` 只是 `new Vector3(0, 1, 0)` 的简写形式。将一个浮点数乘以 `Vector3.up` 就是“向上移动这个数值”的意思。

我们还存储了一个向量，表示如果没有障碍物，移动后的预期位置。这用于计算弹跳方向。

移动后，我们可以使用 `CharacterController.collisionFlags` 成员来检查构成控制器的胶囊体在最后一次移动调用期间哪些部分发生了碰撞。

这是一个**位掩码**，其行为类似于层级遮罩。还记得层级遮罩本质上是一个包含每个层级的“复选框”列表吗？每个单独的层级都可以是真或假。碰撞标志的工作原理与此相同，只不过不是层级，而是碰撞方向：**下方**、**侧面**和**上方**。我们可以使用 `HasFlag` 方法，如果下方、侧面或上方发生了碰撞，则返回 `true`。在单次 `Move` 调用中，可能在一个或多个方向上发生碰撞，因此每个方向在任何时候都可能为真或假。

如果我们当前未接地，并且碰到了下方的物体，那么我们就变为接地状态。

之后，我们检查是否处于接地状态，但没有碰到任何下方的物体。在这种情况下，我们必须变为半空状态（未接地）。

我们还在这里执行“弹跳”。当我们在半空中从侧面撞到物体时，我们会调整速度。这是通过将速度方向从预期位置重定向到我们最终到达的实际位置来实现的。然后，我们将该方向乘以速度大小，该大小受我们的 `bounciness` 变量影响。如果 `bounciness` 为 1，则重定向全部速度大小。如果为 0.5，则只重定向 50% 的速度大小，导致我们在撞墙时损失部分动量。

之后，我们还检查顶部是否发生碰撞。如果我们撞到了上方的物体，我们会失去所有正的 `yVelocity`。如果不实现这一点，我们会一直向上顶着上方的物体上升，直到重力将我们的 `yVelocity` 降到 0 以下。这样，一旦我们撞到头，它就会立即降到 0，导致我们开始下落。

有了这些，你就可以使用 WASD 键测试移动了。当然，我们还需要在松开 WASD 键时让移动停止；否则，我们会一直移动下去。

## 速度衰减

让我们实现 `VelocityLoss` 方法，这样我们就可以移动而不用担心陷入永动状态：

```csharp
void VelocityLoss()
{
    //只要处于接地状态，并且要么没有按住移动键，要么移动速度快于'movespeed'，就衰减速度：
    if (grounded && (localMovementDirection == Vector3.zero || worldVelocity.magnitude > movespeed))
    {
        //计算本帧将衰减的速度量：
        float velocityLoss = VelocityLossPerSecond * Time.deltaTime;
        //如果衰减的速度量大于世界速度大小，则将速度归零以完全静止：
        if (velocityLoss > worldVelocity.magnitude)
        {
            worldVelocity = Vector3.zero;
        }
        //否则，如果衰减的速度量小于当前速度大小...
        else
        {
            //沿世界速度的相反方向施加速度衰减：
            worldVelocity -= worldVelocity.normalized * velocityLoss;
        }
    }
}
```

我们首先检查应该发生速度衰减的情况：

*   我们必须处于接地状态，而不是半空中。
*   我们不能按住任何 WASD 键。为了确定这一点，我们使用在 `Movement` 方法中每帧设置的 `localMovementDirection` 向量。
*   或者，如果我们按住了任何 WASD 键，但只要我们的世界速度大小大于 `movespeed`，我们仍然会衰减速度。

注意第一个 `if` 语句中包围 `||` 运算符及其值的括号。如果没有这些括号，`&&` 运算符将应用于 `grounded` 和 `localMovementDirection == Vector3.zero`，这会完全破坏条件。

为了施加速度衰减，我们首先在一个临时变量中计算本帧应该衰减的速度大小。然后，我们必须以两种方式之一来施加它。如果本帧衰减的速度大小大于我们世界速度的大小，那么施加它应该会终止所有动量，因此我们将 `worldVelocity` 设置为 `Vector3.zero`。

否则，如果我们不会在本帧失去所有速度大小，我们将速度衰减作为与 `worldVelocity` 当前运动方向相反的动量来施加。看到这一点，应该会更清楚为什么我们必须区分这两种施加速度的方法。如果我们每帧只执行后一种方法，那么我们实际上永远不会完全停止移动。我们会向相反方向施加速度，直到动量反转；然后我们会一次又一次地这样做，不断反转方向，因为我们每帧都在不断地增加一些速度。

现在，这应该允许我们在游戏中四处移动，并且一旦我们松开 WASD 键，就会随时间失去所有速度。

## 重力与跳跃

现在只剩下垂直轴了。首先，我们来填充**重力**方法，它只有几行简单的代码：

```csharp
void Gravity()
{
    //当未着地且 Y 轴速度大于最大重力值时，持续减少 Y 轴速度，但不低于最大重力值：
    if (!grounded && yVelocity > -maxGravity)
        yVelocity = Mathf.Max(yVelocity - GravityPerSecond * Time.deltaTime, -maxGravity);
}
```

由于 `maxGravity` 被设置为一个正值，表示“因重力作用我们所能达到的最大向下动量”，因此在将其应用于 `yVelocity` 时，我们需要进行一点符号转换。如果 `yVelocity` 为正，我们将向上移动；如果为负，则向下移动。因此，重力需要从我们的 `yVelocity` 中减去。我们使用 `Max` 函数来确保它不会低于 `-maxGravity`。

我们仅在 `yVelocity` 尚未小于 `-maxGravity` 时才执行此操作。这确保了外力可以比重力更猛烈地驱动我们向下，但即便如此，重力也不会像通常那样持续施加并限制向下的动量。

完成这些后，你可以在场景中添加一个大立方体作为行走地面，将玩家角色放置在上面，然后运行游戏并走出边缘。一旦角色的脚离开立方体，它就应该开始下落。

不过，让我们先实现跳跃功能，以便角色能够重新跳回立方体上：

# 角色跳跃功能实现

```csharp
void Jumping()
{
    if (grounded && Input.GetKeyDown(KeyCode.Space))
    {
        //开始以每秒'jumpPower'的速度向上移动：
        yVelocity = jumpPower;
        //既然我们知道刚刚跳起，就不再将其视为着地状态：
        grounded = false;
    }
}
```

同样，这并不复杂。我们只允许在着地状态下跳跃，并且按下空格键时触发。由于我们知道角色处于着地状态且没有向下速度（除了用于保持地面检测正常工作的默认值-1），我们的`yVelocity`可以直接用`=`设置为`jumpPower`，而不是用`+=`累加。

你可能会疑惑，为什么在跳跃发生时有必要将`grounded`设置为`false`。在着地状态下，我们会在`ApplyVelocity`方法中持续将`yVelocity`设置为-1，而该方法恰好在`Jumping`方法之后被调用。如果我们不在此处将`grounded`设置为`false`，那么跳跃后立即就会发生这种情况，这将导致跳跃无效——我们在此处设置的`yVelocity`会立即被`ApplyVelocity`方法重置为-1。

完成这些后，你可以再次测试，并尝试按空格键跳跃。你会根据重力设置和跳跃力量上升和下落。跳跃的高度取决于所有这些变量的组合：最大重力值、达到最大重力所需的时间以及跳跃力量。

## 总结

在本章中，我们学习了一些更高级的向量操作技巧，用于在鼠标瞄准的设定下实现玩家移动、跳跃和重力效果。需要记住的一些关键点如下：

*   向量的`模`（也称为`长度`）表示它经过的距离。

*   `归一化`向量是指模为 1 的向量。这可以看作是一个“方向”。将其乘以浮点数“X”，即可沿给定方向移动 X 个单位。

*   使用`CharacterController`调用`Move`后，可以通过其`collisionFlags`成员测试碰撞器上发生碰撞的位置。使用`collisionFlags.HasFlag`方法，并传入`CollisionFlags`枚举作为参数，该枚举包含`None`、`Sides`、`Above`或`Below`这些值。