# 第 8 章：图形用户界面

**注意** 清单 8-5 的第 37 行将使用 `Application.Quit` 函数终止游戏执行。你可以按如下方式调整此代码，以支持从编辑器退出应用程序：

```
#if UNITY_EDITOR
UnityEditor.EditorApplication.isPlaying = false;
#else
Application.Quit();
#endif
```

有关高级 `Application` 类的更多信息，请参阅 Unity 文档：[`docs.unity3d.com/Documentation/ScriptReference/Application.html`](https://docs.unity3d.com/Documentation/ScriptReference/Application.html)。

## HUD：弹药与生命值状态

CMOD 现在拥有一个完整且可用的 GUI 主菜单，除了加载和保存游戏功能（将在下一章介绍）。在这里，我们将重点放在使用 `GUI` 类及其相关结构提供的字体渲染功能，为抬头显示创建一些基本的文本显示。创建的文本将显示玩家的生命值和当前武器的剩余弹药。为此，将编写两个 C# 类，即用于显示文本的标签类（`GUILabel`）和一个 `GUIUpdate` 类，该类依赖标签类在屏幕上显示描述生命值和弹药的文本。让我们从标签类开始，如清单 8-6 所示。

**注意** 抬头显示（或 HUD）指的是游戏进行时屏幕上显示的所有图形化界面（例如生命条和分数）。通常，出于性能考虑，游戏开发者会避免使用此处所用的动态字体渲染。相反，他们通常使用*字体图集纹理*——即一个包含字体集中每个字母数字字符的纹理文件。然后，游戏中的文本像常规精灵或纹理一样显示在屏幕上，文本中的不同字母像精灵一样组合起来，形成完整的文本语句和句子。有许多程序可以生成字体图集纹理。其中之一是 BMFont（[www.angelcode.com/products/bmfont/](http://www.angelcode.com/products/bmfont/)）。然而，此处使用动态字体是为了演示基本的 GUI 功能以及如何在屏幕上快速渲染文本。使用图集字体纹理的一个例外情况可能是渲染基于亚洲语言的文本，因为其完整字符集通常太大，无法存储在一个能在多个平台上良好运行的纹理中。

[www.it-ebooks.info](http://www.it-ebooks.info/)

**275**

