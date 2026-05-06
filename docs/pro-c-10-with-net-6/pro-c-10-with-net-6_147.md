# 第 31 章 ■ 深入探索 ASP.NET Core

## `AppLogging` 类

`AppLogging` 类实现了 `IAppLogging` 接口。在 `Logging` 目录中添加一个名为 `AppLogging` 的新类。将该类设为公共类，并实现 `IAppLogging<T>`，同时添加一个构造函数，该函数接收一个 `ILogger<T>` 实例并将其存储在类级变量中。

```csharp
namespace AutoLot.Services.Logging;

public class AppLogging<T> : IAppLogging<T>
{
    private readonly ILogger<T> _logger;

    public AppLogging(ILogger<T> logger)
    {
        _logger = logger;
    }
}
```

`Serilog` 通过将附加属性推送到 `LogContext` 上，从而能够将其添加到标准日志记录过程中。添加一个内部方法，用于记录包含异常的事件，并推送 `MemberName`、`FilePath` 和 `LineNumber` 属性。`PushProperty()` 方法返回一个 `IDisposable` 对象，因此该方法会在退出前释放所有资源。

```csharp
internal static void LogWithException(string memberName,
    string sourceFilePath, int sourceLineNumber, Exception ex, string message,
    Action<Exception, string, object[]> logAction)
{
    var list = new List<IDisposable>
    {
        LogContext.PushProperty("MemberName", memberName),
        LogContext.PushProperty("FilePath", sourceFilePath),
        LogContext.PushProperty("LineNumber", sourceLineNumber),
    };

    logAction(ex, message, null);

    foreach (var item in list)
    {
        item.Dispose();
    }
}
```

对于不包含异常的日志事件，重复上述过程：

```csharp
internal static void LogWithoutException(string memberName,
    string sourceFilePath, int sourceLineNumber, string message,
    Action<string, object[]> logAction)
{
    var list = new List<IDisposable>
    {
        LogContext.PushProperty("MemberName", memberName),
        LogContext.PushProperty("FilePath", sourceFilePath),
        LogContext.PushProperty("LineNumber", sourceLineNumber),
    };

    logAction(message, null);

    foreach (var item in list)
    {
        item.Dispose();
    }
}
```

对于每种类型的日志事件，调用相应的辅助方法写入日志：

```csharp
public void LogAppError(Exception exception, string message,
    [CallerMemberName] string memberName = "",
    [CallerFilePath] string sourceFilePath = "",
    [CallerLineNumber] int sourceLineNumber = 0)
{
    LogWithException(memberName, sourceFilePath, sourceLineNumber, exception, message, _logger.LogError);
}

public void LogAppError(string message,
    [CallerMemberName] string memberName = "",
    [CallerFilePath] string sourceFilePath = "",
    [CallerLineNumber] int sourceLineNumber = 0)
{
    LogWithoutException(memberName, sourceFilePath, sourceLineNumber, message, _logger.LogError);
}

public void LogAppCritical(Exception exception, string message,
    [CallerMemberName] string memberName = "",
    [CallerFilePath] string sourceFilePath = "",
    [CallerLineNumber] int sourceLineNumber = 0)
{
    LogWithException(memberName, sourceFilePath, sourceLineNumber, exception, message, _logger.LogCritical);
}

public void LogAppCritical(string message,
    [CallerMemberName] string memberName = "",
    [CallerFilePath] string sourceFilePath = "",
    [CallerLineNumber] int sourceLineNumber = 0)
{
    LogWithoutException(memberName, sourceFilePath, sourceLineNumber, message, _logger.LogCritical);
}

public void LogAppDebug(string message,
    [CallerMemberName] string memberName = "",
    [CallerFilePath] string sourceFilePath = "",
    [CallerLineNumber] int sourceLineNumber = 0)
{
    LogWithoutException(memberName, sourceFilePath, sourceLineNumber, message, _logger.LogDebug);
}

public void LogAppTrace(string message,
    [CallerMemberName] string memberName = "",
    [CallerFilePath] string sourceFilePath = "",
    [CallerLineNumber] int sourceLineNumber = 0)
{
    LogWithoutException(memberName, sourceFilePath, sourceLineNumber, message, _logger.LogTrace);
}

public void LogAppInformation(string message,
    [CallerMemberName] string memberName = "",
    [CallerFilePath] string sourceFilePath = "",
    [CallerLineNumber] int sourceLineNumber = 0)
{
    LogWithoutException(memberName, sourceFilePath, sourceLineNumber, message, _logger.LogInformation);
}

public void LogAppWarning(string message,
    [CallerMemberName] string memberName = "",
    [CallerFilePath] string sourceFilePath = "",
    [CallerLineNumber] int sourceLineNumber = 0)
{
    LogWithoutException(memberName, sourceFilePath, sourceLineNumber, message, _logger.LogWarning);
}
```


[CallerFilePath] `string sourceFilePath = "",`

[CallerLineNumber] `int sourceLineNumber = 0)`

{

`LogWithoutException(memberName, sourceFilePath, sourceLineNumber, message, _logger.LogWarning);`

}

## 最终配置

最终配置是将 `IAppLogging<>` 接口添加到 DI 容器中，并调用扩展方法将 SeriLog 添加到 `WebApplicationBuilder` 中。首先，在 `LoggingConfiguration` 类中创建一个新的扩展方法：

```csharp
public static IServiceCollection RegisterLoggingInterfaces(this IServiceCollection services)
{
    services.AddScoped(typeof(IAppLogging<>), typeof(AppLogging<>));
    return services;
}
```

接下来，在每个 Web 项目的 `GlobalUsings.cs` 文件中添加以下全局 using 语句：

```csharp
global using AutoLot.Services.Logging.Configuration;
global using AutoLot.Services.Logging.Interfaces;
```

然后，将这两个扩展方法添加到 `Program.cs` 文件的顶层语句中。请注意，`ConfigureSerilog()` 方法扩展自 `WebAppBuilder`（即 `builder` 变量），而 `RegisterLoggingInterfaces()` 方法扩展自 `IServiceCollection`：

```csharp
//配置日志记录
builder.ConfigureSerilog();
builder.Services.RegisterLoggingInterfaces();
```

## 向数据服务添加日志记录

在 Serilog 和 AutoLot 日志记录系统就绪后，现在可以更新数据服务以添加日志记录功能。

### 更新基类

从 `ApiDataServiceBase` 和 `DalDataServiceBase` 类开始，更新泛型定义，使其也接受一个实现 `IDataServiceBase<TEntity>` 的类。这是为了能够将 `IAppLogging<TDataService>` 接口强类型化到每个派生类。以下是更新后的类定义：

```csharp
//ApiDataServiceBase.cs
public abstract class ApiDataServiceBase<TEntity, TDataService> : IDataServiceBase<TEntity> where TEntity : BaseEntity, new()
    where TDataService : IDataServiceBase<TEntity>
{
    //为简洁起见，省略了内容
}

//DalDataServiceBase.cs
public abstract class DalDataServiceBase<TEntity, TDataService> : IDataServiceBase<TEntity> where TEntity : BaseEntity, new()
    where TDataService : IDataServiceBase<TEntity>
{
    //为简洁起见，省略了内容
}
```

接下来，更新每个构造函数，使其接受一个 `IAppLogging<TDataService>` 实例，并将其赋值给一个受保护的类字段：

```csharp
//CarApiDataService.cs
protected readonly IApiServiceWrapperBase<TEntity> ServiceWrapper;
protected readonly IAppLogging<TDataService> AppLoggingInstance;

protected ApiDataServiceBase(IAppLogging<TDataService> appLogging,
    IApiServiceWrapperBase<TEntity> serviceWrapperBase)
{
    ServiceWrapper = serviceWrapperBase;
    AppLoggingInstance = appLogging;
}

//MakeApiDataService.cs
protected readonly IBaseRepo<TEntity> MainRepo;
protected readonly IAppLogging<TDataService> AppLoggingInstance;

protected DalDataServiceBase(IAppLogging<TDataService> appLogging, IBaseRepo<TEntity> mainRepo)
{
    MainRepo = mainRepo;
    AppLoggingInstance = appLogging;
}
```

### 更新实体特定的数据服务类

每个实体特定的类都需要更改其继承签名，以使用新的泛型参数，并在构造函数中接受一个 `IAppLogging` 实例，然后将其传递给基类。以下是更新后的类代码：

```csharp
//CarApiDataService.cs
public class CarApiDataService : ApiDataServiceBase<Car, CarApiDataService>, ICarDataService
{
    public CarApiDataService(
        IAppLogging<CarApiDataService> appLogging,
        ICarApiServiceWrapper serviceWrapper)
        : base(appLogging, serviceWrapper) { }
    //为简洁起见，省略了内容
}

//MakeApiDataService.cs
public class MakeApiDataService
    : ApiDataServiceBase<Make, MakeApiDataService>, IMakeDataService
{
    public MakeApiDataService(
        IAppLogging<MakeApiDataService> appLogging,
        IMakeApiServiceWrapper serviceWrapper)
        : base(appLogging, serviceWrapper) { }
}

//CarDalDataService.cs
public class CarDalDataService : DalDataServiceBase<Car, CarDalDataService>, ICarDataService
{
    private readonly ICarRepo _repo;
```


```csharp
public CarDalDataService(**IAppLogging<CarDalDataService> appLogging,** ICarRepo repo) :
    base(**appLogging,** repo)
{
    _repo = repo;
}
//为简洁起见，省略了部分内容
}

//MakeApiDataService.cs
public class MakeDalDataService : DalDataServiceBase<Make**,MakeDalDataService**>, IMakeDataService
{
    public MakeDalDataService(**IAppLogging<MakeDalDataService> appLogging,** IMakeRepo repo)
        : base(**appLogging,** repo) { }
}
```

接下来，更新构造函数，使其接受 `IAppLogging<TDataService>` 的实例，并将其赋值给一个受保护的类字段。

## 测试日志框架

为了结束本章，我们来测试一下日志框架。第一步是更新 `AutoLot.Mvc` 项目中的 `HomeController`，使其使用新的日志框架。将 `ILogger<HomeController>` 参数替换为 `IAppLogging<HomeController>`，并更新字段的类型，如下所示：

```csharp
public class HomeController : Controller
{
    private readonly IAppLogging<HomeController> _logger;

    public HomeController(IAppLogging<HomeController> logger)
    {
        _logger = logger;
    }
    //为简洁起见，省略了部分内容
}
```

完成上述操作后，在 `Index()` 方法中记录一个测试错误：

```csharp
public IActionResult Index([FromServices]IOptionsMonitor<DealerInfo> dealerMoitor)
{
    _logger.LogAppError("Test error");
    var vm = dealerMonitor.CurrentValue;
    return View(vm);
}
```

运行 `AutoLot.Mvc` 项目。当应用程序启动时，`SeriLogs` 表中会记录一条记录，同时也会写入一个名为 `log_AutoLotYYYYMMDD.txt` 的文件。

当你打开日志文件时，可能会惊讶地发现有很多额外的条目并非来自对日志记录器的单次调用。这是因为当日志级别设置为 `Information` 时，EF Core 和 ASP.NET Core 会发出非常详细的日志。为了消除这些干扰，请更新 `AutoLot.Api`、`AutoLot.Mvc` 和 `AutoLot.Web` 项目中的 `appsettings.Development.json` 文件，将日志级别设置为 `Warning`，如下所示：

```json
"RestrictedToMinimumLevel": "Warning"
```

## 字符串工具类

回想一下，ASP.NET Core 的一个约定是在路由控制器和操作时，从控制器名称中移除 `Controller` 后缀，从操作方法名称中移除 `Async` 后缀。在手动构建路由时，通常需要通过代码来移除后缀。虽然编写这样的代码很简单，但可能会重复。为了减少重复的字符串操作代码，下一步将创建两个字符串扩展方法。

在 `AutoLot.Services` 项目中添加一个名为 `Utilities` 的新目录，并在该目录中创建一个名为 `StringExtensions` 的新公共静态类。在该类中，添加以下两个扩展方法：

```csharp
namespace AutoLot.Services.Utilities
{
    public static class StringExtensions
    {
        public static string RemoveControllerSuffix(this string original)
            => original.Replace("Controller", "", StringComparison.OrdinalIgnoreCase);

        public static string RemoveAsyncSuffix(this string original)
            => original.Replace("Async", "", StringComparison.OrdinalIgnoreCase);

        public static string RemovePageModelSuffix(this string original)
            => original.Replace("PageModel", "", StringComparison.OrdinalIgnoreCase);
    }
}
```

接下来，将以下全局 using 语句添加到 `AutoLot.Services` 项目以及所有三个 Web 应用程序的 `GlobalUsings.cs` 文件中：

```csharp
global using AutoLot.Services.Utilities;
```

#### 总结

本章深入探讨了 ASP.NET Core 中引入的新功能，并开始了更新三个 ASP.NET Core 应用程序的过程。在下一章中，你将完成 `AutoLot.Api` 应用程序。

