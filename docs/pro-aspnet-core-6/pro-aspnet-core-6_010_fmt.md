# 排版后的内容

```
@using SportsStore.Models
@using SportsStore.Models.ViewModels
@using SportsStore.Infrastructure
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
@addTagHelper *, SportsStore
```

`清单 8-19`

在 `SportsStore/Views` 文件夹的 `_ViewImports.cshtml` 文件中添加命名空间

---

在 `清单 8-20` 中，我更新了描述每个产品的局部视图，使其包含一个“Add To Cart”按钮。

```
@model Product

@Model?.Name

@Model?.Price.ToString("c")

@Model?.Description

Add To Cart
```

`清单 8-20`

在 `SportsStore/Views/Shared` 文件夹的 `ProductSummary.cshtml` 文件视图中添加按钮

---

我添加了一个`form`元素，其中包含隐藏的`input`元素，用于指定视图模型中的`ProductID`值以及购物车更新后浏览器应返回的 URL。`form`元素和其中一个`input`元素是使用内置的标签助手配置的，这是一种生成包含模型值并指向控制器或 Razor Pages 的表单的有用方式，如第 27 章所述。另一个`input`元素使用了我创建的扩展方法来设置返回 URL。我还添加了一个`button`元素，用于将表单提交到应用程序。

> **注意**
>
> 请注意，我将表单元素的`method`属性设置为`post`，这会指示浏览器使用 HTTP `POST` 请求提交表单数据。你可以将其更改为使用`GET`方法，但应仔细考虑。HTTP 规范要求`GET`请求必须是*幂等的*，这意味着它们不能引起更改，而将产品添加到购物车显然是一种更改。

---

## 启用会话

我将使用*会话状态*来存储用户购物车的详细信息，会话状态是与用户发出的一系列请求相关联的数据。ASP.NET 提供了多种不同的方式来存储会话状态，包括将其存储在内存中，这正是我将采用的方法。这种方法简单易行，但意味着当应用程序停止或重启时，会话数据会丢失。启用会话需要在`Program.cs`文件中添加服务和中间件，如 `清单 8-21` 所示。

```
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

`清单 8-21`

在 `SportsStore` 文件夹的 `Program.cs` 文件中启用会话

---

`AddDistributedMemoryCache`方法调用设置了内存中的数据存储。`AddSession`方法注册了用于访问会话数据的服务，而`UseSession`方法允许会话系统在客户端请求到达时自动将请求与会话关联起来。

---

## 实现购物车功能

现在准备工作已经完成，我可以实现购物车功能了。我首先在 SportsStore 项目的`Models`文件夹中添加了一个名为`Cart.cs`的类文件，并用它来定义 `清单 8-22` 中所示的类。

```
namespace SportsStore.Models {
    public class Cart {
        public List<CartLine> Lines { get; set; } = new List<CartLine>();
        public void AddItem(Product product, int quantity) {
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
        public void RemoveLine(Product product) =>
            Lines.RemoveAll(l => l.Product.ProductID == product.ProductID);
        public decimal ComputeTotalValue() =>
            Lines.Sum(e => e.Product.Price * e.Quantity);
        public void Clear() => Lines.Clear();
    }
    public class CartLine {
        public int CartLineID { get; set; }
        public Product Product { get; set; } = new();
        public int Quantity { get; set; }
    }
}
```

`清单 8-22`

`SportsStore/Models` 文件夹中 `Cart.cs` 文件的内容

---

`Cart`类使用在同一文件中定义的`CartLine`类来表示客户选择的产品以及用户想要购买的数量。我定义了以下方法：向购物车添加商品、从购物车中移除之前添加的商品、计算购物车中商品的总价，以及通过移除所有商品来重置购物车。

---

### 单元测试：测试购物车

`Cart`类相对简单，但它具有一系列必须正常工作的关键行为。功能不完善的购物车会破坏整个 SportsStore 应用程序。我将这些功能分解开来，并逐一进行了测试。我在`SportsStore.Tests`项目中创建了一个名为`CartTests.cs`的新单元测试文件来包含这些测试。

# 购物车功能单元测试

第一个行为与向购物车添加商品有关。如果某个给定的`Product`是第一次添加到购物车，我希望添加一个新的`CartLine`。以下是测试代码，包括单元测试类的定义：

```csharp
using System.Linq;
using SportsStore.Models;
using Xunit;

namespace SportsStore.Tests {
    public class CartTests {
        [Fact]
        public void Can_Add_New_Lines() {
            // Arrange - create some test products
            Product p1 = new Product { ProductID = 1, Name = "P1" };
            Product p2 = new Product { ProductID = 2, Name = "P2" };
            // Arrange - create a new cart
            Cart target = new Cart();
            // Act
            target.AddItem(p1, 1);
            target.AddItem(p2, 1);
            CartLine[] results = target.Lines.ToArray();
            // Assert
            Assert.Equal(2, results.Length);
            Assert.Equal(p1, results[0].Product);
            Assert.Equal(p2, results[1].Product);
        }
    }
}
```

然而，如果客户已经将某个`Product`添加到购物车，我希望增加相应`CartLine`的数量，而不是创建一个新的。以下是测试代码：

```csharp
...
[Fact]
public void Can_Add_Quantity_For_Existing_Lines() {
    // Arrange - create some test products
    Product p1 = new Product { ProductID = 1, Name = "P1" };
    Product p2 = new Product { ProductID = 2, Name = "P2" };
    // Arrange - create a new cart
    Cart target = new Cart();
    // Act
    target.AddItem(p1, 1);
    target.AddItem(p2, 1);
    target.AddItem(p1, 10);
    CartLine[] results = (target.Lines ?? new())
        .OrderBy(c => c.Product.ProductID).ToArray();
    // Assert
    Assert.Equal(2, results.Length);
    Assert.Equal(11, results[0].Quantity);
    Assert.Equal(1, results[1].Quantity);
}
...
```

我还需要检查用户是否可以改变主意并从购物车中移除商品。此功能由`RemoveLine`方法实现。以下是测试代码：

```csharp
...
[Fact]
public void Can_Remove_Line() {
    // 安排 - 创建一些测试产品
    Product p1 = new Product { ProductID = 1, Name = "P1" };
    Product p2 = new Product { ProductID = 2, Name = "P2" };
    Product p3 = new Product { ProductID = 3, Name = "P3" };
    // 安排 - 创建一个新购物车
    Cart target = new Cart();
    // 安排 - 向购物车添加一些产品
    target.AddItem(p1, 1);
    target.AddItem(p2, 3);
    target.AddItem(p3, 5);
    target.AddItem(p2, 1);
    // 执行
    target.RemoveLine(p2);
    // 断言
    Assert.Empty(target.Lines.Where(c => c.Product == p2));
    Assert.Equal(2, target.Lines.Count());
}
...
```

接下来我要测试的行为是计算购物车中商品总价的能力。以下是针对此行为的测试：

```csharp
...
[Fact]
public void Calculate_Cart_Total() {
    // 安排 - 创建一些测试产品
    Product p1 = new Product { ProductID = 1, Name = "P1", Price = 100M };
    Product p2 = new Product { ProductID = 2, Name = "P2", Price = 50M };
    // 安排 - 创建一个新购物车
    Cart target = new Cart();
    // 执行
    target.AddItem(p1, 1);
    target.AddItem(p2, 1);
    target.AddItem(p1, 3);
    decimal result = target.ComputeTotalValue();
    // 断言
    Assert.Equal(450M, result);
}
...
```

最后一个测试很简单。我想确保重置购物车时其内容能被正确清除。以下是测试代码：

```csharp
...
[Fact]
public void Can_Clear_Contents() {
    // 安排 - 创建一些测试产品
    Product p1 = new Product { ProductID = 1, Name = "P1", Price = 100M };
    Product p2 = new Product { ProductID = 2, Name = "P2", Price = 50M };
    // 安排 - 创建一个新购物车
    Cart target = new Cart();
    // 安排 - 添加一些商品
    target.AddItem(p1, 1);
    target.AddItem(p2, 1);
    // 执行 - 重置购物车
    target.Clear();
    // 断言
    Assert.Empty(target.Lines);
}
...
```

有时，就像本例一样，测试某个类功能所需的代码比类本身更长、更复杂。不要让这阻碍你编写单元测试。简单类中的缺陷可能会产生巨大影响，尤其是像`Cart`在示例应用中扮演如此重要角色的类。

## 定义会话状态扩展方法

ASP.NET Core 中的会话状态功能仅存储`int`、`string`和`byte[]`类型的值。由于我想存储一个`Cart`对象，因此需要为`ISession`接口定义扩展方法，该接口提供对会话状态数据的访问，以便将`Cart`对象序列化为 JSON 格式并转换回来。我在`Infrastructure`文件夹中添加了一个名为`SessionExtensions.cs`的类文件，并定义了清单 8-23 中所示的扩展方法。

```csharp
using System.Text.Json;
namespace SportsStore.Infrastructure {
public static class SessionExtensions {
public static void SetJson(this ISession session, string key, object value) {
session.SetString(key, JsonSerializer.Serialize(value));
}
public static T? GetJson(this ISession session, string key) {
var sessionData = session.GetString(key);
return sessionData == null
? default(T) : JsonSerializer.Deserialize(sessionData);
}
}
}
```

这些方法将对象序列化为 JavaScript 对象表示法格式，从而简化了`Cart`对象的存储和检索。

## 完成 Razor 页面

当用户点击“添加到购物车”按钮时，浏览器会发送 HTTP POST 请求，购物车 Razor 页面将接收该请求。它将使用请求表单数据从数据库中获取`Product`对象，并用它来更新用户的购物车，该购物车将作为会话数据存储，供后续请求使用。清单 8-24 实现了这些功能。

```html
@page
@model CartModel
您的购物车

数量
商品
价格
小计

@foreach (var line in Model?.Cart?.Lines ?? Enumerable.Empty()) {

@line.Quantity
@line.Product.Name
@line.Product.Price.ToString("c")

@((line.Quantity * line.Product.Price).ToString("c"))

}

总计：

@Model?.Cart?.ComputeTotalValue().ToString("c")

继续购物
```

Razor Pages 允许将 HTML 内容、Razor 表达式和代码组合在单个文件中，正如我在第 23 章中解释的那样，但如果你想对 Razor Page 进行单元测试，则需要使用单独的类文件。如果你使用的是 Visual Studio，`Pages`文件夹中应该已经有一个名为`Cart.cshtml.cs`的类文件，它是由 Razor Page 模板项创建的。如果你使用的是 Visual Studio Code，则需要单独创建该类文件。无论以何种方式创建，都请使用该类文件来定义清单 8-25 中所示的类。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;
using SportsStore.Infrastructure;
using SportsStore.Models;
namespace SportsStore.Pages {
public class CartModel : PageModel {
private IStoreRepository repository;
public CartModel(IStoreRepository repo) {
repository = repo;
}
public Cart? Cart { get; set; }
public string ReturnUrl { get; set; } = "/";
public void OnGet(string returnUrl) {
ReturnUrl = returnUrl ?? "/";
Cart = HttpContext.Session.GetJson("cart") ?? new Cart();
}
public IActionResult OnPost(long productId, string returnUrl) {
Product? product = repository.Products
.FirstOrDefault(p => p.ProductID == productId);
if (product != null) {
Cart = HttpContext.Session.GetJson("cart") ?? new Cart();
Cart.AddItem(product, 1);
HttpContext.Session.SetJson("cart", Cart);
}
return RedirectToPage(new { returnUrl = returnUrl });
}
}
}
```

与 Razor Page 关联的类被称为其页面模型类，它定义了针对不同类型 HTTP 请求调用的处理程序方法，这些方法在渲染视图之前更新状态。清单 8-25 中的页面模型类名为`CartModel`，它定义了一个`OnPost`处理程序方法，用于处理 HTTP POST 请求。该方法通过从数据库中检索`Product`、从会话数据中检索用户的`Cart`，并使用该`Product`更新其内容来实现。修改后的`Cart`被存储起来，然后浏览器被重定向到同一个 Razor Page（这次将使用 GET 请求，这可以防止重新加载浏览器时触发重复的 POST 请求）。GET 请求由`OnGet`处理程序方法处理，该方法设置`ReturnUrl`和`Cart`属性的值，之后页面的 Razor 内容部分被渲染。HTML 内容中的表达式使用`CartModel`作为视图模型对象进行计算，这意味着在表达式中可以访问分配给`ReturnUrl`和`Cart`属性的值。Razor Page 生成的内容详细列出了添加到用户购物车中的产品，并提供了一个按钮，用于导航回添加产品的页面。处理程序方法使用的参数名称与`ProductSummary.cshtml`视图生成的 HTML 表单中的`input`元素相匹配。这使得 ASP.NET Core 能够将传入的表单 POST 变量与这些参数关联起来，这意味着我不需要直接处理表单。这被称为模型绑定，是简化开发的强大工具，我将在第 28 章中详细解释。

### 理解 RAZOR PAGES

初次使用 Razor Pages 时可能会感到有些陌生，尤其是如果你之前有使用 ASP.NET Core 提供的 MVC 框架功能的经验。但 Razor Pages 是对 MVC 框架的补充，我发现自己在使用控制器和视图的同时也会使用它们，因为它们非常适合那些不需要 MVC 框架复杂性的独立功能。我在第 23 章中描述了 Razor Pages，并在本书的第 3 部分和第 4 部分中展示了它们与控制器一起使用的示例。

结果是购物车的基本功能已经就位。首先，产品列表会与一个“添加到购物车”按钮一同显示，你可以通过重启 ASP.NET Core 并请求 `http://localhost:5000` 来查看，如图 8-10 所示。

![](img/338050_9_En_8_Fig10_HTML.jpg)

图 8-10 “添加到购物车”按钮

其次，当用户点击“添加到购物车”按钮时，相应的产品会被添加到购物车中，并显示购物车摘要，如图 8-11 所示。点击“继续购物”按钮会使用户返回到他们之前所在的产品页面。

![](img/338050_9_En_8_Fig11_HTML.jpg)

图 8-11 显示购物车内容

### 单元测试：RAZOR PAGES

测试 Razor Pages 可能需要大量的模拟来创建页面模型类所需的上下文对象。为了测试 `CartModel` 类定义的 `OnGet` 方法的行为，我在 `SportsStore.Tests` 项目中添加了一个名为 `CartPageTests.cs` 的类文件，并定义了以下测试：

# SportsStore 单元测试

## 单元测试说明

我不打算详细描述这些单元测试，因为有一种更简单的方法来执行这些测试，我将在下一章中解释。这个测试的复杂性在于模拟 `ISession` 接口，以便页面模型类可以使用扩展方法来检索 `Cart` 对象的 JSON 表示。`ISession` 接口只存储字节数组，而获取和反序列化字符串是通过扩展方法执行的。一旦定义了模拟对象，它们就可以被包装在上下文对象中，并用于配置页面模型类的实例，然后就可以对其进行测试。

测试页面模型类的 `OnPost` 方法的过程意味着捕获传递给 `ISession` 接口模拟的字节数组，然后反序列化它以确保它包含预期的内容。以下是我添加到 `CartPageTests` 类中的单元测试：

```csharp
...
[Fact]
public void Can_Update_Cart() {
// 准备
// - 创建一个模拟仓库
Mock mockRepo = new Mock();
mockRepo.Setup(m => m.Products).Returns((new Product[] {
new Product { ProductID = 1, Name = "P1" }
}).AsQueryable());
Cart? testCart = new Cart();
Mock mockSession = new Mock();
mockSession.Setup(s => s.Set(It.IsAny(), It.IsAny()))
.Callback((key, val) => {
testCart =
JsonSerializer.Deserialize(Encoding.UTF8.GetString(val));
});
Mock mockContext = new Mock();
mockContext.SetupGet(c => c.Session).Returns(mockSession.Object);
// 执行
CartModel cartModel = new CartModel(mockRepo.Object) {
PageContext = new PageContext(new ActionContext {
HttpContext = mockContext.Object,
RouteData = new RouteData(),
ActionDescriptor = new PageActionDescriptor()
})
};
cartModel.OnPost(1, "myUrl");
// 断言
Assert.Single(testCart.Lines);
Assert.Equal("P1", testCart.Lines.First().Product.Name);
Assert.Equal(1, testCart.Lines.First().Quantity);
}
...
```

编写有效的单元测试需要耐心和一点实验，尤其是当你测试的功能作用于 ASP.NET Core 提供的上下文对象时。

## 总结

在本章中，我开始充实 SportsStore 应用中面向客户的部分。我提供了用户按类别导航的方式，并搭建了将商品添加到购物车的基本框架。我还有很多工作要做，并将在下一章中继续开发该应用。

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;
using Microsoft.AspNetCore.Routing;
using Moq;
using SportsStore.Models;
using SportsStore.Pages;
using System.Linq;
using System.Text;
using System.Text.Json;
using Xunit;
namespace SportsStore.Tests {
public class CartPageTests {
[Fact]
public void Can_Load_Cart() {
// 准备
// - 创建一个模拟仓库
Product p1 = new Product { ProductID = 1, Name = "P1" };
Product p2 = new Product { ProductID = 2, Name = "P2" };
Mock mockRepo = new Mock();
mockRepo.Setup(m => m.Products).Returns((new Product[] {
p1, p2
}).AsQueryable());
// - 创建一个购物车
Cart testCart = new Cart();
testCart.AddItem(p1, 2);
testCart.AddItem(p2, 1);
// - 创建一个模拟页面上下文和会话
Mock mockSession = new Mock();
byte[] data =
Encoding.UTF8.GetBytes(JsonSerializer.Serialize(testCart));
mockSession.Setup(c => c.TryGetValue(It.IsAny(), out data));
Mock mockContext = new Mock();
mockContext.SetupGet(c => c.Session).Returns(mockSession.Object);
// 执行
CartModel cartModel = new CartModel(mockRepo.Object) {
PageContext = new PageContext(new ActionContext {
HttpContext = mockContext.Object,
RouteData = new RouteData(),
ActionDescriptor = new PageActionDescriptor()
})
};
cartModel.OnGet("myUrl");
// 断言
Assert.Equal(2, cartModel.Cart?.Lines.Count());
Assert.Equal("myUrl", cartModel.ReturnUrl);
}
}
}
```