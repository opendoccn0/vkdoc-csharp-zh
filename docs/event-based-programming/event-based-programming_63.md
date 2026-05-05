# 第 10 章 ■ 功能角色

**421**

```
Public Event OnStop()

Sub FireStop()
    RaiseEvent OnStop()
End Sub

End Class
```

这个`Worker`与之前的实现相比变化不大。缺失的是对`Coordinator`的引用，旧版`Worker`曾通过该引用来调用`Run`和`Stop`方法。

新版`Worker`通过触发两个连接到`Coordinator`的事件来实现相同的结果，`Coordinator`的 C#和 VB .NET 实现分别如代码清单 10-42 和代码清单 10-43 所示。

**代码清单 10-42.** *Coordinator 的 C#实现*

```
public class Coordinator
{
    Control uiControl;
    // key is WorkerRequestHandler, value is Thread
    Hashtable threads = new Hashtable();

    public Coordinator(Control theUiControl)
    {
        uiControl = theUiControl;
    }

    public void Run()
    {
        lock(this)
        {
            // create a subordinate Worker
            object handler = FireBuildHandler();
            if (handler == null) return;
            // bind Worker to Coordinator
            FireBindHandler(handler);
            // get Worker's entry point
            ThreadStart entryPoint = FireGetHandlerEntryPoint(handler);
            if (entryPoint == null) return;
            // run Worker
            Thread thread = new Thread(entryPoint);
            thread.Start();
            threads.Add(handler, thread);
        }
    }

    public void Stop()
    {
        lock(this)
        {
            foreach (Thread thread in threads.Values)
                thread.Abort();
            threads.Clear();
        }
    }

    public void HandlerCompleted(object theHandler)
    {
        lock(this)
        {
            threads.Remove(theHandler);
        }
        FireRequestCompleted();
    }

    public delegate object EventBuildHandler();
    public event EventBuildHandler OnBuildHandler;
    object FireBuildHandler()
    {
        if (OnBuildHandler != null)
            return OnBuildHandler();
        else
            return null;
    }

    public delegate void EventBindHandler(object theHandler);
    public event EventBindHandler OnBindHandler;
    void FireBindHandler(object theHandler)
    {
        if (OnBindHandler != null)
            OnBindHandler(theHandler);
    }

    public delegate ThreadStart EventGetHandlerEntryPoint(object theHandler);
    public event EventGetHandlerEntryPoint OnGetHandlerEntryPoint;
    ThreadStart FireGetHandlerEntryPoint(object theHandler)
    {
        if (OnGetHandlerEntryPoint != null)
            return OnGetHandlerEntryPoint(theHandler);
        else
            return null;
    }

    public delegate void EventRequestCompleted();
    public event EventRequestCompleted OnRequestCompleted;
    public void FireRequestCompleted()
    {
        if (OnRequestCompleted == null) return;
        // fire event on the UI thread
        uiControl.Invoke(OnRequestCompleted);
    }
}
```

**422**

**代码清单 10-43.** *Coordinator 的 VB .NET 实现*

```
Public Class Coordinator
    Private uiControl As Control
    ' key is WorkerRequestHandler, value is Thread
    Private threads As New Hashtable

    Public Sub New(ByVal theUiControl As Control)
        uiControl = theUiControl
    End Sub

    Public Sub Run()
        SyncLock (Me)
            ' create a subordinate Worker
            Dim handler As Object = FireBuildHandler()
            If handler Is Nothing Then Return
            ' bind Worker to Coordinator
            FireBindHandler(handler)
            ' get Worker's entry point
            Dim entryPoint As ThreadStart = FireGetHandlerEntryPoint(handler)
            If entryPoint Is Nothing Then Return
            ' run Worker
            Dim thread As New Thread(entryPoint)
            thread.Start()
            threads.Add(handler, thread)
        End SyncLock
    End Sub

    Public Sub [Stop]()
        SyncLock (Me)
            For Each thread As Thread In threads.Values
                thread.Abort()
            Next
            threads.Clear()
        End SyncLock
    End Sub

    Public Sub HandlerCompleted(ByVal theHandler As Object)
        SyncLock (Me)
            threads.Remove(theHandler)
        End SyncLock
        FireRequestCompleted()
    End Sub

    Public Delegate Function EventBuildHandler() As Object
    Public OnBuildHandler As EventBuildHandler
    Function FireBuildHandler() As Object
        If Not OnBuildHandler Is Nothing Then
            Return OnBuildHandler()
        Else
            Return Nothing
        End If
    End Function

    Public Event OnBindHandler(ByVal theHandler As Object)
    Sub FireBindHandler(ByVal theHandler As Object)
        RaiseEvent OnBindHandler(theHandler)
    End Sub

    Public Delegate Function EventGetHandlerEntryPoint(
```



`ByVal theHandler As Object) As ThreadStart`

`Public OnGetHandlerEntryPoint As EventGetHandlerEntryPoint`

`Function FireGetHandlerEntryPoint(ByVal theHandler As Object) As ThreadStart`
    `If Not OnGetHandlerEntryPoint Is Nothing Then`
        `Return OnGetHandlerEntryPoint(theHandler)`
    `Else`
        `Return Nothing`
    `End If`
`End Function`

`Public Delegate Sub UniversalHandler()`

`Public OnRequestCompleted As UniversalHandler`

`Sub FireRequestCompleted()`
    `If OnRequestCompleted Is Nothing Then Return`
    `' 切换到 UI 线程`
    `uiControl.Invoke(New UniversalHandler(AddressOf DoFireRequestCompleted))`
`End Sub`

`Sub DoFireRequestCompleted()`
    `' 我们位于 UI 线程上`
    `OnRequestCompleted() '在 UI 线程上触发事件`
`End Sub`
`End Class`

与早期版本相比，`Coordinator` 中唯一显著的变化在于 `Run` 方法。新的 `Coordinator` 与 `WorkerRequestHandler` 解耦，所有对 `Worker` 的直接调用都已替换为事件通知。在新设计中，`WorkerRequestHandler` 的实现无需任何更改，因为在旧设计中，`Worker` 并未与其他类耦合。

`Coordinator` 会动态构建并绑定 `WorkerRequestHandler` 对象，因此使用 `JIT Builder` 和 `JIT Binder` 来处理与 `WorkerRequestHandler` 初始化相关的 `Coordinator` 事件。`JIT Builder` 很简单；其实现方式见代码清单 10-44。

**代码清单 10-44.** *JIT Builder 的实现*

C#

```csharp
public class JitBuilder
{
    public object BuildHandler()
    {
        return new WorkerRequestHandler();
    }
}
```

VB .NET

```vbnet
Public Class JitBuilder
    Public Function BuildHandler() As Object
        Return New WorkerRequestHandler
    End Function
End Class
```

`JIT Binder` 稍微复杂一些。代码清单 10-45 和 10-46 展示了 C# 和 VB .NET 的实现。

**代码清单 10-45.** *JIT Binder 的 C# 实现*

```csharp
public class JitBinder
{
    Builder builder;
    public JitBinder(Builder theBuilder)
    {
        builder = theBuilder;
    }
    public void BindHandler(object theHandler)
    {
        WorkerRequestHandler handler = theHandler as WorkerRequestHandler;
        if (handler == null) return;
        handler.OnRequestCompleted += new
            WorkerRequestHandler.EventRequestCompleted(
            builder.coordinator.HandlerCompleted);
    }
    public ThreadStart GetEntryPoint(object theHandler)
    {
        WorkerRequestHandler handler = theHandler as WorkerRequestHandler;
        if (handler == null) return null;
        return new ThreadStart(handler.Process);
    }
}
```

**代码清单 10-46.** *JIT Binder 的 VB .NET 实现*

```vbnet
Public Class JitBinder
    Private builder As Builder
    Public Sub New(ByVal theBuilder As Builder)
        builder = theBuilder
    End Sub
    Public Sub BindHandler(ByVal theHandler As Object)
        If theHandler Is Nothing Then Return
        Dim handler As WorkerRequestHandler =
            DirectCast(theHandler, WorkerRequestHandler)
        If handler Is Nothing Then Return
        AddHandler handler.OnRequestCompleted,
            AddressOf builder.coordinator.HandlerCompleted
    End Sub
    Public Function GetEntryPoint(ByVal theHandler As Object) As ThreadStart
        If theHandler Is Nothing Then Return Nothing
        Dim handler As WorkerRequestHandler =
            DirectCast(theHandler, WorkerRequestHandler)
        If handler Is Nothing Then Return Nothing
        Return New ThreadStart(AddressOf handler.Process)
    End Function
End Class
```

最后缺失的部分是用于初始化系统静态部分的构建器和绑定器，如代码清单 10-47 和 10-48 所示。

**代码清单 10-47.** *静态构建器和绑定器的 C# 实现*

```csharp
public class Builder
{
    public WorkerRequestDispatcher dispatcher;
    public Coordinator coordinator;
    public Binder binder;
    public JitBuilder jitBuilder;
    public JitBinder jitBinder;
    public void Build(Control theUiControl)
    {
        jitBuilder = new JitBuilder();
        dispatcher = new WorkerRequestDispatcher();
        coordinator = new Coordinator(theUiControl);
        binder = new Binder(this);
        jitBinder = new JitBinder(this);
    }
}
public class Binder
{
    Builder builder;
```



```csharp
public Binder(Builder theBuilder)
{
    builder = theBuilder;
}

public void Bind(FormMain theFormMain)
{
    builder.coordinator.OnBuildHandler +=
        new Coordinator.EventBuildHandler(builder.jitBuilder.BuildHandler);
    builder.coordinator.OnBindHandler +=
        new Coordinator.EventBindHandler(builder.jitBinder.BindHandler);
    builder.coordinator.OnGetHandlerEntryPoint +=
        new Coordinator.EventGetHandlerEntryPoint(builder.jitBinder.GetEntryPoint);
    builder.coordinator.OnRequestCompleted +=
        new Coordinator.EventRequestCompleted(
            builder.dispatcher.RequestCompletedHandler);
    builder.dispatcher.OnProcessRequest +=
        new WorkerRequestDispatcher.EventProcessRequest(builder.coordinator.Run);
    builder.dispatcher.OnRequestCompleted +=
        new WorkerRequestDispatcher.EventRequestCompleted(
            theFormMain.RequestCompletedHandler);
    builder.dispatcher.OnStop +=
        new WorkerRequestDispatcher.EventStop(builder.coordinator.Stop);
}
```

**清单 10-48.** *静态构建器与绑定器的 VB .NET 实现*

```vbnet
Public Class Builder
    Public dispatcher As WorkerRequestDispatcher
    Public coordinator As Coordinator
    Public binder As Binder
    Public jitBuilder As JitBuilder
    Public jitBinder As JitBinder

    Public Sub Build(ByVal theUiControl As Control)
        jitBuilder = New JitBuilder
        dispatcher = New WorkerRequestDispatcher
        coordinator = New Coordinator(theUiControl)
        binder = New Binder(Me)
        jitBinder = New JitBinder(Me)
    End Sub
End Class

Public Class Binder
    Private builder As Builder

    Public Sub New(ByVal theBuilder As Builder)
        builder = theBuilder
    End Sub

    Public Sub Bind(ByVal theFormMain As FormMain)
        builder.coordinator.OnBuildHandler =
            AddressOf builder.jitBuilder.BuildHandler
        AddHandler builder.coordinator.OnBindHandler,
            AddressOf builder.jitBinder.BindHandler
        builder.coordinator.OnGetHandlerEntryPoint =
            AddressOf builder.jitBinder.GetEntryPoint
        builder.coordinator.OnRequestCompleted =
            AddressOf builder.dispatcher.RequestCompletedHandler
        AddHandler builder.dispatcher.OnProcessRequest,
            AddressOf builder.coordinator.Run
        AddHandler builder.dispatcher.OnRequestCompleted,
            AddressOf theFormMain.RequestCompletedHandler
        AddHandler builder.dispatcher.OnStop,
            AddressOf builder.coordinator.Stop
    End Sub
End Class
```

通过将所有复杂对象与事件通知连接在一起，这些重要的类得以与其他类完全解耦。因此，你可以独立地实现并全面测试`Coordinator`以及两个`Worker`类。

引入事件来替代所有类间调用，其副作用是导致了系统的碎片化。例如，查看`Coordinator`的实现时，你无法理解该类如何与系统的其他部分协同工作，因为代码只显示了事件的触发，却没有指明结果通知的去向。事件处理程序直到运行时才被确定。但这恰恰是你最初想要达成的局面：你希望每个类都与其他类完全解耦。实现这一目标的唯一方法是在运行时将对象连接起来，因此，要确定所有类如何协同工作，唯一途径就是查看系统的接线图。

在硬件世界中，情况是类似的。集成电路在概念上等同于对象。每个 IC 在加入系统之前，都与其他所有 IC 完全分离。仅凭查看 IC 内部设计的电路图，你无法判断该 IC 如何与系统的其他部分协同工作。IC 带有引脚，因为它们*被设计*为要与其他组件连接，因此，要确定所有部件如何协同工作，唯一途径就是查看系统的接线图。

**动态绑定**



到目前为止所描述的绑定器都有一个共同点：它们所连接的线路都是静态描述的。源代码精确指定了哪些输入和输出需要连接在一起。

还有另一种类型的绑定器，它可以*动态地*连接输入和输出，这意味着需要连接的输入和输出列表是在运行时确定的。源代码不再包含要建立的静态连接列表。动态绑定可能是非确定性的，因为在运行系统之前，你可能无法预测哪些连接会被建立。最终决定系统中建立哪些绑定的是系统本身，而不是程序员。

动态绑定器由系统的通知驱动，从某种角度来看，其行为就像一个活的有机体。当感知到特定刺激时，系统会通过创建新的对象和连接来做出反应。能够成长并适应环境输入的系统被称为*可进化系统*，而动态绑定是任何此类系统的基础组成部分。

描述一个动态系统是具有挑战性的，因为系统会随时间变化。一种常见的方法是在系统生命周期的重要时刻绘制其快照图，这很像你为一个人画肖像。如果系统的进化模式是可预测的，那么你就知道在某个时刻可能会出现哪些对象和连接。图 10-50 中的接线图展示了一个简单的可进化系统，其增长是可预测的。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 10 章 ■ 功能角色

**429**

**c2**

`SW1`

`N1`

**c1**

`A`

**c4**

`Dynamic`

`S1`

**c3**

`Binder`

**图 10-50.** *可预测的对象和连接可以用虚线轮廓表示。*

系统可以通过创建新的对象和连接来进化。一个 `DynamicBinder` 控制着系统中的连接。图 10-50 告诉你，在启动时，`c2` 被创建并连接到 `c1`，因为引脚 1 是 `SW1` 的默认位置。在启动后的某个时刻，对象 `c4` 被创建，信号 `S1` 被发送到 `DynamicBinder` 以连接 `c1` 和 `c4`。与 `c4` 相关的线条是虚线的，表示这些部分在系统首次启动时并未创建，但预计在满足适当条件时会被创建。虽然该图没有显示 `c4` 何时被创建，但你应该推断出，当开关将 `N1` 路由到引脚 2 时，`c4` 将会存在。你可以使用两对构建器和绑定器来实现该系统：一对静态的用于启动配置，一对动态的用于处理运行时的系统变化。清单 10-49 和清单 10-50 展示了如何用 C# 和 VB .NET 为此类系统实现静态的 `Builder` 和 `Binder`。

**清单 10-49.** *静态构建器和绑定器的 C# 实现*

```
public class Builder
{
    public C1 c1;
    public C2 c2;
    public C3 c3;
    public Binder binder;
    public DynamicBuilder dynamicBuilder;
    public DynamicBinder dynamicBinder;

    public void Build()
    {
        c1 = new C1();
        c2 = new C2();
        c3 = new C3();
        binder = new Binder(this);
        dynamicBuilder = new DynamicBuilder(this);
        dynamicBinder = new DynamicBinder(this);
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**430**

第 10 章 ■ 功能角色

```
public class Binder
{
    Builder builder;
    public C1.UniversalHandler c1N1Connection;

    public Binder(Builder theBuilder)
    {
        builder = theBuilder;
    }

    public void Bind()
    {
        c1N1Connection = new C1.UniversalHandler(builder.c2.M1);
        builder.c1.OnN1 += c1N1Connection;
        builder.c3.OnS1 += new C3.EventS1(builder.dynamicBuilder.EvolveSystem);
    }
}
```

**清单 10-50.** *静态构建器和绑定器的 VB .NET 实现*

```
Public Class Builder
    Public c1 As C1
    Public c2 As C2
    Public c3 As C3
    Public binder As Binder
    Public dynamicBuilder As DynamicBuilder
    Public dynamicBinder As DynamicBinder

    Public Sub Build()
        c1 = New C1
        c2 = New C2
        c3 = New C3
        binder = New Binder(Me)
        dynamicBuilder = New DynamicBuilder(Me)
        dynamicBinder = New DynamicBinder(Me)
    End Sub
End Class

Public Class Binder
    Private builder As Builder
    Public c1N1Connection As C1.UniversalHandler

    Public Sub New(ByVal theBuilder As Builder)
        builder = theBuilder
    End Sub

    Public Sub Bind()
        c1N1Connection = AddressOf builder.c2.M1
        AddHandler builder.c1.OnN1, AddressOf builder.c2.M1
        AddHandler builder.c3.OnS1, AddressOf builder.dynamicBuilder.EvolveSystem
    End Sub
End Class
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 10 章 ■ 功能角色

**431**

清单 10-51 和清单 10-52 展示了如何用 C# 和 VB .NET 实现动态的 `Builder` 和 `Binder`。

**清单 10-51.** *DynamicBuilder 和 Binder 的 C# 实现*

```
public class DynamicBuilder
{
    Builder builder;
    public object c4;

    public DynamicBuilder(Builder theBuilder)
    {
        builder = theBuilder;
    }

    public void EvolveSystem()
    {
        // use reflection to create a C4 instance
        c4 = Assembly.GetExecutingAssembly().CreateInstance("Dynamic Binders.C4");
        // use reflection to find a reference to C4.MyMethod
        Delegate delObj = Delegate.CreateDelegate(
            typeof(C1.UniversalHandler), c4, "MyMethod");
        C1.UniversalHandler newHandler = delObj as C1.UniversalHandler;
        // replace the c1 >c2 connection with c1 >c4 connection
        C1.UniversalHandler oldHandler = builder.binder.c1N1Connection;
        EventInfo ei = builder.c1.GetType().GetEvent("OnN1");
        builder.dynamicBinder.DynamicallyRebind(ei, builder.c1, oldHandler, newHandler);
    }
}

public class DynamicBinder
{
    Builder builder;

    public DynamicBinder(Builder theBuilder)
    {
        builder = theBuilder;
    }

    public void DynamicallyRebind(EventInfo theEvent,
        object theEventSource,
        Delegate theOldHandler,
        Delegate theNewHandler)
    {
        theEvent.RemoveEventHandler(theEventSource, theOldHandler);
        theEvent.AddEventHandler(theEventSource, theNewHandler);
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**432**

第 10 章 ■ 功能角色

**清单 10-52.** *DynamicBuilder 和 DynamicBinder 的 VB .NET 实现*

```
Public Class DynamicBuilder
    Private builder As Builder
    Public c4 As Object

    Public Sub New(ByVal theBuilder As Builder)
        builder = theBuilder
    End Sub

    Public Sub EvolveSystem()
        ' use reflection to create a C4 instance
        c4 = [Assembly].GetExecutingAssembly().CreateInstance("Dynamic Binders.C4")
        ' use reflection to find a reference to C4.MyMethod
        Dim delObj As Object = [Delegate].CreateDelegate(
            GetType(C1.UniversalHandler), c4, "MyMethod")
        Dim newHandler As C1.UniversalHandler = DirectCast(delObj, C1.UniversalHandler)
        ' replace the c1 >c2 connection with c1 >c4 connection
        Dim oldHandler As C1.UniversalHandler = builder.binder.c1N1Connection
        Dim ei As EventInfo = builder.c1.GetType().GetEvent("OnN1")
        builder.dynamicBinder.DynamicallyRebind(ei, builder.c1,
            oldHandler, newHandler)
    End Sub
End Class

Public Class DynamicBinder
    Private builder As Builder

    Public Sub New(ByVal theBuilder As Builder)
        builder = theBuilder
    End Sub

    Public Sub DynamicallyRebind(ByVal theEvent As EventInfo,
        ByVal theEventSource As Object,
        ByVal theOldHandler As [Delegate],
        ByVal theNewHandler As [Delegate])
        theEvent.RemoveEventHandler(theEventSource, theOldHandler)
        theEvent.AddEventHandler(theEventSource, theNewHandler)
    End Sub
End Class
```



静态的 `Binder` 最初将 `c1.N1` 连接到 `c2.M1`。当 `c3` 触发 `S1` 事件时，`DynamicBuilder` 通过移除 `c1` 和 `c2` 之间的旧连接、创建 `c4` 并动态连接 `c1` 到 `c4` 来处理该事件。`DynamicBuilder.EvolveSystem` 方法使用硬编码字符串来指定要实例化的类和要建立的连接，因此源代码会告诉你创建并连接了哪些对象。但这些字符串本可以轻松地从文件中读取，或作为方法调用中的参数传入，从而在 `DynamicBuilder` 中不留下任何关于要创建和连接哪些对象的痕迹。`Builder` 可以实例化执行程序集中的任何类，并连接任意两个对象。`Binder` 尝试将 `c1.OnN1` 绑定到任何指定的方法。`Binder.DynamicallyRebind` 缺少的一项功能是运行时检查，以验证绑定到 `c1.OnN1` 的方法是否具有预期的签名。在生产系统中，如果遇到不兼容的方法签名，该测试可能会抛出异常。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 10 章 ■ 功能角色

**433**

**路由器**

`Router` 组件的用途是将事件通知从系统的一个区域转发到另一个区域。在构建大型软件系统时，信号数量可能变得非常庞大，以至于仅仅跟踪信号如何在系统中传递就成了一项繁重的工作。此时，`Router` 就变得很有用，因为它们将大量信号集中在自己身上，让你几乎可以将它们视为硬件系统中的线束。根据系统架构的不同，路由器可以出现在不同的位置。

### 分层架构中的路由器

正如你在“协调器”部分所见，协调器和工作器可以组织成团队，而团队可以连接在一起以实现完整的系统。你可以将某些系统分解为按层组织的团队层级结构，如图 10-51 所示。

**第 1 层**

团队 1

**第 2 层**

团队 2

团队 3

团队 4

**第 3 层**

团队 5

团队 6

团队 7

**图 10-51.** *按层组织的系统设计*

虽然理论上任何团队都可以与任何其他团队通信，但在分层设计中，你通常会施加一些约束来控制层间通信的处理方式。以下是常见的约束：

-   某一层上的团队只能与相邻层上的一个团队通信。
-   某一层上的团队可以与相邻层上的任何团队通信。
-   每一层都有一个专门的组件来处理层间通信。

在第一种情况下，层之间存在多条通信路径，如图 10-52 中的示意图所示。

**第 2 层**

团队 2

团队 3

团队 4

**第 3 层**

团队 5

团队 6

团队 7

**图 10-52.** *具有垂直层间通信模式的系统* 这种层间交互模式被称为*垂直*模式，原因显而易见。对于任何层上的任何团队，都存在一条通往相邻层的单一垂直路径。

在第二种情况下，层间通信相当混乱，如图 10-53 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**434**

第 10 章 ■ 功能角色

**第 2 层**

团队 2

团队 3

团队 4

**第 3 层**

团队 5

团队 6

团队 7

**图 10-53.** *具有混乱层间通信模式的系统* 在第三种情况下，所有层间通信都基于通过专用 `Router` 组件汇集的通知，从而产生如图 10-54 所示的层间通信模式。

**第 2 层**

第 2 层路由器

团队 2

团队 3

团队 4

**第 3 层**

第 3 层路由器

团队 5

团队 6

团队 7

**图 10-54.** *使用路由器控制层间通信* 图中的路由器充当层之间的网关。所有跨越层边界的信号都通过特定的 `Router` 进行通道化，其作用很像硬件连接器。如果断开 `Router`，与相邻层的所有通信都将被切断。像这样使用 `Router` 使得调试和系统监控非常方便，因为层之间的所有信号都通过单个对象传输。



#### 路由器作为通知转发器

你也可以将路由器用作通知的中间转发器，如图 10-55 所示。

路由器可能支持消息过滤器或规则来约束通知的传递。路由器在组件系统中已经出现了一段时间。例如，它们被用于 EBI 框架中。路由器也与 C28 中用于连接 GUI 系统各层的`connectors`有些相似。

7\. Daniel J. Barrett, Lori A. Clarke, Peri L. Tarr, and Alexander E. Wise, "A Framework for Event-Based Software Integration," *ACM Transactions on Software Engineering and Methodology*, 1996 年 10 月。

8\. Richard N. Taylor, Nenad Medvidovic, Kenneth M. Anderson, E. James Whitehead Jr., and Jason E. Robbins, "A Component- and Message-Based Architectural Style for GUI Software" (第 17 届国际软件工程会议论文集，华盛顿州西雅图，1995 年 4 月)。

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 10 章 ■ 功能角色

**435**

事件

路由器

订阅者

事件

通知

事件

路由器

路由器

发布者

订阅者

事件

通知

事件

路由器

传递

订阅者

基础设施

**图 10-55.** *在复杂的发布-订阅系统中使用路由器处理通知转发*

### 路由器作为桥梁

路由器也可以用于分布式系统，将各个系统连接在一起。在这种能力下，你通常会在连接的两端部署路由器，如图 10-56 所示。

**路由器**

**路由器**

广域网连接

**系统 1**

**系统 2**

**图 10-56.** *用于桥接系统间远程连接的路由器*

桥接路由器将封装通信逻辑。这些路由器本质上将充当远程系统的代理。

### 示例：互连协调器

路由器通常不包含太多逻辑，因此实现起来非常简单。作为一个实际示例，让我们创建一个小型系统，其中路由器位于两个协调器之间，如图 10-57 中的接线图所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**436**

第 10 章 ■ 功能角色

**子系统 1**

**子系统 2**

2 DoSomething

3 DoSomething

1 Run

**协调器 1**

**协调器 2**

7 NowDoThis

**路由器**

6 NowDoThis

d1

d

od

od

tho

tho

th

th

e

e

. M

. M

8\. Me

9\. Me

**工作者 1**

**工作者 2**

**图 10-57.** *一个使用路由器的系统示例*

该系统由两个主要组件`SubSystem1`和`SubSystem2`组成，中间有一个路由器。如该图所示，`SubSystem1`上的`Run`命令会引发一系列活动。

请注意，某些对象（如`C1`）必须是可重入的。当`C1`触发`DoSomething`事件时，调用会阻塞，直到事件通知被处理。为了处理它，`Router`将通知转发给`C2`，`C2`通过`Router`回调到`C1`。为了消除可重入性要求，某些事件必须异步触发。清单 10-53 和清单 10-54 展示了该系统的 C#和 VB .NET 实现。

**清单 10-53.** *使用路由器的系统的 C#实现*

```
public delegate void UniversalHandler();

public class Router
{
    public void DoSomething()
    {
        FireDoSomething();
    }

    public void NowDoThis()
    {
        FireNowDoThis();
    }

    public event UniversalHandler OnDoSomething;

    void FireDoSomething()
    {
        if (OnDoSomething != null)
            OnDoSomething();
    }

    [www.it-ebooks.info](http://www.it-ebooks.info/)

    第 10 章 ■ 功能角色

    **437**

    public event UniversalHandler OnNowDoThis;

    void FireNowDoThis()
    {
        if (OnNowDoThis != null)
            OnNowDoThis();
    }

    public event UniversalHandler OnMethod1;

    void FireMethod1()
    {
        if (OnMethod1 != null)
            OnMethod1();
    }

    public event UniversalHandler OnMethod2;

    void FireMethod2()
    {
        if (OnMethod2 != null)
            OnMethod2();
    }
}

public class Coordinator1
{
    public void Run()
    {
        FireDoSomething();
    }

    public void NowDoThis()
    {
        FireMethod1();
        FireMethod2();
    }

    public event UniversalHandler OnDoSomething;

    void FireDoSomething()
    {
        if (OnDoSomething != null)
            OnDoSomething();
    }

    public event UniversalHandler OnMethod1;

    void FireMethod1()
    {
    }
}
```



```csharp
if (OnMethod1 != null)
    OnMethod1();
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**438**

