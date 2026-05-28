# 3. 使用 ASP.NET Core MVC 服务构建 RESTful 服务

既然你已经完成了 SpyStore 电子商务网站的数据访问层，现在是时候创建公开数据操作的 RESTful 服务了。该服务将作为本书其余部分使用的所有 UI 框架的后端，并使用 ASP.NET Core MVC 构建。在构建服务层之前，有必要简要介绍一下模型-视图-控制器（MVC）模式。

## 介绍 MVC 模式

模型-视图-控制器（MVC）模式自 20 世纪 70 年代就已存在，最初是作为 Smalltalk 中使用的一种模式而创建的。该模式最近重新兴起，在许多不同的语言中都有实现，包括 Java（Spring 框架）、Ruby（Ruby on Rails）和 .NET（ASP.NET MVC）。该模式非常简单，由构成其名称的三个部分组成。

### 模型

模型是应用程序的数据。数据通常由普通旧 CLR 对象（`POCO`）表示，就像在前两章创建的数据访问库中使用的那样。视图模型由一个或多个模型组成，并针对使用它们的视图进行特定塑造。可以将模型和视图模型视为数据库表和数据库视图。

从学术上讲，模型应该非常简洁，不包含验证或任何其他业务规则。从实践上讲，模型是否包含验证逻辑或其他业务规则完全取决于所使用的语言和框架，以及特定的应用程序需求。例如，`EF Core` 包含许多数据注解，它们既可作为塑造数据库表的机制，也可作为 Core MVC 中的验证手段。在本书中，示例侧重于减少代码重复，将数据注解和验证放在最合理的位置。

### 视图

视图是应用程序的用户界面。视图接受命令并将这些命令的结果呈现给用户。视图应尽可能轻量，不实际处理任何工作，而是将所有工作交给控制器。

### 控制器

控制器是操作的大脑。控制器接收来自用户（通过视图）的命令/请求，将它们调度到相应的服务，然后将应用程序数据发送到视图。控制器也应该是轻量级的，并利用其他组件来维护关注点分离（SoC）。

## 介绍 ASP.NET Core MVC Web API

微软于 2007 年发布了 ASP.NET MVC，并取得了巨大成功。在此成功的基础上（并共享了大量 MVC 框架代码），ASP.NET Web API 框架首次随 Visual Studio 2012 的 MVC 4 一起发布。该框架几乎立即开始获得关注，微软随 Visual Studio 2013 发布了 ASP.NET Web API 2，随后随 Visual Studio 2013 Update 1 将框架更新到版本 2.2。

ASP.NET Web API 从一开始就被设计为用于构建 RESTful（表述性状态转移）服务的基于服务的框架。它本质上是 MVC 框架减去“V”（视图），并针对创建无头服务进行了优化。这些服务可以被任何技术调用，而不仅仅是微软旗下的技术。对 Web API 服务的调用基于核心 HTTP 动词（Get、Put、Post、Delete），通过 URI（统一资源标识符）进行，例如：

[`http://www.mysite.com:33826/api/category`](http://www.mysite.com:33826/api/category)

如果这看起来像一个 URL（统一资源定位符），那是因为它确实是！URL 只是一个指向网络上物理资源的 URI。

对 Web API 的调用使用特定主机（本例中为 [`www.mysite.com`](http://www.mysite.com) ）上的 HTTP（超文本传输协议）方案，在特定端口（`33816`）上，后跟路径（`api/category`）以及可选的查询和片段（本例中未显示）。请注意，如果未指定，`HTTP` 调用的端口默认为 80。Web API 调用还可以在消息正文中包含文本，你将在本章后面看到这一点。

ASP.NET Core MVC（正式名称为 ASP.NET 5）将 Web API 和 MVC 统一到一个框架中，命名为 ASP.NET Core MVC。以前称为 Web API 的框架现在仅包含在 Core MVC 中，而不是一个单独的框架。但是，用于使用 Core MVC 服务创建 RESTful 服务的 Visual Studio 模板仍名为“Web API”。因此，在本书中，我将 Core MVC 中的服务功能称为 Core MVC 服务或简称为 Web API。

### ASP.NET Core 与 .NET Core

正如 Entity Framework Core 是对 Entity Framework 6 的完全重写，ASP.NET Core 也是对广受欢迎的 ASP.NET 框架的重写。重写 ASP.NET 并非易事，但为了消除对 `System.Web` 的依赖，这一步必不可少。移除对 `System.Web` 的依赖后，ASP.NET 应用程序便能在 Windows 之外的操作系统以及 Internet Information Services (IIS) 之外的其他 Web 服务器上运行。即便在其他操作系统上运行 ASP.NET 应用程序的能力不足以成为使用 ASP.NET Core 的动力，这次重写也带来了许多其他好处，包括显著的性能提升。

摆脱 `System.Web` 和 IIS 为 ASP.NET Core 应用程序使用一款名为 `Kestrel` 的跨平台、轻量级、开源 Web 服务器打开了大门。`Kestrel` 在所有平台上提供了统一的开发体验。Windows 开发者们，请放心！ASP.NET Core 应用程序完全支持 Windows 部署，并且在使用 Visual Studio 开发 ASP.NET Core 应用程序时，IIS Express 是调试选项之一。

与 `EF Core` 类似，ASP.NET Core 作为一个完全开源的项目在 GitHub 上开发（[`https://github.com/aspnet`](https://github.com/aspnet)）。它也被设计成一个由 NuGet 包组成的模块化系统。开发者只需安装特定应用程序所需的功能，从而最小化应用程序体积、降低开销并减少安全风险。其他改进包括简化的启动流程、内置的依赖注入、更清晰的配置系统以及可插拔的中间件。

> **注意**
> 一个章节的篇幅远远不足以完全覆盖 ASP.NET Core MVC 服务。我只会介绍实现 SpyStore 示例站点服务层所需的功能。

### 依赖注入

依赖注入（DI）是一种支持对象间松耦合的机制，它不直接创建依赖对象或将特定实现传递给方法，而是通过接口来编程，将方法和类与具体实现解耦。这样，任何接口的实现都可以被传递给方法和类，从而极大地提高了应用程序的灵活性。

DI 支持是 ASP.NET Core 重写的主要原则之一。不仅 `Startup` 类（本章后面会介绍）通过依赖注入接受所有配置和中间件服务，你的自定义类也可以（并且应该）被添加到服务容器中，以便注入到应用程序的其他部分。

ASP.NET Core DI 容器通常是在 `Startup` 类的 `ConfigureServices` 方法中配置的，该方法使用自身被注入的 `IServiceCollection` 实例。当某个项被配置到 DI 容器中时，有四种生命周期选项，如表 3-1 所示。

**表 3-1. 服务的生命周期选项**

| 生命周期选项 | 提供的功能 |
| --- | --- |
| `Transient` | 每次需要时都会创建。 |
| `Scoped` | 每个请求创建一次。推荐用于 Entity Framework `DbContext` 对象。 |
| `Singleton` | 在首次请求时创建一次，然后在对象的生命周期内重复使用。这是推荐的方法，优于将类实现为 `Singleton`。 |
| `Instance` | 类似于 `Singleton`，但在调用 `Instance` 时创建，而非在首次请求时创建。 |

有关 DI 和 ASP.NET Core 的更多信息，请参阅以下文档：

[`https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection`](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection)

### 确定运行时环境

.NET Core 的另一个改进是新的环境检测功能。ASP.NET Core 会查找名为 `ASPNETCORE_ENVIRONMENT` 的环境变量来确定当前运行环境。该环境变量的值通常从设置文件、开发工具（如果以调试模式运行）或执行代码的计算机的环境变量中读取。名称可以是任何内容，但惯例通常将状态定义为 `Development`、`Staging` 和 `Production`。

一旦设置了环境，开发者就可以使用许多便捷方法来利用该设置。例如，以下代码为开发环境启用了日志记录，但未为暂存或生产环境启用：

```csharp
if (env.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
}
```

```
if (env.IsDevelopment())
{
    loggerFactory.AddConsole(Configuration.GetSection("Logging"));
    loggerFactory.AddDebug();
}
```

有关 ASP.NET 环境的更多信息，请参考以下帮助文档：[`https://docs.microsoft.com/en-us/aspnet/core/fundamentals/environments`](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/environments)。

### 路由

路由是 Core MVC 将 URL 请求匹配到应用程序中控制器和操作的方式，而不是像旧的 Web Forms 那样将 URL 匹配到项目文件结构。它还提供了一种基于控制器和操作创建 URL 的机制，而不是在应用程序中硬编码它们。

#### URL 模板

路由是由字面值、标记和变量占位符组成的 URL 模式。标记是 `[area]`、`[controller]` 和 `[action]` 值之一。它们分别对应 Core MVC 的区域、控制器类和控制器方法。控制器和操作将在下一节介绍。区域是 MVC 站点内的子站点，超出了本书的范围。

变量占位符用大括号列出，例如 `{id}`。添加问号（例如 `{id?}`）表示该参数是可选的。以示例路由为例：

```
api/[controller]/[action]/{id?}
```

在上述路由中，`api` 是一个字面值。路径中的接下来两个值分别查找命名的控制器和操作。最后一个参数是可选的，如果在 URL 中找到它，它将以同名参数的形式传递给操作方法。例如，以下两个 URL 都映射到 `ValuesController`（`Controller` 后缀被省略）和 `Get` 操作方法。第二个 URL 将值 `5` 传递给操作方法上名为 `id` 的参数：

[`http://www.mysite.com/api/values/get`](http://www.mysite.com/api/values/get)

[`http://www.mysite.com/api/values/get/5`](http://www.mysite.com/api/values/get/5)

##### 属性路由

在 Core MVC 中，属性路由是定义路由的首选方法。旧版本的 MVC 使用路由表（Core MVC UI 项目仍然使用它作为默认路由），随着站点变得越来越复杂，路由表可能变得难以排查问题。属性路由将路由信息放在控制器和操作方法中，从而增强了站点的清晰度。没有配置路由表的属性路由也会增加需要完成的配置量，因为每个控制器和操作都需要指定路由信息。

例如，默认的 `ValuesController` 具有 `Route` 属性，该属性定义了一个字面值和一个标记。

```
[Route("api/[controller]")]
public class ValuesController : Controller
{
    //为简洁起见，省略了内容
}
```

有人可能会认为使用属性路由会导致代码重复，因为每个控制器都需要定义相同的路由，而不是将核心路由放入路由表中。虽然确实如此，但将路由定义在紧邻执行它们的代码旁边也有其价值。我将把最佳行动方案留给读者自行决定。当你构建 Core MVC UI 时，你将看到路由表在起作用。

##### 命名路由

路由也可以被赋予一个名称。这创建了一种简写方法，只需使用名称即可重定向到特定路由。例如，以下路由属性具有名称 `GetOrderDetails`：

```
[HttpGet("{orderId}", Name = "GetOrderDetails")]
```

要在代码中引用此路由，可以使用以下代码：

```
return CreatedAtRoute("GetOrderDetails", routeValues: new { controller = "Orders", customerId = customerId, orderId = orderId }, value: orderId);
```

#### 响应 HTTP 请求类型

路由只是决定调用哪个操作方法的一部分。Core MVC Web API 会分析请求中使用的谓词（`HttpGet`、`HttpPost`、`HttpPut` 和 `HttpDelete` 之一）来确定路由的最终环节。特定操作方法处理的 HTTP 谓词通过一个 .NET 属性来指示，该属性也可以包含路由信息。例如，以下操作响应 HTTP `Get` 请求，并向请求添加一个参数（`id`）：

```
[HttpGet("{id}")]
public string Get(int id)
{
    return "value";
}
```

在 Core MVC 中，任何没有 HTTP 属性（例如 `HttpPost`）的操作都将作为 `Get` 操作执行。

**注意**

Web API 的早期版本包含一个用于分配谓词的快捷方式。如果操作方法名称的前缀与 `Put`、`Create` 或 `Delete` 匹配，路由将响应相应的 HTTP 谓词。幸运的是，这个约定在 Core MVC 中被移除了，因为它过于“黑魔法”。就像第 1 章和第 2 章中讨论的许多 EF 约定一样，我相信在编写代码时，明确指定比依赖“魔法”更好。

## 创建解决方案和 Core MVC 项目

创建一个新的 Visual Studio 解决方案。在“已安装”➤“模板”➤“Visual C#”➤“.NET Core”下选择 `ASP.NET Core Web Application (.NET Core)` 模板。将项目和解决方案命名为 `SpyStore.Service`，然后单击“确定”，如图 3-1 所示。

![A416920_1_En_3_Fig1_HTML.jpg](img/A416920_1_En_3_Fig1_HTML.jpg)

图 3-1. 添加新的 ASP.NET Web 应用程序

**注意**

如果您尚未安装 Visual Studio 2017 和 .NET Core，请按照第 1 章中概述的步骤进行操作。

新屏幕显示了长期支持 (LTS) 模板（ASP.NET Core Templates 1.0）和当前模板（ASP.NET Core Templates 1.1）。在 ASP.NET Core Templates 1.1 下选择 Web API 模板，取消选中“启用容器 (Docker) 支持”复选框，并将“身份验证”设置为“无身份验证”，如图 3-2 所示。

![A416920_1_En_3_Fig2_HTML.jpg](img/A416920_1_En_3_Fig2_HTML.jpg)

图 3-2. 选择 Web API 项目模板

**注意**

Docker 是一种容器化技术，超出了本书的范围。更多信息可在此处找到：[`https://docs.microsoft.com/en-us/azure/vs-azure-tools-docker-hosting-web-apps-in-docker`](https://docs.microsoft.com/en-us/azure/vs-azure-tools-docker-hosting-web-apps-in-docker)。安全性是一个非常庞大的主题，本章（或本书）没有足够的篇幅来妥善涵盖。我们（作者团队）决定完全忽略它。我们对安全性有非常强烈的感受，并且不想因为只部分涵盖该主题而造成不公。您需要评估应用程序的安全需求并实施适当的级别。有关 ASP.NET Core 安全性的信息，请参阅官方文档：[`https://docs.microsoft.com/en-us/aspnet/core/`](https://docs.microsoft.com/en-us/aspnet/core/)。

单击“确定”，新的解决方案和项目即创建完成。您的解决方案和项目应如图 3-3 所示。

![A416920_1_En_3_Fig3_HTML.jpg](img/A416920_1_En_3_Fig3_HTML.jpg)

图 3-3. Core MVC Web API 应用程序生成的文件和文件夹

与 Web API 2.2 项目相比，Core MVC Web API 模板非常轻量。ASP.NET Core 项目已被简化，现在它们是添加了不同服务（例如监听 HTTP 流量）的控制台应用程序。

**注意**

VS2017 RC3 附带的模板不会像早期版本那样在 `src` 目录中创建内容。项目结构在是否使用 `src` 目录之间来回切换，几乎每次 VS2017 发布都会变化。我个人喜欢使用 `src` 目录的组织方式，并且代码示例也使用它进行结构化。图像和文本与 VS2017 RC3 提供的模板匹配。

### 为数据访问层添加包源

`SpyStore.DAL` 和 `Spystore.Models` 项目的 NuGet 包需要作为包引用添加。它们是在本地目录中创建的，并未发布到 `NuGet.org`，因此需要将本地目录添加为包源。在 Visual Studio 中，选择“工具”➤“选项”，然后在“选项”对话框左侧选择“NuGet 包管理器”➤“包源”。在右侧，单击绿色加号，然后添加名称和第 2 章中创建的包的位置，类似于图 3-4（您的位置很可能不同）。单击“更新”，然后单击“确定”以添加新的包源。

![A416920_1_En_3_Fig4_HTML.jpg](img/A416920_1_En_3_Fig4_HTML.jpg)

图 3-4. 创建本地包源

### 更新和添加 NuGet 包

右键单击 `SpyStore.Service` 项目，然后选择“管理 NuGet 包”。确保选中“包括预发行版”复选框。单击 NuGet 包管理器屏幕顶部的“更新”，选中“全选”复选框，然后单击“更新”按钮。除非您选中了“不再显示此消息”复选框，否则可能会提示您确认安装并接受许可协议。只需在对话框上单击“确定”即可安装更新的包。

> **注意**
>
> 根据您阅读本文的时间以及 VS2017 模板的最新版本，可能没有任何包需要更新。在撰写本文时，只有一个可用更新，即 `Microsoft.ApplicationInsights.AspNetCore`，它已从 beta 版本升级到 2.0.0 版本。

接下来，单击“浏览”，在搜索框中输入 `SpyStore`，并将包源更改为“全部”（其中包括刚刚创建的本地包源）。按顺序先安装 `SpyStore.Models` 包，然后安装 `SpyStore.DAL` 包。不幸的是，由于 .NET Core CLI 和 NuGet 打包之间的集成仍存在一些需要解决的问题，首先安装 `SpyStore.DAL` 包会失败，因为 `SpyStore.Models` 项目无法正确拉取。希望当您阅读本文时，所有工具都已完全发布并正常工作。

最后，安装 Entity Framework Core 包。在搜索框中输入 `Microsoft.EntityFrameworkCore` 并安装以下内容：

*   `Microsoft.EntityFrameworkCore (v1.1.1)`
*   `Microsoft.EntityFrameworkCore.SqlServer (v1.1.1)`

### ASP.NET Core “超级”包

曾使用过早期版本 VS 2017 和 .NET Core 的读者可能会注意到，`SpyStore.Service` 项目引用的包数量大幅减少。这是因为模板利用了 Core MVC 服务模板中包含的两个 Core MVC “超级”包：`Microsoft.AspNetCore` 和 `Microsoft.AspNetCore.Mvc`。

`Microsoft.AspNetCore` 超级包引入了以下附加包：

*   `Microsoft.AspNetCore.Diagnostics (v1.1.1)`
*   `Microsoft.AspNetCore.Hosting (v1.1.1)`
*   `Microsoft.AspNetCore.Routing (v1.1.1)`
*   `Microsoft.AspNetCore.Server.IISIntegration (v1.1.1)`
*   `Microsoft.AspNetCore.Server.Kestrel (v1.1.1)`
*   `Microsoft.Extensions.Configuration.EnvironmentVariables (v1.1.1)`
*   `Microsoft.Extensions.Configuration.FileExtensions (v1.1.1)`
*   `Microsoft.Extensions.Configuration.Json (v1.1.1)`
*   `Microsoft.Extensions.Logging (v1.1.1)`
*   `Microsoft.Extensions.Logging.Console (v1.1.1)`
*   `Microsoft.Extensions.Options.ConfigurationExtensions (v1.1.1)`

`Microsoft.AspNetCore.Mvc` 超级包引入了以下附加包：

*   `Microsoft.AspNetCore.Mvc.ApiExplorer (v1.1.2)`
*   `Microsoft.AspNetCore.Mvc.Cors (v1.1.2)`
*   `Microsoft.AspNetCore.Mvc.DataAnnotations (v1.1.2)`
*   `Microsoft.AspNetCore.Mvc.Formatters.Json (v1.1.2)`
*   `Microsoft.AspNetCore.Mvc.Localization (v1.1.2)`
*   `Microsoft.AspNetCore.Mvc.Razor (v1.1.2)`
*   `Microsoft.AspNetCore.Mvc.TagHelpers (v1.1.2)`
*   `Microsoft.AspNetCore.Mvc.ViewFeatures (v1.1.2)`
*   `Microsoft.Extensions.Caching.Memory (v1.1.1)`
*   `Microsoft.Extensions.DependencyInjection (v1.1.0)`

这极大地简化了 Core MVC 包所需的包列表。

> **注意**
>
> “超级包”并非官方名称，而是我自创的，因为它比官方名称更贴切。项目团队使用的官方名称是“元包”（meta-package），但我认为“超级包”更具描述性，因此本书将沿用此称呼。

## MVC 项目和文件

Core MVC 中的 Web API 项目已移除了先前版本中的大量冗余内容。精简后的项目基础将在以下章节中说明。新的项目文件格式将在第 1 章中介绍，此处不再赘述。

### Program.cs 文件

Core MVC 应用程序本质上是控制台应用程序。`Main` 方法创建一个 `WebHostBuilder`，用于设置应用程序以监听（并处理）HTTP 请求。

以下是 Visual Studio Web API 模板创建的默认 `Main` 方法：

```csharp
public class Program
{
    public static void Main(string[] args)
    {
        var host = new WebHostBuilder()
            .UseKestrel()
            .UseContentRoot(Directory.GetCurrentDirectory())
            .UseIISIntegration()
            .UseStartup<Startup>()
            .UseApplicationInsights()
            .Build();
        host.Run();
    }
}
```

上述代码展示了 ASP.NET Core 的模块化特性及其服务的“按需选用”性质。在创建 `WebHostBuilder` 的新实例后，代码仅启用了应用程序所需的功能。Kestrel Web 服务器和 IIS 均已启用。内容根目录设置为项目目录。`UseStartup` 方法将配置 HTTP 管道和应用程序其余部分的类设置为 `Startup` 类（将在下一节介绍）。下一行添加了对 Application Insights 的支持。Application Insights 是一种检测和监控应用程序的方式。虽然本书不涉及此内容，但您可在此处获取完整详情：[`https://azure.microsoft.com/en-us/services/application-insights/`](https://azure.microsoft.com/en-us/services/application-insights/)。下一行将所有功能构建到 `WebHostBuilder` 中，最后一行运行 Web 主机。

默认情况下，Kestrel 监听端口 5000。要将目标端口更改为 40001（例如），请在 `WebHostBuilder` 中添加以下行（在 `UseKestrel` 调用之后）：

```csharp
.UseUrls("http://*:40001/")
```

这将更改此应用程序的 Kestrel 配置，使其监听端口 40001。将代码更新为以下内容：

```csharp
var host = new WebHostBuilder()
    .UseKestrel()
    .UseUrls("http://*:40001/")
    .UseContentRoot(Directory.GetCurrentDirectory())
    .UseIISIntegration()
    .UseStartup<Startup>()
    .UseApplicationInsights()
    .Build();
host.Run();
```

### appsettings.json 文件

早期版本的 ASP.NET 使用 `web.config` 文件来配置服务和应用程序，开发人员通过 `System.Configuration` 类访问配置设置。当然，站点的所有配置设置（不仅仅是应用程序特定的设置）都被塞进了 `web.config` 文件，使其成为一个（可能）复杂的混乱体。

ASP.NET Core 引入了一个大大简化的配置系统。它基于简单的 JSON 文件，这些文件以名称/值对的形式保存配置设置。默认的配置文件是 `appsettings.json` 文件。VS2017 模板创建的 `appsettings.json` 文件的初始版本仅包含记录器（在 `Startup.cs` 类中创建）的配置信息，如下所示：

```json
{
  "Logging": {
    "IncludeScopes": false,
    "LogLevel": {
      "Default": "Warning"
    }
  }
}
```

Core MVC Web API 模板还会创建一个 `appsettings.Development.json` 文件。您很快就会看到，配置系统使用 `appsettings.{环境名称}.json` 文件来存储运行时环境特定的设置。如果环境设置为 `Development`，默认文件会更改日志记录级别。文件内容如下所示：

```json
{
  "Logging": {
    "IncludeScopes": false,
    "LogLevel": {
      "Default": "Debug",
      "System": "Information",
      "Microsoft": "Information"
    }
  }
}
```

像连接字符串这样的应用程序设置通常存储在 `appsettings.json` 文件中。通过将文本更新为以下内容，将您的机器特定连接字符串添加到 `appsettings.json` 文件中（这应与第 1 章和第 2 章中使用的连接字符串匹配）：

```json
{
  "Logging": {
    "IncludeScopes": false,
    "LogLevel": {
      "Default": "Debug",
      "System": "Information",
      "Microsoft": "Information"
    }
  },
  "ConnectionStrings": {
    "SpyStore": "Server=(localdb)\\MSSQLLocalDB;Database=SpyStore;Trusted_Connection=True;MultipleActiveResultSets=true"
  }
}
```

此设置将在本章后面使用。

### `runtimeconfig.template.json` 文件

如果您一直关注 .NET Core 的发布，您会注意到大量的变动。随 VS2017 RC3 而来的最新变化是将 `runtimeconfig.template.json` 文件包含到 Core MVC 服务模板中。此文件用于设置运行时属性（顾名思义）。相同的设置以前位于 `*.csproj` 文件中，但已迁移至此，以使 MSBuild 过程更顺畅。打开该文件，您会看到默认只启用了一个设置：

```json
{
  "configProperties": {
    "System.GC.Server": true
  }
}
```

对于此项目，您无需对该文件进行任何更改。

### `Startup.cs` 文件

`Startup` 类配置应用程序将如何处理 HTTP 请求和响应，启动配置系统，并设置依赖注入容器。类名可以是任何名称，只要与 `WebHostBuilder` 配置中的 `UseStartup<T>` 行匹配即可，但惯例是将该类命名为 `Startup.cs`。

#### 启动时可用的服务

启动过程需要访问框架和环境服务及值，这些内容会被注入到 `Startup` 类中。`Startup` 类有五种可用于配置应用程序的服务，如表 3-2 所示。以下各节将展示这些服务的实际应用。

**表 3-2. Startup 中的可用服务**

| 服务 | 提供的功能 |
| --- | --- |
| `IApplicationBuilder` | 定义一个类，提供配置应用程序请求管道的机制。 |
| `IApplicationEnvironment` | 提供对常见应用程序信息的访问，例如 `ApplicationName` 和 `ApplicationVersion`。 |
| `IHostingEnvironment` | 提供有关应用程序运行所在的 Web 托管环境的信息。 |
| `ILoggerFactory` | 用于配置日志记录系统，并从已注册的日志记录提供程序创建记录器实例。 |
| `IServiceCollection` | 指定服务描述符集合的协定。属于依赖注入框架的一部分。 |

构造函数可以接受 `IHostingEnvironment` 和 `ILoggerFactory`，尽管典型的实现只使用 `IHostingEnvironment` 参数。`Configure` 方法必须接受一个 `IApplicationBuilder` 实例，但也可以接受 `IHostingEnvironment` 和/或 `ILoggerFactory` 的实例。`ConfigureServices` 方法接受一个 `IServiceCollection` 实例。

注入服务的基类 `Startup` 如下所示（粗体参数为必需项）：

```csharp
public class Startup
{
    public Startup(IHostingEnvironment env, ILoggerFactory loggerFactory)
    {
    }
    public IConfigurationRoot Configuration { get; }
    // 此方法由运行时调用。使用此方法向容器添加服务。
    public void ConfigureServices(IServiceCollection services)
    {
    }
    // 此方法由运行时调用。
    // 使用此方法配置 HTTP 请求管道。
    public void Configure(
        IApplicationBuilder app,
        IHostingEnvironment env,
        ILoggerFactory loggerFactory)
    {
    }
}
```

在类的顶部添加一个类型为 `IHostingEnvironment` 的私有变量。该变量将在构造函数中设置，以便在 `ConfigureServices` 方法中使用。稍后会详细介绍。现在，请添加以下代码行：

```csharp
private IHostingEnvironment _env;
```

#### 构造函数

ASP.NET Core 配置系统使用 `ConfigurationBuilder` 类配合 JSON 格式的文件。ASP.NET Core MVC 的公认模式（以及默认 VS2017 模板的配置方式）是在 `Startup` 类的构造函数中创建一个新的 `ConfigurationBuilder`，并将生成的 `IConfigurationRoot` 赋值给该类的一个公共属性。

首先，打开 `Startup.cs` 类，并检查构造函数中的以下代码（我将 `var` 关键字改为 `IConfigurationBuilder` 以明确类型变量声明）：

```csharp
public Startup(IHostingEnvironment env)
{
    IConfigurationBuilder builder = new ConfigurationBuilder()
        .SetBasePath(env.ContentRootPath)
        .AddJsonFile("appsettings.json", optional: true, reloadOnChange: true)
        .AddJsonFile($"appsettings.{env.EnvironmentName}.json", optional: true)
        .AddEnvironmentVariables();
    Configuration = builder.Build();
}
```

`SetBasePath` 方法设置 JSON 文件的位置。此环境属性已在 `Main` 方法中通过以下代码行设置：

```csharp
UseContentRoot(Directory.GetCurrentDirectory())
```

`AddJsonFile` 提供程序接受一个参数——包含 JSON 配置信息的文件位置和名称。在此示例中，使用的文件是位于项目内容根目录中的 `appsettings.json` 文件，因此不需要指定路径。如果未找到该文件，该方法不执行任何操作，并且项目会监视该文件的变化。如果检测到更改，Core MVC 会从更新后的文件重新加载设置。第二次调用 `AddJsonFile` 会查找名称中包含环境值的 JSON 文件，例如默认模板中包含的 `appsettings.development.json`。如果存在此类文件，则会加载其中包含的设置，并覆盖前一个文件中的任何匹配属性。

最后一行将任何环境变量添加到配置中。添加提供程序的顺序很重要。如果某个设置在多个位置被找到，则最后配置的设置生效。例如，如果部署机器上有一个名为 `ASPNETCORE_ENVIRONMENT` 的环境变量，则机器设置会覆盖 JSON 文件中的值。

这使得在环境链中部署应用程序变得更加简单。只需在 `appsettings.development.json`、`appsettings.staging.json` 和 `appsettings.production.json` 文件之间更改特定于环境的值（例如数据库连接字符串），项目就会自动配置。在将提供程序添加到 `IConfigurationBuilder` 之后，下一行代码会构建配置并设置类的 `Configuration` 属性。

配置构建完成后，可以使用传统的 `Get` 系列方法（`GetSection`、`GetValue` 等）和默认索引器属性（键/值对）来访问设置。还有一个获取应用程序连接字符串的快捷方式。你将在本章后面介绍的 `ConfigureServices` 方法中看到它的实际应用：

```csharp
Configuration.GetConnectionString("SpyStore")
```

要添加到构造函数的最后一行代码是将 `_env` 变量设置为注入到构造函数中的 `IHostingEnvironment`，如下所示：

```csharp
_env = env;
```

### Configure 方法

`Configure` 方法用于设置应用程序以响应 HTTP 请求。默认模板设置了日志记录并启用了 MVC 服务，如下代码所示：

```csharp
public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
{
    loggerFactory.AddConsole(Configuration.GetSection("Logging"));
    loggerFactory.AddDebug();
    app.UseMvc();
}
```

前两行设置了应用程序的日志记录。这会在所有环境中启用日志记录。要关闭非开发环境下的日志记录，请将代码更新为以下内容：

```csharp
if (env.IsDevelopment())
{
    loggerFactory.AddConsole(Configuration.GetSection("Logging"));
    loggerFactory.AddDebug();
}
```

> **注意**
> 本书不涉及日志记录。默认设置在调试模式下运行时会启用日志记录，并将日志信息输出到控制台窗口。有关更多信息，请参阅 ASP.NET 文档，地址如下：[`https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging`](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging)。

最后一行设置了运行 MVC 应用程序所需的所有服务，包括属性路由。

如果环境是 `Development`，应用程序应使用数据访问库中创建的 `StoreDataInitializer` 初始化数据库中的数据。下一行获取应用程序的 `IServiceProvider`（在 `ConfigureServices` 方法中配置，将在后面介绍），并将其传入 `InitializeData` 重写方法。为此，首先为数据初始化器添加一个 `using` 语句：

```csharp
using SpyStore.DAL.Initializers;
```

然后在 `app.UseMVC` 行之前添加以下代码：

```csharp
if (env.IsDevelopment())
{
    using (var serviceScope =
        app
            .ApplicationServices
            .GetRequiredService<IServiceScopeFactory>()
            .CreateScope())
    {
        StoreDataInitializer.InitializeData(app.ApplicationServices);
    }
}
```

最后要添加到 `Configure` 方法中的代码是跨域请求（CORS）支持。本书后面使用的 JavaScript 框架需要此功能。有关 CORS 支持的更多信息，请参阅此处的文档文章：[`https://docs.microsoft.com/en-us/aspnet/core/security/cors`](https://docs.microsoft.com/en-us/aspnet/core/security/cors)。

在 `app.UseMvc` 行之前添加以下代码：

```csharp
app.UseCors("AllowAll");  // 必须在 UseMvc 之前
```

### ConfigureServices 方法

`ConfigureServices` 方法用于配置应用程序所需的任何服务，并将其插入依赖注入容器。

#### 配置 MVC

默认模板只有一行代码，用于将 MVC 添加到服务集合中：

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // 添加框架服务。
    services.AddMvc();
}
```

MVC 服务有一个精简版本，只添加创建 Core MVC Services 应用程序所需的服务。将 `AddMvc` 行改为 `AddMvcCore`，如下所示：

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // 添加框架服务。
    services.AddMvcCore();
}
```

#### 配置 JSON 格式

早期版本的 ASP.NET Web API（以及早期版本的 Core MVC）返回的 JSON 使用首字母大写（称为 Pascal 大小写）。当 .NET Core 和 Core MVC 正式发布（RTM）时，ASP.NET Core 将响应格式改为首字母小写（称为 camel 大小写）。例如，这是从 RTM 版本的 Core MVC 返回的 JSON：

```json
[{"categoryName":"Communications","products":[],"id":0,"timeStamp":"AAAAAAABaBA="}]
```

要恢复为 Pascal 大小写，需要为 `MvcCore` 服务配置一个 `JsonFormatter`。添加以下 `using` 语句：

```csharp
using Newtonsoft.Json;
using Newtonsoft.Json.Serialization;
```

接下来，将 `AddMvcCore` 代码替换为以下内容：

```csharp
services.AddMvcCore()
    .AddJsonFormatters(j =>
    {
        j.ContractResolver = new DefaultContractResolver();
        j.Formatting = Formatting.Indented;
    });
```

第一个格式化程序将结果恢复为 Pascal 大小写。第二个为输出添加缩进格式。相同的服务调用将返回以下结果：

```json
[
  {
    "CategoryName": "Communications",
    "Products": [],
    "Id": 0,
    "TimeStamp": "AAAAAAABaBA="
  }
]
```

#### 配置 CORS

下一步是配置 CORS。在 `AddMvcCore` 方法调用之后添加以下代码：

```csharp
services.AddCors(options =>
{
    options.AddPolicy("AllowAll", builder =>
    {
        builder.AllowAnyHeader().AllowAnyMethod().AllowAnyOrigin().AllowCredentials();
    });
});
```

#### 配置 EF Core

EF Core 也通过 `IServiceCollection` 进行配置。添加以下 `using` 语句：

```csharp
using Microsoft.EntityFrameworkCore;
using SpyStore.DAL.EF;
```

接下来，在调用 `AddDbContext` 之后添加以下代码：

```csharp
services.AddDbContext<StoreContext>(
    options => options.UseSqlServer(Configuration.GetConnectionString("SpyStore")));
```

`AddDbContext` 调用将 `StoreContext` 添加到 DI 框架中，同时将 `DbContextOptions` 实例以及通过配置框架检索到的连接字符串传入构造函数。应用程序配置将在本章后面介绍。

#### 配置依赖注入容器

下一段代码将把所有数据访问库的仓储添加到 DI 容器中。在文件顶部添加以下 `using` 语句：

```
using SpyStore.DAL.Repos;
using SpyStore.DAL.Repos.Interfaces;
```

添加以下服务，作用域为请求级别。

```
services.AddScoped();
services.AddScoped();
services.AddScoped();
services.AddScoped();
services.AddScoped();
services.AddScoped();
```

### Controllers 文件夹

控制器是类，而动作是控制器类中包含的方法。按照惯例，控制器位于 `Controllers` 文件夹中，默认模板会创建一个名为 `ValuesController` 的示例控制器。删除 `ValuesController` 文件。

控制器将在本章后面详细介绍，但目前只需理解这是存储控制器类的地方，并且按照惯例，它们的名称以“Controller”结尾（例如 `ValuesController`）。

### wwwroot 文件夹

此文件夹在 Core MVC Web API 中不使用。它在 Core MVC UI 应用程序中扮演着重要角色，将在第 5 章中介绍。

### web.config 文件

有一个单独的 `web.config` 文件，用于添加对使用 IIS Express 在 Visual Studio 中进行调试的支持。此文件无需进行任何更改。

### launchsettings.json 文件

`launchsettings.json` 文件（位于解决方案资源管理器中的 Properties 节点下）是项目属性 UI 的后备存储。对 UI 的任何更改都会写入该文件，而对文件的任何更改也会更新 UI。这些设置仅在 Visual Studio 中运行项目时使用。通过命令行使用 `dotnet run` 运行时会忽略这些设置。

此处列出 `launchsettings.json` 文件以供参考：

```
{
"iisSettings": {
"windowsAuthentication": false,
"anonymousAuthentication": true,
"iisExpress": {
"applicationUrl": "http://localhost:50018/",
"sslPort": 0
}
},
"profiles": {
"IIS Express": {
"commandName": "IISExpress",
"launchBrowser": true,
"launchUrl": "api/values",
"environmentVariables": {
"ASPNETCORE_ENVIRONMENT": "Development"
}
},
"SpyStore.Service": {
"commandName": "Project",
"launchBrowser": true,
"launchUrl": "api/values",
"environmentVariables": {
"ASPNETCORE_ENVIRONMENT": "Development"
},
"applicationUrl": "http://localhost:50019"
}
}
}
```

`iisSettings` 部分定义了在 IIS Express 上运行应用程序的设置。需要注意的最重要的设置是定义端口的 `applicationUrl` 和定义运行时环境的 `environmentVariables` 块。`profiles` 部分为 Visual Studio 提供了命名的调试配置文件，并确定调试器是否启动浏览器、环境以及初始 URL。这些配置文件显示在 Visual Studio 的“运行”命令中，如图 3-5 所示。

![A416920_1_En_3_Fig5_HTML.jpg](img/A416920_1_En_3_Fig5_HTML.jpg)

图 3-5. 可用的调试配置文件

在此示例文件中，使用 `IIS Express` 配置文件按 F5 键会打开浏览器并导航到以下地址：`http://localhost:50018/api/values`。

`SpyStore.Service` 配置文件使用 Kestrel 运行。此配置文件有自己的应用程序 URL。选择此配置文件后，Visual Studio 调试器会启动浏览器并打开此 URL：`http://localhost:50019/api/values`。

## 控制器和操作

控制器和操作是 MVC Web API 应用程序的核心。

### 控制器

控制器是一个类，它继承自抽象的 `Controller` 类，或者以 `Controller` 结尾。由于基类中包含辅助方法，继承自基类 `Controller` 是开发控制器最有效的方式。如前所述，按照约定，MVC 控制器位于项目的 `Controllers` 目录中。在路由中引用控制器时，会省略 `Controller` 后缀。例如，以下 URL 将路由到 `ValuesController`：`http://www.mysite.com/api/values/get`。

### 操作

操作只是控制器上的方法。操作可以接受参数，并且虽然它们可以返回任何内容，但通常返回 `IActionResult`（异步操作为 `Task<IActionResult>`）或实现 `IActionResult` 的类。以下各节描述了最常用的实现 `IActionResult` 的类。

#### HTTP 状态码结果

基类 `Controller` 包含用于返回 HTTP 状态码作为操作结果的辅助方法。表 3-3 列出了一些最常用的返回 HTTP 状态码结果的辅助方法。

表 3-3. 基类控制器提供的一些辅助方法

| 控制器辅助方法 | HTTP 状态码操作结果 | 原始代码等效值 |
| --- | --- | --- |
| `NoContent` | `NoContentResult` | `204` |
| `Ok` | `OkResult` | `200` |
| `NotFound` | `NotFoundResult` | `404` |
| `BadRequest` | `BadRequestResult` | `400` |
| `Created` `CreateAtAction` `CreatedAtRoute` | `CreatedResult` `CreatedAtActionResult` `CreateAtRouteResult` | `201` |
| `Accepted` `AcceptedAtAction` `AcceptedAtRoute` | `AcceptedResult` `AcceptedAtActionResult` `AccepterAtRouteResult` | `202` |

例如，以下代码在未找到记录时返回 404 HTTP 结果：

```
[HttpGet("{id}", Name = "GetCategory")]
public IActionResult GetById(int id)
{
var item = Repo.Find(id);
if (item == null)
{
return NotFound();
}
return Json(item);
}
```

#### 格式化响应结果

要返回格式化为 JSON 的对象（或对象集合），请将对象包装在 `Json` 对象（或 `ObjectResult` 对象）中，这将创建一个 `JsonResult`。示例如下：

```
[HttpGet]
public IActionResult GetAll()
{
return Json(Repo.GetAll());
}
```

由于 Core MVC 框架，返回类型（或强类型集合）的操作与前面的方法效果相同。编写上述操作的另一种方式如下：

```
[HttpGet]
public IEnumerable GetAll()
{
return Repo.GetAll();
}
```

通过将对象结果包装在状态码操作结果之一中，可以将格式化响应结果与 HTTP 状态码结合使用，如下所示：

```
[HttpGet]
public IActionResult GetAll()
{
return Ok(Repo.GetAll());
}
```

#### 重定向结果

`RedirectActionResult` 及其同类方法（`RedirectToAction`、`RedirectToRoute`）将用户重定向到另一个路由。本章的 Web API 代码中不会使用这些方法，但在本书后面构建 Core MVC 用户界面时会用到。

### 控制器示例

# API 控制器基架

如果你曾使用过旧版 ASP.NET MVC，那么 Visual Studio 中丰富的基架支持功能一定让你印象深刻。如果你在 Visual Studio 2015 中使用过 .NET Core，可能会对基架支持的缺失感到失望。幸运的是，Visual Studio 2017 为 .NET Core 重新引入了基架支持！其中可用的基架项之一是 API 控制器，它会创建一个包含所有四种 HTTP 动词（`Get`、`Post`、`Put` 和 `Delete`）基本操作方法模板。

右键单击 `Controllers` 文件夹，选择“添加” ➤ “新建项”，然后在屏幕左侧选择“已安装” ➤ “Visual C#” ➤ “ASP.NET Core”，在右侧选择“Web API 控制器类”。将新类命名为 `CategoryController.cs`，如图 3-6 所示。

![A416920_1_En_3_Fig6_HTML.jpg](img/A416920_1_En_3_Fig6_HTML.jpg)

图 3-6. 添加 `CategoryController` 类

生成的模板如下所示：

```csharp
[Route("api/[controller]")]
public class CategoryController : Controller
{
    // GET: api/values
    [HttpGet]
    public IEnumerable Get()
    {
        return new string[] { "value1", "value2" };
    }
    // GET api/values/5
    [HttpGet("{id}")]
    public string Get(int id)
    {
        return "value";
    }
    // POST api/values
    [HttpPost]
    public void Post([FromBody]string value)
    {
    }
    // PUT api/values/5
    [HttpPut("{id}")]
    public void Put(int id, [FromBody]string value)
    {
    }
    // DELETE api/values/5
    [HttpDelete("{id}")]
    public void Delete(int id)
    {
    }
}
```

类的顶部是 `route` 属性。它定义了包含字面量 `api` 后跟控制器名称的路由。一个可路由到此控制器的示例 URL 如下（请注意，模板中的注释错误地将路由定义为 `"api/values"`）：

[`http://www.mysite.com/api/category`](http://www.mysite.com/api/category)

当使用 HTTP `Get` 命令（例如，从浏览器）调用上述 URL 时，第一个 `Get` 操作会执行并返回以下 JSON：

```json
[
    "value1",
    "value2"
]
```

如前所述，`HttpGet` 属性是可选的。如果方法在编写时不带该属性，也会得到相同的结果，如下所示：

```csharp
public IEnumerable Get()
{
    return new string[] { "value1", "value2" };
}
```

第二个 `Get` 方法将变量占位符 `{id}` 添加到了控制器级别定义的路由中。路由参数可以添加到 HTTP 动词属性中，如下所示：

```csharp
[HttpGet("{id}")]
public string Get(int id)
{
    return "value";
}
```

由于 HTTP `Get` 是默认方法，此方法也可以写成如下形式，并达到相同效果：

```csharp
[Route("{id}")]
public string Get(int id)
{
    return "value";
}
```

在继续编写实际应用程序代码之前，最后要讨论的示例是 `Post` 和 `Put` 方法。具体来说，是 `[FromBody]` 属性。该属性指示 Core MVC 应尝试通过一个称为模型绑定的过程，实例化指定数据类型（在这些简单示例中为 `string` 类型）的实例。

## 模型绑定

模型绑定是 Core MVC 获取可用的名称/值对（在上述示例中来自请求正文），并尝试使用反射重新构建指定类型的过程。如果一个或多个属性无法赋值（例如，由于数据类型转换问题或验证错误），绑定引擎会将 `ModelState.IsValid` 设置为 `false`。如果所有匹配的属性都成功赋值，绑定引擎会将 `ModelState.IsValid` 设置为 `true`。`ModelState` 还包含每个失败属性的错误信息。

## 更改 Visual Studio 启动设置

`launchSettings.json` 文件控制使用 Visual Studio 时调试体验的许多方面。如前所述，这些设置可以通过项目属性屏幕或直接更新文件本身来更改。打开该文件并将其更新为以下内容：

```json
{
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:8477/",
      "sslPort": 0
    }
  },
  "profiles": {
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": true,
      "launchUrl": "api/category",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "SpyStore.Service": {
      "commandName": "Project",
      "launchBrowser": true,
      "launchUrl": "api/category",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      },
      "applicationUrl": "http://localhost:40001"
    }
  }
}
```

需要更改的行已加粗。IIS Express 配置文件下的 `launchUrl` 属性必须更改为 `api/category`。Kestrel 配置文件的 `applicationUrl` 需要更改为端口 40001，与应用程序的 `Main` 方法中为 Kestrel 设置的端口相同。

## 运行应用程序

现在 `launchSettings.json` 文件已更新，可以像运行其他任何应用程序一样，在 Visual Studio 中按 F5 键运行该应用程序。如果选择器（如图 3-4 所示）设置为 `IIS Express`，则应用程序将通过 IIS Express 启动，VS 2017 会打开浏览器访问 `http://localhost:8477/api/category`。如果选项设置为 `SpyStore.Service`，则应用程序将通过 Kestrel 启动，VS 2017 会打开浏览器访问 `http://localhost:40001/api/category`。

.NET Core 还通过 .NET CLI（命令行接口）提供完整的命令行支持。打开命令提示符，导航到 `SpyStore.Service` 项目目录（与 `SpyStore.Service.csproj` 文件同级）。输入以下命令：

```bash
dotnet run
```

这将使用 `Program.cs` 文件的 `Main` 方法中的值，在 Kestrel 下启动应用程序。命令窗口中的输出应类似于：

```
WebAPI\Begin\SpyStore.Service\src\SpyStore.Service>dotnet run
Hosting environment: Production
Content root path: C:\GitHub\SpyStoreService\src\SpyStore.Service
Now listening on: http://*:40001
Application started. Press Ctrl+C to shut down.
```

请注意，环境设置为生产环境，因此不会为应用程序启动浏览器窗口。这表明 `launchSettings.json` 文件仅在使用 Visual Studio 2017 运行应用程序时使用。

要在不同环境下运行，请在命令窗口中设置该值。此设置将仅作用于当前命令窗口，不会更改您的机器设置。按 Ctrl+C 停止 Kestrel 服务和您的应用程序。将环境设置为开发环境（不区分大小写），然后通过输入以下命令运行应用程序：

# 异常过滤器

在 Web API 应用程序中发生异常时，并不会向用户显示错误页面。实际上，用户很少是个人，而通常是另一个应用程序（例如 MVC 应用程序）。与其仅仅返回 HTTP 500（服务器错误代码），不如在返回的 JSON 中附带额外信息，以便调用方应用程序能够做出适当响应。虽然将所有操作方法包裹在 `try-catch` 块中相当简单，但这样做会导致大量重复代码。

幸运的是，有一种更好的方法。Core MVC 允许创建过滤器，这些过滤器可以在管道的特定阶段之前或之后运行，或者在发生未处理异常时运行。过滤器可以全局应用，也可以在控制器级别或操作级别应用。对于此应用程序，您将构建一个异常过滤器，以返回格式化的 JSON（以及 HTTP 500），如果站点在调试模式下运行，则还会包含堆栈跟踪。

> **注意**
> 过滤器是 Core MVC 的一个极其强大的功能。在本章中，我们仅探讨异常过滤器，但还可以创建更多类型的过滤器，这些过滤器在构建 Core MVC 应用程序时可以节省大量时间。有关过滤器的完整信息，请参阅此处的文档：[`https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/filters`](https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/filters)。

## 创建 SpyStoreExceptionFilter

在 `SpyStore.Service` 项目中创建一个名为 `Filters` 的新目录，方法是单击项目名称并选择“添加”➤“新建文件夹”。在此文件夹中添加一个名为 `SpyStoreExceptionFilter.cs` 的新类，方法是右键单击该文件夹并选择“添加”➤“类”。

将以下 `using` 语句添加到类的顶部：

```csharp
using SpyStore.DAL.Exceptions;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using Microsoft.EntityFrameworkCore;
```

接下来，将类更改为公共类并实现 `IExceptionFilter` 接口，如下所示：

```csharp
public class SpyStoreExceptionFilter : IExceptionFilter
{
    public void OnException(ExceptionContext context)
    {
        throw new NotImplementedException();
    }
}
```

与 Core MVC 中大多数具有前后事件处理程序的过滤器不同，异常过滤器只有一个处理程序——`OnException`（或 `OnExceptionAsync`）。如果环境是 `Development`，则响应还应包含堆栈跟踪。添加一个类级别变量来保存开发指示器，并添加一个构造函数，如下所示：

```csharp
private readonly bool _isDevelopment;
public SpyStoreExceptionFilter(bool isDevelopment)
{
    _isDevelopment = isDevelopment;
}
```

实例化此过滤器时，您将使用 `IHostingEnvironment` 来确定它是否在开发环境中运行，如果是，则将堆栈跟踪包含在错误消息中，如下所示：

```csharp
string stackTrace = (_isDevelopment)?context.Exception.StackTrace:string.Empty;
```

最后，添加 `OnException` 事件处理程序的代码。流程非常简单：确定发生的异常类型，构建一个动态对象来包含要发送到调用请求的值，并返回一个适当的 `IActionResult`。每个 `BadRequestObjectResult` 和 `ObjectResult` 都会将匿名对象转换为 JSON 作为 HTTP 响应的一部分。执行此操作的代码如下所示：

```csharp
public void OnException(ExceptionContext context)
{
    var ex = context.Exception;
    string stackTrace = (_isDevelopment)?context.Exception.StackTrace:string.Empty;
    string message = ex.Message;
    string error = string.Empty;
    IActionResult actionResult;
    if (ex is InvalidQuantityException)
    {
        //返回 400
        error = "Invalid quantity request.";
        actionResult = new BadRequestObjectResult(
            new { Error = error, Message = message, StackTrace = stackTrace});
    }
    else if (ex is DbUpdateConcurrencyException)
    {
        //返回 400
        error = "Concurrency Issue.";
        actionResult = new BadRequestObjectResult(
            new { Error = error, Message = message, StackTrace = stackTrace });
    }
    else
    {
        error = "General Error.";
        actionResult = new ObjectResult(
            new { Error = error, Message = message, StackTrace = stackTrace })
        {
            StatusCode = 500
        };
    }
    context.Result = actionResult;
}
```

如果您希望异常过滤器吞掉异常并将响应设置为 200，请在设置 `Result` 之前添加以下行：

```csharp
context.ExceptionHandled = true;
```

## 为所有操作添加异常过滤器

过滤器可以全局设置，也可以在类级别或单个操作上设置。异常过滤器通常全局设置，接下来您将执行此操作。打开 `Startup.cs` 并将以下 `using` 语句添加到文件顶部：

```csharp
using SpyStore.Service.Filters;
```

接下来，导航到 `ConfigureServices` 方法。将 `AddMvcCore` 行更改为以下内容：

```csharp
services.AddMvcCore(config =>
    config.Filters.Add(new SpyStoreExceptionFilter(_env.IsDevelopment())))
    .AddJsonFormatters(j =>
    {
        j.ContractResolver = new DefaultContractResolver();
        j.Formatting = Formatting.Indented;
    });
```

这将为应用程序中的所有操作设置 `SpyStoreExceptionFilter`。

# 构建控制器

现在基础工作已经完成，是时候构建构成服务的控制器了。SpyStore 服务中的大多数控制器通过 HTTP `Get` 命令提供只读数据。`ShoppingCartController` 除了提供有关购物车的只读数据外，还包含读写操作的示例。

## 类别控制器

由于环境是开发环境，数据初始化程序会执行，并且由于日志记录配置，其输出会显示在控制台窗口中。输出的最后几行确认了环境：

```
Hosting environment: development
Content root path: C:\GitHub\SpyStoreService\src\SpyStore.Service
Now listening on: http://*:40001
Application started. Press Ctrl+C to shut down.
```

按 Ctrl+C 关闭应用程序。为了方便起见，在与 `SpyStore.Service.csproj` 文件相同的目录中创建一个名为 `run_development.cmd` 的新文件，并输入以下行：

```
set aspnetcore_environment=development
dotnet run
```

现在，要在 Visual Studio 外部以开发模式在 Kestrel 中运行应用程序，只需在文件资源管理器中双击该命令文件即可。

```
C:\GitHub\SpyStoreService\src\SpyStore.Service>set aspnetcore_environment=development
C:\GitHub\SpyStoreService\src\SpyStore.Service>dotnet run
```

要编程的第一个控制器是您之前添加的 `CategoryController`。删除 `Post`、`Put` 和 `Delete` 方法，因为它们在此控制器中未使用。将以下 `using` 语句添加到文件顶部：

```csharp
using SpyStore.DAL.Repos.Interfaces;
using SpyStore.Models.ViewModels.Base;
```

`CategoryController` 需要 `CategoryRepo` 和 `ProductRepo` 类的实例。这些已在 `Startup` 类的 `ConfigureServices` 方法中添加到 DI 容器中。控制器只需要 `ICategoryRepo` 和 `IProductRepo` 类型的参数。Core MVC DI 容器会完成所有工作。在类顶部添加以下属性以及以下构造函数代码：

```csharp
private ICategoryRepo Repo { get; set; }
private IProductRepo ProductRepo { get; set; }
public CategoryController(ICategoryRepo repo, IProductRepo productRepo)
{
    Repo = repo;
    ProductRepo = productRepo;
}
```

虽然在 Core MVC 的 RTM 版本中不是必需的，但可以将 `[FromServices]` 属性应用于参数，以指示参数由 DI 容器填充。

`Get` 方法使用本章已讨论的技术来返回 `Category` 记录列表，或按 `Id` 返回特定的 `Category`。将 `Get` 方法更新为以下代码：

```csharp
[HttpGet]
public IActionResult Get()
{
    return Ok(Repo.GetAll());
}
[HttpGet("{id}")]
public IActionResult Get(int id)
{
    var item = Repo.Find(id);
    if (item == null)
    {
        return NotFound();
    }
    return Json(item);
}
```

最后一个方法检索特定类别的所有产品。将以下代码添加到类中：

```csharp
[HttpGet("{categoryId}/products")]
public IEnumerable GetProductsForCategory(int categoryId)
    => ProductRepo.GetProductsForCategory(categoryId).ToList();
```

该路由向控制器路由添加了一个变量和一个字面量，并返回特定 `Category Id` 的所有产品及其类别信息。

### 客户控制器

`CustomerController` 提供了两个 API 方法，一个用于返回所有客户记录，另一个用于根据 `Id` 获取特定的 `Customer`。新建一个名为 `CustomerController.cs` 的控制器，并删除 `Post`、`Put` 和 `Delete` 方法。在文件顶部添加以下 `using` 语句：

```csharp
using SpyStore.Models.Entities;
using SpyStore.DAL.Repos.Interfaces;
```

保持 `Route` 属性不变，创建一个接受 `ICustomerRepo` 接口实例的构造函数，并添加一个私有变量来保存该实例，如下所示：

```csharp
[Route("api/[controller]")]
public class CustomerController : Controller
{
    private ICustomerRepo Repo { get; set; }
    public CustomerController(ICustomerRepo repo)
    {
        Repo = repo;
    }
    // 为简洁起见，省略了其他内容
}
```

将 `Get` 方法更新为以下内容：

```csharp
[HttpGet]
public IEnumerable Get() => Repo.GetAll();
[HttpGet("{id}")]
public IActionResult Get(int id)
{
    var item = Repo.Find(id);
    if (item == null)
    {
        return NotFound();
    }
    return new ObjectResult(item);
}
```

这些 `Get` 方法使用的格式与 `CategoryController` 中的 `Get` 方法不同，展示了另一种编写代码以实现相同结果的方式。

### 搜索控制器

`SearchController` 有一个操作方法，使用 `IProductRepo` 来搜索产品。无需创建新的控制器类，只需添加一个名为 `SearchController.cs` 的新类。删除新类的所有内容，并添加以下代码：

```csharp
using Microsoft.AspNetCore.Mvc;
using SpyStore.Models.ViewModels.Base;
using SpyStore.DAL.Repos.Interfaces;
using System.Collections.Generic;
namespace SpyStore.Service.Controllers
{
    [Route("api/[controller]")]
    public class SearchController : Controller
    {
        private IProductRepo Repo { get; set; }
        public SearchController(IProductRepo repo)
        {
            Repo = repo;
        }
        [HttpGet("{searchString}", Name = "SearchProducts")]
        public IEnumerable Search(string searchString)
            => Repo.Search(searchString);
    }
}
```

`Search` 方法使用了数据访问方法中创建的一个视图模型，并通过路由 `/api/search/{searchString}` 进行调用，如下例所示：

`http://localhost:8477/api/search/persuade%20anyone`

### 订单控制器

`OrdersController` 仅包含两个方法，一个用于获取客户的完整订单历史，另一个用于获取某个 `Customer` 的单个订单。创建一个名为 `OrdersController.cs` 的新类，清空其内容，并添加以下代码：

```csharp
using Microsoft.AspNetCore.Mvc;
using SpyStore.DAL.Repos.Interfaces;
namespace SpyStore.Service.Controllers
{
    [Route("api/[controller]/{customerId}")]
    public class OrdersController : Controller
    {
        private IOrderRepo Repo { get; set; }
        public OrdersController(IOrderRepo repo)
        {
            Repo = repo;
        }
        public IActionResult GetOrderHistory(int customerId)
        {
            var orderWithTotals = Repo.GetOrderHistory(customerId);
            return orderWithTotals == null ? (IActionResult)NotFound()
                : new ObjectResult(orderWithTotals);
        }
        [HttpGet("{orderId}", Name = "GetOrderDetails")]
        public IActionResult GetOrderForCustomer(int customerId, int orderId)
        {
            var orderWithDetails = Repo.GetOneWithDetails(customerId, orderId);
            return orderWithDetails == null ? (IActionResult)NotFound()
                : new ObjectResult(orderWithDetails);
        }
    }
}
```

基础路由将 `customerId` 变量占位符添加到了其他控制器中使用的标准 `api/[controller]` 路由中。该控制器接受一个 `IOrderRepo` 实例，这种模式现在应该很熟悉了。如果没有任何记录与查询匹配，这两个 HTTP `Get` 方法会返回 `NotFoundResult`。

# 控制器实现

`GetOrderHistory` 方法没有路由属性，因为它响应的是未对路由进行任何修改的 HTTP `Get` 请求。`GetOrderForCustomer` 操作方法返回一个 `IEnumerable<OrderWithDetailsAndProductInfo>`，这是数据访问库中的另一个视图模型。它还包含一个命名路由，该路由将在 `ShoppingCartController` 中发挥作用，稍后会介绍。

## 产品控制器

`ProductController` 具有（现在）标准的 `Get` 操作方法，以及另一个用于获取特色产品及其类别信息的操作方法。这三个方法都使用了数据访问层中的 `ProductAndCategoryBase` 视图模型。创建一个名为 `ProductController.cs` 的新类，清空模板代码，并添加以下代码：

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
using SpyStore.Models.ViewModels.Base;
using SpyStore.DAL.Repos.Interfaces;
using System.Linq;
namespace SpyStore.Service.Controllers
{
[Route("api/[controller]")]
public class ProductController : Controller
{
private IProductRepo Repo { get; set; }
public ProductController(IProductRepo repo)
{
Repo = repo;
}
[HttpGet]
public IEnumerable Get()
=> Repo.GetAllWithCategoryName().ToList();
[HttpGet("{id}")]
public IActionResult Get(int id)
{
var item = Repo.GetOneWithCategoryName(id);
if (item == null)
{
return NotFound();
}
return new ObjectResult(item);
}
[HttpGet("featured")]
public IEnumerable GetFeatured()
=> Repo.GetFeaturedWithCategoryName().ToList();
}
}
```

`GetFeatured` 操作方法在默认控制器路由中添加了一个字面量。

## 购物车控制器

最后一个要添加的控制器是示例应用程序的主力。除了返回客户的一个或全部购物车记录外，还实现了其余 CRUD 操作。最后一个方法执行存储过程来完成购买。

在 `Controllers` 目录中创建一个名为 `ShoppingCartController.cs` 的新类。清除现有代码，并添加以下 `using` 语句、命名空间、类定义和构造函数：

```csharp
using System;
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
using Newtonsoft.Json;
using SpyStore.DAL.Repos.Interfaces;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
namespace SpyStore.Service.Controllers
{
[Route("api/[controller]/{customerId}")]
public class ShoppingCartController : Controller
{
private IShoppingCartRepo Repo { get; set; }
public ShoppingCartController(IShoppingCartRepo repo)
{
Repo = repo;
}
}
}
```

上述代码现在应该很熟悉了。路由通过一个 `customerId` 变量扩展了标准路由。`IShoppingCartRepo` 的一个实例被注入到构造函数中，并赋值给一个类级别的变量。

`GetShoppingCartRecord` 操作方法根据 `Customer Id` 和 `Product Id` 从购物车中返回单条记录。`GetShoppingCart` 操作方法获取 `Customer Id` 的所有记录，并且还分配了一个路由名称，稍后将在此控制器中使用。添加以下代码：

```csharp
[HttpGet("{productId}")]
public CartRecordWithProductInfo GetShoppingCartRecord(int customerId, int productId)
=> Repo.GetShoppingCartRecord(customerId, productId);
[HttpGet(Name = "GetShoppingCart")]
public IEnumerable GetShoppingCart(int customerId)
=> Repo.GetShoppingCartRecords(customerId);
```

下一个要添加的操作方法是在购物车中创建新记录，用 HTTP 术语来说就是 POST。将以下代码添加到 `ShoppingCartController`：

```csharp
[HttpPost]
public IActionResult Create(int customerId, [FromBody] ShoppingCartRecord item)
{
if (item == null || !ModelState.IsValid)
{
return BadRequest();
}
item.DateCreated = DateTime.Now;
item.CustomerId = customerId;
Repo.Add(item);
return CreatedAtRoute("GetShoppingCart",
new { controller = "ShoppingCart", customerId = customerId });
}
```

客户 ID 通过路由传入，新的购物车记录通过请求体以 JSON 格式发送。`[FromBody]` 属性指示 Core MVC 使用模型绑定，从请求体包含的 JSON 中创建 `ShoppingCartRecord` 类的实例。与用于注入构造函数和方法的对象的 `FromServices` 属性不同，如果 JSON 在请求体中，则必须使用 `FromBody` 属性。如果没有传递任何内容（`item == null`）或者 JSON 包含无效值（`!ModelState.IsValid`），则返回一个新的 `BadRequestResult`。

如果从请求消息的 JSON 成功创建了新的 `ShoppingCartRecord`，则将 `DateCreated` 设置为当前日期，将 `CustomerId` 设置为路由值中的 `customerId`，并将该项添加到数据库中。

最后一行使用提供的值为名为 `GetShoppingCart` 的路由创建 URL，将 URL 添加到 HTTP 响应的标头中，并返回 HTTP 201 (Created)。创建的标头值将类似于：

```
Location: http://localhost:8477/api/ShoppingCart/0
```

`Update` 操作方法响应 HTTP `Put` 请求，然后将 `ShoppingCartRecord Id` 作为路由值的最后一部分，并从请求消息体包含的 JSON 中获取 `ShoppingCartRecord`。将以下代码添加到控制器：

```csharp
[HttpPut("{shoppingCartRecordId}")]
public IActionResult Update(int customerId, int shoppingCartRecordId,
[FromBody] ShoppingCartRecord item)
{
if (item == null || item.Id != shoppingCartRecordId || !ModelState.IsValid)
{
return BadRequest();
}
item.DateCreated = DateTime.Now;
Repo.Update(item);
//Location: http://localhost:8477/api/ShoppingCart/0 (201)
return CreatedAtRoute("GetShoppingCart", new { customerId = customerId });
}
```

在检查确保存在记录且模型绑定有效后，将 `DateCreated` 属性设置为当前日期，然后将其传递给仓库的 `Update` 方法。完成后，返回 HTTP 201，并将购物车的 URL 添加到响应的标头中。

最后一个 CRUD 操作是 `Delete` 操作方法。该方法将 `shoppingCartRecordId` 和 `TimeStamp` 属性的字符串版本添加到路由中，并且仅响应 HTTP `Delete` 请求。将以下代码添加到控制器：

```
[HttpDelete("{shoppingCartRecordId}/{timeStamp}")]
public IActionResult Delete(int customerId, int shoppingCartRecordId, string timeStamp)
{
    if (!timeStamp.StartsWith("\""))
    {
        timeStamp = $"\"{timeStamp}\"";
    }
    var ts = JsonConvert.DeserializeObject(timeStamp);
    Repo.Delete(shoppingCartRecordId, ts);
    return NoContent();
}
```

第一段代码确保 `timeStamp` 值包含引号，因为 `JsonConvert.DeserializeObject` 方法需要它们。然后将该字符串转换为 `byte[]`，并与 ID 一起传递给 `Delete` 方法。如果一切成功，则返回 `NoContentResult`，它对应于 HTTP 204。

最后一个操作方法是用于购买购物车中的商品。`Purchase` 操作方法在控制器路由末尾使用字面量 `buy`，并响应 HTTP `Post` 请求。作为预防措施，进行购买的客户会以 JSON 格式作为请求体发送到该方法中。将以下代码添加到控制器：

```
[HttpPost("buy")]
public IActionResult Purchase(int customerId, [FromBody] Customer customer)
{
    if (customer == null || customer.Id != customerId || !ModelState.IsValid)
    {
        return BadRequest();
    }
    int orderId;
    orderId = Repo.Purchase(customerId);
    //Location: http://localhost:8477/api/Orders/0/1
    return CreatedAtRoute("GetOrderDetails",
        routeValues: new { customerId = customerId, orderId = orderId },
        value: orderId);
}
}
```

如果所有值都检查通过，则调用仓库的 `Purchase` 方法。此方法返回新的 `OrderId`，然后将其传递给 `CreatedAtRoute` 方法。此版本调用另一个控制器（特别是 `OrdersController`）中的路由，并传入 `Customer Id` 和 `Order Id`。

## 使用组合解决方案

本章的源代码包含一个名为 `SpyStore.Service.Combined` 的文件夹。它包含第 2 章中的项目，而不是使用 NuGet 包。

## 单元测试解决方案

第 1 章介绍了使用 xUnit 进行单元测试。由于篇幅限制，文中未能涵盖对服务的测试，但请放心，我们提供了一套完整的单元/集成测试。

可下载的源代码中包含另一个名为 `SpyStore.Service.Tests` 的解决方案，它是 `SpyStore.Service` 项目的测试项目。出于调试目的，它被作为一个单独的项目包含在内。如果测试和服务都在同一个解决方案中，同时运行测试和服务会变得有些棘手。将两者分开为两个独立的解决方案会容易得多。

要运行单元测试，请确保 `SpyStore.Service` 正在运行（通过 .NET Core CLI 或 Visual Studio），然后像测试数据访问层时那样，在测试解决方案中执行测试。只需确保 `BaseTestClass` 中的 `ServiceAddress` 是正确的。

打开 `BaseTestClass.cs` 文件（位于 `SpyStore.Service.Tests` 项目的 `TestClasses\Base` 目录下），检查以下行是否包含运行中服务的正确 URL：

```
protected string ServiceAddress = "http://localhost:40001/";
```

## 源代码

完整的 `SpyStore.Service` 和 `SpyStore.Service.Tests` 解决方案可以在下载文件的 `Chapter 03` 子目录中找到。

## 本章小结

本章介绍了作为本书其余部分所涵盖的 UI 框架后端的 RESTful 服务。本章首先探讨了模型-视图-控制器模式和 ASP.NET Core MVC。

下一节探讨了 Core MVC 的关键部分，包括创建 Core MVC 项目、添加 NuGet 包，以及针对 SpyStore 的特定需求检查和更新项目中的每个文件。

接下来的一节介绍了路由，以及请求如何被导向你的控制器和操作。这引出了控制器和操作，创建了一个包含操作的示例控制器类，然后在 IIS 和 Kestrel 下运行。

接着，你创建了一个 `ExceptionFilter` 来处理操作方法中的错误，并将该过滤器连接到应用程序中的所有操作方法。最后一节为 SpyStore 服务构建了所有控制器。