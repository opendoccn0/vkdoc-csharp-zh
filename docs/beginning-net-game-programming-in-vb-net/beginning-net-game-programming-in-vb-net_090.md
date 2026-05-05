# 第 6 章

`Device.Lights(0).Specular = Color.White`

`Device.Lights(0).Enabled = True`

`Device.Lights(0).Commit()`

`Device.RenderState.Lighting = True`

`Device.Transform.Projection = Matrix.PerspectiveFovLH(CSng(Math.PI) / 4, _`

`PresentParams.BackBufferWidth / PresentParams.BackBufferHeight, 1.5F, _`

`20000.0F)`

`Device.Transform.View = CameraView.ViewMatrix`

`PlayerShip.Position.Move(0, 0, 0)`

`PlayerShip.Position.Rotate(0, CSng(Math.PI), 0)`

`End Sub 'RestoreDeviceObjects`

这个方法中包含大量光照设置。让我们回顾一下每个光源可以拥有的不同光照组件：

- *环境光*是一种似乎无处不在的光。办公室里的荧光灯就是一种环境光。环境光也不会产生阴影。
- *漫反射光*是最常见的光照类型。漫反射光照能呈现物体的表观颜色。*漫反射*指的是没有光泽的表面，以及这些表面如何反射光线。在漫反射光下观察物体，只要光线不在物体后方，从任何角度看物体都是一样的。
- *镜面光*指的是物体根据接收到的光线如何产生高光。也就是说，物体看起来具有光泽。

每个光源还可以具有特定的光照模式：

- *方向光*用于设置一个无限远的单点光源，例如太阳。这是模拟室外或太空环境的游戏中最常用的光照技术之一。
- *点光源*是类似于白炽灯泡发出的那种光照。
- *聚光灯*是一种特殊的光照类型，它以锥形光束的形式发射，就像灯塔发出的光一样。

需要注意的一个关键点是，多个光源可能会迫使渲染设备在变换和光照阶段进行多次渲染。

4010ch06.qxd 8/20/04 3:23 PM 第 305 页

*Spacewar3D：网格、缓冲区和纹理，天哪！*

最好始终限制游戏中使用的光源数量，以避免渲染设备过载。

回顾一下代码，你首先设置了一个简单的环境光，这确保了所有游戏对象都有某种光源。如果关闭环境光，你会得到一种更锐利、更暗的视觉效果，但在像这样的游戏中，你会发现即使开启了环境光，找到对手也已经够困难的了。为了让你的飞船具有闪亮的外观，你还需要开启对镜面光的支持。最后，你添加了一个方向光，使游戏看起来像是有一个单一光源，仿佛来自附近的恒星。

该方法中的最后步骤是设置投影空间，并将视图坐标设置为与摄像机坐标匹配，然后将`PlayerShip`网格放置在世界坐标空间的正中心。完成这些后，你现在可以检查如何在每一帧中渲染环境了。让我们看看代码。

```
Protected Overrides Sub Render()

    ' 将后台缓冲区清除为蓝色。
    Device.Clear(ClearFlags.Target Or ClearFlags.ZBuffer, Color.Blue, 1.0F, 0)

    ' 设置视图矩阵。
    Device.Transform.View = CameraView.ViewMatrix

    ' 开始场景。
    Device.BeginScene()

    Device.RenderState.ZBufferEnable = False
    Device.RenderState.Lighting = False
    SpaceSphere.Render()

    Device.RenderState.Lighting = True
    Device.RenderState.ZBufferEnable = True

    Device.Transform.World = PlayerShip.Position.WorldMatrix
    PlayerShip.Render()

    If Debugging Then
        DrawingFont.DrawText(Nothing, DebugText, _
            New Rectangle(5, 5, Me.Width, Me.Height), _
            DrawTextFormat.NoClip Or DrawTextFormat.ExpandTabs Or _
            DrawTextFormat.WordBreak, Color.Yellow)
    End If

    Device.EndScene()

End Sub 'Render
```

我们已经用粗体标记了新代码，但很容易看出这里发生了一些不寻常的事情。有趣的部分是在渲染`SpaceSphere`之前修改`RenderState`的地方。为什么需要关闭 z 缓冲区？嗯，z 缓冲区帮助设备理解像素的渲染顺序。较小的 z 值优先于较大的 z 值。但是，如果你想让某个物体在视觉上渲染得尽可能远呢？最好的方法是关闭设备中的 z 缓冲区，这会强制在无限远的距离进行渲染。你还需要关闭光照，因为任何光照设置对渲染得如此远的物体影响甚微。当然，一旦渲染完`SpaceSphere`，你需要重新开启光照和 z 缓冲区，以便近景场景能够正确渲染。渲染完飞船后，你通过在给定的 x 和 y 坐标处绘制一些文本来结束`Render`方法。

我们要关注的最后一部分是`FrameMove`方法。这个方法中有两个关键点需要注意。第一个点实际上是在方法的末尾。

```
Protected Overrides Sub FrameMove()

    ProcessInput()

    Dim Fps As Integer = CInt(FramePerSecond)
    DebugText = "FPS: " + Fps.ToString() + ControlChars.Cr + ControlChars.Lf + _
        "使用方向键移动或旋转摄像机。" + ControlChars.Cr + _
        ControlChars.Lf + ControlChars.Cr + ControlChars.Lf + _
        "摄像机位置：X: " + CameraView.Location.X.ToString() + " Y: " + _
        CameraView.Location.Y.ToString() + _
        " Z: " + CameraView.Location.Z.ToString()

    ' 非常缓慢地旋转太空，以获得那种闪烁的星星效果。
    SpaceSphere.Position.RotateRel(-0.001F * ElapsedTime, _
        -0.0001F * ElapsedTime, 0)

    ' 旋转飞船。
    PlayerShip.Position.RotateRel(0, -ElapsedTime * 0.2F, 0)

End Sub 'FrameMove
```

请注意，你让`PlayerShip`模型围绕 y 轴缓慢旋转，给人一种飞船在旋转的视觉效果。这将帮助你在测试摄像机移动时快速定位飞船。另一个关键点是在方法的开头，即`ProcessInput`。这个方法使用`DirectInput`来获取键盘输入，并使用这些命令来旋转或移动摄像机。我们将跳过对`DirectInput`代码的审查，因为它与我们之前审查过的其他`DirectInput`示例类似。

至此，你现在能够渲染太空场景、渲染旋转的飞船，并使用几个简单的键盘命令在太空中移动。你渲染的场景应该看起来像图 6-14 所示。完成这些后，你现在可以进入下一步，这将让你坐上飞船的驾驶座。

![图片 103](img/index-326_1.jpg)

4010ch06.qxd 8/20/04 3:23 PM 第 307 页

*Spacewar3D：网格、缓冲区和纹理，天哪！*

*图 6-14. 太空球体内的模型*

## 第 6 步：向游戏添加飞船和音效

既然你已经掌握了游戏环境，现在可以开始为游戏增加一些可玩性了。让我们看看在这一步中你想要实现的目标：

- 使用键盘控制推力，使用鼠标指向你想要去的方向，在 3D 空间中驾驶飞船飞行。
- 在三种模式之间切换摄像机视角：紧跟在驾驶舱后方的追踪摄像机、驾驶舱内的摄像机，以及位于游戏空间中心并始终指向飞船的摄像机。
- 添加推力音效，并且为了好玩，再加入一些老式的“老兄”嘲讽语音。

4010ch06.qxd 8/20/04 3:23 PM 第 308 页



