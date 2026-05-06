# 第 32 章 ■ 使用 ASP.NET Core 构建 RESTful 服务

```csharp
if (id != entity.Id)
{
    return BadRequest();
}

try
{
    MainRepo.Delete(entity);
}
catch (Exception ex)
{
    //应更优雅地处理异常
    return new BadRequestObjectResult(ex.GetBaseException()?.Message);
}

return Ok();
```

该方法首先将路由定义为 HTTP Delete 请求，并将`id`作为必需的路由参数。路由中的`id`与请求体中实体其余部分携带的`id`进行比较，如果不匹配，则返回`BadRequest`。如果仓库成功删除记录，则响应为`OK`；如果出现错误，则响应为`BadRequest`。

如果你还记得 EF Core 章节的内容，实体仅凭其主键和时间戳值即可被删除。这样无需在请求中发送整个实体即可完成删除。如果客户端使用这种仅发送`Id`和`TimeStamp`的简化版本，那么当启用了隐式`ModelState`检查且其余属性存在验证检查时，此方法将会失败。

最后一步，更新`GlobalUsings.cs`文件中的全局 using 语句，添加以下内容：

```csharp
global using AutoLot.Api.Controllers.Base;
```

## CarsController

`AutoLot.Api`应用需要一个额外的 HTTP Get 方法，用于根据`Make`值获取`Car`记录。该方法将放入一个名为`CarsController`的新类中。在`Controllers`文件夹中创建一个名为`CarsController`的新空 API 控制器。`CarsController`继承自`BaseCrudController`，其构造函数接收特定实体的仓库实例和日志记录器实例。以下是控制器的初始布局：

```csharp
namespace AutoLot.Api.Controllers

public class CarsController : BaseCrudController<Car, CarsController>
{
    public CarsController(IAppLogging<CarsController> logger, ICarRepo repo) :
        base(logger, repo)
    {
    }
}
```

`CarsController`通过另一个操作方法扩展了基类，该方法用于获取特定制造商的所有汽车。添加以下代码，随后将进行解释：

```csharp
/// <summary>
/// 根据制造商获取所有汽车
/// </summary>
/// <returns>某个制造商的所有汽车</returns>
/// <param name="id">制造商的主键</param>
[Produces("application/json")]
[ProducesResponseType(StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status400BadRequest)]
[ProducesResponseType(StatusCodes.Status401Unauthorized)]
[SwaggerResponse(200, "执行成功")]
[SwaggerResponse(400, "请求无效")]
[SwaggerResponse(401, "尝试未授权访问")]
[HttpGet("bymake/{id?}")]
[ApiVersion("1.0")]
public ActionResult<IEnumerable<Car>> GetCarsByMake(int? id)
{
    if (id.HasValue && id.Value > 0)
    {
        return Ok(((ICarRepo)MainRepo).GetAllBy(id.Value));
    }
    return Ok(MainRepo.GetAllIgnoreQueryFilters());
}
```

HTTP Get 属性通过`bymake`常量扩展了路由，然后是可选的用于筛选的制造商`id`，例如：

`https://localhost:5021/api/cars/bymake/5`

接下来，它检查是否传入了`id`值。如果没有，则获取所有车辆。如果传入了值，则使用`CarRepo`的`GetAllBy()`方法按制造商获取汽车。由于基类的`MainRepo`受保护属性被定义为`IRepo<TEntity>`，因此必须将其强制转换为`ICarRepo`接口。

## 其余控制器

其余特定于实体的控制器都继承自`BaseCrudController`，但未添加任何额外功能。在`Controllers`文件夹中再添加七个空的 API 控制器，分别命名为`CarDriversController`、`CreditRisksController`、`CustomersController`、`DriversController`、`MakesController`、`OrdersController`和`RadiosController`。其余控制器如下所示：

```csharp
//CarDriversController
namespace AutoLot.Api.Controllers;

public class CarDriversController : BaseCrudController<CarDriver, CarDriversController>
{
    public CarDriversController(IAppLogging<CarDriversController> logger,
        ICarDriverRepo repo) : base(logger, repo)
    {
    }
}

//CreditRisksController.cs
namespace AutoLot.Api.Controllers;
```


```csharp
public class CreditRisksController : BaseCrudController<CreditRisk, CreditRisksController>
{
    public CreditRisksController(IAppLogging<CreditRisksController> logger, ICreditRiskRepo repo)
        : base(logger, repo)
    {
    }
}
```

```csharp
//CustomersController.cs
namespace AutoLot.Api.Controllers;
public class CustomersController : BaseCrudController<Customer, CustomersController>
{
    public CustomersController(IAppLogging<CustomersController> logger, ICustomerRepo repo)
        : base(logger, repo)
    {
    }
}
```

```csharp
//DriversController.cs
namespace AutoLot.Api.Controllers;
public class DriversController : BaseCrudController<Driver, DriversController>
{
    public DriversController(IAppLogging<DriversController> logger, IDriverRepo repo)
        : base(logger, repo)
    {
    }
}
```

```csharp
//MakesController.cs
namespace AutoLot.Api.Controllers;
public class MakesController : BaseCrudController<Make, MakesController>
{
    public MakesController(IAppLogging<MakesController> logger, IMakeRepo repo)
        : base(logger, repo)
    {
    }
}
```

```csharp
//OrdersController.cs
namespace AutoLot.Api.Controllers;
public class OrdersController : BaseCrudController<Order, OrdersController>
{
    public OrdersController(IAppLogging<OrdersController> logger, IOrderRepo repo)
        : base(logger, repo)
    {
    }
}
```

```csharp
//RadiosController.cs
namespace AutoLot.Api.Controllers;
public class RadiosController : BaseCrudController<Radio, RadiosController>
{
    public RadiosController(IAppLogging<RadiosController> logger, IRadioRepo repo)
        : base(logger, repo)
    {
    }
}
```

至此，所有控制器已创建完毕，你可以使用 Swagger UI 测试所有功能。如果需要添加/更新/删除记录，请在 `appsettings.development.json` 文件中将 `RebuildDataBase` 值更新为 `true`。

```json
{
  ...
  "RebuildDataBase": true,
  ...
}
```

##### 异常过滤器

当 Web API 应用程序发生异常时，不会显示错误页面，因为客户端通常是另一个应用程序而非人类用户。任何信息都必须以 JSON 格式与 HTTP 状态码一起发送。如第 [30](https://doi.org/10.1007/978-1-4842-7869-7_30) 章所述，可以创建在未处理异常发生时运行的过滤器。过滤器可以全局应用，也可以在控制器级别或操作级别应用。对于此应用程序，我们将构建一个异常过滤器，用于返回格式化的 JSON（同时返回 HTTP 500），并在站点以调试模式运行时包含堆栈跟踪信息。

> **注意** 过滤器是 .NET Core 的一个极其强大的功能。在本章中，我们仅探讨异常过滤器，但还可以创建更多类型的过滤器，这些过滤器在构建 ASP.NET Core 应用程序时可以节省大量时间。有关过滤器的完整信息，请参阅 [`docs.microsoft.com/en-us/aspnet/core/mvc/controllers/filters`](https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/filters) 上的文档。

### 创建 `CustomExceptionFilter`

在创建过滤器之前，先将以下全局 using 语句添加到 `GlobalUsings.cs` 文件中：

```csharp
global using Microsoft.AspNetCore.Mvc.Filters;
```

创建一个名为 `Filters` 的新目录，并在该目录中添加一个名为 `CustomExceptionFilterAttribute.cs` 的新类。将类改为 `public` 并继承自 `ExceptionFilterAttribute`。重写 `OnException()` 方法，如下所示：

```csharp
namespace AutoLot.Api.Filters
public class CustomExceptionFilterAttribute : ExceptionFilterAttribute
{
    public override void OnException(ExceptionContext context)
    {
        //实现代码写在这里
    }
}
```

与 ASP.NET Core 中大多数具有前后事件处理程序的过滤器不同，异常过滤器只有一个处理程序：`OnException()`（或 `OnExceptionAsync()`）。此处理程序有一个参数 `ExceptionContext`。该参数提供了对 `ActionContext` 以及所抛出异常的访问。

过滤器也参与依赖注入，允许在代码中访问容器中的任何项。在此示例中，我们需要将 `IWebHostEnvironment` 的实例注入到过滤器中。这将用于确定运行时环境。如果环境是 `Development`，则响应还应包含堆栈跟踪。添加一个类级变量来保存 `IWebHostEnvironment` 的实例，并添加构造函数，如下所示：

```csharp
private readonly IWebHostEnvironment _hostEnvironment;

public CustomExceptionFilterAttribute(IWebHostEnvironment hostEnvironment)
{
    _hostEnvironment = hostEnvironment;
}
```

`OnException()` 事件处理程序中的代码会检查所抛出异常的类型，并构建适当的响应。如果环境是 `Development`，则堆栈跟踪会包含在响应消息中。构建一个包含要发送给调用请求的值的动态对象，并在 `IActionResult` 中返回。更新后的方法如下所示：

```csharp
public override void OnException(ExceptionContext context)
{
    var ex = context.Exception;
    string stackTrace = _hostEnvironment.IsDevelopment() ? context.Exception.StackTrace : string.Empty;
    string message = ex.Message;
    string error;
    IActionResult actionResult;

    switch (ex)
    {
        case DbUpdateConcurrencyException ce:
            //返回 400
            error = "并发问题。";
            actionResult = new BadRequestObjectResult(
                new {Error = error, Message = message, StackTrace = stackTrace});
            break;

        default:
            error = "一般错误。";
            actionResult = new ObjectResult(
                new {Error = error, Message = message, StackTrace = stackTrace})
            {
                StatusCode = 500
            };
            break;
    }

    //context.ExceptionHandled = true; //如果取消注释此行，异常将被吞没
    context.Result = actionResult;
}
```

如果你希望异常过滤器吞没异常并将响应设置为 200（例如，记录错误但不返回给客户端），请在设置 `Result` 之前添加以下行（在上面的示例中已注释掉）：

```csharp
context.ExceptionHandled = true;
```

最后，将以下全局 using 语句添加到 `GlobalUsings.cs` 文件中：

```csharp
global using AutoLot.Api.Filters;
```

### 应用过滤器

提醒一下，过滤器可以应用于操作方法、控制器或全局应用于应用程序。过滤器的*前置*代码从外向内执行（全局、控制器、操作方法），而过滤器的*后置*代码从内向外执行（操作方法、控制器、全局）。对于异常过滤器，`OnException()` 在操作方法执行后触发。

在应用程序级别添加过滤器是通过 `Program.cs` 文件顶部语句中的 `AddControllers()` 方法完成的。打开该文件并将 `AddControllers()` 方法更新为以下内容：

```csharp
builder.Services.AddControllers(config =>
{
    config.Filters.Add(new CustomExceptionFilterAttribute(builder.Environment));
})
.AddJsonOptions(options =>
{
    //为简洁起见省略
})
.ConfigureApiBehaviorOptions(options =>
{
    //为简洁起见省略
});
```

### 测试异常过滤器

要测试异常过滤器，请运行应用程序并使用 Swagger 调用其中一个已弃用的 `Get()` 方法（例如 `/api/CarDrivers`）。Swagger UI 中的响应正文应与以下输出匹配（列表中已省略堆栈跟踪）：

```json
{
    "Error": "一般错误。",
    "Message": "我说过不要用这个",
    "StackTrace": "<已省略>"
}
```

## 添加跨域请求支持

API 应制定策略，允许或阻止来自其他服务器的客户端与 API 通信。这类请求称为*跨域请求*（CORS）。虽然在纯 ASP.NET Core 环境中本地运行时不需要此功能，但希望与 API 通信的 JavaScript 框架需要它，即使所有内容都在本地运行也是如此。


