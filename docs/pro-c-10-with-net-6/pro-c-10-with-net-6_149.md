# 发生了一个或多个验证错误。

```json
{
  "title": "发生了一个或多个验证错误。",
  "status": 400,
  "traceId": "00-2c35757698267491ad0a8554ac51ccd1-dbdfe43357cd6d3f-00",
  "errors": {
    "": [
      "需要提供非空的请求体。"
    ]
  }
}
```

此行为可通过 `Startup.cs` 类的 `ConfigureServices()` 方法中的配置来禁用。

```csharp
Services.AddControllers()
  .AddJsonOptions( /* 为简洁起见省略 */)
  .ConfigureApiBehaviorOptions(options =>
  {
      // 禁止自动模型状态绑定错误
      options.SuppressModelStateInvalidFilter = true;
  });
```

禁用后，您仍然可以将错误信息作为 `ValidationProblemDetails` 的实例发送。

更新顶层语句以禁用自动 400 响应，然后将 `BadBindingExample()` 操作方法更新为以下内容：

```csharp
[HttpPost]
public IActionResult BadBindingExample(WeatherForecast forecast)
{
    return ModelState.IsValid ? Ok(forecast) : ValidationProblem(ModelState);
}
```

当您运行应用程序并执行 `BadBindingExample()` 代码时，您将看到响应包含与自动处理的错误相同的 JSON。

## 绑定源参数推断

模型绑定引擎将根据表 32-1 中列出的约定推断值的检索位置。

**表 32-1.** 绑定源推断约定

| 源 | 绑定的参数 |
|--------|------------------|
| `FromBody` | 对于复杂类型参数推断，但具有特殊意义的内置类型（如 `IFormCollection` 或 `CancellationToken`）除外。只能存在一个 `FromBody` 参数，否则将引发异常。如果需要在简单类型（例如 `string` 或 `int`）上进行绑定，则仍需要 `FromBody` 属性。 |
| `FromForm` | 对于类型为 `IFormFile` 和 `IFormFileCollection` 的操作参数推断。当参数标记有 `FromForm` 时，会推断出 `multipart/form-data` 内容类型。 |
| `FromRoute` | 对于任何与路由令牌名称匹配的参数名称推断。 |
| `FromQuery` | 对于任何其他操作参数推断。 |

此行为可通过 `Startup.cs` 类的 `ConfigureServices()` 方法中的配置来禁用。

```csharp
Services.AddControllers().ConfigureApiBehaviorOptions(options =>
{
    // 禁止所有绑定推断
    options.SuppressInferBindingSourcesForParameters = true;
    // 禁止 multipart/form-data 内容类型推断
    options.SuppressConsumesConstraintForFormFileParameters = true;
});
```

## 错误状态码的问题详情

ASP.NET Core 将错误结果（状态码为 400 或更高）转换为与之前显示的 `ProblemDetails` 相同的结果。要测试此行为，请向 `ValuesController` 添加另一个方法，如下所示：

```csharp
[HttpGet("error")]
public IActionResult Error()
{
    return NotFound();
}
```

运行应用程序并使用 Swagger UI 执行新的 `Error` 端点。结果仍然是 404（`NotFound`）状态码，但响应正文中会返回附加信息。以下显示了一个示例响应（您的 `traceId` 将不同）：

```json
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.4",
  "title": "未找到",
  "status": 404,
  "traceId": "00-42432337d88a53a2f38bc0ab0e473f89-63d4e7b153a30b2d-00"
}
```

此行为可通过 `Startup.cs` 类的 `ConfigureServices()` 方法中的配置来禁用。

```csharp
services.AddControllers()
  .ConfigureApiBehaviorOptions(options =>
  {
      // 为简洁起见省略
      // 如果设置为 true，则不创建问题详情错误对象
      options.SuppressMapClientErrors = true;
  });
```

当此行为被禁用时，对 `Error` 端点的调用将返回 404，且不包含任何附加信息。

当出现客户端错误（且客户端错误的映射未被禁止）时，`Link` 和 `Title` 文本可以设置为更用户友好的自定义值。例如，404 错误可以通过以下代码将 `ProblemDetails` 的 `Link` 更改为 [`httpstatuses.com/404`](https://httpstatuses.com/404)，并将 `Title` 更改为“无效位置”：

```csharp
services.AddControllers()
  .ConfigureApiBehaviorOptions(options =>
  {
      // ...
  });
```



##### 排版后的文本

`/’Don't create a problem details error object if set to true`

`options.SuppressMapClientErrors = false;`

`options.ClientErrorMapping[StatusCodes.Status404NotFound].Link =`
`"https://httpstatuses.com/404";`

`options.ClientErrorMapping[StatusCodes.Status404NotFound].Title =`
`"无效位置";`

});

这将返回值更新为以下内容：

```json
{
  "type": "https://httpstatuses.com/404",
  "title": "无效位置",
  "status": 404,
  "traceId": "00-e4cf79ad92807354bcc1f1bbe0faf92a-6b6a9d0578c15a77-00"
}
```

## 重置设置

在完成对不同选项的测试后，请将代码更新为本章（及本书）其余部分所使用的设置，如下所示：

```csharp
builder.Services.AddControllers()
  .AddJsonOptions(/*为简洁起见已省略*/)
  .ConfigureApiBehaviorOptions(options =>
  {
    // 禁止自动模型状态绑定错误
    options.SuppressModelStateInvalidFilter = true;
    // 禁止所有绑定推断
    //options.SuppressInferBindingSourcesForParameters= true;
    // 禁止 multipart/form-data 内容类型推断
    //options. SuppressConsumesConstraintForFormFileParameters = true;
    options.SuppressMapClientErrors = false;
    options.ClientErrorMapping[StatusCodes.Status404NotFound].Link =
      "https://httpstatuses.com/404";
    options.ClientErrorMapping[StatusCodes.Status404NotFound].Title = "无效位置";
  });
```

## API 版本控制

在构建 API 时，务必记住：与你的端点交互的不是人类，而是程序。如果应用程序的用户界面发生变化，用户通常能理解这些变化并继续使用你的应用。但如果 API 发生变化，客户端程序就会直接崩溃。如果你的 API 是对外公开的、有多个客户端，或者你计划进行更改，那么就应该添加版本控制支持。

### 微软的 REST API 指南

微软已发布了 REST API 指南（位于 [`github.com/Microsoft/api-guidelines/blob/vNext/Guidelines.md`](https://github.com/Microsoft/api-guidelines/blob/vNext/Guidelines.md)），该指南中包含一个关于版本控制的章节。为了符合该指南，API 必须支持显式版本控制。

API 版本由主版本号和次版本号组成，并以 `主版本.次版本` 的形式报告/请求，例如 `1.0`、`1.5` 等。如果次版本号为零，则可以省略。换句话说，`1` 等同于 `1.0`。除了主版本号和次版本号之外，还可以在版本号末尾添加一个状态，以表示尚未达到生产质量的版本，例如 `1.0-Beta` 或 `1.0.Beta`。请注意，状态可以用句点或短横线分隔。当版本号的次版本为零且带有状态时，版本可以指定为 `主版本.次版本-状态`（`1.0-Beta`）或 `主版本-状态`（`1-Beta`），并使用短横线或句点作为状态分隔符。

除了 `主版本.次版本-状态` 版本之外，还有一种组格式，这是一种可选功能，通过非 URL 段版本控制来支持。组版本格式定义为 `YYYY-MM-DD`。组格式不应取代 `主版本.次版本-状态` 版本控制。

在 API 调用中指定版本有两种方式：嵌入在 URL 中（位于服务根路径末尾），或作为 URL 末尾的查询字符串参数。以下示例展示了调用 `AutoLot.Api` 的 `1.0` 版本 API（假设主机为 `skimedic.com`）：

- `www.skimedic.com/api/v1.0/cars`
- `www.skimedic.com/api/cars?api-version=1.0`

以下两个示例调用相同的端点，但未指定次版本号（因为次版本号为零）：

- `www.skimedic.com/api/v1/cars`
- `www.skimedic.com/api/cars?api-version=1`

虽然 API 可以使用 URL 嵌入或查询字符串参数，但指南要求 API 保持一致。换句话说，不要有的端点使用查询字符串，而有的端点使用 URL。



```markdown
`embedding`。所有端点都可以同时支持这两种方法。

> **注意** 在构建 .NET Core RESTful 服务时，这些指南绝对值得一读。同样，可以在 [`github.com/Microsoft/api-guidelines/blob/vNext/Guidelines.md`](https://github.com/Microsoft/api-guidelines/blob/vNext/Guidelines.md) 阅读该指南。

# 第 32 章 ■ 使用 ASP.NET Core 构建 RESTful 服务

## 添加版本控制 NuGet 包

为了添加对 ASP.NET Core 版本控制的完整支持，需要在你的 API 项目中添加两个 NuGet 包。第一个是 `Microsoft.AspNetCore.Mvc.Versioning` 包，它提供了版本属性、`AddApiVersioning()` 方法和 `ApiVersion` 类。第二个是 `Microsoft.AspNetCore.Mvc.Versioning.Explorer` NuGet 包，它使 `AddVersionedApiExplorer()` 方法可用。在创建项目和解决方案时，这两个包都已添加到 `AutoLot.Api` 中。

对于本节的其余部分，请将以下全局 using 语句添加到 `GlobalUsings.cs` 文件中：

```csharp
global using Microsoft.AspNetCore.Mvc.ApiExplorer;
global using Microsoft.AspNetCore.Mvc.Versioning;
```

## `ApiVersion` 类

`ApiVersion` 类是 API 版本控制支持的核心。它提供了一个容器来保存主版本号和次版本号，以及可选的组和状态信息。它还提供了将字符串解析为 `ApiVersion` 实例的方法、输出格式正确的版本字符串的方法，以及用于相等性和比较操作的重载。此处列出该类以供参考。

```csharp
public class ApiVersion
{
    //允许所有组和版本组合的构造函数
    public ApiVersion( DateTime groupVersion )
    public ApiVersion( DateTime groupVersion, string status )
    public ApiVersion( int majorVersion, int minorVersion )
    public ApiVersion( int majorVersion, int minorVersion, String? status )
    public ApiVersion( DateTime groupVersion, int majorVersion, int minorVersion )
    public ApiVersion( DateTime groupVersion, int majorVersion, int minorVersion, String? status)

    //返回与 ApiVersion(1,0) 相同的静态方法
    public static ApiVersion Default { get; }

    //返回 ApiVersion(null,null,null,null) 的静态方法
    public static ApiVersion Neutral { get; }

    //版本信息的属性
    public DateTime? GroupVersion { get; }
    public int? MajorVersion { get; }
    public int? MinorVersion { get; } //（如果为 null，则默认为零）
    public string? Status { get; }

    //检查状态是否为有效格式（全部为字母数字，无特殊字符或空格）
    public static bool IsValidStatus( String? status )

    //将字符串解析为 ApiVersion 实例
    public static ApiVersion Parse( string text )
    public static bool TryParse( string text, [NotNullWhen( true )] out ApiVersion? version )

    //输出格式正确的版本字符串
    public virtual string ToString( string format ) => ToString( format, InvariantCulture );
    public override string ToString() => ToString( null, InvariantCulture );

    //用于快速比较两个版本的相等性重写
    public override bool Equals( Object? obj ) => Equals( obj as ApiVersion );
    public static bool operator ==( ApiVersion? version1, ApiVersion? version2 ) =>
    public static bool operator !=( ApiVersion? version1, ApiVersion? version2 ) =>
    public static bool operator <( ApiVersion? version1, ApiVersion? version2 ) =>
    public static bool operator <=( ApiVersion? version1, ApiVersion? version2 ) =>
    public static bool operator >( ApiVersion? version1, ApiVersion? version2 ) =>
    public static bool operator >=( ApiVersion? version1, ApiVersion? version2 ) =>
    public virtual bool Equals( ApiVersion? other ) => other != null && GetHashCode
    public virtual int CompareTo( ApiVersion? other )
}
```

## 添加 API 版本支持

版本支持的基础是通过 `AddApiVersioning()` 方法添加的。这是一个超级方法，
```


```csharp
// 向 DI 容器中添加一系列服务。要在 AutoLot.Api 项目中添加标准 API 版本控制支持，请在 IServiceCollection 上调用此方法，如下所示（目前无需将其添加到 Program.cs 文件中，稍后将通过扩展方法完成）：
builder.Services.AddApiVersioning();
```

为了获得更健壮的版本支持，可以使用 `ApiBehaviorOptions` 类来配置版本支持。在使用之前，我们先添加一个扩展方法来容纳所有版本配置代码。首先在项目中创建一个名为 `ApiVersionSupport` 的新文件夹。在此文件夹中，添加一个名为 `ApiVersionConfiguration` 的新公共静态类。

```csharp
namespace AutoLot.Api.ApiVersionSupport;

public static class ApiVersionConfiguration
{
    // 实现代码将写在这里
}
```

将新的命名空间添加到 `GlobalUsings.cs` 文件中：

```csharp
global using AutoLot.Api.ApiVersionSupport;
```

为 `IServiceCollection` 添加一个扩展方法，该方法还接受一个 `ApiVersion` 对象，用于设置默认版本。如果未指定默认版本，则创建一个新的 `ApiVersion` 对象实例，版本设置为 1.0：

```csharp
public static IServiceCollection AddAutoLotApiVersionConfiguration(
    this IServiceCollection services, ApiVersion defaultVersion = null)
{
    defaultVersion ??= ApiVersion.Default;
    // 剩余的实现代码将写在这里
    return services;
}
```

接下来，在默认版本的 if 语句之后添加对 `AddApiVersioning()` 的调用：

```csharp
if (defaultVersion == null)
{
    defaultVersion = ApiVersion.Default;
}

services.AddApiVersioning();
```

此方法接受一个可选的 `Action<ApiVersionOptions>` 参数，可用于配置所有版本选项。在添加选项之前，让我们先了解一下可用的选项。表 32-2 列出了可用的版本控制选项：

**表 32-2.** `APIVersioningOptions` 属性

| 选项 | 说明 |
|--------|----------------|
| `RouteConstraintName` | 使用 URL 版本控制时的路由令牌。默认为 `apiVersion`。 |
| `ReportApiVersions` | 指示是否在 HTTP 响应中发送系统版本信息。当为 `true` 时，所有有效服务路由的 HTTP 响应头中会添加 `api-supported-versions` 和 `api-deprecated-versions`。默认为 `false`。 |
| `AssumeDefaultVersionWhenUnspecified` | 如果设置为 `true`，则在请求中未指定版本信息时使用默认 API 版本。版本基于 `IApiVersionSelector.SelectVersion()` 的调用结果。默认为 `false`。 |
| `DefaultApiVersion` | 设置当请求中未指定版本信息且 `AssumeDefaultVersionWhenUnspecified` 设置为 `true` 时要使用的默认 API 版本。默认为 `ApiVersion.Default`（1.0）。 |
| `ApiVersionReader` | 获取或设置要使用的 `ApiVersionReader`。可以使用 `QueryStringApiVersionReader`、`HeaderApiVersionReader`、`MediaTypeApiVersionReader`、`UrlSegmentApiVersionReader`。默认为 `QueryStringApiVersionReader`。 |
| `ApiVersionSelector` | 获取或设置 `ApiVersionSelector`。默认为 `DefaultApiVersionSelector`。 |
| `UseApiBehavior` | 当为 `true` 时，API 版本控制策略仅适用于具有 `ApiController` 特性的控制器。默认为 `true`。 |

现在您已经了解了可用的选项，可以更新对 `AddApiVersioning()` 的调用了。以下代码首先从参数中设置默认版本（如果参数为 null，则使用默认的 1.0 版本）。然后设置标志，以便在客户端未指定版本时使用默认版本。接下来，它过滤掉没有 `ApiController` 特性的控制器，并在响应头中报告支持的 API 版本。最后一个代码块启用了所有可供客户端在请求中指定版本的方法（请确保注释掉原始的版本控制调用）：

```csharp
public static IServiceCollection AddAutoLotApiVersionConfiguration(
    this IServiceCollection services, ApiVersion defaultVersion = null)
{
    if (defaultVersion == null)
    {
        defaultVersion = ApiVersion.Default;
    }

    //services.AddApiVersioning();
    // ... 剩余的实现代码
}
```



