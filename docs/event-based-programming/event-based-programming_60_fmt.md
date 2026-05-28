# 第 10 章 ■ 功能角色

```vb
Private state As LifecycleState

' shortcut property
ReadOnly Property BuilderBinder() As BuilderBinder
    Get
        Return BuilderBinder.Singleton
    End Get
End Property

Public Sub Start()
    StartupSystem()
    RunSystem() ' app exits when this call completes
End Sub

Sub StartupSystem()
    state = LifecycleState.StartingUp
    BuilderBinder.startup.Run()
End Sub

Sub RunSystem()
    state = LifecycleState.Running
    AddHandler BuilderBinder.running.OnExiting, AddressOf ShutDownSystem
    BuilderBinder.running.Run() ' app exits when this call completes
End Sub

Sub ShutDownSystem()
    state = LifecycleState.ShuttingDown
    BuilderBinder.shutdown.Run()
End Sub

Public Sub HandleWorkerEvent()
    ' ignore worker events unless in the Running state
    If state = LifecycleState.StartingUp Then Return
    If state = LifecycleState.ShuttingDown Then Return
    ' handle the event...
End Sub
End Class

Public Class BuilderBinder
    Private Shared singleton As BuilderBinder

    Public Shared ReadOnly Property Singleton() As BuilderBinder
        Get
            If singleton Is Nothing Then
                singleton = New BuilderBinder
            End If
            Return singleton
        End Get
    End Property
```

**379**

[www.it-ebooks.info](http://www.it-ebooks.info/)

C H A P T E R 1 0 ■ F U N C T I O N A L R O L E S

```vb
Public formSplash As New FormSplash

' lifecycle state coordinators
Public startup As New StartupCoordinator
Public running As New RunCoordinator
Public shutdown As New ShutdownCoordinator

' the app's main form
Public formMain As FormMain

' private constructor, to force access through Singleton property
Private Sub New()
End Sub

Public Sub BuildBasicUi()
    ' create all the top level objects
    formMain = New FormMain
End Sub

Public Sub BuildInfrastructure()
    Dim progress As Integer = 20
    For i As Integer = 0 To 4
        ' simulate a lengthy load process...
        System.Threading.Thread.Sleep(1000)
        ' provide completion feedback
        FireProgressChangedHandler(progress)
        progress += 20
    Next
End Sub

Public Sub BuildRemainderOfApp()
    For i As Integer = 1 To 10
        ' simulate a lengthy operation
        System.Threading.Thread.Sleep(500)
        ' provide progress feedback
        FireProgressChangedHandler(i * 10)
        Dim message As String = String.Format("Loading component {0}", i)
        FireProgressChangedHandler(Message)
    Next
End Sub

Public Sub BindInfrastructure()
    ' wire all the infrastructure objects
End Sub

Public Sub BindUi()
    ' wire all the top level objects
End Sub
```

**380**

[www.it-ebooks.info](http://www.it-ebooks.info/)

C H A P T E R 1 0 ■ F U N C T I O N A L R O L E S

```vb
Public Event OnProgressChanged(ByVal theValue As Integer)

Private Sub FireProgressChangedHandler(ByVal theValue As Integer)
    RaiseEvent OnProgressChanged(theValue)
End Sub

Public Event OnProgressTextChanged(ByVal theText As String)

Private Sub FireProgressChangedHandler(ByVal theText As String)
    RaiseEvent OnProgressTextChanged(theText)
End Sub
End Class

Public Class StartupCoordinator
    Enum StartupState
        NoUi
        Splash
        NormalUi
    End Enum

    Private state As StartupState

    ' shortcut property
    ReadOnly Property BuilderBinder() As BuilderBinder
        Get
            Return BuilderBinder.Singleton
        End Get
    End Property

    ' shortcut property
    ReadOnly Property FormSplash() As FormSplash
        Get
            Return BuilderBinder.Singleton.formSplash
        End Get
    End Property

    ' shortcut property
    ReadOnly Property FormMain() As FormMain
        Get
            Return BuilderBinder.Singleton.formMain
        End Get
    End Property

    Public Sub New()
        state = StartupState.NoUi
    End Sub

    Public Sub Run()
        FormSplash.Show()
        FormSplash.Update() ' otherwise it appears one piece at time
        state = StartupState.Splash
        LoadInfrastructure()
        LoadBasicUi()
        LoadRemainderOfApp()
```

**381**

[www.it-ebooks.info](http://www.it-ebooks.info/)

C H A P T E R 1 0 ■ F U N C T I O N A L R O L E S

**382**

`' we're done`

`FormMain.StatusBarMessage("Ready")`

`End Sub`

`Sub LoadInfrastructure()`

`AddHandler BuilderBinder.OnProgressChanged,`

`AddressOf builderBinder OnProgressChanged`

`AddHandler BuilderBinder.OnProgressTextChanged,`

`AddressOf builderBinder OnProgressTextChanged`

`BuilderBinder.BuildInfrastructure()`

`End Sub`

`' get a skeletal UI up on the screen`

`Sub LoadBasicUi()`

`BuilderBinder.BuildBasicUi()`

`FormMain.Show()`

`FormMain.Update()`

```vbnet
' 现在主界面已启动：隐藏启动画面
state = StartupState.NormalUi
FormSplash.Hide()
End Sub

Sub LoadRemainderOfApp()
    BuilderBinder.BuildRemainderOfApp()
End Sub

Delegate Sub ValueHandler(ByVal theValue As Integer)
Delegate Sub TextHandler(ByVal theText As String)

' 事件处理程序可在后台线程上调用
Private Sub builderBinder_OnProgressChanged(ByVal theValue As Integer)
    Dim handler As ValueHandler = Nothing
    If state = StartupState.Splash Then
        ' 更新 formSplash
        handler = AddressOf FormSplash.UpdateProgress
    ElseIf state = StartupState.NormalUi Then
        ' 更新 formMain
        handler = AddressOf FormMain.UpdateProgress
    Else
        Return
    End If

    ' 在 UI 线程上更新屏幕
    FormSplash.Invoke(handler, New Object() {theValue})
End Sub

' 事件处理程序可在后台线程上调用
Private Sub builderBinder_OnProgressTextChanged(ByVal theText As String)
    ' 仅当主界面已显示在屏幕上时
    ' 才处理文本进度更新
    If state <> StartupState.NormalUi Then Return

    ' 在 UI 线程上更新 formMain
    Dim handler As TextHandler = AddressOf FormMain.StatusBarMessage
    FormMain.Invoke(handler, New Object() {theText})
End Sub

End Class

Public Class RunCoordinator
    ' 快捷属性
    ReadOnly Property BuilderBinder() As BuilderBinder
        Get
            Return BuilderBinder.Singleton
        End Get
    End Property

    Public Sub Run()
        AddHandler BuilderBinder.formMain.Closing, AddressOf formMain_Closing
        Application.Run(BuilderBinder.formMain) ' 此调用完成后应用退出
    End Sub

    Private Sub formMain_Closing(ByVal sender As Object,
                                 ByVal e As System.ComponentModel.CancelEventArgs)
        ' 若要阻止应用关闭，请执行以下操作
        ' e.Cancel = true;
        ' return
        ' 让应用关闭
        FireExiting()
    End Sub

    Public Sub HandleTopLevelEvents()
        ' 处理系统正常运行期间发生的顶级事件...
    End Sub

    Public Event OnExiting()
    Sub FireExiting()
        RaiseEvent OnExiting()
    End Sub
End Class

Public Class ShutdownCoordinator
    Public Sub Run()
        ' 关闭期间禁用用户界面
        If Not BuilderBinder.Singleton.formMain Is Nothing Then
            BuilderBinder.Singleton.formMain.Visible = False
        End If
    End Sub
End Class
```

系统的接线图如图 10-24 所示。

`LifecycleCoordinator`

`StartupCoordinator`

`BuilderBinder`

rto

r

4.

a

e

`BuildInfrastructure`

d

inrd

Bin

7.

1.

`BuildBasicUi`

`Run`

er

ild

11.

pCoo

u

`BuildRemainderOfApp`

rtu

B

taS

5, 12 `ProgressChanged`

`builderBinder_OnProgressChanged`

14. `ProgressTextChanged`

`builderBinder_OnProgressTextChanged`

`FormSplash`

2.

`Show`

sha

3.

pl

`Update`

mS

10.

`Hide`

For

6.

`UpdateProgress`

`FormMain`

8.

`Show`

in

9.

a

`Update`

Mm

13.

`UpdateProgress`

For

15.

`StatusBarMessage`

rtoa

`RunCoordinator`

inrd

16.

`Run`

oo

nC

17. `Closing`

`formMain_Closing`

Ru

18. `Exiting`

`ShutDownSystem`

tor

`ShutdownCoordinator`

andior

19.

o

`Run`

nCwo

utdhS

**图 10-24.** *系统的接线图*

接线图显示了编号的信号，但考虑到涉及的信号数量，时序图更适合描述信号的时间顺序，如图 10-25 所示。

`LifecycleCoordinator`

`StartupCoordinator`

`FormSplash`

`FormMain`

`Run()`

`Show()`

`Update()`

`BuilderBinder`

`BuildInfrastructure()`

`ProgressChanged()`

`UpdateProgress()`

`BuildBasicUi()`

`Show()`

`Update()`

`Hide()`

`BuildRemainderOfApp()`

`ProgressChanged()`

`UpdateProgress()`

`ProgressTextChanged()`

`StatusBarMessage()`

`RunCoordinator`

`Run()`

`Exiting()`

`Closing()`

`ShutdownCoordinator`

`Run()`

`Hide()`

**图 10-25.** *系统的时序图*

`StartupCoordinator` 通过推送反馈的透明交互来控制 `BuilderBinder`。对 `BuilderBinder.BuildInfrastructure` 的调用会导致一个或多个 `ProgressChanged` 反馈通知。对 `BuilderBinder.BuildRemainderOfApp` 的调用类似，但会产生两种反馈通知：一种带有完成百分比值（`ProgressChanged`），另一种带有更新消息（`ProgressTextChanged`）。

这两个窗体——`FormMain` 和 `FormSplash`——可被视为工作单元，它们在初始化阶段的任务是显示文本和进度反馈。`FormMain` 还有一项额外任务，即承载主界面元素，例如菜单、工具栏和内容区域。该示例使用 `BuilderBinder` 来创建所有顶级对象的实例。构建器的目的是集中实例化重要对象，并保留对所有已构建对象的引用，以防止它们被垃圾回收。我将在接下来的章节中更详细地介绍构建器和绑定器。

在许多系统中，你可以在后台线程中加载基础设施。基础设施包括与非 UI 相关的管道。当涉及线程时，`StartupCoordinator` 的工作是生成后台线程并在其上调用 `BuilderBinder.BuildInfrastructure`。当构建器触发进度更新时，`StartupCoordinator` 的工作又是在将更新发送到启动窗体或主窗体之前切换到 UI 线程。在我的示例代码中，`StartupCoordinator` 在 `builderBinder_OnProgressChanged` 和 `builderBinder_OnProgressTextChanged` 中使用 `Control.Invoke`，以便在调用 `FormSplash` 和 `FormMain` 的方法之前实现正确的线程切换。

这里展示的 `RunCoordinator` 类功能不多，但在实际应用中，它可能包含大量代码来处理来自工作单元对象的事件。在我的代码中，`RunCoordinator` 仅通过通知 `LifecycleCoordinator` 启动关闭序列来处理 `FormMain` 的 `Closing` 事件。我将此序列保持到最小，但在许多系统中，你可能需要清理和释放资源，或为下一次运行更新持久化设置。

## 构建器

在介绍构建器之前，请允许我稍微偏离主题，再次审视 EBS 的生命周期。无论系统的大小和领域如何，你必须在运行时执行以下任务。

- 创建一系列对象。
- 将对象连接起来。
- 使用对象。
- 销毁对象。

通常，在至少以某种方式实例化并连接了部分对象之前，你无法使用 EBS。从耦合的角度来看，前两个步骤存在问题，因为包含创建和连接逻辑的对象与它实例化和连接的类相耦合。

如果实例化依赖于构造函数调用（例如，C# 和 Java 等语言中的 `new` 关键字），则会发生类型耦合，这种耦合本质上是静态的。如果实例化和连接依赖于反射，则会发生逻辑耦合，这种耦合本质上是动态的。例如，假设一个系统有两个组件 `C1` 和 `C2`，并且 `C1` 包含一个工作单元类 `T1`，它使用构造函数调用实例化了 `C2` 中包含的工作单元类 `T2`。该系统将具有如图 10-26 所示的耦合图。

```
C1
C2
使用构造函数调用
T1
实例化
T2
vTu
vstatic
```

**图 10-26.** 通过构造函数调用进行实例化会引入类型耦合。

如图所示，`C1` 与 `C2` 存在明确的类型耦合。没有 `C2`，你就无法编译、链接、测试或部署 `C1`。要消除 `C1` 和 `C2` 之间的耦合，你需要移除这种依赖关系。