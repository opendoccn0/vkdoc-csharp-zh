# 第 6 章

该表单由简单的单选按钮和复选框组成。表单本身对游戏一无所知（还记得我们关于解耦的课程吗？），它所做的只是返回关于设置的信息。这些设置存储在 `Main` 类中，将由运行实际游戏的类使用。

说到这个，当前负责所有渲染的类叫做 `D3DBlank.vb`。这显然不行；将其重命名为一个生动、有趣且配得上奥斯卡奖的名字。我们叫它 `GameClass` 吧。好吧，这名字不算性感，但直截了当。

你会注意到启动画面还包含一个 `HelpScreen` 表单。它会打开一个简单的文本框并读取一个名为 `Help.txt` 的文件，该文件向用户提供一些关于如何玩游戏的文本说明。这段文本存储在你的 `Media` 目录中，你将使用该目录存放所有与游戏相关的文件。你还会复用 Space Donuts 游戏中使用的 `MediaUtilities` 类，它允许你创建一个自定义的 `app.config` 文件来指向 `Media` 目录。这对你来说很方便，因为你会为所有 Spacewar3D 步骤使用同一个媒体目录。

现在让我们看看 `Main.vb` 类的代码。

```
Public Class MainClass

    Private Game As GameClass = Nothing

    Private Splash As SplashScreen = Nothing

    Private EnableNetworkSetting As Boolean = False

    Public Property EnableNetwork() As Boolean

        Get

            Return EnableNetworkSetting

        End Get

        Set(ByVal Value As Boolean)

            EnableNetworkSetting = Value

        End Set

    End Property

    Private GameFormSizeSetting As Size

    Public Property GameFormSize() As Size

        Get

            Return GameFormSizeSetting

        End Get

        Set(ByVal Value As Size)

            GameFormSizeSetting = Value

        End Set

    End Property

    Private FullScreenSetting As Boolean = True

    Public Property FullScreen() As Boolean

        Get

            Return FullScreenSetting

        End Get

        Set(ByVal Value As Boolean)

            FullScreenSetting = Value

        End Set

    End Property

    '/ <Summary>

    ' 应用程序的主入口点。

    '/ </Summary>

    Public Shared Sub Main()

        Dim M As New MainClass

    End Sub

    Public Sub New()

        '显示启动画面并确定网络状态

        Splash = New SplashScreen(Me)

        Splash.ShowDialog()

        Try

            Game = New GameClass(`FullScreen`, `GameFormSize`, `EnableNetwork`)

        Catch

        End Try

        If `Game`.`CreateGraphicsSample`() Then

            `Game`.Run()

        End If

    End Sub

End Class
```

这个类相对简单，是启动 `GameClass` 应用程序的主要类。它保留了屏幕尺寸、全屏标志和网络标志，供其他类使用。构造函数会显示启动画面，用于设置 `Main` 类的属性，然后创建一个新的 `GameClass`。请注意，`GameClass` 与 `D3DBlank` 类略有不同，因为你添加了额外的构造函数参数，这些参数将从 `Main` 类传递给它。创建游戏类后，你调用 `CreateGraphicsSample` 方法。不过，你会注意到 `CreateGraphicsSample` 并不存在于 `GameClass` 中。这是因为该方法存在于 `GraphicsSample` 类中，而 `GameClass` 继承自该类。如果你忘记了 `GraphicsSample` 类的结构，以及继承自它的类应该如何运作，请返回本章开头重新复习一下。

最后一个方法包含对 `Game.Run()` 的调用，它同样调用了 `GraphicsSample` 中定义的方法，该方法最终会调用 `GameClass` 中的 `Render` 方法。然而，就像在第 1 步中一样，你仍然什么也没做。

![图 99](img/index-309_1.jpg)