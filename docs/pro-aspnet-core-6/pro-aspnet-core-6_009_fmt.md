# 重启 ASP.NET Core 并请求 `http://localhost:5000`，即可看到分类导航按钮。点击某个按钮后，商品列表会更新，仅显示所选分类中的商品，如图 8-4 所示。

![](img/338050_9_En_8_Fig4_HTML.jpg)

`图 8-4` 使用视图组件生成分类链接

## 高亮当前分类

目前没有向用户提供任何反馈来指示已选择了哪个分类。虽然可以通过列表中的商品推断出分类，但添加一些清晰的视觉反馈似乎是个好主意。ASP.NET Core 组件（如控制器和视图组件）可以通过请求上下文对象来获取当前请求的信息。大多数情况下，你可以依赖用于创建组件的基类来为你处理获取上下文对象的工作，例如使用 `Controller` 基类创建控制器时。

`ViewComponent` 基类也不例外，它通过一组属性提供对上下文对象的访问。其中一个属性名为 `RouteData`，它提供了有关路由系统如何处理请求 URL 的信息。

在代码清单 8-10 中，我使用 `RouteData` 属性访问请求数据，以获取当前所选分类的值。我可以通过创建另一个视图模型类将分类传递给视图（在实际项目中我会这样做），但为了多样化，我将使用视图包（view bag）功能，该功能允许将非结构化数据与视图模型对象一起传递给视图。我将在第 22 章详细描述此功能的工作原理。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
namespace SportsStore.Components {
public class NavigationMenuViewComponent : ViewComponent {
private IStoreRepository repository;
public NavigationMenuViewComponent(IStoreRepository repo) {
repository = repo;
}
public IViewComponentResult Invoke() {
ViewBag.SelectedCategory = RouteData?.Values["category"];
return View(repository.Products
.Select(x => x.Category)
.Distinct()
.OrderBy(x => x));
}
}
}
```

`代码清单 8-10` 在 `SportsStore/Components` 文件夹的 `NavigationMenuViewComponent.cs` 文件中传递所选分类

在 `Invoke` 方法内部，我动态地为 `ViewBag` 对象分配了一个 `SelectedCategory` 属性，并将其值设置为当前分类，该分类通过 `RouteData` 属性返回的上下文对象获取。`ViewBag` 是一个动态对象，允许我通过简单地为其赋值来定义新属性。

## 单元测试：报告所选分类

我可以通过在单元测试中读取 `ViewBag` 属性的值来测试视图组件是否正确添加了所选分类的详细信息，该值可通过 `ViewViewComponentResult` 类获取。以下是我添加到 `NavigatioMenuViewComponentTests` 类中的测试：

```csharp
...
[Fact]
public void Indicates_Selected_Category() {
// 准备
string categoryToSelect = "Apples";
Mock<IStoreRepository> mock = new Mock<IStoreRepository>();
mock.Setup(m => m.Products).Returns((new Product[] {
new Product {ProductID = 1, Name = "P1", Category = "Apples"},
new Product {ProductID = 4, Name = "P2", Category = "Oranges"},
}).AsQueryable());
NavigationMenuViewComponent target =
new NavigationMenuViewComponent(mock.Object);
target.ViewComponentContext = new ViewComponentContext {
ViewContext = new ViewContext {
RouteData = new Microsoft.AspNetCore.Routing.RouteData()
}
};
target.RouteData.Values["category"] = categoryToSelect;
// 操作
string? result = (string?)(target.Invoke()
as ViewViewComponentResult)?.ViewData?["SelectedCategory"];
// 断言
Assert.Equal(categoryToSelect, result);
}
...
```

此单元测试通过 `ViewComponentContext` 属性向视图组件提供路由数据，这是视图组件接收其所有上下文数据的方式。`ViewComponentContext` 属性通过其 `ViewContext` 属性提供对视图特定上下文数据的访问，而 `ViewContext` 又通过其 `RouteData` 属性提供对路由信息的访问。单元测试中的大部分代码用于创建上下文对象，这些对象将以与应用程序运行时相同的方式提供所选分类，而运行时上下文数据由 ASP.NET Core MVC 提供。

既然我已经提供了关于哪个分类被选中的信息，就可以更新视图组件选择的视图，并改变用于设置链接样式的 CSS 类，以便代表当前分类的链接与众不同。代码清单 8-11 显示了我对 `Default.cshtml` 文件所做的更改。

```cshtml
@model IEnumerable<string>

<li class="nav-item">
    <a class="nav-link" href="/">首页</a>
</li>

@foreach (string category in Model ?? Enumerable.Empty<string>()) {
    <li class="nav-item">
        <a class="nav-link" href="/@category">@category</a>
    </li>
}
```

`代码清单 8-11` 在 `SportsStore/Views/Shared/Components/NavigationMenu` 文件夹的 `Default.cshtml` 文件中进行高亮显示

我在 `class` 属性中使用了一个 Razor 表达式，为表示所选分类的元素应用 `btn-primary` 类，为其他元素应用 `btn-secondary` 类。这些类应用了不同的 Bootstrap 样式，使活动按钮一目了然。你可以通过重启 ASP.NET Core，请求 `http://localhost:5000`，并点击其中一个分类按钮来查看效果，如图 8-5 所示。

![](img/338050_9_En_8_Fig5_HTML.jpg)

`图 8-5` 高亮显示所选分类

## 修正页码

我需要修正页面链接，使其在选中分类时能正常工作。目前，页面链接的数量由仓库中商品的总数决定，而不是所选分类中的商品数量。这意味着客户可以点击 `Chess` 分类的第 2 页链接，最终却看到一个空白页面，因为没有足够的国际象棋商品来填满两页。你可以在图 8-6 中看到这个问题。

![](img/338050_9_En_8_Fig6_HTML.jpg)

`图 8-6` 选中分类时显示错误的页面链接

我可以通过更新 `Home` 控制器中的 `Index` 操作方法来解决这个问题，使分页信息考虑分类因素，如代码清单 8-12 所示。

# 代码清单 8-12 在 `SportsStore/Controllers` 文件夹的 `HomeController.cs` 文件中创建分类分页数据

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
using SportsStore.Models.ViewModels;
namespace SportsStore.Controllers {
public class HomeController : Controller {
private IStoreRepository repository;
public int PageSize = 4;
public HomeController(IStoreRepository repo) {
repository = repo;
}
public ViewResult Index(string? category, int productPage = 1)
=> View(new ProductsListViewModel {
Products = repository.Products
.Where(p => category == null || p.Category == category)
.OrderBy(p => p.ProductID)
.Skip((productPage - 1) * PageSize)
.Take(PageSize),
PagingInfo = new PagingInfo {
CurrentPage = productPage,
ItemsPerPage = PageSize,
TotalItems = category == null
? repository.Products.Count()
: repository.Products.Where(e =>
e.Category == category).Count()
},
CurrentCategory = category
});
}
}
```

如果已选择分类，则返回该分类中的商品数量；否则，返回商品总数。重启 `ASP.NET Core` 并请求 `http://localhost:5000`，即可看到选中分类时的变化，如图 8-7 所示。

![显示特定分类的页码](img/338050_9_En_8_Fig7_HTML.jpg)

**图 8-7** 显示特定分类的页码

## 单元测试：特定分类的商品计数

测试我能否为不同类别生成当前产品数量很简单。我创建了一个包含一系列类别中已知数据的模拟仓库，然后依次调用 `List` 操作方法请求每个类别。以下是我添加到 `HomeControllerTests` 类中的单元测试方法（你需要为此测试导入 `System` 命名空间）：

```csharp
...
[Fact]
public void Generate_Category_Specific_Product_Count() {
    // 准备
    Mock<IRepository> mock = new Mock<IRepository>();
    mock.Setup(m => m.Products).Returns((new Product[] {
        new Product {ProductID = 1, Name = "P1", Category = "Cat1"},
        new Product {ProductID = 2, Name = "P2", Category = "Cat2"},
        new Product {ProductID = 3, Name = "P3", Category = "Cat1"},
        new Product {ProductID = 4, Name = "P4", Category = "Cat2"},
        new Product {ProductID = 5, Name = "P5", Category = "Cat3"}
    }).AsQueryable<Product>());
    HomeController target = new HomeController(mock.Object);
    target.PageSize = 3;
    Func<IActionResult, ProductsListViewModel> GetModel = result
        => result?.ViewData?.Model as ProductsListViewModel;
    // 执行
    int? res1 = GetModel(target.Index("Cat1"))?.PagingInfo.TotalItems;
    int? res2 = GetModel(target.Index("Cat2"))?.PagingInfo.TotalItems;
    int? res3 = GetModel(target.Index("Cat3"))?.PagingInfo.TotalItems;
    int? resAll = GetModel(target.Index(null))?.PagingInfo.TotalItems;
    // 断言
    Assert.Equal(2, res1);
    Assert.Equal(2, res2);
    Assert.Equal(1, res3);
    Assert.Equal(5, resAll);
}
...
```

请注意，我还调用了不指定类别的 `Index` 方法，以确保也能获得正确的总计数。

## 构建购物车

应用程序进展顺利，但在实现购物车之前，我无法销售任何产品。在本节中，我将创建如图 8-8 所示的购物车体验。任何曾在网上购物过的人都会对此感到熟悉。

![基本购物车流程](img/338050_9_En_8_Fig8_HTML.jpg)

**图 8-8** 基本购物车流程

产品目录中的每个产品旁边都会显示一个“添加到购物车”按钮。点击此按钮将显示客户迄今为止所选产品的摘要，包括总价。此时，用户可以点击“继续购物”按钮返回产品目录，或点击“立即结账”按钮完成订单并结束购物会话。

## 配置 Razor Pages

到目前为止，我一直在使用 MVC 框架来定义 SportsStore 项目的功能。为了多样化，我将使用 Razor Pages（`ASP.NET Core` 支持的另一种应用程序框架）来实现购物车。清单 8-13 配置了 `Program.cs` 文件，以在 SportsStore 应用程序中启用 Razor Pages。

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
var app = builder.Build();
app.UseStaticFiles();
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

### 清单 8-13 在 SportsStore 文件夹的`Program.cs`文件中启用 Razor Pages

`AddRazorPages`方法设置了 Razor Pages 使用的服务，而`MapRazorPages`方法将 Razor Pages 注册为 URL 路由系统可用于处理请求的端点。

向`SportsStore`项目添加一个名为`Pages`的文件夹，这是 Razor Pages 的常规位置。向`Pages`文件夹添加一个名为`_ViewImports.cshtml`的 Razor 视图导入文件，内容如清单 8-14 所示。这些表达式设置了 Razor Pages 所属的命名空间，并允许在 Razor Pages 中使用 SportsStore 类，而无需指定其命名空间。

```
@namespace SportsStore.Pages
@using Microsoft.AspNetCore.Mvc.RazorPages
@using SportsStore.Models
@using SportsStore.Infrastructure
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

### 清单 8-14 `SportsStore/Pages`文件夹中`_ViewImports.cshtml`文件的内容

接下来，向`Pages`文件夹添加一个名为`_ViewStart.cshtml`的 Razor 视图启动文件，内容如清单 8-15 所示。Razor Pages 有自己的配置文件，此文件指定 SportsStore 项目中的 Razor Pages 默认将使用名为`_CartLayout`的布局文件。

```
@{
    Layout = "_CartLayout";
}
```

### 清单 8-15 `SportsStore/Pages`文件夹中`_ViewStart.cshtml`文件的内容

最后，为了提供 Razor Pages 将使用的布局，向`Pages`文件夹添加一个名为`_CartLayout.cshtml`的 Razor 视图，内容如清单 8-16 所示。

```
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>SportsStore</title>
</head>
<body>
    <h1>SPORTS STORE</h1>
    @RenderBody()
</body>
</html>
```

### 清单 8-16 `SportsStore/Pages`文件夹中`_CartLayout.cshtml`文件的内容

## 创建 Razor 页面

如果你使用的是 Visual Studio，请使用 Razor 页面模板项，并将项名称设置为`Cart.cshtml`。这将创建一个`Cart.cshtml`文件和一个`Cart.cshtml.cs`类文件。将文件内容替换为清单 8-17 所示的内容。如果你使用的是 Visual Studio Code，只需创建一个包含清单 8-17 所示内容的`Cart.cshtml`文件。

```
@page
这是购物车页面
```

### 清单 8-17 `SportsStore/Pages`文件夹中`Cart.cshtml`文件的内容

重启 ASP.NET Core 并请求`http://localhost:5000/cart`，即可看到清单 8-17 中的占位内容，如图 8-9 所示。请注意，我无需注册该页面，`/cart` URL 路径与 Razor 页面之间的映射已自动处理。

![](img/338050_9_En_8_Fig9_HTML.jpg)

### 图 8-9 Razor 页面的占位内容

## 创建“添加到购物车”按钮

在实现购物车功能之前，我需要做一些准备工作。首先，我需要创建将产品添加到购物车的按钮。为此，我在`Infrastructure`文件夹中添加了一个名为`UrlExtensions.cs`的类文件，并定义了清单 8-18 中所示的扩展方法。

```
namespace SportsStore.Infrastructure {
    public static class UrlExtensions {
        public static string PathAndQuery(this HttpRequest request) =>
            request.QueryString.HasValue
                ? $"{request.Path}{request.QueryString}"
                : request.Path.ToString();
    }
}
```

### 清单 8-18 `SportsStore/Infrastructure`文件夹中`UrlExtensions.cs`文件的内容

`PathAndQuery`扩展方法作用于`HttpRequest`类，ASP.NET Core 使用该类来描述 HTTP 请求。该扩展方法生成一个 URL，购物车更新后浏览器将返回到该 URL，并考虑查询字符串（如果有）。在清单 8-19 中，我将包含该扩展方法的命名空间添加到了视图导入文件中，以便在分部视图中使用它。

> **注意：** 这是`Views`文件夹中的视图导入文件，而不是添加到`Pages`文件夹中的那个。