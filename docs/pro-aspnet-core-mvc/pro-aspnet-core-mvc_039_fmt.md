# 身份系统与身份验证

身份系统无法依赖路由系统来生成其 URL，因此必须直接指定重定向目标。如果你更改了应用程序使用的路由方案，也必须确保更改身份设置，以便 URL 仍能到达目标控制器。

## 准备实现身份验证

尽管请求最终以错误消息结束，但上一节中的请求展示了 ASP.NET Core 身份系统如何融入标准的 ASP.NET 请求生命周期。下一步是实现一个控制器，用于接收对`/Account/Login` URL 的请求并验证用户身份。我首先在`UserViewModels.cs`文件中添加了一个新的模型类，如清单 29-2 所示。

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

新模型包含`Email`和`Password`属性，两者都使用了`Required`特性进行修饰，这样我就可以使用模型验证来检查用户是否提供了值。我还用`UIHint`特性修饰了这些属性，这确保了视图中标签助手渲染的`input`元素的`type`属性会被正确设置。

**提示：** 在实际项目中，可以使用客户端验证在表单提交到服务器之前检查用户是否提供了用户名和密码值。有关客户端验证的详细信息，请参见第 27 章。

我在`Controllers`文件夹中添加了一个名为`AccountController.cs`的类文件，并用它来定义清单 29-3 所示的控制器。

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
public async Task Login(LoginModel details,
string returnUrl) {
return View(details);
}
}
}
```

我在清单中没有实现身份验证逻辑，因为我打算先定义视图，然后逐步讲解验证用户凭据并将用户登录到应用程序的过程。

尽管`Account`控制器尚未实现用户身份验证，但它包含了一些有用的基础结构，我想先单独说明一下，稍后我会将 ASP.NET Core Identity 代码添加到`Login`操作方法中。

首先，请注意`Login`操作方法的两个版本都接受一个名为`returnUrl`的参数。当用户请求一个受限制的 URL 时，他们会被重定向到`/Account/Login` URL，并附带一个查询字符串，该字符串指定了用户身份验证成功后应被送回哪个 URL。你可以启动应用程序并请求`/Home/Index` URL 来看到这一点。你的浏览器将被重定向，如下所示：

```
/Account/Login?ReturnUrl=%2FHome%2FIndex
```

`ReturnUrl`查询字符串参数的值允许我重定向用户，从而使用户在应用程序的开放部分和安全部分之间导航时获得流畅无缝的体验。

接下来，请注意我应用于`Account`控制器的特性。管理用户账户的控制器包含的功能应仅对已认证用户可用，例如密码重置。为此，我在控制器类上应用了`Authorize`特性，然后在各个操作方法上使用了`AllowAnonymous`特性。这默认将操作方法限制为仅允许已认证用户访问，但允许未认证用户登录应用程序。我还应用了`ValidateAntiForgeryToken`特性（我在第 24 章中介绍过），该特性与`form`元素标签助手配合使用，以防止跨站请求伪造。

最后一个准备步骤是创建用于收集用户凭据的视图。我创建了`Views/Account`文件夹，并添加了一个名为`Login.cshtml`的视图，其标记如清单 29-4 所示。

```html
@model LoginModel
Log In

Log In

```

这个视图唯一值得注意的方面是隐藏的`input`元素，它保留了`returnUrl`参数。在其他所有方面，这是一个标准的 Razor 视图，但它完成了身份验证的准备工作，并演示了未认证请求被拦截和重定向的方式。要测试新控制器，请启动应用程序。当浏览器请求应用程序的默认 URL 时，它将被重定向到`/Account/Login` URL，从而生成如图 29-3 所示的内容。

![A338050_6_En_29_Fig3_HTML.jpg](img/A338050_6_En_29_Fig3_HTML.jpg)

## 添加用户身份验证

对受保护操作方法的请求现在被正确重定向到`Account`控制器，但用户提供的凭据尚未用于身份验证。在清单 29-5 中，我完成了`Login`操作方法的实现，使用 ASP.NET Core Identity 服务根据数据库中保存的详细信息对用户进行身份验证。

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

最简单的部分是通过`UserManager<AppUser>`类的`FindByEmailAsync`方法获取代表用户的`AppUser`对象。

```csharp
...
AppUser user = await userManager.FindByEmailAsync(details.Email);
...
```

此方法使用创建用户账户时使用的电子邮件地址来定位该账户。还有其他方法可以通过 ID、用户名和登录名来定位用户。我使用电子邮件地址进行登录，因为这是大多数面向互联网的 Web 应用程序采用的方法，并且在企业应用程序中也变得流行起来。

如果存在与用户指定的电子邮件地址对应的账户，则下一步是执行身份验证步骤，该步骤通过`SignInManager<AppUser>`类完成，为此我添加了一个构造函数参数，该参数将通过依赖注入进行解析。我使用`SignInManager`类来执行两个身份验证步骤。

```
...
await signInManager.SignOutAsync();
Microsoft.AspNetCore.Identity.SignInResult result =
await signInManager.PasswordSignInAsync(user, details.Password, false, false);
...
```

`SignOutAsync`方法会取消用户已有的任何现有会话，而`PasswordSignIn`方法则执行身份验证。`PasswordSignInAsync`方法的参数包括：用户对象、用户提供的密码、一个控制身份验证 Cookie 是否持久化的`bool`参数（我已禁用），以及一个控制如果密码正确是否应锁定账户的参数（我也已禁用）。

`PasswordSignInAsync`方法的结果是一个`SignInResult`对象，该对象定义了一个`bool Succeeded`属性，用于指示身份验证过程是否成功。

在示例中，我检查了`Succeeded`属性，如果为`true`，则将用户重定向到`returnUrl`位置；如果为`false`，则添加验证错误并重新显示`Login`视图，以便用户重试。

作为身份验证过程的一部分，Identity 会在响应中添加一个 Cookie，浏览器随后会在后续所有请求中包含该 Cookie，该 Cookie 用于标识用户的会话及其关联的账户。您无需直接创建或管理该 Cookie，因为 Identity 中间件会自动处理。

## 考虑双因素身份验证

我在本章中执行了单因素身份验证，即用户能够使用他们预先知道的单一信息（密码）进行身份验证。

ASP.NET Core Identity 还支持双因素身份验证，即用户需要额外的信息，通常是用户在想要进行身份验证时获得的信息。最常见的例子是来自 SecureID 令牌的值，或通过电子邮件或短信发送的身份验证码（严格来说，双因素可以是任何东西，包括指纹、虹膜扫描和语音识别，尽管对于大多数 Web 应用程序来说，这些选项很少需要）。

安全性得以提高，因为攻击者需要知道用户的密码，并且能够访问提供第二因素的东西，例如电子邮件账户或手机。

我之所以没有在书中展示双因素身份验证，有两个原因。首先，它需要大量的准备工作，例如设置分发第二因素电子邮件和短信的基础设施，以及实现验证逻辑，所有这些都超出了本书的范围。

第二个原因是，双因素身份验证迫使用户记住要额外跳过一个环节才能进行身份验证，例如记住他们的手机或随身携带安全令牌，这并不总是适用于 Web 应用程序。我在各种工作中携带某种 SecureID 令牌超过十年，我数不清有多少次因为把令牌忘在家里而无法登录雇主的系统。

如果您对双因素安全感兴趣，我建议依赖第三方提供商（如 Google）进行身份验证，这允许用户选择是否想要双因素身份验证提供的额外安全性（以及不便）。我在第 30 章中演示了第三方身份验证。

## 测试身份验证

要测试用户身份验证，请启动应用程序并请求`/Home/Index` URL。当重定向到`/Account/Login` URL 时，输入我在本章开头列出的其中一个用户的详细信息（例如，电子邮件地址`joe@example.com`和密码`secret123`）。单击“登录”按钮，您的浏览器将被重定向回`/Home/Index` URL，但这次它将提交授予其对操作方法访问权限的身份验证 Cookie，如图 29-4 所示。

![A338050_6_En_29_Fig4_HTML.jpg](img/A338050_6_En_29_Fig4_HTML.jpg)

图 29-4. 验证用户身份

> **提示**

> 您可以使用浏览器的开发者工具查看用于标识已验证请求的 Cookie。

## 使用角色授权用户

在上一节中，`Authorize`属性以其最基本的形式使用，它允许任何经过身份验证的用户执行操作方法。它还可以用于细化授权，根据用户在角色中的成员身份，对哪些用户可以执行哪些操作进行更精细的控制。

角色只是一个您定义的任意标签，用于表示在应用程序中执行一组活动的权限。几乎每个应用程序都会区分可以执行管理功能的用户和不能执行管理功能的用户。在角色世界中，这是通过创建一个`Administrators`角色并将用户分配给它来完成的。用户可以属于多个角色，并且与角色关联的权限可以根据您的需要粗粒度或细粒度，因此您可以使用不同的角色来区分可以执行基本任务（如创建新账户）的管理员和可以执行更敏感操作（如访问支付数据）的管理员。

ASP.NET Core Identity 负责管理应用程序中定义的角色集，并跟踪哪些用户是每个角色的成员。但它不知道每个角色意味着什么；该信息包含在应用程序的 MVC 部分，其中对操作方法的访问基于角色成员身份进行限制。

ASP.NET Core Identity 提供了一个强类型基类，用于访问和管理角色，称为`RoleManager<T>`，其中`T`是表示存储机制中角色的类。Entity Framework Core 使用一个名为`IdentityRole`的类来表示角色，该类定义了表 29-5 中描述的属性。

**表 29-5. 选定的 IdentityRole 属性**

| 名称 | 描述 |
| :--- | :--- |
| `Id` | 定义角色的唯一标识符 |
| `Name` | 定义角色的名称 |
| `Users` | 返回一个`IdentityUserRole`对象的集合，这些对象表示角色的成员 |

如果您想扩展内置功能，可以创建特定于应用程序的角色类，我在第 30 章中针对用户对象描述了这一点，但我将使用`IdentityRole`类，因为它能满足大多数应用程序的需求。我在第 28 章配置应用程序时，已经告诉 ASP.NET Core Identity 使用`IdentityRole`来表示角色，如`Startup`类的`ConfigureServices`方法中的以下语句所示：

```
...
services.AddIdentity(opts => {
opts.User.RequireUniqueEmail = true;
//opts.User.AllowedUserNameCharacters = "abcdefghijklmnopqrstuvwxyz";
opts.Password.RequiredLength = 6;
opts.Password.RequireNonAlphanumeric = false;
opts.Password.RequireLowercase = false;
opts.Password.RequireUppercase = false;
opts.Password.RequireDigit = false;
}).AddEntityFrameworkStores();
...
```

`AddIdentity`方法的类型参数指定了用于表示用户和角色的类。在示例应用程序中，`AppUser`类用于表示用户，内置的`IdentityRole`类用于表示角色。

## 创建和删除角色

为了演示角色的使用方式，我将创建一个用于管理角色的管理工具，首先创建能够创建和删除角色的操作方法。我在`Controllers`文件夹中添加了一个名为`RoleAdminController.cs`的类文件，并用它定义了清单 29-6 所示的控制器。

```markdown
# 角色管理

角色通过`RoleManager<T>`类进行管理，其中`T`是用于表示角色的类型（本应用程序中使用内置的`IdentityRole`类）。`RoleAdminController`构造函数声明了对`RoleManager<IdentityRole>`的构造函数依赖，该依赖在控制器创建时通过依赖注入进行解析。

`RoleManager<T>`类定义了表 29-6 所示的方法和属性，这些方法和属性允许创建和管理角色。

## 表 29-6：`RoleManager<T>`类定义的成员

| 名称 | 描述 |
| --- | --- |
| `CreateAsync(role)` | 创建一个新角色 |
| `DeleteAsync(role)` | 删除指定角色 |
| `FindByIdAsync(id)` | 根据 ID 查找角色 |
| `FindByNameAsync(name)` | 根据名称查找角色 |
| `RoleExistsAsync(name)` | 如果存在具有指定名称的角色，则返回`true` |
| `UpdateAsync(role)` | 存储对指定角色的更改 |
| `Roles` | 返回已定义角色的枚举 |

新控制器的`Index`操作方法显示应用程序中的所有角色。`Create`操作方法用于显示和接收表单，表单数据用于通过`CreateAsync`方法创建新角色。`Delete`操作方法接收`POST`请求并获取角色的唯一 ID，通过`FindByIdAsync`方法定位表示该角色的对象后，使用`DeleteAsync`方法将其从应用程序中移除。

*清单 29-6：Controllers 文件夹中 RoleAdminController.cs 文件的内容*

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
        public async Task<IActionResult> Create([Required]string name) {
            if (ModelState.IsValid) {
                IdentityResult result
                    = await roleManager.CreateAsync(new IdentityRole(name));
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
                ModelState.AddModelError("", "No role found");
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
```