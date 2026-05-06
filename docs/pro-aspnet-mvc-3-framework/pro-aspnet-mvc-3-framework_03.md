# 准备工作

在开始开发 MVC 框架应用程序之前，你需要做好准备。在本章中，我们将介绍所需的工具，同时逐步完成开发工作站的准备和部署服务器的配置。

### 准备工作站

MVC 框架开发需要一小套基本工具。这些工具包括 `Visual Studio 2010`、`Web 平台安装程序`，以及像 `IIS Express` 这样的可选组件。在这里，我们将解释如何安装每一个组件。

### 安装 Visual Studio 2010

为使用 MVC 框架进行开发而准备工作站的第一步是安装 `Visual Studio 2010`。Visual Studio 是微软的集成开发环境（IDE），如果你之前为微软平台做过任何开发，很可能已经使用过这个工具。

微软生产了一系列不同的 `Visual Studio 2010` 版本，每个版本都有不同的功能和价格。对于本书，你需要以下版本之一：

- `Visual Studio 2010 Professional`
- `Visual Studio 2010 Premium`
- `Visual Studio 2010 Ultimate`

我们所需的功能在所有三个版本中都可用，它们同样适合我们的目的。

像安装任何 Windows 应用程序一样安装 Visual Studio，并确保已安装最新的更新和服务包。

![图 3](img/index-20_1.png)

### 使用 Visual Web Developer Express

微软生产了一套轻量级的 Visual Studio 版本，称为 Express 版本。用于 Web 应用程序开发的 Express 版本称为 `Visual Web Developer 2010 Express`。

微软区分 Express 版本的方法之一是移除内置的测试支持。正如我们将在接下来的章节中解释的那样，测试是 MVC 框架理念中不可或缺的一部分，我们将演示如何使用 Visual Studio 中包含的测试工具进行测试。

要使用 `Web Developer Express` 进行 MVC 框架开发，你需要一个第三方工具来执行测试，例如 `NUnit`（`http://www.nunit.org`）。我们不提供关于安装或使用 NUnit 的任何细节，也无法回答使用 `Web Developer Express` 跟随本书示例的用户提出的问题。简而言之，你*可以*使用 `Web Developer Express` 开发 MVC 框架应用程序，但你会发现跟随本书更具挑战性，如果遇到问题，你需要自行解决。

`Visual Studio 2010 Ultimate Edition` 的完整安装包大小为 7.8GB，包含我们不需要的编程语言和功能。如果你不想占用那么多空间，可以只选择本书所需的组件，如图 2-1 所示。

*图 2-1. 安装所需的 Visual Studio 功能*

我们只需要 `Visual C#` 和 `Visual Web Developer` 功能。默认情况下，Visual Studio 安装过程会包含 `SQL Server 2008 Express`，但我们建议你取消选中此选项，并按照本章后面的说明安装数据库以获取最新版本。

可安装的确切功能集将根据你使用的 Visual Studio 版本和操作系统而有所不同，但只要至少选中图 2-1 中所示的那些选项，你就将拥有 MVC 框架开发所需的一些关键组件。这些组件包括 Visual Studio、.NET Framework 4.0 版，以及我们将使用的一些幕后功能，例如内置的开发应用程序服务器和对单元测试的支持。

> **注意** `Visual Web Developer` 功能会导致 `Visual Studio 2010` 安装程序在你的计算机上安装 MVC 框架版本 2。对此不必担心。我们将在本章后面向你展示如何升级到 MVC 3。

### 安装必备软件

微软在不同的时间表上发布我们需要的某些组件。例如，当 `Visual Studio 2010` 发布时，MVC 框架是版本 2。更新我们所需组件（包括至关重要的 MVC 3 版本）的最简单方法是使用 `Web 平台安装程序`（WebPI）。

`WebPI` 是微软提供的一款免费工具，用于下载和安装整个微软 Web 平台的组件和产品。可用的软件范围很广，包括流行的第三方插件。

要获取 `WebPI`，请访问 `http://microsoft.com/web/downloads` 并点击下载链接，如图 2-2 所示。（微软会不时更改此页面的布局，因此你访问时可能会看到不同的内容。）

![图 4](img/index-22_1.jpg)

*图 2-2. 下载 Web 平台安装程序*

下载并运行安装程序。这个名称有点令人困惑：这是 `WebPI` 的安装程序。该下载是一个常规的 Windows 安装程序，用于安装 `WebPI` 工具。你将使用此工具来下载和安装 Web 应用程序组件。

`WebPI` 将自动启动，你将看到选择窗口，如图 2-3 所示。

![图 5](img/index-23_1.png)

*图 2-3. Web 平台安装程序*



