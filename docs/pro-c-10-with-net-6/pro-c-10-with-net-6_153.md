# 第 32 章 ■ 使用 ASP.NET Core 构建 RESTful 服务

在`Swagger`文件夹中创建一个名为`SwaggerDefaultValues.cs`的新类，并将该类更新为以下内容（直接取自示例，仅做了少量清理）：

```csharp
namespace AutoLot.Api.Swagger;

public class SwaggerDefaultValues : IOperationFilter
{
    public void Apply(OpenApiOperation operation, OperationFilterContext context)
    {
        var apiDescription = context.ApiDescription;
        //operation.Deprecated = (operation.Deprecated | apiDescription.IsDeprecated())
        operation.Deprecated |= apiDescription.IsDeprecated();

        foreach (var responseType in context.ApiDescription.SupportedResponseTypes)
        {
            var responseKey = responseType.IsDefaultResponse ? "default" : responseType.StatusCode.ToString();
            var response = operation.Responses[responseKey];

            foreach (var contentType in response.Content.Keys)
            {
                if (responseType.ApiResponseFormats.All(x => x.MediaType != contentType))
                {
                    response.Content.Remove(contentType);
                }
            }
        }

        if (operation.Parameters == null)
        {
            return;
        }

        foreach (var parameter in operation.Parameters)
        {
            var description = apiDescription.ParameterDescriptions.First(p => p.Name == parameter.Name);
            parameter.Description ??= description.ModelMetadata?.Description;

            if (parameter.Schema.Default == null && description.DefaultValue != null)
            {
                var json = JsonSerializer.Serialize(description.DefaultValue, description.ModelMetadata.ModelType);
                parameter.Schema.Default = OpenApiAnyFactory.CreateFromJson(json);
            }

            parameter.Required |= description.IsRequired;
        }
    }
}
```

## `ConfigureSwaggerOptions` 类

接下来要添加的类同样来自 ASP.NET Core 示例，但此处进行了修改以使用`SwaggerApplicationSettings`。在`Swagger`文件夹中创建一个名为`ConfigureSwaggerOptions`的公共类，并使其实现`IConfigureOptions<SwaggerGenOptions>`，如下所示：

```csharp
namespace AutoLot.Api.Swagger;

public class ConfigureSwaggerOptions : IConfigureOptions<SwaggerGenOptions>
{
    public void Configure(SwaggerGenOptions options)
    {
        throw new NotImplementedException();
    }
}
```

在构造函数中，获取`IApiVersionDescriptionProvider`的实例和`SwaggerApplicationSettings`的`OptionsMonitor`，并将它们分别赋值给类级别的变量（粗体代码为示例中的更新部分）：

```csharp
readonly IApiVersionDescriptionProvider _provider;
private readonly SwaggerApplicationSettings _settings;

public ConfigureSwaggerOptions(
    IApiVersionDescriptionProvider provider,
    IOptionsMonitor<SwaggerApplicationSettings> settingsMonitor)
{
    _provider = provider;
    _settings = settingsMonitor.CurrentValue;
}
```

`Configure()`方法遍历 API 的版本，为每个版本生成一个 Swagger 文档。添加以下方法（同样，粗体代码为添加到示例中的部分）：

```csharp
public void Configure(SwaggerGenOptions options)
{
    foreach (var description in _provider.ApiVersionDescriptions)
    {
        options.SwaggerDoc(description.GroupName, CreateInfoForApiVersion(description, _settings));
    }
}

internal static OpenApiInfo CreateInfoForApiVersion(
    ApiVersionDescription description,
    SwaggerApplicationSettings settings)
{
    throw new NotImplementedException();
}
```

`CreateInfoForApiVersion()`方法为每个版本创建一个`OpenApiInfo`对象的实例。`OpenApiInfo`保存应用程序的描述性信息，例如标题、版本信息、描述等。粗体代码要么是为该应用程序硬编码的自定义信息，要么是利用`SwaggerApplicationSettings`来设置配置值：

```csharp
internal static OpenApiInfo CreateInfoForApiVersion(
    ApiVersionDescription description,
    SwaggerApplicationSettings settings)
{
    var versionDesc = settings.Descriptions.FirstOrDefault(x =>
        x.MajorVersion == (description.ApiVersion.MajorVersion ?? 0)
        && x.MinorVersion == (description.ApiVersion.MinorVersion ?? 0)
        && (string.IsNullOrEmpty(description.ApiVersion.Status) || x.Status == description.ApiVersion.Status));

    var info = new OpenApiInfo()
    {
        Title = settings.Title,
        Version = description.ApiVersion.ToString(),
        Description = $"{versionDesc?.Description}",
        Contact = new OpenApiContact() { Name = settings.ContactName, Email = settings.ContactEmail },
        TermsOfService = new System.Uri("https://www.linktotermsofservice.com"),
        License = new OpenApiLicense() { Name = "MIT", Url = new System.Uri("https://opensource.org/licenses/MIT") }
    };

    if (description.IsDeprecated)
    {
        info.Description += " <p><font color='red'> 此 API 版本已弃用。 </font></p> ";
    }

    return info;
}
```

有了这些类之后，在`AddAndConfigureSwagger()`方法中添加以下代码行，以便将`SwaggerGenOptions`注入到 DI 容器中：

```csharp
public static void AddAndConfigureSwagger(
    this IServiceCollection services,
    IConfiguration config,
    string xmlPathAndFile,
    bool addBasicSecurity)
{
    services.Configure<SwaggerApplicationSettings>(config.GetSection(nameof(SwaggerApplicationSettings)));
    services.AddTransient<IConfigureOptions<SwaggerGenOptions>, ConfigureSwaggerOptions>();
}
```

## 更新 `SwaggerGen()` 调用

默认模板仅在`Program.cs`文件的顶级语句中调用了`AddSwaggerGen()`，这仅添加了非常基础的支持。从顶级语句中删除该行，并将其添加到`AddAndConfigureSwagger()`方法中。在以下代码中，启用了注解，设置了`OperationFilter`，并包含了 XML 注释。如果未启用安全性，则方法在此结束。如果请求了安全性，则方法的其余部分为 Swagger UI 添加基本身份验证支持。调用如下所示：

```csharp
services.AddSwaggerGen(c =>
{
    c.EnableAnnotations();
    c.OperationFilter<SwaggerDefaultValues>();
    c.IncludeXmlComments(xmlPathAndFile);

    if (!addBasicSecurity)
    {
        return;
    }

    c.AddSecurityDefinition("basic", new OpenApiSecurityScheme
    {
        Name = "Authorization",
        Type = SecuritySchemeType.Http,
        Scheme = "basic",
        In = ParameterLocation.Header,
        Description = "使用 Bearer 方案的 Basic Authorization 标头。"
    });

    c.AddSecurityRequirement(new OpenApiSecurityRequirement
    {
        {
            new OpenApiSecurityScheme
            {
                Reference = new OpenApiReference
                {
                    Type = ReferenceType.SecurityScheme,
                    Id = "basic"
                }
            },
            new List<string> {}
        }
    });
});
```

## 更新 `UseSwaggerUI()` 调用

最后一步是将`Program.cs`文件中的`UseSwaggerUI()`调用替换为利用我们刚刚构建的所有框架的版本。在调用中，从 DI 容器中检索`IApiVersionDescriptionProvider`的实例，并用于遍历应用程序支持的 API 版本，为每个版本创建一个新的 Swagger UI 端点。

使用以下代码更新对`UseSwaggerUI()`的调用：

```csharp
app.UseSwaggerUI(
    options =>
    {
        using var scope = app.Services.CreateScope();
        var versionProvider = scope.ServiceProvider.GetRequiredService<IApiVersionDescriptionProvider>();
        // 为每个发现的 API 版本构建一个 swagger 端点
        foreach (var description in versionProvider.ApiVersionDescriptions)
        {
            options.SwaggerEndpoint($"/swagger/{description.GroupName}/swagger.json",
                description.GroupName.ToUpperInvariant());
        }
    });
```

## 在 Swagger UI 中查看结果



##### 排版后的内容

现在一切就绪，运行应用程序并查看 Swagger UI。你首先会注意到 UI 中显示的版本是 `0.5`（已弃用的版本）。这是因为 UI 默认显示报告的最低版本。你可以看到版本已弃用的红色提示信息、来自 `SwaggerApplicationSettings` 的描述和联系信息、一个用于授权（基本身份验证）的按钮，并且所有已弃用的端点都显示为灰色并带有删除线字体。需要注意的是，即使端点看起来已禁用，页面仍然完全可用。

所有更新都只是外观上的。查看图 32-5 可以看到 UI 的所有更新：

***图 32-5.** Swagger UI 页面的更新*

现在，使用版本选择器选择版本 `1.0`（图 32-6），你将看到所有端点恢复为正常字体和颜色，并且红色的弃用警告消失了。

![](img/index-1475_1.jpg)

![](img/index-1475_2.jpg)

***图 32-6.** Swagger UI 页面上的版本选择器*

如果你检查 `HTTP Get /api/Values` 端点，可以看到 XML 注释已集成到 UI 中，如图 32-7 所示。

***图 32-7.** 集成到 Swagger UI 中的 XML 文档*

另一个变化在端点列表中。选择版本 `1.0` 后，你可以看到每个端点都有两行（图 32-8）。这是因为应用程序同时启用了 URL 段版本控制和非 URL 段版本控制。

![](img/index-1476_1.jpg)

***图 32-8.** 每个端点有两个条目*

最后要检查的变化与执行端点有关。当展开一个使用 URL 段版本控制的端点（如 `/api/v1/Values`）时，你会看到正常的“试用”按钮，点击后你会看到输入任何 URL 参数（如 `id`）的选项。然而，对于非 URL 段路由的端点（如 `/api/Values`），当你展开该方法时，除了任何 URL 参数外，你还会看到所有可用的版本输入选项（图 32-9）。当你点击“试用”时，你可以选择使用四种方法之一输入 API 版本。

![](img/index-1477_1.jpg)

***图 32-9.** 每个端点有两个条目*

授权按钮将在本章后面介绍。

## API 端点的其他文档选项

还有其他属性可以增强 Swagger 文档。`Produces` 属性指示端点的内容类型。`ProducesResponseType` 属性使用 `StatusCodes` 枚举来指示端点的可能返回代码。更新 `ValuesController` 的 `Get()` 方法，将 `application/json` 指定为返回类型，并指定操作结果将返回 `200 OK`、`400 Bad Request` 或 `401 Unauthorized`。

```csharp
[HttpGet]
[Produces("application/json")]
[ProducesResponseType(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
[ProducesResponseType(StatusCodes.Status401Unauthorized)]
public ActionResult<IEnumerable<string>> Get()
{
    return new string[] {"value1", "value2"};
}
```

虽然 `ProducesResponseType` 属性将响应代码添加到文档中，但信息无法自定义。幸运的是，Swashbuckle 为此目的添加了 `SwaggerResponse` 属性。将 `Get()` 方法更新为以下内容：

```csharp
[HttpGet]
[Produces("application/json")]
[ProducesResponseType(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
[ProducesResponseType(StatusCodes.Status401Unauthorized)]
[SwaggerResponse(200, "The execution was successful")]
```



**[SwaggerResponse(400, "请求无效")]**

**[SwaggerResponse(401, "尝试未授权访问")]**

```
public ActionResult<IEnumerable<string>> Get()
{
    return new string[] {"value1", "value2"};
}
```

在 Swagger 注解被识别并添加到生成的文档之前，必须先启用它们。这些注解已在 `AddAndConfigureSwagger()` 方法中启用。现在，当您查看 Swagger UI 的响应部分时，将看到自定义的消息，如图 32-10 所示。

![](img/index-1479_1.png)

**图 32-10.** Swagger UI 中更新后的响应

> **注意** Swashbuckle 还支持许多其他自定义功能。请查阅 [`github.com/domaindrivendev/Swashbuckle.AspNetCore`](https://github.com/domaindrivendev/Swashbuckle.AspNetCore) 上的文档以获取更多信息。

## 构建 BaseCrudController

AutoLot.Api 应用程序的大部分功能可以归类为以下方法之一：

- `GetOne()`
- `GetAll()`
- `UpdateOne()`
- `AddOne()`
- `DeleteOne()`

主要的 API 方法将在通用的基础 API 控制器中实现。通过添加以下内容来更新 `GlobalUsings.cs` 文件：

```
global using AutoLot.Dal.Exceptions;
global using AutoLot.Dal.Repos;
global using AutoLot.Dal.Repos.Base;
global using AutoLot.Dal.Repos.Interfaces;
global using AutoLot.Models.Entities;
global using AutoLot.Models.Entities.Base;
```

接下来，在 `Controllers` 目录中创建一个名为 `Base` 的新文件夹。在此文件夹中，添加一个名为 `BaseCrudController.cs` 的新类，并将类定义更新为以下内容：

```
namespace AutoLot.Api.Controllers.Base
[ApiController]
[Route("api/[controller]")]
[Route("api/v{version:apiVersion}/[controller]")]
public abstract class BaseCrudController<TEntity, TController> : ControllerBase
    where TEntity : BaseEntity, new()
    where TController : class
{
    //实现代码写在这里
}
```

将以下全局 using 语句添加到 `GlobalUsings.cs` 文件中：

```
global using AutoLot.Api.Controllers.Base;
```

该类是公共且抽象的，并继承自 `ControllerBase`。该类接受两个泛型参数。第一个类型被约束为派生自 `BaseEntity` 并具有默认构造函数，第二个类型必须是类（用于日志框架）。如前所述，当 `ApiController` 特性添加到基类时，派生控制器将获得该特性提供的功能。

### 构造函数

下一步是添加两个受保护的类级变量：一个用于保存 `IRepo<TEntity>` 的实例，另一个用于保存 `IAppLogging<TController>` 的实例。这两个变量都应通过构造函数进行设置。

```
protected readonly IBaseRepo<TEntity> MainRepo;
protected readonly IAppLogging<TController> Logger;

protected BaseCrudController(IAppLogging<TController> logger, IBaseRepo<TEntity> repo)
{
    MainRepo = repo;
    Logger = logger;
}
```

仓库的实体类型与派生控制器的实体类型相匹配。例如，`CarsController` 将使用 `CarRepo`。这允许在派生控制器中执行特定类型的工作，同时将简单的 CRUD 操作封装在基础控制器中。

### Get 方法

共有四个 HTTP Get 方法：`GetOnBad()`、`GetOneFuture()`、`GetOne()` 和 `GetAll()`。在此应用中，假设 `GetOneBad()` 方法已作为 0.5 版本的一部分被弃用。`GetOneFuture()` 是下一个测试版（2.0-Beta）的一部分，而 `GetOne()` 和 `GetAll()` 方法是 1.0 生产版 API 的一部分。

像这样添加 `GetAllBad()` 方法：

```
/// <summary>
/// 不要使用此方法。会发生不好的事情
/// </summary>
/// <returns>所有记录</returns>
[Produces("application/json")]
[ProducesResponseType(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
[ProducesResponseType(StatusCodes.Status401Unauthorized)]
```


```csharp
[SwaggerResponse(200, "执行成功")]
[SwaggerResponse(400, "请求无效")]
[SwaggerResponse(401, "尝试未授权访问")]
[ApiVersion("0.5", Deprecated = true)]
[HttpGet]
public ActionResult<IEnumerable<TEntity>> GetAllBad()
{
    throw new Exception("我说过不要用这个");
}
```

> **注意**：当某个版本被标记为已弃用时，必须在应用程序的所有 `ApiVersion` 属性中添加 `Deprecated` 标志，以确保 Swagger 能正确报告版本信息。

接下来，像这样添加 `GetAllFuture()` 的未来实现：

```csharp
/// <summary>
/// 快速获取所有记录（待实现）
/// </summary>
/// <returns>所有记录</returns>
[Produces("application/json")]
[ProducesResponseType(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
[ProducesResponseType(StatusCodes.Status401Unauthorized)]
[SwaggerResponse(200, "执行成功")]
[SwaggerResponse(400, "请求无效")]
[SwaggerResponse(401, "尝试未授权访问")]
[ApiVersion("2.0-Beta")]
[HttpGet]
public ActionResult<IEnumerable<TEntity>> GetAllFuture()
{
    throw new NotImplementedException("正在开发中");
}
```

现在开始构建真正的获取方法。首先添加 `GetAll()` 方法。此方法作为派生控制器获取所有记录路由的端点（例如 `/Cars`）。

```csharp
/// <summary>
/// 获取所有记录
/// </summary>
/// <returns>所有记录</returns>
[Produces("application/json")]
[ProducesResponseType(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
[ProducesResponseType(StatusCodes.Status401Unauthorized)]
[SwaggerResponse(200, "执行成功")]
[SwaggerResponse(400, "请求无效")]
[SwaggerResponse(401, "尝试未授权访问")]
[ApiVersion("1.0")]
[HttpGet]
public ActionResult<IEnumerable<TEntity>> GetAll()
{
    return Ok(MainRepo.GetAllIgnoreQueryFilters());
}
```

下一个方法根据作为必需路由参数传入的 `id`（例如 `/Cars/5`）获取单条记录。

```csharp
/// <summary>
/// 获取单条记录
/// </summary>
/// <param name="id">记录的主键</param>
/// <returns>单条记录</returns>
[Produces("application/json")]
[ProducesResponseType(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status204NoContent)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
[ProducesResponseType(StatusCodes.Status401Unauthorized)]
[SwaggerResponse(200, "执行成功")]
[SwaggerResponse(204, "无内容")]
[SwaggerResponse(400, "请求无效")]
[SwaggerResponse(401, "尝试未授权访问")]
[ApiVersion("1.0")]
[HttpGet("{id}")]
public ActionResult<TEntity> GetOne(int id)
{
    var entity = MainRepo.Find(id);
    if (entity == null)
    {
        return NoContent();
    }
    return Ok(entity);
}
```

路由值会自动分配给 `id` 参数（隐式 `[FromRoute]`）。

## `UpdateOne` 方法

HTTP `Put` 动词表示对记录的更新。此处列出该方法，随后进行说明：

```csharp
/// <summary>
/// 更新单条记录
/// </summary>
/// <remarks>
/// 示例请求体：
/// <pre>
/// {
///     "Id": 1,
///     "TimeStamp": "AAAAAAAAB+E="
///     "MakeId": 1,
///     "Color": "Black",
///     "PetName": "Zippy",
///     "MakeColor": "VW (Black)",
/// }
/// </pre>
/// </remarks>
/// <param name="id">要更新的记录的主键</param>
/// <param name="entity">要更新的实体</param>
/// <returns>单条记录</returns>
[Produces("application/json")]
[ProducesResponseType(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
[ProducesResponseType(StatusCodes.Status401Unauthorized)]
[SwaggerResponse(200, "执行成功")]
[SwaggerResponse(400, "请求无效")]
[SwaggerResponse(401, "尝试未授权访问")]
[HttpPut("{id}")]
[ApiVersion("1.0")]
public IActionResult UpdateOne(int id, TEntity entity)
{
    if (id != entity.Id)
    {
        return BadRequest();
    }
    if (!ModelState.IsValid)
    {
```


```csharp
return ValidationProblem(ModelState);
}

try
{
    MainRepo.Update(entity);
}
catch (CustomException ex)
{
    //This shows an example with the custom exception
    //Should handle more gracefully
    return BadRequest(ex);
}
catch (Exception ex)
{
    //Should handle more gracefully
    return BadRequest(ex);
}
return Ok(entity);
```

该方法首先根据派生控制器的路由，将路由设置为一个 `HttpPut` 请求，并包含必需的 `Id` 路由参数。路由值被赋值给 `id` 参数（隐式 `[FromRoute]`），而实体则从请求体中获取（隐式 `[FromBody]`）。

该方法会检查路由值（`id`）是否与请求体中的 `id` 匹配。如果不匹配，则返回 `BadRequest`。如果匹配，则进行显式的 `ModelState` 有效性检查。如果 `ModelState` 无效，则会向客户端返回 400（`BadRequest`）状态码。请记住，如果通过 `ApiController` 属性启用了隐式检查，则无需进行显式的 `ModelState` 有效性检查。

如果至此一切顺利，则使用仓库来更新记录。如果更新因异常而失败，则向客户端返回 400。如果全部成功，则向客户端返回 200（`OK`）状态码，并将更新后的记录作为响应体传递。

> **注意** 此示例（以及其余示例）中的异常处理非常不充分。生产应用程序应利用您在本章之前学到的所有知识以及异常过滤器（本章稍后介绍），根据需求优雅地处理问题。

## `AddOne` 方法

HTTP `Post` 动词表示插入一条记录。该方法如下所示，随后是解释：

```csharp
/// <summary>
/// Adds a single record
/// </summary>
/// <remarks>
/// Sample body:
/// <pre>
/// {
///   "Id": 1,
///   "TimeStamp": "AAAAAAAAB+E="
///   "MakeId": 1,
///   "Color": "Black",
///   "PetName": "Zippy",
///   "MakeColor": "VW (Black)",
/// }
/// </pre>
/// </remarks>
/// <returns>Added record</returns>
[Produces("application/json")]
[ProducesResponseType(StatusCodes.Status201Created)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
[ProducesResponseType(StatusCodes.Status401Unauthorized)]
[SwaggerResponse(201, "The execution was successful")]
[SwaggerResponse(400, "The request was invalid")]
[SwaggerResponse(401, "Unauthorized access attempted")]
[HttpPost]
[ApiVersion("1.0")]
public ActionResult<TEntity> AddOne(TEntity entity)
{
    if (!ModelState.IsValid)
    {
        return ValidationProblem(ModelState);
    }

    try
    {
        MainRepo.Add(entity);
    }
    catch (Exception ex)
    {
        return BadRequest(ex);
    }

    return CreatedAtAction(nameof(GetOne), new { id = entity.Id }, entity);
}
```

该方法首先将路由定义为 HTTP `Post`。由于这是一条新记录，因此没有路由参数。如果 `ModelState` 有效且仓库成功添加了记录，则响应为 `CreatedAtAction()`。这会向客户端返回 HTTP 201 状态码，并将新创建实体的 URL 作为 `Location` 标头值。响应体是新增实体的 JSON 格式。

## `DeleteOne` 方法

HTTP `Delete` 动词表示删除一条记录。一旦从请求体内容中创建了实例，就使用仓库来处理删除操作。完整方法如下所示：

```csharp
/// <summary>
/// Deletes a single record
/// </summary>
/// <remarks>
/// Sample body:
/// <pre>
/// {
///   "Id": 1,
///   "TimeStamp": "AAAAAAAAB+E="
/// }
/// </pre>
/// </remarks>
/// <returns>Nothing</returns>
[Produces("application/json")]
[ProducesResponseType(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
[ProducesResponseType(StatusCodes.Status401Unauthorized)]
[SwaggerResponse(200, "The execution was successful")]
[SwaggerResponse(400, "The request was invalid")]
[SwaggerResponse(401, "Unauthorized access attempted")]
[HttpDelete("{id}")]
[ApiVersion("1.0")]
public ActionResult<TEntity> DeleteOne(int id, TEntity entity)
{
```



