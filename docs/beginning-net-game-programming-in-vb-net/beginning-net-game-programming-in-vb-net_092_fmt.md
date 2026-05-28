# 第 6 章

另一个有趣的点是，这个网格应用了低自发光材质值，导致在开启光照时呈现暗色外观。这使得它在游戏中难以看清，那么如何解决这个问题呢？很简单。

关闭光照就能让它变亮！好吧，你现在可能真的很困惑。关键在于，当白光照射时，这个网格会呈现出暗灰色的外观。通过移除所有光照，网格不再计算如何响应光源，而是恢复为纹理本身的颜色——亮红色。实现这一点很简单，如`Photon`类的`Render`方法所示。

```vb
Public Sub Render()

If Disposing Or Not Alive Then

Return

End If

Device.RenderState.Lighting = False

Device.RenderState.AlphaBlendEnable = True

Device.RenderState.AlphaBlendOperation = BlendOperation.Add Device.RenderState.AlphaSourceBlend = Blend.One

Device.RenderState.DestinationBlend = Blend.One

Device.Transform.World = PhotonMesh.Position.WorldMatrix PhotonMesh.Render()

Device.RenderState.AlphaBlendEnable = False

Device.RenderState.Lighting = True

End Sub 'Render
```

正如我们提到的，你只需关闭光照即可获得完整的颜色外观，完成后重新开启光照。此外，由于网格具有部分透明度，你需要开启 Alpha 混合。

现在让我们回到`Ship`类。你还需要弄清楚如何移动飞船并改变其位置。`SetThrust`方法负责建立飞船的推力。与现实世界不同，如果不施加推力，你的飞船会很快减速至停止。

```vb
Public Sub SetThrust(ByVal Thrust As Boolean, ByVal ElapsedTime As Single) If Thrust And ActualShipState = ShipState.Normal Then If ActualVelocity < Constants.MaxVelocity * 0.1F Then ActualVelocity = Constants.MaxVelocity * 0.1F

End If

If ActualVelocity < Constants.MaxVelocity Then

ActualVelocity += ActualVelocity * Constants.ThrustPower End If

If ActualVelocity > Constants.MaxVelocity Then

ActualVelocity = Constants.MaxVelocity

End If

ActualSounds = ActualSounds Or ActualSounds.ShipThrust 310

4010ch06.qxd 8/20/04 3:23 PM Page 311

*Spacewar3D：网格、缓冲区和纹理，天哪！*

Else

ActualVelocity -= ActualVelocity * ElapsedTime * 2

If ActualVelocity < 0.00005F Then

ActualVelocity = 0.0F

End If

If (ActualSounds And ActualSounds.ShipThrust) <> 0 Then ActualSounds ^= ActualSounds.ShipThrust

End If

End If

End Sub 'SetThrust
```

速度受限于`Constants`类中设置的`MaxVelocity`值。

`Constants`类中有几个你可以更改的值，其中一些会产生非常有趣的效果。如果你发现自己经常更改`Constants`类，请参阅侧边栏“避免重新编译”。

在`SetThrust`方法的每个逻辑块末尾，你可以看到仍然使用了原游戏中的便捷`Sound`类。幸运的是，你可以直接复用它们，无需为`Spacewar3D`做任何修改。

## 避免重新编译

`Constants`类包含游戏使用的大量常量，但如果你发现自己经常更改这些常量，还有另一种方法。你可以在`app.config`文件中添加新的键值，类似于在`MediaUtilities`类中采用的方法。然后，你可以将这些常量改为只读值，如下例所示：

```vb
Public Const MaxVelocity As Single = 125.0F

...

Private Sub New()

MaxVelocity = Single.Parse(

ConfigurationSettings.AppSettings.Get("MaxVelocity"));

...

End Sub 'New
```

并且你需要像这样在`app.config`文件中添加一个键：

```xml
<add key="MaxVelocity" value="125"/>
```

这非常强大，因为它消除了每次更改常量时重新编译游戏的需要。缺点是只读值在编译过程中不像常量那样被理解，因此编译器无法对代码进行同样好的优化。