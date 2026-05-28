# 重启 ASP.NET Core

重启 ASP.NET Core，请求 `http://localhost:5000/account/login`，并使用表 39-3 中的详细信息进行身份验证。请求 `http://localhost:5000/account/details`，你将看到清单 39-7 中启用的 ASP.NET Core Identity 中间件如何处理 Cookie，将用户详细信息与请求关联起来，如图 39-4 所示。

![](img/338050_9_En_39_Fig4_HTML.png)

**图 39-4** 获取已验证用户的详细信息

## 考虑双因素身份验证

我在本章中执行了单因素身份验证，即用户能够使用他们预先知道的单一信息（密码）进行身份验证。ASP.NET Core Identity 还支持双因素身份验证，用户需要额外的信息，通常是在他们想要进行身份验证时提供给用户的信息。最常见的例子是来自硬件令牌或智能手机应用的值，或者通过电子邮件或短信发送的身份验证码。（严格来说，这两个因素可以是任何东西，包括指纹、虹膜扫描和语音识别，尽管这些是大多数 Web 应用很少需要的选项。）

安全性得到了提高，因为攻击者需要知道用户的密码*并且*能够访问提供第二因素的任何东西，例如电子邮件帐户或手机。

我在本书中没有展示双因素身份验证，原因有二。首先，它需要大量的准备工作，例如设置分发第二因素电子邮件和短信的基础设施，以及实现验证逻辑，所有这些都超出了本书的范围。第二个原因是双因素身份验证迫使用户记住要额外跳过一个环节才能进行身份验证，例如记住携带手机或随身携带安全令牌，这并不总是适用于 Web 应用。我在各种工作中携带某种硬件令牌超过十年，我记不清有多少次因为把令牌忘在家里而无法登录雇主的系统。如果你正在考虑双因素身份验证，那么我建议使用众多托管提供商之一，它们会为你处理第二因素的分发和管理。

## 授权访问端点

一旦应用具有身份验证功能，就可以使用用户身份来限制对端点的访问。在接下来的章节中，我将解释启用授权的过程，并演示如何定义授权策略。

### 应用授权属性

`Authorize` 属性用于限制对端点的访问，可以应用于单个操作或页面处理程序方法，也可以应用于控制器或页面模型类，在这种情况下，该策略适用于该类定义的所有方法。我想限制对第 38 章中创建的用户和角色管理工具的访问。当有多个 Razor Pages 或控制器需要相同的授权策略时，定义一个可以应用 `Authorize` 属性的公共基类是一个好主意，因为它确保你不会意外地省略该属性而导致未授权访问。正是出于这个原因，我定义了 `AdminPageModel` 类，并将其用作第 38 章中所有管理工具页面模型的基类。清单 39-9 将 `Authorize` 属性应用于 `AdminPageModel` 类以创建授权策略。

```
using Microsoft.AspNetCore.Mvc.RazorPages;
using Microsoft.AspNetCore.Authorization;
namespace Advanced.Pages {
[Authorize(Roles="Admins")]
public class AdminPageModel : PageModel {
}
}
```

**清单 39-9** 在 `Advanced` 项目的 `Pages` 文件夹中的 `AdminPageModel.cs` 文件中应用属性

`Authorize` 属性可以在没有参数的情况下应用，这将限制对任何已验证用户的访问。`Roles` 参数用于进一步限制对属于特定角色成员的用户的访问，这些角色以逗号分隔的列表表示。此清单中的属性限制了对分配给 `Admins` 角色的用户的访问。授权限制是继承的，这意味着将属性应用于基类会限制对第 38 章中创建的所有用于管理用户和角色的 Razor Pages 的访问。

> **注意**
> 如果你想限制对控制器中大多数（但不是全部）操作方法的访问，那么你可以将 `Authorize` 属性应用于控制器类，并将 `AllowAnonymous` 属性仅应用于需要未验证访问的操作方法。

### 启用授权中间件

授权策略由中间件组件强制执行，该组件必须添加到应用的请求管道中，如清单 39-10 所示。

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
app.UseAuthorization();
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

**清单 39-10** 在 `Advanced` 项目的 `Program.cs` 文件中添加中间件

`UseAuthorization` 方法必须在 `UseRouting` 和 `UseEndpoints` 方法之间调用，并且在调用 `UseAuthentication` 方法之后调用。这确保了授权组件可以在端点被选择之后但在请求被处理之前访问用户数据并检查授权策略。

### 创建拒绝访问端点

应用必须处理两种不同类型的授权失败。如果在请求受限端点时没有用户通过身份验证，则授权中间件将返回质询响应，这将触发重定向到登录页面，以便用户提供其凭据并证明他们应该能够访问该端点。

如果经过身份验证的用户请求受限制的端点但未通过授权检查，则会生成访问被拒绝的响应，以便应用程序可以向用户显示适当的警告。将名为 `AccessDenied.cshtml` 的 Razor 页面添加到 `Advanced` 文件夹的 `Pages/Account` 文件夹中，其内容如清单 39-11 所示。

```
@page
Access Denied

You are not authorized for this URL
OK
Logout

Listing 39-11
The AccessDenied.cshtml File in the Pages/Account Folder of the Advanced Project
```

此页面向用户显示一条警告消息，并带有一个导航到根 URL 的按钮。在没有管理干预的情况下，用户通常无法解决授权失败问题，我倾向于尽可能保持访问被拒绝响应的简单性。

## 创建种子数据

在清单 39-9 中，我限制了对用户和角色管理工具的访问，以便只有`Admin`角色中的用户才能访问它们。数据库中不存在这样的角色，这产生了一个问题：我被锁定在管理工具之外，因为没有授权账户可以让我创建该角色。

我本可以在应用`Authorize`属性之前创建一个管理用户和角色，但这会使应用程序的部署复杂化，而在部署时应避免进行代码更改。相反，我将为 ASP.NET Core Identity 创建种子数据，以确保始终至少有一个可用于访问用户和角色管理工具的账户。将名为`IdentitySeedData.cs`的类文件添加到 Advanced 项目的`Models`文件夹中，并使用它来定义清单 39-12 中所示的类。

```
using Microsoft.AspNetCore.Identity;
namespace Advanced.Models {
public class IdentitySeedData {
public static void CreateAdminAccount(IServiceProvider serviceProvider,
IConfiguration configuration) {
CreateAdminAccountAsync(serviceProvider, configuration).Wait();
}
public static async Task CreateAdminAccountAsync(IServiceProvider
serviceProvider, IConfiguration configuration) {
serviceProvider = serviceProvider.CreateScope().ServiceProvider;
UserManager<UserManager<IdentityUser>> userManager =
serviceProvider.GetRequiredService<UserManager<IdentityUser>>();
RoleManager<IdentityRole> roleManager =
serviceProvider.GetRequiredService<RoleManager<IdentityRole>>();
string username = configuration["Data:AdminUser:Name"] ?? "admin";
string email
= configuration["Data:AdminUser:Email"] ?? "admin@example.com";
string password = configuration["Data:AdminUser:Password"] ?? "secret";
string role = configuration["Data:AdminUser:Role"] ?? "Admins";
if (await userManager.FindByNameAsync(username) == null) {
if (await roleManager.FindByNameAsync(role) == null) {
await roleManager.CreateAsync(new IdentityRole(role));
}
IdentityUser user = new IdentityUser {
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
Listing 39-12
The Contents of the IdentitySeedData.cs File in the Models Folder of the Advanced Project
```

`UserManager<T>`和`RoleManager<T>`服务是作用域服务，这意味着我需要在请求服务之前创建一个新的作用域，因为种子数据将在应用程序启动时完成。种子代码创建一个分配给某个角色的用户账户。种子数据的值从应用程序的配置中读取，并带有回退值，这使得无需更改代码即可轻松配置种子账户。清单 39-13 向`Program.cs`文件添加了一条语句，以便在应用程序启动时播种数据库。

> **注意**
>
> 将密码放在代码文件或纯文本配置文件中意味着，在部署应用程序并首次初始化新数据库时，必须将更改默认账户密码作为部署过程的一部分。您还可以使用用户机密功能将敏感数据保留在项目之外。

```
using Microsoft.EntityFrameworkCore;
using Advanced.Models;
using Microsoft.AspNetCore.Identity;
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();
builder.Services.AddRazorPages();
builder.Services.AddServerSideBlazor();
builder.Services.AddDbContext<Advanced.Models.PeopleContext>(opts => {
opts.UseSqlServer(builder.Configuration["ConnectionStrings:PeopleConnection"]);
opts.EnableSensitiveDataLogging(true);
});
builder.Services.AddSingleton<Advanced.Models.IPeopleDataRepository, Advanced.Models.EFPeopleDataRepository>();
builder.Services.AddDbContext<Advanced.Models.IdentityContext>(opts =>
opts.UseSqlServer(builder.Configuration[
"ConnectionStrings:IdentityConnection"]));
builder.Services.AddIdentity<IdentityUser, IdentityRole>()
.AddEntityFrameworkStores<Advanced.Models.IdentityContext>();
builder.Services.Configure<IdentityOptions>(opts => {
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
app.UseAuthorization();
app.MapControllers();
app.MapControllerRoute("controllers",
"controllers/{controller=Home}/{action=Index}/{id?}");
app.MapRazorPages();
app.MapBlazorHub();
app.MapFallbackToPage("/_Host");
app.UseBlazorFrameworkFiles("/webassembly");
app.MapFallbackToFile("/webassembly/{*path:nonfile}", "/webassembly/index.html");
var context = app.Services.CreateScope().ServiceProvider
.GetRequiredService<Advanced.Models.PeopleContext>();
SeedData.SeedDatabase(context);
IdentitySeedData.CreateAdminAccount(app.Services, app.Configuration);
app.Run();
```

## 测试身份验证序列

重新启动 ASP.NET Core 并请求`http://localhost:5000/account/logout`以确保没有用户登录到应用程序。在不登录的情况下，请求`http://localhost:5000/users/list`。将选择用于处理请求的端点需要身份验证，并且由于没有与请求关联的经过身份验证的用户，将显示登录提示。使用用户名`bob`和密码`secret`进行身份验证。此用户无权访问受限制的端点，将显示访问被拒绝的响应，如图 39-5 所示。

![图 39-5](img/338050_9_En_39_Fig5_HTML.png)

**图 39-5** 未经授权的用户

单击“注销”按钮并再次请求`http://localhost:5000/users/list`，这将导致显示登录提示。使用用户名`admin`和密码`secret`进行身份验证。这是由种子数据创建的用户账户，并且是指定`Authorize`属性的角色的成员。该用户通过授权检查，并显示请求的 Razor 页面，如图 39-6 所示。

![图 39-6](img/338050_9_En_39_Fig6_HTML.png)

**图 39-6** 经过授权的用户

## 更改授权 URL

`/Account/Login`和`/Account/AccessDenied`URL 是 ASP.NET Core 授权文件使用的默认值。可以在`Program.cs`文件中使用选项模式更改这些 URL，如下所示：

```
...
builder.Services.ConfigureApplicationCookie(
IdentityConstants.ApplicationScheme,
opts => {
opts.LoginPath = "/Authenticate";
opts.AccessDeniedPath = "/NotAllowed";
});
...
```

配置通过 `CookieAuthenticationOptions` 类执行，该类定义在 `Microsoft.AspNetCore.Authentication.Cookies` 命名空间中。`LoginPath` 属性用于指定当未经身份验证的用户尝试访问受限端点时，浏览器将被重定向到的路径。`AccessDeniedPath` 属性用于指定当经过身份验证的用户尝试访问受限端点但未获得授权时的路径。

## 授权访问 Blazor 应用程序

保护 Blazor 应用程序最简单的方法是限制对作为入口点的操作方法或 Razor 页面的访问。在清单 39-14 中，我为 `_Host` 页面的页面模型类添加了 `Authorize` 属性，该页面是示例项目中 Blazor 应用程序的入口点。

## 理解 OAuth 和 IdentityServer

如果你阅读微软文档，你会留下一种印象，即需要使用一个名为 `IdentityServer` ([`http://identityserver.io`](http://identityserver.io)) 的第三方服务器来验证 Web 服务。`IdentityServer` 是一个高质量的开源包，提供身份验证和授权服务，并提供付费的附加组件和支持选项。`IdentityServer` 支持 `OAuth`，这是一个用于管理身份验证和授权的标准，并为一系列客户端框架提供了包。

微软文档所表达的意思——尽管有些笨拙——是微软在包含 Web 服务身份验证的项目模板中使用了 `IdentityServer`。如果你使用微软提供的 ASP.NET Core 模板创建 Angular 或 React 项目，你会发现身份验证是使用 `IdentityServer` 实现的。

身份验证很复杂，而 `IdentityServer` 可能难以正确设置。我喜欢 `IdentityServer`，但它并非必不可少，也不是大多数项目所必需的。如果你的项目需要支持复杂的身份验证场景，`IdentityServer` 可能会很有用，但我的建议是，在第三方身份验证服务器成为必需之前，不要急于使用它们。

```
@page "/"
@{ Layout = null; }
@model HostModel
@using Microsoft.AspNetCore.Authorization

@ViewBag.Title

@functions {
[Authorize]
public class HostModel : PageModel {}
}
```

清单 39-14 在 Advanced 项目的 Pages 文件夹中的 `_Host.cshtml` 文件中应用属性

这具有阻止未经身份验证的用户访问 Blazor 应用程序的效果。请求 `http://localhost:5000/account/logout` 以确保浏览器没有身份验证 cookie，然后请求 `http://localhost:5000`。此请求将由 `_Host` 页面处理，但授权中间件将触发重定向到登录提示。使用用户名 `bob` 和密码 `secret` 进行身份验证，您将被授予访问 Blazor 应用程序的权限，如图 39-7 所示。

![img/338050_9_En_39_Fig7_HTML.png](img/338050_9_En_39_Fig7_HTML.png)

图 39-7 限制对 Blazor 端点的访问

## 在 Blazor 组件中执行授权

限制对端点的访问是一种有效的技术，但它对所有 Blazor 功能应用相同级别的授权。对于需要更细粒度限制的应用程序，Blazor 提供了 `AuthorizeRouteView` 组件，当使用 URL 路由管理组件时，该组件允许为授权和未授权的用户显示不同的内容。清单 39-15 将 `AuthorizeRouteView` 添加到示例应用程序的路由组件中。

```
@using Microsoft.AspNetCore.Components.Authorization

<Router AppAssembly="@typeof(App).Assembly">
    <Found Context="routeData">
        <AuthorizeRouteView RouteData="@routeData" DefaultLayout="@typeof(MainLayout)">
            <NotAuthorized>
                <p>未授权</p>
                <p>您可能需要以其他用户身份登录</p>
            </NotAuthorized>
            <Authorizing>
                <p>正在验证...</p>
            </Authorizing>
        </AuthorizeRouteView>
    </Found>
    <NotFound>
        <LayoutView Layout="@typeof(MainLayout)">
            <p>未找到匹配的路由</p>
        </LayoutView>
    </NotFound>
</Router>
```

清单 39-15 在 `Advanced` 项目的 `Blazor` 文件夹中的 `Routed.razor` 文件中添加组件

`NotAuthorized` 部分用于定义当用户尝试访问受限资源时将呈现给用户的内容。为了演示此功能，我将限制对 `DepartmentList` 组件的访问，仅允许分配给 `Admins` 角色的用户访问，如清单 39-16 所示。

```
@page "/departments"
@page "/depts"
@using Microsoft.AspNetCore.Authorization
@attribute [Authorize(Roles = "Admins")]

<h3>Department List</h3>

<table class="table table-striped">
    <thead>
        <tr>
            <th>ID</th>
            <th>姓名</th>
            <th>人员</th>
            <th>地点</th>
        </tr>
    </thead>
    <tbody>
        @foreach (Department d in Departments ?? Enumerable.Empty<Department>())
        {
            <tr>
                <td>@d.Departmentid</td>
                <td>@d.Name</td>
                <td>@(String.Join(", ", d.People!.Select(p => p.Surname)))</td>
                <td>@(String.Join(", ", d.People!.Select(p =>
                    p.Location!.City).Distinct()))</td>
            </tr>
        }
    </tbody>
</table>

<button class="btn btn-info" @onclick="HandleClick">人员</button>

@code {
    [Inject]
    public DataContext? Context { get; set; }

    public IEnumerable<Department>? Departments => Context?.Departments?
        .Include(d => d.People!).ThenInclude(p => p.Location!);

    public string Theme { get; set; } = "info";
    public string[] Themes = new string[] { "primary", "info", "success" };

    [Inject]
    public NavigationManager? NavManager { get; set; }

    public void HandleClick() => NavManager?.NavigateTo("/people");
}
```

清单 39-16 在 `Advanced` 项目的 `Blazor` 文件夹中的 `DepartmentList.cshtml` 文件中限制访问

我使用了 `@attribute` 指令将 `Authorize` 属性应用于该组件。重启 ASP.NET Core 并请求 `http://localhost:5000/account/logout` 以移除身份验证 cookie，然后请求 `http://localhost:5000`。出现提示时，使用用户名 `bob` 和密码 `secret` 进行身份验证。您将看到 Blazor 应用程序，但当您单击 Departments 按钮时，您将看到清单 39-15 中定义的授权内容，如图 39-8 所示。再次注销，并以 `admin` 身份使用密码 `secret` 登录，您将能够使用受限组件。

![img/338050_9_En_39_Fig8_HTML.png](img/338050_9_En_39_Fig8_HTML.png)

图 39-8 在 Blazor 应用程序中使用授权

## 向授权用户显示内容

`AuthorizeView` 组件用于限制对组件渲染的内容部分的访问。在清单 39-17 中，我更改了 `DepartmentList` 组件的授权，以便任何经过身份验证的用户都可以访问该页面，并使用 `AuthorizeView` 组件，使得表格中 `Locations` 列的内容仅对分配给 `Admins` 组的用户显示。

```
@page "/departments"
@page "/depts"
@using Microsoft.AspNetCore.Authorization
@using Microsoft.AspNetCore.Components.Authorization
@attribute [Authorize]

<h3>Department List</h3>

<table class="table table-striped">
    <thead>
        <tr>
            <th>ID</th>
            <th>姓名</th>
            <th>人员</th>
            <th>地点</th>
        </tr>
    </thead>
    <tbody>
        @foreach (Department d in Departments ?? Enumerable.Empty<Department>())
        {
            <tr>
                <td>@d.Departmentid</td>
                <td>@d.Name</td>
                <td>@(String.Join(", ", d.People!.Select(p => p.Surname)))</td>
                <td>
                    <AuthorizeView Roles="Admins">
                        <Authorized>
                            @(String.Join(", ",
                                d.People!.Select(p => p.Location!.City).Distinct()))
                        </Authorized>
                        <NotAuthorized>
                            (未授权)
                        </NotAuthorized>
                    </AuthorizeView>
                </td>
            </tr>
        }
    </tbody>
</table>

<button class="btn btn-info" @onclick="HandleClick">人员</button>

@code {
    [Inject]
    public DataContext? Context { get; set; }

    public IEnumerable<Department>? Departments => Context?.Departments?
        .Include(d => d.People!).ThenInclude(p => p.Location!);

    public string Theme { get; set; } = "info";
    public string[] Themes = new string[] { "primary", "info", "success" };

    [Inject]
    public NavigationManager? NavManager { get; set; }

    public void HandleClick() => NavManager?.NavigateTo("/people");
}
```

清单 39-17 在 `Advanced` 项目的 `Blazor` 文件夹中的 `DepartmentList.razor` 文件中的选择性内容

`AuthorizeView` 组件通过 `Roles` 属性进行配置，该属性接受一个以逗号分隔的授权角色列表。`Authorized` 部分包含将向授权用户显示的内容。`NotAuthorized` 部分包含将向未授权用户显示的内容。

> **提示**
>
> 如果您不需要向未授权用户显示内容，可以省略 `NotAuthorized` 部分。