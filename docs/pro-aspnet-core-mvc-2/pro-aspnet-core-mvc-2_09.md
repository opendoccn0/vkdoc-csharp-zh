# 12. SportsStore：安全与部署

在上一章中，我添加了对 SportsStore 应用程序的管理支持，您可能已经注意到，如果按原样部署应用程序，任何人都可以修改产品目录。他们只需要知道管理功能可通过 `/Admin/Index` 和 `/Order/List` URL 访问即可。在本章中，我将向您展示如何通过密码保护来防止无关人员使用管理功能。完成安全设置后，我将向您展示如何准备并将 SportsStore 应用程序部署到生产环境。

## 保护管理功能



### ASP.NET Core Identity 中的身份验证与授权

身份验证和授权功能由 ASP.NET Core Identity 系统提供，该系统与 ASP.NET Core 平台及 MVC 应用程序实现了无缝集成。在接下来的章节中，我将创建一个基础安全配置，允许名为 `Admin` 的用户进行身份验证并访问应用程序的管理功能。ASP.NET Core Identity 还提供了更多用于用户身份验证和应用程序功能及数据访问授权的特性，你可以在第 28、29 和 30 章中找到更详细的信息，我将向你展示如何创建和管理用户账户、如何使用角色和策略，以及如何支持来自 Microsoft、Google、Facebook 和 Twitter 等第三方的身份验证。不过在本章中，我的目标仅仅是实现足够的功能，以防止客户访问 SportsStore 应用程序的敏感部分，并借此让你了解身份验证和授权如何融入 MVC 应用程序。

## 创建 Identity 数据库

ASP.NET Identity 系统具有无限的可配置性和可扩展性，并支持多种用户数据存储方式。我将采用最常见的方式：使用 Entity Framework Core 访问 Microsoft SQL Server 来存储数据。

### 创建上下文类

我需要创建一个数据库上下文文件，作为数据库与它所提供访问权限的 Identity 模型对象之间的桥梁。我在 `Models` 文件夹中添加了一个名为 `AppIdentityDbContext.cs` 的类文件，并用它来定义清单 12-1 中所示的类。

**注意**

你可能习惯于向项目中添加包来获取安全等功能。但是，随着 ASP.NET Core 2 的发布，Identity 所需的 NuGet 包已经通过项目模板添加到 `SportsStore.csproj` 文件中的元包，被包含在项目中。

```
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore;
namespace SportsStore.Models {
public class AppIdentityDbContext : IdentityDbContext {
public AppIdentityDbContext(DbContextOptions options)
: base(options) { }
}
}
清单 12-1. Models 文件夹中 AppIdentityDbContext.cs 文件的内容
```

`AppIdentityDbContext` 类派生自 `IdentityDbContext`，后者为 Entity Framework Core 提供了 Identity 特定的功能。对于类型参数，我使用了 `IdentityUser` 类，这是用于表示用户的内置类。在第 28 章中，我将演示如何使用自定义类，你可以扩展该类以添加关于应用程序用户的额外信息。

### 定义连接字符串

下一步是定义用于数据库的连接字符串。在清单 12-2 中，你可以看到我对 SportsStore 项目的 `appsettings.json` 文件所做的添加，其格式与我在第 8 章中为产品数据库定义的连接字符串相同。

```
{
"Data": {
"SportStoreProducts": {
"ConnectionString": "Server=(localdb)\\MSSQLLocalDB;Database=SportsStore;Trusted_Connection=True;MultipleActiveResultSets=true"
},
"SportStoreIdentity": {
"ConnectionString": "Server=(localdb)\\MSSQLLocalDB;Database=Identity;Trusted_Connection=True;MultipleActiveResultSets=true"
}
}
}
清单 12-2. 在 appsettings.json 文件中定义连接字符串
```

请记住，连接字符串必须在 `appsettings.json` 文件中定义为连续的一行，清单中显示为多行仅仅是因为书籍页面的固定宽度。清单中的添加定义了一个名为 `SportsStoreIdentity` 的连接字符串，它指定了一个名为 `Identity` 的 LocalDB 数据库。

## 配置应用程序

与其他 ASP.NET Core 功能一样，Identity 在 `Start` 类中进行配置。清单 12-3 展示了我在 SportsStore 项目中设置 Identity 所做的添加，使用了之前定义的上下文类和连接字符串。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using SportsStore.Models;
using Microsoft.Extensions.Configuration;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Identity;
namespace SportsStore {
public class Startup {
public Startup(IConfiguration configuration) =>
Configuration = configuration;
public IConfiguration Configuration { get; }
public void ConfigureServices(IServiceCollection services) {
services.AddDbContext(options =>
options.UseSqlServer(
Configuration["Data:SportStoreProducts:ConnectionString"]));
services.AddDbContext(options =>
options.UseSqlServer(
Configuration["Data:SportStoreIdentity:ConnectionString"]));
services.AddIdentity()
.AddEntityFrameworkStores()
.AddDefaultTokenProviders();
services.AddTransient();
services.AddScoped(sp => SessionCart.GetCart(sp));
services.AddSingleton();
services.AddTransient();
services.AddMvc();
services.AddMemoryCache();
services.AddSession();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseSession();
app.UseAuthentication();
app.UseMvc(routes => {
// ...为简洁起见，省略了路由...
});
SeedData.EnsurePopulated(app);
}
}
}
清单 12-3. 在 Startup.cs 文件中配置 Identity
```

在 `ConfigureServices` 方法中，我扩展了 Entity Framework Core 配置以注册上下文类，并使用 `AddIdentity` 方法设置 Identity 服务，使用内置类来表示用户和角色。在 `Configure` 方法中，我调用了 `UseAuthentication` 方法来设置将拦截请求和响应以实现安全策略的组件。

### 创建并应用数据库迁移

基本配置已经就绪，现在是时候使用 Entity Framework Core 的迁移功能来定义架构并将其应用到数据库了。打开一个新的命令提示符或 PowerShell 窗口，在 SportsStore 项目文件夹中运行以下命令，为 Identity 数据库创建新的迁移：

```
dotnet ef migrations add Initial --context AppIdentityDbContext
```

与之前的数据库命令相比，重要的区别在于我使用了 `-context` 参数来指定与我要操作的数据库关联的上下文类的名称，即 `AppIdentityDbContext`。当应用程序中有多个数据库时，确保你正在使用正确的上下文类非常重要。

一旦 Entity Framework Core 生成了初始迁移，运行以下命令来创建数据库并执行迁移命令：

```
dotnet ef database update --context AppIdentityDbContext
```

结果是一个名为 `Identity` 的新 LocalDB 数据库，你可以使用 Visual Studio SQL Server 对象资源管理器进行检查。

### 定义种子数据

我打算在应用程序启动时通过种子数据显式创建 `Admin` 用户。我在 `Models` 文件夹中添加了一个名为 `IdentitySeedData.cs` 的类文件，并定义了清单 12-4 中所示的静态类。



```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Identity;
using Microsoft.Extensions.DependencyInjection;
namespace SportsStore.Models {
public static class IdentitySeedData {
private const string adminUser = "Admin";
private const string adminPassword = "Secret123$";
public static async void EnsurePopulated(IApplicationBuilder app) {
UserManager userManager = app.ApplicationServices
.GetRequiredService>();
IdentityUser user = await userManager.FindByIdAsync(adminUser);
if (user == null) {
user = new IdentityUser("Admin");
await userManager.CreateAsync(user, adminPassword);
}
}
}
}
```

**列表 12-4** `Models` 文件夹中 `IdentitySeedData.cs` 文件的内容

这段代码使用了 `UserManager<T>` 类，该类由 ASP.NET Core Identity 作为服务提供，用于管理用户，如第 28 章所述。代码会在数据库中搜索 `Admin` 用户账户，如果该账户不存在，则使用密码 `Secret123$` 创建它。请不要更改此示例中硬编码的密码，因为 Identity 有一套验证策略，要求密码必须包含数字和特定范围的字符。有关如何更改验证设置的详细信息，请参阅第 28 章。

> **警告**  
> 通常需要硬编码管理员账户的详细信息，以便在应用程序部署后能够登录并开始管理。执行此操作时，必须记得更改所创建账户的密码。有关如何使用 Identity 更改密码的详细信息，请参阅第 28 章。

为了确保应用程序启动时 Identity 数据库被填充，我在 `Startup` 类的 `Configure` 方法中添加了列表 12-5 所示的语句。

```csharp
...
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseSession();
app.UseAuthentication();
app.UseMvc(routes => {
// ...为简洁起见，省略了路由...
});
SeedData.EnsurePopulated(app);
IdentitySeedData.EnsurePopulated(app);
}
...
```

**列表 12-5** `SportsStore` 文件夹中 `Startup.cs` 文件内的 Identity 数据库填充

## 应用基本授权策略

现在我已经配置好了 ASP.NET Core Identity，就可以对应用程序中需要保护的部分应用授权策略了。我将使用最基本的授权策略，即允许任何经过身份验证的用户访问。虽然这在真实应用程序中也可能是一个有用的策略，但也有其他选项可以创建更细粒度的授权控制（如第 28、29 和 30 章所述），但由于 SportsStore 应用程序只有一个用户，区分匿名请求和经过身份验证的请求就足够了。

`Authorize` 属性用于限制对操作方法的访问。在列表 12-6 中，你可以看到我使用该属性来保护 `Order` 控制器中的管理操作。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
using System.Linq;
using Microsoft.AspNetCore.Authorization;
namespace SportsStore.Controllers {
public class OrderController : Controller {
private IOrderRepository repository;
private Cart cart;
public OrderController(IOrderRepository repoService, Cart cartService) {
repository = repoService;
cart = cartService;
}
[Authorize]
public ViewResult List() =>
View(repository.Orders.Where(o => !o.Shipped));
[HttpPost]
[Authorize]
public IActionResult MarkShipped(int orderID) {
Order order = repository.Orders
.FirstOrDefault(o => o.OrderID == orderID);
if (order != null) {
order.Shipped = true;
repository.SaveOrder(order);
}
return RedirectToAction(nameof(List));
}
public ViewResult Checkout() => View(new Order());
[HttpPost]
public IActionResult Checkout(Order order) {
if (cart.Lines.Count() == 0) {
ModelState.AddModelError("", "抱歉，您的购物车是空的！");
}
if (ModelState.IsValid) {
order.Lines = cart.Lines.ToArray();
repository.SaveOrder(order);
return RedirectToAction(nameof(Completed));
} else {
return View(order);
}
}
public ViewResult Completed() {
cart.Clear();
return View();
}
}
}
```

**列表 12-6** `OrderController.cs` 文件中的访问限制

我不想阻止未经身份验证的用户访问 `Order` 控制器中的其他操作方法，因此我只将 `Authorize` 属性应用于 `List` 和 `MarkShipped` 方法。我想保护 `Admin` 控制器定义的所有操作方法，为此，我可以将 `Authorize` 属性应用于控制器类，这样授权策略就会应用于该类包含的所有操作方法，如列表 12-7 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
using System.Linq;
using Microsoft.AspNetCore.Authorization;
namespace SportsStore.Controllers {
[Authorize]
public class AdminController : Controller {
private IProductRepository repository;
public AdminController(IProductRepository repo) {
repository = repo;
}
public ViewResult Index() => View(repository.Products);
public ViewResult Edit(int productId) =>
View(repository.Products
.FirstOrDefault(p => p.ProductID == productId));
[HttpPost]
public IActionResult Edit(Product product) {
if (ModelState.IsValid) {
repository.SaveProduct(product);
TempData["message"] = $"{product.Name} 已保存";
return RedirectToAction("Index");
} else {
// 数据值存在问题
return View(product);
}
}
public ViewResult Create() => View("Edit", new Product());
[HttpPost]
public IActionResult Delete(int productId) {
Product deletedProduct = repository.DeleteProduct(productId);
if (deletedProduct != null) {
TempData["message"] = $"{deletedProduct.Name} 已删除";
}
return RedirectToAction("Index");
}
}
}
```

**列表 12-7** `AdminController.cs` 文件中的访问限制

## 创建账户控制器和视图

当未经身份验证的用户发送需要授权的请求时，他们会被重定向到 `/Account/Login` URL，应用程序可以使用该 URL 提示用户输入凭据。作为准备工作，我添加了一个视图模型来表示用户的凭据，方法是在 `Models/ViewModels` 文件夹中添加一个名为 `LoginModel.cs` 的类文件，并使用它来定义列表 12-8 中所示的类。

```csharp
using System.ComponentModel.DataAnnotations;
namespace SportsStore.Models.ViewModels {
public class LoginModel {
[Required]
public string Name { get; set; }
[Required]
[UIHint("password")]
public string Password { get; set; }
public string ReturnUrl { get; set; } = "/";
}
}
```

**列表 12-8** `Models/ViewModels` 文件夹中 `LoginModel.cs` 文件的内容



`Name`和`Password`属性已使用`Required`特性进行装饰，该特性利用模型验证确保已提供值。`Password`属性已使用`UIHint`特性进行装饰，以便在登录 Razor 视图中对`input`元素使用`asp-for`特性时，标记帮助器会将`type`属性设置为`password`；这样，用户输入的文本在屏幕上不可见。我将在第 24 章中描述`UIHint`特性的用法。

接下来，我向`Controllers`文件夹添加了一个名为`AccountController.cs`的类文件，并用它定义了清单 12-9 中所示的控制器。该控制器将响应发送到`/Account/Login` URL 的请求。

```
using System.Threading.Tasks;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models.ViewModels;
namespace SportsStore.Controllers {
[Authorize]
public class AccountController : Controller {
private UserManager<IdentityUser> userManager;
private SignInManager<IdentityUser> signInManager;
public AccountController(UserManager<IdentityUser> userMgr,
SignInManager<IdentityUser> signInMgr) {
userManager = userMgr;
signInManager = signInMgr;
}
[AllowAnonymous]
public ViewResult Login(string returnUrl) {
return View(new LoginModel {
ReturnUrl = returnUrl
});
}
[HttpPost]
[AllowAnonymous]
[ValidateAntiForgeryToken]
public async Task<IActionResult> Login(LoginModel loginModel) {
if (ModelState.IsValid) {
IdentityUser user =
await userManager.FindByNameAsync(loginModel.Name);
if (user != null) {
await signInManager.SignOutAsync();
if ((await signInManager.PasswordSignInAsync(user,
loginModel.Password, false, false)).Succeeded) {
return Redirect(loginModel?.ReturnUrl ?? "/Admin/Index");
}
}
}
ModelState.AddModelError("", "Invalid name or password");
return View(loginModel);
}
public async Task<IActionResult> Logout(string returnUrl = "/") {
await signInManager.SignOutAsync();
return Redirect(returnUrl);
}
}
}
清单 12-9. Controllers 文件夹中 AccountController.cs 文件的内容
```

当用户被重定向到`/Account/Login` URL 时，`Login`动作方法的 GET 版本会渲染页面的默认视图，提供一个包含浏览器在身份验证请求成功时应重定向到的 URL 的视图模型对象。

身份验证凭据被提交到`Login`方法的 POST 版本，该方法使用通过控制器构造函数接收的`UserManager<IdentityUser>`和`SignInManager<IdentityUser>`服务来验证用户身份并将其登录到系统。我将在第 28、29 和 30 章中解释这些类的工作原理，但目前只需知道：如果身份验证失败，我会创建一个模型验证错误并渲染默认视图；但如果身份验证成功，我会将用户重定向到他们在被提示输入凭据之前想要访问的 URL。

**注意**

通常，使用客户端数据验证是一个好主意。它可以减轻服务器的一些工作，并让用户立即获得关于他们提供的数据的反馈。但是，不应尝试在客户端执行身份验证，因为这通常涉及将有效凭据发送到客户端，以便用于检查用户输入的用户名和密码，或者至少信任客户端关于是否成功验证的报告。身份验证应始终在服务器端进行。

为了给`Login`方法提供要渲染的视图，我创建了`Views/Account`文件夹，并添加了一个名为`Login.cshtml`的 Razor 视图文件，其内容如清单 12-10 所示。

```
@model LoginModel
@{
ViewBag.Title = "Log In";
Layout = "_AdminLayout";
}

<div class="bg-primary panel-body"><h4>Log In</h4></div>

<div asp-validation-summary="All" class="text-danger"></div>

<form asp-action="Login" asp-controller="Account" method="post">
    <input type="hidden" asp-for="ReturnUrl" />
    <div class="form-group">
        <label asp-for="Name"></label>
        <div><span asp-validation-for="Name" class="text-danger"></span></div>
        <input asp-for="Name" class="form-control" />
    </div>
    <div class="form-group">
        <label asp-for="Password"></label>
        <div><span asp-validation-for="Password" class="text-danger"></span></div>
        <input asp-for="Password" class="form-control" />
    </div>
    <div class="text-center">
        <button class="btn btn-primary" type="submit">Log In</button>
    </div>
</form>
清单 12-10. Views/Account 文件夹中 Login.cshtml 文件的内容
```

最后一步是修改共享的管理布局，添加一个按钮，通过向`Logout`动作发送请求来注销当前用户，如清单 12-11 所示。这是一个有用的功能，可以更轻松地测试应用程序，否则你需要清除浏览器的 cookie 才能返回到未认证状态。

```
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.css" />
    <style>
        .input-validation-error {
            border-color: red;
            background-color: #fee;
        }
    </style>
</head>
<body>
    <div class="bg-primary panel-body"><h4>@ViewBag.Title</h4></div>
    <div class="text-right" style="padding: 10px;">
        <form asp-action="Logout" asp-controller="Account" method="post">
            <button type="submit" class="btn btn-danger">Log Out</button>
        </form>
    </div>
    @if (TempData["message"] != null) {
        <div class="alert alert-success">@TempData["message"]</div>
    }
    @RenderBody()
</body>
</html>
清单 12-11. 在 _AdminLayout.cshtml 文件中添加注销按钮
```

## 测试安全策略

一切就绪，你可以通过启动应用程序并请求`/Admin/Index` URL 来测试安全策略。由于你当前未通过身份验证，并且试图访问需要授权的动作，你的浏览器将被重定向到`/Account/Login` URL。输入`Admin`和`Secret123$`作为用户名和密码并提交表单。`Account`控制器将使用添加到 Identity 数据库中的种子数据检查你提供的凭据，并——假设你输入了正确的详细信息——验证你的身份，然后将你重定向回`/Admin/Index` URL，现在你可以访问该 URL 了。图 12-1 说明了这个过程。

![A338050_7_En_12_Fig1_HTML.jpg](img/A338050_7_En_12_Fig1_HTML.jpg)

**图 12-1.** 管理身份验证/授权过程

### 部署应用程序

SportsStore 应用程序的所有特性和功能都已就绪，现在是时候准备应用程序并将其部署到生产环境了。ASP.NET Core MVC 应用程序有许多托管选项可用，我在本章中使用的是 Microsoft Azure 平台，我选择它是因为它来自 Microsoft，并且提供免费帐户，这意味着你可以全程跟随 SportsStore 示例，即使你不想为自己的项目使用 Azure。

**注意**

你需要一个 Azure 帐户来完成本节内容。如果你没有，可以在[`http://azure.microsoft.com`](http://azure.microsoft.com)创建一个免费帐户。

## 创建数据库

起点是创建 SportsStore 应用程序在生产环境中将使用的数据库。这可以作为 Visual Studio 部署过程的一部分来完成，但这会陷入先有鸡还是先有蛋的困境，因为你需要先知道数据库的连接字符串才能部署，而部署过程正是创建数据库的过程。

**注意**

Azure 门户经常随着 Microsoft 添加新功能和修订现有功能而变化。本节中的说明在我编写时是准确的，但当你阅读时，所需的步骤可能略有变化。基本方法应该仍然相同，但数据字段的名称和步骤的确切顺序可能需要一些尝试才能获得正确的结果。

最简单的方法是使用你的 Azure 帐户登录[`http://portal.azure.com`](http://portal.azure.com)并手动创建数据库。登录后，选择 SQL 数据库资源类别，然后单击“添加”按钮以创建新数据库。



### 数据库创建与配置

### 创建第一个数据库

对于第一个数据库，输入名称`products`。点击“Configure Required Settings”链接，然后点击“Create a New Server”链接。输入一个新的服务器名称（该名称在 Azure 中必须唯一），并选择数据库管理员用户名和密码。我输入的服务器名称为`sportsstorecore2db`，管理员名称为`sportsstoreadmin`，密码为`Secret123$`。您必须使用不同的服务器名称，我建议您使用更强大的密码。为您的数据库选择一个位置；点击“Select”按钮关闭选项，然后点击“Create”按钮创建数据库本身。Azure 将需要几分钟时间执行创建过程，之后该数据库将出现在“SQL Databases”资源类别中。

### 创建第二个数据库

创建另一个 SQL 服务器，这次输入名称`identity`。您可以使用刚才创建的数据库服务器，而不是创建新的服务器。结果是 Azure 托管了两个 SQL Server 数据库，详细信息如表 12-1 所示。您将拥有不同的数据库服务器名称，并且理想情况下使用更好的密码。

**表 12-1. SportsStore 应用程序的 Azure 数据库**

| 数据库名称 | 服务器名称 | 管理员 | 密码 |
| --- | --- | --- | --- |
| `products` | `sportsstorecore2db` | `sportsstoreadmin` | `Secret123$` |
| `identity` | `sportsstorecore2db` | `sportsstoreadmin` | `Secret123$` |

### 打开防火墙访问以进行配置

我需要用数据库模式填充数据库，最简单的方法是通过打开 Azure 防火墙访问，以便我可以从开发机器上运行 Entity Framework Core 命令。

在“SQL Databases”资源类别中选择任一数据库，点击“Tools”按钮，然后点击“Open in Visual Studio”链接。现在点击“Configure Your Firewall”链接，点击“Add Client IP”按钮，然后点击“Save”。这将允许您当前的 IP 地址访问数据库服务器并执行配置命令。（您可以通过点击“Open In Visual Studio”按钮检查数据库模式，该按钮将打开 Visual Studio 并使用 SQL Server 对象资源管理器检查数据库。）

### 获取连接字符串

我很快将需要新数据库的连接字符串。当您在“SQL Databases”资源类别中点击数据库时，Azure 通过“Show Database Connection Strings”链接提供此信息。连接字符串针对不同的开发平台提供，而.NET 应用程序需要的是 ADO.NET 字符串。以下是 Azure 门户为`products`数据库提供的连接字符串：

```
Server=tcp:sportsstorecore2db.database.windows.net,1433;Initial Catalog=products;Persist Security Info=False;User ID={your_username};Password={your_password};MultipleActiveResultSets=True;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;
```

您将看到不同的配置选项，具体取决于 Azure 如何配置您的数据库。请注意，用户名和密码有占位符（我已用粗体标记），在您使用连接字符串配置应用程序时必须更改这些占位符。

### 准备应用程序

在部署应用程序之前，我需要做一些基本准备工作，使其为生产环境做好准备。在接下来的部分中，我将更改错误显示方式并设置数据库的生产连接字符串。

### 创建错误控制器和视图

目前，应用程序配置为使用开发人员友好的错误页面，这些页面在出现问题时提供有用的信息。这些信息不是最终用户应该看到的，因此我向`Controllers`文件夹添加了一个名为`ErrorController.cs`的类文件，并使用它来定义清单 12-12 中所示的简单控制器。

```
using Microsoft.AspNetCore.Mvc;
namespace SportsStore.Controllers {
    public class ErrorController : Controller {
        public ViewResult Error() => View();
    }
}
```

**清单 12-12. Controllers 文件夹中 ErrorController.cs 文件的内容**

该控制器定义了一个`Error`操作，该操作呈现默认视图。为了给控制器提供视图，我创建了`Views/Error`文件夹，添加了一个名为`Error.cshtml`的 Razor 视图文件，并应用了清单 12-13 中所示的标记。

```
@{
    Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Error</title>
</head>
<body>
    <h1>Error.</h1>
    <h2>An error occurred while processing your request.</h2>
</body>
</html>
```

**清单 12-13. Views/Error 文件夹中 Error.cshtml 文件的内容**

这种错误页面是最后的手段，最好保持尽可能简单，不要依赖共享视图、视图组件或其他丰富功能。在这种情况下，我禁用了共享布局并定义了一个简单的 HTML 文档，该文档说明发生了错误，但不提供任何有关发生了什么的信息。

### 定义生产数据库设置

下一步是创建一个文件，该文件将在生产环境中为应用程序提供数据库连接字符串。我向 SportsStore 项目添加了一个名为`appsettings.production.json`的新 ASP.NET 配置文件，并添加了清单 12-14 中所示的内容。

> **提示：** 解决方案资源管理器将此文件嵌套在`appsettings.json`文件列表中，如果您以后想再次编辑该文件，则需要展开它。

```
{
    "Data": {
        "SportStoreProducts": {
            "ConnectionString": "Server=tcp:sportsstorecore2db.database.windows.net,1433;Initial Catalog=products;Persist Security Info=False;User ID={your_username};Password={your_password};MultipleActiveResultSets=True;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;"
        },
        "SportStoreIdentity": {
            "ConnectionString": "Server=tcp:sportsstorecore2db.database.windows.net,1433;Initial Catalog=identity;Persist Security Info=False;User ID={your_username};Password={your_password};MultipleActiveResultSets=True;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;"
        }
    }
}
```

**清单 12-14. appsettings.production.json 文件的内容**

这个文件很难阅读，因为连接字符串不能跨多行拆分。该文件的内容复制了`appsettings.json`文件的连接字符串部分，但使用了 Azure 连接字符串。（记得替换用户名和密码占位符。）我还将`MultipleActiveResultSets`设置为`True`，这允许多个并发查询，并避免了在执行复杂 LINQ 查询应用程序数据时出现的常见错误条件。

> **注意：** 在将用户名和密码插入连接字符串时，请移除大括号字符，以便最终得到`Password=MyPassword`而不是`Password={MyPassword}`。

## 配置应用程序

现在我可以更改`Startup`类，以便应用程序在生产环境中表现不同。清单 12-15 显示了我所做的更改。



```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using SportsStore.Models;
using Microsoft.Extensions.Configuration;
using Microsoft.EntityFrameworkCore;
using Microsoft.AspNetCore.Identity;

namespace SportsStore {
    public class Startup {
        public Startup(IConfiguration configuration) =>
            Configuration = configuration;
        public IConfiguration Configuration { get; }

        public void ConfigureServices(IServiceCollection services) {
            services.AddDbContext<SportStoreDbContext>(options =>
                options.UseSqlServer(
                    Configuration["Data:SportStoreProducts:ConnectionString"]));
            services.AddDbContext<AppIdentityDbContext>(options =>
                options.UseSqlServer(
                    Configuration["Data:SportStoreIdentity:ConnectionString"]));
            services.AddIdentity<IdentityUser, IdentityRole>()
                .AddEntityFrameworkStores<AppIdentityDbContext>()
                .AddDefaultTokenProviders();
            services.AddTransient<IProductRepository, EFProductRepository>();
            services.AddScoped<ShoppingCart>(sp => SessionCart.GetCart(sp));
            services.AddSingleton<IHttpContextAccessor, HttpContextAccessor>();
            services.AddTransient<IOrderRepository, EFOrderRepository>();
            services.AddMvc();
            services.AddMemoryCache();
            services.AddSession();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
            if (env.IsDevelopment()) {
                app.UseDeveloperExceptionPage();
                app.UseStatusCodePages();
            } else {
                app.UseExceptionHandler("/Error");
            }
            app.UseStaticFiles();
            app.UseSession();
            app.UseAuthentication();
            app.UseMvc(routes => {
                routes.MapRoute(name: "Error", template: "Error",
                    defaults: new { controller = "Error", action = "Error" });
                routes.MapRoute(name: null,
                    template: "{category}/Page{productPage:int}",
                    defaults: new { controller = "Product", action = "List" }
                );
                routes.MapRoute(name: null, template: "Page{productPage:int}",
                    defaults: new { controller = "Product",
                        action = "List", productPage = 1 }
                );
                routes.MapRoute(name: null, template: "{category}",
                    defaults: new { controller = "Product",
                        action = "List", productPage = 1 }
                );
                routes.MapRoute(name: null, template: "",
                    defaults: new { controller = "Product",
                        action = "List", productPage = 1 });
                routes.MapRoute(name: null, template: "{controller}/{action}/{id?}");
            });
            //SeedData.EnsurePopulated(app);
            //IdentitySeedData.EnsurePopulated(app);
        }
    }
}
```
清单 12-15. 在`Startup.cs`文件中配置应用程序

`IHostingEnvironment`接口用于提供应用程序运行环境的信息，例如开发或生产环境。当托管环境设置为`Production`时，ASP.NET Core 将加载`appsettings.production.json`文件及其内容，以覆盖`appsettings.json`中的设置，这意味着 Entity Framework Core 将连接到 Azure 数据库而不是 LocalDB。有许多选项可用于在不同环境中定制应用程序的配置，我将在第 14 章中解释。

我还注释掉了用于种子数据库的语句，我将在“管理数据库种子”部分解释这些内容。

### 应用数据库迁移

为了使用应用程序所需的架构设置数据库，请打开一个新的命令提示符或 PowerShell 窗口，并导航到`SportsStore`项目目录。设置环境以使`dotnet`命令行工具使用 Azure 的连接字符串需要设置一个环境变量。如果您使用 PowerShell，请使用以下命令设置环境变量：

```powershell
$env:ASPNETCORE_ENVIRONMENT="Production"
```

如果您使用命令提示符，请使用以下命令设置环境变量：

```cmd
set ASPNETCORE_ENVIRONMENT=Production
```

在`SportsStore`项目文件夹中运行以下命令，将项目中的迁移应用到 Azure 数据库：

```cmd
dotnet ef database update --context ApplicationDbContext
dotnet ef database update --context AppIdentityDbContext
```

环境变量指定用于获取数据库连接字符串的托管环境。如果这些命令不起作用，请确保您已按照本章前面所述配置了 Azure 防火墙以允许访问您的开发机器，并且已正确复制和修改了连接字符串。

### 管理数据库种子

在清单 12-15 中，我注释掉了`Startup`类中用于种子数据库的语句。我这样做是因为上一节中用于将迁移应用到数据库的 Entity Framework Core 命令依赖于`Startup`类设置的服务，这意味着如果启用了这些语句，种子数据库的代码将在应用迁移之前被调用，这将导致错误并阻止迁移工作。这在设置数据库时没有造成问题。对于`products`数据库，这是因为`SeedData.EnsurePopulated`方法在种子数据之前应用了迁移，并且直到我将迁移应用到数据库之后，我才将 Identity 种子数据添加到应用程序中。

对于生产环境，我想采用不同的方法来种子数据。对于用户帐户，我将在有登录尝试时使用管理员帐户填充数据库。我将向管理工具添加一个用于种子产品数据库的功能，以便生产系统可以根据需要填充测试数据或留空以用于真实数据。

> **注意**：在生产系统中种子认证数据应谨慎进行，您的应用程序应使用第 28、29 和 30 章中描述的功能，在应用程序部署后尽快更改密码。

#### 种子 Identity 数据

更改用户数据种子方式的第一步是简化`IdentitySeedData`类中的代码，如清单 12-16 所示。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Identity;
using Microsoft.Extensions.DependencyInjection;
using System.Threading.Tasks;

namespace SportsStore.Models {
    public static class IdentitySeedData {
        private const string adminUser = "Admin";
        private const string adminPassword = "Secret123$";

        public static async Task EnsurePopulated(UserManager<IdentityUser> userManager) {
            IdentityUser user = await userManager.FindByIdAsync(adminUser);
            if (user == null) {
                user = new IdentityUser("Admin");
                await userManager.CreateAsync(user, adminPassword);
            }
        }
    }
}
```
清单 12-16. 在`Models`文件夹的`IdentitySeedData.cs`文件中简化代码

`EnsurePopulated`方法不再自行获取`UserManager<IdentityUser>`服务，而是将对象作为参数接收。这使我能够将数据库种子集成到`AccountController`类中，如清单 12-17 所示。

```csharp
using System.Threading.Tasks;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models.ViewModels;
using SportsStore.Models;

namespace SportsStore.Controllers {
    [Authorize]
    public class AccountController : Controller {
        private UserManager<IdentityUser> userManager;
        private SignInManager<IdentityUser> signInManager;

        public AccountController(UserManager<IdentityUser> userMgr,
                SignInManager<IdentityUser> signInMgr) {
            userManager = userMgr;
            signInManager = signInMgr;
            IdentitySeedData.EnsurePopulated(userMgr).Wait();
        }

        // ...为简洁起见，省略了其他方法...
    }
}
```
清单 12-17. 在`Controllers`文件夹的`AccountController.cs`文件中种子数据



这些更改将确保每次创建 `AccountController` 对象来处理 HTTP 请求时，都会对 Identity 数据库进行种子数据填充。当然，这并非理想方案，但目前没有更好的方法来填充数据库。这种方法虽然会带来一些额外的数据库查询开销，但能确保应用程序在生产环境和开发环境中都能进行管理。

### 填充产品数据

对于产品数据，我计划向管理员提供一个按钮，当数据库为空时，点击该按钮即可填充数据。第一步是修改种子数据填充代码，使其使用一个接口，该接口允许通过控制器访问服务，而不是通过 `Startup` 类，如清单 12-18 所示。我还注释掉了自动应用任何待处理迁移的语句，因为该操作可能导致数据丢失，在生产系统中应极其谨慎地使用。

```
using System.Linq;
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.EntityFrameworkCore;
using System;
namespace SportsStore.Models {
public static class SeedData {
public static void EnsurePopulated(IServiceProvider services) {
ApplicationDbContext context =
services.GetRequiredService();
//context.Database.Migrate();
if (!context.Products.Any()) {
context.Products.AddRange(
// ...为简洁起见，省略了语句...
);
context.SaveChanges();
}
}
}
}
清单 12-18. 在 Models 文件夹的 SeedData.cs 文件中准备手动填充
```

下一步是更新 `Admin` 控制器，添加一个用于触发填充操作的动作方法，如清单 12-19 所示。

```
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
using System.Linq;
using Microsoft.AspNetCore.Authorization;
namespace SportsStore.Controllers {
[Authorize]
public class AdminController : Controller {
private IProductRepository repository;
public AdminController(IProductRepository repo) {
repository = repo;
}
public ViewResult Index() => View(repository.Products);
// ...为简洁起见，省略了其他方法...
[HttpPost]
public IActionResult SeedDatabase() {
SeedData.EnsurePopulated(HttpContext.RequestServices);
return RedirectToAction(nameof(Index));
}
}
}
清单 12-19. 在 Controllers 文件夹的 AdminController.cs 文件中填充数据库
```

新的动作方法使用了 `HttpPost` 特性进行修饰，以便能够通过 POST 请求进行定位。数据库填充完成后，它会将浏览器重定向到 `Index` 动作方法。剩下的工作就是创建一个用于填充数据库的按钮，该按钮将在数据库为空时显示，如清单 12-20 所示。

```
@model IEnumerable
@{
ViewBag.Title = "所有产品";
Layout = "_AdminLayout";
}
@if (Model.Count() == 0) {

填充数据库

} else {

ID
名称
价格
操作

@foreach (var item in Model) {

@item.ProductID
@item.Name
@item.Price.ToString("c")

编辑

删除

}

}

添加产品

清单 12-20. 在 Views/Admin 文件夹的 Index.cshtml 文件中添加按钮
```

### 部署应用程序

要部署应用程序，请在解决方案资源管理器中右键单击 SportsStore 项目（是项目，不是解决方案），然后从弹出菜单中选择“发布”。Visual Studio 将为您提供发布方法的选择，如图 12-2 所示。

#### 部署失败时从何处入手

部署失败的最常见原因是连接字符串，要么是因为未从 Azure 正确复制，要么是因为在插入用户名和密码时编辑错误。如果部署失败，请从连接字符串入手。如果在“应用数据库迁移”部分执行 `dotnet ef database update` 命令时未获得预期结果，则部署将会失败。如果命令有效但部署失败，请确保已设置环境变量，因为您可能正在准备本地数据库，而不是云中的数据库。

![A338050_7_En_12_Fig2_HTML.jpg](img/A338050_7_En_12_Fig2_HTML.jpg)

图 12-2. 选择发布方法

选择“Microsoft Azure App Service”选项，并确保选中“新建”（“选择现有”选项用于更新已部署的应用程序）。系统将提示您提供部署的详细信息。首先单击“添加帐户”并输入您的 Azure 凭据。

输入凭据后，您可以为已部署的应用程序选择一个名称，并输入服务的详细信息。这些详细信息取决于您拥有的 Azure 帐户类型、您要部署到的区域以及您需要的部署服务，如图 12-3 所示。

![A338050_7_En_12_Fig3_HTML.jpg](img/A338050_7_En_12_Fig3_HTML.jpg)

图 12-3. 创建新的 Azure 应用服务

配置好服务后，单击“创建”按钮。服务设置完成后，系统将提示您查看发布操作的摘要，该操作会将应用程序发送到托管服务，如图 12-4 所示。

![A338050_7_En_12_Fig4_HTML.jpg](img/A338050_7_En_12_Fig4_HTML.jpg)

图 12-4. 服务发布摘要

单击“发布”按钮开始部署过程。您可以通过选择 Visual Studio 的“视图”➤“其他窗口”菜单中的“Web 发布活动”来查看发布进度的详细信息。请耐心等待此过程，因为将项目中的所有文件发送到 Azure 服务可能需要一些时间。后续更新会更快，因为只会传输修改过的文件。

部署完成后，Visual Studio 将为已部署的应用程序打开一个新的浏览器窗口。由于产品数据库为空，您将看到如图 12-5 所示的布局。

![A338050_7_En_12_Fig5_HTML.jpg](img/A338050_7_En_12_Fig5_HTML.jpg)

图 12-5. 已部署应用程序的初始状态

导航到 `/Admin/Index` URL，并使用用户名 `Admin` 和密码 `Secret123$` 进行身份验证。Identity 数据库将按需填充，使您能够登录到应用程序的管理部分，如图 12-6 所示。

![A338050_7_En_12_Fig6_HTML.jpg](img/A338050_7_En_12_Fig6_HTML.jpg)

图 12-6. 管理界面

单击“填充数据库”按钮以填充产品数据库，这将产生如图 12-7 所示的结果。然后，您可以导航回应用程序的根 URL 并正常使用它。

![A338050_7_En_12_Fig7_HTML.jpg](img/A338050_7_En_12_Fig7_HTML.jpg)

图 12-7. 已填充的数据库

## 总结



