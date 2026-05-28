# 七、输入类

在这一章中，我们将详细回顾用于驱动游戏控件的输入类。我应该提到的是，Hover Racers 支持键盘、鼠标、控制器和触摸输入。我们在这一章要看的类如下：

1. 字符马达

2. FPS 输入控制器

3. MouseLookNew

4. GameState(仅触摸输入片段)

`CharacterMotor`类可能是列出的类中最复杂的。它包含以下子类：

1. 性格运动

2. 字符电机滑动

3. 角色机动跳跃

这些类用于管理悬停赛车运动的不同组件。剩下的类`FPSInputController`和`MouseLookNew`不太复杂，没有定义任何子类。让我们从`CharacterMotor`的子类开始回顾。我们在本章中学习的类可以在下面列出的两个位置中找到：

1. \标准资源\角色控制器\源\脚本\

2. \标准资产\mmg\_scripts\

如果你在寻找一个特定的类时遇到了麻烦，只需在 Unity 编辑器中使用“项目”面板的搜索栏来搜索它，或者在 Visual Studio 的“解决方案资源管理器”面板中寻找它。

## 课程回顾：角色运动

`CharacterMotorMovement`类用于控制角色马达以移动一个对象。这个类很简洁，所以我们将放弃更冗长的类回顾过程，只在这里列出这个类。

```cs
[System.Serializable]
public class CharacterMotorMovement {
   public float maxForwardSpeed = 3.0f;
   public float maxSidewaysSpeed = 10.0f;
   public float maxBackwardsSpeed = 10.0f;
   public AnimationCurve slopeSpeedMultiplier = new AnimationCurve(new Keyframe(-90, 1), new Keyframe(0, 1), new Keyframe(90, 0.70f));

   public float maxGroundAcceleration = 30.0f;
   public float maxAirAcceleration = 20.0f;
   public float gravity = 10.0f;
   public float maxFallSpeed = 22.0f;

   [System.NonSerialized]
   public CollisionFlags collisionFlags;

   [System.NonSerialized]
   public Vector3 velocity;

   [System.NonSerialized]
   public Vector3 frameVelocity = Vector3.zero;

   [System.NonSerialized]
   public Vector3 hitPoint = Vector3.zero;

   [System.NonSerialized]
   public Vector3 lastHitPoint = new Vector3(Mathf.Infinity, 0, 0);
}
```

Listing 7-1 `CharacterMotorMovement` Class Review 1

在我深入研究代码评审之前，我想花点时间提一下前面列出的类中使用的一些代码属性。属性用来明确地告诉 Unity 某些类字段的值应该被序列化并用来驱动“Inspector”面板值。硬币反面是`System.NonSerialized`属性。此属性用于从序列化和显示过程中对通常会被序列化的字段进行转义。简而言之，“检查器”面板不会显示具有非序列化属性的字段，即使它们通常会显示。

在课堂评论上。`CharactorMotor`类由一系列公共类字段组成。前三个字段用于设置影响悬停赛车运动的向前、向后和侧向速度的最大速度。请记住，作为游戏初始化过程的一部分，这些值在代码的其他部分进行了细化。`slopeSpeedMultiplier`字段是 Unity 的`AnimationCurve`类的一个实例。它用于修改悬停赛车在地面遇到斜坡或斜面时的速度。

`maxGroundAcceleration`类字段用于控制汽车的水平加速度。下一个字段`maxAirAcceleration`以同样的方式工作，除了它在悬停赛车离开地面时应用。`gravity`场被用来施加一个向下的力，使悬停赛车回到地面。`maxFallSpeed`场控制汽车在重力作用下落回地面的速度。接下来，`collisionFlag`字段用于报告悬停赛车的碰撞信息。

`velocity`向量跟踪悬停赛车的当前速度。`frameVelocity`字段类似，但在内部使用，大概是为了跟踪每一帧游戏的速度。最后列出的两个字段`hitPoint`和`lastHitPoint`，用于在`CharacterMotor`类中跟踪内部速度控制的运动过程中的碰撞点。接下来我们来看看`CharacterMotorJumping`类。

## 课程回顾：角色摩托跳跃

`CharacterMotorJumping`用于帮助管理跳跃过程中的角色移动。我在这里枚举一下班级，供大家复习。

```cs
[System.Serializable]
public class CharacterMotorJumping {
   public bool enabled = true;
   public float baseHeight = 1.0f;
   public float extraHeight = 4.1f;
   public float perpAmount = 0.0f;

   public float steepPerpAmount = 0.5f;

   [System.NonSerialized]
   public bool jumping = false;

   [System.NonSerialized]
   public bool holdingJumpButton = false;

   [System.NonSerialized]
   public float lastStartTime = 0.0f;

   [System.NonSerialized]
   public float lastButtonDownTime = -100.0f;

   [System.NonSerialized]
   public Vector3 jumpDir = Vector3.up;
}
```

Listing 7-2 `CharacterMotorJumping` Class Review 1

需要注意的是，我们正在复习的类并没有被游戏主动使用。我想覆盖它，所以你可以在你的下一个游戏中添加不同种类的跳跃。第一个字段`enabled`表示跳转功能激活。以下两个类字段`baseHeight`和`extraHeight`设置跳跃基础高度和额外跳跃高度值。随后，在计算中使用`perpAmount`和`steepPerpAmount`来确定角色如何在斜坡和陡坡上跳跃。跳跃标志用于指示字符是否被标记为跳跃。

游戏中的其他类跟踪玩家状态并记录悬停赛车是否跳跃。在我们的例子中，与跳跃标记的碰撞决定了悬停赛车是否在跳跃。因为参赛者不会在按下按钮时跳跃，这很有趣，因为游戏没有使用默认的跳跃修改代码。因此，这个类可能无法准确描述角色的跳跃状态。下一个字段`holdingJumpButton`是一个布尔值，表示跳转按钮被按下。最后但同样重要的是，`jumpDir`字段指示跳转的方向。下一堂课，我们将看看模型的悬停赛车的滑动或侧向运动。

## 课程回顾：角色摩托滑行

`CharacterMotorSliding`类类似于我们刚刚讨论过的子类。让我们来看看。

```cs
[System.Serializable]
public class CharacterMotorSliding {
   public bool enabled = true;
   public float slidingSpeed = 15.0f;
   public float sidewaysControl = 1.0f;
   public float speedControl = 0.4f;
}
```

Listing 7-3 `CharacterMotorSliding` Class Review 1

正如我前面提到的，这个类用于控制一个悬停赛车的左右运动。第一个字段指示是否启用滑动。第二个条目`slidingSpeed`表示滑动的速度，而`sidewaysControl`字段用于跟踪玩家对横向移动的控制程度。最后，`speedControl`域用于控制玩家可以在多大程度上影响悬浮赛车的滑行速度。子类评审到此结束。接下来，我们将仔细看看`CharacterMotor`类。

## 课程回顾:角色马达

`CharacterMotor`类负责悬停赛车的基本动作。这个类管理的跳跃和重力实际上被游戏禁用了。启用滑动和水平移动。这个类的顶部列出了一个代码属性:

```cs
[RequireComponent(typeof(CharacterController))]
```

这个代码属性表明这个`MonoBehaviour`组件需要存在一个附加到同一个`GameObject`的`CharacterController`组件。这是通过 Unity 编辑器处理的。如果角色 motor 似乎知道 hover racer 的碰撞状态，那是因为它从`CharacterController`类中获得了该信息，我们稍后将对此进行介绍。我还应该提到的是`FPSInputController`脚本驱动了`CharacterContoller`。这样，输入向量由`FPSInputController`更新。

游戏中的输入和移动设置有点复杂，所以我们在这里概述一下。

![img/520710_1_En_7_Fig1_HTML.png](img/520710_1_En_7_Fig1_HTML.png)

图 7-1 Hover Racers 输入图

不算太坏。如果我们从头开始编写自己的控制器，这看起来可能会有点不同。但在这种情况下，我们使用的是 Unity 的一些传统控制器类，所以这就是我们所得到的。话虽如此，我们还是来略述一下我们的课堂复习吧。

1. 类别字段
2. 相关的方法大纲/类头
3. 支持方法详细信息
4. 主要方法详细信息
5. 示范

没有静态类成员或枚举可言，所以我们将跳过审查过程中的这些部分。我们有一些工作要做；我们开始吧。

### 类别字段:角色马达

第一个`CharacterMotor`类字段如下。

```cs
public bool aiOn = false;
bool canControl = true;
bool useFixedUpdate = true;

Listing 7-4CharacterMotor Class Fields 1
```

`aiOn`字段是一个布尔标志，指示当前悬停赛车的 AI 控制是否有效。`canControl`字段是另一个布尔标志，用于指示玩家是否可以控制悬停赛车。集合中的最后一个条目是`useFixedUpdate`布尔。如果此字段设置为 true，该类将使用固定更新调用。固定更新呼叫仅仅是固定速率的更新呼叫。这不同于我们目前所见的标准`Update`方法。标准的`Update`方法在每个游戏帧被调用一次。然而，由于游戏帧速率的波动，其速率是可变的。对于重要的物理计算，我们使用`FixedUpdate`回调方法，因为它更稳定可靠。

```cs
public Vector3 inputMoveDirection = Vector3.zero;
public bool inputJump = false;
public CharacterMotorMovement movement = new CharacterMotorMovement();

public CharacterMotorJumping jumping = new CharacterMotorJumping();

public CharacterMotorSliding sliding = new CharacterMotorSliding();

public bool grounded = true;

Listing 7-5CharacterMotor Class Fields 2
```

`inputMoveDirection`矢量代表由`FPSInputController`设定的运动方向。`inputJump`字段是一个布尔标志，用于指示跳转按钮已被按下。通常这个输入会来自于`FPSInputController`，但是我们已经改变了那个脚本的默认功能，使用了一个更适合赛车游戏的输入映射，禁用了基于按钮按压`–`的跳跃。在`inputJump`字段之后是用于模拟角色运动的三个字段。我们刚刚回顾了它们，所以我假设你对它们的内容有一个坚实的概念。最后，我们有接地字段，用来表示角色是接地的。

```cs
public Vector3 groundNormal = Vector3.zero;
private Vector3 lastGroundNormal = Vector3.zero;
private Transform tr;
private CharacterController controller;

Listing 7-6CharacterMotor Class Fields 3
```

我们要查看的最后一组类字段从`groundNormal`向量开始。该字段是一个与地面垂直相交的`Vector3`实例，用于确定地面坡度等。该字段之后是`lastGroundNormal`字段，用于跟踪之前的地面法向量。`Transform`、`tr`用于在计算过程中保存对 Unity `Transform`对象的引用。变换对象用于定位和缩放 Unity `GameObjects`。

`CharacterController`字段`controller`是对所需的`CharacterController`组件的引用。最终是控制器被这个类移动，它是碰撞数据的来源，指示角色被固定或遇到斜坡或陡坡。最后两个字段是我们多次遇到的标准类初始化步骤的一部分。接下来，我们将检查该类的相关方法。

### 相关的方法大纲/类头:字符马达

`CharacterMotor`类有许多方法供我们研究，如下所列。

```cs
//Main Methods
void Awake();
private void UpdateFunction();
void FixedUpdate();
void Update();
void OnControllerColliderHit(ControllerColliderHit hit);

//Support Methods
private Vector3 ApplyInputVelocityChange(Vector3 velocity);

private Vector3 ApplyGravityAndJumping(Vector3 velocity);

private Vector3 GetDesiredHorizontalVelocity();
private Vector3 AdjustGroundVelocityToNormal(Vector3 hVelocity, Vector3 groundNormal);

private bool IsGroundedTest();
float GetMaxAcceleration(bool grounded);
float CalculateJumpVerticalSpeed(float targetJumpHeight);

bool TooSteep();
float MaxSpeedInDirection(Vector3 desiredMovementDirection);

Listing 7-7CharacterMotor Pertinent Method Outline/Class Headers 1
```

该类的导入语句和头文件如下。

```cs
using UnityEngine;

//Require a character controller to be attached to the same game object
[RequireComponent(typeof(CharacterController))]
[AddComponentMenu("Character/Character Motor")]

public class CharacterMotor : BaseScript {}

Listing 7-8CharacterMotor Pertinent Method Outline/Class Headers 2
```

注意我们之前讨论过的`RequireComponent`条目。该条目下面是一个 Unity 特有的代码属性，用于在查看`CharacterMotor`组件所连接的`GameObject`时定制“检查器”面板。在这种情况下，它只是添加一个列出了名称的菜单标题。在下一节，我们将看看类的支持方法。还要注意，这个类扩展了`BaseScript`类，因此是一个`MonoBehaviour`实例，具有`BaseScript`类提供的所有默认功能。

### 支持方法详细信息:字符马达

类的支持方法相当复杂。有许多向量运算需要从代码和数学两方面进行大量解释。我不准备在这篇文章中深入讨论这些材料。我们将从一个更高的层次来回顾这些方法，并尝试关注这些方法实际上做了什么，而不是数学是如何工作的。我邀请你分解任何复杂的计算，自己对所涉及的数学做出决定。

我们要回顾的第一个方法是`ArrayInputVelocityChange`方法。这个方法采用一个`Vector3`速度参数，它应该代表输入驱动的速度向量。该方法考虑了地面坡度、滑动方向和速度。它强制执行最大速度变化，并检查角色是否在跳跃。现在，把你的注意力放在`ApplyGravityAndJumping`方法上，快速浏览一下代码。`ApplyGravityAndJumping`方法负责处理关于跳跃、地面坡度、最大下落速度和重力的垂直轴调整。请记住，这种方法并没有在游戏中使用，而是设计用于基于按钮按下`–`的跳跃。悬停赛车游戏，因为是，使用基于碰撞的跳跃标记，而不是按钮按下跳跃控制。

`GetDesiredHorizontalVelocity`方法负责获取`inputMoveDirection`并确定角色在给定方向的最大速度。这种方法将基于斜坡速度乘数曲线修改汽车在斜坡上的最大速度，这是我们之前讨论过的`CharacterMotorMovement`类字段。下面的方法`AdjustGroundVelocityToNormal`用于通过一系列叉积矢量运算来调整地面速度矢量。这为基于输入的地面运动建立了一个清晰的、正确定向的矢量。

这个条目后面是`IsGroundedTest`方法。该方法返回一个布尔值，指示角色是否接触地面。随后，`GetMaxAcceleration`方法根据汽车的状态返回运动类的最大地面或空中加速度。根据`targetJumpHeight`和当前重力计算出`CalculateJumpVerticalSpeed`方法。`TooSteep`方法使用`groundNormal`向量和控制器字段的`slopeLimit`来确定地面坡度对赛车来说是否太陡。

`MaxSpeedInDirection`是一种用于确定角色在给定方向上移动的最大速度的方法，考虑了横向和向后的速度。同样，我们没有像通常那样详细地讨论支持方法，以避免冗长的数学讨论。在审查代码时，请关注所列出的支持方法的用法。这让我们得出了`CharacterMotor`类的支持方法的结论。在下一个复习部分，我们将看看这个类的主要方法。

### 主要方法详细信息:字符马达

我们复习的第一个主要方法是`Awake`法。`Awake`方法是一种类似于`Start`方法的 Unity 组件生命周期回调方法。`Awake`和`Start`方法的区别在于`Start`方法仅在脚本被启用并且所有对象都被初始化之后才被调用，这样你就可以在加载脚本实例时调用`Awake`的同时连接到它们。这两个函数都是在第一个`Update`方法之前调用的，两者没有性能差异。

```cs
01 void Awake() {
02    controller = GetComponent<CharacterController>();
03    tr = transform;
04    base.PrepPlayerInfo(this.GetType().Name);
05    if (BaseScript.IsActive(scriptName) == false) {
06       Utilities.wrForce(scriptName + ": Is Deactivating...");
07       return;
08    } else {
09       aiOn = p.aiOn;
10    }
11 }

Listing 7-9CharacterMotor Main Method Details 1

```

前两行代码根据附加的、必需的`CharacterController`组件和当前游戏对象的转换来设置`controller`和`tr`类字段。第 4 行的代码通过加载`GameState`和`PlayerState`数据来准备类。第 5–10 行的代码片段负责检查类的初始化是否成功。如果没有，该类打印一些日志并返回，第 6 行和第 7 行。如果初始化成功，则`aiOn`字段被更新以匹配第 9 行上当前玩家的状态。下一个要回顾的主要方法是`UpdateFunction`方法。

这个方法处理类的更新，并根据`useFixedUpdate`字段的值由`FixedUpdate`或`Update`方法调用。通过这种方式，我们将实际的更新代码抽象为一个级别，这样它就可以被两个不同的回调方法访问。这减少了冗余。让我们跳到一些代码中。

```cs
01 private void UpdateFunction() {
02    if (BaseScript.IsActive(scriptName) == false) {
03       return;
04    }
05
06    // We copy the actual velocity into a temporary variable that we can manipulate.
07    Vector3 velocity = movement.velocity;
08
09    // Update velocity based on input
10    velocity = ApplyInputVelocityChange(velocity);
11
12    // Apply gravity and jumping force
13    velocity = ApplyGravityAndJumping(velocity);
14
15    // Save lastPosition for velocity calculation.
16    Vector3 lastPosition = tr.position;
17
18    // We always want the movement to be framerate independent.  Multiplying by Time.deltaTime does this.
19    Vector3 currentMovementOffset = velocity * Time.deltaTime;
20
21    // Find out how much we need to push towards the ground to avoid losing grounding
22    // when walking down a step or over a sharp change in slope.
23    float pushDownOffset = Mathf.Max(controller.stepOffset, new Vector3(currentMovementOffset.x, 0, currentMovementOffset.z).magnitude);
24    if (grounded) {
25       currentMovementOffset -= pushDownOffset * Vector3.up;
26    }
27
28    // Reset variables that will be set by collision function
29    //movingPlatform.hitPlatform = null;
30    groundNormal = Vector3.zero;
31
32    // Move our character!
33    movement.collisionFlags = controller.Move(currentMovementOffset);
34
35    movement.lastHitPoint = movement.hitPoint;
36    lastGroundNormal = groundNormal;
37
38    // Calculate the velocity based on the current and previous position.
39    // This means our velocity will only be the amount the character actually moved as a result of collisions.
40    Vector3 oldHVelocity = new Vector3(velocity.x, 0, velocity.z);
41    movement.velocity = (tr.position - lastPosition) / Time.deltaTime;
42    Vector3 newHVelocity = new Vector3(movement.velocity.x, 0, movement.velocity.z);
43
44    // The CharacterController can be moved in unwanted directions when colliding with things.
45    // We want to prevent this from influencing the recorded velocity.
46    if (oldHVelocity == Vector3.zero) {
47       movement.velocity = new Vector3(0, movement.velocity.y, 0);
48    } else {
49       float projectedNewVelocity = Vector3.Dot(newHVelocity, oldHVelocity) / oldHVelocity.sqrMagnitude;
50       movement.velocity = oldHVelocity * Mathf.Clamp01(projectedNewVelocity) + movement.velocity.y * Vector3.up;
51    }
52
53    if (movement.velocity.y < velocity.y - 0.001) {
54       if (movement.velocity.y < 0) {
55          // Something is forcing the CharacterController down faster than it should.
56          // Ignore this
57          movement.velocity.y = velocity.y;
58       } else {
59          // The upwards movement of the CharacterController has been blocked.
60          // This is treated like a ceiling collision - stop further jumping here.
61          jumping.holdingJumpButton = false;
62       }
63    }
64
65    // We were grounded but just lost grounding
66    if (grounded && !IsGroundedTest()) {
67       grounded = false;
68
69       // We pushed the character down to ensure it would stay on the ground if there was any.
70       // But there wasn't so now we cancel the downwards offset to make the fall smoother.
71       tr.position += pushDownOffset * Vector3.up;
72    }
73    // We were not grounded but just landed on something
74    else if (!grounded && IsGroundedTest()) {
75       grounded = true;
76    }
77 }
```

Listing 7-10 CharacterMotor Main Method Details 2

如果该类被标记为非活动的，则该方法被转义而不做任何工作，第 2–4 行。在第 2 行，我们将运动场的速度实例 `CharacterMotorMovement` 复制到局部变量 `velocity`。运动向量可以通过任意数量的 `MonoBehaviour` 进行调整。同样，它在方法开始时被复制到一个局部变量中。在这种情况下，可以认为速度向量是由玩家输入决定的。在第 10 行，我们通过 `ApplyInputVelocityChange` 方法传递了 `velocity` 向量。此方法调整向量的分量值，以说明方向、滑动、跳跃和地面坡度。

随后，通过 `ApplyGravityAndJumping` 方法进一步调整 `velocity` 向量。虽然游戏不使用这种方法，但如果启用，它会对 `velocity` 向量应用跳跃、重力和陡坡探测。请记住，我们从玩家想要的输入开始改变这个向量，然后根据地形、滑动、跳跃和重力进行调整。最终，这个向量将被应用于悬停赛车，以在游戏运行时调整其位置。

回想一下，我们没有使用这个类的跳跃能力，而是选择使用基于碰撞检测的跳跃。接下来，在第 16 行设置`lastPosition`变量。在第 19 行，通过乘以`Time.deltaTime`的值，速度被转换为独立于帧速率的值。当您将速度向量乘以`Time.deltaTime`的值时，您实际上是将向量分量的值更改为每秒的速率。向下倾斜的地形在第 23-26 行通过将悬停车手推向地面来处理。

在第 30 行，我们将`groundNormal`类字段重置为零向量，为处理新的碰撞信息做准备。通过应用独立于帧的运动向量，悬停赛车在线 33 上移动。碰撞结果存储在运动对象的`collisionFlags`字段中。随后，`lastHitPoint`和`lastGroundNormal`字段用当前的一组值更新。

旧的和新的水平速度是在第 40-42 行计算的。旧的速度基于`velocity`字段的值。新的速度是基于悬停参赛者的当前位置与其先前位置(线 41)相比而计算的。注意，我们除以`Time.deltaTime`的值，将分量值从独立于帧速率扩展到全值。根据更新的`movement`速度矢量的 X 和 Z 分量值在第 42 行设置`newHVelocity`。

第 46–63 行的代码负责考虑由于物体碰撞导致的不必要的运动方向，包括天花板检测，这由类的 jump 实现使用，但不是由整个游戏使用。最后一段代码，第 65–76 行，用于检测地面状态的变化，包括失去地面、起飞、获得地面、着陆。接下来我们将看看剩下的主要方法。

```cs
void FixedUpdate() {
   if (useFixedUpdate) {
      UpdateFunction();
   }
}

void Update() {
   if (!useFixedUpdate) {
      UpdateFunction();
   }
}

void OnControllerColliderHit(ControllerColliderHit hit) {
   if (BaseScript.IsActive(scriptName) == false) {
      return;
   }

   if (hit.normal.y > 0 && hit.normal.y > groundNormal.y && hit.moveDirection.y < 0) {
      if ((hit.point - movement.lastHitPoint).sqrMagnitude > 0.001 || lastGroundNormal == Vector3.zero) {
         groundNormal = hit.normal;
      } else {
         groundNormal = lastGroundNormal;
      }

      movement.hitPoint = hit.point;
      movement.frameVelocity = Vector3.zero;
   }
}
```

`Listing 7-11 CharacterMotor Main Method Details 3`

这个集合中列出的前两个方法是 Unity 回调方法`FixedUpdate`和`Update`。根据`useFixedUpdate`字段的值，使用一种或另一种方法。我们要复习的最后一个方法是`OnControllerColliderHit`方法。该方法用于确定`groundNormal Vector3`字段的值。注意，移动对象的`hitPoint`和`frameVelocity`字段是在方法结束时设置的。

这门课中的许多计算都很复杂，难以想象，而且非常可怕。不要害怕！您可以通过添加调试和运行游戏来接近任何计算或字段值，以查看这些值如何对应于悬停赛车的实际运动。使用这些信息来确定如何使用该字段以及它包含什么类型的数据。接下来，我们将详细说明如何演示`CharacterMotor`类。

### 演示:角色马达

演示`CharacterMotor`类的最好方法是玩我们到目前为止看过的任何演示场景或实际游戏，场景“Main13”或“Main14”。当游戏在“游戏”面板中运行时，您可以查看“层级”面板并展开`StartingSet`条目。选择`HoverCar0`子条目。在“检查器”面板中找到“字符马达”条目并展开它。当汽车在赛道上行驶时，观察字段值的变化。

执行这个演示的一个非常好的方法是运行实际的游戏，让计算机模式运行，同时在“检查器”面板中仔细查看“角色运动”组件的值。试着看看当人工智能玩家在赛道上比赛时，某些值是如何变化的。我们要看的下一个类是`FPSInputController`类。

## 课程回顾:FPSInputController

`FPSInputController`类负责响应用户输入。基于输入，`CharacterMotor`中的某些值被设置，这又导致`CharacterController`移动角色。我们将使用以下复习步骤来涵盖本课程:

1. 类别字段
2. 相关的方法大纲/类头
3. 主要方法详细信息
4. 示范

我们要看的第一个复习部分是类字段。记住这个类的位置在下面的文件夹中:" \标准资产\角色控制器\资源\脚本"。

### 类字段:FPSInputController

`FPSInputController`类有许多字段，帮助它管理在控制`CharacterMotor`时要考虑的用户输入。

```cs
private CharacterMotor motor;
public bool aiOn = false;
public Vector3 directionVector = Vector3.zero;
public float directionLength = 0.0f;
public Vector3 inputMoveDirection = Vector3.zero;
public float touchSpeed = 0.0f;
public float touchSpeedDie = 0.065f;
```

`Listing 7-12 FPSInputController Class Fields 1`

正如我们之前看到的，`CharacterMotor`字段获取 FPS 输入控制器的运动向量，并在各种计算中使用它，最终以移动角色结束，在这种情况下，是一个悬停赛车模型。布尔标志`aiOn`负责与其他输入类一起打开和关闭 AI 控制。下一个字段`directionVector`，表示运动的方向。随后，`directionLength`字段表示运动矢量的大小。`inputMoveDirection`字段是一个表示输入移动方向的`Vector3`实例。最后两个条目用于管理使用触摸输入时的加速。用于加速汽车的`touchSpeed`字段和用于在触摸输入移除后减缓基于触摸的加速的`touchSpeedDie`字段。接下来，我们将看看这个类的相关方法大纲。

### 相关的方法大纲/类头:FPSInputController

这门课只有两个主要的方法让我们复习。

```cs
//Main Methods
void Awake();
void Update();
```

`Listing 7-13 FPSInputController Pertinent Method Outline/Class Headers 1`

该类的导入语句和声明如下。

```cs
using UnityEngine;

// Require a character controller to be attached to the same game object
[RequireComponent(typeof(CharacterMotor))]
[AddComponentMenu("Character/FPS Input Controller")]

public class FPSInputController : BaseScript {}
```

`Listing 7-14 FPSInputController Pertinent Method Outline/Class Headers 2`

注意，类声明使用了“`RequireComponent`”代码属性来要求将`CharacterMotor`组件附加到父游戏对象。还要注意，这个类扩展了`BaseScript`类，正如我们之前看到的，这个类又扩展了`MonoBehaviour`类。在下一节中，我们将看看这个类的主要方法。

### 主要方法详细信息:FPSInputController

本节包含我们将详细讨论的两种方法，如下所示。


```cs
void Awake() {
    motor = GetComponent<CharacterMotor>();
    base.PrepPlayerInfo(this.GetType().Name);
    if (BaseScript.IsActive(scriptName) == false) {
        Utilities.wrForce(scriptName + ": Is Deactivating...");
        return;
    } else {
        aiOn = p.aiOn;
    }
}

void Update() {
    if (BaseScript.IsActive(scriptName) == false) {
        return;
    }

    // Get the input vector from keyboard or analog stick
    directionVector = Vector3.zero;
    if (gameState.gamePaused == true) {
        return;
    } else if (gameState.gameRunning == false) {
        return;
    }

    if (aiOn == true && p != null) {
        if (p.pause == true) {
            return;
        }
        directionVector = p.UpdateAiFpsController();
    } else {
        if (Input.touchSupported == true && gameState.accelOn == true) {
            if (Input.touchSupported == true) {
                if (gameState.accelOn == true) {
                    touchSpeed = 1.0f;
                    directionVector = new Vector3(Input.GetAxis("Horizontal"), 0, touchSpeed);
                } else {
                    touchSpeed -= (touchSpeed * touchSpeedDie);
                    if (touchSpeed < 0.0) {
                        touchSpeed = 0.0f;
                    }
                    directionVector = new Vector3(Input.GetAxis("Horizontal"), 0, touchSpeed);
                }
            }
        } else {
            if (Input.GetAxis("Turn") < 0.0f) {
                if (Input.GetAxis("Horizontal") < 0.0f) {
                    transform.Rotate(0, -1.75f, 0);
                } else {
                    transform.Rotate(0, -1.25f, 0);
                }
            }

            if (Input.GetAxis("Turn") > 0.0f) {
                if (Input.GetAxis("Horizontal") > 0.0f) {
                    transform.Rotate(0, 1.75f, 0);
                } else {
                    transform.Rotate(0, 1.25f, 0);
                }
            }

            if (Input.GetAxis("Vertical") > 0.0f) {
                touchSpeed = 1.0f;
                directionVector = new Vector3(Input.GetAxis("Horizontal"), 0, touchSpeed);
            } else if (Input.GetAxis("Vertical") < 0.0f) {
                touchSpeed = -0.65f;
                directionVector = new Vector3(Input.GetAxis("Horizontal"), 0, touchSpeed);
            } else {
                touchSpeed -= (touchSpeed * touchSpeedDie);
                if (touchSpeed < 0.0f) {
                    touchSpeed = 0.0f;
                }
                directionVector = new Vector3(Input.GetAxis("Horizontal"), 0, touchSpeed);
            }
        }
    }

    if (directionVector != Vector3.zero) {
        // Get the length of the direction vector and then normalize it
        // Dividing by the length is cheaper than normalizing when we already have the length anyway
        directionLength = directionVector.magnitude;
        directionVector = directionVector / directionLength;

        // Make sure the length is no bigger than 1
        directionLength = Mathf.Min(1.0f, directionLength);

        // Make the input vector more sensitive towards the extremes and less sensitive in the middle
        // This makes it easier to control slow speeds when using analog sticks
        directionLength = directionLength * directionLength;

        // Multiply the normalized direction vector by the modified length
        directionVector = directionVector * directionLength;
    }

    // Apply the direction to the CharacterMotor
    inputMoveDirection = transform.rotation * directionVector;
    motor.inputMoveDirection = inputMoveDirection;
}
```

我们要看的第一个方法是`Awake`类初始化方法。第 2 行设置了`motor`字段。接下来，在第 3 行，我们调用基类的准备方法的 player info 版本。它负责设置我们的标准字段、游戏和玩家状态数据，同时还注册操作的结果。在第 4 行，我们检查类的配置是否正确。如果没有，我们写一些日志并退出。如果是这样，我们用来自`PlayerState`实例的当前值更新`aiOn`字段，基类字段，`p`，第 8 行。


# Unity 输入处理回顾

## Update 方法回顾

我们要回顾的下一个方法是 Unity 引擎回调方法 `Update`。每个游戏帧调用一次这个方法。第 2-4 行现在应该非常熟悉了。代码是为了在类配置由于某种原因失败时对方法进行转义。在第 7–12 行，`directionVector` 被重置为零向量，如果游戏暂停或者没有运行，该方法被转义。AI 控制在第 14–19 行处理，调用第 18 行的 `UpdateAIFpsController` 方法，完成计算下一个运动向量的大部分工作。

接下来，让我们看看第 20–33 行的一小段代码。这个代码负责处理触摸输入。在这种情况下，加速度由触摸输入的存在来控制，并且方向通过处理触摸输入的水平变化来处理。请注意第 34–48 行的代码。这段代码负责将 hover racer 左转或右转。

从第 50-64 行，我们确定输入是向前还是向后移动悬停赛车。请注意，在触摸输入的相同过程中，我们不会让汽车倒车，第 28 行。然而，当使用键盘或控制器输入时，我们可以反过来，第 54 行。看一下第 56 行到第 62 行的代码。你能弄清楚这段代码是做什么的吗？当没有检测到触摸时，它会慢慢地将车速降低到零。第 66-85 行的剩余代码块清除了方向向量，对播放器的最终应用发生在第 84-85 行。这就使我们结束了这一审查步骤。

### 演示：FPSInputController

很像 `CharacterMotor` 类，`FPSInputController` 类没有专门的演示场景。相反，任何场景都可以。运行场景时，花点时间在 Unity 编辑器的“层次”面板中找到并展开“起始集”条目。选择子条目 `HoverCar0`，在“检查器”面板中找到“FPS 输入控制器”脚本组件条目并展开它。

现在回去玩游戏和/或演示场景，同时在检查器面板中观察职业属性的变化。这是一个很好的方法来了解实际的输入如何转化为类中的值和悬停赛车的运动。这节课的复习到此结束。接下来，我们将看看鼠标输入处理程序。

## 课堂回顾：MouseLookNew

`MouseLookNew` 类用于处理鼠标输入并将其转换为旋转数据，这样用户就可以用鼠标操纵悬停赛车。我们将使用以下步骤来复习本课程：

1. 枚举
2. 类别字段
3. 相关的方法大纲/类头
4. 主要方法详细信息
5. 示范

这堂课短而甜。我们很快就会完成审查。我们将从查看类的枚举开始。

### 枚举：MouseLookNew

`MouseLookNew` 类有一个枚举用于讨论。正在讨论的枚举如下。

```cs
public enum RotationAxes {
   MouseXAndY = 0,
   MouseX = 1,
   MouseY = 2
}
```

枚举用于描述输入驱动旋转的可用类型。我应该提到的是，仅仅因为它们被列在这里并不意味着游戏支持所有的选项。在任何情况下，`RotationAxes` 枚举都是根据鼠标输入描述某种旋转的便捷方式。接下来，我们将更详细地了解类字段如何模拟鼠标输入。

### 类字段：MouseLookNew

`MouseLookNew` 类主要有一些字段来帮助模拟一个灵敏度过滤的鼠标输入。让我们看看下面列出的类字段。

```cs
public RotationAxes axes = RotationAxes.MouseXAndY;
public float sensitivityX = 12.0f;
public float sensitivityY = 12.0f;
public float minimumX = -360.0f;
public float maximumX = 360.0f;
```

列出的第一个字段 `axes` 用于描述应该检索哪些轴数据。这是一个描述性字段。它不驱动功能性；它反映了当前的配置。随后，有两个字段 `minimumX` 和 `maximumX`，用于描述应用于 X 和 Y 轴输入的灵敏度。接下来的两个字段可用于约束 X 轴值。我将在这里列出剩余的字段。

```cs
public float minimumY = -60.0f;
public float maximumY = 60.0f;
public float mouseX = 0f;
public float mouseY = 0f;
public bool aiOn = false;
```

列出的前两个字段 `minimumY` 和 `maximumY` 可用于约束计算的 Y 轴值。接下来，`mouseX` 和 `mouseY` 字段用于保存 X 和 Y 轴的原始鼠标输入数据。`aiOn` 字段是一个布尔标志，用于切换鼠标的 AI 控制。最后，`rigidBodyTmp` 字段用于引用当前玩家的刚体组件。

### 相关的方法大纲/类头：MouseLookNew

这个类只有两个方法让我们担心，但是我们将完成相关的方法回顾部分来更彻底。

```cs
//Main Methods
void Start();
void Update();
```

该类的导入语句和声明如下。

```cs
using UnityEngine;

public class MouseLookNew : BaseScript {}
```

注意，这个类扩展了 `BaseScript` 类，这意味着它是一个 `MonoBehaviour`，具有一组标准的基本字段，用于插入游戏的游戏状态对象。在下一节中，我们将详细看看主要的方法。

### 主要方法细节：MouseLookNew

该类的主要方法在下一组中列出。我应该提到，如果设备支持触摸，触摸屏输入(如在屏幕上拖动一个手指)将被解释为鼠标操纵输入。让我们开始写代码吧！

```cs
void Start() {
   base.PrepPlayerInfo(this.GetType().Name);
   if (BaseScript.IsActive(scriptName) == false) {
      Utilities.wrForce(scriptName + ": Is Deactivating...");
      return;
   } else {
      aiOn = p.aiOn;
   }

   // Make the rigid body not change rotation
   rigidBodyTmp = GetComponent<Rigidbody>();
   if (rigidBodyTmp != null) {
      rigidBodyTmp.freezeRotation = true;
   }

   if (Input.touchSupported == true) {
      sensitivityX = 5.0f;
      sensitivityY = 5.0f;
   }
}

void Update() {
   if (BaseScript.IsActive(scriptName) == false) {
      return;
   }

   if (gameState.gamePaused == true) {
      return;
   } else if (gameState.gameRunning == false) {
      return;
   }

   if (aiOn == true && p != null) {
      if (p.pause == true) {
         return;
      }
      p.UpdateAiMouseLook();
   } else {
      if (gameState.newTouch == false) {
         mouseX = Input.GetAxis("Mouse X");
         transform.Rotate(0, mouseX * sensitivityX, 0);
      }
   }
}
```

这个方法有几个要点供我们讨论。在第 2–6 行，我们通过扩展需要游戏状态和玩家状态数据的`BaseScript`类，对`MonoBehaviour`进行了标准初始化，第 2 行。如果类的配置有任何问题，我们退出该方法。否则，我们切换类的`aiOn`字段以匹配玩家的状态对象，第 7 行。接下来，在第 11-14 行，我们冻结游戏对象的`Rigidbody`的旋转，如果它可用的话。一般来说，在这个游戏中，我们不会让玩家在 Y 轴以外的轴上旋转。最后，在第 16–19 行，如果当前设备支持触摸，我们将 X 轴和 Y 轴的灵敏度从 12.0f 降低到 5.0f。

### 演示:MouseLookNew

`MouseLookNew`类的最佳演示是玩游戏或运行任何演示，同时在“Inspector”面板中监控当前玩家的`MouseLookNew`组件。为此，启动游戏或演示场景，然后进入“层级”面板，找到名为`StartingSet`的条目。展开它并选择`HoverCar0`子条目。选择它，然后看看“检查”面板。

现在，找到“Mouse Look New”组件条目并展开它。回到游戏继续玩。请注意，当您在玩游戏时使用鼠标时，类的值会发生变化。请留意检查器中显示的是什么类型的值。这就是我们这节课复习的结论。接下来，我们将看看驻留在`GameState`类中的一些触摸输入代码来结束这一章。

## 课程回顾:游戏状态(仅触摸输入片段)

`GameState`类是游戏的主要控制类。因此，它提供了一个关于球员、HUD、菜单系统等数据交换的集中点。因为我们想要集中触摸输入数据，所以我们决定在`GameState`类的`Update`方法中包含触摸输入代码。让我们看看它是如何工作的。

```cs
if (Input.touchCount == 1) {
   touchScreen = true;

   if (Input.GetTouch(0).phase == TouchPhase.Began) {
      newTouch = true;
      accelOn = true;
   } else if (Input.GetTouch(0).phase == TouchPhase.Moved) {
      newTouch = false;
   } else if (Input.GetTouch(0).phase == TouchPhase.Stationary) {
      newTouch = false;
   } else if ((Input.GetTouch(0).phase == TouchPhase.Ended || Input.GetTouch(0).phase == TouchPhase.Canceled)) {
      newTouch = false;
      accelOn = false;
   }
} else {
   newTouch = false;
   accelOn = false;
}
```

第一行代码用于检测触摸屏上是否有一个手指。Hover Racers 的设计是通过一个手指来工作，当触摸屏幕时加速汽车，当没有触摸屏幕时减速。此外，当触摸屏幕时，向左或向右移动手指将使汽车向左或向右转向。在第 2 行上，`touchScreen`布尔域被设置为真，以指示激活的触摸屏。

在第 4-6 行，如果新的触摸已经开始，布尔字段`newTouch`和`accelOn`被设置为真。如果手指已经移动，第 7 行，新的触摸布尔被设置为假。这表明应该处理触摸转向输入。类似地，如果触摸没有移动，`newTouch`字段被设置为假。当触摸交互结束时，行 11，然后`newTouch`和`accelOn`字段被设置为假。第 16–17 行的最后一位代码用于在没有检测到输入时关闭触摸输入。

## 第二章结论

我们在这一章中已经讲了很多内容；具体来说，我们回顾了游戏输入处理背后的类。这些类接受触摸、鼠标、键盘和控制器输入，并使用它们来移动、转向和扫射悬停赛车。如果仔细观察，您会注意到所有的输入都是使用描述特定映射的字符串常量来查找的。例如，在`MouseLookNew`类中，我们使用“鼠标 X”作为鼠标 X 轴输入。关于游戏使用的输入映射的更多信息将在后面的文本中提供。我们在本章中讨论的输入处理程序类如下:

1.  字符电机:该类由`FPSInputController`驱动，驱动`CharacterContoller`组件。该级别主要用于在考虑地面坡度的情况下控制地面的基本运动。在我们的例子中，滑动也是计算的一部分，但是跳跃和重力是无效的。

2.  FPSInputController:这个类及其子类从不同的来源获取用户输入，并将其传递给`CharacterMotor`类，最终驱动`CharacterController`和 hover racer 模型。

3.  MouseLookNew:顾名思义，这个类使用鼠标输入来驾驶汽车。如果触摸屏输入在设备上处于活动状态，它还能够处理触摸屏输入来驾驶悬停赛车。

4.  GameState(触摸输入):`GameState`类由于其集中化，是存储需要共享的数据的好地方。因此，该类用于检测触摸输入，设置几个类字段来指示触摸输入是活动的。

这些类使用的一些数学和向量计算很复杂。如果您计划对其进行更改，请花时间添加日志记录和其他代码来监视和理解您正在更改的代码是如何工作的。请记住，当你在 Unity 编辑器中玩游戏的时候，你可以并且应该监控脚本组件。请注意，当游戏停止时，使用“检查器”面板所做的数值更改将会丢失。在微调输入控件类字段时，请记住这一点。在下一章，我们将看看游戏的菜单系统类。