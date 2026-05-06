# 第 31 章 ■ 深入探索 ASP.NET Core

**表 31-6.** 部分 `IOptions` 接口

| 接口 | 描述 |
| --- | --- |
| `IOptionsMonitor<T>` | 检索选项并支持以下功能：变更通知（通过 `OnChange`）、配置重载、命名选项（通过 `Get` 和 `CurrentValue`）以及选择性选项失效。 |
| `IOptionsMonitorCache<T>` | 缓存 `T` 的实例，支持完全/部分失效/重载。 |
| `IOptionsSnapshot<T>` | 每次请求时重新计算选项。 |
| `IOptionsFactory<T>` | 创建 `T` 的新实例。 |
| `IOptions<T>` | 根接口。不支持 `IOptionsMonitor<T>`。为向后兼容而保留。 |

### 使用选项模式

一个简单的示例是从配置中检索汽车经销商信息，用这些数据配置一个类，并将其注入到控制器的操作方法中以供显示。通过将信息放入设置文件中，无需重新部署站点即可自定义数据。



##### 排版后的文本

首先，将经销商信息添加到 `AutoLot.Mvc` 和 `AutoLot.Web` 项目的 `appsettings.json` 文件中：

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "DealerInfo": {
    "DealerName": "Skimedic's Used Cars",
    "City": "West Chester",
    "State": "Ohio"
  }
}
```

接下来，我们需要创建一个视图模型来保存经销商信息。在 `AutoLot.Services` 项目中创建一个名为 `ViewModels` 的新文件夹。在该文件夹中，添加一个名为 `DealerInfo.cs` 的新类。将类更新为以下内容：

```csharp
namespace AutoLot.Services.ViewModels;

public class DealerInfo
{
  public string DealerName { get; set; }
  public string City { get; set; }
  public string State { get; set; }
}
```

**注意：** 要配置的类必须具有公共的无参数构造函数，并且是非抽象的。属性会被绑定，但字段不会。可以在类属性上设置默认值。

接下来，将以下全局 using 语句添加到 `AutoLot.Mvc` 和 `AutoLot.Web` 的 `GlobalUsings.cs` 文件中：

```csharp
global using AutoLot.Services.ViewModels;
global using Microsoft.Extensions.Options;
```

`IServiceCollection` 的 `Configure<>()` 方法将配置文件的一个部分映射到特定类型。然后，可以使用选项模式将该类型注入到类和视图中。在 `AutoLot.Mvc` 和 `AutoLot.Web` 的 `Program.cs` 文件中，在用于配置存储库的行之后添加以下内容：

```csharp
builder.Services.Configure<DealerInfo>(builder.Configuration.GetSection(nameof(DealerInfo)));
```

现在 `DealerInfo` 已配置完毕，可以通过将 `IOptions` 接口之一注入到类构造函数、控制器操作方法或 Razor 页面处理程序方法来获取实例。请注意，注入的不是 `DealerInfo` 类的实例，而是 `IOptions<T>` 接口的实例。要获取已配置的实例，必须使用 `CurrentValue`（`IOptionsMonitor<T>`）或 `Value`（`IOptionsSnapshot<T>`）。以下示例使用方法注入将 `IOptionsMonitor<DealerInfo>` 的实例传递给 `AutoLot.Mvc` 项目中 `HomeController` 的 `Index` 方法，然后获取 `CurrentValue` 并将配置的 `DealerInfo` 类实例传递给视图（尽管视图目前尚未对其进行任何操作）。

```csharp
public IActionResult Index([FromServices] IOptionsMonitor<DealerInfo> dealerMonitor)
{
  var vm = dealerMonitor.CurrentValue;
  return View(vm);
}
```

以下示例复制了 `AutoLot.Web` 项目中 `Pages` 文件夹内 `Index` Razor 页面的过程。不是将实例传递给视图，而是将其分配给页面上的一个属性。通过将相同的注入添加到 `OnGet()` 方法来更新 `Index.cshtml.cs`：

```csharp
public DealerInfo DealerInfoInstance { get; set; }

public void OnGet([FromServices]IOptionsMonitor<DealerInfo> dealerOptions)
{
  DealerInfoInstance = dealerOptions.CurrentValue;
}
```

**注意：** 有关 ASP.NET Core 中选项模式的更多信息，请查阅文档：[`docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-6.0`](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options?view=aspnetcore-6.0)

## HTTP 客户端工厂

ASP.NET Core 2.1 引入了 `IHTTPClientFactory`，可用于创建和配置 `HttpClient` 实例。该工厂管理底层 `HttpClientMessageHandler` 实例的池化和生命周期，从而将这一复杂性从开发者那里抽象出来。它提供了四种使用机制：

- 基本用法
- 命名客户端
- 类型化客户端
- 生成的客户端

在探讨基本用法、命名客户端和类型化客户端之后，我们将构建 API 服务包装器，这些包装器将被本章前面构建的数据服务所使用。



##### 排版后的内容

**注意** 有关生成客户端的信息，请查阅文档：[`docs.microsoft.com/en-us/aspnet/core/fundamentals/http-requests?view=aspnetcore-6.0`](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/http-requests?view=aspnetcore-6.0)。

## 基本用法

基本用法是将 `IHttpClientFactory` 注册到服务集合中，然后使用注入的工厂实例来创建 `HttpClient` 实例。这种方法是一种便捷的方式，用于重构现有正在创建 `HttpClient` 实例的应用程序。要实现这种基本用法，请在 `Program.cs` 的顶层语句中添加以下代码行（实际上无需执行此操作，因为项目将使用类型化客户端）：`builder.Services.AddHttpClient();`

然后，在需要 `HttpClient` 的类中，将 `IHttpClientFactory` 注入到构造函数中，并调用 `CreateClient()`：

```csharp
namespace AutoLot.Services.DataServices.Api.Examples;

public class BasicUsageWithIHttpClientFactory
{
    private readonly IHttpClientFactory _clientFactory;

    public BasicUsageWithIHttpClientFactory(IHttpClientFactory clientFactory)
    {
        _clientFactory = clientFactory;
    }

    public async Task DoSomethingAsync()
    {
        var client = _clientFactory.CreateClient();
        //使用客户端执行一些有趣的操作
    }
}
```

## 命名客户端

当应用程序使用不同的 `HttpClient` 实例时，命名客户端非常有用，尤其是在它们配置不同的情况下。在注册 `IHttpClientFactory` 时，会提供一个名称以及该 `HttpClient` 使用的任何特定配置。要创建一个名为 `AutoLotApi` 的客户端，请在 `Program.cs` 的顶层语句中添加以下代码（实际上无需执行此操作，因为项目将使用类型化客户端）：

```csharp
using AutoLot.Services.DataServices.Api.Examples;

builder.Services.AddHttpClient(NamedUsageWithIHttpClientFactory.API_NAME, client =>
{
    //在此处添加任何配置
});
```

然后，在需要 `HttpClient` 的类中，将 `IHttpClientFactory` 注入到构造函数中，并调用 `CreateClient()`，传入要创建的客户端的名称。`AddHttpClient()` 调用中的配置将用于创建新实例：

```csharp
namespace AutoLot.Services.DataServices.Api.Examples;

public class NamedUsageWithIHttpClientFactory
{
    public const string API_NAME = "AutoLotApi";
    private readonly IHttpClientFactory _clientFactory;

    public NamedUsageWithIHttpClientFactory(IHttpClientFactory clientFactory)
    {
        _clientFactory = clientFactory;
    }

    public async Task DoSomethingAsync()
    {
        var client = _clientFactory.CreateClient(API_NAME);
        //使用客户端执行一些有趣的操作
    }
}
```

## 类型化客户端

类型化客户端是通过构造函数注入接受 `HttpClient` 实例的类。由于类型化客户端是一个类，它可以被添加到服务集合中并注入到其他类中，从而完全封装使用 `HttpClient` 的调用。例如，假设你有一个名为 `ApiServiceWrapper` 的类，它接收一个 `HttpClient` 并实现 `IApiServiceWrapper`，如下所示：

```csharp
namespace AutoLot.Services.DataServices.Api.Examples;

public interface IApiServiceWrapperExample
{
    //在此处放置有趣的方法
}

public class ApiServiceWrapperExample : IApiServiceWrapperExample
{
    protected readonly HttpClient Client;

    public ApiServiceWrapperExample(HttpClient client)
    {
        Client = client;
        //在此处进行通用客户端配置
    }

    //在此处实现有趣的方法
}
```

有了接口和类之后，可以按如下方式将它们添加到服务集合中：

```csharp
builder.Services.AddHttpClient<IApiServiceWrapperExample, ApiServiceWrapperExample>();
```

将 `IApiServiceWrapper` 接口注入到需要调用 API 的类中，并使用该类实例上的方法调用 API。这种模式将 `HttpClient` 完全从调用代码中抽象出来：

```csharp
namespace AutoLot.Services.DataServices.Api.Examples;
```


```csharp
public class TypedUsageWithIHttpClientFactory
{
    private readonly IApiServiceWrapperExample _serviceWrapper;

    public TypedUsageWithIHttpClientFactory(IApiServiceWrapperExample serviceWrapper)
    {
        _serviceWrapper = serviceWrapper;
    }

    public async Task DoSomethingAsync()
    {
        //使用服务包装器执行一些有趣的操作
    }
}
```

除了类构造函数中的配置选项外，对 `AddHttpClient()` 的调用也可以配置客户端：

```csharp
builder.Services.AddHttpClient<IApiServiceWrapperExample, ApiServiceWrapperExample>(client =>
{
    //在此处进行配置
});
```

## AutoLot API 服务包装器

AutoLot API 服务包装器使用类型化基础客户端和特定实体的类型化客户端来封装对 `AutoLot.Api` 项目的所有调用。`AutoLot.Mvc` 和 `AutoLot.Web` 项目都将通过本章前面搭建并在本节末尾完成的数据服务类来使用该服务包装器。`AutoLot.Api` 项目将在下一章完成。

## 更新应用程序配置

`AutoLot.Api` 应用程序端点将根据环境而变化。例如，在您的工作站上进行开发时，基础 URI 是 `https://localhost:5011`。在您的集成环境中，URI 可能是 `https://mytestserver.com`。环境感知将与更新后的配置系统结合使用，以添加这些不同的值。

`appsettings.Development.json` 文件将添加本地机器的服务信息。随着代码在不同环境间迁移，设置将在每个环境的特定文件中更新，以匹配该环境的基础 URI 和端点。在此示例中，您仅更新开发环境的设置。在 `AutoLot.Mvc` 和 `AutoLot.Web` 项目的 `appsettings.Development.json` 文件中，在 `ConnectionStrings` 条目之后添加以下内容（更改部分以粗体显示）：

```json
"ConnectionStrings": {
    "AutoLot": "Server=.,5433;Database=AutoLot;User ID=sa;Password=P@ssw0rd;"
},
"ApiServiceSettings": {
    "Uri": "https://localhost:5011/",
    "UserName": "AutoLotUser",
    "Password": "SecretPassword",
    "CarBaseUri": "api/v1/Cars",
    "MakeBaseUri": "api/v1/Makes",
    "MajorVersion": 1,
    "MinorVersion": 0,
    "Status": ""
}
```

> **注意** 确保端口号与您为 `AutoLot.Api` 配置的端口号匹配。

## 创建 `ApiServiceSettings` 类

服务设置将以与经销商信息相同的方式从设置中填充。在 `AutoLot.Service` 项目中，创建一个名为 `ApiWrapper` 的新文件夹，并在该文件夹中创建一个名为 `Models` 的新文件夹。在此文件夹中，添加一个名为 `ApiServiceSettings.cs` 的类。类的属性名称需要与 JSON `ApiServiceSettings` 部分中的属性名称匹配。该类如下所示：

```csharp
namespace AutoLot.Services.ApiWrapper.Models;

public class ApiServiceSettings
{
    public ApiServiceSettings() { }
    public string UserName { get; set; }
    public string Password { get; set; }
    public string Uri { get; set; }
    public string CarBaseUri { get; set; }
    public string MakeBaseUri { get; set; }
    public int MajorVersion { get; set; }
    public int MinorVersion { get; set; }
    public string Status { get; set; }
    public string ApiVersion
        => $"{MajorVersion}.{MinorVersion}" + (!string.IsNullOrEmpty(Status) ? $"-{Status}" : string.Empty);
}
```

> **注意** API 版本控制将在第 32 章中深入介绍。

将以下全局 using 语句添加到 `AutoLot.Service` 项目的 `GlobalUsings.cs` 文件中：

```csharp
global using AutoLot.Services.ApiWrapper.Models;
```

## 注册 `ApiServiceSettings` 类

我们将再次使用扩展方法来注册 API 服务包装器所需的一切，包括使用 Options 模式配置 `ApiServiceSettings.cs`。在 `ApiWrapper` 文件夹下创建一个名为 `Configuration` 的新文件夹，并在该文件夹中创建一个名为 `ServiceConfiguration` 的新公共静态类，如下所示：

```csharp
namespace AutoLot.Services.ApiWrapper.Configuration;

public static class ServiceConfiguration
{
    public static IServiceCollection ConfigureApiServiceWrapper(this IServiceCollection services, IConfiguration config)
    {
        services.Configure<ApiServiceSettings>(config.GetSection(nameof(ApiServiceSettings)));
        return services;
    }
}
```

将以下全局 using 语句添加到 `AutoLot.Mvc` 和 `AutoLot.Web` 项目的 `GlobalUsings.cs` 文件中：

```csharp
global using AutoLot.Services.ApiWrapper.Configuration;
```

将以下内容添加到 `Program.cs`（在 `AutoLot.Mvc` 和 `AutoLot.Web` 中）的顶级语句中，位于调用 `builder.Build()` 之前：

```csharp
builder.Services.ConfigureApiServiceWrapper(builder.Configuration);
```

## API 服务包装器基类和接口

`ApiServiceWrapperBase` 类是一个泛型基类，用于对 `AutoLot.Api` RESTful 服务执行创建、读取、更新和删除 (CRUD) 操作。这集中了与服务的通信、HTTP 客户端的配置、错误处理等。特定实体的类将继承自此基类，并将被添加到服务集合中。

### `IApiServiceWrapperBase` 接口

AutoLot 服务包装器接口包含调用 `AutoLot.Api` 服务的通用方法。在 `ApiWrapper` 目录中创建一个名为 `Interfaces` 的目录。添加一个名为 `IApiServiceWrapper.cs` 的新接口，并将接口更新为如下所示的代码：

```csharp
namespace AutoLot.Services.ApiWrapper.Interfaces;

public interface IApiServiceWrapperBase<TEntity> where TEntity : BaseEntity, new()
{
    Task<IList<TEntity>> GetAllEntitiesAsync();
    Task<TEntity> GetEntityAsync(int id);
    Task<TEntity> AddEntityAsync(TEntity entity);
    Task<TEntity> UpdateEntityAsync(TEntity entity);
    Task DeleteEntityAsync(TEntity entity);
}
```

将以下全局 using 语句添加到 `AutoLot.Services` 项目的 `GlobalUsings.cs` 文件中：

```csharp
global using AutoLot.Services.ApiWrapper.Interfaces;
```

### `ApiServiceWrapperBase` 类

在构建基类之前，将以下全局 using 语句添加到 `GlobalUsings.cs` 文件中：

```csharp
global using AutoLot.Services.ApiWrapper.Base;
global using Microsoft.Extensions.Options;
global using System.Net.Http.Headers;
global using System.Net.Http.Json;
global using System.Text;
global using System.Text.Json;
```

在 `AutoLot.Services` 项目的 `ApiWrapper` 目录中创建一个名为 `Base` 的新文件夹，并添加一个名为 `ApiServiceWrapperBase` 的类。将该类设为公共抽象类，并实现 `IApiServiceWrapperBase` 接口。添加一个受保护的构造函数，该构造函数接受 `HttpClient` 实例、`IOptionsMonitor<ApiServiceSettings>` 实例以及一个用于特定实体端点的字符串。添加一个受保护的只读字符串来保存设置中的 `ApiVersion`，并像这样从构造函数中初始化它们：

```csharp
namespace AutoLot.Services.ApiWrapper.Base;

public abstract class ApiServiceWrapperBase<TEntity>
    : IApiServiceWrapperBase<TEntity> where TEntity : BaseEntity, new()
{
    protected readonly HttpClient Client;
    private readonly string _endPoint;
    protected readonly ApiServiceSettings ApiSettings;
    protected readonly string ApiVersion;

    protected ApiServiceWrapperBase(
        HttpClient client, IOptionsMonitor<ApiServiceSettings> apiSettingsMonitor, string endPoint)
    {
        Client = client;
        _endPoint = endPoint;
        ApiSettings = apiSettingsMonitor.CurrentValue;
        ApiVersion = ApiSettings.ApiVersion;
    }
}
```

### 在构造函数中配置 `HttpClient`

构造函数为 `HttpClient` 添加了所有方法都将使用的标准配置，包括一个使用基本身份验证的 `AuthorizationHeader`。基本身份验证将在后续章节中介绍。


