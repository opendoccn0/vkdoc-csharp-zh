# 第 3 章

主窗体按钮的点击事件代码如下：

```
Sub CmdMatrix_Click(sender As Object, E As EventArgs) Handles CmdMatrix.Click
    Dim matrixControl As New MatrixControl
    Try
        Dim matrixTest As New MatrixTest
        MatrixControl.Show()
        MatrixTest.Show()
        ' 初始化 Direct3D 和设备对象
        If Not MatrixControl.InitD3D(MatrixTest.Handle) Then
            MessageBox.Show("无法初始化 Direct3D。")
            MatrixControl.Dispose()
            Return
        Else
            ' 加载纹理并创建立方体以显示它们
            If Not matrixControl.CreateCube() Then
                MessageBox.Show("无法初始化几何体。")
                MatrixControl.DisposeD3D()
                MatrixControl.Dispose()
                Return
            End If
        End If
        ' 从简单的旋转开始，使立方体位置更美观；
        ' 并且不进行缩放（原始尺寸的 100%）
        MatrixControl.RotationX.Value = 45
        MatrixControl.RotationY.Value = 45
        MatrixControl.RotationZ.Value = 45
        MatrixControl.ScaleX.Value = 100
        MatrixControl.ScaleY.Value = 100
        ' 如果两个窗口中的任意一个按下 ESC 键，则结束测试
        While Not MatrixControl.EndTest And Not MatrixTest.EndTest
            MatrixControl.Render()
            ' 帧率计算
            MatrixTest.Text = "矩阵测试。帧率：" + _
                DirectXLists.CalcFrameRate().ToString()
            Application.DoEvents()
        End While
        MatrixTest.Close()
    Finally
        MatrixControl.Close()
    End Try
End Sub
```

![图片 76](img/index-224_1.jpg)

*托管 DirectX 第一步：Direct3D 基础与 DirectX 对比 GDI+*

现在，你终于可以运行测试了。修改控制窗口中数值调节控件的值，你将看到变换动态发生；选中“自动移动”复选框，立方体会在屏幕上自动执行一些漂亮的移动。图 3-31 展示了最后一次测试的示例结果。

*图 3-31. 一个移动的立方体，每个面上都有一个行走的小人*

## 添加最终润色

由于本章不涉及游戏，因此没有所谓的“完善应用程序”。但至少有一件事你可以在示例中改进，并且肯定会在后续章节中派上用场：找到一种创建平滑动画的方法。

虽然看到行走的小人以每秒 400 步的速度奔跑非常有趣，但在真实游戏中，这种行为至少会显得很奇怪。

因此，你最好定义一个特定的帧率来改进你的图形动画。

在调用 `Render` 过程的循环中加入一个 `if` 命令来检查处理器时钟，并仅在预先定义的时间间隔内渲染新场景，就足以在你的测试中达到预期效果，甚至在一些基础游戏中也是如此。在更复杂的游戏中，不同对象可能以不同速度运行不同动画，此时每个游戏对象将负责控制在给定时间点显示哪一帧图像。

那么，让我们进入一个实际示例。什么样的帧率比较好呢？嗯，最好的卡通片使用每秒 32 帧的动画速率，但通常 16 帧就能提供不错的帧率。实际的最佳帧率必须针对每个游戏（或每个游戏对象）进行计算，因为不同的动画需要不同的帧率。例如，你可以用 5 帧、10 帧或 20 帧来制作一个行走的小人。

![图片 77](img/index-225_1.jpg)

