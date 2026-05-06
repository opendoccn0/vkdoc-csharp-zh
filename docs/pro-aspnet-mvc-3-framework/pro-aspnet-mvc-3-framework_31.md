# 第 13 章 过滤器

*过滤器*将额外的逻辑注入请求处理管道。它们提供了一种简单而优雅的方式来实现*横切关注点*。这个术语指的是在整个应用程序中使用的功能，并且不能整齐地归入任何一个位置，否则会破坏关注点分离模式。横切关注点的经典示例包括日志记录、授权和缓存。

之所以称为过滤器，是因为在其他 Web 应用程序框架（包括 Ruby on Rails）中也使用相同的术语。然而，MVC 框架过滤器与 ASP.NET 平台的`Request.Filter`和`Response.Filter`对象完全不同，后者对请求和响应流执行转换（这是一种高级且不常执行的活动）。您可以在 MVC 应用程序中使用`Request.Filter`和`Response.Filter`，但通常当 ASP.NET MVC 程序员谈论过滤器时，他们指的是本章介绍的类型。

在本章中，我们将向您展示 MVC 框架支持的不同类别的过滤器、如何创建和使用过滤器，以及如何控制它们的执行。

### 使用过滤器

您已经在第 9 章中看到了一个过滤器的示例，当时我们将授权应用于 SportsStore 管理控制器的操作方法。我们希望操作方法仅由已通过身份验证的用户使用，这为我们提供了多种方法选择。我们可以在每个操作方法中检查请求的授权状态，如清单 13-1 所示。

*清单 13-1 在操作方法中显式检查授权*

```
namespace SportsStore.WebUI.Controllers {

public class AdminController : Controller {

// ... 实例变量和构造函数

public ViewResult Index() {

if (!Request.IsAuthenticated) {

FormsAuthentication.RedirectToLoginPage();

}

// ...操作方法其余部分

}

public ViewResult Create() {

if (!Request.IsAuthenticated) {

FormsAuthentication.RedirectToLoginPage();

}

// ...操作方法其余部分

}

public ViewResult Edit(int productId) {

if (!Request.IsAuthenticated) {

FormsAuthentication.RedirectToLoginPage();

}

// ...操作方法其余部分

}

// ... 其他操作方法

}

}
```

您可以看到这种方法存在大量重复，这就是为什么我们决定改用过滤器，如清单 13-2 所示。

*清单 13-2 应用过滤器*

```
namespace SportsStore.WebUI.Controllers {

[Authorize]

public class AdminController : Controller {

// ... 实例变量和构造函数

public ViewResult Index() {

// ...操作方法其余部分

}

public ViewResult Create() {

// ...操作方法其余部分

}

public ViewResult Edit(int productId) {

// ...操作方法其余部分

}

// ... 其他操作方法

}

}
```



