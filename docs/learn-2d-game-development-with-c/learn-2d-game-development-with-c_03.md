# 第 1 章 ■ 使用 C#进行 2D 游戏开发入门

■ **注意** 通过 Microsoft DreamSpark 计划，所有全日制学生均可免费使用 Visual Studio IDE 的专业版。只需一个学校邮箱账户即可。请访问 [www.dreamspark.com/](http://www.dreamspark.com/) 了解更多详情。

图 1-1 显示了启动安装 Microsoft Visual Studio 2010 Express 的页面。

![](img/index-10_1.jpg)

第 1 章 ■ 使用 C#进行 2D 游戏开发入门

***图 1-1.** Visual Studio 2010 Express 下载的登陆页面*

## 下载并安装游戏 SDK：MonoGame 框架

你还需要 MonoGame 框架，可以从 [www.monogame.net/downloads](http://www.monogame.net/downloads) 下载。

图 1-2 显示了撰写本书时的下载页面。本书使用的 MonoGame 版本为 V3.0.1（发布于 2013 年 3 月 6 日），如截图底部所示。

![](img/index-11_1.jpg)

第 1 章 ■ 使用 C#进行 2D 游戏开发入门

***图 1-2.** [www.monogame.net](http://www.monogame.net/) 的下载页面*

点击 MonoGame 3.0.1 链接后，你会进入一个类似于图 1-3 所示的页面。推荐的下载项是适用于 Visual Studio 2010/2012 的 MonoGame 3.0.1。尽管本书所有示例均使用 Visual Studio 2012 Express 构建，但它们也同样适用于 Visual Studio 2010 Express。

![](img/index-12_1.jpg)

![](img/index-12_2.jpg)

第 1 章 ■ 使用 C#进行 2D 游戏开发入门

***图 1-3.** MonoGame 网站提供了最新 SDK 的推荐下载链接*

要安装 MonoGame SDK，请执行以下步骤：

1. 双击下载的安装文件，将看到如下安装界面：

![](img/index-13_1.jpg)

![](img/index-13_2.jpg)

第 1 章 ■ 使用 C#进行 2D 游戏开发入门

2. 点击“下一步”查看安装选项。确保勾选 OpenAL、Visual Studio 2010 和 2012 模板选项。

3. 点击“安装”。成功完成后，你应看到如下确认屏幕。

就这样！MonoGame 现已安装在你的计算机上。最后一步是下载并安装资产构建器 XNB Builder。

![](img/index-14_1.jpg)

第 1 章 ■ 使用 C#进行 2D 游戏开发入门

## 下载并安装资产构建器：XNB Builder

为了使 MonoGame 能够处理图像、音频剪辑和字体（通常称为游戏的*资产*），你需要下载 XNB Builder。该工具可在以下网站找到，如图 1-4 所示：

[`sourceforge.net/projects/xnbbuilder/`](http://sourceforge.net/projects/xnbbuilder/)

***图 1-4.** XNB Builder 下载页面*

下载文件是一个 zip 压缩包 `XNAFormatter.zip`。该文件应解压到包含 `XNAFormatter.exe` 程序的 XNAFormatter 文件夹中。请务必记住 `XNAFormatter.exe` 程序的位置。你将需要使用此程序将游戏的美术资产构建为 MonoGame 可以加载的格式。

■ **注意** `XNAFormatter.exe` 程序将图像、音频文件和字体的格式转换为 monogame 的内部表示形式，即 XnB 格式。这种转换称为 monogame 的内容管道处理。预计将来 `XNAFormatter.exe` 将集成到 monogame SDK 中，届时这一额外的资产导入器安装步骤将不再必要。

在下一章中，我们将从构建第一个空模板项目开始。同时，让我们简要概述本书将涵盖的内容，以及关于学习游戏开发中其他相关主题的一些建议。

第 1 章 ■ 使用 C#进行 2D 游戏开发入门

■ **注意** 感兴趣的读者可以参考 Dean Ellis 撰写的关于 MonoGame 的精彩概述文章：[www.gamasutra.com/view/feature/192209/from_xna_to_monogame.php](http://www.gamasutra.com/view/feature/192209/from_xna_to_monogame.php)

## 本书涵盖哪些内容？

因为本书面向具有一定软件开发经验的读者，所以它会直接带你了解从零开始创建游戏所需的技术细节。总体目标是尽可能快速且轻松地引导你完成这个过程，同时为当今业界使用的游戏开发概念提供坚实的基础。

另请注意，*游戏开发*是一个涵盖多个不同领域的统称。虽然其中一些领域属于计算机科学和计算机编程范畴，但还有几个其他领域实际上不在计算机科学和编程学科之内，包括游戏设计和资源创作（美术）。这些领域对于游戏的成功与技术过程同等重要。考虑到这一点，我们将详细说明本书涵盖和不涵盖的开发领域。

以下是本书及其涵盖主题的概述：

- *开发工具*（第 1 章）：
  - 安装指南
  - MonoGame 背后的概念框架
- *使用 MonoGame 框架的 2D 游戏引擎基本架构*（第 2 章）：
  - 绘制与更新循环
  - 资源及资源加载模型
  - 游戏对象抽象与封装
  - 游戏状态实现
- *基础数学与物理*（第 3、4、5 章）：
  - 绘制坐标系
  - 2D 相机抽象
  - 随机数处理
  - 点、向量、点积、叉积及其对实现速度、速率、方向、碰撞响应的支持
- *游戏逻辑与行为*（第 5、6 章）：
  - 有限状态机
  - 游戏复杂度与线性集合
  - 像素级精确碰撞
  - 半自主行为（受控渐进转向、归航、追逐、跟随）
- *图形与特效*（第 7、8 章）：
  - 2D 相机操控
  - 精灵表与精灵动画
第 1 章 ■ C#中的 2d 游戏开发入门介绍
  - 粒子系统
  - 字体与音效
- *构建完整游戏*（第 9 章）：
  - 完整 2D 游戏的设计
  - 列举所有游戏元素的功能
  - 定义实现游戏元素功能的 C#类
  - 将所有元素整合成最终的趣味游戏

这份清单代表了开发电子游戏所需技术知识的基础。通过完成本书中的活动，你将获得从《吃豆人》到《愤怒的小鸟》等所有伟大游戏背后的技术基础的重要基石。然而，打造成功的电子游戏还有许多其他方面。如果你对游戏开发是认真的，你还需要考虑下一节讨论的一些主题。

## 本书*不*涵盖哪些内容？

以下列表描述了本书*不*涵盖的一些开发领域：

- *游戏设计*：这是构思和创建游戏组成部分的阶段。通常，游戏设计应在开始构建游戏之前记录在案；然而，创建游戏设计文档本身有许多不同的方法。有些人倾向于在一份大文档中详细列出游戏的所有机制，而另一些人则倾向于创建几页纸的简明概念文档，然后在完全细化机制之前开始原型制作。
- *游戏开发生命周期*：游戏开发过程有多种方法。如果你以爱好者的身份起步，不必太担心开发生命周期，你可以遵循类似第 9 章所示的简化流程。另一方面，专业游戏开发工作室不仅需要管理技术知识，还需要管理团队及其各种才能、进度安排、测试等。现今使用许多生命周期流程；软件项目中常用的一种是敏捷开发。

- **游戏架构规划**：决定游戏的结构，包括游戏包含哪些对象，以及它们之间如何交互。

  这一阶段高度依赖面向对象编程知识。上一章中的游戏构建练习（我们列举了游戏元素的所有功能并定义了它们应如何交互）对此进行了简化的初步展示。

- **资产创作**：为游戏创作和准备资产（美术、视频和音频）。资产创作涵盖从创建精灵表到调整图像尺寸等所有环节。本书提供了所有游戏所需的资产，这样你在学习游戏开发的过程中就不必为创建它们而分心。

## 第 1 章 介绍使用 C#进行 2D 游戏开发

如果你对游戏开发过程中的其他领域感兴趣，或者希望更深入地了解创建 2D 或 3D 游戏的技术细节，有大量资源可供参考。作者发现以下关于游戏设计和开发过程的书籍非常有帮助且信息丰富：

- *《游戏设计工作坊：以玩家为中心创作创新游戏的方法》*，作者 Tracy Fullerton（CRC Press，2008 年）
- *《游戏设计基础（第 2 版）》*，作者 Ernest Adams（New Riders，2009 年）
- *《游戏设计艺术》*，作者 Jesse Schell（CRC Press，2008 年）

虽然本书的分步教程涵盖了典型 2D 游戏引擎中的许多基本概念，但上述领域可以帮助你设计和实现有趣的游戏。它们共同为构建简单的 2D 游戏奠定了坚实的基础。要开始理解并欣赏像`Halo`系列这样热门游戏的精妙细节，你需要具备标准计算机科学和计算机工程本科课程中的技术知识，包括计算机图形学、经典力学、人工智能、网络、数据库、人机交互、软件工程等。此外，游戏中的许多高级自主行为还利用了线性代数的概念。

非常重要的一点是，要成为一名成功的游戏开发者，你需要知道如何——并且热爱——与他人合作。电子游戏的创作本质上是团队努力。美术师、程序员、故事创作者、经理等必须共同努力，打造一个引人入胜且有趣的系统。我们应当始终记住，像`Halo`系列这样的现代大作是由数百名全职专业人士共同完成的。作为有抱负的独立开发者，合理规划和控制项目规模非常重要。你将从本书中学到的技术概念和知识，是通往成功游戏开发者之路上的重要且坚实的第一步！

### 技术参考资料

以下列表提供了获取本书相关主题更多信息的若干链接。

- `C#` [`msdn.microsoft.com/library/vstudio/kx37x362.aspx`](http://msdn.microsoft.com/library/vstudio/kx37x362.aspx)
- `DirectX` [`msdn.microsoft.com/library/ms810424.aspx`](http://msdn.microsoft.com/library/ms810424.aspx)
- `OpenGL` [www.opengl.org/](http://www.opengl.org/)
- `MonoGame` [www.monogame.net](http://www.monogame.net/)
- `MonoDevelop` [`monodevelop.com`](http://monodevelop.com/)
- `XNA Framework` [`msdn.microsoft.com/library/bb203940.aspx`](http://msdn.microsoft.com/library/bb203940.aspx)
- `Windows Marketplace` [www.windowsmarketplace.com](http://www.windowsmarketplace.com/)
- `Google play` [`play.google.com/store`](http://play.google.com/store)
- `Microsoft DreamSpark Program` [www.dreamspark.com](http://www.dreamspark.com/)
- `Agile development` [www.agilealliance.org/the-alliance/the-agile-manifesto](http://www.agilealliance.org/the-alliance/the-agile-manifesto)

