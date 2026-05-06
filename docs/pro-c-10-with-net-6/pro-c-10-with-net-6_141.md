# 内置依赖注入

依赖注入（DI）是一种支持对象间松散耦合的机制。与其直接创建依赖对象或将特定实现传递给类和/或方法，不如将参数定义为接口。这样，接口的任何实现都可以传递给类或方法，从而极大地提高了应用程序的灵活性。

DI 支持是 ASP.NET Core 重写的主要原则之一。不仅 `Program.cs` 文件（本章后面会介绍）中的顶层语句通过依赖注入接受所有配置和中间件服务，你的自定义类也可以（并且应该）被添加到服务容器中，以便注入到应用程序的其他部分。当一个项目被配置到 ASP.NET Core DI 容器中时，有三种生命周期选项，如表 31-5 所示。

**表 31-5.** 服务的生命周期选项

| 生命周期选项 | 提供的功能 |
|-----------------|------------------------|
| Transient       | 每次需要时*都*会创建。 |
| Scoped          | 每个请求创建一次。推荐用于 Entity Framework `DbContext` 对象。 |
| Singleton       | 在首次请求时创建一次，然后在对象的生命周期内重复使用。这是推荐的方法，而不是将你的类实现为单例。 |

> **注意：** 如果你想使用不同的依赖注入容器，ASP.NET Core 在设计时就考虑到了这种灵活性。请查阅文档以了解如何接入不同的容器：[`docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection`](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection)

服务通过添加到应用程序的 `IServiceCollection` 来加入 DI 容器。当在 .NET 6 Web 应用程序中使用顶层语句模板时，`IServiceCollection` 由 `WebApplicationBuilder` 实例化，并且此实例用于将服务添加到容器中。

在向 DI 容器添加服务时，请确保在构建 `WebApplication` 对象的行之前添加它们：

```csharp
var app = builder.Build();
```

> **注意：** 在 .NET 6 之前的 Web 应用程序中，启动过程涉及一个 `Program.cs` 类和另一个名为 `Startup.cs` 的类（按惯例）。在 .NET 6 中，所有配置都在 `Program.cs` 文件的顶层语句中完成。这将在“配置 Web 应用程序”一节中介绍。

## 向依赖注入容器添加 Web 应用程序支持

在创建基于 MVC 的 Web 应用程序时，`AddControllersWithView()` 方法会添加必要的服务来支持 ASP.NET Core 中的 MVC 模式。以下代码（位于 `AutoLot.Mvc` 项目的 `Program.cs` 文件中）访问 `WebApplicationBuilder` 的 `IServiceCollection`，并为控制器和视图添加所需的 DI 支持：

```csharp
var builder = WebApplication.CreateBuilder(args);

// 向容器添加服务。
builder.Services.AddControllersWithViews();
```

RESTful 服务 Web 应用程序不使用视图，但需要控制器支持，因此它们使用 `AddControllers()` 方法。ASP.NET Core 的 API 模板还添加了对 Swagger（OpenAPI 的 .NET 实现）和 ASP.NET Core 端点资源管理器的支持：

```csharp
var builder = WebApplication.CreateBuilder(args);

// 向容器添加服务。
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();
```

> **注意：** Swagger 和 OpenAPI 将在下一章中介绍。



最后，基于 Razor 页面的应用程序必须使用 `AddRazorPages()` 方法启用 Razor 页面支持：

```
var builder = WebApplication.CreateBuilder(args);

// 向容器中添加服务。
builder.Services.AddRazorPages();
```

## 将派生的 DbContext 类添加到 DI 容器中

在 ASP.NET Core 应用程序中注册派生的 `DbContext` 类，可以让 DI 容器处理上下文的初始化和生命周期。`AddDbContext<>()`/`AddDbContextPool()` 方法会将配置正确的上下文类添加到 DI 容器中。`AddDbContextPool()` 版本会创建一个实例池，这些实例在请求之间会被清理，确保请求之间不会出现数据污染。这可以提高应用程序的性能，因为一旦上下文被添加到池中，就无需再为创建上下文而付出启动成本。

首先，在 `AutoLot.Api`、`AutoLot.Mvc`、`AutoLot.Web` 项目的 `GlobalUsings.cs` 文件中添加以下全局 using 语句：

```
global using AutoLot.Dal.EfStructures;
global using AutoLot.Dal.Initialization;
global using Microsoft.EntityFrameworkCore;
```

以下代码（必须添加到每个 Web 项目的 `Program.cs` 文件中）从 JSON 配置文件中获取连接字符串，并将 `ApplicationDbContext` 作为池化资源添加到服务集合中：

```
var connectionString = builder.Configuration.GetConnectionString("AutoLot");
builder.Services.AddDbContextPool<ApplicationDbContext>(
    options => options.UseSqlServer(connectionString,
        sqlOptions => sqlOptions.EnableRetryOnFailure().CommandTimeout(60)));
```

现在，每当需要 `ApplicationDbContext` 的实例时，依赖注入（DI）系统将负责创建（或从池中获取）以及回收实例（或将其返回到池中）。

EF Core 6 引入了一组最小 API，用于将派生的 `DbContext` 类添加到服务集合中。除了之前的代码，你还可以使用以下快捷方式：

```
builder.Services.AddSqlServer<ApplicationDbContext>(connectionString, options =>
{
    options.EnableRetryOnFailure().CommandTimeout(60);
});
```

请注意，最小 API 不具备相同级别的功能。某些功能（如 `DbContext` 池化）不受支持。有关最小 API 的更多信息，请参阅以下位置的文档：[`docs.microsoft.com/en-us/ef/core/what-is-new/ef-core-6.0/`](https://docs.microsoft.com/en-us/ef/core/what-is-new/ef-core-6.0/whatsnew#miscellaneous-improvements) [whatsnew#miscellaneous-improvements](https://docs.microsoft.com/en-us/ef/core/what-is-new/ef-core-6.0/whatsnew#miscellaneous-improvements)。

## 将自定义服务添加到依赖注入容器中

应用程序服务（如 `AutoLot.Dal` 项目中的仓储）可以使用表 31-5 中的生命周期选项之一添加到 DI 容器中。例如，要将 `CarRepo` 作为服务添加到 DI 容器中，你可以使用以下代码：

```
services.AddScoped<ICarRepo, CarRepo>();
```

上面的示例将一个作用域服务（`AddScoped<>()`）添加到 DI 容器中，指定了服务类型（`ICarRepo`）和要注入的具体实现（`CarRepo`）。你可以直接在 `Program.cs` 文件中将所有仓储添加到所有 Web 应用程序中，也可以创建一个扩展方法来封装这些调用。这样可以使 `Program.cs` 文件保持整洁。

在创建扩展方法之前，将 `AutoLot.Services` 项目中的 `GlobalUsings.cs` 文件更新为以下内容：

```
global using AutoLot.Dal.Repos;
global using AutoLot.Dal.Repos.Base;
global using AutoLot.Dal.Repos.Interfaces;
global using AutoLot.Models.Entities;
global using AutoLot.Models.Entities.Base;
global using Microsoft.AspNetCore.Builder;
global using Microsoft.Extensions.DependencyInjection;
global using Microsoft.Extensions.Configuration;
global using Microsoft.Extensions.Hosting;
global using Microsoft.Extensions.Logging;
global using Serilog;
```



```csharp
global using Serilog.Context;
global using Serilog.Core.Enrichers;
global using Serilog.Events;
global using Serilog.Sinks.MSSqlServer;
global using System.Data;
global using System.Runtime.CompilerServices;
```

接下来，在 `AutoLot.Services` 项目中创建一个名为 `DataServices` 的新文件夹。在此文件夹中，创建一个名为 `DataServiceConfiguration` 的新公共静态类。将该类更新为以下内容：

```csharp
namespace AutoLot.Services.DataServices;

public static class DataServiceConfiguration
{
    public static IServiceCollection AddRepositories(this IServiceCollection services)
    {
        services.AddScoped<ICarDriverRepo, CarDriverRepo>();
        services.AddScoped<ICarRepo, CarRepo>();
        services.AddScoped<ICreditRiskRepo, CreditRiskRepo>();
        services.AddScoped<ICustomerOrderViewModelRepo, CustomerOrderViewModelRepo>();
        services.AddScoped<ICustomerRepo, CustomerRepo>();
        services.AddScoped<IDriverRepo, DriverRepo>();
        services.AddScoped<IMakeRepo, MakeRepo>();
        services.AddScoped<IOrderRepo, OrderRepo>();
        services.AddScoped<IRadioRepo, RadioRepo>();
        return services;
    }
}
```

接着，在每个 Web 应用程序（`AutoLot.Api`、`AutoLot.Mvc`、`AutoLot.Web`）的 `GlobalUsings.cs` 文件中添加以下内容：

```csharp
global using AutoLot.Services.DataServices;
```

最后，在每个 Web 应用程序的顶级语句中添加以下代码，确保将其添加到构建 `WebApplication` 的代码行之上：

```csharp
builder.Services.AddRepositories();
```

## 依赖层次结构

当存在依赖链时，所有依赖项都必须添加到 DI 容器中，否则当 DI 容器尝试实例化具体类时会发生运行时错误。回想一下我们的仓储，它们每个都有一个公共构造函数，该构造函数接受一个 `ApplicationDbContext` 实例，而该实例是在添加仓储之前添加到 DI 容器中的。如果 `ApplicationDbContext` 不在 DI 容器中，那么依赖它的仓储将无法被构造。

## 注入依赖项

DI 容器中的服务可以注入到类构造函数和方法、Razor 视图、Razor 页面以及 `PageModel` 类中。当注入到控制器或 `PageModel` 类的构造函数时，将需要注入的类型添加到构造函数中，如下所示：

```csharp
// 控制器
public class CarsController : Controller
{
    private readonly ICarRep _repo;
    public CarsController(ICarRepo repo)
    {
        _repo = repo;
    }
    // 为简洁起见，省略其余部分
}

// PageModel
public class CreateModel : PageModel
{
    private readonly ICarRepo _repo;
    public CreateModel(ICarRepo repo)
    {
        _repo = repo;
    }
    // 为简洁起见，省略其余部分
}
```

操作方法（Action Methods）和页面处理程序方法（Page Handler Methods）支持方法注入。为了区分绑定目标和来自 DI 容器的服务，必须使用 `FromServices` 属性：

```csharp
// 控制器
public class CarsController : Controller
{
    [HttpPost]
    [ValidateAntiForgeryToken]
    public async Task<IActionResult> CreateAsync([FromServices]ICarRepo repo)
    {
        // 执行某些操作
    }
    // 为简洁起见，省略其余部分
}

// PageModel
public class CreateModel : PageModel
{
    public async Task<IActionResult> OnPostAsync([FromServices]ICarRepo repo)
    {
        // 执行某些操作
    }
    // 为简洁起见，省略其余部分
}
```

> **注意：** 您可能会疑惑何时应该使用构造函数注入与方法注入，答案当然是“视情况而定”。我倾向于对在整个类中使用的服务使用构造函数注入，而对更聚焦的场景使用方法注入。

要注入到 MVC 视图或 Razor 页面视图中，请使用 `@inject` 命令：

```razor
@inject ICarRepo Repo
```

## 在 Program.cs 中获取依赖项

您可能会疑惑当您在 `Program.cs` 文件的顶级语句中时，如何从 DI 容器中获取依赖项。例如，如果您想初始化数据库，您需要一个 `ApplicationDbContext` 的实例。这里没有构造函数、操作方法、页面处理程序方法或视图来注入该实例。



除了传统的依赖注入技术外，还可以直接从应用程序的`ServiceProvider`中检索服务。`WebApplication`通过`Services`属性公开已配置的`ServiceProvider`。要获取服务，首先创建`IServiceScope`的实例，这提供了一个生命周期容器来持有服务。然后从`IServiceScope`获取`ServiceProvider`，它将在当前作用域内提供服务。

假设你希望在开发环境中运行时选择性地清除并重新填充数据库。为此，首先在每个 Web 项目的`appsettings.Development.json`文件中添加以下行：

```json
"RebuildDatabase": true,
```

接下来，在每个 Web 项目的`appsettings.Production.json`文件中添加以下行：

```json
"RebuildDatabase": false,
```

在`Program.cs`的`if`语句的开发块中，如果`RebuildDatabase`的配置值为`true`，则创建一个新的`IServiceScope`来获取`ApplicationDbContext`的实例，并使用它调用`ClearAndReseedDatabase()`方法（示例来自`AutoLot.Mvc`项目）：

```csharp
if (env.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
    //Initialize the database
    if (app.Configuration.GetValue<bool>("RebuildDatabase"))
    {
        using var scope = app.Services.CreateScope();
        var dbContext = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();
        SampleDataInitializer.ClearAndReseedDatabase(dbContext);
    }
}
```

对`AutoLot.Web`项目中的`Program.cs`文件进行完全相同的更改。`AutoLot.Api`项目中的`Program.cs`文件更新如下所示：

```csharp
if (app.Environment.IsDevelopment())
{
    //Initialize the database
    if (app.Configuration.GetValue<bool>("RebuildDatabase"))
    {
        using var scope = app.Services.CreateScope();
        var dbContext = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();
        SampleDataInitializer.ClearAndReseedDatabase(dbContext);
    }
}
```

### 构建共享数据服务

为了结束关于依赖注入的讨论，我们将构建一组数据服务，这些服务将由`AutoLot.Mvc`和`AutoLot.Web`项目共同使用。这些服务的目的是为所有数据访问提供一组统一的接口。接口将有两个具体实现：一个将调用`AutoLot.Api`项目，另一个将直接调用`AutoLot.Dal`代码。添加到 DI 容器中的具体实现将由项目配置设置决定。

### 接口

首先，在`AutoLot.Services`项目的`DataServices`目录中创建一个名为`Interfaces`的新目录。接下来，将以下`IDataServiceBase<T>`接口添加到`Interfaces`目录中：

```csharp
namespace AutoLot.Services.DataServices.Interfaces;

public interface IDataServiceBase<TEntity> where TEntity : BaseEntity, new()
{
    Task<IEnumerable<TEntity>> GetAllAsync();
    Task<TEntity> FindAsync(int id);
    Task<TEntity> UpdateAsync(TEntity entity, bool persist = true);
    Task DeleteAsync(TEntity entity, bool persist = true);
    Task<TEntity> AddAsync(TEntity entity, bool persist = true);
    //implemented ghost method since it won’t be used by the API data service
    void ResetChangeTracker() {}
}
```

`IMakeDataService`接口简单地实现了`IDataServiceBase<Make>`接口：

```csharp
namespace AutoLot.Services.DataServices.Interfaces;

public interface IMakeDataService : IDataServiceBase<Make>
{
}
```

`ICarDataService`接口实现了`IDataServiceBase<Car>`接口，并添加了一个按`Make Id`获取`Car`记录的方法：

```csharp
namespace AutoLot.Services.DataServices.Interfaces;

public interface ICarDataService : IDataServiceBase<Car>
{
    Task<IEnumerable<Car>> GetAllByMakeIdAsync(int? makeId);
}
```

将以下全局`using`语句添加到`GlobalUsing.cs`文件中：

```csharp
global using AutoLot.Services.DataServices.Interfaces;
```

### `AutoLot.Dal`直接实现



首先，在 `DataServices` 目录中创建一个名为 `Dal` 的新目录，并在 `Dal` 目录中添加一个名为 `Base` 的新目录。添加一个名为 `DalServiceBase` 的新类，将其设为 `public abstract` 并实现 `IDataServiceBase<T>` 接口：

```csharp
namespace AutoLot.Services.DataServices.Dal.Base;

public abstract class DalDataServiceBase<TEntity> : IDataServiceBase<TEntity>
    where TEntity : BaseEntity, new()
{
    // 实现代码写在这里
}
```

添加一个构造函数，接收 `IBaseRepo<T>` 的实例，并将其赋值给一个类级变量：

```csharp
protected readonly IBaseRepo<TEntity> MainRepo;

protected DalDataServiceBase(IBaseRepo<TEntity> mainRepo)
{
    MainRepo = mainRepo;
}
```

回想一下，基础接口上的所有创建、读取、更新和删除（CRUD）方法都被定义为 `Task` 或 `Task<T>`。之所以这样定义，是因为对 RESTful 服务的调用是异步的。另外，回想一下，使用 `AutoLot.Dal` 构建的仓库方法并不是异步的。这主要是出于教学目的，避免给学习 EF Core 增加额外的复杂性。由于其余的数据服务实现已经完成，你可以选择保持仓库方法的同步（如下所示），或者重构仓库以添加异步版本的方法。

基础方法调用 `MainRepo` 中的相关方法：

```csharp
public async Task<IEnumerable<TEntity>> GetAllAsync()
    => MainRepo.GetAllIgnoreQueryFilters();

public async Task<TEntity> FindAsync(int id) => MainRepo.Find(id);

public async Task<TEntity> UpdateAsync(TEntity entity, bool persist = true)
{
    MainRepo.Update(entity, persist);
    return entity;
}

public async Task DeleteAsync(TEntity entity, bool persist = true)
    => MainRepo.Delete(entity, persist);

public async Task<TEntity> AddAsync(TEntity entity, bool persist = true)
{
    MainRepo.Add(entity, persist);
    return entity;
}
```

最后一个方法重置上下文中的 `ChangeTracker`，将其清除以便重用：

```csharp
public void ResetChangeTracker()
{
    MainRepo.Context.ChangeTracker.Clear();
}
```

将以下全局 using 语句添加到 `GlobalUsings.cs` 文件中：

```csharp
global using AutoLot.Services.DataServices.Dal;
global using AutoLot.Services.DataServices.Dal.Base;
```

在 `Dal` 目录中添加一个名为 `MakeDalDataService.cs` 的新类，并将其更新为以下内容：

```csharp
namespace AutoLot.Services.DataServices.Dal;

public class MakeDalDataService : DalDataServiceBase<Make>, IMakeDataService
{
    public MakeDalDataService(IMakeRepo repo) : base(repo) { }
}
```

最后，添加一个名为 `CarDalDataService.cs` 的类，并将其更新为以下内容，以实现接口中的一个额外方法：

```csharp
namespace AutoLot.Services.DataServices.Dal;

public class CarDalDataService : DalDataServiceBase<Car>, ICarDataService
{
    private readonly ICarRepo _repo;

    public CarDalDataService(ICarRepo repo) : base(repo)
    {
        _repo = repo;
    }

    public async Task<IEnumerable<Car>> GetAllByMakeIdAsync(int? makeId) =>
        makeId.HasValue
            ? _repo.GetAllBy(makeId.Value)
            : MainRepo.GetAllIgnoreQueryFilters();
}
```

## API 的初始实现

API 版本数据服务的大部分实现将在下一节创建 HTTP 客户端工厂后完成。本节仅创建类，以演示如何切换接口的实现。首先，在 `DataServices` 目录中创建一个名为 `Api` 的新目录，并在 `Api` 目录中添加一个名为 `Base` 的新目录。添加一个名为 `ApiServiceBase` 的新类，将其设为 `public abstract` 并实现 `IDataServiceBase<T>` 接口：

```csharp
namespace AutoLot.Services.DataServices.Api.Base;

public abstract class ApiDataServiceBase<TEntity> : IDataServiceBase<TEntity>
    where TEntity : BaseEntity, new()
{
    protected ApiDataServiceBase()
    {
    }

    public async Task<IEnumerable<TEntity>> GetAllAsync()
        => throw new NotImplementedException();

    public async Task<TEntity> FindAsync(int id) => throw new NotImplementedException();

    public async Task<TEntity> UpdateAsync(TEntity entity, bool persist = true)
    {
        // 实现代码写在这里
    }
}
```



```csharp
throw new NotImplementedException();
```

