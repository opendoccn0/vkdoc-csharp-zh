# 第 3 章

4.  定义顶点。
5.  关闭缓冲区。

你将使用的纹理展示了一个行走的人的草图，编号从 `walk1.bmp` 到 `walk10.bmp`，如图 3-24 所示。

接下来是上述步骤的代码。

**注意：** 请注意，你创建了一个单独的函数来生成顶点，这使得代码更具可读性，并且更容易通过不同的顶点进行扩展。

*图 3-24. 行走的人纹理，从 `walk1.bmp` 到 `walk10.bmp`（由 Igor Sinkovec 提供）*

```
Private NumVerts As Integer = 4
Private VertBuffer As VertexBuffer = Nothing
Private Textures(10) As Texture

Public Function CreateTextures() As Boolean
    Dim Verts() As StructCustomVertex
    Try
        Dim TextureFile As String
        ' 加载纹理，文件名为 "walk1.bmp" 到 "walk10.bmp"
        Dim I As Integer
        For I = 1 To 10
            TextureFile = Application.StartupPath + _
                "\Walk" + I.ToString() + ".bmp"
            Textures((i - 1)) = TextureLoader.FromFile(Device, TextureFile)
        Next I

        ' 定义顶点缓冲区以容纳我们的自定义顶点
        VertBuffer = New VertexBuffer(GetType(StructCustomVertex), NumVerts, _
            Device, Usage.WriteOnly, CustomVertexFlags, Pool.Default)

        ' 锁定内存，这将返回要填充的数组
        Verts = VertBuffer.Lock(0, 0)

        ' 定义顶点
        SquareVertices(Verts)

        ' 解锁缓冲区会将我们的顶点信息保存到设备
        VertBuffer.Unlock()

        Return True
    Catch
    End Try
End Function

Private Sub SquareVertices(ByVal Vertices() As StructCustomVertex)
    ' 创建一个方形，由两个三角形组成
    Vertices(0) = CreateFlexVertex(60, 60, 0, 1, 0, 0)
    Vertices(1) = CreateFlexVertex(240, 60, 0, 1, 1, 0)
    Vertices(2) = CreateFlexVertex(60, 240, 0, 1, 0, 1)
    Vertices(3) = CreateFlexVertex(240, 240, 0, 1, 1, 1)
End Sub
```

加载完所有纹理和顶点后，你现在需要做的就是编写 `Render` 过程来一次加载一个纹理，以及一个用于释放已使用对象的终结例程。`Render` 例程遵循场景开始、结束和呈现的结构，如前所示。

```
Private Shared X As Integer = 0

Public Sub Render()
    If Device Is Nothing Then
        Return
    End If

    ' 用蓝色清除设备
    Device.Clear(ClearFlags.Target, Color.FromArgb(0, 0, 255).ToArgb(), 1.0F, 0)
    Device.BeginScene()

    ' 一次显示一个纹理，以创建行走人物的错觉
    Device.SetTexture(0, Textures(X))
    X = IIf(X = 9, 0, X + 1) '如果 X 等于 9，则设为 0，否则 X 加 1

    ' 定义应使用的顶点缓冲区
    Device.SetStreamSource(0, VertBuffer, 0)
    Device.VertexFormat = CustomVertexFlags

    ' 绘制顶点缓冲区中的顶点，将它们渲染为
    ' 三角形条带，并使用给定的纹理
```



## 第 3 章

`Device.DrawPrimitives(PrimitiveType.TriangleStrip, 0, NumVerts - 2)`  
`Device.EndScene()`

```
' 使用额外的 try-catch 防止设备释放时出现任何错误
Try
    ' 呈现渲染后的场景
    Device.Present()
Catch
End Try
End Sub
```

请注意，我们在此处并未提及任何关于后台缓冲区或屏幕交换（翻转）操作的内容，那么为什么在创建 `Device` 对象时需要考虑这些呢？实际上，所有操作都已在此处完成，只是由设备在后台执行：使用 `Clear` 命令清除后台缓冲区，使用 `BeginScene` 方法锁定缓冲区以进行绘制，使用 `EndScene` 函数渲染场景后解锁缓冲区，最后使用 `Present` 方法将其翻转至屏幕（可能还会丢弃）。

最后的例程仅释放了之前函数中创建的所有对象，当 `WindowTest` 窗体退出或关闭时，主程序会自动调用该例程。

```
Public Sub DisposeD3D()
    Dim I As Integer
    For I = 0 To 9
        If Not (Textures(i) Is Nothing) Then
            Textures(I).Dispose()
            Textures(I) = Nothing
        End If
    Next I
    If Not (VertBuffer Is Nothing) Then
        VertBuffer.Dispose()
        VertBuffer = Nothing
    End If
    If Not (Device Is Nothing) Then
        Device.Dispose()
        Device = Nothing
    End If
End Sub
```

最后一个函数结束了示例。在编写一个简单的退出例程（当按下 `Esc` 键时结束窗体）后，您可以运行示例并查看结果，如图 3-25 所示。

![Image 68](img/index-206_1.jpg)

4010ch03.qxd 8/20/04 2:26 PM Page 185

*托管 DirectX 第一步：Direct3D 基础与 DirectX vs. GDI+*

```
Sub WindowTest_KeyDown(sender As Object, e KeyEventArgs) Handles MyBase.KeyDown
    If E.KeyCode = Keys.Escape Then
        ActualEndTest = True
    End If
End Sub
```

*图 3-25. 运行您的第一个 DirectX 程序*

### 第三步：创建全屏示例

要使示例在全屏模式下运行，您只需更改 `InitD3D` 例程中的呈现参数。为了使所有示例代码段彼此分离，您将在主窗口中创建一个新按钮来触发全屏模式。由于大部分代码相同，您可以复制窗口模式下的所有代码，然后应用以下更新。

让我们逐行分析设置呈现参数的代码。

初始行与窗口模式相同；只需收集当前显示模式的信息并创建呈现参数对象。

```
Dim DispMode As DisplayMode = _
    Manager.Adapters(Manager.Adapters.Default.Adapter).CurrentDisplayMode
Dim PresentParams As New PresentParameters
```

![Image 69](img/index-207_1.jpg)

4010ch03.qxd 8/20/04 2:26 PM Page 186

## 第 3 章

定义之后，您需要设置创建后台缓冲区的参数。

在此示例中，您将使用当前的格式、宽度和高度（必须指定这三个参数）；但您也可以使用主屏幕“显示模式”列表中显示的任何格式或分辨率。

```
PresentParams.BackBufferFormat = DispMode.Format
PresentParams.BackBufferWidth = DispMode.Width
PresentParams.BackBufferHeight = DispMode.Height
```

最后一行与窗口模式中的相同：它将翻转操作设置为性能最佳的方式，指示设备无需关心保留后台缓冲区。

```
PresentParams.SwapEffect = SwapEffect.Discard
```

**注意**

*使用 `Discard` 交换效果会强制仅使用一个后台缓冲区，因此您无需将 `BackBufferCount` 属性设置为 1。您也无需担心将 `Windowed` 属性设置为 false，因为全屏运行是默认设置。*

这足以让您的代码在全屏模式下运行，但您可以在 `SquareVertices` 函数中进行一个简单的改进，创建一个覆盖整个屏幕的方形，拉伸行走的人物纹理以产生更好的效果。您可以使用之前看到的方法，通过显示模式对象来获取屏幕分辨率。您的最终函数如下所示：

```
Private Sub SquareVertices(ByVal vertices() As StructCustomVertex)
    Dim Mode As DisplayMode = _
        Manager.Adapters(Manager.Adapters.Default.Adapter).CurrentDisplayMode
    ' 创建一个由 2 个三角形组成的方形，占据整个屏幕
    Vertices(0) = CreateFlexVertex(0, 0, 0, 1, 0, 0)
    Vertices(1) = CreateFlexVertex(Mode.Width, 0, 0, 1, 1, 0)
    Vertices(2) = CreateFlexVertex(0, Mode.Height, 0, 1, 0, 1)
    Vertices(3) = CreateFlexVertex(mode.Width, Mode.Height, 0, 1, 1, 1)
End Sub
```

现在运行程序，按下主窗口中的“全屏”按钮，即可看到纹理应用于整个屏幕，且帧率无明显损失，如图 3-26 所示。

![Image 70](img/index-208_1.jpg)

![Image 71](img/index-208_2.jpg)

4010ch03.qxd 8/20/04 2:26 PM Page 187

*托管 DirectX 第一步：Direct3D 基础与 DirectX vs. GDI+*

*图 3-26. 在全屏模式下运行您的 DirectX 程序*

### 第四步：使用透明纹理

您将使用与窗口模式测试相同的代码作为透明度测试的基础。您仍将使用行走的人物作为背景纹理，并在其上加载另一个纹理，将其颜色设置为透明，以便您可以看到人物在其部分区域后面奔跑。

为此，创建一个窗口图形，并用蓝色填充窗格和周围区域，如图 3-27 所示。

*图 3-27. 一个窗口，带有平坦的蓝色，用作透明纹理*

按照以下步骤将新的透明纹理包含到示例中：

1. 在 `InitD3D` 例程中，设置设备参数以指示您将使用透明纹理。
2. 创建一个新函数来加载透明纹理。
3. 创建一个函数来生成一个新的方形，您将在其中渲染透明纹理。
4. 更改主窗口中的按钮点击事件以调用此函数。
5. 调整 `Render` 过程以显示透明纹理。

4010ch03.qxd 8/20/04 2:26 PM Page 188



