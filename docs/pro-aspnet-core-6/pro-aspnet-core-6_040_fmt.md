# 检查 ASP.NET Core Identity Cookie

当用户通过身份验证后，响应中会添加一个 cookie，以便后续请求能被识别为已通过身份验证。在 `Advanced` 项目的 `Pages/Account` 文件夹中添加一个名为 `Details.cshtml` 的 Razor 页面，其内容如清单 39-5 所示，该页面会在 cookie 存在时显示它。

```
@page
@model DetailsModel

@if (Model.Cookie == null) {
无 Identity Cookie
} else {

Cookie
@Model.Cookie

}

@functions {
public class DetailsModel : PageModel {
public string? Cookie { get; set; }
public void OnGet() {
Cookie = Request.Cookies[".AspNetCore.Identity.Application"];
}
}
}
```

清单 39-5 `Advanced` 文件夹中 `Pages/Account` 文件夹内 `Details.cshtml` 文件的内容

ASP.NET Core Identity cookie 使用的名称是 `.AspNetCore.Identity.Application`，此页面从请求中检索该 cookie 并显示其值，如果没有 cookie 则显示一条占位消息。

## 创建注销页面

让用户能够注销以显式删除 cookie 非常重要，尤其是在可能使用公共机器访问应用程序的情况下。在 `Advanced` 文件夹的 `Pages/Account` 文件夹中添加一个名为 `Logout.cshtml` 的 Razor 页面，其内容如清单 39-6 所示。

```
@page
@model LogoutModel
注销

您已注销
确定

@functions {
public class LogoutModel : PageModel {
private SignInManager signInManager;
public LogoutModel(SignInManager signInMgr) {
signInManager = signInMgr;
}
public async Task OnGetAsync() {
await signInManager.SignOutAsync();
}
}
}
```

清单 39-6 `Advanced` 项目中 `Pages/Account` 文件夹内 `Logout.cshtml` 文件的内容

此页面调用表 39-2 中描述的 `SignOutAsync` 方法，使应用程序注销。ASP.NET Core Identity cookie 将被删除，这样浏览器就不会在后续请求中包含它（并且 cookie 会失效，即使再次使用该 cookie，请求也不会被视为已通过身份验证）。

## 测试身份验证功能

重启 ASP.NET Core 并请求 `http://localhost:5000/users/list`。点击“创建”按钮，并使用表 39-3 中所示的数据填写表单。点击“提交”按钮提交表单并创建用户账户。

表 39-3 用于创建用户的数据值

| 字段 | 描述 |
| --- | --- |
| `UserName` | `bob` |
| `Email` | `bob@example.com` |
| `Password` | `secret` |

导航到 `http://localhost:5000/account/login`，并使用表 39-3 中的用户名和密码进行身份验证。未指定返回 URL，身份验证通过后您将被重定向到根 URL。请求 `http://localhost:5000/account/details`，您将看到 ASP.NET Core Identity cookie。请求 `http://localhost:5000/account/logout` 以注销应用程序，然后返回 `http://localhost:5000/account/details` 确认 cookie 已被删除，如图 39-3 所示。

![](img/338050_9_En_39_Fig3_HTML.png)

图 39-3 对用户进行身份验证

## 启用 Identity 身份验证中间件

ASP.NET Core Identity 提供了一个中间件组件，用于检测由 `SignInManager<T>` 类创建的 cookie，并用已验证用户的信息填充 `HttpContex` 对象。这为端点提供了用户详细信息，而无需了解身份验证过程或直接处理身份验证过程创建的 cookie。清单 39-7 将身份验证中间件添加到示例应用程序的请求管道中。

```
using Microsoft.EntityFrameworkCore;
using Advanced.Models;
using Microsoft.AspNetCore.Identity;
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();
builder.Services.AddRazorPages();
builder.Services.AddServerSideBlazor();
builder.Services.AddDbContext(opts => {
opts.UseSqlServer(builder.Configuration["ConnectionStrings:PeopleConnection"]);
opts.EnableSensitiveDataLogging(true);
});
builder.Services.AddSingleton();
builder.Services.AddDbContext(opts =>
opts.UseSqlServer(builder.Configuration[
"ConnectionStrings:IdentityConnection"]));
builder.Services.AddIdentity()
.AddEntityFrameworkStores();
builder.Services.Configure(opts => {
opts.Password.RequiredLength = 6;
opts.Password.RequireNonAlphanumeric = false;
opts.Password.RequireLowercase = false;
opts.Password.RequireUppercase = false;
opts.Password.RequireDigit = false;
opts.User.RequireUniqueEmail = true;
opts.User.AllowedUserNameCharacters = "abcdefghijklmnopqrstuvwxyz";
});
var app = builder.Build();
app.UseStaticFiles();
app.UseAuthentication();
app.MapControllers();
app.MapControllerRoute("controllers",
"controllers/{controller=Home}/{action=Index}/{id?}");
app.MapRazorPages();
app.MapBlazorHub();
app.MapFallbackToPage("/_Host");
app.UseBlazorFrameworkFiles("/webassembly");
app.MapFallbackToFile("/webassembly/{*path:nonfile}", "/webassembly/index.html");
var context = app.Services.CreateScope().ServiceProvider
.GetRequiredService();
SeedData.SeedDatabase(context);
app.Run();
```

清单 39-7 在 `Advanced` 文件夹的 `Program.cs` 文件中启用中间件

该中间件将 `HttpContext.User` 属性的值设置为一个 `ClaimsPrincipal` 对象。*声明*是关于用户的信息片段以及该信息来源的详细信息，提供了一种通用方法来描述已知的用户信息。

`ClaimsPrincipal` 类是 .NET Core 的一部分，在大多数 ASP.NET Core 应用程序中并不直接有用，但有两个嵌套属性在大多数应用程序中很有用，如表 39-4 所述。

表 39-4 有用的嵌套 `ClaimsPrincipal` 属性

| 名称 | 描述 |
| --- | --- |

| `ClaimsPrincipal.Identity.Name` | 此属性返回用户名，如果请求没有关联用户，则返回 `null`。 |

| `ClaimsPrincipal.Identity.IsAuthenticated` | 如果与请求关联的用户已通过身份验证，则此属性返回 `true`。 |

通过 `ClaimsPrincipal` 对象提供的用户名可用于获取 ASP.NET Core Identity 用户对象，如清单 39-8 所示。

```
@page
@model DetailsModel

@if (Model.IdentityUser == null) {
无用户
} else {
名称@Model.IdentityUser.UserName
电子邮件@Model.IdentityUser.Email
}

@functions {
public class DetailsModel : PageModel {
private UserManager userManager;
public DetailsModel(UserManager manager) {
userManager = manager;
}
public IdentityUser? IdentityUser { get; set; }
public async Task OnGetAsync() {
if (User.Identity != null && User.Identity.IsAuthenticated) {
IdentityUser = await
userManager.FindByNameAsync(User.Identity.Name);
}
}
}
}
清单 39-8
Advanced 项目中 Pages/Account 文件夹内 Details.cshtml 文件中的用户详细信息
```

`HttpContext.User` 属性可以通过 `PageModel` 和 `ControllerBase` 类定义的 `User` 便捷属性进行访问。此 Razor 页面确认存在与请求关联的已验证用户，并获取描述该用户的 `IdentityUser` 对象。