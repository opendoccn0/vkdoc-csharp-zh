# 第 10 章 ■ 功能角色

**359**

## 协调器

协调器背后的思想在软件系统中并非新概念。在设计模式文献中，存在多种名称用于描述行为类似于协调器的类：处理器、转发器、中介器、适配器、调度器、外观、联络器等。就本章而言，协调器在内部如何通过类和设计模式实现并不重要。协调器在生命周期中有一个特定目标：*协调*分配给它的一个或多个工作器的行为。

它们通过两种方式实现这一目标：处理工作器触发的事件，以及调用工作器执行作为更广泛任务一部分的详细操作。

### 什么是协调器？

协调器就像小公司部门中的经理。它们处理许多基础设施细节，例如调度、资源分配和资源协调。通过让协调器承担这些任务，工作器可以更好地专注于它们必须实现的业务逻辑。协调任务本身可能被视为一种业务规则或元规则。

在分布式系统中，协调器完成类似于 JEDI 中调度服务器（DS）的任务，但它们还包含特定于其所管理工作器的协调逻辑，因此是特定于应用程序的。协调器与 JEDI DS 在范围上存在差异。后者旨在控制分布式系统中节点上的事件。协调器用于控制一个狭窄的工作器组，这些工作器可能与协调器位于同一地址空间，也可能不在。

协调器的目的是通过卸载那些并非严格属于工作器主要任务的工作，来降低工作器的复杂性。一个协调器控制分配给它的一个或多个工作器。它通过使用事件或直接方法调用与工作器交互来实现控制。图 10-12 展示了两种典型的协调器用法。

**<<Coordinator>>**

**<<Coordinator>>**

多个工作器

**<<Worker>>**

**图 10-12.** *协调器可以控制一个或多个工作器。*

连接协调器和工作器的线条并不意味着 UML 意义上的关系或关联。协调器可以被分配仅处理一个工作器这一事实，其重要性可能并非显而易见。毕竟，如果外部系统只需要与单个工作器交互，为什么还要引入中间人？除了如前几节所述对管理线程细节有用之外，另一个原因是工作器可能公开一组低级操作，这些操作只有在组合在一起时才对系统有用。然后，`Coordinator` 可以被赋予在正确的时间以正确的顺序调用这些低级操作以实现所需结果的责任。这样，外部系统就可以调用 `Coordinator` 中的高级方法，而无需处理与底层 `Worker` 相关的所有低级细节。

协调器通常用于控制多个工作器。在 `Coordinator` 的监督下，工作器可以协作执行一项重要任务。`Coordinator` 处理所有与线程相关的逻辑，这在被管理工作器需要并发运行时是必要的。工作器使用同步方法实现，这使得它们易于单独测试。正是 `Coordinator` 像乐队指挥一样将整体组合在一起，让奇迹发生。

### 协调器团队

当使用协调器作为工作器组的前端或外观时，你可以将每个协调器-工作器组视为系统的一个功能*团队*，就像业务中的项目团队一样。每个 `Coordinator` 负责其自己的工作器，每个团队实现系统需求的一个重要子集。然后，你可以将整个系统视为一个由团队组成的集合，每个团队由一个 `Coordinator` 领导，如图 10-13 所示。

Coordinator

Coordinator

Worker Team

Worker Team

Coordinator

Coordinator

Worker Team

Worker Team

**图 10-13.** *将系统视为一个由 Coordinator 团队组成的网络* 在图 10-13 中，虚线灰色框是团队边界，而非打包边界。协调器通常与其下属工作器部署在同一组件中。团队之间的箭头代表事件通知流量。一个团队中的工作器只允许与同一团队中的协作者或本地 `Coordinator` 通信。工作器仅使用事件通知进行通信，因此工作器不与其他团队成员耦合。工作器不能直接与其他团队通信。只有协调器被允许与其他团队通信，并且它们通过事件通知进行通信。使用通知将所有内容连接在一起，使团队彼此解耦。本章后面描述的独立 `Binder` 对象可以处理将团队连接在一起的任务。

使用协调器团队方法，你可以使用模拟其他团队功能的专用测试夹具，单独开发和测试每个团队。你可以进一步采用团队方法，从简单团队构建超级团队。使用业务隐喻，超级团队大致相当于大公司中的一个部门。每个超级团队同样可以使用专用测试夹具进行测试。你可以将某些软件系统设计为团队层次结构，其中最高级别的团队包括系统中的所有团队。

### 关键协调任务

协调软件工作器在某种程度上类似于协调人员的问题。这个世界上每个人都与众不同，因此你如何管理下属员工取决于几个因素，包括他们的专业知识、与他人合作的意愿、沟通技巧、独立工作的能力等。软件协调器面临类似的管理问题，并且协调器通常处理属于以下类别的任务：

- 管理线程问题
- 管理工作器团队
- 调解工作器之间的通信
- 调解协调器团队之间的通信
- 管理工作器组之间的状态

在前面的工作器示例中，我已经对前两个类别提供了一些描述，但我将在以下各节中重申并深化讨论。



#### 管理线程问题

当需要工作线程并发执行操作时，线程逻辑会引入大量复杂性。在许多情况下，你可以将线程代码从`Worker`中移除，并将其迁移到协调器中。通过这种方式，你可以将所有工作方法实现为同步方法，从而更轻松地设计和测试`Worker`。控制工作线程的协调器还可以在特定操作需要时同步多个工作线程。这样每个工作线程就能专注于自身任务，无需关心其结果如何以及何时会与同组其他工作线程的结果一起使用。

协调器通常使用两种类型的异步交互方式与下属进行通信：盲交互和透明交互。在这两种情况下，所涉及的工作线程都不会感知到线程问题。同样在这两种情况下，`Coordinator`都会为每个工作线程创建一个运行线程。在盲交互中，无需进一步操作，因为工作线程不提供反馈。而在透明交互中，工作线程会提供反馈。通过方法调用传递的通知会在工作线程上接收。在处理这些通知时，`Coordinator`可能需要向系统的其他部分或同组的其他工作线程触发事件。`Coordinator`通常需要逻辑来在发送通知前与其他线程同步。最常见的情况是需要与 UI 线程同步。

回到并发工作线程的示例，图 10-10 展示了一种实现方式。

同步并发工作线程是另一个相当常见的需求。假设一个协调器需要管理两个工作线程作为一组。图 10-14 展示了该系统的类图。

使用`BuilderBinder`类来实例化这些类并将它们绑定在一起。`Coordinator`和工作线程仅通过事件通知进行交互，这些通知以无类型对象调用的形式传递。因此，`Coordinator`和`Worker`类完全解耦，可以独立开发、测试和部署。

假设该组在`Coordinator`级别暴露了一个`DoSomething`方法。为了实现该方法，`Coordinator`必须并发运行`Worker1.Method1`和`Worker2.Method1`。一旦这两个方法都完成，`Worker2.Method2`必须同步运行。图 10-15 中的图表展示了这些交互。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**362**

第 10 章 ■ 功能角色

**BuilderBinder**

+Build()

+Bind()

协调器

工作线程 1

工作线程 2

**Coordinator**

**Worker1**

**Worker2**

+DoSomething()

+Method1()

+Method1()

+Method2()

**图 10-14.** *同步两个工作线程的协调器*

协调器

线程

Worker1

Worker2

DoSomething()

Create()

Method1()

Start(worker1.Method1)

Create()

Method1()

Start(worker2.Method1)

等待工作线程()

Message1()

**图 10-15.** *使用协调器并发运行工作线程*

`Coordinator`通过事件通知管理工作线程，因此`Coordinator`类与`Worker`类没有任何耦合。在运行时，`Binder`向`Coordinator`提供需要运行的工作线程方法的引用。然后`Coordinator`通过`Thread.Start`调用直接或间接调用这些方法。`Coordinator`不知道正在调用哪些对象或方法。

清单 10-9 和清单 10-10 展示了完整系统的 C#和 VB .NET 实现。

**清单 10-9.** *协调器组的 C#实现*

```
public class BuilderBinder
{
    public Coordinator coordinator;
    public Worker1 worker1;
    public Worker2 worker2;

    public void Build()
    {
        coordinator = new Coordinator();
        worker1 = new Worker1();
        worker2 = new Worker2();
    }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 10 章 ■ 功能角色

**363**

```
    public void Bind()
    {
        coordinator.OnWorker1Method1 =
            new Coordinator.Method1Handler(worker1.Method1);
        coordinator.OnWorker2Method1 =
            new Coordinator.Method1Handler(worker2.Method1);
        coordinator.OnWorker2Method2 +=
```



```csharp
new Coordinator.Method2Handler(worker2.Method2);
```

```csharp
public class Coordinator
{
    Thread threadWorker1, threadWorker2;

    public void DoSomething()
    {
        threadWorker1 = new Thread(new ThreadStart(OnWorker1Method1));
        threadWorker2 = new Thread(new ThreadStart(OnWorker2Method1));
        threadWorker1.Start();
        threadWorker2.Start();
        threadWorker1.Join();
        threadWorker2.Join();
        FireWorker2Method2();
    }

    public delegate void Method1Handler();
    public Method1Handler OnWorker1Method1;
    public Method1Handler OnWorker2Method1;

    public delegate void Method2Handler();
    public event Method2Handler OnWorker2Method2;

    void FireWorker2Method2()
    {
        if (OnWorker2Method2 != null)
            OnWorker2Method2();
    }
}

public class Worker1
{
    public void Method1() { /*...*/ }
}

public class Worker2
{
    public void Method1() { /*...*/ }
    public void Method2() { /*...*/ }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**364**

第 10 章 ■ 功能角色

**清单 10-10.** *协调者团队的 VB .NET 实现*

```vbnet
Public Class BuilderBinder
    Public coordinator As Coordinator
    Public worker1 As Worker1
    Public worker2 As Worker2

    Public Sub Build()
        coordinator = New Coordinator
        worker1 = New Worker1
        worker2 = New Worker2
    End Sub

    Public Sub Bind()
        coordinator.OnWorker1Method1 = AddressOf worker1.Method1
        coordinator.OnWorker2Method1 = AddressOf worker2.Method1
        AddHandler coordinator.OnWorker2Method2, AddressOf worker2.Method2
    End Sub
End Class

Public Class Coordinator
    Private threadWorker1, threadWorker2 As Thread

    Public Sub DoSomething()
        threadWorker1 = New Thread(OnWorker1Method1)
        threadWorker2 = New Thread(OnWorker2Method1)
        threadWorker1.Start()
        threadWorker2.Start()
        threadWorker1.Join()
        threadWorker2.Join()
        FireWorker2Method2()
    End Sub

    Public OnWorker1Method1 As ThreadStart
    Public OnWorker2Method1 As ThreadStart
    Public Event OnWorker2Method2()

    Sub FireWorker2Method2()
        RaiseEvent OnWorker2Method2()
    End Sub
End Class

Public Class Worker1
    Public Sub Method1()
        '...
    End Sub
End Class
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 10 章 ■ 功能角色

**365**

```vbnet
Public Class Worker2
    Public Sub Method1()
        '...
    End Sub

    Public Sub Method2()
        '...
    End Sub
End Class
```

通过将所有工作线程同步逻辑都放在`Coordinator`中，工作线程变得简单，且具有很高的内聚性。该设计在`Coordinator`和`Worker`类之间没有引入耦合。在运行时，`Coordinator`实例与两个`Worker`实例之间存在签名耦合。你可以不加修改地使用`Coordinator`来控制完全不同类型的工作线程。图 10-16 展示了该系统的耦合图。

**协调者**

vTu

**构建器绑定器**

**工作线程 1**

vTu

vTu

**工作线程 2**

**图 10-16.** *系统的耦合图*

#### 利用多个工作线程实现目标

使用协调者来管理各个工作线程，可以在各个工作线程互不知晓的情况下实现它们的协作。将任务拆分为由不同工作线程处理的子任务，通常是一种有效的设计策略，因为每个工作线程更简单，更易于开发和测试。

当`Coordinator`将多个工作线程作为一个团队使用时，对`Coordinator`的一个高级命令通常会转化为一系列对工作线程的低级命令，如图 10-17 所示。

任意数量的工作线程都可以组成一个团队。`Coordinator`负责在正确的时间调用正确的`Worker`方法。`Coordinator`还对`Worker`调用在哪个线程上执行拥有完全控制权。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**366**

第 10 章 ■ 功能角色

协调者

工作线程 1

工作线程 2

高级命令()

命令 1()

命令 2()

命令 3()

**图 10-17.** *工作线程协作以支持复杂任务*

#### 调解工作线程间的通信

当工作线程协作以实现目标时，某些工作线程可能需要直接向其他工作线程触发事件。例如，假设一个系统有两个工作线程 A 和 B，并且 A 需要 B 提供的服务。当 B 提供的服务不是单个操作，而是一系列更细粒度的操作`M1`、`M2`和`M3`时，问题就出现了。为了获得期望的结果，A 必须按特定顺序调用这三个方法。假设工作线程 A 使用信号`N1`来请求 B 的服务，你会遇到一个问题：你不能直接将`N1`绑定到 B，因为 B 没有暴露一个提供所需完整服务的单一方法，如图 10-18 所示。

**工作线程 A**

**工作线程 B**

M1

N1

M2

?

M3

**图 10-18.** *不兼容的工作线程*

你的第一反应可能是修改 A，使其触发三个独立的事件，然后你可以将这些事件路由到 B 的各个方法。这里的问题在于，你正在更改一个工作线程以适应另一个工作线程的结构。如果以后你更改了 B，可能也需要更改 A。你应该*尝试*将工作线程设计为执行特定任务或一组业务规则，而无需担心系统其余部分的结构。其理念是，工作线程是业务逻辑特定领域的专家。

解决工作线程交互问题的一种方法可以使用事件多播。如果`N1`支持多播，你可以将`N1`连接到 B 的三个独立方法：`M1`、`M2`和`M3`。虽然这种方法很有趣，但它也有缺点。首先，你依赖于`N1`是一个多播信号。并非所有组件或信号都支持多播。此外，期望返回结果（例如 B 提供的服务的结果）的通知通常不使用多播，因为协调多个结果可能很困难。另一个问题是，为了满足 A 的请求，B 必须按非常特定的顺序执行三个方法。并非所有语言或组件模型都支持保证通知传递顺序的内置多播。一种适用于所有语言且不依赖多播的解决方案是使用协调者作为中介，如图 10-19 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 10 章 ■ 功能角色

**367**

工作线程 A

协调者

工作线程 B

N1()

N1()

N1()

N1()

**图 10-19.** *使用协调者作为工作线程之间的中介*

工作线程 A 将单个通知`N1`发送给`Coordinator`，由`Coordinator`负责向工作线程 B 发出三个独立的请求。`Coordinator`的存在不仅简化了工作线程 A，还保护工作线程 A 免受工作线程 B 变更的影响。例如，如果后来方法`M1`被拆分为两个更小的方法`M1A`和`M1B`，则需要更改`Coordinator`，但不需要更改工作线程 A。更改协调者比更改工作线程更好吗？有可能，因为协调者通常比工作线程更简单，更容易识别需要更改的代码，并降低意外更改主要包含在工作线程中的业务逻辑的可能性。

#### 管理工作线程组的状态

许多系统被设计为状态机：系统对事件的响应方式取决于系统所处的状态。当一个系统有多个工作线程时，一个重要的问题是：谁来管理状态？一种解决方案是使用包含状态机的协调者。`Coordinator`可能以状态依赖的方式连接下属工作线程，或以状态依赖的方式调用工作线程。`Coordinator`可能根据系统状态向其团队中添加或移除下属工作线程。使用协调者来管理状态，使得工作线程可以忽略系统的状态驱动设计，从而更好地专注于支持其业务功能。

##### 示例：管理应用程序的生命周期状态



作为状态管理的一个具体示例，我们来考虑典型应用程序的生命周期。当用户运行应用程序时，通常会涉及多个状态。这些状态可以由一个我称之为 `LifecycleCoordinator` 的协调器来管理。生命周期状态如下：

- *启动中*：应用程序加载、初始化并呈现其主用户界面。
- *运行中*：应用程序执行其主要功能。
- *关闭中*：应用程序关闭并退出。

每个状态都有子状态。根据子状态的复杂程度，你可能会决定使用专门的状态协调器来实现每个主要状态，例如 `StartupCoordinator`、`RunCoordinator` 和 `ShutdownCoordinator`。然后，主 `LifecycleCoordinator` 通过实例化其中一个状态协调器来切换状态。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**368**

第 10 章 ■ 功能角色

**示例 1：使用单个 LifecycleCoordinator**

一个单一的 `LifecycleCoordinator` 可以管理不太复杂的应用程序。对于第一个示例，我假设系统有一个简单的启动过程，没有用户界面。启动完成后，用户界面变为可见。当用户关闭应用程序时，系统切换到关闭状态，在此期间用户命令被忽略，用户界面被销毁。图 10-20 显示了该系统的状态机图。

用户运行应用

应用已初始化

用户关闭应用

启动中

运行中

关闭中

**图 10-20.** *LifecycleCoordinator 状态机图* 图 10-21 显示了系统的类图。

**LifecycleCoordinator**

**BuilderBinder**

`builderBinder`

`formMain`

**FormMain**

`+Main()`

`+Build()`

`+Run()`

`+Bind()`

**图 10-21.** *系统的类图*

清单 10-11 和清单 10-12 展示了 C# 和 VB .NET 的实现。我省略了 `FormMain` 的代码，因为该类是一个带有应用程序用户界面的任意窗体。

**清单 10-11.** *简单 LifecycleCoordinator 系统的 C# 实现*

```
public class LifecycleCoordinator
{
    // 应用程序的主入口点
    [STAThread]
    static void Main()
    {
        LifecycleCoordinator coordinator = new LifecycleCoordinator(); coordinator.Run(); // 此调用完成后应用退出
    }

    enum LifecycleState {StartingUp, Running, ShuttingDown};
    LifecycleState state;
    BuilderBinder builderBinder = BuilderBinder.Singleton;

    public void Run()
    {
        state = LifecycleState.StartingUp;
        // 构建并绑定所有顶层对象
        builderBinder.Build();
        builderBinder.Bind();
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 10 章 ■ 功能角色

**369**

```
        // 监听应用关闭事件
        builderBinder.formMain.Closing += new CancelEventHandler(formMain Closing);
        // 运行系统
        state = LifecycleState.Running;
        Application.Run(builderBinder.formMain);
    }

    private void formMain Closing(object sender,
        System.ComponentModel.CancelEventArgs e)
    {
        // 用户正在关闭应用的主窗体
        state = LifecycleState.ShuttingDown;
        // 在关闭期间禁用用户界面
        builderBinder.formMain.Visible = false;
    }

    public void HandleWorkerEvent()
    {
        // 除非处于运行状态，否则忽略工作事件
        if (state == LifecycleState.StartingUp) return;
        if (state == LifecycleState.ShuttingDown) return;
        // 处理事件...
    }
}

public class BuilderBinder
{
    static BuilderBinder singleton;
    static public BuilderBinder Singleton
    {
        get
        {
            if (singleton == null)
                singleton = new BuilderBinder();
            return singleton;
        }
    }

    public FormMain formMain;
    // 私有构造函数，强制通过 Singleton 属性访问 private BuilderBinder() { }

    public void Build()
    {
        // 创建所有顶层对象
        formMain = new FormMain();
    }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**370**

第 10 章 ■ 功能角色

```
    public void Bind()
    {
        // 连接所有顶层对象
    }
}
```

**清单 10-12.** *简单 LifecycleCoordinator 系统的 VB .NET 实现*

```
Public Class LifecycleCoordinator
    ' 应用程序的主入口点
    Shared Sub Main()
```


`Dim coordinator As New LifecycleCoordinator`

`coordinator.Run()` ' 此调用完成时应用程序退出

`End Sub`

```
Enum LifecycleState
    StartingUp
    Running
    ShuttingDown
End Enum
```

`Private state As LifecycleState`

`Private builderBinder As BuilderBinder = BuilderBinder.Singleton`

`Public Sub Run()`

`state = LifecycleState.StartingUp`

' 构建并绑定所有顶层对象

`builderBinder.Build()`

`builderBinder.Bind()`

' 监听应用程序关闭事件

`AddHandler builderBinder.formMain.Closing, AddressOf formMainClosing`

' 运行系统

`state = LifecycleState.Running`

`Application.Run(builderBinder.formMain)`

`End Sub`

`Private Sub formMainClosing(ByVal sender As Object, ByVal e As System.ComponentModel.CancelEventArgs)`

' 用户正在关闭应用程序的主窗体

`state = LifecycleState.ShuttingDown`

' 关闭期间禁用用户界面

`builderBinder.formMain.Visible = False`

`End Sub`

`Public Sub HandleWorkerEvent()`

' 除非处于运行状态，否则忽略工作事件

`If state = LifecycleState.StartingUp Then Return`

`If state = LifecycleState.ShuttingDown Then Return`

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 10 章 ■ 功能角色

**371**

' 处理事件...

`End Sub`

`End Class`

`Public Class BuilderBinder`

`Private Shared singleton As BuilderBinder`

`Public Shared ReadOnly Property Singleton() As BuilderBinder`
    `Get`
        `If singleton Is Nothing Then`
            `singleton = New BuilderBinder`
        `End If`
        `Return singleton`
    `End Get`
`End Property`

`Public formMain As FormMain`

' 私有构造函数，强制通过 Singleton 属性访问
`Private Sub New()`
`End Sub`

`Public Sub Build()`
    ' 创建所有顶层对象
    `formMain = New FormMain`
`End Sub`

`Public Sub Bind()`
    ' 连接所有顶层对象
`End Sub`

`End Class`

应用程序的主入口点是 `LifecycleCoordinator.Main` 方法。当此方法返回时，操作系统会卸载应用程序。`Main` 方法仅创建一个 `Coordinator` 实例并调用 `Run` 方法。`Coordinator` 使用一个实现为单例类的 `BuilderBinder` 来创建并绑定系统的所有重要部分。关于构建器和绑定器的更多细节将在本章后续部分介绍。

`LifecycleCoordinator` 类除了设置生命周期状态并确保系统不会尝试在当前状态下执行不允许的操作之外，并没有做太多事情。例如，当用户尝试关闭应用程序的主窗体时，`Coordinator` 会立即隐藏该窗体，从而有效阻止用户进一步与 UI 交互。关闭应用程序可能需要很长时间，一旦关闭阶段开始，你就不希望用户再输入任何命令。

**示例 2：使用带有独立状态协调器的 LifecycleCoordinator** 许多应用程序比上一节描述的应用程序要复杂得多。

在下一个示例中，我将展示一个相当复杂的应用程序如何从 `LifecycleCoordinator` 的状态管理中受益。每个生命周期状态都与一个独立的专用协调器相关联。应用程序在主窗体加载时显示一个启动画面。启动画面包含一个

[www.it-ebooks.info](http://www.it-ebooks.info/)

![图片 6](img/index-375_1.png)

**372**

第 10 章 ■ 功能角色

消息区域和一个进度条，用于向用户提供关于加载过程的初始反馈。启动画面如图 10-22 所示。

**图 10-22.** *示例中使用的启动画面* 该设计使用了一个主 `LifecycleCoordinator`，它又使用三个独立的协调器来管理 `Startup`、`Running` 和 `Shutdown` 状态的细节。系统的耦合图如图 10-23 所示。

**FormSplash**

**StartupCoordinator**

`+UpdateProgress()`

`+Run()`

vT

vT

**BuilderBinder**

**LifecycleCoordinator**

**RunCoordinator**

vT

vT

`+BuildBasicUi()`

`+Main()`

`+BindInfrastructure()`

`+Run()`

`+Run()`

`+BuildRemainderOfApp()`

vT

vT

**FormMain**

**ShutdownCoordinator**

`+UpdateProgress()`

`+Run()`

`+StatusBarMessage()`

**图 10-23.** *系统的耦合图*



###### 启动状态子状态

`Startup` 状态包含三个子状态：`NoUi`、`Splash` 和 `NormalUi`。系统首次启动时，没有可用的 UI，因此无法向用户提供任何反馈。启动画面是一个非常简单的窗体，其设置时间可以忽略不计，几乎会立即显示。你可以利用该画面在初始化阶段的剩余时间内显示反馈。随后会加载一个骨架 UI，它由一个带有状态栏的简单窗体组成，用于显示文本和进度反馈。该窗体是应用程序的主窗体，但可能尚未包含所有最终的 UI 元素，例如菜单、工具栏和其他内容。如果这些元素需要较长时间才能设置完成，它们可能会在稍后加载。一旦骨架 UI 加载完毕，启动画面就会被移除，反馈消息会发送到新的 UI。在本示例中，为了保持代码简洁，`Running` 和 `ShutDown` 状态的状态协调器不包含任何子状态。

`代码清单 10-13` 和 `代码清单 10-14` 展示了 C# 和 VB .NET 的实现。

**代码清单 10-13.** *使用独立生命周期状态协调器的 C# 实现*

```csharp
public class LifecycleCoordinator
{
    // 应用程序的主入口点
    [STAThread]
    static void Main()
    {
        LifecycleCoordinator coordinator = new LifecycleCoordinator();
        coordinator.Start(); // 此调用完成后应用程序退出
    }

    enum LifecycleState {StartingUp, Running, ShuttingDown};
    LifecycleState state;

    // 快捷属性
    BuilderBinder BuilderBinder
    {
        get {return BuilderBinder.Singleton;}
    }

    public void Start()
    {
        StartupSystem();
        RunSystem(); // 此调用完成后应用程序退出
    }

    void StartupSystem()
    {
        state = LifecycleState.StartingUp;
        BuilderBinder.startup.Run();
    }

    void RunSystem()
    {
        state = LifecycleState.Running;
        BuilderBinder.running.OnExiting +=
            new RunCoordinator.ExitingHandler(ShutDownSystem);
        BuilderBinder.running.Run(); // 此调用完成后应用程序退出
    }

    void ShutDownSystem()
    {
        state = LifecycleState.ShuttingDown;
        BuilderBinder.shutdown.Run();
    }

    public void HandleWorkerEvent()
    {
        // 除非处于 Running 状态，否则忽略工作事件
        if (state == LifecycleState.StartingUp) return;
        if (state == LifecycleState.ShuttingDown) return;
        // 处理事件...
    }
}
```

```csharp
public class BuilderBinder
{
    static BuilderBinder singleton;
    static public BuilderBinder Singleton
    {
        get
        {
            if (singleton == null)
                singleton = new BuilderBinder();
            return singleton;
        }
    }

    public FormSplash formSplash = new FormSplash();

    // 生命周期状态协调器
    public StartupCoordinator startup = new StartupCoordinator();
    public RunCoordinator running = new RunCoordinator();
    public ShutdownCoordinator shutdown = new ShutdownCoordinator();

    // 应用程序的主窗体
    public FormMain formMain;

    // 私有构造函数，强制通过 Singleton 属性访问
    private BuilderBinder() { }

    public void BuildBasicUi()
    {
        // 创建所有顶层对象
        formMain = new FormMain();
    }

    public void BuildInfrastructure()
    {
        int progress = 20;
        for (int i = 0; i < 5; i++)
        {
            // 模拟一个耗时的加载过程...
            System.Threading.Thread.Sleep(1000);
            // 提供完成反馈
            FireProgressChangedHandler(progress);
            progress+= 20;
        }
    }

    public void BuildRemainderOfApp()
    {
        for (int i = 1; i <= 10; i++)
        {
            // 模拟一个耗时操作
            System.Threading.Thread.Sleep(500);
            // 提供进度反馈
            FireProgressChangedHandler(i * 10);
            string message = string.Format("正在加载组件 {0}", i);
            FireProgressChangedHandler(message);
        }
    }

    public void BindInfrastructure()
    {
        // 连接所有基础设施对象
    }

    public void BindUi()
    {
        // 连接所有顶层对象
    }

    public delegate void ProgressChangedHandler(int theValue);
    public event ProgressChangedHandler OnProgressChanged;

    void FireProgressChangedHandler(int theValue)
    {
        if (OnProgressChanged == null) return;
        OnProgressChanged(theValue);
    }
}
```



```csharp
public delegate void ProgressChangedTextHandler(string theText);
public event ProgressChangedTextHandler OnProgressTextChanged;

void FireProgressChangedHandler(string theText)
{
    if (OnProgressTextChanged == null) return;
    OnProgressTextChanged(theText);
}
```

```csharp
public class StartupCoordinator
{
    enum StartupState { NoUi, Splash, NormalUi };
    StartupState state;

    // 快捷属性
    BuilderBinder BuilderBinder
    {
        get { return BuilderBinder.Singleton; }
    }

    // 快捷属性
    FormSplash FormSplash
    {
        get { return BuilderBinder.Singleton.formSplash; }
    }

    // 快捷属性
    FormMain FormMain
    {
        get { return BuilderBinder.Singleton.formMain; }
    }

    public StartupCoordinator()
    {
        state = StartupState.NoUi;
    }

    public void Run()
    {
        FormSplash.Show();
        FormSplash.Update(); // 否则会逐块显示
        state = StartupState.Splash;
        LoadInfrastructure();
        LoadBasicUi();
        LoadRemainderOfApp();
        // 启动完成
        FormMain.StatusBarMessage("就绪");
    }

    void LoadInfrastructure()
    {
        BuilderBinder.OnProgressChanged +=
            new BuilderBinder.ProgressChangedHandler(builderBinder_OnProgressChanged);
        BuilderBinder.OnProgressTextChanged +=
            new BuilderBinder.ProgressChangedTextHandler(
                builderBinder_OnProgressTextChanged);
        BuilderBinder.BuildInfrastructure();
    }

    // 在屏幕上显示一个基础 UI 框架
    void LoadBasicUi()
    {
        BuilderBinder.BuildBasicUi();
        FormMain.Show();
        FormMain.Update();
        // 主 UI 已显示：隐藏启动画面
        state = StartupState.NormalUi;
        FormSplash.Hide();
    }

    void LoadRemainderOfApp()
    {
        BuilderBinder.BuildRemainderOfApp();
    }

    delegate void ValueHandler(int theValue);
    delegate void TextHandler(string theText);

    // 事件处理程序可在后台线程上调用
    private void builderBinder_OnProgressChanged(int theValue)
    {
        ValueHandler handler = null;
        if (state == StartupState.Splash)
            // 更新 formSplash
            handler = new ValueHandler(FormSplash.UpdateProgress);
        else if (state == StartupState.NormalUi)
            // 更新 formMain
            handler = new ValueHandler(FormMain.UpdateProgress);
        else return;

        // 在 UI 线程上更新屏幕
        FormSplash.Invoke(handler, new object[] { theValue });
    }

    // 事件处理程序可在后台线程上调用
    private void builderBinder_OnProgressTextChanged(string theText)
    {
        // 仅当主 UI 已显示在屏幕上时，
        // 才处理文本进度更新
        if (state != StartupState.NormalUi) return;

        // 在 UI 线程上更新 formMain
        TextHandler handler = new TextHandler(FormMain.StatusBarMessage);
        FormMain.Invoke(handler, new object[] { theText });
    }
}
```

```csharp
public class RunCoordinator
{
    // 快捷属性
    BuilderBinder BuilderBinder
    {
        get { return BuilderBinder.Singleton; }
    }

    public void Run()
    {
        BuilderBinder.formMain.Closing +=
            new CancelEventHandler(formMain_Closing);
        // 此调用完成后，应用程序退出
        Application.Run(BuilderBinder.formMain);
    }

    private void formMain_Closing(object sender,
        System.ComponentModel.CancelEventArgs e)
    {
        // 若要阻止应用程序关闭，请执行以下操作：
        // e.Cancel = true;
        // return;
        // 让应用程序关闭
        FireExiting();
    }

    public void HandleTopLevelEvents()
    {
        // 处理系统正常运行期间发生的顶层事件...
    }

    public delegate void ExitingHandler();
    public event ExitingHandler OnExiting;

    void FireExiting()
    {
        if (OnExiting == null) return;
        OnExiting();
    }
}
```

```csharp
public class ShutdownCoordinator
{
    public void Run()
    {
        // 关闭期间禁用用户界面
        if (BuilderBinder.Singleton.formMain != null)
            BuilderBinder.Singleton.formMain.Visible = false;
    }
}
```

**清单 10-14.** *使用独立生命周期状态协调器的 VB .NET 实现*

```vb
Public Class LifecycleCoordinator
    '应用程序的主入口点
    Shared Sub Main()
        Dim coordinator As New LifecycleCoordinator
        coordinator.Start() ' 此调用完成后，应用程序退出
    End Sub

    Enum LifecycleState
        StartingUp
        Running
        ShuttingDown
    End Enum
```



[www.it-ebooks.info](http://www.it-ebooks.info/)

