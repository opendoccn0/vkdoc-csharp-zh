# 第 3 章：事件处理

*代码清单 3-5. 继承自 MonoBehaviour 的 NotificationsManager 的自动生成类*

```
using UnityEngine;
using System.Collections;

public class NotificationsManager : MonoBehaviour
{
    // 用于初始化
    void Start () {
    }

    // 每帧调用一次
    void Update () {
    }
}
```

除了继承自 `MonoBehaviour` 之外，所有新生成的类都带有预先声明的 `Start` 和 `Update` 函数。`Start` 函数在对象创建时自动调用一次（在 `Awake` 函数之后），而 `Update` 函数每帧自动调用一次，*前提是* *GameObject* 处于活动状态——也就是说，该对象的 *active* 成员设置为 `true`。

默认情况下，所有 `GameObject` 都是活动的，除非通过调用 `GameObject.SetActive` 明确停用。对于 `NotificationsManager` 类，我们可以安全地删除 `Start` 和 `Update` 函数，因为我们永远不会用到它们。

**提示** 如果你的类永远不需要或使用某个函数，例如 `Start` 和 `Update`，那么请将它们从类中移除。这通常会使你的代码更整洁，甚至还能获得微小的性能提升。

**注意** 有关 `MonoBehaviour` 的更多信息，可以在 Unity 在线文档中找到，网址为 [`docs.unity3d.com/Documentation/ScriptReference/MonoBehaviour.html`](http://docs.unity3d.com/Documentation/ScriptReference/MonoBehaviour.html)。

## 使用 .NET 字典跟踪通知

仔细思考 `NotificationsManager` 类，我们知道 (a) 发布者必须在事件发生时告知 `NotificationsManager`，并且 (b) 当被告知某个事件时，`NotificationsManager` 应通知所有为该事件注册的监听器。这意味着 `NotificationsManager` 必须在内部维护一个列表，列出当事件发生时应该被通知的所有监听器。

这些监听器应按*事件类型*组织成列表。也就是说，对于任何事件类型（例如 `OnPlayerHealthChange`），*可能有零个、一个或多个监听器*。无论如何，无论有多少对象在监听某个事件，`NotificationsManager` 都有责任在该事件发生时通知它们全部。因此，我们的类最终有两个主要的技术需求：我们必须维护一个*事件*列表，并且对于每种类型，我们必须维护一个关联的*监听器*列表。

[www.it-ebooks.info](http://www.it-ebooks.info/)

