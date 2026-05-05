# 第 3 章

帧数越多，最终动画就越平滑，所需的帧率也越高。对于这个特定的行走小人动画，获得最佳效果的帧率仅为 10 帧/秒。因此，你将使用这个值。

在下面的代码示例中，你通过使用 `DesiredFrameRate` 变量设置帧数来定义动画的帧率：

```
Dim desiredFrameRate As Integer = 10
Dim lastTick As Integer = 0
While Not WindowTest.EndTest
    ' 强制最大帧率为每秒 10 帧
    If System.Environment.TickCount - lastTick >= 1000 / desiredFrameRate Then
        WindowTest.Render()
        ' 帧率计算
        WindowTest.Text = "窗口测试。帧率：" + _
            DirectXLists.CalcFrameRate().ToString()
        LastTick = System.Environment.TickCount
    End If
    Application.DoEvents()
End While
```

结果（以固定帧率绘制的屏幕，以及以正常速度行走的小人）如图 3-32 所示。

*图 3-32. 你的行走小人跑累了，现在以慵懒的 10 帧/秒速度行走。*

请注意，循环仍然以全速运行。在你的测试中，当不进行渲染时，循环所做的只是处理应用程序事件，但你可以在这个 `if` 语句中使用一个 `else` 子句，仅在屏幕未被绘制时处理任何内部计算。基本思路如下代码所示：

```
If (System.Environment.TickCount - LastTick >= 1000 / DesiredFrameRate) then
    '执行游戏场景渲染。
else
    '执行游戏物理计算。
    '计算碰撞。
    '初始化任何有助于场景更快绘制的内容。
    '等等。
End If
```

## 更多关于 DirectX 和 GDI+ 的内容

在学习了基础知识并了解了 DirectX 世界背后的强大功能之后，是时候思考 GDI+ 和 DirectX 如何协同工作，以及如何选择其中一种（或两者）作为游戏项目的基础技术了。

总的来说，可以说 GDI+：

-   是一种绘制 2D 图形的技术
-   是在 Windows 中工作的“原生”库
-   更容易移植到其他设备（如 Pocket PC）
-   即使存在硬件加速器，也不会使用任何扩展图形或加速功能
-   易于使用

可以说 DirectX：

-   主要面向 3D 图形处理，但具有许多可用于 2D 图形的功能
-   运行游戏有特殊要求（需要安装）
-   更容易移植到 Xbox 游戏机
-   可以利用图形加速设备的所有功能
-   入门需要多花一点功夫

