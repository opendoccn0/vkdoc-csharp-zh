# 第二部分

## ASP.NET Core MVC 2 详解



到目前为止，你已经了解了 ASP.NET Core MVC 为何存在，并对其架构和底层设计目标有了深入理解。通过构建一个真实的电子商务应用程序，你已经对它进行了充分且长期的实践测试。现在是时候打开引擎盖，揭示该框架机制的完整细节了。

在本书的第二部分，我将深入探讨细节。首先，我会探索 ASP.NET Core MVC 应用程序的结构以及请求的处理方式。然后，我会重点关注各个功能特性，例如路由、控制器和操作、MVC 视图和标签助手系统，以及 MVC 与领域模型协同工作的方式。

## 14. 配置应用程序

配置这个话题可能看起来不那么有趣，但它能揭示很多关于 MVC 应用程序如何工作以及 HTTP 请求如何处理的信息。请抵制住跳过本章的诱惑，花些时间来理解配置系统如何塑造 MVC Web 应用程序。这将为你理解后续章节打下坚实的基础。

在本章中，我将解释如何使用这些来配置 MVC 应用程序，并展示 MVC 如何构建在 ASP.NET Core 平台提供的功能之上。表 14-1 将配置应用程序置于上下文中。

**表 14-1.** 将配置置于上下文中

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | `Program` 和 `Startup` 类以及 JSON 文件用于配置应用程序的工作方式及其依赖的包。 |
| 它为什么有用？ | 配置系统允许应用程序适应其环境并管理其包依赖关系。 |
| 如何使用它？ | 最重要的组件是 `Startup` 类，它用于创建服务（即在应用程序中提供通用功能的对象）和中间件组件（用于处理 HTTP 请求）。 |
| 是否有任何陷阱或限制？ | 在复杂的应用程序中，配置可能变得难以管理。请参阅“处理复杂配置”部分，了解旨在解决此问题的 ASP.NET 功能。 |
| 是否有任何替代方案？ | 没有。配置系统是 ASP.NET 不可或缺的一部分，也是设置 MVC 应用程序的方式。 |

表 14-2 总结了本章内容。

**表 14-2.** 章节总结

| 问题 | 解决方案 | 列表 |
| --- | --- | --- |
| 向应用程序添加功能 | 将 NuGet 包添加到 `csproj` 文件 | 5–8 |
| 管理 ASP.NET 应用程序的初始化 | 使用 `Program` 类 | 9–11 |
| 配置应用程序 | 使用 `Startup` 类的 `ConfigureServices` 和 `Configure` 方法 | 12–13 |
| 创建通用功能 | 使用 `ConfigureServices` 方法创建服务 | 14–16 |
| 生成内容响应 | 创建生成内容的中间件 | 17–19 |
| 阻止请求遍历请求管道 | 创建短路中间件 | 20–21 |
| 在其他中间件组件处理请求之前编辑请求 | 创建请求编辑中间件 | 22–24 |
| 编辑已被其他中间件组件处理过的响应 | 创建响应编辑中间件 | 25–26 |
| 设置 MVC 功能 | 使用 `UseMvc` 或 `UseMvcWithDefaultRoute` 方法 | |
| 为不同环境更改应用程序配置 | 使用托管环境服务 | |
| 处理应用程序错误 | 使用开发或生产错误处理中间件 | 29–30 |
| 在开发期间管理多个浏览器 | 使用 Browser Link | |
| 启用图像、JavaScript 文件和 CSS 文件 | 启用静态内容中间件 | |
| 将配置数据与 C# 代码分离 | 创建外部配置源，例如 JSON 文件 | 33–35 |
| 记录应用程序数据 | 使用日志记录中间件 | 36–38 |



## 准备将依赖注入与 Entity Framework Core 结合使用

- 禁用作用域验证

---

- 配置 MVC 服务
  - 使用选项功能

---

- 配置复杂应用程序
  - 使用多个外部文件或类
  - 41–45

---

### 准备示例项目

在本章中，我使用空模板创建了一个名为 `ConfiguringApps` 的新项目。我将在本章后面配置该应用程序，但需要先做好一些基础工作，为后续的修改做准备。

我将使用 Bootstrap 来设置本章 HTML 内容的样式，因此我通过 Bower 配置文件项模板创建了 `bower.json` 文件，并添加了清单 14-1 中所示的包。

```
{
  "name": "asp.net",
  "private": true,
  "dependencies": {
    "bootstrap": "4.0.0-alpha.6"
  }
}
```

*清单 14-1. 在 `ConfiguringApps` 文件夹的 `bower.json` 文件中添加 Bootstrap*

接下来，我创建了 `Controllers` 文件夹，并添加了一个名为 `HomeController.cs` 的类文件，用于定义清单 14-2 中所示的控制器。

```
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;

namespace ConfiguringApps.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() => View(new Dictionary<string, string> {
            ["Message"] = "This is the Index action"
        });
    }
}
```

*清单 14-2. `Controllers` 文件夹中 `HomeController.cs` 文件的内容*

我创建了 `Views/Home` 文件夹，并添加了一个名为 `Index.cshtml` 的视图文件，其内容如清单 14-3 所示。

```
@model Dictionary<string, string>
@{ Layout = null; }

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Result</title>
    <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.min.css" />
</head>
<body>
    <table class="table table-sm table-bordered">
        @foreach (var kvp in Model) {
            <tr><td>@kvp.Key</td><td>@kvp.Value</td></tr>
        }
    </table>
</body>
</html>
```

*清单 14-3. `Views/Home` 文件夹中 `Index.cshtml` 文件的内容*

视图中的 `link` 元素依赖内置的标记助手来选择 Bootstrap CSS 文件。为了启用内置标记助手，我使用 MVC 视图导入页面项模板在 `Views` 文件夹中创建了 `_ViewImports.cshtml` 文件，并添加了清单 14-4 中所示的表达式。

```
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

*清单 14-4. `Views` 文件夹中 `_ViewImports.cshtml` 文件的内容*

启动应用程序，您将看到图 14-1 中所示的消息。

![A338050_7_En_14_Fig1_HTML.jpg](img/A338050_7_En_14_Fig1_HTML.jpg)

*图 14-1. 运行示例应用程序*

---

## 配置项目

最重要的配置文件是 `<projectname>.csproj`，它取代了早期 ASP.NET Core 版本中使用的 `project.json` 文件。在示例项目中，该文件名为 `ConfiguringApps.csproj`，默认被 Visual Studio 隐藏，必须通过在解决方案资源管理器窗口中右键单击项目项，然后从弹出菜单中选择**编辑 ConfiguringApps.csproj** 来访问。清单 14-5 显示了 `ConfiguringApps.csproj` 文件的初始内容，该文件由 Visual Studio 作为空项目模板的一部分创建。

```
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>netcoreapp2.0</TargetFramework>
  </PropertyGroup>
</Project>
```

*清单 14-5. `ConfiguringApps` 文件夹中 `ConfiguringApps.csproj` 文件的内容*

`csproj` 文件用于配置 MSBuild 工具，该工具用于构建 .NET 项目。配置通过 XML 元素进行，表 14-3 描述了默认配置文件中的元素。我将在后续示例中使用其他配置元素，但表中的元素足以开始 ASP.NET Core MVC 项目的开发。

**表 14-3. 默认 `csproj` 文件中的 XML 配置元素**

| 元素 | 描述 |
| --- | --- |
| `Project` | 这是根元素，表示这是一个 MSBuild 配置文件。`Sdk` 属性设置为 `Microsoft.NET.Sdk.Web`，以提供构建项目所需的一组隐式包导入。 |



`PropertyGroup`

此元素对相关的配置属性进行分组，以增加文件的结构性。

`TargetFramework`

此元素指定生成过程所针对的 .NET Framework，并且必须在 `PropertyGroup` 元素内定义。默认值为 `netcoreapp2.0`，它针对 .NET Core 2.0。

`ItemGroup`

此元素对相关的配置项进行分组，以增加文件的结构性。

`Folder`

此元素告诉 MSBuild 如何处理项目中的文件夹。列表中的元素告诉 MSBuild 在发布应用程序时包含 `wwwroot` 文件夹。

`PackageReference`

此元素用于指定对 NuGet 包的依赖，该依赖通过 `Include` 和 `Version` 属性来标识。`Microsoft.AspNetCore.All` 包用于提供对提供 ASP.NET Core 和 MVC 框架功能的所有单个包的访问。

**向项目添加包**

`csproj` 文件最重要的作用是列出项目所依赖的包。当 Visual Studio 检测到 `csproj` 文件发生更改时，它会检查包列表，下载任何新增的包，并移除不再需要的包。

随着 ASP.NET Core 2 的发布，ASP.NET Core MVC、MVC 框架和 Entity Framework Core 所需的所有基本功能都包含在 `Microsoft.AspNetCore.All` 元包中。这是一个便利功能，避免了在开始新的开发工作时需要向项目添加一长串 NuGet 包。

即便如此，您仍然需要为第三方或高级功能添加 NuGet 包。向项目添加包有三种方法。第一种是选择“工具” ➤ “NuGet 包管理器” ➤ “管理解决方案的 NuGet 包”，这允许通过一个易于使用的界面来管理 NuGet 包。如果您是 .NET 开发新手，那么这是最佳方法，因为它减少了选择包时出错的可能性。

例如，要添加 `System.Net.Http` 包（该包提供发起（而非接收）HTTP 请求的支持），您可以转到包管理器的“浏览”部分，按名称搜索，并查看可用版本的完整列表，包括任何预发布版本，如图 14-2 所示。

![A338050_7_En_14_Fig2_HTML.jpg](img/A338050_7_En_14_Fig2_HTML.jpg)

图 14-2. 使用 NuGet 包管理器添加包

选择您需要的包和版本，选择需要该包的项目，然后单击“安装”按钮。Visual Studio 将下载该包并更新 `csproj` 文件。

您也可以使用命令行添加包，但这需要您知道所需包的名称（理想情况下，还需要知道版本）。列表 14-6 显示了您在 `ConfiguringApps` 文件夹中运行以将 `System.Net.Http` 包添加到项目的命令。

```
dotnet add package System.Net.Http --version 4.3.2
列表 14-6. 向项目添加包
```

NuGet 包管理器和 `dotnet add package` 命令都会向 `csproj` 文件添加 `PackageReference` 元素。如果您愿意，可以通过编辑配置文件手动添加 `PackageReference` 元素来添加包。这是最直接的方法，但需要小心，以避免输错包名或指定不存在的版本号。在列表 14-7 中，您可以看到为 `System.Net.Http` 包添加到 `csproj` 文件的内容。

```
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>netcoreapp2.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="System.Net.Http" Version="4.3.2" />
  </ItemGroup>
</Project>
列表 14-7. 在 ConfiguringApps 文件夹的 ConfiguringApps.csproj 文件中添加包
```

`PackageReference` 元素有一个指定包名称的 `Include` 属性和一个指定版本号的 `Version` 属性。

**向项目添加工具包**

尽管您可以通过不同方式添加常规包，但有些包扩展了 `dotnet` 命令行工具可执行的任务范围，这些包在 `csproj` 文件中需要一种不同类型的元素，即 `DotNetCliToolReference` 元素，而不是应用程序直接使用的功能包所使用的 `PackageReference` 元素。这些包只能通过直接编辑 `csproj` 文件来添加到项目中。

列表 14-8 显示了添加的包，该包允许使用本书第 1 部分中使用的 `dotnet ef` 命令创建和应用数据库迁移。

```
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>netcoreapp2.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.All" Version="2.0.0" />
    <DotNetCliToolReference Include="Microsoft.EntityFrameworkCore.Tools.DotNet" Version="2.0.0" />
  </ItemGroup>
</Project>
列表 14-8. 在 ConfiguringApps 文件夹的 ConfiguringApps.csproj 文件中添加工具包
```

当您向项目添加工具包时，您可以将 `DotNetCliToolReference` 元素与常规的 `PackageReference` 元素放在同一个 `ItemGroup` 中，就像我在列表 14-8 中所做的那样，或者创建一个单独的 `ItemGroup` 元素。当您保存对 `csproj` 文件的更改时，Visual Studio 将下载并安装这些包，并使用它们来配置 `dotnet` 命令行工具。

**理解 Program 类**

`Program` 类定义在一个名为 `Program.cs` 的文件中，它提供了运行应用程序的入口点，为 .NET 提供了一个 `Main` 方法，该方法可以被执行以配置托管环境并选择完成 ASP.NET Core 应用程序配置的类。`Program` 类的默认内容足以让大多数项目启动并运行，列表 14-9 显示了 Visual Studio 添加到项目中的默认代码。

```
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Logging;

namespace ConfiguringApps {
    public class Program {
        public static void Main(string[] args) {
            BuildWebHost(args).Run();
        }

        public static IWebHost BuildWebHost(string[] args) =>
            WebHost.CreateDefaultBuilder(args)
                .UseStartup<Startup>()
                .Build();
    }
}
列表 14-9. ConfiguringApps 文件夹中 Program.cs 文件的默认内容
```

`Main` 方法提供了所有 .NET 应用程序必须提供的入口点，以便运行时可以执行它们。`Program` 类中的 `Main` 方法调用 `BuildWebHost` 方法，该方法负责配置 ASP.NET Core。

`BuildWebHost` 方法使用 `WebHost` 类定义的静态方法来配置 ASP.NET Core。随着 ASP.NET Core 2 的发布，通过使用 `CreateDefaultBuilder` 方法简化了配置，该方法使用可能适合大多数项目的设置来配置 ASP.NET Core。调用 `UseStartup<Startup>` 方法来标识将提供应用程序特定配置的类；惯例是使用一个名为 `Startup` 的类，我将在本章后面描述。`Build` 方法处理所有配置设置并创建一个实现 `IWebHost` 接口的对象，该对象返回给 `Main` 方法，`Main` 方法调用 `Run` 来开始处理 HTTP 请求。

**深入配置细节**

`CreateDefaultBuilder` 方法是快速启动 ASP.NET Core 配置的一种便捷方式，但它确实隐藏了许多重要的细节，如果您需要更改应用程序的配置方式，这可能会成为一个问题。列表 14-10 用单独的语句替换了 `CreateDefaultBuilder` 方法，这些语句被调用来创建默认配置。



```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Logging;
using System.Reflection;
namespace ConfiguringApps {
public class Program {
public static void Main(string[] args) {
BuildWebHost(args).Run();
}
public static IWebHost BuildWebHost(string[] args) {
return new WebHostBuilder()
.UseKestrel()
.UseContentRoot(Directory.GetCurrentDirectory())
.ConfigureAppConfiguration((hostingContext, config) => {
var env = hostingContext.HostingEnvironment;
config.AddJsonFile("appsettings.json", optional: true,
reloadOnChange: true)
.AddJsonFile($"appsettings.{env.EnvironmentName}.json",
optional: true, reloadOnChange: true);
if (env.IsDevelopment()) {
var appAssembly =
Assembly.Load(new AssemblyName(env.ApplicationName));
if (appAssembly != null) {
config.AddUserSecrets(appAssembly, optional: true);
}
}
config.AddEnvironmentVariables();
if (args != null) {
config.AddCommandLine(args);
}
})
.ConfigureLogging((hostingContext, logging) => {
logging.AddConfiguration(
hostingContext.Configuration.GetSection("Logging"));
logging.AddConsole();
logging.AddDebug();
})
.UseIISIntegration()
.UseDefaultServiceProvider((context, options) => {
options.ValidateScopes =
context.HostingEnvironment.IsDevelopment();
})
.UseStartup()
.Build();
}
}
}
```
*列表 14-10. ConfiguringApps 文件夹中 Program.cs 文件里的详细配置语句*

表 14-4 列出了添加到 `BuildWebHost` 方法中的每个配置方法，并简要说明了它们的作用。

**表 14-4. 默认的 ASP.NET Core 配置方法**

| 名称 | 描述 |
| --- | --- |
| `UseKestrel` | 此方法配置 Kestrel Web 服务器，如“直接使用 Kestrel”边栏所述。 |
| `UseContentRoot` | 此方法配置应用程序的根目录，用于加载配置文件以及提供静态内容（如图像、JavaScript 和 CSS）。 |
| `ConfigureAppConfiguration` | 此方法用于准备应用程序的配置数据，如本章后面的“配置应用程序”部分所述。 |
| `AddUserSecrets` | 此方法用于将敏感数据存储在代码文件之外，如 [`https://docs.microsoft.com/en-us/aspnet/core/security/app-secrets`](https://docs.microsoft.com/en-us/aspnet/core/security/app-secrets) 所述。这是一个有些笨拙的功能，本书中不会使用。 |
| `ConfigureLogging` | 此方法用于配置应用程序的日志记录，如本章后面的“配置日志记录”部分所述。 |
| `UseIISIntegration` | 此方法启用与 IIS 和 IIS Express 的集成。 |
| `UseDefaultServiceProvider` | 此方法用于配置依赖注入，如“配置依赖注入”部分所述。 |
| `UseStartup` | 此方法指定用于配置 ASP.NET 的类，如“理解 Startup 类”部分所述。 |

我将在本章后面解释列表 14-10 中显示的一些更复杂的语句。现在，我将移除部分配置语句，只保留基本配置，如列表 14-11 所示。

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Logging;
using System.Reflection;
namespace ConfiguringApps {
public class Program {
public static void Main(string[] args) {
BuildWebHost(args).Run();
}
public static IWebHost BuildWebHost(string[] args) {
return new WebHostBuilder()
.UseKestrel()
.UseContentRoot(Directory.GetCurrentDirectory())
.UseIISIntegration()
.UseStartup()
.Build();
}
}
}
```
*列表 14-11. 简化 ConfiguringApps 文件夹中 Program.cs 文件的配置*

这些语句提供了适用于大多数 ASP.NET Core MVC 应用程序的基本配置。在解释相关功能时，我会逐步添加回其他语句。

## 直接使用 Kestrel

Kestrel 是一个跨平台 Web 服务器，专为运行 ASP.NET Core 应用程序而设计。当你使用 IIS Express（Visual Studio 在开发期间提供的服务器）或完整版 IIS（.NET 应用程序的传统 Web 平台）运行 ASP.NET Core 应用程序时，它会自动被使用。

你也可以根据需要直接运行 Kestrel，这意味着你可以在任何受支持的平台上运行 ASP.NET Core MVC 应用程序，从而绕过 IIS 仅限 Windows 的限制。有两种方法可以使用 Kestrel 运行应用程序。第一种是单击 Visual Studio 工具栏上 IIS Express 按钮右侧的箭头，然后选择与项目名称匹配的条目。这将打开一个新的命令提示符，并使用 Kestrel 运行应用程序。

你也可以通过打开自己的命令提示符，导航到包含应用程序配置文件的文件夹（包含 `csproj` 文件的文件夹），然后运行以下命令来实现相同的效果：

```
dotnet run
```

默认情况下，Kestrel 服务器开始监听端口 5000 上的 HTTP 请求。如果项目中存在 `Properties/launchSettings.json` 文件，应用程序的 HTTP 端口和环境将从该文件中读取。

## 理解 Startup 类

`Program` 类负责启动应用程序，但最重要的配置工作通过 `UseStartup` 方法委托，如下所示：

```
...
.UseStartup()
...
```

`UseStartup` 方法依赖一个类型参数来标识将配置 ASP.NET Core 的类。这个类的常规名称是 `Startup`，这也是 ASP.NET Core MVC 项目模板（包括用于创建本章示例项目的 Empty 模板）所使用的名称。

研究 `Startup` 类的工作原理有助于理解 HTTP 请求的处理方式以及 MVC 如何集成到 ASP.NET Core 平台的其余部分中。

在本节中，我将从最简单的 `Startup` 类开始，逐步添加功能以演示不同配置选项的效果，最终得到一个适用于大多数 MVC 项目的配置。作为起点，列表 14-12 显示了 Visual Studio 添加到 Empty 项目中的 `Startup` 类，它设置了足够的功能来让 ASP.NET Core 处理 HTTP 请求。


```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
namespace ConfiguringApps {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
if (env.IsDevelopment()) {
app.UseDeveloperExceptionPage();
}
app.Run(async (context) => {
await context.Response.WriteAsync("Hello World!");
});
}
}
}
```

清单 14-12. `Startup.cs`文件的初始内容

`Startup`类定义了两个方法：`ConfigureServices`和`Configure`，它们用于设置应用程序所需的共享功能，并告诉 ASP.NET Core 如何使用这些功能。

当应用程序启动时，ASP.NET Core 会创建`Startup`类的新实例，并调用其`ConfigureServices`方法，以便应用程序可以创建其服务。正如我在“理解 ASP.NET 服务”一节中所解释的，服务是为应用程序其他部分提供功能的对象。这是一个模糊的描述，但这是因为服务几乎可以提供任何功能。

服务创建完成后，ASP.NET 会调用`Configure`方法。`Configure`方法的目的是设置请求管道，这是一组用于处理传入 HTTP 请求并为其生成响应的组件——称为中间件。我将在“理解 ASP.NET 中间件”一节中解释请求管道的工作原理，并演示如何创建中间件组件。图 14-3 展示了 ASP.NET 使用`Startup`类的方式。

![A338050_7_En_14_Fig3_HTML.jpg](img/A338050_7_En_14_Fig3_HTML.jpg)

图 14-3. ASP.NET 如何使用`Startup`类配置应用程序

一个只为所有请求返回相同“Hello, World”消息的`Startup`类并不是特别有用，因此在详细解释该类中方法的作用之前，我需要先启用 MVC，如清单 14-13 所示。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
namespace ConfiguringApps {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseMvcWithDefaultRoute();
}
}
}
```

清单 14-13. 在`ConfiguringApps`文件夹的`Startup.cs`文件中启用 MVC

有了这些新增内容（我将在后续章节中解释），就有了足够的底层结构来处理 HTTP 请求并使用控制器和视图生成响应。如果你运行应用程序，将看到如图 14-4 所示的输出。

![A338050_7_En_14_Fig4_HTML.jpg](img/A338050_7_En_14_Fig4_HTML.jpg)

图 14-4. 启用 MVC 的效果

请注意，内容没有样式。清单 14-13 中的最小配置没有提供任何对提供静态内容（如 CSS 样式表和 JavaScript 文件）的支持，因此`Index.cshtml`视图渲染的 HTML 中的`link`元素会生成一个对 Bootstrap CSS 样式表的请求，而应用程序无法处理该请求，这阻止了浏览器获取所需的样式信息。我将在“添加剩余的中间件组件”一节中解决这个问题。

## 理解 ASP.NET 服务

ASP.NET Core 会调用`Startup.ConfigureServices`方法，以便应用程序可以设置其所需的服务。术语“服务”指的是为应用程序其他部分提供功能的任何对象。如前所述，这是一个模糊的描述，因为服务可以做应用程序需要的任何事情。例如，我向项目添加了一个`Infrastructure`文件夹，并在其中添加了一个名为`UptimeService.cs`的类文件，用于定义清单 14-14 中所示的类。

```csharp
using System.Diagnostics;
namespace ConfiguringApps.Infrastructure {
public class UptimeService {
private Stopwatch timer;
public UptimeService() {
timer = Stopwatch.StartNew();
}
public long Uptime => timer.ElapsedMilliseconds;
}
}
```

清单 14-14. `Infrastructure`文件夹中`UptimeService.cs`文件的内容

当创建这个类的实例时，其构造函数会启动一个计时器，用于跟踪应用程序已运行的时间。这是一个很好的服务示例，因为它提供了可在应用程序其余部分使用的功能，并且它受益于在应用程序启动时创建。

ASP.NET 服务通过`Startup`类的`ConfigureServices`方法进行注册。在清单 14-15 中，你可以看到我如何注册了`UptimeService`类。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using ConfiguringApps.Infrastructure;
namespace ConfiguringApps {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseMvcWithDefaultRoute();
}
}
}
```

清单 14-15. 在`ConfiguringApps`文件夹的`Startup.cs`文件中注册自定义服务

`ConfigureServices`方法接收一个实现了`IServiceCollection`接口的对象作为其参数。服务通过调用`IServiceCollection`接口上的扩展方法来注册，这些扩展方法指定了不同的配置选项。我将在第 18 章中描述创建服务的可用选项，但目前我使用了`AddSingleton`方法，这意味着整个应用程序将共享一个`UptimeService`对象。

服务与一个称为依赖注入的功能密切相关，该功能允许控制器等组件轻松获取服务，我将在第 18 章中深入描述。在`Startup.ConfigureServices`中注册的服务可以通过创建一个接受所需服务类型参数的构造函数来访问。清单 14-16 显示了我添加到`Home`控制器中的构造函数，用于接收我在清单 14-15 中创建的共享`UptimeService`对象。我还更新了控制器的`Index`操作方法，使其在生成的视图数据中包含服务`Uptime`属性的值。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
using ConfiguringApps.Infrastructure;
namespace ConfiguringApps.Controllers {
public class HomeController : Controller {
private UptimeService uptime;
public HomeController(UptimeService up) => uptime = up;
public ViewResult Index()
=> View(new Dictionary {
["Message"] = "This is the Index action",
["Uptime"] = $"{uptime.Uptime}ms"
});
}
}
```

清单 14-16. 在`Controllers`文件夹的`HomeController.cs`文件中访问服务


### 当 MVC 需要 `Home` 控制器类的实例来处理 HTTP 请求时，它会检查 `HomeController` 构造函数，发现其需要一个 `UptimeService` 对象。接着，MVC 会检查已在 `Startup` 类中配置的服务集合，发现 `UptimeService` 已被配置为所有请求共用一个 `UptimeService` 对象，因此在创建 `HomeController` 时，会将该对象作为构造函数参数传入。

服务可以通过更复杂的方式进行注册和消费，但此示例展示了服务背后的核心思想，并说明了在 `Startup` 类中定义服务如何让你定义可在整个应用程序中使用的功能或数据。

如果你运行应用程序并请求默认 URL，你将看到一个响应，其中包含自应用程序启动以来的毫秒数，该数值从 `Startup` 类中创建的 `UptimeService` 对象获取，如图 14-5 所示。（严格来说，这是自 `UptimeService` 服务对象创建以来的时间，但这与应用程序启动时间非常接近，对于本章的目的而言，可以忽略不计）。

![A338050_7_En_14_Fig5_HTML.jpg](img/A338050_7_En_14_Fig5_HTML.jpg)

图 14-5. 使用一个简单的服务

每次收到对默认 URL 的请求时，MVC 都会创建一个新的 `HomeController` 对象，并将共享的 `UptimeService` 对象作为构造函数参数提供给它。这使得 `Home` 控制器能够访问应用程序的运行时间，而无需关心此信息是如何提供或实现的。

## 理解内置的 MVC 服务

像 MVC 这样复杂的包会使用许多服务；有些供其内部使用，有些则为开发者提供功能。包定义了扩展方法，通过一次方法调用即可设置它们所需的所有服务。对于 MVC 而言，这个方法叫做 `AddMvc`，它是我添加到 `Startup` 类中以使 MVC 正常工作的两个方法之一。

```
...
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton();
services.AddMvc();
}
...
```

此方法设置了 MVC 所需的所有服务，而无需在 `ConfigureServices` 方法中列出大量单独的服务。

**注意：** Visual Studio 的 IntelliSense 功能会显示一长串其他扩展方法，你可以在 `ConfigureServices` 方法中对 `IServiceCollection` 对象调用这些方法。其中一些方法，如 `AddSingleton` 和 `AddScoped`，用于以不同方式注册服务。其他方法，如 `AddRouting` 或 `AddCors`，则添加 `AddMvc` 方法已经应用过的单个服务。结果是，对于大多数应用程序而言，`ConfigureServices` 方法只包含少量自定义服务、对 `AddMvc` 方法的调用，以及（可选）一些用于配置内置服务的语句，我将在“配置 MVC 服务”一节中对此进行描述。

## 理解 ASP.NET 中间件

在 ASP.NET Core 中，中间件是指组合起来形成请求管道的组件。请求管道像链条一样排列，当新请求到达时，它会被传递给链条中的第一个中间件组件。该组件检查请求，并决定是处理它并生成响应，还是将其传递给链条中的下一个组件。一旦请求被处理，将返回给客户端的响应会沿着链条传回，这使得所有前面的组件都可以检查或修改它。

中间件组件的工作方式可能看起来有点奇怪，但它为应用程序的组装方式提供了很大的灵活性。理解中间件的使用如何塑造应用程序可能很重要，尤其是当你没有得到预期的响应时。为了解释中间件系统的工作原理，我将创建一些自定义组件，演示你将遇到的四种中间件类型。

### 创建内容生成中间件

最重要的中间件类型是为客户端生成内容的中间件，MVC 就属于这一类。为了在不涉及 MVC 复杂性的情况下创建一个内容生成中间件组件，我在 `Infrastructure` 文件夹中添加了一个名为 `ContentMiddleware.cs` 的类，并用它来定义清单 14-17 中所示的类。

```
using System.Text;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Http;
namespace ConfiguringApps.Infrastructure {
public class ContentMiddleware {
private RequestDelegate nextDelegate;
public ContentMiddleware(RequestDelegate next) => nextDelegate = next;
public async Task Invoke(HttpContext httpContext) {
if (httpContext.Request.Path.ToString().ToLower() == "/middleware") {
await httpContext.Response.WriteAsync(                     "This is from the content middleware", Encoding.UTF8);
} else {
await nextDelegate.Invoke(httpContext);
}
}
}
}
```

清单 14-17. `Infrastructure` 文件夹中 `ContentMiddleware.cs` 文件的内容

中间件组件不实现接口，也不派生自公共基类。相反，它们定义一个接受 `RequestDelegate` 对象的构造函数，并定义一个 `Invoke` 方法。`RequestDelegate` 对象代表链条中的下一个中间件组件，当 ASP.NET 收到 HTTP 请求时，会调用 `Invoke` 方法。

关于 HTTP 请求和将返回给客户端的响应的信息，通过 `Invoke` 方法的 `HttpContext` 参数提供。我将在第 17 章中描述 `HttpContext` 类及其属性，但对于本章而言，只需知道清单 14-17 中的 `Invoke` 方法会检查 HTTP 请求，看请求是否发送到了 `/middleware` URL。如果是，则向客户端发送一个简单的文本响应；如果使用了不同的 URL，则请求会被转发给链条中的下一个组件。

请求管道在 `Startup` 类的 `Configure` 方法中设置。在清单 14-18 中，我从示例应用程序中移除了 MVC 方法，并将 `ContentMiddleware` 类作为管道中的唯一组件。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using ConfiguringApps.Infrastructure;
namespace ConfiguringApps {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseMiddleware();
}
}
}
```

清单 14-18. 在 `ConfiguringApps` 文件夹的 `Startup.cs` 文件中使用自定义中间件

自定义中间件组件通过 `Configure` 方法中的 `UseMiddleware` 扩展方法进行注册。`UseMiddleware` 方法使用类型参数来指定中间件类。这样 ASP.NET Core 就可以构建一个将要使用的所有中间件组件的列表，然后实例化它们以创建链条。如果你运行应用程序并请求 `/middleware` URL，你将看到如图 14-6 所示的结果。

![A338050_7_En_14_Fig6_HTML.jpg](img/A338050_7_En_14_Fig6_HTML.jpg)



图 14-6.  
从自定义中间件组件生成内容  

图 14-7 展示了我使用 `ContentMiddleware` 类创建的中间件管道。当 ASP.NET Core 收到 HTTP 请求时，它会将请求传递给在 `Startup` 类中注册的唯一中间件组件。如果 URL 是 `/middleware`，则该组件会生成一个结果，该结果会返回给 ASP.NET Core 并发送给客户端。  

![A338050_7_En_14_Fig7_HTML.jpg](img/A338050_7_En_14_Fig7_HTML.jpg)  

图 14-7.  
示例中间件管道  

如果 URL 不是 `/middleware`，则 `ContentMiddleware` 类会将请求传递给链中的下一个组件。由于没有其他组件，该请求会到达 ASP.NET Core 在创建管道时提供的后备处理器，该处理器会沿管道反向发送请求（一旦你了解了其他类型的中间件如何工作，这个过程就会更有意义）。  

## 在中间件中使用服务  

并非只有控制器才能使用在 `ConfigureServices` 方法中设置的服务。ASP.NET Core 会检查中间件类的构造函数，并使用服务为已定义的任何参数提供值。在清单 14-19 中，我为 `ContentMiddleware` 类的构造函数添加了一个参数，告诉 ASP.NET Core 它需要一个 `UptimeService` 对象。  

```  
using System.Text;  
using System.Threading.Tasks;  
using Microsoft.AspNetCore.Http;  

namespace ConfiguringApps.Infrastructure {  
    public class ContentMiddleware {  
        private RequestDelegate nextDelegate;  
        private UptimeService uptime;  

        public ContentMiddleware(RequestDelegate next, UptimeService up) {  
            nextDelegate = next;  
            uptime = up;  
        }  

        public async Task Invoke(HttpContext httpContext) {  
            if (httpContext.Request.Path.ToString().ToLower() == "/middleware") {  
                await httpContext.Response.WriteAsync(  
                    "This is from the content middleware " +  
                    $"(uptime: {uptime.Uptime}ms)", Encoding.UTF8);  
            } else {  
                await nextDelegate.Invoke(httpContext);  
            }  
        }  
    }  
}  
```  

清单 14-19.  
在 `Infrastructure` 文件夹的 `ContentMiddleware.cs` 文件中使用服务  

能够使用服务意味着中间件组件可以共享通用功能并避免代码重复。运行应用程序并请求 `/middleware` URL，你将看到如图 14-8 所示的输出。  

![A338050_7_En_14_Fig8_HTML.jpg](img/A338050_7_En_14_Fig8_HTML.jpg)  

图 14-8.  
在自定义中间件中使用服务  

## 创建短路中间件  

下一种类型的中间件会在请求到达内容生成组件之前拦截它们，以便短路管道处理过程，这通常是为了性能目的。清单 14-20 显示了我添加到 `Infrastructure` 文件夹中名为 `ShortCircuitMiddleware.cs` 的类文件的内容。  

```  
using System.Linq;  
using System.Threading.Tasks;  
using Microsoft.AspNetCore.Http;  

namespace ConfiguringApps.Infrastructure {  
    public class ShortCircuitMiddleware {  
        private RequestDelegate nextDelegate;  

        public ShortCircuitMiddleware(RequestDelegate next) => nextDelegate = next;  

        public async Task Invoke(HttpContext httpContext) {  
            if (httpContext.Request.Headers["User-Agent"]  
                .Any(h => h.ToLower().Contains("edge"))) {  
                httpContext.Response.StatusCode = 403;  
            } else {  
                await nextDelegate.Invoke(httpContext);  
            }  
        }  
    }  
}  
```  

清单 14-20.  
`Infrastructure` 文件夹中 `ShortCircuitMiddleware.cs` 文件的内容  

这个中间件组件会检查请求的 `User-Agent` 标头，浏览器使用该标头来标识自身。使用 `User-Agent` 标头来识别特定浏览器在实际应用中不够可靠，但对于本例来说已经足够了。  

使用术语*短路*是因为这种类型的中间件并不总是将请求转发给链中的下一个组件。在这种情况下，如果 `User-Agent` 标头包含术语 `edge`，该组件会将状态码设置为 `403 – Forbidden`，并且不会将请求转发给下一个组件。由于请求被拒绝，允许请求被其他组件处理是没有意义的，这会不必要地消耗系统资源。相反，请求处理会提前终止，并将 403 响应发送给客户端。  

中间件组件按照它们在 `Startup` 类中设置的顺序接收请求，这意味着短路中间件必须在内容生成中间件之前设置，如清单 14-21 所示。  

```  
using System;  
using System.Collections.Generic;  
using System.Linq;  
using System.Threading.Tasks;  
using Microsoft.AspNetCore.Builder;  
using Microsoft.AspNetCore.Hosting;  
using Microsoft.AspNetCore.Http;  
using Microsoft.Extensions.DependencyInjection;  
using ConfiguringApps.Infrastructure;  

namespace ConfiguringApps {  
    public class Startup {  
        public void ConfigureServices(IServiceCollection services) {  
            services.AddSingleton<UptimeService>();  
            services.AddMvc();  
        }  

        public void Configure(IApplicationBuilder app, IHostingEnvironment env) {  
            app.UseMiddleware<ShortCircuitMiddleware>();  
            app.UseMiddleware<ContentMiddleware>();  
        }  
    }  
}  
```  

清单 14-21.  
在 `ConfiguringApps` 文件夹的 `Startup.cs` 文件中注册短路中间件  

如果你运行应用程序并使用 Microsoft Edge 浏览器请求任何 URL，你将看到 403 错误。来自其他浏览器的请求会被 `ShortCircuitMiddleware` 组件忽略，并传递给链中的下一个组件，这意味着当请求的 URL 是 `/middleware` 时，将生成响应。图 14-9 显示了将短路组件添加到中间件管道的情况。  

![A338050_7_En_14_Fig9_HTML.jpg](img/A338050_7_En_14_Fig9_HTML.jpg)  

图 14-9.  
向中间件管道添加短路组件  

## 创建请求编辑中间件  

接下来要检查的中间件组件类型不会生成响应。相反，它会在请求到达链中后续的其他组件之前修改请求。这种中间件主要用于平台集成，以使用特定于平台的功能来丰富 ASP.NET Core 对 HTTP 请求的表示。它还可以用于准备请求，以便后续组件更容易处理。作为演示，我将 `BrowserTypeMiddleware.cs` 文件添加到 `Infrastructure` 文件夹，并使用它来定义清单 14-22 中所示的中间件组件。  

```  
using System.Linq;  
using System.Threading.Tasks;  
using Microsoft.AspNetCore.Http;  

namespace ConfiguringApps.Infrastructure {  
    public class BrowserTypeMiddleware {  
        private RequestDelegate nextDelegate;  

        public BrowserTypeMiddleware(RequestDelegate next) => nextDelegate = next;  

        public async Task Invoke(HttpContext httpContext) {  
            httpContext.Items["EdgeBrowser"]  
                = httpContext.Request.Headers["User-Agent"]  
                    .Any(v => v.ToLower().Contains("edge"));  
            await nextDelegate.Invoke(httpContext);  
        }  
    }  
}  
```  

清单 14-22.  
`Infrastructure` 文件夹中 `BrowserTypeMiddleware.cs` 文件的内容  

该组件会检查请求的 `User-Agent` 标头，并查找术语 `edge`，这表明该请求可能是使用 Edge 浏览器发出的。`HttpContext` 对象通过 `Items` 属性提供了一个字典，用于在组件之间传递数据，标头搜索的结果会以键 `EdgeBrowser` 存储。



为了演示中间件组件如何协作，清单 14-23 展示了`ShortCircuitMiddleware`类，当请求来自 Edge 浏览器时，它会拒绝该请求，其决策基于`BrowserTypeMiddleware`组件生成的数据。

```
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Http;
namespace ConfiguringApps.Infrastructure {
public class ShortCircuitMiddleware {
private RequestDelegate nextDelegate;
public ShortCircuitMiddleware(RequestDelegate next) => nextDelegate = next;
public async Task Invoke(HttpContext httpContext) {
if (httpContext.Items["EdgeBrowser"] as bool? == true) {
httpContext.Response.StatusCode = 403;
} else {
await nextDelegate.Invoke(httpContext);
}
}
}
}
```

就其性质而言，编辑请求的中间件组件需要放置在与它们协作或依赖它们所做更改的组件之前。在清单 14-24 中，我将`BrowserTypeMiddleware`类注册为管道中的第一个组件。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using ConfiguringApps.Infrastructure;
namespace ConfiguringApps {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseMiddleware();
app.UseMiddleware();
app.UseMiddleware();
}
}
}
```

将组件放在管道的起始位置可确保请求在被其他组件接收之前已被修改，如图 14-10 所示。

![A338050_7_En_14_Fig10_HTML.jpg](img/A338050_7_En_14_Fig10_HTML.jpg)

图 14-10. 向中间件管道添加响应编辑组件

### 创建响应编辑中间件

最后一种类型的中间件对管道中其他组件生成的响应进行操作。这对于记录请求及其响应的详细信息或处理错误非常有用。清单 14-25 展示了`ErrorMiddleware.cs`文件的内容，我将其添加到`Infrastructure`文件夹中以演示此类中间件组件。

```
using System.Text;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Http;
namespace ConfiguringApps.Infrastructure {
public class ErrorMiddleware {
private RequestDelegate nextDelegate;
public ErrorMiddleware(RequestDelegate next) {
nextDelegate = next;
}
public async Task Invoke(HttpContext httpContext) {
await nextDelegate.Invoke(httpContext);
if (httpContext.Response.StatusCode == 403) {
await httpContext.Response
.WriteAsync("Edge not supported", Encoding.UTF8);
} else if (httpContext.Response.StatusCode == 404) {
await httpContext.Response
.WriteAsync("No content middleware response", Encoding.UTF8);
}
}
}
}
```

该组件在请求经过中间件管道并生成响应之前，对请求不感兴趣。如果响应状态码是 403 或 404，则该组件会向响应添加一条描述性消息。所有其他响应都会被忽略。清单 14-26 展示了在`Startup`类中注册该组件类的情况。

> **提示**
> 您可能想知道`404 – Not Found`状态码来自何处，因为它并非由我创建的三个中间件组件中的任何一个设置的。答案是，当请求进入管道时，这是 ASP.NET 配置响应的方式，并且如果没有中间件组件更改响应，这就是返回给客户端的结果。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using ConfiguringApps.Infrastructure;
namespace ConfiguringApps {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseMiddleware();
app.UseMiddleware();
app.UseMiddleware();
app.UseMiddleware();
}
}
}
```

我将`ErrorMiddleware`类注册为管道中的第一个位置。对于一个只对响应感兴趣的组件来说，这似乎有些奇怪，但将组件注册在链的起始位置可确保它能够检查任何其他组件生成的响应，如图 14-11 所示。如果将此组件放在管道的后面，则它只能检查部分其他组件生成的响应。

![A338050_7_En_14_Fig11_HTML.jpg](img/A338050_7_En_14_Fig11_HTML.jpg)

图 14-11. 向中间件管道添加响应编辑组件

您可以通过启动应用程序并请求除`/middleware`之外的任何 URL 来查看新中间件的效果。结果将是图 14-12 中显示的错误消息。

![A338050_7_En_14_Fig12_HTML.jpg](img/A338050_7_En_14_Fig12_HTML.jpg)

图 14-12. 编辑其他中间件组件的响应

## 理解 Configure 方法如何被调用

ASP.NET Core 平台在调用`Configure`方法之前会检查它，并获取其参数列表，然后使用在`ConfigureServices`方法中设置的服务或使用表 14-5 中所示的特殊服务来提供这些参数。

**表 14-5. 可作为 Configure 方法参数的特殊服务**

| 类型 | 描述 |
| --- | --- |
| `IApplicationBuilder` | 此接口定义了设置应用程序中间件管道所需的功能。 |
| `IHostingEnvironment` | 此接口定义了区分不同类型环境（如开发环境和生产环境）所需的功能。 |

## 使用应用程序构建器

虽然您不必为`Configure`方法定义任何参数，但大多数`Startup`类至少会使用`IApplicationBuilder`接口，因为它允许创建中间件管道，正如本章前面所演示的那样。对于自定义中间件组件，使用`UseMiddleware`扩展方法来注册类。复杂的内容生成中间件包提供了一个单一方法，可以一步设置其所有中间件组件，就像它们为定义所使用的服务提供单一方法一样。对于 MVC，有两个可用的扩展方法，如表 14-6 所述。

**表 14-6. MVC IApplicationBuilder 扩展方法**

| 名称 | 描述 |
| --- | --- |
| `UseMvcWithDefaultRoute` | 此方法使用默认路由设置 MVC 中间件组件。 |
| `UseMvc` | 此方法使用通过 lambda 表达式指定的自定义路由配置来设置 MVC 中间件组件。 |



## 路由

路由是将请求 URL 映射到由应用程序定义的控制器和操作的过程；我在第 15 章和第 16 章中详细描述了路由。`UseMvcWithDefaultRoute` 方法对于开始使用 MVC 开发很有用，但大多数应用程序会调用 `UseMvc` 方法，即使结果只是显式定义与 `UseMvcWithDefaultRoute` 方法会创建的相同的路由配置，如清单 14-27 所示。这使得应用程序使用的路由配置对其他开发者显而易见，并且便于以后添加新路由（几乎所有应用程序在某个时候都需要这样做）。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using ConfiguringApps.Infrastructure;
namespace ConfiguringApps {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseMiddleware();
app.UseMiddleware();
app.UseMiddleware();
app.UseMiddleware();
app.UseMvc(routes => {
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}/{id?}");
});
}
}
}
清单 14-27.
在 ConfiguringApps 文件夹的 Startup.cs 文件中设置 MVC 中间件
```

由于 MVC 设置了内容生成中间件组件，`UseMvc` 方法在所有其他中间件组件注册之后被调用。为了准备 MVC 依赖的服务，必须在 `ConfigureServices` 方法中调用 `AddMvc` 方法。

## 使用托管环境

`IHostingEnvironment` 接口提供了一些关于应用程序运行所在托管环境的基本但重要的信息，这些信息通过表 14-7 中描述的属性提供。

**表 14-7.** `IHostingEnvironment` 属性

| 名称 | 描述 |
| --- | --- |
| `ApplicationName` | 此属性返回应用程序的名称，由托管平台设置。 |
| `EnvironmentName` | 此属性返回一个描述当前环境的 `string`，如下表所述。 |
| `ContentRootPath` | 此属性返回包含应用程序内容文件和配置文件的路径。 |
| `WebRootPath` | 此属性返回一个字符串，指定包含应用程序静态内容的目录。这通常是 `wwwroot` 文件夹。 |
| `ContentRootFileProvider` | 此属性返回一个实现 `IFileProvider` 接口的对象，可用于从 `ContentRootPath` 属性指定的文件夹中读取文件。 |
| `WebRootFileProvider` | 此属性返回一个实现 `IFileProvider` 接口的对象，可用于从 `WebRootPath` 属性指定的文件夹中读取文件。 |

`ContentRootPath` 和 `WebRootPath` 属性很有趣，但在大多数应用程序中并不需要，因为有一个内置的中间件组件可用于提供静态内容，如本章后面的“启用静态内容”部分所述。

重要的属性是 `EnvironmentName`，它允许根据应用程序运行的环境来修改应用程序的配置。有三种常规环境（开发、暂存和生产），每种环境代表一种常用的环境。

当前托管环境通过一个名为 `ASPNETCORE_ENVIRONMENT` 的环境变量设置。要设置环境变量，请从 Visual Studio 项目菜单中选择 ConfiguringApps 属性，然后切换到调试选项卡。双击环境变量的值字段（默认设置为 Development），并将其更改为 Staging，如图 14-13 所示。保存更改以使新的环境名称生效。

**提示**

环境名称不区分大小写，因此 Staging 和 staging 被视为相同的环境。虽然 development、staging 和 production 是常规环境，但你可以使用任何你喜欢的名称。例如，如果项目中有多个开发者，并且每个开发者需要不同的配置设置，这可能会很有用。有关如何处理环境配置之间复杂差异的详细信息，请参阅本章后面的“处理复杂配置”部分。

![A338050_7_En_14_Fig13_HTML.jpg](img/A338050_7_En_14_Fig13_HTML.jpg)

**图 14-13.** 设置托管环境的名称

在 `Configure` 方法中，你可以通过读取 `IHostingEnvironment.EnvironmentName` 属性或使用操作 `IHostingEnvironment` 对象的扩展方法之一来确定正在使用哪个托管环境，如表 14-8 所述。

**表 14-8.** `IHostingEnvironment` 扩展方法

| 名称 | 描述 |
| --- | --- |
| `IsDevelopment()` | 如果托管环境名称为 `Development`，则此方法返回 `true`。 |
| `IsStaging()` | 如果托管环境名称为 `Staging`，则此方法返回 `true`。 |
| `IsProduction()` | 如果托管环境名称为 `Production`，则此方法返回 `true`。 |
| `IsEnvironment(env)` | 如果托管环境名称与 `env` 参数匹配，则此方法返回 `true`。 |

扩展方法用于更改管道中的中间件组件集，以使应用程序的行为适应不同的托管环境。在清单 14-28 中，我使用其中一个扩展方法来确保本章前面创建的自定义中间件组件仅在 `Development` 托管环境中存在于管道中。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using ConfiguringApps.Infrastructure;
namespace ConfiguringApps {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
if (env.IsDevelopment()) {
app.UseMiddleware();
app.UseMiddleware();
app.UseMiddleware();
app.UseMiddleware();
}
app.UseMvc(routes => {
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}/{id?}");
});
}
}
}
清单 14-28.
在 ConfiguringApps 文件夹的 Startup.cs 文件中使用托管环境
```

根据当前配置（已将托管环境设置为 `Staging`），这三个自定义中间件组件不会添加到管道中。如果你运行应用程序并请求 `/middleware` URL，你将收到一个 `404 – Not Found` 错误，因为唯一可用的中间件组件是由 `UseMvc` 方法设置的，而该方法没有可用于处理此 URL 的控制器。

**注意**

一旦你测试了更改托管环境的效果，请务必将其更改回 `Development`；否则，本章其余部分的示例将无法正常工作。

## 添加剩余的中间件组件



有一组常用的中间件组件，在大多数 MVC 项目中都很有用，我在本书的示例中也使用了它们。在接下来的小节中，我将把这些组件添加到请求管道中，并解释它们的工作原理。

### 启用异常处理

即使是最精心编写的应用程序也会遇到异常，因此妥善处理异常非常重要。在清单 14-29 中，我向 `Startup` 类的请求管道添加了处理异常的中间件组件。我还移除了自定义中间件组件，以便专注于 MVC。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using ConfiguringApps.Infrastructure;
namespace ConfiguringApps {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
if (env.IsDevelopment()) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
} else {
app.UseExceptionHandler("/Home/Error");
}
app.UseMvc(routes => {
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}/{id?}");
});
}
}
}
清单 14-29.
在 ConfiguringApps 文件夹的 Startup.cs 文件中添加异常处理中间件
```

`UseStatusCodePages` 方法为不包含内容的响应（例如 `404 - Not Found` 响应）添加描述性消息，这很有用，因为并非所有浏览器都会向用户显示自己的消息。

`UseDeveloperExceptionPage` 方法设置了一个错误处理中间件组件，该组件在响应中显示异常的详细信息，包括异常跟踪。这些信息不应显示给用户，因此仅在开发托管环境中调用 `UseDeveloperExceptionPage`，该环境通过 `IHostingEnvironmment` 对象检测。

对于预发布或生产环境，则改用 `UseExceptionHandler` 方法。此方法设置了一个错误处理程序，可以显示自定义错误消息，而不会暴露应用程序的内部工作原理。`UseExceptionHandler` 方法的参数是客户端应重定向到的 URL，以便接收错误消息。这可以是应用程序提供的任何 URL，但惯例是使用 `/Home/Error`。

在清单 14-30 中，我为 `Home` 控制器的 `Index` 操作添加了按需生成异常的能力，并添加了一个 `Error` 操作，以便处理由 `UseExceptionHandler` 组件生成的请求。

```
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
using ConfiguringApps.Infrastructure;
namespace ConfiguringApps.Controllers {
public class HomeController : Controller {
private UptimeService uptime;
public HomeController(UptimeService up) => uptime = up;
public ViewResult Index(bool throwException = false) {
if (throwException) {
throw new System.NullReferenceException();
}
return View(new Dictionary {
["Message"] = "This is the Index action",
["Uptime"] = $"{uptime.Uptime}ms"
});
}
public ViewResult Error() => View(nameof(Index),
new Dictionary {
["Message"] = "This is the Error action"});
}
}
清单 14-30.
在 Controllers 文件夹的 HomeController.cs 文件中生成并处理异常
```

对 `Index` 操作的更改依赖于模型绑定功能（我将在第 26 章中描述），以从请求中获取 `throwException` 值。如果 `throwException` 为 `true`，该操作会抛出 `NullReferenceException`；如果为 `false`，则正常执行。

`Error` 操作使用 `Index` 视图显示一条简单消息。您可以通过运行应用程序并请求 `/Home/Index?throwException=true` URL 来查看不同异常处理中间件组件的效果。查询字符串为 `Index` 操作参数提供值，您看到的响应将取决于托管环境名称。图 14-14 显示了 `UseDeveloperExceptionPage`（针对 `Development` 托管环境）和 `UseExceptionHandler` 中间件（针对所有其他托管环境）产生的输出。

![A338050_7_En_14_Fig14_HTML.jpg](img/A338050_7_En_14_Fig14_HTML.jpg)

图 14-14. 在开发环境和预发布/生产环境中处理异常

开发者异常页面提供异常的详细信息，以及探索其堆栈跟踪和导致异常的请求的选项。相比之下，用户异常页面应仅用于指示出现了问题。

### 启用 Browser Link

我在第 6 章中描述了 Browser Link 功能，并演示了如何在开发过程中使用它来管理浏览器。Browser Link 的服务器端部分实现为一个中间件组件，必须作为应用程序配置的一部分添加到 `Startup` 类中，否则 Visual Studio 集成将无法工作。Browser Link 仅在开发期间有用，不应在预发布或生产环境中使用，因为它会编辑其他中间件组件生成的响应，插入 JavaScript 代码以打开返回服务器端的 HTTP 连接，从而接收重新加载通知。在清单 14-31 中，您可以看到注册该中间件组件的 `UseBrowserLink` 方法仅针对 `Development` 托管环境调用。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using ConfiguringApps.Infrastructure;
namespace ConfiguringApps {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
if (env.IsDevelopment()) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseBrowserLink();
} else {
app.UseExceptionHandler("/Home/Error");
}
app.UseMvc(routes => {
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}/{id?}");
});
}
}
}
清单 14-31.
在 ConfiguringApps 文件夹的 Startup.cs 文件中启用 Browser Link
```

### 启用静态内容

对大多数项目有用的最后一个中间件组件提供对 `wwwroot` 文件夹中文件的访问，以便应用程序可以包含图像、JavaScript 文件和 CSS 样式表。`UseStaticFiles` 方法添加了一个组件，该组件会短路静态文件的请求管道，如清单 14-32 所示。


```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using ConfiguringApps.Infrastructure;
namespace ConfiguringApps {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
if (env.IsDevelopment()) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseBrowserLink();
} else {
app.UseExceptionHandler("/Home/Error");
}
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}/{id?}");
});
}
}
}
```

清单 14-32. 在 `ConfiguringApps` 文件夹的 `Startup.cs` 文件中启用静态内容

无论托管环境如何，通常都需要静态内容，这就是我为所有环境调用 `UseStaticFiles` 部分的原因。这一添加意味着 `Index` 视图中的 `link` 元素将正常工作，并允许浏览器加载 Bootstrap CSS 样式表。您可以通过启动应用程序来查看效果，如图 14-15 所示。

![A338050_7_En_14_Fig15_HTML.jpg](img/A338050_7_En_14_Fig15_HTML.jpg)

图 14-15. 启用静态内容

## 配置应用程序

某些配置数据经常变化，例如当应用程序从开发环境迁移到生产环境时，数据库服务器所需的详细信息也会不同。ASP.NET Core 允许从一系列更易于更改的源（例如环境变量、命令行参数以及用 JavaScript 对象表示法（JSON）格式编写的文件）提供配置数据，而不是将这些信息硬编码在 `Startup` 类中。

配置数据通常会自动处理，但由于我已替换了 `Program` 类中的默认设置，因此需要显式添加代码来获取数据，并使其在应用程序的其余部分可用，如清单 14-33 所示。

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Logging;
using System.Reflection;
namespace ConfiguringApps {
public class Program {
public static void Main(string[] args) {
BuildWebHost(args).Run();
}
public static IWebHost BuildWebHost(string[] args) {
return new WebHostBuilder()
.UseKestrel()
.UseContentRoot(Directory.GetCurrentDirectory())
.ConfigureAppConfiguration((hostingContext, config) => {
config.AddJsonFile("appsettings.json",
optional: true, reloadOnChange: true);
config.AddEnvironmentVariables();
if (args != null) {
config.AddCommandLine(args);
}
})
.UseIISIntegration()
.UseStartup()
.Build();
}
}
}
```

清单 14-33. 在 `ConfiguringApps` 文件夹的 `Program.cs` 文件中加载配置数据

`ConfigureAppConfiguration` 方法用于处理配置数据，其参数是一个 `WebHostBuilderContext` 对象和一个实现 `IConfigurationBuilder` 接口的对象。`WebBostBuilderContext` 类定义了表 14-9 中描述的属性。

**表 14-9.** `WebBostBuilderContext` 类定义的属性

| 名称 | 描述 |
| --- | --- |
| `HostingEnvironment` | 此属性返回一个实现 `IHostingEnvironment` 接口的对象，并提供有关应用程序运行所在的托管环境的信息。有关详细信息，请参阅本章前面的“使用托管环境”部分。 |
| `Configuration` | 此属性返回一个实现 `IConfiguration` 接口的对象，该接口提供对应用程序中配置数据的只读访问。 |

`IConfigurationBuilder` 接口用于为应用程序的其余部分准备配置数据，这通常通过扩展方法完成。表 14-10 描述了清单 14-33 中用于添加配置数据的三种方法。

**表 14-10.** 用于添加配置数据的 `IConfigurationBuilder` 扩展方法

| 名称 | 描述 |
| --- | --- |
| `AddJsonFile` | 此方法用于从 JSON 文件（例如 `appsettings.json`）加载配置数据。 |
| `AddEnvironmentVariables` | 此方法用于从环境变量加载配置数据。 |
| `AddCommandLine` | 此方法用于从启动应用程序时使用的命令行参数加载配置数据。 |

在清单 14-33 中用于加载配置数据的三种方法中，`AddJsonFile` 方法是最有趣的。该方法的参数指定了文件名、文件是否为可选文件，以及如果文件发生更改是否应重新加载配置数据：

```csharp
...
config.AddJsonFile("appsettings.json", optional: true, reloadOnChange: true);
...
```

参数中使用的值指定了一个名为 `appsettings.json` 的文件，这是 JSON 配置文件的常规名称。此文件是可选的，这意味着如果文件不存在，不会抛出异常，并且会监视文件更改，以便自动刷新配置数据。

### 重新加载配置数据

ASP.NET Core 配置系统支持在配置文件更改时重新加载数据。一些内置的中间件组件（例如日志记录系统）支持此功能，这意味着可以在不重启应用程序的情况下在运行时更改日志记录级别。您也可以在自定义中间件组件中加入类似的功能。

但仅仅因为某个功能使某事成为可能，并不意味着它是明智的。在生产系统上更改配置文件是导致停机的根源。您很容易输错想要进行的更改，从而创建出故障配置。即使您成功进行了更改，也可能产生不可预见的后果，例如日志数据填满磁盘或严重降低性能。

我的建议是避免实时编辑，并确保所有更改在部署到生产环境之前都经过您的标准测试流程。为了诊断问题而在实时系统中进行修改可能很诱人，但这很少有好结果。如果您发现自己正在编辑生产配置文件，那么您应该问问自己，是否即将把小问题变成大问题。

### 创建 JSON 配置文件

`appsettings.json` 文件最常见的用途是存储数据库连接字符串和日志记录设置，但您可以存储应用程序所需的任何数据。

要了解配置系统的工作原理，请向项目的根文件夹添加一个名为 `appsettings.json` 的新 JSON 文件，其内容如清单 14-34 所示。

```json
{
"ShortCircuitMiddleware": {
"EnableBrowserShortCircuit": true
}
}
```

清单 14-34. `ConfiguringApps` 文件夹中 `appsettings.json` 文件的内容

JSON 格式允许为配置设置定义结构。清单中的 JSON 内容定义了一个名为 `ShortCircuitMiddleware` 的配置类别，其中包含一个名为 `EnableBrowserShortCircuit` 的配置属性，该属性设置为 `true`。

**JSON：引号和逗号**


如果你刚开始接触 JSON，那么值得花些时间阅读 [`www.json.org`](http://www.json.org) 上的规范。该格式易于使用，并且在大多数平台上都有良好的 JSON 数据生成和解析支持，包括在 MVC 应用程序中（参见第 20 章和第 21 章的示例）以及使用简单 JavaScript API 的客户端。实际上，大多数 MVC 开发者根本不会直接处理 JSON，只有在配置文件中才需要手动编写 JSON。

有两个新手常犯的 JSON 错误，虽然你仍应花时间阅读规范，但了解最常见的问题能让你在 Visual Studio 或 ASP.NET Core 无法解析 JSON 文件时有个入手点。以下是对 `appsettings.json` 文件的补充，展示了这两个最常见的问题：

```
{
"ShortCircuitMiddleware": {
"EnableBrowserShortCircuit": true
}
mysetting : [ fast, slow ]
}
```

首先，JSON 中几乎所有内容都需要加引号。很容易忘记你正在编写 C# 代码，并期望属性名和值不加引号也能被接受。在 JSON 中，除了布尔值和数字之外，任何内容都必须加引号，如下所示：

```
{
"ShortCircuitMiddleware": {
"EnableBrowserShortCircuit": true
}
"mysetting" : [ "fast", "slow"]
}
```

其次，当你向对象的 JSON 描述中添加新属性时，必须记得在前一个花括号后添加逗号，如下所示：

```
{
"ShortCircuitMiddleware": {
"EnableBrowserShortCircuit": true
},
"mysetting" : [ "fast", "slow"]
}
```

即使高亮显示，也很难看出区别——这就是为什么这是一个如此常见的错误——但我在关闭 `ShortCircuitMiddleware` 部分的 `}` 字符后添加了一个逗号。不过要小心，因为后面没有内容的尾随逗号也是非法的。如果你的 JSON 更改导致问题，请首先检查这两个错误。

### 使用配置数据

`Startup` 类可以通过定义一个带有 `IConfiguration` 参数的构造函数来访问配置数据。当在 `Program` 类中调用 `UseStartup` 方法时，由 `ConfigureAppConfiguration` 准备的配置数据将用于创建 `Startup` 对象。清单 14-35 展示了向 `Startup` 类添加构造函数，并演示了如何访问配置数据。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using ConfiguringApps.Infrastructure;
using Microsoft.Extensions.Configuration;
namespace ConfiguringApps {
public class Startup {
public Startup(IConfiguration configuration) {
Configuration = configuration;
}
public IConfiguration Configuration { get; }
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
if ((Configuration.GetSection("ShortCircuitMiddleware")?
.GetValue("EnableBrowserShortCircuit")).Value) {
app.UseMiddleware();
app.UseMiddleware();
}
if (env.IsDevelopment()) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseBrowserLink();
} else {
app.UseExceptionHandler("/Home/Error");
}
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}/{id?}");
});
}
}
}
清单 14-35.
在 ConfiguringApps 文件夹的 Startup.cs 文件中接收和使用配置数据
```

`IConfiguration` 对象由构造函数接收并赋值给名为 `Configuration` 的属性，然后可以使用该属性访问从环境变量、命令行和 `appsettings.json` 文件加载的配置数据。

要获取一个值，你需要遍历数据结构到所需的配置节，该节由另一个实现 `IConfiguration` 接口的对象表示，该接口提供了 `IConfigurationRoot` 可用成员的子集，如表 14-11 所示。

**表 14-11. `IConfiguration` 接口定义的成员**

| 名称 | 描述 |
| --- | --- |
| `[key]` | 索引器用于获取特定键的 `string` 值。 |
| `GetSection(name)` | 此方法返回一个 `IConfiguration` 对象，该对象表示配置数据的一个节。 |
| `GetChildren()` | 此方法返回一个 `IConfiguration` 对象的枚举，这些对象表示当前配置对象的子节。 |

还有一些扩展方法可用于操作 `IConfiguration` 对象以获取值并将其从字符串转换为其他类型，如表 14-12 所述。

**表 14-12. `IConfiguration` 接口的扩展方法**

| 名称 | 描述 |
| --- | --- |
| `GetValue<T>(keyName)` | 此方法获取与指定键关联的值，并尝试将其转换为类型 `T`。 |
| `GetValue<T>(keyName, defaultValue)` | 此方法获取与指定键关联的值，并尝试将其转换为类型 `T`。如果配置数据中没有该键的值，则将使用默认值。 |

重要的是不要假设配置值一定会被指定。在清单中，我使用了 null 条件运算符来确保在尝试获取 `EnableBrowserShortCircuit` 值之前已经收到了 `ShortCircuitMiddleware` 节。结果是，只有当 `ShortCircuitMiddleware`/`EnableBrowserShortCircuit` 值已被定义并设置为 `true` 时，自定义中间件才会被添加到请求管道中。

## 配置日志记录

ASP.NET Core 包含对捕获和处理日志数据的支持，许多内置中间件组件都已编写为生成日志消息。在大多数项目中，日志记录是自动设置的，但由于我在 `Program` 类中使用单独的配置语句，我需要添加清单 14-36 中所示的语句来设置日志记录功能。

```
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Logging;
using System.Reflection;
namespace ConfiguringApps {
public class Program {
public static void Main(string[] args) {
BuildWebHost(args).Run();
}
public static IWebHost BuildWebHost(string[] args) {
return new WebHostBuilder()
.UseKestrel()
.UseContentRoot(Directory.GetCurrentDirectory())
.ConfigureAppConfiguration((hostingContext, config) => {
config.AddJsonFile("appsettings.json",
optional: true, reloadOnChange: true);
config.AddEnvironmentVariables();
if (args != null) {
config.AddCommandLine(args);
}
})
.ConfigureLogging((hostingContext, logging) => {
logging.AddConfiguration(
hostingContext.Configuration.GetSection("Logging"));
logging.AddConsole();
logging.AddDebug();
})
.UseIISIntegration()
.UseStartup()
.Build();
}
}
}
清单 14-36.
在 ConfiguringApps 文件夹的 Program.cs 文件中配置日志记录
```



### 配置日志系统

`ConfigureLogging`方法使用一个接收`WebHostBuilderContext`对象（本章前面已描述）和一个实现`ILoggingBuilder`接口的对象的 lambda 函数来设置日志系统。一组扩展方法在`ILoggingBuilder`接口上操作以配置日志系统，如表 14-13 所述。

**表 14-13. `ILoggingBuilder`接口的扩展方法**

| 名称 | 描述 |
| --- | --- |
| `AddConfiguration` | 此方法用于使用从`appsettings.json`文件、命令行或环境变量加载的配置数据来配置日志系统。 |
| `AddConsole` | 此方法将日志消息发送到控制台，在使用`dotnet run`命令启动应用程序时非常有用。 |
| `AddDebug` | 此方法在 Visual Studio 调试器运行时将日志消息发送到调试输出窗口。 |
| `AddEventLog` | 此方法将日志消息发送到 Windows 事件日志，如果你部署到 Windows Server 并希望 ASP.NET Core MVC 应用程序的日志消息与其他类型应用程序的日志消息合并，这将非常有用。 |

### 理解日志配置数据

`AddConfiguration`方法用于使用通常在`appsettings.json`文件中定义的配置数据来配置日志系统。清单 14-37 向`appsettings.json`文件添加了一个名为`Logging`的配置节，该节对应于清单 14-36 中`AddConfiguration`方法使用的名称。

```json
{
  "ShortCircuitMiddleware": {
    "EnableBrowserShortCircuit": true
  },
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "System": "Information",
      "Microsoft": "Information"
    }
  }
}
```
*清单 14-37. 在 ConfiguringApps 文件夹的 appsettings.json 文件中添加配置节*

日志配置指定了应从不同日志数据源显示的消息级别。日志系统支持六个级别的调试信息，按重要性顺序如表 14-14 所述。

**表 14-14. ASP.NET 调试级别**

| 级别 | 描述 |
| --- | --- |
| `Trace` | 此级别用于开发期间有用但生产环境不需要的消息。 |
| `Debug` | 此级别用于开发人员调试问题所需的详细消息。 |
| `Information` | 此级别用于描述应用程序常规操作的消息。 |
| `Warning` | 此级别用于描述意外但不会中断应用程序的事件消息。 |
| `Error` | 此级别用于描述中断应用程序的错误消息。 |
| `Critical` | 此级别用于描述灾难性故障的消息。 |
| `None` | 此级别用于禁用日志消息。 |

清单 14-37 中的`Default`条目将显示日志消息的阈值设置为`Debug`，这意味着只有`Debug`级别或更高级别的消息才会被显示。其余条目覆盖了来自特定命名空间的日志消息的默认设置，因此源自`System`或`Microsoft`命名空间的日志消息仅当它们为`Information`级别或更高级别时才会显示。

要查看启用日志记录的效果，请通过选择“调试”>“开始调试”使用 Visual Studio 调试器启动应用程序。查看输出窗口，你将看到显示每个 HTTP 请求如何处理的日志消息，如下所示：

```
info: Microsoft.AspNetCore.Hosting.Internal.WebHost[1]
Request starting HTTP/1.1 GET http://localhost:65417/
info: Microsoft.AspNetCore.Mvc.Internal.ControllerActionInvoker[1]
Executing action method ConfiguringApps.Controllers.HomeController.Index
(ConfiguringApps) with arguments (False) - ModelState is Valid
info: Microsoft.AspNetCore.Mvc.ViewFeatures.Internal.ViewResultExecutor[1]
Executing ViewResult, running view at path /Views/Home/Index.cshtml.
info: Microsoft.AspNetCore.Mvc.Internal.ControllerActionInvoker[2]
Executed action ConfiguringApps.Controllers.HomeController.Index
(ConfiguringApps) in 1597.3535ms
info: Microsoft.AspNetCore.Hosting.Internal.WebHost[2]
Request finished in 1695.6314ms 200 text/html; charset=utf-8
```

### 创建自定义日志消息

上一节中的日志消息由处理 HTTP 请求并生成响应的 ASP.NET Core 和 MVC 组件生成。这类消息可以提供有用的信息，但你也可以生成特定于应用程序的自定义日志消息，如清单 14-38 所示。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
using ConfiguringApps.Infrastructure;
using Microsoft.Extensions.Logging;

namespace ConfiguringApps.Controllers {
    public class HomeController : Controller {
        private UptimeService uptime;
        private ILogger logger;

        public HomeController(UptimeService up, ILogger<HomeController> log) {
            uptime = up;
            logger = log;
        }

        public ViewResult Index(bool throwException = false) {
            logger.LogDebug($"Handled {Request.Path} at uptime {uptime.Uptime}");
            if (throwException) {
                throw new System.NullReferenceException();
            }
            return View(new Dictionary<string, string> {
                ["Message"] = "This is the Index action",
                ["Uptime"] = $"{uptime.Uptime}ms"
            });
        }

        public ViewResult Error() => View(nameof(Index),
            new Dictionary<string, string> {
                ["Message"] = "This is the Error action"});
    }
}
```
*清单 14-38. Controllers 文件夹中 HomeController.cs 文件中的自定义日志记录*

`ILogger`接口定义了创建日志条目所需的功能，而`HomeController`类有一个构造函数参数，其类型为`ILogger<HomeController>`。类型参数允许日志系统在日志消息中使用类名，构造函数参数的值通过依赖注入功能自动提供，我将在第 18 章中详细描述。

一旦你有了`ILogger`，就可以使用`Microsoft.Extensions.Logging`命名空间中定义的扩展方法创建日志消息。表 14-14 中描述的每个日志级别都有对应的方法。`HomeController`类使用`LogDebug`方法在`Debug`级别创建消息。要查看效果，请使用 Visual Studio 调试器运行应用程序，并在输出窗口中检查日志消息，如下所示：

```
dbug: ConfiguringApps.Controllers.HomeController[0]
Handled / at uptime 12
```

应用程序启动时会显示大量消息，这使得很难挑出单个消息。如果你单击输出窗口顶部的“全部清除”按钮，然后重新加载浏览器，则更容易看到单个消息——这将确保只显示与单个请求相关的日志消息。

## 配置依赖注入

ASP.NET Core 应用程序的默认配置包括准备服务提供程序，该提供程序由依赖注入功能使用，我将在第 18 章中详细描述。清单 14-39 显示了向`Program`类添加配置语句。


```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Logging;
using System.Reflection;
namespace ConfiguringApps {
public class Program {
public static void Main(string[] args) {
BuildWebHost(args).Run();
}
public static IWebHost BuildWebHost(string[] args) {
return new WebHostBuilder()
.UseKestrel()
.UseContentRoot(Directory.GetCurrentDirectory())
.ConfigureAppConfiguration((hostingContext, config) => {
config.AddJsonFile("appsettings.json",
optional: true, reloadOnChange: true);
config.AddEnvironmentVariables();
if (args != null) {
config.AddCommandLine(args);
}
})
.ConfigureLogging((hostingContext, logging) => {
logging.AddConfiguration(
hostingContext.Configuration.GetSection("Logging"));
logging.AddConsole();
logging.AddDebug();
})
.UseIISIntegration()
.UseDefaultServiceProvider((context, options) => {
options.ValidateScopes =
context.HostingEnvironment.IsDevelopment();
})
.UseStartup()
.Build();
}
}
}
```
清单 14-39. 在 ConfiguringApps 文件夹的 Program.cs 文件中配置服务

`UseDefaultServiceProvider` 方法使用内置的 ASP.NET Core 服务提供程序。虽然也有其他可用的服务提供程序，但内置功能对于大多数项目来说已经足够，我建议只有在遇到特定问题需要解决，并且对依赖注入有充分理解时，才使用第三方组件，这一点我将在第 18 章中描述。

`UseDefaultServiceProvider` 接受一个 lambda 函数，该函数接收一个 `WebHostBuilderContext` 对象和一个 `ServiceProviderOptions` 对象，后者用于配置内置服务提供程序。唯一的配置属性名为 `ValidateScopes`，在使用 Entity Framework Core 时需要禁用此功能，如第 8 章所述。

## 配置 MVC 服务

当你在 `Startup` 类的 `ConfigureServices` 方法中调用 `AddMvc` 时，它会设置 MVC 应用程序所需的所有服务。这样做的好处是方便，因为它一步就能注册所有 MVC 服务，但这也意味着需要额外的工作来重新配置服务以改变默认行为。

`AddMvc` 方法返回一个实现 `IMvcBuilder` 接口的对象，MVC 提供了一组可用于高级配置的扩展方法，其中最有用的方法在表 14-15 中描述。这些配置选项中的许多都与我在后续章节中详细描述的功能相关。

**表 14-15. 有用的 IMvcBuilder 扩展方法**

| 名称 | 描述 |
| --- | --- |
| `AddMvcOptions` | 此方法配置 MVC 使用的服务，如表后所述。 |
| `AddFormatterMappings` | 此方法用于配置一项功能，允许客户端指定他们接收的数据格式，如第 20 章所述。 |
| `AddJsonOptions` | 此方法用于配置 JSON 数据的创建方式，如第 20 章所述。 |
| `AddRazorOptions` | 此方法用于配置 Razor 视图引擎，如第 21 章所述。 |
| `AddViewOptions` | 此方法用于配置 MVC 如何处理视图，包括使用哪些视图引擎。详情请参见第 21 章。 |

`AddMvcOptions` 方法配置最重要的 MVC 服务。它接受一个函数，该函数接收一个 `MvcOptions` 对象，该对象提供一组配置属性，其中最有用的属性在表 14-16 中描述。

**表 14-16. 选定的 MvcOptions 属性**

| 名称 | 描述 |
| --- | --- |
| `Conventions` | 此属性返回用于自定义 MVC 创建控制器和操作方法的模型约定列表，如第 31 章所述。 |
| `Filters` | 此属性返回全局筛选器列表，如第 19 章所述。 |
| `FormatterMappings` | 此属性返回用于允许客户端指定其接收数据格式的映射，如第 20 章所述。 |
| `InputFormatters` | 此属性返回用于解析请求数据的对象列表，如第 20 章所述。 |
| `ModelValidatorProviders` | 此属性返回用于验证数据的对象列表，如第 27 章所述。 |
| `OutputFormatters` | 此属性返回用于格式化 API 控制器发送数据的类列表，如第 20 章所述。 |
| `RespectBrowserAcceptHeader` | 此属性指定在决定响应使用何种数据格式时是否考虑 `Accept` 标头，如第 20 章所述。 |

这些配置选项用于微调 MVC 的运行方式，你可以在表中指定的章节中找到它们所涉及功能的详细描述。不过，作为快速演示，清单 14-40 展示了如何使用 `AddMvcOptions` 方法来更改配置选项。

```csharp
...
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton();
services.AddMvc().AddMvcOptions(options => {
options.RespectBrowserAcceptHeader = true;
});
}
...
```
清单 14-40. 在 ConfiguringApps 文件夹的 Startup.cs 文件中更改配置选项

传递给 `AddMvcOptions` 方法的 lambda 表达式接收一个 `MvcOptions` 对象，我使用该对象将 `RespectBrowserAcceptHeader` 属性设置为 `true`。此更改允许客户端对内容协商过程选择的数据格式产生更大影响，如第 20 章所述。

## 处理复杂配置

如果你需要支持大量托管环境，或者托管环境之间存在许多差异，那么在 `Startup` 类中使用 `if` 语句进行配置分支可能会导致配置难以阅读，并且在不引起意外更改的情况下难以编辑。在接下来的章节中，我将描述 `Startup` 类可用于复杂配置的不同方式。

### 创建不同的外部配置文件

`Program` 类为应用程序执行的默认配置会查找特定于运行应用程序的托管环境的 JSON 配置文件，因此可以使用名为 `appsettings.production.json` 的文件来存储特定于生产平台的设置。清单 14-41 将加载 JSON 文件的语句恢复到 `Program` 类中，我在本章开头删除了该语句。

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Logging;
using System.Reflection;
namespace ConfiguringApps {
public class Program {
public static void Main(string[] args) {
BuildWebHost(args).Run();
}
public static IWebHost BuildWebHost(string[] args) {
return new WebHostBuilder()
.UseKestrel()
.UseContentRoot(Directory.GetCurrentDirectory())
.ConfigureAppConfiguration((hostingContext, config) => {
var env = hostingContext.HostingEnvironment;
config.AddJsonFile("appsettings.json",
optional: true, reloadOnChange: true)
.AddJsonFile($"appsettings.{env.EnvironmentName}.json",
optional: true, reloadOnChange: true);
config.AddEnvironmentVariables();
if (args != null) {
config.AddCommandLine(args);
}
})
.ConfigureLogging((hostingContext, logging) => {
logging.AddConfiguration(
hostingContext.Configuration.GetSection("Logging"));
logging.AddConsole();
logging.AddDebug();
})
.UseIISIntegration()
.UseDefaultServiceProvider((context, options) => {
options.ValidateScopes =
context.HostingEnvironment.IsDevelopment();
})
.UseStartup()
.Build();
}
}
}
```
清单 14-41. 在 ConfiguringApps 文件夹的 Program.cs 文件中加载环境文件

当从特定于平台的文件加载配置数据时，其中包含的配置设置会覆盖任何同名的现有数据。例如，我使用 ASP.NET 配置文件项模板创建了一个名为 `appsettings.development.json` 的文件，其配置数据如清单 14-42 所示。该文件中的配置数据将 `EnableBrowserShortCircuit` 值设置为 `false`。

> **提示**  
> 创建 `appsettings.development.json` 文件后，它可能看起来消失了。如果在解决方案资源管理器窗口中展开 `appsettings.json` 条目左侧的箭头，你会看到 Visual Studio 将名称相似的项目分组在一起。

```json
{
"ShortCircuitMiddleware": {
"EnableBrowserShortCircuit": false
}
}
```
清单 14-42. ConfiguringApps 文件夹中 appsettings.development.json 文件的内容

应用程序启动时会加载 `appsettings.json` 文件，随后如果应用程序在开发环境中运行，则会加载 `appsettings.development.json` 文件。结果是，当应用程序在 `development` 环境中运行时，`EnableBrowserShortCircuit` 值为 `false`，而在 `staging` 和 `production` 环境中则为 `true`。

### 创建不同的配置方法

选择不同的配置文件可能很有用，但并不能为复杂配置提供完整的解决方案，因为数据文件不包含 C# 语句。如果你想改变用于创建服务或注册中间件组件的配置语句，那么可以使用不同的方法，其中方法名称包含托管环境，如清单 14-43 所示。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using ConfiguringApps.Infrastructure;
using Microsoft.Extensions.Configuration;
namespace ConfiguringApps {
public class Startup {
public Startup(IConfiguration configuration) {
Configuration = configuration;
}
public IConfiguration Configuration { get; }
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton();
services.AddMvc().AddMvcOptions(options => {
options.RespectBrowserAcceptHeader = true;
});
}
public void ConfigureDevelopmentServices(IServiceCollection services) {
services.AddSingleton();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseExceptionHandler("/Home/Error");
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}/{id?}");
});
}
public void ConfigureDevelopment(IApplicationBuilder app,
IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseBrowserLink();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```
清单 14-43. 在 Startup.cs 文件中使用不同的方法名称

当 ASP.NET Core 在 `Startup` 类中查找 `ConfigureServices` 和 `Configure` 方法时，它首先检查是否存在包含托管环境名称的方法。在清单中，我添加了一个 `ConfigureDevelopmentServices` 方法，该方法将在 `Development` 环境中替代 `ConfigureServices` 方法使用；以及一个 `ConfigureDevelopment` 方法，该方法将替代 `Configure` 方法使用。你可以为需要支持的每个环境定义单独的方法，如果没有特定于环境的方法可用，则依赖默认方法被调用。在此示例中，这意味着 `ConfigureServices` 和 `Configure` 方法将用于 staging 和 production 环境。

> **警告**  
> 如果定义了特定于环境的方法，则不会调用默认方法。例如，在清单 14-43 中，ASP.NET Core 不会在 `Development` 环境中调用 `Configure` 方法，因为存在 `ConfigureDevelopment` 方法。这意味着每个方法负责其环境所需的完整配置。

### 创建不同的配置类

使用不同的方法意味着你不必使用 `if` 语句来检查托管环境名称，但这可能导致类变得庞大，这本身就是一个问题。对于特别复杂的配置，最终的演进是为每个托管环境创建一个不同的配置类。当 ASP.NET 查找 `Startup` 类时，它首先检查是否存在名称包含当前托管环境的类。为此，我向项目添加了一个名为 `StartupDevelopment.cs` 的类文件，并用它来定义清单 14-44 中所示的类。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.DependencyInjection;
using ConfiguringApps.Infrastructure;
namespace ConfiguringApps {
public class StartupDevelopment {
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseBrowserLink();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```
清单 14-44. ConfiguringApps 文件夹中 StartupDevelopment.cs 文件的内容


该类包含特定于开发托管环境的 `ConfigureServices` 和 `Configure` 方法。为了让 ASP.NET 能够找到特定于环境的 `Startup` 类，需要对 `Program` 类进行修改，如清单 14-45 所示。

```
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Logging;
using System.Reflection;
namespace ConfiguringApps {
public class Program {
public static void Main(string[] args) {
BuildWebHost(args).Run();
}
public static IWebHost BuildWebHost(string[] args) {
return new WebHostBuilder()
.UseKestrel()
.UseContentRoot(Directory.GetCurrentDirectory())
.ConfigureAppConfiguration((hostingContext, config) => {
var env = hostingContext.HostingEnvironment;
config.AddJsonFile("appsettings.json",
optional: true, reloadOnChange: true)
.AddJsonFile($"appsettings.{env.EnvironmentName}.json",
optional: true, reloadOnChange: true);
config.AddEnvironmentVariables();
if (args != null) {
config.AddCommandLine(args);
}
})
.ConfigureLogging((hostingContext, logging) => {
logging.AddConfiguration(
hostingContext.Configuration.GetSection("Logging"));
logging.AddConsole();
logging.AddDebug();
})
.UseIISIntegration()
.UseDefaultServiceProvider((context, options) => {
options.ValidateScopes =
context.HostingEnvironment.IsDevelopment();
})
.UseStartup(nameof(ConfiguringApps))
.Build();
}
}
}
清单 14-45.
在 Program.cs 文件中启用特定于环境的 Startup
```

`UseStartup` 方法不再指定一个类，而是接收要使用的程序集名称。当应用程序启动时，ASP.NET 会查找名称中包含托管环境的类，例如 `StartupDevelopment` 或 `StartupProduction`，如果不存在，则回退使用常规的 `Startup` 类。

## 总结

在本章中，我解释了如何配置 MVC 应用程序。我描述了 `Program` 和 `Startup` 类的作用以及它们提供的默认配置选项。我向你展示了如何使用管道处理请求，以及如何使用不同类型的中间件来控制请求流及其引发的响应。在下一章中，我将介绍路由系统，这是 MVC 处理将请求 URL 映射到控制器和操作的方式。

## 15. URL 路由

早期版本的 ASP.NET 假设请求的 URL 与服务器硬盘上的文件之间存在直接关系。服务器的工作是接收来自浏览器的请求，并交付相应文件的输出。这种方法对于 Web Forms 来说效果很好，因为每个 ASPX 页面既是一个文件，也是对请求的独立响应。

但对于 MVC 应用程序来说，这并不合理，因为请求是由控制器类中的操作方法处理的，并且与磁盘上的文件没有一对一的对应关系。

为了处理 MVC URL，ASP.NET 平台使用了路由系统，该系统在 ASP.NET Core 中已进行了彻底改造。在本章中，我将向你展示如何使用路由系统为你的项目创建强大而灵活的 URL 处理。正如你将看到的，路由系统允许你创建任何你想要的 URL 模式，并以清晰简洁的方式表达它们。路由系统有两个功能。

*   检查传入的 URL 并选择要处理请求的控制器和操作。
*   生成传出 URL。这些 URL 出现在从视图渲染的 HTML 中，以便用户在单击链接时调用特定操作（此时它再次成为传入 URL）。

在本章中，我将重点介绍如何定义路由并使用它们来处理传入的 URL，以便用户能够访问控制器和操作。在 MVC 应用程序中创建路由有两种方法：基于约定的路由和属性路由。我将在本章中解释这两种方法。

然后，在下一章中，我将向你展示如何使用这些相同的路由来生成你需要在视图中包含的传出 URL，并向你展示如何自定义路由系统以及使用一个名为区域的相关功能。表 15-1 将路由置于上下文中。

**表 15-1.** 路由上下文

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | 路由系统负责处理传入请求并选择控制器和操作方法进行处理。路由系统还用于在视图中生成路由，称为传出 URL。 |
| 为什么它有用？ | 路由系统允许灵活地处理请求，而无需将 URL 与 Visual Studio 项目中的类结构绑定。 |
| 如何使用它？ | URL 与控制器和操作方法之间的映射在 `Startup.cs` 文件中定义，或者通过将 `Route` 属性应用于控制器来定义。 |
| 是否有任何陷阱或限制？ | 复杂应用程序的路由配置可能变得难以管理。 |
| 是否有替代方案？ | 没有。路由系统是 ASP.NET Core 不可或缺的一部分。 |

表 15-2 总结了本章内容。

**表 15-2.** 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 在 URL 和操作方法之间建立映射 | 定义路由 | |
| 允许省略 URL 段 | 为路由段定义默认值 | 10–12 |
| 匹配没有对应路由变量的 URL 段 | 定义静态段 | 13–16 |
| 将 URL 段传递给操作方法 | 定义自定义段变量 | 17–19 |
| 允许省略没有默认值的 URL 段 | 定义可选段 | 20–21 |
| 定义匹配任意数量 URL 段的路由 | 使用通配符段 | 22–23 |
| 限制路由可以匹配的 URL | 应用路由约束 | 24–33 |
| 在控制器内定义路由 | 使用属性路由 | 34–38 |

### 准备示例项目

对于本章，我使用 ASP.NET Core Web 应用程序 (.NET Core) 模板创建了一个名为 `UrlsAndRoutes` 的新空项目。为了添加对 MVC 框架、开发人员错误页面和静态文件的支持，我将清单 15-1 中所示的语句添加到 `Startup` 类中。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc();
}
}
}
清单 15-1.
在 UrlsAndRoutes 文件夹的 Startup.cs 文件中配置应用程序
```

### 创建模型类

本章的所有工作都围绕将请求 URL 匹配到操作。我需要的唯一模型类传递有关已选择用于处理请求的控制器和操作方法的信息。我创建了 `Models` 文件夹并添加了一个名为 `Result.cs` 的类文件，我用它来定义清单 15-2 中所示的类。



```csharp
using System.Collections.Generic;
namespace UrlsAndRoutes.Models {
public class Result {
public string Controller { get; set; }
public string Action { get; set; }
public IDictionary Data { get; }
= new Dictionary();
}
}
```
*列表 15-2：`Models` 文件夹中 `Result.cs` 文件的内容*

`Controller` 和 `Action` 属性将用于指示请求的处理方式，而 `Data` 字典则用于存储路由系统生成的关于请求的其他详细信息。

## 创建示例控制器

我需要一些简单的控制器来演示路由的工作原理。我创建了 `Controllers` 文件夹，并添加了一个名为 `HomeController.cs` 的类文件，其内容如列表 15-3 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Models;
namespace UrlsAndRoutes.Controllers {
public class HomeController : Controller {
public ViewResult Index() => View("Result",
new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
}
}
```
*列表 15-3：`Controllers` 文件夹中 `HomeController.cs` 文件的内容*

`Home` 控制器定义的 `Index` 操作方法调用 `View` 方法来渲染一个名为 `Result` 的视图（我将在下一节中定义），并提供一个 `Result` 对象作为模型对象。模型对象的属性使用 `nameof` 函数设置，将用于指示哪个控制器和操作方法已用于处理请求。

我遵循相同的模式，向 `Controllers` 文件夹添加了一个 `CustomerController.cs` 文件，并用它来定义列表 15-4 中所示的 `Customer` 控制器。

```csharp
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Models;
namespace UrlsAndRoutes.Controllers {
public class CustomerController : Controller {
public ViewResult Index() => View("Result",
new Result {
Controller = nameof(CustomerController),
Action = nameof(Index)
});
public ViewResult List() => View("Result",
new Result {
Controller = nameof(CustomerController),
Action = nameof(List)
});
}
}
```
*列表 15-4：`Controllers` 文件夹中 `CustomerController.cs` 文件的内容*

第三个也是最后一个控制器定义在一个名为 `AdminController.cs` 的文件中，我将其添加到 `Controllers` 文件夹，如列表 15-5 所示。它遵循与其他控制器相同的模式。

```csharp
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Models;
namespace UrlsAndRoutes.Controllers {
public class AdminController : Controller {
public ViewResult Index() => View("Result",
new Result {
Controller = nameof(AdminController),
Action = nameof(Index)
});
}
}
```
*列表 15-5：`Controllers` 文件夹中 `AdminController.cs` 文件的内容*

## 创建视图

我在上一节定义的所有操作方法中都指定了 `Result` 视图，这使我能够创建一个所有控制器共享的视图。我创建了 `Views/Shared` 文件夹，并向其中添加了一个名为 `Result.cshtml` 的新视图，其内容如列表 15-6 所示。

```html
@model Result
@{ Layout = null; }

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Routing</title>
    <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.min.css" />
</head>
<body>
    <table class="table table-bordered table-striped text-info">
        <tr><th>Controller</th><td>@Model.Controller</td></tr>
        <tr><th>Action</th><td>@Model.Action</td></tr>
        @foreach (string key in Model.Data.Keys) {
            <tr><th>@key</th><td>@Model.Data[key]</td></tr>
        }
    </table>
</body>
</html>
```
*列表 15-6：`Views/Shared` 文件夹中 `Result.cshtml` 文件的内容*

该视图包含一个表格，用于显示模型对象中的属性，并使用 Bootstrap 进行样式设置。为了将 Bootstrap 添加到项目中，我使用了 Bower 配置文件项模板创建了 `bower.json` 文件，并将 Bootstrap 包添加到 `dependencies` 部分，如列表 15-7 所示。

```json
{
  "name": "asp.net",
  "private": true,
  "dependencies": {
    "bootstrap": "4.0.0-alpha.6"
  }
}
```
*列表 15-7：在 `UrlsAndRoutes` 文件夹的 `bower.json` 文件中添加 Bootstrap 包*

最后的准备工作是在 `Views` 文件夹中创建 `_ViewImports.cshtml` 文件，该文件设置内置的标签助手以供 Razor 视图使用，并导入模型命名空间，如列表 15-8 所示。

```csharp
@using UrlsAndRoutes.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```
*列表 15-8：`Views` 文件夹中 `_ViewImports.cshtml` 文件的内容*

`Startup` 类中的配置不包含任何关于 MVC 应如何将 HTTP 请求映射到控制器和操作方法的指令。当你启动应用程序时，你请求的任何 URL 都将导致 `404 - Not Found` 响应，如图 15-1 所示。

![A338050_7_En_15_Fig1_HTML.jpg](img/A338050_7_En_15_Fig1_HTML.jpg)

*图 15-1. 运行示例应用程序*

## 介绍 URL 模式

路由系统通过一组路由来实现其魔力。这些路由共同构成了应用程序的 URL 模式或方案，即你的应用程序将识别并响应的 URL 集合。

我不需要手动输入我打算在应用程序中支持的所有单个 URL。相反，每个路由都包含一个 URL 模式，该模式与传入的 URL 进行比较。如果传入的 URL 与该模式匹配，则路由系统将使用它来处理该 URL。以下是一个简单的入门 URL：

[`http://mysite.com/Admin/Index`](http://mysite.com/Admin/Index)

URL 可以分解为段。这些是 URL 中除主机名和查询字符串之外，由 `/` 字符分隔的部分。在示例 URL 中，有两个段，如图 15-2 所示。

![A338050_7_En_15_Fig2_HTML.jpg](img/A338050_7_En_15_Fig2_HTML.jpg)

*图 15-2. 示例 URL 中的段*

第一个段包含单词 `Admin`，第二个段包含单词 `Index`。对人眼来说，很明显第一个段与控制器相关，第二个段与操作相关。但是，当然，我需要使用路由系统能够理解的 URL 模式来表达这种关系。以下是一个匹配示例 URL 的 URL 模式：

```
{controller}/{action}
```

在处理传入的 HTTP 请求时，路由系统的工作是将请求的 URL 与模式匹配，并从 URL 中为模式中定义的段变量提取值。

段变量使用大括号（`{` 和 `}` 字符）表示。示例模式有两个段变量，名称分别为 `controller` 和 `action`，因此 `controller` 段变量的值将是 `Admin`，而 `action` 段变量的值将是 `Index`。

一个 MVC 应用程序通常会有多个路由，路由系统会将传入的 URL 与每个路由的 URL 模式进行比较，直到找到匹配项。默认情况下，一个模式将匹配任何具有正确段数的 URL。例如，模式 `{controller}/{action}` 将匹配任何具有两个段的 URL，如表 15-3 所述。

**表 15-3. 匹配 URL**

| 请求 URL | 段变量 |
| --- | --- |
| [`http://mysite.com/Admin/Index`](http://mysite.com/Admin/Index) | `controller` = `Admin`, `action` = `Index` |
| [`http://mysite.com/Admin`](http://mysite.com/Admin) | 不匹配——段数太少 |
| [`http://mysite.com/Admin/Index/Soccer`](http://mysite.com/Admin/Index/Soccer) | 不匹配——段数太多 |

表 15-3 突出了 URL 模式的两个关键行为。

* URL 模式对其匹配的段数持保守态度。它们只匹配与模式具有相同段数的 URL。你可以在表中的第二个和第三个示例中看到这一点。



URL 模式对其匹配的片段内容限制较为宽松。只要 URL 的片段数量正确，模式就会为每个片段变量提取对应片段的值，无论其具体内容是什么。

这些是默认行为，也是理解 URL 模式运作方式的关键。本章稍后我将向你展示如何更改这些默认设置。

## 创建并注册简单路由

一旦你构思好一个 URL 模式，就可以用它来定义路由。路由在 `Startup.cs` 文件中定义，并作为参数传递给 `Configure` 方法中用于设置 MVC 的 `UseMvc` 方法。清单 15-9 展示了一个基本路由，它将请求映射到示例应用程序中的控制器。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(name: "default", template: "{controller}/{action}");
});
}
}
}
清单 15-9.
在 UrlsAndRoutes 文件夹的 Startup.cs 文件中定义基本路由
```

路由是通过传递给 `UseMvc` 配置方法的 lambda 表达式创建的。该表达式接收一个实现了 `Microsoft.AspNetCore.Routing` 命名空间中 `IRouteBuilder` 接口的对象，并使用 `MapRoute` 扩展方法来定义路由。为了使路由更易于理解，惯例是在调用 `MapRoute` 方法时指定参数名称，这就是为什么我在清单中明确命名了 `name` 和 `template` 参数。`name` 参数为路由指定名称，`template` 参数用于定义模式。

**提示**

为路由命名是可选的，并且存在一种哲学观点认为这样做会牺牲路由本应带来的清晰关注点分离。我将在第 16 章的“从特定路由生成 URL”一节中解释这为何可能成为问题。

你可以通过启动示例应用程序来查看我对路由所做更改的效果。应用程序首次启动时没有变化——你仍然会看到 404 错误——但如果你导航到与 `{controller}/{action}` 模式匹配的 URL，你将看到如图 15-3 所示的结果，该图展示了导航到 `/Admin/Index` 的效果。

![A338050_7_En_15_Fig3_HTML.jpg](img/A338050_7_En_15_Fig3_HTML.jpg)

图 15-3. 使用简单路由进行导航

应用程序根 URL 不起作用的原因是我添加到 `Startup.cs` 文件中的路由没有告诉 MVC 如何在请求的 URL 没有片段时选择控制器类和操作方法。我将在下一节中解决这个问题。

## 定义默认值

当请求默认 URL 时，示例应用程序返回 404 消息，因为它与 `Startup` 类中定义的路由模式不匹配。由于默认 URL 中没有可以与路由模式定义的 `controller` 和 `action` 变量匹配的片段，因此路由系统不会进行匹配。

我之前解释过，URL 模式只会匹配具有指定数量片段的 URL。更改此行为的一种方法是使用默认值。当 URL 不包含路由模式可以匹配的片段时，将应用默认值。清单 15-10 定义了一个使用默认值的路由。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(
name: "default",
template: "{controller}/{action}",
defaults: new { action = "Index" });
});
}
}
}
清单 15-10.
在 UrlsAndRoutes 文件夹的 Startup.cs 文件中提供默认值
```

默认值作为匿名类型的属性提供，并作为 `defaults` 参数传递给 `MapRoute` 方法。在清单中，我为 `action` 变量提供了默认值 `Index`。

此路由将像以前一样匹配所有两段 URL。例如，如果请求 URL `http://mydomain.com/Home/Index`，路由将提取 `Home` 作为 `controller` 的值，并提取 `Index` 作为 `action` 的值。

但现在 `action` 片段有了默认值，该路由也将匹配单段 URL。在处理单段 URL 时，路由系统将从 URL 中提取 `controller` 值，并为 `action` 变量使用默认值。这样，用户可以请求 `/Home`，MVC 将调用 `Home` 控制器上的 `Index` 操作方法，如图 15-4 所示。

![A338050_7_En_15_Fig4_HTML.jpg](img/A338050_7_En_15_Fig4_HTML.jpg)

图 15-4. 使用默认操作

## 定义内联默认值

默认值也可以作为 URL 模式的一部分来表达，这是一种更简洁的路由表达方式，如清单 15-11 所示。内联语法只能用于为 URL 模式中的变量提供默认值，但正如你将了解到的，能够在该模式之外提供默认值通常也很有用。因此，理解这两种表达默认值的方式都很有用。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(
name: "default",
template: "{controller}/{action=Index}");
});
}
}
}
清单 15-11.
在 UrlsAndRoutes 文件夹的 Startup.cs 文件中定义内联默认值
```

我可以更进一步，匹配根本不包含任何片段变量的 URL，仅依靠默认值来标识操作和控制器。作为示例，清单 15-12 展示了如何通过为两个片段都提供默认值来映射应用程序的根 URL。


```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}");
});
}
}
}
清单 15-12. 在 UrlsAndRoutes 文件夹的 Startup.cs 文件中提供默认值
```

通过为 `controller` 和 `action` 变量提供默认值，该路由将匹配包含零个、一个或两个段的 URL，如表 15-4 所示。

**表 15-4.** 匹配 URL

| 段数 | 示例 | 映射到 |
| --- | --- | --- |
| `/` | `controller` = `Home` `action` = `Index` |
| `/Customer` | `controller` = `Customer` `action` = `Index` |
| `/Customer/List` | `controller` = `Customer` `action` = `List` |
| `/Customer/List/All` | 不匹配——段数过多 |

传入 URL 中包含的段数越少，路由就越依赖默认值，直到仅使用默认值匹配不含任何段的 URL。

启动示例应用程序即可看到默认值的效果。当浏览器请求应用程序的根 URL 时，将使用 `controller` 和 `action` 段变量的默认值，这将导致 MVC 调用 `Home` 控制器上的 `Index` 操作方法，如图 15-5 所示。

![A338050_7_En_15_Fig5_HTML.jpg](img/A338050_7_En_15_Fig5_HTML.jpg)

**图 15-5.** 使用默认值扩大路由范围

## 使用静态 URL 段

URL 模式中的段并非全部需要是变量。你也可以创建包含静态段的模式。假设应用程序需要匹配以 `Public` 为前缀的 URL，如下所示：

[`http://mydomain.com/Public/Home/Index`](http://mydomain.com/Public/Home/Index)

这可以通过使用如清单 15-13 所示的 URL 模式来实现。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}");
routes.MapRoute(name: "",
template: "Public/{controller=Home}/{action=Index}");
});
}
}
}
清单 15-13. 在 UrlsAndRoutes 文件夹的 Startup.cs 文件中使用静态段
```

这个新模式将只匹配包含三个段的 URL，其中第一个段必须是 `Public`。另外两个段可以包含任意值，并将用于 `controller` 和 `action` 变量。如果省略最后两个段，则将使用默认值。

你还可以创建包含同时具有静态和可变元素的段的 URL 模式，例如清单 15-14 所示。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute("", "X{controller}/{action}");
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}");
routes.MapRoute(name: "",
template: "Public/{controller=Home}/{action=Index}");
});
}
}
}
清单 15-14. 在 UrlsAndRoutes 文件夹的 Startup.cs 文件中混合段
```

此路由中的模式匹配任何第一个段以字母 `X` 开头的两段 URL。`controller` 的值取自第一个段（不包括 `X`）。`action` 的值取自第二个段。启动应用程序并导航到 `/XHome/Index`，即可看到此路由的效果，结果如图 15-6 所示。

![A338050_7_En_15_Fig6_HTML.jpg](img/A338050_7_En_15_Fig6_HTML.jpg)

**图 15-6.** 在单个段中混合静态和可变元素

## 路由排序

在清单 15-14 中，我定义了一个新路由并将其放在所有其他路由之前。我这样做是因为路由是按照定义的顺序应用的。`MapRoute` 方法将路由添加到路由配置的末尾，这意味着路由通常按照定义的顺序应用。我说“通常”是因为有些方法可以在特定位置插入路由。我倾向于不使用这些方法，因为按照定义的顺序应用路由可以使应用程序的路由更易于理解。

路由系统会尝试将传入 URL 与最先定义的路由的 URL 模式进行匹配，仅当不匹配时才继续匹配下一个路由。路由按顺序尝试，直到找到匹配项或所有路由都已尝试完毕。因此，最具体的路由必须首先定义。我在清单 15-14 中添加的路由比其后的路由更具体。假设我颠倒了路由的顺序，如下所示：

```csharp
...
routes.MapRoute("MyRoute", "{controller=Home}/{action=Index}");
routes.MapRoute("", "X{controller}/{action}");
...
```

那么第一个路由（匹配零个、一个或两个段的任何 URL）将始终被使用。更具体的路由（现在在列表中排在第二位）将永远不会被匹配到。新路由会排除 URL 开头的 `X`，但旧路由不会这样做。因此，像这样的 URL：

[`http://mydomain.com/XHome/Index`](http://mydomain.com/XHome/Index)

将定向到一个名为 `XHome` 的控制器，前提是应用程序中存在 `XHomeController` 类并且它具有名为 `Index` 的操作方法。

静态 URL 段和默认值可以组合使用，为特定 URL 创建别名。当你部署应用程序时，所使用的 URL 模式会与用户形成一种约定；如果随后重构应用程序，你需要保留之前的 URL 格式，以便用户创建的任何 URL 收藏夹、宏或脚本能够继续工作。

假设曾经有一个名为 `Shop` 的控制器，现在已被 `Home` 控制器取代。清单 15-15 展示了如何创建路由来保留旧的 URL 模式。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(
name: "ShopSchema",
template: "Shop/{action}",
defaults: new { controller = "Home" });
routes.MapRoute("", "X{controller}/{action}");
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}");
routes.MapRoute(name: "",
template: "Public/{controller=Home}/{action=Index}");
});
}
}
}
```
清单 15-15. `UrlsAndRoutes` 文件夹中 `Startup.cs` 文件内的段与默认值

该路由匹配任何第一段为 `Shop` 的两段式 URL。`action` 值取自第二段 URL。URL 模式不包含 `controller` 变量段，因此使用默认值。`defaults` 参数提供了 `controller` 值，因为 URL 模式中没有可应用该值的段。

结果是，对 `Shop` 控制器上某个操作的请求会被转换为对 `Home` 控制器的请求。启动应用程序并导航至 `/Shop/Index` URL，即可看到此路由的效果。如图 15-7 所示，新路由使 MVC 定位到 `Home` 控制器中的 `Index` 操作方法。

![A338050_7_En_15_Fig7_HTML.jpg](img/A338050_7_En_15_Fig7_HTML.jpg)

图 15-7. 创建别名以保留 URL 架构

我可以更进一步，为那些已被重构移除且不再存在于控制器中的操作方法创建别名。为此，我创建一个静态 URL，并提供 `controller` 和 `action` 值作为默认值，如清单 15-16 所示。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(
name: "ShopSchema2",
template: "Shop/OldAction",
defaults: new { controller = "Home", action = "Index" });
routes.MapRoute(
name: "ShopSchema",
template: "Shop/{action}",
defaults: new { controller = "Home" });
routes.MapRoute("", "X{controller}/{action}");
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}");
routes.MapRoute(name: "",
template: "Public/{controller=Home}/{action=Index}");
});
}
}
}
```
清单 15-16. 在 `UrlsAndRoutes` 文件夹的 `Startup.cs` 文件中为控制器和操作创建别名

请注意，新路由被定义在最前面，因为它比后续路由更具体。例如，如果对 `Shop/OldAction` 的请求由下一个定义的路由处理，并且存在一个包含 `OldAction` 操作方法的控制器，那么我得到的结果可能与我期望的不同。

## 定义自定义段变量

`controller` 和 `action` 段变量在 MVC 应用程序中具有特殊含义，它们对应于将用于处理请求的控制器和操作方法。这些只是内置的段变量，也可以定义自定义段变量，如清单 15-17 所示。（我已移除上一节中的现有路由，以便重新开始）。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(name: "MyRoute",
template: "{controller=Home}/{action=Index}/{id=DefaultId}");
});
}
}
}
```
清单 15-17. 在 `UrlsAndRoutes` 文件夹的 `Startup.cs` 文件中定义附加变量

URL 模式定义了标准的 `controller` 和 `action` 变量，以及一个名为 `id` 的自定义变量。此路由将匹配任何零到三段式 URL。第三段的内容将被分配给 `id` 变量，如果没有第三段，则使用默认值。

> **警告**：某些名称是保留的，不能用作自定义段变量名。这些名称是 `controller`、`action`、`area` 和 `page`。前两个的含义显而易见。我将在下一章解释区域，而 `page` 则由 Razor Pages 功能使用。

`Controller` 类（作为控制器的基类）定义了一个 `RouteData` 属性，该属性返回一个 `Microsoft.AspNetCore.Routing.RouteData` 对象，提供有关路由系统以及当前请求路由方式的详细信息。在控制器内部，我可以使用 `RouteData.Values` 属性访问操作方法中的任何段变量，该属性返回一个包含段变量的字典。为了演示，我向 `Home` 控制器添加了一个名为 `CustomVariable` 的操作方法，如清单 15-18 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Models;
namespace UrlsAndRoutes.Controllers {
public class HomeController : Controller {
public ViewResult Index() => View("Result",
new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
public ViewResult CustomVariable() {
Result r = new Result {
Controller = nameof(HomeController),
Action = nameof(CustomVariable),
};
r.Data["Id"] = RouteData.Values["id"];
return View("Result", r);
}
}
}
```
清单 15-18. 在 `Controllers` 文件夹的 `HomeController.cs` 文件中访问段变量

此操作方法使用 `RouteData.Values` 属性获取路由 URL 模式中自定义 `id` 变量的值，该属性返回一个由路由系统生成的变量字典。自定义变量被添加到视图模型对象中，运行应用程序并请求以下 URL 即可看到效果：

```
/Home/CustomVariable/Hello
```

路由模板将此 URL 中的第三段匹配为 `id` 变量的值，产生的结果如图 15-8 所示。

![A338050_7_En_15_Fig8_HTML.jpg](img/A338050_7_En_15_Fig8_HTML.jpg)

图 15-8. 显示自定义段变量的值

清单 15-17 中的 URL 模式为 `id` 段定义了一个默认值，这意味着该路由也可以匹配具有两段的 URL。通过请求以下 URL，您可以看到默认值的使用：

```
/Home/CustomVariable
```


### 路由系统使用自定义变量的默认值，如图 15-9 所示。

![A338050_7_En_15_Fig9_HTML.jpg](img/A338050_7_En_15_Fig9_HTML.jpg)

**图 15-9.** 自定义段变量的默认值

### 使用自定义变量作为操作方法参数

使用 `RouteData.Values` 集合只是访问自定义路由变量的方式之一，另一种方式则更为优雅。如果操作方法定义的参数名称与 URL 模式变量匹配，MVC 将自动将从 URL 获取的值作为参数传递给操作方法。

清单 15-17 的路由中定义的自定义变量名为 `id`。我可以修改 `Home` 控制器中的 `CustomVariable` 操作方法，使其包含一个同名参数，如清单 15-19 所示。

```
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Models;
namespace UrlsAndRoutes.Controllers {
public class HomeController : Controller {
public ViewResult Index() => View("Result",
new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
public ViewResult CustomVariable(string id) {
Result r = new Result {
Controller = nameof(HomeController),
Action = nameof(CustomVariable),
};
r.Data["Id"] = id;
return View("Result", r);
}
}
}
```

**清单 15-19.** 在 `Controllers` 文件夹的 `HomeController.cs` 文件中添加操作方法参数

当路由系统将 URL 与清单 15-17 中定义的路由匹配时，URL 中第三个段的值会被赋值给自定义变量 `id`。MVC 会将段变量列表与操作方法参数列表进行比较，如果名称匹配，则将 URL 中的值传递给该方法。

`id` 参数的类型是 `string`，但 MVC 会尝试将 URL 值转换为所使用的任何参数类型。如果操作方法将 `id` 参数声明为 `int` 或 `DateTime`，那么它将接收到从 URL 转换而来的该类型实例。这是一个优雅且有用的特性，省去了我自行处理转换的麻烦。你可以通过启动应用程序并请求 `/Home/CustomVariable/Hello` 来查看操作方法参数的效果，结果如图 15-10 所示。如果省略第三个段，则操作方法将获得默认段值，该值也显示在图中。

> **注意：** MVC 使用模型绑定功能将 URL 中包含的值转换为 .NET 类型，并且模型绑定可以处理比本例中更复杂的情况。我在第 26 章中描述了模型绑定。

![A338050_7_En_15_Fig10_HTML.jpg](img/A338050_7_En_15_Fig10_HTML.jpg)

**图 15-10.** 使用操作方法参数访问段变量

## 定义可选的 URL 段

可选 URL 段是指用户无需指定且未指定默认值的段。可选段通过在段名称后添加问号（`?` 字符）来表示，如清单 15-20 所示。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(name: "MyRoute",
template: "{controller=Home}/{action=Index}/{id?}");
});
}
}
}
```

**清单 15-20.** 在 `UrlsAndRoutes` 文件夹的 `Startup.cs` 文件中指定可选段

无论是否提供了 `id` 段，此路由都会匹配 URL。表 15-5 展示了不同 URL 的匹配情况。

**表 15-5.** 使用可选段变量匹配 URL

| 段 | 示例 URL | 映射到 |
| --- | --- | --- |
| `/` | `controller` = `Home`, `action` = `Index` |
| `/Customer` | `controller` = `Customer`, `action` = `Index` |
| `/Customer/List` | `controller` = `Customer`, `action` = `List` |
| `/Customer/List/All` | `controller` = `Customer`, `action` = `List`, `id` = `All` |
| `/Customer/List/All/Delete` | 不匹配——段过多 |

从表中可以看出，仅当传入的 URL 中存在对应段时，`id` 变量才会被添加到变量集合中。如果你需要知道用户是否为段变量提供了值，此功能非常有用。当可选段变量未提供值时，对应参数的值将为 `null`。我在清单 15-21 中更新了 `Home` 控制器，使其在未为 `id` 段变量提供值时做出响应。

```
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Models;
namespace UrlsAndRoutes.Controllers {
public class HomeController : Controller {
public ViewResult Index() => View("Result",
new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
public ViewResult CustomVariable(string id) {
Result r = new Result {
Controller = nameof(HomeController),
Action = nameof(CustomVariable),
};
r.Data["Id"] = id ?? "";
return View("Result", r);
}
}
}
```

**清单 15-21.** 在 `Controllers` 文件夹的 `HomeController.cs` 文件中检查段

图 15-11 显示了启动应用程序并导航到 `/Home/CustomVariable` URL 的结果，该 URL 不包含 `id` 段变量的值。

![A338050_7_En_15_Fig11_HTML.jpg](img/A338050_7_En_15_Fig11_HTML.jpg)

**图 15-11.** 检测 URL 不包含可选段变量值的情况

## 理解默认路由配置

当你在 `Startup` 类中添加 MVC 时，可以使用 `UseMvcWithDefaultRoute` 方法。这只是一个设置最常见路由配置的便捷方法，等同于以下代码：

```
...
app.UseMvc(routes => {
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}/{id?}");
});
...
```

此默认配置匹配按名称定位控制器类和操作方法的 URL，并带有一个可选的 `id` 段。如果缺少 `controller` 或 `action` 段，则分别使用默认值定位到 `Home` 控制器和 `Index` 操作方法。

## 定义可变长度路由

另一种改变 URL 模式默认保守性的方法是接受可变数量的 URL 段。这允许你在单个路由中路由任意长度的 URL。通过将其中一个段变量指定为通配符（catch-all）来支持可变段，方法是在其前面加上星号（`*` 字符），如清单 15-22 所示。


```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(name: "MyRoute",
template: "{controller=Home}/{action=Index}/{id?}/{*catchall}");
});
}
}
}
```

**清单 15-22.** 在 `UrlsAndRoutes` 文件夹的 `Startup.cs` 文件中指定一个捕获所有变量

我扩展了上一个示例中的路由，添加了一个捕获所有段变量，我将其命名为 `catchall`。现在，此路由将匹配任何 URL，无论它包含多少个段，也无论这些段的值是什么。前三个段分别用于设置 `controller`、`action` 和 `id` 变量的值。如果 URL 包含其他段，则这些段将全部分配给 `catchall` 变量，如表 15-6 所示。

**表 15-6.** 使用捕获所有段变量匹配 URL

| 段 | 示例 URL | 映射结果 |
| --- | --- | --- |
| `/` | `controller` = `Home`, `action` = `Index` |
| `/Customer` | `controller` = `Customer`, `action` = `Index` |
| `/Customer/List` | `controller` = `Customer`, `action` = `List` |
| `/Customer/List/All` | `controller` = `Customer`, `action` = `List`, `id` = `All` |
| `/Customer/List/All/Delete` | `controller` = `Customer`, `action` = `List`, `id` = `All`, `catchall` = `Delete` |
| `/Customer/List/All/Delete/Perm` | `controller` = `Customer`, `action` = `List`, `id` = `All`, `catchall` = `Delete/Perm` |

在清单 15-23 中，我更新了 `Customer` 控制器，使 `List` 操作通过模型对象将 `catchall` 变量的值传递给视图。

```csharp
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Models;
namespace UrlsAndRoutes.Controllers {
public class CustomerController : Controller {
public ViewResult Index() => View("Result",
new Result {
Controller = nameof(CustomerController),
Action = nameof(Index)
});
public ViewResult List(string id) {
Result r = new Result {
Controller = nameof(HomeController),
Action = nameof(List),
};
r.Data["Id"] = id ?? "";
r.Data["catchall"] = RouteData.Values["catchall"];
return View("Result", r);
}
}
}
```

**清单 15-23.** 在 `Controllers` 文件夹的 `CustomerController.cs` 文件中更新操作

要测试捕获所有段，请运行应用程序并请求以下 URL：

```
/Customer/List/Hello/1/2/3
```

此路由中的 URL 模式可以匹配的段数量没有上限。图 15-12 显示了捕获所有段的效果。请注意，由捕获所有段捕获的段以 `segment`/`segment`/`segment` 的形式呈现，并且由我负责处理该字符串以分解出各个段。

![A338050_7_En_15_Fig12_HTML.jpg](img/A338050_7_En_15_Fig12_HTML.jpg)

**图 15-12.** 使用捕获所有段

## 约束路由

在本章开头，我描述了 URL 模式在匹配 URL 中的段数量时是保守的，而在匹配段的内容时是宽松的。前面几节解释了控制保守程度的不同技术：使用默认值、可选变量等使路由匹配更多或更少的段。

现在是时候看看如何控制匹配 URL 段内容时的宽松程度了，即如何限制路由将匹配的 URL 集合。清单 15-24 演示了使用一个简单的约束来限制路由将匹配的 URL。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(name: "MyRoute",
template: "{controller=Home}/{action=Index}/{id:int?}");
});
}
}
}
```

**清单 15-24.** 在 `UrlsAndRoutes` 文件夹的 `Startup.cs` 文件中约束路由

约束通过冒号（`:` 字符）与段变量名分隔。清单中的约束是 `int`，它已应用于 `id` 段。这是一个内联约束的示例，它被定义为应用于单个段的 URL 模式的一部分：

```
...
template: "{controller}/{action}/{id:int?}",
...
```

`int` 约束仅允许 URL 模式匹配其值可以解析为 `integer` 值的段。`id` 段是可选的，因此路由将匹配省略 `id` 段的 URL，但如果该段存在，则它必须是一个整数值，如表 15-7 所示。

**表 15-7.** 使用约束匹配 URL

| 示例 URL | 映射结果 |
| --- | --- |
| `/` | `controller` = `Home`, `action` = `Index`, `id` = `null` |
| `/Home/CustomVariable/Hello` | 不匹配——`id` 段无法解析为 `int` 值。 |
| `/Home/CustomVariable/1` | `controller` = `Home`, `action` = `CustomVariable`, `id` = `1` |
| `/Home/CustomVariable/1/2` | 不匹配——段过多 |

约束也可以在 URL 模式之外指定，在定义路由时使用 `MapRoute` 方法的 `constraints` 参数。如果你希望将 URL 模式与其约束分开，或者希望遵循早期 MVC 版本（不支持内联约束）使用的路由样式，则此技术非常有用。清单 15-25 显示了在 `id` 段变量上使用相同的 `integer` 约束，但使用单独的约束来表达。使用此格式时，默认值也在外部表达。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(name: "MyRoute",
template: "{controller}/{action}/{id?}",
defaults: new { controller = "Home", action = "Index" },
constraints: new { id = new IntRouteConstraint() });
});
}
}
}
```

**清单 15-25.** 在 `UrlsAndRoutes` 文件夹的 `Startup.cs` 文件中表达约束

`MapRoute` 方法的 `constraints` 参数使用匿名类型定义，其属性名称对应于被约束的段变量。`Microsoft.AspNetCore.Routing.Constraints` 命名空间包含一组可用于定义单个约束的类。在清单 15-25 中，`constraints` 参数被配置为对 `id` 段使用 `IntRouteConstraint` 对象，从而产生与清单 15-24 中所示的内联约束相同的效果。


表 15-8 描述了 `Microsoft.AspNetCore.Routing.Constraints` 命名空间中的完整约束类集合，以及它们可应用于 URL 模式中单个段的内联等效项，其中部分内容将在后续章节中介绍。

**提示**

你可以使用 MVC 提供的一组特性（如 `HttpGet` 和 `HttpPost` 特性）来限制对操作方法（action methods）的访问，仅允许通过特定 HTTP 动词（如 `GET` 或 `POST`）发出的请求。有关在控制器中使用这些特性处理表单的详细信息，请参阅第 7 章，有关可用特性的完整列表，请参阅第 20 章。

**表 15-8.** 段级路由约束

| 内联约束 | 描述 | 类名 |
| --- | --- | --- |
| `alpha` | 匹配字母字符，不区分大小写（A–Z, a–z） | `AlphaRouteConstraint()` |
| `bool` | 匹配可解析为 `bool` 的值 | `BoolRouteConstraint()` |
| `datetime` | 匹配可解析为 `DateTime` 的值 | `DateTimeRouteConstraint()` |
| `decimal` | 匹配可解析为 `decimal` 的值 | `DecimalRouteConstraint()` |
| `double` | 匹配可解析为 `double` 的值 | `DoubleRouteConstraint()` |
| `float` | 匹配可解析为 `float` 的值 | `FloatRouteConstraint()` |
| `guid` | 匹配全局唯一标识符的值 | `GuidRouteConstraint()` |
| `int` | 匹配可解析为 `int` 的值 | `IntRouteConstraint()` |
| `length(len) length(min, max)` | 匹配具有指定字符数的值，或长度在 `min` 和 `max` 字符之间（含）的值 | `LengthRouteConstraint(len) LengthRouteConstraint(min, max)` |
| `long` | 匹配可解析为 `long` 的值 | `LongRouteConstraint()` |
| `maxlength(len)` | 匹配不超过 `len` 个字符的字符串 | `MaxLengthRouteConstraint(len)` |
| `max(val)` | 如果 `int` 值小于 `val`，则匹配该值 | `MaxRouteConstraint(val)` |
| `minlength(len)` | 匹配至少包含 `len` 个字符的字符串 | `MinLengthRouteConstraint(len)` |
| `min(val)` | 如果 `int` 值大于 `val`，则匹配该值 | `MinRouteConstraint(val)` |
| `range(min, max)` | 如果 `int` 值在 `min` 和 `max` 之间（含），则匹配该值 | `RangeRouteConstraint(min, max)` |
| `regex(expr)` | 匹配正则表达式 | `RegexRouteConstraint(expr)` |

### 使用正则表达式约束路由

最灵活的约束是 `regex`，它使用正则表达式匹配段。在清单 15-26 中，我约束了控制器段，以限制其匹配的 URL 范围。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(name: "MyRoute",
template: "{controller:regex(^H.*)=Home}/{action=Index}/{id?}");
});
}
}
}
清单 15-26.
在 UrlsAndRoutes 文件夹的 Startup.cs 文件中使用正则表达式
```

我使用的约束限制了路由，使其仅匹配 `controller` 段以字母 `H` 开头的 URL。

**注意**

默认值在检查约束之前应用。因此，例如，如果我请求 URL `/`，则会应用 `controller` 的默认值 `Home`。然后检查约束，由于 `controller` 值以 `H` 开头，默认 URL 将匹配该路由。

正则表达式可以约束路由，使得只有 URL 段的特定值才能导致匹配。这是通过使用竖线（`|`）字符实现的，如清单 15-27 所示。（我将 URL 模式分成两行以便在页面上显示，在实际项目中你无需担心这一点）。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(name: "MyRoute",
template: "{controller:regex(^H.*)=Home}/"
+ "{action:regex(^Index$|^About$)=Index}/{id?}");
});
}
}
}
清单 15-27.
在 UrlsAndRoutes 文件夹的 Startup.cs 文件中约束路由
```

此约束将允许路由仅匹配 `action` 段值为 `Index` 或 `About` 的 URL。约束是共同应用的，因此对 `action` 变量施加的限制与对 `controller` 变量施加的限制相结合。这意味着清单 15-27 中的路由仅在 `controller` 变量以字母 `H` 开头且 `action` 变量为 `Index` 或 `About` 时匹配 URL。

### 使用类型和值约束

大多数约束用于限制路由，使其仅匹配包含可转换为指定类型或具有特定格式的段的 URL。我在本节开头使用的 `int` 约束就是一个很好的例子：它仅在受约束段的值可解析为 .NET `int` 值时匹配路由。清单 15-28 演示了 `range` 约束的使用，该约束限制路由，使其仅在段值可转换为 `int` 且落在指定值之间时匹配 URL。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(name: "MyRoute",
template: "{controller=Home}/{action=Index}/{id:range(10,20)?}");
});
}
}
}
清单 15-28.
在 UrlsAndRoutes 文件夹的 Startup.cs 文件中基于类型和值进行约束
```

此示例中的约束已应用于可选的 `id` 段。如果请求 URL 没有至少三个段，则忽略该约束。如果存在 `id` 段，则仅当该段值可转换为 `int` 且值在 10 到 20 之间时，路由才会匹配 URL。范围约束是包含性的，这意味着值 10 和 20 被视为在范围内。

### 组合约束



如果需要对单个片段应用多个约束，可以将它们串联起来，每个约束之间用冒号分隔，如代码清单 15-29 所示。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(name: "MyRoute",
template: "{controller=Home}/{action=Index}"
+ "/{id:alpha:minlength(6)?}");
});
}
}
}
代码清单 15-29.
在 UrlsAndRoutes 文件夹的 Startup.cs 文件中组合内联约束
```

在此代码清单中，我对`id`片段同时应用了`alpha`和`minlength`约束。表示可选片段的问号位于所有约束之后。组合这些约束的效果是，路由仅当`id`片段被省略（因为它是可选的）或存在且包含至少六个字母字符时，才会匹配 URL。

如果不使用内联约束，则必须使用`Microsoft.AspNetCore.Routing.CompositeRouteConstraint`类，该类允许将多个约束与匿名类型对象中的单个属性关联起来。代码清单 15-30 展示了我在代码清单 15-29 中使用的约束组合。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
using Microsoft.AspNetCore.Routing;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(name: "MyRoute",
template: "{controller}/{action}/{id?}",
defaults: new { controller = "Home", action = "Index" },
constraints: new {
id = new CompositeRouteConstraint(
new IRouteConstraint[] {
new AlphaRouteConstraint(),
new MinLengthRouteConstraint(6)
})
});
});
}
}
}
代码清单 15-30.
在 UrlsAndRoutes 文件夹的 Startup.cs 文件中组合独立约束
```

`CompositeRouteConstraint`类的构造函数接受一个枚举，该枚举包含实现`IRouteConstraint`接口的对象，该接口是定义路由约束的接口。仅当所有约束都满足时，路由系统才允许路由匹配 URL。

### 定义自定义约束

如果标准约束无法满足需求，可以通过实现`IRouteConstraint`接口来定义自己的自定义约束，该接口定义在`Microsoft.AspNetCore.Routing`命名空间中。为了演示此功能，我在示例项目中添加了一个`Infrastructure`文件夹，并创建了一个名为`WeekDayConstraint.cs`的新类文件，其内容如代码清单 15-31 所示。

```
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Routing;
using System.Linq;
namespace UrlsAndRoutes.Infrastructure {
public class WeekDayConstraint : IRouteConstraint {
private static string[] Days = new[] { "mon", "tue", "wed", "thu",
"fri", "sat", "sun" };
public bool Match(HttpContext httpContext, IRouter route,
string routeKey, RouteValueDictionary values,
RouteDirection routeDirection) {
return Days.Contains(values[routeKey]?.ToString().ToLowerInvariant());
}
}
}
代码清单 15-31.
Infrastructure 文件夹中 WeekDayConstraint.cs 文件的内容
```

`IRouteConstraint`接口定义了`Match`方法，该方法被调用以允许约束决定请求是否应由路由匹配。`Match`方法的参数提供了对客户端请求、路由、被约束片段的名称、从 URL 中提取的片段变量以及请求是检查传入还是传出 URL 的访问权限（我将在第 16 章中解释传出 URL）。

在示例中，我使用`routeKey`参数从`values`参数中获取应用了约束的片段变量的值，将其转换为小写字符串，并检查它是否与静态`Days`字段中定义的某一天匹配。代码清单 15-32 使用独立技术将新约束应用于示例路由。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
using Microsoft.AspNetCore.Routing;
using UrlsAndRoutes.Infrastructure;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(name: "MyRoute",
template: "{controller}/{action}/{id?}",
defaults: new { controller = "Home", action = "Index" },
constraints: new { id = new WeekDayConstraint() });
});
}
}
}
代码清单 15-32.
在 UrlsAndRoutes 文件夹的 Startup.cs 文件中应用自定义约束
```

此路由仅当`id`片段不存在（例如`/Customer/List`）或匹配约束类中定义的某一天（例如`/Customer/List/Fri`）时，才会匹配 URL。

### 定义内联自定义约束

设置自定义约束以便可以内联使用，需要额外的配置步骤，如代码清单 15-33 所示。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
using Microsoft.AspNetCore.Routing;
using UrlsAndRoutes.Infrastructure;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.Configure(options =>
options.ConstraintMap.Add("weekday", typeof(WeekDayConstraint)));
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(name: "MyRoute",
template: "{controller=Home}/{action=Index}/{id:weekday?}");
});
}
}
}
代码清单 15-33.
在 UrlsAndRoutes 文件夹的 Startup.cs 文件中内联使用自定义约束
```



在`ConfigureService`方法中，我配置了`RouteOptions`对象，该对象控制路由系统的某些行为。`ConstraintMap`属性返回用于将内联约束名称映射到提供约束逻辑的`IRouteConstraint`实现类的字典。我向字典添加了一个新映射，以便可以将`WeekDayConstraint`类内联引用为`weekday`，如下所示：

```
...
template: "{controller=Home}/{action=Index}/{id:weekday?}",
...
```

约束的效果相同，但设置映射允许自定义类内联使用。

## 使用属性路由

本章到目前为止的所有示例都是使用一种称为基于约定的路由的技术定义的。MVC 还支持一种称为属性路由的技术，其中路由通过直接应用于控制器类的 C#属性来定义。在接下来的部分中，我将向您展示如何使用属性创建和配置路由，这些路由可以与前面示例中显示的基于约定的路由自由混合。

### 准备属性路由

当您在`Startup.cs`文件中调用`UseMvc`方法时，属性路由即被启用。MVC 会检查应用程序中的控制器类，找到任何具有路由属性的类，并为它们创建路由。

在本节中，我将示例应用程序恢复为“了解默认路由配置”侧边栏中描述的默认路由配置，如清单 15-34 所示。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
using Microsoft.AspNetCore.Routing;
using UrlsAndRoutes.Infrastructure;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.Configure(options =>
options.ConstraintMap.Add("weekday", typeof(WeekDayConstraint)));
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
清单 15-34. 在 UrlsAndRoutes 文件夹的 Startup.cs 文件中使用默认路由配置
```

默认路由将使用以下模式匹配 URL：

```
{controller}/{action}/{id?}
```

### 应用属性路由

`Route`属性用于为单个控制器和操作指定路由。在清单 15-35 中，我将`Route`属性应用于`CustomerController`类。

```
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Models;
namespace UrlsAndRoutes.Controllers {
public class CustomerController : Controller {
[Route("myroute")]
public ViewResult Index() => View("Result",
new Result {
Controller = nameof(CustomerController),
Action = nameof(Index)
});
public ViewResult List(string id) {
Result r = new Result {
Controller = nameof(HomeController),
Action = nameof(List),
};
r.Data["id"] = id ?? "";
r.Data["catchall"] = RouteData.Values["catchall"];
return View("Result", r);
}
}
}
清单 15-35. 在 Controllers 文件夹的 CustomerController.cs 文件中应用 Route 属性
```

`Route`属性通过为其应用到的操作方法或控制器定义路由来工作。在清单中，我将该属性应用于`Index`操作方法，并指定`myroute`作为应使用的路由。其效果是更改了用于访问`Customer`控制器定义的操作方法的路由集，如表 15-9 所述。

表 15-9. Customer 控制器的路由

| 路由 | 描述 |
| --- | --- |
| `myroute` | 匹配`/myroute`并路由到`Customer`控制器的`Index`操作方法。 |
| `{controller}/{action}/{id?}` | 匹配`/Customer/List/{id}`（可选）并路由到`List`操作方法。 |



## 路由系统高级特性

`/Customer/List`  
此 URL 目标指向`List`操作方法，依赖于`Startup.cs`文件中的默认路由。

`/myroute`  
此 URL 目标指向`Index`操作方法。

有两个重要点需要注意。第一点是，当你使用`Route`特性时，你为配置该特性提供的值用于定义完整路由，因此`myroute`成为到达`Index`操作方法的完整 URL。第二点需要注意的是，使用`Route`特性会阻止使用默认路由配置，因此无法再通过`/Customer/Index`URL 到达`Index`操作方法。

### 更改操作方法的名称

为单个操作方法定义唯一路由在大多数应用中并不实用，但`Route`特性也可以更灵活地使用。在清单 15-36 中，我在路由中使用了特殊的`[controller]`标记来引用控制器并设置路由的基础部分。

> **提示**  
> 你也可以使用`ActionName`特性更改操作的名称，我在第 31 章中对此进行了描述。

```csharp
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Models;
namespace UrlsAndRoutes.Controllers {
    public class CustomerController : Controller {
        [Route("[controller]/MyAction")]
        public ViewResult Index() => View("Result",
            new Result {
                Controller = nameof(CustomerController),
                Action = nameof(Index)
            });
        public ViewResult List(string id) {
            Result r = new Result {
                Controller = nameof(HomeController),
                Action = nameof(List),
            };
            r.Data["id"] = id ?? "";
            r.Data["catchall"] = RouteData.Values["catchall"];
            return View("Result", r);
        }
    }
}
```
*清单 15-36：在 Controllers 文件夹的 CustomerController.cs 文件中重命名操作*

在`Route`特性的参数中使用`[controller]`标记类似于使用`nameof`表达式，允许在不硬编码类名的情况下指定控制器的路由。表 15-10 描述了清单 15-36 中特性的效果。

**表 15-10：Customer 控制器的路由**

| 路由 | 描述 |
|------|------|
| `/Customer/List` | 此 URL 目标指向`List`操作方法。 |
| `/Customer/MyAction` | 此 URL 目标指向`Index`操作方法。 |

### 创建更复杂的路由

`Route`特性也可以应用于控制器类，从而定义路由的结构，如清单 15-37 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Models;
namespace UrlsAndRoutes.Controllers {
    [Route("app/[controller]/actions/[action]/{id?}")]
    public class CustomerController : Controller {
        public ViewResult Index() => View("Result",
            new Result {
                Controller = nameof(CustomerController),
                Action = nameof(Index)
            });
        public ViewResult List(string id) {
            Result r = new Result {
                Controller = nameof(HomeController),
                Action = nameof(List),
            };
            r.Data["id"] = id ?? "";
            r.Data["catchall"] = RouteData.Values["catchall"];
            return View("Result", r);
        }
    }
}
```
*清单 15-37：在 Controllers 文件夹的 CustomerController.cs 文件中应用 Route 特性*

此路由混合了静态段和变量段，并使用`[controller]`和`[action]`标记来引用控制器类和操作方法的名称。表 15-11 显示了该路由的效果。

**表 15-11：Customer 控制器的路由**

| 路由 | 描述 |
|------|------|
| `app/customer/actions/index` | 此 URL 目标指向`Index`操作方法。 |
| `app/customer/actions/index/myid` | 此 URL 目标指向`Index`操作方法，可选`id`段设置为`myid`。 |
| `app/customer/actions/list` | 此 URL 目标指向`List`操作方法。 |
| `app/customer/actions/list/myid` | 此 URL 目标指向`List`操作方法，可选`id`段设置为`myid`。 |

### 应用路由约束

使用特性定义的路由可以像在`Startup.cs`文件中定义的路由一样进行约束，使用与基于约定的路由相同的内联技术。在清单 15-38 中，我将本章前面创建的自定义约束应用于使用`Route`特性定义的可选`id`段。

```csharp
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Models;
namespace UrlsAndRoutes.Controllers {
    [Route("app/[controller]/actions/[action]/{id:weekday?}")]
    public class CustomerController : Controller {
        public ViewResult Index() => View("Result",
            new Result {
                Controller = nameof(CustomerController),
                Action = nameof(Index)
            });
        public ViewResult List(string id) {
            Result r = new Result {
                Controller = nameof(HomeController),
                Action = nameof(List),
            };
            r.Data["id"] = id ?? "";
            r.Data["catchall"] = RouteData.Values["catchall"];
            return View("Result", r);
        }
    }
}
```
*清单 15-38：在 Controllers 文件夹的 CustomerController.cs 文件中约束路由*

你可以使用表 15-8 中描述的所有约束，或者如清单所示，使用已向`RouteOptions`服务注册的自定义约束。可以通过将多个约束链接在一起并用冒号分隔来应用它们。

## 总结

在本章中，我深入探讨了路由系统。你已经了解了如何通过约定或特性定义路由。你已经了解了如何匹配和处理传入的 URL，以及如何通过更改 URL 段的匹配方式、使用默认值和可选段来自定义路由。我还向你展示了如何使用内置约束和自定义约束类来约束路由，以缩小它们匹配的请求范围。

在下一章中，我将向你展示如何从视图中的路由生成传出 URL，以及如何使用区域功能，该功能依赖于路由系统，可用于管理大型复杂的 MVC 应用程序。

