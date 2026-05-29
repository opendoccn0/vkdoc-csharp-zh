# 第 24 章：WPF 编程基础

第 24 章为 WPF 编程模型奠定了基础，包括对`Window`和`Application`类的剖析、XAML 语法以及代码文件的使用。第 24 章还介绍了如何使用 Visual Studio 的设计器构建 WPF 应用程序。在本章中，你将深入探讨如何使用若干新控件和布局管理器构建更复杂的图形用户界面，并在此过程中学习 Visual Studio WPF 设计器的更多功能。

本章还将探讨一些重要的 WPF 控件相关主题，例如数据绑定编程模型和控件命令的使用。你还将学习如何使用墨迹和文档 API，这些 API 分别允许你捕获触控笔（或鼠标）输入，以及使用 XML 纸张规范构建富文本文档。

## 核心 WPF 控件概览

除非你是构建图形用户界面的新手（这也没关系），否则主要 WPF 控件的一般用途应该不会带来太多问题。无论你过去使用过哪种 GUI 工具包（例如 VB 6.0、MFC、Java AWT/Swing、Windows Forms、macOS 或 GTK+/GTK#等），表 25-1 中列出的核心 WPF 控件可能看起来都很熟悉。

**表 25-1. 核心 WPF 控件**

| WPF 控件类别 | 示例成员 | 用途说明 |
| --- | --- | --- |
| 核心用户输入控件 | `Button`、`RadioButton`、`ComboBox`、`CheckBox`、`Calendar`、`DatePicker`、`Expander`、`DataGrid`、`ListBox`、`ListView`、`ToggleButton`、`TreeView`、`ContextMenu`、`ScrollBar`、`Slider`、`TabControl`、`TextBlock`、`TextBox`、`RepeatButton`、`RichTextBox`、`Label` | WPF 提供了一整套控件，可用于构建用户界面的核心部分。 |
| 窗口和控件装饰 | `Menu`、`ToolBar`、`StatusBar`、`ToolTip`、`ProgressBar` | 使用这些 UI 元素，可以通过输入设备（如`Menu`）和用户信息元素（如`StatusBar`和`ToolTip`）来装饰`Window`对象的框架。 |
| 媒体控件 | `Image`、`MediaElement`、`SoundPlayerAction` | 这些控件提供对音频/视频播放和图像显示的支持。 |
| 布局控件 | `Border`、`Canvas`、`DockPanel`、`Grid`、`GridView`、`GridSplitter`、`GroupBox`、`Panel`、`TabControl`、`StackPanel`、`Viewbox`、`WrapPanel` | WPF 提供了大量控件，允许你为了布局管理而对其他控件进行分组和组织。 |

### WPF 墨迹控件

除了表 25-1 中列出的常见 WPF 控件外，WPF 还定义了用于处理数字墨迹 API 的附加控件。WPF 开发的这一方面在平板电脑开发中非常有用，因为它允许你捕获触控笔的输入。但这并不意味着标准桌面应用程序无法利用墨迹 API，因为相同的控件也可以使用鼠标捕获输入。

`PresentationCore.dll`中的`System.Windows.Ink`命名空间包含各种墨迹 API 支持类型（例如`Stroke`和`StrokeCollection`）；然而，大多数墨迹 API 控件（例如`InkCanvas`和`InkPresenter`）与常见的 WPF 控件一起打包在`PresentationFramework.dll`程序集的`System.Windows.Controls`命名空间中。你将在本章后面部分使用墨迹 API。

### WPF 文档控件

WPF 还提供了用于高级文档处理的控件，允许你构建集成类似 Adobe PDF 功能的应用程序。使用`System.Windows.Documents`命名空间（也在`PresentationFramework.dll`程序集中）中的类型，你可以创建支持缩放、搜索、用户批注（便签）和其他富文本服务的可打印文档。

然而，在底层，文档控件并不使用 Adobe PDF API；而是使用 XML 纸张规范（XPS）API。对于最终用户来说，实际上看不出任何区别，因为 PDF 文档和 XPS 文档具有几乎相同的外观和感觉。事实上，你可以找到许多免费工具，可以即时在这两种文件格式之间进行转换。由于篇幅限制，本版将不涵盖这些控件。

### WPF 通用对话框

WPF 还为你提供了一些通用对话框，例如`OpenFileDialog`和`SaveFileDialog`。这些对话框定义在`PresentationFramework.dll`程序集的`Microsoft.Win32`命名空间中。使用这些对话框只需创建一个对象并调用`ShowDialog()`方法，如下所示：

```csharp
using Microsoft.Win32;
// 为简洁起见省略其他代码
private void btnShowDlg_Click(object sender, RoutedEventArgs e)
{
    // 显示一个文件保存对话框。
    SaveFileDialog saveDlg = new SaveFileDialog();
    saveDlg.ShowDialog();
}
```

正如你所期望的，这些类支持各种成员，允许你建立文件过滤器、目录路径，并访问用户选择的文件。你将在后面的示例中使用这些文件对话框；你还将学习如何构建自定义对话框来收集用户输入。

### 详细信息请参阅文档

无论你可能在想什么，本章的目的并不是逐一介绍每个 WPF 控件的每个成员。相反，你将获得对各种控件的概述，重点放在底层编程模型和大多数 WPF 控件共有的关键服务上。

为了全面了解特定控件的具体功能，请务必查阅.NET Framework 4.7 SDK 文档——特别是帮助系统中的控件库部分，你可以在[`docs.microsoft.com/en-us/dotnet/framework/wpf/controls/index`](https://docs.microsoft.com/en-us/dotnet/framework/wpf/controls/index)找到它。

在这里，你将找到每个控件的完整详细信息、各种代码示例（XAML、C#以及 VB），以及有关控件继承链、实现的接口和应用的属性的信息。请务必花时间查阅本章中讨论的控件以获取完整详细信息。

## Visual Studio WPF 设计器简要回顾

这些标准 WPF 控件中的大部分都打包在`PresentationFramework.dll`程序集的`System.Windows.Controls`命名空间中。当你使用 Visual Studio 构建 WPF 应用程序时，只要将 WPF 设计器作为活动窗口打开，你就会在工具箱中找到大多数这些常见控件。

与使用 Visual Studio 创建的其他 UI 框架类似，你可以将这些控件拖放到 WPF 窗口设计器上，并使用属性窗口（你在第 24 章中已了解）进行配置。虽然 Visual Studio 会为你生成大量 XAML，但手动编辑标记也并不罕见。让我们回顾一下基础知识。

### 使用 Visual Studio 处理 WPF 控件

你可能还记得第 24 章中提到，当你将 WPF 控件放置到 Visual Studio 设计器上时，你需要通过属性窗口（或直接通过 XAML）设置`x:Name`属性，因为这允许你在相关的 C#代码文件中访问该对象。你可能还记得，你可以使用属性窗口的事件选项卡为选定的控件生成事件处理程序。因此，你可以使用 Visual Studio 为简单的`Button`控件生成以下标记：

```xml
<Button x:Name="myButton" Content="Click Me!" />
```

在这里，你将`Button`的`Content`属性设置为一个简单的字符串，其值为`"Click Me!"`。然而，得益于 WPF 控件内容模型，你可以制作一个包含以下复杂内容的`Button`：

你可能还记得，派生自 `ContentControl` 类的直接子元素就是隐式内容；因此，在指定复杂内容时，你无需显式定义 `Button.Content` 作用域。你可以直接编写如下代码：

无论哪种情况，你都将按钮的 `Content` 属性设置为一个包含相关项的 `StackPanel`。你也可以使用 Visual Studio 设计器来编写这种复杂内容。在为内容控件定义了布局管理器之后，你可以在设计器上选中它，将其作为内部控件的放置目标。此时，你可以使用“属性”窗口编辑每个控件。如果你使用“属性”窗口来处理 `Button` 控件的 `Click` 事件（如之前的 XAML 声明所示），IDE 将生成一个空的事件处理程序，你可以在其中添加自己的自定义代码，如下所示：

```
private void btnMyButton_Click(object sender, RoutedEventArgs e)
{
MessageBox.Show("You clicked the button!");
}
```

## 使用文档大纲编辑器

你应该还记得上一章的内容，Visual Studio 的“文档大纲”窗口（可以通过“视图”➤“其他窗口”菜单打开）在设计具有复杂内容的 WPF 控件时非常有用。该窗口会为你正在构建的 `Window` 显示 XAML 的逻辑树，如果你单击其中任意节点，该节点会在可视化设计器和 XAML 编辑器中自动被选中，以便进行编辑。

在当前版本的 Visual Studio 中，“文档大纲”窗口还提供了一些你可能觉得有用的额外功能。在任何节点的右侧，你会找到一个看起来像眼球的图标。当你切换此按钮时，你可以选择在设计器上隐藏或显示某个项，这在你想专注于编辑特定部分时非常有用（请注意，这不会在运行时隐藏该项；它仅在设计器图面上隐藏项）。

在“眼球图标”旁边，是第二个切换按钮，它允许你在设计器上锁定某个项。正如你可能猜到的，当你希望确保自己（或你的同事）不会意外更改某个项的 XAML 时，这会很有帮助。实际上，锁定项会使其在设计时变为只读（不过，你显然可以在运行时更改对象的状态）。

## 使用面板控制内容布局

WPF 应用程序通常包含大量 UI 元素（例如，用户输入控件、图形内容、菜单系统和状态栏），这些元素需要在各个窗口中良好地组织。放置好 UI 元素后，你需要确保当最终用户调整窗口大小或窗口的某一部分（例如在拆分窗口的情况下）时，它们能按预期行为运行。为了确保 WPF 控件在宿主窗口中保持其位置，你可以利用多种面板类型（也称为布局管理器）。

默认情况下，使用 Visual Studio 创建的新 WPF `Window` 会使用 `Grid` 类型的布局管理器（稍后会详细介绍）。不过，现在假设有一个未声明布局管理器的 `Window`，如下所示：

当你直接在未使用面板的窗口中声明控件时，该控件会位于容器的正中心。考虑以下简单的窗口声明，其中包含一个 `Button` 控件。无论你如何调整窗口大小，该 UI 小部件始终与客户区的四个边保持等距。`Button` 的大小由其分配的 `Height` 和 `Width` 属性决定。

你可能还记得，如果你尝试将多个元素直接放置在 `Window` 的作用域内，将会收到标记和编译时错误。这些错误的原因是，一个窗口（或者任何 `ContentControl` 的后代）只能将单个对象分配给其 `Content` 属性。因此，以下 XAML 会产生标记和编译时错误：

```

! ->

```

显然，一个只能包含单个控件的窗口几乎没什么用。当一个窗口需要包含多个元素时，这些元素必须被安排在任何数量的面板中。面板将包含代表窗口的所有 UI 元素，然后面板本身作为单个对象分配给 `Content` 属性。

`System.Windows.Controls` 命名空间提供了许多面板，每个面板都控制着子元素如何被维护。你可以使用面板来建立控件在最终用户调整窗口大小时的行为方式：控件是保持在设计时放置的确切位置，还是从左到右水平重新排列，或者从上到下垂直重新排列，等等。

你也可以在其他面板内混合使用面板控件（例如，一个包含其他项 `StackPanel` 的 `DockPanel`），以提供极大的灵活性和控制力。表 25-2 记录了一些常用 WPF 面板控件的作用。

**表 25-2. 核心 WPF 面板控件**

| 面板控件 | 作用说明 |
| --- | --- |
| `Canvas` | 提供经典的内容放置模式。项目在设计时放置在哪里，就保持在哪里。 |
| `DockPanel` | 将内容锁定到面板的指定侧（`Top`、`Bottom`、`Left` 或 `Right`）。 |
| `Grid` | 在表格网格内维护的一系列单元格中排列内容。 |
| `StackPanel` | 根据 `Orientation` 属性的指示，以垂直或水平方式堆叠内容。 |
| `WrapPanel` | 从左到右定位内容，在包含框的边缘处将内容换行到下一行。后续排序根据 `Orientation` 属性的值，依次从上到下或从右到左进行。 |

在接下来的几节中，你将通过将一些预定义的 XAML 数据复制到你已在第 24 章安装的 `kaxaml.exe` 应用程序中，来学习如何使用这些常用的面板类型。你可以在第 25 章代码下载文件夹的 `PanelMarkup` 子文件夹中找到所有这些独立的 XAML 文件。使用 Kaxaml 时，要模拟调整窗口大小，请更改标记中 `Page` 元素的高度或宽度。

### 在 Canvas 面板中定位内容

如果你有 WinForms 背景，你可能会对 `Canvas` 面板感到最熟悉，因为它允许对 UI 内容进行绝对定位。如果最终用户将窗口调整到比 `Canvas` 面板维护的布局区域更小的尺寸，那么内部内容将不可见，直到容器被拉伸到等于或大于 `Canvas` 区域的大小。

要向 `Canvas` 添加内容，你首先需要在开始和结束 `Canvas` 标签的作用域内定义所需的控件。接下来，为每个控件指定左上角的位置；这是使用 `Canvas.Top` 和 `Canvas.Left` 属性开始渲染的位置。你可以通过设置每个控件的 `Height` 和 `Width` 属性来间接指定右下角区域，或者直接使用 `Canvas.Right` 和 `Canvas.Bottom` 属性来指定。

要查看 `Canvas` 的实际效果，请使用 `kaxaml.exe` 打开提供的 `SimpleCanvas.xaml` 文件。你应该会看到以下 `Canvas` 定义（如果将这些示例加载到 WPF 应用程序中，你需要将 `Page` 标签更改为 `Window` 标签）：

你应该会在屏幕的上半部分看到如图 25-1 所示的窗口。

![A340876_8_En_25_Fig1_HTML.jpg](img/A340876_8_En_25_Fig1_HTML.jpg)

**图 25-1.** Canvas 布局管理器允许对内容进行绝对定位

请注意，你在 `Canvas` 中声明内容的顺序不用于计算位置；相反，位置是基于控件的大小以及 `Canvas.Top`、`Canvas.Bottom`、`Canvas.Left` 和 `Canvas.Right` 属性来确定的。
```