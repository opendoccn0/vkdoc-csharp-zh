# 排版后的内容

这个类的有趣之处在于`OnAuthorization`方法的实现。传递给该方法的参数是`AuthorizationContext`类的实例，该类派生自`ControllerContext`。`ControllerContext`让我们能够访问一些有用的对象，尤其是`HttpContextBase`，通过它可以访问请求的详细信息。基类`ControllerContext`的属性如表 13-2 所示。不同类型的操作过滤器所使用的所有上下文对象都派生自该类，因此你可以一致地使用这些属性。

**表 13-2. `ControllerContext`属性**

| 名称 | 类型 | 描述 |
|------|------|------|
| `Controller` | `ControllerBase` | 返回此请求的控制器对象 |
| `HttpContext` | `HttpContextBase` | 提供对请求详细信息的访问以及对响应的访问 |
| `IsChildAction` | `bool` | 如果这是子操作，则返回`true`（本章和第 15 章中讨论） |
| `RequestContext` | `RequestContext` | 提供对`HttpContext`和路由数据的访问，这两者都可以通过其他属性获得 |
| `RouteData` | `RouteData` | 返回此请求的路由数据 |

回想一下，当我们在清单 13-6 中想要检查请求是否经过身份验证时，我们是这样做的：

```
... filterContext.HttpContext.Request.IsAuthenticated ...
```

使用上下文对象，我们可以获得做出关于请求的决策所需的所有信息。`AuthorizationContext`定义了另外两个属性，如表 13-3 所示。

**表 13-3. `AuthorizationContext`属性**

| 名称 | 类型 | 描述 |
|------|------|------|
| `ActionDescriptor` | `ActionDescriptor` | 提供操作方法的详细信息 |
| `Result` | `ActionResult` | 操作方法的结果；过滤器可以通过将此属性设置为非空值来取消请求 |

第一个属性`ActionDescriptor`返回`System.Web.Mvc.ActionDescriptor`的一个实例，你可以使用它来获取有关过滤器所应用到的操作的信息。第二个属性`Result`是使过滤器工作的关键。如果你愿意授权对某个操作方法的请求，那么在`OnAuthorization`方法中你什么都不用做。你的沉默被 MVC 框架解释为同意请求应该继续。

但是，如果你将上下文对象的`Result`属性设置为一个`ActionResult`对象，MVC 框架将把它用作整个请求的结果。管道中的其余步骤将不会执行，并且你提供的结果将被执行以生成输出给用户。

在我们的示例中，如果`PerformAuthenticationCheck`返回`false`（表示请求未通过身份验证或用户未获得授权），那么我们将创建一个`HttpUnauthorizedResult`操作结果（`HttpUnauthorizedResult`类和其他操作结果在第 12 章中讨论），然后将其分配给上下文`Result`属性，如下所示：

```
filterContext.Result = new HttpUnauthorizedResult();
```

要使用我们自定义的授权过滤器，我们只需将属性应用于我们想要保护的操作方法，如清单 13-7 所示。

**清单 13-7. 应用自定义授权过滤器**

```
...
[CustomAuth("adam", "steve", "bob")]
public ActionResult Index() {
    return View();
}
...
```

### 使用内置授权过滤器

MVC 框架包含一个非常有用的内置授权过滤器，称为`AuthorizeAttribute`。我们可以使用该类的两个公共属性来指定我们的授权策略，如表 13-4 所示。

**表 13-4. `AuthorizeAttribute`属性**

| 名称 | 类型 | 描述 |
|------|------|------|
| `Users` | `String` | 允许访问该操作方法的用户名逗号分隔列表。 |
| `Roles` | `String` | 角色名称逗号分隔列表。要访问操作方法，用户必须至少属于这些角色之一。 |

清单 13-8 展示了如何使用内置过滤器来保护操作方法。

**清单 13-8. 使用内置授权过滤器**

```
...
[Authorize(Users="adam, steve, bob", Roles="admin")]
public ActionResult Index() { return View(); }
...
```

我们在列表中同时指定了用户和角色。这意味着，除非两个条件都满足，否则不会授予授权：用户名为 `adam`、`steve` 或 `bob`，*并且*该用户拥有 `admin` 角色。此外还有一个隐含条件，即请求必须经过身份验证。如果我们没有指定任何用户或角色，那么任何经过身份验证的用户都可以使用该操作方法。这就是我们在清单 13-2 中实现的效果。

对于大多数应用程序来说，`AuthorizeAttribute` 提供的授权策略已经足够。如果你想实现一些特殊功能，可以从这个类派生。这比直接实现 `IAuthorizationFilter` 接口的风险要小得多，但你仍然应该*非常*仔细地考虑你的策略所带来的影响，并对其进行彻底测试。

`AuthorizeAttribute` 类提供了两个不同的自定义点：

- `AuthorizeCore` 方法，该方法从 `AuthorizeAttribute` 的 `OnAuthorization` 实现中调用，并执行授权检查
- `HandleUnauthorizedRequest` 方法，当授权检查失败时调用

我们在以下各节中提供了使用这两种方法的示例。

> **注意** 你可以重写的第三个方法是 `OnAuthorization`。我们建议你不要这样做，因为该方法的默认实现包含了对使用 `OutputCache` 过滤器缓存的内容进行安全处理的支持，我们将在本章后面介绍这一点。

### 实现自定义授权策略

为了演示如何使用自定义身份验证策略，我们将创建一个自定义的 `AuthorizeAttribute` 子类。该策略将允许任何从服务器桌面直接运行的浏览器访问站点（`Request.IsLocal` 为 `true`）的用户，以及用户名和角色符合常规 `AuthorizeAttribute` 规则的远程访问者。这对于允许服务器管理员绕过站点的登录过程可能很有用。我们可以通过读取 `HttpRequestBase` 类的 `IsLocal` 属性来判断是否属于这种情况。清单 13-9 展示了我们的自定义过滤器。

**清单 13-9. 实现自定义授权过滤器**

```
using System.Web;
using System.Web.Mvc;

namespace MvcFilters.Infrastructure.Filters {
    public class OrAuthorizationAttribute : AuthorizeAttribute {
        protected override bool AuthorizeCore(HttpContextBase httpContext) {
            return httpContext.Request.IsLocal || base.AuthorizeCore(httpContext);
        }
    }
}
```

我们可以像应用标准的 `AuthorizeAttribute` 类一样使用这个过滤器：

```
[OrAuthorization(Users = "adam, steve, bob", Roles = "admin")]
public ActionResult Index() {
    return View();
}
```

现在，那些不在名称列表中且未被授予 `admin` 角色的本地用户将能够使用该操作方法。非本地用户则受默认授权策略的约束。

### 实现自定义授权失败策略

处理授权失败尝试的默认策略是将用户重定向到登录页面。我们并不总是希望这样做。例如，如果我们使用 AJAX，发送重定向可能会导致登录页面出现在用户正在查看的页面中间。幸运的是，我们可以重写 `AuthorizeAttribute` 类的 `HandleUnauthorizedRequest` 方法来创建自定义策略。

清单 13-10 提供了一个演示。

**清单 13-10. 实现自定义授权失败策略**

# MVC 过滤器

```
using System.Web.Mvc;

namespace MvcFilters.Infrastructure.Filters {
    public class AjaxAuthorizeAttribute : AuthorizeAttribute {
        protected override void HandleUnauthorizedRequest(AuthorizationContext context) {
            if (context.HttpContext.Request.IsAjaxRequest()) {
                UrlHelper urlHelper = new UrlHelper(context.RequestContext);
                context.Result = new JsonResult {
                    Data = new {
                        Error = "NotAuthorized",
                        LogOnUrl = urlHelper.Action("LogOn", "Account")
                    },
                    JsonRequestBehavior = JsonRequestBehavior.AllowGet
                };
            } else {
                base.HandleUnauthorizedRequest(context);
            }
        }
    }
}
```

当此过滤器检测到 AJAX 请求时，它会返回包含问题描述和登录页面 URL 的 JSON 数据。常规请求则按照基类中定义的默认策略进行处理。AJAX 客户端必须被编写为能够预期并理解此响应。我们将在第 19 章回到 AJAX 和 JSON 的主题。

## 使用异常过滤器

异常过滤器仅在调用操作方法时抛出未处理的异常时运行。异常可能来自以下位置：

- 另一种过滤器（授权、操作或结果过滤器）
- 操作方法本身
- 执行操作结果时（有关操作结果的详细信息，请参见第 12 章）

## 创建异常过滤器

异常过滤器必须实现 `IExceptionFilter` 接口，如清单 13-11 所示。

*清单 13-11. `IExceptionFilter` 接口*

```csharp
namespace System.Web.Mvc {

public interface IExceptionFilter {

void OnException(ExceptionContext filterContext);

}

}
```

当出现未处理的异常时，会调用 `OnException` 方法。此方法的参数是一个 `ExceptionContext` 对象。此类与授权过滤器的参数类似，因为它派生自 `ControllerContext` 类（以便您可以获取有关请求的信息），并定义了一些额外的特定于过滤器的属性，如表 13-5 所述。

*表 13-5. `ExceptionContext` 属性*

| 名称 | 类型 | 描述 |
| :--- | :--- | :--- |
| `ActionDescriptor` | `ActionDescriptor` | 提供操作方法的详细信息 |
| `Result` | `ActionResult` | 操作方法的结果；过滤器可以通过将此属性设置为非空值来取消请求 |
| `Exception` | `Exception` | 未处理的异常 |
| `ExceptionHandled` | `bool` | 如果另一个过滤器已将异常标记为已处理，则返回 `true` |

抛出的异常可通过 `Exception` 属性获取。异常过滤器可以通过将 `ExceptionHandled` 属性设置为 `true` 来报告它已处理该异常。即使此属性设置为 `true`，应用于操作的所有异常过滤器都会被调用，因此，良好的做法是检查另一个过滤器是否已经处理了该问题，以避免尝试从另一个过滤器已解决的问题中恢复。

> **注意** 如果操作方法的异常过滤器均未将 `ExceptionHandled` 属性设置为 `true`，则 MVC 框架将使用默认的 ASP.NET 异常处理过程。默认情况下，这将显示可怕的黄色死亡屏幕。

`Result` 属性由异常过滤器用于告知 MVC 框架要执行的操作。异常过滤器的两个主要用途是记录异常和向用户显示合适的消息。

清单 13-12 演示了后一种用途，当出现特定类型的未处理异常时，将用户重定向到特定的错误页面。

*清单 13-12. 实现异常过滤器*

```csharp
using System.Web.Mvc;
using System;

namespace MvcFilters.Infrastructure.Filters {

public class MyExceptionAttribute: FilterAttribute, IExceptionFilter {

public void OnException(ExceptionContext filterContext) {

if (!filterContext.ExceptionHandled &&

filterContext.Exception is NullReferenceException) {

filterContext.Result = new RedirectResult("/SpecialErrorPage.html");

filterContext.ExceptionHandled = true;

}

}

}

}
```

此过滤器响应 `NullReferenceException` 实例，并且仅当没有其他异常过滤器指示异常已处理时才会执行。我们将用户重定向到一个特殊的错误页面，这是通过使用字面 URL 完成的。我们可以按如下方式应用此过滤器：

```csharp
...
[MyException]
public ActionResult Index() {
...
```

如果 `Index` 操作方法抛出异常，并且该异常是 `NullReferenceException` 的实例，并且没有其他异常过滤器处理该异常，那么我们的过滤器会将用户重定向到 URL `/SpecialErrorPage.html`。

## 使用内置异常过滤器

`HandleErrorAttribute` 是 `IExceptionFilter` 接口的内置实现，它使得创建异常过滤器更加容易。使用它，您可以使用表 13-6 中描述的属性来指定异常以及视图和布局的名称。

*表 13-6. `HandleErrorAttribute` 属性*

| 名称 | 类型 | 描述 |
| :--- | :--- | :--- |
| `ExceptionType` | `Type` | 此过滤器处理的异常类型。它还将处理从指定值继承的异常类型，但会忽略所有其他类型。默认值为 `System.Exception`，这意味着默认情况下它将处理所有标准异常。 |
| `View` | `string` | 此过滤器渲染的视图模板的名称。如果您未指定值，它将采用默认值 `Error`，因此默认情况下，它会渲染 `/Views/<currentControllerName>/Error.cshtml` 或 `/Views/Shared/Error.cshtml`。 |
| `Master` | `string` | 渲染此过滤器视图时使用的布局名称。如果您未指定值，则视图将使用其默认布局页面。 |

当遇到由 `ExceptionType` 指定的类型的未处理异常时，此过滤器会将 HTTP 结果代码设置为 500（表示服务器错误），并渲染由 `View` 属性指定的视图（使用默认布局或由 `Master` 指定的布局）。清单 13-13 展示了如何使用 `HandleErrorAttribute` 过滤器。

*清单 13-13. 使用 `HandleErrorAttribute` 过滤器*

```csharp
...
[HandleError(ExceptionType=typeof(NullReferenceException), View="SpecialError")]
public ActionResult Index() {
...
```

在此示例中，我们关注 `NullReferenceException` 类型，并希望在遇到该异常时渲染 `SpecialError` 视图。

> **注意** `HandleErrorAttribute`过滤器仅在`Web.config`文件中启用了自定义错误时才有效——例如，通过在`<system.web>`节点内添加`<customErrors mode="On" />`。默认的自定义错误模式是`RemoteOnly`，这意味着在开发期间，`HandleErrorAttribute`不会拦截异常，但是当您部署到生产服务器并从另一台计算机发出请求时，`HandleErrorAttribute`将生效。要查看最终用户将看到的内容，请确保已将自定义错误模式设置为`On`。

![Image 141](img/index-437_1.png)

渲染视图时，`HandleErrorAttribute`过滤器会传递一个`HandleErrorInfo`视图模型对象，这意味着您可以在向用户显示的消息中包含有关异常的详细信息。清单 13-14 显示了一个示例。

*清单 13-14. 显示错误消息时使用视图模型对象*

```html
@Model HandleErrorInfo
@{
ViewBag.Title = "Sorry, there was a problem!";
}
<p>
There was a <b>@Model.Exception.GetType().Name</b>
while rendering <b>@Model.ControllerName</b>'s
<b>@Model.ActionName</b> action.
</p>
<p>
The exception message is: <b><@Model.Exception.Message></b>
</p>
<p>Stack trace:</p>
<pre>@Model.Exception.StackTrace</pre>
```

您可以在图 13-1 中看到此视图的显示效果。

*图 13-1. 使用视图模型对象显示错误消息*

### 使用操作和结果过滤器

操作和结果过滤器是通用过滤器，可用于任何目的。这两种过滤器都遵循一个共同的模式。用于创建这些类型过滤器的内置类`IActionFilter`实现了这两个接口。清单 13-15 显示了此接口。

*清单 13-15. `IActionFilter`接口*

```csharp
namespace System.Web.Mvc {

public interface IActionFilter {

void OnActionExecuting(ActionExecutingContext filterContext);

void OnActionExecuted(ActionExecutedContext filterContext);

}

}
```

此接口定义了两个方法。MVC 框架在调用操作方法*之前*调用`OnActionExecuting`方法。它在调用操作方法*之后*调用`OnActionExecuted`方法。

### 实现`OnActionExecuting`方法

`OnActionExecuting` 方法在调用操作方法之前被调用。你可以利用这个机会检查请求，并选择取消请求、修改请求，或启动某些跨越操作方法调用的活动。该方法的参数是一个 `ActionExecutingContext` 对象，它继承自 `ControllerContext` 类，并定义了与其他上下文对象相同的两个属性，如表 13-7 所述。

**表 13-7. `ActionExecutingContext` 属性**

| 名称 | 类型 | 描述 |
|------|------|-------------|
| `ActionDescriptor` | `ActionDescriptor` | 提供操作方法的详细信息 |
| `Result` | `ActionResult` | 操作方法的结果；过滤器可以通过将此属性设置为非 null 值来取消请求 |

你可以通过将参数的 `Result` 属性设置为某个操作结果来选择性地取消请求，如清单 13-16 所示。

**清单 13-16. 在 `OnActionExecuting` 方法中取消请求**

```csharp
using System.Web.Mvc;

namespace MvcFilters.Infrastructure.Filters {

    public class MyActionFilterAttribute : FilterAttribute, IActionFilter {

        public void OnActionExecuting(ActionExecutingContext filterContext) {

            if (!filterContext.HttpContext.Request.IsSecureConnection) {

                filterContext.Result = new HttpNotFoundResult();

            }

        }

        public void OnActionExecuted(ActionExecutedContext filterContext) {

            // 不执行任何操作

        }

    }

}
```

在此示例中，我们使用 `OnActionExecuting` 方法来检查请求是否通过 SSL 发出。如果不是，则向用户返回 404 – Not Found 响应。

> **注意：** 从清单 13-16 可以看出，你无需实现 `IActionFilter` 接口中定义的两个方法。如果不需要为某个方法添加任何逻辑，则将其留空即可。但请注意不要抛出 `NotImplementedException`，因为如果抛出，异常过滤器将会被执行。

### 实现 `OnActionExecuted` 方法

你也可以使用过滤器来执行某些跨越操作方法执行的任务。作为一个简单示例，清单 13-17 展示了一个测量操作方法执行时间的操作过滤器。

**清单 13-17. 一个更复杂的操作过滤器**

```csharp
using System.Diagnostics;
using System.Web.Mvc;

namespace MvcFilters.Infrastructure.Filters {

    public class ProfileAttribute : FilterAttribute, IActionFilter {

        private Stopwatch timer;

        public void OnActionExecuting(ActionExecutingContext filterContext) {

            timer = Stopwatch.StartNew();

        }

        public void OnActionExecuted(ActionExecutedContext filterContext) {

            timer.Stop();

            if (filterContext.Exception == null) {

                filterContext.HttpContext.Response.Write(

                    string.Format("操作方法耗时: {0}",

                    timer.Elapsed.TotalSeconds));

            }

        }

    }

}
```

在此示例中，我们使用 `OnActionExecuting` 方法来启动一个计时器（使用 `System.Diagnostics` 命名空间中的高分辨率 `Stopwatch` 计时器）。当操作方法完成时，会调用 `OnActionExecuted` 方法。在清单中，我们使用此方法来停止计时器并向响应写入一条消息，报告已用时间。你可以在图 13-2 中看到其效果。

**图 13-2. 使用操作过滤器测量性能**

传递给 `OnActionExecuted` 方法的参数是一个 `ActionExecutedContext` 对象。该类定义了一些额外的属性，如表 13-8 所示。`Exception` 属性返回操作方法抛出的任何异常，而 `ExceptionHandled` 属性指示是否已由其他过滤器处理该异常。

**表 13-8. `ActionExecutedContext` 属性**

| 名称 | 类型 | 描述 |
|------|------|-------------|
| `ActionDescriptor` | `ActionDescriptor` | 提供操作方法的详细信息 |
| `Canceled` | `bool` | 如果操作已被其他过滤器取消，则返回 `true` |

# MVC框架中的结果筛选器

| `Exception` | `Exception` | 返回由其他过滤器或操作方法抛出的异常 |
| --- | --- | --- |
| `ExceptionHandled` | `bool` | 如果异常已被处理，则返回 `true` |
| `Result` | `ActionResult` | 操作方法的结果；过滤器可以通过 |

通过将此属性设置为非空值来取消请求。

如果另一个筛选器自`OnActionExecuting`方法被调用以来已取消请求（通过为`Result`属性设置值），则`Canceled`属性将返回`true`。我们的`OnActionExecuted`方法仍会被调用，但这只是为了让我们能够清理并释放正在使用的任何资源。

### 实现结果筛选器

操作筛选器和结果筛选器有很多共同点。结果筛选器之于操作结果，就如同操作筛选器之于操作方法。结果筛选器实现`IResultFilter`接口，如清单 13-18 所示。

清单 13-18. `IResultFilter`接口

```csharp
namespace System.Web.Mvc {

public interface IResultFilter {

void OnResultExecuting(ResultExecutingContext filterContext);

void OnResultExecuted(ResultExecutedContext filterContext);

}

}
```

在第 12 章中，我们解释了操作方法如何返回操作结果。这使我们能够将操作方法的意图与其执行分离开来。当我们对操作方法应用结果筛选器时，`OnResultExecuting`方法会在操作方法返回操作结果之后、操作结果执行之前被调用。`OnResultExecuted`方法则在操作结果执行之后被调用。

这些方法的参数分别是`ResultExecutingContext`和`ResultExecutedContext`对象，它们与操作筛选器的对应参数非常相似。它们定义了相同的属性，具有相同的效果（见表 13-8）。清单 13-19 展示了一个简单的结果筛选器。

![Image 143](img/index-442_1.png)

清单 13-19. 一个简单的结果筛选器

```csharp
using System.Diagnostics;

using System.Web.Mvc;

namespace MvcFilters.Infrastructure.Filters {

public class ProfileResultAttribute : FilterAttribute, IResultFilter {

private Stopwatch timer;

public void OnResultExecuting(ResultExecutingContext filterContext) {

timer = Stopwatch.StartNew();

}

public void OnResultExecuted(ResultExecutedContext filterContext) {

timer.Stop();

filterContext.HttpContext.Response.Write(

string.Format("Result execution - elapsed time: {0}",

timer.Elapsed.TotalSeconds));

}

}

}
```

此筛选器测量执行结果所花费的时间。让我们将此筛选器附加到一个操作方法上：

```csharp
...

[ProfileResult]

public ActionResult Index() {

return View();

}

...
```

现在，导航到该操作方法，我们会看到如图 13-3 所示的输出。请注意，此筛选器的性能信息出现在页面底部。这是因为我们在操作结果执行之后（即视图渲染之后）才写入消息。

我们之前的筛选器在操作结果执行之前写入响应，这就是消息出现在页面顶部的原因。

*图 13-3. 结果筛选器的输出*

### 使用内置的操作和结果筛选器类

MVC 框架包含一个内置类，可用于创建操作筛选器和结果筛选器。

但与内置的授权和异常筛选器不同，它不提供任何有用的功能。这个名为`ActionFilterAttribute`的类如清单 13-20 所示。

清单 13-20. `ActionFilterAttribute`类

```csharp
public abstract class ActionFilterAttribute : FilterAttribute, IActionFilter, IResultFilter{

public virtual void OnActionExecuting(ActionExecutingContext filterContext) {

}

public virtual void OnActionExecuted(ActionExecutedContext filterContext) {

}

public virtual void OnResultExecuting(ResultExecutingContext filterContext) {

}

public virtual void OnResultExecuted(ResultExecutedContext filterContext) {

}

}

}
```

使用此类的唯一好处是，您无需实现不打算使用的方法。例如，清单 13-21 展示了一个派生自`ActionFilterAttribute`的筛选器，它结合了我们对正在执行的操作方法和操作结果的性能测量。

清单 13-21. 使用`ActionFilterAttribute`类

```csharp
using System.Diagnostics;

using System.Web.Mvc;
```

```csharp
namespace MvcFilters.Infrastructure.Filters {

public class ProfileAllAttribute : ActionFilterAttribute {

private Stopwatch timer;

public override void OnActionExecuting(ActionExecutingContext filterContext) {

timer = Stopwatch.StartNew();

}

public override void OnActionExecuted(ActionExecutedContext filterContext) {

timer.Stop();

filterContext.HttpContext.Response.Write(

string.Format("Action method elapsed time: {0}",

timer.Elapsed.TotalSeconds));

}

![Image 144](img/index-444_1.png)

public override void OnResultExecuting(ResultExecutingContext filterContext) {

timer = Stopwatch.StartNew();

}

public override void OnResultExecuted(ResultExecutedContext filterContext) {

timer.Stop();

filterContext.HttpContext.Response.Write(

string.Format("Action result elapsed time: {0}",

timer.Elapsed.TotalSeconds));

}

}

}
```

`ActionFilterAttribute`类实现了`IActionFilter`和`IResultFilter`接口，这意味着 MVC 框架会将派生类视为两种类型的过滤器，即使并非所有方法都被重写。如果我们将清单 13-21 中的过滤器应用于动作方法，将看到如图 13-4 所示的输出。

*图 13-4 组合动作/结果过滤器的输出*

### 使用其他过滤器功能

前面的示例提供了有效使用过滤器所需的所有信息。除了你已经了解的功能外，还有一些有趣但不太常用的功能。在以下小节中，我们将展示一些高级的 MVC 框架过滤功能。

### 无需特性的过滤

使用过滤器的常规方法是创建和使用特性，正如我们在前面小节中演示的那样。然而，还有一种替代方法可以不使用特性。`Controller`类实现了`IAuthorizationFilter`、`IActionFilter`、`IResultFilter`和`IExceptionFilter`接口。它还提供了你已经见过的每个`On*XXX*`方法（如`OnAuthorization`和`OnException`）的空虚实现。清单 13-22 展示了一个测量自身性能的控制器。

清单 13-22 使用控制器过滤器方法

```csharp
using System.Diagnostics;
using System.Web.Mvc;

namespace MvcFilters.Controllers {

public class SampleController : Controller {

private Stopwatch timer;

public ActionResult Index() {

return View();

}

protected override void OnActionExecuting(ActionExecutingContext filterContext) {

timer = Stopwatch.StartNew();

}

protected override void OnActionExecuted(ActionExecutedContext filterContext) {

timer.Stop();

filterContext.HttpContext.Response.Write(

string.Format("Action method elapsed time: {0}",

timer.Elapsed.TotalSeconds));

}

protected override void OnResultExecuting(ResultExecutingContext filterContext) {

timer = Stopwatch.StartNew();

}

protected override void OnResultExecuted(ResultExecutedContext filterContext) {

timer.Stop();

filterContext.HttpContext.Response.Write(

string.Format("Action result elapsed time: {0}",

timer.Elapsed.TotalSeconds));

}

}

}
```

这种技术在你创建项目中多个控制器派生的基类时最为有用。过滤的要点是将应用程序中所需的代码放在一个可重用的位置，因此在不派生的控制器中使用这些方法意义不大。

在我们的项目中，我们更倾向于使用特性。我们喜欢将控制器逻辑与过滤器逻辑分离。如果你正在寻找一种将过滤器应用于所有控制器的方法，请继续阅读以了解如何使用全局过滤器实现这一点。

## 使用全局过滤器

全局过滤器应用于应用程序中的所有动作方法。我们通过`Global.asax`中的`RegisterGlobalFilters`方法将常规过滤器变为全局过滤器。清单 13-23 展示了如何将我们在清单 13-21 中创建的`ProfileAll`过滤器更改为全局过滤器。

清单 13-23 创建全局过滤器

```csharp
public class MvcApplication : System.Web.HttpApplication {
```

```csharp
public static void RegisterGlobalFilters(GlobalFilterCollection filters) {
    filters.Add(new HandleErrorAttribute());
    filters.Add(new ProfileAllAttribute());
}
```

`RegisterGlobalFilters`方法从`Application_Start`方法中调用，这确保了在 MVC 应用程序启动时注册这些筛选器。当 Visual Studio 创建 MVC 项目时，会为你设置好`RegisterGlobalFilters`方法以及从`Application_Start`的调用。`RegisterGlobalFilters`方法的参数是一个`GlobalFilterCollection`。你可以使用`Add`方法注册全局筛选器，如下所示：

```csharp
filters.Add(new ProfileAllAttribute());
```

请注意，你必须使用完整的类名（`ProfileAllAttribute`）来引用筛选器，而不是使用将筛选器作为特性应用时使用的短名称（`ProfileAll`）。一旦你这样注册了筛选器，它将应用于每个操作方法。

注意 Visual Studio 创建的默认`RegisterGlobalFilters`方法中的第一条语句设置了默认的 MVC 异常处理策略。当出现未处理的异常时，这将呈现`/Views/Shared/Error.cshtml`视图。此异常处理策略在开发模式下默认是禁用的。有关如何启用它的说明，请参阅本章后面的“创建异常筛选器”一节。

为全局筛选器指定属性值的格式与常规类相同，如清单 13-24 所示。

清单 13-24. 创建需要属性的全局筛选器

```csharp
public static void RegisterGlobalFilters(GlobalFilterCollection filters) {
    filters.Add(new HandleErrorAttribute());
    filters.Add(new ProfileAllAttribute());
    filters.Add(new HandleErrorAttribute() {
        ExceptionType = typeof(NullReferenceException),
        View = "SpecialError"
    });
}
```

## 排序筛选器执行

我们已经解释过，筛选器是按类型执行的。顺序是授权筛选器、操作筛选器，然后是结果筛选器。如果在任何阶段出现未处理的异常，框架都会执行你的异常筛选器。然而，在每个类型类别中，你可以控制各个筛选器的使用顺序。

清单 13-25 展示了一个简单的操作筛选器，我们将用它来演示排序筛选器执行。

清单 13-25. 一个简单的操作筛选器

```csharp
using System;
using System.Web.Mvc;

namespace MvcFilters.Infrastructure.Filters {
    [AttributeUsage(AttributeTargets.Method | AttributeTargets.Class, AllowMultiple=true)]
    public class SimpleMessageAttribute : FilterAttribute, IActionFilter {
        public string Message { get; set; }

        public void OnActionExecuting(ActionExecutingContext filterContext) {
            filterContext.HttpContext.Response.Write(
                string.Format("[Before Action: {0}]", Message));
        }

        public void OnActionExecuted(ActionExecutedContext filterContext) {
            filterContext.HttpContext.Response.Write(
                string.Format("[After Action: {0}]", Message));
        }
    }
}
```

当调用`On*XXX*`方法时，此筛选器会向响应写入一条消息。我们可以使用`Message`参数指定消息的一部分。我们可以将多个此筛选器的实例应用于一个操作方法，如清单 13-26 所示（注意，在`AttributeUsage`特性中，我们将`AllowMultiple`属性设置为`true`）。

![Image 145](img/index-448_1.png)

清单 13-26. 将多个筛选器应用于一个操作

```csharp
...
[SimpleMessage(Message="A")]
[SimpleMessage(Message="B")]
public ActionResult Index() {
    Response.Write("Action method is running");
    return View();
}
...
```

我们创建了两个具有不同消息的筛选器：第一个的消息是 A，另一个的消息是 B。我们本可以使用两个不同的筛选器，但这种方法使我们能够创建一个更简单的示例。当你运行应用程序并导航到调用该操作方法的 URL 时，你将看到如图 13-5 所示的输出。

图 13-5. 同一操作方法上的多个筛选器

## 过滤器执行顺序

当我们运行这个示例时，MVC 框架在 B 过滤器之前执行了 A 过滤器，但顺序也可能反过来。MVC 框架不保证任何特定的执行顺序。大多数情况下，顺序无关紧要。当顺序确实重要时，可以使用`Order`属性，如清单 13-27 所示。

*清单 13-27. 在过滤器中使用 Order 属性*

```
...
[SimpleMessage(Message="A", Order=2)]
[SimpleMessage(Message="B", Order=1)]
public ActionResult Index() {
    Response.Write("Action method is running");
    return View();
}
...
```

`Order`参数接受一个`int`值，MVC 框架按升序执行过滤器。在清单中，我们为 B 过滤器赋予了最低的值，因此框架首先执行它，如图 13-6 所示。

![Image 146](img/index-449_1.png)

*图 13-6. 指定过滤器执行顺序*

> **注意** 请注意，`OnActionExecuting`方法按我们指定的顺序执行，但`OnActionExecuted`方法按相反顺序执行。MVC 框架在执行动作方法之前构建一个过滤器堆栈，然后在之后展开该堆栈。这种展开行为无法更改。

如果我们不为`Order`属性指定值，它会被赋予默认值`-1`。这意味着如果你混合使用过滤器，使得一些有`Order`值而另一些没有，那么没有这些值的过滤器将首先执行，因为它们具有最低的`Order`值。

如果多个相同类型（例如，动作过滤器）的过滤器具有相同的`Order`值（例如`1`），则 MVC 框架根据过滤器应用的位置确定执行顺序。全局过滤器首先执行，然后是应用于控制器类的过滤器，最后是应用于动作方法的过滤器。

> **注意** 另外两个类别是`First`和`Last`。`First`类别中的过滤器在所有其他过滤器之前执行，`Last`类别中的过滤器在所有其他过滤器之后执行。

作为演示，我们在`Global.asax`中创建了一个全局过滤器，如清单 13-28 所示。

*清单 13-28. 定义具有 Order 值的全局过滤器*

```
public static void RegisterGlobalFilters(GlobalFilterCollection filters) {
    filters.Add(new HandleErrorAttribute());
    filters.Add(new SimpleMessageAttribute() { Message = "Global", Order = 1 });
}
```

我们使用标准的属性初始化语法为`Order`指定一个值。我们还在控制器类和动作方法上定义了过滤器，如清单 13-29 所示。这三个过滤器都具有相同的`Order`值。

![Image 147](img/index-450_1.png)

*清单 13-29. 在控制器和动作级别定义有序过滤器*

```
...
[SimpleMessage(Message="Controller", Order=1)]
public class ExampleController : Controller {
    [SimpleMessage(Message="Action", Order=1)]
    public ActionResult Index() {
        Response.Write("Action method is running");
        return View();
    }
}
...
```

当你运行应用程序并导航到该动作方法时，你会看到如图 13-7 所示的输出。

*图 13-7. 过滤器执行顺序*

> **注意** 对于异常过滤器，执行顺序是相反的。如果异常过滤器以相同的`Order`值应用于控制器和动作方法，则动作方法上的过滤器将首先执行。具有相同`Order`值的全局异常过滤器最后执行。

### 使用内置过滤器

MVC 框架提供了一些内置过滤器，可以直接在应用程序中使用，如表 13-9 所示。

*表 13-9. 内置过滤器*

| **过滤器** | **描述** |
| --- | --- |
| `RequireHttps` | 强制对动作使用 HTTPS 协议 |
| `OutputCache` | 缓存动作方法的输出 |
| `ValidateInput` 和 `ValidationAntiForgeryToken` | 与安全相关的授权过滤器 |
| `AsyncTimeout` | 用于异步控制器 |
| `NoAsyncTimeout` | 用于异步控制器 |
| `ChildActionOnlyAttribute` | 一个授权过滤器，支持`Html.Action`和`Html.RenderAction`辅助方法 |