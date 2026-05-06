# 第 9 章

## SportsStore：管理功能

在构建 SportsStore 应用程序的最后一章中，我们将为网站管理员提供管理产品目录的方法。我们将添加对产品仓库中项目的创建、编辑和删除的支持，以及为目录中的产品上传和显示图片的功能。

此外，由于这些是管理功能，我们将向您展示如何使用身份验证和过滤器来保护对控制器和操作方法的访问，并在需要时提示用户输入凭据。

### 添加目录管理

管理项目集合的惯例是向用户呈现两种类型的页面：一个*列表*页面和一个*编辑*页面，如图 9-1 所示。

*图 9-1. 产品目录的 CRUD UI 草图*



### 这些页面共同允许用户对集合中的项目执行创建、读取、更新和删除操作。如第 7 章所述，这些操作统称为*CRUD*。开发人员需要频繁实现 CRUD 功能，因此 Visual Studio 会通过提供生成包含 CRUD 操作动作方法的 MVC 控制器及其支持视图模板的功能来提供帮助。

![图 90](img/index-250_1.png)

## 第 9 章 ■ SPORTSSTORE：管理功能

### 创建 CRUD 控制器

我们将创建一个新控制器来处理管理功能。右键单击`SportsStore.WebUI`项目中的`Controllers`文件夹，从弹出菜单中选择"添加"→"控制器"。将控制器名称设置为`AdminController`，并从"模板"下拉列表中选择"包含空读/写操作的控制器"，如图 9-2 所示。

*图 9-2. 使用"添加控制器"对话框创建控制器*

单击"添加"按钮创建控制器。清单 9-1 显示了模板生成的代码。

*清单 9-1. Visual Studio CRUD 模板*

```
using System.Web.Mvc;

namespace SportsStore.WebUI.Controllers {

public class AdminController : Controller {

public ActionResult Index() { return View(); }

public ActionResult Details(int id) { return View();}

public ActionResult Create() { return View();}

[HttpPost]

public ActionResult Create(FormCollection collection) {

try {

// TODO: 在此处添加插入逻辑

return RedirectToAction("Index");

} catch {

return View();

}

}

public ActionResult Edit(int id) { return View();}

[HttpPost]

public ActionResult Edit(int id, FormCollection collection) {

try {

// TODO: 在此处添加更新逻辑

return RedirectToAction("Index");

} catch {

return View();

}

}

public ActionResult Delete(int id) { return View();}

[HttpPost]

public ActionResult Delete(int id, FormCollection collection) {

try {

// TODO: 在此处添加删除逻辑

return RedirectToAction("Index");

} catch {

return View();

}

}

}

}
```

这是 Visual Studio 的默认 CRUD 模板。但我们不会将其用于 SportsStore 应用程序，因为它并不完全符合我们的需求。我们希望演示如何逐步构建控制器并解释每个步骤。因此，请删除控制器中的所有方法，并将代码编辑为与清单 9-2 一致。

*清单 9-2. 重新开始编写 AdminController 类*

```
using System.Web.Mvc;

using SportsStore.Domain.Abstract;

namespace SportsStore.WebUI.Controllers {

public class AdminController : Controller {

private IProductRepository repository;

public AdminController(IProductRepository repo) {

repository = repo;

}

}

}
```

### 在存储库中呈现产品网格

为了支持图 9-1 所示的列表页面，我们需要添加一个动作方法，用于显示存储库中的所有产品。按照 MVC 框架的约定，我们将此方法命名为`Index`。

将动作方法添加到控制器中，如清单 9-3 所示。

*清单 9-3. Index 动作方法*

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

**单元测试：INDEX 动作**

对于`Index`方法，我们关心的行为是它能否正确返回存储库中的`Product`对象。我们可以通过创建模拟存储库实现，并将测试数据与动作方法返回的数据进行比较来测试这一点。以下是单元测试：

```
[TestMethod]

public void Index_Contains_All_Products() {

// 准备 - 创建模拟存储库

Mock<IProductRepository> mock = new Mock<IProductRepository>();

mock.Setup(m => m.Products).Returns(new Product[] {

new Product {ProductID = 1, Name = "P1"},

new Product {ProductID = 2, Name = "P2"},

new Product {ProductID = 3, Name = "P3"},

}.AsQueryable());
```


```csharp
// Arrange - 创建控制器
AdminController target = new AdminController(mock.Object);

// Action - 执行操作
Product[] result = ((IEnumerable<Product>)target.Index().ViewData.Model).ToArray();

// Assert - 验证结果
Assert.AreEqual(result.Length, 3);
Assert.AreEqual("P1", result[0].Name);
Assert.AreEqual("P2", result[1].Name);
Assert.AreEqual("P3", result[2].Name);
```

### 创建新布局

我们将创建一个新的 Razor 布局，用于 SportsStore 管理视图。这是一个简单的布局，提供一个统一的位置，以便对所有管理视图进行修改。

要创建布局，请右键单击 `SportsStore.WebUI` 项目中的 `Views/Shared` 文件夹，然后选择 **添加 → 新建项**。选择 **MVC 3 布局页 (Razor)** 模板，并将名称设置为 `_AdminLayout.cshtml`，如图 9-3 所示。单击 **添加** 按钮创建新文件。

![图 91](img/index-254_1.png)

*图 9-3. 创建新的 Razor 布局*

惯例是以下划线 (`_`) 开头命名布局。Razor 也被微软的另一项技术 WebMatrix 使用，该技术使用下划线来防止布局页面被发送到浏览器。MVC 不需要这种保护，但布局的命名约定仍然延续到了 MVC 应用程序中。

我们希望在布局中创建一个对 CSS 文件的引用，如清单 9-4 所示。

*清单 9-4. `_AdminLayout.cshtml` 文件*

```html
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.Title</title>
    <link href="@Url.Content("~/Content/Admin.css")" rel="stylesheet" type="text/css" />
</head>
<body>
    <div>
        @RenderBody()
    </div>
</body>
</html>
```

新增内容（以粗体显示）是对 `Content` 文件夹中名为 `Admin.css` 的 CSS 文件的引用。要创建 `Admin.css` 文件，请右键单击 `Content` 文件夹，选择 **添加 → 新建项**，选择 **样式表** 模板，并将名称设置为 `Admin.css`，如图 9-4 所示。

![图 92](img/index-255_1.jpg)

*图 9-4. 创建 `Admin.css` 文件*

将 `Admin.css` 文件的内容替换为清单 9-5 中所示的样式。

*清单 9-5. 管理视图的 CSS 样式*

```css
BODY, TD { font-family: Segoe UI, Verdana }
H1 { padding: .5em; padding-top: 0; font-weight: bold;
     font-size: 1.5em; border-bottom: 2px solid gray; }
DIV#content { padding: .9em; }
TABLE.Grid TD, TABLE.Grid TH { border-bottom: 1px dotted gray; text-align:left; }
TABLE.Grid { border-collapse: collapse; width:100%; }
TABLE.Grid TH.NumericCol, Table.Grid TD.NumericCol {
    text-align: right; padding-right: 1em; }
FORM {margin-bottom: 0px; }
DIV.Message { background: gray; color:White; padding: .2em; margin-top:.25em; }
.field-validation-error { color: red; display: block; }
.field-validation-valid { display: none; }
.input-validation-error { border: 1px solid red; background-color: #ffeeee; }
.validation-summary-errors { font-weight: bold; color: red; }
.validation-summary-valid { display: none; }
```

### 实现列表视图

现在我们已经创建了新布局，可以为 `Admin` 控制器的 `Index` 操作方法向项目添加一个视图。右键单击 `Index` 方法内部，然后从弹出菜单中选择 **添加视图**。

将视图名称设置为 `Index`，如图 9-5 所示。

![图 93](img/index-256_1.png)

*图 9-5. 创建 `Index` 视图*

我们将使用一个*基架视图*，Visual Studio 会查看我们为强类型视图选择的类，并创建一个包含针对该模型类型定制的标记的视图。为此，请从模型类列表中选择 `Product`，并从基架模板中选择 `List`，如图 9-5 所示。

> **注意：** 使用 `List` 基架时，Visual Studio 假定您正在处理模型视图类型的 `IEnumerable` 序列，因此您只需从列表中选择类的单数形式即可。

我们希望应用新创建的布局，因此请勾选为视图使用布局的选项，并从 `Views/Shared` 文件夹中选择 `_AdminLayout.cshtml` 文件。单击 **添加** 按钮创建视图。

Visual Studio 创建的基架视图如清单 9-6 所示。

*清单 9-6. 列表视图的基架*

```html
@model IEnumerable<SportsStore.Domain.Entities.Product>

@{
    ViewBag.Title = "Index";
    Layout = "~/Views/Shared/_AdminLayout.cshtml";
}

<h2>Index</h2>

<p>
    @Html.ActionLink("Create New", "Create")
</p>

<table>
    <tr>
        <th></th>
        <th>Name</th>
        <th>Description</th>
        <th>Price</th>
        <th>Category</th>
    </tr>

@foreach (var item in Model) {
    <tr>
        <td>
            @Html.ActionLink("Edit", "Edit", new { id=item.ProductID }) |
            @Html.ActionLink("Details", "Details", new { id=item.ProductID }) |
            @Html.ActionLink("Delete", "Delete", new { id=item.ProductID })
        </td>
        <td>@item.Name</td>
        <td>@item.Description</td>
        <td>@String.Format("{0:F}", item.Price)</td>
        <td>@item.Category</td>
    </tr>
}
</table>
```

您可以通过从应用程序请求 `Admin/Index` URL 来查看此视图的呈现效果，如图 9-6 所示。

![图 94](img/index-258_1.png)

*图 9-6. 呈现基架 `List` 视图*

基架视图在为我们设置初始内容方面做得相当不错。我们为 `Product` 类中的每个属性都设置了列，并为引用同一控制器中操作方法的其他 CRUD 操作提供了链接。话虽如此，标记还是有点冗长。此外，我们希望某些内容能与之前创建的 CSS 相结合。编辑您的 `Index.cshtml` 文件，使其与清单 9-7 匹配。

*清单 9-7. 修改 `Index.cshtml` 视图*

```html
@model IEnumerable<SportsStore.Domain.Entities.Product>

@{
    ViewBag.Title = "Admin: All Products";
    Layout = "~/Views/Shared/_AdminLayout.cshtml";
}

<h1>All Products</h1>

<table class="Grid">
    <tr>
        <th>ID</th>
        <th>Name</th>
        <th class="NumericCol">Price</th>
        <th>Actions</th>
    </tr>

@foreach (var item in Model) {
    <tr>
        <td>@item.ProductID</td>
        <td>@Html.ActionLink(item.Name, "Edit", new { item.ProductID })</td>
        <td class="NumericCol">@item.Price.ToString("c")</td>
        <td>
            @using (Html.BeginForm("Delete", "Admin")) {
                @Html.Hidden("ProductID", item.ProductID)
                <input type="submit" value="Delete"/>
            }
        </td>
    </tr>
}
</table>

<p>@Html.ActionLink("Add a new product", "Create")</p>
```

此视图以更紧凑的形式呈现信息，省略了 `Product` 类中的某些属性，并使用不同的方法来布局指向特定产品的链接。您可以在图 9-7 中看到此视图的呈现效果。

*图 9-7. 呈现修改后的 `Index` 视图*

现在我们有了一个漂亮的列表页面。管理员可以看到目录中的产品，并且有用于添加、删除和检查项目的链接或按钮。在以下部分中，我们将添加支持这些功能的功能。

### 编辑产品

为了提供创建和更新功能，我们将添加一个产品编辑页面，类似于图 9-1 中所示的页面。这项工作分为两部分：

- 显示一个页面，允许管理员更改产品属性的值。
- 添加一个操作方法，以便在提交更改时处理这些更改。

### 创建 Edit 操作方法

清单 9-8 显示了我们添加到 `AdminController` 类中的 `Edit` 方法。这是我们在 `Index` 视图中调用 `Html.ActionLink` 辅助方法时指定的操作方法。

*清单 9-8. `Edit` 方法*

```csharp
public ViewResult Edit(int productId) {
    Product product = repository.Products.FirstOrDefault(p => p.ProductID == productId);
    return View(product);
}
```

这个简单的方法找到 ID 与 `productId` 参数对应的产品，并将其作为视图模型对象传递。

**单元测试：`Edit` 操作方法**


我们需要测试`Edit`操作方法中的两种行为。第一种是当我们提供有效的 ID 值时，能够获取到我们请求的产品。显然，我们希望确保正在编辑的是我们预期的产品。第二种行为是当我们请求一个仓库中不存在的 ID 值时，不会获取到任何产品。以下是测试方法：

```
[TestMethod]
public void Can_Edit_Product() {
    // 准备 - 创建模拟仓库
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
    }.AsQueryable());

    // 准备 - 创建控制器
    AdminController target = new AdminController(mock.Object);

    // 操作
    Product p1 = target.Edit(1).ViewData.Model as Product;
    Product p2 = target.Edit(2).ViewData.Model as Product;
    Product p3 = target.Edit(3).ViewData.Model as Product;

    // 断言
    Assert.AreEqual(1, p1.ProductID);
    Assert.AreEqual(2, p2.ProductID);
    Assert.AreEqual(3, p3.ProductID);
}
```

```
[TestMethod]
public void Cannot_Edit_Nonexistent_Product() {
    // 准备 - 创建模拟仓库
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
    }.AsQueryable());

    // 准备 - 创建控制器
    AdminController target = new AdminController(mock.Object);

    // 操作
    Product result = (Product)target.Edit(4).ViewData.Model;

    // 断言
    Assert.IsNull(result);
}
```

### 创建编辑视图

现在我们有了操作方法，就可以为其创建视图了。在`Edit`操作方法中右键单击，选择“添加视图”。将视图名称保留为`Edit`，勾选强类型视图选项，并确保选择`Product`类作为模型类，如图 9-8 所示。

![图 96](img/index-262_1.png)

*图 9-8. 创建编辑视图*

对于`Edit` CRUD 操作，有一个脚手架视图，如果你有兴趣查看 Visual Studio 创建的内容，可以选择它。我们将再次使用自己的标记，因此从脚手架选项列表中选择了“空”。不要忘记勾选将布局应用于视图的选项，并选择`_AdminLayout.cshtml`作为要使用的视图。单击“添加”按钮创建视图，该视图将放置在`Views/Admin`文件夹中。编辑视图，使其内容与清单 9-9 匹配。

*清单 9-9. 编辑视图*

```
@model SportsStore.Domain.Entities.Product

@{
    ViewBag.Title = "Admin: Edit " + @Model.Name;
    Layout = "~/Views/Shared/_AdminLayout.cshtml";
}

<h1>Edit @Model.Name</h1>
```

![图 97](img/index-263_1.png)

```
@using (Html.BeginForm()) {
    @Html.EditorForModel()
    <input type="submit" value="Save" />
    @Html.ActionLink("Cancel and return to List", "Index")
}
```

我们没有手动为每个标签和输入框编写标记，而是调用了`Html.EditorForModel`辅助方法。该方法要求 MVC 框架为我们创建编辑界面，它通过检查模型类型（在本例中是`Product`类）来实现这一点。

要查看从`Edit`视图生成的页面，请运行应用程序并导航到`/Admin/Index`。单击其中一个产品名称，您将看到如图 9-9 所示的页面。

*图 9-9. 使用`EditorForModel`辅助方法生成的页面*

说实话——`EditorForModel`方法很方便，但它生成的结果并不美观。此外，我们不希望管理员能够看到或编辑`ProductID`属性，而且`Description`属性的文本框也太小了。

我们可以通过使用*模型元数据*来指导 MVC 框架如何为属性创建编辑器。这允许我们向新模型类的属性应用特性，以影响`Html.EditorForModel`方法的输出。清单 9-10 展示了如何在`SportsStore.Domain`项目中的`Product`类上使用元数据。

*清单 9-10. 使用模型元数据*

```
using System.ComponentModel.DataAnnotations;
using System.Web.Mvc;

namespace SportsStore.Domain.Entities {
    public class Product {
        [HiddenInput(DisplayValue=false)]
        public int ProductID { get; set; }
        public string Name { get; set; }
        [DataType(DataType.MultilineText)]
        public string Description { get; set; }
        public decimal Price { get; set; }
        public string Category { get; set; }
    }
}
```

`HiddenInput`特性告诉 MVC 框架将属性渲染为隐藏的表单元素，而`DataType`特性允许我们指定值的呈现和编辑方式。在本例中，我们选择了`MultilineText`选项。`HiddenInput`特性属于`System.Web.Mvc`命名空间，这意味着我们必须在`SportsStore.Domain`项目中添加对`System.Web.Mvc`程序集的引用。其他特性包含在`System.ComponentModel.DataAnnotations`命名空间中，其包含的程序集默认包含在 MVC 应用程序项目中。

图 9-10 显示了应用元数据后的`Edit`页面。您不再能看到或编辑`ProductId`属性，并且有一个多行文本框用于输入描述。不过，用户界面看起来仍然很简陋。

![图 98](img/index-265_1.png)

*图 9-10. 应用元数据的效果*

我们可以使用 CSS 进行一些简单的改进。当 MVC 框架为每个属性创建输入字段时，它会为它们分配不同的 CSS 类。查看图 9-10 所示页面的源代码，您可以看到为产品描述创建的`textarea`元素被分配了`"text-box-multi-line"` CSS 类：

```
...
<div class="editor-field">
    <textarea class="text-box multi-line" id="Description" name="Description"> *...description* *text...* </textarea>
...
```

为了改善`Edit`视图的外观，请将清单 9-11 中所示的样式添加到`SportsStore.WebUI`项目的`Content`文件夹中的`Admin.css`文件中。

*清单 9-11. 编辑器元素的 CSS 样式*

```
.editor-field { margin-bottom: .8em; }
.editor-label { font-weight: bold; }
.editor-label:after { content: ":" }
.text-box { width: 25em; }
.multi-line { height: 5em; font-family: Segoe UI, Verdana; }
```

图 9-11 显示了这些样式对`Edit`视图的影响。

![图 99](img/index-266_1.png)

*图 9-11. 将 CSS 应用于编辑器元素*

渲染后的视图仍然相当基础，但它功能齐全，足以满足我们的管理需求。

正如您在本例中所看到的，像`EditorForModel`这样的模板视图辅助方法创建的页面并不总能满足您的需求。我们将在第 16 章详细讨论使用和自定义模板视图辅助方法。

### 更新产品仓库

在我们可以处理编辑操作之前，需要增强产品仓库，以便能够保存更改。首先，我们将向`IProductRepository`接口添加一个新方法，如清单 9-12 所示。

*清单 9-12. 向仓库接口添加方法*

```
using System.Linq;
using SportsStore.Domain.Entities;

namespace SportsStore.Domain.Abstract {
    public interface IProductRepository {
        IQueryable<Product> Products { get; }
        void SaveProduct(Product product);
    }
}
```

然后，我们可以将此方法添加到仓库的 Entity Framework 实现中，即`EFProductRepository`类，如清单 9-13 所示。

*清单 9-13. 实现`SaveProduct`方法*

```
using System.Linq;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;

namespace SportsStore.Domain.Concrete {
```



```csharp
public class EFProductRepository : IProductRepository {

    private EFDbContext context = new EFDbContext();

    public IQueryable<Product> Products {
        get { return context.Products; }
    }

    public void SaveProduct(Product product) {
        if (product.ProductID == 0) {
            context.Products.Add(product);
        }
        context.SaveChanges();
    }
}
```

`SaveChanges`方法的实现中，如果`ProductID`为 0，则将产品添加到仓库；否则，将任何更改应用于现有产品。

### 处理编辑 POST 请求

此时，我们准备实现`Edit`操作方法的一个重载，该重载将处理管理员单击“保存”按钮时的 POST 请求。新方法如清单 9-14 所示。

**清单 9-14. 添加处理 POST 的 Edit 操作方法**

```csharp
[HttpPost]
public ActionResult Edit(Product product) {
    if (ModelState.IsValid) {
        repository.SaveProduct(product);
        TempData["message"] = string.Format("{0} has been saved", product.Name);
        return RedirectToAction("Index");
    } else {
        // 数据值有问题
        return View(product);
    }
}
```

我们检查模型绑定器是否能够验证用户提交的数据。如果一切正常，我们将更改保存到仓库，然后调用`Index`操作方法将用户返回到产品列表。如果数据有问题，我们将再次渲染`Edit`视图，以便用户进行更正。

在将更改保存到仓库后，我们使用`TempData`功能存储一条消息。这是一个键/值字典，类似于我们之前使用的会话数据和`ViewBag`功能。关键区别在于`TempData`在 HTTP 请求结束时被删除。

请注意，我们从`Edit`方法返回`ActionResult`类型。到目前为止，我们一直使用`ViewResult`类型。`ViewResult`派生自`ActionResult`，当你希望框架渲染视图时使用它。然而，还有其他类型的`ActionResult`可用，其中之一由`RedirectToAction`方法返回。我们在`Edit`操作方法中使用它来调用`Index`操作方法。

在这种情况下我们不能使用`ViewBag`，因为用户正在被重定向。`ViewBag`在控制器和视图之间传递数据，并且它不能保存数据超过当前 HTTP 请求。我们可以使用会话数据功能，但那样消息将一直存在，直到我们显式删除它，这是我们不希望做的。因此，`TempData`功能是完美的选择。数据被限制在单个用户的会话中（这样用户就不会看到彼此的`TempData`），并且会一直存在直到我们读取它。我们将在用户被重定向到的操作方法所渲染的视图中读取数据。

### 单元测试：编辑提交

对于处理 POST 的`Edit`操作方法，我们需要确保模型绑定器创建的有效`Product`对象更新被传递给产品仓库进行保存。我们还需要检查无效更新（存在模型错误的情况）不会被传递给仓库。以下是测试方法：

```csharp
[TestMethod]
public void Can_Save_Valid_Changes() {
    // 安排 - 创建模拟仓库
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    // 安排 - 创建控制器
    AdminController target = new AdminController(mock.Object);
    // 安排 - 创建一个产品
    Product product = new Product {Name = "Test"};
    // 操作 - 尝试保存产品
    ActionResult result = target.Edit(product);
    // 断言 - 检查仓库是否被调用
    mock.Verify(m => m.SaveProduct(product));
    // 断言 - 检查方法结果类型
    Assert.IsNotInstanceOfType(result, typeof(ViewResult));
}

[TestMethod]
public void Cannot_Save_Invalid_Changes() {
    // 安排 - 创建模拟仓库
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    // 安排 - 创建控制器
    AdminController target = new AdminController(mock.Object);
    // 安排 - 创建一个产品
    Product product = new Product {Name = "Test"};
    // 操作 - 尝试保存产品
    ActionResult result = target.Edit(product);
    // 断言 - 检查仓库是否被调用
    mock.Verify(m => m.SaveProduct(product));
    // 断言 - 检查方法结果类型
    Assert.IsNotInstanceOfType(result, typeof(ViewResult));
}
```



```csharp
Product product = new Product { Name = "Test" };

// Arrange - 向模型状态添加错误
target.ModelState.AddModelError("error", "error");

// Act - 尝试保存产品
ActionResult result = target.Edit(product);

// Assert - 验证仓库方法未被调用
mock.Verify(m => m.SaveProduct(It.IsAny<Product>()), Times.Never());

// Assert - 验证方法返回类型
Assert.IsInstanceOfType(result, typeof(ViewResult));
```

