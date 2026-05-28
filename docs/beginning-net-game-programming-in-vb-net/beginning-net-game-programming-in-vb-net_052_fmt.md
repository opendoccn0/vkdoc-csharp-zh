# 第 3 章

好吧，你可能在想：“这些原始类型挺有意思，但如果我只想将一张图片（比如磁盘上的位图文件）直接绘制到屏幕上，难道不能直接画上去吗？”

答案是否定的。你可以创建一个正方形（由两个三角形组成），然后将图像作为纹理贴在上面。你甚至可以指定某种颜色必须被视为透明，这样看起来你处理的就是非矩形对象了。这将在下一节中看到。不过，有一种更简单的方法来绘制正方形并放入位图，那就是使用一个特殊的 `Sprite` 类，你将在后续章节中研究它。

## 使用灵活顶点格式进行着色和纹理处理

Direct3D 允许你通过所谓的灵活顶点格式（FVF）来选择如何定义构成绘制图元的顶点。

在创建顶点缓冲区（上一节已解释）之前，你必须指定每个顶点将包含哪种信息，创建一个自定义顶点结构，并在创建新的 `VertexBuffer` 对象时使用它，如下一个代码示例所示：

```vb
VertBuffer = New VertexBuffer(GetType(CustomVertex), _
NumVerts, Device, Usage.WriteOnly, CustomVertexFlags, Pool.Default)
```

这行代码的参数如下：

- `CustomVertex` 是自定义顶点缓冲区的实际描述，`typeof` 关键字传递了关于 `CustomVertex` 类型的类型信息。你很快就会看到这个类型的样子。

- `NumVerts` 是你希望缓冲区容纳的顶点数量。

- `device` 是当前显示 `Device` 的 Direct3D 引用。

- `Usage` 定义了顶点缓冲区的用途，允许 Direct3D 执行任何所需的额外控制。通常你会使用 `WriteOnly`，这意味着你只向缓冲区写入数据，稍后将其传递给设备，而不会从中读取。此标志允许 Direct3D 选择最佳的内存分配以实现快速写入和渲染。

- `CustomVertexFlags` 是一组标志，描述了自定义顶点结构中所包含信息的类型。这些标志在 `VertexFormat` 枚举类型中定义。

- `Pool` 为 Direct3D 提供额外信息，定义资源必须放置的位置（例如系统内存或托管内存）。通常你会为此参数使用 `Default` 枚举成员。

`VertexFormat` 参数是一组标志的组合，它将告诉 Direct3D 你在顶点中使用了哪些信息，允许你包含关于如何创建光照效果或每个顶点纹理信息的特殊内容。在 `VertexFormat` 枚举的众多可能值中，本书将使用以下这些：

- `Diffuse`：你将在顶点中包含漫反射颜色的信息。漫反射颜色是当白光照射物体时物体呈现的颜色——即物体在“现实世界”光照下应有的颜色。

- `Position`：你的顶点坐标在显示前需要从世界坐标转换（还记得矩阵吗？）到屏幕坐标。此标志不能与 `VertexFormat.Transformed` 标志一起使用。

- `Transformed`：你的顶点已经是屏幕坐标，因此不需要任何投影信息。此枚举成员不能与 `Position` 标志组合使用。

- `VertexFormat.Texture0` 到 `VertexFormat.Texture8`：你的顶点包含零到八个不同的纹理坐标。纹理坐标用于告诉渲染引擎如何相对于顶点显示纹理（而不是纯色）。你很快就有机会研究纹理坐标。

此时还需要注意一种额外的技术。创建各种缓冲区和对象的最佳时机是在 DirectX 设备创建之后。同样，.NET Framework 的事件处理系统为此提供了一种便捷的事件，称为 `DeviceReset` 事件。每当 DirectX 设备调整大小或在全屏模式之间切换时，设备都会重置。发生这种情况时，你需要重新创建顶点缓冲区。最好的方法是为 `DeviceReset` 事件注册一个事件处理程序，如下所示：

```vb
Private WithEvents Device As device = Nothing
…
Public Sub OnCreateDevice(Sender As Object, E As EventArgs) _
Handles Device.DeviceCreated
```

以下代码示例展示了一个完整的示例，从定义顶点结构到创建顶点缓冲区。请注意，Managed DirectX 还包含许多常见自定义顶点格式的定义。实际上，下面这个自定义顶点结构被定义为 `CustomVertex.TransformedTextured`。在这些示例中，你将继续使用自己的特殊结构，以便熟悉如何手动创建自定义顶点结构。

```vb
' 你的自定义顶点格式需要是已变换的，并且包含纹理和漫反射颜色的信息。
Private VertexBuffer As VertexBuffer
Private Const CustomVertexFormat As VertexFormats = _
VertexFormats.Transformed Or VertexFormats.Texture1
Private Const NumVerts As Integer = 36
_ '需要容纳 36 个顶点

Public Structure CustomVertex
    Public X As Single
    Public Y As Single
    Public Z As Single
    Public Rhw As Single
    Public Tu As Single
    Public Tv As Single
End Structure

Public Sub OnCreateDevice(Sender As Object, e As EventArgs) Handles Device.DeviceCreated
    Dim Device As Device = CType(Sender, Device)
    VertexBuffer = New VertexBuffer(GetType(CustomVertex), NumVerts, Device, _
    Usage.WriteOnly, CustomVertexFlags, Pool.Default)
    ' 强制调用顶点缓冲区创建事件
    CreateVertexBuffer(VertexBuffer, Nothing)
End Sub
```

颜色参数为每个顶点指定一种颜色。顶点颜色会在每个顶点之间生成渐变，如图 3-17 中的正方形所示。左上角将渲染为蓝色，右上角为红色，左下角为黄色，右下角为绿色。

你必须使用 `Color.FromARGB` 函数通过其 RGB 分量来指定颜色。颜色代码与 `System.Drawing.Color` 组件中定义的相同。你不能使用旧的 GDI 的 `RGB` 函数来指定此类颜色，因为它与新的 `Color.FromARGB` 函数本质上是不同的，你可能会得到意想不到的结果，例如蓝色和红色分量被颠倒。

![Image 49](img/index-188_1.jpg)

![Image 50](img/index-188_2.jpg)

![Image 51](img/index-188_3.jpg)

*图 3-17. 为正方形顶点应用颜色*

现在让我们来看看纹理。正如你所想象的，纹理是一种将外观应用于多边形的方法，通常通过单独的图像来实现。二维纹理通常用 `tu` 和 `tv` 坐标来描述（有时你只会看到 `u` 和 `v` 作为坐标系）。所有纹理都是矩形，这些值的范围从纹理左上角的 (0, 0) 到右下角的 (1, 1)。纹理根据所有顶点设置的值应用于对象。在图 3-18 中，你看到三个顶点具有有效的 `tu` 和 `tv` 值，加载的纹理，以及由 `Device` 渲染的结果。

*图 3-18. 使用 (tu,tv) 值对进行纹理映射*

`Device` 对象需要知道在每次调用 `DrawPrimitives` 函数（上一节已解释）时必须使用哪个纹理，该函数将接收包含顶点和纹理坐标的顶点缓冲区。为此，你必须将先前加载的纹理传递给 `Device` 的 `SetTexture` 方法。