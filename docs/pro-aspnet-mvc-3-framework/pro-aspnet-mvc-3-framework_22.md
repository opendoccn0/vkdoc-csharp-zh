# 排版后的文本

此约束将允许路由仅匹配 `action` 段值为 `Index` 或 `About` 的 URL。约束是共同应用的，因此对 `action` 变量施加的限制与对 `controller` 变量施加的限制相结合。这意味着清单 11-21 中的路由仅在 `controller` 变量以字母 `H` 开头且 `action` 变量为 `Index` 或 `About` 时才会匹配 URL。现在，您应该明白我们所说的创建非常精确的路由的含义了。

### 使用 HTTP 方法约束路由

我们可以约束路由，使其仅在通过特定 HTTP 方法请求时才匹配 URL，如清单 11-22 所示。

*清单 11-22. 基于 HTTP 方法约束路由*

```
public static void RegisterRoutes(RouteCollection routes) {
    routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
        new { controller = "Home", action = "Index", id = UrlParameter.Optional },
        new { controller = "^H.*", action = "Index|About",
              httpMethod = new HttpMethodConstraint("GET") },
        new[] { "URLsAndRoutes.Controllers" });
}
```

指定 HTTP 方法约束的格式略显奇怪。我们给属性起什么名字并不重要，只要将其赋值为 `HttpMethodConstraint` 类的一个实例即可。在清单中，我们将约束属性命名为 `httpMethod`，以帮助其与我们之前定义的基于值的约束区分开来。

**注意** 通过 HTTP 方法约束路由的能力与使用 `HttpGet` 和 `HttpPost` 等特性限制操作方法的能力无关。路由约束在请求管道中处理得更早，它们决定了处理请求所需的控制器和操作方法的名称。操作方法特性用于确定控制器将使用哪个具体的操作方法为请求提供服务。我们将在第 14 章详细介绍如何处理不同类型的 HTTP 方法（包括更不常见的如 `PUT` 和 `DELETE` 等方法）。

我们将想要支持的 HTTP 方法名称作为字符串参数传递给 `HttpMethodConstraint` 类的构造函数。在清单中，我们将路由限制为 `GET` 请求，但我们也可以轻松地添加对其他方法的支持，如下所示：

```
...
httpMethod = new HttpMethodConstraint("GET", "POST") },
...
```

### 单元测试：路由约束

在测试受约束的路由时，测试能够匹配的 URL 和您试图排除的 URL 都很重要，您可以使用本章开头介绍的辅助方法来完成此操作。

例如，以下是我们用于测试清单 11-20 中定义的路由的测试方法：

```
[TestMethod]
public void TestIncomingRoutes() {
    TestRouteMatch("~/", "Home", "Index");
    TestRouteMatch("~/Home", "Home", "Index");
    TestRouteMatch("~/Home/Index", "Home", "Index");
    TestRouteMatch("~/Home/About", "Home", "About");
    TestRouteMatch("~/Home/About/MyId", "Home", "About", new { id = "MyId" });
    TestRouteMatch("~/Home/About/MyId/More/Segments", "Home", "About", new {
        id = "MyId",
        catchall = "More/Segments"
    });
    TestRouteFail("~/Home/OtherAction");
    TestRouteFail("~/Account/Index");
    TestRouteFail("~/Account/About");
}
```

我们的辅助方法还包括对测试 HTTP 方法约束的支持。我们只需将要测试的 HTTP 方法作为参数传递给 `TestRouteMatch` 和 `TestRouteFail` 方法，如下面的测试方法所示，该方法测试了清单 11-21 中定义的路由：

```
[TestMethod]
public void RegisterRoutesTest() {
    TestRouteMatch("~/", "Home", "Index", null, "GET");
    TestRouteFail("~/", "POST");
}
```

如果您不指定 HTTP 方法，辅助方法默认使用 `GET` 方法。

### 定义自定义约束

如果标准约束不能满足您的需求，您可以通过实现 `IRouteConstraint` 接口来定义自己的自定义约束。清单 11-23 演示了一个自定义约束，它作用于浏览器作为请求一部分提供的用户代理信息。

*清单 11-23. 创建自定义路由约束*

```
using System.Web;
using System.Web.Routing;

namespace URLsAndRoutes.Infrastructure {
    public class UserAgentConstraint : IRouteConstraint {
        private string requiredUserAgent;

        public UserAgentConstraint(string agentParam) {
            requiredUserAgent = agentParam;
        }

        public bool Match(HttpContextBase httpContext, Route route, string parameterName,
            RouteValueDictionary values, RouteDirection routeDirection) {
            return httpContext.Request.UserAgent != null &&
                httpContext.Request.UserAgent.Contains(requiredUserAgent);
        }
    }
}
```

`IRouteConstraint` 接口定义了 `Match` 方法，实现可以使用该方法向路由系统指示其约束是否已满足。`Match` 方法的参数提供了对来自客户端的请求、正在评估的路由、约束的参数名称、从 URL 中提取的段变量以及请求是检查传入还是传出 URL 的详细信息。在我们的示例中，我们检查客户端请求的 `UserAgent` 属性值，看它是否包含传递给构造函数的值。清单 11-24 展示了我们在路由中使用的自定义约束。

*清单 11-24. 在路由中应用自定义约束*

```
public static void RegisterRoutes(RouteCollection routes) {
    routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
        new { controller = "Home", action = "Index", id = UrlParameter.Optional },
        new {
            controller = "^H.*", action = "Index|About",
            httpMethod = new HttpMethodConstraint("GET", "POST"),
            customConstraint = new UserAgentConstraint("IE")
        },
        new[] { "URLsAndRoutes.Controllers" });
}
```

在清单中，我们约束了路由，使其仅匹配来自用户代理字符串包含 `IE` 的浏览器的请求，这包括来自微软浏览器的请求。

**注意** 需要明确的是，因为这是我们会收到来信询问的事情，我们并不是建议您限制您的应用程序使其仅支持一种浏览器。我们使用用户代理字符串仅仅是为了演示自定义路由约束，并且我们相信所有浏览器都应享有平等机会。我们非常讨厌那些试图将其浏览器偏好强加给用户的网站。

### 路由磁盘文件请求

并非所有对 MVC 应用程序的请求都是针对控制器和操作方法的。我们仍然需要一种方式来提供诸如图像、静态 HTML 文件、JavaScript 库等内容。作为演示，我们在示例 MVC 应用程序的 `Content` 文件夹中创建了一个名为 `StaticContent.html` 的文件。清单 11-25 显示了该文件的内容。

*清单 11-25. StaticContent.html 文件*

```
<html>
<head><title>静态 HTML 内容</title></head>
<body>这是静态 html 文件 (~/Content/StaticContent.html)</body>
</html>
```

路由系统为提供此类内容提供了集成支持。如果您启动应用程序并请求 URL `/Content/StaticContent.html`，您将在浏览器中看到这个简单 HTML 文件的内容，如图 11-6 所示。

默认情况下，路由系统会在评估应用程序的路由*之前*检查 URL 是否匹配磁盘文件。如果匹配，则提供磁盘文件，并且永远不会使用路由。我们可以通过将 `RouteCollection` 的 `RouteExistingFiles` 属性设置为 `true` 来反转此行为，以便在检查磁盘文件之前评估我们的路由，如清单 11-26 所示。

*清单 11-26. 在文件检查之前启用路由评估*

```
public static void RegisterRoutes(RouteCollection routes) {
```



`routes.RouteExistingFiles = true;`

`routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}", new { controller = "Home", action = "Index", id = UrlParameter.Optional }, new { controller = "^H.*", action = "Index|About", httpMethod = new HttpMethodConstraint("GET", "POST"), customConstraint = new UserAgentConstraint("IE") }, new[] { "URLsAndRoutes.Controllers" });`

按照惯例，这条语句应放置在 `RegisterRoutes` 方法的顶部附近，不过即使你在定义路由之后设置它，它也会生效。一旦该属性被设置为 `true`，我们就可以定义与磁盘文件对应的 URL 相匹配的路由，如清单 11-27 所示。

**清单 11-27. URL 模式与磁盘文件对应的路由**

```
public static void RegisterRoutes(RouteCollection routes) {
    routes.RouteExistingFiles = true;
    routes.MapRoute("DiskFile", "Content/StaticContent.html",
        new {
            controller = "Account", action = "LogOn",
        },
        new {
            customConstraint = new UserAgentConstraint("IE")
        });
    routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}", new { controller = "Home", action = "Index", id = UrlParameter.Optional }, new {
        controller = "^H.*", action = "Index|About",
        httpMethod = new HttpMethodConstraint("GET", "POST"),
        customConstraint = new UserAgentConstraint("IE")
    },
    new[] { "URLsAndRoutes.Controllers" });
}
```

![图片 128](img/index-353_1.png)

此路由将对 URL `Content/StaticContent.html` 的请求映射到 `Account` 控制器的 `LogOn` 操作。我们为该路由添加了一个约束，这意味着它只会匹配来自用户代理字符串包含 `Chrome` 的浏览器的请求。（这是一个为了演示如何组合这些功能而刻意设计的示例；我们并不建议你在实际应用中这样做！）

当 `RouteExistingFiles` 属性启用时，只有当请求没有匹配的路由时，磁盘文件才会被传递给客户端。对于我们的示例路由来说，这意味着 Internet Explorer 用户将收到来自 `Account` 控制器的响应，而所有其他用户将看到静态内容。你可以在图 11-7 中看到 URL 映射的实际效果。

**图 11-7. 使用路由拦截对磁盘文件的请求**

对磁盘文件请求进行路由需要仔细考虑，尤其是因为 URL 模式会像匹配其他任何 URL 一样积极地匹配这类 URL。例如，对 `/Content/StaticContent.html` 的请求会被诸如 `{controller}/{action}` 这样的 URL 模式匹配。除非你非常小心，否则最终可能会得到一些异常奇怪的结果，并导致性能下降。

因此，启用此选项是万不得已的手段。为了演示这一点，我们在 `Content` 目录中创建了第二个 HTML 文件，名为 `OtherStaticContent.html`，并在 `RegisterRoutes` 方法中添加了一个新路由，如清单 11-28 所示。

**清单 11-28. 向 RegisterRoutes 方法添加路由**

```
public static void RegisterRoutes(RouteCollection routes) {
    routes.RouteExistingFiles = true;
    routes.MapRoute("DiskFile", "Content/StaticContent.html",
        new {
            controller = "Account", action = "LogOn",
        },
        new {
            customConstraint = new UserAgentConstraint("IE")
        });
    routes.MapRoute("MyNewRoute", "{controller}/{action}");
    routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}", new { controller = "Home", action = "Index", id = UrlParameter.Optional }, new {
        controller = "^H.*", action = "Index|About",
        httpMethod = new HttpMethodConstraint("GET", "POST"),
        customConstraint = new UserAgentConstraint("IE")
    },
    new[] { "URLsAndRoutes.Controllers" });
}
```

当我们请求 URL `Content/OtherStaticContent.html` 时，我们的请求与我们在清单 11-28 中添加的 URL 相匹配，因此目标控制器是 `Content`，操作方法为 `OtherStaticContent.html`。任何对 URL 包含两个段的文件的请求都会发生这种情况。当然，并不存在这样的控制器或操作方法，用户将会收到一个 404 – 未找到错误。



### 绕过路由系统

设置上一节演示的 `RouteExistingFiles` 属性，可以使路由系统更具包容性。通常会被路由系统绕过的请求，现在会根据我们定义的路由进行评估。

与此功能相对应的是，我们可以让路由系统包容性降低，阻止 URL 根据我们的路由进行评估。我们通过使用 `RouteCollection` 类的 `IgnoreRoute` 方法来实现这一点，如清单 11-29 所示。

*清单 11-29. 使用 `IgnoreRoute` 方法*

```
public static void RegisterRoutes(RouteCollection routes) {
    routes.RouteExistingFiles = true;
    routes.MapRoute("DiskFile", "Content/StaticContent.html",
        new {
            controller = "Account", action = "LogOn",
        },
        new {
            customConstraint = new UserAgentConstraint("IE")
        });
    routes.IgnoreRoute("Content/{filename}.html");
    routes.MapRoute("", "{controller}/{action}");
    routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
        new { controller = "Home", action = "Index", id = UrlParameter.Optional },
        new {
            controller = "^H.*", action = "Index|About",
            httpMethod = new HttpMethodConstraint("GET", "POST"),
            customConstraint = new UserAgentConstraint("IE")
        },
        new[] { "URLsAndRoutes.Controllers" });
}
```

我们可以使用像 `{filename}` 这样的段变量来匹配一系列 URL。在这种情况下，URL 模式将匹配任何两段 URL，其中第一段是 `Content`，第二段内容具有 `.html` 扩展名。

`IgnoreRoute` 方法在 `RouteCollection` 中创建一个条目，该条目的路由处理程序是 `StopRoutingHandler` 类的实例，而不是 `MvcRouteHandler`。路由系统被硬编码为识别此处理程序。如果传递给 `IgnoreRoute` 方法的 URL 模式匹配，则不会评估后续路由，就像匹配常规路由时一样。因此，我们对 `IgnoreRoute` 方法的调用位置至关重要。在清单 11-27 中，我们通过不对 HTML 文件的任何请求进行路由，使用此功能来最小化 `RouteExistingFiles` 属性的影响。

### 生成出站 URL

处理入站 URL 只是故事的一部分。我们还需要能够使用我们的 URL 模式生成出站 URL，以便嵌入到视图中，这样用户就可以点击链接并将表单提交回我们的应用程序，从而定位到正确的控制器和操作。在本节中，我们将向您展示生成出站 URL 的不同技术。

### 不应做的事：手动定义 URL

定义出站 URL 最快、最直接的方法是手动定义。例如，遵循清单 11-28 中定义的简单模式，我们可能会在其中一个视图中添加以下内容：

```html
<a href="/Home/About">关于此应用程序</a>
```

此 HTML 元素创建一个带有 URL 的链接，当我们的应用程序将其作为入站 URL 接收时，它将定位到 `Home` 控制器的 `About` 操作方法。

手动定义的 URL 快速简单，但也极其危险。每次更改应用程序的 URL 模式时，都会破坏所有出站 URL。然后，您必须遍历应用程序中的所有视图，并更新所有控制器和操作方法的引用。正如我们在后续章节中解释的那样，路由系统可用于根据模式生成 URL，这样当模式更改时，视图中的出站 URL 也会随之更改。这是一种更明智的方法，需要一些初始投入，但从长远来看具有巨大优势。

### 准备项目

我们将继续使用本章前面部分的项目，但借此机会删除一些示例。我们已将 `Global.asax` 中的 `RegisterRoutes` 方法更改为清单 11-30 所示，并删除了 `AdditionalControllers` 项目。

*清单 11-30. 整理后的 `RegisterRoutes` 方法*

```
public static void RegisterRoutes(RouteCollection routes) {
    routes.MapRoute("MyRoute", "{controller}/{action}/{id}",
        new { controller = "Home", action = "Index", id = UrlParameter.Optional });
}
```

### 在视图中生成出站 URL

在视图中生成出站 URL 的最简单方法是在视图中调用 `Html.ActionLink` 方法，如清单 11-31 所示。

*清单 11-31. 调用 `ActionLink` 辅助方法*

```csharp
@Html.ActionLink("关于此应用程序", "About")
```

`ActionLink` 方法的参数是链接的文本以及链接应定位的操作方法的名称。`ActionLink` 方法生成的 HTML 基于当前路由模式。例如，使用清单 11-30 中定义的模式（并假设视图是通过对 `Home` 控制器的请求呈现的），我们得到以下 HTML：

```html
<a href="/Home/About">关于此应用程序</a>
```

但假设我们通过添加一个新路由来更改模式，如下所示：

```
public static void RegisterRoutes(RouteCollection routes) {
    routes.MapRoute("NewRoute", "App/Do{action}",
        new { controller = "Home" });
    routes.MapRoute("MyRoute", "{controller}/{action}/{id}",
        new { controller = "Home", action = "Index", id = UrlParameter.Optional });
}
```

那么，当我们渲染页面时，从 `ActionLink` 辅助方法得到以下 HTML：

```html
<a href="/App/DoAbout">关于此应用程序</a>
```

您可以看到，以这种方式生成链接解决了维护问题。我们能够更改路由模式，并且视图中的出站链接会自动反映更改。

### 理解出站 URL 路由匹配

您已经看到，更改定义 URL 模式的路由会如何改变出站 URL 的生成方式。应用程序通常会定义多个路由，理解如何为 URL 生成选择路由至关重要。路由系统按照路由添加到传递给 `RegisterRoutes` 方法的 `RouteCollection` 对象的顺序处理它们。每个路由都会被检查是否匹配，这需要满足三个条件：

-   URL 模式中定义的每个段变量都必须有一个可用的值。为了找到每个段变量的值，路由系统首先查看我们提供的值（使用匿名类型的属性），然后查看当前请求的变量值，最后查看路由中定义的默认值。（我们将在本章后面回到这些值的第二个来源。）
-   我们为段变量提供的任何值都不能与路由中定义的仅默认变量冲突。这些变量是已提供默认值但未出现在 URL 模式中的变量。例如，在此路由定义中，`myVar` 是一个仅默认变量：
    ```
    routes.MapRoute("MyRoute", "{controller}/{action}",
        new { myVar = "true" });
    ```
    要使此路由匹配，我们必须注意不要为 `myVar` 提供值，或者确保我们提供的值与默认值匹配。
-   所有段变量的值必须满足路由约束。有关不同类型约束的示例，请参阅本章前面的“约束路由”部分。

需要非常明确的是：路由系统不会尝试找到提供*最佳*匹配的路由。它只找到*第一个*匹配，然后使用该路由生成 URL；任何后续路由都会被忽略。因此，您应该首先定义最具体的路由。测试出站 URL 生成非常重要。如果尝试生成一个找不到匹配路由的 URL，您将创建一个包含空 `href` 属性的链接，如下所示：

```html
<a href="">关于此应用程序</a>
```



