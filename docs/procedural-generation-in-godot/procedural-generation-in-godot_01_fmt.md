# 引言

本书介绍了创建包含程序化内容生成的游戏时可以采取的实际步骤。写作的这六个月很艰难，但在此之前我构建的游戏对于我理解和教授程序化内容生成起到了关键作用。我不会用细节来烦扰你，只想说，我发布的最精致的游戏在本书中占据了重要篇幅。

你不会看到大量复杂的数学知识或关于各种噪声生成函数的理论。我力求内容简单实用。如果你跟随本书学习，完成时你将构建出四款游戏。我认为这是本书最精彩的部分之一。

回顾过去的六个月，看到本书内容如何演变，真是令人感慨。我开始写作时使用的是`Godot 4 alpha 1`，完成时使用的是`Godot 4 beta 1`。在此期间发生了很多变化，因此我重新用`beta 1`构建了所有内容，以确保对你有效。引擎在发布前可能还会有小改动，但最糟糕的阶段已经过去了。

对我来说，使用`Godot 4`来演示这个主题很重要，因为它代表着未来。我希望这本书能在很长一段时间内对你有用。如果你在阅读过程中遇到任何困难，请随时联系我。

你可以在[`https://github.com/assertchris/book-experiments`](https://github.com/assertchris/book-experiments)找到实验的源代码。

每款游戏的源代码可以在以下地址找到：

*   [`https://github.com/assertchris/book-sokoban`](https://github.com/assertchris/book-sokoban)

*   [`https://github.com/assertchris/book-bouncy-cars`](https://github.com/assertchris/book-bouncy-cars)

*   [`https://github.com/assertchris/book-invasion`](https://github.com/assertchris/book-invasion)

我主要遵循流行的`GDScript`语法约定。你可以随意根据自己的喜好进行修改；但如果你选择了不同的节点、脚本、类或文件名，请务必更新代码。我的写作习惯在本书写作过程中也有所改变；但经过最近一轮编辑后，内容基本保持一致。本书中使用的所有源代码都可以从[`http://github.com/apress/procedural-generation-godot`](http://github.com/apress/procedural-generation-godot)下载。

我建议你在尝试掌握这个主题之前，先学习`GDScript`的基础知识。`GDQuest`有一个很棒的入门应用程序可以尝试：[`https://gdquest.github.io/learn-gdscript`](https://gdquest.github.io/learn-gdscript)。我会尽可能简单地解释，但如果你已经了解一些编程概念，学习起来会更容易。