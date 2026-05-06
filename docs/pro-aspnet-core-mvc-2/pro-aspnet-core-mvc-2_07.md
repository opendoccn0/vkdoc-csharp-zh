# 10. SportsStore：完成购物车

在本章中，我继续构建 SportsStore 示例应用。在上一章中，我添加了对购物车的基本支持，现在我将改进并完善该功能。

## 使用服务优化购物车模型

我在上一章中定义了一个 `Cart` 模型类，并演示了如何使用会话功能存储它，从而允许用户构建一组要购买的产品。管理 `Cart` 类持久化的责任落在了 `Cart` 控制器上，它显式定义了获取和存储 `Cart` 对象的方法。

这种方法的问题在于，我必须在任何使用 `Cart` 对象的组件中重复获取和存储 `Cart` 对象的代码。在本节中，我将使用 ASP.NET Core 核心的服务功能来简化 `Cart` 对象的管理方式，使 `Cart` 控制器等各个组件无需直接处理这些细节。

服务最常用于向依赖它们的组件隐藏接口的实现细节。你在为 `IProductRepository` 接口创建服务时已经看到了一个例子，这让我可以无缝地用 Entity Framework Core 仓库替换虚假仓库类。但服务也可以用来解决许多其他问题，并且可以用来塑造和重塑应用程序，即使你正在处理像 `Cart` 这样的具体类也是如此。

### 创建存储感知的购物车类



### 优化 `Cart` 类使用方式的第一步

优化`Cart`类使用方式的第一步是创建一个子类，该子类知道如何使用会话状态来存储自身。我在`Models`文件夹中添加了一个名为`SessionCart.cs`的类文件，并用它来定义清单 10-1 中所示的类。

```csharp
using System;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Newtonsoft.Json;
using SportsStore.Infrastructure;
namespace SportsStore.Models {
public class SessionCart: Cart {
public static Cart GetCart(IServiceProvider services) {
ISession session = services.GetRequiredService<IHttpContextAccessor>()?
.HttpContext.Session;
SessionCart cart = session?.GetJson<SessionCart>("Cart")
?? new SessionCart();
cart.Session = session;
return cart;
}
[JsonIgnore]
public ISession Session { get; set; }
public override void AddItem(Product product, int quantity) {
base.AddItem(product, quantity);
Session.SetJson("Cart", this);
}
public override void RemoveLine(Product product) {
base.RemoveLine(product);
Session.SetJson("Cart", this);
}
public override void Clear() {
base.Clear();
Session.Remove("Cart");
}
}
}
```

**清单 10-1：`Models`文件夹中`SessionCart.cs`文件的内容**

`SessionCart`类继承自`Cart`类，并重写了`AddItem`、`RemoveLine`和`Clear`方法，以便它们先调用基类实现，然后使用我在第 9 章中定义的`ISession`接口上的扩展方法将会话更新后的状态存储起来。静态方法`GetCart`是一个工厂方法，用于创建`SessionCart`对象，并为它们提供`ISession`对象，以便它们能够自行存储。

获取`ISession`对象有点复杂。我必须获取`IHttpContextAccessor`服务的一个实例，该服务使我能够访问`HttpContext`对象，进而提供`ISession`。之所以需要这种间接方法，是因为会话不是作为常规服务提供的。

### 注册服务

下一步是为`Cart`类创建一个服务。我的目标是使用`SessionCart`对象来满足对`Cart`对象的请求，这些对象将无缝地自行存储。你可以在清单 10-2 中看到我是如何创建该服务的。

```csharp
...
public void ConfigureServices(IServiceCollection services) {
services.AddDbContext<ApplicationDbContext>(options =>
options.UseSqlServer(
Configuration["Data:SportStoreProducts:ConnectionString"]));
services.AddTransient<IProductRepository, EFProductRepository>();
services.AddScoped(sp => SessionCart.GetCart(sp));
services.AddSingleton<IHttpContextAccessor, HttpContextAccessor>();
services.AddMvc();
services.AddMemoryCache();
services.AddSession();
}
...
```

**清单 10-2：在`SportsStore`文件夹的`Startup.cs`文件中创建`Cart`服务**

`AddScoped`方法指定应使用同一个对象来满足对`Cart`实例的相关请求。请求如何关联是可以配置的，但默认情况下，这意味着处理同一 HTTP 请求的组件所需的任何`Cart`都将收到同一个对象。

我没有像为存储库那样为`AddScoped`方法提供类型映射，而是指定了一个 lambda 表达式，该表达式将被调用来满足`Cart`请求。该表达式接收已注册的服务集合，并将该集合传递给`SessionCart`类的`GetCart`方法。结果是，对`Cart`服务的请求将通过创建`SessionCart`对象来处理，这些对象在修改时会将会话数据序列化。

我还使用`AddSingleton`方法添加了一个服务，该方法指定应始终使用同一个对象。我创建的服务告诉 MVC，在需要`IHttpContextAccessor`接口的实现时，使用`HttpContextAccessor`类。需要此服务，以便我能够在清单 10-1 的`SessionCart`类中访问当前会话。

### 简化购物车控制器

创建此类服务的好处在于，它允许我简化使用`Cart`对象的控制器。在清单 10-3 中，我重新设计了`CartController`类，以利用新的服务。

```csharp
using System.Linq;
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
using SportsStore.Models.ViewModels;
namespace SportsStore.Controllers {
public class CartController : Controller {
private IProductRepository repository;
private Cart cart;
public CartController(IProductRepository repo, Cart cartService) {
repository = repo;
cart = cartService;
}
public ViewResult Index(string returnUrl) {
return View(new CartIndexViewModel {
Cart = cart,
ReturnUrl = returnUrl
});
}
public RedirectToActionResult AddToCart(int productId, string returnUrl) {
Product product = repository.Products
.FirstOrDefault(p => p.ProductID == productId);
if (product != null) {
cart.AddItem(product, 1);
}
return RedirectToAction("Index", new { returnUrl });
}
public RedirectToActionResult RemoveFromCart(int productId,
string returnUrl) {
Product product = repository.Products
.FirstOrDefault(p => p.ProductID == productId);
if (product != null) {
cart.RemoveLine(product);
}
return RedirectToAction("Index", new { returnUrl });
}
}
}
```

**清单 10-3：在`Controllers`文件夹的`CartController.cs`文件中使用`Cart`服务**

`CartController`类通过声明一个构造函数参数来表明它需要一个`Cart`对象，这使我能够移除从会话中读取和写入数据的方法以及编写更新所需的步骤。结果是一个更简单的控制器，它专注于其在应用程序中的角色，而无需担心`Cart`对象是如何创建或持久化的。而且，由于服务在整个应用程序中都是可用的，任何组件都可以使用相同的技术获取用户的购物车。

## 完成购物车功能

现在我已经引入了`Cart`服务，是时候通过添加两个新功能来完成购物车功能了。第一个功能将允许客户从购物车中移除商品。第二个功能将在页面顶部显示购物车摘要。

### 从购物车中移除商品

我已经在控制器中定义并测试了`RemoveFromCart`操作方法，因此让客户移除商品只需在视图中公开此方法即可。我将通过在购物车摘要的每一行中添加一个`Remove`按钮来实现这一点。清单 10-4 显示了对`Views/Cart/Index.cshtml`文件的更改。

```html
@model CartIndexViewModel
<h2>Your cart</h2>
<table class="table table-bordered table-striped">
<thead>
<tr>
<th>Quantity</th>
<th>Item</th>
<th class="text-right">Price</th>
<th class="text-right">Subtotal</th>
</tr>
</thead>
<tbody>
@foreach (var line in Model.Cart.Lines) {
<tr>
<td class="text-center">@line.Quantity</td>
<td class="text-left">@line.Product.Name</td>
<td class="text-right">@line.Product.Price.ToString("c")</td>
<td class="text-right">
@((line.Quantity * line.Product.Price).ToString("c"))
</td>
<td>
<form asp-action="RemoveFromCart" method="post">
<input type="hidden" name="ProductID"
value="@line.Product.ProductID" />
<input type="hidden" name="returnUrl"
value="@Model.ReturnUrl" />
<button type="submit" class="btn btn-sm btn-danger">
Remove
</button>
</form>
</td>
</tr>
}
</tbody>
<tfoot>
<tr>
<td colspan="3" class="text-right">Total:</td>
<td class="text-right">
@Model.Cart.ComputeTotalValue().ToString("c")
</td>
</tr>
</tfoot>
</table>
<div class="text-center">
<a class="btn btn-primary" href="@Model.ReturnUrl">Continue shopping</a>
</div>
```

**清单 10-4：在`Views/Cart`文件夹的`Index.cshtml`文件中引入移除按钮**

我在表格的每一行中添加了一个新列，其中包含一个`form`，带有隐藏的`input`元素，用于指定要移除的商品和返回 URL，以及一个提交表单的按钮。

你可以通过运行应用程序并向购物车添加商品来查看移除按钮的效果。请记住，购物车已经包含了移除商品的功能，你可以通过单击其中一个新按钮来测试，如图 10-1 所示。

![A338050_7_En_10_Fig1_HTML.jpg](img/A338050_7_En_10_Fig1_HTML.jpg)

**图 10-1：从购物车中移除商品**

### 添加购物车摘要小部件

我可能已经有了一个可用的购物车，但它在界面中的集成方式存在问题。客户只能通过查看购物车摘要屏幕来了解购物车中的内容。而他们只能通过向购物车添加新商品来查看购物车摘要屏幕。



为了解决这个问题，我将添加一个汇总购物车内容的小部件，该小部件可点击，以便在整个应用程序中显示购物车内容。我将采用与添加导航小部件类似的方式来实现——作为一个视图组件，其输出可以包含在 Razor 共享布局中。

### 添加 Font Awesome 包

作为购物车摘要的一部分，我将添加一个允许用户结账的按钮。我不想在按钮中显示“结账”字样，而是想使用一个购物车符号。由于我没有艺术细胞，我将使用 `Font Awesome` 包，这是一组优秀的开源图标，它们作为字体集成到应用程序中，字体中的每个字符都是一个不同的图像。您可以在 [`http://fortawesome.github.io/Font-Awesome`](http://fortawesome.github.io/Font-Awesome) 了解更多关于 `Font Awesome` 的信息，包括查看其包含的图标。

我选择了 `SportsStore` 项目，并点击了解决方案资源管理器顶部的“显示所有文件”按钮，以显示 `bower.json` 文件。然后，我将 `Font Awesome` 包添加到了 `dependencies` 部分，如清单 10-5 所示。

```json
{
"name": "asp.net",
"private": true,
"dependencies": {
"bootstrap": "4.0.0-alpha.6",
"fontawesome": "4.7.0"
}
}
```

保存 `bower.json` 文件后，Visual Studio 会使用 Bower 将 `Font Awesome` 包下载并安装到 `www/lib/fontawesome` 文件夹中。

### 创建视图组件类和视图

我在 `Components` 文件夹中添加了一个名为 `CartSummaryViewComponent.cs` 的类文件，并用它来定义清单 10-6 中所示的视图组件。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
namespace SportsStore.Components {
public class CartSummaryViewComponent : ViewComponent {
private Cart cart;
public CartSummaryViewComponent(Cart cartService) {
cart = cartService;
}
public IViewComponentResult Invoke() {
return View(cart);
}
}
}
```

这个视图组件能够利用我在本章前面创建的服务，以便接收一个 `Cart` 对象作为构造函数参数。结果是一个简单的视图组件类，它将 `Cart` 对象传递给 `View` 方法，以生成将包含在布局中的 HTML 片段。为了创建布局，我创建了 `Views/Shared/Components/CartSummary` 文件夹，并在其中添加了一个名为 `Default.cshtml` 的 Razor 视图文件，并添加了清单 10-7 中所示的标记。

```html
@model Cart

@if (Model.Lines.Count() > 0) {

Your cart:
@Model.Lines.Sum(x => x.Quantity) item(s)
@Model.ComputeTotalValue().ToString("c")

}
```

该视图显示一个带有 `Font Awesome` 购物车图标的按钮，如果购物车中有商品，则提供一个显示商品数量及其总价值的快照。现在我已经有了视图组件和视图，我可以修改共享布局，以便购物车摘要包含在应用程序控制器生成的响应中，如清单 10-8 所示。

```html

SportsStore

SPORTS STORE

@await Component.InvokeAsync("CartSummary")

@await Component.InvokeAsync("NavigationMenu")

@RenderBody()

```

您可以通过启动应用程序来查看购物车摘要。当购物车为空时，仅显示结账按钮。如果您向购物车添加商品，则会显示商品数量及其总成本，如图 10-2 所示。通过此添加，客户可以知道购物车中的内容，并有一个明确的方式从商店结账。

![A338050_7_En_10_Fig2_HTML.jpg](img/A338050_7_En_10_Fig2_HTML.jpg)

## 提交订单

我现在已经到达了 `SportsStore` 的最后一个客户功能：能够结账并完成订单。在以下部分中，我将扩展领域模型以支持从用户处捕获送货详细信息，并添加应用程序支持来处理这些详细信息。

### 创建模型类

我在 `Models` 文件夹中添加了一个名为 `Order.cs` 的类文件，并将其编辑为与清单 10-9 中所示的内容匹配。这是我用来表示客户送货详细信息的类。

```csharp
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc.ModelBinding;
namespace SportsStore.Models {
public class Order {
[BindNever]
public int OrderID { get; set; }
[BindNever]
public ICollection Lines { get; set; }
[Required(ErrorMessage = "Please enter a name")]
public string Name { get; set; }
[Required(ErrorMessage = "Please enter the first address line")]
public string Line1 { get; set; }
public string Line2 { get; set; }
public string Line3 { get; set; }
[Required(ErrorMessage = "Please enter a city name")]
public string City { get; set; }
[Required(ErrorMessage = "Please enter a state name")]
public string State { get; set; }
public string Zip { get; set; }
[Required(ErrorMessage = "Please enter a country name")]
public string Country { get; set; }
public bool GiftWrap { get; set; }
}
}
```

我使用了 `System.ComponentModel.DataAnnotations` 命名空间中的验证属性，就像我在第 2 章中所做的那样。我将在第 27 章中进一步描述验证。

我还使用了 `BindNever` 属性，它可以防止用户在 HTTP 请求中为这些属性提供值。这是模型绑定系统的一个特性，我将在第 26 章中描述；它可以阻止 MVC 使用来自 HTTP 请求的值来填充敏感或重要的模型属性。

### 添加结账流程

目标是让用户能够输入他们的送货详细信息并提交订单。首先，我需要向购物车摘要视图添加一个“结账”按钮。清单 10-10 显示了我对 `Views/Cart/Index.cshtml` 文件所做的更改。

```html
...

Continue shopping

Checkout

...
```

此更改生成了一个链接，我已将其样式设置为按钮，点击该按钮将调用 `Order` 控制器的 `Checkout` 操作方法，我将在下一节中创建该控制器。您可以在图 10-3 中看到此按钮的外观。

![A338050_7_En_10_Fig3_HTML.jpg](img/A338050_7_En_10_Fig3_HTML.jpg)

我现在需要定义 `Order` 控制器。我在 `Controllers` 文件夹中添加了一个名为 `OrderController.cs` 的类文件，并用它来定义清单 10-11 中所示的类。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
namespace SportsStore.Controllers {
public class OrderController : Controller {
public ViewResult Checkout() => View(new Order());
}
}
```



`Checkout`方法返回默认视图，并将一个新的`ShippingDetails`对象作为视图模型传递。为了创建视图，我创建了`Views/Order`文件夹，并添加了一个名为`Checkout.cshtml`的 Razor 视图文件，其标记如清单 10-12 所示。

```
@model Order
Check out now
Please enter your details, and we'll ship your goods right away!

Ship to

Name:

Address

Line 1:

Line 2:

Line 3:

City:

State:

Zip:

Country:

Options

Gift wrap these items

Listing 10-12.
The Contents of the Checkout.cshtml File in the Views/Order Folder
```

对于模型中的每个属性，我创建了一个`label`元素和一个`input`元素来捕获用户输入，并使用 Bootstrap 进行格式化。`input`元素上的`asp-for`属性由内置的标签助手处理，该助手根据指定的模型属性生成`type`、`id`、`name`和`value`属性，如第 24 章所述。

您可以通过启动应用程序、点击页面顶部的购物车按钮，然后点击结账按钮来查看新操作方法的效果，如图 10-4 所示。您也可以通过请求`/Cart/Checkout`URL 来访问此页面。

![A338050_7_En_10_Fig4_HTML.jpg](img/A338050_7_En_10_Fig4_HTML.jpg)

Figure 10-4.

The shipping details form

## 实现订单处理

我将通过将订单写入数据库来处理订单。当然，大多数电子商务网站不会仅仅止步于此，而且我也没有提供对信用卡或其他支付方式的支持。但我想将重点放在 MVC 上，因此简单的数据库条目就足够了。

### 扩展数据库

一旦第 8 章中创建的基本管道就绪，向数据库添加新类型的模型就很简单了。首先，我向数据库上下文类添加了一个新属性，如清单 10-13 所示。

```
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Design;
using Microsoft.EntityFrameworkCore.Infrastructure;
using Microsoft.Extensions.DependencyInjection;
namespace SportsStore.Models {
public class ApplicationDbContext : DbContext {
public ApplicationDbContext(DbContextOptions options)
: base(options) { }
public DbSet Products { get; set; }
public DbSet Orders { get; set; }
}
}
Listing 10-13.
Adding a Property in the ApplicationDbContext.cs File in the Models Folder
```

这一更改足以让 Entity Framework Core 创建一个数据库迁移，从而允许将`Order`对象存储在数据库中。要创建迁移，请打开一个新的命令提示符或 PowerShell 窗口，导航到 SportsStore 项目文件夹（其中包含`Startup.cs`文件），然后运行以下命令：

```
dotnet ef migrations add Orders
```

此命令指示 Entity Framework Core 获取应用程序数据模型的新快照，计算出它与先前数据库版本的差异，并生成一个名为`Orders`的新迁移。当应用程序启动时，新的迁移将自动应用，因为`SeedData`调用了 Entity Framework Core 提供的`Migrate`方法。

### 重置数据库

当您频繁更改模型时，您的迁移和数据库模式可能会不同步。最简单的方法是删除数据库并重新开始。但是，这仅适用于开发阶段，因为您会丢失已存储的所有数据。

要删除数据库，请在 SportsStore 项目文件夹中运行以下命令：

```
dotnet ef database drop --force
```

删除数据库后，在 SportsStore 文件夹中运行以下命令以重新创建数据库并应用您已创建的迁移：

```
dotnet ef database update
```

这将重置数据库，使其准确反映您的模型，并允许您继续开发应用程序。

### 创建订单仓库

我将遵循与产品仓库相同的模式来提供对`Order`对象的访问。我向`Models`文件夹添加了一个名为`IOrderRepository.cs`的类文件，并用它来定义清单 10-14 中所示的接口。

```
using System.Linq;
namespace SportsStore.Models {
public interface IOrderRepository {
IQueryable Orders { get; }
void SaveOrder(Order order);
}
}
Listing 10-14.
The Contents of the IOrderRepository.cs File in the Models Folder
```

为了实现订单仓库接口，我向`Models`文件夹添加了一个名为`EFOrderRepository.cs`的类文件，并定义了清单 10-15 中所示的类。

```
using Microsoft.EntityFrameworkCore;
using System.Linq;
namespace SportsStore.Models {
public class EFOrderRepository : IOrderRepository {
private ApplicationDbContext context;
public EFOrderRepository(ApplicationDbContext ctx) {
context = ctx;
}
public IQueryable Orders => context.Orders
.Include(o => o.Lines)
.ThenInclude(l => l.Product);
public void SaveOrder(Order order) {
context.AttachRange(order.Lines.Select(l => l.Product));
if (order.OrderID == 0) {
context.Orders.Add(order);
}
context.SaveChanges();
}
}
}
Listing 10-15.
The Contents of the EFOrderRepository.cs File in the Models Folder
```

此类使用 Entity Framework Core 实现了`IOrderRepository`，允许检索已存储的`Order`对象集，并允许创建或更改订单。

### 理解订单仓库

在清单 10-15 中实现订单仓库需要做一些额外的工作。如果相关数据跨多个表，Entity Framework Core 需要指令来加载这些数据。在清单中，我使用了`Include`和`ThenInclude`方法来指定：当从数据库读取`Order`对象时，与`Lines`属性关联的集合以及与该集合中每个对象关联的每个`Product`对象也应一并加载。

```
...
public IQueryable Orders => context.Orders
.Include(o => o.Lines)
.ThenInclude(l => l.Product);
...
```

这确保了我能接收到所有需要的数据对象，而无需直接执行查询并组装数据。

当我在数据库中存储`Order`对象时，还需要执行一个额外的步骤。当用户的购物车数据从会话存储中反序列化时，JSON 包会创建 Entity Framework Core 未知的新对象，然后 Entity Framework Core 会尝试将所有对象写入数据库。对于`Product`对象，这意味着 Entity Framework Core 会尝试写入已存储的对象，从而导致错误。为避免此问题，我通知 Entity Framework Core 这些对象已存在，除非被修改，否则不应存储到数据库中，如下所示：

```
...
context.AttachRange(order.Lines.Select(l => l.Product));
...
```

这确保了 Entity Framework Core 不会尝试写入与`Order`对象关联的反序列化后的`Product`对象。

在清单 10-16 中，我在`Startup`类的`ConfigureServices`方法中将订单仓库注册为服务。

```
...
public void ConfigureServices(IServiceCollection services) {
services.AddDbContext(options =>
options.UseSqlServer(
Configuration["Data:SportStoreProducts:ConnectionString"]));
services.AddTransient();
services.AddScoped(sp => SessionCart.GetCart(sp));
services.AddSingleton();
services.AddTransient();
services.AddMvc();
services.AddMemoryCache();
services.AddSession();
}
...
Listing 10-16.
Registering the Order Repository Service in the Startup.cs File in the SportsStore Folder
```

## 完成订单控制器



为了完成`OrderController`类，我需要修改构造函数，使其能够接收处理订单所需的服务，并且需要添加一个新的操作方法，用于处理用户点击“完成订单”按钮时发出的 HTTP 表单`POST`请求。清单 10-17 展示了这两项更改。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
using System.Linq;
namespace SportsStore.Controllers {
public class OrderController : Controller {
private IOrderRepository repository;
private Cart cart;
public OrderController(IOrderRepository repoService, Cart cartService) {
repository = repoService;
cart = cartService;
}
public ViewResult Checkout() => View(new Order());
[HttpPost]
public IActionResult Checkout(Order order) {
if (cart.Lines.Count() == 0) {
ModelState.AddModelError("", "Sorry, your cart is empty!");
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
*清单 10-17. 完成 Controllers 文件夹中 OrderController.cs 文件的控制器*

`Checkout`操作方法使用了`HttpPost`属性进行修饰，这意味着它将在`POST`请求时被调用——在本例中，即用户提交表单时。我再次依赖模型绑定系统，以便能够接收`Order`对象，然后使用`Cart`中的数据完成该对象，并将其存储在仓库中。

MVC 会检查我通过数据注解属性应用于`Order`类的验证约束，任何验证问题都会通过`ModelState`属性传递给操作方法。我可以通过检查`ModelState.IsValid`属性来查看是否存在问题。如果购物车中没有商品，我会调用`ModelState.AddModelError`方法来注册一条错误消息。我将在稍后解释如何显示此类错误，并且在第 27 章和第 28 章中，我还会详细讨论模型绑定和验证。

**单元测试：订单处理**

为了对`OrderController`类进行单元测试，我需要测试`Checkout`方法的`POST`版本的行为。尽管该方法看起来简短且简单，但使用 MVC 模型绑定意味着幕后有很多工作需要测试。

只有当购物车中有商品且客户提供了有效的送货详细信息时，我才希望处理订单。在所有其他情况下，应向客户显示错误。以下是第一个测试方法，我在`SportsStore.Tests`项目中的一个名为`OrderControllerTests.cs`的类文件中定义了它：

```csharp
using Microsoft.AspNetCore.Mvc;
using Moq;
using SportsStore.Controllers;
using SportsStore.Models;
using Xunit;
namespace SportsStore.Tests {
public class OrderControllerTests {
[Fact]
public void Cannot_Checkout_Empty_Cart() {
// Arrange - create a mock repository
Mock<IOrderRepository> mock = new Mock<IOrderRepository>();
// Arrange - create an empty cart
Cart cart = new Cart();
// Arrange - create the order
Order order = new Order();
// Arrange - create an instance of the controller
OrderController target = new OrderController(mock.Object, cart);
// Act
ViewResult result = target.Checkout(order) as ViewResult;
// Assert - check that the order hasn't been stored
mock.Verify(m => m.SaveOrder(It.IsAny<Order>()), Times.Never);
// Assert - check that the method is returning the default view
Assert.True(string.IsNullOrEmpty(result.ViewName));
// Assert - check that I am passing an invalid model to the view
Assert.False(result.ViewData.ModelState.IsValid);
}
}
}
```

此测试确保我无法在购物车为空时结账。我通过确保模拟的`IOrderRepository`实现的`SaveOrder`从未被调用、该方法返回的视图是默认视图（这将重新显示客户输入的数据，并给他们纠正的机会）以及传递给视图的模型状态已被标记为无效来检查这一点。这看起来可能是一组过于谨慎的断言，但我需要全部三个断言来确保行为正确。下一个测试方法的工作方式大致相同，但向视图模型中注入了一个错误，以模拟模型绑定器报告的问题（当客户输入无效的送货数据时，在生产环境中会发生这种情况）：

```csharp
...
[Fact]
public void Cannot_Checkout_Invalid_ShippingDetails() {
// Arrange - create a mock order repository
Mock<IOrderRepository> mock = new Mock<IOrderRepository>();
// Arrange - create a cart with one item
Cart cart = new Cart();
cart.AddItem(new Product(), 1);
// Arrange - create an instance of the controller
OrderController target = new OrderController(mock.Object, cart);
// Arrange - add an error to the model
target.ModelState.AddModelError("error", "error");
// Act - try to checkout
ViewResult result = target.Checkout(new Order()) as ViewResult;
// Assert - check that the order hasn't been passed stored
mock.Verify(m => m.SaveOrder(It.IsAny<Order>()), Times.Never);
// Assert - check that the method is returning the default view
Assert.True(string.IsNullOrEmpty(result.ViewName));
// Assert - check that I am passing an invalid model to the view
Assert.False(result.ViewData.ModelState.IsValid);
}
...
```

在确定了空购物车或无效详细信息会阻止订单处理后，我需要确保在适当的时候处理订单。以下是测试：

```csharp
...
[Fact]
public void Can_Checkout_And_Submit_Order() {
// Arrange - create a mock order repository
Mock<IOrderRepository> mock = new Mock<IOrderRepository>();
// Arrange - create a cart with one item
Cart cart = new Cart();
cart.AddItem(new Product(), 1);
// Arrange - create an instance of the controller
OrderController target = new OrderController(mock.Object, cart);
// Act - try to checkout
RedirectToActionResult result =
target.Checkout(new Order()) as RedirectToActionResult;
// Assert - check that the order has been stored
mock.Verify(m => m.SaveOrder(It.IsAny<Order>()), Times.Once);
// Assert - check that the method is redirecting to the Completed action
Assert.Equal("Completed", result.ActionName);
}
...
```

我不需要测试我能否识别有效的送货详细信息。这由模型绑定器使用应用于`Order`类属性的属性自动为我处理。

**显示验证错误**

MVC 将使用应用于`Order`类的验证属性来验证用户数据。但是，我需要做一个简单的更改来显示任何问题。这依赖于另一个内置的标签助手，它会检查用户提供的数据的验证状态，并为发现的每个问题添加警告消息。清单 10-18 显示了向`Checkout.cshtml`文件中添加一个将由标签助手处理的 HTML 元素。

```html
@model Order
<h2>Check out now</h2>
<p>Please enter your details, and we'll ship your goods right away!</p>
<div asp-validation-summary="All" class="text-danger"></div>
<h3>Ship to</h3>
...
```
*清单 10-18. 向 Views/Order 文件夹中的 Checkout.cshtml 文件添加验证摘要*

通过这个简单的更改，验证错误会报告给用户。要查看效果，请访问`/Order/Checkout` URL，并尝试在不选择任何产品或填写任何送货详细信息的情况下结账，如图 10-5 所示。生成这些消息的标签助手是模型验证系统的一部分，我将在第 27 章中详细描述该系统。

![A338050_7_En_10_Fig5_HTML.jpg](img/A338050_7_En_10_Fig5_HTML.jpg)

*图 10-5. 显示验证消息*

**提示**



用户提交的数据在发送到服务器之前会进行验证，这被称为服务器端验证，MVC 对此提供了出色的支持。服务器端验证的问题在于，用户只有在数据被发送到服务器、处理完毕并生成结果页面后（在繁忙的服务器上可能需要几秒钟）才能得知错误信息。因此，服务器端验证通常由客户端验证来补充，即在表单数据发送到服务器之前，使用`JavaScript`检查用户输入的值。我将在第 27 章中描述客户端验证。

## 显示摘要页面

为了完成结账流程，我需要创建一个视图，该视图将在浏览器重定向到`Order`控制器上的`Completed`操作时显示。我在`Views/Order`文件夹中添加了一个名为`Completed.cshtml`的 Razor 视图文件，并添加了清单 10-19 中所示的标记。

```
Thanks!
Thanks for placing your order.
We'll ship your goods as soon as possible.
Listing 10-19.
The Contents of the Completed.cshtml File in the Views/Order Folder
```

我无需对代码进行任何更改即可将此视图集成到应用程序中，因为我在定义`Completed`操作方法时已经添加了所需的语句。现在，客户可以完成从选择产品到结账的整个过程。如果他们提供了有效的送货详细信息（并且购物车中有商品），则在单击“完成订单”按钮时，他们将看到摘要页面，如图 10-6 所示。

![A338050_7_En_10_Fig6_HTML.jpg](img/A338050_7_En_10_Fig6_HTML.jpg)

图 10-6. 完成的订单摘要视图

## 总结

我已经完成了 SportsStore 面向客户部分的所有主要功能。这可能还不足以让亚马逊感到担忧，但我已经拥有了一个可以按类别和页面浏览的产品目录、一个简洁的购物车以及一个简单的结账流程。

这种良好分离的架构意味着我可以轻松更改应用程序任何部分的行为，而不会在其他地方引起问题或不一致。例如，我可以更改订单的存储方式，这不会对购物车、产品目录或应用程序的任何其他区域产生影响。在下一章中，我将添加管理 SportsStore 应用程序所需的功能。

