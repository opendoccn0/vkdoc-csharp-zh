# Silverlight 与 ASP.NET 揭秘

尽管 Web 无疑是商业软件最流行的环境，但有些事 Web 应用程序就是做不到，或者做不好。即使你用最前沿的 JavaScript 来装备你的 ASP.NET 网页，你也无法复制桌面应用程序视为理所当然的许多功能，例如动画、声音和视频播放以及 3D 图形。而且，虽然你可以使用 JavaScript 在客户端响应焦点变化、鼠标移动和其他“实时”事件，但你仍然无法构建一个像富客户端应用程序中的窗口那样响应迅速的复杂界面。（Web 编程的优点是，你通常不需要这些花哨的功能。你获得的优势——广泛的兼容性、高安全性、零部署成本和可扩展的服务器端模型——足以弥补失去一些便利性的损失。）

话虽如此，开发者们仍在不断突破 Web 的极限。如今，直接在浏览器中观看动画广告或玩一款简单但设计精良的游戏已屡见不鲜。这种能力显然不是普通 HTML、CSS 和 JavaScript 标准的一部分。相反，它是由浏览器插件实现的，有时用于 Java 小程序，但最常见的是用于 Flash 内容。

微软的新产品 Silverlight 是 Flash 的直接竞争对手。与 Flash 一样，Silverlight 允许你创建在客户端运行的交互式内容，支持远超普通 HTML 的动态图形、媒体和动画。同样与 Flash 类似，Silverlight 通过轻量级浏览器插件部署，并支持多种不同的浏览器和操作系统。

目前，Flash 因其广泛采用和成熟度而优于 Silverlight。然而，Silverlight 拥有一些 Flash 无法匹敌的架构特性——最重要的是，它基于.NET 公共语言运行时（CLR）的精简版本，从而允许开发者使用纯 C#编写客户端代码。

接下来，你将详细了解 Silverlight。你将了解它的工作原理、支持哪些功能，以及哪些功能尚未完善。你还将考虑如何使用 Silverlight 来补充 ASP.NET 网站，甚至将 Silverlight 内容集成到现有的 ASP.NET 网页中。

## 了解 Silverlight

Silverlight 使用一种熟悉的技术来超越标准网页的能力——它使用轻量级浏览器插件。

插件模型的优势在于，用户只需安装一个组件，即可查看由不同个人和公司创建的内容。安装插件需要下载一个小型文件，并强制用户至少在安全对话框中确认操作（通常不止一个）。这需要花费一段短暂但明确的时间，并且会带来不便。然而，一旦插件安装完毕，浏览器就可以无缝处理任何使用该插件的内容，无需进一步提示。

图 1 展示了包含 Silverlight 内容的页面的两种视图。左侧是你*没有*安装 Silverlight 插件时看到的页面。此时，你可以点击“获取 Microsoft Silverlight”图片，跳转到微软网站，在那里你会被提示安装插件，然后被送回原始页面。右侧是安装 Silverlight 插件后看到的页面。

![图片 1](img/index-7_1.png)
![图片 2](img/index-7_2.png)

> **注意** Silverlight 旨在克服普通 HTML 的局限性，允许开发者创建更具图形化和交互性的应用程序。然而，Silverlight 并不是让开发者突破浏览器安全沙箱的方法。在大多数情况下，Silverlight 应用程序在功能上受到与普通网页同等的限制。
>
> 例如，Silverlight 应用程序可以创建和访问文件，但仅限于存储在特殊的、隔离的*独立存储*区域中的文件。从概念上讲，独立存储的工作方式类似于普通网页中的 Cookie。文件按网站和当前用户进行分隔，并且大小受到严格限制。

**图 1.** *安装 Silverlight 插件*

## Silverlight vs. Flash

最成功的浏览器插件是 Adobe Flash，它已安装在超过 90%的全球网络浏览器上。Flash 拥有超过十年的悠久历史，最初是作为添加动画图形的简单工具，后来逐渐演变为开发交互式内容的平台。

ASP.NET 开发者使用 Flash 内容来扩展他们的网站是完全合理的。然而，这样做需要一个独立的设计工具，以及一种完全不同的编程语言（ActionScript）和编程环境（Flex）。此外，没有直接的方法可以使用服务器端.NET 代码生成 Flash 内容，这意味着很难将 ASP.NET 内容和 Flash 内容集成在一起——相反，它们各自独立存在。

> **注意** 有一些第三方解决方案有助于打破 ASP.NET 和 Flash 之间的壁垒。一个例子是创新的 SWFSource.NET（`http://www.activehead.com/SWFSource.aspx`），它提供了一组.NET 类，允许你动态生成 Flash（`.swf`）文件。然而，这些工具在相对较低的层次上工作，远未达到一个完整开发平台的水平。

Silverlight 旨在为.NET 开发者提供创建丰富 Web 内容的更好选择。Silverlight 提供了一个具有许多与 Flash 类似功能的浏览器插件，但它是从头开始为.NET 设计的。Silverlight 原生支持 C#语言，并使用一系列.NET 概念。因此，开发者可以使用与服务器端代码相同的语言（如 C#和 VB）为 Silverlight 编写客户端代码，并使用许多相同的抽象概念（包括流、控件、集合、泛型和 LINQ）。

Silverlight 插件拥有一系列令人印象深刻的功能，其中一些与 Flash 共享，另一些则是全新的，甚至是革命性的。它们包括：

- **广泛的浏览器支持**：现在判断 Silverlight 浏览器在不同平台上的表现如何还为时过早。目前，Silverlight 1.1 的测试版可在 Windows Vista 和 Windows XP（PC 领域）以及 OS X 10.4.8 或更高版本（Mac 领域）上运行。Silverlight 1.1 支持的最低浏览器版本是 Internet Explorer 6、Firefox 1.5.0.8 和 Safari 2.0.4。虽然 Silverlight 1.1 目前不能在 Linux 上运行，但 Mono 团队正在创建 Silverlight 1.0 和 Silverlight 1.1 的开源 Linux 实现。该项目被称为 Moonlight，并在微软的关键支持下进行开发。要了解更多信息，请访问`http://www.mono-project.com/Moonlight`。

- **轻量级**：为了鼓励采用，Silverlight 通过一个体积小巧（约 4 MB）且易于下载的安装程序进行安装。这使其能够提供至关重要的“无摩擦”安装体验，与 Flash 非常相似（但与 Java 截然不同）。



