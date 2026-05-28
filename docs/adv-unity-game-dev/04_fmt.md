# 四、交互类

欢迎来到交互类这一章。在这一章中，我们将深入这个项目，并开始回顾支持悬停赛车修改器和交互的类。我有时将这些交互称为游戏机制，反之亦然，但这有点不准确。让我澄清一下。我们在这里讨论的交互是由`Unity`引擎驱动的。他们使用基于`MonoBehaviour`的类和碰撞盒来确定悬停赛车何时触发碰撞事件。

此时，玩家悬停赛车的状态被更改，以应用由碰撞触发的修改器。从`Unity`引擎交互到游戏状态调整的转换是游戏机制的实际应用。因为这一切都是按顺序发生的，而且非常快，所以很容易忽略这种区别。打开`Hover Racers Unity`项目，找到“项目”面板。如果面板不可见，转到主菜单，选择“窗口”➤“面板”➤“项目”。一旦面板可见，展开文件夹，直到您可以在根目录中看到“标准资产”文件夹。在我们看任何代码之前，让我们先看一下我们要复习的类的列表。我们将在本章中回顾的类如下:

1.  反弹脚本
2.  loadscript
3.  航点检查
4.  `TrackHelpScript`

现在我们已经解决了所有这些问题，让我们直接进入一些代码。双击位于“资产”➤“标准资产”➤“mmg _ scripts”中名为`BounceScript`的脚本，在`Visual Studio`中打开它。

## 课堂回顾:反弹脚本

`BounceScript`类负责触发悬停赛车的反弹修改器。这种游戏机制出现在使用反弹屏障的赛道上。你可以知道你何时撞上了一个活动的反弹屏障，因为你的悬停赛车将向屏障的相反方向飞去。我们将使用前面提到的课程复习模板来复习课程。相关部分如下所示:

1.  类别字段
2.  相关的方法大纲/类头
3.  支持方法详细信息
4.  主要方法详细信息
5.  示范

没有相关的枚举可言，所以我们将跳过回顾部分。当我们回顾代码时，我希望你试着想象这个类和它的方法是如何被使用的。不要带着任何具体的观察走开，直到你把你的想法和这个班级的演示场景放在一起。

### 类字段:BounceScript

我将根据上下文列出大约 5 到 15 个类别的字段。有些字段是私有的，仅供类方法内部使用。我不会总是列出这些字段，也不会总是详细介绍它们。把它们看作是局部变量，但是在类级别注册。因为这个设计决策在代码中出现了很多次，所以我想稍微讨论一下。`Unity`使用`C#`作为主要的脚本语言。原来`C#`是一种托管内存语言。

这意味着`C#`程序运行垃圾收集器，监视对象引用计数，并从未引用的对象中清除任何未使用的内存。这是对一个相当复杂的过程的一句话描述，所以让我们忽略任何不准确的地方。这里的要点是，仅仅因为有一个垃圾收集器在运行，并不意味着我们应该给它任何工作。

一个被滥用的垃圾收集器最终会有很多工作要做。这反过来会对您的游戏性能产生负面影响，并可能影响帧速率和用户体验。为了尽可能地防止垃圾收集器运行，局部方法变量被移到私有类字段中。这避免了在方法调用时分配和释放内存的需要，因为使用中的对象仍然被该类引用。

我在更新调用和事件处理程序中使用这种有意义的方法。在我看来，任何有可能每秒运行几次的代码都应该调整为使用私有类字段，并减少垃圾收集。尽管如此，也不要滥用这种方法。如果一个方法可以很好地处理局部变量，就让它去吧。你可以随时回来重构代码。让我们看看如下列出的第一组类字段。

```cs
public float bounceDampener = 0.75f;
public float minBounceVelocityHor = 20.0f;
public float minBounceVelocityVer = 20.0f;
private bool useReflect = false;

Listing 4-1BounceScript Class Fields 1
```

`bounceDampener`字段用于减小`X`和`Z`轴上的初始速度。应用此修改器时，`Y`轴(垂直轴)保持为零。接下来的两个类字段，`minBounceVelocityHor`和`minBounceVelocityVer`，用于保持反弹修改器速度的最小强度。这确保了在较低的碰撞速度下反弹效果显著。如果有疑问，就用漫画式的、稍微夸张的物理学。它们在游戏中更有趣，如果需要的话，你可以随时把它调回来。

字段列表中的下一个是`useReflect`布尔标志。该字段控制用于确定汽车弹跳速度向量的计算。通常在游戏开发中，你会遇到这样的情况，你可以用更复杂但更精确的数学来描述游戏的物理特性。我的建议是首先使用一个简单的“模拟”方法，看看你是否能让事情正常运行。

我推荐这种方法的唯一原因是，通常情况下，简化的方法无法察觉高级数学。在这种情况下，您将受益于更高效的实现。我提出这个建议的第二个原因是，现实世界的物理学并不有趣。再次，想想卡通物理学。无论如何，让我们回到课堂实地审查。其余的类字段是私有的，由类方法内部使用。让我们来看看。

```cs
//***** Internal Variables: BounceObjOff *****
private Vector3 v3;
private float x;
private float y;
private float z;

//***** Internal Variables: OnTriggerEnter *****
private CharacterMotor cm = null;

Listing 4-2BounceScript Class Fields 2
```

如前所述，前面列出的字段由类方法`BounceOffObj`和`OnTriggerEnter`内部使用。`v3`字段用于表示最终的反弹速度矢量。后续字段`x`、`y`和`z`用于计算`v3`(`Vector3`字段)分量的速度。最终结果是一个三维向量，其`x`和`z`分量的值和`y`分量的值为零。这构成了弹跳效果，并应用于悬停赛车的运动。

我们要看的最后一个类字段由`OnTriggerEnter`方法使用。通常，在整个游戏代码中，我们需要从一条信息、一个游戏对象或一个碰撞事件连接回保存玩家和游戏状态信息的类。`CharacterMotor`字段`cm`是一个允许玩家的悬浮赛车移动的组件。这个类是`Unity 2.x`的`FPSWalker.js`脚本的继承者，也是`Unity 5.x`的`FirstPersonController.cs`脚本的前身。是的，曾经有一段时间，你可以同时使用`JavaScript`和`C#`在`Unity`中编码。实际上，这个游戏最初是作为`JavaScript`和`C#`混合项目实现的。接下来，我们将看看类的相关方法列表和类头。

### 相关的方法大纲/类头:BounceScript

`BounceScript`类的相关方法列表如下。

```cs
//Support Methods
public void OnTriggerEnter(Collider otherObj);

//Main Methods
public void BounceObjOff(GameObject go, Collider otherObj, PlayerState p, CharacterMotor cm);

void Start();

Listing 4-3BounceScript Pertinent Method Outline/Class Headers 1
```

类头显示了`import`语句和类声明，包括它扩展的任何基类或它实现的接口。

```cs
using UnityEngine;

public class BounceScript : BaseScript {}

Listing 4-4BounceScript Pertinent Method Outline/Class Headers 2
```

注意，`BounceScript`类是一个`MonoBehaviour`类，因为它扩展了基类`BaseScript`，后者又扩展了`Unity`引擎的`MonoBehaviour`类。我们将首先看一下类的支持方法。我将从第一个开始标记每个方法的行号。当我们回顾不同的类时，请随意跟随`Unity`编辑器和`Visual Studio`。

### 支持方法详细信息:BounceScript

`BounceScript`类有一个支持方法，我们接下来会看到。有时，我们会遇到一个拥有大量简单支持方法的类，比如`get`、`set`和`show`、`hide`方法。因为这些方法简单而直接，所以只需查看很少的代码。在这种情况下，我们需要检查一些代码。我们来看看下面这个方法。

# BounceScript 方法详解

### 支持方法详细信息

```cs
01 public void OnTriggerEnter(Collider otherObj) {
02    if (BaseScript.IsActive(scriptName) == false) {
03       return;
04    }
05
06    cm = null;
07    if (otherObj != null && otherObj.gameObject != null && otherObj.gameObject.CompareTag(Utilities.TAG_PLAYERS)) {
08       Utilities.LoadPlayerInfo(GetType().Name, out PlayerInfo pi, out int playerIndex, out p, otherObj.gameObject, gameState, false);
09       if (p != null) {
10          cm = p.cm;
11       }
12
13       if (p != null && cm != null && p.isBouncing == false) {
14          BounceObjOff(otherObj.gameObject, otherObj, p, cm);
15       }
16    }
17 }
```

这个方法是一个碰撞检测回调方法，作为 Unity 游戏引擎的游戏对象交互的一部分被触发。我在简化事情。碰撞检测涉及到更多的组件，但是我们将在课程回顾的演示部分更详细地介绍它们。这个方法获得一个碰撞器对象作为碰撞事件的一部分传递给它。在第 2–4 行，如果该类遇到了配置问题，并在`BaseScript`类的初始化结果`Dictionary`、`SCRIPT_ACTIVE_LIST`中注册了一个假值，则该类不做任何工作就被转义。

如果定义了`otherObj`参数，具有有效的`gameObject`字段，并标记为“玩家”`GameObject`，那么我们处理碰撞，第 7 行。在第 8 行，对实用方法`LoadPlayerInfo`的调用使用`GameObject`的`PlayerInfo`脚本组件来找出玩家的索引，然后使用该信息在游戏的中央状态类`GameState`中查找玩家的状态类`PlayerState`。结果是类字段`p`被设置，并可用于检查该玩家的角色运动`cm`是否被定义，第 9 行。

如果定义了必要的字段，并且玩家的悬停赛车还没有弹跳，那么我们通过调用`BounceOffObj`方法来应用弹跳修改器，第 13–14 行。这就结束了我们对类的支持方法的回顾。接下来我们将看看这个类的主要方法。

## 主要方法详细信息

我们复习的方法主要有两种。首先是`Start`法。该方法是 Unity 引擎组件架构的一部分。简而言之，游戏中的每个组件都有一个`Start`和一个`Update`回调方法。在组件生命周期的开始，调用一次`Start`方法。特别是，这种方法被认为是准备和配置的要点。让我们开始写代码吧！

```cs
01 void Start() {
02    base.Prep(this.GetType().Name);
03    if (BaseScript.IsActive(scriptName) == false) {
04       Utilities.wrForce(scriptName + ": Is Deactivating...");
05       return;
06    }
07
08    audioS = GetComponent<AudioSource>();
09    if (audioS == null) {
10       Utilities.wrForce(scriptName + ": audioS is null!");
11    }
12 }
```

`Start`方法负责初始化类，同样，如果不满足初始化要求并且类被标记为不活动，它也能够停用类。通过调用第 2 行的`Prep`方法进行初始化。注意，该方法的第一个参数是这个类的名称。该字符串用于注册初始化的结果，并将类标记为活动或非活动。第 3 行，我们测试初始化结果是否成功。

我选择添加 disable-class 特性来防止类抛出大量异常。如果这个类碰巧用在了一个`Update`方法中，那么可能会记录大量的异常。这种情况会堵塞“控制台”面板，隐藏异常的最初原因。最后，在第 8–11 行，我们加载了一个`AudioSource`组件，如果可用的话，在应用反弹修改器时用作声音效果。我们要看的下一个主要方法是`BounceOffObj`方法。让我们开始写代码吧！

```cs
01 public void BounceObjOff(GameObject go, Collider otherObj, PlayerState p, CharacterMotor cm) {
02    if (BaseScript.IsActive(scriptName) == false) {
03       return;
04    }
05
06    v3 = Vector3.zero;
07    x = 0;
08    y = 0;
09    z = 0;
10    p.isBouncing = true;
11
12    x = cm.movement.velocity.x;
13    if (useReflect == true) {
14       x = x * bounceDampener;
15    } else {
16       x = x * -1 * bounceDampener;
17    }
18
19    if (x < 0) {
20       if (x > -minBounceVelocityHor) {
21          x = -minBounceVelocityHor;
22       }
23    } else if (x >= 0) {
24       if (x < minBounceVelocityHor) {
25          x = minBounceVelocityHor;
26       }
27    }
28
29    z = cm.movement.velocity.z;
30    if (useReflect == true) {
31       z = z * bounceDampener;
32    } else {
33       z = z * -1 * bounceDampener;
34    }
35
36    if (z < 0) {
37       if (z > -minBounceVelocityHor) {
38          z = -minBounceVelocityHor;
39       }
40    } else if (z >= 0) {
41       if (z < minBounceVelocityHor) {
42          z = minBounceVelocityHor;
43       }
44    }
45
46    if (useReflect == true) {
47       v3 = Vector3.Reflect(v3, otherObj.ClosestPointOnBounds(go.transform.position).normalized);
48    } else {
49       v3 = new Vector3(x, y, z);
50    }
51
52    cm.movement.velocity = v3;
53    if (audioS != null) {
54       if (audioS.isPlaying == false) {
55          audioS.Play();
56       }
57    }
58    p.isBouncing = false;
59 }
```

类似于`OnTriggerEnter`方法，`BounceObjOff`方法受到在第 2-4 行执行的`IsActive`方法调用和检查的保护。第 6–10 行的小代码块用于初始化方法的局部变量，在本例中是私有类字段。该方法创建一个反弹向量，调整速度以使悬停赛车弹开。反弹向量的`x`分量在第 12–27 行计算。本地`x`组件用悬停赛车的`x`组件的速度初始化。

如果`useReflect`被启用，则执行不同的计算。首先，如果`useReflect`为假，则`x`分量被抑制和反射。这是违反直觉的；让我解释一下。如果`useReflect`为真，我们使用统一反映计算。如果没有，我们使用一个简单的模拟反射。第 19–27 行的代码块用于在`x`和`z`轴上强制最小反弹速度。您也可以将它们视为一个`Vector3`实例的`x`和`z`组件。

一个非常相似的过程用于设置第 29–44 行的速度矢量的`z`分量。因为我们在游戏中排除了垂直调整，这就是我们准备反弹速度向量所要做的。如果你看一下第 46–50 行，你会看到反弹速度向量的创建。在这段代码中，如果`useReflect`标志为真，则该类使用 Unity `reflect`方法；否则，使用非常简单的模拟反射，第 47 行。

在第 52 行可以找到一行微妙但重要的代码。这是悬停赛车游戏对象的角色马达调整其运动向量的地方。最后，在第 52-56 行，如果设置了音效`AudioSource`，则播放声音以指示弹跳，并且玩家状态标志`isBouncing`被设置为假，第 58 行。在该方法的第 10 行，该字段被设置为 true。使用该标志可以防止反弹修改器重叠。我们对`BounceScript`类的复习到此结束。接下来，我们将看到这个类是如何工作的。

## 演示:反弹脚本

有一个场景是专门设计来演示`BounceScript`的动作的。找到“项目”面板，并找到“场景”文件夹。找到并打开名为“DemoCollideBounce”的场景。在开始演示之前，我们先来说说这里是怎么回事。几秒钟后，你将能够启动场景并控制悬停赛车，就像在游戏的正常使用中一样。你可以使用第二章中列出的基本键盘和鼠标控制来控制悬停赛车。

在演示场景中，有三根彩色柱子被四个反弹屏障包围。每个组都以不同的方式配置。绿色柱子周围的栅栏是用来弹跳汽车的。这些屏障有一个勾选了“触发”复选框的碰撞箱。这表明碰撞物理将由脚本而不是默认的物理引擎来处理。碰到这个障碍将会运行我们刚刚复习过的类中的可操作代码。汽车会被弹开。

下一个要讨论的支柱是红色支柱。这个柱子周围也有屏障，但这些屏障的配置有点不同。这些障碍也有`BoxCollider`，但是它们没有选中“是触发器”框。为了表明脚本不再重要，障碍使脚本失效。碰撞这些障碍将导致默认的物理行为。汽车会直接撞上并停在栅栏前。试试看！

最后一组要讨论的障碍围绕着紫色柱子。这些障碍是错误配置的一个例子。在这种情况下，障碍有一个勾选了“是触发”框的`BoxCollider`,就像绿色柱子一样。这里的区别在于，这些障碍没有处理碰撞事件的活动脚本。你会注意到在这种情况下，汽车可以直接穿过护栏。

![img/520710_1_En_4_Fig1_HTML.png](img/520710_1_En_4_Fig1_HTML.png)

图 4-1

弹跳脚本演示场景从自上而下的角度显示弹跳演示场景的图像

前面显示的图像描述了用于本课程的演示场景。这就是我们对`BounceScript`课复习的总结。下一个要复习的课程是`RoadScript`。这个脚本的行为有点类似于`BounceScript`。

## 课堂回顾:道路脚本

`RoadScript`类负责检测玩家的悬停车是否主动在赛道上。在游戏中使用时，赛道的每一块都有一个附带的`RoadScript`组件。这确保玩家的悬停赛车在赛道上或赛道外的状态一直受到监控。本课程复习的相关部分如下所示:

1.  类别字段

2.  相关的方法大纲/类头

3.  支持方法详细信息

4.  主要方法详细信息

5.  示范

没有相关的枚举或静态类成员，所以我们将跳过这一部分。同样，当你阅读课程回顾时，试着想象正在使用的课程。试着保留最后的判断，直到你看了班上的示范。

### 类字段:RoadScript

`RoadScript`类有几个字段供我们回顾。其中一些字段是私有的，仅供某些类方法内部使用。对于私有的内部字段，我们就不赘述了。这种设计决策的原因是私有类字段由该类引用，只要该类在使用中，垃圾收集器就不会触及这些字段。

```cs
//***** Class Fields *****
private float delay = 5.0f;
private PlayerState sdp;

//***** Internal Variables: OnTrigger Methods *****
private PlayerState pEntr = null;
private PlayerState pStay = null;
private PlayerState pExit = null;

// Listing 4-8 RoadScript Class Fields 1
```

第一个类字段`delay`用于为玩家的悬停赛车添加 5 秒的延迟，使其脱离赛道设置为真。接下来的字段`sdp`是一个`PlayerState`对象，它引用了玩家汽车的当前状态。接下来的三个类字段由类的碰撞事件处理程序用来保存对与碰撞对象相关的播放器状态的引用(如果有的话)。

### 相关的方法大纲/类头:RoadScript

相关方法的列表如下。

```cs
//Main Methods
void Start();

//Support Methods
public void OnTriggerEnter(Collider otherObj);
public void OnTriggerStay(Collider otherObj);
public void OnTriggerExit(Collider otherObj);

public void SpeedUp(PlayerState p);
public void SlowDown(PlayerState p);
public void RunSlowDown();

// Listing 4-9 RoadScript Pertinent Method Outline/Class Headers 1
```

随后列出的这个类头显示了类声明和任何基类或由`RoadScript`类使用的接口。

```cs
using UnityEngine;

public class RoadScript : BaseScript {}

// Listing 4-10 RoadScript Pertinent Method Outline/Class Headers 2
```

让我们来看看这个类的支持方法。

### 支持方法详细信息:RoadScript

`RoadScript`类有一些支持方法供我们回顾。我们将从查看碰撞事件处理程序开始。让我们跳到一些代码中。

# RoadScript 技术文档

## Listing 4-11 RoadScript Support Method Details 1

```cs
01 public void OnTriggerEnter(Collider otherObj) {
02    if (BaseScript.IsActive(scriptName) == false) {
03       return;
04    }
05
06    if (otherObj != null) {
07       Utilities.LoadPlayerInfo(GetType().Name, out PlayerInfo pi, out int playerIndex, out pEntr, otherObj.gameObject, gameState, false);
08       if (pEntr != null) {
09          SpeedUp(pEntr);
10       }
11    }
12 }
13
14 public void OnTriggerStay(Collider otherObj) {
15    if (BaseScript.IsActive(scriptName) == false) {
16       return;
17    }
18
19    if (otherObj != null) {
20       Utilities.LoadPlayerInfo(scriptName, out PlayerInfo pi, out int playerIndex, out pStay, otherObj.gameObject, gameState, false);
21       if (pStay != null) {
22          SpeedUp(pStay);
23       }
24    }
25 }
26
27 public void OnTriggerExit(Collider otherObj) {
28    if (BaseScript.IsActive(scriptName) == false) {
29       return;
30    }
31
32    if (otherObj != null) {
33       Utilities.LoadPlayerInfo(GetType().Name, out PlayerInfo pi, out int playerIndex, out pExit, otherObj.gameObject, gameState, false);
34       if (pExit != null && pExit.isJumping == false && pExit.boostOn == false) {
35          sdp = pExit;
36          Invoke(nameof(RunSlowDown), delay);
37       }
38    }
39 }
```

因为前面列出的所有三种方法都遵循几乎相同的模式，所以我在这里只详细回顾一下`OnTriggerExit`方法。将这些知识应用到`OnTriggerEnter`和`OnTriggerStay`方法中。

首先，在第 2–4 行，我们有活动脚本检查。如果返回 false，那么该方法不做任何工作就返回。这是该类“故障安全锁定”的一部分。请注意，锁定会影响脚本的所有实例。同样，当类配置失败时，我们锁定类的功能。这可以防止一连串错误堵塞控制台输出。请记住，这个特性总是可以在生产版本中被注释掉。

在第 6 行，如果定义了碰撞对象，我们用它来加载相关玩家的`PlayerState`类，如果有的话，在第 7 行调用`Utilities`类的`LoadPlayerInfo`方法。如果合适的标准匹配，在第 8 行，我们将本地字段`sdp`设置为我们刚刚碰撞的游戏对象的`PlayerState`，并调用`RunSlowDown`方法。因为`OnTriggerExit`方法在玩家的悬停赛车离开道路传感器时触发，所以我们调用减速方法来激活脱离赛道速度惩罚。

碰撞事件处理程序方法的 `stay` 和 `enter` 版本会将玩家的汽车加速到正常速度。`exit` collision 事件处理程序方法将使玩家的汽车减速到我们刚刚看到的偏离赛道的速度。注意，在第 10 行，通过用要运行的方法的名称和一个时间延迟调用类的`Invoke`方法，间接地调用了`RunSlowDown`方法。在这种情况下，玩家或 AI 对手在减速惩罚触发前有几秒钟的时间回到赛道。

## Listing 4-12 RoadScript Support Method Details 2

```cs
01 public void SlowDown(PlayerState p) {
02    if (p != null && p.offTrack == false && p.controller.isGrounded == true) {
03       p.offTrack = true;
04       p.SetSlow();
05    }
06 }
07
08 public void RunSlowDown() {
09    SlowDown(sdp);
10 }
11
12 public void SpeedUp(PlayerState p) {
13    if (p != null && p.offTrack == true) {
14       p.offTrack = false;
15       p.SetNorm();
16    }
17 }
```

前面详述的一组支持方法中列出的第一种方法是`SlowDown`方法。该方法通过调用`PlayerState`类的`SetSlow`方法将玩家状态设置为脱离赛道，并降低悬停赛车的最大速度。列出的下一个方法`RunSlowDown`，用于从对`Invoke`方法的调用中执行`SlowDown`方法，正如我们前面看到的。

我们要看的最后一个方法是`SpeedUp`方法。这种方法实质上逆转了`SlowDown`方法的效果。在该方法的第 3-4 行，悬停赛车被标记为在赛道上，其速度被设置为悬停赛车在赛道上可以达到的正常速度。

我们要看的下一部分是主要的方法回顾。让我们看一看，好吗？

### 主要方法详细信息: RoadScript

`RoadScript`类只有一个主要方法让我们复习。无处不在的`Start`方法。

```cs
01 void Start() {
02    base.Prep(this.GetType().Name);
03    if (BaseScript.IsActive(scriptName) == false) {
04       Utilities.wrForce(scriptName + ": Is Deactivating...");
05       return;
06    }
07 }
```

这个方法应该看起来很熟悉。我们以前看到过类似的实现，我们肯定会再次看到它们。在该方法的第 2 行，我们看到对基类`BaseScript`的集中式类准备方法`Prep`的调用。这个方法调用加载所有需要的默认类字段，并引用游戏对象和脚本组件。如果准备调用失败，那么在`BaseScript`类的注册表中，这个名为的类被注册为一个假值。请注意，在第 4 行，有一个日志条目表明该类有问题。

这就结束了主要的方法评审。接下来，我们将演示该类的实际操作。

### 演示: RoadScript

有一个场景是专门设计来演示道路脚本的。找到“项目”面板，并找到“场景”文件夹。找到并打开名为“DemoCollideTrack”的场景。在我们开始演示之前，让我描述一下场景是如何工作的。在这个场景中是一段 30 米长的轨道，有一个`RoadScript`脚本组件和一个碰撞器，具有正确的触发标志设置。

您会注意到在运行演示的左下角有一些额外的文本。该文本指示悬停赛车的脱离赛道状态以及赛车脱离赛道的时间(毫秒)。请注意，当您偏离轨道时，偏离轨道标志不会立即触发。在标志翻转之前有几秒钟的延迟，所以请耐心等待。运行演示并检查东西。用户控制需要几秒钟才能激活。这个游戏实际上在运行一个看不见的倒计时，就像在真实游戏中一样。接下来，我们将看看`WaypointCheck`脚本。

![img/520710_1_En_4_Fig2_HTML.png](img/520710_1_En_4_Fig2_HTML.png)

图 4-2 RoadScript 演示场景以第三人称视角展示赛道上/赛道外演示场景的图像

## 课堂复习: 中途检查

`WaypointCheck`脚本负责检测赛道上赛车的方向和大致位置。我想花点时间对游戏的航路点系统做一个深入的了解。游戏中的 AI 对手使用航路点系统在赛道上导航。让我们来看看这个模型的示意图。

![img/520710_1_En_4_Fig3_HTML.png](img/520710_1_En_4_Fig3_HTML.png)

图 4-3 赛道航路点模型图描述使用航路点定义赛道的图表

这些路点为游戏的人工智能玩家提供了一个脚手架。它还提供了一种快速确定悬停赛车在赛道上的大致位置的方法。它可以用来指示汽车的方向，并随后检测汽车是否在错误的方向上行驶。让我们来看看人工智能的对手是如何确定前进方向的。下图显示了简化模型中当前实现的逻辑。

![img/520710_1_En_4_Fig4_HTML.png](img/520710_1_En_4_Fig4_HTML.png)

图 4-4 人工智能路点逻辑模型图描述使用路点定义人工智能玩家方向的图

在此图中，悬停赛车使用指向下两个航路点中心的已知矢量。取这些向量的平均值，`G`，并用于引导汽车。这些路点也有可以让人工智能汽车减速的指示器。这有助于在转弯、转弯和跳跃时控制车辆。这涵盖了所有的先决条件的材料。让我们开始课堂复习。我们将涉及的相关部分如下所示：

1. 类别字段
2. 相关的方法大纲/类头
3. 支持方法详细信息
4. 主要方法详细信息
5. 示范

现在，让我们从第一部分开始复习。

## 类字段:航路点检查

我们要查看的第一组类字段是公开的，可以通过 Unity 编辑器的“Inspector”面板查看。

```cs
public int waypointRoute = 0;
public int waypointIndex = 0;
public float waypointStartY = 4;
public float waypointSlowDown = 1.0f;
public bool isSlowDown = false;
public float slowDownDuration = 100.0f;

Listing 4-14WaypointCheck Class Field 1
```

前面列出的第一个类字段是`waypointRoute`字段。这个字段实际上在游戏中并没有使用，所有的东西都默认为路线 0，但是如果你想进一步实现路点路线，我们还是会回顾一下。下面列出的类字段是`waypointIndex`字段。该字段应在 Unity 编辑器的等级构建过程中设置。重要的是用递增的索引对航路点进行适当的编号。但是，您可以等到航路点放置过程结束时再这样做。

`waypointStartY`域用于给航迹航路点分配一个 Y 值。当玩家的悬停赛车脱离赛道、倒退太久或落入水中后，将该赛车放回赛道时使用。它可以用来确保悬停赛车在更换时处于正确的高度。`waypointsSlowDown`字段设置一个值，指示应用于 AI 玩家的减速量。布尔型`isSlowDown`是一个标志字段，表明减速动作是活跃的，应该适用于人工智能控制的悬停赛车。该组中列出的最后一个字段是`slowDownDuration`字段。该字段控制减速应用于汽车的时间长度。在下一个复习部分，我们将看看这个类的相关方法。

## 相关的方法大纲/类头:WaypointCheck

下面列出了`WaypointCheck`类的相关方法。

```cs
//Main Methods
void Start();

//Support Methods
public void OnTriggerEnter(Collider otherObj);
public void ProcessWaypoint(Collider otherObj);

Listing 4-15WaypointCheck Pertinent Method Outline/Class Headers 1
```

随后列出的类头显示了类声明和任何基类或接口。

```cs
using UnityEngine;

public class WaypointCheck : BaseScript {}

Listing 4-16WaypointCheck Pertinent Method Outline/Class Headers 2
```

让我们先看看类的支持方法。

## 支持方法详细信息:航点检查

`WaypointCheck`类很少有支持方法让我们回顾。我们将看看触发器事件处理程序及其相关的支持方法。

# `OnTriggerEnter` 回调方法与 `ProcessWaypoint` 支持方法详解

```cs
01 public void OnTriggerEnter(Collider otherObj) {
02    if (BaseScript.IsActive(scriptName) == false) {
03       return;
04    }
05
06    if (otherObj != null) {
07       ProcessWaypoint(otherObj);
08    }
09 }

01 public void ProcessWaypoint(Collider otherObj) {
02    if (BaseScript.IsActive(scriptName) == false) {
03       return;
04    }
05
06    if (otherObj != null && otherObj.gameObject.CompareTag(Utilities.TAG_PLAYERS)) {
07       Utilities.LoadPlayerInfo(GetType().Name, out PlayerInfo pi, out int playerIndex, out p, otherObj.gameObject, gameState, false);
08       if (p != null) {
09          if ((waypointIndex + 1) < p.aiWaypointIndex && ((waypointIndex + 1) - p.aiWaypointIndex) <= 3) {
10             p.wrongDirection = true;
11          } else {
12             p.wrongDirection = false;
13          }
14
15          if ((waypointIndex + 1) > p.aiWaypointIndex && ((waypointIndex + 1) - p.aiWaypointIndex) <= 5) {
16             if (p.aiWaypointLastIndex != p.aiWaypointIndex) {
17                p.aiWaypointPassCount++;
18             }
19
20             p.aiWaypointLastIndex = p.aiWaypointIndex;
21             p.StampWaypointTime();
22
23             if (p.IsValidWaypointIndex(waypointIndex + 1) == true) {
24                p.aiWaypointIndex = (waypointIndex + 1);
25             } else {
26                if (p == gameState.GetCurrentPlayer() && gameState.gameWon == false) {
27                   gameState.LogLapTime(p);
28                   p.lapComplete = true;
29                }
30
31                p.aiWaypointJumpCount = 0;
32                p.aiWaypointPassCount = 0;
33                p.aiWaypointIndex = 0;
34                if (p.currentLap + 1 <= p.totalLaps) {
35                   p.currentLap++;
36                }
37                p.ResetTime();
38             }
39
40             if (p.aiWaypointIndex == 1 && p.currentLap == gameState.totalLaps && playerIndex == gameState.currentIndex) {
41                //game over
42                if (gameState.IsStartMenuShowing() == false) {
43                   gameState.gameWon = true;
44                   gameState.SetPositions();
45                   gameState.ShowEndMenu();
46                }
47             }
48          } else {
49             p.skippedWaypoint = true;
50          }
51
52          if (p.aiOn == true) {
53             if (isSlowDown == true) {
54                p.aiSlowDownTime = 0f;
55                p.aiSlowDownDuration = slowDownDuration;
56                p.aiSlowDownOn = true;
57                p.aiSlowDown = waypointSlowDown;
58             }
59          }
60       }
61    }
62 }
```

正如我们之前所见，调用 `OnTriggerEnter` 回调方法是为了响应 `WaypointCheck` 组件的盒子碰撞器和悬停赛车之间的碰撞。正如我们之前看到的，如果类没有正确配置，第 2–4 行的代码会阻止事件处理方法做任何工作。在第 6–8 行，如果给定的碰撞对象不为空，则调用 `ProcessWaypoint` 方法，第 7 行。

`ProcessWaypoint` 方法在第 2–4 行具有相同的逸出故障保护。如果定义了碰撞对象，并且它有玩家标签，第 6 行，那么我们继续加载与该玩家相关的 `PlayerState` 数据，第 7 行。如果在第 8 行找到了玩家的状态对象，那么在处理路点的过程中，我们需要检查一些东西。我们需要检查的第一件事是汽车是否在倒车。该检查在第 9–13 行处理。航路点索引增加 1，以使检测更灵活，与汽车的最后一个航路点进行比较。

如果汽车的航路点在当前航路点之前，并且仅领先三个或更少，那么我们在第 10 行将悬停赛车标记为反向行驶。如果没有，我们将该字段的值设置为 false，第 12 行。在第 15 行，我们检查该航路点是否比悬停参赛者的当前航路点领先 5 或更少的值；然后我们继续处理它。执行快速检查以查看悬停赛车是否通过了一个航路点，确保赛车的前一个航路点不等于其当前航路点。如果是，悬停赛车的 `aiWaypointPassCount` 将递增。

接下来，在第 20 行，玩家的 `aiWaypointLastIndex` 被更新为汽车的前一个路点的值，在第 21 行，调用 `StampWaypointTime` 方法来更新路点时间戳。请注意，有时我可能会将悬停赛车称为玩家，因为赛车是玩家在游戏中的代表。代码片段，第 23–38 行，用于检测我们是否到达了赛道上的最后一个路点，并为下一圈重置一些值。在第 26-29 行，如果当前玩家正在与最后一个路点交互，而比赛还没有结束，那么我们记录一圈时间并标记该圈已经完成。

这个方法的下一个责任是检查游戏是否已经结束。这由第 40–47 行的代码片段处理。如果我们已经到达当前圈的最后一个路点，这是比赛的最后一圈，我们检查开始菜单是否显示在第 42 行。如果没有，意味着我们没有运行比赛的 AI 演示，那么我们标记游戏结束，刷新赛车的位置，然后显示结束菜单屏幕。

最后但同样重要的是，该方法负责通过将减速数据复制到第 53 到 58 行的 AI 玩家状态中来指导 AI 玩家。请注意，仅当该航路点的 `isSlowDown` 字段设置为真时，才会设置数据。这就结束了该类的支持方法。接下来，我们将看看这个类的主要方法。

## 主要方法详细信息:航路点检查

别担心，`WaypointCheck` 类只有一个主要方法让我们看一看。花点时间看看这里列出的类的开始方法。

```cs
void Start() {
   base.Prep(this.GetType().Name);
   if (BaseScript.IsActive(scriptName) == false) {
      Utilities.wrForce(scriptName + ": Is Deactivating...");
      return;
   }
}
```
*Listing 4-18: `WaypointCheck` Main Method Details*

这个`Start`方法提供了与我们之前看到的其他类的`Start`方法相同的类初始化。因此，我不会在这里赘述。在继续下一步之前，请务必通读该方法并理解其工作原理。你会在每个扩展了`BaseScript`类的游戏类中看到非常相似的代码。本章中我们将讨论的最后一个类是`TrackHelpScript`。就像我们到目前为止已经讨论过的类一样，`TrackHelpScript`类是一个独立的碰撞检测器。它提供了在音轨首次使用时触发帮助通知的交互。在我们开始课程复习之前，让我们先来看一下`WaypointCheck`课程的演示场景。

### 演示：航路点检查

`WaypointCheck`班有演示场景让我们去看看。在我们看它之前，让我们先讨论一下这个场景是做什么的。首先，像其他每个演示场景一样，在你实际控制悬停赛车之前会有一点延迟。别担心，这不是一个 bug，游戏代码已经调整为支持演示场景，但它仍然有一些游戏功能，如比赛开始时的倒计时。你不会看到倒计时数字，但在短短几秒钟内，你就能控制汽车。

如果你沿着与场景的路点相反的方向驾驶汽车，柱子会变红或保持红色。如果你沿同一方向比赛，增加路标指数，柱子会变成绿色或保持绿色。如果你点击“层级”面板中的每个航路点，并在“检查器”面板中查看其详细信息，你会注意到其中一个配置了减速信息。这不会影响你的车，因为减速信息只被人工智能玩家使用。

你可以在“项目”面板的“场景”文件夹中找到这个演示场景。寻找名为`DemoCollideWaypoint`的场景。打开它，玩一会儿。看看场景是如何设置的，并特别注意路点及其与玩家汽车的交互。这个类的演示场景截图如下。

![img/520710_1_En_4_Fig6_HTML.png](img/520710_1_En_4_Fig6_HTML.png)
*图 4-6：航路点检查演示场景 2A*

![img/520710_1_En_4_Fig5_HTML.png](img/520710_1_En_4_Fig5_HTML.png)
*图 4-5：航路点检查演示场景 1A*

### 课堂回顾：`TrackHelpScript`

`TrackHelpScript`类被设计用来在玩家第一次比赛时显示帮助信息。我想谈谈一个小小的实现警告。游戏的 HUD 支持三个这样的帮助信息。游戏的 HUD 屏幕上显示加速、减速和转弯帮助通知。然而，加速帮助通知不受`TrackHelpScript`控制。

三个支持的帮助消息中的第一个实际上显示为比赛开始代码的一部分。正如我之前提到的，`TrackHelpScript`类是一个独立的碰撞事件处理程序，与我们在本章中看到的其他类非常相似。我们将使用下面的课程回顾部分来介绍本课程。

1. 相关的方法大纲/类头
2. 支持方法详细信息
3. 主要方法详细信息
4. 示范

没有相关的静态类成员、枚举或类字段需要查看，所以我们将跳过这些部分。同样，当我们逐步浏览`TrackHelpScript`类的不同复习部分时，试着想象一下正在使用的类。我们要看的第一部分是课程的相关方法大纲。让我们来看看。

### 相关的方法大纲/类头：`TrackHelpScript`

`TrackHelpScript`类的相关方法如下。

```cs
//Main Methods
void Start();

//Support Methods
public void OnTriggerEnter(Collider otherObj);
public void ProcessTrackHelp(Collider otherObj);
```
*Listing 4-19: `TrackHelpScript` Pertinent Method Outline/Class Headers*

接下来，我将列出类头、导入语句和类声明。请特别注意所使用的任何基类。如果需要的话，花点时间复习一下这些课程。

```cs
using UnityEngine;

public class TrackHelpScript : BaseScript {}
```
*Listing 4-20: `TrackHelpScript` Pertinent Method Outline/Class Headers*

在下一节，我们将看看类的支持方法。

### 支持方法详细信息：`TrackHelpScript`

`TrackHelpScript`类的实现类似于其他独立碰撞交互脚本的实现。`OnTriggerEnter`事件回调处理一个冲突事件，并调用一个 worker 方法来处理必要的冲突响应。

```cs
public void OnTriggerEnter(Collider otherObj) {
   if (BaseScript.IsActive(scriptName) == false) {
      return;
   }

   if (otherObj != null) {
      if (gameState.trackHelpOn == true) {
         ProcessTrackHelp(otherObj);
      }
   }
}

public void ProcessTrackHelp(Collider otherObj) {
   if (BaseScript.IsActive(scriptName) == false) {
      return;
   }

   if (otherObj != null && otherObj.gameObject.CompareTag(Utilities.TAG_PLAYERS)) {
      Utilities.LoadPlayerInfo(GetType().Name, out PlayerInfo pi, out int playerIndex, out p, otherObj.gameObject, gameState, false);
      if (p != null) {
         if (p == gameState.GetCurrentPlayer() && p.aiOn == false) {
            if (gameObject.CompareTag("TrackHelpSlow")) {
               if (gameState.hudNewScript != null) {
                  gameState.hudNewScript.HideHelpAccel();
                  gameState.hudNewScript.HideHelpTurn();
                  gameState.hudNewScript.ShowHelpSlow();
               }
               gameState.trackHelpSlowOn = true;
               gameState.trackHelpSlowTime = 0f;
            } else if (gameObject.CompareTag("TrackHelpTurn")) {
               if (gameState.hudNewScript != null) {
                  gameState.hudNewScript.HideHelpAccel();
                  gameState.hudNewScript.ShowHelpTurn();
                  gameState.hudNewScript.HideHelpSlow();
               }
               gameState.trackHelpTurnOn = true;
               gameState.trackHelpTurnTime = 0f;
               gameState.trackHelpOn = false;
            }
         }
      }
   }
}
```
*Listing 4-21: `TrackHelpScript` Support Method Details*

我们先来看看`OnTriggerEnter`方法。在该方法的第 2–4 行中可以找到我们之前见过的相同的故障安全检查。如果碰撞物体被定义，第 6 行，在继续之前，我们在第 7 行检查跟踪帮助标志是否被设置为真。如果启用了跟踪帮助，那么在第 8 行调用`ProcessTrackHelp`方法。

继续讨论`ProcessTrackHelp`方法。第 2-4 行应该看起来很熟悉，所以我们将跳过它。该方法设置为忽略与未标记为“玩家”的对象的碰撞。这确保了事件只有在玩家的车与它相撞时才会触发，第 6 行。

在第 7 行，我们使用了一个非常重要的方法，`LoadPlayerInfo`，它将为玩家触发碰撞的悬停赛车找到并加载状态。你会看到这个方法在整个游戏代码中被大量使用，所以确保你理解它是如何被使用的。这个方法调用的关键特性之一是“`out p`”参数。这个特殊的方法参数用于更新`p`字段，而不使用方法的返回值。如果调用成功并且定义了`p`字段，则执行第 9 到 28 行的代码。

在第 9 行，我们检查碰撞的玩家是否是当前玩家，我们确保该玩家不是 AI 玩家。你能想出我们为什么这样做吗？一个原因是，如果碰撞的玩家不是当前活跃的玩家或者 AI 控制为真，我们不需要显示帮助通知。这是因为 HUD 只连接到当前的玩家，没有必要显示其他汽车的帮助通知，或者如果这些汽车是人工智能控制的。`TrackHelpScript`能够切换轨道帮助“慢”和“转”HUD 通知。

随后，在第 10 行，我们检查当前的 Unity `GameObject`，`gameObject`字段是否有标签“TrackHelpSlow”；然后我们准备显示减速帮助通知。我们需要隐藏任何当前的帮助通知，所以第 11–15 行的代码检查我们是否可以通过`GameState`类`gameState`访问游戏的 HUD。如果是这样，我们就隐藏任何其他的帮助通知，显示有效的通知，即第 14 行。第 16–17 行重置控制帮助通知显示的字段。这些字段负责在游戏的 HUD 上显示通知的时间。

第 18–27 行的类似代码用于控制轨道转向帮助信息。在继续下一步之前，看一下代码，确保你理解了它。这就是支持方法回顾部分的结论。在下一节中，我们将看看这个类的主要方法。

## 主方法详细信息:TrackHelpScript

`TrackHelpScript`类有一个主要的方法供我们回顾。我们以前见过这种方法。它用于初始化类和设置`gameState`字段。让我们来看看代码！

```cs
1 void Start() {
2    base.Prep(this.GetType().Name);
3    if (BaseScript.IsActive(scriptName) == false) {
4       Utilities.wrForce(scriptName + ": Is Deactivating...");
5       return;
6    }
7 }

Listing 4-22TrackHelpScript Main Method Details 1
```

正如我们之前讨论的，`Start`方法负责初始化类。它的主要职责是定位作为 GameState Unity `GameObject`组件的`GameState`脚本组件。您将在场景的层次中看到该对象。如果一切都成功了，那么这个类就通过名字注册为活动的。换句话说，当类初始化时，对`IsActive`方法的检查使用这里创建的结果。这就到了本复习部分的结尾。接下来，我们将看看`TrackHelpScript`的运行情况。

### 演示:TrackHelpScript

组件的演示场景可以在“项目”面板的“场景”文件夹中找到。找到名为“DemoCollideTrackHelp”的场景并打开它。让我花点时间来描述一下演示场景是如何工作的。场景开始几秒钟后，玩家就可以控制汽车了。一旦玩家控制了赛车，场景应该以赛道帮助加速通知标志开启开始。通知只会持续几秒钟。

当 track help acceleration 信息打开时，第一组柱子将显示为绿色。当信息关闭时，柱子会变成红色。如果你缓慢地向前行驶通过柱子，你将触发下一个轨道帮助通知，轨道帮助减速信息。为了表示第二个通知处于活动状态，中间的一组柱子会变绿几秒钟。检查后视镜，看看你后面的柱子变回来了。

将汽车移动到轨道末端会打开最后一个轨道帮助通知，即轨道帮助转向。请注意，因为演示场景没有连接 HUD，所以我们通过改变不同柱子组的颜色来表示何时显示通知。演示场景在游戏面板的左下角显示与赛道帮助消息相关的游戏状态。场景将只在帮助通知中循环一次。

如果你想重置场景，要么点击左下角的“重启”按钮，要么使用 Unity editor“游戏”面板控件启动和停止场景。下面的屏幕截图描述了这个类的演示场景。

![img/520710_1_En_4_Fig8_HTML.png](img/520710_1_En_4_Fig8_HTML.png)

图 4-8

跟踪帮助脚本演示场景 2 跟踪帮助脚本场景的俯视图

![img/520710_1_En_4_Fig7_HTML.png](img/520710_1_En_4_Fig7_HTML.png)

图 4-7

TrackHelpScript 演示场景 1 描述使用中的跟踪帮助演示场景的图像

这就引出了本章的结论。在进入下一个话题之前，让我们先来看一下本章已经介绍过的信息。

## 第二章结论

在这一章中，我们已经讨论了很多内容。让我们回顾一下我们在这里讨论过的不同课程。

1.  `BounceScript`: 一个独立的碰撞检测器，为与特定游戏对象碰撞的玩家汽车添加反弹修改器。最常见的支持反弹修改器的游戏对象是反弹屏障。该类的演示场景展示了激活和停用反弹碰撞脚本的不同方式。

2.  `RoadScript`: 这个类是一个独立的碰撞检测器，它跟踪玩家的汽车是在赛道上还是在赛道外。这个脚本附在游戏中的每一条赛道上。这个类的演示场景展示了一段切换当前玩家赛道标志的赛道。

3.  `WaypointCheck`: 这个类用于处理游戏机制的一些不同方面。航路点系统提供了人工智能控制的汽车可以用来导航赛道的脚手架。航路点系统还提供减速队列，可以在弯道和赛道上其他棘手的部分减慢人工智能控制的汽车。航路点系统还用于确定汽车是否行驶在错误的方向上，以及在哪里恢复脱离轨道的汽车。本课程的演示场景展示了一小段赛道，有三个测试点。

4.  `TrackHelpScript`: 这个类负责打开和关闭不同的赛道信息消息，以帮助用户学习如何快速控制 hover racer，以便他们能够胜任地玩游戏。这个类的演示场景显示了一系列的帮助信息，用彩色的柱子表示，当玩家在一小段赛道上行驶时，这些信息被打开和关闭。

至此，我们结束了对简单、独立交互的回顾。我们已经解决了游戏规约列表和模型图中的一些问题。在下一章中，我们将看一看集中的、高级的交互处理程序。这将为我们总结所有交互驱动的游戏机制。