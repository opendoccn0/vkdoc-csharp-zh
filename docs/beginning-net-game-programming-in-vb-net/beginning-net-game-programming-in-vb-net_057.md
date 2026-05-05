# 第 3 章

## 第二步：编写你的第一个窗口化测试

这第一个测试非常重要，因为它将为所有未来的测试和程序奠定基础。因此，你将使其非常简单：只需初始化 Direct3D、创建设备、绘制简单图像并计算帧率。为了让你看到一些变化，你将加载一组图像（作为纹理加载），并逐个将它们渲染到一个正方形（由两个三角形组成）上，从而营造出一个人物行走的视觉效果。

你将使用“创建简单 Direct3D 程序”部分中解释的基本 Direct3D 程序结构，将代码分为两组：

- **在主窗口中（在相应按钮的点击事件中编码）：** 负责创建（和销毁）测试窗口，并调用测试窗口中定义的初始化、终结和渲染例程的代码
- **在测试窗口中：** 所有 Direct3D 例程——初始化、终结和渲染

主窗口的代码与其他测试非常相似，如下所示：

```
Dim WindowTest As New WindowTest
Try
    WindowTest.Show()
    ' 初始化 Direct3D 和设备对象
    If Not WindowTest.InitD3D(WindowTest.Handle) Then
        MessageBox.Show("无法初始化 Direct3D。")
        WindowTest.Dispose()
        Return
    Else
        ' 加载纹理并创建用于显示它们的正方形
        If Not WindowTest.CreateTextures() Then
            MessageBox.Show("无法初始化顶点和纹理。")
            Return
        End If
    End If
    While Not WindowTest.EndTest
        WindowTest.Render()
        ' 帧率计算
        WindowTest.Text = "窗口测试。帧率：" + DirectXLists.CalcFrameRate().ToString()
        Application.DoEvents()
    End While
Finally
    WindowTest.Close()
End Try
```

在渲染过程中，你使用了一个辅助函数`CalcFrameRate`，创建它是为了使代码更简洁。在这个函数中（如下一个代码清单所示），你使用`System.Environment.TickCount`来获取处理器时钟的当前滴答数（精度约为 15 毫秒），从而可以计算帧率。请注意，此函数并非十分精确，但由于你仅使用帧率计算来大致了解绘制场景的速度，并且不会将其包含在最终游戏中，因此我们认为使用它是可行的。

```
Public Shared Function CalcFrameRate() As Integer
    ' 帧率计算
    If System.Environment.TickCount - LastTick >= 1000 Then
        LastFrameRate = FrameRate
        FrameRate = 0
        LastTick = System.Environment.TickCount
    End If
    FrameRate += 1
    Return LastFrameRate
End Function
```

按照刚才展示的代码顺序，让我们看看`WindowTest`类的初始化例程。`InitD3D`过程将创建 Direct3D 对象，根据当前显示模式定义窗口创建的呈现参数，并创建`Device`对象。如果你不理解以下代码的任何部分，请参考本章前面的部分以获取详细解释。

```
Private Device As Device = Nothing

Public Function InitD3D(ByVal WinHandle As IntPtr) As Boolean
    Dim DispMode As DisplayMode = Manager.Adapters(Manager.Adapters.Default.Adapter).CurrentDisplayMode
    Dim PresentParams As New PresentParameters
    ' 定义呈现参数
    PresentParams.Windowed = True
    PresentParams.SwapEffect = SwapEffect.Discard
    PresentParams.BackBufferFormat = dispMode.Format
    ' 尝试创建设备
    Try
        Device = New Device(Manager.Adapters.Default.Adapter, DeviceType.Hardware, WinHandle, CreateFlags.SoftwareVertexProcessing, PresentParams)
        Return True
    Catch
        Return False
    End Try
End Function
```



