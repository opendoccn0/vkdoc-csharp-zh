# 第 7 章

关闭`ZBufferWriteEnable`可防止在渲染粒子时修改 z 缓冲区。这能提升渲染速度，并有助于避免设备在尝试将粒子按正确 z 顺序排列时出现伪影（渲染不当的像素）。开启`AlphaBlendEnable`可告知设备对重叠粒子进行混合，同时将目标混合和源混合设置为相等的值（它们决定了如何在两点之间进行 alpha 混合）。

你还必须设置多个值来支持点精灵渲染。在开启`PointSpriteEnable`的同时，还需开启`PointScaleEnable`以支持将精灵缩放到相机空间单位。如果在创建顶点时未指定点大小，则会使用`PointSize`值。最后三个值`PointScaleA`、`PointScaleB`和`PointScaleC`用于计算屏幕坐标中的实际点大小。其计算过程超出了本书的讨论范围，但可以在 DirectX C++ SDK 文档的“点大小计算”部分找到。

设置好`RenderState`值后，你需要将设备流 0 指向你的顶点缓冲区。这将把你的缓冲区与设备的某个图元处理源关联起来。

```
' 设置要渲染的顶点缓冲区
ActualDevice.SetStreamSource(0, VertexBuffer, 0)
ActualDevice.VertexFormat = PointVertex.Format
Dim Vertices As PointVertex() = Nothing
Dim NumParticlesToRender As Integer = 0
BaseParticle += BufferChunkSize
If BaseParticle >= MaxBufferSize Then
    BaseParticle = 0
End If
Dim Count As Integer = 0
Vertices = CType(VertexBuffer.Lock(BaseParticle * _
    DXHelp.GetTypeSize(GetType(PointVertex)), GetType(PointVertex), _
    IIf(BaseParticle <> 0, LockFlags.NoOverwrite, LockFlags.Discard), _
    BufferChunkSize), PointVertex())
```

你还需要检查指向第一个待渲染粒子的`BaseParticle`是否需要重置，然后按照我们之前讨论的方式锁定顶点缓冲区。`Lock`方法会根据`BaseParticle`的值检查是否需要丢弃缓冲区。如果它已被重置，则丢弃缓冲区并重新开始。

接着，你进入一个循环，遍历整个活动粒子列表。

```
For Each P In ParticlesList
    Dim VPos As Vector3 = P.PositionVector
    Dim VelocityVector As Vector3 = P.VelocityVector
    Dim LengthSq As Single = VelocityVector.LengthSq()
```

*为 Spacewar3D 添加视觉效果*

```
    Dim Steps As System.UInt32
    If LengthSq < 1.0F Then
        Steps = Convert.ToUInt32(2)
    Else
        If LengthSq < 4.0F Then
            Steps = Convert.ToUInt32(3)
        Else
            If LengthSq < 9.0F Then
                Steps = Convert.ToUInt32(4)
            Else
                If LengthSq < 12.25F Then
                    Steps = Convert.ToUInt32(5)
                Else
                    If LengthSq < 16.0F Then
                        Steps = Convert.ToUInt32(6)
                    Else
                        If LengthSq < 20.25F Then
                            Steps = Convert.ToUInt32(7)
                        Else
                            Steps = Convert.ToUInt32(8)
                        End If
                    End If
                End If
            End If
        End If
    End If
    VelocityVector = Vector3.Multiply(VelocityVector, _
        -0.01F / Convert.ToSingle(Steps))
    Dim Diffuse As System.Drawing.Color = ColorOperator.Lerp(P.FadeColor, _
        P.DiffuseColor, P.FadeProgression)
```

随着点速度减慢（`VelocityVector`长度减小），它会进一步衰减，直至完全停止。最后一步是计算淡出颜色和漫反射颜色之间的线性插值（因此方法名为“Lerp”）。线性插值采用一种简单的方法，基于变化率来计算两个样本之间的“中间”值（或通过更精确的预测算法进行计算）。在本例中，漫反射值是根据预定义的淡出颜色和漫反射颜色，加上`FadeProgression`值（初始值为 1.0，并根据粒子存活时间按比例缩小）来确定的。

循环中的实际渲染部分采用了一种有趣的方法：它使用步长值（基于粒子距其原始位置的距离）来确定需要渲染的次数。

