# 第 6 章

一旦材质和纹理设置完毕，`Render` 方法将对该网格子集调用 `DrawSubset` 方法。请注意，你不再使用 `0` 这个子集值。这是因为网格子集是由定义了材质的部件数量决定的。因此，网格子集的数量等于网格中材质定义的数量。如果在一个包含多个材质定义的网格上调用 `DrawSubsets(0)`，你将仅使用网格中定义的第一个材质来绘制整个网格。

`Render` 方法的后半部分与前半部分几乎相同，唯一的区别在于它现在处理的是漫反射 Alpha 分量小于最大值的网格渲染。唯一显著的区别是，`RenderState` 现在被设置为支持 Alpha 混合，这告诉设备为网格的材质值添加透明度。关键差异在以下代码中以粗体显示：

```
' 然后，绘制带有 Alpha 的子集

If CanDrawAlpha And IsUsingMeshMaterials Then

' 启用 Alpha 混合

Rs.AlphaBlendEnable = True

Rs.SourceBlend = Blend.SourceAlpha

Rs.DestinationBlend = Blend.InvSourceAlpha

Dim I As Integer

For I = 0 To Materials.Length - 1

If Materials(I).Diffuse.A = &HFF Then

Exit For

End If

' 设置材质和纹理

...

Next I

' 恢复状态

Rs.AlphaBlendEnable = False

End If
```

当然，不先创建网格就无法渲染它。在你的 `Direct3DTest` 程序中，你只需调用网格类中一个包含预定义茶壶模型的方法。然而，你需要学习如何从文件加载网格到内存中。这通过 `Create` 方法实现，它处理了加载网格时所有繁琐的细节。让我们看看 `Create` 中的前几行代码。

```
Public Sub Create(ByVal Device As Device, ByVal Filename As String) WorldPosition = New WorldPosition

Dim AdjacencyBuffer As GraphicsStream

Dim Mat() As ExtendedMaterial

4010ch06.qxd 8/20/04 3:23 PM Page 297

*Spacewar3D：网格、缓冲区和纹理，天哪！*

Me.Device = Device

If Not (Device Is Nothing) Then

AddHandler Device.DeviceLost, AddressOf Me.InvalidateDeviceObjects AddHandler Device.Disposing, AddressOf Me.InvalidateDeviceObjects AddHandler Device.DeviceReset, AddressOf Me.RestoreDeviceObjects End If

...
```

在这里，你初始化了 `WorldPosition` 成员变量，我们已指出该变量将在整个游戏中保留网格的位置和方向。

请注意，你还需要创建两个局部作用域变量：`AdjacencyBuffer` 和 `Mat`。这两个变量在你加载网格时创建，稍后你将看到这一点。前面代码的最后部分为设备设置了事件处理程序。这极其重要，因为 `PositionedMesh` 会跟踪设备，而设备被重置或失效的情况并不罕见。例如，调整窗口大小或切换到全屏模式都会触发设备重置。

`Create` 的下一部分处理加载网格的细节。然而，加载一个复杂网格不仅仅是读取文件那么简单。你还希望以最高效的方式渲染网格。让我们先看看加载网格的代码。

```
Filename = MediaUtilities.FindFile(Filename)

' 加载网格

SystemMemoryMesh = Mesh.FromFile(Filename, MeshFlags.SystemMemory, _

Device, AdjacencyBuffer, Mat)
```

`FromFile` 方法只是加载一个指定的文件名。注意我们之前提到的 `AdjacencyBuffer` 和 `Mat` 变量。此外，`MeshFlags.SystemMemory` 标志告诉加载器从一个特殊区域分配内存，这样即使丢失设备也无需重新创建。

现在你已经加载了网格，任务完成了，对吧？并非如此！网格以彻底描述其外观的格式存储，但并未针对渲染进行优化。为了做到这一点，你必须遵循一个两步过程。第一步，`Clean`，负责准备网格以进行优化。第二步，`OptimizeInPlace`，让 DirectX 将网格重新组织成一种能显著减少渲染开销的格式。

```
Dim TempMesh As Mesh = Nothing

Dim ErrorString As String

TempMesh = Mesh.Clean(SystemMemoryMesh, AdjacencyBuffer, _

AdjacencyBuffer, ErrorString)

SystemMemoryMesh.Dispose()

SystemMemoryMesh = TempMesh

4010ch06.qxd 8/20/04 3:23 PM Page 298
```



