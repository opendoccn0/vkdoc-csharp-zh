# 控制器扩展性

控制器中经常会出现多个同名操作方法的情况。这可能是由于存在多个参数不同的方法，或者是因为使用了 `ActionName` 特性，使得多个方法代表同一个操作。

在这些情况下，MVC 框架需要一些帮助来选择处理请求的适当操作。实现这一功能的机制称为*操作方法选择器*。它允许你定义某个操作愿意处理的请求类型。在第 8 章中，当我们使用 `HttpPost` 特性限制某个操作时，你已经见过操作方法选择器的示例。我们有两个名为 `Checkout` 的方法，通过使用 `HttpPost` 特性，我们指明其中一个方法仅用于 HTTP `POST` 请求，如清单 14-12 所示。

*清单 14-12. 使用 HttpPost 特性*

```
...
[HttpPost]
public ViewResult Checkout(Cart cart, ShippingDetails shippingDetails) {
    // 操作方法主体
}

public ViewResult Checkout() {
    // 操作方法主体
}
...
```

操作调用器使用操作方法选择器来消除选择操作时的歧义。在清单 14-12 中，有两个候选方法用于 `Checkout` 操作。调用器会优先考虑带有选择器的方法。在这种情况下，会评估 `HttpPost` 选择器，以判断该请求是否可以被处理。如果可以，则使用此方法；如果不行，则使用*另一个*方法。

有一些内置特性可作为不同类型 HTTP 请求的选择器：`HttpPost` 用于 `POST` 请求，`HttpGet` 用于 `GET` 请求，`HttpPut` 用于 `PUT` 请求，等等。另一个内置特性是 `NonAction`，它向操作调用器指示，某个原本会被视为有效操作方法的方法不应被使用，如清单 14-13 所示。

*清单 14-13. 使用 NonAction 选择器*

```
...
[NonAction]
public ActionResult MyMethod() {
    return View();
}
...
```

清单中的方法将不会被视作操作方法。这对于确保你不会将控制器类的工作方式暴露为操作非常有用。当然，通常这类方法应简单地标记为 `private`，这样就能防止它们被作为操作调用；然而，如果出于某种原因你必须将此类方法标记为 `public`，那么 `[NonAction]` 就很有用了。

### 创建自定义操作方法选择器

操作方法选择器派生自 `ActionMethodSelectorAttribute` 类，该类如清单 14-14 所示。

*清单 14-14. ActionMethodSelectorAttribute 类*

```
namespace System.Web.Mvc {
    using System;
    using System.Reflection;

    [AttributeUsage(AttributeTargets.Method, AllowMultiple = false, Inherited = true)]
    public abstract class ActionMethodSelectorAttribute : Attribute {
        public abstract bool IsValidForRequest(ControllerContext controllerContext,
            MethodInfo methodInfo);
    }
}
```

`ActionMethodSelectorAttribute` 是抽象类，并定义了一个抽象方法：`IsValidForRequest`。该方法的参数是一个 `ControllerContext` 对象（允许你检查请求）和一个 `MethodInfo` 对象（可用于获取关于应用了选择器的方法的信息）。如果该方法能够处理请求，则从 `IsValidForRequest` 返回 `true`，否则返回 `false`。清单 14-15 演示了一个简单的自定义操作方法选择器。

*清单 14-15. 一个自定义操作方法选择器*

```
using System.Reflection;
using System.Web.Mvc;

namespace ActionInvokers.Infrastructure {
    public class LocalAttribute : ActionMethodSelectorAttribute {
        public override bool IsValidForRequest(ControllerContext context,
            MethodInfo methodInfo) {
            return context.HttpContext.Request.IsLocal;
        }
    }
}
```

我们的操作方法选择器仅在请求源自本地机器时，才会从 `IsValidForRequest` 方法返回 `true`。

清单 14-16 展示了如何使用该选择器来区分两个同名的操作方法。

*清单 14-16. 使用自定义操作方法选择器*

```
...
[ActionName("Index")]
public ActionResult FirstMethod() {
    return View((object)"来自 FirstMethod 的消息");
}

[Local]
[ActionName("Index")]
public ActionResult SecondMethod() {
    return View((object)"来自 SecondMethod 的消息");
}
...
```

当此控制器收到对 `Index` 操作的请求时，会评估 `Local` 选择器。如果请求源自本地，则选择器的 `IsValidForRequest` 方法将返回 `true`，并且 `SecondMethod` 将被调用来处理该请求。如果请求源自另一台计算机，则选择器的 `IsValidForRequest` 方法将返回 `false`，操作调用器将转而使用 `FirstMethod`。

请注意，我们并不建议你将操作选择器用作某种安全检查，除非你真的很喜欢调试。要以预期的方式处理用户访问控制，请使用上一章介绍的授权特性。

### 操作方法消歧过程

既然你已经了解了操作方法选择器基类的内部结构，就可以理解操作调用器是如何选择操作方法了。调用器从一份可能的候选方法列表开始，这些方法是符合操作方法条件的控制器方法。然后它会经历以下过程：

-   首先，调用器根据名称丢弃任何方法。只有与目标操作同名或具有合适 `ActionName` 特性的方法才会保留在列表中。
-   其次，调用器丢弃任何其操作方法选择器特性对当前请求返回 `false` 的方法。
-   如果恰好剩下一个带有选择器的操作方法，则使用此方法。如果存在多个带有选择器的方法，则会抛出异常，因为操作调用器无法在可用方法之间进行消歧。
-   如果没有带有选择器的操作方法，则调用器会查看那些没有选择器的方法。如果恰好存在一个这样的方法，则调用此方法。如果存在多个没有选择器的方法，则会抛出异常，因为调用器无法在它们之间做出选择。

### 处理未知操作

如果操作调用器无法找到要调用的操作方法，它会从其 `InvokeAction` 方法返回 `false`。当发生这种情况时，`Controller` 类会调用其 `HandleUnknownAction` 方法。默认情况下，此方法会向客户端返回 `404 – Not Found` 响应。对于大多数应用程序来说，这是控制器能做的最有用的事情，但如果你想要做一些特殊处理，可以选择在控制器类中重写此方法。清单 14-17 提供了一个演示。

*清单 14-17. 重写 HandleUnknownAction 方法*

```
using System.Web.Mvc;
using ActionInvokers.Infrastructure;

namespace ActionInvokers.Controllers {
    public class HomeController : Controller {
        public ActionResult Index() {
            return View();
        }

        protected override void HandleUnknownAction(string actionName) {
            Response.Write(string.Format("你请求了 {0} 操作", actionName));
        }
    }
}
```

在此示例中，我们的控制器有一个 `Index` 操作方法。如果请求了任何其他操作，它会向 `Response` 对象写入一条消息，如图 14-3 所示。

*图 14-3. 处理未知操作的请求*

### 使用操作方法选择器支持 REST 服务



