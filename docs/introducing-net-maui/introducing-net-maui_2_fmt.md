# 1. .NET MAUI 简介

本章将帮助您了解 .NET MAUI 的本质，它与其他框架的区别，以及它为希望构建可在移动和桌面环境中运行的跨平台应用程序的开发者提供的功能。我还将通过权衡框架的可能性与局限性以及丰富的工具选项，来解释您为什么应该考虑将其用于下一个项目。

## 什么是 .NET MAUI？

`.NET 多平台应用 UI`，简称 .NET MAUI，是一个跨平台框架，允许开发者为 C# 和 XAML 编写的移动和桌面应用程序构建跨平台应用程序。它允许开发者从一个代码库中针对移动（Android 和 iOS）和桌面（macOS 和 Windows）平台。图 1-1 展示了 .NET MAUI 和微软官方支持的平台。

![](img/530210_1_En_1_Fig1_HTML.png)

一个棱镜的输入代码在 .NET MAUI 棱镜上，反射出四个标记为 Android、iOS、macOS 和 Windows 的彩色光谱。

图 1-1

.NET MAUI 平台支持

.NET MAUI 提供了一个单一的 API，允许开发者编写一次并在任何地方运行。在构建 .NET MAUI 应用程序时，您编写与这个单一的跨平台 API 交互的代码，而 .NET MAUI 则在您的代码和平台特定层之间提供桥梁。

如果您看一下图 1-1 中的棱镜内部，您就可以开始理解 .NET MAUI 使用和提供的组件。图 1-2 展示了 Android 应用程序的编译方式。

![](img/530210_1_En_1_Fig2_HTML.png)

从我们的代码输入到 .NET MAUI，进一步指向一个标记为 .NET for Android 的块。底部其他块标记为 .NET for iOS、macOS 和 Windows。

图 1-2

与 .NET MAUI API 交互

当然，有时您需要直接访问平台功能。.NET MAUI 也提供了足够的灵活性，您可以通过直接与平台特定 API 交互来实现这一点：

*   .NET for Android

*   .NET for iOS

*   .NET for macOS

*   Windows UI Library (WinUI) 3

图 1-3 展示了代码如何绕过 .NET MAUI API 并直接与 .NET for Android API 交互。

![](img/530210_1_En_1_Fig3_HTML.png)

一个从我们的代码直接输入到 .NET for android 而没有任何 .NET MAUI 作用的插图。

图 1-3

与平台特定 API 交互

### 深入探讨

工具链在底层会执行一些额外的步骤，以构建您的应用程序，并最终使其在每个可能的平台上都能使用。

在构建 .NET 应用程序时，即使它不使用 .NET MAUI，您也可能会听到 BCL 这个术语，它是 `基础类库` 的缩写。这是所有 .NET 应用程序的基础，就像 .NET MAUI 抽象化了您希望构建的平台一样，BCL 也抽象化了您的应用程序在运行时该平台所实现的内容。

要在您希望的平台运行应用程序，您需要一个 .NET 运行时。对于 Android、iOS 和 macOS，这是 Mono 运行时。Mono 运行时提供了在许多不同平台上运行 .NET 代码的能力。对于 Windows，这是 Win32。每个运行时都提供了 BCL 所需的功能，因此在所有支持的平台上都提供了一致的工作环境。

我喜欢将 BCL 视为我们编译的目标与运行编译代码的环境之间的契约。

图 1-4 展示了编译和运行 .NET MAUI 应用程序所涉及的所有层。

![](img/530210_1_En_1_Fig4_HTML.jpg)

这是一个 .NET MAUI 元素、不同操作系统和基础类库在编译时的插图。基础类库与 Mono 运行时和 Win32 被分组为运行时，而 Android、iOS 和 Windows 等操作系统被标记为平台。

图 1-4

完整的分解

在之前的图中继续以 Android 为例，并注意图 1-4 中的图表，可以这样说：

**您的代码** 是针对 **.NET MAUI**、**.NET for Android** 和 **基础类库** 编译的。然后它在 **Mono 运行时** 上运行，该运行时在 **Android** 平台上提供了 **基础类库** 的完整实现。

从上述陈述来看，您可以将特定于平台的部分替换为另一个平台（例如，将 Android 替换为 iOS），而该陈述仍然为真。

### 它的起源是什么？

.NET MAUI 是 Xamarin.Forms 的发展，而 Xamarin.Forms 本身有着丰富的历史，为开发者提供了一种很好的方式来构建跨平台应用程序。当然，没有框架是完美的，Xamarin.Forms 当然有其局限性。幸运的是，Microsoft 的团队决定采取务实的做法，退一步评估他们作为维护者存在的所有痛点，以及（更重要的是）我们作为使用该框架的开发者存在的痛点。

因此，我们在这种演变中不仅从 Xamarin 框架中获得了改进，还获得了 .NET 带来的所有好处，例如强大的内置依赖注入、更好的性能以及其他我将在本书中提到的主题。这让我相信，这个成熟的跨平台框架终于成为了 .NET 和 Microsoft 生态系统的一流成员。我想线索就在其新名称的第一部分。

在名称方面，.NET MAUI 暗示它是一个 UI 框架，虽然这是真的，但这并不是该框架所能提供的全部。通过 .NET 和 .NET MAUI 平台 API，我们获得了实现常见应用程序任务的方法，例如文件访问、从设备图库访问媒体、使用加速度计等。.NET MAUI 平台 API 以前被称为 Xamarin Essentials，所以如果您有一些 Xamarin Forms 经验，它们应该会感觉熟悉。我将在您阅读本书时更多地讨论这些功能。

### 它与竞争对手有何不同？

.NET MAUI 提供了自己的控件（例如，一个 `Button`），然后将它们映射到每个平台的相关实现。继续以按钮为例，这是一个来自 iOS 和 macOS 上的 `UIKit` 的 `UIButton`，是一个来自 Android 上的 `AndroidX.AppCompat.Widget` 的 `AppCompatButton`，以及一个来自 Windows 上的 `Microsoft.UI.Xaml.Controls` 的 `Button`。这提供了在所有平台上工作的通用实现的良好覆盖范围。随着 .NET MAUI 处理器架构的引入（我们将在第 11 章中更详细地探讨），我们真正获得了根据每个平台调整最细微实现细节的能力。当 .NET MAUI 提供的通用 API 可能仅限于每个平台之间最少的交叉点并且没有提供我们所需的一切时，这一点尤其有用。值得注意的是，由于它利用了特定于平台的控件，因此您的应用程序在每个平台上都会以不同的方式呈现，因此它们的样式和外观也不同。

其他框架如 Flutter 选择直接渲染它们自己的类型，而不是映射到每个平台提供的实现。这些框架在各个平台上提供了统一的样式和外观。这是一个激烈争论的话题，但我个人认为使应用程序融入其运行的平台是一个很大的好处。

## 为什么使用 .NET MAUI？

有几个原因让您应该考虑使用 .NET MAUI 为您的下一个应用程序：支持的平台数量众多、代码共享能力增强、强调允许开发者构建符合其风格的应用程序、出色的性能以及更多。让我们来看看它们。

### 支持的平台

.NET MAUI 为以下所有平台提供官方支持：

*   Android 5.0（API 级别 21）及以上

*   iOS 11.0 及以上

*   macOS 10.15 及以上（使用 `Mac Catalyst`）

*   Windows 桌面

`MacCatalyst` 允许构建原生 Mac 应用程序并与 iPad 应用程序共享代码。这是一种 Apple 技术，允许开发者在 Mac 和 iPad 之间共享代码。有关更多参考，请访问 [`https://developer.apple.com/mac-catalyst/`](https://developer.apple.com/mac-catalyst/)。

.NET MAUI 提供社区驱动的支持

*   Tizen：该实现由 Samsung 提供。

我强烈建议您查看已记录的支持平台列表，以防自写作以来有所变化。该列表可以在 [`https://learn.microsoft.com/dotnet/maui/supported-platforms`](https://learn.microsoft.com/dotnet/maui/supported-platforms) 找到。

### 代码共享

所有跨平台框架的一个基本目标都是通过减少支持多个平台所需的工作量，使开发者能够专注于实现其主要目标。这是通过在所有平台上共享通用代码来实现的。在我看来，.NET MAUI 在其他替代框架之上的优势在于其名称的前四个字符；微软大力推动开发了一个可以在任何地方运行的单一 .NET。

作为一名全栈开发者，我通常需要处理基于 Web 的后端以及移动应用程序，`.NET` 允许我编写可以编译成单个库的代码。然后，这个库可以在 Web 和客户端应用程序之间共享，从而进一步增加代码共享的可能性，并最终减少维护工作量。

我曾基于我使用 `Xamarin.Forms` 构建的移动游戏（[`www.superwordsearch.com`](http://www.superwordsearch.com)）做过演讲，当时我吹嘘我们能够在共享项目中编写 96% 的代码。我还没有将这部分内容转换为 `.NET MAUI`；然而，初步调查表明，这个数字只会增加。

在 Web 和客户端之间共享代码还有其他可能性，例如使用 `.NET MAUI Blazor`，它可以在 `.NET MAUI` 应用程序内部使用基于 Web 的技术。虽然我不会在这本书中详细讨论 `.NET MAUI Blazor`，但微软确实提供了一些关于它的功能和如何使用该技术构建第一个应用程序的非常棒的文档和指南，链接为 [`https://learn.microsoft.com/aspnet/core/blazor/hybrid/tutorials/maui`](https://learn.microsoft.com/aspnet/core/blazor/hybrid/tutorials/maui)。

## 开发者自由度

`.NET MAUI` 提供了许多构建相同内容的方法。`Xamarin.Forms` 主要设计用于支持特定的应用程序架构（例如 `MVVM`，我将在第 4 章中详细讨论），而 `.NET MAUI` 则不同。微软团队重写的一个关键优势是它现在允许使用其他架构，例如 `MVU`（第 4 章）。这使我们作为开发者能够构建适合我们偏好的应用程序，从不同的架构风格到不同的 UI 构建方式，甚至不同的应用程序样式。

## 社区

`Xamarin` 始终拥有一个精彩的社区。从博主到开源维护者，有大量的信息和有用软件包可供任何开发者使用，以帮助他们构建出色的移动应用程序。真正让我印象深刻的是，参与这个社区微软员工的数量；他们显然对这项技术充满热情，并利用自己的业余时间为其做出贡献。向 `.NET MAUI` 的演变带来了这个社区。

## 快速开发周期

`.NET MAUI` 提供了两种绝佳的方式来提高开发者的生产力。

### .NET 热重载

`.NET` 热重载允许你在应用程序运行时修改你的托管源代码，而无需手动暂停或点击断点。然后，你的代码更改可以应用到正在运行的应用程序中，而无需重新编译。值得注意的是，此功能并非 `.NET MAUI` 特有，但它又是 `.NET` 生态系统带来的众多优点的一个绝佳示例。

### XAML 热重载

`XAML` 热重载允许你编辑 `XAML` 文件中的 UI，保存更改，并在无需重新编译的情况下在正在运行的应用程序中观察到这些更改。这是一个非常棒的功能，当你需要调整一些控件时，它真的非常出色。

## 性能

`.NET MAUI` 应用程序编译成每个支持平台的原生包，这意味着它们可以构建以获得良好的性能。

在处理 `Xamarin.Forms` 时，`Android` 始终是性能最慢的平台，而微软团队一直在努力并展示改进成果。团队提供了一些非常棒的博客文章，涵盖了将 `Android` 应用程序的启动时间降低到 1 秒以下的进展。这些文章涵盖了指标以及如何让你的应用程序真正飞行的建议。

*   [`https://devblogs.microsoft.com/dotnet/performance-improvements-in-dotnet-maui/`](https://devblogs.microsoft.com/dotnet/performance-improvements-in-dotnet-maui/)
*   [`https://devblogs.microsoft.com/dotnet/dotnet-7-performance-improvements-in-dotnet-maui/`](https://devblogs.microsoft.com/dotnet/dotnet-7-performance-improvements-in-dotnet-maui/)

使用 `.NET MAUI` 构建的 `Android` 应用程序从 `C#` 编译成中间语言 (`IL`)，然后在应用程序启动时即时编译 (`JIT`) 成原生程序集。

使用 `.NET MAUI` 构建的 `iOS` 和 `macOS` 应用程序是完全预先编译 (`AOT`) 的，从 `C#` 编译成原生 `ARM` 汇编代码。

使用 `.NET MAUI` 构建的 `Windows` 应用程序使用 `Windows UI` 库 (`WinUI`) 3 创建针对 `Windows` 桌面的原生应用程序。

## 强大的商业解决方案

有几个商业选项提供额外的 UI 元素和其他集成，例如在 `.NET MAUI` 应用程序中的 `Office` 文档编辑或 `PDF` 查看功能。在撰写本文时，一些选项包括

*   `SyncFusion`
    *“功能丰富/灵活/快速的 .NET MAUI 控件，用于使用 C# 和 XAML 构建跨平台移动和桌面应用程序”*
    [`www.syncfusion.com/maui-controls`](http://www.syncfusion.com/maui-controls)

*   `Telerik UI for .NET MAUI`
    *“使用 Telerik UI for .NET MAUI 控件的预览版本启动您的多平台应用程序开发！”*
    [`www.telerik.com/maui-ui`](http://www.telerik.com/maui-ui)

*   `DevExpress`
    *“我们的 .NET 多平台应用程序 UI 组件库包含用于 Android 和 iOS 移动开发的高性能 UI 组件（WinUI 桌面支持将于 2022 年推出）。该库包括数据网格、图表、调度器、数据编辑器、集合视图、选项卡和抽屉组件。”*
    [`www.devexpress.com/maui/`](http://www.devexpress.com/maui/)

请注意，虽然这些是商业产品，但其中一些为小型公司或独立开发者提供了免费许可证，因此我建议您查看他们的产品。

## .NET MAUI 的局限性

我希望这不会让微软那支精彩的团队生气 ☺。这一节并非旨在贬低这项技术（如果我不相信它，我不会写一本关于它的书）；它纯粹旨在明确哪些功能无法实现或至少没有开箱即用，以帮助您作为读者最好地决定这是否是您下一个项目的合适技术。当然，我希望它是，但让我们看看我认为它的主要局限性是什么。

### 没有 WebAssembly (WASM) 支持

`.NET MAUI` 不提供针对 `WebAssembly` 的支持。这意味着您无法直接从 `.NET MAUI` 项目中针对 Web，但您仍然可以在 `.NET MAUI` 应用程序内部运行 `Blazor`。这为进一步共享代码打开了大门；如前所述，完全有可能构建可以在 `.NET MAUI Blazor` 和 `.NET Blazor` 应用程序之间共享的 `Blazor` 组件。

如果您确实需要直接的 `WASM` 支持，那么 `Uno Platform` 是一个很好的替代方案。

### 没有相机 API

这是 `Xamarin.Forms` 生命周期中许多开发者一直以来的痛点，并且仍然是 `.NET MAUI` 的初始痛点。有一些很好的理由可以解释为什么它还没有实现。针对 `Android` 相机提供的构建相机 `API` 不是一个容易的任务，我相信大多数踏上过这段旅程的开发者都能证明这一点。`Google` 正在第三次重写整个 `API` 的这一事实本身就表明了固有的挑战。

### 应用程序在不同平台上不会看起来相同

`.NET MAUI` 中的控件利用了平台实现，因此 `iOS` 上的输入控件与 `Android` 上的输入控件渲染效果不同。目前正在进行研究，以提供一种方法来避免这种情况，并让控件在所有平台上都完全相同地渲染，但这仍然处于早期阶段。

### 开箱即用的媒体播放功能缺失

播放媒体已成为一个非常常见的任务。如今，许多应用程序都提供了播放视频或音频的功能。我猜测这也要归因于平台在如何提供播放支持方面存在巨大差异。

虽然 `.NET MAUI` 官方没有提供此功能，但这并不意味着此功能不可实现。

## 尽管如此，前景光明

我相信局限性并非坏事。做好几件事情远比糟糕地做所有事情要好！我预计随着 `.NET MAUI` 的成熟，限制列表将会减少。由于 `.NET MAUI` 是开源的，我们作为消费者有能力提出改进建议，甚至可以直接提供改进方案来进一步增强这个框架。我必须补充的是，`.NET MAUI` 社区工具包非常棒（当然，我有点偏见，因为我目前帮助维护它）。它为 `.NET MAUI` 社区提供了价值，并且也是由该社区维护的。另一个巨大的优势是，这个工具包中的概念可以被并且已经被推广到 `.NET MAUI` 本身。这让我希望有一天 `.NET MAUI` 中会有一个坚实的摄像头和媒体播放 `API` 选择。

## 如何构建 .NET MAUI 应用程序

使用 `.NET MAUI` 构建应用程序有几种不同的方法。我将依次查看每种方法，涵盖一些细节，希望能帮助你决定哪种最适合你。

### Visual Studio

Visual Studio 可在 Windows 和 macOS 上使用，但虽然这两个操作系统都得到了官方支持，但值得注意的是，Visual Studio 产品是独立的，本身也不是跨平台的。这意味着两者之间的功能和支持级别有所不同。

请注意，Windows 和 macOS 版本提供三种不同的定价选项，但我想引起你对社区版的注意，它对小团队和教育用途免费。事实上，本书中的所有内容都可以使用免费的社区版实现。

## Visual Studio (Windows)

Visual Studio 是一个全面的集成开发环境（IDE），它提供了出色的开发体验。我已经使用这个工具多年了，我很高兴地说，它随着每个新版本的发布都在不断改进。

要构建 `.NET MAUI` 应用程序，你必须使用至少 `Visual Studio 2022`。

在 `Visual Studio (Windows)` 中，可以构建针对

*   Android

*   iOS ***

*   Windows

** 开发和部署 iOS 应用程序需要一个联网的 Mac，并且需要 `Xcode 13.0` 或更高版本。这是由于苹果的限制。*

## Visual Studio for Mac

Visual Studio for Mac 是最近才发布的，截至 2022 年，它已经进行了重大改版，以提供更好的开发者体验。

要构建 `.NET MAUI` 应用程序，你必须使用至少 `Visual Studio 2022 for Mac`。

在 `Visual Studio for Mac` 中，可以构建针对

*   Android

*   iOS

*   macOS

## Rider

JetBrains Rider 是一个令人印象深刻的跨平台 IDE，可以在 Windows、macOS 和 Linux 上运行。JetBrains 历史上一直致力于生产帮助开发者实现目标的优秀工具。一个亮点是 `ReSharper`，它协助检查和分析代码。使用 Rider，`ReSharper` 提供的功能被内置其中。

JetBrains 提供 Rider 免费使用，但仅限于教育用途和开源项目。

## Visual Studio Code

Visual Studio Code 是由微软提供的非常受欢迎的轻量级代码编辑器。使用扩展和 `dotnet CLI`，完全可以不使用其他工具来构建 `.NET MAUI` 应用程序。然而，值得注意的是，与其他我们讨论过的产品相比，其调试体验要差得多。

## 总结

在本书的整个过程中，你将主要使用 `Visual Studio (Windows)` 作为构建应用程序的工具。当我在后面介绍如何部署和测试 macOS 应用程序时，我会参考 `Visual Studio for Mac`。

在本章中，你学习了以下内容：

*   `.NET MAUI` 是什么

*   它提供了什么以及它缺少什么

*   你应该考虑使用它的原因

*   构建一个 `.NET MAUI` 应用程序的可选工具

在下一章中，你将

*   了解我们将一起构建的应用程序

*   学习如何设置构建应用程序的环境