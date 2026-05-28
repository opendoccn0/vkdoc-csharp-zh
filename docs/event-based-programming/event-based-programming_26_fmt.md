# 第 4 章 ■ 通知负载

**代码清单 4-2.** *一个在通知负载中修改对象的 C#事件处理程序*

```csharp
public class B
{
    public void GetEmployeeInfo(Employee theEmployee)
    {
        if (theEmployee.name == "Mike")
            theEmployee.age = 32;
        else
            theEmployee.age = 21;
    }
}
```

假设 `objA` 和 `objB` 分别是类 `A` 和 `B` 的实例。当 `objA` 触发 `OnGetEmployeeInfo` 事件时，`objA` 的空间中已存在一个 `Employee` 对象。该 `Employee` 对象包含一个对 `String` 对象的引用，该 `String` 对象也位于 `objA` 的空间中。`Employee` 的年龄字段是一个 `int` 字段，不涉及任何对象。封送处理过程会将 `Employee` 对象以及关联的员工姓名 `String` 对象传输到 `objB` 的空间中。该过程涉及创建新的 `Employee` 和 `String` 对象，并将其初始化为与 `objA` 空间中的对象相匹配。进入 `B.GetEmployeeInfo` 方法后，`Employee` 参数引用了在 `objB` 空间中创建的新 `Employee` 对象。在处理事件期间，`objB` 修改了 `Employee` 字段的值，然后返回。此时，封送处理过程会将新的 `Employee` 和 `String` 对象从 `objB` 的空间传回 `objA` 的空间。返回对象中包含的值用于更新 `objA` 空间中 `Employee` 和 `String` 对象的相应值。当调用完成时，`objA` 会发现其本地的 `Employee` 对象已被更新。

当通过引用传递参数时，封送处理程序有时可能会意外传输大量对象。原因是原始对象直接或间接引用的任何对象也需要在被调用方一侧重新构建。在最坏的情况下，通过引用传递单个参数可能会导致调用方空间中的所有对象都被传输到被调用方的空间中。为了最小化封送处理开销，如果对象直接或间接指向大量对象，则务必避免传递这些对象。

## 用于获取数据的负载：信封

在上一节中，你了解到当对象在过程调用中用作参数时，是通过引用传递的。如果被调用方对此类对象的任何字段进行了修改，一旦方法返回，调用方将能看到这些更改。你可以利用这一点，让通知发送方从通知接收方获取数据。例如，上一节中描述的 `Employee` 类实例允许事件源从订阅者处检索姓名和年龄值。像 `Employee` 这样的类的问题在于，它并非设计用于为每个属性携带多个值。一个员工只能有一个姓名和年龄。

如果你想触发一个多播通知来从订阅者处检索一系列结果，该怎么办？

你需要某种集合来保存所有返回的值。如果你将此集合作为通知的负载传递，订阅者可以通过调用 `Add` 方法向集合中添加值。

每个订阅者都可以添加一个新值。一旦所有订阅者都收到通知，通知发送方就可以检查集合中的所有值。这种简单方法的一个问题是，恶意的通知处理程序可能会调用集合的 `Clear` 方法来清除其他订阅者添加的结果。为了克服这个缺点，你可以使用一种称为*信封*的数据结构。信封的概念已经存在了一段时间，尽管有不同的名称，例如收集器对象。²

² Clemens Szyperski, *Component Software: Beyond Object-Oriented Programming* (Boston: Addison-Wesley Professional, 2002).

[www.it-ebooks.info](http://www.it-ebooks.info/)

信封管理一个内部集合，只允许添加项目，不允许移除。我将使用一个名为 `Envelope` 的类来实现。一个简单的实现如图 4-13 所示。

**Envelope**

**ArrayList**

包含

Contents

`Contents : Object[]`

放入信封中的项目

`+Add() : Object`

### **图 4-13.** *信封类*

`Contents` 属性返回的不是私有管理的集合，而是其副本。对此副本的修改不会影响 `Envelope` 内部集合中的项目。清单 4-3 展示了 `Envelope` 类的一个简单 C# 实现。

**清单 4-3.** *用 C# 实现的简单信封*

```csharp
public class Envelope
{
    ArrayList contents = new ArrayList();

    public void Add(Object theObject)
    {
        contents.Add(theObject);
    }

    public Object[] Contents
    {
        get
        {
            // 返回内部内容的副本
            return contents.ToArray(typeof(Object)) as Object[];
        }
    }
}
```

发送通知时，发送方将信封作为有效载荷。清单 4-4 展示了发送方的一个简单实现。

**清单 4-4.** *在通知有效载荷中使用信封的 C# 事件源*

```csharp
public class Sender
{
    public void ProcessEmployees()
    {
        Object[] employees = FireGetEmployees();
        if (employees == null)
            return;

        foreach (Object obj in employees)
        {
            // 处理员工
        }
    }

    public delegate void GetEmployeesHandler(Envelope theEnvelope);
    public event GetEmployeesHandler OnGetEmployees;

    public object[] FireGetEmployees()
    {
        if (OnGetEmployees == null)
            return null;

        Envelope envelope = new Envelope();
        OnGetEmployees(envelope);
        return envelope.Contents;
    }
}
```

在许多情况下，对信封内容进行强类型化可能很方便。此时 `Add` 和 `Contents` 字段将使用特定类型定义，例如 `String` 或 `Employee`。你也可以使用信封将信息从事件源携带到事件处理程序。你可以将信封值设为只读，以防止订阅者无意或恶意更改传入的信封内容。你可以使用传递给 `Envelope` 构造函数的参数来设置这些值。清单 4-5 展示了一个包含名为 `UserId` 的只读字段的 `Envelope`。字段 `UserId` 是只读的，因为它只有 getter 方法，没有 setter 方法。

**清单 4-5.** *向通知处理程序公开只读属性的信封类*

```csharp
public class Envelope1
{
    // ...
    private string userId;

    public string UserId
    {
        get { return userId; }
    }

    public Envelope1(string theUserId)
    {
        userId = theUserId;
    }
}
```

到目前为止展示的信封允许订阅者检查其他订阅者添加的值。清单 4-6 展示了一种防止这种情况的信封变体。

**清单 4-6.** *防止订阅者看到彼此返回值的信封*

```csharp
public class SecureEnvelope
{
    private ArrayList contents;

    public void Add(Object theObject)
    {
        contents.Add(theObject);
    }

    public SecureEnvelope(ArrayList theArrayList)
    {
        contents = theArrayList;
    }
}
```

`SecureEnvelope` 类不再向订阅者或任何其他人公开其内部集合。事件源应创建该集合并将其传递给 `SecureEnvelope` 构造函数。在所有订阅者都收到通知后，事件源可以检查 `ArrayList` 中的项目。

### 复合有效载荷

到目前为止，我讨论的是所谓的*简单*有效载荷。对于检测到的每个事件，通知有效载荷包含关于该事件的信息。一个吸引人的想法是使用*复合*有效载荷，它可以保存与多个事件相关的数据。复合有效载荷不应与复合事件混淆，例如剑桥事件架构中可用的那些复合事件。³

复合事件在检测到某个简单事件序列时触发通知。复合有效载荷是一种策略，用于提高通知流量超过可用带宽的系统的性能。当事件检测速度快于通知发送速度时，发送方需要缓冲通知，直到通信通道处理完正在进行的流量。

一旦通道再次可用，发送方可以发送从队列中获取的多个通知。复合有效载荷可以包含以下内容：

1.  单一类型通知有效载荷的序列
2.  任意类型通知有效载荷的序列

在第一种情况下，发送方搜索待处理通知的队列，并将所有特定类型的通知分组在一起。在第二种情况下，所有待处理的通知被分组在一起。

第一种技术的一个缺点是通知可能以非因果顺序传递。例如，假设发送方的待处理通知队列包含四个通知，分别对应事件序列 T1、T2、T1、T2。第一个复合有效载荷携带第一个和第二个 T1 有效载荷。第二个复合有效载荷携带第一个和第二个 T2 有效载荷。有效载荷的到达顺序是 T1、T1、T2、T2，这显然与原始顺序不同。

第二种技术确实保持了因果顺序，但实现成本更高，因为复合有效载荷中的每个有效载荷都必须用定义其相关事件的信息进行标记。例如，使用基于类型的传递模型，每个有效载荷都将用事件类型进行标记。

复合有效载荷主题的一个变体涉及有效载荷*合并*。此技术适用于*组合*概念适用的通知。如果通知 N3 与 N1 和 N2 具有相同的效果，则两个通知 N1 和 N2 可以组合。组合不一定要求 N1 和 N2 的顺序在 N3 中保持不变。事实上，N3 可能不包含原始通知 N1 和 N2 的任何痕迹。

³ Jean Bacon, Ken Moody, John Bates, Richard Hayton, Chaoying Ma, Andrew McNeil, Oliver Seidel, and Mark Spiteri, “Generic Support for Distributed Applications,” *IEEE Computer*, March 2000.

作为通知组合的一个例子，考虑 GUI 操作系统如何使用 `Paint` 通知来告诉应用程序程序屏幕的哪些区域需要重绘。`Paint` 有效载荷通常包含一个 `Rectangle` 参数，该参数包围了屏幕的过时部分。如果某个客户端程序快速请求更新屏幕的几个不同部分，操作系统将需要向应用程序发送多个 `Paint` 通知。为了提高性能并减少屏幕重绘可能引起的闪烁，操作系统可以将多个 `Paint` 事件合并在一起，将每个事件的绘制区域组合成一个更大的区域。结果，应用程序可能只收到一个 `Paint` 通知，指示一个包围所有需要更新的较小区域的区域。

### 总结

事件通知是基于事件的系统的命脉，因此选择正确类型的传递机制和有效载荷非常重要。当通知跨越进程边界时，你必须非常小心有效载荷中包含的信息类型，因为这可能涉及昂贵的封送处理。一个常见的解决方案是在通知有效载荷中使用轻量级业务对象。这些轻量级对象经过精心设计，排除了对不必要的用户定义类型的引用。此类轻量级对象可以以最小的开销跨进程边界传递。

---

# 第 5 章

## 商业系统概览