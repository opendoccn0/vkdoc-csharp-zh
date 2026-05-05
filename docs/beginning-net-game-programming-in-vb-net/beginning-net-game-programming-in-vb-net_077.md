# 第 5 章

## 什么是 DirectDraw？

`DirectDraw` 是一个编程 API，最初设计用于简化 2D 图形应用程序的创建。由于 `DirectX 8` 于 2001 年发布，大部分 `DirectDraw` API 已被整合到新的 `Direct3D` 接口中。`Managed DirectX` API 提供了 `DirectDraw` 类层次结构，以帮助代码从早期版本的 `DirectX` 迁移，但你现在应该使用 `Direct3D`，即使是在进行 2D 图形开发时（参见第 4 章关于 `Sprite` 类的讨论）。

剩下的只需点击 `Finish` 按钮，向导就会创建一个功能完整的 `DirectX` 应用程序。你将以此代码为基础，并使用类似 `http://authors.aspalliance.com/aldotnet/examples/translate.aspx` 上的转换工具进行转换后，逐步导入 `Spacewar` 类。每次从 Eric 的版本向解决方案添加文件时，都要编译转换后的代码并查看缺少什么。然后替换访问旧 `DirectX7` 接口的代码，并再次尝试编译。这种试错方法对于真正的软件项目来说并不理想，但对于这个特定问题来说是一种合理的方法。

让我们来看一些代码。我们不会逐一讲解每个类，但原始的 `DX7` 版本和更新的 `DX9` 版本都可供你查阅。

## Main 类

`Main` 类是应用程序的入口点。它创建一个用于渲染图形的窗体，设置双缓冲以防止游戏闪烁，初始化 `Game` 类，然后反复调用主游戏循环，直到收到退出请求。

```
Public Sub New()
'
' 需要 Windows 窗体设计器支持。
'
InitializeComponent()
Target = Me

' 添加事件处理程序以支持移动和调整大小。
AddHandler Me.MouseDown, AddressOf OnMouseDown
AddHandler Me.MouseMove, AddressOf OnMouseMove
AddHandler Me.MouseUp, AddressOf OnMouseUp
AddHandler Me.Resize, AddressOf OnMoveResize
AddHandler Me.Move, AddressOf OnMoveResize

' 设置双缓冲以消除闪烁。
SetStyle(ControlStyles.DoubleBuffer, True)
SetStyle(ControlStyles.AllPaintingInWmPaint, True)
SetStyle(ControlStyles.UserPaint, True)

' 初始化主游戏类。
Game = New GameClass(Me, Target)
Game.Initialize(Me.Bounds)

' 显示游戏窗体。
Me.Show()

' 启动主游戏循环。
StartLoop()
End Sub 'New
```

`StartLoop()` 方法是一个非常紧凑的循环，它调用游戏的逻辑和渲染方法。`Application.DoEvents()` 调用处理所有已排队的 Windows 事件消息。`Thread.Sleep(2)` 这行代码允许计算机上的其他进程执行，这样你的游戏就不会完全占用处理器。尝试在打开任务管理器并切换到性能选项卡的情况下，分别运行带有和不带有 `Thread.Sleep()` 调用的游戏，以观察差异。

```
Private Sub StartLoop()
While Created
    Game.MainLoop() ' 执行游戏逻辑。
    Application.DoEvents() ' 处理所有 Windows 事件消息。
    Thread.Sleep(2) ' 将部分 CPU 时间让给其他应用程序。
End While
End Sub 'StartLoop
```

## 为什么循环不同？

细心的读者会注意到，这个游戏循环结构与第 4 章中的 Space Donuts 示例不同。实际上，有几种不同的方式来实现游戏循环，每种方式都在简单性和性能之间有所权衡。原始的 Spacewar 游戏也使用了与这里所示示例完全不同的方法。

## GameClass

`GameClass` 是发生有趣事情的地方。它创建 `DirectDraw` 图形设备，实例化输入、网络和声音处理器，创建飞船，设置游戏选项窗体，启动帧计时器，并处理场景的绘制。

以下是该类的构造函数：

```
Public Sub New(MainClass As MainClass, Owner As Control)
    GameState = GameStates.Loading
    Me.Owner = Owner
    Me.MainClass = MainClass
    Splash = New SplashScreen(Me)
    Splash.ShowDialog()
    GameSettings = New SpaceWar.GameSettings(Me)
    GameSettings.Location = New Point(Owner.Bounds.Right, Owner.Bounds.Top)
    Gravity = GameSettings.Gravity
    GameSpeed = GameSettings.GameSpeed
    BounceBack = GameSettings.Bounce
    InverseGravity = GameSettings.InverseGravity
    BlackHole = GameSettings.BlackHole
    LocalDevice = New Microsoft.DirectX.DirectDraw.Device()
    LocalDevice.SetCooperativeLevel(Owner, _
        Microsoft.DirectX.DirectDraw.CooperativeLevelFlags.Normal)
    DXUtil.Timer(DirectXTimer.Start)
    SpaceWar.RotatableShape.CreateShapes()
    Input = New InputClass(Me.Owner)
    SoundHandler = New SoundHandler(Me.Owner)
    Try
        NetPeer = New PlayClass(Me)
    Catch E As DirectXException
        MessageBox.Show(Owner, E.ToString())
    End Try
End Sub 'New
```

## 初始化 Game 类

`GameClass` 的 `Initialize()` 方法将太阳定位在游戏屏幕中央，创建你的飞船，设置背景星空，并检查网络状态以确定是否应启用游戏设置窗体控件。如果你连接到另一台主机，你的控件将被锁定，只有主机才能设置游戏选项。注意对 `CreateSurfaces()` 的调用。你将 `DirectDraw` 表面的创建放在一个单独的子程序中，这样可以在不重置游戏的情况下再次调用它。每当你的 `DirectDraw` 设备无法访问表面内存时，它会抛出 `SurfaceLost` 异常。你在绘图子程序中捕获此异常，并如下所示再次调用 `CreateSurfaces()`：

```
Public Sub Initialize(Bounds As Rectangle)
    Owner.Bounds = Bounds
    Me.GameState = GameStates.Config
    Me.WindowBounds = Bounds
    CreateSurfaces()
    SunLocation.X = WindowBounds.Left + WindowBounds.Width / 2
    SunLocation.Y = WindowBounds.Top + WindowBounds.Height / 2
    Ship = New Ship(Me)
    Dim Random As New Random(CInt(DateTime.Now.Ticks))
    Ship.ScreenBounds = Bounds
    Ship.SetRandomPosition(True, SunLocation)
    If Nothing <> LocalPlayer.Name And LocalPlayer.Name.Length > 0 Then
        Ship.HostName = LocalPlayer.Name.ToUpper()
    Else
        Ship.HostName = System.Environment.MachineName.ToUpper()
    End If
    Stars = New Stars(Bounds, Constants.NumStars)
    Sun = New Sun(SunLocation, Constants.SunSize)
    GameSettings.ControlsEnabled = True
End Sub 'Initialize
```



