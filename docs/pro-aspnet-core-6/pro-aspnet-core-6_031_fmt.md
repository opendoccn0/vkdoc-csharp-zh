# 创建

```csharp
@functions {
    public class ListModel : AdminPageModel {
        public UserManager<UserManager> UserManager;
        public ListModel(UserManager<UserManager> userManager) {
            UserManager = userManager;
        }
        public IEnumerable<IdentityUser> Users { get; set; }
        = Enumerable.Empty<IdentityUser>();
        public void OnGet() {
            Users = UserManager.Users;
        }
    }
}
```

*清单 38-11：Advanced 项目中 Pages/Users 文件夹内 List.cshtml 文件的内容*

`UserManager<IdentityUser>` 类被设置为一个服务，以便可以通过依赖注入来使用。`Users` 属性返回一个 `IdentityUser` 对象的集合，可用于枚举用户账户。此 Razor 页面在一个表格中显示用户，并带有允许编辑或删除每个用户的按钮，不过最初这些按钮不可见，因为当没有用户对象可显示时会显示一条占位消息。页面中有一个按钮，可导航至名为 `Create` 的 Razor 页面，我将在下一节中定义该页面。

重启 ASP.NET 并请求 `http://localhost:5000/users/list` 以查看（当前为空的）数据表，如图 38-2 所示。

![图 38-2](img/338050_9_En_38_Fig2_HTML.jpg)

*图 38-2：枚举用户*

## 创建用户

向 `Pages/Users` 文件夹中添加一个名为 `Create.cshtml` 的 Razor 页面，其内容如清单 38-12 所示。

```html
@page
@model CreateModel
<h2>创建用户</h2>
<form method="post">
    <div>用户名：<input asp-for="UserName" /></div>
    <div>电子邮件：<input asp-for="Email" /></div>
    <div>密码：<input asp-for="Password" /></div>
    <button type="submit">提交</button>
    <a asp-page="List">返回</a>
</form>

@functions {
    public class CreateModel : AdminPageModel {
        public UserManager<IdentityUser> UserManager;
        public CreateModel(UserManager<IdentityUser> usrManager) {
            UserManager = usrManager;
        }
        [BindProperty]
        public string UserName { get; set; } = string.Empty;
        [BindProperty][EmailAddress]
        public string Email { get; set; } = string.Empty;
        [BindProperty]
        public string Password { get; set; } = string.Empty;
        public async Task<IActionResult> OnPostAsync() {
            if (ModelState.IsValid) {
                IdentityUser user =
                    new IdentityUser { UserName = UserName, Email = Email };
                IdentityResult result =
                    await UserManager.CreateAsync(user, Password);
                if (result.Succeeded) {
                    return RedirectToPage("List");
                }
                foreach (IdentityError err in result.Errors) {
                    ModelState.AddModelError("", err.Description);
                }
            }
            return Page();
        }
    }
}
```

*清单 38-12：Advanced 项目中 Pages/Users 文件夹内 Create.cshtml 文件的内容*

尽管 ASP.NET Core Identity 数据是使用 Entity Framework Core 存储的，但你无需直接操作数据库上下文类。相反，数据是通过 `UserManager<T>` 类提供的方法来管理的。新用户是使用 `CreateAsync` 方法创建的，该方法接受一个 `IdentityUser` 对象和一个密码字符串作为参数。

此 Razor 页面定义了三个受模型绑定约束的属性。`UserName` 和 `Email` 属性用于配置 `IdentityUser` 对象，该对象与绑定到 `Password` 属性的值结合，以调用 `CreateAsync` 方法。这些属性配置了验证特性，并且由于属性类型不可为空，因此这些值是必需的。

`CreateAsync` 方法的结果是一个 `Task<IdentityResult>` 对象，它使用表 38-5 中描述的属性来指示创建操作的结果。

### 表 38-5：IdentityResult 类定义的属性

| 名称 | 描述 |
| --- | --- |
| `Succeeded` | 如果操作成功，则返回 `true`。 |
| `Errors` | 返回一个 `IdentityError` 对象序列，这些对象描述了尝试操作时遇到的错误。每个 `IdentityError` 对象都提供一个 `Description` 属性，用于总结问题。 |

我检查 `Succeeded` 属性以确定数据库中是否已创建新用户。如果 `Succeeded` 属性为 `true`，则客户端会被重定向到 `List` 页面，以便显示用户列表，从而反映新增内容。

```csharp
...
if (result.Succeeded) {
    return RedirectToPage("List");
}
foreach (IdentityError err in result.Errors) {
    ModelState.AddModelError("", err.Description);
}
...
```

如果 `Succeeded` 属性为 `false`，则会枚举 `Errors` 属性提供的 `IdentityError` 对象序列，并使用 `Description` 属性通过 `ModelState.AddModelError` 方法创建模型级验证错误。

要测试创建新用户账户的功能，请重启 ASP.NET Core 并请求 `http://localhost:5000/users/list`。点击“创建”按钮，并使用表 38-6 中所示的值填写表单。

### 表 38-6：创建示例用户的值

| 字段 | 描述 |
| --- | --- |
| `名称` | `Joe` |
| `电子邮件` | `joe@example.com` |
| `密码` | `Secret123$` |

> **提示**
> 有一些保留用于测试的域名，包括 `example.com`。你可以在 [`https://tools.ietf.org/html/rfc2606`](https://tools.ietf.org/html/rfc2606) 查看完整列表。

输入值后，点击“提交”按钮。ASP.NET Core Identity 将在数据库中创建该用户，并且浏览器将被重定向，如图 38-3 所示。（你会看到不同的 ID 值，因为每个用户的 ID 都是随机生成的。）

![图 38-3](img/338050_9_En_38_Fig3_HTML.png)

*图 38-3：创建新用户*

> **注意**

> 我使用了常规的 `input` 元素作为 `Password` 字段，以便更容易地跟随本章的示例。对于实际项目，最好将 `input` 元素的 `type` 属性设置为 `password`，这样输入的字符就不可见了。

再次点击“创建”按钮，并使用表 38-6 中的值在表单中输入相同的详细信息。这次，当你点击“创建”按钮时，会通过模型验证摘要报告一个错误，如图 38-4 所示。这是通过 `CreateAsync` 方法产生的 `IdentityResult` 对象返回错误的一个示例。

![图 38-4](img/338050_9_En_38_Fig4_HTML.jpg)
图 38-4：创建新用户时出错

## 验证密码

最常见的需求之一，尤其是在企业应用程序中，是强制执行密码策略。你可以通过导航到 `http://localhost:5000/Users/Create` 并使用表 38-7 中所示的数据填写表单来查看默认策略。

**表 38-7：创建示例用户的值**

| 字段 | 描述 |
| --- | --- |
| `名称` | `Alice` |
| `电子邮件` | `alice@example.com` |
| `密码` | `secret` |

当你提交表单时，ASP.NET Core Identity 会检查候选密码，如果密码不匹配，则会生成错误，如图 38-5 所示。

![图 38-5](img/338050_9_En_38_Fig5_HTML.jpg)
图 38-5：密码验证错误

密码验证规则是使用选项模式配置的，如清单 38-13 所示。

```csharp
using Microsoft.EntityFrameworkCore;
using Advanced.Models;
using Microsoft.AspNetCore.Identity;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();
builder.Services.AddRazorPages();
builder.Services.AddServerSideBlazor();
builder.Services.AddDbContext<DataContext>(opts => {
    opts.UseSqlServer(builder.Configuration["ConnectionStrings:PeopleConnection"]);
    opts.EnableSensitiveDataLogging(true);
});
builder.Services.AddSingleton<IdentityContext>();
builder.Services.AddDbContext<IdentityContext>(opts =>
    opts.UseSqlServer(builder.Configuration[
        "ConnectionStrings:IdentityConnection"]));
builder.Services.AddIdentity<IdentityUser, IdentityRole>()
    .AddEntityFrameworkStores<IdentityContext>();
builder.Services.Configure<IdentityOptions>(opts => {
    opts.Password.RequiredLength = 6;
    opts.Password.RequireNonAlphanumeric = false;
    opts.Password.RequireLowercase = false;
    opts.Password.RequireUppercase = false;
    opts.Password.RequireDigit = false;
});
var app = builder.Build();
app.UseStaticFiles();
app.MapControllers();
app.MapControllerRoute("controllers",
    "controllers/{controller=Home}/{action=Index}/{id?}");
app.MapRazorPages();
app.MapBlazorHub();
app.MapFallbackToPage("/_Host");
app.UseBlazorFrameworkFiles("/webassembly");
app.MapFallbackToFile("/webassembly/{*path:nonfile}", "/webassembly/index.html");
var context = app.Services.CreateScope().ServiceProvider
    .GetRequiredService<DataContext>();
SeedData.SeedDatabase(context);
app.Run();
```

**清单 38-13：在 Advanced 项目的 Program.cs 文件中配置密码验证**

ASP.NET Core Identity 通过 `IdentityOptions` 类进行配置，其 `Password` 属性返回一个 `PasswordOptions` 类，该类使用表 38-8 中描述的属性来配置密码验证。

**表 38-8：PasswordOptions 属性**

| 名称 | 描述 |
| --- | --- |
| `RequiredLength` | 此 `int` 属性用于指定密码的最小长度。 |
| `RequireNonAlphanumeric` | 将此 `bool` 属性设置为 `true` 要求密码至少包含一个非字母或数字的字符。 |
| `RequireLowercase` | 将此 `bool` 属性设置为 `true` 要求密码至少包含一个小写字符。 |
| `RequireUppercase` | 将此 `bool` 属性设置为 `true` 要求密码至少包含一个大写字符。 |
| `RequireDigit` | 将此 `bool` 属性设置为 `true` 要求密码至少包含一个数字字符。 |

在清单中，我指定密码的最小长度必须为六个字符，并禁用了其他约束。在实际项目中，未经仔细考虑不应这样做，但这有助于进行有效的演示。重启 ASP.NET Core，请求 `http://localhost:5000/users/create`，并使用表 38-7 中的详细信息填写表单。单击 Submit 按钮后，密码将被新的验证规则接受，并创建一个新用户，如图 38-6 所示。

![图 38-6](img/338050_9_En_38_Fig6_HTML.png)
图 38-6：更改密码验证规则

## 验证用户详细信息

创建帐户时，还会对用户名和电子邮件地址进行验证。要了解验证是如何应用的，请请求 `http://localhost:5000/users/create`，并使用表 38-9 中所示的值填写表单。

**表 38-9：创建示例用户的值**

| 字段 | 描述 |
| --- | --- |
| 名称 | Bob! |
| 电子邮件 | alice@example.com |
| 密码 | secret |

单击 Submit 按钮，您将看到如图 38-7 所示的错误消息。

![图 38-7](img/338050_9_En_38_Fig7_HTML.png)
图 38-7：用户详细信息验证错误

可以使用选项模式，通过 `IdentityOptions` 类定义的 `User` 属性来配置验证。该类返回一个 `UserOptions` 类，其属性在表 38-10 中描述。

**表 38-10：UserOptions 属性**

| 名称 | 描述 |
| --- | --- |
| `AllowedUserNameCharacters` | 此 `string` 属性包含用户名中允许使用的所有合法字符。默认值指定了 a–z、A–Z、0–9 以及连字符、句点、下划线和 `@` 字符。此属性不是正则表达式，每个合法字符都必须在字符串中显式指定。 |
| `RequireUniqueEmail` | 将此 `bool` 属性设置为 `true` 要求新帐户指定之前未使用过的电子邮件地址。 |

在清单 38-14 中，我更改了应用程序的配置，要求使用唯一的电子邮件地址，并且用户名中只允许使用小写字母字符。

```markdown
```csharp
...
builder.Services.Configure<IdentityOptions>(opts => {
    opts.Password.RequiredLength = 6;
    opts.Password.RequireNonAlphanumeric = false;
    opts.Password.RequireLowercase = false;
    opts.Password.RequireUppercase = false;
    opts.Password.RequireDigit = false;
    opts.User.RequireUniqueEmail = true;
    opts.User.AllowedUserNameCharacters = "abcdefghijklmnopqrstuvwxyz";
});
...
```

**清单 38-14：在 Advanced 项目的 Program.cs 文件中更改用户验证设置**

## 验证用户详细信息

重启 ASP.NET Core，请求 `http://localhost:5000/users/create`，并使用表 38-9 中的值填写表单。单击 Submit 按钮，您将看到电子邮件地址现在会导致错误。用户名仍然包含非法字符，也会被标记为错误，如图 38-8 所示。

![图 38-8](img/338050_9_En_38_Fig8_HTML.jpg)

**图 38-8：验证用户详细信息**

## 编辑用户

要添加对编辑用户的支持，请在 Advanced 项目的 `Pages/Users` 文件夹中添加一个名为 `Editor.cshtml` 的 Razor 页面，其内容如清单 38-15 所示。

```html
@page "{id}"
@model EditorModel
@{
    ViewData["Title"] = "Edit User";
}
<h2>Edit User</h2>
<form method="post">
    <div asp-validation-summary="All" class="text-danger"></div>
    <input type="hidden" asp-for="Id" />
    <div class="form-group">
        <label>User Name</label>
        <input asp-for="UserName" class="form-control" />
    </div>
    <div class="form-group">
        <label>Email</label>
        <input asp-for="Email" class="form-control" />
    </div>
    <div class="form-group">
        <label>New Password</label>
        <input asp-for="Password" class="form-control" />
    </div>
    <button type="submit" class="btn btn-primary">Submit</button>
    <a asp-page="List" class="btn btn-secondary">Back</a>
</form>

@functions {
    public class EditorModel : AdminPageModel {
        public UserManager<IdentityUser> UserManager { get; set; }

        public EditorModel(UserManager<IdentityUser> usrManager) {
            UserManager = usrManager;
        }

        [BindProperty]
        public string Id { get; set; } = string.Empty;

        [BindProperty]
        public string UserName { get; set; } = string.Empty;

        [BindProperty]
        [EmailAddress]
        public string Email { get; set; } = string.Empty;

        [BindProperty]
        public string? Password { get; set; }

        public async Task OnGetAsync(string id) {
            IdentityUser user = await UserManager.FindByIdAsync(id);
            Id = user.Id;
            UserName = user.UserName;
            Email = user.Email;
        }

        public async Task<IActionResult> OnPostAsync() {
            if (ModelState.IsValid) {
                IdentityUser user = await UserManager.FindByIdAsync(Id);
                user.UserName = UserName;
                user.Email = Email;
                IdentityResult result = await UserManager.UpdateAsync(user);
                if (result.Succeeded && !String.IsNullOrEmpty(Password)) {
                    await UserManager.RemovePasswordAsync(user);
                    result = await UserManager.AddPasswordAsync(user, Password);
                }
                if (result.Succeeded) {
                    return RedirectToPage("List");
                }
                foreach (IdentityError err in result.Errors) {
                    ModelState.AddModelError("", err.Description);
                }
            }
            return Page();
        }
    }
}
```

**清单 38-15：Advanced 项目 Pages/Users 文件夹中 Editor.cshtml 文件的内容**
```