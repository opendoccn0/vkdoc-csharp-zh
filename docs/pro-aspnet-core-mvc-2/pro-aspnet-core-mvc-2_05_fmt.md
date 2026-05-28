# 9. SportsStore：导航

在本章中，我继续构建 SportsStore 示例应用程序。在本章中，我将添加对应用程序导航的支持，并开始构建购物车。

## 添加导航控件

如果客户能够按类别浏览产品，SportsStore 应用程序将更加有用。我将分三个阶段完成这项工作。

* 增强 `ProductController` 类中的 `List` 操作模型，使其能够过滤仓库中的 `Product` 对象
* 重新审视并增强 URL 方案
* 创建一个类别列表，该列表将放置在网站的侧边栏中，高亮显示当前类别并链接到其他类别

### 过滤产品列表

我将从增强视图模型类 `ProductsListViewModel` 开始，该类是我在上一章中添加到 SportsStore 项目中的。我需要将当前类别传达给视图以渲染侧边栏，这是一个很好的起点。清单 9-1 显示了我对 `Models/ViewModels` 文件夹中 `ProductsListViewModel.cs` 文件所做的更改。

```csharp
using System.Collections.Generic;
using SportsStore.Models;

namespace SportsStore.Models.ViewModels {
    public class ProductsListViewModel {
        public IEnumerable Products { get; set; }
        public PagingInfo PagingInfo { get; set; }
        public string CurrentCategory { get; set; }
    }
}
```

清单 9-1. 在 `Models/ViewModels` 文件夹的 `ProductsListViewModel.cs` 文件中添加属性

我添加了一个名为 `CurrentCategory` 的属性。下一步是更新 `Product` 控制器，使 `List` 操作方法能够按类别过滤 `Product` 对象，并使用我添加到视图模型中的新属性来指示已选择的类别。清单 9-2 显示了这些更改。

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
TotalItems = repository.Products.Count()
},
CurrentCategory = category
});
}
}
```

清单 9-2：在 Controllers 文件夹的 `ProductController.cs` 文件中为 List 操作添加类别支持

我对操作方法做了三处修改。首先，我添加了一个名为 `category` 的参数。这个 `category` 参数被清单中的第二处修改所使用，即对 LINQ 查询的增强：如果 `category` 不为 `null`，则只选择那些 `Category` 属性匹配的 `Product` 对象。最后一处修改是设置我添加到 `ProductsListViewModel` 类中的 `CurrentCategory` 属性的值。然而，这些修改意味着 `PagingInfo.TotalItems` 的值计算不正确，因为它没有考虑类别筛选。稍后我会修复这个问题。

### 单元测试：更新现有单元测试

我更改了 `List` 操作方法的签名，这将导致一些现有的单元测试方法无法编译。为了解决这个问题，我需要在那些与控制器配合使用的单元测试中，向 `List` 方法传递 `null` 作为第一个参数。例如，在 `ProductControllerTests.cs` 文件的 `Can_Paginate` 测试中，单元测试的操作部分变为如下所示：

```csharp
...
[Fact]
public void Can_Paginate() {
    // 准备
    Mock mock = new Mock();
    mock.Setup(m => m.Products).Returns((new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
        new Product {ProductID = 4, Name = "P4"},
        new Product {ProductID = 5, Name = "P5"}
    }).AsQueryable());
    ProductController controller = new ProductController(mock.Object);
    controller.PageSize = 3;
    // 操作
    ProductsListViewModel result =
        controller.List(null, 2).ViewData.Model as ProductsListViewModel;
    // 断言
    Product[] prodArray = result.Products.ToArray();
    Assert.True(prodArray.Length == 2);
    Assert.Equal("P4", prodArray[0].Name);
    Assert.Equal("P5", prodArray[1].Name);
}
...
```

通过对 `category` 参数使用 `null`，我接收到了控制器从存储库中获取的所有 `Product` 对象，这与添加新参数之前的情况相同。我还需要对 `Can_Send_Pagination_View_Model` 测试进行同样的修改。

### 单元测试：类别筛选

```csharp
...
[Fact]
public void Can_Send_Pagination_View_Model() {
    // 准备
    Mock mock = new Mock();
    mock.Setup(m => m.Products).Returns((new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
        new Product {ProductID = 4, Name = "P4"},
        new Product {ProductID = 5, Name = "P5"}
    }).AsQueryable());
    // 准备
    ProductController controller =
        new ProductController(mock.Object) { PageSize = 3 };
    // 操作
    ProductsListViewModel result =
        controller.List(null, 2).ViewData.Model as ProductsListViewModel;
    // 断言
    PagingInfo pageInfo = result.PagingInfo;
    Assert.Equal(2, pageInfo.CurrentPage);
    Assert.Equal(3, pageInfo.ItemsPerPage);
    Assert.Equal(5, pageInfo.TotalItems);
    Assert.Equal(2, pageInfo.TotalPages);
}
...
```

当你进入测试思维模式后，保持单元测试与代码更改同步很快就会成为习惯。

要查看类别筛选的效果，请启动应用程序，并使用以下查询字符串选择一个类别，将端口号更改为 Visual Studio 为你的项目分配的端口号（并注意 `Soccer` 中的 `S` 要大写）：

```
http://localhost:60000/?category=Soccer
```

你将只看到 `Soccer` 类别中的产品，如图 9-1 所示。

![A338050_7_En_9_Fig1_HTML.jpg](img/A338050_7_En_9_Fig1_HTML.jpg)

图 9-1. 使用查询字符串按类别筛选

显然，用户不会希望通过 URL 来导航类别，但你可以看到，一旦基本结构就位，微小的改动如何在 MVC 应用程序中产生巨大影响。

我需要一个单元测试来正确测试类别筛选功能，以确保筛选器能够正确生成指定类别中的产品。以下是我添加到 `ProductControllerTests` 类中的测试方法：

```csharp
...
[Fact]
public void Can_Filter_Products() {
    // 准备
    // - 创建模拟存储库
    Mock mock = new Mock();
    mock.Setup(m => m.Products).Returns((new Product[] {
        new Product {ProductID = 1, Name = "P1", Category = "Cat1"},
        new Product {ProductID = 2, Name = "P2", Category = "Cat2"},
        new Product {ProductID = 3, Name = "P3", Category = "Cat1"},
        new Product {ProductID = 4, Name = "P4", Category = "Cat2"},
        new Product {ProductID = 5, Name = "P5", Category = "Cat3"}
    }).AsQueryable());
    // 准备 - 创建一个控制器并将页面大小设为 3 项
    ProductController controller = new ProductController(mock.Object);
    controller.PageSize = 3;
    // 操作
    Product[] result =
        (controller.List("Cat2", 1).ViewData.Model as ProductsListViewModel)
        .Products.ToArray();
    // 断言
    Assert.Equal(2, result.Length);
    Assert.True(result[0].Name == "P2" && result[0].Category == "Cat2");
    Assert.True(result[1].Name == "P4" && result[1].Category == "Cat2");
}
...
```

此测试创建了一个模拟存储库，其中包含属于多个类别的 `Product` 对象。通过操作方法请求一个特定类别，并检查结果以确保结果是按正确顺序排列的正确对象。

### 优化 URL 方案

没有人愿意看到或使用像 `/?category=Soccer` 这样丑陋的 URL。为了解决这个问题，我将更改 `Startup` 类的 `Configure` 方法中的路由配置，以创建一组更有用的 URL，如清单 9-3 所示。

> **注意**：务必按照清单 9-3 中显示的顺序添加新路由。路由是按照定义的顺序应用的，如果更改顺序，你会得到一些奇怪的效果。

```csharp
...
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
    app.UseDeveloperExceptionPage();
    app.UseStatusCodePages();
    app.UseStaticFiles();
    app.UseMvc(routes => {
        routes.MapRoute(
            name: null,
            template: "{category}/Page{productPage:int}",
            defaults: new { controller = "Product", action = "List" }
        );
        routes.MapRoute(
            name: null,
            template: "Page{productPage:int}",
            defaults: new { controller = "Product", action = "List", productPage = 1 }
        );
        routes.MapRoute(
            name: null,
            template: "{category}",
            defaults: new { controller = "Product", action = "List", productPage = 1 }
        );
        routes.MapRoute(
            name: null,
            template: "",
            defaults: new { controller = "Product", action = "List", productPage = 1 });
        routes.MapRoute(name: null, template: "{controller}/{action}/{id?}");
    });
    SeedData.EnsurePopulated(app);
}
...
```

清单 9-3：在 SportsStore 文件夹的 `Startup.cs` 文件中更改路由方案

表 9-1 描述了这些路由所代表的 URL 方案。我将在第 15 章和第 16 章详细解释路由系统。

**表 9-1. 路由摘要**

| URL | 指向 |
| --- | --- |
| `/` | `ProductController.List`，第 1 页 |
| `/Page2` | `ProductController.List`，第 2 页 |
| `/Soccer` | `ProductController.List`，类别 Soccer，第 1 页 |
| `/Soccer/Page2` | `ProductController.List`，类别 Soccer，第 2 页 |