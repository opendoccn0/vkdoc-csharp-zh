# 第 7 章

通过从 DirectX 示例浏览器中运行 `PointSprites` 示例来体验精灵效果。如果运行正确，你会看到一个窗口渲染出类似图 7-1 所示的火花效果。

*图 7-1. DirectX 粒子精灵应用*

过去，粒子效果通常以标准精灵的方式渲染，这需要创建一个四边形（一个由四个顶点、两个三角形构成的矩形或正方形），在其上放置纹理，然后让该四边形始终面向视点进行渲染（传统上称为*公告板纹理*）。由于通常需要渲染大量粒子，这会拖慢渲染过程，浪费宝贵时间。点精灵则采用了一种新颖的方法来解决这个问题。该特性允许你将精灵指定为单个顶点（因此得名“点精灵”），而图形设备会处理所有后续工作，神奇地渲染出带有纹理的四边形。

当然，目前我们略过了一些其他细节，稍后会再提及。有趣的是，点精灵虽然看似神奇，但并非极其复杂。它们很容易描述，大部分繁重工作由图形设备处理，而最终效果却可以非常、非常令人印象深刻。

## 为 Spacewar3D 添加视觉效果

### 步骤 10：为 Spacewar3D 添加推进效果

在 Spacewar3D 的游戏过程中，你希望能够轻松找到对手。添加指针已经提供了很大帮助，但它并不理想地适合你瞄准并发出致命一击。你将为对手使用飞船推进器时添加尾焰效果，这应该能帮助你快速定位对手。但在查看代码之前，最好先更深入地了解点精灵的细节。

正如我们所说，点精灵在最基本的层面上是作为一个顶点来处理的。此外，你知道点精灵在图形管线内部会被渲染成一个四边形。在这个例子中，你还会跟踪点精灵要使用的颜色和纹理。但这仅仅是点精灵灵活性的开始。

点精灵还具有独特的特性，例如点的大小，这会影响所选纹理被渲染的程度。此外，你可以为点精灵设置一个衰减率，它会逐渐降低精灵的 alpha 值（透明度），直到它从视野中消失。

说实话，我们借鉴了 DirectX SDK 示例作为我们尾迹效果的模板，因为该示例几乎精确地演示了你对任何其他点精灵类要做的操作。你创建一个包含所需数据的顶点结构，然后为设备失效/恢复事件实现方法，以及一个 `Update` 方法和一个 `Render` 方法。这与你上一章中对 `PositionedMesh` 类所做的类似。现在，让我们看看创建推进效果所需的步骤。

1.  定义你的点精灵数据。
2.  处理设备事件。
3.  随时间更新效果。
4.  渲染效果。

### 定义你的点精灵数据

你的点精灵数据包含两个部分。第一部分描述顶点格式的样子，第二部分维护精灵的状态（它在哪里，移动速度多快等）。顶点格式信息是你的标准灵活顶点结构。

```vb
Public Structure PointVertex
    Public V As Vector3
    Public Color As Integer
    Public Const Format As VertexFormats = VertexFormats.Position Or _
        VertexFormats.Diffuse
End Structure 'PointVertex
```

第二部分定义了你要为每个点精灵跟踪的状态数据。

```vb
Public Structure Particle
    Public PositionVector As Vector3      ' 当前位置
    Public VelocityVector As Vector3      ' 当前速度
    Public InitialPosition As Vector3     ' 初始位置
    Public InitialVelocity As Vector3     ' 初始速度
    Public CreationTime As Single         ' 创建时间
    Public DiffuseColor As System.Drawing.Color   ' 初始漫反射颜色
    Public FadeColor As System.Drawing.Color      ' 衰减后的漫反射颜色
    Public FadeProgression As Single      ' 衰减进度
End Structure 'Particle
```

`Particle` 结构体中应该没有什么太令人惊讶的内容。你想要随时间改变粒子的行为，而这些值正是实现这一目标所需要的。

要记住的重要一点是，如何操控点（顶点）完全由你决定。你可以让它像球一样弹跳，或者像风中的蝴蝶一样飞舞。你只需要提供物理逻辑。在这个例子中，你将赋予每个点类似火花的效果。该点将从特定的位置、速度和颜色开始，并随时间快速衰减。

你还会维护两个独立的粒子数据列表，一个用于当前正在渲染的粒子，另一个 `FreeParticles` 用于跟踪可以重用的粒子。一旦某个粒子衰减到不可见，你就可以自由地在另一个位置重用它，因此它会被移动到 `FreeParticles` 列表中。

### 处理设备事件

`InvalidateDeviceObjects` 方法只是简单地丢弃你现有的顶点缓冲区（如果存在的话），但 `RestoreDeviceObjects` 方法需要稍作解释。每当设备对象被恢复时，你都会创建一个新的顶点缓冲区。

```vb
VertexBuffer = New VertexBuffer(GetType(PointVertex), MaxBufferSize, _
    LocalDevice, Usage.Dynamic Or Usage.WriteOnly Or _
    Usage.Points, PointVertex.Format, Pool.Default)
```

在这个例子中，顶点缓冲区描述了你的点数据。但你可能会问：“为什么我不直接用 `ArrayList` 之类的呢？” 嗯，现在是深入探讨顶点缓冲区细节的好时机……以及为什么它们对计算机图形学如此*极其重要*。

*顶点缓冲区* 是特殊的 DirectX 缓冲区，旨在加速 CPU 和 GPU（图形处理单元的缩写——你的显卡）之间的通信。它们在非常特殊的规则下运行，如果使用得当，可以显著提高应用程序的渲染速度。

在前面的例子中，你通过使用 `Usage.Dynamic` 标志设置了一个充当桥梁缓冲区的顶点缓冲区。这个标志告诉 DirectX 设置一个特殊缓冲区，通常位于 AGP 内存中，但最终决定由图形驱动程序做出。由于 `Usage.WriteOnly` 标志，驱动程序可以进行其他优化，该标志告诉设备你将向缓冲区写入数据，但永远不会从中读取数据。

最后，`Usage.Points` 标志告诉设备该缓冲区仅用于点数据，使其能够进一步优化缓冲区的使用方式。为了让顶点缓冲区知道如何组织自身，你传递了 `PointVertex.Format` 标志，该标志告诉设备你的缓冲区包含位置数据加上一个漫反射颜色值。

稍后，在渲染过程中，你将开始分块（由 `BufferChunkSize` 定义）填充缓冲区。该方法被设计为一旦缓冲区达到最大大小（你将其设置为块大小的四倍），就将其刷新出去。



