# 页面模型类

页面模型类通过声明构造函数参数来表明它需要一个`Cart`对象，这让我得以从处理程序方法中移除加载和存储会话的语句。结果是一个更简洁的页面模型类，它专注于在应用程序中的角色，无需担心`Cart`对象如何创建或持久化。而且，由于服务在整个应用程序中可用，任何组件都可以使用相同的技术获取用户的购物车。

## 更新单元测试

清单 9-4 中`CartModel`类的简化需要对单元测试项目中的`CartPageTests.cs`文件进行相应修改，以便将`Cart`作为构造函数参数提供，而不是通过上下文对象访问。以下是对读取购物车测试的修改：

```
...
[Fact]
public void Can_Load_Cart() {
    // 准备
    // - 创建模拟仓库
    Product p1 = new Product { ProductID = 1, Name = "P1" };
    Product p2 = new Product { ProductID = 2, Name = "P2" };
    Mock<IStoreRepository> mockRepo = new Mock<IStoreRepository>();
    mockRepo.Setup(m => m.Products).Returns((new Product[] {
        p1, p2
    }).AsQueryable());
    // - 创建购物车
    Cart testCart = new Cart();
    testCart.AddItem(p1, 2);
    testCart.AddItem(p2, 1);
    // 操作
    CartModel cartModel = new CartModel(mockRepo.Object, testCart);
    cartModel.OnGet("myUrl");
    // 断言
    Assert.Equal(2, cartModel.Cart.Lines.Count());
    Assert.Equal("myUrl", cartModel.ReturnUrl);
}
...
```

我对检查购物车变更的单元测试也应用了相同的修改：

```
...
[Fact]
public void Can_Update_Cart() {
    // 准备
    // - 创建模拟仓库
    Mock<IStoreRepository> mockRepo = new Mock<IStoreRepository>();
    mockRepo.Setup(m => m.Products).Returns((new Product[] {
        new Product { ProductID = 1, Name = "P1" }
    }).AsQueryable());
    Cart testCart = new Cart();
    // 操作
    CartModel cartModel = new CartModel(mockRepo.Object, testCart);
    cartModel.OnPost(1, "myUrl");
    // 断言
    Assert.Single(testCart.Lines);
    Assert.Equal("P1", testCart.Lines.First().Product.Name);
    Assert.Equal(1, testCart.Lines.First().Quantity);
}
...
```

使用服务简化了测试过程，并使为被测类提供其依赖项变得更加容易。

## 完成购物车功能

现在我已经引入了`Cart`服务，是时候通过添加两个新功能来完成购物车功能了。第一个功能将允许顾客从购物车中移除商品。第二个功能将在页面顶部显示购物车摘要。

### 从购物车中移除商品

为了从购物车中移除商品，我需要在`Cart` Razor 页面渲染的内容中添加一个“移除”按钮，该按钮将提交一个 HTTP POST 请求。修改内容如清单 9-5 所示。

```
@page
@model CartModel
您的购物车

数量
商品
价格
小计

@foreach (var line in Model?.Cart?.Lines ?? Enumerable.Empty<CartLine>()) {

@line.Quantity
@line.Product.Name
@line.Product.Price.ToString("c")

@((line.Quantity * line.Product.Price).ToString("c"))

<button type="submit" asp-page-handler="Remove" asp-route-productId="@line.Product.ProductID" asp-route-returnUrl="@Model?.ReturnUrl">移除</button>

}

总计：

@Model?.Cart?.ComputeTotalValue().ToString("c")

<a class="btn btn-primary" href="@Model?.ReturnUrl">继续购物</a>

清单 9-5
在 SportsStore/Pages 文件夹的 Cart.cshtml 文件中移除购物车商品
```

该按钮需要在页面模型类中有一个新的处理程序方法来接收请求并修改购物车，如清单 9-6 所示。

```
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
    }
    public IActionResult OnPost(long productId, string returnUrl) {
        Product? product = repository.Products
            .FirstOrDefault(p => p.ProductID == productId);
        if (product != null) {
            Cart.AddItem(product, 1);
        }
        return RedirectToPage(new { returnUrl = returnUrl });
    }
    public IActionResult OnPostRemove(long productId, string returnUrl) {
        Cart.RemoveLine(Cart.Lines.First(cl =>
            cl.Product.ProductID == productId).Product);
        return RedirectToPage(new { returnUrl = returnUrl });
    }
}
}
清单 9-6
在 SportsStore/Pages 文件夹的 Cart.cshtml.cs 文件中移除商品
```

新的 HTML 内容定义了一个 HTML 表单。将接收请求的处理程序方法通过`asp-page-handler`标签助手属性指定，如下所示：

```
...

<button type="submit" asp-page-handler="Remove" ...>移除</button>

...
```

指定的名称会加上前缀`On`并附加与请求类型匹配的后缀，因此值`Remove`会选择`OnPostRemove`处理程序方法。该处理程序方法使用接收到的值在购物车中定位商品并将其移除。

重启 ASP.NET Core 并请求`http://localhost:5000`。点击“添加到购物车”按钮将商品添加到购物车，然后点击“移除”按钮。购物车将更新，移除您指定的商品，如图 9-1 所示。

![](img/338050_9_En_9_Fig1_HTML.jpg)

图 9-1
从购物车中移除商品

### 添加购物车摘要小部件

我的购物车功能可能已经可以运行，但其与界面的集成方式存在一个问题。顾客只能通过查看购物车摘要屏幕来了解购物车中的内容。而他们只能通过向购物车添加新商品来查看购物车摘要屏幕。

为了解决这个问题，我将添加一个小部件来总结购物车内容，并且可以点击它来在整个应用程序中显示购物车内容。我将采用与添加导航小部件类似的方式来实现——作为一个视图组件，其输出可以包含在 Razor 布局中。

#### 添加 Font Awesome 包

作为购物车摘要的一部分，我将显示一个允许用户结账的按钮。我不想在按钮中显示“结账”这个词，而是想使用一个购物车符号。由于我没有艺术技能，我将使用 Font Awesome 包，这是一套优秀的开源图标集，以字体形式集成到应用程序中，字体中的每个字符都是一个不同的图像。您可以在[`https://fontawesome.com`](https://fontawesome.com)了解更多关于 Font Awesome 的信息，包括查看其包含的图标。

要安装客户端包，请使用 PowerShell 命令提示符在 SportsStore 项目中运行清单 9-7 所示的命令。

```
libman install font-awesome@5.15.4 -d wwwroot/lib/font-awesome
清单 9-7
安装图标包
```

#### 创建视图组件类和视图

我在`Components`文件夹中添加了一个名为`CartSummaryViewComponent.cs`的类文件，并用它来定义清单 9-8 所示的视图组件。

```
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
清单 9-8
SportsStore/Components 文件夹中 CartSummaryViewComponent.cs 文件的内容
```



该视图组件可以利用本章前面创建的服务，通过构造函数参数接收一个 `Cart` 对象。最终得到一个简单的视图组件类，它将 `Cart` 传递给 `View` 方法，以生成将包含在布局中的 HTML 片段。为了创建该组件的视图，我创建了 `Views/Shared/Components/CartSummary` 文件夹，并在其中添加了一个名为 `Default.cshtml` 的 Razor 视图，其内容如代码清单 9-9 所示。

```
@model Cart

@if (Model?.Lines.Count() > 0) {

您的购物车：
@Model?.Lines.Sum(x => x.Quantity) 件商品
@Model?.ComputeTotalValue().ToString("c")

}

代码清单 9-9
Views/Shared/Components/CartSummary 文件夹中的 Default.cshtml 文件
```

该视图显示一个带有 Font Awesome 购物车图标的按钮，并且如果购物车中有商品，则会提供一个快照，详细列出商品数量及其总价值。现在我已经有了视图组件和视图，可以修改布局，使购物车摘要包含在 `Home` 控制器生成的响应中，如代码清单 9-10 所示。

```

SportsStore

体育用品商店

@RenderBody()

代码清单 9-10
在 Views/Shared 文件夹中的 _Layout.cshtml 文件中添加购物车摘要
```

启动应用程序即可看到购物车摘要。当购物车为空时，仅显示结账按钮。如果你向购物车添加商品，则会显示商品数量及其总价，如图 9-2 所示。通过这一添加，顾客可以了解购物车中的内容，并有一个明确的方式从商店结账。

![](img/338050_9_En_9_Fig2_HTML.jpg)

图 9-2
显示购物车摘要

## 提交订单

现在我已经实现了 SportsStore 中最后一个面向客户的功能：结账并完成订单的能力。在接下来的部分中，我将扩展数据模型以支持捕获用户的收货详细信息，并添加应用程序支持来处理这些详细信息。

### 创建模型类

我在 `Models` 文件夹中添加了一个名为 `Order.cs` 的类文件，并用它来定义代码清单 9-11 中所示的类。这个类将用于表示客户的收货详细信息。

```
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc.ModelBinding;
namespace SportsStore.Models {
public class Order {
[BindNever]
public int OrderID { get; set; }
[BindNever]
public ICollection Lines { get; set; } = new List();
[Required(ErrorMessage = "请输入姓名")]
public string? Name { get; set; }
[Required(ErrorMessage = "请输入第一行地址")]
public string? Line1 { get; set; }
public string? Line2 { get; set; }
public string? Line3 { get; set; }
[Required(ErrorMessage = "请输入城市名称")]
public string? City { get; set; }
[Required(ErrorMessage = "请输入州/省名称")]
public string? State { get; set; }
public string? Zip { get; set; }
[Required(ErrorMessage = "请输入国家名称")]
public string? Country { get; set; }
public bool GiftWrap { get; set; }
}
}
代码清单 9-11
SportsStore/Models 文件夹中 Order.cs 文件的内容
```

我使用了 `System.ComponentModel.DataAnnotations` 命名空间中的验证属性，就像在第 3 章中所做的那样。我将在第 29 章中进一步描述验证。我还使用了 `BindNever` 属性，它可以防止用户在 HTTP 请求中为这些属性提供值。这是模型绑定系统的一个特性，我将在第 28 章中描述，它可以阻止 ASP.NET Core 使用 HTTP 请求中的值来填充敏感或重要的模型属性。

### 添加结账流程

目标是达到用户可以输入收货详细信息并提交订单的阶段。首先，我需要在购物车视图中添加一个结账按钮，如代码清单 9-12 所示。

```
...

继续购物

结账

...
代码清单 9-12
在 SportsStore/Pages 文件夹中的 Cart.cshtml 文件中添加按钮
```

此更改生成一个链接，我已将其样式设置为按钮，点击该链接将调用 `Order` 控制器的 `Checkout` 操作方法，我将在下一节中创建该控制器。为了展示 Razor Pages 和控制器如何协同工作，我将在控制器中处理订单处理，然后在流程结束时返回到一个 Razor Page。要查看结账按钮，请重启 ASP.NET Core，请求 `http://localhost:5000`，然后点击其中一个“添加到购物车”按钮。新按钮将作为购物车摘要的一部分显示，如图 9-3 所示。

![](img/338050_9_En_9_Fig3_HTML.jpg)

图 9-3
结账按钮

## 创建控制器和视图

现在我需要定义处理订单的控制器。我在 `Controllers` 文件夹中添加了一个名为 `OrderController.cs` 的类文件，并用它来定义代码清单 9-13 中所示的类。

```
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
namespace SportsStore.Controllers {
public class OrderController : Controller {
public ViewResult Checkout() => View(new Order());
}
}
代码清单 9-13
SportsStore/Controllers 文件夹中 OrderController.cs 文件的内容
```

`Checkout` 方法返回默认视图，并将一个新的 `Order` 对象作为视图模型传递。为了创建视图，我创建了 `Views/Order` 文件夹，并在其中添加了一个名为 `Checkout.cshtml` 的 Razor 视图，其标记如代码清单 9-14 所示。

```
@model Order
立即结账
请输入您的详细信息，我们将立即发货！

收货信息

姓名：

地址

地址行 1：

地址行 2：

地址行 3：

城市：

州/省：

邮政编码：

国家：

选项

将这些商品作为礼品包装

代码清单 9-14
SportsStore/Views/Order 文件夹中 Checkout.cshtml 文件的内容
```

对于模型中的每个属性，我都创建了 `label` 和 `input` 元素来捕获用户输入，使用 Bootstrap 设置样式，并通过标签助手进行配置。`input` 元素上的 `asp-for` 属性由内置标签助手处理，该助手根据指定的模型属性生成 `type`、`id`、`name` 和 `value` 属性，如第 27 章所述。

重启 ASP.NET Core，请求 `http://localhost:5000`，向购物车添加一件商品，然后点击结账按钮，即可看到如图 9-4 所示的表单。或者，更直接地，你可以请求 `http://localhost:5000/order/checkout`。

![](img/338050_9_En_9_Fig4_HTML.png)

图 9-4
收货详细信息表单

## 实现订单处理

我将通过将订单写入数据库来处理订单。当然，大多数电子商务网站不会仅仅止步于此，我也没有提供处理信用卡或其他支付方式的支持。但我想将重点放在 ASP.NET Core 上，因此简单的数据库条目就足够了。

### 扩展数据库

由于我在第 7 章中进行了初始设置，因此向数据库添加新类型的模型非常简单。首先，我向数据库上下文类添加了一个新属性，如代码清单 9-15 所示。

```
using Microsoft.EntityFrameworkCore;
namespace SportsStore.Models {
public class StoreDbContext : DbContext {
public StoreDbContext(DbContextOptions options)
: base(options) { }
public DbSet Products => Set();
public DbSet Orders => Set();
}
}
代码清单 9-15
在 SportsStore/Models 文件夹中的 StoreDbContext.cs 文件中添加属性
```



这一改动足以让 Entity Framework Core 创建一个数据库迁移，从而允许将 `Order` 对象存储到数据库中。要创建迁移，请使用 PowerShell 命令提示符，在 `SportsStore` 文件夹中运行清单 9-16 所示的命令。

```
dotnet ef migrations add Orders
清单 9-16
创建迁移
```

该命令指示 Entity Framework Core 对应用程序数据模型拍摄新的快照，计算出它与先前数据库版本的差异，并生成一个名为 `Orders` 的新迁移。当应用程序启动时，由于 `SeedData` 调用了 Entity Framework Core 提供的 `Migrate` 方法，这个新迁移将自动应用。

## 重置数据库

当你频繁更改模型时，迁移和数据库架构迟早会不同步。最简单的做法是删除数据库并重新开始。不过，这当然只适用于开发阶段，因为你会丢失所有已存储的数据。运行以下命令来删除数据库：

```
dotnet ef database drop --force --context StoreDbContext
```

删除数据库后，在 `SportsStore` 文件夹中运行以下命令，以重新创建数据库并应用你已创建的迁移：

```
dotnet ef database update --context StoreDbContext
```

如果你直接启动应用程序，`SeedData` 类也会应用这些迁移。无论采用哪种方式，数据库都会被重置，从而准确反映你的数据模型，并让你能够继续开发应用程序。

## 创建订单仓库

我将遵循为产品仓库使用的相同模式来提供对 `Order` 对象的访问。我在 `Models` 文件夹中添加了一个名为 `IOrderRepository.cs` 的类文件，并用它来定义清单 9-17 所示的接口。

```
namespace SportsStore.Models {
public interface IOrderRepository {
IQueryable Orders { get; }
void SaveOrder(Order order);
}
}
清单 9-17
SportsStore/Models 文件夹中 IOrderRepository.cs 文件的内容
```

为了实现订单仓库接口，我在 `Models` 文件夹中添加了一个名为 `EFOrderRepository.cs` 的类文件，并定义了清单 9-18 所示的类。

```
using Microsoft.EntityFrameworkCore;
namespace SportsStore.Models {
public class EFOrderRepository : IOrderRepository {
private StoreDbContext context;
public EFOrderRepository(StoreDbContext ctx) {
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
清单 9-18
SportsStore/Models 文件夹中 EFOrderRepository.cs 文件的内容
```

该类使用 Entity Framework Core 实现了 `IOrderRepository` 接口，允许检索已存储的 `Order` 对象集，并允许创建或更改订单。

### 理解订单仓库

如果相关数据跨多个表，Entity Framework Core 需要指令来加载这些数据。在清单 9-18 中，我使用了 `Include` 和 `ThenInclude` 方法来指定：当从数据库读取 `Order` 对象时，与 `Lines` 属性关联的集合也应被加载，同时还要加载与每个集合对象关联的每个 `Product` 对象。

```
...
public IQueryable Orders => context.Orders
.Include(o => o.Lines)
.ThenInclude(l => l.Product);
...
```

这确保了我能获取所需的所有数据对象，而无需执行单独的查询再自行组装数据。

当我在数据库中存储 `Order` 对象时，还需要执行一个额外的步骤。当用户的购物车数据从会话存储中反序列化时，会创建 Entity Framework Core 未知的新对象，然后 Entity Framework Core 会尝试将所有对象写入数据库。对于与 `Order` 关联的 `Product` 对象，这意味着 Entity Framework Core 会尝试写入已经存储过的对象，从而导致错误。为了避免这个问题，我通知 Entity Framework Core 这些对象已存在，并且除非被修改，否则不应存储到数据库中，如下所示：

```
...
context.AttachRange(order.Lines.Select(l => l.Product));
...
```

这确保了 Entity Framework Core 不会尝试写入与 `Order` 对象关联的、已反序列化的 `Product` 对象。

在清单 9-19 中，我在 `Program.cs` 文件的 `ConfigureServices` 方法中将订单仓库注册为一项服务。

```
using Microsoft.EntityFrameworkCore;
using SportsStore.Models;
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews();
builder.Services.AddDbContext(opts => {
opts.UseSqlServer(
builder.Configuration["ConnectionStrings:SportsStoreConnection"]);
});
builder.Services.AddScoped();
builder.Services.AddScoped();
builder.Services.AddRazorPages();
builder.Services.AddDistributedMemoryCache();
builder.Services.AddSession();
builder.Services.AddScoped(sp => SessionCart.GetCart(sp));
builder.Services.AddSingleton();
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
清单 9-19
在 SportsStore 文件夹的 Program.cs 文件中注册订单仓库服务
```

## 完成订单控制器

为了完成 `OrderController` 类，我需要修改构造函数，使其接收处理订单所需的服务，并添加一个操作方法，用于处理用户点击“完成订单”按钮时发出的 HTTP 表单 `POST` 请求。清单 9-20 展示了这两项更改。

```
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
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
ModelState.AddModelError("", "抱歉，您的购物车是空的！");
}
if (ModelState.IsValid) {
order.Lines = cart.Lines.ToArray();
repository.SaveOrder(order);
cart.Clear();
return RedirectToPage("/Completed", new { orderId = order.OrderID });
} else {
return View();
}
}
}
}
清单 9-20
在 SportsStore/Controllers 文件夹的 OrderController.cs 文件中完成控制器
```



`Checkout` 操作方法使用了 `HttpPost` 特性进行修饰，这意味着它将用于处理 `POST` 请求——在本例中，即用户提交表单时。

在第 8 章中，我使用 ASP.NET Core 模型绑定功能从请求中接收简单数据值。新的操作方法中也使用了同样的功能来接收一个完整的 `Order` 对象。

当处理请求时，模型绑定系统会尝试为 `Order` 类定义的属性查找值。这是基于尽力而为的原则，这意味着如果请求中没有对应的数据项，我可能会收到一个缺少属性值的 `Order` 对象。

为了确保获得所需的数据，我向 `Order` 类应用了验证特性。ASP.NET Core 会检查我应用于 `Order` 类的验证约束，并通过 `ModelState` 属性提供结果的详细信息。我可以通过检查 `ModelState.IsValid` 属性来查看是否存在任何问题。如果购物车中没有商品，我会调用 `ModelState.AddModelError` 方法来注册一条错误消息。稍后我将解释如何显示此类错误，并且在第 28 章和第 29 章中，我还会对模型绑定和验证进行更多说明。

## 单元测试：订单处理

为了对 `OrderController` 类执行单元测试，我需要测试 `Checkout` 方法的 `POST` 版本的行为。虽然该方法看起来简短且简单，但模型绑定的使用意味着幕后有很多需要测试的逻辑。

只有当购物车中有商品*并且*客户提供了有效的配送详细信息时，我才希望处理订单。在所有其他情况下，应向客户显示错误。以下是第一个测试方法，我在 `SportsStore.Tests` 项目中名为 `OrderControllerTests.cs` 的类文件中定义了它：

```
using Microsoft.AspNetCore.Mvc;
using Moq;
using SportsStore.Controllers;
using SportsStore.Models;
using Xunit;
namespace SportsStore.Tests {
public class OrderControllerTests {
[Fact]
public void Cannot_Checkout_Empty_Cart() {
// 安排 - 创建模拟仓库
Mock<IOrderRepository> mock = new Mock<IOrderRepository>();
// 安排 - 创建空购物车
Cart cart = new Cart();
// 安排 - 创建订单
Order order = new Order();
// 安排 - 创建控制器实例
OrderController target = new OrderController(mock.Object, cart);
// 操作
ViewResult? result = target.Checkout(order) as ViewResult;
// 断言 - 检查订单未被存储
mock.Verify(m => m.SaveOrder(It.IsAny<Order>()), Times.Never);
// 断言 - 检查方法返回默认视图
Assert.True(string.IsNullOrEmpty(result?.ViewName));
// 断言 - 检查我向视图传递了无效模型
Assert.False(result?.ViewData.ModelState.IsValid);
}
}
}
```

此测试确保我无法在购物车为空时结账。我通过确保模拟的 `IOrderRepository` 实现的 `SaveOrder` 从未被调用、方法返回的视图是默认视图（这将重新显示客户输入的数据并给他们机会更正）以及传递给视图的模型状态已被标记为无效来检查这一点。这看起来像是一套双保险的断言，但我需要全部三个断言来确保行为正确。下一个测试方法的工作方式大致相同，但向视图模型注入了一个错误，以模拟模型绑定器报告的问题（在生产环境中，当客户输入无效的配送数据时会发生这种情况）：

```
...
[Fact]
public void Cannot_Checkout_Invalid_ShippingDetails() {
// 安排 - 创建模拟订单仓库
Mock<IOrderRepository> mock = new Mock<IOrderRepository>();
// 安排 - 创建包含一个商品的购物车
Cart cart = new Cart();
cart.AddItem(new Product(), 1);
// 安排 - 创建控制器实例
OrderController target = new OrderController(mock.Object, cart);
// 安排 - 向模型添加错误
target.ModelState.AddModelError("error", "error");
// 操作 - 尝试结账
ViewResult? result = target.Checkout(new Order()) as ViewResult;
// 断言 - 检查订单未被传递存储
mock.Verify(m => m.SaveOrder(It.IsAny<Order>()), Times.Never);
// 断言 - 检查方法返回默认视图
Assert.True(string.IsNullOrEmpty(result?.ViewName));
// 断言 - 检查我向视图传递了无效模型
Assert.False(result?.ViewData.ModelState.IsValid);
}
...
```

在确定了空购物车或无效详细信息会阻止订单处理后，我需要确保在适当的时候处理订单。以下是测试：

```
...
[Fact]
public void Can_Checkout_And_Submit_Order() {
// 安排 - 创建模拟订单仓库
Mock<IOrderRepository> mock = new Mock<IOrderRepository>();
// 安排 - 创建包含一个商品的购物车
Cart cart = new Cart();
cart.AddItem(new Product(), 1);
// 安排 - 创建控制器实例
OrderController target = new OrderController(mock.Object, cart);
// 操作 - 尝试结账
RedirectToPageResult? result =
target.Checkout(new Order()) as RedirectToPageResult;
// 断言 - 检查订单已被存储
mock.Verify(m => m.SaveOrder(It.IsAny<Order>()), Times.Once);
// 断言 - 检查方法重定向到 Completed 操作
Assert.Equal("/Completed", result?.PageName);
}
...
```

我不需要测试我能否识别有效的配送详细信息。这由模型绑定器使用应用于 `Order` 类属性的特性自动为我处理。

## 显示验证错误

ASP.NET Core 使用应用于 `Order` 类的验证特性来验证用户数据，但我需要进行一个简单的更改来显示任何问题。这依赖于另一个内置的标签助手，它会检查用户提供的数据的验证状态，并为发现的每个问题添加警告消息。清单 9-21 显示了向 `Checkout.cshtml` 文件添加一个将由标签助手处理的 HTML 元素。

```
@model Order
现在结账
请输入您的详细信息，我们将立即发货！

收货地址

姓名：

地址

第一行：

第二行：

第三行：

城市：

州/省：

邮政编码：

国家/地区：

选项

给这些商品加礼品包装

清单 9-21
在 SportsStore/Views/Order 文件夹的 Checkout.cshtml 文件中添加验证摘要
```

通过这个简单的更改，验证错误会报告给用户。要查看效果，请重启 ASP.NET Core，请求 `http://localhost:5000/Order/Checkout`，然后在不填写表单的情况下单击“完成订单”按钮。ASP.NET Core 将处理表单数据，检测到未找到所需的值，并生成如图 9-5 所示的验证错误。

![](img/338050_9_En_9_Fig5_HTML.jpg)

**图 9-5** 显示验证消息

**提示**

用户提交的数据在验证之前会发送到服务器，这被称为*服务器端验证*，ASP.NET Core 对此提供了出色的支持。服务器端验证的问题在于，用户直到数据发送到服务器并处理完毕、结果页面生成之后才会被告知错误——在繁忙的服务器上，这可能需要几秒钟。因此，服务器端验证通常由*客户端验证*补充，即在表单数据发送到服务器之前，使用 JavaScript 检查用户输入的值。我将在第 29 章中描述客户端验证。

## 显示摘要页面



