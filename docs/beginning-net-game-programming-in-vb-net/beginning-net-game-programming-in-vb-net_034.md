# 第 2 章



### **注意**

在 Visual Basic 中，你可以创建同名但参数不同的方法来实现不同的行为。正如你在“面向对象编程”部分所见，这被称为方法重载（method overloading），这并不是一个新概念；许多面向对象语言已经具备此特性。

创建多个同名但参数不同的方法的主要目的是，为使用你类的程序员提供足够的灵活性，让他们在特定情况下只使用所需的参数。例如，如果你要创建一个在整个游戏中固定不变的角色（sprite），你可能希望在创建角色时传递这个固定位置；如果角色每次都会移动，那么最好只传递图像名称，依此类推。

### 绘制与擦除角色代码

一个基本角色（Sprite）类的最后两个方法，如前所述，必须是`Draw`和`Remove`方法。

```
Public Sub Remove(ByVal WinHandle As System.IntPtr)
    Dim GraphBack As Graphics = Graphics.FromHwnd(WinHandle)
    GraphBack.DrawImage(BackgroundImage, _
        New Rectangle(Location.X * CInt(Scale), _
        Location.Y * CInt(Scale), IMAGE_SIZE, IMAGE_SIZE), _
        New Rectangle(Location.X * CInt(Scale), _
        Location.Y * CInt(Scale), IMAGE_SIZE, IMAGE_SIZE), _
        GraphicsUnit.Pixel)
    GraphBack.Dispose()
End Sub

Public Overloads Sub Draw(ByVal WinHandle As System.IntPtr)
    Dim GraphBack As Graphics = Graphics.FromHwnd(WinHandle)
    GraphBack.DrawImageUnscaled([Source], Location.X * CInt(Scale), _
        Location.Y * CInt(Scale))
    GraphBack.Dispose()
End Sub
```

在`Remove`方法中，你使用了一个所有角色共享的背景图像属性，该属性存储了游戏区域的背景图像。必须将此背景图像绘制在角色图像之上，以营造擦除角色的效果。由于你需要比`DrawImageUnscaled`提供的更灵活的功能，因此使用`DrawImage`函数将背景图像的特定矩形区域复制到角色图像上。

如果你想扩展该类以处理多种透明颜色或不同程度的透明度，可以调整构造函数以使用颜色映射表，如下列代码所示。颜色的 alpha 值范围从 255（不透明）到 0（完全透明）。

```
' 此示例代码演示了如何使用颜色映射表
' 为不同颜色分配不同的透明度。
Public Sub New(strImageName As String, ColorKey As Color)
    Dim ImgAttributes As ImageAttributes
    Dim ImgColorMap() As ColorMap
    Dim BackColor As Color
    Dim Width As Integer
    Dim Height As Integer

    [Source].FromFile((Application.StartupPath + "\" + strImageName))
    width = [Source].Width
    height = [Source].Height

    ImgColorMap(0).OldColor = ColorKey
    ImgColorMap(0).NewColor = New Color()
    ' 将 alpha 设置为 0 = 透明。
    ImgColorMap(0).NewColor.FromArgb(0, ColorKey.R, ColorKey.G, ColorKey.B)
    ImgAttributes.SetRemapTable(ImgColorMap, ColorAdjustType.Bitmap)
    graph.DrawImage([Source], New Rectangle(150, 10, Width, Height), _
        0, 0, Width, Height, GraphicsUnit.Pixel, ImgAttributes)
End Sub
```

使用`Graphics`对象的`Dispose()`方法可以确保`Graphics`对象使用的内存尽快被释放，这一点非常重要，因为你每秒会多次调用`Draw`和`Remove`方法。

至此，你将在游戏中使用的技术概念已解释完毕。我们将在下一节“游戏提案”中定义本章示例游戏`.Netterpillars`的一些细节。

## 第 2 章

### `Dispose()` 到底做了什么？

你应该已经熟悉公共语言运行时（CLR）处理自动垃圾回收的事实。其优点在于，它会处理你在系统中分配的所有小块内存，并确保一切保持整洁。但当你希望告诉运行时你想立即释放内存资源以供重用时，该怎么办？这时就需要用到`Dispose()`。对于任何实现了`IDisposable`接口的对象，它都会公开一个自定义的`Dispose()`方法，告诉运行时这些资源可以立即重用。一般来说，任何具有`Dispose()`方法的对象都应该在`try/finally`块内实现。这一点很重要，因为它确保`Dispose()`方法始终在`IDisposable`对象上被调用。例如，`Sprite.Draw()`方法实际上应该这样编写：

```
Public Sub Draw(WinHandle As System.IntPtr)
    Dim GraphBack As Graphics = Graphics.FromHwnd(WinHandle)
    Try
        GraphBack.DrawImageUnscaled([Source], Location.X * CInt(Scale), _
            Location.Y * CInt(Scale))
    Finally
        GraphBack.Dispose()
    End Try
End Sub
```

我们将把`.Netterpillars`代码中的`Dispose()`方法转换为正确格式的任务留作练习。

### 游戏提案

在创建游戏时，请记住第一步是编写一份清晰明确的游戏提案。这可以确保参与游戏创建过程的每个人都能理解并同意游戏目标。即使是复杂的游戏也必须从简单的提案开始，这样程序员才能基于先前确定的目标构建项目。

正如本章引言中所述，你将学习如何创建一个名为`.Netterpillars`的快节奏街机游戏。以下是关于该游戏的一些细节：

- 游戏目标是在游戏区域内控制一个类似毛毛虫的角色，尽量避免与其他毛毛虫或任何障碍物碰撞。如果发生碰撞，游戏结束。
- 游戏区域必须布满蘑菇，每当一条毛毛虫（netterpillar）吃掉一个蘑菇，它就会变大。
- 当所有玩家（电脑或人类）都死亡，或者最后一个蘑菇被吃掉时，游戏结束。
- 必须有一个配置界面，玩家可以在其中选择游戏区域大小、游戏中的蘑菇数量以及电脑控制的对手数量（从 0 到 3）。
- 游戏必须允许在未来版本中平滑地加入多人游戏功能，因此所有项目和编码都必须以此为目标。

为游戏创建不同配置的基本思路是增加游戏的耐玩性。这意味着游戏能在更长时间内吸引玩家。一种常见的方法是增加多种不同的游戏方式，以保持玩家的注意力。这种方法的一个很好的例子是微软的《帝国时代》：玩家可以开始新游戏，从头开始建设；或者玩家可以选择一个任务，其中呈现一个预先创建好的状态，他们必须解决一些特定问题才能赢得游戏。

在这个示例游戏中，玩家可以选择，例如，一个蘑菇密集的小型游戏区域，并尝试吃掉所有蘑菇而不被自己的尾巴困住；或者选择一个蘑菇较少但对手较多的大型区域，试图成为最长的毛毛虫，尽可能多地吃掉蘑菇，同时尝试用尾巴困住敌人来杀死它们。许多中间组合也是可能的，使游戏玩起来更有趣。

基本游戏计划确定后，是时候开始考虑技术细节了：为游戏创建一个项目。



### 游戏项目

一旦所有团队成员都认同项目愿景，就可以开始创建你的项目了。这可以简单到只是一份功能列表和一张手绘的草图类图。

即使你是独自工作，你也会发现，在实际编码之前进行组织和规划工作是非常有益的！

你的游戏项目将包含一个简单的类图，展示类、属性和方法，一个主程序工作流程定义，以及每个游戏屏幕的草稿（将在后续章节讨论）。

#### 定义游戏类与游戏引擎

基于你库中的 `Sprite` 类，游戏角色自然是游戏对象的首选候选。因此，你可以从游戏提案的主题列表中提取名词，并创建类图的初稿，如图 2-6 所示。

*图 2-6. 类图——初稿*

作为初稿，这看起来不错。这里你会看到一个在游戏提案中未提及的额外类：`Branch` 类。你加入它只是为了增加趣味性，以便在屏幕边缘用树枝来改善游戏的外观。

根据你在前一章学到的内容，必须有一个类来控制游戏场地和物理效果。由于这个类将拥有比第 1 章的 `GameField` 类更多的功能，你将为其使用一个更合适的名称：`GameEngine`。

在将这个类放入你的类图之前，必须明确游戏引擎应该做什么和不应该做什么。也就是说，游戏引擎只负责创建和维护游戏角色活动的整个环境。通常，游戏引擎会根据现实世界的物理定律（重力、作用力与反作用力等）工作，其真实程度取决于游戏目标。

游戏引擎不包含 AI 控制。相反，它只是对游戏角色施加约束，无论这些角色是由计算机还是人类控制。因此，你需要另一个类来控制计算机控制的网虫的 AI。由于这个类必须与游戏引擎高度集成（以收集信息，使其能够做出决策——例如选择移动方向），你将把这个类创建为 `GameEngine` 类的子类。

因为精灵必须能够访问游戏场地的背景以便擦除自身，你还需要在类图中将 `Sprite` 类作为游戏引擎的派生类包含进来。

最终的类图（不含属性和方法）如图 2-7 所示。请注意，这并非正确的类图，也不是唯一的方法。这只是一个想法，如果你不同意——那太好了！这说明你对这个主题理解得非常透彻，以至于已经有了自己的看法。

*图 2-7. 类图——第二稿*

至于属性（特性）和方法，你可以将之前学到的知识作为起点，并在此基础上进行构建。

经过更多的头脑风暴后，你为每个类选择了一组属性和方法，如图 2-8 所示。处理游戏对象的类不会带来任何意外，而其他类，例如 `AI` 类，则是根据你以往类似项目的经验创建的。

*图 2-8. 最终的类图*

你现在不需要有一个完全完成的类图，只需一个编码指南即可。你可以在稍后的游戏编码阶段重新查看这个类图，并在出现新想法和问题时根据需要进行调整。即使是最详细的项目也不是一成不变的；编码开始后总会发生修改。德怀特·艾森豪威尔将军的一句话非常适合这种情况：“没有一场战斗是按照作战计划赢得的，但没有一场战斗是在没有计划的情况下赢得的。”

在接下来的章节中，我们将讨论图 2-8 中所示的每个类，包括对其属性和方法的简要说明。

#### Sprite 类

你将使用在“精灵与性能提升技巧”部分中定义的此类，作为所有其他游戏对象的基类。请记住，此类的所有成员（属性和方法）也会成为派生类的成员。

#### Netterpillar 类

`Netterpillar` 类将控制网虫角色在屏幕上的绘制，无论是人类控制还是计算机控制的角色。它将包含一些方法，用于使网虫变大（当它吃蘑菇时），并存储角色的位图和当前状态。表 2-7 列出了此类成员的初步建议及其简短描述。

*表 2-7. Netterpillar 类的成员*

| **类型** | **名称** | **描述** |
|----------|----------|----------|
| 方法 | `New` | 你将拥有一个重载的构造函数，它将加载网虫的多个图像：头部（看向不同方向）和身体部位。 |
| 方法 | `Draw` | 重载函数，用于绘制网虫的所有部分。 |
| 方法 | `Move` | 这里使用 `Move` 比 `Erase` 更合适：根据当前方向移动头部和每个身体部位，仅在最后一个身体部位移动后才擦除场地。 |



