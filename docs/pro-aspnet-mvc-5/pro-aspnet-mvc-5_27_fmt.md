# SportsStore：管理功能

在本章中，我将继续构建 SportsStore 应用程序，以便为网站管理员提供管理产品目录的方式。我将添加对产品仓库中创建、编辑和删除项目的支持，以及上传图片并在目录中与产品一起显示的功能。

## 添加目录管理

管理项目集合的惯例是向用户呈现两种类型的页面：列表页面和编辑页面，如图 11-1 所示。

![9781430265290_Fig11-01.jpg](img/9781430265290_Fig11-01.jpg)

图 11-1. 产品目录的 CRUD 用户界面草图

这些页面共同允许用户创建、读取、更新和删除集合中的项目。这些操作统称为 CRUD。开发人员需要如此频繁地实现 CRUD，以至于 Visual Studio 试图通过提供生成具有 CRUD 操作动作方法的 MVC 控制器和支持它们的视图模板来提供帮助。但与所有 Visual Studio 模板一样，我认为最好直接学习如何使用 MVC 框架的功能。

### 创建 CRUD 控制器

我将为 SportsStore 管理功能创建一个新控制器。在解决方案资源管理器中，右键单击 `SportsStore.WebUI` 项目的 `Controllers` 文件夹，然后从弹出菜单中选择“添加”![image](img/arrow.jpg)“控制器”。从选项列表中选择“MVC 5 控制器 - 空”，单击“添加”按钮，将名称设置为 `AdminController`，然后单击“添加”按钮创建 `Controllers/AdminController.cs` 文件。编辑控制器类的内容，使其与清单 11-1 一致。

***清单 11-1***. `AdminController.cs` 文件的内容

```
using System.Web.Mvc;
using SportsStore.Domain.Abstract;

namespace SportsStore.WebUI.Controllers {

public class AdminController : Controller {
        private IProductRepository repository;

public AdminController(IProductRepository repo) {
            repository = repo;
        }

public ViewResult Index() {
            return View(repository.Products);
        }
    }
}
```

控制器构造函数声明了对 `IProductRepository` 接口的依赖，Ninject 将在创建实例时解析该依赖。控制器定义了一个动作方法 `Index`，它调用 `View` 方法来选择该动作的默认视图，并将数据库中的产品集合作为视图模型传递。

#### 单元测试：INDEX 动作

对于 `Admin` 控制器的 `Index` 方法，我关心的行为是它是否正确返回仓库中的 `Product` 对象。我可以通过创建一个模拟仓库实现，并将测试数据与动作方法返回的数据进行比较来测试这一点。以下是我放置在 `SportsStore.UnitTests` 项目中名为 `AdminTests.cs` 的新单元测试文件中的单元测试：

```
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Moq;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Controllers;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web.Mvc;

namespace SportsStore.UnitTests {
    [TestClass]
    public class AdminTests {

[TestMethod]
        public void Index_Contains_All_Products() {
            // 准备 - 创建模拟仓库
            Mock<IProductRepository> mock = new Mock<IProductRepository>();
            mock.Setup(m => m.Products).Returns(new Product[] {
                new Product {ProductID = 1, Name = "P1"},
                new Product {ProductID = 2, Name = "P2"},
                new Product {ProductID = 3, Name = "P3"},
            });

// 准备 - 创建控制器
            AdminController target = new AdminController(mock.Object);

// 动作
            Product[] result = ((IEnumerable<Product>)target.Index().
                ViewData.Model).ToArray();

// 断言
            Assert.AreEqual(result.Length, 3);
            Assert.AreEqual("P1", result[0].Name);
            Assert.AreEqual("P2", result[1].Name);
            Assert.AreEqual("P3", result[2].Name);
        }
    }
}
```

### 创建新布局

我将创建一个新布局，用于 SportsStore 管理视图。这将是一个简单的布局，提供一个单一位置，我可以在其中对所有管理视图应用更改。

通过右键单击 `SportsStore.WebUI` 项目中的 `Views/Shared` 文件夹，然后从弹出菜单中选择“添加”>“MVC 5 布局页 (Razor)”来创建新布局。将名称设置为 `_AdminLayout.cshtml`（不要忘记下划线），然后单击“确定”按钮创建 `Views/Shared/_AdminLayout.cshtml` 文件。将新视图的内容设置为与清单 11-2 一致。

![image](img/sq.jpg) **注意** 正如我之前解释的，约定是以下划线（`_`）开头来命名布局。Razor 也被微软的另一项名为 WebMatrix 的技术所使用，该技术利用下划线来防止布局页面被提供给浏览器。MVC 不需要这种保护，但命名布局的约定仍然延续到了 MVC 应用程序中。

***清单 11-2***. `_AdminLayout.cshtml` 文件的内容

```
@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <link href="∼/Content/bootstrap.css" rel="stylesheet" />
    <link href="∼/Content/bootstrap-theme.css" rel="stylesheet" />
    <link href="∼/Content/ErrorStyles.css" rel="stylesheet" />
    <title></title>
</head>
<body>
    <div>
        @RenderBody()
    </div>
</body>
</html>
```

我添加了对 `RenderBody` 方法的调用，这样使用该布局的视图内容将被插入到对服务器的响应中。（如果我使用了“添加 ![image](img/arrow.jpg) 新建项”菜单选项并使用了 Visual Studio 布局模板，我就不必这样做了，但我为了直接创建视图而走了一条捷径，这意味着我必须编辑新文件才能获得所需的内容。）我还为 Bootstrap 文件以及包含我为向用户突出显示验证错误而创建的样式的 CSS 文件添加了 link 元素。

## 实现列表视图

现在我已经有了新的布局，我可以为 `Admin` 控制器的 `Index` 操作方法向项目添加一个视图。尽管我不喜欢 Visual Studio 的脚手架和模板功能，但我将使用脚手架系统为 `Index` 方法创建视图，以便您了解它是如何工作的。仅仅因为我不喜欢预生成的代码，并不意味着您不应该使用它。

右键单击 `SportsStore.WebUI` 项目中的 `Views/Admin` 文件夹，然后从菜单中选择“添加 ![image](img/arrow.jpg) 视图”。将视图名称设置为 `Index`，为模板选项选择 `List`（这是我通常选择其中一个空选项的地方），选择 `Product` 作为模型类，勾选使用布局页面的选项，然后从 `Views/Shared` 文件夹中选择 `_AdminLayout.cshtml` 文件。您可以在图 11-2 中看到所有配置选项。

![9781430265290_Fig11-02.jpg](img/9781430265290_Fig11-02.jpg)

图 11-2. 配置脚手架视图

![image](img/sq.jpg) **注意** 当使用 `List` 脚手架时，Visual Studio 假定您正在处理模型视图类型的 `IEnumerable` 序列，因此您只需从列表中选择类的单数形式即可。

单击“添加”按钮创建新视图，其内容如清单 11-3 所示。（我已对标记进行了格式化，使其在页面上不占用太多空间。）

***清单 11-3***. `Views/Admin/Index.cshtml` 文件的内容

```
@model IEnumerable<SportsStore.Domain.Entities.Product>

@{
    ViewBag.Title = "Index";
    Layout = "∼/Views/Shared/_AdminLayout.cshtml";
}

<h2>Index</h2>
<p>
    @Html.ActionLink("Create New", "Create")
</p>
<table class="table">
    <tr>
        <th>@Html.DisplayNameFor(model => model.Name)</th>
        <th>@Html.DisplayNameFor(model => model.Description)</th>
        <th>@Html.DisplayNameFor(model => model.Price)</th>
        <th>@Html.DisplayNameFor(model => model.Category)</th>
        <th></th>
    </tr>

@foreach (var item in Model) {
    <tr>
        <td>@Html.DisplayFor(modelItem => item.Name)</td>
        <td>@Html.DisplayFor(modelItem => item.Description)</td>
        <td>@Html.DisplayFor(modelItem => item.Price)</td>
        <td>@Html.DisplayFor(modelItem => item.Category)</td>
        <td>
            @Html.ActionLink("Edit", "Edit", new { id=item.ProductID }) |
            @Html.ActionLink("Details", "Details", new { id=item.ProductID }) |
            @Html.ActionLink("Delete", "Delete", new { id=item.ProductID })
        </td>
    </tr>
}

</table>
```

Visual Studio 会查看视图模型对象的类型，并在表格中生成与模型类型定义的属性相对应的元素。您可以通过启动应用程序并导航到 `/Admin/Index` URL 来查看此视图的呈现效果。图 11-3 显示了结果。

![9781430265290_Fig11-03.jpg](img/9781430265290_Fig11-03.jpg)

图 11-3. 呈现脚手架列表视图

脚手架视图在尝试为视图设置一个合理的基线方面做得不错。我为 `Product` 类中的每个属性设置了列，并为针对 `Admin` 控制器中操作方法的其他 CRUD 操作提供了链接（不过，由于我创建该控制器时没有使用脚手架，这些操作方法并不存在）。

脚手架很聪明，但它生成的视图平淡无奇，而且过于通用，以至于在任何复杂的项目中都毫无价值。我的建议是从空的控制器、视图和布局开始，并在需要时添加所需的功能。

回到自己动手的方法，编辑 `Index.cshtml` 文件，使其与清单 11-4 一致。

***清单 11-4***. 修改 `Index.cshtml` 视图

```
@model IEnumerable<SportsStore.Domain.Entities.Product>

@{
    ViewBag.Title = "Admin: All Products";
    Layout = "∼/Views/Shared/_AdminLayout.cshtml";
}

<div class="panel panel-default">

<div class="panel-heading">
        <h3>All Products</h3>
    </div>
    <div class="panel-body">
        <table class="table table-striped table-condensed table-bordered">
            <tr>
                <th class="text-right">ID</th>
                <th>Name</th>
                <th class="text-right">Price</th>
                <th class="text-center">Actions</th>
            </tr>
            @foreach (var item in Model) {
                <tr>
                    <td class="text-right">@item.ProductID</td>
                    <td>@Html.ActionLink(item.Name, "Edit", new { item.ProductID })</td>
                    <td class="text-right">@item.Price.ToString("c")</td>
                    <td class="text-center">
                        @using (Html.BeginForm("Delete", "Admin")) {
                            @Html.Hidden("ProductID", item.ProductID)
                            <input type="submit"
                                   class="btn btn-default btn-xs"
                                   value="Delete" />
                        }
                    </td>
                </tr>
            }
        </table>
    </div>
    <div class="panel-footer">
        @Html.ActionLink("Add a new product", "Create", null,
            new { @class = "btn btn-default" })
    </div>
</div>
```

此视图以更紧凑的形式呈现信息，省略了 `Product` 类中的一些属性，并使用 Bootstrap 应用样式。您可以在图 11-4 中看到此视图的呈现效果。

![9781430265290_Fig11-04.jpg](img/9781430265290_Fig11-04.jpg)

图 11-4. 呈现修改后的 Index 视图

现在，我有一个漂亮的列表页面。管理员可以查看目录中的产品，并且有用于添加、删除和检查项目的链接或按钮。在以下部分中，我将添加支持这些操作的功能。

## 编辑产品

为了提供创建和更新功能，我将添加一个产品编辑页面，类似于图 11-1 中所示的页面。这项工作分为两部分：

- 显示一个页面，允许管理员更改产品属性的值。

- 添加一个操作方法，可以在提交时处理这些更改。

## 创建编辑操作方法

清单 11-5 显示了我添加到`Admin`控制器的`Edit`方法。这是在`Index`视图中调用`Html.ActionLink`辅助方法时指定的操作方法。

### 清单 11-5。在`AdminController.cs`文件中添加编辑操作方法

```csharp
using System.Linq;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Controllers {

public class AdminController : Controller {
        private IProductRepository repository;

public AdminController(IProductRepository repo) {
            repository = repo;
        }

public ViewResult Index() {
            return View(repository.Products);
        }

public ViewResult Edit(int productId) {
            Product product = repository.Products
                .FirstOrDefault(p => p.ProductID == productId);
            return View(product);
        }
    }
}
```

这个简单的方法查找与`productId`参数对应的 ID 的产品，并将其作为视图模型对象传递给`View`方法。

### 单元测试：编辑操作方法

我想测试`Edit`操作方法中的两种行为。第一种是，当我提供一个有效的 ID 值时，我得到了我请求的产品。显然，我想确保我正在编辑我期望的产品。第二种行为是，当我请求一个存储库中不存在的 ID 值时，我根本得不到任何产品。以下是我添加到`AdminTests.cs`单元测试文件中的测试方法：

```csharp
...
[TestMethod]
public void Can_Edit_Product() {

// Arrange - create the mock repository
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
    });

// Arrange - create the controller
    AdminController target = new AdminController(mock.Object);

// Act
    Product p1 = target.Edit(1).ViewData.Model as Product;
    Product p2 = target.Edit(2).ViewData.Model as Product;
    Product p3 = target.Edit(3).ViewData.Model as Product;

// Assert
    Assert.AreEqual(1, p1.ProductID);
    Assert.AreEqual(2, p2.ProductID);
    Assert.AreEqual(3, p3.ProductID);
}

[TestMethod]
public void Cannot_Edit_Nonexistent_Product() {

// Arrange - create the mock repository
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
    });

// Arrange - create the controller
    AdminController target = new AdminController(mock.Object);

// Act
    Product result = (Product)target.Edit(4).ViewData.Model;

// Assert
    Assert.IsNull(result);
}
...
```

## 创建编辑视图

现在我已经有了一个操作方法，我可以为其创建一个视图来渲染。在解决方案资源管理器中右键单击`Views/Admin`文件夹，然后从菜单中选择“添加”![image](img/arrow.jpg)“MVC 5 视图页（Razor）”。将名称设置为`Edit.cshtml`，单击按钮创建文件，并编辑内容以匹配清单 11-6。

### 清单 11-6。`Edit.cshtml`文件的内容

```html
@model SportsStore.Domain.Entities.Product

@{
    ViewBag.Title = "Admin: Edit " + @Model.Name;
    Layout = "∼/Views/Shared/_AdminLayout.cshtml";
}

<h1>Edit @Model.Name</h1>

@using (Html.BeginForm()) {
    @Html.EditorForModel()
    <input type="submit" value="Save" />
    @Html.ActionLink("Cancel and return to List", "Index")
}
```

我没有手动为每个标签和输入编写标记，而是调用了`Html.EditorForModel`辅助方法。此方法要求 MVC 框架为我创建编辑界面，它通过检查模型类型（在本例中是`Product`类）来实现这一点。要查看从`Edit`视图生成的页面，请运行应用程序并导航到`/Admin/Index`。单击其中一个产品名称链接，您将看到图 11-5 中所示的页面。

![9781430265290_Fig11-05.jpg](img/9781430265290_Fig11-05.jpg)

图 11-5。使用`EditorForModel`辅助方法生成的页面

老实说，`EditorForModel`方法很方便，但它不会产生最吸引人的结果。此外，我不希望管理员能够看到或编辑`ProductID`属性，并且`Description`属性的文本框太小了。

我可以通过使用*模型元数据*来指导 MVC 框架如何为属性创建编辑器。这允许我将属性应用于新模型类的属性，以影响`Html.EditorForModel`方法的输出。清单 11-7 展示了如何在`SportsStore.Domain`项目中的`Product`类上使用元数据。

### 清单 11-7。在`Product.cs`文件中使用模型元数据

```csharp
using System.ComponentModel.DataAnnotations;
using System.Web.Mvc;

namespace SportsStore.Domain.Entities {

public class Product {

[HiddenInput(DisplayValue = false)]
        public int ProductID { get; set; }
        public string Name { get; set; }

[DataType(DataType.MultilineText)]
        public string Description { get; set; }
        public decimal Price { get; set; }
        public string Category { get; set; }
    }
}
```

`HiddenInput`属性告诉 MVC 框架将属性渲染为隐藏的表单元素，而`DataType`属性允许我指定如何呈现和编辑值。在这种情况下，我选择了`MultilineText`选项。`HiddenInput`属性属于`System.Web.Mvc`命名空间，`DataType`属性属于`System.ComponentModel.DataAnnotations`命名空间，这就是为什么我在第 7 章中让您为`SportsStore.Domain`项目添加对这些命名空间程序集的引用。

图 11-6 显示了应用元数据后的编辑页面。您不再能看到或编辑`ProductId`属性，并且有一个多行文本框用于输入描述。然而，整体外观很差。

![9781430265290_Fig11-06.jpg](img/9781430265290_Fig11-06.jpg)

图 11-6。应用元数据的效果

问题在于`Html.EditorForModel`辅助方法对`Product`类一无所知，并生成了一些基本且安全的 HTML。我们可以通过三种方式处理这个问题。第一种是为辅助方法生成的内容定义 CSS 样式，MVC 框架自动添加到 HTML 元素的类使得这更容易。

如果您查看图 11-6 所示页面的源代码，您会看到为产品描述创建的`textarea`元素被分配了`text-box-multi-line` CSS 类：

```html
<textarea class="text-box-multi-line" id="Description" name="Description">
```

其他 HTML 元素也被分配了类似的类，您可以为它们中的每一个创建 CSS 样式。当您创建自定义样式时，这种方法效果很好，但不容易应用像 Bootstrap 定义的预定义类。

第二种方法是向辅助方法提供模板，使其能够生成包含所需样式的元素。我将在第 22 章中演示如何实现这一点。

第三种方法是直接创建所需的元素，而不使用模型级别的辅助方法。我喜欢模型辅助方法的设计理念，但很少使用它，更倾向于自己编写 HTML 代码，并对各个属性使用辅助方法，如代码清单 11-8 所示。

***代码清单 11-8***. 更新`Edit.cshtml`文件

```
@model SportsStore.Domain.Entities.Product

@{
    ViewBag.Title = "Admin: Edit " + @Model.Name;
    Layout = "∼/Views/Shared/_AdminLayout.cshtml";
}

<div class="panel">
    <div class="panel-heading">
        <h3>Edit @Model.Name</h3>
    </div>

@using (Html.BeginForm()) {
        <div class="panel-body">
        @Html.HiddenFor(m => m.ProductID)
        @foreach (var property in ViewData.ModelMetadata.Properties) {
            if (property.PropertyName != "ProductID") {
                <div class="form-group">
                    <label>@(property.DisplayName ?? property.PropertyName)</label>
                    @if (property.PropertyName == "Description") {
                        @Html.TextArea(property.PropertyName, null,
                                new { @class = "form-control", rows = 5 })
                    } else {
                        @Html.TextBox(property.PropertyName, null,
                                new { @class = "form-control" })
                    }
                </div>
            }
        }
        </div>

<div class="panel-footer">
            <input type="submit" value="Save" class="btn btn-primary"/>
            @Html.ActionLink("Cancel and return to List", "Index", null, new {
                @class = "btn btn-default"
            })
        }
    }
</div>
```

这是我在第 9 章中使用的元数据技术的变体，我发现即使可以通过第 22 章中描述的 HTML 辅助方法及自定义技术实现类似效果，我仍然经常使用这种方法。这种处理方式与我的开发风格非常契合，但正如 MVC 框架一贯的特点，如果元数据处理不适合你，还有其他方法可供选择。你可以在图 11-7 中看到该视图在浏览器中的显示效果。

![9781430265290_Fig11-07.jpg](img/9781430265290_Fig11-07.jpg)

图 11-7. 产品编辑页面的显示效果

## 更新产品仓库

在处理编辑操作之前，我需要增强产品仓库的功能，使其能够保存更改。首先，我将向`IProductRepository`接口添加一个新方法，如代码清单 11-9 所示。（提醒一下，该接口位于`SportsStore.Domain`项目的`Abstract`文件夹中。）

***代码清单 11-9***. 在`IProductRespository.cs`文件中添加方法

```
using System.Collections.Generic;
using SportsStore.Domain.Entities;

namespace SportsStore.Domain.Abstract {
    public interface IProductRepository {

IEnumerable<Product> Products { get; }

void SaveProduct(Product product);
    }
}
```

然后，我可以将新方法添加到仓库的 Entity Framework 实现中，该实现定义在`Concrete/EFProductRepository.cs`文件中，如代码清单 11-10 所示。

***代码清单 11-10***. 在`EFProductRepository.cs`文件中实现`SaveProduct`方法

# Entity Framework 与 MVC 集成

```csharp
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using System.Collections.Generic;

namespace SportsStore.Domain.Concrete {

public class EFProductRepository : IProductRepository {
        private EFDbContext context = new EFDbContext();

public IEnumerable<Product> Products {
            get { return context.Products; }
        }

public void SaveProduct(Product product) {

if (product.ProductID == 0) {
                context.Products.Add(product);
            } else {
                Product dbEntry = context.Products.Find(product.ProductID);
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

`SaveChanges`方法的实现逻辑是：如果`ProductID`为 0，则将产品添加到仓库；否则，将更改应用到数据库中已有的条目。

我不想深入探讨 Entity Framework 的细节，因为正如我之前所说，它本身就是一个独立的主题，不属于 MVC 框架的范畴。但`SaveProduct`方法中的某些内容对 MVC 应用程序的设计有影响。

我知道当接收到一个`ProductID`不为零的`Product`参数时，需要执行更新操作。具体做法是从仓库中获取具有相同`ProductID`的`Product`对象，并更新其每个属性，使其与参数对象匹配。

之所以可以这样做，是因为 Entity Framework 会跟踪它从数据库中创建的对象。传递给`SaveChanges`方法的对象是由 MVC 框架使用默认模型绑定器创建的，这意味着 Entity Framework 对参数对象一无所知，因此不会对数据库执行更新操作。解决这个问题的方法有很多，我采用了最简单的一种：找到 Entity Framework`确实`知道的对应对象，并显式更新它。

另一种方法是创建一个自定义模型绑定器，该绑定器仅从仓库获取对象。这看起来可能更优雅，但需要我向仓库接口添加查找功能，以便能够通过`ProductID`值定位`Product`对象。

## 处理编辑 POST 请求

至此，我准备在`Admin`控制器中实现`Edit`操作方法的重载，该重载将处理管理员单击“保存”按钮时的 POST 请求。新方法如代码清单 11-11 所示。

***代码清单 11-11***. 在`AdminController.cs`文件中添加处理 POST 请求的`Edit`操作方法

```csharp
using System.Linq;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Controllers {

public class AdminController : Controller {
        private IProductRepository repository;

public AdminController(IProductRepository repo) {
            repository = repo;
        }

public ViewResult Index() {
            return View(repository.Products);
        }

public ViewResult Edit(int productId) {
            Product product = repository.Products
                .FirstOrDefault(p => p.ProductID == productId);
            return View(product);
        }

[HttpPost]
        public ActionResult Edit(Product product) {
            if (ModelState.IsValid) {
                repository.SaveProduct(product);
                TempData["message"] = string.Format("{0} has been saved", product.Name);
                return RedirectToAction("Index");
            } else {
                // 数据值存在问题
                return View(product);
            }
        }
    }
}
```

我通过读取 `ModelState.IsValid` 属性的值，检查模型绑定器是否能够验证用户提交的数据。如果一切正常，我会将更改保存到存储库中，并调用 `Index` 操作方法，将用户返回到产品列表。如果数据存在问题，我会重新渲染 `Edit` 视图，以便用户进行更正。

在将更改保存到存储库后，我会使用 `TempData` 功能存储一条消息。这是一个键/值字典，类似于我之前使用的会话数据和 ViewBag 功能。与会话数据的关键区别在于，临时数据会在 HTTP 请求结束时被删除。

请注意，我从 `Edit` 方法返回的是 `ActionResult` 类型。到目前为止，我一直使用的是 `ViewResult` 类型。`ViewResult` 派生自 `ActionResult`，当你希望框架渲染视图时使用它。然而，还有其他类型的 `ActionResults` 可用，其中一种由 `RedirectToAction` 方法返回，该方法会重定向浏览器，以便调用 `Index` 操作方法。我将在第 17 章中描述这组操作结果。

在这种情况下，我不能使用 `ViewBag`，因为用户正在被重定向。`ViewBag` 在控制器和视图之间传递数据，并且其数据保存时间不能超过当前 HTTP 请求。我本可以使用会话数据功能，但那样消息会一直存在，直到我显式删除它，而我不希望这样做。因此，`TempData` 功能是完美的选择。数据被限制在单个用户的会话中（这样用户就不会看到彼此的 `TempData`），并且会持续足够长的时间供我读取。我将在用户被重定向到的操作方法所渲染的视图中读取这些数据，这将在下一节中定义。

## 单元测试：编辑提交

对于 POST 处理的 `Edit` 操作方法，我需要确保模型绑定器创建的对 `Product` 对象的有效更新被传递到产品存储库进行保存。我还想检查无效更新（存在模型错误的情况）不会被传递到存储库。以下是测试方法：

## 显示确认消息

我将在`_AdminLayout.cshtml`布局文件中处理使用`TempData`存储的消息。通过在模板中处理消息，我可以在任何使用该模板的视图中创建消息，而无需创建额外的Razor块。清单11-12显示了对该文件的更改。

**清单11-12**。在`_AdminLayout.cshtml`文件中处理`ViewBag`消息

```
@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <link href="∼/Content/bootstrap.css" rel="stylesheet" />
    <link href="∼/Content/bootstrap-theme.css" rel="stylesheet" />
    <link href="∼/Content/ErrorStyles.css" rel="stylesheet" />
    <title></title>
</head>
<body>
    <div>
        @if (TempData["message"] != null) {
            <div class="alert alert-success">@TempData["message"]</div>
        }
        @RenderBody()
    </div>
</body>
</html>
```

![image](img/sq.jpg) **提示** 像这样在模板中处理消息的好处是，用户将在保存更改后渲染的任何页面上看到它。目前，我将他们返回到产品列表，但我可以更改工作流以渲染其他视图，用户仍然会看到该消息（只要下一个视图也使用相同的布局）。

现在，我已经具备了编辑产品的所有要素。要查看其工作原理，请启动应用程序，导航到`Admin/Index` URL，并进行一些编辑。单击“保存”按钮。您将返回到列表视图，并显示`TempData`消息，如图11-8所示。

![9781430265290_Fig11-08.jpg](img/9781430265290_Fig11-08.jpg)

图11-8。编辑产品并查看`TempData`消息

如果您重新加载产品列表屏幕，该消息将消失，因为`TempData`在读取时会被删除。这很方便，因为我不希望旧消息一直存在。

## 添加模型验证

与大多数项目一样，我需要向模型实体添加验证规则。目前，管理员可以输入负价格或空白描述，而SportsStore会愉快地尝试将这些数据存储到数据库中。这些错误数据是否会被存储，取决于它是否符合我在第7章中创建数据库时使用的表定义约束。清单11-13显示了我如何将数据注解应用于`Product`类，就像我在上一章中对`ShippingDetails`类所做的那样。

**清单11-13**。将验证属性应用于`Product.cs`文件

```
using System.ComponentModel.DataAnnotations;
using System.Web.Mvc;

namespace SportsStore.Domain.Entities {

public class Product {

[HiddenInput(DisplayValue = false)]
        public int ProductID { get; set; }

[Required(ErrorMessage = "请输入产品名称")]
        public string Name { get; set; }
        [DataType(DataType.MultilineText)]

[Required(ErrorMessage = "请输入描述")]
        public string Description { get; set; }

[Required]
        [Range(0.01, double.MaxValue, ErrorMessage = "请输入正数价格")]
        public decimal Price { get; set; }

[Required(ErrorMessage = "请指定类别")]
        public string Category { get; set; }
    }
}
```

我在`Edit.cshtml`视图中用于创建`input`和`textarea`元素的`Html.TextBox`和`Html.TextArea`辅助方法，将被MVC框架用于指示验证问题。这些信号通过我在`Content/ErrorStyles.css`文件中定义了样式的类发送，这些样式具有突出显示问题的效果。我需要向用户提供任何问题的详细信息，您可以在清单11-14中看到我是如何做到这一点的。

**清单11-14**。向`Edit.cshtml`文件添加验证消息

```
[TestMethod]
public void Can_Save_Valid_Changes() {

    // 安排 - 创建模拟存储库
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    // 安排 - 创建控制器
    AdminController target = new AdminController(mock.Object);
    // 安排 - 创建一个产品
    Product product = new Product {Name = "Test"};

    // 行动 - 尝试保存产品
    ActionResult result = target.Edit(product);

    // 断言 - 检查存储库是否被调用
    mock.Verify(m => m.SaveProduct(product));

    // 断言 - 检查方法结果类型
    Assert.IsNotInstanceOfType(result, typeof(ViewResult));
}

[TestMethod]
public void Cannot_Save_Invalid_Changes() {

    // 安排 - 创建模拟存储库
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    // 安排 - 创建控制器
    AdminController target = new AdminController(mock.Object);
    // 安排 - 创建一个产品
    Product product = new Product { Name = "Test" };
    // 安排 - 向模型状态添加错误
    target.ModelState.AddModelError("error", "error");

    // 行动 - 尝试保存产品
    ActionResult result = target.Edit(product);

    // 断言 - 检查存储库是否未被调用
    mock.Verify(m => m.SaveProduct(It.IsAny<Product>()), Times.Never());
    // 断言 - 检查方法结果类型
    Assert.IsInstanceOfType(result, typeof(ViewResult));
}
```

# 启用客户端验证

目前，数据验证仅在管理用户向服务器提交编辑时应用，但大多数用户希望在他们输入的数据存在问题时能立即得到反馈。这就是开发者经常希望执行客户端验证的原因，即在浏览器中使用 JavaScript 检查数据。MVC 框架可以基于应用于领域模型类的数据注解来执行客户端验证。

此功能默认启用，但由于我尚未添加所需 JavaScript 库的链接，因此它一直未能工作。微软基于 jQuery 库和一个名为 jQuery Validation 的流行 jQuery 插件提供了对客户端验证的支持。微软扩展了这些工具以添加对验证属性的支持。

第一步是安装验证包。在 Visual Studio 中选择“工具”![image](img/arrow.jpg)“库包管理器”![image](img/arrow.jpg)“包管理器控制台”，打开 NuGet 命令行并输入以下命令：

```
Install-Package Microsoft.jQuery.Unobtrusive.Validation -version 3.0.0
    -projectname SportsStore.WebUI
```

![image](img/sq.jpg) **提示** 如果看到提示该包已安装的消息，不必担心。如果你在使用脚手架功能创建视图时意外勾选了“引用脚本库”选项，Visual Studio 会静默地将此包添加到项目中。

接下来，我需要添加`script`元素，将包中的 JavaScript 文件引入应用程序 HTML。添加这些链接最简单的位置是在`_AdminLayout.cshtml`文件中，这样客户端验证就可以在使用此布局的任何页面上工作。你可以在清单 11-15 中看到我所做的更改。（`script`元素的顺序很重要。）

***清单 11-15***. 将用于客户端验证的 JavaScript 文件导入`_AdminLayout.cshtml`文件

```
@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <link href="∼/Content/bootstrap.css" rel="stylesheet" />
    <link href="∼/Content/bootstrap-theme.css" rel="stylesheet" />
    <link href="∼/Content/ErrorStyles.css" rel="stylesheet" />
    <script src="∼/Scripts/jquery-1.9.1.js"></script>
    <script src="∼/Scripts/jquery.validate.js"></script>
    <script src="∼/Scripts/jquery.validate.unobtrusive.js"></script>
    <title></title>
</head>
<body>
    <div>
        @if (TempData["message"] != null) {
            <div class="alert alert-success">@TempData["message"]</div>
        }
        @RenderBody()
    </div>
</body>
</html>
```

这些对布局的添加启用了客户端验证功能，在用户提交表单之前，向他们提供关于所输入值的反馈。错误消息对用户的显示方式相同，因为服务器验证使用的 CSS 类同样被客户端验证使用，但响应是即时的，无需向服务器发送请求。在大多数情况下，客户端验证是一个有用的功能，但如果出于某种原因你不想在客户端进行验证，则需要在视图中添加以下语句：

```
...
@{
    ViewBag.Title = "Admin: Edit " + @Model.Name;
    Layout = "∼/Views/Shared/_AdminLayout.cshtml";
    HtmlHelper.ClientValidationEnabled = false;
    HtmlHelper.UnobtrusiveJavaScriptEnabled = false;
}
...
```

这些语句会为添加它们的视图禁用客户端验证。你可以通过在`Web.config`文件中设置值来为整个应用程序禁用客户端验证，如下所示：

```
...
<configuration>
    <appSettings>
        <add key="ClientValidationEnabled" value="false"/>
        <add key="UnobtrusiveJavaScriptEnabled" value="false"/>
    </appSettings>
</configuration>
...
```

# 创建新产品

接下来，我将实现`Create`操作方法，即产品列表页面中“添加新产品”链接所指定的方法。这将允许管理员向产品目录中添加新项目。添加创建新产品的能力需要对应用程序进行一次小的添加和一次小的更改。这是一个关于结构良好的 MVC 应用程序强大功能和灵活性的绝佳示例。首先，将清单 11-16 中所示的`Create`方法添加到`Admin`控制器中。

***清单 11-16***. 将`Create`操作方法添加到`AdminController.cs`文件

```
using System.Linq;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Controllers {

public class AdminController : Controller {
        private IProductRepository repository;

public AdminController(IProductRepository repo) {
            repository = repo;
        }

// ...为简洁起见，省略了其他操作方法...

public ViewResult Create() {
            return View("Edit", new Product());
        }
    }
}
```

在第 9 章中，我使用了`Html.ValidationSummary`辅助方法来创建表单中所有验证问题的合并列表。在本清单中，我使用了`Html.ValidationMessage`辅助方法，它会为单个模型属性显示一条消息。你可以将`Html.ValidationMessage`辅助方法放在视图中的任何位置，但通常（且合理地）将其放在存在验证问题的元素附近，以便为用户提供上下文。图 11-9 展示了当编辑产品并输入违反`Product`类规则的数据时，验证消息的显示方式。

![9781430265290_Fig11-09.jpg](img/9781430265290_Fig11-09.jpg)

图 11-9. 编辑产品时的数据验证

在第 9 章中，我使用了`Html.ValidationSummary`辅助方法来创建表单中所有验证问题的合并列表。在本清单中，我使用了`Html.ValidationMessage`辅助方法，它会为单个模型属性显示一条消息。你可以将`Html.ValidationMessage`辅助方法放在视图中的任何位置，但通常（且合理地）将其放在存在验证问题的元素附近，以便为用户提供上下文。图 11-9 展示了当编辑产品并输入违反`Product`类规则的数据时，验证消息的显示方式。

![9781430265290_Fig11-09.jpg](img/9781430265290_Fig11-09.jpg)

图 11-9. 编辑产品时的数据验证

```
...
<div class="panel-body">
@foreach (var property in ViewData.ModelMetadata.Properties) {
    if (property.PropertyName != "ProductID") {
        <div class="form-group">
            <label>@(property.DisplayName ?? property.PropertyName)</label>
            @if (property.PropertyName == "Description") {
                @Html.TextArea(property.PropertyName, null,
                        new { @class = "form-control", rows = 5 })
            } else {
                @Html.TextBox(property.PropertyName, null,
                        new { @class = "form-control" })
            }
            @Html.ValidationMessage(property.PropertyName)
        </div>
    }
}
</div>
...
```

## 创建产品

`Create`方法不会渲染其默认视图。相反，它指定应使用`Edit`视图。一个操作方法使用通常与另一个视图关联的视图是完全可接受的。在这种情况下，我注入一个新的`Product`对象作为视图模型，以便`Edit`视图填充空字段。

![image](img/sq.jpg) `注意` 我没有为此操作方法添加单元测试。这样做只会测试 MVC 框架处理我作为操作方法结果返回的`ViewResult`的能力，这是我们可以认为理所当然的事情。（除非怀疑存在问题，否则通常不会为底层框架编写测试。）

这就引出了修改。通常，我会期望一个表单回发到渲染它的那个操作，而这也是 `Html.BeginForm` 在生成 HTML 表单时的默认行为。然而，这对 `Create` 方法不起作用，因为我希望表单回发到 `Edit` 操作，以便保存新创建的产品数据。为了解决这个问题，我可以使用 `Html.BeginForm` 辅助方法的一个重载版本，来指定在 `Edit` 视图中生成的表单的目标是 `Admin` 控制器的 `Edit` 操作方法，如清单 11-17 所示，该清单说明了我对 `Views/Admin/Edit.cshtml` 视图文件所做的更改。

`清单 11-17`。在 `Edit.cshtml` 文件中显式指定表单的操作方法和控制器

```
@model SportsStore.Domain.Entities.Product

@{
    ViewBag.Title = "Admin: Edit " + @Model.Name;
    Layout = "∼/Views/Shared/_AdminLayout.cshtml";
}

<div class="panel">
    <div class="panel-heading">
        <h3>Edit @Model.Name</h3>
    </div>

@using (Html.BeginForm("Edit", "Admin")) {
        <div class="panel-body">
        @foreach (var property in ViewData.ModelMetadata.Properties) {
            if (property.PropertyName != "ProductID") {
                <div class="form-group">
                    <label>@(property.DisplayName ?? property.PropertyName)</label>
                    @if (property.PropertyName == "Description") {
                        @Html.TextArea(property.PropertyName, null,
                                new { @class = "form-control", rows = 5 })
                    } else {
                        @Html.TextBox(property.PropertyName, null,
                                new { @class = "form-control" })
                    }
                    @Html.ValidationMessage(property.PropertyName)
                </div>
            }
        }
        </div>

<div class="panel-footer">
            <input type="submit" value="Save" class="btn btn-primary"/>
            @Html.ActionLink("Cancel and return to List", "Index", null, new {
                @class = "btn btn-default"
            })
        </div>
    }
</div>
```

现在，无论哪个操作渲染了表单，该表单都将始终回发到 `Edit` 操作。现在，我可以通过点击 **Add a new product** 链接并填写详细信息来创建产品，如图 11-10 所示。

![9781430265290_Fig11-10.jpg](img/9781430265290_Fig11-10.jpg)

图 11-10。向目录中添加新产品

## 删除产品

添加对删除项目的支持也很简单。首先，我向 `IProductRepository` 接口添加一个新方法，如清单 11-18 所示。

`清单 11-18`。在 `IProductRepository.cs` 文件中添加删除产品的方法

```
using System.Collections.Generic;
using SportsStore.Domain.Entities;

namespace SportsStore.Domain.Abstract {
    public interface IProductRepository {

IEnumerable<Product> Products { get; }

void SaveProduct(Product product);

Product DeleteProduct(int productID);
    }
}
```

接下来，我在 Entity Framework 仓储类 `EFProductRepository` 中实现此方法，如清单 11-19 所示。

`清单 11-19`。在 `EFProductRepository.cs` 文件中实现删除支持

```
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using System.Collections.Generic;

namespace SportsStore.Domain.Concrete {

public class EFProductRepository : IProductRepository {
        private EFDbContext context = new EFDbContext();

public IEnumerable<Product> Products {
            get { return context.Products; }
        }

public void SaveProduct(Product product) {

if (product.ProductID == 0) {
                context.Products.Add(product);
            } else {
                Product dbEntry = context.Products.Find(product.ProductID);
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
            Product dbEntry = context.Products.Find(productID);
            if (dbEntry != null) {
                context.Products.Remove(dbEntry);
                context.SaveChanges();
            }
            return dbEntry;
        }
    }
}
```

最后一步是在 `Admin` 控制器中实现一个 `Delete` 操作方法。此操作方法应仅支持 `POST` 请求，因为删除对象不是幂等操作。正如我将在第 16 章中解释的那样，浏览器和缓存可以在未经用户明确同意的情况下自由发出 `GET` 请求，因此我必须小心避免因 `GET` 请求而做出更改。清单 11-20 显示了新的操作方法。

## 清单 11-20。`AdminController.cs` 文件中的 `Delete` 操作方法

```csharp
using System.Linq;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Controllers {

public class AdminController : Controller {
        private IProductRepository repository;

public AdminController(IProductRepository repo) {
            repository = repo;
        }

// ...为简洁起见，省略了其他操作方法...

[HttpPost]
        public ActionResult Delete(int productId) {
            Product deletedProduct = repository.DeleteProduct(productId);
            if (deletedProduct != null) {
                TempData["message"] = string.Format("{0} was deleted",
                    deletedProduct.Name);
            }
            return RedirectToAction("Index");
        }
    }
}
```

### 单元测试：删除产品

我想测试 `Delete` 操作方法的基本行为，即当传递一个有效的 `ProductID` 作为参数时，该操作方法会调用仓储的 `DeleteProduct` 方法，并传递要删除的正确 `ProductID` 值。以下是测试：

```csharp
...
[TestMethod]
public void Can_Delete_Valid_Products() {

// 准备 - 创建一个产品
    Product prod = new Product { ProductID = 2, Name = "Test" };

// 准备 - 创建模拟仓储
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        prod,
        new Product {ProductID = 3, Name = "P3"},
    });

// 准备 - 创建控制器
    AdminController target = new AdminController(mock.Object);

// 执行 - 删除产品
    target.Delete(prod.ProductID);

// 断言 - 确保使用正确的产品调用了仓储的删除方法
    mock.Verify(m => m.DeleteProduct(prod.ProductID));
}
...
```

您可以通过点击产品列表页面中的某个 **Delete** 按钮来查看删除功能，如图 11-11 所示。如图所示，我利用 `TempData` 变量在从目录中删除产品时显示一条消息。

![9781430265290_Fig11-11.jpg](img/9781430265290_Fig11-11.jpg)

图 11-11。从目录中删除产品

## 总结