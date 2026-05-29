# 11. 路径与路径跟随器

我们已经讨论了通过键盘和鼠标输入控制玩家移动。根据游戏类型的不同，这种控制方式可能赋予玩家过多的自由度。如果我们想制作更具"轨道式"体验的游戏该怎么办？

在本章中，我们将深入探讨基于路径的移动机制。我们将创建一个基础的路径跟随器，然后进一步实现更复杂的链式路径系统。

## 定义路径

让我们创建一个名为`PathsExperiment`的新实验，并将其设置为`PlayScreen`加载的实验场景。我们将为其添加一个`Path2D`节点、一个`PathFollow2D`节点，以及一个用于可视化的`ColorRect`节点：

![](img/533934_1_En_11_Figa_HTML.jpg)

场景页面截图显示已选中 `Path2D` 选项。右侧显示路径实验的输出图像。

*设置路径跟随*

绘制路径的方式与绘制碰撞多边形相同。选中`Path2D`节点，点击*添加点*按钮即可开始绘制路径点。

如果你将`PathFollow2D`节点创建为`Path2D`节点的子节点之外的位置，就会看到错误提示。这是因为`PathFollow2D`节点只能作为`Path2D`节点的子节点工作。

`PathFollow2D`节点具有*进度*属性，表示跟随器沿路径移动的距离。该值从零开始，随着数值增加，你会看到跟随器沿路径移动。

它们还有一个*进度比例*属性，表示沿路径移动的距离，但数值范围在`0`到`1`之间。当你调整其中一个滑块时，另一个滑块会同步变化。

可以想象，我们可以对进度值进行补间动画处理。

## 沿路径移动

假设我们希望允许玩家点击路径附近的某个位置，然后让玩家角色移动到路径上最近的点。

要实现这一点，我们首先需要计算出最近的点。我们需要能够判断是"向前"还是"向后"沿路径移动。然后，我们可以对移动过程进行动画处理，直到玩家角色到达路径点附近。

让我们先解决第一个问题：

*代码来自* `experiments/paths_experiment.gd`

```
extends GameExperiment
@onready var _path := %Path2d as Path2D
var debug_points := []
func _unhandled_input(event: InputEvent) -> void:
    if event is InputEventMouseButton:
        if event.is_pressed():
            var nearest_point = get_nearest_point(event.position)
            debug_points.append(nearest_point)
            await get_tree().create_timer(5.0).timeout
            debug_points.erase(nearest_point)
func _process(delta: float) -> void:
    queue_redraw()
func get_nearest_point(target : Vector2) -> Vector2:
    return _path.curve.get_closest_point(target)
func _draw() -> void:
    for point in debug_points:
        draw_circle(point - global_position, 10, Color.BLACK)
```

我选择在路径最近点处绘制黑色小圆点。当玩家点击游戏屏幕时，我们会遍历路径上的所有点。这些点并非我们绘制路径时使用的原始点，而是计算出的中间插值点。

注意，我们对`Path2D`和`PathFollow2D`节点使用了**场景唯一名称**。

我们将这些点添加到数组中，并在五秒延迟后将其移除。通过添加`_process`和`_draw`方法，我们可以绘制这些圆点。绘制画布每帧都会被清除，因此我们无需手动处理。`queue_redraw()`是一个内置函数，它会强制 Godot 调用`_draw`方法，从而使我们的圆点显示出来。

效果相当令人满意：

![](img/533934_1_En_11_Figb_HTML.jpg)

实验页面截图显示几个黑色圆点、一条锯齿状线条和一个方形框。

*在点击位置最近的路径点上绘制圆点*

圆点位置略有偏移，但这与坐标变换有关，并非大问题。既然我们已经能够获取并可视化最近点，接下来就可以向该点移动了。让我们定义一个速度变量，并将移动代码放入`_process`方法中：

*代码来自* `experiments/paths_experiment.gd`

```
extends GameExperiment
@onready var _path := %Path2d as Path2D
@onready var _path_follow := %PathFollow2d as PathFollow2D
var debug_points := []
var nearest_point : Vector2
var speed := 200
func _unhandled_input(event: InputEvent) -> void:
    if event is InputEventMouseButton:
        if event.is_pressed():
            var point = get_nearest_point(event.position)
            nearest_point = point
            debug_points.append(point)
            await get_tree().create_timer(5.0).timeout
            debug_points.erase(point)
func move_to_point(target : Vector2, delta : float) -> void:
    var points := _path.curve.get_baked_points()
    var target_i : int
    var current_i : int
    for i in range(points.size()):
        if points[i].distance_to(target) < 5:
            target_i = i
        if points[i].distance_to(_path_follow.global_position) < 5:
            current_i = i
    if target_i > current_i:
        _path_follow.progress += speed * delta
    elif target_i < current_i:
        _path_follow.progress -= speed * delta
func get_nearest_point(target : Vector2) -> Vector2:
    return _path.curve.get_closest_point(target)
func _process(delta: float) -> void:
    queue_redraw()
    move_to_point(nearest_point, delta)
func _draw() -> void:
    for point in debug_points:
        draw_circle(point - global_position, 10, Color.BLACK)
```

主要变化是添加了`move_to_point`方法，该方法使用最新的`nearest_point`作为移动目标。我们遍历路径上的所有点，直到找到：

1.  当前跟随器的点索引

2.  目标点的索引

知道这些信息后，我们就可以判断跟随器需要向前还是向后移动。然后，通过`delta`和`speed`来增加或减少跟随器的偏移量。

启动游戏并点击各处。看到跟随器在保持沿路径移动的同时，尽可能接近你点击的位置，效果非常棒。

## 在路径间移动

沿着单一路径移动已经很酷了，但我想更进一步。想象一下，我们想要用许多不同的路径来构建地图。为了让跟随者能够在整个关卡中移动，我们需要允许他们在不同路径之间切换。

![](img/533934_1_En_11_Figc_HTML.png)

*沿多条路径移动*

在这种情况下，我们需要能够将路径链接在一起，并决定何时切换到新路径。将它们链接在一起的最简单方法是创建一个 `Path2D` 子类，该子类具有一个用于存储“已连接路径”的属性：

![](img/533934_1_En_11_Figd_HTML.jpg)

*Path2D 子类*

我们可以用这个子类替换现有的 `Path2D` 节点，并再添加几个。它们有一个新的 *已连接路径* 属性，我们可以用它来创建它们之间的关联。如果你在绘制每个 `ConnectedPath2D` 节点的独立路径时遇到困难，请移除所有点，并使每个 `ConnectedPath2D` 的 *曲线* 属性保持唯一。

![](img/533934_1_En_11_Fige_HTML.png)

*连接路径*

现在，我们的代码需要更改。更简单的方法是删除 `experiments/paths_experiment.gd` 中的所有代码并重新开始。

1.  我们不再需要寻找单条已知路径上的最近点，而是需要寻找最近路径上的最近点。

我们可以计算要走哪些路径，以及沿着这些路径走多远才能到达那个点。

让我们添加一个方法来解决第一个任务：

*此代码来自* `experiments/paths_experiment.gd`

```
extends GameExperiment
func get_nearest_path(target : Vector2) -> ConnectedPath2D:
    var nearest : ConnectedPath2D
    var distance : float
    for node in get_children():
        if not node is ConnectedPath2D:
            continue
        var point = node.curve.get_closest_point(target)
        var point_distance = point.distance_to(target)
        if not distance or point_distance < distance:
            nearest = node
            distance = point_distance
    return nearest
```

这个新方法会遍历场景中所有的 `ConnectedPath2D` 节点，并找到其曲线上最接近点击点的节点。这给了我们想要到达的目标路径，因此我们需要找出一种方法来到达那条路径。

接下来，我们需要找到一系列点，这些点将引导 `PathFollow2D` 节点从其当前所在的路径移动到最接近点击目标的路径。

这分几个步骤进行：

1.  我们遍历起始路径的 `connected_paths` 集合中的每一个。

2.  如果其中一个是终点（我们就在想要到达的路径旁边），那么我们就获取起点和终点之间的坐标。

3.  如果不是，我们将起点和终点节点添加到序列数组中，使它们成为 `PathFollow2D` 节点将要经过的旅程的一部分。

4.  对于每个序列（如果起始路径连接了多条其他路径，则可能已经有多个序列），我们获取最后一个元素并遍历其连接的路径。

5.  如果我们得到的连接已经是我们正在检查的序列的一部分，则忽略它。这是为了防止我们走回头路。

6.  我们继续这个过程，直到找到最接近我们目标的路径。

*此代码来自* `experiments/paths_experiment.gd`

```
func get_waypoints(start : ConnectedPath2D, end : ConnectedPath2D) -> Array:
    var sequences := []
    for connected in start.connected_paths.map(func(p): return start.get_node(p)):
        var pair = [
            start,
            connected,
        ]
        if connected == end:
            return add_coordinates_to_waypoints(pair)
        sequences.push_back(pair)
    while sequences.size() > 0:
        var sequence = sequences.pop_front()
        var last = sequence[sequence.size() - 1]
        for connected in last.connected_paths.map(func(p): return last.get_node(p)):
            if sequence.has(connected):
                continue
            var appended = sequence + [connected]
            if connected == end:
                return add_coordinates_to_waypoints(appended)
            sequences.push_back(appended)
    return []
```

`add_coordinates_to_waypoints` 为每个路径点（即旅程中的每一步）添加元数据：

*此代码来自* `experiments/paths_experiment.gd`

```
func add_coordinates_to_waypoints(route: Array) -> Array:
    var entries := {}
    for path in get_children().filter(func(node): return node is ConnectedPath2D):
        for connected in path.connected_paths.map(func(connected): return path.get_node(connected)):
            var nearest_path_point : Vector2
            var nearest_connected_point : Vector2
            var nearest_distance : float
            for path_point in path.curve.get_baked_points():
                for connected_point in connected.curve.get_baked_points():
                    var distance = path_point.distance_to(connected_point)
                    if not nearest_distance or distance < nearest_distance:
                        nearest_path_point = path_point
                        nearest_connected_point = connected_point
                        nearest_distance = distance
            var key = str(path.get_instance_id()) + "-" + str(connected.get_instance_id())
            entries[key] = {
                enter: nearest_connected_point,
                leave: nearest_path_point,
            }
    var new_waypoints := []
    for i in route.size():
        var current = route[i]
        var waypoint = {
            path: current,
            enter: null,
            leave: null,
        }
        if i > 0:
            var previous = route[i - 1]
            var key = str(previous.get_instance_id()) + "-" + str(current.get_instance_id())
            new_waypoints[i - 1].leave = entries[key].leave
            waypoint.enter = entries[key].enter
        new_waypoints.push_back(waypoint)
    return new_waypoints
```

这段代码创建了四个循环来生成一个查找表，其中包含每个方向的所有最近连接点。`entries` 将包含类似以下的数据：

-   `"path1-path2": { enter: Vector2(1, 1), leave : Vector2(1, 2) }`

-   `"path1-path3": { enter: Vector2(3, 1), leave : Vector2(3, 2) }`

-   `"path2-path1": { enter: Vector2(1, 2), leave : Vector2(1, 1) }`

-   `"path3-path1": { enter: Vector2(3, 2), leave : Vector2(3, 1) }`

`leave` 是跟随者离开当前路径的位置，`enter` 是它进入新路径的位置。我们可以利用这些信息，通过路径间的跳跃，规划出从跟随者当前位置到目标位置的路线。

这将一个简单的步骤数组转换为一个指令数组：

1.  从当前路径 1 开始

2.  移动到路径 1 上的位置 x

3.  连接到路径 2

4.  移动到路径 2 上的位置 y

5.  连接到路径 3

6.  依此类推

剩下要做的就是创建一个新的 `move_to_point` 方法，以便它移动到最接近上次点击的点（如果我们在正确的路径上），或者移动到出口并退出当前路径：

*此代码来自* `experiments/paths_experiment.gd`

```gdscript
@onready var _path_follow := %PathFollow2d as PathFollow2D
var nearest_path: ConnectedPath2D
var nearest_point: Vector2
var waypoints: Array
var speed := 200
func _unhandled_input(event: InputEvent) -> void:
    if event is InputEventMouseButton:
        if event.is_pressed():
            nearest_path = get_nearest_path(get_local_mouse_position())
            nearest_point = get_nearest_point(nearest_path, get_local_mouse_position())
            waypoints = get_waypoints(_path_follow.get_parent(), nearest_path)
func get_nearest_point(nearest_path: ConnectedPath2D, target : Vector2) -> Vector2:
    return nearest_path.curve.get_closest_point(target)
func _process(delta: float) -> void:
    move_to_point(delta)
func move_to_point(delta : float) -> void:
    var current_path = _path_follow.get_parent()
    var target_i : int
    var current_i : int
    var points = current_path.curve.get_baked_points()
    var target : Vector2
    if waypoints.size()  3:
        if target_i  0 and current_path != waypoints.back().node:
            for i in waypoints.size():
                if waypoints[i].node == current_path:
                    var next_path = waypoints[i + 1].node
                    current_path.remove_child(_path_follow)
                    next_path.add_child(_path_follow)
                    move_to_offset_position(waypoints[i + 1].enter)
func move_to_offset_position(target : Vector2) -> void:
    while target.distance_to(_path_follow.position) > 5:
        _path_follow.progress -= 1
```

如前所述，如果我们处于正确的路径上，那么目标位置就是距离点击点最近的曲线点。如果不是，我们实际上需要朝着离开当前路径并进入下一条路径的位置移动。

当跟随者足够接近以退出当前路径时，我们将其切换到新路径，并调整其进度，直到它接近可以进入新路径的位置。

## 总结

在本章中，我们深入探讨了如何设置 `Path2D` 节点及其配套的 `PathFollow2D` 节点。我们探索了如何让跟随者在单一路径上以及路径之间进行动画移动。

这可能看起来费了不少功夫却收效甚微，但对于我们将在本书结尾构建的那种游戏来说，这是一个有用的技巧。后续会详细介绍。