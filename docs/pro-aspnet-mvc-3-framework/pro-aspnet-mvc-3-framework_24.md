# URL、路由与区域

你可以使用 `Url.RouteUrl` 方法仅生成 URL。如果你不想操心路由的排序问题，这个功能会非常实用。

**反对命名路由的理由**

依赖路由名称来生成出站 URL 的问题在于，这样做会破坏 MVC 设计模式中至关重要的关注点分离原则。在视图或操作方法中生成链接或 URL 时，我们应关注用户将被导向的操作和控制器，而非将要使用的 URL 格式。将不同路由的知识引入视图或控制器，会创建我们本应避免的依赖关系。

我们倾向于不为路由命名（即对路由名称参数指定 `null`）。我们更愿意使用代码注释来提醒自己每个路由的用途。

### 自定义路由系统

你已经看到路由系统是多么灵活和可配置，但如果它不能满足你的需求，你可以自定义其行为。在本节中，我们将向你展示两种实现方法。

### 创建自定义 RouteBase 实现

如果你不喜欢标准 `Route` 对象匹配 URL 的方式，或者想要实现一些不常见的功能，你可以从 `RouteBase` 派生一个替代类。这让你能够控制 URL 的匹配方式、参数的提取方式以及出站 URL 的生成方式。

要从 `RouteBase` 派生一个类，你需要实现两个方法：

- `GetRouteData(HttpContextBase httpContext)`：这是*入站 URL 匹配*的工作机制。框架会依次对每个 `RouteTable.Routes` 条目调用此方法，直到其中一个返回非 null 值。
- `GetVirtualPath(RequestContext requestContext, RouteValueDictionary values)`：这是*出站 URL 生成*的工作机制。框架会依次对每个 `RouteTable.Routes` 条目调用此方法，直到其中一个返回非 null 值。

为了演示这种自定义方式，我们将创建一个用于处理旧版 URL 请求的 `RouteBase` 类。假设我们已将现有应用程序迁移到 MVC 框架，但有些用户已将迁移前的 MVC URL 添加为书签，或将其硬编码到了脚本中。我们仍然需要支持这些旧 URL。虽然可以使用常规路由系统来处理，但这个问题为本节提供了一个很好的示例。

首先，我们需要创建一个用于接收旧版请求的控制器。我们将控制器命名为 `LegacyController`，其内容如清单 11-42 所示。

**清单 11-42.** `LegacyController` 类

```
using System.Web.Mvc;

namespace URLsAndRoutes.Controllers {

    public class LegacyController : Controller {

        public ActionResult GetLegacyURL(string legacyURL) {

            return View((object)legacyURL);

        }

    }

}
```

在这个简单的控制器中，`GetLegacyURL` 操作方法接收参数并将其作为视图模型传递给视图。如果我们真的在实现这个控制器，我们会用此方法来检索所请求的文件，但在这里，我们只是简单地在视图中显示该 URL。

> **提示** 请注意，在清单 11-42 中，我们将参数强制转换后传递给了 `View` 方法。`View` 方法的一个重载版本接受一个字符串来指定要渲染的视图名称，如果不进行强制转换，C# 编译器会认为我们想要调用这个重载。为了避免这种情况，我们将其强制转换为 `object`，以便调用传递视图模型并使用默认视图的重载。我们也可以通过使用同时接受视图名称和视图模型的重载来解决这个问题，但在可能的情况下，我们更倾向于避免在操作方法与其视图之间建立显式关联。

与此操作关联的视图名为 `GetLegacyURL.cshtml`，如清单 11-43 所示。

**清单 11-43.** `GetLegacyURL` 视图

```
@model string

@{
    ViewBag.Title = "GetLegacyURL";
    Layout = null;
}

<h2>GetLegacyURL</h2>
```



