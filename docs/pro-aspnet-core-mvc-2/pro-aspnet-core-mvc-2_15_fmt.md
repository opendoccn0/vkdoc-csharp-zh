# 19. 过滤器

过滤器将额外逻辑注入到 MVC 请求处理中。它们提供了一种简单而优雅的方式来实现横切关注点——这个术语指的是在整个应用程序中使用的功能，并且不能整齐地放在任何一个地方，否则会破坏关注点分离。横切关注点的经典示例包括日志记录、授权和缓存。在本章中，我将向你展示 MVC 支持的不同类别的过滤器、如何创建和使用自定义过滤器，以及如何控制它们的执行。表 19-1 将过滤器置于上下文中。

**表 19-1. 将过滤器置于上下文中**

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 过滤器用于将逻辑应用于动作方法，而无需向控制器类添加代码。 |
| 为什么它们有用？ | 过滤器允许应用不属于经典 MVC 模式定义中动作部分的代码。结果是更简单的控制器类和可在整个应用程序中应用的可重用功能。 |
| 如何使用它们？ | 有不同类型的过滤器，MVC 以不同方式使用它们。创建过滤器最常见的方法是创建一个类，该类继承 MVC 为你所需的过滤器类型提供的属性。 |
| 是否有任何陷阱或限制？ | 不同类型过滤器提供的功能重叠，可能难以确定需要哪种类型。 |
| 是否有替代方案？ | 没有，过滤器是核心 MVC 功能，用于实现常用功能，例如授权。 |

表 19-2 总结了本章内容。

**表 19-2. 章节总结**

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 将额外逻辑注入请求处理 | 将过滤器应用于控制器或其动作方法 | 6–9 |
| 限制对动作的访问 | 使用授权过滤器 | 10, 11 |
| 将通用逻辑注入请求处理过程 | 使用动作过滤器 | 12–14 |
| 检查或修改动作方法产生的结果 | 使用结果过滤器 | 15–19 |
| 处理错误 | 使用异常过滤器 | 20, 21 |
| 在过滤器中使用服务 | 在过滤器构造函数中声明依赖关系，在 `Startup` 类中注册服务，并使用 `TypeFilter` 属性应用过滤器 | 22–26 |
| 对过滤器进行生命周期管理 | 使用依赖注入生命周期在 `Startup` 类中注册过滤器，并使用 `ServiceFilter` 属性应用过滤器 | 27–29 |
| 将过滤器应用于应用程序中的每个动作方法 | 使用全局过滤器 | 30–32 |
| 更改过滤器执行的顺序 | 使用 `Order` 参数 | 33–36 |

### 准备示例项目

对于本章，我采用了与最近章节相同的方法来创建示例应用程序。我使用 ASP.NET Core Web 应用程序（.NET Core）模板创建了一个名为 `Filters` 的新空项目。清单 19-1 显示了我对 `Startup` 类所做的更改，以启用 MVC 框架和开发所需的其他中间件。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
namespace Filters {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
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
清单 19-1.
Filters 文件夹中 Startup.cs 文件的内容
```

### 启用 SSL

本章中的一些示例需要使用 SSL，而 SSL 默认是禁用的。要启用 SSL，请从 Visual Studio 的“项目”菜单中选择“Filter 属性”，然后在“调试”选项卡中勾选“启用 SSL”选项，如图 19-1 所示。请记下分配的端口，每个项目的端口都会不同。

![A338050_7_En_19_Fig1_HTML.jpg](img/A338050_7_En_19_Fig1_HTML.jpg)

图 19-1. 启用 SSL

### 创建控制器和视图

本章中的控制器很简单，因为重点是将逻辑放在应用程序的其他位置。我创建了 `Controllers` 文件夹，添加了一个名为 `HomeController.cs` 的类文件，并用它来定义清单 19-2 中所示的控制器。

```
using Microsoft.AspNetCore.Mvc;
namespace Filters.Controllers {
public class HomeController : Controller {
public ViewResult Index() => View("Message",
"This is the Index action on the Home controller");
}
}
清单 19-2.
Controllers 文件夹中 HomeController.cs 文件的内容
```

该操作方法渲染一个名为 `Message` 的视图，并将一个字符串作为视图数据传递。我创建了 `Views/Shared` 文件夹，并添加了一个名为 `Message.cshtml` 的 Razor 视图文件，其标记如清单 19-3 所示。

```
@{ Layout = null; }

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Filters</title>
    <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.css" />
</head>
<body>
    <div class="panel panel-default">
        <div class="panel-body">
            @if (Model is string) {
                @Model
            } else if (Model is IDictionary<string, string>) {
                <table class="table table-sm table-bordered table-striped">
                    <tr><th>Name</th><th>Value</th></tr>
                    @foreach (var kvp in Model as IDictionary<string, string>) {
                        <tr><td>@kvp.Key</td><td>@kvp.Value</td></tr>
                    }
                </table>
            }
        </div>
    </div>
</body>
</html>

清单 19-3.
Views/Shared 文件夹中 Message.cshtml 文件的内容
```

此视图是弱类型的，将显示一个 `string` 或一个 `Dictionary<string, string>`，如果是后者，则会显示一个表格。

该视图依赖于 Bootstrap CSS 包来为 HTML 元素设置样式。为了将 Bootstrap 添加到项目中，我使用了 Bower 配置文件项模板，在项目根文件夹中创建了 `bower.json` 文件，并将 Bootstrap 包添加到 `dependencies` 部分，如清单 19-4 所示。

```
{
"name": "asp.net",
"private": true,
"dependencies": {
"bootstrap": "4.0.0-alpha.6"
}
}
清单 19-4.
在 Filters 文件夹的 bower.json 文件中添加 Bootstrap 包
```

最后的准备工作是在 `Views` 文件夹中创建 `_ViewImports.cshtml` 文件，该文件设置了内置的标签助手，以便在 Razor 视图中使用，如清单 19-5 所示。

# 使用过滤器

```
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
清单 19-5.
Views 文件夹中 _ViewImports.cshtml 文件的内容
```

如果你运行该应用程序，将看到如图 19-2 所示的输出。

![A338050_7_En_19_Fig2_HTML.jpg](img/A338050_7_En_19_Fig2_HTML.jpg)

图 19-2. 运行示例应用程序

**提示**

系统可能会提示你信任 Visual Studio 生成的证书。请接受此选项，这与本章中依赖 SSL 的示例有关。

过滤器允许将原本会在操作方法中应用的逻辑从控制器中移除，并定义在一个可重用的类中。例如，假设我想确保操作方法只能通过 HTTPS 访问，而不能通过常规的非加密 HTTP 访问。`HttpRequest` 上下文对象提供了判断是否使用 HTTPS 所需的信息，如清单 19-6 所示。

```
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Http;
namespace Filters.Controllers {
public class HomeController : Controller {
public IActionResult Index() {
if (!Request.IsHttps) {
return new StatusCodeResult(StatusCodes.Status403Forbidden);
} else {
return View("Message",
"This is the Index action on the Home controller");
}
}
}
}
清单 19-6.
在 Controllers 文件夹的 HomeController.cs 文件中测试 HTTPS
```

这就是不使用过滤器处理 HTTPS 问题的方法。如果你运行该应用程序，浏览器将请求项目的非 HTTPS 默认 URL，`Index` 操作方法通过返回一个 `StatusCodeResult` 来处理该请求，该结果会在响应中发送 HTTP 403 状态码（如第 17 章所述）。如果你请求 HTTPS 默认 URL（对我来说是 `https://localhost:44318`），`Index` 操作方法将通过渲染 `Message` 视图来响应（在浏览器显示结果之前，你可能需要确认一个安全警告）。图 19-3 显示了这两种结果。

![A338050_7_En_19_Fig3_HTML.jpg](img/A338050_7_En_19_Fig3_HTML.jpg)

图 19-3. 限制对 HTTPS 请求的访问

**提示**

如果你没有得到本节示例所期望的结果，请清除浏览器的历史记录。浏览器通常会拒绝向生成 SSL 错误的服务器发送请求，这是一个良好的安全实践，但在开发过程中可能会令人沮丧。

清单 19-6 中的代码可以工作，但存在问题。第一个问题是，操作方法中包含的代码更多是关于实现安全策略，而不是处理请求、更新模型和选择响应。更严重的问题是，在操作方法中包含 HTTP 检测代码的可扩展性不好，并且必须在控制器中的每个操作方法中重复，如清单 19-7 所示。

```
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
namespace Filters.Controllers {
public class HomeController : Controller {
public IActionResult Index() {
if (!Request.IsHttps) {
return new StatusCodeResult(StatusCodes.Status403Forbidden);
} else {
return View("Message",
"This is the Index action on the Home controller");
}
}
public IActionResult SecondAction() {
if (!Request.IsHttps) {
return new StatusCodeResult(StatusCodes.Status403Forbidden);
} else {
return View("Message",
"This is the SecondAction action on the Home controller");
}
}
}
}
清单 19-7.
在 Controllers 文件夹的 HomeController.cs 文件中添加一个操作方法
```

我必须记住在我希望要求 HTTPS 的每个控制器的每个操作方法中实现相同的检查。实现安全策略的代码占据了（诚然简单的）控制器的很大一部分，这使得控制器更难理解，而且我迟早会忘记将其添加到新的操作方法中，从而在我的安全策略中留下漏洞。这就是过滤器可以解决的问题类型，如清单 19-8 所示。

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
namespace Filters.Controllers {
public class HomeController : Controller {
[RequireHttps]
public ViewResult Index() => View("Message",
"This is the Index action on the Home controller");
[RequireHttps]
public ViewResult SecondAction() => View("Message",
"This is the SecondAction action on the Home controller");
}
}
清单 19-8. 在 Controllers 文件夹的 HomeController.cs 文件中应用过滤器
```

`RequireHttps` 属性将其中一个内置过滤器应用于 `HomeController` 类。它限制对操作方法的访问，仅支持 HTTPS 请求，并允许我从每个方法中移除安全代码，专注于处理成功的请求。

> **注意**

> `RequireHttps` 过滤器的工作方式与我在清单 19-7 中的自定义代码不完全相同。对于 `GET` 请求，`RequireHttps` 属性会将客户端重定向到最初请求的 URL，但它是通过使用 `https` 方案来实现的，因此对 `http://localhost/Home/Index` 的请求将被重定向到 `https://localhost/Home/Index`。这对于大多数已部署的应用程序来说是有意义的，但在开发过程中则不然，因为 HTTP 和 HTTPS 位于不同的本地端口上。`RequireHttpsAttribute` 类定义了一个名为 `HandleNonHttpsRequest` 的受保护方法，你可以重写该方法来更改行为。或者，我在“使用授权过滤器”部分从头重新创建了原始功能。

当然，我仍然需要记得将 `RequireHttps` 属性应用于每个操作方法，这意味着我可能会忘记。但过滤器有一个有用的技巧：将属性应用于控制器类与将其应用于每个单独的操作方法具有相同的效果，如清单 19-9 所示。

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
namespace Filters.Controllers {
[RequireHttps]
public class HomeController : Controller {
public ViewResult Index() => View("Message",
"This is the Index action on the Home controller");
public ViewResult SecondAction() => View("Message",
"This is the SecondAction action on the Home controller");
}
}
清单 19-9. 在 Controllers 文件夹的 HomeController.cs 文件中将过滤器应用于所有操作方法
```

过滤器可以以不同的粒度级别应用。如果你想限制对某些操作（而非其他操作）的访问，那么你可以将 `RequireHttps` 属性仅应用于这些方法。如果你想保护所有操作方法，包括将来添加到控制器中的任何方法，那么可以将 `RequireHttps` 属性应用于该类。如果你想将过滤器应用于应用程序中的每个操作，那么可以使用全局过滤器，我将在本章后面介绍。

## 理解过滤器

# 过滤器的幕后机制

现在你已经了解了过滤器的使用方法，是时候解释幕后发生的事情了。过滤器实现了 `IFilterMetadata` 接口，该接口位于 `Microsoft.AspNetCore.Mvc.Filters` 命名空间中。以下是其定义：

```csharp
namespace Microsoft.AspNetCore.Mvc.Filters {
public interface IFilterMetadata { }
}
```

该接口是空的，不要求过滤器类实现任何特定行为。这是因为有几种不同类型的过滤器，每种都以不同的方式工作并用于不同的目的。

表 19-3 列出了每种类型的过滤器、定义它们的接口以及它们的作用。（MVC 还支持其他类型的过滤器，但它们不直接使用。相反，它们被集成到我将在其他章节中描述的功能中，并通过特定属性应用，包括我在第 20 章中描述的 `Produces` 和 `Consumes` 属性。）

**表 19-3. 不同类型的过滤器**

| 过滤器 | 接口 | 描述 |
| --- | --- | --- |
| `Authorization` | `IAuthorizationFilter` `IAsyncAuthorizationFilter` | 这种类型的过滤器用于应用应用程序的安全策略，包括用户授权。 |
| `Action` | `IActionFilter` `IAsyncActionFilter` | 这种类型的过滤器用于在执行操作方法之前或之后立即执行工作。 |
| `Result` | `IResultFilter` `IAsyncResultFilter` | 这种类型的过滤器用于在处理操作方法的结果之前或之后立即执行工作。 |
| `Exception` | `IExceptionFilter` `IAsyncExceptionFilter` | 这种类型的过滤器用于处理异常。 |

表中的描述比较模糊，因为你可以将过滤器用于广泛的任务，仅受限于你的想象力和需要解决的问题。随着我深入介绍过滤器的工作原理，这一点会变得清晰，但现在有两个重要的点需要理解。

首先，表 19-3 中每种类型的过滤器都有两个不同的接口。过滤器可以同步或异步地执行其工作，例如，同步结果过滤器实现 `IResultFilter` 接口，而异步结果过滤器则实现 `IAsyncResultFilter` 接口。

其次，过滤器按特定顺序执行。授权过滤器首先执行，然后是操作过滤器，最后是结果过滤器。异常过滤器仅在抛出异常时执行，这会中断正常的执行顺序。

## 获取上下文数据

过滤器以 `FilterContext` 对象的形式提供上下文数据。`FilterContext` 类派生自 `ActionContext`，而 `ActionContext` 也是我在第 17 章中描述的 `ControllerContext` 类的基类。为方便起见，表 19-4 列出了从 `ActionContext` 类继承的属性，以及 `FilterContext` 定义的附加属性。

**表 19-4. FilterContext 属性**

| 名称 | 描述 |
| --- | --- |
| `ActionDescriptor` | 此属性返回一个 `ActionDescriptor` 对象，该对象描述了操作方法。 |
| `HttpContext` | 此属性返回一个 `HttpContext` 对象，该对象提供了 HTTP 请求和将作为响应发送的 HTTP 响应的详细信息。 |
| `ModelState` | 此属性返回一个 `ModelStateDictionary` 对象，该对象用于验证客户端发送的数据，如第 27 章所述。 |
| `RouteData` | 此属性返回一个 `RouteData` 对象，该对象描述了路由系统处理请求的方式，如第 15 章所述。 |
| `Filters` | 此属性返回已应用于操作方法的过滤器列表，表示为 `IList<IFilterMetadata>`。 |

## 使用授权过滤器

授权过滤器用于实现应用程序的安全策略。授权过滤器在其他类型的过滤器之前以及操作方法执行之前执行。以下是 `IAuthorizationFilter` 接口的定义：

```csharp
namespace Microsoft.AspNetCore.Mvc.Filters {
public interface IAuthorizationFilter : IFilterMetadata {
void OnAuthorization(AuthorizationFilterContext context);
}
}
```

调用 `OnAuthorization` 方法是为了让过滤器有机会授权请求。对于异步授权过滤器，以下是 `IAsyncAuthorizationFilter` 接口的定义：

```csharp
using System.Threading.Tasks;
namespace Microsoft.AspNetCore.Mvc.Filters {
public interface IAsyncAuthorizationFilter : IFilterMetadata {
Task OnAuthorizationAsync(AuthorizationFilterContext context);
}
}
```