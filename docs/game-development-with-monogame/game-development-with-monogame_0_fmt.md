![](img/978-1-4842-7771-3_CoverFigure.jpg)

ISBN 978-1-4842-7770-6 电子版 ISBN 978-1-4842-7771-3 [`doi.org/10.1007/978-1-4842-7771-3`](https://doi.org/10.1007/978-1-4842-7771-3)

© Louis Salin and Rami Morrar 2022 标准 Apress 声明：本书中可能出现的商标名称、标识和图片，仅用于编辑目的且为了商标所有者的利益，并非有意侵犯商标权。本书中使用的商品名称、商标、服务标记及类似术语，即使未明确标注，也不应视为对其是否受专有权利保护的判断依据。出版方、作者及编辑确信，本书中的建议和信息在出版之日是真实准确的。出版方、作者及编辑不对其中可能存在的任何错误或遗漏提供任何明示或暗示的担保。出版方对已出版地图中的司法管辖权主张保持中立。

本 Apress 印记由隶属于 Springer Nature 的注册公司 APress Media, LLC 出版。

注册公司地址：1 New York Plaza, New York, NY 10004, USA。

*谨以此书献给我的家人和朋友，是你们一直推动我前进。*

*——拉米·莫拉尔*

# 引言

本书是原版《MonoGame Mastery》的续作。如果你还没有读过原版，我强烈建议你在阅读本书之前先去看看。本书涵盖更多进阶技术，从在游戏中集成不同语言到设置调试环境。最后，我们还将讨论一些有助于在 `MonoGame` 中简化开发的知名库。

读完本书后，你将更深入地掌握 `MonoGame` 编程，并更高效地利用内容管道工具。在本书前半部分，你将回顾之前的 2D 射击游戏，并使用关卡编辑器对其进行改进。后半部分，你将制作一个小型 2D 平台游戏，其中使用纹理着色器和粒子引擎。你还将了解一些知名库（附其 `GitHub` 链接），查看它们的源代码及其功能。希望你会发现本书对你的编程工作有所帮助。

# 致谢

我必须感谢 `MonoGame` 论坛和 `Discord` 服务器上的朋友们，他们为本书提供了知识和帮助。没有他们的帮助，我无法完成这本书。

还要感谢我的密友和家人，他们一直督促我坚持完成。如果没有他们的支持，我想我坚持不下来。

> ——拉米·莫拉尔

## 关于作者与技术审稿人

# 1. 游戏性能

将游戏概念转变为有趣且令人愉悦的游戏的第一步是审视并改进游戏性能。在开发游戏时，应始终将游戏性能放在心上。原因是运行缓慢的游戏会对玩家的游戏体验产生灾难性影响。从丢帧（阻碍玩家瞄准武器和射击敌人）到游戏卡顿（导致游戏无法正常游玩），糟糕的游戏性能是必须不惜一切代价避免的。

作为起点，请使用 Apress 出版的《MonoGame Mastery》一书中开发的游戏。在该书中，我们创建了一个游戏引擎和核心循环。在本书中，你将把它们提升到新的水平。该游戏的代码位于：[`https://github.com/Apress/monogame-mastery`](https://github.com/Apress/monogame-mastery)。

在本章中，你将学习：

* 如何测量游戏性能
* 如何处理丢帧
* 如何使用游戏对象池管理内存

## 测量游戏性能

为了在屏幕上连续显示的一系列图像中无缝检测运动（如动画或电子游戏），必须以足够快的速度连续显示图像，以欺骗人眼。如果速度慢于阈值，眼睛将有时间单独看清每张图像，而无法将它们连贯成流畅的动画。想象一下手翻书动画，书中的每一页都有一张单独的图像。如果你用大拇指控制速度快速翻页，当速度足够快时，大脑会将所有图像融合成运动的错觉。手翻书中的每一张图像称为一帧，而这些帧的显示速度以每秒帧数来衡量。

专家普遍认为，当每秒帧数（简称为 `FPS`）在 30 到 60 之间时，人眼会感知到运动。任何低于 30 `FPS` 的速度都会导致游戏延迟或卡顿的感觉。另一方面，高于 60 `FPS` 并不会改善动画的流畅度。总之，你的游戏理想情况下应每秒在屏幕上显示 30 到 60 帧。

然而，事情远不止于此。使用 `MonoGame` 时，每当一帧被绘制到屏幕上，框架都会同时调用游戏的 `Update()` 和 `Draw()` 方法，这意味着两者都必须及时执行才能达到所需的每秒帧数。如你所知，`Update()` 方法用于计算游戏状态的变化并考虑玩家输入，例如扣动扳机射击敌人。`Update()` 方法的调用频率决定了游戏对玩家的响应速度。也可以说，每秒调用 `Update()` 方法更频繁的玩家将比帧速率较慢的玩家更具优势。在一些竞技游戏中，更高的帧率已被证明能提高玩家的击杀死亡比（`KDR`）——这是一个衡量玩家在一场比赛中死亡次数与其击杀次数相比的指标。因此，更高的 `FPS` 更好，即使人眼在屏幕上感知不到太大差异。

除非你购买了高端游戏显示器，否则你的电脑屏幕很可能具有 60 赫兹（`Hz`）的刷新率，这衡量的是显示器每秒能够刷新屏幕图像的次数。如果这听起来与 `FPS` 相似，那是因为它们确实相似！对于 60 `Hz` 的显示器，每隔 1/60 秒屏幕就会显示一幅图像，从上到下快速绘制。这种显示图像的方法很重要。显卡告诉显示器要绘制什么，但绘制它需要一定的时间，因为每个像素（从上到下）都会在显示器上被点亮。如果在绘制过程中显卡告诉显示器绘制另一幅图像，显示器不会回到顶部重新点亮像素。相反，它会从上次停止绘制图像的位置开始绘制新图像。如果两帧略有不同（因为玩家在游戏中移动了），就会导致画面撕裂，如图 1-1 所示，图中正在绘制的图像有两个撕裂点，表明在一次刷新期间显示器被要求绘制三幅图像，每幅从三个不同的视角显示——这可能是由于游戏角色横向移动造成的。

![../images/508651_1_En_1_Chapter/508651_1_En_1_Fig1_HTML.jpg](img/508651_1_En_1_Fig1_HTML.jpg)

**图 1-1** 具有两个撕裂点的图像

为了避免任何画面撕裂效应，游戏中的 `FPS` 理想情况下应与显示器的刷新率相匹配，这样新图像总能从显示器顶部开始绘制。你不需要关心图像发送到显示器的时机是否匹配，因为 `MonoGame` 和显卡会处理这些细节。不过，你需要确保游戏能够以预期的每秒帧数运行，或者优雅地降低游戏计算量，使其能在可接受的速度下运行。请注意，在 60 `Hz` 的显示器上以 30 `FPS` 运行也是可行的，因为显示器可以在游戏发送新图像之前，将同一图像绘制两次。但这意味着玩家会感觉游戏的响应性有所下降。

为什么这些都很重要？因为 `MonoGame` 默认以 60 `FPS` 运行，它会尝试每秒调用 `Update()` 方法 60 次，并至少尝试以相同的频率调用 `Draw()` 方法。最后这一点很重要。`MonoGame` 会尽力每秒调用 `Update()` 60 次，但如果由于计算量过大或绘制时间过长导致帧率下降，它可能会跳过 `Draw()` 调用。相比始终如一地绘制屏幕，维护正确的游戏状态并处理玩家输入更为重要。例如，假设一个游戏对象每帧移动 10 个单位，并且其位置在每次调用 `Update()` 时都会更新，那么你希望该位置能够稳定地每秒更新 60 次。如果没有这种保证，你就需要基于当前帧与前一帧之间经过的时间来计算游戏对象的新位置，否则当游戏变慢时，不同机器上的游戏对象移动速度就会不一致。当游戏速度变慢时，`MonoGame` 会假定是因为 `Draw()` 方法执行缓慢，并会跳过它以试图追赶上来。

正如你将在下文看到的，你可以控制框架与显示器刷新率同步的能力，也可以更改游戏的 `FPS`。

### 检查游戏性能

有几种方法可以衡量游戏的性能。最简单的方法是使用开发环境中自带的集成诊断工具（如果有的话）。本项目代码使用 `Visual Studio` 编写，它包含了 `CPU` 和内存监视器，在调试模式下运行游戏时会实时更新。图 1-2 显示了游戏仅执行五秒后的内存概况。这个工具对于检测内存泄漏（即对象被创建后留在内存中的时间超出预期）以及检测 `.Net Framework` 的垃圾回收运行（这会破坏游戏性能并导致运行卡顿）非常有用。在图 1-2 中，可以通过内存图表顶部的倒置子弹头形状图标看到垃圾回收。

![../images/508651_1_En_1_Chapter/508651_1_En_1_Fig2_HTML.jpg](img/508651_1_En_1_Fig2_HTML.jpg)

图 1-2

游戏执行 5 秒后的内存使用情况

另一种衡量游戏性能的方法是随时间计算统计数据。如前所述，在运行时显示游戏每秒生成多少帧是很有用的。但由于该指标变化很快，你还可以通过记录过去六十帧的 `FPS` 测量值来跟踪其滚动平均值。其他有用的跟踪指标可以是滚动窗口内的最小和最大 `FPS`，以及 `Draw()` 和 `Update()` 方法的调用次数，因为在理想情况下它们应该被调用相同的次数。

# 游戏性能跟踪实现

为了跟踪这些指标，你需要更新现有游戏代码库，并添加一个新的游戏对象，该对象负责跟踪每秒帧数以及 `Update()` 和 `Draw()` 的调用次数。然后，将该新对象添加到 `MainGameState` 类中，并在 `BaseGameState` 类的 `_debug` 标志为 `true` 时将其显示在屏幕上。

首先，我们来创建这个类：

```csharp
public class StatsObject : BaseTextObject
{
    public const int ROLLING_SIZE = 60;
    private Queue _rollingFPS = new Queue();
    public float FPS { get; set; }
    public float MinFPS { get; private set; }
    public float MaxFPS { get; private set; }
    public float AverageFPS { get; private set; }
    public bool IsRunningSlowly { get; set; }
    public int NbUpdateCalled { get; set; }
    public int NbDrawCalled { get; set; }

    public StatsObject(SpriteFont font) : base(font)
    {
        NbUpdateCalled = 0;
        NbDrawCalled = 0;
    }

    public void Update(GameTime gameTime)
    {
        NbUpdateCalled++;
        FPS = 1.0f / (float) gameTime.ElapsedGameTime.TotalSeconds;
        _rollingFPS.Enqueue(FPS);
        if (_rollingFPS.Count > ROLLING_SIZE)
        {
            _rollingFPS.Dequeue();
            var sum = 0.0f;
            MaxFPS = int.MinValue;
            MinFPS = int.MaxValue;
            foreach (var fps in _rollingFPS.ToArray())
            {
                sum += fps;
                if (fps > MaxFPS)
                {
                    MaxFPS = fps;
                }
                if (fps < MinFPS)
                {
                    MinFPS = fps;
                }
            }
            AverageFPS = sum / _rollingFPS.Count;
        }
        else
        {
            AverageFPS = FPS;
            MinFPS = FPS;
            MaxFPS = FPS;
        }
    }

    public override void Render(SpriteBatch spriteBatch)
    {
        NbDrawCalled++;
        base.Render(spriteBatch);
    }
}
```

上面的类是一个游戏对象，意味着它可以被绘制到屏幕上。每次通过主游戏循环中的 `Draw()` 方法调用 `Render()` 方法时，计数器 `NbDrawCalled` 就会递增。类似地，每次调用 `Update()` 方法时，`NbUpdateCalled` 计数器都会递增，并计算你关心的统计数据。首先，它会用 `1.0` 除以 `gameTime.ElapsedGameTime.TotalSeconds` 来计算当前的 FPS 值，`gameTime.ElapsedGameTime.TotalSeconds` 是自上次调用 `Update()` 以来经过的秒数。这个值由 `MonoGame` 提供，应该小于 `1`。由于你的目标是每秒 `60` 帧，你期望 `gameTime.ElapsedGameTime.TotalSeconds` 大约等于 `1.0` 除以 `60`，即 `0.01667`。用 `1` 除以 `0.01667` 就得到 `60` FPS。然后，你将 FPS 存储到一个队列中，该队列会不断填充直到包含 `60` 个元素。一旦达到这个数量，代码就会持续向队列中添加一个新的 FPS 值，并弹出最旧的那个元素，这样队列里只保留最近的 `60` 个 FPS 值。接着，它会计算最近 `60` 次测量中的平均 FPS、最小 FPS 值和最大 FPS 值。最后，它复用基类的 `Text` 属性，生成最终要显示在屏幕上的字符串。效果如下：

```
FPS: 60.000237
Avg FPS: 60.000168
Running Slowly: false
Nb Updates: 1701
Nb Draws: 1700
```

变量 `IsRunningSlowly` 也由 `MonoGame` 提供，当框架检测到你的游戏跟不上节奏时，它会被设为 `true`。另外请注意，你在观察时 `NbUpdateCalled` 和 `NbDrawCalled` 可能相差 `1`，因为测量很可能是发生在一次更新之后、一次绘制调用之前，或者相反。

`StatsObject` 类可以添加到游戏引擎中以便在后续项目里使用，它派生自引擎的 `BaseTextObject` 类，后者具备在屏幕上绘制文本的能力，但需要一个 `SpriteFont` —— 一种用于渲染字体的特殊资源。游戏中已经包含了两个 `SpriteFont`，但这些字体的尺寸对你来说太大了，所以让我们新建一个 `SpriteFont`。

在内容管道工具中，在 `Fonts` 文件夹下新建一个名为 `Stats` 的 `SpriteFont`，如图 1-3 所示。

![../images/508651_1_En_1_Chapter/508651_1_En_1_Fig3_HTML.png](img/508651_1_En_1_Fig3_HTML.png)

图 1-3 添加新的 SpriteFont

现在打开由这个 `SpriteFont` 生成的文件来编辑字体大小。在内容管道工具中右键单击该 `SpriteFont`，选择“打开所在文件夹”（Open Containing Directory），如图 1-4 所示。这会打开 Windows 资源管理器并定位到该文件的位置。然后编辑生成的 `Stats.spritefont` 文件。将字体大小改为 `10`，如下所示：

```xml
<?xml version="1.0" encoding="utf-8"?>
<XnaContent xmlns:Graphics="Microsoft.Xna.Framework.Content.Pipeline.Graphics">
  <Asset Type="Graphics:FontDescription">
    <FontName>Arial</FontName>
    <Size>10</Size>
    <Spacing>0</Spacing>
    <UseKerning>true</UseKerning>
    <Style>Regular</Style>
    <CharacterRegions>
      <CharacterRegion>
        <Start>&#32;</Start>
        <End>&#126;</End>
      </CharacterRegion>
    </CharacterRegions>
  </Asset>
</XnaContent>
```

保存并关闭文件，然后生成资产内容管道。

![../images/508651_1_En_1_Chapter/508651_1_En_1_Fig4_HTML.jpg](img/508651_1_En_1_Fig4_HTML.jpg)

图 1-4 打开所在文件夹

现在你需要将新的游戏对象添加到你的游戏中。打开 `MainGameState.cs` 文件，并向类中添加以下私有变量：

```csharp
private const string StatsFont = "Fonts/Stats";
private StatsObject _statsText;
```

然后在 `LoadContent()` 方法中实例化 `StatsObject` 类：

```csharp
_statsText = new StatsObject(LoadFont(StatsFont));
_statsText.Position = new Vector2(10, 10);
if (_debug)
{
    AddGameObject(_statsText);
}
```

这将创建游戏对象并将其放置在屏幕左上角附近。只有当基类的 `_debug` 标志设为 `true` 时，你才会把它添加到要渲染的游戏对象列表中。

最后，在 `UpdateGameState()` 方法中添加以下代码：

```csharp
if (_debug)
{
    _statsText.Update(gameTime);
}
```

这将在 `_debug` 标志为 `true` 时调用 `Update()` 方法。将该标志设为 `true` 并运行游戏。图 1-5 展示了你应该看到的效果。

![../images/508651_1_En_1_Chapter/508651_1_En_1_Fig5_HTML.png](img/508651_1_En_1_Fig5_HTML.png)

图 1-5 屏幕上显示的游戏统计数据

### GameTime 类

如你所知，`MonoGame` 会调用 `Update()` 和 `Draw()` 方法，并传入一个 `GameTime` 参数。任何继承自 `Game` 类的类都会重写这两个函数：

```csharp
protected virtual void Draw(GameTime gameTime);
protected virtual void Update(GameTime gameTime);
```

正如你已经看到的，这个 `GameTime` 类因其提供的以下参数而对调试非常有用：

*   `TotalGameTime`
*   `ElapsedGameTime`
*   `IsRunningSlowly`

# GameTime 对象

`TotalGameTime` 记录游戏已运行的时间，它是一个 `TimeSpan`，包含两组可供检查的属性。第一组是以“Total”开头的属性，例如 `TotalMinutes` 和 `TotalSeconds`。它们会将整个时间跨度转换为所需的单位。例如，一个小时的时长将得到 60 `TotalMinutes`。同样，一分钟的时长将得到 0.01667 `TotalHours`。第二组属性是 `Days`、`Hours`、`Minutes`、`Seconds` 和 `Milliseconds`。它们会给出时间跨度的特定部分。例如，总游戏时间为 1 小时 47 分 10 秒时，将得到 0 `Days`、1 `Hours`、47 `Minutes`、10 `Seconds` 和 0 `Milliseconds`。

`ElapsedGameTime` 也是一个时间跨度，但用于计算两次 `Update()` 调用或两次 `Draw()` 调用之间所花费的时间。

最后，`IsRunningSlowly` 是由 `MonoGame` 设置的参数，用于指示框架正在跳过帧以试图追赶并维持所需的 FPS 设置。作为开发者，你可以利用这个标志来保护游戏中资源密集的部分，例如关闭某些粒子效果。

接下来你将使用 `GameTime` 对象来学习控制游戏 FPS 的各种策略。

## 控制游戏的帧率设置

默认情况下，`MonoGame` 会尝试以 60 帧/秒运行游戏。但它并非总能做到这一点，或者游戏开发者可能希望自行控制帧率设置。总而言之，你有几个选项可供选择，并且可以相互配合使用：

*   让 `MonoGame` 默认以 60 FPS 运行。
*   告诉 `MonoGame` 与显示器的刷新率同步。
*   告诉 `MonoGame` 不与显示器的刷新率同步。
*   告诉 `MonoGame` 使用固定时间步长，即每一帧所花费的时间。如果一帧的更新和绘制提前完成，`MonoGame` 会暂停以填充剩余的时间。
*   告诉 `MonoGame` 尽可能快地运行。

要让 `MonoGame` 与显示器的刷新率同步，你需要将 `GraphicsDeviceManager` 的 `SynchronizeWithVerticalRetrace` 标志设置为 `true` 或 `false`，如 `MainGame.cs` 中所示。

```csharp
protected override void Initialize()
{
    graphics.PreferredBackBufferWidth = _DesignedResolutionWidth;
    graphics.PreferredBackBufferHeight = _DesignedResolutionHeight;
    graphics.IsFullScreen = false;
    graphics.SynchronizeWithVerticalRetrace = false;
    graphics.ApplyChanges();
}
```

另一方面，`MonoGame` 的固定时间步长用于强制游戏每帧花费完全相同的时间。因此，如果出于某种原因你想强制游戏以 50 FPS 运行，可以告诉 `MonoGame` 使用 0.02 秒的固定时间步长，这样每秒就会过去 50 帧。这通过将 `MainGame` 类的 `IsFixedTimeStep` 设置为 `true`、`TargetElapsedTime` 设置为 0.02 来实现，如下所示在 `Program.cs` 文件中：

```csharp
game.IsFixedTimeStep = true;
game.TargetElapsedTime = TimeSpan.FromSeconds(1.0f / 50);
```

将 `IsFixedTimeStep` 设置为 `false` 会导致 `MonoGame` 连续调用 `Update()` 和 `Draw()` 方法而不暂停，这可能会产生 2000 FPS，除非 `SynchronizeWithVerticalRetrace` 设置为 `true`，此时游戏的帧率将与显示器的刷新率匹配。

你正在深入研究的那款游戏的作者发现，关闭与显示器的垂直同步并强制游戏以 60 FPS 运行，会使游戏运行得更加流畅，尽管这存在屏幕撕裂的风险。目前游戏编写方式的一个缺点是，所有游戏对象的速度都假设游戏以 60 FPS 运行。你可以尝试更改游戏的 FPS 并观察其表现。任何低于 60 的值都会导致所有游戏对象（包括玩家的战斗机）移动得慢得多。同样，在更高的 FPS 值下，游戏运行得更快！考虑到你希望能够在不同的 FPS 值下运行游戏，你将对该游戏进行的一项改进是在速度计算中使用 `GameTime` 对象。例如，不要假设 60 FPS 并且让 `PlayerSprite` 的 `PlayerHorizontalSpeed` 为每帧 10.0，而应该以每秒为单位设置速度，即每秒 600 个单位（10.0 乘以 60）。然后在移动计算中，你使用 `600 * gameTime.ElapsedGameTime.TotalSeconds` 进行移动。这应该能确保飞机在 30 FPS 或 120 FPS 下以相同的速度移动。

## 使用对象池

导致游戏性能下降的最大潜在因素之一是垃圾回收器，它会在 .Net Framework 认为有必要释放一些内存并清理不再被引用的对象时运行。这种对未使用对象的回收可能会非常频繁，也可能根本不发生，具体取决于程序的设计方式。垃圾回收器运行得越频繁，它占用本应用于执行 `Update()` 方法的 CPU 时间就越多，从而影响游戏性能。

避免垃圾回收器运行的一种技术是确保你的对象始终被游戏中的另一个对象引用。例如，当子弹飞出屏幕不再需要时，你可以将它们添加到一个非活动对象列表中。由于它们仍然被非活动列表引用，因此不会触发垃圾回收器将它们从内存中清理掉。然而，这种策略并不是一个好的解决方案。非活动对象列表会随着时间的推移不断增长。在弹幕类游戏中，会产生成千上万颗子弹，然后存储在列表中，导致内存使用无限增长。

相反，你应该找到一种方法来重用非活动对象。当游戏需要子弹时，你可以查看非活动子弹列表，看看是否有可用的子弹，重置它们的变量和属性，然后重用它们。你基本上是在使用翻新过的子弹！你也可以预创建子弹。如果你知道一次需要多少颗子弹，就可以创建那么多颗子弹，并立即将它们放入非活动对象列表中，随时准备被游戏重用。这种技术称为池化，只不过非活动对象列表改称为池。

让我们为游戏引擎中的游戏对象实现一个通用的池：

```csharp
public class GameObjectPool<T> where T : BaseGameObject
{
    private LinkedList<T> _activePool = new LinkedList<T>();
    private LinkedList<T> _inactivePool = new LinkedList<T>();
}
```

`GameObjectPool` 是类型 `T` 的池，其中 `T` 必须是 `BaseGameObject`。这意味着你将能够创建 `BulletSprite` 对象或任何其他继承自 `BaseGameObject` 的类实例的池。该池有两个列表：一个活动列表和一个非活动列表。该类中的策略是在两个列表之间移动对象。注意，这些列表是链表。这是因为在链表中插入和删除对象是非常快的操作。让我们逐一查看该类的其余部分。

```csharp
public List<T> ActiveObjects
{
    get
    {
        var list = new List<T>();
        foreach (var gameObject in _activePool)
        {
            list.Add(gameObject);
        }
        return list;
    }
}
```

访问 `ActiveObjects` 属性会将链表中的元素复制到一个列表中，然后返回该列表。

```csharp
public T GetOrCreate(Func<T> createNbObjectFn)
{
    T activatedObject;
    if (_inactivePool.Count > 0)
    {
        var gameObject = _inactivePool.First.Value;
        gameObject.Initialize();
        gameObject.Activate();
        activatedObject = gameObject;
        _activePool.AddLast(gameObject);
        _inactivePool.RemoveFirst();
    }
    else
    {
        var gameObject = createNbObjectFn();
        gameObject.Activate();
        activatedObject = gameObject;
        _activePool.AddLast(gameObject);
    }
    return activatedObject;
}
```

# 游戏对象池

## 对象池的基本原理

当游戏需要一个新对象时，会调用 `GetOrCreate()` 函数。它首先查看非活动列表，看是否有可用的未使用对象。如果有，它会将其从非活动列表中移除，重新初始化，调用其 `Activate()` 方法，将其添加到活动对象列表，并返回该对象。如果没有可用对象，那么它将需要实例化一个新对象。但是，由于该函数不知道如何实例化类型 `T` 的对象，它必须使用调用者传入的一个 lambda 函数，该函数将返回所需类型的新实例。然后这个新对象被激活，添加到活动对象列表，最后返回。

## 对象的停用

```csharp
public void DeactivateObject(T gameObject, Action postDeactivateFn)
{
    var activeObject = _activePool.Find(gameObject);
    if (activeObject != null)
    {
        gameObject.Deactivate();
        _activePool.Remove(gameObject);
        _inactivePool.AddLast(gameObject);
    }
    postDeactivateFn(gameObject);
}
```

`DeactivateObject` 方法用于当游戏不再需要某个对象时。它接收一个需要被停用的对象参数，以及一个 lambda 表达式，用于执行任何游戏所需的后停用步骤。首先，代码在活动对象列表中查找该对象。如果找到，则停用该对象，将其从活动对象列表中移除，并添加到非激活池中。最后，调用后停用 lambda。

## 便利方法

最后，还有一些便利方法，使调用更加方便。

```csharp
public void DeactivateObject(T gameObject)
{
    DeactivateObject(gameObject, _ => { });
}

public void DeactivateAllObjects(Action postDeactivateFn)
{
    foreach (var gameObject in ActiveObjects)
    {
        DeactivateObject(gameObject, postDeactivateFn);
    }
}

public void DeactivateAllObjects()
{
    foreach (var gameObject in ActiveObjects)
    {
        DeactivateObject(gameObject);
    }
}
```

## 在游戏中的应用

有了 `GameObjectPool`，你现在可以用它来池化游戏中的子弹，避免触发垃圾回收。在 `GameplayState` 类中，下面的代码实现了这一点。

首先，子弹列表被更新为游戏对象池：

```csharp
private GameObjectPool _bulletList = new GameObjectPool();
```

进一步，游戏使用下面的代码创建子弹。大部分代码类似于该方法的老版本，关键区别在于你调用了子弹池的 `GetOrCreate()` 函数，传入一个 lambda 表达式，该表达式知道如何创建新的 `BulletSprite` 对象，以防子弹池中没有可复用的非激活子弹。有趣的是，向游戏添加对象或从中移除对象（稍后你会看到）并不是 `GameObjectPool` 的职责。

```csharp
private void CreateBullets()
{
    var bulletY = _playerSprite.Position.Y + 30;
    var bulletLeftX = _playerSprite.Position.X + _playerSprite.Width / 2 - 40;
    var bulletRightX = _playerSprite.Position.X + _playerSprite.Width / 2 + 10;
    var bullet1 = _bulletList.GetOrCreate(() => new BulletSprite(_bulletTexture));
    var bullet2 = _bulletList.GetOrCreate(() => new BulletSprite(_bulletTexture));
    bullet1.Position = new Vector2(bulletLeftX, bulletY);
    bullet2.Position = new Vector2(bulletRightX, bulletY);
    AddGameObject(bullet1);
    AddGameObject(bullet2);
}
```

然后，`UpdateGameState()` 方法被更新为只更新池中的活动子弹：

```csharp
public override void UpdateGameState(GameTime gameTime)
{
    foreach (var bullet in _bulletList.ActiveObjects)
    {
        bullet.MoveUp();
    }
}
```

在下面的代码中，`DetectCollisions()` 方法使用活动子弹进行计算，当子弹击中其他对象时，该对象被停用，然后从游戏中移除。

```csharp
private void DetectCollisions()
{
    var bulletCollisionDetector = new AABBCollisionDetector(_bulletList.ActiveObjects);
    bulletCollisionDetector.DetectCollisions(_enemyList.ActiveObjects, (bullet, chopper) =>
    {
        _bulletList.DeactivateObject(bullet, b => RemoveGameObject(b));
    });
}
```

当游戏重置（玩家死亡后）时，所有子弹会一次性被停用：

```csharp
private void ResetGame()
{
    _bulletList.DeactivateAllObjects(obj => RemoveGameObject(obj));
}
```

## 总结

在本章中，你了解了为什么游戏性能应该在游戏开发早期就加以考虑。你将 FPS 作为游戏性能的度量单位，并了解了当游戏逻辑无法在期望的时间片内完成，导致跳帧时会发生什么。你还探讨了每秒帧数与计算机显示器刷新率之间的关系。最后，你讨论了如何创建对象池以最小化触发垃圾回收器的机会——垃圾回收器是导致游戏性能下降的主要元凶之一。

还有其他提高游戏性能的方法，本书不会讨论。仅提另一种技术：游戏不一定需要在每次 `Update()` 调用中都执行所有的更新逻辑，就像你现在做的那样。虽然读取玩家输入和在屏幕上移动对象应该尽可能频繁地发生，但 AI 代理或网络代码不必每秒执行六十次。想象一个敌人在碎砾中寻找路径。一旦找到路径，可以每秒只更新四次，而不是六十次。

这是你针对本章开头提到的游戏进行性能改进的首次尝试。下一步将是扩展内容管道工具，使关卡作为资源被读取，而不是与源代码一起构建的嵌入资源。