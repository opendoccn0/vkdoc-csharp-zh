# ASP.NET Core 路由与视图组件

## 路由系统与 URL 生成

ASP.NET Core 路由系统被 MVC 用于处理来自客户端的传入请求，但它也会生成符合 URL 方案且可嵌入网页的出站 URL。通过同时使用路由系统处理传入请求和生成出站 URL，我可以确保应用程序中的所有 URL 保持一致。

`IUrlHelper` 接口提供了访问 URL 生成功能的途径。我在上一章创建的标签帮助器中使用过该接口及其定义的 `Action` 方法。现在，我需要生成更复杂的 URL，因此需要一种无需向标签帮助器类添加额外属性，就能从视图接收额外信息的方法。幸运的是，标签帮助器有一个很好的特性，允许将具有公共前缀的属性统一收集到一个集合中，如清单 9-4 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.AspNetCore.Mvc.Routing;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using Microsoft.AspNetCore.Razor.TagHelpers;
using SportsStore.Models.ViewModels;
using System.Collections.Generic;
namespace SportsStore.Infrastructure {
[HtmlTargetElement("div", Attributes = "page-model")]
public class PageLinkTagHelper : TagHelper {
private IUrlHelperFactory urlHelperFactory;
public PageLinkTagHelper(IUrlHelperFactory helperFactory) {
urlHelperFactory = helperFactory;
}
[ViewContext]
[HtmlAttributeNotBound]
public ViewContext ViewContext { get; set; }
public PagingInfo PageModel { get; set; }
public string PageAction { get; set; }
[HtmlAttributeName(DictionaryAttributePrefix = "page-url-")]
public Dictionary PageUrlValues { get; set; }
= new Dictionary();
public bool PageClassesEnabled { get; set; } = false;
public string PageClass { get; set; }
public string PageClassNormal { get; set; }
public string PageClassSelected { get; set; }
public override void Process(TagHelperContext context,
TagHelperOutput output) {
IUrlHelper urlHelper = urlHelperFactory.GetUrlHelper(ViewContext);
TagBuilder result = new TagBuilder("div");
for (int i = 1; i <= PageModel.TotalPages; i++) {
TagBuilder tag = new TagBuilder("a");
PageUrlValues["productPage"] = i;
tag.Attributes["href"] = urlHelper.Action(PageAction, PageUrlValues);
if (PageClassesEnabled) {
tag.AddCssClass(PageClass);
tag.AddCssClass(i == PageModel.CurrentPage
? PageClassSelected : PageClassNormal);
}
tag.InnerHtml.Append(i.ToString());
result.InnerHtml.AppendHtml(tag);
}
output.Content.AppendHtml(result.InnerHtml);
}
}
}
```
清单 9-4. 在 `Infrastructure` 文件夹的 `PageLinkTagHelper.cs` 文件中接收带前缀的值

使用 `HtmlAttributeName` 特性装饰标签帮助器属性，可以让我为元素上的属性名称指定一个前缀，在本例中该前缀为 `page-url-`。任何名称以此前缀开头的属性值都将被添加到分配给 `PageUrlValues` 属性的字典中，然后该字典会被传递给 `IUrlHelper.Action` 方法，用于生成标签帮助器所生成的 `a` 元素的 `href` 属性的 URL。

在清单 9-5 中，我向由标签帮助器处理的 `div` 元素添加了一个新属性，指定了用于生成 URL 的分类。我只向视图添加了一个新属性，但任何具有相同前缀的属性都会被添加到字典中。

```razor
@model ProductsListViewModel
@foreach (var p in Model.Products) {
@Html.Partial("ProductSummary", p)
}
```
清单 9-5. 在 `Views/Home` 文件夹的 `List.cshtml` 文件中添加新属性

在此更改之前，为分页链接生成的链接如下所示：

```
http://:/Page1
```

如果用户点击这样的页面链接，分类筛选条件将会丢失，应用程序将显示包含所有分类产品的页面。通过添加从视图模型中获取的当前分类，我生成了如下所示的 URL：

```
http://:/Chess/Page1
```

当用户点击此类链接时，当前分类将被传递给 `List` 操作方法，筛选条件将得以保留。完成此更改后，您可以访问诸如 `/Chess` 或 `/Soccer` 之类的 URL，您将看到页面底部的页面链接正确地包含了分类信息。

## 构建分类导航菜单

我需要为客户提供一种无需手动输入 URL 即可选择分类的方式。这意味着需要向他们展示可用分类的列表，并指示当前选中了哪个分类（如果有的话）。在构建应用程序的过程中，我将在多个控制器中使用此分类列表，因此我需要一个自包含且可重用的组件。

ASP.NET Core MVC 具有视图组件的概念，这对于创建诸如可重用导航控件之类的项目非常理想。视图组件是一个 C# 类，它提供少量可重用的应用程序逻辑，并能够选择和显示 Razor 分部视图。我将在第 22 章中详细描述视图组件。

在本例中，我将创建一个渲染导航菜单的视图组件，并通过从共享布局中调用该组件将其集成到应用程序中。这种方法为我提供了一个常规的 C# 类，它可以包含我需要的任何应用程序逻辑，并且可以像任何其他类一样进行单元测试。这是在保持整体 MVC 方法的同时创建应用程序较小模块的一种好方法。

### 创建导航视图组件

我创建了一个名为 `Components` 的文件夹，这是视图组件的常规存放位置，并向其中添加了一个名为 `NavigationMenuViewComponent.cs` 的类，用于定义清单 9-6 中所示的类。

```csharp
using Microsoft.AspNetCore.Mvc;
namespace SportsStore.Components {
public class NavigationMenuViewComponent : ViewComponent {
public string Invoke() {
return "Hello from the Nav View Component";
}
}
}
```
清单 9-6. `Components` 文件夹中 `NavigationMenuViewComponent.cs` 文件的内容

当在 Razor 视图中使用该组件时，会调用视图组件的 `Invoke` 方法，并且 `Invoke` 方法的结果会被插入到发送给浏览器的 HTML 中。我从一个返回字符串的简单视图组件开始，但稍后我将用动态 HTML 内容替换它。

我希望分类列表出现在所有页面上，因此我将在共享布局中使用该视图组件，而不是在特定视图中。在视图中，视图组件通过 `@await Component.InvokeAsync` 表达式使用，如清单 9-7 所示。

# SportsStore

## 清单 9-7.
在 `Views/Shared` 文件夹的 `_Layout.cshtml` 文件中使用视图组件

```cshtml
SportsStore

SPORTS STORE

@await Component.InvokeAsync("NavigationMenu")

@RenderBody()
```

我移除了占位文本，并将其替换为对 `Component.InvokeAsync` 方法的调用。该方法的参数是组件类的名称，省略了类名中的 `ViewComponent` 部分，因此 `NavigationMenu` 指定了 `NavigationMenuViewComponent` 类。如果您运行应用程序，您将看到 `Invoke` 方法的输出包含在发送给浏览器的 HTML 中，如图 9-2 所示。

![A338050_7_En_9_Fig2_HTML.jpg](img/A338050_7_En_9_Fig2_HTML.jpg)

图 9-2.

### 使用视图组件

### 生成分类列表

现在我可以回到导航视图控制器，生成一个真实的分类列表。我可以像处理页面标签助手那样，通过编程方式构建分类的 HTML，但使用视图组件的好处之一是它们可以渲染 Razor 分部视图。这意味着我可以利用视图组件生成组件列表，然后使用更具表现力的 Razor 语法来渲染显示它们的 HTML。第一步是更新视图组件，如清单 9-8 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Linq;
using SportsStore.Models;
namespace SportsStore.Components {
public class NavigationMenuViewComponent : ViewComponent {
private IProductRepository repository;
public NavigationMenuViewComponent(IProductRepository repo) {
repository = repo;
}
public IViewComponentResult Invoke() {
return View(repository.Products
.Select(x => x.Category)
.Distinct()
.OrderBy(x => x));
}
}
}
```

清单 9-8 中定义的构造函数声明了一个 `IProductRepository` 参数。当 MVC 需要创建视图组件类的实例时，它会注意到需要提供此参数，并检查 `Startup` 类中的配置，以确定应使用哪个实现对象。这与我在第 8 章的控制器中使用的依赖注入功能相同，效果也相同：允许视图组件访问数据，而无需知道将使用哪个存储库实现，如第 18 章所述。

在 `Invoke` 方法中，我使用 LINQ 选择并排序存储库中的分类集合，并将其作为参数传递给 `View` 方法，该方法会渲染默认的 Razor 分部视图，其详细信息通过 `IViewComponentResult` 对象从方法返回，我将在第 22 章更详细地描述此过程。

### 单元测试：生成分类列表

对我生成分类列表能力的单元测试相对简单。目标是创建一个按字母顺序排序且不包含重复项的分类列表，最简单的方法是提供一些确实包含重复分类且未排序的测试数据，将其传递给标签助手类，然后断言数据已被正确清理。以下是我在 `SportsStore.Tests` 项目中名为 `NavigationMenuViewComponentTests.cs` 的新类文件中定义的单元测试：

```csharp
using System.Collections.Generic;
using System.Linq;
using Microsoft.AspNetCore.Mvc.ViewComponents;
using Moq;
using SportsStore.Components;
using SportsStore.Models;
using Xunit;
namespace SportsStore.Tests {
public class NavigationMenuViewComponentTests {
[Fact]
public void Can_Select_Categories() {
// 准备
Mock<IProductRepository> mock = new Mock<IProductRepository>();
mock.Setup(m => m.Products).Returns((new Product[] {
new Product {ProductID = 1, Name = "P1", Category = "Apples"},
new Product {ProductID = 2, Name = "P2", Category = "Apples"},
new Product {ProductID = 3, Name = "P3", Category = "Plums"},
new Product {ProductID = 4, Name = "P4", Category = "Oranges"},
}).AsQueryable());
NavigationMenuViewComponent target =
new NavigationMenuViewComponent(mock.Object);
// 执行 = 获取分类集合
string[] results = ((IEnumerable<string>)(target.Invoke()
as ViewViewComponentResult).ViewData.Model).ToArray();
// 断言
Assert.True(Enumerable.SequenceEqual(new string[] { "Apples",
"Oranges", "Plums" }, results));
}
}
}
```

我创建了一个包含重复分类和未排序分类的模拟存储库实现。我断言重复项已被移除，并且强制了字母顺序排序。

## 创建视图

Razor 在处理由视图组件选择的视图时使用了不同的约定。视图的默认名称以及搜索视图的位置都与控制器使用的不同。为此，我创建了 `Views/Shared/Components/NavigationMenu` 文件夹，并在其中添加了一个名为 `Default.cshtml` 的视图文件，并添加了清单 9-9 所示的内容。

```cshtml
@model IEnumerable<string>

<a asp-action="List"
asp-controller="Product"
asp-route-category="@null"
asp-route-productPage="1">
Home
</a>

@foreach (string category in Model) {
<a asp-action="List"
asp-controller="Product"
asp-route-category="@category"
asp-route-productPage="1">
@category
</a>
}
```

此视图使用了一个内置的标签助手（我将在第 24 和 25 章中描述），来创建 `a` 元素，其 `href` 属性包含一个用于选择不同产品分类的 URL。

如果运行应用程序，您可以看到分类链接，如图 9-3 所示。如果单击某个分类，项目列表将更新，仅显示所选分类中的项目。

![A338050_7_En_9_Fig3_HTML.jpg](img/A338050_7_En_9_Fig3_HTML.jpg)

### 高亮显示当前分类

目前没有向用户提供任何反馈来指示已选择了哪个分类。也许可以从列表中的项目推断出分类，但提供一些清晰的视觉反馈似乎是个好主意。ASP.NET Core MVC 组件（如控制器和视图组件）可以通过请求上下文对象来接收有关当前请求的信息。大多数情况下，您可以依赖用于创建组件的基类来为您处理获取上下文对象，例如使用 `Controller` 基类创建控制器时。

`ViewComponent` 基类也不例外，它通过一组属性提供对上下文对象的访问。其中一个属性名为 `RouteData`，它提供有关路由系统如何处理请求 URL 的信息。

在清单 9-10 中，我使用 `RouteData` 属性访问请求数据，以获取当前所选分类的值。我可以通过创建另一个视图模型类（在实际项目中我会这样做）将分类传递给视图，但为了多样化，我将使用我在第 2 章中介绍的视图包功能。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Linq;
using SportsStore.Models;
namespace SportsStore.Components {
public class NavigationMenuViewComponent : ViewComponent {
private IProductRepository repository;
public NavigationMenuViewComponent(IProductRepository repo) {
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

在 `Invoke` 方法内部，我动态地为 `ViewBag` 对象分配了一个 `SelectedCategory` 属性，并将其值设置为当前分类，该值通过 `RouteData` 属性返回的上下文对象获取。正如我在第 2 章中解释的，`ViewBag` 是一个动态对象，允许我通过简单地赋值来定义新属性。

### 单元测试：报告所选分类

我可以通过在单元测试中读取 `ViewBag` 属性的值来测试视图组件是否正确添加了所选分类的详细信息，该值可通过 `ViewViewComponentResult` 类获得，如第 22 章所述。以下是我添加到 `NavigatioMenuViewComponentTests` 类中的测试：

```csharp
...
[Fact]
public void Indicates_Selected_Category() {
// 准备
string categoryToSelect = "Apples";
Mock mock = new Mock();
mock.Setup(m => m.Products).Returns((new Product[] {
new Product {ProductID = 1, Name = "P1", Category = "Apples"},
new Product {ProductID = 4, Name = "P2", Category = "Oranges"},
}).AsQueryable());
NavigationMenuViewComponent target =
new NavigationMenuViewComponent(mock.Object);
target.ViewComponentContext = new ViewComponentContext {
ViewContext = new ViewContext {
RouteData = new RouteData()
}
};
target.RouteData.Values["category"] = categoryToSelect;
// 执行
string result = (string)(target.Invoke() as
ViewViewComponentResult).ViewData["SelectedCategory"];
// 断言
Assert.Equal(categoryToSelect, result);
}
...
```

这个单元测试通过 `ViewComponentContext` 属性向视图组件提供路由数据，视图组件正是通过该属性接收其所有上下文数据。`ViewComponentContext` 属性通过其 `ViewContext` 属性提供对视图特定上下文数据的访问，而 `ViewContext` 又通过其 `RouteData` 属性提供对路由信息的访问。单元测试中的大部分代码都用于创建上下文对象，这些对象将以与应用程序运行时相同的方式提供所选类别，此时上下文数据由 ASP.NET Core MVC 提供。

现在我已经提供了关于所选类别的信息，可以更新视图组件选择的视图，利用这一点来改变用于设置链接样式的 CSS 类，使代表当前类别的链接与其他链接区分开来。清单 9-11 显示了我对 `Default.cshtml` 文件所做的更改。

```html
@model IEnumerable<string>

Home

@foreach (string category in Model) {

@category

}
```

我在 `class` 属性中使用了 Razor 表达式，将 `btn-primary` 类应用于代表所选类别的元素，否则应用 `btn-secondary` 类。这些类应用了不同的 Bootstrap 样式，使活动按钮更加明显，如图 9-4 所示。

![A338050_7_En_9_Fig4_HTML.jpg](img/A338050_7_En_9_Fig4_HTML.jpg)

**图 9-4.** 高亮显示所选类别

### 修正页面计数

我需要修正页面链接，使其在选中某个类别时能正常工作。目前，页面链接的数量由仓库中产品的总数决定，而不是所选类别中的产品数量。这意味着客户可以点击 `Chess` 类别的第 2 页链接，最终却看到一个空白页面，因为没有足够的国际象棋产品来填满两页。你可以在图 9-5 中看到这个问题。

![A338050_7_En_9_Fig5_HTML.jpg](img/A338050_7_En_9_Fig5_HTML.jpg)

**图 9-5.** 选中类别时显示错误的页面链接

我可以通过更新 `Product` 控制器中的 `List` 操作方法来解决这个问题，使分页信息考虑类别因素，如清单 9-12 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
using System.Linq;
using SportsStore.Models.ViewModels;
namespace SportsStore.Controllers {
public class ProductController : Controller {
private IProductRepository repository;
public int PageSize = 4;
public ProductController(IProductRepository repo) {
repository = repo;
}
public ViewResult List(string category, int productPage = 1)
=> View(new ProductsListViewModel {
Products = repository.Products
.Where(p => category == null || p.Category == category)
.OrderBy(p => p.ProductID)
.Skip((productPage - 1) * PageSize)
.Take(PageSize),
PagingInfo = new PagingInfo {
CurrentPage = productPage,
ItemsPerPage = PageSize,
TotalItems = category == null ?
repository.Products.Count() :
repository.Products.Where(e =>
e.Category == category).Count()
},
CurrentCategory = category
});
}
}
```

如果已选择某个类别，则返回该类别中的项目数量；否则，返回产品总数。现在，当我查看某个类别时，页面底部的链接会正确反映该类别中的产品数量，如图 9-6 所示。

![A338050_7_En_9_Fig6_HTML.jpg](img/A338050_7_En_9_Fig6_HTML.jpg)

**图 9-6.** 显示特定类别的页面计数

### 单元测试：特定类别的产品计数

测试我能否为不同类别生成当前产品计数很简单。我创建一个模拟仓库，其中包含一系列类别的已知数据，然后依次调用请求每个类别的 `List` 操作方法。以下是我添加到 `ProductControllerTests` 类中的单元测试方法：

```markdown
# 构建购物车

应用程序进展顺利，但在实现购物车之前，我无法销售任何产品。在本节中，我将创建如图 9-7 所示的购物车体验。任何曾在网上购物过的人都会对此感到熟悉。

![A338050_7_En_9_Fig7_HTML.jpg](img/A338050_7_En_9_Fig7_HTML.jpg)

**图 9-7.** 基本购物车流程

目录中的每个产品旁边都会显示一个“添加到购物车”按钮。点击此按钮将显示客户迄今为止所选产品的摘要，包括总价。此时，用户可以点击“继续购物”按钮返回产品目录，或点击“立即结账”按钮完成订单并结束购物会话。

## 定义购物车模型

我首先在 `Models` 文件夹中添加了一个名为 `Cart.cs` 的类文件，并用它来定义清单 9-13 中所示的类。

```csharp
using System.Collections.Generic;
using System.Linq;
namespace SportsStore.Models {
public class Cart {
private List lineCollection = new List();
public virtual void AddItem(Product product, int quantity) {
CartLine line = lineCollection
.Where(p => p.Product.ProductID == product.ProductID)
.FirstOrDefault();
if (line == null) {
lineCollection.Add(new CartLine {
Product = product,
Quantity = quantity
});
} else {
line.Quantity += quantity;
}
}
public virtual void RemoveLine(Product product) =>
lineCollection.RemoveAll(l => l.Product.ProductID == product.ProductID);
public virtual decimal ComputeTotalValue() =>
lineCollection.Sum(e => e.Product.Price * e.Quantity);
public virtual void Clear() => lineCollection.Clear();
public virtual IEnumerable Lines => lineCollection;
}
public class CartLine {
public int CartLineID { get; set; }
public Product Product { get; set; }
public int Quantity { get; set; }
}
}
```

清单 9-13：`Models`文件夹中`Cart.cs`文件的内容

`Cart`类使用在同一文件中定义的`CartLine`类来表示客户选择的产品以及用户想要购买的数量。我定义了以下方法：向购物车添加商品、从购物车中移除之前添加的商品、计算购物车中商品的总成本，以及通过移除所有商品来重置购物车。我还提供了一个属性，允许通过`IEnumerable<CartLine>`访问购物车的内容。这些都是直接了当的内容，借助少量 LINQ 即可在 C#中轻松实现。

## 单元测试：测试购物车

`Cart`类相对简单，但它具有一系列必须正常工作的关键行为。功能不佳的购物车会破坏整个 SportsStore 应用程序。我已将这些功能分解并单独进行了测试。我在`SportsStore.Tests`项目中创建了一个名为`CartTests.cs`的新单元测试文件来包含这些测试。

第一个行为与向购物车添加商品有关。如果某个给定的`Product`是首次添加到购物车，我希望添加一个新的`CartLine`。以下是测试代码，包括单元测试类定义：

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
[Fact]
public void Can_Add_Quantity_For_Existing_Lines() {
// Arrange
Product p1 = new Product { ProductID = 1, Name = "P1" };
Product p2 = new Product { ProductID = 2, Name = "P2" };
Cart target = new Cart();
// Act
target.AddItem(p1, 1);
target.AddItem(p2, 1);
target.AddItem(p1, 10);
CartLine[] results = target.Lines.ToArray();
// Assert
Assert.Equal(2, results.Length);
Assert.Equal(11, results[0].Quantity);
Assert.Equal(1, results[1].Quantity);
}
```

我还测试了从购物车中移除商品的行为：

```csharp
[Fact]
public void Can_Remove_Line() {
// Arrange
Product p1 = new Product { ProductID = 1, Name = "P1" };
Product p2 = new Product { ProductID = 2, Name = "P2" };
Cart target = new Cart();
target.AddItem(p1, 1);
target.AddItem(p2, 3);
target.AddItem(p1, 5);
// Act
target.RemoveLine(p1);
// Assert
Assert.Equal(1, target.Lines.Count());
Assert.Equal(p2, target.Lines.First().Product);
Assert.Equal(3, target.Lines.First().Quantity);
}
```

最后，我测试了计算总价值的方法：

```csharp
[Fact]
public void Can_Compute_Total_Value() {
// Arrange
Product p1 = new Product { ProductID = 1, Name = "P1", Price = 100M };
Product p2 = new Product { ProductID = 2, Name = "P2", Price = 50M };
Cart target = new Cart();
target.AddItem(p1, 1);
target.AddItem(p2, 1);
target.AddItem(p1, 3);
// Act
decimal result = target.ComputeTotalValue();
// Assert
Assert.Equal(450M, result);
}
```

这些测试确保了`Cart`类的核心功能按预期工作。现在，我需要创建一个控制器来处理购物车操作，并将购物车状态与用户会话关联起来。
```

### 购物车功能测试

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
CartLine[] results = target.Lines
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
// Arrange - create some test products
Product p1 = new Product { ProductID = 1, Name = "P1" };
Product p2 = new Product { ProductID = 2, Name = "P2" };
Product p3 = new Product { ProductID = 3, Name = "P3" };
// Arrange - create a new cart
Cart target = new Cart();
// Arrange - add some products to the cart
target.AddItem(p1, 1);
target.AddItem(p2, 3);
target.AddItem(p3, 5);
target.AddItem(p2, 1);
// Act
target.RemoveLine(p2);
// Assert
Assert.Equal(0, target.Lines.Where(c => c.Product == p2).Count());
Assert.Equal(2, target.Lines.Count());
}
...
```

接下来要测试的行为是计算购物车中商品总成本的能力。以下是此行为的测试代码：

```csharp
...
[Fact]
public void Calculate_Cart_Total() {
// Arrange - create some test products
Product p1 = new Product { ProductID = 1, Name = "P1", Price = 100M };
Product p2 = new Product { ProductID = 2, Name = "P2", Price = 50M };
// Arrange - create a new cart
Cart target = new Cart();
// Act
target.AddItem(p1, 1);
target.AddItem(p2, 1);
target.AddItem(p1, 3);
decimal result = target.ComputeTotalValue();
// Assert
Assert.Equal(450M, result);
}
...
```

最后一个测试很简单。我想确保重置购物车时，其内容被正确移除。以下是测试代码：

```csharp
...
[Fact]
public void Can_Clear_Contents() {
// Arrange - create some test products
Product p1 = new Product { ProductID = 1, Name = "P1", Price = 100M };
Product p2 = new Product { ProductID = 2, Name = "P2", Price = 50M };
// Arrange - create a new cart
Cart target = new Cart();
// Arrange - add some items
target.AddItem(p1, 1);
target.AddItem(p2, 1);
// Act - reset the cart
target.Clear();
// Assert
Assert.Equal(0, target.Lines.Count());
}
...
```

有时，就像这种情况，测试类功能所需的代码比类本身更长、更复杂。不要让这阻碍你编写单元测试。简单类中的缺陷可能会产生巨大影响，尤其是像`Cart`在示例应用程序中扮演如此重要角色的类。

### 添加“加入购物车”按钮

我需要编辑`Views/Shared/ProductSummary.cshtml`分部视图，以向产品列表添加按钮。为此，我在`Infrastructure`文件夹中添加了一个名为`UrlExtensions.cs`的类文件，并定义了清单 9-14 中所示的扩展方法。

```csharp
using Microsoft.AspNetCore.Http;
namespace SportsStore.Infrastructure {
public static class UrlExtensions {
public static string PathAndQuery(this HttpRequest request) =>
request.QueryString.HasValue
? $"{request.Path}{request.QueryString}"
: request.Path.ToString();
}
}
```

清单 9-14：`Infrastructure`文件夹中`UrlExtensions.cs`文件的内容

`PathAndQuery`扩展方法作用于`HttpRequest`类，ASP.NET 使用该类来描述 HTTP 请求。该扩展方法生成一个 URL，浏览器在购物车更新后将返回到该 URL，并考虑查询字符串（如果有）。在清单 9-15 中，我将包含该扩展方法的命名空间添加到了视图导入文件中，以便在分部视图中使用它。

```csharp
@using SportsStore.Models
@using SportsStore.Models.ViewModels
@using SportsStore.Infrastructure
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
@addTagHelper SportsStore.Infrastructure.*, SportsStore
```

清单 9-15：在`Views`文件夹中的`_ViewImports.cshtml`文件中添加命名空间

在清单 9-16 中，我更新了描述每个产品的分部视图，使其包含一个“加入购物车”按钮。

```html
@model Product

@Model.Name

@Model.Price.ToString("c")

@Model.Description

加入购物车

```

清单 9-16：在`Views/Shared`文件夹中的`ProductSummary.cshtml`文件视图中添加按钮

我添加了一个包含隐藏 `input` 元素的 `form` 元素，这些元素指定了视图模型中的 `ProductID` 值以及购物车更新后浏览器应返回的 URL。`form` 元素和其中一个 `input` 元素是使用内置的标签助手配置的，这是一种生成包含模型值并指向应用程序中控制器和操作的表单的有用方式，如第 24 章所述。另一个 `input` 元素使用了我创建的扩展方法来设置返回 URL。我还添加了一个 `button` 元素，用于将表单提交给应用程序。

**注意**

请注意，我已将表单元素的 `method` 属性设置为 `post`，这会指示浏览器使用 HTTP `POST` 请求提交表单数据。你可以将其更改为使用 `GET` 方法，但应仔细考虑这样做。HTTP 规范要求 `GET` 请求必须是幂等的，这意味着它们不能引起更改，而将产品添加到购物车显然是一种更改。关于此主题，我将在第 16 章中进一步说明，包括解释如果忽略对幂等 `GET` 请求的需求可能发生的情况。

### 启用会话

# ASP.NET 会话状态与购物车实现

我将使用会话状态来存储用户购物车的详细信息，会话状态是存储在服务器上并与用户发出的一系列请求相关联的数据。ASP.NET 提供了多种不同的方式来存储会话状态，包括将其存储在内存中，这也是我将采用的方法。这种方法具有简单性的优点，但这也意味着当应用程序停止或重启时，会话数据会丢失。启用会话需要在 `Startup` 类中添加服务和中间件，如代码清单 9-17 所示。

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
namespace SportsStore {
public class Startup {
public Startup(IConfiguration configuration) =>
Configuration = configuration;
public IConfiguration Configuration { get; }
public void ConfigureServices(IServiceCollection services) {
services.AddDbContext(options =>
options.UseSqlServer(
Configuration["Data:SportStoreProducts:ConnectionString"]));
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
app.UseMvc(routes => {
// ...为简洁起见，省略了路由配置...
});
SeedData.EnsurePopulated(app);
}
}
}
```

代码清单 9-17. 在 `SportsStore` 文件夹的 `Startup.cs` 文件中启用会话

`AddMemoryCache` 方法调用设置了内存中的数据存储。`AddSession` 方法注册了用于访问会话数据的服务，而 `UseSession` 方法则允许会话系统在客户端请求到达时自动将请求与会话关联起来。

### 实现购物车控制器

我需要一个控制器来处理“添加到购物车”按钮的点击。我在 `Controllers` 文件夹中添加了一个名为 `CartController.cs` 的新类文件，并用它来定义代码清单 9-18 中所示的类。

```csharp
using System.Linq;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using SportsStore.Infrastructure;
using SportsStore.Models;
namespace SportsStore.Controllers {
public class CartController : Controller {
private IProductRepository repository;
public CartController(IProductRepository repo) {
repository = repo;
}
public RedirectToActionResult AddToCart(int productId, string returnUrl) {
Product product = repository.Products
.FirstOrDefault(p => p.ProductID == productId);
if (product != null) {
Cart cart = GetCart();
cart.AddItem(product, 1);
SaveCart(cart);
}
return RedirectToAction("Index", new { returnUrl });
}
public RedirectToActionResult RemoveFromCart(int productId,                  string returnUrl) {
Product product = repository.Products
.FirstOrDefault(p => p.ProductID == productId);
if (product != null) {
Cart cart = GetCart();
cart.RemoveLine(product);
SaveCart(cart);
}
return RedirectToAction("Index", new { returnUrl });
}
private Cart GetCart() {
Cart cart = HttpContext.Session.GetJson("Cart") ?? new Cart();
return cart;
}
private void SaveCart(Cart cart) {
HttpContext.Session.SetJson("Cart", cart);
}
}
}
```

代码清单 9-18. `Controllers` 文件夹中 `CartController.cs` 文件的内容

关于这个控制器，有几点需要注意。首先，我使用了 ASP.NET 会话状态功能来存储和检索 `Cart` 对象，这也是 `GetCart` 方法的目的。我在上一节中注册的中间件使用 cookie 或 URL 重写将来自用户的多个请求关联起来，形成一个单一的浏览会话。一个相关的功能是会话状态，它将数据与会话关联起来。这对于 `Cart` 类来说非常理想：我希望每个用户都有自己的购物车，并且希望购物车在请求之间保持持久性。与会话关联的数据在会话过期时（通常是因为用户有一段时间没有发出请求）会被删除，这意味着我不需要管理 `Cart` 对象的存储或生命周期。

对于 `AddToCart` 和 `RemoveFromCart` 操作方法，我使用的参数名称与 `ProductSummary.cshtml` 视图中创建的 HTML 表单中的 `input` 元素相匹配。这使得 MVC 能够将传入的表单 `POST` 变量与这些参数关联起来，意味着我不需要自己处理表单。这被称为模型绑定，是简化控制器类的强大工具，我将在第 26 章中解释。

### 定义会话状态扩展方法

ASP.NET Core 中的会话状态功能仅存储 `int`、`string` 和 `byte[]` 类型的值。由于我想存储一个 `Cart` 对象，我需要为 `ISession` 接口定义扩展方法，该接口提供对会话状态数据的访问，以便将 `Cart` 对象序列化为 JSON 并转换回来。我在 `Infrastructure` 文件夹中添加了一个名为 `SessionExtensions.cs` 的类文件，并定义了代码清单 9-19 中所示的扩展方法。

# 购物车功能实现

```csharp
using Microsoft.AspNetCore.Http;
using Newtonsoft.Json;
namespace SportsStore.Infrastructure {
public static class SessionExtensions {
public static void SetJson(this ISession session, string key, object value) {
session.SetString(key, JsonConvert.SerializeObject(value));
}
public static T GetJson(this ISession session, string key) {
var sessionData = session.GetString(key);
return sessionData == null                  ? default(T) : JsonConvert.DeserializeObject(sessionData);
}
}
}
```
代码清单 9-19. `Infrastructure` 文件夹中 `SessionExtensions.cs` 文件的内容

这些方法依赖于 `Json.Net` 包将对象序列化为 JavaScript 对象表示法格式，你将在第 20 章再次遇到它。`Json.Net` 包无需手动添加到项目中，因为 MVC 已在后台使用它来提供 JSON 辅助功能，如第 21 章所述。（关于直接使用 `Json.Net` 的信息，请参阅 [`www.newtonsoft.com/json`](http://www.newtonsoft.com/json)。）

这些扩展方法使得存储和检索 `Cart` 对象变得简单。为了在控制器中将 `Cart` 添加到会话状态，我进行了如下赋值：

```csharp
...
HttpContext.Session.SetJson("Cart", cart);
...
```

`HttpContext` 属性由 `Controller` 基类提供（控制器通常派生自该类），并返回一个 `HttpContext` 对象，该对象提供关于已接收请求和正在准备响应的上下文数据。`HttpContext.Session` 属性返回一个实现 `ISession` 接口的对象，该接口正是我定义 `SetJson` 方法的类型，该方法接受指定键和要添加到会话状态的对象的参数。该扩展方法使用 `ISession` 接口提供的底层功能，将对象序列化并添加到会话状态。

为了再次检索 `Cart`，我使用另一个扩展方法，指定相同的键，如下所示：

```csharp
...
Cart cart = HttpContext.Session.GetJson("Cart");
...
```

类型参数让我可以指定期望检索的类型，该类型在反序列化过程中使用。

## 显示购物车内容

关于 `Cart` 控制器，最后需要注意的一点是，`AddToCart` 和 `RemoveFromCart` 方法都调用了 `RedirectToAction` 方法。这会产生向客户端浏览器发送 HTTP 重定向指令的效果，要求浏览器请求一个新的 URL。在本例中，我要求浏览器请求一个将调用 `Cart` 控制器的 `Index` 操作方法的 URL。

我将实现 `Index` 方法，并用它来显示 `Cart` 的内容。如果你回顾图 9-7，就会看到这是用户点击“添加到购物车”按钮时的工作流程。

我需要向将显示购物车内容的视图传递两条信息：`Cart` 对象和用户点击“继续购物”按钮时要显示的 URL。我在 `SportsStore` 项目的 `Models/ViewModels` 文件夹中创建了一个名为 `CartIndexViewModel.cs` 的新类文件，并用它来定义清单 9-20 中所示的类。

```csharp
using SportsStore.Models;
namespace SportsStore.Models.ViewModels {
public class CartIndexViewModel {
public Cart Cart { get; set; }
public string ReturnUrl { get; set; }
}
}
```
清单 9-20. `Models/ViewModels` 文件夹中 `CartIndexViewModel.cs` 文件的内容

现在有了视图模型，我可以在 `Cart` 控制器类中实现 `Index` 操作方法，如清单 9-21 所示。

```csharp
using System.Linq;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using SportsStore.Infrastructure;
using SportsStore.Models;
using SportsStore.Models.ViewModels;
namespace SportsStore.Controllers {
public class CartController : Controller {
private IProductRepository repository;
public CartController(IProductRepository repo) {
repository = repo;
}
public ViewResult Index(string returnUrl) {
return View(new CartIndexViewModel {
Cart = GetCart(),
ReturnUrl = returnUrl
});
}
// ...为简洁起见，省略了其他方法...
}
}
```
清单 9-21. 在 `Controllers` 文件夹的 `CartController.cs` 文件中实现 `Index` 操作方法

`Index` 操作从会话状态中检索 `Cart` 对象，并用它创建一个 `CartIndexViewModel` 对象，然后将其传递给 `View` 方法，用作视图模型。

显示购物车内容的最后一步是创建 `Index` 操作将渲染的视图。我创建了 `Views/Cart` 文件夹，并在其中添加了一个名为 `Index.cshtml` 的 Razor 视图文件，其标记如清单 9-22 所示。

```html
@model CartIndexViewModel
您的购物车

数量
商品
价格
小计

@foreach (var line in Model.Cart.Lines) {

@line.Quantity
@line.Product.Name
@line.Product.Price.ToString("c")

@((line.Quantity * line.Product.Price).ToString("c"))

}

总计：

@Model.Cart.ComputeTotalValue().ToString("c")

继续购物
```
清单 9-22. `Views/Cart` 文件夹中 `Index.cshtml` 文件的内容

该视图枚举购物车中的行，并为每一行向 HTML 表格中添加一行，同时显示每行总价和购物车总价。我分配给元素的类对应于 Bootstrap 的表格和文本对齐样式。

结果是购物车的基本功能已经就位。首先，产品列表会附带一个“添加到购物车”按钮，如图 9-8 所示。

![A338050_7_En_9_Fig8_HTML.jpg](img/A338050_7_En_9_Fig8_HTML.jpg)

图 9-8. “添加到购物车”按钮

其次，当用户点击“添加到购物车”按钮时，相应的产品会被添加到购物车中，并显示购物车摘要，如图 9-9 所示。点击“继续购物”按钮会将用户返回到他们之前所在的产品页面。

![A338050_7_En_9_Fig9_HTML.jpg](img/A338050_7_En_9_Fig9_HTML.jpg)

图 9-9. 显示购物车内容

## 本章小结

在本章中，我开始充实 SportsStore 应用中面向客户的部分。我提供了用户按类别导航的方式，并搭建了将商品添加到购物车的基本构建模块。我还有更多工作要做，将在下一章继续开发该应用。