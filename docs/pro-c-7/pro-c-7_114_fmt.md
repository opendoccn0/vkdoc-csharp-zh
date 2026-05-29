# `ModelBinder`

用于覆盖默认模型绑定器（用于自定义模型绑定）。

对于 ASP.NET Core 服务应用程序，通常会使用`FromRoute`和`FromBody`特性。

## 构建 AutoLotAPI_Core2

是时候构建`AutoLotAPI_Core2`了。本节中的内容不会让您感到意外。您在第 33 章中学到的关于 ASP.NET Core 项目配置、依赖注入、控制器和操作的所有知识仍然适用。本节的大部分内容与设置`AutoLotMVC_Core2`项目类似。

### 添加连接字符串

打开`appsettings.Development.json`文件，按如下方式包含您的连接字符串（这应与第 32 章和第 33 章中使用的连接字符串匹配）：

```json
{
"Logging": {
"IncludeScopes": false,
"LogLevel": {
"Default": "Debug",
"System": "Information",
"Microsoft": "Information"
}
},
"ConnectionStrings": {
"AutoLot": "server=(LocalDb)\\MSSQLLocalDB;database=AutoLotCore2;integrated security=True;MultipleActiveResultSets=True;App=EntityFramework;"
}
}
```

### 更新 Program.cs 文件以进行数据初始化

就像在`AutoLotMVC_Core2`中一样，`Program.cs`文件是放置数据初始化代码的位置。在`Program.cs`文件顶部添加以下`using`语句：

```csharp
using AutoLotDAL_Core2.DataInitialization;
using AutoLotDAL_Core2.EF;
using Microsoft.Extensions.DependencyInjection;
```

现在，将`Main()`方法中的代码更新为以下内容：

```csharp
var webHost = BuildWebHost(args);
using (var scope = webHost.Services.CreateScope())
{
var services = scope.ServiceProvider;
var context = services.GetRequiredService<AutoLotContext>();
MyDataInitializer.RecreateDatabase(context);
MyDataInitializer.InitializeData(context);
}
webHost.Run();
```

> **注意**：如果您现在尝试运行项目，它将失败，因为依赖注入容器尚未配置。这将在下一步完成。

### 更新 Startup.cs 文件

ASP.NET Core 服务中的`Startup.cs`文件的自定义程度低于 Web 应用程序。一些差异相当明显；例如，任何与 UI 相关的内容都被移除了。您会注意到`Configure()`方法没有创建路由表。这是因为服务应用程序通常依赖属性路由而不是路由表。

打开`Startup.cs`文件，并将`using`语句更新为以下内容：

```csharp
using AutoLotDAL_Core2.EF;
using AutoLotDAL_Core2.Repos;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Diagnostics;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
```

#### 更新构造函数

构造函数也可以接受`IHostingEnvironment`的实例，这将在本章后面用到。添加一个`private readonly`变量来保存此实例，并将构造函数更新为以下内容：

```csharp
private readonly IHostingEnvironment _env;
public Startup(IConfiguration configuration, IHostingEnvironment env)
{
_env = env;
Configuration = configuration;
}
```

#### 更新 ConfigureServices() 方法

您已经将`services.AddMvc()`方法调用更新为使用 Web API 2.2 JSON 解析器，如下所示：

```csharp
services.AddMvc()
.AddJsonOptions(options =>
{
//Revert to PascalCasing for JSON handling
options.SerializerSettings.ContractResolver = new DefaultContractResolver();
});
```

下一个任务是配置`AutoLotContext`并将`IInventoryRepo`添加到依赖注入容器。

#### 配置 AutoLotContext 和 InventoryRepo 以支持依赖注入

ASP.NET Core 服务也支持`DbContext`类的池化。在调用`services.AddMvc()`之后添加以下代码：

```csharp
services.AddDbContextPool<AutoLotContext>(
options => options.UseSqlServer(Configuration.GetConnectionString("AutoLot"),
o => o.EnableRetryOnFailure())
.ConfigureWarnings(warnings => warnings.Throw(RelationalEventId.QueryClientEvaluationWarning)));
```

在`AutoLotContext`配置之后添加一行新代码，将`InventoryRepo`添加到依赖注入容器：

```csharp
services.AddScoped<IInventoryRepo, InventoryRepo>();
```

### 添加应用程序范围的异常处理

ASP.NET Core 支持像 MVC 5 和 Web API 2.2 一样的过滤器，在创建服务应用程序时，添加全局的`ExceptionFilter`来封装服务的错误处理会很有帮助。

#### 添加 AutoLotExceptionFilter

右键单击`AutoLotAPI_Core2`项目，添加一个名为`Filters`的新文件夹。在此文件夹中，添加一个名为`AutoLotExceptionFilter`的新类。将`using`语句更新为匹配以下内容：

```csharp
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using Microsoft.EntityFrameworkCore;
```

使该类为公共类并实现`IExceptionFilter`接口。`IExceptionFilter`接口有一个方法`OnException()`，当抛出未处理的异常时会触发该方法。将类更新如下：

```csharp
public class AutoLotExceptionFilter:IExceptionFilter
{
public void OnException(ExceptionContext context)
{
}
}
```

此过滤器的目标本质上是复制 ASP.NET Core Web 应用程序中的开发者异常页面。如果环境是开发环境，则过滤器应返回堆栈跟踪和完整的异常详细信息（JSON 格式）。如果环境不是开发环境，则过滤器应返回一条友好的消息，不包含所有技术细节。

要确定运行时环境，您将利用`IHostingEnvironment`接口的实例，该实例将通过构造函数注入传入。这将用于分配一个名为`_isDevelopment`的布尔类级别变量的值。按如下方式添加变量和构造函数：

```csharp
private readonly bool _isDevelopment;
public AutoLotExceptionFilter(IHostingEnvironment env)
{
_isDevelopment = env.IsDevelopment();
}
```

# 在`OnException()`方法中实现异常处理

在`OnException()`方法中，从`ExceptionContext`中检索实际异常。这使您可以获取堆栈跟踪并确定发生的确切错误。在此示例过滤器中，您将检查`DbUpdateConcurrencyException`异常作为特殊情况，并以相同方式处理所有其他异常。

方法的其余部分将`IActionResult`构建为`BadRequestObjectResult`（用于并发错误）或通用的`ObjectResult`（用于所有其他错误）。将方法更新为以下内容：

```csharp
public void OnException(ExceptionContext context)
{
    var ex = context.Exception;
    string stackTrace = (_isDevelopment) ? context.Exception.StackTrace : string.Empty;
    IActionResult actionResult;
    string message = ex.Message;
    if (ex is DbUpdateConcurrencyException)
    {
        //Returns a 400
        if (!_isDevelopment)
        {
            message = "There was an error updating the database. Another user has altered the record.";
        }
        actionResult = new BadRequestObjectResult(
            new { Error = "Concurrency Issue.", Message = ex.Message, StackTrace = stackTrace });
    }
    else
    {
        if (!_isDevelopment)
        {
            message = "There was an unknown error. Please try again.";
        }
        actionResult = new ObjectResult(
            new { Error = "General Error.", Message = ex.Message, StackTrace = stackTrace })
        {
            StatusCode = 500
        };
    }
    context.Result = actionResult;
}
```

## 注册异常过滤器

现在您需要向 MVC 框架注册该过滤器。打开`Startup.cs`文件，并添加以下`using`语句：

```csharp
using AutoLotAPI_Core2.Filters;
```

接下来，导航到`ConfigureServices()`方法，并将`services.AddMvc()`调用更新为以下内容：

```csharp
services.AddMvc(config =>
{
    config.Filters.Add(new AutoLotExceptionFilter(_env));
})
.AddJsonOptions(options =>
{
    //Revert to PascalCasing for JSON handling
    options.SerializerSettings.ContractResolver = new DefaultContractResolver();
});
```

现在，应用程序管道中任何未处理的错误都将被`AutoLotExceptionFilter`捕获。

## 添加 Inventory 控制器

右键单击`Controllers`文件夹，然后选择**添加 ➤ 控制器**，如图 34-3 所示。

![A340876_8_En_34_Fig3_HTML.jpg](img/A340876_8_En_34_Fig3_HTML.jpg)

**图 34-3.** 启动“添加新控制器”脚手架对话框

同样，如果这是你第一次为项目执行此操作，系统将提示你添加脚手架依赖项，如图 34-4 所示。选择**最小依赖项**选项，然后单击**添加**。

![A340876_8_En_34_Fig4_HTML.jpg](img/A340876_8_En_34_Fig4_HTML.jpg)

**图 34-4.** 添加脚手架依赖项

与 ASP.NET Core Web 应用程序一样，此向导会创建`ScaffoldingReadMe.txt`文件，并添加以下包（如果项目文件中尚不存在）：

要添加控制器，再次右键单击`Controllers`文件夹，然后选择**添加 ➤ 控制器**。选择**“使用 Entity Framework 的 API 控制器操作”**，如图 34-5 所示。

![A340876_8_En_34_Fig5_HTML.jpg](img/A340876_8_En_34_Fig5_HTML.jpg)

**图 34-5.** “添加脚手架”对话框

这将弹出另一个对话框，用于选择模型和上下文，并为控制器命名。图 34-6 显示了完成后的向导。单击**添加**继续。

![A340876_8_En_34_Fig6_HTML.jpg](img/A340876_8_En_34_Fig6_HTML.jpg)

**图 34-6.** 选择模型和上下文并为控制器命名

与 ASP.NET Core Web 应用程序向导一样，这会在`Controllers`文件夹中创建`InventoryController`类。

## 删除 `InventoryExists()` 方法

此方法在你的代码版本中未使用，因此你可以将其从控制器中删除。

## 更新 `InventoryController`

向导创建了一个直接针对`AutoLotContext`进行编码的控制器。对控制器的大部分更改涉及将`AutoLotContext`替换为`InventoryRepo`。

检查控制器顶部的属性：

```csharp
[Produces("application/json")]
```

这是一个筛选器，指定从此控制器返回的所有内容都将格式化为 JSON。ASP.NET Core 默认将控制器返回的数据格式化为 JSON，但客户端可以使用 Accept 标头覆盖此设置。`Produces`属性可防止客户端请求其他格式。

下一个属性定义此控制器的路由：

```csharp
[Route("api/Inventory")]
```

### 更新 Using 语句

将以下`using`语句添加到文件顶部：

```csharp
using AutoLotDAL_Core2.Models;
using AutoLotDAL_Core2.Repos;
using AutoMapper;
using Newtonsoft.Json;
```

### 更新构造函数

在“添加控制器向导”中，你选择了`AutoLotContext`作为数据源。虽然这可行，但你希望改用`InventoryRepo`。将私有变量和构造函数更新为以下内容：

```csharp
private readonly IInventoryRepo _repo;
public InventoryController(IInventoryRepo repo)
{
    _repo = repo;
}
```

接下来，你需要配置 AutoMapper 以清除所有导航属性，就像你在第 30 章中对 Web API 2.2 项目所做的那样。将以下代码添加到构造函数中：

```csharp
Mapper.Initialize(
    cfg =>
    {
        cfg.CreateMap<Inventory, Inventory>().ForMember(x => x.Orders, opt => opt.Ignore());
    });
```

AutoMapper 将用于多个操作方法中。

### 更新 `GetCars()` 操作方法

`GetCars()`操作方法的更新分为两步。首先，将对`AutoLotContext`的调用替换为对`InventoryRepo GetAll()`方法的调用。其次，使用 AutoMapper 删除所有导航属性实例。请记住，EF Core 不支持延迟加载，因此除非你指定包含相关数据（你没有这样做），否则当 JSON 序列化程序尝试返回`Inventory`记录时，你将遇到错误。有关更多信息，请参阅第 30 章，其中对此进行了更详细的讨论。将方法更新为以下内容：

```csharp
// GET: api/Inventory
[HttpGet]
public IEnumerable<Inventory> GetCars()
{
    var inventories = _repo.GetAll();
    return Mapper.Map<List<Inventory>, List<Inventory>>(inventories);
}
```

### 更新 `GetInventory()` 操作方法

## 更新 `GetInventory()` 操作方法

`GetInventory()` 操作方法有多个更新。首先，命名路由（稍后将在控制器中使用）。在 ASP.NET Core 属性路由中，你可以在 HTTP 谓词声明中命名路由。将属性更新为：

```csharp
[HttpGet("{id}", Name = "DisplayRoute")]
```

接下来，更新方法以使用 `InventoryRepo`，然后返回清理后的 `Inventory` 记录（使用 `AutoMapper`）作为 HTTP OK 状态消息的内容。请注意，这使用了基类 `Controller` 的辅助方法之一，即 `Ok()` 方法。完整的操作方法如下所示：

```csharp
// GET: api/Inventory/5
[HttpGet("{id}", Name = "DisplayRoute")]
public async Task<IActionResult> GetInventory([FromRoute] int id)
{
    Inventory inventory = _repo.GetOne(id);
    if (inventory == null)
    {
        return NotFound();
    }
    return Ok(Mapper.Map<Inventory>(inventory));
}
```

请注意使用 `FromRoute` 参数来确保 `id` 是从路由传递的，而不是从任何其他源传递的。

### 更新 `PutInventory()` 操作方法

在 HTTP 术语中，PUT 是对现有记录的更新。`PutInventory()` 操作方法从路由中获取要更新的记录的 `id` 参数，并从请求消息的正文中获取 `Inventory` 记录的值（包括 `id` 参数）。该方法检查模型状态是否有效（利用模型绑定器的验证系统），然后确认路由中的 `id` 参数与消息正文中 `Inventory` 记录的 `id` 参数相同。如果其中任何一项检查失败，该方法将使用基类 `Controller` 中的 `BadRequest()` 辅助方法返回 HTTP 响应。

对此方法的简单更改是删除使用 `AutoLotContext` 更新记录的代码，并将其替换为 `InventoryRepo` 的 `Update()` 方法。完整方法如下所示：

```csharp
// PUT: api/Inventory/5
[HttpPut("{id}")]
public async Task<IActionResult> PutInventory([FromRoute] int id, [FromBody] Inventory inventory)
{
    if (!ModelState.IsValid)
    {
        return BadRequest(ModelState);
    }
    if (id != inventory.Id)
    {
        return BadRequest();
    }
    _repo.Update(inventory);
    return NoContent();
}
```

你删除了错误处理代码，因为 `AutoLotExceptionFilter` 将捕获任何异常，并通过返回适当的 JSON（基于环境）来处理它们。

### 更新 `PostInventory()` 操作方法

`PostInventory()` 操作方法向数据库添加一条新的 `Inventory` 记录。如果模型状态无效，它将返回一个 `BadRequest()`，并在正文中包含错误。如果有效，它将使用 `InventoryRepo` 添加库存。如果成功，它将返回 `GetInventory()` 操作方法的 URL 作为标头。完整方法如下所示：

```csharp
// POST: api/Inventory
[HttpPost]
public async Task<IActionResult> PostInventory([FromBody] Inventory inventory)
{
    if (!ModelState.IsValid)
    {
        return BadRequest(ModelState);
    }
    _repo.Add(inventory);
    return CreatedAtRoute("DisplayRoute", new { id = inventory.Id }, inventory);
}
```

### 更新 `DeleteInventory()` 操作方法