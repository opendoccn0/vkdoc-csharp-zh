# 2. 入门

体验软件开发框架的最佳方式就是直接上手使用它。在本章中，我将解释如何为 ASP.NET Core 开发做准备，以及如何创建并运行一个 ASP.NET Core 应用程序。

## 本书更新

微软为 .NET 和 ASP.NET Core 制定了活跃的开发计划，这意味着当你阅读本书时，可能已经有新版本发布了。要求读者每隔几个月就买一本新书似乎不太公平，尤其是因为大多数变化都相对较小。因此，对于破坏性变更，我会在本书的 GitHub 仓库（`https://github.com/apress/pro-asp.net-core-6`）上发布免费更新。

这种更新方式对我来说（以及对 Apress 来说）是一个持续进行的实验，并且它还在不断演变——尤其是因为我并不知道未来 ASP.NET Core 的主要版本会包含什么内容——但目标是通过补充书中的示例来延长本书的生命周期。

对于更新的具体内容、形式，以及在将其纳入本书新版之前我会持续更新多久，我无法做出任何承诺。请保持开放的心态，并在新版本 ASP.NET Core 发布时查看本书的仓库。如果你对如何改进更新有想法，请发邮件到 `adam@adam-freeman.com` 告诉我。

## 选择代码编辑器

微软为 ASP.NET Core 开发提供了多种工具选择：Visual Studio 和 Visual Studio Code。Visual Studio 是 .NET 应用程序的传统开发环境，它为开发各种应用程序提供了极其丰富的工具和功能。但它可能占用资源多、运行缓慢，而且有些功能过于“热心”，反而会妨碍开发。

Visual Studio Code 是一个轻量级的替代方案，它没有 Visual Studio 那些花哨的功能，但完全能够胜任 ASP.NET Core 开发。

本书中的所有示例都包含针对这两种编辑器的说明，并且 Visual Studio 和 Visual Studio Code 都可以免费使用，因此你可以选择适合自己开发风格的那一款。

如果你是 .NET 开发新手，那么从 Visual Studio 开始。它为创建 ASP.NET Core 开发中使用的不同类型的文件提供了更结构化的支持，这将有助于确保你从代码示例中获得预期的结果。

**注意**

本书描述的是 Windows 上的 ASP.NET Core 开发。虽然在 Linux 和 macOS 上也可以开发和运行 ASP.NET Core 应用程序，但大多数读者使用 Windows，这也是我选择重点介绍的原因。本书中几乎所有的示例都依赖于 LocalDB，这是 SQL Server 提供的一项仅适用于 Windows 的功能，在其他平台上不可用。如果你想在其他平台上学习本书，可以使用第 1 章中的邮箱地址联系我，我会尽力帮助你入门。

### 安装 Visual Studio

ASP.NET Core 6 需要 Visual Studio 2022。我使用的是免费的 Visual Studio 2022 社区版，可从 [`www.visualstudio.com`](http://www.visualstudio.com) 下载。运行安装程序，你将看到如图 2-1 所示的提示。

![](img/338050_9_En_2_Fig1_HTML.jpg)

图 2-1

启动 Visual Studio 安装程序

点击“继续”按钮，安装程序将下载安装文件，如图 2-2 所示。

![](img/338050_9_En_2_Fig2_HTML.jpg)

图 2-2

正在下载 Visual Studio 安装程序文件

下载完安装程序文件后，你将看到一组安装选项，这些选项按工作负载分组。确保勾选了“ASP.NET 和 Web 开发”工作负载，如图 2-3 所示。

![](img/338050_9_En_2_Fig3_HTML.jpg)

图 2-3

选择工作负载

选择窗口顶部的“单个组件”部分，并确保勾选了 SQL Server Express 2019 LocalDB 选项，如图 2-4 所示。这是我将在后续章节中用于存储数据的数据库组件。

![](img/338050_9_En_2_Fig4_HTML.jpg)

图 2-4

确保已安装 LocalDB

点击“安装”按钮，所选工作负载所需的文件将被下载并安装。要完成安装，可能需要重启。

#### 安装 .NET SDK

Visual Studio 安装程序会安装 .NET 软件开发工具包 (SDK)，但它可能不会安装本书示例所需的版本。请访问 [`https://dotnet.microsoft.com/download/dotnet-core/6.0`](https://dotnet.microsoft.com/download/dotnet-core/6.0) 并下载 .NET SDK 6.0.0 版本的安装程序，这是撰写本书时的长期支持版本。运行安装程序；安装完成后，从 Windows 开始菜单打开一个新的 PowerShell 命令提示符，并运行清单 2-1 中所示的命令，该命令将显示已安装的 .NET SDK 列表。

```
dotnet --list-sdks
清单 2-1
列出已安装的 SDK
```

以下是在一台尚未用于 .NET 开发的 Windows 机器上进行全新安装后的输出：

```
6.0.100 [C:\Program Files\dotnet\sdk]
```

如果你一直在使用不同版本的 .NET，你可能会看到更长的列表，如下所示：

```
3.1.101 [C:\Program Files\dotnet\sdk]
5.0.100 [C:\Program Files\dotnet\sdk]
5.0.401 [C:\Program Files\dotnet\sdk]
6.0.100 [C:\Program Files\dotnet\sdk]
```

无论有多少条目，你必须确保其中有一个是 6.0.1xx 版本，最后两位数字可能不同。

### 安装 Visual Studio Code

如果你选择使用 Visual Studio Code，请从 [`https://code.visualstudio.com`](https://code.visualstudio.com) 下载安装程序。不需要特定版本，你应该选择当前的稳定版本。运行安装程序，并确保勾选了“添加到 PATH”选项，如图 2-5 所示。

![](img/338050_9_En_2_Fig5_HTML.jpg)

图 2-5

配置 Visual Studio Code 安装

#### 安装 .NET SDK

Visual Studio Code 安装程序不包含 .NET SDK，需要单独安装。请访问 [`https://dotnet.microsoft.com/download/dotnet-core/6.0`](https://dotnet.microsoft.com/download/dotnet-core/6.0) 并下载 .NET SDK 6.0.0 版本的安装程序，这是撰写本书时的长期支持版本。运行安装程序；安装完成后，从 Windows 开始菜单打开一个新的 PowerShell 命令提示符，并运行清单 2-2 中所示的命令，该命令将显示已安装的 .NET SDK 列表。

```
dotnet --list-sdks
清单 2-2
列出已安装的 SDK
```

以下是在一台尚未用于 .NET 开发的 Windows 机器上进行全新安装后的输出：

```
6.0.100 [C:\Program Files\dotnet\sdk]
```

如果你一直在使用不同版本的 .NET，你可能会看到更长的列表，如下所示：

```
3.1.101 [C:\Program Files\dotnet\sdk]
5.0.100 [C:\Program Files\dotnet\sdk]
5.0.401 [C:\Program Files\dotnet\sdk]
6.0.100 [C:\Program Files\dotnet\sdk]
```

无论有多少条目，你必须确保其中有一个是 6.0.1xx 版本，最后两位数字可能不同。

#### 安装 SQL Server LocalDB

本书中的数据库示例需要 LocalDB，它是 SQL Server 的零配置版本，可以作为 SQL Server Express 版的一部分进行安装，可从 [`https://www.microsoft.com/en-in/sql-server/sql-server-downloads`](https://www.microsoft.com/en-in/sql-server/sql-server-downloads) 免费获取。下载并运行 Express 版安装程序，然后选择“自定义”选项，如图 2-6 所示。

![](img/338050_9_En_2_Fig6_HTML.jpg)

图 2-6

选择 SQL Server 的安装选项

选择“自定义”选项后，系统将提示你选择安装文件的下载位置。点击“安装”按钮，下载将开始。

当系统提示时，选择创建新的 SQL Server 安装选项，如图 2-7 所示。

![](img/338050_9_En_2_Fig7_HTML.jpg)

图 2-7 选择安装选项

按照安装过程进行操作，选择显示的默认选项。当到达“功能选择”页面时，确保勾选了 `LocalDB` 选项，如图 2-8 所示。（你可能希望取消勾选 R 和 Python 的选项，本书中不会用到它们，而且它们下载和安装需要很长时间。）

![](img/338050_9_En_2_Fig8_HTML.jpg)

图 2-8 选择 `LocalDB` 功能

在“实例配置”页面上，选择“默认实例”选项，如图 2-9 所示。

![](img/338050_9_En_2_Fig9_HTML.jpg)

图 2-9 配置数据库

继续按照安装过程进行操作，选择默认值。安装完成后，安装 SQL Server 的最新累积更新。在撰写本书时，最新更新可在 [`https://support.microsoft.com/en-us/topic/kb5005679-cumulative-update-13-for-sql-server-2019-5c1be850-460a-4be4-a569-fe11f0adc535`](https://support.microsoft.com/en-us/topic/kb5005679-cumulative-update-13-for-sql-server-2019-5c1be850-460a-4be4-a569-fe11f0adc535) 获取，但通过搜索 `KB5005679` 更容易访问此 URL。当你阅读本章时，可能已经发布了更新的版本。

警告：跳过更新步骤可能很诱人，但执行此步骤对于从本书示例中获得预期结果非常重要。

## 创建 ASP.NET Core 项目

创建项目最直接的方式是使用命令行。从 Windows 开始菜单打开一个新的 PowerShell 命令提示符，导航到要创建 ASP.NET Core 项目的文件夹，然后运行清单 2-3 中所示的命令。

提示：你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```
dotnet new globaljson --sdk-version 6.0.100 --output FirstProject
dotnet new mvc --no-https --output FirstProject --framework net6.0
dotnet new sln -o FirstProject
dotnet sln FirstProject add FirstProject
清单 2-3 创建新项目
```

第一个命令创建一个名为 `FirstProject` 的文件夹，并向其中添加一个名为 `global.json` 的文件，该文件指定了项目将使用的 .NET 版本；这可以确保你在按照示例操作时获得预期的结果。第二个命令创建一个新的 ASP.NET Core 项目。.NET SDK 包含一系列用于启动新项目的模板，`mvc` 模板是 ASP.NET Core 应用程序可用的选项之一。此项目模板创建一个配置为使用 MVC 框架的项目，MVC 是 ASP.NET Core 支持的应用程序类型之一。不要被选择框架的想法吓倒，也不要担心你没听说过 MVC——读完本书，你将了解每种框架提供的功能以及它们如何协同工作。其余命令创建一个解决方案文件，该文件允许多个项目一起使用。

注意：这是本书中少数几个使用包含占位内容的项目模板的章节之一。我不喜欢使用预定义的项目模板，因为它们会促使开发者将身份验证等重要功能视为黑盒。本书的目标是让你掌握理解和管理 ASP.NET Core 应用程序各个方面的知识，这就是为什么我从一个空的 ASP.NET Core 项目开始。本章旨在快速入门，`mvc` 模板非常适合这个目的。

## 使用 Visual Studio 打开项目

启动 Visual Studio，点击“打开项目或解决方案”按钮，如图 2-10 所示。

![](img/338050_9_En_2_Fig10_HTML.jpg)

图 2-10 打开 ASP.NET Core 项目

导航到 `FirstProject` 文件夹，选择 `FirstProject.sln` 文件，然后点击“打开”按钮。Visual Studio 将打开项目并在解决方案资源管理器窗口中显示其内容，如图 2-11 所示。项目中的文件由项目模板创建。

![](img/338050_9_En_2_Fig11_HTML.jpg)

图 2-11 在 Visual Studio 中打开项目

## 使用 Visual Studio Code 打开项目

启动 Visual Studio Code，选择“文件” ➤ “打开文件夹”。导航到 `FirstProject` 文件夹，点击“选择文件夹”按钮。Visual Studio Code 将打开项目并在资源管理器窗格中显示其内容，如图 2-12 所示。（Visual Studio Code 默认的深色主题在页面上显示效果不佳，因此本书的截图已切换为浅色主题。）

![](img/338050_9_En_2_Fig12_HTML.jpg)

图 2-12 在 Visual Studio Code 中打开项目

首次在 Visual Studio Code 中打开 .NET 项目时，需要进行额外配置。第一步是点击资源管理器窗格中的 `Program.cs` 文件。这将触发 Visual Studio Code 的提示，要求安装 C# 开发所需的功能，如图 2-13 所示。如果你之前从未打开过 C# 项目，将会看到一个提示，询问是否安装所需的资产，同样如图 2-13 所示。

![](img/338050_9_En_2_Fig13_HTML.jpg)

图 2-13 安装 Visual Studio Code C# 功能

根据情况点击“安装”或“是”按钮，Visual Studio Code 将下载并安装 .NET 项目所需的功能。

## 运行 ASP.NET Core 应用程序

Visual Studio 和 Visual Studio Code 都可以直接运行项目，但本书通篇使用命令行工具，因为它们更可靠、工作更一致，有助于确保你从示例中获得预期的结果。

创建项目时，会在 `Properties` 文件夹中生成一个名为 `launchSettings.json` 的文件，正是这个文件决定了 ASP.NET Core 用于监听 HTTP 请求的 HTTP 端口。在你选择的编辑器中打开此文件，并将其包含的 URL 中的端口更改为 5000，如清单 2-4 所示。

```
{
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:5000",
      "sslPort": 0
    }
  },
  "profiles": {
    "FirstProject": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "applicationUrl": "http://localhost:5000",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": true,
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
清单 2-4 在 `Properties` 文件夹的 `launchSettings.json` 文件中设置 HTTP 端口
```

只有 `profiles` 部分中的 URL 会影响 .NET 命令行工具，但为了避免任何问题，我更改了这两个 URL。从 Windows 开始菜单打开一个新的 PowerShell 命令提示符；导航到 `FirstProject` 项目文件夹（即包含 `FirstProject.csproj` 文件的文件夹），然后运行清单 2-5 中所示的命令。

```
dotnet run
清单 2-5 启动示例应用程序
```

`dotnet run` 命令会编译并启动项目。应用程序启动后，打开一个新的浏览器窗口并请求 `http://localhost:5000`，将产生如图 2-14 所示的响应。

![](img/338050_9_En_2_Fig14_HTML.jpg)

图 2-14 运行示例项目

完成后，使用 `Control+C` 停止 ASP.NET Core 应用程序。

### 理解终结点

在 ASP.NET Core 应用程序中，传入的请求由终结点处理。图 2-14 中生成响应的终结点是一个操作，即用 C# 编写的方法。操作定义在控制器中，控制器是一个派生自内置控制器基类 `Microsoft.AspNetCore.Mvc.Controller` 的 C# 类。

控制器定义的每个公共方法都是一个操作，这意味着你可以调用该操作方法来处理 HTTP 请求。ASP.NET Core 项目的惯例是将控制器类放在名为 `Controllers` 的文件夹中，该文件夹由用于设置项目的模板创建。

项目模板向 `Controllers` 文件夹添加了一个控制器，以帮助快速启动开发。该控制器定义在名为 `HomeController.cs` 的类文件中。控制器类的名称后跟 `Controller` 一词，这意味着当你看到名为 `HomeController.cs` 的文件时，你就知道它包含一个名为 `Home` 的控制器，这是 ASP.NET Core 应用程序中使用的默认控制器。

提示：如果控制器和操作这些术语一时难以理解，不必担心。只需继续跟随示例，你就会看到浏览器发送的 HTTP 请求是如何被 C# 代码处理的。

在解决方案资源管理器或资源管理器窗格中找到 `HomeController.cs` 文件，单击它以打开进行编辑。你将看到以下代码：

```
using System.Diagnostics;
using Microsoft.AspNetCore.Mvc;
using FirstProject.Models;
namespace FirstProject.Controllers;
public class HomeController : Controller {
private readonly ILogger _logger;
public HomeController(ILogger logger) {
_logger = logger;
}
public IActionResult Index() {
return View();
}
public IActionResult Privacy() {
return View();
}
[ResponseCache(Duration = 0, Location = ResponseCacheLocation.None,
NoStore = true)]
public IActionResult Error() {
return View(new ErrorViewModel { RequestId = Activity.Current?.Id
?? HttpContext.TraceIdentifier });
}
}
```

使用代码编辑器，替换 `HomeController.cs` 文件的内容，使其与清单 2-6 匹配。我已删除了除一个方法之外的所有方法，更改了结果类型及其实现，并移除了未使用命名空间的 `using` 语句。

```
using Microsoft.AspNetCore.Mvc;
namespace FirstProject.Controllers {
public class HomeController : Controller {
public string Index() {
return "Hello World";
}
}
}
清单 2-6
更改 Controllers 文件夹中的 HomeController.cs 文件
```

结果是，`Home` 控制器定义了一个名为 `Index` 的单一操作。这些更改不会产生戏剧性的效果，但它们是一个很好的演示。我已更改了名为 `Index` 的方法，使其返回字符串 `Hello World`。使用 PowerShell 提示符，在 `FirstProject` 文件夹中再次运行 `dotnet run` 命令，并使用浏览器请求 `http://localhost:5000`。清单 2-6 中模板创建的项目配置意味着 HTTP 请求将由 `Home` 控制器定义的 `Index` 操作处理。换句话说，该请求将由 `HomeController` 类定义的 `Index` 方法处理。`Index` 方法生成的 `string` 被用作对浏览器 HTTP 请求的响应，如图 2-15 所示。

![](img/338050_9_En_2_Fig15_HTML.jpg)

图 2-15 操作方法的输出

## 理解路由

ASP.NET Core 路由系统负责选择将处理 HTTP 请求的终结点。路由是一种用于决定如何处理请求的规则。创建项目时，会创建一个默认规则以便开始使用。你可以请求以下任何 URL，它们将被分派到 `Home` 控制器定义的 `Index` 操作：

- `/`
- `/Home`
- `/Home/Index`

因此，当浏览器请求 `http://yoursite/` 或 `http://yoursite/Home` 时，它会返回 `HomeController` 的 `Index` 方法的输出。你可以通过更改浏览器中的 URL 来亲自尝试。目前，它将是 `http://localhost:5000/`，但如果你使用的是 Visual Studio，端口部分可能不同。如果你在 URL 后附加 `/Home` 或 `/Home/Index` 并按回车键，你将看到应用程序返回相同的 `Hello World` 结果。

## 理解 HTML 渲染

上一个示例的输出不是 HTML——它只是字符串 `Hello World`。为了对浏览器请求生成 HTML 响应，我需要一个视图，它告诉 ASP.NET Core 如何将 `Index` 方法产生的结果处理成可以发送到浏览器的 HTML 响应。

### 创建并渲染视图

首先需要修改 `Index` 操作方法，如代码清单 2-7 所示。修改部分以粗体标出，这是本书中遵循的惯例，以便读者更容易理解示例。

```
using Microsoft.AspNetCore.Mvc;
namespace FirstProject.Controllers {
public class HomeController : Controller {
public ViewResult Index() {
return View("MyView");
}
}
}
代码清单 2-7
在 Controllers 文件夹的 HomeController.cs 文件中渲染视图
```

当从操作方法返回 `ViewResult` 对象时，我是在指示 ASP.NET Core *渲染*一个视图。我通过调用 `View` 方法并指定要使用的视图名称（即 `MyView`）来创建 `ViewResult`。

使用 `Control+C` 停止 ASP.NET Core，然后使用 `dotnet run` 命令编译并重新启动它。使用浏览器请求 `http://localhost:5000`，您将看到 ASP.NET Core 尝试查找视图，如图 2-16 所示的错误消息。

![](img/338050_9_En_2_Fig16_HTML.jpg)

图 2-16 尝试查找视图

这是一条很有帮助的错误消息。它解释了 ASP.NET Core 无法找到我为操作方法指定的视图，并说明了它查找的位置。视图存储在 `Views` 文件夹中，并按子文件夹组织。例如，与 `Home` 控制器关联的视图存储在名为 `Views/Home` 的文件夹中。不特定于单个控制器的视图存储在名为 `Views/Shared` 的文件夹中。用于创建项目的模板自动添加了 `Home` 和 `Shared` 文件夹，并添加了一些占位视图以启动项目。

如果您使用的是 Visual Studio，请在解决方案资源管理器中右键单击 `Views/Home` 文件夹，然后从弹出菜单中选择“添加 ➤ 新建项”。Visual Studio 将显示一个模板列表，用于向项目添加项。找到“Razor 视图 - 空”项，它位于 ASP.NET Core ➤ Web ➤ ASP.NET 部分，如图 2-17 所示。将新文件的名称设置为 `MyView.cshtml`，然后单击“添加”按钮。Visual Studio 会将名为 `MyView.cshtml` 的文件添加到 `Views/Home` 文件夹，并打开它进行编辑。将文件内容替换为代码清单 2-8 所示的内容。

![](img/338050_9_En_2_Fig17_HTML.jpg)

图 2-17 选择 Visual Studio 项模板

Visual Studio Code 不提供项模板。相反，请在文件资源管理器窗格中右键单击 `Views/Home` 文件夹，然后从弹出菜单中选择“新建文件”。将文件名设置为 `MyView.cshtml`，然后按回车键。文件将被创建并打开进行编辑。添加代码清单 2-8 所示的内容。

提示：很容易将视图文件创建到错误的文件夹中。如果您最终没有在 `Views/Home` 文件夹中得到名为 `MyView.cshtml` 的文件，请将文件拖到正确的文件夹中，或者删除文件并重试。

# Razor 视图与动态输出

## 代码清单 2-8
Views/Home 文件夹中 MyView.cshtml 文件的内容

```cshtml
@{
Layout = null;
}

Index

Hello World (from the view)
```

视图文件的新内容主要是 HTML。例外部分是如下所示的部分：

```cshtml
...
@{
Layout = null;
}
...
```

这是一个将由 Razor 解释的表达式，Razor 是处理视图内容并生成发送到浏览器的 HTML 的组件。Razor 是一个`视图引擎`，视图中的表达式被称为`Razor 表达式`。

代码清单 2-8 中的 Razor 表达式告诉 Razor 我选择不使用布局，布局类似于将发送到浏览器的 HTML 的模板（我将在第 22 章中描述）。要查看创建视图的效果，请使用`Control+C`停止 ASP.NET Core（如果它正在运行），然后使用`dotnet run`命令编译并重新启动应用程序。使用浏览器请求`http://localhost:5000`，您将看到如图 2-18 所示的结果。

![图 2-18 渲染视图](img/338050_9_En_2_Fig18_HTML.jpg)

图 2-18

渲染视图

当我第一次编辑`Index`操作方法时，它返回一个`string`值。这意味着 ASP.NET Core 除了将字符串值原样传递给浏览器外，什么也不做。现在`Index`方法返回一个`ViewResult`，Razor 被用来处理视图并渲染 HTML 响应。Razor 能够找到视图，因为我遵循了标准命名约定，即将视图文件放在名称与包含操作方法的控制器匹配的文件夹中。在这种情况下，这意味着将视图文件放在`Views/Home`文件夹中，因为操作方法是由`Home`控制器定义的。

除了字符串和`ViewResult`对象之外，我还可以从操作方法返回其他结果。例如，如果我返回一个`RedirectResult`，浏览器将被重定向到另一个 URL。如果我返回一个`HttpUnauthorizedResult`，我可以提示用户登录。这些对象统称为`操作结果`。操作结果系统允许您在操作中封装和重用常见的响应。我将在第 19 章中向您详细介绍它们，并解释它们的不同使用方式。

## 添加动态输出

Web 应用程序的全部意义在于构建和显示*动态*输出。操作方法的工作是构建数据并将其传递给视图，以便根据数据值创建 HTML 内容。操作方法通过向`View`方法传递参数来向视图提供数据，如代码清单 2-9 所示。提供给视图的数据称为`视图模型`。

```csharp
using Microsoft.AspNetCore.Mvc;
namespace FirstProject.Controllers {
public class HomeController : Controller {
public ViewResult Index() {
int hour = DateTime.Now.Hour;
string viewModel = hour < 12 ? "Good Morning" : "Good Afternoon";
return View("MyView", viewModel);
}
}
}
```

代码清单 2-9
在 Controllers 文件夹的 HomeController.cs 文件中提供视图模型

此示例中的视图模型是一个`string`，它作为`View`方法的第二个参数提供给视图。代码清单 2-10 更新了视图，使其接收视图模型并在其生成的 HTML 中使用它。

```cshtml
@model string
@{
Layout = null;
}

Index

@Model World (from the view)
```

代码清单 2-10
在 Views/Home 文件夹的 MyView.cshtml 文件中使用视图模型

视图模型的类型使用`@model`表达式指定，使用小写*m*。视图模型值使用`@Model`表达式包含在 HTML 输出中，使用大写*M*。（一开始可能很难记住哪个是小写哪个是大写，但很快就会成为习惯。）

当视图被渲染时，由操作方法提供的视图模型数据会被插入到 HTML 响应中。使用`Control+C`停止 ASP.NET Core，并使用`dotnet run`命令构建并重新启动它。使用浏览器请求`http://localhost:5000`，您将看到如图 2-19 所示的输出（如果您在中午之前跟随此示例，您可能会看到上午的问候语）。

![图 2-19 生成动态内容](img/338050_9_En_2_Fig19_HTML.jpg)

图 2-19

生成动态内容

## 整合各部分

这是一个简单的成果，但此示例揭示了创建基本 ASP.NET Core Web 应用并生成动态响应所需的所有构建块。ASP.NET Core 平台接收 HTTP 请求，并使用路由系统将请求 URL 匹配到端点。在本例中，该端点是`Home`控制器定义的`Index`操作方法。该方法被调用后生成一个`ViewResult`对象，其中包含视图名称和视图模型对象。Razor 视图引擎定位并处理视图，通过计算`@Model`表达式将操作方法提供的数据插入响应中，该响应随后返回至浏览器并展示给用户。当然，还有许多其他可用功能，但这就是 ASP.NET Core 的精髓所在，在阅读本书后续内容时，牢记这一简单流程将大有裨益。

## 本章小结

在本章中，我讲解了如何通过安装 Visual Studio 或 Visual Studio Code 以及 .NET Core SDK 来搭建 ASP.NET Core 开发环境。我向你展示了如何创建一个简单项目，并简要说明了端点、视图和 URL 路由系统如何协同工作。在下一章中，我将向你展示如何创建一个简单的数据录入应用。