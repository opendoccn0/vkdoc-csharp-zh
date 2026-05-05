# 第 2 章

点击`Config`按钮可显示配置界面，如下方代码所示。同时，`Exit`按钮的点击事件中也必须包含关闭窗口的代码。

```
Sub CmdConfig_Click(Sender As System.Object, E As System.EventArgs) _
Handles CmdConfig.Click
    Dim WinConfig As Config
    WinConfig = New Config
    WinConfig.ShowDialog()
    WinConfig.Dispose()
End Sub
```

## 为启动界面编写代码

现在是时候为你的游戏创建一个启动界面了。我们的建议如图 2-17 所示，但你可以自由发挥艺术天赋进行改进。

*图 2-17. .Netterpillars 的启动画面*

必须修改`Main`过程，使其与项目阶段创建的工作流程图保持一致。

```
4010ch02.qxd 8/20/04 2:25 PM Page 127
*.Netterpillars: Artificial Intelligence and Sprites*
Public Overloads Shared Sub Main(ByVal Args() As String)
    Dim WinSplash As Splash
    Dim WinGameField As GameField
    Dim WinGameOver As New GameOver
    Dim LastTick As Integer = 0
    ' 创建游戏引擎对象
    NetterpillarGameEngine = New GameEngine
    WinSplash = New Splash
    While WinSplash.ShowDialog() = DialogResult.OK
        WinGameField = New GameField
        WinGameField.Show()
        Application.DoEvents()
        '创建背景图像的副本，以便擦除精灵
        GameEngine.BackgroundImage = _
            CType(WinGameField.PicGameField.Image.Clone(), Image)
        NetterpillarGameEngine.CreateGameField(WinGameField.PicGameField.Handle)
        While Not NetterpillarGameEngine.GameOver
            NetterpillarGameEngine.Render()
            LastTick = System.Environment.TickCount
            Application.DoEvents()
        End While
        WinGameOver.ShowDialog()
        WinGameField.Dispose()
    End While
    NetterpillarGameEngine = Nothing
    WinSplash.Dispose()
    WinGameOver.Dispose()
End Sub
```

就是这样。现在你可以尝试不同的场地大小、蘑菇数量和毛毛虫数量了。但玩过几次后，你很快会发现，如果第二次运行游戏时没有更改任何配置，你的属性不会被重置；因此，你会以上次剩余的蘑菇数量（即，不包括已被吃掉的蘑菇）开始游戏。更糟糕的是：如果每次游戏都重新创建游戏场地界面，你的句柄（传递给`ObjGameEngine`构造函数的那个）就会失效。

由于你不能简单地将`ObjGameEngine`的创建移到循环内部（你在配置界面中需要它，而且如果重新创建该对象，之前的配置将会丢失），一个解决方案是创建一个新的方法来重置游戏变量，该方法可以在程序`Game Over`循环之后立即调用。

你可以将此方法命名为`CreateGameField`，并将构造函数中的所有代码（包括接收窗口句柄的参数）都移到该方法中。

```
4010ch02.qxd 8/20/04 2:25 PM Page 128
```

