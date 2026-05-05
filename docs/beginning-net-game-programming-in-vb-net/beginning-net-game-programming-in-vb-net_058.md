# 第 3 章

`Device = New Device(Manager.Adapters.Default.Adapter, _`
`DeviceType.Hardware, WinHandle, _`
`CreateFlags.SoftwareVertexProcessing, PresentParams)`
`Device.VertexFormat = CustomVertexFlags`
`Return True`
`Catch`
`End Try`
`End Function`

上述代码中最关键的部分是演示参数的**定义**，它将决定设备的创建方式。让我们逐行分析这段代码。

在代码清单的第一行，你将演示参数创建为 `PresentParameters` 类型的对象：

`Dim PresentParams As New PresentParameters`

接着，你声明要以窗口模式运行。由于没有指定窗口大小，设备将使用目标窗口的整个客户区（由创建 `Device` 时使用的句柄定义）。

`PresentParams.Windowed = True`

在下一行中，你指示设备在执行屏幕翻转时选择最佳的内存分配方式，即使你的后备缓冲区被丢弃。请注意，此选项并非强制丢弃后备缓冲区，它只是告知设备你将在 `Render` 过程中重新创建整个场景，因此在翻转时无需保留后备缓冲区的内容。

`PresentParams.SwapEffect = SwapEffect.Discard`

最后一行指定了后备缓冲区的格式。由于你以窗口模式运行，必须使用当前显示模式的格式，因为窗口将使用与屏幕其他部分相同的分辨率和颜色进行渲染。

`PresentParams.BackBufferFormat = DispMode.Format`

主程序流程之后的**下一个函数**，负责从磁盘加载纹理并创建一个用于显示纹理的方形。要创建这样一个函数，首先请参考“使用灵活顶点格式进行着色和纹理处理”一节中的灵活顶点格式（FVF）定义。你会发现，需要创建一个自定义顶点类型，该类型除了包含 x、y、z 坐标外，还需包含纹理信息。并且，由于你不想进行任何 3D 变换，你需要创建一个带有额外标志（`rhw`，代表“齐次 w 的倒数”）的顶点，以告知设备坐标已经过变换（它们是屏幕坐标）。`VertexFormat` 的定义通过使用一个常量并创建相应的结构体来完成。

```
' 简单的纹理化顶点常量和结构体
Private CustomVertexFlags As VertexFormats = _
    VertexFormats.Transformed Or VertexFormats.Texture1

Private Structure StructCustomVertex
    Public X As Single
    Public Y As Single
    Public Z As Single
    Public rhw As Single
    Public tu As Single
    Public tv As Single
End Structure
```

为了帮助你为每个新顶点填充 `VertexFormat` 结构体，创建一个辅助函数来填充结构体成员并返回该顶点是一个好主意，如下面的代码片段所示：

```
Private Function CreateFlexVertex(X As Single, Y As Single, Z As Single, _
    Rhw As Single, Tu As Single, Tv As Single) As StructCustomVertex
    Dim cv As New StructCustomVertex
    Cv.X = X
    Cv.Y = Y
    Cv.Z = Z
    Cv.Rhw = Rhw
    Cv.Tu = Tu
    Cv.Tv = Tv
    Return Cv
End Function
```

现在，你可以开始考虑 `CreateTextures` 例程了。基于前面展示的基本概念，你可以为该函数创建如下草稿：

1.  定义纹理数组（必须对窗体公开，因为它将在 `Render` 过程中使用）。
2.  为每个数组元素创建纹理。
3.  创建并打开顶点缓冲区。

![Image 57](img/index-203_1.jpg)
![Image 58](img/index-203_2.jpg)
![Image 59](img/index-203_3.jpg)
![Image 60](img/index-203_4.jpg)
![Image 61](img/index-203_5.jpg)
![Image 62](img/index-203_6.jpg)
![Image 63](img/index-203_7.jpg)
![Image 64](img/index-203_8.jpg)
![Image 65](img/index-203_9.jpg)
![Image 66](img/index-203_10.jpg)
![Image 67](img/index-203_11.jpg)

