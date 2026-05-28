# 第 3 章

要调整主窗体上按钮的点击事件，你只需要调用上述函数，并为透明窗口传递一个默认位置。`Click`按钮的完整过程如下：

```vb
Sub CmdTransparency_Click(Sender As Object, E As EventArgs) _
    Handles CmdTransparency.Click
    Dim TransparentTest As New TransparentTest
    Try
        TransparentTest.Show()
        ' 初始化 Direct3D 和设备对象
        If Not TransparentTest.InitD3D(TransparentTest.Handle) Then
            MessageBox.Show("无法初始化 Direct3D。")
            TransparentTest.Dispose()
            Return
        Else
            ' 加载纹理并创建用于显示它们的正方形
            If Not (TransparentTest.CreateTextures() And _
                transparentTest.CreateTransparentVertices(0, 0)) Then
                MessageBox.Show("无法初始化顶点和纹理。")
                TransparentTest.DisposeD3D()
                TransparentTest.Dispose()
                Return
            End If
        End If
        ' 如果没有错误，则进入渲染循环
        While Not TransparentTest.EndTest
            TransparentTest.Render()
            ' 帧率计算
            TransparentTest.Text = "透明度测试。帧率：" + _
                DirectXLists.CalcFrameRate().ToString()
            Application.DoEvents()
        End While
    Finally
        TransparentTest.Close()
    End Try
End Sub
```

调整渲染函数同样简单，因为显示简单纹理和显示透明纹理在渲染上没有区别。你只需在`Render`过程中，在绘制行走小人的代码行下方添加以下几行代码：

```vb
Device.SetStreamSource(0, VertBuffer, 0)
Device.DrawPrimitives(PrimitiveType.TriangleStrip, 0, NumVerts - 2)
Device.SetTexture(0, TranspTexture)
Device.SetStreamSource(0, TranspVertBuffer, 0)
Device.DrawPrimitives(PrimitiveType.TriangleStrip, 0, NumVerts - 2)
```

由于你的透明位图背景是蓝色，也许将窗口背景改为黑色是个好主意，这样就能与之前的示例形成不同的视觉效果。你只需调整对`Device`对象的`Clear`方法的调用即可：

```vb
Device.Clear(ClearFlags.Target, Color.Blue, 1.0F, 0)
```

现在你只需要编写`MouseMove`事件来调用`CreateTranspVertices`。由于你可以在事件中接收到鼠标的`x`和`y`位置作为参数，因此只需要以下代码：

```vb
Sub TransparentTest_MouseMove(Sender As Object, E As MouseEventArgs) _
    Handles MyBase.MouseMove
    CreateTransparentVertices(E.X, E.Y)
End Sub
```

就是这样。运行你的示例，你将能够通过鼠标在行走小人上移动透明窗口来测试其效果，如图 3-28 所示。

*图 3-28. 测试透明窗口*