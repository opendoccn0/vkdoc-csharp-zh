# 身份验证筛选器

身份验证筛选器是 MVC 5 中的新增功能，它提供了一种细粒度控制方式，用于管理应用程序中控制器和操作的用户身份验证方式。

身份验证筛选器的生命周期相对复杂。它们会在任何其他筛选器之前运行，这让你可以定义一个身份验证策略，该策略将在使用任何其他类型的筛选器之前应用。身份验证筛选器还可以与授权筛选器结合使用，为不符合授权策略的请求提供身份验证质询。身份验证筛选器也会在操作方法执行之后、`ActionResult` 处理之前运行。我将解释这一切是如何工作的，并在此过程中提供一些示例。

## 理解 `IAuthenticationFilter` 接口

身份验证筛选器实现了 `IAuthenticationFilter` 接口，如清单 18-13 所示。

**清单 18-13**。`IAuthenticationFilter` 接口

```
namespace System.Web.Mvc.Filters {

public interface IAuthenticationFilter {
        void OnAuthentication(AuthenticationContext context);
        void OnAuthenticationChallenge(AuthenticationChallengeContext context);
    }
}
```

每当请求未通过操作方法的身份验证或授权策略时，MVC 框架就会调用 `OnAuthenticationChallenge` 方法。`OnAuthenticationChallenge` 方法接收一个 `AuthenticationChallengeContext` 对象，该对象派生自我在第 17 章中描述的 `ControllerContext` 类，并定义了表 18-4 中所示的附加属性。

表 18-4。`AuthenticationChallengeContext` 类定义的属性

| 名称 | 描述 |
| --- | --- |
| `ActionDescriptor` | 返回一个 `ActionDescriptor`，描述应用了该筛选器的操作方法 |
| `Result` | 设置一个 `ActionResult`，表示身份验证质询的结果 |

最重要的属性是 `Result`，因为它允许身份验证筛选器向 MVC 框架传递一个 `ActionResult`，这个过程称为*短路*，我稍后会描述。解释身份验证筛选器工作原理的最佳方式是通过一个示例。在我看来，身份验证筛选器最有趣的方面是，它们允许单个控制器定义以不同方式进行身份验证的操作方法，因此我的第一步是添加一个模拟 Google 登录的新控制器。在清单 18-14 中，你可以看到 `GoogleAccountController` 的定义。

**清单 18-14**。`GoogleAccountController.cs` 文件的内容

```
using System.Web.Mvc;
using System.Web.Security;

namespace Filters.Controllers {
    public class GoogleAccountController : Controller {

public ActionResult Login() {
            return View();
        }

[HttpPost]
        public ActionResult Login(string username, string password, string returnUrl) {
            if (username.EndsWith("@google.com") && password == "secret") {
                FormsAuthentication.SetAuthCookie(username, false);
                return Redirect(returnUrl ?? Url.Action("Index", "Home"));
            } else {
                ModelState.AddModelError("", "用户名或密码不正确");
                return View();
            }
        }
    }
}
```

我不想实现真正的 Google 登录，因为这意味着要深入探讨第三方身份验证这个本身就很复杂的主题。相反，我创建了一个糟糕的 hack，只要提供密码 `secret`，它就会对任何以 `@google.com` 结尾的用户名进行身份验证。

目前，我的 Google 身份验证控制器尚未连接到应用程序，这正是身份验证筛选器发挥作用的地方。我在 `Infrastructure` 文件夹中创建了一个名为 `GoogleAuthAttribute.cs` 的新类文件，如清单 18-15 所示。`FilterAttribute` 类（我的 `GoogleAuth` 筛选器派生自该类）是所有筛选器类的基类。

**清单 18-15**。`GoogleAuthAttribute.cs` 文件的内容

```
using System;
using System.Web.Mvc;
using System.Web.Mvc.Filters;
using System.Web.Routing;

namespace Filters.Infrastructure {

public class GoogleAuthAttribute : FilterAttribute, IAuthenticationFilter {

public void OnAuthentication(AuthenticationContext context) {
            // 未实现
        }

public void OnAuthenticationChallenge(AuthenticationChallengeContext context) {
            if (context.Result == null) {
                context.Result = new RedirectToRouteResult(new RouteValueDictionary {
                    {"controller", "GoogleAccount"},
                    {"action",  "Login"},
                    {"returnUrl", context.HttpContext.Request.RawUrl}
                });
            }
        }
    }
}
```

我的 `OnAuthenticationChallenge` 方法实现会检查 `AuthenticationChallengeContext` 参数的 `Result` 属性是否已设置。这使我能够避免在筛选器于操作方法执行后运行时向用户发起质询。现在不必担心这个。我将在本章后面的*处理最终质询请求*部分解释为什么这很重要。

本节的重点是，我使用 `OnAuthenticationChallenge` 方法通过 `RedirectToRouteResult` 将用户的浏览器重定向到我的 `GoogleAccount` 控制器，从而向用户发起凭据质询。身份验证筛选器可以使用我在第 17 章中描述的所有 `ActionResult` 类型，但用于创建这些类型的 `Controller` 便捷方法不可用，这就是为什么我必须使用 `RouteValueDictionary` 对象来指定段值，以便能够生成指向质询操作方法的路由。

## 实现身份验证检查

我的身份验证筛选器已准备好向用户发起虚假 Google 凭据的质询，现在我可以连接其余的行为了。控制器将在运行任何其他类型的筛选器之前调用 `OnAuthentication` 方法，从而提供执行广泛身份验证检查的机会。你不必实现 `OnAuthentication` 方法，但我将这样做，以便检查我处理的是否是 Google 帐户。

`OnAuthentication` 方法接收一个 `AuthenticationContext` 对象，该对象与 `AuthenticationChallengeContext` 类一样，派生自 `ControllerContext`，并提供对我第 17 章中描述的所有信息的访问。`AuthenticationContext` 类还定义了表 18-5 中所示的属性。

表 18-5。`AuthenticationContext` 类定义的属性

| 名称 | 描述 |
| --- | --- |
| `ActionDescriptor` | 返回一个 `ActionDescriptor`，描述应用了该筛选器的操作方法 |
| `Principal` | 返回一个 `IPrincipal` 实现，用于标识当前用户（如果他们已经过身份验证）。 |
| `Result` | 设置一个 `ActionResult`，表示身份验证检查的结果 |

如果 `OnAuthentication` 为上下文对象的 `Result` 属性设置了一个值，那么 MVC 框架将调用 `OnAuthenticationChallenge` 方法。如果 `OnAuthenticationChallenge` 方法没有为其上下文对象的 `Result` 属性设置值，则将执行来自 `OnAuthentication` 方法的那个值。



我使用`OnAuthentication`方法创建一个向用户报告身份验证错误的结果，然后可以通过`OnAuthenticationChallenge`方法覆盖该结果，改为提示用户提供凭据。这确保用户能看到有意义的响应，即使无法发出质询（尽管我必须承认，我尚未遇到这种情况）。在清单 18-16 中，您可以看到我如何实现`OnAuthentication`方法，使其检查请求是否已通过任何 Google 凭据进行身份验证。

***清单 18-16***. 在`GoogleAuthAttribute.cs`文件中实现`OnAuthentication`方法

```
using System;
using System.Security.Principal;
using System.Web.Mvc;
using System.Web.Mvc.Filters;
using System.Web.Routing;

namespace Filters.Infrastructure {

public class GoogleAuthAttribute : FilterAttribute, IAuthenticationFilter {

public void OnAuthentication(AuthenticationContext context) {
            IIdentity ident = context.Principal.Identity;
            if (!ident.IsAuthenticated || !ident.Name.EndsWith("@google.com")) {
                context.Result = new HttpUnauthorizedResult();
            }
        }

public void OnAuthenticationChallenge(AuthenticationChallengeContext context) {
            if (context.Result == null || context.Result is HttpUnauthorizedResult) {
                context.Result = new RedirectToRouteResult(new RouteValueDictionary {
                    {"controller", "GoogleAccount"},
                    {"action",  "Login"},
                    {"returnUrl", context.HttpContext.Request.RawUrl}
                });
            }
        }
    }
}
```

我的`OnAuthentication`方法实现会检查请求是否已使用以`@google.com`结尾的用户名进行身份验证。如果请求未通过身份验证，或使用了不同类型的凭据进行身份验证，则将`AuthenticationContext`对象的`Result`属性设置为新的`HttpUnauthorizedResult`。

`HttpUnauthorizedResult`被设置为传递给`OnAuthenticationChallenge`方法的`AuthenticationChallengeContext`对象的`Result`值。您可以看到，我更新了该方法，以便在此情况下向用户发出质询，从而协调过滤器中两个方法的操作。下一步是将过滤器应用于控制器，您可以在清单 18-17 中看到这一点。

***清单 18-17***. 在`HomeController.cs`文件中应用身份验证过滤器

```
using System.Web.Mvc;
using Filters.Infrastructure;

namespace Filters.Controllers {
    public class HomeController : Controller {

[Authorize(Users = "admin")]
        public string Index() {
            return "This is the Index action on the Home controller";
        }

[GoogleAuth]
        public string List() {
            return "This is the List action on the Home controller";
        }
    }
}
```

我定义了一个名为`List`的新操作方法，并用`GoogleAuth`过滤器对其进行了修饰。结果是，对`Index`方法的访问通过内置的表单身份验证支持得到保护，而对`List`操作方法的访问则通过我自定义的假 Google 身份验证系统得到保护。

您可以通过启动应用程序来查看效果。默认情况下，浏览器会定位到`Index`操作方法，这将触发标准身份验证，并要求您使用我在`Web.config`文件中定义的用户名之一登录。如果您随后请求`/Home/List` URL，则您现有的凭据将被拒绝，并且您必须使用 Google 用户名进行身份验证。

## 结合身份验证和授权过滤器

您可以在同一操作方法上结合使用身份验证和授权过滤器，以缩小安全策略的范围。MVC 框架将调用身份验证过滤器的`OnAuthentication`方法，就像前面的示例一样，如果请求通过了身份验证检查，则继续运行授权过滤器。如果请求未通过授权过滤器，则将调用身份验证过滤器的`OnAuthenticationChallenge`方法，以便您可以向用户质询所需的凭据。在清单 18-18 中，您可以看到我如何结合使用`GoogleAuth`和`Authorize`过滤器来限制对`Home`控制器中`List`操作的访问。

***清单 18-18***. 在`HomeController.cs`文件中结合身份验证和授权过滤器

```
using System.Web.Mvc;
using Filters.Infrastructure;

namespace Filters.Controllers {
    public class HomeController : Controller {

[Authorize(Users = "admin")]
        public string Index() {
            return "This is the Index action on the Home controller";
        }

[GoogleAuth]
        [Authorize(Users = "bob@google.com")]
        public string List() {
            return "This is the List action on the Home controller";
        }
    }
}
```

`Authorize`过滤器将访问限制为`bob@google.com`帐户。如果操作方法被另一个 Google 帐户定位，则身份验证过滤器的`OnAuthenticationChallenge`方法将接收到一个`AuthenticationChallengeContext`对象，其`Result`属性设置为`HttpUnauthorizedResult`类的实例（这就是我在`OnAuthentication`方法中使用相同类的原因）。

`Home`控制器中的过滤器将对`Index`方法的访问限制为通过`AccountController`进行身份验证的用户`admin`，并将对`List`方法的访问限制为通过`GoogleAccount`控制器进行身份验证的用户`bob@google.com`。

## 处理最终质询请求

MVC 框架在操作方法执行之后、`ActionResult`返回和执行之前，最后一次调用`OnAuthenticationChallenge`方法。这为身份验证过滤器提供了响应操作已完成或甚至更改结果的机会（这也是结果过滤器可以实现的功能，我将在本章后面介绍）。

正是出于这个原因，我在`OnAuthenticationChallenge`方法中检查`AuthenticationChallengeContext`对象的`Result`属性。如果我不这样做，最终会再次向用户质询凭据，考虑到此时操作方法已经执行完毕，这几乎毫无意义。

我发现响应这最后一次方法调用的唯一原因是清除请求的身份验证，这在某些重要的操作方法需要临时提升凭据，并且您希望每次执行该操作时都重新输入这些凭据时非常有用。在清单 18-19 中，您可以看到我如何实现此功能。

***清单 18-19***. 在`GoogleAuthAttribute.cs`文件中处理最终质询调用

```
using System;
using System.Security.Principal;
using System.Web.Mvc;
using System.Web.Mvc.Filters;
using System.Web.Routing;
using System.Web.Security;

namespace Filters.Infrastructure {

public class GoogleAuthAttribute : FilterAttribute, IAuthenticationFilter {

public void OnAuthentication(AuthenticationContext context) {
            IIdentity ident = context.Principal.Identity;
            if (!ident.IsAuthenticated || !ident.Name.EndsWith("@google.com")) {
                context.Result = new HttpUnauthorizedResult();
            }
        }
```



```csharp
public void OnAuthenticationChallenge(AuthenticationChallengeContext context) {
    if (context.Result == null || context.Result is HttpUnauthorizedResult) {
        context.Result = new RedirectToRouteResult(new RouteValueDictionary {
            {"controller", "GoogleAccount"},
            {"action",  "Login"},
            {"returnUrl", context.HttpContext.Request.RawUrl}
        });
    } else {
        FormsAuthentication.SignOut();
    }
}
```

启动应用程序并请求 `Home/List` URL，即可看到效果。系统会提示你提供凭据，如果你以 bob@google.com 身份通过身份验证，就能执行该操作方法。但如果你重新加载浏览器（即再次访问 `List` 方法），系统会再次提示你输入凭据。

## 使用异常筛选器

异常筛选器仅在调用操作方法时引发未处理的异常时才会运行。异常可能来自以下位置：

- 其他类型的筛选器（授权、操作或结果筛选器）
- 操作方法本身
- 执行操作结果时（有关操作结果的详细信息，请参阅第 17 章）

### 创建异常筛选器

异常筛选器实现 `IExceptionFilter` 接口，如清单 18-20 所示。

**清单 18-20.** `IExceptionFilter` 接口

```csharp
namespace System.Web.Mvc {

public interface IExceptionFilter {
        void OnException(ExceptionContext filterContext);
    }
}
```

当出现未处理的异常时，会调用 `OnException` 方法。该方法的参数是一个 `ExceptionContext` 对象，它派生自 `ControllerContext`，并提供了许多有用的属性，可用于获取请求的相关信息，如表 18-6 所示。

**表 18-6.** 有用的 `ControllerContext` 属性

| 名称 | 类型 | 描述 |
| --- | --- | --- |
| `Controller` | `ControllerBase` | 返回此请求的控制器对象 |
| `HttpContext` | `HttpContextBase` | 提供对请求详细信息的访问以及对响应的访问 |
| `IsChildAction` | `bool` | 如果是子操作，则返回 `true`（请参阅第 20 章） |
| `RequestContext` | `RequestContext` | 提供对 `HttpContext` 和路由数据的访问，这两者均可通过其他属性获取 |
| `RouteData` | `RouteData` | 返回此请求的路由数据 |

除了从 `ControllerContext` 类继承的属性外，`ExceptionContext` 类还定义了一些在处理异常时非常有用的附加属性，如表 18-7 所示。

**表 18-7.** 附加的 `ExceptionContext` 属性

| 名称 | 类型 | 描述 |
| --- | --- | --- |
| `ActionDescriptor` | `ActionDescriptor` | 提供操作方法的详细信息 |
| `Result` | `ActionResult` | 操作方法的结果；筛选器可以通过将此属性设置为非 null 值来取消请求 |
| `Exception` | `Exception` | 未处理的异常 |
| `ExceptionHandled` | `bool` | 如果另一个筛选器已将异常标记为已处理，则返回 `true` |

抛出的异常可通过 `Exception` 属性获取。异常筛选器可以通过将 `ExceptionHandled` 属性设置为 `true` 来报告它已处理该异常。即使此属性设置为 `true`，应用于操作的所有异常筛选器仍会被调用，因此，最佳实践是检查另一个筛选器是否已处理该问题，以避免尝试从另一个筛选器已解决的问题中恢复。

> **注意：** 如果操作方法的异常筛选器均未将 `ExceptionHandled` 属性设置为 `true`，则 MVC 框架将使用默认的 ASP.NET 异常处理过程，该过程会显示令人恐惧的“黄色死亡屏幕”。

异常筛选器使用 `Result` 属性来告知 MVC 框架要执行的操作。异常筛选器的两个主要用途是记录异常和向用户显示消息。为了演示这一切如何协同工作，我在 `Infrastructure` 文件夹中创建了一个名为 `RangeExceptionAttribute.cs` 的新类文件。该文件的内容如清单 18-21 所示。

**清单 18-21.** `RangeExceptionAttribute.cs` 文件的内容

```csharp
using System;
using System.Web.Mvc;

namespace Filters.Infrastructure {
    public class RangeExceptionAttribute : FilterAttribute , IExceptionFilter {

public void OnException(ExceptionContext filterContext) {
            if (!filterContext.ExceptionHandled &&
                filterContext.Exception is ArgumentOutOfRangeException) {
                    filterContext.Result
                        = new RedirectResult("∼/Content/RangeErrorPage.html");
                    filterContext.ExceptionHandled = true;
            }
        }
    }
}
```

此异常筛选器通过将用户的浏览器重定向到 `Content` 文件夹中名为 `RangeErrorPage.html` 的文件来处理 `ArgumentOutOfRangeException` 实例。请注意，除了实现 `IExceptionFilter` 接口之外，我还让 `RangeExceptionAttribute` 类派生自 `FilterAttribute` 类。为了使 .NET 属性类被视为 MVC 筛选器，该类必须实现 `IMvcFilter` 接口。你可以直接实现该接口，但创建筛选器的最简单方法是让你的类派生自 `FilterAttribute`，该类实现了所需的接口并提供了一些有用的基本功能，例如处理筛选器处理的默认顺序（我将在本章后面介绍）。

### 应用异常筛选器

在测试异常筛选器之前，我需要做一些准备工作。首先，我需要在示例项目中创建一个 `Content` 文件夹，并在其中创建 `RangeErrorPage.html` 文件。当异常被处理时，我会将用户引导至该文件，你可以在清单 18-22 中看到该文件的内容。

**清单 18-22.** `RangeErrorPage.html` 文件的内容

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <title>范围错误</title>
</head>
<body>
    <h2>抱歉</h2>
    <span>其中一个参数超出了预期范围。</span>
</body>
</html>
```

接下来，我需要向 `Home` 控制器添加一个操作方法，该方法将抛出我想要演示的异常。你可以在清单 18-23 中看到添加的内容。

**清单 18-23.** 在 `HomeController.cs` 文件中添加新操作

```csharp
using System;
using System.Web.Mvc;
using Filters.Infrastructure;

namespace Filters.Controllers {
    public class HomeController : Controller {

[Authorize(Users = "admin")]
        public string Index() {
            return "这是 Home 控制器上的 Index 操作";
        }

[GoogleAuth]
        [Authorize(Users = "bob@google.com")]
        public string List() {
            return "这是 Home 控制器上的 List 操作";
        }

public string RangeTest(int id) {
            if (id > 100) {
                return String.Format("id 值为: {0}", id);
            } else {
                throw new ArgumentOutOfRangeException("id", id, "");
            }
        }
    }
}
```



启动应用程序并导航至 `/Home/RangeTest/50` URL，即可看到默认的异常处理行为。Visual Studio 为 MVC 项目创建的默认路由包含一个名为 `id` 的段变量，对于此 URL，该变量将被设置为 `50`，从而触发如图 Figure 18-3 所示的响应。（有关路由和 URL 段的详细信息，请参阅第 15 章和第 16 章。）

![9781430265290_Fig18-03.jpg](img/9781430265290_Fig18-03.jpg)

Figure 18-3. 默认的异常处理响应

![image](img/sq.jpg) **注意** Visual Studio 会检测到异常并中断调试器，以便你控制应用程序的执行。按 `F5` 或单击“继续”按钮可继续执行应用程序并查看默认的异常处理行为。

我可以将异常过滤器应用于控制器或单个操作，如清单 18-24 所示。

***清单 18-24***. 在 `HomeController.cs` 文件中应用过滤器

```
...
[RangeException]
public string RangeTest(int id) {
    if (id > 100) {
        return String.Format("The id value is: {0}", id);
    } else {
        throw new ArgumentOutOfRangeException("id");
    }
}
...
```

重新启动应用程序并再次导航至 `/Home/RangeTest/50` URL，即可看到效果，如图 Figure 18-4 所示。

![9781430265290_Fig18-04.jpg](img/9781430265290_Fig18-04.jpg)

Figure 18-4. 应用异常过滤器的效果

## 使用视图响应异常

根据你处理的异常类型，显示静态内容页面可能是最简单、最安全的做法。这样做出错的几率很小，也不太可能引发额外问题。然而，虽然可以确保用户看到消息，但这种方法对用户来说并非特别有用，用户只会收到一条通用警告，然后被退出应用程序。

另一种方法是使用视图来显示问题的详细信息，并向用户提供一些上下文信息和可遵循的选项来解决问题。为了演示这一点，我对 `RangeExceptionAttribute` 类进行了一些修改，如清单 18-25 所示。

***清单 18-25***. 在 `RangeExceptionAttribute.cs` 文件中从异常过滤器返回视图

```
using System;
using System.Web.Mvc;

namespace Filters.Infrastructure {
    public class RangeExceptionAttribute : FilterAttribute, IExceptionFilter {

public void OnException(ExceptionContext filterContext) {

if (!filterContext.ExceptionHandled &&
                    filterContext.Exception is ArgumentOutOfRangeException) {

int val = (int)(((ArgumentOutOfRangeException)
                    filterContext.Exception).ActualValue);
                filterContext.Result = new ViewResult {
                    ViewName = "RangeError",
                    ViewData = new ViewDataDictionary<int>(val)};
                    filterContext.ExceptionHandled = true;
            }
        }
    }
}
```

我创建了一个 `ViewResult` 对象，并设置了 `ViewName` 和 `ViewData` 属性的值，以指定视图的名称和将传递给它的模型对象。这段代码比较混乱，因为我直接操作 `ViewResult` 对象，而不是依赖操作方法中使用的 `Controller` 类定义的 `View` 方法。我不打算深入讲解这段代码，因为我会在第 20 章深入介绍视图，并且下一节中描述的内置异常过滤器可以更优雅地实现相同的效果。我只是想让你了解幕后工作的原理。

`ViewResult` 对象指定了一个名为 `RangeError` 的视图，并将导致异常的参数的 `int` 值作为视图模型对象传递。

为了显示错误的详细信息，我在 Visual Studio 项目中创建了 `Views/Shared` 文件夹，并在其中创建了 `RangeError.cshtml` 文件，其内容如清单 18-26 所示。

***清单 18-26***. `RangeError.cshtml` 视图文件的内容

```
@model int

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Range Error</title>
</head>
<body>
    <h2>Sorry</h2>
    <span>The value @Model was out of the expected range.</span>
    <div>
        @Html.ActionLink("Change value and try again", "Index")
    </div>
</body>
</html>
```

该视图文件使用标准的 HTML 和 Razor 标签向用户呈现（稍微）更有用的消息。示例应用程序的功能非常有限，因此我无法指导用户执行任何有用的操作来解决问题。但我使用了 `ActionLink` 辅助方法创建了一个指向另一个操作方法的链接，只是为了演示你可以使用完整的视图功能集。重新启动应用程序并导航至 `/Home/RangeTest/50` URL，即可看到结果，如图 Figure 18-5 所示。

![9781430265290_Fig18-05.jpg](img/9781430265290_Fig18-05.jpg)

Figure 18-5. 使用视图显示来自异常过滤器的错误消息

## 避免错误的异常陷阱

使用视图显示错误的好处在于，你可以使用布局使错误消息与应用程序的其余部分保持一致，并生成动态内容来帮助用户理解出了什么问题以及他们可以采取什么措施。

缺点是必须彻底测试视图，以确保不会仅仅生成另一个异常。我经常看到这种情况，测试的重点是应用程序的主要功能，而没有充分覆盖可能出现的不同错误情况。作为一个简单的演示，我在 `RangeError.cshtml` 视图中添加了一个会抛出异常的 Razor 代码块，如清单 18-27 所示。

***清单 18-27***. 在 `RangeError.cshtml` 文件中添加会抛出异常的代码

```
@model int

@{
    var count = 0;
    var number = Model / count;
}

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Range Error</title>
</head>
<body>
    <h2>Sorry</h2>
    <span>The value @Model was out of the expected range.</span>
    <div>
        @Html.ActionLink("Change value and try again", "Index")
    </div>
</body>
</html>
```

当视图被渲染时，代码将生成一个 `DivideByZeroException`。如果你启动应用程序并再次导航至 `/Home/RangeTest/50` URL，你将看到在尝试渲染视图时抛出的异常，而不是控制器抛出的异常，如图 Figure 18-6 所示。

![9781430265290_Fig18-06.jpg](img/9781430265290_Fig18-06.jpg)

Figure 18-6. 渲染视图时抛出的异常

这不是一个现实的场景，但它演示了视图出现问题时会发生什么。用户会看到一个令人困惑的错误，该错误与他们遇到的应用程序问题无关。当使用依赖于视图的异常过滤器时，请务必彻底测试该视图。

## 使用内置异常过滤器



### 我向你展示了如何创建异常筛选器，因为我认为理解 MVC 框架背后的运作机制是件好事。但在实际项目中，你通常不需要自己创建筛选器，因为微软在 MVC 框架中内置了 `HandleErrorAttribute`，它是 `IExceptionFilter` 接口的一个内置实现。借助它，你可以使用表 18-8 中描述的属性来指定异常类型、视图名称和布局。

表 18-8. `HandleErrorAttribute` 属性

| 名称 | 类型 | 描述 |
| --- | --- | --- |
| `ExceptionType` | `Type` | 此筛选器处理的异常类型。它也会处理从指定值继承的异常类型，但会忽略所有其他类型。默认值为 `System.Exception`，这意味着默认情况下它将处理所有标准异常。 |
| `View` | `string` | 此筛选器渲染的视图模板名称。如果你未指定值，它将采用默认值 `Error`，因此默认情况下，它会渲染 `/Views/<currentControllerName>/Error.cshtml` 或 `/Views/Shared/Error.cshtml`。 |
| `Master` | `string` | 渲染此筛选器视图时使用的布局名称。如果你未指定值，视图将使用其默认布局页。 |

当遇到 `ExceptionType` 指定的未处理异常时，此筛选器将渲染由 `View` 属性指定的视图（使用默认布局或由 `Master` 属性指定的布局）。

## 准备使用内置异常筛选器

`HandleErrorAttribute` 筛选器仅在 `Web.config` 文件中启用了自定义错误时才起作用，这通过在 `<system.web>` 节点内添加 `customErrors` 属性来实现，如清单 18-28 所示。

**清单 18-28**. 在 `Web.config` 文件中启用自定义错误

```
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
  <customErrors mode="On" defaultRedirect="/Content/RangeErrorPage.html"/>
</system.web>
...
```

`mode` 属性的默认值是 `RemoteOnly`，这意味着来自本地机器的连接将始终收到标准的黄色错误页面，这是一个问题，因为 IIS Express 只允许本地连接。通过将 `mode` 属性设置为 `On`，我指定了无论连接来自何处，都应始终应用我的错误处理策略。`defaultRedirect` 属性指定了一个默认内容页面，当所有其他方法都失败时将显示该页面。

## 应用内置异常筛选器

你可以在清单 18-29 中看到我如何将 `HandleError` 筛选器应用于 `Home` 控制器。

**清单 18-29**. 在 `HomeController.cs` 文件中使用 `HandleErrorAttribute` 筛选器

```
...
[HandleError(ExceptionType = typeof(ArgumentOutOfRangeException),     View = "RangeError")]
public string RangeTest(int id) {
    if (id > 100) {
        return String.Format("The id value is: {0}", id);
    } else {
        throw new ArgumentOutOfRangeException("id", id, "");
    }
}
...
```

我重现了之前使用自定义筛选器时的情况，即通过向用户显示 `RangeError` 视图来处理 `ArgumentOutOfRangeException`。

在渲染视图时，`HandleErrorAttribute` 筛选器会传递一个 `HandleErrorInfo` 视图模型对象，该对象是对异常的包装，提供了你可以在视图中使用的额外信息。表 18-9 描述了 `HandleErrorInfo` 类定义的属性。

表 18-9. `HandleErrorInfo` 属性

| 名称 | 类型 | 描述 |
| --- | --- | --- |
| `ActionName` | `string` | 返回生成异常的操作方法的名称 |
| `ControllerName` | `string` | 返回生成异常的控制器名称 |
| `Exception` | `Exception` | 返回异常 |

你可以在清单 18-30 中看到我如何更新 `RangeError.cshtml` 视图以使用此模型对象。

**清单 18-30**. 在 `RangeError.cshtml` 文件中使用 `HandleErrorInfo` 模型对象

```
@model HandleErrorInfo

@{
    ViewBag.Title = "抱歉，出现了问题！";
}

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>范围错误</title>
</head>
<body>
    <h2>抱歉</h2>
    <span>值 @(((ArgumentOutOfRangeException)Model.Exception).ActualValue)
        超出了预期范围。</span>
    <div>
        @Html.ActionLink("更改值并重试", "Index")
    </div>
</body>
</html>
```

我必须将 `Model.Exception` 属性的值强制转换为 `ArgumentOutOfRangeException` 类型，才能读取 `ActualValue` 属性，因为 `HandleErrorInfo` 类是一个通用模型对象，用于将任何异常传递给视图。

## 使用操作筛选器

操作筛选器是可以用于任何目的的筛选器。用于创建此类筛选器的内置接口 `IActionFilter` 如清单 18-31 所示。

**清单 18-31**. `IActionFilter` 接口

```
namespace System.Web.Mvc {

public interface IActionFilter {
        void OnActionExecuting(ActionExecutingContext filterContext);
        void OnActionExecuted(ActionExecutedContext filterContext);
    }
}
```

此接口定义了两个方法。MVC 框架在调用操作方法*之前*调用 `OnActionExecuting` 方法。它在调用操作方法*之后*调用 `OnActionExecuted` 方法。

### 实现 `OnActionExecuting` 方法

`OnActionExecuting` 方法在调用操作方法之前被调用。你可以利用这个机会检查请求，并选择取消请求、修改请求，或启动一些跨越操作方法调用的活动。此方法的参数是一个 `ActionExecutingContext` 对象，它继承自 `ControllerContext` 类，并定义了表 18-10 中描述的两个额外属性。

表 18-10. `ActionExecutingContext` 属性

| 名称 | 类型 | 描述 |
| --- | --- | --- |
| `ActionDescriptor` | `ActionDescriptor` | 提供操作方法的详细信息 |
| `Result` | `ActionResult` | 操作方法的结果；筛选器可以通过将此属性设置为非 null 值来取消请求 |

你可以通过将参数的 `Result` 属性设置为一个操作结果来使用筛选器取消请求。为了演示这一点，我在示例项目的 `Infrastructure` 文件夹中创建了一个名为 `CustomActionAttribute.cs` 的自定义操作筛选器类文件，如清单 18-32 所示。

**清单 18-32**. `CustomActionAttribute.cs` 文件的内容

```
using System.Web.Mvc;

namespace Filters.Infrastructure {
    public class CustomActionAttribute : FilterAttribute, IActionFilter {
```



`public void OnActionExecuting(ActionExecutingContext filterContext)` {
    if (`filterContext.HttpContext.Request.IsLocal`) {
        `filterContext.Result = new HttpNotFoundResult()`;
    }
}

`public void OnActionExecuted(ActionExecutedContext filterContext)` {
    // 尚未实现
}

在此示例中，我使用 `OnActionExecuting` 方法检查请求是否来自本地计算机。如果是，则向用户返回 404（未找到）响应。

![image](img/sq.jpg) **注意** 从清单 18-32 可以看出，要实现一个可用的筛选器，并不需要实现 `IActionFilter` 接口中定义的两个方法。请注意不要抛出 `NotImplementedException` 异常，Visual Studio 在实现接口时会将该异常添加到类中。MVC 框架会调用操作筛选器中的两个方法，如果抛出异常，则会触发异常筛选器。如果不需要向某个方法添加任何逻辑，则将其保留为空即可。

应用操作筛选器的方式与应用其他任何特性相同。为了演示我在清单 18-32 中创建的操作筛选器，我在 `Home` 控制器中添加了一个新的操作方法，如清单 18-33 所示。

**清单 18-33**。在 `HomeController.cs` 文件中添加新操作

```
using System;
using System.Web.Mvc;
using Filters.Infrastructure;

namespace Filters.Controllers {
    public class HomeController : Controller {

[Authorize(Users = "admin")]
        public string Index() {
            return "这是 Home 控制器上的 Index 操作";
        }

[GoogleAuth]
        [Authorize(Users = "bob@google.com")]
        public string List() {
            return "这是 Home 控制器上的 List 操作";
        }

[HandleError(ExceptionType = typeof(ArgumentOutOfRangeException),
            View = "RangeError")]
        public string RangeTest(int id) {
            if (id > 100) {
                return String.Format("id 值为: {0}", id);
            } else {
                throw new ArgumentOutOfRangeException("id", id, "");
            }
        }

[CustomAction]
        public string FilterTest() {
            return "这是 FilterTest 操作";
        }
    }
}
```

您可以通过启动应用程序并导航到 `/Home/FilterTest` URL 来测试该筛选器。来自浏览器的请求当然会是本地连接，这将导致自定义操作筛选器为浏览器生成 404 错误，如图 18-7 所示。

![9781430265290_Fig18-07.jpg](img/9781430265290_Fig18-07.jpg)

图 18-7。使用操作筛选器的效果

![image](img/sq.jpg) **提示** 如果您想确认是筛选器产生了该错误，只需从 `Home` 控制器的 `FilterTest` 操作方法中移除该特性，然后重试即可。

## 实现 `OnActionExecuted` 方法

您还可以使用筛选器来执行一些跨越操作方法执行过程的任务。作为一个简单示例，我在 `Infrastructure` 文件夹中创建了一个名为 `ProfileActionAttribute.cs` 的类文件，并用它定义了一个用于测量操作方法执行时间的类。您可以在清单 18-34 中查看此筛选器的代码。

**清单 18-34**。`ProFileActionAttribute.cs` 文件的内容

```
using System.Diagnostics;
using System.Web.Mvc;

namespace Filters.Infrastructure {

public class ProfileActionAttribute : FilterAttribute, IActionFilter {
        private Stopwatch timer;

public void OnActionExecuting(ActionExecutingContext filterContext) {
            timer = Stopwatch.StartNew();
        }

public void OnActionExecuted(ActionExecutedContext filterContext) {
            timer.Stop();
            if (filterContext.Exception == null) {
                filterContext.HttpContext.Response.Write(
                    string.Format("<div>操作方法耗时: {0:F6}</div>",
                        timer.Elapsed.TotalSeconds));
            }
        }
    }
}
```

在此示例中，我使用 `OnActionExecuting` 方法启动一个计时器（使用 `System.Diagnostics` 命名空间中的高分辨率 `Stopwatch` 计时器类）。当操作方法完成时，会调用 `OnActionExecuted` 方法。清单 18-35 展示了如何将该特性应用于 `Home` 控制器。（我移除了之前创建的筛选器，以便本地请求不会被重定向。）

**清单 18-35**。在 `HomeController.cs` 文件中应用操作筛选器

```
...
[ProfileAction]
public string FilterTest() {
    return "这是 ActionFilterTest 操作";
}
...
```

如果您启动应用程序并导航到 `/Home/FilterTest` URL，将会看到如图 18-8 所示的结果。

![9781430265290_Fig18-08.jpg](img/9781430265290_Fig18-08.jpg)

图 18-8。使用操作筛选器测量性能

![image](img/sq.jpg) **提示** 请注意，性能信息显示在浏览器中操作方法结果之前。这是因为操作筛选器在操作方法完成之后、结果被处理之前执行。

传递给 `OnActionExecuted` 方法的参数是一个 `ActionExecutedContext` 对象。该类定义了一些有用的属性，如表 18-11 所示。`Exception` 属性返回操作方法抛出的任何异常，而 `ExceptionHandled` 属性指示是否已由其他筛选器处理该异常。

表 18-11。`ActionExecutedContext` 属性

| 名称 | 类型 | 描述 |
| --- | --- | --- |
| `ActionDescriptor` | `ActionDescriptor` | 提供操作方法的详细信息 |
| `Canceled` | `bool` | 如果操作已被其他筛选器取消，则返回 `true` |
| `Exception` | `Exception` | 返回由其他筛选器或操作方法抛出的异常 |
| `ExceptionHandled` | `bool` | 如果异常已被处理，则返回 `true` |
| `Result` | `ActionResult` | 操作方法的结果；筛选器可以通过将此属性设置为非 null 值来取消请求 |

如果自筛选器的 `OnActionExecuting` 方法被调用以来，有其他筛选器取消了请求（通过设置 `Result` 属性的值），则 `Canceled` 属性将返回 `true`。`OnActionExecuted` 方法仍会被调用，但仅用于清理和释放筛选器正在使用的任何资源。

## 使用结果筛选器

结果筛选器是通用筛选器，用于对操作方法产生的结果进行操作。结果筛选器实现 `IResultFilter` 接口，如清单 18-36 所示。

**清单 18-36**。`IResultFilter` 接口

```
namespace System.Web.Mvc {

public interface IResultFilter {
        void OnResultExecuting(ResultExecutingContext filterContext);
        void OnResultExecuted(ResultExecutedContext filterContext);
    }
}
```

在第 17 章中，我解释了操作方法如何返回操作结果，从而将操作方法的意图与其执行分离开来。当我对操作方法应用结果筛选器时，`OnResultExecuting` 方法会在操作方法返回操作结果*之后*、操作结果被执行*之前*被调用。`OnResultExecuted` 方法则在操作结果执行之后被调用。



这些方法的参数分别是`ResultExecutingContext`和`ResultExecutedContext`对象，它们与动作过滤器中的对应对象类似。这些对象定义了相同的属性，具有相同的效果。（参见表 18-11。）为了演示一个简单的结果过滤器，我在`Infrastructure`文件夹中创建了一个名为`ProfileResultAttribute.cs`的类文件，并用它定义了清单 18-37 中所示的类。

**清单 18-37.** `ProFileResultAttribute.cs`文件的内容

```
using System.Diagnostics;
using System.Web.Mvc;

namespace Filters.Infrastructure {
    public class ProfileResultAttribute : FilterAttribute, IResultFilter {
        private Stopwatch timer;

        public void OnResultExecuting(ResultExecutingContext filterContext) {
            timer = Stopwatch.StartNew();
        }

        public void OnResultExecuted(ResultExecutedContext filterContext) {
            timer.Stop();
            filterContext.HttpContext.Response.Write(
                string.Format("<div>Result elapsed time: {0:F6}</div>",
                    timer.Elapsed.TotalSeconds));
        }
    }
}
```

这个结果过滤器是对我在上一节中创建的动作过滤器的补充，用于测量执行结果所花费的时间。你可以在清单 18-38 中看到我如何将此过滤器应用于`Home`控制器。

**清单 18-38.** 在`HomeController.cs`文件中应用结果过滤器

```
...
[ProfileAction]
[ProfileResult]
public string FilterTest() {
    return "This is the ActionFilterTest action";
}
...
```

图 18-9 展示了启动应用程序并导航到`/Home/FilterTest` URL 的效果。你可以看到两个过滤器都向发送给浏览器的响应中添加了数据。当然，结果过滤器的输出显示在动作方法的结果之后，因为 MVC 框架只有在结果被正确处理之后才能执行`OnResultExecuted`方法——在本例中，这意味着将一个字符串值插入到结果中。

![9781430265290_Fig18-09.jpg](img/9781430265290_Fig18-09.jpg)

**图 18-9.** 应用结果过滤器的效果

## 使用内置的动作和结果过滤器类

MVC 框架包含一个内置类，可以派生该类来创建既是动作过滤器又是结果过滤器的类。这个名为`ActionFilterAttribute`的类如清单 18-39 所示。

**清单 18-39.** `ActionFilterAttribute`类

```
public abstract class ActionFilterAttribute : FilterAttribute, IActionFilter,
    IResultFilter {

    public virtual void OnActionExecuting(ActionExecutingContext filterContext) {
    }

    public virtual void OnActionExecuted(ActionExecutedContext filterContext) {
    }

    public virtual void OnResultExecuting(ResultExecutingContext filterContext) {
    }

    public virtual void OnResultExecuted(ResultExecutedContext filterContext) {
    }
}
```

使用这个类的唯一好处是，你不需要重写和实现那些你不打算使用的方法。否则，与直接实现过滤器接口相比，并没有其他优势。

为了演示`ActionFilterAttribute`类的使用，我在示例项目的`Infrastructure`文件夹中添加了一个名为`ProfileAllAttribute.cs`的类文件，并用它定义了清单 18-40 中所示的类。

**清单 18-40.** `ActionFilterAttribute.cs`文件的内容

```
using System.Diagnostics;
using System.Web.Mvc;

namespace Filters.Infrastructure {
    public class ProfileAllAttribute : ActionFilterAttribute {
        private Stopwatch timer;

        public override void OnActionExecuting(ActionExecutingContext filterContext) {
            timer = Stopwatch.StartNew();
        }

        public override void OnResultExecuted(ResultExecutedContext filterContext) {
            timer.Stop();
            filterContext.HttpContext.Response.Write(
                string.Format("<div>Total elapsed time: {0:F6}</div>",
                    timer.Elapsed.TotalSeconds));
        }
    }
}
```

`ActionFilterAttribute`类实现了`IActionFilter`和`IResultFilter`接口，这意味着 MVC 框架会将派生类视为两种类型的过滤器，即使并非所有方法都被重写。在示例中，我只实现了`IActionFilter`接口中的`OnActionExecuting`方法和`IResultFilter`接口中的`OnResultExecuted`方法。这使我能够延续性能分析的主题，并将动作方法执行和结果处理作为一个整体来测量时间。清单 18-41 展示了如何将过滤器应用于`Home`控制器。

**清单 18-41.** 在`HomeController.cs`文件中应用过滤器

```
...
[ProfileAction]
[ProfileResult]
[ProfileAll]
public string FilterTest() {
    return "This is the FilterTest action";
}
...
```

如果你启动应用程序并导航到`/Home/FilterTest`方法，可以看到所有这些过滤器的效果。图 18-10 显示了结果。

![9781430265290_Fig18-10.jpg](img/9781430265290_Fig18-10.jpg)

**图 18-10.** 添加`ProFileAll`过滤器的效果

## 使用其他过滤器功能

前面的示例为你提供了有效使用过滤器所需的所有信息。在以下部分中，我将向你展示一些高级的 MVC 框架过滤功能，这些功能很有趣，但使用并不广泛。

### 不使用特性的过滤

使用过滤器的常规方法是应用特性，正如我在前面部分中演示的那样。然而，还有一种替代方法。`Controller`类实现了`IAuthenticationFilter`、`IAuthorizationFilter`、`IActionFilter`、`IResultFilter`和`IExceptionFilter`接口。它还为你已经见过的每个`On*XXX*`方法（例如`OnAuthorization`和`OnException`）提供了空的虚实现。在清单 18-42 中，我更新了`Home`控制器以使用此功能，并创建了一个自我分析的控制器类。

**清单 18-42.** 在`HomeController.cs`文件中使用控制器过滤器方法

```
using System;
using System.Diagnostics;
using System.Web.Mvc;
using Filters.Infrastructure;

namespace Filters.Controllers {
    public class HomeController : Controller {
        private Stopwatch timer;

        [Authorize(Users = "admin")]
        public string Index() {
            return "This is the Index action on the Home controller";
        }

        [GoogleAuth]
        [Authorize(Users = "bob@google.com")]
        public string List() {
            return "This is the List action on the Home controller";
        }

        [HandleError(ExceptionType = typeof(ArgumentOutOfRangeException), View = "RangeError")]
        public string RangeTest(int id) {
            if (id > 100) {
                return String.Format("The id value is: {0}", id);
            } else {
                throw new ArgumentOutOfRangeException("id", id, "");
            }
        }

        public string FilterTest() {
            return "This is the FilterTest action";
        }

        protected override void OnActionExecuting(ActionExecutingContext filterContext) {
            timer = Stopwatch.StartNew();
        }
```



```csharp
protected override void OnResultExecuted(ResultExecutedContext filterContext) {
    timer.Stop();
    filterContext.HttpContext.Response.Write(
        string.Format("<div>Total elapsed time: {0}</div>",
            timer.Elapsed.TotalSeconds));
}
```

我已从 `FilterTest` 操作方法中移除了这些筛选器，因为它们不再需要。`Home` 控制器会为任何操作方法将分析信息添加到响应中。图 18-11 展示了启动应用程序并导航到 `/Home/RangeTest/200` URL 的效果，该 URL 会定位到 `RangeTest` 操作，但不会触发我为了演示 `HandleError` 筛选器而设置的异常。

![9781430265290_Fig18-11.jpg](img/9781430265290_Fig18-11.jpg)

图 18-11. 直接在控制器中实现筛选器方法的效果

当你创建一个基类，并且项目中多个控制器都派生自该类时，这种技术最为有用。筛选的核心理念是将应用程序*各处*所需的代码集中放在一个可重用的位置，因此，在一个不会用作控制器基类的类中使用这些方法意义不大。

![image](img/sq.jpg) **提示** 我更喜欢使用特性。我喜欢将控制器逻辑与筛选器逻辑分离。如果你正在寻找一种将筛选器应用于所有控制器的方法，请继续阅读，了解如何使用全局筛选器来实现。

## 使用全局筛选器

全局筛选器会应用于应用程序中所有控制器的所有操作方法。设置全局筛选器有一个约定，当你使用 MVC 项目模板时，Visual Studio 会自动创建该约定，但使用空模板时必须手动设置。

应用程序范围的配置是在添加到 `App_Start` 文件夹的类中完成的，这就是我在第 15 章和第 16 章中在 `App_Start/RouteConfig.cs` 文件中定义路由的原因。为了创建筛选器的等效配置，我在 `App_Start` 文件夹中添加了一个名为 `FilterConfig.cs` 的新类文件，其内容如清单 18-43 所示。

***清单 18-43***. `FilterConfig.cs` 文件的内容

```csharp
using System.Web;
using System.Web.Mvc;

namespace Filters {
    public class FilterConfig {
        public static void RegisterGlobalFilters(GlobalFilterCollection filters) {
            filters.Add(new HandleErrorAttribute());
        }
    }
}
```

这与 Visual Studio 为 MVC 模板创建的内容相同。`FilterConfig` 类定义了一个名为 `RegisterGlobalFilters` 的静态方法，该方法接收全局筛选器的集合（以 `GlobalFilterCollection` 对象表示），可以向其中添加新的筛选器。

在此文件中需要注意两个约定。第一个是 `FilterConfig` 类定义在 `Filters` 命名空间中，而不是 `Filters.App_Start`（Visual Studio 创建文件时会使用后者）。第二个是 `HandleError` 筛选器（我在本章前面介绍过）始终通过调用 `GlobalFilterCollection` 对象的 `Add` 方法定义为全局筛选器。

![image](img/sq.jpg) **注意** 你不必全局设置 `HandleError` 筛选器，但它定义了默认的 MVC 异常处理策略。当出现未处理的异常时，它会呈现 `/Views/Shared/Error.cshtml` 视图。默认情况下，此异常处理策略在开发环境中是禁用的。有关如何在 `Web.config` 文件中启用它的说明，请参阅本章前面的“创建异常筛选器”部分。

我将全局应用我的 `ProfileAll` 筛选器，并使用与设置 `HandleError` 筛选器相同的方法调用，如清单 18-44 所示。

***清单 18-44***. 向 `FilterConfig.cs` 文件添加全局筛选器

```csharp
using System.Web;
using System.Web.Mvc;
using Filters.Infrastructure;

namespace Filters {
    public class FilterConfig {
        public static void RegisterGlobalFilters(GlobalFilterCollection filters) {
            filters.Add(new HandleErrorAttribute());
            filters.Add(new ProfileAllAttribute());
        }
    }
}
```

![image](img/sq.jpg) **提示** 请注意，我通过创建筛选器类的实例来全局注册筛选器，这意味着我需要引用类名，包括 `Attribute` 后缀。规则是，当将筛选器作为特性应用时，省略 `Attribute`；但当直接创建其类的实例时，则包含它。

下一步是确保在应用程序启动时从 `Global.asax` 文件调用 `FilterConfig.RegisterGlobalFilters` 方法。你可以在清单 18-45 中看到我对该文件所做的添加。

***清单 18-45***. 在 `Global.asax` 文件中设置全局筛选器

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace Filters {
    public class MvcApplication : System.Web.HttpApplication {
        protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();
            RouteConfig.RegisterRoutes(RouteTable.Routes);
            FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
        }
    }
}
```

为了演示全局筛选器，我创建了一个名为 `Customer` 的新控制器，如清单 18-46 所示。我创建了一个新控制器，因为我想使用之前未应用过筛选器的代码。

***清单 18-46***. `CustomerController.cs` 文件的内容

```csharp
using System.Web.Mvc;

namespace Filters.Controllers {
    public class CustomerController : Controller {

        public string Index() {
            return "This is the Customer controller";
        }
    }
}
```

这是一个简单的控制器，其 `Index` 操作返回一个字符串。图 18-12 展示了全局筛选器的效果，我通过启动应用程序并导航到 `/Customer` URL 实现了这一点。即使我没有直接将筛选器应用于控制器，全局筛选器也会添加图中所示的分析信息。

![9781430265290_Fig18-12.jpg](img/9781430265290_Fig18-12.jpg)

图 18-12. 全局筛选器的效果

## 排序筛选器执行

我已经解释过，筛选器是按类型执行的。顺序是身份验证筛选器、授权筛选器、操作筛选器，然后是结果筛选器。如果出现未处理的异常，框架会在任何阶段执行异常筛选器。但是，在每个类型类别中，你可以控制各个筛选器的使用顺序。清单 18-47 显示了一个名为 `SimpleMessageAttribute.cs` 的类文件，我将其添加到 `Infrastructure` 文件夹中，以定义一个简单的筛选器，从而演示筛选器执行的排序。

***清单 18-47***. `SimpleMessageAttribute.cs` 文件的内容

```csharp
using System;
using System.Web.Mvc;

namespace Filters.Infrastructure {

    [AttributeUsage(AttributeTargets.Method, AllowMultiple=true)]
    public class SimpleMessageAttribute : FilterAttribute, IActionFilter {

        public string Message { get; set; }

        public void OnActionExecuting(ActionExecutingContext filterContext) {
            filterContext.HttpContext.Response.Write(
                string.Format("<div>[Before Action: {0}]<div>", Message));
        }
```


```csharp
public void OnActionExecuted(ActionExecutedContext filterContext) {
    filterContext.HttpContext.Response.Write(
        string.Format("<div>[After Action: {0}]<div>", Message));
}
```

当调用 `OnActionExecuting` 和 `OnActionExecuted` 方法时，该筛选器会向响应写入一条消息，其中部分内容通过 `Message` 属性指定（我将在应用筛选器时设置该属性）。我可以将同一筛选器的多个实例应用于一个操作方法，如清单 18-48 所示。（请注意，在清单 18-47 的 `AttributeUsage` 特性中，我将 `AllowMultiple` 属性设置为 `true`）。

**清单 18-48.** 在 `CustomerController.cs` 文件中向操作方法应用多个筛选器

```csharp
using System.Web.Mvc;
using Filters.Infrastructure;

namespace Filters.Controllers {
    public class CustomerController : Controller {

        [SimpleMessage(Message="A")]
        [SimpleMessage(Message="B")]
        public string Index() {
            return "This is the Customer controller";
        }
    }
}
```

我创建了两个具有不同消息的筛选器：第一个的消息为 `A`，另一个的消息为 `B`。我本可以使用两个不同的筛选器，但这种方法可以让我演示如何通过属性配置全局筛选器。当你运行应用程序并导航到 `/Customer` URL 时，你将看到如图 18-13 所示的结果。

![9781430265290_Fig18-13.jpg](img/9781430265290_Fig18-13.jpg)

**图 18-13.** 同一操作方法上的多个筛选器

MVC 框架先执行 `B` 筛选器，再执行 `A` 筛选器，但顺序也可能相反。MVC 框架不保证任何特定的执行顺序。大多数情况下，顺序并不重要。当顺序重要时，你可以使用 `Order` 属性，如清单 18-49 所示。

**清单 18-49.** 在筛选器中使用 `Order` 属性

```csharp
using System.Web.Mvc;
using Filters.Infrastructure;

namespace Filters.Controllers {
    public class CustomerController : Controller {

        [SimpleMessage(Message = "A", Order = 1)]
        [SimpleMessage(Message = "B", Order = 2)]
        public string Index() {
            return "This is the Customer controller";
        }
    }
}
```

`Order` 参数接受一个 `int` 值，MVC 框架按升序执行筛选器。在清单中，我给了 `A` 筛选器最低的值，因此框架先执行它，如图 18-14 所示。

![9781430265290_Fig18-14.jpg](img/9781430265290_Fig18-14.jpg)

**图 18-14.** 指定筛选器的执行顺序

> **注意** 请注意，`OnActionExecuting` 方法按我指定的顺序执行，但 `OnActionExecuted` 方法按相反顺序执行。MVC 框架在执行操作方法之前会构建一个筛选器堆栈，然后在之后展开该堆栈。这种展开行为无法更改。

如果我不为 `Order` 属性指定值，则其默认值为 `-1`。这意味着，如果你混合使用筛选器，其中一些设置了 `Order` 值而另一些没有，那么没有设置这些值的筛选器将首先执行，因为它们具有最低的 `Order` 值。

如果同一类型（例如操作筛选器）的多个筛选器具有相同的 `Order` 值（例如 `1`），则 MVC 框架会根据筛选器的应用位置来确定执行顺序。全局筛选器首先执行，然后是应用于控制器类的筛选器，最后是应用于操作方法的筛选器。

> **注意** 异常筛选器的执行顺序是相反的。如果异常筛选器以相同的 `Order` 值应用于控制器和操作方法，则操作方法上的筛选器将首先执行。具有相同 `Order` 值的全局异常筛选器最后执行。

## 重写筛选器

有时，你可能希望全局或在控制器级别应用一个筛选器，但为特定的操作方法使用不同的筛选器。为了演示我的意思，我更新了 `SimpleMessage` 筛选器，使其可以应用于整个控制器，如清单 18-50 所示。

**清单 18-50.** 在 `SimpleMessageAttribute.cs` 文件中添加控制器级别的应用

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace Filters.Infrastructure {

    [AttributeUsage(AttributeTargets.Class | AttributeTargets.Method,
        AllowMultiple = true)]
    public class SimpleMessageAttribute : FilterAttribute, IActionFilter {

        public string Message { get; set; }

        public void OnActionExecuting(ActionExecutingContext filterContext) {
            filterContext.HttpContext.Response.Write(
                string.Format("<div>[Before Action: {0}]<div>", Message));
        }

        public void OnActionExecuted(ActionExecutedContext filterContext) {
            filterContext.HttpContext.Response.Write(
                string.Format("<div>[After Action: {0}]<div>", Message));
        }
    }
}
```

这一更改意味着该筛选器可以应用于单个操作方法或整个控制器类。在清单 18-51 中，你可以看到我如何更改了将筛选器应用于 `Customer` 控制器的方式。

**清单 18-51.** 更新 `CustomerController.cs` 文件

```csharp
using System.Web.Mvc;
using Filters.Infrastructure;

namespace Filters.Controllers {
    [SimpleMessage(Message = "A")]
    public class CustomerController : Controller {

        public string Index() {
            return "This is the Customer controller";
        }

        [SimpleMessage(Message = "B")]
        public string OtherAction() {
            return "This is the Other Action in the Customer controller";
        }
    }
}
```

我将 `SimpleMessage` 筛选器应用于控制器类，这意味着当调用任一操作方法时，消息 `A` 将被添加到响应中。我添加了一个新的 `OtherAction` 方法，并再次对其应用了 `SimpleMessage` 筛选器，但这次消息为 `B`。

问题在于，默认情况下，`OtherAction` 方法会受到筛选器在控制器级别和方法级别两次应用的影响。你可以通过启动应用程序并导航到 `/Customer/OtherAction` 来了解其工作原理，如图 18-15 所示。

![9781430265290_Fig18-15.jpg](img/9781430265290_Fig18-15.jpg)

**图 18-15.** 默认筛选器行为

如果你希望操作方法仅受直接应用于它的筛选器影响，那么你可以使用*筛选器重写*。这会告诉 MVC 框架忽略在更高级别（例如控制器或全局）定义的任何筛选器。筛选器重写是实现 `IOverrideFilter` 接口的特性，该接口如清单 18-52 所示。

**清单 18-52.** `IOverrideFilter` 接口

```csharp
namespace System.Web.Http.Filters {
    public interface IOverrideFilter : IFilter {

        Type FiltersToOverride { get; }
    }
}
```


`FiltersToOverride`方法返回将被覆盖的过滤器类型。本示例中我关注操作过滤器，为此在`Infrastructure`目录中创建了`CustomOverrideActionFiltersAttribute.cs`文件。如清单 18-53 所示，我实现了`FiltersToOverride`方法，使新属性覆盖`IActionFilter`类型。

![image](img/sq.jpg) **注意** MVC 框架在`System.Web.Mvc.Filters`命名空间中提供了一些内置的过滤器覆盖：`OverrideAuthenticationAttribute`、`OverrideActionFiltersAttribute`等。在撰写本文时，这些过滤器无法正常工作。这是因为它们派生自`Attribute`而非`FilterAttribute`。我假设这将在后续版本中修复，但在此期间，您应创建自定义过滤器覆盖属性，如下文演示的示例。

***清单 18-53***。`CustomOverrideActionFiltersAttribute.cs`文件的内容

```
using System;
using System.Web.Mvc;
using System.Web.Mvc.Filters;

namespace Filters.Infrastructure {

[AttributeUsage(AttributeTargets.Class | AttributeTargets.Method,
        Inherited = true, AllowMultiple = false)]
    public class CustomOverrideActionFiltersAttribute : FilterAttribute,
            IOverrideFilter {
        public Type FiltersToOverride {
            get { return typeof(IActionFilter); }
        }
    }
}
```

我可以将此过滤器应用于控制器，以防止全局和控制器级别的操作过滤器生效，如清单 18-54 所示。

***清单 18-54***。在`CustomerController.cs`文件中应用过滤器覆盖

```
using System.Web.Mvc;
using Filters.Infrastructure;

namespace Filters.Controllers {
    [SimpleMessage(Message = "A")]
    public class CustomerController : Controller {

public string Index() {
            return "This is the Customer controller";
        }

[CustomOverrideActionFilters]
        [SimpleMessage(Message = "B")]
        public string OtherAction() {
            return "This is the Other Action in the Customer controller";
        }
    }
}
```

如图 18-16 所示，只有直接应用于`OtherAction`方法的`SimpleMessage`属性被执行。

![9781430265290_Fig18-16.jpg](img/9781430265290_Fig18-16.jpg)

图 18-16。覆盖操作过滤器的效果

**总结**

在本章中，您了解了如何将处理横切关注点的逻辑封装为过滤器。我向您展示了可用的不同过滤器类型以及如何实现每一种过滤器。您看到了过滤器如何作为属性应用于控制器和操作方法，以及如何作为全局过滤器应用。过滤器是一种扩展请求处理逻辑的方式，无需在操作方法中包含该逻辑。在下一章中，我将向您展示如何更改和扩展 MVC 框架处理控制器的方式。

**第 19 章**

![image](img/frontdot.jpg)

**控制器扩展性**

在本章中，我将向您展示一些用于处理控制器的高级 MVC 功能。我首先探讨请求处理过程中导致操作方法执行的部分，并演示控制它的不同方式。图 19-1 显示了组件之间的基本控制流。

![9781430265290_Fig19-01.jpg](img/9781430265290_Fig19-01.jpg)

图 19-1。调用操作方法

本章前半部分的重点是*控制器工厂*和*操作调用器*。这些组件的名称暗示了它们的用途。控制器工厂负责创建控制器实例以服务请求，操作调用器负责查找并调用控制器类中的操作方法。MVC 框架包含这两个组件的默认实现，我将向您展示如何配置和控制它们的行为。我还将展示如何完全替换这些组件并使用自定义逻辑。表 19-1 提供了本章的摘要。

表 19-1。章节摘要

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 创建自定义控制器工厂 | 实现`IControllerFactory`接口 | 1–7 |
| 在默认控制器工厂中优先处理命名空间 | 使用`DefaultNamespaces`集合 | 8 |
| 创建自定义控制器激活器 | 实现`IControllerActivator`接口 | 9–11 |
| 创建自定义操作调用器 | 实现`IActionInvoker`接口 | 12–14 |
| 指定与操作方法名称不同的操作名称 | 使用`ActionName`属性 | 15 |
| 控制操作方法的选取 | 应用操作方法选择器 | 16 |
| 阻止方法被用作操作 | 使用`NoAction`属性 | 17 |
| 创建自定义操作方法选择器 | 派生自`ActionMethodSelectorAttribute`类 | 18–21 |
| 响应不存在的操作方法的请求 | 在控制器中重写`HandleUnknownAction`方法 | 22 |
| 控制控制器如何使用会话功能 | 在`IControllerFactory`实现中返回`SessionStateBehavior`枚举的值，或向控制器类应用`SessionState`属性 | 23, 24 |
| 防止控制器在等待输入时阻塞工作线程 | 创建异步控制器 | 25–30 |

**准备示例项目**

对于本章，我使用空模板创建了一个名为`ControllerExtensibility`的项目，并启用了添加核心 MVC 引用和文件夹的选项。本章需要一些简单的控制器来演示可用的各种扩展性功能。为了进行设置，我在`Models`文件夹中创建了`Result.cs`文件，并用它定义了清单 19-1 中所示的`Result`类。

***清单 19-1***。`Result.cs`文件的内容

```
namespace ControllerExtensibility.Models {
    public class Result {
        public string ControllerName { get; set; }
        public string ActionName { get; set; }
    }
}
```

下一步是创建`/Views/Shared`文件夹并添加一个名为`Result.cshtml`的新视图。这是控制器中所有操作方法都将渲染的视图，您可以在清单 19-2 中看到此文件的内容。

***清单 19-2***。`Result.cshtml`文件的内容

```
@model ControllerExtensibility.Models.Result

@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Result</title>
</head>
<body>
    <div>Controller: @Model.ControllerName</div>
    <div>Action: @Model.ActionName</div>
</body>
</html>
```

此视图使用我在清单 19-2 中定义的`Result`类作为其模型，并显示`ControllerName`和`ActionName`属性的值。最后，我需要创建一些基本控制器。清单 19-3 显示了`Product`控制器。

***清单 19-3***。`Product Controller.cs`文件的内容

```
using System.Web.Mvc;
using ControllerExtensibility.Models;
```



`namespace ControllerExtensibility.Controllers {
    public class ProductController : Controller {

public ViewResult Index() {
            return View("Result", new Result {
                ControllerName = "Product",
                ActionName = "Index"
            });
        }

public ViewResult List() {
            return View("Result", new Result {
                ControllerName = "Product",
                ActionName = "List"
            });
        }
    }
}`

清单 19-4 展示了`Customer`控制器。

**清单 19-4.** `CustomerController.cs`文件的内容

```
using System.Web.Mvc;
using ControllerExtensibility.Models;

namespace ControllerExtensibility.Controllers {
    public class CustomerController : Controller {

public ViewResult Index() {
            return View("Result", new Result {
                ControllerName = "Customer",
                ActionName = "Index"
            });
        }

public ViewResult List() {
            return View("Result", new Result {
                ControllerName = "Customer",
                ActionName = "List"
            });
        }
    }
}
```

这些控制器除了通过`Result.cshtml`视图报告自己被调用之外，不执行任何有用的操作。

### 设置起始 URL

我希望 Visual Studio 以应用程序的根 URL 启动，而不是根据正在编辑的文件猜测 URL。从 Visual Studio 的`Project`菜单中选择`ControllerExtensibility Properties`，切换到`Web`选项卡，然后在`Start Action`部分勾选`Specific Page`选项。你无需提供任何值，只需勾选该选项即可。

## 创建自定义控制器工厂

与 MVC 框架的许多特性一样，理解控制器工厂工作原理的最佳方式是创建一个自定义实现。我不建议你在实际项目中这样做，因为通过扩展内置工厂来实现自定义行为有更简单的方法。但这是一种很好的方式，可以演示 MVC 框架如何创建控制器实例。控制器工厂由`IControllerFactory`接口定义，如清单 19-5 所示。

**清单 19-5.** `IControllerFactory`接口

```
using System.Web.Routing;
using System.Web.SessionState;

namespace System.Web.Mvc {
    public interface IControllerFactory {

IController CreateController(RequestContext requestContext,
            string controllerName);

SessionStateBehavior GetControllerSessionBehavior(RequestContext requestContext,
            string controllerName);

void ReleaseController(IController controller);
    }
}
```

在接下来的章节中，我将创建一个简单的自定义控制器工厂，并带你逐步实现`IControllerFactory`接口中的每个方法。首先，我创建了一个`Infrastructure`文件夹，并添加了一个名为`CustomControllerFactory.cs`的新类文件，用于创建清单 19-6 中所示的自定义控制器工厂。

**清单 19-6.** `CustomControllerFactory.cs`文件的内容

```
using System;
using System.Web.Mvc;
using System.Web.Routing;
using System.Web.SessionState;
using ControllerExtensibility.Controllers;

namespace ControllerExtensibility.Infrastructure {

public class CustomControllerFactory: IControllerFactory {

public IController CreateController(RequestContext requestContext,
            string controllerName) {

Type targetType = null;
            switch (controllerName) {
                case "Product":
                    targetType = typeof(ProductController);
                    break;
                case "Customer":
                    targetType = typeof(CustomerController);
                    break;
                default:
                    requestContext.RouteData.Values["controller"] = "Product";
                    targetType = typeof(ProductController);
                    break;
            }

return targetType == null ? null :
                (IController)DependencyResolver.Current.GetService(targetType);
        }

public SessionStateBehavior GetControllerSessionBehavior(RequestContext
            requestContext, string controllerName) {

return SessionStateBehavior.Default;
        }

public void ReleaseController(IController controller) {
            IDisposable disposable = controller as IDisposable;
            if (disposable != null) {
                disposable.Dispose();
            }
        }
    }
}
```

该接口中最重要的方法是`CreateController`，当 MVC 框架需要控制器来处理请求时会调用它。该方法的参数是一个`RequestContext`对象（允许工厂检查请求的详细信息）和一个字符串（包含来自路由 URL 的控制器值）。`RequestContext`类定义了表 19-2 中描述的属性。

**表 19-2.** `RequestContext`属性

| 名称 | 类型 | 描述 |
| --- | --- | --- |
| `HttpContext` | `HttpContextBase` | 提供有关 HTTP 请求的信息 |
| `RouteData` | `RouteData` | 提供有关匹配请求的路由的信息 |

我不建议以这种方式创建自定义控制器的原因之一是，在 Web 应用程序中查找控制器类并实例化它们非常复杂。你需要能够动态且一致地定位控制器，并处理各种潜在问题，例如消除不同命名空间中同名类的歧义、构造函数异常等等。

示例项目中只有两个控制器，我将直接实例化它们，这意味着将类名硬编码到控制器工厂中。这显然不是一个好主意，但可以让我避开大量的复杂性。

`CreateController`方法的目的是创建能够处理当前请求的控制器类实例。如何实现这一点没有限制。唯一的规则是，你必须返回一个实现了`IController`接口的对象作为方法结果。

本书中你到目前为止看到的约定之所以存在，是因为默认控制器工厂就是这样编写的。例如，我在代码中实现了其中一个约定：当收到对某个控制器的请求时，我会在类名后追加`Controller`，这样对`Product`的请求就会导致实例化`ProductController`类。

在编写控制器工厂时，你可以自由遵循 MVC 框架的约定，也可以抛弃它们并创建自己的约定以满足项目需求。我认为仅仅为了约定而创建自己的约定并不明智，但理解 MVC 框架的灵活性是很有用的。

## 处理回退控制器



自定义控制器工厂必须返回一个实现了 `IController` 接口的对象作为 `CreateController` 方法的结果，否则会向用户显示错误信息。这意味着当您处理的请求未指向项目中的任何控制器时，您需要有一个备用方案。您可以制定任何策略来处理这种情况：例如，定义一个用于渲染错误消息的特殊控制器，或者像我一样，将请求映射到一个已知始终存在的控制器类。

当我收到一个未映射到项目中任何控制器的请求时，我会将其指向 `ProductController` 类。在实际项目中，这可能不是最有用的做法，但它展示了控制器工厂在解释请求方面具有完全的灵活性。不过，您确实需要了解 MVC 框架中其他要点是如何运作的。

默认情况下，MVC 框架根据路由数据中的控制器值（而非控制器类的名称）来选择视图。因此，在我的示例中，如果我希望备用方案能够与遵循按控制器名称组织这一约定的视图配合使用，就需要更改控制器路由属性的值，如下所示：

```
...
requestContext.RouteData.Values["controller"] = "Product";
...
```

此更改将导致 MVC 框架搜索与备用控制器关联的视图，而不是路由系统根据用户请求的 URL 所识别的控制器。

这里有两点很重要：第一，控制器工厂不仅全权负责将请求匹配到控制器，还可以*更改*请求，以改变请求处理管道中后续步骤的行为。这是非常强大的功能，也是 MVC 框架的一个关键特性。

第二点，虽然您可以在控制器工厂中自由遵循任何您想要的约定，但您仍然需要了解 MVC 框架其他部分的约定。而且，由于这些其他组件也可以替换为自定义代码（正如我在第 20 章中演示视图替换那样），尽可能多地遵循约定以便组件能够彼此独立地开发和使用的做法是明智的。

## 实例化控制器类

关于如何实例化控制器类，并没有硬性规定，但最佳实践是使用我在第 6 章中介绍的依赖解析器。这可以让您的自定义控制器工厂专注于将请求映射到控制器类，而将依赖注入等问题交由整个应用程序单独处理。您可以看到我如何使用 `DependencyResolver` 类来创建控制器实例：

```
...
return targetType == null ? null :
    (IController)DependencyResolver.Current.GetService(targetType) ;
...
```

静态属性 `DependencyResolver.Current` 返回一个实现了 `IDependencyResolver` 接口的对象，该接口定义了 `GetService` 方法。您向此方法传递一个 `System.Type` 对象，并返回该类型的一个实例。`GetService` 方法有一个强类型版本，但由于我事先不知道要处理的是什么类型，因此必须使用返回 `Object` 的版本，然后显式转换为 `IController`。

![image](img/sq.jpg) **注意** 请注意，我使用依赖解析器并非为了解决类之间的紧耦合问题。相反，我是请求它创建我指定的类型的实例，以便它能检查控制器类声明的依赖关系并解析它们。本章中我没有设置 Ninject，这意味着将使用默认解析器，它通过查找无参构造函数并调用它们来简单地创建实例。然而，通过构建使用 `DependencyResolver` 类的控制器工厂，我确保了如果项目中添加了像 Ninject 这样更高级的依赖解析器，我可以无缝地利用它。

## 实现其他接口方法

`IControllerFactory` 接口中还有另外两个方法：

*   `GetControllerSessionBehavior` 方法由 MVC 框架用于确定是否应为某个控制器维护会话数据。我将在本章后面的“使用无会话控制器”部分再讨论这一点。
*   当 `CreateController` 方法创建的控制器对象不再需要时，会调用 `ReleaseController` 方法。在我的示例实现中，我检查该类是否实现了 `IDisposable` 接口。如果是，则调用 `Dispose` 方法来释放所有可释放的资源。

我对 `GetControllerSessionBehavior` 和 `ReleaseController` 方法的实现适用于大多数项目，并且可以直接使用（不过您应该阅读本章后面关于无会话控制器的部分，以确保了解可用的选项）。

## 注册自定义控制器工厂

我通过 `ControllerBuilder` 类告诉 MVC 框架使用自定义控制器工厂。您需要在应用程序启动时注册自定义控制器工厂，这意味着要使用 `Global.asax.cs` 文件中的 `Application_Start` 方法，如清单 19-7 所示。

**清单 19-7.** 在 `Global.asax` 文件中注册自定义控制器工厂

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;
using ControllerExtensibility.Infrastructure;

namespace ControllerExtensibility {

public class MvcApplication : System.Web.HttpApplication {

protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();
            RouteConfig.RegisterRoutes(RouteTable.Routes);

ControllerBuilder.Current.SetControllerFactory(new
                CustomControllerFactory());
        }
    }
}
```

一旦注册了控制器工厂，它将负责处理应用程序接收到的所有请求。您可以通过启动应用程序来查看自定义工厂的效果。浏览器将请求根 URL，路由系统会将其映射到 `Home` 控制器。自定义工厂将通过创建 `ProductController` 类的实例来处理对 `Home` 控制器的请求，这将产生如图 19-2 所示的结果。

![9781430265290_Fig19-02.jpg](img/9781430265290_Fig19-02.jpg)

图 19-2. 使用自定义控制器工厂

## 使用内置控制器工厂

我向您展示了如何创建自定义控制器工厂，因为这是演示控制器工厂做什么以及如何运作的最有效方式。然而，对于大多数应用程序来说，内置的控制器工厂类 `DefaultControllerFactory` 已经足够完善。当它从路由系统接收到请求时，该工厂会查看路由数据以找到控制器属性的值，并尝试在 Web 应用程序中找到一个满足以下条件的类：



- 类必须是公开的（`public`）。
- 类必须是具体的（非抽象）。
- 类**不能**接受泛型参数。
- 类名必须以`Controller`结尾。
- 类必须实现`IController`接口。

`DefaultControllerFactory`类维护了应用中此类类的列表，这样它就不需要在每次请求到达时都执行搜索。如果找到了合适的类，则使用控制器激活器（我将在接下来的“自定义`DefaultControllerFactory`控制器创建”部分中回到这一点）创建一个实例，控制器的任务就完成了。如果没有匹配的控制器，则请求无法继续处理。

请注意`DefaultControllerFactory`类是如何遵循“约定优于配置”模式的。你无需在配置文件中注册控制器，因为工厂会为你找到它们。你只需要创建满足工厂搜索条件的类即可。

如果你想创建自定义的控制器工厂行为，你可以配置默认工厂的设置，或重写其部分方法。这样，你就能在有用的“约定优于配置”行为基础上进行构建，而无需重新创建它——我前面提到过，这是一项复杂且痛苦的任务。在接下来的章节中，我将向你展示定制控制器创建的不同方法。

### 优先处理命名空间

在第 16 章中，我向你展示了如何在创建路由时优先处理一个或多个命名空间。这是为了解决歧义控制器问题，即控制器类名称相同但位于不同命名空间的情况。正是`DefaultControllerFactory`处理命名空间列表并对其进行优先级排序。

![image](img/sq.jpg) **提示** 全局优先级设置会被特定路由的优先级设置覆盖。这意味着你可以定义一个全局策略，然后根据需要定制单个路由。有关为单个路由指定命名空间的详细信息，请参见第 16 章。

如果你的应用有很多路由，全局指定优先级命名空间会更方便，这样它们会应用于你的所有路由。清单 19-8 展示了如何在`Global.asax`文件的`Application_Start`方法中执行此操作。（我把这些语句放在这里，但如果你愿意，也可以使用`App_Start`文件夹中的`RouteConfig.cs`文件。）

***清单 19-8***. `Global.asax`文件中的全局命名空间优先级设置

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;
using ControllerExtensibility.Infrastructure;

namespace ControllerExtensibility {

public class MvcApplication : System.Web.HttpApplication {

protected void Application_Start() {

AreaRegistration.RegisterAllAreas();
            RouteConfig.RegisterRoutes(RouteTable.Routes);

ControllerBuilder.Current.DefaultNamespaces.Add("MyControllerNamespace");
            ControllerBuilder.Current.DefaultNamespaces.Add("MyProject.*");
        }
    }
}
```

我使用静态方法`ControllerBuilder.Current.DefaultNamespaces.Add`来添加应被优先处理的命名空间。我添加命名空间的顺序并不表示任何搜索顺序或相对优先级。所有通过`Add`方法定义的命名空间都被同等对待，其优先级是相对于那些未通过`Add`方法指定的命名空间而言的。这意味着，如果在`Add`方法定义的命名空间中找不到合适的控制器类，控制器工厂将搜索整个应用程序。

![image](img/sq.jpg) **提示** 请注意，我在清单 19-8 中加粗显示的第二条语句中使用了星号字符（`*`）。这允许我指定控制器工厂应在`MyProject`命名空间以及`MyProject`包含的任何子命名空间中查找。虽然这看起来像正则表达式语法，但并非如此；你可以在命名空间末尾加上`.*`，但不能在`Add`方法中使用任何其他正则表达式语法。

### 自定义`DefaultControllerFactory`控制器实例化

有多种方法可以自定义`DefaultControllerFactory`类实例化控制器对象的方式。到目前为止，自定义控制器工厂最常见的原因是为了添加对依赖注入（DI）的支持。有几种不同的方法可以做到这一点。最合适的技术取决于你在应用程序其他部分如何使用 DI。

#### 使用依赖解析器

如果存在依赖解析器，`DefaultControllerFactory`类将使用它来创建控制器。我在第 6 章中介绍了依赖解析器，并向你展示了`NinjectDependencyResolver`类，它实现了`IDependencyResolver`接口以提供 Ninject DI 支持。在本章前面创建我自己的自定义控制器工厂时，我还演示了如何使用`DependencyResolver`类。`DefaultControllerFactory`将调用`IDependencyResolver.GetService`方法来请求控制器实例，这为你提供了解析和注入任何依赖项的机会。

#### 使用控制器激活器

你也可以通过创建*控制器激活器*将 DI 引入控制器。你通过实现`IControllerActivator`接口来创建此激活器，如清单 19-9 所示。

***清单 19-9***. `IControllerActivator`接口

```csharp
namespace System.Web.Mvc {
    using System.Web.Routing;

public interface IControllerActivator {
        IController Create(RequestContext requestContext, Type controllerType);
    }
}
```

该接口包含一个名为`Create`的方法，该方法接收一个描述请求的`RequestContext`对象和一个指定应实例化哪个控制器类的`Type`。

为了演示此接口的实现，我在`Infrastructure`文件夹中添加了一个名为`CustomControllerActivator.cs`的新类文件，并用它来定义清单 19-10 中所示的类。

***清单 19-10***. `CustomControllerActivator.cs`文件的内容

```csharp
using System;
using System.Web.Mvc;
using System.Web.Routing;
using ControllerExtensibility.Controllers;

namespace ControllerExtensibility.Infrastructure {
    public class CustomControllerActivator : IControllerActivator {

public IController Create(RequestContext requestContext,
            Type controllerType) {

if (controllerType == typeof(ProductController)) {
                controllerType = typeof(CustomerController);
            }
            return (IController)DependencyResolver.Current.GetService(controllerType);
        }
    }
}
```

这个`IControllerActivator`实现很简单。如果请求了`ProductController`类，它会返回一个`CustomerController`类的实例。在实际项目中你不会想这样做，但它演示了如何使用`IControllerActivator`接口来拦截控制器工厂和依赖解析器之间的请求。

要使用自定义激活器，我需要将实现类的实例传递给`DefaultControllerFactory`构造函数，并在`Global.asax`文件的`Application_Start`方法中注册结果，如清单 19-11 所示。

***清单 19-11***. 在`Global.asax`文件中注册自定义激活器



```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;
using ControllerExtensibility.Infrastructure;

namespace ControllerExtensibility {

public class MvcApplication : System.Web.HttpApplication {

protected void Application_Start() {

AreaRegistration.RegisterAllAreas();
            RouteConfig.RegisterRoutes(RouteTable.Routes);

ControllerBuilder.Current.SetControllerFactory(new
                DefaultControllerFactory(new CustomControllerActivator()));
        }
    }
}
```

启动应用程序并导航到 `/Product` URL 时，您可以看到自定义激活器的效果。路由将定位到 `Product` 控制器，而 `DefaultControllerFactory` 会请求激活器实例化 `ProductFactory` 类，但我的激活器会拦截此请求，并改为创建 `CustomerController` 类的实例，如图 19-3 所示。

![9781430265290_Fig19-03.jpg](img/9781430265290_Fig19-03.jpg)

图 19-3. 使用自定义控制器激活器拦截实例化请求

## 重写 `DefaultControllerFactory` 方法

您可以重写 `DefaultControllerFactory` 类中的方法来自定义控制器的创建过程。表 19-3 描述了三个可重写的方法，每个方法都扮演着不同的角色。

表 19-3. 可重写的 `DefaultContollerFactory` 方法

| 方法 | 返回类型 | 描述 |
| --- | --- | --- |
| `CreateController` | `IController` | 来自 `IControllerFactory` 接口的 `CreateController` 方法的实现。默认情况下，此方法调用 `GetControllerType` 来确定应实例化的类型，然后将结果传递给 `GetControllerInstance` 方法以获取控制器对象。 |
| `GetControllerType` | `Type` | 将请求映射到控制器类型。本章前面列出的大多数约定都在此方法中实施。 |
| `GetControllerInstance` | `IController` | 创建指定类型的实例。 |

## 创建自定义操作调用器

一旦控制器工厂创建了类的实例，框架就需要一种在该实例上调用操作的方法。如果您从 `Controller` 类派生控制器，那么这将是*操作调用器*的职责，这也是本节的主题。

![image](img/sq.jpg) **提示** 如果您直接从 `IController` 接口创建控制器，则需要自行负责执行操作。（有关以这种方式创建控制器的详细信息，请参见相关说明。）操作调用器是 `Controller` 类中包含的功能的一部分。

操作调用器实现了 `IActionInvoker` 接口，如清单 19-12 所示。

**清单 19-12**. `IActionInvoker` 接口

```csharp
namespace System.Web.Mvc {

public interface IActionInvoker {

bool InvokeAction(ControllerContext controllerContext, string actionName);
    }
}
```

该接口只有一个成员：`InvokeAction`。参数是一个 `ControllerContext` 对象（我在第 17 章中介绍过）和一个包含要调用操作名称的字符串。返回类型是 `bool`：值为 `true` 表示已找到并调用了该操作，`false` 表示控制器没有匹配的操作。

请注意，在此描述中我没有使用*方法*这个词。操作与方法之间的关联并非强制性的。尽管这是内置操作调用器采用的方法，但您可以自由选择任何方式来处理操作。清单 19-13 展示了 `IActionInvoker` 接口的一种实现，它采用了不同的方法，我在 `Infrastructure` 文件夹中名为 `CustomActionInvoker.cs` 的类文件中定义了该方法。



***清单 19-13***. `CustomActionInvoker.cs` 文件的内容

```
using System.Web.Mvc;

namespace ControllerExtensibility.Infrastructure {

public class CustomActionInvoker : IActionInvoker {

public bool InvokeAction(ControllerContext controllerContext,
                string actionName) {

if (actionName == "Index") {
                controllerContext.HttpContext.
                    Response.Write("This is output from the Index action");
                return true;
            } else {
                return false;
            }
        }
    }
}
```

此操作调用器并不关心控制器类中的方法。实际上，它自行处理操作。如果请求是针对 `Index` 操作的，则调用器会直接将消息写入 `Response`。如果请求是针对任何其他操作的，则返回 `false`，这会导致向用户显示 404 未找到错误。

与控制器关联的操作调用器是通过 `Controller.ActionInvoker` 属性获取的。这意味着同一应用程序中的不同控制器可以使用不同的操作调用器。为了演示这一点，我向示例项目添加了一个名为 `ActionInvoker` 的新控制器，其定义见清单 19-14。

***清单 19-14***. `ActionInvokerController.cs` 文件的内容

```
using ControllerExtensibility.Infrastructure;
using System.Web.Mvc;

namespace ControllerExtensibility.Controllers {

public class ActionInvokerController : Controller {
        public ActionInvokerController() {
            this.ActionInvoker = new CustomActionInvoker();
        }
    }
}
```

此控制器中没有操作方法。它依赖操作调用器来处理请求。您可以通过启动应用程序并导航到 `/ActionInvoker/Index` URL 来了解其工作原理。自定义操作调用器将生成如图 19-4 所示的响应。如果您导航到针对同一控制器上任何其他操作的 URL，您将看到 404 错误页面。

![9781430265290_Fig19-04.jpg](img/9781430265290_Fig19-04.jpg)

图 19-4. 自定义操作调用器的效果

我并不是建议您实现自己的操作调用器。而且，如果您确实要这样做，我也不建议您遵循这种方法。为什么？首先，内置支持具有一些有用的功能，您很快就会看到。其次，该示例存在一些问题：缺乏可扩展性、职责分离不佳，以及缺乏对任何视图的支持。但该示例展示了 MVC 框架是如何组合在一起的，并再次证明了请求处理管道的几乎每个方面都可以被自定义或完全替换。

## 使用内置操作调用器

内置操作调用器，即 `ControllerActionInvoker` 类，拥有一些用于将请求匹配到操作的复杂技术。并且，与我上一节中的实现不同，默认操作调用器对方法进行操作。要符合操作的条件，方法必须满足以下标准：

*   方法必须是公共的。
*   方法*不能*是静态的。
*   方法*不能*存在于 `System.Web.Mvc.Controller` 或其任何基类中。
*   方法*不能*具有特殊名称。

前两个标准非常简单。对于下一个标准，排除 `Controller` 类或其基类中存在的任何方法，意味着 `ToString` 和 `GetHashCode` 等方法被排除，实现 `IController` 接口的方法也被排除。这是合理的，因为控制器的内部工作方式不应暴露给外部世界。最后一个标准意味着构造函数、属性和事件访问器被排除。实际上，任何具有来自 `System.Reflection.MethodBase` 的 `IsSpecialName` 标志的类成员都不会用于处理操作。

![image](img/sq.jpg) **注意** 具有泛型参数的方法（例如 `MyMethod<T>()`）满足所有标准，但如果您尝试调用此类方法来处理请求，MVC 框架将抛出异常。

默认情况下，`ControllerActionInvoker` 会查找与请求的操作同名的方法。因此，例如，如果路由系统生成的操作值是 `Index`，那么 `ControllerActionInvoker` 将查找一个名为 `Index` 且符合操作条件的方法。如果找到这样的方法，它将被调用来处理请求。这种行为在绝大多数情况下正是您想要的，但正如您所料，MVC 框架提供了一些机会来微调此过程。

### 使用自定义操作名称

通常，操作方法的名称决定了它所代表的操作。`Index` 操作方法服务于对 `Index` 操作的请求。您可以使用 `ActionName` 属性覆盖此行为，我已将其应用于 `Customer` 控制器，如清单 19-15 所示。

***清单 19-15***. 在 `CustomerController.cs` 文件中使用自定义操作名称

```
using System.Web.Mvc;
using ControllerExtensibility.Models;

namespace ControllerExtensibility.Controllers {
    public class CustomerController : Controller {

public ViewResult Index() {
            return View("Result", new Result {
                ControllerName = "Customer",
                ActionName = "Index"
            });
        }

[ActionName("Enumerate")]
        public ViewResult List() {
            return View("Result", new Result {
                ControllerName = "Customer",
                ActionName = "List"
            });
        }
    }
}
```

在此清单中，我将该属性应用于 `List` 方法，并传入参数值 `Enumerate`。当操作调用器收到对 `Enumerate` 操作的请求时，它将使用 `List` 方法来处理该请求。您可以通过启动应用程序并导航到 `/Customer/Enumerate` URL 来查看 `ActionName` 属性的效果。您可以看到，浏览器在图 19-5 中显示的结果来自 `List` 方法。

![9781430265290_Fig19-05.jpg](img/9781430265290_Fig19-05.jpg)

图 19-5. `ActionName` 属性的效果

应用该属性会覆盖操作的名称。这意味着直接针对 `List` 方法的 URL 将不再有效，如图 19-6 所示。

![9781430265290_Fig19-06.jpg](img/9781430265290_Fig19-06.jpg)

图 19-6. 在已应用 `ActionName` 属性时使用方法名称作为操作

您可能希望以这种方式覆盖方法名称的主要原因有两个：

*   您可以接受一个在 C# 方法名称中不合法的操作名称（例如，`[ActionName("User-Registration")]`）。
*   如果您希望有两个不同的 C# 方法，它们接受相同的参数集并应处理相同的操作名称，但针对不同的 HTTP 请求类型（例如，一个带有 `[HttpGet]`，另一个带有 `[HttpPost]`），您可以给这些方法不同的 C# 名称以满足编译器要求，然后使用 `[ActionName]` 将它们都映射到同一个操作名称。

### 使用操作方法选择

控制器中经常包含多个同名的操作。这可能是因为有多个方法，每个方法具有不同的参数，或者因为您使用了 `ActionName` 属性，使得多个方法代表同一个操作。



在这些情况下，MVC 框架需要一些帮助来选择处理请求的适当操作。实现这一点的机制称为*操作方法选择*。它允许你定义某个操作愿意处理的请求类型。在构建 SportsStore 应用时，当你使用 `HttpPost` 属性限制某个操作时，你已经看到了操作方法选择的一个示例。我在 `Cart` 控制器中有两个名为 `Checkout` 的方法，并使用 `HttpPost` 属性来指示其中一个方法仅用于 HTTP POST 请求，如清单 19-16 所示。

**清单 19-16**。使用 `HttpPost` 属性

```
using System.Linq;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Models;

namespace SportsStore.WebUI.Controllers {

public class CartController : Controller {
        private IProductRepository repository;
        private IOrderProcessor orderProcessor;

public CartController(IProductRepository repo, IOrderProcessor proc) {
            repository = repo;
            orderProcessor = proc;
        }

// ...为简洁起见，省略了其他操作方法...

public ViewResult Checkout() {
            return View(new ShippingDetails());
        }

[HttpPost]
        public ViewResult Checkout(Cart cart, ShippingDetails shippingDetails) {
            if (cart.Lines.Count() == 0) {
                ModelState.AddModelError("", "抱歉，您的购物车是空的！");
            }

if (ModelState.IsValid) {
                orderProcessor.ProcessOrder(cart, shippingDetails);
                cart.Clear();
                return View("Completed");
            } else {
                return View(shippingDetails);
            }
        }
    }
}
```

操作调用器使用操作方法选择器来解决选择操作时的歧义。在清单 19-16 中，有两个 `Checkout` 操作的候选方法。调用器会优先考虑带有选择器的操作。在这种情况下，会评估 `HttpPost` 选择器，以确定是否可以处理该请求。如果可以，则将使用此方法。如果不行，则将使用*另一个*没有该属性的方法。

有一些内置属性可作为不同类型 HTTP 请求的选择器：`HttpPost` 用于 POST 请求，`HttpGet` 用于 GET 请求，`HttpPut` 用于 PUT 请求，等等。另一个内置属性是 `NonAction`，它向操作调用器指示，一个原本会被视为有效操作方法的方法不应被使用。你可以在清单 19-17 中看到我如何应用 `NonAction` 属性，我在 `Customer` 控制器中定义了一个新的操作方法。

**清单 19-17**。在 `CustomerController.cs` 文件中使用 `NonAction` 选择器

```
using System.Web.Mvc;
using ControllerExtensibility.Models;

namespace ControllerExtensibility.Controllers {
    public class CustomerController : Controller {

public ViewResult Index() {
            return View("Result", new Result {
                ControllerName = "Customer",
                ActionName = "Index"
            });
        }

[ActionName("Enumerate")]
        public ViewResult List() {
            return View("Result", new Result {
                ControllerName = "Customer",
                ActionName = "List"
            });
        }

[NonAction]
        public ActionResult MyAction() {
            return View();
        }
    }
}
```

清单中的 `MyAction` 方法将不被视为操作方法，即使它满足调用器查找的所有条件。这对于确保你不会将控制器类的工作方式暴露为操作非常有用。当然，通常此类方法应简单地标记为 `private`，这将阻止它们被作为操作调用；然而，如果出于某种原因你必须将此类方法标记为 `public`，那么 `[NonAction]` 就很有用。针对 `NonAction` 方法的 URL 请求将生成 404—未找到错误，如图 19-7 所示。

![9781430265290_Fig19-07.jpg](img/9781430265290_Fig19-07.jpg)

图 19-7。请求针对 `NonAction` 方法的 URL 的效果

## 创建自定义操作方法选择器

操作方法选择器派生自 `ActionMethodSelectorAttribute` 类，如清单 19-18 所示。

**清单 19-18**。`ActionMethodSelectorAttribute` 类

```
using System.Reflection;

namespace System.Web.Mvc {
    [AttributeUsage(AttributeTargets.Method, AllowMultiple = false, Inherited = true)]
    public abstract class ActionMethodSelectorAttribute : Attribute {

public abstract bool IsValidForRequest(ControllerContext controllerContext,
            MethodInfo methodInfo);
    }
}
```

`ActionMethodSelectorAttribute` 是抽象的，并定义了一个抽象方法：`IsValidForRequest`。此方法的参数是一个 `ControllerContext` 对象（允许你检查请求）和一个 `MethodInfo` 对象（可用于获取有关应用了选择器的方法的信息）。如果该方法能够处理请求，则从 `IsValidForRequest` 返回 `true`，否则返回 `false`。我在一个类文件 `LocalAttribute.cs` 中创建了一个简单的自定义操作方法选择器，并将其添加到示例项目的 `Infrastructure` 文件夹中，如清单 19-19 所示。

**清单 19-19**。`LocalAttribute.cs` 文件的内容

```
using System.Reflection;
using System.Web.Mvc;

namespace ControllerExtensibility.Infrastructure {
    public class LocalAttribute : ActionMethodSelectorAttribute {

public override bool IsValidForRequest(ControllerContext controllerContext,
                MethodInfo methodInfo) {
            return controllerContext.HttpContext.Request.IsLocal;
        }
    }
}
```

我重写了 `IsValidForRequest` 方法，使其在请求源自本地计算机时返回 `true`。为了演示自定义操作方法选择器，我在示例项目中创建了一个 `Home` 控制器，如清单 19-20 所示。

**清单 19-20**。`HomeController.cs` 文件的内容

```
using System.Web.Mvc;
using ControllerExtensibility.Infrastructure;
using ControllerExtensibility.Models;

namespace ControllerExtensibility.Controllers {
    public class HomeController : Controller {

public ActionResult Index() {
            return View("Result", new Result {
                ControllerName = "Home", ActionName = "Index"
            });
        }

[ActionName("Index")]
        public ActionResult LocalIndex() {
            return View("Result", new Result {
                ControllerName = "Home", ActionName = "LocalIndex"
            });
        }
    }
}
```

我使用了 `ActionName` 属性来创建一个存在两个 `Index` 操作方法的情况。此时，当收到对 `/Home/Index` URL 的请求时，操作调用器无法确定应使用哪一个，并且会在收到此类请求时生成如图 19-8 所示的错误。

![9781430265290_Fig19-08.jpg](img/9781430265290_Fig19-08.jpg)



图 19-8. 当操作方法名称存在歧义时显示的错误

为了解决这种情况，我可以将自定义方法选择特性应用于其中一个有歧义的方法，如代码清单 19-21 所示。

**代码清单 19-21**. 将方法选择特性应用于`HomeController.cs`文件

```
...
[Local]
[ActionName("Index")]
public ActionResult LocalIndex() {
    return View("Result", new Result {
        ControllerName = "Home", ActionName = "LocalIndex"
    });
}
...
```

如果你重新启动应用程序，并从本地机器上运行的浏览器导航到根 URL，你会看到 MVC 框架会考虑方法选择特性，以解决控制器类中方法之间的歧义，如图 19-9 所示。

![9781430265290_Fig19-09.jpg](img/9781430265290_Fig19-09.jpg)

图 19-9. 使用方法选择特性解决操作方法歧义

## 操作方法消歧过程

现在你已经了解了操作方法选择器基类的内部机制，可以理解操作调用器如何选择操作方法。调用器从候选方法列表开始，这些候选方法是满足操作方法条件的控制器方法。然后它执行以下过程：

*   调用器会丢弃任何基于名称不匹配的方法。只有与目标操作同名或具有合适的 `ActionName` 特性的方法才会保留在列表中。
*   调用器会丢弃任何在当前请求中返回 `false` 的操作方法选择器特性的方法。
*   如果恰好剩下一个带有选择器的操作方法，那么这就是要使用的方法。如果存在多个带有选择器的方法，则会抛出异常，因为操作调用器无法在可用方法之间进行消歧。
*   如果没有带有选择器的操作方法，那么调用器会查看那些没有选择器的方法。如果恰好存在一个这样的方法，那么这就是要调用的方法。如果存在多个没有选择器的方法，则会抛出异常，因为调用器无法在它们之间做出选择。

## 处理未知操作

如果操作调用器无法找到要调用的操作方法，它会从其 `InvokeAction` 方法返回 `false`。当发生这种情况时，`Controller` 类会调用其 `HandleUnknownAction` 方法。默认情况下，此方法会向客户端返回 404 - 未找到响应。对于大多数应用程序来说，这是控制器能做的最有用的事情，但如果你想要执行特殊操作，可以在控制器类中重写此方法。代码清单 19-22 演示了在 `Home` 控制器中重写 `HandleUnknownAction` 方法。

**代码清单 19-22**. 在 `HomeController.cs` 文件中重写 `HandleUnknownAction` 方法

```
using System.Web.Mvc;
using ControllerExtensibility.Infrastructure;
using ControllerExtensibility.Models;

namespace ControllerExtensibility.Controllers {
    public class HomeController : Controller {

// ...为简洁起见，省略了其他操作方法...

protected override void HandleUnknownAction(string actionName) {
            Response.Write(string.Format("您请求了 {0} 操作", actionName));
        }
    }
}
```

如果你启动应用程序并导航到一个指向不存在的操作方法的 URL，你将看到如图 19-10 所示的响应。

![9781430265290_Fig19-10.jpg](img/9781430265290_Fig19-10.jpg)

图 19-10. 处理对不存在操作方法的请求

## 使用专用控制器提升性能

MVC 框架提供了两种特殊类型的控制器，它们可能会提升 MVC Web 应用程序的性能。与所有性能优化一样，这些控制器代表了某种权衡，要么在易用性上，要么在功能上有所减少。在接下来的章节中，我将演示这两种控制器，并概述它们的优点和缺点。

### 使用无会话控制器

默认情况下，控制器支持*会话状态*，可用于跨请求存储数据值，这使 MVC 程序员的工作更加轻松。创建和维护会话状态是一个复杂的过程。必须存储和检索数据，并且必须管理会话本身，以便它们能够适时过期。会话数据会消耗服务器内存或其他存储位置的空间，并且需要在多个 Web 服务器之间同步数据，这使得在服务器场上运行应用程序变得更加困难。

为了简化会话状态，ASP.NET 在给定时间内只会处理一个会话的一个查询。如果客户端发出多个重叠的请求，它们将被排队并由服务器顺序处理。这样做的好处是，你无需担心多个请求修改同一数据。缺点是，你可能无法获得期望的请求吞吐量。

并非所有控制器都需要会话状态功能。在这种情况下，你可以通过避免维护会话状态所涉及的工作来提升应用程序的性能。你可以通过使用*无会话控制器*来实现这一点。它们与常规控制器类似，但有两个例外：当它们用于处理请求时，MVC 框架不会加载或存储会话状态，并且可以同时处理重叠的请求。

### 在自定义 `IControllerFactory` 中管理会话状态

在本章开头，我向你展示了 `IControllerFactory` 接口包含一个名为 `GetControllerSessionBehavior` 的方法，该方法返回 `SessionStateBehavior` 枚举中的一个值。该枚举包含四个值，用于控制控制器的会话状态配置，如表 19-4 所述。

表 19-4. `SessionStateBehavior` 枚举的值

| 值 | 描述 |
| --- | --- |
| `Default` | 使用默认的 ASP.NET 行为，即从 `HttpContext` 确定会话状态配置。 |
| `Required` | 启用完整的读写会话状态。 |
| `ReadOnly` | 启用只读会话状态。 |
| `Disabled` | 完全禁用会话状态。 |

一个直接实现 `IControllerFactory` 接口的控制器工厂，通过从 `GetControllerSessionBehavior` 方法返回 `SessionStateBehavior` 值来设置控制器的会话状态行为。该方法的参数是一个 `RequestContext` 对象和一个包含控制器名称的字符串。你可以返回表中所示的四个值中的任何一个，并且可以为不同的控制器返回不同的值。作为演示，我修改了本章前面创建的 `CustomControllerFactory` 类中 `GetControllerSessionBehavior` 方法的实现，如代码清单 19-23 所示。

**代码清单 19-23**. 在 `CustomControllerFactory.cs` 文件中为控制器定义会话状态行为

```
...
public SessionStateBehavior GetControllerSessionBehavior(RequestContext
        requestContext, string controllerName) {
    switch (controllerName) {
        case "Home":
            return SessionStateBehavior.ReadOnly;
        case "Product":
            return SessionStateBehavior.Required;
        default:
            return SessionStateBehavior.Default;
    }
}
...
```

### 使用 `DefaultControllerFactory` 管理会话状态



