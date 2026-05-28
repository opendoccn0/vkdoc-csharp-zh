# 第 3 章

代码中使用循环来加载纹理：
```vb
Textures((i - 1)) = TextureLoader.FromFile(Device, TxName) Next I

VertBuffer = New VertexBuffer(GetType(CustomVertex.PositionTextured), _
NumVerts, Device, Usage.WriteOnly, VertexFormats.Position And _
VertexFormats.Texture0, Pool.Default)
OnVertexBufferCreate(VertBuffer, Nothing)
Return True
Catch
End Try
End Function
```

## `OnVertexBufferCreate` 函数说明

`OnVertexBufferCreate` 函数将创建立方体的每个顶点，并提供它们的三维坐标。在创建简单的三维模型时，手边备好纸笔总是一个好主意，这样你可以绘制图形，更好地理解顶点是如何组合在一起的。请看图 3-30，并将其与 `OnVertexBufferCreate` 函数的前几行进行比较；由于创建其他顶点的代码非常相似，这里只展示前两个面的顶点。

*图 3-30. 前两个面的立方体三维坐标*

以下代码定义了顶点缓冲区的创建事件处理程序，并详细列出了立方体前两个面的顶点坐标：
```vb
Private WithEvents vertBuffer As VertexBuffer = Nothing
Private Sub OnVertexBufferCreate(sender As Object, E As EventArgs) _
Handles VertBuffer.Created
    Dim Buffer As VertexBuffer = CType(sender, VertexBuffer)
    Dim Verts(numVerts) As CustomVertex.PositionTextured

    ' 第一个面 ---------------------------------------------------------
    '三角形 1
    Verts(0) = New CustomVertex.PositionTextured(0, 0, 0, 0, 0)
    Verts(1) = New CustomVertex.PositionTextured(90, 0, 0, 1, 0)
    Verts(2) = New CustomVertex.PositionTextured(0, 90, 0, 0, 1)
    '三角形 2
    Verts(3) = New CustomVertex.PositionTextured(0, 90, 0, 0, 1)
    Verts(4) = New CustomVertex.PositionTextured(90, 0, 0, 1, 0)
    Verts(5) = New CustomVertex.PositionTextured(90, 90, 0, 1, 1)

    ' 第二个面 ---------------------------------------------------------
    '三角形 1
    Verts(6) = New CustomVertex.PositionTextured(90, 0, 0, 0, 0)
    Verts(7) = New CustomVertex.PositionTextured(90, 90, 0, 1, 0)
    Verts(8) = New CustomVertex.PositionTextured(90, 0, 90, 0, 1)
    '三角形 2
    Verts(9) = New CustomVertex.PositionTextured(90, 0, 90, 0, 1)
    Verts(10) = New CustomVertex.PositionTextured(90, 90, 0, 1, 0)
    Verts(11) = New CustomVertex.PositionTextured(90, 90, 90, 1, 1)
    . . .

    Buffer.SetData(Verts, 0, LockFlags.None)
End Sub
```

**提示**：请注意，前面的示例代码中出现了许多重复的顶点。建议使用三角形列表，因为使用三角形条带组合会变得困难（并且对于这些目的来说也不够清晰）；但在实际游戏中，尽量减少顶点数量始终是一个好习惯。

## `Render` 函数说明

你的渲染过程与之前的示例没有区别，只是增加了一个自动生成旋转矩阵的功能，如游戏项目中所定义，该矩阵将根据处理器时钟滴答声来移动立方体。

```vb
Public Sub Render()
    Dim Tick As Integer
    Dim xRotation As Single
    Dim yRotation As Single
    Dim zRotation As Single

    If Device Is Nothing Then
        Return
    End If

    ' 自动移动立方体
    If chkAuto.Checked Then
        Tick = Environment.TickCount
        XRotation = CSng(Math.Cos((CDbl(Tick) / 3000.0F)))
        YRotation = 1
        ZRotation = CSng(Math.Sin((CDbl(Tick) / 3000.0F)))
        Device.Transform.World = Matrix.RotationAxis( _
            New Vector3(XRotation, YRotation, ZRotation), Tick / 3000.0F)
    End If

    Device.Clear(ClearFlags.Target Or ClearFlags.ZBuffer, _
        Color.FromArgb(255, 0, 0, 255), 1.0F, 0)

    Device.BeginScene()

    ' 每次显示一个纹理，以营造行走人物的错觉
    Device.SetTexture(0, textures(X))
    x = IIf(X = 9, 0, X + 1) '如果 X 等于 9，则设为 0，否则 X 加 1
    Device.SetStreamSource(0, VertBuffer, 0)
    Device.DrawPrimitives(PrimitiveType.TriangleList, 0, NumVerts / 3)

    Device.EndScene()
    Try
        ' 如果在渲染场景时关闭窗口，这可能导致错误
        Device.Present()
    Catch
    End Try
End Sub
```

请注意，其余渲染代码与之前的示例完全相同。

## `Transformations_ValueChanged` 函数说明

测试的最后一部分是将 `Transform.World` 矩阵设备成员更新为在项目阶段的可视化原型中定义的数值上下控件中设置的值。

利用你在光照示例中学到的技巧，你可以创建一个单一的过程来处理所有控件的事件。为了使代码更易于理解，创建三个辅助函数，用于向世界矩阵添加旋转、平移和缩放变换。

```vb
Private Sub Transformations_ValueChanged(Sender As Object, E As EventArgs) _
Handles TranslationX.ValueChanged, TranslationY.ValueChanged, _
RotationX.ValueChanged, RotationY.ValueChanged, RotationZ.ValueChanged, _
ScaleX.ValueChanged, ScaleY.ValueChanged
    If Not (device Is Nothing) Then
        Device.Transform.World = Matrix.Identity
        RotationMatrices(CSng(RotationX.Value), CSng(RotationY.Value), _
            CSng(RotationZ.Value))
        TranslationMatrices(CSng(TranslationX.Value), CSng(TranslationY.Value), 0.0F)
        ScaleMatrices(CSng(ScaleX.Value), CSng(ScaleY.Value), 0.0F)
    End If
End Sub 'Transformations_ValueChanged

'以下函数为每个操作创建变换矩阵
Public Sub RotationMatrices(X As Single, Y As Single, Z As Single)
    Device.Transform.World = Matrix.Multiply(Device.Transform.World, _
        Matrix.RotationX(CSng(X * Math.PI / 180)))
```

## VB.NET 代码示例

```vb
Device.Transform.World = Matrix.Multiply(Device.Transform.World, _
    Matrix.RotationY(CSng(Y * Math.PI / 180)))
Device.Transform.World = Matrix.Multiply(Device.Transform.World, _
    Matrix.RotationZ(CSng(Z * Math.PI / 180)))
End Sub 'RotationMatrices

Public Sub TranslationMatrices(X As Single, Y As Single, Z As Single)
    Device.Transform.World = Matrix.Multiply(Device.Transform.World, _
        Matrix.Translation(X, Y, Z))
End Sub 'TranslationMatrices

Public Sub ScaleMatrices(X As Single, Y As Single, Z As Single)
    Device.Transform.World = Matrix.Multiply(Device.Transform.World, _
        Matrix.Scaling(X / 100, Y / 100, Z / 100))
End Sub
```

这段代码最重要的部分是记住，你可以通过矩阵相乘（使用 `Matrix` 对象的 `Multiply` 方法）来添加变换。在 `Transformations_ValueChanged` 事件过程中，你使用 `Matrix.Identity` 函数重置 `Transform.World` 矩阵中的任何变换，从而确保上次调用此函数时发生的任何矩阵乘法都被忽略，并且不会影响当前的矩阵。

要完成代码并开始测试，你只需注意为矩阵变换提供良好的起始值；例如，将 `Scale` 数值上下控件的默认值设为零，就会使你的对象从屏幕上消失。