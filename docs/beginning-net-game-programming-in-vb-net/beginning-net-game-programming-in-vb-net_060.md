# 第 3 章

## 6.

根据游戏项目的定义，你必须在测试窗口的`MouseMove`事件中调用创建正方形的函数，这样你就可以将带有透明纹理的正方形移动到窗口的不同位置，并观察最终效果。

让我们从`InitD3D`函数开始。你只需要设置设备的三个新参数。

```
Device.RenderState.SourceBlend = Blend.SourceAlpha
Device.RenderState.DestinationBlend = Blend.InvSourceAlpha
Device.RenderState.AlphaBlendEnable = true
```

这些参数告诉渲染器如何将源位图和目标位图混合在一起，以实现最终的透明效果。最后一个参数则通知设备你希望在哪里进行混合。上述代码中展示的参数几乎适用于所有情况，并且将在本书后续内容中一直使用。

请注意，混合操作会降低性能，因此在你的实际游戏中，最好只在绘制透明纹理之前将`AlphaBlendEnable`属性设置为`True`，并在绘制完成后将其重置。由于这只是一个测试，你可以让它一直保持开启状态——这里你不需要担心性能问题。

加载透明纹理的函数与你之前示例中看到的略有不同，如下一段代码所示，你需要将其包含在`CreateTextures`过程中，以添加透明度支持：

```
'我们将使用蓝色作为透明色
Dim colorKeyVal As Color = Color.FromArgb(255, 0, 0, 255)

'加载透明纹理
TranspTexture = TextureLoader.FromFile(Device, Application.StartupPath + _
    "\TranspSample.bmp", 64, 64, D3DX.Default, 0, Format.Unknown, Pool.Managed, _
    Filter.Point, Filter.Point, colorKeyVal.ToArgb())
```

嗯，好吧，这确实非常不同。虽然你可以仅指定设备和文件名来加载不透明纹理，但用于加载透明纹理的重载函数版本将拥有更多的特性和灵活性（但性能也会更差）。我们不会深入讨论每个参数的细节，因为本书中不会用到其中的大部分参数。你现在只需要了解以下几点：

- `64, 64`参数代表所加载纹理的宽度和高度。这些值必须是设备支持的值，通常是 2 的幂（16、32、64、128 等，一些新显卡最高支持到 4096）。在更简单的函数版本中，这些值会自动计算。

- 这里展示的滤镜参数是性能最佳的。如果你想要更高的质量，可以将它们从`Filter.Point`改为`Filter.Default`。

- `ColorKey`参数接收将成为透明色的颜色。在这种情况下，颜色的 alpha 分量很重要：如果你从不支持透明度的文件格式（如位图）加载图像，该值将始终为 255（不透明）。

下一步是创建一个新的正方形来加载你的透明纹理。

你可以复制第一个示例中使用的函数，并对其进行调整，使其能够接收纹理的`x`和`y`坐标。请记住，你将用鼠标移动纹理，而目前（因为我们还没有讨论变换矩阵）唯一的方法就是逐个更新顶点位置。

```
Public Function CreateTransparentVertices(x As Single, y As Single) As Boolean
    Dim Verts() As StructCustomVertex
    Try
        ' 如果之前创建过顶点缓冲区，则将其释放
        If Not (TranspVertBuffer Is Nothing) Then
            TranspVertBuffer.Dispose()
        End If
        TranspVertBuffer = New VertexBuffer(GetType(StructCustomVertex), _
            NumVerts, Device, Usage.WriteOnly, CustomVertexFlags, Pool.Default)
        Verts = TranspVertBuffer.Lock(0, 0)
        TranspVertices(x, y, Verts)
        TranspVertBuffer.Unlock()
        Return True
    Catch
    End Try
End Function

Sub TranspVertices(X As Single, Y As Single, Vertices() As StructCustomVertex)
    ' 创建一个正方形，由两个三角形组成。
    ' 我们的透明纹理宽 42 像素，长 60 像素
    Vertices(0) = CreateFlexVertex(X, Y, 0, 1, 0, 0)
    Vertices(1) = CreateFlexVertex(X + 42, Y, 0, 1, 1, 0)
    Vertices(2) = CreateFlexVertex(X, Y + 60, 0, 1, 0, 1)
    Vertices(3) = CreateFlexVertex(X + 42, Y + 60, 0, 1, 1, 1)
End Sub
```

