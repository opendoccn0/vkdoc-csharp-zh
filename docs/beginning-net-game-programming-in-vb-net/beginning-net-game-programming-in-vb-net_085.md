# 第 6 章

到目前为止，你唯一完成的事情就是将屏幕和网络参数传递给了 `GameClass`，但这是重要的第一步，因为更高的屏幕分辨率需要图形设备提供更强的处理能力。

以 1024✕768 分辨率渲染的游戏，其像素数量是 640✕480 分辨率游戏的 2.5 倍以上，这需要整个图形管线（至少在管线的后端）做更多的工作。为用户提供屏幕分辨率的选择可以对游戏的可玩性产生很大影响，因为更高的分辨率对图形管线以及 CPU 的处理能力要求更高。

要测试这一点，只需启动游戏，并从图 6-10 所示的启动画面中选择“单人游戏”。稍后你会看到网络游戏，但俗话说得好，你得先学会走，才能跑。

*图 6-10. 带有用户输入的启动画面*

## 第 3 步：创建游戏环境

许多 3D 游戏，如《雷神之锤 II》和《半条命》，都会创建一个包围整个游戏世界的周边环境。在现代游戏中，这个环境被渲染成一个巨大的立方体。所有模型、多边形等都在这个立方体内渲染，并且立方体本身会被贴上纹理，以呈现出在无限远处渲染的游戏环境外观。用于立方体的纹理有时被称为*天空盒*。在细节丰富的 3D 游戏中，快速渲染游戏场景的能力至关重要，因此你需要渲染的多边形越少，CPU 就有越多的时间用于其他事情，比如特效、对手 AI 和网络通信。通过使用一个仅需 16 个三角形的大型立方体，你可以大大简化图形处理器的工作量。

对于 Spacewar3D，你将使用一个球体而不是立方体。使用球体比立方体外观更干净，尽管它的多边形更多。由于相对于现代 3D 游戏，这个游戏使用的多边形非常少，你不必过于担心节省渲染时间。渲染球体很简单；你只需使用球体创建一个网格。对于你的环境模型，你将使用一个名为 `SpaceSphere.x` 的球体模型。

要加载太空球体，你首先需要修改 `InitializeDeviceObjects` 方法，使其包含新网格的创建。

```
Protected Overrides Sub InitializeDeviceObjects()

    DrawingFont = New Direct3D.Font(Device, ActualFont)

    Dim SpaceSphereFileName As String = MediaUtilities.FindFile("SpaceSphere.X")

    SpaceSphere = Mesh.FromFile(SpaceSphereFileName, MeshFlags.Managed, Device)

End Sub
```

在茶壶示例中，你使用了 Direct3DX 程序集内置的网格。在这里，你使用 `Mesh.FromFile` 方法加载一个网格文件。这没什么复杂的。有趣的是 `MeshFlags.Managed` 标志，它表示顶点和索引缓冲区由 Direct3D 内存池管理。

你还必须填写 `RestoreDeviceObjects` 方法，因为你需要设置自己的视角进入游戏空间。记住，要做到这一点，你必须设置一个视图变换和一个投影变换。此外，你将以线框模式查看球体，因此你将关闭所有光照并将 `FillMode` 设置为 `WireFrame`：

```
Protected Overrides Sub RestoreDeviceObjects(ByVal Sender As System.Object, _

    ByVal E As System.EventArgs)

    Device.RenderState.FillMode = FillMode.Solid

    Device.RenderState.Lighting = False

    Device.Transform.Projection = Matrix.PerspectiveFovLH(CSng(Math.PI) / 4, _

        PresentParams.BackBufferWidth / PresentParams.BackBufferHeight, _

        1.5F, 20000.0F)

    Device.Transform.View = Matrix.LookAtLH(New Vector3(0, 0, -5), _

        New Vector3(0, 0, 0), New Vector3(0, 1, 0))

    Device.RenderState.FillMode = FillMode.WireFrame

End Sub 'RestoreDeviceObjects
```

你需要做的最后一件事是在场景中渲染网格。为此，你必须首先设置球体所在的世界坐标。在这种情况下，你希望将其放置在单位矩阵中。这告诉 DirectX，它位于世界空间的原点，并沿 x、y 和 z 正轴对齐。

![图 100](img/index-311_1.jpg)



## 第 6 章

`Protected Overrides Sub Render()`

`Input.GetInputState()`

`'将后台缓冲区清除为蓝色`

`Device.Clear(ClearFlags.Target Or ClearFlags.ZBuffer, _`
`Color.Blue, 1.0F, 0)`

`'开始场景`

`Device.BeginScene()`

`DrawingFont.DrawText(Nothing, "X: " + Destination.X.ToString() + " Y: " + _`
`Destination.Y.ToString(), New Rectangle(5, 5, Me.Width, Me.Height), _`
`DrawTextFormat.NoClip Or DrawTextFormat.ExpandTabs Or _`
`DrawTextFormat.WordBreak, Color.White)`

`Device.Transform.World = Matrix.Identity`

`SpaceSphere.DrawSubset(0)`

`Device.EndScene()`

`End Sub`

运行这段代码时，你只能看到眼前一系列三角形，如图 6-11 所示。这能让你初步了解游戏环境在原始、未完成状态下的样子。当然，下一步就是营造身处外太空的错觉。

*图 6-11. 线框模式下的太空球体*

### 第 4 步：前往外太空

到目前为止，一切都很基础。但你即将迈入 3D 世界的第一步，这需要学习大量新知识。

4010ch06.qxd 8/20/04 3:23 PM 第 293 页

### Spacewar3D：网格、缓冲区和纹理，天哪！

在这一步中，你将给太空球体应用纹理，并旋转游戏环境的视角，同时还会创建两个在整个游戏中都需要的辅助类：`PositionedMesh` 和 `WorldPosition` 类。

`PositionedMesh` 是项目中 `D3DUtil.vb` 文件里 `GraphicsMesh` 类的近亲。实际上，`PositionedMesh` 是 `GraphicsMesh` 的一个高度修改的副本。你需要对 `GraphicsMesh` 进行的修改数量会很多，最终，修改 `GraphicsMesh` 的副本比继承它更有意义。如果你能完全控制这两个类的源代码，你会将它们重构为一个公共类，然后从中派生。不幸的是，`GraphicsClass` 是由向导自动生成的，你没有这个便利。随着你对 DirectX 应用程序向导越来越熟悉，你可以自行决定更喜欢哪种方式。与此同时，我们认为，通过用网格跟踪设备、在创建时构建包围球体，并使用 `MediaUtilities` 替代 `dxutil` 工具，你将得到一个比 `GraphicsMesh` 类更容易使用的类。

还记得本章开头示例中，为了定位茶壶和盒子而编写的代码吗？让我们再看一遍。

```
M = Matrix.Translation(0.0F, 1.5F, 0.0F)
M = Matrix.RotationY(Y)
M = Matrix.Multiply(M, Matrix.RotationX(X))
Device.Transform.World = M
' 渲染茶壶。
Teapot.DrawSubset(0)

M = New Matrix
M = Matrix.Translation(0.0F, -1.5F, 0.0F)
M = Matrix.Multiply(M, Matrix.RotationY(Y))
M = Matrix.Multiply(M, Matrix.RotationX(X))
Device.Transform.World = M
' 渲染盒子。
Box.DrawSubset(0)
```

每次渲染网格时，都必须重新定位世界矩阵，以描述网格在世界坐标中的正确位置。显然，如果你的游戏使用了成百上千个网格，这会变得非常困难。解决这个问题的最佳方法是让每个网格保留其在世界坐标空间中的位置。这正是 `WorldPosition` 类的作用。每个 `PositionedMesh` 实例都有一个 `WorldPosition` 成员，让你能够跟踪和操作对象在世界坐标系中的位置和姿态。

`WorldPosition` 类主要由属性和方法组成，旨在操作使用 `WorldPosition` 实例的任何类的位置、方向和缩放。我们将在本章后面讨论一些 `WorldPosition` 方法，但大多数方法都非常简单。

回到 `PositionedMesh`，你可以很快看到几个关键方法。第一个是构造函数，它只接受一个设备句柄和文件名。第二个值得关注的方法是始终存在的 `Render` 方法，它基本上会调用 `Mesh` 类的 `DrawSubset()` 方法。让我们看看 `Render` 方法的前半部分。

```
Public Overloads Sub Render(ByVal CanDrawOpaque As Boolean, _
ByVal CanDrawAlpha As Boolean)
If LocalMemoryMesh Is Nothing Then
Throw New ArgumentException
End If
' 设置世界变换
Device.Transform.World = WorldPosition.WorldMatrix
Dim Rs As RenderStates = Device.RenderState
' 首先，绘制没有 Alpha 的子集
If CanDrawOpaque Then
Dim I As Integer
For I = 0 To Materials.Length - 1
If IsUsingMeshMaterials Then
If CanDrawAlpha Then
If Materials(I).Diffuse.A < &HFF Then
Exit For
End If
End If
Device.Material = Materials(I)
If Not (Textures(I) Is Nothing) Then
Device.SetTexture(0, Textures(I))
Else
Device.SetTexture(0, Nothing)
End If
End If
LocalMemoryMesh.DrawSubset(I)
Next I
End If
...
```

如你所见，首先调用 `PositionedMesh` 的 `WorldPosition` 成员，并用它设置设备的世界坐标位置。紧接着，是一个遍历网格所有材质的循环。当然，本书尚未介绍材质，所以现在是讨论它们的好时机。

![Image 101](img/index-314_1.jpg)

4010ch06.qxd 8/20/04 3:23 PM 第 295 页

### Spacewar3D：网格、缓冲区和纹理，天哪！

我们之前只提到网格包含计算机模型所有顶点的信息，但尚未讨论它如何包含与网格呈现给观察者的外观相关的信息。材质描述了网格如何反射或发光，以及你会看到什么样的镜面效果（*镜面度* 与表面在光照下的光泽程度有关）。除了材质，网格还可以包含纹理信息。顶点、材质和纹理的结合产生了极其逼真的模型。

图 6-12 显示了两个同时包含材质和纹理数据的网格。左边的网格是 Tiny 模型，可以在 DirectX SDK 目录中找到；右边的网格是你将在游戏中使用的飞船模型 `WhiteShip.x`。

*图 6-12. 两个网格模型*

网格材质和纹理必须在渲染过程中设置；否则，网格只会渲染为一组多边形。如果你查看前面展示的 `Render` 代码，你会看到你遍历了网格中指示的材质数量（为了拥有纹理，多边形也必须有一个材质值）。

该循环会测试材质的漫反射 Alpha 值是否小于最大值 255，如果是，则会跳过该材质。这是因为低于 255 的漫反射 Alpha 值表示透明度，这将在第二个渲染循环中处理。如果漫反射 Alpha 值达到最大值，它会将设备的当前材质设置为网格多边形的材质，并将设备的纹理设置为网格的当前纹理。

4010ch06.qxd 8/20/04 3:23 PM 第 296 页



