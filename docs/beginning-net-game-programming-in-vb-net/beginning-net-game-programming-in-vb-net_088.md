# 第 6 章

`SpaceSphere = New PositionedMesh(Device, "SpaceSphere.X")` End Sub

`Render`方法也略有改动。现在调用的是`SpaceSphere.Render()`，而非`DrawSubset`方法。

```
Protected Overrides Sub Render()

Input.GetInputState()

'将后台缓冲区清除为蓝色

Device.Clear(ClearFlags.Target Or ClearFlags.ZBuffer, _

Color.Blue, 1.0F, 0)

'开始场景渲染

Device.BeginScene()

Device.Transform.World = SpaceSphere.Position.WorldMatrix SpaceSphere.Render()

DrawingFont.DrawText(Nothing, "X: " + Destination.X.ToString() + " Y: " + _

Destination.Y.ToString(), New Rectangle(5, 5, Me.Width, Me.Height), _

DrawTextFormat.NoClip Or DrawTextFormat.ExpandTabs Or _

DrawTextFormat.WordBreak, Color.White)

Device.EndScene()

End Sub
```

如果现在直接运行这个程序，你会看到一幅美丽的太空场景呈现在眼前。这是怎么实现的呢？实际上，`SpaceSphere.x`文件中引用了一个名为`Universe2.dds`的特殊纹理文件。请记住，网格默认包含顶点（及其索引）、材质、纹理和动画信息。由于除了按 Escape 键退出演示外，我们没有支持任何键盘输入，因此你看到的画面相当简单。这对大多数游戏来说已经足够，但我们的 Spacewar3D 贡献者 Scott Haynie 提供了一个我们亲切地称为“海尼特效”的小功能。只需在`FrameMove`方法中插入一行代码，就能从背景纹理中获得“闪烁星光”的效果。

```
protected override void FrameMove() {

// 缓慢旋转太空，营造美妙的星光闪烁效果。

SpaceSphere.Position.RotateRel(-.001f * elapsedTime,-0.0001f * elapsedTime, 0);

}
```

这段代码的作用是利用实际纹理尺寸与玩家屏幕之间的差异，让`SpaceSphere`缓慢旋转。当设备尝试渲染每一帧时，纹理中的星星会以不同程度的白色进行插值。这导致场景的某些部分突然渲染成亮白色，而其他部分则缓慢从灰色过渡到黑色。最终效果是星星看起来在闪烁，以较低的渲染成本实现了不错的效果。请参阅侧边栏“特效：我们的感知如何影响现实”，了解更多关于你的感知如何影响游戏效果的内容。

至此，你终于完成了第 4 步。当然，目前能展示的东西并不多（或者像德克萨斯人说的那样，“话多字少”）。好消息是，你已经为接下来的几步打下了坚实的基础。那么，闲话少叙，让我们进入第 5 步。

## 特效：我们的感知如何影响现实

在游戏中加入像海尼特效这样酷炫的功能，总能有助于提升游戏的视觉体验。这是一个很棒的效果，看起来很像你仰望星空时看到的景象，但有一个小问题：它并不真实。

你可以问任何一位去过太空的宇航员，他们会告诉你：太空中的星星不会闪烁。这是因为闪烁效果是地球大气层扰动造成的。当然，这并不意味着模仿它是个坏主意。游戏应该融合各种奇妙元素——比如飞行更像飞机的飞船、粒子干扰器、火箭枪等——同时加入一些令人安心的“现实感”，例如闪烁星光效果。

其他例子包括游戏中加入“镜头光晕”效果，比如 Croteam 公司视觉震撼的《英雄萨姆》游戏中的效果，如图 6-13 所示。

镜头光晕在现实世界中并不存在，因为它是由相机镜头的折射畸变引起的。这常见于那些没有在镜头上使用特殊滤镜的电影中，当太阳出现在场景外缘时（大多数情况下，这种效果是刻意为之）。在 90 年代末，这成为许多游戏热衷加入的流行特性。不幸的是，它在其他游戏中被过度使用，以至于 GameSpy 将其年度“游戏中最被滥用的特性”奖项命名为“镜头光晕奖”。

*图 6-13. Croteam 公司《英雄萨姆》游戏中的镜头光晕效果*



