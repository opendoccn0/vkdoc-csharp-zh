# 第 7 章

你是否碰巧读过上一章关于笛卡尔坐标与极坐标转换的边栏《Atan2：这到底是什么玩意儿？》？你会发现这里遇到了同样的问题，只不过现在是从三维极坐标空间创建笛卡尔坐标。图 7-3 展示了从极坐标转换为笛卡尔坐标所需的全部数学知识。

*图 7-3. 笛卡尔坐标与极坐标转换*

当然，以下是执行相同转换的`UpdateExplosion`关键部分：

```
Public Sub UpdateExplosion(ByVal NumParticlesToEmit As Integer, ByVal VPosition As Vector3)
    ...
    ' 发射新粒子
    Dim Rand1 As Single = CSng(Rand.Next(Integer.MaxValue)) / _
        CSng(Integer.MaxValue) * CSng(Math.PI) * 2.0F
    Dim Rand2 As Single = CSng(Rand.Next(Integer.MaxValue)) / _
        CSng(Integer.MaxValue) * CSng(Math.PI) * 2.0F
    Particle.InitialPosition = VPosition
    Particle.InitialVelocity.X = CSng(Math.Cos(Rand1)) * _
        CSng(Math.Sin(Rand2)) * 100.0F
    Particle.InitialVelocity.Z = CSng(Math.Sin(Rand1)) * _
        CSng(Math.Sin(Rand2)) * 100.0F
    Particle.InitialVelocity.Y = CSng(Math.Cos(Rand2)) * 100.0F
    ...
End Sub 'UpdateExplosion
```

实际上就是这么简单。点精灵渲染的所有工作都已封装在`ParticleEffects`类中，你只需创建不同的方法来生成点精灵即可。现在编译并运行这个游戏，当敌方飞船被击中时，你应该会看到如图 7-4 所示的壮观爆炸效果（实际效果会好得多，因为游戏中是彩色的）。

![Image 108](img/index-358_1.jpg)

*为 Spacewar3D 添加视觉效果*

*图 7-4. 敌方飞船爆炸*

## 第 12 步：为 Spacewar3D 添加冲击波效果

关于上一步，你最应该注意到的有趣之处是：虽然它产生了惊人的视觉效果，但添加到游戏中却非常简单。最后这一步也完全属于同一类别。它将为爆炸效果做最后的润色，确保给人留下持久的印象。

在许多科幻电影中都能找到"冲击波环"效果，比如《星球大战》、《星际迷航》、《星河战队》以及其他以"星"字开头的电影。你将把同样的效果添加到自己的游戏中，而且无需花费数百万美元。

在一本面向初学者的游戏书中，你如何学会完成这样的壮举？

答案很简单，只要依靠你的老朋友——纹理先生和网格先生。

你将创建一个由简单、平坦的环形多边形集合组成的网格（图 7-5）。在这些多边形上，应用亮蓝色的纹理。

![Image 109](img/index-359_1.jpg)

*图 7-5. 冲击波网格*

然后，你围绕`PositionedMesh`创建一个新的包装类，它将使用你的`shockwave.x`网格。当冲击波被触发时，更新程序将开始快速向外缩放这个带有 alpha 混合的网格，从飞船被击中的位置开始，直到它逐渐淡出视野。

核心代码只是`Update`方法中的几行简单代码。

```
Public Sub Update(ByVal ElapsedTime As Single)
    Dim ScaleFactor As Single = ShockWaveMesh.Position.XScale
    ScaleFactor *= 1.2F + ElapsedTime
    ShockWaveMesh.Position.Scale(ScaleFactor, 1, ScaleFactor)
End Sub 'Update
```

其余代码遵循与其他基于网格的类（如`Ship`）相同的模式。此外，我们将留给你自己去查看`Ship`类中的代码，以了解冲击波、爆炸和推进效果是如何添加到游戏中的。到了这一步，应该已经相当明显了。

当然，现在剩下的就是引爆一切（见图 7-6）。尽情享受吧！

![Image 110](img/index-360_1.jpg)

*为 Spacewar3D 添加视觉效果*

*图 7-6. 敌方飞船爆炸，冲击波开始扩散*

## 总结

恭喜你！你现在拥有了一款可以向朋友炫耀的精彩游戏。

更棒的是，你现在已经掌握了足够的基础知识，可以开始编写自己的 3D 游戏了。

本书关于 3D 游戏的教学到此结束，但你仍然可以对 Spacewar3D 做很多事情，让它变得更有趣。以下是一些想法：

- 在游戏中增加更多玩家。

- 为你的飞船使用不同的模型。（在 DirectX SDK 目录下的`Samples\Media`文件夹中有几个可供使用。）

- 改变爆炸效果，使其受到飞船当前速度的影响。

- 尝试不同的光照技术。

你能做的事情真的没有限制，而 Spacewar3D 为你提供了一个很好的起点。现在去享受乐趣吧！