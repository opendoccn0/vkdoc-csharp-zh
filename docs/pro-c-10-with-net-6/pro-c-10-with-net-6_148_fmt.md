# 使用 ASP.NET Core 构建 RESTful 服务

上一章介绍了 ASP.NET Core。在介绍了新功能并实现了一些横切关注点之后，本章我们将完成 `AutoLot.Api` RESTful 服务。

> **注意** 本章的示例代码位于本书仓库的 Chapter 32 目录中。你可以继续处理从第 31 章开始创建的解决方案。

## 介绍 ASP.NET Core RESTful 服务

ASP.NET MVC 框架一经发布便迅速获得关注，微软随 ASP.NET MVC 4 和 Visual Studio 2012 发布了 ASP.NET Web API。ASP.NET Web API 2 随 Visual Studio 2013 发布，随后在 Visual Studio 2013 Update 1 中更新至 2.2 版本。

从一开始，ASP.NET Web API 就被设计为一种基于服务的框架，用于构建`表述性状态转移`（RESTful）服务。它基于 MVC 框架，但去掉了 *V*（视图），并针对创建无头服务进行了优化。这些服务可以被任何技术调用，而不仅仅是微软旗下的技术。对 Web API 服务的调用基于核心 HTTP 动词（`Get`、`Put`、`Post`、`Delete`），通过统一资源标识符（URI）进行，例如：

```
http://www.skimedic.com:5001/api/cars
```

如果这看起来像一个统一资源定位符（URL），那是因为它确实是！URL 只是一个指向网络上物理资源的 URI。

对 Web API 的调用使用特定主机（本例中为 `www.skimedic.com`）上特定端口（上例中为 5001）的`超文本传输协议`（HTTP）方案，后跟路径（`api/cars`）以及可选的查询和片段（本例中未显示）。Web API 调用还可以在消息正文中包含文本，你将在本章中看到这一点。如前一章所述，ASP.NET Core 将 Web API 和 MVC 统一到了一个框架中。

## RESTful 服务中的控制器操作

回想一下，操作返回 `IActionResult`（对于异步操作，返回 `Task<IActionResult>`）。除了 `ControllerBase` 中返回特定 HTTP 状态码的辅助方法外，操作方法还可以将内容作为格式化的 JavaScript 对象表示法（JSON）响应返回。

> **注意** 严格来说，操作方法可以返回多种格式。本书仅介绍 JSON，因为它是最常见的格式。

### 格式化的 JSON 响应结果

大多数 RESTful API 使用 JSON（发音为“jay-sawn”）从客户端接收数据并向其发送数据。这里展示了一个包含两个值的简单 JSON 示例：

```json
[
    "value1",
    "value2"
]
```

> **注意** 第 19 章深入介绍了使用 `System.Text.Json` 进行 JSON 序列化。

API 还使用 HTTP 状态码来传达成功或失败。第 30 章的表 30-3 列出了 `ControllerBase` 类中可用的一些 HTTP 状态辅助方法。成功的请求返回 200 范围内的状态码，其中 200（OK）是最常见的成功代码。事实上，它非常常见，以至于你无需显式返回 OK。如果没有抛出异常且代码未指定状态码，则会将 200 以及任何数据返回给客户端。

为了设置以下示例（以及本章的其余部分），请将以下内容添加到 `GlobalUsing.cs` 文件中：

```csharp
global using Microsoft.AspNetCore.Mvc;
```

接下来，在 `AutoLot.Api` 项目的 `Controllers` 目录中添加一个名为 `ValuesController.cs` 的新控制器，并更新代码以匹配以下内容：

```csharp
[Route("api/[controller]")]
[ApiController]
public class ValuesController : ControllerBase
{
}
```

**注意** 如果使用 Visual Studio，有一个用于控制器的脚手架工具。要访问它，请右键单击 `AutoLot.Api` 项目中的 `Controllers` 文件夹，然后选择“添加” ➤ “控制器”。在左侧栏中选择“通用” ➤ “API”，然后选择“API 控制器 - 空”。

此代码使用字面量（`api`）和令牌（`[controller]`）为控制器设置路由。此路由模板将匹配类似 `www.skimedic.com/api/values` 的 URL。下一个属性（`ApiController`）选择加入 ASP.NET Core 中几个特定于 API 的功能（将在下一节介绍）。最后，控制器继承自 `ControllerBase`。如前所述，ASP.NET Core 将经典 ASP.NET 中所有不同的控制器类型合并为一个名为 `Controller` 的类型，其基类为 `ControllerBase`。`Controller` 类提供特定于视图的功能（MVC 中的 *V*），而 `ControllerBase` 则提供 MVC 风格应用程序的所有其余核心功能。

有几种方法可以从操作方法返回 JSON 格式的内容。以下示例都返回相同的 JSON 以及 200 状态码。差异主要在于风格。将以下代码添加到您的 `ValuesController` 类中：

```csharp
[HttpGet]
public IActionResult Get()
{
    return Ok(new string[] { "value1", "value2" });
}

[HttpGet("one")]
public IEnumerable<string> Get1()
{
    return new string[] { "value1", "value2" };
}

[HttpGet("two")]
public ActionResult<IEnumerable<string>> Get2()
{
    return new string[] { "value1", "value2" };
}

[HttpGet("three")]
public string[] Get3()
{
    return new string[] { "value1", "value2" };
}

[HttpGet("four")]
public IActionResult Get4()
{
    return new JsonResult(new string[] { "value1", "value2" });
}
```

要测试此功能，请运行 `AutoLot.Api` 应用程序，您将看到 Swagger UI 中列出了 `ValuesController` 的所有方法，如图 32-1 所示。回想一下，在确定路由时，`Controller` 后缀会从名称中删除，因此 `ValuesController` 上的端点映射为 `Values`，而不是 `ValuesController`。

![图 32-1](img/index-1443_1.jpg)

**图 32-1.** Swagger 文档页面

要执行其中一个方法，请单击 **Get** 按钮，**Try it out** 按钮，然后 **Execute** 按钮。方法执行后，UI 会更新以显示结果，图 32-2 中仅显示了 Swagger UI 的相关部分。

![图 32-2](img/index-1444_1.png)

**图 32-2.** Swagger 服务器响应信息

您将看到执行每个方法都会产生相同的 JSON 结果。

## 配置 JSON 处理

`AddControllers()` 方法可以扩展以自定义 JSON 处理。ASP.NET Core 的默认设置是使用驼峰命名法处理 JSON（首字母小写，后续每个单词首字母大写，例如“carRepo”）。这与大多数用于 Web 开发的非 Microsoft 框架相匹配。然而，早期版本的 ASP.NET 使用帕斯卡命名法（首字母大写，后续每个单词首字母大写，例如“CarRepo”）。对于许多期望使用帕斯卡命名法的应用程序来说，更改为驼峰命名法是一个重大变更。

有两个可设置的序列化属性有助于解决此问题。第一个是通过将 `PropertyNamingPolicy` 设置为 `null` 而不是 `JsonNamingPolicy.CamelCase`，使 JSON 序列化器使用帕斯卡命名法。第二个更改是使用不区分大小写的属性名称。启用此选项后，传入应用程序的 JSON 可以是帕斯卡命名法或驼峰命名法。要进行这些更改，请在 `AddControllers()` 方法上调用 `AddJsonOptions()`：

# 配置 JSON 序列化选项

首先，配置 `builder.Services.AddControllers()` 以设置 JSON 序列化选项：

```csharp
builder.Services.AddControllers()
    .AddJsonOptions(options =>
    {
        options.JsonSerializerOptions.PropertyNamingPolicy = null;
        options.JsonSerializerOptions.PropertyNameCaseInsensitive = true;
    });
```

## 优化 JSON 输出格式

下一个更改是通过缩进写入 JSON 使其更具可读性：

```csharp
.AddJsonOptions(options =>
{
    options.JsonSerializerOptions.PropertyNamingPolicy = null;
    options.JsonSerializerOptions.PropertyNameCaseInsensitive = true;
    options.JsonSerializerOptions.WriteIndented = true;
});
```

## 添加全局 Using

在进行最终更改之前，将以下全局 using 添加到 `GlobalUsings.cs` 文件中：

```csharp
global using System.Text.Json.Serialization;
```

## 忽略引用循环

最终更改（.NET 6 新增）是让 JSON 序列化器忽略引用循环：

```csharp
.AddJsonOptions(options =>
{
    options.JsonSerializerOptions.PropertyNamingPolicy = null;
    options.JsonSerializerOptions.PropertyNameCaseInsensitive = true;
    options.JsonSerializerOptions.WriteIndented = true;
    options.JsonSerializerOptions.ReferenceHandler = ReferenceHandler.IgnoreCycles;
});
```

## `ApiController` 特性

`ApiController` 特性（在 ASP.NET Core 2.1 中添加）与 `ControllerBase` 类结合使用时，提供 REST 特定的规则、约定和行为。这些约定和行为将在以下各节中概述。需要注意的是，这在基类场景中同样有效。例如，如果你有一个用 `ApiController` 特性装饰的自定义基类，任何派生的控制器都将表现得如同该特性直接应用于它们一样。

```csharp
[ApiController]
public abstract class BaseCrudController : ControllerBase
{
}

// ApiController 特性也隐式地应用于此控制器
public class CarsController : BaseCrudController
{
}
```

最后，该特性可以应用于程序集级别，从而将特性应用于项目中的每个控制器。要将该特性应用于项目中的每个控制器，请将以下特性添加到 `Program.cs` 文件的顶部：

```csharp
[assembly: ApiController]
```

## 特性路由要求

使用 `ApiController` 特性时，控制器必须使用特性路由。这只是在强制执行许多人认为的最佳实践。

## 自动 400 响应

如果模型绑定出现问题，操作将自动返回 HTTP 400（错误请求）响应代码。此行为等同于以下代码：

```csharp
if (!ModelState.IsValid)
{
    return BadRequest(ModelState);
}
```

ASP.NET Core 使用 `ModelStateInvalidFilter` 操作过滤器来执行上述检查。当存在绑定或验证错误时，HTTP 400 响应的正文中包含错误的详细信息，这是 `ValidationProblemDetails` 类的序列化实例，符合 RFC 7807 规范（[`datatracker.ietf.org/doc/html/rfc7807`](https://datatracker.ietf.org/doc/html/rfc7807)）。此类派生自 `HttpProblemDetails`，而 `HttpProblemDetails` 又派生自 `ProblemDetails`。类的整个层次结构链如下所示：

```csharp
public class ProblemDetails
{
    public string? Type { get; set; }
    public string? Title { get; set; }
    public int? Status { get; set; }
    public string? Detail { get; set; }
    public string? Instance { get; set; }
    public IDictionary<string, object?> Extensions { get; } = new Dictionary<string, object?>(StringComparer.Ordinal);
}

public class HttpValidationProblemDetails : ProblemDetails
{
    public IDictionary<string, string[]> Errors { get; } = new Dictionary<string, string[]>(StringComparer.Ordinal);
}

public class ValidationProblemDetails : HttpValidationProblemDetails
{
    public new IDictionary<string, string[]> Errors => base.Errors;
}
```

要查看自动 400 错误处理的实际效果，请使用以下 HTTP Post 操作更新 `ValuesController.cs` 文件：

```csharp
[HttpPost]
public IActionResult BadBindingExample(WeatherForecast forecast)
{
    return Ok(forecast);
}
```

运行应用程序，在 Swagger 页面上，点击 `/api/Values` 端点的 POST 版本，点击“试用”，但在点击“执行”之前，清除自动生成的请求正文。这将导致绑定失败，并返回以下错误详细信息：

```json
{
    "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
```