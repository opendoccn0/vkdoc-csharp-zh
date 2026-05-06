# 排版后的内容

**第 23 行。** 这个`yield WaitForSeconds`语句的作用类似于`Sleep`函数。在`Listing 4-6`中，`yield WaitForSeconds`用于在协程恢复执行下一行之前，将协程的执行挂起 1 秒钟。由于该语句在`For`循环内部被调用，因此它在每次迭代中执行一次。

然而，`yield`还有另一个有趣且未被广泛记录的用法。你可能想知道如何修复`Listing 4-6`中的“异步问题”，使得第 13 行真正在`Counter`协程完全结束后才执行，而不是更早。为此，请考虑修订后的代码，如`Listing 4-7`所示。

*清单 4-7. 等待协程完成*

```
01 using UnityEngine;
02 using System.Collections;
04 public class PrintHelloWorld : MonoBehaviour
05 {
06     // Use this for initialization
07     IEnumerator Start ()
08     {
09         //Start Coroutine
10         yield return StartCoroutine(Counter());
12         //Has finished
13         Debug.Log ("Counter Finished");
15         yield break;
16     }
18     IEnumerator Counter()
19     {
20         for(int i=0; i<10; i++)
21         {
22             Debug.Log (i.ToString() + "Seconds have elapsed");
23             yield return new WaitForSeconds(1.0f);
24         }
25     }
26 }
```

简而言之，`yield`语句可以在一个协程（如`Start`）内部使用，以等待另一个协程（如`Counter`）的终止。使用这段代码，第 13 行将不会执行，直到`Counter`协程结束。在继续之前，我建议你多尝试一下协程。

它们非常强大，我们将在下一节中利用它们为增强道具创建无限的`PingPong`运动。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 4 章：增强道具与单例模式**

**125**

**注意** 有关协程的更多信息，请查阅 Unity 文档：
[`docs.unity3d.com/Documentation/Manual/Coroutines.html.`](http://docs.unity3d.com/Documentation/Manual/Coroutines.html)

## 使用协程和`deltaTime`实现增强道具的运动

`清单 4-8`提供了`PingPongDistance`的完整类。该类也包含在本章的配套文件中，位于`Chapter2/AssetsToImport`目录下。这里不再进行冗长的描述，让我们先看代码，然后我会给出注释。

*清单 4-8. PingPongDistance – 完整类*

```
01 using UnityEngine;
02 using System.Collections;
03 //--------------------------------------------------------------
04 public class PingPongDistance : MonoBehaviour
05 {
06     //Direction to move
07     public Vector3 MoveDir = Vector3.zero;
09     //Speed to move - units per second
10     public float Speed = 0.0f;
12     //Distance to travel in world units (before inverting direction and turning back)
13     public float TravelDistance = 0.0f;
15     //Cached Transform
16     private Transform ThisTransform = null;
18     //--------------------------------------------------------------
19     // Use this for initialization
20     IEnumerator Start ()
21     {
22         //Get cached transform
23         ThisTransform = transform;
25         //Loop forever
26         while(true)
27         {
28             //Invert direction
29             MoveDir = MoveDir * -1;
31             //Start movement
32             yield return StartCoroutine(Travel());
33         }
34     }
35     //--------------------------------------------------------------
36     //Travel full distance in direction, from current position
37     IEnumerator Travel()
38     {
39         //Distance travelled so far
40         float DistanceTravelled = 0;
42         //Move
43         while(DistanceTravelled < TravelDistance)
44         {
45             //Get new position based on speed and direction
46             Vector3 DistToTravel = MoveDir * Speed * Time.deltaTime;
47             
48             //Update position
49             ThisTransform.position += DistToTravel;
51             //Update distance travelled so far
52             DistanceTravelled += DistToTravel.magnitude;
54             //Wait until next update
55             yield return null;
56         }
57     }
58     //--------------------------------------------------------------
59 }
```

**第 16 行和第 20 行。** 这些对我们来说应该很熟悉。在第 16 行，我们声明了一个私有的`ThisTransform`对象来缓存`GameObject`的变换，以便在协程或`Update`函数中使用。在第 20 行，`Start`被声明为一个协程而不是普通函数，因为我们将在第 32 行等待`Travel`完成。`Travel`协程用于上下移动增强道具。

**第 07 行和第 29 行。** 第 07 行声明了一个公共的`Vector3 MoveDir`，它应该在对象检查器中为每个`GameObject`设置。这个向量表示对象应该移动的起始方向，移动指定的距离`TravelDistance`（在第 13 行声明）和指定的速度`Speed`（在第 10 行声明）。这个向量应该是*归一化*的形式。这里的归一化是指`MoveDir`预期使用 0 或 1 的值来表示方向。因此，如果一个对象应该在 Y 轴上向上移动，`MoveDir`向量将是`(0,1,0)`。在 X 轴上移动将是`(1,0,0)`，在 Z 轴上移动将是`(0,0,1)`。

**第 26–32 行。** 增强道具对象应该*在循环中无限地*上下移动。这就是高级功能实现的地方。如果`MoveDir`以`(0,1,0)`的值开始，那么它的值在第 29 行被反转为`(0,-1,0)`，然后调用`Travel`协程，以指定的速度和距离向下移动对象。到达目的地后，`Travel`协程完成，`MoveDir`再次被反转。因此，`(0,-1,0)`变成`(0,1,0)`，然后对象向上移动，依此类推。因此，通过重复反转，我们实现了`PingPong`效果。

**第 37–55 行。** `Travel`协程负责*将*增强道具对象*从*其当前世界空间位置，沿着`MoveDir`的方向，以指定的*速度*移动，直到移动的总距离超过`TravelDistance`。这尤其通过第 46 行实现，该行计算*当前帧*在`MoveDir`方向上移动的量。为了计算这个，使用了 Unity API 变量`Time.deltaTime`。下一节将进一步讨论`deltaTime`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 4 章：增强道具与单例模式**

**127**

## 探索`deltaTime`

每个游戏都直接或间接地依赖于时间的概念来完成其工作。如果对象*移动*、*动画*或*变化*，那么时间必然是相关的，因为每个变化都必须在指定的时刻以指定的速度发生。对于一个对象来说，要*变化*，它必须在更早的时间处于不同的状态；否则，就不能说变化*现在*发生了。因此，为了表示游戏中的任何变化，需要时间的概念和度量。然而，从历史上看，在游戏中测量时间一直存在问题。许多较老的游戏以帧为单位测量时间，但这导致了不同硬件之间的性能不一致，因为不同的计算机可以维持不同的帧率，并且在不同时间点也不同。结果是，即使两个用户在同一时间开始玩同一个游戏，也无法保证他们在不同计算机上获得相同的体验。因此，如今许多游戏以硬件无关的方式测量时间，即以秒为单位。而 Unity 通过`Time`类提供了许多这样的时间测量功能。

**注意** 有关`Time`类的更多信息，请参阅 Unity 文档：
[`docs.unity3d.com/Documentation/ScriptReference/Time.html`](http://docs.unity3d.com/Documentation/ScriptReference/Time.html)

`Time`类的一个重要成员变量是`deltaTime`，它在每一帧更新。在数学、科学以及视频游戏中，术语*delta*通常表示“变化量”或



“差异”。因此，`deltaTime` 指的是*时间差*或*时间变化量*。具体来说，变量 `deltaTime` 表示自上一帧以来经过了多少时间（以秒为单位）。正因如此，由于视频游戏通常每秒显示许多帧，这个值几乎总是介于 0 和 1 之间的小数值，例如 0.03、0.5 或 0.111 等等。值为 0.5 表示自上一帧以来经过了半秒，值为 1 表示一整秒，值为 2 表示两秒，以此类推。通常，像 1、2 和 3 这样较大的值表明你的游戏出现了卡顿和问题，因为硬件显然无法维持更高的帧率，而更高的帧率必然会导致更低的 `deltaTime` 值。

**注意** 有关 `deltaTime` 的更多信息，请参阅 Unity 文档：[`docs.unity3d.com/Documentation/ScriptReference/Time-deltaTime.html`](http://docs.unity3d.com/Documentation/ScriptReference/Time-deltaTime.html)。

`deltaTime` 在 Unity 中非常有用，因为它使我们能够实现帧率无关性。例如，考虑一个应该沿直线移动的 `GameObject`（比如一艘宇宙飞船）。假设我们想要随着时间的推移，在 X 轴上平移这艘宇宙飞船以产生运动。*不*使用 `deltaTime` 实现此行为的一种方法如清单 4-9 所示。

*清单 4-9. 不使用 deltaTime 移动对象*

```
01 void Update()
02 {
03     //每帧更新飞船在 x 轴上的位置
04     spaceship.position += new Vector3(5.0f,0,0);
05 }
```

这段代码每帧将玩家飞船的 X 位置增加五个单位。随着时间的推移，这将导致飞船移动。然而，问题在于飞船的*速度*完全*取决于* `Update` 被调用的频率。`Update` 被调用的频率越高，飞船移动得就越快。当然，我们事先知道 `Update` 在每一帧都会被调用，但帧率在不同的计算机上，甚至在同一台计算机的不同时间点都可能不同。因此，清单 4-9 中的代码将导致飞船在不同计算机上以不同速度移动，甚至在同一台计算机的不同时间点速度也不同。如果我们完全不关心飞船的速度，这对我们来说可能不是问题。但通常情况下，我们*确实*在意，因为我们希望在一定程度上控制和了解玩家在玩我们游戏时的体验。现在，我们可以使用 `deltaTime` 来解决这个问题。让我们看看如何解决。考虑以下清单 4-10 中的代码，它改进了清单 4-9。

*清单 4-10. 使用 deltaTime 移动对象*

```
01 using UnityEngine;
02 using System.Collections;
03 //--------------------------------------------------------------
04 public class Mover : MonoBehaviour
05 {
06     //移动速度 - 单位/秒（每秒 5 个单位）
07     public float Speed = 5.0f;
08 
09     //缓存的 Transform
10     private Transform ThisTransform = null;
11 
12     //--------------------------------------------------------------
13     //移动飞船
14     void Update()
15     {
16         //更新位置
17         ThisTransform.position += new Vector3(Speed * Time.deltaTime, 0, 0);
18     }
19     //--------------------------------------------------------------
20 }
```

在清单 4-10 中，飞船的速度以单位与秒的比率定义，即*世界单位每秒*。此外，我们知道 `deltaTime` 根据自上一帧以来经过的时间，将时间表示为一个分数。最后，我们知道计算物体移动的距离可以用这个公式表示：*距离 = 速度* × *时间*。因此，*速度* × *deltaTime* 的结果就是飞船应该移动的世界单位数量。这不仅允许你在游戏过程中以恒定速度移动飞船，还能在不同计算机之间以恒定速度移动。这里的教训是，*移动物体时请使用 deltaTime*！

## 完成道具上下浮动

我们现在已经看到了 `deltaTime` 的实际应用，用于创建一个飞船沿 X 轴以恒定速度随时间向前移动的示例。我们还在清单 4-7 中看到了如何将 `deltaTime` 应用于 `PingPongDistance` 类来为道具创建运动。这意味着我们现在可以进一步处理金币道具了。所以，回到 Unity 编辑器，只需将 `PingPongDistance` 脚本拖放到道具对象上，将其添加为一个组件。我已经在场景中放置了金币道具，并在对象检查器中为 `PingPongDistance` 的属性设置了值。如果你的关卡或道具对象与我的不同，你可能需要调整这些值（我使用的值见图 4-8）。

***图 4-8.** 为金币道具添加 PingPongDistance 组件，使其上下浮动。注意为道具移动方向指定的 MoveDir 向量为 (0, 1, 0)*

## 道具碰撞

到目前为止，创建的金币道具看起来不错。它通过 `Billboard` 类展示了公告板功能，并且借助 `PingPongDistance` 类，它还会轻微地上下浮动以突出其可收集性。但所有这些行为本质上都是装饰性功能，没有一个真正让道具变得可收集。要真正完善并完成道具对象，我们需要它在被玩家收集时从关卡中消失。而玩家收集道具的方式仅仅是*穿过它*。也就是说，通过与之碰撞。因此，要实现道具收集行为，我们需要使用物理碰撞器，来检测玩家控制器何时与道具的包围体相交。所以，在开始实现之前，请确保场景视口中启用了碰撞器可见性，这样我们在创建碰撞器时就能看到它们。为此，请单击场景工具栏中的 Gizmo 按钮，并启用 *BoxCollider* 复选框（如果尚未启用）（见图 4-9 了解操作方法）。

***图 4-9.** 在场景视口中启用 BoxCollider 可见性。如果禁用，将看不到任何碰撞器*

启用碰撞器可见性后，为场景中的道具对象添加一个新的 `BoxCollider` 组件。为此，请选中道具对象，然后从主应用程序菜单中选择 **Component** ➤ **Physics** ➤ **Box Collider**。添加后，使用对象检查器中的碰撞器 *Size* 属性来调整碰撞器的大小，使其包围道具并在边缘留出一些余量。注意也要给碰撞器一些深度，即使道具对象实际上是一个平面精灵。它需要深度才能使碰撞正常工作（见图 4-10）。



### **图 4-10.** 为金币强化道具添加物理碰撞器，以检测与玩家的碰撞

现在，该对象*几乎*已经配置好与玩家的碰撞检测。但还有一步。对于这个对象以及所有强化道具，我们希望 Unity 在玩家与强化道具发生碰撞时，在脚本中明确通知我们，以便我们做出适当的响应，例如从场景中移除强化道具对象并增加收集到的金币分数。目前，Unity 默认不会通知我们。但我们可以轻松配置碰撞器来实现这一点。只需在对象检查器的 `Collider` 组件中启用 *Is Trigger* 复选框即可。启用此选项后，每当发生碰撞时，Unity 都会向对象上的*所有*组件发送事件通知（一个函数调用）（参见图 4-11）。

### **图 4-11.** 启用“Is Trigger”，以便在发生碰撞时在脚本中接收碰撞通知

[www.it-ebooks.info](http://www.it-ebooks.info/)

**132**

**第 4 章：强化道具与单例模式**

**注意** 有关 Unity 碰撞器的更多信息，请访问 [`docs.unity3d.com/Documentation/ScriptReference/Collider.html`](http://docs.unity3d.com/Documentation/ScriptReference/Collider.html)。

## 处理碰撞事件：入门

通过将对象的 `Collider` 组件用作触发器体积，Unity 可以为每次独特的碰撞向对象上的所有组件发送事件调用，从而允许我们在事件发生时编写自定义响应代码。对于玩家与金币强化道具的碰撞，我们需要执行以下操作：首先，*增加玩家收集的金币总量*；其次，*播放收集音效*；第三，*从场景中移除强化道具*，以防止玩家重复收集。为了处理这种行为，我们将编写一个新类，我将其命名为 `Powerup_Dollar`。要实现这一点，请在项目中创建一个名为 `Powerup_Dollar.cs` 的 C# 脚本文件。请务必将此脚本作为组件添加到场景中的金币强化道具上。该类的一个良好起点可能如清单 4-11 所示。

### **清单 4-11.** `Powerup_Dollar.cs`：开始编写金币强化道具类

```
01 //-------------------------------------------------------------
02 using UnityEngine;
03 using System.Collections;
04 //--------------------------------------------------------------
05 public class Powerup_Dollar : MonoBehaviour
06 {
07     //给予玩家的金币数量
08     public float CashAmount = 100.0f;
10     //此对象的音频剪辑
11     public AudioClip Clip = null;
13     //用于播放音效的音频源
14     private AudioSource SFX = null;
15 //--------------------------------------------------------------
16 }
```

**第 07-14 行。** 金币强化道具声明了三个变量，其中一个是私有的。`CashAmount` 是一个浮点数，表示收集强化道具时应奖励给玩家的金币数量。这允许我们根据需要为每个强化道具指定不同的值。`Clip` 变量将指定收集强化道具时要播放的音频文件。在第 2 章中，音频资源已导入到项目中，对于此强化道具，我将使用音频文件 `powerup_collect.wav`。此文件包含在本书的配套文件中，但您可以使用任何您想要的音频文件。最后，`SFX` 变量引用了一个*音频源组件*，即用于播放 `Clip` 音频文件的组件。此组件的作用类似于媒体播放器。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 4 章：强化道具与单例模式**

**133**

## 碰撞与响应

让我们进一步推进 `Powerup_Dollar` 类来处理碰撞事件。对于带有触发器组件的 Unity 游戏对象，当 `RigidBody` 对象或另一个*碰撞器*（例如玩家角色）移动到触发器区域（或体积）内时，会触发该对象的 `OnTriggerEnter` 事件。触发器的范围由 `BoxCollider` 定义。还有一个配套的 `OnTriggerExit` 事件，当碰撞器*离开*触发器体积时调用。然而，在本书中，我们只需要处理 `OnTriggerEnter`。清单 4-12 显示了几乎完整的 `Powerup_Dollar` 类（可在章节配套文件的 `Chapter04/AssetsToImport/` 中找到）；其后是注释。

### **清单 4-12.** 推进 `Powerup_Dollar.cs` 的开发

```
01 //-------------------------------------------------------------
02 using UnityEngine;
03 using System.Collections;
04 //--------------------------------------------------------------
05 public class Powerup_Dollar : MonoBehaviour
06 {
07     //给予玩家的金币数量
08     public float CashAmount = 100.0f;
10     //此对象的音频剪辑
11     public AudioClip Clip = null;
13     //用于播放音效的音频源
14     private AudioSource SFX = null;
15 //--------------------------------------------------------------
16     void Start()
17     {
18         //在场景中查找音效对象
19         GameObject SoundsObject = GameObject.FindGameObjectWithTag("sounds");
20 
21         //如果没有音效对象，则退出
22         if(SoundsObject == null) return;
24         //获取用于播放音效的音频源组件
25         SFX = SoundsObject.GetComponent<AudioSource>();
26     }
27 //--------------------------------------------------------------
28     //与玩家碰撞时触发的事件
29     void OnTriggerEnter(Collider Other)
30     {
31         //碰撞对象是否为玩家？不能与敌人碰撞
32         if(!Other.CompareTag("player")) return;
34         //播放收集音效（如果音频源可用）
35         if(SFX){SFX.PlayOneShot(Clip, 1.0f);}
37         //从关卡中隐藏对象，使其无法被多次收集
38         gameObject.SetActive(false);
40         //获取 PlayerController 对象并更新金币
41         PlayerController PC = Other.gameObject.GetComponent<PlayerController>();
42 
43         //如果碰撞对象上附加了 PC，则更新金币
44         if(PC) PC.Cash += CashAmount;
45     }
46 //--------------------------------------------------------------
47 }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**134**

**第 4 章：强化道具与单例模式**

**注意** 有关 Unity 触发器事件的更多信息，请访问 [`docs.unity3d.com/Documentation/ScriptReference/MonoBehaviour.OnTriggerEnter.html`](http://docs.unity3d.com/Documentation/ScriptReference/MonoBehaviour.OnTriggerEnter.html) 和 [`docs.unity3d.com/Documentation/ScriptReference/MonoBehaviour.OnTriggerExit.html`](http://docs.unity3d.com/Documentation/ScriptReference/MonoBehaviour.OnTriggerExit.html)。

**第 16-25 行。** `Start` 事件演示了 Unity 中一个重要且有用的函数，即 `GameObject.FindGameObjectWithTag`。使用此函数，`Start` 的目的是*搜索*场景中的所有游戏对象，找到一个带有“sounds”*标签*的对象，然后检索对其 `AudioSource` 组件的引用（如果存在）。此组件将用于在收集此强化道具时播放与之关联的任何音效。此函数的成功取决于场景中确实存在一个带有“sounds”标签且具有 `AudioSource` 组件的对象。因此，如果没有这样的对象，请务必添加一个。不过，幸运的是，此强化道具的代码已经编写好，如果不存在这样的对象，强化道具在收集时将不会播放音效，而不会抛出错误或异常。

**注意** 我建议查看 Unity 在线文档中的 `FindGameObjectWithTag` 函数。它对于在运行时通过对象标签检索对象引用非常有用（请参见 [`docs.unity3d.com/Documentation/ScriptReference/GameObject.FindGameObjectsWithTag.html`](http://docs.unity3d.com/Documentation/ScriptReference/GameObject.FindGameObjectsWithTag.html)）。



