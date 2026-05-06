# 创建种子系统

回顾第 2 章，我们了解到随机化在游戏开发中有两种形式。第一种也是最常见的是我们不显式控制所用种子的随机化。我们在那一章中就是用这种方法来随机化节点的行为。

第二种随机化形式是我们知道种子是什么，并且可以在一定程度上控制它。《我的世界》就是一个很好的例子，因为每个关卡开始时都有一个输入框，你可以在其中指定一个种子。

种子系统可能有点令人困惑，但它是一种让随机化算法从一个不可预测的点开始运行的方法。这是因为大多数随机化并非真正的随机，而是伪随机。

计算机无法在没有观察外部刺激的情况下生成随机数；因此，它们提供了一种可预测的随机化进程。

想象一个无限的随机数序列。种子就是一种从序列中的某个点开始并继续下去的方法：

![](img/533934_1_En_6_Figa_HTML.jpg)

种子随机化的示意图。除了种子（90）和下一个随机数（31）之外，还提到了无限可预测的随机数。

*种子随机化*

如果我们选择不同的种子，那么起始点就不同，因此随机数序列也会不同。如果使用相同算法的其他人选择了种子 90，他们将得到相同的数字序列。

《我的世界》会根据日期、时间以及计算机硬件和配置的详细信息等细节来随机选择一个种子。

然后，这个种子被用作伪随机数生成的起点，从而创建出一个看似完全随机的世界。



## 新实验

随着我们实际运用这些概念，我们将对它们更加熟悉。让我们创建一个新实验，研究伪随机化的效果，并设计一种方法来生成和改变起始种子。

我们将其命名为 `SeedExperiment`。可以添加以下组件树，以便编辑种子值并查看使用该种子生成的随机数样本：

![](img/533934_1_En_6_Figb_HTML.jpg)

场景窗口的截图，其中选中了种子实验选项。该选项会打开种子实验窗口，窗口中显示了生成的随机数。

**设置** `SeedExperiment`

你可以根据需要将这些 UI 控件设置得很小或很大。我们无法将它们锚定到屏幕上，因为它们的父节点是 `Node2D`，没有隐式大小。我们可以设置几个方法，用于选取新的随机数并更新随机数样本（标签）：

*以下代码来自* `nodes/experiments/seed_experiment.gd`

```
extends GameExperiment
@onready var _line_edit := $VBoxContainer/HBoxContainer/LineEdit as LineEdit
@onready var _grid_container := $VBoxContainer/GridContainer as GridContainer
func pick_random_number() -> void:
_line_edit.text = str(randi() % 100)
func update_random_sample() -> void:
var generator = RandomNumberGenerator.new()
generator.seed = _line_edit.text.to_int()
for child in _grid_container.get_children():
child.text = str(generator.randi() % 100)
```

这里我们可以看到两种常见的随机化形式。第一种在 `pick_random_number` 中，我们没有定义起始种子。游戏启动时，`randomize()` 函数会被自动调用。这与 Minecraft 生成种子的方式非常相似，随后玩家可以编辑该种子。

第二种随机化发生在 `update_random_sample` 中，我们为 `RandomNumberGenerator` 定义了种子，使其从可预测的点开始。

我们可以通过向 `LineEdit` 和 `Button` 添加一些信号来将这些方法串联起来，同时还可以让随机化过程在加载时执行一次：

*以下代码来自* `nodes/experiments/seed_experiment.gd`

```
func _ready() -> void:
refresh()
func refresh() -> void:
pick_random_number()
update_random_sample()
func _on_button_pressed() -> void:
refresh()
func _on_line_edit_text_changed(_new_text: String) -> void:
update_random_sample()
```

实验启动时，它会用 `0` 到 `99` 之间的随机数更新 `LineEdit`。这个随机数被用作种子来更新所有标签。

多次按下 *randomize* 按钮，查看不同的样本。然后，编辑 `LineEdit` 的值，在两个已知种子之间来回切换。你会发现，每次输入相同的种子数字时，都会出现相同的随机数样本集。

这就是种子随机化的威力。即使在一个随机系统中，如果你的朋友使用与你相同的种子，你们也能共享相同的体验。

## 生成更易记的种子

随机数字或随机字符序列很难记住。随机数生成器倾向于使用更长的种子，以使种子更难被猜测。

既然可以用两三个单词这样更简单的方式向玩家展示，为什么还要强迫他们记住一串数字呢？单词更容易记忆。

在 Google 或 GitHub 上搜索文本格式的单词列表文件。我使用的文件大约 23KB。我忘了具体在哪里找到的，但几年前我把它用在了自己制作的一款游戏中。

找到后，将其放入实验项目中，以便加载到当前实验。然后，我们可以使用如下代码加载所有单词，并允许为种子选择所需数量的单词：

![](img/533934_1_En_6_Figc_HTML.jpg)

文件系统窗口的截图。资源文件夹中的 objects.txt 文件被高亮显示。

**下载单词文件**

*以下代码来自* `nodes/experiments/seed_experiment.gd`

```
func get_words(generator : RandomNumberGenerator, number : int = 3) -> PackedStringArray:
var words := get_all_words()
var size := words.size()
var chosen := []
for i in range(3):
chosen.append(words[generator.randi() % size])
return PackedStringArray(chosen)
func get_all_words() -> PackedStringArray:
var file = File.new()
if file.file_exists("res://resources/objects.txt"):
file.open("res://resources/objects.txt", File.READ)
var content = file.get_as_text()
file.close()
return content.split("\n", false)
return PackedStringArray()
```

`RandomNumberGenerator` 的种子属性必须是整数，我们可以使用字符串的 `hash` 方法来获取该整数：

*以下代码来自* `nodes/experiments/seed_experiment.gd`

```
func get_hash_from_words(words : PackedStringArray) -> int:
var complete = ""
for word in words:
complete += word.trim_prefix(" ").trim_suffix(" ").to_lower()
return complete.hash()
```

现在，我们只需用这些新方法替换之前生成的数字种子：

*以下代码来自* `nodes/experiments/seed_experiment.gd`

```
var generator : RandomNumberGenerator
func pick_random_words() -> void:
_line_edit.text = " ".join(get_words(generator))
func update_random_sample() -> void:
generator.seed = get_hash_from_words(_line_edit.text.split(" "))
for child in _grid_container.get_children():
child.text = str(generator.randi() % 100)
func _ready() -> void:
generator = RandomNumberGenerator.new()
refresh()
func refresh() -> void:
pick_random_words()
update_random_sample()
```

我们从 `get_all_words` 获取一个 `PackedStringArray` 单词列表，再从 `get_words` 获取一个 `PackedStringArray`，将它们连接起来，再分割成另一个 `PackedStringArray` 以获取哈希值，这看起来有点傻。这是因为我们想向用户展示单词，而 `LineEdit` 的文本属性只能是字符串。

这使得种子更容易记忆和分享，因为只需要记住少量单词。

`hash` 方法的文档谨慎地指出，相同的字符串可以生成彼此相同的哈希值，但反过来并不总是成立。哈希值是一个 32 位整数，这意味着较大的值会被限制为 32 位表示。由于这种特异性的损失，不同的值可能生成相同的哈希值。这被称为碰撞，在密码学中经常讨论碰撞的可能性。

事实上，种子随机化与加密有许多相同的基础。可逆加密值的强度仅取决于加密算法和用于播种的密钥的保密性。听起来很熟悉？如果有人知道随机化算法和种子，他们就能重现相同的随机值序列。

## 总结

在本章中，我们全面学习了如何生成种子，以便控制游戏中可能发生的随机化。我们将在下一章构建新游戏时运用这些知识。

花些时间思考如何将这些代码集成到更大的项目中。如果这些代码不在“游戏”屏幕上，你会如何组织它们？如何调用它以获取单词，并用它们来随机化世界和 NPC 的行为？



