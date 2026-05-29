# 7. 重现弹跳赛车

现在，是时候运用我们目前学到的所有知识来重现另一款游戏了。这次要重现的是我几年前制作的一款游戏，名为《弹跳赛车》。

![](img/533934_1_En_7_Figa_HTML.png)

*《弹跳赛车》（2021）*

《弹跳赛车》是一款本地合作竞速游戏，每条赛道都是程序化生成的。游戏的目标是完成五圈且不爆炸。玩家如果撞上赛道护栏或相互碰撞，就会受到伤害。

这是我制作的第六款游戏，但它仍然是我发布过的最精致的游戏之一。它包含强大的程序化生成算法，能确保每条赛道独一无二且没有错误。

## 准备工作

让我们从创建一个新项目开始。我们需要所有常规内容，比如一个基础的`Screen`节点，供菜单和游戏画面继承。

![](img/533934_1_En_7_Figb_HTML.jpg)

*创建画面节点*

我们还需要一个基础的`CharacterBody2D`，供不同的车辆继承。我们可以创建它们的默认行为，然后对每辆车进行自定义。

![](img/533934_1_En_7_Figc_HTML.jpg)

*创建玩家节点*

我们需要一种在画面之间切换的方法，就像我们在第 4 章中所做的那样。为此，创建一个全局的`screens`节点，并将其设置为自动加载。我们可以使用与第 4 章类似的代码来切换不同场景：

*以下代码来自* `nodes/globals/screens.gd`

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

我们可以在一个全局的`Constants`中定义各种画面引用：

*以下代码来自* `nodes/globals/constants.gd`

```
extends Node
class_name Types
enum screens {
    none,
    menu,
    new_game,
    play,
}
@export var menu_scene: PackedScene
@export var new_game_scene: PackedScene
@export var play_scene: PackedScene
@onready var screen_scenes := {
    screens.menu: menu_scene,
    screens.new_game: new_game_scene,
    screens.play: play_scene,
}
```

现在，我们可以向已创建的画面节点添加几个按钮，以便在它们之间来回切换。我将向您展示主菜单的配置，您可以据此推断其余画面的配置。

![](img/533934_1_En_7_Figd_HTML.jpg)

*主菜单节点*

我们使用了常见的`CenterContainer`、`VBoxContainer`和`Button`节点布局。这样会在屏幕中央垂直排列三个按钮。我们可以为这些按钮添加监听器，以便在按下按钮时切换画面：

*以下代码来自* `nodes/screens/main_menu_screen.gd`

```
extends GameScreen
func _on_new_game_pressed() -> void:
    Screens.change_screen(Constants.screens.new_game)
func _on_quit_pressed() -> void:
    get_tree().quit()
```

并非所有平台都有“退出”这个概念。这主要是桌面电脑的功能。如果我们能在那些可以通过按主页按钮或关闭标签页来退出的平台上隐藏退出按钮，那就太好了：

*以下代码来自* `nodes/screens/main_menu_screen.gd`

```
@onready var _quit := $Center/Buttons/Quit
func _ready() -> void:
    if OS.has_feature("HTML5") or OS.get_name() == "iOS" or OS.get_name() == "Android":
        _quit.visible = false
```

别忘了，我们需要像之前一样配置窗口大小：

- 将视口大小更改为`320 × 240`
- 将窗口覆盖大小更改为`1280 × 960`
- 将*拉伸 ➤ 模式*更改为`canvas_items`
- 将*拉伸 ➤ 宽高比*更改为`expand`

这将扩展并居中界面，充分展现像素艺术的效果。

![](img/533934_1_En_7_Fige_HTML.jpg)

*更改窗口大小*

![](img/533934_1_En_7_Figf_HTML.jpg)

*更改拉伸设置*

## 创建种子界面

我们将运用上一章学到的基于种子的生成技术。当玩家选择*新游戏*时，我们会展示一个包含随机种子短语的界面。玩家可以选择保留或自定义该短语。

![](img/533934_1_En_7_Figg_HTML.jpg)

创建新游戏界面的窗口截图，包含短语和游玩等下拉选项。

*新游戏界面*

我将`LineEdit`的宽度扩展到了`200`像素。

让我们复制上一章的部分代码，用于选择三个单词作为种子。同时还需要我们为此下载的单词文本文件：

*代码来自* `nodes/globals/generation.gd`

```
extends Node
@export_file("*.txt") var words_file
var generator : RandomNumberGenerator
func _ready() -> void:
    generator = RandomNumberGenerator.new()
    generator.randomize()
func get_three_words_phrase() -> String:
    return " ".join(get_words(generator))
func get_words(generator : RandomNumberGenerator, number : int = 3) -> PackedStringArray:
    var words := get_all_words()
    var size := words.size()
    var chosen := []
    for i in range(3):
        chosen.append(words[generator.randi() % size])
    return PackedStringArray(chosen)
func get_all_words() -> PackedStringArray:
    var file = File.new()
    file.open(words_file, File.READ)
    var content = file.get_as_text()
    file.close()
    return content.split("\n", false)
func get_hash_from_words(words : PackedStringArray) -> int:
    var complete = ""
    for word in words:
        complete += word.trim_prefix(" ").trim_suffix(" ").to_lower()
    return complete.hash()
```

![](img/533934_1_En_7_Figh_HTML.png)

包含场景、生成、检查器和影片系统列的窗口截图。编程代码写在生成部分。

*导出带扩展名过滤器的文件变量*

这类似于实验，但现在我们导出的是文件引用，而非硬编码文件路径。这意味着即使移动文件或全局节点，两者之间的链接也不会断开。同时也无需在读取文件前检查文件是否存在。

记得将`Generation`节点设为自动加载。

我们可以在`NewGame`界面中使用它来填充短语输入框：

*代码来自* `nodes/screens/new_game_screen.gd`

```
@onready var _phrase := $Center/Items/Seed/Phrase as LineEdit
func _on_back_pressed() -> void:
    Screens.change_screen(Types.screens.main_menu)
func _ready() -> void:
    _phrase.text = Generation.get_three_words_phrase()
```

这意味着当`NewGame`界面加载时，`Phrase`节点将自动包含一个随机短语。由于需要允许用户修改种子，该控件是可编辑的。

## 生成地图

现在的问题是如何处理这个种子短语。生成随机地图的一种简单方法是创建一组可随机选择并通过算法修改的"转角"。以下是我的设计示例：

![](img/533934_1_En_7_Figi_HTML.jpg)

赛道转角样本示意图。以模糊的方块形式呈现。

*转角样本*

每个转角都是赛道四分之一的潜在布局。要从中选择，我们需要一种能读取图像数据并将其转换为单元格或瓦片类型多维数组的方法。首先定义单元格类型和像素颜色的常量：

*代码来自* `nodes/globals/constants.gd`

```
enum cells {
    none,
    grass,
    road,
    player_1_start,
    player_2_start,
    waypoint,
}
const cell_colors := {
    cells.grass: "38a169",
    cells.road: "4a5568",
    cells.player_1_start: "f687b3",
    cells.player_2_start: "f6ad55",
    cells.waypoint: "4fd1c5",
}
const segment_width := 10
const segment_height := 7
enum segment_types {
    top_left,
    top_right,
    bottom_left,
    bottom_right,
}
const number_of_segments := 6
```

我们可以使用像素数据获取单元格类型的多维数组：

*代码来自* `nodes/globals/generation.gd`

```
func get_deep_corner_array(image: Image, offset_segment: int) -> Array:
    var rows = []
    for y in Constants.segment_height:
        var row = []
        for x in Constants.segment_width:
            var cell = Types.cells.none
            match image.get_pixel(x + (offset_segment * Constants.segment_width), y).to_html(false):
                Types.cell_colors[Types.cells.grass]:
                    cell = Types.cells.grass
                Types.cell_colors[Types.cells.road]:
                    cell = Types.cells.road
                Types.cell_colors[Types.cells.player_1_start]:
                    cell = Types.cells.player_1_start
                Types.cell_colors[Types.cells.player_2_start]:
                    cell = Types.cells.player_2_start
                Types.cell_colors[Types.cells.waypoint]:
                    cell = Types.cells.waypoint
            row.push_back(cell)
        rows.push_back(row)
    return rows
```

由于转角图像是单行排列的转角设计，我们可以使用整数偏移量来获取完整转角的像素数据。偏移量为 1 表示向右移动一个完整的`segment_width`（本例中为 10 像素）。

其余代码直接来自第 5 章，只是单元格类型和颜色有所不同。如有需要，可以回顾该章复习此方法。

我们可以通过获取所有转角并选择顺时针或逆时针方向来构建完整的赛道地图：

*代码来自* `nodes/globals/generation.gd`

```
@export var layout_texture : Texture2D
func get_map(user_three_words_phrase = null) -> Dictionary:
    var three_words = null
    if typeof(user_three_words_phrase) == TYPE_STRING:
        three_words = user_three_words_phrase.split(" ")
    else:
        three_words = get_three_words_phrase().split(" ")
    generator.seed = get_hash_from_words(three_words)
    var clockwise = generator.randi() & 1
    var top_left_offset = generator.randi() % Constants.number_of_segments
    var top_right_offset = generator.randi() % Constants.number_of_segments
    var bottom_left_offset = generator.randi() % Constants.number_of_segments
    var bottom_right_offset = generator.randi() % Constants.number_of_segments
    var segments_image = layout_texture.get_image()
    var top_left_deep_corner = get_deep_corner_array(segments_image, top_left_offset)
    var top_right_deep_corner = get_deep_corner_array(segments_image, top_right_offset)
    var bottom_left_deep_corner = get_deep_corner_array(segments_image, bottom_left_offset)
    var bottom_right_deep_corner = get_deep_corner_array(segments_image, bottom_right_offset)
    return {
        "three_words": three_words,
        "clockwise": clockwise,
        # ...
    }
```

如果调用此方法并打印结果，我们会看到四个随机选择的单元格类型数组。这是一个很好的开端，但我们还需要一种方法，将四个左上角转角组合成一个循环赛道。

让我们添加一个方法来翻转转角，使用几章前的类似代码：

*此内容来自* `nodes/globals/generation.gd`

```
func get_flipped_corner_array(deep_corner_array: Array, should_flip_x: bool = false, should_flip_y: bool = false) -> Array:
    var new_rows = []
    for row in deep_corner_array:
        var new_row = []
        for cell in row:
            if should_flip_x:
                new_row.push_front(cell)
            else:
                new_row.push_back(cell)
        if should_flip_y:
            new_rows.push_front(new_row)
        else:
            new_rows.push_back(new_row)
    return new_rows
```

该方法可以垂直或水平翻转；因此，我们可以通过双向翻转，将“左上角”变为“右下角”。这是一种镜像旋转。

我们可以扩展 `get_map` 方法来实现角落的翻转：

*此内容来自* `nodes/globals/generation.gd`

```
var top_left_flipped_corner = get_flipped_corner_array(top_left_deep_corner, false, false)
var top_right_flipped_corner = get_flipped_corner_array(top_right_deep_corner, true, false)
var bottom_left_flipped_corner = get_flipped_corner_array(bottom_left_deep_corner, false, true)
var bottom_right_flipped_corner = get_flipped_corner_array(bottom_right_deep_corner, true, true)
```

我们需要将这些单元格压缩成一个更简单的数组（并附带一些额外的元数据），以便于绘制。你可能已经注意到了关于“路径点”的代码。现在会有更多相关内容，稍后我们将详细展开。

*此内容来自* `nodes/globals/generation.gd`

```
func get_shallow_corner_array(deep_corner_array: Array, offset_row: int, offset_cell: int, segment_type: int) -> Dictionary:
    var cells = []
    var waypoints = []
    var i = 0
    for row in deep_corner_array.size():
        for cell in deep_corner_array[row].size():
            cells.push_back({
                "y": row + offset_row,
                "x": cell + offset_cell,
                "type": deep_corner_array[row][cell],
            })
            if deep_corner_array[row][cell] == Types.cells.waypoint:
                waypoints.push_back({
                    "y": row + offset_row,
                    "x": cell + offset_cell,
                    "segment_type": segment_type,
                    "index": i,
                })
                i += 1
    return {
        "cells": cells,
        "waypoints": waypoints,
    }
```

这个新方法接收一个多维数组，并将其压缩成两个一维数组：一个用于路径点单元格，另一个用于所有单元格。我们即将开始绘制地图，但还需要完成 `get_map` 方法：

*此内容来自* `nodes/globals/generation.gd`

```
func get_map(user_three_words_phrase = null) -> Dictionary:
    var three_words = null
    if typeof(user_three_words_phrase) == TYPE_STRING:
        three_words = user_three_words_phrase.split(" ")
    else:
        three_words = get_three_words_phrase().split(" ")
    generator.seed = get_hash_from_words(three_words)
    var clockwise = generator.randi() & 1
    var top_left_offset = generator.randi() % Constants.number_of_segments
    var top_right_offset = generator.randi() % Constants.number_of_segments
    var bottom_left_offset = generator.randi() % Constants.number_of_segments
    var bottom_right_offset = generator.randi() % Constants.number_of_segments
    var segments_image = layout_texture.get_image()
    var top_left_deep_corner = get_deep_corner_array(segments_image, top_left_offset)
    var top_right_deep_corner = get_deep_corner_array(segments_image, top_right_offset)
    var bottom_left_deep_corner = get_deep_corner_array(segments_image, bottom_left_offset)
    var bottom_right_deep_corner = get_deep_corner_array(segments_image, bottom_right_offset)
    var top_left_flipped_corner = get_flipped_corner_array(top_left_deep_corner, false, false)
    var top_right_flipped_corner = get_flipped_corner_array(top_right_deep_corner, true, false)
    var bottom_left_flipped_corner = get_flipped_corner_array(bottom_left_deep_corner, false, true)
    var bottom_right_flipped_corner = get_flipped_corner_array(bottom_right_deep_corner, true, true)
    var top_left_shallow_corner = get_shallow_corner_array(top_left_flipped_corner, 0, 0, Types.segment_types.top_left)
    var top_right_shallow_corner = get_shallow_corner_array(top_right_flipped_corner, 0, Constants.segment_width, Types.segment_types.top_right)
    var bottom_left_shallow_corner = get_shallow_corner_array(bottom_left_flipped_corner, Constants.segment_height, 0, Types.segment_types.bottom_left)
    var bottom_right_shallow_corner = get_shallow_corner_array(bottom_right_flipped_corner, Constants.segment_height, Constants.segment_width, Types.segment_types.bottom_right)
    var cells = []
    cells += top_left_shallow_corner.cells
    cells += top_right_shallow_corner.cells
    cells += bottom_left_shallow_corner.cells
    cells += bottom_right_shallow_corner.cells
    var waypoints = []
    waypoints += top_left_shallow_corner.waypoints
    waypoints += top_right_shallow_corner.waypoints
    waypoints += bottom_left_shallow_corner.waypoints
    waypoints += bottom_right_shallow_corner.waypoints
    return {
        "cells": cells,
        "waypoints": waypoints,
        "generator": generator,
        "three_words": three_words,
        "clockwise": clockwise,
    }
```

除了完整的单元格和路径点集合外，我们还需要返回种子词、顺时针/逆时针方向以及生成器。种子词可以由用户提供，但通常是随机生成的。生成器很有用，因为如果调用方需要基于相同种子生成任何内容，就可以使用它。

## 绘制地图

我们已经完成了告诉 Godot 构建内容的代码，但现在需要编写代码来告诉 Godot 如何构建它。这意味着要将这些数组转化为瓦片和节点！

我们需要存储玩家选择的三个单词（或短语）。这意味着要创建一个新的全局变量，并在游戏屏幕中与之交互：

*以下代码来自* `nodes/globals/variables.gd`

```
extends Node
var current_phrase : String
```

这将存储预期的种子短语，以便我们可以在后续屏幕的生成中重复使用它。

记得自动加载 `Generation` 节点。

当种子屏幕被使用时，我们需要设置这个变量：

*以下代码来自* `nodes/screens/new_game_screen.gd`

```
func _ready() -> void:
    var phrase = Generation.get_three_words_phrase()
    Variables.current_phrase = phrase
    _phrase.text = phrase

func _on_phrase_text_changed(new_text: String) -> void:
    Variables.current_phrase = _phrase.text

func _on_play_pressed() -> void:
    Screens.change_screen(Types.screens.play)
```

别忘了将*开始游戏*按钮的 `pressed()` 信号连接到 `_on_play_pressed()`。当我们在游戏屏幕上绘制地图时，可以使用 `current_phrase` 变量：

*以下代码来自* `nodes/screens/play_screen.gd`

```
extends GameScreen
var map : Dictionary

func _ready() -> void:
    reset()

func reset() -> void:
    map = Generation.get_map(Variables.current_phrase)
    draw_map()
    draw_players()
    calculate_waypoints()

func draw_map() -> void:
    pass

func draw_players() -> void:
    pass

func calculate_waypoints() -> void:
    pass
```

绘制地图需要执行三个不同的步骤：静态视觉效果、玩家节点和路径点系统。我们将从静态视觉效果开始。我们已经有了单元格数组，现在需要遍历它并根据每个单元格的类型进行绘制。向 `PlayScreen` 添加一个名为 `Tiles` 的 `TileMap` 节点。我们可以在 `draw_map()` 函数中进行绘制：

*以下代码来自* `nodes/screens/play_screen.gd`

```
@onready var _tiles := $Tiles as TileMap

func draw_map() -> void:
    for cell in map.cells:
        var roads : Array[Vector2i] = []
        if [
            Types.cells.road,
            Types.cells.player_1_start,
            Types.cells.player_2_start,
            Types.cells.waypoint
        ].has(cell.type):
            roads.append(Vector2i(cell.x, cell.y))
    _tiles.set_cells_terrain_connect(0, roads, 0, 0, false)
```

`set_cells_terrain_connect` 方法接收一个要绘制的节点数组，并指定所需的地形，然后使用位掩码将它们全部连接起来。它要求我们在 `PlayScreen` 上设置一个 `TileMap` 和 `TileSet`，并包含道路地形。我使用以下图片作为道路地形：

![](img/533934_1_En_7_Figj_HTML.png)

一张包含各种道路瓦片样本的图片，用于设置游戏界面。

*道路瓦片*

这是来自 Bouncy Cars 的原始素材；但本章中我们不会全部使用。重要的是灰色的道路部分。请继续使用这些素材设置地形。以下是我的地形位掩码的样子：

![](img/533934_1_En_7_Figk_HTML.jpg)

一个窗口截图，显示了利用绘制属性进行瓦片模板安装的位标记。

*位掩码*

注意，我的地形中有一个空白瓦片，它没有设置任何位。我是通过反复试验才达到这个效果的；因此，你可能需要针对自己的游戏尝试使用 `set_cells_terrain_connect` 方法。

例如，最后一个参数是 `ignore_blank_tiles` 方法，其默认值为 `true`。我必须将其设置为 `false` 才能让道路瓦片连接起来。这样，再结合一个完全空白（外观和位掩码均为空白）的瓦片，就能得到整洁的结果。

### 绘制玩家

接下来，我们需要将玩家放置在地图上。我们实际上还没有创建玩家；所以现在来做这件事。我使用以下素材，但我们只需要其中的一部分：

![](img/533934_1_En_7_Figl_HTML.jpg)

一张概览图，展示了游戏中将用作界面示例的多种汽车类型。

*汽车精灵*

这里很难看清，但第二行实际上有汽车的轮廓。这对于汽车选择很有用，正如我在 Bouncy Cars 中实现的那样：

![](img/533934_1_En_7_Figm_HTML.jpg)

一张概览图，展示了玩家 1 和玩家 2 选择的汽车。

*已选择的汽车*

你可以制作任意数量的这种车辆；但我目前只打算做三种。基础的 `Player` 节点需要一些所有玩家都会继承的子节点。以下是其中一个节点在添加了 `CollisionPolygon2D` 和 `Sprite2D` 后的样子：

![](img/533934_1_En_7_Fign_HTML.jpg)

场景窗口，其中挖掘机玩家功能的下拉菜单用于调整精灵和碰撞体。

*挖掘机*

然后，我们可以为两个玩家在随机起始位置放置一辆随机车辆。让我们找到一个好的起始位置：

*以下代码来自* `nodes/screens/play_screen.gd`

```
func get_start_cells() -> Dictionary:
    var start_cells = []
    for cell in map.cells:
        if cell.type == Types.cells.player_1_start:
            start_cells.push_back(cell)
    var player_1: Dictionary = start_cells[map.generator.randi() % start_cells.size()]
    var player_2: Dictionary
    for cell in map.cells:
        if cell.type == Types.cells.player_2_start:
            if cells_are_close(player_1, cell):
                player_2 = cell
                break
    return {
        "player_1": player_1,
        "player_2": player_2,
    }

func cells_are_close(player_1: Dictionary, player_2: Dictionary) -> bool:
    if player_1.x == player_2.x and (player_1.y == player_2.y - 1 or player_1.y == player_2.y + 1):
        return true
    if player_1.y == player_2.y and (player_1.x == player_2.x - 1 or player_1.x == player_2.x + 1):
        return true
    return false
```

这些方法为第一个玩家随机选择一个起始单元格，然后为第二个玩家找到最近的起始单元格。起始位置必须在同一行或同一列，否则这段代码将找不到第二个起始单元格。

我们可以在 `draw_players` 方法中使用这些代码来绘制两个玩家，并通过 `rotate_players` 方法将它们旋转到正确的方向：

*以下代码来自* `nodes/screens/play_screen.gd`

```gdscript
@export var digger_scene : PackedScene
@export var fire_truck_scene : PackedScene
@export var monster_truck_scene : PackedScene
var player_1_vehicle : GamePlayer
var player_2_vehicle : GamePlayer
func draw_players() -> Dictionary:
var start_cells := get_start_cells()
var vehicle_scenes := [digger_scene, fire_truck_scene, monster_truck_scene]
var player_1_tile_position : Vector2 = _tiles.map_to_local(Vector2(start_cells.player_1.x, start_cells.player_1.y))
var player_1_start_position : Vector2 = player_1_tile_position + _tiles.position
var player_1_vehicle_index : int = map.generator.randi() % vehicle_scenes.size()
player_1_vehicle = vehicle_scenes[player_1_vehicle_index].instantiate()
add_child(player_1_vehicle)
player_1_vehicle.position = player_1_start_position
vehicle_scenes.remove_at(player_1_vehicle_index)
var player_2_tile_position : Vector2 = _tiles.map_to_local(Vector2(start_cells.player_2.x, start_cells.player_2.y))
var player_2_start_position : Vector2 = player_2_tile_position + _tiles.position
player_2_vehicle = vehicle_scenes[map.generator.randi() % vehicle_scenes.size()].instantiate()
add_child(player_2_vehicle)
player_2_vehicle.position = player_2_start_position
var degrees := rotate_players(start_cells.player_1)
return {
"start_cells": start_cells,
"degrees": degrees,
}
func rotate_players(player_1 : Dictionary) -> int:
var degrees := 0
if (player_1.x  15 and not map.clockwise):
degrees = -90
if (player_1.x  15 and map.clockwise):
degrees = 90
if (player_1.y  15 and not map.clockwise):
degrees = 0
if (player_1.y  15 and map.clockwise):
degrees = 180
player_1_vehicle.rotation = deg_to_rad(degrees)
player_2_vehicle.rotation = deg_to_rad(degrees)
return degrees
```

这里涉及不少内容，我们来逐一分解：

1.  首先，我们通过 `get_map` 返回的生成器实例为第一位玩家随机选择一辆载具。

2.  然后，我们将这辆载具从候选池中移除，以确保两位玩家拥有不同的载具。

3.  接着，我们根据 `start_position` 数据计算他们的位置。

4.  我们将两位玩家都添加到 `PlayScreen` 中，并设置好他们的位置。

5.  我们根据第一位玩家的起始位置来旋转玩家。我们假设，如果他们靠近瓦片地图的左侧或右侧，就需要面朝上或朝下。

6.  如果他们靠近瓦片地图的顶部或底部，则让他们面朝左或朝右。

7.  载具的起始位置和初始旋转角度对于后续确定正确的行驶方向至关重要。

这意味着你必须将起始位置放置在预绘制赛段左侧或右侧边缘的前五个像素内。我们本可以通过算法来确定这些边距，但我认为不值得为此大费周章。

![](img/533934_1_En_7_Figo_HTML.jpg)

在调试窗口中可以看到为弹跳车交互而设置的赛道和载具位置。

*绘制瓦片和载具*

### 计算路径点

现在我们来讨论路径点：它们是什么以及为什么需要它们。我们的赛段中那些浅蓝色的点，我们将其记录为路径点。

在像我们这样玩家可以面向任意方向的赛车游戏中，游戏通常会提示玩家是否在错误的方向行驶。

在生成地图的游戏中，确定正确的行驶方向可能比较棘手。让我描述一下我第一次是如何摸索出解决方案的，这样你就能了解我的思考过程。

![](img/533934_1_En_7_Figp_HTML.png)

一张近似赛道的地图表示，显示了起点和众多路径点。

*地图中的隐形路径点*

我最初在地图中绘制了这些隐形路径点，使其与预绘制弯道中的路径点像素对齐。然后，根据方向，我会从第一个路径点向玩家面向的方向发射一颗子弹。

如果方向是顺时针，我会向左旋转几度；如果方向是逆时针，则向右旋转几度。这给了我一个向隐形子弹发射的起始方向。

以五度为增量，如果隐形子弹没有击中任何东西，我会将子弹旋转回载具应该面向的方向，直到击中一个路径点。

![](img/533934_1_En_7_Figq_HTML.png)

地图某一部分的表示，上面标记了四个子弹发射点。

*发射子弹*

一旦击中一个路径点，我就会将其添加到列表中，并开始从该点发射子弹，使用上一个角度作为新的起始发射角度。

这些隐形子弹速度很快，但不能太快，否则会越过路径点。由于这种延迟，我在比赛开始时添加了一个倒计时器，这是为了隐藏子弹扫描的延迟。这最终成为了游戏的一个不错的功能。

#### 正确的做法

当时我并不知道，其实我已经有了一个更好的解决方案。我需要确定正确的“第一个”路径点。我是通过计算哪个路径点距离第一位玩家起始位置最近来实现的。

我只需要复用相同的逻辑来确定下一个路径点应该是什么。以下是代码应有的样子：

*此代码来自* `nodes/screens/play_screen.gd`

```
func reset() -> void:
map = Generation.get_map(Variables.current_phrase)
draw_map()
var player_positions := draw_players()
calculate_waypoints(player_positions)
var ordered_waypoint_positions : Array[Vector2] = []
func calculate_waypoints(player_positions: Dictionary) -> void:
var unordered_waypoints = map.waypoints.duplicate() as Array
var start_position : Vector2
while unordered_waypoints.size() > 0:
if ordered_waypoint_positions.size() == 0:
start_position = Vector2(player_positions.start_cells.player_1.x, player_positions.start_cells.player_1.y)
else:
start_position = ordered_waypoint_positions[ordered_waypoint_positions.size() - 1]
var nearest_waypoint = unordered_waypoints[0]
var nearest_waypoint_position = Vector2(nearest_waypoint.x, nearest_waypoint.y)
for waypoint in unordered_waypoints:
if ordered_waypoint_positions.size()  player_positions.start_cells.player_1.x:
continue
if player_positions.degrees == -90 and waypoint.y > player_positions.start_cells.player_1.y:
continue
var waypoint_position = Vector2(waypoint.x, waypoint.y)
if waypoint_position.distance_squared_to(start_position) < nearest_waypoint_position.distance_squared_to(start_position):
nearest_waypoint = waypoint
nearest_waypoint_position = waypoint_position
ordered_waypoint_positions.append(nearest_waypoint_position)
unordered_waypoints.erase(nearest_waypoint)
```

又是一个庞大的方法！我们来分解一下：

1.  我们修改了 `reset` 方法，将起始位置和旋转角度传递给 `calculate_waypoints`。

2.  然后，该方法创建了一个无序路径点的副本，以便我们可以就地修改这个数组。

3.  只要还有未排序的路径点，我们就遍历它们，找到距离最近一个已排序路径点位置最近的路径点。

4.  如果是第一次执行此检查，则不存在上一个已排序路径点；因此，我们将起始位置设置为玩家的位置。

5.  如果我们在计算前几个路径点的位置，我们希望从检查中排除所有位于玩家后方的路径点，以便确定通往下一个路径点的明确方向。

6.  一旦计算出最近的下一个路径点，我们就将其位置添加到已排序路径点位置列表中，并将其从后续检查中移除。

这样会得到一个有序的路径点位置列表，其中第一个是玩家应该移动方向上最近的路径点，最后一个则是离玩家身后最近的路径点。

## 移动玩家

让我们为第一位玩家添加在赛道上移动的能力。建模移动方式有很多种，但我发现了一种有趣的方法。它基于车辆轴距、转向角和阻力相关的物理原理：

*此代码来自* `nodes/players/player.gd`

```
extends CharacterBody2D
class_name GamePlayer
@export var wheel_base := 30.0
@export var steering_angle := 90.0
@export var engine_power := 400.0
@export var friction := -0.9
@export var drag := -0.0015
@export var braking := -450.0
@export var max_speed_reverse := 150.0
var steer_angle: float
var acceleration := Vector2.ZERO
func _physics_process(delta: float) -> void:
acceleration = Vector2.ZERO
get_input()
apply_friction()
calculate_steering(delta)
velocity += acceleration * delta
var collided := move_and_slide()
func get_input():
var turn = 0
if Input.is_action_pressed("ui_left"):
turn -= 1
if Input.is_action_pressed("ui_right"):
turn += 1
steer_angle = turn * deg_to_rad(steering_angle)
if Input.is_action_pressed("ui_up"):
acceleration = transform.x * engine_power
if Input.is_action_pressed("ui_down"):
acceleration = transform.x * braking
func apply_friction():
if velocity.length() < 20:
velocity = Vector2.ZERO
var friction_force := friction * engine_power * delta
if acceleration == Vector2.ZERO and velocity.length() > 0:
var friction_drag := velocity.normalized() * friction_force
acceleration += friction_drag
func calculate_steering(delta: float) -> void:
var rear_wheel := position - transform.x * wheel_base / 2.0
var front_wheel := position + transform.x * wheel_base / 2.0
rear_wheel += velocity * delta
front_wheel += velocity.rotated(steer_angle) * delta
var new_heading := (front_wheel - rear_wheel).normalized()
var d := new_heading.dot(velocity.normalized())
if d > 0:
velocity = new_heading * velocity.length()
if d < 0:
velocity = -new_heading * min(velocity.length(), max_speed_reverse)
rotation = new_heading.angle()
```

移动分为三个阶段：

1.  计算应影响移动的输入，并相应增加加速度

2.  施加摩擦力，使车辆随时间减速

3.  对速度施加转向方向

有了这段代码，两辆车会同时移动。这肯定不是最佳行为，尽管短期内还挺有趣。我们应该添加一组在创建玩家时影响移动的控制，这样我们就能只响应它们所应用的那个玩家：

*此代码来自* `nodes/players/player.gd`

```
var controls := {
"left": "ui_left",
"right": "ui_right",
"accelerate": "ui_up",
"slow": "ui_down",
}
func get_input():
var turn = 0
if Input.is_action_pressed(controls.left):
turn -= 1
if Input.is_action_pressed(controls.right):
turn += 1
steer_angle = turn * deg_to_rad(steering_angle)
if Input.is_action_pressed(controls.accelerate):
acceleration = transform.x * engine_power
if Input.is_action_pressed(controls.slow):
acceleration = transform.x * braking
```

然后，我们可以在创建第二个玩家时提供一组不同的控制，从而禁用其控制：

*此代码来自* `nodes/screens/play_screen.gd`

```
player_2_vehicle = vehicle_scenes[map.generator.randi() % vehicle_scenes.size()].instantiate()
player_2_vehicle.controls = {
"left": "ui_cancel",
"right": "ui_cancel",
"accelerate": "ui_cancel",
"slow": "ui_cancel"
}
add_child(player_2_vehicle)
```

### 向玩家提示方向

最后，我们应该使用我们计算出的路径点。让我们向玩家显示一些东西，让他们知道应该朝哪个方向行驶。理想的做法是使用一个指向下一个路径点的箭头，这样他们就能重新定位方向：

![](img/533934_1_En_7_Figr_HTML.jpg)

场景窗口在玩家下拉列表下有一个路径点箭头选项，可用于指示汽车将要移动的方向。

*路径点箭头*

我们可以在 `_physics_process` 方法中引用它。我们需要显示箭头（如果需要），并将其转向目标路径点。这需要一些数学计算和线性插值才能看起来美观：

*此代码来自* `nodes/players/player.gd`

```
var show_waypoint := false
var waypoint_position : Vector2
@onready var _arrow := $Arrow as Sprite2D
func _physics_process(delta: float) -> void:
if show_waypoint:
_arrow.rotation = lerp(_arrow.rotation, get_angle_to(waypoint_position) + PI / 2, 1)
_arrow.global_position = global_position.move_toward(waypoint_position, 20)
_arrow.visible = true
else:
_arrow.visible = false
acceleration = Vector2.ZERO
get_input()
apply_friction()
calculate_steering(delta)
velocity += acceleration * delta
var collided := move_and_slide()
```

要让箭头指向正确的位置，我们只需要告诉玩家显示箭头，并给它一个指向的位置。

不幸的是，这需要大量代码才能实现。我们需要跟踪玩家正在前往的下一个路径点。如果他们离得太远，我们就应该显示箭头。如果他们离得太近，我们就需要选择序列中的下一个路径点作为他们的下一个目标：

*此代码来自* `nodes/screens/play_screen.gd`

```
var player_1_next_waypoint_index : int
func reset() -> void:
map = Generation.get_map(Variables.current_phrase)
draw_map()
var player_positions := draw_players()
calculate_waypoints(player_positions)
player_1_next_waypoint_index = 0
func _physics_process(delta: float) -> void:
var player_1_next_waypoint = ordered_waypoint_positions[player_1_next_waypoint_index]
var player_1_next_waypoint_position := _tiles.map_to_local(Vector2(player_1_next_waypoint.x, player_1_next_waypoint.y))
if player_1_vehicle.global_position.distance_to(player_1_next_waypoint_position) < 20:
player_1_next_waypoint_index += 1
if player_1_next_waypoint_index >= ordered_waypoint_positions.size():
player_1_next_waypoint_index = 0
return
else:
player_1_vehicle.show_waypoint = true
player_1_vehicle.waypoint_position = player_1_next_waypoint_position
```

使用计时器会更高效一些，但结果是一样的。

## 总结

这又是一个庞大的章节，我们将知识付诸实践。我仅仅浅尝辄止地介绍了制作一个精良版《弹跳赛车》所需的内容；但我也向你展示了制作一个优秀的程序化赛道生成器的所有不同部分，你可以以此为基础制作自己的游戏。

从这里开始，你可以将这个项目带到很多方向：

-   你可以连接第二个玩家的控制。

-   你可以为道路瓦片添加碰撞，这样玩家就需要保持在车道线内才能获胜。

-   你可以添加胜负条件和消息提示。

-   你可以添加更多车辆和装饰物。

我可以把这本书的剩余部分都用来讲述这些改进，但我会让你决定你想为你的游戏添加多少内容。

在下一章中，我们将继续探讨如何在生成的世界中进行导航，不是像这里这样使用键盘，而是使用寻路和点击移动之类的东西。