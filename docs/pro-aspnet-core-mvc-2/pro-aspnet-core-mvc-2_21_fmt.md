# 28. Identity 入门

`ASP.NET Core Identity` 是微软提供的一个 API，用于在 ASP.NET 应用程序中管理用户。在本章中，我将演示设置 `ASP.NET Core Identity` 并创建一个简单的用户管理工具的过程，该工具用于管理存储在数据库中的单个用户账户。

`ASP.NET Core Identity` 支持其他类型的用户账户，例如使用 Active Directory 存储的账户，但我不对其进行描述，因为它们在企业外部并不常用（在企业内部，Active Directory 的实现往往非常复杂，以至于我很难提供有用的通用示例）。

> **注意**
>
> 本章需要为 `Visual Studio` 安装 `SQL Server LocalDB` 功能。你可以通过运行 `Visual Studio` 安装程序，并从`单个组件`部分安装`SQL Server Express 2016 LocalDB`选项来添加 `LocalDB`。

在第 29 章中，我将向你展示如何使用这些用户账户执行身份验证和授权；在第 30 章中，我将展示如何超越基础知识并应用一些高级技术。表 28-1 展示了 `ASP.NET Core Identity` 的上下文。

**表 28-1. ASP.NET Core Identity 的上下文**

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | `ASP.NET Core Identity` 是一个用于管理用户并通过 `Entity Framework Core` 将用户数据存储在关系数据库等存储库中的 API。 |
| 它为什么有用？ | 用户管理是大多数应用程序的重要功能，`ASP.NET Core Identity` 提供了一个现成且经过充分测试的平台，无需你为常用功能创建自定义版本。 |
| 如何使用它？ | Identity 通过添加到 `Startup` 类的服务和中间件，以及充当应用程序与 Identity 功能之间桥梁的类来使用。 |
| 是否有任何陷阱或限制？ | 微软通过使 Identity 变得极其灵活和可配置，来弥补早期 ASP.NET 用户管理 API 的不灵活性，但这可能导致难以确定哪些功能是可行的以及你需要什么。本书仅触及这个深层复杂系统的皮毛。 |
| 是否有替代方案？ | 你可以实现自己的 API，但这工作量很大，并且除非小心处理，否则容易产生安全漏洞。 |

表 28-2 总结了本章内容。

**表 28-2. 本章总结**

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 向项目添加 Identity | 添加 `ASP.NET Identity Core` 和 `Entity Framework Core` 的中间件，创建用户类和数据库上下文类，并创建数据库迁移 | 1–13 |
| 读取用户数据 | 使用上下文类查询 Identity 数据库 | 14–15 |
| 创建用户账户 | 调用 `UserManager.CreateAsync` 方法 | 16–18 |
| 更改默认密码策略 | 在 `Startup` 类中设置密码选项 | |
| 实现自定义密码验证 | 实现 `IPasswordValidator` 接口或继承 `PasswordValidator` 类 | 20–22 |
| 更改账户验证策略 | 在 `Startup` 类中设置用户选项 | |
| 实现自定义账户验证 | 实现 `IUserValidator` 接口或继承 `UserValidator` 类 | 24–26 |
| 删除用户账户 | 调用 `UserManager.DeleteAsync` 方法 | 27, 28 |
| 编辑用户账户 | 调用 `UserManager.UpdateAsync` 方法 | 29–31 |

## 准备示例项目

对于本章，我使用了 `ASP.NET Core Web 应用程序 (.NET Core)` 模板创建了一个名为 `Users` 的新空项目。示例应用程序需要 `Entity Framework Core` 命令行工具，必须通过手动编辑 `csproj` 文件将其添加到项目中。右键单击解决方案资源管理器中的 `Users` 项目项，选择编辑 `Users.csproj` 文件，并添加清单 28-1 中所示的元素。

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>netcoreapp2.0</TargetFramework>
  </PropertyGroup>
</Project>
```

**清单 28-1. 在 Users 文件夹的 Users.csproj 文件中添加包**

清单 28-2 显示了 `Startup` 类，它设置了 MVC 框架并启用了对开发有用的中间件组件，如第 14 章所述。

```csharp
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

**清单 28-2. Users 文件夹中 Startup.cs 文件的内容**

## 创建控制器和视图

我创建了 `Controllers` 文件夹，添加了一个名为 `HomeController.cs` 的类文件，并定义了清单 28-3 中所示的控制器。我将使用此控制器来描述用户账户和数据的详细信息，`Index` 操作方法通过 `View` 方法将一个字典值传递给默认视图。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;

namespace Users.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() =>
            View(new Dictionary<string, string> {["Placeholder"] = "Placeholder" });
    }
}
```

**清单 28-3. Controllers 文件夹中 HomeController.cs 文件的内容**

为了给控制器提供视图，我创建了 `Views/Home` 文件夹，并添加了一个名为 `Index.cshtml` 的视图文件，其标记如清单 28-4 所示。

```html
@model Dictionary<string, string>
<h1>User Details</h1>
<table>
    @foreach (var kvp in Model) {
        <tr><td>@kvp.Key</td><td>@kvp.Value</td></tr>
    }
</table>
```

**清单 28-4. Views/Home 文件夹中 Index.cshtml 文件的内容**

该视图在表格中显示模型字典的内容。为了支持该视图，我创建了 `Views/Shared` 文件夹，添加了一个名为 `_Layout.cshtml` 的视图文件，其标记如清单 28-5 所示。

```html
<!DOCTYPE html>
<html>
<head>
    <title>Users</title>
</head>
<body>
    @RenderBody()
</body>
</html>
```

**清单 28-5. Views/Shared 文件夹中 _Layout.cshtml 文件的内容**

该视图依赖于 `Bootstrap` CSS 包来设置 HTML 元素的样式。为了将 `Bootstrap` 添加到项目中，我使用了 `Bower` 配置文件项模板创建了 `bower.json` 文件，并将 `Bootstrap` 包添加到 `dependencies` 部分，如清单 28-6 所示。

```
{
    "name": "asp.net",
    "private": true,
    "dependencies": {
        "bootstrap": "4.0.0-alpha.6"
    }
}
```

**清单 28-6. 在 Users 文件夹的 `bower.json` 文件中添加 Bootstrap 包**

最后的准备工作是在 `Views` 文件夹中创建 `_ViewImports.cshtml` 文件，该文件设置内置的标签助手以供视图使用，如清单 28-7 所示。

```
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

**清单 28-7. Views 文件夹中 `_ViewImports.cshtml` 文件的内容**

我最后添加的操作是在 `Views` 文件夹中创建了一个名为 `_ViewStart.cshtml` 的视图启动文件，其内容如清单 28-8 所示。这确保了我之前在清单 28-7 中创建的布局将被应用程序中的所有视图使用。

```
@{
Layout = "_Layout";
}
```

**清单 28-8. Views 文件夹中 `_ViewStart.cshtml` 文件的内容**

启动应用程序，你将看到如图 28-1 所示的输出。

![A338050_7_En_28_Fig1_HTML.jpg](img/A338050_7_En_28_Fig1_HTML.jpg)

**图 28-1. 运行示例应用程序**

## 设置 ASP.NET Core Identity

设置 Identity 的过程几乎涉及应用程序的每个部分，需要新的模型类、配置更改以及支持身份验证和授权操作的控制器和操作。在接下来的章节中，我将逐步介绍在基本配置中设置 Identity 的过程，以展示所涉及的不同步骤。在应用程序中使用 Identity 有很多不同的方式，我在本章中使用的配置遵循最简单和最常用的选项。

### 创建用户类

第一步是定义一个类来表示应用程序中的用户，这被称为用户类。用户类派生自 `IdentityUser`，它定义在 `Microsoft.AspNetCore.Identity` 命名空间中。`IdentityUser` 提供了基本的用户表示，可以通过向派生类添加属性来扩展，我将在第 30 章中描述。表 28-3 显示了 `IdentityUser` 定义的最有用的内置属性，包括我在本章中使用的那些。

**表 28-3. IdentityUser 类定义的属性**

| 名称 | 描述 |
| --- | --- |
| `Id` | 此属性包含用户的唯一 ID。 |
| `UserName` | 此属性返回用户的用户名。 |
| `Claims` | 此属性返回用户的声明集合，我将在第 30 章中描述。 |
| `Email` | 此属性包含用户的电子邮件地址。 |
| `Logins` | 此属性返回用户的登录信息集合，用于第三方身份验证，如第 30 章所述。 |
| `PasswordHash` | 此属性返回用户密码的哈希形式，我将在“实现编辑功能”部分使用它。 |
| `Roles` | 此属性返回用户所属的角色集合，我将在第 29 章中描述。 |
| `PhoneNumber` | 此属性返回用户的电话号码。 |
| `SecurityStamp` | 此属性返回一个值，当用户身份被更改时（例如密码更改），该值会发生变化。 |

各个属性目前并不重要。重要的是 `IdentityUser` 类提供了对用户基本信息的访问：用户名、电子邮件、电话号码、密码哈希、角色成员资格等。如果我想存储关于用户的任何额外信息，我必须向从 `IdentityUser` 派生的类添加属性，该类将用于表示我的应用程序中的用户。

为了为我的应用程序创建用户类，我创建了 `Models` 文件夹并添加了一个名为 `AppUserModels.cs` 的类文件，我用它来创建 `AppUser` 类，如清单 28-9 所示。

```
using Microsoft.AspNetCore.Identity;
namespace Users.Models {
public class AppUser : IdentityUser {
// no additional members are required
// for basic Identity installation
}
}
```

**清单 28-9. Models 文件夹中 `AppUser.cs` 文件的内容**

目前这就是我需要做的全部，不过我将在第 30 章中回到这个类，届时我将向你展示如何添加特定于应用程序的用户数据属性。

### 配置视图导入

虽然与设置 ASP.NET Core Identity 没有直接关系，但我将在下一节中在视图中处理 `AppUser` 对象。为了使编写视图更简单，我将 `Users.Models` 命名空间添加到了视图导入文件中，如清单 28-10 所示。

```
@using Users.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

**清单 28-10. 在 Views 文件夹的 `_ViewImports.cshtml` 文件中添加命名空间**

### 创建数据库上下文类

下一步是创建一个 Entity Framework Core 数据库上下文类，该类对 `AppUser` 类进行操作。上下文类派生自 `IdentityDbContext<T>`，其中 `T` 是用户类（在示例项目中是 `AppUser`）。我向 `Models` 文件夹添加了一个名为 `AppIdentityDbContext.cs` 的类文件，并定义了如清单 28-11 所示的类。

```
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore;
namespace Users.Models {
public class AppIdentityDbContext : IdentityDbContext {
public AppIdentityDbContext(DbContextOptions options)
: base(options) { }
}
}
```

**清单 28-11. Models 文件夹中 `AppIdentityDbContext.cs` 文件的内容**

数据库上下文类可以扩展以自定义数据库的设置和使用方式，但对于一个基本的 ASP.NET Core Identity 应用程序，仅定义该类就足以开始，并为将来的任何自定义提供一个占位符。

> **注意**：如果这些类的作用让你感到困惑，请不要担心。如果你不熟悉 Entity Framework Core，我建议你将其视为一个黑盒。一旦基本构建块就位——你可以将它们复制到你的项目中使其工作——你很少需要编辑它们。

### 配置数据库连接字符串设置

ASP.NET Core Identity 的第一个配置步骤是定义将用于数据库的连接字符串。惯例是将连接字符串放在 `appsettings.json` 文件中，然后在应用程序启动时加载该文件，并可以在 `Startup` 类中访问，如第 14 章所述。我使用 ASP.NET 配置文件项模板在项目的根文件夹中创建了 `appsettings.json` 文件，并添加了如清单 28-12 所示的配置设置。

```
{
"Data": {
"SportStoreIdentity": {
"ConnectionString":
"Server=(localdb)\\MSSQLLocalDB;Database=IdentityUsers;Trusted_Connection=True; MultipleActiveResultSets=true"
}
}
}
```

**清单 28-12. Users 文件夹中 `appsettings.json` 文件的内容**

在连接字符串中，我指定了 `localdb` 选项，它为开发人员提供了方便的数据库支持。对于数据库本身，我指定了名称 `IdentityUsers`。

> **注意**：打印页面的宽度不允许对连接字符串进行合理的格式化，它必须出现在一个不间断的单行中。这在 Visual Studio 编辑器中效果很好，但意味着它必须在清单中跨越多行。当你将连接字符串添加到自己的项目时，请确保它位于单行上。

有了数据库连接字符串，我可以更新 `Startup` 类以接收配置数据，如清单 28-13 所示。
```

```markdown
# 在 `Users` 文件夹的 `Startup.cs` 文件中读取应用程序设置

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Configuration;
using Microsoft.AspNetCore.Identity;
using Microsoft.EntityFrameworkCore;
using Users.Models;
namespace Users {
public class Startup {
public Startup(IConfiguration configuration) =>
Configuration = configuration;
public IConfiguration Configuration { get; }
public void ConfigureServices(IServiceCollection services) {
services.AddDbContext(options =>
options.UseSqlServer(
Configuration["Data:SportStoreIdentity:ConnectionString"]));
services.AddIdentity()
.AddEntityFrameworkStores()
.AddDefaultTokenProviders();
services.AddMvc();
}
public void Configure(IApplicationBuilder app) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseAuthentication();
app.UseMvcWithDefaultRoute();
}
}
}
```

要创建基本的 ASP.NET Core Identity 安装，需要三组更改。第一步是设置 Entity Framework (EF) Core，它为 MVC 应用程序提供数据访问服务。

```csharp
...
services.AddDbContext(options =>
options.UseSqlServer(Configuration["Data:SportStoreIdentity:ConnectionString"]));
...
```

`AddDbContext` 方法添加了 Entity Framework Core 所需的服务，而 `UseSqlServer` 方法则设置了使用 Microsoft SQL Server 存储数据所需的支持。`AddDbContext` 方法允许我应用之前创建的数据库上下文类，并指定它将由一个 SQL Server 数据库支持，其连接字符串从应用程序的配置中获取（对于示例应用程序，这意味着 `appsettings.json` 文件）。

我还需要设置 ASP.NET Core Identity 的服务，具体操作如下：

```csharp
...
services.AddIdentity()
.AddEntityFrameworkStores()
.AddDefaultTokenProviders();
...
```

`AddIdentity` 方法具有类型参数，用于指定表示用户的类和表示角色的类。我指定了 `AppUser` 类作为用户类，以及内置的 `IdentityRole` 类作为角色类。`AddEntityFrameworkStores` 方法指定 Identity 应使用 Entity Framework Core 来存储和检索其数据，并使用我之前创建的数据库上下文类。`AddDefaultTokenProviders` 方法使用默认配置来支持需要令牌的操作，例如更改密码。

对 `Startup` 类的最后一项更改是将 ASP.NET Core Identity 添加到请求处理管道中，这允许将用户凭据与基于 Cookie 或 URL 重写的请求关联起来，这意味着用户账户的详细信息不会直接包含在发送到应用程序的 HTTP 请求或它生成的响应中。

```csharp
...
app.UseAuthentication();
...
```

## 创建 Identity 数据库

几乎所有内容都已就绪，剩下的唯一步骤是实际创建用于存储 Identity 数据的数据库。打开一个新的命令提示符或 PowerShell 窗口，导航到 `Users` 项目文件夹（包含 `Startup.cs` 文件的文件夹），然后运行以下命令：

```
dotnet ef migrations add Initial
```

正如我在为 SportsStore 应用程序设置数据库时所解释的，Entity Framework Core 通过一个称为迁移的功能来管理数据库架构的更改。当你修改用于生成架构的模型类时，可以生成一个包含更新数据库所需 SQL 命令的迁移文件。该命令将创建用于为 Identity 设置数据库的迁移文件。

当 `dotnet ef` 命令完成后，你将在解决方案资源管理器中看到一个 `Migrations` 文件夹。如果你检查文件的内容，可以看到将用于创建初始数据库的 SQL 命令。要使用迁移文件创建数据库，请运行以下命令：

```
dotnet ef database update
```

该过程可能需要一些时间才能完成，但一旦命令执行完毕，数据库就已创建并准备好使用。

## 使用 ASP.NET Core Identity

既然基本设置已经完成，我可以开始使用 ASP.NET Core Identity 来为示例应用程序添加用户管理支持。在接下来的部分中，我将演示如何使用 Identity API 创建允许集中管理用户的管理工具。

集中式用户管理工具在几乎所有应用程序中都很有用，即使是那些允许用户创建和管理自己账户的应用程序也是如此。例如，总会有一些客户需要批量创建账户，以及需要检查和调整用户数据的支持问题。从本章的角度来看，管理工具之所以有用，是因为它们将许多基本的用户管理功能整合到少量的类中，使其成为演示 ASP.NET Core Identity 基本功能的有用示例。

### 枚举用户账户

本节的起点是枚举数据库中的所有用户账户，这将使我能够看到稍后添加到应用程序中的代码的效果。我首先在 `Controllers` 文件夹中添加了一个名为 `AdminController.cs` 的类文件，并使用它来定义列表 28-14 中所示的控制器，我将使用该控制器来定义我的用户管理功能。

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

**列表 28-14.** `Controllers` 文件夹中 `AdminController.cs` 文件的内容

`Index` 操作方法枚举了由 `Identity` 系统管理的用户；当然，目前还没有任何用户，但很快就会有。对用户数据的访问是通过控制器构造函数接收并通过依赖注入提供的 `UserManager<AppUser>` 对象进行的。

有了 `UserManager<AppUser>` 对象，我可以开始查询数据存储。`Users` 属性返回用户对象的枚举——在此应用程序中是 `AppUser` 类的实例——可以使用 LINQ 进行查询和操作。在操作方法中，我将 `Users` 属性的值（它将枚举数据库中的所有用户）传递给 `View` 方法，以便我可以显示账户详细信息。为了给操作方法提供视图，我创建了 `Views/Admin` 文件夹，在其中添加了一个名为 `Index.cshtml` 的文件，并应用了列表 28-15 中所示的标记。

```html
@model IEnumerable
用户账户

ID 姓名电子邮件
@if (Model.Count() == 0) {
没有用户账户
} else {
foreach (AppUser user in Model) {

@user.Id
@user.UserName
@user.Email

}
}
```

创建
```

**列表 28-15.** `Views/Admin` 文件夹中 `Index.cshtml` 文件的内容

此视图包含一个表格，每个用户占一行，列包括唯一 ID、用户名和电子邮件地址。如果数据库中没有用户，则会显示一条消息，如图 28-2 所示，你可以启动应用程序并请求 `/Admin` URL 来查看。

![A338050_7_En_28_Fig2_HTML.jpg](img/A338050_7_En_28_Fig2_HTML.jpg)

**图 28-2.** 显示（空的）用户列表

我在视图中包含了一个 `Create` 锚点元素链接（样式化为按钮），该链接指向 `Admin` 控制器上的 `Create` 操作。这将是支持添加用户的操作。

## 重置数据库

您可以通过打开 Visual Studio SQL Server 对象资源管理器窗口来查看为 Identity 创建的数据库。如果这是您第一次使用 SQL Server 对象资源管理器窗口，则需要从“工具”菜单中选择“连接到数据库”，以告知 Visual Studio 您正在使用的数据库。对于数据源，请选择 `Microsoft SQL Server`，使用 `(localdb)\mssqllocaldb` 作为服务器名称，保留“使用 Windows 身份验证”选项，然后点击“选择或输入数据库名称”字段的下拉箭头。几秒钟后，您将看到可用的 LocalDB 数据库列表，并且应该能够选择 `IdentityUsers`，这是示例应用程序的数据库。点击“确定”，SQL Server 对象资源管理器窗口中将出现一个新条目。Visual Studio 会记住该数据库，因此您只需执行此过程一次。

您可以通过在 SQL Server 对象资源管理器窗口中展开 `(localdb)\mssqllocaldb` ➤ `Databases` ➤ `IdentityUsers` 项来浏览数据库。您将看到由迁移文件创建的表，其名称类似于 `AspNetUsers` 和 `AspNetRoles`。一旦您将用户添加到数据库（我将在下一节中演示），您就可以查询数据库以查看表的内容。

要删除数据库，请在 SQL Server 对象资源管理器窗口中右键单击 `IdentityUsers` 项，然后从弹出菜单中选择“删除”。在“删除数据库”对话框中勾选两个选项，然后点击“确定”按钮删除数据库。

要重新创建数据库，请打开包管理器控制台窗口并运行以下命令：

```
dotnet ef database update
```

数据库将被重新创建，并在您下次启动应用程序时准备就绪。

## 创建用户

我将对应用程序接收的输入使用 MVC 模型验证，最简单的方法是为控制器支持的每个操作创建简单的视图模型。我在 `Models` 文件夹中添加了一个名为 `UserViewModels.cs` 的类文件，并用它来定义清单 28-16 中所示的类。

```csharp
using System.ComponentModel.DataAnnotations;

namespace Users.Models {
    public class CreateModel {
        [Required]
        public string Name { get; set; }
        [Required]
        public string Email { get; set; }
        [Required]
        public string Password { get; set; }
    }
}
```

我定义的初始模型名为 `CreateModel`，它定义了创建用户帐户所需的基本属性：用户名、电子邮件地址和密码。我使用了 `System.ComponentModel.DataAnnotations` 命名空间中的 `Required` 属性来表示模型中定义的所有三个属性都需要值。

在清单 28-17 中，我向 `Admin` 控制器添加了一对 `Create` 操作方法；它们由上一节中 `Index` 视图中的链接定位，并使用标准控制器模式为 `GET` 请求向用户呈现视图，并为 `POST` 请求处理表单数据。

```csharp
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;
using Users.Models;
using System.Threading.Tasks;

namespace Users.Controllers {
    public class AdminController : Controller {
        private UserManager<AppUser> userManager;

        public AdminController(UserManager<AppUser> usrMgr) {
            userManager = usrMgr;
        }

        public ViewResult Index() => View(userManager.Users);

        public ViewResult Create() => View();

        [HttpPost]
        public async Task<IActionResult> Create(CreateModel model) {
            if (ModelState.IsValid) {
                AppUser user = new AppUser {
                    UserName = model.Name,
                    Email = model.Email
                };
                IdentityResult result
                    = await userManager.CreateAsync(user, model.Password);
                if (result.Succeeded) {
                    return RedirectToAction("Index");
                } else {
                    foreach (IdentityError error in result.Errors) {
                        ModelState.AddModelError("", error.Description);
                    }
                }
            }
            return View(model);
        }
    }
}
```

此清单的重要部分是接受 `CreateModel` 参数的 `Create` 操作方法，当管理员提交表单数据时将调用该方法。`ModelState.IsValid` 属性用于检查数据是否包含所需的值，如果包含，则创建 `AppUser` 类的新实例并将其传递给异步 `UserManager.CreateAsync` 方法，如下所示：

```csharp
...
AppUser user = new AppUser { UserName = model.Name, Email = model.Email };
IdentityResult result = await userManager.CreateAsync(user, model.Password);
...
```

`CreateAsync` 方法的结果是一个 `IdentityResult` 对象，它通过表 28-4 中列出的属性来描述操作的结果。

**表 28-4.** `IdentityResult` 类定义的属性

| 名称 | 描述 |
| :--- | :--- |
| `Succeeded` | 如果操作成功，则返回 `true`。 |
| `Errors` | 返回一个 `IdentityError` 对象序列，描述尝试操作时遇到的错误。`IdentityError` 类提供了一个 `Description` 属性来总结问题。 |

我在 `Create` 操作方法中检查 `Succeeded` 属性，以确定是否已在数据库中创建新的用户记录。如果 `Succeeded` 属性为 `true`，则客户端被重定向到 `Index` 操作，以便显示用户列表。

```csharp
...
if (result.Succeeded) {
    return RedirectToAction("Index");
} else {
    foreach (IdentityError error in result.Errors) {
        ModelState.AddModelError("", error.Description);
    }
}
...
```

如果 `Succeeded` 属性为 `false`，则枚举 `Errors` 属性提供的 `IdentityError` 对象序列，并使用 `Description` 属性通过 `ModelState.AddModelError` 方法创建模型级验证错误，如第 27 章所述。

为了为新的操作方法提供视图，我在 `Views/Admin` 文件夹中创建了一个名为 `Create.cshtml` 的视图文件，并添加了清单 28-18 中所示的标记。

```html
@model CreateModel
<h2>Create User</h2>
<a asp-action="Create" class="btn btn-primary">Create</a>
<a asp-action="Index" class="btn btn-secondary">Cancel</a>
```

## 创建视图

这个视图没有什么特别之处——它是一个简单的表单，用于收集 MVC 将绑定到传递给 `Create` 操作方法的模型类属性的值，并且包含一个用于验证错误时的摘要。

## 测试创建功能

要测试创建新用户帐户的功能，请启动应用程序，导航到 `/Admin` URL，然后点击“创建”按钮。使用表 28-5 中的值填写表单。

**提示**

有一些用于测试的保留域名，包括 `example.com`。您可以在 [`https://tools.ietf.org/html/rfc2606`](https://tools.ietf.org/html/rfc2606) 查看完整列表。

**表 28-5. 创建示例用户的值**

| 名称 | 值 |
| :--- | :--- |
| `Name` | `Joe` |
| `Email` | `joe@example.com` |
| `Password` | `Secret123$` |

输入值后，点击 `Create` 按钮。ASP.NET Core Identity 将创建用户账户，当浏览器重定向到 `Index` 操作方法时，该账户将显示出来，如图 28-3 所示。（您会看到不同的 ID 值，因为每个用户账户的 ID 都是随机生成的。）

![A338050_7_En_28_Fig3_HTML.jpg](img/A338050_7_En_28_Fig3_HTML.jpg)

图 28-3. 添加新用户账户

再次点击 `Create` 按钮，并使用表 28-5 中的值在表单中输入相同的信息。这次提交表单时，您将通过模型验证摘要看到报告的错误，如图 28-4 所示。

![A338050_7_En_28_Fig4_HTML.jpg](img/A338050_7_En_28_Fig4_HTML.jpg)

图 28-4. 尝试创建新用户时出错

## 验证密码

最常见的需求之一，尤其是企业级应用程序，是强制执行密码策略。您可以通过运行应用程序，请求 `/Admin/Create` URL，并使用表 28-6 中的数据填充表单来查看默认策略，其中与上一节数据的重要区别在于密码字段中输入的值。

**表 28-6. 创建示例用户的值**

| 名称 | 值 |
| --- | --- |
| `Name` | `Alice` |
| `Email` | `alice@example.com` |
| `Password` | `secret` |

当您将表单提交到服务器时，`Identity` 系统会检查候选密码，如果密码不符合要求，则会生成错误，如图 28-5 所示。

![A338050_7_En_28_Fig5_HTML.jpg](img/A338050_7_En_28_Fig5_HTML.jpg)

图 28-5. 密码验证错误

您可以在 `Startup` 类中配置密码验证规则，如清单 28-19 所示。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Configuration;
using Microsoft.AspNetCore.Identity;
using Microsoft.EntityFrameworkCore;
using Users.Models;

namespace Users {
    public class Startup {
        public Startup(IConfiguration configuration) =>
            Configuration = configuration;

        public IConfiguration Configuration { get; }

        public void ConfigureServices(IServiceCollection services) {
            services.AddDbContext<ApplicationDbContext>(options =>
                options.UseSqlServer(
                    Configuration["Data:SportStoreIdentity:ConnectionString"]));

            services.AddIdentity<IdentityUser, IdentityRole>(opts => {
                opts.Password.RequiredLength = 6;
                opts.Password.RequireNonAlphanumeric = false;
                opts.Password.RequireLowercase = false;
                opts.Password.RequireUppercase = false;
                opts.Password.RequireDigit = false;
            }).AddEntityFrameworkStores<ApplicationDbContext>()
              .AddDefaultTokenProviders();

            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseAuthentication();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

清单 28-19. 在 `Users` 文件夹中的 `Startup.cs` 文件中配置密码验证

`AddIdentity` 方法可以与一个接受 `IdentityOptions` 对象的函数一起使用，该对象的 `Password` 属性返回一个 `PasswordOptions` 类的实例，该类提供了表 28-7 中描述的用于管理密码策略的属性。

**表 28-7. `PasswordOptions` 属性**

| 名称 | 描述 |
| --- | --- |
| `RequiredLength` | 此 `int` 属性用于指定密码的最小长度。 |
| `RequireNonAlphanumeric` | 将此 `bool` 属性设置为 `true` 要求密码至少包含一个非字母或数字的字符。 |
| `RequireLowercase` | 将此 `bool` 属性设置为 `true` 要求密码至少包含一个小写字符。 |
| `RequireUppercase` | 将此 `bool` 属性设置为 `true` 要求密码至少包含一个大写字符。 |
| `RequireDigit` | 将此 `bool` 属性设置为 `true` 要求密码至少包含一个数字字符。 |

在清单中，我指定密码的最小长度必须为六个字符，并禁用了其他约束。在真实项目中，您不应轻易这样做，但这有助于进行有效的演示。如果您启动应用程序，导航到 `/Admin/Create` URL，并重复提交表单，您将看到密码 `secret` 现在已被接受，并且为 Alice 创建了一个新账户，如图 28-6 所示。

![A338050_7_En_28_Fig6_HTML.jpg](img/A338050_7_En_28_Fig6_HTML.jpg)

图 28-6. 更改密码验证策略

## 实现自定义密码验证器

内置的密码验证对于大多数应用程序来说已经足够，但您可能需要实现自定义策略，尤其是在实现企业级业务线应用程序时，这些应用程序通常具有复杂的密码策略。密码验证功能由 `Microsoft.AspNetCore.Identity` 命名空间中的 `IPasswordValidator<T>` 接口定义，其中 `T` 是特定于应用程序的用户类（示例应用程序中为 `AppUser`）。

```csharp
using System.Threading.Tasks;

namespace Microsoft.AspNetCore.Identity {
    public interface IPasswordValidator<TUser> where TUser : class {
        Task<IdentityResult> ValidateAsync(UserManager<TUser> manager,
            TUser user, string password);
    }
}
```

调用 `ValidateAsync` 方法来验证密码，并通过 `UserManager` 对象（允许查询 `Identity` 数据库）、表示用户的对象以及候选密码提供上下文数据。结果是一个 `IdentityResult` 对象，如果没有验证问题，则使用静态 `Success` 属性创建该对象；否则使用静态 `Failed` 方法创建，该方法接收一个 `IdentityError` 对象数组，每个对象描述一个验证问题。

为了演示自定义验证策略的使用，我创建了 `Infrastructure` 文件夹，在其中添加了一个名为 `CustomPasswordValidator.cs` 的类文件，并使用该文件定义了清单 28-20 中所示的类。

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Identity;
using Users.Models;

namespace Users.Infrastructure {
```

## 清单 28-20. `Infrastructure`文件夹中`CustomPasswordValidator.cs`文件的内容

```csharp
public class CustomPasswordValidator : IPasswordValidator<AppUser> {

    public Task ValidateAsync(UserManager<AppUser> manager,
        AppUser user, string password) {

        List<IdentityError> errors = new List<IdentityError>();

        if (password.ToLower().Contains(user.UserName.ToLower())) {
            errors.Add(new IdentityError {
                Code = "PasswordContainsUserName",
                Description = "Password cannot contain username"
            });
        }

        if (password.Contains("12345")) {
            errors.Add(new IdentityError {
                Code = "PasswordContainsSequence",
                Description = "Password cannot contain numeric sequence"
            });
        }

        return Task.FromResult(errors.Count == 0 ?
            IdentityResult.Success : IdentityResult.Failed(errors.ToArray()));
    }
}
```

验证器类检查密码是否包含用户名，以及密码是否包含序列`12345`。在清单 28-21 中，我将`CustomPasswordValidator`类注册为`AppUser`对象的密码验证器。

## 清单 28-21. 在 Startup.cs 文件中注册自定义密码验证器

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Configuration;
using Microsoft.AspNetCore.Identity;
using Microsoft.EntityFrameworkCore;
using Users.Models;
using Users.Infrastructure;

namespace Users {
    public class Startup {
        public Startup(IConfiguration configuration) =>
            Configuration = configuration;

        public IConfiguration Configuration { get; }

        public void ConfigureServices(IServiceCollection services) {
            services.AddTransient<IPasswordValidator<AppUser>,
                CustomPasswordValidator>();

            services.AddDbContext<AppIdentityDbContext>(options =>
                options.UseSqlServer(
                    Configuration["Data:SportStoreIdentity:ConnectionString"]));

            services.AddIdentity<AppUser, IdentityRole>(opts => {
                opts.Password.RequiredLength = 6;
                opts.Password.RequireNonAlphanumeric = false;
                opts.Password.RequireLowercase = false;
                opts.Password.RequireUppercase = false;
                opts.Password.RequireDigit = false;
            }).AddEntityFrameworkStores<AppIdentityDbContext>()
              .AddDefaultTokenProviders();

            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseAuthentication();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

要测试自定义策略，请启动应用程序，请求 `/Admin/Create` URL，并使用表 28-8 中的数据值填写表单。

## 表 28-8. 创建示例用户的值

| 名称 | 值 |
| --- | --- |
| `Name` | `Bob` |
| `Email` | `bob@example.com` |
| `Password` | `bob12345` |

表中的密码同时违反了自定义类强制执行的两条验证规则，并导致出现图 28-7 所示的错误消息。

![A338050_7_En_28_Fig7_HTML.jpg](img/A338050_7_En_28_Fig7_HTML.jpg)

## 图 28-7. 使用自定义密码验证器

您还可以实现一个自定义验证策略，该策略建立在默认使用的内置类提供的基础之上。默认类名为 `PasswordValidator`，定义在 `Microsoft.AspNetCore.Identity` 命名空间中。在清单 28-22 中，我修改了自定义验证器类，使其派生自 `PasswordValidator`，并构建在其提供的基本检查之上。

## 清单 28-22. 在 CustomPasswordValidator.cs 文件中派生自内置验证器

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Identity;
using Users.Models;
using System.Linq;

namespace Users.Infrastructure {
    public class CustomPasswordValidator : PasswordValidator {
        public override async Task<IdentityResult> ValidateAsync(
            UserManager<AppUser> manager, AppUser user, string password) {

            IdentityResult result = await base.ValidateAsync(manager,
                user, password);

            List<IdentityError> errors = result.Succeeded ?
                new List<IdentityError>() : result.Errors.ToList();

            if (password.ToLower().Contains(user.UserName.ToLower())) {
                errors.Add(new IdentityError {
                    Code = "PasswordContainsUserName",
                    Description = "密码不能包含用户名"
                });
            }

            if (password.Contains("12345")) {
                errors.Add(new IdentityError {
                    Code = "PasswordContainsSequence",
                    Description = "密码不能包含数字序列"
                });
            }

            return errors.Count == 0 ? IdentityResult.Success
                : IdentityResult.Failed(errors.ToArray());
        }
    }
}
```

# 用户验证

要测试组合验证，请运行应用程序，并使用表 28-9 中的数据填充 `/Admin/Create` URL 返回的表单。

### 表 28-9. 创建示例用户的值

| 名称 | 值 |
| --- | --- |
| `Name` | `Bob` |
| `Email` | `bob@example.com` |
| `Password` | `12345` |

提交表单时，您将看到自定义和内置验证错误的组合，如图 28-8 所示。

![A338050_7_En_28_Fig8_HTML.jpg](img/A338050_7_En_28_Fig8_HTML.jpg)

### 图 28-8. 组合自定义和内置密码验证

## 验证用户详细信息

创建帐户时，还会对用户名和电子邮件地址执行验证。要查看内置验证，请启动应用程序，并使用表 28-10 中显示的数据填写 `/Admin/Create` 表单。

### 表 28-10. 创建示例用户的值

| 名称 | 值 |
| --- | --- |
| `Name` | `Bob!` |
| `Email` | `alice@example.com` |
| `Password` | `secret` |

提交表单时，您将看到图 28-9 所示的验证错误。

![A338050_7_En_28_Fig9_HTML.jpg](img/A338050_7_En_28_Fig9_HTML.jpg)

### 图 28-9. 用户帐户验证错误

可以在 `Startup` 类中使用 `IdentityOptions.User` 属性配置验证，该属性返回 `UserOptions` 类的实例。表 28-11 描述了 `UserOptions` 属性。

### 表 28-11. UserOptions 属性

| 名称 | 描述 |
| --- | --- |
| `AllowedUserNameCharacters` | 此字符串属性包含用户名中可使用的所有合法字符。默认值指定 a–z、A–Z 和 0–9 以及连字符、句点、下划线和 `@` 字符。此属性不是正则表达式，每个合法字符都必须在字符串中显式指定。 |
| `RequireUniqueEmail` | 将此 `bool` 属性设置为 `true` 要求新帐户指定之前未使用过的电子邮件地址。 |

在清单 28-23 中，我更改了应用程序的配置，以便要求唯一的电子邮件地址，并且用户名中只允许使用小写字母字符。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Configuration;
using Microsoft.AspNetCore.Identity;
using Microsoft.EntityFrameworkCore;
using Users.Models;
using Users.Infrastructure;

namespace Users {
    public class Startup {
        public Startup(IConfiguration configuration) =>
            Configuration = configuration;

        public IConfiguration Configuration { get; }

        public void ConfigureServices(IServiceCollection services) {
            services.AddTransient<IPasswordValidator<AppUser>,
                CustomPasswordValidator>();
            services.AddDbContext<AppIdentityDbContext>(options =>
                options.UseSqlServer(
                    Configuration["Data:SportStoreIdentity:ConnectionString"]));
            services.AddIdentity<AppUser, IdentityRole>(opts => {
                opts.User.RequireUniqueEmail = true;
                opts.User.AllowedUserNameCharacters = "abcdefghijklmnopqrstuvwxyz";
                opts.Password.RequiredLength = 6;
                opts.Password.RequireNonAlphanumeric = false;
                opts.Password.RequireLowercase = false;
                opts.Password.RequireUppercase = false;
                opts.Password.RequireDigit = false;
            }).AddEntityFrameworkStores<AppIdentityDbContext>()
                .AddDefaultTokenProviders();
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseAuthentication();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

清单 28-23. 在 `Startup.cs` 文件中更改用户帐户验证设置

如果您重新提交上一个测试中的数据，您将看到电子邮件地址现在会导致错误，并且名称中使用的字符仍然被拒绝，如图 28-10 所示。

![A338050_7_En_28_Fig10_HTML.jpg](img/A338050_7_En_28_Fig10_HTML.jpg)

### 图 28-10. 更改帐户验证设置

## 实现自定义用户验证

验证功能由 `IUserValidator<T>` 接口指定，该接口定义在 `Microsoft.AspNetCore.Identity` 命名空间中。

```csharp
using System.Threading.Tasks;

namespace Microsoft.AspNetCore.Identity {
    public interface IUserValidator<TUser> where TUser : class {
        Task<IdentityResult> ValidateAsync(UserManager<TUser> manager, TUser user);
    }
}
```

`ValidateAsync` 方法被调用来执行验证，并使用 `IdentityResult` 对象返回结果，该对象与用于验证密码的类是同一个。为了演示自定义验证器，我向 `Infrastructure` 文件夹添加了一个名为 `CustomUserValidator.cs` 的类，并用它定义了清单 28-24 中所示的类。

```csharp
using System.Threading.Tasks;
using Microsoft.AspNetCore.Identity;
using Users.Models;

namespace Users.Infrastructure {
    public class CustomUserValidator : IUserValidator<AppUser> {
        public Task<IdentityResult> ValidateAsync(UserManager<AppUser> manager,
            AppUser user) {
            if (user.Email.ToLower().EndsWith("@example.com")) {
                return Task.FromResult(IdentityResult.Success);
            } else {
                return Task.FromResult(IdentityResult.Failed(new IdentityError {
                    Code = "EmailDomainError",
                    Description = "Only example.com email addresses are allowed"
                }));
            }
        }
    }
}
```

清单 28-24：`Infrastructure` 文件夹中 `CustomUserValidator.cs` 文件的内容

此验证器检查电子邮件地址的域，以确保它属于 `example.com` 域。在清单 28-25 中，我将自定义类注册为 `AppUser` 对象的验证器。

```csharp
...
public void ConfigureServices(IServiceCollection services) {
    services.AddTransient<IPasswordValidator<AppUser>,
        CustomPasswordValidator>();
    services.AddTransient<IUserValidator<AppUser>,
        CustomUserValidator>();
```

services.AddDbContext(options =>

options.UseSqlServer(

Configuration["Data:SportStoreIdentity:ConnectionString"]));

services.AddIdentity(opts => {

opts.User.RequireUniqueEmail = true;

opts.User.AllowedUserNameCharacters = "abcdefghijklmnopqrstuvwxyz";

opts.Password.RequiredLength = 6;

opts.Password.RequireNonAlphanumeric = false;

opts.Password.RequireLowercase = false;

opts.Password.RequireUppercase = false;

opts.Password.RequireDigit = false;

}).AddEntityFrameworkStores()

.AddDefaultTokenProviders();

services.AddMvc();

}

...

```

## 清单 28-25：在`Startup.cs`文件中注册自定义用户验证器

要测试自定义验证器，请运行应用程序，并使用表 28-12 中所示的数据填写`/Admin/Create`表单。

### 表 28-12：创建示例用户的值

| 名称 | 值 |
| --- | --- |
| `Name` | `bob` |
| `Email` | `bob@invalid.com` |
| `Password` | `secret` |

用户名和密码通过验证，但电子邮件地址不在正确的域中。提交表单时，您将看到图 28-11 中所示的验证错误。

![A338050_7_En_28_Fig11_HTML.jpg](img/A338050_7_En_28_Fig11_HTML.jpg)

图 28-11：执行自定义用户验证

将`UserValidator<T>`类提供的内置验证与自定义验证相结合的过程遵循与验证密码相同的模式，如清单 28-26 所示。

```

using System.Collections.Generic;

using System.Linq;

using System.Threading.Tasks;

using Microsoft.AspNetCore.Identity;

using Users.Models;

namespace Users.Infrastructure {

public class CustomUserValidator : UserValidator {

public override async Task ValidateAsync(

UserManager manager,

AppUser user) {

IdentityResult result = await base.ValidateAsync(manager, user);

List errors = result.Succeeded ?

new List() : result.Errors.ToList();

if (!user.Email.ToLower().EndsWith("@example.com")) {

errors.Add(new IdentityError {

Code = "EmailDomainError",

Description = "Only example.com email addresses are allowed"

});

}

return errors.Count == 0 ? IdentityResult.Success

: IdentityResult.Failed(errors.ToArray());

}

}

}

```

## 清单 28-26：在`CustomUserValidator.cs`文件中扩展内置用户验证

## 完成管理功能

我只需要实现编辑和删除用户的功能即可完成我的管理工具。在清单 28-27 中，您可以看到我对`Views/Admin/Index.cshtml`文件所做的更改，以定位`Admin`控制器中的`Edit`和`Delete`操作。

```

@model IEnumerable

User Accounts

IDNameEmail

@if (Model.Count() == 0) {

No User Accounts

} else {

foreach (AppUser user in Model) {

@user.Id@user.UserName@user.Email

Edit

Delete

}

}

Create

```

## 清单 28-27：在`Views/Admin`文件夹中的`Index.cshtml`文件中添加编辑和删除按钮

`Delete`按钮将表单提交到`Admin`控制器上的`Delete`操作，这一点很重要，因为在更改应用程序状态时需要 POST 请求。编辑按钮是一个锚点元素，它将发送`GET`请求，因为编辑过程的第一步是显示当前数据。编辑按钮包含在表单元素中，以便 Bootstrap CSS 样式不会将它们垂直堆叠。我还向视图添加了模型验证摘要，以便可以轻松显示其余管理功能产生的任何错误。

## 实现删除功能

`UserManager<T>`类定义了一个`DeleteAsync`方法，该方法接受用户类的一个实例并将其从数据库中删除。在清单 28-28 中，您可以看到我如何使用`DeleteAsync`方法来实现`Admin`控制器的删除功能。

```

using Microsoft.AspNetCore.Identity;

using Microsoft.AspNetCore.Mvc;

using Users.Models;

using System.Threading.Tasks;

namespace Users.Controllers {

public class AdminController : Controller {

private UserManager userManager;

public AdminController(UserManager usrMgr) {

userManager = usrMgr;

}

// ...other actions omitted for brevity...

[HttpPost]

public async Task Delete(string id) {

AppUser user = await userManager.FindByIdAsync(id);

if (user != null) {

IdentityResult result = await userManager.DeleteAsync(user);

if (result.Succeeded) {

return RedirectToAction("Index");

} else {

AddErrorsFromResult(result);

}

} else {

ModelState.AddModelError("", "User Not Found");

}

return View("Index", userManager.Users);

}

private void AddErrorsFromResult(IdentityResult result) {

foreach (IdentityError error in result.Errors) {

ModelState.AddModelError("", error.Description);

}

}

}

}

```

## 清单 28-28：在`Controllers`文件夹中的`AdminController.cs`文件中删除用户

我的操作方法接收用户的唯一 ID 作为参数，并使用`FindByIdAsync`方法定位相应的用户对象，以便将其传递给`DeleteAsync`方法。`DeleteAsync`方法的结果是一个`IdentityResult`，我按照前面示例中的相同方式处理它，以确保向用户显示任何错误。您可以通过创建一个新用户，然后点击`Index`视图中其旁边出现的“删除”按钮来测试删除功能，如图 28-12 所示。

![A338050_7_En_28_Fig12_HTML.jpg](img/A338050_7_En_28_Fig12_HTML.jpg)

图 28-12：删除用户帐户

## 实现编辑功能

为了完成管理工具，我需要添加对编辑用户帐户的电子邮件地址和密码的支持。这些是目前用户定义的唯一属性，但我将在第 30 章中向您展示如何使用自定义属性扩展架构。清单 28-29 显示了我添加到`Admin`控制器的`Edit`操作方法。

```

using Microsoft.AspNetCore.Identity;

using Microsoft.AspNetCore.Mvc;

using Users.Models;

# 在`Controllers`文件夹中的`AdminController.cs`文件中编辑用户

```csharp
using System.Threading.Tasks;

namespace Users.Controllers {

public class AdminController : Controller {

private UserManager userManager;

public AdminController(UserManager usrMgr) {

userManager = usrMgr;

}

// ...other actions omitted for brevity...

[HttpPost]

public async Task Delete(string id) {

AppUser user = await userManager.FindByIdAsync(id);

if (user != null) {

IdentityResult result = await userManager.DeleteAsync(user);

if (result.Succeeded) {

return RedirectToAction("Index");

} else {

AddErrorsFromResult(result);

}

} else {

ModelState.AddModelError("", "User Not Found");

}

return View("Index", userManager.Users);

}

private void AddErrorsFromResult(IdentityResult result) {

foreach (IdentityError error in result.Errors) {

ModelState.AddModelError("", error.Description);

}

}

}

}
```

清单 28-29：在`Controllers`文件夹中的`AdminController.cs`文件中编辑用户

```csharp
using Microsoft.AspNetCore.Identity;

using Microsoft.AspNetCore.Mvc;

using Users.Models;

using System.Threading.Tasks;

namespace Users.Controllers {

    public class AdminController : Controller {

        private UserManager<AppUser> userManager;

        private IUserValidator<AppUser> userValidator;

        private IPasswordValidator<AppUser> passwordValidator;

        private IPasswordHasher<AppUser> passwordHasher;

        public AdminController(UserManager<AppUser> usrMgr,

            IUserValidator<AppUser> userValid,

            IPasswordValidator<AppUser> passValid,

            IPasswordHasher<AppUser> passwordHash) {

            userManager = usrMgr;

            userValidator = userValid;

            passwordValidator = passValid;

            passwordHasher = passwordHash;

        }

        // ...为简洁起见，省略了其他操作方法...

        public async Task<IActionResult> Edit(string id) {

            AppUser user = await userManager.FindByIdAsync(id);

            if (user != null) {

                return View(user);

            } else {

                return RedirectToAction("Index");

            }

        }

        [HttpPost]

        public async Task<IActionResult> Edit(string id, string email,

            string password) {

            AppUser user = await userManager.FindByIdAsync(id);

            if (user != null) {

                user.Email = email;

                IdentityResult validEmail

                    = await userValidator.ValidateAsync(userManager, user);

                if (!validEmail.Succeeded) {

                    AddErrorsFromResult(validEmail);

                }

                IdentityResult validPass = null;

                if (!string.IsNullOrEmpty(password)) {

                    validPass = await passwordValidator.ValidateAsync(userManager,

                        user, password);

                    if (validPass.Succeeded) {

                        user.PasswordHash = passwordHasher.HashPassword(user,

                            password);

                    } else {

                        AddErrorsFromResult(validPass);

                    }

                }

                if ((validEmail.Succeeded && validPass == null)

                    || (validEmail.Succeeded

                        && password != string.Empty && validPass.Succeeded)) {

                    IdentityResult result = await userManager.UpdateAsync(user);

                    if (result.Succeeded) {

                        return RedirectToAction("Index");

                    } else {

                        AddErrorsFromResult(result);

                    }

                }

            } else {

                ModelState.AddModelError("", "未找到用户");

            }

            return View(user);

        }

        private void AddErrorsFromResult(IdentityResult result) {

            foreach (IdentityError error in result.Errors) {

                ModelState.AddModelError("", error.Description);

            }

        }

    }

}
```

# 列表 28-29. 在 `Controllers` 文件夹的 `AdminController.cs` 文件中添加编辑操作

由 `GET` 请求定位的 `Edit` 操作使用嵌入在 `Index` 视图中的 ID 字符串来调用 `FindByIdAsync` 方法，以获取代表用户的 `AppUser` 对象。

更复杂的实现接收 `POST` 请求，其参数包括用户 ID、新电子邮件地址和密码。我必须执行几个任务来完成编辑操作。

第一个任务是验证我收到的值。目前我正在处理一个简单的用户对象——尽管我将在第 30 章向你展示如何自定义为用户存储的数据——但即便如此，我仍需要验证用户数据，以确保不违反“验证用户详细信息”和“验证密码”部分中定义的自定义策略。我首先验证电子邮件地址，具体操作如下：

```csharp
...

user.Email = email;

IdentityResult validEmail = await userValidator.ValidateAsync(userManager, user);

if (!validEmail.Succeeded) {

    AddErrorsFromResult(validEmail);

}

...

```

我在控制器构造函数中添加了对 `IUserValidator<AppUser>` 对象的依赖，以便能够验证新的电子邮件地址。请注意，我必须在执行验证之前更改 `Email` 属性的值，因为 `ValidateAsync` 方法只接受用户类的实例。

下一步是更改密码（如果提供了密码）。ASP.NET Core Identity 存储的是密码的哈希值，而不是密码本身。这是为了防止密码被盗。我的下一步是获取经过验证的密码，并生成将存储在数据库中的哈希码，以便用户能够通过身份验证，我将在第 29 章中演示这一点。

密码通过 `IPasswordHasher<AppUser>` 接口的实现转换为哈希值，该接口通过声明一个将通过依赖注入解析的构造函数参数来获得。`IPasswordHasher` 接口定义了 `HashPassword` 方法，该方法接受一个字符串参数并返回其哈希值，如下所示：

```csharp
...

if (!string.IsNullOrEmpty(password)) {

    validPass = await passwordValidator.ValidateAsync(userManager, user, password);

    if (validPass.Succeeded) {

        user.PasswordHash = passwordHasher.HashPassword(user, password);

    } else {

        AddErrorsFromResult(validPass);

    }

}

...

```

对用户类的更改在调用 `UpdateAsync` 方法之前不会存储到数据库中，如下所示：

```csharp
...

if ((validEmail.Succeeded && validPass == null) || (validEmail.Succeeded

    && password != string.Empty && validPass.Succeeded)) {

    IdentityResult result = await userManager.UpdateAsync(user);

    if (result.Succeeded) {

        return RedirectToAction("Index");

    } else {

        AddErrorsFromResult(result);

    }

}

...

```

## 创建视图

最后一个组件是视图，它将显示用户的当前值，并允许将新值提交给控制器。列表 28-30 显示了 `Edit.cshtml` 文件的内容，我在 `Views/Admin` 文件夹中创建了该文件。

```html
@model AppUser

编辑用户

密码

保存

取消

```

列表 28-30. `Views/Admin` 文件夹中 `Edit.cshtml` 文件的内容

此视图将无法更改的用户 ID 显示为静态文本，并提供一个用于编辑电子邮件地址和密码的表单，如图 28-13 所示。请注意，我没有为密码元素使用标签助手，因为用户类不包含密码信息，因为数据库中只存储了哈希值。

最后的更改是注释掉 `Startup` 类中的用户验证设置，以便使用用户名的默认字符，如列表 28-31 所示。由于数据库中的某些帐户是在我更改验证设置之前创建的，因此你将无法编辑它们，因为用户名将无法通过验证。并且由于在验证电子邮件地址时，验证会应用于整个用户对象，结果就是用户帐户无法更改。

```csharp
...

public void ConfigureServices(IServiceCollection services) {

    services.AddTransient<IPasswordValidator<AppUser>,

        CustomPasswordValidator>();

    services.AddTransient<IUserValidator<AppUser>,

        CustomUserValidator>();

    services.AddDbContext<AppIdentityDbContext>(options =>

        options.UseSqlServer(

            Configuration["Data:SportStoreIdentity:ConnectionString"]));

    services.AddIdentity<AppUser, IdentityRole>(opts => {

        opts.User.RequireUniqueEmail = true;

        //opts.User.AllowedUserNameCharacters = "abcdefghijklmnopqrstuvwxyz";

        opts.Password.RequiredLength = 6;

        opts.Password.RequireNonAlphanumeric = false;

        opts.Password.RequireLowercase = false;

        opts.Password.RequireUppercase = false;

        opts.Password.RequireDigit = false;

    }).AddEntityFrameworkStores<AppIdentityDbContext>()

        .AddDefaultTokenProviders();

    services.AddMvc();

}

...

```

列表 28-31. 在 `Users` 文件夹的 `Startup.cs` 文件中禁用自定义验证设置

要测试编辑功能，请运行应用程序，请求 `/Admin` URL，然后单击其中一个“编辑”按钮。更改电子邮件地址或输入新密码（或两者都更改），然后单击“保存”按钮以更新数据库并返回 `/Admin` URL。

![A338050_7_En_28_Fig13_HTML.jpg](img/A338050_7_En_28_Fig13_HTML.jpg)

图 28-13. 编辑用户帐户

## 总结

在本章中，我向你展示了如何创建使用 ASP.NET Core Identity 所需的配置和类，并演示了如何应用它们来创建用户管理工具。在下一章中，我将向你展示如何使用 ASP.NET Core Identity 执行身份验证和授权。

# 29. 应用 ASP.NET Core Identity

在本章中，我将向你展示如何应用 `ASP.NET Core Identity` 来验证和授权上一章创建的用户账户。表 29-1 总结了本章内容。

表 29-1. 本章总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 限制对操作方法的访问 | 应用 `Authorize` 属性 | |
| 验证用户 | 创建一个 `Account` 控制器，接收用户凭据并使用 `UserManager` 类进行检查 | 2–5 |
| 创建和管理角色 | 使用 `RoleManager` 类 | 6–10 |
| 使用角色授权对操作方法的访问 | 将用户账户添加到角色，并使用 `Authorize` 属性指定哪些角色可以访问操作方法 | 11–18 |
| 确保存在一个管理账户 | 为数据库播种以自动创建账户 | 19–24 |

### 准备示例项目

在本章中，我将继续处理我在第 28 章中创建的`Users`项目。为本章做准备，请运行应用程序，导航到`/Admin`URL，并使用`Create`按钮确保表 29-2 中的用户账户存在于数据库中。

**表 29-2. 本章所需的用户账户**

| 用户名 | 电子邮件 | 密码 |
| --- | --- | --- |
| `Joe` | `joe@example.com` | `secret123` |
| `Alice` | `alice@example.com` | `secret123` |
| `Bob` | `bob@example.com` | `secret123` |

完成后，请求`/Admin`URL 应显示用户列表，包括表 29-2 中描述的用户（如果你创建了其他用户也没关系，只要表中的用户存在即可），如图 29-1 所示。

![A338050_7_En_29_Fig1_HTML.jpg](img/A338050_7_En_29_Fig1_HTML.jpg)

**图 29-1. 运行示例应用程序**

## 验证用户

`ASP.NET Core Identity`最基本的活动是验证用户。限制对操作方法访问的关键工具是`Authorize`属性，它告诉`MVC`只应处理来自已验证用户的请求。在清单 29-1 中，我将`Authorize`属性应用于`Home`控制器的`Index`操作。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Authorization;
namespace Users.Controllers {
public class HomeController : Controller {
[Authorize]
public ViewResult Index() =>
View(new Dictionary { ["Placeholder"] = "Placeholder" });
}
}
```

**清单 29-1. 在`Controllers`文件夹中的`HomeController.cs`文件中限制访问**

如果你启动应用程序，浏览器将向默认`URL`发送请求，该请求将定位到已使用`Authorize`属性装饰的操作方法。目前用户无法验证自己，结果如图 29-2 所示的错误。

![A338050_7_En_29_Fig2_HTML.jpg](img/A338050_7_En_29_Fig2_HTML.jpg)

**图 29-2. 定位受保护的操作方法**

`Authorize`属性没有指定用户应如何验证，并且与`ASP.NET Core Identity`没有直接联系。`Identity`服务和中间件在`ASP.NET Core`平台上工作，这使得集成到`MVC`应用程序变得简单无缝，并且通过修改描述`HTTP`请求的上下文对象来工作，向`MVC`提供验证过程结果的详细信息，而无需向其提供任何细节。

`ASP.NET Core`平台通过`HttpContext`对象提供有关用户的信息，`Authorize`属性使用该对象检查当前请求的状态并查看用户是否已验证。`HttpContext.User`属性返回`IPrincipal`接口的实现，该接口定义在`System.Security.Principal`命名空间中。`IPrincipal`接口定义了表 29-3 中所示的属性和方法。

**表 29-3. `IPrincipal`接口定义的选定成员**

| 名称 | 描述 |
| --- | --- |
| `Identity` | 返回`IIdentity`接口的实现，该接口描述与请求关联的用户。 |
| `IsInRole(role)` | 如果用户是指定角色的成员，则返回`true`。有关使用角色管理授权的详细信息，请参阅“使用角色授权用户”部分。 |

由`IPrincipal.Identity`属性返回的`IIdentity`接口的实现通过我在表 29-4 中描述的属性提供了一些基本但有用的关于当前用户的信息。

**表 29-4. `IIdentity`接口定义的选定属性**

| 名称 | 描述 |
| --- | --- |
| `AuthenticationType` | 返回一个字符串，描述用于验证用户的机制 |
| `IsAuthenticated` | 如果用户已验证，则返回`true` |
| `Name` | 返回当前用户的名称 |

### 提示

在第 30 章中，我将描述`ASP.NET Core Identity`用于`IIdentity`接口的实现类。

`ASP.NET Core Identity`中间件使用浏览器发送的`cookie`来确定用户是否已验证。如果用户已验证，则`IIdentity.IsAuthenticated`属性设置为`true`。由于示例应用程序还没有验证机制，`IsAuthenticated`属性始终返回`false`，这会导致验证错误，进而导致客户端被重定向到`/Account/Login`URL，这是提供验证凭据的默认`URL`。

浏览器请求`/Account/Login`URL，但由于它不对应于示例项目中的任何控制器或操作，服务器返回`404 – Not Found`响应，导致图 29-2 中显示的错误消息。

## 更改登录 URL

虽然`/Account/Login`是当需要授权时客户端被重定向到的默认`URL`，但你可以在`Startup`类的`ConfigureServices`方法中通过更改设置`ASP.NET Core Identity`服务时的配置选项来指定你自己的`URL`，如下所示：

```csharp
...
services.ConfigureApplicationCookie(opts => opts.LoginPath = "/Users/Login");
...
```

`Identity`系统不能依赖路由系统来生成其`URL`，因此重定向目标必须逐字指定。如果你更改了应用程序使用的路由方案，则还必须确保更改`Identity`设置，以便`URL`仍能到达你的目标控制器。

## 准备实现验证

尽管请求以错误消息结束，但上一节中的请求说明了`ASP.NET Core Identity`系统如何适应标准的`ASP.NET`请求生命周期。下一步是实现一个控制器，该控制器将接收对`/Account/Login`URL 的请求并验证用户。我首先向`UserViewModels.cs`文件添加了一个新的模型类，如清单 29-2 所示。

```csharp
using System.ComponentModel.DataAnnotations;
namespace Users.Models {
public class CreateModel {
[Required]
public string Name { get; set; }
[Required]
public string Email { get; set; }
[Required]
public string Password { get; set; }
}
public class LoginModel {
[Required]
[UIHint("email")]
public string Email { get; set; }
[Required]
[UIHint("password")]
public string Password { get; set; }
}
}
```

**清单 29-2：** 在 `Models` 文件夹的 `UserViewModels.cs` 文件中添加新的模型类

新模型包含 `Email` 和 `Password` 属性，这两个属性都使用了 `Required` 特性进行修饰，这样我就可以利用模型验证来检查用户是否提供了值。我还使用 `UIHint` 特性修饰了这些属性，这能确保视图中标签辅助函数渲染的 `input` 元素会将其 `type` 属性设置得当。

> **提示**
> 在实际项目中，可以在将表单提交到服务器之前，使用客户端验证来检查用户是否提供了名称和密码值。有关客户端验证的详细信息，请参阅第 27 章。

我在 `Controllers` 文件夹中添加了一个名为 `AccountController.cs` 的类文件，并用它来定义清单 29-3 中所示的控制器。

```markdown
# 身份验证与授权

## 清单 29-3：`Controllers` 文件夹中 `AccountController.cs` 文件的内容

```csharp
using System.Threading.Tasks;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Users.Models;
namespace Users.Controllers {
[Authorize]
public class AccountController : Controller {
[AllowAnonymous]
public IActionResult Login(string returnUrl) {
ViewBag.returnUrl = returnUrl;
return View();
}
[HttpPost]
[AllowAnonymous]
[ValidateAntiForgeryToken]
public async Task Login(LoginModel details, string returnUrl) {
return View(details);
}
}
}
```

我在清单中没有实现身份验证逻辑，因为我打算先定义视图，然后逐步讲解验证用户凭据以及让用户登录应用程序的过程。

尽管 `Account` 控制器尚未实现用户身份验证，但它包含一些有用的基础结构，我想先单独说明一下，然后再介绍稍后我将添加到 `Login` 操作方法中的 ASP.NET Core Identity 代码。

首先，请注意 `Login` 操作方法的两个版本都接受一个名为 `returnUrl` 的参数。当用户请求一个受限制的 URL 时，他们会被重定向到 `/Account/Login` URL，并附带一个查询字符串，该字符串指定了用户完成身份验证后应被送回哪个 URL。你可以启动应用程序并请求 `/Home/Index` URL 来看到这一点。你的浏览器会被重定向，如下所示：

```
/Account/Login?ReturnUrl=%2FHome%2FIndex
```

`ReturnUrl` 查询字符串参数的值让我能够重定向用户，从而使在应用程序的开放部分和安全部分之间导航成为一个流畅无缝的过程。

接下来，请注意我应用于 `Account` 控制器的特性。管理用户账户的控制器包含的功能应仅对已通过身份验证的用户可用，例如密码重置。为此，我将 `Authorize` 特性应用于控制器类，然后在各个操作方法上使用了 `AllowAnonymous` 特性。这默认将操作方法限制为仅限已通过身份验证的用户访问，但允许未通过身份验证的用户登录应用程序。我还应用了 `ValidateAntiForgeryToken` 特性，该特性在第 24 章中介绍过，它与 `form` 元素标签辅助函数配合使用，以防止跨站请求伪造。

最后一个准备步骤是创建用于收集用户凭据的视图。我创建了 `Views/Account` 文件夹，并添加了一个名为 `Login.cshtml` 的视图，其标记如清单 29-4 所示。

## 清单 29-4：`Views/Account` 文件夹中 `Login.cshtml` 文件的内容

```html
@model LoginModel
Log In

Log In

```

这个视图唯一值得注意的方面是隐藏的 `input` 元素，它保留了 `returnUrl` 参数。在其他所有方面，这都只是一个标准的 Razor 视图，但它完成了身份验证的准备工作，并演示了未通过身份验证的请求是如何被拦截和重定向的。要测试这个新控制器，请启动应用程序。当浏览器请求应用程序的默认 URL 时，它会被重定向到 `/Account/Login` URL，从而生成如图 29-3 所示的内容。

![A338050_7_En_29_Fig3_HTML.jpg](img/A338050_7_En_29_Fig3_HTML.jpg)

**图 29-3：** 提示用户输入凭据

## 添加用户身份验证

对受保护操作方法的请求现在已被正确重定向到 `Account` 控制器，但用户提供的凭据尚未用于身份验证。在清单 29-5 中，我完成了 `Login` 操作方法的实现，使用 ASP.NET Core Identity 服务根据数据库中保存的详细信息对用户进行身份验证。

## 清单 29-5：在 `Controllers` 文件夹的 `AccountController.cs` 文件中添加身份验证功能

```csharp
using System.Threading.Tasks;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Users.Models;
using Microsoft.AspNetCore.Identity;
namespace Users.Controllers {
[Authorize]
public class AccountController : Controller {
private UserManager userManager;
private SignInManager signInManager;
public AccountController(UserManager userMgr,
SignInManager signinMgr) {
userManager = userMgr;
signInManager = signinMgr;
}
[AllowAnonymous]
public IActionResult Login(string returnUrl) {
ViewBag.returnUrl = returnUrl;
return View();
}
[HttpPost]
[AllowAnonymous]
[ValidateAntiForgeryToken]
public async Task Login(LoginModel details,
string returnUrl) {
if (ModelState.IsValid) {
AppUser user = await userManager.FindByEmailAsync(details.Email);
if (user != null) {
await signInManager.SignOutAsync();
Microsoft.AspNetCore.Identity.SignInResult result =
await signInManager.PasswordSignInAsync(
user, details.Password, false, false);
if (result.Succeeded) {
return Redirect(returnUrl ?? "/");
}
}
ModelState.AddModelError(nameof(LoginModel.Email),
"Invalid user or password");
}
return View(details);
}
}
}
```

最简单的部分是通过 `UserManager<AppUser>` 类的 `FindByEmailAsync` 方法获取表示用户的 `AppUser` 对象。

```csharp
...
AppUser user = await userManager.FindByEmailAsync(details.Email);
...
```

此方法使用创建用户账户时所用的电子邮件地址来定位该账户。还有其他方法可以通过 ID、名称和登录名来定位用户。我使用电子邮件地址进行登录，因为这是大多数面向互联网的 Web 应用程序所采用的方法，并且在企业应用程序中也已变得流行。

如果存在与用户指定的电子邮件地址对应的账户，那么下一步就是执行身份验证步骤，这通过 `SignInManager<AppUser>` 类来完成。为此，我添加了一个构造函数参数，该参数将通过依赖注入来解析。我使用 `SignInManager` 类来执行两个身份验证步骤。

```csharp
...
await signInManager.SignOutAsync();
Microsoft.AspNetCore.Identity.SignInResult result =
await signInManager.PasswordSignInAsync(user, details.Password, false, false);
...
```

`SignOutAsync` 方法会取消用户现有的任何会话，而 `PasswordSignIn` 方法则执行身份验证。`PasswordSignInAsync` 方法的参数包括：用户对象、用户提供的密码、一个控制身份验证 Cookie 是否持久化的 `bool` 参数（我禁用了此功能），以及一个控制如果密码正确是否应锁定账户的 `bool` 参数（我也禁用了此功能）。
```

`PasswordSignInAsync`方法的结果是一个`SignInResult`对象，该对象定义了一个`bool Succeeded`属性，用于指示身份验证过程是否成功。

在示例中，我检查了`Succeeded`属性，如果为`true`，则将用户重定向到`returnUrl`位置；如果为`false`，则添加验证错误并重新显示`Login`视图，以便用户可以重试。

作为身份验证过程的一部分，Identity 会在响应中添加一个 Cookie，浏览器随后会在后续请求中包含该 Cookie，用于标识用户的会话及其关联的账户。您无需直接创建或管理 Cookie，因为 Identity 中间件会自动处理。

## 考虑双因素身份验证

本章中我执行了单因素身份验证，即用户使用预先知道的单一信息（密码）进行身份验证。

ASP.NET Core Identity 还支持双因素身份验证，用户需要额外的信息，通常是用户在身份验证时即时获取的。最常见的示例包括 `SecureID` 令牌的值，或通过电子邮件或短信发送的身份验证码（严格来说，双因素可以是任何东西，包括指纹、虹膜扫描和语音识别，尽管这些选项在大多数 Web 应用程序中很少需要）。

安全性得以提升，因为攻击者需要知道用户的密码，并能够访问提供第二因素的任何设备，例如电子邮件账户或手机。

本书中未展示双因素身份验证，原因有二。首先，它需要大量准备工作，例如搭建分发第二因素电子邮件和短信的基础设施，并实现验证逻辑，这些内容超出了本书的范围。

第二个原因是，双因素身份验证迫使用户在身份验证时额外完成一个步骤，例如记住携带手机或保持安全令牌在身边，这并不总是适用于 Web 应用程序。我在各种工作中携带某种 `SecureID` 令牌超过十年，我记不清有多少次因为把令牌忘在家里而无法登录雇主的系统。

如果您对双因素安全感兴趣，我建议依赖第三方提供商（如 Google）进行身份验证，这允许用户自行选择是否要使用双因素身份验证提供的额外安全性（以及不便）。我在第 30 章中演示了第三方身份验证。

## 测试身份验证

要测试用户身份验证，请启动应用程序并请求`/Home/Index` URL。当重定向到`/Account/Login` URL 时，输入本章开头列出的某个用户的详细信息（例如，电子邮件地址`joe@example.com`和密码`secret123`）。点击“登录”按钮，浏览器将重定向回`/Home/Index` URL，但这次会提交身份验证 Cookie，从而授予对操作方法的访问权限，如图 29-4 所示。

![A338050_7_En_29_Fig4_HTML.jpg](img/A338050_7_En_29_Fig4_HTML.jpg)

图 29-4. 验证用户身份

> 提示：您可以使用浏览器的开发者工具查看用于标识已验证请求的 Cookie。

## 使用角色授权用户

在上一节中，`Authorize`属性以其最基本的形式使用，允许任何经过身份验证的用户执行操作方法。它还可以用于细化授权，基于用户的角色成员身份，对哪些用户可以执行哪些操作进行精细控制。

角色只是一个您定义的任意标签，用于表示在应用程序中执行一组活动的权限。几乎每个应用程序都会区分可以执行管理功能的用户和不能执行管理功能的用户。在角色体系中，这是通过创建`Administrators`角色并将用户分配给它来实现的。用户可以属于多个角色，与角色关联的权限可以粗粒度也可以细粒度，因此您可以使用不同的角色来区分可以执行基本任务（如创建新账户）的管理员和可以执行更敏感操作（如访问支付数据）的管理员。

ASP.NET Core Identity 负责管理应用程序中定义的角色集，并跟踪每个角色的成员用户。但它不知道每个角色的含义；该信息包含在应用程序的 MVC 部分，其中基于角色成员身份限制对操作方法的访问。

ASP.NET Core Identity 提供了一个强类型的基类`RoleManager<T>`用于访问和管理角色，其中`T`是存储机制中表示角色的类。Entity Framework Core 使用一个名为`IdentityRole`的类来表示角色，该类定义了表 29-5 中描述的属性。

表 29-5. 选定的 `IdentityRole` 属性

| 名称 | 描述 |
| --- | --- |
| `Id` | 定义角色的唯一标识符 |
| `Name` | 定义角色的名称 |
| `Users` | 返回一个`IdentityUserRole`对象的集合，这些对象表示角色的成员 |

如果您想扩展内置功能，可以创建特定于应用程序的角色类（我在第 30 章中针对用户对象描述了这一点），但我将使用`IdentityRole`类，因为它能满足大多数应用程序的需求。我在第 28 章配置应用程序时，已经告诉 ASP.NET Core Identity 使用`IdentityRole`来表示角色，如`Startup`类的`ConfigureServices`方法中的以下语句所示：

```csharp
...
services.AddIdentity<AppUser, IdentityRole>(opts => {
    opts.User.RequireUniqueEmail = true;
    //opts.User.AllowedUserNameCharacters = "abcdefghijklmnopqrstuvwxyz";
    opts.Password.RequiredLength = 6;
    opts.Password.RequireNonAlphanumeric = false;
    opts.Password.RequireLowercase = false;
    opts.Password.RequireUppercase = false;
    opts.Password.RequireDigit = false;
}).AddEntityFrameworkStores<AppIdentityDbContext>()
  .AddDefaultTokenProviders();
...
```

`AddIdentity`方法的类型参数指定了用于表示用户和角色的类。在示例应用程序中，`AppUser`类用于表示用户，内置的`IdentityRole`类用于表示角色。

### 创建和删除角色

为了演示如何使用角色，我将创建一个用于管理角色的管理工具，首先创建可以创建和删除角色的操作方法。我在`Controllers`文件夹中添加了一个名为`RoleAdminController.cs`的类文件，并使用它来定义清单 29-6 中所示的控制器。

# 角色管理

```csharp
using System.ComponentModel.DataAnnotations;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.AspNetCore.Mvc;

namespace Users.Controllers {
    public class RoleAdminController : Controller {
        private RoleManager<IdentityRole> roleManager;

        public RoleAdminController(RoleManager<IdentityRole> roleMgr) {
            roleManager = roleMgr;
        }

        public ViewResult Index() => View(roleManager.Roles);

        public IActionResult Create() => View();

        [HttpPost]
        public async Task<IActionResult> Create([Required] string name) {
            if (ModelState.IsValid) {
                IdentityResult result = await roleManager.CreateAsync(new IdentityRole(name));
                if (result.Succeeded) {
                    return RedirectToAction("Index");
                } else {
                    AddErrorsFromResult(result);
                }
            }
            return View(name);
        }

        [HttpPost]
        public async Task<IActionResult> Delete(string id) {
            IdentityRole role = await roleManager.FindByIdAsync(id);
            if (role != null) {
                IdentityResult result = await roleManager.DeleteAsync(role);
                if (result.Succeeded) {
                    return RedirectToAction("Index");
                } else {
                    AddErrorsFromResult(result);
                }
            } else {
                ModelState.AddModelError("", "未找到角色");
            }
            return View("Index", roleManager.Roles);
        }

        private void AddErrorsFromResult(IdentityResult result) {
            foreach (IdentityError error in result.Errors) {
                ModelState.AddModelError("", error.Description);
            }
        }
    }
}
```

清单 29-6. `Controllers` 文件夹中 `RoleAdminController.cs` 文件的内容

角色通过 `RoleManager<T>` 类进行管理，其中 `T` 是用于表示角色的类型（本应用中使用的是内置的 `IdentityRole` 类）。`RoleAdminController` 构造函数声明了对 `RoleManager<IdentityRole>` 的构造函数依赖，该依赖在控制器创建时通过依赖注入进行解析。

`RoleManager<T>` 类定义了表 29-6 中所示的方法和属性，这些方法和属性允许创建和管理角色。

表 29-6. `RoleManager<T>` 类定义的成员

| 名称 | 描述 |
| --- | --- |
| `CreateAsync(role)` | 创建一个新角色 |
| `DeleteAsync(role)` | 删除指定的角色 |
| `FindByIdAsync(id)` | 根据角色 ID 查找角色 |
| `FindByNameAsync(name)` | 根据角色名称查找角色 |
| `RoleExistsAsync(name)` | 如果具有指定名称的角色存在，则返回 `true` |
| `UpdateAsync(role)` | 存储对指定角色的更改 |
| `Roles` | 返回已定义角色的枚举 |

新控制器的 `Index` 操作方法显示应用中的所有角色。`Create` 操作方法用于显示和接收表单，表单数据通过 `CreateAsync` 方法用于创建新角色。`Delete` 操作方法接收 `POST` 请求，并接收角色的唯一 ID，通过 `FindByIdAsync` 方法定位表示该角色的对象后，使用 `DeleteAsync` 方法将其从应用中移除。

## 创建视图

为了显示应用中角色的详细信息，我创建了 `Views/RoleAdmin` 文件夹，并添加了 `Index.cshtml` 文件，其标记如清单 29-7 所示。

```html
@model IEnumerable<IdentityRole>

<h1>角色</h1>

<table>
    <tr>
        <th>ID</th>
        <th>名称</th>
        <th>用户</th>
    </tr>
    @if (Model.Count() == 0) {
        <tr><td colspan="3">无角色</td></tr>
    } else {
        foreach (var role in Model) {
            <tr>
                <td>@role.Id</td>
                <td>@role.Name</td>
                <td identity-role="@role.Id"></td>
                <td>
                    <a asp-action="Edit" asp-route-id="@role.Id">编辑</a>
                    <form asp-action="Delete" asp-route-id="@role.Id" method="post">
                        <button type="submit">删除</button>
                    </form>
                </td>
            </tr>
        }
    }
</table>

<a asp-action="Create">创建</a>
```

清单 29-7. `Views/RoleAdmin` 文件夹中 `Index.cshtml` 文件的内容

此视图使用表格显示应用中角色的详细信息。第三列使用了一个自定义元素属性，如下所示：

```html
<td identity-role="@role.Id"></td>
```

我想显示每个角色成员的用户列表，这需要太多代码，不适合放在视图中。为了保持视图简洁，我在 `Infrastructure` 文件夹中添加了一个名为 `RoleUsersTagHelper.cs` 的类文件，并用它来定义清单 29-8 中所示的标签助手。

### 清单 29-8. `Infrastructure` 文件夹中 `RoleUsersTagHelper.cs` 文件的内容

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.AspNetCore.Razor.TagHelpers;
using Users.Models;

namespace Users.Infrastructure {
    [HtmlTargetElement("td", Attributes = "identity-role")]
    public class RoleUsersTagHelper : TagHelper {
        private UserManager<AppUser> userManager;
        private RoleManager<IdentityRole> roleManager;

        public RoleUsersTagHelper(UserManager<AppUser> usermgr,
            RoleManager<IdentityRole> rolemgr) {
            userManager = usermgr;
            roleManager = rolemgr;
        }

        [HtmlAttributeName("identity-role")]
        public string Role { get; set; }

        public override async Task ProcessAsync(TagHelperContext context,
            TagHelperOutput output) {
            List<string> names = new List<string>();
            IdentityRole role = await roleManager.FindByIdAsync(Role);
            if (role != null) {
                foreach (var user in userManager.Users) {
                    if (user != null
                        && await userManager.IsInRoleAsync(user, role.Name)) {
                        names.Add(user.UserName);
                    }
                }
            }
            output.Content.SetContent(names.Count == 0 ?
                "无用户" : string.Join(", ", names));
        }
    }
}
```

此标签助手作用于带有 `identity-role` 属性的 `td` 元素，该属性用于接收正在处理的角色名称。`RoleManager<IdentityRole>` 和 `UserManager<AppUser>` 对象允许查询 Identity 数据库，以构建角色中的用户名列表。在清单 29-9 中，我将标签助手添加到了视图导入文件中，并添加了一个 `@using` 表达式，以便在视图中引用 EF Core 类型时无需使用命名空间。

### 清单 29-9. 在 `Views` 文件夹的 `_ViewImports.cshtml` 文件中添加标签助手

```html
@using Users.Models
@using Microsoft.AspNetCore.Identity
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
@addTagHelper Users.Infrastructure.*, Users
```

接下来，我在 `Views/RoleAdmin` 文件夹中添加了一个名为 `Create.cshtml` 的视图，并添加了清单 29-10 中所示的标记，以支持添加新角色。

### 清单 29-10. `Views/RoleAdmin` 文件夹中 `Create.cshtml` 文件的内容

```html
@model string

<h1>创建角色</h1>

<form asp-action="Create" method="post">
    <div asp-validation-summary="All"></div>
    <div>
        <label>名称：</label>
        <input asp-for="@Model" />
    </div>
    <button type="submit">创建</button>
    <a asp-action="Index">取消</a>
</form>
```

创建角色所需的唯一表单数据是名称，这就是为什么我能够在 `Create.cshtml` 视图中使用 `string` 作为视图模型类。我想利用模型验证来确保用户在提交表单时提供值，但对于如此简单的任务，不值得创建一个专用的模型类。相反，如果你查看清单 29-6 中接受 `POST` 请求的 `Create` 方法，你会看到我直接将 `Required` 验证属性应用到了参数上。这与在模型类中应用该属性具有相同的效果，并允许我利用内置的模型验证过程。

## 测试、创建和删除角色

要测试新控制器，请启动应用程序并导航到 `/RoleAdmin` URL。单击“创建”按钮，在 `input` 元素中输入一个名称，然后再次单击“创建”按钮。新角色将保存到数据库，并在浏览器重定向到 `Index` 操作时显示，如图 29-5 所示。你可以通过单击“删除”按钮从应用中移除该角色。

![A338050_7_En_29_Fig5_HTML.jpg](img/A338050_7_En_29_Fig5_HTML.jpg)

**图 29-5.** 创建新角色

## 管理角色成员资格

下一步是能够向角色添加用户和从角色中移除用户。这不是一个复杂的过程，但它涉及从 `RoleManager` 类获取角色数据，并将其与单个用户的详细信息关联起来。