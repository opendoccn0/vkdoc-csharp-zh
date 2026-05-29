# 2. 使用节点生成内容

在上一章中，我们讨论了为什么你应该生成内容而不是手动制作。现在是时候进入代码部分了。

在本章中，我们将创建一个新项目来进行实验。接着，我们将通过代码创建节点并随机化它们的行为。

我使用的 Godot 版本可能与你的不同，因为我是在你阅读本文的几个月前编写的。我使用的是 Godot 4 的早期版本，所以只要你使用的是 Godot 4，应该就没问题。你可以在 [Godot 官网](https://godotengine.org/download) 找到安装说明。

## 设置新项目

启动 Godot 4。如果是第一次启动，你会看到一条消息询问是否要导入示例项目。我们忽略它，创建一个空白项目：

![](img/533934_1_En_2_Figa_HTML.jpg)

Godot 引擎页面的截图显示了本地项目选项卡。它有一个标题为“请确认”的弹出窗口，并且高亮显示了打开资源库的选项。

*首次打开 Godot 4*

点击 *取消* ➤ *新建项目* 会弹出一个对话框，询问项目的详细信息：

![](img/533934_1_En_2_Figb_HTML.jpg)

Godot 引擎页面的截图显示了本地项目选项卡。它有一个用于创建新项目的弹出窗口，并且高亮显示了版本控制元数据的选项。

*创建一个新项目*

这里我们不需要做太多更改。给你的项目起个名字，并将版本控制元数据设置为 *无*。你选择的任何渲染引擎都适用于本项目。

版本控制是个好东西，但这不在本书的讨论范围内。如果你熟悉 Git，可以随意使用。我不会详细介绍它的工作原理或如何设置。

点击 *创建并编辑* 将进入默认编辑器视图。在开始新游戏时，我通常会做以下几件事来打下一个坚实的基础：

-   首先创建一个基础屏幕场景，使用 `MarginContainer` 作为主节点。

-   继承这个场景来创建各种屏幕，包括一个用于游戏运行的屏幕。

-   将自动创建的配置文件和图标移动到代表其类型的文件夹中。

以下是该屏幕场景的样子：

![](img/533934_1_En_2_Figc_HTML.png)

Godot 引擎屏幕页面的截图高亮显示了场景和文件系统选项卡。中间面板有几行屏幕代码。右侧选择了检查器选项卡。

*创建基础屏幕场景*

我为类名添加了前缀，这样就不会有与内置类名冲突的风险。这种情况很少发生，但前缀可以完全避免这个问题。

如果我们切换到 2D 编辑器选项卡，可以选择 `MarginContainer` 节点并将其展开以填充所有可用的屏幕空间。这意味着我们所有的屏幕都将填满可用的屏幕空间。

![](img/533934_1_En_2_Figd_HTML.jpg)

屏幕输出页面的截图。它有一个矩形框，右上角有锚点预设选项。

*展开 `MarginContainer` 节点*

由于这个类有名称，我们可以在代码中继承它，而无需指定文件的路径。让我展示一下 `GameScreen` 的子类是什么样子：

![](img/533934_1_En_2_Fige_HTML.png)

游戏屏幕的截图选择了场景和文件系统选项卡。中间面板有几行游戏屏幕的代码。右侧选择了检查器选项卡。

*扩展一个类*

我建议花些时间浏览编辑器设置，将其配置成你喜欢的使用方式。我有时会增大编辑器界面的大小，但你可以选择你觉得自然的方式。

要到达这一步，我选择了 *场景* ➤ *新建继承场景* 菜单选项，并选择了我创建的 `screen.tscn` 文件作为父场景。在选择并重命名 Screen 节点后，我去了 *脚本* ➤ *新建脚本*。这会显示以下对话框：

![](img/533934_1_En_2_Figf_HTML.png)

截图显示了场景和文件系统选项卡。中间面板有一个用于附加节点脚本的弹出窗口，其中包含继承选项。右侧选择了脚本选项为 `screen.gd`。

*创建一个新脚本*

我们在给 Screen 节点附加脚本时见过这个对话框。这次，我们应该将显示 `MarginContainer` 的地方改为 `GameScreen`。点击 *创建* 将生成新脚本。你应该会在屏幕左侧的文件资源管理器中看到这两个文件（`play_screen.tscn` 和 `play_screen.gd`）。

我喜欢使用 `MarginContainer` 作为主节点，因为一些移动设备有摄像头凹槽。这要求我们调整游戏大小，使其不会被凹槽遮挡。我们可以在游戏启动后编写代码，让 `MarginContainer` 添加内边距。

当你点击屏幕右上角的播放按钮时，Godot 会要求你设置一个默认场景。选择 PlayScreen 作为默认场景：

![](img/533934_1_En_2_Figg_HTML.png)

截图显示了场景和文件系统选项卡。中间面板有一个用于游戏屏幕的弹出窗口，标题为“请确认”，并有一个选择当前的选项。右侧是检查器选项卡。

*配置默认场景*

## 加载实验

我们将使用一个实验项目来编写大部分代码。我们需要一种方法，在开发过程中加载不同的实验。实现这一目标的一种方法是将每个实验放入一个 `Node2D` 节点中，并将其居中于播放屏幕。

让我们向 `MarginContainer` 添加一个 `CenterContainer` 和 `Control`：

![](img/533934_1_En_2_Figh_HTML.png)

截图显示了场景、锚点、文件系统和播放屏幕的选项卡。中间面板显示了播放屏幕的输出图像。右侧是检查器以及锚点和控件选项的选项卡。

*在播放屏幕中居中实验*

现在，我们可以从基础的 `GameExperiment` 开始，将每个实验制作成一个 `Node2D` 场景：

![](img/533934_1_En_2_Figi_HTML.png)

截图显示了场景、实验、文件系统和实验的选项卡。中间面板有几行实验代码。右侧是检查器的选项卡。

*创建 `GameExperiment` 类*

我们可以扩展这个类用于我们的第一个实验，该实验将涉及随机化节点。我们可以将其命名为 `NodesExperiment`：

![](img/533934_1_En_2_Figj_HTML.png)

截图显示了场景、项目、文件系统和节点实验的选项卡。中间面板有几行节点实验代码。右侧有项目、网格容器、控件、画布项和节点的选项。

*创建 `NodesExperiment` 类*

我还创建了一个 `200 × 200` 的 `ColorRect` 背景和一个 `200 × 200` 的 `GridContainer`，我们将在其中创建 25 个子节点。我们应该将 `GridContainer` 节点设置为 `5` 列。

`Node2D` 实验节点将位于 `Anchor` 节点的中心，因此我们应该将背景和网格的大小设置为 `-100 × -100`。

有几种方法可以将此实验引入 `PlayScreen`：

- `load("res://nodes/experiments/nodes-experiment.gd")`

- `preload("res://nodes/experiments/nodes-experiment.gd")`

但这两种方法都存在一个恼人的问题。实际上，这与我们试图通过自定义类名避免的问题相同。当文件移动时，这些字符串不会更新。

引用其他节点最安全的方式是通过类名或导出变量。我的意思是：

*以下代码来自* `nodes/screens/play_screen.gd`

```
extends GameScreen
@export var experiment_scene : PackedScene
@onready var _anchor := $Center/Anchor
func _ready() -> void:
    var experiment = experiment_scene.instantiate()
    _anchor.add_child(experiment)
```

Godot 4 使用 `@export` 和 `@onready` 来提示这些变量需要特殊处理：

- `@export` 变量可通过属性检查器使用。

- `@onready` 变量在父节点就绪后解析。

`instantiate` 方法创建实验场景的新实例，以便我们可以将其添加到场景中。

`_anchor` 以下划线开头，因为我想提示它对此脚本是私有的。下划线不影响功能。这是 Python 和 GDScript 编程语言中流行的模式。

当你返回可视化编辑器并选择 `PlayScreen` 时，你应该会在屏幕右侧看到该变量。我们将此区域称为属性检查器：

![](img/533934_1_En_2_Figk_HTML.jpg)

截图显示了检查器的选项卡以及播放屏幕、筛选属性、播放屏幕 g d 和实验场景的选项。

*查找导出的变量*

点击 *Empty* 将显示几种选择实验的方法。我们可以将 `NodesExperiment` 场景拖到下拉菜单上，它会链接它们；但这在大型项目中可能不实用。更好的选择是点击 *Empty* ➤ *Quick Load*。

这将显示一个可搜索的 `PackedScene` 节点列表供选择：

![](img/533934_1_En_2_Figl_HTML.png)


截图显示了场景、播放屏幕和文件系统的选项卡。中间面板有一个用于资源和选项、搜索和匹配的弹出窗口。右侧有播放屏幕 g d、控件、画布项和节点的选项。

*从可搜索列表中选择 `NodesExperiment` 场景*

选择并保存后，你可以点击播放按钮，并在游戏启动时看到实验：

![](img/533934_1_En_2_Figm_HTML.jpg)

实验页面的截图显示了一个深色方块。

*启动实验*

这是一个很好的、可重用的系统，用于打包和加载我们未来的实验。我们还将进行另外八个实验；因此，我们肯定会从这个系统中获得很多好处。

## 通过脚本创建节点

让我们创建一个新场景，我们将随机化其行为。你可以将其想象为游戏环境的一部分，一个装饰物，比如一棵树或一块石头。我们将保持简单，使用一个 `ColorRect`：

![](img/533934_1_En_2_Fign_HTML.png)

截图显示了场景、文件系统和播放屏幕 dot t s c n 的选项卡。中间面板显示了 doodad 的输出图像。右侧是检查器的选项卡。

*创建 doodad 类*

`ColorRect` 是一个很好的节点类型选择，因为实验会将其显示在 `GridContainer` 中。除非你也打算以类似方式显示它们，否则并非所有装饰物都需要这样做。

将 *Layout* ➤ *Transform* ➤ *Size* 设置为 `40 × 40`，并将 *Layout* ➤ *Container Sizing* 设置为 `expand × expand`。然后，我们需要以类似于实验的方式“导入”它：

*以下代码来自* `nodes/experiments/nodes_experiments.gd`

```
extends GameExperiment
@export var doodad_scene : PackedScene
@onready var _items := $Items
func _ready() -> void:
for i in range(25):
var doodad = doodad_scene.instantiate()
_items.add_child(doodad)
```

现在，运行游戏时，我们应该会看到一个由 `Doodad` 类组成的网格：

![](img/533934_1_En_2_Figo_HTML.jpg)

实验页面的截图显示了一个 5x5 的网格图案。

*测试网格渲染*

如果你为装饰物使用 `Sprite2D`，你可以将 `GridContainer` 替换为 `position` 或 `global_position` 属性。我们将在后续章节中介绍这一点。目前，更重要的是讨论如何向这个 `Doodad` 类添加随机化。

## 随机化行为

我们可以使用几种随机化类型：

- 有种子 – 使用固定种子的生成

- 无种子 – 基于随机种子的生成

两者都是一种有种子生成，但区别在于我们是否想要知道并控制种子。目前，我们不会控制种子。我们将在第 6 章开始这样做。

让我们在 `Doodad` 类上创建一个脚本，并随机化 `ColorRect` 的颜色：

*以下代码来自* `nodes/experiments/nodes_experiment/doodad.gd`

```
extends ColorRect
func _ready() -> void:
color = Color(
randf_range(0.0, 1.0),
randf_range(0.0, 1.0),
randf_range(0.0, 1.0)
)
```

Godot 4 会自动调用 `randomize` 函数，因此我们无需自己调用。此函数为内置随机数生成器设置种子，因此它不会输出可预测的值。

`randf_range(min, max)` 函数返回介于最小值和最大值之间的随机浮点值。

有许多 `rand*` 函数可供选择：

- `randf`

- `randf_range`

- `randi`

- `randi_range`

- `randfn`

`randf` 函数是 `randf_range(0.0, 1.0)` 的简写。`randi_range(min, max)` 函数是 `randi() % 100` 的简写，其中 `min` 为 `0`，`max` 为 `99`。如果觉得太多，别担心。我们主要会处理整数；并且我们会看到大量有助于理清思路的示例。

## 用随机化创造真实感

我们可以随机化方块的颜色，但如何运用这一知识实现更有价值的功能呢？假设我们想让方块变成绿色（代表树木）、棕色（代表岩石）或透明色。我们可以使用 `randf*` 或 `randi*` 生成一个数字，然后根据这个数字执行不同的操作。

代码示例如下：

*以下代码来自* `nodes/experiments/nodes_experiment/doodad.gd`

```
extends ColorRect
func _ready() -> void:
var number = randf()
if number > 0.9:
color = Color.DARK_GREEN
elif number > 0.7:
color = Color.SADDLE_BROWN
else:
color = Color.TRANSPARENT
```

我们首先生成一个介于 `0.0` 和 `1.0` 之间的随机数，然后进行条件判断：只有当数值大于 `0.9` 时，才将 `ColorRect` 设为绿色。这意味着 `ColorRect` 变为绿色的概率是十分之一。如果这个十分之一的概率没有命中，那么它还有十分之三的概率变为棕色。

![](img/533934_1_En_2_Figp_HTML.jpg)

实验页面的截图中，一个方块内包含几个橙色和绿色的方块。

*通过随机化生成树木和岩石*

我们可以对这个逻辑进行微调，但本书后续所有节点随机化的核心思路都将保持一致。

## 本章小结

在本章中，我们学习了如何在 Godot 4 中创建新节点并随机化数值。我们建立了一个新项目，并介绍了我通常推荐的一些项目代码结构规范。

请花些时间尝试使用 `rand` 系列函数，看看能否掌握如何为随机值设置不同的阈值。

尝试使用 `Sprite` 节点，并在适当的时候显示或隐藏它们。

在下一章中，我们将结合图块集进一步运用这些技巧。
