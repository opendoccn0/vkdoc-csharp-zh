# 用户身份验证

在接下来的章节中，我将向你展示如何向示例项目添加身份验证功能，以便用户能够提供凭据并向应用程序确认其身份。

## 身份验证与授权

在使用 ASP.NET Core Identity 时，理解身份验证和授权之间的区别非常重要。`身份验证`（通常称为 `AuthN`）是确认用户身份的过程，用户通过向应用程序提供凭据来完成。在示例应用程序中，这些凭据是用户名和密码。用户名是公开信息，但密码只有用户本人知道，当提供正确的密码时，应用程序就能验证用户身份。

`授权`（通常称为 `AuthZ`）是根据用户身份授予应用程序功能访问权限的过程。授权只能在用户通过身份验证后执行，因为应用程序必须先知道用户身份，才能决定其是否有权使用特定功能。

## 创建登录功能

为了实施安全策略，应用程序必须允许用户进行身份验证，这通过 ASP.NET Core Identity API 实现。创建 `Pages/Account` 文件夹，并向其中添加一个名为 `_Layout.cshtml` 的 Razor 页面，内容如清单 39-3 所示。此布局将为身份验证功能提供通用内容。

```html
<!DOCTYPE html>
<html>
<head>
    <title>Identity</title>
</head>
<body>
    @RenderBody()
</body>
</html>
```

*清单 39-3：`Advanced` 项目中 `Pages/Account` 文件夹内 `_Layout.cshtml` 文件的内容*

在 `Advanced` 项目的 `Pages/Account` 文件夹中添加一个名为 `Login.cshtml` 的 Razor 页面，内容如清单 39-4 所示。

```cshtml
@page
@model LoginModel
<h1>登录</h1>
<form method="post">
    <div>
        <label>用户名</label>
        <input asp-for="UserName" />
    </div>
    <div>
        <label>密码</label>
        <input asp-for="Password" type="password" />
    </div>
    <button type="submit">登录</button>
</form>

@functions {
    public class LoginModel : PageModel {
        private SignInManager<IdentityUser> signInManager;
        public LoginModel(SignInManager<IdentityUser> signinMgr) {
            signInManager = signinMgr;
        }
        [BindProperty]
        public string UserName { get; set; } = string.Empty;
        [BindProperty]
        public string Password { get; set; } = string.Empty;
        [BindProperty(SupportsGet = true)]
        public string? ReturnUrl { get; set; }
        public async Task OnPostAsync() {
            if (ModelState.IsValid) {
                Microsoft.AspNetCore.Identity.SignInResult result =
                    await signInManager.PasswordSignInAsync(UserName, Password, false, false);
                if (result.Succeeded) {
                    return Redirect(ReturnUrl ?? "/");
                }
                ModelState.AddModelError("", "用户名或密码无效");
            }
            return Page();
        }
    }
}
```

*清单 39-4：`Advanced` 项目中 `Pages/Account` 文件夹内 `Login.cshtml` 文件的内容*

ASP.NET Core Identity 提供了 `SignInManager<T>` 类来管理登录，其中泛型类型参数 `T` 是表示应用程序中用户的类，在示例应用程序中为 `IdentityUser`。表 39-2 描述了本章中使用的 `SignInManager<T>` 成员。

**表 39-2：有用的 `SignInManager<T>` 成员**

| 名称 | 描述 |
| --- | --- |
| `PasswordSignInAsync(name, password, persist, lockout)` | 此方法尝试使用指定的用户名和密码进行身份验证。`persist` 参数决定成功身份验证后是否生成在浏览器关闭后仍保留的 Cookie。`lockout` 参数决定身份验证失败时是否应锁定账户。 |
| `SignOutAsync()` | 此方法将用户注销。 |

Razor 页面为用户呈现一个收集用户名和密码的表单，这些信息用于通过 `PasswordSignInAsync` 方法执行身份验证，如下所示：

```cs
...
Microsoft.AspNetCore.Identity.SignInResult result =
    await signInManager.PasswordSignInAsync(UserName, Password, false, false);
...
```

`PasswordSignInAsync` 方法返回一个 `SignInResult` 对象，该对象定义了一个 `Succeeded` 属性，如果身份验证成功，该属性为 `true`。（在 `Microsoft.AspNetCore.Mvc` 命名空间中也定义了一个 `SignInResult` 类，这就是为什么我在清单中使用了完全限定类名。）

在 ASP.NET Core 应用程序中，身份验证通常会在用户尝试访问需要授权的端点时触发，并且惯例是如果身份验证成功，则将用户重定向回该端点，这就是为什么 `Login` 页面定义了一个 `ReturnUrl` 属性，如果用户提供了有效凭据，该属性将用于重定向。

```cs
...
if (result.Succeeded) {
    return Redirect(ReturnUrl ?? "/");
}
...
```

如果用户未提供有效凭据，则会显示验证消息，并重新显示页面。

## 保护身份验证 Cookie

身份验证 Cookie 包含用户身份，ASP.NET Core 信任包含该 Cookie 的请求来自经过身份验证的用户。这意味着对于使用 ASP.NET Core Identity 的生产应用程序，应使用 `HTTPS` 以防止 Cookie 被中间人截获。有关在 ASP.NET Core 中启用 `HTTPS` 的详细信息，请参阅第 2 部分。