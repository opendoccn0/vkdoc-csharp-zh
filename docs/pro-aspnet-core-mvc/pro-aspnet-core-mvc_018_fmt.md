# 硬编码管理员账户的详细信息

通常需要硬编码管理员账户的详细信息，以便在应用程序部署后能够登录并开始管理。执行此操作时，必须记住更改所创建账户的密码。有关如何使用 `Identity` 更改密码的详细信息，请参阅第 28 章。

## 创建并应用数据库迁移

所有组件均已就位，现在可以使用 Entity Framework Core 的迁移功能来定义架构并将其应用到数据库。打开包管理器控制台并运行以下命令来创建迁移：

```
Add-Migration Initial -Context AppIdentityDbContext
```

与之前的数据库命令相比，重要的区别在于我使用了 `-Context` 选项来指定我想要操作的数据库所关联的上下文类的名称，即 `AppIdentityDbContext`。当应用程序中有多个数据库时，确保你正在操作正确的数据库至关重要。

一旦 Entity Framework Core 生成了初始迁移，运行以下命令来创建数据库并执行迁移命令：

```
Update-Database -Context AppIdentityDbContext
```

结果将创建一个名为 `Identity` 的新 LocalDB 数据库，你可以使用 Visual Studio SQL Server 对象资源管理器进行检查。

## 应用基本授权策略

现在我已经安装并配置了 ASP.NET Core Identity，我可以对想要保护的应用程序部分应用授权策略。我将使用最基本的授权策略，即允许任何经过身份验证的用户访问。尽管这在真实应用程序中也可能是一个有用的策略，但也有用于创建更细粒度授权控制的选项（如第 28 章至第 30 章所述），但由于 SportsStore 应用程序只有一个用户，区分匿名请求和经过身份验证的请求就足够了。

`Authorize` 属性用于限制对操作方法的访问，在清单 12-6 中，你可以看到我使用该属性来保护 `Order` 控制器中的管理操作。

```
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
清单 12-6. 在 OrderController.cs 文件中限制访问
```

我不想阻止未经身份验证的用户访问 `Order` 控制器中的其他操作方法，因此我只将 `Authorize` 属性应用于 `List` 和 `MarkShipped` 方法。我想保护 `Admin` 控制器定义的所有操作方法，可以通过将 `Authorize` 属性应用于控制器类来实现，这样它就会将授权策略应用于其包含的所有操作方法，如清单 12-7 所示。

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
// 数据值有问题
return View(product);
}
}
public ViewResult Create() => View("Edit", new Product());
[HttpPost]
public IActionResult Delete(int productId) {
Product deletedProduct = repository.DeleteProduct(productId);
if (deletedProduct != null) {
TempData["message"] = $"{deletedProduct.Name} 已被删除";
}
return RedirectToAction("Index");
}
}
}
清单 12-7. 在 AdminController.cs 文件中限制访问
```

## 创建账户控制器和视图

当未经身份验证的用户发送需要授权的请求时，他们会被重定向到 `/Account/Login` URL，应用程序可以使用该 URL 提示用户输入其凭据。作为准备工作，我通过向 `Models/ViewModels` 文件夹添加一个名为 `LoginModel.cs` 的类文件，并使用它来定义清单 12-8 中所示的类，添加了一个视图模型来表示用户的凭据。

```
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
清单 12-8. Models/ViewModels 文件夹中 LoginModel.cs 文件的内容
```

## 身份验证与授权实现

`Name` 和 `Password` 属性已使用 `Required` 属性进行修饰，该属性使用模型验证来确保已提供值。`Password` 属性已使用 `UIHint` 属性进行修饰，这样当我在登录 Razor 视图中的 `input` 元素上使用 `asp-for` 属性时，标记帮助程序会将 `type` 属性设置为 `password`；这样，用户输入的文本就不会在屏幕上可见。我在第 24 章中描述了 `UIHint` 属性的使用。

接下来，我向 `Controllers` 文件夹添加了一个名为 `AccountController.cs` 的类文件，并使用它来定义清单 12-9 中所示的控制器。该控制器将响应发送到 `/Account/Login` URL 的请求。

```csharp
using System.Threading.Tasks;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models.ViewModels;
namespace SportsStore.Controllers {
[Authorize]
public class AccountController : Controller {
private UserManager userManager;
private SignInManager signInManager;
public AccountController(UserManager userMgr,
SignInManager signInMgr) {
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
public async Task Login(LoginModel loginModel) {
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
public async Task Logout(string returnUrl = "/") {
await signInManager.SignOutAsync();
return Redirect(returnUrl);
}
}
}
```

**清单 12-9：`Controllers` 文件夹中 `AccountController.cs` 文件的内容**

当用户被重定向到 `/Account/Login` URL 时，`Login` 动作方法的 GET 版本会渲染页面的默认视图，并提供一个视图模型对象，该对象包含如果身份验证请求成功，浏览器应重定向到的 URL。

身份验证凭据会提交给 `Login` 方法的 POST 版本，该方法使用通过控制器构造函数接收的 `UserManager<IdentityUser>` 和 `SignInManager<IdentityUser>` 服务来验证用户身份并将其登录到系统。我将在第 28 章至第 30 章中解释这些类的工作原理，但目前只需知道：如果身份验证失败，我会创建一个模型验证错误并渲染默认视图；但如果身份验证成功，我会将用户重定向到他们在被提示输入凭据之前想要访问的 URL。

**警告**

通常，使用客户端数据验证是一个好主意。它可以减轻服务器的一些工作负担，并让用户立即获得关于他们提供的数据的反馈。但是，你不应该尝试在客户端执行身份验证，因为这通常涉及将有效的凭据发送到客户端，以便它们可以用来检查用户输入的用户名和密码，或者至少信任客户端关于它们是否成功通过身份验证的报告。身份验证应始终在服务器端进行。

为了给 `Login` 方法提供一个可渲染的视图，我创建了 `Views/Account` 文件夹，并添加了一个名为 `Login.cshtml` 的 Razor 视图文件，其内容如清单 12-10 所示。

```cshtml
@model LoginModel
@{
ViewBag.Title = "Log In";
Layout = "_AdminLayout";
}

<h1 class="text-center">Log In</h1>
```

**清单 12-10：`Views/Account` 文件夹中 `Login.cshtml` 文件的内容**

最后一步是修改共享的管理布局，添加一个按钮，通过向 `Logout` 动作发送请求来注销当前用户，如清单 12-11 所示。这是一个有用的功能，可以更轻松地测试应用程序，否则你需要清除浏览器的 cookie 才能返回到未认证状态。

```cshtml
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.Title</title>
    <link href="~/lib/bootstrap/dist/css/bootstrap.min.css" rel="stylesheet" />
    <link href="~/lib/font-awesome/css/font-awesome.min.css" rel="stylesheet" />
    <style>
        .input-validation-error { border-color: red; background-color: #fee ; }
    </style>
</head>
<body>
    <div class="bg-dark text-white p-2">
        <span class="navbar-brand ml-2">SPORTS STORE</span>
        <div class="text-right">
            <a class="btn btn-sm btn-primary" asp-action="Logout" asp-controller="Account">Log Out</a>
        </div>
    </div>
    <div class="m-2">
        @if (TempData["message"] != null) {
            <div class="alert alert-success">@TempData["message"]</div>
        }
        @RenderBody()
    </div>
</body>
</html>
```

**清单 12-11：在 `_AdminLayout.cshtml` 文件中添加注销按钮**

## 测试安全策略

一切就绪，你可以通过启动应用程序并请求 `/Admin/Index` URL 来测试安全策略。由于你当前未通过身份验证，且试图访问需要授权的操作，浏览器将被重定向到 `/Account/Login` URL。输入 `Admin` 和 `Secret123$` 作为用户名和密码，然后提交表单。`Account` 控制器将检查你提供的凭据是否与添加到 Identity 数据库中的种子数据匹配——假设你输入了正确的详细信息——验证你的身份，并将你重定向回 `/Account/Login` URL，现在你已拥有访问权限。图 12-1 说明了此过程。

![A338050_6_En_12_Fig1_HTML.jpg](img/A338050_6_En_12_Fig1_HTML.jpg)

**图 12-1. 管理身份验证/授权过程**

## 部署应用程序

SportsStore 应用程序的所有特性和功能都已就绪，现在是时候准备应用程序并将其部署到生产环境了。ASP.NET Core MVC 应用程序有许多托管选项可供选择，我在本章中使用的是 Microsoft Azure 平台。我选择它是因为它来自 Microsoft，并且提供免费账户，这意味着即使你不想在自己的项目中使用 Azure，也可以全程跟随 SportsStore 示例进行操作。

> **注意**：你需要一个 Azure 账户来完成本节内容。如果没有，你可以在[`http://azure.microsoft.com`](http://azure.microsoft.com)创建一个免费账户。