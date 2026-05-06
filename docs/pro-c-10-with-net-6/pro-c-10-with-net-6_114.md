# 第 25 章：Windows Presentation Foundation 与 XAML 入门

## 本章小结

`Windows Presentation Foundation`（`WPF`）是随 `.NET 3.0` 版本发布而引入的用户界面工具包。`WPF` 的主要目标是将先前互不相关的桌面技术（如二维图形、三维图形、窗口和控件开发等）整合并统一到一个单一的编程模型中。除此之外，`WPF` 程序通常还会使用 `XAML`，它允许你通过标记语言来声明 `WPF` 元素的外观和风格。

回顾一下，`XAML` 允许你使用声明性语法来描述 `.NET` 对象的树形结构。在本章对 `XAML` 的探讨中，你接触到了几种新的语法，包括属性元素语法和附加属性，以及类型转换器和 `XAML` 标记扩展的作用。

对于任何生产级别的 `WPF` 应用程序来说，`XAML` 都是一个关键方面。本章最后的示例让你有机会构建一个 `WPF` 应用程序，该程序展示了本章讨论的许多概念。接下来的章节将更深入地探讨这些概念，并介绍更多内容。

#### 第 26 章：WPF 控件、布局、事件与数据绑定

第 25 章为 `WPF` 编程模型奠定了基础，包括对 `Window` 和 `Application` 类的探讨、`XAML` 的语法以及代码文件的使用。第 25 章还向你介绍了如何使用 `Visual Studio` 的设计器来构建 `WPF` 应用程序。在本章中，你将通过使用几个新的控件和布局管理器，深入构建更复杂的图形用户界面，并在此过程中学习 `Visual Studio` 中 `WPF XAML 可视化设计器` 的更多功能。

本章还将探讨一些重要的相关 `WPF` 控件主题，例如数据绑定编程模型和控件命令的使用。你还将学习如何使用 `Ink` 和 `Documents` API，它们分别允许你捕获触笔（或鼠标）输入，以及使用 `XML 纸张规范` 构建富文本文档。

## 核心 WPF 控件概览

除非你是构建图形用户界面的新手（这也没关系），否则主要 `WPF` 控件的通用目的应该不会引起太多疑问。无论你过去使用过哪种 GUI 工具包（例如 `VB6`、`MFC`、`Java AWT/Swing`、`Windows Forms`、`macOS` 或 `GTK+/GTK#` 等），表 26-1 中列出的核心 `WPF` 控件很可能看起来都很熟悉。

**表 26-1.** 核心 WPF 控件

| WPF 控件 | 示例成员 | 用途说明 | 类别 |
| --- | --- | --- | --- |
| 核心用户输入控件 | `Button`、`RadioButton`、`ComboBox`、`CheckBox`、`Calendar`、`DatePicker`、`Expander`、`DataGrid`、`ListBox`、`ListView`、`ToggleButton`、`TreeView`、`ContextMenu`、`ScrollBar`、`Slider`、`TabControl`、`TextBlock`、`TextBox`、`RepeatButton`、`RichTextBox`、`Label` | WPF 提供了一整套控件，你可以用它们来构建用户界面的核心部分。 | |
| 窗口和控件装饰 | `Menu`、`ToolBar`、`StatusBar`、`ToolTip`、`ProgressBar` | 你使用这些 UI 元素来装饰 `Window` 对象的框架，包括输入设备（如 `Menu`）和用户信息元素（例如 `StatusBar` 和 `ToolTip`）。 | |
| 媒体控件 | `Image`、`MediaElement`、`SoundPlayerAction` | 这些控件提供对音频/视频播放和图像显示的支持。 | |
| 布局控件 | `Border`、`Canvas`、`DockPanel`、`Grid`、`GridView`、`GridSplitter`、`GroupBox`、`Panel`、`TabControl`、`StackPanel`、`Viewbox`、`WrapPanel` | WPF 提供了大量控件，允许你为了布局管理的目的而对其他控件进行分组和组织。 | |

*(续)*

© Andrew Troelsen, Phil Japikse 2022  
A. Troelsen 和 P. Japikse，《精通 C# 10 与 .NET 6》，[`doi.org/10.1007/978-1-4842-7869-7_26`](https://doi.org/10.1007/978-1-4842-7869-7_26#DOI)



