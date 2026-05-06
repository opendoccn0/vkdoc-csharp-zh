# 使用第三方身份验证

使用第三方身份验证有诸多显著优势：许多用户已拥有账户，用户可选择启用双因素认证，且您无需在应用程序中管理用户凭证。在接下来的章节中，我将演示如何为 Google 用户设置并使用第三方身份验证。

## 在 Google 注册应用程序

第三方身份验证服务通常要求应用程序先完成注册，才能对用户进行身份验证。注册流程会生成凭证，这些凭证将包含在向第三方服务发起的身份验证请求中。Google 的注册流程需在 [`http://console.developers.google.com`](http://console.developers.google.com) 上执行，具体操作请遵循 [`http://developers.google.com/identity/sign-in/web/devconsole-project`](http://developers.google.com/identity/sign-in/web/devconsole-project) 的指引。您必须指定一个回调 URL，默认配置下为 `/signin-google`。若处于开发环境，请将回调 URL 设置为 `http://localhost:port/signin-google`。对于生产环境的应用，请创建一个包含公共主机名和端口的 URL。

完成注册流程后，您将获得一个客户端 ID（用于向 Google 标识您的应用程序）和一个客户端密钥（作为安全预防措施，防止其他应用冒充您的应用）。

> **注意**  
> 您必须自行注册应用程序，并使用注册流程生成的客户端 ID 和客户端密钥。除非您将凭证替换为应用程序专属的唯一值，否则本节中的代码将无法运行。Microsoft 提供了名为用户机密的功能，允许您将机密信息存储在配置文件之外，但为简化起见，我假设您的配置文件不会公开共享，并且可以安全地包含 Google 身份验证凭证。

## 启用 Google 身份验证

ASP.NET Core Identity 内置了对通过 Microsoft、Google、Facebook 和 Twitter 账户进行用户身份验证的支持，同时也为支持 `OAuth` 的任何身份验证服务提供了更通用的支持。第一步是向 `project.json` 文件添加包含 ASP.NET Core Identity 的 Google 特定扩展的 NuGet 包，如清单 30-20 所示。

```
...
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
    "Microsoft.EntityFrameworkCore.Tools": "1.0.0-preview2-final",
    "Microsoft.AspNetCore.Authentication.Google": "1.0.0"
},
...
```
*清单 30-20：向 `project.json` 文件添加包*

ASP.NET Core Identity 支持的每个服务都有对应的 NuGet 包，如表 30-10 所述。

**表 30-10：NuGet 身份验证包**

| 名称 | 描述 |
| --- | --- |
| `Microsoft.AspNetCore.Authentication.Google` | 使用 Google 账户对用户进行身份验证 |
| `Microsoft.AspNetCore.Authentication.Facebook` | 使用 Facebook 账户对用户进行身份验证 |
| `Microsoft.AspNetCore.Authentication.Twitter` | 使用 Twitter 账户对用户进行身份验证 |
| `Microsoft.AspNetCore.Authentication.MicrosoftAccount` | 使用 Microsoft 账户对用户进行身份验证 |
| `Microsoft.AspNetCore.Authentication.OAuth` | 针对任何 OAuth 2.0 服务对用户进行身份验证 |

每个包都提供了一种方法，用于向请求管道添加中间件，以便拦截并重定向身份验证请求。在清单 30-21 中，我调用了设置 Google 身份验证服务的方法。

```
...
public void Configure(IApplicationBuilder app) {
    app.UseStatusCodePages();
    app.UseDeveloperExceptionPage();
    app.UseStaticFiles();
    app.UseIdentity();
    app.UseGoogleAuthentication(new GoogleOptions {
        ClientId = "",
        ClientSecret = ""
    });
    app.UseClaimsTransformation(LocationClaimsProvider.AddClaims);
    app.UseMvcWithDefaultRoute();
    AppIdentityDbContext.CreateAdminAccount(app.ApplicationServices,
        Configuration).Wait();
}
...
```
*清单 30-21：在 `Startup.cs` 文件中启用 Google 身份验证*

`UseGoogleAuthentication` 方法设置了使用 Google 进行用户身份验证所需的中间件，并指定了注册过程中创建的客户端 ID 和客户端密钥。

当您通过第三方对用户进行身份验证时，可以选择在 `Identity` 数据库中创建一个用户，该用户随后可用于管理角色和声明，就像对待普通用户一样。在第 28 章中，我添加了一个用户验证类，用于阻止电子邮件地址不在 `example.com` 域中的用户创建。由于我将处理来自任何域的用户，因此必须在此示例中禁用验证器中的电子邮件检查，如清单 30-22 所示。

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
*清单 30-22：在 `CustomUserValidator.cs` 文件中禁用域验证*

接下来，我在 `Views/Account/Login.cshtml` 文件中添加了一个按钮，允许用户通过 Google 登录，如清单 30-23 所示。Google 提供了按钮图片，使其与其他支持 Google 账户的应用程序保持一致，但为简化起见，我仅创建了一个标准按钮。

```
@model LoginModel
Log In

Log In
Log In With Google
```
*清单 30-23：在 `Views/Account` 文件夹的 `Login.cshtml` 文件中添加按钮*

新按钮的目标是 `Account` 控制器上的 `GoogleLogin` 操作。您可以在清单 30-24 中看到此方法以及我对控制器所做的其他更改。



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
private UserManager<AppUser> userManager;
private SignInManager<AppUser> signInManager;
// ...为简洁起见，省略了方法...
[AllowAnonymous]
public IActionResult GoogleLogin(string returnUrl) {
string redirectUrl = Url.Action("GoogleResponse", "Account",
new { ReturnUrl = returnUrl });
AuthenticationProperties properties = signInManager
.ConfigureExternalAuthenticationProperties("Google", redirectUrl);
return new ChallengeResult("Google", properties);
}
[AllowAnonymous]
public async Task<IActionResult> GoogleResponse(string returnUrl = "/") {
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
清单 30-24. 在 AccountController.cs 文件中添加对 Google 身份验证的支持
```

`GoogleLogin` 方法创建了一个 `AuthenticationProperties` 类的实例，并将 `RedirectUri` 属性设置为指向同一控制器中 `GoogleResponse` 操作的 URL。接下来的部分是一个神奇短语，它使 ASP.NET Core Identity 在遇到未授权错误时，将用户重定向到 Google 身份验证页面，而不是应用程序定义的页面。

```csharp
...
return new ChallengeResult("Google", properties);
...
```

这意味着当用户点击“通过 Google 登录”按钮时，他们的浏览器会被重定向到 Google 身份验证服务，并在完成身份验证后重定向回 `GoogleResponse` 操作方法。在 `GoogleResponse` 方法中，我通过调用 `SigninManager` 的 `GetExternalLoginInfoAsync` 方法来获取外部登录的详细信息，如下所示：

```csharp
...
ExternalLoginInfo info = await signInManager.GetExternalLoginInfoAsync();
...
```

`ExternalLoginInfo` 类定义了一个 `ExternalPrincipal` 属性，该属性返回一个 `ClaimsPrincipal` 对象，其中包含 Google 为用户提供的声明。我使用 `ExternalLoginSignInAsync` 方法让用户登录应用程序，如下所示：

```csharp
...
var result = await signInManager.ExternalLoginSignInAsync(
info.LoginProvider, info.ProviderKey, false);
...
```

如果登录失败，那是因为数据库中不存在代表该 Google 用户的用户记录，我通过创建新用户并将 Google 凭据与之关联来解决这个问题，使用以下两条语句：

```csharp
...
IdentityResult identResult = await userManager.CreateAsync(user);
...
identResult = await userManager.AddLoginAsync(user, info);
...
```

**注意**

在创建 Identity 用户时，我使用 Google 提供的电子邮件声明作为 `AppUser` 对象的 `Email` 和 `UserName` 属性值，以避免与数据库中任何现有用户产生名称冲突。

要测试身份验证，请启动应用程序，点击“通过 Google 登录”按钮，并提供有效 Google 帐户的凭据。完成身份验证过程后，您的浏览器将重定向回应用程序。如果您导航到 `/Claims` URL，您将能够看到用户的声明如何显示来自 Google 系统的身份验证已添加到用户身份中，如图 30-7 所示。

![A338050_6_En_30_Fig7_HTML.jpg](img/A338050_6_En_30_Fig7_HTML.jpg)

图 30-7. 使用第三方身份验证

