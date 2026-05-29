# 10. 重建《入侵》

`Invasion` 是我最近基于世界事件启发而构建的一款游戏。这是一款策略游戏，你需要带领幸存者穿越战区。

![](img/533934_1_En_10_Figa_HTML.jpg)

《入侵》游戏截图展示了角色、树木、建筑和路径的动画元素。

*《入侵》（2022）*

尽管它能在手机或平板电脑上运行，但其深度却令人惊讶。这要归功于点击移动导航和扎实的内容生成代码。

在本章中，我们将重建这款游戏，将迄今为止学到的所有知识付诸实践。

## 准备工作

我们已经多次经历这个过程，所以我不会深入讲解任何细节。让我们总结一下应遵循的步骤，然后讨论打磨优化：

1.  我们需要建立一个支持屏幕、全局变量、场景和角色的文件夹结构。

2.  我们的屏幕应继承自一个基础场景，以便添加屏幕切换、过渡效果和移动端支持。

3.  我们应该基于像素艺术来生成关卡，尽管可以省略种子系统。

4.  场景代码应考虑集合节点，正如我们在前一张截图中看到的那样。

我将逐一介绍这些步骤，并附上截图。

### 屏幕

前往 *项目* ➤ *项目设置*，调整*视口*、*覆盖*和*拉伸*设置：

![](img/533934_1_En_10_Figb_HTML.jpg)

项目设置页面截图。已选中“常规”选项卡和“高级设置”选项。右侧是“大小”下的选项，其中视口宽度和高度、窗口宽度覆盖和窗口高度覆盖被高亮显示。

*调整屏幕尺寸*

完成此操作后，我设置了通常基于 `MarginContainer` 的屏幕系统：

![](img/533934_1_En_10_Figc_HTML.jpg)

新屏幕截图。左侧的场景面板中，屏幕、界面和覆盖选项被高亮显示。下方的文件系统面板列出了 screens 文件夹下的项目。右侧的输出屏幕中有一个矩形框被高亮显示。

*游戏屏幕*

我添加了一个新的 `CanvasLayer` → `ColorRect` 节点组合。我们将用它来实现炫酷的屏幕过渡效果，但首先，我们需要添加屏幕切换和菜单按钮。

和之前一样，我们需要定义屏幕列表及其场景文件：

*来自* `nodes/globals/constants.gd`

```
extends Node
class_name Types
@export var game_over_scene : PackedScene
@export var menu_scene : PackedScene
@export var play_scene : PackedScene
@export var summary_scene : PackedScene
enum screens {
game_over,
menu,
play,
summary,
}
@onready var screen_scenes := {
screens.game_over: game_over_scene,
screens.menu: menu_scene,
screens.play: play_scene,
screens.summary: summary_scene,
}
```

我们可以在标准的屏幕切换代码中引用这些内容，这段代码我们已经写过几次了：

*来自* `nodes/globals/screens.gd`

```
extends Node
var root = null
var current_screen := Types.screens.menu
var current_screen_node : GameScreen
var is_changing_screen := false
func _ready() -> void:
root = get_tree().get_root()
current_screen = Types.screens.menu
current_screen_node = root.get_children().back()
func change_screen(new_screen: Types.screens) -> void:
if is_changing_screen:
return
is_changing_screen = true
var new_screen_node : GameScreen = Constants.screen_scenes[new_screen].instantiate()
await load_new_screen(new_screen_node, new_screen)
is_changing_screen = false
func load_new_screen(new_screen_node: GameScreen, new_screen: Types.screens) -> void:
current_screen_node.queue_free()
root.add_child(new_screen_node)
current_screen = new_screen
current_screen_node = new_screen_node
```

我们可以从 `MenuScreen` 按钮连接到这段代码。说到按钮，我想在主菜单中添加一个退出按钮。

不过这次，我想探索一种查找按钮的新方法，这样当我们将游戏导出到不支持退出的平台时，可以隐藏它。

我们引用节点最常用的方式是使用 `@onready var _button := $Path/To/Button` 这种写法。还有另一种方法，它不会硬编码按钮与其父节点之间的关系。如果我们右键单击按钮节点并选择*作为场景唯一名称访问*，就可以使用这种新的 `%` 语法来引用它。

![](img/533934_1_En_10_Figd_HTML.jpg)

菜单屏幕页面截图。左侧的场景面板中，退出按钮选项被选中。右键菜单中，“作为场景唯一名称访问”选项被高亮显示。右侧是代码和输出。

*使用场景唯一名称*

我们的菜单代码如下所示：

*来自* `nodes/screens/menu_screen.gd`

```
extends GameScreen
@onready var _quit_button := %QuitButton as Button
func _ready() -> void:
_quit_button.visible = not OS.has_feature("HTML5")
func _on_play_button_pressed() -> void:
Screens.change_screen(Constants.screens.play)
func _on_quit_button_pressed() -> void:
get_tree().quit()
```

### 过渡效果

我必须将 `Cover` 节点设为不可见，才能看清菜单节点的操作。让我们添加屏幕过渡代码，以便使用炫酷的着色器来隐藏 `Cover`。

我喜欢用信号和钩子来实现过渡效果。钩子是具有特殊名称的方法，我们的代码可以自动调用它们。这个流程一开始可能会让人困惑：

![](img/533934_1_En_10_Fige_HTML.png)

切换屏幕时的信号和操作框图。区块 1 包含全局屏幕的步骤，区块 2 包含菜单屏幕的步骤，区块 3 包含游戏屏幕的步骤，箭头指示了依赖关系。

*切换屏幕时的信号和操作*

这需要向我们要切换的屏幕添加信号，这正是通用父类派上用场的地方：

*来自* `nodes/screens/screen.gd`

```
extends MarginContainer
class_name GameScreen
signal did_prepare_to_hide
signal did_hide_with_transition
signal did_prepare_to_show
signal did_show_with_transition
func prepare_to_hide(next_screen : Types.screens) -> void:
did_prepare_to_hide.emit()
func hide_with_transition(next_screen : Types.screens) -> void:
did_hide_with_transition.emit()
func prepare_to_show(previous_screen : Types.screens) -> void:
did_prepare_to_show.emit()
func show_with_transition(previous_screen : Types.screens) -> void:
did_show_with_transition.emit()
```

我们需要在屏幕切换代码中调用这些方法。我们应该准备好屏幕的显示和隐藏，并且只有在所有过渡效果都完成后才释放旧屏幕。

我们在 `Screen` 节点上定义的方法会立即发射它们相关的信号，因此没有任何动画效果。我们稍后会改变这一点。现在，让我们调用适当的 `Screen` 方法：

*来自* `nodes/globals/screens.gd`

```
func load_new_screen(new_screen_node: GameScreen, new_screen: Types.screens) -> void:
current_screen_node.call_deferred("prepare_to_hide", new_screen)
await current_screen_node.did_prepare_to_hide
current_screen_node.call_deferred("hide_with_transition", new_screen)
await current_screen_node.did_hide_with_transition
current_screen_node.queue_free()
root.add_child(new_screen_node)
new_screen_node.call_deferred("prepare_to_show", current_screen)
await new_screen_node.did_prepare_to_show
new_screen_node.call_deferred("show_with_transition", current_screen)
await new_screen_node.did_show_with_transition
current_screen = new_screen
current_screen_node = new_screen_node
```

我们可以像等待内置类和方法中的信号一样，等待自定义信号。如果我们希望这些操作并行执行，可以重新排列这些调用和等待语句。

不过，我们想要实现的动画效果只有在它们按顺序显示和隐藏时才有意义。

### 添加着色器

让我们用一个炫酷的着色器让 `ColorRect` 节点实现淡入淡出效果。我绝非着色器专家，但我拼凑出了一个能用的简单效果。

选中 `ColorRect` 节点后，我们可以进入 *材质* ➤ *新建 ShaderMaterial* ➤ *新建着色器*。将生成的文件保存到任意位置，然后切换到着色器编辑器标签页（位于窗口底部）。

我们可以使用以下着色器代码：

*此代码来自* `nodes/screens/screen.gdshader`

```
shader_type canvas_item;
uniform float amount : hint_range(0, 1) = 0.0;
uniform float bandSize = 40.0;
void fragment() {
float yFraction = fract(FRAGCOORD.y / bandSize);
float yDistance = abs(yFraction - 0.5);
if (yDistance + UV.y > amount * 2.0) {
discard;
}
}
```

简而言之，这个着色器的作用是：当 `amount` 值达到 `1.0` 时，屏幕的更多区域将被黑色条纹覆盖：

![](img/533934_1_En_10_Figf_HTML.png)

*在属性检查器中调整着色器参数*

我们可以在屏幕切换过程中对这个 `amount` 属性进行插值。当隐藏屏幕时，应将 `amount` 增加到 `1.0`；当显示屏幕时，则执行相反操作。

*此代码来自* `nodes/screens/screen.gd`

```
@onready var _cover := %Cover as ColorRect
var duration := 1.0
func prepare_to_hide(next_screen : Types.screens) -> void:
_cover.material.set_shader_parameter("amount", 0.1)
did_prepare_to_hide.emit()
func hide_with_transition(next_screen : Types.screens) -> void:
var tween = get_tree().create_tween()
tween.tween_method(func(value): _cover.material.set_shader_parameter("amount", value), 0.0, 1.0, duration)
await tween.finished
did_hide_with_transition.emit()
func prepare_to_show(previous_screen : Types.screens) -> void:
did_prepare_to_show.emit()
func show_with_transition(previous_screen : Types.screens) -> void:
var tween = get_tree().create_tween()
tween.tween_method(func(value): _cover.material.set_shader_parameter("amount", value), 1.0, 0.0, duration)
await tween.finished
did_show_with_transition.emit()
```

这是 Lambda 语法与程序化补间动画的有趣结合。我们通过将 `Cover` 的 `amount` 参数设置为 `0.0` 来准备显示它，然后在隐藏屏幕时将该值补间到 `1.0`。

## 规划房间生成

每个入侵关卡都有一些相连的房间。我们可以大量复用为弹跳汽车项目创建的代码。

![](img/533934_1_En_10_Figg_HTML.jpg)

*房间布局*

我们可以使用这样的布局图像，其中每个房间为 `11 × 11` 像素：

- 紫色像素代表路径。

- 红色像素代表房屋。

- 绿色像素代表树木。

- 灰色像素代表墓碑。

根据这些布局生成地图的流程如下：

1. 将像素数据转换为单元格数据。

2. 将像素簇合并为单个单元格。

3. 为每个单元格创建节点实例。

额外的复杂性在于，我们需要生成玩家可以穿行的相邻“房间”。玩家应在一个房间中生成。这个起始房间还应包含用于引导幸存者的“安全屋”。

另一个房间应包含安全屋，作为玩家完成关卡的方式。

我们可以这样可视化房间：

![](img/533934_1_En_10_Figh_HTML.jpg)

*相连的房间*

让我们先创建一个单独的房间，以便先搞定像素到节点的代码。以下是我在 `Room` 场景中使用的节点：

为了让房间正常运行，我们需要进行相当多的设置。我将向你展示一张复杂的截图，然后分节解析每个部分：

![](img/533934_1_En_10_Figi_HTML.jpg)

*房间场景*

你可以将此场景保存到 `nodes` 文件夹，并为其附加一个空脚本。我显示了网格，并将吸附位置设置为 `12 × 12` 像素。参考线位于每个轴上的 `66` 像素处。出口区域的碰撞体宽度为 11 个网格单元，其中心位于 `66` 像素处。

![](img/533934_1_En_10_Figj_HTML.jpg)

*吸附到网格*

### 瓦片地图

我基于 [kenney.nl 资源包](https://kenney.nl/assets/micro-roguelike) 构建了此瓦片集，并从中提取和修改了各种瓦片：

![](img/533934_1_En_10_Figk_HTML.jpg)

*房间精灵*

每个修改后的精灵都是 `12 × 12` 像素；因此我为此尺寸设置了瓦片集精灵，并创建了带有道路地形的 `TileSet`。我原本计划在像素布局中使用更多这些瓦片，但发现在最终游戏中它们显得过于杂乱。

欢迎你在自己的项目中使用它们，前提是你能设置新的像素颜色并调整生成代码以匹配。

`12 × 12` 像素的瓦片，在 `11 × 11` 单位的布局中，意味着每个房间的大小为 `132 × 132` 像素。这小于我们 `180 × 180` 的屏幕尺寸，但我们会将房间居中，并且 *宽高比* 设置会将其放大以填充屏幕中心。

### 出口

当玩家移动到屏幕边缘时，如果存在相邻房间，我们需要将玩家过渡到该房间。我设置了四个 `Area2D` 节点，并带有 `CollisionShape2D` 子节点，以便检测这种过渡。

这些节点可以放置在关卡边缘，这样走到边缘就会开始过渡。不过，我们仍需编写那部分代码。

### 庇护所

当关卡开始时，玩家应在一个包含庇护所的房间中生成。这是玩家需要将幸存者带来以进行救援的地方。

我们还需要在玩家退出的房间中设置一个可见的庇护所。它们可以看起来不同，但我决定在我的游戏构建中让它们看起来一样。

在截图中它们是蓝色的 `ColorRect` 节点，但如果你愿意，也可以将它们设为自定义节点。保持简单，以便专注于本章的重要部分。

### 箭头

如果存在相邻房间，我们希望向玩家指示他们可以朝相邻房间的方向移动。房间并非每侧都有相邻房间，因此思路是：如果该侧没有相邻房间，则隐藏箭头。

这些重叠的节点可能看起来很奇怪，但我们会默认隐藏它们，并在该位置没有其他东西时显示它们。

### 生成点

我们需要显示玩家在关卡开始时以及从一个房间移动到另一个房间时可以在哪里生成。这可以在脚本中硬编码，但我更喜欢视觉指示器。

这就是为什么我创建了一个 `Spawns Node2D` 来容纳四个 `Marker2D` 节点。我们的脚本可以使用这些视觉指示器的位置来确定玩家应该进入房间的位置，或者他们应该生成的位置。

最好这些位置不要与像素艺术布局图像中的任何装饰物相交。否则，玩家可能会卡在生成位置。请规划好你的布局图像，为这些标记留出开放空间。

### 剩余节点

所有剩余节点都是占位符，用于后续添加装饰物、士兵和幸存者。我们可以将它们全部添加到同一个父节点下，但这会使运行时调试变得稍显困难。

### 生成单个房间

既然我们已经处理好了每个房间的结构，接下来需要编写代码来处理在每个房间中绘制瓦片和装饰物。这段代码应能接收一个随机房间布局，并确定哪些像素是节点，哪些是瓦片。

像素艺术图像中的布局已经进行了水平翻转。我不想再垂直翻转它们，因为那会使建筑结构变得复杂。

首先，我们需要设置一些常量：

*以下代码来自* `nodes/globals/constants.gd`

```
@export var tree_scene : PackedScene
@export var grave_scene : PackedScene
@export var house_scene : PackedScene
@export var grass_scene : PackedScene
enum drawables {
tree,
grave,
house,
grass,
path,
}
@onready var drawable_scenes := {
drawables.tree: tree_scene,
drawables.grave: grave_scene,
drawables.house: house_scene,
drawables.grass: grass_scene,
}
var drawable_colors := {
drawables.tree: "22c55e",
drawables.grave: "71717a",
drawables.house: "ef4444",
drawables.grass: "fbbf24",
drawables.path: "a855f7",
}
var drawable_tiles := [
drawables.path,
]
var drawable_groups := [
drawables.house,
]
var number_of_layouts := 8
var layout_width := 11
var sprite_width := 12
```

这与第 7 章的内容非常相似，但我们现在还加入了节点。我们需要为每个导出项创建一个场景。

所有可绘制对象都继承自这个节点和代码：

*以下代码来自* `nodes/drawables/drawable.gd`

```
extends Node2D
class_name GameDrawable
var drawable_size : Vector2i
func set_drawable_size(size : Vector2i) -> void:
drawable_size = size
```

通常，我们会使用属性语法来定义这类设置器。但更简单的方法是使用一个方法，我们可以在需要它的子类中重写该方法。

树、坟墓和草地场景都类似且简单。让我展示其中一个的样子，你可以按照这个模式创建其他场景。

![](img/533934_1_En_10_Figl_HTML.jpg)

树可绘制对象的页面截图。左侧的场景面板有 3 个选项，精灵 1 到 3 被选中并高亮显示。下方的文件系统面板列出了可绘制文件夹下的已保存项目。右侧是代码行。

*显示随机树精灵*

我们在第 2 章中采用了类似的方法。这大致使得第一种树设计出现的概率为 1/10，第二种为 4/10，第三种为 7/10。

坟墓和草地遵循相同的方法，只是使用了不同的精灵和百分比。我对它们使用了较低的概率，这样房间就不会显得过于杂乱。

以下是更易读格式的代码：

*以下代码来自* `nodes/drawables/tree_drawable.gd`

```
extends GameDrawable
func _ready() -> void:
var chance := randf()
var sprites := get_children()
for sprite in sprites:
sprite.visible = false
if chance >= 0.90:
sprites[2].visible = true
elif chance >= 0.60:
sprites[1].visible = true
elif chance >= 0.30:
sprites[0].visible = true
```

房屋稍微复杂一些，但它们遵循我们在前一章中学到的方法：

![](img/533934_1_En_10_Figm_HTML.jpg)

房屋可绘制对象的页面截图。左侧的场景面板列出了各种瓦片选项，并已高亮显示。右侧有一个输出动画房屋，也已高亮显示。

*显示可变大小的房屋*

我继续为布局支持的每种尺寸创建了一个 `TileMap` 节点。总共有九个，其中大部分需要通过脚本隐藏。我们只应显示在生成阶段根据给定尺寸所需的那一个。以下是实现方法：

*以下代码来自* `nodes/drawables/house_drawable.gd`

```
extends GameDrawable
func set_drawable_size(size : Vector2i) -> void:
super.set_drawable_size(size)
for group in get_children():
for variation in group.get_children():
variation.visible = false
var intended_name := str(drawable_size.x) + "x" + str(drawable_size.y)
var intended_node := get_node(intended_name)
var index = randi() % intended_node.get_child_count()
(intended_node.get_child(index) as TileMap).visible = true
```

我们可以使用 `super` 关键字在父类上调用 `set_drawable_size` 方法。接下来，我们可以在 `PlayScreen` 中规划一个 `Room` 实例：

![](img/533934_1_En_10_Fign_HTML.png)

游戏屏幕页面的截图。左侧的场景面板有中心、舞台和房间选项，已高亮显示。中间的屏幕有房间的输出动画。右侧的检查器面板在变换部分下有一个位置选项，已高亮显示。

*向 PlayScreen 添加测试 Room 实例*

请注意，我将 `Room` 放在了 `-66` × `-66` 像素的位置。这是宽度和高度的一半，因此它位于屏幕中心。

如果我们启动游戏，应该能看到圣所和箭头。现在让我们编写绘制装饰物和瓦片的代码。

我们需要三个方法：

- 从像素艺术布局文件生成随机房间布局

- 绘制 `TileMap` 道路瓦片

- 为其他所有内容绘制可绘制对象

布局方法与我们之前创建的方法非常相似：

*以下代码来自* `nodes/globals/generation.gd`

```
extends Node
@export var layout_texture : Texture2D
func _ready() -> void:
    randomize()
func get_room_layout() -> Array:
    var image := layout_texture.get_image()
    var offset : int = (randi() % Constants.number_of_layouts) * Constants.layout_width
    var room := []
    for y in range(Constants.layout_width):
        var row := []
        for x in range(Constants.layout_width):
            var drawable_type : Types.drawables
            var pixel_color = image.get_pixel(x + offset, y).to_html(false)
            for type in Constants.drawable_colors.keys():
                if pixel_color == Constants.drawable_colors[type]:
                    drawable_type = type
            row.push_back(drawable_type)
        room.push_back(row)
    return room
```

这会给我们一个瓦片和节点类型的二维数组。我们可以将其传递给需要创建的其他方法。首先是 `TileMap` 绘制方法：

*以下代码来自* `nodes/globals/generation.gd`

```
func add_room_tiles(tilemap : TileMap, layout : Array) -> void:
    var tiles : Array[Vector2i] = []
    for y in range(Constants.layout_width):
        for x in range(Constants.layout_width):
            if not layout[y][x] in Constants.drawable_tiles:
                continue
            tiles.push_back(Vector2i(x, y))
    tilemap.set_cells_terrain_connect(0, tiles, 0, 0, false)
```

这类似于我们为 Bouncy Cars 创建的方法。我们可以将其与一个创建并放置可绘制节点的方法配对使用：

*以下代码来自* `nodes/globals/generation.gd`

```
func add_room_doodads(node : Node2D, layout : Array) -> void:
    var ignored : Array[Vector2i] = []
    for y in range(Constants.layout_width):
        for x in range(Constants.layout_width):
            var current : Types.drawables = layout[y][x]
            if ignored.has(Vector2i(x, y)):
                continue
            if not Constants.drawable_scenes.keys().has(current):
                continue
            var drawable_size : Vector2i
            if current in Constants.drawable_groups:
                var w := 0
                var h := 0
                for i in range(5):
                    if layout[y + i][x] != current:
                        break
                    for j in range(5):
                        if layout[y + i][x + j] != current:
                            break
                    ignored.append(Vector2i(x + j, y + i))
                    if i == 0:
                        w += 1
                    h += 1
                drawable_size = Vector2i(w, h)
            var drawable = Constants.drawable_scenes[current].instantiate() as GameDrawable
            node.add_child(drawable)
            drawable.set_drawable_size(drawable_size)
            drawable.position = Vector2(
                x * Constants.sprite_width,
                y * Constants.sprite_width,
            )
```

这就是我在前一章末尾暗示的代码：

- 我们遍历行和列（`y` → `x`），忽略所有 `TileMap` 类型以及我们已经作为集群一部分处理过的像素。

### 排版后的内容

我们对`drawable_groups`数组中的每种类型进行更多处理：

- 我们从`0` → `4`循环，检查右侧是否有匹配的单元格类型。

- 我们从`0` → `4`循环，检查下方是否有匹配的单元格类型。

- 我们将这些合并为一个新的`drawable_size`变量，并将单个单元格添加到忽略列表中。

- 遍历完所有单元格后，我们创建新节点，并为每个节点分配`drawable_size`。

有了这些方法，我们可以调整`Room`脚本，使其能够自我生成：

*此代码来自* `nodes/room.gd`

```
extends Node2D
class_name GameRoom
@onready var _tiles := %Tiles as TileMap
@onready var _doodads := %Doodads as Node2D
func _ready() -> void:
    var layout : Array = Generation.get_room_layout()
    Generation.add_room_tiles(_tiles, layout)
    Generation.add_room_doodads(_doodads, layout)
```

现在，房间负责添加自己的瓦片和节点。结果非常漂亮：

![](img/533934_1_En_10_Figo_HTML.jpg)

一张入侵游戏的截图展示了不同的动画元素和房间。屏幕的每条边缘上有 4 个带有向外箭头的高亮框。

*自我绘制的房间*

你可以随意添加任意数量的其他装饰。我喜欢我们房屋的一点是，我们可以创建任意数量的变体。这些可以包括带有二楼和院子的房屋。瓦片集有一些漂亮的装饰来实现这一点。

## 生成多个房间

现在我们可以创建单个房间，是时候创建几个房间并将它们连接起来了。这应包括以下细节：

- 起始房间必须有一个救援圣所。

- 应该有有限数量的房间，从起始房间分支出去。

- 最后一个房间应该有一个出口圣所。

- 箭头只应在存在相邻房间的边缘上可见。

让我们分阶段构建这个函数，从生成第一个房间的代码开始：

*此代码来自* `nodes/globals/generation.gd`

```
func make_rooms(parent) -> void:
    Variables.room_positions_available = []
    Variables.room_positions_taken = []
    Variables.rooms = []
    var first_room = Constants.room_scene.instantiate() as GameRoom
    parent.add_child(first_room)
    first_room.room_position = Vector2i(0, 0)
    first_room.room_type = Constants.rooms.first
    first_room.position = Vector2(-66, -66)
    var rooms_left = Constants.number_of_rooms - 1
```

这段代码首先重置一个新全局变量`Variables`中的变量。该全局变量的脚本如下所示：

*此代码来自* `nodes/globals/variables.gd`

```
extends Node
var room_positions_available : Array[Vector2i]= []
var room_positions_taken : Array[Vector2i] = []
var rooms : Array[GameRoom] = []
```

这些数组被类型化，只允许定义类型的值。`make_rooms`方法继续创建房间场景的新实例。`Constants`脚本也获得了一些新属性：

*此代码来自* `nodes/globals/constants.gd`

```
@export var room_scene : PackedScene
var number_of_rooms := 8
enum rooms {
    first,
    other,
    last,
}
enum room_neighbors {
    top,
    right,
    bottom,
    left,
}
```

不要忘记通过属性检查器引用房间场景，否则在运行此代码时会收到一个讨厌的错误消息，类似于`Nonexistent function 'instantiate' in base 'Nil'`。

一旦我们创建并定位了第一个房间，我们就可以获取所有潜在的邻居。这需要在`Room`脚本中添加几个方法：

*此代码来自* `nodes/room.gd`

```
var room_type : Types.rooms
var room_position : Vector2i
var sanctuary_side : Types.room_neighbors
func get_neighbor_positions() -> Dictionary:
    return {
        Types.room_neighbors.top: Vector2i(room_position.x, room_position.y - 1),
        Types.room_neighbors.right: Vector2i(room_position.x + 1, room_position.y),
        Types.room_neighbors.bottom: Vector2i(room_position.x, room_position.y + 1),
        Types.room_neighbors.left: Vector2i(room_position.x - 1, room_position.y),
    }
func get_neighbor_position(neighbor : Types.room_neighbors) -> Vector2i:
    return get_neighbor_positions()[neighbor]
func has_neighbor(neighbor : Types.room_neighbors) -> bool:
    var neighbor_position = get_neighbor_position(neighbor)
    return Variables.room_positions_taken.has(neighbor_position)
func get_neighbor(neighbor : Types.room_neighbors) -> GameRoom:
    var neighbor_position = get_neighbor_position(neighbor)
    for next_room in Variables.rooms:
        if next_room.room_position == neighbor_position:
            return next_room
    return null
func free_side() -> int:
    for neighbor in Types.room_neighbors.values():
        if not has_neighbor(neighbor):
            return neighbor
    return -1
```

这些都是我们可以用来判断当前房间周围是否有房间或可能存在房间的辅助方法。我们需要这些方法有两个原因：

- 当我们生成房间网格并需要找出可用位置时
- 当我们显示或隐藏箭头和圣所时

第一部分如下所示：

*此代码来自* `nodes/globals/generation.gd`

```
func make_rooms(parent) -> void:
    # ...snip
    var rooms_left = Constants.number_of_rooms - 1
    Variables.room_positions_available += first_room.get_neighbor_positions().values()
    Variables.room_positions_taken.append(first_room.room_position)
    Variables.rooms.append(first_room)
    Variables.room_positions_available.erase(
        Variables.room_positions_available[randi() % Variables.room_positions_available.size()]
    )
```

我们找到所有相邻位置，并将它们添加到列表中，后续将从中生成下一个房间。在此之前，我们会移除其中一个潜在的相邻位置。我们希望在第一个房间中设置一个庇护所，它将位于“空闲侧”。

现在，我们需要构建其余的房间。每个房间的创建过程类似，不过它们会被放置在屏幕外。

*此代码来自* `nodes/globals/generation.gd`

```
func make_rooms(parent) -> void:
    # ...snip
    Variables.room_positions_available.erase(
        Variables.room_positions_available[randi() % Variables.room_positions_available.size()]
    )
    while rooms_left > 0:
        var next_room_position = Variables.room_positions_available[randi() % Variables.room_positions_available.size()]
        Variables.room_positions_available.erase(next_room_position)
        var next_room_type : Types.rooms
        if rooms_left == 1:
            next_room_type = Types.rooms.last
        else:
            next_room_type = Types.rooms.other
        var next_room = Constants.room_scene.instantiate() as GameRoom
        parent.add_child(next_room)
        next_room.room_position = next_room_position
        next_room.room_type = next_room_type
        next_room.position = Vector2(-999, -999)
```

你能猜到为什么我们需要存储可用的房间位置和已创建的房间吗？在`Room`辅助方法中需要用到这些，否则我们也可以使用局部变量。我们还将大多数房间的类型设置为`other`，最后一个房间设置为`last`。

最后一段代码需要设置第一个和最后一个房间的庇护所侧，并获取任何新的潜在房间位置：

*此代码来自* `nodes/globals/generation.gd`

```
func make_rooms(parent) -> void:
    # ...snip
    next_room.position = Vector2(-999, -999)
    if next_room_type == Types.rooms.last:
        var free_side = next_room.free_side()
        next_room.sanctuary_side = free_side
    Variables.room_positions_taken.append(next_room_position)
    Variables.rooms.append(next_room)
    for neighbor_position in next_room.get_neighbor_positions().values():
        if not Variables.room_positions_taken.has(neighbor_position) and not Variables.room_positions_available.has(neighbor_position):
            Variables.room_positions_available.append(neighbor_position)
    rooms_left -= 1
    var free_side = first_room.free_side()
    first_room.sanctuary_side = free_side
```

请务必查看示例项目代码以获取完整列表，因为此处篇幅有限无法全部包含。现在，我们可以移除手动放置在`PlayScreen`中的`Room`实例，并调用`make_rooms`方法来动态放置房间：

*此代码来自* `nodes/screens/play_screen.gd`

```
extends GameScreen
@onready var _stage := %Stage as Control
func _ready() -> void:
    Generation.make_rooms(_stage)
```

在玩家能在房间中行走之前，唯一能看到这段代码运行效果的方法是打开远程调试器。如果你运行游戏，然后查看节点树上方，你会看到*Remote*和*Local*按钮。

在设计时，你应该查看*Local*视图。如果游戏正在运行，并且你想查看节点及其值，则可以点击*Remote*进行检查。

![](img/533934_1_En_10_Figp_HTML.jpg)

游戏屏幕截图。左侧的场景面板选中了远程选项卡，并高亮显示了`stage`下的选项。右侧显示了几行代码和一个输出动画。

*在远程视图中检查房间*

### 隐藏无效箭头和庇护所

在添加玩家移动之前，让我们通过隐藏无效的庇护所和箭头来清理房间的外观。为此，我们定义一个`Room`的新方法：

*此代码来自* `nodes/room.gd`

```
@onready var _sanctuaries := %Sanctuaries as Node2D
@onready var _arrows := %Arrows as Node2D
func hide_invalid_stuff() -> void:
for node in _sanctuaries.get_children():
node.visible = false
for node in _arrows.get_children():
node.visible = false
for side in ["top", "right", "bottom", "left"]:
var name = side.capitalize()
if has_neighbor(Types.room_neighbors[side]):
_arrows.get_node(name).visible = true
if [Types.rooms.first, Types.rooms.last].has(room_type):
if sanctuary_side == Types.room_neighbors[side]:
_sanctuaries.get_node(name).visible = true
```

有趣的是，我们可以在枚举上使用方括号语法，从而能够使用动态字符串。我们需要在生成代码中调用此方法：

*此代码来自* `nodes/globals/generation.gd`

```
var free_side = first_room.free_side()
first_room.sanctuary_side = free_side
for room in Variables.rooms:
room.hide_invalid_stuff()
```

## 在房间中移动

接下来我们要添加点击移动的导航功能。这意味着需要实践我们在第 8 章学到的一些知识。

基于之前所学，我们先创建一个玩家角色：

![](img/533934_1_En_10_Figq_HTML.jpg)

玩家页面截图。左侧场景面板中，玩家节点下高亮显示 3 个选项。下方文件系统面板中，screens 文件夹下高亮显示 2 个项目。右侧为玩家的输出动画。

*设置玩家角色*

这个`Player`节点由以下部分组成：

- 它是一个`CharacterBody2D`节点。

- 它有一个用于视觉呈现的`Sprite2D`节点。

- 它有一个用于碰撞检测的`CollisionShape2D`节点。

- 它有一个用于路径计算的`NavigationAgent2D`节点。

其代码与我们之前编写的有所不同。我们使用`NavigationAgent2D`节点来计算路径，并以不同的方式使用该路径。虽然功能依然正常，但现在我们对路径信息的处理有了更多控制权。

以下是更易读的代码格式：

*此代码来自* `nodes/player.gd`

```
extends CharacterBody2D
class_name GamePlayer
@onready var _agent := %Agent as NavigationAgent2D
var speed := 1000
func _ready() -> void:
_agent.velocity_computed.connect(
func(safe_velocity : Vector2) -> void:
velocity = safe_velocity
move_and_slide()
)
_agent.set_target_location(global_position)
func _unhandled_input(event: InputEvent) -> void:
if event is InputEventMouseButton:
if event.is_pressed():
_agent.set_target_location(event.position)
_agent.get_next_location()
func _physics_process(delta: float) -> void:
if not _agent.is_navigation_finished():
var target := _agent.get_next_location()
velocity = global_position.direction_to(target) * speed
_agent.set_velocity(velocity)
```

请逐一检查每个场景，确保所有带有绿色图标的节点都将*鼠标过滤*设置为*忽略*。这样`_unhandled_input`方法才能在`GamePlayer`类中被调用，而不会被其他控件拦截。

另一个重要注意事项是：我们必须至少调用一次`get_next_location`方法，以便`NavigationAgent2D`节点能够判断导航是否完成。我们会在`_physics_process`方法中持续调用它，这样当碰撞体移动时路径也能更新。

记得勾选*启用回避*复选框，以便发射`velocity_computed`信号。

我们还需要修改`Room`场景，使其包含导航数据，并将玩家注入到第一个房间中：

![](img/533934_1_En_10_Figr_HTML.jpg)

房间页面截图。左侧场景面板中，导航选项被高亮显示。右侧为房间的输出动画。

*为 Room 添加导航网格数据*

这是一个`NavigationRegion2D`节点，其中绘制了一个自定义的矩形导航数据区域。第 8 章对此有更详细的说明，但核心要点是：该区域用于计算`NavigationAgent2D`节点可以导航的位置。

我们可以通过`PlayScreen`场景注入`GamePlayer`节点：

*此代码来自* `nodes/screens/play_screen.gd`

```
func _ready() -> void:
Generation.make_rooms(_stage)
Variables.player = Constants.player_scene.instantiate()
Variables.rooms[0].add_child(Variables.player)
```

这依赖于一个导出的`player_scene`引用，所以别忘了也要设置好。这段代码将玩家添加到第一个房间。玩家还会被存储在`Variables`全局变量中，以便我们在房间内获取它。

启动游戏并点击周围区域。你应该会看到台阶图层跟随鼠标移动。

### 切换到相邻房间

现在该添加在房间之间移动的功能了。在本章开头，我们添加了`Area2D`节点作为房间之间的门道。现在我们要让它们发挥作用。

当玩家的身体与出口碰撞时，我们希望开始切换到另一个房间。问题在于，不能简单地将玩家以相同位置添加到新房间，否则也会触发该房间的过渡。

我们需要禁用所有碰撞体，以便只触发一次过渡。让我们将碰撞体添加到组中，这样无需大量遍历代码即可禁用它们：

![](img/533934_1_En_10_Figs_HTML.png)

房间页面截图。左侧场景面板中，碰撞体选项被高亮显示。中间面板显示房间的输出动画，顶部区域被高亮显示。右侧节点面板中，组选项卡被选中，其下的出口碰撞体选项被高亮显示。

*将节点添加到组中以进行批量操作*

接下来，我们构建一个函数，将玩家从当前房间移动到新房间：

*此代码来自* `nodes/room.gd`

```
func add_player(side : Types.room_neighbors) -> void:
    call_deferred("disable_colliders")
    await get_tree().create_timer(0.1).timeout
    var old_room = Variables.player.get_parent()
    if old_room:
        old_room.remove_child(Variables.player)
        old_room.position = Vector2(-999, -999)
    position = Vector2(-66, -66)
    add_child(Variables.player)
    Variables.player.reposition(get_spawn_position(side))
    await get_tree().create_timer(0.1).timeout
    call_deferred("enable_colliders")

func disable_colliders() -> void:
    get_tree().call_group("exit_colliders", "set_disabled", true)

func enable_colliders() -> void:
    get_tree().call_group("exit_colliders", "set_disabled", false)

func _on_top_body_entered(body : PhysicsBody2D) -> void:
    if not body is GamePlayer:
        return
    var from_side = Types.room_neighbors.top
    if has_neighbor(from_side):
        get_neighbor(from_side).add_player(Types.room_neighbors.bottom)

func _on_right_body_entered(body : PhysicsBody2D) -> void:
    if not body is GamePlayer:
        return
    var from_side = Types.room_neighbors.right
    if has_neighbor(from_side):
        get_neighbor(from_side).add_player(Types.room_neighbors.left)

func _on_bottom_body_entered(body : PhysicsBody2D) -> void:
    if not body is GamePlayer:
        return
    var from_side = Types.room_neighbors.bottom
    if has_neighbor(from_side):
        get_neighbor(from_side).add_player(Types.room_neighbors.top)

func _on_left_body_entered(body : PhysicsBody2D) -> void:
    if not body is GamePlayer:
        return
    var from_side = Types.room_neighbors.left
    if has_neighbor(from_side):
        get_neighbor(from_side).add_player(Types.room_neighbors.right)
```

这个函数的作用是将玩家从当前房间移动到下一个房间。我们可以使用`call_group`方法对`exit_colliders`组中的每个节点执行一个方法。它是异步运行的，这意味着我们需要等待一小段时间，直到所有碰撞体都被禁用。

Godot 3 有一个`SceneTree.idle_frame`信号，但在 Godot 4 中我找不到合适的替代品。这段代码是我能想到的执行场景过渡的最简单方法。

唯一的缺点是等待计时器通常不被认为是一种好的做法，因为它会使代码面临潜在的竞态条件。我对此并不太担心，因为我知道最多只需要禁用八个碰撞体。这是一个快速的过程。

我们可以将超时时间设置得更小，这个解决方案仍然有效。

如果玩家已经在某个房间中，我们就将其从该房间移除，并将该房间移出屏幕。接着，我们将玩家添加到下一个房间，并将其定位在屏幕中央。我们需要将每个`Area2D`的`body_entered`信号连接到我们在此定义的监听方法。

我们还需要定义`reposition`和`get_spawn_position`方法，那么先从后者开始：

*此代码来自* `nodes/room.gd`

```gdscript
@onready var _spawns := %Spawns as Node2D

func get_spawn_position(neighbor : Types.room_neighbors) -> Vector2:
    var spawn_name := Types.room_neighbors.keys()[neighbor].capitalize() as String
    var spawn_node := _spawns.get_node(spawn_name) as Marker2D
    return spawn_node.position
```

此方法是查找指定 `Spawns` → `Marker2D` 节点并返回其位置的快捷方式。`reposition` 方法如下所示：

*此代码来自* `nodes/player.gd`

```gdscript
func reposition(new_position : Vector2) -> void:
    position = new_position
    _agent.set_target_location(global_position)
    _agent.get_next_location()
```

我们可以暴露 `_agent` 变量，以便其他类能够手动设置这些属性。但由于 `NavigationAgent2D` 的目标与 `GamePlayer` 的位置相关联，因此这个辅助方法的存在是合理的。

既然我们有了 `add_player` 方法，就可以在将玩家添加到第一个房间时使用它：

*此代码来自* `nodes/screens/play_screen.gd`

```gdscript
func _ready() -> void:
    Generation.make_rooms(_stage)
    Variables.player = Constants.player_scene.instantiate()
    Variables.rooms[0].add_player(Types.room_neighbors.top)
```

现在，玩家将生成在与 `Top Marker2D` 节点相同的位置。当他们移动到当前房间上方的房间时，他们将被定位在 `Bottom Marker2D` 节点处。

## 生成幸存者

一个关于营救幸存者的游戏需要有待营救的幸存者。让我们创建一个小的幸存者节点，然后将其生成到某些房间中。这与玩家角色的操作类似：

![](img/533934_1_En_10_Figt_HTML.png)

幸存者页面的截图。左侧的场景面板中高亮显示了采集和碰撞器选项。中间面板显示了幸存者的输出动画。右侧的检查器面板中选择了形状选项。

### 设置幸存者节点

我们需要另一个 `Area2D` 节点作为采集半径。当玩家进入此半径时，幸存者将附着到玩家身上。他们会一直跟随玩家，直到抵达避难所。

`Room` 节点可以负责生成这些幸存者。最佳的生成位置是在草地节点之上，因为这些位置始终是可通行的。或者，你也可以为幸存者应生成的位置创建一个新的像素颜色。

我们还可以将 `Player` 脚本中的大部分代码作为 `Survivor` 脚本的起点：

*此代码来自* `nodes/survivor.gd`

```gdscript
extends CharacterBody2D
class_name GameSurvivor
@onready var _agent := %Agent as NavigationAgent2D
var speed := 1000
func _ready() -> void:
    _agent.velocity_computed.connect(
        func(safe_velocity : Vector2) -> void:
            velocity = safe_velocity
            move_and_slide()
    )
    _agent.set_target_location(global_position)
func _physics_process(delta: float) -> void:
    if not _agent.is_navigation_finished():
        var target := _agent.get_next_location()
        velocity = global_position.direction_to(target) * speed
        _agent.set_velocity(velocity)
func reposition(new_position : Vector2) -> void:
    position = new_position
    _agent.set_target_location(global_position)
    _agent.get_next_location()
```

为了允许幸存者生成在草地可绘制对象上，我们需要让布局对其他方法可用：

*此代码来自* `nodes/room.gd`

```gdscript
var layout : Array
func _ready() -> void:
    layout = Generation.get_room_layout()
    Generation.add_room_tiles(_tiles, layout)
    Generation.add_room_doodads(_doodads, layout)
    spawn_survivors()
```

接下来我们要实现的 `spawn_survivors` 方法需要随机选择一个草地瓦片来生成幸存者：

*此代码来自* `nodes/room.gd`

```gdscript
@onready var _survivors := %Survivors as Node2D
func spawn_survivors() -> void:
    var used_coordinates : Array[Vector2i] = []
    for i in randi_range(Constants.minimum_survivors_in_room, Constants.maximum_survivors_in_room):
        var survivor := Constants.survivor_scene.instantiate() as GameSurvivor
        _survivors.add_child(survivor)
        var coordinates = Vector2i(randi() % Constants.layout_width, randi() % Constants.layout_width)
        var drawable_type = layout[coordinates.y][coordinates.x]
        while drawable_type != Types.drawables.grass or used_coordinates.has(coordinates):
            coordinates = Vector2i(randi() % Constants.layout_width, randi() % Constants.layout_width)
            drawable_type = layout[coordinates.y][coordinates.x]
        used_coordinates.push_back(coordinates)
        survivor.reposition(coordinates * Constants.sprite_width)
```

这包含了三个新常量：

*   `Constants.minimum_survivors_in_room`

*   `Constants.maximum_survivors_in_room`

*   `Constants.survivor_scene`

我将由你来设置这些常量。创建 `GameSurvivor` 实例后，我们会持续尝试为其选择一个未被占用的位置。一旦找到，就可以生成幸存者。

## 营救幸存者

我们最后要一起做的事情是赋予幸存者更多功能：

-   他们应该能够跟随玩家。

-   我们应该允许他们在房间之间移动。

-   玩家应该能够将他们送到避难所。

`GameSurvivor` 已经有一个 `Area2D` 节点用于侦测，因此我们可以利用当有物体进入时发出的信号：

*以下代码来自* `nodes/survivor.gd`

```gdscript
var following : GamePlayer
func _on_acquisition_body_entered(body : Node2D) -> void:
    if body is GamePlayer:
        body.survivors.push_back(self)
        following = body
func _on_follow_timer_timeout() -> void:
    if following:
        _agent.set_target_location(following.global_position)
```

我已经为 `Survivor` 的 `Acquisition` 节点连接了一个信号监听器，在其中检查进入的物体是否为玩家。如果是，则将 `following` 变量设置为该玩家实例。

你还会注意到我创建了一个名为 `FollowTimer` 的计时器。其超时信号用于更新幸存者的 `NavigationAgent2D` 目标位置。该计时器设置为*自动启动*，并且不是*单次触发*。这意味着它会自动启动并持续超时。

别忘了在玩家类中添加一个 `survivors` 数组，用于存储跟随玩家的幸存者引用。

当我们启动游戏时，当前 `NavigationAgent2D` 系统的一个副作用会显现出来。嵌套的 `Area2D` 和 `CollisionShape2D` 节点会被包含在避障检测逻辑中。

这意味着我们实际上无法进入侦测半径来获取幸存者。

![](img/533934_1_En_10_Figu_HTML.jpg)

一张入侵游戏的截图显示了不同的图形元素。4 个矩形框高亮显示了屏幕边缘，右侧边缘有一个向外的箭头。两个玩家动画也被高亮显示。

*嵌套的 `CollisionShape2D` 节点干扰了碰撞避让*

我本可以直接跳过这部分，直接给出替代方案。但我选择指出这个问题，因为如果你不知道它的存在，它很可能会让你头疼不已。

解决这个问题的一个方法是不要使用 `Area2D` 节点来检测获取。我们可以使用玩家位置到幸存者位置的距离：

*以下代码来自* `nodes/survivor.gd`

```gdscript
@onready var _follow_timer := %FollowTimer as Timer
var following : GamePlayer
func _on_follow_timer_timeout() -> void:
    if not following and Variables.player.global_position.distance_to(global_position) < 50:
        following = Variables.player
        Variables.player.survivors.push_back(self)
    if following:
        _agent.set_target_location(
            following.global_position
        )
```

我们可以删除 `Acquisition Area2D` 节点，因为不再需要它了。

我还花了一些时间调整 `Survivor` → Agent 的 *Path Desired Distance* 和 *Target Desired Distance*。我发现将两者都设置为 `5` 像素效果不错。由于我们不控制幸存者，他们不必像玩家那样负责或精确。

这些增大的值意味着他们的移动会更平滑，目标锁定也会更宽容。

此外，我发现幸存者有时会隐藏在装饰物后面。我将 `Doodads` 节点移到了 `Survivors` 节点之上，这样它们就会显示在装饰物上方。

我们可以使用与允许玩家在不同房间之间切换相同的方法，让幸存者移动到不同的房间：

*以下代码来自* `nodes/room.gd`

```
func add_player(side : Types.room_neighbors) -> void:
    call_deferred("disable_colliders")
    await get_tree().create_timer(0.1).timeout
    var old_room = Variables.player.get_parent()
    if old_room:
        old_room.remove_child(Variables.player)
        old_room.position = Vector2(-999, -999)
        for survivor in Variables.player.survivors:
            survivor.get_parent().remove_child(survivor)
            position = Vector2(-66, -66)
    add_child(Variables.player)
    Variables.player.reposition(get_spawn_position(side))
    for survivor in Variables.player.survivors:
        _survivors.add_child(survivor)
        survivor.reposition(Variables.player.global_position)
    await get_tree().create_timer(0.1).timeout
    call_deferred("enable_colliders")
```

在将幸存者添加到新房间之前，我们需要将他们从父节点中移除。记住，他们是 `Survivors` 节点的子节点，所以我们不能直接从房间中移除他们。如果我们将他们添加到一个组中，那么就可以使用 `call_group` 方法，而无需查找他们的父节点。

一旦玩家进入新房间，我们就可以将幸存者添加到新房间。既然我们现在可以将幸存者带回起始房间，我们就可以营救他们：

*以下代码来自* `nodes/room.gd`

```
func _on_top_body_entered(body : PhysicsBody2D) -> void:
    if not body is GamePlayer:
        return
    var from_side = Types.room_neighbors.top
    if room_type == Types.rooms.first:
        rescue_survivors(from_side)
    if has_neighbor(from_side):
        get_neighbor(from_side).add_player(Types.room_neighbors.bottom)

func _on_right_body_entered(body : PhysicsBody2D) -> void:
    if not body is GamePlayer:
        return
    var from_side = Types.room_neighbors.right
    if room_type == Types.rooms.first:
        rescue_survivors(from_side)
    if has_neighbor(from_side):
        get_neighbor(from_side).add_player(Types.room_neighbors.left)

func _on_bottom_body_entered(body : PhysicsBody2D) -> void:
    if not body is GamePlayer:
        return
    var from_side = Types.room_neighbors.bottom
    if room_type == Types.rooms.first:
        rescue_survivors(from_side)
    if has_neighbor(from_side):
        get_neighbor(from_side).add_player(Types.room_neighbors.top)

func _on_left_body_entered(body : PhysicsBody2D) -> void:
    if not body is GamePlayer:
        return
    var from_side = Types.room_neighbors.left
    if room_type == Types.rooms.first:
        rescue_survivors(from_side)
    if has_neighbor(from_side):
        get_neighbor(from_side).add_player(Types.room_neighbors.right)

func rescue_survivors(side : Types.room_neighbors) -> void:
    if side != sanctuary_side:
        return
    for survivor in Variables.player.survivors:
        Variables.player.survivors.erase(survivor)
        survivor.queue_free()
```

这段代码看起来很多，但这只是因为不同的 `Area2D` 信号存在一些重复。其要点是，如果当前房间是第一个房间，我们会执行一些特殊功能。

如果玩家在第一个房间并且位于避难所一侧，那么所有跟随他们的幸存者都会被营救。

我们可以通过使用一个通用的信号方法来进一步精简这段代码，但这比我想要让这段代码达到的复杂程度要高一些。

## 更进一步

这是我们共同完成这个项目的地方，但你仍然可以对其进行大量改进。以下是一些功能，可以让它更接近我最初构建的《入侵》版本：

1.  添加一个视觉指示器，当你靠近幸存者时显示，提示你需要多近才能获取他们。在我的版本中，我使用了一个黄色圆圈，这样玩家就能看到他们需要多接近幸存者。

2.  在屏幕上的某个位置显示有多少幸存者需要营救，并追踪已经营救了多少人。

3.  生成士兵，并让他们在随机的道路绘制物之间巡逻。他们可以有一个类似的指示器，显示你可以多接近他们，然后他们才会开始追你。

4.  添加一个对话系统，用于显示玩家、士兵和幸存者之间的对话。

5.  添加一个希望计数器，它会持续减少，但当你营救幸存者时可以增加。

6.  如果士兵在你没有跟随幸存者时抓住了你，则减少玩家的希望值。

7.  如果士兵在你身边有跟随的幸存者时抓住了你，则让他们拘留幸存者。你可以决定这些情况的希望惩罚值，因此独自被抓或与同伴一起被抓可能各有优劣。

8.  添加一个退出过渡，并用当前希望状态的数据填充总结画面。

9.  添加一个游戏结束过渡，用于希望值完全耗尽时。

## 总结

本章内容颇具雄心，我们构建了《入侵》游戏的大部分功能。虽然并非我最终发布的完整版本，但已涵盖所有核心要素。这为你进行个性化定制和创造新颖玩法机制提供了良好的起点。

我为本章及整本书所涵盖的内容感到无比自豪。这是我们制作的第三款游戏，它展示了大部分我视为实用程序化内容生成的技术。我建议你花些时间仔细研读本章并完成项目实践。如果感觉某些主题尚未完全掌握，不妨多花些时间研读代码，并在 Godot 社区中查阅相关细节。

如果你能制作出像《入侵》这样的游戏，就说明你已经准备好将这些技能应用到自己的游戏开发中了。

在下一章中，我们将探讨如何生成并遵循更严格的移动路径。这对于需要更丰富的 NPC 移动或限制玩家自由移动的游戏类型将非常有用。