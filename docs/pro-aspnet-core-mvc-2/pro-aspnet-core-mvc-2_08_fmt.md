# 11. SportsStore：管理

在本章中，我将继续构建 SportsStore 应用程序，为站点管理员提供管理订单和产品的方法。

## 管理订单

在上一章中，我添加了接收客户订单并将其存储在数据库中的支持。在本章中，我将创建一个简单的管理工具，允许我查看已收到的订单并将其标记为已发货。

### 增强模型

我需要做的第一个更改是增强模型，以便记录哪些订单已发货。清单 11-1 显示了向`Order`类添加一个新属性，该类定义在`Models`文件夹的`Order.cs`文件中。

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
[BindNever]
public bool Shipped { get; set; }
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

清单 11-1. 在`Models`文件夹的`Order.cs`文件中添加属性

这种扩展和调整模型以支持不同功能的迭代方法是 MVC 开发的典型特征。在理想情况下，您可以在项目开始时完全定义模型类，并围绕它们构建应用程序，但这仅适用于最简单的项目。实际上，随着对需求理解的深入和发展，迭代开发是意料之中的。

Entity Framework Core 迁移使此过程更加容易，因为您无需通过编写自己的 SQL 命令来手动保持数据库架构与模型类的同步。要更新数据库以反映向`Order`类添加了`Shipped`属性，请打开一个新的命令提示符或 PowerShell 窗口，导航到 SportsStore 项目文件夹（即包含`Startup.cs`文件的文件夹），然后运行以下命令：

```
dotnet ef migrations add ShippedOrders
```

当应用程序启动并且`SeedData`类调用 Entity Framework Core 提供的`Migrate`方法时，迁移将自动应用。

### 添加操作和视图

显示和更新数据库中订单集所需的功能相对简单，因为它建立在我在前几章中创建的功能和基础设施之上。在清单 11-2 中，我向`Order`控制器添加了两个新的操作方法。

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
public ViewResult List() =>
View(repository.Orders.Where(o => !o.Shipped));
[HttpPost]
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

清单 11-2. 在`Controllers`文件夹的`OrderController.cs`文件中添加操作方法

`List`方法选择仓库中所有`Shipped`值为`false`的`Order`对象，并将它们传递给默认视图。这是我用来向管理员显示未发货订单列表的操作方法。

`MarkShipped`方法将接收一个 POST 请求，该请求指定订单的 ID，用于从仓库中定位对应的`Order`对象，以便将`Shipped`属性设置为`true`并保存。

为了显示未发货订单列表，我在`Views/Order`文件夹中添加了一个名为`List.cshtml`的 Razor 视图文件，并添加了清单 11-3 中所示的标记。使用`table`元素显示每个订单的部分详细信息，包括已购买产品的详细信息。

```html
@model IEnumerable
@{
ViewBag.Title = "Orders";
Layout = "_AdminLayout";
}
@if (Model.Count() > 0) {

NameZipDetails
@foreach (Order o in Model) {

@o.Name@o.ZipProductQuantity

Ship

@foreach (CartLine line in o.Lines) {

@line.Product.Name@line.Quantity

}

}

} else {
No Unshipped Orders
}
```

清单 11-3. `Views/Order`文件夹中`List.cshtml`文件的内容

每个订单都显示一个“Ship”按钮，该按钮向`MarkShipped`操作方法提交表单。我使用`Layout`属性为`List`视图指定了不同的布局，该布局会覆盖`_ViewStart.cshtml`文件中指定的布局。

为了添加布局，我使用 MVC 视图布局页面项模板在`Views/Shared`文件夹中创建了一个名为`_AdminLayout.cshtml`的文件，并添加了清单 11-4 中所示的标记。

```html
@ViewBag.Title

@ViewBag.Title
@RenderBody()
```

清单 11-4. `Views/Shared`文件夹中`_AdminLayout.cshtml`文件的内容

要查看和管理应用程序中的订单，请启动应用程序，选择一些产品，然后结账。然后导航到`/Order/List` URL，您将看到所创建订单的摘要，如图 11-1 所示。单击“Ship”按钮；数据库将被更新，待处理订单列表将变为空。

> **注意**
> 目前，没有任何措施可以阻止客户请求`/Order/List` URL 并管理他们自己的订单。我将在第 12 章中解释如何限制对操作方法的访问。

![A338050_7_En_11_Fig1_HTML.jpg](img/A338050_7_En_11_Fig1_HTML.jpg)
*Figure 11-1. Managing orders*

## 添加目录管理

管理更复杂项目集合的惯例是向用户呈现两种类型的页面：列表页面和编辑页面，如图 11-2 所示。

![A338050_7_En_11_Fig2_HTML.jpg](img/A338050_7_En_11_Fig2_HTML.jpg)
*Figure 11-2. Sketch of a CRUD UI for the product catalog*

这些页面共同允许用户创建、读取、更新和删除集合中的项目。这些操作统称为 CRUD。开发人员需要如此频繁地实现 CRUD，以至于 Visual Studio 脚手架包含了为 CRUD 控制器创建预定义操作方法的方案（我在第 8 章中解释了如何启用脚手架功能）。但与所有 Visual Studio 模板一样，我认为最好直接学习如何使用 ASP.NET Core MVC 的功能。

### 创建 CRUD 控制器

我将首先创建一个单独的控制器来管理产品目录。我在`Controllers`文件夹中添加了一个名为`AdminController.cs`的类文件，并添加了清单 11-5 中所示的代码。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
namespace SportsStore.Controllers {
    public class AdminController : Controller {
        private IProductRepository repository;
        public AdminController(IProductRepository repo) {
            repository = repo;
        }
        public ViewResult Index() => View(repository.Products);
    }
}
```
*Listing 11-5. The Contents of the AdminController.cs File in the Controllers Folder*

控制器构造函数声明了对`IProductRepository`接口的依赖，该依赖将在创建实例时解析。控制器定义了一个名为`Index`的单一操作方法，该方法调用`View`方法选择操作的默认视图，并将数据库中的产品集作为视图模型传递。

### 单元测试：Index 操作

对于`Admin`控制器的`Index`方法，我关心的行为是它正确地返回仓库中的`Product`对象。我可以通过创建一个模拟仓库实现并将测试数据与操作方法返回的数据进行比较来测试这一点。以下是我放置在`SportsStore.UnitTests`项目中名为`AdminControllerTests.cs`的新单元测试文件中的单元测试：

```csharp
using System.Collections.Generic;
using System.Linq;
using Microsoft.AspNetCore.Mvc;
using Moq;
using SportsStore.Controllers;
using SportsStore.Models;
using Xunit;
namespace SportsStore.Tests {
    public class AdminControllerTests {
        [Fact]
        public void Index_Contains_All_Products() {
            // Arrange - create the mock repository
            Mock<IProductRepository> mock = new Mock<IProductRepository>();
            mock.Setup(m => m.Products).Returns(new Product[] {
                new Product {ProductID = 1, Name = "P1"},
                new Product {ProductID = 2, Name = "P2"},
                new Product {ProductID = 3, Name = "P3"},
            }.AsQueryable());
            // Arrange - create a controller
            AdminController target = new AdminController(mock.Object);
            // Action
            Product[] result
                = GetViewModel<Product[]>(target.Index())?.ToArray();
            // Assert
            Assert.Equal(3, result.Length);
            Assert.Equal("P1", result[0].Name);
            Assert.Equal("P2", result[1].Name);
            Assert.Equal("P3", result[2].Name);
        }
        private T GetViewModel<T>(IActionResult result) where T : class {
            return (result as ViewResult)?.ViewData.Model as T;
        }
    }
}
```

我向测试中添加了一个`GetViewModel`方法，用于解包操作方法的结果并获取视图模型数据。在本章后面，我将添加更多使用此方法的测试。

### 实现列表视图

下一步是为`Admin`控制器的`Index`操作方法添加一个视图。我创建了`Views/Admin`文件夹，并添加了一个名为`Index.cshtml`的 Razor 文件，其内容如清单 11-6 所示。

```html
@model IEnumerable<Product>
@{
    ViewBag.Title = "All Products";
    Layout = "_AdminLayout";
}
<table class="table">
    <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Price</th>
        <th>Actions</th>
    </tr>
    @foreach (var item in Model) {
        <tr>
            <td>@item.ProductID</td>
            <td>@item.Name</td>
            <td>@item.Price.ToString("c")</td>
            <td>
                @Html.ActionLink("Edit", "Edit", new { item.ProductID })
                @using (Html.BeginForm("Delete", "Admin")) {
                    @Html.Hidden("ProductID", item.ProductID)
                    <input type="submit" value="Delete" />
                }
            </td>
        </tr>
    }
</table>
@Html.ActionLink("Add Product", "Create")
```
*Listing 11-6. The Contents of the Index.cshtml File in the Views/Admin Folder*

此视图包含一个表格，每个产品占一行，单元格中包含产品名称、价格以及允许通过向`Edit`和`Delete`操作发送请求来编辑或删除产品的按钮。除了表格之外，还有一个针对`Create`操作的“Add Product”按钮。我将在后续部分中添加`Edit`、`Delete`和`Create`操作，但您可以通过启动应用程序并请求`/Admin/Index` URL 来查看产品的显示方式，如图 11-3 所示。

> **提示**
> 清单 11-6 中的“Edit”按钮位于`form`元素内部，以便两个按钮并排放置，从而解决 Bootstrap 应用的间距问题。“Edit”按钮将向服务器发送 HTTP `GET`请求以获取产品的当前详细信息；这不需要`form`元素。但是，由于“Delete”按钮将更改应用程序状态，我需要使用 HTTP `POST`请求——这确实需要`form`元素。

![A338050_7_En_11_Fig3_HTML.jpg](img/A338050_7_En_11_Fig3_HTML.jpg)
*Figure 11-3. Displaying the list of products*

### 编辑产品

为了提供创建和更新功能，我将添加一个如图 11-2 所示的产品编辑页面。这是此工作的两个部分：

- 显示一个页面，允许管理员更改产品属性的值
- 添加一个操作方法，在提交更改时处理这些更改

#### 创建编辑操作方法

清单 11-7 展示了添加到`Admin`控制器的`Edit`操作方法，该方法将接收用户在点击编辑按钮时浏览器发送的 HTTP 请求。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
using System.Linq;
namespace SportsStore.Controllers {
public class AdminController : Controller {
private IProductRepository repository;
public AdminController(IProductRepository repo) {
repository = repo;
}
public ViewResult Index() => View(repository.Products);
public ViewResult Edit(int productId) =>
View(repository.Products
.FirstOrDefault(p => p.ProductID == productId));
}
}
```

这个简单的方法查找与`productId`参数对应的 ID 的产品，并将其作为视图模型对象传递给`View`方法。

### 单元测试：编辑操作方法

我想测试`Edit`操作方法中的两种行为。第一种是当我提供有效的 ID 值时，我得到我请求的产品，以确保我正在编辑预期的产品。第二种要测试的行为是当我请求一个存储库中不存在的 ID 值时，我根本得不到任何产品。以下是我添加到`AdminControllerTests.cs`类文件中的测试方法：

```csharp
...
[Fact]
public void Can_Edit_Product() {
// Arrange - create the mock repository
Mock mock = new Mock();
mock.Setup(m => m.Products).Returns(new Product[] {
new Product {ProductID = 1, Name = "P1"},
new Product {ProductID = 2, Name = "P2"},
new Product {ProductID = 3, Name = "P3"},
}.AsQueryable());
// Arrange - create the controller
AdminController target = new AdminController(mock.Object);
// Act
Product p1 = GetViewModel(target.Edit(1));
Product p2 = GetViewModel(target.Edit(2));
Product p3 = GetViewModel(target.Edit(3));
// Assert
Assert.Equal(1, p1.ProductID);
Assert.Equal(2, p2.ProductID);
Assert.Equal(3, p3.ProductID);
}
[Fact]
public void Cannot_Edit_Nonexistent_Product() {
// Arrange - create the mock repository
Mock mock = new Mock();
mock.Setup(m => m.Products).Returns(new Product[] {
new Product {ProductID = 1, Name = "P1"},
new Product {ProductID = 2, Name = "P2"},
new Product {ProductID = 3, Name = "P3"},
}.AsQueryable());
// Arrange - create the controller
AdminController target = new AdminController(mock.Object);
// Act
Product result = GetViewModel(target.Edit(4));
// Assert
Assert.Null(result);
}
...
```

### 创建编辑视图

现在我已经有了一个操作方法，我可以为其创建一个视图来显示。我向`Views/Admin`文件夹添加了一个名为`Edit.cshtml`的 Razor 视图文件，并添加了清单 11-8 中所示的标记。

```html
@model Product
@{
ViewBag.Title = "Edit Product";
Layout = "_AdminLayout";
}

Save
Cancel
```

该视图包含一个 HTML 表单，该表单使用标签助手生成大部分内容，包括设置`form`和`a`元素的目标，设置`label`元素的内容，以及生成`input`和`textarea`元素的`name`、`id`和`value`属性。

您可以通过启动应用程序，导航到`/Admin/Index` URL，并点击其中一个产品的编辑按钮来查看视图生成的 HTML，如图 11-4 所示。

**提示**

为了简单起见，我对`ProductID`属性使用了隐藏的`input`元素。当新对象由 Entity Framework Core 存储时，`ProductID`的值由数据库作为主键生成，安全地更改它可能是一个复杂的过程。对于大多数应用程序，最简单的方法是防止用户更改该值。

![A338050_7_En_11_Fig4_HTML.jpg](img/A338050_7_En_11_Fig4_HTML.jpg)

图 11-4. 显示用于编辑的产品值

### 更新产品存储库

在处理编辑之前，我需要增强产品存储库，使其能够保存更改。首先，我向`IProductRepository`接口添加了一个新方法，如清单 11-9 所示。

```csharp
using System.Linq;
namespace SportsStore.Models {
public interface IProductRepository {
IQueryable Products { get; }
void SaveProduct(Product product);
}
}
```

然后，我可以将新方法添加到存储库的 Entity Framework Core 实现中，该实现在`EFProductRepository.cs`文件中定义，如清单 11-10 所示。

```csharp
using System.Collections.Generic;
using System.Linq;
namespace SportsStore.Models {
public class EFProductRepository : IProductRepository {
private ApplicationDbContext context;
public EFProductRepository(ApplicationDbContext ctx) {
context = ctx;
}
public IQueryable Products => context.Products;
public void SaveProduct(Product product) {
if (product.ProductID == 0) {
context.Products.Add(product);
} else {
Product dbEntry = context.Products
.FirstOrDefault(p => p.ProductID == product.ProductID);
if (dbEntry != null) {
dbEntry.Name = product.Name;
dbEntry.Description = product.Description;
dbEntry.Price = product.Price;
dbEntry.Category = product.Category;
}
}
context.SaveChanges();
}
}
}
```

`SaveChanges`方法的实现：如果`ProductID`为`0`，则将产品添加到存储库；否则，将任何更改应用于数据库中的现有条目。

我不想深入探讨 Entity Framework Core 的细节，因为正如我之前解释的，它本身就是一个主题，不属于 ASP.NET Core MVC 的一部分。但是`SaveProduct`方法中有一些内容与 MVC 应用程序的设计有关。

我知道当我收到一个`ProductID`不为零的`Product`参数时，我需要执行更新。我通过从存储库中获取一个具有相同`ProductID`的`Product`对象，并更新每个属性以匹配参数对象来实现这一点。

## 问题背景与解决方案

我可以这样做，因为 Entity Framework Core 会跟踪它从数据库创建的对象。传递给`SaveChanges`方法的对象是由 MVC 模型绑定功能创建的，这意味着 Entity Framework Core 对新`Product`对象一无所知，并且在修改时不会对数据库应用更新。有很多方法可以解决这个问题，我采用了最简单的方法，即找到 Entity Framework Core 确实知道的对应对象并显式更新它。

在`IProductRepository`接口中添加新方法破坏了我之前在第 8 章中创建的假存储库类——`FakeProductRepository`。我使用假存储库来启动开发过程，并演示如何使用服务无缝替换接口实现，而无需修改依赖它们的组件。我不再需要假存储库，在清单 11-11 中，您可以看到我已从类声明中移除了该接口，这样在添加存储库功能时就不必继续修改该类。

### 代码示例与说明

```
using System.Collections.Generic;
using System.Linq;
namespace SportsStore.Models {
public class FakeProductRepository /* : IProductRepository */ {
public IQueryable Products => new List {
new Product { Name = "Football", Price = 25 },
new Product { Name = "Surf board", Price = 179 },
new Product { Name = "Running shoes", Price = 95 }
}.AsQueryable();
}
}
```

`代码清单 11-11.` 在 `Models` 文件夹的 `FakeProductRepository.cs` 文件中移除接口

### 处理编辑 POST 请求

现在准备在 `Admin` 控制器中实现一个重载的 `Edit` 操作方法，用于处理管理员点击保存按钮时发出的 `POST` 请求。代码清单 11-12 展示了这个新的操作方法。

```
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
using System.Linq;
namespace SportsStore.Controllers {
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
}
}
```

`代码清单 11-12.` 在 `Controllers` 文件夹的 `AdminController.cs` 文件中定义操作方法

我通过读取 `ModelState.IsValid` 属性的值来检查模型绑定过程是否能够验证用户提交的数据。如果一切正常，我会将更改保存到仓库，并将用户重定向到 `Index` 操作，以便他们看到修改后的产品列表。如果数据存在问题，我会再次渲染默认视图，以便用户进行更正。

在将更改保存到仓库后，我使用临时数据功能存储了一条消息，该功能是 ASP.NET Core 会话状态功能的一部分。这是一个键/值字典，类似于我之前使用的会话数据和视图包功能。与会话数据的关键区别在于，临时数据会一直保留直到被读取。

在这种情况下我不能使用 `ViewBag`，因为 `ViewBag` 在控制器和视图之间传递数据，并且其数据保存时间不会超过当前 HTTP 请求。当编辑成功时，浏览器会被重定向到一个新的 URL，因此 `ViewBag` 数据会丢失。我可以使用会话数据功能，但那样消息会一直保留，直到我显式地删除它，而我不希望这样做。

因此，临时数据功能是最佳选择。数据被限制在单个用户的会话中（这样用户就不会看到彼此的 `TempData`），并且会保留足够长的时间供我读取。我将在用户被重定向到的操作方法所渲染的视图中读取这些数据，该视图将在下一节中定义。

### 单元测试：编辑提交

对于处理 `POST` 请求的 `Edit` 操作方法，我需要确保对作为方法参数接收的 `Product` 对象进行的有效更新会被传递给产品仓库进行保存。我还想检查无效更新（存在模型验证错误的情况）不会被传递给仓库。以下是我添加到 `AdminControllerTests.cs` 文件中的测试方法：

```
...
[Fact]
public void Can_Save_Valid_Changes() {
// 准备 - 创建模拟仓库
Mock mock = new Mock();
// 准备 - 创建模拟临时数据
Mock tempData = new Mock();
// 准备 - 创建控制器
AdminController target = new AdminController(mock.Object) {
TempData = tempData.Object
};
// 准备 - 创建一个产品
Product product = new Product { Name = "Test" };
// 执行 - 尝试保存产品
IActionResult result = target.Edit(product);
// 断言 - 检查仓库是否被调用
mock.Verify(m => m.SaveProduct(product));
// 断言 - 检查结果类型是否为重定向
Assert.IsType(result);
Assert.Equal("Index", (result as RedirectToActionResult).ActionName);
}
[Fact]
public void Cannot_Save_Invalid_Changes() {
// 准备 - 创建模拟仓库
Mock mock = new Mock();
// 准备 - 创建控制器
AdminController target = new AdminController(mock.Object);
// 准备 - 创建一个产品
Product product = new Product { Name = "Test" };
// 准备 - 向模型状态添加一个错误
target.ModelState.AddModelError("error", "error");
// 执行 - 尝试保存产品
IActionResult result = target.Edit(product);
// 断言 - 检查仓库是否未被调用
mock.Verify(m => m.SaveProduct(It.IsAny()), Times.Never());
// 断言 - 检查方法结果类型
Assert.IsType(result);
}
...
```

### 显示确认消息

我将在 `_AdminLayout.cshtml` 布局文件中处理使用 `TempData` 存储的消息，如代码清单 11-13 所示。通过在模板中处理消息，我可以在任何使用该模板的视图中创建消息，而无需创建额外的 Razor 表达式。

```
@ViewBag.Title

@ViewBag.Title
@if (TempData["message"] != null) {
@TempData["message"]
}
@RenderBody()
```

`代码清单 11-13.` 在 `_AdminLayout.cshtml` 文件中处理 ViewBag 消息

**提示**

像这样在模板中处理消息的好处是，用户在保存更改后，无论渲染哪个页面，都会看到该消息。目前，我将他们返回到产品列表，但我可以更改工作流程以渲染其他视图，用户仍然会看到该消息（只要下一个视图也使用相同的布局）。

现在，编辑产品的所有部分都已就绪。要查看其工作原理，请启动应用程序，导航到`/Admin/Index` URL，点击编辑按钮，进行更改，然后点击保存按钮。您将被重定向到`/Admin/Index` URL，并且`TempData`消息将显示出来，如图 11-5 所示。如果您重新加载产品列表屏幕，该消息将消失，因为`TempData`在读取时会被删除。这很方便，因为我不希望旧消息一直存在。

![A338050_7_En_11_Fig5_HTML.jpg](img/A338050_7_En_11_Fig5_HTML.jpg)

**图 11-5.** 编辑产品并查看 TempData 消息

### 添加模型验证

现在到了需要向模型类添加验证规则的时候了。目前，管理员可以输入负价格或空白描述，而 SportsStore 会愉快地将这些数据存储到数据库中。这些错误数据能否成功持久化，取决于它是否符合 Entity Framework Core 创建的 SQL 表中的约束，这对于大多数应用程序来说是不够的保护。为了防止错误的数据值，我使用属性装饰了`Product`类的属性，如代码清单 11-14 所示，就像我在第 10 章中对`Order`类所做的那样。

```csharp
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc.ModelBinding;
namespace SportsStore.Models {
public class Product {
public int ProductID { get; set; }
[Required(ErrorMessage = "请输入产品名称")]
public string Name { get; set; }
[Required(ErrorMessage = "请输入描述")]
public string Description { get; set; }
[Required]
[Range(0.01, double.MaxValue,
ErrorMessage = "请输入正数价格")]
public decimal Price { get; set; }
[Required(ErrorMessage = "请指定类别")]
public string Category { get; set; }
}
}
```

清单 11-14 在`Models`文件夹的`Product.cs`文件中应用验证特性

在第 10 章中，我使用了一个标签助手在表单顶部显示验证错误的摘要。在本例中，我将采用类似的方法，但会在`Edit`视图中将错误消息显示在单个表单元素旁边，如清单 11-15 所示。

```html
@model Product
@{
ViewBag.Title = "编辑产品";
Layout = "_AdminLayout";
}

<form asp-action="Edit" method="post">
    <div class="form-group">
        <label asp-for="Name"></label>
        <div><span asp-validation-for="Name" class="text-danger"></span></div>
        <input asp-for="Name" class="form-control" />
    </div>
    <div class="form-group">
        <label asp-for="Description"></label>
        <div><span asp-validation-for="Description" class="text-danger"></span></div>
        <textarea asp-for="Description" class="form-control"></textarea>
    </div>
    <div class="form-group">
        <label asp-for="Price"></label>
        <div><span asp-validation-for="Price" class="text-danger"></span></div>
        <input asp-for="Price" class="form-control" />
    </div>
    <div class="form-group">
        <label asp-for="Category"></label>
        <div><span asp-validation-for="Category" class="text-danger"></span></div>
        <input asp-for="Category" class="form-control" />
    </div>
    <div class="text-center">
        <input class="btn btn-primary" type="submit" value="保存" />
        <a asp-action="Index" class="btn btn-secondary">取消</a>
    </div>
</form>
```

清单 11-15 在`Views/Admin`文件夹的`Edit.cshtml`文件中添加验证错误元素

当应用于`span`元素时，`asp-validation-for`属性会应用一个标签助手，如果指定属性存在任何验证问题，该助手将添加一条验证错误消息。

这些标签助手会将错误消息插入到`span`元素中，并将该元素添加到`input-validation-error`类中，这使得可以轻松地为错误消息元素应用 CSS 样式，如清单 11-16 所示。

```html
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.css" />
    <style>
        .input-validation-error { border-color: red; background-color: #fee ; }
    </style>
</head>
<body>
    <div class="panel panel-primary">
        <div class="panel-heading">
            <h4>@ViewBag.Title</h4>
        </div>
        <div class="panel-body">
            @if (TempData["message"] != null) {
                <div class="alert alert-success">@TempData["message"]</div>
            }
            @RenderBody()
        </div>
    </div>
</body>
</html>
```

清单 11-16 在`Views/Shared`文件夹的`_AdminLayout.cshtml`文件中添加 CSS

我定义的 CSS 样式会选择属于`input-validation-error`类的元素，并应用红色边框和背景色。

> **提示**  
> 在使用像 Bootstrap 这样的 CSS 库时显式设置样式，当应用内容主题时可能会导致不一致。在第 27 章中，我将展示一种替代方法，该方法使用 JavaScript 代码将 Bootstrap 类应用于存在验证错误的元素，从而保持一切一致，但同时也更复杂。

你可以在视图中的任何位置应用验证消息标签助手，但通常（且合理）的做法是将其放置在问题元素附近，以便为用户提供一些上下文。图 11-6 显示了显示的验证消息和提示，你可以通过运行应用程序、编辑产品并提交无效数据来查看。

![A338050_7_En_11_Fig6_HTML.jpg](img/A338050_7_En_11_Fig6_HTML.jpg)

图 11-6 编辑产品时的数据验证

### 启用客户端验证

目前，数据验证仅在管理用户向服务器提交编辑时应用，但大多数用户期望在输入的数据出现问题时能立即得到反馈。这就是开发人员通常希望执行客户端验证的原因，即在浏览器中使用 JavaScript 检查数据。MVC 应用程序可以基于应用于领域模型类的数据注解来执行客户端验证。

### 第一步：添加客户端JavaScript库

第一步是向应用程序添加提供客户端功能的 JavaScript 库，这通过`bower.json`文件完成，如清单 11-17 所示。

```json
{
  "name": "asp.net",
  "private": true,
  "dependencies": {
    "bootstrap": "4.0.0-alpha.6",
    "fontawesome": "4.7.0",
    "jquery": "3.2.1",
    "jquery-validation": "1.17.0",
    "jquery-validation-unobtrusive": "3.2.6"
  }
}
```

清单 11-17 在`bower.json`文件中添加 JavaScript 包

客户端验证建立在流行的 jQuery 库之上，该库简化了与浏览器 DOM API 的交互。下一步是将 JavaScript 文件添加到布局中，以便在使用 SportsStore 管理功能时加载它们，如清单 11-18 所示。

```html
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.css" />
    <style>
        .input-validation-error { border-color: red; background-color: #fee ; }
    </style>
</head>
<body>
    <div class="panel panel-primary">
        <div class="panel-heading">
            <h4>@ViewBag.Title</h4>
        </div>
        <div class="panel-body">
            @if (TempData["message"] != null) {
                <div class="alert alert-success">@TempData["message"]</div>
            }
            @RenderBody()
        </div>
    </div>
    <script src="~/lib/jquery/dist/jquery.min.js"></script>
    <script src="~/lib/jquery-validation/dist/jquery.validate.min.js"></script>
    <script src="~/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.min.js"></script>
</body>
</html>
```

清单 11-18 在`Views/Shared`文件夹的`_AdminLayout.cshtml`文件中添加验证库

启用客户端验证不会引起任何视觉变化，但应用于 C#模型类的属性所指定的约束将在浏览器中强制执行，从而阻止用户提交包含错误数据的表单，并在出现问题时提供即时反馈。更多详情请参见第 27 章。

## 创建新产品

接下来，我将实现`Create`操作方法，即产品列表主页上的“添加产品”链接所指定的方法。这将允许管理员向产品目录中添加新项目。添加创建新产品的功能需要对应用程序进行一处小改动。这是结构良好的 MVC 应用程序强大和灵活性的一个绝佳示例。首先，将清单 11-19 所示的`Create`方法添加到`Admin`控制器中。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
using System.Linq;
namespace SportsStore.Controllers {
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
    }
}
```

清单 11-19 在`Controllers`文件夹的`AdminController.cs`文件中添加`Create`操作

`Create`方法不会渲染其默认视图。相反，它指定应使用`Edit`视图。一个操作方法使用通常与另一个视图关联的视图是完全可接受的。在这种情况下，我提供了一个新的`Product`对象作为视图模型，以便`Edit`视图填充空字段。

> **注意**
>
> 我没有为此操作方法添加单元测试。这样做只会测试 ASP.NET Core MVC 处理操作方法结果的能力，这是你可以视为理所当然的事情。（除非你怀疑存在缺陷，否则通常不会为框架功能编写测试。）

这是唯一需要的更改，因为`Edit`操作方法已经设置为从模型绑定系统接收`Product`对象并将其存储到数据库中。你可以通过启动应用程序、导航到`/Admin/Index`、单击“添加产品”按钮、填写并提交表单来测试此功能。你在表单中指定的详细信息将用于在数据库中创建新产品，然后该产品将出现在列表中，如图 11-7 所示。

![A338050_7_En_11_Fig7_HTML.jpg](img/A338050_7_En_11_Fig7_HTML.jpg)

图 11-7 向目录中添加新产品

## 删除产品

添加对删除项目的支持也很简单。第一步是向`IProductRepository`接口添加一个新方法，如清单 11-20 所示。

```csharp
using System.Linq;
namespace SportsStore.Models {
    public interface IProductRepository {
        IQueryable Products { get; }
        void SaveProduct(Product product);
        Product DeleteProduct(int productID);
    }
}
```

清单 11-20：在 `Models` 文件夹的 `IProductRepository.cs` 文件中添加删除产品的方法

接下来，我在 Entity Framework Core 仓库类 `EFProductRepository` 中实现此方法，如清单 11-21 所示。

```
using System.Collections.Generic;
using System.Linq;
namespace SportsStore.Models {
public class EFProductRepository : IProductRepository {
private ApplicationDbContext context;
public EFProductRepository(ApplicationDbContext ctx) {
context = ctx;
}
public IQueryable Products => context.Products;
public void SaveProduct(Product product) {
if (product.ProductID == 0) {
context.Products.Add(product);
} else {
Product dbEntry = context.Products
.FirstOrDefault(p => p.ProductID == product.ProductID);
if (dbEntry != null) {
dbEntry.Name = product.Name;
dbEntry.Description = product.Description;
dbEntry.Price = product.Price;
dbEntry.Category = product.Category;
}
}
context.SaveChanges();
}
public Product DeleteProduct(int productID) {
Product dbEntry = context.Products
.FirstOrDefault(p => p.ProductID == productID);
if (dbEntry != null) {
context.Products.Remove(dbEntry);
context.SaveChanges();
}
return dbEntry;
}
}
}
```

清单 11-21：在 `Models` 文件夹的 `EFProductRepository.cs` 文件中实现删除支持

最后一步是在 `Admin` 控制器中实现一个 `Delete` 操作方法。此操作方法应仅支持 `POST` 请求，因为删除对象不是幂等操作。正如我在第 16 章中解释的，浏览器和缓存可以在未经用户明确同意的情况下自由发出 `GET` 请求，因此我必须小心避免因 `GET` 请求而做出更改。清单 11-22 展示了新的操作方法。

```
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
using System.Linq;
namespace SportsStore.Controllers {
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
TempData["message"] = $"{product.Name} has been saved";
return RedirectToAction("Index");
} else {
// there is something wrong with the data values
return View(product);
}
}
public IActionResult Create() => View("Edit", new Product());
[HttpPost]
public IActionResult Delete(int productId) {
Product deletedProduct = repository.DeleteProduct(productId);
if (deletedProduct != null) {
TempData["message"] = $"{deletedProduct.Name} was deleted";
}
return RedirectToAction("Index");
}
}
}
```

清单 11-22：在 `Controllers` 文件夹的 `AdminController.cs` 文件中添加 `Delete` 操作方法

### 单元测试：删除产品

我想测试 `Delete` 操作方法的基本行为，即当有效的 `ProductID` 作为参数传递时，该方法会调用仓库的 `DeleteProduct` 方法，并传递正确的 `ProductID` 值进行删除。以下是我添加到 `AdminControllerTests.cs` 文件中的测试：

```
...
[Fact]
public void Can_Delete_Valid_Products() {
// Arrange - create a Product
Product prod = new Product { ProductID = 2, Name = "Test" };
// Arrange - create the mock repository
Mock mock = new Mock();
mock.Setup(m => m.Products).Returns(new Product[] {
new Product {ProductID = 1, Name = "P1"},
prod,
new Product {ProductID = 3, Name = "P3"},
}.AsQueryable());
// Arrange - create the controller
AdminController target = new AdminController(mock.Object);
// Act - delete the product
target.Delete(prod.ProductID);
// Assert - ensure that the repository delete method was
// called with the correct Product
mock.Verify(m => m.DeleteProduct(prod.ProductID));
}
...
```

您可以通过启动应用程序、导航到 `/Admin/Index` 并单击产品列表页面中的某个“删除”按钮来查看删除功能，如图 11-8 所示。如图所示，我利用 `TempData` 变量在产品从目录中删除时显示一条消息。

![A338050_7_En_11_Fig8_HTML.jpg](img/A338050_7_En_11_Fig8_HTML.jpg)

图 11-8：从目录中删除产品

**注意**

您会发现，如果删除一个之前已为其创建过订单的产品，将会出现错误。当 `Order` 对象存储在数据库中时，它会被转换为数据库表中的一条记录，该记录包含对其关联的 `Product` 对象的引用，这被称为外键关系。这意味着，默认情况下，如果某个 `Product` 已创建了订单，数据库将不允许删除该 `Product` 对象，因为这样做会在数据库中造成不一致。解决此问题的方法有多种，包括在删除相关 `Product` 时自动删除 `Order` 对象，或更改 `Product` 与 `Order` 对象之间的关系。详情请参阅 Entity Framework Core 文档。

## 总结

在本章中，我介绍了管理功能，并向您展示了如何实现 CRUD 操作，使管理员能够创建、读取、更新和删除仓库中的产品，并将订单标记为已发货。在下一章中，我将向您展示如何保护管理功能，使其不向所有用户开放，并将 SportsStore 应用程序部署到生产环境。