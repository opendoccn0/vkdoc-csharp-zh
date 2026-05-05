# 第 7 章

```
' 多次渲染每个粒子以获得模糊效果
Dim I As Integer
For I = 0 To Convert.ToInt32(Steps) - 1
    Vertices(Count).V = VPos
    Vertices(Count).Color = Diffuse.ToArgb()
    Count += 1
    NumParticlesToRender += 1
    If NumParticlesToRender = BufferChunkSize Then
        ' 已填满顶点缓冲区的这一块。让我们解锁并
        ' 绘制这一部分，以便开始填充下一块。
        VertexBuffer.Unlock()
        ActualDevice.DrawPrimitives(PrimitiveType.PointList, _
            BaseParticle, NumParticlesToRender)
        ' 锁定顶点缓冲区的下一块。如果我们在
        ' 顶点缓冲区的末尾，则使用 LockFlags.Discard 丢弃顶点缓冲区并从
        ' 开头开始。否则，指定 LockFlags.NoOverWrite，以便我们可以在
        ' 前一块正在绘制时继续填充 VB。
        BaseParticle += BufferChunkSize
        If BaseParticle >= MaxBufferSize Then
            BaseParticle = 0
        End If
        Vertices = CType(VertexBuffer.Lock(BaseParticle * _
            DXHelp.GetTypeSize(GetType(PointVertex)), _
            GetType(PointVertex), _
            IIf(BaseParticle <> 0, LockFlags.NoOverwrite, _
                LockFlags.Discard), BufferChunkSize), PointVertex())
        Count = 0
        NumParticlesToRender = 0
    End If
    VPos = Vector3.Add(VPos, VelocityVector)
Next I
```

请注意，只有当缓冲区填满 8192 个点（即`BufferChunkSize`）时才会进行渲染。只有当缓冲区满了，你才会解锁缓冲区并绘制图元。如果缓冲区未满，则继续循环直到填满。

一旦退出两个循环，你就解锁顶点缓冲区并调用`DrawPrimitives`。请记住，由于顶点缓冲区在帧结束时会被丢弃，你需要确保调用了`DrawPrimitives`；否则，你将丢失帧结束时顶点缓冲区中存储的所有内容。

关于顶点缓冲区还有更多内容需要学习，但对于这个游戏来说，我们只需要涵盖这些。让我们用一个你永远不应忘记的规则来结束这段代码：*始终*在锁定顶点缓冲区后尽快解锁它。

![Image 107](img/index-356_1.jpg)

*为 Spacewar3D 添加视觉效果*

完成所有点精灵的渲染后，你将设备的渲染状态恢复到正常状态，这样就完成了。当你运行这个程序时，你会看到你的飞船在使用推进器时会在身后留下尾迹，使对手清晰可见，如图 7-2 所示。

*图 7-2. 对手飞船后方的推进器效果*

你的下一步是使用点精灵，通过一些更巧妙的操作来创建爆炸效果。

## 第 11 步：为 Spacewar3D 添加爆炸效果

你将复用点精灵的知识来为飞船创建爆炸效果。好消息是，除了在类定义中添加一个方法外，这几乎不需要对`ParticleEffects`类本身进行任何修改。

创建这个效果与其说是图形魔法，不如说更像是一次三角学实验。你想要做的是创建多个沿球面弧线向外辐射的粒子。嗯……让我们想想，你在笛卡尔空间中有一个点，你想进行一些计算，使其以球面方式运动。



