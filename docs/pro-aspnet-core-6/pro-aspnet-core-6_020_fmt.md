# 压缩响应

ASP.NET Core 包含一个中间件，用于压缩那些已表明可以处理压缩数据的浏览器的响应。该中间件通过 `UseResponseCompression` 方法添加到管道中。压缩是在压缩所需的服务器资源和向客户端传递内容所需的带宽之间进行权衡，并且未经测试以确定性能影响，不应轻易启用。

## 使用 Entity Framework Core

并非所有数据值都由应用程序直接生成，大多数项目需要访问数据库中的数据。Entity Framework Core 已很好地集成到 ASP.NET Core 平台中，支持从 C# 类创建数据库，以及创建 C# 类来表示现有数据库。在接下来的章节中，我将演示创建简单数据模型、使用它创建数据库以及在端点中查询该数据库的过程。

### 性能考虑

关于 Entity Framework Core 最常见的抱怨是性能不佳。当我审查存在 Entity Framework Core 性能问题的项目时，问题几乎总是因为开发团队将 Entity Framework Core 视为黑盒，而没有关注发送到数据库的 SQL 查询。并非所有 LINQ 功能都能转换为 SQL，最常见的问题是从数据库中检索大量数据，然后在将其缩减为单个值后丢弃这些数据。使用 Entity Framework Core 需要对 SQL 有很好的理解，并确保应用程序发出的 LINQ 查询被转换为高效的 SQL 查询。极少数应用程序有 Entity Framework Core 无法满足的高性能数据需求，但对于大多数典型的 Web 应用程序来说，情况并非如此。

这并不是说 Entity Framework Core 是完美的。它有其独特之处，并且需要投入时间才能熟练掌握。如果您不喜欢 Entity Framework Core 的工作方式，那么您可能更喜欢使用替代方案，例如 Dapper ([`https://dapperlib.github.io/Dapper`](https://dapperlib.github.io/Dapper))。但如果您的问题是查询执行速度不够快，那么您应该花些时间探索这些查询是如何被处理的，您可以使用本章剩余部分描述的技术来做到这一点。

## 安装 Entity Framework Core

Entity Framework Core 需要一个全局工具包，用于从命令行管理数据库，并管理项目中提供数据访问的包。要安装工具包，请打开一个新的 PowerShell 命令提示符，并运行清单 17-15 中所示的命令。

```
dotnet tool uninstall --global dotnet-ef
dotnet tool install --global dotnet-ef --version 6.0.0
```

清单 17-15：安装 Entity Framework Core 全局工具包

第一个命令会移除任何现有版本的 `dotnet-ef` 包，第二个命令安装本书示例所需的版本。此包提供了您将在后续示例中看到的 `dotnet ef` 命令。为确保包按预期工作，请运行清单 17-16 中所示的命令。

```
dotnet ef --help
```

清单 17-16：测试 Entity Framework Core 全局工具

此命令显示全局工具的帮助消息，并产生以下输出：

```
Entity Framework Core .NET 命令行工具 6.0.0
用法: dotnet ef [选项] [命令]
选项:
--version        显示版本信息
-h|--help        显示帮助信息
-v|--verbose     显示详细输出。
--no-color       不输出颜色。
--prefix-output  为输出添加级别前缀。
命令:
database         管理数据库的命令。
dbcontext        管理 DbContext 类型的命令。
migrations       管理迁移的命令。
使用 "dotnet ef [命令] --help" 获取有关某个命令的更多信息。
```

Entity Framework Core 还需要将包添加到项目中。如果您使用的是 Visual Studio Code 或更喜欢从命令行工作，请导航到 `Platform` 项目文件夹（包含 `Platform.csproj` 文件的文件夹），并运行清单 17-17 中所示的命令。

```
dotnet add package Microsoft.EntityFrameworkCore.Design --version 6.0.0
dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 6.0.0
```

清单 17-17：将 Entity Framework Core 包添加到项目

### 创建数据模型

在本章中，我将使用 C# 类定义数据模型，并使用 Entity Framework Core 创建数据库和架构。创建 `Platform/Models` 文件夹，并向其中添加一个名为 `Calculation.cs` 的类文件，其内容如清单 17-18 所示。

```csharp
namespace Platform.Models {
public class Calculation {
public long Id { get; set; }
public int Count { get; set; }
public long Result { get; set; }
}
}
```

清单 17-18：`Platform/Models` 文件夹中 `Calculation.cs` 文件的内容

你可以在其他章节中看到更复杂的数据模型，但在这个示例中，我将延续本章的主题，对前面示例中执行的计算进行建模。`Id` 属性将用于为数据库中存储的每个对象创建唯一键，而 `Count` 和 `Result` 属性将描述一个计算及其结果。

Entity Framework Core 使用一个上下文类来提供对数据库的访问。在 `Platform/Models` 文件夹中添加一个名为 `CalculationContext.cs` 的文件，其内容如清单 17-19 所示。

```csharp
using Microsoft.EntityFrameworkCore;
namespace Platform.Models {
public class CalculationContext : DbContext {
public CalculationContext(DbContextOptions opts)
: base(opts) { }
public DbSet<Calculation> Calculations => Set<Calculation>();
}
}
```

清单 17-19：`Platform/Models` 文件夹中 `CalculationContext.cs` 文件的内容

`CalculationContext` 类定义了一个构造函数，用于接收一个选项对象，该对象会被传递给基类构造函数。`Calculations` 属性提供了对 Entity Framework Core 将从数据库中检索的 `Calculation` 对象的访问。

## 配置数据库服务

对数据库的访问通过一个服务提供，如清单 17-20 所示。

# Entity Framework Core 配置与使用

```csharp
using Platform.Services;
using Platform.Models;
using Microsoft.EntityFrameworkCore;
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDistributedSqlServerCache(opts => {
opts.ConnectionString
= builder.Configuration["ConnectionStrings:CacheConnection"];
opts.SchemaName = "dbo";
opts.TableName = "DataCache";
});
builder.Services.AddResponseCaching();
builder.Services.AddSingleton<IConfiguration>(builder.Configuration);
builder.Services.AddDbContext<CalculationContext>(opts => {
opts.UseSqlServer(builder.Configuration["ConnectionStrings:CalcConnection"]);
});
var app = builder.Build();
app.UseResponseCaching();
app.MapEndpoint<Platform.Endpoints.SumEndpoint>("/sum/{count:int=1000000000}");
app.MapGet("/", async context => {
await context.Response.WriteAsync("Hello World!");
});
app.Run();
```

清单 17-20：在 `Platform` 文件夹的 `Program.cs` 文件中配置数据服务

`AddDbContext` 方法为 Entity Framework Core 上下文类创建一个服务。该方法接收一个选项对象，用于选择数据库提供程序，这是通过 `UseSqlServer` 方法完成的。`IConfiguration` 服务用于获取数据库的连接字符串，该字符串在清单 17-21 中定义。

```json
{
"Logging": {
"LogLevel": {
"Default": "Information",
"Microsoft.AspNetCore": "Warning",
"Microsoft.EntityFrameworkCore": "Information"
}
},
"AllowedHosts": "*",
"Location": {
"CityName": "Buffalo"
},
"ConnectionStrings": {
"CacheConnection": "Server=(localdb)\\MSSQLLocalDB;Database=CacheDb",
"CalcConnection": "Server=(localdb)\\MSSQLLocalDB;Database=CalcDb"
}
}
```

清单 17-21：在 `Platform` 文件夹的 `appsettings.json` 文件中定义连接字符串

该清单还设置了 `Microsoft.EntityFrameworkCore` 类别的日志记录级别，这将显示 Entity Framework Core 用于查询数据库的 SQL 语句。

> **提示**
> 对于将用于进行多结果集查询的连接字符串，请将 `MultipleActiveResultSets` 选项设置为 `True`。你可以在第 7 章 SportsStore 项目的连接字符串中看到此选项设置的示例。

## 创建并应用数据库迁移

Entity Framework Core 使用一种称为*迁移*的功能来管理数据模型类与数据库之间的关系。当对模型类进行更改时，会创建一个新的迁移来修改数据库以匹配这些更改。要创建初始迁移（该迁移将创建一个新数据库并准备存储 `Calculation` 对象），请打开一个新的 PowerShell 命令提示符，导航到包含 `Platform.csproj` 文件的文件夹，然后运行清单 17-22 中所示的命令。

```
dotnet ef migrations add Initial
```

清单 17-22：创建迁移

`dotnet ef` 命令与 Entity Framework Core 相关。清单 17-22 中的命令创建了一个名为 `Initial` 的新迁移，这是项目第一个迁移的惯用名称。你会看到项目中添加了一个 `Migrations` 文件夹，其中包含的类文件语句用于准备数据库，以便存储数据模型中的对象。要应用迁移，请在 `Platform` 项目文件夹中运行清单 17-23 中所示的命令。

```
dotnet ef database update
```

清单 17-23：应用迁移

此命令执行清单 17-22 中创建的迁移中的命令，并使用它们来准备数据库，你可以在写入命令提示符的 SQL 语句中看到这些操作。

## 为数据库填充种子数据

大多数应用程序都需要一些种子数据，尤其是在开发期间。Entity Framework Core 确实提供了数据库种子数据填充功能，但对于大多数项目来说，它的用途有限，因为它不允许在数据库为存储的对象分配唯一键时填充种子数据。这是大多数数据模型中的一个重要功能，因为它意味着应用程序不必担心分配唯一键值。

一种更灵活的方法是使用常规的 Entity Framework Core 功能向数据库添加种子数据。在 `Platform/Models` 文件夹中创建一个名为 `SeedData.cs` 的文件，其代码如清单 17-24 所示。

```csharp
using Microsoft.EntityFrameworkCore;
namespace Platform.Models {
public class SeedData {
private CalculationContext context;
private ILogger<SeedData> logger;
private static Dictionary<int, int> data
= new Dictionary<int, int>() {
{1, 1}, {2, 3}, {3, 6}, {4, 10}, {5, 15},
{6, 21}, {7, 28}, {8, 36}, {9, 45}, {10, 55}
};
public SeedData(CalculationContext dataContext, ILogger<SeedData> log) {
context = dataContext;
logger = log;
}
public void SeedDatabase() {
context.Database.Migrate();
if (context.Calculations?.Count() == 0) {
logger.LogInformation("Preparing to seed database");
context.Calculations.AddRange(
data.Select(kvp => new Calculation() {
Count = kvp.Key, Result = kvp.Value
}));
context.SaveChanges();
logger.LogInformation("Database seeded");
} else {
logger.LogInformation("Database not seeded");
}
}
}
}
```

清单 17-24：`Platform/Models` 文件夹中 `SeedData.cs` 文件的内容

`SeedData` 类声明了对 `CalculationContext` 和 `ILogger<T>` 类型的构造函数依赖，这些依赖在 `SeedDatabase` 方法中用于准备数据库。上下文的 `Database.Migrate` 方法用于将任何挂起的迁移应用到数据库，而 `Calculations` 属性用于使用 `AddRange` 方法存储新数据，该方法接受一个 `Calculation` 对象序列。

新对象使用 `SaveChanges` 方法存储在数据库中。要使用 `SeedData` 类，请对 `Program.cs` 文件进行清单 17-25 中所示的更改。

```markdown
```csharp
using Platform.Services;
using Platform.Models;
using Microsoft.EntityFrameworkCore;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDistributedSqlServerCache(opts => {
    opts.ConnectionString = builder.Configuration["ConnectionStrings:CacheConnection"];
    opts.SchemaName = "dbo";
    opts.TableName = "DataCache";
});
builder.Services.AddResponseCaching();
builder.Services.AddSingleton<ICalculationService, CalculationService>();
builder.Services.AddDbContext<CalculationContext>(opts => {
    opts.UseSqlServer(builder.Configuration["ConnectionStrings:CalcConnection"]);
});
builder.Services.AddTransient<SeedData>();
var app = builder.Build();
app.UseResponseCaching();
app.MapEndpoint<SumEndpoint>("/sum/{count:int=1000000000}");
app.MapGet("/", async context => {
    await context.Response.WriteAsync("Hello World!");
});
bool cmdLineInit = (app.Configuration["INITDB"] ?? "false") == "true";
if (app.Environment.IsDevelopment() || cmdLineInit) {
    var seedData = app.Services.GetRequiredService<SeedData>();
    seedData.SeedDatabase();
}
if (!cmdLineInit) {
    app.Run();
}
```

*清单 17-25：在 Platform 文件夹的 `Program.cs` 文件中启用数据库种子数据填充*

我为 `SeedData` 类创建了一个服务，这意味着它将被实例化，并且其依赖关系将被解析，这比直接使用类构造函数更加方便。

如果托管环境是 `Development`，则数据库将在应用程序启动时自动填充种子数据。显式填充数据库也很有用，尤其是在为预发布或生产测试设置应用程序时。此语句检查名为 `INITDB` 的配置设置：

```csharp
...
bool cmdLineInit = (app.Configuration["INITDB"] ?? "false") == "true";
...
```

此设置可以通过命令行提供以填充数据库，之后应用程序将终止，因为用于开始监听 HTTP 请求的 `Run` 方法永远不会被调用。

要填充数据库，请打开一个新的 PowerShell 命令提示符，导航到项目文件夹，然后运行*清单 17-26* 中所示的命令。

```powershell
dotnet run INITDB=true
```

*清单 17-26：填充数据库*

应用程序将启动，数据库将填充 `SeedData` 类定义的十次计算结果，之后应用程序将终止。在填充过程中，您将看到发送到数据库的 SQL 语句，这些语句会检查是否有任何待处理的迁移，计算用于存储 `Calculation` 数据的表中的行数，如果表为空，则添加种子数据。

> **注意：** 如果需要重置数据库，可以使用 `dotnet ef database drop --force` 命令。然后，您可以使用 `dotnet run INITDB=true` 重新创建并再次填充数据库。

## 在端点中使用数据

端点和中间件组件通过声明对上下文类的依赖关系，并使用其 `DbSet<T>` 属性执行 LINQ 查询来访问 Entity Framework Core 数据。LINQ 查询被转换为 SQL 并发送到数据库。从数据库接收到的行数据用于创建数据模型对象，这些对象用于生成响应。*清单 17-27* 更新了 `SumEndpoint` 类以使用 Entity Framework Core。

```csharp
using Microsoft.Extensions.Caching.Distributed;
using Platform.Services;
using Platform.Models;

namespace Platform {
    public class SumEndpoint {
        public async Task Endpoint(HttpContext context,
            CalculationContext dataContext) {
            int count;
            int.TryParse((string?)context.Request.RouteValues["count"],
                out count);
            long total = dataContext.Calculations?
                .FirstOrDefault(c => c.Count == count)?.Result ?? 0;
            if (total == 0) {
                for (int i = 1; i <= count; i++) {
                    total += i;
                }
                dataContext.Calculations?.Add(new() {
                    Count = count, Result = total
                });
                await dataContext.SaveChangesAsync();
            }
            string totalString = $"({ DateTime.Now.ToLongTimeString() }) {total}";
            await context.Response.WriteAsync(
                $"({DateTime.Now.ToLongTimeString()}) Total for {count}"
                + $" values:\n{totalString}\n");
        }
    }
}
```

*清单 17-27：在 Platform 文件夹的 `SumEndpoint.cs` 文件中使用数据库*

端点使用 LINQ 的 `FirstOrDefault` 来搜索已存储的、与所请求计算对应的 `Calculation` 对象，如下所示：

```csharp
...
dataContext.Calculations?.FirstOrDefault(c => c.Count == count)?.Result ?? 0;
...
```

如果已存储了对象，则使用它来准备响应。如果没有，则执行计算，并通过以下语句存储一个新的 `Calculation` 对象：

```csharp
...
dataContext.Calculations?.Add(new Calculation() { Count = count, Result = total});
await dataContext.SaveChangesAsync();
...
```

`Add` 方法用于告知 Entity Framework Core 应存储该对象，但在调用 `SaveChangesAsync` 方法之前，更新不会执行。要查看更改的效果，请重启 ASP.NET Core MVC（如果使用命令行，则不带 `INITDB` 参数）并请求 `http://localhost:5000/sum/10` URL。这是数据库已填充种子数据的计算之一，您将能够在应用程序生成的日志消息中看到发送到数据库的查询。
```

```sql
...
Executing DbCommand [Parameters=[@__count_0='?' (DbType = Int32)],
CommandType='Text', CommandTimeout='30']
SELECT TOP(1) [c].[Id], [c].[Count], [c].[Result]
FROM [Calculations] AS [c]
WHERE [c].[Count] = @__count_0
...
```

如果您请求 `http://localhost:5000/sum/100`，数据库将被查询，但不会找到结果。端点执行计算并将结果存储到数据库中，然后生成如图 17-5 所示的结果。

![图 17-5：执行计算](img/338050_9_En_17_Fig5_HTML.jpg)

一旦结果存储在数据库中，后续对同一 URL 的请求将使用存储的数据来满足。您可以在 `Entity Framework Core` 生成的日志输出中看到用于存储数据的 SQL 语句。

```sql
...
Executing DbCommand [Parameters=[@p0='?' (DbType = Int32), @p1='?' (DbType = Int64)],
CommandType='Text', CommandTimeout='30']
SET NOCOUNT ON;
INSERT INTO [Calculations] ([Count], [Result])
VALUES (@p0, @p1);
SELECT [Id]
FROM [Calculations]
WHERE @@ROWCOUNT = 1 AND [Id] = scope_identity();
...
```

> **注意：** 请注意，从数据库检索的数据不会被缓存，每个请求都会导致一个新的 SQL 查询。根据您所需查询的频率和复杂性，您可能希望使用本章前面描述的技术来缓存数据值或响应。

## 启用敏感数据日志记录

`Entity Framework Core` 不会在其生成的日志消息中包含参数值，这就是日志输出包含问号的原因，如下所示：

```sql
...
Executing DbCommand [Parameters=[@__count_0='?' (DbType = Int32)], CommandType='Text', CommandTimeout='30']
...
```