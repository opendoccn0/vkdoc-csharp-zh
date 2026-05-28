# 二十、URL 路由：第一部分

在[第 19 章](19.html)中，我解释了 URL 路由是通过一个内置的消息处理程序集成到 Web API 调度过程中的。在本章中，我将解释 URL 路由在 Web API 应用中是如何工作的，并演示如何创建基于约定的路由，其中路由是在一个地方定义的，用于将请求匹配到整个应用中的控制器和操作，这就是所谓的基于约定的路由。在[第 21 章](21.html)中，我继续 URL 路由的话题，并向您展示一种不同的方法，它通过应用于控制器类和动作方法的属性来定义路由，称为直接或基于属性的路由。表 [20-1](#Tab1) 总结了这一章。

表 20-1。Chapter Summary

| 问题 | 解决办法 | 列表 |
| --- | --- | --- |
| 指定操作方法可以接收的 HTTP 谓词。 | 应用其中一个动词属性，比如`HttpGet`。 | 1–7 |
| 从请求 URL 获取操作方法。 | 在路线模板中定义一个名为`action`的可变线段。 | eight |
| 限制路由匹配的 URL。 | 增加固定线段的使用或应用约束。 | 9, 13–15 |
| 拓宽路由匹配的 URL。 | 使用默认段值和可选段。 | 10–12 |

## 准备示例项目

我将继续使用我在第 19 章中创建的调度项目，但是我需要做一些改变。清单 20-1 显示了在我删除了改变控制器类后缀的语句和注册消息处理程序的语句之后的`WebApiConfig.cs`文件，该消息处理程序导致调试器中断 POST 请求。

清单 20-1。WebApiConfig.cs 文件的内容

```
using System.Web.Http;

namespace Dispatch {
    public static class WebApiConfig {
        public static void Register(HttpConfiguration config) {
            config.MapHttpAttributeRoutes();
            config.Routes.MapHttpRoute(
                name: "DefaultApi",
                routeTemplate: "api/{controller}/{id}",
                defaults: new { id = RouteParameter.Optional }
            );
        }
    }
}
```

我还需要添加一个新的 Web API 控制器，这样我就可以在本章的后面定义指向它的路由。清单 20-2 显示了我添加到`Controllers`文件夹中的`TodayController.cs`文件的内容。

清单 20-2。TodayController.cs 文件的内容

```
using System;
using System.Web.Http;

namespace Dispatch.Controllers {
    public class TodayController : ApiController {
        public string DayOfWeek() {
            return DateTime.Now.ToString("dddd");
        }
    }
}
```

这是一个具有单个动作方法的控制器，它以字符串形式返回当天的名称。获取当前日期并不构成一个有趣的 web 服务，但是它的功能足以让我演示 Web API URL 路由系统是如何工作的。

我需要创建一个以控制器为目标的客户端，在清单 20-3 中你可以看到我添加到`HomeController.cs`文件中的动作方法。

清单 20-3。在 HomeController.cs 文件中添加操作

```
using System.Web.Mvc;

namespace Dispatch.Controllers {
    public class HomeController : Controller {
        public ActionResult Index() {
            return View();
        }
        public ActionResult Today() {
            return View();
        }
    }
}
```

新操作呈现关联的默认视图。您可以在清单 20-4 中看到这个视图，它显示了我在`/Views/Home`文件夹中创建的`Today.cshtml`文件的内容。

清单 20-4。Today.cshtml 文件的内容

```
@{ Layout = null;}
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Today</title>
    <link href="∼/Content/bootstrap.min.css" rel="stylesheet" />
    <link href="∼/Content/bootstrap-theme.min.css" rel="stylesheet" />
    <script src="∼/Scripts/jquery-2.1.0.min.js"></script>
    <script src="∼/Scripts/knockout-3.1.0.js"></script>
    <script src="∼/Scripts/today.js"></script>
    <style>
        body { padding-top: 10px; }
    </style>
</head>
<body class="container">
    <div class="alert alert-success" data-bind="css: { 'alert-danger': gotError }">
        <span data-bind="text: response()"></span>
    </div>
    <button class="btn btn-primary" data-bind="click: sendRequest">Get Day</button>
</body>
</html>
```

这也是我在本书的许多 MVC 视图中使用的基本方法。有一个 Bootstrap 样式的`div`元素提供关于客户端发出的 Ajax 请求的结果的信息，还有一个`button`元素使用 Knockout 调用 JavaScript 函数。`button`调用的 JavaScript 函数叫做`sendRequest`，我在`today.js`文件中定义了它，我把它添加到了`Scripts`文件夹中，如清单 20-5 所示。

清单 20-5。today.js 文件的内容

```
var response = ko.observable("Ready");
var gotError = ko.observable(false);

var sendRequest = function () {
    $.ajax("/api/today/dayofweek", {
        type: "GET",
        success: function (data) {
            gotError(false);
            response(data);
        },
        error: function (jqXHR) {
            gotError(true);
            response(jqXHR.status + " (" + jqXHR.statusText + ")");
        }
    });
};

$(document).ready(function () {
    ko.applyBindings();
});
```

### 测试应用更改

为了测试本章的更改，启动应用并使用浏览器导航到`/Home/Today` URL。这将导致 MVC 框架为浏览器呈现`Today.cshtml`视图。点击 Get Day 按钮，你会看到窗口顶部的 alert `div`元素显示 405(不允许方法)错误信息，如图 [20-1](#Fig1) 所示。

![A978-1-4842-0085-8_20_Fig1_HTML.jpg](img/A978-1-4842-0085-8_20_Fig1_HTML.jpg)

图 20-1。Testing the new controller

应用的默认路由配置与客户端发送给新的`Today` web 服务控制器定义的`DayOfWeek`动作方法的 Ajax 请求不匹配。我将在接下来的章节中解释为什么会这样，以及如何解决这个问题。

## 了解 URL 路由

URL 路由的目的是将 HTTP 请求与路由相匹配，路由包含生成路由数据的指令，这些数据由其他组件使用。

`HttpRoutingDispatcher`消息处理器负责处理`HttpRequestMessage`对象，以产生路由数据并将其分配给`HttpRequestContext`属性。图 [20-2](#Fig2) 显示了我在[第 19 章](19.html)中描述的详细信息。

![A978-1-4842-0085-8_20_Fig2_HTML.jpg](img/A978-1-4842-0085-8_20_Fig2_HTML.jpg)

图 20-2。

The Web API dispatch process

本章是关于图中的 URL 路由部分，它代表了路由系统处理请求的过程，这样一个 URL 将为`controller`和`id`属性产生路由数据值`products`和`1`。

`/api/products/1`

表 [20-2](#Tab2) 将 URL 路由放在上下文中。

**Note**

记住 URL 路由系统只是生成路由数据；它不使用这些数据来修改请求(除了设置`HttpRequest.RouteData`属性)或生成响应。那些任务由`HttpControllerDispatcher`和它的接口处理，我在[第 21 章](21.html)中描述过，并在[第 21 章](21.html)中再次返回。

表 20-2。

Putting URL Routing in Context

| 问题 | 回答 |
| --- | --- |
| 这是什么？ | URL 路由处理请求，以便提取调度过程中其他组件使用的数据，例如选择控制器和操作方法的类。 |
| 你应该什么时候使用它？ | URL 路由会自动应用于所有请求。 |
| 你需要知道什么？ | 在`WebApiConfig.cs`文件中定义的默认路由适合简单的 RESTful web 服务，但是大多数复杂的应用需要某种形式的定制。 |

### 了解路由类和接口

URL 路由中有四种重要的类型:`IHttpRoute`和`IHttpRouteData`接口以及`HttpRouteCollection`类。`IHttpRoute`接口描述了一条路线，Web API 提供了一个默认的实现——`HttpRoute`类，这在大多数应用中都有使用。在接下来的章节中，我将描述每一种类型以及它们定义的成员，我将在本章以及第 21 章中展示它们是如何协同工作的。为了快速参考，我在表 [20-3](#Tab3) 中总结了重要的类型。

表 20-3。

The Most Important URL Routing Classes and Interfaces

| 名字 | 描述 |
| --- | --- |
| `IHttpRoute` | 这个接口描述了一个路由。请参见“了解 IHttpRoute 接口”一节。 |
| `HttpRoute` | 这是`IHttpRoute`接口的默认实现。 |
| `IHttpRouteData` | 该接口描述了从请求中提取的数据值的集合。请参见“了解 IHttpRouteData 接口”一节。 |
| `HttpRouteData` | 这是`IHttpRouteData`接口的默认实现。 |
| `IHttpRouteConstraint` | 此接口定义了一个约束，用于限制路由匹配的请求。请参见“使用路由约束”一节。 |
| `HttpRouteCollection` | 这是注册路由和接收来自`HttpRoutingDispatcher`的请求的类。请参见“了解 HttpRouteCollection 类”一节。 |
| `HttpRoutingDispatcher` | 这个消息处理程序类将路由集成到调度过程中。参见[第十九章](19.html)。 |
| `RouteAttribute` | 该类定义了用于在控制器类和动作方法上创建直接路线的`Route`属性。见[第二十一章](21.html)。 |
| `RouteFactoryAttribute` | 此类允许定义自定义属性，以自定义直接路由的生成。参见[第二十一章](21.html)。 |
| `RoutePrefix` | 此属性用于定义路由模板前缀，该前缀适用于控制器上定义的所有直接路由。参见[第二十一章](21.html)。 |

使用我在表中描述的类，我可以更新我的调度流程图，如图 [20-3](#Fig3) 所示。我将在接下来的章节和第 19 章中解释不同的接口和类是如何工作的。

![A978-1-4842-0085-8_20_Fig3_HTML.jpg](img/A978-1-4842-0085-8_20_Fig3_HTML.jpg)

图 20-3。

Updating the dispatch diagram

#### 了解 IHttpRouteData 接口

`IHttpRouteData`接口描述了在处理请求时从请求中提取的数据值的集合。该接口定义了表 [20-4](#Tab4) 中所示的属性。

表 20-4。

The Properties Defined by the IHttpRouteData Interface

| 名字 | 描述 |
| --- | --- |
| `Route` | 返回生成路线数据的`IHttpRoute`对象 |
| `Values` | 返回一个包含路由数据的`IDictionary<string, object>` |

接口的实现是 URL 路由过程的结果，也是路由系统为其他组件提供请求数据的手段。

`Values`属性用于访问从请求中提取的路由数据。大多数路由数据被表示为`string`值，但是路由可以产生其他组件可能会发现有帮助的任何类型的数据，这就是为什么`Values`属性返回一个将键映射到对象的字典，而不仅仅是字符串。`IHttpRouteData`接口的默认实现是`HttpRouteData`类。

#### 了解 IHttpRoute 接口

路径由`IHttpRoute`接口描述，该接口定义了表 [20-5](#Tab5) 中列出的属性和方法。正如我在下一节中解释的，您通常间接地使用 route 对象，但是由`IHttpRoute`接口定义的属性和方法对于理解 URL 路由如何工作是有用的，并且您将在本章中看到它们返回的类型是如何组合在一起的。

表 20-5。

The Methods and Properties Defined by the IHttpRoute Interface

| 名字 | 描述 |
| --- | --- |
| `RouteTemplate` | 返回用于匹配请求的模板。请参见“使用路线模板”一节。 |
| `Defaults` | 当路由数据属性不包括在请求中时，返回一个用于为其提供默认值的`IDictionary<string, object>`。默认值通常被定义为一个动态对象，如“使用路由数据默认值”一节所示。 |
| `Constraints` | 返回一个用于限制路由匹配的请求范围的`IDictionary<string, object>`。约束通常被定义为一个动态对象，如“使用路由约束”一节所演示的。 |
| `DataTokens` | 返回一个`IDictionary<string, object>`，其中包含路由处理器可用的数据值。见[第二十一章](21.html)。 |
| `Handler` | 返回请求将被传递到的`HttpMessageHandler`。该属性覆盖标准调度过程。 |
| `GetRouteData(path, request)` | 由路由系统调用，为请求生成路由数据。 |

#### 了解 HttpRouteCollection 类

`HttpRouteCollection`类协调整个路由过程，因此，它扮演几个不同的角色。

首先，`HttpRouteCollection`提供了使用`HttpRoute`类创建新路由的`CreateRoute`方法，这是`IHttpRoute`接口的默认实现。有几种版本的`CreateRoute`方法，如表 [20-6](#Tab6) 所述。这是我在[第 19 章](19.html)中描述的基于约定的路由风格，用于在`WebApiConfig.cs`文件中定义路由。

表 20-6。

The HttpRouteCollection Methods for Creating New Routes

| 名字 | 描述 |
| --- | --- |
| `CreateRoute(template, defaults, constraints)` | 返回一个用指定的模板、默认值和约束条件配置的`IHttpRoute`实现对象 |

# 路由系统详解

## CreateRoute 方法

| `CreateRoute(template, defaults, constraints, tokens)` | 返回一个用指定的模板、默认值、约束和令牌配置的 `IHttpRoute` 实现对象 |
| --- | --- |
| `CreateRoute(template, defaults, constraints, tokens, handler)` | 返回一个已经用指定的模板、默认值、约束、令牌和消息处理程序配置的 `IHttpRoute` 实现对象 |

不同版本的 `CreateRoute` 方法都采用与 `IHttpRoute` 方法定义的属性直接对应的参数。使用 `CreateRoute` 方法允许您获得 `IHttpRoute` 接口的实现，而无需将您的代码与特定的实现类紧密耦合，尽管没有什么可以阻止您创建自己的接口实现或直接实例化 `HttpRoute` 类。

`CreateRoute` 方法创建了路由，但是它没有注册它，因此它将被用于匹配请求。`HttpRouteCollection` 类扮演的第二个角色是提供一个集合，用于注册路由以供应用使用。表 [20-7](#Tab7) 列出了提供采集功能的方法。

> **Note**
> 正如您将了解到的，路由被测试以查看它们是否匹配请求，这意味着路由被添加到集合中的顺序很重要。就像 MVC 框架一样，您应该首先添加最具体的路由，以便它们能够在更一般的路由之前匹配请求。

### 表 20-7：HttpRouteCollection 类定义的集合成员

| 名字 | 描述 |
| --- | --- |
| `Count` | 这将返回集合中的路线数。 |
| `Add(name, route)` | 这将向集合中添加一条新路线。 |
| `Clear()` | 这将从集合中移除所有路由。 |
| `Contains(route)` | 如果集合包含指定的路线，则返回 `true`。 |
| `ContainsKey(name)` | 如果集合包含具有指定名称的路由，则返回 `true`。 |
| `Insert(index, name, route)` | 这将在指定索引处插入具有指定名称的路由。 |
| `Remove(name)` | 这将从集合中移除具有指定名称的路由。 |
| `TryGetValue(name, out route)` | 这将尝试从集合中检索具有指定名称的路由。如果存在具有该名称的路由，该方法返回 `true` 并将该路由分配给 `out` 参数。 |
| `this[int]` | `HttpRouteCollection` 类定义了一个数组风格的索引器，它根据路线在集合中的位置来检索路线。 |
| `this[name]` | `HttpRouteCollection` 类定义了一个数组风格的索引器，该索引器根据路由的名称来检索路由。 |

如果使用 `HttpRouteCollection` 类方法，那么建立一个新的路由需要两步：调用 `CreateRoute` 方法创建一个新的 `IHttpRoute` 对象，调用 `Add` 或 `Insert` 方法将路由添加到集合中。

一种更常见的方法是使用在 `HttpRouteCollection` 类中定义的扩展方法，它允许在一个步骤中建立路由。表 [20-8](#Tab8) 显示了可用的扩展方法。

### 表 20-8：HttpRouteCollection 扩展方法

| 名字 | 描述 |
| --- | --- |
| `IgnoreRoute(name, template)` | 使用指定的名称和模板创建并注册一个路由，以防止 Web API 处理请求 |
| `IgnoreRoute(name, template, constraints)` | 使用指定的名称、模板和约束创建和注册路由，以防止 Web API 处理请求 |
| `MapHttpBatchRoute(name, template handler)` | 为 HTTP 请求的批处理创建和注册路由 |
| `MapHttpRoute(name, template)` | 使用指定的名称和模板创建并注册路由 |
| `MapHttpRoute(name, template, defaults)` | 使用指定的名称、模板和默认值创建并注册路由 |
| `MapHttpRoute(name, template, defaults, constraints)` | 使用指定的名称、模板、默认值和约束创建并注册管线 |
| `MapHttpRoute(name, template, defaults, constraints, handler)` | 使用指定的名称、模板、默认值、约束和消息处理程序创建并注册路由 |

### 了解路径属性

在 `System.Web.Http.Routing` 名称空间中定义为 `RouteAttribute` 类的 `Route` 属性直接应用于类和方法。这是直接或属性风格的路由，其中路由比 `WebConfig.cs` 文件中的路由更具体，并且与处理请求的代码一起定义。

> **Note**
> 对于使用应用于控制器类或动作方法的属性创建的路线，微软还没有确定明确的术语。它们在基于属性的路由和直接路由这两个术语之间切换，后者在 `System.Web.Http.Routing` 名称空间中的类名和接口名中被强调。你用哪个术语并不重要，但是我在这一章中尽量保持一致，使用直接路线。

## 使用基于约定的路由

在本节中，我将使用 `WebApiConfig.cs` 文件来定义一系列基于约定的路由，这些路由将展示匹配请求和生成路由数据的不同方式。许多技巧同样适用于直接路线，我在第 21 章中描述过。表 [20-9](#Tab9) 将基于约定的路由放在上下文中。

### 表 20-9：将基于约定的路由置于上下文中

| 问题 | 回答 |
| --- | --- |
| 这是什么？ | 基于约定的路由在一个位置——`WebApiConfig.cs` 文件中为整个应用定义了 URL 路由。另一种方法是通过对类和方法应用属性来定义路径，我在第 19 章中对此进行了描述。 |
| 你应该什么时候使用它？ | 正如我在第 21 章中所解释的，在基于约定的路由和用属性定义路由之间的选择很大程度上是个人偏好的问题。 |
| 你需要知道什么？ | 默认路由配置依赖于基于 HTTP 谓词的匹配操作方法。如果您想在 URL 中指定一个动作方法，请定义一个带有 `action` 变量段的自定义路线。有关详细信息，请参见“路由到新控制器”部分。 |

### 使用路线模板

模板是路由系统的核心，是匹配请求和从 URL 提取信息的起点。Web API 路由模板的工作方式与 MVC 框架中的相同，您可以在 `WebApiConfig.cs` 文件中看到一个 Web API 路由模板的示例，其中 Visual Studio 为 Web 服务设置了默认的基于约定的路由。

```csharp
using System.Web.Http;

namespace Dispatch {
    public static class WebApiConfig {
        public static void Register(HttpConfiguration config) {
            config.MapHttpAttributeRoutes();
            config.Routes.MapHttpRoute(
                name: "DefaultApi",
                routeTemplate: "api/{controller}/{id}",
                defaults: new { id = RouteParameter.Optional }
            );
        }
    }
}
```

路由系统将 URL 视为由 `/` 字符分隔的一系列段。`URL` [`http://myhost.com/api/products/1`](http://myhost.com/api/products/1) 有三段：`api`、`products` 和 `1`。（协议、端口和主机名都被忽略。）

> **Tip**
> 这里的术语有点混乱，因为在请求 URL 和路由模板中都有段。如果不能立即理解，不要担心——通过例子，一切都会变得清晰。

路由模板根据使用固定（或静态）和可变段系统请求的 URL 中的段来匹配请求。只有当固定段在相应的段中具有相同的文本时，它们才会匹配 URL。例如，默认路由的路由模板有一个固定段：`api`。这意味着路由将只匹配第一段是字符串 `api` 的 URL。路由模板不会匹配具有不同首段的 URL。

> **Tip**
> 定义的路线模板没有前导 `/` 字符。如果您确实放入了前导 `/`，那么当应用启动时将会抛出一个异常。

模板变量 `segments` 将匹配任何具有相应段的 URL，而不管段的值是什么。变量段用 `{` 和 `}` 字符表示，URL 段的值被分配给路由数据中指定名称的变量，称为段变量（容易混淆）。

默认布线模板包含两个可变线段，如下所示：

```
routeTemplate: "api/{controller}/{id}"
```

该模板将匹配任何包含三个片段的 URL，其中第一个片段是 `api`。第二和第三段的内容将被分配给名为 `controller` 和 `id` 的路由数据变量。

> **Tip**
> 您可以通过使用约束和默认值来改变路由模板匹配的 URL 集，我将在“控制路由匹配”一节中对此进行解释。

### 路由到新控制器

两个段变量在 Web API 中具有特殊的重要性：`controller` 和 `action`。正如我在[第 19 章](19.html)中解释的那样，`controller` 变量用于匹配将用于处理请求的控制器。`action` 变量可以用来指定控制器定义的动作方法，就像在 MVC 框架中一样，但是在默认路径中没有一个段来捕获这个变量。

这是因为默认情况下，Web API 使用请求中的 HTTP 动词来选择操作方法。我在[第 22 章](22.html)中详细解释了动作方法选择过程，但是作为 RESTful web 服务驱动的一部分，Web API 会注意 HTTP 请求的类型。

我在本章开始时添加的客户端代码无法到达新控制器的原因是，它包含的操作方法没有为选择过程提供执行默认操作方法选择所需的信息。

客户端请求的 URL 如下：

```
/api/today/dayofweek
```

`api` 前缀匹配路线模板开始处的固定线段。变量段为 `controller` 变量提取值 `today`，为 `id` 属性提取值 `dayofweek`。这没有为选择机制提供足够的信息来将请求与操作方法相匹配，这就是报告错误的原因。有两种方法可以让 Web API 将请求路由到新的控制器。

#### 将请求动词映射到操作方法

为动作方法选择机制提供所需信息的一种方法是指定动作方法可以处理哪些 HTTP 动词。对于我的示例控制器，我需要指定 GET 请求应该使用 `DayOfWeek` 动作方法，这是 jQuery 客户端正在发送的请求类型。你可以在清单 20-6 中看到我是如何做到的。

**清单 20-6。将 HTTP 谓词与 TodayController.cs 文件中的操作方法相关联**

```csharp
using System;
using System.Web.Http;

namespace Dispatch.Controllers {
    public class TodayController : ApiController {
        [HttpGet]
        public string DayOfWeek() {
            return DateTime.Now.ToString("dddd");
        }
    }
}
```

`HttpGet` 属性是 Web API 提供的一组属性之一，因此您可以指定一个动作方法可以接收哪些 HTTP 方法。不同的 HTTP 动词都有属性：`HttpGet`、`HttpPost`、`HttpPut` 等等。

如果您的控制器中的动作方法遵循 Web API RESTful 模式，您就不需要使用这些属性，这就是为什么我没有将属性应用到 `Products` 控制器中的动作方法。我在第 22 章中解释了 Web API 寻找匹配动作方法的动词的模式，但是对于本章来说，知道你可以使用一个动词属性提供选择动作方法所需的动词信息就足够了。

但是，需要谨慎，因为这很容易产生不必要的效果。使用动词属性允许默认路由将请求定向到 `DayOfWeek` 动作方法，但是它只使用被请求的 URL 的一部分。提醒一下，下面是默认的路线模板：

```
routeTemplate: "api/{controller}/{id}"
```

下面是 jQuery 用来发出 HTTP 请求的 `today.js` 文件的 URL：

```
$.ajax("/api/today/dayofweek")
```

问题在于，请求的 URL 中用于指定动作方法的部分被分配给了 `id` route 变量，当选择动作方法时，该变量被忽略。默认情况下，当选择一个动作方法时，只考虑 `controller` 变量的值和动词属性。为了演示这导致的效果，我给 `Today` 控制器添加了一个新的动作方法，如清单 20-7 所示。

**清单 20-7。向 TodayController.cs 文件添加新的操作方法**

```csharp
using System;
using System.Web.Http;

namespace Dispatch.Controllers {
    public class TodayController : ApiController {
        [HttpGet]
        public string DayOfWeek() {
            return DateTime.Now.ToString("dddd");
        }
        [HttpGet]
        public int DayNumber() {
            return DateTime.Now.Day;
        }
    }
}
```

如果您启动应用并单击 Get Day 按钮，您将看到一个 500（内部服务器错误）消息报告。F12 开发人员工具将允许您查看 web 服务发送的 HTTP 响应，其中包括以下消息：

```
Multiple actions were found that match the request
```

来自 web 服务的响应还包含一个堆栈跟踪，因此您可能需要仔细研究才能看到错误消息。出现错误是因为 Web API 无法确定请求是针对哪个操作方法的。当只有 `controller` 路由变量和由属性指定的动词可用于做出决策时，不可能区分动作方法。

> **Tip**
> 我会在第 25 章中解释如何正确处理错误。

#### 创建自定义路线模板

当控制器中的动作方法非常独特，选择过程可以区分它们时，`HttpGet` 属性和其他动词属性非常有用，但是解决这个问题的更好方法是定义一个自定义路由，该路由具有一个模板，该模板使用客户端发送的 URL 中的所有信息。清单 20-8 显示了我在 `WebApiConfig.cs` 文件中定义的路线。

**清单 20-8。在 WebApiConfig.cs 文件中定义自定义路由**

```csharp
using System.Web.Http;

namespace Dispatch {
    public static class WebApiConfig {
        public static void Register(HttpConfiguration config) {
            config.MapHttpAttributeRoutes();
            config.Routes.MapHttpRoute(
                name: "IncludeAction",
                routeTemplate: "api/{controller}/{action}"
            );
            config.Routes.MapHttpRoute(
                name: "DefaultApi",
                routeTemplate: "api/{controller}/{id}",
                defaults: new { id = RouteParameter.Optional }
            );
        }
    }
}
```

> **Caution**
> 我在清单 20-8 中添加的路由包含了一个常见的问题，它阻止了对 `Products` 控制器的请求正常工作。我在第 22 章中解释了问题是什么以及如何避免。

我使用过最简单的 `MapHttpRoute` 扩展方法，它只需要一个名称和一个路由模板。我的新路由定义了一个模板，它匹配客户端发送的 URL 中的所有段，并捕获最后一个段作为名为 `action` 的路由变量。这是在动作方法选择过程中使用的一个特殊变量——还有 `controller`，它被认为包含了将接收请求的动作方法的名称。如果路由数据包含一个 `action` 值，那么它将优先于 HTTP 动词用于选择操作方法。

> **Tip**
> 路由模板段通常只匹配一个 URL 段，但是您可以通过在模板的最后一个段前面加一个星号来使它匹配多个 URL 段，例如 `{*catchall}`。这个特性在 web 服务中并不经常需要，因为请求 URL 通常包含指向控制器（和可选的动作方法）所需的段和参数绑定所需的数据（如第 2 部分所述）。

URL 路由系统按照在 `HttpRouteCollection` 中定义的顺序评估路由，一旦找到匹配当前请求的路由，评估过程就会停止。`MapHttpRoute` 方法将新路由附加到集合的末尾，这意味着我必须在默认路由之前定义我的新路由，以确保它被要求路由来自客户端的请求。

### 指定路由参数名称

你会注意到我在清单 20-8 中使用了 C# 命名参数特性来表示哪个参数是路由名，哪个是模板，就像这样：

```csharp
config.Routes.MapHttpRoute(
    name: "IncludeAction",
    routeTemplate: "api/{controller}/{action}"
);
```

# 理解 URL 前缀

惯例是在 Web API URLs 前加上前缀`/api`，这就是为什么我在本章中定义的路由模板以一个固定的`/api`段开始。你不必遵循这个约定，但是你需要明白它为什么存在，忽略它会有什么影响。

URL 路由功能可用于 ASP.NET 家族的所有技术，并作为 ASP.NET 平台的一部分作为一个模块来实现。(有关模块及其工作原理的详细信息，请参见我的 Pro ASP.NET MVC 平台一书，由 Apress 出版。)

Web API 有自己的路由系统实现，但是当应用由 IIS 托管时——这在使用 MVC 框架时也是必需的——Web API 路由将与 MVC 路由合并成一个集合。

Web API 和 MVC 框架路由的排列顺序取决于`Global.asax`文件中定义的`Application_Start`方法。默认情况下，首先设置 Web API 路由，如下所示:

```csharp
void Application_Start(object sender, EventArgs e) {
    AreaRegistration.RegisterAllAreas();
    GlobalConfiguration.Configure(WebApiConfig.Register);
    RouteConfig.RegisterRoutes(RouteTable.Routes);
}
```

如果您愿意，您可以更改顺序，以便首先定义 MVC 路线。无论以哪种方式设置路由，您都必须确保请求被路由到应用的正确部分——这就是`/api`前缀的作用，它定义了一个固定的段，该段清楚地表示 web 服务请求，并允许它们被 Web API 路由捕获。

如果您停止使用前缀，那么您必须确保您的路由足够具体，能够捕获针对 Web API 控制器的请求，而不会匹配针对 MVC 控制器的请求。这需要仔细的路线规划和大量的测试。

如果您只是想交付一个没有前缀的 web 服务，那么可以颠倒`Global.asax`文件中路由配置语句的顺序，并为面向 MVC 控制器的请求使用一个`/mvc`前缀。

## 控制路线匹配

定义一个定制的路由已经解决了我的新客户机代码的问题，但是它导致了另一种问题。要查看发生了什么，启动应用，使用浏览器导航到`/Home/Index`并单击 Get One 按钮。您将看到显示 404(未找到)信息，如图 [20-5](#Fig5) 所示。

![A978-1-4842-0085-8_20_Fig5_HTML.jpg](img/A978-1-4842-0085-8_20_Fig5_HTML.jpg)

图 20-5。Receiving an error

单击“获取一个”按钮会导致客户端请求以下 URL:

`/api/products/2`

这个 URL 与清单 20-8 中定义的路由的路由模板相匹配。

```csharp
routeTemplate: "api/{controller}/{action}"
```

路由匹配请求并生成路由数据，该数据包含值分别为`products`和`2`的`controller`和`action`变量。`controller`变量很好——它包含请求所针对的 Web API 控制器的名称。问题出在`action`变量，它被赋予了特殊的含义，并导致动作方法选择过程寻找一个名为`2`的动作方法。因为没有这样的方法，所以 Web API 产生 404(未找到)响应。

URL 路由系统不知道单个段或段变量的意义(它甚至不知道动作方法选择过程赋予了`controller`和`action`变量特殊的意义)，因此它努力地定位其路由模板与请求匹配的路由，并使用它来产生路由数据。

在接下来的小节中，我将向您展示控制路由匹配请求方式的不同技术，允许更高的特异性(匹配更少的请求)和更高的通用性(匹配更多的请求)。表 [20-10](#Tab10) 将控制路线匹配置于上下文中。

表 20-10。Putting Controlling Route Matching in Context

| 问题 | 回答 |
| --- | --- |
| 这是什么？ | 可通过应用可选线段、默认值和约束条件来更改路径匹配的请求范围。 |
| 你应该什么时候使用它？ | 控制路由匹配在复杂的应用中非常有用，在这种应用中，很难将请求定向到正确的控制器和操作方法。 |
| 你需要知道什么？ | 如果您严重依赖默认值和约束来匹配请求，那么重新考虑应用的设计可能是值得的。Web API 应用中很少需要复杂的路由配置，这可能意味着一个结构性问题，可以通过简化和合并 Web 服务控制器来解决。 |

### 使用路由数据默认值

路由数据默认值是一种灵活的功能，允许您补充从请求 URL 提取的数据，以便控制路由匹配和控制器/操作选择过程。在接下来的部分中，我将向您展示如何使用默认值来限制和扩大路由匹配的 URL 的范围。

#### 使用段默认值来限制匹配

限制路由匹配的 URL 集的最直接方法是增加固定航段的数量。对于我的示例路由，我可以通过在静态段中包含控制器的名称来停止它匹配其他控制器的请求，如清单 20-9 所示。

清单 20-9。修复 `WebApiConfig.cs` 文件中自定义路由的控制器段

```csharp
using System.Web.Http;

namespace Dispatch {
    public static class WebApiConfig {
        public static void Register(HttpConfiguration config) {
            config.MapHttpAttributeRoutes();

            config.Routes.MapHttpRoute(
                name: "IncludeAction",
                routeTemplate: "api/today/{action}",
                defaults: new { controller = "today" }
            );

            config.Routes.MapHttpRoute(
                name: "DefaultApi",
                routeTemplate: "api/{controller}/{id}",
                defaults: new { id = RouteParameter.Optional }
            );
        }
    }
}
```

我删除了`controller`变量段，并用一个固定段替换它，这意味着路由模板将只匹配以`/api/today`开头的 URL。控制器选择过程——我在[第 19 章](19.html)中描述过——仍然需要一个`controller`路由变量的值，所以我使用了`defaults`参数来定义一组值，如果 URL 中没有值，这些值应该用于路由数据。

```csharp
defaults: new { controller = "today" }
```

默认值由动态对象指定，该对象的属性对应于要添加到路由数据中的变量。在这种情况下，只有一个属性——`controller`——它被设置为`today`，这样选择过程将把匹配的请求路由到`Today`控制器类。

#### 使用可选段来扩大匹配

默认值也可用于通过表示可选段来扩大路由匹配的 URL 集。这允许路由模板匹配不包含相应段的 URL，如清单 20-10 所示。

### 清单 20-10。在 WebApiConfig.cs 文件中使用可选的段

```csharp
config.Routes.MapHttpRoute(
    name: "IncludeAction",
    routeTemplate: "api/today/{action}/{day}",
    defaults: new {
        controller = "today",
        day = RouteParameter.Optional
    }
);
```

我已经定义了一个新的变量段，它将定义一个名为`day`的路由变量，并且我已经定义了一个相应的默认属性，它被设置为`RouteParameter.Optional`值。

这允许我的自定义路线匹配 URL，如`/api/today/dayofweek/1`（包含一个`day`段）和`/api/today/dayofweek`（不包含日段）。

仅仅扩大匹配的 URL 的范围本身并没有什么用处，但是在选择操作方法时会考虑到路由数据变量的存在。在清单 20-11 中，你可以看到我在`Today`控制器上定义的一个新的动作方法。

### 清单 20-11。在 TodayController.cs 文件中定义新的操作方法

```csharp
using System;
using System.Web.Http;

namespace Dispatch.Controllers {
    public class TodayController : ApiController {
        [HttpGet]
        public string DayOfWeek() {
            return DateTime.Now.ToString("dddd");
        }

        [HttpGet]
        public string DayOfWeek(int day) {
            return Enum.GetValues(typeof(DayOfWeek)).GetValue(day).ToString();
        }

        [HttpGet]
        public int DayNumber() {
            return DateTime.Now.Day;
        }
    }
}
```

**Tip**

注意，我仍然需要应用`HttpGet`属性。`action` route 数据变量有助于操作方法的选择过程，但是作为一种预防措施，Web API 仍然会在执行方法之前检查对应于 HTTP 动词的属性。我在[第 22 章](22.html)中详细解释了这个过程。

新的动作方法也称为`DayOfWeek`，但是它定义了一个`day`参数，该参数对应于自定义路线中的可选路段。当选择动作方法时，路线数据中出现的`day`变量将决定所选方法的版本。如果没有`day`值，那么将选择无参数的`DayOfWeek`方法。如果有一个`day`值，那么它将用于我在第 2 部分中描述的参数绑定过程，并且将使用另一个版本的`DayOfWeek`方法。

测试新动作方法最简单的方法是用 Postman。如果您向`/api/today/dayofweek`和`/api/today/dayofweek/4`发送 GET 请求，您将看到响应中返回不同的日期（除非您在星期四这样做，在这种情况下两种方法将返回相同的值）。对于周四的测试，请改叫`/api/today/dayofweek/5`。

#### 使用默认段值扩大匹配

我在上一节中使用默认值创建了一个可选的段，它允许更大范围的 URL 与动作方法相匹配。默认值的标准用法是通过为路由数据提供一个值，允许将一系列 URL 映射到单个操作方法，当请求 URL 中没有定义段时，将使用该值。清单 20-12 显示了我如何为自定义路线修改了`defaults`对象中的`day`属性的定义。

### 清单 20-12。在 WebApiConfig.cs 文件中为自定义路由设置默认值

```csharp
config.Routes.MapHttpRoute(
    name: "IncludeAction",
    routeTemplate: "api/today/{action}/{day}",
    defaults: new {
        controller = "today",
        day = 6
    }
);
```

我已经指定了默认值`6`。仅当路由与不包含`day`段的 URL 匹配时，才使用默认值。从我在本章开始时创建的 jQuery 客户端发送的 URL 是`/api/today/dayofweek`，因为没有`day`段，所以应用了默认值——这具有将请求视为 URL 实际上是`/api/today/dayofweek/6`的效果。当 URL 包含一个`day`段时，不使用默认值，所以总体效果是将所有 URL 以`/api/today/dayofweek`开头的请求指向带参数的`DayOfWeek` action 方法（我在清单 20-11 中定义了这个方法）。

要测试默认值，启动应用，使用浏览器导航到`/Home/Today`，并单击 Get Day 按钮。客户端发送的 URL 将不包含`day`段，因此将使用默认值，这意味着来自 action 方法的响应将始终是一周的第六天的名称，如图 [20-6](#Fig6) 所示。（至于。NET 而言，一周从星期日开始，这是第零天。根据您的日历和区域设置，您可能会得到不同的结果。）

![A978-1-4842-0085-8_20_Fig6_HTML.jpg](img/A978-1-4842-0085-8_20_Fig6_HTML.jpg)

图 20-6。The effect of a default value

### 使用路由约束

通过添加除匹配路由模板之外的附加检查，路由约束允许您缩小路由匹配的请求范围。在接下来的小节中，我将向您展示应用约束的不同方式。

**Caution**

仅使用约束来控制路径匹配，而不执行数据值的验证，这些数据值将被用作动作方法参数或者被第 2 部分中描述的参数绑定过程使用。验证传递给动作方法的数据是模型验证过程的工作，我在第 18 章中描述过。使用路由约束来执行验证将导致客户端收到包含错误数据的请求的 404（未找到）响应，这将使用户感到困惑，因为他们的客户端将有效的 URL 作为目标，但却使用了不合适的数据。模型验证允许您拒绝请求，并提供有关数据问题的信息。

#### 理解约束

约束使用在`System.Web.Http.Routing`名称空间中定义的`IHttpRouteConstraint`接口的实现来表达。以下是接口的定义:

```csharp
using System.Collections.Generic;
using System.Net.Http;

namespace System.Web.Http.Routing {
    public interface IHttpRouteConstraint {
        bool Match(HttpRequestMessage request, IHttpRoute route, string parameterName,
            IDictionary<string, object> values, HttpRouteDirection routeDirection);
    }
}
```

`IHttpRouteConstraint`接口定义了`Match`方法，向其传递约束匹配所需的参数:代表请求的`HttpRequestMessage`对象、试图匹配请求的`IHttpRoute`对象、应用约束的参数名以及包含请求匹配数据的字典。最后一个参数是一个`HttpRouteDirection`值，用于指示路由是应用于传入请求还是用于生成传出 URL。来自`Match`方法的响应确定路由是否能匹配请求；`true`的结果允许匹配，而`false`的结果阻止匹配。

#### 创建自定义约束

我在这一节的目标是创建一个约束，它将根据客户机发送的用户代理头匹配或拒绝请求。清单 20-13 显示了我添加到`Infrastructure`文件夹中的`UserAgentConstraint.cs`文件的内容。

### 清单 20-13。UserAgentConstraint.cs 文件的内容

```csharp
using System.Collections.Generic;
using System.Linq;
using System.Net.Http;
using System.Web.Http.Routing;

namespace Dispatch.Infrastructure {
    public class UserAgentConstraint : IHttpRouteConstraint {
        private string requiredUA;

        public UserAgentConstraint(string agentParam) {
            requiredUA = agentParam.ToLowerInvariant();
        }
    }
}
```

`public bool Match(HttpRequestMessage request, IHttpRoute route,`

`string parameterName, IDictionary<string, object> values,`

`HttpRouteDirection routeDirection) {`

`return request.Headers.UserAgent`

`.Where(x =>`

`x.Product != null && x.Product.Name != null &&`

`x.Product.Name.ToLowerInvariant().Contains(requiredUA))`

`.Count() > 0;`

`}`

`}`

`}`

此约束接收用于匹配用户代理字符串的构造函数参数。当调用`Match`方法时，我通过`HttpRequestMessage`对象获取`User-Agent`头的值，并检查它是否包含目标字符串。

Tip

你可以在第 21 章的[中看到一个约束操作段变量的例子。](21.html)

为了演示约束的使用，我在`WebApiConfig.cs`文件中定义了两条路线，如清单 20-14 所示。

### 清单 20-14。在 WebApiConfig.cs 文件中定义路由

```csharp
using System.Web.Http;
using Dispatch.Infrastructure;
namespace Dispatch {
    public static class WebApiConfig {
        public static void Register(HttpConfiguration config) {
            config.MapHttpAttributeRoutes();
            config.Routes.MapHttpRoute(
                name: "ChromeRoute",
                routeTemplate: "api/today/DayOfWeek",
                defaults: new { controller = "today", action = "dayofweek"},
                constraints: new { useragent = new UserAgentConstraint("Chrome") }
            );
            config.Routes.MapHttpRoute(
                name: "NotChromeRoute",
                routeTemplate: "api/today/DayOfWeek",
                defaults: new { controller = "today", action = "daynumber" }
            );
            config.Routes.MapHttpRoute(
                name: "DefaultApi",
                routeTemplate: "api/{controller}/{id}",
                defaults: new { id = RouteParameter.Optional }
            );
        }
    }
}
```

正如我在本节开始时提到的，约束应该仅用于控制请求是否匹配路由，而不是对将要传递给操作方法的数据进行验证。当您使用约束来选择相关的路线时，效果最好，如清单 20-14 所示。对`/api/today/dayofweek` URL 的所有请求都被路由到`Today`控制器，但是来自 Chrome 浏览器的请求被定向到`DayOfWeek`动作方法，而所有其他客户端都被定向到`DayNumber`动作方法。

启动应用，使用两个浏览器(一个必须是 Chrome，一个不能是 Chrome)导航到`/Home/Today` URL，就可以看到效果；然后单击获取日期按钮。web 服务发送的响应对于每个浏览器都是不同的，如图 [20-7](#Fig7) 所示，它展示了 Chrome 和 Internet Explorer。

![A978-1-4842-0085-8_20_Fig7_HTML.jpg](img/A978-1-4842-0085-8_20_Fig7_HTML.jpg)

图 20-7。

Using a custom constraint

## 使用内置约束

名称空间包含提供一系列内置约束的类。表 [20-11](#Tab11) 列出了约束类。

Caution

我不想没完没了地强调这一点，但是这些约束类很容易在错误的地方验证数据，产生 404(未发现)错误，这将混淆客户端应用和用户。见[第 18 章](18.html)了解模型验证过程的细节，当客户端发送的数据不能使用时，该过程可用于返回有意义的错误。

表 20-11。

The Built-in Route Constraint Classes

<colgroup><col> <col></colgroup>

| 名字 | 描述 |
| --- | --- |
| `AlphaRouteConstraint` | 当段变量仅包含字母字符时，匹配路线。 |
| `BoolRouteConstraint` | 当段变量只包含`true`或`false`时匹配一条路线。 |
| `DateTimeRouteConstraint` | 当段变量可以被解析为一个`DateTime`对象时，匹配一条路线。 |
| `DecimalRouteConstraint` `DoubleRouteConstraint` `FloatRouteConstraint` `IntRouteConstraint` `LongRouteConstraint` | 当段变量可以被解析为`decimal`、`double`、`float`、`int`或`long`值时，匹配路线。 |
| `HttpMethodConstraint` | 当用特定动词发出请求时，匹配路由。(这个类是在`System.Web.Http.Routing`名称空间中定义的。) |
| `MaxLengthRouteConstraint` `MinLengthRouteConstraint` | 当线段变量是具有最大或最小长度的`string`时，匹配一条路线。 |
| `MaxRouteConstraint` `MinRouteConstraint` | 当航段变量是具有最大值或最小值的`int`时，匹配一条路线。 |
| `RangeRouteConstraint` | 当航段变量是一个值范围内的`int`时，匹配一条路线。 |
| `RegexRouteConstraint` | 当段变量与正则表达式匹配时，匹配路径。 |

在清单 20-15 中，你可以看到我是如何使用`RegExpRouteConstraint`类来允许路由匹配有限范围的控制器名的。

### 清单 20-15。在 WebApiConfig.cs 文件中使用内置约束

```csharp
using System.Web.Http;
using Dispatch.Infrastructure;
using System.Web.Http.Routing.Constraints;
namespace Dispatch {
    public static class WebApiConfig {
        public static void Register(HttpConfiguration config) {
            config.MapHttpAttributeRoutes();
            config.Routes.MapHttpRoute(
                name: "ChromeRoute",
                routeTemplate: "api/today/{action}",
                defaults: new { controller = "today" },
                constraints: new {
                    useragent = new UserAgentConstraint("Chrome"),
                    action = new RegexRouteConstraint("daynumber|othermethod")
                }
            );
            config.Routes.MapHttpRoute(
                name: "NotChromeRoute",
                routeTemplate: "api/today/DayOfWeek",
                defaults: new { controller = "today", action = "daynumber" }
            );
            config.Routes.MapHttpRoute(
                name: "DefaultApi",
                routeTemplate: "api/{controller}/{id}",
                defaults: new { id = RouteParameter.Optional }
            );
        }
    }
}
```

我已经在路线模板中添加了一个`action`变量段，并使用`RegexRouteConstraint`类来限制匹配到`daynumber`和`othermethod`的路线的值的范围。

Tip

没有由`Today`控制器定义的`othermethod`动作。正如我前面解释的，路由系统无法洞察它从请求中提取的数据，这扩展到了约束和默认值。URL 系统不知道动作方法选择过程对`action`路由变量给予了特别的关注，因此没有办法——也没有兴趣——确保约束值是有用的。

注意，我已经将`RegexRouteConstraint`对象赋给了用于设置`constraints`属性的动态对象中的一个名为`action`的属性。这是您告诉路由系统约束适用于哪个路由数据变量的方式。

如果使用 Chrome，我的约束的效果是防止路由匹配我在本章开始时创建的客户机发送的请求——这是因为客户机不能产生匹配组合约束的用户代理和 URL 的组合。因此，Chrome 中的客户端向`Today`控制器发出的所有请求都将被`NotChromeRoute`匹配并被导向`DayNumber`动作，如图 [20-8](#Fig8) 所示。

![A978-1-4842-0085-8_20_Fig8_HTML.jpg](img/A978-1-4842-0085-8_20_Fig8_HTML.jpg)

图 20-8。

The effect of a route constraint

## 摘要

在这一章中，我解释了 URL 路由如何适应调度过程，并向您展示了如何创建基于约定的路由来匹配请求。我向您展示了如何使用路由模板来配置基本匹配，以及如何通过默认值和约束来更改基本匹配。在下一章中，我将描述如何创建直接路线，其中路线是通过将属性应用于控制器或动作方法来指定的。