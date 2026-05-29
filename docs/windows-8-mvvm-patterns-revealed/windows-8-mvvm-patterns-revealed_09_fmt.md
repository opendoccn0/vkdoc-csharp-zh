# 第 1 章

![image](img/frontdot.jpg)

## 设置 Windows 8 应用程序项目

您是否已经迫不及待地想要通过遵循 MVVM 设计模式开发 FinanceHub Windows 8 应用程序来获得第一次动手体验？本章将指导您设置开发环境，然后我们将使用 Visual Studio Windows 应用商店 `XAML` 模板之一创建一个 FinanceHub Windows 8 应用程序项目，并设置支持基于 MVVM 模式开发的项目结构。让我们开始吧！

## 开发环境

微软已竭尽全力使其下一代集成开发工具集的开发体验更加流畅。您需要遵循四个简单步骤来设置用于开发 Windows 8 应用程序的 `Visual Studio 2012` 开发环境。

1.  安装 Windows 8 操作系统。

2.  安装 `Visual Studio 2012`（本书推荐）或 `Visual Studio 2012 Express for Windows 8`。

3.  设置所需的数据库存储平台。

4.  获取开发者许可证。

## Windows 8 操作系统

第一步是安装 Windows 8。这是强制步骤，对于 Windows 8 应用程序开发，您必须安装 Windows 8 操作系统。如果您尚未安装，请访问 Microsoft Windows 8 主页（[`windows.microsoft.com/en-US/windows/home`](http://windows.microsoft.com/en-US/windows/home)）并在您的机器上安装 Windows 8。

Windows 8 应用程序只能在 Windows 8 平台上运行；因此，重要的是要注意，到目前为止，微软尚未允许为较早的 Windows 操作系统（如 Windows 7 和 Windows Vista）以及服务器端操作系统（如 Windows 2012 服务器和 Windows 2008 服务器）开发 Windows 8 应用程序。

## Visual Studio 开发平台

Windows 8 应用程序开发仅受最新版本的 Visual Studio（`Visual Studio 2012`）支持。您可以选择安装完整版的 `Visual Studio 2012` 或 `Visual Studio 2012 for Windows 8` 的 Express 版本。让我们依次看看这两个选项。

![image](img/sq.jpg) **注意**   本书中我使用了 `Visual Studio 2012 Ultimate` 版本。但是，您可以使用下面提到的任何 `Visual Studio 2012` 版本来开发本书中的项目。

### Visual Studio 2012

您可以使用 `Visual Studio 2012 Ultimate`、`Premium` 或 `Professional` 版本来构建企业级业务应用程序。安装 `Visual Studio 2012`（上述版本之一——基于您可用的许可证），它还将安装以下开发 Windows 8 应用程序所需的组件：

*   Windows 8 SDK

*   Blend for Visual Studio

*   Windows 8 `XAML` 和 `JavaScript` 项目模板

### Visual Studio 2012 版本功能对比

`Visual Studio Ultimate 2012`版本包含所有领域的所有可能功能。与 Ultimate 版本相比，`Premium`版本在调试和诊断、测试工具以及架构和建模领域缺少部分功能。而`Professional`版本在调试和诊断、集成环境、测试、工具、架构和建模、`Team Foundation Server`、用于生产用途的软件和服务以及用于开发和测试的软件等领域缺少更多功能。

![image](img/sq.jpg) **注意** 有关上述不同领域之间`Visual Studio 2012`各版本功能对比的详细信息，请访问微软网站：[`www.microsoft.com/visualstudio/11/en-us/products/compare`](http://www.microsoft.com/visualstudio/11/en-us/products/compare)。

### Visual Studio 2012 Express for Windows 8

您也可以使用`Visual Studio 2012 Express for Windows 8`来构建专业的`Windows 8`应用程序。`Express Visual Studio`版本对开发者免费。从微软网站（[`www.microsoft.com/visualstudio/11/en-us/products/express`](http://www.microsoft.com/visualstudio/11/en-us/products/express)）安装`Visual Studio 2012 Express for Windows 8`，该安装程序还将安装开发`Windows 8`应用程序所需的以下组件：

*   `Windows 8 SDK`

*   `Blend for Visual Studio`

*   `Windows Store XAML`和`JavaScript`项目模板

## 数据存储

`FinanceHub Windows 8`应用程序需要存储股票投资组合和其他相关信息。在本书中，我们将使用`CSV`（逗号分隔值）文件来存储所需信息以进行演示。然而，对于其他业务线（`LoB`）应用程序，您可以确定使用`SQL Server`或类似的可扩展数据库平台来存储信息是否更合适。

![image](img/sq.jpg) **注意** 请参阅 Jesse Liberty 所著的“Pro Windows 8 Development with XAML and C#”以获取有关如何开发集成数据库的`LoB Windows 8`应用程序的更多信息。访问 [`www.apress.com/microsoft/visual-studio/9781430240471`](http://www.apress.com/microsoft/visual-studio/9781430240471) 获取本书的更多信息。

## 开发者许可证

在将`Windows 8`应用程序提交到`Windows Store`进行测试和认证之前，您必须获得开发者许可证才能开发、构建、安装和测试`Windows 8`应用程序。开发者许可证是免费的，您可以获得一个或多个开发者许可证。有两种方式可以获得开发者许可证：

*   使用`Visual Studio 2012`：当您在机器上安装`Visual Studio 2012`并首次打开它时，系统会要求您获取开发者许可证。

*   使用命令提示符中的`Windows PowerShell`命令：当您尚未安装`Visual Studio 2012`时，通常会使用此方式。

![image](img/sq.jpg) **注意** 请访问微软 MSDN 网站 [`msdn.microsoft.com/en-us/library/windows/apps/hh974578`](http://msdn.microsoft.com/en-us/library/windows/apps/hh974578) 以获取有关开发者许可证的更多详细信息，特别是如果您必须通过命令提示符获取它（本书不涉及此情况）。

## Windows Store 项目模板

`Visual Studio 2012`提供了一些默认的`Windows Store`项目模板，这些模板将帮助您快速启动应用程序开发。您会找到适用于`XAML`和`.NET`语言以及`HTML5`和`JavaScript`的模板。不同语言中一些常见的`Windows 8`商店应用程序项目模板包括：

*   **空白应用** – 项目模板是一个单页项目，不包含任何预定义的控件或布局，即用户界面。

*   **网格应用** – 项目模板是一个多页项目，允许在组项目之间导航，并且组级别的专用页面显示组和相关项目。当您查看应用程序内容的类别（组）集合，然后通过显示选定的类别（组）和相关项目列表等来深入查看详细信息时，可以使用此模板。`Windows 8 App Store`和`Video`应用程序是基于网格模板的应用程序示例。

*   **拆分应用** – 项目模板是一个两页项目，第一页显示组，并允许您选择一个组，该操作将显示第二页，其中包含项目列表以及右侧选定项目的详细信息。当您希望在双列视图中快速查看项目列表和选定项目的详细信息时，可以使用此模板。`Windows`新闻阅读器和电子邮件应用程序是基于拆分模板的应用程序示例。在本书中，我将使用空白应用项目模板来开发`FinanceHub`应用程序，以从头开始演示所有内容。

## 创建 Windows Store XAML 项目 – FinanceHub

本节将使用`Windows Store`空白应用项目模板创建一个`Windows 8 XAML`项目 - `FinanceHub`。接下来，我们将探索并理解项目结构、默认文件和包应用程序清单文件。最后，我们将创建支持使用`MVVM`设计模式开发应用程序的新文件夹。在本章结束时，您将拥有一个坚实的基础，在此基础上您将完成本教程的其余部分。

1.  如图 1-1 所示，要创建一个名为`FinanceHub`的新项目，请在`Visual Studio`新建项目窗口的“已安装模板”部分下选择`Visual C#`和`Windows Store`选项。

![9781430249085_Fig01-01.jpg](img/9781430249085_Fig01-01.jpg)

图 1-1. 使用空白应用项目模板在`Visual Studio 2012`中创建`Windows Store XAML`项目

2.  您将看到一组`XAML`项目模板，从中选择“空白应用（`XAML`）”选项。

3.  将项目名称设置为`FinanceHub`，选择合适的位置，然后单击“确定”创建项目。

您将看到创建了一个名为`FinanceHub`的新文件夹，并且项目创建在该文件夹下。

## 探索 FinanceHub 项目

如果您打开`FinanceHub`项目并查看“解决方案资源管理器”窗口，您会发现一个熟悉的`WPF`和`Silverlight`风格的项目结构，如图 1-2 所示。

![9781430249085_Fig01-02.jpg](img/9781430249085_Fig01-02.jpg)

图 1-2. 默认的`FinanceHub`项目结构

## 项目结构

您将看到一些熟悉的`XAML`项目结构，以及为`Windows 8`应用程序引入的一些新内容。让我们快速了解一下它们：

*   `App.xaml` 和 `MainPage.xaml` 及其相关的代码隐藏文件与其他 WPF 和 Silverlight XAML 项目类似。

*   在 `Common` 文件夹下有一个辅助文件 `StandardStyle.xaml`，其中包含 Windows 8 应用程序布局通用的一组样式。

*   在 `Assets` 文件夹下存在一组 4 个 PNG 图标图像，这些图像被应用程序清单使用，用于定义默认的应用程序徽标（在开始屏幕上显示的大、小应用程序徽标，以及在 Windows 应用商店中显示的应用程序徽标）和启动屏幕（在应用程序启动时显示）。

*   Visual Studio 2012 支持添加对整个 SDK 的引用，而不是单个程序集。因此，您会默认看到 `References` 文件夹包含两个 SDK 文件，它们实际上引用了作为附加 SDK 一部分的所有程序集。第一个 SDK 引用是针对 Windows 8 应用的 .NET，它本质上引用了所有新的 Windows 8 API。第二个 SDK 引用是针对 Windows SDK，它引用了所有 .NET Windows 系统程序集文件。

*   在 `Properties` 文件夹下，您会看到一个 `AssemblyInfo.cs` 文件，其中包含关于应用程序的常规信息。

## 包应用程序清单文件

`Package.appxmanifest` 文件是一个重要文件，它定义了运行时配置属性，并启用了 Windows 8 应用程序部署包的功能。当您在 Visual Studio 2012 中打开此文件时，它会以一个包含四个选项卡的窗口形式打开：应用程序 UI、功能、声明和打包。

### 应用程序 UI 选项卡

图 1-3 显示了应用程序 UI 选项卡，它允许您设置描述应用程序的属性。应用程序属性包括应用程序入口点、启动图标、首选应用程序方向和应用程序启动屏幕定义。它引用了存储在项目 `Assets` 文件夹下的图像。

![9781430249085_Fig01-03.jpg](img/9781430249085_Fig01-03.jpg)

图 1-3. 应用程序 UI 选项卡

### 功能选项卡

图 1-4 显示了功能选项卡，该选项卡是为 Windows 8 应用程序引入的。此选项卡将启用应用程序功能，例如访问文档库、Internet、麦克风、位置和网络摄像头。您必须勾选关联的复选框才能在应用程序执行期间启用此功能。

![9781430249085_Fig01-04.jpg](img/9781430249085_Fig01-04.jpg)

图 1-4. 功能选项卡

![image](img/sq.jpg) **注意** 即使您已经编写了与该功能相关的代码，但未在“功能”选项卡下选择相关功能，该功能对于已部署的应用程序也是不可用的。

### 声明选项卡

图 1-5 显示了声明选项卡，该选项卡是为 Windows 8 应用程序引入的。此选项卡允许您添加声明并指定相关属性，从而使您的应用程序能够与其他应用程序（如搜索合约）集成。搜索合约允许您向应用程序添加搜索窗格，并且您可以在应用程序内容内部以及跨应用程序内容进行搜索。它还将允许其他应用程序搜索您的应用程序内容。

![9781430249085_Fig01-05.jpg](img/9781430249085_Fig01-05.jpg)

图 1-5. 声明选项卡

### 打包选项卡

图 1-6 显示了打包选项卡，它描述了应用程序部署包，允许您更新关键的包属性，例如包标识 ID、Windows 应用商店徽标（图像添加在 `Assets` 文件夹下）、应用程序版本和发布者信息。

![9781430249085_Fig01-06.jpg](img/9781430249085_Fig01-06.jpg)

图 1-6. 打包选项卡

## 在 FinanceHub 项目中设置 MVVM 架构

到目前为止，我们查看了默认的空白 XAML Windows 应用商店应用程序结构。接下来，我们将添加一些额外的文件夹，以支持使用 MVVM 设计模式设计和开发 FinanceHub 项目。

请添加以下五个文件夹作为占位符，以支持 MVVM 设计模式：

*   `Dependencies` – 此文件夹将包含开发我们的应用程序所需的第三方或自定义依赖程序集。

*   `Infrastructure` – 此文件夹将包含所需的类，并将实现服务以支持松耦合的 MVVM 开发。

*   `Model` – 此文件夹将包含应用程序的模型类。

*   `View` – 此文件夹将包含由应用程序的不同 XAML 控件和页面组成的用户界面定义。

*   `ViewModel` – 此文件夹将包含页面/用户控件的 ViewModel。

图 1-7 显示了 FinanceHub Windows 8 应用程序的最终空白项目结构。

![9781430249085_Fig01-07.jpg](img/9781430249085_Fig01-07.jpg)

图 1-7. 最终的 FinanceHub 应用程序项目结构

如果您此时运行该项目，它将成功编译，您将看到项目正在运行，但没有任何用户界面。

## 总结

您现在已了解如何设置开发环境以开始 Windows 8 应用程序开发。正如您所注意到的，开发 Windows 8 应用程序需要 Windows 8 和 Visual Studio 2012。您甚至可以选择使用 Visual Studio 2012 Express，但我建议使用常规的 Visual Studio 2012 版本之一来开发 LoB Windows 8 应用程序。

本书的第一章以创建 FinanceHub XAML Windows 8 应用程序的骨架结束，该应用程序将在接下来的三章中遵循并实现 MVVM 设计模式。我们在 Visual Studio 2012 中使用了 Windows 应用商店空白 XAML 应用程序项目模板。我们还添加了几个空白文件夹作为占位符，以支持遵循 MVVM 设计模式的开发。

不要忘记下载源代码并访问第 1 章文件夹，查看我们在本章中开发的源代码。

下一章将定义表示层，即应用程序的视图，它将驱动应用程序的用户界面。