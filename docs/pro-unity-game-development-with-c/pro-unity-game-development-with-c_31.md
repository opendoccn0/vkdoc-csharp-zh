# 排版后的内容

从历史和哲学角度来看，电子游戏对生与死的实现方式有许多值得探讨之处。在此，`CMOD` 采用了“传统”方法：`Player` 的生命值或健康值以 0–100 之间的整数量化表示；0 代表死亡，100 代表满血。同样，为了致敬那些可以攻击电话亭并从中获得恢复火鸡的复古横版卷轴游戏，`CMOD` 允许你拾取漂浮的、具有恢复效果的汉堡道具来补充生命值。这些美味的汉堡拥有治愈枪伤和拳击攻击的神奇能力。然而，当生命值降至 0 或以下时，`Player` 便会死亡；这通常是由敌人攻击造成的。在此，`CMOD` 再次采用了传统的死亡处理方式：死亡发生后，场景会重新开始，`Player` 会重生回关卡起点，从而实现*无限*复活。那么，我们现在就开始实现这些概念，首先从死亡机制入手。

当 `Player` 死亡时，我希望在重新开始关卡之前，通过一段摄像机动画来播放一个简短的死亡序列。具体来说，摄像机应该翻滚并倒在地上。这种简单的变换风格动画可以使用 Unity 动画编辑器录制，路径为 **Window** ➤ **Animation**。该编辑器通过关键帧工作（见图 [5-15）。我在其中为旋转和位置定义了两个关键帧，从而设定了摄像机倒地时的运动轨迹。

我将把这个动画应用到一个新创建的空游戏对象 `AnimatedCamera` 上，该对象被设置为 `First Person Controller` 摄像机的子对象（稍后我们会看到），目的是让平移和旋转与摄像机自身的变换*保持独立*。当动画从编辑器中保存时，它会自动作为动画剪辑资源添加到项目面板中。我将该资源命名为 `CameraDeath`。

***图 5-15.** 使用传统动画编辑器创建基本的摄像机倒地动画*

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/index-171_1.jpg)

**第 5 章：玩家控制器**

**167**

**注意** 更多关于 Unity 传统动画编辑器的信息，请访问 [`docs.unity3d.com/Documentation/Components/animeditor-UsingAnimationEditor.html`](https://docs.unity3d.com/Documentation/Components/animeditor-UsingAnimationEditor.html)。

请记住，本章的动画和完整项目都包含在章节配套文件中，位于 `Chapter05/Completed`。

动画资源本身仅定义了一个基于关键帧和变换的通用动画序列；这些可以应用于任何 `GameObject`。对于死亡序列，我将首先创建空对象（命名为 `AnimatedCamera`），并将其添加到 `First Person Controller` 中，作为 `Camera` 对象的父级。确保它们的所有位置和旋转变换都设置为 0（见图 [5-16）。然后，为这些对象添加 `Animator` 组件，该组件将通过 Mecanim 系统处理动画功能。可以通过主菜单选择 **Component** ➤ **Miscellaneous** ➤ **Animator** 来添加 `Animator` 组件。

***图 5-16.** 为摄像机父对象添加动画。这样做可能会断开与现有预制体的连接——但在本例中没问题*

添加的 `Animator` 组件初始为空，没有任何动画关联。我们现在就来解决这个问题。具体来说，我们将创建一个 `AnimationController` 资源，当生命值降至 0 以下时，它将驱动摄像机死亡动画。为此，请在项目面板中右键单击，从上下文菜单中选择 **Create** ➤ **Animation Controller**，创建一个新的 `AnimationController` 资源。使用 `Animator` 窗口（*不是* `Animation` 窗口）查看 `Animation Controller`（见图 [5-17）。



[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/index-172_1.jpg)

**168**

**第 5 章：玩家控制器**

***图 5-17.** 使用动画器窗口控制动画逻辑*

**注意** 就个人而言，我并不完全确信*动画器*这个术语适合这个编辑器。它并未完全描述其实际功能。具体来说，它是一个节点编辑器，也是一种可视化编程形式，用于将动画序列连接成逻辑排列，以控制在特定条件下的播放。我认为*动画动力学*或*动画节点*会是更具描述性的名称。

但无论如何，*动画器*是 Unity Technologies 目前分配给该编辑器的名称；在本书后续内容中，只要适用，我都会使用这个名称。

为了控制摄像机动画的逻辑，我添加了两个状态：一个*默认*状态（无关联动画剪辑），它会过渡到与`CameraDeath`动画剪辑关联的*死亡*动画状态。默认状态与死亡状态之间的过渡由`Death`触发器参数控制。这意味着当`Death`触发器设置为`true`时，摄像机死亡动画将播放（见图 5-18）。要使此触发器触发，必须使用脚本。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/index-173_1.jpg)

**第 5 章：玩家控制器**

**169**

***图 5-18.** 构建从默认状态到死亡状态的过渡* 实现死亡：使用 Mecanim 编写脚本

动画剪辑和动画控制器共同定义了动画关键帧和通用播放逻辑。但触发并在死亡时播放动画这一行为仍需通过代码实现。这可以通过修改`PlayerController.cs`脚本来完成（参见代码清单 5-5，其中包含对`PlayerController`的进一步优化及注释）。

*代码清单 5-5\. 为死亡动画优化 PlayerController*

```
01 //------------------------------------------------
02 using UnityEngine;
03 using System.Collections;
04 using System.Collections.Generic;
05 //------------------------------------------------
06 public class PlayerController : MonoBehaviour
07 {
08 //------------------------------------------------
09 //玩家通关所需收集的现金总额
10 public float CashTotal = 1400.0f;
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**170**

**第 5 章：玩家控制器**

```
12 //该玩家的现金数额
13 private float cash = 0.0f;
15 //Transform 引用
16 private Transform ThisTransform = null;
18 //死亡后重生时间（秒）
19 public float RespawnTime = 2.0f;
21 //获取子对象中的 Mecanim 动画器组件
22 private Animator AnimComp = null;
24 //------------------------------------------------
25 //对象创建时调用
26 void Start()
27 {
28 //获取第一人称胶囊体并设为不可见
29 MeshRenderer Capsule = GetComponentInChildren<MeshRenderer>(); 30 Capsule.enabled = false;
32 //获取动画器
33 AnimComp = GetComponentInChildren<Animator>();
35 //获取缓存的 Transform
36 ThisTransform = transform;
37 }
38 //------------------------------------------------
39 //用于设置和获取现金的访问器
40 public float Cash
41 {
42 //返回现金值
43 get{return cash;}
45 //设置现金并进行验证（如需）
46 set
47 {
48 //设置现金
49 cash = value;
51 //检查收集上限 - 达到上限时发送通知
52 if(cash >= CashTotal)
53 GameManager.Notifications.PostNotification(this, "CashCollected"); 54 }
55 }
56 //------------------------------------------------
57 //玩家死亡时调用的函数
58 public IEnumerator Die()
59 {
60 //禁用输入
61 GameManager.Instance.InputAllowed = false;
63 //触发死亡动画（如果可用）
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 5 章：玩家控制器**

**171**

```
64 if(AnimComp) AnimComp.SetTrigger("ShowDeath");
66 //等待重生时间
67 yield return new WaitForSeconds(RespawnTime);
69 //重新加载关卡
70 Application.LoadLevel(Application.loadedLevel);
71 }
```


72 //------------------------------------------------
73 }

**第 19 行和第 22 行**。`RespawnTime` 变量实际上是 `Die` 协程所使用的等待时间。它表示在重新开始关卡前需要等待的秒数，以便为死亡动画的播放留出足够时间。`AnimComp` 成员是对摄像机 `Animator` 组件的内部引用；用于在 `AnimatorController` 中控制和调用动画状态。对该组件的引用在类 `Start` 事件（第 33 行）中获取。

**第 58–72 行**。`Die` 协程当前未被类中的任何内容调用。它将在玩家生命值降至 0 或更低时被调用，以触发死亡动画。当协程被调用时，`ShowDeath` 触发器会在 `AnimationController` 中被设置——请注意 `ShowDeath` 名称与 `AnimationController` 中的触发器名称完全一致。当此触发器被设置时，摄像机死亡动画将播放。此外，还会调用 `Application.LoadLevel` API 函数来重新加载关卡（重生行为）。

**注意**：有关 `Application.LoadLevel` 的更多信息，请参阅 Unity 在线文档 [`docs.unity3d.com/Documentation/ScriptReference/Application.LoadLevel.html`](http://docs.unity3d.com/Documentation/ScriptReference/Application.LoadLevel.html)。该函数还有多种变体，包括 `LoadLevelAsync` 和 `LoadLevelAdditive`。

## 实现生命值

玩家需要生命值功能来追踪其在游戏中的生命线。该功能对于判断是否需要死亡和重生也至关重要。查看清单 5-6，了解 `PlayerController` 如何被完善以完整实现生命值和死亡机制。相关更改以粗体突出显示。随后，在后续章节中，我们将更深入地探讨代码，以更全面地理解其工作原理。完整的 `PlayerController.cs` 文件包含在本章的配套文件中。

*清单 5-6. PlayerController，生命与死亡*

```
001 //------------------------------------------------
002 using UnityEngine;
003 using System.Collections;
004 using System.Collections.Generic;
005 //------------------------------------------------
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**172**

**第 5 章：玩家控制器**

```
006 public class PlayerController : MonoBehaviour
007 {
008 //------------------------------------------------
009 //玩家通关所需收集的现金总额
010 public float CashTotal = 1400.0f;
012 //该玩家的现金数量
013 private float cash = 0.0f;
015 //对变换组件的引用
016 private Transform ThisTransform = null;
018 //死亡后的重生时间（秒）
019 public float RespawnTime = 2.0f;
021 //玩家生命值
022 public int health = 100;
024 //获取子对象中的 Mecanim 动画组件
025 private Animator AnimComp = null;
027 //私有伤害纹理
028 private Texture2D DamageTexture = null;
030 //屏幕坐标
031 private Rect ScreenRect;
033 //是否显示伤害纹理？
034 private bool ShowDamage = false;
036 //伤害纹理显示间隔（显示纹理的秒数）
037 private float DamageInterval = 0.2f;
038 //------------------------------------------------
039 //对象创建时调用
040 void Start()
041 {
042 //获取第一人称胶囊体并使其不可见
043 MeshRenderer Capsule = GetComponentInChildren<MeshRenderer>();
044 Capsule.enabled = false;
046 //获取动画组件
047 AnimComp = GetComponentInChildren<Animator>();
049 //创建伤害纹理
050 DamageTexture = new Texture2D(1,1);
051 DamageTexture.SetPixel(0,0,new Color(255,0,0,0.5f));
052 DamageTexture.Apply();
054 //获取缓存的变换组件
055 ThisTransform = transform;
056 }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 5 章：玩家控制器**

**173**

```
057 //------------------------------------------------
058 //用于设置和获取现金的访问器
059 public float Cash
060 {
061 //返回现金值
062 get{return cash;}
064 //设置现金并进行验证（如需）
065 set
066 {
067 //设置现金
068 cash = value;
```



```csharp
//检查金币上限 - 若达到上限则发送通知
if(cash >= CashTotal)
    GameManager.Notifications.PostNotification(this, "CashCollected");
}

//------------------------------------------------
//用于设置和获取生命值的访问器
public int Health
{
    //返回生命值
    get{return health;}

    //设置生命值，并在必要时进行验证
    set
    {
        health = value;

        //玩家死亡功能
        if(health <= 0) gameObject.SendMessage("Die",SendMessageOptions.DontRequireReceiver);
    }
}

//------------------------------------------------
//对玩家造成伤害的函数
public IEnumerator ApplyDamage(int Amount = 0)
{
    //减少生命值
    Health -= Amount;

    //发送伤害通知
    GameManager.Notifications.PostNotification(this, "PlayerDamaged");

    //显示伤害纹理
    ShowDamage = true;

    //等待间隔时间
    yield return new WaitForSeconds(DamageInterval);

    //隐藏伤害纹理
    ShowDamage = false;
}

//------------------------------------------------
//用于显示纹理的 OnGUI 函数
void OnGUI()
{
    if(ShowDamage){GUI.DrawTexture(ScreenRect,DamageTexture);}
}

//------------------------------------------------
//玩家死亡时调用的函数
public IEnumerator Die()
{
    //禁用输入
    GameManager.Instance.InputAllowed = false;

    //若存在则触发死亡动画
    if(AnimComp) AnimComp.SetTrigger("ShowDeath");

    //等待重生时间
    yield return new WaitForSeconds(RespawnTime);

    //重新加载关卡
    Application.LoadLevel(Application.loadedLevel);
}

//------------------------------------------------
void Update()
{
    //在 Update 中构建屏幕矩形（以防屏幕尺寸变化）
    ScreenRect.x = ScreenRect.y = 0;
    ScreenRect.width = Screen.width;
    ScreenRect.height = Screen.height;
}

//------------------------------------------------
}
```

## 生命值与伤害：程序化纹理

`代码清单 5-6`实现了`PlayerController`类的主体部分。该类包含一个生命值，定义为私有整型成员`health`（第 22 行）。对该值的访问通过公共`Health`属性进行控制，该属性在每次更新或更改时都会验证生命值。当生命值达到 0 或以下时，将执行玩家死亡功能，如第 87 行所示。但请注意，除了简单的`Health`属性外，`PlayerController`中还添加了其他函数和变量。其中特别重要的是`ApplyDamage`协程，它可以被调用来对玩家造成伤害。从这种意义上说，伤害似乎只是减少玩家生命值的问题，但通常我们还想做更多事情。当玩家受到伤害时，我们可能希望播放音效并让屏幕闪烁红色，以提供图形反馈，表明已受到伤害。这些效果并非必需，但它们向玩家强调发生了不好的事情。`ApplyDamage`协程通过将红色纹理淡入视野来实现这种效果。让我们进一步研究它具体是如何做到的（参见`代码清单 5-7`，该清单摘自`代码清单 5-6`）。

*代码清单 5-7. 创建纹理*

```csharp
//对象创建时调用
void Start()
{
    //获取第一人称胶囊体并使其不可见
    MeshRenderer Capsule = GetComponentInChildren<MeshRenderer>();
    Capsule.enabled = false;

    //获取动画控制器
    AnimComp = GetComponentInChildren<Animator>();

    //创建伤害纹理
    DamageTexture = new Texture2D(1,1);
    DamageTexture.SetPixel(0,0,new Color(255,0,0,0.5f));
    DamageTexture.Apply();

    //获取缓存的变换组件
    ThisTransform = transform;
}
```

`PlayerController`的`Start`事件已被修改，以便在代码中创建一个纹理，用作受到伤害时的红色伤害纹理。这个红色纹理本可以在图像编辑器中手动创建并作为纹理资源导入；但当需要纯色纹理（通常是红色、黑色和白色）时，通常从代码生成更为方便。这里创建了一个尺寸为 1×1 像素的纹理，并使用`Texture2D`的`SetPixel`方法用红色的 RGB 值填充该纹理。请注意，还调用了`Apply`方法来确认`SetPixel`操作。这段代码实际上并未在屏幕上显示纹理；纹理显示将在下一节介绍。有关`Texture2D`的更多信息，请参阅 Unity 文档：[`docs.unity3d.com/Documentation/ScriptReference/Texture2D.html`](http://docs.unity3d.com/Documentation/ScriptReference/Texture2D.html)。

**注意** 尽管红色纹理是以 1×1 像素生成的，但它不必以该尺寸在屏幕上显示；纹理可以被*拉伸*。这意味着一个 1×1 像素的红色纹理可以放大到屏幕尺寸，以红色填充整个屏幕。通常，由于重采样会导致质量损失，应避免放大纹理，但这是一个例外情况。质量损失不适用于填充单一颜色的纹理。

## GUI

上一节演示了如何程序化生成填充纹理。本节探讨如何使用原生 GUI 功能快速在屏幕上显示纹理。Unity GUI 类旨在屏幕空间中显示 GUI 元素。我们可以在这里使用它们，在屏幕上填充红色纹理。这发生在原生事件`OnGUI`中（参见`代码清单 5-8`，该清单摘自`代码清单 5-6`）。

*代码清单 5-8. 显示纹理*

```csharp
//------------------------------------------------
//用于显示纹理的 OnGUI 函数
void OnGUI()
{
    if(ShowDamage){GUI.DrawTexture(ScreenRect,DamageTexture);}
}

//[...]

//------------------------------------------------
void Update()
{
    //在 Update 中构建屏幕矩形（以防屏幕尺寸变化）
    ScreenRect.x = ScreenRect.y = 0;
    ScreenRect.width = Screen.width;
    ScreenRect.height = Screen.height;
}
//------------------------------------------------
```

这里，`Update`函数用于将矩形结构（`ScreenRect`）的大小调整为屏幕尺寸（以像素为单位）。该矩形在每一帧都会更新，而不是在应用程序启动时生成，因为在某些情况下，游戏过程中显示尺寸可能会发生变化。例如，用户可能更改屏幕分辨率或调整游戏窗口大小。`OnGUI`函数是纹理被绘制或闪烁到显示器上几秒钟（在受到伤害期间）的地方，通过调用`GUI.DrawTexture`实现。`OnGUI`函数由 Unity*每帧多次*隐式调用。这意味着`OnGUI`通常比`Update`调用得更频繁，使其成为计算开销最大的事件之一，也是性能问题的常见来源。简而言之，除了使用原生 GUI 类绘制图形元素外，你几乎*永远*不应该在`OnGUI`中做任何其他事情。甚至有些开发者建议完全不要使用`OnGUI`，即使是用于*GUI*。就我而言，虽然 GUI 类和`OnGUI`事件对于绘制有限的 GUI（例如显示闪烁的红色纹理）很有用，但我几乎从不将其用于 GUI，因为我发现它经常在移动设备上导致性能问题。

有时可以使用变通方法，但在本书后面，我们将看到一种替代 GUI 的方法。

不过，在这种情况下，可以有效地利用`OnGUI`来显示伤害动画。



**注意** 别光听我说这段代码能运行，请亲自测试一下。例如，临时编辑 `Update` 事件，让按键触发 `ApplyDamage` 事件，就能看到伤害功能的实际效果！

[www.it-ebooks.info](http://www.it-ebooks.info/)

