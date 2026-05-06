# URL、路由与区域

请求的 URL 为：`@Model`

再次强调，这非常简单。我们想要演示自定义路由行为，因此不会花时间创建复杂的操作和视图。现在我们已经到了可以创建`RouteBase`派生类的阶段。

### 路由传入 URL

我们创建了一个名为`LegacyRoute`的类，并将其放在名为`Infrastructure`的顶层文件夹中（这是我们放置不属于其他任何地方的辅助类的地方）。该类如清单 11-44 所示。

*清单 11-44. LegacyRoute 类*

```
using System;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace URLsAndRoutes.Infrastructure {
    public class LegacyRoute : RouteBase {
        private string[] urls;

        public LegacyRoute(params string[] targetUrls) {
            urls = targetUrls;
        }

        public override RouteData GetRouteData(HttpContextBase httpContext) {
            RouteData result = null;
            string requestedURL =
                httpContext.Request.AppRelativeCurrentExecutionFilePath;

            if (urls.Contains(requestedURL, StringComparer.OrdinalIgnoreCase)) {
                result = new RouteData(this, new MvcRouteHandler());
                result.Values.Add("controller", "Legacy");
                result.Values.Add("action", "GetLegacyURL");
                result.Values.Add("legacyURL", requestedURL);
            }

            return result;
        }

        public override VirtualPathData GetVirtualPath(RequestContext requestContext,
            RouteValueDictionary values) {
            return null;
        }
    }
}
```

该类的构造函数接受一个字符串数组，表示此路由类将支持的各个 URL。我们将在稍后注册路由时指定这些 URL。此清单中值得注意的是`GetRouteData`方法，路由系统会调用该方法来检查我们能否处理传入的 URL。

如果我们无法处理该请求，则只需返回`null`，路由系统将继续处理列表中的下一个路由并重复该过程。如果我们*能够*处理该请求，则需要返回一个`RouteData`类的实例，其中包含`controller`和`action`变量的值，以及我们想要传递给操作方法的任何其他内容。

创建`RouteData`对象时，我们需要传入我们希望用来处理所生成值的处理程序。我们将使用标准的`MvcRouteHandler`类，该类负责为`controller`和`action`值赋予含义：

```
result = new RouteData(this, new MvcRouteHandler());
```

对于绝大多数 MVC 应用程序来说，这是您将需要的类，因为它将路由系统连接到 MVC 应用程序的控制器/操作模型。但您可以实现`MvcRouteHandler`的替代方案，我们将在本章后面的“创建自定义路由处理程序”部分中向您展示。

在此路由实现中，我们愿意路由任何针对传递给构造函数的 URL 的请求。当我们收到这样的 URL 时，我们会将`controller`和`action`方法的硬编码值添加到`RouteValues`对象中。我们还将请求的 URL 作为`legacyURL`属性传递。

请注意，此属性的名称与我们操作方法参数的名称相匹配，从而确保我们在此处生成的值将通过参数传递给操作方法。

最后一步是注册一个使用我们的`RouteBase`派生类的新路由。您可以在清单 11-45 中看到如何执行此操作。

*清单 11-45. 注册自定义 RouteBase 实现*

```
public static void RegisterRoutes(RouteCollection routes) {
    routes.Add(new LegacyRoute(
        "~/articles/Windows_3.1_Overview.html",
        "~/old/.NET_1.0_Class_Library"));

    routes.MapRoute("MyRoute", "{controller}/{action}/{id}",
        new { controller = "Home", action = "Index", id = UrlParameter.Optional });
}
```

我们创建类的一个新实例，并传入我们希望它路由的 URL。然后，我们使用`Add`方法将该对象添加到`RouteCollection`中。现在，当我们请求我们定义的旧版 URL 之一时，该请求将由我们的自定义类路由，并定向到我们的控制器，如图 11-8 所示。



