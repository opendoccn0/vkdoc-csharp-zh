# 第 12 章

![image](img/frontdot.jpg)

## SportsStore：安全与收尾工作

在上一章中，我为 SportsStore 应用程序添加了管理功能。你肯定已经注意到，如果直接部署该应用程序，任何人都可以修改产品目录。他们只需要知道管理功能可通过 `Admin/Index` URL 访问即可。在本章中，我将向你展示如何通过密码保护整个 `Admin` 控制器的访问权限，来阻止无关人员使用管理功能。完成安全设置后，我将通过添加产品图片支持来完善 SportsStore 应用程序。这看似是一个简单的功能，但需要用到一些有趣的 MVC 技术。

## 保护管理控制器

由于 ASP.NET MVC 构建在核心 ASP.NET 平台之上，因此我可以使用 ASP.NET 的身份验证和授权功能，这些功能被打包成一个通用系统，用于跟踪用户的登录状态。

### 深入探究 ASP.NET 安全功能

在本章中，我仅会触及可用的安全功能。部分原因是这些功能属于 ASP.NET 平台而非 MVC 框架，另一部分原因是有多种不同的方法可供选择。我将在我的《Pro ASP.NET MVC 5 Platform》一书中详细介绍所有身份验证和授权功能，该书将于 2014 年由 Apress 出版。但我不希望你为了学习像 Web 应用程序安全这样基础的知识而不得不购买第二本书，因此 Apress 已慷慨同意将《Platform》一书中关键的安全章节打包，并允许从 [Apress.com](http://Apress.com) 免费下载。当然，这些内容要等到我写完这本书后才能提供，但这是我接下来的项目，预计在 2014 年不久之后即可下载。

### 创建基本安全策略

我将从配置`表单身份验证`开始，这是在 ASP.NET 应用程序中对用户进行身份验证的方式之一。在代码清单 12-1 中，你可以看到我对 `SportsStore.WebUI` 项目中的 `Web.config` 文件所做的添加（位于项目根目录下的文件，而非视图文件夹中的那个）。

***代码清单 12-1***. 在 `Web.config` 文件中配置表单身份验证

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <configSections>
  </configSections>

<connectionStrings>
    <add name="EFDbContext" connectionString="Data Source=(localdb)\v11.0;Initial
        Catalog=SportsStore;Integrated Security=True"
            providerName="System.Data.SqlClient" />
  </connectionStrings>

<appSettings>
    <add key="webpages:Version" value="3.0.0.0" />
    <add key="webpages:Enabled" value="false" />
     <add key="ClientValidationEnabled" value="true" />
    <add key="UnobtrusiveJavaScriptEnabled" value="true" />
    <add key="Email.WriteAsFile" value="true"/>
  </appSettings>
  <system.web>
    <compilation debug="true" targetFramework="4.5.1" />
    <httpRuntime targetFramework="4.5.1" />
    <globalization uiCulture="en-US" culture="en-US" />
    <authentication mode="Forms">
      <forms loginUrl="~/Account/Login" timeout="2880" />
    </authentication>
  </system.web>
</configuration>
```

身份验证通过 `authentication` 元素进行设置，我使用 `mode` 属性指定了表单身份验证，这是面向互联网的 Web 应用程序最常用的一种方式。在 ASP.NET 4.5.1 中，微软增加了对更广泛、更适合互联网的身份验证选项的支持，正如本章前面所述，我在《Pro ASP.NET MVC 5 Platform》一书中对此进行了描述。我将坚持使用表单身份验证，因为它适用于本地用户凭据，并且设置和管理都很简单。

![image](img/sq.jpg) **注意** 表单身份验证的主要替代方案是 `Windows 身份验证`（使用操作系统凭据来识别用户）和`组织身份验证`（使用云服务（如 Windows Azure）对用户进行身份验证）。我不会深入探讨这些选项，因为它们不常用于面向互联网的应用程序。

`loginUrl` 属性告诉 ASP.NET 在用户需要身份验证时将其重定向到何处（本例中为 `~/Account/Login` URL），而 `timeout` 属性指定用户成功登录后保持身份验证状态的时间，以分钟为单位（2,880 分钟即 48 小时）。

下一步是告诉 ASP.NET 从哪里获取应用程序用户的详细信息。我将其作为一个单独的步骤，因为接下来我要做一件在真实项目中绝对不应该做的事情：我将在 `Web.config` 文件中定义用户名和密码。你可以在代码清单 12-2 中看到这些更改。

***代码清单 12-2***. 在 `Web.config` 文件中定义用户名和密码

```xml
...
<authentication mode="Forms">
  <forms loginUrl="~/Account/Login" timeout="2880">
    <credentials passwordFormat="Clear">
      <user name="admin" password="secret" />
    </credentials>
  </forms>
</authentication>
...
```

我想保持示例简单，并专注于 MVC 框架如何让你将身份验证和授权应用于 Web 应用程序。但是，将凭据放在 `Web.config` 文件中是灾难的根源，尤其是当你将 `credentials` 元素上的 `passwordFormat` 属性设置为 `Clear` 时，这意味着密码以纯文本形式存储。

![image](img/sq.jpg) **警告** 不要将用户凭据存储在 `Web.config` 文件中，也不要将密码存储为纯文本。有关通过数据库管理用户的详细信息，请参阅我的《Pro ASP.NET MVC 5 Platform》一书中的免费章节（如本节开头所述）。

尽管不适合真实项目，但使用 `Web.config` 文件存储凭据让我能够专注于 MVC 功能，而不会被核心 ASP.NET 平台的细节所干扰。对 `Web.config` 文件进行添加的结果是，我有了一个硬编码的用户名（`admin`）和密码（`secret`）。

### 使用过滤器应用授权

MVC 框架有一个强大的功能，称为`过滤器`。这些是可以应用于操作方法或控制器类的 .NET 属性，它们会在处理请求时引入额外的逻辑，以改变 MVC 框架的行为。

有多种不同类型的过滤器可用，你还可以创建自己的自定义过滤器，我将在第 18 章中对此进行解释。目前我感兴趣的过滤器是默认的`授权过滤器` `Authorize`。在代码清单 12-3 中，你可以看到我如何将此过滤器应用于 `Admin` 控制器。

***代码清单 12-3***. 在 `AdminController.cs` 文件中添加 `Authorize` 属性

```csharp
using System.Linq;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Controllers {

[Authorize]
    public class AdminController : Controller {
        private IProductRepository repository;

public AdminController(IProductRepository repo) {
    repository = repo;
}

// ...为简洁起见，省略了操作方法...
}
```

当无参数应用时，`Authorize` 特性会授予所有已认证用户对控制器操作方法的访问权限。这意味着，如果你已通过认证，就会自动获得使用管理功能的授权。这对于 SportsStore 来说没有问题，因为该应用只有一组受限的操作方法和一个用户。

![image](img/sq.jpg) `注意` 你可以将筛选器应用于单个操作方法或控制器。当将筛选器应用于控制器时，其效果等同于将该筛选器应用于控制器类中的每一个操作方法。在清单 12-3 中，我将 `Authorize` 筛选器应用于该类，因此 `Admin` 控制器中的所有操作方法仅对已认证用户可用。

你可以通过运行应用程序并导航到 `/Admin/Index` URL 来查看 `Authorize` 筛选器的效果。你将看到一个类似于图 12-1 所示的错误。

![9781430265290_Fig12-01.jpg](img/9781430265290_Fig12-01.jpg)

图 12-1. `Authorize` 筛选器的效果

当你尝试访问 `Admin` 控制器的 `Index` 操作方法时，MVC 框架会检测到 `Authorize` 筛选器。由于你尚未通过认证，你将被重定向到 `Web.config` 表单认证部分中指定的 URL：`/Account/Login`。我尚未创建 `Account` 控制器（这正是图中所示错误的原因），但 MVC 框架尝试重定向请求这一事实表明 `Authorize` 筛选器正在工作。

## 创建认证提供程序

使用表单认证功能需要调用 `System.Web.Security.FormsAuthentication` 类的两个静态方法：

*   `Authenticate` 方法用于验证用户提供的凭据。
*   `SetAuthCookie` 方法用于向浏览器的响应中添加一个 cookie，这样用户就不需要在每次发出请求时都进行认证。

在操作方法中调用静态方法的问题在于，它使得对控制器进行单元测试变得困难：模拟框架通常只能模拟实例成员。构成 MVC 框架的类在设计时考虑到了单元测试，但 `FormsAuthentication` 类的出现早于 MVC 对单元测试友好的设计。

解决这个问题的最佳方法是使用接口将控制器与静态方法解耦，这样做还有一个额外的好处，即符合更广泛的 MVC 设计模式，并且将来更容易切换到不同的认证系统。

我首先定义认证提供程序接口。在 `SportsStore.WebUI` 项目的 `Infrastructure` 文件夹中创建一个名为 `Abstract` 的新文件夹，并添加一个名为 `IAuthProvider` 的新接口。该接口的内容如清单 12-4 所示。

***清单 12-4***. `IAuthProvider.cs` 文件的内容

```csharp
namespace SportsStore.WebUI.Infrastructure.Abstract {

public interface IAuthProvider {
        bool Authenticate(string username, string password);
    }
}
```

现在，我可以创建该接口的一个实现，作为 `FormsAuthentication` 类静态方法的包装器。在 `Infrastructure` 中再创建一个新文件夹——这次命名为 `Concrete`——并创建一个名为 `FormsAuthProvider` 的新类。该类的内容如清单 12-5 所示。

***清单 12-5***. `FormsAuthProvider.cs` 文件的内容

```csharp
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

![image](img/sq.jpg) `注意` 你会看到 Visual Studio 发出警告，提示 `FormsAuthentication.Authenticate` 方法已被弃用。这是微软持续努力合理化用户安全的一部分，用户安全对于任何 Web 应用程序框架来说都是一个棘手的问题。在本章中，这个被弃用的方法足以满足需求，并允许我使用添加到 `Web.config` 文件中的静态详细信息来执行认证。

`Authenticate` 方法的实现调用了我希望从控制器中分离出来的静态 `FormsAuthentication` 方法。最后一步是在 `NinjectDependencyResolver` 类的 `AddBindings` 方法中注册 `FormsAuthProvider`，如清单 12-6 所示。

***清单 12-6***. 在 `NinjectDependencyResolver.cs` 文件中注册认证提供程序

```csharp
using System;
using System.Collections.Generic;
using System.Configuration;
using System.Web.Mvc;
using Moq;
using Ninject;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Concrete;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Infrastructure.Abstract;
using SportsStore.WebUI.Infrastructure.Concrete;

namespace SportsStore.WebUI.Infrastructure {

public class NinjectDependencyResolver : IDependencyResolver {
        private IKernel kernel;

public NinjectDependencyResolver(IKernel kernelParam) {
            kernel = kernelParam;
            AddBindings();
        }

public object GetService(Type serviceType) {
            return kernel.TryGet(serviceType);
        }

public IEnumerable<object> GetServices(Type serviceType) {
            return kernel.GetAll(serviceType);
        }

private void AddBindings() {
            kernel.Bind<IProductRepository>().To<EFProductRepository>();

EmailSettings emailSettings = new EmailSettings {
                WriteAsFile = bool.Parse(ConfigurationManager
                    .AppSettings["Email.WriteAsFile"] ?? "false")
            };

kernel.Bind<IOrderProcessor>().To<EmailOrderProcessor>()
                .WithConstructorArgument("settings", emailSettings);

kernel.Bind<IAuthProvider>().To<FormsAuthProvider>();
        }
    }
}
```

## 创建 Account 控制器

下一个任务是创建 `Account` 控制器和 `Web.config` 文件中引用的 `Login` 操作方法。实际上，我将创建两个版本的 `Login` 方法。第一个将呈现一个包含登录提示的视图，另一个将处理用户提交凭据时的 POST 请求。

首先，我创建了一个视图模型类，用于在控制器和视图之间传递数据。在 `SportsStore.WebUI` 项目的 `Models` 文件夹中添加一个名为 `LoginViewModel.cs` 的新类文件，并编辑其内容，使其与清单 12-7 一致。

***清单 12-7***. `LoginViewModel.cs` 文件的内容

```csharp
using System.ComponentModel.DataAnnotations;

namespace SportsStore.WebUI.Models {

public class LoginViewModel {
        [Required]
        public string UserName { get; set; }

[Required]
        public string Password { get; set; }
    }
}
```

这个类包含用户名和密码的属性，并使用数据注解特性来指定这两个值都是必需的。鉴于只有两个属性，你可能会想不使用视图模型，而依赖 `ViewBag` 将数据传递给视图。然而，定义视图模型是一种良好的实践，这样可以确保从控制器传递到视图以及从模型绑定器传递到操作方法的数据具有一致的类型。

接下来，我创建负责身份验证的 `Account` 控制器。在 `Controllers` 文件夹中新建一个名为 `AccountController.cs` 的类文件，并将其内容编辑为与清单 12-8 一致。

**清单 12-8.** `AccountController.cs` 文件的内容

```csharp
using System.Web.Mvc;
using SportsStore.WebUI.Infrastructure.Abstract;
using SportsStore.WebUI.Models;

namespace SportsStore.WebUI.Controllers {

public class AccountController : Controller {
        IAuthProvider authProvider;

public AccountController(IAuthProvider auth) {
            authProvider = auth;
        }

public ViewResult Login() {
            return View();
        }

[HttpPost]
        public ActionResult Login(LoginViewModel model, string returnUrl) {

if (ModelState.IsValid) {
                if (authProvider.Authenticate(model.UserName, model.Password)) {
                    return Redirect(returnUrl ?? Url.Action("Index", "Admin"));
                } else {
                    ModelState.AddModelError("", "Incorrect username or password");
                    return View();
                }
            } else {
                return View();
            }
        }
    }
}
```

## 创建视图

为了创建要求用户输入凭据的视图，请在 `SportsStore.WebUI` 文件夹中创建 `Views/Account` 文件夹。右键单击新文件夹，从菜单中选择“添加”![image](img/arrow.jpg)“MVC 5 视图页（Razor）”，将名称设置为 `Login`，然后单击“确定”创建 `Login.cshtml` 文件。将新文件的内容编辑为与清单 12-9 一致。

**清单 12-9.** `Login.cshtml` 文件的内容

```html
@model SportsStore.WebUI.Models.LoginViewModel

@{
    ViewBag.Title = "Admin: Log In";
    Layout = "∼/Views/Shared/_AdminLayout.cshtml";
}

<div class="panel">
    <div class="panel-heading">
        <h3> Log In</h3>
    </div>
    <div class="panel-body">
        <p class="lead">Please log in to access the administration area:</p>
        @using (Html.BeginForm()) {
            @Html.ValidationSummary()
            <div class="form-group">
                <label>User Name:</label>
                @Html.TextBoxFor(m => m.UserName, new { @class = "form-control" })
            </div>
            <div class="form-group">
                <label>Password:</label>
                @Html.PasswordFor(m => m.Password, new { @class = "form-control" })
            </div>
            <input type="submit" value="Log in"  class="btn btn-primary"/>
        }
    </div>
</div>
```

此视图使用了 `_AdminLayout.cshtml` 布局和 Bootstrap 类来设置内容样式。该视图没有使用新技术，除了使用了 `Html.PasswordFor` 辅助方法，该方法生成一个 `type` 属性设置为 `password` 的 `input` 元素。我将在第 21 章中介绍完整的 HTML 辅助方法集。您可以通过启动应用程序并导航到 `/Admin/Index` URL 来查看视图的显示效果，如图 12-2 所示。

![9781430265290_Fig12-02.jpg](img/9781430265290_Fig12-02.jpg)

**图 12-2.** 登录视图

我应用于视图模型属性的 `Required` 特性通过客户端验证强制执行。（请记住，所需的 JavaScript 库已包含在上一章创建的 `_AdminLayout.cshtml` 布局中。）用户只有在提供了用户名和密码后才能提交表单，并且当我调用 `FormsAuthentication.Authenticate` 方法时，会在服务器端执行身份验证。

![image](img/sq.jpg) **注意** 通常，使用客户端数据验证是一个好主意。它可以减轻服务器的一些工作，并让用户立即获得关于他们提供的数据的反馈。但是，您不应尝试在客户端执行身份验证，因为这通常涉及将有效凭据发送到客户端，以便用于检查用户输入的用户名和密码，或者至少信任客户端关于是否成功通过身份验证的报告。身份验证必须始终在服务器端完成。

当我收到错误的凭据时，我会向 `ModelState` 添加一个错误并重新渲染视图。这会导致在验证摘要区域显示一条消息，我通过在视图中调用 `Html.ValidationSummary` 辅助方法创建了该区域。这保护了 SportsStore 管理功能。只有在用户提供了有效凭据并收到一个 cookie（该 cookie 将附加到后续请求）后，他们才能访问这些功能。

### 单元测试：身份验证

测试 `Account` 控制器需要我检查两种行为：当提供有效凭据时，用户应通过身份验证；当提供无效凭据时，用户应*不*通过身份验证。我通过创建 `IAuthProvider` 接口的模拟实现，并检查控制器 `Login` 方法结果的类型和性质来执行这些测试。我在一个新的单元测试文件 `AdminSecurityTests.cs` 中创建了以下测试：

# 图片上传

我将通过一些更复杂的功能来完善 SportsStore 的用户体验：我将为管理员添加上传产品图片并将其存储在数据库中的功能，以便在产品目录中显示它们。这本身并不是特别有趣或有用，但它确实让我能够演示一些重要的 MVC Framework 功能。

## 扩展数据库

打开 Visual Studio 的服务器资源管理器窗口，导航到第 7 章创建的数据库中的`Products`表。数据连接的名称可能已更改为`EFDbContext`，这是在`Web.config`文件中分配给连接的名称。Visual Studio 在重命名连接时有时会不一致，因此您可能还会看到创建连接时显示的原始名称。右键单击`Products`表，从弹出菜单中选择“新建查询”，然后在文本区域中输入以下 SQL：

```sql
ALTER TABLE [dbo].[Products]
    ADD [ImageData]     VARBINARY (MAX) NULL,
        [ImageMimeType] VARCHAR (50)    NULL;
```

单击窗口左上角的“执行”按钮（标有箭头），Visual Studio 将更新数据库，向表中添加两个新列。要测试更新，请在服务器资源管理器窗口中右键单击`Products`表，然后从菜单中选择“打开表定义”。您将看到现在存在名为`ImageData`和`ImageMimeType`的列，如图 12-3 所示。

![9781430265290_Fig12-03.jpg](img/9781430265290_Fig12-03.jpg)

图 12-3. 向数据库添加列

![image](img/sq.jpg) **提示** 如果列不可见，请关闭设计窗口，在服务器资源管理器中右键单击数据连接，然后从菜单中选择“刷新”。当您再次选择“打开表定义”菜单项时，新列应该可见。

## 增强领域模型

我需要在`SportsStore.Domain`项目的`Product`类中添加两个与数据库新列对应的新字段，如清单 12-10 所示。

***清单 12-10***. 在`Product.cs`文件中添加属性

```csharp
using System.ComponentModel.DataAnnotations;
using System.Web.Mvc;

namespace SportsStore.Domain.Entities {

    public class Product {

        [HiddenInput(DisplayValue = false)]
        public int ProductID { get; set; }

        [Required(ErrorMessage = "Please enter a product name")]
        public string Name { get; set; }
        [DataType(DataType.MultilineText)]

        [Required(ErrorMessage = "Please enter a description")]
        public string Description { get; set; }

        [Required]
        [Range(0.01, double.MaxValue, ErrorMessage = "Please enter a positive price")]
        public decimal Price { get; set; }

        [Required(ErrorMessage = "Please specify a category")]
        public string Category { get; set; }

        public byte[] ImageData { get; set; }
        public string ImageMimeType { get; set; }
    }
}
```

![image](img/sq.jpg) **警告** 确保您添加到`Product`类中的属性名称与您在数据库中赋予新列的名称完全匹配。

## 创建上传用户界面元素

下一步是添加对处理文件上传的支持。这涉及创建一个管理员可以用来上传图像的 UI。修改`Views/Admin/Edit.cshtml`视图，使其与清单 12-11 匹配。

***清单 12-11***. 在`Edit.cshtml`文件中添加对图像的支持

```csharp
using System.Web.Mvc;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Moq;
using SportsStore.WebUI.Controllers;
using SportsStore.WebUI.Infrastructure.Abstract;
using SportsStore.WebUI.Models;

namespace SportsStore.UnitTests {
    [TestClass]
    public class AdminSecurityTests {

        [TestMethod]
        public void Can_Login_With_Valid_Credentials() {

            // Arrange - create a mock authentication provider
            Mock<IAuthProvider> mock = new Mock<IAuthProvider>();
            mock.Setup(m => m.Authenticate("admin", "secret")).Returns(true);

            // Arrange - create the view model
            LoginViewModel model = new LoginViewModel {
                UserName = "admin",
                Password = "secret"
            };

            // Arrange - create the controller
            AccountController target = new AccountController(mock.Object);

            // Act - authenticate using valid credentials
            ActionResult result = target.Login(model, "/MyURL");

            // Assert
            Assert.IsInstanceOfType(result, typeof(RedirectResult));
            Assert.AreEqual("/MyURL", ((RedirectResult)result).Url);
        }

        [TestMethod]
        public void Cannot_Login_With_Invalid_Credentials() {

            // Arrange - create a mock authentication provider
            Mock<IAuthProvider> mock = new Mock<IAuthProvider>();
            mock.Setup(m => m.Authenticate("badUser", "badPass")).Returns(false);

            // Arrange - create the view model
            LoginViewModel model = new LoginViewModel {
                UserName = "badUser",
                Password = "badPass"
            };

            // Arrange - create the controller
            AccountController target = new AccountController(mock.Object);

            // Act - authenticate using valid credentials
            ActionResult result = target.Login(model, "/MyURL");

            // Assert
            Assert.IsInstanceOfType(result, typeof(ViewResult));
            Assert.IsFalse(((ViewResult)result).ViewData.ModelState.IsValid);
        }
    }
}
```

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

@using (Html.BeginForm("Edit", "Admin",
        FormMethod.Post, new { enctype = "multipart/form-data" })) {
    <div class="panel-body">
        @Html.HiddenFor(m => m.ProductID)
        @foreach (var property in ViewData.ModelMetadata.Properties) {
            switch (property.PropertyName) {
                case "ProductID":
                case "ImageData":
                case "ImageMimeType":
                    // do nothing
                    break;
                default:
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
                    break;
            }
        }

<div class="form-group">
            <div style="position:relative;">
                <label>Image</label>
                <a class='btn' href='javascript:;'>
                    Choose File...
                    <input type="file" name="Image" size="40"
                        style="position:absolute;z-index:2;top:0;
                            left:0;filter: alpha(opacity=0); opacity:0;
                            background-color:transparent;color:transparent;"
                        onchange='$("#upload-file-info").html($(this).val());'>
                </a>
                <span class='label label-info' id="upload-file-info"></span>
            </div>
            @if (Model.ImageData == null) {
                <div class="form-control-static">No Image</div>
            } else {
                <img class="img-thumbnail" width="150" height="150"
                        src="@Url.Action("GetImage", "Product",
                        new { Model.ProductID })" />
            }
        </div>
    </div>

<div class="panel-footer">
        <input type="submit" value="Save" class="btn btn-primary" />
        @Html.ActionLink("Cancel and return to List", "Index", null, new {
        @class = "btn btn-default"
    })
    </div>
}
</div>
```

您可能已经知道，只有当 HTML 表单元素定义了`enctype`值为`multipart/form-data`时，Web 浏览器才能正确上传文件。换句话说，要成功上传，表单元素必须如下所示：

```
...
<form action="/Admin/Edit" enctype="multipart/form-data" method="post">
...
```

没有`enctype`属性，浏览器将只传输文件名而不传输其内容，这完全没有用。为了确保出现`enctype`属性，我必须使用`Html.BeginForm`辅助方法的一个重载，该重载允许我指定 HTML 属性，如下所示：

```
...
@using (Html.BeginForm("Edit", "Admin",
    FormMethod.Post, new { enctype = "multipart/form-data" })) {
...
```

视图中还有另外两处更改。第一处是，我将生成输入元素时使用的 Razor `if`表达式替换为了`switch`语句。效果相同，但它允许我更简洁地指定要跳过的模型属性，并且我不想直接向用户显示与图像相关的属性。

相反，我做了剩下的更改，即添加一个`type`为`file`的输入元素以允许文件上传，以及一个`img`元素来显示与产品关联的图像（如果数据库中存在的话）。

内联 CSS 和 JavaScript 的混乱代码解决了 Bootstrap 库的一个缺陷：它无法正确样式化文件输入元素。有许多扩展可以添加缺失的功能，但我选择了清单中所示的魔法咒语，因为它既自包含又可靠。它不会改变 MVC 框架的工作方式，只会改变 `Edit.cshtml` 文件中元素的样式。

## 将图像保存到数据库

我需要增强 `Admin` 控制器中 `Edit` 操作方法的 POST 版本，以便获取已上传的图像数据并将其保存到数据库中。`清单 12-12` 显示了所需的更改。

`清单 12-12`. 在 `AdminController.cs` 文件中处理图像数据

```
using System.Linq;
using System.Web;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Controllers {

[Authorize]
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
        public ActionResult Edit(Product product, HttpPostedFileBase image = null) {
            if (ModelState.IsValid) {
                if (image != null) {
                    product.ImageMimeType = image.ContentType;
                    product.ImageData = new byte[image.ContentLength];
                    image.InputStream.Read(product.ImageData, 0, image.ContentLength);
                }
                repository.SaveProduct(product);
                TempData["message"] = string.Format("{0} has been saved", product.Name);
                return RedirectToAction("Index");
            } else {
                // there is something wrong with the data values
                return View(product);
            }
        }

public ViewResult Create() {
            return View("Edit", new Product());
        }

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

我为 `Edit` 方法添加了一个新参数，MVC 框架使用该参数将上传的文件数据传递给操作方法。我检查参数值是否为 `null`；如果不是，我将数据和 MIME 类型从参数复制到 `Product` 对象中，以便将其保存到数据库。我还必须更新 `SportsStore.Domain` 项目中的 `EFProductRepository` 类，以确保分配给 `ImageData` 和 `ImageMimeType` 属性的值存储在数据库中。清单 12-13 显示了对 `SaveProduct` 方法所需的更改。

**清单 12-13**. 确保图像值存储在 `EFProductRepository.cs` 文件的数据库中

```
...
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
            dbEntry.ImageData = product.ImageData;
            dbEntry.ImageMimeType = product.ImageMimeType;
        }
    }
    context.SaveChanges();
}
...
```

## 实现 `GetImage` 操作方法

在清单 12-11 中，我添加了一个 `img` 元素，其内容通过 `Product` 控制器上的 `GetImage` 操作方法获取。我将实现此操作方法，以便能够显示数据库中包含的图像。清单 12-14 显示了该操作方法的定义。

**清单 12-14**. `ProductController.cs` 文件中的 `GetImage` 操作方法

# ProductController 与图像处理

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Models;

namespace SportsStore.WebUI.Controllers {

public class ProductController : Controller {
        private IProductRepository repository;
        public int PageSize = 4;

public ProductController(IProductRepository productRepository) {
            this.repository = productRepository;
        }

public ViewResult List(string category, int page = 1) {
            ProductsListViewModel model = new ProductsListViewModel {
                Products = repository.Products
                    .Where(p => category == null || p.Category == category)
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
            return View(model);
        }

public FileContentResult GetImage(int productId) {
            Product prod = repository.Products
                .FirstOrDefault(p => p.ProductID == productId);
            if (prod != null) {
                return File(prod.ImageData, prod.ImageMimeType);
            } else {
                return null;
            }
        }
    }
}
```

此方法尝试查找与参数指定的 ID 匹配的产品。当您想要向客户端浏览器返回文件时，`FileContentResult` 类用作操作方法的返回结果，并且使用基控制器类的 `File` 方法创建实例。我将在第 17 章中讨论可以从操作方法返回的不同类型的结果。

## 单元测试：检索图像

我想确保 `GetImage` 方法从存储库返回正确的 MIME 类型，并确保当我请求一个不存在的产品 ID 时不返回任何数据。以下是我创建的测试方法，我在一个名为 `ImageTests.cs` 的新单元测试文件中定义了它们：

```csharp
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Moq;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Controllers;
using System.Linq;
using System.Web.Mvc;

namespace SportsStore.UnitTests {
    [TestClass]
    public class ImageTests {

[TestMethod]
        public void Can_Retrieve_Image_Data() {
            // 安排 - 创建一个包含图片数据的产品
            Product prod = new Product {
                ProductID = 2,
                Name = "测试",
                ImageData = new byte[] { },
                ImageMimeType = "image/png"
            };

            // 安排 - 创建模拟仓库
            Mock<IProductRepository> mock = new Mock<IProductRepository>();
            mock.Setup(m => m.Products).Returns(new Product[] {
                new Product {ProductID = 1, Name = "P1"},
                prod,
                new Product {ProductID = 3, Name = "P3"}
            }.AsQueryable());

            // 安排 - 创建控制器
            ProductController target = new ProductController(mock.Object);

            // 执行 - 调用 GetImage 操作方法
            ActionResult result = target.GetImage(2);

            // 断言
            Assert.IsNotNull(result);
            Assert.IsInstanceOfType(result, typeof(FileResult));
            Assert.AreEqual(prod.ImageMimeType, ((FileResult)result).ContentType);
        }

[TestMethod]
        public void Cannot_Retrieve_Image_Data_For_Invalid_ID() {
            // 安排 - 创建模拟仓库
            Mock<IProductRepository> mock = new Mock<IProductRepository>();
            mock.Setup(m => m.Products).Returns(new Product[] {
                new Product {ProductID = 1, Name = "P1"},
                new Product {ProductID = 2, Name = "P2"}
            }.AsQueryable());

            // 安排 - 创建控制器
            ProductController target = new ProductController(mock.Object);

            // 执行 - 调用 GetImage 操作方法
            ActionResult result = target.GetImage(100);

            // 断言
            Assert.IsNull(result);
        }
    }
}
```

当处理有效的产品 ID 时，我会检查是否从操作方法中获取了 `FileResult` 结果，并且内容类型是否与模拟数据中的类型匹配。`FileResult` 类不允许我访问文件的二进制内容，因此我只能满足于一个不够完美的测试。当请求无效的产品 ID 时，我会检查以确保结果为 `null`。

管理员现在可以为产品上传图片。你可以通过启动应用程序，导航到 `/Admin/Index` URL 并编辑其中一个产品来亲自尝试。图 12-4 展示了一个示例。

![9781430265290_Fig12-04.jpg](img/9781430265290_Fig12-04.jpg)

图 12-4. 向产品列表中添加图片

## 显示产品图片

剩下的工作就是在产品目录中，将图片与产品描述一起显示出来。编辑 `Views/Shared/ProductSummary.cshtml` 视图，以反映清单 12-15 中以粗体显示的更改。

### 清单 12-15. 在 `ProductSummary.cshtml` 文件中显示图片

```html
@model SportsStore.Domain.Entities.Product

<div class="well">

@if (Model.ImageData != null) {
        <div class="pull-left" style="margin-right: 10px">
            <img class="img-thumbnail" width="75" height="75"
               src="@Url.Action("GetImage", "Product",
                new { Model.ProductID })" />
        </div>
    }

<h3>
        <strong>@Model.Name</strong>
        <span class="pull-right label label-primary">@Model.Price.ToString("c")</span>
    </h3>
    @using (Html.BeginForm("AddToCart", "Cart")) {
        <div class="pull-right">
            @Html.HiddenFor(x => x.ProductID)
            @Html.Hidden("returnUrl", Request.Url.PathAndQuery)
            <input type="submit" class="btn btn-success" value="加入购物车" />
        </div>
    }
    <span class="lead"> @Model.Description</span>
</div>
```

完成这些更改后，当客户浏览目录时，他们将看到图片作为产品描述的一部分显示出来，如图 12-5 所示。

![9781430265290_Fig12-05.jpg](img/9781430265290_Fig12-05.jpg)

图 12-5. 显示产品图片

## 总结

在本章及之前的章节中，我演示了如何使用 ASP.NET MVC 框架创建一个真实的电子商务应用程序。这个扩展示例介绍了该框架的许多关键特性：控制器、操作方法、路由、视图、模型绑定、元数据、验证、布局、身份验证等等。你还了解了如何使用与 MVC 相关的一些关键技术。这些技术包括 Entity Framework、Ninject、Moq 以及 Visual Studio 对单元测试的支持。最终成果是一个具有清晰、面向组件架构的应用程序，它分离了各种关注点，并且拥有易于扩展和维护的代码库。在下一章中，我将向你展示如何将 SportsStore 应用程序部署到生产环境。