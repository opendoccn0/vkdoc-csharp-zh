# 排版后的内容

`Dictionary` 的一大特性在于其可搜索性。你不仅可以按事件类型整理完整的监听器列表，还能向 `Dictionary` 传入事件类型，让它返回关联监听器的完整列表，我们稍后会看到这一点。首先，我们来声明一个用于存储事件和监听器的 `Dictionary`（见代码清单 3-7）。

*代码清单 3-7\. 向 NotificationsManager 添加监听器字典*

```
01 using UnityEngine;
02 using System.Collections;
03 using System.Collections.Generic;
05 public class NotificationsManager: MonoBehaviour
06 {
07     //所有通知监听器的内部引用
08     private Dictionary<string, List<Component>> Listeners = new Dictionary<string, List<Component>>();
09 }
```

**注意** 要使用 `Dictionary` 类和 `List` 类，我们必须包含 `System.Collections.Generic` 命名空间（见第 03 行）。

关于 `Dictionary` 类的更多信息，可在线查阅 [`msdn.microsoft.com/en-us/library/xfhwa508%28v=vs.110%29.aspx`](http://msdn.microsoft.com/en-us/library/xfhwa508%28v=vs.110%29.aspx)。关于 `List` 类的信息，可查阅 [`msdn.microsoft.com/en-us/library/6sh2ey19%28v=vs.110%29.aspx`](http://msdn.microsoft.com/en-us/library/6sh2ey19%28v=vs.110%29.aspx)。

声明本身出现在第 08 行，使用了泛型（或模板）类（下一节将进一步讨论）。本质上，这一行创建了一个事件和监听器的 `Dictionary`。键值（事件类型）被指定为 `string` 元素——代表我们将使用的事件的人类可读名称（例如 `OnHealthChange`），而监听器本身则使用 .NET 的 `List` 类指定为一个组件列表。当事件发生时，所有与该事件关联的组件都将通过函数调用收到通知。

## 泛型类与 C#

在上一节中，我们向 `NotificationsManager` 添加了一个二维动态数组成员，作为事件和监听器对象的有序且可搜索的集合。这是在代码清单 3-7 的第 08 行实现的，使用了 .NET Framework 中的 `Dictionary` 和 `List` 类。在一行代码中声明这两个类时，我们依赖于泛型（或模板）类的概念。为了清晰起见，我们在此进一步讨论。

如果你在线查阅 Microsoft 关于 `List` 类的文档（[`msdn.microsoft.com/en-us/library/6sh2ey19%28v=vs.110%29.aspx`](http://msdn.microsoft.com/en-us/library/6sh2ey19%28v=vs.110%29.aspx)），你会从标题部分看到 `List` 被写作 `List<T>`。注意标题中的 `<T>` 后缀。这意味着什么？

简而言之，当 `<T>` 后缀应用于一个类时，意味着该类*并非*严格类型化，而是使用了泛型——一种松散、占位的数据类型，其含义由你决定。这意味着 `List` 类并不局限于整数列表、字符串列表、字符列表或组件列表。只要你愿意，它可以是*任何*这些类型，也可以是任何其他你想要的数据类型。因此，可以这样创建整数列表：

```
List<int> MyIntegers = new List<int>();
```

字符串列表：

```
List<string> MyStrings = new List<string>();
```

以及组件列表：

```
List<Component> MyStrings = new List<Component>();
```

这意味着列表中的第一个元素（即 `List[0]`）对于整数列表将是整数，对于字符串列表将是字符串，以此类推。这种使用泛型带来的强大数据类型通用性并不仅限于 .NET 的 `List` 类或 .NET Framework 本身。它是 C# 语言的一个特性。`Dictionary` 类也使用了泛型。让我们再看一下代码清单 3-7 的第 08 行。

```
private Dictionary<string, List<Component>> Listeners = new Dictionary<string, List<Component>>();
```



