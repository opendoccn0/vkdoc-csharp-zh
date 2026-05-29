# 33. 介绍 ASP.NET Core Web 应用程序

这是介绍 ASP.NET Core 的两章中的第一章。如第 31 章所述，ASP.NET MVC 和 ASP.NET Web API 最终在 ASP.NET Core 发布时完全合并为一个框架。MVC 5 和 Web API 之间微妙（以及一些不那么微妙）的差异已经消失。巧合的是，命名差异也消失了。它只是 ASP.NET Core。

ASP.NET Core 构建在.NET Core 之上，提供使用 C#（当然还有 Razor、HTML、JavaScript 等）进行 Web 应用程序和 RESTful 服务的跨平台开发和部署。与 EF Core 一样，ASP.NET Core 不仅仅是移植；它是重建。这使得团队能够显著清理代码库，专注于性能和功能增强。

本章首先为 Web 应用程序构建 ASP.NET Core 解决方案，然后介绍 ASP.NET Core 的功能，最后完成 CarLotMVC 应用程序的收尾工作。

> **注意**：本章假设您具备 ASP.NET MVC 5 的工作知识。如果您不具备，请在继续之前先复习第 28 章。

## ASP.NET Core Web 应用程序模板

与 ASP.NET MVC 5 一样，Visual Studio 附带了一个相当完整的项目模板，用于构建 ASP.NET Core Web 应用程序。此外，还有用于构建专注于 Web API 风格服务的项目、使用 Razor Pages 的项目以及使用 Angular、React 以及 React 和 Redux 的项目的模板。

### 新建项目向导

要创建本章的解决方案，请启动 Visual Studio 并选择**文件** ➤ **新建** ➤ **项目**。在左侧边栏中，在 Visual C#下选择**Web**，选择**ASP.NET Core Web 应用程序**，然后将**名称**更改为`AutoLotMVC_Core2`，如图 33-1 所示。

![A340876_8_En_33_Fig1_HTML.jpg](img/A340876_8_En_33_Fig1_HTML.jpg)

**图 33-1.** 创建新的 ASP.NET Core Web 应用程序

在下一个屏幕上，注意 ASP.NET Core 2.0 和 Visual Studio 2017 v15.3 中可用的新模板。这些列在表 33-1 中。

**表 33-1.** ASP.NET Core 2.0 模板

| 选项 | 含义 |
| --- | --- |
| 空 | 用于创建 ASP.NET Core 应用程序的空项目模板。 |
| Web API | 用于创建 RESTful 服务的项目模板，带有示例控制器。也可用于 MVC 应用程序。 |
| Web 应用程序 | 用于使用 Razor Pages 创建 Web 应用程序的项目模板，带有示例内容。 |
| Web 应用程序（模型-视图-控制器） | 用于创建带有视图和控制器的 ASP.NET Core 应用程序的项目模板，带有示例。也可用于构建 RESTful 服务。 |
| Angular | 用于创建带有 Angular 的 ASP.NET Core 应用程序的项目模板。 |
| React.js | 用于创建带有 React.js 的 ASP.NET Core 应用程序的项目模板。 |
| React.js 和 Redux | 用于创建带有 React.js 和 Redux 的 ASP.NET Core 应用程序的项目模板。 |

选择**Web 应用程序（模型-视图-控制器）**模板。取消选中**启用 Docker 支持**，并将身份验证设置为**无身份验证**，如图 33-2 所示。

![A340876_8_En_33_Fig2_HTML.jpg](img/A340876_8_En_33_Fig2_HTML.jpg)

**图 33-2.** 选择 Web 应用程序（模型-视图-控制器）项目模板

Docker 是一种容器化技术，超出了本书的讨论范围。你可以在 [`https://docs.microsoft.com/en-us/azure/vs-azure-tools-docker-hosting-web-apps-in-docker`](https://docs.microsoft.com/en-us/azure/vs-azure-tools-docker-hosting-web-apps-in-docker) 找到更多信息。

## ASP.NET Core 项目组织

ASP.NET Core 项目的结构与 MVC 5 应用程序有所不同。新结构有了很大改进，将内容与代码分离。`wwwroot` 文件夹包含客户端内容，例如 CSS、JavaScript、图像以及任何其他非程序性内容。

编程内容（例如模型、视图、控制器等）位于 `wwwroot` 目录之外，其组织方式与你预期的 MVC 应用程序相同。

### 添加数据访问库

将第 32 章中的 `AutoLotDAL_Core2` 和 `AutoLotDAL_Core2.Models` 项目复制到 `AutoLotMVC_Core2` 项目所在的文件夹中。右键单击 `AutoLotMVC_Core2` 解决方案，选择“添加”➤“现有项目”，然后将这两个数据访问项目添加到解决方案中。如果先将 Models 项目添加到解决方案，则 DAL 和 Models 项目之间的引用应保持不变。从 `AutoLotMVC_Core2` 项目添加对 `AutoLotDAL_Core2` 和 `AutoLotDAL_Core2.Models` 项目的引用。

### 更新 NuGet 包

右键单击 `AutoLotMVC_Core2` 项目，然后选择“管理 NuGet 包”。单击顶部菜单中的“已安装”链接，你将看到两个包。一个是 `Microsoft.NETCore.App` 包，它随所有 .NET Core 应用程序一起提供。

另一个是随 ASP.NET Core 2.0 发布的新元包 `Microsoft.AspNetCore.dll`。这个新包包含创建 ASP.NET Core Web 应用程序所需的一切，极大地简化了包选择过程。除了包含 ASP.NET Web 应用程序可能需要的一切之外，部署过程还会修剪应用程序不需要的包。

单击顶部菜单栏中的“更新”，并更新任何需要更新的包。

## 运行 ASP.NET Core 应用程序

以前版本的 ASP.NET Web 应用程序是从 IIS（或在开发期间使用 IIS Express）运行的。ASP.NET Core 团队已采用 Kestrel（一个基于 libuv 的开源 Web 服务器）作为主要执行平台。Kestrel 在所有平台上提供统一的开发体验。

Kestrel 和 .NET Core 命令行界面 (CLI) 的加入为运行 ASP.NET Core 应用程序提供了更多选择。现在（在开发期间）可以通过以下四种方式之一运行它们。

*   从 Visual Studio 使用 IIS Express
*   从 Visual Studio 使用 Kestrel
*   从包管理器控制台使用 .NET CLI 和 Kestrel
*   从命令提示符使用 .NET CLI 和 Kestrel

`launchsettings.json` 文件（位于解决方案资源管理器的“属性”节点下）配置应用程序在 Kestrel 和 IIS Express 下的运行方式。此处列出 `launchsettings.json` 文件以供参考（你的端口将不同）：

```json
{
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:54471/",
      "sslPort": 0
    }
  },
  "profiles": {
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": true,
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "AutoLotMVC_Core2": {
      "commandName": "Project",
      "launchBrowser": true,
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      },
      "applicationUrl": "http://localhost:54472/"
    }
  }
}
```

# 配置与运行 ASP.NET Core 应用程序

`iisSettings` 节点和 `IIS Express` 节点（位于 `profiles` 下）与项目属性页的“调试”部分的 UI 相匹配。对 UI 的任何更改都会写入 `launchSettings.json` 文件，而对文件的任何更改也会更新 UI。`iisSettings` 部分定义了使用 `IIS Express` 作为 Web 服务器运行应用程序的设置。需要注意的最重要的设置是定义端口的 `applicationUrl` 和定义运行时环境的 `environmentVariables` 块。此设置会覆盖任何机器环境设置。

第二个配置文件（`AutoLotMVC_Core2`）定义了使用 `Kestrel` 作为 Web 服务器运行应用程序时的设置。该配置文件定义了 `applicationUrl` 设置和端口，以及环境。

注意：在早期版本的 .NET Core 和 ASP.NET Core 中，`launchSettings.json` 文件仅在从 Visual Studio 运行时使用。在当前版本中，即使从 .NET CLI 运行也会使用这些设置。

Visual Studio 中的 `run` 命令允许选择 `IIS Express` 或 `Kestrel`，如图 33-3 所示。

![A340876_8_En_33_Fig3_HTML.jpg](img/A340876_8_En_33_Fig3_HTML.jpg)

图 33-3。可用的 Visual Studio 调试配置文件

使用 `IIS Express` 配置文件按 F5 键会在浏览器中打开以下 URL（你的端口将不同）：

`http://localhost:54471/`

当选择 `Kestrel` 配置文件时，Visual Studio 调试器会使用此 URL 启动浏览器（同样，你的端口将不同）：

`http://localhost:54472/`

第三种运行应用程序的方式是从包管理器控制台使用 .NET CLI。为此，请在包管理器控制台中输入以下命令：

```
dotnet run
```

注意：在撰写本文时，从包管理器控制台使用 .NET CLI 存在一个问题。它不允许你关闭 `Kestrel` 服务器。

最后一种方式是打开任何命令提示符（不一定是开发人员命令提示符），导航到包含 `AutoLotMVC_Core2.csproj` 文件的文件夹，然后输入 `dotnet run` 命令。要结束该进程，请按 `Ctrl+C`。

## 部署 ASP.NET Core 应用程序

以前版本的 ASP.NET 应用程序只能使用 IIS 部署到 Windows 服务器。ASP.NET Core 可以通过多种方式部署到多个操作系统，包括在 Web 服务器之外。高级选项如下：

*   在 Windows 服务器（包括 Azure）上使用 IIS

*   在 Windows 服务器（包括 Azure 应用服务）上，不使用 IIS

*   在 Linux 服务器上使用 Apache

*   在 Linux 服务器上使用 NGINX

*   在 Windows 或 Linux 上的 Docker 容器中

无论部署目标是什么，主要步骤如下：

1.  将应用程序发布到托管服务器上的一个文件夹。

2.  设置一个进程管理器，在请求到来时启动应用程序（确保在服务器崩溃或重启时重新启动它）。

3.  设置一个反向代理，将请求转发到应用程序。

文档详细介绍了每一步；请参阅 [`https://docs.microsoft.com/en-us/aspnet/core/publishing/?tabs=aspnetcore2x`](https://docs.microsoft.com/en-us/aspnet/core/publishing/?tabs=aspnetcore2x)。

## ASP.NET Core 的新特性

ASP.NET MVC 和 ASP.NET Web API 至今仍是使用广泛且非常成功的平台。那么为什么要推出新平台呢？第一个原因已经详细讨论过：需要让 ASP.NET 和 Entity Framework 在 Windows 以外的操作系统上运行。这是通过移除对 `System.Web` 的依赖来实现的。

重写的另一个原因是 ASP.NET MVC 5 和 ASP.NET Web API 2.2 的代码库已经老化，至少以互联网的时间尺度来看是这样。当存在一个必须保持向后兼容的老化代码库（或者在这种情况下是两个相似的代码库）时，进行创新可能会很困难。