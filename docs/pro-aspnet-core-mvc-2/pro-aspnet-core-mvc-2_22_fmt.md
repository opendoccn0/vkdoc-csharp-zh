# 排版后的内容

我首先定义了一些视图模型类，这些类将表示角色的成员身份，并从用户那里接收一组新的成员身份指令。清单 29-11 显示了我对`Models`文件夹中的`UserViewModels.cs`文件所做的添加。

```
using System.ComponentModel.DataAnnotations;
using System.Collections.Generic;
using Microsoft.AspNetCore.Identity;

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

    public class RoleEditModel {
        public IdentityRole Role { get; set; }
        public IEnumerable Members { get; set; }
        public IEnumerable NonMembers { get; set; }
    }

    public class RoleModificationModel {
        [Required]
        public string RoleName { get; set; }
        public string RoleId { get; set; }
        public string[] IdsToAdd { get; set; }
        public string[] IdsToDelete { get; set; }
    }
}
```

清单 29-11：向`UserViewModels.cs`文件添加视图模型

`RoleEditModel`类表示一个角色以及系统中用户的详细信息，这些用户根据是否为该角色的成员进行分类。`RoleModificationModel`类表示对角色的一组更改。

清单 29-12 显示了在`RoleAdmin`控制器中添加的新操作方法，这些方法使用清单 29-11 中的视图模型来管理角色成员身份。

# 在`Controllers`文件夹中的`RoleAdminController.cs`文件中添加操作方法

清单 29-12 展示了在`Controllers`文件夹中的`RoleAdminController.cs`文件中添加的操作方法。

```csharp
using System.ComponentModel.DataAnnotations;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;
using Users.Models;
using System.Collections.Generic;

namespace Users.Controllers {
    public class RoleAdminController : Controller {
        private RoleManager roleManager;
        private UserManager userManager;

        public RoleAdminController(RoleManager roleMgr,
                UserManager userMrg) {
            roleManager = roleMgr;
            userManager = userMrg;
        }

        // ...为简洁起见，省略了其他操作方法...

        public async Task Edit(string id) {
            IdentityRole role = await roleManager.FindByIdAsync(id);
            List members = new List();
            List nonMembers = new List();
            foreach (AppUser user in userManager.Users) {
                var list = await userManager.IsInRoleAsync(user, role.Name)
                    ? members : nonMembers;
                list.Add(user);
            }
            return View(new RoleEditModel {
                Role = role,
                Members = members,
                NonMembers = nonMembers
            });
        }

        [HttpPost]
        public async Task Edit(RoleModificationModel model) {
            IdentityResult result;
            if (ModelState.IsValid) {
                foreach (string userId in model.IdsToAdd ?? new string[] { }) {
                    AppUser user = await userManager.FindByIdAsync(userId);
                    if (user != null) {
                        result = await userManager.AddToRoleAsync(user,
                            model.RoleName);
                        if (!result.Succeeded) {
                            AddErrorsFromResult(result);
                        }
                    }
                }
                foreach (string userId in model.IdsToDelete ?? new string[] { }) {
                    AppUser user = await userManager.FindByIdAsync(userId);
                    if (user != null) {
                        result = await userManager.RemoveFromRoleAsync(user,
                            model.RoleName);
                        if (!result.Succeeded) {
                            AddErrorsFromResult(result);
                        }
                    }
                }
            }
            if (ModelState.IsValid) {
                return RedirectToAction(nameof(Index));
            } else {
                return await Edit(model.RoleId);
            }
        }

        private void AddErrorsFromResult(IdentityResult result) {
            foreach (IdentityError error in result.Errors) {
                ModelState.AddModelError("", error.Description);
            }
        }
    }
}
```

## `Edit`操作方法的`GET`版本

`Edit`操作方法的`GET`版本中的大部分代码负责生成所选角色的成员和非成员集合。一旦所有用户都被分类，就会将`RoleEditModel`类的新实例传递给`View`方法，以便使用默认视图显示数据。

## `Edit`方法的`POST`版本

`Edit`方法的`POST`版本负责向角色添加用户和从角色中移除用户。`UserManager<T>`类提供了用于处理角色的方法，我在表 29-7 中描述了这些方法。

### 表 29-7：`UserManager<T>`类定义的角色相关方法

| 名称 | 描述 |
| --- | --- |
| `AddToRoleAsync(user, name)` | 将用户 ID 添加到具有指定名称的角色中 |
| `GetRolesAsync(user)` | 返回用户所属角色名称的列表 |
| `IsInRoleAsync(user, name)` | 如果用户是指定名称角色的成员，则返回`true` |
| `RemoveFromRoleAsync(user, name)` | 从具有指定名称的角色中移除用户成员身份 |

这些方法的一个奇怪之处在于，角色相关方法操作的是角色名称，尽管角色也有唯一标识符。正是出于这个原因，我的`RoleModificationModel`视图模型类有一个`RoleName`属性。

## `Edit.cshtml`视图

清单 29-13 显示了`Edit.cshtml`文件的内容，我将其添加到`Views/RoleAdmin`文件夹中，并用于定义允许用户编辑角色成员身份的标记。

清单 29-13：`Views/RoleAdmin`文件夹中`Edit.cshtml`文件的内容

```html
@model RoleEditModel
Edit Role

Add To @Model.Role.Name

@if (Model.NonMembers.Count() == 0) {
    All Users Are Members
} else {
    @foreach (AppUser user in Model.NonMembers) {
        @user.UserName
    }
}

Remove From @Model.Role.Name

@if (Model.Members.Count() == 0) {
    No Users Are Members
} else {
    @foreach (AppUser user in Model.Members) {
        @user.UserName
    }
}

Save
Cancel
```

该视图包含两个表格：一个用于不是所选角色成员的用户，另一个用于是所选角色成员的用户。每个用户的姓名旁边都有一个复选框，允许更改成员身份。这些表格包含在一个表单中，该表单被发送到`Edit`操作方法，并模型绑定到`RoleModificationModel`类，从而可以轻松访问要进行的角色成员身份更改列表。

## 测试和编辑角色成员身份

要测试角色成员身份功能，请启动应用程序，导航到`/RoleAdmin` URL，如果需要，创建一个名为`Users`的新角色。单击“编辑”按钮，您将看到应用程序中的用户显示在非成员列表中，如图 29-6 所示。

![A338050_7_En_29_Fig6_HTML.jpg](img/A338050_7_En_29_Fig6_HTML.jpg)

图 29-6：显示和编辑角色成员身份

选中复选框以添加`Alice`和`Joe`（本章开头添加到 Identity 系统中的两个帐户），然后单击“保存”按钮。在角色列表中，您现在将在成员列表中看到 Alice 和 Joe，如图 29-7 所示。

![A338050_7_En_29_Fig7_HTML.jpg](img/A338050_7_En_29_Fig7_HTML.jpg)

图 29-7：管理角色成员身份

## 使用角色进行授权

现在应用程序有了角色，它们可以通过`Authorize`属性用作授权的基础。为了更容易测试基于角色的授权，我在`Account`控制器中添加了一个`Logout`方法，如清单 29-14 所示，这将使得能够注销并以不同用户身份重新登录，以查看角色成员身份的效果。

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

        // ...为简洁起见，省略了其他操作方法...

        [Authorize]
        public async Task Logout() {
            await signInManager.SignOutAsync();
            return RedirectToAction("Index", "Home");
        }
    }
}
```

清单 29-14：在`Controllers`文件夹中的`AccountController.cs`文件中添加`Logout`方法

下一步是更新 `Home` 控制器，添加一个新的操作方法，并将经过身份验证的用户的一些信息传递给视图，如清单 29-15 所示。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Authorization;
namespace Users.Controllers {
public class HomeController : Controller {
[Authorize]
public IActionResult Index() => View(GetData(nameof(Index)));
[Authorize(Roles = "Users")]
public IActionResult OtherAction() => View("Index",
GetData(nameof(OtherAction)));
private Dictionary GetData(string actionName) =>
new Dictionary {
["Action"] = actionName,
["User"] = HttpContext.User.Identity.Name,
["Authenticated"] = HttpContext.User.Identity.IsAuthenticated,
["Auth Type"] = HttpContext.User.Identity.AuthenticationType,
["In Users Role"] = HttpContext.User.IsInRole("Users")
};
}
}
```

清单 29-15：对 Controllers 文件夹中 HomeController.cs 文件的增强

`Index` 操作方法的 `Authorize` 属性保持不变，但在将属性应用于 `OtherAction` 方法时，我设置了 `Roles` 属性，指定只有 `Users` 角色的成员才能访问它。我还定义了一个 `GetData` 方法，该方法使用 `HttpContext` 对象提供的属性，添加了一些关于用户身份的基本信息。

提示：`Authorize` 属性也可以用于基于单个用户名列表来授权访问。对于小型项目来说，这是一个很有吸引力的功能，但这意味着每次你授权的用户集合发生变化时，都必须更改控制器中的代码，而这通常意味着需要再次经历测试和部署周期。使用角色进行授权可以将应用程序与单个用户帐户的更改隔离开来，并允许你通过 ASP.NET Core Identity 存储的成员资格来控制对应用程序的访问。

最后的更改是针对 `Views/Home` 文件夹中的 `Index.cshtml` 文件，该文件被 `Home` 控制器中的两个操作共同使用，添加了一个指向 `Account` 控制器中 `Logout` 方法的链接，如清单 29-16 所示。

```cshtml
@model Dictionary
User Details

@foreach (var kvp in Model) {
@kvp.Key@kvp.Value
}

@if (User?.Identity?.IsAuthenticated ?? false) {
Logout
}
```

清单 29-16：在 Views/Home 文件夹的 Index.cshtml 文件中添加注销链接

要测试身份验证，请启动应用程序并导航到 `/Home/Index` URL。你的浏览器将被重定向，以便输入用户凭据。你选择使用表 29-2 中的哪个用户详情进行身份验证并不重要，因为应用于 `Index` 操作的 `Authorize` 属性允许任何经过身份验证的用户访问。

但是，如果你现在请求 `/Home/OtherAction` URL，你从表 29-2 中选择的用户详情就会产生影响，因为只有 Alice 和 Joe 是 `Users` 角色的成员，而访问 `OtherAction` 方法需要该角色。如果你以 Bob 身份登录，那么你的浏览器将被重定向到 `/Account/AccessDenied` URL，当用户无法访问某个操作方法时会使用该 URL。为了处理这种情况，我向 `Account` 控制器添加了一个 `AccessDenied` 方法，以便有一个操作来处理该请求，如清单 29-17 所示。

提示：你可以通过设置 `AccessDeniedPath` 配置属性来更改 `/Account/AccessDenied` URL。有关类似示例，请参阅本章前面的“更改登录 URL”边栏。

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
// ...为简洁起见，省略了其他操作方法...
[AllowAnonymous]
public IActionResult AccessDenied() {
return View();
}
}
}
```

清单 29-17：在 AccountController.cs 文件中添加操作方法

为了给 `AccessDenied` 操作提供一个要显示的视图，我在 `Views/Account` 文件夹中创建了一个名为 `AccessDenied.cshtml` 的文件，并添加了清单 29-18 所示的内容。

```
Access Denied
OK
清单 29-18.
Views/Account 文件夹中 AccessDenied.cshtml 文件的内容
```

启动应用程序，请求 `/Account/Login` URL，并以 `bob@example.com` 身份进行身份验证。当身份验证过程完成时，浏览器将被重定向到 `/Home/Index` URL，该 URL 会显示帐户的详细信息，如图 29-8 左侧截图所示，并且清楚地表明 Bob 不是 `Users` 角色的成员。现在请求 `/Home/OtherAction` URL，该 URL 指向受基于角色的访问保护的操作。Bob 没有所需的角色成员资格，浏览器被重定向到 `/Account/AccessDenied` URL，如图 29-8 右侧截图所示。

### 提示

角色在用户登录时加载，这意味着如果你更改当前已认证用户的角色，这些更改将不会生效，直到你注销并重新进行身份验证。

![A338050_7_En_29_Fig8_HTML.jpg](img/A338050_7_En_29_Fig8_HTML.jpg)

图 29-8. 使用基于角色的授权

## 为数据库填充种子数据

我的示例项目中一个挥之不去的问题是，对 `Admin` 和 `RoleAdmin` 控制器的访问没有受到限制。这是一个经典的“先有鸡还是先有蛋”的问题，因为为了限制访问，我需要创建用户和角色，但 `Admin` 和 `RoleAdmin` 控制器是用户管理工具，如果我使用 `Authorize` 属性保护它们，那么将没有任何凭据可以让我访问它们，尤其是在我第一次部署应用程序时。

这个问题的解决方案是在应用程序启动时，用一些初始数据为数据库填充种子数据。在清单 29-19 中，我向 `appsettings.json` 文件添加了一些新的配置数据，以指定将要创建的帐户的详细信息。

```json
{
  "Data": {
    "AdminUser": {
      "Name": "Admin",
      "Email": "admin@example.com",
      "Password": "secret",
      "Role": "Admins"
    },
    "SportStoreIdentity": {
      "ConnectionString": "Server=(localdb)\\MSSQLLocalDB;Database=IdentityUsers;Trusted_Connection=True;MultipleActiveResultSets=true"
    }
  }
}
```

清单 29-19. 向 `appsettings.json` 文件添加配置数据

`Data:AdminUser` 类别提供了我需要的四个值，用于创建一个帐户并将其分配到一个能够使用管理工具的角色。

### 警告

将密码以明文形式放在配置文件中意味着，在部署应用程序并首次初始化新数据库时，必须将更改默认帐户密码作为部署过程的一部分。

接下来，我向 `AppIdentityDbContext` 类添加了一个静态方法，如清单 29-20 所示。创建默认帐户的代码不必放在这个类中，但对我来说，这个位置很自然，也是我在自己项目中使用的做法。你也可以使用一个单独的类，就像我为 SportsStore 应用程序所做的那样。

```csharp
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using System;
using System.Threading.Tasks;

namespace Users.Models {
    public class AppIdentityDbContext : IdentityDbContext {
        public AppIdentityDbContext(DbContextOptions options)
            : base(options) { }

        public static async Task CreateAdminAccount(IServiceProvider serviceProvider,
            IConfiguration configuration) {
            UserManager<AppUser> userManager =
                serviceProvider.GetRequiredService<UserManager<AppUser>>();
            RoleManager<IdentityRole> roleManager =
                serviceProvider.GetRequiredService<RoleManager<IdentityRole>>();

            string username = configuration["Data:AdminUser:Name"];
            string email = configuration["Data:AdminUser:Email"];
            string password = configuration["Data:AdminUser:Password"];
            string role = configuration["Data:AdminUser:Role"];

            if (await userManager.FindByNameAsync(username) == null) {
                if (await roleManager.FindByNameAsync(role) == null) {
                    await roleManager.CreateAsync(new IdentityRole(role));
                }
                AppUser user = new AppUser {
                    UserName = username,
                    Email = email
                };
                IdentityResult result = await userManager
                    .CreateAsync(user, password);
                if (result.Succeeded) {
                    await userManager.AddToRoleAsync(user, role);
                }
            }
        }
    }
}
```

清单 29-20. 在 `Models` 文件夹的 `AppIdentityDbContext.cs` 文件中添加方法

`CreateAdminAccount` 方法接收一个 `IServiceProvider` 对象，它使用该对象获取 `UserManager` 和 `RoleManager` 对象，以及一个 `IConfiguration` 对象，它使用该对象从 `appsetting.json` 文件中获取数据。`CreateAdminAccount` 方法中的代码检查用户是否已存在，如果不存在，则创建用户并将其分配到指定的角色（如果需要，也会创建该角色）。在清单 29-21 中，我在 `Startup` 类中添加了一条语句，该语句在应用程序的其余部分设置和配置完成后调用 `CreateAdminAccount` 方法。

```csharp
...
public void Configure(IApplicationBuilder app) {
    app.UseStatusCodePages();
    app.UseDeveloperExceptionPage();
    app.UseStaticFiles();
    app.UseAuthentication();
    app.UseMvcWithDefaultRoute();

    AppIdentityDbContext.CreateAdminAccount(app.ApplicationServices,
        Configuration).Wait();
}
...
```

清单 29-21. 在 `Users` 文件夹的 `Startup.cs` 文件中调用数据库方法

因为我通过 `IApplicationBuilder.ApplicationServices` 提供程序访问作用域服务，所以我必须在 `Program` 类中禁用依赖注入作用域验证功能，如清单 29-22 所示。

```markdown
## 总结

在本章中，我向您展示了如何使用 ASP.NET Core Identity 来验证和授权用户。我解释了如何收集和验证用户凭据，以及如何根据用户所属的角色限制对操作方法的访问。在下一章中，我将演示 ASP.NET Core Identity 提供的一些高级功能。

## 30. 高级 ASP.NET Core Identity

在本章中，我将通过向您展示 ASP.NET Core Identity 提供的一些高级功能来完成对其的描述。我将演示如何通过在用户类上定义自定义属性来扩展数据库架构，以及如何使用数据库迁移来应用这些属性，而无需删除 ASP.NET Core Identity 数据库中的数据。我还解释了 ASP.NET Core Identity 如何支持声明（claims）的概念，并演示了如何通过策略（policies）使用声明来灵活地授权对操作方法的访问。在本章的最后，我将向您展示 ASP.NET Core Identity 如何简化通过第三方对用户进行身份验证的过程。我将演示使用 Google 帐户进行身份验证，但 ASP.NET Core Identity 也内置了对 Microsoft、Facebook 和 Twitter 帐户的支持。表 30-1 总结了本章内容。

**表 30-1. 章节总结**

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 存储用户的自定义数据 | 向用户类添加属性并更新 Identity 数据库 | 1–3 |
| 执行细粒度授权 | 使用声明 | 4–7 |
| 创建自定义声明 | 使用声明转换 | 8, 9 |
| 使用声明数据评估用户访问权限 | 创建策略 | 10–14 |
| 使用策略访问资源 | 在操作方法内评估策略 | 15–20 |
| 允许第三方执行身份验证 | 接受来自身份验证提供程序（如 Microsoft、Google 和 Facebook）的声明 | 21–24 |

### 准备示例项目

在本章中，我将继续处理我在第 28 章中创建并在第 29 章中增强的`Users`项目。启动应用程序并确保数据库中有用户。图 30-1 显示了我的数据库状态，其中包含上一章中的用户 Admin、Alice、Bob 和 Joe。要检查用户，请启动应用程序，请求`/Admin` URL，并使用电子邮件地址`admin@example.com`和密码`secret`以 Admin 用户身份进行身份验证。

![A338050_7_En_30_Fig1_HTML.jpg](img/A338050_7_En_30_Fig1_HTML.jpg)

**图 30-1. Identity 数据库中的初始用户**

本章我还需要一些角色。导航到`/RoleAdmin` URL，创建名为`Users`和`Employees`的角色，并将用户分配到这些角色，如表 30-2 所述。

**表 30-2. 示例应用程序所需的角色和成员**

| 角色 | 成员 |
| --- | --- |
| `Users` | `Alice, Joe` |
| `Employees` | `Alice, Bob` |

图 30-2 展示了由 `RoleAdmin` 控制器显示的所需角色配置。

![A338050_7_En_30_Fig2_HTML.jpg](img/A338050_7_En_30_Fig2_HTML.jpg)

**图 30-2. 配置本章所需的角色**

### 添加自定义用户属性

在第 28 章中创建用于表示用户的 `AppUser` 类时，我曾解释过基类定义了一组用于描述用户的基本属性，例如电子邮件地址和电话号码。

大多数应用程序需要存储更多关于用户的信息，包括持久的应用程序偏好设置以及地址等详细信息——简而言之，就是任何对运行应用程序有用且应在会话之间持久保存的数据。由于 ASP.NET Core Identity 系统默认使用 Entity Framework Core 来存储数据，因此定义额外的用户信息意味着要向用户类添加属性，并让 EF Core 创建存储这些属性所需的数据库架构。

代码清单 30-1 展示了如何向 `AppUser` 类添加两个简单属性，用于表示用户所在城市及其资质等级。

```csharp
using Microsoft.AspNetCore.Identity;
namespace Users.Models {
    public enum Cities {
        None, London, Paris, Chicago
    }
    public enum QualificationLevels {
        None, Basic, Advanced
    }
    public class AppUser : IdentityUser {
        public Cities City { get; set; }
        public QualificationLevels Qualifications { get; set; }
    }
}
```

**代码清单 30-1.** 在 `Models` 文件夹的 `AppUser.cs` 文件中添加属性

名为 `Cities` 和 `QualificationLevels` 的枚举定义了一些城市和不同资质等级的值。这些枚举被添加到 `AppUser` 类中的 `City` 和 `Qualification` 属性所使用。

---

清单 29-22. 在`Users`文件夹的`Program.cs`文件中禁用作用域验证

现在，Identity 数据库中有了一个可靠的默认帐户，我可以使用`Authorize`属性来保护`Admin`和`RoleAdmin`控制器。清单 29-23 显示了对`Admin`控制器的更改。

```csharp
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;
using Users.Models;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Authorization;
namespace Users.Controllers {
    [Authorize(Roles = "Admins")]
    public class AdminController : Controller {
        // ...为简洁起见，省略了语句...
    }
}
```

清单 29-23. 在`Controllers`文件夹的`AdminController.cs`文件中限制访问

清单 29-24 显示了我对`RoleAdmin`控制器所做的相应更改。

```csharp
using System.ComponentModel.DataAnnotations;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;
using Users.Models;
using System.Collections.Generic;
using Microsoft.AspNetCore.Authorization;
namespace Users.Controllers {
    [Authorize(Roles = "Admins")]
    public class RoleAdminController : Controller {
        // ...为简洁起见，省略了语句...
    }
}
```

清单 29-24. 在`Controllers`文件夹的`RoleAdminController.cs`文件中限制访问

启动应用程序并请求`/Admin`或`/RoleAdmin` URL。如果您已经以其他用户身份登录，则需要注销。否则，系统将提示您输入凭据，您可以使用密码`secret`以`admin@example.com`身份进行身份验证，以访问管理功能。
```

代码清单 30-2 中添加到 `Home` 控制器的操作允许用户查看和编辑其 `City` 和 `Qualification` 属性。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Authorization;
using Users.Models;
using Microsoft.AspNetCore.Identity;
using System.Threading.Tasks;
using System.ComponentModel.DataAnnotations;
namespace Users.Controllers {
public class HomeController : Controller {
private UserManager<AppUser> userManager;
public HomeController(UserManager<AppUser> userMgr) {
userManager = userMgr;
}
[Authorize]
public IActionResult Index() => View(GetData(nameof(Index)));
[Authorize(Roles = "Users")]
public IActionResult OtherAction() => View("Index",
GetData(nameof(OtherAction)));
private Dictionary<string, object> GetData(string actionName) =>
new Dictionary<string, object> {
["Action"] = actionName,
["User"] = HttpContext.User.Identity.Name,
["Authenticated"] = HttpContext.User.Identity.IsAuthenticated,
["Auth Type"] = HttpContext.User.Identity.AuthenticationType,
["In Users Role"] = HttpContext.User.IsInRole("Users"),
["City"] = CurrentUser.Result.City,
["Qualification"] = CurrentUser.Result.Qualifications
};
[Authorize]
public async Task<IActionResult> UserProps() {
return View(await CurrentUser);
}
[Authorize]
[HttpPost]
public async Task<IActionResult> UserProps(
[Required]Cities city,
[Required]QualificationLevels qualifications) {
if (ModelState.IsValid) {
AppUser user = await CurrentUser;
user.City = city;
user.Qualifications = qualifications;
await userManager.UpdateAsync(user);
return RedirectToAction("Index");
}
return View(await CurrentUser);
}
private Task<AppUser> CurrentUser =>
userManager.FindByNameAsync(HttpContext.User.Identity.Name);
}
}
```

代码清单 30-2. 在 `Controllers` 文件夹的 `HomeController.cs` 文件中添加对自定义属性的支持

新的 `CurrentUser` 属性使用 `UserManager<AppUser>` 类来检索表示当前用户的 `AppUser` 实例。`AppUser` 对象在 `UserProps` 操作方法的 `GET` 版本中用作视图模型对象，而 `POST` 方法则使用它来更新新的 `City` 和 `QualificationLevel` 属性的值。

`GetData` 方法已更新，使其返回的字典包含当前用户的自定义属性值，这意味着这些属性的值将显示在 `Index` 和 `OtherAction` 操作方法显示的视图中。

为了给 `UserProps` 操作方法提供视图，我在 `Views/Home` 文件夹中添加了一个名为 `UserProps.cshtml` 的视图，并添加了代码清单 30-3 中所示的标记。

```html
@model AppUser
@Model.UserName

选择城市

选择城市

提交
取消
```

代码清单 30-3. `Views/Home` 文件夹中 `UserProps.cshtml` 文件的内容

该视图包含一个带有 `select` 元素的表单，这些元素填充了代码清单 30-1 中定义的枚举值。提交表单时，将从 Identity 中检索表示当前用户的 `AppUser` 对象，并使用用户选择的值更新自定义属性的值，如下所示：

```csharp
...
AppUser user = await CurrentUser;
user.City = city;
user.Qualifications = qualifications;
await userManager.UpdateAsync(user);
return RedirectToAction("Index");
...
```

请注意，我必须通过调用 `UpdateAsync` 方法明确告知用户管理器更新用户的数据库记录以反映更改。之前我无需这样做，因为在我用于进行 Identity 更改的方法中已经为我调用了 `UpdateAsync` 方法，但当你直接更改属性时，你需要负责告知用户管理器执行更新。

## 准备数据库迁移

所有支持新属性的应用程序基础设施都已就位，剩下的就是更新数据库，使其表能够存储自定义属性值。

Entity Framework Core 没有对种子数据处理的内置支持，因此在创建迁移时必须小心禁用种子数据，如代码清单 30-4 所示；否则，代码清单 30-1 中添加到模型类的新属性将导致错误。一旦创建并应用了数据库迁移，可以重新启用种子数据语句。

```csharp
...
public void Configure(IApplicationBuilder app) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseAuthentication();
app.UseMvcWithDefaultRoute();
//    AppIdentityDbContext.CreateAdminAccount(app.ApplicationServices,
//        Configuration).Wait();
}
...
```

代码清单 30-4. 在 `Users` 文件夹的 `Startup.cs` 文件中禁用数据库种子数据

禁用种子数据后，下一步是创建新的数据库迁移，其中将包含更新数据库架构所需的 SQL 命令。使用命令提示符或 PowerShell 窗口在 `Users` 项目文件夹中运行以下命令：

```
dotnet ef migrations add CustomProperties
```

此命令完成后，您将在 `Migrations` 文件夹中看到一个名称包含 `CustomProperties` 的新文件。确切名称包含一个数字 ID，但如果您打开此文件，可以看到一个包含名为 `Up` 方法的 C# 类，该方法执行向数据库添加自定义属性支持所需的 SQL 命令。还有一个名为 `Down` 的方法，它执行将数据库降级到先前架构的命令。

下一步是将数据库迁移到新架构，通过运行以下命令完成：

```
dotnet ef database update
```

命令完成后，数据库中存储用户数据的表将包含表示自定义属性的新列。

**警告**

### 数据库迁移注意事项

在生产数据库上执行数据库迁移时要格外小心，因为生产数据库包含真实的用户数据。很容易创建出删除列或整个表的迁移，这可能会造成毁灭性的影响。请确保彻底测试数据库迁移的效果，并确保已备份关键数据，以防出现问题。

## 测试自定义属性

要测试迁移的效果，请启动应用程序并以其中一个 Identity 用户身份进行身份验证（例如，使用电子邮件`alice@example.com`和密码`secret123`）。通过身份验证后，您将看到`City`和`QualificationLevel`属性的默认值。可以通过请求`/Home/UserProps` URL 来更改这些属性，选择新值，然后单击 Submit 按钮，这将更新数据库并将浏览器重定向回`/Home` URL，该 URL 将显示新值，如图 30-3 所示。

![A338050_7_En_30_Fig3_HTML.jpg](img/A338050_7_En_30_Fig3_HTML.jpg)

**图 30-3.** 使用自定义用户属性

## 使用声明和策略

在较旧的用户管理系统中，例如 ASP.NET Membership（ASP.NET Core Identity 的前身），应用程序被认为是用户所有信息的权威来源，本质上将应用程序视为一个封闭世界，并信任其中包含的数据。

这是一种根深蒂固的软件开发方法，以至于很难意识到正在发生什么，但您在第 29 章中看到了封闭世界技术的一个示例，当时我根据存储在数据库中的凭据对用户进行身份验证，并根据与这些凭据关联的角色授予访问权限。在本章中，当我向用户类添加属性时，我做了同样的事情。我管理用户身份验证和授权所需的每一条信息都来自我的应用程序内部——对于许多 Web 应用程序来说，这是一种完全令人满意的方法，这就是我如此深入地演示这些技术的原因。

ASP.NET Core Identity 还支持另一种处理用户的方法，当 MVC 应用程序不是用户信息的唯一来源时，这种方法效果很好，并且可以用于以比传统角色更灵活、更流畅的方式授权用户。这种替代方法使用声明，在本节中，我将描述 ASP.NET Core Identity 如何支持基于声明的授权。

> **提示：** 您不必在应用程序中使用声明，正如第 29 章所示，ASP.NET Core Identity 完全可以为应用程序提供身份验证和授权服务，而无需理解声明。

### 理解声明

声明是关于用户的一条信息，以及关于该信息来源的一些信息。理解声明的最简单方法是通过一些实际演示，否则任何讨论都会变得过于抽象而无法真正有用。首先，我在`Controllers`文件夹中添加了一个名为`ClaimsController.cs`的类文件，并用它来定义清单 30-5 中所示的控制器。

> **提示：** 当我定义代码并描述此示例的类时，您可能会感到有些迷茫。暂时不要担心细节——请坚持看下去，直到您看到我定义的操作方法和视图的输出。最重要的是，这将有助于将声明置于正确的视角。

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;

namespace Users.Controllers {
    public class ClaimsController : Controller {
        [Authorize]
        public ViewResult Index() => View(User?.Claims);
    }
}
```

**清单 30-5.** `Controllers`文件夹中`ClaimsController.cs`文件的内容

您可以通过不同方式获取与用户关联的声明。`User`属性（也可作为`HttpContext.User`属性使用）返回一个`ClaimsPrincipal`对象，这是我在此示例中使用的方法。与用户关联的声明集通过`ClaimsPrincipal`的方法和属性访问，如表 30-3 所述。

**表 30-3.** `ClaimsPrincipal`类的选定成员

| 名称 | 描述 |
| --- | --- |
| `Identity` | 获取与当前用户关联的`IIdentity`值，如下节所述。 |
| `FindAll(type)` / `FindAll(<predicate>)` | 这些方法返回特定类型或与谓词匹配的所有声明。 |
| `FindFirst(type)` / `FindFirst(<predicate>)` | 这些方法返回特定类型或与谓词匹配的第一个声明。 |
| `HasClaim(type, value)` / `HasClaim(<predicate>)` | 如果用户具有指定类型和指定值的声明，或者存在与谓词匹配的声明，则这些方法返回`true`。 |
| `IsInRole(name)` | 如果用户是指定名称角色的成员，则返回`true`。 |

正如我在第 28 章中解释的，`HttpContext.User.Identity`属性返回`IIdentity`接口的实现，在使用 ASP.NET Core Identity 时，它是一个`ClaimsIdentity`对象，表 30-4 显示了它定义的与本章节相关的成员。

**表 30-4.** `ClaimsIdentity`类定义的选定成员

| 名称 | 描述 |
| --- | --- |
| `Claims` | 返回代表用户声明的`Claim`对象枚举。 |
| `AddClaim(claim)` | 向用户身份添加一个声明。 |
| `AddClaims(claims)` | 向用户身份添加一个`Claim`对象枚举。 |
| `HasClaim(predicate)` | 如果用户身份包含与指定谓词匹配的声明，则返回 true。 |
| `RemoveClaim(claim)` | 从用户身份中移除一个声明。 |

还有其他可用的方法和属性，但表中的这些是 Web 应用程序中最常用的，原因在我演示声明如何融入更广泛的 ASP.NET Core 平台时会变得显而易见。

在清单 30-5 中，我使用`Controller.User`属性获取`ClaimsPrincipal`对象，并将`Claims`属性的值作为默认视图的视图模型传递。一个`Claim`对象代表关于用户的一条数据，`Claim`类定义了表 30-5 中所示的属性。

**表 30-5.** `Claim`类定义的属性

| 名称 | 描述 |
| --- | --- |
| `Issuer` | 返回提供该声明的系统名称 |
| `Subject` | 返回声明所引用的用户的`ClaimsIdentity`对象 |
| `Type` | 返回声明所代表的信息类型 |
| `Value` | 返回声明所代表的信息片段 |

为了显示与用户关联的声明的详细信息，我创建了`Views/Claims`文件夹，在其中创建了一个名为`Index.cshtml`的文件，并添加了清单 30-6 中所示的标记。

```html
@model IEnumerable<Claim>

<table class="table table-sm table-bordered">
    <tr>
        <th>Subject</th>
        <th>Issuer</th>
        <th>Type</th>
        <th>Value</th>
    </tr>
    @if (Model == null || Model.Count() == 0) {
        <tr><td colspan="4" class="text-center">No Claims</td></tr>
    } else {
        @foreach (var claim in Model.OrderBy(x => x.Type)) {
            <tr>
                <td>@claim.Subject.Name</td>
                <td>@claim.Issuer</td>
                <td>@claim.Type</td>
                <td>@claim.Value</td>
            </tr>
        }
    }
</table>
```

**清单 30-6.** `Views/Claims`文件夹中`Index.cshtml`文件的内容

该视图使用表格来显示视图模型中提供的每个声明。`Claim.Type` 属性的值是 Microsoft 架构的 URI，这并不特别有用。常用的架构被用作 `System.Security.Claims.ClaimTypes` 类中字段的值，因此为了让 `Index.cshtml` 视图的输出更易于阅读，我为显示 `Type` 属性的 `td` 元素添加了一个自定义属性，如下所示：

```
...
...
```

我在 `Infrastructure` 文件夹中添加了一个名为 `ClaimTypeTagHelper.cs` 的类文件，并用它创建了一个标签助手，将属性值转换为更易读的字符串，如清单 30-7 所示。

## 清单 30-7

```csharp
using System.Linq;
using System.Reflection;
using System.Security.Claims;
using Microsoft.AspNetCore.Razor.TagHelpers;
namespace Users.Infrastructure {
[HtmlTargetElement("td", Attributes = "identity-claim-type")]
public class ClaimTypeTagHelper : TagHelper {
[HtmlAttributeName("identity-claim-type")]
public string ClaimType { get; set; }
public override void Process(TagHelperContext context,
TagHelperOutput output) {
bool foundType = false;
FieldInfo[] fields = typeof(ClaimTypes).GetFields();
foreach (FieldInfo field in fields) {
if (field.GetValue(null).ToString() == ClaimType) {
output.Content.SetContent(field.Name);
foundType = true;
}
}
if (!foundType) {
output.Content.SetContent(ClaimType.Split('/', '.').Last());
}
}
}
}
```

Infrastructure 文件夹中 `ClaimTypeTagHelper.cs` 文件的内容

为了理解为什么我创建了一个使用声明却没有真正解释它们是什么的控制器，请启动应用程序并以用户 Alice 的身份进行身份验证（使用电子邮件地址 `alice@example.com` 和密码 `secret123`）。一旦通过身份验证，请求 `/Claims` URL 即可查看与该用户关联的声明，如图 30-4 所示。

![A338050_7_En_30_Fig4_HTML.jpg](img/A338050_7_En_30_Fig4_HTML.jpg)

### 图 30-4

Claims 控制器的 Index 操作输出

图中的细节可能难以辨认，因此我在表 30-6 中重现了这些内容。

### 表 30-6

图 30-4 中显示的数据

| Subject | Issuer | Type | Value |
| --- | --- | --- | --- |
| `Alice` | `LOCAL AUTHORITY` | `SecurityStamp` | Unique ID |
| `Alice` | `LOCAL AUTHORITY` | `Role` | `Users` |
| `Alice` | `LOCAL AUTHORITY` | `Role` | `Employees` |
| `Alice` | `LOCAL AUTHORITY` | `Name` | `Alice` |
| `Alice` | `LOCAL AUTHORITY` | `NameIdentifier` | Alice’s user ID |

该表展示了声明最重要的方面，即我在第 29 章实现传统身份验证和授权功能时已经在使用它们。你可以看到，一些声明与用户身份相关（`Name` 声明是 `Alice`，`NameIdentifier` 声明是 Alice 在 ASP.NET Core Identity 数据库中的唯一用户 ID）。其他声明则显示角色成员身份——表中包含两个 `Role` 声明，反映了 Alice 同时被分配到 `Users` 和 `Employees` 角色的事实。

当这些信息以一组声明的形式表达时，其不同之处在于你可以确定数据的来源。表中显示的所有声明的 `Issuer` 属性都设置为 `LOCAL AUTHORITY`，这表明用户的身份已由应用程序建立。

那么，既然你已经看到了一些声明示例，我可以更轻松地描述什么是声明：声明是关于用户的任何一条可供应用程序使用的信息，包括用户的身份和角色成员身份。而且，正如你所见，我在前面章节中定义的用户信息已由 ASP.NET Core Identity 自动作为声明提供。虽然声明起初可能令人困惑，但它们并没有什么神奇之处，并且与 MVC 应用程序的其他方面一样，一旦你揭开帷幕，了解它们实际的工作原理，就会发现它们远没有那么令人生畏。

## 创建声明

声明之所以有趣，是因为应用程序可以从多个来源获取声明，而不仅仅依赖本地数据库获取用户信息。在“使用第三方身份验证”部分，我将向你展示如何通过第三方系统对用户进行身份验证，届时你会看到一个真实的例子。但目前，我将在示例项目中添加一个模拟提供声明信息的系统的类。清单 30-8 显示了我添加到 `Infrastructure` 文件夹中的 `LocationClaimsProvider.cs` 文件的内容。

```csharp
using System.Security.Claims;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Authentication;
namespace Users.Infrastructure {
public class LocationClaimsProvider : IClaimsTransformation {
public Task TransformAsync(ClaimsPrincipal principal) {
if (principal != null && !principal.HasClaim(c =>
c.Type == ClaimTypes.PostalCode)) {
ClaimsIdentity identity = principal.Identity as ClaimsIdentity;
if (identity != null && identity.IsAuthenticated
&& identity.Name != null) {
if (identity.Name.ToLower() == "alice") {
identity.AddClaims(new Claim[] {
CreateClaim(ClaimTypes.PostalCode, "DC 20500"),
CreateClaim(ClaimTypes.StateOrProvince, "DC")
});
} else {
identity.AddClaims(new Claim[] {
CreateClaim(ClaimTypes.PostalCode, "NY 10036"),
CreateClaim(ClaimTypes.StateOrProvince, "NY")
});
}
}
}
return Task.FromResult(principal);
}
private static Claim CreateClaim(string type, string value) =>
new Claim(type, value, ClaimValueTypes.String, "RemoteClaims");
}
}
```

### 清单 30-8

Infrastructure 文件夹中 `LocationClaimsProvider.cs` 文件的内容

`TransformAsync` 方法由 `IClaimsTransformation` 接口定义，它接收一个 `ClaimsPrincipal` 并对其进行检查，将其 `Identity` 属性的值转换为 `ClaimsIdentity` 对象。然后使用 `Name` 属性的值来创建关于用户邮政编码和州的声明。

这个类模拟了一个系统，例如中央 HR 数据库，它可能是员工位置信息的权威来源。为了注册声明源，我在 `Startup` 类的 `ConfigureServices` 方法中定义了一个服务，如清单 30-9 所示。

# 声明转换与授权策略

清单 30-9：在 `Users` 文件夹的 `Startup.cs` 文件中启用声明转换

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Configuration;
using Microsoft.AspNetCore.Identity;
using Microsoft.EntityFrameworkCore;
using Users.Models;
using Users.Infrastructure;
using Microsoft.AspNetCore.Authentication;
namespace Users {
public class Startup {
public Startup(IConfiguration configuration) =>
Configuration = configuration;
public IConfiguration Configuration { get; }
public void ConfigureServices(IServiceCollection services) {
services.AddTransient<IPasswordValidator<AppUser>,
CustomPasswordValidator>();
services.AddTransient<IUserValidator<AppUser>,
CustomUserValidator>();
services.AddSingleton<IClaimsTransformation,
LocationClaimsProvider>();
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

每次收到请求时，声明转换中间件都会调用 `LocationClaimsProvider.TransformAsync` 方法，该方法模拟我的 HR 数据源并创建自定义声明。你可以通过启动应用程序、以用户身份进行身份验证并请求 `/Claims` URL 来查看自定义声明的效果。图 30-5 显示了 Alice 的声明。你可能需要注销并重新登录才能看到变化。

![A338050_7_En_30_Fig5_HTML.jpg](img/A338050_7_En_30_Fig5_HTML.jpg)

图 30-5：为用户定义附加声明

从多个位置获取声明意味着应用程序不必重复存储其他地方已有的数据，并且允许集成来自外部各方的数据。`Claim.Issuer` 属性会告诉你声明的来源，这有助于你判断数据的可能准确度，以及你在应用程序中应给予该数据多大的权重。例如，从中央 HR 数据库获取的位置数据可能比从外部邮件列表提供商获取的数据更准确、更可信。

## 创建自定义身份声明

如果你想向应用程序添加自定义本地声明，可以在创建新用户时进行。`UserManager<T>` 类提供了 `AddClaimAsync` 和 `AddClaimsAsync` 方法，可用于定义本地声明，这些声明随后会存储在数据库中，并在用户通过身份验证时自动检索（这意味着你无需依赖声明转换功能）。但是，在使用这些方法之前，请考虑你存储的数据将如何保持最新，以及你的应用程序是否更适合从其源动态检索数据。正如我在下一节中解释的那样，声明用于授权检查，而过时的声明数据可能允许用户访问他们本应被禁止访问的应用程序部分，并阻止他们访问已被授予权限的区域。

## 使用策略

一旦你拥有了一些可用的声明，就可以比使用标准角色更灵活地管理用户对应用程序的访问。角色的问题在于它们是静态的，一旦用户被分配到一个角色，该用户就会一直保持成员身份，直到被明确移除。例如，这就是大公司的长期员工最终能够令人难以置信地访问内部系统的原因：他们为每份新工作分配了所需的角色，但旧角色很少被移除。

声明用于构建授权策略，这些策略是应用程序配置的一部分，并通过 `Authorize` 属性应用于操作方法或控制器。清单 30-10 显示了一个简单的策略，该策略仅允许具有特定声明类型和值的用户访问。

```markdown
## 清单 30-10：在 `Users` 文件夹的 `Startup.cs` 文件中创建声明策略

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Configuration;
using Microsoft.AspNetCore.Identity;
using Microsoft.EntityFrameworkCore;
using Users.Models;
using Users.Infrastructure;
using Microsoft.AspNetCore.Authentication;
using System.Security.Claims;
namespace Users {
public class Startup {
public Startup(IConfiguration configuration) =>
Configuration = configuration;
public IConfiguration Configuration { get; }
public void ConfigureServices(IServiceCollection services) {
services.AddTransient<IPasswordValidator<AppUser>,
CustomPasswordValidator>();
services.AddTransient<IUserValidator<AppUser>,
CustomUserValidator>();
services.AddSingleton<IClaimsTransformation,
LocationClaimsProvider>();
services.AddAuthorization(opts => {
opts.AddPolicy("DCUsers", policy => {
policy.RequireRole("Users");
policy.RequireClaim(ClaimTypes.StateOrProvince, "DC");
});
});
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

`AddAuthorization` 方法设置授权策略，并提供一个 `AuthorizationOptions` 对象，该对象定义了表 30-7 中描述的成员。

## 表 30-7：`AuthorizationOptions` 类定义的成员

| 名称 | 描述 |
| --- | --- |
| `DefaultPolicy` | 此属性返回默认授权策略，当 `Authorize` 属性不带任何参数应用时使用该策略。默认情况下，此策略检查用户是否已通过身份验证。 |
| `AddPolicy(name, expression)` | 此方法用于定义新策略，如下文所述。 |

策略使用 `AddPolicy` 方法定义，该方法与一个 lambda 表达式配合使用，该表达式对 `AuthorizationPolicyBuilder` 对象进行操作，使用表 30-8 中描述的方法逐步构建策略。

## 表 30-8：`AuthorizationPolicyBuilder` 类定义的部分方法

| 名称 | 描述 |
| --- | --- |
| `RequireAuthenticatedUser()` | 此方法要求请求与已通过身份验证的用户关联。 |
| `RequireUserName(name)` | 此方法要求请求与指定用户关联。 |
| `RequireClaim(type)` | 此方法要求用户具有指定类型的声明。仅检查声明是否存在，任何值都将被接受。 |
| `RequireClaim(type, values)` | 此方法要求用户具有指定类型的声明，并且其值在某个值范围内。值可以表示为逗号分隔的参数或 `IEnumerable<string>`。 |
| `RequireRole(roles)` | 此方法要求用户具有某个角色的成员资格。多个角色可以指定为逗号分隔的参数或 `IEnumerable<string>`，满足其中任何一个角色的成员资格即可。 |
| `AddRequirements(requirement)` | 此方法用于向策略添加自定义需求，具体说明见“创建自定义策略需求”一节。 |

清单 30-10 中的策略要求用户必须属于 `Users` 角色，并且拥有值为 `DC` 的 `StateOrProvince` 声明。当存在多个需求时，必须满足所有需求才能获得授权。

`AddPolicy` 方法的第一个参数是策略的名称，在应用该策略时可通过此名称引用。清单 30-10 中的策略名称为 `DCUsers`，该名称被用于 `Authorize` 属性中，以将策略应用于清单 30-11 中的 `Home` 控制器。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Authorization;
using Users.Models;
using Microsoft.AspNetCore.Identity;
using System.Threading.Tasks;
using System.ComponentModel.DataAnnotations;
namespace Users.Controllers {
public class HomeController : Controller {
private UserManager userManager;
public HomeController(UserManager userMgr) {
userManager = userMgr;
}
[Authorize]
public IActionResult Index() => View(GetData(nameof(Index)));
//[Authorize(Roles = "Users")]
[Authorize(Policy = "DCUsers")]
public IActionResult OtherAction() => View("Index",
GetData(nameof(OtherAction)));
// ...为简洁起见，省略了其他方法...
private Task CurrentUser =>
userManager.FindByNameAsync(HttpContext.User.Identity.Name);
}
}
```

清单 30-11. 在 Controllers 文件夹中的 `HomeController.cs` 文件中应用授权策略

`Policy` 属性用于指定保护操作方法所使用的策略名称。其结果是，当请求目标为 `OtherAction` 方法时，会对用户拥有的角色和声明进行组合检查。只有 `Alice` 账户同时具备正确的角色成员身份和声明组合，你可以通过运行应用程序、以不同用户身份进行身份验证并请求 `/Home/OtherAction` URL 来验证这一点。

## 创建自定义策略需求
```

# 自定义授权需求与处理程序

内置需求会检查特定值，这是一个很好的起点，但无法处理所有授权场景。例如，如果应禁止对某个特定声明值的访问，那么使用内置需求就会变得棘手，因为它们本身并不支持这种检查。

幸运的是，策略系统可以通过自定义需求进行扩展，这些需求是实现 `IAuthorizationRequirement` 接口的类，以及自定义授权处理程序，这些处理程序是 `AuthorizationHandler` 类的子类，用于评估给定请求的需求。为了演示，我在 `Infrastructure` 文件夹中添加了一个名为 `BlockUsersRequirement.cs` 的文件，并用它来定义清单 30-12 中所示的自定义需求和处理程序。

## 代码示例：BlockUsersRequirement.cs

```
using System;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Authorization;
namespace Users.Infrastructure {
public class BlockUsersRequirement : IAuthorizationRequirement {
public BlockUsersRequirement(params string[] users) {
BlockedUsers = users;
}
public string[] BlockedUsers { get; set; }
}
public class BlockUsersHandler : AuthorizationHandler {
protected override Task HandleRequirementAsync(
AuthorizationHandlerContext context,
BlockUsersRequirement requirement) {
if (context.User.Identity != null && context.User.Identity.Name != null
&& !requirement.BlockedUsers
.Any(user => user.Equals(context.User.Identity.Name,
StringComparison.OrdinalIgnoreCase))) {
context.Succeed(requirement);
} else {
context.Fail();
}
return Task.CompletedTask;
}
}
}
```

清单 30-12. `Infrastructure` 文件夹中 `BlockUsersRequirement.cs` 文件的内容

## 类说明

`BlockUserRequirement` 类是需求，用于指定创建策略所需的数据，在本例中是一个不会被授权的用户列表。`BlockUsersHandler` 类负责使用需求数据评估授权请求，它派生自 `AuthorizationHandler<T>` 类，其中 `T` 是需求类的类型。

当授权系统需要检查对资源的访问权限时，会调用处理程序类上的 `Handle` 方法。该方法的参数是一个 `AuthorizationHandlerContext` 对象（其成员定义见表 30-9）以及需求对象，该对象提供了执行检查所需的数据。

### 表 30-9. 选定的 `AuthorizationHandlerContext` 成员

| 名称 | 描述 |
| --- | --- |
| `User` | 此属性返回与请求关联的 `ClaimsPrincipal`。 |
| `Succeed(requirement)` | 如果请求满足需求，则调用此方法。参数是 `Handle` 方法接收到的 `IAuthorizationRequirement` 对象。 |
| `Fail()` | 如果请求未能满足需求，则调用此方法。 |
| `Resource` | 此属性返回一个对象，用于授权对单个应用程序资源的访问，如“使用策略授权对资源的访问”一节所述。 |

清单 30-12 中的需求处理程序会检查用户名是否在 `BlockUsersRequirement` 对象提供的禁止列表中，并相应地调用 `Succeed` 或 `Fail` 方法。应用自定义需求需要进行两项配置更改，如清单 30-13 所示。

## 配置示例：Startup.cs

```
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Configuration;
using Microsoft.AspNetCore.Identity;
using Microsoft.EntityFrameworkCore;
using Users.Models;
using Users.Infrastructure;
using Microsoft.AspNetCore.Authentication;
using System.Security.Claims;
using Microsoft.AspNetCore.Authorization;
namespace Users {
public class Startup {
public Startup(IConfiguration configuration) =>
Configuration = configuration;
public IConfiguration Configuration { get; }
public void ConfigureServices(IServiceCollection services) {
services.AddTransient,
CustomPasswordValidator>();
services.AddTransient,
CustomUserValidator>();
services.AddSingleton();
services.AddTransient();
services.AddAuthorization(opts => {
opts.AddPolicy("DCUsers", policy => {
policy.RequireRole("Users");
policy.RequireClaim(ClaimTypes.StateOrProvince, "DC");
});
opts.AddPolicy("NotBob", policy => {
policy.RequireAuthenticatedUser();
policy.AddRequirements(new BlockUsersRequirement("Bob"));
});
});
services.AddDbContext(options =>
options.UseSqlServer(
Configuration["Data:SportStoreIdentity:ConnectionString"]));
services.AddIdentity(opts => {
opts.User.RequireUniqueEmail = true;
//opts.User.AllowedUserNameCharacters = "abcdefghijklmnopqrstuvwxyz";
opts.Password.RequiredLength = 6;
opts.Password.RequireNonAlphanumeric = false;
opts.Password.RequireLowercase = false;
opts.Password.RequireUppercase = false;
opts.Password.RequireDigit = false;
}).AddEntityFrameworkStores()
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

清单 30-13. 在 `Users` 文件夹中的 `Startup.cs` 文件中应用自定义授权需求

第一步是将处理程序类作为 `IAuthorizationHandler` 接口的实现注册到服务提供程序中。第二步是使用 `AddRequirements` 方法将自定义需求添加到策略中，如下所示：

```csharp
...
opts.AddPolicy("NotBob", policy => {
policy.RequireAuthenticatedUser();
policy.AddRequirements(new BlockUsersRequirement("Bob"));
});
...
```

结果是一个策略，要求经过身份验证的用户不能是 Bob，并且可以通过指定策略名称，在 `Authorize` 特性中应用该策略，如清单 30-14 所示。

```csharp
...
//[Authorize(Roles = "Users")]
[Authorize(Policy = "DCUsers")]
public IActionResult OtherAction() => View("Index", GetData(nameof(OtherAction)));
[Authorize(Policy = "NotBob")]
public IActionResult NotBob() => View("Index", GetData(nameof(NotBob)));
...
清单 30-14. 在 HomeController.cs 文件中应用自定义策略
```

如果你以 Bob 身份通过身份验证，将无法访问 `/Home/NotBob` URL，但所有其他用户账户将被授予访问权限。

## 使用策略授权对资源的访问

策略也可用于控制对单个资源的访问，这是一个通用术语，指代应用程序使用的任何数据项，这些数据项需要比操作方法级别更精细的管理。作为演示，我在 `Models` 文件夹中添加了一个名为 `ProtectedDocument.cs` 的文件，并用它定义了一个表示文档的类，该类包含一些所有权属性，如清单 30-15 所示。

```csharp
namespace Users.Models {
public class ProtectedDocument {
public string Title { get; set; }
public string Author { get; set; }
public string Editor { get; set; }
}
}
清单 30-15. Models 文件夹中 ProtectedDocument.cs 文件的内容
```

这只是一个真实文档的占位符，关键点在于每个文档只能由两个人编辑：作者和编辑者。真实的文档需要内容、变更跟踪以及许多其他功能，但对于这个示例来说已经足够了。我在 `Controllers` 文件夹中添加了一个名为 `DocumentController.cs` 的类文件，并用它创建了清单 30-16 所示的控制器。

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using System.Linq;
using Users.Models;
namespace Users.Controllers {
[Authorize]
public class DocumentController : Controller {
private ProtectedDocument[] docs = new ProtectedDocument[] {
new ProtectedDocument { Title = "Q3 Budget", Author = "Alice",
Editor = "Joe"},
new ProtectedDocument { Title = "Project Plan", Author = "Bob",
Editor = "Alice"}
};
public ViewResult Index() => View(docs);
public ViewResult Edit(string title) {
return View("Index", docs.FirstOrDefault(d => d.Title == title));
}
}
}
清单 30-16. Controllers 文件夹中 DocumentController.cs 文件的内容
```

该控制器维护一组固定的 `ProtectedDocument` 对象。`ProtectedDocument` 对象在 `Index` 操作中使用，该操作将所有文档传递给 `View` 方法；以及 `Edit` 操作，该操作根据 `title` 参数选择一个文档。这两个操作方法都使用一个名为 `Index.chstml` 的视图，我将其添加到一个名为 `Views/Document` 的新文件夹中，如清单 30-17 所示。

```html
@if (Model is IEnumerable) {

文档 (@User?.Identity?.Name)

标题作者编辑者
@foreach (var doc in Model) {

@doc.Title
@doc.Author
@doc.Editor

编辑

}

} else {

正在编辑 @Model.Title (@User?.Identity?.Name)

文档编辑功能将在此处显示...

完成
}
注销
清单 30-17. Views/Document 文件夹中 Index.cshtml 文件的内容
```

如果视图模型是 `ProtectedDocument` 对象的序列，则视图会显示一个表格，每个文档占一行，显示作者和编辑者的名称，以及指向 `Edit` 操作的链接。如果视图模型是单个 `ProtectedDocument`，则视图会显示一些占位内容，用于表示真实应用程序中提供编辑功能的位置。

目前，唯一的授权限制是应用于 `DocumentController` 类的 `Authorize` 特性，这意味着任何用户都可以编辑任何文档，而不仅仅是作者和编辑者。你可以通过运行应用程序，请求 `/Document` URL，以任何应用程序用户身份进行身份验证，然后点击文档的“编辑”按钮来查看这一点。例如，图 30-6 显示了用户 Joe 正在编辑 Project Plan 文档。

![A338050_7_En_30_Fig6_HTML.jpg](img/A338050_7_En_30_Fig6_HTML.jpg)

图 30-6. 编辑文档

## 创建资源授权策略和处理程序

在操作方法级别限制对单个文档的访问很困难，因为 `Authorize` 特性在操作方法被调用之前就会进行评估。这意味着授权决策是在检索并检查 `ProtectedDocument` 对象之前做出的，而哪些用户应被允许访问文档的详细信息此时尚未揭示。

解决这个问题的方法是创建一个知道如何处理 `ProtectedDocument` 对象的授权策略和处理程序，并在操作方法内部使用它们，一旦用户详细信息被揭示。作为演示，我在 `Infrastructure` 文件夹中添加了一个名为 `DocumentAuthorization.cs` 的文件，并定义了清单 30-18 中所示的类。

```csharp
using System;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Authorization;
using Users.Models;
namespace Users.Infrastructure {
public class DocumentAuthorizationRequirement : IAuthorizationRequirement {
public bool AllowAuthors { get; set; }
public bool AllowEditors { get; set; }
}
public class DocumentAuthorizationHandler
: AuthorizationHandler {
protected override Task HandleRequirementAsync(
AuthorizationHandlerContext context,
DocumentAuthorizationRequirement requirement) {
ProtectedDocument doc = context.Resource as ProtectedDocument;
string user = context.User.Identity.Name;
StringComparison compare = StringComparison.OrdinalIgnoreCase;
if (doc != null && user != null &&
(requirement.AllowAuthors && doc.Author.Equals(user, compare))
|| (requirement.AllowEditors && doc.Editor.Equals(user, compare))) {
context.Succeed(requirement);
} else {
context.Fail();
}
return Task.CompletedTask;
}
}
}
清单 30-18. Infrastructure 文件夹中 DocumentAuthorization.cs 文件的内容
```

`AuthorizationHandlerContext` 对象提供了一个 `Resource` 属性，该属性提供了对可被检查以进行授权的对象的访问。`DocumentAuthorizationHandler` 类检查 `Resource` 属性是否为 `ProtectedDocument` 对象，如果是，则检查当前用户是否为作者或编辑者，以及 `DocumentAuthorizationRequirement` 对象是否允许编辑者或作者访问该文档。

在清单 30-19 中，我将 `DocumentAuthorizationHandler` 类注册为 `DocumentAuthorizationRequirement` 需求的处理程序，并定义了一个包含此需求的策略。

```csharp
...
public void ConfigureServices(IServiceCollection services) {
services.AddTransient<IPasswordValidator<AppUser>, CustomPasswordValidator>();
services.AddTransient<IUserValidator<AppUser>, CustomUserValidator>();
services.AddSingleton<IAuthorizationHandler, BlockUsersHandler>();
services.AddTransient<IAuthorizationHandler, DocumentAuthorizationHandler>();
services.AddTransient<IAuthorizationHandler, DocumentAuthorizationHandler>();
services.AddAuthorization(opts => {
opts.AddPolicy("DCUsers", policy => {
policy.RequireRole("Users");
policy.RequireClaim(ClaimTypes.StateOrProvince, "DC");
});
opts.AddPolicy("NotBob", policy => {
policy.RequireAuthenticatedUser();
policy.AddRequirements(new BlockUsersRequirement("Bob"));
});
opts.AddPolicy("AuthorsAndEditors", policy => {
policy.AddRequirements(new DocumentAuthorizationRequirement {
AllowAuthors = true,
AllowEditors = true
});
});
});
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
清单 30-19. 在 Users 文件夹的 Startup.cs 文件中注册处理程序并定义策略
```

最后一步是在操作方法中应用授权策略，如清单 30-20 所示。

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using System.Linq;
using Users.Models;
using System.Threading.Tasks;
namespace Users.Controllers {
[Authorize]
public class DocumentController : Controller {
private ProtectedDocument[] docs = new ProtectedDocument[] {
new ProtectedDocument { Title = "Q3 Budget", Author = "Alice",
Editor = "Joe"},
new ProtectedDocument { Title = "Project Plan", Author = "Bob",
Editor = "Alice"}
};
private IAuthorizationService authService;
public DocumentController(IAuthorizationService auth) {
authService = auth;
}
public ViewResult Index() => View(docs);
public async Task Edit(string title) {
ProtectedDocument doc = docs.FirstOrDefault(d => d.Title == title);
AuthorizationResult authorized = await authService.AuthorizeAsync(User,
doc, "AuthorsAndEditors");
if (authorized.Succeeded) {
return View("Index", doc);
} else {
return new ChallengeResult();
}
}
}
}
清单 30-20. 在 Controllers 文件夹的 DocumentController.cs 文件中应用策略
```

控制器构造函数定义了一个 `IAuthorizationService` 参数，该参数提供了可用于评估授权策略的方法，并通过依赖注入进行解析。在 `Edit` 方法中，我调用了 `AuthorizeAsync` 方法，传入了当前用户、`ProtectedDocument` 对象以及我想要应用的策略名称。如果 `AuthorizeAsync` 方法返回的结果为 `true`，则授权通过，并调用 `View` 方法。如果结果为 `false`，则存在授权问题，我会返回一个 `ChallengeResult` 对象，如第 17 章所述，该对象会告知 MVC 发生了授权失败。

你可以通过运行应用程序并以不同用户身份请求 `/Document` URL 来查看效果。例如，如果你以 Joe 的身份进行身份验证，那么你将能够编辑预算文档，但无法编辑项目计划。

# 使用第三方身份验证

像 ASP.NET Core Identity 这样基于声明的系统的一个优势在于，任何声明都可以来自外部系统，甚至包括那些用于向应用程序标识用户的声明。这意味着其他系统可以代表应用程序对用户进行身份验证，而 ASP.NET Core Identity 正是基于这一理念，使得通过第三方（如 Microsoft、Google、Facebook 和 Twitter）添加对用户身份验证的支持变得简单易行。

使用第三方身份验证有一些显著的好处：许多用户已经拥有账户，用户可以选择使用双因素身份验证，并且你无需在应用程序中管理用户凭据。在接下来的章节中，我将向你展示如何为 Google 用户设置和使用第三方身份验证。

## 向 Google 注册应用程序

第三方身份验证服务通常要求应用程序先进行注册，然后才能对用户进行身份验证。注册过程的结果是获得凭据，这些凭据将包含在向第三方服务发出的身份验证请求中。Google 的注册过程在 `http://console.developers.google.com` 上执行，并遵循 `http://developers.google.com/identity/sign-in/web/devconsole-project` 上的说明。你必须指定一个回调 URL，对于默认配置，该 URL 为 `/signin-google`。如果你处于开发阶段，请将回调 URL 设置为 `http://localhost:port/signin-google`。对于生产应用程序，请创建一个包含公共主机名和端口的 URL。

完成注册过程后，你将收到一个客户端 ID（用于向 Google 标识你的应用程序）和一个客户端密钥（用作安全预防措施，以防止其他应用程序冒充你的应用程序）。

> **注意**
>
> 你必须注册自己的应用程序，并使用注册过程生成的客户端 ID 和客户端密钥。除非你将凭据替换为你的应用程序独有的值，否则本节中的代码将无法运行。

### 启用 Google 身份验证

ASP.NET Core Identity 内置支持通过 Microsoft、Google、Facebook 和 Twitter 账户对用户进行身份验证，并且对任何支持 `OAuth` 的身份验证服务提供更通用的支持。每个服务都有自己的扩展方法，用于在 `Startup` 类中向应用程序注册，清单 30-21 展示了如何设置 Google 服务。（为简洁起见，我已删除了前面示例中的配置语句。）

```csharp
...
public void ConfigureServices(IServiceCollection services) {
    services.AddTransient<IPasswordValidator<AppUser>, CustomPasswordValidator>();
    services.AddTransient<IUserValidator<AppUser>, CustomUserValidator>();
    services.AddSingleton<IAuthorizationHandler, BlockUsersHandler>();
    services.AddTransient<IAuthorizationHandler, DocumentAuthorizationHandler>();
    services.AddTransient<IAuthorizationHandler, DocumentAuthorizationHandler>();
    services.AddAuthorization(opts => {
        opts.AddPolicy("DCUsers", policy => {
            policy.RequireRole("Users");
            policy.RequireClaim(ClaimTypes.StateOrProvince, "DC");
        });
        opts.AddPolicy("NotBob", policy => {
            policy.RequireAuthenticatedUser();
            policy.AddRequirements(new BlockUsersRequirement("Bob"));
        });
        opts.AddPolicy("AuthorsAndEditors", policy => {
            policy.AddRequirements(new DocumentAuthorizationRequirement {
                AllowAuthors = true,
                AllowEditors = true
            });
        });
    });
    services.AddAuthentication().AddGoogle(opts => {
        opts.ClientId = "";
        opts.ClientSecret = "";
    });
    services.AddDbContext<AppIdentityDbContext>(options =>
        options.UseSqlServer(
            Configuration["Data:SportStoreIdentity:ConnectionString"]));
    services.AddIdentity<AppUser, IdentityRole>(opts => {
        opts.User.RequireUniqueEmail = true;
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

清单 30-21. 在 Users 文件夹的 `Startup.cs` 文件中启用 Google 身份验证

`AddAuthentication.AddGoogle` 方法设置了使用 Google 对用户进行身份验证所需的服务，并指定了注册过程中创建的客户端 ID 和客户端密钥。

当你通过第三方对用户进行身份验证时，可以选择在 `Identity` 数据库中创建一个用户，之后该用户就可以像普通用户一样用于管理角色和声明。在第 28 章中，我添加了一个用户验证类，用于阻止电子邮件地址不在 `example.com` 域中的用户被创建。由于在本例中我将处理来自任何域的用户，因此必须在验证器中禁用电子邮件检查，如清单 30-22 所示。

```csharp
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Identity;
using Users.Models;

namespace Users.Infrastructure {
    public class CustomUserValidator : UserValidator {
        public override async Task ValidateAsync(
            UserManager<AppUser> manager,
            AppUser user) {
            IdentityResult result = await base.ValidateAsync(manager, user);
            List<IdentityError> errors = result.Succeeded ?
                new List<IdentityError>() : result.Errors.ToList();
            //if (!user.Email.ToLower().EndsWith("@example.com")) {
            //    errors.Add(new IdentityError {
            //        Code = "EmailDomainError",
            //        Description = "Only example.com email addresses are allowed"
            //    });
            //}
            return errors.Count == 0 ? IdentityResult.Success
                : IdentityResult.Failed(errors.ToArray());
        }
    }
}
```

清单 30-22. 在 Infrastructure 文件夹的 `CustomUserValidator.cs` 文件中禁用验证

接下来，我在 `Views/Account/Login.cshtml` 文件中添加了一个按钮，允许用户通过 Google 登录，如清单 30-23 所示。Google 为按钮提供了图像，使其与其他支持 Google 账户的应用程序保持一致，但为简单起见，我仅创建了一个标准按钮。

```html
@model LoginModel
Log In

Log In

Log In With Google
```

清单 30-23. 在 Views/Account 文件夹的 `Login.cshtml` 文件中添加按钮

这个新按钮的目标是 `Account` 控制器上的 `GoogleLogin` 操作。你可以在清单 30-24 中看到这个方法——以及我对控制器所做的其他更改。

# 30. ASP.NET Core Identity 高级功能

## 清单 30-24. 在 Controllers 文件夹的 AccountController.cs 文件中添加对 Google 的支持

```csharp
using System.Threading.Tasks;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Users.Models;
using Microsoft.AspNetCore.Identity;
using System.Security.Claims;
using Microsoft.AspNetCore.Http.Authentication;
namespace Users.Controllers {
[Authorize]
public class AccountController : Controller {
private UserManager userManager;
private SignInManager signInManager;
// ...methods omitted for brevity...
[AllowAnonymous]
public IActionResult GoogleLogin(string returnUrl) {
string redirectUrl = Url.Action("GoogleResponse", "Account",
new { ReturnUrl = returnUrl });
var properties = signInManager
.ConfigureExternalAuthenticationProperties("Google", redirectUrl);
return new ChallengeResult("Google", properties);
}
[AllowAnonymous]
public async Task GoogleResponse(string returnUrl = "/") {
ExternalLoginInfo info = await signInManager.GetExternalLoginInfoAsync();
if (info == null) {
return RedirectToAction(nameof(Login));
}
var result = await signInManager.ExternalLoginSignInAsync(
info.LoginProvider, info.ProviderKey, false);
if (result.Succeeded) {
return Redirect(returnUrl);
} else {
AppUser user = new AppUser {
Email = info.Principal.FindFirst(ClaimTypes.Email).Value,
UserName =
info.Principal.FindFirst(ClaimTypes.Email).Value
};
IdentityResult identResult = await userManager.CreateAsync(user);
if (identResult.Succeeded) {
identResult = await userManager.AddLoginAsync(user, info);
if (identResult.Succeeded) {
await signInManager.SignInAsync(user, false);
return Redirect(returnUrl);
}
}
return AccessDenied();
}
}
}
}
```

`GoogleLogin` 方法创建了一个 `AuthenticationProperties` 类的实例，并将 `RedirectUri` 属性设置为指向同一控制器中 `GoogleResponse` 操作的 URL。接下来的部分是一个神奇短语，它使得 ASP.NET Core Identity 在遇到未授权错误时，将用户重定向到 Google 身份验证页面，而不是应用程序定义的页面。

```csharp
...
return new ChallengeResult("Google", properties);
...
```

这意味着当用户点击“通过 Google 登录”按钮时，他们的浏览器会被重定向到 Google 身份验证服务，一旦通过身份验证，再重定向回 `GoogleResponse` 操作方法。在 `GoogleResponse` 方法内部，我通过调用 `SignInManager` 的 `GetExternalLoginInfoAsync` 方法来获取外部登录的详细信息，如下所示：

```csharp
...
ExternalLoginInfo info = await signInManager.GetExternalLoginInfoAsync();
...
```

`ExternalLoginInfo` 类定义了一个 `ExternalPrincipal` 属性，该属性返回一个 `ClaimsPrincipal` 对象，其中包含 Google 为该用户提供的声明。我使用 `ExternalLoginSignInAsync` 方法让用户登录应用程序，如下所示：

```csharp
...
var result = await signInManager.ExternalLoginSignInAsync(
info.LoginProvider, info.ProviderKey, false);
...
```

如果登录失败，则是因为数据库中没有代表该 Google 用户的用户，我通过创建新用户并将 Google 凭据与之关联来解决这个问题，使用以下两条语句：

```csharp
...
IdentityResult identResult = await userManager.CreateAsync(user);
...
identResult = await userManager.AddLoginAsync(user, info);
...
```

**注意**

当我创建 Identity 用户时，我使用 Google 提供的电子邮件声明作为 `AppUser` 对象的 `Email` 和 `UserName` 属性值，这样就不会与数据库中任何现有用户产生名称冲突。

要测试身份验证，请启动应用程序，单击“通过 Google 登录”按钮，并提供有效 Google 账户的凭据。完成身份验证过程后，您的浏览器将被重定向回应用程序。

## 总结

在本章中，我向你展示了 ASP.NET Core Identity 支持的一些高级功能。我演示了自定义用户属性的使用，以及如何使用数据库迁移来更新数据库模式以支持它们。我解释了声明的工作原理，以及如何使用它们通过策略创建更灵活的用户授权方式。我还解释了如何使用策略来控制对应用程序管理的单个资源的访问。在本章的最后，我向你展示了如何通过 Google 对用户进行身份验证，这建立在声明使用背后的思想之上。在下一章中，我将向你展示 MVC 应用程序中使用的一些最重要的约定是如何实际实现的，以及如何在你的应用程序中自定义它们。

# 31. 模型约定与操作约束

在本书中，我一直强调 MVC 开发中不存在魔法，只需稍微窥探幕后，就能了解一切是如何组合在一起，以提供我在前几章中描述的功能的。

在本书的最后一章中，我将介绍两个有用的功能，它们允许你自定义 MVC 应用程序的工作方式。`模型约定`允许你替换用于创建控制器和操作的约定，覆盖默认应用的约定。`操作约束`允许你指定一个操作可以用于处理哪种类型的请求，这为 MVC 在选择处理请求的操作时提供了指导。

如果你愿意，可以跳过本章（而且你可能确实想跳过，因为某些部分内容较为艰深），但下次你的应用程序出现异常行为时，请务必记住本章内容。你不需要频繁使用本章描述的特性——甚至可能完全用不到——但你对 MVC 工作原理了解得越多，就越有能力在问题出现时妥善处理。表 31-1 总结了本章内容。

**表 31-1.** 章节摘要

| 问题 | 解决方案 | 代码清单 |
| --- | --- | --- |
| 自定义应用程序模型 | 使用内置特性之一或创建自定义模型约定 | 1–14 |
| 在整个应用程序中应用自定义 | 定义全局模型约定 | 15, 16 |
| 区分可处理同一请求的两个操作方法 | 使用操作约束 | 17–25 |

## 准备示例项目

在本章中，我使用 ASP.NET Core Web 应用程序（.NET Core）模板创建了一个名为 `ConventionsAndConstraints` 的新空项目。代码清单 31-1 展示了 `Startup` 类，该类设置了 MVC 框架和适用于开发环境的中间件组件。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
namespace ConventionsAndConstraints {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```

*代码清单 31-1. `ConventionsAndConstraints` 文件夹中 `Startup.cs` 文件的内容*

### 创建视图模型、控制器和视图

对于本章中的许多示例，了解哪个方法用于响应请求会很有帮助。为此，我创建了一个 `Models` 文件夹，并在其中添加了一个名为 `Result.cs` 的类文件，用于定义代码清单 31-2 中所示的类。该类将允许本章中的控制器向视图传递关于请求处理方式的信息。

```
using System.Collections.Generic;
namespace ConventionsAndConstraints.Models {
public class Result {
public string Controller { get; set; }
public string Action { get; set; }
}
}
```

*代码清单 31-2. `Models` 文件夹中 `Result.cs` 文件的内容*

本章我只需要一个控制器和一个视图。我创建了 `Controllers` 文件夹，添加了一个名为 `HomeController.cs` 的类文件，并用它来定义代码清单 31-3 中所示的类。

```
using ConventionsAndConstraints.Models;
using Microsoft.AspNetCore.Mvc;
namespace ConventionsAndConstraints.Controllers {
public class HomeController : Controller {
public IActionResult Index() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
public IActionResult List() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(List)
});
}
}
```

*代码清单 31-3. `Controllers` 文件夹中 `HomeController.cs` 文件的内容*

该控制器中的两个操作方法都渲染一个名为 `Result` 的视图。我通过创建 `Views/Home` 文件夹并添加一个包含代码清单 31-4 所示标记的视图文件来定义该视图。

```
@model Result
@{ Layout = null; }

Result

Controller:@Model.Controller
Action:@Model.Action
```

*代码清单 31-4. `Views/Home` 文件夹中 `Result.cshtml` 文件的内容*

该视图依赖 Bootstrap CSS 包来设置 HTML 元素的样式。为了将 Bootstrap 添加到项目中，我使用 Bower 配置文件项模板创建了 `bower.json` 文件，并将 Bootstrap 包添加到 `dependencies` 部分，如代码清单 31-5 所示。

```
{
"name": "asp.net",
"private": true,
"dependencies": {
"bootstrap": "4.0.0-alpha.6"
}
}
```

*代码清单 31-5. 在 `ConventionsAndConstraints` 文件夹的 `bower.json` 文件中添加包*

最后的准备工作是在 `Views` 文件夹中创建 `_ViewImports.cshtml` 文件，该文件设置了 Razor 视图中使用的内置标记帮助程序，并导入了模型命名空间，如代码清单 31-6 所示。

```
@using ConventionsAndConstraints.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

*代码清单 31-6. `Views` 文件夹中 `_ViewImports.cshtml` 文件的内容*

如果你启动应用程序，将看到如图 31-1 所示的结果。

![A338050_7_En_31_Fig1_HTML.jpg](img/A338050_7_En_31_Fig1_HTML.jpg)

*图 31-1. 运行示例应用程序*

## 使用应用程序模型和模型约定

MVC 倾向于约定优于配置，这就是为什么你只需创建一个名称以 `Controller` 结尾的类，然后开始定义操作方法即可。在运行时，MVC 使用发现过程来定位应用程序中的所有控制器和操作，并检查它们是否使用了诸如筛选器之类的功能。

发现过程的最终结果是**应用程序模型**，它由描述已发现的每个控制器类、操作方法和参数的对象组成。MVC 所依赖的约定在构建应用程序模型时被应用。例如，当发现一个控制器类时，该类名被用作模型中代表它的控制器的基础；换句话说，`HomeController` 类被用来创建一个 `Home` 控制器。当路由系统识别出必须由 `Home` 控制器处理的请求时，正是应用程序模型提供了到 `HomeController` 类的映射。

应用程序模型可以通过**模型约定**进行自定义，这些约定是检查应用程序模型内容并进行调整的类，例如合成新操作或更改类用于创建控制器的方式。在以下部分中，我将解释应用程序模型的结构，介绍不同类型的模型约定，并演示使用约定的方法。表 31-2 将应用程序模型和模型约定置于上下文中。

**表 31-2.** 应用程序模型和模型约定的上下文

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 应用程序模型是对应用程序中发现的控制器和操作的完整描述。模型约定允许对应用程序模型应用自定义更改。 |
| 它们为什么有用？ | 模型约定很有用，因为它们允许更改类和方法映射到控制器和操作的方式。还可以执行其他自定义，例如限制操作接受的 HTTP 方法或应用操作约束（本章稍后将介绍）。 |
| 如何使用它们？ | 模型约定使用一系列接口定义（将在以下部分中介绍），并作为特性应用或在 `Startup` 类中配置。 |
| 是否有任何陷阱或限制？ | 模型约定的应用方式存在一些奇怪之处，如以下部分所述。 |
| 是否有替代方案？ | 没有，但如果默认的应用程序模型不适合你的需求，你可以引入自己的组件来创建自定义应用程序模型。 |

### 理解应用程序模型

### 发现过程中的应用模型

在发现过程中，MVC 会创建一个 `ApplicationModel` 类的实例，并用其发现的控制器和操作的详细信息填充该实例。当发现过程完成后，将应用模型约定以进行您指定的任何自定义更改。理解应用程序模型的起点是检查 `Microsoft.AspNetCore.Mvc.ApplicationModels.ApplicationModel` 类定义的属性，这些属性在表 31-3 中进行了描述。

**表 31-3. 选定的 `ApplicationModel` 属性**

| 名称 | 描述 |
| --- | --- |
| `Controllers` | 此属性返回一个 `IList<ControllerModel>`，其中包含应用程序中的所有控制器。 |
| `Filters` | 此属性返回一个 `IList<IFilterMetadata>`，其中包含应用程序中的全局过滤器。 |

> **注意**

# MVC 应用程序模型

> 这看起来可能是一个枯燥的起点，特别是如果您想深入了解细节，但值得花点时间欣赏本节中描述的类如何完整地描述 MVC 应用程序的核心部分。理解应用程序模型的工作原理将帮助您理解更高级的功能如何在幕后工作，这将使您能够更好地诊断在您自己的项目中遇到意外结果时的问题。

本章的重要属性是`Controllers`，它返回一个列表，其中包含一个`ControllerModel`对象，该对象对应于在应用程序中发现的每个控制器。表 31-4 描述了最重要的`ControllerModel`属性。

**表 31-4. 选定的 `ControllerModel` 属性**

| 名称 | 描述 |
| --- | --- |
| `ControllerName` | 此`string`属性定义控制器的名称。此名称将用于匹配`controller`路由段。 |
| `ControllerType` | 此`TypeInfo`定义控制器类的类型。 |
| `ControllerProperties` | 此属性返回一个`IList<PropertyModel>`，描述控制器定义的所有属性，如表 31-5 所述。 |
| `Actions` | 此属性返回一个`IList<ActionModel>`，描述控制器定义的所有操作，如表 31-6 所述。 |
| `Filters` | 此属性返回一个`IList<IFilterMetadata>`，其中包含应用于控制器中所有操作的过滤器。 |
| `RouteConstraints` | 此属性返回一个`IList<IRouteConstraintProvider>`，用于限制路由如何定位控制器定义的操作。 |
| `Selectors` | 此属性返回一个`IList<SelectorModel>`，其中包含操作约束（在“使用操作约束”部分中描述）的详细信息以及通过属性应用于控制器的路由信息，如第 15 章所述。 |

您可以看到 MVC 的一些核心功能是如何通过应用程序模型类捕获的。例如，`ControllerName`属性用于设置路由系统将用于匹配 URL 的名称，而`ControllerType`属性用于设置该名称所关联的控制器类。

`ControllerProperties`属性返回一个`PropertyModel`对象列表，每个对象描述控制器定义的一个属性。表 31-5 描述了最重要的`PropertyModel`属性。

**表 31-5. 选定的 `PropertyModel` 属性**

| 名称 | 描述 |
| --- | --- |
| `PropertyName` | 此`string`属性返回属性的名称。 |
| `Attributes` | 此属性返回已应用于该属性的属性列表。 |

`Actions`属性返回一个`ActionModel`对象列表，每个对象描述由单个控制器类定义的一个操作方法。表 31-6 描述了`ActionModel`类最重要的属性。

**表 31-6. 选定的 `ActionModel` 属性**

| 名称 | 描述 |
| --- | --- |
| `ActionName` | 此`string`属性定义操作的名称，该名称将用于匹配`action`路由段。 |
| `ActionMethod` | 此`MethodInfo`属性用于指定实现该操作的方法。 |
| `Controller` | 此属性返回`ControllerModel`，描述此操作所属的控制器。 |
| `Filters` | 此属性返回一个`IList<IFilterMetadata>`，其中包含应用于该操作的过滤器。 |
| `Parameters` | 此属性返回一个`IList<PropertyModel>`，其中包含操作方法所需参数的描述。 |
| `RouteConstraints` | 此属性返回一个`IList<IRouteConstraintProvider>`，用于限制路由如何定位该操作。 |
| `Selectors` | 此属性返回一个`IList<SelectorModel>`，其中包含操作约束（在“使用操作约束”部分中描述）的详细信息以及通过属性应用于控制器的路由信息，如第 15 章所述。 |

最后一个细节层次通过`Parameters`属性访问，该属性返回一个`ParameterModel`对象列表，描述操作方法定义的每个参数。表 31-7 描述了`ParameterModel`类最重要的属性。

**表 31-7. 选定的 `ParameterModel` 属性**

| 名称 | 描述 |
| --- | --- |
| `ParameterName` | 此`string`属性用于参数的名称。 |
| `ParameterInfo` | 此`PropertyInfo`属性用于指定参数。 |
| `BindingInfo` | 此`BindingInfo`属性用于配置模型绑定过程，如第 27 章所述。 |

这些类型——`ApplicationModel`、`ControllerModel`、`PropertyModel`、`ActionModel`和`ParameterModel`——用于描述应用程序中控制器类的各个方面，以及它们的方法、属性和每个方法定义的参数。

### 自定义应用程序模型

MVC 有一些内置的约定，在它用`ControllerModel`、`PropertyModel`、`ActionModel`和`ParameterModel`对象填充`ApplicationModel`以描述它发现的控制器时应用。

一些约定是显式的，例如从控制器类的名称中移除`Controller`，并使用它来设置`ControllerModel`对象的`ControllerName`属性。正是这个约定意味着您定义了一个诸如`HomeController`的类，但使用包含`Home`的 URL 段来定位它。

其他约定是隐式的，例如每个类用于创建一个控制器，每个方法用于创建一个操作。大多数 MVC 开发人员认为这些约定是理所当然的，并且没有有意识地思考它们，但应用程序模型的每个方面都可以更改。

在前面的章节中，我描述了改变 MVC 工作方式的属性，这些实际上是模型约定。表 31-8 描述了这些属性。

**表 31-8. 更改默认应用程序约定的基本属性**

| 名称 | 描述 |
| --- | --- |
| `ActionName` | 此属性允许显式指定`ActionModel`的`ActionName`属性的值，而不是从方法名称派生。 |
| `NonController` | 此属性阻止一个类被用于创建`ControllerModel`对象。 |
| `NonAction` | 此属性阻止方法被用于创建`ActionModel`对象。 |

在清单 31-7 中，我使用了`ActionName`属性来更改表示`HomeController`类中`List`方法所创建操作的名称。

```csharp
using ConventionsAndConstraints.Models;
using Microsoft.AspNetCore.Mvc;

namespace ConventionsAndConstraints.Controllers {
    public class HomeController : Controller {
        public IActionResult Index() => View("Result", new Result {
            Controller = nameof(HomeController),
            Action = nameof(Index)
        });

        [ActionName("Details")]
        public IActionResult List() => View("Result", new Result {
            Controller = nameof(HomeController),
            Action = nameof(List)
        });
    }
}
```

**清单 31-7.** 在 Controllers 文件夹的 HomeController.cs 文件中自定义应用程序模型

我已指定应使用名称`Details`来创建操作，以替换默认名称`List`。您可以通过启动应用程序并请求`/Home/Details`URL 来查看效果。如图 31-2 所示，该请求由`List`方法处理。

![A338050_7_En_31_Fig2_HTML.jpg](img/A338050_7_En_31_Fig2_HTML.jpg)

**图 31-2：** 自定义应用程序模型

### 理解模型约定的作用

表 31-8 中描述的属性允许对应用程序模型进行基本更改，但其范围有限。对于更实质性的自定义，则需要模型约定（通常简称为约定）。

表 31-8 中的属性允许您在创建应用程序模型对象之前指定对其的更改，例如覆盖用于操作的名称。相比之下，创建模型约定允许您在模型对象创建后通过更改它们来修改应用程序模型，这允许应用更广泛的更改。有四种模型约定可用，每种都由不同的接口定义，如表 31-9 所述。

**表 31-9：** 应用程序模型约定接口

| 名称 | 描述 |
| --- | --- |

# 模型约定

| 接口 | 描述 |
| --- | --- |
| `IApplicationModelConvention` | 此接口用于将约定应用于`ApplicationModel`对象。 |
| `IControllerModelConvention` | 此接口用于将约定应用于应用程序模型中的`ControllerModel`对象。 |
| `IActionModelConvention` | 此接口用于将约定应用于应用程序模型中的`ActionModel`对象。 |
| `IParameterModelConvention` | 此接口用于将约定应用于应用程序模型中的`ParameterModel`对象。 |

所有四个接口的工作方式相同，只是它们在应用程序模型中的操作级别不同。例如，以下是`IControllerModelConvention`接口的定义：

```csharp
namespace Microsoft.AspNetCore.Mvc.ApplicationModels {
    public interface IControllerModelConvention {
        void Apply(ControllerModel controller);
    }
}
```

调用`Apply`方法是为了让模型约定有机会更改已应用到的`ControllerModel`，该模型作为方法参数接收。其他接口也定义了`Apply`方法，每个方法都接收其修改类型的模型对象，例如`IActionModelConvention`接口接收`ActionModel`对象，`IParameterModelConvention`接口接收`ParameterModel`对象。

### 创建模型约定

控制器、操作和参数模型约定可以作为属性应用，这使得设置它们应用的更改范围变得容易。作为演示，我创建了一个`Infrastructure`文件夹，并向其中添加了一个名为`ActionNamePrefixAttribute.cs`的类文件，用于定义清单 31-8 中所示的类。

```csharp
using System;
using Microsoft.AspNetCore.Mvc.ApplicationModels;

namespace ConventionsAndConstraints.Infrastructure {
    [AttributeUsage(AttributeTargets.Method, AllowMultiple = false)]
    public class ActionNamePrefixAttribute : Attribute, IActionModelConvention {
        private string namePrefix;

        public ActionNamePrefixAttribute(string prefix) {
            namePrefix = prefix;
        }

        public void Apply(ActionModel action) {
            action.ActionName = namePrefix + action.ActionName;
        }
    }
}
```

**清单 31-8.** `Infrastructure` 文件夹中 `ActionNamePrefixAttribute.cs` 文件的内容

`ActionNamePrefixAttribute`类派生自`Attribute`并实现了`IActionModelConvention`接口。其构造函数接受一个用作前缀的字符串，该前缀通过修改`Apply`方法接收的`ActionModel`对象的`ActionName`属性来应用。

**提示**

请注意，我已限制`ActionNamePrefix`属性的使用，使其只能应用于方法。当将模型约定作为属性应用时，控制器约定仅在应用于类时生效，操作约定仅在应用于方法时生效，参数约定仅在应用于参数时生效。在错误级别应用的约定将被忽略，而不会产生任何错误。为避免混淆，请使用`AttributeUsage`来限制您创建的属性的范围。

在清单 31-9 中，我将模型约定属性应用于`Home`控制器的一个操作方法。

```csharp
using ConventionsAndConstraints.Models;
using Microsoft.AspNetCore.Mvc;
using ConventionsAndConstraints.Infrastructure;

namespace ConventionsAndConstraints.Controllers {
    public class HomeController : Controller {
        public IActionResult Index() => View("Result", new Result {
            Controller = nameof(HomeController),
            Action = nameof(Index)
        });

        [ActionNamePrefix("Do")]
        public IActionResult List() => View("Result", new Result {
            Controller = nameof(HomeController),
            Action = nameof(List)
        });
    }
}
```

**清单 31-9.** 在 `Controllers` 文件夹的 `HomeController.cs` 文件中应用模型约定

当 MVC 执行其发现过程时，它将创建一个描述`List`方法的`ActionModel`对象，检测到`ActionNamePrefix`，并调用其`Apply`方法。您可以通过运行应用程序并请求`/Home/DoList`URL 来查看效果，该 URL 已替换了在默认约定下将定位`List`方法的 URL，如图 31-3 所示。

![A338050_7_En_31_Fig3_HTML.jpg](img/A338050_7_En_31_Fig3_HTML.jpg)

图 31-3：应用模型约定

### 使用添加或删除模型的约定

模型约定的应用方式存在一个怪癖，即阻止它们添加或删除应用程序模型中的对象。例如，假设您想创建一个约定，使得某些方法可以通过两个不同的操作访问。为了演示这个问题，我向`Infrastructure`文件夹添加了一个名为`AddActionAttribute.cs`的类文件，并用它来定义清单 31-10 中所示的类。

```csharp
using System;
using Microsoft.AspNetCore.Mvc.ApplicationModels;

namespace ConventionsAndConstraints.Infrastructure {
    [AttributeUsage(AttributeTargets.Method, AllowMultiple = true)]
    public class AddActionAttribute : Attribute, IActionModelConvention {
        private string additionalName;

        public AddActionAttribute(string name) {
            additionalName = name;
        }

        public void Apply(ActionModel action) {
            action.Controller.Actions.Add(new ActionModel(action) {
                ActionName = additionalName
            });
        }
    }
}
```

**清单 31-10.** `Infrastructure` 文件夹中 `AddActionAttribute.cs` 文件的内容

此操作模型约定使用一个 `ActionModel` 构造函数，该函数复制现有对象的设置，然后更改新实例的 `ActionName` 属性。通过导航 `ActionModel.Controller` 属性，将新的 `ActionModel` 添加到控制器的操作集合中。在清单 31-11 中，你可以看到我如何将模型约定应用于 `Home` 控制器。

# 模型约定与约束

```csharp
using ConventionsAndConstraints.Models;
using Microsoft.AspNetCore.Mvc;
using ConventionsAndConstraints.Infrastructure;
namespace ConventionsAndConstraints.Controllers {
public class HomeController : Controller {
public IActionResult Index() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
[AddAction("Details")]
public IActionResult List() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(List)
});
}
}
```

清单 31-11. 在 `Controllers` 文件夹的 `HomeController.cs` 文件中应用模型约定

当你启动应用程序时，MVC 将开始其发现过程并报告以下错误：

```
InvalidOperationException: Collection was modified; enumeration operation may not execute.
```

模型约定试图在发现过程枚举操作模型对象集合时修改它，这会导致异常。避免错误需要采用不同的方法，如清单 31-12 所示。

```csharp
using System;
using Microsoft.AspNetCore.Mvc.ApplicationModels;
using System.Linq;
namespace ConventionsAndConstraints.Infrastructure {
[AttributeUsage(AttributeTargets.Method, AllowMultiple = true)]
public class AddActionAttribute : Attribute {
public string AdditionalName { get; }
public AddActionAttribute(string name) {
AdditionalName = name;
}
}
[AttributeUsage(AttributeTargets.Class, AllowMultiple = false)]
public class AdditionalActionsAttribute : Attribute,
IControllerModelConvention {
public void Apply(ControllerModel controller) {
var actions = controller.Actions
.Select(a => new {
Action = a,
Names = a.Attributes.Select(attr =>
(attr as AddActionAttribute)?.AdditionalName)
});
foreach (var item in actions.ToList()) {
foreach (string name in item.Names) {
controller.Actions.Add(new ActionModel(item.Action) {
ActionName = name
});
}
}
}
}
}
```

清单 31-12. 在 `Infrastructure` 文件夹的 `AddActionAttribute.cs` 文件中创建安全的约定

在操作模型约定中，无法修改与控制器关联的操作集合，但我仍然需要某种方式来标记我需要的更改。因此，我将 `AddActionAttribute` 类仅作为一个特性，而不是一个模型约定。

在控制器模型约定中可以更改操作集合，这就是我创建 `AdditionalActionsAttribute` 类的原因。`Apply` 方法使用 LINQ 定位应用了 `AddActionAttribute` 类的方法，并使用指定的名称创建新的 `ActionModel` 对象。

此类最重要的部分是对 LINQ 结果调用 `ToList` 方法。

```csharp
...
foreach (var item in actions.ToList()) {
...
```

此方法强制评估 LINQ 查询并将结果放入一个新集合中，这意味着 `foreach` 循环枚举的对象集合与 MVC 在应用模型约定时枚举的对象集合不同。如果没有 `ToList` 调用，我会收到与清单 31-12 中的模型约定相同的错误消息；有了 `ToList` 调用，我就能创建新的操作模型对象。清单 31-13 展示了如何将修订后的特性应用于 `Home` 控制器。

```csharp
using ConventionsAndConstraints.Models;
using Microsoft.AspNetCore.Mvc;
using ConventionsAndConstraints.Infrastructure;
namespace ConventionsAndConstraints.Controllers {
[AdditionalActions]
public class HomeController : Controller {
public IActionResult Index() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
[AddAction("Details")]
public IActionResult List() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(List)
});
}
}
```

清单 31-13. 在 `Controllers` 文件夹的 `HomeController.cs` 文件中应用修订后的约定

你可以通过启动应用程序并请求 `/Home/Details` 和 `/Home/List` URL 来查看修订后模型约定的效果。如图 31-4 所示，模型约定添加了一个由 `List` 方法处理的新操作，补充了默认创建的操作模型。

![A338050_7_En_31_Fig4_HTML.jpg](img/A338050_7_En_31_Fig4_HTML.jpg)

图 31-4. 创建操作模型的效果

### 理解模型约定执行顺序

模型约定按特定顺序应用，从最宽的范围开始：首先应用控制器模型约定，然后是操作模型约定，最后是参数模型约定。为了演示顺序，我将之前示例中创建的两个自定义约定都应用于 `HomeController` 类的 `List` 方法，如清单 31-14 所示。

```csharp
using ConventionsAndConstraints.Models;
using Microsoft.AspNetCore.Mvc;
using ConventionsAndConstraints.Infrastructure;
namespace ConventionsAndConstraints.Controllers {
[AdditionalActions]
public class HomeController : Controller {
public IActionResult Index() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
[ActionNamePrefix("Do")]
[AddAction("Details")]
public IActionResult List() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(List)
});
}
}
```

清单 31-14. 在 `Controllers` 文件夹的 `HomeController.cs` 文件中应用多个约定

`AdditionalActions` 特性（一个控制器模型约定）首先被应用，并创建一个名为 `Details` 的新操作。接下来，应用 `ActionNamePrefix` 特性（一个操作模型约定）；它将 `Do` 前缀应用于与该方法关联的所有操作。结果是 `List` 方法实现了两个操作：`DoList` 和 `DoDetails`，可以通过 `/Home/DoList` 和 `/Home/DoDetails` URL 访问，如图 31-5 所示。

![A338050_7_En_31_Fig5_HTML.jpg](img/A338050_7_En_31_Fig5_HTML.jpg)

图 31-5. 模型约定执行顺序的效果

## 模型约定

### 创建全局模型约定

如果你需要更改默认的模型约定，那么你可能必须对应用程序中的每个控制器、操作或参数都进行更改。如果是这种情况，你可以创建一个全局模型约定，而不必记住在每个控制器类上一致地应用特性。全局模型约定在 `Startup` 类中配置，如清单 31-15 所示。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using ConventionsAndConstraints.Infrastructure;
namespace ConventionsAndConstraints {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc().AddMvcOptions(options => {
options.Conventions.Add(new ActionNamePrefixAttribute("Do"));
options.Conventions.Add(new AdditionalActionsAttribute());
});
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```

清单 31-15 在 `ConventionsAndConstraints` 文件夹的 `Startup.cs` 文件中创建全局筛选器

`AddMvcOptions` 扩展方法接收的 `MvcOptions` 对象定义了一个 `Conventions` 属性。该属性返回一个列表集合，可以向其中添加模型约定对象。该清单将两个自定义模型约定全局应用，这意味着所有操作名称都将以 `Do` 为前缀，并且所有方法都将被检查是否包含 `AddAction` 特性。由于这些模型约定是全局应用的，我已从 `HomeController` 类中移除了这些特性，如清单 31-16 所示。

```csharp
using ConventionsAndConstraints.Models;
using Microsoft.AspNetCore.Mvc;
using ConventionsAndConstraints.Infrastructure;
namespace ConventionsAndConstraints.Controllers {
//[AdditionalActions]
public class HomeController : Controller {
public IActionResult Index() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
//[ActionNamePrefix("Do")]
[AddAction("Details")]
public IActionResult List() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(List)
});
}
}
```

清单 31-16 在 `Controllers` 文件夹的 `HomeController.cs` 文件中移除模型约定

全局模型约定在直接应用于类的约定之前应用。如果存在多个全局约定，则它们按照注册顺序应用，且不考虑其类型。我先注册了操作模型约定，然后注册了控制器模型约定，这意味着通过 `AddAction` 特性指定的 `Details` 操作是在 `ActionNamePrefixAttribute` 约定应用于所有操作名称之后创建的。结果是 `List` 方法实现了两个操作：`DoList` 和 `Details`，可以通过 `/Home/DoList` 和 `/Home/Details` URL 访问，如图 31-6 所示。

![A338050_7_En_31_Fig6_HTML.jpg](img/A338050_7_En_31_Fig6_HTML.jpg)

图 31-6 全局模型约定排序的效果

## 使用操作约束

操作约束决定某个操作方法是否适合处理特定请求，这可能会让你认为操作约束类似于我在第 19 章中描述的授权筛选器。

实际上，操作约束的用途要有限得多。当 MVC 收到 HTTP 请求时，它会经过一个选择过程来识别将用于处理该请求的操作方法。如果有多个操作可以处理该请求，那么 MVC 需要某种方式来决定使用哪一个，这就是操作约束的用武之地。表 31-10 对操作约束进行了说明。

表 31-10 操作约束说明

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 操作约束是 MVC 用来确定特定操作能否处理请求的类。 |
| 它们为什么有用？ | 如果有两个或更多操作可以处理请求，那么 MVC 需要某种手段来决定哪一个最合适。操作约束用于提供该信息。 |
| 如何使用它们？ | 操作约束作为特性应用，这使得它们可以在整个应用程序中重用，并且意味着确定操作是否应处理请求的逻辑不必在操作方法本身中定义。 |
| 是否存在任何陷阱或限制？ | 操作约束可能应用得过于宽泛，导致请求无法被任何合适的操作方法处理，从而向客户端发送无用的 `404 – Not Found` 响应。 |
| 是否有替代方案？ | 如果你想在特定情况下限制对操作的访问，筛选器更有用，因为你可以重定向客户端以显示有用的错误页面。 |

### 准备示例项目

操作约束的目的是在多个相似的操作方法中的任何一个都可以用于处理请求时，帮助 MVC 在它们之间做出选择。这就是我在清单 31-17 中通过向 `Home` 控制器添加一个新的操作方法所创建的情况。

```csharp
using ConventionsAndConstraints.Models;
using Microsoft.AspNetCore.Mvc;
using ConventionsAndConstraints.Infrastructure;
namespace ConventionsAndConstraints.Controllers {
//[AdditionalActions]
public class HomeController : Controller {
public IActionResult Index() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
[ActionName("Index")]
public IActionResult Other() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Other)
});
//[ActionNamePrefix("Do")]
[AddAction("Details")]
public IActionResult List() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(List)
});
}
}
```

清单 31-17 在 `Controllers` 文件夹的 `HomeController.cs` 文件中创建两个合适的操作

我添加了一个名为 `Other` 的新方法，并应用了 `ActionName` 特性，使其生成一个名为 `Index` 的操作。我还更新了 `Startup` 类，移除了本章前面部分中的全局模型约定，如清单 31-18 所示。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using ConventionsAndConstraints.Infrastructure;
namespace ConventionsAndConstraints {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc().AddMvcOptions(options => {
//options.Conventions.Add(new ActionNamePrefixAttribute("Do"));
//options.Conventions.Add(new AdditionalActionsAttribute());
});
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```

**清单 31-18** 在 `ConventionsAndConstraints` 文件夹的 `Startup.cs` 文件中移除约定

这意味着 `Home` 控制器上有两个名为 `Index` 的操作，如果你启动应用程序，将会看到图 31-7 所示的错误，该错误表明 MVC 不知道应该使用哪个操作。

![A338050_7_En_31_Fig7_HTML.jpg](img/A338050_7_En_31_Fig7_HTML.jpg)

**图 31-7** 创建两个同样合适的操作方法的效果

该错误在截图中可能难以阅读，以下是消息的相关部分：

```
AmbiguousActionException: Multiple actions matched. The following actions matched route data and had all constraints satisfied:
ConventionsAndConstraints.Controllers.HomeController.Index
ConventionsAndConstraints.Controllers.HomeController.Other
```

## 理解操作约束

操作约束用于告知 MVC 某个操作方法是否可用于处理请求，并实现 `IActionConstraint` 接口，该接口定义如下：

```
namespace Microsoft.AspNetCore.Mvc.ActionConstraints {
public interface IActionConstraint : IActionConstraintMetadata {
int Order { get; }
bool Accept(ActionConstraintContext context);
}
}
```

当 MVC 执行选择操作方法以处理请求的流程时，它会检查是否存在与该操作方法关联的约束。如果存在，则根据 `Order` 属性的值对它们进行排序，并依次调用每个约束的 `Accept` 方法。如果任何一个约束的 `Accept` 方法返回 `false`，则 MVC 会判定该操作方法不能用于处理当前请求。

**提示**

`IActionConstraint` 接口派生自 `IActionConstraintMetadata`，后者是一个不定义任何成员的接口。它不直接使用。在定义自定义约束时，应始终使用 `IActionConstaint` 接口；如果需要创建具有待解析依赖项的约束，则应使用 `IActionConstraintFactory` 接口，如“在操作约束中解析依赖项”一节所述。

为了帮助操作约束做出判断，MVC 会为它们提供一个 `ActionConstraintContext` 类的实例作为上下文数据，该类定义了表 31-11 中描述的属性。

**表 31-11. ActionConstraintContext 属性**

| 名称 | 描述 |
| --- | --- |
| `Candidates` | 此属性返回一个 `ActionSelectorCandidate` 对象列表，这些对象描述了 MVC 为处理当前请求而筛选出的操作方法集合。 |
| `CurrentCandidate` | 此属性返回一个 `ActionSelectorCandidate` 对象，该对象描述了当前正在被约束评估的操作方法。 |
| `RouteContext` | 此属性返回一个 `RouteContext` 对象，该对象提供有关路由数据（通过 `RouteData` 属性）和 HTTP 请求（通过 `HttpContext` 属性）的信息。 |

### 创建操作约束

最常见的约束类型是检查请求以确保满足某些策略，例如存在特定的 HTTP 标头值。为了演示如何创建此类操作约束，我在示例项目的 `Infrastructure` 文件夹中添加了一个名为 `UserAgentAttribute.cs` 的类文件，并使用它定义了清单 31-19 中所示的类。

```
using System;
using System.Linq;
using Microsoft.AspNetCore.Mvc.ActionConstraints;
namespace ConventionsAndConstraints.Infrastructure {
public class UserAgentAttribute : Attribute, IActionConstraint {
private string substring;
public UserAgentAttribute(string sub) {
substring = sub.ToLower();
}
public int Order { get; set; } = 0;
public bool Accept(ActionConstraintContext context) {
return context.RouteContext.HttpContext
.Request.Headers["User-Agent"]
.Any(h => h.ToLower().Contains(substring));
}
}
}
```

**清单 31-19. Infrastructure 文件夹中 UserAgentAttribute.cs 文件的内容**

这是一个操作约束特性，当 `User-Agent` 标头不包含指定字符串时，它会阻止请求匹配操作。在 `Accept` 方法中，我从 `HttpContext` 对象获取 HTTP 标头，并使用 LINQ 检查其中是否包含通过构造函数接收的子字符串。

**注意**

不要依赖 `User-Agent` 标头来识别实际应用程序中的浏览器，因为标头值通常具有误导性。例如，在我撰写本文时，当前版本的 Microsoft Edge 浏览器发送的 `User-Agent` 标头包含 `Android`、`Apple`、`Chrome` 和 `Safari`，这很容易让人误认为是其他浏览器。更可靠的方法是使用诸如 Modernizr (http://modernizr.com) 之类的 JavaScript 库来检测应用程序所依赖的功能。

在清单 31-20 中，我将该约束应用于 `HomeController` 类中的一个方法。

```
using ConventionsAndConstraints.Models;
using Microsoft.AspNetCore.Mvc;
using ConventionsAndConstraints.Infrastructure;
namespace ConventionsAndConstraints.Controllers {
//[AdditionalActions]
public class HomeController : Controller {
public IActionResult Index() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
[ActionName("Index")]
[UserAgent("Edge")]
public IActionResult Other() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Other)
});
//[ActionNamePrefix("Do")]
[AddAction("Details")]
public IActionResult List() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(List)
});
}
}
```

**清单 31-20. 在 Controllers 文件夹的 HomeController.cs 文件中应用操作约束**

我将该特性应用于 `Other` 方法，并指定该操作不应允许 `User-Agent` 标头不包含 `Edge` 一词的请求。

如果您启动应用程序，并使用 Google Chrome 和 Microsoft Edge 请求 `/Home/Index` URL，您将看到请求由不同的方法处理，如图 31-8 所示。

![A338050_7_En_31_Fig8_HTML.jpg](img/A338050_7_En_31_Fig8_HTML.jpg)

**图 31-8. 操作约束的效果**

### 理解约束对操作选择的影响

前面的示例揭示了使用约束的一个可能不那么明显的方面：对于某个请求，其 `Accept` 方法返回 `true` 的约束所关联的操作，比未应用任何约束的操作具有更高的优先级。

`Home` 控制器定义了两个 `Index` 操作——由 `Index` 和 `Other` 方法创建——这两个操作都可以处理 `User-Agent` 标头包含字符串 `Edge` 的请求。`Other` 方法被用来处理来自 Edge 浏览器的请求，是因为它应用了一个约束，并且该约束的 `Accept` 方法返回了 `true`。其理念是，具有已接受请求的约束的操作，是比完全没有约束的操作更优的候选者。

### 创建比较性操作约束

通过 `ActionConstraintContext` 对象的 `Candidates` 和 `CurrentCandidate` 属性，约束可以获取有关其他候选处理请求的操作的详细信息。每个潜在的匹配项都使用 `ActionSelectorCandidate` 类的实例来描述，该类定义了表 31-12 中所示的属性。

**表 31-12. ActionSelectorCandidate 属性**

| 名称 | 描述 |
| --- | --- |
| `Action` | 此属性返回一个 `ActionDescriptor` 对象，该对象描述了候选操作。 |
| `Constraints` | 此属性返回一个 `IActionConstraint` 对象列表，这些对象构成了已应用于候选操作的约束集合。 |

`ActionDescriptor` 类用于通过表 31-13 中描述的属性来描述一个操作，其中许多属性与其他上下文对象提供的属性类似。

**表 31-13. 选定的 ActionDescriptor 属性**

| 名称 | 描述 |
| --- | --- |
| `Name` | 此属性返回操作的名称。 |
| `RouteConstraints` | 此属性返回一个 `IList<IRouteConstraintProvider>`，用于限制路由如何定位到该操作。 |
| `Parameters` | 此属性返回一个 `IList<PropertyModel>`，其中包含对操作方法所需参数的描述。 |
| `ActionConstraints` | 此属性返回一个 `IList<IActionConstraintMetadata>`，包含此操作的约束。 |

约束可以检查候选操作，并深入了解它们是如何以及在哪里被应用的，这可用于微调它们的工作方式。例如，考虑我在清单 31-21 中对 `Home` 控制器应用约束的方式。

```
using ConventionsAndConstraints.Models;
using Microsoft.AspNetCore.Mvc;
using ConventionsAndConstraints.Infrastructure;
namespace ConventionsAndConstraints.Controllers {
public class HomeController : Controller {
public IActionResult Index() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
[ActionName("Index")]
[UserAgent("Edge")]
public IActionResult Other() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Other)
});
[UserAgent("Edge")]
public IActionResult List() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(List)
});
}
}
```

**清单 31-21. 在 Controllers 文件夹的 HomeController.cs 文件中应用约束**

应用程序中只有一个 `List` 操作，对其应用约束意味着只有 `User-Agent` 标头包含 `Edge` 的请求才能使用它。例如，如果你使用 Chrome 发出请求，则会收到 `404 – Not Found` 响应。

这并不友好，因为用户不会理解为何收到错误，也没有任何说明性文字建议改用其他浏览器。当你希望引导选择某个操作方法来处理请求时，操作约束非常有用；但当你希望完全阻止某个特定操作被使用时，则不然。如果这是你的目标，那么使用过滤器可以将客户端重定向到一个描述性的错误页面，这会是更友好的响应。

为了解决这个问题，我更新了 `UserAgentAttribute` 类，使得当只有一个候选操作可用于处理请求时，约束不会拒绝该请求，如清单 31-22 所示。

```
using System;
using System.Linq;
using Microsoft.AspNetCore.Mvc.ActionConstraints;
namespace ConventionsAndConstraints.Infrastructure {
public class UserAgentAttribute : Attribute, IActionConstraint {
private string substring;
public UserAgentAttribute(string sub) {
substring = sub.ToLower();
}
public int Order { get; set; } = 0;
public bool Accept(ActionConstraintContext context) {
return context.RouteContext.HttpContext
.Request.Headers["User-Agent"]
.Any(h => h.ToLower().Contains(substring))
|| context.Candidates.Count() == 1;
}
}
}
```

**清单 31-22. 在 Infrastructure 文件夹的 UserAgentAttribute.cs 文件中检查其他候选操作**

额外的 LINQ 查询检查 `CurrentCandidate` 属性返回的候选操作是否是 `Candidates` 属性返回的集合中唯一的一个。如果是，则约束知道 MVC 没有可用的替代操作，并允许该请求。你可以通过启动应用程序并使用 Google Chrome 请求 `/Home/List` URL 来查看效果。即使 `Chrome` 发送的 `User-Agent` 标头不包含 `Edge`（即 `List` 方法上的属性指定的术语），约束类也会确定没有其他候选操作，并允许请求继续。

## 在操作约束中解析依赖项

当你需要通过服务提供者为操作约束解析依赖项时，可以使用 `IActionConstraintFactory` 接口，我在第 18 章中对此进行了描述。以下是该接口的定义：

```csharp
using System;
namespace Microsoft.AspNetCore.Mvc.ActionConstraints {
    public interface IActionConstraintFactory : IActionConstraintMetadata {
        IActionConstraint CreateInstance(IServiceProvider services);
        bool IsReusable { get; }
    }
}
```

调用 `CreateInstance` 方法来创建操作约束类的新实例，`IsReusable` 属性用于指示 `CreateInstance` 方法返回的对象是否可以用于多个请求。

为了演示此接口的使用，我需要一个需要解析的依赖项。为此，我在 `Infrastructure` 文件夹中添加了一个名为 `UserAgentComparer.cs` 的类文件，并用它来定义清单 31-23 中所示的类。

```csharp
using System.Linq;
using Microsoft.AspNetCore.Http;
namespace ConventionsAndConstraints.Infrastructure {
    public class UserAgentComparer {
        public bool ContainsString(HttpRequest request, string agent) {
            string searchTerm = agent.ToLower();
            return request.Headers["User-Agent"]
                .Any(h => h.ToLower().Contains(searchTerm));
        }
    }
}
```

清单 31-23. `Infrastructure` 文件夹中 `UserAgentComparer.cs` 文件的内容

`UserAgentComparer` 类定义了一个方法，用于在 HTTP 请求的 `User-Agent` 标头中查找字符串。这与我之前使用的功能相同，但被打包到一个单独的类中，以便我可以使用服务提供者来管理其生命周期，我在清单 31-24 中对其进行了配置。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using ConventionsAndConstraints.Infrastructure;
namespace ConventionsAndConstraints {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddSingleton<UserAgentComparer>();
            services.AddMvc().AddMvcOptions(options => {
                //options.Conventions.Add(new ActionNamePrefixAttribute("Do"));
                //options.Conventions.Add(new AdditionalActionsAttribute());
            });
        }
        public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

清单 31-24. 在 `ConventionsAndConstraints` 文件夹的 `Startup.cs` 文件中注册类型

我选择了单例生命周期，这意味着将使用 `UserAgentComparer` 的单个实例。在清单 31-25 中，我更新了 `UserAgent` 约束，使其将标头的检查委托给一个通过服务提供者获取的 `UserAgentComparer` 对象。

```csharp
using System;
using System.Linq;
using Microsoft.AspNetCore.Mvc.ActionConstraints;
using Microsoft.Extensions.DependencyInjection;
namespace ConventionsAndConstraints.Infrastructure {
    public class UserAgentAttribute : Attribute, IActionConstraintFactory {
        private string substring;
        public UserAgentAttribute(string sub) {
            substring = sub;
        }
        public IActionConstraint CreateInstance(IServiceProvider services) {
            return new UserAgentConstraint(services.GetService<UserAgentComparer>(),
                substring);
        }
        public bool IsReusable => false;
        private class UserAgentConstraint : IActionConstraint {
            private UserAgentComparer comparer;
            private string substring;
            public UserAgentConstraint(UserAgentComparer comp, string sub) {
                comparer = comp;
                substring = sub.ToLower();
            }
            public int Order { get; set; } = 0;
            public bool Accept(ActionConstraintContext context) {
                return comparer.ContainsString(context.RouteContext
                    .HttpContext.Request, substring)
                    || context.Candidates.Count() == 1;
            }
        }
    }
}
```

清单 31-25：在 `Infrastructure` 文件夹的 `UserAgentAttribute.cs` 文件中解析依赖项

在此模型中，应用于操作方法（Action）的特性（Attribute）负责在其 `CreateInstance` 方法被调用时创建约束类的实例。`CreateInstance` 方法的参数是一个 `IServiceProvider` 对象，我在示例中使用它来获取一个 `UserAgentComparer`，以便创建 `private` 约束类的实例，该实例随后用于选择过程。

## 避免作用域陷阱

与其他基于特性的功能类似，将约束特性应用于控制器类等同于将该特性应用于每个单独的方法。然而，这通常会产生不理想的结果，因为约束的目的是帮助 MVC 选择一个操作方法，而将相同的约束应用于控制器中的所有操作通常无法达到这种效果。

例如，如果我将 `UserAgent` 特性应用于 `HomeController` 类，那么任何浏览器都将无法访问 `Index` 操作。对于 `User-Agent` 字符串中包含 `Edge` 的浏览器，两个 `Index` 操作都同样适用，这将导致异常。对于所有其他浏览器，两个 `Index` 操作都不适用，这将导致返回 `404 – Not Found` 响应。

可以在约束中使用上下文对象来查找其他约束，并判断它们是否可能拒绝请求，但这会导致每个请求多次调用每个约束的 `Accept` 方法，这可能是一个开销很大的过程，最好避免。

当存在多个可以处理同一请求的操作方法，并且约束被应用于这些方法时，约束的效果最佳。

## 总结

在本章中，我介绍了两个用于自定义 MVC 运行方式的功能。我解释了如何使用模型约定来改变类和方法映射到控制器和操作的方式。我还描述了如何使用操作约束来限制操作可以处理的请求范围，以及如何在请求到达时从识别出的候选操作列表中选择一个操作。

这就是我要教给你的关于 ASP.NET Core MVC 2 的全部内容。我从创建一个简单的应用程序开始，然后带你全面了解了框架中的不同组件，向你展示了如何配置、自定义或完全替换它们。

我祝愿你在 MVC 项目中取得圆满成功，并且只希望你能像我享受写作这本书一样享受阅读它的过程。