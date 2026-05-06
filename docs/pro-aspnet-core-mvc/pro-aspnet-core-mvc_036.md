# `Index` 操作方法

`Index` 操作方法枚举了由 `Identity` 系统管理的用户；目前当然还没有任何用户，但很快就会有。对用户数据的访问是通过控制器构造函数接收并通过依赖注入提供的 `UserManager<AppUser>` 对象实现的。

有了 `UserManager<AppUser>` 对象，我就可以开始查询数据存储了。`Users` 属性返回一个用户对象的枚举——在本应用程序中是 `AppUser` 类的实例——可以使用 LINQ 进行查询和操作。在操作方法中，我将 `Users` 属性的值（该属性将枚举数据库中的所有用户）传递给 `View` 方法，以便显示账户详情。为了给操作方法提供视图，我创建了 `Views/Admin` 文件夹，在其中添加了一个名为 `Index.cshtml` 的文件，并应用了清单 28-17 中所示的标记。

```
@model IEnumerable<User>
<h1>用户账户</h1>
<table>
    <tr><th>ID</th><th>名称</th><th>电子邮件</th></tr>
    @if (Model.Count() == 0) {
        <tr><td colspan="3">没有用户账户</td></tr>
    } else {
        foreach (AppUser user in Model) {
            <tr>
                <td>@user.Id</td>
                <td>@user.UserName</td>
                <td>@user.Email</td>
            </tr>
        }
    }
</table>
<a asp-action="Create">创建</a>
```

**清单 28-17.** `Views/Admin` 文件夹中 `Index.cshtml` 文件的内容

此视图包含一个表格，每个用户占一行，列包括唯一 ID、用户名和电子邮件地址。如果数据库中没有用户，则会显示一条消息，如图 28-2 所示，启动应用程序并请求 `/Admin` URL 即可看到。

![A338050_6_En_28_Fig2_HTML.jpg](img/A338050_6_En_28_Fig2_HTML.jpg)

**图 28-2.** 显示（空的）用户列表

我在视图中包含了一个指向 `Admin` 控制器上 `Create` 操作的 `Create` 锚点元素链接（样式化为按钮）。这将是支持添加用户的操作。

## 重置数据库

当你启动应用程序并导航到 `/Admin` URL 时，需要稍等片刻才会显示视图渲染的内容。这是因为 Entity Framework Core 需要创建并准备数据库以供首次使用。

你可以通过打开 Visual Studio SQL Server 对象资源管理器窗口来查看已创建的数据库。如果这是你第一次使用 SQL Server 对象资源管理器窗口，则需要从 **工具** 菜单中选择 **连接到数据库**，以告知 Visual Studio 你正在使用的数据库。对于数据源，选择 **Microsoft SQL Server**，使用 `(localdb)\mssqllocaldb` 作为服务器名称，保留选中 **使用 Windows 身份验证**，然后点击 **选择或输入数据库名称** 字段的下拉箭头。几秒钟后，你将看到可用的 LocalDB 数据库列表，你应该能够选择 `IdentityUsers`，这是示例应用程序的数据库。点击 **确定**，SQL Server 对象资源管理器窗口中将出现一个新条目。Visual Studio 会记住该数据库，因此你只需执行此过程一次。

你可以通过展开 SQL Server 对象资源管理器窗口中的 `(localdb)\mssqllocaldb` ➤ `Databases` ➤ `IdentityUsers` 项来浏览数据库。你将能够看到由迁移文件创建的表，名称如 `AspNetUsers` 和 `AspNetRoles`。一旦你向数据库添加了用户，就可以查询数据库以查看表的内容，我将在下一节中演示。

要删除数据库，请右键单击 SQL Server 对象资源管理器窗口中的 `IdentityUsers` 项，然后从弹出菜单中选择 **删除**。在 **删除数据库** 对话框中勾选两个选项，然后点击 **确定** 按钮删除数据库。

要重新创建数据库，请打开 **包管理器控制台** 窗口并运行以下命令：

```
Update-Database
```

数据库将被重新创建，并在你下次启动应用程序时准备就绪。

## 创建用户

我将对应用程序接收的输入使用 MVC 模型验证，最简单的方法是为控制器支持的每个操作创建简单的视图模型。我在 `Models` 文件夹中添加了一个名为 `UserViewModels.cs` 的类文件，并用它来定义清单 28-18 中所示的类。

```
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

**清单 28-18.** `Models` 文件夹中 `UserViewModels.cs` 文件的内容

我定义的初始模型名为 `CreateModel`，它定义了创建用户账户所需的基本属性：用户名、电子邮件地址和密码。我使用了 `System.ComponentModel.DataAnnotations` 命名空间中的 `Required` 属性来指示模型中定义的所有三个属性都需要值。

在清单 28-19 中，我向 `Admin` 控制器添加了一对 `Create` 操作方法，这些方法由上一节 `Index` 视图中的链接定位，并使用标准控制器模式为 `GET` 请求向用户呈现视图，并为 `POST` 请求处理表单数据。

```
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

**清单 28-19.** 在 `AdminController.cs` 文件中定义 `Create` 操作方法

此清单的重要部分是接受 `CreateModel` 参数的 `Create` 操作方法，该方法将在管理员提交表单数据时被调用。`ModelState.IsValid` 属性用于检查数据是否包含所需的值，如果包含，则创建 `AppUser` 类的新实例并将其传递给异步的 `UserManager.CreateAsync` 方法，如下所示：

```
...
AppUser user = new AppUser { UserName = model.Name, Email = model.Email };
IdentityResult result = await userManager.CreateAsync(user, model.Password);
...
```

`CreateAsync` 方法的结果是一个 `IdentityResult` 对象，该对象通过表 28-4 中列出的属性描述操作的结果。

**表 28-4.** `IdentityResult` 类定义的属性

| 名称 | 描述 |
| --- | --- |
| `Succeeded` | 如果操作成功，则返回 `true`。 |
| `Errors` | 返回一个 `IdentityError` 对象序列，描述尝试操作时遇到的错误。`IdentityError` 类提供了一个 `Description` 属性来总结问题。 |

我在 `Create` 操作方法中检查 `Succeeded` 属性，以确定是否已在数据库中创建了新的用户记录。如果 `Succeeded` 属性为 `true`，则客户端被重定向到 `Index` 操作，以便显示用户列表。

```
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



如果 `Succeeded` 属性为 `false`，则会枚举 `Errors` 属性提供的 `IdentityError` 对象序列，并使用 `Description` 属性通过 `ModelState.AddModelError` 方法创建模型级验证错误，如第 27 章所述。

为了给新的操作方法提供视图，我在 `Views/Admin` 文件夹中创建了一个名为 `Create.cshtml` 的视图文件，并添加了清单 28-20 中所示的标记。

```
@model CreateModel
创建用户

创建
取消

清单 28-20.
Views/Admin 文件夹中 Create.cshtml 文件的内容
```

这个视图没有什么特别之处——它是一个简单的表单，用于收集值，MVC 会将这些值绑定到传递给 `Create` 操作方法的模型类的属性上，并且当存在验证错误时，该视图会包含一个摘要。

## 测试创建功能

要测试创建新用户帐户的功能，请启动应用程序，导航到 `/Admin` URL，然后单击“创建”按钮。使用表 28-5 中所示的值填写表单。

**表 28-5.** 创建示例用户的值

| 名称 | 值 |
| --- | --- |
| `Name` | `Joe` |
| `Email` | `joe@example.com` |
| `Password` | `Secret123$` |

> **提示**  
> 有一些保留用于测试的域名，包括 `example.com`。您可以在 [`https://tools.ietf.org/html/rfc2606`](https://tools.ietf.org/html/rfc2606) 查看完整列表。

输入值后，单击“创建”按钮。ASP.NET Core Identity 将创建用户帐户，当您的浏览器重定向到 `Index` 操作方法时，该帐户将显示出来，如图 28-3 所示。（您会看到不同的 ID 值，因为每个用户帐户的 ID 都是随机生成的。）

![A338050_6_En_28_Fig3_HTML.jpg](img/A338050_6_En_28_Fig3_HTML.jpg)

**图 28-3.** 添加新用户帐户

再次单击“创建”按钮，并使用表 28-5 中的值在表单中输入相同的详细信息。这次提交表单时，您会看到通过模型验证摘要报告的错误，如图 28-4 所示。

![A338050_6_En_28_Fig4_HTML.jpg](img/A338050_6_En_28_Fig4_HTML.jpg)

**图 28-4.** 尝试创建新用户时出错

## 验证密码

最常见的需求之一（尤其是对于企业应用程序）是强制执行密码策略。您可以通过运行应用程序、请求 `/Admin/Create` URL 并使用表 28-6 中所示的数据填充表单来查看默认策略，其中与上一节数据的重要区别在于密码字段中输入的值。

**表 28-6.** 创建示例用户的值

| 名称 | 值 |
| --- | --- |
| `Name` | `Alice` |
| `Email` | `alice@example.com` |
| `Password` | `secret` |

当您将表单提交到服务器时，`Identity` 系统会检查候选密码，如果密码不符合要求，则会生成错误，如图 28-5 所示。

![A338050_6_En_28_Fig5_HTML.jpg](img/A338050_6_En_28_Fig5_HTML.jpg)

**图 28-5.** 密码验证错误

您可以在 `Startup` 类中配置密码验证规则，如清单 28-21 所示。

```
...
public void ConfigureServices(IServiceCollection services) {
services.AddDbContext<AppIdentityDbContext>(options =>
options.UseSqlServer(
Configuration["Data:SportStoreIdentity:ConnectionString"]));
services.AddIdentity<AppUser, IdentityRole>(opts => {
opts.Password.RequiredLength = 6;
opts.Password.RequireNonAlphanumeric = false;
opts.Password.RequireLowercase = false;
opts.Password.RequireUppercase = false;
opts.Password.RequireDigit = false;
}).AddEntityFrameworkStores<AppIdentityDbContext>();
services.AddMvc();
}
...
清单 28-21.
在 Startup.cs 文件中配置密码验证
```

`AddIdentity` 方法可以与一个接受 `IdentityOptions` 对象的函数一起使用，该对象的 `Password` 属性返回一个 `PasswordOptions` 类的实例，该类提供了表 28-7 中描述的用于管理密码策略的属性。

**表 28-7.** PasswordOptions 属性

| 名称 | 描述 |
| --- | --- |
| `RequiredLength` | 此 `int` 属性用于指定密码的最小长度。 |
| `RequireNonAlphanumeric` | 将此 `bool` 属性设置为 `true` 要求密码至少包含一个非字母数字字符。 |
| `RequireLowercase` | 将此 `bool` 属性设置为 `true` 要求密码至少包含一个小写字符。 |
| `RequireUppercase` | 将此 `bool` 属性设置为 `true` 要求密码至少包含一个大写字符。 |
| `RequireDigit` | 将此 `bool` 属性设置为 `true` 要求密码至少包含一个数字字符。 |

在清单中，我指定密码的最小长度必须为六个字符，并禁用了其他约束。在真实项目中，您不应轻易这样做，但这允许进行有效的演示。如果您启动应用程序，导航到 `/Admin/Create` URL，并重复提交表单，您会看到密码 `secret` 现在已被接受，并且已为 Alice 创建了一个新帐户，如图 28-6 所示。

![A338050_6_En_28_Fig6_HTML.jpg](img/A338050_6_En_28_Fig6_HTML.jpg)

**图 28-6.** 更改密码验证策略

## 实现自定义密码验证器

内置的密码验证对于大多数应用程序来说已经足够，但您可能需要实现自定义策略，尤其是在实现复杂密码策略很常见的企业业务线应用程序时。密码验证功能由 `Microsoft.AspNetCore.Identity` 命名空间中的 `IPasswordValidator<T>` 接口定义，其中 `T` 是特定于应用程序的用户类（在示例应用程序中为 `AppUser`）。

```
using System.Threading.Tasks;
namespace Microsoft.AspNetCore.Identity {
public interface IPasswordValidator<TUser> where TUser : class {
Task<IdentityResult> ValidateAsync(UserManager<TUser> manager,
TUser user, string password);
}
}
```

调用 `ValidateAsync` 方法来验证密码，并通过 `UserManager<TUser>` 对象（允许查询 `Identity` 数据库）、表示用户的对象以及候选密码提供上下文数据。结果是一个 `IdentityResult` 对象，如果没有验证问题，则使用静态 `Success` 属性创建该对象；否则使用静态 `Failed` 方法创建，该方法接收一个 `IdentityError` 对象数组，每个对象描述一个验证问题。

为了演示自定义验证策略的使用，我创建了 `Infrastructure` 文件夹，在其中添加了一个名为 `CustomPasswordValidator.cs` 的类文件，并使用它来定义清单 28-22 中所示的类。



```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Identity;
using Users.Models;
namespace Users.Infrastructure {
public class CustomPasswordValidator : IPasswordValidator {
public Task ValidateAsync(UserManager manager,
AppUser user, string password) {
List errors = new List();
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
}
```

*清单 28-22：`Infrastructure`文件夹中`CustomPasswordValidator.cs`文件的内容*

验证器类检查密码是否包含用户名以及密码是否包含序列`12345`。在清单 28-23 中，我将`CustomPasswordValidator`类注册为`AppUser`对象的密码验证器。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Configuration;
using Microsoft.AspNetCore.Hosting;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Users.Models;
using Users.Infrastructure;
using Microsoft.AspNetCore.Identity;
namespace Users {
public class Startup {
IConfigurationRoot Configuration;
public Startup(IHostingEnvironment env) {
Configuration = new ConfigurationBuilder()
.SetBasePath(env.ContentRootPath)
.AddJsonFile("appsettings.json").Build();
}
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
}).AddEntityFrameworkStores<AppIdentityDbContext>();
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

*清单 28-23：在`Startup.cs`文件中注册自定义密码验证器*

要测试自定义策略，启动应用程序，请求`/Admin/Create`URL，并使用表 28-8 中的数据值填写表单。

**表 28-8. 创建示例用户的值**

| Name | Value |
| --- | --- |
| `Name` | `Bob` |
| `Email` | `bob@example.com` |
| `Password` | `bob12345` |

表中的密码违反了自定义类强制执行的两条验证规则，并导致图 28-7 中显示的错误消息。

![A338050_6_En_28_Fig7_HTML.jpg](img/A338050_6_En_28_Fig7_HTML.jpg)

*图 28-7：使用自定义密码验证器*

您还可以实现一个自定义验证策略，该策略建立在默认使用的内置类提供的基础之上。默认类称为`PasswordValidator`，定义在`Microsoft.AspNetCore.Identity`命名空间中。在清单 28-24 中，我更改了自定义验证器类，使其派生自`PasswordValidator`，并建立在其提供的基本检查之上。

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Identity;
using Users.Models;
using System.Linq;
namespace Users.Infrastructure {
public class CustomPasswordValidator : PasswordValidator<AppUser> {
public override async Task<IdentityResult> ValidateAsync(
UserManager<AppUser> manager, AppUser user, string password) {
IdentityResult result = await base.ValidateAsync(manager,
user, password);
List<IdentityError> errors = result.Succeeded ?
new List<IdentityError>() : result.Errors.ToList();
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
return errors.Count == 0 ? IdentityResult.Success
: IdentityResult.Failed(errors.ToArray());
}
}
}
```

*清单 28-24：在`CustomPasswordValidator.cs`文件中派生自内置验证器*

要测试组合验证，运行应用程序并使用表 28-9 中的数据填充`/Admin/Create`URL 返回的表单。

**表 28-9. 创建示例用户的值**

| Name | Value |
| --- | --- |
| `Name` | `Bob` |
| `Email` | `bob@example.com` |
| `Password` | `12345` |

提交表单时，您将看到自定义和内置验证错误的组合，如图 28-8 所示。

![A338050_6_En_28_Fig8_HTML.jpg](img/A338050_6_En_28_Fig8_HTML.jpg)

*图 28-8：组合自定义和内置密码验证*

## 验证用户详细信息

创建帐户时，还会对用户名和电子邮件地址执行验证。要查看内置验证，启动应用程序并使用表 28-10 中显示的数据填写`/Admin/Create`表单。

**表 28-10. 创建示例用户的值**

| Name | Value |
| --- | --- |
| `Name` | `Bob!` |
| `Email` | `alice@example.com` |
| `Password` | `secret` |

提交表单时，您将看到图 28-9 中显示的验证错误。

![A338050_6_En_28_Fig9_HTML.jpg](img/A338050_6_En_28_Fig9_HTML.jpg)

*图 28-9：用户帐户验证错误*

验证可以在`Startup`类中使用`IdentityOptions.User`属性进行配置，该属性返回一个`UserOptions`类的实例。表 28-11 描述了`UserOptions`属性。

**表 28-11. `UserOptions` 属性**

| Name | Description |
| --- | --- |
| `AllowedUserNameCharacters` | 此字符串属性包含用户名中所有允许使用的合法字符。默认值指定 a–z、A–Z、0–9 以及连字符、句点、下划线和`@`字符。此属性不是正则表达式，每个合法字符都必须在字符串中显式指定。 |
| `RequireUniqueEmail` | 将此`bool`属性设置为`true`要求新帐户指定之前未使用过的电子邮件地址。 |

在清单 28-25 中，我更改了应用程序的配置，以便要求唯一的电子邮件地址，并且用户名中只允许使用小写字母字符。



```
...
public void ConfigureServices(IServiceCollection services) {
services.AddTransient, CustomPasswordValidator>();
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
}).AddEntityFrameworkStores();
services.AddMvc();
}
...
清单 28-25. 在 Startup.cs 文件中更改用户账户验证设置
```

如果重新提交上一次测试的数据，你会看到电子邮件地址现在会引发错误，并且名称中使用的字符仍然被拒绝，如图 28-10 所示。

![A338050_6_En_28_Fig10_HTML.jpg](img/A338050_6_En_28_Fig10_HTML.jpg)

图 28-10. 更改账户验证设置

## 实现自定义用户验证

验证功能由 `IUserValidator<T>` 接口指定，该接口定义在 `Microsoft.AspNetCore.Identity` 命名空间中。

```
using System.Threading.Tasks;
namespace Microsoft.AspNetCore.Identity {
public interface IUserValidator where TUser : class {
Task ValidateAsync(UserManager manager, TUser user);
}
}
```

调用 `ValidateAsync` 方法来执行验证，并使用 `IdentityResult` 对象返回结果，该对象与用于验证密码的类是同一个。为了演示自定义验证器，我在 `Infrastructure` 文件夹中添加了一个名为 `CustomUserValidator.cs` 的类，并用它来定义清单 28-26 中所示的类。

```
using System.Threading.Tasks;
using Microsoft.AspNetCore.Identity;
using Users.Models;
namespace Users.Infrastructure {
public class CustomUserValidator : IUserValidator {
public Task ValidateAsync(UserManager manager,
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
清单 28-26. Infrastructure 文件夹中 CustomUserValidator.cs 文件的内容
```

此验证器检查电子邮件地址的域名，以确保它属于 `example.com` 域。在清单 28-27 中，我将自定义类注册为 `AppUser` 对象的验证器。

```
...
public void ConfigureServices(IServiceCollection services) {
services.AddTransient, CustomPasswordValidator>();
services.AddTransient, CustomUserValidator>();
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
}).AddEntityFrameworkStores();
services.AddMvc();
}
...
清单 28-27. 在 Startup.cs 文件中注册自定义用户验证器
```

要测试自定义验证器，请运行应用程序，并使用表 28-12 中所示的数据填写 `/Admin/Create` 表单。

表 28-12. 创建示例用户的值

| 名称 | 值 |
| --- | --- |
| `Name` | `bob` |
| `Email` | `bob@invalid.com` |
| `Password` | `secret` |

用户名和密码通过验证，但电子邮件地址不在正确的域中。提交表单时，你将看到图 28-11 中所示的验证错误。

![A338050_6_En_28_Fig11_HTML.jpg](img/A338050_6_En_28_Fig11_HTML.jpg)

图 28-11. 执行自定义用户验证

将 `UserValidator<T>` 类提供的内置验证与自定义验证相结合的过程，遵循与验证密码相同的模式，如清单 28-28 所示。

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
清单 28-28. 在 CustomUserValidator.cs 文件中扩展内置用户验证
```

## 完成管理功能

我只需要实现编辑和删除用户的功能即可完成管理工具。在清单 28-29 中，你可以看到我对 `Views/Admin/Index.cshtml` 文件所做的更改，以定位 `Admin` 控制器中的 `Edit` 和 `Delete` 操作。

```
@model IEnumerable
用户账户

ID 名称电子邮件
@if (Model.Count() == 0) {
没有用户账户
} else {
foreach (AppUser user in Model) {

@user.Id@user.UserName@user.Email

编辑
删除
}
}

创建
清单 28-29. 在 Views/Admin 文件夹的 Index.cshtml 文件中添加编辑和删除按钮
```

`Delete` 按钮将表单提交到 `Admin` 控制器上的 `Delete` 操作，这一点很重要，因为在更改应用程序状态时需要 `POST` 请求。`Edit` 按钮是一个锚点元素，它将发送 `GET` 请求，因为编辑过程的第一步是显示当前数据。`Edit` 按钮包含在表单元素中，这样 Bootstrap CSS 样式就不会将它们垂直堆叠。我还向视图添加了模型验证摘要，以便可以轻松显示其余管理功能产生的任何错误。

### 实现删除功能

`UserManager<T>` 类定义了一个 `DeleteAsync` 方法，该方法接受用户类的一个实例并将其从数据库中删除。在清单 28-30 中，你可以看到我如何使用 `DeleteAsync` 方法来实现 `Admin` 控制器的删除功能。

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
// ...为简洁起见，省略了其他操作...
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
ModelState.AddModelError("", "未找到用户");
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
清单 28-30. 在 AdminController.cs 文件中删除用户
```



我的 action 方法接收用户的唯一 ID 作为参数，并使用`FindByIdAsync`方法定位对应的用户对象，以便将其传递给`DeleteAsync`方法。`DeleteAsync`方法的结果是一个`IdentityResult`，我按照之前示例中的方式处理它，以确保任何错误都能显示给用户。你可以通过创建一个新用户，然后点击`Index`视图中该用户旁边的 Delete 按钮来测试删除功能，如图 28-12 所示。

![A338050_6_En_28_Fig12_HTML.jpg](img/A338050_6_En_28_Fig12_HTML.jpg)

图 28-12. 删除用户账户

### 实现编辑功能

为了完善管理工具，我需要添加对编辑用户账户电子邮件地址和密码的支持。目前这些是用户定义的唯一属性，但我将在第 30 章展示如何使用自定义属性扩展架构。清单 28-31 展示了我添加到`Admin`控制器中的`Edit` action 方法。

```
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
// ...为简洁起见，省略了其他 action 方法...
public async Task<ViewResult> Edit(string id) {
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
ModelState.AddModelError("", "User Not Found");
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

清单 28-31. 在`AdminController.cs`文件中添加编辑 Action

由`GET`请求定位的`Edit` action 使用`Index`视图中嵌入的 ID 字符串调用`FindByIdAsync`方法，以获取代表用户的`AppUser`对象。

更复杂的实现接收`POST`请求，其参数包括用户 ID、新电子邮件地址和密码。我必须执行几个任务来完成编辑操作。

第一个任务是验证我收到的值。目前我正在处理一个简单的用户对象——尽管我将在第 30 章展示如何自定义为用户存储的数据——但即便如此，我仍需要验证用户数据，以确保不违反“验证用户详情”和“验证密码”部分中定义的自定义策略。我首先验证电子邮件地址，如下所示：

```
...
user.Email = email;
IdentityResult validEmail = await userValidator.ValidateAsync(userManager, user);
if (!validEmail.Succeeded) {
AddErrorsFromResult(validEmail);
}
...
```

我在控制器构造函数中添加了对`IUserValidator<AppUser>`对象的依赖，以便能够验证新的电子邮件地址。请注意，我必须在执行验证之前更改`Email`属性的值，因为`ValidateAsync`方法只接受用户类的实例。

下一步是更改密码（如果已提供）。ASP.NET Core Identity 存储密码的哈希值，而不是密码本身。这是为了防止密码被盗。我的下一步是获取已验证的密码，并生成将存储在数据库中的哈希码，以便用户能够通过身份验证，我在第 29 章中演示了这一点。

密码通过`IPasswordHasher<AppUser>`接口的实现转换为哈希值，该接口通过声明一个将通过依赖注入解析的构造函数参数来获得。`IPasswordHasher`接口定义了`HashPassword`方法，该方法接受一个字符串参数并返回其哈希值，如下所示：

```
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

对用户类的更改在调用`UpdateAsync`方法之前不会存储到数据库中，如下所示：

```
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

