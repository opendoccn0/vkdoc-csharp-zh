# 第 10 章 ■ 函数式角色

```csharp
public event UniversalHandler OnMethod2;

void FireMethod2()
{
    if (OnMethod2 != null)
        OnMethod2();
}
```

```csharp
public class Coordinator2
{
    public void DoSomething()
    {
        FireMethod1();
        FireMethod2();
        FireNowDoThis();
    }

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
```

```csharp
public class BuilderBinder
{
    public Coordinator1 coordinator1;
    public Worker1 worker1;
    public Router router;
    public Coordinator2 coordinator2;
    public Worker2 worker2;

    public void Build()
    {
        coordinator1 = new Coordinator1();
        worker1 = new Worker1();
        router = new Router();
        coordinator2 = new Coordinator2();
        worker2 = new Worker2();
    }
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**439**

```csharp
    public void Bind()
    {
        coordinator1.OnDoSomething += new UniversalHandler(router.DoSomething);
        coordinator1.OnMethod1 += new UniversalHandler(worker1.Method1);
        coordinator1.OnMethod2 += new UniversalHandler(worker1.Method2);
        router.OnDoSomething += new UniversalHandler(coordinator2.DoSomething);
        router.OnNowDoThis += new UniversalHandler(coordinator1.NowDoThis);
        coordinator2.OnNowDoThis += new UniversalHandler(router.NowDoThis);
        coordinator2.OnMethod1 += new UniversalHandler(worker2.Method1);
        coordinator2.OnMethod2 += new UniversalHandler(worker2.Method2);
    }
}
```

```csharp
public class Worker1
{
    public void Method1() {/*..*/}
    public void Method2() {/*..*/}
}

public class Worker2
{
    public void Method1() {/*..*/}
    public void Method2() {/*..*/}
}
```

**清单 10-54.** *使用路由器的系统的 VB .NET 实现*

```vbnet
Public Delegate Sub UniversalHandler()

Public Class Router
    Public Sub DoSomething()
        FireDoSomething()
    End Sub

    Public Sub NowDoThis()
        FireNowDoThis()
    End Sub

    Public Event OnDoSomething As UniversalHandler
    Sub FireDoSomething()
        RaiseEvent OnDoSomething()
    End Sub

    Public Event OnNowDoThis As UniversalHandler
    Sub FireNowDoThis()
        RaiseEvent OnNowDoThis()
    End Sub

    Public Event OnMethod1 As UniversalHandler
    Sub FireMethod1()
        RaiseEvent OnMethod1()
    End Sub
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**440**

```vbnet
    Public Event OnMethod2 As UniversalHandler
    Sub FireMethod2()
        RaiseEvent OnMethod2()
    End Sub
End Class

Public Class Coordinator1
    Public Sub Run()
        FireDoSomething()
    End Sub

    Public Sub NowDoThis()
        FireMethod1()
        FireMethod2()
    End Sub

    Public Event OnDoSomething As UniversalHandler
    Sub FireDoSomething()
        RaiseEvent OnDoSomething()
    End Sub

    Public Event OnMethod1 As UniversalHandler
    Sub FireMethod1()
        RaiseEvent OnMethod1()
    End Sub

    Public Event OnMethod2 As UniversalHandler
    Sub FireMethod2()
        RaiseEvent OnMethod2()
    End Sub
End Class

Public Class Coordinator2
    Public Sub DoSomething()
        FireMethod1()
        FireMethod2()
        FireNowDoThis()
    End Sub

    Public Event OnNowDoThis As UniversalHandler
    Sub FireNowDoThis()
        RaiseEvent OnNowDoThis()
    End Sub

    Public Event OnMethod1 As UniversalHandler
    Sub FireMethod1()
        RaiseEvent OnMethod1()
    End Sub

    Public Event OnMethod2 As UniversalHandler
    Sub FireMethod2()
        RaiseEvent OnMethod2()
    End Sub
End Class
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

**441**

```vbnet
Public Class BuilderBinder
    Public coordinator1 As Coordinator1
    Public worker1 As Worker1
    Public router As Router
    Public coordinator2 As Coordinator2
    Public worker2 As Worker2

    Public Sub Build()
        coordinator1 = New Coordinator1
        worker1 = New Worker1
        router = New Router
        coordinator2 = New Coordinator2
        worker2 = New Worker2
    End Sub

    Public Sub Bind()
        AddHandler coordinator1.OnDoSomething, AddressOf router.DoSomething
        AddHandler coordinator1.OnMethod1, AddressOf worker1.Method1
        AddHandler coordinator1.OnMethod2, AddressOf worker1.Method2
    End Sub
End Class
```



`AddHandler router.OnDoSomething, AddressOf coordinator2.DoSomething`  
`AddHandler router.OnNowDoThis, AddressOf coordinator1.NowDoThis`  
`AddHandler coordinator2.OnNowDoThis, AddressOf router.NowDoThis`  
`AddHandler coordinator2.OnMethod1, AddressOf worker2.Method1`  
`AddHandler coordinator2.OnMethod2, AddressOf worker2.Method2`  

`End Sub`  

`End Class`  

`Public Class Worker1`  

`Public Sub Method1()`  

`End Sub`  

`Public Sub Method2()`  

`End Sub`  

`End Class`  

`Public Class Worker2`  

`Public Sub Method1()`  

`End Sub`  

`Public Sub Method2()`  

`End Sub`  

`End Class`  

`Router` 的实现仅包含直接连接到输出的输入。路由器通常没有其他逻辑。如果你选择为 `Router` 添加逻辑，该逻辑应仅与通知路由相关。例如，作为远程连接桥梁的 `Router` 可能默认使用高速连接，但在高速连接出现问题时，会回退到备用的较慢连接。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**442**

## 第 10 章 ■ 功能角色

### 本章小结

软件系统被应用于各种截然不同的场景，以至于很难想象它们的内部结构会有多少共同之处。厨房冰箱中的实时温度控制系统，与模拟龙卷风发展的图形化天气程序，能有什么共同点？文字处理程序与信用卡处理服务，又能有什么共同点？这两个问题的答案都是*功能角色*。你可以将基于事件的程序视为一组通过通知信号进行通信的部件。这些部件的功能并非随意：它们往往根据在系统中的整体角色，归属于明确定义的类别。

这些部件是组件、对象还是模块并不重要：它们都可以被视为向周围系统提供特定类型服务的黑盒。通过在设计中明确识别角色，你可以清晰地划分各部件之间的职责。工作者（Workers）处理大部分业务逻辑。协调器（Coordinators）管理工作者和线程问题。构建器（Builders）和绑定器（Binders）负责创建和连接各个部件。路由器（Routers）确保信号能够到达其预定目标。在接下来的三章中，我将提供完整的案例研究，展示使用满足本章所述功能角色的部件设计的实际应用程序。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 11 章 ■ ■ ■ 案例研究 1：系统浏览器

**从**本章开始，我将转换视角，审视一些使用解耦部件设计的基于事件系统的完整案例研究。如果你和我一样喜欢看代码，你会发现这些案例研究很有趣，因为它们汇集了前面介绍的许多思想和概念。

第一个例子是一个小型桌面系统浏览器，概念上类似于微软 Windows 资源管理器。这个名为 `SystemBrowser` 的程序仅由一个组件构成，允许用户浏览文件系统和搜索文件。该示例的主要目的是展示如何使用解耦类来构建带有用户界面的程序。该程序演示了以下任务：

-   使用工作者和协调器构建 GUI 程序
-   使用 `LifecycleCoordinators` 管理启动和关闭阶段
-   保存和检索持久化的用户设置
-   在初始化期间更新启动画面
-   使用协调器管理多线程
-   使用专用测试夹具对工作者进行单元测试

虽然你可以在任何支持事件的编程语言中开发系统的所有设计和概念，但具体实现细节会因操作系统和组件平台的不同而有所差异。我将提供 C# 和 VB .NET 两种语言的完整源代码。

## 系统需求

程序需要支持一个双面板窗口，左侧为导航面板，右侧为内容面板。导航面板必须包含两个不同的导航控件：一个`文件夹`导航器和一个`搜索`导航器。同一时间只能有一个可见。`文件夹`导航器显示 `C:` 驱动器上的文件夹层次列表。`搜索`导航器包含用于搜索文件的控件。

右侧面板必须显示与左侧面板所选内容相关的信息。图 11-1 显示了选中`文件夹`导航器时程序的外观。

**443**

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 7](img/index-447_1.png)

**444**

第 11 章 ■ 案例研究 1：系统浏览器

**图 11-1.** *选中文件夹导航器时的 SystemBrowser 截图* 导航器和内容面板必须相互同步，即在一个面板中选择项目会更新另一个面板。当你在`文件夹`导航器中选择一个文件夹时，内容面板必须显示所选文件夹中的文件夹和文件。状态栏必须显示该文件夹的完整路径。当你在内容面板中选择一个文件时，状态栏必须显示文件的大小及其完整文件路径。在内容面板中双击一个文件夹应触发两件事：`文件夹`导航器应选中该文件夹，并且内容面板应显示该文件夹的内容。

另一个导航器是一个`搜索`控件，允许你递归搜索给定目录的所有子目录以查找文件。`SystemBrowser` 支持文件名使用正则表达式，因此你可以使用像 `m?.exe` 或 `*.doc` 这样的名称进行搜索。你必须能够通过点击按钮随时中断搜索。在搜索运行时，状态栏必须显示已找到的文件数量。内容面板必须显示找到的文件列表。在内容面板中选择一个文件必须使文件的大小和路径显示在状态栏中。图 11-2 显示了执行搜索后的系统状态。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 8](img/index-448_1.png)

![Image 9](img/index-448_2.png)

第 11 章 ■ 案例研究 1：系统浏览器

**445**

**图 11-2.** *选中搜索面板时的 SystemBrowser 截图* 程序必须有一个菜单栏。`文件`菜单只有一个`退出`命令。`视图`菜单有两组菜单项，如图 11-3 所示。

**图 11-3.** *视图菜单上的命令*

前两个命令选择系统的模式：文件夹浏览或文件搜索。后两个命令影响内容面板的显示方式。`图标`命令应使内容面板显示单列项目列表，如图 11-4 所示。

[www.it-ebooks.info](http://www.it-ebooks.info/)

![Image 10](img/index-449_1.png)

**446**

第 11 章 ■ 案例研究 1：系统浏览器

**图 11-4.** *图标模式下的文件夹内容面板* `详细信息`命令应产生多列显示。内容面板必须显示每个文件的文件名、大小、类型和时间戳，如图 11-1 所示。`搜索结果`内容面板必须显示每个文件的文件名、目录、大小、类型和修改日期，如图 11-2 所示。

`SystemBrowser` 还必须有一个包含三个按钮的工具栏。最左边的按钮必须选中当前选中文件夹的父文件夹。第二个和第三个按钮分别是`视图 ➤ 文件夹`和`视图 ➤ 搜索`菜单命令的快捷方式。

从基于事件编程的角度来看，这个示例最重要的不是各个功能如何实现，而是各个部件如何相互连接。



在众多 UI 程序中，主窗口包含的逻辑量往往异常庞大，因为它需要处理菜单命令、工具栏命令和状态栏，同时还要协调顶层元素之间的交互。在本案例研究中，请注意主窗口（类`FormMain`）中包含的代码量是多么少。

**系统设计**

该系统足够简单，可以打包在单个组件中。我使用工作器和协调器来设计它，目标是它们之间没有耦合，因此每个都可以独立测试。我使用了以下工作器类：

- `NavigatorFolders`：当选择“文件夹”模式时占据左侧窗格。它显示 C 盘上文件夹的层次结构列表。
- `NavigatorSearch`：当选择“搜索”模式时占据左侧窗格。它显示一组用于运行文件搜索的控件。
- `ContentFileList`：占据右侧窗格，显示文件夹和文件的列表。
- `ContentSearchResults`：占据右侧文件窗格，显示满足搜索条件的文件列表。
- `FormMenuToolBar`：在设计时承载主菜单和工具栏。在运行时，菜单和工具栏会移动到`FormMain`。
- `StatusBar`：由一条可以显示文本消息的灰色条带组成。

`SystemBrowser`的 UI 托管在一个名为`FormMain`的窗体中，该窗体被用作一个简单的容器来承载其余 UI 元素。`FormMain`使用一系列面板来控制屏幕元素的布局。这些面板控制各个屏幕区域的位置和大小。每个面板托管一个包含该区域所需 UI 元素的对象。图 11-5 显示了各种面板是如何在主窗体上分层的。

**`FormMain`**

`panelToolBar`

`panelNavigator`

`panelContent`

`panelStatusBar`

**图 11-5.** *用于创建 SystemBrowser UI 布局的分层面板*

`NavigatorFolders`和`NavigatorSearch`都由`panelNavigator`托管。在任何给定时间，只有一个导航器可见。`ContentFileList`和`ContentSearchResults`内容窗格由`panelContent`托管。同样，在任何给定时间，只有一个内容窗格可见。`FormMain`只有两个公共方法：`ShowFolders`和`ShowSearch`。这些方法控制在给定时间显示哪一组导航器-内容控件。`FormMain`不知道托管控件实际做什么。`FormMain`不以任何方式与这些控件交互。图 11-6 显示了顶层类的类图。

**`NavigatorFolders`**

**`NavigatorSearch`**

**`FormMenuToolBar`**

+`Populate()`

+`Start()`

+`SelectFolders()`

+`SelectFolder()`

+`SelectSearch()`

+`GotoParentFolder()`

+`ShowAddress()`

**`ContentFileList`**

**`ContentSearchResults`**

**`CoordinatorSearch`**

+`Populate()`

+`Add()`

+`StartSearch()`

+`Add()`

+`ShowIcons()`

+`ItemFound()`

+`ShowIcons()`

+`ShowDetails()`

+`ShowDetails()`

+`Clear()`

+`Clear()`

**`FormSplash`**

**`UserSettings`**

**`StatusBar`**

**`FormMain`**

+`UpdateProgress()`

+`Load()`

+`Message()`

+`ShowFolders()`

+`Save()`

+`ShowSearch()`

**图 11-6.** *系统顶层类的类图*

这个类图看起来不完整，因为各个类之间没有任何关系。我并没有忘记关系：它们根本不存在。我设计系统时，使其所有顶层类彼此解耦。图中唯一缺失的类是与基础设施相关的类：`LifecycleCoordinators`、构建器和绑定器，我稍后会讨论它们。

这些类都非常简单，但类图几乎无法告诉你系统真正的结构，因为你无法看到系统运行时各部分是如何交互的。

一种更有用的展示系统的方式是使用接线图，如图 11-7 所示。



该图描绘了系统处于巡航状态时的情形，这是系统启动后进入的正常运行状态。图中包含大量信息，因此稍后我将通过独立的用例和部分接线图来描述其中的重要部分。`NavigatorSearch` 与 `CoordinatorSearch` 之间信号所包围的阴影区域代表一个后台操作。`NavigatorSearch` 在后台线程中执行搜索，因为你不希望在搜索进行时用户界面（UI）出现卡顿。系统需求还规定，正在进行的搜索必须能够通过“停止”按钮中断。使用单独的线程来执行搜索，可以随时轻松停止搜索，而无需不断轮询用户界面以获取停止命令。`CoordinatorSearch` 负责控制线程，并且系统中除了 `CoordinatorSearch` 之外，任何地方都没有与线程相关的代码。当用户点击“搜索”按钮时，`NavigatorSearch` 会向 `CoordinatorSearch` 触发一个 `SearchRequested` 事件，后者会生成一个后台线程来执行搜索。通过将所有线程逻辑保留在 `Coordinator` 中，可以使 `NavigatorSearch` 工作器保持相对简单。

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 第 11 章 ■ 案例研究 1：系统浏览器

**449**

![图片 11](img/index-453_1.png)

**450**

尽管系统使用了 `Builder` 和 `Binder`，但这两个类并未出现在接线图中，因为它们不参与系统的常规操作。它们负责设置各个部分，将它们连接起来，然后退出舞台。由于 `Builder` 和 `Binder` 直接与系统中的所有顶层类协作，因此它们也位于系统耦合图的中心，如图 11-8 所示。

**FormMain**

**NavigatorFolders**

**NavigatorSearch**

**StatusBar**

**FormMenuToolBar**

**Builder**

**FormSplash**

**ContentSearchResults**

**ContentFileList**

**CoordinatorSearch**

**UserSettings**

**图 11-8.** *系统主要部分的耦合图* 星形模式表明系统耦合是理想的：一个类与所有其他类耦合，而外围的类彼此解耦。该图仅显示了位于中心的 `Builder`。`Binder` 也位于中心，但为了保持图表更易于阅读，我将其省略了。

## 生命周期管理



从生命周期角度来看，`SystemBrowser` 与许多系统类似，因为它具有三种运行模式：启动、巡航和关闭。在启动状态下，系统初始化时会显示一个带有进度条的启动画面。该启动画面如图 11-9 所示。

**图 11-9.** *`SystemBrowser` 显示的启动画面*

在启动过程中，用户的设置会从本地文件中读取。在巡航状态下，会显示主用户界面。系统大部分时间都处于巡航状态。在关闭状态下，用户界面会被隐藏，以防止用户进一步与系统交互。在关闭过程中，用户的设置会持久化到磁盘。

`SystemBrowser` 使用一个专门的 `LifecycleCoordinator` 来管理其生命周期状态。每个状态都有自己的 `Coordinator`，如图 11-10 的接线图所示。

**图 11-10.** *生命周期管理系统的接线图*

`SystemBrowser` 的主要入口点是静态方法 `LifecycleCoordinator.Main`。操作系统调用此方法来启动程序。该方法会创建一个 `LifecycleCoordinator` 实例，该实例进而创建 `CoordinatorStartup`。后者负责加载系统并使其准备就绪运行。一旦系统准备就绪，控制权就移交给 `CoordinatorCruise`，由其运行系统。系统由 `CoordinatorCruise` 控制，直到准备关闭。当 `CoordinatorCruise` 请求关闭系统时，`LifecycleCoordinator` 将控制权交给 `CoordinatorShutdown`，由其处理关闭操作。

图 11-11 中的时序图显示了详细信息。

**图 11-11.** *生命周期管理系统的时序图*

图 11-12 中的接线图显示了 `CoordinatorStartup` 如何连接到系统的其余部分。

**图 11-12.** *启动系统的接线图*

清单 11-1 和清单 11-2 展示了 `LifecycleCoordinators` 的 C# 和 VB .NET 实现。

**清单 11-1.** *`LifecycleCoordinators` 的 C# 实现*

```
public class LifecycleCoordinator
{
    // The main entry point for the application
    [STAThread]
    static void Main()
    {
        LifecycleCoordinator coordinator = new LifecycleCoordinator();
        coordinator.Start(); // app exits when this call completes
    }

    enum LifecycleState {StartingUp, Running, ShuttingDown};
    LifecycleState state;

    // Gets a singleton instance of the main Builder.
    Builder Builder
    {
        get {return Builder.Singleton;}
    }

    public void Start()
    {
        StartupSystem();
        RunSystem(); // app exits when this call completes
    }

    void StartupSystem()
    {
        state = LifecycleState.StartingUp;
        Builder.startup.Run();
    }

    void RunSystem()
    {
        if (state != LifecycleState.StartingUp)
            throw new Exception("Invalid lifecycle state");
        state = LifecycleState.Running;
    }
}
```



```csharp
Builder.cruise.OnExiting +=
    new CoordinatorCruise.ExitingHandler(ShutDownSystem);
Builder.cruise.Run(); // 此调用完成后应用退出
}

void ShutDownSystem()
{
    if (state != LifecycleState.Running)
        throw new Exception("无效的生命周期状态");
    state = LifecycleState.ShuttingDown;
    Builder.shutdown.Run();
}
}

public class CoordinatorStartup
{
    // 获取 Builder 类的单例版本。
    Builder Builder
    {
        get {return Builder.Singleton;}
    }

    public void Run()
    {
        // 命名 UI 线程，以便在调试器窗口中
        // 将其与其他线程区分开来
        System.Threading.Thread.CurrentThread.Name = "用户界面";
        Builder.formSplash.Show();
        Builder.formSplash.Update(); // 否则会以碎片形式显示
        Builder.Build(); // 实例化所有顶层类
        Builder.binder.Bind(); // 连接所有顶层对象
        // 临时连接启动画面以处理启动进度更新
        Builder.binder.BindFormSplash();
        InitializeSystem();
        // 断开启动画面连接，因为不再需要进度更新
        Builder.binder.UnbindFormSplash();
        Builder.formMain.Show();
        Builder.formMain.Update();
        Builder.formSplash.Hide();
    }

    void InitializeSystem()
    {
        Builder.userSettings.Load();
        // 显示初始文件夹和文件
        const string initialFolder = @"c:\";
        Builder.navigatorFolders.Populate(initialFolder);
        Builder.contentFolders.Populate(initialFolder);
        Builder.statusBar.Message(initialFolder);
        Builder.formMenuToolBar.ShowAddress(initialFolder);
        if (Builder.userSettings.ShowFoldersNavigator)
            Builder.formMenuToolBar.SelectFolders();
        else
            Builder.formMenuToolBar.SelectSearch();
    }
}

public class CoordinatorCruise
{
    // 获取 Builder 类的单例实例。
    Builder Builder
    {
        get {return Builder.Singleton;}
    }

    public void Run()
    {
        Builder.formMain.Closing += new CancelEventHandler(formMain Closing);
        Application.Run(Builder.formMain); // 此调用完成后应用退出
    }

    private void formMain Closing(object sender,
        System.ComponentModel.CancelEventArgs e)
    {
        // 要阻止应用关闭，请执行以下操作
        // e.Cancel = true;
        // return;
        // 让应用自行关闭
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

public class CoordinatorShutdown
{
    // 快捷属性
    Builder Builder
    {
        get {return Builder.Singleton;}
    }

    public void Run()
    {
        // 关闭期间禁用用户界面
        if (Builder.formMain != null)
            Builder.formMain.Visible = false;
        Builder.userSettings.Save();
    }
}
```

**列表 11-2.** *生命周期协调器的 VB .NET 实现*

```vbnet
Public Class LifecycleCoordinator
    ' 应用程序的主入口点
    Shared Sub Main()
        Dim coordinator As New LifecycleCoordinator
        coordinator.Start() ' 此调用完成后应用退出
    End Sub

    Enum LifecycleState
        StartingUp
        Running
        ShuttingDown
    End Enum

    Private state As LifecycleState

    ' 获取 Builder 类的单例实例。
    ReadOnly Property Builder() As Builder
        Get
            Return Builder.Singleton
        End Get
    End Property

    Public Sub Start()
        StartupSystem()
        RunSystem() ' 此调用完成后应用退出
    End Sub

    Sub StartupSystem()
        state = LifecycleState.StartingUp
        Builder.startup.Run()
    End Sub

    Sub RunSystem()
        If state <> LifecycleState.StartingUp Then
            Throw New Exception("无效的生命周期状态")
        End If
        state = LifecycleState.Running
        AddHandler Builder.cruise.OnExiting, AddressOf ShutDownSystem
        Builder.cruise.Run() ' 此调用完成后应用退出
    End Sub

    Sub ShutDownSystem()
        If state <> LifecycleState.Running Then
            Throw New Exception("无效的生命周期状态")
        End If
        state = LifecycleState.ShuttingDown
        Builder.shutdown.Run()
    End Sub
End Class

Public Class CoordinatorStartup
    ' 获取 Builder 类的单例实例。
    ReadOnly Property Builder() As Builder
        Get
            Return Builder.Singleton
        End Get
    End Property

    Public Sub Run()
        ' 命名 UI 线程，以便在调试器窗口中
        ' 将其与其他线程区分开来
        System.Threading.Thread.CurrentThread.Name = "用户界面"
        Builder.formSplash.Show()
        Builder.formSplash.Update() ' 否则会以碎片形式显示
        Builder.Build() ' 实例化所有顶层类
        Builder.binder.Bind() ' 连接所有顶层对象
        ' 临时连接启动画面以处理启动进度更新
        Builder.binder.BindFormSplash()
        InitializeSystem()
        ' 断开启动画面连接，因为不再需要进度更新
        Builder.binder.UnbindFormSplash()
        Builder.formMain.Show()
        Builder.formMain.Update()
        Builder.formSplash.Hide()
    End Sub

    Sub InitializeSystem()
        Builder.userSettings.Load()
        ' 显示初始文件夹和文件
        Const initialFolder As String = "c:\"
        Builder.navigatorFolders.Populate(initialFolder)
        Builder.contentFolders.Populate(initialFolder)
        Builder.statusBar.Message(initialFolder)
        Builder.formMenuToolBar.ShowAddress(initialFolder)
        If (Builder.userSettings.ShowFoldersNavigator) Then
            Builder.formMenuToolBar.SelectFolders()
        Else
            Builder.formMenuToolBar.SelectSearch()
        End If
    End Sub
End Class

Public Class CoordinatorCruise
    ' 获取 Builder 类的单例实例。
    ReadOnly Property Builder() As Builder
        Get
            Return Builder.Singleton
        End Get
    End Property

    Public Sub Run()
        AddHandler Builder.formMain.Closing, AddressOf formMain Closing
        Application.Run(Builder.formMain) ' 此调用完成后应用退出
    End Sub

    Private Sub formMain Closing(ByVal sender As Object,
        ByVal e As System.ComponentModel.CancelEventArgs)
        '要阻止应用关闭，请执行以下操作
        'e.Cancel = true;
        'return;
        ' 让应用自行关闭
        FireExiting()
    End Sub

    Public Sub HandleTopLevelEvents()
        ' 处理系统正常运行期间发生的顶层事件...
    End Sub

    Public Event OnExiting()

    Sub FireExiting()
        RaiseEvent OnExiting()
    End Sub
End Class

Public Class CoordinatorShutdown
    ' 快捷属性
    ReadOnly Property Builder() As Builder
        Get
            Return Builder.Singleton
        End Get
    End Property

    Public Sub Run()
        ' 关闭期间禁用用户界面
        If Not Builder.formMain Is Nothing Then
            Builder.formMain.Visible = False
        End If
        Builder.userSettings.Save()
    End Sub
End Class
```

在方法 `CoordinatorStartup.Run` 中，调用 `FormSplash.builder` 之后必须调用 `FormSplash.builder.Update`。为什么？因为调用 `Form.Show` 只是安排重绘 `Form` 中已失效的区域。由于在显示启动画面时系统正忙于加载系统，启动画面的各个区域会逐一绘制，从而产生令人烦恼的 UI 效果。通过调用 `Form.Update`，整个表单会一次性绘制完成。

请注意，`LifecycleCoordinators` 与 `Builder` 耦合，因此它们间接与系统中的所有顶层类耦合。这种耦合通常不是问题，因为与顶层的 `Workers` 和 `CoordinatorSearch` 相比，`LifecycleCoordinators` 非常简单。

**Builder**



`Builder` 只有一个任务：实例化系统中所有的顶层类。由于 `Builder` 持有它所创建对象的引用，并且每个顶层对象只允许有一个实例，因此 `Builder` 被设计为单例模式。使用 `Builder`，你永远不会怀疑是哪个对象持有了一个顶层对象的引用，从而阻止它被垃圾回收。`Builder` 将所有顶层类实例保存在一个地方，因此它们易于查找和跟踪。清单 11-3 和清单 11-4 展示了 `Builder` 的 C# 和 VB .NET 实现。

**清单 11-3.** *Builder 的 C# 实现*

```csharp
public class Builder
{
    // there can only be one instance of the Builder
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

    public Binder binder;
    public UserSettings userSettings;

    // UI elements
    public FormSplash formSplash;
    public FormMain formMain;
    public FormMenuToolBar formMenuToolBar;
    public StatusBar statusBar;

    // Workers
    public NavigatorFolders navigatorFolders;
    public NavigatorSearch navigatorSearch;
    public ContentFileList contentFolders;
    public ContentSearchResults contentSearch;

    // Coordinators
    public CoordinatorStartup startup; // lifecycle: starting up state
    public CoordinatorShutdown shutdown; // lifecycle: shutting down state
    public CoordinatorCruise cruise; // lifecycle: cruising state
    public CoordinatorSearch coordinatorSearch;

    public Builder()
    {
        formSplash = new FormSplash();
        binder = new Binder(this);
        startup = new CoordinatorStartup();
        userSettings = new UserSettings();
    }

    public void Build()
    {
        // create the navigators for the left pane
        navigatorFolders = new NavigatorFolders();
        navigatorSearch = new NavigatorSearch();

        // create the content managers for the right pane
        contentFolders = new ContentFileList();
        contentSearch = new ContentSearchResults();

        // UI elements
        formMenuToolBar = new FormMenuToolBar();
        statusBar = new StatusBar();
        formMain = new FormMain();

        // Coordinators
        cruise = new CoordinatorCruise();
        shutdown = new CoordinatorShutdown();
        coordinatorSearch = new CoordinatorSearch(formMain);

        // move the navigators and content viewers into FormMain
        formMain.NavigatorFolders = navigatorFolders;
        formMain.NavigatorSearch = navigatorSearch;
        formMain.ContentFolders = contentFolders;
        formMain.ContentSearch = contentSearch;

        // move the menu, toolbar and statusbar into FormMain
        formMain.Menu = formMenuToolBar.mainMenu;
        formMain.Toolbar = formMenuToolBar.panelToolBar;
        formMain.Statusbar = statusBar;
    }
}
```

**清单 11-4.** *Builder 的 VB .NET 实现*

```vbnet
Public Class Builder
    ' there can only be one instance of the Builder
    Private Shared singleton As Builder

    Public Shared ReadOnly Property Singleton() As Builder
        Get
            If singleton Is Nothing Then
                singleton = New Builder
            End If
            Return singleton
        End Get
    End Property

    Public binder As Binder
    Public userSettings As UserSettings

    ' UI elements
    Public formSplash As FormSplash
    Public formMain As FormMain
    Public formMenuToolBar As FormMenuToolBar
    Public statusBar As StatusBar

    ' Workers
    Public navigatorFolders As NavigatorFolders
    Public navigatorSearch As NavigatorSearch
    Public contentFolders As ContentFileList
    Public contentSearch As ContentSearchResults

    ' Coordinators
    Public startup As CoordinatorStartup 'lifecycle: starting up state
    Public shutdown As CoordinatorShutdown 'lifecycle: shutting down state
    Public cruise As CoordinatorCruise 'lifecycle: cruising state
    Public coordinatorSearch As CoordinatorSearch

    Public Sub New()
        formSplash = New FormSplash
        binder = New Binder(Me)
        startup = New CoordinatorStartup
        userSettings = New UserSettings
    End Sub

    Public Sub Build()
        ' create the navigators for the left pane
        navigatorFolders = New NavigatorFolders
        navigatorSearch = New NavigatorSearch
    End Sub
End Class
```



```vb
' 创建右侧窗格的内容管理器
contentFolders = New ContentFileList
contentSearch = New ContentSearchResults

' UI 元素
formMenuToolBar = New FormMenuToolBar
statusBar = New StatusBar
formMain = New FormMain

' 协调器
cruise = New CoordinatorCruise
shutdown = New CoordinatorShutdown
coordinatorSearch = New CoordinatorSearch(formMain)

' 将导航器和内容查看器移入 FormMain
formMain.NavigatorFolders = navigatorFolders
formMain.NavigatorSearch = navigatorSearch
formMain.ContentFolders = contentFolders
formMain.ContentSearch = contentSearch

' 将菜单、工具栏和状态栏移入 FormMain
formMain.Menu = formMenuToolBar.mainMenu
formMain.Toolbar = formMenuToolBar.panelToolBar
formMain.Statusbar = statusBar
End Sub
End Class
```

[www.it-ebooks.info](http://www.it-ebooks.info/)

