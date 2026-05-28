# 第 4 章

根据特定触发条件手动推进精灵帧。不过，对于示例应用程序而言，你将基于时间周期来制作精灵动画。一旦掌握了这项技术，其他方法就变得简单了。

其中的关键在于，你需要独立于渲染循环（位于`OnPaint`方法中）来追踪时间进度。在编写 VB 代码时，有三种追踪时间进度的技术：

- `System.Windows.Forms.Timer`：你在.Nettrix 游戏中用过这个控件，但它存在时间分辨率极低的问题。该计时器的最佳精度仅为 1/18 秒。对于以每间隔 1/10 秒运行的.Nettrix 游戏来说尚可，但总体而言不适合游戏编程。

- `TimeGetTime`：这个 Windows DLL 调用在某些操作系统上可提供高达 1 微秒的精度，但在 Windows NT 系统上可能达到 5 微秒或更高。

- `System.TickCount`：`TickCount`返回一个表示系统毫秒流逝的数字。

- `QueryPerformanceCounter`：这是计时器中的“终极利器”，分辨率低于 1 微秒。许多游戏都基于此机制构建。

每种技术都有其权衡，但分辨率最高的是`QueryPerformanceCounter`。其缺点在于编写起来稍显棘手，因为它需要调用 Windows 中的底层 DLL。幸运的是，`HighPerformanceTimer`类已经为你解决了这个难题。这本质上就是`DXUtil`类中的计时操作——如果你在 Visual Studio 中运行 DirectX 源代码向导，就能找到这个类。我们将计时器从`DXUtil`类的其余部分中分离出来，并添加了几个额外的方法，从而形成了一个便捷、灵活的计时器类。你基本上只需要使用计时器的三个操作。前两个是`Start()`和`Stop()`方法，它们的作用不言自明。另一个是属性`ElapsedTime`，它返回一个浮点数值，表示自上次调用`ElapsedTime`以来经过的总秒数（小数部分）。

现在你已经解决了计时问题，接下来需要编写代码，让精灵在足够多的秒数（小数部分）流逝后跳转到下一帧。为了实现平滑过渡，你需要为每个精灵选择最合适的动画速率（只有 4 帧的精灵可能应该比有 30 帧的精灵以更快的速率进行动画，但正确答案是：以最适合你游戏的方式为准）。在本例中，你将每 1/30 秒推进一次精灵帧。为此，你需要在精灵程序中创建一个`AnimationRate`常量，如下所示：

```vb
Private FrameRate As Single = 1F / 30F '每秒 30 次
```

设置好速率后，你还需要添加几个步骤。这些步骤的完整版本位于`Step3.cs`文件中。你可以自行修改`Step2.cs`，或者直接从项目中排除`Step2.cs`并添加`Step3.cs`，具体操作如下：

1. 创建并启动一个`HighPerformanceTimer`实例。

2. 追踪时间进度。

3. 当足够的时间流逝后，切换到下一帧。

你可能还记得，一旦在`Main()`方法中触发了`Application.Run(frm)`，就会调用`OnPaint`事件。这意味着你需要在`InitializeGraphics()`方法的末尾启动计时器，以便计时器尽可能从接近零的时刻开始。计时器的对象声明如下所示：

```vb
Private Hrt As New HighResolutionTimer()
```

并且你将在`InitializeGraphics`的末尾像这样启动计时器：

```csharp
Hrt.Start();
```

在每次`OnPaint()`调用开始时，你可以通过查询计时器的`ElapsedTime`属性来了解自上次`OnPaint()`调用以来经过了多少时间。

```csharp
DeltaTime = Hrt.ElapsedTime;
```

你将使用`DeltaTime`值将其传递给各个类。这样每个精灵就能知道经过了多少时间。

现在创建一个更新方法，在获取到经过的时间后立即调用它。该方法将帮助你决定是否将精灵推进到下一帧。请特别注意使用除法和取模运算符计算正确行号和列号的技术。

```vb
Public Overridable Sub UpdateSprite(ByVal DeltaTime As Single)
    FrameTrigger += DeltaTime

    '是否移动到下一帧？
    If FrameTrigger >= FrameRate Then
        FrameTrigger = 0.0F
        Frame += 1

        If Frame = ActualTileSet.NumberFrameColumns * _
            ActualTileSet.NumberFrameRows Then
            Frame = 0 '循环回到开头
        End If
    End If
    '现在更改图像的位置
```

![图片 82](img/index-237_1.jpg)