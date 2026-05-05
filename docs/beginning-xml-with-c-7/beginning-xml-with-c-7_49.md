# 在 .NET 中使用 ASP.NET 服务器控件和 XML

- 使用 ASP.NET 服务器控件定义 Web 用户界面
- 了解 ASP.NET 服务器控件，例如 `XML`、`XML 数据源`、`TreeView`、`Menu` 和 `SiteMap`
- 使用 .NET Framework 的配置系统
- 了解 XML 文档

请注意，尽管本章涵盖的主题范围广泛，但绝非对这些主题进行详尽无遗的论述。此处重点在于简要说明 XML 在 .NET Framework 各个领域中的使用。

## 使用 XAML 定义 WPF 用户界面

在本书中，你一直在开发 Windows 窗体应用程序。如你所知，Windows 窗体是包含显示窗体及事件处理程序所需全部代码的类。因此，用户界面和功能（事件处理程序）这两个关注点被混杂在一起。一种更好的编程方法是将这两个关注点分离到各自的单元中。

Windows Presentation Foundation (WPF) 应用程序正是这样做的。WPF 使用一种名为 XAML（可扩展应用程序标记语言）的特殊 XML 词汇表来定义用户界面。XAML 标记通常位于扩展名为 `.xaml` 的文件中。负责应用程序功能（运行时逻辑，如事件处理程序和方法）的代码则存放在 C# 类中。当你设计 Windows 窗体应用程序的用户界面时，UI 会被转换为 C# 代码。但 WPF 应用程序并非如此。当你在 Visual Studio 中设计 WPF 用户界面时，UI 会被转换为 XAML 标记（而不是 C# 代码）。

XAML 标记是一种 XML 标记，因此遵循 XML 语法的所有规则。你可以在任何 XML/文本编辑器中创建/编辑 XAML 标记，但 Visual Studio 提供了丰富的编辑器来处理它。

为了让你了解 XAML 标记的样子，你将创建一个如图 12-1 所示的 WPF 应用程序。

![A160895_2_En_12_Fig1_HTML.jpg](img/A160895_2_En_12_Fig1_HTML.jpg)

**图 12-1.** 用于管理 `Employees.xml` 的 WPF 应用程序

这个应用程序应该让你感到熟悉，因为你在第 2 章中开发了一个类似的 Windows 窗体应用程序。就应用程序的功能而言，它完全相同——从 `Employees.xml` 文件中添加、更新和删除员工。为了节省篇幅，我们不再讨论其功能。我们主要关注的是 XAML 标记。你可以从本书的源代码下载中获取此应用程序的完整源代码。

要开发此应用程序，请使用 Visual Studio 创建一个新的 WPF 应用程序项目（见图 12-2）。

![A160895_2_En_12_Fig2_HTML.jpg](img/A160895_2_En_12_Fig2_HTML.jpg)

**图 12-2.** 创建新的 WPF 应用程序项目

项目创建完成后，你会注意到其中有两个名为 `App.xaml` 和 `MainWindow.xaml` 的 `.xaml` 文件。我们关注的是 `MainWindow.xaml` 文件，因为它定义了应用程序的用户界面。你可以使用“添加新项”对话框添加 WPF 窗口。

你可以在 Visual Studio 设计器中打开 `MainWindow.xaml` 文件（见图 12-3），并通过两种方式进行编辑：

- 将 WPF 控件从工具箱拖放到设计图面上，并设置其属性。这样做会为你生成相应的 XAML 标记。
- 手动编辑 `.xaml` 文件，并直接将标记（主要由某些元素及其属性组成）添加到其中。设计图面也会反映相应的更改。

准备编辑的 `MainWindow.xaml` 文件如图 12-3 所示。图 12-4 显示了包含 WPF 控件的工具箱。

![A160895_2_En_12_Fig4_HTML.jpg](img/A160895_2_En_12_Fig4_HTML.jpg)

**图 12-4.** 显示 WPF 控件的工具箱

![A160895_2_En_12_Fig3_HTML.jpg](img/A160895_2_En_12_Fig3_HTML.jpg)

**图 12-3.**



