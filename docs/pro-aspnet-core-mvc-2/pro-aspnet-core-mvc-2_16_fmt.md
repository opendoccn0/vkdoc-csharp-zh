# 授权过滤器

`OnAuthorizationAsync`方法被调用，以便过滤器可以授权请求。无论使用哪个接口，过滤器都会通过`AuthorizationFilterContext`对象接收描述请求的上下文数据，该对象派生自`FilterContext`类，并添加了一个重要属性，如表 19-5 所述。

**表 19-5. `AuthorizationFilterContext`属性**

| 名称 | 描述 |
| --- | --- |
| `Result` | 当请求不符合应用程序的授权策略时，授权过滤器会设置此`IActionResult`属性。如果设置了此属性，则 MVC 会渲染`IActionResult`，而不是调用操作方法。 |

## 创建授权过滤器

为了演示授权过滤器的工作原理，我在示例项目中创建了一个`Infrastructure`文件夹，添加了一个名为`HttpsOnlyAttribute.cs`的类文件，并用它来定义清单 19-10 中所示的过滤器。

```
using System;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
namespace Filters.Infrastructure {
public class HttpsOnlyAttribute : Attribute, IAuthorizationFilter {
public void OnAuthorization(AuthorizationFilterContext context) {
if (!context.HttpContext.Request.IsHttps) {
context.Result =
new StatusCodeResult(StatusCodes.Status403Forbidden);
}
}
}
}
```

**清单 19-10. `Infrastructure`文件夹中`HttpsOnlyAttribute.cs`文件的内容**

如果请求符合授权策略，授权过滤器不执行任何操作，这种不作为允许 MVC 继续执行下一个过滤器，并最终执行操作方法。

> **注意**
> 可用于限制对特定用户和组访问的`Authorize`属性，以前是作为过滤器实现的，但在 ASP.NET Core MVC 中已不再如此。`Authorize`属性仍在使用，但其工作方式不同。在幕后，使用全局过滤器（我将在本章后面描述全局过滤器）来检测`Authorize`属性并强制执行由 ASP.NET Core Identity 系统定义的策略，但`Authorize`属性不是过滤器，也不实现`IAuthorizationFilter`接口。我将在第 29 章中描述如何使用 ASP.NET Core Identity 和`Authorize`属性。

如果出现问题，过滤器会设置传递给`OnAuthorization`方法的`AuthorizationFilterContext`对象的`Result`属性。这会阻止进一步执行，并向 MVC 提供要返回给客户端的结果。在清单中，我的`HttpsOnlyAttribute`类检查`HttpRequest`上下文对象的`IsHttps`属性，如果请求未使用 HTTPS，则设置`Result`属性以中断执行。清单 19-11 显示了应用于`Home`控制器的新过滤器。

```
using Microsoft.AspNetCore.Mvc;
using Filters.Infrastructure;
namespace Filters.Controllers {
[HttpsOnly]
public class HomeController : Controller {
public ViewResult Index() => View("Message",
"This is the Index action on the Home controller");
public ViewResult SecondAction() => View("Message",
"This is the SecondAction action on the Home controller");
}
}
```

**清单 19-11. 在`Controllers`文件夹中的`HomeController.cs`文件中应用自定义过滤器**

此过滤器重新创建了我在清单 19-7 的操作方法中包含的功能。在实际项目中，这不如像内置的`RequireHttps`过滤器那样进行重定向有用，因为用户不会理解 403 状态码的含义，但它确实提供了一个关于授权过滤器如何工作的有用示例。

## 单元测试过滤器

单元测试过滤器的大部分工作是设置传递给过滤器方法的上下文对象。所需的模拟量取决于过滤器使用的上下文信息。例如，以下是清单 19-10 中`HttpsOnly`过滤器的单元测试：

```
using System.Linq;
using Filters.Infrastructure;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Abstractions;
using Microsoft.AspNetCore.Mvc.Filters;
using Moq;
using Xunit;
namespace Tests {
public class FilterTests {
[Fact]
public void TestHttpsFilter() {
// Arrange
var httpRequest = new Mock<HttpRequest>();
httpRequest.SetupSequence(m => m.IsHttps).Returns(true)
.Returns(false);
var httpContext = new Mock<HttpContext>();
httpContext.SetupGet(m => m.Request).Returns(httpRequest.Object);
var actionContext = new ActionContext(httpContext.Object,
new Microsoft.AspNetCore.Routing.RouteData(),
new ActionDescriptor());
var authContext = new AuthorizationFilterContext(actionContext,
Enumerable.Empty<IFilterMetadata>().ToList());
HttpsOnlyAttribute filter = new HttpsOnlyAttribute();
// Act and Assert
filter.OnAuthorization(authContext);
Assert.Null(authContext.Result);
filter.OnAuthorization(authContext);
Assert.IsType(typeof(StatusCodeResult), authContext.Result);
Assert.Equal(StatusCodes.Status403Forbidden,
(authContext.Result as StatusCodeResult).StatusCode);
}
}
}
```

我首先模拟`HttpRequest`和`HttpContext`上下文对象，这使我能够呈现带或不带 HTTPS 的请求。我想测试这两种情况，如下所示：

```
...
httpRequest.SetupSequence(m => m.IsHttps).Returns(true).Returns(false);
...
```

此语句设置`HttpRequest.IsHttps`属性，使其返回一个值序列：该属性在第一次读取时返回`true`，在第二次读取时返回`false`。一旦我有了`HttpContext`对象，我就可以用它来创建`ActionContext`对象，这使我能够创建进行单元测试所需的`AuthorizationContext`对象。通过检查`AuthorizationFilterContext`对象的`Result`属性，我测试过滤器如何响应非 HTTPS 请求，然后测试 HTTP 请求时会发生什么。设置`AuthorizationFilterContext`对象需要许多类型，它们依赖于许多 ASP.NET Core 和 MVC 命名空间，但一旦你有了上下文对象，编写测试的其余部分就相对简单了。

## 使用操作过滤器

理解操作过滤器的最佳方式是查看定义它们的接口。以下是`IActionFilter`接口：

# 操作过滤器

当操作过滤器应用于操作方法时，`OnActionExecuting`方法恰好在调用操作方法之前被调用，而`OnActionExecuted`方法恰好在之后被调用。操作过滤器通过两个不同的上下文类接收上下文数据：用于`OnActionExecuting`方法的`ActionExecutingContext`和用于`OnActionExecuted`方法的`ActionExecutedContext`。这两个上下文类都扩展了我在表 19-4 中描述的`FilterContext`类。

## `ActionExecutingContext` 属性

`ActionExecutingContext`类用于描述即将被调用的操作，它定义了表 19-6 中描述的附加属性。

**表 19-6. `ActionExecutingContext`属性**

| 名称 | 描述 |
| --- | --- |
| `Controller` | 此属性返回其操作方法即将被调用的控制器。（操作方法的详细信息可通过从基类继承的`ActionDescriptor`属性获得。） |
| `ActionArguments` | 此属性返回一个字典，其中包含将传递给操作方法（按名称索引）的参数。过滤器可以插入、删除或更改这些参数。 |
| `Result` | 如果过滤器将`IActionResult`赋值给此属性，则请求处理过程将被短路，并且将使用该操作结果来生成对客户端的响应，而无需调用操作方法。 |

## `ActionExecutedContext` 属性

`ActionExecutedContext`类用于表示已执行的操作，并定义了表 19-7 中描述的属性。

**表 19-7. `ActionExecutedContext`属性**

| 名称 | 描述 |
| --- | --- |
| `Controller` | 此属性返回将调用其操作方法的`Controller`对象。 |
| `Canceled` | 此`bool`属性在另一个操作过滤器通过将操作结果赋值给`ActionExecutingContext`对象的`Result`属性而短路请求处理过程时，被设置为`true`。 |
| `Exception` | 此属性包含操作方法抛出的任何`Exception`。 |
| `ExceptionDispatchInfo` | 此方法返回一个`ExceptionDispatchInfo`对象，该对象包含操作方法抛出的任何异常的堆栈跟踪详细信息。 |
| `ExceptionHandled` | 将此属性设置为`true`表示过滤器已处理该异常，该异常将不会进一步传播。 |
| `Result` | 此属性返回操作方法返回的`IActionResult`。过滤器可以根据需要更改或替换操作结果。 |

## 创建操作过滤器

操作过滤器是一种通用工具，可用于实现应用程序中的任何横切关注点。操作过滤器可用于在调用操作之前中断请求过程，以及在执行操作之后更改结果。创建操作过滤器的最简单方法是从`ActionFilterAttribute`类派生一个类，该类实现了`IActionFilter`接口。为了演示，我在`Infrastructure`文件夹中添加了一个名为`ProfileAttribute.cs`的类文件，并使用它来定义清单 19-12 中所示的过滤器。

```csharp
using System.Diagnostics;
using System.Text;
using Microsoft.AspNetCore.Mvc.Filters;

namespace Filters.Infrastructure {
    public class ProfileAttribute : ActionFilterAttribute {
        private Stopwatch timer;

        public override void OnActionExecuting(ActionExecutingContext context) {
            timer = Stopwatch.StartNew();
        }

        public override void OnActionExecuted(ActionExecutedContext context) {
            timer.Stop();
            string result = "Elapsed time: "
                + $"{timer.Elapsed.TotalMilliseconds} ms";
            byte[] bytes = Encoding.ASCII.GetBytes(result);
            context.HttpContext.Response.Body.Write(bytes, 0, bytes.Length);
        }
    }
}
```

*清单 19-12. Infrastructure 文件夹中 ProfileAttribute.cs 文件的内容*

在清单中，我使用`Stopwatch`对象来测量操作方法执行所需的毫秒数，方法是在`OnActionExecuting`方法中启动计时器，并在`OnActionExecuted`方法中停止它。为了记录结果，我使用上下文对象获取`HttpResponse`，并在响应中包含一个简单的 HTML 片段。

清单 19-13 显示了应用于`Home`控制器的`Profile`属性。（我还移除了之前的过滤器，以便通过标准 HTTP 的请求将被接受。）

> **提示**
>
> 一个奇怪的特性是，控制器本身也是操作过滤器。`Controller`基类实现了`IActionFilter`和`IAsyncActionFilter`接口，这意味着您可以重写这些接口定义的方法来创建操作过滤器功能。对于 POCO 控制器，MVC 会检查类并查看它们是否实现了任一操作过滤器接口，并自动将它们用作操作过滤器。

```csharp
using Microsoft.AspNetCore.Mvc;
using Filters.Infrastructure;

namespace Filters.Controllers {
    [Profile]
    public class HomeController : Controller {
        public ViewResult Index() => View("Message",
            "This is the Index action on the Home controller");

        public ViewResult SecondAction() => View("Message",
            "This is the SecondAction action on the Home controller");
    }
}
```

*清单 19-13. 在 Controllers 文件夹的 HomeController.cs 文件中应用过滤器*

如果您运行该应用程序，您将看到如图 19-4 所示的消息。您看到的毫秒数将根据开发机器的速度而有所不同。

![A338050_7_En_19_Fig4_HTML.jpg](img/A338050_7_En_19_Fig4_HTML.jpg)

*图 19-4. 使用操作过滤器*

> **注意**
>
> 直接将 HTML 片段写入响应依赖于浏览器对格式错误的 HTML 文档的容忍度：我在过滤器中生成的`div`元素出现在响应正文的开头，位于指示 Razor 视图生成的 HTML 文档开始的`DOCTYPE`和`html`元素之前。这种技术是有效的，并且对于生成诊断信息很有用，但您不应在生产功能中依赖它。

## 创建异步操作过滤器

`IAsyncActionFilter`接口用于定义异步操作的操作过滤器。以下是该接口的定义：

```csharp
using System.Threading.Tasks;

namespace Microsoft.AspNetCore.Mvc.Filters {
    public interface IAsyncActionFilter : IFilterMetadata {
        Task OnActionExecutionAsync(ActionExecutingContext context,
            ActionExecutionDelegate next);
    }
}
```

有一个单一方法依赖于任务延续，以允许过滤器在操作方法执行之前和之后运行。清单 19-14 显示了在`Profile`过滤器中使用`OnActionExecutionAsync`方法。

```csharp
using System.Diagnostics;
using System.Text;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc.Filters;

namespace Filters.Infrastructure {
    public class ProfileAttribute : ActionFilterAttribute {
        public override async Task OnActionExecutionAsync(
            ActionExecutingContext context,
            ActionExecutionDelegate next) {
            Stopwatch timer = Stopwatch.StartNew();
            await next();
            timer.Stop();
            string result = "Elapsed time: "
                + $"{timer.Elapsed.TotalMilliseconds} ms";
            byte[] bytes = Encoding.ASCII.GetBytes(result);
            await context.HttpContext.Response.Body.WriteAsync(bytes,
                0, bytes.Length);
        }
    }
}
```

*清单 19-14. 在 Infrastructure 文件夹的 ProfileAttribute.cs 文件中创建异步操作过滤器*

`ActionExecutingContext`对象为过滤器提供上下文数据，而`ActionExecutionDelegate`对象表示要执行的操作方法（或下一个过滤器）。过滤器在调用委托之前执行其准备工作，然后在委托完成时完成其工作。委托返回一个`Task`，这就是我在清单中使用`await`关键字的原因。

## 使用结果过滤器

结果过滤器在 MVC 处理由操作方法返回的操作结果之前和之后应用。结果过滤器能够更改或替换操作结果，或者完全取消请求（即使操作方法已被调用）。以下是定义结果过滤器的`IResultFilter`接口：

```csharp
namespace Microsoft.AspNetCore.Mvc.Filters {
    public interface IResultFilter : IFilterMetadata {
        void OnResultExecuting(ResultExecutingContext context);
        void OnResultExecuted(ResultExecutedContext context);
    }
}
```

结果过滤器遵循与操作过滤器相同的模式。`OnResultExecuting`方法在处理由操作方法产生的操作结果之前被调用，并通过`ResultExecutingContext`对象提供上下文信息。`ResultExecutingContext`类派生自`FilterContext`，并定义了表 19-8 中描述的附加属性。

### 表 19-8. `ResultExecutingContext` 属性

| 名称 | 描述 |
| --- | --- |
| `Controller` | 此属性返回已执行操作方法所属的控制器。 |
| `Cancel` | 将此 `bool` 属性设置为 `true` 将阻止处理操作结果以生成响应。 |
| `Result` | 此属性返回操作方法返回的 `IActionResult` 对象。 |

MVC 处理完操作结果后，会调用 `OnResultExecuted` 方法，并通过 `ResultExecutedContext` 类的实例提供上下文数据。该类除了继承自 `FilterContext` 的属性外，还定义了表 19-9 中所示的属性。

### 表 19-9. `ResultExecutedContext` 属性

| 名称 | 描述 |
| --- | --- |
| `Controller` | 此属性返回已执行操作方法所属的控制器。 |
| `Canceled` | 此 `bool` 属性指示请求是否已被取消。 |
| `Exception` | 此属性包含操作方法抛出的任何 `Exception`。 |
| `ExceptionDispatchInfo` | 此方法返回一个 `ExceptionDispatchInfo` 对象，其中包含操作方法抛出的任何异常的堆栈跟踪详细信息。 |
| `ExceptionHandled` | 将此属性设置为 `true` 表示筛选器已处理该异常，该异常将不会进一步传播。 |
| `Result` | 此属性返回用于向客户端生成响应的 `IActionResult` 对象。 |

### 创建结果筛选器

`ResultFilterAttribute` 类实现了结果筛选器接口，并提供了创建可作为特性应用的结果筛选器的最简单方法。为了演示结果筛选器的工作原理，我在 `Infrastructure` 文件夹中添加了一个名为 `ViewResultDetailsAttribute.cs` 的类文件，并使用它来定义清单 19-15 中所示的筛选器。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
namespace Filters.Infrastructure {
public class ViewResultDetailsAttribute : ResultFilterAttribute {
public override void OnResultExecuting(ResultExecutingContext context) {
Dictionary dict = new Dictionary {
["Result Type"] = context.Result.GetType().Name,
};
ViewResult vr;
if ((vr = context.Result as ViewResult) != null) {
dict["View Name"] = vr.ViewName;
dict["Model Type"] = vr.ViewData.Model.GetType().Name;
dict["Model Data"] = vr.ViewData.Model.ToString();
}
context.Result = new ViewResult {
ViewName = "Message",
ViewData = new ViewDataDictionary(
new EmptyModelMetadataProvider(),
new ModelStateDictionary()) { Model = dict }
};
}
}
}
```

*清单 19-15. `Infrastructure` 文件夹中 `ViewResultDetailsAttribute.cs` 文件的内容*

此类仅重写了 `OnResultExecuting` 方法，并使用上下文对象更改用于向客户端生成响应的操作结果。该筛选器创建一个 `ViewResult` 对象，该对象使用包含简单诊断信息的字典作为视图模型来渲染 `Message` 视图。

`OnResultExecuting` 方法在操作方法生成操作结果之后、但在处理该结果以生成响应之前被调用。更改上下文对象的 `Result` 属性值，使我能够从应用了筛选器的操作方法提供不同类型的结果。清单 19-16 显示了应用于 `Home` 控制器的结果筛选器。

## 创建异步结果筛选器

`IAsyncResultFilter` 接口可用于创建异步结果筛选器。以下是该接口的定义：

```csharp
using System.Threading.Tasks;
namespace Microsoft.AspNetCore.Mvc.Filters {
public interface IAsyncResultFilter : IFilterMetadata {
Task OnResultExecutionAsync(ResultExecutingContext context,
ResultExecutionDelegate next);
}
}
```

此接口与异步操作筛选器的接口类似。在清单 19-17 中，我重写了 `ViewResultDetailsAttribute` 类以实现 `IAsyncResultFilter` 接口。

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
namespace Filters.Infrastructure {
public class ViewResultDetailsAttribute : ResultFilterAttribute {
public override async Task OnResultExecutionAsync(
ResultExecutingContext context,
ResultExecutionDelegate next) {
Dictionary dict = new Dictionary {
["Result Type"] = context.Result.GetType().Name,
};
ViewResult vr;
if ((vr = context.Result as ViewResult) != null) {
dict["View Name"] = vr.ViewName;
dict["Model Type"] = vr.ViewData.Model.GetType().Name;
dict["Model Data"] = vr.ViewData.Model.ToString();
}
context.Result = new ViewResult {
ViewName = "Message",
ViewData = new ViewDataDictionary(
new EmptyModelMetadataProvider(),
new ModelStateDictionary()) {
Model = dict
}
};
await next();
}
}
}
```

**清单 19-17.** 在 `Infrastructure` 文件夹的 `ViewResultDetailsAttribute.cs` 文件中创建异步筛选器

请注意，我有责任调用作为参数传递给 `OnResultExecutionAsync` 方法的委托。如果我不调用该委托，请求处理管道将无法完成，操作结果也不会被渲染。

## 创建混合操作/结果筛选器

区分请求处理的操作阶段和结果阶段并不总是有帮助的。这可能是因为您希望将两个阶段视为一个步骤，或者因为您的筛选器响应操作的执行方式，但通过干预结果来实现。能够创建一个既是操作筛选器又是结果筛选器，并且能够在每个阶段执行工作的筛选器，这可能会很有用。

这是一个非常常见的需求，因此 `ActionFilterAttribute` 类实现了这两种筛选器的接口，这意味着您可以在单个特性中混合搭配筛选器类型。为了演示其工作原理，我在清单 19-18 中修改了 `ProfileAttribute` 类，使其将操作筛选器与结果筛选器结合起来。

```csharp
using System.Diagnostics;
using System.Text;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc.Filters;
namespace Filters.Infrastructure {
public class ProfileAttribute : ActionFilterAttribute {
private Stopwatch timer;
private double actionTime;
public override async Task OnActionExecutionAsync(
ActionExecutingContext context,
ActionExecutionDelegate next) {
timer = Stopwatch.StartNew();
await next();
actionTime = timer.Elapsed.TotalMilliseconds;
}
public override async Task OnResultExecutionAsync(
ResultExecutingContext context,
ResultExecutionDelegate next) {
await next();
timer.Stop();
string result = "Action time: "
+ $"{actionTime} msTotal time: "
+ $"{timer.Elapsed.TotalMilliseconds} ms";
byte[] bytes = Encoding.ASCII.GetBytes(result);
await context.HttpContext.Response.Body.WriteAsync(bytes,
0, bytes.Length);
}
}
}
```

**清单 19-18**：在 `Infrastructure` 文件夹的 `ProfileAttribute.cs` 文件中创建混合过滤器

我对两种类型的过滤器都使用了异步方法，但你可以混合搭配以获得所需的功能，因为这些方法的默认实现会调用其同步版本。在过滤器内部，我使用 `Stopwatch` 来测量处理操作所需的时间以及总耗时，并将结果写入响应。在清单 19-19 中，我将组合过滤器应用于 `Home` 控制器。

```csharp
using Microsoft.AspNetCore.Mvc;
using Filters.Infrastructure;
namespace Filters.Controllers {
[Profile]
[ViewResultDetails]
public class HomeController : Controller {
public ViewResult Index() => View("Message",
"This is the Index action on the Home controller");
public ViewResult SecondAction() => View("Message",
"This is the SecondAction action on the Home controller");
}
}
```

**清单 19-19**：在 `Controllers` 文件夹的 `HomeController.cs` 文件中应用混合过滤器

如果运行应用程序，你将看到类似于图 19-6 所示的输出。该输出出现在 `ViewResultDetails` 提供的内容之后，因为它是在结果过滤器的后处理阶段写入的，而不是像之前版本那样来自操作过滤器方法。

![A338050_7_En_19_Fig6_HTML.jpg](img/A338050_7_En_19_Fig6_HTML.jpg)

**图 19-6**：混合操作/结果过滤器的输出

## 使用异常过滤器

异常过滤器允许你响应异常，而无需在每个操作方法中编写 `try...catch` 块。异常过滤器可以应用于控制器类或操作方法。当操作方法或应用于该操作方法的操作/结果过滤器未处理异常时，会调用异常过滤器。（操作和结果过滤器可以通过将其上下文对象的 `ExceptionHandled` 属性设置为 `true` 来处理未处理的异常。）异常过滤器实现 `IExceptionFilter` 接口，其定义如下：

```csharp
namespace Microsoft.AspNetCore.Mvc.Filters {
public interface IExceptionFilter : IFilterMetadata {
void OnException(ExceptionContext context);
}
}
```

如果遇到未处理的异常，则会调用 `OnException` 方法。`IAsyncExceptionFilter` 接口可用于创建异步异常过滤器，这在需要使用异步 API 响应异常时非常有用。以下是异步接口的定义：

```csharp
using System.Threading.Tasks;
namespace Microsoft.AspNetCore.Mvc.Filters {
public interface IAsyncExceptionFilter : IFilterMetadata {
Task OnExceptionAsync(ExceptionContext context);
}
}
```

`OnExceptionAsync` 方法是 `IExceptionFilter` 接口中 `OnException` 方法的异步对应版本，在存在未处理异常时被调用。

对于这两个接口，上下文数据通过 `ExceptionContext` 类提供，该类派生自 `FilterContext`，并定义了表 19-10 中所示的附加属性。

**表 19-10**：`ExceptionContext` 属性

| 名称 | 描述 |
| --- | --- |
| `Exception` | 此属性包含抛出的任何 `Exception`。 |
| `ExceptionDispatchInfo` | 此方法返回一个 `ExceptionDispatchInfo` 对象，其中包含异常的堆栈跟踪详细信息。 |
| `ExceptionHandled` | 此 `bool` 属性用于指示异常是否已被处理。 |
| `Result` | 此属性设置将用于生成响应的 `IActionResult`。 |

### 创建异常过滤器

`ExceptionFilterAttribute` 类实现了两个异常过滤器接口，是创建过滤器以便作为属性应用的最简单方法。异常过滤器最常见的用途是为特定异常类型呈现自定义错误页面，以便向用户提供比标准错误处理功能更有用的信息。作为演示，我在 `Infrastructure` 文件夹中添加了一个名为 `RangeExceptionAttribute.cs` 的类文件，并使用它来定义清单 19-20 中所示的过滤器。

```csharp
using System;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
namespace Filters.Infrastructure {
public class RangeExceptionAttribute : ExceptionFilterAttribute {
public override void OnException(ExceptionContext context) {
if (context.Exception is ArgumentOutOfRangeException) {
context.Result = new ViewResult() {
ViewName = "Message",
ViewData = new ViewDataDictionary(
new EmptyModelMetadataProvider(),
new ModelStateDictionary()) {
Model = @"应用程序接收到的数据无法处理"
}
};
}
}
}
}
```

**清单 19-20**：`Infrastructure` 文件夹中 `RangeExceptionAttribute.cs` 文件的内容

此过滤器使用 `ExceptionContext` 对象获取未处理异常的类型，如果类型是 `ArgumentOutOfRangeException`，则创建一个向用户显示消息的操作结果。在清单 19-21 中，我向 `Home` 控制器添加了一个操作方法，并将异常过滤器应用于该方法。

```csharp
using Filters.Infrastructure;
using Microsoft.AspNetCore.Mvc;
using System;
namespace Filters.Controllers {
[Profile]
[ViewResultDetails]
[RangeException]
public class HomeController : Controller {
public ViewResult Index() => View("Message",
"This is the Index action on the Home controller");
public ViewResult SecondAction() => View("Message",
"This is the SecondAction action on the Home controller");
public ViewResult GenerateException(int? id) {
if (id == null) {
throw new ArgumentNullException(nameof(id));
} else if (id > 10) {
throw new ArgumentOutOfRangeException(nameof(id));
} else {
return View("Message", $"该值为 {id}");
}
}
}
}
```

**清单 19-21**：在 `Controllers` 文件夹的 `HomeController.cs` 文件中应用异常过滤器

`GenerateException` 操作方法依赖默认路由模式从请求 URL 接收可为空的 `int` 值。如果没有匹配的 URL 段，该方法会抛出 `ArgumentNullException`；如果其值大于 50，则抛出 `ArgumentOutOfRangeException`。如果存在值且在范围内，则操作方法返回一个 `ViewResult`。

您可以通过运行应用程序并请求 `/Home/GenerateException/100` URL 来测试异常过滤器。URL 的最后一段将超出操作方法预期的范围，从而抛出过滤器所处理的异常类型，并产生如图 19-7 所示的结果。如果您请求 `/Home/GenerateException`，则操作方法抛出的异常将不会被过滤器处理，而是使用默认的错误处理方式。

![A338050_7_En_19_Fig7_HTML.jpg](img/A338050_7_En_19_Fig7_HTML.jpg)

图 19-7. 使用异常过滤器

### 为过滤器使用依赖注入

当您从某个便捷特性类（例如 `ExceptionFilterAttribute`）派生过滤器时，MVC 会创建该过滤器类的新实例来处理每个请求。这是一种合理的方法，因为它避免了任何可能的重用或并发问题，并且能满足大多数开发者所需的过滤器类的要求。

另一种方法是使用依赖注入系统为过滤器选择不同的生命周期。在过滤器中使用依赖注入有两种不同的方法，我将在以下各节中介绍。

#### 解析过滤器依赖关系

第一种方法是使用依赖注入来管理过滤器的上下文数据，这允许不同类型的过滤器共享数据，或者允许单个过滤器与用于处理其他请求的自身实例共享数据。为了演示其工作原理，我在 `Infrastructure` 文件夹中添加了一个名为 `FilterDiagnostics.cs` 的类文件，并使用它定义了清单 19-22 中所示的接口和实现类。

```
using System.Collections.Generic;
namespace Filters.Infrastructure {
public interface IFilterDiagnostics {
IEnumerable Messages { get; }
void AddMessage(string message);
}
public class DefaultFilterDiagnostics : IFilterDiagnostics {
private List messages = new List();
public IEnumerable Messages => messages;
public void AddMessage(string message) =>
messages.Add(message);
}
}
```
清单 19-22. Infrastructure 文件夹中 FilterDiagnostics.cs 文件的内容

`IFilterDiagnostics` 接口定义了一个简单的模型，用于在过滤器执行期间收集诊断消息。`DefaultFilterDiagnostics` 类是我将使用的实现。在清单 19-23 中，我更新了 `Startup` 类，以使用新接口及其实现来配置服务提供程序。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Filters.Infrastructure;
namespace Filters {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddScoped();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```
清单 19-23. 在 Filters 文件夹的 Startup.cs 文件中配置服务提供程序

我使用了 `AddScoped` 扩展方法来配置服务提供程序，这意味着所有为处理单个请求而实例化的过滤器都将接收相同的 `DefaultFilterDiagnostics` 对象。这是在过滤器之间共享自定义上下文数据的基础。

### 创建具有依赖关系的过滤器

下一步是创建声明对 `IFilterDiagnostics` 接口具有依赖关系的过滤器。我在 `Infrastructure` 文件夹中创建了一个名为 `TimeFilter.cs` 的类文件，并使用它定义了清单 19-24 中所示的类。

```
using System.Diagnostics;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc.Filters;
namespace Filters.Infrastructure {
public class TimeFilter : IAsyncActionFilter, IAsyncResultFilter {
private Stopwatch timer;
private IFilterDiagnostics diagnostics;
public TimeFilter(IFilterDiagnostics diags) {
diagnostics = diags;
}
public async Task OnActionExecutionAsync(
ActionExecutingContext context,
ActionExecutionDelegate next) {
timer = Stopwatch.StartNew();
await next();
diagnostics.AddMessage($@"Action time:
{timer.Elapsed.TotalMilliseconds}");
}
public async Task OnResultExecutionAsync(
ResultExecutingContext context,
ResultExecutionDelegate next) {
await next();
timer.Stop();
diagnostics.AddMessage($@"Result time:
{timer.Elapsed.TotalMilliseconds}");
}
}
}
```
清单 19-24. Infrastructure 文件夹中 TimeFilter.cs 文件的内容

`TimeFilter` 是一个混合型操作/结果过滤器，它重新实现了之前示例中的计时器功能，但使用 `IFilterDiagnostics` 接口的实现来存储其计时信息。该接口被声明为构造函数参数，并在创建过滤器时由依赖注入系统提供。

请注意，`TimeFilter` 类直接实现了过滤器接口，而不是从便捷特性类派生。正如您将看到的，依赖依赖注入的过滤器是通过不同的特性应用的，并且不直接用于装饰控制器或操作。

为了演示过滤器如何使用依赖注入来共享上下文数据，我在 `Infrastructure` 文件夹中添加了一个名为 `DiagnosticsFilter.cs` 的类文件，并使用它创建了清单 19-25 中所示的过滤器。

```
using System.Text;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc.Filters;
namespace Filters.Infrastructure {
public class DiagnosticsFilter : IAsyncResultFilter {
private IFilterDiagnostics diagnostics;
public DiagnosticsFilter(IFilterDiagnostics diags) {
diagnostics = diags;
}
public async Task OnResultExecutionAsync(
ResultExecutingContext context,
ResultExecutionDelegate next) {
await next();
foreach (string message in diagnostics?.Messages) {
byte[] bytes = Encoding.ASCII
.GetBytes($"{message}");
await context.HttpContext.Response.Body
.WriteAsync(bytes, 0, bytes.Length);
}
}
}
}
```
清单 19-25. Infrastructure 文件夹中 DiagnosticsFilter.cs 文件的内容

`DiagnosticsFilter` 类是一个结果过滤器，它接收 `IFilterDiagnostics` 接口的实现作为构造函数参数，并将其包含的消息写入响应中。

## 应用过滤器

最后一步是将过滤器应用于控制器类。标准的 C# 特性不支持解析构造函数依赖关系，这就是为什么前面几节中的过滤器不是特性的原因。相反，应用了 `TypeFilter` 特性，并使用所需过滤器的类型进行配置，如清单 19-26 所示。

提示

我在清单 19-26 中应用过滤器的顺序很重要，我将在本章后面的“理解和更改过滤器顺序”部分中进行解释。

```csharp
using Microsoft.AspNetCore.Mvc;
using Filters.Infrastructure;
using System;
namespace Filters.Controllers {
[TypeFilter(typeof(DiagnosticsFilter))]
[TypeFilter(typeof(TimeFilter))]
public class HomeController : Controller {
public ViewResult Index() => View("Message",
"This is the Index action on the Home controller");
public ViewResult SecondAction() => View("Message",
"This is the SecondAction action on the Home controller");
public ViewResult GenerateException(int? id) {
if (id == null) {
throw new ArgumentNullException(nameof(id));
} else if (id > 10) {
throw new ArgumentOutOfRangeException(nameof(id));
} else {
return View("Message", $"The value is {id}");
}
}
}
}
```

**清单 19-26.** 在 `Controllers` 文件夹的 `HomeController.cs` 文件中应用具有依赖项的过滤器

`TypeFilter` 特性会为每个请求创建过滤器类的新实例，但通过依赖注入功能实现，这允许创建松散耦合的组件，并将用于解析依赖项的对象置于生命周期管理之下。

在本例中，这意味着清单 19-26 中应用的两个过滤器都将接收到相同的 `IFilterDiagnostics` 实现对象，因此 `TimeFilter` 类写入的消息将由 `DiagnosticsFilter` 类写入响应。图 19-8 展示了效果，您可以通过启动应用程序并请求默认 URL 来查看。

![A338050_7_En_19_Fig8_HTML.jpg](img/A338050_7_En_19_Fig8_HTML.jpg)

**图 19-8.** 使用具有依赖项的过滤器

## 管理过滤器生命周期

使用 `TypeFilter` 特性时，每个请求都会创建过滤器类的新实例。这与直接将过滤器作为特性应用的行为相同，区别在于 `TypeFilter` 特性允许过滤器类声明通过服务提供者解析的依赖项。

`ServiceFilter` 特性更进一步，它使用服务提供者来创建过滤器对象。这使得过滤器对象也可以置于生命周期管理之下。作为演示，在清单 19-27 中，我修改了 `TimeFilter` 类，使其保存所记录时间的简单平均值。

```csharp
using System.Collections.Concurrent;
using System.Diagnostics;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc.Filters;
namespace Filters.Infrastructure {
public class TimeFilter : IAsyncActionFilter, IAsyncResultFilter {
private ConcurrentQueue<double> actionTimes = new ConcurrentQueue<double>();
private ConcurrentQueue<double> resultTimes = new ConcurrentQueue<double>();
private IFilterDiagnostics diagnostics;
public TimeFilter(IFilterDiagnostics diags) {
diagnostics = diags;
}
public async Task OnActionExecutionAsync(
ActionExecutingContext context, ActionExecutionDelegate next) {
Stopwatch timer = Stopwatch.StartNew();
await next();
timer.Stop();
actionTimes.Enqueue(timer.Elapsed.TotalMilliseconds);
diagnostics.AddMessage($@"Action time:
{timer.Elapsed.TotalMilliseconds}
Average: {actionTimes.Average():F2}");
}
public async Task OnResultExecutionAsync(
ResultExecutingContext context, ResultExecutionDelegate next) {
Stopwatch timer = Stopwatch.StartNew();
await next();
timer.Stop();
resultTimes.Enqueue(timer.Elapsed.TotalMilliseconds);
diagnostics.AddMessage($@"Result time:
{timer.Elapsed.TotalMilliseconds}
Average: {resultTimes.Average():F2}");
}
}
}
```

**清单 19-27.** 在 `Infrastructure` 文件夹的 `TimeFilter.cs` 文件中保存平均值

该过滤器现在使用线程安全集合来存储其在请求处理的操作阶段和结果阶段记录的时间，并在每次被要求处理请求时使用单独的 `Stopwatch`。在清单 19-28 中，我在 `Startup` 类中将 `TimeFilter` 类注册为服务提供者的单例。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Filters.Infrastructure;
namespace Filters {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton<IFilterDiagnostics, FilterDiagnostics>();
services.AddSingleton<TimeFilter>();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```

**清单 19-28.** 在 `Filters` 文件夹的 `Startup.cs` 文件中配置服务提供者

请注意，我还更改了 `IFilterDiagnostics` 的生命周期，使其成为单例。如果我继续为每个请求创建新实例，那么单例 `TimeFilter` 将从 `DiagnosticsFilter` 接收到不同的 `IFilterDiagnostics` 对象，而 `DiagnosticsFilter` 仍通过 `TypeFilter` 特性实例化，并会为每个请求创建。

## 应用过滤器

最后一步是使用 `ServiceType` 特性将过滤器应用于控制器，如清单 19-29 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using Filters.Infrastructure;
using System;
namespace Filters.Controllers {
[TypeFilter(typeof(DiagnosticsFilter))]
[ServiceFilter(typeof(TimeFilter))]
public class HomeController : Controller {
public ViewResult Index() => View("Message",
"This is the Index action on the Home controller");
public ViewResult SecondAction() => View("Message",
"This is the SecondAction action on the Home controller");
public ViewResult GenerateException(int? id) {
if (id == null) {
throw new ArgumentNullException(nameof(id));
} else if (id > 10) {
throw new ArgumentOutOfRangeException(nameof(id));
} else {
return View("Message", $"The value is {id}");
}
}
}
}
```

**清单 19-29.** 在`Controllers`文件夹的`HomeController.cs`文件中应用过滤器

您可以通过运行应用程序并请求默认 URL 来查看效果。由于使用`IFilterDiagnostics`接口的单个实现对象来解析所有依赖项，因此显示的消息集会随着每个请求而累积，如图 19-9 所示。

![A338050_7_En_19_Fig9_HTML.jpg](img/A338050_7_En_19_Fig9_HTML.jpg)

**图 19-9.** 使用服务提供者管理过滤器生命周期

## 创建全局过滤器

在本章开头，我解释了可以将过滤器应用于控制器类，这样就不必将其应用于单个操作方法。全局过滤器更进一步，在`Startup`类中应用一次，并且顾名思义，它们会自动应用于应用程序中每个控制器的每个操作方法。任何过滤器都可以用作全局过滤器；为了演示，我在`Infrastructure`文件夹中创建了一个名为`ViewResultDiagnostics.cs`的类文件，并使用它来定义清单 19-30 中所示的过滤器。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
namespace Filters.Infrastructure {
public class ViewResultDiagnostics : IActionFilter {
private IFilterDiagnostics diagnostics;
public ViewResultDiagnostics(IFilterDiagnostics diags) {
diagnostics = diags;
}
public void OnActionExecuting(ActionExecutingContext context) {
// 不执行任何操作 - 此过滤器中未使用
}
public void OnActionExecuted(ActionExecutedContext context) {
ViewResult vr;
if ((vr = context.Result as ViewResult) != null) {
diagnostics.AddMessage($"视图名称: {vr.ViewName}");
diagnostics.AddMessage($@"模型类型:
{vr.ViewData.Model.GetType().Name}");
}
}
}
}
```

**清单 19-30.** `Infrastructure`文件夹中`ViewResultDiagnostics.cs`文件的内容

过滤器使用一个`IFilterDiagnostics`对象来存储关于`ViewResult`操作结果的视图名称和模型类型的消息。在清单 19-31 中，我全局应用了此过滤器，以及它依赖的`DiagnosticsFilter`类来写出诊断消息。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Filters.Infrastructure;
namespace Filters {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddScoped();
services.AddScoped();
services.AddScoped();
services.AddScoped();
services.AddMvc().AddMvcOptions(options => {
options.Filters.AddService(typeof(ViewResultDiagnostics));
options.Filters.AddService(typeof(DiagnosticsFilter));
});
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```

清单 19-31. 在`Filters`文件夹的`Startup.cs`文件中注册全局过滤器

全局过滤器是通过配置 MVC 服务包来设置的。在示例中，我使用了`MvcOptions.Filters.AddService`方法来全局注册过滤器。`AddService`方法接受一个.NET 类型，该类型将根据`ConfigureServices`方法中其他地方指定的生命周期规则进行实例化。我将其他过滤器类型的生命周期更改为作用域（scoped），以便为每个请求创建新实例。结果是，将为每个对每个控制器的请求创建并应用`ViewResultDiagnostics`和`DiagnosticsFilter`过滤器的新实例。

**提示**

你也可以使用`Add`方法而不是`AddService`方法来添加全局过滤器，这允许将过滤器对象注册为全局过滤器，而无需依赖依赖注入和服务提供程序。我将在下一节中使用`Add`方法。

我向`Controllers`文件夹添加了一个名为`GlobalController.cs`的类文件，并用它来定义清单 19-32 中所示的控制器。

```csharp
using Microsoft.AspNetCore.Mvc;
namespace Filters.Controllers {
public class GlobalController : Controller {
public ViewResult Index() => View("Message",
"This is the global controller");
}
}
```

清单 19-32. `Controllers`文件夹中`GlobalController.cs`文件的内容

没有过滤器应用于`Global`控制器，但如果你启动应用程序并请求`/global` URL，你将看到两个全局过滤器的输出，如图 19-10 所示。

![A338050_7_En_19_Fig10_HTML.jpg](img/A338050_7_En_19_Fig10_HTML.jpg)

图 19-10. 使用全局过滤器

## 理解并更改过滤器顺序

过滤器按特定顺序运行：授权、操作、然后结果。但如果存在多个给定类型的过滤器，则它们的应用顺序由应用这些过滤器的范围决定。为了演示这是如何工作的，我向`Infrastructure`文件夹添加了一个名为`MessageAttribute.cs`的类文件，并用它来定义清单 19-33 中所示的过滤器。

# ASP.NET Core 过滤器示例与顺序控制

```csharp
using System.Text;
using Microsoft.AspNetCore.Mvc.Filters;
namespace Filters.Infrastructure {
public class MessageAttribute : ResultFilterAttribute {
private string message;
public MessageAttribute(string msg) {
message = msg;
}
public override void OnResultExecuting(ResultExecutingContext context) {
WriteMessage(context, $"Before Result:{message}");
}
public override void OnResultExecuted(ResultExecutedContext context) {
WriteMessage(context, $"After Result:{message}");
}
private void WriteMessage(FilterContext context, string msg) {
byte[] bytes = Encoding.ASCII
.GetBytes($"{msg}");
context.HttpContext.Response
.Body.Write(bytes, 0, bytes.Length);
}
}
}
```

清单 19-33. Infrastructure 文件夹中 `MessageAttribute.cs` 文件的内容

这是一个结果过滤器，它在操作结果处理前后向响应写入 HTML 片段。过滤器写入的消息通过构造函数参数配置，该参数可以在作为属性应用时。在清单 19-34 中，我简化了 `Home` 控制器，并用 `Message` 过滤器的多个实例替换了之前示例中的过滤器。

```csharp
using Microsoft.AspNetCore.Mvc;
using Filters.Infrastructure;
namespace Filters.Controllers {
[Message("This is the Controller-Scoped Filter")]
public class HomeController : Controller {
[Message("This is the First Action-Scoped Filter")]
[Message("This is the Second Action-Scoped Filter")]
public ViewResult Index() => View("Message",
"This is the Index action on the Home controller");
}
}
```

清单 19-34. 在 Controllers 文件夹的 `HomeController.cs` 文件中应用过滤器

我已经更改了全局过滤器的集合，以便也使用 `Message` 过滤器，如清单 19-35 所示。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Filters.Infrastructure;
namespace Filters {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddScoped();
services.AddScoped();
services.AddScoped();
services.AddScoped();
services.AddMvc().AddMvcOptions(options => {
options.Filters.Add(new
MessageAttribute("This is the Globally-Scoped Filter"));
});
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```

清单 19-35. 在 Filters 文件夹的 `Startup.cs` 文件中创建全局过滤器

当 `Index` 方法响应请求时，将使用四个过滤器实例。如果你运行应用程序并请求默认 URL，你将在浏览器中看到以下输出：

```
Before Result:This is the Globally-Scoped Filter
Before Result:This is the Controller-Scoped Filter
Before Result:This is the First Action-Scoped Filter
Before Result:This is the Second Action-Scoped Filter
After Result:This is the Second Action-Scoped Filter
After Result:This is the First Action-Scoped Filter
After Result:This is the Controller-Scoped Filter
After Result:This is the Globally-Scoped Filter
```

默认情况下，MVC 先运行全局过滤器，然后运行应用于控制器的过滤器，最后运行应用于操作方法的过滤器。一旦操作方法被调用或操作结果被处理，过滤器堆栈就会展开，这就是为什么输出中的 `After Result` 消息以相反顺序显示的原因。

### 更改过滤器顺序

可以通过实现 `IOrderedFilter` 接口来更改默认顺序，MVC 在计算如何按顺序堆叠过滤器时会查找该接口。以下是该接口的定义：

```csharp
namespace Microsoft.AspNetCore.Mvc.Filters {
public interface IOrderedFilter : IFilterMetadata {
int Order { get; }
}
}
```

`Order` 属性返回一个 `int` 值；低值告诉 MVC 在具有更高 `Order` 值的过滤器之前应用该过滤器。便利属性已经实现了 `IOrder` 值，在清单 19-36 中，我为应用于 `Home` 控制器的过滤器设置了 `Order` 属性。

> **提示**
> `TypeFilter` 和 `ServiceFilter` 属性也实现了 `IOrderedFilter` 接口，这意味着在使用依赖注入时也可以更改过滤器顺序。

```csharp
using Filters.Infrastructure;
using Microsoft.AspNetCore.Mvc;
namespace Filters.Controllers {
[Message("This is the Controller-Scoped Filter", Order = 10)]
public class HomeController : Controller {
[Message("This is the First Action-Scoped Filter", Order = 1)]
[Message("This is the Second Action-Scoped Filter", Order = -1)]
public ViewResult Index() => View("Message",
"This is the Index action on the Home controller");
}
}
```

`Order` 值也可以是负数，这是确保过滤器在任何具有默认顺序的全局过滤器之前应用的有用方法（尽管你也可以在创建全局过滤器时设置顺序）。如果运行示例，你会看到输出消息的顺序已改变以反映新的优先级。

## 总结

在本章中，你了解了如何将处理横切关注点的逻辑封装为过滤器。我向你展示了可用的不同种类的过滤器以及如何实现它们。你了解了过滤器如何作为属性应用于控制器和操作方法，以及如何作为全局过滤器应用。在下一章中，我将向你展示如何使用控制器创建 Web 服务。

## 20. API 控制器

并非所有控制器都用于向客户端发送 HTML 文档。还有 API 控制器，用于提供对应用程序数据的访问。这是以前通过单独的 Web API 框架提供的功能，但现在已集成到 ASP.NET Core MVC 中。在本章中，我将解释 API 控制器在 Web 应用程序中的作用，描述它们解决的问题，并演示如何创建、测试和使用它们。表 20-1 将 API 控制器置于上下文中。

表 20-1. 将 API 控制器置于上下文中

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | API 控制器与常规控制器类似，不同之处在于其操作方法生成的响应是数据对象，这些对象在发送到客户端时不包含 HTML 标记。 |
| 它们为什么有用？ | API 控制器允许客户端访问应用程序中的数据，而无需同时接收呈现该内容所需的 HTML 标记。并非所有客户端都是浏览器，也并非所有客户端都向用户呈现数据。API 控制器使应用程序开放，以支持新型客户端或由第三方开发的客户端。 |
| 如何使用它们？ | API 控制器的使用方式与常规 HTML 控制器类似。 |
| 是否有任何陷阱或限制？ | 最常见的问题与数据对象的序列化方式有关，以便它们可以发送到客户端。有关详细信息，请参阅“了解内容格式化”部分。 |
| 是否有替代方案？ | 你不必在项目中使用 API 控制器，但这样做可以增加平台对客户端的价值。 |

表 20-2 总结了本章内容。

表 20-2. 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 提供对应用程序中数据的访问 | 创建一个 API 控制器 | |
| 从 API 控制器请求数据 | 使用 Ajax 查询，可以直接使用浏览器的 API 或通过像 jQuery 这样的库 | 11–13 |
| 覆盖内容协商过程 | 使用`Produces`属性 | 14-16 |
| 允许客户端通过在 URL 中指定数据格式来覆盖`Accept`头 | 在`Startup`类中添加格式化程序映射，添加捕获数据格式的段变量，并可选择应用`FormatFilter`属性 | 17–18 |
| 提供对内容协商过程的完全支持 | 启用`HttpNotAcceptableOutputFormatter`格式化程序并设置`RespectBrowserAcceptHeader`配置属性 | 19–20 |
| 使用不同的操作方法接收不同格式的数据 | 应用`Consumes`属性 | |

### 准备示例项目

对于本章，我使用 ASP.NET Core Web 应用程序（.NET Core）模板创建了一个名为`ApiControllers`的新空项目。

### 创建模型和仓库

我首先创建了`Models`文件夹，添加了一个名为`Reservation.cs`的类文件，并使用它来定义清单 20-1 中所示的模型类。

```csharp
namespace ApiControllers.Models {
    public class Reservation {
        public int ReservationId { get; set; }
        public string ClientName { get; set; }
        public string Location { get; set; }
    }
}
```

我还在`Models`文件夹中添加了一个名为`IRepository.cs`的文件，并使用它来定义模型仓库的接口，如清单 20-2 所示。

```csharp
using System.Collections.Generic;
namespace ApiControllers.Models {
    public interface IRepository {
        IEnumerable<Reservation> Reservations { get; }
        Reservation this[int id] { get; }
        Reservation AddReservation(Reservation reservation);
        Reservation UpdateReservation(Reservation reservation);
        void DeleteReservation(int id);
    }
}
```

我在`Models`文件夹中添加了一个名为`MemoryRepository.cs`的类文件，并使用它来定义`IRepository`接口的非持久化实现，如清单 20-3 所示。

```csharp
using System.Collections.Generic;
namespace ApiControllers.Models {
    public class MemoryRepository : IRepository {
        private Dictionary<int, Reservation> items;
        public MemoryRepository() {
            items = new Dictionary<int, Reservation>();
            new List<Reservation> {
                new Reservation { ClientName = "Alice", Location = "Board Room" },
                new Reservation { ClientName = "Bob", Location = "Lecture Hall" },
                new Reservation { ClientName = "Joe", Location = "Meeting Room 1" }
            }.ForEach(r => AddReservation(r));
        }
        public Reservation this[int id] => items.ContainsKey(id) ? items[id] : null;
        public IEnumerable<Reservation> Reservations => items.Values;
        public Reservation AddReservation(Reservation reservation) {
            if (reservation.ReservationId == 0) {
                int key = items.Count;
                while (items.ContainsKey(key)) { key++; };
                reservation.ReservationId = key;
            }
            items[reservation.ReservationId] = reservation;
            return reservation;
        }
        public void DeleteReservation(int id) => items.Remove(id);
        public Reservation UpdateReservation(Reservation reservation)
            => AddReservation(reservation);
    }
}
```

### 仓库在实例化时会创建一组简单的模型对象

由于没有持久化存储，当应用程序停止或重启时，所有更改都将丢失。（关于如何创建持久化仓库作为 SportsStore 示例应用程序的一部分，请参见第 8 章。）

### 创建控制器和视图

在本章后续部分，我将创建 RESTful 控制器，但在此之前，我需要先创建一个常规控制器，为后续示例奠定基础。我创建了 `Controllers` 文件夹，添加了一个名为 `HomeController.cs` 的文件，并用它定义了清单 20-4 中所示的控制器。

```
using Microsoft.AspNetCore.Mvc;
using ApiControllers.Models;
namespace ApiControllers.Controllers {
public class HomeController : Controller {
private IRepository repository { get; set; }
public HomeController(IRepository repo) => repository = repo;
public ViewResult Index() => View(repository.Reservations);
[HttpPost]
public IActionResult AddReservation(Reservation reservation) {
repository.AddReservation(reservation);
return RedirectToAction("Index");
}
}
}
```
清单 20-4. Controllers 文件夹中 `HomeController.cs` 文件的内容

该控制器定义了 `Index` 操作，这是应用程序的默认操作，用于渲染数据模型。它还定义了一个 `AddReservation` 操作，该操作仅可通过 HTTP `POST` 请求访问，用于接收用户提交的表单数据。这些操作遵循第 17 章中描述的 Post/Redirect/Get 模式，因此重新加载网页不会创建重复的表单提交。

我创建了一个布局，以便将 HTML 内容与文档头部区分开，这将简化我在本章后续部分进行的一些更改。我创建了 `Views/Shared` 文件夹，添加了一个名为 `_Layout.cshtml` 的布局文件，并添加了清单 20-5 中所示的标记。

```
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>RESTful Controllers</title>
    <link rel="stylesheet" href="/lib/bootstrap/dist/css/bootstrap.css" />
</head>
<body>
    @RenderBody()
</body>
</html>
```
清单 20-5. Views/Shared 文件夹中 `_Layout.cshtml` 文件的内容

接下来，我创建了 `Views/Home` 文件夹，添加了一个名为 `Index.cshtml` 的视图文件，并添加了清单 20-6 中所示的内容。

```
@model IEnumerable<Reservation>
@{  Layout = "_Layout"; }

<h4>名称：</h4>
<p>@Html.TextBox("ClientName")</p>

<h4>地点：</h4>
<p>@Html.TextBox("Location")</p>

<button type="submit">添加</button>

<table class="table table-condensed table-striped">
    <thead>
        <tr><th>ID</th><th>客户</th><th>地点</th></tr>
    </thead>
    <tbody>
        @foreach (var r in Model) {
            <tr>
                <td>@r.ReservationId</td>
                <td>@r.ClientName</td>
                <td>@r.Location</td>
            </tr>
        }
    </tbody>
</table>
```
清单 20-6. Views/Home 文件夹中 `Index.cshtml` 文件的内容

这个强类型视图接收一个 `Reservation` 对象序列作为其模型，并使用 Razor `foreach` 循环将它们填充到表格中。还有一个 `form` 表单，已配置为向 `AddReservation` 操作发送 `POST` 请求。

本章中的示例依赖于 Bootstrap CSS 包。为了将 Bootstrap 添加到项目中，我使用了 Bower 配置文件项模板，在项目根目录下创建了 `bower.json` 文件，并将该包添加到 `dependencies` 部分，如清单 20-7 所示。

```
{
  "name": "asp.net",
  "private": true,
  "dependencies": {
    "bootstrap": "4.0.0-alpha.6"
  }
}
```
清单 20-7. 在 `bower.json` 文件中添加包

接下来，我在 `Views` 文件夹中创建了一个 `_ViewImports.cshtml` 文件，并用它来设置内置的标签助手，以便在 Razor 视图中使用，并导入模型命名空间，如清单 20-8 所示。

```
@using ApiControllers.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```
清单 20-8. Views 文件夹中 `_ViewImports.cshtml` 文件的内容

为了启用 MVC 框架和开发所需中间件组件，我对 `Startup` 类进行了清单 20-9 中所示的更改。我还使用了 `AddSingleton` 方法来设置模型仓库的服务映射。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using ApiControllers.Models;

namespace ApiControllers {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddSingleton<IRepository, MemoryRepository>();
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```
清单 20-9. 在 ApiControllers 文件夹的 `Startup.cs` 文件中启用中间件

## 设置 HTTP 端口

本章中的一些示例需要通过手动输入 URL 进行测试。为了便于描述，我将设置用于接收 HTTP 请求的端口。从 Visual Studio 项目菜单中选择 ApiControllers 属性，显示“调试”选项卡，并将“应用程序 URL”字段的值更改为 `http://localhost:7000/`，如图 20-1 所示。设置端口号后，请确保保存更改。

![A338050_7_En_20_Fig1_HTML.jpg](img/A338050_7_En_20_Fig1_HTML.jpg)

图 20-1. 设置应用程序 URL

启动应用程序，填写表单，然后单击“添加”按钮；应用程序将向模型添加一个新的 `Reservation`，如图 20-2 所示。您对仓库所做的更改不会持久化，当应用程序停止或重启时，这些更改将丢失。

![A338050_7_En_20_Fig2_HTML.jpg](img/A338050_7_En_20_Fig2_HTML.jpg)

图 20-2. 使用示例应用程序

## 理解 RESTful 控制器的角色

示例应用程序是一个经典 Web 应用程序的示例。应用程序中的所有逻辑都存在于服务器端，包含在 C# 类中，这使得它们易于管理、测试和维护。但是，以这种方式设计的应用程序在速度、效率和开放性方面可能存在严重缺陷。

### 理解速度问题

目前，示例应用程序是一个同步 Web 应用程序。当用户单击“添加”按钮时，浏览器向服务器发送 `POST` 请求，等待响应，然后渲染接收到的 HTML。在此期间，用户除了等待什么也做不了。在开发阶段，当浏览器和服务器位于同一台机器上时，等待时间可能微乎其微；然而，已部署的应用程序会受到现实世界容量限制和延迟的影响，同步应用程序要求用户等待响应的时间可能会相当长。

同步应用程序并不总是存在速度问题。例如，如果您正在为单个地点编写业务线应用程序，所有客户端都通过快速可靠的局域网连接，那么您可能没有问题需要解决。另一方面，如果您正在为基础设施较差的地区的移动客户端编写应用程序，那么速度问题可能会很严重。

**提示：** 某些浏览器允许您模拟不同类型的网络，这对于查看用户是否可能接受在多种场景下使用同步应用程序是一个有用的工具。例如，Google Chrome 提供了一项称为网络节流的功能，可在 F12 开发者工具的“网络”部分找到。有一系列预定义的网络可用，或者您也可以通过指定上传和下载速率以及延迟来创建自己的网络。

### 理解效率问题

效率问题源于同步 Web 应用程序将浏览器仅视为用于显示服务器发送的 HTML 文档的 HTML 渲染引擎的方式。

当用户首次请求示例应用程序的默认 URL 时，返回的 HTML 文档包含浏览器显示应用程序内容所需的一切，包括以下信息：

- 内容依赖于 Bootstrap CSS 文件，如果缓存副本不可用，则应下载该文件。

- 内容包含一个表单，该表单配置为向 `AddReservation` 操作发送 `POST` 请求。

- 内容包含一个表格，其主体包含三行已填充的数据。

示例应用程序很简单，初始请求导致服务器向客户端发送约 1.3KB 的数据。然而，当用户提交表单时，客户端被重定向回 `Index` 操作，这又导致另外 1.3KB 的数据，以反映添加单行表格的变化。浏览器已经渲染了表单和表格，但这些内容被丢弃，并替换为对基本相同内容的全新表示。

您可能会认为 1.3KB 的数据不算多，当然，您是对的。但如果您考虑有用内容与重复内容的比例，您会发现发送到浏览器的大部分数据都被浪费了。而且示例应用程序故意设计得很简单；很少有实际应用程序需要这么少的 HTML，随着应用程序复杂性的增加，重复内容的数量将大幅增加。

## 理解开放性问题

传统 Web 应用程序带来的最后一个问题是设计是封闭的，这意味着模型中的数据只能通过 `Home` 控制器提供的操作来访问。当需要在另一个应用程序中使用底层数据时，封闭式应用程序就会成为问题，尤其是当该应用程序由不同的团队甚至不同的组织开发时。开发人员通常认为应用程序的价值在于它为用户提供的用户交互，很大程度上是因为这些是我们花时间思考和编写的部分。但一旦应用程序建立起来并拥有活跃的用户群，应用程序包含的数据往往变得重要。

## 介绍 REST 和 API 控制器

API 控制器是一种 MVC 控制器，负责提供对应用程序中数据的访问，而无需将其封装在 HTML 中。这允许检索或修改模型中的数据，而无需使用常规控制器（例如示例应用程序中的 `Home` 控制器）提供的操作。

从应用程序交付数据最常用的方法是使用表述性状态转移模式，即 REST。REST 没有详细的规范，这导致了许多不同的方法都归入 RESTful 旗帜下。然而，有一些统一的理念在客户端 Web 应用程序开发中非常有用。

RESTful Web 服务的核心前提是拥抱 HTTP 的特性，以便请求方法（也称为动词）指定服务器要执行的操作，而请求 URL 指定一个或多个要应用操作的数据对象。

例如，以下是一个可能指向示例应用程序中特定 `Reservation` 的 URL：

```
/api/reservations/1
```

URL 的第一部分——`api`——用于将应用程序的数据部分与生成 HTML 的标准控制器分开。下一部分——`reservations`——指示将要操作的对象集合。最后一部分——`1`——指定 `reservations` 集合中的单个对象。在示例应用程序中，`ReservationId` 属性的值唯一标识一个对象，并将用于 URL 中。

标识对象的 URL 与 HTTP 方法结合以指定操作。在表 20-3 中，我列出了最常见的 HTTP 方法以及它们与示例 URL 结合时的含义。我还包含了每个方法和 URL 组合的请求和响应中包含的数据（即有效负载）的详细信息。处理这些请求的 API 控制器使用响应状态码来报告请求的结果。

**表 20-3. 将 HTTP 方法与 URL 结合以指定 RESTful Web 服务**

| 动词 | URL | 描述 | 有效负载 |
| --- | --- | --- | --- |
| `GET` | `/api/reservations` | 此组合检索所有对象。 | 响应包含完整的 `Reservation` 对象集合。 |
| `GET` | `/api/reservations/1` | 此组合检索 `ReservationId` 为 1 的预订对象。 | 响应包含指定的 `Reservation` 对象。 |
| `POST` | `/api/reservation` | 此组合创建一个新的 `Reservation`。 | 请求包含创建 `Reservation` 对象所需的其他属性的值。响应包含存储的对象，确保客户端接收到保存的数据。 |
| `PUT` | `/api/reservation` | 此组合替换现有的 `Reservation`。 | 请求包含更改指定 `Reservation` 属性所需的值。响应包含存储的对象，确保客户端接收到保存的数据。 |
| `PATCH` | `/api/reservation/1` | 此组合修改 `ReservationId` 为 1 的现有 `Reservation` 对象。 | 请求包含应应用于指定 `Reservation` 对象的一组修改。响应是确认更改已应用的确认信息。 |
| `DELETE` | `/api/reservation/1` | 此组合删除 `ReservationId` 为 1 的 `Reservation` 对象。 | 请求或响应中没有有效负载。 |

遵循 RESTful 约定不是必需的，但它确实有助于使您的应用程序更易于使用，因为许多成熟的 Web 应用程序都采用了相同的广泛方法。

## 创建 API 控制器

创建 API 控制器的过程建立在标准控制器使用的方法之上，并增加了一些附加功能来帮助指定向客户端呈现的 API。为了演示，我向 `Controllers` 文件夹添加了一个名为 `ReservationController.cs` 的类文件，并用它来定义清单 20-10 中所示的类。我将在后续部分中分解此控制器提供的功能。

**提示**

请记住，控制器类可以定义在项目中的任何位置，而不仅仅是在 `Controllers` 文件夹中。对于大型和复杂的项目，将 API 控制器与常规 HTML 控制器分开定义，并将它们放在子文件夹甚至完全独立的文件夹中可能会很有帮助。

```markdown
# API 控制器

API 控制器的工作方式与常规控制器基本相同，这意味着你可以创建一个 POCO 控制器，或者派生自 `Controller` 基类，后者可以更方便地访问请求上下文数据。

## 调整 RESTful 模式

REST 在如何向客户端呈现 Web 应用程序 API 方面引发了一定程度的教条主义。REST 并非标准，甚至不是一个定义明确的模式，但有一些有用的方法可以使 REST 更容易与 ASP.NET Core MVC 应用程序结合使用，然而这些方法往往会激怒那些对 RESTful 有固定看法的程序员。

在表 20-3 中，我为 `POST` 和 `PUT` 操作列出的 URL 并未唯一标识一个资源，而有些人认为这是 REST 的一个基本特征。对于 `POST` 操作，`Reservation` 对象的唯一标识符由模型分配，这意味着客户端无法将其作为 URL 的一部分提供。对于 `PUT` 操作，MVC 模型绑定特性（我将在第 26 章中描述，这也是我在清单 20-10 中应用 `FromBody` 特性的原因）使得从请求正文中接收要修改的 `Reservation` 对象的详细信息变得更加容易。因此，`Reservation` 控制器期望在其中找到标识要修改的模型对象的 `ReservationId` 值。

与所有模式一样，REST 是一个起点，包含了许多有用且富有启发性的想法。它不是一个必须不惜一切代价遵守的僵化标准，唯一重要的是编写出能够被理解、测试和维护的代码。适应 MVC 应用程序的性质和存储库的设计，可以使应用程序更简单，同时仍然为客户端提供有用的 API。我的建议是将模式视为一种指导原则，你可以根据自身需求进行调整——这一点对于 REST 和 MVC 本身同样适用。

## 定义路由

API 控制器的路由只能通过 `Route` 属性定义，而不能在 `Startup` 类的应用程序配置中定义。API 控制器的惯例是使用以 `api` 为前缀的路由，后跟控制器名称，因此可以通过 URL `/api/reservation` 访问清单 20-10 中所示的 `ReservationController` 控制器，如下所示：

```csharp
[Route("api/[controller]")]
public class ReservationController : Controller {
    // ...
}
```

## 声明依赖关系

API 控制器的实例化方式与常规控制器相同，这意味着它们可以声明依赖关系，这些依赖关系将通过服务提供程序进行解析。`ReservationController` 类声明了对 `IRepository` 接口的构造函数依赖，该接口将被解析以提供对模型中数据的访问。

```csharp
public ReservationController(IRepository repo) => repository = repo;
```

## 定义操作方法

每个操作方法都带有一个属性，该属性指定其接受的 HTTP 方法，如下所示：

```csharp
[HttpGet]
public IEnumerable<Reservation> Get() => repository.Reservations;
```

`HttpGet` 属性是一组属性之一，用于将对操作方法的访问限制为具有特定 HTTP 方法或谓词的请求。完整的属性集在表 20-4 中描述。

**表 20-4. HTTP 方法属性**

| 名称 | 描述 |
| --- | --- |
| `HttpGet` | 此属性指定该操作只能由使用 `GET` 谓词的 HTTP 请求调用。 |
| `HttpPost` | 此属性指定该操作只能由使用 `POST` 谓词的 HTTP 请求调用。 |
| `HttpDelete` | 此属性指定该操作只能由使用 `DELETE` 谓词的 HTTP 请求调用。 |
| `HttpPut` | 此属性指定该操作只能由使用 `PUT` 谓词的 HTTP 请求调用。 |
| `HttpPatch` | 此属性指定该操作只能由使用 `PATCH` 谓词的 HTTP 请求调用。 |
| `HttpHead` | 此属性指定该操作只能由使用 `HEAD` 谓词的 HTTP 请求调用。 |
| `AcceptVerbs` | 此属性用于指定多个 HTTP 动词。 |

通过将路由片段作为 HTTP 方法属性的参数包含在内，可以进一步细化路由，如下所示：

```csharp
[HttpGet("{id}")]
public Reservation Get(int id) => repository[id];
```

路由片段 `{id}` 与应用于控制器的 `Route` 属性定义的路由以及基于 HTTP 方法的约束相结合。在这种情况下，这意味着可以通过发送一个 URL 匹配 `/api/reservations/{id}` 路由模式的 `GET` 请求来访问此操作，其中 `id` 段随后用于标识应检索的预订对象。

请注意，为 API 控制器生成的路由不包含 `{action}` 段变量，这意味着操作方法的名称不是定位特定方法所需 URL 的一部分。API 控制器中的所有操作都通过相同的基 URL（例如 `/api/reservation`）访问，并使用 HTTP 方法和可选段来区分它们。

## 定义操作结果

API 控制器的操作方法不依赖 `ViewResult` 对象来呈现其结果，因为在传递数据时不需要视图。相反，API 控制器的操作方法返回数据对象，如下所示：

```csharp
[HttpGet]
public IEnumerable<Reservation> Get() => repository.Reservations;
```

此操作返回一个 `Reservation` 对象序列，并让 MVC 负责将它们序列化为客户端可以处理的格式。我将在“理解内容格式化”部分更详细地解释此过程。

## 自定义 API 结果

API 控制器最吸引人的方面之一是，你可以直接从操作方法返回 C# 对象，然后让 MVC 自行决定如何处理它们。MVC 非常擅长处理这些情况。例如，如果你从 API 控制器操作方法返回 `null`，则客户端将收到 `204 – No Content` 响应。

但 API 控制器也能使用常规控制器可用的功能，这意味着你可以通过从操作方法返回一个指定要发送的结果类型的 `IActionResult` 来覆盖默认行为。

例如，以下是示例控制器中一个操作方法的实现，该方法针对模型中不存在的对象查询发送 `404 – Not Found` 响应：

```csharp
[HttpGet("{id}")]
public Reservation Get(int id) => repository[id];
```

**清单 20-10.** `Controllers` 文件夹中 `ReservationController.cs` 文件的内容

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
using ApiControllers.Models;
using Microsoft.AspNetCore.JsonPatch;

namespace ApiControllers.Controllers {
    [Route("api/[controller]")]
    public class ReservationController : Controller {
        private IRepository repository;

        public ReservationController(IRepository repo) => repository = repo;

        [HttpGet]
        public IEnumerable<Reservation> Get() => repository.Reservations;

        [HttpGet("{id}")]
        public Reservation Get(int id) => repository[id];

        [HttpPost]
        public Reservation Post([FromBody] Reservation res) =>
            repository.AddReservation(new Reservation {
                ClientName = res.ClientName,
                Location = res.Location
            });

        [HttpPut]
        public Reservation Put([FromBody] Reservation res) =>
            repository.UpdateReservation(res);

        [HttpPatch("{id}")]
        public StatusCodeResult Patch(int id,
                [FromBody]JsonPatchDocument patch) {
            Reservation res = Get(id);
            if (res != null) {
                patch.ApplyTo(res);
                return Ok();
            }
            return NotFound();
        }

        [HttpDelete("{id}")]
        public void Delete(int id) => repository.DeleteReservation(id);
    }
}
```

```
...
[HttpGet("{id}")]
public IActionResult Get(int id) {
    Reservation result = repository[id];
    if (result == null) {
        return NotFound();
    } else {
        return Ok(result);
    }
}
...
```

如果存储库中没有指定 ID 的对象，则调用 `NotFound` 方法，该方法会创建一个 `NotFoundResult` 对象，进而向客户端发送 `404 – Not Found` 响应。如果存储库中存在该对象，则调用 `Ok` 方法来创建一个 `ObjectResult` 对象。`Ok` 方法允许我在返回 `IActionResult` 的操作中向客户端发送一个对象，如第 17 章所述。你通常不需要覆盖默认的 API 控制器响应，但如果需要，所有操作结果都可以使用。

## 测试 API 控制器

有许多工具可用于帮助测试 Web 应用程序 API。

好的例子包括 Fiddler（[`www.telerik.com/fiddler`](http://www.telerik.com/fiddler)），它是一个独立的 HTTP 调试工具；以及 Swashbuckle（[`http://github.com/domaindrivendev/Swashbuckle`](http://github.com/domaindrivendev/Swashbuckle)），它是一个 NuGet 包，为应用程序添加一个描述其 API 操作并允许测试它们的摘要页面。

但确保 API 控制器正常工作的最简单方法是使用 PowerShell，它使得从命令行创建 HTTP 请求变得容易，并且让你专注于 API 操作的结果，而无需深入细节。PowerShell 最初源于 Windows，但现在也可用于 Linux 和 macOS。

在接下来的部分中，我将展示如何使用 PowerShell 测试 `Reservation` 控制器提供的每个操作。你可以打开一个新的 PowerShell 窗口来运行测试命令，或者使用 Visual Studio 的包管理器控制台窗口（它使用 PowerShell）。

### 测试 GET 操作

要测试 `Reservation` API 控制器提供的 `GET` 操作，请从 Visual Studio 的“调试”菜单中选择“开始执行(不调试)”来启动应用程序，并等待直到看到 `Home` 控制器提供的同步响应。应用程序运行后，打开一个 PowerShell 窗口并输入以下命令：

```
Invoke-RestMethod http://localhost:7000/api/reservation -Method GET
```

此命令使用 `Invoke-RestMethod` PowerShell cmdlet 向 `/api/reservation` URL 发送一个 `GET` 请求。结果会被解析并格式化，使数据易于阅读，如下所示：

```
reservationId clientName location
------------- ---------- --------
0 Alice      Board Room
1 Bob        Lecture Hall
2 Joe        Meeting Room 1
```

服务器以 JSON 格式响应 `GET` 请求，返回模型中包含的 `Reservation` 对象，`Invoke-RestMethod` cmdlet 以表格形式呈现这些数据。

### 理解 JSON

JavaScript 对象表示法（JSON）已成为 Web 应用程序的标准数据格式。JSON 之所以流行，是因为它简单、简洁且易于使用。在 JavaScript 代码中处理 JSON 数据尤其容易，因为 JSON 格式与 JavaScript 代码中表达字面量对象的方式相似。现代浏览器内置了对生成和解析 JSON 数据的支持，流行的 JavaScript 库（如 jQuery）会自动进行 JSON 转换。

尽管 JSON 是从 JavaScript 演变而来的，但其结构对于 C# 开发者来说也易于阅读和理解。例如，以下是示例应用程序中 API 控制器的响应：

```
...
[{"reservationId":0,"clientName":"Alice","location":"Board Room"},
{"reservationId":1,"clientName":"Bob","location":"Lecture Hall"},
{"reservationId":2,"clientName":"Joe","location":"Meeting Room 1"}]
...
```

这个 JSON 字符串描述了一个对象数组。数组由 `[` 和 `]` 字符表示，每个对象由 `{` 和 `}` 字符表示。对象是键/值对的集合，每个键与其值之间用冒号（`:` 字符）分隔，对之间用逗号（`,` 字符）分隔。这与我在清单 20-3 中用于定义数据的 `MemoryRepository` 类中的 C# 字面量语法大致相似。

```
...
new List {
    new Reservation { ClientName = "Alice", Location = "Board Room" },
    new Reservation { ClientName = "Bob", Location = "Lecture Hall" },
    new Reservation { ClientName = "Joe", Location = "Meeting Room 1" }
...
```

但请注意，MVC 会将属性名称的大小写从 C# 约定（`ClientName`，首字母大写）更改为 JavaScript 约定（`clientName`，首字母小写）。

尽管格式不完全相同，但存在足够的相似性，使得 C# 开发者可以轻松阅读和理解 JSON 数据。对于大多数 Web 应用程序，你不需要深入了解 JSON 的细节，因为 MVC 会处理所有繁重的工作，但你可以在 [`www.json.org`](http://www.json.org) 了解更多关于 JSON 的信息。

`Reservation` 控制器提供了两个 `GET` 操作。当向 `/api/reservation` 发送 `GET` 请求时，会返回包含所有对象的响应。要检索单个对象，其 `ReservationId` 值被指定为 URL 的最后一段，如下所示：

```
Invoke-RestMethod http://localhost:7000/api/reservation/1 -Method GET
```

此命令请求 `ReservationId` 值为 1 的 `Reservation` 对象，并产生以下结果：

```
reservationId clientName location
------------- ---------- --------
1 Bob        Lecture Hall
```

### 测试 POST 操作

API 控制器提供的所有操作都可以使用 PowerShell 进行测试，尽管命令的格式可能有点笨拙。以下是一个向 API 控制器发送 `POST` 请求以在存储库中创建新的 `Reservation` 对象，并输出响应中返回的数据的命令：

```
Invoke-RestMethod http://localhost:7000/api/reservation -Method POST -Body (@{clientName="Anne"; location="Meeting Room 4"} | ConvertTo-Json) -ContentType "application/json"
```

此命令使用 `-Body` 参数指定请求的主体，该主体编码为 JSON。`-ContentType` 参数用于设置请求的 `Content-Type` 标头。该命令将产生以下结果：

```
reservationId clientName location
------------- ---------- --------
3 Anne       Meeting Room 4
```

`POST` 操作使用 `clientName` 和 `location` 值创建一个 `Reservation` 对象，并将新对象的 JSON 表示返回给客户端，其中包括分配给新对象的 `ReservationId` 值。这看起来可能像是客户端只是接收了它在请求中发送给服务器的数据值，但这种方法确保了客户端使用的是与服务器相同的数据，并处理了服务器对从客户端接收的数据执行的任何格式化或转换。要查看 `POST` 请求的效果，请向 `/api/reservation` API 发送另一个 `GET` 请求，如下所示：

```
Invoke-RestMethod http://localhost:7000/api/reservation -Method GET
```

客户端返回的数据反映了新 `Reservation` 对象的添加。

```
reservationId clientName location
------------- ---------- --------
0 Alice      Board Room
1 Bob        Lecture Hall
2 Joe        Meeting Room 1
3 Anne       Meeting Room 4
```

### 测试 PUT 操作

`PUT` 方法用于替换模型中的现有对象。对象的 `ReservationId` 值在请求 URL 中指定，而 `clientName` 和 `location` 值则在请求体中提供。以下是一个 PowerShell 命令，用于发送 `PUT` 请求以修改 `Reservation` 对象：

```
Invoke-RestMethod http://localhost:7000/api/reservation -Method PUT -Body (@{reservationId="1"; clientName="Bob"; location="Media Room"} | ConvertTo-Json) -ContentType "application/json"
```

此请求会修改 `ReservationId` 值为 1 的 `Reservation` 对象，并为 `Location` 属性指定一个新值。如果你运行该命令，将看到以下响应，表明更改已生效：

```
reservationId clientName location
------------- ---------- --------
1 Bob        Media Room
```

要查看 `PUT` 请求的效果，请向 `/api/reservation` API 发送一个 `GET` 请求，如下所示：

```
Invoke-RestMethod http://localhost:7000/api/reservation -Method GET
```

客户端返回的数据反映了新增 `Reservation` 对象后的结果。

```
reservationId clientName location
------------- ---------- --------
0 Alice      Board Room
1 Bob        Media Room
2 Joe        Meeting Room 1
3 Anne       Meeting Room 4
```

### 测试 PATCH 操作

`PATCH` 方法用于修改模型中的现有对象。许多应用程序使用 `PUT` 请求而完全忽略 `PATCH`，如果你的客户端能够访问模型中对象定义的所有属性，这是一种合理的方法。但在复杂的应用程序中，出于安全原因，客户端可能只能接收一组特定的属性值，这阻止了它们通过 `PUT` 请求发送完整的对象。`PATCH` 请求更具选择性，允许客户端指定对对象的一组精细更改。

ASP.NET Core MVC 支持处理 JSON Patch 标准，该标准允许以统一的方式指定更改。我不打算深入介绍 JSON Patch 标准的细节，你可以在 `https://tools.ietf.org/html/rfc6902` 阅读相关内容，但对于示例应用程序，客户端将在其 HTTP `PATCH` 请求中向 API 控制器发送如下 JSON 数据：

```
[
{ "op": "replace", "path": "clientName", "value": "Bob"},
{ "op": "replace", "path": "location", "value": "Lecture Hall"}
]
```

JSON Patch 文档以操作数组的形式表示。每个操作都有一个 `op` 属性，用于指定操作类型，以及一个 `path` 属性，用于指定操作的应用位置。

对于示例应用程序——实际上，对于大多数应用程序——只需要 `replace` 操作，它用于更改属性的值。此 JSON Patch 数据为 `clientName` 和 `location` 属性设置了新值，而待修改的对象将由请求 URL 标识。ASP.NET Core MVC 会自动处理 JSON 数据，并将其作为 `JsonPatchDocument<T>` 对象呈现给操作方法，其中 `T` 是待修改模型对象的类型。然后，可以使用 `ApplyTo` 方法通过 `JsonPatchDocument<T>` 对象修改存储库中的对象。以下是一个发送 `PATCH` 请求的 PowerShell 命令：

```
Invoke-RestMethod http://localhost:7000/api/reservation/2 -Method PATCH -Body (@{ op="replace"; path="clientName"; value="Bob"},@{ op="replace"; path="location"; value="Lecture Hall"} | ConvertTo-Json)  -ContentType "application/json"
```

此请求要求服务器修改 `ReservationId` 为 `2` 的 `Reservation` 对象的 `clientName` 和 `location` 属性。要查看 `PUT` 请求的效果，请向 `/api/reservation` API 发送一个 GET 请求，如下所示：

```
Invoke-RestMethod http://localhost:7000/api/reservation -Method GET
```

客户端返回的数据反映了新增 `Reservation` 对象后的结果。

```
reservationId clientName location
------------- ---------- --------
0 Alice      Board Room
1 Bob        Media Room
2 Bob        Lecture Hall
3 Anne       Meeting Room 4
```

### 测试 DELETE 操作

最后的测试是发送一个 `DELETE` 请求，该请求将从存储库中移除一个 `Reservation` 对象，如下所示：

```
Invoke-RestMethod http://localhost:7000/api/reservation/2 -Method DELETE
```

`Reservation` 控制器中接受 `DELETE` 请求的操作不返回结果，因此命令完成后不会显示任何数据。要查看删除的效果，请使用以下命令请求存储库的内容：

```
Invoke-RestMethod http://localhost:7000/api/reservation -Method GET
```

`ReservationId` 值为 `2` 的 `Reservation` 对象已从存储库中移除。

```
reservationId clientName location
------------- ---------- --------
0 Alice      Board Room
1 Bob        Media Room
3 Anne       Meeting Room 4
```

## 在浏览器中使用 API 控制器

定义 API 控制器解决了我的应用程序的开放性问题，但并未改善我的速度或效率问题。为此，我需要更新应用程序的 HTML 部分，使其依赖 JavaScript 向 API 控制器发送 HTTP 请求来执行数据操作。

在浏览器中，异步 HTTP 请求通常被称为 Ajax 请求，其中 Ajax 曾是 `Asynchronous JavaScript and XML`（异步 JavaScript 和 XML）的缩写。XML 数据格式近年来已不再流行，但 Ajax 这个名称仍用于指代异步 HTTP 请求，即使它们返回的是 JSON 数据。更广泛地说，本节描述的技术是单页应用程序的基础，其中单个 HTML 页面中的 JavaScript 用于拉取应用程序多个部分的数据，并动态生成要显示的内容。

**注意**

客户端开发本身就是一个主题，超出了本书的范围。在本节中，我仅创建一个基本的异步 HTTP 请求，不做详细解释，只是为了让你了解其实现方式。有关使用 Angular 框架进行客户端开发以及使用 ASP.NET Core MVC 支持 Angular 客户端的详细内容，请参阅我同样由 Apress 出版的 `Pro Angular` 和 `Essential Angular for ASP.NET Core MVC` 书籍。
```

浏览器提供了一个用于发出 Ajax 请求的 JavaScript API，但使用起来有些不便，并且不同浏览器在实现某些可选功能时存在差异。发出 Ajax 请求的最简单方法是使用 jQuery 库，这是一个对客户端开发极其有用的工具。在清单 20-11 中，我将 jQuery 包添加到了 `bower.json` 文件中。

```json
{
"name": "asp.net",
"private": true,
"dependencies": {
"bootstrap": "4.0.0-alpha.6",
"jquery": "3.2.1"
}
}
```
清单 20-11.
在 ApiControllers 文件夹的 `bower.json` 文件中添加 jQuery

实际上，由于某些 Bootstrap 功能依赖于 jQuery，Bower 可能已经将包安装到了 `wwwroot/lib` 文件夹中。清单 20-11 中的添加操作使依赖关系变得明确。为了使用 jQuery 提供的功能，我创建了 `wwwroot/js` 文件夹，并添加了一个名为 `client.js` 的 JavaScript 文件，其内容如清单 20-12 所示。

```javascript
$(document).ready(function () {
$("form").submit(function (e) {
e.preventDefault();
$.ajax({
url: "api/reservation",
contentType: "application/json",
method: "POST",
data: JSON.stringify({
clientName: this.elements["ClientName"].value,
location: this.elements["Location"].value
}),
success: function(data) {
addTableRow(data);
}
})
});
});
var addTableRow = function (reservation) {
$("table tbody").append("" + reservation.reservationId + ""        + reservation.clientName + ""        + reservation.location + "");
}
```
清单 20-12.
`wwwroot/js` 文件夹中 `client.js` 文件的内容

此文件中的 JavaScript 文件会在用户在浏览器中提交表单时做出响应，将表单数据编码为 JSON，并通过 HTTP `POST` 请求将其发送到服务器。服务器返回的 JSON 数据由 jQuery 自动解析，然后用于向 HTML 表格中添加一行。在清单 20-13 中，我更新了布局，为 `client.js` 文件添加了 jQuery 库的脚本元素。

```html
RESTful 控制器

@RenderBody()

```
清单 20-13.
在 `_Layout.cshtml` 文件中添加 JavaScript 引用

第一个 `script` 元素告诉浏览器加载 jQuery 库，第二个元素指定了包含我自定义代码的文件。如果你运行应用程序并使用 HTML 表单在应用程序存储库中创建一个 `Reservation`，不会看到明显的视觉差异，但如果你检查浏览器发送的 HTTP 请求，你会发现它所需的数据量比应用程序的同步版本少得多。在我的简单测试中，异步请求需要 440 字节的数据，大约是同步请求所需数据的 40%。在实际应用中，这种改进更为显著，因为数据的大小往往远小于用于显示数据的 HTML 文档的大小。

## 理解内容格式化

当操作方法返回一个 C# 对象作为结果时，MVC 必须确定应使用哪种数据格式来编码该对象并将其发送给客户端。在本节中，我将解释默认流程是什么，以及它如何受到客户端发送的请求和应用程序配置的影响。为了帮助解释该流程的工作原理，我在 `Controllers` 文件夹中添加了一个名为 `ContentController.cs` 的类文件，并用它来定义清单 20-14 中所示的 API 控制器。

```csharp
using Microsoft.AspNetCore.Mvc;
using ApiControllers.Models;
namespace ApiControllers.Controllers {
[Route("api/[controller]")]
public class ContentController : Controller {
[HttpGet("string")]
public string GetString() => "这是一个字符串响应";
[HttpGet("object")]
public Reservation GetObject() => new Reservation {
ReservationId = 100,
ClientName = "Joe",
Location = "Board Room"
};
}
}
```
清单 20-14.
`Controllers` 文件夹中 `ContentController.cs` 文件的内容

我为此控制器中的两个操作指定了静态段变量作为 `HttpGet` 属性的参数，这意味着可以通过 `/api/controller/string` 和 `/api/controller/object` URL 访问它们。`Content` 控制器甚至没有松散地遵循 REST 模式，但它将有助于理解内容协商的工作原理。

MVC 选择的内容格式取决于四个因素：客户端接受的格式、MVC 可以生成的格式、操作指定的内容策略以及操作方法返回的类型。弄清楚所有这些如何协同工作可能令人望而生畏，但好消息是，默认策略对大多数应用程序来说都运行良好，你只需要在需要做出更改或未获得预期格式的结果时，了解幕后发生的事情即可。

### 理解默认内容策略

起点是标准应用程序配置，当客户端和操作方法均未对可使用的格式施加任何限制时，将使用此配置。在这种情况下，结果是简单且可预测的。

*   如果操作方法返回一个 `string`，则该字符串将未经修改地发送给客户端，并且响应的 `Content-Type` 标头设置为 `text/plain`。

*   对于所有其他数据类型，包括其他简单类型（如 `int`），数据将格式化为 JSON，并且响应的 `Content-Type` 标头设置为 `application/json`。

字符串获得特殊处理的原因是，当它们被编码为 JSON 时会产生问题。当你编码其他简单类型（例如 C# `int` 值 `2`）时，结果是一个带引号的字符串，例如 `"2"`。当你编码一个字符串时，最终会得到两组引号，因此 `"Hello"` 会变成 `""Hello""`。并非所有客户端都能很好地处理这种双重编码，因此使用 `text/plain` 格式并完全避开这个问题更为可靠。这很少成为问题，因为很少有应用程序发送 `string` 值；更常见的是以 JSON 格式发送对象。你可以通过使用 PowerShell 看到这两种结果。以下是调用返回 `string` 的 `GetString` 方法的命令：

```powershell
Invoke-WebRequest http://localhost:7000/api/content/string | select @{n='Content-Type';e={ $_.Headers."Content-Type" }}, Content
```

此命令向 `/api/content/string` URL 发送一个 `GET` 请求，并处理响应以显示 `Content-Type` 标头和响应内容。

> **提示**
>
> 如果你尚未对 Internet Explorer 执行初始设置，则在使用 `Invoke-WebRequest` cmdlet 时可能会收到错误。在 Edge 已取代 IE 的 Windows 10 机器上尤其可能发生这种情况。可以通过运行 IE 并选择所需的初始配置来解决此问题。

该命令产生以下输出：

```
Content-Type              Content
------------              -------
text/plain; charset=utf-8 这是一个字符串响应
```

同样的命令也可以通过仅更改请求的 URL 来显示 JSON 格式，如下所示：

```powershell
Invoke-WebRequest http://localhost:7000/api/content/object | select @{n='Content-Type';e={ $_.Headers."Content-Type" }}, Content
```

此命令产生的输出（为清晰起见已格式化）显示响应已编码为 JSON：

```
Content-Type                    Content
------------                    -------
application/json; charset=utf-8 {"reservationId":100,
"clientName":"Joe",
"location":"Board Room"}

### 理解内容协商

大多数客户端会在请求中包含一个 `Accept` 标头，该标头指定它们愿意在响应中接收的格式集合，以一组 MIME 类型表示。以下是 Google Chrome 在请求中发送的 `Accept` 标头：

```
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
```

此标头表明 Chrome 可以处理 HTML 和 XHTML 格式（XHTML 是 HTML 的一种符合 XML 规范的方言）、XML 以及 WEBP 图像格式。标头中的 `q` 值指定相对偏好，默认值为 1.0。为 `application/xml` 指定 `q` 值 0.9 告诉服务器 Chrome 会接受 XML 数据，但更倾向于处理 HTML 或 XHTML。最后一项 `*/*` 告诉服务器 Chrome 会接受任何格式，但其 `q` 值指定它是所指定类型中偏好最低的。综合所有这些信息，Chrome 发送的 `Accept` 标头向服务器提供了以下信息：

1.  Chrome 更倾向于接收 HTML 或 XHTML 数据或 WEBP 图像。

2.  如果这些格式不可用，则下一个最偏好的格式是 XML。

3.  如果没有可用的偏好格式，则 Chrome 会接受任何格式。

您可能认为可以通过设置 `Accept` 头来改变 MVC 应用程序接收请求的格式，但事实并非如此——或者说，目前还不能这样工作，因为还需要做一些准备工作。首先，这是一个 PowerShell 命令，它向 `GetObject` 方法发送一个 `GET` 请求，并附带一个 `Accept` 头，指定客户端只接受 XML 数据：

```
Invoke-WebRequest http://localhost:7000/api/content/object -Headers @{Accept="application/xml"} | select @{n='Content-Type';e={ $_.Headers."Content-Type" }}, Content
```

以下是结果，显示服务器发送了一个 `application/json` 响应：

```
Content-Type                    Content
------------                    -------
application/json; charset=utf-8 {"reservationId":100,
"clientName":"Joe",
"location":"Board Room"}
```

包含 `Accept` 头对格式没有影响，即使服务器向客户端发送了客户端未指定的格式。问题在于，默认情况下，MVC 被配置为仅支持 JSON，因此它没有其他可用的格式。MVC 不会返回错误，而是发送 JSON 数据，希望客户端能够处理它，即使它不是请求的 `Accept` 头指定的格式之一。

## 配置 JSON 序列化器

ASP.NET Core MVC 使用一个流行的第三方 JSON 包 `Json.Net` 来将对象序列化为 JSON。默认配置适用于大多数项目，但如果需要以特定方式创建 JSON，则可以更改配置。在 `Startup` 类中使用 `AddMvc().AddJsonOptions` 扩展方法，该方法提供对 `MvcJsonOptions` 对象的访问，通过该对象配置 `Json.Net` 包。有关可用配置选项的详细信息，请参见 [`www.newtonsoft.com/json`](http://www.newtonsoft.com/json)。

## 启用 XML 格式化

要查看内容协商的实际效果，您需要让 MVC 在用于编码响应数据的格式上有一些选择。尽管 JSON 已成为 Web 应用程序的默认格式，但 MVC 也可以支持将数据编码为 XML，如清单 20-15 所示。

> **提示**
>
> 您可以通过从 `Microsoft.AspNetCore.Mvc.Formatters.OutputFormatter` 类派生来创建自己的内容格式。这很少使用，因为创建自定义数据格式并不是公开应用程序数据的有用方式，而且最常见的格式——JSON 和 XML——已经实现。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using ApiControllers.Models;
namespace ApiControllers {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton();
services.AddMvc().AddXmlDataContractSerializerFormatters();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
清单 20-15. 在 ApiControllers 文件夹的 Startup.cs 文件中启用 XML 格式化
```

当 MVC 只有 JSON 格式可用时，它别无选择，只能将响应编码为 JSON。现在有了选择，您可以更全面地看到内容协商过程的工作方式。

> **提示**
>
> 我在清单 20-15 中使用了 `AddXmlDataContractSerializerFormatters` 扩展方法，但您也可以使用 `AddXmlSerializerFormatters` 扩展方法，它提供了对较旧序列化类的访问。如果您正在为较旧的 .NET 客户端生成 XML 内容，这种差异可能会有所帮助。

以下是再次请求 XML 数据的 PowerShell 命令：

```
Invoke-WebRequest http://localhost:7000/api/content/object -Headers @{Accept="application/xml"} | select @{n='Content-Type';e={ $_.Headers."Content-Type" }}, Content
```

运行此命令，您将看到现在服务器返回 XML 数据，而不是 JSON，如下所示（为简洁起见，我省略了 XML 命名空间属性）：

```
Content-Type                   Content
------------                   -------
application/xml; charset=utf-8 
Joe
Board Room
```

## 指定操作数据格式

您可以通过应用 `Produces` 属性来覆盖内容协商系统，并直接在操作方法上指定数据格式，如清单 20-16 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using ApiControllers.Models;
namespace ApiControllers.Controllers {
[Route("api/[controller]")]
public class ContentController : Controller {
[HttpGet("string")]
public string GetString() => "This is a string response";
[HttpGet("object")]
[Produces("application/json")]
public Reservation GetObject() => new Reservation {
ReservationId = 100,
ClientName = "Joe",
Location = "Board Room"
};
}
}
清单 20-16. 在 Controllers 文件夹的 ContentController.cs 文件中指定数据格式
```

`Produces`属性是一个过滤器，它更改`ObjectResult`对象的内容类型，这些对象由 MVC 在后台用于表示 API 控制器中的操作结果。该属性的参数指定将用于操作结果的格式，并且还可以指定其他允许的类型。`Produces`属性强制使用响应格式，这可以通过运行以下 PowerShell 命令看到：

```
(Invoke-WebRequest http://localhost:7000/api/content/object -Headers @{Accept="application/xml"}).Headers."Content-Type"
```

此命令显示对`/api/content/object` URL 的`GET`请求的响应中`Content-Type`头的值。运行该命令显示使用了 JSON，正如`Produces`属性所指定的，即使请求的`Accept`头指定应使用 XML。

## 从路由或查询字符串获取数据格式

`Accept`头并不总是由编写客户端的程序员控制，尤其是在使用旧浏览器或工具包进行开发时。对于这种情况，允许通过用于定位操作方法的路由或请求 URL 的查询字符串部分来请求响应的数据格式可能会很有帮助。第一步是在`Startup`类中定义简写值，这些值可用于在路由或查询字符串中引用格式。默认情况下有一个映射，其中`json`用作`application/json`的简写。在清单 20-17 中，我为 XML 添加了一个额外的映射。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using ApiControllers.Models;
using Microsoft.Net.Http.Headers;
namespace ApiControllers {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton();
services.AddMvc()
.AddXmlDataContractSerializerFormatters()
.AddMvcOptions(opts => {
opts.FormatterMappings.SetMediaTypeMappingForFormat("xml",
new MediaTypeHeaderValue("application/xml"));
});
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
清单 20-17. 在 ApiControllers 文件夹的 Startup.cs 文件中添加格式简写
```

`MvcOptions.FormatterMappings`属性用于设置和管理映射。在清单中，我使用了`SetMediaTypeMappingForFormat`方法来创建一个新的映射，使得简写`xml`将指向`application/xml`格式。下一步是将`FormatFilter`特性应用于某个操作方法，并可选地调整该操作的路由，使其包含一个`format`段变量，如清单 20-18 所示。

```
using Microsoft.AspNetCore.Mvc;
using ApiControllers.Models;
namespace ApiControllers.Controllers {
[Route("api/[controller]")]
public class ContentController : Controller {
[HttpGet("string")]
public string GetString() => "This is a string response";
[HttpGet("object/{format?}")]
[FormatFilter]
[Produces("application/json", "application/xml")]
public Reservation GetObject() => new Reservation {
ReservationId = 100,
ClientName = "Joe",
Location = "Board Room"
};
}
}
```

我已将`FormatFilter`特性应用于`GetObject`方法，并修改了该操作的路由，使其包含一个可选的`format`段。你不必一定要将`Produces`特性与`FormatFilter`特性结合使用，但如果这样做了，那么只有那些指定了`Produces`特性已配置格式的请求才会生效。指定了`Produces`特性未配置格式的请求将收到`404 - Not Found`响应。如果你不应用`Produces`特性，那么请求可以指定 MVC 已配置使用的任何格式。

我还将`application/xml`格式添加到了`Produces`特性中，以便该操作方法支持对 JSON 和 XML 的请求。

以下 PowerShell 命令在请求 URL 中指定了`xml`格式：

```
(Invoke-WebRequest http://localhost:7000/api/content/object/xml).Headers."Content-Type"
```

运行此命令将显示响应的内容类型，如下所示：

```
application/xml; charset=utf-8
```

`FormatFilter`特性会查找名为`format`的路由段变量，获取其包含的简写值，并从应用程序配置中检索关联的数据格式。然后，此格式将用于响应。如果没有可用的路由数据，则会同时检查查询字符串。以下是一个使用查询字符串请求 XML 的 PowerShell 命令：

```
(Invoke-WebRequest http://localhost:7000/api/content/object?format=xml).Headers."Content-Type"
```

由`FormatFilter`特性找到的格式会覆盖由`Accept`标头指定的任何格式，这将格式选择权交给了客户端开发者，即使在使用不允许设置`Accept`标头的工具包和浏览器时也是如此。

## 启用完整内容协商

对于大多数应用程序，在没有其他可用格式时发送 JSON 数据是一种明智的策略，因为 Web 应用程序客户端更可能错误地设置了其`Accept`标头，而不是无法处理 JSON。话虽如此，有些应用程序将不得不处理那些如果无论`Accept`标头如何都返回 JSON 就会引发问题的客户端。要使内容协商正常工作，需要在`Startup`类中进行两项配置更改，如清单 20-19 所示。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using ApiControllers.Models;
using Microsoft.Net.Http.Headers;
namespace ApiControllers {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton();
services.AddMvc()
.AddXmlDataContractSerializerFormatters()
.AddMvcOptions(opts => {
opts.FormatterMappings.SetMediaTypeMappingForFormat("xml",
new MediaTypeHeaderValue("application/xml"));
});
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```

# API 控制器与内容协商

`opts.RespectBrowserAcceptHeader = true;`

`opts.ReturnHttpNotAcceptable = true;`

```csharp
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
    app.UseStatusCodePages();
    app.UseDeveloperExceptionPage();
    app.UseStaticFiles();
    app.UseMvcWithDefaultRoute();
}
```

`RespectBrowserAcceptHeader`选项用于控制是否完全尊重`Accept`标头。`ReturnHttpNotAcceptable`选项用于控制在没有合适格式可用时，是否向客户端发送`406 - Not Acceptable`响应。

我还必须从操作方法中移除`Produces`特性，以便内容协商过程不被覆盖，如清单 20-20 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using ApiControllers.Models;

namespace ApiControllers.Controllers {
    [Route("api/[controller]")]
    public class ContentController : Controller {
        [HttpGet("string")]
        public string GetString() => "This is a string response";

        [HttpGet("object/{format?}")]
        [FormatFilter]
        //[Produces("application/json", "application/xml")]
        public Reservation GetObject() => new Reservation {
            ReservationId = 100,
            ClientName = "Joe",
            Location = "Board Room"
        };
    }
}
```

以下是一个 PowerShell 命令，它向`/api/content/object` URL 发送一个`GET`请求，并带有一个指定了应用程序无法提供的内容类型的`Accept`标头：

```powershell
Invoke-WebRequest http://localhost:7000/api/content/object -Headers @{Accept="application/custom"}
```

如果你运行此命令，你将看到显示 406 错误消息，向客户端表明服务器无法提供所请求的格式。

## 接收不同数据格式

当客户端向控制器发送数据时（例如在`POST`请求中），你可以使用`Consumes`特性指定不同的操作方法来处理特定的数据格式，如清单 20-21 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using ApiControllers.Models;

namespace ApiControllers.Controllers {
    [Route("api/[controller]")]
    public class ContentController : Controller {
        [HttpGet("string")]
        public string GetString() => "This is a string response";

        [HttpGet("object/{format?}")]
        [FormatFilter]
        //[Produces("application/json", "application/xml")]
        public Reservation GetObject() => new Reservation {
            ReservationId = 100,
            ClientName = "Joe",
            Location = "Board Room"
        };

        [HttpPost]
        [Consumes("application/json")]
        public Reservation ReceiveJson([FromBody] Reservation reservation) {
            reservation.ClientName = "Json";
            return reservation;
        }

        [HttpPost]
        [Consumes("application/xml")]
        public Reservation ReceiveXml([FromBody] Reservation reservation) {
            reservation.ClientName = "Xml";
            return reservation;
        }
    }
}
```

`ReceiveJson`和`ReceiveXml`操作都接受`POST`请求，它们之间的区别在于通过`Consumes`属性指定的数据格式，该属性检查`Content-Type`头以确定操作方法能否处理请求。结果是，当请求的`Content-Type`设置为`application/json`时，将使用`ReceiveJson`方法；但如果`Content-Type`头设置为`application/xml`，则将使用`ReceiveXml`方法。

## 总结

在本章中，我解释了 API 控制器在 MVC 应用程序中所扮演的角色。我演示了如何创建和测试 API 控制器，简要演示了如何使用 jQuery 发起异步 HTTP 请求，并解释了内容格式化过程。在下一章中，我将更详细地解释视图和视图引擎的工作原理。