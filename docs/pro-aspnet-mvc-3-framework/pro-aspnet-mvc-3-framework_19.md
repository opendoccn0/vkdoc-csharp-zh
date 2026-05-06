# 第 9 章 ■ SPORTSSTORE：管理功能

```csharp
// 操作 - 使用不存在的 ID 进行删除

target.Delete(100);

// 断言 - 确保仓库的删除方法

// 使用正确的 Product 被调用

mock.Verify(m => m.DeleteProduct(It.IsAny<Product>()), Times.Never());
```

只需点击产品列表页面中的任意一个“删除”按钮，即可看到新功能的效果，如图 9-15 所示。如图所示，我们利用`TempData`变量在从目录中删除产品时显示一条消息。

*图 9-15. 从目录中删除产品*

至此，我们已经实现了所有 CRUD 操作。现在我们可以创建、读取、更新和删除产品了。

### 保护管理功能

您可能已经注意到，如果现在部署应用程序，任何人都能够修改产品目录。用户只需知道管理功能可通过`Admin/Index` URL 访问即可。为了防止无关人员造成破坏，我们将对整个`Admin`控制器进行密码保护。

### 设置表单身份验证

由于 ASP.NET MVC 构建在核心 ASP.NET 平台之上，我们可以使用 ASP.NET 表单身份验证功能，这是一个用于跟踪登录用户的通用系统。我们将在第 22 章更详细地介绍表单身份验证。现在，我们仅向您展示如何设置最基本的配置。

打开`Web.config`文件，您会找到一个名为`authentication`的节，如下所示：

```xml
<authentication mode="Forms">

<forms loginUrl="~/Account/LogOn" timeout="2880"/>

</authentication>
```

如您所见，在使用“空”或“Internet 应用程序”模板创建的 MVC 应用程序中，表单身份验证是自动启用的。`loginUrl`属性告诉 ASP.NET，当用户需要验证身份时，应将其重定向到哪个 URL——在本例中，是`/Account/Logon`页面。

`timeout`属性指定用户登录后的身份验证有效期。默认情况下，这是 48 小时（2880 分钟）。我们将在第 22 章解释其他一些配置选项。

> **注意** 表单身份验证的主要替代方案是 Windows 身份验证，它使用操作系统凭据来识别用户。如果您正在部署 Intranet 应用程序，并且所有用户都在同一个 Windows 域中，这是一个很好的功能。但是，它不适用于 Internet 应用程序。

如果在创建 SportsStore 项目时选择了 MVC Internet 应用程序模板，Visual Studio 会为我们创建`AccountController`类及其`LogOn`操作方法。该方法的实现将使用核心 ASP.NET 成员资格功能来管理帐户和密码，我们将在第 22 章中介绍。在这里，成员资格系统对我们的应用程序来说过于庞大，因此我们将采用更简单的方法。我们将自己创建控制器。

首先，我们将创建一个用户名和密码，用于授予对 SportsStore 管理功能的访问权限。清单 9-23 显示了对`Web.config`文件中`authentication`节所做的更改。

*清单 9-23. 定义用户名和密码*

```xml
<authentication mode="Forms">

<forms loginUrl="~/Account/LogOn" timeout="2880">

<credentials passwordFormat="Clear">

<user name="admin" password="secret" />

</credentials>

</forms>

</authentication>
```

我们决定保持非常简单，在`Web.config`文件中硬编码一个用户名（`admin`）和密码（`secret`）。大多数使用表单身份验证的 Web 应用程序将用户凭据存储在数据库中，我们将在第 22 章中向您展示如何操作。本章的重点是将基本安全性应用于 MVC 应用程序，因此硬编码凭据对我们来说完全适用。

### 使用过滤器应用授权

MVC 框架有一个名为*过滤器*的强大功能。这些是可以应用于操作方法或控制器类的.NET 特性。它们在处理请求时引入额外的逻辑。

有多种不同类型的过滤器可用，您也可以创建自己的自定义过滤器，我们将在第 13 章中解释。目前我们感兴趣的过滤器是默认的授权过滤器`Authorize`。我们将把它应用于`AdminController`类，如清单 9-24 所示。

*清单 9-24. 向控制器类添加 Authorize 特性*

```csharp
using System.Web.Mvc;

using SportsStore.Domain.Abstract;

using SportsStore.Domain.Entities;

using System.Linq;

namespace SportsStore.WebUI.Controllers {

[Authorize]

public class AdminController : Controller {

private IProductRepository repository;

public AdminController(IProductRepository repo) {

repository = repo;

}

...
```

当不带任何参数应用时，`Authorize`特性会在用户通过身份验证后授予对控制器操作方法的访问权限。这意味着，如果您通过了身份验证，您将自动被授权使用管理功能。这对于 SportsStore 来说没问题，因为这里只有一组受限的操作方法和一个用户。在第 13 章和第 22 章中，您将看到如何更有选择性地应用`Authorize`过滤器，以区分*身份验证*（被系统识别）和*授权*（被允许访问特定操作方法）的概念。

> **注意** 您可以将过滤器应用于单个操作方法或控制器。当您将过滤器应用于控制器时，其效果等同于将其应用于控制器类中的每个操作方法。在清单 9-24 中，我们将`Authorize`过滤器应用于类，因此`Admin`控制器中的所有操作方法仅对经过身份验证的用户可用。

![图片 104](img/index-282_1.png)

您可以通过运行应用程序并导航到`/Admin/Index` URL 来查看`Authorize`过滤器的效果。您将看到一个类似于图 9-16 所示的错误。

*图 9-16. Authorize 过滤器的效果*

当您尝试访问`Admin`控制器的`Index`操作方法时，MVC 框架会检测到`Authorize`过滤器。由于您尚未通过身份验证，您将被重定向到`Web.config`表单身份验证节中指定的 URL：`Account/LogOn`。我们尚未创建`Account`控制器，但您仍然可以看到身份验证正在工作，尽管它没有提示我们进行身份验证。

### 创建身份验证提供程序

使用表单身份验证功能需要调用`System.Web.Security.FormsAuthentication`类的两个静态方法：

- `Authenticate`方法允许我们验证用户提供的凭据。
- `SetAuthCookie`方法向浏览器的响应中添加一个 Cookie，这样用户就不需要在每次发出请求时都进行身份验证。

在操作方法中调用静态方法的问题在于，它使得对控制器进行单元测试变得困难。像 Moq 这样的模拟框架只能模拟实例成员。出现这个问题的原因是`FormsAuthentication`类早于 MVC 的单元测试友好设计。解决这个问题的最佳方法是使用接口将控制器与包含静态方法的类解耦。另一个好处是，这符合更广泛的 MVC 设计模式，并且以后更容易切换到不同的身份验证系统。



我们首先定义身份验证提供程序接口。在 `SportsStore.WebUI` 项目的 `Infrastructure` 文件夹中创建一个名为 `Abstract` 的新文件夹，并添加一个名为 `IAuthProvider` 的新接口。

该接口的内容如清单 9-25 所示。

**清单 9-25.** `IAuthProvider` 接口

```
namespace SportsStore.WebUI.Infrastructure.Abstract {

public interface IAuthProvider {

bool Authenticate(string username, string password);

}

}
```

现在，我们可以创建该接口的一个实现，作为 `FormsAuthentication` 类静态方法的包装器。在 `Infrastructure` 中再创建一个新文件夹——这次名为 `Concrete`——并创建一个名为 `FormsAuthProvider` 的新类。该类的内容如清单 9-26 所示。

**清单 9-26.** `FormsAuthProvider` 类

```
using System.Web.Security;
using SportsStore.WebUI.Infrastructure.Abstract;

namespace SportsStore.WebUI.Infrastructure.Concrete {

public class FormsAuthProvider : IAuthProvider {

public bool Authenticate(string username, string password) {

bool result = FormsAuthentication.Authenticate(username, password);

if (result) {

FormsAuthentication.SetAuthCookie(username, false);

}

return result;

}

}

}
```

`Authenticate` 方法的实现调用了我们想要从控制器中分离出来的静态方法。最后一步是在 `NinjectControllerFactory` 类的 `AddBindings` 方法中注册 `FormsAuthProvider`，如清单 9-27 所示（新增内容以粗体显示）。

**清单 9-27.** 添加身份验证提供程序的 Ninject 绑定

```
private void AddBindings() {

// 在此处放置其他绑定

ninjectKernel.Bind<IProductRepository>().To<EFProductRepository>();

// 创建电子邮件设置对象

EmailSettings emailSettings = new EmailSettings {

WriteAsFile

= bool.Parse(ConfigurationManager.AppSettings["Email.WriteAsFile"] ?? "false")

};

ninjectKernel.Bind<IOrderProcessor>()
.To<EmailOrderProcessor>().WithConstructorArgument("settings", emailSettings);
ninjectKernel.Bind<IAuthProvider>().To<FormsAuthProvider>();

}
```

### 创建 Account 控制器

下一个任务是创建 `Account` 控制器和 `LogOn` 操作方法。实际上，我们将创建两个版本的 `LogOn` 方法。第一个将渲染一个包含登录提示的视图，另一个将处理用户提交凭据时的 POST 请求。

首先，我们将创建一个视图模型类，用于在控制器和视图之间传递数据。在 `SportsStore.WebUI` 项目的 `Models` 文件夹中添加一个名为 `LogOnViewModel` 的新类，并编辑其内容，使其与清单 9-28 一致。

**清单 9-28.** `LogOnViewModel` 类

```
using System.ComponentModel.DataAnnotations;

namespace SportsStore.WebUI.Models {

public class LogOnViewModel {

[Required]

public string UserName { get; set; }

[Required]

[DataType(DataType.Password)]

public string Password { get; set; }

}

}
```

该类包含用户名和密码的属性，并使用数据注解指定两者都是必填项。此外，我们使用 `DataType` 属性来告诉 MVC 框架我们希望如何显示 `Password` 属性的编辑器。

鉴于只有两个属性，你可能会倾向于不使用视图模型，而依赖 `ViewBag` 将数据传递给视图。然而，定义视图模型是一种良好的实践，这样可以确保从控制器传递到视图以及从模型绑定器传递到操作方法的数据具有一致的类型。这使我们能够更轻松地使用模板视图辅助方法。

接下来，创建一个名为 `AccountController` 的新控制器，如清单 9-29 所示。

**清单 9-29.** `AccountController` 类

```
using System.Web.Mvc;
using SportsStore.WebUI.Infrastructure.Abstract;
using SportsStore.WebUI.Models;

namespace SportsStore.WebUI.Controllers {

public class AccountController : Controller {

IAuthProvider authProvider;

public AccountController(IAuthProvider auth) {

authProvider = auth;

}
```



```csharp
public ViewResult LogOn() {
    return View();
}

[HttpPost]
public ActionResult LogOn(LogOnViewModel model, string returnUrl) {
    if (ModelState.IsValid) {
        if (authProvider.Authenticate(model.UserName, model.Password)) {
            return Redirect(returnUrl ?? Url.Action("Index", "Admin"));
        } else {
            ModelState.AddModelError("", "用户名或密码不正确");
            return View();
        }
    } else {
        return View();
    }
}
```

### 创建视图

在 `Account` 控制器类中的某个操作方法上右键单击，然后从弹出菜单中选择**添加视图**。创建一个名为 `LogOn` 的强类型视图，并使用 `LogOnViewModel` 作为视图模型类型，如图 9-17 所示。勾选使用 Razor 布局的选项，并选择 `_AdminLayout.cshtml`。

![图 105](img/index-286_1.png)

*图 9-17. 添加 LogOn 视图*

单击**添加**按钮创建视图，并编辑标记，使其与清单 9-30 一致。

*清单 9-30. LogOn 视图*

```html
@model SportsStore.WebUI.Models.LogOnViewModel

@{
    ViewBag.Title = "管理后台：登录";
    Layout = "~/Views/Shared/_AdminLayout.cshtml";
}

<h1>登录</h1>
```

![图 106](img/index-287_1.png)

<p>请登录以访问管理区域：</p>

```html
@using(Html.BeginForm()) {
    @Html.ValidationSummary(true)
    @Html.EditorForModel()
    <p><input type="submit" value="登录" /></p>
}
```

你可以在图 9-18 中看到视图的外观。

*图 9-18. LogOn 视图*

`DataType` 属性使 MVC 框架将 `Password` 属性的编辑器渲染为 HTML 密码输入元素，这意味着密码中的字符不可见。我们应用于视图模型属性的 `Required` 属性通过客户端验证强制执行（所需的 JavaScript 库已包含在布局中）。用户只有在同时提供用户名和密码后才能提交表单，而当我们调用 `FormsAuthentication.Authenticate` 方法时，会在服务器端执行身份验证。

> **警告** 通常，使用客户端数据验证是一个好主意。它可以减轻服务器的一些工作，并让用户立即获得关于他们提供的数据的反馈。但是，你不应该试图在客户端执行身份验证，因为这通常需要将有效的凭据发送到客户端，以便它们可以用来检查用户输入的用户名和密码，或者至少信任客户端关于是否成功通过身份验证的报告。身份验证必须始终在服务器端完成。

当我们收到错误的凭据时，我们会向 `ModelState` 添加一个错误并重新渲染视图。这会导致我们的消息显示在验证摘要区域中，我们通过在视图中调用 `Html.ValidationSummary` 辅助方法创建了该区域。

> **注意** 请注意，在清单 9-27 中，我们调用 `Html.ValidationSummary` 辅助方法时传递了一个值为 `true` 的 `bool` 参数。这样做会排除任何属性验证消息的显示。如果我们没有这样做，任何属性验证错误都会在摘要区域和相应的输入元素旁边重复显示。

### 单元测试：身份验证

测试 `Account` 控制器需要检查两种行为：当提供有效凭据时，用户应通过身份验证；当提供无效凭据时，用户应*不*通过身份验证。我们可以通过创建 `IAuthProvider` 接口的模拟实现，并检查控制器 `LogOn` 方法结果的类型和性质来执行这些测试，如下所示：

```csharp
[TestMethod]
public void Can_Login_With_Valid_Credentials() {
    // 准备 - 创建一个模拟的身份验证提供程序
    Mock<IAuthProvider> mock = new Mock<IAuthProvider>();
    mock.Setup(m => m.Authenticate("admin", "secret")).Returns(true);

    // 准备 - 创建视图模型
    LogOnViewModel model = new LogOnViewModel {
        UserName = "admin",
        Password = "secret"
    };

    // 准备 - 创建控制器
}
```



### AccountController 测试

`AccountController target = new AccountController(mock.Object);`

## 第 9 章 ■ SPORTSSTORE：管理功能

```csharp
// 操作 - 使用有效凭据进行身份验证
ActionResult result = target.LogOn(model, "/MyURL");

// 断言
Assert.IsInstanceOfType(result, typeof(RedirectResult));
Assert.AreEqual("/MyURL", ((RedirectResult)result).Url);
```

```csharp
[TestMethod]
public void Cannot_Login_With_Invalid_Credentials() {
    // 准备 - 创建模拟身份验证提供程序
    Mock<IAuthProvider> mock = new Mock<IAuthProvider>();
    mock.Setup(m => m.Authenticate("badUser", "badPass")).Returns(false);

    // 准备 - 创建视图模型
    LogOnViewModel model = new LogOnViewModel {
        UserName = "badUser",
        Password = "badPass"
    };

    // 准备 - 创建控制器
    AccountController target = new AccountController(mock.Object);

    // 操作 - 使用有效凭据进行身份验证
    ActionResult result = target.LogOn(model, "/MyURL");

    // 断言
    Assert.IsInstanceOfType(result, typeof(ViewResult));
    Assert.IsFalse(((ViewResult)result).ViewData.ModelState.IsValid);
}
```

这样就保护了 SportsStore 的管理功能。用户只有在提供有效凭据并收到 Cookie（该 Cookie 将附加到后续请求中）后，才能访问这些功能。我们将在第 13 章和第 22 章中再次讨论身份验证。

> **提示** 对于需要身份验证的应用程序，最好使用安全套接字层（SSL），以便凭据和身份验证 Cookie（用于后续识别用户，我们将在第 22 章中描述）通过安全连接进行传输。设置这一点是值得的。详情请参阅 IIS 文档。

![图片 107](img/index-290_1.png)

## 第 9 章 ■ SPORTSSTORE：管理功能

### 图片上传

我们将通过一些更复杂的功能来完善 SportsStore 应用程序。我们将为管理员添加上传产品图片的功能，并将图片存储在数据库中，以便在产品目录中显示。

### 扩展数据库

打开 Visual Studio 服务器资源管理器窗口，导航到我们在第 7 章中创建的数据库中的 `Products` 表。右键单击该表，从弹出菜单中选择“打开表定义”。添加图 9-19 中所示的两个新列。

*图 9-19. 向 Products 表添加新列*

从“文件”菜单中选择“保存 Products”（或按 Control+S）以保存对表的更改。

### 增强领域模型

我们需要在 `SportsStore.Domain` 项目的 `Product` 类中添加两个新字段，这些字段对应于我们添加到数据库中的列。添加的内容以粗体显示在清单 9-31 中。

*清单 9-31. 向 Product 类添加属性*

```csharp
using System.ComponentModel.DataAnnotations;
using System.Web.Mvc;

namespace SportsStore.Domain.Entities {

    public class Product {

        [HiddenInput(DisplayValue=false)]
        public int ProductID { get; set; }

        [Required(ErrorMessage = "请输入产品名称")]
        public string Name { get; set; }

        [Required(ErrorMessage = "请输入描述")]
        [DataType(DataType.MultilineText)]
        public string Description { get; set; }

        [Required]
        [Range(0.01, double.MaxValue, ErrorMessage = "请输入正数价格")]
        public decimal Price { get; set; }

        [Required(ErrorMessage = "请指定类别")]
        public string Category { get; set; }

        public byte ImageData { get; set; }

        [HiddenInput(DisplayValue = false)]
        public string ImageMimeType { get; set; }
    }
}
```

我们不希望 MVC 框架在为我们渲染编辑器时显示这两个新属性。为此，我们在 `ImageMimeType` 属性上使用了 `HiddenInput` 特性。我们不需要对 `ImageData` 属性做任何处理，因为框架不会为字节数组渲染编辑器。它只对“简单”类型（如 `int`、`string`、`DateTime` 等）执行此操作。

> **注意** 确保你添加到 `Product` 类中的属性名称与你给数据库中新列的名称完全匹配。



### 更新实体框架概念模型

我们已在数据库中创建了新列，并在`Product`类中添加了相应属性。

现在必须更新实体框架概念模型，使两者正确映射。这是一个快速简便的过程。打开`SportsStore.Domain`项目`Concrete/ORM`文件夹中的`SportsStore.edmx`文件，你将看到`Product`类当前的概念表示形式（即实体框架所识别的形式），如图 9-20 左侧面板所示。

![图 108](img/index-292_1.png)

*图 9-20 更新概念模型*

右键单击`Product`对象周围的空白区域，从弹出菜单中选择**从数据库更新模型**。此时将出现**更新向导**对话框，并开始查询数据库。

不做任何更改，直接单击**完成**按钮。这将使实体框架刷新其对已知数据库部分的理解。稍后，你会看到`ImageData`和`ImageMimeType`属性已添加到概念模型`Product`中，如图 9-20 右侧面板所示。

### 创建上传用户界面元素

下一步是添加对文件上传的支持。这需要创建一个管理员可用于上传图像的 UI。修改`Views/Admin/Edit.cshtml`视图，使其与清单 9-32 一致（新增内容以粗体显示）。

*清单 9-32 添加图像支持*

```
@model SportsStore.Domain.Entities.Product

@{
    ViewBag.Title = "Admin: Edit " + @Model.Name;
    Layout = "~/Views/Shared/_AdminLayout.cshtml";
}

<h1>Edit @Model.Name</h1>

@using (Html.BeginForm("Edit", "Admin",
    FormMethod.Post, new { enctype = "multipart/form-data" })) {
    @Html.EditorForModel()
    <div class="editor-label">Image</div>
    <div class="editor-field">
        @if (Model.ImageData == null) {
            @:None
        } else {
            <img width="150" height="150"
                 src="@Url.Action("GetImage", "Product", new { Model.ProductID })" />
        }
        <div>Upload new image: <input type="file" name="Image" /></div>
    </div>
    <input type="submit" value="Save" />
    @Html.ActionLink("Cancel and return to List", "Index")
}
```

你可能不知道，Web 浏览器只有在 HTML 表单元素定义了`enctype`值为`multipart/form-data`时才能正确上传文件。换句话说，要成功上传，表单元素必须如下所示：

```
<form action="/Admin/Edit" enctype="multipart/form-data" method="post">
    ...
</form>
```

如果没有`enctype`属性，浏览器将只传输文件名而不传输文件内容，这对我们毫无用处。为确保出现`enctype`属性，我们必须使用`Html.BeginForm`辅助方法的重载版本，该版本允许我们指定 HTML 属性，如下所示：

```
@using (Html.BeginForm("Edit", "Admin",
    FormMethod.Post, new { enctype = "multipart/form-data" })) {
```

另请注意，如果显示的`Product`具有非空的`ImageData`属性值，我们会添加一个`img`元素，并将其源设置为调用`Product`控制器的`GetImage`操作方法的结果。我们稍后将实现此功能。

### 将图像保存到数据库

我们需要增强`AdminController`类中`Edit`操作方法的 POST 版本，以便获取上传的图像数据并将其保存到数据库中。清单 9-33 显示了所需的更改。

*清单 9-33 在 AdminController 类中处理图像数据*

```
[HttpPost]
public ActionResult Edit(Product product, HttpPostedFileBase image) {
    if (ModelState.IsValid) {
        if (image != null) {
            product.ImageMimeType = image.ContentType;
            product.ImageData = new byte[image.ContentLength];
            image.InputStream.Read(product.ImageData, 0, image.ContentLength);
        }
        // 保存产品
        repository.SaveProduct(product);
        // 向 viewbag 添加消息
        TempData["message"] = string.Format("{0} has been saved", product.Name);
        // 将用户返回到列表
        return RedirectToAction("Index");
    } else {
```



// 数据值存在一些问题

`return View(product);`

我们为 `Edit` 方法添加了一个新参数，MVC 框架利用该参数将上传的文件数据传递给我们。我们会检查参数值是否为 `null`；如果不是，则将数据和 MIME 类型从参数复制到 `Product` 对象中，以便将其保存到数据库。

**注意** 你需要更新单元测试，以反映清单 9-33 中的新参数。提供一个 `null` 参数值即可满足编译器的要求。

### 实现 `GetImage` 操作方法

在清单 9-32 中，我们添加了一个 `img` 元素，其内容通过 `GetImage` 操作方法获取。我们将实现此方法，以便能够显示数据库中包含的图像。

清单 9-34 展示了我们添加到 `ProductController` 类中的方法。

*清单 9-34. `GetImage` 操作方法*

```csharp
public FileContentResult GetImage(int productId) {
    Product prod = repository.Products.FirstOrDefault(p => p.ProductID == productId);
    if (prod != null) {
        return File(prod.ImageData, prod.ImageMimeType);
    } else {
        return null;
    }
}
```

此方法尝试查找与参数指定的 ID 匹配的产品。当需要向客户端浏览器返回文件时，`FileContentResult` 类会从操作方法返回，并且其实例是通过基控制器类的 `File` 方法创建的。我们将在第 12 章讨论可以从操作方法返回的不同类型的结果。

**单元测试：检索图像**

我们想要确保 `GetImage` 方法从存储库返回正确的 MIME 类型，并确保在请求不存在的产品 ID 时不返回任何数据。以下是我们创建的测试方法：

```csharp
[TestMethod]
public void Can_Retrieve_Image_Data() {
    // 安排 - 创建一个包含图像数据的产品
    Product prod = new Product {
        ProductID = 2,
        Name = "Test",
        ImageData = new byte[] {},
        ImageMimeType = "image/png"
    };

    // 安排 - 创建模拟存储库
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        prod,
        new Product {ProductID = 3, Name = "P3"}
    }.AsQueryable());

    // 安排 - 创建控制器
    ProductController target = new ProductController(mock.Object);

    // 操作 - 调用 GetImage 操作方法
    ActionResult result = target.GetImage(2);

    // 断言
    Assert.IsNotNull(result);
    Assert.IsInstanceOfType(result, typeof(FileResult));
    Assert.AreEqual(prod.ImageMimeType, ((FileResult)result).ContentType);
}

[TestMethod]
public void Cannot_Retrieve_Image_Data_For_Invalid_ID() {
    // 安排 - 创建模拟存储库
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"}
    }.AsQueryable());

    // 安排 - 创建控制器
    ProductController target = new ProductController(mock.Object);

    // 操作 - 调用 GetImage 操作方法
    ActionResult result = target.GetImage(100);

    // 断言
    Assert.IsNull(result);
}
```

当处理有效的产品 ID 时，我们检查是否从操作方法获得了 `FileResult` 结果，并且内容类型是否与模拟数据中的类型匹配。`FileResult` 类不允许我们访问文件的二进制内容，因此我们只能满足于一个不太完美的测试。当我们请求无效的产品 ID 时，我们只需检查以确保结果为 `null`。

现在，管理员可以为产品上传图像。你可以通过编辑其中一个产品来亲自尝试。图 9-21 展示了一个示例。

![Image 109](img/index-297_1.png)

*图 9-21. 向产品列表添加图像*

### 显示产品图像

剩下的工作就是在产品目录中，将图像与产品描述一起显示。编辑 `Views/Shared/ProductSummary.cshtml` 视图，以反映清单 9-35 中以粗体显示的更改。

*清单 9-35. 在产品目录中显示图像*

```html
@model SportsStore.Domain.Entities.Product

<div class="item">
    @if (Model.ImageData != null) {
        <div style="float:left;margin-right:20px">
            <img width="75" height="75" src="@Url.Action("GetImage", "Product", new { Model.ProductID })" />
        </div>
    }
    <h3>@Model.Name</h3>
    @Model.Description
    <div class="item">
        @using(Html.BeginForm("AddToCart", "Cart")) {
            @Html.HiddenFor(x => x.ProductID)
            @Html.Hidden("returnUrl", Request.Url.PathAndQuery)
            <input type="submit" value="+ 加入购物车" />
        }
    </div>
    <h4>@Model.Price.ToString("c")</h4>
</div>
```

完成这些更改后，当客户浏览目录时，他们将看到图像作为产品描述的一部分显示，如图 9-22 所示。

![Image 110](img/index-299_1.png)

*图 9-22. 显示产品图像*

### 总结

在本章及前两章中，我们演示了如何使用 ASP.NET MVC 框架创建一个真实的电子商务应用程序。这个扩展示例介绍了该框架的许多关键特性：控制器、操作方法、路由、视图、模型绑定、元数据、验证、布局、身份验证等。你还了解了如何使用与 MVC 相关的一些关键技术，包括 Entity Framework、Ninject、Moq 以及 Visual Studio 对单元测试的支持。

我们最终得到了一个具有清晰、面向组件架构的应用程序，该架构分离了各种关注点，使我们拥有一个易于扩展和维护的代码库。

本书的第二部分将深入探讨每个 MVC 框架组件，为你提供其功能的完整指南。

**第 2 部分**

**ASP.NET MVC 3 详解**

到目前为止，你已经了解了 ASP.NET MVC 框架存在的原因，并对其架构和底层设计目标有了理解。通过构建一个真实的电子商务应用程序，你已经对它进行了充分且长期的试驾。现在是时候打开引擎盖，揭示框架机制的完整细节了。

在本书的第 2 部分，我们将探讨细节。我们将从探索 ASP.NET MVC 应用程序的结构和应用程序请求处理管道开始。然后，我们将重点关注各个特性，例如路由（第 11 章）、控制器和操作（第 12 至 14 章）、MVC 视图系统（第 15 和 16 章），以及 MVC 与领域模型协同工作的方式（第 17 和 18 章）。

在本部分的最后两章中，我们将介绍如何在 MVC 应用程序中使用非侵入式 AJAX（第 19 章）和 jQuery（第 20 章）。

![Image 111](img/index-301_1.png)

## 第 10 章：MVC 项目概述

在开始深入探讨特定 MVC 框架特性的细节之前，我们将提供一些额外的背景信息。本章概述了 ASP.NET MVC 应用程序的结构和性质，包括你必须遵循的默认项目结构和命名约定。

### 使用 Visual Studio MVC 项目

当你创建一个新的 MVC 3 项目时，Visual Studio 会提供三个起点供你选择：空项目、Internet 应用程序或 Intranet 应用程序，如图 10-1 所示。

*图 10-1. 选择 MVC 3 项目的初始配置*

空项目模板是我们第 3 章用于 RSVP 应用程序以及第 7 章设置 SportsStore 应用程序时使用的模板。它创建的文件和目录数量相对较少，并为你提供了构建所需的最小结构。



■ **注意** 新的 ASP.NET MVC 3 项目对话框（图 10-1）包含一个`Use HTML5 semantic markup`复选框。微软已开始为 Visual Studio 添加 HTML5 支持。本书选择忽略 HTML5。MVC 框架对项目中使用的 HTML 版本持中立态度。HTML5 本身就是一个独立的话题。如果你想了解更多关于 HTML5 的知识，不妨阅读 Adam 的 *《HTML5 权威指南》*，该书同样由 Apress 出版。

`Internet Application` 和 `Intranet Application` 模板会填充项目，以提供更完整的起点，它们使用适用于 Internet 和 Intranet 应用程序的不同身份验证机制（有关这两种身份验证系统的详细信息，请参阅第 22 章）。

■ **提示** 使用 `Internet Application` 或 `Intranet Application` 模板时，你还可以选择创建一个单元测试项目作为 Visual Studio 解决方案的一部分。这是另一个便利之处，因为你也可以像我们在第 7 章中那样自行创建测试项目。

你可以在图 10-2 中看到这三种启动选项之间的区别，该图展示了这三个模板的初始项目设置。

![Image 112](img/index-303_1.png)

## 第 10 章 ■ MVC 项目概述

*图 10-2. 使用 Empty、Internet Application 和 Intranet Application 模板创建的 MVC 项目的初始配置*

这些模板创建的项目具有共同的结构。某些项目项具有特殊作用，这些作用是硬编码到 ASP.NET 或 MVC 框架中的。其他项目项则遵循命名约定。我们在表 10-1 中描述了这些文件和文件夹。

## 第 10 章 ■ MVC 项目概述

*表 10-1. MVC 3 项目项摘要*

| 文件夹或文件 | 描述 | 备注 |
| --- | --- | --- |
| `/App_Data` | 此目录用于存放私有数据，例如 XML 文件或数据库（如果你使用 SQL Server Express、SQLite 或其他基于文件的存储库）。 | IIS 不会提供此目录的内容。 |
| `/bin` | MVC 应用程序的编译程序集以及任何不在 GAC 中的引用程序集都放置在此处。 | IIS 不会提供此目录的内容。除非你单击`Show All Files`按钮，否则在解决方案资源管理器窗口中不会看到`bin`目录。由于这些是编译时生成的二进制文件，通常不应将其存储在源代码管理中。 |
| `/Content` | 此目录用于存放静态内容，例如 CSS 文件和图像。 | 这是一个约定，但并非必需。你可以将静态内容放在任何适合的位置。 |
| `/Controllers` | 此目录用于存放控制器类。 | 这是一个约定。你可以将控制器类放在任何你喜欢的位置，因为它们都会被编译到同一个程序集中。 |
| `/Models` | 此目录用于存放视图模型和领域模型类，但对于除最简单应用程序之外的所有应用程序，最好在专用项目中定义领域模型，正如我们在 SportsStore 中演示的那样。 | 这是一个约定。你可以在项目中或单独的项目中定义模型类。 |
| `/Scripts` | 此目录用于存放应用程序的 JavaScript 库。Visual Studio 默认会添加 jQuery 和 Microsoft AJAX 帮助器的库。 | 这是一个约定。你可以将脚本文件放在任何位置，因为它们实际上只是另一种类型的静态内容。 |
| `/Views` | 此目录存放视图和分部视图，通常按与其关联的控制器命名的文件夹进行分组。 | `/Views/Web.config` 文件阻止 IIS 提供这些目录的内容。视图必须通过操作方法进行渲染。 |
| `/Views/Shared` | 此目录存放不特定于单个控制器的布局和视图。 | |
| `/Views/Web.config` | 这*不是*应用程序的配置文件。它包含使视图与 ASP.NET 配合工作所需的配置，并阻止 IIS 提供视图。 | |
| `/Global.asax` | 这是全局 ASP.NET | |



### Global.asax 文件

`Global.asax` 文件在 MVC 应用程序中的作用与在 Web Forms 应用程序中相同。其代码隐藏类（`Global.asax.cs`）用于注册路由配置，以及设置在应用程序初始化或关闭时，或发生未处理异常时要运行的任何代码。

### /Web.config

这是应用程序的配置文件。`Web.config` 文件在 MVC 应用程序中的作用与在 Web Forms 应用程序中相同。我们将在本章后面更详细地解释其作用。

> **注意** 正如你将在第 23 章中看到的，MVC 应用程序是通过将文件夹结构复制到 Web 服务器来部署的。出于安全原因，IIS 不会提供完整路径包含 `Web.config`、`bin`、`App_code`、`App_GlobalResources`、`App_LocalResources`、`App_WebReferences`、`App_Data` 或 `App_Browsers` 的文件。IIS 还会过滤掉对 `.asax`、`.ascx`、`.sitemap`、`.resx`、`.mdb`、`.mdf`、`.ldf`、`.csproj` 以及各种其他文件扩展名的请求。如果你决定重构项目，务必确保在 URL 中不使用这些名称和扩展名。

表 10-2 描述了在你的 MVC 3 项目中具有特殊含义的文件夹和文件。

**表 10-2.** *可选 MVC 3 项目项摘要*

| 文件夹或文件 | 描述 |
| --- | --- |
| `/Areas` | 区域是将大型应用程序划分为较小部分的一种方式。我们将在第 11 章解释区域的工作原理。 |
| `/App_GlobalResources` | 这些包含用于本地化 Web Forms 页面的资源文件。 |
| `/App_LocalResources` | |
| `/App_Browsers` | 此文件夹包含 `.browser` XML 文件，这些文件描述了如何识别特定的 Web 浏览器，以及这些浏览器具备哪些能力（例如，它们是否支持 JavaScript）。 |
| `/App_Themes` | 此文件夹包含 Web Forms 主题（包括 `.skin` 文件），这些主题会影响 Web Forms 控件的呈现方式。 |

> **注意** 除了 `/Areas`，表 10-2 中的项目是核心 ASP.NET 平台的一部分，与 MVC 应用程序关系不大。Adam 在他的著作 *Applied ASP.NET 4 in Context* 和 *Pro ASP.NET 4*（均由 Apress 出版）中详细介绍了底层的 ASP.NET 功能。

### 使用 Internet 和 Intranet 应用程序控制器

图 10-2 显示，Internet 应用程序和 Intranet 应用程序模板添加了一些默认的控制器、视图、布局和视图模型。其中包含相当多的功能，尤其是在使用 Intranet 应用程序模板创建的项目中。

`HomeController`（同时存在于 Internet 应用程序和 Intranet 应用程序模板中）可以呈现主页和关于页面。这些页面使用默认布局生成，该布局使用舒缓的蓝色主题 CSS 文件。

Internet 应用程序模板还包括 `AccountController`，它允许访问者注册和登录。它使用表单身份验证来跟踪你是否已登录，并使用核心 ASP.NET 成员资格功能（我们将在第 22 章讨论）来记录注册用户列表。当有人首次尝试注册或登录时，成员资格功能会尝试在你的 `/App_Data` 文件夹中即时创建一个基于文件的 SQL Server Express 数据库。如果你没有安装并运行 SQL Server Express，此操作将在长时间暂停后失败。`AccountController` 还具有允许注册用户更改密码的操作和视图。（Intranet 应用程序模板省略了 `AccountController`，因为预期账户和密码将通过 Windows 域/Active Directory 基础结构进行管理。）

默认的控制器和视图对于启动项目可能很有用，但我们倾向于使用空模板，以便我们的应用程序只包含我们需要的项目。

### 理解 MVC 约定

MVC 项目中有两种约定。第一种实际上只是关于你可能希望如何构建项目的建议。例如，通常将 JavaScript 文件放在 `Scripts` 文件夹中。这是其他 MVC 开发者期望找到它们的地方，也是 Visual Studio 为新 MVC 项目放置初始 JavaScript 文件的地方。但你可以自由地重命名 `Scripts` 文件夹，或完全删除它，并将脚本放在任何你喜欢的地方。这不会阻止 MVC 框架运行你的应用程序。

另一种约定源于*约定优于配置*的原则，这是使 Ruby on Rails 如此受欢迎的主要卖点之一。约定优于配置意味着你不需要显式配置控制器与其视图之间的关联。你只需遵循特定的命名约定，一切就能正常工作。在处理这种约定时，更改项目结构的灵活性较小。以下各节解释了用于替代配置的约定。

> **提示** 所有约定都可以使用自定义视图引擎进行更改，我们将在第 15 章介绍这一点。

### 遵循控制器类的约定

控制器类的名称必须以 `Controller` 结尾，例如 `ProductController`、`AdminController` 和 `HomeController`。

当从 MVC 路由或 HTML 辅助方法引用控制器时，你指定名称的第一部分（例如 `Product`），`DefaultControllerFactory` 类会自动将 `Controller` 附加到名称后，并开始查找控制器类。你可以通过创建自己的 `IControllerFactory` 接口实现来更改此行为，我们将在第 14 章介绍这一点。

### 遵循视图的约定

视图和分部视图应放入 `/Views/Controllername` 文件夹。例如，与 `ProductController` 类关联的视图应放入 `/Views/Product` 文件夹。

> **注意** 请注意，我们从 Views 文件夹中省略了类名的 `Controller` 部分；我们使用文件夹 `/Views/Product`，*而不是* `/Views/ProductController`。起初这似乎有悖直觉，但很快就会变得习以为常。

MVC 框架期望操作方法的默认视图应以该方法命名。例如，与名为 `List` 的操作方法关联的视图应命名为 `List.cshtml`（如果你使用的是旧版 ASPX 视图引擎，则为 `List.aspx`）。因此，对于 `ProductController` 类中的 `List` 操作方法，默认视图应为 `/Views/Product/List.cshtml`。

当你在操作方法中返回调用 `View` 方法的结果时，会使用默认视图，如下所示：

```
return View();
```

你可以按名称指定不同的视图，如下所示：

```
return View("MyOtherView");
```

请注意，我们不包含文件扩展名或视图的路径。MVC 框架将尝试使用已安装视图引擎（默认情况下为 Razor 和 ASPX 引擎）的文件扩展名来查找视图。

查找视图时，MVC 框架会在以控制器命名的文件夹中查找，然后在 `/Views/Shared` 文件夹中查找。这意味着我们可以将多个控制器使用的视图放入 `/Views/Shared` 文件夹，并依赖框架来找到它们。

### 遵循布局的约定

布局的命名约定是在文件名前加上下划线（`_`）字符（正如我们在第 9 章中解释的，这源于同样使用 Razor 的 WebMatrix），并且布局文件放置在 `/Views/Shared` 文件夹中。Visual Studio 会创建一个名为 `_Layout.cshtml` 的布局，作为初始项目模板的一部分。通过我们在第 5 章讨论的 `/Views/_ViewStart.cshtml` 文件，此布局默认应用于所有视图。



