# 第 32 章 ■ 使用 ASP.NET Core 构建 RESTful 服务

```csharp
[ApiVersion("1.0")]
[ApiController]
[Route("api/[controller]")]
public class ValuesController : ControllerBase
{
    //为简洁起见，此处省略代码
}
```

根据更新后的命名约定，两个控制器的基路由均定义为`/api/Values`。这种分离不会影响公开的 API，只是提供了一种清理代码库的机制。

## 查询字符串版本请求与路由

当路由存在歧义时，API 版本（URL 段路由除外）就会发挥作用。如果某个路由可由两个端点提供服务，选择过程将查找与请求版本匹配的显式 API 版本。如果未找到显式匹配，则会搜索隐式匹配。如果仍未找到匹配项，则路由将失败。

例如，以下两个`Get()`方法由相同的路由`/api/Values`提供服务：

```csharp
[ApiVersion("2.0")]
[ApiController]
[Route("api/[controller]")]
public class Values2Controller : ControllerBase
{
    [HttpGet]
    public IActionResult Get()
    {
        return Ok(new[] { "Version2:value1", "Version2:value2" });
    }
}

[ApiVersion("1.0")]
[ApiController]
[Route("api/[controller]")]
public class ValuesController : ControllerBase
{
    [HttpGet]
    public IActionResult Get()
    {
        return Ok(new[] { "value1", "value2" });
    }
}
```

运行应用程序并执行以下两条 CURL 命令时，它们的行为符合预期：

```
curl -G https://localhost:5011/api/Values?api-version=1.0 -i
curl -G https://localhost:5011/api/Values?api-version=2.0 -i
```

如果从任一请求中移除版本信息，由于 1.0 版本是默认版本，将执行`ValuesController`版本。但是，如果通过添加`[ApiVersion("1.0")]`特性来更新`Values2Controller`的特性，请求将失败并返回以下错误：

```csharp
//更新后的 Values2Controller 特性
[ApiVersion("1.0")]
[ApiVersion("2.0")]
[ApiController]
[Route("api/[controller]")]
public class Values2Controller : ControllerBase
```

```
//CURL 请求返回的错误（仅消息的相关部分）
Microsoft.AspNetCore.Routing.Matching.AmbiguousMatchException: The request matched multiple
endpoints. Matches:
AutoLot.Api.Controllers.Values2Controller.Get (AutoLot.Api)
AutoLot.Api.Controllers.ValuesController.Get (AutoLot.Api)
```

## 特性优先级

如前所述，`ApiVersion`特性可以在控制器或操作方法级别使用。之前的路由示例中，在控制器级别重复使用`[ApiVersion("1.0")]`特性，因歧义匹配而失败。将`Values2Controller`中的`[ApiVersion("1.0")]`特性移至`Get()`方法，如下所示：

```csharp
[ApiVersion("2.0")]
[ApiController]
[Route("api/[controller]")]
public class Values2Controller : ControllerBase
{
    //为简洁起见，此处省略代码
    [ApiVersion("1.0")]
    [HttpGet]
    public IActionResult Get()
    {
        return Ok(new[] { "Version2:value1", "Version2:value2" });
    }
}
```

经过此更改，执行请求 1.0 版本`Get()`方法的 CURL 命令将成功，并返回`Values2Controller`中的值。这是由于`ApiVersion`特性的优先级顺序所致。当在控制器级别应用时，指定的版本会*隐式地*应用于控制器中的所有操作方法。当在操作方法级别应用时，该版本会*显式地*应用于该方法。如前所述，显式版本优先于隐式版本。最后一步，从`Values2Controller`的`Get`操作方法中移除`[ApiVersion("1.0")]`。

## 在请求中获取 API 版本

当使用版本交错时，了解请求的版本可能很重要。幸运的是，这很容易实现。有两种方法可以获取请求的版本。第一种是在`HttpContext`上调用`GetRequestedApiVersion()`方法，第二种（在 ASP.NET Core 3.0 中引入）是使用模型绑定。以下在`Values2Controller`中更新后的`Get()`方法中展示了这两种方法：

```csharp
[HttpGet("{id}")]
public IActionResult Get(int id, ApiVersion versionFromModelBinding)
{
    var versionFromContext = HttpContext.GetRequestedApiVersion();
    return Ok(new[] { versionFromModelBinding.ToString(), versionFromContext.ToString() });
}
```

执行后，输出结果为格式化后的版本 2.0 字符串：

`[ "2.0", "2.0" ]`

## 针对 URL 段版本控制的路由更新

前面的每个示例都使用了查询字符串版本控制。为了使用 URL 段版本控制，需要更新 `Route` 属性，以便版本控制引擎知道哪个路由参数代表版本。这可以通过添加一个使用 `{version:apiVersion}` 路由令牌的路由来实现，如下所示：

```csharp
[ApiVersion("2.0")]
[ApiController]
[Route("api/[controller]")]
[Route("api/v{version:apiVersion}/[controller]")]
public class Values2Controller : ControllerBase
{
    // 为简洁起见，省略了内容
}
```

请注意，前面的示例定义了两个路由。这是为了同时支持 URL 段版本控制和非 URL 段路由所必需的。如果应用只支持 URL 段版本控制，则可以移除 `[Route("api/[controller]")]` 属性。

## URL 段版本控制与版本状态值

回顾一下，版本可以带有文本状态来定义，例如 `Beta`。这种格式也支持通过 URL 段版本控制，只需在 URL 中包含该状态即可。例如，更新 `Values2Controller` 以添加版本 `2.0-Beta`：

```csharp
[ApiVersion("2.0")]
[ApiVersion("2.0-Beta")]
[ApiController]
[Route("api/[controller]")]
[Route("api/v{version:apiVersion}/[controller]")]
public class Values2Controller : ControllerBase
{
    // 为简洁起见，省略了内容
}
```

要请求 API 的 `2.0-Beta` 版本，可以使用句点或短横线作为分隔符。以下两个调用都能成功调用 API 的 `2.0-Beta` 版本：

```
rem 使用短横线分隔
curl -G https://localhost:5011/api/v2.0-Beta/Values/1 -i
rem 使用句点分隔
curl -G https://localhost:5011/api/v2.0.Beta/Values/1 -i
```

## 弃用版本

# API 版本弃用

随着版本的增加，移除较旧、未使用的版本是一种良好的实践。但是，您不希望突然删除版本而让任何人感到意外。处理旧版本的最佳方法是将其标记为已弃用。这会告知客户端，该版本将在未来某个时间点被移除，最好迁移到另一个（通常是更新的）版本。

要将版本标记为已弃用，只需在 `ApiVersion` 属性中添加 `Deprecated = true`。将以下内容添加到 `ValuesController` 中，即可将版本 `0.5` 标记为已弃用：

```csharp
[ApiVersion("0.5", Deprecated = true)]
[ApiVersion("1.0")]
[ApiController]
[Route("api/[controller]")]
[Route("api/v{version:apiVersion}/[controller]")]
public class ValuesController : ControllerBase
{
    // 为简洁起见，省略了内容
}
```

已弃用的版本会在响应头中如此报告，让客户端知道该版本将在未来被淘汰：

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8; v=2.0-beta
Date: Thu, 11 Nov 2021 19:04:02 GMT
Server: Kestrel
Transfer-Encoding: chunked
api-supported-versions: 1.0, 2.0-Beta, 2.0
api-deprecated-versions: 0.5
```

## 不支持的版本请求

提醒一下，如果客户端使用有效且明确的路由调用 API，但请求的版本不受支持，应用程序将响应 HTTP 400（错误请求），并附带 `curl` 命令后显示的消息：

```bash
curl -G https://localhost:5011/api/v2.0.RC/Values/1 -i
```

```json
{"error":{"code":"UnsupportedApiVersion","message":"The HTTP resource that matches the request URI 'https://localhost:5011/api/v2.0.RC/Values/1' does not support the API version '2.0.RC'.","innerError":null}}
```

## 添加 API 版本资源管理器

如果您不打算为 Swagger 文档添加版本支持，那么此时可以认为版本控制配置已完成。但是，为了记录可用的不同版本，必须使用以下方式将 `IApiVersionDescriptionProvider` 的实例添加到 DI 容器中：