# 第四部分

## 第 32 章 创建示例项目

在本章中，您将创建本书本部分使用的示例项目。该项目包含一个数据模型，该模型使用简单的控制器和 Razor Pages 进行显示。

### 创建项目

从 Windows 开始菜单打开一个新的 PowerShell 命令提示符，并运行清单 32-1 中所示的命令。

> 提示
> 您可以从 `https://github.com/apress/pro-asp.net-core-6` 下载本章以及本书所有其他章节的示例项目。有关如何获得运行示例帮助的信息，请参阅第 1 章。

```
dotnet new globaljson --sdk-version 6.0.100 --output Advanced
dotnet new web --no-https --output Advanced --framework net6.0
dotnet new sln -o Advanced
dotnet sln Advanced add Advanced
```

*清单 32-1：创建项目*

如果您使用的是 Visual Studio，请打开 `Advanced` 文件夹中的 `Advanced.sln` 文件。如果您使用的是 Visual Studio Code，请打开 `Advanced` 文件夹。当提示添加构建和调试项目所需的资产时，单击“是”按钮，如图 32-1 所示。

![Figure 32-1](img/338050_9_En_32_Fig1_HTML.jpg)

图 32-1 添加项目资产

打开 `WebApp/Properties` 文件夹中的 `launchSettings.json` 文件，更改 HTTP 端口并禁用自动浏览器启动，如清单 32-2 所示。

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
```

*清单 32-2：在 Properties 文件夹的 launchSettings.json 文件中设置 HTTP 端口*

### 向项目添加 NuGet 包

数据模型将使用 Entity Framework Core 在 SQL Server LocalDB 数据库中存储和查询数据。要添加 Entity Framework Core 的 NuGet 包，请在 `Advanced` 项目文件夹中使用 PowerShell 命令提示符运行清单 32-3 中所示的命令。

```
dotnet add package Microsoft.EntityFrameworkCore.Design --version 6.0.0
dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 6.0.0
```

*清单 32-3：向项目添加包*

如果您没有遵循前面章节中的示例，则需要安装用于创建和管理 Entity Framework Core 迁移的全局工具包。运行清单 32-4 中所示的命令，以删除任何现有版本的包并安装本书所需的版本。

```
dotnet tool uninstall --global dotnet-ef
dotnet tool install --global dotnet-ef --version 6.0.0
```

*清单 32-4：安装全局工具包*

### 添加数据模型

此应用程序的数据模型将由三个类组成，分别代表人员、他们所在的部门以及他们的位置。创建一个 `Models` 文件夹，并向其中添加一个名为 `Person.cs` 的类文件，其代码如清单 32-5 所示。

```csharp
namespace Advanced.Models {
    public class Person {
        public long PersonId { get; set; }
        public string Firstname { get; set; } = String.Empty;
        public string Surname { get; set; } = String.Empty;
        public long DepartmentId { get; set; }
        public long LocationId { get; set; }
        public Department? Department { get; set; }
        public Location? Location { get; set; }
    }
}
```

*清单 32-5：Models 文件夹中 Person.cs 文件的内容*

向 `Models` 文件夹添加一个名为 `Department.cs` 的类文件，并使用它来定义清单 32-6 中所示的类。

```csharp
namespace Advanced.Models {
    public class Department {
        public long Departmentid { get; set; }
        public string Name { get; set; } = String.Empty;
        public IEnumerable<Person>? People { get; set; }
    }
}
```

*清单 32-6：Models 文件夹中 Department.cs 文件的内容*

向 `Models` 文件夹添加一个名为 `Location.cs` 的类文件，并使用它来定义清单 32-7 中所示的类。

```csharp
namespace Advanced.Models {
    public class Location {
        public long LocationId { get; set; }
        public string City { get; set; } = string.Empty;
        public string State { get; set; } = String.Empty;
        public IEnumerable<Person>? People { get; set; }
    }
}
```

*清单 32-7：Models 文件夹中 Location.cs 文件的内容*

这三个数据模型类各自定义了一个键属性，当新对象存储时，其值将由数据库分配，并定义了外键属性来定义类之间的关系。此外，还补充了导航属性，这些属性将与 Entity Framework Core 的 `Include` 方法一起使用，将相关数据纳入查询。

为了创建提供数据库访问的 Entity Framework Core 上下文类，请向 `Models` 文件夹添加一个名为 `DataContext.cs` 的文件，并添加清单 32-8 中所示的代码。

```csharp
using Microsoft.EntityFrameworkCore;
namespace Advanced.Models {
    public class DataContext : DbContext {
        public DataContext(DbContextOptions opts)
            : base(opts) { }
        public DbSet<Person> People => Set<Person>();
        public DbSet<Department> Departments => Set<Department>();
        public DbSet<Location> Locations => Set<Location>();
    }
}
```

*清单 32-8：Models 文件夹中 DataContext.cs 文件的内容*

上下文类定义了用于查询数据库中 `Person`、`Department` 和 `Location` 数据的属性。

## 准备种子数据

向 `Models` 文件夹添加一个名为 `SeedData.cs` 的类，并添加清单 32-9 中所示的代码，以定义用于填充数据库的种子数据。

```markdown
# 配置 Entity Framework Core 服务和中间件

对 `Program.cs` 文件进行清单 32-10 中所示的更改，这些更改配置了 Entity Framework Core 并设置了 `DataContext` 服务，本书本部分将使用这些服务来访问数据库。

```csharp
using Microsoft.EntityFrameworkCore;
using Advanced.Models;
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDbContext<DataContext>(opts => {
opts.UseSqlServer(builder.Configuration["ConnectionStrings:PeopleConnection"]);
opts.EnableSensitiveDataLogging(true);
});
var app = builder.Build();
app.MapGet("/", () => "Hello World!");
var context = app.Services.CreateScope().ServiceProvider
.GetRequiredService<DataContext>();
SeedData.SeedDatabase(context);
app.Run();
```

*清单 32-10：在 Advanced 文件夹的 Program.cs 文件中准备服务和中间件*

为了定义用于应用程序数据的连接字符串，请在 `appsettings.json` 文件中添加清单 32-11 中所示的配置设置。连接字符串应在一行内输入。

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
"PeopleConnection": "Server=(localdb)\\MSSQLLocalDB;Database=People;MultipleActiveResultSets=True"
}
}
```

*清单 32-11：在 Advanced 文件夹的 appsettings.json 文件中定义连接字符串*

除了连接字符串之外，清单 32-10 还增加了 Entity Framework Core 的日志记录详细程度，以便记录发送到数据库的 SQL 查询。

# 创建并应用迁移

要创建用于设置数据库架构的迁移，请在 `Advanced` 项目文件夹中使用 PowerShell 命令提示符运行清单 32-12 中所示的命令。

```
dotnet ef migrations add Initial
```

*清单 32-12：创建 Entity Framework Core 迁移*

迁移创建完成后，使用清单 32-13 中所示的命令将其应用到数据库。

```
dotnet ef database update
```

*清单 32-13：将迁移应用到数据库*

应用程序显示的日志消息将展示发送到数据库的 SQL 命令。

**注意**

如果需要重置数据库，请运行 `dotnet ef database drop --force` 命令，然后运行清单 32-13 中的命令。

# 添加 Bootstrap CSS 框架

沿用前几章建立的模式，我将使用 Bootstrap CSS 框架来样式化示例应用生成的 HTML 元素。要安装 Bootstrap 包，请在 `Advanced` 项目文件夹中运行清单 32-14 中所示的命令。这些命令依赖于 Library Manager 包。

```
libman init -p cdnjs
libman install bootstrap@5.1.3 -d wwwroot/lib/bootstrap
```

*清单 32-14：安装 Bootstrap CSS 框架*

如果你使用的是 Visual Studio，可以通过在解决方案资源管理器中右键单击 `Advanced` 项目项，然后从弹出菜单中选择 **添加** ➤ **客户端库** 来安装客户端包。

# 配置服务与中间件

本书这一部分的示例应用将同时使用 MVC 控制器和 Razor Pages 来响应请求。将清单 32-15 中所示的语句添加到 `Program.cs` 文件中，以配置应用将使用的服务与中间件。

```csharp
using Microsoft.EntityFrameworkCore;
using Advanced.Models;
```

```csharp
using Microsoft.EntityFrameworkCore;
namespace Advanced.Models {
public static class SeedData {
public static void SeedDatabase(DataContext context) {
context.Database.Migrate();
if (context.People.Count() == 0 && context.Departments.Count() == 0 &&
context.Locations.Count() == 0) {
Department d1 = new Department { Name = "Sales" };
Department d2 = new Department { Name = "Development" };
Department d3 = new Department { Name = "Support" };
Department d4 = new Department { Name = "Facilities" };
context.Departments.AddRange(d1, d2, d3, d4);
context.SaveChanges();
Location l1 = new Location { City = "Oakland", State = "CA" };
Location l2 = new Location { City = "San Jose", State = "CA" };
Location l3 = new Location { City = "New York", State = "NY" };
context.Locations.AddRange(l1, l2, l3);
context.People.AddRange(
new Person {
Firstname = "Francesca", Surname = "Jacobs",
Department = d2, Location = l1
},
new Person {
Firstname = "Charles", Surname = "Fuentes",
Department = d2, Location = l3
},
new Person {
Firstname = "Bright", Surname = "Becker",
Department = d4, Location = l1
},
new Person {
Firstname = "Murphy", Surname = "Lara",
Department = d1, Location = l3
},
new Person {
Firstname = "Beasley", Surname = "Hoffman",
Department = d4, Location = l3
},
new Person {
Firstname = "Marks", Surname = "Hays",
Department = d4, Location = l1
},
new Person {
Firstname = "Underwood", Surname = "Trujillo",
Department = d2, Location = l1
},
new Person {
Firstname = "Randall", Surname = "Lloyd",
Department = d3, Location = l2
},
new Person {
Firstname = "Guzman", Surname = "Case",
Department = d2, Location = l2
});
context.SaveChanges();
}
}
}
}
```

*清单 32-9：Models 文件夹中 SeedData.cs 文件的内容*

静态 `SeedDatabase` 方法确保所有待处理的迁移都已应用到数据库。如果数据库为空，则用数据填充。Entity Framework Core 将负责将对象映射到数据库的表中，并且在存储数据时，键属性将自动分配。
```

## 配置服务与中间件

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllersWithViews();
builder.Services.AddRazorPages();
builder.Services.AddDbContext(opts => {
    opts.UseSqlServer(builder.Configuration["ConnectionStrings:PeopleConnection"]);
    opts.EnableSensitiveDataLogging(true);
});

var app = builder.Build();

//app.MapGet("/", () => "Hello World!");
app.UseStaticFiles();
app.MapControllers();
app.MapControllerRoute("controllers",
    "controllers/{controller=Home}/{action=Index}/{id?}");
app.MapRazorPages();

var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService<DataContext>();
SeedData.SeedDatabase(context);

app.Run();
```

清单 32-15 在 `Advanced` 文件夹的 `Program.cs` 文件中添加服务与中间件

除了映射控制器路由之外，我还添加了一条匹配以 `controllers` 开头的 URL 路径的路由，这将使后续章节在控制器和 Razor Pages 之间切换时更容易跟随示例。这是我沿用前几章的约定，并且我会将以 `/pages` 开头的 URL 路径路由到 Razor Pages。

## 创建控制器和视图

为了使用控制器显示应用数据，请在 `Advanced` 项目文件夹中创建一个名为 `Controllers` 的文件夹，并向其中添加一个名为 `HomeController.cs` 的类文件，其内容如清单 32-16 所示。

```csharp
using Advanced.Models;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;

namespace Advanced.Controllers {
    public class HomeController : Controller {
        private DataContext context;
        public HomeController(DataContext dbContext) {
            context = dbContext;
        }
        public IActionResult Index([FromQuery] string selectedCity) {
            return View(new PeopleListViewModel {
                People = context.People
                    .Include(p => p.Department).Include(p => p.Location),
                Cities = context.Locations.Select(l => l.City).Distinct(),
                SelectedCity = selectedCity
            });
        }
    }
    public class PeopleListViewModel {
        public IEnumerable<Person> People { get; set; } = Enumerable.Empty<Person>();
        public IEnumerable<string> Cities { get; set; } = Enumerable.Empty<string>();
        public string SelectedCity { get; set; } = String.Empty;
        public string GetClass(string? city) =>
            SelectedCity == city ? "bg-info text-white" : "";
    }
}
```

清单 32-16 `Controllers` 文件夹中 `HomeController.cs` 文件的内容

为了给控制器提供视图，请创建 `Views/Home` 文件夹，并向其中添加一个名为 `Index.cshtml` 的 Razor 视图，其内容如清单 32-17 所示。

```html
@model PeopleListViewModel
<h2>人员</h2>
<table class="table table-striped">
    <thead>
        <tr><th>ID</th><th>姓名</th><th>部门</th><th>地点</th></tr>
    </thead>
    <tbody>
        @foreach (Person p in Model?.People ?? Enumerable.Empty<Person>()) {
            <tr>
                <td>@p.PersonId</td>
                <td>@p.Surname, @p.Firstname</td>
                <td>@p.Department?.Name</td>
                <td>@p.Location?.City, @p.Location?.State</td>
            </tr>
        }
    </tbody>
</table>
<h2>城市</h2>
<div class="container-fluid">
    <div class="row">
        <div class="col-auto">
            <select class="form-select" asp-for="SelectedCity">
                <option value="">选择城市</option>
                @foreach (string city in Model?.Cities ?? Enumerable.Empty<string>()) {
                    <option value="@city" selected="@(city == Model.SelectedCity)">@city</option>
                }
            </select>
        </div>
        <div class="col-auto">
            <button type="submit" class="btn btn-primary">选择</button>
        </div>
    </div>
</div>
```

清单 32-17 `Views/Home` 文件夹中 `Index.cshtml` 文件的内容

为了启用标签助手并添加视图中默认可用的命名空间，请向 `Views` 文件夹添加一个名为 `_ViewImports.cshtml` 的 Razor 视图导入文件，其内容如清单 32-18 所示。

```html
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
@using Advanced.Models
@using Advanced.Controllers
```

清单 32-18 `Views` 文件夹中 `_ViewImports.cshtml` 文件的内容

为了指定控制器视图的默认布局，请向 `Views` 文件夹添加一个名为 `_ViewStart.cshtml` 的 Razor 视图启动文件，其内容如清单 32-19 所示。

```html
@{
    Layout = "_Layout";
}
```

清单 32-19 `Views` 文件夹中 `_ViewStart.cshtml` 文件的内容

为了创建布局，请创建 `Views/Shared` 文件夹，并向其中添加一个名为 `_Layout.cshtml` 的 Razor 布局，其内容如清单 32-20 所示。

```html
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.Title</title>
</head>
<body>
    @RenderBody()
</body>
</html>
```

清单 32-20 `Views/Shared` 文件夹中 `_Layout.cshtml` 文件的内容

## 创建 Razor Page

为了使用 Razor Page 显示应用数据，请创建 `Pages` 文件夹，并向其中添加一个名为 `Index.cshtml` 的 Razor Page，其内容如清单 32-21 所示。

```html
@page "/pages"
@model IndexModel
<h2>人员</h2>
<table class="table table-striped">
    <thead>
        <tr><th>ID</th><th>姓名</th><th>部门</th><th>地点</th></tr>
    </thead>
    <tbody>
        @foreach (Person p in Model.People) {
            <tr>
                <td>@p.PersonId</td>
                <td>@p.Surname, @p.Firstname</td>
                <td>@p.Department?.Name</td>
                <td>@p.Location?.City, @p.Location?.State</td>
            </tr>
        }
    </tbody>
</table>
<h2>城市</h2>
<div class="container-fluid">
    <div class="row">
        <div class="col-auto">
            <select class="form-select" asp-for="SelectedCity">
                <option value="">选择城市</option>
                @foreach (string city in Model.Cities) {
                    <option value="@city" selected="@(city == Model.SelectedCity)">@city</option>
                }
            </select>
        </div>
        <div class="col-auto">
            <button type="submit" class="btn btn-primary">选择</button>
        </div>
    </div>
</div>
@functions {
    public class IndexModel: PageModel {
        private DataContext context;
        public IndexModel(DataContext dbContext) {
            context = dbContext;
        }
        public IEnumerable<Person> People { get; set; } = Enumerable.Empty<Person>();
        public IEnumerable<string> Cities { get; set; } = Enumerable.Empty<string>();
        [FromQuery]
        public string SelectedCity { get; set; } = String.Empty;
        public void OnGet() {
            People = context.People.Include(p => p.Department)
                .Include(p => p.Location);
            Cities = context.Locations.Select(l => l.City).Distinct();
        }
        public string GetClass(string? city) =>
            SelectedCity == city ? "bg-info text-white" : "";
    }
}
```

清单 32-21

# Pages 文件夹中 Index.cshtml 文件的内容

要启用标签助手并添加 Razor Pages 视图部分中默认可用的命名空间，请在 `Pages` 文件夹中添加一个名为 `_ViewImports.cshtml` 的 Razor 视图导入文件，其内容如列表 32-22 所示。

```
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers

@using Advanced.Models

@using Microsoft.AspNetCore.Mvc.RazorPages

@using Microsoft.EntityFrameworkCore
```

列表 32-22 Pages 文件夹中 `_ViewImports.cshtml` 文件的内容

要为 Razor Pages 指定默认布局，请在 `Pages` 文件夹中添加一个名为 `_ViewStart.cshtml` 的 Razor 视图启动文件，其内容如列表 32-23 所示。

```
@{
    Layout = "_Layout";
}
```

列表 32-23 Pages 文件夹中 `_ViewStart.cshtml` 文件的内容

要创建布局，请在 `Pages` 文件夹中添加一个名为 `_Layout.cshtml` 的 Razor 布局，其内容如列表 32-24 所示。

```
@ViewBag.Title
Razor Page
@RenderBody()
```

列表 32-24 Pages 文件夹中 `_Layout.cshtml` 文件的内容

## 运行示例应用程序

在 `Advanced` 项目文件夹中运行列表 32-25 所示的命令来启动应用程序。

```
dotnet run
```

列表 32-25 运行示例应用程序

使用浏览器请求 `http://localhost:5000/controllers` 和 `http://localhost:5000/pages`。使用 `select` 元素选择一个城市，然后点击 Select 按钮以高亮显示表格中的行，如图 32-2 所示。

![](img/338050_9_En_32_Fig2_HTML.png)

图 32-2 运行示例应用程序

## 本章小结

在本章中，我展示了如何创建本书这一部分中使用的示例应用程序。该项目是使用空模板创建的，它包含一个依赖 Entity Framework Core 的数据模型，并使用控制器和 Razor Page 处理请求。在下一章中，我将介绍 Blazor。

# 33. 使用 Blazor Server，第一部分

Blazor 为 Web 应用程序增加了客户端交互性。Blazor 有两种类型，在本章中，我将重点介绍 Blazor Server。我将解释它解决的问题以及它的工作原理。我将向您展示如何配置 ASP.NET Core 应用程序以使用 Blazor Server，并描述使用 Razor 组件时可用的基本功能，Razor 组件是 Blazor Server 项目的构建块。我将在第 34 章到第 36 章中介绍更高级的 Blazor Server 功能，并在第 37 章中介绍 Blazor WebAssembly，这是 Blazor 的另一种类型。表 33-1 展示了 Blazor Server 的上下文。

**表 33-1 Blazor Server 的上下文**

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | Blazor Server 使用 JavaScript 接收浏览器事件，这些事件被转发到 ASP.NET Core 并使用 C# 代码进行评估。事件对应用程序状态的影响被发送回浏览器并显示给用户。 |
| 它为什么有用？ | 与标准 Web 应用程序相比，Blazor Server 可以提供更丰富、响应更快的用户体验。 |
| 如何使用它？ | Blazor Server 的构建块是 Razor 组件，它使用类似于 Razor Pages 的语法。Razor 组件的视图部分包含特殊属性，用于指定应用程序将如何响应用户交互。 |
| 是否有任何陷阱或限制？ | Blazor Server 依赖于与服务器的持久 HTTP 连接，当该连接中断时无法运行。较旧的浏览器不支持 Blazor Server。 |
| 是否有替代方案？ | 本书第三部分中描述的功能可用于创建广泛工作的 Web 应用程序，但这些应用程序提供的响应体验较差。您也可以考虑客户端 JavaScript 框架，例如 Angular、React 或 Vue.js。 |

表 33-2 总结了本章内容。

**表 33-2 本章总结**

| 问题 | 解决方案 | 列表 |
| --- | --- | --- |
| 配置 Blazor | 使用 `AddServerSideBlazor` 和 `MapBlazorHub` 方法设置所需的服务和中间件，并配置 JavaScript 文件。 | 3–6 |
| 创建 Blazor 组件 | 创建一个 `.blazor` 文件并使用它来定义代码和标记。 | 7 |
| 应用组件 | 使用 `component` 元素。 | 8, 9 |
| 处理事件 | 使用属性指定将处理事件的方法或表达式。 | 10–15 |
| 与元素创建双向关系 | 创建数据绑定。 | 16–20 |
| 将代码与标记分开定义 | 使用代码隐藏类。 | 21–23 |
| 定义没有声明性标记的组件 | 使用 Razor 组件类。 | 24, 25 |

## 本章准备

本章使用第 32 章中的 Advanced 项目。无需进行任何更改即可为本章做准备。

**提示**

您可以从 [https://github.com/apress/pro-asp.net-core-6](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果您在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

打开一个新的 PowerShell 命令提示符，导航到包含 `Advanced.csproj` 文件的文件夹，然后运行列表 33-1 中所示的命令来删除数据库。

```
dotnet ef database drop --force
```

列表 33-1 删除数据库

使用 PowerShell 命令提示符运行列表 33-2 中所示的命令。

```
dotnet run
```

列表 33-2 运行示例应用程序

使用浏览器请求 `http://localhost:5000/controllers`，这将显示一个数据项列表。从下拉列表中选择一个城市，然后点击 Select 按钮以高亮显示元素，如图 33-1 所示。

![](img/338050_9_En_33_Fig1_HTML.png)

图 33-1 运行示例应用程序

## 理解 Blazor Server

考虑一下当您选择一个城市并点击示例应用程序提供的 Select 按钮时会发生什么。浏览器发送一个提交表单的 HTTP GET 请求，该请求由操作方法或处理程序方法接收，具体取决于您使用的是控制器还是 Razor Page。操作或处理程序渲染其视图，该视图向浏览器发送一个反映选择的新 HTML 文档，如图 33-2 所示。

![](img/338050_9_En_33_Fig2_HTML.png)

图 33-2 与示例应用程序交互

这个循环是有效的，但可能效率低下。每次点击 Submit 按钮时，浏览器都会向 ASP.NET Core 发送一个新的 HTTP 请求。每个请求都包含一组完整的 HTTP 标头，用于描述请求以及浏览器愿意接收的响应类型。在其响应中，服务器包含描述响应的 HTTP 标头，并包含一个完整的 HTML 文档供浏览器显示。在我的系统上，示例应用程序发送的数据量约为 3KB，并且几乎所有数据都在请求之间重复。浏览器只想告诉服务器选择了哪个城市，而服务器只想指示应该高亮显示哪些表格行；然而，每个 HTTP 请求都是独立的，因此浏览器每次都必须解析一个完整的 HTML 文档。根本问题在于每次交互都是相同的：发送一个请求并返回一个完整的 HTML 文档。

# Blazor Server

Blazor 采用了一种不同的方法。发送到浏览器的 HTML 文档中包含一个 JavaScript 库。当 JavaScript 代码执行时，它会打开一个返回服务器的 HTTP 连接并保持连接开启，随时准备响应用户交互。例如，当用户使用 `select` 元素选择一个值时，所选内容的详细信息会被发送到服务器，服务器仅响应需要对现有 HTML 进行的更改，如图 33-3 所示。

![](img/338050_9_En_33_Fig3_HTML.png)

图 33-3 与 Blazor 交互

持久的 HTTP 连接最大限度地减少了延迟，而仅响应差异部分则减少了浏览器与服务器之间传输的数据量。

## 了解 Blazor Server 的优势

Blazor 最大的吸引力在于它基于用 C# 编写的 Razor Pages。这意味着你无需学习新的框架（如 Angular 或 React）和新的语言（如 TypeScript 或 JavaScript），就能提高效率和响应能力。Blazor 与 ASP.NET Core 的其他部分完美集成，并构建在前几章描述的功能之上，因此易于使用（尤其是与 Angular 等学习曲线陡峭的框架相比）。

## 了解 Blazor Server 的劣势

Blazor 需要现代浏览器来建立并维持其持久的 HTTP 连接。而且，由于这种连接的存在，如果连接中断，使用 Blazor 的应用程序将停止工作，这使得它们不适合在无法保证网络连接或连接速度较慢的离线场景下使用。这些问题由第 36 章描述的 Blazor WebAssembly 解决，但正如我所解释的，它也有自己的一系列限制。

## 在 Blazor Server 与 Angular/React/Vue.js 之间选择

在 Blazor 和某个 JavaScript 框架之间做决定，应取决于开发团队的经验和用户预期的网络连接状况。如果你没有 JavaScript 专业知识，也没有使用过任何 JavaScript 框架，那么你应该使用 Blazor，但前提是你能依赖良好的网络连接和现代浏览器。这使得 Blazor 成为业务线应用程序的不错选择，例如，在这些应用中，浏览器类型和网络质量可以预先确定。

如果你有 JavaScript 经验，并且正在编写面向公众的应用程序，那么你应该使用某个 JavaScript 框架，因为你无法对浏览器或网络质量做出假设。（选择哪个框架并不重要——我写过关于 Angular、React 和 Vue.js 的书，它们都非常出色。我选择框架的建议是：在每个框架中创建一个简单的应用程序，然后挑选开发模型最吸引你的那一个。）

如果你正在编写面向公众的应用程序，但没有 JavaScript 经验，那么你有两个选择。最安全的选择是坚持使用前几章描述的 ASP.NET Core 功能，并接受由此可能带来的低效率。这并非一个糟糕的选择，你仍然可以开发出高质量的应用程序。一个要求更高的选择是学习 TypeScript 或 JavaScript，以及 Angular、React 或 Vue.js 中的一种——但不要低估掌握 JavaScript 所需的时间或这些框架的复杂性。

## Blazor 入门

开始使用 Blazor 的最佳方式是直接动手实践。在接下来的章节中，我将配置应用程序以启用 Blazor，并重新创建控制器和 Razor Page 提供的功能。之后，我将回到基础，解释 Razor Components 的工作原理以及它们提供的不同功能。

### 为 Blazor Server 配置 ASP.NET Core

在使用 Blazor 之前需要进行准备工作。第一步是将服务和中间件添加到 `Program.cs` 文件中，如清单 33-3 所示。

```csharp
using Microsoft.EntityFrameworkCore;
using Advanced.Models;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllersWithViews();
builder.Services.AddRazorPages();
builder.Services.AddServerSideBlazor();
builder.Services.AddDbContext(opts => {
    opts.UseSqlServer(builder.Configuration["ConnectionStrings:PeopleConnection"]);
    opts.EnableSensitiveDataLogging(true);
});

var app = builder.Build();

app.UseStaticFiles();
app.MapControllers();
app.MapControllerRoute("controllers",
    "controllers/{controller=Home}/{action=Index}/{id?}");
app.MapRazorPages();
app.MapBlazorHub();

var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService<PeopleContext>();
SeedData.SeedDatabase(context);

app.Run();
```

清单 33-3 在 Advanced 文件夹的 `Program.cs` 文件中添加服务和中间件

`MapBlazorHub` 方法中的“hub”与 SignalR 相关，SignalR 是 ASP.NET Core 中处理持久 HTTP 请求的部分。我在本书中不直接描述 SignalR，因为它很少被直接使用，但如果你需要客户端和服务器之间的持续通信，它会很有用。详情请参见 [`https://docs.microsoft.com/en-us/aspnet/core/signalr`](https://docs.microsoft.com/en-us/aspnet/core/signalr)。对于本书——以及大多数 ASP.NET Core 应用程序——只需知道 SignalR 用于管理 Blazor 所依赖的连接就足够了。

### 将 Blazor JavaScript 文件添加到布局中

Blazor 依赖 JavaScript 代码与 ASP.NET Core 服务器通信。将清单 33-4 中所示的元素添加到 `Views/Shared` 文件夹中的 `_Layout.cshtml` 文件，以将 JavaScript 文件添加到控制器视图使用的布局中。

```html
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.Title</title>
</head>
<body>
    @RenderBody()
    <script src="_framework/blazor.server.js"></script>
    <base href="~/" />
</body>
</html>
```

清单 33-4 在 `Views/Shared` 文件夹的 `_Layout.cshtml` 文件中添加元素

`script` 元素指定了 JavaScript 文件的名称，对该文件的请求会被清单 33-3 中添加到请求管道的中间件拦截，因此无需额外的包即可将 JavaScript 代码添加到项目中。还必须添加 `base` 元素来指定应用程序的根 URL。必须将相同的元素添加到 Razor Pages 使用的布局中，如清单 33-5 所示。

```html
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.Title</title>
</head>
<body>
    <h1>Razor Page</h1>
    @RenderBody()
    <script src="_framework/blazor.server.js"></script>
    <base href="~/" />
</body>
</html>
```

清单 33-5

在 Pages 文件夹的 `_Layout.cshtml` 文件中添加元素

## 创建 Blazor 导入文件

Blazor 需要自己的导入文件来指定它使用的命名空间。很容易忘记将此文件添加到项目中，但如果没有它，Blazor 会静默失败。在 `Advanced` 文件夹中添加一个名为 `_Imports.razor` 的文件，内容如清单 33-6 所示。（如果你使用的是 Visual Studio，可以使用 Razor View imports 模板创建此文件，但请确保使用 `.razor` 文件扩展名。）

```razor
@using Microsoft.AspNetCore.Components
@using Microsoft.AspNetCore.Components.Forms
@using Microsoft.AspNetCore.Components.Routing
@using Microsoft.AspNetCore.Components.Web
@using Microsoft.JSInterop
@using Microsoft.EntityFrameworkCore
@using Advanced.Models
```

清单 33-6 Advanced 文件夹中 `_Imports.razor` 文件的内容

前五个 `@using` 表达式用于 Blazor 所需的命名空间。最后两个表达式是为了方便后续示例，因为它们允许我使用 Entity Framework Core 和 `Models` 命名空间中的类。

### 创建 Razor 组件