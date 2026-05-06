# 添加记录的方法使用 HTTP Post 请求。它通过辅助方法将实体以 JSON 格式发送，然后从响应正文中返回该记录。方法如下所示：

```
public async Task<TEntity> AddEntityAsync(TEntity entity)
{
    var response = await PostAsJsonAsync($"{ApiSettings.Uri}{_endPoint}?v={ApiVersion}",
        JsonSerializer.Serialize(entity));
    if (response == null)
    {
        throw new Exception("Unable to communicate with the service");
    }
    var location = response.Headers?.Location?.OriginalString;
    return await response.Content.ReadFromJsonAsync<TEntity>() ?? await
        GetEntityAsync(entity.Id);
}
```

有两行代码值得注意。第一行是获取位置信息的代码。通常，当 HTTP Post 调用成功时，服务会返回 HTTP 201（已创建）状态码。服务还会在 `Location` 标头中添加新创建资源的 URI。上述代码演示了如何获取 `Location` 标头，但并未在代码流程中使用该位置信息。

第二行值得注意的代码是读取响应内容并创建更新后记录的实例。服务包装器方法需要从服务获取更新后的实例，以确保服务生成的值（如 `Id` 和 `TimeStamp`）在客户端应用中得到更新。从 HTTP Post 调用的响应中返回更新后的实体并非服务的保证功能。如果服务未返回实体，则该方法会使用 `GetEntityAsync()` 方法。必要时也可以使用位置信息中的 URI，但由于 `GetEntityAsync()` 已提供所需的一切，获取位置值仅用于演示目的。

## HTTP Put 调用

更新记录的方法通过 `PutAsJsonAsync()` 辅助方法使用 HTTP Put 请求。该方法同样假定更新后的实体位于响应正文中，如果不存在，则调用 `GetEntityAsync()` 来刷新服务生成的值。

```
public async Task<TEntity> UpdateEntityAsync(TEntity entity)
{
    var response = await PutAsJsonAsync($"{ApiSettings.Uri}{_endPoint}/{entity.Id}?v={ApiVersion}",
        JsonSerializer.Serialize(entity));
    response.EnsureSuccessStatusCode();
    return await response.Content.ReadFromJsonAsync<TEntity>() ?? await GetEntityAsync(entity.Id);
}
```

## HTTP Delete 调用

最后一个要添加的方法是执行 HTTP Delete 操作。其模式与其他方法一致：使用辅助方法并检查响应是否成功。由于实体已被删除，因此无需向调用代码返回任何内容。方法如下所示：

```
public async Task DeleteEntityAsync(TEntity entity)
{
    var response = await DeleteAsJsonAsync($"{ApiSettings.Uri}{_endPoint}/{entity.Id}?v={ApiVersion}",
        JsonSerializer.Serialize(entity));
    response.EnsureSuccessStatusCode();
}
```

## 实体特定接口

在 `Interfaces` 目录中，创建两个新接口，分别命名为 `ICarApiServiceWrapper.cs` 和 `IMakeApiServiceWrapper.cs`。将接口更新为以下内容：

```
//ICarApiServiceWrapper.cs
namespace AutoLot.Services.ApiWrapper.Interfaces;
public interface ICarApiServiceWrapper : IApiServiceWrapperBase<Car>
{
    Task<IList<Car>> GetCarsByMakeAsync(int id);
}

//IMakeApiServiceWrapper.cs
namespace AutoLot.Services.ApiWrapper.Interfaces;
public interface IMakeApiServiceWrapper : IApiServiceWrapperBase<Make>
{
}
```

## 实体特定类

在 `ApiWrapper` 目录中，创建两个新类，分别命名为 `CarApiServiceWrapper.cs` 和 `MakeApiServiceWrapper.cs`。每个类的构造函数都接收 `HttpClient` 和 `IOptions<ApiServiceSettings>` 的实例，并将它们与实体特定的终结点一起传递给基类：

```
//CarApiServiceWrapper.cs
namespace AutoLot.Services.ApiWrapper;
public class CarApiServiceWrapper : ApiServiceWrapperBase<Car>, ICarApiServiceWrapper
{
    public CarApiServiceWrapper(HttpClient client, IOptionsMonitor<ApiServiceSettings> apiSettingsMonitor)
        : base(client, apiSettingsMonitor, apiSettingsMonitor.CurrentValue.CarBaseUri) { }
}

//MakeApiServiceWrapper.cs
```


```csharp
namespace AutoLot.Services.ApiWrapper;

public class MakeApiServiceWrapper : ApiServiceWrapperBase<Make>, IMakeApiServiceWrapper
{
    public MakeApiServiceWrapper(HttpClient client, IOptionsMonitor<ApiServiceSettings> apiSettingsMonitor)
        : base(client, apiSettingsMonitor, apiSettingsMonitor.CurrentValue.MakeBaseUri) { }
}
```

`MakeApiServiceWrapper` 只需使用 `ApiServiceWrapperBase` 中公开的方法即可完成其工作。`CarApiServiceWrapper` 类多了一个方法，用于按 `Make` 获取 `Car` 记录列表。该方法遵循与基类 HTTP Get 方法相同的模式，但使用了一个独特的端点：

```csharp
public async Task<IList<Car>> GetCarsByMakeAsync(int id)
{
    var response = await Client.GetAsync($"{ApiSettings.Uri}{ApiSettings.CarBaseUri}/bymake/{id}?v={ApiVersion}");
    response.EnsureSuccessStatusCode();
    var result = await response.Content.ReadFromJsonAsync<IList<Car>>();
    return result;
}
```

最后一步，通过将 `ServiceConfiguration` 类中的 `ConfigureApiServiceWrapper` 方法更新为以下内容，来注册这两个类型化客户端：

```csharp
public static IServiceCollection ConfigureApiServiceWrapper(this IServiceCollection services, IConfiguration config)
{
    services.Configure<ApiServiceSettings>(config.GetSection(nameof(ApiServiceSettings)));
    services.AddHttpClient<ICarApiServiceWrapper, CarApiServiceWrapper>();
    services.AddHttpClient<IMakeApiServiceWrapper, MakeApiServiceWrapper>();
    return services;
}
```

## 完成 API 数据服务

现在 API 服务包装器已经完成，是时候重新审视 API 数据服务并完成类实现了。

### 完成 `ApiDataServiceBase` 类

完成基类的第一步是更新构造函数，使其接收 `IApiServiceWrapperBase<TEntity>` 接口的实例，并将其赋值给一个受保护字段：

```csharp
protected readonly IApiServiceWrapperBase<TEntity> ServiceWrapper;

protected ApiDataServiceBase(IApiServiceWrapperBase<TEntity> serviceWrapperBase)
{
    ServiceWrapper = serviceWrapperBase;
}
```

每个 CRUD 方法的实现都会调用 `ServiceWrapper` 上的相关方法：

```csharp
public async Task<IEnumerable<TEntity>> GetAllAsync()
    => await ServiceWrapper.GetAllEntitiesAsync();

public async Task<TEntity> FindAsync(int id)
    => await ServiceWrapper.GetEntityAsync(id);

public async Task<TEntity> UpdateAsync(TEntity entity, bool persist = true)
{
    await ServiceWrapper.UpdateEntityAsync(entity);
    return entity;
}

public async Task DeleteAsync(TEntity entity, bool persist = true)
    => await ServiceWrapper.DeleteEntityAsync(entity);

public async Task<TEntity> AddAsync(TEntity entity, bool persist = true)
{
    await ServiceWrapper.AddEntityAsync(entity);
    return entity;
}
```

### 完成实体特定类

`CarApiDataService` 和 `MakeApiDataService` 类需要更新其构造函数，以接收其实体特定的 `IApiServiceWrapperBase<TEntity>` 接口派生实例，并将其传递给基类：

```csharp
public class CarApiDataService : ApiDataServiceBase<Car>, ICarDataService
{
    public CarApiDataService(ICarApiServiceWrapper serviceWrapper) : base(serviceWrapper) { }
}

public class MakeApiDataService : ApiDataServiceBase<Make>, IMakeDataService
{
    public MakeApiDataService(IMakeApiServiceWrapper serviceWrapper) : base(serviceWrapper) { }
}
```

`GetAllByMakeIdAsync()` 方法会判断是否为 `makeId` 参数传入了值。如果有值，则调用 `ICarApiServiceWrapper` 上的相关方法；否则，调用基类的 `GetAllAsync()`：

```csharp
public async Task<IEnumerable<Car>> GetAllByMakeIdAsync(int? makeId)
    => makeId.HasValue
        ? await ((ICarApiServiceWrapper)ServiceWrapper).GetCarsByMakeAsync(makeId.Value)
        : await GetAllAsync();
```

## 部署 ASP.NET Core 应用程序

早期版本的 ASP.NET 应用程序只能使用 IIS 作为 Web 服务器部署到 Windows 服务器上。


`server`。ASP.NET Core 可以通过多种方式部署到多种操作系统上，并使用各种 Web 服务器。ASP.NET Core 应用程序也可以部署在 Web 服务器之外。高级选项如下：

- 在 Windows 服务器（包括 Azure）上使用 IIS
- 在 Windows 服务器（包括 Azure 应用服务）上，但不使用 IIS
- 在 Linux 服务器上使用 Apache 或 NGINX
- 在 Windows 或 Linux 的容器中

这种灵活性使组织能够决定最适合自己的部署平台，包括流行的基于容器的部署模型（例如使用 Docker），而不是被锁定在 Windows 服务器上。

## 轻量级且模块化的 HTTP 请求管道

遵循 .NET 的原则，在 ASP.NET Core 中，你必须为所有内容选择加入。默认情况下，应用程序不会加载任何内容。这使得应用程序尽可能轻量，从而提高性能，并最大限度地减少攻击面和潜在风险。

## 日志记录

ASP.NET Core 中的日志记录基于 `ILoggerFactory`。这使得不同的日志记录提供程序能够接入日志记录系统，将日志消息发送到不同的位置，例如控制台。`ILoggerFactory` 用于创建 `ILogger<T>` 的实例，该实例通过 `LoggerExtensions` 类提供以下用于日志记录的方法：

```csharp
public static class LoggerExtensions
{
    public static void LogDebug(this ILogger logger, EventId eventId, Exception exception, string message, params object[] args)
    public static void LogDebug(this ILogger logger, EventId eventId, string message, params object[] args)
    public static void LogDebug(this ILogger logger, Exception exception, string message, params object[] args)
    public static void LogDebug(this ILogger logger, string message, params object[] args)
    public static void LogTrace(this ILogger logger, EventId eventId, Exception exception, string message, params object[] args)
    public static void LogTrace(this ILogger logger, EventId eventId, string message, params object[] args)
    public static void LogTrace(this ILogger logger, Exception exception, string message, params object[] args)
    public static void LogTrace(this ILogger logger, string message, params object[] args)
    public static void LogInformation(this ILogger logger, EventId eventId, Exception exception, string message, params object[] args)
    public static void LogInformation(this ILogger logger, EventId eventId, string message, params object[] args)
    public static void LogInformation(this ILogger logger, Exception exception, string message, params object[] args)
    public static void LogInformation(this ILogger logger, string message, params object[] args)
    public static void LogWarning(this ILogger logger, EventId eventId, Exception exception, string message, params object[] args)
    public static void LogWarning(this ILogger logger, EventId eventId, string message, params object[] args)
    public static void LogWarning(this ILogger logger, Exception exception, string message, params object[] args)
    public static void LogWarning(this ILogger logger, string message, params object[] args)
    public static void LogError(this ILogger logger, EventId eventId, Exception exception, string message, params object[] args)
    public static void LogError(this ILogger logger, EventId eventId, string message, params object[] args)
    public static void LogError(this ILogger logger, Exception exception, string message, params object[] args)
    public static void LogError(this ILogger logger, string message, params object[] args)
    public static void LogCritical(this ILogger logger, EventId eventId, Exception exception, string message, params object[] args)
    public static void LogCritical(this ILogger logger, EventId eventId, string message, params object[] args)
    public static void LogCritical(this ILogger logger, Exception exception, string message, params object[] args)
    public static void LogCritical(this ILogger logger, string message, params object[] args)
}
```



```csharp
public static void Log(this ILogger logger, LogLevel logLevel, string message, params object[] args)

public static void Log(this ILogger logger, LogLevel logLevel, EventId eventId, string message, params object[] args)

public static void Log(this ILogger logger, LogLevel logLevel, Exception exception, string message, params object[] args)

public static void Log(this ILogger logger, LogLevel logLevel, EventId eventId, Exception exception, string message, params object[] args)
```

## 使用 Serilog 添加日志记录

任何提供 `ILoggerFactory` 扩展的提供程序都可用于 ASP.NET Core 中的日志记录，而 Serilog 就是这样一个日志记录框架。接下来的部分将介绍如何创建基于 Serilog 的日志记录基础设施，并配置 ASP.NET Core 应用程序以使用新的日志记录代码。

### 日志记录设置

为了配置 Serilog，我们将结合使用应用程序配置文件和一个 C# 类。

首先，在 `AutoLot.Service` 项目中添加一个名为 `Logging` 的新文件夹。在 `Logging` 文件夹中创建一个名为 `Settings` 的新文件夹，并在该新文件夹中添加一个名为 `AppLoggingSettings` 的类。将代码更新为以下内容：

```csharp
namespace AutoLot.Services.Logging.Settings;

public class AppLoggingSettings
{
    public GeneralSettings General { get; set; }
    public FileSettings File { get; set; }
    public SqlServerSettings MSSqlServer { get; set; }

    public class GeneralSettings
    {
        public string RestrictedToMinimumLevel { get; set; }
    }

    public class SqlServerSettings
    {
        public string TableName { get; set; }
        public string Schema { get; set; }
        public string ConnectionStringName { get; set; }
    }

    public class FileSettings
    {
        public string Drive { get; set; }
        public string FilePath { get; set; }
        public string FileName { get; set; }
        public string FullLogPathAndFileName => $"{Drive}{Path.VolumeSeparatorChar}{Path.DirectorySeparatorChar}{FilePath}{Path.DirectorySeparatorChar}{FileName}";
    }
}
```

将以下全局 using 语句添加到 `AutoLot.Service` 项目的 `GlobalUsings.cs` 文件中。

```csharp
global using AutoLot.Services.Logging.Settings;
```

接下来，使用以下 JSON 替换 `AutoLot.Api`、`AutoLot.Mvc` 和 `AutoLot.Web` 项目中 `appsettings.Development.json` 文件里的脚手架日志记录详细信息：

```json
"AppLoggingSettings": {
    "MSSqlServer": {
        "TableName": "SeriLogs",
        "Schema": "Logging",
        "ConnectionStringName": "AutoLot"
    },
    "File": {
        "Drive": "c",
        "FilePath": "temp",
        "FileName": "log_AutoLot.txt"
    },
    "General": {
        "RestrictedToMinimumLevel": "Information"
    }
}
```

接着，为每个文件添加以下 `AppName` 节点，并根据每个应用程序进行自定义：

```json
//AutoLot.Api
"AppName":"AutoLot.Api - Dev"

//AutoLot.Mvc
"AppName":"AutoLot.Mvc - Dev"

//AutoLot.Web
"AppName":"AutoLot.Web - Dev"
```

作为参考，以下是每个项目的完整清单（注意 `AutoLot.Web` 文件开头多了一行——这将在第 [34](https://doi.org/10.1007/978-1-4842-7869-7_34) 章中介绍）：

```json
//AutoLot.Api
{
    "AppLoggingSettings": {
        "MSSqlServer": {
            "TableName": "SeriLogs",
            "Schema": "Logging",
            "ConnectionStringName": "AutoLot"
        },
        "File": {
            "Drive": "c",
            "FilePath": "temp",
            "FileName": "log_AutoLot.txt"
        },
        "General": {
            "RestrictedToMinimumLevel": "Information"
        }
    },
    "ConnectionStrings": {
        "AutoLot": "Server=.,5433;Database=AutoLot;User ID=sa;Password=P@ssw0rd;"
    },
    "RebuildDatabase": true,
    "AppName": "AutoLot.Api - Dev"
}

//AutoLot.Mvc
{
    "AppLoggingSettings": {
        "MSSqlServer": {
            "TableName": "SeriLogs",
            "Schema": "Logging",
            "ConnectionStringName": "AutoLot"
        },
        "File": {
            "Drive": "c",
            "FilePath": "temp",
            "FileName": "log_AutoLot.txt"
        },
        "General": {
            "RestrictedToMinimumLevel": "Information"
        }
    },
    "ConnectionStrings": {
        "AutoLot": "Server=.,5433;Database=AutoLot;User ID=sa;Password=P@ssw0rd;"
    },
    "RebuildDatabase": true,
    "UseApi": false,
    "ApiServiceSettings": {
        "Uri": "https://localhost:5011/",
        "UserName": "AutoLotUser",
        "Password": "SecretPassword",
        "CarBaseUri": "api/v1/Cars",
        "MakeBaseUri": "api/v1/Makes"
    },
    "AppName": "AutoLot.Mvc - Dev"
}

//AutoLot.Web
{
```



```json
{
  "DetailedErrors": true,
  "AppLoggingSettings": {
    "MSSqlServer": {
      "TableName": "SeriLogs",
      "Schema": "Logging",
      "ConnectionStringName": "AutoLot"
    },
    "File": {
      "Drive": "c",
      "FilePath": "temp",
      "FileName": "log_AutoLot.txt"
    },
    "General": {
      "RestrictedToMinimumLevel": "Information"
    }
  },
  "ConnectionStrings": {
    "AutoLot": "Server=.,5433;Database=AutoLot;User ID=sa;Password=P@ssw0rd;"
  },
  "RebuildDatabase": true,
  "UseApi": false,
  "ApiServiceSettings": {
    "Uri": "https://localhost:5011/",
    "UserName": "AutoLotUser",
    "Password": "SecretPassword",
    "CarBaseUri": "api/v1/Cars",
    "MakeBaseUri": "api/v1/Makes"
  },
  "AppName": "AutoLot.Web - Dev"
}
```

最后一步是清除每个 `appsettings.json` 文件中的 `Logging` 部分，在 `AutoLot.Api` 项目中只保留 `AllowedHosts` 条目，在 `AutoLot.Mvc` 和 `AutoLot.Web` 项目中只保留 `AllowedHosts` 和 `DealerInfo`：

```json
//AutoLot.Api
{
  "AllowedHosts": "*"
}

//AutoLot.Mvc
{
  "AllowedHosts": "*",
  "DealerInfo": {
    "DealerName": "Skimedic's Used Cars",
    "City": "West Chester",
    "State": "Ohio"
  }
}

//AutoLot.Web
{
  "AllowedHosts": "*",
  "DealerInfo": {
    "DealerName": "Skimedic's Used Cars",
    "City": "West Chester",
    "State": "Ohio"
  }
}
```

## 日志记录配置

下一步是配置 Serilog。首先在 `AutoLot.Service` 项目的 `Logging` 文件夹中添加一个名为 `Configuration` 的新文件夹。在此文件夹中添加一个名为 `LoggingConfiguration` 的新类。将该类设为 `public` 和 `static`，如下所示：

```csharp
namespace AutoLot.Services.Logging.Configuration;

public static class LoggingConfiguration
{
}
```

Serilog 使用接收器（sinks）写入不同的日志记录目标。通过这种机制，对 Serilog 的单次调用将写入多个位置。我们在 ASP.NET Core 应用中用于日志记录的目标包括文本文件、数据库和控制台。文本文件和数据库接收器需要配置，包括文本文件接收器的输出模板以及数据库接收器的字段列表。

要设置文件模板，请创建以下 `static readonly` 字符串：

```csharp
internal static readonly string OutputTemplate =
    @"[{Timestamp:yy-MM-dd HH:mm:ss} {Level}]{ApplicationName}:{SourceContext}{NewLine}
Message:{Message}{NewLine}in method {MemberName} at {FilePath}:{LineNumber}{NewLine}
{Exception}{NewLine}";
```

SQL Server 接收器需要使用 `SqlColumn` 类型标识的列列表。添加以下代码来配置数据库列：

```csharp
internal static readonly ColumnOptions ColumnOptions = new ColumnOptions
{
    AdditionalColumns = new List<SqlColumn>
    {
        new SqlColumn {DataType = SqlDbType.VarChar, ColumnName = "ApplicationName"},
        new SqlColumn {DataType = SqlDbType.VarChar, ColumnName = "MachineName"},
        new SqlColumn {DataType = SqlDbType.VarChar, ColumnName = "MemberName"},
        new SqlColumn {DataType = SqlDbType.VarChar, ColumnName = "FilePath"},
        new SqlColumn {DataType = SqlDbType.Int, ColumnName = "LineNumber"},
        new SqlColumn {DataType = SqlDbType.VarChar, ColumnName = "SourceContext"},
        new SqlColumn {DataType = SqlDbType.VarChar, ColumnName = "RequestPath"},
        new SqlColumn {DataType = SqlDbType.VarChar, ColumnName = "ActionName"},
    }
};
```

将默认日志记录器替换为 Serilog 是一个三步过程。第一步是清除现有提供程序，第二步是将 Serilog 添加到 `WebApplicationBuilder` 中，第三步是完成 Serilog 的配置。添加一个名为 `ConfigureSerilog()` 的新方法，它是 `WebApplicationBuilder` 的扩展方法。第一行清除默认日志记录器，最后一行将完全配置好的 Serilog 框架添加到 `WebApplicationBuilder` 的日志记录框架中。

```csharp
public static void ConfigureSerilog(this WebApplicationBuilder builder)
{
    builder.Logging.ClearProviders();
    var config = builder.Configuration;
    var settings = config.GetSection(nameof(AppLoggingSettings)).Get<AppLoggingSettings>();
    var connectionStringName = settings.MSSqlServer.ConnectionStringName;
    var connectionString = config.GetConnectionString(connectionStringName);
    var tableName = settings.MSSqlServer.TableName;
}
```


```csharp
var schema = settings.MSSqlServer.Schema;

string restrictedToMinimumLevel = settings.General.RestrictedToMinimumLevel;

if (!Enum.TryParse<LogEventLevel>(restrictedToMinimumLevel, out var logLevel))
{
    logLevel = LogEventLevel.Debug;
}

var sqlOptions = new MSSqlServerSinkOptions
{
    AutoCreateSqlTable = false,
    SchemaName = schema,
    TableName = tableName,
};

if (builder.Environment.IsDevelopment())
{
    sqlOptions.BatchPeriod = new TimeSpan(0, 0, 0, 1);
    sqlOptions.BatchPostingLimit = 1;
}

var log = new LoggerConfiguration()
    .MinimumLevel.Is(logLevel)
    .Enrich.FromLogContext()
    .Enrich.With(new PropertyEnricher("ApplicationName", config.GetValue<string>("ApplicationName")))
    .Enrich.WithMachineName()
    .WriteTo.File(
        path: builder.Environment.IsDevelopment() ? settings.File.FileName : settings.File.FullLogPathAndFileName,
        rollingInterval: RollingInterval.Day,
        restrictedToMinimumLevel: logLevel,
        outputTemplate: OutputTemplate)
    .WriteTo.Console(restrictedToMinimumLevel: logLevel)
    .WriteTo.MSSqlServer(
        connectionString: connectionString,
        sqlOptions,
        restrictedToMinimumLevel: logLevel,
        columnOptions: ColumnOptions);

builder.Logging.AddSerilog(log.CreateLogger(), false);
```

一切就绪后，就可以创建使用 Serilog 的日志框架了。

## AutoLot 日志框架

AutoLot 日志框架利用 ASP.NET Core 内置的日志功能来简化 Serilog 的使用。它从 `IAppLogging` 接口开始。

### IAppLogging 接口

`IAppLogging<T>` 接口包含自定义日志系统的日志记录方法。在 `AutoLot.Service` 项目的 `Logging` 目录中新建一个名为 `Interfaces` 的目录。在此目录中添加一个名为 `IAppLogging<T>` 的新接口。更新此接口中的代码，使其与以下内容一致：

```csharp
namespace AutoLot.Services.Logging.Interfaces;

public interface IAppLogging<T>
{
    void LogAppError(Exception exception, string message,
        [CallerMemberName] string memberName = "",
        [CallerFilePath] string sourceFilePath = "",
        [CallerLineNumber] int sourceLineNumber = 0);

    void LogAppError(string message,
        [CallerMemberName] string memberName = "",
        [CallerFilePath] string sourceFilePath = "",
        [CallerLineNumber] int sourceLineNumber = 0);

    void LogAppCritical(Exception exception, string message,
        [CallerMemberName] string memberName = "",
        [CallerFilePath] string sourceFilePath = "",
        [CallerLineNumber] int sourceLineNumber = 0);

    void LogAppCritical(string message,
        [CallerMemberName] string memberName = "",
        [CallerFilePath] string sourceFilePath = "",
        [CallerLineNumber] int sourceLineNumber = 0);

    void LogAppDebug(string message,
        [CallerMemberName] string memberName = "",
        [CallerFilePath] string sourceFilePath = "",
        [CallerLineNumber] int sourceLineNumber = 0);

    void LogAppTrace(string message,
        [CallerMemberName] string memberName = "",
        [CallerFilePath] string sourceFilePath = "",
        [CallerLineNumber] int sourceLineNumber = 0);

    void LogAppInformation(string message,
        [CallerMemberName] string memberName = "",
        [CallerFilePath] string sourceFilePath = "",
        [CallerLineNumber] int sourceLineNumber = 0);

    void LogAppWarning(string message,
        [CallerMemberName] string memberName = "",
        [CallerFilePath] string sourceFilePath = "",
        [CallerLineNumber] int sourceLineNumber = 0);
}
```

属性 `CallerMemberName`、`CallerFilePath` 和 `CallerLineNumber` 会检查调用堆栈，从调用代码中获取它们所命名的值。例如，如果调用 `LogAppWarning()` 的行位于 `DoWork()` 函数中，文件名为 `MyClassFile.cs`，且位于第 36 行，那么调用：

```csharp
_appLogger.LogAppError(ex, "ERROR!");
```

会被转换为等效的以下代码：

```csharp
_appLogger.LogAppError(ex, "ERROR", "DoWork", "c:/myfilepath/MyClassFile.cs", 36);
```

如果为任何带属性的参数传入了值，则使用传入的值，而不是属性中的值。

将以下全局 using 语句添加到 `AutoLot.Services` 项目的 `GlobalUsings.cs` 文件中：

```csharp
global using AutoLot.Services.Logging.Interfaces;
```

