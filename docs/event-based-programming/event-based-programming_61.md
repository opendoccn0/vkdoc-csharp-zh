# 排版后的文本

为了让`T1`调用`T2`的构造函数，如果有一个独立的对象代表`T1`实例化`T2`，那么它们之间就不会存在耦合。我将这个独立的对象称为`Builder`，系统的耦合图将如图 10-27 所示。

**C1**

**C2**

**T1**

**T2**

`vTu`

`vTu`

**<<Builder>>**

**Figure 10-27.** *使用`Builder`集中耦合*

在图中，`T1`没有调用`T2`的任何方法。如果`T1`直接调用`T2`或通过接口调用`T2`的方法，`C1`仍然会与`C2`存在模糊的类型耦合。你可以通过让`T1`使用无类型对象调用来消除这种残留的类型耦合——换句话说，让`T1`通过方法指针调用`T2`的方法。如果一个独立的对象（`Binder`）初始化这些指针，那么`C1`和`C2`之间的所有类型耦合都将消失。

通过在设计中引入`Builder`，你消除了`C1`和`C2`之间的耦合，但现在`Builder`同时与`C1`和`C2`耦合。这种新的耦合情况比旧的好吗？根据第 1 章的公理 1，答案是肯定的：*类或组件越复杂，它应该越解耦*。我们有理由相信`C1`和`C2`不是简单的组件，因为它们包含两个`Worker`类中的业务逻辑。另一方面，`Builder`可以是一个非常简单的部分，因为它所做的只是创建实例供其他地方使用。图中的`Builder`可能只有清单 10-15 所示的代码（如果用 C#或 Java 等语言实现）。

**Listing 10-15.** *一个简单的`Builder`*

```
public class Builder
{
    public T1 t1;
    public T2 t2;

    public void Build()
    {
        t1 = new T1();
        t2 = new T2();
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**388**

第 10 章 ■ 功能角色

在许多面向对象语言中，除了使用`new`操作符之外，还有其他创建对象的方式。你可以使用反射来实例化类名在运行时提供的对象，或者通过反序列化从流中获得的字节来构建对象。

清单 10-15 中的`Builder`将创建的对象作为公共字段或属性暴露出来。`Builder`对使用它创建的对象不感兴趣，因此这些对象必须对系统的其余部分可访问。`Builder`的目的可以用一句话概括：*`Builder`承担耦合的负担，将其从复杂部分中移除。*

`Builder`本质上是将系统中的耦合转移，使其更多地影响简单对象（`Builder`），而不是复杂对象（`Worker`和`Coordinator`）。

**智能`Builder`**

并非所有系统都设计为以固定方式初始化。在许多情况下，要创建的对象可能取决于系统在特定时间点的状态。当`Builder`能够决定构建哪些对象时，它被称为*智能*`Builder`。在智能`Builder`中，决策逻辑应该简单，因为`Builder`通常用于创建多种类型的对象，因此会引入大量的耦合。再次记住第 1 章的公理 1：*类或组件越复杂，它应该越解耦*。如果智能`Builder`需要大量逻辑来决定创建哪些对象，那么它既复杂又高度耦合，违背了`Builder`的目的。如果逻辑复杂，它需要被封装在一个独立的对象中。这个新对象将是一个`Worker`或`Coordinator`，具体取决于实现的细节。

作为智能`Builder`的一个实际例子，考虑一个两层分布式系统，其中客户端通过互联网连接到服务器层。该系统有两种操作模式。如果快速连接可用，则使用丰富的用户界面。如果快速连接不可用，系统会回退到较慢的连接并使用更简单的用户界面。`Builder`的决策基于一个布尔变量，我将其称为`IsFastConnectionAvailable`。`Builder`获取该布尔值有三种常见方式：

- 作为启动时调用的`Builder`方法中的参数
- 通过触发事件来检索该值
- 通过调用`Builder`创建的对象之一的方法

清单 10-16 和清单 10-17 展示了`Builder`的 C#和 VB .NET 简单实现。

**Listing 10-16.** *智能`Builder`的 C#示例*

```
public class SmartBuilder
{
    public WorkerUiRich workerUiRich;
    public WorkerUiPlain workerUiPlain;

    public void Build(bool isFastConnectionAvailable)
    {
        if (isFastConnectionAvailable)
            workerUiRich = new WorkerUiRich();
        else
            workerUiPlain = new WorkerUiPlain();
    }
}
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

第 10 章 ■ 功能角色

**389**

**Listing 10-17.** *智能`Builder`的 VB .NET 示例*

```
Public Class SmartBuilder
    Public workerUiRich As WorkerUiRich
    Public workerUiPlain As WorkerUiPlain

    Public Sub Build(ByVal isFastConnectionAvailable As Boolean)
        If isFastConnectionAvailable Then
            workerUiRich = New WorkerUiRich
        Else
            workerUiPlain = New WorkerUiPlain
        End If
    End Sub
End Class
```

保持`Builder`尽可能简单非常重要，因为它们可能与系统中的大量类耦合。`Builder`的主要任务是*构建*，而不是对构建什么、何时构建以及为什么构建做出困难的决定。

**后台`Builder`**

大型系统可能需要相当长的时间来加载所有可执行模块并创建初始对象集。在此加载过程中，具有 UI 的程序应向用户显示反馈，使用如“`Coordinator`”部分末尾示例 2 中描述的启动画面。如果不能快速向用户提供反馈，他们可能会倾向于再次尝试启动程序，最终导致多个运行实例。设计复杂系统初始化的一种方法是使用两阶段过程，如图 10-28 所示。

主系统

用户反馈

`Message()`

初始化

在后台线程中运行

`Message()`

**Figure 10-28.** *使用后台线程初始化启动缓慢的系统*

这种方法使用异步盲交互来启动后台构建过程。当系统首次启动时，立即显示初始化反馈，通常使用启动画面。在后台进程进行时，用户界面被构建并显示在屏幕上。当后台初始化完成时，会显示某种完成消息。

你可以在此类系统中使用`Builder`。系统的启动模块在屏幕上显示用户反馈。一个`LifecycleCoordinator`（在“`Coordinator`”部分中描述）在后台线程上运行`Builder`，如图 10-29 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**390**

第 10 章 ■ 功能角色

`StartupCoordinator`

`SplashScreen`

`Run()`

`Show()`

`Thread`

`Create()`

`Builder`

`Builder`在后台线程中运行

`Build()`

`Done()`

`Hide()`

{`Coordinator`在此等待直到`Builder`完成}

**Figure 10-29.** *使用后台`Builder`启动复杂系统*

`Starter`和`Builder`之间的交互是异步且盲的。图 10-29 显示了一个仅提供完成反馈的交互，但`Builder`也可能提供进度反馈。清单 10-18 和清单 10-19 展示了 C#和 VB .NET 的实现。

**Listing 10-18.** *带有后台`Builder`的 C#系统*

```
public class StartupCoordinator
{
    // The main entry point for the application.
    [STAThread]
    static void Main()
    {
```



```csharp
StartupCoordinator starter = new StartupCoordinator();

starter.Run();

}

void Run()

{

Builder builder = Builder.Singleton;

builder.formSplash.Show();

builder.formSplash.Update(); // otherwise form shows up slowly

Thread background = BackgroundBuild();

builder.BuildUi();

background.Join(); // wait for background build to finish

builder.formSplash.Hide();

builder.formMain.Show();

builder.formMain.Update(); // otherwise form shows up slowly RunSystem();

}

Thread BackgroundBuild()

{

ThreadStart entryPoint = new ThreadStart(DoBackgroundBuild); Thread thread = new Thread(entryPoint);

thread.IsBackground = true;

thread.Start();

return thread;

}

void DoBackgroundBuild()

{

Builder.Singleton.BuildInfrastructure();

}

public void RunSystem()

{

System.Windows.Forms.Application.Run(Builder.Singleton.formMain);

}

}

public class Builder

{

static Builder singleton;

static public Builder Singleton

{

get

{

if (singleton == null)

singleton = new Builder();

return singleton;

}

}

public FormSplash formSplash;

public FormMain formMain;

// some arbitrary objects to build

public Worker1 worker1;

public Worker2 worker2;

// private constructor, to force access through Singleton property private Builder()

{

formSplash = new FormSplash();

}

public void BuildInfrastructure()

{

worker1 = new Worker1();

worker2 = new Worker2();

// simulate a lengthy process

System.Threading.Thread.Sleep(5000);

}

public void BuildUi()

{

formMain = new FormMain();

}

}
```

**列表 10-19.** *一个带有后台构建器的 VB .NET 系统*

```vbnet
Public Class StartupCoordinator

Public Shared Sub Main()

Dim starter As New StartupCoordinator

starter.Run()

End Sub

Sub Run()

Dim myBuilder As Builder = Builder.Singleton

myBuilder.formSplash.Show()

myBuilder.formSplash.Update() ' otherwise form shows up slowly Dim background As Thread = BackgroundBuild()

myBuilder.BuildUi()

background.Join() ' wait for background build to finish

myBuilder.formSplash.Hide()

myBuilder.formMain.Show()

myBuilder.formMain.Update() ' otherwise form shows up slowly RunSystem()

End Sub

Function BackgroundBuild() As Thread

Dim bgndThread As New Thread(AddressOf DoBackgroundBuild)

bgndThread.IsBackground = True

bgndThread.Start()

Return bgndThread

End Function

Sub DoBackgroundBuild()

Builder.Singleton.BuildInfrastructure()

End Sub

Sub RunSystem()

System.Windows.Forms.Application.Run(Builder.Singleton.formMain) End Sub

End Class

Public Class Builder

Private Shared singleton As Builder

Shared ReadOnly Property Singleton() As Builder

Get

If singleton Is Nothing Then

singleton = New Builder

End If

Return singleton

End Get

End Property

Public formSplash As FormSplash

Public formMain As FormMain

' some arbitrary objects to build

Public worker1 As Worker1

Public worker2 As Worker2

' private constructor, to force access through Singleton property Private Sub New()

formSplash = New FormSplash

End Sub

Public Sub BuildInfrastructure()

worker1 = New Worker1

worker2 = New Worker2

' simulate a lengthy process

System.Threading.Thread.Sleep(5000)

End Sub

Public Sub BuildUi()

formMain = New FormMain

End Sub

End Class
```

启动画面仅包含静态文本。为了检测后台初始化的结束，协调器使用 `Thread.Join` 等待构建器线程完成。也可以使用事件通知来指示构建器完成，如“协调器”部分末尾的示例所述。

当后台构建器忙碌时，协调器会在主线程上构建主 UI。一旦后台构建器完成，启动画面就会被移除，并显示主 UI。请注意，构建器并不知道其 `BuildInfrastructure` 方法是在后台线程上运行的。



### Builder 对线程一无所知

`Builder` 对线程一无所知。你可以轻松修改设计，让`Builder`在主线程上运行，而无需修改`Builder`本身。系统中唯一了解后台线程的类是`Coordinator`。

某些系统可能需要在后台构建过程中包含进度反馈，例如显示正在加载的每个组件的名称、已使用的内存量、剩余时间等。为了支持进度反馈，`Coordinator`可以通过带有推送反馈的透明异步交互来调用`Builder`。需要记住的是，`Coordinator`中的事件处理器并非在 UI 线程上执行，而是在后台线程上执行。因此，事件处理器在更新用户反馈窗口之前需要与 UI 线程同步。在.NET 环境中，你可以使用`System.Windows.Forms.Control.Invoke`方法来实现同步，如"Coordinators"部分末尾的第二个示例所示。

## JIT Builder

即时（JIT）构建，也称为*懒加载*或延迟加载，用于系统完整初始化耗时过长的场景。其理念不是一次性构建所有运行时对象，而是只构建系统启动所必需的对象。所有其他对象则在需要时*即时*构建。

你需要以不同于普通 Builder 的方式对待 JIT Builder。如果不小心，JIT Builder 可能会在系统中引入大量不必要的耦合。为了理解耦合是如何产生的，假设你有一个非常简单的系统，由一个`Coordinator`团队组成，包含一个协调者和两个下属工作者。由于这些工作者预计需要很长时间构建，且启动时并非立即需要，因此系统采用 JIT 方式构建它们。图 10-30 展示了`Coordinator`团队。

**图 10-30.** *使用 JIT Builder 的 Coordinator 团队*

理想情况下，你希望`Coordinator`与工作者之间不发生耦合。在初始化时，假设只需要存在`Coordinator`，可能是因为它无需任何工作者就能处理某些简单任务。假设`Coordinator`仅在调用`Coordinator.DoSomething`方法时才需要工作者。为了创建工作者，`Coordinator`需要调用 JIT Builder 的服务。由于此 Builder 实例化了两个工作者，因此它也与`Worker`类存在类型耦合，如图 10-31 的耦合图所示。

**图 10-31.** *JIT Builder 与其实例化的类存在静态耦合。*

如果`Coordinator`直接调用 JIT Builder 来构建工作者，那么`Coordinator`将与 Builder 产生类型耦合。由于 Builder 与工作者存在类型耦合，而`Coordinator`又与 Builder 存在类型耦合，因此`Coordinator`将间接与工作者产生类型耦合。为了避免给`Coordinator`增加这种额外的耦合，`Coordinator`必须通过事件通知间接与 JIT Builder 交互。图 10-32 的接线图展示了该系统。

当`Coordinator`的`DoSomething`方法首次被调用时，`Coordinator`向 JIT Builder 触发一个`JitSetup`事件，该 Builder 即时构建两个工作者并将它们绑定到`Coordinator`。后续对`DoSomething`的调用将绕过 JIT Builder，因为系统已经设置完成。一个常规的 Builder 在初始化时创建`Coordinator`和 JIT Builder。

清单 10-20 和清单 10-21 展示了常规 Builder 在 C#和 VB .NET 中的可能实现方式。



### **图 10-32.** *通过事件通知与 JIT 构建器交互*

### **清单 10-20.** *系统常规构建器的 C# 实现*

```csharp
public class Builder
{
    public JitBuilder jitBuilder;
    public Coordinator coordinator;

    public void Build()
    {
        jitBuilder = new JitBuilder();
        coordinator = new Coordinator();
    }

    public void Bind()
    {
        coordinator.OnJitSetup +=
            new Coordinator.EventJitSetup(jitBuilder.BuildBind);
    }
}
```

### **清单 10-21.** *系统常规构建器的 VB .NET 实现*

```vbnet
Public Class Builder
    Public jitBuilder As JitBuilder
    Public coordinator As Coordinator

    Public Sub Build()
        jitBuilder = New JitBuilder
        coordinator = New Coordinator
    End Sub

    Public Sub Bind()
        AddHandler coordinator.OnJitSetup, AddressOf jitBuilder.BuildBind
    End Sub
End Class
```

`Coordinator` 有一个名为 `OnJitSetup` 的事件，该事件连接到 JIT 构建器的 `BuildBind` 方法。当 `Coordinator` 需要实例化两个工作者时，会触发 `OnJitSetup` 事件。

`清单 10-22` 和 `清单 10-23` 展示了 `Coordinator` 的 C# 和 VB .NET 实现。

### **清单 10-22.** *Coordinator 的 C# 实现*

```csharp
public class Coordinator
{
    bool workersInitialized;

    public void DoSomething()
    {
        if (!workersInitialized)
        {
            // 构建并绑定工作者
            FireJitSetup();
            workersInitialized = true;
        }

        // 调用工作者
        FireM1();
        FireM2();
    }

    public delegate void EventJitSetup(Coordinator c);
    public event EventJitSetup OnJitSetup;

    public void FireJitSetup()
    {
        if (OnJitSetup != null)
            OnJitSetup(this);
    }

    public delegate void UniversalHandler();
    public event UniversalHandler OnM1;

    public void FireM1()
    {
        if (OnM1 != null)
            OnM1();
    }

    public event UniversalHandler OnM2;

    public void FireM2()
    {
        if (OnM2 != null)
            OnM2();
    }
}
```

### **清单 10-23.** *Coordinator 的 VB .NET 实现*

```vbnet
Public Class Coordinator
    Private workersInitialized As Boolean

    Public Sub DoSomething()
        If Not workersInitialized Then
            ' 构建并绑定工作者
            FireJitSetup()
            workersInitialized = True
        End If

        ' 调用工作者
        FireM1()
        FireM2()
    End Sub

    Public Event OnJitSetup(ByVal c As Coordinator)

    Public Sub FireJitSetup()
        RaiseEvent OnJitSetup(Me)
    End Sub

    Public Event OnM1()

    Public Sub FireM1()
        RaiseEvent OnM1()
    End Sub

    Public Event OnM2()

    Public Sub FireM2()
        RaiseEvent OnM2()
    End Sub
End Class
```

JIT 构建器也非常简单。它负责将 `Coordinator` 绑定到两个工作者。

`清单 10-24` 和 `清单 10-25` 展示了 C# 和 VB .NET 的实现。

### **清单 10-24.** *JIT 构建器的 C# 实现*

```csharp
public class JitBuilder
{
    Worker1 worker1;
    Worker2 worker2;

    public void BuildBind(Coordinator theCoordinator)
    {
        // 构建
        worker1 = new Worker1();
        worker2 = new Worker2();

        // 绑定
        theCoordinator.OnM1 += new Coordinator.UniversalHandler(worker1.M1);
        theCoordinator.OnM2 += new Coordinator.UniversalHandler(worker2.M2);
    }
}
```

### **清单 10-25.** *JIT 构建器的 VB .NET 实现*

```vbnet
Public Class JitBuilder
    Dim worker1 As Worker1
    Dim worker2 As Worker2

    Public Sub BuildBind(ByVal theCoordinator As Coordinator)
        ' 构建
        worker1 = New Worker1
        worker2 = New Worker2

        ' 绑定
        AddHandler theCoordinator.OnM1, AddressOf worker1.M1
        AddHandler theCoordinator.OnM2, AddressOf worker2.M2
    End Sub
End Class
```

通过使用事件将系统连接在一起，可以避免在最复杂的类（`Coordinator` 和工作者）之间增加耦合，如图 10-33 的耦合图所示。

**Worker2**  
vT  
**JitBuilder**  
vT  
**Builder**  
**Worker2**  
v  
**Coordinator**  
T  
vT  

### **图 10-33.** *示例系统的耦合图*

**绑定器**



