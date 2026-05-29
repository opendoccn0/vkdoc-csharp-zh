# `Poster` 类包含一个公共成员变量 `Notifications`，该变量保存对内存中 `NotificationsManager` 对象的引用。默认情况下，此变量被赋值为 `null`。我们应该直接从 Unity 对象检视面板中为该变量赋值。为此，只需在选中 `obj_Poster` 对象时，从层级面板中将附加了 `NotificationsManager` 组件的摄像机对象（或空对象）拖拽到对象检视面板的 `Notifications` 槽位中，即可完成赋值（见图 3-11）。请注意，Unity 足够智能，能够检测源游戏对象上的哪个组件应分配给对象检视面板中的 `Notifications` 变量。

***图 3-11.** 使用对象检视面板将 `NotificationsManager` 实例分配给类 `Poster` 的 `Notifications` 变量*

**注意** 有关 Unity `Input` 类的更多信息，请参阅在线文档：[`docs.unity3d.com/Documentation/ScriptReference/Input.html`](http://docs.unity3d.com/Documentation/ScriptReference/Input.html)。

我们还需要为 `Listener` 对象创建一个额外的脚本，该脚本应向 `NotificationsManager` 注册键盘事件，并在事件发生时做出响应。`Listener` 脚本如代码清单 3-15 所示。

*代码清单 3-15. 使用 `Listener` 响应键盘事件 (Listener.cs)*

```
01 using UnityEngine;
02 using System.Collections;
04 public class Listener : MonoBehaviour
05 {
06     //引用全局通知管理器
07     public NotificationsManager Notifications = null;
08 
09     // 用于初始化
10     void Start ()
11     {
12         //将此对象注册为键盘通知的监听器
13         if(Notifications!=null)
14             Notifications.AddListener(this, "OnKeyboardInput");
15     }
16 
17     //当键盘事件发生时，此函数将由 NotificationsManager 调用
18     public void OnKeyboardInput(Component Sender)
19     {
20         //打印到控制台
21         Debug.Log("键盘事件已发生");
22     }
23 }
```

请务必将 `Listener.cs` 文件拖拽到场景中的 `Listener` 对象上，然后像我们为 `Poster` 对象所做的那样，在对象检视面板中将公共成员 `Notifications` 分配给 `NotificationsManager` 组件。请注意，在代码清单 3-15 中，`Poster` 和 `Listener` 这两个类之间在事件名称（作为字符串）上存在对应关系。`Poster` 发布 `OnKeyboardInput` 事件的通知，`Listener` 注册同一个事件，并实现一个同名函数，该函数将由 `NotificationsManager` 使用 `SendMessage` API 函数调用（见图 3-12）。

***图 3-12.** 请记得将 `Listener` 的 `Notifications` 成员分配给场景中 `NotificationsManager` 的单个实例*

一旦在项目中配置好 `Poster` 和 `Listener` 这两个小类，`NotificationsManager` 就可以按预期使用了。只需播放场景并按下键盘上的任意键。当这种情况发生时，`Poster` 对象会通知 `NotificationsManager`，后者再依次通知该事件的唯一监听器（见图 3-13）。当然，你也可以在场景中添加更多的监听器实例，`NotificationsManager` 也会更新这些对象！诚然，在这个孤立的案例中，这是一个简单的设置，但它代表了一种强大的机制，适用于我们能想象到的任何事件，并且随着我们在 CMOD 中进一步深入，它将变得不可或缺。

***图 3-13.** `NotificationsManager` 在工作，使用了 `Listener` 和 `Poster` 示例类*

## 结论

在本章中，我们以 `NotificationsManager` 类的形式为 CMOD 建立了一个抽象但非常重要的起点。这个类在终极意义上是通用的，因为它独立于任何特定的游戏项目，并且与几乎所有能想象到的游戏项目（包括 CMOD）都具有更广泛的关联性。它的目的是集中接收来自 Unity 场景中任何检测并引发事件的对象的单个通知。然后，在收到该通知后，它应立即将其分发给所有已注册对该事件感兴趣的物体——这些物体被称为监听器。不要被这个类的简单性和“短小”所迷惑。正如我们将看到的，它非常强大！至此，你应该能够做到以下几点：

- 创建 C# 脚本文件并定义自定义行为
- 理解事件和事件处理的问题，以及简化和管理事件的需求
- 理解 `NotificationsManager` 的工作原理，及其与通知和监听器的关系
- 了解什么是单例对象及其重要性
- 使用 .NET 类的 Mono 实现，例如 `List` 和 `Dictionary`
- 理解动态数组的优缺点
- 理解 C# 中泛型类的用途
- 使用 `SendMessage` 和 `BroadcastMessage` 在游戏对象和组件上调用指定函数
- 实现一个完整的 `NotificationsManager`，包含监听器和发布器功能
- 理解冗余和空引用
- 在你自己的项目中使用 `NotificationsManager`