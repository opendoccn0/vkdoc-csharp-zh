# 环境感知

ASP.NET Core 应用程序对其执行环境的感知包括主机环境变量和文件位置，这些信息通过实现 `IHostEnvironment` 接口的 `IWebHostEnvironment` 实例来获取。表 31-3 展示了通过这些接口可用的属性。

**表 31-3.** `IWebHostEnvironment` 属性

| 属性 | 提供的功能 |
|---|---|
| `ApplicationName` | 获取或设置应用程序的名称。默认为入口程序集的名称。 |
| `ContentRootPath` | 获取或设置包含应用程序内容文件的目录的绝对路径。 |
| `ContentRootFileProvider` | 获取或设置指向 `ContentRootPath` 的 `IFileProvider`。 |
| `EnvironmentName` | 获取或设置环境的名称。设置为 `ASPNETCORE_ENVIRONMENT` 环境变量的值。 |
| `WebRootFileProvider` | 获取或设置指向 `WebRootPath` 的 `IFileProvider`。 |
| `WebRootPath` | 获取或设置包含可供 Web 服务的应用程序内容文件的目录的绝对路径。 |

除了访问相关文件路径外，`IWebHostEnvironment` 还用于确定运行时环境。

## 确定运行时环境

ASP.NET Core 会自动读取名为 `ASPNETCORE_ENVIRONMENT` 的环境变量的值来设置运行时环境。如果未设置 `ASPNETCORE_ENVIRONMENT` 变量，ASP.NET Core 会将其值设置为 `Production`。设置的值可通过 `IWebHostEnvironment` 上的 `EnvironmentName` 属性访问。

在开发 ASP.NET Core 应用程序时，通常使用 `launchSettings.json` 文件或命令行来设置此变量。下游环境（如预发布环境、生产环境等）通常使用标准的操作系统环境变量。

你可以自由使用任何名称作为环境名称，或者使用 `Environments` 静态类提供的三个名称。

```csharp
public static class Environments
{
    public static readonly string Development = "Development";
    public static readonly string Staging = "Staging";
    public static readonly string Production = "Production";
}
```

`HostEnvironmentEnvExtensions` 类提供了 `IHostEnvironment` 上的扩展方法，用于处理环境名称属性。表 31-4 列出了可用的便捷方法。

**表 31-4.** `HostEnvironmentEnvExtensions` 方法

| 方法 | 提供的功能 |
|---|---|
| `IsProduction` | 如果环境变量设置为 `Production`（不区分大小写），则返回 `true` |
| `IsStaging` | 如果环境变量设置为 `Staging`（不区分大小写），则返回 `true` |
| `IsDevelopment` | 如果环境变量设置为 `Development`（不区分大小写），则返回 `true` |
| `IsEnvironment` | 如果环境变量与传递给方法的字符串匹配（不区分大小写），则返回 `true` |

以下是使用环境设置的一些示例：
- 确定加载哪些配置文件
- 设置调试、错误和日志记录选项
- 加载特定于环境的 JavaScript 和 CSS 文件

检查 `AutoLot.Mvc` 项目中的 `Program.cs` 文件。在文件末尾附近，会检查环境以确定是否应使用标准异常处理程序和 HSTS（HTTP 严格传输安全协议）：

```csharp
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Home/Error");
    app.UseHsts();
}
```

将此代码块更新为翻转逻辑：

```csharp
if (app.Environment.IsDevelopment())
{
}
else
{
    app.UseExceptionHandler("/Home/Error");
    app.UseHsts();
}
```

接下来，当应用程序在开发环境中运行时，将开发人员异常页面添加到管道中。这提供了调试详细信息，如堆栈跟踪、详细的异常信息等。标准异常处理程序会呈现一个简单的错误页面。

```csharp
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
}
else
{
    app.UseExceptionHandler("/Home/Error");
    app.UseHsts();
}
```

将 `AutoLot.Web` 项目中的代码块更新为以下内容（注意基于 Razor 页面的应用程序中错误处理程序的路由不同）：

```csharp
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
}
else
{
    app.UseExceptionHandler("/Error");
    app.UseHsts();
}
```

`AutoLot.Api` 项目略有不同。它会检查开发环境，如果正在开发环境中运行，则将 Swagger 和 SwaggerUI 添加到管道中。对于此应用程序，我们将把 Swagger 代码移出 `if` 块，使其始终可用（保留 `if` 块，因为本章后面会用到它）：

```csharp
if (app.Environment.IsDevelopment())
{
    //稍后将在此处放置更多代码
}
app.UseSwagger();
app.UseSwaggerUI();
```

由于 RESTful 服务没有关联的用户界面，因此不需要开发人员异常页面。Swagger 将在下一章中深入介绍。

> **注意：** Swagger 页面是否在开发环境之外可用是一个业务决策。我们将 Swagger 代码移到所有环境中运行，以便在您阅读本书时 Swagger 页面始终可用。Swagger 将在下一章中深入介绍。

在本书中构建 ASP.NET Core 应用程序时，您将看到更多环境感知的用途。

## `WebApplicationBuilder` 和 `WebApplication`

与经典的 ASP.NET MVC 或 ASP.NET Web API 应用程序不同，ASP.NET Core 应用程序是 .NET 控制台应用程序，它们创建并配置一个 `WebApplication`，它是 `IHost` 的一个实例。`IHost` 的创建和配置使应用程序能够监听和响应 HTTP 请求。

ASP.NET Core 6 MVC、Razor 和服务应用程序的默认模板是最小化的。随着您逐步学习 ASP.NET Core 章节，这些文件将被添加内容。

> **注意：** 在 .NET 6 和 C# 10 之前，`WebHost` 是在 `Program.cs` 文件的 `Main()` 方法中创建的，并在 `Startup.cs` 文件中为应用程序进行配置。随着 .NET 6 和 C# 10 的发布，ASP.NET Core 模板在 `Program.cs` 文件中使用顶级语句进行创建和配置，并且没有 `Startup.cs` 文件。

### 使用 RESTful 服务的 `Program.cs` 文件

打开 `AutoLot.Api` 应用程序中的 `Program.cs` 类，并检查其内容，如下所示供参考：

# ASP.NET Core 应用程序配置与启动

```csharp
var builder = WebApplication.CreateBuilder(args);

// 向容器添加服务。
builder.Services.AddControllers();

// 了解有关配置 Swagger/OpenAPI 的更多信息，请访问 https://aka.ms/aspnetcore/swashbuckle
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

// 配置 HTTP 请求管道。
if (app.Environment.IsDevelopment())
{
    //稍后将在此处放置更多代码
}

app.UseSwagger();
app.UseSwaggerUI();

app.UseHttpsRedirection();
app.UseAuthorization();

app.MapControllers();

app.Run();
```

如果您是从旧版本的 ASP.NET Core 迁移过来的，那么上述代码原本分布在 `Program.cs` 文件和 `Startup.cs` 文件中。在 ASP.NET Core 6 中，这些文件被合并到 `Program.cs` 文件中的顶级语句中。调用 `builder.Build()` 之前的代码原本包含在 `Program.cs` 文件和 `Startup.cs` 文件的 `ConfigureServices()` 方法中，负责创建 `WebApplicationBuilder` 并在依赖注入容器中注册服务。包含 `builder.Build()` 调用以及文件中其余代码的部分原本包含在 `Configure()` 方法中，负责配置 HTTP 管道。

`CreateBuilder()` 方法将最典型的应用程序设置压缩到一个方法调用中。

`WebApplication.CreateBuilder(args)` 配置应用程序（使用环境变量和 `appsettings` JSON 文件），配置默认日志记录提供程序，并设置依赖注入容器。返回的 `WebApplicationBuilder` 用于注册服务、添加额外配置信息、日志记录支持等。

接下来的一组方法将必要的基础服务添加到依赖注入容器中，用于构建 RESTful 服务。`AddControllers()` 方法添加了对使用控制器和操作方法（action methods）的支持，`AddEndpointsApiExplorer()` 方法提供关于 API 的信息（并被 Swagger 使用），`AddSwaggerGen()` 创建基本的 OpenAPI 支持。

> **注意**：将服务添加到依赖注入容器时，请确保使用注释 `// Add services to the container.` 将它们添加到顶层语句中。它们必须在调用 `builder.Build()` 方法之前添加。

`builder.Build()` 方法生成 `WebApplication` 并设置下一组方法调用来配置 HTTP 管道。`Environment` 部分之前已讨论过。接下来的一组调用确保所有请求使用 HTTPS，启用授权中间件，并将控制器映射到其端点。最后，`Run()` 方法启动应用程序，使一切准备就绪以接收 Web 请求并响应它们。

## 使用 MVC 样式应用程序的 `Program.cs` 文件

打开 `AutoLot.Mvc` 应用程序中的 `Program.cs` 类，并检查其内容，此处为参考展示（与 `AutoLot.Api` 应用程序文件的差异以粗体显示）：

```csharp
var builder = WebApplication.CreateBuilder(args);

// Add services to the container.
builder.Services.AddControllersWithViews();

var app = builder.Build();

// Configure the HTTP request pipeline.
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
}
else
{
    app.UseExceptionHandler("/Home/Error");
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.UseAuthorization();
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");

app.Run();
```

第一个区别是对 `AddControllersWithViews()` 的调用。ASP.NET Core RESTful 服务使用与 MVC 样式应用程序相同的控制器/操作方法模式，只是没有视图。这为应用程序添加了对视图的支持。Swagger 和 API Explorer 的调用被省略，因为它们由 API 服务使用。

下一个区别是当应用程序不在开发环境中运行时，调用 `UseExceptionHandler()`。这是一个用户友好的异常处理程序，显示简单信息（且无技术调试数据）。随后是 `UseHsts()` 方法，它启用 HTTP 严格传输安全（HSTS），防止用户在连接后切换回 HTTP。它还阻止用户点击关于无效证书的警告。

对 `UseStaticFiles()` 的调用允许静态内容（图像、JavaScript 文件、CSS 文件等）通过应用程序呈现。此调用不在 API 样式的应用程序中，因为它们通常不需要呈现静态内容。最后的更改添加了端点路由支持以及应用程序的默认路由。

## 使用 Razor Pages 的 `Program.cs` 文件

打开 `AutoLot.Web` 应用程序中的 `Program.cs` 类，并检查其内容，此处为参考展示（与 `AutoLot.Mvc` 应用程序的差异以粗体显示）：

```csharp
var builder = WebApplication.CreateBuilder(args);

// Add services to the container.
builder.Services.AddRazorPages();

var app = builder.Build();

// Configure the HTTP request pipeline.
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
}
else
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
```