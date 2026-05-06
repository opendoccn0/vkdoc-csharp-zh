# 第 8 章

## SportsStore：导航与购物车

在上一章中，我们搭建了 SportsStore 应用程序的核心基础设施。现在我们将利用这些基础设施为应用程序添加关键功能，你将开始看到在基础架构上的投入所带来的回报。我们将能够简单轻松地添加重要的面向客户的功能。

在此过程中，你还会看到 MVC 框架提供的一些额外功能。

### 添加导航控件

如果我们允许客户按类别浏览产品，SportsStore 应用程序的实用性将大大增强。

我们将分三部分来完成这项工作：

- 增强 `ProductController` 类中的 `List` 操作模型，使其能够过滤仓库中的 `Product` 对象。
- 重新审视并增强我们的 URL 方案，并修改我们的路由策略。
- 创建将放置在网站侧边栏中的类别列表，突出显示当前类别并链接到其他类别。

### 过滤产品列表

我们首先从增强视图模型类 `ProductsListViewModel` 开始。我们需要将当前类别信息传递给视图，以便渲染侧边栏，这是一个很好的起点。列表 8-1 展示了我们所做的更改。

*列表 8-1 增强 ProductsListViewModel 类*

```csharp
using System.Collections.Generic;
using SportsStore.Domain.Entities;
```



```csharp
namespace SportsStore.WebUI.Models {

public class ProductsListViewModel {

public IEnumerable<Product> Products { get; set; }

public PagingInfo PagingInfo { get; set; }

public string CurrentCategory { get; set; }

}

}
```

我们添加了一个名为 `CurrentCategory` 的新属性。下一步是更新 `ProductController` 类，以便 `List` 操作方法能够按类别筛选 `Product` 对象，并使用我们在视图模型中添加的新属性来指示已选中的类别。更改内容如清单 8-2 所示。

*清单 8-2. 为 List 操作方法添加类别支持*

```csharp
public ViewResult List(string category, int page = 1) {

ProductsListViewModel viewModel = new ProductsListViewModel {

Products = repository.Products

.Where(p => category == null || p.Category == category)

.OrderBy(p => p.ProductID)

.Skip((page - 1) * PageSize)

.Take(PageSize),

PagingInfo = new PagingInfo {

CurrentPage = page,

ItemsPerPage = PageSize,

TotalItems = repository.Products.Count()

},

CurrentCategory = category

};

return View(viewModel);

}
```

我们对这个方法做了三处更改。首先，我们添加了一个名为 `category` 的新参数。第二个更改使用了这个 `category` 参数，即对 LINQ 查询进行了增强——如果 `category` 不为 `null`，则只选择那些 `Category` 属性匹配的 `Product` 对象。最后一个更改是设置我们添加到 `ProductsListViewModel` 类中的 `CurrentCategory` 属性的值。然而，这些更改意味着 `TotalItems` 的值计算不正确——我们稍后会修复这个问题。

**单元测试：更新现有单元测试**

我们更改了 `List` 操作方法的签名，这将导致一些现有的单元测试方法无法编译。为了解决这个问题，请在那些与控制器一起工作的单元测试中，将 `null` 作为第一个参数传递给 `List` 方法。例如，在 `Can_Send_Pagination_View_Model` 测试中，单元测试的操作部分变为如下所示：

```csharp
ProductsListViewModel result = (ProductsListViewModel)controller.List(null, 2).Model;
```

通过使用 `null`，我们接收控制器从存储库中获取的所有 `Product` 对象，这与我们添加新参数之前的情况相同。

![Image 71](img/index-197_1.png)

即使只做了这些小的更改，我们也能开始看到筛选的效果。如果您启动应用程序并使用查询字符串选择一个类别，例如：

```
http://localhost:23081/?category=Soccer
```

您将只看到足球类别中的产品，如图 8-1 所示。

*图 8-1. 使用查询字符串按类别筛选*

**单元测试：类别筛选**

我们需要一个单元测试来正确测试类别筛选功能，以确保我们能够正确筛选并只接收指定类别中的产品。以下是测试代码：

```csharp
[TestMethod]

public void Can_Filter_Products() {

// 准备

// - 创建模拟存储库

Mock<IProductRepository> mock = new Mock<IProductRepository>();

mock.Setup(m => m.Products).Returns(new Product[] {

new Product {ProductID = 1, Name = "P1", Category = "Cat1"},

new Product {ProductID = 2, Name = "P2", Category = "Cat2"},

new Product {ProductID = 3, Name = "P3", Category = "Cat1"},

new Product {ProductID = 4, Name = "P4", Category = "Cat2"},

new Product {ProductID = 5, Name = "P5", Category = "Cat3"}

}.AsQueryable());

// 准备 - 创建控制器并将页面大小设置为 3 个项目

ProductController controller = new ProductController(mock.Object);

controller.PageSize = 3;

// 操作

Product[] result = ((ProductsListViewModel)controller.List("Cat2", 1).Model)

.Products.ToArray();

// 断言

Assert.AreEqual(result.Length, 2);

Assert.IsTrue(result[0].Name == "P2" && result[0].Category == "Cat2"); Assert.IsTrue(result[1].Name == "P4" && result[1].Category == "Cat2");

}
```

此测试创建了一个包含属于多个类别的 `Product` 对象的模拟存储库。通过 `Action` 方法请求一个特定类别，并检查结果以确保结果是正确的对象且顺序正确。

### 优化 URL 方案

没有人愿意看到或使用像 `/?category=Soccer` 这样丑陋的 URL。为了解决这个问题，我们将重新审视我们的路由方案，以创建一种更适合我们（和我们的客户）的 URL 方法。为了实现我们的新方案，请将 `Global.asax` 中的 `RegisterRoutes` 方法更改为与清单 8-3 一致。

*清单 8-3. 新的 URL 方案*

```csharp
public static void RegisterRoutes(RouteCollection routes) {

routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

routes.MapRoute(null,

"", // 仅匹配空 URL (即 /)

new {

controller = "Product", action = "List",

category = (string)null, page = 1

}

);

routes.MapRoute(null,

"Page{page}", // 匹配 /Page2, /Page123, 但不匹配 /PageXYZ

new { controller = "Product", action = "List", category = (string)null }, new { page = @"\d+" } // 约束：page 必须是数字

);

routes.MapRoute(null,

"{category}", // 匹配 /Football 或 /AnythingWithNoSlash

new { controller = "Product", action = "List", page = 1 }

);

routes.MapRoute(null,

"{category}/Page{page}", // 匹配 /Football/Page567

new { controller = "Product", action = "List" }, // 默认值

new { page = @"\d+" } // 约束：page 必须是数字

);

routes.MapRoute(null, "{controller}/{action}");

}
```

> **警告** 务必按照清单 8-3 中显示的顺序添加新路由。路由是按照定义的顺序应用的，如果您更改顺序，将会产生一些奇怪的效果。

表 8-1 描述了这些路由所代表的 URL 方案。我们将在第 11 章详细解释路由系统。

*表 8-1. 路由摘要*

| URL | 导向 |
|-----|----------|
| `/` | 列出所有类别的第一页产品 |
| `/Page2` | 列出指定页面（本例中为第 2 页），显示所有类别的项目 |
| `/Soccer` | 显示特定类别（本例中为足球类别）的第一页项目 |
| `/Soccer/Page2` | 显示指定类别（本例中为足球）中指定页面（本例中为第 2 页）的项目 |
| `/Anything/Else` | 调用 `Anything` 控制器上的 `Else` 操作方法 |

MVC 使用 ASP.NET 路由系统来处理来自客户端的*传入*请求，但它也生成符合我们 URL 方案且可以嵌入到网页中的*传出* URL。这样，我们就能确保应用程序中的所有 URL 都是一致的。

> **注意** 我们将在第 11 章向您展示如何对路由配置进行单元测试。

`Url.Action` 方法是生成传出链接最便捷的方式。在上一章中，我们在 `List.cshtml` 视图中使用了这个辅助方法来显示页面链接。既然我们已经添加了对类别筛选的支持，我们需要返回并将此信息传递给辅助方法，如清单 8-4 所示。

*清单 8-4. 向分页链接添加类别信息*

```csharp
@model SportsStore.WebUI.Models.ProductsListViewModel

@{

ViewBag.Title = "产品";

}

@foreach (var p in Model.Products) {

Html.RenderPartial("ProductSummary", p);

}

<div class="pager">

@Html.PageLinks(Model.PagingInfo, x => Url.Action("List",

new {page = x, category = Model.CurrentCategory}))

</div>
```

在此更改之前，我们为分页链接生成的链接是这样的：`http://<myserver>:<port>/Page2`

如果用户点击了这样的页面链接，他应用的类别筛选将会丢失，并且会看到一个包含所有类别产品的页面。通过添加我们从视图模型中获取的当前类别，我们生成如下所示的 URL：

```
http://<myserver>:<port>/Chess/Page2
```



当用户点击此类链接时，当前类别将被传递给`List`操作方法，并且筛选条件将被保留。完成此更改后，您可以访问诸如`/Chess`或`/Soccer`之类的 URL，并会看到页面底部的页面链接正确地包含了该类别。

### 构建类别导航菜单

我们现在需要为客户提供一种选择类别的方式。这意味着我们需要向他们展示可用类别的列表，并指示他们选择了哪个类别（如果有的话）。随着应用程序的构建，我们将在多个控制器中使用此类别列表，因此我们需要一个自包含且可重用的组件。

ASP.NET MVC 框架具有*子操作*的概念，这对于创建可重用的导航控件等元素非常理想。子操作依赖于名为`RenderAction`的 HTML 辅助方法，该方法允许您将任意操作方法在当前视图中的输出包含进来。在这种情况下，我们可以创建一个新的控制器（我们将其命名为`NavController`），其中包含一个操作方法（此处为`Menu`），该方法渲染一个导航菜单，并将该方法的输出注入到布局中。

这种方法为我们提供了一个真正的控制器，它可以包含我们需要的任何应用程序逻辑，并且可以像任何其他控制器一样进行单元测试。这是一种在保留整体 MVC 框架方法的同时，创建应用程序较小片段的非常好的方式。

### 创建导航控制器

右键单击`SportsStore.WebUI`项目中的`Controllers`文件夹，然后从弹出菜单中选择“添加”➤“控制器”。将新控制器的名称设置为`NavController`，从“模板”菜单中选择“空控制器”选项，然后单击“添加”以创建该类。

删除 Visual Studio 默认创建的`Index`方法，并添加清单 8-5 中所示的`Menu`操作方法。

*清单 8-5. `Menu`操作方法*

```csharp
using System.Web.Mvc;

namespace SportsStore.WebUI.Controllers {

    public class NavController : Controller {

        public string Menu() {

            return "Hello from NavController";

        }

    }

}
```

此方法返回一个预设的消息字符串，但这足以让我们在将子操作集成到应用程序其余部分时开始工作。我们希望类别列表出现在所有页面上，因此我们将在布局中渲染子操作。编辑`Views/Shared/_Layout.cshtml`文件，使其调用`RenderAction`辅助方法，如清单 8-6 所示。

*清单 8-6. 向 Razor 布局添加`RenderAction`调用*

```html
<!DOCTYPE html>

<html>

<head>

    <title>@ViewBag.Title</title>

    <link href="@Url.Content("~/Content/Site.css")" rel="stylesheet" type="text/css" />

    <script src="@Url.Content("~/Scripts/jquery-1.4.4.min.js")"

        type="text/javascript"></script>

</head>

<body>

    <div id="header">

        <div class="title">SPORTS STORE</div>

    </div>

    <div id="categories">

        @{ Html.RenderAction("Menu", "Nav"); }

    </div>

    <div id="content">

        @RenderBody()

    </div>

</body>

</html>
```

我们移除了在第 7 章中添加的占位符文本，并将其替换为对`RenderAction`方法的调用。此方法的参数是我们想要调用的操作方法（`Menu`）和我们想要使用的控制器（`Nav`）。

> **注意** `RenderAction`方法会将其内容直接写入响应流，就像第 7 章中介绍的`RenderPartial`方法一样。这意味着该方法返回`void`，因此不能与常规的 Razor `@`标签一起使用。相反，我们必须将对方法的调用包含在 Razor 代码块中（并记得用分号终止语句）。如果您不喜欢这种代码块语法，可以使用`Action`方法作为替代。

如果您运行应用程序，您会看到`Menu`操作方法的输出包含在每个页面中，如图 8-2 所示。

![Image 72](img/index-203_1.png)

*图 8-2. 显示`Menu`操作方法的输出*

### 生成类别列表

现在我们可以回到控制器并生成一个真实的类别集合。我们不想在控制器中生成类别 URL。我们将在视图中使用一个辅助方法来执行此操作。我们只需要在`Menu`操作方法中创建类别列表，我们在清单 8-7 中完成了此操作。

*清单 8-7. 实现`Menu`方法*

```csharp
using System.Collections.Generic;
using System.Linq;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.WebUI.Models;

namespace SportsStore.WebUI.Controllers {

    public class NavController : Controller {

        private IProductRepository repository;

        public NavController(IProductRepository repo) {

            repository = repo;

        }

        public PartialViewResult Menu() {

            IEnumerable<string> categories = repository.Products

                .Select(x => x.Category)

                .Distinct()

                .OrderBy(x => x);

            return PartialView(categories);

        }

    }

}
```

`Menu`操作方法非常简单。它只是使用一个 LINQ 查询来获取类别名称列表，并将其传递给视图。

**单元测试：生成类别列表**

我们生成类别列表能力的单元测试相对简单。我们的目标是创建一个按字母顺序排序且不包含重复项的列表。最简单的方法是提供一些*确实*包含重复类别且*不*按顺序排列的测试数据，将其传递给`NavController`，并断言数据已被正确清理。以下是我们使用的单元测试：

```csharp
[TestMethod]

public void Can_Create_Categories() {

    // Arrange

    // - create the mock repository

    Mock<IProductRepository> mock = new Mock<IProductRepository>();

    mock.Setup(m => m.Products).Returns(new Product[] {

        new Product {ProductID = 1, Name = "P1", Category = "Apples"},

        new Product {ProductID = 2, Name = "P2", Category = "Apples"},

        new Product {ProductID = 3, Name = "P3", Category = "Plums"},

        new Product {ProductID = 4, Name = "P4", Category = "Oranges"},

    }.AsQueryable());

    // Arrange - create the controller

    NavController target = new NavController(mock.Object);

    // Act = get the set of categories

    string[] results = ((IEnumerable<string>)target.Menu().Model).ToArray();

    // Assert

    Assert.AreEqual(results.Length, 3);

    Assert.AreEqual(results[0], "Apples");

    Assert.AreEqual(results[1], "Oranges");

    Assert.AreEqual(results[2], "Plums");

}
```

我们创建了一个包含重复类别且类别未按顺序排列的模拟仓库实现。我们断言重复项已被移除，并且强制了字母顺序排序。

### 创建分部视图

由于导航列表只是整个页面的一部分，因此为`Menu`操作方法创建一个分部视图是合理的。右键单击`NavController`类中的`Menu`方法，然后从弹出菜单中选择“添加视图”。

![Image 73](img/index-205_1.png)

将视图名称保留为`Menu`，选中创建强类型视图的选项，并输入`IEnumerable<string>`作为模型类类型，如图 8-3 所示。

*图 8-3. 创建`Menu`分部视图*

选中创建分部视图的选项。单击“添加”按钮创建视图。编辑视图内容，使其与清单 8-8 中所示的内容匹配。

*清单 8-8. `Menu`分部视图*

```html
@model IEnumerable<string>

@{

    Layout = null;

}

@Html.ActionLink("Home", "List", "Product")

@foreach (var link in Model) {

    @Html.RouteLink(link, new {

        controller = "Product",

        action = "List",

        category = link,

        page = 1

    })

}
```

我们添加了一个名为`Home`的链接，它将出现在类别列表的顶部，并将用户带回到所有产品列表的第一页，且不应用任何类别筛选。我们使用`ActionLink`辅助方法实现了这一点，该方法使用我们之前配置的路由信息生成一个 HTML 锚点元素。



我们枚举了类别名称，并使用`RouteLink`方法为每个类别创建了链接。这与`ActionLink`类似，但它允许我们提供一组名称/值对，在根据路由配置生成 URL 时会考虑这些值。如果现在对路由的讨论感到困惑，不必担心——我们将在第 11 章深入解释所有内容。

默认情况下，我们生成的链接看起来相当丑陋，因此我们定义了一些 CSS 来改善它们的外观。将清单 8-9 中所示的样式添加到`SportsStore.WebUI`项目的`Content/Site.css`文件末尾。

*清单 8-9. 类别链接的 CSS*

```
DIV#categories A
{
font: bold 1.1em "Arial Narrow","Franklin Gothic Medium",Arial; display: block; text-decoration: none; padding: .6em; color: Black;
border-bottom: 1px solid silver;
}
DIV#categories A.selected { background-color: #666; color: White; }
DIV#categories A:hover { background-color: #CCC; }
DIV#categories A.selected:hover { background-color: #666; }
```

如果你运行应用程序，可以看到类别链接，如图 8-4 所示。如果你点击一个类别，项目列表会更新，只显示所选类别中的项目。

![Image 74](img/index-207_1.png)

第 8 章 ■ SPORTSSTORE：导航与购物车

*图 8-4. 类别链接*

### 高亮当前类别

目前，我们没有向用户指示他们正在查看哪个类别。用户可能可以从列表中的项目推断出来，但最好提供一些明确的视觉反馈。

我们可以通过创建一个包含类别列表和所选类别的视图模型来实现这一点，事实上，这正是我们通常的做法。但相反，我们将演示在第 5 章 Razor 部分提到的`ViewBag`功能。此功能允许我们在不使用视图模型的情况下将数据从控制器传递到视图。清单 8-10 显示了对`Menu`操作方法的更改。

*清单 8-10. 使用 ViewBag 功能*

```csharp
public ViewResult Menu(string category = null) {
    ViewBag.SelectedCategory = category;
    IEnumerable<string> categories = repository.Products
        .Select(x => x.Category)
        .Distinct()
        .OrderBy(x => x);
    return View(categories);
}
```

第 8 章 ■ SPORTSSTORE：导航与购物车

我们向`Menu`操作方法添加了一个名为`category`的参数。此参数的值将由路由配置自动提供。在方法体内，我们在`ViewBag`对象中动态创建了一个`SelectedCategory`属性，并将其值设置为参数值。在第 5 章中，我们解释了`ViewBag`是一个动态对象，我们可以通过为它们设置值来创建新属性。

**单元测试：报告所选类别**

我们可以通过读取单元测试中`ViewBag`属性的值来测试`Menu`操作方法是否正确添加了所选类别的详细信息，该值可通过`ViewResult`类获得。以下是测试：

```csharp
[TestMethod]
public void Indicates_Selected_Category() {
    // Arrange
    // - create the mock repository
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1", Category = "Apples"},
        new Product {ProductID = 4, Name = "P2", Category = "Oranges"},
    }.AsQueryable());
    // Arrange - create the controller
    NavController target = new NavController(mock.Object);
    // Arrange - define the category to selected
    string categoryToSelect = "Apples";
    // Action
    string result = target.Menu(categoryToSelect).ViewBag.SelectedCategory;
    // Assert
    Assert.AreEqual(categoryToSelect, result);
}
```

请注意，我们不需要从`ViewBag`转换属性值。这是使用`ViewBag`对象优于`ViewData`的优点之一。

既然我们提供了关于哪个类别被选中的信息，我们可以更新视图以利用这一点，并为代表所选类别的 HTML 锚点元素添加一个 CSS 类。清单 8-11 显示了对`Menu.cshtml`分部视图的更改。

第 8 章 ■ SPORTSSTORE：导航与购物车

*清单 8-11. 高亮所选类别*

```html
@model IEnumerable<string>
@{
    Layout = null;
}
@Html.ActionLink("Home", "List", "Product")
@foreach (var link in Model) {
    @Html.RouteLink(link,
        new {
            controller = "Product",
            action = "List",
            category = link,
            page = 1
        },
        new {
            @class = link == ViewBag.SelectedCategory ? "selected" : null
        }
    )
}
```

我们利用了`RouteLink`方法的一个重载版本，它允许我们提供一个对象，该对象的属性将作为属性添加到 HTML 锚点元素中。在这种情况下，代表当前所选类别的链接被分配了`selected` CSS 类。

■ **注意** 请注意，我们在传递给`RouteLink`辅助方法的新参数的匿名对象中使用了`@class`。这不是 Razor 标签。我们使用 C#特性来避免 HTML 关键字`class`（用于为元素分配 CSS 样式）与 C#中相同单词的用法（用于创建类）之间的冲突。`@`字符允许我们使用保留关键字而不会混淆编译器。如果我们只调用参数`class`（不带`@`），编译器会假定我们正在定义一个新的 C#类型。当我们使用`@`字符时，编译器知道我们想要在匿名类型中创建一个*名为*`class`的参数，并且我们得到了所需的结果。

运行应用程序会显示类别高亮的效果，你也可以在图 8-5 中看到。

![Image 75](img/index-210_1.png)

![Image 76](img/index-210_2.png)

第 8 章 ■ SPORTSSTORE：导航与购物车

*图 8-5. 高亮所选类别*

### 修正页码

我们需要做的最后一件事是修正页面链接，使其在选中类别时能正常工作。目前，页面链接的数量由产品总数决定，而不是所选类别中的产品数量。这意味着客户可以点击 Chess 类别的第 2 页链接，最终得到一个空白页面，因为没有足够的 Chess 产品来填满第二页。你可以在图 8-6 中看到这种情况。

*图 8-6. 选中类别时显示错误的页面链接*

第 8 章 ■ SPORTSSTORE：导航与购物车

我们可以通过更新`ProductController`中的`List`操作方法来解决这个问题，使分页信息考虑到类别。你可以在清单 8-12 中看到所需的更改。

*清单 8-12. 创建类别感知的分页数据*

```csharp
public ViewResult List(string category, int page = 1) {
    ProductsListViewModel viewModel = new ProductsListViewModel {
        Products = repository.Products
            .Where(p => category == null ? true : p.Category == category)
            .OrderBy(p => p.ProductID)
            .Skip((page - 1) * PageSize)
            .Take(PageSize),
        PagingInfo = new PagingInfo {
            CurrentPage = page,
            ItemsPerPage = PageSize,
            TotalItems = category == null ?
                repository.Products.Count() :
                repository.Products.Where(e => e.Category == category).Count()
        },
        CurrentCategory = category
    };
    return View(viewModel);
}
```

如果选择了类别，我们返回该类别中的项目数量；如果没有，则返回产品总数。

**单元测试：类别特定的产品计数**

测试我们能够为不同类别生成当前产品计数非常简单——我们创建一个包含一系列类别中已知数据的模拟仓库，然后依次调用请求每个类别的`List`操作方法。我们还将调用不指定类别的`List`方法，以确保也能获得正确的总计数。以下是单元测试：

```csharp
[TestMethod]
public void Generate_Category_Specific_Product_Count() {
    // Arrange
    // - create the mock repository
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
```



```csharp
mock.Setup(m => m.Products).Returns(new Product[] {
    new Product {ProductID = 1, Name = "P1", Category = "Cat1"},
    new Product {ProductID = 2, Name = "P2", Category = "Cat2"},
    new Product {ProductID = 3, Name = "P3", Category = "Cat1"},
    new Product {ProductID = 4, Name = "P4", Category = "Cat2"},
    new Product {ProductID = 5, Name = "P5", Category = "Cat3"}
}.AsQueryable());
```

![Image 77](img/index-212_1.png)

## 第 8 章 ■ SPORTSSTORE：导航与购物车

```csharp
// Arrange - 创建控制器并将页面大小设为 3 个商品
ProductController target = new ProductController(mock.Object);
target.PageSize = 3;

// Action - 测试不同类别的商品数量
int res1 = ((ProductsListViewModel)target.List("Cat1").Model).PagingInfo.TotalItems;
int res2 = ((ProductsListViewModel)target.List("Cat2").Model).PagingInfo.TotalItems;
int res3 = ((ProductsListViewModel)target.List("Cat3").Model).PagingInfo.TotalItems;
int resAll = ((ProductsListViewModel)target.List(null).Model).PagingInfo.TotalItems;

// Assert
Assert.AreEqual(res1, 2);
Assert.AreEqual(res2, 2);
Assert.AreEqual(res3, 1);
Assert.AreEqual(resAll, 5);
```

现在，当我们查看某个类别时，页面底部的链接会正确反映该类别中的商品数量，如图 8-7 所示。

*图 8-7. 显示特定类别的页面计数*

## 第 8 章 ■ SPORTSSTORE：导航与购物车

### 构建购物车

我们的应用程序进展顺利，但在实现购物车之前，我们还无法销售任何商品。

在本节中，我们将创建如图 8-8 所示的购物车体验。任何曾在网上购物过的人都会对此感到熟悉。

*图 8-8. 基本购物车流程*

在我们的商品目录中，每件商品旁边都会显示一个**添加到购物车**按钮。点击此按钮将显示客户迄今为止所选商品的摘要，包括总价。此时，用户可以点击**继续购物**按钮返回商品目录，或点击**立即结账**按钮完成订单并结束购物会话。

### 定义购物车实体

购物车是我们应用程序业务领域的一部分，因此通过在领域模型中创建一个实体来表示购物车是合理的。在`SportsStore.Domain`项目的`Entities`文件夹中添加一个名为`Cart`的类。这些类如清单 8-13 所示。

*清单 8-13. 购物车领域实体*

```csharp
using System.Collections.Generic;
using System.Linq;

namespace SportsStore.Domain.Entities {
    public class Cart {
        private List<CartLine> lineCollection = new List<CartLine>();

        public void AddItem(Product product, int quantity) {
            CartLine line = lineCollection
                .Where(p => p.Product.ProductID == product.ProductID)
                .FirstOrDefault();
            if (line == null) {
                lineCollection.Add(new CartLine { Product = product, Quantity = quantity });
            } else {
                line.Quantity += quantity;
            }
        }

        public void RemoveLine(Product product) {
            lineCollection.RemoveAll(l => l.Product.ProductID == product.ProductID);
        }

        public decimal ComputeTotalValue() {
            return lineCollection.Sum(e => e.Product.Price * e.Quantity);
        }

        public void Clear() {
            lineCollection.Clear();
        }

        public IEnumerable<CartLine> Lines {
            get { return lineCollection; }
        }
    }

    public class CartLine {
        public Product Product { get; set; }
        public int Quantity { get; set; }
    }
}
```

`Cart`类使用在同一文件中定义的`CartLine`来表示客户选择的商品以及用户想要购买的数量。我们定义了以下方法：向购物车添加商品、从购物车中移除之前添加的商品、计算购物车中商品的总价，以及通过移除所有选择来重置购物车。我们还提供了一个属性，允许通过`IEnumerable<CartLine>`访问购物车的内容。这些都是直截了当的内容，借助少量 LINQ 即可在 C#中轻松实现。

**单元测试：测试购物车**



`Cart`类相对简单，但它具有一系列重要的行为，我们必须确保这些行为正常工作。一个功能异常的购物车会破坏整个`SportsStore`应用程序。我们已经分解了这些功能并逐一进行了测试。

第一个行为与向购物车添加商品有关。如果某个`Product`是首次添加到购物车，我们希望添加一个新的`CartLine`。以下是测试：

```
[TestMethod]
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
    Assert.AreEqual(results.Length, 2);
    Assert.AreEqual(results[0].Product, p1);
    Assert.AreEqual(results[1].Product, p2);
}
```

然而，如果客户已经将某个`Product`添加到购物车，我们希望增加对应`CartLine`的数量，而不是创建一个新的。以下是测试：

```
[TestMethod]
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
    CartLine[] results = target.Lines.OrderBy(c => c.Product.ProductID).ToArray();
    // Assert
    Assert.AreEqual(results.Length, 2);
    Assert.AreEqual(results[0].Quantity, 11);
    Assert.AreEqual(results[1].Quantity, 1);
}
```

我们还需要检查用户是否可以改变主意并从购物车中移除商品。此功能由`RemoveLine`方法实现。以下是测试：

```
[TestMethod]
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
    Assert.AreEqual(target.Lines.Where(c => c.Product == p2).Count(), 0);
    Assert.AreEqual(target.Lines.Count(), 2);
}
```

接下来我们要测试的行为是计算购物车中商品总价的能力。以下是此行为的测试：

```
[TestMethod]
public void Calculate_Cart_Total() {
    // Arrange - create some test products
    Product p1 = new Product { ProductID = 1, Name = "P1", Price = 100M};
    Product p2 = new Product { ProductID = 2, Name = "P2" , Price = 50M};
    // Arrange - create a new cart
    Cart target = new Cart();
    // Act
    target.AddItem(p1, 1);
    target.AddItem(p2, 1);
    target.AddItem(p1, 3);
    decimal result = target.ComputeTotalValue();
    // Assert
    Assert.AreEqual(result, 450M);
}
```

最后一个测试非常简单。我们想确保重置购物车时其内容被正确清除。以下是测试：

```
[TestMethod]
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
    Assert.AreEqual(target.Lines.Count(), 0);
}
```

有时，就像本例一样，测试某个类型功能所需的代码比该类型本身要长得多、复杂得多。不要让这阻碍你编写单元测试。简单类中的缺陷，尤其是像`Cart`在我们的应用程序中扮演如此重要角色的类，可能会产生巨大的影响。

### 添加“添加到购物车”按钮



我们需要编辑 `Views/Shared/ProductSummary.cshtml` 分部视图，为产品列表添加按钮。具体更改如代码清单 8-14 所示。

*代码清单 8-14：为产品摘要分部视图添加按钮*

```
@model SportsStore.Domain.Entities.Product

<div class="item">
    <h3>@Model.Name</h3>
    @Model.Description
    @using(Html.BeginForm("AddToCart", "Cart")) {
        @Html.HiddenFor(x => x.ProductID)
        @Html.Hidden("returnUrl", Request.Url.PathAndQuery)
        <input type="submit" value="+ 加入购物车" />
    }
    <h4>@Model.Price.ToString("c")</h4>
</div>
```

我们添加了一个 Razor 代码块，为列表中的每个产品创建了一个小型 HTML 表单。当提交此表单时，它将调用 `Cart` 控制器中的 `AddToCart` 操作方法（我们稍后将实现此方法）。

**注意** 默认情况下，`BeginForm` 辅助方法会创建一个使用 HTTP POST 方法的表单。你可以将其改为使用 GET 方法，但需要慎重考虑。HTTP 规范要求 GET 请求必须是*幂等的*，这意味着它们不能引起状态变化，而将产品添加到购物车显然是一种状态变化。我们将在第 9 章进一步讨论此话题，包括解释如果忽略 GET 请求幂等性要求可能导致的后果。

我们希望保持这些按钮的样式与应用程序其余部分一致，因此将代码清单 8-15 中所示的 CSS 添加到 `Content/Site.css` 文件的末尾。

*代码清单 8-15：设置按钮样式*

```
FORM { margin: 0; padding: 0; }
DIV.item FORM { float:right; }
DIV.item INPUT {
    color:White; background-color: #333; border: 1px solid black; cursor:pointer;
}
```

**在页面中创建多个 HTML 表单**

在每个产品列表中使用 `Html.BeginForm` 辅助方法，意味着每个“加入购物车”按钮都在其独立的 HTML 表单元素中呈现。如果你一直使用 ASP.NET Web Forms 进行开发，可能会对此感到惊讶，因为 Web Forms 限制每个页面只能有一个表单。而 ASP.NET MVC 不限制每页的表单数量，你可以根据需要创建任意多个表单。

我们并非出于技术原因必须为每个按钮创建表单。然而，由于每个表单都会回发到同一个控制器方法，只是参数值集合不同，因此这是一种处理按钮点击的简洁且简单的方式。

### 实现购物车控制器

我们需要创建一个控制器来处理“加入购物车”按钮的点击。创建一个名为 `CartController` 的新控制器，并编辑其内容，使其与代码清单 8-16 一致。

*代码清单 8-16：创建购物车控制器*

```
using System.Linq;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Controllers {
    public class CartController : Controller {
        private IProductRepository repository;

        public CartController(IProductRepository repo) {
            repository = repo;
        }

        public RedirectToRouteResult AddToCart(int productId, string returnUrl) {
            Product product = repository.Products
                .FirstOrDefault(p => p.ProductID == productId);
            if (product != null) {
                GetCart().AddItem(product, 1);
            }
            return RedirectToAction("Index", new { returnUrl });
        }

        public RedirectToRouteResult RemoveFromCart(int productId, string returnUrl) {
            Product product = repository.Products
                .FirstOrDefault(p => p.ProductID == productId);
            if (product != null) {
                GetCart().RemoveLine(product);
            }
            return RedirectToAction("Index", new { returnUrl });
        }

        private Cart GetCart() {
            Cart cart = (Cart)Session["Cart"];
            if (cart == null) {
                cart = new Cart();
                Session["Cart"] = cart;
            }
            return cart;
        }
    }
}
```

关于此控制器有几点需要注意。首先，我们使用 ASP.NET 会话状态功能来存储和检索 `Cart` 对象。这正是 `GetCart` 方法的目的。



### 会话状态与购物车管理

`nice session` 功能利用 Cookie 或 URL 重写将来自同一用户的请求关联起来，形成单个浏览会话。一个相关功能是会话状态，它允许我们将数据与会话关联起来。这非常适合我们的 `Cart` 类。我们希望每个用户拥有自己的购物车，并且购物车在请求之间保持持久性。与会话关联的数据会在会话过期时被删除（通常是因为用户一段时间未发起请求），这意味着我们无需管理 `Cart` 对象的存储或生命周期。要将对象添加到会话状态，我们只需在 `Session` 对象上设置某个键的值，如下所示：

```
Session["Cart"] = cart;
```

要再次检索对象，我们只需读取相同的键，如下所示：

```
Cart cart = (Cart)Session["Cart"];
```

**提示** 默认情况下，会话状态对象存储在 ASP.NET 服务器的内存中，但你可以配置一系列不同的存储方式，包括使用 SQL 数据库。

对于 `AddToCart` 和 `RemoveFromCart` 方法，我们使用的参数名称与在 `ProductSummary.cshtml` 视图中创建的 HTML 表单中的输入元素相匹配。这使得 MVC 框架能够将传入的表单 POST 变量与这些参数关联起来，意味着我们无需自行处理表单。

### 显示购物车内容

关于 Cart 控制器，最后需要注意的一点是，`AddToCart` 和 `RemoveFromCart` 方法都调用了 `RedirectToAction` 方法。这会向客户端浏览器发送一个 HTTP 重定向指令，要求浏览器请求一个新的 URL。在本例中，我们要求浏览器请求一个将调用 Cart 控制器的 `Index` 操作方法的 URL。

我们将实现 `Index` 方法，并用它来显示购物车的内容。如果你回顾图 8-8，就会看到这是用户点击“添加到购物车”按钮时的工作流程。

我们需要向显示购物车内容的视图传递两条信息：`Cart` 对象，以及用户点击“继续购物”按钮时要显示的 URL。为此，我们将创建一个简单的视图模型类。在 `SportsStore.WebUI` 项目的 `Models` 文件夹中创建一个名为 `CartIndexViewModel` 的新类。该类的内容如清单 8-17 所示。

*清单 8-17\. `CartIndexViewModel` 类*

```
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Models {

public class CartIndexViewModel {

public Cart Cart { get; set; }

public string ReturnUrl { get; set; }

}

}
```

![图片 78](img/index-221_1.png)

第 8 章 ■ SPORTSSTORE：导航与购物车

现在我们有了视图模型，可以在 Cart 控制器类中实现 `Index` 操作方法，如清单 8-18 所示。

*清单 8-18\. `Index` 操作方法*

```
public ViewResult Index(string returnUrl) {

return View(new CartIndexViewModel {

Cart = GetCart(),

ReturnUrl = returnUrl

});

}
```

最后一步是创建新视图来显示购物车内容。右键单击 `Index` 方法，从弹出菜单中选择“添加视图”。将视图名称设置为 `Index`，勾选创建强类型视图的选项，并选择 `CartIndexViewModel` 作为模型类，如图 8-9 所示。

*图 8-9\. 添加 `Index` 视图*

第 8 章 ■ SPORTSSTORE：导航与购物车

我们希望购物车内容的显示与应用程序其他页面保持一致，因此确保勾选使用布局的选项，并保持文本框为空，以便使用默认的 `_Layout.cshtml` 文件。点击“添加”创建视图，并编辑其内容，使其与清单 8-19 一致。

*清单 8-19\. `Index` 视图*

```
@model SportsStore.WebUI.Models.CartIndexViewModel

@{

ViewBag.Title = "Sports Store: Your Cart";

}

<h2>Your cart</h2>

<table width="90%" align="center">

<thead><tr>

<th align="center">Quantity</th>

<th align="left">Item</th>

<th align="right">Price</th>

<th align="right">Subtotal</th>

</tr></thead>

<tbody>

@foreach(var line in Model.Cart.Lines) {

<tr>
```



<td align="center">`@line.Quantity`</td>

<td align="left">`@line.Product.Name`</td>

<td align="right">`@line.Product.Price.ToString("c")`</td>

<td align="right">`@((line.Quantity * line.Product.Price).ToString("c"))`</td>

</tr>

}

</tbody>

<tfoot><tr>

<td colspan="3" align="right">总计：</td>

<td align="right">

`@Model.Cart.ComputeTotalValue().ToString("c")`

</td>

</tr></tfoot>

</table>

<p align="center" class="actionButtons">

<a href="@Model.ReturnUrl">继续购物</a>

</p>

这个视图看起来比实际复杂。它只是枚举购物车中的行，并为每一行向 HTML 表格添加一行，同时显示每行总价和购物车总价。最后一步是添加一些额外的 CSS。将清单 8-20 中的样式添加到 `Site.css` 文件中。

![图片 79](img/index-223_1.png)

## 第 8 章 ■ SPORTSSTORE：导航与购物车

*清单 8-20\. 用于显示购物车内容的 CSS*

```
H2 { margin-top: 0.3em }

TFOOT TD { border-top: 1px dotted gray; font-weight: bold; }

.actionButtons A, INPUT.actionButtons {

font: .8em Arial; color: White; margin: .5em;

text-decoration: none; padding: .15em 1.5em .2em 1.5em;

background-color: #353535; border: 1px solid black;

}
```

现在我们已经实现了购物车的基本功能。当我们点击“添加到购物车”按钮时，相应的商品会被添加到购物车中，并显示购物车摘要，如图 8-10 所示。我们可以点击“继续购物”按钮，返回之前的商品页面——整个过程非常流畅和便捷。

*图 8-10\. 显示购物车内容*

我们还有更多工作要做。我们需要允许用户从购物车中移除商品，并完成购买。我们将在本章后面实现这些功能。接下来，我们将重新审视 `Cart` 控制器的设计，并做一些修改。

### 使用模型绑定

MVC 框架使用一种称为*模型绑定*的系统，从 HTTP 请求中创建 C# 对象，以便将它们作为参数值传递给操作方法。例如，这就是 MVC 处理表单的方式。框架会查看目标操作方法的参数，并使用*模型绑定器*获取表单输入元素的值，并将其转换为同名参数的类型。

模型绑定器可以从请求中可用的任何信息创建 C# 类型。这是 MVC 框架的核心特性之一。我们将创建一个自定义模型绑定器来改进我们的 `CartController` 类。

我们喜欢在 `Cart` 控制器中使用会话状态功能来存储和管理 `Cart` 对象，但我们*真的*不喜欢我们处理它的方式。这与我们基于操作方法参数的应用程序模型的其他部分不匹配。除非我们模拟基类的 `Session` 参数，否则我们无法正确地对 `CartController` 类进行单元测试，这意味着要模拟 `Controller` 类以及一大堆我们宁愿不处理的其他东西。

为了解决这个问题，我们将创建一个自定义模型绑定器，用于获取会话数据中包含的 `Cart` 对象。然后，MVC 框架将能够创建 `Cart` 对象，并将它们作为参数传递给 `CartController` 类中的操作方法。模型绑定功能非常强大且灵活。我们将在第 17 章更深入地探讨这个特性，但这是一个很好的入门示例。

### 创建自定义模型绑定器

我们通过实现 `IModelBinder` 接口来创建自定义模型绑定器。在 `SportsStore.WebUI` 项目中创建一个名为 `Binders` 的新文件夹，并在该文件夹中创建 `CartModelBinder` 类。

清单 8-21 显示了此类的实现。

*清单 8-21\. CartModelBinder 类*

```
using System;
using System.Web.Mvc;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Binders {
    public class CartModelBinder : IModelBinder {
        private const string sessionKey = "Cart";

        public object BindModel(ControllerContext controllerContext,
                                ModelBindingContext bindingContext) {
            // 从会话中获取 Cart
            Cart cart = (Cart)controllerContext.HttpContext.Session[sessionKey];

            // 如果会话数据中没有 Cart，则创建一个
            if (cart == null) {
                cart = new Cart();
                controllerContext.HttpContext.Session[sessionKey] = cart;
            }

            // 返回购物车
            return cart;
        }
    }
}
```

`IModelBinder` 接口定义了一个方法：`BindModel`。提供这两个参数是为了使创建领域模型对象成为可能。`ControllerContext` 提供了对控制器类拥有的所有信息的访问，包括来自客户端的请求详细信息。`ModelBindingContext` 提供了关于你被要求构建的模型对象的信息以及简化构建过程的工具。我们将在第 17 章回到这个类。

就我们的目的而言，`ControllerContext` 类是我们感兴趣的。它具有 `HttpContext` 属性，该属性又具有一个 `Session` 属性，允许我们获取和设置会话数据。我们通过从会话数据中读取一个键值来获取 `Cart`，如果不存在，则创建一个 `Cart`。

我们需要告诉 MVC 框架，它可以使用我们的 `CartModelBinder` 类来创建 `Cart` 的实例。我们在 `Global.asax` 的 `Application_Start` 方法中执行此操作，如清单 8-22 所示。

*清单 8-22\. 注册 CartModelBinder 类*

```
protected void Application_Start() {
    AreaRegistration.RegisterAllAreas();
    RegisterGlobalFilters(GlobalFilters.Filters);
    RegisterRoutes(RouteTable.Routes);
    ControllerBuilder.Current.SetControllerFactory(new NinjectControllerFactory());
    ModelBinders.Binders.Add(typeof(Cart), new CartModelBinder());
}
```

现在我们可以更新 `CartController` 类，移除 `GetCart` 方法，并依赖我们的模型绑定器。清单 8-23 显示了这些更改。

*清单 8-23\. 在 CartController 中依赖模型绑定器*

```
using System.Linq;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Models;

namespace SportsStore.WebUI.Controllers {
    public class CartController : Controller {
        private IProductRepository repository;

        public CartController(IProductRepository repo) {
            repository = repo;
        }

        public RedirectToRouteResult AddToCart(Cart cart, int productId, string returnUrl) {
            Product product = repository.Products
                .FirstOrDefault(p => p.ProductID == productId);
            if (product != null) {
                cart.AddItem(product, 1);
            }
            return RedirectToAction("Index", new { returnUrl });
        }

        public RedirectToRouteResult RemoveFromCart(Cart cart,
            int productId, string returnUrl) {
            Product product = repository.Products
                .FirstOrDefault(p => p.ProductID == productId);
            if (product != null) {
                cart.RemoveLine(product);
            }
            return RedirectToAction("Index", new { returnUrl });
        }

        public ViewResult Index(Cart cart, string returnUrl) {
            return View(new CartIndexViewModel {
                Cart = cart,
                ReturnUrl = returnUrl
            });
        }
    }
}
```

我们已经移除了 `GetCart` 方法，并为每个操作方法添加了一个 `Cart` 参数。

当 MVC 框架收到一个需要调用（例如）`AddToCart` 方法的请求时，它首先查看该操作方法的参数。它会检查可用的绑定器列表，并尝试找到一个可以为每个参数类型创建实例的绑定器。我们的自定义绑定器被要求创建一个 `Cart` 对象，它通过与会话状态功能协作来完成此操作。通过我们的绑定器和默认绑定器，MVC 框架能够创建调用操作方法所需的一组参数。然后它就这样做了，允许我们重构控制器，使其在收到请求时，对于 `Cart` 对象是如何创建的没有任何视图。



使用自定义模型绑定器有几个好处。首先，我们将创建`Cart`的逻辑与控制器分离，这样可以在不修改控制器的情况下更改存储`Cart`对象的方式。第二个好处是，任何处理`Cart`对象的控制器类都可以简单地将它们声明为操作方法参数，并利用自定义模型绑定器。第三个好处，也是我们认为最重要的，是现在可以对`Cart`控制器进行单元测试，而无需模拟大量 ASP.NET 基础结构。

