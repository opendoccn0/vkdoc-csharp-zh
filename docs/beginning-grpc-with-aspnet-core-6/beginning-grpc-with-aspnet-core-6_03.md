# 2. 介绍 ASP.NET Core 6

微软于 2002 年随 ASP.NET Webform 发布了第一个 ASP.NET 框架。随后的几年里，ASP.NET MVC、ASP.NET WebAPI 和 SignalR 等技术蓬勃发展。该框架在未改变其核心（更确切地说是名为 *System.Web* 的程序集）的情况下，以稍显过快的速度增加了新功能。很快，新的挑战出现了，例如性能问题、在 IIS 之外的服务器上运行 ASP.NET 的可能性、增强框架与云的亲和力以显著简化部署，以及通过使其更灵活来大幅改进配置。ASP.NET Core 应运而生！ASP.NET Core 甚至被设计为支持 *Docker* 等容器化技术。

ASP.NET Core 是对流行的 ASP.NET 框架的彻底重构，允许你开发四种类型的应用程序：

*   Web 应用

*   Web API

*   远程过程调用（RPC）应用

*   实时应用

在撰写本文时，ASP.NET Core 6（随 .NET 6 一起提供）是最新版本。本章将向你介绍 ASP.NET Core 6，因为本书将全程使用它。请注意，ASP.NET Core 6 不再支持 ASP.NET WebForms 和 Windows Communication Foundation (WCF)。

在本章中，我将教你 ASP.NET Core 的基础知识以及以下应用程序类型：

*   ASP.NET Core 基础知识

*   ASP.NET Core Web API（Web API）

*   ASP.NET Core MVC（Web 应用）

*   ASP.NET Core Razor Pages（Web 应用）

*   ASP.NET Core Blazor（Web 应用）

*   ASP.NET Core SignalR（实时应用）

*   ASP.NET Core gRPC（远程过程调用应用）

*   ASP.NET Core 最小 API（Web API）

## ASP.NET Core 基础知识

在深入探讨 ASP.NET Core 之前，我们先来谈谈基础知识。一旦掌握了 ASP.NET Core 的基础知识，你就可以利用这些知识构建任何你想要的 Web 应用程序，包括 gRPC。

对于 ASP.NET Core 应用程序，其入口点是 `Program.cs` 文件，清单 2-1 展示了该文件的一个示例。在此文件中，你通过静态方法 `WebApplication.CreateBuilder` 实例化一个 *WebApplicationBuilder* 来开始创建应用程序。*WebApplicationBuilder* 允许通过添加所需组件（配置）并激活它们（激活）来进行自定义。

```
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
app.MapGet("/", () => "Hello World!");
app.Run();
清单 2-1
Program.cs 文件示例
```

注意

这是从 ASP.NET Core 6 模板生成的默认 `Program.cs` 文件。它实现了 C# 9 的顶级语句功能（在第 1 章中介绍过）。同样的说明也适用于 using 语句，默认的 ASP.NET Core 6 模板使用了 C# 10 的全局 using 功能（也在第 1 章中介绍过）。

`Program.cs` 文件包含两个不同的部分：

![](img/506572_1_En_2_Fig1_HTML.jpg)

图 2-1

ASP.NET Core 中间件管道

*   **服务配置**：包括应用程序类型、第三方库、身份验证、授权以及通过依赖注入注册服务。

*   **服务激活**：定义 ASP.NET Core 中间件管道。中间件是一种组件，一旦按特定顺序组装到应用程序中，它就可以处理请求和响应，并在下一个组件之前和之后执行操作，如图 2-1 所示。

服务配置在文件开头实现，*在*使用 `builder.Build()` 方法构建应用程序*之前*；而服务激活则发生在构建之后，但*在* `app.Run()` 方法*之前*，如清单 2-2 所示，这是一个 ASP.NET Core Razor Pages 应用程序的配置示例。

```
var builder = WebApplication.CreateBuilder(args);
// 服务配置
builder.Services.AddRazorPages();
var app = builder.Build();
// 服务激活
if (!app.Environment.IsDevelopment())
{
app.UseExceptionHandler("/Error");
app.UseHsts();
}
app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.UseAuthorization();
app.MapRazorPages();
app.Run();
清单 2-2
已配置的 Program.cs 文件示例

```

这个讨论对你来说可能仍然有些模糊；别担心，本节接下来的内容会更详细地解释 ASP.NET Core 的架构，该架构总结在图 2-2 中。

![](img/506572_1_En_2_Fig2_HTML.jpg)

图 2-2

ASP.NET Core 架构



首先，你必须理解依赖注入，因为它是 ASP.NET Core 的核心。*依赖注入*是一种技术，它能将对象和服务类以及它们之间的依赖关系进行弱耦合。类不是通过构造函数或 using 语句在方法中直接实例化服务，而是声明它需要哪些依赖。在本书中，我们将使用配置了其实现接口的服务。这些接口将被注入到调用这些服务的类的构造函数中。这种解耦使我们的代码得以抽象化，并且也便于测试。在本书后面，我们将看到如何轻松测试代码并利用依赖注入。由依赖注入的服务生命周期至关重要。根据注入的服务不同，有些服务需要在超文本传输协议（HTTP）请求上下文中使用一次或多次，甚至对于所有向服务器发起 HTTP 请求的用户，只需使用一次。ASP.NET Core 支持三种服务生命周期：

*   **瞬态（Transient）**：每次新的传入请求都会创建一个新的服务实例。这意味着，在同一个传入的 HTTP 请求中，开发者可能会为每个 HTTP 请求处理同一个服务的新实例。

*   **作用域（Scoped）**：每个传入请求实例化一次服务。这是最常用的生命周期。它保证了每个用户的服务实例的唯一性。

*   **单例（Singleton）**：在整个应用程序生命周期内（只要不重启）实例化一次服务，所有用户共享此实例。在 ASP.NET Core 中，单例生命周期是线程安全的（在对象构造期间）；只要你正确地在依赖注入容器中注册服务，ASP.NET Core 就会为你管理它。但是，如果你需要修改某个属性，例如一个 `Dictionary`，则需要使用 `ConcurrentDictionary` 来代替。

清单 2-3 展示了如何配置这三种不同的生命周期。请注意，左侧的参数是接口，右侧的参数是实现该接口的具体类。如果该类没有实现要通过依赖注入的接口，将会发生编译错误。

```
var builder = WebApplication.CreateBuilder(args);
services.AddControllers();
services.AddSingleton();
services.AddScoped();
services.AddTransient();
var app = builder.Build();
if (!app.Environment.IsDevelopment())
{
app.UseExceptionHandler("/Error");
app.UseHsts();
}
app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.UseAuthorization();
app.MapRazorPages();
app.Run();
清单 2-3
配置每种生命周期类型
```

清单 2-4 展示了如何使用 MVC 控制器注入服务。

```
public class DemoController : Controller
{
private readonly ISingletonService _singletonService;
private readonly IScopedService _scopedService;
private readonly ITransientService _transientService;
public DemoController(ISingletonService singletonService,
IScopedService scopedService,
ITransientService transientService)
{
_singletonService = singletonService;
_scopedService = scopedService;
_transientService = transientService;
}
}
清单 2-4
通过构造函数注入服务的 MVC 控制器示例
```

根据你的需求，有时你可能希望将服务用作*单例*、*作用域*或*瞬态*，但你必须了解作用域层次结构。

一个*作用域*服务可以直接访问一个*单例*服务或*瞬态*服务，而*瞬态*服务可以直接访问一个*单例*服务。反之则不可能，因为任何生命周期比另一个对象长的对象都不能直接访问它。图 2-3 总结了作用域层次结构。

![](img/506572_1_En_2_Fig3_HTML.jpg)

图 2-3

作用域层次结构

ASP.NET Core 提供了一种在应用程序中添加额外配置的方法，依赖注入可以在应用程序中的任何位置访问这些配置。你可以自定义并将额外的配置存储在 `appsettings.json` 文件中。你可以在此处存储因环境而异的设置。例如，在开发模式下，`appsettings.development.json` 文件可以包含特定于开发模式的配置。如果两个文件中存在相同的 JSON 键/值对，则更具体的文件（`appsettings.development.json`）将覆盖主文件中给定键的值。你可以创建一个 `Options` 对象来填充你的配置——这被称为*选项模式*。清单 2-5 展示了 `appsettings.json` 中的 SMTP 配置，该配置映射了清单 2-6 中所示的 `SmtpConfiguration` 对象，然后使用了清单 2-7 中所示的依赖注入系统。最后，`IOptions<TOptions>` 接口被注入到 `DemoController` 中，如清单 2-8 所示。

```
public class DemoController : Controller
{
private readonly SmtpConfiguration _smtpConfiguration;
public DemoController(IOptions smtpConfigurationOptions)
{
_smtpConfiguration = smtpConfigurationOptions.Value;
}
}
清单 2-8
将 SmtpConfiguration 选项注入 DemoController
```

```
var builder = WebApplication.CreateBuilder(args);    services.Configure(Configuration.GetSection("SmtpConfiguration"));
....
清单 2-7
在依赖注入系统中绑定并注册 SmtpConfiguration 对象
```

```
public record class SmtpConfiguration
{
public string Domain { get; init; }
public int Port { get; init; }
}
清单 2-6
Program.cs 中的 SMTP 配置对象
```

```
{
"SmtpConfiguration": {
"Domain": "smtp.gmail.com",
"Port": 465
}
}
清单 2-5
appsettings.json 中的 SMTP 配置
```

这是在 ASP.NET Core 中使用选项的最简单方法。你也可以根据需要使用 `IOptionsSnapshot<TOptions>` 和 `IOptionsMonitor<TOptions>`。要了解更多信息，请阅读微软的文档：[`https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-6.0`](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options%253Fview%253Daspnetcore-6.0)。

最后要提到的一个重要选项是通过配置在 ASP.NET Core 中设置开发模式的可能性。什么是开发模式？它允许开发者配置应用程序的不同行为（例如，设置连接字符串，这些字符串在生产环境中是加密的，但在开发模式下不加密）。另一个重要功能是能够显示有关发生的未处理错误的更详细信息。由于信息更详细，开发者*不应在生产环境中启用开发模式*。要启用它，你需要在 `launchSettings.json` 文件或项目属性面板中将 `ASPNETCORE_ENVIRONMENT` 环境变量设置为 `Development`。在本书后面，你将看到使用环境变量和加密连接字符串的具体示例。清单 2-9 显示了一个为开发模式配置的 `launchSettings.json` 文件，该文件同时支持 IIS 和自托管模式。

```
{
"iisSettings": {
"windowsAuthentication": false,
"anonymousAuthentication": true,
"iisExpress": {
"applicationUrl": "http://localhost:57090",
"sslPort": 44366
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
"MVCDemo": {
"commandName": "Project",
"dotnetRunMessages": "true",
"launchBrowser": true,
"applicationUrl": "https://localhost:5001;http://localhost:5000",
"environmentVariables": {
"ASPNETCORE_ENVIRONMENT": "Development"
}
}
}
}
清单 2-9
在 lauchSettings.json 文件中启用开发模式
```



## ASP.NET Core Web API

ASP.NET Core Web API 允许你……你猜对了……创建 Web API。

Web API 是一种与 HTTP 结合使用的*应用程序编程接口 (API)*。目前，Web API 使用*表述性状态转移 (REST)* 协议，该协议与 *JavaScript 对象表示法 (JSON)* 交换格式以及可扩展标记语言 (XML) 相关联，不过 XML 不太常用。API 使用 HTTP 特性，例如*统一资源标识符 (URI)*。

由于互联网用户通过各种终端访问 Web，并且我们希望以快速、安全的方式向浏览器和更新的设备应用程序提供数据，因此我们需要一个与所有访问点兼容的 Web API。ASP.NET Core Web API 被专门设计为一个高效的框架，用于构建可供众多用户使用的 Web 服务。

ASP.NET Core Web API 遵循*模型-视图-控制器 (MVC)* 模式。在传统的 Web 应用中，MVC 中的 *V*（视图）是网页。对于 Web API，它是以 JSON、XML 或任何其他格式返回的响应。图 2-4 概述了此模式。

![](img/506572_1_En_2_Fig4_HTML.jpg)

图 2-4

ASP.NET Core Web API 架构

现在，让我们探讨如何在 Visual Studio 2022 中创建 Web API。如图 2-5 所示，在下拉列表中选择 Web，以便更轻松地找到你要查找的项目类型：ASP.NET Core Web API。

![](img/506572_1_En_2_Fig5_HTML.jpg)

图 2-5

如何查找项目类型：ASP.NET Core Web API

选择 ASP.NET Core Web API，单击“下一步”，然后配置项目名称、计算机上的位置以及解决方案名称，如图 2-6 所示。

![](img/506572_1_En_2_Fig6_HTML.jpg)

图 2-6

如何创建新的 ASP.NET Core Web API 项目

之后，你将有机会选择各种选项来自定义应用程序。如图 2-7 所示，你可以选择运行 ASP.NET Core Web API 的运行时，我强烈建议你在“框架”下拉列表中选择最新的 (.NET 6)；ASP.NET Core 6 只能由该框架运行。你还可以设置身份验证类型（Windows、Microsoft 标识平台或无身份验证）、配置 HTTPS、启用 Docker 以及启用 OpenAPI 支持。

![](img/506572_1_En_2_Fig7_HTML.jpg)

图 2-7

如何配置 ASP.NET Core Web API

如果你不熟悉 Docker，它是一个开源容器化平台。*Docker* 使开发人员能够将其应用程序容器化，这些容器将应用程序源代码与在任何环境中运行代码所需的所有操作系统 (OS) 库和依赖项结合在一起。要了解更多信息，请访问 [`https://www.docker.com/why-docker`](https://www.docker.com/why-docker)。至于 OpenAPI，它是一个规范，为 RESTful API 定义了标准的、与语言无关的接口，允许人类（和机器）无需阅读源代码即可发现和理解服务的功能。有关详细信息，请参阅 [`https://swagger.io/specification/`](https://swagger.io/specification/)。Swagger 是构建在 OpenAPI 之上的一组工具。

要跟随示例操作，请勾选“配置为 HTTPS”和“启用 OpenAPI 支持”复选框，然后单击“创建”按钮。Visual Studio 将使用默认模板生成你的项目，包括一个 *WeatherForecast* 模型和控制器。图 2-8 显示了由 Visual Studio 创建的默认项目。

![](img/506572_1_En_2_Fig8_HTML.jpg)

图 2-8

默认的 ASP.NET Core WebAPI WeatherForecast 模板应用

让我们快速浏览一下控制器 `WeatherForecastController.cs`，如图 2-9 所示。

![](img/506572_1_En_2_Fig9_HTML.jpg)

图 2-9

`WeatherForecastController` 类

让我们看一下 `Program.cs` 文件，它是应用程序的入口点。如图 2-10 所示，我们之前选择了启用 OpenAPI，并且 Swagger UI 正在使用它。

![](img/506572_1_En_2_Fig10_HTML.jpg)

图 2-10

配置了 OpenAPI (Swagger) 的 Startup.cs 文件

如果你运行该应用程序，Visual Studio 将打开浏览器显示 OpenAPI 网页，并显示应用内的所有端点。此时，它将仅显示 WeatherForecast `GET` 端点。要试用它，请单击“执行”按钮并查看“响应”部分返回的数据，如图 2-11 所示。

![](img/506572_1_En_2_Fig11_HTML.jpg)

图 2-11

Swagger UI 网页

Swagger UI 网页默认打开。当我们启用 OpenAPI 时，Visual Studio 将其配置为在 `launchSettings.json` 中使用 `"launchUrl"` 值打开，如图 2-12 所示。

![](img/506572_1_En_2_Fig12_HTML.jpg)

图 2-12

`"launchUrl"` 参数设置为 `"swagger"` 值

除了 Swagger，还可以使用命令行工具 *HttpRepl (HTTP Read-Eval-Print Loop)*，它轻量级、跨平台，不仅可用于 ASP.NET Core API，还可用于其他类型的 API。此工具用于发出 HTTP 请求并查看其结果，无论 API 托管在何处。HttpRepl 支持以下所有谓词：`DELETE`、`GET`、`HEAD`、`OPTIONS`、`PATCH`、`POST` 和 `PUT`。

要安装 HttpRepl，请在 PowerShell 窗口中运行以下命令：

```
dotnet tool install -g Microsoft.dotnet-httprepl
```

如果你想发现此工具支持的所有命令，请输入以下命令：

```
httprepl --help
```

图 2-13 显示了输出窗口中可用的命令。

![](img/506572_1_En_2_Fig13_HTML.jpg)

图 2-13

HttpRepl 的可用命令

图 2-14 显示了你想要发现的 API 中可用端点的探索、导航和执行。端点是通过解析 `swagger.json` 文件得知的，该解析通过键入清单 2-10 中所示的命令（连接到 API）自动完成。

```
httprepl https://localhost:5001
清单 2-10
连接到本地 API 基础 URL
```

请注意，在图 2-14 中，HttpRepl 使用 MS-DOS 命令进行端点探索、导航和执行，例如使用 ls 列出端点（在 Windows 中列出目录中的文件）和使用 cd 定位到某个端点（在 Windows 中移动到目录）。

![](img/506572_1_En_2_Fig14_HTML.jpg)

图 2-14

API 端点的探索、导航和执行

最后，如果你不想使用生成的 Swagger 网页或 HttpRepl，你可以使用一个名为 Postman 的工具，它是一个用于生成 HTTP 请求以测试给定 API 端点的 GUI。此工具允许你配置请求的所有可能参数，例如 URL、标头、谓词、查询字符串和正文。要下载 Postman，请访问 [`https://www.postman.com`](https://www.postman.com)。图 2-15 显示了 Postman 界面的外观。

![](img/506572_1_En_2_Fig15_HTML.jpg)

图 2-15

Postman GUI 工具

这三个工具中最流行的是 Postman，也许你已经知道它，但我承认在线使用 HttpRepl 非常棒，如果你是命令行工具的爱好者，那么这个工具适合你。特别是如果你是一名 Linux 专家！如果你不是，我希望本节内容能吸引你尝试一下 HttpRepl。



## ASP.NET Core MVC

ASP.NET Core MVC 使您能够创建 Web 应用程序。

ASP.NET MVC 于 2008 年首次成为 .NET 生态系统的一部分。最初，ASP.NET WebForms 出现在 2002 年。该框架基于事件（点击、页面加载等），因此往往复杂、臃肿且效率低下。微软为了创建一个轻量级且更高效的 ASP.NET 框架，最终开发出了 ASP.NET MVC。ASP.NET MVC 遵循*模型-视图-控制器 (MVC)* 模式（前面已讨论过），并为 ASP.NET（以及 ASP.NET Core）带来了许多优势，例如：

*   遵循*关注点分离 (SoC)* 原则的清晰架构
*   与 JQuery 或 Prototype.js 等 JavaScript 库高效且便捷地结合
*   *搜索引擎优化 (SEO)*，ASP.NET Core 的路由功能提供了与搜索引擎更好的亲和性
*   无应用程序状态
*   与 ASP.NET WebForms 不同，可完全控制 HTML 渲染
*   支持*测试驱动开发 (TDD)*

在 ASP.NET Core 中，MVC 的架构如下：

1.  *模型*是 MVC 设计模式中的组件，负责管理要在视图组件中显示的数据。
2.  *视图*是用于显示模型数据的组件。
3.  *控制器*是 ASP.NET MVC 应用程序中的组件，用于处理由用户操作生成的传入 HTTP 请求。控制器通过*操作*（一种控制器方法）处理模型和视图，然后将响应发送给用户。

图 2-16 概述了 MVC 模式。

![](img/506572_1_En_2_Fig16_HTML.jpg)

图 2-16
ASP.NET Core MVC 架构

如何创建 ASP.NET Core MVC 应用程序？与本章前面关于 ASP.NET Core Web API 的说明类似，您需要在 Visual Studio 2022 中通过选择专用模板“ASP.NET Core Web 应用（模型-视图-控制器）”来创建一个新项目，如图 2-17 所示。

![](img/506572_1_En_2_Fig17_HTML.jpg)

图 2-17
创建 ASP.NET Core MVC 应用程序

从这里开始，您将重复与创建 ASP.NET Core Web API 相同的步骤，选择 .NET 6 作为运行时，并选择自定义选项，例如设置身份验证类型、配置 HTTPS、启用 Docker 以及启用 OpenAPI 支持。

单击“创建”按钮后，Visual Studio 会创建默认应用程序，其中包含 `wwwroot` 文件夹中的 CSS、JavaScript 和其他静态资源。控制器、模型和视图分别列在各自的文件夹中，如图 2-18 所示。

![](img/506572_1_En_2_Fig18_HTML.jpg)

图 2-18
ASP.NET Core MVC 的默认模板

默认情况下会创建 `HomeController` 类，并实现 Index 页面以及 Privacy 页面和 Error 页面，如图 2-19 所示。

![](img/506572_1_En_2_Fig19_HTML.jpg)

图 2-19
默认创建的 HomeController，包含 Index()、Privacy() 和 Error() 操作

如果您查看 `Program.cs` 文件，如图 2-20 所示，您会看到添加了其他特定于 ASP.NET Core MVC 的功能，例如默认路由规则、错误页面和视图，以及启用 MVC 控制器的中间件。

![](img/506572_1_En_2_Fig20_HTML.jpg)

图 2-20
ASP.NET Core MVC 中的默认 Program.cs 文件

ASP.NET 视图使用 Razor 语法，该语法非常直接：是 C# 和 HTML 的混合体。您可以在 Razor 页面中使用 `@` 符号调用 C# 代码，如图 2-21（显示错误页面的 `Error.cshtml` 文件）所示。

![](img/506572_1_En_2_Fig21_HTML.jpg)

图 2-21
包含 C# 指令和数据绑定的 `Error.cshtml` 视图

`launchSettings.json` 文件与 ASP.NET Core Web API 项目的相同。如果您运行该项目，您将进入 Index 页面，这是应用程序启动时的默认启动页面，如图 2-22 所示。

![](img/506572_1_En_2_Fig22_HTML.jpg)

图 2-22
默认的 Index 页面

如果您将 `"launchUrl"` 属性配置为另一个页面，则应用程序将从该页面启动。如果未指定任何内容，则 Index 页面是默认的启动页面。



## ASP.NET Core Razor Pages

ASP.NET Core Razor Pages 使您能够创建对 HTML 拥有完全控制权的 Web 应用程序，这与 ASP.NET Core MVC 的功能相同。ASP.NET Core Razor Pages 和 ASP.NET Core MVC 相似，但也存在差异。

主要相似之处在于 Razor 视图。ASP.NET Core MVC 和 ASP.NET Core Razor Pages 都使用 Razor 语法渲染 HTML 页面，但 ASP.NET Core Razor Pages 没有模型或控制器。取而代之的是，一个“代码隐藏”的 C# 类位于 Razor 视图之后。图 2-23 展示了 ASP.NET Core MVC 与 Razor Pages 之间的对比。

![](img/506572_1_En_2_Fig23_HTML.jpg)

图 2-23

ASP.NET Core MVC 与 ASP.NET Core Razor Pages 的区别

代码隐藏类的作用类似于控制器。它实现 HTTP 处理程序而非*操作*，并使用从 `PageModel` 类继承的*模型*与视图通信，该类公开的对象类似于 MVC 中的 `ControllerBase`。我们将在本节稍后部分对此进行更多讨论。

如果您想知道在特定场景下如何决定选择 ASP.NET Core Razor Pages 还是 ASP.NET Core MVC，以下讨论提供了一些指导。

如果您需要执行以下操作，请选择 ASP.NET Core MVC：

*   在同一应用程序中构建动态服务器视图
*   使用单页应用程序（SPA）模型
*   使用带有异步 JavaScript 和 XML（AJAX）查询的 REST API

ASP.NET Core Razor Pages 适用于以下场景：

*   不使用 REST 端点
*   简单且基础的数据操作

选择 ASP.NET Core Razor Pages 还带来了其他优势，例如：

*   更好的组织性（视图及其代码隐藏，相对于视图、控制器、模型和路由）
*   单一职责（通过 `GET`、`POST`、`PUT` 等端点实现清晰明确的端点职责，相对于 MVC 控制器中的操作）
*   比 MVC 更低的复杂性（例如没有 `TempData`、`ViewData` 等概念）
*   能够与 Blazor 复用 UI 组件

创建 ASP.NET Core Razor Pages 应用程序与本章前面讨论的在 ASP.NET Core Web API 和 MVC 中创建应用程序类似。您可以通过在 Visual Studio 2022 中选择“ASP.NET Core Web 应用”来开始此过程，如图 2-24 所示。然后点击“下一步”按钮，您将获得与 ASP.NET Core MVC 提供的相同的自定义选项来配置您的应用程序。

![](img/506572_1_En_2_Fig24_HTML.jpg)

图 2-24

选择 ASP.NET Core Web 应用

选择您的自定义选项并点击“创建”按钮后，Visual Studio 会创建如图 2-25 所示的默认应用程序。它看起来像一个没有模型和视图的 MVC Web 应用程序。代码隐藏类现在与其各自的 Razor 视图耦合在一起。

![](img/506572_1_En_2_Fig25_HTML.jpg)

图 2-25

默认的 ASP.NET Core Razor Pages 模板

如前所述，控制器和模型在 Razor Pages 中被 `PageModel` 类取代，其中的端点充当 ASP.NET Core MVC 世界中的操作。Visual Studio 生成的默认模板仅实现了 `OnGet()` 方法——它使用 `GET` 动词来提供所请求的页面。您可以实现所有您需要的 HTTP 动词，如图 2-26 所示。

![](img/506572_1_En_2_Fig26_HTML.jpg)

图 2-26

一个 `PageModel` 类及其所有可供实现的 HTTP 动词

在我们结束对 Razor Pages 的讨论之前，让我们回顾一下 `Program.cs` 文件。它看起来与我们迄今为止处理过的所有其他 `Program.cs` 文件相似。要激活 Razor Pages，只需为端点配置 `AddRazorPages()` 和 `MapRazorPages()` 扩展方法，如图 2-27 所示。

![](img/506572_1_En_2_Fig27_HTML.jpg)

图 2-27

一个配置了 ASP.NET Core Razor Pages 应用程序的 Program.cs 文件

如果您运行该应用程序，其渲染结果与 ASP.NET Core MVC 的渲染结果相同。就我个人而言，我发现 ASP.NET Core Razor Pages 比 ASP.NET Core MVC 更直接。在本书的后续部分，我将演示如何使用 gRPC 构建应用程序，并且出于这个原因，我将选择 ASP.NET Core Razor Pages。



## ASP.NET Core Blazor

ASP.NET Core Blazor 是使用 C#、HTML 和 Razor 语法开发网页的最新框架。其创新之处在于应用程序并非在服务器端执行，而是在客户端执行。但这如何实现呢？通过 *WebAssembly (WASM)*！WebAssembly 是一项网络标准，所有现代浏览器无需插件即可支持。你可以获取 C# 等编译型语言的代码，并在浏览器中运行。它就像浏览器中的一个安全虚拟机 (VM)。代码经过编译后在浏览器中快速运行，速度接近原生应用。这些代码以二进制文件形式存在，你可以像使用模块一样直接从 JavaScript 调用。

Blazor 是一个支持在 WebAssembly 之上构建组件和网页的框架。Blazor 这个名称来源于“浏览器”（browser）和“Razor”（上一节介绍的 HTML 模板引擎）的组合。Blazor 是一个在浏览器中基于 .NET（使用 Mono）运行的单页应用程序框架。图 2-28 展示了 Blazor 客户端堆栈。

![](img/506572_1_En_2_Fig28_HTML.jpg)

图 2-28

Blazor 客户端堆栈

ASP.NET Core Blazor 并不局限于 WebAssembly。Blazor 也支持服务器模型。使用 Blazor Server 托管模型时，应用程序在 ASP.NET Core 应用内部的服务器上执行。所有与服务器的交互都通过 SignalR 连接处理。图 2-29 展示了 Blazor 服务器端堆栈。

![](img/506572_1_En_2_Fig29_HTML.jpg)

图 2-29

Blazor 服务器端堆栈

为什么选择一种托管模型而非另一种？以下是一个简要总结。

**Blazor WebAssembly 托管模型**

优点：

*   无需依赖 .NET 服务器端。应用下载到客户端后即可运行。
*   由客户端而非服务器处理工作。
*   可以直接连接数据库。
*   可以安全地存储连接字符串和机密信息。
*   可以访问 Windows 和 .NET Framework API。
*   不需要 ASP.NET Core Web 服务器。

缺点：

*   依赖于浏览器的能力，并且需要支持 WebAssembly。
*   运行前需要下载整个应用，因此启动时间较长。

**Blazor Server 托管模型**

优点：

*   加载速度更快；无需事先下载整个应用。
*   充分利用服务器能力，如同常规的 ASP.NET Core 应用。
*   适用于任何浏览器。

缺点：

*   与服务器的大量交互有时可能会降低体验速度。
*   如果客户端连接中断，如同标准的 ASP.NET Core 应用，它将停止工作。
*   需要像常规 ASP.NET Core 应用一样处理客户端状态。
*   需要 ASP.NET Core 服务器来提供应用服务。

移动开发者也没有被遗忘，因为 Blazor 也支持*渐进式 Web 应用 (PWA)* 开发。如果你不熟悉 PWA 开发，PWA 是一个外观和行为都像原生移动应用的网站。它可以：

*   快速加载
*   发送推送通知
*   离线工作
*   访问设备功能，例如指南针、GPS 等

PWA 还提供了额外的好处：

*   无需安装（也无需将应用推送到 Google Play 等商店）
*   完全响应式，在任何设备（手机、平板电脑）上都能良好运行

在本书中，我们将使用 Blazor WebAssembly 和 gRPC-Web 构建一个应用程序，因此我不会再进一步提及服务器端 Blazor。这并不相关，因为 Blazor Server 应用本质上就是一个 ASP.NET Core 应用。

现在，让我们使用 WebAssembly 创建一个 Blazor 应用。要创建 Blazor 应用（客户端），请在 Visual Studio 2022 中选择“Blazor WebAssembly 应用”，如图 2-30 所示。

![](img/506572_1_En_2_Fig30_HTML.jpg)

图 2-30

创建 Blazor 应用

选择“Blazor WebAssembly 应用”并单击“下一步”后，Visual Studio 允许你像任何 ASP.NET Core 应用一样自定义应用，但为 Blazor WebAssembly 提供了两个独特的选项，如图 2-31 所示。如果启用“ASP.NET Core 托管”，ASP.NET Core 服务器将提供客户端服务，并为托管 API 提供绝佳场所。如果启用“渐进式 Web 应用程序”选项，你可以通过 Web 提供应用体验，该体验使用包括 HTML、CSS 和 JavaScript 在内的标准 Web 技术构建。PWA 旨在任何使用符合标准浏览器的平台上运行，包括桌面和移动设备。

![](img/506572_1_En_2_Fig31_HTML.jpg)

图 2-31

自定义 Blazor 应用 (WebAssembly)

选择所需选项并单击“创建”后，Visual Studio 会创建你的应用，其中包含 HTML、CSS 内容、Razor Pages（注意这次文件扩展名是 `.razor`，而 ASP.NET MVC 和 Razor Pages 是 `.cshtml`）、一个 `Program.cs` 文件，以及一个名为 `App.razor` 的入口点组件。图 2-32 显示了一个为 WebAssembly 配置的默认 Blazor 应用。

![](img/506572_1_En_2_Fig32_HTML.jpg)

图 2-32

一个 Blazor WebAssembly 应用

让我们看看入口点。如你所见，与 ASP.NET Core MVC 和 Razor Pages 相比，Razor 语法保持不变。然而，Razor Page 文件包含 `.cshtml` 文件（MVC/Razor Pages）中缺失的 Blazor 组件，如图 2-33 所示。

![](img/506572_1_En_2_Fig33_HTML.jpg)

图 2-33

App.razor 页面

请注意，对于 Blazor WebAssembly 应用，`Program.cs` 与常规 ASP.NET Core 项目类型的其他 `Program.cs` 文件不同。在 WebAssembly 场景中，ASP.NET Core 配置并运行一个 *WebAssemblyHost*，而不是使用 *WebAssemblyHostBuilder*，并且是异步运行以避免浏览器阻塞 UI 线程，如图 2-34 所示。

![](img/506572_1_En_2_Fig34_HTML.jpg)

图 2-34

一个 Blazor WebAssembly 的 Program.cs 文件

如果你运行 Blazor 应用，你会注意到加载应用时会下载所有 DLL（仅在开发模式下），如图 2-35 所示。

![](img/506572_1_En_2_Fig35_HTML.jpg)

图 2-35

首次页面加载

在生产环境中，会进行链接和摇树优化（消除死代码）。因此，下载大小会显著减小，并且浏览器缓存允许在首次访问后实现更快的加载时间。

Blazor WebAssembly 是真正的创新。如果你想尝试 JavaScript/TypeScript 之外的东西，Blazor WebAssembly 是正确的选择！



## ASP.NET Core SignalR

ASP.NET Core SignalR 允许 Web 应用程序维持持久连接，并使开发者能够添加事件通知功能。因此，当新事件被触发时，应用程序会向用户生成通知。这使得需要服务器高频更新的新型 Web 应用程序（例如实时游戏）成为可能。虽然这是让 Web 应用程序更具吸引力和直观性的绝佳方式，但 SignalR 到底是什么？SignalR 是一个实时、跨浏览器、开源的**双向 RPC 协议**。因此，连接中的每一方都可以调用连接另一方的过程。SignalR 在可用时使用 WebSockets，并在必要时优雅地回退到其他技术，如 Ajax 长轮询；无论使用何种回退方法，应用程序代码都保持不变。如上一节中的图 2-29 所示，SignalR 使 Blazor Server 得以工作。

SignalR 提供了一个 API，用于创建服务器到客户端的*远程过程调用 (RPC)*，这些调用可以在客户端（如浏览器或允许使用 JavaScript 开发桌面应用程序的 Electron 应用）调用 JavaScript 函数。SignalR 也与其他客户端平台兼容，例如 WPF 中的 C#。它还自动处理连接管理，例如连接/断开连接事件，并允许开发者同时向所有连接的客户端广播消息。您也可以向特定客户端发送消息。客户端和服务器之间的连接是持久的，这与每次通信都需要重新建立的经典 HTTP 连接不同。在服务器端，您在 Hub 中定义调用客户端代码的方法。在客户端，您在 Hub 代理中定义由服务器调用的方法，如图 2-36 所示。

![](img/506572_1_En_2_Fig36_HTML.jpg)

图 2-36

ASP.NET Core SignalR 客户端/服务器交互

让我们探讨如何创建一个 ASP.NET Core SignalR 应用程序。与本章中的其他项目不同，SignalR 没有模板。您必须选择 ASP.NET Core 空模板，如图 2-37 所示。

![](img/506572_1_En_2_Fig37_HTML.jpg)

图 2-37

创建一个 ASP.NET Core 空应用

Visual Studio 会创建您的项目，并仅添加几个文件，例如 `Program.cs` 和 `appsettings.json`。当然，必要的程序集已经导入——由于 SignalR 是 ASP.NET Core 的一个组件，我们无需自己导入任何东西。图 2-38 显示了由 Visual Studio 创建的项目。

![](img/506572_1_En_2_Fig38_HTML.jpg)

图 2-38

用于 SignalR 的 ASP.NET Core 应用

现在，我们必须自己配置应用程序。为了创建我们的第一个 Hub，我们将创建一个名为 `MyHub.cs` 的新类，并将其放在专用的 `Hubs` 目录中。在编写方法之前，我们需要导入 `Microsoft.AspNetCore.SignalR` 命名空间，并让我们的 `MyHub` 类继承自 `Hub` 类。然后，我们可以创建 `SendMessage` 方法，该方法接受两个参数。后一个方法将使用 `ReceivedMessage` 客户端方法向所有连接的客户端发送一条消息。此示例显示在图 2-39 中。

![](img/506572_1_En_2_Fig39_HTML.jpg)

图 2-39

创建一个 `Hub` 类和一个服务器方法

最后，我们需要配置我们的 `Program.cs` 文件，通过使用 `AddSignalR` 扩展方法启用 SignalR，并使用 `MapHub` 扩展方法在 ASP.NET Core 管道中声明每个 Hub 来配置相关端点，如图 2-40 所示。

![](img/506572_1_En_2_Fig40_HTML.jpg)

图 2-40

配置 Program.cs 以启用 SignalR 端点

## ASP.NET Core gRPC

ASP.NET Core gRPC 是最新的 ASP.NET Core 框架。*Google 远程过程调用 (gRPC)* 于 2019 年 11 月在 ASP.NET Core 3.1 上引入。gRPC 是 Google 创建的一个开源、模式优先的远程过程调用框架，它利用 HTTP/2 协议以二进制格式传输消息。这些消息使用 Protocol Buffers（一种*接口定义语言 (IDL)*）进行序列化和反序列化。

由于本章旨在在使用 gRPC 之前介绍 ASP.NET Core，因此我不会深入探讨 gRPC。在后续章节中，我们将更详细地探讨 gRPC、它在 ASP.NET Core 中的工作原理，以及最后如何通过将其与 ASP.NET Core 的其他功能相结合来发挥其潜力。

## ASP.NET Core 最小 API

ASP.NET Core 6 引入了一个新功能，它不像 Blazor 或 gRPC 那样是一个新框架，但我想告诉您，因为它是我喜欢的一个功能，并且我认为您也会喜欢：最小 API。

为什么我喜欢最小 API？原因很简单，有时我需要编写极简的 API，最多一两个端点，处理的数据也非常简单。最小 API 是如何工作的？无需实现控制器，只需要一个文件：`Program.cs` 文件（正如您所知，它允许您以最小的配置启动应用程序）。请注意，所有 ASP.NET Core 管道保持不变：依赖注入系统，以及相互衔接并管理 HTTP 请求和响应的中间件。

首先，创建一个 ASP.NET Core 空项目，如图 2-41 所示。

![](img/506572_1_En_2_Fig41_HTML.jpg)

图 2-41

创建一个 ASP.NET Core 空项目

为您的项目命名并单击“创建”后，Visual Studio 2022 将创建一个极简项目，其默认端点为“Hello World”，如图 2-42 所示。

![](img/506572_1_En_2_Fig42_HTML.jpg)

图 2-42

极简 ASP.NET Core 项目

图 2-43 显示了配置为提供 Swagger 文档的最小 API，以揭示在 `Program.cs` 文件中声明的“Hello”端点。依赖注入用于文件顶部声明为作用域服务的 *IHelloService*。C# 10 还引入了一个新功能，允许开发者使用属性装饰 lambda 表达式，例如 `FromRoute` 属性，该属性将路由属性 *name* 映射到字符串参数名称。

![](img/506572_1_En_2_Fig43_HTML.jpg)

图 2-43

一个最小 API 示例，它在 lambda 上使用依赖注入属性，并作为端点提供服务及其 Swagger 文档

图 2-44 显示了由图 2-43 中代码生成的 Swagger UI。

![](img/506572_1_En_2_Fig44_HTML.jpg)

图 2-44

一个最小 API Swagger UI 示例

我喜欢这种开发 API 的方式。只要项目不是太大，我几乎会自动使用它。我建议您尝试一下。在本书的后面，我们将再次讨论它，因为在我们的 gRPC 应用程序内部，我将公开 REST 端点。您会看到，在我将向您提出的使用场景中，这将非常实用。

## 总结

在本章中，您了解了 ASP.NET Core 是什么、它的基础知识以及它支持的框架。ASP.NET Core 是一个充满活力的框架。微软支持并很好地记录了各种 Web 技术，这就是为什么它是我最喜欢的 Web 应用程序开发框架，我希望您和我一样喜欢它。

在本书中，您将看到我如何将 gRPC 和 gRPC-web 与本章介绍的技术相结合，以利用 ASP.NET Core 这个强大的框架。

