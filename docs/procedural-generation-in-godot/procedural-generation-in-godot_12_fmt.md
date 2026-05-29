# 在生成关卡中导航

到目前为止，我们所有的玩家移动都是通过使用方向键或类似方式进行的。我们还没有创建点击移动系统，或者任何类型的敌人或 NPC（非玩家角色）移动。在此之前，我们需要为寻路建立一个基础。

这将是本章的重点。我们将研究 Godot 如何处理寻路，以及我们如何构建包含玩家必须绕行障碍物的地图。

## 准备工作

让我们在实验项目中创建一个新的实验，命名为 `NavigationExperiment`。按照之前的所有步骤，将这个新实验设置为默认实验。如果需要复习，请参考第 2 章了解如何设置新实验。

然后，重用我们已经使用过的任何瓦片集，创建一个基本的 `TileMap` 和 `TileSet` 组合：

![](img/533934_1_En_8_Figa_HTML.jpg)

场景窗口的截图，列出了文件系统下的选项，其中高亮显示了带有方形瓦片地图的导航实验。

*创建 TileMap*

将 `NavigationExperiment` 的 *Transform* ➤ *Scale* 增加到 `3 × 3`，并更改 *Project Settings* ➤ *Window* 的值，以便图形随窗口调整大小。`640 × 480` 像素似乎是一个不错的窗口大小。如果遇到困难，请参考前一章。

这为我们即将进行的导航工作提供了一个良好的起点。

## 添加基础移动

Godot 提供了一套简洁的工具，帮助我们计算兴趣点之间的可行路径。我们需要添加到实验中的主要工具是 `NavigationRegion2D` 和 `NavigationAgent2D`。代理需要作为玩家精灵的子节点，而区域则可以放置在场景树的任意位置。

添加完成后，我们还需要在代理上启用*回避*功能，使其能够绕过障碍物，并将*最大速度*设置为每秒 `20` 像素：

![](img/533934_1_En_8_Figb_HTML.png)

场景窗口截图，列出了导航实验下的选项，其中高亮显示了导航代理，以及一个方形瓦片地图和一个精灵角色。

*区域与代理*

我将玩家设置为 `Sprite2D`，但你可以使用任何具有位置属性的节点。控制或与这些节点交互的代码如下所示：

*此代码来自* `experiments/navigation_experiment.gd`

```
extends GameExperiment
@onready var _player := $Sprite2d as Sprite2D
@onready var _agent := $Sprite2d/NavigationAgent2d as NavigationAgent2D
@onready var _destination := $Marker2d as Marker2D
func _ready() -> void:
    _agent.velocity_computed.connect(
        func(velocity: Vector2) -> void:
            _player.global_position += velocity
    )
    _agent.set_target_location(_player.global_position)
    await get_tree().create_timer(1.0).timeout
    _agent.set_target_location(_destination.global_position)
func _physics_process(delta: float) -> void:
    var next_location := _agent.get_next_location()
    var next_velocity := next_location - _player.global_position
    _agent.set_velocity(next_velocity)
```

你可以将 `NavigationAgent2D` 视为玩家移动的控制器。它与 `NavigationServer` 通信，以计算出兴趣点之间的合适路径。它还可以将移动或位置信息发送回物体正在移动的场景。

在这种情况下，我们可以监听 `velocity_computed` 信号，并使用它返回的速度在屏幕上移动玩家。为了确保此信号被触发，请在属性检查器面板中勾选*启用回避*复选框。

信号是使用 lambda 函数的绝佳场所，但我们也可以定义具名函数并将其连接到相同的信号上。选择最适合你的方式即可。

我们需要在物理处理过程中调用代理的 `get_next_location` 方法。这会获取路径上玩家需要移动到的下一个位置。同时，它还能让代理检查是否会发生碰撞并调整路径。

要计算新的速度，我们只需获取路径上的下一个位置，然后减去玩家的位置。这就是 `NavigationAgent2D` 计算下一步移动方向所需的速度。

## 为瓦片地图添加导航

要实现点击移动功能，`NavigationRegion2D` 并非必需。它只是最简单的入门方式。如果你愿意，也可以将导航区域数据添加到你的瓦片地图中。

让我们通过将数据添加到瓦片地图来测试一下：

1.  选择瓦片地图，并将*导航可见性模式*更改为*强制显示*。

![](img/533934_1_En_8_Figc_HTML.jpg)

检查器窗口截图，列出了瓦片地图下的选项，其中高亮显示了导航可见性模式和强制显示。

1.  点击*图块集*下拉菜单，向下滚动到*导航* *图层*。

![](img/533934_1_En_8_Figd_HTML.jpg)

检查器窗口截图，列出了瓦片地图下的选项，其中高亮显示了图块集，并选中了方形、大小和导航图层。

1.  点击*添加元素*。

![](img/533934_1_En_8_Fige_HTML.jpg)

图块集对话框截图，列出了导航图层下的选项，并显示了一个数字键盘，范围从 1 到 24。

1.  点击屏幕底部的*图块集*选项卡。

2.  点击画笔图标，选择我们刚刚创建的*导航图层 0*。

![](img/533934_1_En_8_Figf_HTML.jpg)

图块窗口截图，列出了绘制属性下的选项，包括导航图层和右侧具有不同瓦片图案的图块集。

1.  点击你想要设置为可导航的瓦片。

![](img/533934_1_En_8_Figg_HTML.jpg)

绘制属性窗口截图，列出了绘制下的选项，其中高亮显示了一个方形图案。

1.  一旦我们移除 `NavigationRegion2D`，地图应该看起来像这样：

![](img/533934_1_En_8_Figh_HTML.jpg)

场景窗口截图，列出了导航实验下的选项，其中高亮显示了导航区域 2D，以及一个打开的方形瓦片地图和一个精灵角色。

*图块集中的导航数据*

我们甚至不需要更改 `NavigationAgent2D` 的代码来使用这些新的导航数据。我们只需删除 `NavigationRegion2D` 并重新运行游戏即可。玩家角色现在将绕着墙壁移动，而不是穿墙而过。

## 添加障碍节点

仅使用瓦片地图导航属性就能构建完整的游戏，但我们的游戏可能还需要瓦片地图和障碍节点。

最简单的方法是向地图添加更多 `NavigationAgent2D` 节点。玩家角色随后会尝试避开它们，尽管有时路径规划会有点小问题：

![](img/533934_1_En_8_Figi_HTML.jpg)

场景窗口截图，列出了导航实验下的选项，包含一个打开的方形瓦片地图和三个精灵角色。

*使用其他* `NavigationAgent2D` *节点进行避障*

我们可以尝试使用多个 `NavigationRegion2D` 节点来复制相同的导航数据。但要将它们全部直线排列并彼此相邻，会非常麻烦：

![](img/533934_1_En_8_Figj_HTML.jpg)

场景窗口截图，列出了导航实验下的选项，包含一个打开的方形瓦片地图和三个精灵角色。

*节点中的导航数据*

此外，导航仍然存在缺陷。如果我们能使用碰撞多边形来从导航矩形中雕刻出不可导航区域，效果会更好。

在深入研究实现此功能的代码之前，让我们先将障碍物改为带有 `CollisionPolygon2D` 碰撞体的 `Area2D` 节点。我们还应该为墙壁添加另一个 `Area2D` 节点：

![](img/533934_1_En_8_Figk_HTML.jpg)

场景窗口截图，列出了导航实验下的选项，其中高亮显示了一个导航代理和区域，包含一个方形瓦片地图和三个精灵角色。

*为不可导航区域添加碰撞体*

将每个节点添加到一个组中。请使用一个你能记住的名称，并能描述加入该组的目的：

![](img/533934_1_En_8_Figl_HTML.jpg)

节点对话框截图，列出了组下的选项，并提供了管理包含不可导航实体的组的选项。

*将不可导航区域添加到同一组*

现在，我们可以找到这些节点，并使用代码将它们从导航区域中切除：

*代码来自* `experiments/navigation_experiment.gd`

```
@onready var _region := $NavigationRegion2d as NavigationRegion2D
func cut_out_areas() -> void:
    var outlines := []
    for node in get_tree().get_nodes_in_group("non_navigable_entity"):
        var node_outline := PackedVector2Array()
        var node_collider := node.get_node("CollisionPolygon2d") as CollisionPolygon2D
        var node_polygon := node_collider.get_polygon()
        for vertex in node_polygon:
            node_outline.append(node.transform * vertex)
        outlines.append(node_outline)
    for outline in outlines:
        _region.navpoly.add_outline(outline)
    _region.navpoly.make_polygons_from_outlines()
func _ready() -> void:
    cut_out_areas()
# ...
```

当实验加载时，我们现在调用`cut_out_areas()`，它会遍历每个分组节点并将其轮廓添加到一个数组中。

我们将这些轮廓与`_region.navpoly`中的轮廓合并，以便将它们从起始区域多边形中排除。

如果你在游戏中使用这种方法，别忘了调用`make_polygons_from_outlines()`，否则你的导航区域将不会更新。

启用 *调试* ➤ *显示导航* 后，效果如下：

![](img/533934_1_En_8_Figm_HTML.jpg)

实验调试窗口截图，包含一个打开的方形瓦片地图和三个精灵角色。

*从* `NavigationPolygon2D` *中切除轮廓*

不幸的是，虽然`NavigationAgent2D`的移动效果更好，但这种方法存在显著缺点，主要在于轮廓永远不能相互接触。

Godot 有一个令人讨厌的习惯，即忽略重叠的轮廓。你很可能会看到错误 *NavigationPolygon: Convex partition failed!* 如果你为了避免此问题而留下间隙，玩家角色会直接穿过间隙，忽略预定路线。

## 合并多边形

我遇到过的最可靠的解决方案是：

1.  将重叠的多边形分组

2.  将它们合并成单个多边形

3.  将这些多边形作为轮廓添加到导航多边形中

这确实是个艰巨的任务。

让我们先创建一个方法来查找相交的多边形：

*代码来自* `experiments/navigation_experiment.gd`

```
var auto_number = 0
func find_intersections(node, nodes, groups, group_id = null) -> Dictionary:
    var node_collider := node.get_node("CollisionPolygon2d") as CollisionPolygon2D
    var node_polygon := node_collider.get_polygon()
    for other_node in nodes:
        if other_node == node:
            continue
        var other_node_collider := other_node.get_node("CollisionPolygon2d") as CollisionPolygon2D
        var other_node_polygon := other_node_collider.get_polygon()
        var result := Geometry2D.intersect_polygons(node_polygon * node.transform, other_node_polygon * other_node.transform)
        if result.size() > 0:
            if group_id == null:
                group_id = auto_number
                groups[group_id] = []
                groups[group_id].append(node)
                nodes.erase(node)
                auto_number += 1
            groups[group_id].append(other_node)
            nodes.erase(other_node)
    return {
        "nodes": nodes,
        "groups": groups,
    }
```

此方法接受一个参考节点（任何包含`CollisionPolygon2D`的节点）和一个用于比较的节点数组。它会遍历所有可比较的节点，检查是否有任何节点与主题节点相交。

如果发现相交，它会将两个节点都添加到组数组中。如果没有提供`group_id`，它会为主题节点以及与之相交的可比较节点列表中的所有其他节点创建一个新组。

你可以这样理解它的工作方式：

![](img/533934_1_En_8_Fign_HTML.png)

图示展示了节点 1 如何与节点 2 进行比较并移入组 1。在节点 2 从组 1 中移除后，计算剩余分组的递增组 ID 值。

*对相交多边形进行分组*

让我们再添加一个辅助方法，以简化从碰撞多边形获取轮廓的过程：

*代码来自* `experiments/navigation_experiment.gd`

```
func get_outline(node) -> PackedVector2Array:
    var node_outline := PackedVector2Array()
    var node_collider := node.get_node("CollisionPolygon2d") as CollisionPolygon2D
    var node_polygon := node_collider.get_polygon()
    for vertex in node_polygon:
        node_outline.append(node.transform * vertex)
    return node_outline
```

我们之前已经见过这段代码的实际应用，但我们将多次执行相同的操作；因此最好将其提取到这个辅助方法中。

我们可以重构`cut_out_areas()`方法，将相交的多边形组合合并成单个多边形，并将所有生成的轮廓添加到导航多边形中：

*代码来自* `experiments/navigation_experiment.gd`

1.  我们检查可比较节点列表，以创建相交节点的初始分组。

2.  接着，我们检查每个相交组，确保已添加该组中所有重叠的节点。如果跳过此步骤，由于初始可比较节点数组的排序问题，我们可能会遗漏相交节点。

3.  一旦我们有了最终的相交组，我们将每个组的所有多边形合并成一个多边形。

4.  我们将这些多边形添加到导航多边形中，并快速处理所有不相交的多边形。

```gdscript
func cut_out_areas() -> void:
    var nodes := get_tree().get_nodes_in_group("non_navigable_entity")
    var groups := {}
    for node in nodes:
        var result := find_intersections(node, nodes, groups)
        nodes = result.nodes
        groups = result.groups
    for key in groups.keys():
        for node in groups[key]:
            var result := find_intersections(node, nodes, groups, key)
            nodes = result.nodes
            groups = result.groups
    for key in groups.keys():
        var outlines := []
        for node in groups[key]:
            outlines.append(get_outline(node))
        var combined = outlines[0]
        for outline in outlines.slice(1):
            combined = Geometry2D.merge_polygons(combined, outline)[0]
        _region.navpoly.add_outline(combined)
        _region.navpoly.make_polygons_from_outlines()
    for node in nodes:
        _region.navpoly.add_outline(get_outline(node))
        _region.navpoly.make_polygons_from_outlines()
```

所有这些代码组合起来，解决了导航多边形网格中轮廓重叠的问题。生成的网格意味着我们的玩家角色将绕过障碍物进行导航：

![](img/533934_1_En_8_Figo_HTML.jpg)

实验窗口的截图，其中有一个打开的方形瓦片地图，上面有三个精灵角色：牛、骷髅和鸡。

在将多边形添加到`navpoly`之前合并它们

这使我们能够动态创建障碍物，并避免了手动定位`NavigationRegion2D`节点的需要。这无疑是一个实用的技巧。

## 总结

导航是那种易于学习但难以精通的事情之一。一旦你超出了最简单的用例，事情就可能（而且经常会）出错。

幸运的是，我们为用障碍物填充地图的问题找到了一个可靠的解决方案。这对于我们接下来要制作的游戏将非常有用。