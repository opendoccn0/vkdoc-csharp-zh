# 第 3 章：事件处理

字典基于键值对拥有两个“维度”：`Dictionary<TKey, TValue>`。对于`NotificationsManager`，我将第一个维度设置为*字符串*列表（用于事件类型名称），第二个维度设置为`List<Component>`（用于监听器对象）。派生自`MonoBehaviour`的组件最终都继承自`Component`类型。当然，如果我愿意，也可以选择不同的数据类型，因为`Dictionary`类使用了泛型。不过，正如后续章节所示，这两种类型（`strings`和`List<Component>`）将满足我们的需求。通过使用这两种类型，我们可以用以下代码访问任意名为*N*的事件对应的*所有*监听器列表：

```
//N 是事件名称：例如 "OnHealthChange" 或 "OnLevelComplete"
List MyListenersList = Listeners[N];
```

## 注册为监听器

现在，`NotificationsManager`拥有一个私有的`Dictionary`成员，它利用了*泛型类型*，这使我们能够维护一个可搜索的潜在事件监听器列表，并且该列表的大小可以随时间增长或缩小。列表中的每个监听器都被指定为`Component`类型，但得益于类继承和多态性，它实际上可以是*任何*从`Component`*派生*的类型，包括`MonoBehaviour`。有关多态性的更多信息，请参阅第 10 章。

本质上，这意味着我们的监听器列表可以混合多种不同的类型。在本节中，我们将为`NotificationsManager`添加功能，使其能够向列表中添加新的监听器。如果一个对象希望收到任何事件的通知，它必须事先向`NotificationsManager`注册为监听器。当一个对象注册为监听器时，它实际上是在说：

“嘿，`NotificationsManager`。我希望你每当事件 X 发生时都通知我！”为了实现这一功能，可以在`NotificationsManager`中添加一个新的公共方法`AddListener`（参见清单 3-8）。

*清单 3-8. 向 NotificationsManager 添加监听器*

```
01 //用于向监听器列表添加通知监听器的函数
02 public void AddListener(Component Listener string NotificationName)
03 {
04     //将监听器添加到字典
05     if(!Listeners.ContainsKey(NotificationName))
06         Listeners.Add (NotificationName, new List<Component>());
07
08     //将对象添加到该通知的监听器列表
09     Listeners[NotificationName].Add(Listener);
10 }
```

`AddListener`方法接受两个参数：即`Sender`和`NotificationName`。`Sender`是一个指向应成为注册监听器的对象的`Component`引用。这是当事件发生时（如果发生）必须由`NotificationsManager`通知的对象。`NotificationName`是一个字符串，指示`Sender`正在监听的定制事件类型。这是一个用户定义的字符串，用于命名我们游戏中的事件。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 3 章：事件处理**

**97**

这个方法虽短但功能强大。它可以分为两个主要阶段。

1. **第 04–06 行。** 首先，函数搜索`Dictionary`中的所有键值（事件类型）（如果存在的话）。参数`NotificationName`指定了该监听器要监听的具体事件，第 05 行调用`Dictionary.ContainsKey`方法来检查该事件类型是否已在`Dictionary`中有条目。如果之前已经调用过`NotificationsManager.AddListener`来监听*相同*事件，那么它*将*会有条目。否则，该事件的条目将不存在。*如果`Dictionary`中没有该事件的现有条目*（没有匹配的键）（第 06 行），则使用`Listeners.Add`方法创建一个新条目，并实例化一个新的监听器列表（即值），该列表将保存该事件的*所有*监听器。

2. **第 09 行。** 如果`Dictionary`中*存在*该事件的现有条目（匹配的键），那么也会有一个有效且关联的值对象。也就是说，



```markdown
一个`List<Component>`对象，表示此事件的完整监听器列表。如果存在这样的列表，我们无需创建新列表——只需将参数`Sender`添加到现有列表的末尾，因为它成为了该事件的另一个监听器。

**注意**：清单 3-8 的第 05 和 06 行检查`Dictionary`中是否存在有效条目，然后检索该条目的值。不过，你也可以通过`TryGetValue`方法在一次调用中完成相同的过程（参见[`msdn.microsoft.com/en-us/library/bb347013%28v=vs.110%29.aspx`](http://msdn.microsoft.com/en-us/library/bb347013%28v=vs.110%29.aspx)）。

那么，一个潜在的`Listener`对象在实践中将如何使用`AddListener`函数将自己注册为`NotificationsManager`的事件监听器呢？本质上，任何派生自`Component`或`MonoBehaviour`的脚本都会像清单 3-9 所示那样进行注册。本章及本书后续的代码示例将更深入地演示如何使用`NotificationsManager`。我们将会经常看到这个类的实际应用！

*清单 3-9. 将自身注册为事件通知监听器的示例类*
```
01 using UnityEngine;
02 using System.Collections;
04 public class MyCustomClass : MonoBehaviour
05 {
06     //为这个对象分配一个 NotificationsManager 实例
07     public NotificationsManager NM = null;
09     void Start()
10     {
11         //将我添加为自定义事件的监听器
12         NM.AddListener(this, "EventToListenFor");
13     }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**98**

**第 3 章：事件处理**

```
15     //函数名应与事件名匹配
16     //每次事件发生时，NotificationsManager 将调用此函数
17     void EventToListenFor()
18     {
19         //事件发生时进入此处
20     }
21 }
```

假设的类`MyCustomClass`演示了一个`GameObject`如何与`NotificationsManager`的实例进行交互。它使用`Start`函数向`NotificationsManager`注册为自定义事件的监听器（注意：一个类只需为某个事件注册一次）。它还实现了一个额外的方法，其名称与要监听的事件名称匹配。每次事件发生时，`NotificationsManager`会自动调用此事件——此调用行为仍被添加到`NotificationsManager`中。请参阅下一节！

### 发布通知

对象首先将自己注册为事件监听器的*原因*是为了在事件实际发生时*接收*通知。然而，到目前为止，`NotificationsManager`只实现了`AddListener`函数，该函数仅构建了一个监听器列表。该类（尚未）在事件发生时通知这些监听器。现在应该通过`NotificationsManager.PostNotification`方法来实现这种发布行为。任何*引起*或*检测到*事件的类都应该调用此方法。实际上，这些类会说：“啊哈！一个事件发生了。我检测到了它。所以现在，我将告诉`NotificationsManager`。他知道该怎么做。他会将此通知传递给该事件的所有已注册监听器。”请查看清单 3-10。

*清单 3-10. 向 NotificationsManager 发布通知*
```
01 //向监听器发布通知的函数
02 public void PostNotification(ComponentListener, string NotificationName)
03 {
04     //如果字典中不存在键，则退出
05     if(!Listeners.ContainsKey(NotificationName))
06         return;
08     //否则向所有匹配的监听器发布通知
09     foreach(Component Listener in Listeners[NotificationName])
10         Listener.SendMessage(NotificationName, Listener,
SendMessageOptions.DontRequireReceiver);
11 }
```

这就是该类“魔法”真正发生的地方。以下几点对其进行了分解。

1.  **第 02 行。** `PostNotification`函数接受两个参数：`Sender`和`NotificationName`。`Sender`参数指的是首先检测到或引起事件，并通知`NotificationsManager`的组件或对象。换句话说，此参数将是对调用`NotificationsManager.PostNotification`方法的对象的引用。`NotificationName`参数是一个用户定义的字符串，指示发生的事件。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**第 3 章：事件处理**

**99**

2.  **第 05 和 06 行。** 在这里，`PostNotification`在`Listener`字典的键中搜索匹配的事件，以查看是否有任何监听器为此事件注册。如果字典中没有匹配的键（事件），则此事件没有已注册的监听器。因此，`PostNotification`可以立即退出，因为无需进一步操作。

3.  **第 08–10 行。** `PostNotification`使用 C#的`ForEach`循环遍历此事件的所有已注册监听器。请注意，字典中的事件元素是使用标准的 C#数组语法访问的：`Listeners[NotificationName]`。对于每个已注册的监听器，都会调用`SendMessage`函数来通知对象事件的发生。这是关键的一行，用于通知对象某个事件。`SendMessage`函数继承自`Component`对象，是 Unity API 的一部分。它是一个重要的方法，因为它允许你通过对象的`Component`接口调用活动对象上的任何函数，只需将函数名作为字符串参数引用即可。你不需要知道函数的返回类型，甚至不需要知道它的参数列表。你只需要知道函数名，Unity 会完成其余的工作以使函数调用成为可能。下一节将更详细地介绍`SendMessage`。

### SendMessage 和 BroadcastMessage

在 Unity 中工作时，采用*基于组件的范式*（或者有时称为*基于实体的编程*），你很可能会创建大量 C#脚本文件，并将它们作为组件添加到游戏对象中。你创建的组件（即类）将是你的自定义类型，通常派生自`MonoBehaviour`或其他子类。因此，你的类将支持一系列不同的变量和函数来定义它们自己的行为，使每个类都具体且独特。这是意料之中的。

然而，这在 C#（一种强类型语言）中引发了一个问题。具体来说，很多时候你会希望同时处理许多游戏对象，调用它们组件上的函数和行为，而无需知道或担心它们的具体数据类型和接口。

例如，由于游戏中发生破坏性爆炸事件，你可能想要销毁场景中聚集在一起的一批不同但邻近的对象，例如敌人、能量道具、道具，甚至可能是场景部件。

然而，在销毁对象之前，调用它们上面的一个函数或事件来通知它们即将到来的厄运是很有用的，这样每个对象都有机会做出适当的响应。也许有些对象会播放销毁音效，而另一些则会闪烁红色。在这些情况下，你希望*在所有*对象上调用一个函数，但*无需*知道它们组件类或数据类型的任何具体信息。你只想在多个对象的所有组件中调用一个函数，无论它们的数据类型和接口是什么。`SendMessage`和`BroadcastMessage`函数都允许你以不同的方式做到这一点。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**100**

**第 3 章：事件处理**

**注意** `SendMessage`和`BroadcastMessage`函数都很有用，但在基于帧的函数（如`Update`）中大量使用时，可能会导致性能开销。因此，请明智地使用它们，并以适合你游戏的方式使用。如果你发现它们的使用对你的游戏来说通常成本太高，那么可以考虑使用 C#接口实现一个事件系统。这个主题将在最后一章中简要探讨。
```


### SendMessage

当您希望在一个*单一*游戏对象的所有组件上运行一个指定名称的函数时，您需要使用`SendMessage`函数。

该函数的声明如下（另请参阅 Unity 在线文档，地址为 [`docs.unity3d.com/Documentation/ScriptReference/Component.SendMessage.html`](http://docs.unity3d.com/Documentation/ScriptReference/Component.SendMessage.html)）：

```
void SendMessage(string methodName, SendMessageOptions options);
```

使用示例如下：

```
MyGameObject.SendMessage("Myfunction", SendMessageOptions.DontRequireReceiver);
```

该函数接受两个参数：`MethodName` 和 `Options`。`MethodName` 指的是要在指定游戏对象的所有组件上执行的函数名称。`Options` 参数则指定当遇到一个没有匹配函数名称的组件时应如何处理。`Options` 可以是 `DontRequireReceiver` 或 `RequireReceiver`。`DontRequireReceiver` 表示如果找到一个没有匹配函数可执行的组件，则直接忽略该组件。`RequireReceiver` 表示如果未找到函数，Unity 将自动触发一个异常或错误，并将其打印到控制台。

### BroadcastMessage

通常，`SendMessage` 足以在无需了解组件实现细节和接口的情况下，在单个 `GameObject` 上调用通用行为。但有时，您需要更多功能。具体来说，您偶尔需要在*多个*游戏对象（而不仅仅是单个对象）的所有组件上调用函数和行为。如果您需要多个对象同时隐藏、显示、死亡、移动、爆炸、改变颜色或执行其他操作，那么 `BroadcastMessage` 就是您的得力助手。

使用 `BroadcastMessage` 时，您只需像使用 `SendMessage` 一样，向单个 `GameObject` 的组件发送一条消息（调用一个函数），但 `BroadcastMessage` 会将该调用自动级联到场景层级中的所有子 `GameObject`（参见图 [3-7]）。

**图 3-7.** `BroadcastMessage` 的工作方式与 `SendMessage` 类似，区别在于它会将函数调用向下级联到 `GameObject` 层级中，而不是仅应用于单个 `GameObject`

**注意** 如果阅读完本节后，您仍然对使用 `SendMessage` 和 `BroadcastMessage` 感到不熟悉或不适应，请不要担心：本书将大量使用 `SendMessage` 和 `BroadcastMessage`。我们会有很多机会练习使用它们！

`SendMessage` 和 `BroadcastMessage` 同时适用于 `Component` 和 `GameObject` 类。当在 `GameObject` 上调用时，`SendMessage` 会在所有附加的 `Component` 上调用一个命名函数。对于单个 `Component`，`SendMessage` 仅在该指定 `Component` 上调用一个命名函数。

### 移除监听器

借助 `AddListener` 和 `PostNotification`，`NotificationsManager` 现在可以构建一个事件注册监听器列表，并在事件发生时通知这些监听器。但是，如果某个监听器不再希望收到某个事件的通知，我们该怎么办？如果该监听器希望将自己从字典中完全移除，取消注册呢？目前，`NotificationsManager` 不支持此行为。但我们可以轻松地为其添加支持。请参考代码清单 3-11。

*代码清单 3-11. 从字典中移除监听器*

```
01 //Function to remove a listener for a notification
02 public void RemoveListener(Component Sender, string NotificationName)
03 {
04     //If no key in dictionary exists, then exit
05     if(!Listeners.ContainsKey(NotificationName))
06         return;
07
08     //Cycle through listeners and identify component, and then remove
09     for(int i = Listeners[NotificationName].Count-1; i>=0; i--)
10     {
11         //Check instance ID
```



```csharp
12 if(Listeners[NotificationName][i].GetInstanceID() == Sender.GetInstanceID()) 13 Listeners[NotificationName].RemoveAt(i); //Matched. Remove from list 14 }
15 }
```

`RemoveListener` 函数允许对象 `Sender` 从已注册事件 `NotificationName` 的监听器列表中移除自身。请注意，此函数*不会*取消该对象作为*所有*事件类型的监听器注册，而仅针对其指定的事件类型。移除过程从第 09 行的 `For` 循环开始，到第 14 行结束。

在循环过程中从列表中删除对象时需谨慎。第 09 行的循环采用反向递减而非正向递增的方式遍历列表，这是因为随着项目被删除，列表长度或大小每次都会减小；如果采用正向递增，迭代器 `I` 可能会失效。

## 移除冗余

`RemoveListener` 方法适用于对象显式从字典中将自己作为监听器移除的场景。这是一种尊重规范且整洁的操作方式，适用于对象不再需要事件通知的情况。但仍有这样一种可能性：一个有效的监听器对象可能从场景中被删除，却从未调用 `RemoveListener` 将自己从监听器字典中移除。如果发生这种情况，字典中与该对象相关的条目将保持完整，但会变成空引用，从而成为冗余。这可能会在后续调用诸如 `PostNotification` 等方法遍历所有关联监听器并执行 `SendMessage` 时引发异常和错误。之所以会产生问题，是因为我们无法合法地对空引用调用 `SendMessage`——因为没有实际存在的对象来支持该函数调用。因此，我们需要添加一个新方法，该方法可被调用来遍历所有事件的所有监听器，并在发现冗余时将其移除（参见清单 3-12）。

*清单 3-12. 从字典中移除所有冗余*

```csharp
01 //------------------------------------------------
02 //Function to remove redundant listeners - deleted and removed listeners
03 public void RemoveRedundancies()
04 {
05     //Create new dictionary
06     Dictionary<string, List<Component>> TmpListeners = new Dictionary<string, List<Component>>();
07 
08     //Cycle through all dictionary entries
09     foreach(KeyValuePair<string, List<Component>> Item in Listeners)
10     {
11         //Cycle through all listener objects in list, remove null objects
12         for(int i = Item.Value.Count-1; i>=0; i--)
13         {
14             //If null, then remove item
15             if(Item.Value[i] == null)
16                 Item.Value.RemoveAt(i);
17         }
18 
19         //If items remain in list for this notification, then add this to tmp dictionary
20         if(Item.Value.Count > 0)
21             TmpListeners.Add (Item.Key, Item.Value);
22     }
23 
24     //Replace listeners object with new, optimized dictionary
25     Listeners = TmpListeners;
26 }
```

本质上，`RemoveRedundancies` 方法会遍历每种事件类型的所有监听器，并移除所有发现的空引用。然后，它会重新生成一个仅包含有效条目的新字典。

## 完成 NotificationsManager

至此，我们已经了解了 `NotificationsManager` 的核心部分——那些使其能够运作并构成其本质的要素。关键部分包括 `AddListener`、`PostNotification`、`RemoveListener` 和 `RemoveRedundancies` 方法。这些方法共同构成了事件处理系统的骨干或基础设施。仅凭这些方法，我们就能在 Unity 场景中向几乎任何类型的 `GameObject` 和 `Component` 接收并发送事件通知。下面让我们来看完整的 `NotificationsManager` 类，不遗漏任何代码，如清单 3-13 所示。该类也可以在本书的配套文件中找到，位于 `Chapter03` 文件夹内。

*清单 3-13. 完整的 NotificationsManager 类（NotificationsManager.cs）*

```csharp
01 //EVENTS MANAGER CLASS - for receiving notifications and notifying listeners
02 //------------------------------------------------
03 using UnityEngine;
04 using System.Collections;
```



```csharp
05 using System.Collections.Generic;
06 //------------------------------------------------
07 public class NotificationsManager : MonoBehaviour
08 {
09     //Private variables
10     //------------------------------------------------
11     //Internal reference to all listeners for notifications
12     private Dictionary<string, List<Component>> Listeners = new Dictionary<string, List<Component>>();
13 
14     //Methods
15     //------------------------------------------------
16     //Function to add a listener for an notification to the listeners list
17     public void AddListener(Component Sender, string NotificationName)
18     {
19         //Add listener to dictionary
20         if(!Listeners.ContainsKey(NotificationName))
21             Listeners.Add (NotificationName, new List<Component>());
22 
23         //Add object to listener list for this notification
24         Listeners[NotificationName].Add(Sender);
25     }
26 
27     //------------------------------------------------
28     //Function to remove a listener for a notification
29     public void RemoveListener(Component Sender, string NotificationName)
30     {
31         //If no key in dictionary exists, then exit
32         if(!Listeners.ContainsKey(NotificationName))
33             return;
34 
35         //Cycle through listeners and identify component, and then remove
36         for(int i = Listeners[NotificationName].Count-1; i>=0; i--)
37         {
38             //Check instance ID
39             if(Listeners[NotificationName][i].GetInstanceID() == Sender.GetInstanceID())
40                 Listeners[NotificationName].RemoveAt(i); //Matched. Remove from list
41         }
42     }
43 
44     //------------------------------------------------
45     //Function to post a notification to a listener
46     public void PostNotification(Component Sender, string NotificationName)
47     {
48         //If no key in dictionary exists, then exit
49         if(!Listeners.ContainsKey(NotificationName))
50             return;
51 
52         //Else post notification to all matching listeners
53         foreach(Component Listener in Listeners[NotificationName])
54             Listener.SendMessage(NotificationName, Sender, SendMessageOptions.DontRequireReceiver);
55     }
56 
57     //------------------------------------------------
58     //Function to clear all listeners
59     public void ClearListeners()
60     {
61         //Removes all listeners
62         Listeners.Clear();
63     }
64 
65     //------------------------------------------------
66     //Function to remove redundant listeners - deleted and removed listeners
67     public void RemoveRedundancies()
68     {
69         //Create new dictionary
70         Dictionary<string, List<Component>> TmpListeners = new Dictionary<string, List<Component>>();
71 
72         //Cycle through all dictionary entries
73         foreach(KeyValuePair<string, List<Component>> Item in Listeners)
74         {
75             //Cycle through all listener objects in list, remove null objects
76             for(int i = Item.Value.Count-1; i>=0; i--)
77             {
78                 //If null, then remove item
79                 if(Item.Value[i] == null)
80                     Item.Value.RemoveAt(i);
81             }
82 
83             //If items remain in list for this notification, then add this to tmp dictionary
84             if(Item.Value.Count > 0)
85                 TmpListeners.Add (Item.Key, Item.Value);
86         }
87 
88         //Replace listeners object with new, optimized dictionary
89         Listeners = TmpListeners;
90     }
91 
92     //------------------------------------------------
93     //Called when a new level is loaded; remove redundant entries from dictionary; in case left-over from previous scene
94     void OnLevelWasLoaded()
95     {
96         //Clear redundancies
97         RemoveRedundancies();
98     }
99     //------------------------------------------------
100 }
```

## 使用 NotificationsManager

那么，`NotificationsManager` 在实践中是如何工作的呢？实际上，本书后续的每一章几乎都会用到它，因此我们会看到大量该类实际应用的示例。不过，为了将基础知识提炼成一个简单的项目，并让大家对整体有清晰的认识，我们在此创建一个直接使用 `NotificationsManager` 的示例应用程序。创建该项目的步骤如下。

首先，如果尚未创建，请新建一个 Unity 项目。项目名称和导入的包本身并不关键——因为我们只是构建一个测试项目来试用 `NotificationsManager` 类。请务必保存默认自动生成的场景（我将其命名为 `TestingNotifications.scene`），然后从 Windows 资源管理器或 Mac Finder 中将 `NotificationsManager.cs` C# 文件导入到 Unity 项目面板内一个命名合适的文件夹中，例如 `Scripts`（见图 3-8）。

![图 3-8](img/index-111_1.jpg)

**图 3-8.** 将 `NotificationsManager.cs` 导入 Unity 项目。请记住：养成使用有意义的文件夹名称的习惯，以便对资源进行组织管理

如前文所述，`NotificationsManager` 应该是一个*单例对象*，这意味着在任何时刻，内存中只能存在它的一个实例。如果存在多个场景，该实例应贯穿当前场景及后续场景的整个生命周期。关于全局创建和访问单例对象的细节将在下一章深入探讨。

这里我们仅使用一种更非正式、临时的单例对象实现方式。只需将 `NotificationsManager` 拖放到场景中的摄像机对象上（或一个空游戏对象上），即可将该类实例化为一个组件。由于*我们知道* `NotificationsManager` 应该是单例，因此我们只需*记住*场景中已存在该类的实例，并且不再创建更多实例即可（见图 3-9）。

![图 3-9](img/index-112_1.jpg)

**图 3-9.** `NotificationsManager` 应是一个单例对象；场景中应只有一个实例

对于这个示例应用程序，我们将设置一个简单的场景。具体来说，我们将在场景中创建两个额外的游戏对象。一个对象负责检测用户输入（例如键盘按键按下），并在发生此类输入时通知 `NotificationsManager`。另一个对象则会在*每当*收到来自 `NotificationsManager` 关于键盘输入的通知时，打印一条控制台消息。让我们先创建两个额外的游戏对象：即 `obj_Poster` 和 `obj_Listener`（见图 3-10）。

![图 3-10](img/index-113_1.jpg)

**图 3-10.** 在场景中创建两个额外的对象来测试 `NotificationsManager`

为了检测实时的键盘输入并向 `NotificationsManager` 发布相应的通知，我们需要在项目中创建一个新的脚本文件。该脚本将附加到 `obj_Poster` 上。我使用的代码见代码清单 3-14。将此脚本文件拖放到 `obj_Poster` 上，将其添加为组件。

*代码清单 3-14. 检测键盘输入并发布通知（`Poster.cs`）*

```csharp
01 using UnityEngine;
02 using System.Collections;
03 
04 public class Poster : MonoBehaviour
05 {
06     //Reference to gloabl Notifications Manager
07     public NotificationsManager Notifications = null;
08 
09     // Update is called once per frame
10     void Update ()
11     {
12         //Check for keyboard input
13         if(Input.anyKeyDown && Notifications != null)
14             Notifications.PostNotification(this, "OnKeyboardInput");
15     }
16 }
```



