# 强化道具与单例模式

首先要介绍的强化道具，从通用游戏机制来看或许是最重要的，即`Cash Power-Up`（金币强化道具）。`Cash Power-Up`之所以最重要，是因为没有它，玩家就无法通关。在`CMOD`的任何关卡中，玩家的目标都是探索环境，收集所有`Cash Power-Up`。当所有`Cash Power-Up`被收集完毕时，关卡即告完成。与`CMOD`中的所有强化道具一样，`Cash Power-Up`将基于精灵（sprite）实现。也就是说，它在关卡中的外观和形态将基于主图集纹理中的精灵，而非“真正的”3D 网格。如同第 2 章配置的环境部件那样，我们*可以*通过简单地将精灵实例拖放到场景中来制作强化道具——每个强化道具实例对应一个精灵，然后逐一为它们添加脚本组件进行定制。但更简单的方法是只创建*一个*强化道具实例，然后将其打包成`Prefab`（预制体），以便按需重复使用。这正是我们将采用的方法。因此，要开始创建`Cash Power-Up`，请在`Project`（项目）面板中打开游戏的主图集纹理，然后将纹理中的`Cash Power-Up`精灵拖放到场景层级中。这会在场景中实例化一个金币精灵——准备进行脚本编写。请注意图 4-2 中，我对精灵应用了一些缩放，以使其更好地适配关卡。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/index-120_1.jpg)

**第 4 章：强化道具与单例模式**

**115**

***图 4-2.** 使用图集纹理在场景中实例化金币精灵。已应用缩放以更好地适配场景*

**注意** 使用图集纹理中的精灵对象（例如`Cash Power-Up`精灵）需要使用 Unity 4.3 中新增的`Sprite Editor 2D`（精灵编辑器 2D）功能。该工具在第 2 章中已介绍过，用于创建精灵对象。你可以手动创建所需的精灵，但如果你正在跟随各章节学习，本章的配套文件包含一个现成的 Unity 项目（`Chapter4/Unity/Project_Start`），其中所有必要的精灵均已配置好可供使用。

## 强化道具与公告板（Billboards）

如果你将`Cash Power-Up`精灵添加到场景中，然后使用`First Person Controller`（第一人称控制器）在游戏中从多个可能的角度观察它，你会发现一个问题，如图 4-3 所示。具体来说，`Cash Power-Up`看起来像一块纸板剪裁物，完全扁平。事实上，你甚至可以绕到强化道具的侧面，从一个几乎完全看不到它的角度观察，因为它没有厚度或深度。这并非精灵本身的缺陷或错误，而是精灵 2D 特性的*结果*。精灵本应是 2D 的。对于拥有固定正交摄像机、始终聚焦于精灵一侧或某一面的 2D 游戏来说，这通常不是问题，但当你像在`CMOD`中那样将 2D 和 3D 混合在一起时，精灵的扁平性就会以这种方式变得棘手。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/index-121_1.jpg)

**116**

**第 4 章：强化道具与单例模式**

***图 4-3.** 精灵对象是 2D 的，没有厚度。因此，它们看起来像纸板剪裁物*

解决这个问题的一种方法是编写一个*公告板（Billboard）*。当你为精灵添加任何代码，强制它在关卡中移动时始终直接面向摄像机旋转时，你就创建了一个`Billboard`。

简而言之，`Billboard`指的是一个始终面向摄像机的精灵。它始终与摄像机同步旋转，使得摄像机*正面*看到精灵。这消除了因摄像机从其他透视角度观察精灵而产生的任何失真和扁平感——因为有了`Billboard`，摄像机只能从一个角度、也仅能从一个角度看到精灵。因此，在本节中，我们将编写一个`Billboard`类，并将其添加到`Cash Power-Up`（以及所有其他强化道具）中，以解决精灵扁平的问题。创建一个新的 C#脚本文件，并以一个空类开始，我将其命名为`Billboard`。然后将此类作为组件添加到场景中的精灵对象上（参见清单 4-1）。

*清单 4-1. `Billboard.cs`：`Billboard`类的开端*

```
using UnityEngine;
using System.Collections;

public class Billboard : MonoBehaviour
{

}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 4 章：强化道具与单例模式**

**117**

## 公告板与缓存变换（Cached Transforms）

`Billboard`功能的关键特性是它*旋转*精灵以面向摄像机。因此，任何`Billboard`类都必须访问`GameObject`的`Transform`组件，以便在每一帧使用`Transform`的任何成员或函数（如`Transform.rotation`、`Transform.Rotate`或`Transform.RotateAround`）来实现对象的永久旋转状态。对于游戏`GameObject`上的任何组件，可以通过引用其内部属性（称为`transform`，小写 t）轻松访问这些成员和函数。例如，你可以使用清单 4-2 中的代码访问对象的`Transform`并在世界空间中平移它。

*清单 4-2. 使用`transform`属性*

```
void Update()
{
    //将对象的*世界*位置设置为 10, 10, 10
    transform.position = new Vector3(10, 10, 10);
}
```

现在，尽管清单 4-2 中的代码*有效*且*实现了*其目的，但在性能和效率方面仍可改进，尽管改进幅度可能很小。该代码的主要问题在于，在`Update`期间，对`transform`进行了引用，而`transform`是一个*C#属性*，*并非*一个*成员变量*。这意味着每次调用`transform`都会间接调用一个函数（属性），该函数*返回*对`Transform`组件的引用。然而，`transform`并不像成员变量那样直接访问对象的`Transform`。请记住，C#属性已在上一章中深入介绍过。

由于`transform`是一个属性，我们可以进行一项小的优化，称为*缓存变换（Cached Transforms）*。考虑清单 4-3 中经过改进的`Billboard`类，它使用了缓存变换。

*清单 4-3. 使用缓存变换准备就绪的`Billboard`类*

```
01 using UnityEngine;
02 using System.Collections;
03 
04 public class Billboard : MonoBehaviour
05 {
06     private Transform ThisTransform = null;
07 
08     // 用于初始化
09     void Start ()
10     {
11         //缓存变换
12         ThisTransform = transform;
13     }
14 }
```

清单 4-3 展示了如何仅用两行代码创建一个缓存变换对象。本质上，通过使用`Start`事件（第 09 行），我们使用私有`Transform`成员`ThisTransform`存储了对对象`Transform`组件的直接本地引用。`ThisTransform`是一个成员变量而非属性，它使我们能够直接且即时地访问变换组件。因此，通过在`Update`函数中使用`ThisTransform`代替`transform`，我们可以减少每一帧额外且不必要的函数调用。这最初可能看起来是一个微不足道的优化，或许不值得追求，但随着时间的推移，在众多可能的变换调用中，这种改进的累积效果可能相当可观。因此，我建议尽可能使用缓存变换；它们实现起来快速且简单。我们将在创建`Billboard`时使用它们。

## 公告板与旋转



对于精灵（`Sprite`）要真正表现为公告板（`Billboard`），它需要持续（围绕 Y 轴）旋转以面向游戏摄像机，无论摄像机在场景中的哪个位置（见图 4-4）。我们无需担心 CMOD 中的 Z 轴和 X 轴旋转，因为玩家无法蹲下、跳跃或翻滚以从下方或上方观察精灵。使用缓存变换（`Cached Transforms`），我们只需几行代码即可实现此旋转。（清单 4-4 展示了完整的 `Billboard` 类。注释紧随其后，我建议您多读几遍代码示例——它使用了我们将探讨的许多不同概念。）

***图 4-4.** CMOD 精灵需要围绕 Y 轴旋转（偏航）* *清单 4-4. 完成公告板类*

```
01 using UnityEngine;
02 using System.Collections;
04 public class Billboard : MonoBehaviour
05 {
06     private Transform ThisTransform = null;
08     // Use this for initialization
09     void Start ()
10     {
11         //Cache transform
12         ThisTransform = transform;
13     }
15     void LateUpdate()
16     {
17         //Billboard sprite
18         Vector3 LookAtDir = new Vector3 (Camera.main.transform.position.x - ThisTransform.position.x, 0, Camera.main.transform.position.z - ThisTransform.position.z);
19         ThisTransform.rotation = Quaternion.LookRotation(-LookAtDir.normalized, Vector3.up);
20     }
21 }
```

**第 15 行。** 公告板旋转代码位于 `LateUpdate` 而非 `Update` 中。两个事件每帧都会被调用一次，那么区别何在？简而言之，`LateUpdate` *总是*在 `Update` *之后*被调用。这一点很重要，尤其是对于追踪其他对象移动的摄像机或对象。对于公告板，我们的精灵基于摄像机移动进行旋转。如果我们在 `Update` 中旋转，则公告板的 `Update` 有可能在摄像机的 `Update` *之前*被调用（*即，在该帧的摄像机被定位并实际放置于游戏环境之前*）。如果发生这种情况，我们的公告板旋转将失效，因为摄像机在该帧之后已经移动。然而，如果我们使用 `LateUpdate`，则在旋转公告板之前，摄像机的所有更新和移动功能都将已完成，从而允许我们使用最新的摄像机位置。

**注意** 有关 `LateUpdate` 的更多信息，请参阅在线 Unity 文档：[`docs.unity3d.com/430/Documentation/ScriptReference/MonoBehaviour.LateUpdate.html`](http://docs.unity3d.com/430/Documentation/ScriptReference/MonoBehaviour.LateUpdate.html)。

**第 18 行。** 这里我们使用向量减法，将能量道具位置（作为 `Vector3`）从摄像机位置（作为 `Vector3`）中减去，以生成一个结果向量，表示两者之间的差异。这个向量本质上描述了能量道具要面向摄像机所必须*看向*的*方向*。这行代码不会改变精灵的旋转。它只是计算精灵*应该*看向的方向。

**注意** 有关向量运算的更多信息，请参阅 Unity 文档：[`docs.unity3d.com/Documentation/Manual/UnderstandingVectorArithmetic.html`](http://docs.unity3d.com/Documentation/Manual/UnderstandingVectorArithmetic.html)。

**第 19 行。** 这里我们根据前一行计算的 `LookAtDir` 向量实际设置精灵的旋转。生成一个四元数（`Quaternion`）结构来描述精灵必须经过的旋转才能看向所需方向。*四元数*是描述*朝向*的专门数学结构。它们是一组数字，告诉你一个对象在 3D 空间中的朝向。如果你需要在 Unity 中旋转或转动一个对象，或者需要看向指定位置，那么你几乎总是需要在某种程度上使用四元数。

**注意** 四元数对许多人来说可能令人生畏，因为它们被大量数学术语所包围，并且依赖于许多超出本书范围的其他概念和想法。但不要因为这个原因而被它们吓倒。如果你不熟悉四元数，那么将它们视为一个工具来使用，而不是试图理解其内部工作原理，会很有帮助。少花时间*探究*它们内部，多花时间看看如何*使用*它们。然而，这并不意味着深入了解它们的背景和内部结构没有用或不值得。这仅仅意味着这些知识对于开始使用它们并非必需。有关四元数的更多信息，请访问：[`unity3d.com/learn/tutorials/modules/intermediate/scripting/quaternions`](http://unity3d.com/learn/tutorials/modules/intermediate/scripting/quaternions)。

继续操作，将 `Billboard` 组件脚本附加到场景中的 `Cash Power-Up` 精灵上。

当你这样做时，精灵现在将在游戏过程中随着摄像机移动而转向面向摄像机。事实上，使用这个简短的脚本，你可以将任何精灵变成公告板（见图 4-5）！

***图 4-5.** 公告板始终旋转以面向摄像机*

**公告板与浮动**

我们在 `Cash Power-Up` 上取得了良好进展，但它仍然需要“更多的东西”，而不仅仅是作为公告板的能力。要真正作为可收集对象在玩家面前“脱颖而出”，它需要移动。诚然，能量道具*技术上*已经在移动，因为它总是旋转以面向摄像机，但这种移动*实际上*是难以察觉的，因为它与摄像机完美同步。因此，为了创造可感知的移动，我们需要平移能量道具来移动它。具体来说，我们将添加一个浮动（`bobbing`）运动，使能量道具在一个循环中轻轻地上下移动（见图 4-6 查看计划中的运动）。

***图 4-6.** 为能量道具添加浮动运动，帮助其作为可收集对象脱颖而出* 在两个极端之间持续摇摆，例如反复上下移动，这种行为被称为乒乓运动（`PingPonging`）。要为对象移动创建乒乓运动，我们需要创建一个新的 C# 类和组件。我将这个类命名为 `PingPongDistance`，因为它将按指定距离来回上下移动能量道具。这个类的开发还将介绍 Unity 中两个非常重要的概念——即 *deltaTime* 和 *协程（coroutines）*。让我们开始编写这个类，如清单 4-5 所示。

*清单 4-5. PingPongDistance.cs：启动一个用于动画化能量道具移动的乒乓类*

```
01 using UnityEngine;
02 using System.Collections;
04 public class PingPongDistance : MonoBehaviour
05 {
06     private Transform ThisTransform = null;
08     // Use this for initialization
09     void Start ()
10     {
11         //Cache transform
12         ThisTransform = transform;
13     }
14 }
```

**协程**



在开始实现增强道具的弹跳运动之前，我们先绕道了解一下协程（coroutines）的世界，这对我们后续的工作会很有帮助。在 Unity 中，协程的行为类似于线程或异步函数（如果你熟悉这些概念的话）。简而言之，Unity 和 C# 中的典型函数是*同步*执行的。这意味着，当一个事件（如 `Start`）调用类中的某个函数时，该函数会按顺序从上到下逐行执行其行为，最后在末尾终止并返回一个值。当函数返回时，调用事件会从下一行继续执行。但协程的行为并非如此。它们表现得像是异步的（尽管实际上并非真正的异步）。当你调用一个协程时，它会开始执行，并且看起来像是与其他函数“同时”在“后台运行”。正如我们将看到的，这种能力带来了巨大的威力。请参考下面的清单 4-6，它使用了一个协程，其后附有注释。

*清单 4-6. 示例协程*

```csharp
01 using UnityEngine;
02 using System.Collections;
03 
04 public class PrintHelloWorld : MonoBehaviour
05 {
06     // Use this for initialization
07     IEnumerator Start ()
08     {
09         //Start Coroutine
10         StartCoroutine(Counter());
11 
12         //Has finished
13         Debug.Log ("Counter Finished");
14 
15         yield break;
16     }
17 
18     IEnumerator Counter()
19     {
20         for(int i=0; i<10; i++)
21         {
22             Debug.Log (i.ToString() + " Seconds have elapsed");
23             yield return new WaitForSeconds(1.0f);
24         }
25     }
26 }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

![](img/index-128_1.jpg)

**第 4 章：增强道具与单例模式**

**123**

在阅读以下注释之前，请在 Unity 中执行此代码并查看控制台窗口以观察结果。结果如图 4-7 所示。

***图 4-7.** 使用协程。请注意，字符串“Counter Finished”（位于 `Start` 函数中调用 `Counter` 函数之后的那一行）实际上在 `Counter` 函数完成之前就被打印出来了！*

- **第 07 行和第 18 行。** 这两行都声明了一个协程。请注意，许多 Unity 事件（如 `Start`）都可以声明为协程。它们不必总是返回 `void`。协程总是使用 `IEnumerator` 返回类型声明，并且其函数体内必须包含一个 `yield` 语句。从技术上讲，一个返回类型为 `IEnumerator` 且函数体内包含 `yield` 语句的函数就是一个协程。因此，在清单 4-6 中，`Start` 和 `Counter` 都是协程。
- **第 10 行。** 在这个类中，`Start` 协程由 Unity 自动调用，就像它调用普通的 `Start` 事件一样，但第 10 行是手动调用了一个协程。请注意，协程不能像普通函数那样被调用。相反，必须使用 `StartCoroutine` 函数来启动指定的协程。如果你实际测试并运行了这段代码，你会从控制台窗口的输出以及图 4-7 中看到，`Counter` 协程被执行了，但 `Start` *不会*等待它完成再继续执行第 13 行的下一行代码。第 13 行被执行，并且“Counter Finished”在 `Counter` 协程完全结束之前就被打印到了控制台。这展示了协程的异步行为。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**124**

**第 4 章：增强道具与单例模式**

- **第 15 行。** 在协程的世界里，`yield break` 相当于函数世界中的 `return null`。换句话说，`yield break` 会在该行终止协程，并且任何后续行（如果有的话）都不会被执行。还有另一种 `yield` 语句，即 `yield return null`。这会在当前帧终止协程的执行，但协程会在*下一帧*从*下一行*继续执行。我们很快就会在创建现金增强道具的上下浮动运动时看到这种 `yield` 形式的作用。



