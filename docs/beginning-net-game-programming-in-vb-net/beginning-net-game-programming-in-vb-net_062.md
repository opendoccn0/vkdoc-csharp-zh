# 第 3 章



### 第五步：更改漫反射颜色

你可以使用之前为测试窗口模式 DirectX 而创建的相同代码来进行漫反射光照测试。

虽然测试漫反射光照只需将灵活顶点格式修改为支持每个顶点的颜色值，并为顶点设置这些值，但我们将沿用现有项目，创建一个光照控制窗口，在其中可以为每个顶点选择光照颜色的 RGB 分量。

如图 3-20 所示，光照控制窗口由四个选项卡组成，每个选项卡有三个数值调节控件。我们将这些控件命名为：第一个顶点对应的 `Red1`、`Green1`、`Blue1`，一直到第四个顶点对应的 `Red4`、`Green4`、`Blue4`。我们将直接使用每个控件的值来定义顶点的颜色。

将第一个示例转换为实现光照控制的步骤如下：

1.  调整顶点缓冲区创建中使用的灵活顶点格式结构和常量，使其能够接受每个顶点的颜色分量。
2.  调整辅助函数 `CreateFlexVertex`，使其接受颜色参数。
3.  调整 `SquareVertices` 函数，使用数值调节控件定义的颜色来创建顶点。
4.  调整按钮点击过程，创建控制窗口和测试窗口，并初始化顶点颜色的值。
5.  创建一个事件过程，当任何顶点的任何颜色分量发生变化时，更新顶点颜色。

**注意**

*前两步是关联的；每次更改结构时，都需要更改常量和辅助函数（在下一个测试中处理矩阵时，你会再次执行此操作）。*

实现光照控制的新代码如下所示：

```
Private customVertex As VertexFormats = _
    VertexFormats.Transformed Or VertexFormats.Diffuse Or VertexFormats.Texture1
```

```
Private Structure StructCustomVertex
    Public X As Single
    Public Y As Single
    Public Z As Single
    Public Rhw As Single
    Public Color As Integer
    Public Tu As Single
    Public Tv As Single
End Structure
```

```
Function CreateFlexVertex(X As Single, Y As Single, Z As Single, _
    Rhw As Single, Color As Color, Tu As Single, Tv As Single) _
    As StructCustomVertex
    Dim custVertex As New StructCustomVertex
    CustVertex.X = X
    CustVertex.Y = Y
    CustVertex.Z = Z
    CustVertex.Rhw = Rhw
    CustVertex.Color = Color.ToArgb()
    CustVertex.Tu = Tu
    CustVertex.Tv = Tv
    Return CustVertex
End Function
```

`SquareVertices` 函数将与之前示例（全屏示例除外）中使用的相同，唯一更新是在调用 `CreateFlexVertex` 辅助函数时传递颜色参数。

为了定义颜色，你将使用之前用过的 `Color.FromARGB` 函数（在清除设备时选择蓝色时使用过）。

```
Private Sub SquareVertices(ByVal Vertices() As StructCustomVertex)
    ' 创建一个正方形，由两个三角形组成
    Vertices(0) = CreateFlexVertex(60, 60, 0, 1, Color.FromArgb( _
        CInt(RedTrackBar1.Value), CInt(GreenTrackBar1.Value), _
        CInt(BlueTrackBar1.Value)), 0, 0)
    Vertices(1) = CreateFlexVertex(240, 60, 0, 1, Color.FromArgb( _
        CInt(RedTrackBar2.Value), CInt(GreenTrackBar2.Value), _
        CInt(BlueTrackBar2.Value)), 1, 0)
    Vertices(2) = CreateFlexVertex(60, 240, 0, 1, Color.FromArgb( _
        CInt(RedTrackBar3.Value), CInt(GreenTrackBar3.Value), _
        CInt(BlueTrackBar3.Value)), 0, 1)
    Vertices(3) = CreateFlexVertex(240, 240, 0, 1, Color.FromArgb( _
        CInt(RedTrackBar4.Value), CInt(GreenTrackBar4.Value), _
        CInt(BlueTrackBar4.Value)), 1, 1)
End Sub
```

测试启动过程（在主窗体的按钮点击事件中定义）与你之前看到的非常相似：它遵循相同的结构，但会同时创建测试窗口和控制窗口，并特别注意将所有数值调节控件的值初始化为 255，以便用白色光照亮顶点，这样行走小人图像一开始就不会出现颜色失真（默认值为零，这会导致你什么都看不到）。

```
Sub CmdLight_Click(Sender As Object, E As EventArgs) Handles CmdLight.Click
    Dim WinLightControl As New LightControl
    Dim lightTest As New LightTest
    Try
        WinLightControl.Show()
        LightTest.Show()
        ' 初始化 Direct3D 和设备对象
        If Not WinLightControl.InitD3D(lightTest.Handle) Then
            MessageBox.Show("无法初始化 Direct3D。")
            WinLightControl.Dispose()
        Else
            ' 加载纹理并创建顶点
            If Not WinLightControl.CreateTextures() Then
                MessageBox.Show("无法初始化纹理或顶点")
                WinLightControl.DisposeD3D()
                WinLightControl.Dispose()
            End If
        End If
        ' 所有顶点初始化为全白光
        WinLightControl.RedTrackBar1.Value = 255
        WinLightControl.GreenTrackBar1.Value = 255
        WinLightControl.BlueTrackBar1.Value = 255
        WinLightControl.RedTrackBar2.Value = 255
        WinLightControl.GreenTrackBar2.Value = 255
        WinLightControl.BlueTrackBar2.Value = 255
        WinLightControl.RedTrackBar3.Value = 255
        WinLightControl.GreenTrackBar3.Value = 255
        WinLightControl.BlueTrackBar3.Value = 255
        WinLightControl.RedTrackBar4.Value = 255
        WinLightControl.GreenTrackBar4.Value = 255
        WinLightControl.BlueTrackBar4.Value = 255
        ' 如果两个窗口中的任何一个按下 ESC 键，则结束测试
        While Not WinLightControl.EndTest And Not lightTest.EndTest
            WinLightControl.Render()
            ' 帧率计算
            LightTest.Text = "光照测试. 帧率: " + _
                DirectXLists.CalcFrameRate().ToString()
            Application.DoEvents()
        End While
    Finally
        LightTest.Close()
    End Try
End Sub
```

使代码完全可用的最后一步是，每当一个顶点颜色发生变化时，调用更新顶点颜色的函数。由于 `CreateVertices` 过程直接读取控件的值，你只需在处理所有数值调节控件值更改的事件中调用此过程即可：

```
private Sub Color_TextChanged(object sender, System.EventArgs e) _
    Handles RedTrackBar1.ValueChanged, GreenTrackBar1.ValueChanged, _
    BlueTrackBar1.ValueChanged, RedTrackBar2.ValueChanged, _
    GreenTrackBar2.ValueChanged, BlueTrackBar2.ValueChanged, _
    RedTrackBar3.ValueChanged, GreenTrackBar3.ValueChanged, _
    BlueTrackBar3.ValueChanged, RedTrackBar4.ValueChanged, _
    GreenTrackBar4.ValueChanged, BlueTrackBar4.ValueChanged
    CreateVertices()
End Sub
```

现在运行你的程序，并尝试调整顶点光照颜色。

图 3-29 显示了一个颜色失真的示例窗口。

*图 3-29. 你的老朋友——行走在迪斯科舞厅的小人*



### 第六步：测试矩阵变换

根据本章前文的讨论，调整示例以测试矩阵变换，将是你最后也是最艰巨的挑战；但如果你遗漏了之前某些要点，这将是巩固概念的最佳方式。

由于你将在多个过程中面临大量修改，让我们先看看这个示例的所有代码，从顶点定义开始。你将不再使用之前见过的灵活顶点格式结构，而是改用 Managed DirectX 中定义的几种预定义顶点格式之一。在此例中，你需要使用一种支持位置和纹理的简单顶点格式，但将放弃之前示例中用于指示屏幕坐标（已变换）的 `rhw` 参数。在本示例中，你将测试从世界坐标到屏幕坐标的所有变换。这种格式在 `CustomVertex` 类中被定义为静态类型 `PositionedTextured`，其中包含 `x`、`y`、`z` 坐标值，以及 `tu` 和 `tv` 纹理坐标值。

现在，不再调用 `CreateFlexVertex` 方法，而是直接调用自定义顶点构造函数，如下所示：

```
CustomVertex.PositionedTextured Cv =
New CustomVertex.PositionTextured(0, 0, 0, 0, 0)
```

回到第一个示例，注意你有一个初始化函数和一个终结函数，它们分别创建所需对象并在窗口关闭时销毁它们。虽然 `DisposeD3D` 终结过程无需修改（它只是释放所有对象），但本示例的 `InitD3D` 过程值得仔细审视，因为其中有一些重要修改，在后续代码中以粗体显示：

```
Public Function InitD3D(ByVal WinHandle As IntPtr) As Boolean
    Dim DispMode As DisplayMode = _
        Manager.Adapters(Manager.Adapters.Default.Adapter).CurrentDisplayMode
    Dim PresentParams As New PresentParameters

    ' 定义呈现参数
    PresentParams.Windowed = True
    PresentParams.SwapEffect = SwapEffect.Discard
    PresentParams.BackBufferFormat = DispMode.Format
    PresentParams.EnableAutoDepthStencil = True
    PresentParams.AutoDepthStencilFormat = DepthFormat.D16

    ' 尝试创建设备
    Try
        Device = New Device(Manager.Adapters.Default.Adapter, _
            DeviceType.Hardware, WinHandle, _
            CreateFlags.SoftwareVertexProcessing, PresentParams)

        ' 关闭剔除 => 三角形正面和背面均可见
        Device.RenderState.CullMode = Cull.None
        ' 关闭 D3D 光照
        Device.RenderState.Lighting = False
        ' 开启 Z 缓冲
        Device.RenderState.ZBufferEnable = True
        Device.VertexFormat = customVertex

        ' 设置投影矩阵为正交视图
        Device.Transform.Projection = Matrix.OrthoLH(300, 200, -200, +200)
        Return True
    Catch
    End Try
End Function
```

由于你现在工作在 3D 世界中，需要指示 Direct3D 计算哪些绘制图元显示、哪些不显示。这通过将呈现参数的 `EnableAutoDepthStencil` 成员设置为 `true`（是的，你需要使用深度模板），并将 `AutoDepthStencilFormat` 设置为 `DepthFormat.D16`（计算中将使用 16 位，因为这是当前 3D 显卡最常支持的值）来实现。你还需要为设备开启 z 缓冲（深度缓冲或深度模板的另一种叫法）计算。

这里还有两个重要设置：一个禁用绘制图元剔除（这样纹理将绘制在正面），另一个关闭 3D 世界的光照（换句话说，即指示设备对所有物体进行均匀光照）。一个不错的测试方法是注释掉这些行中的每一行，并观察产生的效果。

最后一行粗体代码定义了一个正交投影矩阵，用于将世界坐标转换为屏幕坐标，视口宽度为 300 像素，高度为 200 像素。这是最简单的投影类型，但 z 轴平移将不会产生效果（你不会看到立方体在远离屏幕时变小）。

初始化对象后，你需要加载顶点和纹理。你可以创建一个 `CreateCube` 函数，该函数将初始化并锁定顶点缓冲区，然后调用顶点缓冲区事件处理程序 `OnVertexBufferCreate` 为所有顶点赋予初始值。该处理程序被设置为在顶点缓冲区需要重新创建时（例如，每当设备重置时）进行响应。

```
Public Function CreateCube() As Boolean
    Try
        Dim TxName As String
        Dim I As Integer
        For I = 1 To 10
            TxName = Application.StartupPath + "\Walk" + i.ToString() + ".bmp"
        Next
    Catch
    End Try
End Function
```



