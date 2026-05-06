# 准备工作

屏幕顶部有三个类别。我们感兴趣的组件位于 **Products** 类别中。通过滚动列表、选择屏幕左侧的子类别或使用搜索框，找到以下组件：

- `Visual Studio 2010 SP1`
- `SQL Server Express 2008 R2`
- `ASP.NET MVC 3 Tools Update`

对于每个组件，单击 **Add** 按钮。完成选择后，单击 **Install** 开始下载和安装过程。

> **注意**：使用 `WebPI` 在工作站上安装 `SQL Server Express` 的前提是，你希望开发环境和数据库运行在同一台计算机上。如果你希望它们位于不同的机器上（例如 Adam 的做法），那么只需在你的数据库机器上也运行 `WebPI` 即可。

### 安装可选组件

你可能还想考虑使用以下几个附加组件：`MVC Framework` 源代码、`IIS Express` 和 `SQL Server 2008 Management Studio Express`。本书不要求必须安装它们，但我们发现它们在日常工作中非常有用。

### MVC Framework 源代码

微软发布了 `MVC Framework` 的源代码，以便你可以下载和查看。

使用 `MVC Framework` 并不需要源代码，本书中也不会引用源代码，但是当你遇到无法解决的问题时，能够查阅源代码会非常有价值。

你可以从 [`aspnet.codeplex.com`](http://aspnet.codeplex.com) 获取 `MVC Framework` 源代码。微软用于发布源代码的许可证是合理的，但你应该确保自己愿意接受所施加的限制。

### IIS Express

`Visual Studio` 包含一个可用于运行和调试 `MVC Framework` 应用程序的 Web 服务器。在大多数情况下，它能满足你的所有需求，本书将全程使用它。

尽管内置服务器（称为 `ASP.NET Development Server`）很有用，但它不支持 `IIS` 中可用的全部选项。举个简单的例子，内置服务器不支持安全套接字层（`SSL`）。在开发应用程序时，可以使用完整的非 Express 版本的 `IIS`，但这样会失去 `ASP.NET Development Server` 与 `Visual Studio` 的紧密集成。

另一种选择是使用 `IIS Express`，它兼具内置服务器的紧密集成和 `IIS` 的完整功能集。`IIS Express` 仍然是一个开发服务器——这意味着你不应尝试用它向真实用户交付应用程序——但它使开发过程与应用程序部署后的运行方式更加一致。你可以通过安装 `Visual Studio 2010 Service Pack 1` 来获取 `IIS Express`。

### SQL Server 2008 R2 Management Studio Express

本书中执行的所有数据库操作都可以通过 `Visual Studio` 完成，但对于更广泛的数据库管理，我们喜欢使用 `SQL Server` 管理工具。你可以通过 `WebPI` 工具获取 `SQL Server 2008 Management Studio`。

### 准备服务器

工作站只是 `MVC` 宇宙的一部分。你还需要一个可以部署应用程序的服务器。`MVC Framework` 应用程序必须部署到 `IIS`，这是微软的应用程序服务器。

> **提示**：如果你迫不及待地想开始使用 `MVC Framework`，可以跳过本章这一部分的说明，等到准备部署应用程序时，再按照第 23 章的说明进行操作。

`IIS` 包含在大多数 Windows 版本中，包括客户端版本，如 `Windows Vista` 和 `Windows 7`。我们不建议将 `MVC` 应用程序部署到客户端操作系统上。

这些 Windows 版本存在一些相当根本的限制，使得它们只适合最小和最简单的 Web 应用程序。我们建议你使用 `Windows Server`。在撰写本书时，当前版本是 `Windows Server 2008 R2`，它附带 `IIS` 版本 7.5，我们将提供针对此版本的说明。

> **注意**：可以将 `MVC 3` 应用程序部署到 `IIS` 版本 6（即 `Windows Server 2003` 和 `2003 R2` 附带的版本）。本书不打算介绍 `IIS 6`，但部署演练可在 [`haacked.com/archive/2008/11/26/asp.net-mvc-on-iis-6-walkthrough.aspx`](http://haacked.com/archive/2008/11/26/asp.net-mvc-on-iis-6-walkthrough.aspx) 找到。

在接下来的章节中，我们仅描述配置服务器以便部署和运行 `MVC Framework` 应用程序所需的最少步骤：启用 Web 服务器角色、安装 `.NET Framework` 版本 4 和 `Web Deployment Tool`，以及设置 Web 部署。我们假设你使用的是全新安装的 `Windows Server`。有关在生产环境中部署 `Windows Server` 和 `IIS` 的最佳实践信息，请访问 [`www.iis.net`](http://www.iis.net) 的 `IIS` 学习中心，那里有大量的参考信息。

> **使用托管服务**
>
> 运行自己的服务器的另一种选择是使用托管服务提供商运营的服务器。`ASP.NET` 应用程序托管市场非常活跃且竞争激烈。你可以从无数配置中进行选择，价格范围广泛——从强大的专用服务器到与他人共享基础设施。
>
> 当你与托管服务提供商签约时，你会收到有关管理所购买服务和部署应用程序的说明。确保你的提供商支持 `ASP.NET 4`。提供商是否在其服务器上安装了 `MVC 3 Framework` 并不重要。对此有一个很好的变通方法，我们将在第 23 章中解释。

### 启用 Web 服务器角色

第一步是在 `Windows Server` 上启用 Web 服务器（`IIS`）角色。打开服务器管理器工具，从 **Rules Summary** 部分选择 **Add Roles**，如图 2-4 所示。

![Image 6](img/index-26_1.png)

*图 2-4. 向 Windows Server 添加角色*

将启动添加角色向导。你将看到可用角色列表（角色集取决于你使用的 `Windows Server 2008 R2` 版本）。选中 **Web Server (IIS)** 角色的复选框，然后单击 **Next** 按钮。

继续完成向导，直到到达 Web 服务器（`IIS`）角色可用的角色服务列表。确保选中以下服务：

- `ASP.NET`（在应用程序开发类别中）
- `Management Service`（在管理工具类别中）

`ASP.NET` 角色服务是必不可少的。没有它，你就无法安装和运行 `MVC Framework` 应用程序。`Management Service` 角色服务是使用 `Web Deployment Tool` 所必需的，我们接下来将安装它。

继续完成向导，直到到达将启用的角色和角色服务摘要页面。在该页面上，单击 **Install** 按钮。

安装过程完成后，你应该能够使用浏览器测试 `IIS` 的基本功能。导航到服务器的默认 URL，可以从服务器本身（`http://localhost`）或从另一台机器（`http://mywindowsserver`）访问。如果一切安装正确，你将看到 `IIS 7.5` 欢迎页面，如图 2-5 所示。

![Image 7](img/index-27_1.jpg)

*图 2-5. IIS 欢迎页面*

### 安装附加组件

下一步是在服务器上使用 `WebPI` 获取并安装额外的软件组件。你只需要两个组件：

- `.NET Framework` 版本 4
- `Web Deployment Tool 2.0`

`MVC Framework` 依赖于 `.NET 4`，这使得它成为本书示例的先决条件。



### 我们在第 23 章演示了如何执行 Web 部署。使用`Web Deployment Tool`只是部署 MVC 应用程序的方法之一，但如果你想跟随本书的演示操作，就需要安装这个组件。

你也可以在此处选择`SQL Server Express 2008 R2`选项。如果安装`SQL Server Express`，系统会提示你选择身份验证模式。请选择`混合模式身份验证`，并为`sa`账户创建密码。请务必记下这个密码。

## 第 2 章：准备工作

`MVC Framework`被列为可选组件可能看起来有些奇怪，但你可以选择在部署应用程序时将框架库包含在应用中。当将应用程序部署到不受你控制的服务器时，这一功能尤其有用。我们将在第 23 章演示这一技术。

> **注意** `WebPI`的一个优秀特性是它能处理依赖关系。例如，如果你只选择了`ASP.NET MVC`选项，`.NET 4`将会被自动选中并安装。

如果你没有专用的数据库服务器，可以在运行`IIS`的同一台服务器上安装`SQL Server`。此步骤为可选，但在第 23 章中，我们将演示如何将数据库作为应用程序部署过程的一部分进行部署，为此你需要一个`SQL Server`实例。

### 设置 Web 部署

在第 23 章中，我们将演示如何使用`Web Deployment`功能将`MVC Framework`应用程序部署到服务器。不过，在此之前，你需要配置`IIS`以接受此类请求。

> **注意** 我们正在配置`Web Deployment`，以便服务器上的任何管理员账户都可以用来部署我们的`MVC Framework`应用程序。将此过程委托给非管理员账户是一个繁琐的过程。如需全面的教程，请参阅 [`learn.iis.net/page.aspx/984/configure-web-deploy`](http://learn.iis.net/page.aspx/984/configure-web-deploy)。

打开`Internet Information Service (IIS) 管理器`工具，该工具可在`开始`菜单中找到。在窗口左侧的连接面板中，选择服务器。服务器将以名称标识。我们的服务器名为`WIN-2008R2`，如图 2-6 所示。

![图 8](img/index-29_1.png)

*图 2-6. 使用 IIS 管理器工具*

双击`管理服务委派`图标，你可以在窗口主区域向下滚动到`管理`部分找到它（见图 2-6）。点击`编辑功能设置`链接，确保选中`允许管理员绕过规则`选项，如图 2-7 所示。点击`确定`关闭对话框。

![图 9](img/index-30_1.jpg)

*图 2-7. 编辑管理服务委派功能设置*

点击`返回`按钮，回到服务器的`管理`主页。双击`管理服务`图标，勾选`启用远程连接`选项，然后点击`启动`链接，如图 2-8 所示。

![图 10](img/index-31_1.png)

*图 2-8. 启用管理服务*

> **注意** 重启服务器后，`管理服务`不会自动启动。要解决此问题，请转到`服务`控制面板，将`Web 管理服务`的`启动类型`更改为`自动`或`自动(延迟启动)`。

要测试`Web Deployment`功能是否正常工作，请打开浏览器并导航至以下 URL：

`https://<服务器名称>:8172/MsDeploy.axd`

`Web Deployment`服务需要安全连接（这就是我们请求`https`而非普通`http`的原因），并在端口`8172`上运行。如果一切正常，你将看到一个证书警告，然后系统会提示输入用户名和密码。（如果没有看到用户名和密码提示，最可能的原因是防火墙阻止了端口`8172`。）

### 获取更多信息

我们力求本书内容全面，但你肯定会遇到我们未能预见和涵盖的问题及情况。以下是我们尝试解决问题时使用的一些资源：

- **微软开发者网络(MSDN)**：这是`.NET`编程的通用优质资源，包含`ASP.NET`和`MVC Framework`的参考信息。`ASP.NET`的覆盖范围非常全面，但截至撰写本书时，`MVC Framework`的相关资料还比较少。
- **MVC Framework 源代码**：我们经常查阅`MVC Framework`的源代码，该代码可从`CodePlex`网站 [`aspnet.codeplex.com`](http://aspnet.codeplex.com) 获取。你将了解到，`MVC Framework`依赖于一组约定，而源代码是了解这些约定如何表达的权威参考。
- **ASP.NET 网站**：关于`ASP.NET`所有内容的主网站是 [`www.asp.net`](http://www.asp.net)。那里有一些不错的教程。此外，微软开发团队部分成员撰写的博客也值得一读，可以获取解决常见问题的技巧和方案。
- **IIS 网站**：`IIS`应用服务器拥有众多功能，其中许多与`MVC Framework`无关。如果你想了解更多关于设置和运行`IIS`的信息，可以在 [`www.iis.net`](http://www.iis.net) 找到大量资料。
- **jQuery 网站**：你将了解到，`MVC Framework`使用了`jQuery` JavaScript 库。如果你想直接使用`jQuery`，可以在 [`jQuery.com`](http://jQuery.com) 和 [`jQueryUI.com`](http://jQueryUI.com) 找到完整详情。
- **stackoverflow.com 网站**：我们最喜欢的编程网站之一是 [`stackoverflow.com`](http://stackoverflow.com)，这是一个由社区管理的编程问答中心，涵盖所有编程问题，包括`MVC Framework`相关问题。

### 总结

在本章中，我们介绍了设置工作站和为服务器执行基本配置的内容。在下一章中，我们将演示如何创建一个简单的`MVC 3`应用程序。到本书末尾的第 23 章，你将准备好将`MVC Framework`应用程序部署到你的服务器上。

![图 11](img/index-33_1.jpg)

## 第 3 章：你的第一个 MVC 应用程序

欣赏软件开发框架的最佳方式就是直接上手使用它。在本章中，你将使用`ASP.NET MVC Framework`创建一个简单的数据输入应用程序。我们将循序渐进，以便你了解`ASP.NET MVC`应用程序是如何构建的。为简单起见，我们暂时跳过一些技术细节；但别担心——如果你是`MVC`新手，你会发现很多有趣的内容。当我们使用某些内容而未加解释时，我们会提供参考章节，你可以在那里找到所有细节。

### 创建新的 ASP.NET MVC 项目

我们将从在`Visual Studio`中创建一个新的`MVC`项目开始。从`文件`菜单中选择`新建项目`，打开`新建项目`对话框。如果你选择`Web`模板，你会看到`MVC 3`安装程序创建了一个名为`ASP.NET MVC 3 Web 应用程序`的新项，如图 3-1 所示。

*图 3-1. Visual Studio MVC 3 项目模板*

![图 12](img/index-34_1.png)

> **警告** `MVC 3`安装程序不会移除`MVC`版本 2，因此你也会看到旧模板与新模板并存。创建新项目时，请小心选择正确的模板。

将新项目名称设置为`PartyInvites`，然后点击`确定`按钮继续。你将看到另一个对话框，如图 3-2 所示，要求你在三种不同类型的`MVC`项目模板中进行选择。

*图 3-2. 选择 MVC 3 项目类型*

`空`选项创建的项目仅包含`MVC 3`应用程序所需的最少文件和文件夹。



