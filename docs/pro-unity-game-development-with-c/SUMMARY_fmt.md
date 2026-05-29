
# Unity 游戏开发高级指南（C#）

## 精通 Unity C#游戏开发

### 引言

### 第 1 章：设计与准备

别因为本书使用了*专业*这个词，就认为我在这里展示的技术和方法在每种情况下都*始终*是你自己项目的最佳或最优方案。游戏具有*高度*的情境依赖性。对于任何游戏，通往同一目的地往往有多条道路，而选择正确的道路通常需要仔细考量。因此，请保持开放探索的心态，避免僵化。本书提供了丰富的素材和思路，帮助你制定备选方案，并从新的视角看待问题。

接缝。因此，每个模块都能与其他模块拼接，并可像乐高积木一样重新组合，从而在 Unity 编辑器内形成更大、更完整的游戏环境。稍后会详细介绍。游戏环境如图 1-11 所示，这是在 Unity 编辑器中的视图。

### 第 1 章：设计与准备

### 第 1 章：设计与准备

### 第 1 章：设计与准备

### 注意

### 第 1 章：设计与准备

### 第 1 章：设计与准备

### 版本

### 章节：开始上手

### 第 3 章：事件处理

3. 基于此，`NotificationsManager` 能够高效地执行其工作。

### 第 3 章：事件处理

### 第 3 章：事件处理

### 第 3 章：事件处理

### 第 3 章：事件处理

### 第 3 章：事件处理

### 第 3 章：事件处理

### 第 3 章：事件处理

### 排版后的内容

### 第 3 章：事件处理

`Poster` 类包含一个公共成员变量 `Notifications`，该变量保存对内存中 `NotificationsManager` 对象的引用。默认情况下，此变量被赋值为 `null`。我们应该直接从 Unity 对象检视面板中为该变量赋值。为此，只需在选中 `obj_Poster` 对象时，从层级面板中将附加了 `NotificationsManager` 组件的摄像机对象（或空对象）拖拽到对象检视面板的 `Notifications` 槽位中，即可完成赋值（见图 3-11）。请注意，Unity 足够智能，能够检测源游戏对象上的哪个组件应分配给对象检视面板中的 `Notifications` 变量。

### 第 4 章：增强道具与单例

### 强化道具与单例模式

### 排版后的内容

### 排版后的内容

### 第 4 章：增强道具与单例模式

### 玩家控制器

### 排版后的内容

### 第 5 章：玩家控制器

### 第 6 章：武器

### 第 6 章：武器

### 第 6 章：武器

### 排版后的内容

### 排版后的内容

### 第 7 章：敌人

### 第 7 章：敌人

现在，让我们回到前一章（第 6 章）关于创建武器的内容，查看清单 6-8（第 78 行）。你会看到，当武器击中敌人对象时，它会使用`SendMessage`函数在被击中的`Enemy`对象上触发一个`Damage`事件（如果该事件存在）。`Damage`事件应处理所有接收伤害的功能。基于此，我们来考虑`Enemy`基类和`Enemy_Drone`派生类的初始实现，如清单 7-1 和 7-2 所示；注释紧随其后。

### 第 7 章：敌人

### 排版后的内容

### 第 7 章：敌人

`019 protected Transform ThisTransform = null;`

位置值。因此，我们可以改用*误差范围*和*超时机制*。误差范围表示，如果敌人到达目的地*一定距离*（`ArrivalDistance`）内，我们就判定目的地已到达。*超时机制*作为一种*故障安全*特性，用于应对寻路过程中可能出现的任何不准确或失误（在实践中是可能发生的）。这意味着，如果自移动开始后*经过指定时间*（`TimeOut`），则选择一个新的目的地，如同敌人已到达一样（见图 7-15）。

到目前为止，CMOD 看起来已经相当不错了！我们几乎拥有了制作一款令人愉悦的游戏所需的一切：玩家角色、可供探索的环境、强化道具、武器、有趣的敌人，而且——除此之外——这些敌人还具备智能。接下来，我们将考虑图形用户界面（GUI）的问题，以进一步提升游戏的精致度。具体来说，我们将为游戏创建一个主菜单，允许玩家重新开始、退出、加载和保存游戏。至此，你应该能够做到以下几点：

### 第 8 章：图形用户界面

### 图形用户界面



+   [排版后的内容](pro-unity-game-development-with-c_49.md)

+   [第 8 章：图形用户界面](pro-unity-game-development-with-c_50.md)

+   [第 8 章：图形用户界面](pro-unity-game-development-with-c_51.md)

+   [第 8 章：图形用户界面](pro-unity-game-development-with-c_52.md)

+   [主菜单 GUI 的按钮几乎都是空壳。它们的任务只是在点击按钮且菜单可见时，向事件系统发送通知。按钮按下后要调用的真正“核心”功能，实际上会在其他监听按钮按下事件的类中执行。主菜单支持以下功能：*重新开始*（重新开始关卡）、*加载游戏*（恢复之前保存的游戏）、*保存游戏*（将当前游戏状态保存到持久化存储）、*取消*（关闭菜单并继续游戏）以及*退出*（终止游戏）。下一章将讨论加载和保存游戏的实现。在本节中，我们将实现重新开始、取消和退出这组功能。实际上，参考清单 8-3，`GUIOptions` 类已经包含了响应菜单取消所需的代码。在第 26 行，菜单注册了 `HideOptions` 事件，该事件在按下取消按钮时被调用。剩下的两个功能，重新开始和退出，可以添加到 `GameManager` 中（参见清单 8-5 中 `GameManager` 类的修订版 `Start` 函数及相关方法；该类也包含在本书的配套文件 `/Chapter08/` 中）。](pro-unity-game-development-with-c_53.md)

+   [第 8 章：图形用户界面](pro-unity-game-development-with-c_54.md)

+   [第 8 章：图形用户界面](pro-unity-game-development-with-c_55.md)

+   [第 8 章：图形用户界面](pro-unity-game-development-with-c_56.md)

+   [注意，每个标签的位置均以*屏幕相对坐标*指定。](pro-unity-game-development-with-c_57.md)

+   [第 9 章：处理持久化数据](pro-unity-game-development-with-c_58.md)

+   [使用 `PlayerPrefs` 持久化数据](pro-unity-game-development-with-c_59.md)

+   [第 9 章：处理持久化数据](pro-unity-game-development-with-c_60.md)

+   [第 10 章：优化与改进](pro-unity-game-development-with-c_61.md)

+   [第 10 章：优化与改进](pro-unity-game-development-with-c_62.md)

+   [我们在编写事件处理系统时面临的最大问题，是如何在可能为任意数据类型的监听器上调用事件。一个`Listener`可以是任何类型的类，由于我们无法预先知道其具体类型，因此也就不知道它支持哪些函数以及我们可以调用哪些函数。`SendMessage`和`BroadcastMessage`方法让我们能够轻松绕过这个问题，因为它们只需要我们*通过字符串*提供一个函数名，就能在对象的所有组件中为我们执行该函数，无论对象的数据类型是什么——前提是该函数确实存在。因此，在考虑事件处理的替代方案时，我们需要能够实现类似行为的解决方案。在 C#中至少有兩種可能性：*接口*和*委托*。](pro-unity-game-development-with-c_63.md)

+   [索引](pro-unity-game-development-with-c_64.md)

+   [索引](pro-unity-game-development-with-c_65.md)

+   [索引](pro-unity-game-development-with-c_66.md)

+   [索引](pro-unity-game-development-with-c_67.md)

+   [索引](pro-unity-game-development-with-c_68.md)

+   [使用 C# 进行专业 Unity 游戏开发](pro-unity-game-development-with-c_69.md)

+   [第 2 章：入门指南](pro-unity-game-development-with-c_70.md)

+   [第 3 章：事件处理](pro-unity-game-development-with-c_71.md)

+   [第 4 章：增强道具与单例模式](pro-unity-game-development-with-c_72.md)

+   [目录](pro-unity-game-development-with-c_73.md)

+   [第 5 章：玩家控制器](pro-unity-game-development-with-c_74.md)

+   [第 6 章：武器](pro-unity-game-development-with-c_75.md)

+   [第 7 章：敌人](pro-unity-game-development-with-c_76.md)

+   [第 8 章：图形用户界面](pro-unity-game-development-with-c_77.md)

+   [第 9 章：处理持久化数据](pro-unity-game-development-with-c_78.md)

+   [第 10 章：优化与改进](pro-unity-game-development-with-c_79.md)

+   [C# 特性还是怪癖？](pro-unity-game-development-with-c_80.md)

+   [索引](pro-unity-game-development-with-c_81.md)

+   [关于作者](pro-unity-game-development-with-c_82.md)

+   [关于技术审校](pro-unity-game-development-with-c_83.md)

+   [致谢](pro-unity-game-development-with-c_84.md)

+   [文档大纲](pro-unity-game-development-with-c_85.md)

+   [第 9 章：处理持久化数据](pro-unity-game-development-with-c_86.md)

+   [第 10 章：优化与改进](pro-unity-game-development-with-c_87.md)

+   [索引](pro-unity-game-development-with-c_88.md)
