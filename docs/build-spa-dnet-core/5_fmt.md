# 五、部署应用

您的应用已经准备好了，所以是时候让您的用户可以使用它了。Blazor Server 和 Blazor WebAssembly 之间的部署过程是不同的，它还取决于您希望您的应用具有的可伸缩性。

*可扩展性*这个词是一个简单的概念，但实现起来并不简单。可伸缩性是指系统通过随着用户数量的增加而动态增加其可用资源来保持其性能不变的能力。可伸缩性是当今世界的一个要求；您必须在开发过程的开始就解决它，因为它会影响应用的开发方式。

在本章中，您将看到部署应用的一些选择，并且我们将根据业务应用的典型需求来考虑一些事项。

## 部署 Blazor 服务器应用

Blazor 服务器应用是一个. NET 核心应用，它使用 `SignalR` 来保持用户界面最新。我们可以使用。NET CLI。CLI 使用构建工件创建一个 `publish` 文件夹，但是您可以使用 `dotnet publish` 命令的 `-o` 选项来更改这个默认文件夹。如果使用 Visual Studio，可以使用“生成➤发布”菜单并选择一个目标文件夹。

在构建操作之后，您必须部署包，并且您必须选择放置应用的位置。任何支持 ASP.NET Core 3 的部署选项都可用于 Blazor 最常用的是 `IIS`、`Azure web` 应用和 Docker 图像。

若要使用 `IIS`，您需要 Windows 8(或更高版本)或 Windows Server 2012 R2(或更高版本)。为了承载 ASP.NET Core 应用，`IIS` 需要。NET 核心托管包，它安装。NET 核心运行时。NET 核心库和 `ASP.NET Core` 模块。

`ASP.NET Core` 模块允许使用。但是您可以通过在两种宿主模型之间进行选择来决定它必须如何工作:进程内和进程外。所有对应用的 HTTP 请求都由 `w3wp.exe` 进程处理，并传递给 `ASP.NET Core` 模块。如果您选择进程内模型，`ASP.NET Core` 模块将请求传递给您的代码，创建 `HttpContext` 并使用相同的 `IIS` 工作进程。如果您选择进程外托管模型，您的代码在一个单独的进程中运行，因此 `ASP.NET Core` 模块需要将 HTTP 请求转发给 `Kestrel`（图 [5-1](#Fig1) ）。

![img/492761_1_En_5_Fig1_HTML.jpg](img/492761_1_En_5_Fig1_HTML.jpg)

图 5-1 ASP.NET Core 进程内和进程外托管模型

进程内托管模式效率更高，应该是您的首选(这就是为什么它是默认的托管模式)。仅出于部署兼容性的原因使用进程外。

Blazor 服务器用的是 `SignalR`，所以你需要支持它。为了提高应用的性能，您必须减少客户端和服务器之间的延迟。为此，添加 `WebSocket` 支持是最佳选择。当您使用 `IIS` 时，已经启用了对 `WebSocket` 的支持，因此如果应用强制使用长轮询，您必须检查配置。

如果您需要扩展应用实例来支持更多的用户，您必须配置您的集群，以确保所有请求都由启动 `SignalR` 通信的同一个节点接收。在内部，您可以使用粘性会话来实现这一点(一些负载平衡器更好地称之为*会话相似性*)。

如果你使用微软 `Azure`，你可以将你的 Blazor 服务器应用部署到 `Azure Web` 应用，这是最受欢迎的 `Azure` 服务，为你提供支持 Windows 和 Linux 的可伸缩主机。它是微软提供的平台即服务(PaaS)的一部分，允许您从 `Azure` 门户创建和管理 web 应用，并使用 Visual Studio 和 Visual Studio 代码的集成工具。

你可以免费注册一个 `Azure` 账户来尝试这项服务。从 `Azure` 门户，您可以创建一个新的 web 应用，配置几个请求的字段（图 [5-2](#Fig2) ）。

![img/492761_1_En_5_Fig2_HTML.png](img/492761_1_En_5_Fig2_HTML.png)

图 5-2 Azure web 应用的创建面板和 Blazor 服务器应用的配置

默认情况下，`WebSocket` 支持设置为 `false`，因此您需要进入配置➤常规设置并打开“Web sockets”选项。在此面板中，您还可以看到已经打开的“ARR affinity”选项，当您请求 web 应用手动或自动扩展集群节点时，该选项允许粘性会话。

你可以使用不同的自动化工具将 Blazor 服务器应用部署到 `Azure web` 应用，但为了简化过程，你可以使用 Visual Studio 的发布菜单来启动一个分步向导（图 [5-3](#Fig3) ）。

![img/492761_1_En_5_Fig3_HTML.png](img/492761_1_En_5_Fig3_HTML.png)

图 5-3 现有 Azure web 应用的 Visual Studio 2019 部署向导

我更喜欢 Visual Studio 代码，它提供了一个奇妙的插件来管理 `Azure` 服务:右键单击 `Publish` 文件夹，选择目标 Web 应用，并确认部署（图 [5-4](#Fig4) ）。

![img/492761_1_En_5_Fig4_HTML.png](img/492761_1_En_5_Fig4_HTML.png)

图 5-4 从 Visual Studio 代码将应用部署到现有 Azure web 应用

如果你有大量的用户，`Azure` 会为你提供一个单独的服务，叫做 `Azure SignalR Service`，用来管理 `SignalR` 连接。全部。NET 核心应用支持该服务的集成，因此也支持 Blazor 服务器应用。查看官方文档了解配置步骤( [`https://docs.microsoft.com/en-US/aspnet/core/host-and-deploy/blazor/server?view=aspnetcore-3.1`](https://docs.microsoft.com/en-US/aspnet/core/host-and-deploy/blazor/server?view%253Daspnetcore-3.1) ）。

## 部署 Blazor WebAssembly 应用

执行 Blazor WebAssembly 应用的构建会生成浏览器下载并执行的静态文件。这些文件可以在任何地方开发，您可以通过 HTTP 协议下载它们；然后，您可以选择通过任何 web 服务器单独公开它们。例如，你可以使用 `IIS`、`Azure Web App`、`Azure Storage`(允许你将 BLOB 容器配置为静态网站托管空间)、`Nginx`(有无 Docker)，甚至 GitHub 页面。

构建 Blazor WebAssembly 应用的命令与 Blazor 服务器相同:`dotnet publish -c Release`。`bin/Release/netstandard2.1/publish` 文件夹包含一个以项目名称命名的文件夹和一个名为 `dist` 的子文件夹，子文件夹中包含静态文件，例如，您可以将其部署到配置为静态网站的 BLOB 存储中（图 [5-5](#Fig5) ）。

![img/492761_1_En_5_Fig5_HTML.png](img/492761_1_En_5_Fig5_HTML.png)

图 5-5 使用 Azure 存储配置静态网站

这个静态网站是一个名为 `$web` 的 BLOB，您可以在此上传 `dist` 文件夹中的文件；你可以通过 `Azure` 门户网站或微软 `Azure` 存储资源管理器来实现这一点，这是一个管理 `Azure` 存储账户的免费工具（图 [5-6](#Fig6) ）。

![img/492761_1_En_5_Fig6_HTML.jpg](img/492761_1_En_5_Fig6_HTML.jpg)

图 5-6 使用 Azure 存储资源管理器上传的 Blazor WebAssembly 应用

此操作仅部署前端，因此如果您有后端，则需要部署它并允许来自前端的域的调用(技术上称为 CORS 策略；你可以在这里阅读更多: [`https://docs.microsoft.com/en-US/aspnet/core/security/cors?view=aspnetcore-3.1`](https://docs.microsoft.com/en-US/aspnet/core/security/cors?view%253Daspnetcore-3.1) )。

另一种可能性是使用`ASP.NET Core`主机，用`ASP.NET Core`应用来服务前端。哪种方式最适合您的应用取决于您的可伸缩性和安全性要求。如果您的应用结构包括一个公开`REST APIs`的`ASP.NET Core`后端和一个`Blazor WebAssembly`应用的前端，您可以在同一个项目中部署它们，将Blazor项目的`dist`文件夹复制到`ASP.NET Core` API项目的`wwwroot`文件夹中。在这种情况下，API和前端的域是相同的，因此您不需要配置CORS策略。不利的一面是，如果需要扩展应用来管理更多的用户，就必须同时扩展后端和前端。如果前端没有改变，用户不会再次下载，但是前端在应用使用期间继续调用API。如果将后端与前端分开，您可能只能扩展后端。如果您需要在不影响后端的情况下更新用户界面，也会出现同样的问题:如果您将两个层分开，那么您可以在短时间内只扩展前端，以允许所有客户端下载新版本。

## 摘要

随着`Blazor`应用的部署，我们使用`Blazor`创建单页面应用的旅程已经结束。正如你在本章中看到的，部署场景是不同的，这取决于你使用的是`Blazor`服务器还是`Blazor WebAssembly`。但是更重要的是您的需求:基于这些需求，您可以选择如何分发您的应用，在最简单的情况下，它不可避免地由前端层和后端层组成。部署的复杂性通常会随着您想要实现的可伸缩性而增加，但是也可能有安全需求会导致您做出不同的选择。永远不要低估他们。

除了一些高级方面，如框架提供的内容保护或优化技巧，您现在已经具备了开发业务应用所需的所有知识`.NET`核心。一如既往，实践是你最好的老师！