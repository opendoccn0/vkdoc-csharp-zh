# RESTful 服务路由中的 HTTP 动词

`POST` 请求可能会引发意外结果。因此，最佳实践是使用正确的动词属性显式标记所有操作方法。

用于 RESTful 服务的路由定义通常不指定操作方法。当操作方法不属于路由模板时，将根据请求的 HTTP 动词（以及可选的内容类型）来选择操作方法。以下代码展示了一个包含四个方法的 API 控制器，这四个方法都匹配相同的路由模板。请注意，每个操作方法的 HTTP 动词属性各不相同：

```
[Route("api/[controller]")]
[ApiController]
public class CarController : ControllerBase
{
    [HttpGet("{id}")]
    public IActionResult GetCarsById(int id)
    {
        ...
    }

    [HttpPost("{id}")]
    public IActionResult CreateANewCar(int id, Car entity)
    {
        ...
    }

    [HttpPut("{id}")]
    public IActionResult UpdateAnExistingCar(int id, Car entity)
    {
        ...
    }

    [HttpDelete("{id}")]
    public IActionResult DeleteACar(int id, Car entity)
    {
        ...
    }
}
```

如果操作方法没有 HTTP 动词属性，则将其视为 HTTP `GET` 请求的应用程序端点。与 MVC 风格的应用程序一样，如果请求的路由匹配成功，但没有找到具有正确动词属性的操作方法，服务器将返回 404（未找到）。

> **注意：** ASP.NET Web API 允许在方法名称以 `Get`、`Put`、`Delete` 或 `Post` 开头时省略 HTTP 动词。此约定已在 ASP.NET Core 中移除。如果操作方法未指定 HTTP 动词，则将通过 HTTP `GET` 调用它。

API 控制器的最终端点选择器是可选的 `Consumes` 属性，它指定端点接受的内容类型。请求必须使用匹配的 `Content-Type` 标头，否则将返回 415 不支持的媒体类型错误。以下两个示例端点位于同一个控制器中，用于区分 JSON 和 XML：

```
[HttpPost]
[Consumes("application/json")]
public IActionResult PostJson(IEnumerable<int> values)
    => Ok(new { Consumes = "application/json", Values = values });

[HttpPost]
[Consumes("application/x-www-form-urlencoded")]
public IActionResult PostForm([FromForm] IEnumerable<int> values)
    => Ok(new { Consumes = "application/x-www-form-urlencoded", Values = values });
```

> **注意：** API 控制器还有一个（可选的）路由选择器，涉及版本控制。API 应用程序的版本控制将在[第 32 章](https://doi.org/10.1007/978-1-4842-7869-7_32)中介绍。

## Razor 页面路由中的 HTTP 动词

一旦 Razor 页面被确定为路由的端点，就会使用 HTTP 动词来确定要执行的正确页面处理程序方法。以下 `Delete.cshtml` 页面的代码示例将在 `GET` 请求时执行 `OnGet()` 方法，在 `POST` 请求时执行 `OnPost()` 方法。

```
public class DeleteModel : PageModel
{
    public IActionResult OnGet(int? id)
    {
        //在此处处理 get 请求
    }

    public IActionResult OnPost(int? id)
    {
        //在此处处理 post 请求
    }
}
```

这将在下一章中更深入地介绍。

## 使用路由进行重定向

路由的另一个优点是，您不再需要为网站中的其他页面硬编码 URL。路由条目用于匹配传入请求以及构建 URL。构建 URL 时，会根据当前请求的值添加方案、主机和端口。

在服务器端代码（例如，在控制器的操作方法或 Razor 页面中）进行重定向时，可以使用多种重定向方法将执行路径重定向到另一个端点。表 30-6 显示了三种重定向方法及其最常用的重载。

**表 30-6.** 用于服务器端请求重定向的方法

| 方法 | 含义 |
|--------|-----------------|
| `RedirectToAction()` | 重定向到某个操作。重载参数选项包括：`actionName`、`controllerName`、`routeValues`。如果未提供任何参数，其值将由当前 HTTP 请求提供。 |
| `RedirectToRoute()` | 重定向到命名路由。可以提供可选的路由值。 |
| `RedirectToPage()` | 重定向到 Razor 页面。可以提供可选的路由值。 |

例如，以下代码将请求从 `Delete` 方法重定向到同一控制器中的 `Index` 方法（因为未提供控制器名称）：

```csharp
[HttpPost("{id}")]
public async Task<IActionResult> Delete(int id, Car car)
{
    //此处为相关代码
    return RedirectToAction(nameof(Index));
}
```

## 模型绑定

模型绑定是 ASP.NET Core 使用 HTTP Post 调用中提交的名称-值对为模型赋值的过程。这些值通过表单字段、请求正文（适用于 API 风格控制器）、路由数据、查询字符串参数或上传的文件提交。要绑定到引用类型，名称-值对来自表单值或请求正文，引用类型必须具有公共默认构造函数，并且要绑定的属性必须是公共且可写的。

在赋值时，会在适用情况下使用隐式类型转换（例如，使用 `int` 设置字符串属性值）。如果类型转换失败，该属性将被标记为错误。在更详细地讨论绑定之前，理解 `ModelState` 字典及其在绑定（和验证）过程中的作用非常重要。

### ModelState 字典

`ModelState` 字典包含每个被绑定属性的条目以及模型本身的条目。如果在模型绑定期间发生错误，绑定引擎会将错误添加到该属性的字典条目中，并将 `ModelState.IsValid` 设置为 `false`。如果所有匹配的属性都成功赋值，绑定引擎会将 `ModelState.IsValid` 设置为 `true`。

> **注意** 模型验证（也会设置 `ModelState` 字典条目）发生在模型绑定之后。隐式和显式模型绑定都会自动调用模型的验证。验证将在稍后介绍。

如何处理绑定和/或验证错误取决于应用程序的需求。以下来自 API 端点的代码示例展示了如何从 `ModelState` 获取所有错误、创建一个匿名对象，然后返回一个 `BadRequestObject`（HTTP 状态码 400），并将结果对象以 JSON 格式发送回响应正文中：

```csharp
[HttpPost]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Update(Car entity)
{
    if (!ModelState.IsValid)
    {
        IEnumerable<string> errorList = ModelState.Values.SelectMany(v => v.Errors).Select(e=>e.ErrorMessage);
        var responseContent = 
            new { Message = "一个或多个字段验证错误发生", Errors = errorList };
        apiLogEntry.ResponseContentBody = JsonSerializer.Serialize(responseContent);
        return new BadRequestObjectResult(responseContent);
    }
    //绑定和验证成功，执行方法的其余部分
}
```

### 向 ModelState 字典添加自定义错误

除了绑定和验证引擎添加的属性和错误之外，还可以向 `ModelState` 字典添加自定义错误。错误可以在属性级别或整个模型级别添加。

要为特定属性（例如，`Car` 实体的 `PetName` 属性）添加特定错误，请使用以下代码：`ModelState.AddModelError("PetName","名称是必填项");`

要为整个模型添加错误，请对属性名称使用 `string.Empty`，如下所示：

```
ModelState.AddModelError(string.Empty, $"无法创建记录：{ex.Message}");
```

## 清除 ModelState 字典

有时您可能需要清除 `ModelState` 中的所有值和错误。要重置 `ModelState`，只需调用 `Clear()` 方法，如下所示：

```
ModelState.Clear();
```

这通常与显式验证一起使用，或者当由于过度发布问题而故意省略必需属性时使用。

### 隐式模型绑定