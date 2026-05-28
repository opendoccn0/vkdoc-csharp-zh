# 6. 使用 ASP.NET Core 构建 RESTful 服务

现在你已经完成了 SpyStore 电子商务网站的数据访问层，是时候创建公开数据操作的 RESTful 服务了。该服务将作为本书其余部分使用的所有 UI 框架的后端，并使用 ASP.NET Core 构建。

## 介绍 ASP.NET Core RESTful 服务

ASP.NET MVC 框架几乎立即开始流行，微软随 ASP.NET MVC 4 和 Visual Studio 2012 发布了 ASP.NET Web API。ASP.NET Web API 2 随 Visual Studio 2013 发布，随后在 Visual Studio 2013 Update 1 中将框架更新到版本 2.2。

ASP.NET Web API 从一开始就被设计为用于构建 RESTful（表述性状态转移）服务的基于服务的框架。它基于 MVC 框架减去“V”（视图），并针对创建无头服务进行了优化。这些服务可以被任何技术调用，而不仅仅是微软旗下的技术。对 Web API 服务的调用基于核心 HTTP 动词（Get、Put、Post、Delete），通过统一资源标识符（URI）进行，例如：

```
http://www.mysite.com:33826/api/category
```

如果这看起来像一个 URL（统一资源定位符），那是因为它确实是！URL 只是一个指向网络上物理资源的 URI。

对 Web API 的调用在特定主机（本例中为 `www.mysite.com`）上使用 HTTP（超文本传输协议）方案，在特定端口（上例中为 33826）上，后跟路径（`api/category`）以及可选的查询和片段（本例中未显示）。Web API 调用还可以在消息正文中包含文本，正如你将在本章后面看到的那样。如上一章所述，ASP.NET Core 将 Web API 和 MVC 统一到一个框架中。

### 注意

调用的默认端口是 HTTP 的 80 端口和 HTTPS 的 443 端口。

是时候深入研究代码并构建服务了。

## 添加额外的 NuGet 包

该服务需要几个 NuGet 包，包括 AutoMapper、Newtonsoft.Json 和 Swashbuckle（用于 Swagger 支持）。在解决方案目录中打开命令提示符，并输入以下命令（最后两个命令在此文本中换行，但在命令提示符中需要位于同一行）：

```
dotnet add SpyStore.Service package AutoMapper
dotnet add SpyStore.Service package Newtonsoft.Json
dotnet add SpyStore.Service package Swashbuckle.AspNetCore.Annotations
dotnet add SpyStore.Service package Swashbuckle.AspNetCore.Swagger
dotnet add SpyStore.Service package Swashbuckle.AspNetCore.SwaggerGen
dotnet add SpyStore.Service package Swashbuckle.AspNetCore.SwaggerUI
dotnet add SpyStore.Service package Microsoft.VisualStudio.Azure.Containers.Tools.Targets -v 1.7.9
dotnet add SpyStore.Service package Microsoft.VisualStudio.Web.CodeGeneration.Design -v 2.1.2
```

`Azure Containers` 包是 Docker 支持所必需的（本章后面会介绍），而 `CodeGeneration` 包用于支持 Swagger 和 Swashbuckle（本章后面也会介绍）。

## Startup.cs 文件

`Startup` 类配置应用程序将如何处理 HTTP 请求和响应，启动配置系统，并设置依赖注入容器。类名可以是任何名称，只要与 `WebHostBuilder` 配置中的 `UseStartup<T>` 行匹配即可，但惯例是将类命名为 `Startup.cs`。

将以下 `using` 语句添加到类的顶部：

```
using System.IO;
using System.Reflection;
using SpyStore.Dal.EfStructures;
using SpyStore.Dal.Initialization;
using Newtonsoft.Json;
using Newtonsoft.Json.Serialization;
using Microsoft.EntityFrameworkCore;
using SpyStore.Dal.Repos;
using SpyStore.Dal.Repos.Interfaces;
using Swashbuckle.AspNetCore.Swagger;
```

### 更新构造函数

除了接受 `IConfiguration` 的实例外，构造函数还可以接受 `IHostingEnvironment` 的实例。使用该参数更新构造函数，并向类中添加一个私有变量来保存该实例，如清单 6-1 所示。

```
private readonly IHostingEnvironment _env;
public Startup(IConfiguration configuration, IHostingEnvironment env)
{
_env = env;
Configuration = configuration;
}
```

清单 6-1
更新后的构造函数和私有变量

### 更新 Configure 方法

`Configure` 方法用于设置应用程序以响应 HTTP 请求。基础模板设置了开发人员异常页面并添加了 MVC。第一步是在环境设置为 Development 时添加数据库初始化代码。

找到检查环境的 `if` 语句，并将其更新为与清单 6-2 一致（更改部分以粗体显示）。

```
if (env.IsDevelopment())
{
app.UseDeveloperExceptionPage();
using (var serviceScope =
app
.ApplicationServices
.GetRequiredService()
.CreateScope())
{
var context =
serviceScope.ServiceProvider.GetRequiredService();
SampleDataInitializer.InitializeData(context);
}
}
```

清单 6-2
添加数据库初始化代码

`using` 语句创建了一个 IOC 容器实例；然后，下一行使用该容器获取 `StoreContext` 的实例。最后一行初始化数据库和数据。

下一步是向应用程序添加 Swagger 支持并设置 Swagger 端点。还需要添加对静态文件的支持，否则 Swagger 文件将无法渲染。要添加的代码（位于上一段代码之后、`app.UseMvc` 之前）如清单 6-3 所示。

```
app.UseSwagger();
app.UseSwaggerUI(c =>
{
c.SwaggerEndpoint("/swagger/v1/swagger.json","SpyStore Service v1");
});
app.UseStaticFiles();
```

清单 6-3
添加 Swagger 和对静态文件的支持

需要添加到 `Configure` 方法中的最后一段代码是跨域请求（CORS）支持。本书后面使用的 JavaScript 框架需要此功能。有关 CORS 支持的更多信息，请参考此处的文档文章：[`https://docs.microsoft.com/en-us/aspnet/core/security/cors`](https://docs.microsoft.com/en-us/aspnet/core/security/cors)。

在 `app.UseMvc` 行之前添加以下代码：

```
app.UseCors("AllowAll");  // 必须放在 UseMvc 之前
```

### ConfigureServices 方法

`ConfigureServices` 方法用于配置应用程序所需的任何服务，并将它们插入到依赖注入容器中。

#### 配置 MVC

默认模板只有一行，它将 MVC 添加到服务集合中并设置兼容版本：

# 配置 ASP.NET Core 服务

```csharp
public void ConfigureServices(IServiceCollection services)
{
    Services
        .AddMvc()
        .SetCompatibilityVersion(CompatibilityVersion.Version_2_1);
}
```

兼容版本允许应用程序选择加入或退出框架后续次要版本中可能引入的潜在破坏性更改。`AddMvc` 调用将 MVC 子系统添加到容器中，例如对授权、CORS、Razor 视图引擎等的支持。

### 注意
MVC 服务有一个精简版本，仅添加创建服务应用程序所需的服务。此版本（`app.AddMvcCore`）不添加对 MVC 应用程序视图部分的支持。但是，SwaggerUI 需要完整的 MVC 支持；因此必须使用完整版本（`app.AddMvc`）。

## 配置 JSON 格式

早期版本的 ASP.NET Web API（以及 ASP.NET Core 的早期版本）返回的 JSON 使用首字母大写（称为 *Pascal 命名法*）。当 .NET Core 和 ASP.NET Core 正式发布（RTM）时，ASP.NET Core 将响应格式更改为首字母小写（称为 *camel 命名法*）。例如，这是 ASP.NET Core RTM 版本返回的 JSON：

```json
[{"categoryName":"Communications","products":[],"id":0,"timeStamp":"AAAAAAABaBA="}]
```

要恢复为 Pascal 命名法，需要为 `MvcCore` 服务配置一个 `JsonFormatter`。在调用 `AddMvc` 之后添加清单 6-4 中所示的代码。

```
services.AddMvcCore().AddJsonFormatters(j =>
{
    j.ContractResolver = new DefaultContractResolver();
    j.Formatting = Formatting.Indented;
});
```

> **清单 6-4**
> 添加 Swagger 和对静态文件的支持

`DefaultContractResolver` 格式化程序将结果的大小写恢复为 Pascal 命名法。第二行向输出添加缩进。使用更新后的格式化程序，同一个服务调用将返回以下结果：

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

## 配置 CORS

下一步是配置 CORS。在 `AddMvcCore` 方法调用之后添加清单 6-5 中所示的代码。

```
// http://docs.asp.net/en/latest/security/cors.html
services.AddCors(options =>
{
    options.AddPolicy("AllowAll", builder =>
    {
        builder
            .AllowAnyHeader()
            .AllowAnyMethod()
            .AllowAnyOrigin()
            .AllowCredentials();
    });
});
```

> **清单 6-5**
> 添加 CORS 支持

### 注意
上述配置将允许来自任何来源的任何请求。这适用于演示目的，但生产应用程序需要更具体。

## 配置 EF Core

EF Core 也使用 `IServiceCollection` 进行配置。在调用 `AddCors` 之后添加清单 6-6 中所示的代码。

```
// 注意：此处未禁用混合模式运行
services.AddDbContextPool(
    options => options.UseSqlServer(
        Configuration.GetConnectionString("SpyStore")));
```

> **清单 6-6**
> 添加 `SpyStoreContext`

`AddDbContextPool` 调用将 `StoreContext` 添加到 DI 框架中，并将 `DbContextOptions` 实例以及通过配置框架检索到的连接字符串传递给构造函数。应用程序配置将在本章后面介绍。

### 注意
清单 6-6 中输入的选项未将混合模式执行配置为抛出异常。通常，让应用程序变慢比抛出异常更可取。集成测试中使用的 `StoreContext` 实例将被配置为抛出异常。

### 将连接字符串添加到配置文件

`SpyStoreContext` 连接字符串在 `appsettings.{environment}.json` 文件中设置。这将配置应用程序根据目标机器上的 `ASPNETCORE_ENVIRONMENT` 变量使用正确的连接字符串，从而无需更改代码或对配置文件进行 msbuild 处理（这在 ASP.NET MVC 中很常见）。将 `appsettings.development.json` 文件更新为清单 6-7 中所示的代码（调整连接字符串以匹配您之前在本书中使用的连接字符串）。

```
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "System": "Information",
      "Microsoft": "Information"
    }
  },
  "ConnectionStrings": {
    "SpyStore": "Server=.,5433;Database=SpyStore21;User ID=sa;Password=P@ssw0rd;MultipleActiveResultSets=true;"
  }
}
```

> **清单 6-7**
> 更新后的 `appsettings.development.json` 文件

## 将存储库添加到依赖注入容器

下一段代码会将所有数据访问库存储库添加到 DI 容器中。在配置 Entity Framework Core 的调用之后添加清单 6-8 中所示的代码。

```
services.AddScoped();
services.AddScoped();
services.AddScoped();
services.AddScoped();
services.AddScoped();
services.AddScoped();
```

> **清单 6-8**
> 将存储库添加到 DI 容器

## 添加 SwaggerGen

最后一段代码将 SwaggerGen 添加到 DI 容器中，并配置了此应用程序的选项。将清单 6-9 中的代码添加到 `ConfigureServices` 方法的末尾（更新许可证文件的端口以匹配你的端口）。

```
services.AddSwaggerGen(c =>
{
    c.SwaggerDoc("v1",
        new Info
        {
            Title = "SpyStore Service",
            Version = "v1",
            Description = "Service to support the SpyStore sample eCommerce site",
            TermsOfService = "None",
            License = new License
            {
                Name = "Freeware",
                //Url = "https://en.wikipedia.org/wiki/Freeware"
                Url = "http://localhost:23741/LICENSE.txt"
            }
        });
    var xmlFile = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
    var xmlPath = Path.Combine(AppContext.BaseDirectory,xmlFile);
    c.IncludeXmlComments(xmlPath);
});
```

> **清单 6-9**
> 添加并配置 SwaggerGen

### 添加 XML 文档文件

SwaggerGen 配置的最后一部分引用了一个描述所有方法的 XML 文档。默认情况下不会生成此文档，必须在项目文件中启用。编辑 `SpyStore.Service.csproj` 文件，并将 `GenerateDocumentationFile` 节点添加到主 `PropertyGroup` 中，如清单 6-10 所示。

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>netcoreapp2.1</TargetFramework>
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
    <NoWarn>$(NoWarn);1591</NoWarn>
  </PropertyGroup>
</Project>
```

> **清单 6-10**
> 在生成时添加 XML 文档文件

### 更新 Launchsettings.json 文件

当前的 `launchsettings.json` 文件会启动浏览器访问默认模板中唯一的控制器/操作组合。为了在应用程序启动时始终加载 Swagger 页面，请在 IIS 和 Kestrel 配置文件中将 `api/values` 替换为 `swagger`。同时，确保 IIS 和 Kestrel 之间的 `applicationUrl` 端口匹配，如清单 6-11 所示。

```json
{
  "$schema": "http://json.schemastore.org/launchsettings.json",
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:23741",
      "sslPort": 0
    }
  },
  "profiles": {
    "IIS Express": {
      "commandName": "IISExpress",
      "launchBrowser": true,
      "launchUrl": "swagger",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "SpyStore.Service": {
      "commandName": "Project",
      "launchBrowser": true,
      "launchUrl": "swagger",
      "applicationUrl": "http://localhost:23741",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
清单 6-11
将启动 URL 更改为 Swagger
```

### 添加许可证文件

`SwaggerGen` 配置中的许可证部分引用了一个许可证文件。在 `SpyStore.Service` 项目的 `wwwroot` 文件夹中添加一个名为 `License.txt` 的新文本文件。可下载代码中包含了一个示例许可证文件；作为参考，你可以使用以下文本：

```
Freeware License, some rights reserved
Copyright (c) 2019 Philip Japikse, Kevin Grossnicklaus, and Ben Dewey
Permission is hereby granted, free of charge, to anyone obtaining a copy
of this software and associated documentation files (the "Software"),
to work with the Software within the limits of freeware distribution and fair use. This includes the rights to use, copy, and modify the Software for personal use. Users are also allowed and encouraged to submit corrections and modifications to the Software for the benefit of other users.
```

## 运行应用程序

现在启动类已更新，运行应用程序以查看 Swagger 文档的实际效果。在与 `SpyStore.Service.csproj` 文件相同的目录中键入 `dotnet run`（或在 Visual Studio 中按 `F5`）。如果你使用 Kestrel 运行（`dotnet run` 或在 Visual Studio 中选择 `SpyStore.Service` 配置文件），控制台窗口将显示所有正在执行的 EF Core 命令，以使用示例数据填充数据库。窗口完成后，使用 URL `http://localhost:23741/swagger/index.html` 导航到 Swagger 页面。（Visual Studio 将为你启动浏览器。）

### 注意

如果你使用 Docker 作为数据库，请确保 `docker` 容器已启动并正在运行：

`docker pull mcr.microsoft.com/mssql/server:2017-latest`

`docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=P@ssw0rd" -e "MSSQL_PID=Express" -p 5433:1433 --name SpyStore21 -d mcr.microsoft.com/mssql/server:2017-latest.`

Swagger 页面显示了站点中的所有端点（目前只有默认的 `Values` 控制器和操作方法），如图 6-1 所示。

![../images/416920_2_En_6_Chapter/416920_2_En_6_Fig1_HTML.jpg](img/416920_2_En_6_Fig1_HTML.jpg)

图 6-1

Swagger 文档页面

基础文档可以通过 XML 注释进行扩充。这将在本章后面部分介绍。

## 异常过滤器

当 Web API 应用程序中发生异常时，不会向用户显示错误页面。事实上，用户很少是个人，而是另一个应用程序。与其仅仅返回 HTTP 500（服务器错误代码），不如在返回的 JSON 中发送附加信息，以便调用应用程序能够做出适当的反应。虽然将所有操作方法包装在 `try-catch` 块中相当简单，但这样做会导致大量重复代码。

幸运的是，有更好的方法。ASP.NET Core 允许创建过滤器，这些过滤器可以在管道的特定阶段之前或之后运行，或者在发生未处理的异常时运行。过滤器可以全局应用，也可以在控制器级别或操作级别应用。对于此应用程序，你将构建一个异常过滤器，以返回格式化的 JSON（以及 HTTP 500），如果站点在调试模式下运行，则还包括堆栈跟踪。

### 注意

过滤器是 ASP.NET Core 的一个极其强大的功能。在本章中，我们只研究异常过滤器，但还可以创建更多过滤器，这些过滤器在构建 ASP.NET Core 应用程序时可以节省大量时间。有关过滤器的完整信息，请参阅此处的文档：[`https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/filters`](https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/filters)。

### 创建 SpyStoreExceptionFilter

在 `SpyStore.Service` 项目中新建一个名为 `Filters` 的目录。在此文件夹中添加一个名为 `SpyStoreExceptionFilter.cs` 的新类。在类顶部添加以下 `using` 语句：

```csharp
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using Microsoft.EntityFrameworkCore;
using SpyStore.Dal.Exceptions;
```

将类改为公共类，并继承自 `ExceptionFilterAttribute`，如清单 6-12 所示。

```csharp
public class SpyStoreExceptionFilter : ExceptionFilterAttribute
{
public void OnException(ExceptionContext context)
{
throw new NotImplementedException();
}
}
清单 6-12
创建异常过滤器
```

与 ASP.NET Core 中大多数具有前后事件处理程序的过滤器不同，异常过滤器只有一个处理程序——`OnException`（或 `OnExceptionAsync`）。此处理程序有一个参数 `ExceptionContext`。该参数提供了对 `ActionContext` 以及所抛出异常的访问。

过滤器也参与依赖注入，允许在代码中访问容器中的任何项。在此示例中，我们需要将 `IHostingEnvironment` 的实例注入到过滤器中，以帮助优化错误处理。如果环境是 `Development`，则响应还应包含堆栈跟踪。添加一个类级变量来保存开发环境指示器，并添加一个构造函数，如清单 6-13 所示。

# 异常过滤器的使用

```csharp
private readonly IHostingEnvironment _hostingEnvironment;
public SpyStoreExceptionFilter(IHostingEnvironment hostingEnvironment)
{
    _hostingEnvironment = hostingEnvironment;
}
```

清单 6-13 注入 `IHostingEnvironment`

`OnException` 事件处理程序中的代码通过（自定义或系统）异常检查异常类型，并构建适当的响应。如果环境是 `Development`，则在消息中包含堆栈跟踪。流程非常直接：确定发生的异常类型，构建一个动态对象以包含要发送给调用请求的值，并返回适当的 `IActionResult`。`BadRequestObjectResult` 和 `ObjectResult` 都会将匿名对象转换为 JSON 作为 HTTP 响应的一部分。执行此操作的代码如清单 6-14 所示。

```csharp
public override void OnException(ExceptionContext context)
{
    bool isDevelopment = _hostingEnvironment.IsDevelopment();
    var ex = context.Exception;
    string stackTrace =
        (isDevelopment) ? context.Exception.StackTrace : string.Empty;
    string message = ex.Message;
    string error = string.Empty;
    IActionResult actionResult;
    switch (ex)
    {
        case SpyStoreInvalidQuantityException iqe:
            //返回 400 状态码
            error = "无效数量请求。";
            actionResult = new BadRequestObjectResult(new
                { Error = error, Message = message, StackTrace = stackTrace });
            break;
        case DbUpdateConcurrencyException ce:
            //返回 400 状态码
            error = "并发问题。";
            actionResult = new BadRequestObjectResult(new
                { Error = error, Message = message, StackTrace = stackTrace });
            break;
        case SpyStoreInvalidProductException ipe:
            //返回 400 状态码
            error = "无效产品 ID。";
            actionResult = new BadRequestObjectResult(new
                { Error = error, Message = message, StackTrace = stackTrace });
            break;
        case SpyStoreInvalidCustomerException ice:
            //返回 400 状态码
            error = "无效客户 ID。";
            actionResult = new BadRequestObjectResult(new
                { Error = error, Message = message, StackTrace = stackTrace });
            break;
        default:
            error = "一般错误。";
            actionResult = new ObjectResult(new
                { Error = error, Message = message, StackTrace = stackTrace })
                { StatusCode = 500 };
            break;
    }
    //context.ExceptionHandled = true;
    context.Result = actionResult;
}
```

清单 6-14 实现 `OnException` 处理程序

如果你希望异常过滤器吞掉异常并将响应设置为 200（例如，记录错误但不将其返回给客户端），请在设置 `Result` 之前添加以下代码行：

```csharp
context.ExceptionHandled = true;
```

### 为所有操作添加异常过滤器

如前所述，过滤器可以全局设置、在控制器级别设置或在单个操作上设置。异常过滤器通常全局设置，接下来你将进行此操作。打开 `Startup.cs` 并在文件顶部添加以下 `using` 语句：

```csharp
using SpyStore.Service.Filters;
```

接下来，导航到 `ConfigureServices` 方法。将 `AddMvcCore` 行更改为清单 6-15 所示的代码。

```csharp
services.AddMvcCore(
    config =>config.Filters.Add(new SpyStoreExceptionFilter(_env)))
    .AddJsonFormatters(j =>
    {
        j.ContractResolver = new DefaultContractResolver();
        j.Formatting = Formatting.Indented;
    });
```

清单 6-15 全局添加异常过滤器

这将为应用程序中的所有操作设置 `SpyStoreExceptionFilter`。

### 测试异常过滤器

要测试异常过滤器，请打开 `ValuesController.cs` 文件，并将 `Get(int id)` 操作更新为清单 6-16 所示的代码。

```csharp
[HttpGet("{id}")]
public ActionResult Get(int id)
{
    throw new Exception("测试异常");
    return "value";
}
```

清单 6-16 全局添加异常过滤器

运行应用程序并导航到 `http://localhost:23741/api/values/1`（你的端口可能不同）。浏览器中显示的结果应与以下内容匹配：

```json
{
    "Error": "一般错误。",
    "Message": "测试异常",
    "StackTrace": "   at SpyStore.Service.Controllers.ValuesController.Get(Int32 id) in C:\\GitHub\\Books\\Responsive\\SecondEdition\\Code\\Chapter6\\SpyStore.Service\\Controllers\\ValuesController.cs:line 24\r\n   at lambda_method(Closure , Object , Object[] )\r\n   at Microsoft.Extensions.Internal.ObjectMethodExecutor.Execute(Object target, Object[] parameters)\r\n   at Microsoft.AspNetCore.Mvc.Internal.ActionMethodExecutor.SyncObjectResultExecutor.Execute(IActionResultTypeMapper mapper, ObjectMethodExecutor executor, Object controller, Object[] arguments)\r\n   at Microsoft.AspNetCore.Mvc.Internal.ControllerActionInvoker.InvokeActionMethodAsync()\r\n   at Microsoft.AspNetCore.Mvc.Internal.ControllerActionInvoker.InvokeNextActionFilterAsync()\r\n   at Microsoft.AspNetCore.Mvc.Internal.ControllerActionInvoker.Rethrow(ActionExecutedContext context)\r\n   at Microsoft.AspNetCore.Mvc.Internal.ControllerActionInvoker.Next(State& next, Scope& scope, Object& state, Boolean& isCompleted)\r\n   at Microsoft.AspNetCore.Mvc.Internal.ControllerActionInvoker.InvokeInnerFilterAsync()\r\n   at Microsoft.AspNetCore.Mvc.Internal.ResourceInvoker.InvokeNextExceptionFilterAsync()"
}
```

或者，可以使用 Swagger 页面测试该 URI。点击 URI 将其展开，然后点击“试用”，如图 6-2 所示。

![../images/416920_2_En_6_Chapter/416920_2_En_6_Fig2_HTML.jpg](img/416920_2_En_6_Fig2_HTML.jpg)

图 6-2

使用 Swagger 测试端点

在 `Id` 字段中输入一个数字，然后点击“执行”。Swagger 会显示调用的 URI 以及响应，如图 6-3 所示。

![../images/416920_2_En_6_Chapter/416920_2_En_6_Fig3_HTML.jpg](img/416920_2_En_6_Fig3_HTML.jpg)

图 6-3

执行测试

## ApiController 特性

ASP.NET Core 2.1 中新增了 `ApiController` 特性，当与 `ControllerBase` 类结合使用时，它提供了 REST 特定的约定和行为。这些约定和行为将在以下小节中概述。

### 特性路由要求

使用 `ApiController` 特性时，控制器必须使用特性路由。

### 自动 400 响应

如果模型绑定出现问题，操作将自动返回 HTTP 400（错误请求）响应代码。这消除了编写以下代码的需要：

```
if (!ModelState.IsValid)
{
    return BadRequest(ModelState);
}
```

此行为可以通过在 `Startup.cs` 类的 `ConfigureServices` 方法中进行配置来禁用：

```
services.AddMvc()
.SetCompatibilityVersion(CompatibilityVersion.Version_2_2)
.ConfigureApiBehaviorOptions(options =>
{
    options.SuppressModelStateInvalidFilter = true;
});
```

### 绑定源参数推断

模型绑定引擎将根据表 6-1 中列出的约定推断值的检索位置。

表 6-1

绑定源推断约定

| 源 | 绑定的参数 |
| --- | --- |
| `FromBody` | 为复杂类型推断。只能存在一个 `FromBody` 参数，否则将引发异常。`IFormCollection` 和 `CancellationToken` 除外。 |
| `FromForm` | 为类型为 `IFormFile` 和 `IFormFileCollection` 的操作参数推断。当参数标记有 `FromForm` 时，会推断出 `multipart/form-data` 内容类型。 |
| `FromRoute` | 为任何与路由令牌名称匹配的参数名称推断 |
| `FromQuery` | 为任何其他操作参数推断 |

此行为可以通过在 `Startup.cs` 类的 `ConfigureServices` 方法中进行配置来禁用：

```
services.AddMvc()
.SetCompatibilityVersion(CompatibilityVersion.Version_2_2)
.ConfigureApiBehaviorOptions(options =>
{
    options.SuppressInferBindingSourcesForParameters= true;
});
```

## 使用 RESTful 服务的控制器操作

如上一章所述，操作返回一个 `IActionResult`（对于异步操作，返回 `Task<IActionResult>`）。除了 `ControllerBase` 中返回特定 HTTP 状态码的辅助方法外，`Action` 方法还可以将内容作为格式化响应返回。

### 格式化响应结果

有几种方法可以从 `Action` 方法返回 JSON 格式的内容。它们都会产生相同的响应，差异主要在于风格。清单 6-17 中显示的每个示例方法都返回 HTTP 200 状态码和以下 JSON：

```
public ActionResult<IEnumerable<string>> Get()
{
    return new string[] { "value1", "value2" };
}
public IActionResult Get1()
{
    return Ok(new string[] { "value1", "value2" });
}
public string[] Get2()
{
    return new string[] { "value1", "value2" };
}
public IActionResult Get3()
{
    return new JsonResult(new string[] { "value1", "value2" });
}
```

清单 6-17

以 JSON 格式返回内容

```
[
    "value1",
    "value2"
]
```

这种灵活性是 ASP.NET Core 和 MVC 框架的内置功能。

## 构建控制器

现在基础工作已经完成，是时候构建组成服务的控制器了。SpyStore 服务中的大多数控制器通过 HTTP `Get` 命令提供只读数据。`ShoppingCartRecordController` 除了提供关于购物车的只读数据外，还包含读写操作的示例。

### 类别控制器

要添加的第一个控制器是 `CategoryController`。在 `SpyStore.Service` 的 `Controllers` 目录中创建一个名为 `CategoryController.cs` 的新类。将以下 `using` 语句添加到文件顶部：

```
using System.Collections.Generic;
using System.Linq;
using Microsoft.AspNetCore.Mvc;
using SpyStore.Dal.Repos.Interfaces;
using SpyStore.Models.Entities;
```

将类设为 `public` 并继承自 `ControllerBase`。添加 `ApiController` 属性和值为 `"api/[controller]"` 的 `Route` 属性。`CategoryController` 有三个操作方法。其中两个需要 `CategoryRepo` 的实例，第三个需要 `ProductRepo` 类的实例。`CategoryRepo` 将通过构造函数注入到类中，而 `ProductRepo` 将直接注入到需要它的操作方法中。为 `CategoryRepo` 添加一个私有变量，并添加一个构造函数来接收该实例。所有这些更改如清单 6-18 所示。

```
[Route("api/[controller]")]
[ApiController]
public class CategoryController : ControllerBase
{
    private readonly ICategoryRepo _repo;
    public CategoryController(ICategoryRepo repo)
    {
        _repo = repo;
    }
}
```

清单 6-18

初始的 `CategoryController`

要创建的第一个方法返回数据库中的所有类别。它有一个命名路由，该路由不扩展控制器的路由（但为其分配了一个名称），生成 JSON，并将返回 HTTP 200（Ok）或 HTTP 500（错误）。该方法如清单 6-19 所示。

```
[HttpGet(Name="GetAllCategories")]
[Produces("application/json")]
[ProducesResponseType(200)]
[ProducesResponseType(500)]
public ActionResult<IEnumerable<Category>> Get()
{
    IEnumerable<Category> categories = _repo.GetAll().ToList();
    return Ok(categories);
}
```

清单 6-19

获取所有类别

下一个 `Get` 方法根据路由参数值返回单个类别。`HttpGet` 属性扩展了控制器路由并提供了一个路由名称。该方法将返回 HTTP 200（Ok）、HTTP 404（未找到）或 HTTP 500（错误）。该方法如清单 6-20 所示。

```
[HttpGet("{id}",Name = "GetCategory")]
[Produces("application/json")]
[ProducesResponseType(200)]
[ProducesResponseType(404)]
[ProducesResponseType(500)]
public ActionResult<Category> Get(int id)
{
    Category item = _repo.Find(id);
    if (item == null)
    {
        return NotFound();
    }
    return Ok(item);
}
```

清单 6-20

获取一个类别

最后一个方法检索特定类别的所有产品。`ProductRepo` 通过方法注入注入，这需要 `[FromServices]` 属性。其余代码与前面的代码类似。将清单 6-21 中显示的代码添加到类中。

# 清单 6-21
获取一个类别的所有产品

```csharp
[HttpGet("{categoryId}/products", Name="GetCategoryProducts")]
[Produces("application/json")]
[ProducesResponseType(200)]
[ProducesResponseType(500)]
public ActionResult> GetProductsForCategory(
[FromServices] IProductRepo productRepo, int categoryId)
=> productRepo.GetProductsForCategory(categoryId).ToList();
```

该路由向控制器路由添加了一个变量和一个字面量，并返回特定 `Category Id` 的所有产品及其类别信息。

## 客户控制器

`CustomerController` 提供两个 API 方法，一个返回所有客户记录，另一个按 `Id` 获取特定 `Customer`。添加一个名为 `CustomerController.cs` 的新类，并更新 `using` 语句以匹配以下内容：

```csharp
using System.Collections.Generic;
using System.Linq;
using Microsoft.AspNetCore.Mvc;
using SpyStore.Dal.Repos.Interfaces;
using SpyStore.Models.Entities;
```

此控制器中的方法与 `CategoryController` 中的方法类似。更新 `CustomerController` 以匹配清单 6-22。

```csharp
[Route("api/[controller]")]
[ApiController]
public class CustomerController : ControllerBase
{
    private readonly ICustomerRepo _repo;
    public CustomerController(ICustomerRepo repo)
    {
        _repo = repo;
    }
    [HttpGet(Name = "GetAllCustomers")]
    [Produces("application/json")]
    [ProducesResponseType(200)]
    [ProducesResponseType(500)]
    public ActionResult> Get()
    => Ok(_repo.GetAll().ToList());

    [HttpGet("{id}", Name = "GetCustomer")]
    [Produces("application/json")]
    [ProducesResponseType(200)]
    [ProducesResponseType(404)]
    [ProducesResponseType(500)]
    public ActionResult Get(int id)
    {
        var item = _repo.Find(id);
        if (item == null)
        {
            return NotFound();
        }
        return Ok(item);
    }
}
```

**清单 6-22**
客户控制器

## OrderDetails 控制器

`OrderDetailsController` 提供了一个 API 方法，用于获取包含所有订单明细记录的订单。新建一个名为 `OrderDetailsController.cs` 的类，并将 `using` 语句更新为以下内容：

```csharp
using Microsoft.AspNetCore.Mvc;
using SpyStore.Dal.Repos.Interfaces;
using SpyStore.Models.ViewModels;
```

此控制器中的方法与之前控制器中的方法类似。将 `OrderDetailsController` 更新为与清单 6-23 一致。

```csharp
[Route("api/[controller]")]
[ApiController]
public class OrderDetailsController : ControllerBase
{
    private readonly IOrderRepo _repo;
    public OrderDetailsController(IOrderRepo repo)
    {
        _repo = repo;
    }
    [HttpGet("{orderId}", Name = "GetOrderDetails")]
    [Produces("application/json")]
    [ProducesResponseType(200)]
    [ProducesResponseType(404)]
    [ProducesResponseType(500)]
    public IActionResult GetOrderWithDetailsForCustomer(int orderId)
    {
        OrderWithDetailsAndProductInfo orderWithDetails =
            _repo.GetOneWithDetails(orderId);
        return orderWithDetails == null
            ? (IActionResult) NotFound()
            : new ObjectResult(orderWithDetails);
    }
}
```

**清单 6-23**
OrderDetails 控制器

## Orders 控制器

`OrdersController` 提供了一个方法，用于获取客户的完整订单历史记录。新建一个名为 `OrdersController.cs` 的类，并将 `using` 语句更新为以下内容：

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
using SpyStore.Dal.Repos.Interfaces;
using SpyStore.Models.Entities;
```

`OrderRepo` 利用了一个查询过滤器，因此必须根据通过路由传递给方法的客户 ID 来设置 `Context.CustomerId` 属性。执行此操作的代码行已加粗显示。其余代码与之前的示例一致。将 `OrderController` 更新为与清单 6-24 一致。

```csharp
[Route("api/[controller]")]
[ApiController]
public class OrdersController : ControllerBase
{
    private readonly IOrderRepo _repo;
    public OrdersController(IOrderRepo repo)
    {
        _repo = repo;
    }
    [HttpGet("{customerId}", Name = "GetOrderHistory")]
    [Produces("application/json")]
    [ProducesResponseType(200)]
    [ProducesResponseType(404)]
    [ProducesResponseType(500)]
    public IActionResult GetOrderHistory(int customerId)
    {
        _repo.Context.CustomerId = customerId;
        IList orderWithTotals = _repo.GetOrderHistory();
        return orderWithTotals == null
            ? (IActionResult) NotFound()
            : new ObjectResult(orderWithTotals);
    }
}
```

**清单 6-24**
OrderDetails 控制器

## Product 控制器

`ProductController` 有两个操作方法，一个返回单个产品的所有详细信息，另一个返回所有特色产品。新建一个名为 `ProductController.cs` 的类，并将 `using` 语句更新为以下内容：

```csharp
using System.Collections.Generic;
using System.Linq;
using Microsoft.AspNetCore.Mvc;
using SpyStore.Dal.Repos.Interfaces;
using SpyStore.Models.Entities;
```

将类更新为清单 6-25 中所示的代码。


### ProductController

以下代码展示了`ProductController`的完整实现：

```csharp
[Route("api/[controller]")]
[ApiController]
public class ProductController : ControllerBase
{
    private readonly IProductRepo _repo;
    public ProductController(IProductRepo repo)
    {
        _repo = repo;
    }
    [HttpGet("{id}", Name = "GetProduct")]
    [Produces("application/json")]
    [ProducesResponseType(200)]
    [ProducesResponseType(404)]
    [ProducesResponseType(500)]
    public ActionResult Get(int id)
    {
        Product item = _repo.GetOneWithCategoryName(id);
        if (item == null)
        {
            return NotFound();
        }
        return Ok(item);
    }
    [HttpGet("featured", Name = "GetFeaturedProducts")]
    [Produces("application/json")]
    [ProducesResponseType(200)]
    [ProducesResponseType(500)]
    public ActionResult> GetFeatured()
        => Ok(_repo.GetFeaturedWithCategoryName().ToList());
}
```
清单 6-25
Product 控制器

### SearchController

`SearchController`有一个方法，用于返回所有与搜索字符串匹配的产品。新建一个名为`SearchController.cs`的类，并将`using`语句更新为以下内容：

```csharp
using System.Collections.Generic;
using System.Linq;
using Microsoft.AspNetCore.Mvc;
using SpyStore.Dal.Repos.Interfaces;
using SpyStore.Models.Entities;
```

将类更新为清单 6-26 中所示的代码。

```csharp
[Route("api/[controller]")]
[ApiController]
public class SearchController : ControllerBase
{
    private readonly IProductRepo _repo;
    public SearchController(IProductRepo repo)
    {
        _repo = repo;
    }
    [HttpGet("{searchString}", Name = "SearchProducts")]
    [Produces("application/json")]
    [ProducesResponseType(200)]
    [ProducesResponseType(204)]
    [ProducesResponseType(500)]
    public ActionResult> Search(string searchString)
    {
        var results = _repo.Search(searchString).ToList();
        if (results.Count == 0)
        {
            return NoContent();
        }
        return results;
    }
}
```
清单 6-26
SearchController

`Search`方法使用了数据访问方法中创建的一个视图模型，并通过路由`/api/search/{searchString}`调用，如下例所示：

`http://localhost:8477/api/search/persuade%20anyone.`

### ShoppingCartController

接下来要添加的控制器是`ShoppingCartController`。大部分代码与之前的控制器非常相似，但有一个例外，即应用程序的第一个`HttpPost`方法。除`HttpPost`方法外的整个控制器如清单 6-27 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using SpyStore.Dal.Repos.Interfaces;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
namespace SpyStore.Service.Controllers
{
    [Route("api/[controller]/{customerId}")]
    [ApiController]
    public class ShoppingCartController : ControllerBase
    {
        private readonly IShoppingCartRepo _repo;
        public ShoppingCartController(IShoppingCartRepo repo)
        {
            _repo = repo;
        }
        [HttpGet(Name = "GetShoppingCart")]
        [Produces("application/json")]
        [ProducesResponseType(200)]
        [ProducesResponseType(204)]
        [ProducesResponseType(500)]
        public ActionResult GetShoppingCart(
            int customerId)
            => _repo.GetShoppingCartRecordsWithCustomer(customerId);
    }
}
```
清单 6-27
ShoppingCartController

`Purchase`操作方法调用`repo`来执行购买流程。如果成功，则返回Http 201 (Created)状态码以及订单的URI。将清单 6-28 中所示的代码添加到`ShoppingCartController`中。

```csharp
[HttpPost("buy", Name = "Purchase")]
[ProducesResponseType(201)]
[ProducesResponseType(500)]
public IActionResult Purchase(int customerId, Customer customer)
{
    if (customer == null || customer.Id != customerId || !ModelState.IsValid)
    {
        return BadRequest();
    }
    int orderId;
    orderId = _repo.Purchase(customerId);
    //Location: http://localhost:8477/api/OrderDetails/1
    return CreatedAtRoute("GetOrderDetails",
        routeValues: new { orderId = orderId}, null);
}
```
清单 6-28
Purchase 操作方法

### ShoppingCartRecordController

最后一个需要添加的控制器是示例应用程序的核心，即`ShoppingCartRecordController`。该控制器包含购物车的所有CRUD操作。在`Controllers`目录中创建一个名为`ShoppingCartController.cs`的新类。将命名空间更新为以下内容：

```csharp
using System;
using Microsoft.AspNetCore.Mvc;
using SpyStore.Dal.Repos.Interfaces;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
```

该控制器需要将`IShoppingCartRepo`的实例注入到构造函数中，并添加标准的`Route`和`ApiController`特性。控制器框架如代码清单 6-29 所示。

```csharp
[Route("api/[controller]")]
[ApiController]
public class ShoppingCartRecordController : ControllerBase
{
    private readonly IShoppingCartRepo _repo;
    public ShoppingCartRecordController(IShoppingCartRepo repo)
    {
        _repo = repo;
    }
}
```
代码清单 6-29
ShoppingCartRecordController 基础代码


`GetShoppingCartRecord` 操作方法根据记录的 `Id` 从购物车中返回单条记录，并且为其分配了一个路由名称。`GetShoppingCartRecord` 方法如代码清单 6-30 所示。

```csharp
[HttpGet("{recordId}",Name = "GetShoppingCartRecord")] [Produces("application/json")]
[ProducesResponseType(200)]
[ProducesResponseType(404)]
[ProducesResponseType(500)]
public ActionResult GetShoppingCartRecord(
int recordId)
{
CartRecordWithProductInfo cartRecordWithProductInfo =
_repo.GetShoppingCartRecord(recordId);
return cartRecordWithProductInfo ??
(ActionResult) NotFound();
}
```
`代码清单 6-30 GetShoppingCartRecord 操作方法`

`AddShoppingCartRecord` 方法在购物车中创建一条新记录，用 HTTP 术语来说就是 `post`。数据访问库会检查特定客户和产品是否已存在条目，如果存在，则会将此方法中的数量添加到购物车中已有的数量中。如果不存在匹配的记录，则会添加一条新记录。该方法如代码清单 6-31 所示。

```csharp
[HttpPost("{customerId}",Name = "AddCartRecord")] [ProducesResponseType(201)]
[ProducesResponseType(400)]
[ProducesResponseType(500)]
public ActionResult AddShoppingCartRecord(
int customerId, ShoppingCartRecord record)
{
if (record == null || customerId != record.CustomerId
|| !ModelState.IsValid)
{
return BadRequest();
}
record.DateCreated = DateTime.Now;
record.CustomerId = customerId;
_repo.Context.CustomerId = customerId;
_repo.Add(record);
//Location: http://localhost:8477/api/ShoppingCartRecord/1 (201)
CreatedAtRouteResult createdAtRouteResult =
CreatedAtRoute("GetShoppingCart",
new {controller = "ShoppingCart", customerId = customerId },
null);
return createdAtRouteResult;
}
```
`代码清单 6-31 AddShoppingCartRecord 操作方法`

在 ASP.NET Core 2.1+ 中，对 `ModelState` 的检查是不必要的，但为了可读性，我将其保留。如果记录成功添加，HTTP 返回码将设置为 201，并将新记录的 URI 位置添加到响应头中。

### 注意

此控制器展示了使用细粒度特性路由的一个好处。无需在控制器级别添加单个 `{id}` 令牌，每个操作方法都会向路由添加一个命名得当的参数。

`UpdateShoppingCartRecord` 操作方法响应 HTTP Put 请求，更新现有的购物车记录。`CustomerId` 属性在 `StoreContext` 上设置，供全局查询过滤器使用。代码如代码清单 6-32 所示。

将以下代码添加到控制器中：

```csharp
[HttpPut("{recordId}", Name = "UpdateCartRecord")]
public ActionResult UpdateShoppingCartRecord(
int recordId, ShoppingCartRecord item)
{
if (item == null || item.Id != recordId || !ModelState.IsValid)
{
return BadRequest();
}
item.DateCreated = DateTime.Now;
_repo.Context.CustomerId = item.CustomerId;
_repo.Update(item);
//Location: http://localhost:8477/api/ShoppingCart/0 (201)
return CreatedAtRoute("GetShoppingCartRecord",
new {controller = "ShoppingCartRecord", recordId = item. Id},
null);
}
```
`代码清单 6-32 UpdateShoppingCartRecord 操作方法`

最后一个操作是 `DeleteCartRecord` 操作方法。HTTP 1.1 规范允许在 `HttpDelete` 中包含正文，因此该方法接收 `ShoppingCartRecord` 的值，特别是 `TimeStamp` 和 `Id`。`CustomerId` 属性在 `StoreContext` 上设置，供全局查询过滤器使用。将代码清单 6-33 中的代码添加到控制器中。

```csharp
[HttpDelete("{recordId}",Name = "DeleteCartRecord")]
//HTTP 1.1 规范允许在 delete 语句中包含正文
public IActionResult DeleteCartRecord(int recordId, ShoppingCartRecord item)
{
if (recordId != item.Id)
{
return NotFound();
}
_repo.Context.CustomerId = item.CustomerId;
_repo.Delete(item);
return NoContent();
}
```
`代码清单 6-33 DeleteCartRecord 操作方法`

至此，SpyStore 服务就完成了。接下来的两节将介绍 Swagger 和 Docker。

## 扩展 Swagger 文档

Swagger 中间件和 `SwaggerDoc` 提供了大量关于所使用服务的信息。这些信息是通过对代码进行静态分析收集的。此类信息的一个示例如图 6-4 所示，即 `CategoryController` 的 `HttpGet` 方法。

![../images/416920_2_En_6_Chapter/416920_2_En_6_Fig4_HTML.jpg](img/416920_2_En_6_Fig4_HTML.jpg)
图 6-4 使用 Swagger 生成的默认信息

可以通过使用 C# XML 注释（也称为三斜杠注释）来添加额外信息。示例注释如代码清单 6-34 所示。

```csharp
/// <summary>
/// 获取所有类别。
/// </summary>
/// <returns>
/// 所有类别的列表
/// </returns>
/// <param name="categories">返回类别。</param>
/// <remarks> 当仓库中出现错误时返回。 </remarks>
[HttpGet(Name="GetAllCategories")]
[Produces("application/json")]
[ProducesResponseType(200)]
[ProducesResponseType(500)]
public ActionResult> Get()
{
IEnumerable categories = _repo.GetAll().ToList();
return Ok(categories);
}
```
`代码清单 6-34 添加到 Category Get 操作方法中的 XML 注释`

添加注释后，Swagger 页面会更新，如图 6-5 中突出显示的部分所示。

![../images/416920_2_En_6_Chapter/416920_2_En_6_Fig5_HTML.jpg](img/416920_2_En_6_Fig5_HTML.jpg)
图 6-5 使用 Swagger 更新后的信息

### 注意

由于篇幅限制，剩余的 XML 注释留给读者您来完成。示例代码已完整注释，供您参考。

## Docker 支持与编排

本书到目前为止开发的所有代码都在您的本地机器上执行。即使您为数据库选择了 Docker 选项，代码仍然在本地运行。借助 .NET Core 应用程序在（几乎）任何平台上运行的能力，部署到 Docker 变得非常简单。在本节中，`SpyStore.Service` 将被迁移到 Docker，并添加 Docker Compose 编排来协调 SQL Server Docker 镜像和应用程序 Docker 镜像。

### 将 Docker 添加到 SpyStore.Service

#### 注意

如果您尚未安装 Docker，现在需要安装才能继续学习后续章节。Docker Desktop Community Edition 可免费使用，并可从 [`www.docker.com/get-started`](https://www.docker.com/get-started) 为您的操作系统安装。在安装和配置 Docker 时，请确保选择 Linux 容器（而不是 Windows 容器）。

.NET Core 应用程序与 Docker 的集成始于一个名为 `Dockerfile` 的文件中包含的一系列命令。这些文件指示 Docker 使用哪些基础镜像来构建特定于应用程序的镜像，将源代码复制到镜像中，还原 NuGet 包，并构建、部署和运行应用程序。

Docker 文件可以手动创建，也可以通过 `Visual Studio` 创建。要使用 `Visual Studio` 为现有项目添加 Docker 支持，请右键单击该项目，然后选择“添加” ➤ “Docker 支持”。选择目标操作系统（Linux），`Dockerfile` 便会添加到项目中。在 `SpyStore.Service` 项目中执行这些命令后，将创建如代码清单 6-35 所示的 `Dockerfile` 文件。

```
FROM mcr.microsoft.com/dotnet/core/aspnet:2.1-stretch-slim AS base
WORKDIR /app
EXPOSE 80
FROM mcr.microsoft.com/dotnet/core/sdk:2.1-stretch AS build
WORKDIR /src
COPY ["SpyStore.Service/SpyStore.Service.csproj", "SpyStore.Service/"]
COPY ["SpyStore.Dal/SpyStore.Dal.csproj", "SpyStore.Dal/"]
COPY ["SpyStore.Models/SpyStore.Models.csproj", "SpyStore.Models/"]
RUN dotnet restore "SpyStore.Service/SpyStore.Service.csproj"
COPY . .
WORKDIR "/src/SpyStore.Service"
RUN dotnet build "SpyStore.Service.csproj" -c Release -o /app
FROM build AS publish
RUN dotnet publish "SpyStore.Service.csproj" -c Release -o /app
FROM base AS final
WORKDIR /app
COPY --from=publish /app .
ENTRYPOINT ["dotnet", "SpyStore.Service.dll"]
```

代码清单 6-35 生成的 `Docker` 文件

该文件从 `ASP.NET Core` 和 `.NET Core SDK` 基础镜像构建镜像，将所有项目代码复制到镜像中，还原 `NuGet` 包，构建主项目，并发布服务。最后一组命令用于运行服务。

通过 `Visual Studio` 为 `ASP.NET Core` 项目添加 Docker 支持时，`launchSettings.json` 文件会更新，新增一个用于 Docker 的配置文件节。如果你使用的是允许远程连接的 `SQL Server` 完整实例，则在使用 Docker 配置文件时，应用程序应能正常运行。但是，如果你为数据库使用 Docker 或 `(localdb)`，则解决方案会因通信/网络问题而无法运行。如果你为数据库使用 `(localdb)`，`(localdb)` 不允许远程连接。如果你为数据库服务器使用 Docker，则必须在数据库容器和服务容器之间进行编排。

### 添加 Docker Compose 编排

编排允许对 Docker 容器的创建以及容器之间的通信进行排序。在此示例中，数据库容器必须在应用程序容器启动之前启动并运行（由于服务启动中的数据库初始化代码）。

要为解决方案添加编排支持，请右键单击 `SpyStore.Service` 项目，然后选择“添加” ➤ “容器编排支持”。选择 `Docker Compose` 并指定目标为 Linux。系统将提示你重命名现有的 `Dockerfile` 并创建一个新的 – 选择“是”。最后，系统将提示你覆盖 `.dockerignore` 文件。再次选择“是”。这将创建一个新项目（`docker-compose.dcproj`），其中包含 `docker-compose.yml` 和 `docker-compose.override.yml` 文件。

`docker-compose.yml` 文件（如代码清单 6-36 所示）基于 `SpyStore.Service` 项目中的 `dockerfile` 创建一个新的 docker 容器。`docker-compose.override.yml` 文件（代码清单 6-37）设置 `ASP.NET Core` 环境和端口。

```
version: '3.4'
services:
spystore.service:
environment:
- ASPNETCORE_ENVIRONMENT=Development
ports:
- "80"
```

代码清单 6-37 `Docker-Compose.Override.yml` 文件

```
version: '3.4'
services:
spystore.service:
image: ${DOCKER_REGISTRY-}spystoreservice
build:
context: .
dockerfile: SpyStore.Service/Dockerfile
```

代码清单 6-36 `Docker-Compose.yml` 文件

#### 添加 SQL Server 容器

`Visual Studio` 创建的 `Docker Compose` 文件仅包含 `ASP.NET Core` 应用程序的单个服务。要添加 `SQL Server` 数据库，请在 `docker-compose.yml` 文件中添加一个节点，该节点复制以下命令：

```
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=P@ssw0rd" -e "MSSQL_PID=Express" -p 5433:1433 --name SpyStore21 -d mcr.microsoft.com/mssql/server:2017-latest
```

将 docker-compose 文件更新为以下内容（如代码清单 6-38 所示）。这将命名服务，选择基础镜像，添加端口映射，并通过环境键节点传入所需参数。`spystore.service` 节点已更新，添加了要公开的特定端口以及对数据库镜像的依赖。本书后半部分将使用端口 55882。端口 23741 应与 `Startup.cs` 中用于 `SwaggerDoc` 许可证文件的端口匹配。

```
version: '3.4'
services:
db:
image: "mcr.microsoft.com/mssql/server:2017-latest"
ports:
- "5433:1433"
environment:
SA_PASSWORD: "P@ssw0rd"
ACCEPT_EULA: "Y"
MSSQL_PID: "Express"
spystore.service:
image: ${DOCKER_REGISTRY-}spystoreservice
ports:
- "55882:80"
- "23741:80"
build:
context: .
dockerfile: SpyStore.Service/Dockerfile
depends_on:
- db
```

代码清单 6-38 更新后的 `Docker-Compose.yml` 文件

需要对应用程序进行的最后一项更改是更新 `SpyStore.Service` 的连接字符串。打开 `appsettings.development.json`，并将 `SpyStore` 连接字符串更改为以下内容（全部在一行内）：

```
Server=db;Database=SpyStore21;User Id=sa;Password=P@ssw0rd;MultipleActiveResultSets=true
```

## 测试服务

SpyStore.Service.Tests 项目设置为为 `SpyStore.Service` 创建自动化测试。该项目引用 `SpyStore.Models` 项目以访问实体类，并引用 `SpyStore.Dal` 项目以在调用之间重置数据库。一个基类设置服务的 URI 并公开一个重置数据库的方法。

### 注意

运行测试时，请确保服务正在运行。要从命令行运行服务，请使用“docker-compose up”命令。如果你使用的是 Visual Studio，则必须从命令行启动它，因为你无法在调试 `SpyStore.Service` 的同时运行测试。或者，你可以通过按 `Ctrl-F5` 使用“开始执行（不调试）”菜单选项（位于“调试”菜单下）从 Visual Studio 运行服务。

### 创建 BaseTestClass

首先在项目中创建一个名为 `TestClasses` 的目录，然后在 `TestClasses` 目录下创建另一个名为 `Base` 的目录。在 `Base` 目录中，创建一个名为 `BaseTestClass.cs` 的新类。将以下 using 语句添加到类的顶部：

```csharp
using System;
using SpyStore.Dal.EfStructures;
using SpyStore.Dal.Initialization;
```

使该类成为抽象类，并实现 `IDisposable`，使 `Dispose` 方法成为虚拟方法，如下所示：

```csharp
public abstract class BaseTestClass:IDisposable
{
    public virtual void Dispose()
    {
    }
}
```

添加两个类级变量来保存服务的基础 URI（如果你没有完全按照本书代码操作，请确保更新为你的实现）以及另一个用于根地址的空字符串（这将在派生类中设置）：

```csharp
protected string ServiceAddress = "http://localhost:55882/";
protected string RootAddress = String.Empty;
```

最后，创建一个受保护的方法来重置数据库：

```csharp
protected void ResetTheDatabase()
{
    SampleDataInitializer.InitializeData(
        new StoreContextFactory().CreateDbContext(null));
}
```

这样就完成了测试将继承的基类。

### 创建 CustomerController 测试

在 `TestClasses` 目录中创建一个名为 `CustomerControllerTests.cs` 的新类。继承 `BaseTestClass`，并添加一个值为 "Service Testing" 的集合特性（如第 4 章所述）。在文件顶部添加以下 using 语句：

```csharp
using System.Collections.Generic;
using System.Net;
using System.Net.Http;
using Newtonsoft.Json;
using SpyStore.Models.Entities;
using SpyStore.Service.Tests.TestClasses.Base;
using Xunit;
```

在类的构造函数中，将 `RootAddress` 设置为 "ap/customer"，如清单 6-39 所示。

```csharp
[Collection("Service Testing")]
public class CustomerControllerTests : BaseTestClass
{
    public CustomerControllerTests()
    {
        RootAddress = "api/customer";
    }
}
```
*清单 6-39*
初始的 `CustomerControllerTests` 类

#### 创建获取所有客户的测试

第一个测试使用 `Customer` 端点获取系统中的所有客户（在我们的示例数据中只有一个）。创建一个名为 `ShouldGetAllCustomers` 的新异步测试。创建 `HttpClient` 类的新实例；调用 `GetAsync` 到根端点。测试调用是否成功，然后读取内容，将 JSON 内容反序列化为客户列表，并检查是否返回了一个客户。该测试如清单 6-40 所示。

```csharp
[Fact]
public async void ShouldGetAllCustomers()
{
    //获取所有客户：http://localhost:55882/api/customer
    using (var client = new HttpClient())
    {
        var response = await client.GetAsync($"{ServiceAddress}{RootAddress}");
        Assert.True(response.IsSuccessStatusCode);
        var jsonResponse = await response.Content.ReadAsStringAsync();
        var customers = JsonConvert.DeserializeObject<List<Customer>>(jsonResponse);
        Assert.Single(customers);
    }
}
```
*清单 6-40*
获取所有客户的测试

#### 创建获取单个客户的测试

第一个测试使用 `Customer` 端点获取系统中的所有客户（在我们的示例数据中只有一个）。创建一个名为 `ShouldGetAllCustomers` 的新异步测试。创建 `HttpClient` 类的新实例；调用 `GetAsync` 到根端点。测试调用是否成功，然后读取内容，将 JSON 内容反序列化为客户列表，并检查是否返回了一个客户。该测试如清单 6-41 所示。

```csharp
[Fact]
public async void ShouldGetOneCustomer()
{
    //获取单个客户：http://localhost:55882/api/customer/0
    using (var client = new HttpClient())
    {
        var response =
            await client.GetAsync($"{ServiceAddress}{RootAddress}/1");
        Assert.True(response.IsSuccessStatusCode);
        var jsonResponse = await response.Content.ReadAsStringAsync();
        var customer = JsonConvert.DeserializeObject<Customer>(jsonResponse);
        Assert.Equal("Super Spy",customer.FullName);
    }
}
```
*清单 6-41*
获取单个客户的测试

#### 创建错误客户测试

测试的一个重要组成部分是测试失败情况以及成功执行情况。虽然失败从未被计划，但当你公开一个 API 供使用时，你无法控制传入端点的内容。下一个测试确保用于获取客户的端点在路由中传入错误的客户 ID 时返回 HTTP 404（未找到）。主要变化是断言 `IsSuccessStatusCode` 值为 `false`，并且返回的状态码是 404。该测试如清单 6-42 所示。

```csharp
[Fact]
public async void ShouldFailIfBadCustomerId()
{
    //获取单个类别：http://localhost:55882/api/customer/1
    using (var client = new HttpClient())
    {
        var response =
            await client.GetAsync($"{ServiceAddress}{RootAddress}/2");
        Assert.False(response.IsSuccessStatusCode);
        Assert.Equal(HttpStatusCode.NotFound,response.StatusCode);
    }
}
```
*清单 6-42*
NotFound 测试

这些章节的篇幅有限，与 DAL 测试一样，本章的可下载 GitHub 仓库中还有更多（总共 40 个）针对该服务的测试。

## 总结

本章涵盖了作为本书其余部分介绍的 UI 框架后端的 RESTful 服务。你首先通过更新 `Startup.cs` 类来配置 Web 主机。这涉及添加和配置所需的服务，包括 Swagger、Cors、Entity Framework 和数据访问层。

接下来，你添加了一个异常过滤器，以正确处理代码中未捕获的任何异常。在放置好异常过滤器后，添加了所有控制器。Swagger 信息通过 XML 注释进行了扩展，以提供更详细的信息。

然后，将 Docker 和 Docker Compose 添加到项目中，使 `SpyStore.Service` 应用程序能够在 Docker 容器中运行。

最后，向项目添加了示例（集成）测试，以便对 `SpyStore.Service` 应用程序进行自动测试。

在下一章中，你将开始构建 SpyStore ASP.NET Core Web 应用程序。