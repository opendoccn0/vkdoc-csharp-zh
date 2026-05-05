# 第 6 章

## 优化网格以提升性能

```vb
Dim Flags As MeshFlags = MeshFlags.OptimizeCompact Or _
    MeshFlags.OptimizeAttrSort Or _
    MeshFlags.OptimizeVertexCache

SystemMemoryMesh.OptimizeInPlace(Flags, AdjacencyBuffer)
AdjacencyBuffer.Close()
```

请注意使用了 `TempMesh` 变量，这是因为 `Clean` 方法会创建一个全新的网格。`Clean` 方法的主要功能是拆分三角形扇中的共享顶点，以便后续调用优化过程时能更高效地工作。

与 `Clean` 方法不同，`OptimizeInPlace` 方法如其名所示，直接对网格进行优化。此优化需要两个额外参数：我们之前介绍过的 `AdjacencyBuffer`，以及一组用于描述优化内容的标志。这些标志说明如下：

- `OptimizeCompact`：移除未使用的顶点和三角形。
- `OptimizeAttrSort`：对材质等属性进行排序，使其在渲染时组织更合理。这能提升调用 `DrawSubset(n)` 时的性能。
- `OptimizeVertexCache`：重新排列顶点缓存，以提高命中率。

完成优化过程后，`AdjacencyBuffer` 不再需要，因此需要对其调用 `Close` 方法。之所以要调用 `Close` 方法，是因为 `AdjacencyBuffer` 是一个 `GraphicsStream`，而你应该始终显式关闭任何不再需要的打开流。下一部分对于未来的碰撞检测至关重要：

## 设置包围体

```vb
Dim Vb As VertexBuffer = SystemMemoryMesh.VertexBuffer
Dim VertexData As GraphicsStream = Vb.Lock(0, 0, LockFlags.ReadOnly)
LocalBoundingSphere.Radius = Geometry.ComputeBoundingSphere(VertexData, _
    SystemMemoryMesh.NumberVertices, SystemMemoryMesh.VertexFormat, _
    BoundingSphere.CenterPoint)
Vb.Unlock()
Vb.Dispose()
```

你锁定顶点缓冲区，以防止在设置包围球时其内容被更改。包围球字面意思就是创建一个刚好能包围整个网格的球形区域。这个包围球将用于你的碰撞检测系统，我们稍后会介绍。创建包围球后，你礼貌地解锁顶点缓冲区。

其余代码与你的 `Render` 方法高度相似，都是遍历网格的材质并加载与材质关联的任何纹理。

最后，你手动调用 `RestoreDeviceObjects` 方法。此方法会在 `LocalMemoryMesh` 中保存网格的本地副本，以便在设备重置时能快速恢复网格。`LocalMemoryMesh` 是存在于默认内存池中的网格对象，该内存池通常位于显卡内存中，以实现快速渲染。

```vb
Textures = New Texture(Mat.Length) {}
Materials = New Direct3D.Material(Mat.Length) {}
Dim I As Integer
For I = 0 To Mat.Length - 1
    Materials(I) = Mat(I).Material3D
    ' 为材质设置环境光颜色（D3DX 不会自动执行此操作）
    Materials(I).Ambient = Materials(I).Diffuse
    If Not (Mat(I).TextureFilename Is Nothing) Then
        ' 创建纹理
        Textures(I) = TextureLoader.FromFile(Device, _
            MediaUtilities.FindFile(Mat(I).TextureFilename))
    End If
Next I
RestoreDeviceObjects(Device, Nothing)
```

到现在为止，面对这些扑面而来的新概念，你的大脑可能已经应接不暇了。用道格拉斯·亚当斯的话来说：“不要惊慌。”深吸一口气，意识到你不需要立刻消化所有这些概念。我们正尽力以温和的方式向你介绍网格、缓冲区和纹理的世界，但有时我们不得不把你拖入 DirectX 池的深水区（嗯，是托管池，不是默认池……或者也许是系统池……）。到现在，你可能很想知道 `PositionedMesh` 到底是如何与 `GameClass` 关联起来的。亲爱的读者，别担心，因为现在是时候进入 `GameClass` 了。幸运的是，对 `GameClass` 的改动非常少。

你将把 `SpaceSphere` 对象改为 `PositionedMesh`，如下所示：

```vb
Private SpaceSphere As PositionedMesh = Nothing
```

然后修改 `InitializeDeviceObjects` 以使用 `PositionedMesh`。

```vb
Protected Overrides Sub InitializeDeviceObjects()
    DrawingFont = New Direct3D.Font(Device, ActualFont)
```



