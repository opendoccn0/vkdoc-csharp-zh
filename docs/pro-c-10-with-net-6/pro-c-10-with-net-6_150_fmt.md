# API 版本控制配置

```csharp
services.AddApiVersioning(
    options =>
    {
        //设置默认版本
        options.DefaultApiVersion = defaultVersion;
        options.AssumeDefaultVersionWhenUnspecified = true;
        options.UseApiBehavior = true;
        // 报告 API 版本将返回标头 "api-supported-versions"
        // 和 "api-deprecated-versions"
        options.ReportApiVersions = true;
        // 这将组合所有可用的选项，并
        // 允许使用 "v" 或 "api-version" 作为
        // 查询字符串、标头或媒体类型版本控制的选项
        options.ApiVersionReader = ApiVersionReader.Combine(
            new UrlSegmentApiVersionReader(),
            new QueryStringApiVersionReader(), //默认为 "api-version"
            new QueryStringApiVersionReader("v"),
            new HeaderApiVersionReader("api-version"),
            new HeaderApiVersionReader("v"),
            new MediaTypeApiVersionReader(), //默认为 "v"
            new MediaTypeApiVersionReader("api-version")
        );
    });
//剩余的实现代码在此处
return services;
```

前面的代码示例启用了所有可用的`ApiVersionReader`选项。如您所见，每个非 URL 段选项都指定了两次。每对中的第一个调用启用使用`api-version`作为键的读取器。第二个调用接受一个参数到构造函数中，指示读取器查找自定义键，在这些示例中，接受简单的键`v`。在构建实际应用程序时，您可能不希望启用所有这些选项，此处仅作为不同读取器配置的示例展示。

## 更新顶级语句

下一步是将扩展方法添加到`Program.cs`文件中的顶级语句中。在`AddEndpointApiExplorer()`（它为端点添加`ApiDescriptionProvider`）之后，立即将对扩展方法的调用添加到文件中：

```csharp
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddAutoLotApiVersionConfiguration(new ApiVersion(1, 0));
```

## API 版本与命名约定更新

启用 API 版本控制后，控制器可以包含其版本号进行命名，并且版本号会像`Controller`后缀一样被剥离。这意味着您可以在项目中拥有`ValuesController`和`Values2Controller`，并且两者的路由都是`mysite.com/api/Values`。重要的是要理解，名称中的数字与实际由控制器服务的版本无关，它只是对约定的更新，以便您可以按版本分离控制器类，同时仍然使用相同的路由。

## API 版本属性

现在版本控制支持已启用，您可以开始使用版本属性装饰控制器和操作方法。表 32-3 列出了可用的属性。

**表 32-3.** API 版本控制属性

| 属性 | 作用 |
|------|------|
| `ApiVersion` | 控制器或操作级别的属性，设置控制器/操作方法将接受的 API 版本。可以多次使用以指示接受多个版本。`ApiVersion`属性中的版本是可发现的。 |
| `ApiVersionNeutral` | 控制器级别的属性，选择退出版本控制。查询字符串版本请求将被忽略。使用 URL 版本控制时，任何格式良好的 URL 都将被接受，即使占位符表示无效版本。 |
| `MapToApiVersion` | 操作级别的属性，当在控制器级别指定了多个版本时，将操作映射到特定版本。`MapToApiVersion`属性中的版本不可发现。 |
| `AdvertiseApiVersions` | 宣传超出应用程序实例中包含的额外版本。当 API 版本跨部署拆分且无法通过 API 版本资源管理器聚合 API 信息时使用。 |

重要的是要理解，一旦启用版本控制，它将应用于所有 API 控制器。如果控制器没有指定版本，它将使用默认版本（当前配置中的 1.0）。

为了测试这一点，请运行应用程序并执行以下 `curl` 命令，所有这些命令都会产生相同的结果（回想一下，省略次要版本等同于指定零）：

```bash
curl -G https://localhost:5011/WeatherForecast
curl -G https://localhost:5011/WeatherForecast?api-version=1
curl -G https://localhost:5011/WeatherForecast?api-version=1.0
```

现在，将调用更新为以下内容：

```bash
curl -G https://localhost:5011/WeatherForecast?api-version=2.0
```

当请求版本 `2.0` 时，返回值显示这是一个不支持的版本：

```json
{"error":{"code":"UnsupportedApiVersion","message":"The HTTP resource that matches the request URI 'https://localhost:5011/WeatherForecast' does not support the API version
'2.0'.","innerError":null}}
```

要使天气预报端点无论请求的版本如何都可用，请使用 `[ApiVersionNeutral]` 属性更新控制器：

```csharp
[ApiVersionNeutral]
[ApiController]
[Route("[controller]")]
public class WeatherForecastController : ControllerBase
{
    // 为简洁起见省略
}
```

现在，无论请求的版本是什么（或未请求版本），都会返回天气预报。

## 版本交错

一个控制器和/或操作方法可以支持多个版本，这被称为版本交错。首先，将 `ValuesController` 更新为专门支持版本 `1.0`：

```csharp
[ApiVersion("1.0")]
[ApiController]
[Route("api/[controller]")]
public class ValuesController : ControllerBase
{
    // 为简洁起见省略
}
```

如果你希望 `ValuesController` 也支持版本 `2.0`，只需再堆叠一个 `ApiVersion` 属性。以下更改将控制器及其所有方法更新为支持版本 `1.0` 和版本 `2.0`：

```csharp
[ApiVersion("1.0")]
[ApiVersion("2.0")]
[ApiController]
[Route("api/[controller]")]
public class ValuesController : ControllerBase
{
    // 为简洁起见省略
}
```

现在，假设你想向此控制器添加一个在版本 `1.0` 中不存在的方法。有两种方法可以实现。第一种是将方法添加到控制器中并使用 `ApiVersion` 属性：

```csharp
[HttpGet("{id}")]
[ApiVersion("2.0")]
public IActionResult Get(int id)
{
    return Ok(new[] { "value1", "value2" });
}
```

另一种选择是使用 `MapToApiVersion` 属性，如下所示：

```csharp
[HttpGet("{id}")]
[MapToApiVersion("2.0")]
public IActionResult Get(int id)
{
    return Ok(new[] { "value1", "value2" });
}
```

两者之间的区别非常微妙，但很重要。在这两种情况下，`/api/Values/1?api-version=2.0` 路由都会命中端点。但是，如果 `MapToApiVersion` 属性中的版本在 `ApiVersion` 属性中尚不存在，则不会报告它们。为了演示，请注释掉 `[ApiVersion("2.0")]` 属性，然后使用以下 `curl` 命令命中端点：

```bash
curl -G https://localhost:5011/api/Values/1?api-version=2.0 -i
```

`-i` 选项将响应头添加到输出中。从以下输出可以看出，即使调用成功，也只报告了版本 `1.0`：

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8; v=2.0
Date: Thu, 11 Nov 2021 05:29:10 GMT
Server: Kestrel
Transfer-Encoding: chunked
api-supported-versions: 1.0
["values1","value2"]
```

将 `Get(int id)` 方法上的 `[MapToApiVersion("2.0")]` 属性替换为 `[ApiVersion("2.0")]` 属性，然后运行相同的命令。你现在将看到版本 `1.0` 和 `2.0` 都在头中报告为支持的版本。

## 控制器拆分

虽然工具完全支持版本交错，但这可能导致控制器非常混乱，随着时间的推移难以维护。更常见的方法是使用控制器拆分。将所有版本 `1.0` 的操作方法保留在 `ValuesController` 中，但创建一个 `Values2Controller` 来容纳所有版本 `2.0` 的方法，如下所示：

```
[ApiVersion("2.0")]
[ApiController]
[Route("api/[controller]")]
public class Values2Controller : ControllerBase
{
    [HttpGet("{id}")]
    public IActionResult Get(int id)
    {
        return Ok(new[] { "value1", "value2" });
    }
}
```