# 第三部分

## 18. 创建示例项目

在本章中，你将创建本书这一部分使用的示例项目。该项目包含一个简单的数据模型、一个用于格式化 HTML 内容的客户端包，以及一个简单的请求管道。

### 创建项目

打开一个新的 PowerShell 命令提示符，并运行清单 18-1 中所示的命令。

**提示**

你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```
dotnet new globaljson --sdk-version 6.0.100 --output WebApp
dotnet new web --no-https --output WebApp --framework net6.0
dotnet new sln -o WebApp
dotnet sln WebApp add WebApp
清单 18-1
创建项目
```

如果你使用的是 Visual Studio，请打开 `WebApp` 文件夹中的 `WebApp.sln` 文件。如果你使用的是 Visual Studio Code，请打开 `WebApp` 文件夹。当提示添加构建和调试项目所需的资产时，单击“是”按钮，如图 18-1 所示。

![](img/338050_9_En_18_Fig1_HTML.jpg)

图 18-1

添加项目资产

打开 `WebApp/Properties` 文件夹中的 `launchSettings.json` 文件，更改 HTTP 端口并禁用自动浏览器启动，如清单 18-2 所示。

```
{
"iisSettings": {
"windowsAuthentication": false,
"anonymousAuthentication": true,
"iisExpress": {
"applicationUrl": "http://localhost:5000",
"sslPort": 0
}
},
"profiles": {
"WebApp": {
"commandName": "Project",
"dotnetRunMessages": true,
"launchBrowser": false,
"applicationUrl": "http://localhost:5000",
"environmentVariables": {
"ASPNETCORE_ENVIRONMENT": "Development"
}
},
"IIS Express": {
"commandName": "IISExpress",
"launchBrowser": true,
"environmentVariables": {
"ASPNETCORE_ENVIRONMENT": "Development"
}
}
}
}
清单 18-2
在 Properties 文件夹的 launchSettings.json 文件中设置 HTTP 端口
```

### 添加数据模型

数据模型有助于演示使用 ASP.NET Core 构建 Web 应用程序的不同方式，展示如何组合复杂的响应以及用户如何提交数据。在接下来的部分中，我将创建一个简单的数据模型，并使用它来创建用于存储应用程序数据的数据库架构。

### 向项目添加 NuGet 包

数据模型将使用 Entity Framework Core 在 SQL Server LocalDB 数据库中存储和查询数据。要添加 Entity Framework Core 的 NuGet 包，请在 `WebApp` 项目文件夹中使用 PowerShell 命令提示符运行清单 18-3 中所示的命令。

```
dotnet add package Microsoft.EntityFrameworkCore.Design --version 6.0.0
dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 6.0.0
清单 18-3
向项目添加包
```

如果你使用的是 Visual Studio，可以通过选择“项目”➤“管理 NuGet 包”来添加包。注意选择要添加到项目中的正确包版本。

如果你没有遵循前面章节中的示例，则需要安装用于创建和管理 Entity Framework Core 迁移的全局工具包。运行清单 18-4 中所示的命令，以删除任何现有版本的包并安装本书所需的版本。（如果你在前面的章节中安装了此版本的工具包，则可以跳过这些命令。）

```
dotnet tool uninstall --global dotnet-ef
dotnet tool install --global dotnet-ef --version 6.0.0
清单 18-4
安装全局工具包
```

#### 创建数据模型

本书这一部分的数据模型将由三个相关的类组成：`Product`、`Supplier` 和 `Category`。创建一个名为 `Models` 的新文件夹，并向其中添加一个名为 `Category.cs` 的类文件，其内容如清单 18-5 所示。

```
namespace WebApp.Models {
public class Category {
public long CategoryId { get; set; }
public string Name { get; set; } = string.Empty;
public IEnumerable? Products { get; set; }
}
}
清单 18-5
Models 文件夹中 Category.cs 文件的内容
```

向 `Models` 文件夹添加一个名为 `Supplier.cs` 的类，并使用它来定义清单 18-6 中所示的类。

```
namespace WebApp.Models {
public class Supplier {
public long SupplierId { get; set; }
public string Name { get; set; } = string.Empty;
public string City { get; set; } = string.Empty;
public IEnumerable? Products { get; set; }
}
}
清单 18-6
Models 文件夹中 Supplier.cs 文件的内容
```

接下来，向 `Models` 文件夹添加一个名为 `Product.cs` 的类，并使用它来定义清单 18-7 中所示的类。

```
using System.ComponentModel.DataAnnotations.Schema;
namespace WebApp.Models {
public class Product {
public long ProductId { get; set; }
public string Name { get; set; } = string.Empty;
[Column(TypeName = "decimal(8, 2)")]
public decimal Price { get; set; }
public long CategoryId { get; set; }
public Category? Category { get; set; }
public long SupplierId { get; set; }
public Supplier? Supplier { get; set; }
}
}
清单 18-7
Models 文件夹中 Product.cs 文件的内容
```

三种数据模型类各自定义了一个关键属性，当存储新对象时，该属性的值将由数据库分配。此外，还有一些导航属性，用于查询相关数据，例如，可以查询特定类别中的所有产品。

`Price` 属性已使用 `Column` 特性进行修饰，该特性指定了将存储在数据库中的值的精度。C# 和 SQL 数值类型之间并非一一对应，`Column` 特性告诉 Entity Framework Core 在数据库中应使用哪种 SQL 类型来存储 `Price` 值。在本例中，`decimal(8, 2)` 类型将允许总共八位数字，其中包括小数点后的两位。

为了创建提供数据库访问权限的 Entity Framework Core 上下文类，请在 `Models` 文件夹中添加一个名为 `DataContext.cs` 的文件，并添加清单 18-8 中所示的代码。

```
using Microsoft.EntityFrameworkCore;
namespace WebApp.Models {
public class DataContext : DbContext {
public DataContext(DbContextOptions opts)
: base(opts) { }
```

public DbSet<Product> Products => Set<Product>();

public DbSet<Category> Categories => Set<Category>();

public DbSet<Supplier> Suppliers => Set<Supplier>();

}

}

上下文类定义了用于查询数据库中 `Product`、`Category` 和 `Supplier` 数据的属性。

## 准备种子数据

在 `Models` 文件夹中添加一个名为 `SeedData.cs` 的类，并添加清单 18-9 中所示的代码，以定义用于填充数据库的种子数据。

```csharp
using Microsoft.EntityFrameworkCore;

namespace WebApp.Models {

public static class SeedData {

public static void SeedDatabase(DataContext context) {

context.Database.Migrate();

if (context.Products.Count() == 0 && context.Suppliers.Count() == 0

&& context.Categories.Count() == 0) {

Supplier s1 = new Supplier

{ Name = "Splash Dudes", City = "San Jose"};

Supplier s2 = new Supplier

{ Name = "Soccer Town", City = "Chicago"};

Supplier s3 = new Supplier

{ Name = "Chess Co", City = "New York"};

Category c1 = new Category { Name = "Watersports" };

Category c2 = new Category { Name = "Soccer" };

Category c3 = new Category { Name = "Chess" };

context.Products.AddRange(

new Product {  Name = "Kayak", Price = 275,

Category = c1, Supplier = s1},

new Product {  Name = "Lifejacket", Price = 48.95m,

Category = c1, Supplier = s1},

new Product {  Name = "Soccer Ball", Price = 19.50m,

Category = c2, Supplier = s2},

new Product {  Name = "Corner Flags", Price = 34.95m,

Category = c2, Supplier = s2},

new Product {  Name = "Stadium", Price = 79500,

Category = c2, Supplier = s2},

new Product {  Name = "Thinking Cap", Price = 16,

Category = c3, Supplier = s3},

new Product {  Name = "Unsteady Chair", Price = 29.95m,

Category = c3, Supplier = s3},

new Product {  Name = "Human Chess Board", Price = 75,

Category = c3, Supplier = s3},

new Product {  Name = "Bling-Bling King", Price = 1200,

Category = c3, Supplier = s3}

);

context.SaveChanges();

}

}

}

}
```

静态 `SeedDatabase` 方法确保所有待处理的迁移都已应用到数据库。如果数据库为空，则会用类别、供应商和产品进行种子填充。Entity Framework Core 将负责将对象映射到数据库的表中，并且在存储数据时，关键属性将自动分配。

## 配置 Entity Framework Core 服务和中间件

对 `Program.cs` 文件进行清单 18-10 中所示的更改，这些更改配置了 Entity Framework Core 并设置了 `DataContext` 服务，本书本部分将使用这些服务来访问数据库。

```csharp
using Microsoft.EntityFrameworkCore;

using WebApp.Models;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<DataContext>(opts => {

opts.UseSqlServer(builder.Configuration[

"ConnectionStrings:ProductConnection"]);

opts.EnableSensitiveDataLogging(true);

});

var app = builder.Build();

app.MapGet("/", () => "Hello World!");

var context = app.Services.CreateScope().ServiceProvider

.GetRequiredService<DataContext>();

SeedData.SeedDatabase(context);

app.Run();
```

`DataContext` 服务是作用域服务，这意味着我必须创建一个作用域来获取 `SeedDatabase` 方法所需的服务。

为了定义将用于应用程序数据的连接字符串，请在 `appsettings.json` 文件中添加清单 18-11 中所示的配置设置。连接字符串应在一行内输入。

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

"ConnectionStrings": {

"ProductConnection": "Server=(localdb)\\MSSQLLocalDB;Database=Products;MultipleActiveResultSets=True"

}

}
```

除了连接字符串之外，清单 18-11 还设置了 Entity Framework Core 的日志记录详细程度，以便记录发送到数据库的 SQL 查询。

## 创建并应用迁移

为了创建将设置数据库架构的迁移，请在 `WebApp` 项目文件夹中使用 PowerShell 命令提示符运行清单 18-12 中所示的命令。

```
dotnet ef migrations add Initial
```

迁移创建完成后，使用清单 18-13 中所示的命令将其应用到数据库。

```
dotnet ef database update
```

应用程序显示的日志消息将展示发送到数据库的 SQL 命令。

> **注意**
> 如果需要重置数据库，请运行 `dotnet ef database drop --force` 命令，然后运行清单 18-13 中的命令。

## 添加 CSS 框架

后续章节将演示生成 HTML 响应的不同方式。运行清单 18-14 中所示的命令，以移除任何现有版本的 LibMan 包，并安装本书使用的版本。（如果您在前面的章节中已安装此版本的 LibMan，则可以跳过这些命令。）

```
dotnet tool uninstall --global Microsoft.Web.LibraryManager.Cli

dotnet tool install --global Microsoft.Web.LibraryManager.Cli --version 2.1.113
```

为了添加 Bootstrap CSS 框架以便对 HTML 响应进行样式设置，请在 `WebApp` 项目文件夹中运行清单 18-15 中所示的命令。

```
libman init -p cdnjs

libman install bootstrap@5.1.3 -d wwwroot/lib/bootstrap
```

# 配置请求管道

为了定义一个简单的中间件组件，用于确保示例项目已正确设置，请在 `WebApp` 文件夹中添加一个名为 `TestMiddleware.cs` 的类文件，并添加清单 18-16 中所示的代码。

```csharp
using WebApp.Models;
namespace WebApp {
public class TestMiddleware {
private RequestDelegate nextDelegate;
public TestMiddleware(RequestDelegate next) {
nextDelegate = next;
}
public async Task Invoke(HttpContext context, DataContext dataContext) {
if (context.Request.Path == "/test") {
await context.Response.WriteAsync(
$"There are {dataContext.Products.Count()} products\n");
await context.Response.WriteAsync(
$"There are {dataContext.Categories.Count()} categories\n");
await context.Response.WriteAsync(
$"There are {dataContext.Suppliers.Count()} suppliers\n");
} else {
await nextDelegate(context);
}
}
}
}
```

清单 18-16 `WebApp` 文件夹中 `TestMiddleware.cs` 文件的内容

将中间件组件添加到请求管道中，如清单 18-17 所示。

```csharp
using Microsoft.EntityFrameworkCore;
using WebApp.Models;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<DataContext>(opts => {
    opts.UseSqlServer(builder.Configuration[
        "ConnectionStrings:ProductConnection"]);
    opts.EnableSensitiveDataLogging(true);
});

var app = builder.Build();

app.UseMiddleware<TestMiddleware>();

app.MapGet("/", () => "Hello World!");

var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService<DataContext>();

SeedData.SeedDatabase(context);

app.Run();
```

清单 18-17 在 `WebApp` 文件夹的 `Program.cs` 文件中添加中间件组件

# 运行示例应用程序

在 `WebApp` 项目文件夹中运行清单 18-18 所示的命令来启动应用程序。

```bash
dotnet run
```

清单 18-18 运行示例应用程序

使用一个新的浏览器标签页，请求 `http://localhost:5000/test`，你将看到如图 18-2 所示的响应。

![img/338050_9_En_18_Fig2_HTML.jpg](img/338050_9_En_18_Fig2_HTML.jpg)

图 18-2 运行示例应用程序

# 总结

在本章中，我创建了本书这一部分中使用的示例应用程序。该项目使用空模板创建，包含一个依赖 Entity Framework Core 的数据模型，并配置了一个包含简单测试中间件组件的请求管道。在下一章中，我将展示如何使用 ASP.NET Core 创建 Web 服务。

# 19. 创建 RESTful Web 服务

Web 服务接收 HTTP 请求并生成包含数据的响应。在本章中，我将解释如何使用 MVC 框架（它是 ASP.NET Core 的一个组成部分）提供的功能，在第 2 部分描述的能力基础上构建 Web 服务。

Web 服务的特性意味着本章中的一些示例需要使用 PowerShell 提供的命令行工具进行测试，并且务必完全按照所示输入命令。第 20 章将介绍用于处理 Web 服务的更复杂工具，但在书籍章节中，命令行方法更适合跟随示例，尽管在输入时可能会感觉有些不便。表 19-1 将 RESTful Web 服务置于上下文中。

**表 19-1** RESTful Web 服务背景信息

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | Web 服务提供对应用程序数据的访问，通常以 JSON 格式表示。 |
| 它们为什么有用？ | Web 服务最常用于为富客户端应用程序提供数据。 |
| 它们如何使用？ | URL 和 HTTP 方法的组合描述了一个操作，该操作由端点或控制器定义的动作方法处理。 |
| 是否存在陷阱或限制？ | 关于如何实现 Web 服务没有广泛共识，必须注意只生成客户端期望的数据。 |
| 是否有替代方案？ | 有几种不同的方法可以为客户端提供数据，尽管 RESTful Web 服务是最常见的。 |

表 19-2 总结了本章内容。

**表 19-2** 本章总结

| 问题 | 解决方案 | 代码清单 |
| --- | --- | --- |
| 定义 Web 服务 | 在 `Program.cs` 文件中定义端点，或创建一个包含与所需操作相对应的操作方法（Action Method）的控制器。 | 3–13 |
| 随时间生成数据序列 | 使用 `IAsyncEnumerable<T>` 响应，这可以防止在生成结果时阻塞请求线程。 | 14 |
| 防止请求值用于敏感数据属性 | 使用绑定目标将模型绑定过程限制为仅安全属性。 | 15–17 |
| 表达非数据结果 | 使用操作结果（Action Result）来描述 ASP.NET Core 应发送的响应。 | 18–23 |
| 验证数据 | 使用 ASP.NET Core 模型绑定和模型验证功能。 | 24–26 |
| 自动验证请求 | 使用 `ApiController` 特性。 | 27 |
| 从数据响应中省略空值 | 映射数据对象以过滤掉属性，或配置 JSON 序列化器以忽略 `null` 属性。 | 28–32 |

## 本章准备

在本章中，我将继续使用第 18 章中创建的 `WebApp` 项目。为本章做准备，请打开一个新的 PowerShell 命令提示符，导航到包含 `WebApp.csproj` 文件的文件夹，然后运行代码清单 19-1 中所示的命令来删除数据库。

> **提示** 你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```bash
dotnet ef database drop --force
```

代码清单 19-1 删除数据库

在项目文件夹中运行代码清单 19-2 中所示的命令来启动应用程序。

```bash
dotnet run
```

代码清单 19-2 启动示例应用程序

ASP.NET Core 启动后，请求 URL `http://localhost:5000/test`，你将看到图 19-1 所示的响应。

![img/338050_9_En_19_Fig1_HTML.jpg](img/338050_9_En_19_Fig1_HTML.jpg)

**图 19-1** 运行示例应用程序

## 理解 RESTful Web 服务

Web 服务通过 HTTP 请求响应数据，这些数据可以被客户端（如 JavaScript 应用程序）使用。Web 服务应该如何工作并没有硬性规定，但最常见的方法是采用表述性状态转移（REST）模式。REST 没有权威规范，对于什么构成 RESTful Web 服务也没有共识，但有一些广泛用于 Web 服务的共同主题。缺乏详细规范导致了对 REST 含义以及如何创建 RESTful Web 服务的无休止争论，如果你创建的 Web 服务能用于你的项目，所有这些都可以安全地忽略。

### 理解请求 URL 和方法

REST 的核心前提——也是唯一获得广泛共识的方面——是 Web 服务通过 URL 和 HTTP 方法（如 GET 和 POST，也称为 HTTP *动词*）的组合来定义 API。方法指定了操作的类型，而 URL 则指定了该操作所应用的一个或多个数据对象。

例如，以下是一个可能在示例应用程序中标识 `Product` 对象的 URL：

```
/api/products/1
```

# 使用 ASP.NET Core 创建 Web 服务

此 URL 可能标识了其 `ProductId` 属性值为 `1` 的 `Product` 对象。URL 标识了 `Product`，但指定如何处理它的是 HTTP 方法。表 19-3 列出了 Web 服务中常用的 HTTP 方法及其通常表示的操作。

`表 19-3` HTTP 方法与操作

| HTTP 方法 | 描述 |
| --- | --- |
| `GET` | 此方法用于检索一个或多个数据对象。 |
| `POST` | 此方法用于创建新对象。 |
| `PUT` | 此方法用于更新现有对象。 |
| `PATCH` | 此方法用于更新现有对象的一部分。 |
| `DELETE` | 此方法用于删除对象。 |

## 理解 JSON

大多数 RESTful Web 服务使用 JavaScript 对象表示法（JSON）格式来格式化响应数据。JSON 之所以流行，是因为它简单且易于被 JavaScript 客户端使用。JSON 在 [`www.json.org`](http://www.json.org) 有详细描述，但你无需理解 JSON 的每个方面即可创建 Web 服务，因为 ASP.NET Core 提供了创建 JSON 响应所需的所有功能。

### 理解 RESTful Web 服务的替代方案

REST 不是设计 Web 服务的唯一方式，还有一些流行的替代方案。*GraphQL* 与 React JavaScript 框架关系最密切，但它可以更广泛地使用。与通过 URL 和 HTTP 方法的单独组合提供特定查询的 REST Web 服务不同，GraphQL 提供对所有应用程序数据的访问，并允许客户端仅以他们需要的格式查询所需的数据。GraphQL 的设置可能很复杂——并且可能需要更复杂的客户端——但其结果是产生一个更灵活的 Web 服务，让客户端的开发者能够控制他们消费的数据。ASP.NET Core 不直接支持 GraphQL，但有可用的 .NET 实现。更多详情请参见 [`https://graphql.org`](https://graphql.org)。

另一个新的替代方案是 gRPC，这是一个完整的远程过程调用框架，专注于速度和效率。在撰写本文时，gRPC 不能在 Web 浏览器中使用（例如，不能与 Angular 或 React 框架一起使用），因为浏览器不提供 gRPC 制定其 HTTP 请求所需的细粒度访问。

## 使用最小 API 创建 Web 服务

当你了解 ASP.NET Core 为 Web 服务提供的功能时，很容易忘记它们是建立在第 2 部分描述的特性之上的。要创建一个简单的 Web 服务，请将代码清单 19-3 中所示的语句添加到 `Program.cs` 文件中。

```csharp
using Microsoft.EntityFrameworkCore;
using WebApp.Models;
using System.Text.Json;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDbContext(opts => {
    opts.UseSqlServer(builder.Configuration[
        "ConnectionStrings:ProductConnection"]);
    opts.EnableSensitiveDataLogging(true);
});

var app = builder.Build();
const string BASEURL = "api/products";

app.MapGet($"{BASEURL}/{{id}}", async (HttpContext context, DataContext data) => {
    string? id = context.Request.RouteValues["id"] as string;
    if (id != null) {
        Product? p = data.Products.Find(long.Parse(id));
        if (p == null) {
            context.Response.StatusCode = StatusCodes.Status404NotFound;
        } else {
            context.Response.ContentType = "application/json";
            await context.Response
                .WriteAsync(JsonSerializer.Serialize(p));
        }
    }
});

app.MapGet(BASEURL, async (HttpContext context, DataContext data) => {
    context.Response.ContentType = "application/json";
    await context.Response.WriteAsync(JsonSerializer
        .Serialize(data.Products));
});

app.MapPost(BASEURL, async (HttpContext context, DataContext data) => {
    Product? p = await
        JsonSerializer.DeserializeAsync(context.Request.Body);
    if (p != null) {
        await data.AddAsync(p);
        await data.SaveChangesAsync();
        context.Response.StatusCode = StatusCodes.Status200OK;
    }
});

app.MapGet("/", () => "Hello World!");

var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService<DataContext>();
SeedData.SeedDatabase(context);

app.Run();
```

`代码清单 19-3` 在 Platform 文件夹的 `Program.cs` 文件中创建 Web 服务

我在前几章中用于注册端点的相同 API 也可用于创建 Web 服务，只需使用您之前见过的功能即可。`MapGet` 和 `MapPost` 方法用于创建三个路由，所有这些路由都匹配以 `/api` 开头的 URL，这是 Web 服务的常规前缀。

第一个路由的端点从一个段变量中接收一个值，该值用于在数据库中定位单个 `Product` 对象。第二个路由的端点检索数据库中的所有 `Product` 对象。第三个端点处理 POST 请求，并读取请求体以获取要添加到数据库中的新对象的 JSON 表示形式。

有更好的 ASP.NET Core 功能可用于创建 Web 服务，您很快就会看到，但清单 19-3 中的代码展示了如何将 HTTP 方法和 URL 结合起来描述一个操作，这是创建 Web 服务的关键概念。

要测试 Web 服务，请重启 ASP.NET Core 并请求 `http://localhost:5000/api/products/1`。该请求将与清单 19-3 中定义的第一个路由匹配，并产生如图 19-2 左侧所示的响应。接下来，请求 `http://localhost:5000/api/products`，该请求将与第二个路由匹配，并产生如图 19-2 右侧所示的响应。

![](img/338050_9_En_19_Fig2_HTML.jpg)

`图 19-2` Web 服务响应

> **注意**
> 图中显示的响应中 `Supplier` 和 `Category` 属性包含 `null` 值，因为 LINQ 查询未包含相关数据。详情请参见第 20 章。

测试第三个路由需要采用不同的方法，因为无法使用浏览器发送 HTTP POST 请求。打开一个新的 PowerShell 命令提示符，并运行清单 19-4 中所示的命令。务必完全按照所示输入命令，因为 `Invoke-RestMethod` 命令对其参数的语法要求很严格。

> **提示**
> 如果您尚未对 Microsoft Edge 进行初始设置，则在使用 `Invoke-RestMethod` 或 `Invoke-WebRequest` 命令测试本章示例时，可能会收到错误。可以通过运行浏览器并选择所需的初始配置来解决此问题。

```powershell
Invoke-RestMethod http://localhost:5000/api/products -Method POST -Body  (@{ Name="Swimming Goggles"; Price=12.75; CategoryId=1; SupplierId=1} | ConvertTo-Json) -ContentType "application/json"
```

**清单 19-4** 发送 POST 请求

该命令发送一个 HTTP POST 命令，该命令与清单 19-3 中定义的第三个路由匹配。请求体是一个 JSON 格式的对象，该对象被解析以创建一个 `Product`，然后将其存储在数据库中。请求中包含的 JSON 对象包含 `Name`、`Price`、`CategoryId` 和 `SupplierId` 属性的值。与 `ProductId` 属性关联的对象的唯一键在对象存储时由数据库分配。再次使用浏览器请求 `http://localhost:5000/api/products` URL，您将看到 JSON 响应中包含新对象，如图 19-3 所示。

![](img/338050_9_En_19_Fig3_HTML.jpg)

**图 19-3** 使用 Web 服务存储新数据

## 使用控制器创建 Web 服务

使用单个端点创建 Web 服务的缺点是每个端点都必须重复一组类似的步骤来生成响应：获取 Entity Framework Core 服务以便查询数据库，设置响应的 `Content-Type` 标头，将对象序列化为 JSON 等。因此，使用端点创建的 Web 服务难以理解且维护不便，并且 `Program.cs` 文件很快就会变得笨重。

一种更优雅、更健壮的方法是使用*控制器*，它允许在单个类中定义 Web 服务。控制器是 MVC 框架的一部分，该框架构建在 ASP.NET Core 平台之上，并负责处理数据，就像端点负责处理 URL 一样。

### MVC 模式在 ASP.NET Core 中的兴衰

MVC 框架是模型-视图-控制器模式的一种实现，该模式描述了构建应用程序的一种方式。本章中的示例使用了该模式三个支柱中的两个：数据模型（MVC 中的 *M*）和控制器（MVC 中的 *C*）。第 21 章提供了缺失的部分，并解释了如何使用 Razor 创建 HTML 响应的视图。

MVC 模式是 ASP.NET 发展过程中的重要一步，它使平台能够摆脱其之前的 Web Forms 模型。Web Forms 应用程序易于上手，但很快就变得难以管理，并且向开发人员隐藏了 HTTP 请求和响应的细节。相比之下，遵循 MVC 模式为使用 MVC 框架编写的应用程序提供了强大且可扩展的结构，并且对开发人员毫无隐藏。MVC 框架重振了 ASP.NET，并为后来的 ASP.NET Core 奠定了基础，后者放弃了对 Web Forms 的支持，并专注于仅使用 MVC 模式。

随着 ASP.NET Core 的发展，其他风格的 Web 应用程序也被接纳，MVC 框架只是创建应用程序的方式之一。这并没有削弱 MVC 模式的实用性，但它不再像过去那样在 ASP.NET Core 开发中扮演核心角色，并且曾经是 MVC 框架独有的功能现在可以通过其他方法（如 Razor Pages 和 Blazor）访问。

这种演变的一个后果是，理解 MVC 模式不再是进行有效 ASP.NET Core 开发的先决条件。如果您有兴趣了解 MVC 模式，那么 [`en.wikipedia.org/wiki/Model–view–controller`](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) 是一个不错的起点。但对于本书而言，理解 MVC 框架提供的功能如何构建在 ASP.NET Core 平台之上就是所需的全部上下文。

### 启用 MVC 框架

使用控制器创建 Web 服务的第一步是配置 MVC 框架，这需要一个服务和一个端点，如清单 19-5 所示。此清单还移除了上一节中定义的端点。

```csharp
using Microsoft.EntityFrameworkCore;
using WebApp.Models;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext(opts => {
    opts.UseSqlServer(builder.Configuration[
        "ConnectionStrings:ProductConnection"]);
    opts.EnableSensitiveDataLogging(true);
});

builder.Services.AddControllers();

var app = builder.Build();

app.MapControllers();
app.MapGet("/", () => "Hello World!");

var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService<ProductsDbContext>();
SeedData.SeedDatabase(context);

app.Run();
```

**清单 19-5** 在 `WebApp` 文件夹的 `Program.cs` 文件中启用 MVC 框架

`AddControllers` 方法定义了 MVC 框架所需的服务，而 `MapControllers` 方法定义了允许控制器处理请求的路由。你将在后续章节中看到其他用于配置 MVC 框架的方法，这些方法提供了对不同功能的访问，但清单 19-5 中使用的方法是配置用于 Web 服务的 MVC 框架的方法。

## 创建控制器

`控制器`是其方法（称为`动作`）可以处理 HTTP 请求的类。控制器在应用程序启动时自动被发现。基本的发现过程很简单：任何名称以 `Controller` 结尾的公共类都是一个控制器，而控制器定义的任何 `public` 方法都是一个动作。为了演示控制器可以有多简单，创建 `WebApp/Controllers` 文件夹，并向其中添加一个名为 `ProductsController.cs` 的文件，其代码如清单 19-6 所示。

> **提示**
> 控制器通常定义在 `Controllers` 文件夹中，但它们可以定义在项目中的任何位置，并且仍然会被发现。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;

namespace WebApp.Controllers {
    [Route("api/[controller]")]
    public class ProductsController : ControllerBase {
        [HttpGet]
        public IEnumerable<Product> GetProducts() {
            return new Product[] {
                new Product() { Name = "Product #1" },
                new Product() { Name = "Product #2" },
            };
        }

        [HttpGet("{id}")]
        public Product GetProduct() {
            return new Product() {
                ProductId = 1, Name = "Test Product"
            };
        }
    }
}
```

**清单 19-6** `Controllers` 文件夹中 `ProductsController.cs` 文件的内容

`ProductsController` 类满足 MVC 框架在控制器中寻找的条件。它定义了名为 `GetProducts` 和 `GetProduct` 的公共方法，这些方法将被视为动作。

## 理解基类

控制器派生自 `ControllerBase` 类，该类提供了对 MVC 框架和底层 ASP.NET Core 平台提供的功能的访问。表 19-4 描述了 `ControllerBase` 类提供的最有用的属性。

**表 19-4：有用的 `ControllerBase` 属性**

| 名称 | 描述 |
| --- | --- |
| `HttpContext` | 此属性返回当前请求的 `HttpContext` 对象。 |
| `ModelState` | 此属性返回数据验证过程的详细信息，如本章后面的“验证数据”部分所示，并在第 29 章中详细描述。 |
| `Request` | 此属性返回当前请求的 `HttpRequest` 对象。 |
| `Response` | 此属性返回当前响应的 `HttpResponse` 对象。 |
| `RouteData` | 此属性返回由路由中间件从请求 URL 中提取的数据，如第 13 章所述。 |
| `User` | 此属性返回一个描述与当前请求关联的用户的对象，如第 38 章所述。 |

> **注意**
> 尽管控制器通常派生自 `ControllerBase` 或 `Controller` 类（在第 21 章中描述），但这只是惯例，MVC 框架将接受任何名称以 `Controller` 结尾、派生自名称以 `Controller` 结尾的类、或已使用 `Controller` 属性修饰的类。对于满足这些条件但不应接收 HTTP 请求的类，请应用 `NonController` 属性。

每次使用控制器的某个动作来处理请求时，都会创建该控制器类的一个新实例，这意味着表 19-4 中的属性仅描述当前请求。

## 理解控制器属性

动作方法支持的 HTTP 方法和 URL 由应用于控制器的属性组合决定。控制器的 URL 由应用于类的 `Route` 属性指定，如下所示：

```csharp
[Route("api/[controller]")]
public class ProductsController: ControllerBase {
    // ...
}
```

属性参数中的 `[controller]` 部分用于从控制器类的名称派生 URL。类名中的 `Controller` 部分被去掉，这意味着清单 19-6 中的属性将控制器的 URL 设置为 `/api/products`。

每个动作都用一个指定其支持的 HTTP 方法的属性来修饰，如下所示：

```csharp
[HttpGet]
public Product[] GetProducts() {
    // ...
}
```

在用于 Web 服务的控制器中，动作方法的名称并不重要。在第 21 章中描述了控制器的其他用途，其中名称确实很重要，但对于 Web 服务，重要的是 HTTP 方法属性和路由模式。

`HttpGet` 属性告诉 MVC 框架，`GetProducts` 动作方法将处理 HTTP GET 请求。表 19-5 描述了可以应用于动作以指定 HTTP 方法的完整属性集。

**表 19-5：HTTP 方法属性**

| 名称 | 描述 |
| --- | --- |
| `HttpGet` | 此属性指定该动作只能由使用 GET 谓词的 HTTP 请求调用。 |
| `HttpPost` | 此属性指定该动作只能由使用 POST 谓词的 HTTP 请求调用。 |
| `HttpDelete` | 此属性指定该动作只能由使用 DELETE 谓词的 HTTP 请求调用。 |
| `HttpPut` | 此属性指定该动作只能由使用 PUT 谓词的 HTTP 请求调用。 |
| `HttpPatch` | 此属性指定该动作只能由使用 PATCH 谓词的 HTTP 请求调用。 |
| `HttpHead` | 此属性指定该动作只能由使用 HEAD 谓词的 HTTP 请求调用。 |
| `AcceptVerbs` | 此属性用于指定多个 HTTP 动词。 |

应用于动作以指定 HTTP 方法的属性也可以用于构建控制器的基本 URL。

```csharp
[HttpGet("{id}")]
public Product GetProduct() {
    // ...
}
```

此属性告诉 MVC 框架，`GetProduct` 动作方法处理针对 URL 模式 `api/products/{id}` 的 GET 请求。在发现过程中，应用于控制器的属性用于构建控制器可以处理的 URL 模式集，总结在表 19-6 中。

**表 19-6：URL 模式**

| HTTP 方法 | URL 模式 | 动作方法名称 |
| --- | --- | --- |
| `GET` | `api/products` | `GetProducts` |
| `GET` | `api/products/{id}` | `GetProduct` |

> **提示**
> 编写控制器时，务必确保控制器支持的每个 HTTP 方法和 URL 模式组合仅映射到一个动作方法。当一个请求可以由多个动作处理时，将抛出异常，因为 MVC 框架无法决定使用哪一个。

你可以看到属性的组合如何等同于我早些时候在本章中使用端点创建 Web 服务时为相同 URL 模式使用的 `MapGet` 方法。

### GET 和 POST：选择正确的方法

经验法则是：`GET` 请求应仅用于只读的信息检索，而 `POST` 请求则应用于任何会改变应用程序状态的操作。从标准合规性的角度来看，`GET` 请求用于*安全*交互（除信息检索外无副作用），而 `POST` 请求用于*不安全*交互（做出决策或更改某些内容）。这些约定由万维网联盟（W3C）在 [`www.w3.org/Protocols/rfc2616/rfc2616-sec9.html`](http://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html) 中制定。`GET` 请求是*可寻址的*：所有信息都包含在 URL 中，因此可以对这些地址进行书签标记和链接。不要将 `GET` 请求用于改变状态的操作。许多 Web 开发者在 2005 年 Google Web Accelerator 公开发布时，通过惨痛教训才明白了这一点。该应用程序会预取每个页面链接的所有内容，这在 HTTP 中是合法的，因为 `GET` 请求应该是安全的。不幸的是，许多 Web 开发者忽略了 HTTP 约定，在应用程序中放置了指向“删除项目”或“添加到购物车”的简单链接。混乱随之而来。

## 理解操作方法结果

控制器提供的主要好处之一是，MVC 框架负责设置响应头并将发送给客户端的数据对象序列化。你可以在操作方法定义的结果中看到这一点，如下所示：

```csharp
[HttpGet("{id}")]
public Product GetProduct() {
    // ...
}
```

当我使用端点时，必须直接与 JSON 序列化器协作，以创建一个可以写入响应的字符串，并设置 `Content-Type` 头来告知客户端响应包含 JSON 数据。而操作方法返回一个 `Product` 对象，该对象会被自动处理。

要查看操作方法结果的处理方式，请重启 ASP.NET Core 并请求 `http://localhost:5000/api/products`，这将产生图 19-4 左侧所示的响应，该响应由 `GetProducts` 操作方法生成。接下来，请求 `http://localhost:5000/api/products/1`，该请求将由 `GetProduct` 方法处理，并产生图 19-4 右侧所示的结果。

![img/338050_9_En_19_Fig4_HTML.jpg](img/338050_9_En_19_Fig4_HTML.jpg)

图 19-4 使用控制器

## 在控制器中使用依赖注入

每次使用控制器的某个操作来处理请求时，都会创建该控制器类的一个新实例。应用程序的服务用于解析控制器通过其构造函数声明的任何依赖项，以及操作方法定义的任何依赖项。这使得所有操作所需的服务可以通过构造函数处理，同时仍允许单个操作声明自己的依赖项，如清单 19-7 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;

namespace WebApp.Controllers {
    [Route("api/[controller]")]
    public class ProductsController : ControllerBase {
        private DataContext context;

        public ProductsController(DataContext ctx) {
            context = ctx;
        }

        [HttpGet]
        public IEnumerable<Product> GetProducts() {
            return context.Products;
        }

        [HttpGet("{id}")]
        // ...
    }
}
```

# 在控制器中使用服务

```csharp
public Product? GetProduct([FromServices] ILogger logger) {
    logger.LogDebug("GetProduct Action Invoked");
    return context.Products.FirstOrDefault();
}
```

清单 19-7 在 Controllers 文件夹的 `ProductsController.cs` 文件中使用服务

构造函数声明了对 `DataContext` 服务的依赖，该服务提供了对应用程序数据的访问。这些服务使用请求范围进行解析，这意味着控制器可以请求所有服务，而无需了解它们的生命周期。

### Entity Framework Core 上下文服务生命周期

每个控制器都会创建一个新的 Entity Framework Core 上下文对象。一些开发者会尝试重用上下文对象，认为这样可以提高性能，但这会导致问题，因为一个查询的数据可能会影响后续查询。在幕后，Entity Framework Core 高效地管理着与数据库的连接，你不应尝试在为其创建的控制器之外存储或重用上下文对象。

`GetProducts` 操作方法使用 `DataContext` 来请求数据库中的所有 `Product` 对象。`GetProduct` 方法也使用了 `DataContext` 服务，但它声明了对 `ILogger<T>` 的依赖，这是第 15 章中描述的日志记录服务。由操作方法声明的依赖项必须使用 `FromServices` 属性进行修饰，如下所示：

```csharp
public Product GetProduct([FromServices] ILogger logger) {
    // ...
}
```

默认情况下，MVC 框架会尝试从请求 URL 中为操作方法参数查找值，而 `FromServices` 属性会覆盖此行为。要查看控制器中服务的使用情况，请重启 ASP.NET Core 并请求 `http://localhost:5000/api/products/1`，这将产生图 19-5 所示的响应。你还会在应用程序的输出中看到以下日志消息：

![图 19-5 在控制器中使用服务](img/338050_9_En_19_Fig5_HTML.jpg)

```
dbug: WebApp.Controllers.ProductsController[0]
      GetProduct Action Invoked
```

### 警告

控制器生命周期的一个后果是，你不能依赖由按特定顺序调用的方法所产生的副作用。例如，我不能将 `GetProduct` 方法接收到的 `ILogger<T>` 对象分配给一个属性，以便后续请求中的 `GetProducts` 操作读取。每个控制器对象用于处理一个请求，并且 MVC 框架只会为每个对象调用一个操作方法。

## 使用模型绑定访问路由数据

在上一节中，我提到 MVC 框架使用请求 URL 来查找操作方法参数的值，这个过程称为*模型绑定*。模型绑定将在第 28 章中详细描述，但清单 19-8 展示了一个简单的示例。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;

namespace WebApp.Controllers {
    [Route("api/[controller]")]
    public class ProductsController : ControllerBase {
        private DataContext context;

        public ProductsController(DataContext ctx) {
            context = ctx;
        }

        [HttpGet]
        public IEnumerable<Product> GetProducts() {
            return context.Products;
        }

        [HttpGet("{id}")]
        public Product? GetProduct(long id,
            [FromServices] ILogger logger) {
            logger.LogDebug("GetProduct Action Invoked");
            return context.Products.Find(id);
        }
    }
}
```

清单 19-8 在 Controllers 文件夹的 `ProductsController.cs` 文件中使用模型绑定

该清单为 `GetProduct` 方法添加了一个名为 `id` 的 `long` 类型参数。当调用操作方法时，MVC 框架会从路由数据中注入同名的值，自动将其转换为 `long` 类型，然后操作使用该值通过 LINQ `Find` 方法查询数据库。结果是该操作方法响应了 URL，你可以通过重启 ASP.NET Core 并请求 `http://localhost:5000/api/products/5` 来查看，这将产生图 19-6 所示的响应。

![图 19-6 在操作中使用模型绑定](img/338050_9_En_19_Fig6_HTML.jpg)

### 来自请求体的模型绑定

模型绑定功能同样可以应用于请求体中的数据，这使得客户端能够发送易于被操作方法接收的数据。清单 19-9 新增了一个操作方法，用于响应 POST 请求，并允许客户端在请求体中提供 `Product` 对象的 JSON 表示。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;

namespace WebApp.Controllers {
    [Route("api/[controller]")]
    public class ProductsController : ControllerBase {
        private DataContext context;

        public ProductsController(DataContext ctx) {
            context = ctx;
        }

        [HttpGet]
        public IEnumerable<Product> GetProducts() {
            return context.Products;
        }

        [HttpGet("{id}")]
        public Product? GetProduct(long id,
            [FromServices] ILogger logger) {
            logger.LogDebug("GetProduct Action Invoked");
            return context.Products.Find(id);
        }

        [HttpPost]
        public void SaveProduct([FromBody] Product product) {
            context.Products.Add(product);
            context.SaveChanges();
        }
    }
}
```

清单 19-9 在 Controllers 文件夹的 `ProductsController.cs` 文件中添加操作方法

这个新的操作方法依赖于两个特性。`HttpPost` 特性应用于操作方法，告知 MVC 框架该方法可以处理 POST 请求。`FromBody` 特性应用于操作方法的参数，指定该参数的值应通过解析请求体来获取。当调用操作方法时，MVC 框架会创建一个新的 `Product` 对象，并用请求体中的值填充其属性。模型绑定过程可能较为复杂，通常与数据验证结合使用，如第 29 章所述。但为了简单演示，请重启 ASP.NET Core，打开一个新的 PowerShell 命令提示符，并运行清单 19-10 所示的命令。

```powershell
Invoke-RestMethod http://localhost:5000/api/products -Method POST -Body (@{ Name="Soccer Boots"; Price=89.99; CategoryId=2; SupplierId=2} | ConvertTo-Json) -ContentType "application/json"
```

清单 19-10 向示例应用程序发送 POST 请求

命令执行后，使用 Web 浏览器请求 `http://localhost:5000/api/products`，你将看到已存储到数据库中的新对象，如图 19-7 所示。

![图 19-7 使用控制器存储新数据](img/338050_9_En_19_Fig7_HTML.jpg)

## 添加更多操作方法

现在基本功能已就绪，我可以添加允许客户端使用 HTTP PUT 和 DELETE 方法替换和删除 `Product` 对象的操作方法，如清单 19-11 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;

namespace WebApp.Controllers {
    [Route("api/[controller]")]
```

public class ProductsController : ControllerBase {

private DataContext context;

public ProductsController(DataContext ctx) {

context = ctx;

}

[HttpGet]

public IEnumerable GetProducts() {

return context.Products;

}

[HttpGet("{id}")]

public Product? GetProduct(long id,

[FromServices] ILogger logger) {

logger.LogDebug("GetProduct Action Invoked");

return context.Products.Find(id);

}

[HttpPost]

public void SaveProduct([FromBody] Product product) {

context.Products.Add(product);

context.SaveChanges();

}

[HttpPut]

public void UpdateProduct([FromBody] Product product) {

context.Products.Update(product);

context.SaveChanges();

}

[HttpDelete("{id}")]

public void DeleteProduct(long id) {

context.Products.Remove(new Product() { ProductId = id });

context.SaveChanges();

}

}

}

清单 19-11 在 Controllers 文件夹的 `ProductsController.cs` 文件中添加操作方法

`UpdateProduct` 操作方法类似于 `SaveProduct` 操作方法，使用模型绑定从请求体中接收 `Product` 对象。`DeleteProduct` 操作方法从 URL 接收主键值，并用它创建一个仅包含 `ProductId` 属性值的 `Product` 对象，这是必要的，因为 Entity Framework Core 仅处理对象，而 Web 服务客户端通常期望仅通过键值就能删除对象。

重启 ASP.NET Core，然后使用另一个 PowerShell 命令提示符运行清单 19-12 所示的命令，该命令用于测试 `UpdateProduct` 操作方法。

```
Invoke-RestMethod http://localhost:5000/api/products -Method PUT -Body  (@{ ProductId=1; Name="Green Kayak"; Price=275; CategoryId=1; SupplierId=1} | ConvertTo-Json) -ContentType "application/json"
```

清单 19-12 更新对象

该命令发送一个 HTTP PUT 请求，其请求体包含一个替换对象。操作方法通过模型绑定功能接收该对象，并更新数据库。接下来，运行清单 19-13 所示的命令来测试 `DeleteProduct` 操作方法。

```
Invoke-RestMethod http://localhost:5000/api/products/2 -Method DELETE
```

清单 19-13 删除对象

此命令发送一个 HTTP DELETE 请求，将删除 `ProductId` 属性值为 2 的对象。要查看更改的效果，请使用浏览器请求 `http://localhost:5000/api/products`，这将发送一个由 `GetProducts` 操作方法处理的 GET 请求，并产生如图 19-8 所示的响应。

![](img/338050_9_En_19_Fig8_HTML.jpg)

图 19-8 更新和删除对象

## 改进 Web 服务

清单 19-13 中的控制器重新创建了由独立端点提供的功能，但仍有一些可以改进的地方，如下所述。

### 支持跨域请求

如果你要支持第三方 JavaScript 客户端，可能需要启用跨域请求（CORS）支持。浏览器通过仅允许 JavaScript 代码在同一源内发起 HTTP 请求来保护用户，这意味着只能向与加载 JavaScript 代码的 URL 具有相同方案、主机和端口的 URL 发起请求。CORS 通过执行初始 HTTP 请求来检查服务器是否允许来自特定 URL 的请求，从而放宽此限制，有助于防止恶意代码在未经用户同意的情况下使用你的服务。

ASP.NET Core 提供了一个内置服务来处理 CORS，通过在 `Program.cs` 文件中添加以下语句来启用：

```
...
builder.Services.AddCors();
...
```

使用 `Microsoft.AspNetCore.Cors.Infrastructure` 命名空间中定义的 `CorsOptions` 类，通过选项模式来配置 CORS。详情请参见 [`docs.microsoft.com/en-gb/aspnet/core/security/cors?view=aspnetcore-3.1`](https://docs.microsoft.com/en-gb/aspnet/core/security/cors%253Fview%253Daspnetcore-3.1)。

# 使用异步操作

ASP.NET Core 平台通过从线程池中分配线程来处理每个请求。能够并发处理的请求数量受限于线程池的大小，并且当一个线程在等待某个操作产生结果时，它无法用于处理其他任何请求。

依赖于外部资源的操作可能会导致请求线程长时间等待。例如，数据库服务器可能有其自身的并发限制，并会将查询排队，直到它们能够被执行。在数据库为操作产生结果之前，ASP.NET Core 的请求线程无法用于处理其他请求，之后该操作才会生成可以发送给 HTTP 客户端的响应。

这个问题可以通过定义异步操作来解决，它允许 ASP.NET Core 线程在原本会被阻塞时处理其他请求，从而增加应用程序能够同时处理的 HTTP 请求数量。清单 19-14 修改了控制器以使用异步操作。

> **注意**
>
> 异步操作并不会更快地产生响应，其好处仅在于增加能够并发处理的请求数量。

```
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;

namespace WebApp.Controllers {

[Route("api/[controller]")]
public class ProductsController : ControllerBase {

private DataContext context;

public ProductsController(DataContext ctx) {
context = ctx;
}

[HttpGet]
public IAsyncEnumerable GetProducts() {
return context.Products.AsAsyncEnumerable();
}

[HttpGet("{id}")]
public async Task GetProduct(long id) {
return await context.Products.FindAsync(id);
}

[HttpPost]
public async Task SaveProduct([FromBody] Product product) {
await context.Products.AddAsync(product);
await context.SaveChangesAsync();
}

[HttpPut]
public async Task UpdateProduct([FromBody] Product product) {
context.Update(product);
await context.SaveChangesAsync();
}

[HttpDelete("{id}")]
public async Task DeleteProduct(long id) {
context.Products.Remove(new Product() { ProductId = id });
await context.SaveChangesAsync();
}

}
}
```

**清单 19-14**
`Controllers` 文件夹中 `ProductsController.cs` 文件内的异步操作

Entity Framework Core 提供了某些方法的异步版本，例如 `FindAsync`、`AddAsync` 和 `SaveChangesAsync`，并且我已经将它们与 `await` 关键字一起使用。并非所有操作都能异步执行，这就是为什么在 `UpdateProduct` 和 `DeleteProduct` 操作中，`Update` 和 `Remove` 方法保持不变的原因。

对于某些操作——包括对数据库的 LINQ 查询——可以使用 `IAsyncEnumerable<T>` 接口，它表示一个应被异步枚举的对象序列，并防止 ASP.NET Core 请求线程等待数据库生成每个对象，如第 5 章所述。

控制器产生的响应没有变化，但 ASP.NET Core 分配来处理每个请求的线程不一定被操作方法阻塞。

## 防止过度绑定

某些操作方法使用模型绑定功能从请求体中获取数据，以便用于执行数据库操作。`SaveProduct` 操作存在一个问题，可以通过使用 PowerShell 提示符运行清单 19-15 中所示的命令来发现。

```
Invoke-RestMethod http://localhost:5000/api/products -Method POST -Body  (@{ ProductId=100; Name="Swim Buoy"; Price=19.99; CategoryId=1; SupplierId=1} | ConvertTo-Json) -ContentType "application/json"
```

**清单 19-15**
保存一个产品

与用于测试 POST 方法的命令不同，此命令包含了 `ProductId` 属性的值。当 Entity Framework Core 将数据发送到数据库时，会抛出以下异常：

```
...
Microsoft.Data.SqlClient.SqlException (0x80131904): Cannot insert explicit value for identity column in table 'Products' when IDENTITY_INSERT is set to OFF.
...
```

默认情况下，Entity Framework Core 将数据库配置为在存储新对象时分配主键值。这意味着应用程序无需担心跟踪哪些键值已被分配，并允许多个应用程序共享同一个数据库，而无需协调键的分配。`Product` 数据模型类需要一个 `ProductId` 属性，但模型绑定过程不理解该属性的重要性，并将客户端提供的任何值添加到它创建的对象中，这导致了 `SaveProduct` 操作方法中的异常。

这被称为*过度绑定*，当客户端提供了开发者未预料到的值时，可能会引起严重问题。最轻的情况是应用程序行为异常，但此技术已被用于破坏应用程序安全性，并授予用户超出其应有权限的访问权限。

防止过度绑定最安全的方法是创建单独的数据模型类，这些类仅用于通过模型绑定过程接收数据。在 `WebApp/Models` 文件夹中添加一个名为 `ProductBindingTarget.cs` 的类文件，并使用它来定义清单 19-16 中所示的类。

```
namespace WebApp.Models {

public class ProductBindingTarget {

public string Name { get; set; } = "";

public decimal Price { get; set; }

public long CategoryId { get; set; }

public long SupplierId { get; set; }

public Product ToProduct() => new Product() {

Name = this.Name, Price = this.Price,

CategoryId = this.CategoryId, SupplierId = this.SupplierId

};

}

}
```

**清单 19-16**
`WebApp/Models` 文件夹中 `ProductBindingTarget.cs` 文件的内容

`ProductBindingTarget` 类仅定义了应用程序在存储新对象时希望从客户端接收的属性。`ToProduct` 方法创建一个可以与应用程序其余部分一起使用的 `Product`，确保客户端只能为 `Name`、`Price`、`CategoryId` 和 `SupplierId` 属性提供值。清单 19-17 在 `SaveProduct` 操作中使用绑定目标类来防止过度绑定。

```
...
[HttpPost]
public async Task SaveProduct([FromBody] ProductBindingTarget target) {
await context.Products.AddAsync(target.ToProduct());
await context.SaveChangesAsync();
}
...
```

**清单 19-17**
在 `Controllers` 文件夹的 `ProductsController.cs` 文件中使用绑定目标

重启 ASP.NET Core 并重复清单 19-15 中的命令，您将看到图 19-9 中所示的响应。客户端包含了 `ProductId` 值，但它被模型绑定过程忽略，该过程会丢弃只读属性的值。（当您运行此示例时，根据您在运行命令之前对数据库所做的更改，您可能会看到 `ProductId` 属性的不同值。）

![图 19-9](img/338050_9_En_19_Fig9_HTML.jpg)

**图 19-9**
丢弃不需要的数据值

## 使用操作结果

ASP.NET Core 会自动设置响应的状态码，但您并不总能得到期望的结果，部分原因在于 RESTful Web 服务没有固定的规则，并且微软所做的假设可能与您的期望不符。要查看一个示例，请使用 PowerShell 命令提示符运行清单 19-18 中所示的命令，该命令向 Web 服务发送一个 GET 请求。

```
Invoke-WebRequest http://localhost:5000/api/products/1000 | Select-Object StatusCode
```

**清单 19-18**
发送一个 GET 请求

`Invoke-WebRequest` 命令与之前示例中使用的 `Invoke-RestMethod` 命令类似，但能更轻松地从响应中获取状态码。清单 19-18 中请求的 URL 将由 `GetProduct` 操作方法处理，该方法将查询数据库中 `ProductId` 值为 `1000` 的对象，命令将产生以下输出：

```
StatusCode
```

### 数据库中没有匹配的对象，这意味着`GetProduct`操作方法返回`null`。当 MVC 框架从操作方法接收到`null`时，它会返回 204 状态码，表示请求成功但未产生数据。并非所有 Web 服务都如此行为，常见的替代方案是返回 404 响应，表示未找到。

类似地，`SaveProducts`操作在存储对象时会返回 200 响应，但由于主键在数据存储后才生成，客户端不知道分配了什么键值。

### 注意

关于此类 Web 服务实现细节，没有绝对的对错之分，您应选择最适合项目和偏好的方法。本节仅举例说明如何更改默认行为，并非指导遵循任何特定的 Web 服务风格。

操作方法可以通过返回实现`IActionResult`接口的对象（称为操作结果）来指示 MVC 框架发送特定响应。这使得操作方法能够指定所需的响应类型，而无需直接使用`HttpResponse`对象生成响应。

`ControllerBase`类提供了一组用于创建操作结果对象的方法，这些对象可以从操作方法中返回。表 19-7 描述了最有用的操作结果方法。

### 表 19-7 有用的 ControllerBase 操作结果方法

| 名称 | 描述 |
| --- | --- |
| `Ok` | 此方法返回的`IActionResult`生成 200 OK 状态码，并在响应体中发送可选的数据对象。 |
| `NoContent` | 此方法返回的`IActionResult`生成 204 NO CONTENT 状态码。 |
| `BadRequest` | 此方法返回的`IActionResult`生成 400 BAD REQUEST 状态码。该方法接受一个可选的模型状态对象，用于向客户端描述问题，如“验证数据”部分所示。 |
| `File` | 此方法返回的`IActionResult`生成 200 OK 响应，将`Content-Type`标头设置为指定类型，并将指定文件发送给客户端。 |
| `NotFound` | 此方法返回的`IActionResult`生成 404 NOT FOUND 状态码。 |
| `Redirect` / `RedirectPermanent` | 这些方法返回的`IActionResult`将客户端重定向到指定的 URL。 |
| `RedirectToRoute` / `RedirectToRoutePermanent` | 这些方法返回的`IActionResult`使用路由系统（采用约定路由）将客户端重定向到指定的 URL，如“使用路由值重定向”侧边栏所述。 |
| `LocalRedirect` / `LocalRedirectPermanent` | 这些方法返回的`IActionResult`将客户端重定向到应用程序本地的指定 URL。 |
| `RedirectToAction` / `RedirectToActionPermanent` | 这些方法返回的`IActionResult`将客户端重定向到一个操作方法。重定向的 URL 使用 URL 路由系统生成。 |
| `RedirectToPage` / `RedirectToPagePermanent` | 这些方法返回的`IActionResult`将客户端重定向到 Razor 页面，如第 23 章所述。 |
| `StatusCode` | 此方法返回的`IActionResult`生成具有特定状态码的响应。 |

当操作方法返回一个对象时，相当于将该对象传递给`Ok`方法并返回结果。当操作方法返回`null`时，相当于返回`NoContent`方法的结果。清单 19-19 修改了`GetProduct`和`SaveProduct`操作的行为，使其使用表 19-7 中的方法来覆盖 Web 服务控制器的默认行为。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;

namespace WebApp.Controllers {
    [Route("api/[controller]")]
    public class ProductsController : ControllerBase {
        private DataContext context;
        public ProductsController(DataContext ctx) {
            context = ctx;
        }

        [HttpGet]
        public IAsyncEnumerable<Product> GetProducts() {
            return context.Products.AsAsyncEnumerable();
        }

        [HttpGet("{id}")]
        public async Task<IActionResult> GetProduct(long id) {
            Product? p = await context.Products.FindAsync(id);
            if (p == null) {
                return NotFound();
            }
            return Ok(p);
        }

        [HttpPost]
        public async Task<IActionResult> SaveProduct([FromBody] ProductBindingTarget target) {
            Product p = target.ToProduct();
            await context.Products.AddAsync(p);
            await context.SaveChangesAsync();
            return Ok(p);
        }

        [HttpPut]
        public async Task UpdateProduct([FromBody] Product product) {
            context.Update(product);
            await context.SaveChangesAsync();
        }

        [HttpDelete("{id}")]
        public async Task DeleteProduct(long id) {
            context.Products.Remove(new Product() { ProductId = id });
            await context.SaveChangesAsync();
        }
    }
}
```

清单 19-19 在 Controllers 文件夹的 ProductsController.cs 文件中使用操作结果

重启 ASP.NET Core 并重复清单 19-18 中的命令，您将看到一个异常，这是`Invoke-WebRequest`命令对错误状态码（例如`GetProduct`操作方法返回的 404 Not Found）的响应方式。

要查看对`SaveProduct`操作方法所做更改的效果，请使用 PowerShell 命令提示符运行清单 19-20 中所示的命令，该命令向 Web 服务发送 POST 请求。

```powershell
Invoke-RestMethod http://localhost:5000/api/products -Method POST -Body  (@{Name="Boot Laces"; Price=19.99; CategoryId=2; SupplierId=2} | ConvertTo-Json) -ContentType "application/json"
```

清单 19-20 发送 POST 请求

该命令将产生以下输出，显示从 Web 服务接收的 JSON 数据中解析出的值：

```
productId  : 13
name       : Boot Laces
price      : 19.99
categoryId : 2
category   :
supplierId : 2
supplier   :
```

## 执行重定向

表 19-7 中的许多操作结果方法与重定向相关，即将客户端重定向到另一个 URL。执行重定向最基本的方法是调用`Redirect`方法，如清单 19-21 所示。

### 提示

如果控制器尝试重定向到任何非本地的 URL，`LocalRedirect`和`LocalRedirectPermanent`方法将抛出异常。当您重定向到用户提供的 URL 时，这非常有用，因为可能存在*开放重定向攻击*，试图将其他用户重定向到不受信任的站点。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;

namespace WebApp.Controllers {
    [Route("api/[controller]")]
    public class ProductsController : ControllerBase {
        private DataContext context;
        public ProductsController(DataContext ctx) {
            context = ctx;
        }

        // ...other action methods omitted for brevity...

        [HttpGet("redirect")]
        public IActionResult Redirect() {
```

return `Redirect("/api/products/1")`;

}

}

}

清单 19-21 在 Controllers 文件夹的 `ProductsController.cs` 文件中进行重定向

```csharp
return Redirect("/api/products/1");
```

重定向 URL 以 `string` 参数的形式传递给 `Redirect` 方法，该方法会生成一个临时重定向。重启 ASP.NET Core，并使用 PowerShell 命令提示符运行清单 19-22 中所示的命令，该命令会发送一个 GET 请求，该请求将由新的操作方法处理。

```powershell
Invoke-RestMethod http://localhost:5000/api/products/redirect
```

清单 19-22 测试重定向

`Invoke-RestMethod` 命令将接收来自 Web 服务的重定向响应，并向其收到的 URL 发送一个新请求，生成以下响应：

```
productId  : 1
name       : GreenKayak
price      : 275.00
categoryId : 1
category   :
supplierId : 1
supplier   :
```

## 重定向到操作方法

你可以使用 `RedirectToAction` 方法（用于临时重定向）或 `RedirectToActionPermanent` 方法（用于永久重定向）重定向到另一个操作方法。清单 19-23 修改了 `Redirect` 操作方法，以便客户端将被重定向到由该控制器定义的另一个操作方法。

```csharp
...

[HttpGet("redirect")]
public IActionResult Redirect() {
    return RedirectToAction(nameof(GetProduct), new { Id = 1 });
}

...
```

清单 19-23 在 Controllers 文件夹的 `ProductsController.cs` 文件中重定向到某个操作

操作方法被指定为一个字符串，尽管可以使用 `nameof` 表达式来选择操作方法，从而避免拼写错误的风险。创建路由所需的任何其他值都通过匿名对象提供。重启 ASP.NET Core，并使用 PowerShell 命令提示符重复清单 19-22 中的命令。路由系统将用于创建一个指向指定操作方法的 URL，生成以下响应：

```
productId  : 1
name       : GreenKayak
price      : 275.00
categoryId : 1
category   :
supplierId : 1
supplier   :
```

如果你只指定了操作方法名称，则重定向将针对当前控制器。`RedirectToAction` 方法有一个重载版本，可以接受操作名称和控制器名称。

### 使用路由值重定向

`RedirectToRoute` 和 `RedirectToRoutePermanent` 方法通过向路由系统提供段变量的值，并允许其选择要使用的路由，从而将客户端重定向到由此生成的 URL。这对于具有复杂路由配置的应用程序可能很有用，但应谨慎使用，因为很容易创建指向错误 URL 的重定向。以下是使用 `RedirectToRoute` 方法进行重定向的示例：

```csharp
...

[HttpGet("redirect")]
public IActionResult Redirect() {
    return RedirectToRoute(new {
        controller = "Products", action = "GetProduct", Id = 1
    });
}

...
```

此重定向中的值集依赖于约定路由来选择控制器和操作方法。约定路由通常与生成 HTML 响应的控制器一起使用，如第 21 章所述。

## 验证数据

当你接受来自客户端的数据时，必须假设其中大量数据将是无效的，并准备好过滤掉应用程序无法使用的值。MVC 框架控制器提供的数据验证功能将在第 29 章中详细描述，但本章我将只关注一个问题：确保客户端为在数据库中存储数据所需的属性提供值。模型绑定的第一步是将特性应用于数据模型类的属性，如清单 19-24 所示。

```csharp
using System.ComponentModel.DataAnnotations;

namespace WebApp.Models {
    public class ProductBindingTarget {
        [Required]
        public string Name { get; set; } = "";
        [Range(1, 1000)]
        public decimal Price { get; set; }
        [Range(1, long.MaxValue)]
        public long CategoryId { get; set; }
        [Range(1, long.MaxValue)]
        public long SupplierId { get; set; }
        public Product ToProduct() => new Product() {
            Name = this.Name, Price = this.Price,
            CategoryId = this.CategoryId, SupplierId = this.SupplierId
        };
    }
}
```

清单 19-24 在 Models 文件夹的 `ProductBindingTarget.cs` 文件中应用特性

`Required` 特性表示客户端必须为其提供值的属性，并且可以应用于当请求中没有值时会被赋值为 `null` 的属性。`Range` 特性要求值在上下限之间，用于当请求中没有值时默认值为零的基元类型。

清单 19-25 更新了 `SaveProduct` 操作，以便在存储由模型绑定过程创建的对象之前执行验证，确保只有包含所有四个属性值的对象才被装饰了验证特性。

```csharp
...

[HttpPost]
public async Task<IActionResult> SaveProduct([FromBody] ProductBindingTarget target) {
    if (ModelState.IsValid) {
        Product p = target.ToProduct();
        await context.Products.AddAsync(p);
        await context.SaveChangesAsync();
        return Ok(p);
    }
    return BadRequest(ModelState);
}

...
```

清单 19-25 在 Controllers 文件夹的 `ProductsController.cs` 文件中应用验证

`ModelState` 属性继承自 `ControllerBase` 类，如果模型绑定过程产生的数据满足验证条件，则 `IsValid` 属性返回 `true`。如果从客户端接收的数据有效，则返回 `Ok` 方法的操作结果。如果客户端发送的数据未通过验证检查，则 `IsValid` 属性将为 `false`，并改用 `BadRequest` 方法的操作结果。`BadRequest` 方法接受 `ModelState` 属性返回的对象，该对象用于向客户端描述验证错误。（没有描述验证错误的标准方法，因此客户端可能仅依赖 400 状态码来确定存在问题。）

要测试验证，请重启 ASP.NET Core，并使用新的 PowerShell 命令提示符运行清单 19-26 中所示的命令。

```powershell
Invoke-WebRequest http://localhost:5000/api/products -Method POST -Body  (@{Name="Boot Laces"} | ConvertTo-Json) -ContentType "application/json"
```

清单 19-26 测试验证

该命令将抛出一个异常，显示 Web 服务已返回 400 Bad Request 响应。验证错误的详细信息未显示，因为 `Invoke-WebRequest` 命令和 `Invoke-RestMethod` 命令都不提供对错误响应正文的访问。虽然你看不到，但正文包含一个 JSON 对象，该对象为每个未通过验证的数据属性都包含一个属性，如下所示：

```json
{
    "Price":["字段 Price 必须在 1 到 1000 之间。"],
    "CategoryId":["字段 CategoryId 必须在 1 到 9.223372036854776E+18 之间。"],
    "SupplierId":["字段 SupplierId 必须在 1 到 9.223372036854776E+18 之间。"]
}
```

你可以在第 29 章中看到处理验证消息的示例，该章详细描述了验证功能。

## 应用 API 控制器特性

`ApiController`属性可以应用于 Web 服务控制器类，以改变模型绑定和验证功能的行为。在已使用`ApiController`属性装饰的控制器中，无需使用`FromBody`属性从请求体中选择数据，也无需显式检查`ModelState.IsValid`属性。从请求体获取数据和验证数据在 Web 服务中非常常见，因此使用该属性时会自动应用这些功能，从而将控制器操作中的代码焦点恢复到处理应用程序功能上，如清单 19-27 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;

namespace WebApp.Controllers {

    [ApiController]
    [Route("api/[controller]")]
    public class ProductsController : ControllerBase {
        private DataContext context;

        public ProductsController(DataContext ctx) {
            context = ctx;
        }

        [HttpGet]
        public IAsyncEnumerable<Product> GetProducts() {
            return context.Products.AsAsyncEnumerable();
        }

        [HttpGet("{id}")]
        public async Task<IActionResult> GetProduct(long id) {
            Product? p = await context.Products.FindAsync(id);
            if (p == null) {
                return NotFound();
            }
            return Ok(p);
        }

        [HttpPost]
        public async Task<IActionResult> SaveProduct(ProductBindingTarget target) {
            Product p = target.ToProduct();
            await context.Products.AddAsync(p);
            await context.SaveChangesAsync();
            return Ok(p);
        }

        [HttpPut]
        public async Task UpdateProduct(Product product) {
            context.Update(product);
            await context.SaveChangesAsync();
        }

        [HttpDelete("{id}")]
        public async Task DeleteProduct(long id) {
            context.Products.Remove(new Product() { ProductId = id });
            await context.SaveChangesAsync();
        }

        [HttpGet("redirect")]
        public IActionResult Redirect() {
            return RedirectToAction(nameof(GetProduct), new { Id = 1 });
        }
    }
}
```

清单 19-27 在 Controllers 文件夹的 `ProductsController.cs` 文件中使用 `ApiController`

使用`ApiController`属性是可选的，但它有助于生成简洁的 Web 服务控制器。

## 省略空属性

本章要做的最后一项更改是从 Web 服务返回的数据中移除`null`值。数据模型类包含导航属性，Entity Framework Core 使用这些属性在复杂查询中关联相关数据，如第 20 章所述。对于本章执行的简单查询，这些导航属性不会被赋值，这意味着客户端会收到永远无法获取值的属性。要查看此问题，请使用 PowerShell 命令提示符运行清单 19-28 中所示的命令。

```powershell
Invoke-WebRequest http://localhost:5000/api/products/1 | Select-Object Content
```

清单 19-28 发送 GET 请求

该命令发送一个 GET 请求并显示来自 Web 服务的响应正文，产生以下输出：

```
Content
{"productId":1,"name":"Green Kayak","price":275.00,"categoryId":1,"category":null,"supplierId":1,"supplier":null}
```

该请求由`GetProduct`操作方法处理，响应中的`category`和`supplier`值将始终为`null`，因为该操作未要求 Entity Framework Core 填充这些属性。

## 投影选定属性

第一种方法是仅返回客户端所需的属性。这使您可以完全控制每个响应，但如果每个操作返回不同的值集，则可能变得难以管理，并使客户端开发人员感到困惑。清单 19-29 展示了如何投影从数据库获取的`Product`对象，以省略导航属性。

```csharp
...

[HttpGet("{id}")]
public async Task<IActionResult> GetProduct(long id) {
    Product? p = await context.Products.FindAsync(id);
    if (p == null) {
        return NotFound();
    }
    return Ok(new {
        ProductId = p.ProductId, Name = p.Name,
        Price = p.Price, CategoryId = p.CategoryId,
        SupplierId = p.SupplierId
    });
}

...
```

清单 19-29 在 Controllers 文件夹的 `ProductsController.cs` 文件中省略属性

选择客户端所需的属性并将其添加到传递给`Ok`方法的对象中。重启 ASP.NET Core 并运行清单 19-28 中的命令，您将收到一个省略了导航属性及其`null`值的响应，如下所示：

```
Content
{"productId":1,"name":"Green Kayak","price":275.00,"categoryId":1,"supplierId":1}
```

## 配置 JSON 序列化器

可以配置 JSON 序列化器，使其在序列化对象时省略属性。配置序列化器的一种方法是使用`JsonIgnore`属性，如清单 19-30 所示。

```csharp
using System.ComponentModel.DataAnnotations.Schema;
using System.Text.Json.Serialization;

namespace WebApp.Models {
    public class Product {
        public long ProductId { get; set; }
        public string Name { get; set; } = string.Empty;
        [Column(TypeName = "decimal(8, 2)")]
        public decimal Price { get; set; }
        public long CategoryId { get; set; }
        public Category? Category { get; set; }
        public long SupplierId { get; set; }
        [JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingNull)]
        public Supplier? Supplier { get; set; }
    }
}
```

清单 19-30 在 Models 文件夹的 `Product.cs` 文件中配置序列化器

`Condition`属性被赋值为`JsonIgnoreCondition`值，如表 19-8 所述。

**表 19-8 `JsonIgnoreCondition`枚举定义的值**

| 名称 | 描述 |
| --- | --- |
| `Always` | 序列化对象时始终忽略该属性。 |
| `Never` | 序列化对象时始终包含该属性。 |
| `WhenWritingDefault` | 如果值为`null`或属性类型的默认值，则忽略该属性。 |
| `WhenWritingNull` | 如果值为`null`，则忽略该属性。 |

`JsonIgnore`属性已使用`WhenWritingNull`值应用，这意味着如果`Supplier`属性的值为`null`，它将被忽略。清单 19-31 更新了控制器，以在`GetProduct`操作方法中直接使用`Product`类。

```csharp
...

[HttpGet("{id}")]
```

### 清单 19-31 在 Controllers 文件夹的 `ProductController.cs` 文件中使用模型类

```csharp
public async Task GetProduct(long id) {

Product? p = await context.Products.FindAsync(id);

if (p == null) {

return NotFound();

}

return Ok(p);

}
```

重启 ASP.NET Core 并运行清单 19-28 中的命令，您将收到一个省略了 `supplier` 属性的响应，如下所示：

```json
Content

{"productId":1,"name":"Green Kayak","price":275.00,"categoryId":1,"category":null,

"supplierId":1}
```

该属性必须应用于模型类，并且在需要忽略少量属性时非常有用，但对于更复杂的数据模型，这可能难以管理。可以使用选项模式为序列化定义通用策略，如清单 19-32 所示。

```csharp
using Microsoft.EntityFrameworkCore;

using WebApp.Models;

using Microsoft.AspNetCore.Mvc;

using System.Text.Json.Serialization;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext(opts => {

opts.UseSqlServer(builder.Configuration[

"ConnectionStrings:ProductConnection"]);

opts.EnableSensitiveDataLogging(true);

});

builder.Services.AddControllers();

builder.Services.Configure(opts => {

opts.JsonSerializerOptions.DefaultIgnoreCondition

= JsonIgnoreCondition.WhenWritingNull;

});

var app = builder.Build();

app.MapControllers();

app.MapGet("/", () => "Hello World!");

var context = app.Services.CreateScope().ServiceProvider

.GetRequiredService();

SeedData.SeedDatabase(context);

app.Run();
```

### 清单 19-32 在 `WebApp` 文件夹的 `Program.cs` 文件中配置 JSON 序列化器

JSON 序列化器通过 `JsonOptions` 类的 `JsonSerializerOptions` 属性进行配置，而 `null` 值则通过 `DefaultIgnoreCondition` 属性来管理，该属性被赋予表 19-8 中描述的 `JsonIgnoreCondition` 值之一。（当使用选项模式时，`Always` 值没有意义，并且会在 ASP.NET Core 启动时导致异常。）

此配置更改会影响所有 JSON 响应，应谨慎使用，特别是当您的数据模型类使用 `null` 值向客户端传递信息时。要查看更改的效果，请重启 ASP.NET Core 并使用浏览器请求 `http://localhost:5000/api/products`，这将产生如图 19-10 所示的响应。

![](img/338050_9_En_19_Fig10_HTML.jpg)

**图 19-10** 配置 JSON 序列化器

**提示**

`JsonIgnore` 属性可用于覆盖默认策略，如果您需要为特定属性包含 `null` 或默认值，这将非常有用。

## 本章小结

在本章中，我向您展示了如何使用 MVC 框架创建 RESTful Web 服务。我解释了 MVC 框架是构建在 ASP.NET Core 平台之上的，并向您展示了单个控制器类如何定义多个操作方法，每个方法可以处理不同的 URL 和 HTTP 方法组合。我向您展示了如何使用依赖注入来消费服务、如何使用模型绑定来访问请求数据、如何验证请求数据，以及如何控制返回给客户端的响应。在下一章中，我将介绍 ASP.NET Core 为 Web 服务提供的高级功能。

## 20. 高级 Web 服务功能

在本章中，我将介绍可用于创建 RESTful Web 服务的高级功能。我将解释如何处理 Entity Framework Core 查询中的相关数据、如何添加对 HTTP PATCH 方法的支持、如何使用内容协商，以及如何使用 OpenAPI 来描述您的 Web 服务。表 20-1 将本章内容置于上下文中。

### 表 20-1 高级 Web 服务功能上下文

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 本章描述的功能提供了对 ASP.NET Core Web 服务工作方式的更大控制，包括管理发送给客户端的数据以及用于该数据的格式。 |
| 为什么它们有用？ | ASP.NET Core 提供的默认行为不能满足每个项目的需求，本章描述的功能允许重塑 Web 服务以适应特定要求。 |
| 如何使用它们？ | 本章功能的共同主题是改变操作方法产生的响应。 |
| 是否有任何陷阱或限制？ | 决定如何实现 Web 服务可能很困难，特别是当它们被第三方客户端消费时。一旦客户端开始使用 Web 服务，其行为就会固定下来，这意味着在使用本章描述的功能时需要仔细考虑。 |
| 是否有替代方案？ | 本章描述的功能是可选的，您可以依赖 ASP.NET Core Web 服务的默认行为。 |

表 20-2 总结了本章内容。

### 表 20-2 本章总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 使用关系数据 | 在 LINQ 查询中使用 `Include` 和 `ThenInclude` 方法。 | 4 |
| 打破循环引用 | 显式将导航属性设置为 `null`。 | 5 |
| 允许客户端选择性更新数据 | 支持 HTTP PATCH 方法。 | 6–9 |
| 支持多种响应数据类型 | 支持内容格式化和协商。 | 10–24 |
| 记录 Web 服务 | 使用 OpenAPI 描述 Web 服务。 | 25–29 |

## 本章准备

本章使用在第 18 章创建并在第 19 章修改的 `WebApp` 项目。为准备本章，请在 `WebApp/Controllers` 文件夹中添加一个名为 `SuppliersController.cs` 的文件，其内容如清单 20-1 所示。

**提示**

您可以从 [`github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。有关运行示例时遇到问题的帮助，请参阅第 1 章。

```csharp
using Microsoft.AspNetCore.Mvc;

using WebApp.Models;

namespace WebApp.Controllers {

[ApiController]

[Route("api/[controller]")]

public class SuppliersController : ControllerBase {

private DataContext context;

public SuppliersController(DataContext ctx) {

context = ctx;

}

[HttpGet("{id}")]

public async Task GetSupplier(long id) {

return await context.Suppliers.FindAsync(id);

}

}

}
```

### 清单 20-1 `Controllers` 文件夹中 `SuppliersController.cs` 文件的内容

该控制器继承自 `ControllerBase` 类，声明了对 `DataContext` 服务的依赖，并定义了一个名为 `GetSupplier` 的操作，该操作处理针对 `/api/[controller]/{id}` URL 模式的 GET 请求。

## 删除数据库

打开一个新的 PowerShell 命令提示符，导航到包含 `WebApp.csproj` 文件的文件夹，并运行清单 20-2 所示的命令来删除数据库。

```bash
dotnet ef database drop --force
```

### 清单 20-2 删除数据库

## 运行示例应用程序

删除数据库后，使用 PowerShell 命令提示符运行清单 20-3 所示的命令。

dotnet run

```

## 清单 20-3 运行示例应用程序

数据库将在应用程序启动时作为种子数据填充。一旦 ASP.NET Core 运行起来，使用 Web 浏览器请求 `http://localhost:5000/api/suppliers/1`，将产生如图 20-1 所示的响应。

![图 20-1](img/338050_9_En_20_Fig1_HTML.jpg)

**图 20-1** 运行示例应用程序

响应显示了 `Supplier` 对象，其主键与请求 URL 的最后一段匹配。在第 19 章中，JSON 序列化器被配置为忽略具有 `null` 值的属性，这就是响应不包含 `Supplier` 数据模型类定义的导航属性的原因。

## 处理相关数据

虽然这不是一本关于 Entity Framework Core 的书，但大多数 Web 服务都会遇到查询数据的一个方面。第 18 章中定义的数据模型类包括导航属性，当使用 `Include` 方法时，Entity Framework Core 可以通过遵循数据库中的关系来填充这些属性，如清单 20-4 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;
using Microsoft.EntityFrameworkCore;

namespace WebApp.Controllers {
    [ApiController]
    [Route("api/[controller]")]
    public class SuppliersController : ControllerBase {
        private DataContext context;
        public SuppliersController(DataContext ctx) {
            context = ctx;
        }

        [HttpGet("{id}")]
        public async Task GetSupplier(long id) {
            return await context.Suppliers
                .Include(s => s.Products)
                .FirstAsync(s => s.SupplierId == id);
        }
    }
}
```

## 清单 20-4 在 `Controllers` 文件夹的 `SuppliersController.cs` 文件中请求相关数据

`Include` 方法告诉 Entity Framework Core 遵循数据库中的关系并加载相关数据。在本例中，`Include` 方法选择了 `Supplier` 类定义的 `Products` 导航属性，这会使 Entity Framework Core 加载与所选 `Supplier` 关联的 `Product` 对象，并将它们分配给 `Products` 属性。

重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/api/suppliers/1`，该请求将定位到 `GetSupplier` 操作方法。请求失败，您将看到如图 20-2 所示的异常。

![图 20-2](img/338050_9_En_20_Fig2_HTML.png)

**图 20-2** 由查询相关数据引起的异常

JSON 序列化器报告了一个“对象循环”，这意味着正在为响应序列化的数据中存在循环引用。查看清单 20-4 中的代码，您可能难以理解为什么使用 `Include` 方法会创建循环引用。问题是由 Entity Framework Core 的一个特性引起的，该特性试图最小化从数据库读取的数据量，但这在 ASP.NET Core 应用程序中会导致问题。

当 Entity Framework Core 创建对象时，它会用同一数据库上下文已创建的对象填充导航属性。在某些类型的应用程序（如桌面应用）中，这可能是一个有用的特性，因为数据库上下文对象的生命周期很长，并且会随着时间的推移用于发出许多请求。但对于 ASP.NET Core 应用程序来说，这并不有用，因为每个 HTTP 请求都会创建一个新的上下文对象。

Entity Framework Core 查询数据库以获取与所选 `Supplier` 关联的 `Product` 对象，并将它们分配给 `Supplier.Products` 导航属性。问题在于，Entity Framework Core 随后会检查它创建的每个 `Product` 对象，并使用查询响应来填充 `Product.Supplier` 导航属性。对于 ASP.NET Core 应用程序，这是一个无益的步骤，因为它会在 `Supplier` 和 `Product` 对象的导航属性之间创建循环引用，如图 20-3 所示。

![图 20-3](img/338050_9_En_20_Fig3_HTML.jpg)

**图 20-3** 理解 Entity Framework Core 如何使用相关数据

当控制器的操作方法返回 `Supplier` 对象时，JSON 序列化器会遍历其属性，并跟随引用到 `Product` 对象，每个 `Product` 对象又都引用了 `Supplier` 对象，序列化器会在这个循环中一直遍历，直到达到最大深度，然后抛出图 20-2 所示的异常。

## 打破相关数据中的循环引用

无法阻止 Entity Framework Core 在其从数据库加载的数据中创建循环引用。要防止异常，意味着要向 JSON 序列化器提供不包含循环引用的数据，最简单的方法是在 Entity Framework Core 创建对象之后、序列化之前修改这些对象，如清单 20-5 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;
using Microsoft.EntityFrameworkCore;

namespace WebApp.Controllers {
    [ApiController]
    [Route("api/[controller]")]
    public class SuppliersController : ControllerBase {
        private DataContext context;
        public SuppliersController(DataContext ctx) {
            context = ctx;
        }

        [HttpGet("{id}")]
        public async Task GetSupplier(long id) {
            Supplier supplier = await context.Suppliers.Include(s => s.Products)
                .FirstAsync(s => s.SupplierId == id);
            if (supplier.Products != null) {
                foreach (Product p in supplier.Products) {
                    p.Supplier = null;
                };
            }
            return supplier;
        }
    }
}
```

## 清单 20-5 在 `Controllers` 文件夹的 `SuppliersController.cs` 文件中打破引用

`foreach` 循环将每个 `Product` 对象的 `Supplier` 属性设置为 `null`，从而打破了循环引用。重启 ASP.NET Core，并请求 `http://localhost:5000/api/suppliers/1` 来查询供应商及其相关产品，将产生如图 20-4 所示的响应。

![图 20-4](img/338050_9_En_20_Fig4_HTML.jpg)

**图 20-4** 查询相关数据

## 支持 HTTP PATCH 方法

对于简单数据类型，可以通过使用 PUT 方法替换现有对象来处理编辑操作，这是我在第 19 章中采用的方法。例如，即使您只需要更改 `Product` 类中的单个属性值，使用 PUT 方法并包含所有其他 `Product` 属性的值也不算太麻烦。

并非所有数据类型都那么容易处理，要么是因为它们定义了太多属性，要么是因为客户端只收到了选定属性的值。解决方案是使用 PATCH 请求，该请求仅向 Web 服务发送更改内容，而不是发送一个完整的替换对象。

### 理解 JSON Patch

ASP.NET Core 支持使用 JSON Patch 标准，该标准允许以统一的方式指定更改。JSON Patch 标准允许描述一组复杂的更改，但在本章中，我将只关注更改属性值的能力。

我不打算深入介绍 JSON Patch 标准的细节，您可以阅读 [`https://tools.ietf.org/html/rfc6902`](https://tools.ietf.org/html/rfc6902) 了解详情，但客户端将在其 HTTP PATCH 请求中向 Web 服务发送如下所示的 JSON 数据：

```json
[
  { "op": "replace", "path": "Name", "value": "Surf Co"}
]
```

{ "op": "replace", "path": "City", "value": "Los Angeles"},

]

```

JSON Patch 文档表示为一个操作数组。每个操作都有一个 `op` 属性，用于指定操作类型，以及一个 `path` 属性，用于指定操作应用的位置。对于示例应用程序（实际上，对于大多数应用程序），只需要 `replace` 操作，它用于更改属性的值。此 JSON Patch 文档为 `Name` 和 `City` 属性设置了新值。JSON Patch 文档中未提及的 `Supplier` 类定义的属性将不会被修改。

## 安装和配置 JSON Patch 包

使用“空”模板创建项目时，不会安装对 JSON Patch 的支持。要安装 JSON Patch 包，请打开一个新的 PowerShell 命令提示符，导航到包含 `WebApp.csproj` 文件的文件夹，然后运行清单 20-6 中所示的命令。如果您使用的是 Visual Studio，可以通过选择“项目”➤“管理 NuGet 包”来安装该包。

```
dotnet add package Microsoft.AspNetCore.Mvc.NewtonsoftJson --version 6.0.0
```

**清单 20-6** 安装 JSON Patch 包

Microsoft 对 JSON Patch 的实现依赖于第三方 Newtonsoft JSON.NET 序列化器。将清单 20-7 中所示的语句添加到 `Program.cs` 文件中，以启用 JSON.NET 序列化器。

```csharp
using Microsoft.EntityFrameworkCore;
using WebApp.Models;
using Microsoft.AspNetCore.Mvc;
//using System.Text.Json.Serialization;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext(opts => {
    opts.UseSqlServer(builder.Configuration[
        "ConnectionStrings:ProductConnection"]);
    opts.EnableSensitiveDataLogging(true);
});

builder.Services.AddControllers().AddNewtonsoftJson();

builder.Services.Configure(opts => {
    opts.SerializerSettings.NullValueHandling
        = Newtonsoft.Json.NullValueHandling.Ignore;
});

//builder.Services.Configure(opts => {
//    opts.JsonSerializerOptions.DefaultIgnoreCondition
//        = JsonIgnoreCondition.WhenWritingNull;
//});

var app = builder.Build();

app.MapControllers();
app.MapGet("/", () => "Hello World!");

var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService();
SeedData.SeedDatabase(context);

app.Run();
```

**清单 20-7 在 WebApp 文件夹的 Program.cs 文件中启用 JSON.NET 序列化器**

`AddNewtonsoftJson` 方法启用了 JSON.NET 序列化器，它取代了标准的 ASP.NET Core 序列化器。JSON.NET 序列化器有自己的配置类 `MvcNewtonsoftJsonOptions`，通过选项模式进行应用。清单 20-7 设置了 `NullValueHandling` 值，该值指示序列化器丢弃值为 `null` 的属性。

> **提示**
> 有关 JSON.NET 序列化器其他可用配置选项的详细信息，请参见 [`www.newtonsoft.com/json`](https://www.newtonsoft.com/json)。

## 定义操作方法

为了添加对 PATCH 方法的支持，请将清单 20-8 所示的操作方法添加到 `SuppliersController` 类中。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.JsonPatch;

namespace WebApp.Controllers {

    [ApiController]
    [Route("api/[controller]")]
    public class SuppliersController : ControllerBase {
        private DataContext context;

        public SuppliersController(DataContext ctx) {
            context = ctx;
        }

        [HttpGet("{id}")]
        public async Task GetSupplier(long id) {
            Supplier supplier = await context.Suppliers.Include(s => s.Products)
                .FirstAsync(s => s.SupplierId == id);
            if (supplier.Products != null) {
                foreach (Product p in supplier.Products) {
                    p.Supplier = null;
                };
            }
            return supplier;
        }

        [HttpPatch("{id}")]
        public async Task PatchSupplier(long id,
            JsonPatchDocument patchDoc) {
            Supplier? s = await context.Suppliers.FindAsync(id);
            if (s != null) {
                patchDoc.ApplyTo(s);
                await context.SaveChangesAsync();
            }
            return s;
        }
    }
}
```

**清单 20-8 在 Controllers 文件夹的 SuppliersController.cs 文件中添加一个操作**

该操作方法使用 `HttpPatch` 特性进行装饰，表示它将处理 HTTP 请求。模型绑定功能通过 `JsonPatchDocument<T>` 方法参数来处理 JSON Patch 文档。`JsonPatchDocument<T>` 类定义了一个 `ApplyTo` 方法，该方法将每个操作应用于一个对象。清单 20-8 中的操作方法从数据库中检索一个 `Supplier` 对象，应用 JSON PATCH，然后存储修改后的对象。

重新启动 ASP.NET Core，并使用一个单独的 PowerShell 命令提示符运行清单 20-9 所示的命令，该命令发送一个带有 JSON Patch 文档的 HTTP PATCH 请求，将 `City` 属性的值更改为 `Los Angeles`。

```powershell
Invoke-RestMethod http://localhost:5000/api/suppliers/1 -Method PATCH -ContentType "application/json" -Body '[{"op":"replace","path":"City","value":"Los Angeles"}]'
```

# 清单 20-9 发送 HTTP PATCH 请求

`PatchSupplier` 操作方法将修改后的 `Supplier` 对象作为结果返回，该对象会被序列化并通过 HTTP 响应发送给客户端。你也可以通过使用 Web 浏览器请求 `http://localhost:5000/suppliers/1` 来查看更改的效果，该请求会产生如图 20-5 所示的响应。

![图 20-5](img/338050_9_En_20_Fig5_HTML.jpg)

**图 20-5 使用 PATCH 请求进行更新**

## 理解内容格式化

到目前为止的 Web 服务示例都产生了 JSON 结果，但这并不是操作方法可以产生的唯一数据格式。为操作结果选择的内容格式取决于四个因素：客户端接受的格式、应用程序可以生成的格式、操作方法指定的内容策略以及操作方法返回的类型。弄清楚所有这些如何协同工作可能令人望而生畏，但好消息是，默认策略对于大多数应用程序来说已经足够，你只需要在需要做出更改或未获得期望格式的结果时，了解幕后发生的事情即可。

### 理解默认内容策略

了解内容格式化的最佳方式是理解当客户端和操作方法都未对可用格式施加任何限制时会发生什么。在这种情况下，结果是简单且可预测的。

- 如果操作方法返回一个 `string`，则该字符串会原封不动地发送给客户端，并且响应的 `Content-Type` 标头设置为 `text/plain`。
- 对于所有其他数据类型，包括像 `int` 这样的其他简单类型，数据会被格式化为 JSON，并且响应的 `Content-Type` 标头设置为 `application/json`。

字符串获得特殊处理，因为当它们被编码为 JSON 时会引起问题。当你编码其他简单类型（例如 C# 的 `int` 值 `2`）时，结果是一个带引号的字符串，例如 `"2"`。当你编码一个字符串时，最终会得到两组引号，因此 `"Hello"` 会变成 `""Hello""`。并非所有客户端都能很好地处理这种双重编码，因此使用 `text/plain` 格式并完全避开这个问题更为可靠。这很少成为问题，因为很少有应用程序发送 `string` 值；更常见的是以 JSON 格式发送对象。要查看默认策略，请将名为 `ContentController.cs` 的类文件添加到 `WebApps/Controllers` 文件夹中，其代码如清单 20-10 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using WebApp.Models;

namespace WebApp.Controllers {
    [ApiController]
    [Route("/api/[controller]")]
    public class ContentController : ControllerBase {
        private DataContext context;
        public ContentController(DataContext dataContext) {
            context = dataContext;
        }
        [HttpGet("string")]
        public string GetString() => "This is a string response";
        [HttpGet("object")]
        public async Task GetObject() {
            return await context.Products.FirstAsync();
        }
    }
}
```

**清单 20-10 Controllers 文件夹中 ContentController.cs 文件的内容**

该控制器定义了返回字符串和对象结果的操作。重新启动 ASP.NET Core，并使用一个单独的 PowerShell 提示符运行清单 20-11 所示的命令；该命令发送一个请求，调用返回字符串的 `GetString` 操作方法。

```powershell
Invoke-WebRequest http://localhost:5000/api/content/string | select @{n='Content-Type';e={ $_.Headers."Content-Type" }}, Content
```

**清单 20-11 请求字符串响应**

此命令向 `/api/content/string` URL 发送一个 GET 请求，并处理响应以显示 `Content-Type` 标头和响应内容。该命令产生以下输出，显示了响应的 `Content-Type` 标头：

```text/plain; charset=utf-8
这是一个字符串响应
```

接下来，运行清单 20-12 中所示的命令，该命令将发送一个由 `GetObject` 操作方法处理的请求。

```powershell
Invoke-WebRequest http://localhost:5000/api/content/object | select @{n='Content-Type';e={ $_.Headers."Content-Type" }}, Content
```

**清单 20-12 请求一个对象响应**

该命令产生以下输出（为清晰起见已格式化），显示响应已被编码为 JSON：

```
Content-Type                    Content
------------                    -------
application/json; charset=utf-8 {"productId":1,"name":"Kayak",
"price":275.00,"categoryId":1,"supplierId":1}
```

### 理解内容协商

大多数客户端在请求中包含一个 `Accept` 标头，该标头指定它们愿意在响应中接收的格式集合，以一组 MIME 类型表示。以下是 Google Chrome 在请求中发送的 `Accept` 标头：

```
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9
```

此标头表明 Chrome 可以处理 HTML 和 XHTML 格式（XHTML 是 HTML 的一种符合 XML 规范的方言）、XML 以及 AVIF、WEBP 和 APNG 格式。Chrome 还支持 `application/signed-exchange`，这是用于签名交换的数据类型，它允许验证内容的来源，无论内容是如何传递的。

标头中的 `q` 值指定相对偏好，默认值为 1.0。为 `application/xml` 指定 `q` 值为 0.9 告诉服务器 Chrome 可以接受 XML 数据，但更倾向于处理 HTML 或 XHTML。`*/*` 项告诉服务器 Chrome 可以接受任何格式，但其 `q` 值表明它是指定类型中偏好最低的。综合来看，Chrome 发送的 `Accept` 标头向服务器提供了以下信息：

1.  Chrome 更倾向于接收 HTML 或 XHTML 数据以及 AVIF、WEBP 和 APNG 图像。
2.  如果这些格式不可用，那么下一个最偏好的格式是 XML 或签名交换。
3.  如果没有可用的偏好格式，那么 Chrome 将接受任何格式。

你可能会由此认为，可以通过设置 `Accept` 标头来更改 ASP.NET Core 应用程序生成的格式，但事实并非如此——或者更准确地说，目前还不能这样工作，因为需要进行一些准备工作。

要查看更改 `Accept` 标头时会发生什么，请使用 PowerShell 提示符运行清单 20-13 中所示的命令，该命令将 `Accept` 标头设置为告知 ASP.NET Core 客户端只愿意接收 XML 数据。

```powershell
Invoke-WebRequest http://localhost:5000/api/content/object -Headers @{Accept="application/xml"} | select @{n='Content-Type';e={ $_.Headers."Content-Type" }}, Content
```

**清单 20-13 请求 XML 数据**

以下是结果，显示应用程序发送了一个 `application/json` 响应：

```
Content-Type                    Content
------------                    -------
application/json; charset=utf-8 {"productId":1,"name":"Kayak",
"price":275.00,"categoryId":1,"supplierId":1}
```

包含`Accept`标头对格式没有影响，即使 ASP.NET Core 应用程序向客户端发送了其未指定的格式。问题在于，默认情况下，MVC 框架配置为仅使用 JSON。MVC 框架没有返回错误，而是发送 JSON 数据，希望客户端能够处理它，即使它不是请求的`Accept`标头指定的格式之一。

## 启用 XML 格式化

要使内容协商生效，必须对应用程序进行配置，以便在可使用的格式方面有一些选择。尽管 JSON 已成为 Web 应用程序的默认格式，但 MVC 框架也可以支持将数据编码为 XML，如清单 20-14 所示。

**提示**

你可以通过从`Microsoft.AspNetCore.Mvc.Formatters.OutputFormatter`类派生来创建自己的内容格式。这很少使用，因为创建自定义数据格式并不是公开应用程序数据的有用方式，而且最常见的格式——JSON 和 XML——已经实现。

```csharp
using Microsoft.EntityFrameworkCore;
using WebApp.Models;
using Microsoft.AspNetCore.Mvc;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext(opts => {
    opts.UseSqlServer(builder.Configuration[
        "ConnectionStrings:ProductConnection"]);
    opts.EnableSensitiveDataLogging(true);
});

builder.Services.AddControllers()
    .AddNewtonsoftJson().AddXmlDataContractSerializerFormatters();

builder.Services.Configure(opts => {
    opts.SerializerSettings.NullValueHandling
        = Newtonsoft.Json.NullValueHandling.Ignore;
});

var app = builder.Build();

app.MapControllers();
app.MapGet("/", () => "Hello World!");

var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService<DataContext>();
SeedData.SeedDatabase(context);

app.Run();
```

清单 20-14 在 `WebApp` 文件夹的 `Program.cs` 文件中启用 XML 格式化

XML 序列化器有一些限制，包括无法处理 Entity Framework Core 的导航属性，因为它们是通过接口定义的。为了创建一个可序列化的对象，清单 20-15 使用了第 19 章中定义的`ProductBindingTarget`。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using WebApp.Models;

namespace WebApp.Controllers {
    [ApiController]
    [Route("/api/[controller]")]
    public class ContentController : ControllerBase {
        private DataContext context;
        public ContentController(DataContext dataContext) {
            context = dataContext;
        }
        [HttpGet("string")]
        public string GetString() => "This is a string response";
        [HttpGet("object")]
        public async Task<IActionResult> GetObject() {
            Product p = await context.Products.FirstAsync();
            return new ProductBindingTarget() {
                Name = p.Name, Price = p.Price, CategoryId = p.CategoryId,
                SupplierId = p.SupplierId
            };
        }
    }
}
```

清单 20-15 在 `Controllers` 文件夹的 `ContentController.cs` 文件中创建可序列化对象

当 MVC 框架只有 JSON 格式可用时，它别无选择，只能将响应编码为 JSON。现在有了选择，你可以更全面地看到内容协商过程的工作情况。重新启动 ASP.NET Core MVC 并再次运行清单 20-13 中的命令以请求 XML 数据，你将看到以下输出（为简洁起见，我省略了命名空间属性）：

```
Content-Type                   Content
------------                   -------
application/xml; charset=utf-8 
Kayak
275.00
```

## 完全尊重 Accept 标头

如果`Accept`标头包含`*/*`（表示任何格式），MVC 框架将始终使用 JSON 格式，即使存在其他偏好更高的受支持格式。这是一个奇怪的功能，旨在一致地处理来自浏览器的请求，尽管它可能成为困惑的来源。运行清单 20-16 中所示的命令，发送一个带有`Accept`标头的请求，该标头请求 XML，但如果 XML 不可用，则接受任何其他格式。

```powershell
Invoke-WebRequest http://localhost:5000/api/content/object -Headers @{Accept="application/xml,*/*;q=0.8"} | select @{n='Content-Type';e={ $_.Headers."Content-Type" }}, Content
```

清单 20-16 请求带有回退的 XML 响应

尽管`Accept`标头告诉 MVC 框架客户端更偏好 XML，但`*/*`回退的存在意味着会发送 JSON 响应。一个相关的问题是，当客户端请求 MVC 框架尚未配置生成的格式时，也会发送 JSON 响应，你可以通过运行清单 20-17 所示的命令来观察这一点。

```powershell
Invoke-WebRequest http://localhost:5000/api/content/object -Headers @{Accept="img/png"} | select @{n='Content-Type';e={ $_.Headers."Content-Type" }}, Content
```

清单 20-17 请求 PNG 响应

清单 20-16 和清单 20-17 中的命令都会产生以下响应：

```
Content-Type                    Content
------------                    -------
application/json; charset=utf-8 {"name":"Kayak","price":275.00,
"categoryId":1,"supplierId":1}
```

在这两种情况下，MVC 框架都会返回 JSON 数据，这可能不是客户端所期望的。有两个配置设置用于告诉 MVC 框架尊重客户端发送的`Accept`设置，并且默认情况下不发送 JSON 数据。要更改配置，请将清单 20-18 中所示的语句添加到`Program.cs`文件中。

```csharp
using Microsoft.EntityFrameworkCore;
using WebApp.Models;
using Microsoft.AspNetCore.Mvc;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext(opts => {
    opts.UseSqlServer(builder.Configuration[
        "ConnectionStrings:ProductConnection"]);
    opts.EnableSensitiveDataLogging(true);
});

builder.Services.AddControllers().AddNewtonsoftJson().AddXmlDataContractSerializerFormatters();

builder.Services.Configure(opts => {
    opts.SerializerSettings.NullValueHandling
        = Newtonsoft.Json.NullValueHandling.Ignore;
});
```

# 配置内容协商

```csharp
= Newtonsoft.Json.NullValueHandling.Ignore;
});

builder.Services.Configure(opts => {
    opts.RespectBrowserAcceptHeader = true;
    opts.ReturnHttpNotAcceptable = true;
});

var app = builder.Build();
app.MapControllers();
app.MapGet("/", () => "Hello World!");

var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService();
SeedData.SeedDatabase(context);

app.Run();
```

*Listing 20-18 在 WebApp 文件夹的 Program.cs 文件中配置内容协商*

选项模式用于设置`MvcOptions`对象的属性。将`RespectBrowserAcceptHeader`设置为`true`会禁用当`Accept`标头包含`*/*`时回退到 JSON 的行为。将`ReturnHttpNotAcceptable`设置为`true`会禁用当客户端请求不支持的格式时回退到 JSON 的行为。

重启 ASP.NET Core 并重复清单 20-16 中的命令。此时，`Accept`标头指定的格式偏好将被尊重，并且会发送 XML 响应，而不是 JSON 响应。重复清单 20-17 中的命令，你将收到一个状态码为 406 的响应。

```
Invoke-WebRequest : The remote server returned an error: (406) Not Acceptable.
```

发送 406 状态码表示客户端能处理的格式与 MVC 框架能生成的格式之间没有重叠，从而确保客户端不会收到其无法处理的数据格式。

## 指定操作结果格式

可以使用`Produces`属性来约束 MVC 框架可用于操作方法结果的数据格式，如清单 20-19 所示。

> **提示**
> `Produces`属性是一个过滤器的例子，它允许属性修改请求和响应。更多详情请参见第 30 章。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using WebApp.Models;

namespace WebApp.Controllers {
    [ApiController]
    [Route("/api/[controller]")]
    public class ContentController : ControllerBase {
        private DataContext context;
        public ContentController(DataContext dataContext) {
            context = dataContext;
        }

        [HttpGet("string")]
        public string GetString() => "This is a string response";

        [HttpGet("object")]
        [Produces("application/json")]
        public async Task GetObject() {
            Product p = await context.Products.FirstAsync();
            return new ProductBindingTarget() {
                Name = p.Name, Price = p.Price, CategoryId = p.CategoryId,
                SupplierId = p.SupplierId
            };
        }
    }
}
```

*Listing 20-19 在 Controllers 文件夹的 ContentController.cs 文件中指定数据格式*

该属性的参数指定了将用于操作结果的格式，并且可以指定多种类型。`Produces`属性限制了 MVC 框架在处理`Accept`标头时将考虑的类型。要查看`Produces`属性的效果，请使用 PowerShell 提示符运行清单 20-20 中所示的命令。

```powershell
Invoke-WebRequest http://localhost:5000/api/content/object -Headers @{Accept="application/xml,application/json;q=0.8"} | select @{n='Content-Type';e={ $_.Headers."Content-Type" }}, Content
```

*Listing 20-20 请求数据*

`Accept`标头告诉 MVC 框架客户端更偏好 XML 数据，但也会接受 JSON。`Produces`属性意味着 XML 数据不可用作`GetObject`操作方法的数据格式，因此会选择 JSON 序列化器，从而产生以下响应：

```
Content-Type                    Content
------------                    -------
application/json; charset=utf-8 {"name":"Kayak","price":275.00,
"categoryId":1,"supplierId":1}
```

## 在 URL 中请求格式

`Accept`标头并不总是由编写客户端的程序员控制。在这种情况下，允许通过 URL 请求响应的数据格式会很有帮助。此功能通过使用`FormatFilter`属性装饰操作方法，并确保操作方法的路由中存在`format`段变量来启用，如清单 20-21 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using WebApp.Models;

namespace WebApp.Controllers {
    [ApiController]
    [Route("/api/[controller]")]
    public class ContentController : ControllerBase {
        private DataContext context;
        public ContentController(DataContext dataContext) {
            context = dataContext;
        }

        [HttpGet("string")]
        public string GetString() => "This is a string response";

        [HttpGet("object/{format?}")]
        [FormatFilter]
        [Produces("application/json", "application/xml")]
        public async Task GetObject() {
            Product p = await context.Products.FirstAsync();
            return new ProductBindingTarget() {
                Name = p.Name, Price = p.Price, CategoryId = p.CategoryId,
                SupplierId = p.SupplierId
            };
        }
    }
}
```

*Listing 20-21 在 Controllers 文件夹的 ContentController.cs 文件中启用格式设置*

`FormatFilter`属性是一个过滤器的例子，它是一种可以修改请求和响应的属性，如第 30 章所述。此过滤器从匹配请求的路由中获取`format`段变量的值，并使用它来覆盖客户端发送的`Accept`标头。我还扩展了`Produces`属性指定的类型范围，以便操作方法可以返回 JSON 和 XML 两种响应。

该应用程序支持的每种数据格式都有一个简写：`xml`表示 XML 数据，`json`表示 JSON 数据。当操作方法被包含这些简写名称之一的 URL 定位时，`Accept`标头将被忽略，并使用指定的格式。要查看效果，请重启 ASP.NET Core 并使用浏览器请求`http://localhost:5000/api/content/object/json`和`http://localhost:5000/api/content/object/xml`，这将产生如图 20-6 所示的响应。

![Figure 20-6](img/338050_9_En_20_Fig6_HTML.jpg)

**图 20-6** 在 URL 中请求数据格式

### 限制操作方法接收的格式

大多数内容格式化决策都集中在 ASP.NET Core 应用程序发送给客户端的数据格式上，但处理结果的相同序列化器也用于反序列化客户端在请求正文中发送的数据。反序列化过程是自动发生的，大多数应用程序都乐于接受它们配置为发送的所有格式的数据。示例应用程序配置为发送 JSON 和 XML 数据，这意味着客户端可以在请求中发送 JSON 和 XML 数据。

`Consumes`属性可以应用于操作方法，以限制其将处理的数据类型，如清单 20-22 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using WebApp.Models;

namespace WebApp.Controllers {
    [ApiController]
    [Route("/api/[controller]")]
    public class ContentController : ControllerBase {
        private DataContext context;
        public ContentController(DataContext dataContext) {
            context = dataContext;
        }

        [HttpGet("string")]
        public string GetString() => "This is a string response";

        [HttpGet("object/{format?}")]
        [FormatFilter]
        [Produces("application/json", "application/xml")]
        public async Task GetObject() {
            Product p = await context.Products.FirstAsync();
            return new ProductBindingTarget() {
                Name = p.Name, Price = p.Price, CategoryId = p.CategoryId,
                SupplierId = p.SupplierId
            };
        }

        [HttpPost]
        [Consumes("application/json")]
        public string SaveProductJson(ProductBindingTarget product) {
            return $"JSON: {product.Name}";
        }

        [HttpPost]
        [Consumes("application/xml")]
        public string SaveProductXml(ProductBindingTarget product) {
            return $"XML: {product.Name}";
        }
    }
}
```

**清单 20-22** 在 Controllers 文件夹的 ContentController.cs 文件中添加操作方法

新的操作方法使用`Consumes`属性进行装饰，限制了每个方法可以处理的数据类型。属性的组合意味着，`Content-Type`标头为`application/json`的 HTTP POST 请求将由`SaveProductJson`操作方法处理。`Content-Type`标头为`application/xml`的 HTTP POST 请求将由`SaveProductXml`操作方法处理。重启 ASP.NET Core 并使用 PowerShell 命令提示符运行清单 20-23 中所示的命令，以向示例应用程序发送 JSON 数据。

```powershell
Invoke-RestMethod http://localhost:5000/api/content -Method POST -Body  (@{ Name="Swimming Goggles"; Price=12.75; CategoryId=1; SupplierId=1} | ConvertTo-Json) -ContentType "application/json"
```

**清单 20-23** 发送 JSON 数据

该请求会自动路由到正确的操作方法，并产生以下响应：

```
JSON: Swimming Goggles
```

运行清单 20-24 中所示的命令，以向示例应用程序发送 XML 数据。

```powershell
Invoke-RestMethod http://localhost:5000/api/content -Method POST -Body "1Kayak275.001" -ContentType "application/xml"
```

**清单 20-24** 发送 XML 数据

该请求被路由到`SaveProductXml`操作方法，并产生以下响应：

```
XML: Kayak
```

如果发送的请求的`Content-Type`标头与应用程序支持的数据类型不匹配，MVC 框架将发送`415 - Unsupported Media Type`响应。

### 记录和探索 Web 服务

当您负责同时开发 Web 服务及其客户端时，每个操作的目的及其结果都是显而易见的，并且通常是同时编写的。如果您负责一个由第三方开发人员使用的 Web 服务，那么您可能需要提供描述 Web 服务工作原理的文档。OpenAPI 规范（也称为 Swagger）以其他程序员可以理解且可以以编程方式使用的方式描述 Web 服务。在本节中，我将演示如何使用 OpenAPI 描述 Web 服务，并向您展示如何微调该描述。

### 解决操作冲突

OpenAPI 发现过程要求每个操作方法具有唯一的 HTTP 方法和 URL 模式组合。该过程不支持`Consumes`属性，因此需要对`ContentController`进行更改，以移除用于接收 XML 和 JSON 数据的单独操作，如清单 20-25 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using WebApp.Models;

namespace WebApp.Controllers {
    [ApiController]
    [Route("/api/[controller]")]
    public class ContentController : ControllerBase {
        private DataContext context;
        public ContentController(DataContext dataContext) {
            context = dataContext;
        }

        [HttpGet("string")]
        public string GetString() => "This is a string response";

        [HttpGet("object/{format?}")]
        [FormatFilter]
        [Produces("application/json", "application/xml")]
        public async Task GetObject() {
            Product p = await context.Products.FirstAsync();
            return new ProductBindingTarget() {
                Name = p.Name, Price = p.Price, CategoryId = p.CategoryId,
                SupplierId = p.SupplierId
            };
        }

        [HttpPost]
        [Consumes("application/json")]
        public string SaveProductJson(ProductBindingTarget product) {
```

# 清单 20-25 在 Controllers 文件夹的 ContentController.cs 文件中移除一个操作

注释掉其中一个操作方法可确保每个剩余的操作都具有唯一的 HTTP 方法和 URL 组合。

## 安装和配置 Swashbuckle 包

Swashbuckle 包是最流行的 ASP.NET Core OpenAPI 规范实现，它将自动为 ASP.NET Core 应用程序中的 Web 服务生成描述。该包还包含使用该描述的工具，以允许检查和测试 Web 服务。

打开一个新的 PowerShell 命令提示符，导航到包含 `WebApp.csproj` 文件的文件夹，然后运行清单 20-26 中所示的命令以安装 NuGet 包。

```powershell
dotnet add package Swashbuckle.AspNetCore --version 6.2.3
```

**清单 20-26** 向项目添加包

将清单 20-27 中所示的语句添加到 `Program.cs` 文件中，以添加 Swashbuckle 包提供的服务和中间件。

```csharp
using Microsoft.EntityFrameworkCore;
using WebApp.Models;
using Microsoft.AspNetCore.Mvc;
using Microsoft.OpenApi.Models;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDbContext(opts => {
    opts.UseSqlServer(builder.Configuration[
        "ConnectionStrings:ProductConnection"]);
    opts.EnableSensitiveDataLogging(true);
});
builder.Services.AddControllers().AddNewtonsoftJson().AddXmlDataContractSerializerFormatters();
builder.Services.Configure(opts => {
    opts.SerializerSettings.NullValueHandling
        = Newtonsoft.Json.NullValueHandling.Ignore;
});
builder.Services.Configure(opts => {
    opts.RespectBrowserAcceptHeader = true;
    opts.ReturnHttpNotAcceptable = true;
});
builder.Services.AddSwaggerGen(c => {
    c.SwaggerDoc("v1", new OpenApiInfo { Title = "WebApp", Version = "v1" });
});

var app = builder.Build();
app.MapControllers();
app.MapGet("/", () => "Hello World!");
app.UseSwagger();
app.UseSwaggerUI(options => {
    options.SwaggerEndpoint("/swagger/v1/swagger.json", "WebApp");
});

var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService<ProductsContext>();
SeedData.SeedDatabase(context);
app.Run();
```

**清单 20-27** 在 WebApp 文件夹的 Program.cs 文件中配置 Swashbuckle

清单 20-27 中的语句设置了两项功能。该功能会生成应用程序所包含 Web 服务的 OpenAPI 描述。你可以通过重启 ASP.NET Core 并使用浏览器请求 URL `http://localhost:5000/swagger/v1/swagger.json` 来查看该描述，这将产生如图 20-7 所示的响应。OpenAPI 格式虽然冗长，但你可以看到 Web 服务控制器支持的每个 URL，以及每个 URL 期望接收的数据详情和它将生成的响应范围。

![img/338050_9_En_20_Fig7_HTML.jpg](img/338050_9_En_20_Fig7_HTML.jpg)
图 20-7 Web 服务的 OpenAPI 描述

第二项功能是一个用户界面，它使用 Web 服务的 OpenAPI 描述，以更易于理解的方式呈现信息，并支持测试每个操作。使用浏览器请求 `http://localhost:5000/swagger`，你将看到如图 20-8 所示的界面。你可以展开每个操作以查看详细信息，包括请求中期望的数据以及客户端可以预期的不同响应。

![img/338050_9_En_20_Fig8_HTML.jpg](img/338050_9_En_20_Fig8_HTML.jpg)
图 20-8 OpenAPI 资源管理器界面

## 微调 API 描述

依赖 API 发现过程可能会产生无法真实反映 Web 服务的结果。你可以通过检查 Products 部分中描述与 `/api/Products/{id}` URL 模式匹配的 GET 请求的条目来了解这一点。展开此项并检查响应部分，你将看到只会返回一个状态码响应，如图 20-9 所示。

![img/338050_9_En_20_Fig9_HTML.jpg](img/338050_9_En_20_Fig9_HTML.jpg)
图 20-9 OpenAPI Web 服务描述中列出的数据格式

API 发现过程会对操作方法产生的响应做出假设，并不总能反映实际情况。在这种情况下，`ProductsController` 类中的 `GetProduct` 操作方法可以返回发现过程未检测到的另一个响应。

```csharp
...
[HttpGet("{id}")]
public async Task<IActionResult> GetProduct(long id) {
    Product? p = await context.Products.FindAsync(id);
    if (p == null) {
        return NotFound();
    }
    return Ok(p);
}
...
```

如果第三方开发者尝试使用 OpenAPI 数据为 Web 服务实现客户端，他们将不会预料到当操作在数据库中找不到对象时发送的 404 - Not Found 响应。

## 运行 API 分析器

ASP.NET Core 包含一个分析器，用于检查 Web 服务控制器并突出显示类似上一节所述的问题。要启用分析器，请将清单 20-28 中所示的元素添加到 `WebApp.csproj` 文件中。（如果你使用的是 Visual Studio，请在解决方案资源管理器中右键单击 WebApp 项目项，然后从弹出菜单中选择“编辑项目文件”。）

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.Mvc.NewtonsoftJson" Version="6.0.0" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="6.0.0" />
    <PackageReference Include="Swashbuckle.AspNetCore" Version="6.2.3" />
  </ItemGroup>
  <ItemGroup>
    <Analyzer Include="$(NuGetPackageRoot)microsoft.aspnetcore.mvc.analyzers\6.0.0\analyzers\dotnet\cs\Microsoft.AspNetCore.Mvc.Analyzers.dll" />
  </ItemGroup>
</Project>
```

## 清单 20-28 在 WebApp 文件夹的 `WebApp.csproj` 文件中启用分析器

如果你使用的是 Visual Studio，你将在控制器类文件中看到 API 分析器检测到的任何问题，如图 20-10 所示。

![](img/338050_9_En_20_Fig10_HTML.jpg)

图 20-10 API 分析器检测到的问题

如果你使用的是 Visual Studio Code，则在编译项目时（使用 `dotnet build` 命令或使用 `dotnet run` 命令执行时）将看到警告消息。编译项目时，你将看到描述 `ProductController` 类中问题的消息：

```
Controllers\ProductsController.cs(28,9): warning API1000: Action method returns undeclared status code '404'. [C:\WebApp\WebApp.csproj]

1 Warning(s)

0 Error(s)
```

## 声明操作方法结果类型

要修复分析器检测到的问题，可以使用 `ProducesResponseType` 属性来声明操作方法可以生成的每个响应类型，如清单 20-29 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;

namespace WebApp.Controllers {
    [ApiController]
    [Route("api/[controller]")]
    public class ProductsController : ControllerBase {
        private DataContext context;

        public ProductsController(DataContext ctx) {
            context = ctx;
        }

        [HttpGet]
        public IAsyncEnumerable GetProducts() {
            return context.Products.AsAsyncEnumerable();
        }

        [HttpGet("{id}")]
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status404NotFound)]
        public async Task GetProduct(long id) {
            Product? p = await context.Products.FindAsync(id);
            if (p == null) {
                return NotFound();
            }
            return Ok(p);
        }

        // ...为简洁起见，省略了操作方法...
    }
}
```

`清单 20-29` 在 Controllers 文件夹的 `ProductsController.cs` 文件中声明结果

重启 ASP.NET Core 并使用浏览器请求 `http://localhost:5000/swagger`，你将看到该操作方法的描述已更新以反映 404 响应，如图 20-11 所示。

![](img/338050_9_En_20_Fig11_HTML.jpg)

图 20-11 反映操作方法生成的所有状态码

## 总结

在本章中，我介绍了创建 Web 服务可用的一些高级功能。我解释了如何在 Entity Framework Core 查询中处理相关数据，如何支持 HTTP PATCH 方法以处理选择性更新，内容协商如何工作，以及如何使用 OpenAPI 描述你创建的 Web 服务。在下一章中，我将介绍控制器如何生成 HTML 响应。

## 21. 将控制器与视图结合使用，第一部分

在本章中，我将介绍 *Razor 视图引擎*，它负责生成可以直接显示给用户的 HTML 响应（与通常由其他应用程序使用的 JSON 和 XML 响应相反）。*视图*是包含 C# 表达式和 HTML 片段的文件，由视图引擎处理以生成 HTML 响应。我将展示视图的工作原理，解释它们如何在操作方法中使用，并描述它们包含的不同类型的 C# 表达式。在第 22 章中，我将介绍视图支持的其他一些功能。表 21-1 将 Razor 视图置于上下文中。

## 表 21-1 将 Razor 视图置于上下文中

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 视图是包含静态 HTML 内容和 C# 表达式混合的文件。 |
| 它们为什么有用？ | 视图用于为 HTTP 请求创建 HTML 响应。C# 表达式会被求值并与 HTML 内容结合以生成响应。 |
| 它们如何使用？ | `Controller` 类定义的 `View` 方法会创建一个使用视图的操作响应。 |
| 是否存在陷阱或限制？ | 需要一点时间来适应视图文件的语法以及它们组合代码和内容的方式。 |
| 是否有替代方案？ | ASP.NET Core MVC 中可以使用第三方视图引擎，但它们的用途有限。 |

表 21-2 总结了本章内容。

## 表 21-2 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 启用视图 | 使用 `AddControllersWithViews` 和 `MapControllerRoute` 方法来设置所需的服务和端点。 | 4, 6 |
| 从控制器操作方法返回 HTML 响应 | 使用 `View` 方法创建 `ViewResult`。 | 5 |
| 创建动态 HTML 内容 | 创建一个使用表达式实现动态内容的 Razor 视图。 | 7–8, 19, 20 |
| 按名称选择视图 | 将视图名称作为参数提供给 `View` 方法。 | 9, 10 |
| 创建可供多个控制器使用的视图 | 创建共享视图。 | 11–13 |
| 为视图指定模型类型 | 使用 `@model` 表达式。 | 14–18 |
| 有选择地生成内容 | 使用 `@if`、`@switch` 或 `@foreach` 表达式。 | 21–25 |
| 在视图中包含 C# 代码 | 使用代码块。 | 26 |

## 本章准备

本章使用第 20 章的 WebApp 项目。为准备本章，请将 `Program.cs` 文件的内容替换为清单 21-1 中所示的语句，这些语句移除了前面章节中使用的一些服务和中间件。

> **提示**
> 你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```csharp
using Microsoft.EntityFrameworkCore;
using WebApp.Models;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext(opts => {
    opts.UseSqlServer(builder.Configuration[
        "ConnectionStrings:ProductConnection"]);
    opts.EnableSensitiveDataLogging(true);
});

builder.Services.AddControllers();

var app = builder.Build();

app.UseStaticFiles();
app.MapControllers();

var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService();
SeedData.SeedDatabase(context);

app.Run();
```

`清单 21-1` 替换 WebApp 文件夹中 `Program.cs` 文件的内容

## 删除数据库

打开一个新的 PowerShell 命令提示符，导航到包含 `WebApp.csproj` 文件的文件夹，然后运行清单 21-2 中所示的命令来删除数据库。

```
dotnet ef database drop --force
```

`清单 21-2` 删除数据库

## 运行示例应用程序

使用 PowerShell 命令提示符运行清单 21-3 中所示的命令。

```
dotnet watch
```

**清单 21-3**  
运行示例应用程序  

数据库将在应用程序启动时作为种子数据填充。一旦 ASP.NET Core 运行起来，使用 Web 浏览器请求 `http://localhost:5000/api/products`，将产生如图 21-1 所示的响应。

![](img/338050_9_En_21_Fig1_HTML.jpg)

**图 21-1**  
运行示例应用程序  

本章使用 `dotnet watch`，而不是前面章节使用的 `dotnet run` 命令。`dotnet watch` 命令在处理视图时非常有用，因为更改会自动推送到浏览器。然而，在某些时候，你可能会做出 `dotnet watch` 命令无法处理的更改，此时你会在命令提示符下看到类似这样的消息：

```
watch : 由于粗暴编辑，无法应用热重载。
watch : 是否要重启应用程序 - 是 (y) / 否 (n) / 总是 (a) / 从不 (v)?
```

出现这种情况的时间点取决于你选择的编辑器，但当这种情况发生时，请选择 `总是` 选项，这样当无法执行重载时，应用程序将始终重启。

## 视图入门  

我以 Web 服务控制器开始本章，以演示其与使用视图的控制器的相似性。很容易将 Web 服务和视图控制器视为独立的，但重要的是要理解，这两种类型的响应都使用了相同的基础功能。在接下来的部分中，我将配置应用程序以支持 HTML 应用程序，并重新调整 `Home` 控制器的用途，使其生成 HTML 响应。

### 配置应用程序  

第一步是配置 ASP.NET Core 以启用 HTML 响应，如清单 21-4 所示。

```csharp
using Microsoft.EntityFrameworkCore;
using WebApp.Models;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext(opts => {
    opts.UseSqlServer(builder.Configuration[
        "ConnectionStrings:ProductConnection"]);
    opts.EnableSensitiveDataLogging(true);
});

builder.Services.AddControllersWithViews();

var app = builder.Build();

app.UseStaticFiles();
app.MapControllers();
app.MapControllerRoute("Default",
    "{controller=Home}/{action=Index}/{id?}");

var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService<DataContext>();
SeedData.SeedDatabase(context);

app.Run();
```

**清单 21-4**  
更改 `WebApp` 文件夹中 `Program.cs` 文件的配置  

HTML 响应是使用视图创建的，视图是包含 HTML 元素和 C# 表达式混合的文件。我在第 19 章中使用的 `AddControllers` 方法仅支持 Web 服务控制器。要启用对视图的支持，需要使用 `AddControllersWithViews` 方法。

第二个更改是在端点路由配置中添加了 `MapControllerRoute` 方法。生成 HTML 响应的控制器不使用应用于 Web 服务控制器的相同路由属性，而是依赖于一个名为*约定路由*的功能，我将在下一节中描述该功能。

### 创建 HTML 控制器  

用于 HTML 应用程序的控制器与用于 Web 服务的控制器类似，但有一些重要区别。要创建 HTML 控制器，请在 `Controllers` 文件夹中添加一个名为 `HomeController.cs` 的类文件，其中包含清单 21-5 中所示的语句。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;

namespace WebApp.Controllers {
    public class HomeController : Controller {
        private DataContext context;

        public HomeController(DataContext ctx) {
            context = ctx;
        }

        public async Task<IActionResult> Index(long id = 1) {
            return View(await context.Products.FindAsync(id));
        }
    }
}
```

**清单 21-5**  
`Controllers` 文件夹中 `HomeController.cs` 文件的内容  

HTML 控制器的基类是 `Controller`，它派生自用于 Web 服务控制器的 `ControllerBase` 类，并提供了特定于处理视图的额外方法。

```csharp
...
public class HomeController: Controller {
    ...
}
```

### HTML 控制器中的操作方法  

HTML 控制器中的操作方法会返回实现 `IActionResult` 接口的对象，这与第 19 章中用于返回特定状态码响应的结果类型相同。`Controller` 基类提供了 `View` 方法，用于选择将用来创建响应的视图。

```csharp
...
return View(await context.Products.FindAsync(id));
...
```

**提示**

请注意，清单 21-5 中的控制器并未使用特性进行修饰。`ApiController` 特性仅应用于 Web 服务控制器，不应在 HTML 控制器中使用。`Route` 和 HTTP 方法特性并非必需，因为 HTML 控制器依赖于基于约定的路由，该路由已在清单 21-4 中配置，稍后将进行介绍。

`View` 方法会创建 `ViewResult` 类的实例，该类实现了 `IActionResult` 接口，并告知 MVC 框架应使用视图来生成对客户端的响应。传递给 `View` 方法的参数称为*视图模型*，它为视图提供生成响应所需的数据。

目前 MVC 框架还没有可用的视图，但如果你重启 ASP.NET Core 并使用浏览器请求 `http://localhost:5000`，将会看到一条错误消息，显示 MVC 框架如何响应从 `Index` 操作方法接收到的 `ViewResult`，如图 21-2 所示。

![](img/338050_9_En_21_Fig2_HTML.jpg)

**图 21-2** 使用视图结果  

在幕后，有两个重要的约定在起作用，以下各节将对此进行描述。

**注意**

两项功能可以扩展搜索位置的范围。如果项目使用 Razor Pages，搜索将包含 `/Pages/Shared` 文件夹，如第 23 章所述。

## 理解约定路由  

HTML 控制器依赖于*约定路由*，而不是 `Route` 特性。此处的“约定”一词指的是使用控制器类名称和操作方法名称来配置路由系统，这在清单 21-5 中通过向端点路由配置添加以下语句完成：

```csharp
...
app.MapControllerRoute("Default", "{controller=Home}/{action=Index}/{id?}");
...
```

此语句设置的路由匹配两段和三段 URL。第一段的值用作控制器类的名称（不带 `Controller` 后缀），因此 `Home` 指的是 `HomeController` 类。第二段是操作方法的名称，可选的第三段允许操作方法接收名为 `id` 的参数。默认值用于在不包含所有段的 URL 上选择 `Home` 控制器的 `Index` 操作方法。这是一种非常常见的约定，以至于无需指定 URL 模式即可设置相同的路由配置，如清单 21-6 所示。

```csharp
using Microsoft.EntityFrameworkCore;
using WebApp.Models;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext(opts => {
    opts.UseSqlServer(builder.Configuration[
        "ConnectionStrings:ProductConnection"]);
    opts.EnableSensitiveDataLogging(true);
});

builder.Services.AddControllersWithViews();

var app = builder.Build();

app.UseStaticFiles();
app.MapControllers();
```

app.MapDefaultControllerRoute();

var context = app.Services.CreateScope().ServiceProvider

.GetRequiredService();

SeedData.SeedDatabase(context);

app.Run();

```

**清单 21-6** 在 `WebApp` 文件夹的 `Program.cs` 文件中使用默认路由约定

`MapDefaultControllerRoute` 方法避免了输错 URL 模式的风险，并设置了基于约定的路由。我在本章中配置了一条路由，但应用程序可以根据需要定义任意数量的路由，后续章节将扩展路由配置，使示例更易于理解。

**提示**

MVC 框架假定 HTML 控制器定义的任何 `public` 方法都是操作方法，并且操作方法支持所有 HTTP 方法。如果需要在控制器中定义一个非操作方法的方法，可以将其设为 `private`，或者如果无法做到，则使用 `NonAction` 特性修饰该方法。你可以通过应用特性来限制操作方法仅支持特定的 HTTP 方法，例如 `HttpGet` 特性表示处理 GET 请求的操作，`HttpPost` 特性表示处理 POST 请求的操作，依此类推。

## 理解 Razor 视图约定

当调用 `Home` 控制器定义的 `Index` 操作方法时，它会使用 `id` 参数的值从数据库中检索一个对象，并将其传递给 `View` 方法。

```
public async Task Index(long id = 1) {

return View(await context.Products.FindAsync(id));

}
```

当操作方法调用 `View` 方法时，它会创建一个 `ViewResult`，告知 MVC 框架使用默认约定来定位视图。Razor 视图引擎会查找与操作方法同名的视图，并附加 `cshtml` 文件扩展名，这是 Razor 视图引擎使用的文件类型。视图存储在 `Views` 文件夹中，并按关联的控制器进行分组。首先搜索的位置是 `Views/Home` 文件夹，因为该操作方法由 `Home` 控制器定义（其名称是通过从控制器类名称中去除 `Controller` 得到的）。如果在 `Views/Home` 文件夹中找不到 `Index.cshtml` 文件，则会检查 `Views/Shared` 文件夹，该文件夹用于存储控制器之间共享的视图。

虽然大多数控制器都有自己的视图，但视图也可以共享，这样就不必重复实现通用功能，如“使用共享视图”一节所示。

图 21-2 中的异常响应显示了两种约定的结果。路由约定用于使用 `Home` 控制器定义的 `Index` 操作方法处理请求，该方法告知 Razor 视图引擎使用视图搜索约定来定位视图。视图引擎使用操作方法和控制器的名称构建其搜索模式，并检查 `Views/Home/Index.cshtml` 和 `Views/Shared/Index.cshtml` 文件。

## 创建 Razor 视图

为了给 MVC 框架提供一个可显示的视图，请创建 `Views/Home` 文件夹，并向其中添加一个名为 `Index.cshtml` 的文件，内容如清单 21-7 所示。如果你使用的是 Visual Studio，请右键单击 `Views/Home` 文件夹，从弹出菜单中选择“添加”➤“新建项”，然后在“ASP.NET Core”➤“Web”类别中选择“Razor 视图 - 空”项来创建视图，如图 21-3 所示。

**提示**

“添加”弹出菜单中有一个用于创建视图的菜单项，但这依赖于 Visual Studio 的基架功能，该功能会添加模板内容以创建不同类型的视图。本书不依赖基架，而是向你展示如何从头开始创建视图。

![](img/338050_9_En_21_Fig3_HTML.jpg)

**图 21-3** 使用 Visual Studio 创建视图

```
Product Table

Name@Model?.Name

Price@Model?.Price.ToString("c")
```

**清单 21-7** `Views/Home` 文件夹中 `Index.cshtml` 文件的内容

视图文件包含使用 Bootstrap CSS 框架进行样式设置的标准 HTML 元素，该框架通过 `class` 属性应用。视图的关键特性是能够使用 C# 表达式生成内容，如下所示：

```
Name@Model?.Name

Price@Model?.Price.ToString("c")
```

我将在“理解 Razor 语法”一节中解释这些表达式的工作原理，但目前，只需知道这些表达式会插入从 `Product` 视图模型中的 `Name` 和 `Price` 属性的值即可，该视图模型由清单 21-5 中的操作方法传递给 `View` 方法。重新启动 ASP.NET Core 并使用浏览器请求 `http://localhost:5000`，您将看到如图 21-4 所示的 HTML 响应。

![](img/338050_9_En_21_Fig4_HTML.jpg)

**图 21-4** 视图响应

## 修改 Razor 视图

`dotnet watch` 命令会自动检测并重新编译 Razor 视图，这意味着编辑视图时无需重新启动 ASP.NET Core 运行时。为了演示重新编译过程，清单 21-8 向 `Index` 视图添加了新元素。

```
Product Table

Name@Model?.Name

Price@Model?.Price.ToString("c")

Category ID@Model?.CategoryId
```

**清单 21-8** 在 `Views/Home` 文件夹的 `Index.cshtml` 文件中添加元素

保存对视图的更改；系统将检测到更改，并自动重新加载浏览器以显示更改，如图 21-5 所示。

![](img/338050_9_En_21_Fig5_HTML.jpg)

**图 21-5** 修改 Razor 视图

## 按名称选择视图

清单 21-5 中的操作方法完全依赖约定，让 Razor 选择用于生成响应的视图。操作方法可以通过向 `View` 方法提供名称作为参数来选择视图，如清单 21-9 所示。

```
using Microsoft.AspNetCore.Mvc;

using WebApp.Models;

namespace WebApp.Controllers {

public class HomeController : Controller {

private DataContext context;

public HomeController(DataContext ctx) {

context = ctx;

}

public async Task Index(long id = 1) {

Product? prod = await context.Products.FindAsync(id);

if (prod?.CategoryId == 1) {

return View("Watersports", prod);

} else {

return View(prod);

}

}

}

}
```

**清单 21-9** 在 `Controllers` 文件夹的 `HomeController.cs` 文件中选择视图

操作方法根据从数据库中检索到的 `Product` 对象的 `CategoryId` 属性来选择视图。如果 `CategoryId` 为 1，则操作方法调用 `View` 方法并附加一个参数，该参数选择名为 `Watersports` 的视图。

```
return View("Watersports", prod);
```

请注意，操作方法未指定视图的文件扩展名或位置。将 `Watersports` 转换为视图文件是视图引擎的工作。

如果您保存 `HomeController.cs` 文件，`dotnet watch` 将检测到更改并重新加载浏览器，这将导致错误，因为视图文件不存在。要创建视图，请向 `Views/Home` 文件夹添加一个名为 `Watersports.cshtml` 的 Razor 视图文件，其内容如清单 21-10 所示。

```
Watersports

Name@Model?.Name

Price@Model?.Price.ToString("c")

Category ID@Model?.CategoryId
```

**清单 21-10** `Views/Home` 文件夹中 `Watersports.cshtml` 文件的内容

新视图遵循与 `Index` 视图相同的模式，但表格上方有不同的标题。保存更改并请求 `http://localhost:5000/home/index/1` 和 `http://localhost:5000/home/index/4`。操作方法为第一个 URL 选择 `Watersports` 视图，为第二个 URL 选择默认视图，生成如图 21-6 所示的两个响应。

![](img/338050_9_En_21_Fig6_HTML.jpg)

**图 21-6** 选择视图

## 使用共享视图

当 Razor 视图引擎查找视图时，它会先查找 `View/[controller]` 文件夹，然后查找 `Views/Shared` 文件夹。这种搜索模式意味着包含通用内容的视图可以在控制器之间共享，从而避免重复。要了解此过程的工作原理，请在 `Views/Shared` 文件夹中添加一个名为 `Common.cshtml` 的 Razor 视图文件，其内容如清单 21-11 所示。

**清单 21-11** `Views/Shared` 文件夹中 `Common.cshtml` 文件的内容

接下来，向 `Home` 控制器添加一个使用新视图的操作方法，如清单 21-12 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;

namespace WebApp.Controllers {
    public class HomeController : Controller {
        private DataContext context;

        public HomeController(DataContext ctx) {
            context = ctx;
        }

        public async Task Index(long id = 1) {
            Product? prod = await context.Products.FindAsync(id);
            if (prod?.CategoryId == 1) {
                return View("Watersports", prod);
            } else {
                return View(prod);
            }
        }

        public IActionResult Common() {
            return View();
        }
    }
}
```

**清单 21-12** 在 `Controllers` 文件夹的 `HomeController.cs` 文件中添加一个操作

新的操作方法依赖于将方法名称用作视图名称的约定。当视图不需要向用户显示任何数据时，可以不带参数调用 `View` 方法。接下来，通过在 `Controllers` 文件夹中添加一个名为 `SecondController.cs` 的类文件来创建一个新的控制器，其代码如清单 21-13 所示。

```csharp
using Microsoft.AspNetCore.Mvc;

namespace WebApp.Controllers {
    public class SecondController : Controller {
        public IActionResult Index() {
            return View("Common");
        }
    }
}
```

**清单 21-13** `Controllers` 文件夹中 `SecondController.cs` 文件的内容

新控制器定义了一个名为 `Index` 的单一操作，它调用 `View` 方法来选择 `Common` 视图。等待应用程序构建完成，然后导航到 `http://localhost:5000/home/common` 和 `http://localhost:5000/second`，这两个 URL 都将渲染 `Common` 视图，产生如图 21-7 所示的响应。

![](img/338050_9_En_21_Fig7_HTML.jpg)

**图 21-7** 使用共享视图

### 指定视图位置

Razor 视图引擎会优先查找特定于控制器的视图，然后才查找共享视图。您可以通过指定视图文件的完整路径来更改此行为，这在您想要选择一个共享视图时非常有用，因为如果存在同名的特定于控制器的视图，该共享视图通常会被忽略。

```csharp
...
public IActionResult Index() {
    return View("/Views/Shared/Common.cshtml");
}
...
```

指定视图时，必须指定相对于项目文件夹的路径，并以 `/` 字符开头。请注意，需要使用文件的完整名称，包括文件扩展名。这是一种应谨慎使用的技术，因为它会创建对特定文件的依赖，而不是允许视图引擎选择文件。

## 使用 Razor 视图

Razor 视图包含 HTML 元素和 C# 表达式。表达式与 HTML 元素混合在一起，并使用 `@` 字符表示，如下所示：

```html
...
Name@Model?.Name
...
```

当使用视图生成响应时，会对表达式进行求值，并将结果包含在发送给客户端的内容中。此表达式获取由操作方法提供的 `Product` 视图模型对象的名称，并产生如下输出：

```html
...
NameCorner Flags
...
```

这种转换看似神奇，但 Razor 比它最初看起来要简单。Razor 视图被转换为继承自 `RazorPage` 类的 C# 类，然后像任何其他 C# 类一样被编译。

### 查看 Razor 视图的编译输出

默认情况下，Razor 视图直接编译到 DLL 中，并且在构建过程中生成的 C# 类不会写入磁盘。您可以通过将以下设置添加到 `WebApp.csproj` 文件中来查看生成的类。在 Visual Studio 中，可以通过在解决方案资源管理器中右键单击 WebApp 项，然后从弹出菜单中选择“编辑项目文件”来访问该文件：

```xml
...
<PropertyGroup>
    <RazorCompileOnBuild>true</RazorCompileOnBuild>
</PropertyGroup>
...
```

保存项目文件，并使用 `dotnet build` 命令构建项目。从 Razor 视图生成的 C# 文件将写入 `obj/Debug/net6.0/generated` 文件夹。

例如，清单 21-10 中的视图将被转换为如下所示的类：

```csharp
namespace AspNetCoreGeneratedDocument {
    using System;
    using System.Collections.Generic;
    using System.Linq;
    using System.Threading.Tasks;
    using Microsoft.AspNetCore.Mvc;
    using Microsoft.AspNetCore.Mvc.Rendering;
    using Microsoft.AspNetCore.Mvc.ViewFeatures;

    internal sealed class Views_Home_Watersports : RazorPage {
        public async override Task ExecuteAsync() {
            WriteLiteral("\r\n\r\n");
            WriteLiteral("\r\n\r\n");
            HeadTagHelper = CreateTagHelper();
            __tagHelperExecutionContext.Add(HeadTagHelper);
            Write(__tagHelperExecutionContext.Output);
            WriteLiteral("\r\n");
            __tagHelperExecutionContext = __tagHelperScopeManager.Begin("body",
                TagMode.StartTagAndEndTag, "76ad69...", async() => {
                    WriteLiteral("Watersports\r\n\r\n\r\n\r\n ");
                    WriteLiteral("Name");
                    Write(Model?.Name);
                    WriteLiteral("\r\nPrice");
                    Write(Model?.Price.ToString("c"));
                    WriteLiteral("\r\nCategory ID");
                    Write(Model?.CategoryId);
                    WriteLiteral("\r\n\r\n\r\n\r\n");
                });
            BodyTagHelper = CreateTagHelper();
            __tagHelperExecutionContext.Add(BodyTagHelper);
            Write(__tagHelperExecutionContext.Output);
            WriteLiteral("\r\n\r\n");
        }
    }
}
```

## 缓存响应

来自视图的响应可以通过将`ResponseCache`属性应用于操作方法（或控制器类，这将缓存所有操作方法的响应）来进行缓存。有关如何启用响应缓存的详细信息，请参见第 17 章。

视图中的表达式会被转换为对`Write`方法的调用，该方法对表达式的结果进行编码，以便能够安全地包含在 HTML 文档中。`WriteLiteral`方法用于处理视图中不需要进一步编码的静态 HTML 区域。结果会生成类似`CSHTML`文件中的片段：

```
...
Name@Model?.Name
...
```

这会被转换为`ExecuteAsync`方法中的一系列 C#语句：

```
...
WriteLiteral("Name");
Write(Model?.Name);
WriteLiteral("");
...
```

当调用`ExecuteAsync`方法时，响应由静态 HTML 和视图中包含的表达式混合生成。表达式求值的结果被写入响应，生成类似如下的 HTML：

```
...
NameKayak
...
```

除了从`RazorPage<T>`类继承的属性和方法外，生成的视图类还定义了表 21-4 中描述的属性，其中一些用于后续章节介绍的功能。

### 表 21-4 额外的视图类属性

| 名称 | 描述 |
| --- | --- |
| `Component` | 此属性返回一个用于处理视图组件的辅助对象，通过第 25 章描述的`vc`标签助手访问。 |
| `Html` | 此属性返回`IHtmlHelper`接口的一个实现。此属性用于管理 HTML 编码，如第 22 章所述。 |
| `Json` | 此属性返回`IJsonHelper`接口的一个实现，用于将数据编码为 JSON，如第 22 章所述。 |
| `ModelExpressionProvider` | 此属性提供对从模型中选择属性的表达式的访问，通过标签助手使用，详见第 25 章至第 27 章。 |
| `Url` | 此属性返回一个用于处理 URL 的辅助对象，如第 26 章所述。 |

## 设置视图模型类型

`Watersports.cshtml`文件生成的类派生自`RazorPage<T>`，但 Razor 不知道操作方法将为视图模型使用什么类型，因此它选择了`dynamic`作为泛型类型参数。这意味着`@Model`表达式可以与任何属性或方法名称一起使用，这些名称在生成响应时在运行时进行求值。为了演示使用不存在的成员时会发生什么，请将清单 21-14 所示的内容添加到`Watersports.cshtml`文件中。

```
@{
    ViewData["Title"] = "Watersports";
}

<h2>Watersports</h2>

<p>Name: @Model?.Name</p>
<p>Price: @Model?.Price.ToString("c")</p>
<p>Category ID: @Model?.CategoryId</p>
<p>Tax Rate: @Model?.TaxRate</p>
```

清单 21-14 在 Views/Home 文件夹的 Watersports.cshtml 文件中添加内容

使用浏览器请求`http://localhost:5000`，您将看到图 21-8 所示的异常。您可能需要启动 ASP.NET Core 才能看到此错误，因为`dotnet watch`命令在无法加载编译后的视图时可能会混淆。

![图 21-8 在视图表达式中使用不存在的属性](img/338050_9_En_21_Fig8_HTML.jpg)

为了在开发期间检查表达式，可以使用`model`关键字指定`Model`对象的类型，如清单 21-15 所示。

**提示**

很容易混淆这两个术语。`Model`（大写`M`）用于在表达式中访问由操作方法提供的视图模型对象，而`model`（小写`m`）用于指定视图模型的类型。

```
@model WebApp.Models.Product

@{
    ViewData["Title"] = "Watersports";
}

<h2>Watersports</h2>

<p>Name: @Model?.Name</p>
<p>Price: @Model?.Price.ToString("c")</p>
<p>Category ID: @Model?.CategoryId</p>
<p>Tax Rate: @Model?.TaxRate</p>
```

清单 21-15 在 Views/Home 文件夹的 Watersports.cshtml 文件中声明模型类型

几秒钟后，编辑器中将出现错误警告，因为 Visual Studio 或 Visual Studio Code 会在后台检查视图，如图 21-9 所示。当使用`dotnet watch`命令时，浏览器中会显示错误，也如图 21-9 所示。如果您构建项目或使用`dotnet build`或`dotnet run`命令，编译器也会报告错误。

![图 21-9 视图文件中的错误警告](img/338050_9_En_21_Fig9_HTML.jpg)

当生成视图的 C#类时，视图模型类型被用作基类的泛型类型参数，如下所示：

```
...
internal sealed class Views_Home_Watersports : RazorPage<Product> {
...
}
```

指定视图模型类型允许 Visual Studio 和 Visual Studio Code 在您编辑视图时提示属性名称和方法名称。将不存在的属性替换为清单 21-16 中所示的属性。

```
@model WebApp.Models.Product

@{
    ViewData["Title"] = "Watersports";
}

<h2>Watersports</h2>

<p>Name: @Model?.Name</p>
<p>Price: @Model?.Price.ToString("c")</p>
<p>Category ID: @Model?.CategoryId</p>
<p>Supplier ID: @Model?.SupplierId</p>
```

清单 21-16 在 Views/Home 文件夹的 Watersports.cshtml 文件中替换属性

当您输入时，编辑器会提示视图模型类定义的可能的成员名称，如图 21-10 所示。此图显示的是 Visual Studio 代码编辑器，但 Visual Studio Code 具有类似的功能。

![图 21-10 使用视图模型类型时的编辑器建议](img/338050_9_En_21_Fig10_HTML.jpg)

## 使用视图导入文件

当我在`Watersports.cshtml`文件开头声明视图模型对象时，我必须包含包含该类的命名空间，如下所示：

```
@using WebApp.Models
@model Product

@{
    ViewData["Title"] = "Watersports";
}

<h2>Watersports</h2>

<p>Name: @Model?.Name</p>
<p>Price: @Model?.Price.ToString("c")</p>
<p>Category ID: @Model?.CategoryId</p>
<p>Supplier ID: @Model?.SupplierId</p>
```

# 理解 Razor 语法

默认情况下，Razor 视图中引用的所有类型都必须使用命名空间限定。当唯一的类型引用是模型对象时，这没什么大不了的，但在编写更复杂的 Razor 表达式（例如我将在本章后面描述的表达式）时，这会使视图更难阅读。您可以通过向项目添加一个*视图导入*文件来指定一组应搜索类型的命名空间。视图导入文件放置在`Views`文件夹中，并命名为`_ViewImports.cshtml`。

**注意**

`Views`文件夹中名称以下划线（`_`字符）开头的文件不会返回给用户，这允许文件名区分您想要渲染的视图和支持它们的文件。视图导入文件和布局（我将在稍后描述）都以下划线为前缀。

如果您使用的是 Visual Studio，请在解决方案资源管理器中右键单击`Views`文件夹，从弹出菜单中选择“添加” ➤ “新建项”，然后从 ASP.NET Core 类别中选择“Razor 视图导入”模板，如图 21-11 所示。

![图 21-11 创建视图导入文件](img/338050_9_En_21_Fig11_HTML.jpg)

Visual Studio 会自动将文件名设置为`_ViewImports.cshtml`，单击“添加”按钮将创建该文件，该文件将是空的。如果您使用的是 Visual Studio Code，只需选择`Views`文件夹并添加一个名为`_ViewImports.cshtml`的新文件。无论您使用哪个编辑器，请添加清单 21-17 中所示的表达式。

```
@using WebApp.Models
```

清单 21-17 `Views` 文件夹中 `_ViewImports.cshtml` 文件的内容

## 应在 Razor 视图中搜索类时使用的命名空间

应在 Razor 视图中搜索类时使用的命名空间，通过 `@using` 表达式后跟命名空间来指定。在清单 21-17 中，我为 `WebApp.Models` 命名空间添加了一个条目，该命名空间包含 `Watersports.cshtml` 视图中使用的视图模型类。

现在该命名空间已包含在视图导入文件中，我可以从视图中移除该命名空间，如清单 21-18 所示。

> **提示**
> 你也可以将 `@using` 表达式添加到单个视图文件中，这样可以在单个视图中无需命名空间即可使用类型。

```
@model Product

Watersports

Name@Model?.Name

Price@Model?.Price.ToString("c")

Category ID@Model?.CategoryId

Supplier ID@Model?.SupplierId
```

清单 21-18 简化 `Views/Home` 文件夹中 `Watersports.cshtml` 文件中的模型类型

保存视图文件，并使用浏览器请求 `http://localhost:5000`，你将看到如图 21-12 所示的响应。

![图 21-12 使用视图导入文件](img/338050_9_En_21_Fig12_HTML.jpg)

## 理解指令

指令是向 Razor 视图引擎发出指令的表达式。例如，`@model` 表达式是一个指令，它告诉视图引擎为视图模型使用特定类型；而 `@using` 指令则告诉视图引擎导入一个命名空间。表 21-5 描述了最有用的 Razor 指令。

**表 21-5 有用的 Razor 指令**

| 名称 | 描述 |
| --- | --- |
| `@model` | 该指令指定视图模型的类型。 |
| `@using` | 该指令导入一个命名空间。 |
| `@page` | 该指令表示一个 Razor 页面，在第 23 章中描述。 |
| `@section` | 该指令表示一个布局节，在第 22 章中描述。 |
| `@addTagHelper` | 该指令向视图添加标记帮助器，在第 25 章中描述。 |
| `@namespace` | 该指令设置从视图生成的 C# 类的命名空间。 |
| `@functions` | 该指令向从视图生成的 C# 类添加 C# 属性和方法，常用于 Razor 页面，在第 23 章中描述。 |
| `@attribute` | 该指令向从视图生成的 C# 类添加一个特性。我在第 38 章中使用此功能应用授权限制。 |
| `@implements` | 该指令声明从视图生成的 C# 类实现一个接口。此功能在第 36 章中演示。 |
| `@inherits` | 该指令设置从视图生成的 C# 类的基类。此功能在第 36 章中演示。 |
| `@inject` | 该指令通过依赖注入为视图提供对服务的直接访问。此功能在第 23 章中演示。 |

## 理解内容表达式

Razor 内容表达式生成包含在视图输出中的内容。表 21-6 描述了最有用的内容表达式，这些表达式将在后续章节中演示。

**表 21-6 有用的 Razor 内容表达式**

| 名称 | 描述 |
| --- | --- |
| `@<expression>` | 这是基本的 Razor 表达式，会被求值，其结果插入到响应中。 |
| `@if` | 该表达式用于根据表达式的结果选择内容区域。示例请参见“使用条件表达式”部分。 |
| `@switch` | 该表达式用于根据表达式的结果选择内容区域。示例请参见“使用条件表达式”部分。 |
| `@foreach` | 该表达式为序列中的每个元素生成相同的内容区域。示例请参见“枚举序列”部分。 |
| `@{ ... }` | 该表达式定义一个代码块。示例请参见“使用 Razor 代码块”部分。 |
| `@:` | 该表达式表示一段未包含在 HTML 元素中的内容。示例请参见“使用条件表达式”部分。 |
| `@try` | 该表达式用于捕获异常。 |
| `@await` | 该表达式用于执行异步操作，其结果插入到响应中。示例请参见第 24 章。 |

## 设置元素内容

最简单的表达式被求值以产生单个值，该值用作发送给客户端的响应中 HTML 元素的内容。最常见的表达式类型是从视图模型对象中插入一个值，例如 `Watersports.cshtml` 视图文件中的这些表达式：

```
...

Name@Model?.Name

Price@Model?.Price.ToString("c")

...
```

如这些示例所示，这种类型的表达式可以读取属性值或调用方法。视图可以包含更复杂的表达式，但这些表达式需要用括号括起来，以便 Razor 编译器能够区分代码和静态内容，如清单 21-19 所示。

### 理解视图中空条件运算符的使用

当使用 `@Model` 表达式时，需要使用空条件运算符（`?` 运算符）来防范空模型值，如下所示：

```
...

Name@Model?.Name

...
```

但是当使用 `@model` 定义模型类型时，需要非空类型，如下所示：

```
...

@model Product

...
```

实际上，如果你在 `@model` 表达式中指定了可为空的引用类型，编译器会报告警告。这并非表面看起来的一致，它反映了 Razor 在后台的工作方式。生成的 C# 视图类所派生的 `RazorPage<T>` 类，定义了视图中使用的 `Model` 属性，如表 21-3 所述。`RazorPage<T>.Model` 属性的定义如下：

```
...

public T? Model => ViewData == null ? default(T) : ViewData.Model;

...
```

这意味着，即使在 `@model` 表达式中使用了非空类型 `Product`，在 `@Model` 表达式中使用的 `Model` 属性的类型仍然是可为空的 `Product?` 类型，正因如此，在视图表达式中需要使用空条件运算符。

```
@model Product

Watersports

Name@Model?.Name

Price@Model?.Price.ToString("c")

Tax@Model?.Price * 0.2m

Tax@(Model?.Price * 0.2m)
```

清单 21-19 在 `Views/Home` 文件夹的 `Watersports.cshtml` 文件中添加表达式

使用浏览器请求 `http://localhost:5000`；响应如图 21-13 所示，说明了括号的重要性。

![图 21-13 带括号和不带括号的表达式](img/338050_9_En_21_Fig13_HTML.jpg)

Razor 视图编译器保守地匹配表达式，并假设第一个表达式中的星号和数值是静态内容。通过为第二个表达式添加括号可以避免此问题。

## 设置属性值

可以使用表达式来设置元素属性的值，如清单 21-20 所示。

```
@model Product

Watersports
```

# 清单 21-20
## 在 `Views/Home` 文件夹的 `Watersports.cshtml` 文件中设置属性

```
Name@Model?.Name

Price@Model?.Price.ToString("c")

Tax@Model?.Price * 0.2m

Tax@(Model?.Price * 0.2m)
```

我使用 Razor 表达式为 `table` 元素上的 `data` 属性设置了值。

**提示**

数据属性（即名称以 `data-` 为前缀的属性）多年来一直是一种非正式创建自定义属性的方式，并作为 HTML5 的一部分被纳入正式标准。它们最常用于让 JavaScript 代码能够定位特定元素，或者让 CSS 样式能够更精确地应用。

如果你请求 `http://localhost:5000` 并查看发送到浏览器的 HTML 源代码，你会看到 Razor 已经设置了该属性的值，如下所示：

```
...

<tr><td>Name</td><td>Kayak</td></tr>

<tr><td>Price</td><td>$275.00</td></tr>

<tr><td>Tax</td><td>275.00 * 0.2m</td></tr>

<tr><td>Tax</td><td>55.000</td></tr>

...
```

## 使用条件表达式

Razor 支持条件表达式，这意味着可以根据视图模型定制输出。这项技术是 Razor 的核心，它允许你从易于阅读和维护的视图中创建复杂且灵活的响应。在清单 21-21 中，我在 `Watersports` 视图中添加了一个条件语句。

```
@model Product

<h2>Watersports</h2>

@if (Model?.Price > 200) {

    <tr><td>Name</td><td>Luxury @Model?.Name</td></tr>

} else {

    <tr><td>Name</td><td>Basic @Model?.Name</td></tr>

}

<tr><td>Price</td><td>@Model?.Price.ToString("c")</td></tr>

<tr><td>Tax</td><td>@Model?.Price * 0.2m</td></tr>

<tr><td>Tax</td><td>@(Model?.Price * 0.2m)</td></tr>
```

### 清单 21-21
### 在 `Views/Home` 文件夹的 `Watersports.cshtml` 文件中使用 If 表达式

`@` 字符后跟 `if` 关键字和一个将在运行时计算的条件。`if` 表达式支持可选的 `else` 和 `elseif` 子句，并以右花括号（`}` 字符）结束。如果条件满足，则 `if` 子句中的内容会被插入到响应中；否则，使用 `else` 子句中的内容。

请注意，在条件中访问 `Model` 属性时不需要 `@` 前缀。

```
...

@if (Model?.Price > 200) {

...
```

但在 `if` 和 `else` 子句内部需要 `@` 前缀，如下所示：

```
...

<tr><td>Name</td><td>Luxury @Model?.Name</td></tr>

...
```

要查看条件语句的效果，请使用浏览器请求 `http://localhost:5000/home/index/1` 和 `http://localhost:5000/home/index/2`。条件语句会为这些 URL 生成不同的 HTML 元素，如图 21-14 所示。

![](img/338050_9_En_21_Fig14_HTML.jpg)

**图 21-14** 使用条件语句

Razor 也支持 `@switch` 表达式，这可能是处理多个条件的一种更简洁的方式，如清单 21-22 所示。

```
@model Product

<h2>Watersports</h2>

@switch (Model?.Name) {

    case "Kayak":

        <tr><td>Name</td><td>Small Boat</td></tr>

        break;

    case "Lifejacket":

        <tr><td>Name</td><td>Flotation Aid</td></tr>

        break;

    default:

        <tr><td>Name</td><td>@Model?.Name</td></tr>

        break;

}

<tr><td>Price</td><td>@Model?.Price.ToString("c")</td></tr>

<tr><td>Tax</td><td>@Model?.Price * 0.2m</td></tr>

<tr><td>Tax</td><td>@(Model?.Price * 0.2m)</td></tr>
```

### 清单 21-22
### 在 `Views/Home` 文件夹的 `Watersports.cshtml` 文件中使用 Switch 表达式

条件表达式可能导致相同的内容块在每个结果子句中重复。例如，在 `switch` 表达式中，每个 `case` 子句仅在 `td` 元素的内容上有所不同，而 `tr` 和 `th` 元素保持不变。为了消除这种重复，可以在元素内部使用条件表达式，如清单 21-23 所示。

```
@model Product

<h2>Watersports</h2>

<table>

    <tr>

        <th>Name</th>

        <td>

            @switch (Model?.Name) {

                case "Kayak":

                    @:Small Boat

                    break;

                case "Lifejacket":

                    @:Flotation Aid

                    break;

                default:

                    @Model?.Name

                    break;

            }

        </td>

    </tr>

    <tr><td>Price</td><td>@Model?.Price.ToString("c")</td></tr>

    <tr><td>Tax</td><td>@Model?.Price * 0.2m</td></tr>

    <tr><td>Tax</td><td>@(Model?.Price * 0.2m)</td></tr>

</table>
```

### 清单 21-23
### 在 `Views/Home` 文件夹的 `Watersports.cshtml` 文件中设置内容

Razor 编译器需要帮助处理未包含在 HTML 元素中的字面值，这需要 `@:` 前缀，如下所示：

```
...

@:Small Boat

...
```

编译器能够处理 HTML 元素，因为它能检测到开始标签，但对于文本内容则需要这种额外的帮助。要查看 `switch` 语句的效果，请使用 Web 浏览器请求 `http://localhost:5000/home/index/2`，这将产生如图 21-15 所示的响应。

![](img/338050_9_En_21_Fig15_HTML.jpg)

**图 21-15** 使用带有字面内容的 switch 表达式

## 枚举序列

Razor 的 `@foreach` 表达式为数组或集合中的每个对象生成内容，这是处理数据时的常见需求。清单 21-24 向 `Home` 控制器添加了一个生成对象序列的动作方法。

```
using Microsoft.AspNetCore.Mvc;

using WebApp.Models;

namespace WebApp.Controllers {

    public class HomeController : Controller {

        private DataContext context;

        public HomeController(DataContext ctx) {

            context = ctx;

        }

        public async Task<IActionResult> Index(long id = 1) {
```

# 21. Razor 视图

## 清单 21-24
### 在 `Controllers` 文件夹的 `HomeController.cs` 文件中添加一个动作

新的动作名为 `List`，它为视图提供了从 Entity Framework Core 数据上下文中获取的 `Product` 对象序列。在 `Views/Home` 文件夹中添加一个名为 `List.cshtml` 的 Razor 视图文件，并添加清单 21-25 所示的内容。

```csharp
Product? prod = await context.Products.FindAsync(id);

if (prod?.CategoryId == 1) {
    return View("Watersports", prod);
} else {
    return View(prod);
}

}

public IActionResult Common() {
    return View();
}

public IActionResult List() {
    return View(context.Products);
}

}

}
```

## 清单 21-25
### `Views/Home` 文件夹中 `List.cshtml` 文件的内容

```razor
@model IEnumerable<Product>

<h2>Products</h2>

<table>
    <tr><th>Name</th><th>Price</th></tr>
    @foreach (Product p in Model ?? Enumerable.Empty<Product>()) {
        <tr><td>@p.Name</td><td>@p.Price</td></tr>
    }
</table>
```

`foreach` 表达式遵循与 C# `foreach` 语句相同的格式，我使用了 `??` 运算符在模型为 `null` 时回退到一个空集合。在示例中，变量 `p` 被赋值为动作方法提供的序列中的每个对象。表达式中的内容会为每个对象重复，并在其包含的表达式求值后插入到响应中。在这个例子中，`foreach` 表达式中的内容生成了一行表格，其中的单元格包含它们自己的表达式。

```razor
...
<tr><td>@p.Name</td><td>@p.Price</td></tr>
...
```

重启 ASP.NET Core，以便新的动作方法可用，并使用浏览器请求 `http://localhost:5000/home/list`，这将产生如图 21-16 所示的结果，展示了 `foreach` 表达式如何填充表格主体。

![图 21-16 使用 foreach 表达式](img/338050_9_En_21_Fig16_HTML.jpg)

**图 21-16** 使用 `foreach` 表达式

## 使用 Razor 代码块

代码块是不生成内容的 C# 内容区域，但对于执行支持表达式的任务可能很有用。清单 21-26 添加了一个计算平均值的代码块。

> **提示**
> 代码块最常见的用途是选择布局，这将在第 22 章中描述。

```razor
@model IEnumerable<Product>

@{
    decimal average = Model?.Average(p => p.Price) ?? 0;
}

<h2>Products</h2>

<table>
    <tr><th>Name</th><th>Price</th></tr>
    @foreach (Product p in Model ?? Enumerable.Empty<Product>()) {
        <tr>
            <td>@p.Name</td>
            <td>@p.Price</td>
            <td>@((p.Price / average * 100).ToString("F1"))% of average</td>
        </tr>
    }
</table>
```

## 清单 21-26
### 在 `Views/Home` 文件夹的 `List.cshtml` 文件中使用代码块

代码块由 `@{` 和 `}` 表示，其中包含标准的 C# 语句。清单 21-26 中的代码块使用 LINQ 计算一个值，该值被赋给一个名为 `average` 的变量，并在一个表达式中用于设置表格单元格的内容，从而避免为视图模型序列中的每个对象重复计算平均值。使用浏览器请求 `http://localhost:5000/home/list`，您将看到如图 21-17 所示的响应。

![图 21-17 使用代码块](img/338050_9_En_21_Fig17_HTML.jpg)

**图 21-17** 使用代码块

> **注意**
> 如果代码块包含的语句超过几条，可能会变得难以管理。对于更复杂的任务，请考虑使用第 22 章中描述的视图包（`ViewBag`），或向控制器添加一个非操作方法。

## 总结

在本章中，我介绍了 Razor 视图，它用于从操作方法创建 HTML 响应。我解释了视图是如何定义的，它们是如何被转换为 C# 类的，以及它们包含的表达式如何用于生成动态内容。在下一章中，我将继续描述如何将控制器与视图一起使用。

# 22. 将控制器与视图一起使用，第二部分

在本章中，我将介绍 Razor 视图提供的更多功能。我将向您展示如何使用视图包（`ViewBag`）向视图传递额外数据，以及如何使用布局和布局部分来减少重复。我还将解释表达式结果的编码方式以及如何禁用编码过程。表 22-1 总结了本章内容。

**表 22-1** 章节总结

| 问题 | 解决方案 | 清单 |
| :--- | :--- | :--- |
| 向视图提供非结构化数据 | 使用视图包（`ViewBag`） | 5, 6 |
| 向视图提供临时数据 | 使用临时数据（`TempData`） | 7, 8 |
| 在多个视图中使用相同内容 | 使用布局（`Layout`） | 9–12, 15–18 |
| 为视图选择默认布局 | 使用视图启动文件（`_ViewStart.cshtml`） | 13, 14 |
| 交错放置独特和通用内容 | 使用布局部分（`Section`） | 19–24 |
| 创建可重用的内容片段 | 使用分部视图（`PartialView`） | 25–29 |
| 使用 Razor 表达式将 HTML 插入响应 | 对 HTML 进行编码 | 30–32 |
| 在视图中包含 JSON | 使用 JSON 编码器 | 33 |

## 本章准备

本章使用第 21 章中的 `WebApp` 项目。为准备本章，请将 `HomeController.cs` 文件的内容替换为清单 22-1 所示的代码。

> **提示**
> 您可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;

namespace WebApp.Controllers {
    public class HomeController : Controller {
        private DataContext context;

        public HomeController(DataContext ctx) {
            context = ctx;
        }

        public async Task Index(long id = 1) {
            return View(await context.Products.FindAsync(id));
        }

        public IActionResult List() {
            return View(context.Products);
        }
    }
}
```

**清单 22-1** `Controllers` 文件夹中 `HomeController.cs` 文件的内容

本章使用的功能之一需要会话功能，该功能在第 16 章中已描述。要启用会话，请将清单 22-2 所示的语句添加到 `Program.cs` 文件中。

```csharp
using Microsoft.EntityFrameworkCore;
using WebApp.Models;
```

```markdown
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<DataContext>(opts => {
    opts.UseSqlServer(builder.Configuration["ConnectionStrings:ProductConnection"]);
    opts.EnableSensitiveDataLogging(true);
});

builder.Services.AddControllersWithViews();
builder.Services.AddDistributedMemoryCache();
builder.Services.AddSession(options => {
    options.Cookie.IsEssential = true;
});

var app = builder.Build();

app.UseStaticFiles();
app.UseSession();
app.MapControllers();
app.MapDefaultControllerRoute();

var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService<DataContext>();
SeedData.SeedDatabase(context);

app.Run();
```

**清单 22-2** 在`WebApp`文件夹中的`Program.cs`文件中启用会话

## 删除数据库

打开一个新的 PowerShell 命令提示符，导航到包含`WebApp.csproj`文件的文件夹，并运行清单 22-3 所示的命令来删除数据库。

```shell
dotnet ef database drop --force
```

**清单 22-3** 删除数据库

## 运行示例应用程序

删除数据库后，使用 PowerShell 命令提示符运行清单 22-4 所示的命令。

```shell
dotnet watch
```

**清单 22-4** 运行示例应用程序

数据库将在应用程序启动时作为种子数据填充。一旦 ASP.NET Core 运行起来，使用 Web 浏览器请求`http://localhost:5000`，将产生如图 22-1 所示的响应。

![Figure 22-1](img/338050_9_En_22_Fig1_HTML.jpg)

**图 22-1** 运行示例应用程序

如第 21 章所述，`dotnet watch`命令在处理视图时非常有用，但当您做出一个无法在不重启 ASP.NET Core 的情况下处理的更改时，您将在命令提示符下看到如下消息：

```
watch : Unable to apply hot reload because of a rude edit.
watch : Do you want to restart your app - Yes (y) / No (n) / Always (a) / Never (v)?
```

出现此问题的时机取决于您选择的编辑器，但当这种情况发生时，请选择`Always`选项，以便在无法执行重新加载时始终重启应用程序。

## 使用视图包（View Bag）

操作方法通过视图模型向视图提供要显示的数据，但有时需要额外的信息。操作方法可以使用*视图包*向视图提供额外数据，如清单 22-5 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;
using Microsoft.EntityFrameworkCore;

namespace WebApp.Controllers {
    public class HomeController : Controller {
        private DataContext context;
        public HomeController(DataContext ctx) {
            context = ctx;
        }
        public async Task Index(long id = 1) {
            ViewBag.AveragePrice =
                await context.Products.AverageAsync(p => p.Price);
            return View(await context.Products.FindAsync(id));
        }
        public IActionResult List() {
            return View(context.Products);
        }
    }
}
```

**清单 22-5** 在`Controllers`文件夹中的`HomeController.cs`文件中使用视图包

`ViewBag`属性继承自`Controller`基类，并返回一个`dynamic`对象。这允许操作方法仅通过为它们赋值来创建新属性，如清单所示。操作方法为`ViewBag`属性赋的值，可以通过一个同样名为`ViewBag`的属性在视图中使用，如清单 22-6 所示。

```html
@model Product
@{ Layout = "_Layout"; }
<div class="m-2">
    <h6 class="bg-info text-white p-2">Product Table</h6>
    <table class="table table-sm table-bordered table-striped">
        <tr><th>Name</th><td>@Model?.Name</td></tr>
        <tr><th>Price</th>
            <td>
                @Model?.Price.ToString("c")
                (@(((Model?.Price / ViewBag.AveragePrice)
                    * 100).ToString("F2"))% of average price)
            </td>
        </tr>
        <tr><th>Category ID</th><td>@Model?.CategoryId</td></tr>
    </table>
</div>
```

**清单 22-6** 在`Views/Home`文件夹中的`Index.cshtml`文件中使用视图包

`ViewBag`属性将对象从操作传递到视图，同时传递视图模型对象。在代码清单中，操作方法查询数据库中`Product.Price`属性的平均值，并将其赋值给名为`AveragePrice`的视图包属性，视图在表达式中使用该属性。使用浏览器请求`http://localhost:5000`，将产生如图 22-2 所示的响应。

![图 22-2 使用视图包](img/338050_9_En_22_Fig2_HTML.jpg)

**何时使用视图包**

视图包最适合用于向视图提供少量补充数据，而无需为每个操作方法创建新的视图模型类。视图包的问题在于编译器无法检查动态对象上属性的使用情况，这与不使用`@model`表达式的视图类似。很难判断何时应该使用新的视图模型类，我的经验法则是：当多个操作使用相同的视图模型属性，或者当操作方法向视图包添加超过两到三个属性时，就创建一个新的视图模型类。

## 使用临时数据

临时数据功能允许控制器在一次请求到另一次请求之间保留数据，这在执行重定向时非常有用。临时数据使用 cookie 存储，除非启用了会话状态，此时它会作为会话数据存储。与会话数据不同，临时数据值在读取时会被标记为删除，并在请求处理完成后被移除。

在`WebApp/Controllers`文件夹中添加一个名为`CubedController.cs`的类文件，并使用它来定义清单 22-7 所示的控制器。

```csharp
using Microsoft.AspNetCore.Mvc;

namespace WebApp.Controllers {
    public class CubedController: Controller {
        public IActionResult Index() {
            return View("Cubed");
        }
        public IActionResult Cube(double num) {
            TempData["value"] = num.ToString();
            TempData["result"] = Math.Pow(num, 3).ToString();
```

# 使用布局

示例应用程序中的视图包含重复的元素，这些元素处理 HTML 文档的设置、定义`head`部分、加载 Bootstrap CSS 文件等。Razor 支持*布局*，它将公共内容整合到一个文件中，任何视图都可以使用该文件。

布局通常存储在`Views/Shared`文件夹中，因为它们通常被多个控制器的操作方法使用。如果你使用的是 Visual Studio，请右键单击`Views/Shared`文件夹，从弹出菜单中选择“添加”>“新建项”，然后选择“Razor 布局”模板，如图 22-4 所示。确保文件名为`_Layout.cshtml`，然后单击“添加”按钮创建新文件。将 Visual Studio 添加到文件中的内容替换为清单 22-9 所示的元素。

![图 22-4 创建布局](img/338050_9_En_22_Fig4_HTML.jpg)

如果你使用的是 Visual Studio Code，请在`Views/Shared`文件夹中创建一个名为`_Layout.cshtml`的文件，并添加清单 22-9 所示的内容。

```html
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <link rel="stylesheet" href="/lib/bootstrap/dist/css/bootstrap.min.css" />
</head>
<body>
    <div class="container mt-3">
        @RenderBody()
    </div>
</body>
</html>
```

布局包含多个视图将使用的公共内容。每个视图独有的内容通过调用`RenderBody`方法插入到响应中，该方法由`RazorPage<T>`类继承，如第 21 章所述。使用布局的视图可以只关注其独特的内容，如清单 22-10 所示。

```html
@model Product
@{
    Layout = "_Layout";
}
<div class="container mt-3">
    <h2>@Model?.Name</h2>
    <table class="table table-sm table-bordered table-striped">
        <tr><th>Name</th><td>@Model?.Name</td></tr>
        <tr><th>Price</th><td>@Model?.Price.ToString("c")</td></tr>
        <tr><th>Average Price</th><td>@ViewBag.AveragePrice</td></tr>
        <tr><th>% of Average</th><td>@(((Model?.Price / ViewBag.AveragePrice) * 100).ToString("F2"))% of average price</td></tr>
    </table>
</div>
```

### 清单 22-10 在 `Views/Home` 文件夹的 `Index.cshtml` 文件中使用布局

通过添加一个由 `@{` 和 `}` 字符表示的代码块来选择布局，该代码块设置从 `RazorPage<T>` 类继承的 `Layout` 属性。在本例中，`Layout` 属性被设置为布局文件的名称。与普通视图一样，布局的指定不带路径或文件扩展名，Razor 引擎将在 `/Views/[controller]` 和 `/Views/Shared` 文件夹中搜索以找到匹配的文件。使用浏览器请求 `http://localhost:5000`，您将看到如图 22-5 所示的响应。

---

`Cubed`控制器定义了一个`Index`方法，该方法选择名为`Cubed`的视图。还有一个`Cube`操作，它依赖模型绑定过程从请求中获取其`num`参数的值（该过程在第 28 章中详细描述）。`Cubed`操作方法执行计算，并使用`TempData`属性存储`num`值和计算结果，该属性返回一个用于存储键值对的字典。由于临时数据功能构建在会话功能之上，因此只能存储可以序列化为字符串的值，这就是为什么我在清单 22-7 中将两个 double 值都转换为字符串的原因。一旦值作为临时数据存储，`Cube`方法就会执行重定向到`Index`方法。为了给控制器提供视图，请在`WebApp/Views/Shared`文件夹中添加一个名为`Cubed.cshtml`的 Razor 视图文件，其内容如清单 22-8 所示。

```html
@{
    Layout = null;
}
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Cubed</title>
    <link rel="stylesheet" href="/lib/bootstrap/dist/css/bootstrap.min.css" />
</head>
<body>
    <form method="post" action="/Cubed/Cube">
        <div class="form-group">
            <label for="num">Value:</label>
            <input class="form-control" id="num" name="num" />
        </div>
        <button type="submit" class="btn btn-primary">Submit</button>
    </form>
    @if (TempData["result"] != null) {
        <div class="alert alert-info mt-2">
            The cube of @TempData["value"] is @TempData["result"]
        </div>
    }
</body>
</html>
```

Razor 视图使用的基类通过`TempData`属性提供对临时数据的访问，允许在表达式中读取值。在这种情况下，临时数据用于设置`input`元素的内容并显示结果摘要。读取临时数据值不会立即将其移除，这意味着可以在同一个视图中重复读取这些值。只有在请求处理完成后，标记的值才会被移除。

要查看效果，请使用浏览器导航到`http://localhost:5000/cubed`，在表单字段中输入一个值，然后点击提交按钮。浏览器将发送一个请求，该请求将设置临时数据并触发重定向。临时数据值会为新请求保留，并向用户显示结果。但是，读取数据值会将其标记为删除，如果重新加载浏览器，`input`元素的内容和结果摘要将不再显示，如图 22-3 所示。

![图 22-3 使用临时数据](img/338050_9_En_22_Fig3_HTML.png)

**提示**

`TempData`属性返回的对象提供了一个`Peek`方法，允许你获取数据值而不将其标记为删除，以及一个`Keep`方法，可用于防止先前读取的值被删除。`Keep`方法并不能永久保护一个值。如果再次读取该值，它将再次被标记为删除。如果你想存储项目以便它们在请求处理时不会被移除，请使用会话数据。

### 使用临时数据属性

控制器可以定义使用`TempData`属性装饰的属性，这是使用`TempData`属性的替代方法，如下所示：

```csharp
using Microsoft.AspNetCore.Mvc;

namespace WebApp.Controllers {
    public class CubedController: Controller {
        public IActionResult Index() {
            return View("Cubed");
        }
        public IActionResult Cube(double num) {
            Value = num.ToString();
            Result = Math.Pow(num, 3).ToString();
            return RedirectToAction(nameof(Index));
        }
        [TempData]
        public string? Value { get; set; }
        [TempData]
        public string? Result { get; set; }
    }
}
```

分配给这些属性的值会自动添加到临时数据存储中，并且在视图中访问它们的方式没有区别。我倾向于使用`TempData`字典来存储值，因为这使得操作方法的意图对其他开发人员来说显而易见。然而，这两种方法都是完全有效的，在它们之间进行选择是个人偏好问题。

![](img/338050_9_En_22_Fig5_HTML.jpg)

**图 22-5** 使用布局

## 使用视图包配置布局

视图可以向布局提供数据值，从而允许自定义由视图提供的公共内容。视图包属性在用于选择布局的代码块中定义，如清单 22-11 所示。

```csharp
@model Product

@{
    Layout = "_Layout";
    ViewBag.Title = "产品表";
}

名称@Model?.Name

价格

@Model?.Price.ToString("c")

(@(((Model?.Price / ViewBag.AveragePrice)
    * 100).ToString("F2"))% 的平均价格)

类别 ID@Model?.CategoryId
```

**清单 22-11** 在 `Views/Home` 文件夹的 `Index.cshtml` 文件中设置视图包属性

该视图设置了一个 `Title` 属性，该属性可以在布局中使用，如清单 22-12 所示。

```html
@ViewBag.Title

@(ViewBag.Title ?? "布局")

@RenderBody()
```

**清单 22-12** 在 `Views/Shared` 文件夹的 `_Layout.cshtml` 文件中使用视图包属性

`Title` 属性用于设置 `body` 部分中 `title` 元素和 `h6` 元素的内容。布局不能依赖已定义的视图包属性，这就是为什么如果视图没有定义 `Title` 属性，`h6` 元素中的表达式会提供一个回退值。要查看视图包属性的效果，请使用浏览器请求 `http://localhost:5000`，这将产生如图 22-6 所示的响应。

![](img/338050_9_En_22_Fig6_HTML.jpg)

**图 22-6** 使用视图包属性配置布局

### 理解视图包优先级

如果视图和操作方法定义了相同的视图包属性，则视图定义的值优先。如果您希望允许操作方法覆盖视图中定义的值，则在视图代码块中使用如下语句：

```csharp
...

@{
    Layout = "_Layout";
    ViewBag.Title = ViewBag.Title ?? "产品表";
}

...
```

此语句仅在操作方法尚未定义 `Title` 属性值时，才为其设置值。

## 使用视图启动文件

无需在每个视图中设置 `Layout` 属性，您可以向项目添加一个*视图启动*文件，该文件提供默认的 `Layout` 值。如果您使用的是 Visual Studio，请在解决方案资源管理器中右键单击 `Views` 文件夹项，选择“添加” ➤ “新建项”，然后找到 Razor 视图启动模板，如图 22-7 所示。确保文件名为 `_ViewStart.cshtml`，然后单击“添加”按钮创建文件，该文件将包含如清单 22-13 所示的内容。

![](img/338050_9_En_22_Fig7_HTML.jpg)

**图 22-7** 创建视图启动文件

如果您使用的是 Visual Studio Code，则向 `Views` 文件夹添加一个名为 `_ViewStart.cshtml` 的文件，并添加如清单 22-13 所示的内容。

```csharp
@{
    Layout = "_Layout";
}
```

**清单 22-13** `Views` 文件夹中 `_ViewStart.cshtml` 文件的内容

该文件包含设置 `Layout` 属性的代码，该值将用作默认值。清单 22-14 移除了 `Views/Shared` 文件夹中 `Common.cshtml` 文件里包含在布局中的内容。

```html
共享视图
```

**清单 22-14** 移除 `Views/Shared` 文件夹中 `Common.cshtml` 文件的内容

该视图没有定义视图模型类型，也不需要设置 `Layout` 属性，因为项目中包含一个视图启动文件。结果是，清单 22-14 中的内容将被添加到响应 HTML 内容的 `body` 部分。使用浏览器导航到 `http://localhost:5000/second`，您将看到如图 22-8 所示的响应。

![](img/338050_9_En_22_Fig8_HTML.jpg)

**图 22-8** 使用视图启动文件

## 覆盖默认布局

即使项目中存在视图启动文件，也可能有两种情况需要在视图中定义 `Layout` 属性。第一种情况是，视图需要与视图启动文件指定的布局不同的布局。为了演示，向 `Views/Shared` 文件夹添加一个名为 `_ImportantLayout.cshtml` 的 Razor 布局文件，其内容如清单 22-15 所示。

```html
@ViewBag.Title

重要

@RenderBody()
```

**清单 22-15** `Views/Shared` 文件夹中 `_ImportantLayout.cshtml` 文件的内容

除了 HTML 文档结构外，此文件还包含一个以大字显示“重要”的标题元素。视图可以通过将其名称分配给 `Layout` 属性来选择此布局，如清单 22-16 所示。

> **提示**
> 如果您需要为单个控制器的所有操作使用不同的布局，请向 `Views/[controller]` 文件夹添加一个视图启动文件，该文件选择您需要的视图。Razor 引擎将使用特定于控制器的视图启动文件指定的布局。

```csharp
@model Product

@{
    Layout = "_ImportantLayout";
    ViewBag.Title = "产品表";
}

名称@Model?.Name

价格

@Model?.Price.ToString("c")

(@(((Model?.Price / ViewBag.AveragePrice)
    * 100).ToString("F2"))% 的平均价格)

类别 ID@Model?.CategoryId
```

**清单 22-16** 在 `Views/Home` 文件夹的 `Index.cshtml` 文件中使用特定布局

视图启动文件中的 `Layout` 值会被视图中的值覆盖，从而允许应用不同的布局。使用浏览器请求 `http://localhost:5000`，将使用新布局生成响应，如图 22-9 所示。

![](img/338050_9_En_22_Fig9_HTML.jpg)

**图 22-9** 在视图中指定布局

### 以编程方式选择布局

视图分配给 `Layout` 属性的值可以是一个表达式的结果，该表达式允许视图选择布局，类似于操作方法选择视图的方式。以下是一个根据视图模型对象定义的属性选择布局的示例：

```csharp
...

@model Product

@{
    Layout = Model.Price > 100 ? "_ImportantLayout" : "_Layout";
    ViewBag.Title = ViewBag.Title ?? "产品表";
}

...
```

当视图模型对象的 `Price` 属性值大于 100 时，选择名为 `_ImportantLayout` 的布局；否则，使用 `_Layout`。

第二种可能需要 `Layout` 属性的情况是，当视图包含完整的 HTML 文档并且根本不需要布局时。要查看问题，请打开一个新的 PowerShell 命令提示符并运行清单 22-17 中所示的命令。

```powershell
Invoke-WebRequest http://localhost:5000/home/list | Select-Object -expand Content
```

**清单 22-17** 发送 HTTP 请求

此命令发送一个 HTTP GET 请求，其响应将使用 `Views/Home` 文件夹中的 `List.cshtml` 文件生成。该视图包含一个完整的 HTML 文档，该文档与视图启动文件指定的视图内容相结合，从而生成一个格式错误的 HTML 文档，如下所示：

```html
布局

产品

名称价格
```

HTML 文档的结构元素被重复了，因此存在两个`html`、`head`、`body`和`link`元素。浏览器擅长处理格式错误的 HTML，但并不总能应对结构不良的内容。当视图包含完整的 HTML 文档时，`Layout`属性可以设置为`null`，如清单 22-18 所示。

```csharp
@model IEnumerable<Product>

@{
    Layout = null;
    decimal average = Model?.Average(p => p.Price) ?? 0;
}

<html>
<head>
    <title>Products</title>
</head>
<body>
    <table>
        <thead><tr><th>Name</th><th>Price</th><th></th></tr></thead>
        <tbody>
            @foreach (Product p in Model ?? Enumerable.Empty()) {
                <tr>
                    <td>@p.Name</td>
                    <td>@p.Price</td>
                    <td>@((p.Price / average * 100).ToString("F1"))% of average</td>
                </tr>
            }
        </tbody>
    </table>
</body>
</html>
```

**清单 22-18** 在视图中禁用布局

# Disabling Layouts in the List.cshtml File in the Views/Home Folder

保存视图并再次运行清单 22-17 中所示的命令，您将看到响应仅包含视图中的元素，并且布局已被禁用。

```
Products
NamePrice
```

## 使用布局节

Razor 视图引擎支持`节`的概念，它允许您在布局中提供内容区域。Razor 节可以更精细地控制视图的哪些部分插入到布局中以及它们放置的位置。为了演示节功能，我编辑了`/Views/Home/Index.cshtml`文件，如清单 22-19 所示。当您保存此清单中的更改时，浏览器将显示一个错误，该错误将在您进行下一个清单中的相应更改后解决。

```csharp
@model Product

@{
    Layout = "_Layout";
    ViewBag.Title = ViewBag.Title ?? "Product Table";
}

@section Header {
    Product Information
}

Name@Model?.Name
Price
@Model?.Price.ToString("c")
Category ID@Model?.CategoryId

@section Footer {
    @(((Model?.Price / ViewBag.AveragePrice)
    * 100).ToString("F2"))% of average price
}
```

**Listing 22-19** Defining Sections in the Index.cshtml File in the Views/Home Folder

节是使用 Razor 的`@section`表达式定义的，后跟节的名称。清单 22-19 定义了名为`Header`和`Footer`的节，节可以包含与视图主体部分相同的 HTML 内容和表达式混合。节在布局中使用`@RenderSection`表达式应用，如清单 22-20 所示。

```html
@ViewBag.Title
This is part of the layout
@RenderSection("Header")
This is part of the layout
@RenderBody()
This is part of the layout
@RenderSection("Footer")
This is part of the layout
```

**Listing 22-20** Using Sections in the _Layout.cshtml File in the Views/Shared Folder

当应用布局时，`RenderSection`表达式将指定节的内容插入到响应中。视图内未包含在节中的区域由`RenderBody`方法插入到响应中。要查看节是如何应用的，请使用浏览器请求`http://localhost:5000`，这将产生如图 22-10 所示的响应。

![Figure 22-10](img/338050_9_En_22_Fig10_HTML.png)

**图 22-10** 在布局中使用节

> **注意**
>
> 视图只能定义布局中引用的节。如果您在视图中定义了布局中没有对应`@RenderSection`表达式的节，视图引擎将抛出异常。

节允许视图向布局提供内容片段，而无需指定它们的使用方式。例如，清单 22-21 重新定义了布局，将主体和节合并到一个 HTML 表格中。

```html
@ViewBag.Title
@RenderSection("Header")
@RenderBody()
@RenderSection("Footer")
```

**Listing 22-21** Using a Table in the _Layout.cshtml File in the Views/Shared Folder

要查看视图更改的效果，请使用浏览器请求`http://localhost:5000`，这将产生如图 22-11 所示的响应。

![Figure 22-11](img/338050_9_En_22_Fig11_HTML.jpg)

**图 22-11** 更改节在布局中的显示方式

## 使用可选布局节

默认情况下，视图必须包含布局中所有存在`RenderSection`调用的节，如果布局需要一个视图未定义的节，则会抛出异常。清单 22-22 添加了一个对`RenderSection`方法的调用，该方法需要一个名为`Summary`的节。

```html
@ViewBag.Title
@RenderSection("Header")
@RenderBody()
@RenderSection("Footer")
@RenderSection("Summary")
```

**Listing 22-22** Adding a Section in the _Layout.cshtml File in the Views/Shared Folder

使用浏览器请求`http://localhost:5000`，您将看到如图 22-12 所示的异常。您可能需要重新启动`dotnet watch`命令才能看到此错误。

![Figure 22-12](img/338050_9_En_22_Fig12_HTML.png)

**图 22-12** 尝试渲染不存在的视图节

有两种方法可以解决这个问题。第一种是创建一个可选节，该节仅在视图定义时才会被渲染。可选节是通过向`RenderSection`方法传递第二个参数来创建的，如清单 22-23 所示。

```html
@ViewBag.Title
@RenderSection("Header", false)
@RenderBody()
@RenderSection("Footer", false)
@RenderSection("Summary", false)
```

**Listing 22-23** Defining an Optional Section in the _Layout.cshtml File in the Views/Shared Folder

第二个参数指定节是否是必需的，使用`false`可以防止在视图未定义该节时抛出异常。

## 测试布局节

`IsSectionDefined`方法用于确定视图是否定义了指定的节，并且可以在`if`表达式中使用以渲染回退内容，如清单 22-24 所示。

```html
@ViewBag.Title
@RenderSection("Header", false)
@RenderBody()
@RenderSection("Footer", false)
@if (IsSectionDefined("Summary")) {
    @RenderSection("Summary", false)
} else {
    This is the default summary
}
```

**Listing 22-24** Checking for a Section in the _Layout.cshtml File in the Views/Shared Folder

`IsSectionDefined`方法使用要检查的节名称进行调用，如果视图定义了该节，则返回`true`。在示例中，我使用此帮助器在视图未定义`Summary`节时渲染回退内容。要查看回退内容，请使用浏览器请求`http://localhost:5000`，这将产生如图 22-13 所示的响应。

![Figure 22-13](img/338050_9_En_22_Fig13_HTML.jpg)

**图 22-13** 为视图节显示回退内容

## 使用分部视图

您通常需要在多个不同地方使用同一组 HTML 元素和表达式。`分部视图`是包含内容片段的视图，这些片段将被包含在其他视图中，以在不重复的情况下生成复杂的响应。

### 启用分部视图

分部视图是通过一个称为`标签助手`的功能来应用的，该功能在第 25 章中有详细描述；标签助手在视图导入文件中配置，该文件在第 21 章中被添加到项目中。要启用分部视图所需的功能，请将清单 22-25 中所示的语句添加到`_ViewImports.cshtml`文件中。

```csharp
@using WebApp.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

**Listing 22-25** Enabling Tag Helpers in the _ViewImports.cshtml File in the Views Folder

# 创建分部视图

分部视图只是普通的 CSHTML 文件，其与标准视图的区别仅在于使用方式。如果使用 Visual Studio，请右键单击 `Views/Home` 文件夹，选择“添加 ➤ 新建项”，然后使用 Razor 视图模板创建一个名为 `_RowPartial.cshtml` 的文件。创建文件后，将其内容替换为清单 22-26 所示的内容。如果使用 Visual Studio Code，请将名为 `_RowPartial.cshtml` 的文件添加到 `Views/Home` 文件夹，并添加清单 22-26 所示的内容。

> **提示**
> Visual Studio 提供了一些工具支持来创建预填充的分部视图，但创建分部视图最简单的方法是使用 Razor 视图项模板创建一个常规视图。

```cshtml
@model Product

@Model?.Name

@Model?.Price
```

清单 22-26 `Views/Home` 文件夹中 `_RowPartial.cshtml` 文件的内容

`model` 表达式用于定义分部视图的视图模型类型，其中包含与常规视图相同的表达式和 HTML 元素混合。此分部视图的内容创建了一个表格行，使用 `Product` 对象的 `Name` 和 `Price` 属性来填充表格单元格。

## 应用分部视图

通过在另一个视图或布局中添加 `partial` 元素来应用分部视图。在清单 22-27 中，我将该元素添加到了 `List.cshtml` 文件中，以便使用分部视图生成表格中的行。

```cshtml
@model IEnumerable<Product>

@{
    Layout = null;
    decimal average = Model?.Average(p => p.Price) ?? 0;
}

<!DOCTYPE html>
<html>
<head>
    <title>产品</title>
</head>
<body>
    <table>
        <tr><th>名称</th><th>价格</th></tr>
        @foreach (Product p in Model ?? Enumerable.Empty<Product>()) {
            <partial name="_RowPartial" model="p" />
        }
    </table>
</body>
</html>
```

清单 22-27 在 `Views/Home` 文件夹的 `List.cshtml` 文件中使用分部视图

应用于 `partial` 元素的属性控制着分部视图的选择和配置，如表 22-2 所述。

**表 22-2** `partial` 元素属性

| 名称 | 描述 |
| --- | --- |
| `name` | 此属性指定分部视图的名称，其定位过程与常规视图相同。 |
| `model` | 此属性指定将用作分部视图视图模型对象的值。 |
| `for` | 此属性用于定义一个表达式，该表达式为分部视图选择视图模型对象，如下文所述。 |
| `view-data` | 此属性用于向分部视图提供附加数据。 |

清单 22-27 中的 `partial` 元素使用 `name` 属性选择 `_RowPartial` 视图，并使用 `model` 属性选择将用作视图模型对象的 `Product` 对象。`partial` 元素应用于 `@foreach` 表达式内部，这意味着它将用于生成表格中的每一行，你可以通过浏览器请求 `http://localhost:5000/home/list` 来查看效果，生成的响应如图 22-14 所示。

![img/338050_9_En_22_Fig14_HTML.jpg](img/338050_9_En_22_Fig14_HTML.jpg)

**图 22-14** 使用分部视图

## 使用表达式选择分部视图模型

`for` 属性用于通过应用于视图模型的表达式来设置分部视图的模型，这个功能演示起来比描述更容易理解。将名为 `_CellPartial.cshtml` 的分部视图添加到 `Views/Home` 文件夹，其内容如清单 22-28 所示。

```cshtml
@model string

@Model
```

清单 22-28 `Views/Home` 文件夹中 `_CellPartial.cshtml` 文件的内容

此分部视图有一个字符串视图模型对象，它将其用作表格单元格元素的内容；该表格单元格元素使用 Bootstrap CSS 框架进行样式设置。在清单 22-29 中，我向 `_RowPartial.cshtml` 文件添加了一个 `partial` 元素，该元素使用 `_CellPartial` 分部视图来显示 `Product` 对象名称的表格单元格。

```cshtml
@model Product

<tr>
    <partial name="_CellPartial" for="Name" />
    <td>@Model?.Price</td>
</tr>
```

清单 22-29 在 `Views/Home` 文件夹的 `_RowPartial.cshtml` 文件中使用分部视图

`for` 属性选择 `Name` 属性作为 `_CellPartial` 分部视图的模型。要查看效果，请使用浏览器请求 `http://localhost:5000/home/list`，这将生成如图 22-15 所示的响应。

![img/338050_9_En_22_Fig15_HTML.jpg](img/338050_9_En_22_Fig15_HTML.jpg)

**图 22-15** 选择要在分部视图中使用的模型属性

### 使用模板化委托

模板化委托是避免视图中重复内容的另一种方式。模板化委托在代码块中定义，如下所示：

```cshtml
...

@{
    Func<Product, dynamic> row = @<tr>
        <td>@item.Name</td>
        <td>@item.Price</td>
    </tr>;
}

...
```

该模板是一个接受 `Product` 输入对象并返回动态结果的函数。在模板表达式中，输入对象在表达式中被称为 `item`。模板化委托作为方法表达式被调用来生成内容。

```cshtml
...

@foreach (Product p in Model) {
    @row(p)
}

...
```

我觉得这个功能有些笨拙，更倾向于使用分部视图，尽管这更多是个人偏好和习惯问题，而非模板化委托的工作方式存在任何客观问题。

## 理解内容编码

Razor 视图提供了两个用于编码内容的有用功能。HTML 内容编码功能确保表达式响应不会改变发送给浏览器的响应结构，这是一项重要的安全功能。JSON 编码功能将对象编码为 JSON 并将其插入到响应中，这可以是一个有用的调试功能，并且在向 JavaScript 应用程序提供数据时也很有用。以下各节将介绍这两种编码功能。

### 理解 HTML 编码

Razor 视图引擎对表达式结果进行编码，使其在包含到 HTML 文档中时安全，而不会改变其结构。这在处理用户提供的内容时是一项重要功能，用户可能会试图破坏应用程序或意外输入危险内容。清单 22-30 向 `Home` 控制器添加了一个操作方法，该方法将一个 HTML 片段传递给 `View` 方法。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;
using Microsoft.EntityFrameworkCore;

namespace WebApp.Controllers {
    public class HomeController : Controller {
        private DataContext context;
        public HomeController(DataContext ctx) {
            context = ctx;
        }
        public async Task<IActionResult> Index(long id = 1) {
            ViewBag.AveragePrice =
                await context.Products.AverageAsync(p => p.Price);
            return View(await context.Products.FindAsync(id));
        }
        public IActionResult List() {
            return View(context.Products);
        }
        public IActionResult Html() {
            return View((object)"<em>这是一个字符串</em>");
        }
    }
}
```

清单 22-30

在 Controllers 文件夹的 `HomeController.cs` 文件中添加操作方法。

新的操作方法传递了一个包含 HTML 元素的字符串。要为新的操作方法创建视图，请将名为 `Html.cshtml` 的 Razor 视图文件添加到 `Views/Home` 文件夹，其内容如清单 22-31 所示。

> **提示**
> 请注意，我将传递给 `View` 方法的字符串强制转换为对象，否则该字符串会被假定为视图名称，而不是视图模型对象。

```csharp
@model string

@{
    Layout = null;
}

@Model
```

**清单 22-31** `Views/Home` 文件夹中 `Html.cshtml` 文件的内容

保存文件，并使用浏览器请求 `http://localhost:5000/home/html`。响应结果如图 22-16 左侧所示，展示了视图模型字符串中的潜在危险字符是如何被转义的。

![图 22-16 HTML 结果编码](img/338050_9_En_22_Fig16_HTML.png)

**图 22-16 HTML 结果编码**

若要包含未经安全编码的表达式结果，可以调用 `Html.Raw` 方法。`Html` 属性是添加到生成的视图类中的属性之一（详见第 21 章），它返回一个实现了 `IHtmlHelper` 接口的对象，如清单 22-32 所示。

```csharp
@model string

@{
    Layout = null;
}

@Html.Raw(Model)
```

**清单 22-32** 在 `Views/Home` 文件夹的 `Html.cshtml` 文件中禁用编码

保存更改后，您将看到视图模型字符串未经编码直接传递，并被浏览器解释为 HTML 文档的一部分，如图 22-16 右侧所示。

**警告**

除非您完全确信不会有恶意内容传递给视图，否则不要禁用安全编码。粗心使用此功能会给您的应用程序和用户带来安全风险。

## 理解 JSON 编码

`Json` 属性被添加到从视图生成的类中（详见第 21 章），可用于将对象编码为 JSON。JSON 数据最常见的用途是在 RESTful Web 服务中（如前几章所述），但当我从视图中得不到预期的输出时，我发现 Razor JSON 编码功能是一个有用的调试辅助工具。清单 22-33 将视图模型对象的 JSON 表示添加到 `Index.cshtml` 视图产生的输出中。

```csharp
@model Product

@{
    Layout = "_Layout";
    ViewBag.Title = ViewBag.Title ?? "Product Table";
}

@section Header {
    Product Information
}

Name: @Model?.Name

Price: @Model?.Price.ToString("c")

Category ID: @Model?.CategoryId

@section Footer {
    @(((Model?.Price / ViewBag.AveragePrice) * 100).ToString("F2"))% of average price
}

@section Summary {
    @Json.Serialize(Model)
}
```

**清单 22-33** 在 `Views/Home` 文件夹的 `Index.cshtml` 文件中使用 JSON 编码

`Json` 属性返回一个 `IJsonHelper` 接口的实现，其 `Serialize` 方法生成对象的 JSON 表示。使用浏览器请求 `http://localhost:5000`，您将看到如图 22-17 所示的响应，其中视图的 `Summary` 部分包含了 JSON。

![图 22-17 将表达式结果编码为 JSON](img/338050_9_En_22_Fig17_HTML.jpg)

**图 22-17 将表达式结果编码为 JSON**

## 总结

在本章中，我继续描述了 Razor 视图中可用的功能。我向您展示了如何使用视图包（View Bag）、如何使用布局和分部视图处理公共内容，以及如何管理表达式结果的编码过程。在下一章中，我将介绍 Razor Pages，它提供了一种生成 HTML 响应的替代方法。

# 23. 使用 Razor Pages

在本章中，我将介绍如何使用 Razor Pages，这是一种生成 HTML 内容的更简单方法，旨在借鉴传统 ASP.NET Web Pages 框架的一些优点。我将解释 Razor Pages 的工作原理，说明它们与 MVC 框架采用的控制器和视图方法有何不同，并向您展示它们如何融入更广泛的 ASP.NET Core 平台。

解释 Razor Pages 工作原理的过程可能会最小化其与前面章节描述的控制器和视图之间的差异。您可能会形成 Razor Pages 只是“轻量级 MVC”的印象并忽略它们，这将是一种遗憾。Razor Pages 之所以有趣，是因为其开发者体验，而非其实现方式。

我的建议是给 Razor Pages 一个机会，特别是如果您是一位经验丰富的 MVC 开发者。尽管所使用的技术会很熟悉，但创建应用程序功能的过程是不同的，并且非常适合那些不需要控制器和视图那样规模和复杂性的、小而专注的功能。我从 MVC 框架首次引入时就开始使用它，我承认我忽略了 Razor Pages 的早期版本。然而现在，我发现自己在大多数项目中混合使用 Razor Pages 和 MVC 框架，就像我在第 1 部分的 SportsStore 示例中所做的那样。表 23-1 将 Razor Pages 置于上下文中。

**表 23-1 将 Razor Pages 置于上下文中**

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | Razor Pages 是一种简化生成 HTML 响应的方法。 |
| 为什么它们有用？ | Razor Pages 的简单性意味着您可以比 MVC 框架更快地开始获得结果，后者可能需要相对复杂的准备过程。Razor Pages 也更容易让经验较少的 Web 开发者理解，因为代码和内容之间的关系更明显。 |
| 如何使用它们？ | Razor Pages 将单个视图与为其提供功能的类相关联，并使用基于文件的路由系统来匹配 URL。 |
| 是否有任何陷阱或限制？ | Razor Pages 不如 MVC 框架灵活，这使得它们不适合复杂的应用程序。Razor Pages 只能用于生成 HTML 响应，不能用于创建 RESTful Web 服务。 |
| 是否有替代方案？ | 可以使用 MVC 框架的控制器和视图方法代替 Razor Pages。 |

表 23-2 总结了本章内容。

**表 23-2 本章总结**

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 启用 Razor Pages | 使用 `AddRazorPages` 和 `MapRazorPages` 来设置所需的服务和中间件。 | 3 |
| 创建自包含端点 | 创建一个 Razor Page。 | 4, 26, 27 |
| 将请求路由到 Razor Page | 使用页面名称或使用 `@page` 指令指定路由。 | 5–8 |
| 提供逻辑以支持 Razor Page 的视图部分 | 使用页面模型类。 | 9–12 |
| 创建不使用 Razor Page 视图部分渲染的结果 | 定义一个返回操作结果的处理程序方法。 | 13–15 |
| 处理多个 HTTP 方法 | 在页面模型类中定义处理程序。 | 16–18 |
| 避免内容重复 | 使用布局或分部视图。 | 19–25 |

## 本章准备

本章使用第 22 章中的 WebApp 项目。打开一个新的 PowerShell 命令提示符，导航到包含 `WebApp.csproj` 文件的文件夹，并运行清单 23-1 中所示的命令来删除数据库。

**提示**

您可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```powershell
dotnet ef database drop --force
```

**清单 23-1** 删除数据库

## 运行示例应用程序

数据库删除后，使用 PowerShell 命令提示符运行清单 23-2 中所示的命令。

```powershell
dotnet run
```

**清单 23-2** 运行示例应用程序

数据库将在应用程序启动时作为种子数据填充。一旦 ASP.NET Core 运行起来，使用 Web 浏览器请求`http://localhost:5000`，将产生如图 23-1 所示的响应。

![图 23-1 运行示例应用程序](img/338050_9_En_23_Fig1_HTML.png)
**图 23-1 运行示例应用程序**

`dotnet watch`命令在 Razor Pages 开发中很有用，但它不处理服务和中间件的初始配置，也不处理路由配置的更改，这就是本章中我重新使用`dotnet run`命令的原因。

## 理解 Razor Pages

在学习 Razor Pages 的工作原理时，你会发现它们与 MVC 框架共享功能。事实上，Razor Pages 通常被描述为 MVC 框架的简化版——这确实没错——但这并没有说明 Razor Pages 为何有用。

MVC 框架以相同的方式解决所有问题：控制器定义操作方法，这些方法选择视图来生成响应。这是一个有效的解决方案，因为它非常灵活：控制器可以定义多个响应不同请求的操作方法，操作方法可以决定在处理请求时使用哪个视图，并且视图可以依赖私有或共享的局部视图来生成响应。

并非 Web 应用程序中的每个功能都需要 MVC 框架的灵活性。对于许多功能，单个操作方法将用于处理各种请求，所有这些请求都使用相同的视图来处理。Razor Pages 提供了一种更集中的方法，将标记和 C# 代码结合在一起，牺牲了灵活性以换取专注。

但 Razor Pages 也有局限性。Razor Pages 通常从一个单一功能开始，但随着功能的增强，会逐渐失控。而且，与 MVC 控制器不同，Razor Pages 不能用于创建 Web 服务。

你不必只选择一种模型，因为 MVC 框架和 Razor Pages 可以共存，正如本章所演示的那样。这意味着可以使用 Razor Pages 轻松开发独立的功能，而应用程序中更复杂的部分则可以使用 MVC 控制器和操作来实现。

在接下来的章节中，我将向你展示如何配置和使用 Razor Pages，然后解释它们的工作原理，并演示它们与 MVC 控制器和操作共享的公共基础。

## 配置 Razor Pages

为了准备应用程序使用 Razor Pages，必须在`Program.cs`文件中添加语句来设置服务并配置端点路由系统，如清单 23-3 所示。

```csharp
using Microsoft.EntityFrameworkCore;
using WebApp.Models;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext(opts => {
    opts.UseSqlServer(builder.Configuration[
        "ConnectionStrings:ProductConnection"]);
    opts.EnableSensitiveDataLogging(true);
});

builder.Services.AddControllersWithViews();
builder.Services.AddRazorPages();
builder.Services.AddDistributedMemoryCache();
builder.Services.AddSession(options => {
    options.Cookie.IsEssential = true;
});

var app = builder.Build();

app.UseStaticFiles();
app.UseSession();
app.MapControllers();
app.MapDefaultControllerRoute();
app.MapRazorPages();

var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService<DataContext>();
SeedData.SeedDatabase(context);

app.Run();
```
**清单 23-3** 在 WebApp 文件夹的 Program.cs 文件中配置应用程序

`AddRazorPages`方法设置了使用 Razor Pages 所需的服务，而`MapRazorPages`方法创建了将 URL 匹配到页面的路由配置，这将在本章后面解释。

## 创建 Razor Page

Razor Pages 定义在`Pages`文件夹中。如果你使用的是 Visual Studio，请创建`WebApp/Pages`文件夹，在解决方案资源管理器中右键单击它，从弹出菜单中选择“添加”>“新建项”，然后选择“Razor Page”模板，如图 23-2 所示。将“名称”字段设置为`Index.cshtml`，然后单击“添加”按钮创建文件，并将文件内容替换为清单 23-4 所示的内容。

![图 23-2 创建 Razor Page](img/338050_9_En_23_Fig2_HTML.png)
**图 23-2 创建 Razor Page**

如果你使用的是 Visual Studio Code，请创建`WebApp/Pages`文件夹，并向其中添加一个名为`Index.cshtml`的新文件，内容如清单 23-4 所示。

```cshtml
@page
@model IndexModel
@using Microsoft.AspNetCore.Mvc.RazorPages
@using WebApp.Models;

@Model.Product?.Name

@functions {
    public class IndexModel: PageModel {
        private DataContext context;
        public Product? Product { get; set; }

        public IndexModel(DataContext ctx) {
            context = ctx;
        }

        public async Task OnGetAsync(long id = 1) {
            Product = await context.Products.FindAsync(id);
        }
    }
}
```
**清单 23-4** Pages 文件夹中 Index.cshtml 文件的内容

Razor Pages 使用我在第 21 章和第 22 章中描述的 Razor 语法，并且 Razor Pages 甚至使用相同的 CSHTML 文件扩展名。但有一些重要的区别。

`@page`指令必须是 Razor Page 中的第一个内容，这确保了该文件不会被误认为是与控制器的关联视图。但最重要的区别是，`@functions`指令用于定义支持同一文件中 Razor 内容的 C# 代码。我稍后会解释 Razor Pages 的工作原理，但要查看 Razor Page 生成的输出，请重新启动 ASP.NET Core，并使用浏览器请求`http://localhost:5000/index`，这将产生如图 23-3 所示的响应。

![图 23-3 使用 Razor Page](img/338050_9_En_23_Fig3_HTML.jpg)
**图 23-3 使用 Razor Page**

## 理解 URL 路由约定

Razor Pages 的 URL 路由基于相对于`Pages`文件夹的文件名和位置。清单 23-4 中的 Razor Page 位于`Pages`文件夹中名为`Index.cshtml`的文件中，这意味着它将处理对`/index`的请求。路由约定可以被覆盖，如“理解 Razor Pages 路由”部分所述，但默认情况下，是 Razor Page 文件的位置决定了它响应的 URL。

## 理解页面模型

在 Razor Page 中，`@model`指令用于选择一个*页面模型*类，而不是标识由操作方法提供的对象的类型。清单 23-4 中的`@model`指令选择了`IndexModel`类。

```cshtml
...
@model IndexModel
...
```

页面模型在`@functions`指令内定义，并派生自`PageModel`类，如下所示：

```cshtml
...
@functions {
    public class IndexModel: PageModel {
        ...
```

当 Razor Page 被选中处理 HTTP 请求时，会创建页面模型类的新实例，并使用依赖注入来解析任何已通过构造函数参数声明的依赖项，这使用了第 14 章中描述的功能。`IndexModel`类声明了对在第 18 章中创建的`DataContext`服务的依赖，这允许它访问数据库中的数据。

```cshtml
...
public IndexModel(DataContext ctx) {
    context = ctx;
}
...
```

创建页面模型对象后，会调用一个处理程序方法。处理程序方法的名称是`On`，后跟请求的 HTTP 方法，因此当 Razor Page 被选中处理 HTTP GET 请求时，会调用`OnGet`方法。处理程序方法可以是异步的，在这种情况下，GET 请求将调用`OnGetAsync`方法，这是`IndexModel`类实现的方法。

```csharp
public async Task OnGetAsync(long id = 1) {
    Product = await context.Products.FindAsync(id);
}
```

处理程序方法参数的值通过模型绑定过程从 HTTP 请求中获取，该过程在第 28 章中有详细描述。`OnGetAsync` 方法从模型绑定器接收其 `id` 参数的值，并使用该值查询数据库，然后将结果赋值给其 `Product` 属性。

## 理解页面视图

Razor Pages 使用相同的 HTML 片段和代码表达式混合方式来生成内容，这定义了呈现给用户的视图。页面模型的方法和属性可以通过 `@Model` 表达式在 Razor Page 中访问。`IndexModel` 类定义的 `Product` 属性用于设置 HTML 元素的内容，如下所示：

```cshtml
@Model.Product?.Name
```

`@Model` 表达式返回一个 `IndexModel` 对象，而该表达式读取由 `Product` 属性返回的对象的 `Name` 属性。

`Model` 属性不需要使用 null 条件运算符（`?`），因为它始终会被赋值为页面模型类的一个实例，并且不能为 `null`。然而，页面模型类定义的属性可以为 `null`，这就是为什么我在 Razor 表达式中对 `Product` 属性使用了该运算符：

```cshtml
@Model.Product?.Name
```

## 理解生成的 C# 类

在幕后，Razor Pages 会被转换为 C# 类，就像常规的 Razor 视图一样。以下是从清单 23-4 中的 Razor Page 生成的 C# 类的简化版本：

```csharp
namespace AspNetCoreGeneratedDocument {
    using System;
    using System.Collections.Generic;
    using System.Linq;
    using System.Threading.Tasks;
    using Microsoft.AspNetCore.Mvc;
    using Microsoft.AspNetCore.Mvc.Rendering;
    using Microsoft.AspNetCore.Mvc.ViewFeatures;
    using Microsoft.AspNetCore.Mvc.RazorPages;
    using WebApp.Models;

    internal sealed class Pages_Index : Microsoft.AspNetCore.Mvc.RazorPages.Page {
        public async override global::System.Threading.Tasks.Task ExecuteAsync() {
            WriteLiteral("\r\n\r\n\r\n");
            __tagHelperExecutionContext = __tagHelperScopeManager.Begin("head", TagMode.StartTagAndEndTag, "7d534...", async() => {
                WriteLiteral("\r\n\r\n");
            });
            HeadTagHelper = CreateTagHelper();
            __tagHelperExecutionContext.Add(HeadTagHelper);
            Write(__tagHelperExecutionContext.Output);
            WriteLiteral("\r\n");
            __tagHelperExecutionContext = __tagHelperScopeManager.Begin("body", TagMode.StartTagAndEndTag, "7d534...", async() => {
                WriteLiteral("\r\n");
                Write(Model.Product?.Name);
                WriteLiteral("\r\n");
            });
            BodyTagHelper = CreateTagHelper();
            __tagHelperExecutionContext.Add(BodyTagHelper);
            Write(__tagHelperExecutionContext.Output);
            WriteLiteral("\r\n\r\n\r\n");
        }

        public class IndexModel: PageModel {
            private DataContext context;
            public Product? Product { get; set; }
            public IndexModel(DataContext ctx) {
                context = ctx;
            }
            public async Task OnGetAsync(long id = 1) {
                Product = await context.Products.FindAsync(id);
            }
        }

        public IModelExpressionProvider ModelExpressionProvider { get; private set; }
        public IUrlHelper Url { get; private set; }
        public IViewComponentHelper Component { get; private set; }
        public IJsonHelper Json { get; private set; }
        public IHtmlHelper Html { get; private set; }
        public ViewDataDictionary ViewData =>
            (ViewDataDictionary)PageContext?.ViewData;
        public IndexModel Model => ViewData.Model;
    }
}
```

如果你将此代码与第 21 章中显示的等效代码进行比较，你会看到 Razor Pages 依赖于 MVC 框架使用的相同功能。HTML 片段和视图表达式被转换为对 `WriteLiteral` 和 `Write` 方法的调用。

**提示**

查看 Razor Pages 生成的 C# 类的过程与常规 Razor 视图相同，如第 21 章所述。

## 理解 Razor Pages 路由

Razor Pages 依赖 CSHTML 文件的位置进行路由，因此对 `http://localhost:5000/index` 的请求由 `Pages/Index.cshtml` 文件处理。为应用程序添加更复杂的 URL 结构是通过添加文件夹来实现的，这些文件夹的名称代表你想要支持的 URL 中的段。例如，创建 `WebApp/Pages/Suppliers` 文件夹，并向其中添加一个名为 `List.cshtml` 的 Razor Page，其内容如清单 23-5 所示。

```cshtml
@page
@model ListModel
@using Microsoft.AspNetCore.Mvc.RazorPages
@using WebApp.Models;

Suppliers

@foreach (string s in Model.Suppliers) {
    @s
}

@functions {
    public class ListModel : PageModel {
        private DataContext context;
        public IEnumerable Suppliers { get; set; } = Enumerable.Empty();
        public ListModel(DataContext ctx) {
            context = ctx;
        }
        public void OnGet() {
            Suppliers = context.Suppliers.Select(s => s.Name);
        }
    }
}
```

清单 23-5

`Pages/Suppliers` 文件夹中 `List.cshtml` 文件的内容

# Razor Pages 路由与页面模型

新的页面模型类定义了一个 `Suppliers` 属性，该属性被设置为数据库中 `Supplier` 对象的 `Name` 值序列。此示例中的数据库操作是同步的，因此页面模型类定义了 `OnGet` 方法，而不是 `OnGetAsync`。供应商名称通过 `@foreach` 表达式在列表中显示。要使用新的 Razor Page，请重启 ASP.NET Core 并使用浏览器请求 `http://localhost:5000/suppliers/list`，这将产生如图 23-4 所示的响应。请求 URL 的路径段对应于 `List.cshtml` Razor Page 的文件夹和文件名。

![](img/338050_9_En_23_Fig4_HTML.jpg)

图 23-4 使用文件夹结构进行请求路由

## 理解默认 URL 处理

`MapRazorPages` 方法为 `Index.cshtml` Razor Page 的默认 URL 设置了一条路由，遵循 MVC 框架使用的类似约定。正是因为这个原因，项目中添加的第一个 Razor Page 通常被称为 `Index.cshtml`。然而，当应用程序混合使用 Razor Pages 和 MVC 框架时，Razor Pages 定义的默认路由会优先，因为它是以较低的顺序创建的（路由顺序在第 13 章中有描述）。这意味着示例项目中对 `http://localhost:5000` 的请求由 `Index.cshtml` Razor Page 处理，而不是 `Home` 控制器上的 `Index` 操作。

如果你希望 MVC 框架处理默认 URL，那么你可以更改分配给 Razor Pages 路由的顺序，如下所示：

```csharp
app.MapRazorPages().Add(b => ((RouteEndpointBuilder)b).Order = 2);
```

Razor Pages 路由创建时的 `Order` 为 `0`，这使它们优先于 MVC 路由，后者创建时的 `Order` 为 `1`。将 `Order` 分配为 2 会使 MVC 框架路由优先。

在我自己的项目中，当我混合使用 Razor Pages 和 MVC 控制器时，我倾向于依赖 MVC 框架来处理默认 URL，并且我避免创建 `Index.cshtml` Razor Page 以避免混淆。

## 在 Razor Page 中指定路由模式

使用文件夹和文件结构进行路由意味着没有可供模型绑定过程使用的段变量。相反，请求处理程序方法的值是从 URL 查询字符串中获取的，你可以通过使用浏览器请求 `http://localhost:5000/index?id=2` 来看到这一点，这将产生如图 23-5 所示的响应。

![](img/338050_9_En_23_Fig5_HTML.jpg)

图 23-5 使用查询字符串参数

查询字符串提供了一个名为 `id` 的参数，模型绑定过程使用该参数来满足 `Index` Razor Page 中 `OnGetAsync` 方法定义的 `id` 参数。

```csharp
public async Task OnGetAsync(long id = 1) {
    // ...
}
```

我详细解释了模型绑定在第 28 章中的工作原理，但目前只需知道请求 URL 中的查询字符串参数用于在调用 `OnGetAsync` 方法时提供 `id` 参数，该参数用于查询数据库中的产品。

`@page` 指令可以与路由模式一起使用，从而定义段变量，如清单 23-6 所示。

```razor
@page "{id:long?}"

@model IndexModel

@using Microsoft.AspNetCore.Mvc.RazorPages
@using WebApp.Models;

@Model.Product?.Name

@functions {
    // ...statements omitted for brevity...
}
```

**清单 23-6 在 Pages 文件夹的 Index.cshtml 文件中定义段变量**

第 13 章中描述的所有 URL 模式特性都可以与 `@page` 指令一起使用。清单 23-6 中使用的路由模式添加了一个名为 `id` 的可选段变量，该变量被约束为仅匹配那些可以解析为 `long` 值的段。要查看更改，请重启 ASP.NET Core 并使用浏览器请求 `http://localhost:5000/index/4`，这将产生如图 23-6 左侧所示的响应。

![](img/338050_9_En_23_Fig6_HTML.png)

图 23-6 使用 `@page` 指令更改路由

`@page` 指令也可用于覆盖 Razor Page 基于文件的路由约定，如清单 23-7 所示。

```razor
@page "/lists/suppliers"

@model ListModel

@using Microsoft.AspNetCore.Mvc.RazorPages
@using WebApp.Models;

Suppliers

@foreach (string s in Model.Suppliers) {
    @s
}

@functions {
    // ...statements omitted for brevity...
}
```

**清单 23-7 在 Pages/Suppliers 文件夹的 List.cshtml 文件中更改路由**

该指令更改了 `List` 页面的路由，使其匹配路径为 `/lists/suppliers` 的 URL。要查看更改效果，请重启 ASP.NET Core 并请求 `http://localhost:5000/lists/suppliers`，这将产生如图 23-6 右侧所示的响应。

## 为 Razor Page 添加路由

使用 `@page` 指令会替换 Razor Page 的默认基于文件的路由。如果要为页面定义多个路由，则可以将配置语句添加到 `Program.cs` 文件中，如清单 23-8 所示。

```csharp
using Microsoft.EntityFrameworkCore;
using WebApp.Models;
using Microsoft.AspNetCore.Mvc.RazorPages;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext(opts => {
    opts.UseSqlServer(builder.Configuration[
        "ConnectionStrings:ProductConnection"]);
    opts.EnableSensitiveDataLogging(true);
});

builder.Services.AddControllersWithViews();
builder.Services.AddRazorPages();
builder.Services.AddDistributedMemoryCache();
builder.Services.AddSession(options => {
    options.Cookie.IsEssential = true;
});

builder.Services.Configure(opts => {
    opts.Conventions.AddPageRoute("/Index", "/extra/page/{id:long?}");
});

var app = builder.Build();

app.UseStaticFiles();
app.UseSession();
app.MapControllers();
app.MapDefaultControllerRoute();
app.MapRazorPages();

var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService<ProductsContext>();
SeedData.SeedDatabase(context);

app.Run();
```

**清单 23-8 在 WebApp 文件夹的 Program.cs 文件中添加 Razor Page 路由**

# 使用选项模式通过`RazorPageOptions`类为 Razor Page 添加额外的路由

在`Conventions`属性上调用`AddPageRoute`扩展方法，为页面添加路由。第一个参数是页面的路径，不带文件扩展名且相对于`Pages`文件夹。第二个参数是要添加到路由配置中的 URL 模式。要测试新路由，请重启 ASP.NET Core 并使用浏览器请求`http://localhost:5000/extra/page/2`，该请求与清单 23-8 中添加的 URL 模式匹配，并产生如图 23-7 左侧所示的响应。清单 23-8 中添加的路由补充了由`@page`属性定义的路由，您可以通过请求`http://localhost:5000/index/2`进行测试，该请求将产生如图 23-7 右侧所示的响应。

![](img/338050_9_En_23_Fig7_HTML.jpg)

**Figure 23-7** Adding a route for a Razor Page

## 理解页面模型类

页面模型派生自`PageModel`类，该类提供了 ASP.NET Core 其余部分与 Razor Page 视图部分之间的链接。`PageModel`类提供了管理请求处理的方法以及提供上下文数据的属性，其中最常用的属性在表 23-3 中进行了描述。我列出这些属性是为了完整性，但在 Razor Page 开发中通常不需要它们，Razor Page 开发更侧重于选择渲染页面视图部分所需的数据。

**表 23-3** 选定的用于上下文数据的 PageModel 属性

| 名称 | 描述 |
| --- | --- |
| `HttpContext` | 此属性返回一个`HttpContext`对象，如第 12 章所述。 |
| `ModelState` | 此属性提供对模型绑定和验证功能的访问，如第 28 章和第 29 章所述。 |
| `PageContext` | 此属性返回一个`PageContext`对象，该对象提供对`PageModel`类定义的许多相同属性的访问，以及有关当前页面选择的附加信息。 |
| `Request` | 此属性返回一个`HttpRequest`对象，该对象描述当前 HTTP 请求，如第 12 章所述。 |
| `Response` | 此属性返回一个`HttpResponse`对象，该对象表示当前响应，如第 12 章所述。 |
| `RouteData` | 此属性提供对路由系统匹配的数据的访问，如第 13 章所述。 |
| `TempData` | 此属性提供对临时数据功能的访问，该功能用于存储数据，直到后续请求可以读取它。详情请参见第 22 章。 |
| `User` | 此属性返回一个描述与请求关联的用户的对象，如第 38 章所述。 |

## 使用代码后置类文件

`@function`指令允许在同一个文件中定义页面后置类和 Razor 内容，这是流行的客户端框架（如 React 或 Vue.js）使用的一种开发方法。

在同一个文件中定义代码和标记很方便，但对于更复杂的应用程序来说可能难以管理。Razor Page 也可以拆分为单独的视图文件和代码文件，这类似于前面章节中的 MVC 示例，并让人联想到 ASP.NET Web Pages，后者在称为*代码后置文件*的文件中定义 C#类。第一步是从 CSHTML 文件中移除页面模型类，如清单 23-9 所示。我还移除了`@using`表达式，这些表达式不再需要。

```razor
@page "{id:long?}"

@model WebApp.Pages.IndexModel

@Model.Product?.Name
```

**清单 23-9** 移除 Pages 文件夹中 Index.cshtml 文件内的页面模型类

`@model` 表达式已被修改，以指定页面模型的命名空间。之前之所以不需要这样做，是因为 `@functions` 表达式在视图的命名空间内定义了 `IndexModel` 类。在定义单独的页面模型类时，我将该类定义在 `WebApp.Pages` 命名空间中。这不是强制要求，但能使 C# 类与应用程序的其余部分保持一致。

Razor Pages 代码隐藏文件的命名约定是在视图文件名后附加 `.cs` 文件扩展名。如果你使用的是 Visual Studio，当 `Index.cshtml` 文件添加到项目时，代码隐藏文件是由 Razor Page 模板创建的。在解决方案资源管理器中展开 `Index.cshtml` 项，你将看到代码隐藏文件，如图 23-8 所示。打开该文件进行编辑，并将其内容替换为清单 23-10 中的语句。

![](img/338050_9_En_23_Fig8_HTML.png)

**图 23-8** 在 Visual Studio 解决方案资源管理器中显示代码隐藏文件

如果你使用的是 Visual Studio Code，请在 `WebApp/Pages` 文件夹中添加一个名为 `Index.cshtml.cs` 的文件，其内容如清单 23-10 所示。

```csharp
using Microsoft.AspNetCore.Mvc.RazorPages;
using WebApp.Models;

namespace WebApp.Pages {
    public class IndexModel : PageModel {
        private DataContext context;
        public Product? Product { get; set; }

        public IndexModel(DataContext ctx) {
            context = ctx;
        }

        public async Task OnGetAsync(long id = 1) {
            Product = await context.Products.FindAsync(id);
        }
    }
}
```

**清单 23-10** Pages 文件夹中 Index.cshtml.cs 文件的内容

重启 ASP.NET Core 并请求 `http://localhost:5000/index` 以确保代码隐藏文件被使用，将产生如图 23-9 所示的响应。

![](img/338050_9_En_23_Fig9_HTML.jpg)

**图 23-9** 使用代码隐藏文件

## 添加视图导入文件

视图导入文件可用于避免在视图文件中使用页面模型类的完全限定名称，其作用与我在第 22 章中为 MVC 框架使用的视图导入文件相同。如果你使用的是 Visual Studio，请使用 Razor View Imports 模板在 `WebApp/Pages` 文件夹中添加一个名为 `_ViewImports.cshtml` 的文件，其内容如清单 23-11 所示。如果你使用的是 Visual Studio Code，请直接添加该文件。

```razor
@namespace WebApp.Pages
@using WebApp.Models
```

**清单 23-11** WebApp/Pages 文件夹中 _ViewImports.cshtml 文件的内容

`@namespace` 指令设置了视图生成的 C# 类的命名空间，在视图导入文件中使用该指令会为应用程序中的所有 Razor Pages 设置默认命名空间，其效果是视图及其页面模型类位于同一命名空间中，因此 `@model` 指令不需要完全限定的类型，如清单 23-12 所示。

```razor
@page "{id:long?}"
@model IndexModel
@Model.Product?.Name
```

**清单 23-12** 移除 Pages 文件夹中 Index.cshtml 文件内的页面模型命名空间

重启 ASP.NET Core 并使用浏览器请求 `http://localhost:5000/index`，这将触发视图的重新编译。Razor Page 产生的响应没有区别，如图 23-9 所示。

## 理解 Razor Pages 中的操作结果

虽然不明显，但 Razor Page 处理程序方法使用相同的 `IActionResult` 接口来控制它们生成的响应。为了使页面模型类更易于开发，处理程序方法有一个隐含的结果，即显示页面的视图部分。清单 23-13 使该结果显式化。

```csharp
using Microsoft.AspNetCore.Mvc.RazorPages;
using WebApp.Models;
using Microsoft.AspNetCore.Mvc;

namespace WebApp.Pages {
    public class IndexModel : PageModel {
        private DataContext context;
        public Product? Product { get; set; }

        public IndexModel(DataContext ctx) {
            context = ctx;
        }

        public async Task<IActionResult> OnGetAsync(long id = 1) {
```

# 清单 23-13

## 在 Pages 文件夹的 Index.cshtml.cs 文件中使用显式结果

```csharp
Product = await context.Products.FindAsync(id);

return Page();

}

}

}
```

`Page` 方法继承自 `PageModel` 类，并创建一个 `PageResult` 对象，该对象告诉框架渲染页面的视图部分。与 MVC 操作方法中使用的 `View` 方法不同，Razor Pages 的 `Page` 方法不接受参数，并且始终渲染已选择用于处理请求的页面的视图部分。

`PageModel` 类提供了其他方法来创建不同的操作结果以产生不同的结果，如表 23-4 所述。

## 表 23-4 PageModel 操作结果方法

| 名称 | 描述 |
| --- | --- |
| `Page()` | 此方法返回的 `IActionResult` 产生 200 OK 状态码并渲染 Razor Page 的视图部分。 |
| `NotFound()` | 此方法返回的 `IActionResult` 产生 404 NOT FOUND 状态码。 |
| `BadRequest(state)` | 此方法返回的 `IActionResult` 产生 400 BAD REQUEST 状态码。该方法接受一个可选的模型状态对象，用于向客户端描述问题，如第 19 章所示。 |
| `File(name, type)` | 此方法返回的 `IActionResult` 产生 200 OK 响应，将 `Content-Type` 标头设置为指定类型，并将指定文件发送给客户端。 |
| `Redirect(path)` / `RedirectPermanent(path)` | 这些方法返回的 `IActionResult` 产生 302 FOUND 和 301 MOVED PERMANENTLY 响应，将客户端重定向到指定的 URL。 |
| `RedirectToAction(name)` / `RedirectToActionPermanent(name)` | 这些方法返回的 `IActionResult` 产生 302 FOUND 和 301 MOVED PERMANENTLY 响应，将客户端重定向到指定的操作方法。用于重定向客户端的 URL 是使用第 13 章中描述的路由功能生成的。 |
| `RedirectToPage(name)` / `RedirectToPagePermanent(name)` | 这些方法返回的 `IActionResult` 产生 302 FOUND 和 301 MOVED PERMANENTLY 响应，将客户端重定向到另一个 Razor Page。如果未提供名称，则客户端被重定向到当前页面。 |
| `StatusCode(code)` | 此方法返回的 `IActionResult` 产生具有特定状态码的响应。 |

### 使用操作结果

除了 `Page` 方法之外，表 23-4 中的方法与操作方法中可用的方法相同。但是，使用这些方法时必须小心，因为在 Razor Pages 中发送状态码响应是没有帮助的，因为它们仅在客户端期望视图内容时使用。

例如，当请求的数据找不到时，更好的做法不是使用 `NotFound` 方法，而是将客户端重定向到另一个可以显示 HTML 消息给用户的 URL。重定向可以指向一个静态 HTML 文件、另一个 Razor Page 或由控制器定义的操作。在 `Pages` 文件夹中添加一个名为 `NotFound.cshtml` 的 Razor Page，并添加清单 23-14 所示的内容。

```razor
@page "/noid"

@model NotFoundModel

@using Microsoft.AspNetCore.Mvc.RazorPages

@using WebApp.Models;

未找到

# 无匹配 ID

@foreach (Product p in Model.Products) {

@p.Name (ID: @p.ProductId)

}

@functions {

public class NotFoundModel: PageModel {

private DataContext context;

public IEnumerable Products { get; set; }

= Enumerable.Empty<Product>();

public NotFoundModel(DataContext ctx) {

context = ctx;

}

public void OnGetAsync(long id = 1) {

Products = context.Products;

}

}

}
```

清单 23-14：`Pages` 文件夹中 `NotFound.cshtml` 文件的内容

`@page` 指令覆盖了路由约定，使此 Razor 页面能够处理 `/noid` URL 路径。页面模型类使用 Entity Framework Core 上下文对象查询数据库，并显示数据库中产品名称和键值的列表。

在清单 23-15 中，我更新了 `IndexModel` 类的处理方法，当收到与数据库中 `Product` 对象不匹配的请求时，将用户重定向到 `NotFound` 页面。

```csharp
using Microsoft.AspNetCore.Mvc.RazorPages;

using WebApp.Models;

using Microsoft.AspNetCore.Mvc;

namespace WebApp.Pages {

public class IndexModel : PageModel {

private DataContext context;

public Product? Product { get; set; }

public IndexModel(DataContext ctx) {

context = ctx;

}

public async Task OnGetAsync(long id = 1) {

Product = await context.Products.FindAsync(id);

if (Product == null) {

return RedirectToPage("NotFound");

}

return Page();

}

}

}
```

清单 23-15：在 `Pages` 文件夹的 `Index.cshtml.cs` 文件中使用重定向

`RedirectToPage` 方法生成一个操作结果，将客户端重定向到另一个 Razor 页面。目标页面的名称不带文件扩展名，任何文件夹结构都相对于 `Pages` 文件夹指定。要测试重定向，请重启 ASP.NET Core 并请求 `http://localhost:5000/index/500`，这将为 `id` 段变量提供值 500，且与数据库中的任何内容都不匹配。浏览器将被重定向，并产生如图 23-10 所示的结果。

![图 23-10](img/338050_9_En_23_Fig10_HTML.jpg)

图 23-10：重定向到另一个 Razor 页面

请注意，路由系统用于生成客户端重定向到的 URL，该 URL 使用 `@page` 指令指定的路由模式。在此示例中，`RedirectToPage` 方法的参数是 `NotFound`，但这已被转换为重定向到清单 23-14 中 `@page` 指令指定的 `/noid` 路径。

## 处理多种 HTTP 方法

Razor 页面可以定义响应不同 HTTP 方法的处理程序方法。最常见的组合是支持 GET 和 POST 方法，允许用户查看和编辑数据。为了演示，向 `Pages` 文件夹添加一个名为 `Editor.cshtml` 的 Razor 页面，并添加清单 23-16 所示的内容。

> **注意：** 我尽可能简化了这个示例，但 ASP.NET Core 有出色的功能用于创建 HTML 表单以及接收提交的数据，如第 31 章所述。

```razor
@page "{id:long}"

@model EditorModel

<h5 class="bg-primary text-white text-center p-2">编辑器</h5>

<form method="post">

    <div class="form-group">

        <label>名称</label>

        <input class="form-control" disabled value="@Model.Product?.Name" />

    </div>

    <div class="form-group">

        <label>价格</label>

        <input name="price" class="form-control" value="@Model.Product?.Price" />

    </div>
```

## 清单 23-16：`WebApps/Pages` 文件夹中 `Editor.cshtml` 文件的内容

```html
@Html.AntiForgeryToken()

<button type="submit" class="btn btn-primary mt-2">提交</button>

</form>
```

Razor 页面视图中的元素创建了一个简单的 HTML 表单，向用户展示一个包含 `Product` 对象 `Price` 属性值的输入元素。`form` 元素定义时没有 `action` 属性，这意味着当用户点击提交按钮时，浏览器将向 Razor 页面的 URL 发送 POST 请求。

> **注意：** 清单 23-16 中的 `@Html.AntiForgeryToken()` 表达式向 HTML 表单添加了一个隐藏表单字段，ASP.NET Core 使用它来防范跨站请求伪造（CSRF）攻击。我将在第 27 章解释此功能的工作原理，但对于本章，只需知道不包含此表单字段的 POST 请求将被拒绝即可。

如果你使用的是 Visual Studio，请在解决方案资源管理器中展开 `Editor.cshtml` 项以显示 `Editor.cshtml.cs` 类文件，并将其内容替换为清单 23-17 所示的代码。如果你使用的是 Visual Studio Code，请向 `WebApp/Pages` 文件夹添加一个名为 `Editor.cshtml.cs` 的文件，并用它来定义清单 23-17 所示的类。

## 清单 23-17：`Pages` 文件夹中 `Editor.cshtml.cs` 文件的内容

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;
using WebApp.Models;

namespace WebApp.Pages {
    public class EditorModel : PageModel {
        private DataContext context;
        public Product? Product { get; set; }

        public EditorModel(DataContext ctx) {
            context = ctx;
        }

        public async Task OnGetAsync(long id) {
            Product = await context.Products.FindAsync(id);
        }

        public async Task OnPostAsync(long id, decimal price) {
            Product? p = await context.Products.FindAsync(id);
            if (p != null) {
                p.Price = price;
            }
            await context.SaveChangesAsync();
            return RedirectToPage();
        }
    }
}
```

页面模型类定义了两个处理程序方法，方法名称告诉 Razor Pages 框架每个方法处理哪种 HTTP 方法。`OnGetAsync` 方法用于处理 GET 请求，它通过查找 `Product` 对象来实现，该对象的详细信息由视图显示。`OnPostAsync` 方法用于处理 POST 请求，当用户提交 HTML 表单时，浏览器将发送此请求。`OnPostAsync` 方法的参数从请求中获取，因此 `id` 值从 URL 路由中获取，`price` 值从表单中获取。（从表单中提取数据的模型绑定功能在第 28 章中描述。）

### 理解 POST 重定向

请注意，`OnPostAsync` 方法中的最后一条语句调用了不带参数的 `RedirectToPage` 方法，该方法将客户端重定向到 Razor 页面的 URL。这看起来可能有些奇怪，但其效果是告诉浏览器向其用于 POST 请求的 URL 发送 GET 请求。这种类型的重定向意味着，如果用户重新加载浏览器，浏览器不会重新提交 POST 请求，从而防止同一操作被意外执行多次。

要查看页面模型类如何处理不同的 HTTP 方法，请重启 ASP.NET Core 并使用浏览器导航到 `http://localhost:5000/editor/1`。编辑字段将价格设置为 100，然后点击提交按钮。浏览器将发送一个由 `OnPostAsync` 方法处理的 POST 请求。数据库将被更新，浏览器将被重定向，以便显示更新后的数据，如图 23-11 所示。

![图 23-11](img/338050_9_En_23_Fig11_HTML.png)

图 23-11：处理多种 HTTP 方法

### 选择处理程序方法

页面模型类可以定义多个处理程序方法，允许请求使用 `handler` 查询字符串参数或路由段变量来选择方法。为了演示此功能，向 `Pages` 文件夹添加一个名为 `HandlerSelector.cshtml` 的 Razor 页面文件，内容如清单 23-18 所示。

## 清单 23-18：`HandlerSelector.cshtml` 文件的内容

```html
@page
@model HandlerSelectorModel
@using Microsoft.AspNetCore.Mvc.RazorPages
@using Microsoft.EntityFrameworkCore

<h5 class="bg-primary text-white text-center p-2">选择器</h5>
<table class="table table-sm table-bordered table-striped">
    <thead>
        <tr>
            <th>名称</th>
            <th>价格</th>
            <th>类别</th>
            <th>供应商</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>@Model.Product?.Name</td>
            <td>@Model.Product?.Price</td>
            <td>@Model.Product?.Category?.Name</td>
            <td>@Model.Product?.Supplier?.Name</td>
        </tr>
    </tbody>
</table>
<a asp-page="HandlerSelector" asp-page-handler="Standard" class="btn btn-primary">标准</a>
<a asp-page="HandlerSelector" asp-page-handler="Related" class="btn btn-secondary">相关</a>
```

### `@functions` 代码块

```csharp
@functions{
    public class HandlerSelectorModel: PageModel {
        private DataContext context;
        public Product? Product { get; set; }

        public HandlerSelectorModel(DataContext ctx) {
            context = ctx;
        }

        public async Task OnGetAsync(long id = 1) {
            Product = await context.Products.FindAsync(id);
        }

        public async Task OnGetRelatedAsync(long id = 1) {
            Product = await context.Products
                .Include(p => p.Supplier)
                .Include(p => p.Category)
                .FirstOrDefaultAsync(p => p.ProductId == id);

            if (Product != null && Product.Supplier != null) {
                Product.Supplier.Products = null;
            }
            if (Product != null && Product.Category != null) {
                Product.Category.Products = null;
            }
        }
    }
}
```

**清单 23-18**  
`Pages` 文件夹中 `HandlerSelector.cshtml` 文件的内容

---

此示例中的页面模型类定义了两个处理程序方法：`OnGetAsync` 和 `OnGetRelatedAsync`。默认使用 `OnGetAsync` 方法，你可以通过重启 ASP.NET Core 并使用浏览器请求 `http://localhost:5000/handlerselector` 来验证。该处理程序方法查询数据库并将结果呈现给用户，如图 23-12 左侧所示。

![图 23-12](img/338050_9_En_23_Fig12_HTML.png)

**图 23-12**  
选择处理程序方法

页面渲染的一个锚点元素指向一个包含处理程序查询字符串参数的 URL，如下所示：

```
<a href="/handlerselector?handler=related">相关</a>
```

处理程序方法的名称省略了 `On[method]` 前缀和 `Async` 后缀，因此通过使用 `related` 的处理程序值来选择 `OnGetRelatedAsync` 方法。此替代处理程序方法在其查询中包含相关数据，并向用户呈现额外数据，如图 23-12 右侧所示。

## 理解 Razor Page 视图

Razor Page 的视图部分使用与控制器视图相同的语法，并具有相同的功能。Razor Pages 可以使用全套表达式和功能，例如会话、临时数据和布局。除了使用 `@page` 指令和页面模型类之外，唯一的区别是在配置布局和分部视图等功能时需要一定程度的重复工作，如下面各节所述。

### 为 Razor Pages 创建布局

Razor Pages 的布局创建方式与控制器视图相同，但位于 `Pages/Shared` 文件夹中。如果你使用的是 Visual Studio，请创建 `Pages/Shared` 文件夹，并使用 Razor 布局模板在其中添加一个名为 `_Layout.cshtml` 的文件，其内容如清单 23-19 所示。如果你使用的是 Visual Studio Code，请创建 `Pages/Shared` 文件夹，在新文件夹中创建 `_Layout.cshtml` 文件，并添加清单 23-19 所示的内容。

> **注意**  
> 布局可以创建在使用它们的 Razor Pages 所在的文件夹中，在这种情况下，它们将优先于 `Shared` 文件夹中的文件被使用。

```html
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.Title</title>
</head>
<body>
    <h1>Razor Page</h1>
    @RenderBody()
</body>
</html>
```

**清单 23-19**  
`Pages/Shared` 文件夹中 `_Layout.cshtml` 文件的内容

该布局没有使用任何特定于 Razor Pages 的功能，并且包含与第 22 章中为控制器视图创建布局时相同的元素和表达式。

接下来，使用 Razor View Start 模板在 `Pages` 文件夹中添加一个名为 `_ViewStart.cshtml` 的文件。Visual Studio 将创建该文件，其内容如清单 23-20 所示。如果你使用的是 Visual Studio Code，请创建 `_ViewStart.cshtml` 文件并添加清单 23-20 所示的内容。

```csharp
@{
    Layout = "_Layout";
}
```

**清单 23-20**  
`Pages` 文件夹中 `_ViewStart.cshtml` 文件的内容

从 Razor Pages 生成的 C# 类派生自 `Page` 类，该类提供了视图启动文件使用的 `Layout` 属性，其用途与控制器视图使用的相同。在清单 23-21 中，我更新了 `Index` 页面，移除了将由布局提供的元素。

```html
@page "{id:long?}"
@model IndexModel
@Model.Product?.Name
```

**清单 23-21**  
在 `Pages` 文件夹的 `Index.cshtml` 文件中移除元素

使用视图启动文件会将布局应用于所有未覆盖 `Layout` 属性值的页面。在清单 23-22 中，我向 `Editor` 页面添加了一个代码块，使其不使用布局。

```html
@page "{id:long}"
@model EditorModel
@{
    Layout = null;
}
```

**清单 23-22**  
在 `Pages` 文件夹的 `Editor.cshtml` 文件中禁用布局

重启 ASP.NET Core 并使用浏览器请求 `http://localhost:5000/index`，你将看到新布局的效果，如图 23-13 左侧所示。使用浏览器请求 `http://localhost:5000/editor/1`，你将收到未使用布局生成的内容，如图 23-13 右侧所示。

![图 23-13](img/338050_9_En_23_Fig13_HTML.png)

**图 23-13**  
在 Razor Pages 中使用布局

### 在 Razor Pages 中使用分部视图

Razor Pages 可以使用分部视图，这样公共内容就不会重复。本节中的示例依赖于标记帮助器功能，我将在第 25 章中详细描述。对于本章，请将清单 23-23 所示的指令添加到视图导入文件中，该指令启用了用于应用分部视图的自定义 HTML 元素。

```csharp
@namespace WebApp.Pages
@using WebApp.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

**清单 23-23**  
在 `Pages` 文件夹的 `_ViewImports.cshtml` 文件中启用标记帮助器

接下来，在 `Pages/Shared` 文件夹中添加一个名为 `_ProductPartial.cshtml` 的 Razor 视图，并添加清单 23-24 所示的内容。

```html
@model Product
<h2>产品详情</h2>
<div>
    <strong>名称</strong> @Model?.Name
</div>
<div>
    <strong>价格</strong> @Model?.Price
</div>
```

**清单 23-24**  
`Pages/Shared` 文件夹中 `_ProductPartial.cshtml` 文件的内容

请注意，分部视图中没有任何特定于 Razor Pages 的内容。分部视图使用 `@model` 指令接收视图模型对象，不使用 `@page` 指令，也没有页面模型，这两者都是 Razor Pages 特有的。这使得 Razor Pages 可以与 MVC 控制器共享分部视图，如侧边栏所述。

#### 理解分部方法搜索路径

Razor 视图引擎从使用分部视图的 Razor Page 所在的文件夹开始查找。如果没有匹配的文件，则继续在每个父目录中搜索，直到到达 `Pages` 文件夹。例如，对于由 `Pages/App/Data` 文件夹中定义的 Razor Page 使用的分部视图，视图引擎会在 `Pages/App/Data` 文件夹、`Page/App` 文件夹，然后 `Pages` 文件夹中查找。如果未找到文件，搜索将继续到 `Pages/Shared` 文件夹，最后到 `Views/Shared` 文件夹。最后一个搜索位置允许为控制器定义的分部视图被 Razor Pages 使用，这对于避免同时使用 MVC 控制器和 Razor Pages 的应用程序中出现重复内容是一个有用的功能。

分部视图使用 `partial` 元素应用，如清单 23-25 所示，其中 `name` 属性指定视图的名称，`model` 属性提供视图模型。

> **警告**  
> 分部视图通过其 `@model` 指令接收视图模型，而不是页面模型。正因如此，`model` 属性的值是 `Model.Product` 而不仅仅是 `Model`。

```html
@page "{id:long?}"
@model IndexModel
<partial name="_ProductPartial" model="Model.Product" />
@Model.Product?.Name
```

**清单 23-25**  
在 `Pages` 文件夹的 `Index.cshtml` 文件中使用分部视图

当 Razor 页面用于处理响应时，分部视图的内容会被合并到响应中。重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/index`，响应将包含分部视图中定义的表格，如图 23-14 所示。

![](img/338050_9_En_23_Fig14_HTML.png)

**图 23-14** 使用分部视图

## 创建无页面模型的 Razor 页面

如果 Razor 页面只是向用户展示数据，结果可以是一个页面模型类，它仅声明一个构造函数依赖项来设置视图中使用的属性。为了理解这种模式，请在 `WebApp/Pages` 文件夹中添加一个名为 `Data.cshtml` 的 Razor 页面，其内容如清单 23-26 所示。

```
@page
@model DataPageModel
@using Microsoft.AspNetCore.Mvc.RazorPages
Categories

@foreach (Category c in Model.Categories) {
@c.Name
}

@functions {
public class DataPageModel : PageModel {
private DataContext context;
public IEnumerable Categories { get; set; }
= Enumerable.Empty<Category>();
public DataPageModel(DataContext ctx) {
context = ctx;
}
public void OnGet() {
Categories = context.Categories;
}
}
}
```

**清单 23-26** `Pages` 文件夹中 `Data.cshtml` 文件的内容

此示例中的页面模型不转换数据、不执行计算，除了通过依赖注入让视图访问数据外，不做任何其他事情。为了避免这种仅用于访问服务的页面模型模式，可以使用 `@inject` 指令在视图中直接获取服务，而无需页面模型，如清单 23-27 所示。

**警告**

`@inject` 指令应谨慎使用，并且仅在页面模型类除了提供对服务的访问之外没有其他价值时才使用。在所有其他情况下，使用页面模型类更易于管理和维护。

```
@page
@inject DataContext context;
Categories

@foreach (Category c in context.Categories) {
@c.Name
}
```

**清单 23-27** 在 `Pages` 文件夹的 `Data.cshtml` 文件中访问服务

`@inject` 表达式指定了服务类型以及访问该服务所使用的名称。在此示例中，服务类型是 `DataContext`，访问它的名称是 `context`。在视图中，`@foreach` 表达式为 `DataContext.Categories` 属性返回的每个对象生成元素。由于此示例中没有页面模型，我移除了 `@page` 和 `@using` 指令。重启 ASP.NET Core，并使用浏览器导航到 `http://localhost:5000/data`，您将看到如图 23-15 所示的响应。

![](img/338050_9_En_23_Fig15_HTML.jpg)

**图 23-15** 使用无页面模型的 Razor 页面

## 本章小结

在本章中，我介绍了 Razor 页面，并解释了它们与控制器和视图的区别。我向您展示了如何在同一个文件中定义内容和代码，如何使用代码隐藏文件，以及页面模型如何为最重要的 Razor 页面功能提供基础。在下一章中，我将介绍视图组件功能。

# 24. 使用视图组件

在本章中，我将描述*视图组件*，它们是提供类似操作逻辑以支持分部视图的类；这意味着视图组件提供要嵌入到视图中的复杂内容，同时使支持它的 C# 代码易于维护。表 24-1 将视图组件置于上下文中。

**表 24-1** 视图组件的背景信息

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 视图组件是提供应用程序逻辑以支持分部视图，或将 HTML 或 JSON 数据的小片段注入到父视图中的类。 |
| 它们为什么有用？ | 如果没有视图组件，就很难以一种易于维护的方式创建嵌入式功能，例如购物篮或登录面板。 |
| 如何使用它们？ | 视图组件通常派生自 `ViewComponent` 类，并使用自定义的 `vc` HTML 元素或 `@await Component.InvokeAsync` 表达式在父视图中应用。 |
| 是否有任何陷阱或限制？ | 视图组件是一个简单且可预测的功能。主要的陷阱是不使用它们，而试图在难以测试和维护的视图中包含应用程序逻辑。 |
| 是否有替代方案？ | 您可以将数据访问和处理逻辑直接放在分部视图中，但结果难以处理且难以维护。 |

表 24-2 总结了本章内容。

**表 24-2** 本章总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 创建可重用的代码和内容单元 | 定义一个视图组件。 | 7–13 |
| 从视图组件创建响应 | 使用 `IViewComponentResult` 实现类之一。 | 14–18 |
| 获取上下文数据 | 使用从基类继承的属性，或使用 `Invoke` 或 `InvokeAsync` 方法的参数。 | 19–25 |
| 异步生成视图组件响应 | 重写 `InvokeAsync` 方法。 | 26–28 |
| 将视图组件集成到另一个端点 | 创建混合控制器或 Razor 页面。 | 29–36 |

## 本章准备工作

本章使用第 23 章的 `WebApp` 项目。为准备本章，请在 `WebApp/Models` 文件夹中添加一个名为 `City.cs` 的类文件，其内容如清单 24-1 所示。

**提示**

您可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```
namespace WebApp.Models {
public class City {
public string? Name { get; set; }
public string? Country { get; set; }
public int? Population { get; set; }
}
}
```

**清单 24-1** `Models` 文件夹中 `City.cs` 文件的内容

在 `WebApp/Models` 文件夹中添加一个名为 `CitiesData.cs` 的类，其内容如清单 24-2 所示。

```
namespace WebApp.Models {
public class CitiesData {
private List<City> cities = new List<City> {
new City { Name = "London", Country = "UK", Population = 8539000},
new City { Name = "New York", Country = "USA", Population = 8406000 },
new City { Name = "San Jose", Country = "USA", Population = 998537 },
new City { Name = "Paris", Country = "France", Population = 2244000 }
};
public IEnumerable<City> Cities => cities;
public void AddCity(City newCity) {
cities.Add(newCity);
}
}
}
```

**清单 24-2** `WebApp/Models` 文件夹中 `CitiesData.cs` 文件的内容

`CitiesData` 类提供对 `City` 对象集合的访问，并提供一个 `AddCity` 方法，用于向集合中添加新对象。将清单 24-3 中所示的语句添加到 `Program.cs` 文件中，以便为 `CitiesData` 类创建一个服务。

```markdown
# 在 WebApp 文件夹的 Program.cs 文件中定义服务

```csharp
using Microsoft.EntityFrameworkCore;
using WebApp.Models;
using Microsoft.AspNetCore.Mvc.RazorPages;
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDbContext(opts => {
opts.UseSqlServer(builder.Configuration[
"ConnectionStrings:ProductConnection"]);
opts.EnableSensitiveDataLogging(true);
});
builder.Services.AddControllersWithViews();
builder.Services.AddRazorPages();
builder.Services.AddDistributedMemoryCache();
builder.Services.AddSession(options => {
options.Cookie.IsEssential = true;
});
builder.Services.Configure(opts => {
opts.Conventions.AddPageRoute("/Index", "/extra/page/{id:long?}");
});
builder.Services.AddSingleton();
var app = builder.Build();
app.UseStaticFiles();
app.UseSession();
app.MapControllers();
app.MapDefaultControllerRoute();
app.MapRazorPages();
var context = app.Services.CreateScope().ServiceProvider
.GetRequiredService();
SeedData.SeedDatabase(context);
app.Run();
```

**清单 24-3** 在 `WebApp` 文件夹的 `Program.cs` 文件中定义服务

新语句使用 `AddSingleton` 方法创建了一个 `CitiesData` 服务。该服务没有接口/实现分离，我创建它是为了轻松分发一个共享的 `CitiesData` 对象。

向 `WebApp/Pages` 文件夹添加一个名为 `Cities.cshtml` 的 Razor 页面，并添加清单 24-4 所示的内容。

```csharp
@page
@inject CitiesData Data

@foreach (City c in Data.Cities) {

@c.Name
@c.Country
@c.Population

}
```

**清单 24-4** `Pages` 文件夹中 `Cities.cshtml` 文件的内容

## 删除数据库

打开一个新的 PowerShell 命令提示符，导航到包含 `WebApp.csproj` 文件的文件夹，然后运行清单 24-5 所示的命令来删除数据库。

```bash
dotnet ef database drop --force
```

**清单 24-5** 删除数据库

## 运行示例应用程序

使用 PowerShell 命令提示符运行清单 24-6 所示的命令。

```bash
dotnet run
```

**清单 24-6** 运行示例应用程序

数据库将在应用程序启动时作为一部分进行种子数据填充。一旦 ASP.NET Core 运行起来，使用 Web 浏览器请求 `http://localhost:5000/cities`，将产生如图 24-1 所示的响应。

![图 24-1](img/338050_9_En_24_Fig1_HTML.jpg)

**图 24-1** 运行示例应用程序

## 理解视图组件

应用程序通常需要在视图中嵌入与应用程序主要目的无关的内容。常见的例子包括站点导航工具和让用户无需访问单独页面即可登录的身份验证面板。这类功能的数据不属于从操作方法或页面模型传递到视图的模型数据。正是出于这个原因，我在示例项目中创建了两个数据源：我将显示一些使用 `City` 数据生成的内容，这在接收来自 Entity Framework Core 仓库及其包含的 `Product`、`Category` 和 `Supplier` 对象的数据的视图中是不容易做到的。

分部视图用于创建视图中需要的可重用标记，避免在应用程序的多个位置重复相同的内容。分部视图是一个有用的功能，但它们只包含 HTML 和 Razor 指令的片段，并且它们操作的数据是从父视图接收的。如果你需要显示不同的数据，那么你就会遇到问题。你可以直接从分部视图访问所需的数据，但这会破坏开发模型，并导致应用程序难以理解和维护。或者，你可以扩展应用程序使用的视图模型，使其包含所需的数据，但这意味着你必须更改每个操作方法，这使得难以隔离操作方法的功能以进行有效的维护和测试。

这就是视图组件发挥作用的地方。视图组件是一个 C# 类，它独立于操作方法或 Razor 页面，为分部视图提供其所需的数据。在这方面，可以将视图组件视为一个专门的操作或页面，但它仅用于为分部视图提供数据；它不能接收 HTTP 请求，并且它提供的内容将始终包含在父视图中。

## 创建和使用视图组件

视图组件是任何名称以 `ViewComponent` 结尾并定义了 `Invoke` 或 `InvokeAsync` 方法的类，或者是任何派生自 `ViewComponent` 基类的类，或者是已使用 `ViewComponent` 属性修饰的类。我将在“获取上下文数据”部分演示该属性的使用，但本章中的其他示例依赖于基类。

视图组件可以在项目中的任何位置定义，但惯例是将它们分组到一个名为 `Components` 的文件夹中。创建 `WebApp/Components` 文件夹，并向其中添加一个名为 `CitySummary.cs` 的类文件，其内容如清单 24-7 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;

namespace WebApp.Components {
    public class CitySummary : ViewComponent {
        private CitiesData data;

        public CitySummary(CitiesData cdata) {
            data = cdata;
        }

        public string Invoke() {
            return $"{data.Cities.Count()} cities, "
                + $"{data.Cities.Sum(c => c.Population)} people";
        }
    }
}
```

**清单 24-7** `Components` 文件夹中 `CitySummary.cs` 文件的内容

视图组件可以利用依赖注入来接收它们所需的服务。在此示例中，视图组件声明了对 `CitiesData` 类的依赖，然后在 `Invoke` 方法中使用该类来创建一个包含城市数量和人口总数的 `string`。

## 应用视图组件

视图组件可以通过两种不同的方式应用。第一种技术是使用添加到从视图和 Razor 页面生成的 C# 类中的 `Component` 属性。此属性返回一个实现 `IViewComponentHelper` 接口的对象，该接口提供了 `InvokeAsync` 方法。清单 24-8 使用此技术在 `Views/Home` 文件夹的 `Index.cshtml` 文件中应用视图组件。

```cshtml
@model Product
@{
    Layout = "_Layout";
    ViewBag.Title = ViewBag.Title ?? "Product Table";
}
@section Header {
    Product Information
}
Name@Model?.Name

Price
@Model?.Price.ToString("c")

Category ID@Model?.CategoryId
@section Footer {
    @(((Model?.Price / ViewBag.AveragePrice)
    * 100).ToString("F2"))% of average price
}
@section Summary {

    @await Component.InvokeAsync("CitySummary")

}
```

**清单 24-8** 在 `Views/Home` 文件夹的 `Index.cshtml` 文件中使用视图组件
```

# 视图组件

视图组件通过 `Component.InvokeAsync` 方法应用，并以视图组件类的名称作为参数。这种技术的语法可能令人困惑。视图组件类根据其工作是同步还是异步执行，分别定义 `Invoke` 或 `InvokeAsync` 方法。但无论视图组件定义的是 `Invoke` 方法（其操作完全同步），都始终使用 `Component.InvokeAsync` 方法。

为了将视图组件的命名空间添加到视图包含的列表中，我在 `Views` 文件夹的 `_ViewImports.json` 文件中添加了清单 24-9 所示的语句。

```cs
@using WebApp.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
@using WebApp.Components
```

**清单 24-9** 在 `Views` 文件夹的 `_ViewImports.json` 文件中添加命名空间

重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/home/index/1`，将产生如图 24-2 所示的结果。

![图 24-2](img/338050_9_En_24_Fig2_HTML.jpg)

**图 24-2** 使用视图组件

## 使用标记帮助器应用视图组件

Razor 视图和页面可以包含标记帮助器，这些是由 C# 类管理的自定义 HTML 元素。我将在第 25 章详细解释标记帮助器的工作原理，但视图组件可以通过实现为标记帮助器的 HTML 元素来应用。要启用此功能，请将清单 24-10 所示的指令添加到 `Views` 文件夹的 `_ViewImports.cshtml` 文件中。

> **注意**
>
> 视图组件只能在控制器视图或 Razor 页面中使用，不能直接用于处理请求。

```cs
@using WebApp.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
@using WebApp.Components
@addTagHelper *, WebApp
```

**清单 24-10** 在 `Views` 文件夹的 `_ViewImports.cshtml` 文件中配置标记帮助器

新指令为示例项目添加了标记帮助器支持，该支持通过名称指定，本例中为 `WebApp`。在清单 24-11 中，我使用了自定义 HTML 元素来应用视图组件。

```cs
@model Product
@{
    Layout = "_Layout";
    ViewBag.Title = ViewBag.Title ?? "Product Table";
}
@section Header {
    Product Information
}
Name@Model?.Name

Price
@Model?.Price.ToString("c")

Category ID@Model?.CategoryId
@section Footer {
    @(((Model?.Price / ViewBag.AveragePrice)
    * 100).ToString("F2"))% of average price
}
@section Summary {

}
```

**清单 24-11** 在 `Views/Home` 文件夹的 `Index.cshtml` 文件中应用视图组件

自定义元素的标签是 `vc`，后跟冒号，再跟视图组件类的名称（该名称会转换为短横线命名法）。类名中的每个大写字母都会转换为小写，并用连字符分隔，因此 `CitySummary` 变为 `city-summary`，并且使用 `vc:city-summary` 元素应用 `CitySummary` 视图组件。

## 在 Razor 页面中应用视图组件

Razor 页面以相同的方式使用视图组件，既可以通过 `Component` 属性，也可以通过自定义 HTML 元素。由于 Razor 页面有自己的视图导入文件，因此需要单独的 `@addTagHelper` 指令，如清单 24-12 所示。

```cs
@namespace WebApp.Pages
@using WebApp.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
@addTagHelper *, WebApp
```

**清单 24-12** 在 `Pages` 文件夹的 `_ViewImports.cshtml` 文件中添加指令

清单 24-13 将 `CitySummary` 视图组件应用于 `Data` 页面。

```cs
@page
@inject DataContext context;
Categories

@foreach (Category c in context.Categories) {
    @c.Name
}
```

**清单 24-13** 在 `Pages` 文件夹的 `Data.cshtml` 文件中使用视图组件

使用浏览器请求 `http://localhost:5000/data`，您将看到如图 24-3 所示的响应，该响应在数据库中的类别旁边显示了城市数据。

![图 24-3](img/338050_9_En_24_Fig3_HTML.jpg)

**图 24-3** 在 Razor 页面中使用视图组件

## 理解视图组件结果

将简单的字符串值插入视图或页面的功能并非特别有用，但幸运的是，视图组件的能力远不止于此。通过让 `Invoke` 或 `InvokeAsync` 方法返回一个实现 `IViewComponentResult` 接口的对象，可以实现更复杂的效果。有三个内置类实现了 `IViewComponentResult` 接口，它们在表 24-3 中进行了描述，同时还包括 `ViewComponent` 基类提供的用于创建它们的便捷方法。我将在后续章节中描述每种结果类型的使用。

**表 24-3** 内置的 `IViewComponentResult` 实现类

| 名称 | 描述 |
| --- | --- |
| `ViewViewComponentResult` | 此类用于指定一个 Razor 视图，并可附带视图模型数据。此类的实例通过 `View` 方法创建。 |
| `ContentViewComponentResult` | 此类用于指定一个文本结果，该结果将被安全编码以包含在 HTML 文档中。此类的实例通过 `Content` 方法创建。 |
| `HtmlContentViewComponentResult` | 此类用于指定一段 HTML 片段，该片段将直接包含在 HTML 文档中，无需进一步编码。没有 `ViewComponent` 方法用于创建此类型的结果。 |

有两种结果类型有特殊处理。如果视图组件返回一个 `string`，则用它来创建一个 `ContentViewComponentResult` 对象，这正是我在前面的示例中所依赖的。如果视图组件返回一个 `IHtmlContent` 对象，则用它来创建一个 `HtmlContentViewComponentResult` 对象。

### 返回分部视图

最有用的响应是名称略显笨拙的 `ViewViewComponentResult` 对象，它告诉 Razor 渲染一个分部视图并将结果包含在父视图中。`ViewComponent` 基类提供了 `View` 方法来创建 `ViewViewComponentResult` 对象，并且有四个版本的方法可用，如表 24-4 所述。

**表 24-4** `ViewComponent.View` 方法

| 名称 | 描述 |
| --- | --- |
| `View()` | 使用此方法选择视图组件的默认视图，并且不提供视图模型。 |
| `View(model)` | 使用此方法选择默认视图，并将指定的对象用作视图模型。 |
| `View(viewName)` | 使用此方法选择指定的视图，并且不提供视图模型。 |
| `View(viewName, model)` | 使用此方法选择指定的视图，并将指定的对象用作视图模型。 |

这些方法对应于 `Controller` 基类提供的方法，并且使用方式大致相同。要创建一个视图组件可以使用的视图模型类，请将一个名为 `CityViewModel.cs` 的类文件添加到 `WebApp/Models` 文件夹，并使用它来定义清单 24-14 中所示的类。

```csharp
namespace WebApp.Models {
public class CityViewModel {
public int? Cities { get; set; }
public int? Population { get; set; }
}
}
```

**清单 24-14** — `Models` 文件夹中 `CityViewModel.cs` 文件的内容

**清单 24-15** 修改了 `CitySummary` 视图组件的 `Invoke` 方法，使其使用 `View` 方法来选择一个分部视图，并通过 `CityViewModel` 对象提供视图数据。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;
namespace WebApp.Components {
public class CitySummary : ViewComponent {
private CitiesData data;
public CitySummary(CitiesData cdata) {
data = cdata;
}
public IViewComponentResult Invoke() {
return View(new CityViewModel {
Cities = data.Cities.Count(),
Population = data.Cities.Sum(c => c.Population)
});
}
}
}
```

**清单 24-15** — `Components` 文件夹中 `CitySummary.cs` 文件中的视图选择

目前该视图组件还没有可用的视图，但由此产生的错误信息会揭示所搜索的位置。重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/home/index/1`，以查看当视图组件与控制器一起使用时搜索的位置。请求 `http://localhost:5000/data` 以查看当视图组件与 Razor 页面一起使用时搜索的位置。图 24-4 显示了这两个响应。

![图 24-4](img/338050_9_En_24_Fig4_HTML.png)

**图 24-4** — 视图组件视图的搜索位置

当视图组件调用 `View` 方法而未指定名称时，Razor 会搜索名为 `Default.cshtml` 的视图。如果视图组件与控制器一起使用，则搜索位置如下：

*   `/Views/[controller]/Components/[viewcomponent]/Default.cshtml`
*   `/Views/Shared/Components/[viewcomponent]/Default.cshtml`
*   `/Pages/Shared/Components/[viewcomponent]/Default.cshtml`

例如，当通过 `Home` 控制器选择的视图渲染 `CitySummary` 组件时，`[controller]` 为 `Home`，`[viewcomponent]` 为 `CitySummary`，这意味着第一个搜索位置是 `/Views/Home/Components/CitySummary/Default.cshtml`。如果视图组件与 Razor 页面一起使用，则搜索位置如下：

*   `/Pages/Components/[viewcomponent]/Default.cshtml`
*   `/Pages/Shared/Components/[viewcomponent]/Default.cshtml`
*   `/Views/Shared/Components/[viewcomponent]/Default.cshtml`

如果 Razor 页面的搜索路径不包含页面名称，但 Razor 页面定义在子文件夹中，那么 Razor 视图引擎将在相对于 Razor 页面定义位置的 `Components/[viewcomponent]` 文件夹中查找视图，并沿着文件夹层级向上查找，直到找到视图或到达 `Pages` 文件夹。

> **提示**
> 请注意，在 Razor 页面中使用的视图组件会找到定义在 `Views/Shared/Components` 文件夹中的视图，而在控制器中定义的视图组件会找到 `Pages/Shared/Components` 文件夹中的视图。这意味着当视图组件被控制器和 Razor 页面共同使用时，您无需重复创建视图。

创建 `WebApp/Views/Shared/Components/CitySummary` 文件夹，并向其中添加一个名为 `Default.cshtml` 的 Razor 视图，其内容如清单 24-16 所示。

```razor
@model CityViewModel

Cities Summary

Cities:

@Model?.Cities

Population:

@Model?.Population?.ToString("#,###")
```

**清单 24-16** — `Views/Shared/Components/CitySummary` 文件夹中的 `Default.cshtml` 文件

视图组件的视图与分部视图类似，使用 `@model` 指令设置视图模型对象的类型。此视图从其视图组件接收一个 `CityViewModel` 对象，该对象用于填充 HTML 表格中的单元格。重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/home/index/1` 和 `http://localhost:5000/data`，您将看到该视图被整合到响应中，如图 24-5 所示。

![图 24-5](img/338050_9_En_24_Fig5_HTML.png)

**图 24-5** — 在视图组件中使用视图

## 返回 HTML 片段

`ContentViewComponentResult` 类用于在不使用视图的情况下将 HTML 片段包含到父视图中。`ContentViewComponentResult` 类的实例是通过继承自 `ViewComponent` 基类的 `Content` 方法创建的，该方法接受一个 `string` 值。清单 24-17 演示了 `Content` 方法的使用。

> **提示**
> 除了 `Content` 方法之外，`Invoke` 方法还可以返回一个 `string`，该字符串会自动转换为 `ContentViewComponentResult`。这是我在最初定义视图组件时采用的方法。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;
namespace WebApp.Components {
public class CitySummary : ViewComponent {
private CitiesData data;
public CitySummary(CitiesData cdata) {
data = cdata;
}
public IViewComponentResult Invoke() {
return Content("This is a string");
}
}
}
```

**清单 24-17** — `Components` 文件夹中 `CitySummary.cs` 文件里 `Content` 方法的使用

`Content` 方法接收的字符串会被编码，以确保其安全地包含在 HTML 文档中。这在处理由用户或外部系统提供的内容时尤其重要，因为它可以防止 JavaScript 内容被嵌入到应用程序生成的 HTML 中。

在此示例中，我传递给 `Content` 方法的 `string` 包含一些基本的 HTML 标签。重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/home/index/1`。响应将包含编码后的 HTML 片段，如图 24-6 所示。

![图 24-6](img/338050_9_En_24_Fig6_HTML.jpg)

**图 24-6** — 使用视图组件返回编码后的 HTML 片段

如果您查看视图组件生成的 HTML，您会看到尖括号已被替换，以便浏览器不会将内容解释为 HTML 元素，如下所示：

```html
...
This is a &lt;h3&gt;&lt;i&gt;string&lt;/i&gt;&lt;/h3&gt;
...
```

如果您信任内容的来源并希望将其解释为 HTML，则无需对内容进行编码。`Content` 方法始终对其参数进行编码，因此您必须直接创建 `HtmlContentViewComponentResult` 对象，并向其构造函数提供一个 `HtmlString` 对象。该对象表示一个您已知可以安全显示的字符串，无论是因为它来自您信任的源，还是因为您确信它已经被编码，如清单 24-18 所示。

```markdown
## 获取上下文数据

关于当前请求和父视图的详细信息，通过 `ViewComponent` 基类定义的属性提供给视图组件，如表 24-5 所述。

**表 24-5** `ViewComponentContext` 属性

| 名称 | 描述 |
| --- | --- |
| `HttpContext` | 此属性返回一个 `HttpContext` 对象，描述当前请求和正在准备的响应。 |
| `Request` | 此属性返回一个 `HttpRequest` 对象，描述当前 HTTP 请求。 |
| `User` | 此属性返回一个 `IPrincipal` 对象，描述当前用户，如第 37 章和第 38 章所述。 |
| `RouteData` | 此属性返回一个 `RouteData` 对象，描述当前请求的路由数据。 |
| `ViewBag` | 此属性返回 `dynamic` 视图包对象，可用于在视图组件和视图之间传递数据，如第 22 章所述。 |
| `ModelState` | 此属性返回一个 `ModelStateDictionary`，提供模型绑定过程的详细信息，如第 29 章所述。 |
| `ViewData` | 此属性返回一个 `ViewDataDictionary`，提供对为视图组件提供的视图数据的访问。 |

上下文数据可以以任何有助于视图组件完成工作的方式使用，包括改变数据选择方式或渲染不同的内容或视图。很难设计出一个使用视图组件中上下文数据的代表性示例，因为它解决的问题因项目而异。在清单 24-19 中，我检查请求的路由数据，以确定路由模式是否包含控制器段变量，这表示将由控制器和视图处理的请求。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;
using Microsoft.AspNetCore.Mvc.ViewComponents;
using Microsoft.AspNetCore.Html;
namespace WebApp.Components {
public class CitySummary : ViewComponent {
private CitiesData data;
public CitySummary(CitiesData cdata) {
data = cdata;
}
public string Invoke() {
if (RouteData.Values["controller"] != null) {
return "Controller Request";
} else {
return "Razor Page Request";
}
}
}
}
```

清单 24-19 在 `Components` 文件夹的 `CitySummary.cs` 文件中使用请求数据

重启 ASP.NET Core，使用浏览器请求 `http://localhost:5000/home/index/1` 和 `http://localhost:5000/data`，你将看到视图组件改变了其输出，如图 24-8 所示。

![img/338050_9_En_24_Fig8_HTML.png](img/338050_9_En_24_Fig8_HTML.png)

图 24-8 在视图组件中使用上下文数据

## 使用参数从父视图提供上下文

父视图可以向视图组件提供额外的上下文数据，为它们提供数据或关于应生成内容的指导。上下文数据通过 `Invoke` 或 `InvokeAsync` 方法接收，如清单 24-20 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;
using Microsoft.AspNetCore.Mvc.ViewComponents;
using Microsoft.AspNetCore.Html;
namespace WebApp.Components {
public class CitySummary : ViewComponent {
private CitiesData data;
public CitySummary(CitiesData cdata) {
data = cdata;
}
public IViewComponentResult Invoke(string themeName) {
ViewBag.Theme = themeName;
return View(new CityViewModel {
Cities = data.Cities.Count(),
Population = data.Cities.Sum(c => c.Population)
});
}
}
}
```

清单 24-20 在 `Components` 文件夹的 `CitySummary.cs` 文件中接收值

`Invoke` 方法定义了一个 `themeName` 参数，该参数通过视图包传递给分部视图，视图包已在第 22 章中描述。清单 24-21 更新了 `Default` 视图，以使用接收到的值来样式化其生成的内容。

```cshtml
@model CityViewModel

Cities Summary

Cities:

@Model?.Cities

Population:

@Model?.Population?.ToString("#,###")

```

清单 24-21 在 `Views/Shared/Components/CitySummary` 文件夹的 `Default.cshtml` 文件中样式化内容

必须始终为视图组件的 `Invoke` 或 `InvokeAsync` 方法定义的所有参数提供值。清单 24-22 在 `Home` 控制器选择的视图中为 `themeName` 参数提供了一个值。

> **提示** 如果你没有为视图组件定义的所有参数提供值，则该视图组件将不会被使用，但不会显示错误消息。如果你没有看到视图组件的任何内容，那么可能的原因是缺少参数值。

```cshtml
@model Product
@{
Layout = "_Layout";
ViewBag.Title = ViewBag.Title ?? "Product Table";
}
@section Header {
Product Information
}
Name@Model?.Name

Price
@Model?.Price.ToString("c")

Category ID@Model?.CategoryId
@section Footer {
@(((Model?.Price / ViewBag.AveragePrice)
* 100).ToString("F2"))% of average price
}
@section Summary {

}
```

清单 24-22 在 `Views/Home` 文件夹的 `Index.cshtml` 文件中提供值

每个参数的名称使用 kebab-case 表示为属性，因此 `theme-name` 属性为 `themeName` 参数提供值。清单 24-23 在 `Data.cshtml` Razor 页面中设置了一个值。

```cshtml
@page
@inject DataContext context;
Categories

@foreach (Category c in context.Categories) {
@c.Name
}

```

清单 24-23 在 `Pages` 文件夹的 `Data.cshtml` 文件中提供值
```

重启 ASP.NET Core，使用浏览器请求 `http://localhost:5000/home/index/1` 和 `http://localhost:5000/data`。视图组件被提供了 `themeName` 参数的不同值，产生如图 24-9 所示的响应。

![](img/338050_9_En_24_Fig9_HTML.png)

**图 24-9** 在视图组件中使用上下文数据

## 使用组件辅助方法提供值

如果你更喜欢使用 `Component.InvokeAsync` 辅助方法应用视图组件，那么你可以使用方法参数提供上下文，如下所示：

```
...

@await Component.InvokeAsync("CitySummary", new { themeName = "danger" })

...
```

`InvokeAsync` 方法的第一个参数是视图组件类的名称。第二个参数是一个对象，其名称对应于视图组件定义的参数。

## 使用默认参数值

可以为 `Invoke` 方法参数定义默认值，如清单 24-24 所示，如果父视图没有提供值，则提供一个回退值。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;
using Microsoft.AspNetCore.Mvc.ViewComponents;
using Microsoft.AspNetCore.Html;
namespace WebApp.Components {
public class CitySummary : ViewComponent {
private CitiesData data;
public CitySummary(CitiesData cdata) {
data = cdata;
}
public IViewComponentResult Invoke(string themeName = "success") {
ViewBag.Theme = themeName;
return View(new CityViewModel {
Cities = data.Cities.Count(),
Population = data.Cities.Sum(c => c.Population)
});
}
}
}
```

**清单 24-24：在 `Components` 文件夹的 `CitySummary.cs` 文件中定义默认值**

默认值为 `success`，如果视图组件在应用时没有 `theme-name` 属性，则会使用该默认值，如清单 24-25 所示。

```razor
@page
@inject DataContext context;
Categories

@foreach (Category c in context.Categories) {
@c.Name
}
```

**清单 24-25：在 `Pages` 文件夹的 `Data.cshtml` 文件中省略属性**

重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/data`。默认值用于选择主题，如图 24-10 所示。

![图 24-10](img/338050_9_En_24_Fig10_HTML.png)

**图 24-10：使用默认值**

## 创建异步视图组件

本章到目前为止的所有示例都是同步视图组件，可以通过它们定义了 `Invoke` 方法来识别。如果你的视图组件依赖于异步 API，那么你可以通过定义一个返回 `Task` 的 `InvokeAsync` 方法来创建异步视图组件。当 Razor 从 `InvokeAsync` 方法接收到 `Task` 时，它会等待其完成，然后将结果插入到主视图中。要创建一个新组件，请在 `Components` 文件夹中添加一个名为 `PageSize.cs` 的类文件，并使用它来定义清单 24-26 中所示的类。

```csharp
using Microsoft.AspNetCore.Mvc;
namespace WebApp.Components {
public class PageSize : ViewComponent {
public async Task InvokeAsync() {
HttpClient client = new HttpClient();
HttpResponseMessage response
= await client.GetAsync("http://apress.com");
return View(response.Content.Headers.ContentLength);
}
}
}
```

**清单 24-26：`Components` 文件夹中 `PageSize.cs` 文件的内容**

`InvokeAsync` 方法使用 `async` 和 `await` 关键字来使用 `HttpClient` 类提供的异步 API，并获取通过向 Apress.com 发送 GET 请求返回的内容长度。该长度被传递给 `View` 方法，该方法会选择与视图组件关联的默认分部视图。

创建 `Views/Shared/Components/PageSize` 文件夹，并向其中添加一个名为 `Default.cshtml` 的 Razor 视图，其内容如清单 24-27 所示。

```razor
@model long
Page size: @Model
```

**清单 24-27：`Views/Shared/Components/PageSize` 文件夹中 `Default.cshtml` 文件的内容**

最后一步是使用该组件，我已在 `Home` 控制器使用的 `Index` 视图中完成了此操作，如清单 24-28 所示。异步视图组件的使用方式无需更改。

```razor
@model Product
@{
Layout = "_Layout";
ViewBag.Title = ViewBag.Title ?? "Product Table";
}
@section Header {
Product Information
}
Name@Model?.Name

Price
@Model?.Price.ToString("c")

Category ID@Model?.CategoryId
@section Footer {
@(((Model?.Price / ViewBag.AveragePrice)
* 100).ToString("F2"))% of average price
}
@section Summary {

}
```

**清单 24-28：在 `Views/Home` 文件夹的 `Index.cshtml` 文件中使用异步组件**

重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/home/index/1`，这将生成一个包含 Apress.com 主页大小的响应，如图 24-11 所示。由于 Apress 网站会频繁更新，你可能会看到不同的数字。

![图 24-11](img/338050_9_En_24_Fig11_HTML.png)

**图 24-11：使用异步组件**

## 创建视图组件类

视图组件通常提供由控制器或 Razor Page 深入处理的功能的摘要或快照。例如，对于汇总购物篮的视图组件，通常会有一个链接指向一个控制器，该控制器提供购物篮中产品的详细列表，并可用于结账和完成购买。

在这种情况下，你可以创建一个既是视图组件又是控制器或 Razor Page 的类。如果你使用的是 Visual Studio，请在解决方案资源管理器中展开 `Cities.cshtml` 项以显示 `Cities.cshtml.cs` 文件，并将其内容替换为清单 24-29 中所示的内容。如果你使用的是 Visual Studio Code，请在 `Pages` 文件夹中添加一个名为 `Cities.cshtml.cs` 的文件，其内容如清单 24-29 所示。

### 清单 24-29：`Pages` 文件夹中 `Cities.cshtml.cs` 文件的内容

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;
using Microsoft.AspNetCore.Mvc.ViewComponents;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using WebApp.Models;
namespace WebApp.Pages {
[ViewComponent(Name = "CitiesPageHybrid")]
public class CitiesModel : PageModel {
public CitiesModel(CitiesData cdata) {
Data = cdata;
}
public CitiesData? Data { get; set; }
[ViewComponentContext]
public ViewComponentContext Context { get; set; } = new();
public IViewComponentResult Invoke() {
return new ViewViewComponentResult() {
ViewData = new ViewDataDictionary(
Context.ViewData,
new CityViewModel {
Cities = Data?.Cities.Count(),
Population = Data?.Cities.Sum(c => c.Population)
})
};
}
}
}
```

此页面模型类使用 `ViewComponent` 属性进行装饰，这允许它被用作视图组件。`Name` 参数指定了视图组件将被应用的名称。由于页面模型不能继承自 `ViewComponent` 基类，因此一个类型为 `ViewComponentContext` 的属性使用 `ViewComponentContext` 属性进行装饰，这表示在调用 `Invoke` 或 `InvokeAsync` 方法之前，应为其分配一个定义表 24-5 中描述属性的对象。`View` 方法不可用，因此我必须创建一个 `ViewViewComponentResult` 对象，该对象依赖于通过装饰属性接收到的上下文对象。清单 24-30 更新了页面的视图部分以使用新的页面模型类。

### 清单 24-30：更新 `Pages` 文件夹中 `Cities.cshtml` 文件的视图

```razor
@page
@model WebApp.Pages.CitiesModel

@foreach (City c in Model.Data?.Cities ?? Enumerable.Empty()) {

@c.Name
@c.Country
@c.Population

}
```

这些更改更新了指令以使用页面模型类。要为混合视图组件创建视图，请创建 `Pages/Shared/Components/CitiesPageHybrid` 文件夹，并向其中添加一个名为 `Default.cshtml` 的 Razor 视图，其内容如清单 24-31 所示。

### 清单 24-31：`Pages/Shared/Components/CitiesPageHybrid` 文件夹中的 `Default.cshtml` 文件

```razor
@model CityViewModel

Hybrid Page Summary

Cities:
@Model?.Cities

Population:

@Model?.Population?.ToString("#,###")
```

清单 24-32 在另一个页面中应用了混合类的视图组件部分。

### 清单 24-32：在 `Pages` 文件夹的 `Data.cshtml` 文件中使用视图组件

```razor
@page
@inject DataContext context;
Categories

@foreach (Category c in context.Categories) {
@c.Name
}
```

混合视图的应用方式与其他视图组件完全相同。重启 ASP.NET Core 后，请求 `http://localhost:5000/cities` 和 `http://localhost:5000/data`，这两个 URL 都由同一个类处理。对于第一个 URL，该类充当页面模型；对于第二个 URL，该类充当视图组件。图 24-12 展示了这两个 URL 的输出结果。

![图 24-12 混合页面模型与视图组件类](img/338050_9_En_24_Fig12_HTML.png)

## 创建混合控制器类

同样的技术也可以应用于控制器。在 `Controllers` 文件夹中添加一个名为 `CitiesController.cs` 的类文件，并添加清单 24-33 中所示的语句。

### 清单 24-33：`Controllers` 文件夹中 `CitiesController.cs` 文件的内容

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.ViewComponents;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using WebApp.Models;
namespace WebApp.Controllers {
[ViewComponent(Name = "CitiesControllerHybrid")]
public class CitiesController : Controller {
private CitiesData data;
public CitiesController(CitiesData cdata) {
data = cdata;
}
public IActionResult Index() {
return View(data.Cities);
}
public IViewComponentResult Invoke() {
return new ViewViewComponentResult() {
ViewData = new ViewDataDictionary(
ViewData,
new CityViewModel {
Cities = data.Cities.Count(),
Population = data.Cities.Sum(c => c.Population)
})
};
}
}
}
```

控制器实例化方式的一个特性意味着，不需要使用 `ViewComponentContext` 特性修饰的属性，并且可以使用从 `Controller` 基类继承的 `ViewData` 属性来创建视图组件结果。

为了给操作方法提供视图，请创建 `Views/Cities` 文件夹，并在其中添加一个名为 `Index.cshtml` 的文件，其内容如清单 24-34 所示。

### 清单 24-34：`Views/Cities` 文件夹中 `Index.cshtml` 文件的内容

```razor
@model IEnumerable
@{
Layout = "_ImportantLayout";
}
@foreach (City c in Model ?? Enumerable.Empty()) {
@c.Name
@c.Country
@c.Population
}
```

为了给视图组件提供视图，请创建 `Views/Shared/Components/CitiesControllerHybrid` 文件夹，并在其中添加一个名为 `Default.cshtml` 的 Razor 视图，其内容如清单 24-35 所示。

### 清单 24-35：`Views/Shared/Components/CitiesControllerHybrid` 文件夹中的 `Default.cshtml` 文件

```razor
@model CityViewModel
混合控制器摘要
城市数量：
@Model?.Cities
总人口：
@Model?.Population?.ToString("#,###")
```

清单 24-36 在 `Data.cshtml` Razor 页面中应用了混合视图组件，替换了上一节中创建的混合类。

### 清单 24-36：在 `Data.cshtml` Razor 页面中使用混合视图组件

```razor
@page
@inject DataContext context;
分类
@foreach (Category c in context.Categories) {
@c.Name
}
```

# 25. 使用标签助手

标签助手是 C# 类，用于转换视图或页面中的 HTML 元素。标签助手的常见用途包括：使用应用程序的路由配置为表单生成 URL、确保特定类型的元素样式一致，以及用常用的内容片段替换自定义的简写元素。在本章中，我将描述标签助手的工作原理以及如何创建和应用自定义标签助手。在第 26 章中，我将介绍内置的标签助手；在第 27 章中，我将使用标签助手来解释如何创建 HTML 表单。表 25-1 将标签助手置于上下文中。

**表 25-1** 标签助手上下文

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 标签助手是操作 HTML 元素的类，可以以某种方式更改它们、用附加内容补充它们，或者完全用新内容替换它们。 |
| 它们为什么有用？ | 标签助手允许使用 C# 逻辑生成或转换视图内容，确保发送给客户端的 HTML 反映应用程序的状态。 |
| 如何使用它们？ | 根据类的名称或使用 `HTMLTargetElement` 特性来选择应用标签助手的 HTML 元素。渲染视图时，元素会被标签助手转换，并包含在发送给客户端的 HTML 中。 |
| 是否有任何陷阱或限制？ | 很容易过度使用标签助手生成复杂的 HTML 内容部分，而这使用第 24 章中描述的视图组件更容易实现。 |
| 是否有替代方案？ | 你不必使用标签助手，但它们使得在 ASP.NET Core 应用程序中生成复杂的 HTML 变得容易。 |

表 25-2 总结了本章内容。

**表 25-2** 本章总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 创建标签助手 | 定义一个派生自 `TagHelper` 类的类。 | 1–7 |
| 控制标签助手的范围 | 更改由 `HtmlTargetElement` 特性指定的元素范围。 | 8–11 |
| 创建被内容替换的自定义 HTML 元素 | 使用简写元素。 | 12, 13 |
| 以编程方式创建元素 | 使用 `TagBuilder` 类。 | 14 |
| 控制内容插入的位置 | 使用前置和追加功能。 | 15–18 |
| 获取上下文数据 | 使用上下文对象。 | 19, 20 |
| 对视图模型或页面模型进行操作 | 使用模型表达式。 | 21–25 |
| 创建协调标签助手 | 使用 `Items` 属性。 | 26, 27 |
| 抑制内容 | 使用 `SuppressOutput` 方法。 | 28, 29 |
| 将标签助手定义为服务 | 创建标签助手组件。 | 30–33 |

## 本章准备工作

本章使用第 24 章中的 WebApp 项目。为准备本章，请将 `Program.cs` 文件的内容替换为清单 25-1 中的内容，移除前面章节中使用的一些配置语句。

**提示**

你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```csharp
using Microsoft.EntityFrameworkCore;
using WebApp.Models;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext(opts => {
    opts.UseSqlServer(builder.Configuration[
        "ConnectionStrings:ProductConnection"]);
    opts.EnableSensitiveDataLogging(true);
});

builder.Services.AddControllersWithViews();
builder.Services.AddRazorPages();
builder.Services.AddSingleton<SeedData>();

var app = builder.Build();

app.UseStaticFiles();
app.MapControllers();
app.MapDefaultControllerRoute();
app.MapRazorPages();

var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService<ProductDbContext>();
SeedData.SeedDatabase(context);

app.Run();
```

清单 25-1 WebApp 文件夹中 `Program.cs` 文件的内容

接下来，将 `Views/Home` 文件夹中 `Index.cshtml` 文件的内容替换为清单 25-2 所示的内容。

```html
@model Product
@{
    Layout = "_SimpleLayout";
}
产品摘要
名称@Model?.Name
价格@Model?.Price.ToString("c")
类别 ID@Model?.CategoryId
```

清单 25-2 `Views/Home` 文件夹中 `Index.cshtml` 文件的内容

清单 25-2 中的视图依赖于一个新的布局。在 `Views/Shared` 文件夹中添加一个名为 `_SimpleLayout.cshtml` 的 Razor 视图文件，其内容如清单 25-3 所示。

```html
@ViewBag.Title
@RenderBody()
```

清单 25-3 `Views/Shared` 文件夹中 `_SimpleLayout.cshtml` 文件的内容

## 删除数据库

打开一个新的 PowerShell 命令提示符，导航到包含 `WebApp.csproj` 文件的文件夹，并运行清单 25-4 所示的命令来删除数据库。

```
dotnet ef database drop --force
```

清单 25-4 删除数据库

## 运行示例应用程序

使用 PowerShell 命令提示符运行清单 25-5 所示的命令。

```
dotnet run
```

清单 25-5 运行示例应用程序

使用浏览器请求 `http://localhost:5000/home`，将产生如图 25-1 所示的响应。

![](img/338050_9_En_25_Fig1_HTML.jpg)

图 25-1 运行示例应用程序

## 创建标签助手

理解标签助手的最佳方式是创建一个，这能揭示它们如何运作以及如何融入 ASP.NET Core 应用程序。在接下来的章节中，我将逐步介绍创建和应用一个标签助手的过程，该助手将为 `tr` 元素设置 Bootstrap CSS 类，以便像这样的元素：

```html
...
<tr tr-color="dark">
    产品摘要
</tr>
...
```

将被转换为：

```html
...
<tr class="table-dark">
    产品摘要
</tr>
...
```

该标签助手将识别 `tr-color` 属性，并使用其值来设置发送到浏览器的元素上的 `class` 属性。这并非最引人注目——或最有用——的转换，但它为解释标签助手如何工作奠定了基础。

### 定义标签助手类

标签助手可以定义在项目的任何位置，但将它们放在一起会更有帮助，因为它们需要先注册才能使用。创建 `WebApp/TagHelpers` 文件夹，并向其中添加一个名为 `TrTagHelper.cs` 的类文件，其代码如清单 25-6 所示。

```csharp
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace WebApp.TagHelpers {
    public class TrTagHelper: TagHelper {
        public string BgColor { get; set; } = "dark";
```

---

**清单 24-36** 在 `Pages` 文件夹的 `Data.cshtml` 文件中应用视图组件

重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/cities/index` 和 `http://localhost:5000/data`。对于第一个 URL，清单 24-36 中的类用作控制器；对于第二个 URL，该类用作视图组件。图 24-13 展示了这两个 URL 的响应结果。

![](img/338050_9_En_24_Fig13_HTML.png)

**图 24-13** 混合控制器与视图组件类

## 本章小结

在本章中，我描述了视图组件功能，该功能允许将正交特性包含在控制器或 Razor 页面使用的视图中。我解释了视图组件的工作原理及其应用方式，并演示了它们产生的不同类型的结果。在本章的最后，我向你展示了如何创建既是视图组件又是控制器或 Razor 页面的类。在下一章中，我将介绍标签助手，它用于转换 HTML 元素。

public string TextColor { get; set; } = "white";

public override void Process(TagHelperContext context,

TagHelperOutput output) {

output.Attributes.SetAttribute("class",

$"bg-{BgColor} text-center text-{TextColor}");

}

}

}

清单 25-6

`TagHelpers` 文件夹中 `TrTagHelper.cs` 文件的内容

```

标签助手派生自 `TagHelper` 类，该类定义在 `Microsoft.AspNetCore.Razor.TagHelpers` 命名空间中。`TagHelper` 类定义了一个 `Process` 方法，子类通过重写该方法来实现转换元素的行为。标签助手的名称由它要转换的元素名称后跟 `TagHelper` 组成。在本例中，类名 `TrTagHelper` 表示这是一个作用于 `tr` 元素的标签助手。标签助手可以应用的元素范围可以通过属性来扩大或缩小，如本章后面所述，但默认行为由类名定义。

**提示：** 可以通过重写 `ProcessAsync` 方法（而不是 `Process` 方法）来创建异步标签助手，但对于大多数助手来说，这并非必需，因为它们往往只对 HTML 元素进行小而集中的更改。你可以在“高级标签助手特性”部分看到一个异步标签助手的示例。

### 接收上下文数据

标签助手通过 `TagHelperContext` 类的实例接收关于它们正在转换的元素的信息，该实例作为参数传递给 `Process` 方法，并定义了表 25-3 中描述的属性。

**表 25-3** `TagHelperContext` 属性

| 名称 | 描述 |
| --- | --- |
| `AllAttributes` | 此属性返回一个只读字典，包含应用于正在转换的元素的属性，可按名称和索引进行索引。 |
| `Items` | 此属性返回一个字典，用于在标签助手之间进行协调，如“在标签助手之间协调”部分所述。 |
| `UniqueId` | 此属性返回正在转换的元素的唯一标识符。 |

虽然你可以通过 `AllAttributes` 字典访问元素属性的详细信息，但更方便的方法是定义一个名称与你感兴趣的属性相对应的属性，如下所示：

```csharp

...

public string BgColor { get; set; } = "dark";

public string TextColor { get; set; } = "white";

...

```

当使用标签助手时，它会检查其定义的属性，并将任何名称与应用于 HTML 元素的属性匹配的属性值赋给它。作为此过程的一部分，属性值将被转换为与 C# 属性的类型匹配，以便 `bool` 属性可以接收 `true` 和 `false` 属性值，`int` 属性可以接收诸如 `1` 和 `2` 之类的数字属性值。没有对应 HTML 元素属性的属性不会被设置，这意味着你应该检查以确保没有处理 `null` 值，或者提供默认值，这是清单 25-6 中采用的方法。

属性名称会自动从默认的 HTML 样式 `bg-color` 转换为 C# 样式 `BgColor`。你可以使用除 `asp-`（微软使用）和 `data-`（保留用于发送到客户端的自定义属性）之外的任何属性前缀。示例标签助手将使用 `bg-color` 和 `text-color` 属性进行配置，这些属性将为 `BgColor` 和 `TextColor` 属性提供值，并用于在 `Process` 方法中配置 `tr` 元素，如下所示：

```csharp

...

output.Attributes.SetAttribute("class",

$"bg-{BgColor} text-center text-{TextColor}");

...

```

**提示：** 使用标签助手属性的 HTML 属性名称并不总能带来可读或易于理解的类。你可以使用 `HtmlAttributeName` 属性来打破属性名称与其所代表的属性之间的关联，该属性可用于指定属性所代表的 HTML 属性。

### 产生输出

`Process` 方法通过配置接收到的 `TagHelperOutput` 对象来转换元素。`TagHelperOutput` 对象最初描述元素在视图中的 HTML 表现形式，并通过表 25-4 中描述的属性和方法进行修改。

**表 25-4 `TagHelperOutput` 的属性和方法**

| 名称 | 描述 |
| --- | --- |
| `TagName` | 该属性用于获取或设置输出元素的标签名称。 |
| `Attributes` | 该属性返回一个包含输出元素属性的字典。 |
| `Content` | 该属性返回一个 `TagHelperContent` 对象，用于设置元素的内容。 |
| `GetChildContentAsync()` | 该异步方法提供对将要转换的元素内容的访问，如“创建简写元素”一节所示。 |
| `PreElement` | 该属性返回一个 `TagHelperContext` 对象，用于在输出元素之前向视图插入内容。参见“前置和追加内容与元素”一节。 |
| `PostElement` | 该属性返回一个 `TagHelperContext` 对象，用于在输出元素之后向视图插入内容。参见“前置和追加内容与元素”一节。 |
| `PreContent` | 该属性返回一个 `TagHelperContext` 对象，用于在输出元素的内容之前插入内容。参见“前置和追加内容与元素”一节。 |
| `PostContent` | 该属性返回一个 `TagHelperContext` 对象，用于在输出元素的内容之后插入内容。参见“前置和追加内容与元素”一节。 |
| `TagMode` | 该属性使用 `TagMode` 枚举中的值指定输出元素的写入方式。参见“创建简写元素”一节。 |
| `SupressOuput()` | 调用此方法将从视图中排除一个元素。参见“抑制输出元素”一节。 |

在 `TrTagHelper` 类中，我使用了 `Attributes` 字典向 HTML 元素添加了一个 `class` 属性，该属性指定了 Bootstrap 样式，包括 `BgColor` 和 `TextColor` 属性的值。其效果是，可以通过将 `bg-color` 和 `text-color` 属性设置为 Bootstrap 名称（如 `primary`、`info` 和 `danger`）来指定 `tr` 元素的背景颜色。

## 注册标签助手

标签助手类必须先使用 `@addTagHelper` 指令注册，然后才能使用。标签助手可以应用的视图或页面集取决于 `@addTagHelper` 指令的使用位置。

对于单个视图或页面，该指令出现在 CSHTML 文件本身中。为了使标签助手更广泛地可用，可以将其添加到视图导入文件中，该文件定义在控制器视图的 `Views` 文件夹和 Razor Pages 的 `Pages` 文件夹中。

我希望本章中创建的标签助手在应用程序中的任何位置都可用，这意味着 `@addTagHelper` 指令被添加到 `Views` 和 `Pages` 文件夹中的 `_ViewImports.cshtml` 文件中。第 24 章中用于应用视图组件的 `vc` 元素就是一个标签助手，这就是为什么启用标签助手所需的指令已经存在于 `_ViewImports.cshtml` 文件中的原因。

```

@using WebApp.Models

@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers

@using WebApp.Components

@addTagHelper *, WebApp

```

参数的第一部分指定标签助手类的名称（支持通配符），第二部分指定定义这些类的程序集的名称。此 `@addTagHelper` 指令使用通配符选择 `WebApp` 程序集中的所有命名空间，其效果是项目中任何位置定义的标签助手都可以在任何控制器视图中使用。在 Razor Pages 的 `Pages` 文件夹中的 `_ViewImports.cshtml` 文件中有一个相同的语句。

```

@namespace WebApp.Pages

@using WebApp.Models

@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers

@addTagHelper *, WebApp

```

另一个 `@addTagHelper` 指令启用了 Microsoft 提供的内置标签助手，这些助手在第 26 章中有描述。

## 使用标签助手

最后一步是使用标签助手来转换元素。在清单 25-7 中，我将属性添加到了 `tr` 元素上，这将应用该标签助手。

```

@model Product

@{

Layout = "_SimpleLayout";

}

Product Summary

Name@Model?.Name

Price@Model?.Price.ToString("c")
```

# `Attributes` 属性

## 缩小标签助手的范围

可以使用`HtmlTargetElement`元素来控制标签助手转换的元素范围，如清单 25-8 所示。

### Listing 25-8

Narrowing Scope in the `TrTagHelper.cs` File in the `TagHelpers` Folder

```csharp
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace WebApp.TagHelpers {

[HtmlTargetElement("tr", Attributes = "bg-color,text-color", ParentTag = "thead")]

public class TrTagHelper : TagHelper {

public string BgColor { get; set; } = "dark";

public string TextColor { get; set; } = "white";

public override void Process(TagHelperContext context,

TagHelperOutput output) {

output.Attributes.SetAttribute("class",

$"bg-{BgColor} text-center text-{TextColor}");

}

}

}
```

`HtmlTargetElement`属性描述了标签助手所应用的元素。第一个参数指定元素类型，并支持表 25-5 中描述的附加命名属性。

**表 25-5** `HtmlTargetElement`属性

| 名称 | 描述 |
| --- | --- |
| `Attributes` | 此属性用于指定标签助手仅应用于具有给定属性集的元素，属性集以逗号分隔列表形式提供。以星号结尾的属性名称将被视为前缀，因此`bg-*`将匹配`bg-color`、`bg-size`等。 |
| `ParentTag` | 此属性用于指定标签助手仅应用于包含在给定类型元素内的元素。 |
| `TagStructure` | 此属性用于指定标签助手仅应用于其标签结构与`TagStructure`枚举中给定值相对应的元素，该枚举定义了`Unspecified`、`NormalOrSelfClosing`和`WithoutEndTag`。 |

`Attributes`属性支持 CSS 属性选择器语法，因此`[bg-color]`会匹配具有`bg-color`属性的元素，`[bg-color=primary]`会匹配`bg-color`属性值为`primary`的元素，而`[bg-color^=p]`会匹配`bg-color`属性值以`p`开头的元素。清单 25-8 中应用于标签助手的属性会匹配同时具有`bg-color`和`text-color`属性且是`thead`元素子元素的`tr`元素。重启 ASP.NET Core 并使用浏览器请求`http://localhost:5000/home/index/1`，你将看到标签助手的范围已被缩小，如图 25-4 所示。

![](img/338050_9_En_25_Fig4_HTML.jpg)

**图 25-4** 缩小标签助手的范围

## 扩大标签助手的范围

`HtmlTargetElement`属性也可用于扩大标签助手的范围，使其匹配更广泛的元素。这通过将该属性的第一个参数设置为星号（`*`字符）来实现，该字符可匹配任何元素。清单 25-9 更改了应用于示例标签助手的属性，使其匹配任何具有`bg-color`和`text-color`属性的元素。

### Listing 25-9

在`TagHelpers`文件夹的`TrTagHelper.cs`文件中扩大范围

```csharp
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace WebApp.TagHelpers {

[HtmlTargetElement("*", Attributes = "bg-color,text-color")]

public class TrTagHelper : TagHelper {

public string BgColor { get; set; } = "dark";

public string TextColor { get; set; } = "white";

public override void Process(TagHelperContext context,

TagHelperOutput output) {

output.Attributes.SetAttribute("class",

$"bg-{BgColor} text-center text-{TextColor}");

}

}

}
```

使用星号时必须小心，因为它很容易匹配范围过广，选中不应转换的元素。一个更安全的折中方案是为每种元素类型应用`HtmlTargetElement`属性，如清单 25-10 所示。

### Listing 25-10

在`TagHelpers`文件夹的`TrTagHelper.cs`文件中平衡范围

```csharp
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace WebApp.TagHelpers {

[HtmlTargetElement("tr", Attributes = "bg-color,text-color")]

[HtmlTargetElement("td", Attributes = "bg-color")]

public class TrTagHelper : TagHelper {

public string BgColor { get; set; } = "dark";

public string TextColor { get; set; } = "white";

public override void Process(TagHelperContext context,

TagHelperOutput output) {

output.Attributes.SetAttribute("class",

$"bg-{BgColor} text-center text-{TextColor}");

}

}

}
```

每个属性实例可以使用不同的选择条件。此标签助手匹配具有`bg-color`和`text-color`属性的`tr`元素，以及具有`bg-color`属性的`td`元素。清单 25-11 向`Index`视图添加了一个待转换的元素，以演示修改后的范围。

### Listing 25-11

```cshtml
@model Product

@{

Layout = "_SimpleLayout";

}

Product Summary

Name@Model?.Name

Price

@Model?.Price.ToString("c")

Category ID@Model?.CategoryId
```

重启 ASP.NET Core，并使用浏览器请求`http://localhost:5000/home`，将产生如图 25-2 所示的响应。

![](img/338050_9_En_25_Fig2_HTML.jpg)

**图 25-2** 使用标签助手

在清单 25-7 中应用了属性的`tr`元素已被转换，但这并不是图中显示的唯一变化。默认情况下，标签助手会应用于特定类型的所有元素，这意味着视图中的所有`tr`元素都已使用标签助手类中定义的默认值进行了转换，因为未定义任何属性。（某些表格行不显示文本的原因是由于 Bootstrap 的`table-striped`类，它对交替行应用了不同的样式。）

实际上，问题更为严重，因为视图导入文件中的`@addTagHelper`指令意味着示例标签助手会应用于由控制器和 Razor Pages 渲染的任何视图中的所有`tr`元素。例如，使用浏览器请求`http://localhost:5000/cities`，您将看到来自`Cities`Razor Page 的响应中的`tr`元素也已被转换，如图 25-3 所示。

![](img/338050_9_En_25_Fig3_HTML.jpg)

**图 25-3** 意外地使用标签助手修改元素

**清单 25-11** 在`Views/Home`文件夹的`Index.cshtml`文件中添加属性

重启 ASP.NET Core 并使用浏览器请求`http://localhost:5000/home/index/1`。响应将包含两个已转换的元素，如图 25-5 所示。

![img/338050_9_En_25_Fig5_HTML.png](img/338050_9_En_25_Fig5_HTML.png)

**图 25-5** 管理标签助手的范围

### 排序标签助手的执行顺序

如果需要对一个元素应用多个标签助手，可以通过设置从`TagHelper`基类继承的`Order`属性来控制它们的执行顺序。管理执行顺序有助于最小化标签助手之间的冲突，尽管仍然容易遇到问题。

## 高级标签助手特性

上一节演示了如何创建基本的标签助手，但这只是冰山一角。在接下来的章节中，我将展示标签助手的更高级用法及其提供的特性。

### 创建简写元素

标签助手不仅限于转换标准 HTML 元素，还可以用于将自定义元素替换为常用内容。这对于使视图更简洁并使其意图更明显是一个有用的特性。为了演示，清单 25-12 将`Index`视图中的`thead`元素替换为一个自定义 HTML 元素。

```
@model Product

@{
    Layout = "_SimpleLayout";
}

<tablehead>
    <tr>
        <th colspan="2">Product Summary</th>
    </tr>
    <tr>
        <th>Name</th>
        <td>@Model?.Name</td>
    </tr>
    <tr>
        <th>Price</th>
        <td>@Model?.Price.ToString("c")</td>
    </tr>
    <tr>
        <th>Category ID</th>
        <td>@Model?.CategoryId</td>
    </tr>
</tablehead>
```

**清单 25-12** 在`Views/Home`文件夹的`Index.cshtml`文件中添加自定义 HTML 元素

`tablehead`元素不是 HTML 规范的一部分，浏览器无法理解。相反，我将使用此元素作为简写，为 HTML 表格生成`thead`元素及其内容。在`TagHelpers`文件夹中添加一个名为`TableHeadTagHelper.cs`的类，并使用它定义清单 25-13 中所示的类。

> **提示**
> 当处理不属于 HTML 规范的自定义元素时，必须应用`HtmlTargetElement`属性并指定元素名称，如清单 25-13 所示。基于类名将标签助手应用于元素的约定仅适用于标准元素名称。

```
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace WebApp.TagHelpers {

    [HtmlTargetElement("tablehead")]
    public class TableHeadTagHelper: TagHelper {
        public string BgColor { get; set; } = "light";

        public override async Task ProcessAsync(TagHelperContext context,
            TagHelperOutput output) {
            output.TagName = "thead";
            output.TagMode = TagMode.StartTagAndEndTag;
            output.Attributes.SetAttribute("class",
                $"bg-{BgColor} text-white text-center");
            string content = (await output.GetChildContentAsync()).GetContent();
            output.Content
                .SetHtmlContent($"<tr><th colspan=\"2\">{content}</th></tr>");
        }
    }
}
```

**清单 25-13** `TagHelpers`文件夹中`TableHeadTagHelper.cs`的内容

此标签助手是异步的，并重写了`ProcessAsync`方法，以便访问其转换元素的现有内容。`ProcessAsync`方法使用`TagHelperOuput`对象的属性来生成一个完全不同的元素：`TagName`属性用于指定一个`thead`元素，`TagMode`属性用于指定该元素使用开始和结束标签编写，`Attributes.SetAttribute`方法用于定义`class`属性，`Content`属性用于设置元素内容。

元素的现有内容通过异步方法`GetChildContentAsync`获取，该方法返回一个`TagHelperContent`对象。这与`TagHelperOutput.Content`属性返回的对象相同，允许使用相同类型通过表 25-6 中描述的方法检查和更改元素内容。

**表 25-6** 有用的`TagHelperContent`方法

| 名称 | 描述 |
| --- | --- |
| `GetContent()` | 此方法将 HTML 元素的内容作为字符串返回。 |
| `SetContent(text)` | 此方法设置输出元素的内容。`string`参数经过编码，以确保安全地包含在 HTML 元素中。 |
| `SetHtmlContent(html)` | 此方法设置输出元素的内容。假定`string`参数已安全编码。请谨慎使用。 |
| `Append(text)` | 此方法安全地编码指定的`string`并将其添加到输出元素的内容中。 |
| `AppendHtml(html)` | 此方法将指定的`string`添加到输出元素的内容中，不执行任何编码。请谨慎使用。 |
| `Clear()` | 此方法移除输出元素的内容。 |

在清单 25-13 中，通过`GetContent`元素读取元素的现有内容，然后使用`SetHtmlContent`方法进行设置。其效果是将转换后元素中的现有内容包裹在`tr`和`th`元素中。

重启 ASP.NET Core 并导航至`http://localhost:5000/home/index/1`，你将看到标签助手的运行效果，如图 25-6 所示。

![img/338050_9_En_25_Fig6_HTML.jpg](img/338050_9_En_25_Fig6_HTML.jpg)

**图 25-6** 使用简写元素

标签助手将此简写元素：

```
<tablehead>
    ...
    Product Summary
    ...
</tablehead>
```

转换为以下元素：

```
<thead class="bg-light text-white text-center">
    <tr>
        <th colspan="2">
            ...
            Product Summary
            ...
        </th>
    </tr>
</thead>
```

请注意，转换后的元素不包含`bg-color`属性。与标签助手定义的属性相匹配的属性会从输出元素中移除，如果这些属性是必需的，则必须显式重新定义。

## 以编程方式创建元素

在生成新的 HTML 元素时，你可以使用标准的 C# 字符串格式化来创建所需的内容，这也是我在清单 25-13 中采用的方法。这种方法可行，但可能比较笨拙，需要高度集中注意力以避免拼写错误。一种更稳健的方法是使用`TagBuilder`类，该类定义在`Microsoft.AspNetCore.Mvc.Rendering`命名空间中，允许以更结构化的方式创建元素。表 25-6 中描述的`TagHelperContent`方法接受`TagBuilder`对象，这使得在标签助手中创建 HTML 内容变得容易，如清单 25-14 所示。

```
using Microsoft.AspNetCore.Razor.TagHelpers;
using Microsoft.AspNetCore.Mvc.Rendering;

namespace WebApp.TagHelpers {

    [HtmlTargetElement("tablehead")]
    public class TableHeadTagHelper: TagHelper {
        public string BgColor { get; set; } = "light";

        public override async Task ProcessAsync(TagHelperContext context,
            TagHelperOutput output) {
            output.TagName = "thead";
            output.TagMode = TagMode.StartTagAndEndTag;
            output.Attributes.SetAttribute("class",
                $"bg-{BgColor} text-white text-center");
            string content = (await output.GetChildContentAsync()).GetContent();
            TagBuilder header = new TagBuilder("th");
```

# 前置与追加内容及元素

`TagHelperOutput` 类提供了四个属性，可以轻松地将新内容注入到视图中，使其环绕元素或元素的内容，如表 25-7 所述。在接下来的章节中，我将解释如何在目标元素周围和内部插入内容。

**表 25-7** 用于追加上下文和元素的 `TagHelperOutput` 属性

| 名称 | 描述 |
| --- | --- |
| `PreElement` | 此属性用于在目标元素之前向视图中插入元素。 |
| `PostElement` | 此属性用于在目标元素之后向视图中插入元素。 |
| `PreContent` | 此属性用于在目标元素中、任何现有内容之前插入内容。 |
| `PostContent` | 此属性用于在目标元素中、任何现有内容之后插入内容。 |

## 在输出元素周围插入内容

`TagHelperOutput` 的第一个属性是 `PreElement` 和 `PostElement`，它们用于在输出元素之前和之后向视图插入元素。为了演示这些属性的用法，在 `WebApp/TagHelpers` 文件夹中添加一个名为 `ContentWrapperTagHelper.cs` 的类文件，其内容如清单 25-15 所示。

```csharp
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace WebApp.TagHelpers {

[HtmlTargetElement("*", Attributes = "[wrap=true]")]
public class ContentWrapperTagHelper: TagHelper {
    public override void Process(TagHelperContext context,
        TagHelperOutput output) {
        TagBuilder elem = new TagBuilder("div");
        elem.Attributes["class"] = "bg-primary text-white p-2 m-2";
        elem.InnerHtml.AppendHtml("Wrapper");
        output.PreElement.AppendHtml(elem);
        output.PostElement.AppendHtml(elem);
    }
}
}
```

这个标签助手会转换所有包含 `wrap` 属性且其值为 `true` 的元素。它通过使用 `PreElement` 和 `PostElement` 属性，在输出元素的前后各添加一个 `div` 元素。清单 25-16 向 `Index` 视图中添加了一个将被该标签助手转换的元素。

```razor
@model Product
@{
    Layout = "_SimpleLayout";
}
<div wrap="true">
    Inner Content
</div>
<table>
    <tr><th colspan="2">Product Summary</th></tr>
    <tr><td>Name</td><td>@Model?.Name</td></tr>
    <tr><td>Price</td><td>@Model?.Price.ToString("c")</td></tr>
    <tr><td>Category ID</td><td>@Model?.CategoryId</td></tr>
</table>
```

重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/home/index/1`。响应中包含转换后的元素，如图 25-7 所示。

![图 25-7](img/338050_9_En_25_Fig7_HTML.png)

如果你检查发送到浏览器的 HTML，你会看到这个元素：

```html
<div wrap="true">
    Inner Content
</div>
```

已经被转换成了这些元素：

```html
<div class="bg-primary text-white p-2 m-2">Wrapper</div>
<div wrap="true">
    Inner Content
</div>
<div class="bg-primary text-white p-2 m-2">Wrapper</div>
```

请注意，`wrap` 属性仍然保留在输出元素上。这是因为我没有在标签助手类中定义与此属性对应的属性。如果你希望阻止属性被包含在输出中，那么就在标签助手类中为它们定义一个属性，即使你不使用该属性的值。

## 在输出元素内部插入内容

`PreContent` 和 `PostContent` 属性用于在输出元素内部、原始内容周围插入内容。为了演示此功能，在 `TagHelpers` 文件夹中添加一个名为 `HighlightTagHelper.cs` 的类文件，并使用它定义清单 25-17 中所示的标签助手。

```csharp
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace WebApp.TagHelpers {

[HtmlTargetElement("*", Attributes = "[highlight=true]")]
public class HighlightTagHelper: TagHelper {
    public override void Process(TagHelperContext context,
        TagHelperOutput output) {
        output.PreContent.SetHtmlContent("<b>");
        output.PostContent.SetHtmlContent("</b>");
    }
}
}
```

这个标签助手会在输出元素的内容前后插入 `<b>` 和 `</b>` 元素。清单 25-18 向 `Index` 视图中的一个表格单元格添加了 `highlight` 属性。

```razor
@model Product
@{
    Layout = "_SimpleLayout";
}
<div wrap="true">
    Inner Content
</div>
<table>
    <tr><th colspan="2">Product Summary</th></tr>
    <tr><td>Name</td><td highlight="true">@Model?.Name</td></tr>
    <tr><td>Price</td><td>@Model?.Price.ToString("c")</td></tr>
    <tr><td>Category ID</td><td>@Model?.CategoryId</td></tr>
</table>
```

重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/home/index/1`。响应中包含转换后的元素，如图 25-8 所示。

![图 25-8](img/338050_9_En_25_Fig8_HTML.jpg)

如果你检查发送到浏览器的 HTML，你会看到这个元素：

```html
<td highlight="true">
    @Model?.Name
</td>
```

已经被转换成了这些元素：

```html
<td highlight="true">
    <b>Kayak</b>
</td>
```

## 获取视图上下文数据

标签助手的一个常见用途是转换元素，使其包含当前请求或视图模型/页面模型的详细信息，这需要访问上下文数据。要创建这种类型的标签助手，在 `TagHelpers` 文件夹中添加一个名为 `RouteDataTagHelper.cs` 的文件，其内容如清单 25-19 所示。

```csharp
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace WebApp.TagHelpers {

[HtmlTargetElement("div", Attributes = "[route-data=true]")]
public class RouteDataTagHelper : TagHelper {
    [ViewContext]
    [HtmlAttributeNotBound]
    public ViewContext Context { get; set; } = new();

    public override void Process(TagHelperContext context,
        TagHelperOutput output) {
        output.Attributes.SetAttribute("class", "bg-primary m-2 p-2");
        TagBuilder list = new TagBuilder("ul");
        list.Attributes["class"] = "list-group";
        // ... (后续代码)
    }
}
}
```

RouteValueDictionary rd = Context.RouteData.Values;

if (rd.Count > 0) {

foreach (var kvp in rd) {

TagBuilder item = new TagBuilder("li");

item.Attributes["class"] = "list-group-item";

item.InnerHtml.Append($"{kvp.Key}: {kvp.Value}");

list.InnerHtml.AppendHtml(item);

}

output.Content.AppendHtml(list);

} else {

output.Content.Append("No route data");

}

}

}

}

```

这个标签助手会转换所有包含`route-data`属性且其值为`true`的`div`元素，并用路由系统获取的段变量列表来填充输出元素。

为了获取路由数据，我添加了一个名为`Context`的属性，并用两个属性对其进行了修饰，如下所示：

```

...

[ViewContext]

[HtmlAttributeNotBound]

public ViewContext Context { get; set; } = new();

...

```

`ViewContext`属性表示，当创建标签助手类的新实例时，此属性的值应被赋值为一个`ViewContext`对象，该对象提供了正在渲染的视图的详细信息，包括路由数据，如第 13 章所述。`HtmlAttributeNotBound`属性防止在`div`元素上定义了匹配属性时，将值赋给此属性。这是一种良好的实践，特别是当你为其他开发者编写标签助手时。

> **提示**：标签助手可以在其构造函数中声明对服务的依赖，这些依赖通过第 14 章中描述的依赖注入功能来解析。

清单 25-20 向`Home`控制器的`Index`视图中添加了一个元素，该元素将被新的标签助手转换。

```

@model Product

@{

Layout = "_SimpleLayout";

}

Product Summary

Name@Model?.Name

Price

@Model?.Price.ToString("c")

Category ID@Model?.CategoryId

```

重启 ASP.NET Core，并使用浏览器请求`http://localhost:5000/home/index/1`。响应将包含路由系统已匹配的段变量列表，如图 25-9 所示。

![图 25-9](img/338050_9_En_25_Fig9_HTML.jpg)

## 使用模型表达式

标签助手可以操作视图模型，定制它们执行的转换或创建的输出。要了解此功能的工作原理，在`TagHelpers`文件夹中添加一个名为`ModelRowTagHelper.cs`的类文件，其代码如清单 25-21 所示。

```csharp

using Microsoft.AspNetCore.Mvc.Rendering;

using Microsoft.AspNetCore.Mvc.ViewFeatures;

using Microsoft.AspNetCore.Razor.TagHelpers;

namespace WebApp.TagHelpers {

[HtmlTargetElement("tr", Attributes = "for")]

public class ModelRowTagHelper : TagHelper {

public string Format { get; set; } = "";

public ModelExpression? For { get; set; }

public override void Process(TagHelperContext context,

TagHelperOutput output) {

output.TagMode = TagMode.StartTagAndEndTag;

TagBuilder th = new TagBuilder("th");

th.InnerHtml.Append(For?.Name ?? String.Empty);

output.Content.AppendHtml(th);

TagBuilder td = new TagBuilder("td");

if (Format != null && For?.Metadata.ModelType == typeof(decimal)) {

td.InnerHtml.Append(((decimal)For.Model).ToString(Format));

} else {

td.InnerHtml.Append(For?.Model.ToString() ?? String.Empty);

}

output.Content.AppendHtml(td);

}

}

}

```

清单 25-21：`TagHelpers` 文件夹中 `ModelRowTagHelper.cs` 文件的内容

此标签助手转换带有 `for` 属性的 `tr` 元素。该标签助手的核心在于 `For` 属性的类型，该属性用于接收 `for` 属性的值。

```csharp

...

public ModelExpression? For { get; set; }

...

```

当你想操作视图模型的一部分时，会使用 `ModelExpression` 类。最简便的解释方式是直接跳到视图层面，展示标签助手是如何应用的，如清单 25-22 所示。

> **注意**
> `ModelExpression` 功能仅适用于视图模型或页面模型。它不能用于视图中创建的变量（例如通过 `@foreach` 表达式创建的变量）。

```html

@model Product

@{

Layout = "_SimpleLayout";

}

Product Summary

```

清单 25-22：在 `Views/Home` 文件夹的 `Index.cshtml` 文件中使用标签助手

`for` 属性的值是视图模型类定义的属性名称。创建标签助手时，会检测 `For` 属性的类型，并为其分配一个描述所选属性的 `ModelExpression` 对象。

我不打算详细描述 `ModelExpression` 类，因为对类型的任何内省都会导致无休止的类和属性列表。此外，ASP.NET Core 提供了一组有用的内置标签助手，它们使用视图模型来转换元素，如第 26 章所述，这意味着你无需自行创建。

对于示例标签助手，我使用了三个值得描述的基本功能。第一个是获取模型属性的名称，以便将其包含在输出元素中，如下所示：

```csharp

...

th.InnerHtml.Append(For?.Name ?? String.Empty);

...

```

`Name` 属性返回模型属性的名称。第二个功能是获取模型属性的类型，以便确定是否格式化该值，如下所示：

```csharp

...

if (Format != null && For?.Metadata.ModelType == typeof(decimal)) {

...

```

第三个功能是获取属性的值，以便将其包含在响应中。

```csharp

...

td.InnerHtml.Append(For?.Model.ToString() ?? String.Empty);

...

```

重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/home/index/2`，你将看到如图 25-10 所示的响应。

![图 25-10](img/338050_9_En_25_Fig10_HTML.png)

图 25-10：在标签助手中使用视图模型

### 使用页面模型

带有模型表达式的标签助手可以应用于 Razor Pages，但选择属性的表达式必须考虑 `Model` 属性返回页面模型类的方式。清单 25-23 将标签助手应用于 `Editor` Razor Page，其页面模型定义了一个 `Product` 属性。

```html

@page "{id:long}"

@model EditorModel

@{

Layout = null;

}

Editor

@Html.AntiForgeryToken()

Price

Submit

```

清单 25-23：在 `Pages` 文件夹的 `Editor.cshtml` 文件中应用标签助手

`for` 属性的值通过 `Product` 属性选择嵌套属性，这为标签助手提供了所需的 `ModelExpression`。

模型表达式不能与 null 条件运算符一起使用，这给本例带来了问题，因为 `Product` 属性的类型是 `Product?`。清单 25-24 将属性类型更改为 `Product` 并分配了一个默认值。（我在第 27 章中演示了解决此问题的另一种方法。）

```csharp
```

```markdown
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;
using WebApp.Models;

namespace WebApp.Pages {

public class EditorModel : PageModel {

private DataContext context;

public Product Product { get; set; } = new();

public EditorModel(DataContext ctx) {

context = ctx;

}

public async Task OnGetAsync(long id) {

Product = await context.Products.FindAsync(id) ?? new();

}

public async Task OnPostAsync(long id, decimal price) {

Product? p = await context.Products.FindAsync(id);

if (p != null) {

p.Price = price;

}

await context.SaveChangesAsync();

return RedirectToPage();

}

}

}

```
清单 25-24：在 `Pages` 文件夹的 `Editor.cshtml.cs` 文件中更改属性类型

重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/editor/1` 查看页面的响应，如图 25-11 左侧所示。

![](img/338050_9_En_25_Fig11_HTML.png)

图 25-11：在 Razor Page 中使用模型表达式标签助手

页面模型的一个后果是 `ModelExpression.Name` 属性将返回 `Product.Name`，而不仅仅是 `Name`。清单 25-25 更新了标签助手，使其仅显示模型表达式名称的最后一部分。

> **注意**
> 此示例旨在突出页面模型对模型表达式的影响。一种更灵活的方法是添加对另一个属性的支持，允许根据需要覆盖显示值，而不是仅显示名称的最后一部分。

```csharp
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace WebApp.TagHelpers {

[HtmlTargetElement("tr", Attributes = "for")]

public class ModelRowTagHelper : TagHelper {

public string Format { get; set; } = "";

public ModelExpression? For { get; set; }

public override void Process(TagHelperContext context,

TagHelperOutput output) {

output.TagMode = TagMode.StartTagAndEndTag;

TagBuilder th = new TagBuilder("th");

th.InnerHtml.Append(For?.Name.Split(".").Last() ?? String.Empty);

output.Content.AppendHtml(th);

TagBuilder td = new TagBuilder("td");

if (Format != null && For?.Metadata.ModelType == typeof(decimal)) {

td.InnerHtml.Append(((decimal)For.Model).ToString(Format));

} else {

td.InnerHtml.Append(For?.Model.ToString() ?? String.Empty);

}

output.Content.AppendHtml(td);

}

}

}
```
清单 25-25：在 `TagHelpers` 文件夹的 `ModelRowTagHelper.cs` 文件中处理名称

重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/editor/1`；你将看到修改后的响应，如图 25-11 右侧所示。

## 标签助手之间的协调

`TagHelperContext.Items` 属性提供了一个字典，供操作元素及其子元素的标签助手使用。为了演示 `Items` 集合的用法，在 `WebApp/TagHelpers` 文件夹中添加一个名为 `CoordinatingTagHelpers.cs` 的类文件，并添加清单 25-26 中所示的代码。

```csharp
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace WebApp.TagHelpers {

[HtmlTargetElement("tr", Attributes = "theme")]

public class RowTagHelper : TagHelper {

public string Theme { get; set; } = String.Empty;

public override void Process(TagHelperContext context,

TagHelperOutput output) {

context.Items["theme"] = Theme;

}

}

[HtmlTargetElement("th")]

[HtmlTargetElement("td")]

public class CellTagHelper : TagHelper {

public override void Process(TagHelperContext context,

TagHelperOutput output) {

if (context.Items.ContainsKey("theme")) {

output.Attributes.SetAttribute("class",

$"bg-{context.Items["theme"]} text-white");

}

}

}

}
```
清单 25-26：`TagHelpers` 文件夹中 `CoordinatingTagHelpers.cs` 文件的内容

第一个标签助手作用于带有 `theme` 属性的 `tr` 元素。协调标签助手可以转换自身的元素，但此示例仅将 `theme` 属性的值添加到 `Items` 字典中，以便作用于 `tr` 元素内所包含元素的标签助手可以使用该值。第二个标签助手作用于 `th` 和 `td` 元素，并使用 `Items` 字典中的 `theme` 值为其输出元素设置 Bootstrap 样式。清单 25-27 向 `Home` 控制器的 `Index` 视图中添加了应用协调标签助手的元素。

> **注意**
> 请注意，我添加了在清单 25-27 中被转换的 `th` 和 `td` 元素，而不是依赖标签助手来生成它们。标签助手不会应用于由其他标签助手生成的元素，仅影响视图中定义的元素。

```html
@model Product

@{

Layout = "_SimpleLayout";

}

Product Summary

Name@Model?.Name

Price@Model?.Price.ToString("c")

Category@Model?.CategoryId
```
清单 25-27：在 `Views/Home` 文件夹的 `Index.cshtml` 文件中应用标签助手

重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/home`，将产生如图 25-12 所示的响应。`theme` 元素的值已从一个标签助手传递到另一个标签助手，并且无需在每个被转换的元素上定义属性即可应用颜色主题。

![图 25-12](img/338050_9_En_25_Fig12_HTML.jpg)

图 25-12：标签助手之间的协调

## 抑制输出元素

标签助手可以通过在 `Process` 方法接收的 `TagHelperOutput` 对象上调用 `SuppressOuput` 方法来阻止元素包含在 HTML 响应中。在清单 25-28 中，我向 `Home` 控制器的 `Index` 视图添加了一个元素，该元素仅在视图模型的 `Price` 属性超过指定值时显示。

```html
@model Product

@{

Layout = "_SimpleLayout";

}
```

# Warning: Expensive Item

## Product Summary

Name: `Model?.Name`

Price: `Model?.Price.ToString("c")`

Category: `Model?.CategoryId`

清单 25-28：在 `Views/Home` 文件夹的 `Index.cshtml` 文件中添加元素

`show-when-gt` 属性指定了应显示 `div` 元素的阈值，`for` 属性选择要检查的模型属性。为了创建管理元素（包括响应）的标签助手，请向 `WebApp/TagHelpers` 文件夹添加一个名为 `SelectiveTagHelper.cs` 的类文件，其代码如清单 25-29 所示。

```csharp
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace WebApp.TagHelpers {
    [HtmlTargetElement("div", Attributes = "show-when-gt, for")]
    public class SelectiveTagHelper : TagHelper {
        public decimal ShowWhenGt { get; set; }
        public ModelExpression? For { get; set; }

        public override void Process(TagHelperContext context,
            TagHelperOutput output) {
            if (For?.Model.GetType() == typeof(decimal)
                && (decimal)For.Model <= ShowWhenGt) {
                output.SuppressOutput();
            }
        }
    }
}
```

清单 25-29：`TagHelpers` 文件夹中 `SelectiveTagHelper.cs` 文件的内容

该标签助手使用模型表达式访问属性，并且除非超过阈值，否则会调用 `SuppressOutput` 方法。要查看效果，请重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/home/index/1` 和 `http://localhost:5000/home/index/5`。第一个 URL 选中的 `Product` 的 `Price` 属性值小于阈值，因此该元素被抑制。第二个 URL 选中的 `Product` 的 `Price` 属性值大于阈值，因此该元素被显示。图 25-13 显示了这两个响应。

![图 25-13](img/338050_9_En_25_Fig13_HTML.png)

图 25-13：抑制输出元素

## 使用标签助手组件

*标签助手组件*提供了一种将标签助手作为服务应用的替代方法。当您需要设置标签助手以支持其他服务或中间件组件时，此功能非常有用，这通常是诊断工具或同时具有客户端和服务器端组件的功能（如 Blazor，将在第 4 部分中描述）的情况。在接下来的部分中，我将向您展示如何创建和应用标签助手组件。

### 创建标签助手组件

标签助手组件派生自 `TagHelperComponent` 类，该类提供了与前面示例中使用的 `TagHelper` 基类类似的 API。要创建标签助手组件，请在 `TagHelpers` 文件夹中添加一个名为 `TimeTagHelperComponent.cs` 的类文件，其内容如清单 25-30 所示。

```csharp
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace WebApp.TagHelpers {
    public class TimeTagHelperComponent: TagHelperComponent {
        public override void Process(TagHelperContext context,
            TagHelperOutput output) {
            string timestamp = DateTime.Now.ToLongTimeString();
            if (output.TagName == "body") {
                TagBuilder elem = new TagBuilder("div");
                elem.Attributes.Add("class", "bg-info text-white m-2 p-2");
                elem.InnerHtml.Append($"Time: {timestamp}");
                output.PreContent.AppendHtml(elem);
            }
        }
    }
}
```

清单 25-30：`TagHelpers` 文件夹中 `TimeTagHelperComponent.cs` 文件的内容

标签助手组件不指定它们要转换的元素，并且 `Process` 方法会为已配置标签助手组件功能的每个元素调用。默认情况下，标签助手组件应用于转换 `head` 和 `body` 元素。这意味着标签助手组件类必须检查输出元素的 `TagName` 属性，以确保它们只执行预期的转换。清单 25-30 中的标签助手组件查找 `body` 元素，并使用 `PreContent` 属性在元素其余内容之前插入一个包含时间戳的 `div` 元素。

> **提示**
> 我将在下一节中向您展示如何增加标签助手组件处理的元素范围。

标签助手组件被注册为实现 `ITagHelperComponent` 接口的服务，如清单 25-31 所示。

```csharp
using Microsoft.EntityFrameworkCore;
using WebApp.Models;
using Microsoft.AspNetCore.Razor.TagHelpers;
using WebApp.TagHelpers;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDbContext(opts => {
    opts.UseSqlServer(builder.Configuration[
        "ConnectionStrings:ProductConnection"]);
    opts.EnableSensitiveDataLogging(true);
});
builder.Services.AddControllersWithViews();
builder.Services.AddRazorPages();
builder.Services.AddSingleton<SeedData>();
builder.Services.AddTransient<TimeTagHelperComponent>();

var app = builder.Build();
app.UseStaticFiles();
app.MapControllers();
app.MapDefaultControllerRoute();
app.MapRazorPages();

var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService<ProductDbContext>();
SeedData.SeedDatabase(context);

app.Run();
```

清单 25-31：在 `WebApp` 文件夹的 `Program.cs` 文件中注册标签助手组件

`AddTransient` 方法用于确保每个请求都由其自己的标签助手组件类实例来处理。要查看标签助手组件的效果，请重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/home`。此响应——以及来自应用程序的所有其他 HTML 响应——都包含标签助手组件生成的内容，如图 25-14 所示。

![图 25-14](img/338050_9_En_25_Fig14_HTML.jpg)

图 25-14：使用标签助手组件

## 扩展标签助手组件的元素选择

默认情况下，标签助手组件仅处理 `head` 和 `body` 元素，但可以通过创建一个派生自名称糟糕的 `TagHelperComponentTagHelper` 类的类来选择其他元素。将一个名为 `TableFooterTagHelperComponent.cs` 的类文件添加到 `TagHelpers` 文件夹，并使用它来定义清单 25-32 中所示的类。

```csharp
using Microsoft.AspNetCore.Mvc.Razor.TagHelpers;
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace WebApp.TagHelpers {
```


```csharp
[HtmlTargetElement("table")]

public class TableFooterSelector: TagHelperComponentTagHelper {

public TableFooterSelector(ITagHelperComponentManager mgr,

ILoggerFactory log): base(mgr, log) { }

}

public class TableFooterTagHelperComponent: TagHelperComponent {

public override void Process(TagHelperContext context,

TagHelperOutput output) {

if (output.TagName == "table") {

TagBuilder cell = new TagBuilder("td");

cell.Attributes.Add("colspan", "2");

cell.Attributes.Add("class", "bg-dark text-white text-center");

cell.InnerHtml.Append("Table Footer");

TagBuilder row = new TagBuilder("tr");

row.InnerHtml.AppendHtml(cell);

TagBuilder footer = new TagBuilder("tfoot");

footer.InnerHtml.AppendHtml(row);

output.PostContent.AppendHtml(footer);

}

}

}

}
```

**清单 25-32** `TagHelpers` 文件夹中 `TableFooterTagHelperComponent.cs` 文件的内容

`TableFooterSelector` 类派生自 `TagHelperComponentTagHelper`，并使用 `HtmlTargetElement` 属性进行修饰，该属性扩展了应用程序标签助手组件处理的元素范围。在此例中，该属性选择了 `table` 元素。在同一文件中定义的 `TableFooterTagHelperComponent` 类是一个标签助手组件，它通过添加一个表示表格页脚的 `tfoot` 元素来转换 `table` 元素。

> **警告**
> 请记住，当您创建一个新的 `TagHelperComponentTagHelper` 时，所有标签助手组件都将接收由 `HtmlTargetAttribute` 元素选择的元素。

标签助手组件必须注册为服务才能接收要转换的元素，但标签助手组件标签助手（这是我多年来见过的最糟糕的命名选择之一）会被自动发现并应用。清单 25-33 添加了标签助手组件服务。

```csharp
...

builder.Services.AddControllersWithViews();

builder.Services.AddRazorPages();

builder.Services.AddSingleton();

builder.Services.AddTransient();

builder.Services.AddTransient();

...

```

**清单 25-33** 在 `WebApp` 文件夹的 `Program.cs` 文件中注册标签助手组件

重启 ASP.NET Core，并使用浏览器请求一个呈现表格的 URL，例如 `http://localhost:5000/home` 或 `http://localhost:5000/cities`。每个表格都将包含一个表格页脚，如图 25-15 所示。

![图 25-15](img/338050_9_En_25_Fig15_HTML.jpg)

**图 25-15** 扩展标签助手组件的元素选择

## 本章小结

在本章中，我解释了标签助手的工作原理及其在视图和页面中转换 HTML 元素的作用。我向您展示了如何创建和应用标签助手，如何控制选择进行转换的元素，以及如何使用高级功能来获得特定结果。我通过解释标签助手组件功能结束了本章，这些功能被定义为服务。在下一章中，我将介绍 ASP.NET Core 提供的内置标签助手。

## 26. 使用内置标签助手

ASP.NET Core 提供了一组内置标签助手，它们应用了最常用的元素转换。在本章中，我将解释那些处理锚点、`script`、`link` 和图像元素的标签助手，以及用于缓存内容和根据环境选择内容的功能。在第 27 章中，我将介绍支持 HTML 表单的标签助手。表 26-1 将内置标签助手置于上下文中。

**表 26-1** 将内置标签助手置于上下文中

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 内置标签助手对 HTML 元素执行常用的转换。 |
| 它们为什么有用？ | 使用内置标签助手意味着您不必使用第 25 章中的技术创建自定义助手。 |
| 如何使用它们？ | 通过标准 HTML 元素上的属性或自定义 HTML 元素来应用标签助手。 |
| 是否有任何陷阱或限制？ | 没有，这些标签助手经过充分测试且易于使用。除非您有特殊需求，否则使用这些标签助手优于自定义实现。 |
| 是否有替代方案？ | 这些标签助手是可选的，并非必须使用。 |

表 26-2 总结了本章内容。

**表 26-2** 本章小结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 创建针对端点的元素 | 使用锚点元素标签助手属性。 | 7, 8 |
| 在响应中包含 JavaScript 文件 | 使用 JavaScript 标签助手属性。 | 9–13 |
| 在响应中包含 CSS 文件 | 使用 CSS 标签助手属性。 | 14, 15 |
| 管理图像缓存 | 使用图像标签助手属性。 | 16 |
| 缓存视图的各个部分 | 使用缓存标签助手。 | 17–21 |
| 根据应用程序环境改变内容 | 使用环境标签助手。 | 22 |

### 本章准备工作

本章使用第 25 章中的 `WebApp` 项目。为准备本章，请注释掉注册标签组件助手的语句，如清单 26-1 所示。

> **提示**
> 您可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果您在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```csharp
using Microsoft.EntityFrameworkCore;

using WebApp.Models;

//using Microsoft.AspNetCore.Razor.TagHelpers;

//using WebApp.TagHelpers;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext(opts => {

opts.UseSqlServer(builder.Configuration[

"ConnectionStrings:ProductConnection"]);

opts.EnableSensitiveDataLogging(true);

});

builder.Services.AddControllersWithViews();

builder.Services.AddRazorPages();

builder.Services.AddSingleton();

//builder.Services.AddTransient();

//builder.Services.AddTransient();

var app = builder.Build();

app.UseStaticFiles();

app.MapControllers();

app.MapDefaultControllerRoute();

app.MapRazorPages();

var context = app.Services.CreateScope().ServiceProvider

.GetRequiredService();

SeedData.SeedDatabase(context);

app.Run();
```

**清单 26-1** `WebApp` 文件夹中 `Program.cs` 文件的内容

接下来，更新 `Views/Home` 文件夹中的 `_RowPartial.cshtml` 分部视图，做出如清单 26-2 所示的更改。

```html
@model Product

@Model?.Name

@Model?.Price.ToString("c")

@Model?.CategoryId

@Model?.SupplierId
```


# 清单 26-2 在 `Views/Home` 文件夹的 `_RowPartial.cshtml` 文件中进行更改

替换 `Views/Home` 文件夹中 `List.cshtml` 文件的内容，该文件应用了一个布局，并为视图渲染的表格添加了额外的列，如清单 26-3 所示。

```html
@model IEnumerable

@{ Layout = "_SimpleLayout"; }

Products

NamePrice

CategorySupplier

@foreach (Product p in Model ?? Enumerable.Empty()) {

}
```

# 清单 26-3 在 `Views/Home` 文件夹的 `List.cshtml` 文件中进行更改

## 添加图像文件

本章描述的其中一个标签帮助器为图像提供服务。我创建了 `wwwroot/images` 文件夹，并添加了一个名为 `city.png` 的图像文件。这是一张纽约市天际线的公共领域全景图，如图 26-1 所示。

![](img/338050_9_En_26_Fig1_HTML.jpg)

**图 26-1** 向项目添加图像

该图像文件包含在本章的源代码中，可在本书的 GitHub 仓库中找到。如果你不想下载示例项目，可以使用自己的图像替换。

## 安装客户端包

本章中的一些示例演示了标签帮助器对处理 JavaScript 文件的支持，为此我使用了 `jQuery` 包。在包含 `WebApp.csproj` 文件的项目文件夹中，使用 PowerShell 命令提示符运行清单 26-4 所示的命令。如果你使用的是 Visual Studio，可以选择“项目” ➤ “管理客户端库”来选择 `jQuery` 包。

```
libman install jquery@3.6.0 -d wwwroot/lib/jquery
```

**清单 26-4** 安装包

## 删除数据库

打开一个新的 PowerShell 命令提示符，导航到包含 `WebApp.csproj` 文件的文件夹，然后运行清单 26-5 所示的命令来删除数据库。

```
dotnet ef database drop --force
```

**清单 26-5** 删除数据库

## 运行示例应用程序

使用 PowerShell 命令提示符运行清单 26-6 所示的命令。

```
dotnet run
```

**清单 26-6** 运行示例应用程序

使用浏览器请求 `http://localhost:5000/Home/list`，这将显示产品列表，如图 26-2 所示。

![](img/338050_9_En_26_Fig2_HTML.jpg)

**图 26-2** 运行示例应用程序

## 启用内置标签帮助器

所有内置标签帮助器都定义在 `Microsoft.AspNetCore.Mvc.TagHelpers` 命名空间中，通过向单个视图或页面添加 `@addTagHelpers` 指令来启用，或者在示例项目中，向视图导入文件添加该指令。以下是 `Views` 文件夹中 `_ViewImports.cshtml` 文件所需的指令，它为控制器视图启用了内置标签帮助器：

```csharp
@using WebApp.Models

@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers

@using WebApp.Components

@addTagHelper *, WebApp
```

以下是 `Pages` 文件夹中 `_ViewImports.cshtml` 文件对应的指令，它为 Razor Pages 启用了内置标签帮助器：

```csharp
@namespace WebApp.Pages

@using WebApp.Models

@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers

@addTagHelper *, WebApp
```

这些指令是在第 24 章添加到示例项目中的，用于启用视图组件功能。

## 转换锚点元素

`a` 元素是在应用程序中导航以及向应用程序发送 GET 请求的基本工具。`AnchorTagHelper` 类用于转换 `a` 元素的 `href` 属性，使其指向使用路由系统生成的 URL，这意味着不需要硬编码的 URL，并且路由配置的更改将自动反映在应用程序的锚点元素中。表 26-3 描述了 `AnchorTagHelper` 类支持的属性。

**表 26-3** 锚点元素的内置标签帮助器属性

| 名称 | 描述 |
| --- | --- |
| `asp-action` | 此属性指定 URL 将指向的操作方法。 |
| `asp-controller` | 此属性指定 URL 将指向的控制器。如果省略此属性，则 URL 将指向渲染当前视图的控制器或页面。 |
| `asp-page` | 此属性指定 URL 将指向的 Razor Page。 |
| `asp-page-handler` | 此属性指定将处理请求的 Razor Page 处理函数，如第 23 章所述。 |
| `asp-fragment` | 此属性用于指定 URL 片段（出现在 `#` 字符之后的部分）。 |
| `asp-host` | 此属性指定 URL 将指向的主机名。 |
| `asp-protocol` | 此属性指定 URL 将使用的协议。 |
| `asp-route` | 此属性指定将用于生成 URL 的路由名称。 |
| `asp-route-*` | 名称以 `asp-route-` 开头的属性用于为 URL 指定附加值，因此 `asp-route-id` 属性用于为路由系统提供 `id` 段的值。 |
| `asp-all-route-data` | 此属性以单个值的形式提供用于路由的值，而不是使用单个属性。 |

`AnchorTagHelper` 简单且可预测，使得在 `a` 元素中生成使用应用程序路由配置的 URL 变得容易。清单 26-7 添加了一个锚点元素，该元素使用表中的属性创建一个 URL，指向 `Home` 控制器定义的另一个操作。

```html
@model Product

@Model?.Name

@Model?.Price.ToString("c")

@Model?.CategoryId

@Model?.SupplierId

Select
```

**清单 26-7** 在 `Views/Home` 文件夹的 `_RowPartial.cshtml` 文件中转换元素

`asp-action` 和 `asp-controller` 属性指定了操作方法及其所在控制器的名称。段变量的值使用 `asp-route-[name]` 属性定义，因此 `asp-route-id` 属性为 `id` 段变量提供了一个值，该值用于为 `asp-action` 属性选择的操作方法提供参数。

清单 26-7 中锚点元素添加的 `class` 属性应用了 Bootstrap CSS 框架样式，使这些元素呈现为按钮外观。这并不是使用标签助手的必要条件。

要查看锚点元素的转换效果，请重启 ASP.NET Core 并使用浏览器请求 `http://localhost:5000/home/list`，这将生成如图 26-3 所示的响应。

![](img/338050_9_En_26_Fig3_HTML.jpg)

**图 26-3** 转换锚点元素

如果检查 `Select` 锚点元素，你会发现每个 `href` 属性都包含其关联的 `Product` 对象的 `ProductId` 值，如下所示：

```
...

Select

...
```

在此例中，`asp-route-id` 属性提供的值意味着无法使用默认 URL，因此路由系统生成了一个包含控制器和操作名称段，以及一个用于向操作方法提供参数的段的 URL。在这两种情况下，由于只指定了操作方法，标签助手生成的 URL 都指向渲染该视图的控制器。点击锚点元素将发送一个 HTTP GET 请求，该请求指向 `Home` 控制器的 `Index` 方法。

## 为 Razor 页面使用锚点元素

`asp-page` 属性用于指定 Razor 页面作为锚点元素 `href` 属性的目标。页面路径以 `/` 字符为前缀，而 `@page` 指令定义的路由段的值则通过 `asp-route-[name]` 属性来定义。清单 26-8 添加了一个锚点元素，其目标是在 `Pages/Suppliers` 文件夹中定义的 `List` 页面。

> **注意**
> `asp-page-handler` 属性可用于指定将处理请求的页面模型处理程序方法的名称。

```
@model IEnumerable

@{ Layout = "_SimpleLayout"; }

Products

NamePrice

CategorySupplier

@foreach (Product p in Model ?? Enumerable.Empty()) {

}

Suppliers

清单 26-8
```

在 `Views/Home` 文件夹的 `List.cshtml` 文件中定位 Razor 页面。

重启 ASP.NET Core 并使用浏览器请求 `http://localhost:5000/home/list`，你将看到样式化为按钮的锚点元素。如果检查发送给客户端的 HTML，你会看到锚点元素已被转换如下：

```html
...
<a href="/home/list">Suppliers</a>
...
```

`href` 属性中使用的这个 URL 反映了 `@page` 指令，该指令已用于覆盖此页面中的默认路由约定。点击该元素，浏览器将显示 Razor 页面，如图 26-4 所示。

![图 26-4 使用锚点元素定位 Razor 页面](img/338050_9_En_26_Fig4_HTML.png)

**图 26-4** 使用锚点元素定位 Razor 页面

## 生成 URL（而非链接）

标签助手仅在锚点元素中生成 URL。如果你需要生成 URL（而非链接），则可以使用 `Url` 属性，该属性在控制器、页面模型和视图中均可用。此属性返回一个实现 `IUrlHelper` 接口的对象，该接口提供了一组生成 URL 的方法和扩展方法。以下是在视图中生成 URL 的 Razor 片段：

```razor
...
<div>@Url.Page("/suppliers/list")</div>
...
```

此片段生成一个 `div` 元素，其内容是指向 `/Suppliers/List` Razor 页面的 URL。相同的接口也用于控制器或页面模型类，例如以下语句：

```csharp
...
string url = Url.Action("List", "Home");
...
```

该语句生成一个指向 `Home` 控制器上 `List` 操作的 URL，并将其赋值给名为 `url` 的 `string` 变量。

## 使用 JavaScript 和 CSS 标签助手

ASP.NET Core 提供了用于通过 `script` 和 `link` 元素管理 JavaScript 文件和 CSS 样式表的标签助手。正如你将在后续章节中看到的，这些标签助手功能强大且灵活，但需要密切关注以避免产生意外结果。

### 管理 JavaScript 文件

`ScriptTagHelper` 类是 `script` 元素的内置标签助手，用于管理视图中 JavaScript 文件的包含，它使用表 26-4 中描述的属性，我将在后续章节中对此进行说明。

**表 26-4** `script` 元素的内置标签助手属性

| 名称 | 描述 |
| --- | --- |
| `asp-src-include` | 此属性用于指定将包含在视图中的 JavaScript 文件。 |
| `asp-src-exclude` | 此属性用于指定将从视图中排除的 JavaScript 文件。 |
| `asp-append-version` | 此属性用于缓存破坏，如“理解缓存破坏”侧边栏中所述。 |
| `asp-fallback-src` | 此属性用于指定在内容分发网络出现问题时使用的备用 JavaScript 文件。 |
| `asp-fallback-src-include` | 此属性用于选择在内容分发网络出现问题时将使用的 JavaScript 文件。 |
| `asp-fallback-src-exclude` | 此属性用于排除 JavaScript 文件，以在内容分发网络出现问题时阻止其使用。 |
| `asp-fallback-test` | 此属性用于指定一段 JavaScript 代码片段，该片段将用于确定 JavaScript 代码是否已从内容分发网络正确加载。 |

### 选择 JavaScript 文件

`asp-src-include` 属性用于使用通配符模式将 JavaScript 文件包含到视图中。通配符模式支持一组用于匹配文件的通配符，表 26-5 描述了最常见的通配符模式。

**表 26-5** 常见通配符模式

| 模式 | 示例 | 描述 |
| --- | --- | --- |
| `?` | `js/src?.js` | 此模式匹配除 `/` 之外的任意单个字符。示例匹配 `js` 目录中所有文件名以 `src` 开头、后跟任意字符、再以 `.js` 结尾的文件，例如 `js/src1.js` 和 `js/srcX.js`，但不匹配 `js/src123.js` 或 `js/mydir/src1.js`。 |
| `*` | `js/*.js` | 此模式匹配除 `/` 之外的任意数量字符。示例匹配 `js` 目录中所有扩展名为 `.js` 的文件，例如 `js/src1.js` 和 `js/src123.js`，但不匹配 `js/mydir/src1.js`。 |
| `**` | `js/**/*.js` | 此模式匹配包括 `/` 在内的任意数量字符。示例匹配 `js` 目录或其任何子目录中所有扩展名为 `.js` 的文件，例如 `/js/src1.js` 和 `/js/mydir/src1.js`。 |

通配符是一种确保视图包含应用程序所需 JavaScript 文件的有用方法，即使文件的确切路径发生变化（通常发生在文件名中包含版本号或包添加了额外文件时）。

清单 26-9 使用 `asp-src-include` 属性包含 `wwwroot/lib/jquery` 文件夹中的所有 JavaScript 文件，该文件夹是使用清单 26-4 中的命令安装的 jQuery 包的位置。

```razor
@ViewBag.Title
@RenderBody()
<script src="**/wwwroot/lib/jquery/**/*.js"></script>
```

**清单 26-9** 在 `Views/Shared` 文件夹的 `_SimpleLayout.cshtml` 文件中选择 JS 文件

模式在 `wwwroot` 文件夹内进行评估，我使用的模式定位任何具有 `js` 文件扩展名的文件，无论其在 `wwwroot` 文件夹中的位置如何；这意味着添加到项目中的任何 JavaScript 包都将包含在发送给客户端的 HTML 中。

重启 ASP.NET Core 并在浏览器中请求 `http://localhost:5000/home/list`，然后检查发送到浏览器的 HTML。你会看到布局中的单个 `script` 元素已被转换为每个 JavaScript 文件对应的 `script` 元素，如下所示：

```html
...
<script src="/lib/jquery/jquery.js"></script>
<script src="/lib/jquery/jquery.validate.js"></script>
...
```

如果你使用的是 Visual Studio，你可能没有意识到 jQuery 包包含这么多 JavaScript 文件，因为 Visual Studio 在解决方案资源管理器中隐藏了它们。要显示客户端包文件夹的完整内容，你可以展开解决方案资源管理器窗口中的各个嵌套条目，或者通过单击解决方案资源管理器窗口顶部的按钮来禁用文件嵌套，如图 26-5 所示。（Visual Studio Code 不会嵌套文件。）

![图 26-5 在 Visual Studio 解决方案资源管理器中禁用文件嵌套](img/338050_9_En_26_Fig5_HTML.jpg)

**图 26-5** 在 Visual Studio 解决方案资源管理器中禁用文件嵌套

## 理解源映射

JavaScript 文件会被压缩以减小体积，这意味着它们可以更快地传输到客户端并使用更少的带宽。压缩过程会移除文件中的所有空白字符，并重命名函数和变量，以便将诸如 `myHelpfullyNamedFunction` 这样有意义的名称替换为更少的字符，例如 `x1`。当使用浏览器的 JavaScript 调试器追踪压缩代码中的问题时，像 `x1` 这样的名称几乎让你无法跟踪代码的执行过程。

扩展名为 `map` 的文件是*源映射*，浏览器使用它们来帮助调试压缩后的代码，通过在压缩代码和开发者可读的未压缩源文件之间建立映射关系。当你打开浏览器的 F12 开发者工具时，浏览器会自动请求源映射，并使用它们来帮助调试应用程序的客户端代码。

## 缩小通配模式

没有应用程序会需要清单 26-9 中模式所选中的所有文件。许多包包含多个内容相似的 JavaScript 文件，通常会移除不太流行的功能以节省带宽。jQuery 包包含 `jquery.slim.js` 文件，该文件包含与 `jquery.js` 相同的代码，但没有处理异步 HTTP 请求和动画效果的功能。

这些文件中的每一个都有一个扩展名为 `min.js` 的对应文件，表示压缩文件。压缩通过移除所有空白字符并重命名函数和变量以使用更短的名称来减小 JavaScript 文件的大小。

每个包只需要一个 JavaScript 文件，如果你只需要压缩版本（大多数项目都是这种情况），那么你可以限制通配模式匹配的文件集，如清单 26-10 所示。

```razor
@ViewBag.Title
@RenderBody()
<script src="**/wwwroot/lib/jquery/**/*.min.js"></script>
```

**清单 26-10** 在 `Views/Shared` 文件夹中的 `_SimpleLayout.cshtml` 文件中选择压缩文件

重启 ASP.NET Core 并在浏览器中再次请求 `http://localhost:5000/home/list`，然后检查应用程序发送的 HTML。你会看到只选择了压缩文件。

```html
...
<script src="/lib/jquery/jquery.min.js"></script>
<script src="/lib/jquery/jquery.validate.min.js"></script>
...
```

# 缩小 JavaScript 文件的模式

缩小 JavaScript 文件的模式有所帮助，但浏览器最终仍会加载 jQuery 的普通版本和精简版本，以及 Bootstrap JavaScript 文件的捆绑版本和非捆绑版本。为了进一步缩小选择范围，我可以在模式中包含 `slim`，如清单 26-11 所示。

```cshtml
@ViewBag.Title
@RenderBody()
```

清单 26-11 在 `Views/Shared` 文件夹中的 `_SimpleLayout.cshtml` 文件中缩小焦点

重启 ASP.NET Core 并使用浏览器请求 `http://localhost:5000/home/list`，然后检查浏览器接收到的 HTML。`script` 元素已被转换如下：

```html
...
...
```

只有 jQuery 文件的一个版本会被发送到浏览器，同时保留了文件位置的灵活性。

## 排除文件

当你想要选择名称中包含特定术语（例如 `slim`）的文件时，缩小 JavaScript 文件的匹配模式会很有帮助。但当你想要的文件不包含该术语时，例如你想要完整版而非压缩版的文件，这种方法就无效了。幸运的是，你可以使用 `asp-src-exclude` 属性从 `asp-src-include` 属性匹配的列表中移除文件，如清单 26-12 所示。

```cshtml
@ViewBag.Title
@RenderBody()
```

清单 26-12 在 `Views/Shared` 文件夹中的 `_SimpleLayout.cshtml` 文件里排除文件

如果你重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/home/list`，然后检查 HTML 响应，你会看到 `script` 元素仅链接到 jQuery 库的完整压缩版本，如下所示：

```html
...
...
```

# 理解缓存破坏

静态内容，如图片、CSS 样式表和 JavaScript 文件，通常会被缓存，以防止对很少更改的内容的请求到达应用服务器。缓存可以通过多种方式实现：服务器可以告知浏览器缓存内容，应用程序可以使用缓存服务器来补充应用服务器，或者内容可以通过内容分发网络进行分发。并非所有缓存都在你的控制之下。例如，大型企业通常会安装缓存以减少带宽需求，因为很大比例的请求往往指向相同的站点或应用程序。

缓存的一个问题是，当你部署静态文件的新版本时，客户端不会立即收到，因为它们的请求仍然由之前缓存的内容提供服务。最终，缓存的内容会过期，新内容将被使用，但这会留下一段时期，在此期间应用程序控制器生成的动态内容与缓存提供的静态内容不同步。这可能导致布局问题或意外的应用程序行为，具体取决于已更新的内容。

解决这个问题被称为*缓存破坏*。其理念是允许缓存处理静态内容，但同时能立即反映服务器端所做的任何更改。标签助手类通过在静态内容的 URL 中添加一个包含校验和（作为版本号）的查询字符串来支持缓存破坏。例如，对于 JavaScript 文件，`ScriptTagHelper` 类通过 `asp-append-version` 属性支持缓存破坏，如下所示：

```html
...
...
```

启用缓存破坏功能后，发送到浏览器的 HTML 中会产生如下元素：

```html
...
...
```

标签助手将使用相同的版本号，直到你更改文件内容（例如更新 JavaScript 库），此时会计算出不同的校验和。版本号的添加意味着每次你更改文件时，客户端都会请求一个不同的 URL，缓存会将其视为对新内容的请求，而之前缓存的内容无法满足该请求，因此会将其传递给应用服务器。然后，该内容会像往常一样被缓存，直到下一次更新，届时会产生另一个带有不同版本的 URL。

## 使用内容分发网络

内容分发网络（CDN）用于将应用程序内容的请求分流到更靠近用户的服务器。浏览器不是从你的服务器请求 JavaScript 文件，而是从一个解析到地理上本地服务器的主机名请求该文件，这减少了加载文件所需的时间，并减少了你为应用程序配置的带宽需求。如果你拥有大量地理分布广泛的用户，那么注册 CDN 可能具有商业意义，但即使是最小、最简单的应用程序也能从使用大型科技公司运营的免费 CDN 中受益，这些 CDN 用于分发常见的 JavaScript 包，例如 jQuery。

在本章中，我将使用 CDNJS，它与库管理器工具在 ASP.NET Core 项目中安装客户端包时使用的 CDN 相同。你可以在 [`https://cdnjs.com`](https://cdnjs.com) 搜索包；对于清单 26-4 中安装的包和版本 jQuery 3.6.0，有六个 CDNJS URL。

*   [`https://cdnjs.cloudflare.com/ajax/libs/jquery/3.6.0/jquery.js`](https://cdnjs.cloudflare.com/ajax/libs/jquery/3.6.0/jquery.js)
*   [`https://cdnjs.cloudflare.com/ajax/libs/jquery/3.6.0/jquery.min.js`](https://cdnjs.cloudflare.com/ajax/libs/jquery/3.6.0/jquery.min.js)
*   [`https://cdnjs.cloudflare.com/ajax/libs/jquery/3.6.0/jquery.min.map`](https://cdnjs.cloudflare.com/ajax/libs/jquery/3.6.0/jquery.min.map)
*   [`https://cdnjs.cloudflare.com/ajax/libs/jquery/3.6.0/jquery.slim.js`](https://cdnjs.cloudflare.com/ajax/libs/jquery/3.6.0/jquery.slim.js)
*   [`https://cdnjs.cloudflare.com/ajax/libs/jquery/3.6.0/jquery.slim.min.js`](https://cdnjs.cloudflare.com/ajax/libs/jquery/3.6.0/jquery.slim.min.js)
*   [`https://cdnjs.cloudflare.com/ajax/libs/jquery/3.6.0/jquery.slim.min.map`](https://cdnjs.cloudflare.com/ajax/libs/jquery/3.6.0/jquery.slim.min.map)

这些 URL 提供了 jQuery 完整版和精简版的常规 JavaScript 文件、压缩后的 JavaScript 文件以及压缩文件的源映射。

CDN 的问题在于它们不受你所在组织的控制，这意味着它们可能会发生故障，导致你的应用程序虽然运行但无法按预期工作，因为 CDN 内容不可用。`ScriptTagHelper` 类提供了在客户端无法加载 CDN 内容时回退到本地文件的能力，如清单 26-13 所示。

```cshtml
@ViewBag.Title
@RenderBody()
```

清单 26-13 在 `Views/Shared` 文件夹中的 `_SimpleLayout.cshtml` 文件里使用 CDN 回退

`src` 属性用于指定 CDN URL。`asp-fallback-src` 属性用于指定一个本地文件，当 CDN 无法提供常规 `src` 属性指定的文件时，将使用该本地文件。为了判断 CDN 是否正常工作，`asp-fallback-test` 属性用于定义一段 JavaScript 片段，该片段将在浏览器中执行。如果该片段评估为 `false`，则将请求回退文件。

**提示：** `asp-fallback-src-include` 和 `asp-fallback-src-exclude` 属性可用于通过通配符模式选择本地文件。但是，鉴于 CDN `script` 元素选择的是单个文件，我建议使用 `asp-fallback-src` 属性来选择对应的本地文件，如示例所示。

使用浏览器请求 `http://localhost:5000/home/list`，你会看到 HTML 响应包含两个 `script` 元素，如下所示：

```html
...
(window.jQuery||document.write("\u003Cscript src=\u0022/lib/jquery/jquery.min.js\u0022\u003E\u003C/script\u003E"));
...
```

第一个`script`元素从 CDN 请求 JavaScript 文件。第二个`script`元素评估由`asp-fallback-test`属性指定的 JavaScript 片段，该属性检查第一个`script`元素是否已生效。如果该片段评估为`true`，则不执行任何操作，因为 CDN 工作正常。如果该片段评估为`false`，则会向 HTML 文档中添加一个新的`script`元素，指示浏览器从备用 URL 加载 JavaScript 文件。

测试备用设置非常重要，因为只有在 CDN 停止工作且用户无法访问应用程序时，您才会发现它们是否失败。检查备用设置的最简单方法是，将`src`属性指定的文件名更改为一个您知道不存在的名称（我在文件名后附加了`FAIL`一词），然后使用 F12 开发者工具查看浏览器发出的网络请求。您应该会看到 CDN 文件的错误，随后是对备用文件的请求。

**注意**

CDN 备用功能依赖于浏览器同步并按定义顺序加载和执行`script`元素的内容。目前有多种技术通过使过程异步来加速 JavaScript 的加载和执行，但这可能导致浏览器在从 CDN 检索文件并执行其内容之前就执行了备用测试，从而即使在 CDN 完全正常工作时也会请求备用文件，这违背了使用 CDN 的初衷。请勿将异步脚本加载与 CDN 备用功能混合使用。

## 管理 CSS 样式表

`LinkTagHelper`类是`link`元素的内置标签助手，用于在视图中管理 CSS 样式表的包含。此标签助手支持表 26-6 中描述的属性，我将在以下各节中进行演示。

**表 26-6** `link`元素的内置标签助手属性

| 名称 | 描述 |
| --- | --- |
| `asp-href-include` | 此属性用于为输出元素的`href`属性选择文件。 |
| `asp-href-exclude` | 此属性用于从输出元素的`href`属性中排除文件。 |
| `asp-append-version` | 此属性用于启用缓存破坏，如“理解缓存破坏”侧边栏中所述。 |
| `asp-fallback-href` | 此属性用于在 CDN 出现问题时指定备用文件。 |
| `asp-fallback-href-include` | 此属性用于选择在 CDN 出现问题时将使用的文件。 |
| `asp-fallback-href-exclude` | 此属性用于从 CDN 出现问题时将使用的文件集中排除文件。 |
| `asp-fallback-href-test-class` | 此属性用于指定将用于测试 CDN 的 CSS 类。 |
| `asp-fallback-href-test-property` | 此属性用于指定将用于测试 CDN 的 CSS 属性。 |
| `asp-fallback-href-test-value` | 此属性用于指定将用于测试 CDN 的 CSS 值。 |

### 选择样式表

`LinkTagHelper`与`ScriptTagHelper`共享许多功能，包括支持使用通配符模式来选择或排除 CSS 文件，从而无需单独指定它们。能够精确选择 CSS 文件与 JavaScript 文件同样重要，因为样式表可能有常规版本和压缩版本，并支持源映射。本书中一直用于设置 HTML 元素样式的流行 Bootstrap 包，将其 CSS 样式表包含在`wwwroot/lib/bootstrap/css`文件夹中。这些文件在 Visual Studio Code 中可见，但在 Visual Studio 解决方案资源管理器中，您需要展开每个项目或禁用嵌套才能看到它们，如图 26-6 所示。

![图 26-6 Bootstrap CSS 文件](img/338050_9_En_26_Fig6_HTML.jpg)

**图 26-6** Bootstrap CSS 文件

`bootstrap.css`文件是常规样式表，`bootstrap.min.css`文件是压缩版本，`bootstrap.css.map`文件是源映射。其他文件包含 CSS 功能的子集，以在不使用这些功能的应用程序中节省带宽。

清单 26-14 将布局中的常规`link`元素替换为使用`asp-href-include`和`asp-href-exclude`属性的元素。（我移除了 jQuery 的`script`元素，不再需要它。）

```
@ViewBag.Title
@RenderBody()
```

**清单 26-14** 在`Views/Shared`文件夹的`_SimpleLayout.cshtml`文件中选择样式表

选择 CSS 文件时需要与选择 JavaScript 文件时同样注意细节，因为很容易为同一文件的多个版本或您不想要的文件生成`link`元素。

### 使用内容分发网络

`LinkTag`助手类提供了一组属性，用于在 CDN 不可用时回退到本地内容，尽管测试样式表是否已加载的过程比测试 JavaScript 文件更复杂。清单 26-15 使用了 Bootstrap CSS 样式表的 CDNJS URL。

```
@ViewBag.Title
@RenderBody()
```

**清单 26-15** 在`Views/Shared`文件夹的`_SimpleLayout.cshtml`文件中为 CSS 使用 CDN

`href`属性用于指定 CDN URL，我使用了`asp-fallback-href`属性来选择在 CDN 不可用时将使用的文件。然而，测试 CDN 是否工作需要使用三个不同的属性，并理解所使用的 CSS 样式表定义的 CSS 类。

使用浏览器请求`http://localhost:5000/home/list`并检查响应中的 HTML 元素。您将看到布局中的`link`元素已被转换为三个独立的元素，如下所示：

```
...
!function(a,b,c,d){var e,f=document,
g=f.getElementsByTagName("SCRIPT"),
h=g[g.length1].previousElementSibling,
i=f.defaultView&&f.defaultView.getComputedStyle ?
f.defaultView.getComputedStyle(h) : h.currentStyle;
if(i&&i[a]!==b)for(e=0;e<d.length;e++)f.write("<link "+c+"href=\u0022"+d[e]+"\u0022/>")}("display","inline-block",
["/lib/bootstrap/css/bootstrap.min.css"],
"rel=\u0022stylesheet\u0022 ");
...
```

为了使转换更容易理解，我格式化了 JavaScript 代码并缩短了 URL。

第一个元素是一个常规的`link`，其`href`属性指定了 CDN 文件。第二个元素是一个`meta`元素，它指定了视图中`asp-fallback-test-class`属性中的类。我在清单中指定了`btn`类，这意味着会向发送到浏览器的 HTML 中添加一个如下所示的元素：

```
```

您指定的 CSS 类必须定义在将从 CDN 加载的样式表中。我指定的`btn`类为 Bootstrap 按钮元素提供了基本格式。

`asp-fallback-test-property`属性用于指定当 CSS 类应用于元素时设置的 CSS 属性，而`asp-fallback-test-value`属性用于指定其将被设置的值。

标签助手创建的`script`元素包含 JavaScript 代码，该代码向指定类添加一个元素，然后测试 CSS 属性的值以确定 CDN 样式表是否已加载。如果没有，则会为备用文件创建一个`link`元素。Bootstrap 的`btn`类将`display`属性设置为`inline-block`，这提供了测试浏览器是否能够从 CDN 加载 Bootstrap 样式表的方法。

**提示**

## 测试第三方包的方法

找出如何测试第三方包（如 Bootstrap）的最简单方法是使用浏览器的 F12 开发者工具。为了确定清单 26-15 中的测试，我将一个元素分配给了`btn`类，然后在浏览器中检查它，查看该类更改的各个 CSS 属性。我发现这比尝试阅读冗长复杂的样式表更容易。

## 处理图像元素

`ImageTagHelper`类用于通过`img`元素的`src`属性为图像提供缓存破坏功能，允许应用程序利用缓存的同时确保对图像的修改能够立即反映。`ImageTagHelper`类在定义了`asp-append-version`属性的`img`元素上运行，该属性在表 26-7 中进行了快速参考说明。

**表 26-7 图像元素的内置标签助手属性**

| 名称 | 描述 |
| --- | --- |
| `asp-append-version` | 此属性用于启用缓存破坏功能，如“理解缓存破坏”侧边栏中所述。 |

在清单 26-16 中，我在共享布局中添加了一个`img`元素，用于显示我在本章开始时添加到项目中的城市天际线图像。我还将`link`元素重置为使用本地文件以简化内容。

```
@ViewBag.Title

@RenderBody()

Listing 26-16

Adding an Image in the _SimpleLayout.cshtml File in the Views/Shared Folder
```

重启 ASP.NET Core 和浏览器，请求`http://localhost:5000/home/list`，将产生如图 26-7 所示的响应。

![图 26-7](img/338050_9_En_26_Fig7_HTML.png)

**图 26-7 使用图像**

检查 HTML 响应，您会看到用于请求图像文件的 URL 包含一个版本校验和，如下所示：

```
...

...
```

添加校验和确保对文件的任何更改都能穿透任何缓存，避免提供过时的内容。

# 使用数据缓存

`CacheTagHelper`类允许缓存内容片段，以加速视图或页面的渲染。要缓存的内容使用`cache`元素表示，该元素使用表 26-8 中所示的属性进行配置。

**表 26-8 `cache`元素的内置标签助手属性**

| 名称 | 描述 |
| --- | --- |
| `enabled` | 此`bool`属性用于控制是否缓存`cache`元素的内容。省略此属性将启用缓存。 |
| `expires-on` | 此属性用于指定缓存内容过期的绝对时间，表示为`DateTime`值。 |
| `expires-after` | 此属性用于指定缓存内容过期的相对时间，表示为`TimeSpan`值。 |
| `expires-sliding` | 此属性用于指定自上次使用后缓存内容过期的滑动时间，表示为`TimeSpan`值。 |
| `vary-by-header` | 此属性用于指定请求头的名称，该请求头将用于管理缓存内容的不同版本。 |
| `vary-by-query` | 此属性用于指定查询字符串键的名称，该键将用于管理缓存内容的不同版本。 |
| `vary-by-route` | 此属性用于指定路由变量的名称，该变量将用于管理缓存内容的不同版本。 |
| `vary-by-cookie` | 此属性用于指定 Cookie 的名称，该 Cookie 将用于管理缓存内容的不同版本。 |
| `vary-by-user` | 此`bool`属性用于指定是否使用经过身份验证的用户名来管理缓存内容的不同版本。 |
| `vary-by` | 此属性被评估以提供一个键，用于管理内容的不同版本。 |
| `priority` | 此属性用于指定相对优先级，当内存缓存空间不足并清除未过期的缓存内容时，将考虑此优先级。 |

> **注意**
> 缓存是重用内容片段的有用工具，这样就不必为每个请求重新生成它们。但有效使用缓存需要仔细思考和规划。虽然缓存可以提高应用程序的性能，但它也可能产生奇怪的效果，例如用户收到过时的内容、多个缓存包含不同版本的内容，以及由于来自应用程序先前版本的缓存内容与新版本的内容混合而导致更新部署失败。除非您有明确定义的需要解决的性能问题，否则不要启用缓存，并确保您了解缓存将产生的影响。

清单 26-17 将上一节中的`img`元素替换为包含时间戳的内容。

```
@ViewBag.Title

Uncached timestamp: @DateTime.Now.ToLongTimeString()

Cached timestamp: @DateTime.Now.ToLongTimeString()

@RenderBody()

Listing 26-17

Caching Content in the _SimpleLayout.cshtml File in the Views/Shared Folder
```

`cache`元素用于表示应缓存的内容区域，并已应用于包含时间戳的其中一个`h6`元素。重启 ASP.NET Core 和浏览器，请求`http://localhost:5000/home/list`，两个时间戳将相同。重新加载浏览器，您会看到其中一个`h6`元素使用了缓存内容，时间戳不会改变，如图 26-8 所示。

![图 26-8](img/338050_9_En_26_Fig8_HTML.png)

**图 26-8 使用缓存标签助手**

## 使用分布式缓存存储内容

`CacheTagHelper`类使用的缓存是基于内存的，这意味着其容量受可用 RAM 限制，并且每个应用程序服务器维护一个单独的缓存。当容量不足时，内容将从缓存中逐出，并且当应用程序停止或重启时，整个缓存内容将丢失。
`distributed-cache`元素可用于将内容存储在共享缓存中，这确保所有应用程序服务器使用相同的数据，并且缓存能够在重启后存活。`distributed-cache`元素使用与`cache`元素相同的属性进行配置，如表 26-8 所述。有关设置分布式缓存的详细信息，请参见第 17 章。

## 设置缓存过期

`expires-*`属性允许您指定缓存内容何时过期，可以表示为绝对时间、相对于当前时间的时间，或者指定缓存内容未被请求的持续时间。在清单 26-18 中，我使用了`expires-after`属性来指定内容应缓存 15 秒。

```
@ViewBag.Title

Uncached timestamp: @DateTime.Now.ToLongTimeString()

Cached timestamp: @DateTime.Now.ToLongTimeString()

@RenderBody()

Listing 26-18

Setting Cache Expiry in the _SimpleLayout.cshtml File in the Views/Shared Folder
```

重启 ASP.NET Core 并使用浏览器请求`http://localhost:5000/home/list`，然后重新加载页面。15 秒后，缓存内容将过期，并创建新的内容部分。

## 设置固定过期时间点

您可以使用`expires-on`属性指定缓存内容过期的固定时间，该属性接受一个`DateTime`值，如清单 26-19 所示。

```
@ViewBag.Title

Uncached timestamp: @DateTime.Now.ToLongTimeString()

Cached timestamp: @DateTime.Now.ToLongTimeString()

@RenderBody()

Listing 26-19

Setting Cache Expiry in the _SimpleLayout.cshtml File in the Views/Shared Folder
```

我已指定数据应缓存到 2100 年。这不是一个有用的缓存策略，因为应用程序很可能在下个世纪开始之前重启，但它确实说明了如何指定未来的固定时间点，而不是相对于内容被缓存时表达过期时间。

## 设置最后使用过期时间

`expires-sliding`属性用于指定一个时间段，超过该时间段后，如果内容未被从缓存中检索，则过期。在清单 26-20 中，我指定了 10 秒的滑动过期时间。

```
```

# 使用缓存变体

默认情况下，所有请求都接收相同的缓存内容。`CacheTagHelper`类可以维护不同版本的缓存内容，并使用它们来满足不同类型的HTTP请求，通过使用名称以`vary-by`开头的属性之一来指定。清单 26-21 展示了使用`vary-by-route`属性基于路由系统匹配的`action`值创建缓存变体。

```cshtml
@ViewBag.Title

Uncached timestamp: @DateTime.Now.ToLongTimeString()

Cached timestamp: @DateTime.Now.ToLongTimeString()

@RenderBody()
```

**Listing 26-21** Creating a Variation in the `_SimpleLayout.cshtml` File in the `Views/Shared` Folder

如果您重启 ASP.NET Core 并使用两个浏览器标签页分别请求`http://localhost:5000/home/index`和`http://localhost:5000/home/list`，您将看到每个窗口都接收自己的缓存内容及其自己的过期时间，因为每个请求产生不同的`action`路由值。

> **提示**
> 如果您使用 Razor Pages，则可以通过使用`page`作为路由系统匹配的值来实现相同的效果。

## 使用托管环境标签助手

`EnvironmentTagHelper`类应用于自定义的`environment`元素，并根据托管环境（我在第 15 章和第 16 章中描述过）决定 HTML 发送到浏览器时是否包含某个区域的内容。`environment`元素依赖于`names`属性，我在表 26-9 中描述了该属性。

**表 26-9** `environment`元素的内置标签助手属性

| 名称 | 描述 |
| --- | --- |
| `names` | 此属性用于指定一个逗号分隔的托管环境名称列表，对于这些环境，`environment`元素中包含的内容将包含在发送给客户端的 HTML 中。 |

在清单 26-22 中，我向共享布局添加了`environment`元素，为开发和生产托管环境在视图中包含不同的内容。

```cshtml
@ViewBag.Title

This is Development

This is Production

@RenderBody()
```

**Listing 26-22** Using `environment` in the `_SimpleLayout.cshtml` File in the `Views/Shared` Folder

`environment`元素检查当前的托管环境名称，并包含或省略其包含的内容（`environment`元素本身始终从发送给客户端的 HTML 中省略）。图 26-9 显示了开发和生产环境的输出。（有关如何设置环境的详细信息，请参见第 15 章。）

![图 26-9](img/338050_9_En_26_Fig9_HTML.png)

**图 26-9** 使用托管环境管理内容

## 总结

在本章中，我描述了基本的內置标签助手，并解释了如何使用它们来转换`anchor`、`link`、`script`和`image`元素。我还解释了如何缓存内容片段以及如何根据应用程序的环境渲染内容。在下一章中，我将描述 ASP.NET Core 为处理 HTML 表单提供的标签助手。

# 27. 使用表单标签助手

在本章中，我描述了用于创建 HTML 表单的内置标签助手。这些标签助手确保表单提交到正确的操作或页面处理程序方法，并且元素准确地表示特定的模型属性。表 27-1 将表单标签助手置于上下文中。

**表 27-1** 表单标签助手上下文

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 这些内置标签助手转换 HTML 表单元素。 |
| 为什么它们有用？ | 这些标签助手确保 HTML 表单反映应用程序的路由配置和数据模型。 |
| 如何使用它们？ | 标签助手通过`asp-*`属性应用于 HTML 元素。 |
| 是否有任何陷阱或限制？ | 这些标签助手可靠且可预测，没有严重问题。 |
| 是否有替代方案？ | 您不必使用标签助手，如果愿意，也可以在没有它们的情况下定义表单。 |

表 27-2 总结了本章内容。

**表 27-2** 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 指定表单如何提交 | 使用表单标签助手属性。 | 10–13 |
| 转换`input`元素 | 使用输入标签助手属性。 | 14–22 |
| 转换`label`元素 | 使用标签标签助手属性。 | 23 |
| 填充`select`元素 | 使用选择标签助手属性。 | 24–26 |
| 转换文本区域 | 使用文本区域标签助手属性。 | 27 |
| 防止跨站点请求伪造 | 启用反伪造功能。 | 28–32 |

## 本章准备

本章使用第 26 章中的 WebApp 项目。为准备本章，请将`Views/Shared`文件夹中的`_SimpleLayout.cshtml`文件内容替换为清单 27-1 所示的内容。

> **提示**
> 您可以从[`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6)下载本章以及本书所有其他章节的示例项目。如果运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```cshtml
@ViewBag.Title

@RenderBody()
```

**Listing 27-1** The Contents of the `_SimpleLayout.cshtml` File in the `Views/Shared` Folder

本章使用控制器视图和 Razor Pages 来呈现类似的内容。为了更容易区分控制器和页面，请将清单 27-2 中所示的路由添加到`Program.cs`文件中。

```csharp
using Microsoft.EntityFrameworkCore;
using WebApp.Models;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext(opts => {
    opts.UseSqlServer(builder.Configuration[
        "ConnectionStrings:ProductConnection"]);
    opts.EnableSensitiveDataLogging(true);
});

builder.Services.AddControllersWithViews();
builder.Services.AddRazorPages();
builder.Services.AddSingleton<SeedData>();

var app = builder.Build();

app.UseStaticFiles();

//app.MapControllers();
//app.MapDefaultControllerRoute();

app.MapControllerRoute("forms",
    "controllers/{controller=Home}/{action=Index}/{id?}");
app.MapRazorPages();

var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService<ProductDbContext>();
SeedData.SeedDatabase(context);

app.Run();
```

**清单 27-2** 在 WebApp 文件夹的 `Program.cs` 文件中添加路由

新路由引入了一个静态路径段，明确表明某个 URL 指向一个控制器。

## 删除数据库

打开一个新的 PowerShell 命令提示符，导航到包含 `WebApp.csproj` 文件的文件夹，然后运行清单 27-3 所示的命令来删除数据库。

```bash
dotnet ef database drop --force
```

dotnet ef database drop --force

```

**清单 27-3 删除数据库**

## 运行示例应用程序

使用 PowerShell 命令提示符运行清单 27-4 所示的命令。

```bash
dotnet run
```

**清单 27-4 运行示例应用程序**

使用浏览器请求 `http://localhost:5000/controllers/home/list`，将显示产品列表，如图 27-1 所示。

![图 27-1](img/338050_9_En_27_Fig1_HTML.jpg)

**图 27-1 运行示例应用程序**

## 理解表单处理模式

大多数 HTML 表单都遵循一个明确的模式，如图 27-2 所示。首先，浏览器发送一个 HTTP GET 请求，服务器返回包含表单的 HTML 响应，使用户能够向应用程序提供数据。用户点击按钮，通过 HTTP POST 请求提交表单数据，应用程序接收并处理用户数据。数据处理完成后，发送一个响应，将浏览器重定向到一个确认用户操作的 URL。

![图 27-2](img/338050_9_En_27_Fig2_HTML.jpg)

**图 27-2 HTML 的 Post/Redirect/Get 模式**

这被称为 Post/Redirect/Get 模式，重定向非常重要，因为它意味着用户可以点击浏览器的重新加载按钮而不会再次发送 POST 请求，从而避免无意中重复操作。在接下来的章节中，我将展示如何通过控制器和 Razor Pages 遵循此模式。我将从该模式的基本实现开始，然后演示如何使用标签助手进行改进，并在第 28 章中介绍模型绑定功能。

## 创建处理表单的控制器

处理表单的控制器是通过结合前面章节描述的功能创建的。在 `Controllers` 文件夹中添加一个名为 `FormController.cs` 的类文件，代码如清单 27-5 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;

namespace WebApp.Controllers {
    public class FormController : Controller {
        private DataContext context;

        public FormController(DataContext dbContext) {
            context = dbContext;
        }

        public async Task Index(long id = 1) {
            return View("Form", await context.Products.FindAsync(id));
        }

        [HttpPost]
        public IActionResult SubmitForm() {
            foreach (string key in Request.Form.Keys
                .Where(k => !k.StartsWith("_"))) {
                TempData[key] = string.Join(", ", Request.Form[key]);
            }
            return RedirectToAction(nameof(Results));
        }

        public IActionResult Results() {
            return View();
        }
    }
}
```

**清单 27-5 Controllers 文件夹中 FormController.cs 文件的内容**

`Index` 操作方法选择名为 `Form` 的视图，该视图将向用户呈现一个 HTML 表单。当用户提交表单时，将由 `SubmitForm` 操作接收，该操作已使用 `HttpPost` 属性进行修饰，因此只能接收 HTTP POST 请求。此操作方法处理通过 `HttpRequest.Form` 属性提供的 HTML 表单数据，以便使用临时数据功能进行存储。临时数据功能可用于将数据从一个请求传递到另一个请求，但只能用于存储简单数据类型。每个表单数据值都呈现为一个字符串数组，我将其转换为单个逗号分隔的字符串进行存储。浏览器被重定向到 `Results` 操作方法，该方法选择默认视图。

**提示：** 仅显示名称不以**下划线**开头的表单数据值。我将在本章后面的“使用防伪功能”部分解释原因。

为了给控制器提供视图，创建 `Views/Form` 文件夹，并向其中添加一个名为 `Form.cshtml` 的 Razor 视图文件，内容如清单 27-6 所示。

```html
@model Product
@{  Layout = "_SimpleLayout"; }

<form method="post" action="/controllers/form/submitform">
    <div>
        <label>Name</label>
        <input name="name" value="@Model?.Name" />
    </div>
    <button type="submit">Submit</button>
</form>
```

**清单 27-6 Views/Form 文件夹中 Form.cshtml 文件的内容**

此视图包含一个简单的 HTML 表单，配置为通过 POST 请求将其数据提交到 `SubmitForm` 操作方法。表单包含一个 `input` 元素，其值通过 Razor 表达式设置。接下来，向 `Views/Form` 文件夹添加一个名为 `Results.cshtml` 的 Razor 视图，内容如清单 27-7 所示。

```html
@{ Layout = "_SimpleLayout"; }

<h2>Form Data</h2>
<table>
    @foreach (string key in TempData.Keys) {
        <tr>
            <td>@key</td>
            <td>@TempData[key]</td>
        </tr>
    }
</table>
<a href="/controllers/form">Return</a>
```

**清单 27-7 Views/Form 文件夹中 Results.cshtml 文件的内容**

此视图将表单数据显示回给用户。我将在第 31 章中展示如何以更有用的方式处理表单数据，但本章的重点是创建表单，看到表单中包含的数据足以入门。

重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/controllers/form` 查看 HTML 表单。在文本字段中输入一个值，然后点击 Submit 发送 POST 请求，该请求将由 `SubmitForm` 操作处理。表单数据将存储为临时数据，浏览器将被重定向，产生如图 27-3 所示的响应。

![图 27-3](img/338050_9_En_27_Fig3_HTML.png)

**图 27-3 使用控制器呈现和处理 HTML 表单**

## 创建处理表单的 Razor Page

同样的模式也可以使用 Razor Pages 实现。需要一个页面来呈现和处理表单数据，另一个页面显示结果。在 `Pages` 文件夹中添加一个名为 `FormHandler.cshtml` 的 Razor Page，内容如清单 27-8 所示。

```html
@page "/pages/form/{id:long?}"
@model FormHandlerModel
@using Microsoft.AspNetCore.Mvc.RazorPages

<form method="post">
    <div>
        <label>Name</label>
        <input name="name" value="@Model?.Product?.Name" />
    </div>
    <button type="submit">Submit</button>
</form>

@functions {
    [IgnoreAntiforgeryToken]
    public class FormHandlerModel : PageModel {
        private DataContext context;

        public FormHandlerModel(DataContext dbContext) {
            context = dbContext;
        }
```

# 使用标签助手改进 HTML 表单

上一节的示例展示了处理 HTML 表单的基本机制，但 ASP.NET Core 包含可转换表单元素的标签助手。在接下来的章节中，我将介绍这些标签助手并演示其用法。

## 处理表单元素

`FormTagHelper`类是`form`元素的内置标签助手，用于管理 HTML 表单的配置，使其能够定位到正确的操作或页面处理程序，而无需硬编码 URL。该标签助手支持表 27-3 中描述的属性。

**表 27-3** 表单元素的内置标签助手属性

| 名称 | 描述 |
| --- | --- |
| `asp-controller` | 此属性用于为`action`属性 URL 指定路由系统的`controller`值。如果省略，则使用渲染视图的控制器。 |
| `asp-action` | 此属性用于为`action`属性 URL 指定路由系统的操作方法。如果省略，则使用渲染视图的操作。 |
| `asp-page` | 此属性用于指定 Razor 页面的名称。 |
| `asp-page-handler` | 此属性用于指定将用于处理请求的处理程序方法的名称。你可以在第 9 章的 SportsStore 应用程序中看到此属性的示例。 |
| `asp-route-*` | 名称以`asp-route-`开头的属性用于为操作属性 URL 指定附加值，例如`asp-route-id`属性用于为路由系统的`id`段提供值。 |
| `asp-route` | 此属性用于指定将用于生成`action`属性 URL 的路由名称。 |
| `asp-antiforgery` | 此属性控制是否将防伪信息添加到视图中，如“使用防伪功能”一节所述。 |
| `asp-fragment` | 此属性为生成的 URL 指定片段。 |

### 设置表单目标

`FormTagHelper`转换`form`元素，使其能够定位到操作方法或 Razor 页面，而无需硬编码 URL。此标签助手支持的属性与第 26 章中描述的锚点元素的工作方式相同，并使用属性提供值，通过 ASP.NET Core 路由系统生成 URL。清单 27-10 修改了`Form`视图中的`form`元素以应用标签助手。

**注意**

如果`form`元素定义时没有`method`属性，则标签助手将添加一个值为`post`的属性，这意味着表单将使用 HTTP POST 请求提交。如果你省略了`method`属性，期望浏览器遵循 HTML5 规范并使用 HTTP GET 请求发送表单，这可能会导致意外结果。最好始终指定`method`属性，以便明确表单应如何提交。

```csharp
@model Product

@{  Layout = "_SimpleLayout"; }

<h2>HTML Form</h2>

<form asp-action="ReceiveForm" method="post">
    <div>Name</div>
    <input name="Name" value="@Model?.Name" />
    <button type="submit">Submit</button>
</form>
```

**清单 27-10** 在 Views/Form 文件夹中的 Form.cshtml 文件中使用标签助手

`asp-action`属性用于指定将接收 HTTP 请求的操作名称。路由系统用于生成 URL，就像第 26 章中描述的锚点元素一样。清单 27-10 中未使用`asp-controller`属性，这意味着渲染视图的控制器将用于 URL。

`asp-page`属性也用于选择 Razor 页面作为表单的目标，如清单 27-11 所示。

```html
...

<h2>HTML Form</h2>

<form asp-page="FormHandler" method="post">
    <div>Name</div>
    <input name="Name" value="@Model?.Name" />
    <button type="submit">Submit</button>
</form>

...
```

**清单 27-11** 在 Pages 文件夹中的 FormHandler.cshtml 文件中设置表单目标

重启 ASP.NET Core，使用浏览器导航至`http://localhost:5000/controllers/form`，并检查浏览器接收到的 HTML；你将看到标签助手已向`form`元素添加了`action`属性，如下所示：

```html
...

<form method="post" action="/controllers/receiveform">

...

...
```

路由系统用于生成将定位到指定操作方法的 URL，这意味着对路由配置的更改将自动反映在表单 URL 中。请求`http://localhost:5000/pages/form`，你将看到`form`元素已被转换为定位到页面 URL，如下所示：

```html
...

<form method="post" action="/pages/formhandler">

...

...
```

---

## 代码清单与说明

```csharp
public Product? Product { get; set; }

public async Task OnGetAsync(long id = 1) {
    Product = await context.Products.FindAsync(id);
}

public IActionResult OnPost() {
    foreach (string key in Request.Form.Keys
        .Where(k => !k.StartsWith("_"))) {
        TempData[key] = string.Join(", ", Request.Form[key]);
    }
    return RedirectToPage("FormResults");
}
```

**清单 27-8** Pages 文件夹中 FormHandler.cshtml 文件的内容

`OnGetAsync`处理程序方法从数据库中检索`Product`，视图使用该数据设置 HTML 表单中`input`元素的值。该表单配置为发送 HTTP POST 请求，由`OnPost`处理程序方法处理。表单数据存储为临时数据，浏览器被重定向到名为`FormResults`的表单。要创建浏览器将重定向到的页面，请将名为`FormResults.cshtml`的 Razor 页面添加到`Pages`文件夹，其内容如清单 27-9 所示。

**提示**

清单 27-8 中的页面模型类使用了`IgnoreAntiforgeryToken`属性进行修饰，该属性在“使用防伪功能”一节中进行了描述。

```html
@page "/pages/results"

<h2>Form Data</h2>

@foreach (string key in TempData.Keys) {
  <div>
    <span>@key</span>
    <span>@TempData[key]</span>
  </div>
}

<a href="/pages/form">Return</a>
```

**清单 27-9** Pages 文件夹中 FormResults.cshtml 文件的内容

此页面无需代码，它直接访问临时数据并以表格形式显示。重启 ASP.NET Core，使用浏览器导航至`http://localhost:5000/pages/form`，在文本字段中输入一个值，然后点击提交按钮。表单数据将由清单 27-9 中定义的`OnPost`方法处理，浏览器将重定向至`/pages/results`，该页面显示表单数据，如图 27-4 所示。

**提示**

如果你收到`RuntimeBinderException`异常，提示`System.Dynamic.DynamicObject`不包含`Title`的定义，则需要清除浏览器 Cookie，重启 ASP.NET Core，然后重试。

![图 27-4](img/338050_9_En_27_Fig4_HTML.png)

**图 27-4** 使用 Razor Pages 渲染和处理 HTML 表单

##### 转换表单按钮

发送表单的按钮可以定义在`form`元素之外。在这些情况下，按钮具有一个`form`属性，其值对应于其所关联表单元素的`id`属性，以及一个指定表单目标 URL 的`formaction`属性。

标签助手将通过`asp-action`、`asp-controller`或`asp-page`属性生成`formaction`属性，如清单 27-12 所示。

```
@model Product

@{  Layout = "_SimpleLayout"; }

<h2>HTML Form</h2>

<form asp-action="ReceiveForm" method="post" id="htmlform">

    <div>Name</div>

    <input name="Name" value="@Model?.Name" />

    <button type="submit">Submit</button>

</form>

<button type="submit" form="htmlform" asp-action="ReceiveForm">Submit (Outside Form)</button>
```

**清单 27-12**
在 `Views/Form` 文件夹的 `Form.cshtml` 文件中转换按钮

添加到`form`元素的`id`属性值被`button`用作`form`属性的值，这告诉浏览器在单击按钮时提交哪个表单。表 27-3 中描述的属性用于标识表单的目标，标签助手将在渲染视图时使用路由系统生成 URL。清单 27-13 将相同的技术应用于 Razor 页面。

```
...

<h2>HTML Form</h2>

<form asp-page="FormHandler" method="post" id="htmlform">

    <div>Name</div>

    <input name="Name" value="@Model?.Name" />

    <button type="submit">Submit</button>

</form>

<button type="submit" form="htmlform" asp-page="FormHandler">Submit (Outside Form)</button>

...
```

**清单 27-13**
在 `Pages` 文件夹的 `FormHandler.cshtml` 文件中转换按钮

# 重启 ASP.NET Core

重启 ASP.NET Core，使用浏览器请求 `http://localhost:5000/controllers/form` 或 `http://localhost:5000/pages/form`，并检查发送到浏览器的 HTML。你会看到表单外部的 `button` 元素已被转换如下：

```
...

Submit (Outside Form)

...
```

点击该按钮即可提交表单，其效果与定义在表单元素内部的按钮相同，如图 27-5 所示。

![img/338050_9_En_27_Fig5_HTML.png](img/338050_9_En_27_Fig5_HTML.png)

**图 27-5**
在表单元素外部定义按钮

## 处理 `input` 元素

`input` 元素是 HTML 表单的核心，为用户向应用程序提供非结构化数据提供了主要手段。`InputTagHelper` 类用于转换 `input` 元素，使其反映所收集视图模型属性的数据类型和格式，并使用表 27-4 中描述的属性。

**表 27-4**
`input` 元素的内置标记帮助器属性

| 名称 | 描述 |
| --- | --- |
| `asp-for` | 此属性用于指定 `input` 元素所代表的视图模型属性。 |
| `asp-format` | 此属性用于指定 `input` 元素所代表的视图模型属性值的格式。 |

`asp-for` 属性被设置为视图模型属性的名称，随后用于设置 `input` 元素的 `name`、`id`、`type` 和 `value` 属性。清单 27-14 修改了控制器视图中的 `input` 元素，以使用 `asp-for` 属性。

```
@model Product

@{  Layout = "_SimpleLayout"; }

HTML Form

Name

Submit

Submit (Outside Form)
```

**清单 27-14**
在 `Views/Form` 文件夹的 `Form.cshtml` 文件中配置 `input` 元素

此标记帮助器使用模型表达式（如第 25 章所述），因此 `asp-for` 属性的值无需使用 `@` 字符指定。如果你重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/controllers/form` 检查应用程序返回的 HTML，你会看到标记帮助器已将 `input` 元素转换如下：

```
...

Name

...
```

`id` 和 `name` 属性的值通过模型表达式获取，确保在创建表单时不会引入拼写错误。其他属性则更为复杂，将在后续章节或第 29 章中描述，届时我会解释 ASP.NET Core 对数据验证的支持。

### 在 Razor Pages 中选择模型属性

本章描述的此标记帮助器及其他标记帮助器的 `asp-for` 属性也可用于 Razor Pages，但转换后元素中 `name` 和 `id` 属性的值会包含页面模型属性的名称。例如，以下元素通过页面模型的 `Product` 属性选择了 `Name` 属性：

```
...

...
```

转换后的元素将具有以下 `id` 和 `name` 属性：

```
...

...
```

在使用模型绑定功能接收表单数据时，这一差异非常重要，如第 28 章所述。

## 转换 `input` 元素的 `type` 属性

`input` 元素的 `type` 属性告诉浏览器如何显示该元素，以及应如何限制用户输入的值。清单 27-14 中的 `input` 元素被配置为 `text` 类型，这是默认的 `input` 元素类型，不提供任何限制。清单 27-15 向表单中添加了另一个 `input` 元素，这将更有效地演示 `type` 属性的处理方式。

```
@model Product

@{  Layout = "_SimpleLayout"; }

HTML Form

Id

Name

Submit

Submit (Outside Form)
```

**清单 27-15**
在 `Views/Form` 文件夹的 `Form.cshtml` 文件中添加 `input` 元素

新元素使用 `asp-for` 属性来选择视图模型的 `ProductId` 属性。重启 ASP.NET Core 并打开浏览器，请求 `http://localhost:5000/controllers/form`，即可查看标记帮助程序如何转换该元素。

```
...

Id

...
```

`type` 属性的值由 `asp-for` 属性指定的视图模型属性类型决定。`ProductId` 属性的类型是 C# 的 `long` 类型，这导致标记帮助程序将 `input` 元素的 `type` 属性设置为 `number`，从而限制该元素只能接受数字字符。`data-val` 和 `data-val-required` 属性被添加到 `input` 元素中，以辅助验证，相关内容在第 29 章中描述。表 27-5 描述了不同的 C# 类型如何用于设置 `input` 元素的 `type` 属性。

**表 27-5** C# 属性类型及其生成的输入元素类型

| C# 类型 | input 元素的 `type` 属性 |
| --- | --- |
| `byte`, `sbyte`, `int`, `uint`, `short`, `ushort`, `long`, `ulong` | `number` |
| `float`, `double`, `decimal` | `text`，并附带用于模型验证的额外属性，如第 29 章所述 |
| `bool` | `checkbox` |
| `string` | `text` |
| `DateTime` | `datetime` |

**注意**

浏览器对 `type` 属性的解释存在一定自由度。并非所有浏览器都能响应 HTML 规范中定义的所有 `type` 值，即使响应，其实现方式也存在差异。`type` 属性可以作为表单中期望数据类型的有用提示，但你应该使用模型验证功能来确保用户提供可用数据，如第 29 章所述。

`float`、`double` 和 `decimal` 类型生成的 `input` 元素的 `type` 为 `text`，因为并非所有浏览器都允许使用全部字符范围来表达这些类型的合法值。为了向用户提供反馈，标记帮助程序向 `input` 元素添加了与第 29 章所述验证功能配合使用的属性。你可以通过在 `input` 元素上显式定义 `type` 属性来覆盖表 27-5 中显示的默认映射。标记帮助程序不会覆盖你定义的值，这允许你指定 `type` 属性值。

这种方法的缺点是你必须记住在生成给定模型属性 `input` 元素的所有视图中设置 `type` 属性。一种更优雅且可靠的方法是将表 27-6 中描述的属性之一应用于 C# 模型类中的属性。

**表 27-6** 输入元素类型属性

| 属性 | input 元素的 `type` 属性 |
| --- | --- |
| `[HiddenInput]` | `hidden` |
| `[Text]` | `text` |
| `[Phone]` | `tel` |
| `[Url]` | `url` |
| `[EmailAddress]` | `email` |
| `[DataType(DataType.Password)]` | `password` |
| `[DataType(DataType.Time)]` | `time` |
| `[DataType(DataType.Date)]` | `date` |

**提示**

如果模型属性不属于表 27-5 中的类型，并且未使用属性进行修饰，则标记帮助程序会将 `input` 元素的 `type` 属性设置为 `text`。

### 格式化输入元素的值

当操作方法向视图提供视图模型对象时，标记帮助程序使用 `asp-for` 属性指定的属性值来设置 `input` 元素的 `value` 属性。`asp-format` 属性用于指定该数据值的格式化方式。为了演示默认格式化，清单 27-16 向 `Form` 视图添加了一个新的 `input` 元素。

```
@model Product

@{  Layout = "_SimpleLayout"; }

HTML 表单

Id

Name

Price

提交

提交（表单外）
```

### 清单 27-16
在 `Views/Form` 文件夹的 `Form.cshtml` 文件中添加元素

```
...

...
```

重启 ASP.NET Core，使用浏览器导航至 `http://localhost:5000/controllers/form/index/5`，并检查浏览器接收到的 HTML。默认情况下，`input` 元素的 `value` 使用模型属性的值进行设置，如下所示：

```
...

...
```

这种包含两位小数的格式，正是该值在数据库中的存储方式。在第 26 章中，我使用了 `Column` 特性来选择用于存储 `Price` 值的 SQL 类型，如下所示：

```
...

[Column(TypeName = "decimal(8, 2)")]

public decimal Price { get; set; }

...
```

此类型指定了最大精度为八位数字，其中两位将出现在小数点后。这允许最大值为 999,999.99，足以表示大多数在线商店的价格。`asp-format` 属性接受一个格式字符串，该字符串将被传递给标准的 C# 字符串格式化系统，如清单 27-17 所示。

```
@model Product

@{  Layout = "_SimpleLayout"; }

HTML 表单

Id

Name

Price

提交

提交（表单外部）
```

### 清单 27-17
在 `Views/Form` 文件夹的 `Form.cshtml` 文件中格式化数据值

该属性值会原样使用，这意味着您必须包含花括号字符和 `0:` 引用，以及您所需的格式。刷新浏览器，您将看到 `input` 元素的值已被格式化，如下所示：

```
...

...
```

应谨慎使用此功能，因为您必须确保应用程序的其余部分已配置为支持您使用的格式，并且您创建的格式仅包含 `input` 元素类型的合法字符。

### 通过模型类应用格式化

如果您希望对模型属性始终使用相同的格式，那么您可以使用 `DisplayFormat` 特性来装饰 C# 类，该特性定义在 `System.ComponentModel.DataAnnotations` 命名空间中。`DisplayFormat` 特性需要两个参数来格式化数据值：`DataFormatString` 参数指定格式化字符串，将 `ApplyFormatInEditMode` 设置为 `true` 则指定在将值应用于用于编辑的元素（包括 `input` 元素）时应使用格式化。清单 27-18 将该特性应用于 `Product` 类的 `Price` 属性，并指定了一个与之前示例不同的格式化字符串。

```
using System.ComponentModel.DataAnnotations.Schema;

using System.Text.Json.Serialization;

using System.ComponentModel.DataAnnotations;

namespace WebApp.Models {

public class Product {

public long ProductId { get; set; }

public string Name { get; set; } = string.Empty;

[Column(TypeName = "decimal(8, 2)")]

[DisplayFormat(DataFormatString = "{0:c2}", ApplyFormatInEditMode = true)]

public decimal Price { get; set; }

public long CategoryId { get; set; }

public Category? Category { get; set; }

public long SupplierId { get; set; }

[JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingNull)]

public Supplier? Supplier { get; set; }

}

}
```

### 清单 27-18
在 `Models` 文件夹的 `Product.cs` 文件中应用格式化特性

`asp-format` 属性的优先级高于 `DisplayFormat` 特性，因此我已从视图中移除了该特性，如清单 27-19 所示。

```
@model Product

@{  Layout = "_SimpleLayout"; }

HTML 表单

Id

Name

Price

提交

提交（表单外部）
```

### 清单 27-19
在 `Views/Form` 文件夹的 `Form.cshtml` 文件中移除特性

重启 ASP.NET Core 并使用浏览器请求 `http://localhost:5000/controllers/form/index/5`，您将看到由该特性定义的格式化字符串已被应用，如图 27-6 所示。

![](img/338050_9_En_27_Fig6_HTML.jpg)

### 图 27-6
格式化数据值

我选择此格式是为了演示格式化特性的工作方式，但如前所述，必须注意确保应用程序能够使用第 28 章和第 29 章中描述的模型绑定和验证功能来处理格式化后的值。

## 在 `input` 元素中显示关联数据中的值

使用 Entity Framework Core 时，您通常需要显示从关联数据中获取的数据值，使用 `asp-for` 属性可以轻松实现这一点，因为模型表达式允许选择嵌套的导航属性。首先，清单 27-20 在提供给视图的视图模型对象中包含了关联数据。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;
using Microsoft.EntityFrameworkCore;

namespace WebApp.Controllers {
    public class FormController : Controller {
        private DataContext context;
        public FormController(DataContext dbContext) {
            context = dbContext;
        }
        public async Task Index(long id = 1) {
            return View("Form", await context.Products.Include(p => p.Category)
                .Include(p => p.Supplier).FirstAsync(p => p.ProductId == id));
        }
        [HttpPost]
        public IActionResult SubmitForm() {
            foreach (string key in Request.Form.Keys
                .Where(k => !k.StartsWith("_"))) {
                TempData[key] = string.Join(", ", Request.Form[key]);
            }
            return RedirectToAction(nameof(Results));
        }
        public IActionResult Results() {
            return View();
        }
    }
}
```

### 清单 27-20
在 `Controllers` 文件夹的 `FormController.cs` 文件中包含关联数据

请注意，我无需担心处理关联数据中的循环引用，因为视图模型对象不会被序列化。循环引用问题仅对 Web 服务控制器重要。在清单 27-21 中，我更新了 `Form` 视图，使其包含使用 `asp-for` 属性选择关联数据的 `input` 元素。

```html
@model Product
@{  Layout = "_SimpleLayout"; }
HTML 表单
Id
Name
Price
Category
@{ #pragma warning disable CS8602 }
@{ #pragma warning restore CS8602 }
Supplier
@{ #pragma warning disable CS8602 }
@{ #pragma warning restore CS8602 }
提交
提交（表单外部）
```

### 清单 27-21
在 `Views/Form` 文件夹的 `Form.cshtml` 文件中显示关联数据

`asp-for` 属性的值是相对于视图模型对象表达的，并且可以包含嵌套属性，这使我能够选择 Entity Framework Core 已分配给 `Category` 和 `Supplier` 导航属性的相关对象的 `Name` 属性。

正如我在第 25 章中解释的，空条件运算符不能在模型表达式中使用。这在选择可为空的关联数据属性（例如 `Product.Category` 和 `Product.Supplier` 属性）时带来了一个问题。在第 25 章中，我通过更改属性的类型使其不可为空来解决此限制，但这并不总是可行的，尤其是当使用可为空的属性来表示特定条件时。

在清单 27-21 中，我使用了 `#pragma warning` 表达式来禁用对警告 `CS8602` 的代码分析，该警告是在未安全访问可为空值时生成的。标签助手在处理 `asp-for` 属性时能够处理 `null` 值，这意味着该警告并不表示潜在问题。

> **提示**
> 您可以选择简单地忽略编译器产生的警告，但我更倾向于要么解决根本问题，要么显式禁用警告，以便明确表明该警告已被调查并有意忽略，而不是未被注意到。

同样的技术也用于 Razor Pages，不同之处在于属性是相对于页面模型对象表达的，如清单 27-22 所示。

```html
@page "/pages/form/{id:long?}"
@model FormHandlerModel
@using Microsoft.AspNetCore.Mvc.RazorPages
@using Microsoft.EntityFrameworkCore
HTML 表单
名称
价格
类别
@{ #pragma warning disable CS8602 }
@{ #pragma warning restore CS8602 }
供应商
@{ #pragma warning disable CS8602 }
@{ #pragma warning restore CS8602 }
提交
提交（表单外部）
@functions {
    [IgnoreAntiforgeryToken]
    public class FormHandlerModel : PageModel {
        private DataContext context;
        public FormHandlerModel(DataContext dbContext) {
            context = dbContext;
        }
        public Product Product { get; set; } = new();
        public async Task OnGetAsync(long id = 1) {
            Product = await context.Products.Include(p => p.Category)
                .Include(p => p.Supplier).FirstAsync(p => p.ProductId == id);
        }
        public IActionResult OnPost() {
            foreach (string key in Request.Form.Keys
                .Where(k => !k.StartsWith("_"))) {
                TempData[key] = string.Join(", ", Request.Form[key]);
            }
            return RedirectToPage("FormResults");
        }
    }
}
```

### 清单 27-22
`Pages` 文件夹中 `FormHandler.cshtml` 文件内显示的相关数据

# 显示相关数据

要查看效果，请重启 ASP.NET Core 以使控制器的更改生效，然后使用浏览器请求 `http://localhost:5000/controllers/form`，将得到如图 27-7 左侧所示的响应。使用浏览器请求 `http://localhost:5000/pages/form`，你将看到 Razor 页面使用的相同功能，如图 27-7 右侧所示。

![](img/338050_9_En_27_Fig7_HTML.png)

图 27-7

## 使用 label 元素

`LabelTagHelper` 类用于转换 `label` 元素，使其 `for` 属性的设置方式与转换 `input` 元素的方法保持一致。表 27-7 描述了此标签助手支持的属性。

表 27-7 用于 label 元素的内置标签助手属性

| 名称 | 描述 |
| --- | --- |
| `asp-for` | 此属性用于指定 `label` 元素所描述的视图模型属性。 |

标签助手会设置 `label` 元素的内容，使其包含所选视图模型属性的名称。标签助手还会设置 `for` 属性，该属性表示与特定 `input` 元素的关联。这有助于依赖屏幕阅读器的用户，并允许在点击关联的 `label` 时，对应的 `input` 元素获得焦点。

清单 27-23 将 `asp-for` 属性应用于 `Form` 视图，将每个 `label` 元素与代表相同视图模型属性的 `input` 元素关联起来。

```
@model Product

@{  Layout = "_SimpleLayout"; }

HTML 表单

@{ #pragma warning disable CS8602 }

类别

@{ #pragma warning restore CS8602 }

@{ #pragma warning disable CS8602 }

供应商

@{ #pragma warning restore CS8602 }

提交

提交（表单外部）
```

清单 27-23 Views/Form 文件夹中 Form.cshtml 文件内转换后的 label 元素

你可以通过自行定义内容来覆盖 `label` 元素的内容，清单 27-23 中我对相关数据属性就是这样做的。标签助手本会将这两个 `label` 元素的内容都设置为 `Name`，但这并不是有用的描述。定义元素内容意味着 `for` 属性会被应用，但会向用户显示更有用的名称。重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/controllers/form`，即可看到每个元素使用的名称，如图 27-8 所示。

![](img/338050_9_En_27_Fig8_HTML.png)

图 27-8 转换 label 元素

## 使用 Select 和 Option 元素

`select` 和 `option` 元素用于向用户提供一组固定的选择，而不是像 `input` 元素那样允许开放式数据输入。`SelectTagHelper` 负责转换 `select` 元素，并支持表 27-8 中描述的属性。

表 27-8 用于 select 元素的内置标签助手属性

| 名称 | 描述 |
| --- | --- |
| `asp-for` | 此属性用于指定 `select` 元素所代表的视图或页面模型属性。 |
| `asp-items` | 此属性用于为 `select` 元素中包含的 `option` 元素指定值来源。 |

`asp-for` 属性将 `for` 和 `id` 属性的值设置为反映其接收到的模型属性。在清单 27-24 中，我将类别的 `input` 元素替换为 `select` 元素，向用户提供一组固定的值范围。

```
@model Product

@{  Layout = "_SimpleLayout"; }

HTML 表单

@{ #pragma warning disable CS8602 }

类别

@{ #pragma warning restore CS8602 }

水上运动

足球

国际象棋

@{ #pragma warning disable CS8602 }

供应商

@{ #pragma warning restore CS8602 }

提交

提交（表单外部）
```

清单 27-24 Views/Form 文件夹中 Form.cshtml 文件内使用的 select 元素

我手动用 `option` 元素填充了 `select` 元素，为用户提供了一系列类别供选择。如果你使用浏览器请求 `http://localhost:5000/controllers/form/index/5` 并检查 HTML 响应，你会看到标签助手已将 `select` 元素转换如下：

```
...

类别

水上运动

足球

国际象棋

...
```

请注意，`selected` 属性已添加到与视图模型的 `CategoryId` 值相对应的 `option` 元素中，如下所示：

```
...

足球

...
```

选择 `option` 元素的任务由 `OptionTagHelper` 类执行，该类通过 `TagHelperContext.Items` 集合接收来自 `SelectTagHelper` 的指令，如第 25 章所述。结果是 `select` 元素显示了与 `Product` 对象的 `CategoryId` 值相关联的类别名称。

### 填充 select 元素

对于始终具有相同可能值的选择项，显式定义 `select` 元素的 `option` 元素是一种有用的方法。但当需要提供来自数据模型的选项，或者需要在多个视图中使用相同的选项集而不想手动维护重复内容时，这种方法就无济于事了。

`asp-items` 属性用于向标签助手提供一个 `SelectListItem` 对象列表序列，标签助手将据此生成 `option` 元素。清单 27-25 修改了 `Form` 控制器的 `Index` 操作，通过视图包向视图提供一个 `SelectListItem` 对象序列。

```
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Mvc.Rendering;

namespace WebApp.Controllers {
    public class FormController : Controller {
        private DataContext context;

        public FormController(DataContext dbContext) {
            context = dbContext;
        }

        public async Task Index(long id = 1) {
            ViewBag.Categories
                = new SelectList(context.Categories, "CategoryId", "Name");
            return View("Form", await context.Products.Include(p => p.Category)
                .Include(p => p.Supplier).FirstAsync(p => p.ProductId == id));
        }

        [HttpPost]
        public IActionResult SubmitForm() {
            foreach (string key in Request.Form.Keys
                .Where(k => !k.StartsWith("_"))) {
                TempData[key] = string.Join(", ", Request.Form[key]);
            }
            return RedirectToAction(nameof(Results));
        }

        public IActionResult Results() {
            return View();
        }
    }
}
```

清单 27-25 Controllers 文件夹中 FormController.cs 文件内提供的数据序列

# `SelectListItem` 对象

`SelectListItem` 对象可以直接创建，但 ASP.NET Core 提供了 `SelectList` 类来适配现有的数据序列。在本例中，我将从数据库获取的 `Category` 对象序列传递给 `SelectList` 构造函数，同时指定应作为 `option` 元素的值和标签的属性名称。在清单 27-26 中，我更新了 `Form` 视图以使用 `SelectList`。

```
@model Product

@{  Layout = "_SimpleLayout"; }

HTML Form

@{ #pragma warning disable CS8602 }

Category
```

# ASP.NET Core 表单处理与防伪功能

## 使用 SelectList

在 `Form.cshtml` 文件中使用 `SelectList`。

```csharp
@{ #pragma warning restore CS8602 }

@{ #pragma warning disable CS8602 }

Supplier

@{ #pragma warning restore CS8602 }

Submit

Submit (Outside Form)
```

**清单 27-26：在 Views/Form 文件夹的 Form.cshtml 文件中使用 SelectList**

重新启动 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/controllers/form/index/5`。呈现给用户的内容没有视觉变化，但用于填充 `select` 元素的 `option` 元素已从数据库生成，如下所示：

```html
...

Category

Watersports

Soccer

Chess

...
```

这种方法意味着呈现给用户的选项将自动反映添加到数据库中的新类别。

## 处理文本区域

`textarea` 元素用于从用户处获取大量文本，通常用于非结构化数据，例如备注或观察结果。`TextAreaTagHelper` 负责转换 `textarea` 元素，并支持表 27-9 中描述的单个属性。

**表 27-9：TextArea 元素的内置标签助手属性**

| 名称 | 描述 |
| --- | --- |
| `asp-for` | 此属性用于指定 `textarea` 元素所代表的视图模型属性。 |

`TextAreaTagHelper` 相对简单，为 `asp-for` 属性提供的值用于设置 `textarea` 元素上的 `id` 和 `name` 属性。由 `asp-for` 属性选择的属性值用作 `textarea` 元素的内容。清单 27-27 将 `Supplier.Name` 属性的 `input` 元素替换为应用了 `asp-for` 属性的文本区域。

```csharp
@model Product

@{  Layout = "_SimpleLayout"; }

HTML Form

@{ #pragma warning disable CS8602 }

Category

@{ #pragma warning restore CS8602 }

@{ #pragma warning disable CS8602 }

Supplier

@{ #pragma warning restore CS8602 }

Submit

Submit (Outside Form)
```

**清单 27-27：在 Views/Form 文件夹的 Form.cshtml 文件中使用文本区域**

重新启动 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/controllers/form`，然后检查浏览器接收到的 HTML，以查看 `textarea` 元素的转换结果。

```html
...

Supplier

Splash Dudes

...
```

`TextAreaTagHelper` 相对简单，但它与本章中描述的其他表单元素标签助手保持一致。

## 使用防伪功能

当我定义处理表单数据的控制器操作方法（action method）和页面处理程序方法时，我过滤掉了名称以下划线开头的表单数据，如下所示：

```csharp
...

[HttpPost]

public IActionResult SubmitForm() {

foreach (string key in Request.Form.Keys

.Where(k => !k.StartsWith("_"))) {

TempData[key] = string.Join(", ", Request.Form[key]);

}

return RedirectToAction(nameof(Results));

}

...
```

我应用此过滤器是为了隐藏一个功能，以便专注于表单中 HTML 元素提供的值。清单 27-28 从操作方法中移除了过滤器，以便将从 HTML 表单接收的所有数据都存储在临时数据中。

```csharp
using Microsoft.AspNetCore.Mvc;

using WebApp.Models;

using Microsoft.EntityFrameworkCore;

using Microsoft.AspNetCore.Mvc.Rendering;

namespace WebApp.Controllers {

public class FormController : Controller {

private DataContext context;

public FormController(DataContext dbContext) {

context = dbContext;

}

public async Task Index(long id = 1) {

ViewBag.Categories

= new SelectList(context.Categories, "CategoryId", "Name");

return View("Form", await context.Products.Include(p => p.Category)

.Include(p => p.Supplier).FirstAsync(p => p.ProductId == id));

}

[HttpPost]

public IActionResult SubmitForm() {

foreach (string key in Request.Form.Keys) {

TempData[key] = string.Join(", ", Request.Form[key]);

}

return RedirectToAction(nameof(Results));

}

public IActionResult Results() {

return View();

}

}

}
```

**清单 27-28：在 Controllers 文件夹的 FormController.cs 文件中移除过滤器**

重新启动 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/controllers/form`。单击 Submit 按钮将表单发送到应用程序，您将在结果中看到一个新项目，如图 27-9 所示。

![图 27-9](img/338050_9_En_27_Fig9_HTML.jpg)

**图 27-9：显示所有表单数据**

结果中显示的 `_RequestVerificationToken` 表单值是一项安全功能，由 `FormTagHelper` 应用，用于防范跨站请求伪造。跨站请求伪造（CSRF）利用用户请求通常被认证的方式，来利用 Web 应用程序。大多数 Web 应用程序（包括使用 ASP.NET Core 创建的应用程序）使用 cookie 来识别哪些请求与特定会话相关，而用户身份通常与会话关联。
CSRF（也称为 *XSRF*）依赖于用户在使用了您的 Web 应用程序后访问恶意网站，并且没有显式结束其会话。应用程序仍然认为用户的会话处于活动状态，并且浏览器存储的 cookie 尚未过期。恶意站点包含 JavaScript 代码，该代码向您的应用程序发送表单请求，以在未经用户同意的情况下执行操作——操作的具体性质取决于被攻击的应用程序。由于 JavaScript 代码由用户的浏览器执行，因此对应用程序的请求包含会话 cookie，应用程序在用户不知情或未经同意的情况下执行该操作。

> **提示**
> CSRF 的详细描述请参见 [`http://en.wikipedia.org/wiki/Cross-site_request_forgery`](http://en.wikipedia.org/wiki/Cross-site_request_forgery)。

如果 `form` 元素不包含 `action` 属性（因为它正在通过 `asp-controller`、`asp-action` 和 `asp-page` 属性从路由系统生成），那么 `FormTagHelper` 类会自动启用反 CSRF 功能，其中安全令牌作为 cookie 添加到响应中。一个包含相同安全令牌的隐藏 `input` 元素被添加到 HTML 表单中，图 27-9 中显示的就是这个令牌。

### 在控制器中启用防伪功能

默认情况下，即使 POST 请求不包含所需的安全令牌，控制器也会接受它们。要启用防伪功能，需要将属性应用于控制器类，如清单 27-29 所示。

```csharp
using Microsoft.AspNetCore.Mvc;

using WebApp.Models;

using Microsoft.EntityFrameworkCore;
```

## 清单 27-29：在 `Controllers` 文件夹的 `FormController.cs` 文件中启用防伪造功能

```csharp
using Microsoft.AspNetCore.Mvc.Rendering;

namespace WebApp.Controllers {

[AutoValidateAntiforgeryToken]

public class FormController : Controller {

private DataContext context;

public FormController(DataContext dbContext) {

context = dbContext;

}

public async Task Index(long id = 1) {

ViewBag.Categories

= new SelectList(context.Categories, "CategoryId", "Name");

return View("Form", await context.Products.Include(p => p.Category)

.Include(p => p.Supplier).FirstAsync(p => p.ProductId == id));

}

[HttpPost]

public IActionResult SubmitForm() {

foreach (string key in Request.Form.Keys) {

TempData[key] = string.Join(", ", Request.Form[key]);

}

return RedirectToAction(nameof(Results));

}

public IActionResult Results() {

return View();

}

}

}
```

并非所有请求都需要防伪造令牌，`AutoValidateAntiforgeryToken` 属性确保除 `GET`、`HEAD`、`OPTIONS` 和 `TRACE` 之外的所有 HTTP 方法都执行检查。

### 提示

还有两个属性可用于控制令牌验证。`IgnoreValidationToken` 属性会抑制对某个操作方法或控制器的验证。`ValidateAntiForgeryToken` 属性则相反，它会强制执行验证，即使对于通常不需要验证的请求（如 HTTP GET 请求）也是如此。建议使用 `AutoValidateAntiforgeryToken` 属性，如清单所示。

测试反 CSRF 功能有点棘手。通过请求包含表单的 URL（本例中为 `http://localhost:5000/controllers/forms`），然后使用浏览器的 F12 开发者工具定位并删除表单中的隐藏 `input` 元素（或更改元素的值）来进行测试。当填写并提交表单时，它会缺少所需数据的一部分，请求将失败。

### 在 Razor 页面中启用防伪造功能

防伪造功能在 Razor 页面中默认启用，这就是为什么在创建 `FormHandler` 页面时，在清单 27-29 中为页面处理程序方法应用了 `IgnoreAntiforgeryToken` 属性的原因。清单 27-30 移除了该属性以启用验证功能。

```html
@page "/pages/form/{id:long?}"
@model FormHandlerModel
@using Microsoft.AspNetCore.Mvc.RazorPages
@using Microsoft.EntityFrameworkCore

<h1>HTML Form</h1>

<div asp-validation-summary="All" class="text-danger"></div>

<form method="post">
    <div class="form-group">
        <label>Name</label>
        <input class="form-control" asp-for="Product.Name" />
    </div>
    <div class="form-group">
        <label>Price</label>
        <input class="form-control" asp-for="Product.Price" />
    </div>
    <div class="form-group">
        <label>Category</label>
        @{ #pragma warning disable CS8602 }
        <select class="form-control" asp-for="Product.CategoryId"
                asp-items="@(new SelectList(ViewBag.Categories, "CategoryId", "Name"))">
        </select>
        @{ #pragma warning restore CS8602 }
    </div>
    <div class="form-group">
        <label>Supplier</label>
        @{ #pragma warning disable CS8602 }
        <select class="form-control" asp-for="Product.SupplierId"
                asp-items="@(new SelectList(ViewBag.Suppliers, "SupplierId", "Name"))">
        </select>
        @{ #pragma warning restore CS8602 }
    </div>
    <button type="submit" class="btn btn-primary mt-2">Submit</button>
</form>

<a asp-page="FormResults" class="btn btn-secondary mt-2">Submit (Outside Form)</a>

@functions {
    //[IgnoreAntiforgeryToken]
    public class FormHandlerModel : PageModel {
        private DataContext context;

        public FormHandlerModel(DataContext dbContext) {
            context = dbContext;
        }

        public Product Product { get; set; } = new();

        public async Task OnGetAsync(long id = 1) {
            Product = await context.Products.Include(p => p.Category)
                .Include(p => p.Supplier).FirstAsync(p => p.ProductId == id);
        }

        public IActionResult OnPost() {
            foreach (string key in Request.Form.Keys
                .Where(k => !k.StartsWith("_"))) {
                TempData[key] = string.Join(", ", Request.Form[key]);
            }
            return RedirectToPage("FormResults");
        }
    }
}
```

清单 27-30：在 `Pages` 文件夹的 `FormHandler.cshtml` 文件中启用请求验证

测试验证功能的方式与控制器相同，需要在将表单提交到应用程序之前，使用浏览器的开发者工具修改 HTML 文档。

### 将防伪造令牌与 JavaScript 客户端一起使用

默认情况下，防伪造功能依赖于 ASP.NET Core 应用程序能够在 HTML 表单中包含一个元素，浏览器在提交表单时会将该元素发送回来。这对于 JavaScript 客户端不起作用，因为 ASP.NET Core 应用程序提供的是数据而不是 HTML，因此无法插入隐藏元素并在后续请求中接收它。

对于 Web 服务，防伪造令牌可以作为 JavaScript 可读的 cookie 发送，JavaScript 客户端代码会读取该 cookie，并将其作为标头包含在其 POST 请求中。某些 JavaScript 框架（如 Angular）会自动检测该 cookie 并在请求中包含标头。对于其他框架和自定义 JavaScript 代码，则需要额外的工作。

清单 27-31 显示了为与 JavaScript 客户端一起使用而配置防伪造功能所需对 ASP.NET Core 应用程序进行的更改。

```csharp
using Microsoft.EntityFrameworkCore;
using WebApp.Models;
using Microsoft.AspNetCore.Antiforgery;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext(opts => {
    opts.UseSqlServer(builder.Configuration[
        "ConnectionStrings:ProductConnection"]);
    opts.EnableSensitiveDataLogging(true);
});

builder.Services.AddControllersWithViews();
builder.Services.AddRazorPages();
builder.Services.AddSingleton<DataContext>();
builder.Services.Configure<AntiforgeryOptions>(opts => {
    opts.HeaderName = "X-XSRF-TOKEN";
});

var app = builder.Build();

app.UseStaticFiles();

IAntiforgery antiforgery = app.Services.GetRequiredService<IAntiforgery>();

app.Use(async (context, next) => {
    if (!context.Request.Path.StartsWithSegments("/api")) {
        string? token = antiforgery.GetAndStoreTokens(context).RequestToken;
        if (token != null) {
            context.Response.Cookies.Append("XSRF-TOKEN",
                token,
                new CookieOptions { HttpOnly = false });
        }
    }
    await next();
});

app.MapControllerRoute("forms", "{controller=Home}/{action=Index}/{id?}");
app.MapRazorPages();

app.Run();
```

# 28. 使用模型绑定

*模型绑定* 是利用 HTTP 请求中的值创建 .NET 对象的过程，旨在为操作方法（Action）和 Razor 页面所需的数据提供便捷访问。在本章中，我将描述模型绑定系统的工作方式；展示它如何绑定简单类型、复杂类型和集合；并演示如何控制该过程，以指定请求的哪一部分提供应用程序所需的数据值。表 28-1 将模型绑定置于上下文中。

**表 28-1** 模型绑定的上下文

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | 模型绑定是利用从 HTTP 请求中获取的数据值，创建操作方法（Action）和页面处理程序（Page Handler）所需对象的过程。 |
| 它为什么有用？ | 模型绑定允许控制器或页面处理程序使用 C# 类型声明方法参数或属性，并自动从请求中接收数据，而无需直接检查、解析和处理数据。 |
| 如何使用？ | 在最简单的形式中，方法声明参数，或类定义属性，其名称用于从 HTTP 请求中检索数据值。可以通过向方法参数或属性应用特性（Attribute）来配置用于获取数据的请求部分。 |
| 是否有任何陷阱或限制？ | 主要陷阱是从请求的错误部分获取数据。我将在“理解模型绑定”部分解释搜索请求数据的方式，并且可以使用我在“指定模型绑定源”部分描述的特性显式指定搜索位置。 |
| 是否有替代方案？ | 可以在不使用模型绑定的情况下，通过上下文对象获取数据。然而，这会导致代码更复杂，难以阅读和维护。 |

表 28-2 总结了本章内容。

**表 28-2** 本章总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 绑定简单类型 | 使用基元类型定义方法参数。 | 5–9 |
| 绑定复杂类型 | 使用类类型定义方法参数。 | 10 |
| 绑定到属性 | 使用 `BindProperty` 特性。 | 11, 12 |
| 绑定嵌套类型 | 确保表单值类型遵循点号表示法。 | 13–17 |
| 选择要绑定的属性 | 使用 `Bind` 和 `BindNever` 特性。 | 18–19 |
| 绑定集合 | 遵循序列绑定约定。 | 20–25 |
| 指定绑定源 | 使用其中一个源特性。 | 26–31 |
| 手动执行绑定 | 使用 `TryUpdateModel` 方法。 | 32 |

### 本章准备工作

本章使用第 27 章的 WebApp 项目。为准备本章，请将 `Views/Form` 文件夹中的 `Form.cshtml` 文件内容替换为清单 28-1 所示的内容。

> **提示** 你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```html
@model Product

@{  Layout = "_SimpleLayout"; }

HTML Form

Submit
```

**清单 28-1** `Views/Form` 文件夹中 `Form.cshtml` 文件的内容

接下来，注释掉已应用于 `Product` 模型类的 `DisplayFormat` 特性，如清单 28-2 所示。

```csharp
using System.ComponentModel.DataAnnotations.Schema;
using System.Text.Json.Serialization;
using System.ComponentModel.DataAnnotations;

namespace WebApp.Models {
    public class Product {
        public long ProductId { get; set; }
        public string Name { get; set; } = string.Empty;
        [Column(TypeName = "decimal(8, 2)")]
        //[DisplayFormat(DataFormatString = "{0:c2}", ApplyFormatInEditMode = true)]
        public decimal Price { get; set; }
        public long CategoryId { get; set; }
```

清单 27-31：在 `WebApp` 文件夹的 `Program.cs` 文件中配置防伪造令牌

通过 `AntiforgeryOptions` 类，使用选项模式来配置防伪造功能。`HeaderName` 属性用于指定接受防伪造令牌的标头名称，本例中为 `X-XSRF-TOKEN`。

需要一个自定义中间件组件来设置 cookie，本例中将其命名为 `XSRF-TOKEN`。cookie 的值通过 `IAntiForgery` 服务获取，并且必须将 `HttpOnly` 选项设置为 `false`，以便浏览器允许 JavaScript 代码读取该 cookie。

**提示**

本例中遵循了 Angular 支持的名称。其他框架遵循自己的约定，但通常可以配置为使用任何一组 cookie 和标头名称。

要创建一个使用该 cookie 和标头的简单 JavaScript 客户端，请在 `Pages` 文件夹中添加一个名为 `JavaScriptForm.cshtml` 的 Razor 页面，其内容如清单 27-32 所示。

```html
@page "/pages/jsform"

async function sendRequest() {
    const token = document.cookie
        .replace(/(?:(?:^|.*;\s*)XSRF-TOKEN\s*\=\s*([^;]*).*$)|^.*$/, "$1");
    let form = new FormData();
    form.append("name", "Paddle");
    form.append("price", 100);
    form.append("categoryId", 1);
    form.append("supplierId", 1);
    let response = await fetch("@Url.Page("FormHandler")", {
        method: "POST",
        headers: { "X-XSRF-TOKEN": token },
        body: form
    });
    document.getElementById("content").innerHTML = await response.text();
}

document.addEventListener("DOMContentLoaded",
    () => document.getElementById("submit").onclick = sendRequest);

Submit JavaScript Form
```

清单 27-32：`Pages` 文件夹中 `JavaScriptForm.cshtml` 文件的内容

## 此 Razor 页面中的 JavaScript 代码

此 Razor 页面中的 JavaScript 代码通过向 `FormHandler` Razor 页面发送 HTTP POST 请求来响应按钮点击。代码会读取 `XSRF-TOKEN` cookie 的值，并将其包含在 `X-XSRF-TOKEN` 请求头中。`FormHandler` 页面的响应是重定向到 `Results` 页面，浏览器会自动跟随该重定向。`Results` 页面的响应由 JavaScript 代码读取并插入到一个元素中，以便向用户显示。

要测试此 JavaScript 代码，请重启 ASP.NET Core，使用浏览器请求 `http://localhost:5000/pages/jsform`，然后点击按钮。JavaScript 代码将提交表单并显示响应，如图 27-10 所示。

![](img/338050_9_En_27_Fig10_HTML.png)

**图 27-10** 在 JavaScript 代码中使用安全令牌

## 本章小结

在本章中，我解释了 ASP.NET Core 为创建 HTML 表单提供的功能。我展示了如何使用标记帮助器来选择表单目标，并将 `input`、`textarea` 和 `select` 元素与视图模型或页面模型属性关联。在下一章中，我将介绍模型绑定功能，该功能从请求中提取数据，以便在操作方法（Action）和处理程序方法（Handler）中轻松使用。

public Category? Category { get; set; }

public long SupplierId { get; set; }

[JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingNull)]

public Supplier? Supplier { get; set; }

}

}

```

**清单 28-2** 在 `Models` 文件夹的 `Product.cs` 文件中移除一个特性

## 删除数据库

打开一个新的 PowerShell 命令提示符，导航到包含 `WebApp.csproj` 文件的文件夹，然后运行清单 28-3 所示的命令来删除数据库。

```
dotnet ef database drop --force
```

**清单 28-3** 删除数据库

## 运行示例应用程序

使用 PowerShell 命令提示符运行清单 28-4 所示的命令。

```
dotnet run
```

**清单 28-4** 运行示例应用程序

使用浏览器请求 `http://localhost:5000/controllers/form`，将显示一个 HTML 表单。点击“提交”按钮，表单数据将被显示，如图 28-1 所示。

![](img/338050_9_En_28_Fig1_HTML.png)

**图 28-1** 运行示例应用程序

## 理解模型绑定

模型绑定是 HTTP 请求与操作方法（`Action`）或页面处理程序方法（`Page Handler`）之间的优雅桥梁。大多数 ASP.NET Core 应用程序都在一定程度上依赖模型绑定，包括本章的示例应用程序。

你可以通过使用浏览器请求 `http://localhost:5000/controllers/form/index/5` 来观察模型绑定的工作方式。此 URL 包含我想要查看的 `Product` 对象的 `ProductId` 属性的值，如下所示：

```
http://localhost:5000/controllers/form/index/5
```

URL 的这一部分对应于控制器路由模式定义的 `id` 段变量，并与 `Form` 控制器的 `Index` 操作定义的参数名称匹配：

```
...

public async Task Index(long id = 1) {

...

```

在 MVC 框架可以调用操作方法之前，需要为 `id` 参数提供一个值，而寻找合适的值是*模型绑定*系统的职责。模型绑定系统依赖于*模型绑定器*，这些组件负责从请求或应用程序的某一部分提供数据值。默认的模型绑定器在以下四个位置查找数据值：

- 表单数据
- 请求体（仅适用于使用 `ApiController` 装饰的控制器）
- 路由段变量
- 查询字符串

### 模型绑定数据源顺序

每个数据源都会按顺序被检查，直到找到参数的值。示例应用程序中没有表单数据，因此不会在那里找到任何值，并且 `Form` 控制器没有使用 `ApiController` 特性进行装饰，所以请求体也不会被检查。下一步是检查路由数据，其中包含一个名为 `id` 的段变量。这使得模型绑定系统能够提供一个值，从而允许调用 `Index` 操作方法。在找到合适的数据值后，搜索就会停止，这意味着不会在查询字符串中搜索数据值。

> **提示**
>
> 在“指定模型绑定源”一节中，我将解释如何使用特性来指定模型绑定数据的来源。这允许你指定数据值从例如查询字符串中获取，即使路由数据中也有合适的数据。

了解数据值的搜索顺序很重要，因为一个请求可能包含多个值，例如这个 URL：

```
http://localhost:5000/controllers/Form/Index/5?id=1
```

路由系统将处理请求，并将 URL 模板中的 `id` 段匹配到值 `5`，而查询字符串包含一个值为 `1` 的 `id`。由于路由数据在查询字符串之前被搜索，`Index` 操作方法将接收值 `5`，而查询字符串的值将被忽略。

另一方面，如果你请求一个没有 `id` 段的 URL，那么查询字符串将被检查，这意味着像这样的 URL 也将允许模型绑定系统为 `id` 参数提供一个值，从而可以调用 `Index` 方法。

```
http://localhost:5000/controllers/Form/Index?id=4
```

你可以在图 28-2 中看到这两个 URL 的效果。

![图 28-2](img/338050_9_En_28_Fig2_HTML.png)

**图 28-2** 模型绑定数据源顺序的效果

## 绑定简单数据类型

请求数据值必须转换为 C# 值，以便用于调用操作方法或页面处理程序方法。*简单类型*是源自请求中一个数据项的值，可以从字符串解析。这包括数值、`bool` 值、日期，当然还有 `string` 值。

简单类型的数据绑定使得从请求中提取单个数据项变得容易，而无需通过上下文数据来查找其定义位置。清单 28-5 向 `Form` 控制器定义的 `SubmitForm` 操作方法添加了参数，以便模型绑定器用于提供 `name` 和 `price` 值。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Mvc.Rendering;

namespace WebApp.Controllers {
    [AutoValidateAntiforgeryToken]
    public class FormController : Controller {
        private DataContext context;
        public FormController(DataContext dbContext) {
            context = dbContext;
        }
        public async Task Index(long id = 1) {
            ViewBag.Categories
                = new SelectList(context.Categories, "CategoryId", "Name");
            return View("Form", await context.Products.Include(p => p.Category)
                .Include(p => p.Supplier).FirstAsync(p => p.ProductId == id));
        }
        [HttpPost]
        public IActionResult SubmitForm(string name, decimal price) {
            TempData["name param"] = name;
            TempData["price param"] = price.ToString();
            return RedirectToAction(nameof(Results));
        }
        public IActionResult Results() {
            return View();
        }
    }
}
```

**清单 28-5** 在 Controllers 文件夹的 `FormController.cs` 文件中添加方法参数

当 ASP.NET Core 接收到将由 `SubmitForm` 操作方法处理的请求时，模型绑定系统将用于获取 `name` 和 `price` 值。使用参数简化了操作方法，并负责将请求数据转换为 C# 数据类型，以便在调用操作方法之前将 `price` 值转换为 C# 的 `decimal` 类型。（在此示例中，我必须将 `decimal` 转换回字符串才能将其存储为临时数据。我将在第 31 章中演示处理表单数据的更有用的方法。）重新启动 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/controllers/form`。点击提交按钮，你将看到模型绑定功能从请求中提取的值，如图 28-3 所示。

![图 28-3](img/338050_9_En_28_Fig3_HTML.png)

**图 28-3** 简单类型的模型绑定

### 在 Razor Pages 中绑定简单数据类型

Razor Pages 可以使用模型绑定，但必须注意确保表单元素的 `name` 属性值与处理程序方法参数的名称匹配，如果使用了 `asp-for` 属性来选择嵌套属性，则可能不会匹配。为了确保名称匹配，可以显式定义 `name` 属性，如清单 28-6 所示，该清单还简化了 HTML 表单以匹配控制器示例。

```html
@page "/pages/form/{id:long?}"
```

# Razor Pages 中的模型绑定

## 使用模型绑定

```html
@model FormHandlerModel

@using Microsoft.AspNetCore.Mvc.RazorPages

@using Microsoft.EntityFrameworkCore

<form method="post">

    <div>

        <label>Name</label>

        <input name="name" />

    </div>

    <div>

        <label>Price</label>

        <input name="price" />

    </div>

    <button type="submit">Submit</button>

</form>

@functions {

    //[IgnoreAntiforgeryToken]

    public class FormHandlerModel : PageModel {

        private DataContext context;

        public FormHandlerModel(DataContext dbContext) {

            context = dbContext;

        }

        public Product Product { get; set; } = new();

        public async Task OnGetAsync(long id = 1) {

            Product = await context.Products.Include(p => p.Category)

                .Include(p => p.Supplier).FirstAsync(p => p.ProductId == id);

        }

        public IActionResult OnPost(string name, decimal price) {

            TempData["name param"] = name;

            TempData["price param"] = price.ToString();

            return RedirectToPage("FormResults");

        }

    }

}
```

清单 28-6 在 `Pages` 文件夹的 `FormHandler.cshtml` 文件中使用模型绑定

标签助手会将输入元素的 `name` 属性设置为 `Product.Name` 和 `Product.Price`，这会阻止模型绑定器匹配这些值。显式设置 `name` 属性会覆盖标签助手，并确保模型绑定过程正常工作。使用浏览器请求 `http://localhost:5000/pages/form`，点击提交按钮，你将看到模型绑定器找到的值，如图 28-4 所示。

![图 28-4](img/338050_9_En_28_Fig4_HTML.png)

图 28-4 Razor Page 中的模型绑定

## 理解默认绑定值

模型绑定是一种尽力而为的功能，这意味着模型绑定器会尝试为方法参数获取值，但如果找不到数据值，它仍然会调用该方法。你可以通过移除 `Form` 控制器的 `Index` 操作方法中 `id` 参数的默认值来了解其工作原理，如清单 28-7 所示。

```csharp
...

public async Task Index(long id) {

    ViewBag.Categories

        = new SelectList(context.Categories, "CategoryId", "Name");

    return View("Form", await context.Products.Include(p => p.Category)

        .Include(p => p.Supplier).FirstAsync(p => p.ProductId == id));

}

...
```

清单 28-7 在 `Controllers` 文件夹的 `FormController.cs` 文件中移除默认参数值

重启 ASP.NET Core 并请求 `http://localhost:5000/controllers/Form`。URL 不包含模型绑定器可用于 `id` 参数的值，也没有查询字符串或表单数据，但该方法仍被调用，产生了如图 28-5 所示的错误。

![](img/338050_9_En_28_Fig5_HTML.png)

图 28-5 因缺少数据值导致的错误

此异常并非由模型绑定系统报告，而是在执行 Entity Framework Core 查询时发生的。MVC 框架必须为 `id` 参数提供*某个*值才能调用 `Index` 操作方法，因此它使用默认值并寄希望于最佳情况。对于 `long` 参数，默认值为 `0`，这正是导致异常的原因。`Index` 操作方法使用 `id` 值作为键来查询数据库中的 `Product` 对象，如下所示：

```csharp
...

public async Task Index(long id) {

    ViewBag.Categories

        = new SelectList(context.Categories, "CategoryId", "Name");

    return View("Form", await context.Products.Include(p => p.Category)

        .Include(p => p.Supplier).FirstAsync(p => p.ProductId == id));

}

...
```

当模型绑定没有可用值时，操作方法会尝试使用 `id` 为 `0` 来查询数据库。由于不存在这样的对象，当 Entity Framework Core 尝试处理结果时，就会引发图中所示的错误。

应用程序必须能够处理默认参数值，这可以通过多种方式实现。你可以向控制器使用的路由 URL 模式（如第 21 章所示）或页面使用的路由 URL 模式（如第 23 章所示）添加回退值。你可以在操作方法或页面处理程序方法中定义参数时分配默认值，这是本书本部分迄今为止采用的方法。或者，你可以编写能够容纳默认值而不引发错误的方法，如清单 28-8 所示。

```csharp
...

public async Task Index(long id) {

    ViewBag.Categories

        = new SelectList(context.Categories, "CategoryId", "Name");

    return View("Form", await context.Products.Include(p => p.Category)

        .Include(p => p.Supplier).FirstOrDefaultAsync(p => p.ProductId == id));

}

...
```

清单 28-8 在 `Controllers` 文件夹的 `FormController.cs` 文件中避免查询错误

Entity Framework Core 的 `FirstOrDefaultAsync` 方法在数据库中没有匹配对象时会返回 `null`，并且不会尝试加载相关数据。标签助手能够处理 `null` 值并显示空字段，你可以通过重启 ASP.NET Core 并请求 `http://localhost:5000/controllers/Form` 来查看效果，结果如图 28-6 所示。

![](img/338050_9_En_28_Fig6_HTML.jpg)

图 28-6 避免错误

某些应用程序需要区分缺失值和用户提供的任何值。在这些情况下，可以使用可为空的参数类型，如清单 28-9 所示。

```csharp
...

public async Task Index(long? id) {

    ViewBag.Categories = new SelectList(context.Categories, "CategoryId", "Name");

    return View("Form", await context.Products.Include(p => p.Category)

        .Include(p => p.Supplier)

        .FirstOrDefaultAsync(p => id == null || p.ProductId == id));

}

...
```

## 绑定复杂类型

模型绑定系统在处理复杂类型时表现出色，复杂类型是指无法从单个字符串值解析的任何类型。模型绑定过程会检查复杂类型，并对其定义的每个 `public` 属性执行绑定过程。这意味着，我不必处理诸如 `name` 和 `price` 之类的单个值，而是可以使用绑定器创建完整的 `Product` 对象，如清单 28-10 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Mvc.Rendering;

namespace WebApp.Controllers {
    [AutoValidateAntiforgeryToken]
    public class FormController : Controller {
        private DataContext context;
        public FormController(DataContext dbContext) {
            context = dbContext;
        }
        public async Task Index(long? id) {
            ViewBag.Categories
                = new SelectList(context.Categories, "CategoryId", "Name");
            return View("Form", await context.Products.Include(p => p.Category)
                .Include(p => p.Supplier)
                .FirstOrDefaultAsync(p => id == null || p.ProductId == id));
        }
        [HttpPost]
        public IActionResult SubmitForm(Product product) {
            TempData["product"] = System.Text.Json.JsonSerializer.Serialize(product);
            return RedirectToAction(nameof(Results));
        }
        public IActionResult Results() {
            return View();
        }
    }
}
```

**清单 28-10**
在 Controllers 文件夹的 `FormController.cs` 文件中绑定复杂类型

该清单更改了 `SubmitForm` 操作方法，使其定义了一个 `Product` 参数。在调用操作方法之前，会创建一个新的 `Product` 对象，并对它的每个 `public` 属性应用模型绑定过程。然后，使用 `Product` 对象作为参数调用 `SubmitForm` 方法。

要查看模型绑定过程，请重启 ASP.NET Core，导航到 `http://localhost:5000/controllers/Form`，然后点击 Submit 按钮。模型绑定过程将从请求中提取数据值，并产生如图 28-8 所示的结果。由模型绑定过程创建的 `Product` 对象被序列化为 JSON 数据，以便作为临时数据存储，从而可以轻松查看请求数据。

![img/338050_9_En_28_Fig8_HTML.jpg](img/338050_9_En_28_Fig8_HTML.jpg)

**图 28-8**
数据绑定复杂类型

复杂类型的数据绑定过程仍然是一个尽力而为的功能，这意味着会为 `Product` 类定义的每个公共属性寻找值，但缺失值不会阻止操作方法的调用。相反，无法找到值的属性将保留为该属性类型的默认值。示例为 `Name` 和 `Price` 属性提供了值，但 `ProductId`、`CategoryId` 和 `SupplierId` 属性为零，而 `Category` 和 `Supplier` 属性为 `null`。

## 绑定到属性

使用参数进行模型绑定并不符合 Razor Pages 的开发风格，因为这些参数通常与页面模型类定义的属性重复，如清单 28-11 所示。

```csharp
...
@functions {
    public class FormHandlerModel : PageModel {
        private DataContext context;
        public FormHandlerModel(DataContext dbContext) {
            context = dbContext;
        }
        public Product Product { get; set; } = new();
        public async Task OnGetAsync(long id = 1) {
            Product = await context.Products.Include(p => p.Category)
                .Include(p => p.Supplier).FirstAsync(p => p.ProductId == id);
        }
        public IActionResult OnPost(Product product) {
            TempData["product"] = System.Text.Json.JsonSerializer.Serialize(product);
            return RedirectToPage("FormResults");
        }
    }
}
...
```

**清单 28-11**
在 Pages 文件夹的 FormHandler.cshtml 文件中绑定复杂类型

这段代码可以工作，但 `OnPost` 处理程序方法拥有自己的 `Product` 对象版本，镜像了 `OnGetAsync` 处理程序所使用的属性。一种更优雅的方法是使用现有属性进行模型绑定，如清单 28-12 所示。

```csharp
@page "/pages/form/{id:long?}"
@model FormHandlerModel
@using Microsoft.AspNetCore.Mvc.RazorPages
@using Microsoft.EntityFrameworkCore

HTML 表单
名称
价格
提交

@functions {
    public class FormHandlerModel : PageModel {
        private DataContext context;
        public FormHandlerModel(DataContext dbContext) {
            context = dbContext;
        }
        [BindProperty]
        public Product Product { get; set; } = new();
        public async Task OnGetAsync(long id = 1) {
            Product = await context.Products.Include(p => p.Category)
                .Include(p => p.Supplier).FirstAsync(p => p.ProductId == id);
        }
        public IActionResult OnPost() {
            TempData["product"] = System.Text.Json.JsonSerializer.Serialize(Product);
            return RedirectToPage("FormResults");
        }
    }
}
```

**清单 28-12**
在 Pages 文件夹的 FormHandler.cshtml 文件中使用属性进行模型绑定

# ASP.NET Core 模型绑定

用 `BindProperty` 特性修饰属性，表示其属性应受模型绑定过程的影响，这意味着 `OnPost` 处理程序方法无需声明参数即可获取所需数据。使用 `BindProperty` 特性时，模型绑定器在定位数据值时使用属性名称，因此无需在 `input` 元素上添加显式的 `name` 属性。默认情况下，`BindProperty` 不会为 GET 请求绑定数据，但可以通过将 `BindProperty` 特性的 `SupportsGet` 参数设置为 `true` 来更改此行为。

> **注意**
> `BindProperties` 特性可应用于需要对其定义的所有 `public` 属性进行模型绑定过程的类，这比将 `BindProperty` 应用于多个单独属性更方便。使用 `BindNever` 特性修饰属性，可将其排除在模型绑定之外。

## 绑定嵌套复杂类型

如果受模型绑定影响的属性是使用复杂类型定义的，则会以该属性名称作为前缀重复模型绑定过程。例如，`Product` 类定义了 `Category` 属性，其类型是复杂的 `Category` 类型。清单 28-13 向 HTML 表单添加了元素，以便为模型绑定器提供 `Category` 类定义的属性值。

```csharp
@model Product

@{  Layout = "_SimpleLayout"; }

HTML 表单

类别名称

@{ #pragma warning disable CS8602 }

@{ #pragma warning restore CS8602 }

提交

清单 28-13

在 Views/Form 文件夹的 Form.cshtml 文件中添加嵌套表单元素
```

`name` 属性组合了属性名称，并用句点分隔。在本例中，该元素对应分配给视图模型的 `Category` 属性的对象的 `Name` 属性，因此 `name` 属性设置为 `Category.Name`。当应用 `asp-for` 属性时，输入元素标签助手会自动为 `name` 属性使用此格式，如清单 28-14 所示。

```csharp
@model Product

@{  Layout = "_SimpleLayout"; }

HTML 表单

类别名称

@{ #pragma warning disable CS8602 }

@{ #pragma warning restore CS8602 }

提交

清单 28-14

在 Views/Form 文件夹的 Form.cshtml 文件中使用标签助手
```

标签助手是为嵌套属性创建元素的更可靠方法，并且可以避免因拼写错误导致元素被模型绑定过程忽略的风险。要查看新元素的效果，请请求 `http://localhost:5000/controllers/Form` 并单击“提交”按钮，将产生如图 28-9 所示的响应。

![图 28-9](img/338050_9_En_28_Fig9_HTML.jpg)

**图 28-9** 模型绑定嵌套属性

在模型绑定过程中，会创建一个新的 `Category` 对象并分配给 `Product` 对象的 `Category` 属性。模型绑定器定位 `Category` 对象的 `Name` 属性的值（如图所示），但 `CategoryId` 属性没有值，因此保留为默认值。

## 为嵌套复杂类型指定自定义前缀

有时，您生成的 HTML 与一种类型的对象相关，但您希望将其绑定到另一种对象。这意味着包含视图的前缀将与模型绑定器期望的结构不匹配，并且您的数据将无法正确处理。清单 28-15 通过更改控制器 `SubmitForm` 操作方法定义的参数类型来演示此问题。

```csharp
...

[HttpPost]

public IActionResult SubmitForm(Category category) {

TempData["category"] = System.Text.Json.JsonSerializer.Serialize(category);

return RedirectToAction(nameof(Results));

}

...

清单 28-15

在 Controllers 文件夹的 FormController.cs 文件中更改参数
```

新参数是 `Category`，但模型绑定过程无法正确提取数据值，即使 `Form` 视图发送的表单数据包含 `Category` 对象的 `Name` 属性的值。相反，模型绑定器会找到 `Product` 对象的 `Name` 值并使用它，您可以通过重启 ASP.NET Core、请求 `http://localhost:5000/controllers/Form` 并提交表单数据来看到这一点，这将产生如图 28-10 所示的第一个响应。

![图 28-10](img/338050_9_En_28_Fig10_HTML.png)

**图 28-10** 指定模型绑定前缀

此问题可通过将 `Bind` 特性应用于参数并使用 `Prefix` 参数为模型绑定器指定前缀来解决，如清单 28-16 所示。

```csharp
...

[HttpPost]

public IActionResult SubmitForm([Bind(Prefix ="Category")] Category category) {

TempData["category"] = System.Text.Json.JsonSerializer.Serialize(category);

return RedirectToAction(nameof(Results));

}

...

清单 28-16

在 Controllers 文件夹的 FormController.cs 文件中设置前缀
```

语法有些笨拙，但该特性确保模型绑定器能够定位操作方法所需的数据。在本例中，将前缀设置为 `Category` 可确保使用正确的数据值来绑定 `Category` 参数。重启 ASP.NET Core，请求 `http://localhost:5000/controllers/form` 并提交表单，将产生如图 28-10 所示的第二个响应。

使用 `BindProperty` 特性时，使用 `Name` 参数指定前缀，如清单 28-17 所示。

```csharp
@page "/pages/form/{id:long?}"

@model FormHandlerModel

@using Microsoft.AspNetCore.Mvc.RazorPages

@using Microsoft.EntityFrameworkCore

HTML 表单

名称

价格

类别名称

@{ #pragma warning disable CS8602 }

@{ #pragma warning restore CS8602 }

提交
```

```csharp
@functions {

public class FormHandlerModel : PageModel {

private DataContext context;

public FormHandlerModel(DataContext dbContext) {

context = dbContext;

}

[BindProperty]

public Product Product { get; set; } = new();

[BindProperty(Name = "Product.Category")]

public Category Category { get; set; } = new();

public async Task OnGetAsync(long id = 1) {

Product = await context.Products.Include(p => p.Category)

.Include(p => p.Supplier).FirstAsync(p => p.ProductId == id);

}

public IActionResult OnPost() {

TempData["product"] = System.Text.Json.JsonSerializer.Serialize(Product);

TempData["category"] = System.Text.Json.JsonSerializer.Serialize(Category);

return RedirectToPage("FormResults");

}

}

}
```

# 清单 28-17 在 `Pages` 文件夹的 `FormHandler.cshtml` 文件中指定模型绑定前缀

此清单添加了一个 `input` 元素，该元素使用 `asp-for` 属性来选择 `Product.Category` 属性。页面处理程序类定义了一个 `Category` 属性，该属性使用 `BindProperty` 属性进行修饰，并通过 `Name` 参数进行配置。要查看模型绑定过程的结果，请重启 ASP.NET Core，使用浏览器请求 `http://localhost:5000/pages/form`，然后单击 Submit 按钮。模型绑定会为这两个修饰过的属性找到值，从而产生如图 28-11 所示的响应。

![图 28-11](img/338050_9_En_28_Fig11_HTML.jpg)

**图 28-11** 在 Razor Page 中指定模型绑定前缀

## 选择性绑定属性

某些模型类定义了敏感属性，用户不应能够为其指定值。例如，用户可能能够更改 `Product` 对象的类别，但不应能够更改价格。

你可能会倾向于简单地创建省略敏感属性 HTML 元素的视图，但这并不能阻止恶意用户构造包含这些值的 HTTP 请求，这被称为过度绑定攻击。为了防止模型绑定器使用敏感属性的值，可以指定应绑定的属性列表，如清单 28-18 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Mvc.Rendering;

namespace WebApp.Controllers {
    [AutoValidateAntiforgeryToken]
    public class FormController : Controller {
        private DataContext context;
        public FormController(DataContext dbContext) {
            context = dbContext;
        }
        public async Task Index(long? id) {
            ViewBag.Categories
                = new SelectList(context.Categories, "CategoryId", "Name");
            return View("Form", await context.Products.Include(p => p.Category)
                .Include(p => p.Supplier)
                .FirstOrDefaultAsync(p => id == null || p.ProductId == id));
        }
        [HttpPost]
        public IActionResult SubmitForm([Bind("Name", "Category")] Product product) {
            TempData["name"] = product.Name;
            TempData["price"] = product.Price.ToString();
            TempData["category name"] = product.Category?.Name;
            return RedirectToAction(nameof(Results));
        }
        public IActionResult Results() {
            return View();
        }
    }
}
```

# 清单 28-18 在 `Controllers` 文件夹的 `FormController.cs` 文件中选择性绑定属性

我重新使用了 `Product` 类型作为操作方法参数，该参数使用 `Bind` 属性进行修饰，以指定应包含在模型绑定过程中的属性名称。此示例告诉模型绑定功能查找 `Name` 和 `Category` 属性的值，从而排除了过程中的任何其他属性。重启 ASP.NET Core，导航到 `http://localhost:5000/controllers/Form`，然后提交表单。即使浏览器将 `Price` 属性的值作为 HTTP POST 请求的一部分发送，它也会被模型绑定器忽略，如图 28-12 所示。

![图 28-12](img/338050_9_En_28_Fig12_HTML.png)

**图 28-12** 选择性绑定属性

## 在模型类中选择性绑定

如果你正在使用 Razor Pages，或者希望在整个应用程序中使用相同的属性集进行模型绑定，你可以直接将 `BindNever` 属性应用于模型类，如清单 28-19 所示。

```csharp
using System.ComponentModel.DataAnnotations.Schema;
using System.Text.Json.Serialization;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc.ModelBinding;

namespace WebApp.Models {
    public class Product {
        public long ProductId { get; set; }
        public string Name { get; set; } = string.Empty;
        [Column(TypeName = "decimal(8, 2)")]
        [BindNever]
        public decimal Price { get; set; }
        public long CategoryId { get; set; }
        public Category? Category { get; set; }
        public long SupplierId { get; set; }
        [JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingNull)]
        public Supplier? Supplier { get; set; }
    }
}
```

# 清单 28-19 在 `Models` 文件夹的 `Product.cs` 文件中修饰属性

`BindNever` 属性将属性从模型绑定器中排除，其效果与将其从前一节使用的列表中省略相同。要查看效果，请重启 ASP.NET Core 以使对 `Product` 类的更改生效，请求 `http://localhost:5000/pages/form`，然后提交表单。与前面的示例一样，模型绑定器会忽略 `Price` 属性的值，如图 28-13 所示。

![图 28-13](img/338050_9_En_28_Fig13_HTML.jpg)

**图 28-13** 从模型绑定中排除属性

## 绑定到数组和集合

模型绑定过程具有一些很好的功能，可以将请求数据绑定到数组和集合，我将在以下部分中进行演示。

### 绑定到数组

默认模型绑定器的一个优雅特性是它对数组的支持。要了解此功能的工作原理，请向 `Pages` 文件夹添加一个名为 `Bindings.cshtml` 的 Razor Page，其内容如清单 28-20 所示。

```html
@page "/pages/bindings"
@model BindingsModel
@using Microsoft.AspNetCore.Mvc
@using Microsoft.AspNetCore.Mvc.RazorPages

值 #1
值 #2
值 #3

提交
重置

@foreach (string s in Model.Data.Where(s => s != null)) {
    @s
}

@functions {
    public class BindingsModel : PageModel {
        [BindProperty(Name = "Data")]
        public string[] Data { get; set; } = Array.Empty();
    }
}
```

# 清单 28-20 `Pages` 文件夹中 `Bindings.cshtml` 文件的内容

数组的模型绑定要求将所有将提供数组值的元素的 `name` 属性设置为相同的值。此页面显示三个 `input` 元素，它们的 `name` 属性值都是 `Data`。为了让模型绑定器找到数组值，我使用 `BindProperty` 属性修饰了页面模型的 `Data` 属性，并使用了 `Name` 参数。

> **提示** 请注意，清单 28-20 中的页面模型类没有定义任何处理程序方法。这很不寻常，但它是可行的，因为请求不需要显式处理，因为请求仅为 `Data` 数组提供值并显示它。

当提交 HTML 表单时，会创建一个新数组，并用所有三个 `input` 元素的值填充，这些值会显示给用户。要查看绑定过程，请重启 ASP.NET Core，请求 `http://localhost:5000/pages/bindings`，编辑表单字段，然后单击 Submit 按钮。`Data` 数组的内容使用 `@foreach` 表达式显示在列表中，如图 28-14 所示。

![图 28-14](img/338050_9_En_28_Fig14_HTML.jpg)

**图 28-14** 数组值的模型绑定

请注意，我在显示数组内容时过滤掉了 `null` 值。

```html
...
@foreach (string s in Model.Data.Where(s => s != null)) {
    @s
}
...
```

空表单字段会在数组中产生 `null` 值，我不希望这些值显示在结果中。在第 29 章中，我将向你展示如何确保为模型绑定属性提供值。

## 为数组值指定索引位置

默认情况下，数组按照从浏览器接收表单值的顺序填充，这通常就是 HTML 元素定义的顺序。如果需要覆盖默认顺序，可以使用 `name` 属性指定值在数组中的位置，如清单 28-21 所示。

```html
@page "/pages/bindings"
@model BindingsModel
@using Microsoft.AspNetCore.Mvc
@using Microsoft.AspNetCore.Mvc.RazorPages

Value #1
Value #2
Value #3
Submit
Reset

@foreach (string s in Model.Data.Where(s => s != null)) {
    @s
}

@functions {
    public class BindingsModel : PageModel {
        [BindProperty(Name = "Data")]
        public string[] Data { get; set; } = Array.Empty();
    }
}
```

**清单 28-21** 在 `Pages` 文件夹的 `Bindings.cshtml` 文件中指定数组位置

数组索引表示法用于指定数据绑定数组中值的位置。重启 ASP.NET Core，使用浏览器请求 `http://localhost:5000/pages/bindings`，并提交表单；你将看到项目按照 `name` 属性指定的顺序显示，如图 28-15 所示。索引表示法必须应用于所有提供数组值的 HTML 元素，并且编号序列中不能有间隔。

![图 28-15](img/338050_9_En_28_Fig15_HTML.jpg)

**图 28-15** 指定数组位置

## 绑定到简单集合

模型绑定过程不仅可以创建数组，还可以创建集合。对于序列集合（如列表和集合），只需更改模型绑定器使用的属性或参数的类型，如清单 28-22 所示。

```html
@page "/pages/bindings"
@model BindingsModel
@using Microsoft.AspNetCore.Mvc
@using Microsoft.AspNetCore.Mvc.RazorPages

Value #1
Value #2
Value #3
Submit
Reset

@foreach (string s in Model.Data.Where(s => s != null)) {
    @s
}

@functions {
    public class BindingsModel : PageModel {
        [BindProperty(Name = "Data")]
        public SortedSet<string> Data { get; set; } = new SortedSet<string>();
    }
}
```

**清单 28-22** 在 `Pages` 文件夹的 `Bindings.cshtml` 文件中绑定到列表

我将 `Data` 属性的类型更改为 `SortedSet<string>`。模型绑定过程将使用 `input` 元素中的值填充该集合，这些值将按字母顺序排序。我保留了 `input` 元素 `name` 属性上的索引表示法，但它们没有效果，因为集合类会按字母顺序对其值进行排序。要查看效果，请重启 ASP.NET Core，使用浏览器请求 `http://localhost:5000/pages/bindings`，编辑文本字段，然后单击 Submit 按钮。模型绑定过程将使用表单值填充排序集合，这些值将按顺序显示，如图 28-16 所示。

![图 28-16](img/338050_9_En_28_Fig16_HTML.png)

**图 28-16** 模型绑定到集合

## 绑定到字典

对于 `name` 属性使用索引表示法的元素，模型绑定器在绑定到 `Dictionary` 时会使用索引作为键，从而将一系列元素转换为键值对，如清单 28-23 所示。

```html
@page "/pages/bindings"
@model BindingsModel
@using Microsoft.AspNetCore.Mvc
@using Microsoft.AspNetCore.Mvc.RazorPages

Value #1
Value #2
Value #3
Submit
Reset

@foreach (string key in Model.Data.Keys) {
    @key@Model.Data[key]
}

@functions {
    public class BindingsModel : PageModel {
        [BindProperty(Name = "Data")]
        public Dictionary<string, string> Data { get; set; }
            = new Dictionary<string, string>();
    }
}
```

**清单 28-23** 在 `Pages` 文件夹的 `Bindings.cshtml` 文件中绑定到字典

所有为集合提供值的元素必须共享一个公共前缀，本例中为 `Data`，后跟方括号中的键值。本例的键是字符串 `first`、`second` 和 `third`，它们将用作用户在文本字段中提供内容的键。要查看绑定过程，请重启 ASP.NET Core，请求 `http://localhost:5000/pages/bindings`，编辑文本字段，然后提交表单。表单数据中的键和值将显示在表格中，如图 28-17 所示。

![图 28-17](img/338050_9_En_28_Fig17_HTML.png)

**图 28-17** 模型绑定到字典

## 绑定到复杂类型的集合

本节中的示例都是简单类型的集合，但相同的过程也可用于复杂类型。为了演示，清单 28-24 修改了 Razor 页面，以收集用于绑定到 `Product` 对象数组的详细信息。

```html
@page "/pages/bindings"
@model BindingsModel
@using Microsoft.AspNetCore.Mvc
@using Microsoft.AspNetCore.Mvc.RazorPages

@for (int i = 0; i < 3; i++) {
    Name #@i
    Price #@i
}
Submit
Reset

NamePrice
@foreach (Product p in Model.Data) {
    @p.Name@p.Price
}

@functions {
    public class BindingsModel : PageModel {
        [BindProperty(Name = "Data")]
        public Product[] Data { get; set; } = Array.Empty();
    }
}
```

**清单 28-24** 在 `Pages` 文件夹的 `Bindings.cshtml` 文件中绑定到复杂类型

`input` 元素的 `name` 属性使用数组表示法，后跟句点，再跟它们所代表的复杂类型属性的名称。要为 `Name` 和 `Price` 属性定义元素，需要如下元素：

```html
<input name="Data[0].Name" />
<input name="Data[0].Price" />
...
```

# 模型绑定

在绑定过程中，模型绑定器将尝试定位目标类型定义的所有 `public` 属性的值，并对表单数据中的每组值重复此过程。

此示例依赖于 `Product` 类定义的 `Price` 属性的模型绑定，该属性之前通过 `BindNever` 属性被排除在绑定过程之外。从该属性中移除该属性，如清单 28-25 所示。

```csharp
using System.ComponentModel.DataAnnotations.Schema;
using System.Text.Json.Serialization;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc.ModelBinding;

namespace WebApp.Models {
    public class Product {
        public long ProductId { get; set; }
        public string Name { get; set; } = string.Empty;
        [Column(TypeName = "decimal(8, 2)")]
        //[BindNever]
        public decimal Price { get; set; }
        public long CategoryId { get; set; }
        public Category? Category { get; set; }
        public long SupplierId { get; set; }
        [JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingNull)]
        public Supplier? Supplier { get; set; }
    }
}
```

清单 28-25 在 `Models` 文件夹的 `Product.cs` 文件中移除属性

重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/pages/bindings`。在文本字段中输入名称和价格并提交表单，你将看到根据数据创建的 `Product` 对象的详细信息显示在表格中，如图 28-18 所示。

![图 28-18 绑定到复杂类型的集合](img/338050_9_En_28_Fig18_HTML.jpg)

## 指定模型绑定源

正如我在本章开头所解释的，默认的模型绑定过程会在四个位置查找数据：表单数据值、请求正文（仅限 Web 服务控制器）、路由数据和请求查询字符串。

默认搜索顺序并不总是有用，要么是因为你总是希望数据来自请求的特定部分，要么是因为你想使用默认情况下不会被搜索的数据源。模型绑定功能包含一组用于覆盖默认搜索行为的属性，如表 28-3 所述。

**表 28-3** 模型绑定源属性

| 名称 | 描述 |
| --- | --- |
| `FromForm` | 此属性用于选择表单数据作为绑定数据的源。默认情况下，参数名称用于定位表单值，但可以通过 `Name` 属性进行更改，该属性允许指定不同的名称。 |
| `FromRoute` | 此属性用于选择路由系统作为绑定数据的源。默认情况下，参数名称用于定位路由数据值，但可以通过 `Name` 属性进行更改，该属性允许指定不同的名称。 |
| `FromQuery` | 此属性用于选择查询字符串作为绑定数据的源。默认情况下，参数名称用于定位查询字符串值，但可以通过 `Name` 属性进行更改，该属性允许指定不同的查询字符串键。 |
| `FromHeader` | 此属性用于选择请求头作为绑定数据的源。默认情况下，参数名称用作标头名称，但可以通过 `Name` 属性进行更改，该属性允许指定不同的标头名称。 |
| `FromBody` | 此属性用于指定应将请求正文用作绑定数据的源，当你希望从非表单编码的请求（例如提供 Web 服务的 API 控制器）接收数据时，需要使用此属性。 |

`FromForm`、`FromRoute` 和 `FromQuery` 属性允许你指定模型绑定数据将从标准位置之一获取，但无需遵循常规的搜索顺序。在本章前面，我使用了以下 URL：

```
http://localhost:5000/controllers/Form/Index/5?id=1
```

此 URL 包含两个可能的值，可用于 `Form` 控制器上 `Index` 操作方法的 `id` 参数。路由系统会将 URL 的最后一段分配给一个名为 `id` 的变量（该变量在控制器的默认 URL 模式中定义），并且查询字符串也包含一个 `id` 值。默认搜索模式意味着模型绑定数据将从路由数据中获取，而查询字符串将被忽略。

在清单 28-26 中，我将 `FromQuery` 属性应用于 `Index` 操作方法定义的 `id` 参数，这会覆盖默认的搜索顺序。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Mvc.Rendering;

namespace WebApp.Controllers {
    [AutoValidateAntiforgeryToken]
    public class FormController : Controller {
        private DataContext context;
        public FormController(DataContext dbContext) {
            context = dbContext;
        }
        public async Task Index([FromQuery] long? id) {
            ViewBag.Categories
                = new SelectList(context.Categories, "CategoryId", "Name");
            return View("Form", await context.Products.Include(p => p.Category)
                .Include(p => p.Supplier)
                .FirstOrDefaultAsync(p => id == null || p.ProductId == id));
        }
        [HttpPost]
        public IActionResult SubmitForm([Bind("Name", "Category")] Product product) {
            TempData["name"] = product.Name;
            TempData["price"] = product.Price.ToString();
            TempData["category name"] = product.Category?.Name;
            return RedirectToAction(nameof(Results));
        }
        public IActionResult Results() {
            return View();
        }
    }
}
```

清单 28-26 在 `Controllers` 文件夹的 `FormController.cs` 文件中选择查询字符串

该属性指定了模型绑定过程的源，你可以通过重启 ASP.NET Core 并使用浏览器请求 `http://localhost:5000/controllers/Form/Index/5?id=1` 来查看效果。此时将使用查询字符串而不是路由系统匹配的值，并产生如图 28-19 所示的响应。如果查询字符串不包含适合模型绑定过程的值，则不会使用其他位置。

![图 28-19 指定模型绑定数据源](img/338050_9_En_28_Fig19_HTML.jpg)

**提示**：在指定模型绑定源（例如查询字符串）时，你仍然可以绑定复杂类型。对于参数类型中的每个简单属性，模型绑定过程将查找具有相同名称的查询字符串键。

## 为属性选择绑定源

相同的属性可用于模型绑定页面模型或控制器定义的属性，如清单 28-27 所示。

```html
...
@functions {
    public class BindingsModel : PageModel {
        //[BindProperty(Name = "Data")]
        [FromQuery(Name = "Data")]
        public Product[] Data { get; set; } = Array.Empty<Product>();
    }
}
...
```

清单 28-27 在 `Pages` 文件夹的 `Bindings.cshtml` 文件中选择查询字符串

# 使用 `FromQuery` 属性

使用 `FromQuery` 属性意味着查询字符串被用作模型绑定器创建 `Product` 数组时的值源。你可以通过启动 ASP.NET Core 并请求 `http://localhost:5000/pages/bindings?data[0].name=Skis&data[0].price=500` 来查看效果，这将产生如图 28-20 所示的响应。

![](img/338050_9_En_28_Fig20_HTML.png)

**图 28-20** 在 Razor Page 中指定模型绑定数据源

### 注意

在此示例中，我使用了 GET 请求，因为它可以轻松设置查询字符串。尽管在此类简单示例中无害，但在发送会修改应用程序状态的 GET 请求时必须小心。如前所述，在 GET 请求中进行更改可能会导致问题。

### 提示

尽管很少使用，但你可以通过将 `FromHeader` 属性应用于模型类的属性，使用标头值来绑定复杂类型。

## 使用标头进行模型绑定

`FromHeader` 属性允许将 HTTP 请求标头用作绑定数据的源。在清单 28-28 中，我向 `Form` 控制器添加了一个简单的操作方法，该方法定义了一个将从标准 HTTP 请求标头进行模型绑定的参数。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Mvc.Rendering;

namespace WebApp.Controllers {
    [AutoValidateAntiforgeryToken]
    public class FormController : Controller {
        private DataContext context;
        public FormController(DataContext dbContext) {
            context = dbContext;
        }
        public async Task Index([FromQuery] long? id) {
            ViewBag.Categories
                = new SelectList(context.Categories, "CategoryId", "Name");
            return View("Form", await context.Products.Include(p => p.Category)
                .Include(p => p.Supplier)
                .FirstOrDefaultAsync(p => id == null || p.ProductId == id));
        }
        [HttpPost]
        public IActionResult SubmitForm([Bind("Name", "Category")] Product product) {
            TempData["name"] = product.Name;
            TempData["price"] = product.Price.ToString();
            TempData["category name"] = product.Category?.Name;
            return RedirectToAction(nameof(Results));
        }
        public IActionResult Results() {
            return View();
        }
        public string Header([FromHeader] string accept) {
            return $"Header: {accept}";
        }
    }
}
```

清单 28-28 在 `Controllers` 文件夹的 `FormController.cs` 文件中从标头进行模型绑定

# `Header` 操作方法

`Header` 操作方法定义了一个 `accept` 参数，其值将从当前请求的 `Accept` 标头中获取，并作为方法结果返回。重启 ASP.NET Core 并请求 `http://localhost:5000/controllers/form/header`，你将看到如下结果：

```
Header: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,
image/apng,*/*;q=0.8,application/signed-exchange;v=b3
```

并非所有 HTTP 标头名称都能通过依赖操作方法参数的名称轻松选定，因为模型绑定系统不会将 C# 命名约定转换为 HTTP 标头所使用的约定。在这些情况下，你必须使用 `Name` 属性配置 `FromHeader` 特性，以指定标头的名称，如清单 28-29 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Linq;
using System.Threading.Tasks;
using WebApp.Models;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Mvc.Rendering;

namespace WebApp.Controllers {
    [AutoValidateAntiforgeryToken]
    public class FormController : Controller {
        private DataContext context;
        // ...为简洁起见，省略了其他操作方法...
        public string Header([FromHeader(Name = "Accept-Language")] string accept) {
            return $"Header: {accept}";
        }
    }
}
```

清单 28-29 在 `Controllers` 文件夹的 `FormController.cs` 文件中按名称选择标头

我不能将 `Accept-Language` 用作 C# 参数的名称，并且模型绑定器不会自动将 `AcceptLanguage` 这样的名称转换为 `Accept-Language` 以匹配标头。相反，我使用了 `Name` 属性来配置该特性，使其匹配正确的标头。如果你重启 ASP.NET Core 并请求 `http://localhost:5000/controllers/form/header`，你将看到如下结果（结果因区域设置而异）：

```
Header: en-GB,en-US;q=0.9,en;q=0.8
```

# 使用请求正文作为绑定源

并非客户端发送的所有数据都以表单数据的形式发送，例如当 JavaScript 客户端向 API 控制器发送 JSON 数据时。`FromBody` 特性指定应对请求正文进行解码，并将其用作模型绑定数据的源。在清单 28-30 中，我在 `Form` 控制器中添加了一个新的操作方法，其参数使用了 `FromBody` 特性进行修饰。

### 提示

对于使用 `ApiController` 特性修饰的控制器，`FromBody` 特性并非必需。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Mvc.Rendering;

namespace WebApp.Controllers {
    [AutoValidateAntiforgeryToken]
    public class FormController : Controller {
        private DataContext context;
        public FormController(DataContext dbContext) {
            context = dbContext;
        }
        public async Task Index([FromQuery] long? id) {
            ViewBag.Categories
                = new SelectList(context.Categories, "CategoryId", "Name");
            return View("Form", await context.Products.Include(p => p.Category)
                .Include(p => p.Supplier)
                .FirstOrDefaultAsync(p => id == null || p.ProductId == id));
        }
        [HttpPost]
        public IActionResult SubmitForm([Bind("Name", "Category")] Product product) {
            TempData["name"] = product.Name;
            TempData["price"] = product.Price.ToString();
```

TempData["category name"] = product.Category?.Name;

return RedirectToAction(nameof(Results));

}

public IActionResult Results() {

return View();

}

public string Header([FromHeader(Name = "Accept-Language")] string accept) {

return $"Header: {accept}";

}

[HttpPost]

[IgnoreAntiforgeryToken]

public Product Body([FromBody] Product model) {

return model;

}

}

}

清单 28-30

在 Controllers 文件夹的 `FormController.cs` 文件中添加操作方法

要测试模型绑定过程，请重启 ASP.NET Core，打开一个新的 PowerShell 命令提示符，并运行清单 28-31 中的命令向应用程序发送请求。

**注意：** 我在清单 28-31 的操作方法中添加了 `IgnoreAntiforgeryToken`，因为我要发送的请求不会包含防伪令牌，这一点我在第 27 章中已描述过。

```
Invoke-RestMethod http://localhost:5000/controllers/form/body -Method POST -Body  (@{ Name="Soccer Boots"; Price=89.99} | ConvertTo-Json) -ContentType "application/json"
```

清单 28-31

发送请求

JSON 编码的请求正文用于对操作方法参数进行模型绑定，从而产生以下响应：

```
productId  : 0
name       : Soccer Boots
price      : 89.99
categoryId : 0
category   :
supplierId : 0
supplier   :
```

# 手动模型绑定

当你为操作或处理程序方法定义参数，或应用 `BindProperty` 特性时，模型绑定会自动应用。如果你能始终遵循命名约定，并且始终希望应用该过程，那么自动模型绑定效果很好。如果你需要控制绑定过程，或者希望有选择地执行绑定，那么你可以手动执行模型绑定，如清单 28-32 所示。

```
@page "/pages/bindings"
@model BindingsModel
@using Microsoft.AspNetCore.Mvc
@using Microsoft.AspNetCore.Mvc.RazorPages

Name
Price
Model Bind?
Submit
Reset

NamePrice
@Model.Data.Name@Model.Data.Price

@functions {
    public class BindingsModel : PageModel {
        public Product Data { get; set; }
            = new Product() { Name = "Skis", Price = 500 };

        public async Task OnPostAsync([FromForm] bool bind) {
            if (bind) {
                await TryUpdateModelAsync(Data,
                    "data", p => p.Name, p => p.Price);
            }
        }
    }
}
```

清单 28-32

在 Pages 文件夹的 `Bindings.cshtml` 文件中手动绑定

手动模型绑定是使用 `TryUpdateModelAsync` 方法执行的，该方法由 `PageModel` 和 `ControllerBase` 类提供，这意味着它可用于 Razor Pages 和 MVC 控制器。

此示例混合了自动和手动模型绑定。`OnPostAsync` 方法使用自动模型绑定来接收其 `bind` 参数的值，该参数已使用 `FromForm` 特性进行修饰。如果参数值为 `true`，则使用 `TryUpdateModelAsync` 方法应用模型绑定。`TryUpdateModelAsync` 方法的参数包括：将要进行模型绑定的对象、值的前缀，以及一系列选择要包含在过程中的属性的表达式，尽管还有其他版本的 `TryUpdateModelAsync` 方法可用。

结果是，仅当用户选中清单 28-32 中表单添加的复选框时，才会对 `Data` 属性执行模型绑定过程。如果复选框未选中，则不会发生模型绑定，并且表单数据将被忽略。为了在使用模型绑定时使其显而易见，`Price` 属性的值在表单呈现时会递增。要查看效果，请重启 ASP.NET Core，请求 `http://localhost:5000/pages/bindings`，然后分别选中和取消选中复选框提交表单，如图 28-21 所示。

![](img/338050_9_En_28_Fig21_HTML.jpg)

**图 28-21：** 使用手动模型绑定

## 总结

在本章中，我介绍了模型绑定功能，它使得处理请求数据变得容易。我向你展示了如何将模型绑定用于参数和属性，如何绑定简单类型和复杂类型，以及绑定数组和集合所需的约定。我还解释了如何控制请求的哪一部分用于模型绑定，以及如何控制何时执行模型绑定。在下一章中，我将介绍 ASP.NET Core 提供的用于验证表单数据的特性。

# 模型验证

在上一章中，我展示了模型绑定过程如何从 HTTP 请求创建对象。那一章里，我只是简单地显示了应用程序接收到的数据。这是因为用户提供的数据在检查并确保应用程序能够使用之前，不应被使用。实际情况是，用户经常会输入无效且无法使用的数据，这便引出了本章的主题：模型验证。

*模型验证*是确保应用程序接收到的数据适合绑定到模型的过程，当数据不适合时，则向用户提供有助于解释问题的有用信息。

该过程的第一部分——检查接收到的数据——是维护应用程序数据完整性的最重要方式之一。拒绝无法使用的数据可以防止应用程序中出现异常和不良状态。验证过程的第二部分是帮助用户纠正问题，这一点同样重要。如果没有纠正问题所需的反馈，用户会感到沮丧和困惑。在面向公众的应用程序中，这意味着用户会直接停止使用该应用。在企业级应用中，这意味着用户的工作流程将受到阻碍。这两种结果都不理想，但幸运的是，ASP.NET Core 为模型验证提供了广泛的支持。表 29-1 展示了模型验证的上下文。

**表 29-1** 模型验证上下文

| 问题 | 答案 |
| --- | --- |
| 这是什么？ | 模型验证是确保请求中提供的数据在应用程序中有效可用的过程。 |
| 为什么有用？ | 用户并不总是输入有效数据，使用未经验证的数据可能会产生意外且不期望的错误。 |
| 如何使用？ | 控制器和 Razor Pages 检查验证过程的结果，并使用标签助手在向用户显示的视图中包含验证反馈。验证可以在模型绑定过程中自动执行，并可通过自定义验证进行补充。 |
| 是否有陷阱或限制？ | 测试验证代码的有效性非常重要，以确保其覆盖应用程序可能接收到的所有值范围。 |
| 是否有替代方案？ | 模型验证是可选的，但建议在使用模型绑定时始终使用它。 |

表 29-2 总结了本章内容。

**表 29-2** 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 验证数据 | 手动使用 `ModelState` 功能或应用验证属性 | 5, 9, 14–22 |
| 显示验证消息 | 使用分配给表单元素的类以及验证标签助手 | 6–8, 10–13 |
| 在表单提交前验证数据 | 使用客户端验证和远程验证 | 23–27 |

## 本章准备

本章使用第 28 章中的 WebApp 项目。为准备本章，请修改 `Form` 控制器的 `Form` 视图内容，使其包含 `Product` 类定义的每个属性的 `input` 元素，排除 Entity Framework Core 使用的导航属性，如清单 29-1 所示。

**提示**

你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```
@model Product
@{  Layout = "_SimpleLayout"; }

<form method="post" asp-action="SubmitForm">
    <div class="mb-3">
        <label>名称</label>
        <input name="Name" class="form-control" />
```

</div>

<div class="mb-3">

    <label>价格</label>

    <input name="Price" class="form-control" />

</div>

<div class="mb-3">

    <label>类别 ID</label>

    <input name="CategoryId" class="form-control" />

</div>

<div class="mb-3">

    <label>供应商 ID</label>

    <input name="SupplierId" class="form-control" />

</div>

<button type="submit" class="btn btn-primary">提交</button>

</form>
```

`清单 29-1` 修改 `Views/Form` 文件夹中 `Form.cshtml` 文件的元素

将 `FormController.cs` 文件的内容替换为清单 29-2 所示的内容，该内容增加了对显示清单 29-1 中定义属性的支持，并移除了不再需要的模型绑定属性和操作方法。

```csharp
using Microsoft.AspNetCore.Mvc;

using WebApp.Models;

using Microsoft.EntityFrameworkCore;

namespace WebApp.Controllers {

    [AutoValidateAntiforgeryToken]

    public class FormController : Controller {

        private DataContext context;

        public FormController(DataContext dbContext) {

            context = dbContext;

        }

        public async Task<IActionResult> Index(long? id) {

            return View("Form", await context.Products

                .FirstOrDefaultAsync(p => id == null || p.ProductId == id));

        }

        [HttpPost]

        public IActionResult SubmitForm(Product product) {

            TempData["name"] = product.Name;

            TempData["price"] = product.Price.ToString();

            TempData["categoryId"] = product.CategoryId.ToString();

            TempData["supplierId"] = product.SupplierId.ToString();

            return RedirectToAction(nameof(Results));

        }

        public IActionResult Results() {

            return View(TempData);

        }

    }

}
```

`清单 29-2` 替换 `Controllers` 文件夹中 `FormController.cs` 文件的内容

## 删除数据库

打开一个新的 PowerShell 命令提示符，导航到包含 `WebApp.csproj` 文件的文件夹，并运行清单 29-3 所示的命令来删除数据库。

```
dotnet ef database drop --force
```

`清单 29-3` 删除数据库

## 运行示例应用程序

使用 PowerShell 命令提示符运行清单 29-4 所示的命令。

```
dotnet run
```

`清单 29-4` 运行示例应用程序

使用浏览器请求 `http://localhost:5000/controllers/Form`，将显示一个 HTML 表单。点击提交按钮，表单数据将被显示，如图 29-1 所示。

![img/338050_9_En_29_Fig1_HTML.png](img/338050_9_En_29_Fig1_HTML.png)

`图 29-1` 运行示例应用程序

## 理解模型验证的必要性

模型验证是强制执行应用程序对其从客户端接收数据的要求的过程。没有验证，应用程序会尝试处理接收到的任何数据，这可能导致立即出现的异常和意外行为，或者随着数据库被不良、不完整或恶意数据填充而逐渐显现的长期问题。

目前，接收表单数据的操作和处理程序方法会接受用户提交的任何数据，这就是示例仅显示表单数据而不将其存储到数据库中的原因。

大多数数据值都有某种约束。这可能包括要求提供值、要求值属于特定类型，以及要求值落在特定范围内。

例如，在我能够安全地将 `Product` 对象存储到数据库之前，我需要确保用户为 `Name`、`Price`、`CategoryId` 和 `SupplierId` 属性提供了值。`Name` 值可以是任何有效的字符串，`Price` 属性必须是有效的货币金额，而 `CategoryId` 和 `SupplierId` 属性必须对应数据库中现有的 `Supplier` 和 `Category` 产品。在接下来的章节中，我将演示如何通过检查应用程序接收到的数据，并在应用程序无法使用用户提交的数据时向用户提供反馈，来使用模型验证强制执行这些要求。

## 验证数据

虽然不明显，但 ASP.NET Core 在模型绑定过程中已经执行了一些基本的数据验证，但它检测到的错误被丢弃了。清单 29-5 检查了验证过程的结果，以便仅在数据有效时才使用用户提供的数据值。

```csharp
using Microsoft.AspNetCore.Mvc;

using WebApp.Models;

using Microsoft.EntityFrameworkCore;

namespace WebApp.Controllers {

    [AutoValidateAntiforgeryToken]

    public class FormController : Controller {

        private DataContext context;

        public FormController(DataContext dbContext) {

            context = dbContext;

        }

        public async Task Index(long? id) {

            return View("Form", await context.Products

                .FirstOrDefaultAsync(p => id == null || p.ProductId == id));

        }

        [HttpPost]

        public IActionResult SubmitForm(Product product) {

            if (ModelState.IsValid) {

                TempData["name"] = product.Name;

                TempData["price"] = product.Price.ToString();

                TempData["categoryId"] = product.CategoryId.ToString();

                TempData["supplierId"] = product.SupplierId.ToString();

                return RedirectToAction(nameof(Results));

            } else {

                return View("Form");

            }

        }

        public IActionResult Results() {

            return View(TempData);

        }

    }

}
```

## 清单 29-5 在 `Controllers` 文件夹的 `FormController.cs` 文件中检查验证结果

我使用从 `ControllerBase` 类继承的 `ModelState` 属性返回的 `ModelStateDictionary` 对象来判断用户提供的数据是否有效。

顾名思义，`ModelStateDictionary` 类是一个字典，用于跟踪模型对象状态的详细信息，重点在于验证错误。表 29-3 描述了最重要的 `ModelStateDictionary` 成员。

### 表 29-3 选定的 `ModelStateDictionary` 成员

| 名称 | 描述 |
| --- | --- |
| `AddModelError(property, message)` | 此方法用于记录指定属性的模型验证错误。 |
| `GetValidationState(property)` | 此方法用于确定特定属性是否存在模型验证错误，结果以 `ModelValidationState` 枚举值表示。 |
| `IsValid` | 如果所有模型属性均有效，此属性返回 `true`，否则返回 `false`。 |
| `Clear()` | 此属性清除验证状态。 |

如果验证过程检测到问题，则 `IsValid` 属性将返回 `false`。`SubmitForm` 操作方法通过返回相同的视图来处理无效数据，如下所示：

```csharp
if (ModelState.IsValid) {
    TempData["name"] = product.Name;
    TempData["price"] = product.Price.ToString();
    TempData["category name"] = product.Category?.Name;
    return RedirectToAction(nameof(Results));
} else {
    return View("Form");
}
```

通过调用 `View` 方法来处理验证错误可能看起来很奇怪，但提供给视图的上下文数据包含了模型验证错误的详细信息；标签助手会使用这些详细信息来转换 `input` 元素。

要了解其工作原理，请重启 ASP.NET Core，并使用浏览器请求 `http://localhost:5000/controllers/form`。清除 Name 字段的内容，然后单击 Submit 按钮。浏览器显示的内容不会有任何可见变化，但如果你检查 Name 字段的 `input` 元素，你会看到该元素已被转换。以下是表单提交前的 input 元素：

```html
<input class="input-validation-error" id="Name" name="Name" value="" type="text">
```

以下是表单提交后的 `input` 元素：

```html
<input class="input-validation-error" id="Name" name="Name" value="" type="text">
```

标签助手会将验证失败的元素添加到 `input-validation-error` 类中，然后可以通过样式设置来向用户突出显示问题。你可以通过在样式表中定义自定义 CSS 样式来实现这一点，但如果你想使用 Bootstrap 等 CSS 库提供的内置验证样式，则需要额外做一些工作。添加到 `input` 元素的类名无法更改，这意味着需要一些 JavaScript 代码来映射 ASP.NET Core 使用的名称和 Bootstrap 提供的 CSS 错误类。

> **提示**
> 使用这样的 JavaScript 代码可能会有些棘手，即使在使用 Bootstrap 这样的 CSS 库时，也可能会倾向于使用自定义 CSS 样式。但是，Bootstrap 中用于验证类的颜色可以通过使用主题或自定义包并定义自己的样式来覆盖，这意味着你必须确保对主题的任何更改都与你所定义的任何自定义样式的相应更改相匹配。理想情况下，微软会在 ASP.NET Core 的未来版本中使验证类名可配置，但在那之前，使用 JavaScript 来应用 Bootstrap 样式比创建自定义样式表更稳健。

为了定义 JavaScript 代码，使其能够同时被控制器和 Razor Pages 使用，请使用 Visual Studio 中的 Razor View - Empty 模板，在 `Views/Shared` 文件夹中添加一个名为 `_Validation.cshtml` 的文件，其内容如清单 29-6 所示。Visual Studio Code 不需要模板，你只需在 `Views/Shared` 文件夹中添加一个名为 `_Validation.cshtml` 的文件，并包含清单中所示的代码即可。

```javascript
window.addEventListener("DOMContentLoaded", () => {
    document.querySelectorAll("input.input-validation-error").forEach(
        (elem) => { elem.classList.add("is-invalid"); }
    );
});
```

### 清单 29-6 `Views/Shared` 文件夹中 `_Validation.cshtml` 文件的内容

我将把这个新文件用作一个部分视图，其中包含一个 script 元素，该元素使用浏览器的 JavaScript 文档对象模型（DOM）API 来定位属于 `input-validation-error` 类的 `input` 元素，并将它们添加到 `is-invalid` 类（Bootstrap 使用此类为表单元素设置错误颜色）。清单 29-7 使用 `partial` 标签助手将新的部分视图合并到 HTML 表单中，以便突出显示存在验证错误的字段。

```html
@model Product
@{  Layout = "_SimpleLayout"; }
<form asp-action="SubmitForm" method="post">
    <div asp-validation-summary="All" class="text-danger"></div>
    <div class="form-group">
        <label asp-for="Name"></label>
        <input asp-for="Name" class="form-control" />
    </div>
    <div class="form-group">
        <label asp-for="Price"></label>
        <input asp-for="Price" class="form-control" />
    </div>
    <div class="form-group">
        <label asp-for="CategoryId"></label>
        <select asp-for="CategoryId" asp-items="ViewBag.Categories" class="form-control"></select>
    </div>
    <div class="form-group">
        <label asp-for="SupplierId"></label>
        <select asp-for="SupplierId" asp-items="ViewBag.Suppliers" class="form-control"></select>
    </div>
    <button type="submit" class="btn btn-primary">Submit</button>
</form>
```

**清单 29-7** 在`Views/Form`文件夹的`Form.cshtml`文件中包含一个部分视图

当浏览器完成解析 HTML 文档中的所有元素后，JavaScript 代码会运行，其效果是突出显示已分配到`input-validation-error`类的`input`元素。你可以通过重启 ASP.NET Core，导航到`http://localhost:5000/controllers/form`，清除 Name 字段的内容并提交表单来查看效果，这将产生如图 29-2 所示的响应。

![图 29-2](img/338050_9_En_29_Fig2_HTML.jpg)

**图 29-2** 突出显示验证错误

### 显示验证消息

图 29-2 清楚地表明`Name`字段存在问题，但没有提供任何关于检测到何种问题的详细信息。向用户提供更多信息需要使用不同的标签助手，它会向视图中添加问题的摘要，如清单 29-8 所示。

```html
@model Product

@{  Layout = "_SimpleLayout"; }

<form asp-action="SubmitForm" method="post">

    <div asp-validation-summary="All" class="text-danger"></div>

    <div class="form-group">

        <label asp-for="Name"></label>

        <input asp-for="Name" class="form-control" />

    </div>

    <div class="form-group">

        <label asp-for="Price"></label>

        <input asp-for="Price" class="form-control" />

    </div>

    <div class="form-group">

        <label asp-for="CategoryId"></label>

        <select asp-for="CategoryId" asp-items="ViewBag.Categories" class="form-control"></select>

    </div>

    <div class="form-group">

        <label asp-for="SupplierId"></label>

        <select asp-for="SupplierId" asp-items="ViewBag.Suppliers" class="form-control"></select>

    </div>

    <button type="submit" class="btn btn-primary">Submit</button>

</form>
```

**清单 29-8** 在`Views/Form`文件夹的`Form.cshtml`文件中显示摘要

`ValidationSummaryTagHelper`类会检测`div`元素上的`asp-validation-summary`属性，并通过添加描述任何已记录验证错误的消息来做出响应。`asp-validation-summary`属性的值是`ValidationSummary`枚举中的一个值，该枚举定义了表 29-4 中所示的值，我稍后将进行演示。

**表 29-4** `ValidationSummary`值

| 名称 | 描述 |
| --- | --- |
| `All` | 此值用于显示所有已记录的验证错误。 |
| `ModelOnly` | 此值用于仅显示整个模型的验证错误，不包括已为单个属性记录的验证错误，如“显示模型级消息”部分所述。 |
| `None` | 此值用于禁用标记帮助程序，使其不转换 HTML 元素。 |

呈现错误消息有助于用户理解表单无法处理的原因。重新启动 ASP.NET Core，请求`http://localhost:5000/controllers/form`，清除“Name”字段，然后提交表单。如图 29-3 所示，现在有一条错误消息解释了已检测到的问题。

![图 29-3](img/338050_9_En_29_Fig3_HTML.jpg)

图 29-3 显示验证消息

## 理解隐式验证检查

图 29-3 中显示的错误消息由隐式验证过程生成，该过程在模型绑定期间自动执行。隐式验证简单但有效，它包含两个基本检查：用户必须为所有使用不可为 null 类型定义的属性提供值，并且 ASP.NET Core 必须能够将 HTTP 请求中接收到的`string`值解析为相应的属性类型。

提醒一下，以下是`Product`类的定义，该类用于接收表单数据：

```csharp
using System.ComponentModel.DataAnnotations.Schema;

using System.Text.Json.Serialization;

using System.ComponentModel.DataAnnotations;

using Microsoft.AspNetCore.Mvc.ModelBinding;

namespace WebApp.Models {

public class Product {

public long ProductId { get; set; }

public string Name { get; set; } = string.Empty;

[Column(TypeName = "decimal(8, 2)")]

//[BindNever]

public decimal Price { get; set; }

public long CategoryId { get; set; }

public Category? Category { get; set; }

public long SupplierId { get; set; }

[JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingNull)]

public Supplier? Supplier { get; set; }

}

}
```

`Name`属性的类型是不可为 null 的`string`，这就是为什么在上一节中清除该字段时会报告验证错误。`Name`属性没有解析问题，因为从 HTTP 请求接收到的`string`值不需要任何类型转换。在“Price”字段中输入“ten”并提交表单；您将看到一个错误，表明 ASP.NET Core 无法将 HTTP 请求中的字符串解析为`Price`属性所需的`decimal`值，如图 29-4 所示。

![图 29-4](img/338050_9_En_29_Fig4_HTML.jpg)

图 29-4 显示解析验证消息

## 执行显式验证

隐式验证处理了基本问题，但大多数应用程序需要额外的检查以确保它们接收到有用的数据。这被称为*显式验证*，它使用表 29-4 中描述的`ModelStateDictionary`方法来完成。

为了避免显示冲突的错误消息，显式验证通常仅在用户提供了已通过隐式检查的值时才执行。`ModelStateDictionary.GetValidationState`方法用于查看模型属性是否已记录任何错误。`GetValidationState`方法返回`ModelValidationState`枚举中的一个值，该枚举定义了表 29-5 中描述的值。

表 29-5 `ModelValidationState`值

| 名称 | 描述 |
| --- | --- |
| `Unvalidated` | 此值表示尚未对模型属性执行验证，通常是因为请求中没有与该属性名称对应的值。 |
| `Valid` | 此值表示与该属性关联的请求值是有效的。 |
| `Invalid` | 此值表示与该属性关联的请求值无效，不应使用。 |
| `Skipped` | 此值表示模型属性尚未处理，这通常意味着验证错误太多，没有继续执行验证检查的必要。 |

清单 29-9 为`Product`类定义的某些属性定义了显式验证检查。

```csharp
using Microsoft.AspNetCore.Mvc;

using WebApp.Models;

using Microsoft.EntityFrameworkCore;

using Microsoft.AspNetCore.Mvc.ModelBinding;

namespace WebApp.Controllers {

[AutoValidateAntiforgeryToken]

public class FormController : Controller {

private DataContext context;

public FormController(DataContext dbContext) {
```

# 清单 29-9 在 Controllers 文件夹的 FormController.cs 文件中执行显式验证

```csharp
context = dbContext;

}

public async Task Index(long? id) {

return View("Form", await context.Products

.FirstOrDefaultAsync(p => id == null || p.ProductId == id));

}

[HttpPost]

public IActionResult SubmitForm(Product product) {

if (ModelState.GetValidationState(nameof(Product.Price))

== ModelValidationState.Valid && product.Price <= 0) {

ModelState.AddModelError(nameof(Product.Price),

"Enter a positive price");

}

if (ModelState.GetValidationState(nameof(Product.CategoryId))

== ModelValidationState.Valid && !context.Categories.Any(c =>

c.CategoryId == product.CategoryId)) {

ModelState.AddModelError(nameof(Product.CategoryId),

"Enter an existing category ID");

}

if (ModelState.GetValidationState(nameof(Product.SupplierId))

== ModelValidationState.Valid && !context.Suppliers.Any(s =>

s.SupplierId == product.SupplierId)) {

ModelState.AddModelError(nameof(Product.SupplierId),

"Enter an existing supplier ID");

}

if (ModelState.IsValid) {

TempData["name"] = product.Name;

TempData["price"] = product.Price.ToString();

TempData["categoryId"] = product.CategoryId.ToString();

TempData["supplierId"] = product.SupplierId.ToString();

return RedirectToAction(nameof(Results));

} else {

return View("Form");

}

}

public IActionResult Results() {

return View(TempData);

}

}

}
```

作为使用`ModelStateDictionary`的一个示例，考虑如何验证`Price`属性。`Product`类的验证要求之一是确保用户为`Price`属性提供一个正值。这是 ASP.NET Core 无法从`Product`类推断出来的，因此需要显式验证。

我首先确保`Price`属性没有现有的验证错误：

```csharp
...

if (ModelState.GetValidationState(nameof(Product.Price))

== ModelValidationState.Valid && product.Price <= 0) {

ModelState.AddModelError(nameof(Product.Price), "Enter a positive price");

}

...
```

我想确保用户提供的`Price`值大于零，但如果用户提供的值模型绑定器无法转换为`decimal`值，则记录关于零或负值的错误是没有意义的。在执行我自己的验证检查之前，我使用`GetValidationState`方法来确定`Price`属性的验证状态：

```csharp
...

if (ModelState.GetValidationState(nameof(Product.Price))

== ModelValidationState.Valid && product.Price <= 0) {

ModelState.AddModelError(nameof(Product.Price), "Enter a positive price");

}

...
```

如果用户提供的值小于或等于零，那么我使用`AddModelError`方法来记录验证错误：

```csharp
...

if (ModelState.GetValidationState(nameof(Product.Price))

== ModelValidationState.Valid && product.Price <= 0) {

ModelState.AddModelError(nameof(Product.Price), "Enter a positive price");

}

...
```

`AddModelError`方法的参数是属性名称和一个字符串，该字符串将显示给用户以描述验证问题。对于`CategoryId`和`SupplierId`属性，我遵循类似的过程，并使用 Entity Framework Core 来确保用户提供的值对应于数据库中存储的 ID。执行显式验证检查后，我使用`ModelState.IsValid`属性来查看是否存在错误，这意味着隐式或显式验证错误将以相同的方式报告。

要查看显式验证的效果，请重启 ASP.NET Core，请求`http://localhost:5000/controllers/form`，并在 Price、CategoryId 和 SupplierId 字段中输入**0**。提交表单，您将看到如图 29-5 所示的验证错误。

![图 29-5](img/338050_9_En_29_Fig5_HTML.jpg)

**图 29-5** 显式验证消息

## 配置默认验证错误消息

验证过程在显示的验证消息方面存在一些不一致之处。并非所有由模型绑定器生成的验证消息都对用户有帮助，您可以通过清空 Price 字段并提交表单来看到这一点。空字段会产生以下消息：

```
The value '' is invalid
```

当隐式验证过程找不到属性的值时，此消息会被添加到`ModelStateDictionary`中。例如，`decimal`属性缺少值会导致与`string`属性缺少值不同且不太有用的消息。这是因为执行验证检查的方式存在差异。某些验证错误的默认消息可以使用`DefaultModelBindingMessageProvider`类定义的方法替换为自定义消息，其中最有用的方法在表 29-6 中描述。

**表 29-6** 有用的`DefaultModelBindingMessageProvider`方法

| 名称 | 描述 |
| --- | --- |
| `SetValueMustNotBeNullAccessor` | 分配给此属性的函数用于在可为空的模型属性的值为`null`时生成验证错误消息。 |
| `SetMissingBindRequiredValueAccessor` | 分配给此属性的函数用于在请求不包含必需属性的值时生成验证错误消息。 |
| `SetMissingKeyOrValueAccessor` | 分配给此属性的函数用于在字典模型对象所需的数据包含空键或值时生成验证错误消息。 |
| `SetAttemptedValueIsInvalidAccessor` | 分配给此属性的函数用于在模型绑定系统无法将数据值转换为所需的 C#类型时生成验证错误消息。 |
| `SetUnknownValueIsInvalidAccessor` | 分配给此属性的函数用于在模型绑定系统无法将数据值转换为所需的 C#类型时生成验证错误消息。 |
| `SetValueMustBeANumberAccessor` | 分配给此属性的函数用于在数据值无法解析为 C#数字类型时生成验证错误消息。 |
| `SetValueIsInvalidAccessor` | 分配给此属性的函数用于生成作为最后手段的回退验证错误消息。 |

表中描述的每个方法都接受一个函数，该函数被调用来获取要显示给用户的验证消息。这些方法通过`Program.cs`文件中的选项模式应用，如清单 29-10 所示，其中我替换了当值为`null`或无法转换时显示的默认消息。

```csharp
using Microsoft.EntityFrameworkCore;

using WebApp.Models;

using Microsoft.AspNetCore.Antiforgery;

using Microsoft.AspNetCore.Mvc;
```

### 显示属性级验证消息

尽管自定义错误消息比默认消息更有意义，但它仍然不是很有帮助，因为它没有明确指出问题与哪个字段相关。对于此类错误，更有用的做法是将验证错误消息与包含问题数据的 HTML 元素一起显示。这可以使用`ValidationMessageTag`标签助手来完成，它会查找具有`asp-validation-for`属性的`span`元素，该属性用于指定应显示错误消息的属性。

在清单 29-11 中，我为表单中的每个`input`元素添加了属性级验证消息元素。

```
@model Product
@{  Layout = "_SimpleLayout"; }
<!DOCTYPE html>
<html>
<head>
    <title>HTML Form</title>
</head>
<body>
    <form asp-action="SubmitForm" method="post">
        <div asp-validation-summary="All"></div>
        <div>
            <label>CategoryId</label>
            <input asp-for="CategoryId" />
            <span asp-validation-for="CategoryId"></span>
        </div>
        <div>
            <label>SupplierId</label>
            <input asp-for="SupplierId" />
            <span asp-validation-for="SupplierId"></span>
        </div>
        <button type="submit">Submit</button>
    </form>
</body>
</html>
```

清单 29-11 在 Views/Form 文件夹的 Form.cshtml 文件中添加属性级消息

由于`span`元素是内联显示的，因此必须注意呈现验证消息，以明确消息与哪个元素相关。您可以通过重启 ASP.NET Core，请求`http://localhost:5000/controllers/form`，清空`Name`和`Price`字段并提交表单来查看新验证消息的效果。响应（如图 29-7 所示）在文本字段旁边包含了验证消息。

![图 29-7](img/338050_9_En_29_Fig7_HTML.png)

图 29-7 显示属性级验证消息

### 显示模型级消息

验证摘要消息看似多余，因为它重复了属性级消息。但摘要有一个有用的技巧，即能够显示适用于整个模型而不仅仅是单个属性的消息。这意味着你可以报告由多个属性组合产生的错误，否则这些错误很难用属性级消息来表达。

在清单 29-12 中，我在 `FormController.SubmitForm` 操作中添加了一项检查，当 `Price` 值超过 `100` 且 `Name` 值以 `Small` 开头时，记录一个验证错误。

```
[HttpPost]
public IActionResult SubmitForm(Product product) {
    if (ModelState.GetValidationState(nameof(Product.Price))
            == ModelValidationState.Valid && product.Price > 100) {
        ModelState.AddModelError("", "Small products cannot cost more than $100");
    }
    if (ModelState.GetValidationState(nameof(Product.CategoryId))
            == ModelValidationState.Valid
            && !context.Categories.Any(c => c.CategoryId == product.CategoryId)) {
        ModelState.AddModelError(nameof(Product.CategoryId),
            "Enter an existing category ID");
    }
    if (ModelState.GetValidationState(nameof(Product.SupplierId))
            == ModelValidationState.Valid
            && !context.Suppliers.Any(s => s.SupplierId == product.SupplierId)) {
        ModelState.AddModelError(nameof(Product.SupplierId),
            "Enter an existing supplier ID");
    }
    if (ModelState.IsValid) {
        TempData["name"] = product.Name;
        TempData["price"] = product.Price.ToString();
        TempData["categoryId"] = product.CategoryId.ToString();
        TempData["supplierId"] = product.SupplierId.ToString();
        return RedirectToAction(nameof(Results));
    } else {
        return View("Form");
    }
}
```

清单 29-12 在 Controllers 文件夹的 FormController.cs 文件中执行模型级验证

如果用户输入的 `Name` 值以 `Small` 开头，且 `Price` 值大于 `100`，则会记录一个模型级验证错误。仅当单个属性值没有验证问题时，我才会检查值的组合，这确保了用户不会看到冲突的消息。与整个模型相关的验证错误通过 `AddModelError` 记录，其中第一个参数为空字符串。

清单 29-13 将 `asp-validation-summary` 属性的值更改为 `ModelOnly`，这会排除属性级错误，意味着摘要将仅显示适用于整个模型的错误。

```
@model Product
@{  Layout = "_SimpleLayout"; }
<!DOCTYPE html>
<html>
<head>
    <title>HTML Form</title>
</head>
<body>
    <form asp-action="SubmitForm" method="post">
        <div asp-validation-summary="ModelOnly"></div>
        <div>
            <label>Name</label>
            <input asp-for="Name" />
            <span asp-validation-for="Name"></span>
        </div>
        <div>
            <label>Price</label>
            <input asp-for="Price" />
            <span asp-validation-for="Price"></span>
        </div>
        <div>
            <label>CategoryId</label>
            <input asp-for="CategoryId" />
            <span asp-validation-for="CategoryId"></span>
        </div>
        <div>
            <label>SupplierId</label>
            <input asp-for="SupplierId" />
            <span asp-validation-for="SupplierId"></span>
        </div>
        <button type="submit">Submit</button>
    </form>
</body>
</html>
```

清单 29-13 在 Views/Form 文件夹的 Form.cshtml 文件中显示模型级错误

# 清单 29-13

## 在 Views/Form 文件夹的 Form.cshtml 文件中配置验证摘要

```html
<title>HTML Form</title>
</head>
<body>
    <form method="post">
        <div asp-validation-summary="ModelOnly"></div>
        <div>
            <label>Name</label>
            <input name="Name" />
        </div>
        <div>
            <label>Price</label>
            <input name="Price" />
        </div>
        <div>
            <label>CategoryId</label>
            <input name="CategoryId" />
        </div>
        <div>
            <label>SupplierId</label>
            <input name="SupplierId" />
        </div>
        <button type="submit">Submit</button>
    </form>
</body>
</html>
```

重启 ASP.NET Core 并请求 `http://localhost:5000/controllers/form`。在 `Name` 字段中输入 `Small Kayak`，在 `Price` 字段中输入 `150`，然后提交表单。响应将包含模型级错误消息，如图 29-8 所示。

![图 29-8 显示模型级验证消息](img/338050_9_En_29_Fig8_HTML.png)

## 在 Razor 页面中显式验证数据

Razor 页面验证依赖于上一节控制器中使用的相同功能。清单 29-14 向 `FormHandler` 页面添加了显式验证检查和错误摘要。

```cshtml
@page "/pages/form/{id:long?}"
@model FormHandlerModel
@using Microsoft.AspNetCore.Mvc.RazorPages
@using Microsoft.EntityFrameworkCore
@using Microsoft.AspNetCore.Mvc.ModelBinding

<!DOCTYPE html>
<html>
<head>
    <title>HTML Form</title>
</head>
<body>
    <form method="post">
        <div asp-validation-summary="ModelOnly"></div>
        <div>
            <label>Name</label>
            <input name="Product.Name" />
        </div>
        <div>
            <label>Price</label>
            <input name="Product.Price" />
        </div>
        <div>
            <label>CategoryId</label>
            <input name="Product.CategoryId" />
        </div>
        <div>
            <label>SupplierId</label>
            <input name="Product.SupplierId" />
        </div>
        <button type="submit">Submit</button>
    </form>
</body>
</html>

@functions {
    public class FormHandlerModel : PageModel {
        private DataContext context;

        public FormHandlerModel(DataContext dbContext) {
            context = dbContext;
        }

        [BindProperty]
        public Product Product { get; set; } = new();

        //[BindProperty(Name = "Product.Category")]
        //public Category Category { get; set; } = new();

        public async Task OnGetAsync(long id = 1) {
            Product = await context.Products.FirstAsync(p => p.ProductId == id);
        }

        public IActionResult OnPost() {
            if (ModelState.GetValidationState("Product.Price")
                == ModelValidationState.Valid && Product.Price > 100) {
                ModelState.AddModelError("",
                    "Small products cannot cost more than $100");
            }

            if (ModelState.GetValidationState("Product.CategoryId")
                == ModelValidationState.Valid &&
                !context.Categories.Any(c => c.CategoryId == Product.CategoryId)) {
                ModelState.AddModelError("Product.CategoryId",
                    "Enter an existing category ID");
            }

            if (ModelState.GetValidationState("Product.SupplierId")
                == ModelValidationState.Valid &&
                !context.Suppliers.Any(s => s.SupplierId == Product.SupplierId)) {
                ModelState.AddModelError("Product.SupplierId",
                    "Enter an existing supplier ID");
            }

            if (ModelState.IsValid) {
                TempData["name"] = Product.Name;
                TempData["price"] = Product.Price.ToString();
                TempData["categoryId"] = Product.CategoryId.ToString();
                TempData["supplierId"] = Product.SupplierId.ToString();
                return RedirectToPage("FormResults");
            } else {
                return Page();
            }
        }
    }
}
```

`PageModel` 类定义了一个 `ModelState` 属性，该属性等同于我在控制器中使用的属性，并允许记录验证错误。验证过程是相同的，但记录错误时必须小心，确保名称与 Razor 页面使用的模式匹配。当我在控制器中记录错误时，我使用了 `nameof` 关键字来选择错误相关的属性，如下所示：

```csharp
...
ModelState.AddModelError(nameof(Product.Price),"Enter a positive price");
...
```

这是一种常见的约定，因为它确保拼写错误不会导致错误被错误地记录。这个表达式在 Razor 页面中不起作用，在 Razor 页面中，错误必须针对 `Product.Price` 而不是 `Price` 记录，以反映 Razor 页面中的 `@Model` 表达式返回页面模型对象，如下所示：

```csharp
...
ModelState.AddModelError("Product.Price", "Enter a positive price");
...
```

要测试验证过程，请重启 ASP.NET Core，使用浏览器请求 `http://localhost:5000/pages/form`，并提交带有空字段或无法转换为 `Product` 类所需的 C# 类型的值的表单。错误消息的显示方式与控制器相同，如图 29-9 所示。（值 1、2 和 3 对于 `CategoryId` 和 `SupplierId` 字段都是有效的。）

![](img/338050_9_En_29_Fig9_HTML.png)

图 29-9 在 Razor 页面中验证数据

## 使用元数据指定验证规则

将验证逻辑放入操作方法的一个问题是，它最终会在每个从用户接收数据的操作或处理程序方法中重复。为了帮助减少重复，验证过程支持使用属性直接在模型类中表达模型验证规则，确保无论使用哪个操作方法处理请求，都会应用相同的验证规则集。在清单 29-15 中，我向 `Product` 类应用了属性，以描述 `Name` 和 `Price` 属性所需的验证。

```csharp
using System.ComponentModel.DataAnnotations.Schema;
using System.Text.Json.Serialization;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc.ModelBinding;

namespace WebApp.Models {
    public class Product {
        public long ProductId { get; set; }

        [Required(ErrorMessage = "请输入一个值")]
        public string Name { get; set; } = string.Empty;

        [Range(1, 999999, ErrorMessage = "请输入一个正数价格")]
        [Column(TypeName = "decimal(8, 2)")]
        public decimal Price { get; set; }

        public long CategoryId { get; set; }
        public Category? Category { get; set; }

        public long SupplierId { get; set; }
        [JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingNull)]
        public Supplier? Supplier { get; set; }
    }
}
```

清单 29-15 在 `Models` 文件夹的 `Product.cs` 文件中应用验证属性

我在清单中使用了两个验证属性：`Required` 和 `Range`。`Required` 属性指定如果用户未为属性提交值，则视为验证错误，这在您拥有可为 null 的属性但需要用户提供值时非常有用。我在清单 29-15 中使用了 `Required` 属性来更改当用户未为 `Name` 属性提供值时显示的错误消息。如前所述，隐式验证检查在处理不可为 null 的属性时方式不一致，但这可以通过使用所有验证属性都定义的 `ErrorMessage` 参数来纠正。

我还在清单 29-15 中应用了 `Range` 属性，它允许我为 `Price` 属性指定可接受值的集合。表 29-7 显示了可用的内置验证属性集。

**表 29-7 内置验证属性**

| 属性 | 示例 | 描述 |
| --- | --- | --- |
| `Compare` | `[Compare("OtherProperty")]` | 此属性确保属性必须具有相同的值，当您要求用户两次提供相同信息（例如电子邮件地址或密码）时非常有用。 |
| `Range` | `[Range(10, 20)]` | 此属性确保数值（或任何实现 `IComparable` 的属性类型）不超出指定的最小值和最大值范围。要仅在一侧指定边界，请使用 `MinValue` 或 `MaxValue` 常量。 |
| `RegularExpression` | `[RegularExpression("pattern")]` | 此属性确保字符串值与指定的正则表达式模式匹配。请注意，模式必须匹配用户提供的*整个*值，而不仅仅是其中的子字符串。默认情况下，它区分大小写匹配，但您可以通过应用 `(?i)` 修饰符使其不区分大小写——即 `[RegularExpression("(?i)mypattern")]`。 |
| `Required` | `[Required]` | 此属性确保值不为空或仅由空格组成的字符串。如果您希望将空白视为有效，请使用 `[Required(AllowEmptyStrings = true)]`。 |
| `StringLength` | `[StringLength(10)]` | 此属性确保字符串值不超过指定的最大长度。您还可以指定最小长度：`[StringLength(10, MinimumLength=2)]`。 |

使用验证属性使我能够从操作方法中移除一些显式验证，如清单 29-16 所示。

```csharp
...

[HttpPost]
public IActionResult SubmitForm(Product product) {
    //if (ModelState.GetValidationState(nameof(Product.Price))
    //        == ModelValidationState.Valid && product.Price  100) {
    ModelState.AddModelError("", "小件商品价格不能超过 100 美元");
    }

    if (ModelState.GetValidationState(nameof(Product.CategoryId))
            == ModelValidationState.Valid
            && !context.Categories.Any(c => c.CategoryId == product.CategoryId)) {
        ModelState.AddModelError(nameof(Product.CategoryId),
            "请输入一个存在的类别 ID");
    }

    if (ModelState.GetValidationState(nameof(Product.SupplierId))
            == ModelValidationState.Valid
            && !context.Suppliers.Any(s => s.SupplierId == product.SupplierId)) {
        ModelState.AddModelError(nameof(Product.SupplierId),
            "请输入一个存在的供应商 ID");
    }

    if (ModelState.IsValid) {
        TempData["name"] = product.Name;
        TempData["price"] = product.Price.ToString();
        TempData["categoryId"] = product.CategoryId.ToString();
        TempData["supplierId"] = product.SupplierId.ToString();
        return RedirectToAction(nameof(Results));
    } else {
        return View("Form");
    }
}

...
```

清单 29-16 在 `Controllers` 文件夹的 `FormController.cs` 文件中移除显式验证

要查看验证属性的实际效果，请重启 ASP.NET Core MVC，请求 `http://localhost:5000/controllers/form`，清除 Name 和 Price 字段，然后提交表单。响应将包含由 Price 字段属性产生的验证错误以及 Name 字段的新消息，如图 29-10 所示。验证属性在调用操作方法之前应用，这意味着在执行模型级验证时，我仍然可以依赖模型状态来确定各个属性是否有效。

![图 29-10](img/338050_9_En_29_Fig10_HTML.jpg)

**图 29-10 使用验证属性**

### 验证变通方法

使用验证属性时，要获得所需的验证结果可能需要格外小心。例如，如果您想确保用户已选中复选框，则不能使用 `Required` 属性，因为当复选框未选中时，浏览器会发送 `false` 值，该值始终会通过 `Required` 属性应用的检查。相反，请使用 `Range` 属性并将最小值和最大值指定为 `true`，如下所示：

```csharp
...

[Range(typeof(bool), "true", "true", ErrorMessage="您必须勾选此框")]

...
```

如果这种变通方法让您感到不适，那么您可以创建自定义验证属性，如下一节所述。

要查看验证属性的实际效果，请重启 ASP.NET Core MVC，请求`http://localhost:5000/controllers/form`，清除 Name 和 Price 字段，然后提交表单。响应将包含由属性产生的验证错误，如图 29-10 所示。

## 了解 Web 服务控制器验证

已使用`ApiController`属性修饰的控制器无需检查`ModelState.IsValid`属性。相反，仅当没有验证错误时才会调用操作方法，这意味着您始终可以依赖模型绑定功能接收已验证的对象。如果检测到任何验证错误，则请求将被终止，并向浏览器发送错误响应。

### 创建自定义属性验证属性

可以通过创建扩展`ValidationAttribute`类的属性来扩展验证过程。为了演示，我创建了`WebApp/Validation`文件夹，并向其中添加了一个名为`PrimaryKeyAttribute.cs`的类文件，我用它来定义清单 29-17 中所示的类。

```csharp
using Microsoft.EntityFrameworkCore;
using System.ComponentModel.DataAnnotations;

namespace WebApp.Validation {
    public class PrimaryKeyAttribute : ValidationAttribute {
        public Type? ContextType { get; set; }
        public Type? DataType { get; set; }

        protected override ValidationResult? IsValid(object? value,
            ValidationContext validationContext) {
            if (ContextType != null && DataType != null) {
                DbContext? context =
                    validationContext.GetRequiredService(ContextType) as DbContext;
                if (context != null && context.Find(DataType, value) == null) {
                    return new ValidationResult(ErrorMessage ??
                        "Enter an existing key value");
                }
            }
            return ValidationResult.Success;
        }
    }
}
```

**清单 29-17：`Validation` 文件夹中 `PrimaryKeyAttribute.cs` 文件的内容**

自定义特性会重写 `IsValid` 方法，该方法在调用时会传入待检查的值，以及一个 `ValidationContext` 对象，该对象提供有关验证过程的上下文，并可通过其 `GetService` 方法访问应用程序的服务。在清单 29-17 中，自定义特性接收一个 Entity Framework Core 数据库上下文类的类型和一个模型类的类型。在 `IsValid` 方法中，该特性获取上下文类的一个实例，并使用它查询数据库，以确定该值是否已被用作主键值。

### 重新验证数据

如果你修改了从模型绑定器接收到的对象，可能需要再次执行验证过程。对于这种情况，请使用 `ModelState.Clear` 方法清除所有现有的验证错误，并调用 `TryValidateModel` 方法。

### 创建自定义模型验证特性

自定义验证特性也可用于执行模型级别的验证。为了演示，我在 `Validation` 文件夹中添加了一个名为 `PhraseAndPriceAttribute.cs` 的类文件，并使用它来定义清单 29-18 中所示的类。

```csharp
using System.ComponentModel.DataAnnotations;
using WebApp.Models;

namespace WebApp.Validation {
    public class PhraseAndPriceAttribute : ValidationAttribute {
        public string? Phrase { get; set; }
        public string? Price { get; set; }

        protected override ValidationResult? IsValid(object? value,
            ValidationContext validationContext) {
            if (value != null && Phrase != null && Price != null) {
                Product? product = value as Product;
                if (product != null
                    && product.Name.StartsWith(Phrase,
                        StringComparison.OrdinalIgnoreCase)
                    && product.Price > decimal.Parse(Price)) {
                    return new ValidationResult(ErrorMessage
                        ?? $"{Phrase} products cannot cost more than ${Price}");
                }
            }
            return ValidationResult.Success;
        }
    }
}
```

**清单 29-18：`Validation` 文件夹中 `PhraseAndPriceAttribute.cs` 文件的内容**

该特性配置了 `Phrase` 和 `Price` 属性，在 `IsValid` 方法中使用它们来检查模型对象的 `Name` 和 `Price` 属性。属性级别的自定义验证特性直接应用于它们所验证的属性，而模型级别的特性则应用于整个类，如清单 29-19 所示。

```csharp
using System.ComponentModel.DataAnnotations.Schema;
using System.Text.Json.Serialization;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using WebApp.Validation;

namespace WebApp.Models {
    [PhraseAndPrice(Phrase = "Small", Price = "100")]
    public class Product {
        public long ProductId { get; set; }

        [Required(ErrorMessage = "Please enter a value")]
        public string Name { get; set; } = string.Empty;

        [Range(1, 999999, ErrorMessage = "Please enter a positive price")]
        [Column(TypeName = "decimal(8, 2)")]
        public decimal Price { get; set; }

        [PrimaryKey(ContextType = typeof(DataContext), DataType = typeof(Category))]
        public long CategoryId { get; set; }
        public Category? Category { get; set; }

        [PrimaryKey(ContextType = typeof(DataContext), DataType = typeof(Supplier))]
        public long SupplierId { get; set; }

        [JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingNull)]
        public Supplier? Supplier { get; set; }
    }
}
```

**清单 29-19：在 `Models` 文件夹的 `Product.cs` 文件中应用自定义验证特性**

这些自定义特性允许从 `Form` 控制器的操作方法中移除剩余的显式验证语句，如清单 29-20 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Mvc.ModelBinding;

namespace WebApp.Controllers {
    [AutoValidateAntiforgeryToken]
```

# 在 Razor 页面中使用自定义模型验证特性

```csharp
public class FormController : Controller {
    private DataContext context;

    public FormController(DataContext dbContext) {
        context = dbContext;
    }

    public async Task Index(long? id) {
        return View("Form", await context.Products
            .FirstOrDefaultAsync(p => id == null || p.ProductId == id));
    }

    [HttpPost]
    public IActionResult SubmitForm(Product product) {
        if (ModelState.IsValid) {
            TempData["name"] = product.Name;
            TempData["price"] = product.Price.ToString();
            TempData["categoryId"] = product.CategoryId.ToString();
            TempData["supplierId"] = product.SupplierId.ToString();
            return RedirectToAction(nameof(Results));
        } else {
            return View("Form");
        }
    }

    public IActionResult Results() {
        return View(TempData);
    }
}
```

`清单 29-20`：在 `Controllers` 文件夹的 `FormController.cs` 文件中移除显式验证

验证特性会在调用操作方法之前自动应用，这意味着只需读取 `ModelState.IsValid` 属性即可确定验证结果。

为了在 Razor 页面中支持自定义模型验证特性，需要进行一些调整。当验证特性应用于 Razor 页面时，它生成的错误会与 `Product` 属性关联，而不是与整个模型关联，这意味着这些错误不会由验证摘要标签助手显示。

为了解决这个问题，在 `WebApp/Validation` 文件夹中添加一个名为 `ModelStateExtensions.cs` 的类文件，并使用它来定义 `清单 29-21` 中所示的扩展方法。

```csharp
using Microsoft.AspNetCore.Mvc.ModelBinding;

namespace WebApp.Validation {
    public static class ModelStateExtensions {
        public static void PromotePropertyErrors(this ModelStateDictionary modelState,
            string propertyName) {
            foreach (var err in modelState) {
                if (err.Key == propertyName &&
                    err.Value.ValidationState == ModelValidationState.Invalid) {
                    foreach (var e in err.Value.Errors) {
                        modelState.AddModelError(string.Empty, e.ErrorMessage);
                    }
                }
            }
        }
    }
}
```

`清单 29-21`：`Validation` 文件夹中 `ModelStateExtensions.cs` 文件的内容

`PromotePropertyErrors` 扩展方法会定位与指定属性关联的验证错误，并添加相应的模型级别错误。`清单 29-22` 从 Razor 页面中移除了显式验证，并应用了新的扩展方法。

```razor
@page "/pages/form/{id:long?}"
@model FormHandlerModel
@using Microsoft.AspNetCore.Mvc.RazorPages
@using Microsoft.EntityFrameworkCore
@using Microsoft.AspNetCore.Mvc.ModelBinding
@using WebApp.Validation

HTML 表单
名称
价格
类别 ID
供应商 ID
提交

@functions {
    public class FormHandlerModel : PageModel {
        private DataContext context;

        public FormHandlerModel(DataContext dbContext) {
            context = dbContext;
        }

        [BindProperty]
        public Product Product { get; set; } = new();

        public async Task OnGetAsync(long id = 1) {
            Product = await context.Products.FirstAsync(p => p.ProductId == id);
        }

        public IActionResult OnPost() {
            if (ModelState.IsValid) {
                TempData["name"] = Product.Name;
                TempData["price"] = Product.Price.ToString();
                TempData["categoryId"] = Product.CategoryId.ToString();
                TempData["supplierId"] = Product.SupplierId.ToString();
                return RedirectToPage("FormResults");
            } else {
                ModelState.PromotePropertyErrors(nameof(Product));
                return Page();
            }
        }
    }
}
```

`清单 29-22` 删除 `Pages` 文件夹中 `FormHandler.cshtml` 文件的显式验证

通过自定义属性表达验证，消除了控制器与 Razor 页面之间的代码重复，并确保无论在哪里对 `Product` 对象使用模型绑定，都能一致地应用验证。要测试验证属性，请重启 ASP.NET Core 并导航至 `http://localhost:5000/controllers/form` 或 `http://localhost:5000/pages/form`。清空表单字段或输入无效键值并提交表单，您将看到由这些属性生成的错误消息，其中部分如图 29-11 所示。（值 1、2 和 3 对 `CategoryId` 和 `SupplierId` 字段均有效。）

![图 29-11](img/338050_9_En_29_Fig11_HTML.png)

`图 29-11` 使用自定义验证属性

# 执行客户端验证

到目前为止，我所演示的验证技术都是服务器端验证的示例。这意味着用户将数据提交到服务器，服务器验证数据并发回验证结果（要么成功处理数据，要么返回需要更正的错误列表）。在 Web 应用程序中，用户通常期望即时验证反馈——无需向服务器提交任何内容。这被称为客户端验证，并通过 JavaScript 实现。用户输入的数据在发送到服务器之前进行验证，为用户提供即时反馈并有机会更正任何问题。

ASP.NET Core 支持非侵入式客户端验证。术语非侵入式意味着验证规则是通过添加到视图生成的 HTML 元素上的属性来表达的。这些属性由微软分发的 JavaScript 库解释，该库进而配置执行实际验证工作的 jQuery Validation 库。在接下来的部分中，我将向您展示内置验证支持的工作原理，并演示如何扩展功能以提供自定义客户端验证。

第一步是安装处理验证的 JavaScript 包。打开一个新的 PowerShell 命令提示符，导航到 `WebApp` 项目文件夹，并运行 `清单 29-23` 中所示的命令。

> **提示**
> 核心 jQuery 命令已在第 26 章添加到项目中。如果您需要重新安装，请运行以下命令：`libman install jquery@3.6.0 -d wwwroot/lib/jquery`。

```bash
libman install jquery-validate@1.19.3 -d wwwroot/lib/jquery-validate
libman install jquery-validation-unobtrusive@3.2.12 -d wwwroot/lib/jquery-validation-unobtrusive
```

**清单 29-23** 安装验证包

安装完包后，将清单 29-24 中所示的元素添加到 `Views/Shared` 文件夹中的 `_Validation.cshtml` 文件中，这提供了一种便捷的方式，将验证与应用程序中现有的 jQuery 代码一起引入。

> **提示**
> 元素必须按照显示的顺序定义。

```javascript
window.addEventListener("DOMContentLoaded", () => {
    document.querySelectorAll("input.input-validation-error").forEach(
        (elem) => { elem.classList.add("is-invalid"); }
    );
});
```

**清单 29-24** 在 `Views/Shared` 文件夹的 `_Validation.cshtml` 文件中添加元素

ASP.NET Core 表单标签助手会向 `input` 元素添加 `data-val*` 属性，这些属性描述了字段的验证约束。例如，以下是添加到 `Name` 字段的 `input` 元素的属性：

```html
...
...
```

非侵入式验证 JavaScript 代码会查找这些属性，并在用户尝试提交表单时在浏览器中执行验证。如果存在验证问题，表单将不会被提交，并会显示错误。只有在没有未解决的验证问题时，数据才会被发送到应用程序。

JavaScript 代码会查找具有 `data-val` 属性的元素，并在用户提交表单时在浏览器中执行本地验证，而无需向服务器发送 HTTP 请求。您可以通过运行应用程序并提交表单来查看效果，同时使用 F12 工具注意，即使没有向服务器发送 HTTP 请求，也会显示验证错误消息。

### 避免与浏览器验证冲突

当前一代的某些 HTML5 浏览器支持基于应用于 `input` 元素的属性的简单客户端验证。总体思路是，例如，一个应用了 `required` 属性的 `input` 元素，当用户尝试提交表单而未提供值时，会导致浏览器显示验证错误。

如果您像本章中那样使用标签助手生成表单元素，则不会遇到浏览器验证问题，因为浏览器会忽略分配了 `data` 属性的元素。但是，如果您无法完全控制应用程序中的标记，则可能会遇到问题，这在您传递其他地方生成的内容时经常发生。结果是 jQuery 验证和浏览器验证都可以对表单进行操作，这只会让用户感到困惑。为避免此问题，您可以将 `novalidate` 属性添加到 `form` 元素以禁用浏览器验证。

客户端验证的一个不错的功能是，指定验证规则的相同属性既在客户端应用，*也*在服务器端应用。这意味着来自不支持 JavaScript 的浏览器的数据与支持 JavaScript 的浏览器受到相同的验证，无需任何额外工作。

要测试客户端验证功能，请重启 ASP.NET Core，请求 `http://localhost:5000/controllers/form` 或 `http://localhost:5000/pages/form`，清空名称字段，然后单击提交按钮。

错误消息看起来与服务器端验证生成的错误消息类似，但如果您在字段中输入文本，您会看到错误消息立即消失，因为 JavaScript 代码响应用户交互，如图 29-12 所示。

![图 29-12](img/338050_9_En_29_Fig12_HTML.png)

**图 29-12** 执行客户端验证

### 扩展客户端验证

客户端验证功能支持内置的属性级验证属性。该功能可以扩展，但需要精通 JavaScript，并且需要直接使用 jQuery Validation 包。有关详细信息，请参阅 [`jqueryvalidation.org/documentation`](https://jqueryvalidation.org/documentation)。

如果你不想开始编写 JavaScript 代码，那么可以遵循常见的模式：对内置验证检查使用客户端验证，对自定义验证使用服务器端验证。

### 执行远程验证

远程验证模糊了客户端和服务器端验证之间的界限：验证检查由客户端 JavaScript 代码强制执行，但验证检查是通过向应用程序发送异步 HTTP 请求来测试用户在表单中输入的值来执行的。

远程验证的一个常见示例是检查用户名在应用程序中是否可用（当此类名称必须唯一时），用户提交数据，然后执行客户端验证。作为此过程的一部分，会向服务器发送一个异步 HTTP 请求，以验证所请求的用户名。如果该用户名已被占用，则会显示验证错误，以便用户输入其他值。

这看起来可能像常规的服务器端验证，但这种方法有一些好处。首先，只有某些属性会被远程验证；客户端验证的好处仍然适用于用户输入的所有其他数据值。其次，请求相对轻量，并且专注于验证，而不是处理整个模型对象。

第三个区别是远程验证在后台执行。用户无需单击提交按钮，然后等待新视图被渲染并返回。这带来了更灵敏的用户体验，尤其是在浏览器和服务器之间网络较慢的情况下。

话虽如此，远程验证是一种折衷方案。它在客户端和服务器端验证之间取得了平衡，但它确实需要向应用程序服务器发送请求，并且验证速度不如常规的客户端验证快。

对于示例应用程序，我将使用远程验证来确保用户为 `CategoryId` 和 `SupplierId` 属性输入现有的键值。第一步是创建一个 Web 服务控制器，其操作方法将执行验证检查。我在 `Controllers` 文件夹中添加了一个名为 `ValidationController.cs` 的类文件，其代码如清单 29-25 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;

namespace WebApp.Controllers {
    [ApiController]
    [Route("api/[controller]")]
    public class ValidationController: ControllerBase {
        private DataContext dataContext;

        public ValidationController(DataContext context) {
            dataContext = context;
        }

        [HttpGet("categorykey")]
        public bool CategoryKey(string categoryId) {
            long keyVal;
            return long.TryParse(categoryId, out keyVal)
                && dataContext.Categories.Find(keyVal) != null;
        }

        [HttpGet("supplierkey")]
        public bool SupplierKey(string supplierId) {
            long keyVal;
            return long.TryParse(supplierId, out keyVal)
                && dataContext.Suppliers.Find(keyVal) != null;
        }
    }
}
```

**清单 29-25** `Controllers` 文件夹中 `ValidationController.cs` 文件的内容

验证操作方法必须定义一个参数，其名称与它们将验证的字段匹配，这允许模型绑定过程从请求查询字符串中提取要测试的值。来自操作方法的响应必须是 JSON，并且只能是 `true` 或 `false`，指示某个值是否可接受。清单 29-25 中的操作方法接收候选值，并检查它们是否已被用作 `Category` 或 `Supplier` 对象的数据库键。

> **提示**
> 我本可以利用模型绑定，以便将操作方法的参数转换为 `long` 值，但这样做意味着如果用户输入了无法转换为 `long` 类型的值，则不会调用验证方法。如果模型绑定器无法转换某个值，则 MVC 框架无法调用操作方法，并且无法执行验证。通常，远程验证的最佳方法是在操作方法中接受一个 `string` 参数，并显式地执行任何类型转换、解析或模型绑定。

为了使用远程验证方法，我将 `Remote` 属性应用于 `Product` 类中的 `CategoryId` 和 `SupplierId` 属性，如清单 29-26 所示。

```csharp
using System.ComponentModel.DataAnnotations.Schema;
using System.Text.Json.Serialization;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using WebApp.Validation;
using Microsoft.AspNetCore.Mvc;

namespace WebApp.Models {
    [PhraseAndPrice(Phrase = "Small", Price = "100")]
    public class Product {
```

# 29.6 在 Razor Pages 中执行远程验证

远程验证在 Razor Pages 中有效，但必须注意用于验证值的异步 HTTP 请求中使用的名称。对于上一节中的控制器示例，浏览器将向如下 URL 发送请求：

```
http://localhost:5000/api/Validation/categorykey?CategoryId=1
```

但对于示例 Razor Page，URL 将如下所示，反映了页面模型的使用：

```
http://localhost:5000/api/Validation/categorykey?Product.CategoryId=1
```

我倾向于通过向验证操作方法添加参数来解决这种差异，这些参数将接受两种类型的请求，利用前几章描述的模型绑定特性可以轻松实现这一点，如清单 29-27 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;

namespace WebApp.Controllers {
    [ApiController]
    [Route("api/[controller]")]
    public class ValidationController : ControllerBase {
        private DataContext dataContext;

        public ValidationController(DataContext context) {
            dataContext = context;
        }

        [HttpGet("categorykey")]
        public bool CategoryKey(string? categoryId, [FromQuery] KeyTarget target) {
            long keyVal;
            return long.TryParse(categoryId ?? target.CategoryId, out keyVal)
                && dataContext.Categories.Find(keyVal) != null;
        }

        [HttpGet("supplierkey")]
        public bool SupplierKey(string? supplierId, [FromQuery] KeyTarget target) {
            long keyVal;
            return long.TryParse(supplierId ?? target.SupplierId, out keyVal)
                && dataContext.Suppliers.Find(keyVal) != null;
        }
    }

    [Bind(Prefix = "Product")]
    public class KeyTarget {
        public string? CategoryId { get; set; }
        public string? SupplierId { get; set; }
    }
}
```

清单 29-27 在 `Controllers` 文件夹的 `ValidationController.cs` 文件中添加参数

`KeyTarget` 类被配置为绑定到请求的 `Product` 部分，其属性将与两种远程验证请求类型匹配。每个操作方法都添加了一个 `KeyTarget` 参数，当现有参数未接收到值时，将使用该参数。这使得同一个操作方法能够适应两种请求类型。您可以通过重启 ASP.NET Core，导航到 `http://localhost:5000/pages/form`，输入一个不存在的键值，然后点击提交按钮来验证这一点，这将产生如图 29-14 所示的响应。

![img/338050_9_En_29_Fig14_HTML.jpg](img/338050_9_En_29_Fig14_HTML.jpg)

### 图 29-14 使用 Razor 页面执行远程验证

## 29.7 本章小结

在本章中，我描述了 ASP.NET Core 的数据验证功能。我解释了如何显式执行验证、如何使用属性描述验证约束，以及如何验证单个属性和整个对象。我向您展示了如何向用户显示验证消息，以及如何通过客户端和远程验证来改善用户的验证体验。在下一章中，我将介绍 ASP.NET Core 的过滤器功能。

# 30. 使用过滤器

*过滤器* 向请求处理中注入额外的逻辑。过滤器类似于应用于单个端点（可以是操作方法或页面处理程序方法）的中间件，它们提供了一种优雅的方式来管理特定的请求集。在本章中，我将解释过滤器的工作原理，描述 ASP.NET Core 支持的不同类型的过滤器，并演示自定义过滤器和 ASP.NET Core 提供的过滤器的使用。表 30-1 总结了本章内容。

### 表 30-1 本章摘要

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 实现安全策略 | 使用授权过滤器。 | 16, 17 |
| 实现资源策略，例如缓存 | 使用资源过滤器。 | 18–20 |
| 更改操作方法的请求或响应 | 使用操作过滤器。 | 21–24 |
| 更改页面处理程序方法的请求或响应 | 使用页面过滤器。 | 25–27 |
| 检查或更改端点产生的结果 | 使用结果过滤器。 | 28–30 |
| 检查或更改未捕获的异常 | 使用异常过滤器。 | 31, 32 |
| 更改过滤器生命周期 | 使用过滤器工厂或定义服务。 | 33–36 |
| 在整个应用程序中应用过滤器 | 使用全局过滤器。 | 37, 38 |
| 更改过滤器应用的顺序 | 实现 `IOrderedFilter` 接口。 | 39–43 |

## 30.1 本章准备工作

本章使用第 29 章的 `WebApp` 项目。为准备本章，请打开一个新的 PowerShell 命令提示符，导航到 `WebApp` 项目文件夹，并运行清单 30-1 所示的命令，以删除不再需要的文件。

```powershell
Remove-Item -Path Controllers,Views,Pages -Recurse -Exclude _*,Shared
```

清单 30-1

## 从项目中删除文件

```
此命令将删除控制器、视图和 Razor 页面，保留共享布局、数据模型和配置文件。
```

**提示**

您可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

创建 `WebApp/Controllers` 文件夹，并在 `Controllers` 文件夹中添加一个名为 `HomeController.cs` 的类文件，其代码如清单 30-2 所示。

```csharp
using Microsoft.AspNetCore.Mvc;

namespace WebApp.Controllers {

public class HomeController : Controller {

public IActionResult Index() {

return View("Message",

"This is the Index action on the Home controller");

}

}

}
```

清单 30-2 `Controllers` 文件夹中 `HomeController.cs` 文件的内容

该操作方法渲染一个名为 `Message` 的视图，并将一个字符串作为视图数据传递。我添加了一个名为 `Message.cshtml` 的 Razor 视图，其内容如清单 30-3 所示。

```cshtml
@{ Layout = "_SimpleLayout"; }

@if (Model is string) {

@Model

} else if (Model is IDictionary) {

var dict = Model as IDictionary;

NameValue

@foreach (var kvp in dict ?? new Dictionary()) {

@kvp.Key@kvp.Value

}

}
```

清单 30-3 `Views/Shared` 文件夹中 `Message.cshtml` 文件的内容

在 `Pages` 文件夹中添加一个名为 `Message.cshtml` 的 Razor 页面，并添加如清单 30-4 所示的内容。

```cshtml
@page "/pages/message"

@model MessageModel

@using Microsoft.AspNetCore.Mvc.RazorPages

@if (Model.Message is string) {

@Model.Message

} else if (Model.Message is IDictionary) {

var dict = Model.Message as IDictionary;

NameValue

@foreach (var kvp in dict ?? new Dictionary()) {

@kvp.Key@kvp.Value

}

}

@functions {

public class MessageModel : PageModel {

public object Message { get; set; } = "This is the Message Razor Page";

}

}
```

清单 30-4 `Pages` 文件夹中 `Message.cshtml` 文件的内容

### 启用 HTTPS 连接

本章中的一些示例需要使用 SSL。将清单 30-5 中所示的配置条目添加到 `Properties` 文件夹中的 `launchSettings.json` 文件中，以启用 SSL 并将端口设置为 44350。

```json
{

"iisSettings": {

"windowsAuthentication": false,

"anonymousAuthentication": true,

"iisExpress": {

"applicationUrl": "http://localhost:5000",

"sslPort": 0

}

},

"profiles": {

"WebApp": {

"commandName": "Project",

"dotnetRunMessages": true,

"launchBrowser": false,

"applicationUrl": "http://localhost:5000;https://localhost:44350",

"environmentVariables": {

"ASPNETCORE_ENVIRONMENT": "Development"

}

},

"IIS Express": {

"commandName": "IISExpress",

"launchBrowser": true,

"environmentVariables": {

"ASPNETCORE_ENVIRONMENT": "Development"

}

}

}

}
```

清单 30-5 在 `Properties` 文件夹的 `launchSettings.json` 文件中启用 HTTPS

.NET Core 运行时包含一个用于 HTTPS 请求的测试证书。在 `WebApp` 文件夹中运行清单 30-6 所示的命令，以重新生成并信任该测试证书。

```
dotnet dev-certs https --clean

dotnet dev-certs https --trust
```

清单 30-6 重新生成开发证书

在提示框中点击“是”以删除已受信任的现有证书，然后点击“是”以信任新证书，如图 30-1 所示。

![img/338050_9_En_30_Fig1_HTML.png](img/338050_9_En_30_Fig1_HTML.png)

图 30-1 重新生成 HTTPS 证书

`Listing 30-7` 替换了 `Program.cs` 文件的内容，以使用默认控制器路由，并移除前面章节中使用的一些服务和组件。

```csharp
using Microsoft.EntityFrameworkCore;

using WebApp.Models;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext(opts => {

opts.UseSqlServer(builder.Configuration[

"ConnectionStrings:ProductConnection"]);

opts.EnableSensitiveDataLogging(true);

});

builder.Services.AddControllersWithViews();

builder.Services.AddRazorPages();

var app = builder.Build();

app.UseStaticFiles();

app.MapDefaultControllerRoute();

app.MapRazorPages();

var context = app.Services.CreateScope().ServiceProvider

.GetRequiredService();

SeedData.SeedDatabase(context);

app.Run();
```

`Listing 30-7` 在 `WebApp` 文件夹的 `Program.cs` 文件中配置平台

## 删除数据库

打开一个新的 PowerShell 命令提示符，导航到包含 `WebApp.csproj` 文件的文件夹，然后运行 `Listing 30-8` 中所示的命令来删除数据库。

```
dotnet ef database drop --force
```

`Listing 30-8` 删除数据库

## 运行示例应用程序

使用 PowerShell 命令提示符运行 `Listing 30-9` 中所示的命令。

```
dotnet run
```

# 运行示例应用程序

使用浏览器请求 `http://localhost:5000` 和 `https://localhost:44350`。这两个 URL 都将由 `Home` 控制器定义的 `Index` 操作处理，并生成如图 30-2 所示的响应。

![](img/338050_9_En_30_Fig2_HTML.png)

**图 30-2** 来自 `Home` 控制器的响应

请求 `http://localhost:5000/pages/message` 和 `https://localhost:44350/pages/message`，查看来自 `Message` Razor 页面的响应，该响应通过 HTTP 和 HTTPS 传递，如图 30-3 所示。

![](img/338050_9_En_30_Fig3_HTML.png)

**图 30-3** 来自 `Message` Razor 页面的响应

## 使用过滤器

过滤器允许将原本在中间件组件或操作方法中应用的逻辑，定义在一个易于重用的类中。

假设你想对某些操作方法强制使用 HTTPS 请求。在第 16 章中，我展示了如何通过读取 `HttpRequest` 对象的 `IsHttps` 属性在中间件中实现这一点。这种方法的问题在于，中间件必须了解路由系统的配置，才能知道如何拦截特定操作方法的请求。一种更集中的方法是在操作方法内部读取 `HttpRequest.IsHttps` 属性，如 `Listing 30-10` 所示。

```csharp
using Microsoft.AspNetCore.Mvc;

namespace WebApp.Controllers {

public class HomeController : Controller {

public IActionResult Index() {

if (Request.IsHttps) {

return View("Message",

"This is the Index action on the Home controller");

} else {

return new StatusCodeResult(StatusCodes.Status403Forbidden);

}

}

}

}
```

**Listing 30-10** 在 `Controllers` 文件夹的 `HomeController.cs` 文件中选择性强制 HTTPS

重启 ASP.NET Core 并请求 `http://localhost:5000`。此方法现在要求 HTTPS，你将看到错误响应。请求 `https://localhost:44350`，你将看到消息输出。图 30-4 显示了这两个响应。

![](img/338050_9_En_30_Fig4_HTML.png)

**图 30-4** 在操作方法中强制 HTTPS

> **提示** 如果你在本节示例中未获得预期结果，请清除浏览器历史记录。浏览器通常会拒绝向之前生成过 HTTPS 错误的服务器发送请求，这是一种良好的安全实践，但在开发过程中可能会令人沮丧。

这种方法可行，但存在问题。第一个问题是，操作方法中包含的代码更多是关于实施安全策略，而非处理请求。更严重的问题是，在操作方法中包含 HTTP 检测代码的可扩展性不佳，并且必须在控制器中的每个操作方法中重复编写，如 `Listing 30-11` 所示。

```csharp
using Microsoft.AspNetCore.Mvc;

namespace WebApp.Controllers {

public class HomeController : Controller {

public IActionResult Index() {

if (Request.IsHttps) {

return View("Message",

"This is the Index action on the Home controller");

} else {

return new StatusCodeResult(StatusCodes.Status403Forbidden);

}

}

public IActionResult Secure() {

if (Request.IsHttps) {

return View("Message",

"This is the Secure action on the Home controller");

} else {

return new StatusCodeResult(StatusCodes.Status403Forbidden);

}

}

}

}
```

**Listing 30-11** 在 `Controllers` 文件夹的 `HomeController.cs` 文件中添加操作方法

我必须记住在每个需要强制 HTTPS 的控制器中的每个操作方法中实现相同的检查。实现安全策略的代码占据了控制器（尽管很简单）的很大一部分，这使得控制器更难理解，而且我迟早会忘记将其添加到新的操作方法中，从而在安全策略中留下漏洞。

这正是过滤器要解决的问题类型。`Listing 30-12` 替换了我对 HTTPS 的检查，并改为实现一个过滤器。

```csharp
using Microsoft.AspNetCore.Mvc;

namespace WebApp.Controllers {

public class HomeController : Controller {

[RequireHttps]

public IActionResult Index() {

return View("Message",

"This is the Index action on the Home controller");

}

[RequireHttps]

public IActionResult Secure() {

return View("Message",

"This is the Secure action on the Home controller");

}

}

}
```

**Listing 30-12** 在 `Controllers` 文件夹的 `HomeController.cs` 文件中应用过滤器

`RequireHttps` 特性应用了 ASP.NET Core 提供的内置过滤器之一。此过滤器限制对操作方法的访问，仅支持 HTTPS 请求，并允许我从每个方法中移除安全代码，专注于处理成功的请求。

> **注意** `RequireHttps` 过滤器的工作方式与我的自定义代码不同。对于 `GET` 请求，`RequireHttps` 特性会将客户端重定向到最初请求的 URL，但它是通过使用 `https` 方案来实现的，因此对 `http://localhost:5000` 的请求将被重定向到 `https://localhost:5000`。这对于大多数已部署的应用程序来说是有意义的，但在开发过程中则不然，因为 HTTP 和 HTTPS 位于不同的本地端口上。`RequireHttpsAttribute` 类定义了一个名为 `HandleNonHttpsRequest` 的受保护方法，你可以重写该方法来更改行为。或者，我将在“了解授权过滤器”部分从头重新创建原始功能。

我仍然必须记住将 `RequireHttps` 特性应用于每个操作方法，这意味着我可能会忘记。但过滤器有一个有用的技巧：将特性应用于控制器类与将其应用于每个单独的操作方法具有相同的效果，如 `Listing 30-13` 所示。

```csharp
using Microsoft.AspNetCore.Mvc;

namespace WebApp.Controllers {

[RequireHttps]

public class HomeController : Controller {

public IActionResult Index() {

return View("Message",

"This is the Index action on the Home controller");

}

public IActionResult Secure() {

return View("Message",

"This is the Secure action on the Home controller");

}

}

}
```

# 在 Razor Pages 中使用过滤器

过滤器可以以不同的粒度级别应用。如果你只想限制某些操作的访问权限，而不影响其他操作，那么可以将 `RequireHttps` 特性仅应用于那些方法。如果你想保护所有操作方法，包括将来添加到控制器中的任何方法，那么可以将 `RequireHttps` 特性应用于该类。如果你想将过滤器应用于应用程序中的每个操作，那么可以使用*全局过滤器*，我将在本章后面介绍。

过滤器也可以在 Razor Pages 中使用。例如，要在 `Message` Razor Pages 中实现仅 HTTPS 策略，我需要添加一个检查连接的处理程序方法，如列表 30-14 所示。

```razor
@page "/pages/message"

@model MessageModel

@using Microsoft.AspNetCore.Mvc.RazorPages

@if (Model.Message is string) {

    @Model.Message

} else if (Model.Message is IDictionary) {

    var dict = Model.Message as IDictionary;

    名称值

    @foreach (var kvp in dict ?? new Dictionary()) {

        @kvp.Key@kvp.Value

    }

}

@functions {

    public class MessageModel : PageModel {

        public object Message { get; set; } = "This is the Message Razor Page";

        public IActionResult OnGet() {

            if (!Request.IsHttps) {

                return new StatusCodeResult(StatusCodes.Status403Forbidden);

            } else {

                return Page();

            }

        }

    }

}
```

*列表 30-14：在 `Pages` 文件夹的 `Message.cshtml` 文件中检查连接*

处理程序方法可以工作，但很笨拙，并且存在与操作方法相同的问题。在 Razor Pages 中使用过滤器时，可以将特性应用于处理程序方法，或者如列表 30-15 所示，应用于整个类。

```razor
@page "/pages/message"

@model MessageModel

@using Microsoft.AspNetCore.Mvc.RazorPages

@if (Model.Message is string) {

    @Model.Message

} else if (Model.Message is IDictionary) {

    var dict = Model.Message as IDictionary;

    名称值

    @foreach (var kvp in dict ?? new Dictionary()) {

        @kvp.Key@kvp.Value

    }

}

@functions {

    [RequireHttps]

    public class MessageModel : PageModel {

        public object Message { get; set; } = "This is the Message Razor Page";

    }

}
```

*列表 30-15：在 `Pages` 文件夹的 `Message.cshtml` 文件中应用过滤器*

如果你请求 `https://localhost:44350/pages/message`，你将看到正常响应。如果你请求常规 HTTP URL `http://localhost:5000/pages/messages`，过滤器将重定向请求，并且你将看到一个错误（如前所述，`RequireHttps` 过滤器会将浏览器重定向到示例应用程序中未启用的端口）。

## 理解过滤器

ASP.NET Core 支持不同类型的过滤器，每种过滤器都有不同的用途。表 30-2 描述了过滤器的类别。

**表 30-2：过滤器类型**

| 名称 | 描述 |
| --- | --- |
| 授权过滤器 | 此类过滤器用于应用应用程序的授权策略。 |
| 资源过滤器 | 此类过滤器用于拦截请求，通常用于实现缓存等功能。 |
| 操作过滤器 | 此类过滤器用于在操作方法接收请求之前修改请求，或在操作结果生成后修改操作结果。此类过滤器只能应用于控制器和操作。 |
| 页面过滤器 | 此类过滤器用于在 Razor Page 处理程序方法接收请求之前修改请求，或在操作结果生成后修改操作结果。此类过滤器只能应用于 Razor Pages。 |
| 结果过滤器 | 此类过滤器用于在执行操作结果之前更改操作结果，或在执行后修改结果。 |
| 异常过滤器 | 此类过滤器用于处理操作方法或页面处理程序执行期间发生的异常。 |

过滤器有自己的管道，并按特定顺序执行，如图 30-5 所示。

![图 30-5：过滤器管道](img/338050_9_En_30_Fig5_HTML.png)

过滤器可以短路过滤器管道，以防止请求转发到下一个过滤器。例如，如果用户未通过身份验证，授权过滤器可以短路管道并返回错误响应。资源过滤器、操作过滤器和页面过滤器能够在端点处理请求之前和之后检查请求，从而允许这些类型的过滤器短路管道；在处理请求之前更改请求；或更改响应。（我在图 30-5 中简化了过滤器的流程。页面过滤器在模型绑定过程之前和之后运行，如“理解页面过滤器”部分所述。）

每种类型的过滤器都使用 ASP.NET Core 定义的接口实现，ASP.NET Core 还提供了基类，使得将某些类型的过滤器作为特性应用变得容易。我将在后续部分中描述每个接口和特性类，但为了快速参考，它们显示在表 30-3 中。

**表 30-3：过滤器类型、接口和特性基类**

| 过滤器类型 | 接口 | 特性类 |
| --- | --- | --- |
| 授权过滤器 | `IAuthorizationFilter`、`IAsyncAuthorizationFilter` | 未提供特性类。 |
| 资源过滤器 | `IResourceFilter`、`IAsyncResourceFilter` | 未提供特性类。 |
| 操作过滤器 | `IActionFilter`、`IAsyncActionFilter` | `ActionFilterAttribute` |
| 页面过滤器 | `IPageFilter`、`IAsyncPageFilter` | 未提供特性类。 |
| 结果过滤器 | `IResultFilter`、`IAsyncResultFilter`、`IAlwaysRunResultFilter`、`IAsyncAlwaysRunResultFilter` | `ResultFilterAttribute` |
| 异常过滤器 | `IExceptionFilter`、`IAsyncExceptionFilter` | `ExceptionFilterAttribute` |

## 创建自定义过滤器

过滤器实现 `IFilterMetadata` 接口，该接口位于 `Microsoft.AspNetCore.Mvc.Filters` 命名空间中。以下是该接口：

```csharp
namespace Microsoft.AspNetCore.Mvc.Filters {
    public interface IFilterMetadata { }
}
```

该接口是空的，不要求过滤器实现任何特定行为。这是因为上一节中描述的每种过滤器类别都以不同的方式工作。过滤器以 `FilterContext` 对象的形式提供上下文数据。为方便起见，表 30-4 描述了 `FilterContext` 提供的属性。

### 表 30-4：`FilterContext` 属性

| 名称 | 描述 |
| --- | --- |
| `ActionDescriptor` | 此属性返回一个 `ActionDescriptor` 对象，该对象描述了操作方法。 |
| `HttpContext` | 此属性返回一个 `HttpContext` 对象，该对象提供了 HTTP 请求和将作为响应发送的 HTTP 响应的详细信息。 |
| `ModelState` | 此属性返回一个 `ModelStateDictionary` 对象，该对象用于验证客户端发送的数据。 |
| `RouteData` | 此属性返回一个 `RouteData` 对象，该对象描述了路由系统处理请求的方式。 |
| `Filters` | 此属性返回已应用于操作方法的过滤器列表，表示为 `IList<IFilterMetadata>`。 |

## 理解授权过滤器

授权过滤器用于实现应用程序的安全策略。授权过滤器在其他类型的过滤器之前执行，并且在端点处理请求之前执行。以下是 `IAuthorizationFilter` 接口的定义：

```csharp
namespace Microsoft.AspNetCore.Mvc.Filters {

public interface IAuthorizationFilter : IFilterMetadata {

void OnAuthorization(AuthorizationFilterContext context);

}

}
```

调用 `OnAuthorization` 方法是为了让过滤器有机会对请求进行授权。对于异步授权过滤器，以下是 `IAsyncAuthorizationFilter` 接口的定义：

```csharp
using System.Threading.Tasks;

namespace Microsoft.AspNetCore.Mvc.Filters {

public interface IAsyncAuthorizationFilter : IFilterMetadata {

Task OnAuthorizationAsync(AuthorizationFilterContext context);

}

}
```

调用 `OnAuthorizationAsync` 方法是为了让过滤器能够对请求进行授权。无论使用哪个接口，过滤器都会通过一个 `AuthorizationFilterContext` 对象接收描述请求的上下文数据，该对象派生自 `FilterContext` 类，并增加了一个重要属性，如表 30-5 所述。

### 表 30-5 `AuthorizationFilterContext` 属性

| 名称 | 描述 |
| --- | --- |
| `Result` | 当请求不符合应用程序的授权策略时，授权过滤器会设置此 `IActionResult` 属性。如果设置了此属性，则 ASP.NET Core 会执行该 `IActionResult`，而不是调用端点。 |

## 创建授权过滤器

为了演示授权过滤器的工作原理，我在 `WebApp` 文件夹中创建了一个 `Filters` 文件夹，添加了一个名为 `HttpsOnlyAttribute.cs` 的类文件，并用它来定义清单 30-16 中所示的过滤器。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;

namespace WebApp.Filters {

public class HttpsOnlyAttribute : Attribute, IAuthorizationFilter {

public void OnAuthorization(AuthorizationFilterContext context) {

if (!context.HttpContext.Request.IsHttps) {

context.Result = new StatusCodeResult(StatusCodes.Status403Forbidden);

}

}

}

}
```

*清单 30-16* `Filters` 文件夹中 `HttpsOnlyAttribute.cs` 文件的内容

如果请求符合授权策略，授权过滤器不执行任何操作，这种不作为允许 ASP.NET Core 继续执行下一个过滤器，并最终执行端点。如果出现问题，过滤器会设置传递给 `OnAuthorization` 方法的 `AuthorizationFilterContext` 对象的 `Result` 属性。这会阻止进一步执行，并向客户端返回一个结果。在清单中，`HttpsOnlyAttribute` 类检查 `HttpRequest` 上下文对象的 `IsHttps` 属性，如果请求未使用 HTTPS，则设置 `Result` 属性以中断执行。

授权过滤器可以应用于控制器、操作方法以及 Razor 页面。清单 30-17 将新的过滤器应用于 `Home` 控制器。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Filters;

namespace WebApp.Controllers {

[HttpsOnly]

public class HomeController : Controller {

public IActionResult Index() {

return View("Message",

"This is the Index action on the Home controller");

}

public IActionResult Secure() {

return View("Message",

"This is the Secure action on the Home controller");

}

}

}
```

*清单 30-17* 在 `Controllers` 文件夹的 `HomeController.cs` 文件中应用自定义过滤器

此过滤器重现了我在清单 30-11 的操作方法中包含的功能。在实际项目中，这不如像内置的 `RequireHttps` 过滤器那样进行重定向有用，因为用户不理解 403 状态码的含义，但它确实提供了一个关于授权过滤器如何工作的有用示例。重启 ASP.NET Core 并请求 `http://localhost:5000`，您将看到过滤器的效果，如图 30-6 所示。请求 `https://localhost:44350`，您将收到来自操作方法的响应，也如图所示。

![img/338050_9_En_30_Fig6_HTML.png](img/338050_9_En_30_Fig6_HTML.png)

*图 30-6* 应用自定义授权过滤器

## 理解资源过滤器

资源过滤器在每个请求中执行两次：一次在 ASP.NET Core 模型绑定过程之前，另一次在操作结果被处理以生成结果之前。以下是 `IResourceFilter` 接口的定义：

```csharp
namespace Microsoft.AspNetCore.Mvc.Filters {

public interface IResourceFilter : IFilterMetadata {

void OnResourceExecuting(ResourceExecutingContext context);

void OnResourceExecuted(ResourceExecutedContext context);

}

}
```

当请求正在处理时，调用 `OnResourceExecuting` 方法；在端点处理完请求之后，但在操作结果执行之前，调用 `OnResourceExecuted` 方法。对于异步资源过滤器，以下是 `IAsyncResourceFilter` 接口的定义：

```csharp
namespace Microsoft.AspNetCore.Mvc.Filters {

public interface IAsyncResourceFilter : IFilterMetadata {

Task OnResourceExecutionAsync(ResourceExecutingContext context,

ResourceExecutionDelegate next);

}

}
```

此接口定义了一个单一方法，该方法接收一个上下文对象和一个要调用的委托。资源过滤器能够在调用委托之前检查请求，并在响应执行之前检查响应。`OnResourceExecuting` 方法通过 `ResourceExecutingContext` 类提供上下文，该类除了 `FilterContext` 类定义的属性外，还定义了表 30-6 中所示的属性。

表 30-6 `ResourceExecutingContext` 类定义的属性

| 名称 | 描述 |
| --- | --- |
| `Result` | 此 `IActionResult` 属性用于提供结果以短路管道。 |
| `ValueProviderFactories` | 此属性返回一个 `IList<IValueProviderFactory>`，提供对为模型绑定过程提供值的对象的访问。 |

`OnResourceExecuted` 方法通过 `ResourceExecutedContext` 类提供上下文，该类除了 `FilterContext` 类定义的属性外，还定义了表 30-7 中所示的属性。

表 30-7 `ResourceExecutedContext` 类定义的属性

| 名称 | 描述 |
| --- | --- |
| `Result` | 此 `IActionResult` 属性提供将用于生成响应的操作结果。 |
| `Canceled` | 如果另一个过滤器通过将操作结果分配给 `ActionExecutingContext` 对象的 `Result` 属性而短路了管道，则此 `bool` 属性设置为 `true`。 |
| `Exception` | 此属性用于存储在执行期间抛出的异常。 |
| `ExceptionDispatchInfo` | 此方法返回一个 `ExceptionDispatchInfo` 对象，其中包含执行期间抛出的任何异常的堆栈跟踪详细信息。 |
| `ExceptionHandled` | 将此属性设置为 `true` 表示过滤器已处理该异常，该异常将不会进一步传播。 |

# 创建资源过滤器

资源过滤器通常用于可以提前中断管道并尽早提供响应的场景，例如实现数据缓存时。要创建一个简单的缓存过滤器，请在 `Filters` 文件夹中添加一个名为 `SimpleCacheAttribute.cs` 的类文件，其代码如代码清单 30-18 所示。

## 过滤器与依赖注入

作为特性应用的过滤器无法在其构造函数中声明依赖项，除非它们实现了 `IFilterFactory` 接口并直接负责创建实例，正如本章后面“创建过滤器工厂”一节所述。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;

namespace WebApp.Filters {
    public class SimpleCacheAttribute : Attribute, IResourceFilter {
        private Dictionary<PathString, IActionResult> CachedResponses
            = new Dictionary<PathString, IActionResult>();

        public void OnResourceExecuting(ResourceExecutingContext context) {
            PathString path = context.HttpContext.Request.Path;
            if (CachedResponses.ContainsKey(path)) {
                context.Result = CachedResponses[path];
                CachedResponses.Remove(path);
            }
        }

        public void OnResourceExecuted(ResourceExecutedContext context) {
            if (context.Result != null) {
                CachedResponses.Add(context.HttpContext.Request.Path, context.Result);
            }
        }
    }
}
```

代码清单 30-18 `Filters` 文件夹中 `SimpleCacheAttribute.cs` 文件的内容

这个过滤器并非特别实用的缓存，但它展示了资源过滤器的工作原理。`OnResourceExecuting` 方法通过将上下文对象的 `Result` 属性设置为先前缓存的操作结果，为过滤器提供了中断管道的机会。如果为 `Result` 属性赋值，则过滤器管道会被中断，并执行该操作结果以生成客户端的响应。缓存的操作结果仅使用一次，然后会从缓存中丢弃。如果没有为 `Result` 属性赋值，则请求会传递到管道的下一步，可能是另一个过滤器或终结点。

`OnResourceExecuted` 方法为过滤器提供了管道未被中断时生成的操作结果。在这种情况下，过滤器会缓存操作结果，以便用于后续请求。资源过滤器可以应用于控制器、操作方法以及 Razor Pages。代码清单 30-19 将自定义资源过滤器应用于 `Message` Razor Page，并添加了一个时间戳，有助于判断操作结果何时被缓存。

```cshtml
@page "/pages/message"
@model MessageModel
@using Microsoft.AspNetCore.Mvc.RazorPages
@using WebApp.Filters

@if (Model.Message is string) {
    @Model.Message
} else if (Model.Message is IDictionary) {
    var dict = Model.Message as IDictionary;
    <table>
        <tr><th>Name</th><th>Value</th></tr>
        @foreach (var kvp in dict ?? new Dictionary<string, string>()) {
            <tr><td>@kvp.Key</td><td>@kvp.Value</td></tr>
        }
    </table>
}

@functions {
    [RequireHttps]
    [SimpleCache]
    public class MessageModel : PageModel {
        public object Message { get; set; } =
            $"{DateTime.Now.ToLongTimeString()}: This is the Message Razor Page";
    }
}
```

代码清单 30-19 在 `Pages` 文件夹的 `Message.cshtml` 文件中应用资源过滤器

要查看资源过滤器的效果，请重启 ASP.NET Core 并请求 `https://localhost:44350/pages/message`。由于这是对该路径的首次请求，没有缓存结果，请求将沿管道转发。在处理响应时，资源过滤器会缓存操作结果以供将来使用。重新加载浏览器以重复请求，您将看到相同的时间戳，表明已使用缓存的操作结果。缓存项在使用后被移除，这意味着再次重新加载浏览器将生成带有新时间戳的响应，如图 30-7 所示。

![使用资源过滤器](img/338050_9_En_30_Fig7_HTML.png)

图 30-7 使用资源过滤器

## 创建异步资源过滤器

异步资源过滤器的接口使用一个单一方法，该方法接收一个用于沿过滤器管道转发请求的委托。代码清单 30-20 重新实现了上一示例中的缓存过滤器，使其实现了 `IAsyncResourceFilter` 接口。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;

namespace WebApp.Filters {
    public class SimpleCacheAttribute : Attribute, IAsyncResourceFilter {
        private Dictionary<PathString, IActionResult> CachedResponses
            = new Dictionary<PathString, IActionResult>();

        public async Task OnResourceExecutionAsync(ResourceExecutingContext context,
            ResourceExecutionDelegate next) {
            PathString path = context.HttpContext.Request.Path;
            if (CachedResponses.ContainsKey(path)) {
                context.Result = CachedResponses[path];
                CachedResponses.Remove(path);
            } else {
                ResourceExecutedContext execContext = await next();
                if (execContext.Result != null) {
                    CachedResponses.Add(context.HttpContext.Request.Path,
                        execContext.Result);
                }
            }
        }
    }
}
```

代码清单 30-20

在 `Filters` 文件夹的 `SimpleCacheAttribute.cs` 文件中创建异步过滤器。

`OnResourceExecutionAsync` 方法接收一个 `ResourceExecutingContext` 对象，用于判断是否可以中断管道。如果无法中断，则委托将在无参数的情况下被调用，并在请求被处理并沿管道返回时异步生成一个 `ResourceExecutedContext` 对象。重启 ASP.NET Core 并重复上一节中描述的请求，您将看到相同的缓存行为，如图 30-7 所示。

> **警告**：切勿混淆这两个上下文对象。终结点生成的操作结果仅在委托返回的上下文对象中可用。

## 理解操作过滤器

与资源过滤器类似，操作过滤器也会执行两次。区别在于，操作过滤器在模型绑定过程之后执行，而资源过滤器在模型绑定之前执行。这意味着资源过滤器可以中断管道，从而最大限度地减少 ASP.NET Core 在请求上的工作量。操作过滤器在需要模型绑定时使用，这意味着它们用于诸如修改模型或强制执行验证等任务。操作过滤器只能应用于控制器和操作方法，而资源过滤器还可以与 Razor Pages 一起使用。（Razor Pages 中与操作过滤器等效的是页面过滤器，详见“理解页面过滤器”一节。）以下是 `IActionFilter` 接口：

```csharp
namespace Microsoft.AspNetCore.Mvc.Filters {

public interface IActionFilter : IFilterMetadata {

void OnActionExecuting(ActionExecutingContext context);

void OnActionExecuted(ActionExecutedContext context);

}

}
```

当操作过滤器应用于操作方法时，`OnActionExecuting` 方法会在操作方法被调用之前调用，而 `OnActionExecuted` 方法则在调用之后调用。操作过滤器通过两个不同的上下文类获取上下文数据：`OnActionExecuting` 方法使用 `ActionExecutingContext`，`OnActionExecuted` 方法使用 `ActionExecutedContext`。

`ActionExecutingContext` 类用于描述即将被调用的操作，除了 `FilterContext` 属性外，它还定义了表 30-8 中描述的属性。

**表 30-8：`ActionExecutingContext` 属性**

| 名称 | 描述 |
| --- | --- |
| `Controller` | 此属性返回其操作方法即将被调用的控制器。（操作方法的详细信息可通过从基类继承的 `ActionDescriptor` 属性获取。） |
| `ActionArguments` | 此属性返回一个字典，其中包含将传递给操作方法的所有参数，以参数名作为索引。筛选器可以插入、删除或修改这些参数。 |
| `Result` | 如果筛选器将一个 `IActionResult` 赋值给此属性，则管道将被短路，并且将使用该操作结果来生成对客户端的响应，而无需调用操作方法。 |

## `ActionExecutedContext` 类

`ActionExecutedContext` 类用于表示一个已执行的操作，并定义了表 30-9 中描述的属性，此外还继承了 `FilterContext` 的属性。

**表 30-9：`ActionExecutedContext` 属性**

| 名称 | 描述 |
| --- | --- |
| `Controller` | 此属性返回将要调用其操作方法的 `Controller` 对象。 |
| `Canceled` | 如果另一个操作筛选器通过将操作结果赋值给 `ActionExecutingContext` 对象的 `Result` 属性而短路了管道，则此 `bool` 属性被设置为 `true`。 |
| `Exception` | 此属性包含操作方法抛出的任何 `Exception`。 |
| `ExceptionDispatchInfo` | 此方法返回一个 `ExceptionDispatchInfo` 对象，其中包含操作方法抛出的任何异常的堆栈跟踪详细信息。 |
| `ExceptionHandled` | 将此属性设置为 `true` 表示筛选器已处理该异常，该异常将不会进一步传播。 |
| `Result` | 此属性返回由操作方法生成的 `IActionResult`。如果需要，筛选器可以更改或替换该操作结果。 |

## 异步操作筛选器

异步操作筛选器使用 `IAsyncActionFilter` 接口实现。

```csharp
namespace Microsoft.AspNetCore.Mvc.Filters {

    public interface IAsyncActionFilter : IFilterMetadata {

        Task OnActionExecutionAsync(ActionExecutingContext context,

            ActionExecutionDelegate next);

    }

}
```

此接口遵循与本章前面描述的 `IAsyncResourceFilter` 接口相同的模式。`OnActionExecutionAsync` 方法接收一个 `ActionExecutingContext` 对象和一个委托。`ActionExecutingContext` 对象描述了操作方法接收之前的请求。筛选器可以通过为 `ActionExecutingContext.Result` 属性赋值来短路管道，或者通过调用委托来传递请求。该委托异步生成一个 `ActionExecutedContext` 对象，该对象描述了来自操作方法的结果。

## 创建操作筛选器

在 `Filters` 文件夹中添加一个名为 `ChangeArgAttribute.cs` 的类文件，并使用它来定义清单 30-21 中所示的操作筛选器。

```csharp
using Microsoft.AspNetCore.Mvc.Filters;

namespace WebApp.Filters {

    public class ChangeArgAttribute : Attribute, IAsyncActionFilter {

        public async Task OnActionExecutionAsync(ActionExecutingContext context,

            ActionExecutionDelegate next) {

            if (context.ActionArguments.ContainsKey("message1")) {

                context.ActionArguments["message1"] = "New message";

            }

            await next();

        }

    }

}
```

**清单 30-21：** `Filters` 文件夹中 `ChangeArgAttribute.cs` 文件的内容

该筛选器查找名为 `message1` 的操作参数，并更改将用于调用操作方法的参数值。用于操作方法参数的值由模型绑定过程确定。清单 30-22 向 `Home` 控制器添加了一个操作方法，并应用了新的筛选器。

```csharp
using Microsoft.AspNetCore.Mvc;

using WebApp.Filters;

namespace WebApp.Controllers {

    [HttpsOnly]

    public class HomeController : Controller {

        public IActionResult Index() {

            return View("Message",

                "This is the Index action on the Home controller");

        }

        public IActionResult Secure() {

            return View("Message",

                "This is the Secure action on the Home controller");

        }

        [ChangeArg]

        public IActionResult Messages(string message1, string message2 = "None") {

            return View("Message", $"Message1: {message1}, Message2: {message2}");

        }

    }

}
```

# 理解页面筛选器

页面筛选器是 Razor Page 中与操作筛选器等效的功能。以下是同步页面筛选器实现的 `IPageFilter` 接口：

```csharp
namespace Microsoft.AspNetCore.Mvc.Filters {
    public interface IPageFilter : IFilterMetadata {
        void OnPageHandlerSelected(PageHandlerSelectedContext context);
        void OnPageHandlerExecuting(PageHandlerExecutingContext context);
        void OnPageHandlerExecuted(PageHandlerExecutedContext context);
    }
}
```

## 使用属性基类实现操作筛选器

操作属性也可以通过派生自 `ActionFilterAttribute` 类来实现，该类扩展了 `Attribute` 并继承了 `IActionFilter` 和 `IAsyncActionFilter` 接口，因此实现类只需重写它们所需的方法。在清单 30-23 中，我重新实现了 `ChangeArg` 筛选器，使其派生自 `ActionFilterAttribute`。

```csharp
using Microsoft.AspNetCore.Mvc.Filters;

namespace WebApp.Filters {
    public class ChangeArgAttribute : ActionFilterAttribute {
        public override async Task OnActionExecutionAsync(
            ActionExecutingContext context,
            ActionExecutionDelegate next) {
            if (context.ActionArguments.ContainsKey("message1")) {
                context.ActionArguments["message1"] = "New message";
            }
            await next();
        }
    }
}
```

**清单 30-23：** 在 `Filters` 文件夹的 `ChangeArgsAttribute.cs` 文件中使用筛选器基类

此属性的行为与之前的实现完全相同，使用基类只是个人偏好问题。重启 ASP.NET Core 并请求 `https://localhost:44350/home/messages?message1=hello&message2=world`，您将看到图 30-8 中所示的响应。

## 使用控制器筛选器方法

`Controller` 类（作为呈现 Razor 视图的控制器的基类）实现了 `IActionFilter` 和 `IAsyncActionFilter` 接口，这意味着您可以定义功能并将其应用于控制器及其任何派生控制器定义的操作。清单 30-24 直接在 `HomeController` 类中实现了 `ChangeArg` 筛选器功能。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Filters;
using Microsoft.AspNetCore.Mvc.Filters;

namespace WebApp.Controllers {
    [HttpsOnly]
    public class HomeController : Controller {
        public IActionResult Index() {
            return View("Message",
                "This is the Index action on the Home controller");
        }
        public IActionResult Secure() {
            return View("Message",
                "This is the Secure action on the Home controller");
        }
        //[ChangeArg]
        public IActionResult Messages(string message1, string message2 = "None") {
            return View("Message", $"{message1}, {message2}");
        }
        public override void OnActionExecuting(ActionExecutingContext context) {
            if (context.ActionArguments.ContainsKey("message1")) {
                context.ActionArguments["message1"] = "New message";
            }
        }
    }
}
```

**清单 30-24：** 在 `Controllers` 文件夹的 `HomeController.cs` 文件中使用操作筛选器方法

`Home` 控制器重写了 `Controller` 的 `OnActionExecuting` 方法实现，并使用它来修改将传递给执行方法的参数。重启 ASP.NET Core 并请求 `https://localhost:44350/home/messages?message1=hello&message2=world`，您将看到图 30-8 中所示的响应。

## 使用操作筛选器

重启 ASP.NET Core 并请求 `https://localhost:44350/home/messages?message1=hello&message2=world`。模型绑定过程将从查询字符串中为操作方法定义的参数定位值。然后，操作筛选器会修改其中一个值，生成如图 30-8 所示的响应。

![图 30-8](img/338050_9_En_30_Fig8_HTML.png)

**图 30-8：** 使用操作筛选器

```csharp
return View("Message", $"{message1}, {message2}");
```

**清单 30-22：** 在 `Controllers` 文件夹的 `HomeController.cs` 文件中应用筛选器

# 页面筛选器生命周期方法

`OnPageHandlerSelected` 方法在 ASP.NET Core 选定页面处理程序方法之后、模型绑定执行之前被调用，这意味着处理程序方法的参数尚未确定。该方法通过 `PageHandlerSelectedContext` 类接收上下文，该类除了定义 `FilterContext` 类中的属性外，还定义了表 30-10 中所示的属性。此方法不能用于短路管道，但可以更改将要接收请求的处理程序方法。

表 30-10 `PageHandlerSelectedContext` 属性

| 名称 | 描述 |
| --- | --- |
| `ActionDescriptor` | 此属性返回 Razor Page 的描述。 |
| `HandlerMethod` | 此属性返回一个 `HandlerMethodDescriptor` 对象，描述选定的处理程序方法。 |
| `HandlerInstance` | 此属性返回将处理请求的 Razor Page 实例。 |

`OnPageHandlerExecuting` 方法在模型绑定过程完成之后、页面处理程序方法被调用之前被调用。该方法通过 `PageHandlerExecutingContext` 类接收上下文，该类除了定义 `PageHandlerSelectedContext` 类中的属性外，还定义了表 30-11 中所示的属性。

表 30-11 `PageHandlerExecutingContext` 属性

| 名称 | 描述 |
| --- | --- |
| `HandlerArguments` | 此属性返回一个字典，包含按名称索引的页面处理程序参数。 |
| `Result` | 筛选器可以通过将 `IActionResult` 对象赋值给此属性来短路管道。 |

`OnPageHandlerExecuted` 方法在页面处理程序方法被调用之后、操作结果被处理以创建响应之前被调用。该方法通过 `PageHandlerExecutedContext` 类接收上下文，该类除了定义 `PageHandlerExecutingContext` 属性外，还定义了表 30-12 中所示的属性。

表 30-12 `PageHandlerExecutedContext` 属性

| 名称 | 描述 |
| --- | --- |
| `Canceled` | 如果另一个筛选器短路了筛选器管道，此属性返回 `true`。 |
| `Exception` | 如果页面处理程序方法抛出了异常，此属性返回该异常。 |
| `ExceptionHandled` | 此属性设置为 `true` 表示页面处理程序抛出的异常已被筛选器处理。 |
| `Result` | 此属性返回将用于为客户端创建响应的操作结果。 |

异步页面筛选器通过实现 `IAsyncPageFilter` 接口来创建，该接口定义如下：

```csharp
namespace Microsoft.AspNetCore.Mvc.Filters {

public interface IAsyncPageFilter : IFilterMetadata {

Task OnPageHandlerSelectionAsync(PageHandlerSelectedContext context);

Task OnPageHandlerExecutionAsync(PageHandlerExecutingContext context,

PageHandlerExecutionDelegate next);

}

}
```

`OnPageHandlerSelectionAsync` 在处理程序方法被选定后调用，等同于同步的 `OnPageHandlerSelected` 方法。`OnPageHandlerExecutionAsync` 接收一个 `PageHandlerExecutingContext` 对象，使其能够短路管道，并接收一个委托，该委托被调用来传递请求。该委托生成一个 `PageHandlerExecutedContext` 对象，可用于检查或更改处理程序方法生成的操作结果。

## 创建页面筛选器

要创建页面筛选器，请在 `Filters` 文件夹中添加一个名为 `ChangePageArgs.cs` 的类文件，并使用它来定义清单 30-25 中所示的类。

```csharp
using Microsoft.AspNetCore.Mvc.Filters;

namespace WebApp.Filters {

public class ChangePageArgs : Attribute, IPageFilter {

public void OnPageHandlerSelected(PageHandlerSelectedContext context) {

// 不执行任何操作

}

public void OnPageHandlerExecuting(PageHandlerExecutingContext context) {

if (context.HandlerArguments.ContainsKey("message1")) {

context.HandlerArguments["message1"] = "New message";

}

}

public void OnPageHandlerExecuted(PageHandlerExecutedContext context) {

// 不执行任何操作

}

}

}
```

清单 30-25 中的页面筛选器执行的任务与我在上一节中创建的操作筛选器相同。在清单 30-26 中，我修改了 `Message` Razor Page 以定义一个处理程序方法，并应用了页面筛选器。页面筛选器可以应用于单个处理程序方法，或者像清单中那样应用于页面模型类，在这种情况下，筛选器将用于所有处理程序方法。（我还在清单 30-26 中禁用了 `SimpleCache` 筛选器。资源筛选器可以与页面筛选器一起工作。我禁用了此筛选器，因为缓存响应会使某些示例更难理解。）

```razor
@page "/pages/message"
@model MessageModel
@using Microsoft.AspNetCore.Mvc.RazorPages
@using WebApp.Filters

@if (Model.Message is string) {
    @Model.Message
} else if (Model.Message is IDictionary) {
    var dict = Model.Message as IDictionary;
    <table>
        <tr><th>名称</th><th>值</th></tr>
        @foreach (var kvp in dict ?? new Dictionary<string, string>()) {
            <tr><td>@kvp.Key</td><td>@kvp.Value</td></tr>
        }
    </table>
}

@functions {
    [RequireHttps]
    //[SimpleCache]
    [ChangePageArgs]
    public class MessageModel : PageModel {
        public object Message { get; set; } =
            $"{DateTime.Now.ToLongTimeString()}: This is the Message Razor Page";

        public void OnGet(string message1, string message2) {
            Message = $"{message1}, {message2}";
        }
    }
}
```

重启 ASP.NET Core 并请求 `https://localhost:44350/pages/message?message1=hello&message2=world`。页面筛选器将替换 `OnGet` 处理程序方法的 `message1` 参数的值，从而产生如图 30-9 所示的响应。

![img/338050_9_En_30_Fig9_HTML.png](img/338050_9_En_30_Fig9_HTML.png)

图 30-9 使用页面筛选器

## 使用页面模型筛选器方法

用作页面模型类基类的 `PageModel` 类实现了 `IPageFilter` 和 `IAsyncPageFilter` 接口，这意味着你可以直接将筛选器功能添加到页面模型中，如清单 30-27 所示。

```razor
@page "/pages/message"
@model MessageModel
@using Microsoft.AspNetCore.Mvc.RazorPages
@using WebApp.Filters
@using Microsoft.AspNetCore.Mvc.Filters

@if (Model.Message is string) {
    @Model.Message
} else if (Model.Message is IDictionary) {
    var dict = Model.Message as IDictionary;
    <table>
        <tr><th>名称</th><th>值</th></tr>
        @foreach (var kvp in dict ?? new Dictionary<string, string>()) {
            <tr><td>@kvp.Key</td><td>@kvp.Value</td></tr>
        }
    </table>
}
```

@kvp.Key@kvp.Value

}

}

@functions {

[RequireHttps]

//[SimpleCache]

//[ChangePageArgs]

public class MessageModel : PageModel {

public object Message { get; set; } =

$"{DateTime.Now.ToLongTimeString()}: This is the Message Razor Page";

public void OnGet(string message1, string message2) {

Message = $"{message1}, {message2}";

}

public override void OnPageHandlerExecuting(

PageHandlerExecutingContext context) {

if (context.HandlerArguments.ContainsKey("message1")) {

context.HandlerArguments["message1"] = "New message";

}

}

}

}

```

请求`https://localhost:44350/pages/message?message1=hello&message2=world`。  
页面模型类在清单 30-27 中实现的方法将产生与图 30-9 相同的结果。

## 理解结果过滤器

结果过滤器在操作结果用于生成响应之前和之后执行，允许在端点处理完响应后对其进行修改。以下是`IResultFilter`接口的定义：

```
namespace Microsoft.AspNetCore.Mvc.Filters {

public interface IResultFilter : IFilterMetadata {

void OnResultExecuting(ResultExecutingContext context);

void OnResultExecuted(ResultExecutedContext context);

}

}
```

`OnResultExecuting`方法在端点生成操作结果后被调用。该方法通过`ResultExecutingContext`类接收上下文，该类除了继承自`FilterContext`类的属性外，还定义了表 30-13 中描述的属性。

### `表 30-13` `ResultExecutingContext`类属性

| 名称 | 描述 |
| --- | --- |
| `Controller` | 该属性返回包含端点的对象。 |
| `Cancel` | 将此属性设置为`true`将短路结果过滤器管道。 |
| `Result` | 该属性返回端点生成的操作结果。 |

`OnResultExecuted`方法在操作结果执行完毕并为客户端生成响应后被调用。该方法通过`ResultExecutedContext`类接收上下文，该类除了继承自`FilterContext`类的属性外，还定义了表 30-14 中所示的属性。

### `表 30-14` `ResultExecutedContext`类

| 名称 | 描述 |
| --- | --- |
| `Canceled` | 如果另一个过滤器短路了过滤器管道，此属性返回`true`。 |
| `Controller` | 该属性返回包含端点的对象。 |
| `Exception` | 如果页面处理程序方法抛出异常，此属性返回该异常。 |
| `ExceptionHandled` | 将此属性设置为`true`表示页面处理程序抛出的异常已被过滤器处理。 |
| `Result` | 该属性返回将用于为客户端创建响应的操作结果。此属性是只读的。 |

异步结果过滤器实现`IAsyncResultFilter`接口，其定义如下：

```
namespace Microsoft.AspNetCore.Mvc.Filters {

public interface IAsyncResultFilter : IFilterMetadata {

Task OnResultExecutionAsync(ResultExecutingContext context,

ResultExecutionDelegate next);

}

}
```

该接口遵循其他过滤器类型建立的模式。`OnResultExecutionAsync`方法被调用时，会传入一个上下文对象（其`Result`属性可用于更改响应）和一个委托（该委托将沿管道转发响应）。

## 理解始终运行的结果过滤器

实现`IResultFilter`和`IAsyncResultFilter`接口的过滤器仅在请求被端点正常处理时使用。如果另一个过滤器短路了管道或发生异常，则不会使用它们。即使管道被短路，也需要检查或修改响应的过滤器可以实现`IAlwaysRunResultFilter`或`IAsyncAlwaysRunResultFilter`接口。这些接口派生自`IResultFilter`和`IAsyncResultFilter`，但未定义新功能。相反，ASP.NET Core 会检测始终运行接口并始终应用这些过滤器。

## 创建结果过滤器

在`Filters`文件夹中添加一个名为`ResultDiagnosticsAttribute.cs`的类文件，并使用它来定义清单 30-28 中所示的过滤器。

```
using Microsoft.AspNetCore.Mvc;

using Microsoft.AspNetCore.Mvc.Filters;

using Microsoft.AspNetCore.Mvc.ModelBinding;

using Microsoft.AspNetCore.Mvc.RazorPages;

using Microsoft.AspNetCore.Mvc.ViewFeatures;

namespace WebApp.Filters {

public class ResultDiagnosticsAttribute : Attribute, IAsyncResultFilter {

public async Task OnResultExecutionAsync(

ResultExecutingContext context, ResultExecutionDelegate next) {

if (context.HttpContext.Request.Query.ContainsKey("diag")) {

Dictionary diagData =

new Dictionary {

{"Result type", context.Result.GetType().Name }

};

if (context.Result is ViewResult vr) {

diagData["View Name"] = vr.ViewName;

diagData["Model Type"] = vr.ViewData?.Model?.GetType().Name;

diagData["Model Data"] = vr.ViewData?.Model?.ToString();

} else if (context.Result is PageResult pr) {

diagData["Model Type"] = pr.Model.GetType().Name;

diagData["Model Data"] = pr.ViewData?.Model?.ToString();

}

context.Result = new ViewResult() {

ViewName = "/Views/Shared/Message.cshtml",

ViewData = new ViewDataDictionary(

new EmptyModelMetadataProvider(),

new ModelStateDictionary()) {

Model = diagData

}

};

}

await next();

}

}

}
```

`清单 30-28` `Filters`文件夹中`ResultDiagnosticsAttribute.cs`文件的内容

此过滤器检查请求是否包含名为`diag`的查询字符串参数。如果包含，则过滤器创建一个显示诊断信息的结果，而不是端点生成的输出。清单 30-28 中的过滤器将适用于`Home`控制器或`Message`Razor Page 定义的操作。清单 30-29 将结果过滤器应用于`Home`控制器。

> **提示**  
> 请注意，在清单 30-28 中创建操作结果时，我为视图使用了完全限定名称。这避免了应用于 Razor Pages 的过滤器出现问题，因为 ASP.NET Core 会尝试将新结果作为 Razor Page 执行，并抛出关于模型类型的异常。

```
using Microsoft.AspNetCore.Mvc;

using WebApp.Filters;
```

# 使用属性基类实现结果过滤器

```csharp
using Microsoft.AspNetCore.Mvc.Filters;

namespace WebApp.Controllers {

    [HttpsOnly]

    [ResultDiagnostics]

    public class HomeController : Controller {

        public IActionResult Index() {

            return View("Message",

                "This is the Index action on the Home controller");

        }

        public IActionResult Secure() {

            return View("Message",

                "This is the Secure action on the Home controller");

        }

        //[ChangeArg]

        public IActionResult Messages(string message1, string message2 = "None") {

            return View("Message", $"{message1}, {message2}");

        }

        public override void OnActionExecuting(ActionExecutingContext context) {

            if (context.ActionArguments.ContainsKey("message1")) {

                context.ActionArguments["message1"] = "New message";

            }

        }

    }

}
```

**清单 30-29** 在`Controllers`文件夹的`HomeController.cs`文件中应用结果过滤器

重启 ASP.NET Core 并请求`https://localhost:44350/?diag`。查询字符串参数将被过滤器检测到，并生成图 30-10 中所示的诊断信息。

![图 30-10](img/338050_9_En_30_Fig10_HTML.png)

**图 30-10** 使用结果过滤器

`ResultFilterAttribute`类派生自`Attribute`并实现了`IResultFilter`和`IAsyncResultFilter`接口，可用作结果过滤器的基类，如清单 30-30 所示。始终运行接口没有对应的属性基类。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using Microsoft.AspNetCore.Mvc.RazorPages;
using Microsoft.AspNetCore.Mvc.ViewFeatures;

namespace WebApp.Filters {

    public class ResultDiagnosticsAttribute : ResultFilterAttribute {

        public override async Task OnResultExecutionAsync(

            ResultExecutingContext context, ResultExecutionDelegate next) {

            if (context.HttpContext.Request.Query.ContainsKey("diag")) {

                Dictionary<string, object> diagData =

                    new Dictionary<string, object> {

                        {"Result type", context.Result.GetType().Name }

                    };

                if (context.Result is ViewResult vr) {

                    diagData["View Name"] = vr.ViewName;

                    diagData["Model Type"] = vr.ViewData?.Model?.GetType().Name;

                    diagData["Model Data"] = vr.ViewData?.Model?.ToString();

                } else if (context.Result is PageResult pr) {

                    diagData["Model Type"] = pr.Model.GetType().Name;

                    diagData["Model Data"] = pr.ViewData?.Model?.ToString();

                }

                context.Result = new ViewResult() {

                    ViewName = "/Views/Shared/Message.cshtml",

                    ViewData = new ViewDataDictionary(

                        new EmptyModelMetadataProvider(),

                        new ModelStateDictionary()) {

                        Model = diagData

                    }

                };

            }

            await next();

        }

    }

}
```

清单 30-30 在 `Filters` 文件夹的 `ResultDiagnosticsAttribute.cs` 文件中使用特性基类

重启 ASP.NET Core 并请求 `https://localhost:44350/?diag`。该筛选器将产生如图 30-10 所示的输出。

## 理解异常筛选器

异常筛选器允许你响应异常，而无需在每个操作方法中编写 `try...catch` 块。异常筛选器可以应用于控制器类、操作方法、页面模型类或处理程序方法。当端点或已应用于端点的操作、页面和结果筛选器未处理异常时，将调用它们。（操作、页面和结果筛选器可以通过将其上下文对象的 `ExceptionHandled` 属性设置为 `true` 来处理未处理的异常。）异常筛选器实现 `IExceptionFilter` 接口，该接口定义如下：

```csharp
namespace Microsoft.AspNetCore.Mvc.Filters {

    public interface IExceptionFilter : IFilterMetadata {

        void OnException(ExceptionContext context);

    }

}
```

如果遇到未处理的异常，则会调用 `OnException` 方法。`IAsyncExceptionFilter` 接口可用于创建异步异常筛选器。以下是异步接口的定义：

```csharp
using System.Threading.Tasks;

namespace Microsoft.AspNetCore.Mvc.Filters {

    public interface IAsyncExceptionFilter : IFilterMetadata {

        Task OnExceptionAsync(ExceptionContext context);

    }

}
```

`OnExceptionAsync` 方法是 `IExceptionFilter` 接口中 `OnException` 方法的异步对应方法，并在存在未处理的异常时调用。对于这两个接口，上下文数据通过 `ExceptionContext` 类提供，该类派生自 `FilterContext` 并定义了表 30-15 中所示的附加属性。

**表 30-15** `ExceptionContext` 属性

| 名称 | 描述 |
| --- | --- |
| `Exception` | 此属性包含抛出的任何 `Exception`。 |
| `ExceptionHandled` | 此 `bool` 属性用于指示异常是否已被处理。 |
| `Result` | 此属性设置将用于生成响应的 `IActionResult`。 |

## 创建异常筛选器

可以通过实现其中一个筛选器接口或从 `ExceptionFilterAttribute` 类派生来创建异常筛选器，`ExceptionFilterAttribute` 类派生自 `Attribute` 并同时实现 `IExceptionFilter` 和 `IAsyncException` 筛选器。异常筛选器最常见的用途是为特定异常类型呈现自定义错误页面，以向用户提供比标准错误处理功能更有用的信息。

要创建异常筛选器，请在 `Filters` 文件夹中添加一个名为 `RangeExceptionAttribute.cs` 的类文件，其中包含清单 30-31 中所示的代码。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using Microsoft.AspNetCore.Mvc.ViewFeatures;

namespace WebApp.Filters {
```

# 异常筛选器

```csharp
public class RangeExceptionAttribute : ExceptionFilterAttribute {

    public override void OnException(ExceptionContext context) {

        if (context.Exception is ArgumentOutOfRangeException) {

            context.Result = new ViewResult() {

                ViewName = "/Views/Shared/Message.cshtml",

                ViewData = new ViewDataDictionary(

                    new EmptyModelMetadataProvider(),

                    new ModelStateDictionary()) {

                    Model = @"应用程序接收到的数据无法处理"

                }

            };

        }

    }

}
```

`清单 30-31` `Filters` 文件夹中 `RangeExceptionAttribute.cs` 文件的内容

此筛选器使用 `ExceptionContext` 对象获取未处理异常的类型，如果类型是 `ArgumentOutOfRangeException`，则创建一个向用户显示消息的操作结果。`清单 30-32` 向 `Home` 控制器添加了一个操作方法，我已对其应用了异常筛选器。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Filters;
using Microsoft.AspNetCore.Mvc.Filters;

namespace WebApp.Controllers {

    [HttpsOnly]
    [ResultDiagnostics]
    public class HomeController : Controller {

        public IActionResult Index() {
            return View("Message",
                "这是 Home 控制器上的 Index 操作");
        }

        public IActionResult Secure() {
            return View("Message",
                "这是 Home 控制器上的 Secure 操作");
        }

        //[ChangeArg]
        public IActionResult Messages(string message1, string message2 = "None") {
            return View("Message", $"{message1}, {message2}");
        }

        public override void OnActionExecuting(ActionExecutingContext context) {
            if (context.ActionArguments.ContainsKey("message1")) {
                context.ActionArguments["message1"] = "新消息";
            }
        }

        [RangeException]
        public ViewResult GenerateException(int? id) {
            if (id == null) {
                throw new ArgumentNullException(nameof(id));
            } else if (id > 10) {
                throw new ArgumentOutOfRangeException(nameof(id));
            } else {
                return View("Message", $"值为 {id}");
            }
        }
    }
}
```

`清单 30-32` 在 `Controllers` 文件夹的 `HomeController.cs` 文件中应用异常筛选器

`GenerateException` 操作方法依赖默认路由模式从请求 URL 接收可为 null 的 `int` 值。如果没有匹配的 URL 段，该方法会抛出 `ArgumentNullException`；如果其值大于 50，则抛出 `ArgumentOutOfRangeException`。如果存在值且在范围内，则该方法返回一个 `ViewResult`。

重启 ASP.NET Core 并请求 `https://localhost:44350/Home/GenerateException/100`。最后一个段将超出操作方法预期的范围，这将抛出由筛选器处理的异常类型，产生如图 30-11 所示的结果。如果你请求 `/Home/GenerateException`，则操作方法抛出的异常将不会被筛选器处理，并将使用默认的错误处理。

![图 30-11](img/338050_9_En_30_Fig11_HTML.png)

`图 30-11` 使用异常筛选器

## 管理筛选器生命周期

默认情况下，ASP.NET Core 管理其创建的筛选器对象，并将在后续请求中重用它们。这并非总是期望的行为，在接下来的部分中，我将描述控制筛选器创建方式的不同方法。要创建一个将显示生命周期的筛选器，请在 `Filters` 文件夹中添加一个名为 `GuidResponseAttribute.cs` 的类文件，并使用它来定义 `清单 30-33` 中所示的筛选器。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using Microsoft.AspNetCore.Mvc.ViewFeatures;

namespace WebApp.Filters {

    [AttributeUsage(AttributeTargets.Method | AttributeTargets.Class,
        AllowMultiple = true)]
    public class GuidResponseAttribute : Attribute, IAsyncAlwaysRunResultFilter {

        private int counter = 0;
        private string guid = Guid.NewGuid().ToString();

        public async Task OnResultExecutionAsync(ResultExecutingContext context,
            ResultExecutionDelegate next) {

            Dictionary<string, object> resultData;

            if (context.Result is ViewResult vr
                && vr.ViewData.Model is Dictionary<string, object> data) {
                resultData = data;
            } else {
                resultData = new Dictionary<string, object>();
                context.Result = new ViewResult() {
                    ViewName = "/Views/Shared/Message.cshtml",
                    ViewData = new ViewDataDictionary(
                        new EmptyModelMetadataProvider(),
                        new ModelStateDictionary()) {
                        Model = resultData
                    }
                };
            }

            while (resultData.ContainsKey($"Counter_{counter}")) {
                counter++;
            }

            resultData[$"Counter_{counter}"] = guid;

            await next();
        }
    }
}
```

`清单 30-33` `Filters` 文件夹中 `GuidResponseAttribute.cs` 文件的内容

此结果过滤器会将端点生成的操作结果替换为渲染 `Message` 视图并显示唯一 GUID 值的结果。该过滤器配置为可多次应用于同一目标，并且如果管道中较早的过滤器已创建了合适的结果，则会添加一条新消息。`清单 30-34` 将过滤器两次应用于 `Home` 控制器。（为简洁起见，我还删除了除一个操作方法之外的所有方法。）

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Filters;

namespace WebApp.Controllers {

    [HttpsOnly]
    [ResultDiagnostics]
    [GuidResponse]
    [GuidResponse]
    public class HomeController : Controller {

        public IActionResult Index() {
            return View("Message",
                "This is the Index action on the Home controller");
        }
    }
}
```

# 清单 30-34 `Controllers` 文件夹中 `HomeController.cs` 文件内应用过滤器

为了确认过滤器被重用，请重启 ASP.NET Core 并请求 `https://localhost:44350/?diag`。响应将包含来自两个 `GuidResponse` 过滤器属性的 GUID 值。已创建两个过滤器实例来处理该请求。重新加载浏览器，您将看到相同的 GUID 值，这表明为处理第一个请求而创建的过滤器对象已被重用（图 30-12）。

![图 30-12](img/338050_9_En_30_Fig12_HTML.png)

**图 30-12** 演示过滤器重用

## 创建过滤器工厂

过滤器可以实现 `IFilterFactory` 接口，负责创建过滤器实例并指定这些实例是否可重用。`IFilterFactory` 接口定义了表 30-16 中描述的成员。

**表 30-16** `IFilterFactory` 成员

| 名称 | 描述 |
| --- | --- |
| `IsReusable` | 此 `bool` 属性指示过滤器的实例是否可重用。 |
| `CreateInstance(serviceProvider)` | 调用此方法以创建过滤器的新实例，并提供一个 `IServiceProvider` 对象。 |

清单 30-35 实现了 `IFilterFactory` 接口，并对 `IsReusable` 属性返回 `false`，从而防止过滤器被重用。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using Microsoft.AspNetCore.Mvc.ViewFeatures;

namespace WebApp.Filters {
    [AttributeUsage(AttributeTargets.Method | AttributeTargets.Class,
        AllowMultiple = true)]
    public class GuidResponseAttribute : Attribute,
        IAsyncAlwaysRunResultFilter, IFilterFactory {
        private int counter = 0;
        private string guid = Guid.NewGuid().ToString();
        public bool IsReusable => false;
        public IFilterMetadata CreateInstance(IServiceProvider serviceProvider) {
            return ActivatorUtilities
                .GetServiceOrCreateInstance(serviceProvider);
        }
        public async Task OnResultExecutionAsync(ResultExecutingContext context,
            ResultExecutionDelegate next) {
            Dictionary<string, object> resultData;
            if (context.Result is ViewResult vr
                && vr.ViewData.Model is Dictionary<string, object> data) {
                resultData = data;
            } else {
                resultData = new Dictionary<string, object>();
                context.Result = new ViewResult() {
                    ViewName = "/Views/Shared/Message.cshtml",
                    ViewData = new ViewDataDictionary(
                        new EmptyModelMetadataProvider(),
                        new ModelStateDictionary()) {
                        Model = resultData
                    }
                };
            }
            while (resultData.ContainsKey($"Counter_{counter}")) {
                counter++;
            }
            resultData[$"Counter_{counter}"] = guid;
            await next();
        }
    }
}
```

**清单 30-35** `Filters` 文件夹中 `GuidResponseAttribute.cs` 文件内实现接口

我使用 `ActivatorUtilities` 类（位于 `Microsoft.Extensions.DependencyInjection` 命名空间中）定义的 `GetServiceOrCreateInstance` 方法创建新的过滤器对象。虽然您可以使用 `new` 关键字创建过滤器，但此方法将解析通过过滤器构造函数声明的任何服务依赖项。

要查看实现 `IFilterFactory` 接口的效果，请重启 ASP.NET Core 并请求 `https://localhost:44350/?diag`。重新加载浏览器，每次处理请求时，都会创建新的过滤器，并显示新的 GUID，如图 30-13 所示。

![图 30-13](img/338050_9_En_30_Fig13_HTML.png)

**图 30-13** 防止过滤器重用

## 使用依赖注入作用域管理过滤器生命周期

过滤器可以注册为服务，从而通过依赖注入控制其生命周期，我在第 14 章中对此进行了描述。清单 30-36 将 `GuidResponse` 过滤器注册为作用域服务。

```csharp
using Microsoft.EntityFrameworkCore;
using WebApp.Models;
using WebApp.Filters;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDbContext<ProductDbContext>(opts => {
    opts.UseSqlServer(builder.Configuration[
        "ConnectionStrings:ProductConnection"]);
    opts.EnableSensitiveDataLogging(true);
});
builder.Services.AddControllersWithViews();
builder.Services.AddRazorPages();
builder.Services.AddScoped<GuidResponseAttribute>();

var app = builder.Build();
app.UseStaticFiles();
app.MapDefaultControllerRoute();
app.MapRazorPages();

var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService<ProductDbContext>();
SeedData.SeedDatabase(context);

app.Run();
```

**清单 30-36** `WebApp` 文件夹中 `Program.cs` 文件内创建过滤器服务

默认情况下，ASP.NET Core 为每个请求创建一个作用域，这意味着每个请求将创建一个过滤器实例。要查看效果，请重启 ASP.NET Core 并请求 `https://localhost:44350/?diag`。应用于 `Home` 控制器的两个属性都使用同一个过滤器实例进行处理，这意味着响应中的两个 GUID 相同。重新加载浏览器；将创建一个新的作用域，并使用一个新的过滤器对象，如图 30-14 所示。

![图 30-14](img/338050_9_En_30_Fig14_HTML.png)

**图 30-14** 使用依赖注入管理过滤器

### 不使用 `IFilterFactory` 接口将过滤器作为服务使用

在此示例中，生命周期变更立即生效，因为我在实现 `IFilterFactory` 接口时使用了 `ActivatorUtilities.GetServiceOrCreateInstance` 方法来创建筛选器对象。该方法会在调用构造函数前检查请求类型是否有可用的服务。如果你希望将筛选器作为服务使用，但又不想实现 `IFilterFactory` 和 `ActivatorUtilities`，可以通过 `ServiceFilter` 属性来应用筛选器，如下所示：

```csharp
...
[ServiceFilter(typeof(GuidResponseAttribute))]
...
```

ASP.NET Core 将从服务中创建筛选器对象，并将其应用于请求。以这种方式应用的筛选器不必派生自 `Attribute` 类。

## 创建全局筛选器

全局筛选器会应用于 ASP.NET Core 处理的每个请求，这意味着它们无需单独应用于每个控制器或 Razor 页面。任何筛选器都可以用作全局筛选器；不过，操作筛选器仅会应用于终结点为操作方法时的请求，而页面筛选器仅会应用于终结点为 Razor 页面时的请求。

全局筛选器通过 `Program.cs` 文件中的选项模式进行设置，如清单 30-37 所示。

```csharp
using Microsoft.EntityFrameworkCore;
using WebApp.Models;
using WebApp.Filters;
using Microsoft.AspNetCore.Mvc;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext(opts => {
    opts.UseSqlServer(builder.Configuration[
        "ConnectionStrings:ProductConnection"]);
    opts.EnableSensitiveDataLogging(true);
});

builder.Services.AddControllersWithViews();
builder.Services.AddRazorPages();
builder.Services.AddScoped<HttpsOnly>();
builder.Services.Configure<MvcOptions>(opts =>
    opts.Filters.Add<HttpsOnly>());

var app = builder.Build();

app.UseStaticFiles();
app.MapDefaultControllerRoute();
app.MapRazorPages();

var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService<ProductDbContext>();
SeedData.SeedDatabase(context);

app.Run();
```

清单 30-37 在 WebApp 文件夹的 `Program.cs` 文件中创建全局筛选器

`MvcOptions.Filters` 属性返回一个集合，通过 `Add<T>` 方法或针对同时也是服务的筛选器使用 `AddService<T>` 方法，将筛选器添加到该集合中即可全局应用。此外，还有一个不带泛型类型参数的 `Add` 方法，可用于将特定对象注册为全局筛选器。清单 30-37 中的语句注册了本章前面创建的 `HttpsOnly` 筛选器，这意味着它不再需要直接应用于单个控制器或 Razor 页面，因此清单 30-38 从 `Home` 控制器中移除了该筛选器。

`注意`

请注意，我在清单 30-38 中禁用了 `GuidResponse` 筛选器。这是一个始终运行的结果筛选器，它会替换全局筛选器生成的结果。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Filters;

namespace WebApp.Controllers {
    //[HttpsOnly]
    [ResultDiagnostics]
    //[GuidResponse]
    //[GuidResponse]
    public class HomeController : Controller {
        public IActionResult Index() {
            return View("Message",
                "This is the Index action on the Home controller");
        }
    }
}
```

清单 30-38 在 Controllers 文件夹的 `HomeController.cs` 文件中移除筛选器

重启 ASP.NET Core 并请求 `http://localhost:5000`，确认即使不再使用该特性修饰控制器，仅 HTTPS 策略仍在生效。全局授权筛选器会短路筛选器管道，并生成如图 30-15 所示的响应。

![](img/338050_9_En_30_Fig15_HTML.jpg)

图 30-15 使用全局筛选器

## 理解并更改筛选器顺序

筛选器按特定顺序运行：授权、资源、操作或页面，然后是结果。但如果存在多个同类型的筛选器，则它们的应用顺序由筛选器应用的作用域决定。

为了演示其工作原理，在 `Filters` 文件夹中添加一个名为 `MessageAttribute.cs` 的类文件，并使用它定义清单 30-39 所示的筛选器。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using Microsoft.AspNetCore.Mvc.ViewFeatures;

namespace WebApp.Filters {
    [AttributeUsage(AttributeTargets.Method | AttributeTargets.Class,
        AllowMultiple = true)]
    public class MessageAttribute : Attribute, IAsyncAlwaysRunResultFilter {
        private int counter = 0;
        private string msg;
        public MessageAttribute(string message) => msg = message;
        public async Task OnResultExecutionAsync(ResultExecutingContext context,
            ResultExecutionDelegate next) {
            Dictionary<string, object> resultData;
            if (context.Result is ViewResult vr
                && vr.ViewData.Model is Dictionary<string, object> data) {
                resultData = data;
            } else {
                resultData = new Dictionary<string, object>();
                context.Result = new ViewResult() {
                    ViewName = "/Views/Shared/Message.cshtml",
                    ViewData = new ViewDataDictionary(
                        new EmptyModelMetadataProvider(),
                        new ModelStateDictionary()) {
                        Model = resultData
                    }
                };
            }
            while (resultData.ContainsKey($"Message_{counter}")) {
                counter++;
            }
            resultData[$"Message_{counter}"] = msg;
            await next();
        }
    }
}
```

清单 30-39 `Filters` 文件夹中 `MessageAttribute.cs` 文件的内容

此结果筛选器使用了前面示例中展示的技术来替换终结点生成的结果，并允许多个筛选器构建一系列将显示给用户的消息。清单 30-40 将 `Message` 筛选器的多个实例应用于 `Home` 控制器。

```csharp
using Microsoft.AspNetCore.Mvc;
using WebApp.Filters;

namespace WebApp.Controllers {
    [Message("This is the controller-scoped filter")]
    public class HomeController : Controller {
        [Message("This is the first action-scoped filter")]
        [Message("This is the second action-scoped filter")]
        public IActionResult Index() {
            return View("Message",
                "This is the Index action on the Home controller");
        }
    }
}
```

清单 30-40 在 Controllers 文件夹的 `HomeController.cs` 文件中应用筛选器

清单 30-41 全局注册了 `Message` 筛选器。

```csharp
using Microsoft.EntityFrameworkCore;
using WebApp.Models;
using WebApp.Filters;
using Microsoft.AspNetCore.Mvc;
```

var builder = `WebApplication.CreateBuilder(args)`;

`builder.Services.AddDbContext`(opts => {

    opts.UseSqlServer(`builder.Configuration`[

        "ConnectionStrings:ProductConnection"]);

    opts.EnableSensitiveDataLogging(true);

});

`builder.Services.AddControllersWithViews`();

`builder.Services.AddRazorPages`();

`builder.Services.AddScoped`();

`builder.Services.Configure`(opts => {

    opts.Filters.Add();

    opts.Filters.Add(new `MessageAttribute`("This is the globally-scoped filter"));

});

var app = `builder.Build`();

`app.UseStaticFiles`();

`app.MapDefaultControllerRoute`();

`app.MapRazorPages`();

var context = `app.Services.CreateScope`().ServiceProvider

    .GetRequiredService();

`SeedData.SeedDatabase`(context);

`app.Run`();

清单 30-41

在 WebApp 文件夹的 Program.cs 文件中创建全局筛选器

现在有四个相同的筛选器实例。要查看它们的应用顺序，请重启 ASP.NET Core 并请求 `https://localhost:44350`，这将产生如图 30-16 所示的响应。

![](img/338050_9_En_30_Fig16_HTML.png)

图 30-16
在不同作用域中应用相同的筛选器

默认情况下，ASP.NET Core 先运行全局筛选器，然后是应用于控制器或页面模型类的筛选器，最后是应用于操作方法或处理程序方法的筛选器。

## 更改筛选器顺序

通过实现 `IOrderedFilter` 接口可以改变默认顺序，ASP.NET Core 在确定过滤器执行顺序时会查找该接口。以下是该接口的定义：

```csharp
namespace Microsoft.AspNetCore.Mvc.Filters {

    public interface IOrderedFilter : IFilterMetadata {

        int Order { get; }

    }

}
```

`Order` 属性返回一个 `int` 值，`Order` 值较低的过滤器会先于 `Order` 值较高的过滤器执行。在清单 30-42 中，我在 `Message` 过滤器中实现了该接口，并定义了一个构造函数参数，用于在应用过滤器时指定 `Order` 属性的值。

```csharp
using Microsoft.AspNetCore.Mvc;

using Microsoft.AspNetCore.Mvc.Filters;

using Microsoft.AspNetCore.Mvc.ModelBinding;

using Microsoft.AspNetCore.Mvc.ViewFeatures;

namespace WebApp.Filters {

    [AttributeUsage(AttributeTargets.Method | AttributeTargets.Class,

        AllowMultiple = true)]

    public class MessageAttribute : Attribute, IAsyncAlwaysRunResultFilter,

        IOrderedFilter {

        private int counter = 0;

        private string msg;

        public MessageAttribute(string message) => msg = message;

        public int Order { get; set; }

        public async Task OnResultExecutionAsync(ResultExecutingContext context,

            ResultExecutionDelegate next) {

            Dictionary<string, object> resultData;

            if (context.Result is ViewResult vr

                && vr.ViewData.Model is Dictionary<string, object> data) {

                resultData = data;

            } else {

                resultData = new Dictionary<string, object>();

                context.Result = new ViewResult() {

                    ViewName = "/Views/Shared/Message.cshtml",

                    ViewData = new ViewDataDictionary(

                        new EmptyModelMetadataProvider(),

                        new ModelStateDictionary()) {

                        Model = resultData

                    }

                };

            }

            while (resultData.ContainsKey($"Message_{counter}")) {

                counter++;

            }

            resultData[$"Message_{counter}"] = msg;

            await next();

        }

    }

}
```

清单 30-42

在 Filters 文件夹的 MessageAttribute.cs 文件中添加排序支持

在清单 30-43 中，我使用构造函数参数更改了过滤器的应用顺序。

```csharp
using Microsoft.AspNetCore.Mvc;

using WebApp.Filters;

namespace WebApp.Controllers {

    [Message("这是控制器作用域的过滤器", Order = 10)]

    public class HomeController : Controller {

        [Message("这是第一个操作作用域的过滤器", Order = 1)]

        [Message("这是第二个操作作用域的过滤器", Order = -1)]

        public IActionResult Index() {

            return View("Message",

                "这是 Home 控制器上的 Index 操作");

        }

    }

}
```

清单 30-43

在 Controllers 文件夹的 HomeController.cs 文件中设置过滤器顺序

`Order` 值可以为负数，这有助于确保过滤器在具有默认顺序的任何全局过滤器之前执行（尽管你也可以在创建全局过滤器时设置顺序）。重启 ASP.NET Core 并请求 `https://localhost:44350` 以查看新的过滤器顺序，如图 30-17 所示。

![](img/338050_9_En_30_Fig17_HTML.png)

图 30-17
更改过滤器顺序

## 本章小结

在本章中，我介绍了 ASP.NET Core 的过滤器功能，并解释了如何使用它来更改特定端点的请求和结果。我描述了不同类型的过滤器，并演示了如何创建和应用每种过滤器。我还向你展示了如何管理过滤器的生命周期以及控制它们的执行顺序。在下一章中，我将向你展示如何结合本书这部分介绍的功能来创建表单应用程序。

## 31. 创建表单应用程序

前几章重点介绍了处理 HTML 表单某一方面的各个功能，有时很难看出它们如何协同工作以完成常见任务。在本章中，我将逐步介绍创建支持具有创建、读取、更新和删除（CRUD）功能的应用程序的控制器、视图和 Razor Pages 的过程。本章不介绍新功能，目的是演示如何将标签助手、模型绑定和模型验证等功能与 Entity Framework Core 结合使用。

## 本章准备

本章使用第 30 章中的 WebApp 项目。为准备本章，请将 `Controllers` 文件夹中 `HomeController.cs` 文件的内容替换为清单 31-1 所示的内容。

**提示**

你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

```csharp
using Microsoft.AspNetCore.Mvc;

using Microsoft.EntityFrameworkCore;

using WebApp.Models;

namespace WebApp.Controllers {

    [AutoValidateAntiforgeryToken]
```

# 创建 MVC 表单应用程序

在接下来的章节中，我将向你展示如何使用 MVC 控制器和视图执行核心数据操作。在本章后面，我将使用 Razor Pages 创建相同的功能。

## 准备视图模型和视图

我将定义一个用于多种操作的单一表单，并通过其视图模型类进行配置。要创建视图模型类，请在 `Models` 文件夹中添加一个名为 `ProductViewModel.cs` 的类文件，并添加清单 31-7 所示的代码。

```csharp
namespace WebApp.Models {
    public class ProductViewModel {
        public Product Product { get; set; } = new Product();
        public string Action { get; set; } = "Create";
        public bool ReadOnly { get; set; } = false;
        public string Theme { get; set; } = "primary";
        public bool ShowAction { get; set; } = true;
        public IEnumerable<Category> Categories { get; set; }
            = Enumerable.Empty();
```

清单 31-7

在 `Models` 文件夹的 `ProductViewModel.cs` 文件中定义视图模型

```csharp
        public IEnumerable<Supplier> Suppliers { get; set; }
            = Enumerable.Empty();
    }
}
```

清单 31-7（续）

在 `Models` 文件夹的 `ProductViewModel.cs` 文件中定义视图模型

接下来，更新 `HomeController`，如清单 31-8 所示，以支持创建和编辑表单。

```csharp
public class HomeController : Controller {

    private DataContext context;

    private IEnumerable<Category> Categories => context.Categories;

    private IEnumerable<Supplier> Suppliers => context.Suppliers;

    public HomeController(DataContext data) {

        context = data;

    }

    public IActionResult Index() {

        return View(context.Products

            .Include(p => p.Category).Include(p => p.Supplier));

    }

    public IActionResult Create() {

        return View("Edit", new ProductViewModel {

            Product = new Product(),

            Action = "Create",

            Categories = Categories,

            Suppliers = Suppliers

        });

    }

    [HttpPost]

    public async Task<IActionResult> Create(Product product) {

        if (ModelState.IsValid) {

            context.Products.Add(product);

            await context.SaveChangesAsync();

            return RedirectToAction(nameof(Index));

        }

        return View("Edit", new ProductViewModel {

            Product = product,

            Action = "Create",

            Categories = Categories,

            Suppliers = Suppliers

        });

    }

    public async Task<IActionResult> Edit(long id) {

        Product? product = await context.Products.FindAsync(id);

        if (product == null) {

            return RedirectToAction(nameof(Index));

        }

        return View("Edit", new ProductViewModel {

            Product = product,

            Action = "Edit",

            Categories = Categories,

            Suppliers = Suppliers

        });

    }

    [HttpPost]

    public async Task<IActionResult> Edit(Product product) {

        if (ModelState.IsValid) {

            context.Products.Update(product);

            await context.SaveChangesAsync();

            return RedirectToAction(nameof(Index));

        }

        return View("Edit", new ProductViewModel {

            Product = product,

            Action = "Edit",

            Categories = Categories,

            Suppliers = Suppliers

        });

    }

    [HttpPost]

    public async Task<IActionResult> Delete(long id) {

        Product? product = await context.Products.FindAsync(id);

        if (product != null) {

            context.Products.Remove(product);

            await context.SaveChangesAsync();

        }

        return RedirectToAction(nameof(Index));

    }
}
```

清单 31-8

在 `Controllers` 文件夹的 `HomeController.cs` 文件中添加表单操作

现在，创建一个名为 `Edit.cshtml` 的 Razor 视图，如清单 31-9 所示，该视图将用于创建和编辑操作。

```html
@model ProductViewModel

@{ Layout = "_SimpleLayout"; }

<h5 class="bg-@Model.Theme text-white text-center p-2">@Model.Action</h5>

<form asp-action="@Model.Action" method="post">

    <div class="form-group">

        <label asp-for="Product.ProductId"></label>

        <input class="form-control" asp-for="Product.ProductId" readonly />

    </div>

    <div class="form-group">

        <label asp-for="Product.Name"></label>

        <input class="form-control" asp-for="Product.Name" />

    </div>

    <div class="form-group">

        <label asp-for="Product.Price"></label>

        <input class="form-control" asp-for="Product.Price" />

    </div>

    <div class="form-group">

        <label asp-for="Product.CategoryId"></label>

        <select class="form-control" asp-for="Product.CategoryId"

                asp-items="@(new SelectList(Model.Categories, "CategoryId", "Name"))">

            <option value="">Select Category</option>

        </select>

    </div>

    <div class="form-group">

        <label asp-for="Product.SupplierId"></label>

        <select class="form-control" asp-for="Product.SupplierId"

                asp-items="@(new SelectList(Model.Suppliers, "SupplierId", "Name"))">

            <option value="">Select Supplier</option>

        </select>

    </div>

    @if (Model.ShowAction) {

        <button type="submit" class="btn btn-@Model.Theme">@Model.Action</button>

    }

    <a asp-action="Index" class="btn btn-secondary">Cancel</a>

</form>
```

清单 31-9

在 `Views/Home` 文件夹中创建 `Edit.cshtml` 视图

## 删除数据库

打开一个新的 PowerShell 命令提示符，导航到包含 `WebApp.csproj` 文件的文件夹，然后运行清单 31-5 所示的命令来删除数据库。

```
dotnet ef database drop --force
```

清单 31-5 删除数据库

## 运行示例应用程序

使用 PowerShell 命令提示符运行清单 31-6 所示的命令。

```
dotnet run
```

清单 31-6 运行示例应用程序

使用浏览器请求 `http://localhost:5000/controllers`，将显示产品列表，如图 31-1 所示。有一些锚点元素被样式化为按钮，但直到后面我添加创建、编辑和删除对象的功能时，它们才会生效。

![](img/338050_9_En_31_Fig1_HTML.jpg)

图 31-1 运行示例应用程序

## 创建 MVC 表单应用程序

在接下来的章节中，我将向你展示如何使用 MVC 控制器和视图执行核心数据操作。在本章后面，我将使用 Razor Pages 创建相同的功能。

### 准备视图模型和视图

我将定义一个用于多种操作的单一表单，并通过其视图模型类进行配置。要创建视图模型类，请在 `Models` 文件夹中添加一个名为 `ProductViewModel.cs` 的类文件，并添加清单 31-7 所示的代码。

```csharp
namespace WebApp.Models {
    public class ProductViewModel {
        public Product Product { get; set; } = new Product();
        public string Action { get; set; } = "Create";
        public bool ReadOnly { get; set; } = false;
        public string Theme { get; set; } = "primary";
        public bool ShowAction { get; set; } = true;
        public IEnumerable<Category> Categories { get; set; }
            = Enumerable.Empty();
        public IEnumerable<Supplier> Suppliers { get; set; }
            = Enumerable.Empty();
    }
}
```

清单 31-7

在 `Models` 文件夹的 `ProductViewModel.cs` 文件中定义视图模型

接下来，更新 `HomeController`，如清单 31-8 所示，以支持创建和编辑表单。

```csharp
public class HomeController : Controller {

    private DataContext context;

    private IEnumerable<Category> Categories => context.Categories;

    private IEnumerable<Supplier> Suppliers => context.Suppliers;

    public HomeController(DataContext data) {

        context = data;

    }

    public IActionResult Index() {

        return View(context.Products

            .Include(p => p.Category).Include(p => p.Supplier));

    }

    public IActionResult Create() {

        return View("Edit", new ProductViewModel {

            Product = new Product(),

            Action = "Create",

            Categories = Categories,

            Suppliers = Suppliers

        });

    }

    [HttpPost]

    public async Task<IActionResult> Create(Product product) {

        if (ModelState.IsValid) {

            context.Products.Add(product);

            await context.SaveChangesAsync();

            return RedirectToAction(nameof(Index));

        }

        return View("Edit", new ProductViewModel {

            Product = product,

            Action = "Create",

            Categories = Categories,

            Suppliers = Suppliers

        });

    }

    public async Task<IActionResult> Edit(long id) {

        Product? product = await context.Products.FindAsync(id);

        if (product == null) {

            return RedirectToAction(nameof(Index));

        }

        return View("Edit", new ProductViewModel {

            Product = product,

            Action = "Edit",

            Categories = Categories,

            Suppliers = Suppliers

        });

    }

    [HttpPost]

    public async Task<IActionResult> Edit(Product product) {

        if (ModelState.IsValid) {

            context.Products.Update(product);

            await context.SaveChangesAsync();

            return RedirectToAction(nameof(Index));

        }

        return View("Edit", new ProductViewModel {

            Product = product,

            Action = "Edit",

            Categories = Categories,

            Suppliers = Suppliers

        });

    }

    [HttpPost]

    public async Task<IActionResult> Delete(long id) {

        Product? product = await context.Products.FindAsync(id);

        if (product != null) {

            context.Products.Remove(product);

            await context.SaveChangesAsync();

        }

        return RedirectToAction(nameof(Index));

    }
}
```

清单 31-8

在 `Controllers` 文件夹的 `HomeController.cs` 文件中添加表单操作

现在，创建一个名为 `Edit.cshtml` 的 Razor 视图，如清单 31-9 所示，该视图将用于创建和编辑操作。

```html
@model ProductViewModel

@{ Layout = "_SimpleLayout"; }

<h5 class="bg-@Model.Theme text-white text-center p-2">@Model.Action</h5>

<form asp-action="@Model.Action" method="post">

    <div class="form-group">

        <label asp-for="Product.ProductId"></label>

        <input class="form-control" asp-for="Product.ProductId" readonly />

    </div>

    <div class="form-group">

        <label asp-for="Product.Name"></label>

        <input class="form-control" asp-for="Product.Name" />

    </div>

    <div class="form-group">

        <label asp-for="Product.Price"></label>

        <input class="form-control" asp-for="Product.Price" />

    </div>

    <div class="form-group">

        <label asp-for="Product.CategoryId"></label>

        <select class="form-control" asp-for="Product.CategoryId"

                asp-items="@(new SelectList(Model.Categories, "CategoryId", "Name"))">

            <option value="">Select Category</option>

        </select>

    </div>

    <div class="form-group">

        <label asp-for="Product.SupplierId"></label>

        <select class="form-control" asp-for="Product.SupplierId"

                asp-items="@(new SelectList(Model.Suppliers, "SupplierId", "Name"))">

            <option value="">Select Supplier</option>

        </select>

    </div>

    @if (Model.ShowAction) {

        <button type="submit" class="btn btn-@Model.Theme">@Model.Action</button>

    }

    <a asp-action="Index" class="btn btn-secondary">Cancel</a>

</form>
```

清单 31-9

在 `Views/Home` 文件夹中创建 `Edit.cshtml` 视图

## 删除数据库

打开一个新的 PowerShell 命令提示符，导航到包含 `WebApp.csproj` 文件的文件夹，然后运行清单 31-5 所示的命令来删除数据库。

```
dotnet ef database drop --force
```

清单 31-5 删除数据库

## 运行示例应用程序

使用 PowerShell 命令提示符运行清单 31-6 所示的命令。

```
dotnet run
```

清单 31-6 运行示例应用程序

使用浏览器请求 `http://localhost:5000/controllers`，将显示产品列表，如图 31-1 所示。有一些锚点元素被样式化为按钮，但直到后面我添加创建、编辑和删除对象的功能时，它们才会生效。

![](img/338050_9_En_31_Fig1_HTML.jpg)

图 31-1 运行示例应用程序

## 清单 31-7 `Models` 文件夹中 `ProductViewModel.cs` 文件的内容

```csharp
public IEnumerable Suppliers { get; set; }

= Enumerable.Empty();

}

}
```

该类将允许控制器将数据和显示设置传递给其视图。`Product` 属性提供要显示的数据，`Categories` 和 `Suppliers` 属性在需要时提供对 `Category` 和 `Suppliers` 对象的访问。其他属性配置内容向用户呈现的方式：`Action` 属性指定当前任务的操作方法名称，`ReadOnly` 属性指定用户是否可以编辑数据，`Theme` 属性指定内容的 Bootstrap 主题，`ShowAction` 属性用于控制提交表单的按钮的可见性。

要创建允许用户与应用程序数据交互的视图，请在 `Views/Home` 文件夹中添加一个名为 `ProductEditor.cshtml` 的 Razor 视图，其内容如清单 31-8 所示。

## 清单 31-8 `Views/Home` 文件夹中 `ProductEditor.cshtml` 文件的内容

```html
@model ProductViewModel

@{ Layout = "_SimpleLayout"; }

@Model?.Action

Category

Choose a Category

Supplier

Choose a Supplier

@if (Model?.ShowAction == true) {

@Model?.Action

}

Back
```

这个视图看起来可能很复杂，但它只结合了你在前面章节中看到的功能，一旦你看到它的实际效果，就会变得更清晰。该视图的模型是一个 `ProductViewModel` 对象，它既提供显示给用户的数据，也提供关于如何呈现这些数据的一些指导。对于 `Product` 类定义的每个属性，视图都包含一组元素：一个描述属性的 `label` 元素，一个允许编辑值的 `input` 或 `select` 元素，以及一个将显示验证消息的 `span` 元素。每个元素都配置了 `asp-for` 属性，这确保标签助手将为每个属性转换元素。还有 `div` 元素来定义视图结构，所有元素都是 Bootstrap CSS 类的成员，用于设置表单样式。

### 读取数据

最简单的操作是从数据库中读取数据并将其呈现给用户。在大多数应用程序中，这将允许用户查看列表视图中未显示的额外详细信息。应用程序执行的每个任务都需要一组不同的 `ProductViewModel` 属性。为了管理这些组合，请在 `Models` 文件夹中添加一个名为 `ViewModelFactory.cs` 的类文件，其代码如清单 31-9 所示。

## 清单 31-9 `Models` 文件夹中 `ViewModelFactory.cs` 文件的内容

```csharp
namespace WebApp.Models {

public static class ViewModelFactory {

public static ProductViewModel Details(Product p) {

return new ProductViewModel {

Product = p, Action = "Details",

ReadOnly = true, Theme = "info", ShowAction = false,

Categories = p == null || p.Category == null

? Enumerable.Empty()

: new List { p.Category },

Suppliers = p == null || p.Supplier == null

? Enumerable.Empty()

: new List { p.Supplier },

};

}

}

}
```

`Details` 方法生成一个配置为查看对象的 `ProductViewModel` 对象。当用户查看详细信息时，类别和供应商详细信息将是只读的，这意味着我只需要提供当前的类别和供应商信息。

接下来，向 `Home` 控制器添加一个操作方法，该方法使用 `ViewModelFactory.Details` 方法创建一个 `ProductViewModel` 对象，并使用 `ProductEditor` 视图将其显示给用户，如清单 31-10 所示。

## 清单 31-10 在 `Controllers` 文件夹的 `HomeController.cs` 文件中添加操作方法

```csharp
using Microsoft.AspNetCore.Mvc;

using Microsoft.EntityFrameworkCore;

using WebApp.Models;

namespace WebApp.Controllers {

[AutoValidateAntiforgeryToken]

public class HomeController : Controller {

private DataContext context;

private IEnumerable Categories => context.Categories;

private IEnumerable Suppliers => context.Suppliers;

public HomeController(DataContext data) {

context = data;

}

public IActionResult Index() {

return View(context.Products.

Include(p => p.Category).Include(p => p.Supplier));

}

public async Task Details(long id) {

Product? p = await context.Products.

Include(p => p.Category).Include(p => p.Supplier)

.FirstOrDefaultAsync(p => p.ProductId == id) ?? new Product();

ProductViewModel model = ViewModelFactory.Details(p);

return View("ProductEditor", model);

}

}

}
```

该操作方法使用 `id` 参数（将从路由数据中进行模型绑定）来查询数据库，并将 `Product` 对象传递给 `ViewModelFactory.Details` 方法。大多数操作都需要 `Category` 和 `Supplier` 数据，因此我添加了直接访问这些数据的属性。

要测试详情功能，请重启 ASP.NET Core 并请求 `http://localhost:5000/controllers`。点击任意一个“详情”按钮，你将看到所选对象以只读形式呈现，使用的是 `ProductEditor` 视图，如图 31-2 所示。

![img/338050_9_En_31_Fig2_HTML.png](img/338050_9_En_31_Fig2_HTML.png)

图 31-2 查看数据

如果用户导航到一个不对应数据库中任何对象的 URL，例如 `http://localhost:5000/controllers/Home/Details/100`，则会显示一个空表单。

### 创建数据

创建数据依赖于模型绑定从请求中获取表单数据，并依赖于验证来确保数据可以存储到数据库中。第一步是添加一个工厂方法，用于创建数据的视图模型对象，如代码清单 31-11 所示。

```csharp
namespace WebApp.Models {

public static class ViewModelFactory {

public static ProductViewModel Details(Product p) {

return new ProductViewModel {

Product = p, Action = "Details",

ReadOnly = true, Theme = "info", ShowAction = false,

Categories = p == null || p.Category == null

? Enumerable.Empty()

: new List { p.Category },

Suppliers = p == null || p.Supplier == null

? Enumerable.Empty()

: new List { p.Supplier },

};

}

public static ProductViewModel Create(Product product,

IEnumerable categories, IEnumerable suppliers) {

return new ProductViewModel {
```

# 代码清单 31-11 在 Models 文件夹的 ViewModelFactory.cs 文件中添加一个方法

我用于 `ProductViewModel` 属性的默认值是为创建数据而设置的，因此代码清单 31-11 中的 `Create` 方法仅设置了 `Product`、`Categories` 和 `Suppliers` 属性。代码清单 31-12 向 `Home` 控制器添加了用于创建数据的操作方法。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using WebApp.Models;
namespace WebApp.Controllers {
[AutoValidateAntiforgeryToken]
public class HomeController : Controller {
private DataContext context;
private IEnumerable Categories => context.Categories;
private IEnumerable Suppliers => context.Suppliers;
public HomeController(DataContext data) {
context = data;
}
public IActionResult Index() {
return View(context.Products.
Include(p => p.Category).Include(p => p.Supplier));
}
public async Task Details(long id) {
Product? p = await context.Products.
Include(p => p.Category).Include(p => p.Supplier)
.FirstOrDefaultAsync(p => p.ProductId == id) ?? new Product();
ProductViewModel model = ViewModelFactory.Details(p);
return View("ProductEditor", model);
}
public IActionResult Create() {
return View("ProductEditor",
ViewModelFactory.Create(new Product(), Categories, Suppliers));
}
[HttpPost]
public async Task Create([FromForm] Product product) {
if (ModelState.IsValid) {
product.ProductId = default;
product.Category = default;
product.Supplier = default;
context.Products.Add(product);
await context.SaveChangesAsync();
return RedirectToAction(nameof(Index));
}
return View("ProductEditor",
ViewModelFactory.Create(product, Categories, Suppliers));
}
}
}
```

# 代码清单 31-12 在 Controllers 文件夹的 HomeController.cs 文件中添加操作方法

有两个 `Create` 方法，它们通过 `HttpPost` 属性和方法参数进行区分。HTTP GET 请求将由第一个方法处理，该方法选择 `ProductEditor` 视图并为其提供一个 `ProductViewModel` 对象。当用户提交表单时，将由第二个方法接收，该方法依赖模型绑定来接收数据，并依赖模型验证来确保数据有效。

如果数据通过验证，我会通过重置三个属性来准备将对象存储到数据库中，如下所示：

```csharp
...

product.ProductId = default;

product.Category = default;

product.Supplier = default;

...
```

Entity Framework Core 配置数据库的方式是，在存储新数据时，主键由数据库服务器分配。如果你尝试存储一个对象并提供非零的 `ProductId` 值，则会抛出异常。我重置 `Category` 和 `Supplier` 属性是为了防止 Entity Framework Core 在存储对象时尝试处理相关数据。Entity Framework Core 能够处理相关数据，但这可能会产生意外结果。（我将在本章后面的“创建新的相关数据对象”部分向你展示如何创建相关数据。）

请注意，当验证失败时，我会使用参数调用 `View` 方法，如下所示：

```csharp
...

return View("ProductEditor", ViewModelFactory.Create(product, Categories, Suppliers));

...
```

我这样做是因为视图期望的视图模型对象的数据类型与我通过模型绑定从请求中提取的数据类型不同。相反，我创建了一个新的视图模型对象，其中包含了模型绑定的数据，并将其传递给 `View` 方法。

重启 ASP.NET Core，请求 `http://localhost:5000/controllers`，然后点击“创建”。填写表单并点击“创建”按钮提交数据。新对象将存储到数据库中，并在浏览器重定向到 `Index` 操作时显示，如图 31-3 所示。

![](img/338050_9_En_31_Fig3_HTML.png)

图 31-3 创建新对象

请注意，`select` 元素允许用户使用类别和供应商名称来选择 `CategoryId` 和 `SupplierId` 属性的值，如下所示：

```html
...

选择供应商

...
```

在第 30 章中，我使用了 `input` 元素来允许直接设置这些属性的值，但那是因为我想演示不同类型的验证。在实际应用中，当应用程序已经拥有期望用户选择的数据时，为用户提供受限的选择是一个好主意。例如，让用户输入一个有效的主键在实际项目中毫无意义，因为应用程序可以轻松地向用户提供一个可供选择的键列表，如图 31-4 所示。

> **提示**
> 我将在“创建新的相关数据对象”部分向你展示创建相关数据的不同技术。

![](img/338050_9_En_31_Fig4_HTML.jpg)

图 31-4 向用户呈现选择

## 编辑数据

编辑数据的过程与创建数据类似。第一步是向视图模型工厂添加一个新方法，用于配置数据呈现给用户的方式，如代码清单 31-13 所示。

```csharp
namespace WebApp.Models {

public static class ViewModelFactory {

public static ProductViewModel Details(Product p) {

return new ProductViewModel {

Product = p, Action = "Details",

ReadOnly = true, Theme = "info", ShowAction = false,

Categories = p == null || p.Category == null

? Enumerable.Empty()

: new List { p.Category },

Suppliers = p == null || p.Supplier == null

? Enumerable.Empty()

: new List { p.Supplier },

};

}

public static ProductViewModel Create(Product product,

IEnumerable categories, IEnumerable suppliers) {

return new ProductViewModel {

Product = product, Categories = categories, Suppliers = suppliers

};

}

public static ProductViewModel Edit(Product product,

IEnumerable categories, IEnumerable suppliers) {

return new ProductViewModel {

Product = product, Categories = categories, Suppliers = suppliers,

Theme = "warning", Action = "Edit"

};

}

}

}
```

## 代码清单 31-13 在 Models 文件夹的 ViewModelFactory.cs 文件中添加一个方法

下一步是向 `Home` 控制器添加操作方法，这些方法将向用户显示 `Product` 对象的当前属性，并接收用户所做的更改，如清单 31-14 所示。

```
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using WebApp.Models;
namespace WebApp.Controllers {
[AutoValidateAntiforgeryToken]
public class HomeController : Controller {
private DataContext context;
private IEnumerable Categories => context.Categories;
private IEnumerable Suppliers => context.Suppliers;
public HomeController(DataContext data) {
context = data;
}
// ...为简洁起见，省略了其他操作方法...
public async Task Edit(long id) {
Product? p = await context.Products.FindAsync(id);
if (p != null) {
ProductViewModel model =
ViewModelFactory.Edit(p, Categories, Suppliers);
return View("ProductEditor", model);
}
return NotFound();
}
[HttpPost]
public async Task Edit([FromForm] Product product) {
if (ModelState.IsValid) {
product.Category = default;
product.Supplier = default;
context.Products.Update(product);
await context.SaveChangesAsync();
return RedirectToAction(nameof(Index));
}
return View("ProductEditor",
ViewModelFactory.Edit(product, Categories, Suppliers));
}
}
}
清单 31-14
在 Controllers 文件夹的 HomeController.cs 文件中添加操作方法
```

要查看编辑功能的效果，请重启 ASP.NET Core，导航至 `http://localhost:5000/controllers`，然后点击任意一个“编辑”按钮。更改一个或多个属性值并提交表单。更改将存储在数据库中，并在浏览器重定向到 `Index` 操作时反映在显示的列表中，如图 31-5 所示。

![图 31-5 编辑产品](img/338050_9_En_31_Fig5_HTML.png)

请注意，`ProductId` 属性无法更改。应避免尝试更改对象的主键，因为这会干扰 Entity Framework Core 对其对象标识的理解。如果无法避免更改主键，那么最安全的方法是删除现有对象并存储一个新对象。

## 删除数据

最后一个基本操作是从数据库中移除对象。现在模式已经很清晰了，第一步是添加一个方法来创建视图模型对象，以确定数据如何呈现给用户，如清单 31-15 所示。

```
namespace WebApp.Models {
public static class ViewModelFactory {
// ...为简洁起见，省略了其他方法...
public static ProductViewModel Delete(Product p,
IEnumerable categories, IEnumerable suppliers) {
return new ProductViewModel {
Product = p, Action = "Delete",
ReadOnly = true, Theme = "danger",
Categories = categories, Suppliers = suppliers
};
}
}
}
清单 31-15
在 Models 文件夹的 ViewModelFactory.cs 文件中添加方法
```

清单 31-16 向 `Home` 控制器添加了操作方法，这些方法将通过显示所选对象来响应 GET 请求，并通过 POST 请求将该对象从数据库中移除。

```
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using WebApp.Models;
namespace WebApp.Controllers {
[AutoValidateAntiforgeryToken]
public class HomeController : Controller {
private DataContext context;
private IEnumerable Categories => context.Categories;
private IEnumerable Suppliers => context.Suppliers;
public HomeController(DataContext data) {
context = data;
}
// ...为简洁起见，移除了其他操作方法...
public async Task Delete(long id) {
Product? p = await context.Products.FindAsync(id);
if (p != null) {
ProductViewModel model = ViewModelFactory.Delete(
p, Categories, Suppliers);
return View("ProductEditor", model);
}
return NotFound();
}
[HttpPost]
public async Task Delete(Product product) {
context.Products.Remove(product);
await context.SaveChangesAsync();
return RedirectToAction(nameof(Index));
}
}
}
清单 31-16
在 Controllers 文件夹的 HomeController.cs 文件中添加操作方法
```

模型绑定过程根据表单数据创建一个 `Product` 对象，该对象被传递给 Entity Framework Core 以从数据库中移除。一旦数据从数据库中移除，浏览器将重定向到 `Index` 操作，如图 31-6 所示。

![图 31-6 删除数据](img/338050_9_En_31_Fig6_HTML.png)

## 创建 Razor Pages 表单应用程序

使用 Razor Forms 所依赖的技术与控制器示例类似，尽管功能被分解成更小的块。正如你将看到的，主要难点在于保持 Razor Pages 的模块化特性，同时避免重复代码和标记。第一步是创建 Razor Page，它将显示 `Product` 对象的列表，并提供指向其他操作的链接。在 `Pages` 文件夹中添加一个名为 `Index.cshtml` 的 Razor Page，内容如清单 31-17 所示。

# Razor Pages 基础

## 页面视图

页面的这一视图部分显示了一个表格，其中填充了页面模型从数据库中获取的 `Product` 对象的详细信息。使用浏览器请求 `http://localhost:5000/pages`，你将看到如图 31-7 所示的响应。除了 `Product` 对象的详细信息外，页面还显示了导航到其他 Razor Pages 的锚点元素，我将在后续部分中定义这些页面。

![](img/338050_9_En_31_Fig7_HTML.png)

图 31-7

使用 Razor Page 列出数据

```cshtml
@page "/pages/{id:long?}"
@model IndexModel
@using Microsoft.AspNetCore.Mvc.RazorPages
@using Microsoft.EntityFrameworkCore

Products

IDNamePriceCategory

@foreach (Product p in Model.Products) {

@p.ProductId
@p.Name
@p.Price
@p.Category?.Name

Details
Edit
Delete

}

Create

@functions {
public class IndexModel: PageModel {
private DataContext context;
public IndexModel(DataContext dbContext) {
context = dbContext;
}
public IEnumerable Products { get; set; }
= Enumerable.Empty();
public void OnGetAsync(long id = 1) {
Products = context.Products
.Include(p => p.Category).Include(p => p.Supplier);
}
}
}
```

清单 31-17
Pages 文件夹中 `Index.cshtml` 文件的内容

## 创建通用功能

我不想在示例应用程序所需的每个页面中重复相同的 HTML 表单和支持代码。相反，我将定义一个定义 HTML 表单的局部视图，以及一个定义页面模型类所需通用代码的基类。对于局部视图，在 `Pages` 文件夹中添加一个名为 `_ProductEditor.cshtml` 的 Razor View，内容如清单 31-18 所示。

使用多个页面

`asp-page-handler` 属性可用于指定处理程序方法的名称，这使得一个 Razor Page 能够用于多个操作。我不喜欢这个特性，因为其结果过于接近标准的 MVC 控制器，削弱了我所喜欢的 Razor Page 开发的自包含和模块化特性。

我偏好的方法当然是本章所采用的方式，即将通用内容整合到分部视图和共享基类中。两种方法都可行，我建议你两种都尝试一下，看看哪种更适合你和你的项目。

```cshtml
@model ProductViewModel

@Model?.Action

Category

Choose a Category

Supplier

Choose a Supplier

@if (Model?.ShowAction == true) {
@Model.Action
}
Back
```

清单 31-18
The Contents of the `_ProductEditor.cshtml` File in the Pages Folder

该分部视图使用 `ProductViewModel` 类作为其模型类型，并依赖内置的标签助手为 `Product` 类定义的属性呈现 `input` 和 `select` 元素。这与本章前面使用的内容相同，只是将 `asp-action` 属性替换为 `asp-page`，以指定 `form` 和 `anchor` 元素的目标。

为了定义页面模型基类，在 `Pages` 文件夹中添加一个名为 `EditorPageModel.cs` 的类文件，并使用它来定义清单 31-19 中所示的类。

```csharp
using Microsoft.AspNetCore.Mvc.RazorPages;
using WebApp.Models;
namespace WebApp.Pages {
public class EditorPageModel : PageModel {
public EditorPageModel(DataContext dbContext) {
DataContext = dbContext;
}
public DataContext DataContext { get; set; }
public IEnumerable Categories => DataContext.Categories;
public IEnumerable Suppliers => DataContext.Suppliers;
public ProductViewModel? ViewModel { get; set; }
}
}
```

清单 31-19
The Contents of the `EditorPageModel.cs` File in the Pages Folder

该类定义的属性很简单，但它们将有助于简化处理每个操作的 Razor Pages 的页面模型类。

此示例所需的所有 Razor Pages 都依赖于相同的命名空间。将清单 31-20 中所示的表达式添加到 `Pages` 文件夹中的 `_ViewImports.cshtml` 文件，以避免在单个页面中出现重复的表达式。

> **提示**

> 确保修改的是 `Pages` 文件夹中的 `_ViewImports.cshtml` 文件，而不是 `Views` 文件夹中同名的文件。

```cshtml
@namespace WebApp.Pages
@using WebApp.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
@addTagHelper *, WebApp
@using Microsoft.AspNetCore.Mvc.RazorPages
@using Microsoft.EntityFrameworkCore
@using System.Text.Json
@using Microsoft.AspNetCore.Http
```

清单 31-20
Adding Namespaces in the `_ViewImports.cshtml` File in the Pages Folder

## 为 CRUD 操作定义页面

有了分部视图和共享基类，处理单个操作的页面就变得简单了。在 `Pages` 文件夹中添加一个名为 `Details.cshtml` 的 Razor Page，其代码和内容如清单 31-21 所示。

```cshtml
@page "/pages/details/{id}"
@model DetailsModel

@functions {
public class DetailsModel: EditorPageModel {
public DetailsModel(DataContext dbContext): base(dbContext) {}
public async Task OnGetAsync(long id) {
Product? p = await DataContext.Products.
Include(p => p.Category).Include(p => p.Supplier)
.FirstOrDefaultAsync(p => p.ProductId == id);
ViewModel = ViewModelFactory.Details(p ?? new Product());
}
}
}
```

清单 31-21
The Contents of the `Details.cshtml` File in the Pages Folder

构造函数接收一个 Entity Framework Core 上下文对象，并将其传递给基类。处理程序方法通过查询数据库并使用响应来创建 `ProductViewModel` 对象（使用 `ViewModelFactory` 类）来响应请求。

在 `Pages` 文件夹中添加一个名为 `Create.cshtml` 的 Razor Page，其代码和内容如清单 31-22 所示。

> **提示**

> 使用分部视图意味着 `asp-for` 属性设置的元素名称没有额外的前缀。这允许我在模型绑定时使用 `FromForm` 属性，而无需使用 `Name` 参数。

# 创建、编辑和删除页面

在`Pages`文件夹中添加一个名为`Create.cshtml`的 Razor Page，其代码和内容如清单 31-22 所示。

```csharp
@page "/pages/create"
@model CreateModel

@functions {
    public class CreateModel: EditorPageModel {
        public CreateModel(DataContext dbContext): base(dbContext) {}
        public void OnGet() {
            ViewModel = ViewModelFactory.Create(new Product(),
                Categories, Suppliers);
        }
        public async Task OnPostAsync([FromForm]Product product) {
            if (ModelState.IsValid) {
                product.ProductId = default;
                product.Category = default;
                product.Supplier = default;
                DataContext.Products.Add(product);
                await DataContext.SaveChangesAsync();
                return RedirectToPage(nameof(Index));
            }
            ViewModel = ViewModelFactory.Create(product, Categories, Suppliers);
            return Page();
        }
    }
}
```

**清单 31-22** `Pages` 文件夹中 `Create.cshtml` 文件的内容

在`Pages`文件夹中添加一个名为`Edit.cshtml`的 Razor Page，其代码和内容如清单 31-23 所示。

```csharp
@page "/pages/edit/{id}"
@model EditModel

@functions {
    public class EditModel: EditorPageModel {
        public EditModel(DataContext dbContext): base(dbContext) {}
        public async Task OnGetAsync(long id) {
            Product p = await this.DataContext.Products.FindAsync(id)
                ?? new Product();
            ViewModel = ViewModelFactory.Edit(p, Categories, Suppliers);
        }
        public async Task OnPostAsync([FromForm]Product product) {
            if (ModelState.IsValid) {
                product.Category = default;
                product.Supplier = default;
                DataContext.Products.Update(product);
                await DataContext.SaveChangesAsync();
                return RedirectToPage(nameof(Index));
            }
            ViewModel = ViewModelFactory.Edit(product, Categories, Suppliers);
            return Page();
        }
    }
}
```

**清单 31-23** `Pages` 文件夹中 `Edit.cshtml` 文件的内容

在`Pages`文件夹中添加一个名为`Delete.cshtml`的 Razor Page，其代码和内容如清单 31-24 所示。

```csharp
@page "/pages/delete/{id}"
@model DeleteModel

@functions {
    public class DeleteModel: EditorPageModel {
        public DeleteModel(DataContext dbContext): base(dbContext) {}
        public async Task OnGetAsync(long id) {
            ViewModel = ViewModelFactory.Delete(
                await DataContext.Products.FindAsync(id) ?? new Product(),
                Categories, Suppliers);
        }
        public async Task OnPostAsync([FromForm]Product product) {
            DataContext.Products.Remove(product);
            await DataContext.SaveChangesAsync();
            return RedirectToPage(nameof(Index));
        }
    }
}
```

**清单 31-24** `Pages` 文件夹中 `Delete.cshtml` 文件的内容

重启 ASP.NET Core 并导航到`http://localhost:5000/pages`，你将能够点击链接来查看、创建、编辑和删除数据，如图 31-8 所示。

![Figure 31-8](img/338050_9_En_31_Fig8_HTML.png)

**图 31-8** 使用 Razor Pages

## 创建新的相关数据对象

某些应用程序需要允许用户创建新的相关数据，例如，可以创建一个新的`Category`，同时在该`Category`中创建一个`Product`。有两种方法可以解决这个问题，如下所述。

### 在同一请求中提供相关数据

第一种方法是要求用户在同一个表单中提供创建相关数据所需的数据。对于示例应用程序，这意味着在用户输入`Product`对象值的同一个表单中收集`Category`对象的数据。对于简单数据类型来说，这是一种有用的方法，因为创建相关对象只需要少量数据，但对于具有许多属性的类型来说，这种方法并不适用。

我倾向于将相关数据类型的 HTML 元素定义在它们自己的分部视图中。在`Pages`文件夹中添加一个名为`_CategoryEditor.cshtml`的 Razor 视图，其内容如清单 31-25 所示。

```html
@model Product

<script>
    window.addEventListener("DOMContentLoaded", () => {
        function setVisibility(visible) {
            document.getElementById("categoryGroup").hidden = !visible;
            input = document.getElementById("categoryInput")
            if (visible) {
                input.removeAttribute("disabled");
            } else {
                input.setAttribute("disabled", "disabled");
            }
        }
        setVisibility(false);
        document.querySelector("select[name='Product.CategoryId']")
            .addEventListener("change", (event) =>
                setVisibility(event.target.value === "-1")
            );
    });
</script>

@{ #pragma warning disable CS8602 }
<div id="categoryGroup" hidden>
    <label>新类别名称</label>
    <input id="categoryInput" name="Category.Name" disabled />
</div>
@{ #pragma warning restore CS8602 }
```

**清单 31-25** `Pages` 文件夹中 `_CategoryEditor.cshtml` 文件的内容

`Category` 类型只需要一个属性，用户将通过标准的 `input` 元素提供该属性。分部视图中的 `script` 元素包含 JavaScript 代码，用于隐藏新元素，直到用户选择一个将 `Product.CategoryId` 属性值设为 `-1` 的 `option` 元素。（使用 JavaScript 完全是可选的，但它有助于强调新元素的用途。）

清单 31-26 将分部视图以及用于显示创建新 `Category` 对象元素的 `option` 元素添加到编辑器中。

```html
...
<select>
    <option>类别</option>
    <option value="-1">创建新类别...</option>
    <option>选择一个类别</option>
</select>
@await Html.PartialAsync("_CategoryEditor", Model)
<select>
    <option>供应商</option>
    <option>选择一个供应商</option>
</select>
...
```

**清单 31-26** 在 `Pages` 文件夹的 `_ProductEditor.cshtml` 文件中添加元素

我需要在多个页面中使用新功能，因此为了避免代码重复，我在页面模型基类中添加了一个处理相关数据的方法，如清单 31-27 所示。

### 清单 31-27

在 `Pages` 文件夹的 `EditorPageModel.cs` 文件中添加方法

```csharp
using Microsoft.AspNetCore.Mvc.RazorPages;
using WebApp.Models;

namespace WebApp.Pages {
    public class EditorPageModel : PageModel {
        public EditorPageModel(DataContext dbContext) {
            DataContext = dbContext;
        }

        public DataContext DataContext { get; set; }
        public IEnumerable<Category> Categories => DataContext.Categories;
        public IEnumerable<Supplier> Suppliers => DataContext.Suppliers;
        public ProductViewModel? ViewModel { get; set; }

        protected async Task CheckNewCategory(Product product) {
            if (product.CategoryId == -1
                && !string.IsNullOrEmpty(product.Category?.Name)) {
                DataContext.Categories.Add(product.Category);
                await DataContext.SaveChangesAsync();
                product.CategoryId = product.Category.CategoryId;
                ModelState.Clear();
                TryValidateModel(product);
            }
        }
    }
}
```

新代码使用从用户接收的数据创建一个 `Category` 对象，并将其存储到数据库中。数据库服务器为新对象分配一个主键，Entity Framework Core 使用该主键更新 `Category` 对象。这使我能够更新 `Product` 对象的 `CategoryId` 属性，然后重新验证模型数据，因为分配给 `CategoryId` 属性的值对应于新分配的键，所以该值将通过验证。为了将新功能集成到 `Create` 页面中，请添加清单 31-28 中所示的语句。

### 清单 31-28

在 `Pages` 文件夹的 `Create.cshtml` 文件中添加语句

```csharp
@page "/pages/create"
@model CreateModel

@functions {
    public class CreateModel: EditorPageModel {
        public CreateModel(DataContext dbContext): base(dbContext) {}

        public void OnGet() {
            ViewModel = ViewModelFactory.Create(new Product(),
                Categories, Suppliers);
        }

        public async Task OnPostAsync([FromForm]Product product) {
            await CheckNewCategory(product);
            if (ModelState.IsValid) {
                product.ProductId = default;
                product.Category = default;
                product.Supplier = default;
                DataContext.Products.Add(product);
                await DataContext.SaveChangesAsync();
                return RedirectToPage(nameof(Index));
            }
            ViewModel = ViewModelFactory.Create(product, Categories, Suppliers);
            return Page();
        }
    }
}
```

将相同的语句添加到 `Edit` 页面的处理程序方法中，如清单 31-29 所示。

### 清单 31-29

在 `Pages` 文件夹的 `Edit.cshtml` 文件中添加语句

```csharp
@page "/pages/edit/{id}"
@model EditModel

@functions {
    public class EditModel: EditorPageModel {
        public EditModel(DataContext dbContext): base(dbContext) {}

        public async Task OnGetAsync(long id) {
            Product p = await this.DataContext.Products.FindAsync(id)
                ?? new Product();
            ViewModel = ViewModelFactory.Edit(p, Categories, Suppliers);
        }

        public async Task OnPostAsync([FromForm]Product product) {
            await CheckNewCategory(product);
            if (ModelState.IsValid) {
                product.Category = default;
                product.Supplier = default;
                DataContext.Products.Update(product);
                await DataContext.SaveChangesAsync();
                return RedirectToPage(nameof(Index));
            }
            ViewModel = ViewModelFactory.Edit(product, Categories, Suppliers);
            return Page();
        }
    }
}
```

重新启动 ASP.NET Core，以便重新编译页面模型基类，然后使用浏览器请求 `http://localhost:5000/pages/edit/1`。点击类别 `select` 元素，并从选项列表中选择“创建新类别”。在输入元素中输入一个新类别名称，然后点击“编辑”按钮。当请求被处理时，一个新的 `Category` 对象将被存储到数据库中，并与 `Product` 对象关联，如图 31-9 所示。

![图 31-9 创建相关数据](img/338050_9_En_31_Fig9_HTML.png)

### 图 31-9

创建相关数据

## 跳出主表单创建新数据

对于具有自身复杂创建过程的相关数据类型，在主表单中添加元素可能会让用户感到不知所措；更好的方法是离开主表单，导航到另一个控制器或页面，让用户创建新对象，然后返回以完成原始任务。我将演示这种技术用于创建 `Supplier` 对象，尽管 `Supplier` 类型很简单，只需要用户提供两个值。

为了创建一个允许用户创建 `Supplier` 对象的表单，请在 `Pages` 文件夹中添加一个名为 `SupplierBreakOut.cshtml` 的 Razor 页面，其内容如清单 31-30 所示。

# ASP.NET Core 页面示例

## 清单 31-30：`SupplierBreakOut.cshtml` 文件内容

```csharp
@page "/pages/supplier"
@model SupplierPageModel

<h1>新供应商</h1>

@{ #pragma warning disable CS8602 }
<div>
    <label>名称</label>
    <input asp-for="Supplier.Name" />
</div>
@{ #pragma warning restore CS8602 }

@{ #pragma warning disable CS8602 }
<div>
    <label>城市</label>
    <input asp-for="Supplier.City" />
</div>
@{ #pragma warning restore CS8602 }

<button type="submit">创建</button>
<a href="@TempData["returnAction"]">取消</a>

@functions {
    public class SupplierPageModel: PageModel {
        private DataContext context;
        public SupplierPageModel(DataContext dbContext) {
            context = dbContext;
        }

        [BindProperty]
        public Supplier? Supplier { get; set; }
        public string? ReturnPage { get; set; }
        public string? ProductId { get; set; }

        public void OnGet([FromQuery(Name="Product")] Product product,
            string returnPage) {
            TempData["product"] = Serialize(product);
            TempData["returnAction"] =  ReturnPage = returnPage;
            TempData["productId"] = ProductId = product.ProductId.ToString();
        }

        public async Task OnPostAsync() {
            if (ModelState.IsValid && Supplier != null) {
                context.Suppliers.Add(Supplier);
                await context.SaveChangesAsync();
                Product? product = Deserialize(TempData["product"] as string);
                if (product != null) {
                    product.SupplierId = Supplier.SupplierId;
                    TempData["product"] = Serialize(product);
                    string? id = TempData["productId"] as string;
                    return RedirectToPage(TempData["returnAction"] as string,
                        new { id = id });
                }
            }
            return Page();
        }

        private string Serialize(Product p) => JsonSerializer.Serialize(p);
        private Product? Deserialize(string? json) =>
            json == null ? null : JsonSerializer.Deserialize<Product>(json);
    }
}
```

用户将通过 GET 请求导航到此页面，该请求包含用户提供的`Product`详细信息以及用户应返回的页面名称。此数据使用临时数据功能存储。此页面呈现一个表单，其中包含创建新`Supplier`对象所需的`Name`和`City`属性字段。提交表单时，POST 处理方法会存储一个新的`Supplier`对象，并使用数据库服务器分配的键更新`Product`对象，然后该对象再次作为临时数据存储。用户被重定向回他们到达的页面。

## 清单 31-31：在 `_ProductEditor.cshtml` 文件中添加元素

```html
...

Supplier
@if (Model?.ReadOnly == false) {

Create New Supplier

}

Choose a Supplier

...
```

新元素添加了一个隐藏的`input`元素，用于捕获要返回的页面，以及一个`button`元素，该元素通过 GET 请求将表单数据提交到`SupplierBreakOut`页面，这意味着表单值将编码在查询字符串中（这就是我在清单 31-30 中使用`FromQuery`属性的原因）。

## 清单 31-32：在 `Create.cshtml` 文件中检索数据

```csharp
@page "/pages/create"
@model CreateModel

@functions {
public class CreateModel: EditorPageModel {
public CreateModel(DataContext dbContext): base(dbContext) {}
public void OnGet() {
Product p = TempData.ContainsKey("product")
? JsonSerializer.
Deserialize((TempData["product"] as string)!)!
: new Product();
ViewModel = ViewModelFactory.Create(p, Categories, Suppliers);
}
public async Task OnPostAsync([FromForm]Product product) {
await CheckNewCategory(product);
if (ModelState.IsValid) {
product.ProductId = default;
product.Category = default;
product.Supplier = default;
DataContext.Products.Add(product);
await DataContext.SaveChangesAsync();
return RedirectToPage(nameof(Index));
}
ViewModel = ViewModelFactory.Create(product, Categories, Suppliers);
return Page();
}
}
}
```

清单 31-32 显示了对`Create`页面所需的更改，以添加对检索临时数据并使用它填充`Product`表单的支持。`Edit`页面也需要类似的更改，如清单 31-33 所示。（其他页面不需要更改，因为只有在用户能够创建或编辑`Product`数据时才需要跳出。）

```
@page "/pages/edit/{id}"
@model EditModel

@functions {
public class EditModel: EditorPageModel {
public EditModel(DataContext dbContext): base(dbContext) {}
public async Task OnGetAsync(long id) {
Product? p = TempData.ContainsKey("product")
? JsonSerializer.Deserialize(
(TempData["product"] as string)!)
: await this.DataContext.Products.FindAsync(id);
ViewModel = ViewModelFactory.Edit(p ?? new Product(),
Categories, Suppliers);
}
public async Task OnPostAsync([FromForm]Product product) {
await CheckNewCategory(product);
if (ModelState.IsValid) {
product.Category = default;
product.Supplier = default;
DataContext.Products.Update(product);
await DataContext.SaveChangesAsync();
return RedirectToPage(nameof(Index));
}
ViewModel = ViewModelFactory.Edit(product, Categories, Suppliers);
return Page();
}
}
}
```
`Listing 31-33`
Retrieving Data in the `Edit.cshtml` File in the `Pages` Folder

效果是，用户会看到一个“创建新供应商”按钮，该按钮将浏览器发送到一个可用于创建`Supplier`对象的表单。一旦`Supplier`存储在数据库中，浏览器就会返回到原始页面，表单会填充用户输入的数据，并且`Supplier`选择元素会设置为新创建的对象，如图 31-10 所示。

![Figure 31-10](img/338050_9_En_31_Fig10_HTML.png)

图 31-10 跳出以创建相关数据

## 总结

在本章中，我演示了如何将前面章节中描述的功能与 Entity Framework Core 结合，以创建、读取、更新和删除数据。在第四部分中，我将介绍 ASP.NET Core 提供的一些高级功能。