# 排版后的内容

然而，这对我们的 `Create` 方法并不适用，因为我们希望表单回传到 `Edit` 操作，以便保存新创建的产品数据。为了解决这个问题，我们可以使用 `Html.BeginForm` 辅助方法的重载版本来指定在 `Edit` 视图中生成的表单的目标是 `Admin` 控制器的 `Edit` 操作方法，如清单 9-19 所示。

*清单 9-19. 为表单显式指定操作方法及控制器*

```csharp
@model SportsStore.Domain.Entities.Product

@{
    ViewBag.Title = "Admin: Edit " + @Model.Name;
    Layout = "~/Views/Shared/_AdminLayout.cshtml";
}

<h1>Edit @Model.Name</h1>

@using (Html.BeginForm("Edit", "Admin")) {
    @Html.EditorForModel()
    <input type="submit" value="Save" />
    @Html.ActionLink("Cancel and return to List", "Index")
}
```

现在，无论由哪个操作渲染该表单，它都将始终回传到 `Edit` 操作。我们可以通过点击 **Add a new product** 链接并填写详细信息来创建产品，如图 9-14 所示。

![Image 102](img/index-276_1.png)

*图 9-14. 向目录中添加新产品*

## 删除产品

添加对删除项目的支持相当简单。首先，我们在 `IProductRepository` 接口中添加一个新方法，如清单 9-20 所示。

*清单 9-20. 添加删除产品的方法*

```csharp
using System.Linq;
using SportsStore.Domain.Entities;

namespace SportsStore.Domain.Abstract {
    public interface IProductRepository {
        IQueryable<Product> Products { get; }
        void SaveProduct(Product product);
        void DeleteProduct(Product product);
    }
}
```

接下来，我们在 Entity Framework 仓储类 `EFProductRepository` 中实现此方法，如清单 9-21 所示。

*清单 9-21. 在 Entity Framework 仓储类中实现删除支持*

```csharp
...
public void DeleteProduct(Product product) {
    context.Products.Remove(product);
    context.SaveChanges();
}
...
```

最后一步是在 `Admin` 控制器中实现一个 `Delete` 操作方法。此操作方法应仅支持 POST 请求，因为删除对象不是幂等操作。正如我们将在第 11 章中解释的那样，浏览器和缓存可以在未经用户明确同意的情况下自由发出 GET 请求，因此我们必须小心避免因 GET 请求而做出更改。清单 9-22 显示了新的操作方法。

*清单 9-22. Delete 操作方法*

```csharp
[HttpPost]
public ActionResult Delete(int productId) {
    Product prod = repository.Products.FirstOrDefault(p => p.ProductID == productId);
    if (prod != null) {
        repository.DeleteProduct(prod);
        TempData["message"] = string.Format("{0} was deleted", prod.Name);
    }
    return RedirectToAction("Index");
}
```

### 单元测试：删除产品

我们想要测试 `Delete` 操作方法的两种行为。第一种是当传递有效的 `ProductID` 作为参数时，操作方法会调用仓储的 `DeleteProduct` 方法，并传递正确的 `Product` 对象进行删除。以下是测试代码：

```csharp
[TestMethod]
public void Can_Delete_Valid_Products() {
    // Arrange - 创建一个产品
    Product prod = new Product { ProductID = 2, Name = "Test" };

    // Arrange - 创建模拟仓储
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        prod,
        new Product {ProductID = 3, Name = "P3"},
    }.AsQueryable());

    // Arrange - 创建控制器
    AdminController target = new AdminController(mock.Object);

    // Act - 删除产品
    target.Delete(prod.ProductID);

    // Assert - 确保仓储的删除方法被调用，并传入了正确的产品
    mock.Verify(m => m.DeleteProduct(prod));
}
```

第二个测试是确保如果传递给 `Delete` 方法的参数值不对应于仓储中的有效产品，则不会调用仓储的 `DeleteProduct` 方法。以下是测试代码：

```csharp
[TestMethod]
public void Cannot_Delete_Invalid_Products() {
    // Arrange - 创建模拟仓储
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
    }.AsQueryable());

    // 安排 - 创建控制器
    AdminController target = new AdminController(mock.Object);
```

![图片 103](img/index-279_1.png)