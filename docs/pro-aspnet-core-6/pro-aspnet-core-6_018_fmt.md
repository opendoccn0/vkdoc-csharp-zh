# 使用共享和持久化数据缓存

由`AddDistributedMemoryCache`方法创建的缓存并非分布式，尽管其名称如此。这些条目作为 ASP.NET Core 进程的一部分存储在内存中，这意味着在多个服务器或容器上运行的应用程序不共享缓存数据。这也意味着当 ASP.NET Core 停止时，缓存的内容会丢失。

`AddDistributedSqlServerCache`方法将缓存数据存储在 SQL Server 数据库中，该数据库可以在多个 ASP.NET Core 服务器之间共享，并且可以持久化存储数据。

第一步是创建一个用于存储缓存数据的数据库。您可以将缓存数据与应用程序的其他数据一起存储，但在本章中，我将使用一个单独的数据库，命名为`CacheDb`。您可以使用 Azure Data Studio 或 SQL Server Management Studio 创建数据库，这两者均可从 Microsoft 免费获取。也可以使用`sqlcmd`从命令行创建数据库。打开一个新的 PowerShell 命令提示符，运行清单 17-7 中所示的命令以连接到 LocalDB 服务器。

> **提示**
>
> `sqlcmd`工具应已作为 Visual Studio 工作负载或 SQL Server Express 安装的一部分安装。如果尚未安装，您可以从[`https://docs.microsoft.com/en-us/sql/tools/sqlcmd-utility?view=sql-server-ver15`](https://docs.microsoft.com/en-us/sql/tools/sqlcmd-utility%253Fview%253Dsql-server-ver15)下载安装程序。

```
sqlcmd -S "(localdb)\MSSQLLocalDB"
```

**清单 17-7：连接到数据库**

请密切注意指定数据库的参数。有一个反斜杠，后面跟着`MSSQLLocalDB`。重复的字母可能很难发现：M**S**-**S**Q**L**-**L**ocalDB（但不要连字符）。

当连接建立后，您将看到一个`1>`提示符。输入清单 17-8 中所示的命令，并在每个命令后按 Enter 键。

> **警告**
>
> 如果您使用的是 Visual Studio，则必须应用第 2 章中描述的 SQL Server 更新。安装 Visual Studio 时默认安装的 SQL Server 版本无法创建 LocalDB 数据库。

```
CREATE DATABASE CacheDb
GO
```

**清单 17-8：创建数据库**

如果没有报告错误，则输入`exit`并按 Enter 键以终止连接。下一步是运行清单 17-9 中所示的命令，以在新数据库中创建一个表，该命令使用一个全局 .NET Core 工具来准备数据库。

> **提示**
>
> 如果您需要重置缓存数据库，请使用清单 17-7 中的命令打开连接，并使用命令`DROP DATABASE CacheDB`。然后，您可以使用清单 17-8 中的命令重新创建数据库。

```
dotnet sql-cache create "Server=(localdb)\MSSQLLocalDB;Database=CacheDb" dbo DataCache
```

**清单 17-9：创建缓存数据库表**

该命令的参数是连接字符串，用于指定数据库、架构以及将用于存储缓存数据的表名。请在一行内输入命令，然后按 Enter 键。工具连接到数据库需要几秒钟时间。如果过程成功，您将看到以下消息：

```
Table and index were created successfully.
```

## 创建持久化缓存服务

现在数据库已就绪，我可以创建使用该数据库存储缓存数据的服务了。要添加 SQL Server 缓存支持所需的 NuGet 包，请打开一个新的 PowerShell 命令提示符，导航到 `Platform` 项目文件夹，然后运行清单 17-10 中所示的命令。（如果您使用的是 Visual Studio，可以通过选择“项目”➤“管理 NuGet 包”来添加该包。）

```
dotnet add package Microsoft.Extensions.Caching.SqlServer --version 6.0.0
```

**清单 17-10：向项目添加包**

下一步是定义一个连接字符串，该字符串在 JSON 配置文件中描述数据库连接，如清单 17-11 所示。

> **注意**
>
> 由 `AddDistributedSqlServerCache` 方法创建的缓存是分布式的，这意味着多个应用程序可以使用同一个数据库并共享缓存数据。如果您将同一个应用程序部署到多个服务器或容器，所有实例都将能够共享缓存数据。如果您在不同应用程序之间共享缓存，则应密切关注所使用的键，以确保应用程序接收到它们期望的数据类型。

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "Location": {
    "CityName": "Buffalo"
  },
  "ConnectionStrings": {
    "CacheConnection": "Server=(localdb)\\MSSQLLocalDB;Database=CacheDb"
  }
}
```

**清单 17-11：在 `Platform` 文件夹的 `appsettings.json` 文件中定义连接字符串**

请注意，连接字符串使用两个反斜杠字符（`\\`）来转义 JSON 文件中的字符。清单 17-12 更改了缓存服务的实现，以使用 SQL Server 和清单 17-11 中的连接字符串。

```csharp
var builder = WebApplication.CreateBuilder(args);
//builder.Services.AddDistributedMemoryCache(opts => {
//    opts.SizeLimit = 200;
//});
builder.Services.AddDistributedSqlServerCache(opts => {
    opts.ConnectionString
        = builder.Configuration["ConnectionStrings:CacheConnection"];
    opts.SchemaName = "dbo";
    opts.TableName = "DataCache";
});
var app = builder.Build();
app.MapEndpoint("/sum/{count:int=1000000000}");
app.MapGet("/", async context => {
    await context.Response.WriteAsync("Hello World!");
});
app.Run();
```

**清单 17-12：在 `Platform` 文件夹的 `Program.cs` 文件中使用持久化数据缓存**

`IConfiguration` 服务用于从应用程序的配置数据中访问连接字符串。缓存服务通过 `AddDistributedSqlServerCache` 方法创建，并使用 `SqlServerCacheOptions` 类的实例进行配置，该类最有用的属性在表 17-7 中进行了描述。

**表 17-7：有用的 `SqlServerCacheOptions` 属性**

| 名称 | 描述 |
| --- | --- |
| `ConnectionString` | 此属性指定连接字符串，通常存储在 JSON 配置文件中，并通过 `IConfiguration` 服务访问。 |
| `SchemaName` | 此属性指定缓存表的架构名称。 |
| `TableName` | 此属性指定缓存表的名称。 |
| `ExpiredItemsDeletionInterval` | 此属性指定扫描表中过期项的频率。默认值为 30 分钟。 |
| `DefaultSlidingExpiration` | 此属性指定一个项在缓存中未被读取多久后过期。默认值为 20 分钟。 |

该清单使用 `ConnectionString`、`SchemaName` 和 `TableName` 属性来配置缓存中间件以使用数据库表。重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/sum` URL。应用程序产生的响应没有变化，如图 17-4 所示，但您会发现缓存的响应是持久的，即使在重启 ASP.NET Core 后也会被使用。

![缓存响应](img/338050_9_En_17_Fig4_HTML.jpg)

**图 17-4：缓存响应**

### 缓存特定会话的数据值

当您使用 `IDistributedCache` 服务时，数据值在所有请求之间共享。如果您想为每个用户缓存不同的数据值，则可以使用第 16 章中描述的会话中间件。会话中间件依赖 `IDistributedCache` 服务来存储其数据，这意味着当使用 `AddDistributedSqlServerCache` 方法时，会话数据将被持久化存储，并且可供分布式应用程序使用。

### 缓存响应

缓存单个数据项的替代方案是缓存整个响应，如果构建响应的成本很高且可能被重复请求，这将是一种有用的方法。缓存响应需要添加一个服务和一个中间件组件，如清单 17-13 所示。

```csharp
using Platform.Services;
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDistributedSqlServerCache(opts => {
opts.ConnectionString
= builder.Configuration["ConnectionStrings:CacheConnection"];
opts.SchemaName = "dbo";
opts.TableName = "DataCache";
});
builder.Services.AddResponseCaching();
builder.Services.AddSingleton();
var app = builder.Build();
app.UseResponseCaching();
app.MapEndpoint("/sum/{count:int=1000000000}");
app.MapGet("/", async context => {
await context.Response.WriteAsync("Hello World!");
});
app.Run();
```

清单 17-13 在 Platform 文件夹的 `Program.cs` 文件中配置响应缓存

`AddResponseCaching` 方法用于设置缓存使用的服务。中间件组件通过 `UseResponseCaching` 方法添加，该方法应在任何需要缓存其响应的端点或中间件之前调用。

我还定义了 `IResponseFormatter` 服务，我在第 14 章中使用它来解释依赖注入的工作原理。响应缓存仅在特定情况下使用，并且正如我稍后将解释的，演示该功能需要 HTML 响应。

**注意**

响应缓存功能不使用 `IDistributedCache` 服务。响应缓存在内存中，并且不是分布式的。

在清单 17-14 中，我更新了 `SumEndpoint` 类，使其请求响应缓存，而不是仅缓存一个数据值。

```csharp
using Microsoft.Extensions.Caching.Distributed;
using Platform.Services;
namespace Platform {
public class SumEndpoint {
public async Task Endpoint(HttpContext context, IDistributedCache cache,
IResponseFormatter formatter, LinkGenerator generator) {
int count;
int.TryParse((string?)context.Request.RouteValues["count"],
out count);
long total = 0;
for (int i = 1; i <= count; i++) {
total += i;
}
string totalString = total.ToString("N0");
await formatter.Format(context,
$"{DateTime.Now.ToLongTimeString()} Total for {count}"
+ $" values:{totalString}"
+ $"Reload");
}
}
}
```

清单 17-14 在 Platform 文件夹的 `SumEndpoint.cs` 文件中使用响应缓存

对端点的一些更改是为了启用响应缓存，但其他更改只是为了演示其工作方式。对于启用响应缓存，重要的语句是向响应添加标头的语句，如下所示：

```
...
context.Response.Headers["Cache-Control"] = "public, max-age=120";
...
```