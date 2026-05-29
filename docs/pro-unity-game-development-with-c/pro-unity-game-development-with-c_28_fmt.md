# 排版后的内容

[FindGameObjectsWithTag.html](http://docs.unity3d.com/Documentation/ScriptReference/GameObject.FindGameObjectsWithTag.html)

**第 29–32 行。** 函数`OnTriggerEnter`继承自`Component`，当检测到碰撞时，Unity 会自动将其作为事件执行。这里是我们编写碰撞事件响应代码的地方。

函数参数`Other`是与我们碰撞的对象的引用，它是验证碰撞的重要参数。本游戏中的强化道具应该只能由玩家收集，而*不能*由游荡的敌人收集。

但由于玩家和敌人都有碰撞器，它们都能与强化道具碰撞并可能收集它——除非我们验证`Other`对象！这个验证发生在第 32 行，我们检查碰撞对象是否标记了`"player"`标签。如果不是，则忽略该事件。因此，要使碰撞功能正常工作，玩家对象必须标记为`"player"`标签。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 4 章：强化道具与单例模式

**135**

**第 38 行。** 这里使用`SetActive`函数将强化道具从场景中隐藏（或移除）。`SetActive`实际上不会从场景中删除或移除对象，因为任何停用的对象都可以随时重新激活。

对象可以通过`DestroyImmediate`函数永久删除。然而，出于性能考虑，我在这里避免使用它。相反，我建议养成缓存和批处理对象的习惯。也就是说，*一次性批量*创建对象（例如在场景启动时），然后在它们不应该出现在场景中时隐藏它们，而不是在游戏过程中根据需要创建和销毁对象。

**第 41–44 行。** 这些行从碰撞的玩家对象中获取`PlayerController`组件，以增加收集的现金。`PlayerController`类尚未创建——它将在下一章中创建。但这并不是关键问题，因为现在你可以注释掉这些行，直到我们开发出这个类。关键是要看到`OnTriggerEnter`函数将增加玩家收集的现金。

## 引入 GameManager

`Powerup_Dollar`类实现了`OnTriggerEnter`事件来响应玩家碰撞。这种程序结构和功能在现有范围内运行良好，但实际上还不够完善。

虽然`Powerup_Dollar`类像这样响应碰撞事件很有用，但可能还有其他类想要响应和处理强化道具收集。也许现在我们还不能清楚地想象这些类可能是什么以及它们如何精确工作，但现在就构建代码结构是个好主意，这样将来任何其他类至少都有潜力和机会直接响应强化道具收集事件（如果需要的话）。幸运的是，通过上一章创建的`NotificationsManager`类，我们已经有了解决这个问题的初步方案。这个类允许事件接收者（如`Powerup_Dollar`）向`NotificationsManager`发布事件通知，然后`NotificationsManager`通过函数调用将所有通知转发给所有注册的监听器对象。

然而，这里出现了一个重要问题。我们的 CMOD 项目中还没有任何有效的`NotificationsManager`实例附加到场景中的对象上。这意味着我们的项目没有有效的`NotificationsManager`实例来接收或广播事件，即使脚本文件存在于项目面板中。我故意推迟讨论`NotificationsManager`的实例化直到现在。这是因为`NotificationsManager`是一个管理性的、总括性的类，它不适用于任何*特定的对象实例*，而是适用于整个游戏中的所有对象。它需要在场景和游戏中的*所有*对象之间接收和发布事件通知。这种通用和总括的特性也可能被一系列其他管理类所共享。

其中一个特定的类就是`GameManager`。

`GameManager`是一个特殊的类，因为它是游戏中最高级别的类。如果我们想要重新开始或退出游戏，就需要`GameManager`。如果我们想要保存或加载游戏状态，就需要`GameManager`。如果我们想要一个`NotificationsManager`实例来处理整个游戏中的事件，那么它将是`GameManager`的成员实例。简而言之，任何我们需要的高级别、游戏范围的功能都应该在`GameManager`中实现。它实际上是我们游戏逻辑的“老板”。鉴于此，我们现在将开始实现`GameManager`，通过这样做，我们将能够使用`NotificationsManager`处理游戏范围的事件。那么，让我们开始创建一个新的 C#脚本文件`GameManager.cs`。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**136**

## 第 4 章：强化道具与单例模式

## GameManager 与单例模式

`GameManager`是一个通用的、管理性的、总括性的类，在几乎每个游戏中都具有特殊意义。它的唯一职责是表示和协调所有高级功能，包括游戏重启、游戏退出、加载和保存状态、游戏暂停等。这里值得注意的是，我以“*这个*`GameManager`”（单数）来指代`GameManager`——即*唯一的一个*`GameManager`——而不是“*一个*`GameManager`”（其中承认了*多个实例*的可能性）。这是有充分理由的，因为一般来说，在游戏过程中我们*永远不需要*超过一个`GameManager`实例。玩家在任何时候只能玩*一个*游戏实例，而这个活动实例完全由一个单一的`GameManager`表示，它在游戏开始时创建，在游戏结束时终止。

允许多个`GameManager`实例会造成混乱并破坏游戏，因为多个实例必然会冲突并争夺对同一游戏的控制权。因此，我们可以安全地确定：不仅我们在任何时候都不需要超过一个`GameManager`实例，而且有充分的理由创建这个类，使得它的多次实例化是不可能的。如果其他程序员要处理我们的代码，这将特别有用。这种只能创建一个实例的对象被称为单例。设计用于产生单例对象的类被称为使用了*单例设计模式*。因此，我们的`GameManager`对象应该是一个单例。但是我们如何创建这样的对象呢？

有多种创建单例的解决方案或方法。这里演示的方法将通过*静态成员*实现。让我们逐步了解这个过程（参见清单 4-13）。

*清单 4-13. 开始创建单例类*

```
01 //--------------------------------------------------------------
02 using UnityEngine;
03 using System.Collections;
04 //--------------------------------------------------------------
05 public class GameManager : MonoBehaviour
06 {
07     //Internal reference to single active instance of object - for singleton behaviour
08     private static GameManager instance = null;
09 }
```

首先添加一个`GameManager`类型的`private static`成员（清单 4-13 的第 08 行）。由于是静态成员，该值将在`GameManager`的所有实例之间共享。如果场景中没有有效的`GameManager`实例，此变量将为`null`；否则，它将引用先前声明的`GameManager`实例。接下来，请参见清单 4-14。

**清单 4-14. 扩展单例类**

```
01 //--------------------------------------------------------------
02 using UnityEngine;
03 using System.Collections;
04 //--------------------------------------------------------------
05 public class GameManager : MonoBehaviour
06 {
07 //--------------------------------------------------------------
08 //C# property to retrieve currently active instance of object, if any
09 public static GameManager Instance
10 {
11 get
12 {
13 if (instance == null) instance = new GameObject ("GameManager").
AddComponent<GameManager>(); //create game manager object if required
14 return instance;
15 }
16 }
17 //--------------------------------------------------------------
18 //Internal reference to single active instance of object - for singleton behaviour
19 private static GameManager instance = null;
20 }
```

这里我们添加了一个`public`和`static`的 C#属性，名为`Instance`。名称并非关键，但其目的是返回对活动`GameManager`实例的引用。如果在调用时没有当前活动的实例，则会创建一个实例并返回对该实例的引用。正如我们将看到的，我们游戏中的大多数其他类将使用此属性来检索对活动`GameManager`实例的引用，以便在需要时访问和调用`GameManager`上的函数。

现在考虑清单 4-15。

**清单 4-15. 完成单例类**

```
01 //--------------------------------------------------------------
02 using UnityEngine;
03 using System.Collections;
04 //--------------------------------------------------------------
05 public class GameManager : MonoBehaviour
06 {
07 //--------------------------------------------------------------
08 //C# property to retrieve currently active instance of object, if any
09 public static GameManager Instance
10 {
11 get
12 {
13 if (instance == null) instance = new GameObject ("GameManager").
AddComponent<GameManager>(); //create game manager object if required
14 return instance;
15 }
16 }
17 //--------------------------------------------------------------
18 //Internal reference to single active instance of object - for singleton behaviour
19 private static GameManager instance = null;
20 //--------------------------------------------------------------
21 // Called before Start on object creation
22 void Awake ()
23 {
24 //Check if there is an existing instance of this object
25 if((instance) && (instance.GetInstanceID() != GetInstanceID()))
26 DestroyImmediate(gameObject); //Delete duplicate
27 else
28 {
29 instance = this; //Make this object the only instance
30 DontDestroyOnLoad (gameObject); //Set as do not destroy
31 }
32 }
33 }
```

**注意** 有很多方法可以检查对象之间的相等性，以确定对对象的两个引用是否指向同一个对象。你可以使用`==`相等性，但我更喜欢`Object.GetInstanceID`。每个实例的 ID 在单个会话中保证是唯一的（请参阅 Unity 文档）。

最后，在清单 4-15 之后，单例魔法完成，我们得到了一个单例对象。

清单 4-15 添加了一个`Awake`事件，该事件在对象创建时由 Unity 自动为实例调用（在`Start`函数之前）。在此函数内部，我们测试私有静态成员`instance`，以查看此对象的活动实例是否已存在，如果存在，则删除当前实例（第 27 和 28 行），因为它必须是重复的。请注意，在这种情况下，我们不会像在清单 4-12 中隐藏收集到的现金增强道具时那样简单地隐藏或停用对象。在这里，如果需要，我们确实使用 API 函数`DestroyImmediate`删除了对象，将活动实例限制为一个。就是这样！我们创建了一个单例`GameManager`。为了测试，我建议将此组件添加到场景中的一个空`GameObject`上，然后看看当你尝试使用`new`关键字或`AddComponent`函数在脚本中实例化更多实例时会发生什么。由于单例功能，这应该是不可能的（参见图 4-12）。

**图 4-12.** 将`GameManager`组件作为单例添加到空`GameObject`

**注意** 有关`AddComponent`的更多信息，请参阅在线 Unity 文档：[`docs.unity3d.com/Documentation/ScriptReference/GameObject.AddComponent.html`](http://docs.unity3d.com/Documentation/ScriptReference/GameObject.AddComponent.html)

## GameManager 与事件处理

目前，`GameManager`并没有实现任何高级功能，例如保存游戏和重新开始游戏。它将在本书后面实现这些功能。但现在，它仅作为一个单例，这没问题。通常，在开发像`GameManager`和`NotificationManager`这样的高级类时，需要在许多类之间来回切换，有些部分开发得早，有些部分开发得晚。这是正常的，通常是必需的——不必为此担心，也不是糟糕规划的结果。到目前为止实现的许多类，例如`NotificationsManager`和`PingPongDistance`，都足够通用和“底层”，它们从不依赖其他类和实现来实现自己的功能。但对于`GameManager`，我们没有这种奢侈。它必须成为贯穿 CMOD 开发的一个持续项目。然而，我们应该立即在`GameManager`中实现的一个功能是事件处理功能，因为它会影响大多数其他类。大多数类都需要发布或接收事件，它们将通过`GameManager`来完成；让我们在清单 4-16 中看看如何实现。这段代码包含了三个利用`NotificationsManager`的主要新增内容；注释如下。

**清单 4-16. 将`NotificationsManager`集成到`GameManager`中**

# GameManager 单例实现

```csharp
//--------------------------------------------------------------
using UnityEngine;
using System.Collections;
[RequireComponent (typeof (NotificationsManager))] //Component for sending and receiving notifications
//--------------------------------------------------------------
public class GameManager : MonoBehaviour
{
    //--------------------------------------------------------------
    //C# property to retrieve currently active instance of object, if any
    public static GameManager Instance
    {
        get
        {
            if (instance == null) instance = new GameObject ("GameManager").
                AddComponent<GameManager>(); //create game manager object if required
            return instance;
        }
    }
    //--------------------------------------------------------------
    //C# property to retrieve notifications manager
    public static NotificationsManager Notifications
    {
        get
        {
            if(notifications == null) notifications = instance.GetComponent
                <NotificationsManager>();
            return notifications;
        }
    }
    //--------------------------------------------------------------
```

```csharp
    //内部引用对象的单一活动实例 - 实现单例行为
    private static GameManager instance = null;

    //内部引用通知对象
    private static NotificationsManager notifications = null;

    //--------------------------------------------------------------
    // 在对象创建时、Start 之前调用
    void Awake ()
    {
        //检查该对象是否已存在实例
        if((instance) && (instance.GetInstanceID() != GetInstanceID()))
            DestroyImmediate(gameObject); //删除重复项
        else
        {
            instance = this; //将该对象设为唯一实例
            DontDestroyOnLoad (gameObject); //设置为不可销毁
        }
    }
}
```

**第 04 行。** `RequireComponent` 行是 Unity 特有的命令，可插入到类中，用于指定组件依赖关系。在本例中，`GameManager` 类被声明为需要 `NotificationsManager`。实际上，这意味着每个 `GameManager` 实例都要求其宿主 `GameObject` 也包含一个 `NotificationsManager` 组件。如果你将一个 `GameManager` 组件添加到一个尚未附加 `NotificationsManager` 的 `GameObject` 上，Unity 会自动添加一个 `NotificationsManager`。

**第 33 行。** 这里，我们声明了一个对 `NotificationsManager` 组件的内部私有引用，`GameManager` 将用它来管理事件。本质上，这个变量是对 `NotificationsManager` 对象的引用，所有其他对象都将通过它来发送和接收事件。

**第 20–27 行。** 在 `GameManager` 中添加了一个静态的 C# `Notifications` 属性，为游戏中所有对象提供对 `NotificationsManager` 的全局访问——这意味着所有对象都可以发送和接收通知。我们稍后将看到该类的实际应用。

**注意：** 当然，你也可以将 `NotificationsManager` 实现为一个独立的单例类，与 `GameManager` 分开，而不是作为它的成员变量。不过，就类和对象的组织而言，我更喜欢将所有全局类作为单一单例 `GameManager` 对象的成员来访问。

[www.it-ebooks.info](http://www.it-ebooks.info/)