# 自 MVC 5 以来有何变化？

ASP.NET Core Identity 与 ASP.NET Core 的协作方式与早期版本大致相同，不过它已更新以适配服务和中间件系统，并通过依赖注入提供了更多可用组件。如第 30 章所述，可以基于策略和资源检查来执行复杂的授权操作。

表 28-2 总结了本章内容。

## 表 28-2. 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 向项目添加 Identity | 添加 ASP.NET Identity Core 和 Entity Framework Core 的包及中间件，创建用户类和数据库上下文类，并创建数据库迁移 | 1–15 |
| 读取用户数据 | 使用上下文类查询 Identity 数据库 | 16–17 |
| 创建用户账户 | 调用 `UserManager.CreateAsync` 方法 | 18–20 |
| 更改默认密码策略 | 在 `Startup` 类中设置密码选项 | |
| 实现自定义密码验证 | 实现 `IPasswordValidator` 接口或继承 `PasswordValidator` 类 | 22–24 |
| 更改账户验证策略 | 在 `Startup` 类中设置用户选项 | |
| 实现自定义账户验证 | 实现 `IUserValidator` 接口或继承 `UserValidator` 类 | 26–28 |
| 删除用户账户 | 调用 `UserManager.DeleteAsync` 方法 | 29, 30 |
| 编辑用户账户 | 调用 `UserManager.UpdateAsync` 方法 | 31–33 |

## 准备示例项目

在本章中，我使用 ASP.NET Core Web 应用程序 (.NET Core) 模板创建了一个名为 `Users` 的新空项目。我将所需的 NuGet 包添加到了 `project.json` 文件的 `dependencies` 部分，并在 `tools` 部分设置了 Razor 工具，如清单 28-1 所示。我移除了本章不需要的部分。

我将单独添加 Identity 所需的包，以强调通用 MVC 开发所需的包与身份验证和授权所需的包之间的区别。

```
{
"dependencies": {
"Microsoft.NETCore.App": {
"version": "1.0.0",
"type": "platform"
},
"Microsoft.AspNetCore.Diagnostics": "1.0.0",
"Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
"Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
"Microsoft.Extensions.Logging.Console": "1.0.0",
"Microsoft.AspNetCore.Mvc": "1.0.0",
"Microsoft.AspNetCore.StaticFiles": "1.0.0",
"Microsoft.AspNetCore.Razor.Tools": {
"version": "1.0.0-preview2-final",
"type": "build"
}
},
"tools": {
"Microsoft.AspNetCore.Razor.Tools": "1.0.0-preview2-final",
"Microsoft.AspNetCore.Server.IISIntegration.Tools": "1.0.0-preview2-final"
},
"frameworks": {
"netcoreapp1.0": {
"imports": ["dotnet5.6","portable-net45+win8"]
}
},
"buildOptions": {
"emitEntryPoint": true, "preserveCompilationContext": true
},
"runtimeOptions": {
"configProperties": { "System.GC.Server": true }
}
}
```

**清单 28-1.** 在 `project.json` 文件中添加包

清单 28-2 展示了 `Startup` 类，它配置了 NuGet 包提供的功能。

```
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
namespace Users {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```

**清单 28-2.** `Startup.cs` 文件的内容

### 创建控制器和视图

我创建了 `Controllers` 文件夹，添加了一个名为 `HomeController.cs` 的类文件，并定义了清单 28-3 中所示的控制器。我将使用此控制器来描述用户账户和数据的详细信息，`Index` 操作方法通过 `View` 方法将字典值传递给默认视图。

```
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
namespace Users.Controllers {
public class HomeController : Controller {
public ViewResult Index() =>
View(new Dictionary<string, string>
{["Placeholder"] = "Placeholder" });
}
}
```

**清单 28-3.** `Controllers` 文件夹中 `HomeController.cs` 文件的内容

为了给控制器提供视图，我创建了 `Views/Home` 文件夹，并添加了一个名为 `Index.cshtml` 的视图文件，其标记如清单 28-4 所示。

```
@model Dictionary<string, string>
<h1>用户详情</h1>
<table>
@foreach (var kvp in Model) {
<tr><td>@kvp.Key</td><td>@kvp.Value</td></tr>
}
</table>
```

**清单 28-4.** `Views/Home` 文件夹中 `Index.cshtml` 文件的内容

该视图在表格中显示模型字典的内容。为了支持该视图，我创建了 `Views/Shared` 文件夹，添加了一个名为 `_Layout.cshtml` 的视图文件，其标记如清单 28-5 所示。

```
<!DOCTYPE html>
<html>
<head>
<title>用户</title>
</head>
<body>
@RenderBody()
</body>
</html>
```

**清单 28-5.** `Views/Shared` 文件夹中 `_Layout.cshtml` 文件的内容

该视图依赖于 Bootstrap CSS 包来设置 HTML 元素的样式。为了将 Bootstrap 添加到项目中，我使用了 Bower 配置文件项模板创建了 `bower.json` 文件，并将 Bootstrap 包添加到了 `dependencies` 部分，如清单 28-6 所示。

```
{
"name": "asp.net",
"private": true,
"dependencies": {
"bootstrap": "3.3.6"
}
}
```

**清单 28-6.** 在 `bower.json` 文件中添加 Bootstrap 包

最后的准备工作是在 `Views` 文件夹中创建 `_ViewImports.cshtml` 文件，该文件设置了内置的标签助手以供视图使用，如清单 28-7 所示。

```
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

**清单 28-7.** `Views` 文件夹中 `_ViewImports.cshtml` 文件的内容

我做的最后一项补充是在 `Views` 文件夹中创建了一个名为 `_ViewStart.cshtml` 的视图启动文件，其内容如清单 28-8 所示。这确保了我在清单 28-5 中创建的布局将被应用程序中的所有视图使用。

```
@{
Layout = "_Layout";
}
```

**清单 28-8.** `Views` 文件夹中 `_ViewStart.cshtml` 文件的内容

启动应用程序，您将看到如图 28-1 所示的输出。

![A338050_6_En_28_Fig1_HTML.jpg](img/A338050_6_En_28_Fig1_HTML.jpg)

**图 28-1.** 运行示例应用程序

## 设置 ASP.NET Core Identity

设置 Identity 的过程几乎涉及应用程序的每个部分，需要新的模型类、配置更改，以及支持身份验证和授权操作的控制器和操作。在接下来的部分中，我将逐步介绍在基本配置中设置 Identity 的过程，以展示所涉及的不同步骤。在应用程序中使用 Identity 的方式有很多种，我在本章中使用的配置遵循最简单、最常用的选项。

### 向应用程序添加 Identity 包

使用空模板时，Visual Studio 不会将 ASP.NET Core Identity 或 Entity Framework Core 包添加到新项目中，必须手动添加。在清单 28-9 中，我将所需的 NuGet 包添加到了 `project.json` 文件中。



```json
{
  "dependencies": {
    "Microsoft.NETCore.App": {
      "version": "1.0.0",
      "type": "platform"
    },
    "Microsoft.AspNetCore.Diagnostics": "1.0.0",
    "Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
    "Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
    "Microsoft.Extensions.Logging.Console": "1.0.0",
    "Microsoft.AspNetCore.Mvc": "1.0.0",
    "Microsoft.AspNetCore.StaticFiles": "1.0.0",
    "Microsoft.AspNetCore.Razor.Tools": {
      "version": "1.0.0-preview2-final",
      "type": "build"
    },
    "Microsoft.Extensions.Configuration": "1.0.0",
    "Microsoft.Extensions.Configuration.Json": "1.0.0",
    "Microsoft.AspNetCore.Identity.EntityFrameworkCore": "1.0.0",
    "Microsoft.EntityFrameworkCore.SqlServer": "1.0.0",
    "Microsoft.EntityFrameworkCore.Tools": "1.0.0-preview2-final"
  },
  "tools": {
    "Microsoft.AspNetCore.Razor.Tools": "1.0.0-preview2-final",
    "Microsoft.AspNetCore.Server.IISIntegration.Tools": "1.0.0-preview2-final",
    "Microsoft.EntityFrameworkCore.Tools": "1.0.0-preview2-final"
  },
  "frameworks": {
    "netcoreapp1.0": {
      "imports": [ "dotnet5.6", "portable-net45+win8" ]
    }
  },
  "buildOptions": {
    "emitEntryPoint": true,
    "preserveCompilationContext": true
  },
  "runtimeOptions": {
    "configProperties": { "System.GC.Server": true }
  }
}
```
*清单 28-9：在 `project.json` 文件中添加 Identity 包*

这些包将 ASP.NET Core Identity 和 Entity Framework Core 添加到项目中。对 `tools` 部分的补充安装了设置数据库所需的命令行工具，该数据库用于存储 Identity 数据，稍后我将进行此操作。

## 创建用户类

下一步是定义一个类来表示应用程序中的用户，这被称为用户类。用户类派生自 `IdentityUser`，该类定义在 `Microsoft.AspNetCore.Identity.EntityFrameworkCore` 命名空间中。`IdentityUser` 提供了基本的用户表示，可以通过向派生类添加属性来扩展它，我将在第 30 章中对此进行描述。表 28-3 显示了 `IdentityUser` 定义的最有用的内置属性，其中包括我在本章中使用的属性。

**表 28-3：`IdentityUser` 类定义的属性**

| 名称 | 描述 |
| --- | --- |
| `Id` | 此属性包含用户的唯一 ID。 |
| `UserName` | 此属性返回用户的用户名。 |
| `Claims` | 此属性返回用户的声明集合，我将在第 30 章中对此进行描述。 |
| `Email` | 此属性包含用户的电子邮件地址。 |
| `Logins` | 此属性返回用户的登录信息集合，用于第三方身份验证，如第 30 章所述。 |
| `PasswordHash` | 此属性返回用户密码的哈希形式，我将在“实现编辑功能”部分中使用它。 |
| `Roles` | 此属性返回用户所属的角色集合，我将在第 29 章中对此进行描述。 |
| `PhoneNumber` | 此属性返回用户的电话号码。 |
| `SecurityStamp` | 此属性返回一个值，当用户身份发生变化时（例如密码更改），该值会随之改变。 |

各个属性目前并不重要。重要的是 `IdentityUser` 类提供了对用户基本信息的访问：用户名、电子邮件、电话号码、密码哈希、角色成员身份等。如果我想存储关于用户的任何额外信息，我必须向从 `IdentityUser` 派生的类中添加属性，这些属性将用于表示我的应用程序中的用户。

为了为我的应用程序创建用户类，我创建了 `Models` 文件夹，并添加了一个名为 `AppUserModels.cs` 的类文件，用于创建 `AppUser` 类，如清单 28-10 所示。

```csharp
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
namespace Users.Models {
    public class AppUser : IdentityUser {
        // 基本的 Identity 安装不需要额外的成员
    }
}
```
*清单 28-10：`Models` 文件夹中 `AppUser.cs` 文件的内容*

目前我需要做的就这些，不过我会在第 30 章中回到这个类，届时我将向你展示如何添加特定于应用程序的用户数据属性。

## 配置视图导入

虽然与设置 ASP.NET Core Identity 没有直接关系，但我将在下一节中在视图中使用 `AppUser` 对象。为了简化视图的编写，我将 `Users.Models` 命名空间添加到了视图导入文件中，如清单 28-11 所示。

```csharp
@using Users.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```
*清单 28-11：在 `_ViewImports.cshtml` 文件中添加命名空间*

## 创建数据库上下文类

下一步是创建一个 Entity Framework Core 数据库上下文类，该类对 `AppUser` 类进行操作。上下文类派生自 `IdentityDbContext<T>`，其中 `T` 是用户类（在示例项目中为 `AppUser`）。我在 `Models` 文件夹中添加了一个名为 `AppIdentityDbContext.cs` 的类文件，并定义了如清单 28-12 所示的类。

```csharp
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore;
namespace Users.Models {
    public class AppIdentityDbContext : IdentityDbContext {
        public AppIdentityDbContext(DbContextOptions options)
            : base(options) { }
    }
}
```
*清单 28-12：`Models` 文件夹中 `AppIdentityDbContext.cs` 文件的内容*

数据库上下文类可以进行扩展，以自定义数据库的设置和使用方式，但对于一个基本的 ASP.NET Core Identity 应用程序，仅定义该类就足以开始使用，并为将来的任何自定义提供一个占位符。

> **注意：** 如果这些类的作用让你感到困惑，不必担心。如果你不熟悉 Entity Framework Core，我建议你将其视为一个黑盒。一旦基本构建块就位——你可以将它们复制到你的项目中以使其正常工作——那么你很少需要编辑它们。

## 配置数据库连接字符串设置

ASP.NET Core Identity 的第一个配置步骤是定义将用于数据库的连接字符串。惯例是将连接字符串放在 `appsettings.json` 文件中，然后在 `Startup` 类中加载该文件。我使用 ASP.NET 配置文件项模板在项目的根文件夹中创建了 `appsettings.json` 文件，并添加了如清单 28-13 所示的配置设置。

```json
{
  "Data": {
    "SportStoreIdentity": {
      "ConnectionString":
        "Server=(localdb)\\MSSQLLocalDB;Database=IdentityUsers;Trusted_Connection=True; MultipleActiveResultSets=true"
    }
  }
}
```
*清单 28-13：`appsettings.json` 文件的内容*

在连接字符串中，我指定了 `localdb` 选项，它为开发人员提供了便捷的数据库支持。对于数据库本身，我指定了名称 `IdentityUsers`。

> **注意：** 打印页面的宽度不允许对连接字符串进行合理的格式化，该字符串必须出现在一个不间断的行中。这在 Visual Studio 编辑器中效果很好，但意味着在清单中它必须跨多行显示。当你将连接字符串添加到自己的项目时，请确保它位于单行上。

有了数据库连接字符串后，我可以更新 `Startup` 类以读取配置文件并使设置可用，如清单 28-14 所示。


```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Configuration;
using Microsoft.AspNetCore.Hosting;
namespace Users {
public class Startup {
IConfigurationRoot Configuration;
public Startup(IHostingEnvironment env) {
Configuration = new ConfigurationBuilder()
.SetBasePath(env.ContentRootPath)
.AddJsonFile("appsettings.json").Build();
}
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```

*清单 28-14：在 `Startup.cs` 文件中读取应用程序设置*

清单中的更改加载了 `appsettings.json` 文件，并通过 `Configuration` 属性呈现其内容。在下一节设置 ASP.NET Core Identity 服务和中间件时，我将使用该属性。

## 配置 Identity 服务和中间件

设置 Identity 的最后一步是向 `Startup` 类添加服务和中间件，将 Identity 挂接到请求处理管道中，并提供应用程序其他部分用于用户管理的功能。清单 28-15 展示了所需的更改。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Configuration;
using Microsoft.AspNetCore.Hosting;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Users.Models;
namespace Users {
public class Startup {
IConfigurationRoot Configuration;
public Startup(IHostingEnvironment env) {
Configuration = new ConfigurationBuilder()
.SetBasePath(env.ContentRootPath)
.AddJsonFile("appsettings.json").Build();
}
public void ConfigureServices(IServiceCollection services) {
services.AddDbContext(options =>
options.UseSqlServer(
Configuration["Data:SportStoreIdentity:ConnectionString"]));
services.AddIdentity()
.AddEntityFrameworkStores();
services.AddMvc();
}
public void Configure(IApplicationBuilder app) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseIdentity();
app.UseMvcWithDefaultRoute();
}
}
}
```

*清单 28-15：在 `Startup.cs` 文件中配置 ASP.NET Core Identity 服务和中间件*

创建基本的 ASP.NET Core Identity 安装需要三组更改。第一步是设置 Entity Framework (EF) Core，它为 MVC 应用程序提供数据访问服务。

```csharp
...
services.AddDbContext(options =>
options.UseSqlServer(Configuration["Data:SportStoreIdentity:ConnectionString"]));
...
```

`AddDbContext` 方法添加了 EF 所需的服务，而 `UseSqlServer` 则设置了使用 Microsoft SQL Server 存储数据所需的支持。`AddDbContext` 方法允许我应用之前创建的数据库上下文类，并指定它将由 SQL Server 数据库支持，其连接字符串从应用程序的配置中获取（对于示例应用程序，这意味着 `appsettings.json` 文件）。

我还需要设置 ASP.NET Core Identity 的服务，具体操作如下：

```csharp
...
services.AddIdentity()
.AddEntityFrameworkStores();
...
```

`AddIdentity` 方法具有类型参数，用于指定表示用户的类和表示角色的类。我为用户指定了 `AppUser` 类，为角色指定了内置的 `IdentityRole` 类。`AddEntityFrameworkStores` 方法指定 Identity 应使用 Entity Framework Core 来存储和检索其数据，并使用我之前创建的数据库上下文类。对 `Startup` 类的最后一项更改是将 ASP.NET Core Identity 添加到请求处理管道中，这允许用户凭据基于 Cookie 或 URL 重写与请求关联，这意味着用户账户的详细信息不会直接包含在发送到应用程序或由其生成的 HTTP 请求中。

```csharp
...
app.UseIdentity();
...
```

## 创建 Identity 数据库

几乎所有内容都已就绪，剩下的唯一步骤是实际创建用于存储 Identity 数据的数据库。从 Visual Studio 的“工具”➤“NuGet 包管理器”菜单中打开“包管理器控制台”，然后运行以下命令：

```
Add-Migration Initial
```

正如我在为 SportsStore 应用程序设置数据库时所解释的，Entity Framework Core 通过一个称为迁移的功能来管理数据库架构的更改。当您修改用于生成架构的模型类时，可以生成一个包含更新数据库所需 SQL 命令的迁移文件。该命令会创建用于为 Identity 设置数据库的迁移文件。

命令完成后，您将在解决方案资源管理器中看到一个 `Migrations` 文件夹。如果检查文件内容，您可以看到将用于创建初始数据库的 SQL 命令。要使用迁移文件创建数据库，请运行以下命令：

```
Update-Database
```

该过程可能需要一些时间才能完成，但命令执行完毕后，数据库将创建完成并可供使用。

## 使用 ASP.NET Core Identity

既然基本设置已经完成，我可以开始使用 ASP.NET Core Identity 为示例应用程序添加用户管理支持。在接下来的章节中，我将演示如何使用 Identity API 创建允许集中管理用户的管理工具。

集中式用户管理工具在几乎所有应用程序中都很有用，即使是那些允许用户自行创建和管理账户的应用程序也是如此。例如，总会有一些客户需要批量创建账户，以及需要检查和调整用户数据的技术支持问题。从本章的角度来看，管理工具之所以有用，是因为它们将许多基本的用户管理功能整合到少量的类中，使其成为演示 ASP.NET Core Identity 基本功能的有用示例。

### 枚举用户账户

本节的起点是枚举数据库中的所有用户账户，这将使我能够看到稍后添加到应用程序中的代码的效果。我首先在 `Controllers` 文件夹中添加一个名为 `AdminController.cs` 的类文件，并使用它来定义清单 28-16 中所示的控制器，我将使用该控制器来定义我的用户管理功能。

```csharp
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;
using Users.Models;
namespace Users.Controllers {
public class AdminController : Controller {
private UserManager userManager;
public AdminController(UserManager usrMgr) {
userManager = usrMgr;
}
public ViewResult Index() => View(userManager.Users);
}
}
```

*清单 28-16：`Controllers` 文件夹中 `AdminController.cs` 文件的内容*


