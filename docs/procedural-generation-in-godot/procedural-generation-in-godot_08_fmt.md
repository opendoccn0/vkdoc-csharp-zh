# 4. 重制推箱子游戏

我们正在学习如何为游戏生成出色的程序化内容。现在是时候通过使用这些技能制作一个游戏来巩固我们目前所学的内容了。

在前两章中，我们学习了如何创建和使用节点以及瓦片集。我们将使用这两者来重制一款经典游戏，名为推箱子。

推箱子实际上是一个完整的游戏类型，但我希望我们专注于一个简单的实现版本，该版本大约在 1980 年发布。

![](img/533934_1_En_4_Figa_HTML.jpg)

一张图片展示了这个益智游戏的一页，其中有几个瓦片、箱子和点，以及一个精灵角色。

*将箱子推到点上*

这个游戏是关于将箱子推到点上的。这是一个益智游戏，移动的顺序很重要。

我们不会制作一个准备发布的游戏，当然如果你愿意，也可以这样做。相反，我希望我们实现以下几个目标：

- 创建一个关卡选择菜单
- 设计两到三个关卡，用数组表示每个关卡的布局
- 使用这些数组绘制瓦片和节点
- 实现玩家移动
- 允许玩家移动箱子
- 检测箱子是否在点上，以触发胜利状态

让我们开始吧。

## 创建关卡

我们可以沿用设置实验项目时的相同流程。创建新项目后，我们可以创建以下节点和脚本：

1.  一个模板 `Screen` 节点，附带对应的 `GameScreen` 类脚本
2.  一个 `LevelSelectionScreen` 节点，附带一个 `extends GameScreen` 的脚本
3.  一个 `PlayScreen` 节点，附带另一个 `extends GameScreen` 的脚本

你的文件夹和文件结构应如下所示：

![](img/533934_1_En_4_Figb_HTML.jpg)

*从三个屏幕开始*

接下来，让我们思考如何设计每个关卡。最好能有一个模板资源来定义每个关卡共有的几种类型和属性。为此，我们创建一个新文件夹并向其中添加一个新脚本：

![](img/533934_1_En_4_Figc_HTML.jpg)

*创建新脚本*

该脚本应继承自 `Resource` 类，我们可以将其保存为 `level.gd`：

![](img/533934_1_En_4_Figd_HTML.jpg)

*继承自 `Resource`*

这个类应包含描述每个关卡的属性。我们可以使用枚举（即可能值的列表）来定义可绘制的对象类型：

*此代码来自 `resources/levels/level.gd`*

```
extends Resource
class_name GameLevel
enum types {
    wall_top_left,
    wall_top,
    wall_top_right,
    wall_right,
    wall_bottom_right,
    wall_bottom,
    wall_bottom_left,
    wall_left,
    empty,
    player,
    crate,
    dot,
    door,
}
@export var name := "New level"
@export var width := 7
@export var layout : Array[types] = [
    types.wall_top_left, types.wall_top, types.wall_top, types.wall_top, types.wall_top, types.wall_top, types.wall_top_right,
    types.wall_left, types.empty, types.empty, types.empty, types.empty, types.empty, types.wall_right,
    types.wall_left, types.empty, types.empty, types.empty, types.empty, types.empty, types.wall_right,
    types.wall_left, types.empty, types.empty, types.empty, types.empty, types.empty, types.wall_right,
    types.wall_left, types.empty, types.empty, types.empty, types.empty, types.empty, types.wall_right,
    types.wall_left, types.empty, types.empty, types.empty, types.empty, types.empty, types.wall_right,
    types.wall_bottom_left, types.wall_bottom, types.wall_bottom, types.wall_bottom, types.wall_bottom, types.wall_bottom, types.wall_bottom_right,
]
```

每个关卡都需要一个名称，因此添加导出的 `name` 属性是合理的。不过，接下来的几个属性需要一些解释。我希望我们退一步思考一下如何用算法构建关卡。

我们需要的算法是：从数组中读取关卡布局，并在瓦片地图上或使用节点进行绘制。这就是为什么 `layout` 数组中的每个元素都是一种方块类型，它可以代表墙壁、板条箱甚至玩家。`width` 属性告诉我们的绘制代码布局中每行有多少个方块。

这个 `layout` 数组描绘了一个被墙壁包围的空房间。这是一个示例，用于展示我们期望关卡设计师提供的数据类型。像这样的自定义资源非常有用，它允许我们定义一种自定义数据类型，以便在其他节点中引用。

我们不需要将此脚本链接到场景，而是需要创建此自定义资源的实例，并为其设置自定义数据值。我们可以右键单击 `resources/levels` 文件夹，然后选择 *新建资源* 选项：

![](img/533934_1_En_4_Fige_HTML.jpg)

*在文件资源管理器中创建新资源*

然后，我们可以在可创建的资源列表中通过搜索名称找到这个自定义资源：

![](img/533934_1_En_4_Figf_HTML.jpg)

*选择我们的自定义资源*

这个自定义资源的实例具有我们可以在属性检查器中设置的属性。我们可以决定每个关卡有多少个方块宽，并创建一个方块类型数组，其元素数量是 *宽度* 的倍数。我选择定义一个与示例大小相同的布局——7 个方块宽，7 个方块高：

![](img/533934_1_En_4_Figg_HTML.jpg)

*以方块为单位定义关卡布局*

以这种方式思考布局可能有些棘手。我建议，如果你遇到困难，可以先在方格纸上设计关卡，然后再创建这个资源。

![](img/533934_1_En_4_Figh_HTML.jpg)

*7 × 7 网格布局的数组索引*

花些时间设计两到三个这样的关卡，并创建它们对应的资源文件。我们将在下一节中用到它们。

## 选择关卡

到目前为止，我们已经创建了一些关卡以及关卡选择屏幕的占位符。现在让我们将两者连接起来，以便能够从关卡选择屏幕启动我们的关卡。

首先，我们需要从关卡选择屏幕导出一个关卡列表，并在屏幕上为每个关卡绘制按钮。我们可以设置一些节点来简化布局：

![](img/533934_1_En_4_Figi_HTML.jpg)

*用于简化按钮放置的布局节点*

我们需要编写一个脚本，将每个配置好的关卡资源加载为一个按钮，我们可以用这个按钮来启动该关卡：

*此代码来自 `nodes/screens/level_selection_screen.gd`*

```
extends GameScreen
@export var levels : Array[Resource]
@onready var _vbox := $CenterContainer/VBoxContainer
func _ready() -> void:
    for level in levels:
        var new_button = Button.new()
        new_button.text = level.name
        new_button.connect("pressed", func():
            print("load level: " + level.name)
        )
        _vbox.add_child(new_button)
```

我们可以导出一个包含已设计关卡的数组，这样就能通过属性检查器将它们链接起来。当关卡选择屏幕加载时，我们会遍历每个链接的关卡。为每个关卡创建一个新按钮，并将其添加到我们设置的 `VBoxContainer` 中。

我们还可以定义一个 lambda 表达式，用于在玩家按下按钮时执行。切换回 *2D* 选项卡，转到属性检查器，并链接你设计的关卡：

![](img/533934_1_En_4_Figj_HTML.jpg)

*链接我们的关卡*

现在是启动游戏看看一切是否按预期运行的好时机。将关卡选择屏幕设置为启动时加载的默认屏幕，然后点击按钮！

![](img/533934_1_En_4_Figk_HTML.jpg)

*点击所有按钮*

如果你没有看到任何按钮，或者点击按钮时控制台没有打印文本，那么说明有问题。请返回并检查语法错误。

## 切换屏幕

如果你从未切换过屏幕，这可能会有点麻烦。这需要在灵活性和简洁性之间取得平衡。我们希望创建和使用的机制具有可扩展性，这样我们就能在不大量修改代码的情况下添加更多屏幕。同时，我们也希望调用的函数易于使用。

实现这一目标的一个好方法是在全局 `Constants` 类中存储一个屏幕查找表。让我们从 `Node` 节点创建一个新文件夹和一个新场景：

![](img/533934_1_En_4_Figl_HTML.jpg)

*创建一个新的* `Node` *场景*

![](img/533934_1_En_4_Figm_HTML.jpg)

*选择新场景的主节点*

*此代码来自* `nodes/globals/constants.gd`

```
extends Node
class_name Types
enum screens {
none,
level_selection,
play,
}
@export var level_selection_scene : PackedScene
@export var play_scene : PackedScene
@onready var screen_scenes := {
screens.level_selection: level_selection_scene,
screens.play: play_scene,
}
```

我们可以将此脚本附加到新场景文件的主节点上，稍后我们将自动加载该文件。这个主节点是我们使用属性检查器链接已导出的两个场景的地方。

![](img/533934_1_En_4_Fign_HTML.jpg)

*链接到我们不同的* `screen` *场景*

将它们作为导出的属性进行链接，可以方便地替换场景或重命名文件，而不会破坏代码中的硬编码路径。我们可以在另一个全局场景中使用这些常量。这个新场景会记住当前屏幕，并将其与新屏幕进行切换。创建另一个名为 `Screens` 的 `Node` 场景，并为其附加另一个脚本：

*此代码来自* `nodes/globals/screens.gd`

```
extends Node
var root = null
var current_screen : Types.screens
var current_screen_node : GameScreen
var is_changing_screen := false
func _ready() -> void:
root = get_tree().get_root()
current_screen_node = root.get_children().back()
func change_screen(new_screen: Types.screens) -> void:
if is_changing_screen:
return
is_changing_screen = true
var new_screen_node : GameScreen = Constants.screen_scenes[new_screen].instantiate()
load_new_screen(new_screen_node, new_screen)
func load_new_screen(new_screen_node: GameScreen, new_screen: Types.screens) -> void:
current_screen_node.queue_free()
root.add_child(new_screen_node)
current_screen = new_screen
current_screen_node = new_screen_node
is_changing_screen = false
```

我们稍后会调用 `change_screen` 方法。在此之前，我们还需要最后一个全局场景。它需要存储我们打算玩的当前关卡，以便游戏屏幕可以绘制相应的游戏空间。再创建一个 `Node` 场景并附加脚本，命名为 `Variables`：

*此代码来自* `nodes/globals/variables.gd`

```
extends Node
var current_level : GameLevel
```

我们需要通过 *项目* ➤ *项目设置* ➤ *自动加载* 来自动加载这三个场景：

![](img/533934_1_En_4_Figo_HTML.jpg)

*加载我们的* `globals`

为了更清晰地说明这些文件的结构，以下是我的文件资源管理器视图：

![](img/533934_1_En_4_Figp_HTML.jpg)

*文件资源管理器中的全局变量*

现在，我们不再打印到调试控制台，而是可以存储所需的关卡，并切换到游戏屏幕：

*此代码来自* `nodes/screens/level_selection_screen.gd`

```
new_button.connect("pressed", func():
Variables.current_level = level
Screens.change_screen(Types.screens.play)
)
```

## 全局变量及其他注意事项

在继续之前，我想谈谈代码中的全局变量。有些人会告诉你避免使用自动加载的场景，因为它们可能引发问题。但我认为这种做法并没有他们说的那么糟糕。

我们采用的方法非常适合我们的需求，应该继续使用。毕竟，这本书是关于程序化内容生成的，而不是关于使用全局变量的风险。

我唯一想提的另一件事是，我们不能引用在全局中定义的类型来为另一个脚本中的变量添加类型提示。这就是为什么我给 `Constants` 脚本指定了类名 `Types`。

以下代码会导致错误：

```
func change_screen(new_screen: Constants.screens) -> void:
```

……因为 Godot 在编译时无法验证 `Constants.screens` 的类型。我们可以用一个全局名称自动加载一个场景，并使用不同的类名来引用其类型。

这是一个我仅在此情况下发现有用的技巧。将类型与常量分离，以便只自动加载其中一个，可能会更清晰，但我不会这样做。

## 绘制关卡

我们的游戏画面可以利用当前关卡数据来绘制关卡的瓦片和节点。我认为在这个项目中使用另一个 [kenney.nl](https://kenney.nl/) 资源包会很有趣。你可以在这里找到它：[`https://kenney.nl/assets/sokoban`](https://kenney.nl/assets/sokoban)：

![](img/533934_1_En_4_Figq_HTML.jpg)

*Kenney 风格的推箱子精灵图*

下载并解压资源包，将 `Tilesheet/sokoban_tilesheet.png` 复制到项目的 `images` 文件夹中。接下来，创建一个 `TileMap` 和一个 `Node2D`。你甚至可以利用上一章学到的知识来创建 `TileSet` 资源：

![](img/533934_1_En_4_Figr_HTML.png)

*为绘制关卡搭建舞台*

我通常会更改默认节点名称，使其更具描述性或更简洁。在本例中，我选择了以下名称：

* `CenterContainer` → `Center`

* `Control` → `Stage`

* `TileMap` → `Tiles`

* `Node2D` → `Nodes`

如果导入后瓦片显示模糊，请将 `CanvasItem` → `Filter` 设置为 `Nearest`。你还需要像我标注的那样，将瓦片尺寸调整为 `64 × 64` 像素。

至此，我们已经介绍了创建节点和瓦片地图的基础知识。我不想过多重复。如果你遇到困难，可以查看示例项目代码并参考前面的章节。

我们需要识别出我们关心的每种方块类型在图集上的坐标，并将它们存储在 `Constants` 中。同时，我们也应该关卡的 `blocks` 枚举移过来：

*此代码来自* `nodes/globals/constants.gd`

```
enum blocks {
    wall_top_left,
    wall_top,
    wall_top_right,
    wall_right,
    wall_bottom_right,
    wall_bottom,
    wall_bottom_left,
    wall_left,
    empty,
    player,
    crate,
    dot,
    door,
}
const _wall_coordinates := Vector2i(8, 7)
const _door_coordinates := Vector2i(10, 0)
const tile_coordinates := {
    blocks.wall_top_left: _wall_coordinates,
    blocks.wall_top: _wall_coordinates,
    blocks.wall_top_right: _wall_coordinates,
    blocks.wall_right: _wall_coordinates,
    blocks.wall_bottom_right: _wall_coordinates,
    blocks.wall_bottom: _wall_coordinates,
    blocks.wall_bottom_left: _wall_coordinates,
    blocks.wall_left: _wall_coordinates,
    blocks.door: _door_coordinates,
}
```

这意味着我们自定义的 `GameLevel` 资源也必须更改：

*此代码来自* `resources/levels/level.gd`

```
extends Resource
class_name GameLevel
@export var name := "New level"
@export var width := 7
@export var layout : Array[Types.blocks] = [
    Types.blocks.wall_top_left, Types.blocks.wall_top, Types.blocks.wall_top, Types.blocks.wall_top, Types.blocks.wall_top, Types.blocks.wall_top, Types.blocks.wall_top_right,
    Types.blocks.wall_left, Types.blocks.empty, Types.blocks.empty, Types.blocks.empty, Types.blocks.empty, Types.blocks.empty, Types.blocks.wall_right,
    Types.blocks.wall_left, Types.blocks.empty, Types.blocks.empty, Types.blocks.empty, Types.blocks.empty, Types.blocks.empty, Types.blocks.wall_right,
    Types.blocks.wall_left, Types.blocks.empty, Types.blocks.empty, Types.blocks.empty, Types.blocks.empty, Types.blocks.empty, Types.blocks.wall_right,
    Types.blocks.wall_left, Types.blocks.empty, Types.blocks.empty, Types.blocks.empty, Types.blocks.empty, Types.blocks.empty, Types.blocks.wall_right,
    Types.blocks.wall_left, Types.blocks.empty, Types.blocks.empty, Types.blocks.empty, Types.blocks.empty, Types.blocks.empty, Types.blocks.wall_right,
    Types.blocks.wall_bottom_left, Types.blocks.wall_bottom, Types.blocks.wall_bottom, Types.blocks.wall_bottom, Types.blocks.wall_bottom, Types.blocks.wall_bottom, Types.blocks.wall_bottom_right,
]
```

如果你不想维护这个长长的方块类型列表，可以删除示例数组。我喜欢保留这些示例，这样更容易弄清楚如何为资源编写代码。

你可能想知道，既然我对所有方块都使用相同的精灵图，为什么还要定义这么多方块类型。使用单一的墙壁类型会更简单，但那样灵活性较差。我们本可以使用任意数量的、具有不同墙壁侧面和角落的瓦片集；而这个枚举可以涵盖所有这些情况。如果你使用的瓦片集没有这种细节程度，你可以自由地简化代码。

我们可以利用这些新常量和图集位置，在游戏画面上设置瓦片地图的方块：

*此代码来自* `nodes/screens/play_screen.gd`

```
extends GameScreen
@onready var _tiles := $Center/Stage/Tiles as TileMap
func _ready() -> void:
    var i := 0
    var level : GameLevel = Variables.current_level
    var half = floor(level.width / 2)
    var remainder = level.width % 2
    for y in range(-half - remainder, half):
        for x in range(-half - remainder, half):
            if Types.tile_coordinates.has(level.layout[i]):
                _tiles.set_cell(0, Vector2i(x, y), 0, Types.tile_coordinates[level.layout[i]])
            i += 1
```

我们使用的这个循环有点奇怪。瓦片地图的 `0,0` 坐标位于屏幕中心；因此我们希望在它的两侧设置方块。如果我们从 `0,0` 开始，那么每个关卡的左上角就会位于屏幕中心：

![](img/533934_1_En_4_Figs_HTML.jpg)

*在 0,0 点的左侧和上方绘制方块*

### 绘制节点

接下来，我们需要创建各种关卡节点并将其绘制在游戏屏幕上：

1.  玩家 → `CharacterBody2D`

2.  箱子 → `CharacterBody2D`

3.  圆点 → `Area2D`

4.  门 → `Area2D`

分别创建这些节点，并为它们附加各自的脚本，直到你的文件结构如下图所示：

![](img/533934_1_En_4_Figt_HTML.jpg)

截图显示了文件系统窗口，其中列出了筛选文件下的选项，包含资源、图像、节点、全局变量和屏幕等文件夹。

*关卡节点*

我们一直用来绘制墙壁的精灵表包含了所有这些元素的视觉指示。我为这些场景添加了 `CollisionShape2D`，并且（除了门节点外）从精灵表中选取了 `Sprite2D`。如果你之前从未做过，从精灵表中提取精灵可能会有些棘手。以下是我通常遵循的步骤：

1.  创建 `Sprite2D` 节点

2.  设置 *Texture* ➤ *AtlasTexture*

3.  点击 *Edit Region*

4.  将 *Snap Mode* 更改为 *Grid Snap*

5.  将 *Step* 值更改为精灵的大小（本例中为 `64 × 64` 像素）

6.  选择精灵

![](img/533934_1_En_4_Figu_HTML.png)

截图显示了 Godot 窗口，其中列出了 Sprite 2 D 下的选项，并带有一个区域编辑器窗口，其中包含由瓦片和精灵角色组成的纹理，颜色呈渐变效果。

*从* *AtlasTexture* *中选择精灵*

精灵和碰撞形状的左上角应位于 `32 × 32` 像素处，这样它们的左上角就能与每个地板方格的左上角对齐。我为这些场景赋予了自定义类名，以便稍后可以对它们进行类型提示。现在，我们需要将它们添加到 `Constants` 中：

*以下代码来自* *nodes/globals/constants.gd*

```
@export var crate_scene : PackedScene
@export var door_scene : PackedScene
@export var dot_scene : PackedScene
@export var player_scene : PackedScene
@onready var node_scenes := {
    blocks.crate: crate_scene,
    blocks.door: door_scene,
    blocks.dot: dot_scene,
    blocks.player: player_scene,
}
```

在属性检查器中链接这些场景，以便我们可以在游戏屏幕代码中使用它们：

*以下代码来自* `nodes/screens/play_screen.gd`

```
extends GameScreen
@onready var _tiles := $Center/Stage/Tiles as TileMap
@onready var _nodes := $Center/Stage/Nodes as Node2D
func _ready() -> void:
    var i := 0
    var level : GameLevel = Variables.current_level
    var half = floor(level.width / 2)
    var remainder = level.width % 2
    for y in range(-half - remainder, half):
        for x in range(-half - remainder, half):
            if Types.tile_coordinates.has(level.layout[i]):
                _tiles.set_cell(0, Vector2i(x, y), 0, Types.tile_coordinates[level.layout[i]])
            if Constants.node_scenes.has(level.layout[i]):
                var new_node = Constants.node_scenes[level.layout[i]].instantiate()
                _nodes.add_child(new_node)
                new_node.position = Vector2(x * 64, y * 64)
            i += 1
```

这段新代码在获取方块类型的正确数据方面与瓦片地图代码类似。不同之处在于我们创建的是节点，而不是在瓦片地图上绘制。

我们已经有了 `x = -4 → 2` 和 `y = -4 → 2`；因此我们可以将其乘以方块大小来获取每个节点的左上角位置。我们可以将这个像素大小放入 `Constants` 中，但我们已经通过选择的瓦片地图块大小硬编码了 `64 × 64` 的大小。如果我们希望它完全动态，就需要动态构建瓦片地图的源。

我认为这不值得费事。

如果你发现自己重复使用了很多魔法数字，可以考虑将它们设为常量。

现在，你的关卡应该包含你在其布局中指定的任何节点方块：

![](img/533934_1_En_4_Figv_HTML.jpg)

截图显示了 Sokoban 窗口，其中有方形瓦片，包含一个精灵角色、一个立方体和一个菱形结构。

*我某个关卡中的瓦片和节点*

## 移动玩家

是时候增加一些交互性了！我们将添加一些代码来监听玩家输入并移动玩家……前提是他们没有试图走进墙壁：

*以下代码来自* `nodes/player.gd`

```
extends CharacterBody2D
class_name GamePlayer
@onready var level : GameLevel = Variables.current_level
var walls_blocks := [
    Types.blocks.wall_top_left,
    Types.blocks.wall_top,
    Types.blocks.wall_top_right,
    Types.blocks.wall_right,
    Types.blocks.wall_bottom_right,
    Types.blocks.wall_bottom,
    Types.blocks.wall_bottom_left,
    Types.blocks.wall_left,
]
func _unhandled_key_input(event: InputEvent) -> void:
    if event.is_pressed():
        var offset = Vector2(0, 0)
        if event.is_action_pressed("ui_right"):
            offset.x = 64
        if event.is_action_pressed("ui_down"):
            offset.y = 64
        if event.is_action_pressed("ui_left"):
            offset.x = -64
        if event.is_action_pressed("ui_up"):
            offset.y = -64
        var target_block = block_at_position(position + offset)
        if not walls_blocks.has(target_block):
            position = position + offset
func block_at_position(position : Vector2) -> int:
    var i := 0
    var half = floor(level.width / 2)
    var remainder = level.width % 2
    for y in range(-half - remainder, half):
        for x in range(-half - remainder, half):
            if position.x == x * 64 and position.y == y * 64:
                return level.layout[i]
            i += 1
    return -1
```

监听键盘输入的一个好方法是在玩家类中添加一个 `_unhandled_key_input` 方法。在我们重制的推箱子游戏中，按一次左键意味着玩家尝试向左移动 64 像素。

因此，我们根据玩家按下的 `ui_*` 键来改变偏移量（即玩家位置的变化）。我们使用之前绘制时用过的相同奇怪循环形式来判断新位置是否有墙壁。

如果没有墙壁，我们将偏移量加到玩家当前位置上。

现在是重新启动游戏的好时机，看看按下键盘上的方向键是否能移动玩家。即使你能移动，也会注意到一些奇怪的现象。

你可以毫无阻碍地穿过箱子、圆点和门。如果玩家在节点树中出现在箱子和圆点上方，你甚至会从它们下面走过去。

### 避开关闭的门

在所有箱子都放到圆点上之前，玩家不应该能够通过门离开。让我们为此添加一个检查。首先，我们需要记住关卡布局中有多少个箱子，以及有多少个箱子被覆盖：

*以下代码来自* `nodes/globals/variables.gd`

```
var total_crates : int
var covered_crates : int
```

当我们在游戏屏幕上绘制关卡布局时，可以重置并递增这些变量：

*以下代码来自* `nodes/screens/play_screen.gd`

```
Variables.total_crates = 0
Variables.covered_crates = 0
for y in range(-half - remainder, half):
    for x in range(-half - remainder, half):
        if Types.tile_coordinates.has(level.layout[i]):
            # ...snip
        if Constants.node_scenes.has(level.layout[i]):
            # ...snip
        if level.layout[i] == Types.blocks.crate:
            Variables.total_crates += 1
        i += 1
```

利用这些变量（以及一些重构），我们可以防止玩家通过关闭的门离开：

*以下代码来自* `nodes/player.gd`

```
var is_wall : bool = walls_blocks.has(target_block)
var is_closed_door : bool = target_block == Types.blocks.door and
    Variables.covered_crates < Variables.total_crates
if not is_wall and not is_closed_door:
    position = position + offset
```

### 移动箱子

我们需要添加的最后一项移动功能是移动箱子的能力。这是玩家墙壁检测功能的扩展。如果玩家紧挨着一个箱子，并且朝着箱子的方向移动，同时箱子有移动空间……

*以下代码来自* `nodes/player.gd`

```
func _unhandled_key_input(event: InputEvent) -> void:
    if event.is_pressed():
        var offset = Vector2(0, 0)
        if event.is_action_pressed("ui_right"):
            offset.x = 64
        if event.is_action_pressed("ui_down"):
            offset.y = 64
        if event.is_action_pressed("ui_left"):
            offset.x = -64
        if event.is_action_pressed("ui_up"):
            offset.y = -64
        var target_block := block_at_position(position + offset)
        var further_target_block := block_at_position(position + offset + offset)
        var is_wall : bool = walls_blocks.has(target_block)
        var is_closed_door : bool = target_block == Types.blocks.door and
        Variables.covered_crates  GameCrate:
            for child in get_parent().get_children():
                if child is GameCrate and child.position.x == position.x and child.position.y == position.y:
                    return child
            return null
```

我们首先检查玩家想要移动到的空间**以及**该空间之外的空间。这是因为玩家可能试图移动到一个被箱子占据的空间；我们需要知道箱子是否能够移动。

玩家移动代码现在需要考虑：

1.  玩家是否试图推动一个箱子

2.  ……并且箱子有足够的空间被玩家推动

*或者*

1.  玩家没有试图推动箱子

2.  ……或者试图走进一堵墙

3.  ……或者试图穿过一扇关闭的门

重新启动游戏并尝试这个移动代码。效果相当不错。不幸的是，如果玩家和箱子在节点树中位于圆点之上，我们仍然会遇到玩家和箱子消失在圆点后面的问题。

解决这个问题最简单的方法是进入（箱子和玩家的）`Node2D`属性，将`Z Index`值设置为大于圆点的值：

![](img/533934_1_En_4_Figw_HTML.jpg)

截图显示了节点 2D 对话框，其中列出了 Z 索引下的选项，高亮显示了数字 1，并选中了开启按钮。

*Z Index 值越高，表示越靠近屏幕。*

## 通关关卡

剩下的就是通过允许玩家离开来表明玩家已经用箱子覆盖了所有圆点。

首先，我们需要连接到圆点上的信号：

![](img/533934_1_En_4_Figx_HTML.png)

截图显示了“将信号连接到方法”窗口，其中列出了“连接到脚本”下的选项，并高亮显示了圆点选项。

*连接到圆点上的主体事件*

最适合此目的的事件是 `on_body_entered` 和 `on_body_existed`。当 `CharacterBody2D` 或 `StaticBody2D` 与此 `Area2D` 碰撞时，会发出这些信号。代码如下所示：

*以下代码来自* `nodes/dot.gd`

```
extends Area2D
class_name GameDot
func _on_dot_body_entered(body) -> void:
    if body is GameCrate:
        Variables.covered_crates += 1
func _on_dot_body_exited(body) -> void:
    if body is GameCrate:
        Variables.covered_crates -= 1
```

有两个主体可能与每个圆点碰撞——玩家或箱子。因此，我们需要确保仅在碰撞的主体是箱子时才增加已覆盖的箱子计数。

要使这些碰撞生效，我们需要设置碰撞层并将圆点和箱子分配到这些层：

![](img/533934_1_En_4_Figy_HTML.jpg)

截图显示了项目设置，其中列出了“常规”下的选项，包括图层名称，其中选中了 2D 物理选项，并高亮显示了图层 1 和 2。

*定义新的碰撞层*

我们通过属性检查器分配这些层：

![](img/533934_1_En_4_Figz_HTML.jpg)

截图显示了检查器窗口，其中列出了圆点下的选项，高亮显示了碰撞层，并选中了圆点选项。

*将节点分配到碰撞层*

设置以下内容：

1.  在`Crate`中，将*Layer*设置为`crates`。

2.  在`Crate`中，将*Mask*设置为`dots`。

3.  在`Dot`中，将*Layer*设置为`dots`。

4.  在`Dot`中，将*Mask*设置为`crates`。

图层和遮罩可能难以理解。*Layer*是“此碰撞体所在的图层”，而*Mask*是“此碰撞体将与之碰撞的图层”。经过上述更改后，箱子将与圆点碰撞，反之亦然。我们的代码只需要其中一侧即可工作，但我喜欢同时设置两侧，除非有充分的理由不这样做。

要测试这一点，请重新启动游戏并将箱子移动到圆点上方。现在你应该能够穿过门了。我们可以更进一步，连接到 `on_body_entered` 信号：

![](img/533934_1_En_4_Figaa_HTML.png)

截图显示了“将信号连接到方法”窗口，其中列出了“主体进入”下的选项，并选中了门选项，同时高亮显示了接收器方法和节点 2D。

*监听门事件*

现在，我们可以响应玩家穿过敞开的门口：

*以下代码来自* `nodes/door.gd`

```
extends Area2D
class_name GameDoor
func _on_door_body_entered(body) -> void:
    if body is GamePlayer:
        body.queue_free()
        print("你赢了！")
```

如果玩家通过敞开的门离开，我们会从关卡中移除他们的角色并在控制台打印一条消息。这虽然不是最华丽的结局，但它是你在此基础上进行任何更复杂设计的起点。

我注意到的一件事是，使用精确为 `64` × `64` 像素的碰撞形状会导致玩家即使在与门相邻的方块中也会与门碰撞。这意味着即使玩家的代码阻止他们进入门的空间，玩家也会退出舞台。我将所有碰撞形状调整为 `60` × `60` 像素大小，并从 `30` × `30` 像素开始；这样碰撞形状之间总是有四个像素的间隙。

## 总结

这一章内容非常丰富。我们运用了迄今为止学到的所有技能来构建一个真正的游戏。它可能需要一些打磨，但欢迎你进行优化，以便将其作为你自己的游戏发布。

花点时间回顾一下你为这个游戏构建的机制。将精灵和瓦片替换为你自己的美术资源，或者来自 `kenny.nl` 的不同美术资源包。添加一个更华丽的胜利信息，包括粒子效果、覆盖层等等。现在是发挥创造力并为你所取得的成就感到兴奋的时候了。