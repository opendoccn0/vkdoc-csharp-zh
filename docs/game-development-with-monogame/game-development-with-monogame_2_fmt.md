# 4. 关卡编辑器

现在，让我们将注意力转向构建一个关卡编辑器。你正在升级的原版游戏使用了一个非常有限的系统来定义其关卡。它由文本文件组成，其中每行由逗号分隔的字段描述了屏幕上显示的内容。这些关卡文件也不包含任何背景绘制数据，因为它们假设游戏中有一个无限滚动的背景。

正如你在第[3]章中所看到的，你正在摆脱向下滚动对象的游戏平台。相反，你现在使用一个在世界中向上移动的摄像机，这将迫使你重新定义游戏显示对象的方式。

这似乎是投资构建一个合适的关卡编辑器并考虑使用新的背景图块和对象来美化游戏的好时机。OpenGameArt.org 用户 Chabull 创建了一套非常漂亮的图块和对象供你使用：[`https://opengameart.org/users/chabull`](https://opengameart.org/users/chabull)

创建一个关卡编辑器需要大量代码，不可能涵盖所有内容，例如如何创建 Windows 窗体、如何绑定事件、新的关卡定义，以及用于加载和保存关卡的内容管道扩展。这些信息大部分在其他书籍、在线教程或本书的其他章节中都有介绍。

在本章中，你将：

*   学习如何将 MonoGame 显示嵌入到 Windows 窗体应用程序中。
*   构建一个关卡编辑器来设计、加载和保存关卡。
*   使用图集来组织地面和建筑纹理。

## MonoGame.Forms

构建关卡编辑器的挑战之一是能够同时拥有一个显示正在设计的世界游戏屏幕，以及一个呈现所有可用纹理的用户界面。用户界面应允许你执行以下操作：

*   选择一个纹理以供使用。
*   将纹理放置到游戏世界中。
*   从游戏世界中移除纹理。
*   通过按下按钮保存或加载关卡。

这种游戏元素与 UI 元素的混合并不容易实现。程序员可以创建一个游戏状态，像实际游戏一样显示世界，同时提供 2D UI 元素（如菜单、列表和可点击的按钮），让玩家能够创建、加载和保存关卡。例如，任天堂的《马里奥制造》就使用了这种技术，因为所有玩家同时也是关卡建造者。如果程序员已经拥有一套不错的 2D UI 元素，这也不难做到。事实上，你将在后面的章节中自己构建一个。

然而，对于使用 Windows 的我们来说，最快的方法是将 Windows 窗体元素与同一个应用程序中显示的游戏窗口混合，如图 4-1 所示。

![../images/508651_1_En_4_Chapter/508651_1_En_4_Fig1_HTML.png](img/508651_1_En_4_Fig1_HTML.png)

图 4-1 将 MonoGame 窗口添加到 Windows 窗体应用程序

为了实现这一点，你将使用 `MonoGame.Forms`，这是一个由 Marcel Härtel 提供的免费库，它允许你将 MonoGame 窗口视为一个 Windows 窗体 UI 元素，可以拖放到你的关卡编辑器中。

你可以在此处找到源代码：[`https://github.com/sqrMin1/MonoGame.Forms`](https://github.com/sqrMin1/MonoGame.Forms)。该库的文档可在此处找到：[`https://github.com/sqrMin1/MonoGame.Forms/blob/master/MonoGame.Forms.Readme.md`](https://github.com/sqrMin1/MonoGame.Forms/blob/master/MonoGame.Forms.Readme.md)

### 编辑器的工作方式

让我们来了解一下如何使用编辑器创建关卡。如图 4-1 所示，屏幕上最大的控件是来自 `MonoGame.Forms` 的 `GameControl`。它用于显示当前关卡，可以从屏幕左上角的“关卡”下拉选择器中选择。切换关卡将导致 `GameControl` 开始显示所选关卡。

当按下“加载”或“保存”按钮时，关卡编辑器会加载或保存当前选中的关卡。加载关卡时，它会加载一个已有的已编译 `.xnb` 关卡文件。另一方面，保存关卡时，它会生成一个 `.xml` 文件，该文件需要被添加到资源管道中并编译成 `.xnb` 文件，以便游戏和游戏编辑器都能使用它。

最后，在屏幕右侧有一个带有四个选项卡的选项卡控件：

*   地面
*   建筑
*   对象
*   事件

每个选项卡包含一个可以放置到世界中的图块、纹理、游戏对象或事件的列表。此外，每个选项卡代表世界的一个层，以帮助你组织纹理的绘制顺序。背景图块绘制在建筑之前，建筑绘制在游戏对象之前。我们将在后面详细说明这个过程。

在选项卡控件中切换选项卡会告诉游戏控件使用哪个层。同样，更改列表视图中当前选中的项会告诉游戏控件要将哪个项放置到世界中。

### 创建 `GameEditor` 项目

`MonoGame.Forms` 的文档非常出色，新建一个项目也很简单。但由于兼容性问题，你首先需要在解决方案中创建一个面向 .Net 4.8 Framework 的 Windows 应用程序项目。右键单击解决方案，选择“添加” -> “新建项目”。然后选择“Windows Forms App (.NET Framework)”模板，如图 [4-2] 所示。

![../images/508651_1_En_4_Chapter/508651_1_En_4_Fig2_HTML.png](img/508651_1_En_4_Fig2_HTML.png)

图 4-2 为关卡编辑器创建一个新的 Windows Form 项目

点击“下一步”，将项目命名为 `GameEditor`。现在你应该有一个空白的 Windows Forms 应用程序，接下来将向其中添加 `MonoGames.Form`。

### 安装 `MonoGame.Forms`

使用 `NuGet` 可以轻松安装 `MonoGame.Forms`。在解决方案资源管理器中右键单击项目，选择“管理 NuGet 包”。然后搜索 `MonoGame.Forms` 包，安装 `MonoGame.Forms.DX`，这是该包的 DirectX 版本。你也可以选择使用该库的 OpenGL 版本，但其运行速度相比 DirectX 版本要慢得多。即使你的游戏使用了 OpenGL，只要确定关卡设计者使用的是 Windows 系统，你仍然可以使用 DirectX 来构建关卡编辑器。总而言之，除了性能问题外，选择哪个版本并没有太大区别。

### 创建 MonoGame 控件

现在你需要创建一个 Windows Form 控件，用于承载 MonoGame 的显示内容。为此，在 `GameEditor` 项目中新建一个名为 `GameControl` 的类，并让它继承 `MonoGame.Forms.Controls.MonoGameControl`：

```
using Microsoft.Xna.Framework;
using MonoGame.Forms.Controls;
namespace GameEditor
{
    public class GameControl : MonoGameControl
    {
        protected override void Initialize()
        {
            base.Initialize();
        }
        protected override void Update(GameTime gameTime)
        {
            base.Update(gameTime);
        }
        protected override void Draw()
        {
            base.Draw();
        }
    }
}
```

这段代码重写了从 `MonoGameControl` 继承的三个基本 MonoGame 方法：`Initialize()`、`Update()` 和 `Draw()`。和常规游戏一样，当场景需要初始化、更新或绘制到屏幕时，MonoGame 会调用这三个方法。编译你的代码，以便 Visual Studio 能够发现这个新控件。

现在你可以将该控件添加到窗体中了。首先，将 `Form1.cs` 重命名为 `GameEditorForm.cs`，并让 Visual Studio 一并重命名相关的类。然后，双击 `GameEditorForm.cs` 看到一个空白的 Windows Form。在 Visual Studio 的“工具箱”选项卡中，你应该能看到一个 `GameControl`，可以将其拖放到窗体上，如图 [4-3] 所示。

![../images/508651_1_En_4_Chapter/508651_1_En_4_Fig3_HTML.png](img/508651_1_En_4_Fig3_HTML.png)

图 4-3 工具箱中显示的新 `GameControl`

将控件拖放到窗体上，如图 [4-4] 所示，然后运行项目。你应该会在 Windows 应用程序中看到一个蓝色的屏幕，如图 [4-5] 所示。

![../images/508651_1_En_4_Chapter/508651_1_En_4_Fig5_HTML.png](img/508651_1_En_4_Fig5_HTML.png)

图 4-5 运行中的应用中的空白 MonoGame 控件

![../images/508651_1_En_4_Chapter/508651_1_En_4_Fig4_HTML.png](img/508651_1_En_4_Fig4_HTML.png)

图 4-4

从 Visual Studio 中看到的带有 MonoGame 控件的 Windows 应用程序

现在你已经准备好开始构建关卡编辑器了！

## 资产管理

为了构建关卡，你需要能够访问资源，这些资源是由 `Game` 项目中的“内容管道工具”构建的。你也可以为 `GameEditor` 添加一个全新的内容管道工具，但这意味着需要重复内容管道及其编译资源所需的扩展，并且每当修改资源时，都需要在 `Game` 和 `GameEditor` 中分别修改两次。

相反，你将把编译后的 `.xnb` 资源文件导入到 `GameEditor` 中，并使用与 `Game` 项目中类似的目录结构。这样，字体、关卡和精灵的组织方式与你当前的游戏资源保持一致。

每当资源被修改时，都需要将其导入到 `GameEditor` 项目中。使用 Visual Studio 的生成前事件，这并不难实现。

你创建的关卡将保存为 `.xml` 文件。如图 [4-6] 所示，保存后，这些关卡 `.xml` 文件需要被复制到你的游戏资源中并在那里编译。但是由于你会使用内容管理器来加载这些关卡，`GameEditor` 需要能够访问编译后的 `.xnb` 文件来读取关卡数据，这意味着你需要将编译后的关卡文件复制回 `GameEditor` 的内容文件，并在加载每个关卡之前重新生成项目。

![../images/508651_1_En_4_Chapter/508651_1_En_4_Fig6_HTML.png](img/508651_1_En_4_Fig6_HTML.png)

图 4-6

编辑关卡资源的生命周期

这有点繁琐，但可以使用生成前和生成后事件轻松地自动复制文件。

让我们先从 `Game` 项目中复制一些 `.xnb` 文件到游戏编辑器中。首先，在 `GameEditor` 目录下创建一个新的 `Content` 文件夹。然后在 `Content` 文件夹中创建以下子文件夹：

*   `Sprites`

*   `Levels`

*   `Atlas`

你最终会用到这三个文件夹，但首先将 `Game\Content\bin\Windows\Sprites\ Turrets\Tower.xnb` 复制到 `GameEditor\Content\Sprites` 目录中。两个项目之间的目录结构不必完全一致，只要保持条理清晰即可。

从现在开始，在 MonoGame forms 控件中工作的方式与使用 MonoGame 非常相似。例如，显示 Tower 精灵就像在控件的 `Draw()` 方法中加载并渲染它一样简单：

```
var tower = Editor.Content.Load("Sprites\Tower");
Editor.spriteBatch.Draw(
tower, new Rectangle(0, 0, tower.Width, tower.Height), Color.White);
```

代码看起来很熟悉，区别在于 `Content Manager` 和 `SpriteBatch` 是通过 `MonoGame.Forms` 控件的 `Editor` 属性来访问的。

### 使用更好的瓦片和游戏对象集合

正如本章开头所讨论的，我们将用一组新的背景瓦片和游戏对象来更新游戏。图 [4-8] 和 [4-9] 展示了将要使用的内容片段。

![../images/508651_1_En_4_Chapter/508651_1_En_4_Fig8_HTML.png](img/508651_1_En_4_Fig8_HTML.png)

图 4-8

可供使用的新建筑纹理！

![../images/508651_1_En_4_Chapter/508651_1_En_4_Fig7_HTML.png](img/508651_1_En_4_Fig7_HTML.png)

图 4-7

可供使用的新背景瓦片！

## MonoGameControl 类

让我们简要快速地看一下 `MonoGame.Forms` 提供了什么。首先，它是一个 UI 控件，这意味着它拥有与普通 Windows UI 控件相同的事件。例如，你可以重写 `OnMouseDown()` 方法，该方法会在用户点击控件的任意位置时被调用。当你之后想要在世界中放置对象时，这会非常方便。你还会重写 `OnMouseDown()` 和 `OnMouseUp()`，这两个方法都来自 `Control` 基类。

`MonoGameControl` 类包含了在屏幕上显示一个基本蓝色窗口所需的一切，它通过以下继承链从几个基类继承：`MonoGameControl` > `GameControl` > `GraphicsDeviceControl` > `Control`。这些基类中的每一个都有特定的职责，并提供一些实用方法供你构建关卡编辑器。它还提供了一个重要的 `Editor` 属性，允许你访问常用的 MonoGame 对象，比如内容管理器和 `SpriteBatch`。

`GameControl` 基类让你的 UI 控件能够调整游戏循环，例如每次只运行几帧，或者仅在鼠标悬停在控件上时更新世界，而不是运行你熟悉的无限 60 FPS。

`MonoGameControl` 类还继承了 `GraphicsDeviceControl`，后者负责管理对 MonoGame 图形设备的访问。它还定义了抽象的 `Initialize()` 和 `Draw()` 方法，并提供了一些可以绑定的额外鼠标相关事件。

最后，`GraphicsDeviceControl` 基类直接位于 `Control` 类之上，负责维护图形设备。

## 构建你的编辑器

着手构建关卡编辑器是一项耗时的工作，在编写代码之前必须先考虑某些设计要素。

首先，关卡编辑器是复用游戏已有的场景渲染能力，还是使用自己的渲染能力？在游戏和关卡编辑器之间共享代码有明显的好处，因为维护两个图形引擎会带来额外的工作量。然而，有些事情你可能只想在编辑器中做而不允许在游戏中做。例如，你可能希望拉远摄像机以将一个大关卡适配到屏幕上。

另一个问题是：你将如何保存关卡？你将使用什么数据模式来存储关卡信息？你是复用已有的东西，还是定义全新的东西？在你的情况下，你正在重新设计关卡结构和文件格式，因此你在关卡编辑器中使用的任何东西都会被游戏复用。如果关卡编辑器能够将关卡保存并重新加载为一个编译后的资源，那么游戏也应该能够毫无问题地做到这一点。

你打算如何将元素放置到关卡中？你的背景图块会很适合放入网格中，但像建筑物和敌人这样的游戏对象可能出现在任何位置，这意味着你需要跟踪它们精确的 X 和 Y 坐标。

最后，你将使用哪些 UI 控件来让用户轻松地选择和放置图块及对象到关卡中？在这里，你将自动生成图块和对象的列表，它们将被放置在不同的层上：背景图块放在背景层，建筑物放在建筑物层，而你可以与之交互（并可摧毁）的游戏对象放在对象层。最后，你还会有一个事件层，用于在关卡上可视化一条线，当用户越过这条线时会触发某种事件，例如生成直升机。回顾图 4-1，每个层都显示在屏幕右侧的一个选项卡控件中，每个选项卡代表可以放置在单个层上的对象。当放置对象时，它属于哪个层由当前在 MonoGame 控件中选择的选项卡决定。

这些设计决策是完全客观的，取决于手头的目标。它们绝不是构建关卡编辑器的最优方法，并且随着游戏变得更加复杂，需要随着时间的推移进行修订。

### 搭建舞台

考虑到你想要获取图块和对象的列表，并将它们放置到世界中，你需要实现以下功能：

*   左键单击放置选中的对象。

*   右键单击从当前选中的层中移除鼠标光标下的对象。

*   中键单击并拖动来在世界中移动摄像机。

*   基于纹理图集自动填充图块和对象的列表。

*   选择要编辑的关卡。

*   加载和保存关卡。

### 添加摄像机

目前，你的 `GameControl` 类在关卡编辑器中显示为一个蓝色大矩形。我们来做些改动：将关卡内部的区域涂上某种绿色。请看图 4-9，它在 `GameControl` 内部展示了浅蓝色和更绿的颜色。如果你在黑白屏幕下阅读，应该会看到两种不同的灰度。较深绿色区域表示当摄像机向上滚动时游戏将显示的区域，而浅蓝色区域表示不可见区域。这有助于了解物体应该放置在世界中的什么位置才能被看到。

当关卡编辑器启动时，它会显示一个空白面板。所有内容似乎都被涂成了较深的绿色。但一旦摄像机就位，你就能移动它，暴露出世界中那些浅蓝色的区域。

![../images/508651_1_En_4_Chapter/508651_1_En_4_Fig9_HTML.png](img/508651_1_En_4_Fig9_HTML.png)

图 4-9

移动摄像机会暴露出世界中那些在游戏中不可见的部分

```
namespace GameEditor
{
    public class GameControl : MonoGameControl
    {
        private Texture2D _backgroundRectangle;
        private OrthographicCamera _camera;
        private bool _cameraDrag;
        protected override void Initialize()
        {
            base.Initialize();
            _backgroundRectangle = new Texture2D(GraphicsDevice, 1, 1);
            _backgroundRectangle.SetData(new[] { Color.CadetBlue });
            var viewportAdapter = new DefaultViewportAdapter(Editor.graphics);
            _camera = new OrthographicCamera(viewportAdapter);
            ResetCameraPosition();
            _draggedTile = null;
            OnInitialized(this, EventArgs.Empty);
        }
    }
}
```

这段代码声明了三个成员变量：一个用于绘制较深绿色的背景纹理、摄像机，以及一个布尔标志。当中键按下时，该标志会被设为 `true`，表示摄像机将开始移动。随后在 `Initialize()` 方法中，为每个成员变量赋值，并将摄像机位置重置到游戏世界的底部：

```
private void ResetCameraPosition()
{
    _camera.Position = new Vector2(
        0,
        Level.LEVEL_LENGTH * TILE_SIZE - ClientSize.Height
    );
}
```

此处 `TILE_SIZE` 是一个常量，设为 128 像素宽，正好是图 4-7 中每个背景图块的宽高。`Level` 是一个类，关卡编辑器会在你编辑关卡时用它来保存关卡信息，稍后将进一步讲解。不过现在，你只需要使用关卡长度来确定摄像机需要放在世界中的多深位置：

```
namespace GameEditor
{
    public class Level
    {
        public const int LEVEL_LENGTH = 100;
        public const int LEVEL_WIDTH = 10;
    }
}
```

100 这个数字完全是任意的，由设计者决定。宽度与之前游戏中的相同。这两个数字共同表示每个关卡的游戏世界宽度为 10 个图块，高度为 100 个图块。

现在，要使用鼠标在世界中拖拽摄像机，你需要重写从基类继承而来的 `OnMouseMove()`、`OnMouseDown()` 和 `OnMouseUp()` 方法：

```
private int _mouseX;
private int _mouseY;
protected override void OnMouseUp(MouseEventArgs e)
{
    base.OnMouseUp(e);
    if (e.Button == MouseButtons.Middle)
    {
        _cameraDrag = false;
    }
}
protected override void OnMouseMove(MouseEventArgs e)
{
    base.OnMouseMove(e);
    if (_cameraDrag)
    {
        _camera.Move(new Vector2(_mouseX - e.X, _mouseY - e.Y));
    }
    _mouseX = e.X;
    _mouseY = e.Y;
}
protected override void OnMouseDown(MouseEventArgs e)
{
    base.OnMouseDown(e);
    if (e.Button == MouseButtons.Middle)
    {
        _cameraDrag = true;
    }
}
```

当鼠标与 `GameControl` 交互时会调用这三个方法。.NET Framework 会根据触发的事件调用对应的方法。当中键按下时，将 `_cameraDrag` 变量设为 `true`；当中键释放时，变量重置为 `false`。最后，当鼠标移动时，检查 `_cameraDrag` 变量是否为 `true`。如果为 `true`，则`反向`移动摄像机！这一点很重要，因为反向移动摄像机会让世界跟随鼠标移动的方向移动，从而产生用鼠标拖拽世界的错觉。

摄像机移动多少取决于自上次调用 `OnMouseMove()` 以来鼠标移动了多少距离。通过成员变量 `_mouseX` 和 `_mouseY` 记录上一次的鼠标位置。为了计算摄像机的移动量，用上一次的鼠标位置减去当前鼠标位置，并将得到的向量用于调用 `_camera.Move()`。

### 使用图集来绘制地面瓦片

现在你已经能够移动摄像机了，接下来需要将背景瓦片和游戏纹理加载到图集中。图集本质上是一张大纹理，其中包含许多聚合到单个图像中的小纹理，就像是由许多不同方块拼接而成的被子。图集中的每个部分都是一个纹理，包含位置、名称以及它在图集中的坐标信息。

你将在 `GameControl` 类中使用 `MonoGame.Extended` 的 `TextureAtlas` 类：

```
public Dictionary Atlas { get; private set; }
protected override void Initialize()
{
    Atlas = new Dictionary();
    var groundTiles = GetGroundTiles();
    var buildingTiles = GetBuildingTiles();
    var objectTiles = GetGameObjects();
}
```

`Initialize()` 方法的这一部分创建了一个字典对象，用于将图层名称（“ground”、“buildings” 和 “objects”）映射到包含该图层所需所有纹理的图集。我们来看看 `GetGroundTiles()` 方法：

```
private Dictionary GetGroundTiles()
{
    return new Dictionary
    {
        { "sand", new Rectangle(0, 0, 128, 128) },
        { "beach_tm_02_grass", new Rectangle(128, 0, 128, 128) },
        { "beach_tm_02", new Rectangle(256, 0, 128, 128) },
        { "beach_tm_01_grass", new Rectangle(384, 0, 128, 128) },
        { "beach_tm_01", new Rectangle(512, 0, 128, 128) },
        { "beach_tl_grass", new Rectangle(640, 0, 128, 128) },
        { "beach_tl", new Rectangle(768, 0, 128, 128) },
        { "beach_rm_05_grass", new Rectangle(896, 0, 128, 128) },
        ...
    }
}
```

`GetGroundTiles()` 方法创建了一个字典，将纹理名称（如 “beach_tm_02_grass”）与图集中该纹理对应的 `Rectangle` 关联起来。编写这个过程相当繁琐，目前是硬编码的。这并不理想，可以像前一章处理动画数据那样进行改进：改为保存到 XML 文件中，并通过内容管道工具加载。

然后你可以像这样创建地面纹理图集：

```
var groundAtlas = new TextureAtlas(GROUND, _groundTexture, groundTiles);
```

从现在开始，`MonoGame.Extended` 会处理一切。你只需要将这个图集添加到你的图集字典中：

```
Atlas.Add(GROUND, groundAtlas);
```

现在你可以像下面这样按名称访问图集中的纹理：

```
var texture = Atlas[GROUND]["beach_tm_02_grass"];
```

不过，在完成所有这些之前，照例还有一件事需要处理。你需要一种方式，让 `GameControl` 在其完全初始化时通知拥有它的 `GameEditorForm`。问题在于，`GameControl` 将拥有地面瓦片和游戏对象的纹理列表，而 `GameEditorForm` 需要这些列表来填充其列表框。但是，在 `GameControl` 完全初始化之前，它无法访问这些列表。你将在 `GameControl` 上添加一个事件，该事件在初始化完成后触发。

```
public event EventHandler OnInitialized;
```

`OnInitialized()` 事件在 `GameControl` 类的 `Initialize()` 方法底部触发，这将让 `GameEditorForm` 知道它终于可以访问纹理列表了。

在 `GameEditorForm` 中，你监听此事件，并开始将图集纹理名称加载到 Windows 窗体上的地面 `ListView` 中，如下代码所示：

```csharp
public GameEditorForm()
{
    InitializeComponent();
    gameControl.ClientSize = new System.Drawing.Size(1280, 720);
    gameControl.OnInitialized += GameControl_OnInitialized;
}

private void GameControl_OnInitialized(object sender, System.EventArgs e)
{
    foreach (var tile in gameControl.Atlas[GameControl.GROUND])
    {
        groundListView.Items.Add(tile.Name);
    }
}
```

一旦 `GameControl` 初始化完成，`GameEditorForm` 就会收到该事件，然后查询 `GROUND` 图集纹理列表，并将名称添加到游戏编辑器右侧面板的 `ListView` 中。

随后对建筑物图集和图层重复此过程。

## 在关卡中添加、移动和删除对象

到目前为止，你所做的是将包含许多子图像的大型纹理图像加载到三个图集（`GROUND`、`BUILDINGS` 和 `OBJECTS`）中，这些图集由 `GameControl` 引用。初始化完成后，`GameControl` 会向 `GameEditorForm` 发送一个事件，通知它可以查询每个图集中所有独立纹理的名称，并在 UI 中显示它们，以便用户选择并放置到世界中。如何知道哪个纹理需要放置到哪个图层上，是 `GameEditorForm` 的责任，它会监控应用右侧控件中选中的选项卡，以及该选项卡内选中的对象或瓦片。以下代码在 `GameEditorForm` 中处理了这一点。首先，你需要在 `GameControl_OnInitialized()` 方法中绑定选项卡控件和列表视图控件的选择事件：

```csharp
private void GameControl_OnInitialized(object sender, System.EventArgs e)
{
    InitializeListsOfTiles();
    groundListView.ItemSelectionChanged += GroundListView_ItemSelectionChanged;
    buildingsListView.ItemSelectionChanged += BuildingsListView_ItemSelectionChanged;
    objectsListView.ItemSelectionChanged += ObjectsListView_ItemSelectionChanged;
    listViewScreenEvents.ItemSelectionChanged += ListViewScreenEvents_ItemSelectionChanged;
    objectTabControl.SelectedIndexChanged += ObjectTabControl_SelectedIndexChanged;
}
```

正如之前所见，初始化瓦片列表后，你接着进入每个选项卡内的列表视图控件，并绑定到它们的 `ItemSelectionChanged` 事件，该事件会告诉你用户刚刚选择了哪个项。你还绑定了选项卡控件的 `SelectedIndexChanged` 事件，以了解刚刚选中了哪个选项卡。

我们来看看地面列表视图事件处理程序的实现：

```csharp
private void GroundListView_ItemSelectionChanged(
    object sender, ListViewItemSelectionChangedEventArgs e)
{
    gameControl.CurrentElementName = e.Item.Text;
}
```

这里没有太复杂的操作。你只需将游戏控件的 `CurrentElementName` 属性设置为选中项的名称，该名称与你之前初始化的某个图集键完全相同。

当更改选中的选项卡时调用的事件处理程序也非常相似：

```csharp
private void ObjectTabControl_SelectedIndexChanged(object sender, System.EventArgs e)
{
    gameControl.CurrentLayer = objectTabControl.SelectedTab.Text;
    gameControl.CurrentElementName = null;
}
```

你通过记住当前所在选项卡的名称，在游戏控件中跟踪当前图层。然后重置当前元素名称，因为先前选中的项不应被允许放置到它不应该存在的图层上。

现在你已经能够跟踪当前选中的图层和当前选中的项，可以添加一些代码，根据鼠标点击的位置将项放置到世界中。让我们看看如何在 `GameControl` 的 `OnMouseDown()` 方法中实现这一点：

```csharp
if (e.Button == MouseButtons.Left)
{
    if (CurrentElementName != null && CurrentElementName.Length > 0)
    {
        if (CurrentLayer == GROUND)
        {
            var point = GetGridCoordinates();
            if (point.X >= 0 && point.X < Level.LEVEL_WIDTH && point.Y >= 0 && point.Y < Level.LEVEL_LENGTH)
            {
                GetGroundGrid()[point.X, point.Y] = CurrentElementName;
            }
        }
        else if (CurrentLayer == BUILDINGS)
        {
            var worldCoords = _camera.ScreenToWorld(_mouseX, _mouseY);
            GetBuildings().Add(new GameEditorTileData(CurrentElementName, (int) worldCoords.X, (int) worldCoords.Y));
        }
        else if (CurrentLayer == OBJECTS)
        {
            var worldCoords = _camera.ScreenToWorld(_mouseX, _mouseY);
            GetObjects().Add(new GameEditorTileData(CurrentElementName, (int) worldCoords.X, (int) worldCoords.Y));
        }
    }
}
```

在这段代码中，当你在游戏世界中点击鼠标左键时，会先确认是否有 `CurrentElementName`。如果没有，说明用户尚未选择物品，也就没有东西可以放置。否则，根据 UI 中选中的选项卡判断应该在哪一层。如果是“地面”选项卡，由于所有纹理尺寸相同，会将图块放入网格中。如果当前层是“建筑”或“物体”，则先使用 `MonoGame.Extended` 提供的便捷相机函数将鼠标坐标转换为世界坐标，然后将建筑或物体添加到对应的图层。

下面的 `GetGridCoordinates()` 函数会将鼠标坐标转换为世界坐标，再转换为数组索引，指向你在 10x100 的背景二维数组中点击的图块。

```csharp
private Point GetGridCoordinates()
{
    var worldCoords = _camera.ScreenToWorld(_mouseX, _mouseY);
    var gridX = (int) worldCoords.X / TILE_SIZE;
    var gridY = (int) worldCoords.Y / TILE_SIZE;
    return new Point(gridX, gridY);
}
```

回到之前的函数中，`GetObjects()`、`GetBuildings()` 和 `GetGroundGrid()` 函数的定义如下，它们暴露了用于追踪这些对象的底层数据结构：

```csharp
private string[,] GetGroundGrid()
{
    return GetCurrentLevel().GroundGrid;
}

private List<GameEditorTileData> GetBuildings()
{
    return GetCurrentLevel().Buildings;
}

private List<GameEditorTileData> GetObjects()
{
    return GetCurrentLevel().Objects;
}
```

## 游戏编辑器功能

`GetCurrentLevel()` 返回项目中 `Level` 类的实例，该类负责保存需要写入关卡 `.xml` 文件的所有数据。由于 UI 当前提供编辑五个不同关卡的选择，`GetCurrentLevel()` 会选中当前关卡，然后返回地面图块、建筑列表或物体列表。可以看到，地面网格是一个简单的二维数组，而建筑和物体则是 `GameEditorTileData` 的列表，其定义如下：

```
public class GameEditorTileData
{
    public string Name { get; set; }
    public int X { get; set; }
    public int Y { get; set; }
    public GameEditorTileData() { }
    public GameEditorTileData(string name, int x, int y)
    {
        Name = name;
        X = x;
        Y = y;
    }
}
```

上面每个图块或物体都有一个名称和在世界中的位置。这些信息会在你点击“保存”按钮时保存下来。

要删除物体，需要等到鼠标右键被点击，然后遍历当前层的所有物体，直到找到鼠标坐标落在其边界框内的物体。如果找到，则将该物体从该层中移除。在 `OnMouseDown()` 方法中添加如下代码：

```
if (e.Button == MouseButtons.Right)
{
    if (CurrentLayer == GROUND)
    {
        var point = GetGridCoordinates();
        GetGroundGrid()[point.X, point.Y] = null;
    }
    else if (CurrentLayer == BUILDINGS)
    {
        var tile = GetAtlasTileFromCoords(BUILDINGS, GetBuildings());
        GetBuildings().Remove(tile);
    }
    else if (CurrentLayer == OBJECTS)
    {
        var tile = GetObjectTileFromCoords();
        GetObjects().Remove(tile);
    }
}
```

这里的代码确保你点击的是鼠标右键。然后，如果当前层是地面层，则获取与鼠标坐标对应的网格坐标，并将该网格图块设为 `null`。否则，如果当前层是建筑层或物体层，则尝试找到位于鼠标光标下的建筑或物体（如下方代码所示），并将其从该层中移除。

```
private GameEditorTileData GetAtlasTileFromCoords(
    string atlasName, List tileList)
{
    var worldCoords = _camera.ScreenToWorld(_mouseX, _mouseY);
    // 查找被点击的物体
    foreach (var tile in tileList)
    {
        var tileLocationInWorld = new Rectangle(
            tile.X, tile.Y,
            Atlas[atlasName][tile.Name].Bounds.Width,
            Atlas[atlasName][tile.Name].Bounds.Height);
        if (tileLocationInWorld.Contains(worldCoords))
        {
            return tile;
        }
    }
    return null;
}
```

再次将鼠标坐标转换为世界坐标，并遍历列表中的所有物体，直到找到边界框包含该点的物体。

现在，你的物品已经作为 `Level` 对象保存在内存中，接下来需要绘制它们。

### 在屏幕上绘制物品

绘制纹理对你来说应该很熟悉。在调用 `Draw()` 方法期间，首先遍历所有地面物品进行绘制。然后遍历建筑，使它们绘制在地面之上，最后在建筑之上绘制物体。

## 绘制逻辑

```csharp
protected override void Draw()
{
    base.Draw();
    var transformMatrix = _camera.GetViewMatrix();
    Editor.spriteBatch.Begin(transformMatrix: transformMatrix);
    Editor.spriteBatch.Draw(
        _backgroundRectangle,
        new Rectangle(-5, -5, TILE_SIZE * Level.LEVEL_WIDTH + 10,
            TILE_SIZE * Level.LEVEL_LENGTH + 10),
        Color.White);
    DrawGround();
    DrawBuildings();
    DrawObjects();
    Editor.spriteBatch.End();
}
private void DrawGround()
{
    for (int y = 0; y < Level.LEVEL_LENGTH; y++)
    {
        for (int x = 0; x < Level.LEVEL_WIDTH; x++)
        {
            DrawGridElement(GROUND, GetCurrentLevel().GroundGrid[x, y], x, y);
        }
    }
}
private void DrawBuildings()
{
    foreach (var obj in GetBuildings())
    {
        DrawAtlasTile(_buildingTexture, BUILDINGS, obj.Name, obj.X, obj.Y);
    }
}
private void DrawObjects()
{
    foreach (var obj in GetObjects())
    {
        var gameObject = GameObjects[obj.Name];
        var rectangle = new Rectangle(
            obj.X,
            obj.Y,
            gameObject.Width,
            gameObject.Height
        );
        Editor.spriteBatch.Draw(
            gameObject.Texture, rectangle, gameObject.Texture.Bounds,
            Color.White);
    }
}
private void DrawAtlasTile(
    Texture2D texture, string atlasName,
    string tileName, int x, int y)
{
    if (tileName != null && tileName != "")
    {
        var rectangle = new Rectangle(
            x,
            y,
            Atlas[atlasName][tileName].Width,
            Atlas[atlasName][tileName].Height
        );
        Editor.spriteBatch.Draw(
            texture, rectangle,
            Atlas[atlasName][tileName].Bounds, Color.White);
    }
}
private void DrawGridElement(string atlasName, string tileName, int x, int y)
{
    if (tileName != null && tileName != "")
    {
        var rectangle = new Rectangle(
            x * TILE_SIZE,
            y * TILE_SIZE,
            TILE_SIZE,
            TILE_SIZE
        );
        Editor.spriteBatch.Draw(
            _groundTexture, rectangle,
            Atlas[atlasName][tileName].Bounds, Color.White);
    }
}
```

这段代码没有太多需要讨论的内容。其中大部分逻辑是遍历要绘制的物体，决定它们在屏幕上的绘制位置，然后使用 `Editor.spriteBatch()` 函数进行绘制。

### 添加游戏事件

游戏事件是你可以放入游戏世界的最后一种“对象”。当玩家越过世界中的一条水平线时，这些事件就会被触发——由于玩家会被强制不断向上移动，这个时刻总会发生。

一旦越过，事件便会触发，游戏将执行某些动作，例如显示关卡开始的文本、祝贺玩家完成关卡，或者生成敌方的直升机。可用事件的列表定义在 `PipelineExtensions` 项目中，因为你希望将它们与关卡数据一起保存：

```csharp
namespace PipelineExtensions
{
public class GameEditorEvent
{
public int Y { get; set; }
public static GameEditorEvent GetEvent(string typeName)
{
var fullyQualifiedName = $"PipelineExtensions.{typeName}";
var eventType = Type.GetType(fullyQualifiedName);
if (eventType != null)
{
return (GameEditorEvent) Activator.CreateInstance(eventType);
}
return null;
}
}
public class GameEditorGenerate2Choppers : GameEditorEvent
{
public GameEditorGenerate2Choppers() { }
}
public class GameEditorGenerate4Choppers : GameEditorEvent
{
public GameEditorGenerate4Choppers() { }
}
public class GameEditorGenerate6Choppers : GameEditorEvent
{
public GameEditorGenerate6Choppers() { }
}
public class GameEditorStartLevel : GameEditorEvent
{
public GameEditorStartLevel() { }
}
public class GameEditorEndLevel : GameEditorEvent
{
public GameEditorEndLevel() { }
}
}
```

每个事件都有一个 `Y` 坐标，用于指示触发线的位置。它们还提供了一个实用方法，允许代码根据一个包含事件类型名称的字符串来实例化事件。这在加载关卡时会非常有用，因为事件名称在 `.xml` 文件中会以字符串形式存在，或者当你在选项卡控件中显示事件类型并让用户选择要显示的事件时也会用到。上面的 `GetEvent()` 函数接受一个字符串参数，并尝试创建一个与事件名称匹配的 `Event` 对象的新实例。

事件在 `GameControl` 中有自己的图层，在屏幕上显示为细长的半透明红色矩形。你可能还记得在本章开头的图 4-1 中见过它们。

与对象和建筑类似，你可以通过鼠标左键和右键单击来在屏幕上添加或移除它们。

可用事件的列表会手动添加到图 4-10 所示的列表视图中，具体代码在 `GameEditorForm` 类中如下：

```
listViewScreenEvents.Items.Add(typeof(GameEditorGenerate2Choppers).Name);
listViewScreenEvents.Items.Add(typeof(GameEditorGenerate4Choppers).Name);
listViewScreenEvents.Items.Add(typeof(GameEditorGenerate6Choppers).Name);
listViewScreenEvents.Items.Add(typeof(GameEditorStartLevel).Name);
listViewScreenEvents.Items.Add(typeof(GameEditorEndLevel).Name);
```

![../images/508651_1_En_4_Chapter/508651_1_En_4_Fig10_HTML.jpg](img/508651_1_En_4_Fig10_HTML.jpg)

图 4-10 可用事件列表

当用户选择一个事件并在关卡中点击时，你会找到与该名称匹配的类名，并将其添加到当前关卡的事件列表中。

我们不会详细讲解 `GameControl` 屏幕上管理事件的代码，因为它与我们已介绍过的内容非常相似，但让我们快速看一下仅为游戏编辑器中的事件添加的一个额外特性。由于所有事件在游戏屏幕上看起来都一样，你需要一种方法来区分它们。当鼠标光标悬停在这些事件上时，你会在应用程序的左下角显示事件详情，如图 4-11 所示。

![../images/508651_1_En_4_Chapter/508651_1_En_4_Fig11_HTML.png](img/508651_1_En_4_Fig11_HTML.png)

图 4-11 屏幕上显示的事件详情

为了实现这一点，你监听鼠标移动，一旦鼠标悬停在这些红色矩形之一上，就会触发一个 .NET 事件，`GameEditorForm` 会监听该事件并显示游戏事件的详情。

在 `OnMouseMove()` 方法中，你添加：

```csharp
var evt = GetEventFromCoords();
if (evt != null)
{
    OnEventSelected(this, new EventSelectedArgs(this, evt));
}
else
{
    OnEventDeselected(this, EventArgs.Empty);
}
```

这两个事件定义如下：

```csharp
public event EventHandler OnEventSelected;
public event EventHandler OnEventDeselected;
```

然后，`GameEditorForm` 通过以下方式绑定到这些事件：

```csharp
gameControl.OnEventSelected += GameControl_OnEventSelected;
gameControl.OnEventDeselected += GameControl_OnEventDeselected;
```

事件处理程序的代码如下：

```csharp
private void GameControl_OnEventSelected(object sender, EventSelectedArgs e)
{
    groupBoxEventDetails.Visible = true;
    labelEventDetails.Text = e.GameEditorEvent.GetType().Name;
}
private void GameControl_OnEventDeselected(object sender, System.EventArgs e)
{
    groupBoxEventDetails.Visible = false;
}
```

## 总结

在本章中，你学习了创建关卡编辑器的基本知识，最终目标是能够生成关卡，随后由游戏加载，并以与关卡编辑器完全相同的方式显示，唯一的细微差别是游戏不会在屏幕上真正显示游戏事件。

遗憾的是，我们并没有查看所有已编写的代码，因为那会花费相当多的时间。我们也没有深入探索用于存储关卡数据的数据结构，因为它只是一个包含数组和列表的简单容器。而且虽然 `Level` 对象包含了保存和加载关卡所需的方法，但我们在关于管道扩展的那一章中已经介绍过如何实现。

掌握这些知识后，你应该能够获取 Chabull 在 Open Game Art 网站上提供的其他纹理图集（参见本章开头的链接），并将它们添加到编辑器中！