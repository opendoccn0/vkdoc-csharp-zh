# 8. 日志记录与异常处理

日志记录和异常处理框架是决定应用程序设计健壮性和可靠性的关键因素。日志记录框架确保所有关键信息、消息和错误都被记录到持久化介质中。异常处理框架确保在系统故障或未处理异常的情况下，向用户呈现标准但有意义的错误消息。

通常，异常处理和日志记录框架是相辅相成的，前者处理异常，后者将异常详细信息记录到存储中。拥有标准的日志记录和异常处理框架的主要优势如下：

*   在一个地方捕获所有系统生成的和未处理的异常，并提供标准且用户友好的错误消息
*   通过不向最终用户泄露易受攻击的异常详细信息来提高系统安全性
*   捕获应用程序中的用户足迹，以帮助识别最常用的功能并改善整体应用体验
*   存储与系统集成相关的重要信息，有助于在生产环境中进行故障排除和问题识别
*   捕获有助于提高系统性能的诊断信息

对于汽车服务中心，我们将设计一个集中式异常处理机制，该机制将通过一个全局处理程序捕获所有级别的所有异常。拥有全局处理程序有助于摆脱传统的、冗余的 `try-catch` 异常处理代码，否则这些代码将遍布整个应用程序。

我们还将使用 ASP.NET Core 的日志记录功能，为汽车服务中心应用程序创建一个统一的日志记录框架。我们将使用日志记录框架将消息和异常记录到 Azure 表存储中。在发生异常的情况下，将生成一个唯一的标识 ID，并将其反馈给用户以获取技术支持。

## 创建日志框架

在本节中，我们将创建一个日志框架，用于将消息和异常记录到 Azure 表存储中。日志消息可以有不同的级别，例如：跟踪、调试、信息、警告、错误和严重。我们将定制日志框架，使其能够捕获特定级别的消息。

我们首先在 `ASC.Models` 项目中创建 `Log` 和 `ExceptionLog` 实体，如清单 8-1 和 8-2 所示。这些实体与我们之前创建的用于在 Azure 表存储中持久化信息的其他实体类似。两个实体都将包含一个 `Message` 属性，用于捕获我们要记录的消息。`ExceptionLog` 将包含一个 `Stacktrace` 属性，用于保存异常的堆栈跟踪。两个实体的 `RowKey` 都通过 `Guid` 自动生成，而 `Log` 实体的 `PartitionKey` 将是日志级别，`ExceptionLog` 实体的 `PartitionKey` 将是 UTC `DateTime`。

```csharp
public class Log : BaseEntity
{
    public Log() { }
    public Log(string key)
    {
        this.RowKey = Guid.NewGuid().ToString();
        this.PartitionKey = key;
    }
    public string Message { get; set; }
}
```

清单 8-1. `Log` 实体

```csharp
public class ExceptionLog : BaseEntity
{
    public ExceptionLog() { }
    public ExceptionLog(string key)
    {
        this.RowKey = Guid.NewGuid().ToString();
        this.PartitionKey = DateTime.UtcNow.ToString();
    }
    public string Message { get; set; }
    public string Stacktrace { get; set; }
}
```

清单 8-2. `ExceptionLog` 实体

> **注意**
> `Log` 和 `ExceptionLog` 实体并未继承自 `IAuditTracker`，因为我们不会为日志条目捕获审计记录。

现在，我们将为 `Log` 和 `ExceptionLog` 实体编写业务组件方法。在 `ASC.Business` 项目的 `Interfaces` 文件夹中创建一个 `ILogDataOperations` 接口，如清单 8-3 所示。

```csharp
public interface ILogDataOperations
{
    Task CreateLogAsync(string category, string message);
    Task CreateExceptionLogAsync(string id, string message, string stacktrace);
}
```

清单 8-3. `ILogDataOperations` 接口

我们将创建一个实现 `ILogDataOperations` 接口的 `LogDataOperations` 类，如清单 8-4 所示。`LogDataOperations` 通过 `ASC.Web` 项目的依赖注入获取 `IUnitOfWork` 的实例。`CreateExceptionLog` 将根据输入创建 `ExceptionLog` 实体的实例，将其插入 Azure 存储的 `ExceptionLog` 表，并提交事务。类似地，`CreateLog` 会将 `Log` 实体插入到 Azure 存储的 `Log` 实体中。

```csharp
public class LogDataOperations : ILogDataOperations
{
    private readonly IUnitOfWork _unitOfWork;
    public LogDataOperations(IUnitOfWork unitOfWork)
    {
        _unitOfWork = unitOfWork;
    }
    public async Task CreateExceptionLogAsync(string id, string message, string stacktrace)
    {
        using (_unitOfWork)
        {
            await _unitOfWork.Repository().AddAsync(new ExceptionLog()
            {
                RowKey = id,
                PartitionKey = "Exception",
                Message = message,
                Stacktrace = stacktrace
            });
            _unitOfWork.CommitTransaction();
        }
    }
    public async Task CreateLogAsync(string category, string message)
    {
        using (_unitOfWork)
        {
            await _unitOfWork.Repository().AddAsync(new Log()
            {
                RowKey = Guid.NewGuid().ToString(),
                PartitionKey = category,
                Message = message
            });
            _unitOfWork.CommitTransaction();
        }
    }
}
```

清单 8-4. `LogDataOperations` 类

在 `ASC.Web` 项目中解析 `ILogDataOperations` 的依赖关系，如清单 8-5 所示。

```csharp
services.AddScoped<ILogDataOperations, LogDataOperations>();
```

清单 8-5. 解析 `ILogDataOperations` 的依赖关系

现在，我们将在 `ASC.Web` 项目中创建日志记录器，以提供用于记录消息和异常的接口。在 `ASC.Web` 项目中创建一个名为 `Logger` 的文件夹，并创建一个名为 `LogExtensions` 的类文件，该类文件将包含所有日志扩展方法。创建 `AzureStorageLogger` 类，并在该类上实现 ASP.NET Core 的 `ILogger` 接口，如清单 8-6 所示。我们将在整个 `ASC.Web` 项目中使用 `ILogger` 来记录消息和异常。`AzureStorageLogger` 的构造函数将 `ILogDataOperations` 作为其参数之一，它将在内部使用该参数将日志条目持久化到 Azure 存储。其他参数包括类别名称（主要保存创建日志条目的方法的完全限定名称）以及一个过滤函数，用于根据类别名称和日志级别过滤日志条目。

首先，我们将关注 `ILogger` 实现中的 `Log` 方法。我们使用此方法通过调用 `IsEnabled` 方法来检查是否启用了给定日志级别和消息类别（在执行的上下文中）的日志记录。此方法通过传递类别名称和日志级别参数来简单地执行传入过滤参数中的过滤函数。如果为给定消息启用了日志记录，我们将调用 `ILogDataOperations` 的 `CreateLog` 或 `CreateExceptionLog` 方法来执行实际的存储日志记录。

`BeginScope` 方法用于根据作用域对某些日志操作进行分组。我们可以将相同的数据附加到作为该组一部分创建的每个日志中。在汽车服务中心应用程序中，我们没有对日志操作进行分组的需求，因此我们在此方法中简单地返回 `null`。

```
public class AzureStorageLogger : ILogger
{
    private readonly string _categoryName;
    private readonly Func<string, LogLevel, bool> _filter;
    private readonly ILogDataOperations _logOperations;

    public AzureStorageLogger(string categoryName, Func<string, LogLevel, bool> filter, ILogDataOperations logOperations)
    {
        _categoryName = categoryName;
        _filter = filter;
        _logOperations = logOperations;
    }

    public IDisposable BeginScope<TState>(TState state)
    {
        return null;
    }

    public bool IsEnabled(LogLevel logLevel)
    {
        return (_filter == null || _filter(_categoryName, logLevel));
    }

    public void Log<TState>(LogLevel logLevel, EventId eventId, TState state, Exception exception, Func<TState, Exception, string> formatter)
    {
        if (!IsEnabled(logLevel))
            return;

        if (exception == null)
            _logOperations.CreateLogAsync(logLevel.ToString(), formatter(state, exception));
        else
            _logOperations.CreateExceptionLogAsync(eventId.Name, exception.Message, exception.StackTrace);
    }
}
```

清单 8-6. `AzureStorageLogger` 类

我们必须创建 `ILoggingProvider` 的实现，用于创建 `ILogger` 类型的实例；在我们的例子中，这是 `AzureStorageLogger` 类型。`AzureStorageLoggerProvider` 将 `filter` 函数和 `ILogDataOperations` 作为构造函数的参数，这些参数最终会作为参数传递给 `AzureStorageLogger` 实例。`CreateLogger` 方法用于创建 `AzureStorageLogger` 的实例，如清单 8-7 所示。

```
public class AzureStorageLoggerProvider : ILoggerProvider
{
    private readonly Func<string, LogLevel, bool> _filter;
    private readonly ILogDataOperations _logOperations;

    public AzureStorageLoggerProvider(Func<string, LogLevel, bool> filter, ILogDataOperations logOperations)
    {
        _logOperations = logOperations;
        _filter = filter;
    }

    public ILogger CreateLogger(string categoryName)
    {
        return new AzureStorageLogger(categoryName, _filter, _logOperations);
    }

    public void Dispose()
    {
    }
}
```

清单 8-7. `AzureStorageLoggerProvider` 类

最后，我们将创建一个扩展方法，用于将 `AzureStorageLoggerProvider` 添加到日志记录器工厂，如清单 8-8 所示。

```
public static class EmailLoggerExtensions
{
    public static ILoggerFactory AddAzureTableStorageLog(this ILoggerFactory factory, ILogDataOperations logOperations, Func<string, LogLevel, bool> filter = null)
    {
        factory.AddProvider(new AzureStorageLoggerProvider(filter, logOperations));
        return factory;
    }
}
```

清单 8-8. 将 `AzureStorageLoggerProvider` 添加到日志记录器工厂的扩展方法

> **注意**
> 从清单 8-6 到清单 8-8 的所有代码都创建在 `ASC.Web` 项目中的同一个 `LogExtensions` 物理类文件中。

要添加已创建的 `AzureStorageLoggerProvider`，我们将在 `Startup` 类的 `Configure` 方法中调用 `AddAzureTableStorageLog` 方法，如清单 8-9 所示。我们使用的筛选条件将过滤掉所有不是由包含单词 Microsoft 的任何命名空间生成的日志消息，这样我们的日志表就不会被 ASP.NET Core 生成的消息填满。此外，相同的筛选条件还会过滤掉信息日志级别及以上的消息。

> **注意**
> ASP.NET Core 提供的默认日志级别和优先级顺序为：`Trace` = 0, `Debug` = 1, `Information` = 2, `Warning` = 3, `Error` = 4, `Critical` = 5, `None` = 6。

```
public async void Configure(IApplicationBuilder app,
IHostingEnvironment env,
ILoggerFactory loggerFactory,
IIdentitySeed storageSeed,
IMasterDataCacheOperations masterDataCacheOperations,
ILogDataOperations logDataOperations,
IUnitOfWork unitOfWork)
{
//loggerFactory.AddConsole(Configuration.GetSection("Logging"));
//loggerFactory.AddDebug();
// 配置 Azure 日志记录器，记录除 ASP.NET Core 默认生成的事件之外的所有事件。
loggerFactory.AddAzureTableStorageLog(logDataOperations,
(categoryName, logLevel) => !categoryName.Contains("Microsoft") && logLevel >= LogLevel.Information);
if (env.IsDevelopment())
{
app.UseDeveloperExceptionPage();
app.UseDatabaseErrorPage();
app.UseBrowserLink();
}
else
{
app.UseExceptionHandler("/Home/Error");
}
app.UseSession();
app.UseStaticFiles();
app.UseIdentity();
app.UseGoogleAuthentication(new GoogleOptions()
{
ClientId = Configuration["Google:Identity:ClientId"],
ClientSecret = Configuration["Google:Identity:ClientSecret"]
});
app.UseMvc(routes =>
{
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}/{id?}");
});
await storageSeed.Seed(app.ApplicationServices.GetService>(),
app.ApplicationServices.GetService>(),
app.ApplicationServices.GetService>());
var models = Assembly.Load(new AssemblyName("ASC.Models")).GetTypes().Where(type => type.Namespace == "ASC.Models.Models");
foreach (var model in models)
{
var repositoryInstance = Activator.CreateInstance(typeof(Repository).MakeGenericType(model), unitOfWork);
MethodInfo method = typeof(Repository).MakeGenericType(model).GetMethod("CreateTableAsync");
method.Invoke(repositoryInstance, new object[0]);
}
await masterDataCacheOperations.CreateMasterDataCacheAsync();
}
```

清单 8-9.
更新后的 `Startup` 类 `Configure` 方法，包含 `AddAzureTableStorageLog` 调用

要使用我们创建的日志记录器，请按清单 8-10 所示更改账户控制器代码；我们将日志记录器注入到构造函数中，并将其与 `AccountController` 类型关联。

```
private readonly UserManager _userManager;
private readonly SignInManager _signInManager;
private readonly IEmailSender _emailSender;
private readonly ISmsSender _smsSender;
private readonly string _externalCookieScheme;
private readonly ILogger _logger;
public AccountController(
UserManager userManager,
SignInManager signInManager,
IOptions identityCookieOptions,
IEmailSender emailSender,
ISmsSender smsSender,
ILogger logger)
{
_userManager = userManager;
_signInManager = signInManager;
_externalCookieScheme = identityCookieOptions.Value.ExternalCookieAuthenticationScheme;
_emailSender = emailSender;
_smsSender = smsSender;
_logger = logger;
}
```

清单 8-10.
更新后的 `AccountController` 类，包含 `ILogger`

默认情况下，`AccountController` 中会记录一些日志条目，尤其是在用户注册系统、通过外部身份提供者或用户名和密码登录系统，或从系统注销时。记录常规信息的示例代码如清单 8-11 所示。

```
_logger.LogInformation(1, "User logged in.");
```

清单 8-11.
`LogInformation` 方法的使用

运行应用程序，以管理员身份登录系统，然后注销。您应该会看到如图 8-1 所示的日志消息。

![A448765_1_En_8_Fig1_HTML.jpg](img/A448765_1_En_8_Fig1_HTML.jpg)

图 8-1.
在 Azure 表存储中创建的日志条目

注意
我们将在本章后面实现全局异常处理时测试异常日志记录。

## 通过操作过滤器捕获用户活动

大多数现代 Web 应用程序都会捕获用户在网站上的活动。分析这些数据有助于我们改善用户体验，提供更好的导航和操作便捷性。该数据日志还能帮助我们查明任何用户执行了哪些操作以及执行时间。我们将通过 ASP.NET Core 的操作过滤器在汽车服务中心应用程序中实现此功能。

ASP.NET Core MVC 中的过滤器帮助我们在请求管道的特定状态下为每个请求执行代码。共有五种过滤器：授权过滤器、资源过滤器、操作过滤器、异常过滤器和结果过滤器。

如图 8-2 所示，授权过滤器用于确定当前用户是否有权访问当前请求。这些过滤器在任何其他过滤器之前首先执行。资源过滤器在授权过滤器之后执行。它们可以在其余过滤器之前和之后执行代码。操作过滤器可以在调用单个操作方法之前和之后立即运行代码。异常过滤器用于在全局级别处理未处理的异常。结果过滤器可以在执行单个操作结果之前和之后立即运行代码。

![A448765_1_En_8_Fig2_HTML.gif](img/A448765_1_En_8_Fig2_HTML.gif)

图 8-2.
过滤器执行流程

首先，我们将在 `ASC.Models` 项目中创建一个 `UserActivity` 实体，如清单 8-12 所示。实体的 `RowKey` 将由 `Guid` 自动生成，`PartitionKey` 将是用户的电子邮件。

```
public class UserActivity : BaseEntity
{
public UserActivity() { }
public UserActivity(string email)
{
this.RowKey = Guid.NewGuid().ToString();
this.PartitionKey = email;
}
public string Action { get; set; }
}
```

清单 8-12.
`UserActivity` 实体

更新 `ILogDataOperations` 接口以支持 `CreateUserActivity` 方法，如清单 8-13 所示。

```
public interface ILogDataOperations
{
    Task CreateLogAsync(string category, string message);
    Task CreateExceptionLogAsync(string id, string message, string stacktrace);
    Task CreateUserActivityAsync(string email, string action);
}
```

清单 8-13. 更新后的 `ILogDataOperations` 接口

使用 `CreateUserActivity` 方法的实现更新 `LogDataOperations`，如清单 8-14 所示。

```
public async Task CreateUserActivityAsync(string email, string action)
{
    using (_unitOfWork)
    {
        await _unitOfWork.Repository().AddAsync(new UserActivity()
        {
            RowKey = Guid.NewGuid().ToString(),
            PartitionKey = email,
            Action = action
        });
        _unitOfWork.CommitTransaction();
    }
}
```

清单 8-14. `CreateUserActivityAsync` 方法

现在，我们将在 `ASC.Web` 项目中创建一个操作过滤器。首先创建一个名为 `Filters` 的文件夹，然后创建一个名为 `UserActivityFilter` 的类，并使其继承自 `ActionFilterAttribute`。我们必须重写 `ActionFilterAttribute` 的 `OnActionExecutionAsync` 方法，该方法能够在操作方法执行后异步执行自定义业务逻辑。操作执行后，我们将从 `HttpContext` 的 `RequestServices` 中获取 `ILogDataOperations` 的实例，并调用 `CreateUserActivityAsync` 方法，该方法将在 Azure 表存储中创建用户活动日志，如清单 8-15 所示。

```
public class UserActivityFilter : ActionFilterAttribute
{
    public override async Task OnActionExecutionAsync(ActionExecutingContext context, ActionExecutionDelegate next)
    {
        await next();
        var logger = context.HttpContext.RequestServices.GetService(typeof(ILogDataOperations)) as ILogDataOperations;
        await logger.CreateUserActivityAsync(context.HttpContext.User.GetCurrentUserDetails().Email, context.HttpContext.Request.Path);
    }
}
```

清单 8-15. `UserActivityFilter` 类

作为最后一步，使用 `UserActivityFilter` 属性更新基控制器，如清单 8-16 所示。

```
[Authorize]
[UserActivityFilter]
public class BaseController : Controller
{
}
```

清单 8-16. 使用 `UserActivityFilter` 属性更新基控制器

**注意**

我们在 `BaseController` 上设置了 `UserActivityFilter`，因为我们只想捕获安全页面上的用户活动。

运行应用程序并导航到任意安全页面。您应该会看到用户活动日志消息，如图 8-3 所示。

![A448765_1_En_8_Fig3_HTML.jpg](img/A448765_1_En_8_Fig3_HTML.jpg)

图 8-3. Azure 存储中的用户活动条目

## 实现全局异常处理

在本节中，我们将为汽车服务中心应用程序开发一个健壮的异常处理机制。默认情况下，ASP.NET Core 提供了良好的异常处理能力。我们将扩展该默认框架，以提供额外的功能，将异常记录到 Azure 表存储中。我们将处理在控制器创建、模型绑定、操作过滤器、操作方法或整个 Web 项目中发生的所有未处理异常。

在 ASP.NET Core 中，默认会在 `Startup` 类的 `Configure` 方法中配置开发者异常页面，如代码清单 8-17 所示。我们可以采用相同的方法，在 `/Home/Error` 控制器操作中处理异常。但我们将创建一个异常过滤器并捕获所有异常。请注释掉代码清单 8-17 中高亮显示的行。

```
if (env.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
    app.UseDatabaseErrorPage();
    app.UseBrowserLink();
}
else
{
    app.UseExceptionHandler("/Home/Error");
}
```

代码清单 8-17. `Startup` 类 `Configure` 方法中的默认异常处理程序

在 `ASC.Web` 项目的 `Filters` 文件夹中创建一个名为 `CustomExceptionFilter` 的类。让该类继承自 `ExceptionFilterAttribute`，如代码清单 8-18 所示。`ILogger` 实例通过构造函数注入，并在 `OnExceptionAsync` 方法中用于将异常详细信息记录到 Azure 表存储。一旦异常被记录，将向用户显示一个自定义错误视图。同时还需要 `IModelMetadataProvider` 来为错误视图初始化 `ViewDataDictionary`。

```
public class CustomExceptionFilter : ExceptionFilterAttribute
{
    private readonly ILogger _logger;
    private readonly IModelMetadataProvider _modelMetadataProvider;
    public CustomExceptionFilter(ILogger logger, IModelMetadataProvider modelMetadataProvider)
    {
        _logger = logger;
        _modelMetadataProvider = modelMetadataProvider;
    }
    public override async Task OnExceptionAsync(ExceptionContext context)
    {
        var logId = Guid.NewGuid().ToString();
        _logger.LogError(new EventId(1000, logId), context.Exception, context.Exception.Message);
        var result = new ViewResult { ViewName = "CustomError" };
        result.ViewData = new ViewDataDictionary(_modelMetadataProvider, context.ModelState);
        result.ViewData.Add("ExceptionId", logId);
        context.Result = result;
    }
}
```

代码清单 8-18. `CustomExceptionFilter` 类

`CustomError` 视图是一个简单的视图，如代码清单 8-19 所示。它会检查用户是否已登录。如果用户已登录，则使用 `_SecureLayout`；否则，使用 `_Layout` 来显示标准错误消息以及 `ExceptionId`。

```
@using Microsoft.AspNetCore.Http
@inject IHttpContextAccessor UserHttpContext
@{
    ViewData["Title"] = "Error";
    Layout = !UserHttpContext.HttpContext.User.Identity.IsAuthenticated ? "_layout" : "_SecureLayout";
}

处理您的请求时发生错误。请凭以下工单号联系客服：
@ViewData["ExceptionId"]
```

代码清单 8-19. `CustomError` 视图

现在，我们需要将 `CustomExceptionFilter` 添加到 `Startup` 类的 `ConfigureServices` 方法中的服务集合中，如代码清单 8-20 所示。

## 配置异常过滤器

首先，我们需要在 `Startup` 类中配置 `CustomExceptionFilter`。在 `ConfigureServices` 方法中，将 `CustomExceptionFilter` 添加到 `IServiceCollection` 中，如代码清单 8-20 所示。

```
services.AddScoped();
```

**代码清单 8-20.** 在 `Startup` 类中配置 `CustomExceptionFilter`

> **注意**
> 由于 `CustomExceptionFilter` 依赖于 `ILogger`，我们需要将 `CustomExceptionFilter` 添加到 `IServiceCollection` 中。

最后，将过滤器添加到 `Startup` 类的 `ConfigureServices` 方法中的过滤器集合中，如代码清单 8-21 所示。

```
services.AddMvc(o => { o.Filters.Add(typeof(CustomExceptionFilter)); })
.AddJsonOptions(options => options.SerializerSettings.ContractResolver = new DefaultContractResolver());
```

**代码清单 8-21.** 将 `CustomExceptionFilter` 添加到过滤器集合

为了测试异常记录，我们将在 `Dashboard` 控制器的 `TestException` 操作中抛出一个异常，如代码清单 8-22 所示。

```
public IActionResult TestException()
{
    var i = 0;
    // 应抛出除零错误
    var j = 1 / i;
    return View();
}
```

**代码清单 8-22.** `TestException` 操作

运行应用程序，以管理员身份登录，并导航到 `/Dashboard/TestException`。您应该会看到如图 8-4 所示的错误页面。

![A448765_1_En_8_Fig4_HTML.jpg](img/A448765_1_En_8_Fig4_HTML.jpg)

**图 8-4.** 自定义异常页面

浏览 Azure 表存储中的 `ExceptionLog` 表。您应该会看到异常日志条目，如图 8-5 所示。

![A448765_1_En_8_Fig5_HTML.jpg](img/A448765_1_En_8_Fig5_HTML.jpg)

**图 8-5.** Azure 表存储中的异常日志条目

> **注意**
> 我们不会处理 `Program` 和 `Startup` 类中发生的异常。默认情况下，当这些类中发生异常时，Web 主机将退出，应用程序将无法启动。这些异常应作为部署后立即执行的初始健全性检查的一部分来识别。

## 配置状态码页面

任何 Web 应用程序的常见问题都是针对不存在的页面或未经授权的模块发送的请求。对于此类请求，应用程序应优雅地显示一个包含标准信息的错误页面。ASP.NET Core 提供了内置功能来处理错误状态响应，例如 404（页面未找到）。在本节中，我们将为我们的汽车服务中心应用程序实现状态码页面。

首先，我们将通过在 `Startup` 类的 `Configure` 方法中使用 `UseStatusCodePagesWithRedirects` 中间件来配置状态码页面，如清单 8-23 所示。它会将请求连同状态码重定向到主页控制器的 `Error` 操作。状态码可以是 400 到 599 之间的任意值。

```
public async void Configure(IApplicationBuilder app,
    IHostingEnvironment env,
    ILoggerFactory loggerFactory,
    IIdentitySeed storageSeed,
    IMasterDataCacheOperations masterDataCacheOperations,
    ILogDataOperations logDataOperations,
    IUnitOfWork unitOfWork)
{
    // 配置 Azure 日志记录器，记录除 ASP.NET Core 默认生成的事件之外的所有事件。
    loggerFactory.AddAzureTableStorageLog(logDataOperations,
        (categoryName, logLevel) => !categoryName.Contains("Microsoft") && logLevel >= LogLevel.Information);
    if (env.IsDevelopment())
    {
        // app.UseDeveloperExceptionPage();
        // app.UseDatabaseErrorPage();
        app.UseBrowserLink();
    }
    else
    {
        // app.UseExceptionHandler("/Home/Error");
    }
    app.UseStatusCodePagesWithRedirects("/Home/Error/{0}");
    app.UseSession();
    app.UseStaticFiles();
    app.UseIdentity();
    app.UseGoogleAuthentication(new GoogleOptions()
    {
        ClientId = Configuration["Google:Identity:ClientId"],
        ClientSecret = Configuration["Google:Identity:ClientSecret"]
    });
    app.UseMvc(routes =>
    {
        routes.MapRoute(
            name: "default",
            template: "{controller=Home}/{action=Index}/{id?}");
    });
    await storageSeed.Seed(app.ApplicationServices.GetService>(),
        app.ApplicationServices.GetService>(),
        app.ApplicationServices.GetService>());
    var models = Assembly.Load(new AssemblyName("ASC.Models")).GetTypes().Where(type => type.Namespace == "ASC.Models.Models");
    foreach (var model in models)
    {
        var repositoryInstance = Activator.CreateInstance(typeof(Repository).MakeGenericType(model), unitOfWork);
        MethodInfo method = typeof(Repository).MakeGenericType(model).GetMethod("CreateTableAsync");
        method.Invoke(repositoryInstance, new object[0]);
    }
    await masterDataCacheOperations.CreateMasterDataCacheAsync();
}
```

**清单 8-23.** 配置 `UseStatusCodePagesWithRedirects` 中间件

主页控制器的 `Error` 操作是一个简单的操作，它会检查状态码并返回相应的视图，如清单 8-24 所示。

```
public IActionResult Error(string id)
{
    if (id == "404")
        return View("NotFound");
    else
        return View();
}
```

**清单 8-24.** `Error` 操作

> **注意**
> 在清单 8-24 中，我们只处理了 404 状态码。我们可以类似地处理任何其他状态码。

“未找到”视图仅显示一条标准消息，如清单 8-25 所示。它会检查用户是已登录还是匿名用户，然后根据此信息选择合适的布局来呈现视图。

```
@using Microsoft.AspNetCore.Http
@inject IHttpContextAccessor UserHttpContext
@{
    ViewData["Title"] = "Error";
    Layout = !UserHttpContext.HttpContext.User.Identity.IsAuthenticated ? "_layout" : "_SecureLayout";
}

页面未找到。
```

**清单 8-25.** 未找到视图

运行应用程序并访问任何不存在的 URL。您应该会看到一个错误页面，如图 8-6 所示。

![A448765_1_En_8_Fig6_HTML.jpg](img/A448765_1_En_8_Fig6_HTML.jpg)

**图 8-6.** 页面未找到错误视图

> **注意**
> 我们不会将 404 状态消息记录到 Azure 表存储中，因为这些状态码可能频繁出现，并且此信息没有业务相关性。

对于已认证的用户，您应该会看到如图 8-7 所示的页面。

![A448765_1_En_8_Fig7_HTML.jpg](img/A448765_1_En_8_Fig7_HTML.jpg)

**图 8-7.** 已登录用户的页面未找到错误视图

类似地，我们可以为 401 未授权响应获取自定义状态码页面。首先，我们需要确保 `Identity` 重定向到自定义状态码页面，而不是默认的 `AccessDenied` 操作；我们需要对 `Startup` 类的 `Configure` 方法进行代码更改，如清单 8-26 所示。

```
services.AddIdentity((options) =>
{
options.User.RequireUniqueEmail = true;
options.Cookies.ApplicationCookie.AutomaticChallenge = false;
})
```

清单 8-26.
将 `AutomaticChallenge` 设置为 `false`

修改主页控制器中的 `Error` 操作以支持未授权响应，如清单 8-27 所示。

```
public IActionResult Error(string id)
{
if (id == "404")
return View("NotFound");
if (id == "401" && User.Identity.IsAuthenticated)
return View("AccessDenied");
else
return RedirectToAction("Login", "Account");
return View();
}
```

清单 8-27.
更新后的 `Error` 操作

“访问被拒绝”视图是一个简单的视图，显示一条标准错误消息，如清单 8-28 所示。

```
@using Microsoft.AspNetCore.Http
@inject IHttpContextAccessor UserHttpContext
@{
ViewData["Title"] = "Error";
Layout = !UserHttpContext.HttpContext.User.Identity.IsAuthenticated ? "_layout" : "_SecureLayout";
}

访问被拒绝。
```

清单 8-28.
访问被拒绝视图

运行应用程序并以客户身份登录。尝试访问任何仅对管理员用户可用的安全页面。您应该会看到如图 8-8 所示的“访问被拒绝”屏幕。

![A448765_1_En_8_Fig8_HTML.jpg](img/A448765_1_En_8_Fig8_HTML.jpg)

图 8-8.
访问被拒绝错误视图

注意

经过上述更改后，当匿名用户尝试访问授权页面时，程序会将其重定向到登录视图。用户需要提交其凭据才能导航到仪表板。

## 总结

本章开始时，您了解了日志记录和异常处理对于任何软件应用程序的重要性。异常处理和日志记录框架通过提供所需的诊断和调试信息，使应用程序更加健壮、安全且用户友好。

接下来，您通过利用 ASP.NET Core 的默认日志记录功能，为我们的汽车服务中心应用程序创建了一个日志记录框架。该日志记录框架将 Azure 存储库的实现作为依赖项，并使用它将各种类型的日志存储到 Azure 存储中。该日志记录框架在 `Startup` 类中配置，并已通过帐户控制器中的默认日志条目进行了测试。

您通过了解 ASP.NET Core 操作过滤器的类型，开始了用户活动日志记录功能。然后，您创建了一个新的 Azure 存储实体，并实现了用于将用户活动日志存储到 Azure 存储的存储持久化方法。最后，您创建了一个操作过滤器，通过之前创建的存储持久化方法，记录用户请求的每一个 URL。

汽车服务中心的异常处理是通过一个异常过滤器实现的，该过滤器向最终用户显示一个带有唯一 `ExceptionId` 的标准错误页面。随后，我们配置了状态码页面，通过自定义操作可以处理 400 到 599 之间的任何响应状态码。对于汽车服务中心应用程序，我们处理了 404 未找到和 401 访问被拒绝状态码，并显示了它们各自的自定义错误页面。