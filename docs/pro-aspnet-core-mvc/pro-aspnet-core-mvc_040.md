# 创建视图

为了显示应用程序中角色的详细信息，我创建了`Views/RoleAdmin`文件夹，并添加了包含清单 29-7 所示标记的`Index.cshtml`文件。

```html
@model IEnumerable<IdentityRole>

<h2>Roles</h2>

<table>
    <thead>
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Users</th>
            <th></th>
        </tr>
    </thead>
    <tbody>
        @if (Model.Count() == 0) {
            <tr>
                <td colspan="4">No Roles</td>
            </tr>
        } else {
            foreach (var role in Model) {
                <tr>
                    <td>@role.Id</td>
                    <td>@role.Name</td>
                    <td identity-role="@role.Id"></td>
                    <td>
                        <a asp-action="Edit" asp-route-id="@role.Id">Edit</a>
                        <form asp-action="Delete" asp-route-id="@role.Id" method="post">
                            <button type="submit">Delete</button>
                        </form>
                    </td>
                </tr>
            }
        }
    </tbody>
</table>

<a asp-action="Create">Create</a>
```
*清单 29-7：Views/RoleAdmin 文件夹中 Index.cshtml 文件的内容*

此视图使用表格显示应用程序中角色的详细信息。第三列使用自定义元素属性，如下所示：

```html
<td identity-role="@role.Id"></td>
```

我想显示每个角色成员的用户列表，这需要太多代码而无法包含在视图中。为了保持视图简洁，我在`Infrastructure`文件夹中添加了一个名为`RoleUsersTagHelper.cs`的类文件，并用它定义了清单 29-8 所示的标签助手。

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
                "No Users" : string.Join(", ", names));
        }
    }
}
```
*清单 29-8：Infrastructure 文件夹中 RoleUsersTagHelper.cs 文件的内容*

此标签助手作用于带有`identity-role`属性的`td`元素，该属性用于接收正在处理的角色名称。`RoleManager<IdentityRole>`和`UserManager<AppUser>`对象允许查询 Identity 数据库，以构建角色中的用户名列表。在清单 29-9 中，我将标签助手添加到了视图导入文件中，并添加了一个`@using`表达式，以便在视图中引用 EF Core 类型而无需使用命名空间。

```html
@using Users.Models
@using Microsoft.AspNetCore.Identity.EntityFrameworkCore
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
@addTagHelper Users.Infrastructure.*, Users
```
*清单 29-9：在 _ViewImports.cshtml 文件中添加标签助手*

接下来，我在`Views/RoleAdmin`文件夹中添加了一个名为`Create.cshtml`的视图，并添加了清单 29-10 所示的标记以支持添加新角色。

```html
@model string

<h2>Create Role</h2>

<form asp-action="Create" method="post">
    <div asp-validation-summary="All"></div>
    <div>
        <label>Name:</label>
        <input asp-for="@Model" />
    </div>
    <button type="submit">Create</button>
    <a asp-action="Index">Cancel</a>
</form>
```
*清单 29-10：Views/RoleAdmin 文件夹中 Create.cshtml 文件的内容*

创建角色所需的唯一表单数据是名称，这就是为什么我能够在`Create.cshtml`视图中使用`string`作为视图模型类。我想利用模型验证来确保用户在提交表单时提供值，但对于如此简单的任务，不值得创建一个专用的模型类。相反，如果你查看清单 29-6 中接受`POST`请求的`Create`方法，你会看到我直接将`Required`验证属性应用于参数。这与在模型类中应用该属性具有相同的效果，并允许我利用内置的模型验证过程。

### 测试、创建和删除角色

要测试新控制器，请启动应用程序并导航到`/RoleAdmin` URL。单击 Create 按钮，在`input`元素中输入名称，然后再次单击 Create 按钮。新角色将保存到数据库，并在浏览器重定向到`Index`操作时显示，如图 29-5 所示。你可以通过单击 Delete 按钮从应用程序中删除该角色。

![A338050_6_En_29_Fig5_HTML.jpg](img/A338050_6_En_29_Fig5_HTML.jpg)

*图 29-5：创建新角色*

### 管理角色成员资格



下一步是能够向角色添加用户和从角色中移除用户。这个过程并不复杂，但它涉及从 `RoleManager` 类获取角色数据，并将其与各个用户的详细信息关联起来。

我首先定义了一些视图模型类，这些类将表示角色的成员身份，并接收来自用户的一组新的成员身份指令。清单 29-11 展示了我在 `Models` 文件夹中的 `UserViewModels.cs` 文件中添加的内容。

```
using System.ComponentModel.DataAnnotations;
using System.Collections.Generic;
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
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
清单 29-11.
向 UserViewModels.cs 文件添加视图模型
```

`RoleEditModel` 类表示一个角色以及系统中用户的详细信息，这些用户根据是否为该角色的成员进行分类。`RoleModificationModel` 类表示对角色的一组更改。

清单 29-12 展示了在 `RoleAdmin` 控制器中添加的新操作方法，这些方法使用了清单 29-11 中的视图模型来管理角色成员身份。

```
using System.ComponentModel.DataAnnotations;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.AspNetCore.Mvc;
using System.Linq;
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
清单 29-12.
在 RoleAdminController.cs 文件中添加操作方法
```

`Edit` 操作方法的 `GET` 版本中的大部分代码负责生成所选角色的成员和非成员集合。一旦所有用户被分类，就会将 `RoleEditModel` 类的新实例传递给 `View` 方法，以便使用默认视图显示数据。

`Edit` 方法的 `POST` 版本负责向角色添加用户和从角色中移除用户。`UserManager<T>` 类提供了用于处理角色的方法，我在表 29-7 中描述了这些方法。

表 29-7.

`UserManager<T>` 类定义的与角色相关的方法

| 名称 | 描述 |
| --- | --- |
| `AddToRoleAsync(user, name)` | 将用户 ID 添加到具有指定名称的角色中 |
| `GetRolesAsync(user)` | 返回用户所属角色名称的列表 |
| `IsInRoleAsync(user, name)` | 如果用户是指定名称角色的成员，则返回 `true` |
| `RemoveFromRoleAsync(user, name)` | 将用户从指定名称的角色中移除 |

这些方法的一个奇怪之处在于，与角色相关的方法操作的是角色名称，尽管角色也有唯一标识符。正是出于这个原因，我的 `RoleModificationModel` 视图模型类有一个 `RoleName` 属性。

清单 29-13 展示了 `Edit.cshtml` 文件的内容，我将其添加到 `Views/RoleAdmin` 文件夹中，并用于定义允许用户编辑角色成员身份的标记。

```
@model RoleEditModel
编辑角色

添加到 @Model.Role.Name

@if (Model.NonMembers.Count() == 0) {
所有用户都是成员
} else {
@foreach (AppUser user in Model.NonMembers) {

@user.UserName

}
}

从 @Model.Role.Name 中移除

@if (Model.Members.Count() == 0) {
没有用户是成员
} else {
@foreach (AppUser user in Model.Members) {

@user.UserName

}
}

保存
取消

清单 29-13.
Views/RoleAdmin 文件夹中 Edit.cshtml 文件的内容
```

该视图包含两个表格：一个用于不是所选角色成员的用户，另一个用于是所选角色成员的用户。每个用户的姓名旁边都有一个复选框，允许更改成员身份。这些表格包含在一个表单中，该表单被发送到 `Edit` 操作方法，并且模型绑定到 `RoleModificationModel` 类，从而可以轻松访问要进行的角色成员身份更改列表。

## 测试和编辑角色成员身份

要测试角色成员身份功能，请启动应用程序，导航到 `/RoleAdmin` URL，如果需要，创建一个名为 `Users` 的新角色。单击“编辑”按钮，您将看到应用程序中的用户显示在非成员列表中，如图 29-6 所示。

![A338050_6_En_29_Fig6_HTML.jpg](img/A338050_6_En_29_Fig6_HTML.jpg)

图 29-6.

显示和编辑角色成员身份

选中复选框以添加 `Alice` 和 `Joe`（本章开头添加到 Identity 系统的两个帐户），然后单击“保存”按钮。在角色列表中，您现在将在成员列表中看到 Alice 和 Joe，如图 29-7 所示。

![A338050_6_En_29_Fig7_HTML.jpg](img/A338050_6_En_29_Fig7_HTML.jpg)

图 29-7.

管理角色成员身份

## 使用角色进行授权

现在应用程序有了角色，它们可以通过 `Authorize` 属性作为授权的基础。为了更容易测试基于角色的授权，我在 `Account` 控制器中添加了一个 `Logout` 方法，如清单 29-14 所示，这将使得能够注销并以不同用户身份重新登录，以查看角色成员身份的效果。



```csharp
using System.Threading.Tasks;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Users.Models;
using Microsoft.AspNetCore.Identity;

namespace Users.Controllers {
    [Authorize]
    public class AccountController : Controller {
        private UserManager<AppUser> userManager;
        private SignInManager<AppUser> signInManager;

        // ...为简洁起见，省略了其他操作方法...

        [Authorize]
        public async Task<IActionResult> Logout() {
            await signInManager.SignOutAsync();
            return RedirectToAction("Index", "Home");
        }
    }
}
```
*清单 29-14：向 AccountController.cs 文件添加 Logout 方法*

下一步是更新 `Home` 控制器，添加一个新的操作方法，并将一些关于已认证用户的信息传递给视图，如清单 29-15 所示。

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

        private Dictionary<string, object> GetData(string actionName) =>
            new Dictionary<string, object> {
                ["Action"] = actionName,
                ["User"] = HttpContext.User.Identity.Name,
                ["Authenticated"] = HttpContext.User.Identity.IsAuthenticated,
                ["Auth Type"] = HttpContext.User.Identity.AuthenticationType,
                ["In Users Role"] = HttpContext.User.IsInRole("Users")
            };
    }
}
```
*清单 29-15：向 HomeController.cs 文件添加操作方法和账户信息*

`Index` 操作方法的 `Authorize` 属性保持不变，但在将属性应用于 `OtherAction` 方法时，我设置了 `Roles` 属性，指定只有 `Users` 角色的成员才能访问它。我还定义了一个 `GetData` 方法，该方法使用 `HttpContext` 对象提供的属性，添加了一些关于用户身份的基本信息。

> **提示**  
> `Authorize` 属性也可以用于基于单个用户名列表来授权访问。对于小型项目来说，这是一个很有吸引力的功能，但这意味着每次授权的用户集合发生变化时，你都必须更改控制器中的代码，而这通常意味着需要再次经历测试和部署周期。使用角色进行授权可以将应用程序与单个用户账户的变更隔离开来，并允许你通过 ASP.NET Core Identity 存储的成员资格来控制对应用程序的访问。

最后的更改是针对 `Views/Home` 文件夹中的 `Index.cshtml` 文件，该文件被 `Home` 控制器中的两个操作共同使用，目的是添加一个指向 `Account` 控制器中 `Logout` 方法的链接，如清单 29-16 所示。

```html
@model Dictionary<string, object>

<h1>用户详情</h1>

@foreach (var kvp in Model) {
    <div>@kvp.Key: @kvp.Value</div>
}

@if (User?.Identity?.IsAuthenticated ?? false) {
    <a asp-controller="Account" asp-action="Logout">注销</a>
}
```
*清单 29-16：向 Views/Home 文件夹中的 Index.cshtml 文件添加注销链接*

要测试身份验证，请启动应用程序并导航到 `/Home/Index` URL。你的浏览器将被重定向，以便输入用户凭据。你选择使用表 29-2 中的哪个用户详情进行身份验证并不重要，因为应用于 `Index` 操作的 `Authorize` 属性允许任何已认证用户访问。

但是，如果你现在请求 `/Home/OtherAction` URL，你从表 29-2 中选择的用户详情就会产生影响，因为只有 Alice 和 Joe 是 `Users` 角色的成员，而访问 `OtherAction` 方法需要该角色。如果你以 Bob 身份登录，那么你的浏览器将被重定向到 `/Account/AccessDenied` URL，当用户无法访问某个操作方法时，就会使用该 URL。为了处理这种情况，我在 `Account` 控制器中添加了一个 `AccessDenied` 方法，以便有一个操作来处理该请求，如清单 29-17 所示。

> **提示**  
> 你可以通过设置 `IdentityOptions.Cookies.ApplicationCookie.AccessDeniedPath` 属性来更改 `/Account/AccessDenied` URL。有关类似示例，请参阅本章前面的“更改登录 URL”边栏。

```csharp
using System.Threading.Tasks;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Users.Models;
using Microsoft.AspNetCore.Identity;

namespace Users.Controllers {
    [Authorize]
    public class AccountController : Controller {
        private UserManager<AppUser> userManager;
        private SignInManager<AppUser> signInManager;

        public AccountController(UserManager<AppUser> userMgr,
            SignInManager<AppUser> signinMgr) {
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
*清单 29-17：在 AccountController.cs 文件中添加操作方法*

为了给 `AccessDenied` 操作提供一个要显示的视图，我在 `Views/Account` 文件夹中创建了一个名为 `AccessDenied.cshtml` 的文件，并添加了清单 29-18 所示的内容。

```html
<h1>访问被拒绝</h1>
<a asp-controller="Home" asp-action="Index">确定</a>
```
*清单 29-18：Views/Account 文件夹中 AccessDenied.cshtml 文件的内容*

启动应用程序，请求 `/Account/Login` URL，并以 `bob@example.com` 身份进行身份验证。当身份验证过程完成时，浏览器将被重定向到 `/Home/Index` URL，该 URL 会显示账户详情，如图 29-8 左侧截图所示，并且清楚地表明 Bob 不是 `Users` 角色的成员。现在请求 `/Home/OtherAction` URL，该 URL 指向受基于角色的访问保护的操作。Bob 没有所需的角色成员资格，因此浏览器被重定向到 `/Account/AccessDenied` URL，如图 29-8 右侧截图所示。

![A338050_6_En_29_Fig8_HTML.jpg](img/A338050_6_En_29_Fig8_HTML.jpg)

*图 29-8：使用基于角色的授权*

> **提示**  
> 角色在用户登录时加载，这意味着如果你更改当前已认证用户的角色，这些更改在你注销并重新进行身份验证之前不会生效。

## 种子数据填充数据库

我的示例项目中一个挥之不去的问题是，对 `Admin` 和 `RoleAdmin` 控制器的访问没有受到限制。这是一个典型的“先有鸡还是先有蛋”的问题，因为为了限制访问，我需要创建用户和角色，但 `Admin` 和 `RoleAdmin` 控制器是用户管理工具，如果我使用 `Authorize` 属性保护它们，那么将没有任何凭据可以让我访问它们，尤其是在我首次部署应用程序时。

这个问题的解决方案是在应用程序启动时，用一些初始数据填充数据库。在清单 29-19 中，我向 `appsettings.json` 文件添加了一些新的配置数据，以指定将要创建的账户的详细信息。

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
*清单 29-19：向 appsettings.json 文件添加配置数据*



`Data:AdminUser`类别提供了创建账户并将其分配给能够使用管理工具的角色所需的四个值。

**注意**

将密码以明文形式存储在配置文件中意味着，在首次部署应用程序并初始化新数据库时，必须将更改默认账户密码作为部署过程的一部分。

接下来，我向`AppIdentityDbContext`类添加了一个静态方法，如清单 29-20 所示。创建默认账户的代码不必放在这个类中，但对我来说，这个位置很自然，也是我在自己项目中使用的做法。

```csharp
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore;
using System.Threading.Tasks;
using Microsoft.Extensions.Configuration;
using System;
using Microsoft.AspNetCore.Identity;
using Microsoft.Extensions.DependencyInjection;
namespace Users.Models {
public class AppIdentityDbContext : IdentityDbContext {
public AppIdentityDbContext(DbContextOptions options)
: base(options) { }
public static async Task CreateAdminAccount(IServiceProvider serviceProvider,
IConfiguration configuration) {
UserManager userManager =
serviceProvider.GetRequiredService>();
RoleManager roleManager =
serviceProvider.GetRequiredService>();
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
清单 29-20. 在`AppIdentityDbContext.cs`文件中添加方法

`CreateAdminAccount`方法接收一个`IServiceProvider`对象，用于获取`UserManager`和`RoleManager`对象；以及一个`IConfiguration`对象，用于从`appsetting.json`文件中获取数据。`CreateAdminAccount`方法中的代码会检查用户是否已存在，如果不存在，则创建用户并将其分配给指定的角色（如果需要，也会创建该角色）。在清单 29-21 中，我向`Startup`类添加了一条语句，该语句在应用程序的其余部分设置和配置完成后调用`CreateAdminAccount`方法。

```csharp
...
public void Configure(IApplicationBuilder app) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseIdentity();
app.UseMvcWithDefaultRoute();
AppIdentityDbContext.CreateAdminAccount(app.ApplicationServices,
Configuration).Wait();
}
...
```
清单 29-21. 在`Startup.cs`文件中调用数据库方法

现在，Identity 数据库中有了一个可靠的默认账户，我可以使用`Authorize`属性来保护`Admin`和`RoleAdmin`控制器。清单 29-22 显示了对`Admin`控制器的更改。

```csharp
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;
using Users.Models;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Authorization;
namespace Users.Controllers {
[Authorize(Roles = "Admins")]
public class AdminController : Controller {
// ...statements omitted for brevity...
}
}
```
清单 29-22. 在`AdminController.cs`文件中限制访问

清单 29-23 显示了我对`RoleAdmin`控制器所做的相应更改。

```csharp
using System.ComponentModel.DataAnnotations;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.AspNetCore.Mvc;
using System.Linq;
using Users.Models;
using System.Collections.Generic;
using Microsoft.AspNetCore.Authorization;
namespace Users.Controllers {
[Authorize(Roles = "Admins")]
public class RoleAdminController : Controller {
// ...statements omitted for brevity...
}
}
```
清单 29-23. 在`RoleAdminController.cs`文件中限制访问

启动应用程序并请求`/Admin`或`/RoleAdmin` URL。如果您已经以其他用户身份登录，则需要先注销。否则，系统会提示您输入凭据，您可以使用密码`secret`以`admin@example.com`身份进行身份验证，以访问管理功能。

