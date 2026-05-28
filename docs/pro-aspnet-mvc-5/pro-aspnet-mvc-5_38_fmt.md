# 筛选器

*筛选器*将额外的逻辑注入到 MVC 框架的请求处理过程中。它们提供了一种简单而优雅的方式来实现*横切关注点*。这个术语指的是在整个应用程序中都会使用，但又不能整齐地归入任何一个地方的功能，否则会破坏关注点分离模式。横切关注点的典型例子包括日志记录、授权和缓存。在本章中，我将向你展示 MVC 框架支持的不同类别的筛选器、如何创建和使用自定义筛选器，以及如何控制它们的执行。表 18-1 提供了本章的摘要。

表 18-1. 章节摘要

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 将额外逻辑注入请求处理过程 | 将筛选器应用于控制器或其操作方法 | 1–8 |
| 将操作方法限制为特定用户和组 | 使用授权筛选器 | 9–12 |
| 对请求进行身份验证 | 使用身份验证筛选器 | 13–19 |
| 处理执行请求时的错误 | 使用异常筛选器 | 20–30 |
| 将通用逻辑注入请求处理过程 | 使用操作筛选器 | 31–35 |
| 检查或修改操作方法生成的结果 | 使用结果筛选器 | 36–41 |
| 不使用特性即可使用筛选器 | 使用内置的控制器方法 | 42 |
| 定义适用于应用程序中所有操作方法的筛选器 | 定义全局筛选器 | 43–46 |
| 控制筛选器的执行顺序 | 使用 `Order` 参数 | 47–49 |
| 为某个操作方法覆盖全局和控制器筛选器 | 使用覆盖筛选器 | 50–54 |

## 准备示例项目

对于本章，我使用空模板创建了一个名为 `Filters` 的新 MVC 项目，并勾选了添加核心 MVC 文件夹和引用的选项。我创建了一个 `HomeController` 控制器，其中包含清单 18-1 中所示的操作方法。本章中我只关注控制器，因此我从操作方法返回字符串值，而不是 `ActionResult` 对象。这会导致 MVC 框架将字符串值直接发送到浏览器，从而绕过 Razor 视图引擎。

清单 18-1. `HomeController.cs` 文件的内容

```csharp
using System.Web.Mvc;

namespace Filters.Controllers {
    public class HomeController : Controller {

        public string Index() {
            return "这是 Home 控制器上的 Index 操作方法";
        }
    }
}
```

在本章后面，我将演示如何使用一个名为*身份验证筛选器*的新 MVC 功能，为此我需要能够执行一些简单的用户身份验证。正如我在第 12 章中解释的那样，本书不涵盖底层 ASP.NET 平台的安全功能，但 Apress 将在 2014 年出版我即将推出的 *Pro ASP.NET MVC 5 Platform* 一书时，免费分发其中的安全章节。因此，为了演示属于 MVC 框架一部分的身份验证筛选器功能，我将采用与第 12 章相同的方法，在 `Web.config` 文件中定义静态用户凭据，如清单 18-2 所示。

清单 18-2. 在 `Web.config` 文件中定义用户凭据

```xml
...
<system.web>
  <compilation debug="true" targetFramework="4.5.1" />
  <httpRuntime targetFramework="4.5.1" />
  <authentication mode="Forms">
    <forms loginUrl="∼/Account/Login" timeout="2880">
      <credentials passwordFormat="Clear">
        <user name="user"  password="secret"/>
        <user name="admin" password="secret" />
      </credentials>
    </forms>
  </authentication>
</system.web>
...
```

我定义了两个用户，`user` 和 `admin`，并为它们分配了相同的密码 `secret`，以保持简单。我再次使用了表单身份验证，并使用 `loginUrl` 属性指定未经验证的请求应重定向到 `/Account/Login` URL。在清单 18-3 中，你可以看到我添加到项目中的 `Account` 控制器的内容，其 `Login` 操作将成为默认路由配置的目标。

清单 18-3. `AccountController.cs` 文件的内容

```csharp
using System.Web.Mvc;
using System.Web.Security;

namespace Filters.Controllers {
    public class AccountController : Controller {

        public ActionResult Login() {
            return View();
        }

        [HttpPost]
        public ActionResult Login(string username, string password, string returnUrl) {
            bool result = FormsAuthentication.Authenticate(username, password);
            if (result) {
                FormsAuthentication.SetAuthCookie(username, false);
                return Redirect(returnUrl ?? Url.Action("Index", "Admin"));
            } else {
                ModelState.AddModelError("", "用户名或密码不正确");
                return View();
            }
        }
    }
}
```

为了创建将从用户那里收集候选凭据的视图，请创建一个 `Views/Shared` 文件夹并右键单击它。选择“添加”![image](img/arrow.jpg)“MVC 5 视图页 (Razor)”，将名称设置为 `Login.cshtml`，然后单击“确定”按钮创建视图。编辑新视图，使其内容与清单 18-4 所示一致。

![image](img/sq.jpg) **注意** 我正在创建一个共享视图，因为我将在本章后面添加第二个身份验证控制器，并且希望重用该视图。

清单 18-4. `Login.cshtml` 文件的内容

```html
@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title></title>
</head>
<body>
    @using (Html.BeginForm()) {
        @Html.ValidationSummary()
        <p><label>用户名：</label><input name="username" /></p>
        <p><label>密码：</label><input name="password" type="password"/></p>
        <input type="submit" value="登录" />
    }
</body>
</html>
```

## 设置起始 URL 并测试应用程序

与所有示例项目一样，我希望 Visual Studio 从应用程序的根 URL 启动，而不是根据正在编辑的文件来猜测 URL。从 Visual Studio 的 `Project` 菜单中选择 `Filters Properties`，切换到 `Web` 选项卡，然后在 `Start Action` 部分勾选 `Specific Page` 选项。你无需提供值，只需勾选该选项即可。如果启动示例应用程序，你将得到如图 18-1 所示的响应。

![9781430265290_Fig18-01.jpg](img/9781430265290_Fig18-01.jpg)

图 18-1. 运行示例应用程序

## 使用过滤器

你已经在第 12 章中见过一个过滤器的示例，当时我将授权应用于 SportsStore 管理控制器的操作方法。我希望操作方法仅由已通过身份验证的用户使用，这让我面临多种方法的选择。我可以在每个操作方法中检查请求的授权状态，如清单 18-5 所示。

清单 18-5. 在操作方法中显式检查授权

```
namespace SportsStore.WebUI.Controllers {

public class AdminController : Controller {

// ... 实例变量和构造函数

public ViewResult Index() {
            if (!Request.IsAuthenticated) {
                FormsAuthentication.RedirectToLoginPage();
            }
            // ... 操作方法的其余部分
        }

public ViewResult Create() {
            if (!Request.IsAuthenticated) {
                FormsAuthentication.RedirectToLoginPage();
            }
            // ... 操作方法的其余部分
        }

public ViewResult Edit(int productId) {
            if (!Request.IsAuthenticated) {
                FormsAuthentication.RedirectToLoginPage();
            }
            // ... 操作方法的其余部分
        }

// ... 其他操作方法
    }
}
```

你可以看到这种方法存在大量重复，这就是我决定改用过滤器的原因，如清单 18-6 所示。

**清单 18-6.** 应用过滤器

```
namespace SportsStore.WebUI.Controllers {

[Authorize]
    public class AdminController : Controller {

// ... 实例变量和构造函数

public ViewResult Index() {
            // ... 操作方法的其余部分
        }

public ViewResult Create() {
            // ... 操作方法的其余部分
        }

public ViewResult Edit(int productId) {
            // ... 操作方法的其余部分
        }

// ... 其他操作方法
    }
}
```

过滤器是 .NET 特性，它们为请求处理管道添加了额外的步骤。我在清单 18-6 中使用了 `Authorize` 过滤器，其效果与清单 18-5 中所有重复的检查相同。

## 过滤器类型介绍

MVC 框架支持五种不同类型的过滤器。每种过滤器都允许你在请求处理的不同阶段引入逻辑。这些过滤器类型在表 18-2 中进行了描述。

表 18-2. MVC 框架过滤器类型

![table18-2.jpg](img/table18-2.jpg)

在 MVC 框架调用操作方法之前，它会检查方法定义，看其是否具有实现表 18-2 中列出的接口的特性。如果有，则在请求处理过程中的适当点调用这些接口定义的方法。该框架包含实现过滤器接口的默认特性类。我将在本章后面向你展示如何使用这些默认类。

![image](img/sq.jpg) **提示** MVC 5 引入了一个新接口 `IoverrideFilter`，我将在本章后面的“重写过滤器”部分进行描述。

`ActionFilterAttribute` 类同时实现了 `IActionFilter` 和 `IResultFilter` 接口。这个类是抽象的，这迫使你必须提供一个实现。`AuthorizeAttribute` 和 `HandleErrorAttribute` 类包含有用的功能，并且无需创建派生类即可使用。

## 将过滤器应用于控制器和操作方法

过滤器可以应用于单个操作方法，也可以应用于整个控制器。在清单 18-6 中，我将 `Authorize` 过滤器应用于 `AdminController` 类，其效果等同于将其应用于控制器中的每个操作方法，如清单 18-7 所示。

**清单 18-7.** 将过滤器单独应用于操作方法

```
namespace SportsStore.WebUI.Controllers {

public class AdminController : Controller {

// ... 实例变量和构造函数
        [Authorize]
        public ViewResult Index() {
            // ... 操作方法的其余部分
        }

[Authorize]
        public ViewResult Create() {
            // ... 操作方法的其余部分
        }

// ... 其他操作方法
    }
}
```

你可以应用多个过滤器，并混合搭配它们的应用级别，即它们是应用于控制器还是单个操作方法。清单 18-8 展示了三个不同的过滤器在同时使用。

**清单 18-8.** 在控制器类中应用多个过滤器

```
[Authorize(Roles="trader")] // 应用于所有操作
public class ExampleController : Controller {

[ShowMessage]                   // 仅应用于此操作
    [OutputCache(Duration=60)]      // 仅应用于此操作
    public ActionResult Index() {
        // ... 操作方法主体
    }
}
```

此清单中的一些过滤器带有参数。我将在描述不同类型的过滤器时向你展示它们是如何工作的。

![image](img/sq.jpg) **注意** 如果你为控制器定义了自定义基类，则应用于基类的任何过滤器都会影响派生类。

## 使用授权过滤器

授权过滤器在身份验证过滤器之后、操作过滤器之前以及操作方法被调用之前运行。顾名思义，这些过滤器强制执行你的授权策略，确保只有经过批准的用户才能调用操作方法。

身份验证过滤器和授权过滤器之间存在某种复杂的关系，一旦你理解了授权过滤器的工作原理，就更容易解释这种关系。我将在本章后面的“使用身份验证过滤器”部分解释这种关系。授权过滤器实现了 `IAuthorizationFilter` 接口，如清单 18-9 所示。

**清单 18-9.** `IAuthorizationFilter` 接口

```
namespace System.Web.Mvc {

public interface IAuthorizationFilter {
        void OnAuthorization(AuthorizationContext filterContext);
    }
}
```

如果你愿意，可以创建一个实现 `IAuthorizationFilter` 接口的类，并创建你自己的安全逻辑。请参阅侧边栏，了解为什么这是一个非常糟糕的主意。

### 警告：编写安全代码是危险的

编程史上充斥着那些程序员自认为知道如何编写良好安全代码的应用程序的残骸。这实际上是一项很少有人掌握的技能。通常会有一些被遗忘的细节或未经测试的边缘情况，在应用程序的安全性上留下一个大漏洞。如果你不相信我，只需在谷歌上搜索 `security bug` 这个术语，然后开始阅读排名靠前的结果。

尽可能使用经过广泛测试和验证的安全代码。在本例中，MVC 框架提供了一个功能完整的授权过滤器（`AuthorizeAttribute`），可以通过派生它来实现自定义授权策略。我尽量使用它，并建议你也这样做。至少，当你的机密应用数据在互联网上广泛传播时，你可以将部分责任推给微软。

一种更安全的方法是创建 `AuthorizeAttribute` 类的子类，该类负责处理所有棘手的问题，并使编写自定义授权代码变得容易。演示这一点的最佳方法是创建一个自定义过滤器，为此，我在示例项目中添加了一个 `Infrastructure` 文件夹，并在其中创建了一个名为 `CustomAuthAttribute.cs` 的新类文件。你可以在清单 18-10 中看到此文件的内容。

**清单 18-10.** `CustomAuthAttribute.cs` 文件的内容
```

# ASP.NET MVC 授权过滤器

```
using System.Web;
using System.Web.Mvc;

namespace Filters.Infrastructure {
    public class CustomAuthAttribute : AuthorizeAttribute {
        private bool localAllowed;

        public CustomAuthAttribute(bool allowedParam) {
            localAllowed = allowedParam;
        }

        protected override bool AuthorizeCore(HttpContextBase httpContext) {
            if (httpContext.Request.IsLocal) {
                return localAllowed;
            } else {
                return true;
            }
        }
    }
}
```

这是一个简单的授权过滤器。它允许你阻止对本地请求的访问（本地请求是指浏览器和应用服务器运行在同一设备上，例如你的开发 PC）。

我使用了创建授权过滤器的最简单方法：子类化`AuthorizeAttribute`类，然后重写`AuthorizeCore`方法。这确保了我能受益于`AuthorizeAttribute`内置的功能。过滤器的构造函数接受一个`bool`值，指示是否允许本地请求。

过滤器类的有趣部分是`AuthorizeCore`方法的实现，这是 MVC 框架检查过滤器是否授权请求的方式。该方法的参数是一个`HttpContextBase`对象，通过它我可以获取有关正在处理的请求的信息。通过利用`AuthorizeAttribute`基类的内置功能，我只需专注于授权逻辑：如果我想授权请求，则从`AuthorizeCore`方法返回`true`；如果不想，则返回`false`。

### 保持授权属性简单

`AuthorizeCore`方法接收一个`HttpContextBase`对象，该对象提供对请求信息的访问，但不提供有关应用了授权属性的控制器或操作方法的信息。开发人员直接实现`IAuthorizationFilter`接口的主要原因是为了获取传递给`OnAuthorization`方法的`AuthorizationContext`，通过它可以获得更广泛的信息，包括路由详细信息以及当前的控制器和操作方法。

我不推荐这种方法，不仅仅是因为我认为编写自己的安全代码很危险。尽管授权是一个横切关注点，但将逻辑构建到与控制器结构紧密耦合的授权属性中，会破坏关注点分离，并导致测试和维护问题。保持你的授权属性简单，并专注于基于请求的授权。让被授权的内容的上下文来自属性应用的位置。

### 应用自定义授权过滤器

要使用自定义授权过滤器，我只需将属性应用于我想要保护的操作方法或控制器，如清单 18-11 所示，该清单演示了将过滤器应用于`Home`控制器中的`Index`操作方法。

***清单 18-11***. 在`HomeController.cs`文件中应用自定义授权过滤器

```
using System.Web.Mvc;
using Filters.Infrastructure;

namespace Filters.Controllers {
    public class HomeController : Controller {

        [CustomAuth(false)]
        public string Index() {
            return "This is the Index action on the Home controller";
        }
    }
}
```

我将过滤器的构造函数参数设置为`false`，这意味着本地请求将被拒绝访问`Index`操作方法。你可以通过启动应用程序来测试这一点。当浏览器请求根 URL 时，路由配置将定位到`Index`操作方法。如果发出请求的浏览器位于运行 Visual Studio 的机器上，那么你将看到图 18-2 中的结果。过滤器已拒绝授权该请求，MVC 框架以其唯一知道的方式响应：提示用户输入凭据。当然，用户名或密码不会改变请求来自本地机器的事实，此时你无法通过身份验证挑战。

但是，如果你将过滤器的构造函数参数更改为`true`并重新启动应用程序，过滤器将授权该请求。（你无法通过从另一台机器发出请求来测试，因为运行应用程序的 IIS Express 配置为拒绝任何非本地连接。）

![9781430265290_Fig18-02.jpg](img/9781430265290_Fig18-02.jpg)

图 18-2. 自定义授权过滤器为本地请求重新提示输入凭据

### 使用内置授权过滤器

虽然我使用`AuthorizeAttribute`类作为自定义过滤器的基础，但它有自己的`AuthorizeCore`方法实现，可用于执行通用授权任务。直接使用`AuthorizeAttribute`时，我可以使用该类的两个公共属性来指定授权策略，如表 18-3 所示。

表 18-3. `AuthorizeAttribute`属性

| 名称 | 类型 | 描述 |
| --- | --- | --- |
| `Users` | `string` | 允许访问操作方法的用户名列表，以逗号分隔。 |
| `Roles` | `string` | 角色名称列表，以逗号分隔。要访问操作方法，用户必须至少属于这些角色之一。 |

清单 18-12 展示了如何使用内置过滤器通过其中一个属性来保护操作方法。

***清单 18-12***. 使用内置授权过滤器

```
using System.Web.Mvc;
using Filters.Infrastructure;

namespace Filters.Controllers {
    public class HomeController : Controller {

        [Authorize(Users = "admin")]
        public string Index() {
            return "This is the Index action on the Home controller";
        }
    }
}
```

我指定了`admin`用户被授权调用`Index`操作方法，但还有一个隐含条件：请求必须经过身份验证。如果我没有指定任何用户或角色，那么任何经过身份验证的用户都可以使用该操作方法。对于大多数应用程序来说，`AuthorizeAttribute`提供的授权策略已经足够。如果你想实现一些特殊功能，可以像本章前面所做的那样从该类派生，或者使用身份验证过滤器来补充你的配置，我将在下一节中描述。

### 使用身份验证过滤器