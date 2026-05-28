# 第 3 章

`DirectX` 允许程序员通过统一接口访问硬件设备，例如 3D 加速卡和高级音频系统。开发者可以利用每个硬件的特定功能来提升多媒体操作速度，而无需关心各设备的具体细节。

可以将 `DirectX` 视为一套用于游戏、多媒体和图形编程的高级 API。最新版本的 `DirectX SDK` 可从 `http://msdn.microsoft.com/directx` 下载；该下载包包含 `DirectX` API、`Managed DirectX` 接口、`DirectX 软件开发工具包 (SDK)`、一个封装在便捷示例浏览器中的全面示例集，以及关于所有 `DirectX` 功能的详细文档。

在下一节中，我们将概述 `DirectX`，为您提供足够的信息，以便在后续章节中继续探索 `Direct3D` 功能。

## DirectX 概述

在本节中，我们将讨论 `DirectX` 领域中一些常用术语，并了解它们如何协同工作，为您构建出色游戏提供框架。

使用硬件加速是一件很棒的事情，因为您可以从每秒几十帧（如前两个示例应用程序）提升到每秒数百帧。在本章的测试中，基础示例轻松达到每秒 300 帧，根据硬件性能甚至可接近每秒一千帧！

当然，这是有代价的。即使是最简单的游戏也必须经历一些复杂的流程，即使您不想充分利用硬件加速功能，也必须学习一些新概念。

当您设法理解这些流程和基本概念后，就可以使用 `Direct3D` 接口创建 2D 游戏，而无需担心深度缓冲区或顶点混合等更高级的概念。

让我们从 `DirectX` 使用的主要概念及其相互关系开始概述。

### 介绍 DirectX 顶层对象

一个优秀的游戏编写库不仅处理计算机图形，还处理输入管理、声音和音乐生成，以及多人游戏环境中客户端与服务器之间的通信。

以下是 `Managed DirectX` 提供的库的快速概览：

- `Microsoft.DirectX` 是顶层命名空间，但也包含常见的数学结构，如向量和矩阵。

- `Microsoft.DirectX.Direct3D` 是最常用的库，包含用于帮助您创建和渲染 3D 图像的类和结构。

- `Microsoft.DirectX.Direct3DX` 是一组“辅助库”，包含创建 `Direct3D` 应用程序时常用的许多函数。

- `Microsoft.DirectX.DirectDraw` 主要用于与旧版 `DirectX` 的向后兼容性。`DirectDraw` 的所有功能都已并入 `Direct3D` 命名空间。过去，`DirectDraw` 是用于创建 2D 游戏的主要 API。

- `Microsoft.DirectX.DirectInput` 是控制和管理所有输入设备的命名空间。它甚至支持力反馈摇杆。

- `Microsoft.DirectX.DirectPlay` 允许您使用高效的网络通信数据包编写多人游戏。

- `Microsoft.DirectX.DirectPlay.Lobby` 扩展了 `DirectPlay`，以支持客户端/服务器风格的多人游戏。

- `Microsoft.DirectX.DirectPlay.Voice` 为 `DirectPlay` 添加了语音通信功能。它高度灵活，如果您足够勇敢，还可以添加自己的声音解码器（编解码器）。

- `Microsoft.DirectX.DirectSound` 为您的应用程序提供声音功能，包括模拟 3D 声音和效果的能力。它还包含您希望在声音库中拥有的所有其他酷炫“旋钮和哨子”，包括添加回声、混响和其他效果的能力。

- `Microsoft.DirectX.AudioVideoPlayback` 使您能够在应用程序内对音频和视频播放进行简单控制。

- `Microsoft.DirectX.Diagnostics` 用于让您以编程方式调查环境的功能。

- `Microsoft.DirectX.Security` 为您提供对 `DirectX` 所有输入和输出组件的安全控制。

- `Microsoft.DirectX.Security.Permissions` 是 `Security` 命名空间的一个组件，允许您建立安全操作和策略。

- `Direct3D` 允许访问 3D 加速层。