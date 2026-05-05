# 缓冲与渲染机制

然而，缓冲区也会在每一帧结束时被*始终*刷新。每次缓冲区被刷新时，那批点就会被发送到设备进行处理。这种填充和刷新的好处在于，它允许设备在你向缓冲区添加更多点的同时处理成批的点，从而为你提供更强的实时处理能力。

为了写入缓冲区，你必须首先锁定缓冲区。这允许你写入该内存区域，而无需担心应用程序的另一部分正在尝试写入同一个顶点缓冲区。当你执行此操作时（正如你稍后在渲染方法中看到的），你需要传递一个锁定标志，指示你希望缓冲区如何响应传入的顶点数据。如果你使用`LockFlags.NoOverwrite`，你承诺不会覆盖缓冲区中其他预先存在的数据，这将避免设备产生混乱。如果你使用`LockFlags.Discard`标志，之前的顶点缓冲区将被丢弃，并返回一个新的缓冲区引用给你的应用程序。请记住，即使你使用了`Discard`标志，设备仍会继续处理被丢弃缓冲区中的点。

## 更新特效

更新你的推进特效分为两个不同的步骤。第一步是对粒子列表中已有的粒子执行时间计算。

```vb
Public Sub UpdateThrustEffect(ByVal ElapsedTime As Single, _
    ByVal NumParticlesToEmit As Integer, _
    ByVal EmitColor As System.Drawing.Color, _
    ByVal FadeColor As System.Drawing.Color, _
    ByVal Position As Vector3)

    Time += ElapsedTime
    'Location = Position
    Dim I As Integer
    For I = ParticlesList.Count - 1 To 0 Step -1
        'Update Particle Position And Fade It Out
        Dim P As Particle = CType(ParticlesList(I), Particle)
        ' Calculate New Position
        Dim FT As Single = Time - P.CreationTime
        P.FadeProgression -= ElapsedTime * 0.6F
        P.PositionVector = Vector3.Multiply(P.InitialVelocity, FT)
        P.PositionVector = Vector3.Add(P.PositionVector, P.InitialPosition)
        P.VelocityVector.Z = 0

        If P.FadeProgression < 0.0F Then
            P.FadeProgression = 0.0F
        End If

        ' Kill Old Particles
        If P.FadeProgression <= 0.0F Then
            ' Kill Particle
            FreeParticles.Add(P)
            ParticlesList.RemoveAt(I)
            Particles -= 1
        Else
            ParticlesList(I) = P
        End If
    Next I
```

这是一个对运动粒子进行简单时间计算的过程，粒子的位置会根据其起始位置、速度以及随时间变化的位置进行更新。随着时间增加，每个粒子逐渐淡出（通过`FadeProgression`值）。当粒子的`FadeProgression`达到 0 时，它会被移动到`FreeParticles`列表并从`ParticlesList`中移除；否则，更新后的粒子会被复制回`ParticlesList`。

更新例程的第二部分根据`NumParticlesToEmit`参数向列表中添加新粒子。

```vb
    ' Emit New Particles
    Dim ParticlesEmit As Integer = Particles + NumParticlesToEmit
    While Particles < ParticlesLimit And Particles < ParticlesEmit
        Dim Particle As Particle
        If FreeParticles.Count > 0 Then
            Particle = CType(FreeParticles(0), Particle)
            FreeParticles.RemoveAt(0)
        Else
            Particle = New Particle
        End If

        ' Emit New Particle
        Particle.InitialPosition = Vector3.Add(Position, Offset)
        Particle.PositionVector = Particle.InitialPosition
        Particle.VelocityVector = Particle.InitialVelocity
        Particle.DiffuseColor = EmitColor
        Particle.FadeColor = FadeColor
        Particle.FadeProgression = 1.0F
        Particle.CreationTime = Time
        ParticlesList.Add(Particle)
        Particles += 1
    End While
End Sub
```

请注意，在此更新例程中你并未使用`InitialVelocity`；这是因为新粒子只是简单地创建并使其跟随飞船尾部。不过你仍需保留`InitialVelocity`，因为稍后在下一步中会用到它。

## 渲染特效

在渲染点精灵时，你需要处理多个设备设置。我们将详细描述每一个设置，以便你能够自信地独立使用它们。现在让我们来看渲染代码的第一部分。

```vb
Public Sub Render()
    ' Set The Render States For Using Point Sprites
    ActualDevice.RenderState.ZBufferWriteEnable = False
    ActualDevice.RenderState.AlphaBlendEnable = True
    ActualDevice.RenderState.SourceBlend = Blend.One
    ActualDevice.RenderState.DestinationBlend = Blend.One
    Dim LightEnabled As Boolean = ActualDevice.RenderState.Lighting
    ActualDevice.RenderState.Lighting = False
    ActualDevice.SetTexture(0, ActualParticleTexture)
    ActualDevice.Transform.World = Matrix.Identity
    ActualDevice.RenderState.PointSpriteEnable = True
    ActualDevice.RenderState.PointScaleEnable = True
    ActualDevice.RenderState.PointSize = 1.0F
    ActualDevice.RenderState.PointScaleA = 0.0F
    ActualDevice.RenderState.PointScaleB = 1.0F
    ActualDevice.RenderState.PointScaleC = 1.0F
End Sub
```



