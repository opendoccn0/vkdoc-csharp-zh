# 9. 生成地图中的集合节点

我不知道你是否注意到，我们所有的像素艺术到关卡转换代码，都是将单个像素转换为单个瓦片或节点。我们还没有将相同颜色的像素簇转换为一个单一的复杂节点。

这就是我们本章要解决的问题。这个技巧对于我们接下来要制作的游戏会非常有用。我想先花点时间讨论一下实现这一目标所需的不同方法和技能。

## 回顾

你还记得我们用来从像素艺术绘制节点的代码吗？

*这段代码来自第* 5*章。*

```gdscript
for row in layout:
    for cell in row:
        if tiles.has(cell):
            _tiles.set_cell(0, Vector2i(x, y), 0, tiles[cell])
        if nodes.has(cell):
            var new_node = nodes[cell].instantiate()
            _nodes.add_child(new_node)
            new_node.position = Vector2(x * 16, y * 16)
```

这段代码展示了布局图像中的像素与它们在地图中表示的节点或瓦片之间的一对一关系。我希望我们能进一步发展这个想法。

让我们创建一个新的实验。我们将其命名为 `CollectiveNodesExperiment`。请确保将其设置为在 `PlayScreen` 上加载的实验。

为此，我们将添加几个用于宽度和高度的 `OptionButton` 节点。我们可以使用 `LineEdit` 节点，但这会允许无效输入。我认为坚持使用更安全的允许值列表会更好：

![](img/533934_1_En_9_Figa_HTML.jpg)

左侧场景窗口的截图，整个集合节点实验在一个框内被高亮显示。右侧是集合节点实验窗口，其中包含宽度和高度选项。

*为我们的实验创建 UI*

我已经为 `HBoxContainer`、`VBoxContainer` 和 `ColorRect` 节点设置了最小宽度。作为 `Node2D` 的子节点，它们无法自行确定大小，因此初始宽度和高度为 0px。

我已经为 `OptionButton` 节点添加了以下单位，但如果你愿意，也可以添加不同的单位：

- 1 单位
- 2 单位
- 3 单位

你可以将这些值理解为与我们所依据的任何像素艺术图像的像素相关。我们实际上并不会将这些值附加到图像上，但你现在应该已经很熟悉它是如何工作的了。

当这两个 `OptionButton` 节点中的任何一个发生变化时，我们可以调用一个渲染方法，该方法可以切换可见的节点：

*这段代码来自* `experiments/collective_nodes_experiment.gd`

```gdscript
extends GameExperiment
var width := 1
var height := 1
func _ready() -> void:
    render()
func _on_width_option_button_item_selected(index: int) -> void:
    width = index + 1
    render()
func _on_height_option_button_item_selected(index: int) -> void:
    height = index + 1
    render()
func render() -> void:
    print(str(width) + " 宽, " + str(height) + " 高")
```

别忘了将这些方法连接到它们各自的节点：

![](img/533934_1_En_9_Figb_HTML.jpg)

节点窗口的截图。高度选项按钮项下的函数在选项按钮中被高亮显示。

*连接 `OptionButton` 信号*

现在，当任何一个 `OptionButton` 节点发生变化时，我们应该会看到一条描述预期宽度和高度的调试消息。

## 选择合适的节点

像这样的节点的基本思想是，我们希望根据节点应有的高度和宽度来显示或隐藏精灵和碰撞体。实际上，我们会有许多可能的变体，但只显示符合目标尺寸的那一个。

让我们创建一些变体：

![](img/533934_1_En_9_Figc_HTML.jpg)

场景窗口的截图。在 `ColorRect` 节点下提到了各种瓦片地图。

*瓦片地图变体*

我选择的配置是一组嵌套在 `ColorRect` 节点下方的 `Node2D` 节点。每个节点都包含与其父节点名称匹配的可能变体。

因此，`1x3` 节点下的 `TileMap` 节点都是一单位宽、三单位高。它们可能有不同的视觉风格和碰撞体；但它们都符合其父节点 `Node2D` 所规定的大小。

我们可以通过组合目标 `Node2D` 的名称来从中进行选择：

*这段代码来自* `experiments/collective_nodes_experiment.gd`

```gdscript
@onready var _color_rect := $HBoxContainer/ColorRect as ColorRect
func render() -> void:
    for group in _color_rect.get_children():
        for child in (group as Node2D).get_children():
            (child as TileMap).visible = false
    var intended_name := str(width) + "x" + str(height)
    var intended_node := _color_rect.get_node(intended_name)
    var index = randi() % intended_node.get_child_count()
    (intended_node.get_child(index) as TileMap).visible = true
```

我们可以通过多种不同的方式实现这一点：

1.  为每个 `TileMap` 赋予一个组合名称的组，例如 `tile_1x1`，并找到同一组内的所有节点以供选择。
2.  将所有 `TileMap` 节点添加到一个导出的节点路径数组中。

归根结底，我们是在目标宽度和高度的约束下实现一定程度的随机化。

这将使我们能够告诉一个“房屋”节点我们想要它有多宽多高。它将基于我们像素艺术布局图像中的像素簇拥有一个固定的大小，但仍然具有一定程度的随机性。

我们也不必局限于使用 `TileMap` 节点。我们花了同样多的时间来学习节点和碰撞体，以便我们可以显示或隐藏节点树。你可以选择你喜欢的方法，或者混合搭配。

## 总结

我希望这个简短的章节能让你在深入重制另一个游戏之前，稍微换换脑子。

在下一章中，我们将使用导航和集合节点来制作比“弹跳汽车”更复杂的东西。

如果你想要更多挑战，可以尝试修改第 4、5 或 7 章中的绘制代码，以处理像素簇。我们将在下一章中看到这段代码的样子，所以如果你不能立即弄明白，也不必担心。



