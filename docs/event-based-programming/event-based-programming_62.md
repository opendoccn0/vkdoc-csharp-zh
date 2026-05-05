# 构建器与绑定器

在前几节的示例中，我多次使用了简单的绑定器。构建器和绑定器通常配合使用，但绑定器的复杂程度可能远超构建器。两者都被视为系统基础设施的一部分：它们负责搭建实现系统需求的协调器和工作者，并创建协调器与工作者后续运行的环境。

`构建器`负责创建所有顶层对象的实例，并在程序不再需要这些对象之前持有它们，以防止被垃圾回收。

`绑定器`的目的同样简单（至少表面如此）：将各个部件连接起来。当系统需要在后续阶段更改其连接方式时，绑定过程会变得更为复杂，稍后我将对此进行讨论。

`绑定器`将输出（事件源）连接到输入（事件处理器）。`绑定器`可以在两个层级工作：

1.  方法层级
2.  接口层级

第一种情况是未类型化的对象调用：一个传出调用被连接到某个特定方法，调用方可能不知道该方法的类型。在信号图中，这种绑定类型由连接两个引脚的连线表示，如图 10-34 的连接图所示。

**信号**

**对象 A**

**对象 B**

**图 10-34.** *展示方法层级绑定的连接图*

第二种情况是类型化的对象调用：事件源中的接口指针被连接到特定的事件处理器对象，从而有效地连接了该接口的所有方法。在信号图中，接口层级的绑定由包围一系列引脚的灰色方框表示，如图 10-35 所示。

**信号 1**

**接口**

**信号 2**

**对象 A**

**接口**

**对象 B**

**信号 3**

**图 10-35.** *展示接口层级绑定的连接图*

在接口层级连接两个对象，只需在事件源中设置一个指针。调用方可能并不会实际调用所连接接口的所有方法。被调用的方法必须出现在图中，其他方法通常不显示。

### 为何使用专用绑定器？

为什么要使用专用对象来处理绑定？简单原因是为了降低更复杂类（如工作者和协调器）的耦合负担。回顾图 10-34 中的两个对象。

如果 `A` 自行连接到 `B`，那么 `A` 就必须获取 `B` 中某个方法的引用。假设 `B` 有一个方法 `M1`，其签名是通用的（无参数且无返回值）。清单 10-26 和清单 10-27 展示了类 `A` 中所需的 C# 和 VB .NET 代码。

**清单 10-26.** *一个自行绑定到另一个类的 C# 类*

```csharp
public class A
{
    B b = new B();

    public void BindToB()
    {
        OnSignal += new EventUniversal(b.M1);
    }

    public delegate void EventUniversal();
    public event EventUniversal OnSignal;

    public void FireSignal()
    {
        if (OnSignal != null)
            OnSignal();
    }
}
```

**清单 10-27.** *一个自行绑定到另一个类的 VB .NET 类*

```vbnet
Public Class A
    Private b As New B

    Public Sub BindToB()
        AddHandler OnSignal, AddressOf b.M1
    End Sub

    Public Event OnSignal()

    Public Sub FireSignal()
        RaiseEvent OnSignal()
    End Sub
End Class
```

这种自绑定方式的耦合问题显而易见：类 `A` 与类 `B` 存在类型耦合，因为方法 `A.BindToB` 必须指定 `B` 的某个具体方法。无论被连接的 `B` 实例是在类 `A` 内部创建还是其他地方创建，都无关紧要。为了保持 `A` 与 `B` 的解耦，解决方案是使用一个独立的 `Binder` 对象将它们绑定在一起，如图 10-36 所示。

**类 A**

**类 B**

**绑定器**

**图 10-36.** *使用绑定器保持类解耦*

通过将绑定逻辑放入 `Binder`，可以简化类 `A`。清单 10-28 展示了类 `A` 的 C# 和 VB .NET 实现。

**清单 10-28.** *移除绑定逻辑后的类 A*

**C#**

```csharp
public class A
{
    public delegate void UniversalHandler();
    public event UniversalHandler OnSignal;

    public void FireSignal()
    {
        if (OnSignal)
            OnSignal();
    }
}
```

**VB .NET**

```vbnet
Public Class A
    Public Event OnSignal()

    Public Sub FireSignal()
        RaiseEvent OnSignal()
    End Sub
End Class
```

类 `A` 不再与 `B` 存在类型耦合。没有了绑定逻辑，`A` 在触发 `Signal` 事件时，完全不知道哪个对象或方法会被调用。由于与类 `B` 没有耦合，你可以在没有类 `B` 的情况下，完全开发、实现并测试类 `A`。现在需要一个独立的 `Binder` 类来将 `A` 连接到 `B`。这个 `Binder` 可能类似于清单 10-29。

**清单 10-29.** *使用独立绑定器连接 A 与 B*

**C#**

```csharp
public class Binder
{
    public void Bind(A a, B b)
    {
        a.OnSignal += new A.EventUniversal(b.M1);
    }
}
```

**VB .NET**

```vbnet
Public Class Binder
    Public Sub Bind(ByVal theA As A, ByVal theB As B)
        AddHandler theA.OnSignal, AddressOf theB.M1
    End Sub
End Class
```

在设计上添加 `Binder` 并没有消除系统中的耦合，但 `Binder` 允许你将耦合从复杂类（`A` 和 `B`）转移开。由于绑定器通常不包含业务逻辑，它们非常简单，并且可以比包含重要业务逻辑的部件承受更高的耦合度。

请注意，绑定不包括构建。`Binder` 连接的任何对象都必须在某处被创建，通常是在 `Binder` 中。对于简单系统，`Builder` 和 `Binder` 的功能通常合并到一个 `BuilderBinder` 类中。

### 后期绑定

在启动时完全绑定系统并不总是可行的。无法在启动时连接的对象必须在之后进行绑定。你可能因为多种原因而推迟绑定，包括以下原因：

-   并非所有对象都在启动时立即创建。
-   系统尚不知道如何绑定这些对象。
-   绑定过程耗时或代价高昂，应仅在确实必要时才执行。

绑定过程会为系统添加新的连接。当绑定器在启动时被调用时，它们通常会连接之前没有连接的对象。对于后期绑定，绑定器可能必须更改对象之间现有的连接。如果新连接替换了旧连接，那么之前发送给某个对象的通知现在将发送给另一个对象，如图 10-37 中的两个图所示。

**c2**

**c2**

**X**

**c1**

**c1**

**c3**

**c3**

A. 旧连接

B. 新连接

**图 10-37.** *后期绑定器可以更改系统的现有连接。*

在图中，`c1`、`c2` 和 `c3` 是任意类 `C1`、`C2` 和 `C3` 的实例。图 A 显示了启动时建立的连接，从 `c1` 到 `c2`。在后续某个时间点，一个后期 `Binder` 更改了 `c1.X` 的连接，使信号发送到 `c3`。后期绑定产生了硬件开关的效果，动态地改变了通知信号的路径。当信号具有可切换路径时，你可以在连接图上使用 `Switch` 符号来显示各种路径。

图 10-38 展示了如何通过添加一个开关将前两个图合并在一起。

**C2**

**SW1**

**X**

**C1**

**A**

**C3**

**图 10-38.** *使用开关符号表示后期绑定的信号路径*

`Switch` 符号带有虚线边框，因为它是一个虚拟部件：它用于显示信号在系统中的路由方式，但本身并不存在 `Switch` 对象。开关仅仅是后期 `Binder` 所做工作的一个抽象。



#### 延迟绑定器不一定非要更改现有连接

如果之前没有连接，绑定器只需创建一个即可。在信号图上，你可以再次使用一个开关来展示先前不存在的连接的延迟绑定，该开关的其中一个位置没有接线。在图 10-39 中，开关的位置 1 可能代表初始的、未接线的系统。开关的位置 2 显示了由延迟绑定器建立的路径。

`SW1`

`X`

`C1`

`A`

`C3`

**图 10-39.** *使用开关展示延迟绑定的信号路径* 该图并未显示控制延迟绑定过程的条件。当这些信息需要重点展示时，你可以通过显示操作该开关的绑定器来扩充此图，如图 10-40 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 10 章 ■ 功能角色

**403**

`SW1`

`A`

`B1`

`SW1 位置`

`N1`

`信号`

`引脚`

`延迟`

`N1`

`绑定器`

`N2`

`N2`

**图 10-40.** *显示操作开关的绑定器* 控制开关的信号可以来自系统中的任何对象。图 10-40 中的开关表显示，当绑定器接收到信号 `N1` 时，开关位置设置为引脚 1，因此通过引脚 `A` 进入开关的信号从引脚 1 输出。当绑定器接收到信号 `N2` 时，开关位置设置为引脚 2。图 10-41 展示了一个包含两个对象（`C4` 和 `C5`）的图，这两个对象触发控制延迟绑定器的事件。

`C2`

`SW1`

`DoThis`

`X`

`C1`

`A`

`DoThat`

`C3`

`SW1 位置`

`C4`

`N1`

`信号`

`引脚`

`延迟`

`N1`

`绑定器`

`N2`

`N2`

`C5`

**图 10-41.** *一个完整的图，展示了开关、延迟绑定器及其控制信号* 通知信号 `N1` 和 `N2` 控制延迟绑定过程。绑定器将使用以下语句来初始连接 `C1` 到 `C2`：

C#

```
c1.OnX += new C1.EventX(c2.DoThis);
```

VB .NET

```
AddHandler c1.OnX, AddressOf c2.DoThis
```

为了让延迟绑定器移除旧的接线，绑定器有时必须*知道*该接线。接线在实现层面的表示方式因语言而异。在 C# 和 VB .NET 中，接线只是对方法的引用，并使用 .NET 委托实现。在 Java 中，接线是引用方法的 `Method` 对象。

请注意，.NET 委托支持多播。要移除旧的绑定，你不能简单地使用 `=` 运算符用新委托覆盖旧委托，因为这样做会移除为该事件安装的*所有*处理程序，而意图仅仅是移除其中一个处理程序。要移除特定的处理程序，你必须知道要移除哪个委托，并使用 `-=` 运算符将其移除，如下所示：

C#

```
c1.OnX = delegateToRemove
```

VB .NET

```
RemoveHandler c1.OnX, delegateToRemove
```

回到图 10-41 中的示例，要将信号 `X` 从 `C2` 切换到 `C3`，绑定器必须首先移除 `C1` 和 `C2` 之间的接线，然后添加 `C1` 和 `C3` 之间的新接线。清单 10-30 和清单 10-31 展示了如何在 C# 和 VB .NET 中实现该绑定器。

**清单 10-30.** *延迟绑定器的 C# 实现*

```
public class LateBinder
{
    Builder builder;
    C1.UniversalHandler c2Wiring, c3Wiring;

    public LateBinder(Builder theBuilder)
    {
        builder = theBuilder;
    }

    private void RemoveOldWiring()
    {
        if (c2Wiring != null)
            builder.c1.OnX = c2Wiring;
        if (c3Wiring != null)
            builder.c1.OnX = c3Wiring;
    }

    public void SwitchXToC2()
    {
        RemoveOldWiring();
        // 添加新路径
        if (c2Wiring == null)
            c2Wiring = new C1.UniversalHandler(builder.c2.DoThis);
        builder.c1.OnX += c2Wiring;
    }

    public void SwitchXToC3()
    {
        RemoveOldWiring();
        // 添加新路径
        if (c3Wiring == null)
            c3Wiring = new C1.UniversalHandler(builder.c3.DoThat);
        builder.c1.OnX += c3Wiring;
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 10 章 ■ 功能角色

**405**

**清单 10-31.** *延迟绑定器的 VB .NET 实现*

```
Public Class LateBinder
    Private builder As Builder
    Private c2Wiring, c3Wiring As C1.UniversalHandler
```


```vb.net
Public Sub New(ByVal theBuilder As Builder)
    builder = theBuilder
End Sub

Private Sub RemoveOldWiring()
    If Not c2Wiring Is Nothing Then
        RemoveHandler builder.c1.OnX, c2Wiring
    End If

    If Not c3Wiring Is Nothing Then
        RemoveHandler builder.c1.OnX, c3Wiring
    End If
End Sub

Public Sub SwitchXToC2()
    RemoveOldWiring()
    ' add new path
    If c2Wiring Is Nothing Then
        c2Wiring = AddressOf builder.c2.DoThis
    End If
    AddHandler builder.c1.OnX, c2Wiring
End Sub

Public Sub SwitchXToC3()
    RemoveOldWiring()
    ' add new path
    If c3Wiring Is Nothing Then
        c3Wiring = AddressOf builder.c3.DoThat
    End If
    AddHandler builder.c1.OnX, c3Wiring
End Sub
```

该代码假设 `C1.UniversalHandler` 是在 `C1` 中定义的委托，如下所示：

**C#**
```csharp
public delegate void UniversalHandler();
```

**VB .NET**
```vb.net
Public Delegate Sub UniversalHandler()
```

此 Binder 示例使用*先断后通*（BBM）算法来切换 X 信号：它在建立从 `c1` 到 `c3` 的新连接之前，先断开 `c1` 和 `c2` 之间的旧连接。BBM 的替代方案是*先通后断*（MBB），即在移除旧连接之前先建立新连接。

BBM 和 MBB 之间的区别看似学术性，但在异步系统中可能非常重要，如果 `C1` 在 Binder 更改绑定的过程中*同时*触发事件 X 的话。

在异步系统中使用 BBM 切换时，通知可能会落入缝隙，既不会发送给 `C2` 也不会发送给 `C3`。而在异步系统中使用 MBB 切换时，通知可能会同时发送给 `C2` 和 `C3`。在同步系统中，事件源、事件处理程序和 Binder 都在同一线程上运行，这类问题不会发生：`C1` 在切换期间无法触发事件，因为系统在给定时刻只能做一件事。

### 带延迟绑定器的状态机

状态机是其行为依赖于其历史的系统。状态机从某个初始状态开始，并根据发生的事件改变状态。系统对事件的反应方式取决于检测到事件时所处的状态。你可以使用 UML 2 状态机图来绘制状态机，其中状态用圆角框表示，引发状态转换的事件用箭头表示，如第 6 章所述。对于那些跳过该章节的读者，我将用 15 秒的时间快速介绍状态机。图 10-42 显示了一个两层楼电梯的简单示意图。

**图 10-42.** *一个简单的 UML 2 状态机图*

电梯只有两个按钮，分别对应 1 楼和 2 楼。当按下楼层按钮时，会发生状态转换。在 1 楼按下按钮 1 会导致空转换，使电梯保持在同一状态（1 楼）。在 2 楼按下按钮 2 也会产生类似的结果。

状态机可能根据某些条件对事件做出不同的反应。例如，给定状态 `S1` 和事件 `E1`，如果条件 `C` 为真，系统可能进入状态 `S2`；如果条件 `C` 为假，则进入状态 `S3`。图 10-43 显示了一个使用一个条件转换和两个无条件转换的系统的状态机图。

**图 10-43.** *使用条件状态转换的系统的 UML 状态机图*

可以使用面向对象的方式实现状态机，为每个状态使用一个类。图 10-44 显示了一个包含三个类：`S1`、`S2` 和 `S3` 的实现。

**图 10-44.** *一个简单状态机的面向对象设计*

类 `EventDispatcher` 是检测所有事件的核心类。该类持有一个表示当前状态对象的引用。当检测到事件时，`EventDispatcher` 将处理委托给 `currentState` 对象，调用与检测到的事件对应的处理程序方法。

清单 10-32 和清单 10-33 展示了简单的 C# 和 VB .NET 实现。

**清单 10-32.** *在 C# 中以面向对象方式实现状态机示例*

```csharp
public class EventDispatcher
{
    public enum Event {E1, E2, E3};
    State currentState = new S1(); // 初始状态

    public void HandleEvent(Event theEvent)
    {
        switch (theEvent)
        {
            case Event.E1:
                currentState = currentState.HandleE1();
                break;
            case Event.E2:
                currentState = currentState.HandleE2();
                break;
            case Event.E3:
                currentState = currentState.HandleE3();
                break;
        }
    }
}

public class State
{
    public virtual State HandleE1() {return this;} // 不做任何操作
    public virtual State HandleE2() {return this;} // 不做任何操作
    public virtual State HandleE3() {return this;} // 不做任何操作
}

public class S1 : State
{
    bool C = true; // 影响 E1 转换的条件

    public override State HandleE1()
    {
        // 处理事件...
        // 进入下一个状态
        if (C)
            return new S2();
        else
            return new S3();
    }
}

public class S2 : State
{
    public override State HandleE2()
    {
        // 处理事件...
        // 进入下一个状态
        return new S3();
    }
}

public class S3 : State
{
    public override State HandleE3()
    {
        // 处理事件...
        // 进入下一个状态
        return new S1();
    }
}
```

**清单 10-33.** *在 VB .NET 中以面向对象方式实现状态机示例*

```vb.net
Public Class EventDispatcher
    Public Enum [Event]
        E1
        E2
        E3
    End Enum

    Private currentState As State = New S1 ' 初始状态

    Public Sub HandleEvent(ByVal theEvent As [Event])
        Select Case theEvent
            Case [Event].E1
                currentState = currentState.HandleE1()
            Case [Event].E2
                currentState = currentState.HandleE2()
            Case [Event].E3
                currentState = currentState.HandleE3()
        End Select
    End Sub
End Class

Public Class State
    Public Overridable Function HandleE1() As State
        Return Me ' 不做任何操作
    End Function

    Public Overridable Function HandleE2() As State
        Return Me ' 不做任何操作
    End Function

    Public Overridable Function HandleE3() As State
        Return Me ' 不做任何操作
    End Function
End Class

Public Class S1
    Inherits State
    Private C As Boolean = True ' 影响 E1 转换的条件

    Public Overrides Function HandleE1() As State
        ' 处理事件...
        ' 进入下一个状态
        If C Then
            Return New S2
        Else
            Return New S3
        End If
    End Function
End Class

Public Class S2
    Inherits State
    Public Overrides Function HandleE2() As State
        ' 处理事件...
        ' 进入下一个状态
        Return New S3
    End Function
End Class

Public Class S3
    Inherits State
    Public Overrides Function HandleE3() As State
        ' 处理事件...
        ' 进入下一个状态
        Return New S1
    End Function
End Class
```

从 `State` 派生的类只需要重写每个状态中可能发生的事件的方法。基类 `State` 通过不做任何操作、向操作员发出警报或采取其他默认操作来处理缺失的方法。


这种状态机的初步设计虽然简单，但存在一个缺点：它依赖于状态类的类层次结构——所有状态都派生自一个公共基类。当依赖独立的组件来处理每个状态的事件时，各个状态的类不太可能派生自同一个公共基类，尤其是当这些组件来自不同供应商时。因此，需要一种不依赖类层次结构的不同方法。一种解决方案是采用基于事件的设计，利用事件通知，通过一个开关（switch）在状态处理类之间传递信号，如图 10-45 的接线图所示。

事件

事件

**C1**

**W1**

SW1

事件

事件

事件

A

**eventDispatcher**

**C2**

**W2**

事件

事件

**C3**

**W3**

SW1 位置

S1

**信号**

**引脚**

Late

S2

S1

Binder

S2

S3

S3

**图 10-45.** *一个简单状态机的基于事件的设计* 从`EventDispatcher`发出的`Event`信号通过一个开关路由到对象`W1`、`W2`或`W3`。虽然这些对象是状态机的一部分，但它们内部不包含任何与状态相关的逻辑。它们是包含适用于每个状态逻辑的工作单元。系统使用三个协调器（标记为`C1`、`C2`和`C3`）来处理状态切换。每个协调器向后期`Binder`触发事件，以控制事件分发器的开关。协调器`C1`触发两个事件：如果条件`C`为真，则触发`S2`；否则触发`S3`。如开关状态表所示，`Binder`信号`S2`使`SW1`切换到其第二个位置。`Binder`信号`S1`使`SW1`切换到其第一个位置。清单 10-34 和清单 10-35 展示了该系统`Builder`和`Binder`的 C#和 VB .NET 实现。

**清单 10-34.** *系统的 C# Builder 和 Binder*

```
public class BuilderBinder
{
    public EventDispatcher eventDispatcher;
    public LateBinder lateBinder;
    public C1 c1;
    public C2 c2;
    public C3 c3;

    public void Build()
    {
        eventDispatcher = new EventDispatcher();
        lateBinder = new LateBinder(this);
        c1 = new C1();
        c2 = new C2();
        c3 = new C3();
    }

    public void Bind()
    {
        c1.OnS2 += new C1.EventNextState(lateBinder.SwitchToPin2);
        c1.OnS3 += new C1.EventNextState(lateBinder.SwitchToPin3);
        c2.OnS3 += new C2.EventNextState(lateBinder.SwitchToPin3);
        c3.OnS1 += new C3.EventNextState(lateBinder.SwitchToPin1);
        lateBinder.SwitchInitialize();
    }
}

public class LateBinder
{
    BuilderBinder builderBinder;
    EventDispatcher.MyEventHandler pin1, pin2, pin3;

    public LateBinder(BuilderBinder theBuilderBinder)
    {
        builderBinder = theBuilderBinder;
    }

    public void SwitchInitialize()
    {
        pin1 = new EventDispatcher.MyEventHandler(builderBinder.c1.HandleEvent);
        pin2 = new EventDispatcher.MyEventHandler(builderBinder.c2.HandleEvent);
        pin3 = new EventDispatcher.MyEventHandler(builderBinder.c3.HandleEvent);
        SwitchToPin1();
    }

    public void SwitchToPin1()
    {
        builderBinder.eventDispatcher.OnEvent = pin1;
    }

    public void SwitchToPin2()
    {
        builderBinder.eventDispatcher.OnEvent = pin2;
    }

    public void SwitchToPin3()
    {
        builderBinder.eventDispatcher.OnEvent = pin3;
    }
}
```

**清单 10-35.** *系统的 VB .NET Builder 和 Binder*

```
Public Class BuilderBinder
    Public eventDispatcher As EventDispatcher
    Public lateBinder As LateBinder
    Public c1 As C1
    Public c2 As C2
    Public c3 As C3

    Public Sub Build()
        eventDispatcher = New EventDispatcher
        lateBinder = New LateBinder(Me)
        c1 = New C1
        c2 = New C2
        c3 = New C3
    End Sub

    Public Sub Bind()
        AddHandler c1.OnS2, AddressOf lateBinder.SwitchToPin2
        AddHandler c1.OnS3, AddressOf lateBinder.SwitchToPin3
        AddHandler c2.OnS3, AddressOf lateBinder.SwitchToPin3
        AddHandler c3.OnS1, AddressOf lateBinder.SwitchToPin1
        lateBinder.SwitchInitialize()
    End Sub
End Class

Public Class LateBinder
    Private builderBinder As BuilderBinder
    Private pin1, pin2, pin3 As EventDispatcher.MyEventHandler

    Public Sub New(ByVal theBuilderBinder As BuilderBinder)
        builderBinder = theBuilderBinder
    End Sub
End Class
```



```vb
Public Sub SwitchInitialize()

    pin1 = AddressOf builderBinder.c1.HandleEvent
    pin2 = AddressOf builderBinder.c2.HandleEvent
    pin3 = AddressOf builderBinder.c3.HandleEvent
    SwitchToPin1()

End Sub

Public Sub SwitchToPin1()
    builderBinder.eventDispatcher.OnEvent = pin1
End Sub

Public Sub SwitchToPin2()
    builderBinder.eventDispatcher.OnEvent = pin2
End Sub

Public Sub SwitchToPin3()
    builderBinder.eventDispatcher.OnEvent = pin3
End Sub

End Class
```

`BuilderBinder`类处理启动绑定，将协调器连接到`LateBinder`。方法`LateBinder.SwitchInitialize`为开关的所有三个引脚创建连接，并将开关的初始位置设置为引脚 1。

事件通过`EventDispatcher`进入系统，然后触发事件，这些事件通过开关路由到当前状态的`Coordinator`。`BuilderBinder`、`LateBinder`和协调器的组合代表了状态驱动系统的通用基础设施。清单 10-36 和清单 10-37 展示了`EventDispatcher`和协调器的 C#和 VB .NET 实现。工作器（workers）未显示，因为它们包含一个单一的`HandleEvent`方法，其实现取决于系统需求。

**清单 10-36.** *系统的 EventDispatcher 和协调器（C#）*

```csharp
public class EventDispatcher
{
    // events the system can handle
    public enum Event {E1, E2, E3};

    public void HandleEvent(Event theEvent)
    {
        FireEvent(theEvent);
    }

    public delegate void MyEventHandler(Event theEvent);
    public MyEventHandler OnEvent;

    void FireEvent(Event theEvent)
    {
        if (OnEvent == null) return;
        // use a clone to fire the event,
        // because the wiring of OnEvent will
        // change during event handling
        MyEventHandler localEvent = OnEvent.Clone() as MyEventHandler;
        localEvent(theEvent);
    }
}

public class C1
{
    bool C = true; // condition that controls next state
    W1 w1 = new W1();

    public void HandleEvent(EventDispatcher.Event theEvent)
    {
        w1.HandleEvent(theEvent);
        if (C)
            FireS2();
        else
            FireS3();
    }

    public delegate void EventNextState();
    public event EventNextState OnS2;

    void FireS2()
    {
        if (OnS2 != null)
            OnS2();
    }

    public event EventNextState OnS3;

    void FireS3()
    {
        if (OnS3 != null)
            OnS3();
    }
}

public class C2
{
    W2 w2 = new W2();

    public void HandleEvent(EventDispatcher.Event theEvent)
    {
        w2.HandleEvent(theEvent);
        FireS3();
    }

    public delegate void EventNextState();
    public event EventNextState OnS3;

    void FireS3()
    {
        if (OnS3 != null)
            OnS3();
    }
}

public class C3
{
    W3 w3 = new W3();

    public void HandleEvent(EventDispatcher.Event theEvent)
    {
        w3.HandleEvent(theEvent);
        FireS1();
    }

    public delegate void EventNextState();
    public event EventNextState OnS1;

    void FireS1()
    {
        if (OnS1 != null)
            OnS1();
    }
}
```

**清单 10-37.** *系统的 EventDispatcher 和协调器（VB .NET）*

```vb
Public Class EventDispatcher
    ' events the system can handle
    Public Enum [Event]
        E1
        E2
        E3
    End Enum

    Public Sub HandleEvent(ByVal theEvent As [Event])
        FireEvent(theEvent)
    End Sub

    Public Delegate Sub MyEventHandler(ByVal theEvent As [Event])
    Public OnEvent As MyEventHandler

    Sub FireEvent(ByVal theEvent As [Event])
        If OnEvent Is Nothing Then Return
        ' use a clone to fire the event, because the wiring
        ' of OnEvent will change during event handling
        Dim localEvent As MyEventHandler
        localEvent = DirectCast(OnEvent.Clone(), MyEventHandler)
        localEvent(theEvent)
    End Sub
End Class

Public Class C1
    Private C As Boolean = True ' condition that controls next state
    Private w1 As New W1

    Public Sub HandleEvent(ByVal theEvent As EventDispatcher.Event)
        w1.HandleEvent(theEvent)
        If (C) Then
            FireS2()
        Else
            FireS3()
        End If
    End Sub

    Public Event OnS2()

    Sub FireS2()
        RaiseEvent OnS2()
    End Sub

    Public Event OnS3()

    Sub FireS3()
        RaiseEvent OnS3()
    End Sub
End Class
```



```vbnet
End Class

Public Class C2

    Private w2 As New W2

    Public Sub HandleEvent(ByVal theEvent As EventDispatcher.Event)
        w2.HandleEvent(theEvent)
        FireS3()
    End Sub

    Public Event OnS3()

    Sub FireS3()
        RaiseEvent OnS3()
    End Sub

End Class

Public Class C3

    Private w3 As New W3

    Public Sub HandleEvent(ByVal theEvent As EventDispatcher.Event)
        w3.HandleEvent(theEvent)
        FireS1()
    End Sub

    Public Event OnS1()

    Sub FireS1()
        RaiseEvent OnS1()
    End Sub

End Class
```

请注意，`EventHandler` 中的 `Fire` 方法使用委托变量的本地副本来触发事件。该副本在事件触发期间保护订阅者列表，因为协调器在处理通知时会更改订阅者列表。协调器首先调用 `W1`、`W2` 或 `W3` 来处理事件，然后协调器向后续的 `Binder` 触发事件以更改开关位置，使系统进入正确的下一个状态。

这三个协调器直接创建工作实例，在协调器与工作者之间引入了静态耦合。为了创建完全解耦的状态机基础设施，可以修改协调器，使其通过触发事件与工作者交互，而不是直接进行方法调用。

### 智能绑定器

正如构建器可以智能化，绑定器同样可以，因为在某些情况下，绑定器可能需要根据运行时条件来绑定对象。以讨论智能构建器时给出的示例为例：一个两层分布式系统，其中客户端通过互联网连接到服务器层。该系统有两种不同的用户界面：

- 富用户界面，在服务器连接速度快时使用
- 普通用户界面，仅在较慢的备份连接可用时使用

如果连接速度快，则需要构建并绑定富用户界面的组件；否则，将回退到普通用户界面。清单 10-38 和清单 10-39 展示了如何在 C# 和 VB .NET 中实现智能 `Binder`。

**清单 10-38.** *一个简单的 C# 智能绑定器*

```csharp
public class SmartBinder
{
    Builder builder;

    public SmartBinder(Builder theBuilder)
    {
        builder = theBuilder;
    }

    public void Bind(bool isFastConnectionAvailable)
    {
        if (isFastConnectionAvailable)
            builder.w1.OnE1 += new W1.UniversalHandler(builder.w2.DoThis);
        else
            builder.w1.OnE1 += new W1.UniversalHandler(builder.w2.DoThat);
    }
}
```

**清单 10-39.** *一个简单的 VB .NET 智能绑定器*

```vbnet
Public Class SmartBinder
    Private builder As Builder

    Public Sub New(ByVal theBuilder As Builder)
        builder = theBuilder
    End Sub

    Public Sub Bind(ByVal isFastConnectionAvailable As Boolean)
        If isFastConnectionAvailable Then
            AddHandler builder.w1.OnE1, AddressOf builder.w2.DoThis
        Else
            AddHandler builder.w1.OnE1, AddressOf builder.w2.DoThat
        End If
    End Sub
End Class
```

在该示例中，绑定通过传递给 `Bind` 方法的布尔参数进行控制。

`Binder` 将类 `W1` 的事件 `E1` 连接到两个可能的目标之一。控制绑定的逻辑应尽可能简单，因为 `Binder` 的用途就是绑定。如果需要大量逻辑来控制绑定，则应将逻辑放在其他地方：例如工作者或协调器中。

### 即时绑定器

即时绑定器用于由即时构建器创建的对象。与即时构建器类似，即时绑定器通过通知被激活。即时构建和绑定的典型用途是与使用即时工作者的协调器配合，这些工作者在请求特定操作时动态创建，如图 10-46 所示。

**JitBuilder**

2. 构建工作者

1. 执行操作

**协调器**

3. 绑定工作者

**JitBinder**

M14

**工作者**



**图 10-46.** *使用事件通知激活即时绑定器* 在此示例中，协调器使用一个在接收到 `DoSomething` 信号时即时创建的工作器。协调器首先向即时构建器触发一个事件以创建工作器，然后向即时绑定器触发一个事件以将工作器连接到协调器。一旦两者连接，协调器就可以向工作器触发 `M1` 信号。图 10-47 显示了该系统的耦合图。

`Coordinator`

`JitBuilder`

`JitBinder`

`vT`

`vT`

`Worker`

`vT`

**图 10-47.** *具有即时构建器和绑定器的系统的耦合图* 使用这种设计，`Coordinator` 和 `Worker` 类彼此完全解耦，而 `Builder` 和 `Binder` 则与 `Coordinator` 和 `Worker` 类都耦合。

### 即时绑定示例

作为即时绑定的一个实际示例，我将重新实现本章前面“并发工作器”部分中给出的*并发工作器*示例，但这次我将使用即时构建器和即时绑定器。

简要回顾一下并发工作器示例：你有一个系统，其中工作器使用协调器来管理一组从属的并发工作器，如图 10-48 所示。当系统接收到 `ProcessRequest` 信号时，它会使用一个即时创建的工作器异步处理该信号。

目标是实现该系统，同时不引入图中所示的三个类之间的任何耦合。即时构建器和绑定器使你能够实现这一目标，从而产生如图 10-49 所示的耦合。

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 10 章 ■ 功能角色

**419**

`ProcessRequest`

`WorkerRequestDispatcher`

异步信号

`n`

`Ru`

`Process`

`Coordinator`

`WorkerRequestHandler`

**图 10-48.** *使用并发从属工作器处理请求的系统* `WorkerRequestDispatcher`

`JitBuilder`

`Coordinator`

`JitBinder`

`vT`

`vT`

`vT`

`WorkerRequestHandler`

**图 10-49.** *使用构建器和绑定器的系统耦合图* 该系统还使用了一个常规的构建器和绑定器（图中未显示）来创建那些非即时添加的部件，例如 `Coordinator` 和 `WorkerRequestHandler`。系统中有了构建器和绑定器，你就可以从 `WorkerRequestDispatcher` 中移除实例化 `Coordinator` 的逻辑。当 `Coordinator` 接收到 `Run` 信号时，它会触发两个事件：第一个事件发送给即时构建器，用于实例化一个新的从属工作器；第二个事件发送给即时绑定器，用于将工作器绑定到协调器。清单 10-40 和清单 10-41 展示了该调度工作器的 C# 和 VB .NET 实现。

**清单 10-40.** *顶层调度工作器的 C# 实现*

```
public class WorkerRequestDispatcher
{
    public void ProcessRequest()
    {
        FireProcessRequest();
    }

    public void Stop()
    {
        FireStop();
    }

    public void RequestCompletedHandler()
    {
        FireRequestCompleted();
    }

    public delegate void EventProcessRequest();
    public event EventProcessRequest OnProcessRequest;

    void FireProcessRequest()
    {
        if (OnProcessRequest != null)
            OnProcessRequest();
    }

    public delegate void EventRequestCompleted();
    public event EventRequestCompleted OnRequestCompleted;

    public void FireRequestCompleted()
    {
        if (OnRequestCompleted == null) return;
        OnRequestCompleted();
    }

    public delegate void EventStop();
    public event EventStop OnStop;

    public void FireStop()
    {
        if (OnStop == null) return;
        OnStop();
    }
}
```

**清单 10-41.** *顶层调度工作器的 VB .NET 实现*

```
Public Class WorkerRequestDispatcher
    Public Sub ProcessRequest()
        FireProcessRequest()
    End Sub

    Public Sub [Stop]()
        FireStop()
    End Sub

    Public Sub RequestCompletedHandler()
        FireRequestCompleted()
    End Sub

    Public Event OnProcessRequest()

    Sub FireProcessRequest()
        RaiseEvent OnProcessRequest()
    End Sub

    Public Event OnRequestCompleted()

    Sub FireRequestCompleted()
        RaiseEvent OnRequestCompleted()
    End Sub
End Class
```

[www.it-ebooks.info](http://www.it-ebooks.info/)



