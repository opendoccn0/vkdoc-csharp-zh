# 第 2 章

```
If ArrGameField(CurrentLocation.X - 1, _
    CurrentLocation.Y) <= GameObjects.Empty Then
    RandomDirection_result = _
        Sprite.CompassDirections.West
End If
End If
End If
End Select
End If
Return RandomDirection_result
End Function
```

由于 `GameEngine` 中的代码旨在处理游戏的物理逻辑（例如，无论毛毛虫是否正在改变方向，它都会移动它们），因此你需要将基于 AI 移动毛毛虫的代码放在游戏引擎对象之外；你的 `Main` 过程是最佳选择。

另一种有效的方法是将 AI 代码包含在 `Netterpillar` 对象内部——这只是一个选择问题：是使用少量较大的类，还是使用许多较小的类。

## 主程序：最终版本

为了调用 AI 代码，你需要创建一个新过程，该过程将从游戏主循环中调用。如下代码所示，该过程仅遍历 `Netterpillars` 对象，如果它们未死亡且由计算机控制，则将当前方向设置为 `ChooseNetterpillarDirection` 方法的结果：

```
Public Shared Sub MoveComputerCharacters()
    '移动毛毛虫
    Dim I As Integer
    For I = 0 To NetterpillarGameEngine.NetterpillarNumber - 1
        If Not NetterpillarGameEngine.NetterPillars(I).IsDead Then
            ' 计算机控制的毛毛虫的 AI
            If NetterpillarGameEngine.NetterPillars(I).IsComputer Then
                NetterpillarGameEngine.NetterPillars(I).Direction = _
                    ObjAINetterpillar.ChooseNetterpillarDirection( _
                        NetterpillarGameEngine.NetterPillars(I).Location, _
                        NetterpillarGameEngine.NetterPillars(I).Direction)
            End If
        End If
    Next I
End Sub
```

主程序循环应包含一个额外的部分来调用 `MoveComputerCharacters` 过程。

```
While Not NetterpillarGameEngine.GameOver
    MoveComputerCharacters()
    NetterpillarGameEngine.Render()
    Application.DoEvents()
End While
```

至此，编码阶段完成；下一节将建议添加一些代码来完善最终产品。

## 添加收尾工作

在本节中，你将向游戏添加一些额外功能。这些收尾工作虽然简单，但很重要，需要加以考虑。

### 编写游戏暂停功能

与 `.Nettrix` 游戏一样，你可以插入代码，在按下 `Esc` 键时暂停（并重新开始）游戏。这个基本的改进如下所示：

```
Sub GameField_KeyDown(Sender As Object, E As Forms.KeyEventArgs) _
    Handles MyBase.KeyDown
    ...
    Case Keys.Escape
        MainGame.NetterpillarGameEngine.Paused = Not
            MainGame.NetterpillarGameEngine.Paused
        If MainGame.NetterpillarGameEngine.Paused Then
            Me.Text = ".Netterpillars - 按 ESC 继续"
        Else
            Me.Text = ".Netterpillars"
        End If
    ...
End Sub
```

我们还需要在游戏循环中包含一个测试，以避免游戏在暂停时运行。

```
While Not NetterpillarGameEngine.GameOver
    If Not NetterpillarGameEngine.Paused Then
        MoveComputerCharacters()
        NetterpillarGameEngine.Render()
        LastTick = System.Environment.TickCount
    End If
    Application.DoEvents()
End While
```

### 控制游戏速度

根据每台计算机的视频渲染速度，`.Netterpillars` 可能会以无法正常游戏的速度运行。我们可以通过强制设置最大帧率来避免这种情况，只需对 `Main` 过程进行简单更新即可。每秒 10 帧提供了合适的游戏速度，但可以通过设置 `DesiredFrameRate` 变量的值轻松调整。

```
Dim DesiredFrameRate As Integer = 10
...
While Not NetterpillarGameEngine.GameOver
    If Not NetterpillarGameEngine.Paused Then
        ' 强制最大帧率为每秒 10 帧
        If System.Environment.TickCount - LastTick >= 1000 / DesiredFrameRate Then
            MoveComputerCharacters()
            NetterpillarGameEngine.Render()
            LastTick = System.Environment.TickCount
        End If
    End If
    Application.DoEvents()
End While
...
```

### 改进游戏结束画面

你的游戏结束例程也需要改进。一个好的游戏程序员不应忘记，一个好的游戏结局远比一个漂亮的介绍画面重要得多。玩家完成游戏的所有努力都应该得到回报；让玩家花费数天数夜完成游戏却得不到任何成就感，这是非常令人沮丧的。在这个游戏中，游戏结束消息框就是这种令人沮丧的情况之一。虽然高分榜会更好，但至少让我们给玩家一些关于游戏结果以及他们表现如何的反馈。

![图 41](img/index-159_1.jpg)

你可以通过创建一个新的游戏结束窗口来实现这一点，你可以在其中显示一些游戏统计数据，如图 2-18 所示。

**图 2-18.** 游戏结束画面

此画面可以访问公共变量 `ObjGameEngine`，并收集关于玩家以及游戏结束时他们的毛毛虫长度的信息。

要加载带有统计数据的标签，你必须访问每个 `netterPillars` 对象，检查 `IsComputer` 属性和 `NetterBodyLength` 属性。

你需要避免未设置的对象（请记住，玩家可以与任意数量的对手对战，从 0 到 3 个）。

下一个代码示例中的三元运算符（必须放置在窗口的 `Load` 事件中）对 .NET 来说并不新鲜，尽管它们并不常用，因为有时它们会导致代码更复杂。三元运算符测试第一个参数（一个表达式），如果为真，则返回第二个参数；否则返回最后一个参数。

```
LblPlayer1Length.Text = _
    MainGame.NetterpillarGameEngine.NetterPillars(0).NetterBodyLength.ToString()
LblPlayer1Is.Text = _
    IIf(MainGame.NetterpillarGameEngine.NetterPillars(0).IsComputer, _
        "计算机", "人类")
If Not (MainGame.NetterpillarGameEngine.NetterPillars(1) Is Nothing) Then
    LblPlayer2Length.Text = _
        MainGame.NetterpillarGameEngine.NetterPillars(1).NetterBodyLength.ToString()
    LblPlayer2Is.Text = _
        IIf(MainGame.NetterpillarGameEngine.NetterPillars(1).IsComputer, _
            "计算机", "人类")
Else
```



## 第 2 章

`LblPlayer2Length.Text = "-"`

`LblPlayer2Is.Text = "-"`

`End If`

```
If Not (MainGame.NetterpillarGameEngine.NetterPillars(2) Is Nothing) Then
    LblPlayer3Length.Text = MainGame.NetterpillarGameEngine.NetterPillars(2).NetterBodyLength.ToString()
    LblPlayer3Is.Text = IIf(MainGame.NetterpillarGameEngine.NetterPillars(2).IsComputer, "Computer", "Human")
Else
    LblPlayer3Length.Text = "-"
    LblPlayer3Is.Text = "-"
End If

If Not (MainGame.NetterpillarGameEngine.NetterPillars(3) Is Nothing) Then
    LblPlayer4Length.Text = MainGame.NetterpillarGameEngine.NetterPillars(3).NetterBodyLength.ToString()
    LblPlayer4Is.Text = IIf(MainGame.NetterpillarGameEngine.NetterPillars(3).IsComputer, "Computer", "Human")
Else
    LblPlayer4Length.Text = "-"
    LblPlayer4Is.Text = "-"
End If
```

在主程序的最终版本中，你必须将对游戏结束消息框的调用替换为对游戏结束窗体的 `ShowDialog` 方法的调用。

### 为垃圾回收编写代码

一项技术改进是通过在 `Render` 方法末尾调用 `System.GC` 对象的 `Collect` 方法来提高垃圾回收的速度，如下所示：

```
public Sub Render()
    ...
    System.GC.Collect()
End Sub
```

![图 42](img/index-161_1.jpg)

4010ch02.qxd 8/20/04 2:25 PM 第 139 页

**.Netterpillars：人工智能与精灵** **注意**

*.NET Framework 提供了一个高级垃圾回收器，可以释放程序中所有遗留对象所占用的内存。垃圾回收发生在系统空闲时间，但你可以通过调用 `Collect` 方法来强制其运行。如果你处理大量内存分配和重新分配（例如，在游戏对象的每个 `Draw` 方法中处理 `Graphics` 对象时），这是一种良好的实践。*

**总结**

在本章中，通过 .Netterpillars 游戏示例，我们探讨了与游戏编程相关的一些额外概念，包括：

-   面向对象编程与分析的基本概念
-   人工智能的基本概念，以及如何实现它来解决游戏编程中不同挑战的思路
-   游戏 AI 与游戏物理之间的区别
-   如何创建基础对象库并在游戏中使用其派生类
-   当需要绘制带有透明颜色的图像时，如何使用 GDI+ 实现高性能绘图
-   如何创建由计算机控制的角色，使其像玩家控制的角色一样与游戏引擎交互，并遵循相同的物理限制

在下一章中，我们将通过一个示例程序向你介绍 DirectX 图形的使用，该程序将测试 Direct3D 的许多基本功能，以便你可以在后续章节的示例游戏以及你自己的游戏中使用这些概念。

![图 43](img/index-162_1.jpg)

4010ch03.qxd 8/20/04 2:26 PM 第 141 页

## 第 3 章

### 托管 DirectX 入门：Direct3D 基础与 DirectX 对比 GDI+

**DIRECTX 指的是微软创建的一系列 API 和技术**，帮助开发者更直接地访问计算机的硬件特性。

它最初于 1996 年发布，旨在让游戏程序员无需退出 Windows 进入 DOS 模式即可访问图形硬件。从 2002 年开始，微软发布了一个 DirectX 版本，允许开发者使用 .NET 语言（如 C#、Visual Basic .NET 和托管 C++）访问 DirectX 库，这通常被称为*托管 DirectX*（微软和开发者常使用缩写 MDX）。

本章将带你初步了解 DirectX 的图形组件，并教你 DirectX 与 GDI+ 在图形编程方面的一些区别。不过，我们将采用与其他章节不同的方法：本章没有示例游戏，而是专注于 DirectX（特别是 Direct3D）的基本功能，以及如何完成其初始化例程，创建一个演示这些功能的示例应用程序。

正如你将在“应用程序提案”一节中看到的，示例应用程序将包含一个主窗口，用于显示你的 3D 板能力，以及一组独立的窗口，每个窗口将测试一个特定功能，例如灯光的使用、3D 变换和全屏绘图。在每个测试窗口中，我们将依次展示一个行走的人（如图 3-1 所示）的绘图，从而营造出运动的错觉。

*图 3-1. 行走的人，作为本章的示例应用程序展示* 141

4010ch03.qxd 8/20/04 2:26 PM 第 142 页



