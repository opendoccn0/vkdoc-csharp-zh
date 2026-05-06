# 第 25 章：介绍 Windows Presentation Foundation 和 XAML

当 .NET 平台 1.0 版本发布时，需要构建图形桌面应用程序的程序员主要使用名为 Windows Forms 和 GDI+ 的两个 API，它们主要封装在 `System.Windows.Forms.dll` 和 `System.Drawing.dll` 程序集中。虽然 Windows Forms 和 GDI+ 仍然是构建传统桌面 GUI 的可行 API，但微软从 .NET 3.0 版本开始，推出了一种替代性的 GUI 桌面 API，名为 Windows Presentation Foundation (WPF)。WPF 和 Windows Forms 随 .NET Core 3.0 的发布加入了 .NET Core 家族。

本章作为 WPF 的入门章节，首先探讨了这个新 GUI 框架背后的动机，这将帮助你了解 Windows Forms/GDI+ 和 WPF 编程模型之间的差异。接下来，你将了解几个重要类的作用，包括 `Application`、`Window`、`ContentControl`、`Control`、`UIElement` 和 `FrameworkElement`。

然后，本章将向你介绍一种基于 XML 的语法，名为*可扩展应用程序标记语言*（XAML；发音为“zammel”）。在这里，你将学习 XAML 的语法和语义（包括附加属性语法以及类型转换器和标记扩展的作用）。

本章最后通过构建你的第一个 WPF 应用程序来探讨 Visual Studio 集成的 WPF 设计器。在此期间，你将学习如何拦截键盘和鼠标活动、定义应用程序范围的数据以及执行其他常见的 WPF 任务。

## WPF 背后的动机

多年来，微软创建了许多图形用户界面工具包（原始的 C/C++/Windows API 开发、VB6、MFC 等）来构建桌面可执行程序。这些 API 中的每一个都提供了一个代码库来表示 GUI 应用程序的基本方面，包括主窗口、对话框、控件、菜单系统等。随着 .NET 平台的首次发布，Windows Forms API 因其简单而强大的对象模型迅速成为 UI 开发的首选模型。

虽然使用 Windows Forms 已经成功创建了许多功能齐全的桌面应用程序，但事实是这种编程模型相当*不对称*。简而言之，`System.Windows.Forms.dll` 和 `System.Drawing.dll` 并未为构建功能丰富的桌面应用程序所需的许多附加技术提供直接支持。为了说明这一点，请考虑 WPF 发布之前 GUI 桌面开发的临时性质（见表 25-1）。

© Andrew Troelsen, Phil Japikse 2022
A. Troelsen and P. Japikse, *Pro C# 10 with .NET 6*, [`doi.org/10.1007/978-1-4842-7869-7_25`](https://doi.org/10.1007/978-1-4842-7869-7_25#DOI)

**表 25-1.** 所需功能的 WPF 前解决方案

| 所需功能 | 技术 |
|-----------------------|------------|
| 使用控件构建窗口 | Windows Forms |
| 2D 图形支持 | GDI+ (`System.Drawing.dll`) |
| 3D 图形支持 | DirectX API |
| 流媒体视频支持 | Windows Media Player API |
| 流式文档支持 | PDF 文件的程序化操作 |

如你所见，Windows Forms 开发人员必须从几个不相关的 API 和对象模型中引入类型。虽然使用这些不同的 API 在语法上看起来可能相似（毕竟只是 C# 代码），但你可能也会同意每种技术都需要截然不同的思维方式。例如，使用 DirectX 创建 3D 渲染动画所需的技能与将数据绑定到网格所需的技能完全不同。可以肯定的是，Windows Forms 程序员很难掌握每个 API 的多样性。

### 统一不同的 API

WPF 被特意创建出来，旨在将这些以前不相关的编程任务合并到一个统一的对象模型中。因此，如果你需要创作一个 3D 动画，则无需手动针对 DirectX API 进行编程（尽管你可以这样做），因为 3D 功能已直接内置于 WPF 中。为了了解事情变得多么清晰，请考虑表 25-2，该表说明了自 .NET 3.0 以来引入的桌面开发模型。

**表 25-2.** .NET 3.0+ 所需功能的解决方案

| 所需功能 | 技术 |
|-----------------------|------------|
| 使用控件构建表单 | WPF |
| 2D 图形支持 | WPF |
| 3D 图形支持 | WPF |
| 流媒体视频支持 | WPF |
| 流式文档支持 | WPF |

这里显而易见的好处是，.NET 程序员现在拥有一个单一的、*对称的* API 来满足所有常见的 GUI 桌面编程需求。一旦你熟悉了关键 WPF 程序集的功能和 XAML 的语法，你会惊讶于自己能够如此快速地创建复杂的 UI。

### 通过 XAML 实现关注点分离



