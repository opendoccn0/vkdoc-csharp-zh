# 9. SportsStore：完成购物车

在本章中，我继续构建 SportsStore 示例应用。在上一章中，我添加了对购物车的基本支持，现在我将改进并完成该功能。

> **提示** 你可以从 [`https://github.com/apress/pro-asp.net-core-6`](https://github.com/apress/pro-asp.net-core-6) 下载本章以及本书所有其他章节的示例项目。如果在运行示例时遇到问题，请参阅第 1 章了解如何获取帮助。

## 使用服务优化购物车模型

我在上一章中定义了一个 `Cart` 模型类，并演示了如何使用会话功能存储它，从而允许用户构建一组要购买的产品。管理 `Cart` 类持久化的责任落在了 `Cart` Razor Page 上，它必须处理获取和存储 `Cart` 对象作为会话数据。这种方法的问题在于，我必须在任何其他使用 `Cart` 对象的 Razor Page 或控制器中重复获取和存储 `Cart` 对象的代码。在本节中，我将使用位于 ASP.NET Core 核心的服务功能来简化 `Cart` 对象的管理方式，使各个组件无需直接处理细节。

服务通常用于向依赖它们的组件隐藏接口的实现细节。但服务也可以用来解决许多其他问题，并且可以用来塑造和重塑应用程序，即使你正在处理像 `Cart` 这样的具体类。

### 创建具有存储感知能力的购物车类

整理 `Cart` 类使用方式的第一步是创建一个子类，该子类知道如何使用会话状态来存储自身。为了准备，我将 `virtual` 关键字应用于 `Cart` 类，如清单 9-1 所示，以便我可以重写这些成员。



```csharp
namespace SportsStore.Models {
public class Cart {
public List Lines { get; set; } = new List();
public virtual void AddItem(Product product, int quantity) {
CartLine? line = Lines
.Where(p => p.Product.ProductID == product.ProductID)
.FirstOrDefault();
if (line == null) {
Lines.Add(new CartLine {
Product = product,
Quantity = quantity
});
} else {
line.Quantity += quantity;
}
}
public virtual void RemoveLine(Product product) =>
Lines.RemoveAll(l => l.Product.ProductID == product.ProductID);
public decimal ComputeTotalValue() =>
Lines.Sum(e => e.Product.Price * e.Quantity);
public virtual void Clear() => Lines.Clear();
}
public class CartLine {
public int CartLineID { get; set; }
public Product Product { get; set; } = new();
public int Quantity { get; set; }
}
}
```
清单 9-1 在 `SportsStore/Models` 文件夹的 `Cart.cs` 文件中应用 `virtual` 关键字

接下来，我在 `Models` 文件夹中添加了一个名为 `SessionCart.cs` 的类文件，并用它来定义清单 9-2 中所示的类。

```csharp
using System.Text.Json.Serialization;
using SportsStore.Infrastructure;
namespace SportsStore.Models {
public class SessionCart : Cart {
public static Cart GetCart(IServiceProvider services) {
ISession? session = services.GetRequiredService<IHttpContextAccessor>()
.HttpContext?.Session;
SessionCart cart = session?.GetJson<SessionCart>("Cart")
?? new SessionCart();
cart.Session = session;
return cart;
}
[JsonIgnore]
public ISession? Session { get; set; }
public override void AddItem(Product product, int quantity) {
base.AddItem(product, quantity);
Session?.SetJson("Cart", this);
}
public override void RemoveLine(Product product) {
base.RemoveLine(product);
Session?.SetJson("Cart", this);
}
public override void Clear() {
base.Clear();
Session?.Remove("Cart");
}
}
}
```
清单 9-2 `SportsStore/Models` 文件夹中 `SessionCart.cs` 文件的内容

`SessionCart` 类继承自 `Cart` 类，并重写了 `AddItem`、`RemoveLine` 和 `Clear` 方法，以便它们先调用基类实现，然后使用 `ISession` 接口上的扩展方法将更新后的状态存储到会话中。静态方法 `GetCart` 是一个工厂方法，用于创建 `SessionCart` 对象并为它们提供 `ISession` 对象，以便它们能够自行存储。获取 `ISession` 对象的过程稍微有些复杂。我获取了一个 `IHttpContextAccessor` 服务的实例，该服务让我能够访问 `HttpContext` 对象，进而从中获取 `ISession`。之所以需要这种间接方式，是因为会话并非作为常规服务提供的。

## 注册服务

下一步是为 `Cart` 类创建一个服务。我的目标是使用 `SessionCart` 对象来满足对 `Cart` 对象的请求，这些对象将无缝地自行存储。清单 9-3 展示了我是如何创建该服务的。

```csharp
using Microsoft.EntityFrameworkCore;
using SportsStore.Models;
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();
builder.Services.AddDbContext<StoreDbContext>(opts => {
opts.UseSqlServer(
builder.Configuration["ConnectionStrings:SportsStoreConnection"]);
});
builder.Services.AddScoped<IStoreRepository, EFStoreRepository>();
builder.Services.AddRazorPages();
builder.Services.AddDistributedMemoryCache();
builder.Services.AddSession();
builder.Services.AddScoped<Cart>(sp => SessionCart.GetCart(sp));
builder.Services.AddSingleton<IHttpContextAccessor, HttpContextAccessor>();
var app = builder.Build();
app.UseStaticFiles();
app.UseSession();
app.MapControllerRoute("catpage",
"{category}/Page{productPage:int}",
new { Controller = "Home", action = "Index" });
app.MapControllerRoute("page", "Page{productPage:int}",
new { Controller = "Home", action = "Index", productPage = 1 });
app.MapControllerRoute("category", "{category}",
new { Controller = "Home", action = "Index", productPage = 1 });
app.MapControllerRoute("pagination",
"Products/Page{productPage}",
new { Controller = "Home", action = "Index", productPage = 1 });
app.MapDefaultControllerRoute();
app.MapRazorPages();
SeedData.EnsurePopulated(app);
app.Run();
```
清单 9-3 在 `SportsStore` 文件夹的 `Program.cs` 文件中创建购物车服务

`AddScoped` 方法指定应使用同一个对象来满足对 `Cart` 实例的相关请求。请求之间的关联方式可以配置，但默认情况下，这意味着处理同一 HTTP 请求的组件所需的任何 `Cart` 都将获得同一个对象。与为存储库提供类型映射不同，我指定了一个 lambda 表达式，该表达式将被调用来满足 `Cart` 请求。该表达式接收已注册的服务集合，并将该集合传递给 `SessionCart` 类的 `GetCart` 方法。结果是，对 `Cart` 服务的请求将通过创建 `SessionCart` 对象来处理，这些对象在修改时会将自己序列化为会话数据。我还使用 `AddSingleton` 方法添加了一个服务，该方法指定应始终使用同一个对象。我创建的这个服务告诉 ASP.NET Core，在需要 `IHttpContextAccessor` 接口的实现时，使用 `HttpContextAccessor` 类。需要此服务是为了能够在 `SessionCart` 类中访问当前会话。

## 简化购物车 Razor 页面

创建此类服务的好处在于，它可以简化使用 `Cart` 对象的代码。在清单 9-4 中，我重新编写了 `Cart` Razor 页面的页面模型类，以利用这个新服务。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;
using SportsStore.Infrastructure;
using SportsStore.Models;
namespace SportsStore.Pages {
public class CartModel : PageModel {
private IStoreRepository repository;
public CartModel(IStoreRepository repo, Cart cartService) {
repository = repo;
Cart = cartService;
}
public Cart Cart { get; set; }
public string ReturnUrl { get; set; } = "/";
public void OnGet(string returnUrl) {
ReturnUrl = returnUrl ?? "/";
//Cart = HttpContext.Session.GetJson<Cart>("cart") ?? new Cart();
}
public IActionResult OnPost(long productId, string returnUrl) {
Product? product = repository.Products
.FirstOrDefault(p => p.ProductID == productId);
if (product != null) {
Cart.AddItem(product, 1);
}
return RedirectToPage(new { returnUrl = returnUrl });
}
}
}
```
清单 9-4 在 `SportsStore/Pages` 文件夹的 `Cart.cshtml.cs` 文件中使用购物车服务



