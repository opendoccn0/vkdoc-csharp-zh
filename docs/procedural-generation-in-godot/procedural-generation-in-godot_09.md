# 5. 使用像素艺术设计关卡

我们的推箱子实现相当不错，但它有一个我想在本章解决的问题。我们可以继续使用 Godot 的可视化工具来设计关卡，但有一种更好的方法来处理程序化内容。

事实上，我们在设计推箱子关卡时就已经走上了这条更好的道路。你可能曾疑惑，为什么我们可以手动绘制关卡，却要使用一个晦涩的网格系统。

这是因为算法可以使用像这样的基于网格的数据来为我们渲染瓦片和节点。我们所要做的就是找到一种更简单的方法来定义网格数据。



## 创建像素艺术

创作任何形式的艺术都有其挑战性，所以我不会假装能为你提供捷径。我只知道像素艺术提供了一系列限制条件（有限的调色板和画布尺寸），这反而激发了我的创造力。

有许多应用程序可以用来绘制像素艺术。如果你想要免费的工具，可以试试 [Piskel](https://www.piskelapp.com/)。我也推荐 [Aseprite](https://www.aseprite.org/)，不过它不是免费的。

任选其一，创作一个 16 `×` 16 像素的像素艺术作品：

![](img/533934_1_En_5_Figa_HTML.jpg)

一个方形布局，包含十个呈渐变色排列的方形像素。

*示例像素布局*

我们的目标是尝试用像素艺术来表现一个典型的游戏关卡，以便我们能在 Godot 中解析这个图像文件。在这个示例中：

-   绿色像素代表树木。
-   灰色像素代表岩石。
-   橙色像素代表玩家。

你不必使用相同的颜色或布局。你很快就会看到如何适配不同的设计和颜色。

## 将像素艺术转换为网格

让我们打开实验项目，为这个像素艺术代码添加一个新项目。导入你创建的像素艺术图像，并从 `Experiment` 场景创建一个新的继承场景，命名为 `PixelsExperiment`：

![](img/533934_1_En_5_Figb_HTML.jpg)

截图显示了场景窗口，其中列出了像素实验下的选项。文件系统中高亮显示了布局和像素实验。

*搭建舞台*

像素艺术本质上就是一个网格。我们需要使用一些新代码，从图像中提取网格数据，并将其转换成我们可以操作和绘制的格式。

让我们在 `PixelsExperiment` 中添加一些方法来实现这一点：

*此代码来自 `nodes/experiments/pixels_experiment.gd`*

```
extends GameExperiment
@export var layout_texture : Texture2D
enum types {
none,
tree,
rock,
player,
}
const type_colors := {
types.tree: "65a30d",
types.rock: "57534e",
types.player: "ea580c",
}
func _ready() -> void:
var layout = get_layout()
# ...对布局进行一些操作
func get_layout() -> Array[Array]:
var layout_image := layout_texture.get_image()
var rows := []
for y in layout_texture.get_height():
var row := []
for x in layout_texture.get_width():
var type := types.none
var color := layout_image.get_pixel(x, y).to_html(false)
for t in types.values():
if not type_colors.has(t):
continue
if color == type_colors[t]:
type = t
row.append(type)
rows.append(row)
return rows
```

你可能已经注意到，我为图像文件中可能出现的像素类型创建了一个枚举。我关心三种颜色：树木、岩石和玩家。

我使用枚举值作为字典的键，该字典存储了每种类型的十六进制颜色。这创建了一个类型安全的颜色查找表，同时也便于快速扩展更多颜色。

我们导出了一个 `Texture2D`，因为它允许通过属性检查器设置任何流行的图像格式。它有一个 `get_image` 方法，我们可以用它来获取底层的图像数据。

这个 `Image` 类有一个 `get_pixel` 方法，我们可以用它来获取图像网格的像素数据以供检查。`get_pixel` 返回一个 `Color` 实例，我们可以将其转换为十六进制值。

我们可以将颜色字典与像素颜色进行比较，以确定每个像素的类型。这为我们提供了一个类似于在《推箱子》项目中构建的网格。

## 翻转布局

这里开始变得更有趣了。我们可以获取这个像素网格数据并对其进行操作以创建变化。让我们从翻转网格开始：

*此代码来自 `nodes/experiments/pixels_experiment.gd`*

```
enum flip_axis {
none,
x,
y,
}
func flip_layout(layout: Array[Array], flip := flip_axis.none) -> Array[Array]:
var new_rows := []
for row in layout:
var new_row := []
for cell in row:
if flip == flip_axis.x:
new_row.push_front(cell)
else:
new_row.push_back(cell)
if flip == flip_axis.y:
new_rows.push_front(new_row)
else:
new_rows.push_back(new_row)
return new_rows
```

由于我们将像素存储在多维数组中，翻转就是反转行或每行中单元格的方向。我们可以通过将布局传递给这个新方法来利用这一点：

*此代码来自 `nodes/experiments/pixels-experiment.gd`*

```
func _ready() -> void:
var layout = get_layout()
var flipped_layout = flip_layout(layout, flip_axis.y)
# ...对翻转后的布局进行一些操作
```

这只是对这种网格数据结构可能进行的众多操作之一。在接下来的几章中，我们将看到它对于生成多样化地图是多么有用。

## 结合节点与瓦片地图

我们可以将这一知识与在《推箱子》项目中学到的内容结合起来。我们可以用这个数组来代替手动构建的数组：

```
for row in layout:
for cell in row:
if tiles.has(cell):
_tiles.set_cell(
0, Vector2i(x, y), 0, tiles[cell]
)
if nodes.has(cell):
var new_node = nodes[cell].instantiate()
_nodes.add_child(new_node)
new_node.position = Vector2(x * 64, y * 64)
```

## 总结

在本章中，我们迈出了使用像素艺术设计关卡的第一步。虽然将图像转换为数组并非开创性的技术，但我们可以用有趣的方式操作这些数组。

花点时间思考一下，我们还能对生成的像素艺术网格进行哪些其他类型的操作。你能想到如何旋转布局，或者如何改变单元格的绘制方式以注入一些真实感和随机性吗？

在下一章中，我们将更深入地探讨内容生成的随机性方面，为构建下一个游戏做准备。

