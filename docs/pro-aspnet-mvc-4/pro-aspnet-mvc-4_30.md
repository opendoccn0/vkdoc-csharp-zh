# URL 路由

在引入 MVC 框架之前，ASP.NET 假定请求的 URL 与服务器硬盘上的文件之间存在直接关系。服务器的工作是接收来自浏览器的请求，并传递相应文件的输出，如下所示：

![Image](img/p323-01.jpg)

这种方法对于 Web Forms 来说效果很好，其中每个 ASPX 页面既是一个文件，也是对请求的独立响应。但对于 MVC 应用程序来说，这种方法就不适用了，因为请求由控制器类中的操作方法处理，并且与磁盘上的文件没有一一对应的关系。

为了处理 MVC 的 URL，ASP.NET 平台使用了*路由系统*。在本章中，我们将向你展示如何设置和使用路由系统，为你的项目创建强大且灵活的 URL 处理。正如你将看到的，路由系统允许你创建任何你想要的 URL 模式，并以清晰简洁的方式表达它们。路由系统有两个功能：

*   检查*传入的 URL*，并确定请求的目标控制器和操作。正如你所料，这是我们在收到客户端请求时希望路由系统执行的操作。
*   生成*传出 URL*。这些 URL 出现在我们视图渲染的 HTML 中，以便用户点击链接时调用特定的操作（此时，它又变成了一个传入的 URL）。

在本章中，我们将重点介绍如何定义路由并使用它们处理传入的 URL，以便用户能够访问你的控制器和操作。然后，在下一章中，我们将向你展示如何使用这些相同的路由来生成你需要在视图中包含的传出 URL，并展示如何自定义路由系统以及使用一个名为*区域*的相关功能。

### 创建示例项目

为了演示路由系统，我们需要一个可以添加路由的项目。我们使用 `Basic` 模板创建了一个新的 MVC 应用程序，并将其命名为 `UrlsAndRoutes`。

![Image](img/square.jpg) **提示** 我们在本章中包含了许多不同的单元测试，如果你想重新创建它们，则在选择 `Basic` 模板选项时需要勾选 `创建单元测试项目` 选项，并使用 NuGet 将 Moq 添加到单元测试项目中。

为了演示路由功能，我们将向示例应用程序添加一些简单的控制器。在本章中，我们只关心 URL 被解释以调用操作方法的方式，因此我们使用的视图模型是视图包中的字符串值，用于报告控制器和操作方法的名称。首先，创建一个 `Home` 控制器，并将其内容设置为与清单 13-1 匹配。

*清单 13-1\. Home 控制器的内容*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace UrlsAndRoutes.Controllers {
    public class HomeController : Controller {

        public ActionResult Index() {
            ViewBag.Controller = "Home";
            ViewBag.Action = "Index";
            return View("ActionName");
        }

    }
}
```

创建一个 `Customer` 控制器，并将其内容设置为与清单 13-2 匹配。

*清单 13-2\. Customer 控制器的内容*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace UrlsAndRoutes.Controllers {
    public class CustomerController : Controller {

        public ActionResult Index() {
            ViewBag.Controller = "Customer";
            ViewBag.Action = "Index";
            return View("ActionName");
        }

        public ActionResult List() {
            ViewBag.Controller = "Customer";
            ViewBag.Action = "List";
            return View("ActionName");
        }
    }
}
```

创建第二个名为 `Admin` 的控制器，并将其内容编辑为与清单 13-3 中显示的代码匹配。

*清单 13-3\. Admin 控制器的内容*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace UrlsAndRoutes.Controllers {
    public class AdminController : Controller {

        public ActionResult Index() {
            ViewBag.Controller = "Admin";
            ViewBag.Action = "Index";
            return View("ActionName");
        }
    }
}
```

我们在这些控制器的所有操作方法中都指定了 `ActionName` 视图，这允许我们定义一个视图并在整个示例应用程序中使用它。在 `/Views/Shared` 文件夹中添加一个名为 `ActionName.cshtml` 的新视图，并将其内容设置为与清单 13-4 中显示的内容匹配。

*清单 13-4\. ActionName.cshtml 视图的内容*

```
@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>ActionName</title>
</head>
<body>
    <div>The controller is: @ViewBag.Controller</div>
    <div>The action is: @ViewBag.Action</div>
</body>
</html>
```

如果你启动示例应用程序，将会看到如图图 13-1 所示的错误。

![Image](img/9781430242369_Fig13-01.jpg)

*图 13-1\. 运行示例应用程序*



### 介绍 URL 模式

路由系统通过一组*路由*来施展其魔力。这些路由共同构成了应用程序的 URL *模式*或*方案*，也就是你的应用程序将识别并响应的 URL 集合。

我们无需手动输入所有想要支持的单个 URL。相反，每条路由都包含一个 *URL 模式*，该模式会与传入的 URL 进行比较。如果模式与 URL 匹配，路由系统就会用它来处理该 URL。让我们以示例应用程序中的一个 URL 为例：

`http://mysite.com/Admin/Index`

URL 可以被分解为*段*。这些是 URL 中除主机名和查询字符串之外，由 `/` 字符分隔的部分。在示例 URL 中，有两个段，如图 13-2 所示。

![Image](img/9781430242369_Fig13-02.jpg)

*图 13-2\. 示例 URL 中的段*

第一个段包含单词 `Admin`，第二个段包含单词 `Index`。从人类视角来看，很明显第一个段与控制器相关，第二个段与操作相关。但当然，我们需要以一种路由系统能够理解的方式来表达这种关系。下面是一个实现此功能的 URL 模式：

`{controller}/{action}`

在处理传入请求时，路由系统的工作是将请求的 URL 与模式进行匹配，并从 URL 中提取模式中定义的*段变量*的值。段变量使用花括号（`{` 和 `}` 字符）表示。示例模式有两个段变量，名称分别为 `controller` 和 `action`，因此 `controller` 段变量的值将是 `Admin`，而 `action` 段变量的值将是 `Index`。

我们说的是匹配*一个*模式，因为一个 MVC 应用程序通常会有多个路由，路由系统会将传入的 URL 与每个路由的 URL 模式进行比较，直到找到匹配项。

![Image](img/square.jpg) **注意** 路由系统对控制器和操作没有任何特殊认知。它只是提取段变量的值，并将它们沿着请求管道传递。直到请求处理管道的后期，当请求到达 MVC 框架本身时，才会为 `controller` 和 `action` 变量赋予含义。这就是路由系统可以与 Web Forms 和 Web API 一起使用的原因（我们将在第 25 章中介绍 Web API）。

默认情况下，一个 URL 模式会匹配任何具有正确段数的 URL。例如，模式 `{controller}/{action}` 将匹配任何具有两个段的 URL，如表 13-1 所示。

![Image](img/tab_13_1.jpg)

表 13-1 突出了 URL 模式的两个关键行为：

*   URL 模式是*保守的*，只会匹配与模式具有相同段数的 URL。你可以在表中的第四个和第五个示例中看到这一点。
*   URL 模式是*宽松的*。如果一个 URL *确实*具有正确的段数，模式将提取段变量的值，无论它是什么。

这些是默认行为，是理解 URL 模式如何工作的关键。我们将在本章后面向你展示如何更改这些默认值。

正如我们已经提到的，路由系统对 MVC 应用程序一无所知，因此即使没有与从 URL 中提取的值相对应的控制器或操作，URL 模式也会匹配。你可以在表 13-1 的第二个示例中看到这一点。我们在 URL 中交换了 `Admin` 和 `Index` 段，因此从 URL 中提取的值也被交换了，尽管示例项目中没有 `Index` 控制器。

### 创建并注册一个简单路由

一旦你心中有了一个 URL 模式，就可以用它来定义路由。路由在 `App_Start` 项目文件夹中的 `RouteConfig.cs` 文件中定义。你可以在清单 13-5 中看到 Visual Studio 为此文件定义的初始内容。

*清单 13-5\. RouteConfig.cs 文件的默认内容*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace UrlsAndRoutes {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

            routes.MapRoute(
                name: "Default",
                url: "{controller}/{action}/{id}",
                defaults: new { controller = "Home", action = "Index",
                    id = UrlParameter.Optional }
            );
        }
    }
}
```

`RouteConfig.cs` 文件中定义的静态 `RegisterRoutes` 方法从 `Global.asax.cs` 文件中调用，该文件在应用程序启动时设置一些核心 MVC 功能。你可以在清单 13-6 中看到 `Global.asax.cs` 文件的默认内容，我们已突出显示了对 `RouteConfig.RegisterRoutes` 方法的调用，该调用是从 `Application_Start` 方法中进行的。

*清单 13-6\. Global.asax.cs 的默认内容*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Http;
using System.Web.Mvc;
using System.Web.Optimization;
using System.Web.Routing;

namespace UrlsAndRoutes {
    public class MvcApplication : System.Web.HttpApplication {
        protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();

            WebApiConfig.Register(GlobalConfiguration.Configuration);
            FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
            RouteConfig.RegisterRoutes(RouteTable.Routes);
            BundleConfig.RegisterBundles(BundleTable.Bundles);
        }
    }
}
```

当 MVC 应用程序首次启动时，底层 ASP.NET 平台会调用 `Application_Start` 方法，这会导致调用 `RouteConfig.RegisterRoutes` 方法。该方法的参数是静态 `RouteTable.Routes` 属性的值，它是 `RouteCollection` 类的一个实例（我们稍后将描述其功能）。

![Image](img/square.jpg) **提示** `Application_Start` 方法中进行的其他调用将在其他章节中介绍。我们在第 14 章中描述 `AreaRegistration.RegisterAllAreas` 方法，在第 25 章中描述 `WebApiConfig.Register` 方法，在第 16 章中描述 `FilterConfig.RegisterGlobalFilters` 方法，在第 24 章中描述 `BundleConfig.RegisterBundles` 方法。

清单 13-7 展示了如何在 `RouteConfig.cs` 文件的 `RegisterRoutes` 方法中使用上一节中的示例 URL 模式创建一个路由（我们已移除了该方法中的所有其他语句，以便专注于示例）。

*清单 13-7\. 注册一个路由*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace UrlsAndRoutes {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {

            Route myRoute = new Route("{controller}/{action}", new MvcRouteHandler());
            routes.Add("MyRoute", myRoute);
        }
    }
}
```



我们使用 URL 模式作为构造函数参数来创建一个新的 `Route`，该模式以字符串形式表示。同时，我们向构造函数传递了一个 `MvcRouteHandler` 实例。不同的 ASP.NET 技术提供了不同的类来定制路由行为，而这是我们用于 ASP.NET MVC 应用程序的类。创建路由后，我们使用 `Add` 方法将其添加到 `RouteCollection` 对象中，并传入我们希望该路由被识别的名称以及我们已创建的路由。

![Image](img/square.jpg) **提示** 为路由命名是可选的——有一种哲学观点认为，这样做会牺牲路由本应带来的清晰关注点分离。我们对命名持相当宽松的态度，但我们将在本章后面的“从特定路由生成 URL”部分解释为什么这可能会成为一个问题。

一种更方便的路由注册方式是使用 `RouteCollection` 类定义的 `MapRoute` 方法。清单 13-8 展示了如何使用此方法注册路由，其效果与前面的示例相同，但语法更简洁。

*清单 13-8. 使用 MapRoute 方法注册路由*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace UrlsAndRoutes {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {

            routes.MapRoute("MyRoute", "{controller}/{action}");
        }
    }
}
```

这种方法稍微更紧凑，主要是因为我们不需要创建 `MvcRouteHandler` 类的实例。`MapRoute` 方法仅用于 MVC 应用程序。ASP.NET Web Forms 应用程序可以使用同样在 `RouteCollection` 类中定义的 `MapPageRoute` 方法。

### 使用简单路由

你可以通过运行示例应用程序来查看我们对路由所做更改的效果。当浏览器尝试导航到应用程序的根 URL 时，你会看到一个错误——但如果你导航到与我们的 `{controller}/{action}` 模式匹配的路由，你将看到如图 13-3 所示的结果，该图展示了导航到 `/Admin/Index` 的效果。

![Image](img/9781430242369_Fig13-03.jpg)

*图 13-3. 使用简单路由进行导航*

我们的简单路由没有告诉 MVC 框架如何响应根 URL 的请求，并且只支持一个非常具体的 URL 模式。我们暂时从 Visual Studio 在创建 MVC 项目时添加到 `RouteConfig.cs` 文件的功能中退了一步。在本章的其余部分，我们将向你展示如何构建更复杂的模式和路由。

**单元测试：测试传入的 URL**

我们建议你对路由进行单元测试，以确保它们按预期处理传入的 URL，即使你选择不对应用程序的其余部分进行单元测试。在大型应用程序中，URL 模式可能会变得相当复杂，很容易创建出产生意外结果的东西。

在前面的章节中，我们避免创建在测试之间共享的通用辅助方法，以保持每个单元测试描述的自包含性。在本章中，我们采取了不同的方法。当你可以将多个测试批量放在一个方法中时，测试应用程序的路由模式最容易实现，而借助一些辅助方法，这会变得容易得多。为了测试路由，我们需要模拟 MVC 框架中的三个类：`HttpRequestBase`、`HttpContextBase` 和 `HttpResponseBase`（最后一个类用于测试传出 URL，我们将在下一章中介绍）。这些类共同重建了足以支持路由系统的 MVC 基础设施。我们在单元测试项目中添加了一个名为 `RouteTests.cs` 的新单元测试文件，我们的第一个添加项是创建模拟 `HttpContextBase` 对象的辅助方法，如下所示：

```
using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using System.Web;
using System.Web.Routing;
using Moq;
using System.Reflection;

namespace UrlsAndRoutes.Tests {
    [TestClass]
    public class RouteTests {

        private HttpContextBase CreateHttpContext(string targetUrl = null,
                                                  string httpMethod = "GET") {
            // 创建模拟请求
            Mock<HttpRequestBase> mockRequest = new Mock<HttpRequestBase>();
            mockRequest.Setup(m => m.AppRelativeCurrentExecutionFilePath)
                .Returns(targetUrl);
            mockRequest.Setup(m => m.HttpMethod).Returns(httpMethod);

            // 创建模拟响应
            Mock<HttpResponseBase> mockResponse = new Mock<HttpResponseBase>();
            mockResponse.Setup(m => m.ApplyAppPathModifier(
                It.IsAny<string>())).Returns<string>(s => s);

            // 使用请求和响应创建模拟上下文
            Mock<HttpContextBase> mockContext = new Mock<HttpContextBase>();
            mockContext.Setup(m => m.Request).Returns(mockRequest.Object);
            mockContext.Setup(m => m.Response).Returns(mockResponse.Object);

            // 返回模拟的上下文
            return mockContext.Object;
        }
    }
}
```

这里的设置比看起来要简单。我们通过 `HttpRequestBase` 类的 `AppRelativeCurrentExecutionFilePath` 属性公开要测试的 URL，并通过模拟的 `HttpContextBase` 类的 `Request` 属性公开 `HttpRequestBase`。我们的下一个辅助方法让我们能够测试路由：

```
...
private void TestRouteMatch(string url, string controller, string action,
    object routeProperties = null, string httpMethod = "GET") {
```



`// 安排`
`RouteCollection routes = new RouteCollection();`
`RouteConfig.RegisterRoutes(routes);`
`// 执行 - 处理路由`
`RouteData result`
`    = routes.GetRouteData(CreateHttpContext(url, httpMethod));`
`// 断言`
`Assert.IsNotNull(result);`
`Assert.IsTrue(TestIncomingRouteResult(result, controller,`
`    action, routeProperties));`
`}`

`...`

此方法的参数让我们可以指定要测试的 URL、`controller` 和 `action` 段变量的预期值，以及一个包含我们已定义的其他任何变量预期值的 `object`。我们将在本章后面展示如何创建此类变量。我们还为 HTTP 方法定义了一个参数，这将在“约束路由”部分进行解释。

`TestRouteMatch` 方法依赖于另一个方法 `TestIncomingRouteResult`，用于将路由系统获得的结果与我们预期的段变量值进行比较。此方法使用 .NET 反射，以便我们可以使用匿名类型来表达任何额外的段变量。如果这个方法难以理解，不必担心，这只是为了让测试更方便；它并非理解 MVC 的必要条件。以下是 `TestIncomingRouteResult` 方法：

`...`
`private bool TestIncomingRouteResult(RouteData routeResult,`
`    string controller, string action, object propertySet = null) {`

`    Func<object, object, bool> valCompare = (v1, v2) => {`
`        return StringComparer.InvariantCultureIgnoreCase`
`            .Compare(v1, v2) == 0;`
`    };`

`    bool result = valCompare(routeResult.Values["controller"], controller)`
`        && valCompare(routeResult.Values["action"], action);`

`    if (propertySet != null) {`
`        PropertyInfo[] propInfo = propertySet.GetType().GetProperties();`
`        foreach (PropertyInfo pi in propInfo) {`
`            if (!(routeResult.Values.ContainsKey(pi.Name)`
`                    && valCompare(routeResult.Values[pi.Name],`
`                    pi.GetValue(propertySet, null)))) {`

`                result = false;`
`                break;`
`            }`
`        }`
`    }`
`    return result;`
`}`
`...`

我们还需要一个方法来检查 URL 是否无效。正如你将看到的，这可能是定义 URL 架构的重要部分。

`...`
`private void TestRouteFail(string url) {`
`    // 安排`
`    RouteCollection routes = new RouteCollection();`
`    RouteConfig.RegisterRoutes(routes);`
`    // 执行 - 处理路由`
`    RouteData result = routes.GetRouteData(CreateHttpContext(url));`
`    // 断言`
`    Assert.IsTrue(result == null || result.Route == null);`
`}`
`...`

`TestRouteMatch` 和 `TestRouteFail` 包含对 `Assert` 方法的调用，如果断言失败，该方法会抛出异常。由于 C# 异常会沿调用堆栈向上传播，我们可以创建简单的测试方法，用于测试一组 URL 并获得所需的测试行为。以下是一个测试方法，用于测试我们在清单 13-8 中定义的路由：

`...`
`[TestMethod]`
`public void TestIncomingRoutes() {`

`    // 检查我们期望接收的 URL`
`    TestRouteMatch("~/Admin/Index", "Admin", "Index");`
`    // 检查值是否从段中正确获取`
`    TestRouteMatch("~/One/Two", "One", "Two");`

`    // 确保段数过多或过少时无法匹配`
`    TestRouteFail("~/Admin/Index/Segment");`
`    TestRouteFail("~/Admin");`
`}`
`...`

此测试使用 `TestRouteMatch` 方法检查我们期望的 URL，并检查相同格式的 URL，以确保 `controller` 和 `action` 值能够通过 URL 段正确获取。我们还使用 `TestRouteFail` 方法确保我们的应用程序不会接受具有不同段数的 URL。测试时，我们必须为 URL 添加波浪号（`~`）前缀，因为 ASP.NET Framework 正是以此方式将 URL 呈现给路由系统。

请注意，我们不需要在测试方法中定义路由。这是因为我们直接在 `RouteConfig` 类中使用 `RegisterRoutes` 方法加载它们。



### 定义默认值

当我们请求应用程序的默认 URL 时之所以会出错，是因为该 URL 与我们定义的路由不匹配。默认 URL 在路由系统中表示为 `~/`，并且该字符串中没有可与简单路由模式定义的 `controller` 和 `action` 变量匹配的段。

我们之前解释过，URL 模式是保守的，它们只会匹配具有指定段数的 URL。我们也提到这是默认行为。改变这种行为的一种方法是使用*默认值*。当 URL 不包含可与值匹配的段时，就会应用默认值。代码清单 13-9 提供了一个包含默认值的路由示例。

![图片](img/square.jpg) **注意** 从现在开始，当我们展示新的路由配置时，我们已将更改应用到 `RouteConfig` 类的 `RegisterRoutes` 方法中。

*代码清单 13-9. 在路由中提供默认值*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace UrlsAndRoutes {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {

            routes.MapRoute("MyRoute", "{controller}/{action}",
                new { action = "Index" });
        }
    }
}
```

默认值以匿名类型的属性形式提供。在代码清单 13-9 中，我们为 `action` 变量提供了一个默认值 `Index`。此路由将像之前一样匹配所有两段 URL。例如，如果请求 URL [`http://mydomain.com/Home/Index`](http://mydomain.com/Home/Index)，路由会将 `Home` 提取为 `controller` 的值，将 `Index` 提取为 `action` 的值。

但现在我们为 `action` 段提供了默认值，该路由也将匹配单段 URL。当处理单段 URL 时，路由系统会从唯一的 URL 段中提取 `controller` 值，并使用 `action` 变量的默认值。这样，我们就可以请求 URL [`http://mydomain.com/Home`](http://mydomain.com/Home) 并调用 `Home` 控制器上的 `Index` 操作方法。

我们甚至可以更进一步，定义完全不包含任何段变量的 URL，仅依靠默认值来标识操作和控制器。我们可以使用两者的默认值来映射默认 URL，如代码清单 13-10 所示。

*代码清单 13-10. 在路由中提供操作和控制器的默认值*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace UrlsAndRoutes {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {

            routes.MapRoute("MyRoute", "{controller}/{action}",
new { controller = "Home", action = "Index" });
        }
    }
}
```

通过为 `controller` 和 `action` 变量都提供默认值，我们创建了一个可以匹配零段、一段或两段 URL 的路由，如表 13-2 所示。

![图片](img/tab_13_2.jpg)

传入 URL 的段数越少，我们就越依赖默认值，直到收到一个没有段的 URL，此时仅使用默认值。您可以通过重新启动示例应用程序来查看默认值的效果——这次，当浏览器请求应用程序的根 URL 时，将使用 `controller` 和 `action` 段变量的默认值，这将导致 MVC 框架调用 `Home` 控制器上的 `Index` 操作方法，如图 13-4 所示。

![图片](img/9781430242369_Fig13-04.jpg)

*图 13-4. 使用默认值来扩展路由的匹配范围*

**单元测试：默认值**

如果我们使用辅助方法来测试定义了默认值的路由，则无需采取任何特殊操作。以下是我们针对代码清单 13-10 中定义的路由，对 `RouteTests.cs` 文件中的 `TestIncomingRoutes` 测试方法所做的修订：

```
...
[TestMethod]
public void TestIncomingRoutes() {
    TestRouteMatch("~/", "Home", "Index");
    TestRouteMatch("~/Customer", "Customer", "Index");
    TestRouteMatch("~/Customer/List", "Customer", "List");
    TestRouteFail("~/Customer/List/All");
}
...
```

唯一需要注意的是，我们必须将默认 URL 指定为 `~/`，因为这是 ASP.NET 向路由系统呈现 URL 的方式。如果我们指定用于定义路由的空字符串 (`""`) 或 `/`，路由系统将抛出异常，测试将失败。



### 使用静态 URL 段

URL 模式中的段并非全部需要是变量。你也可以创建包含静态段的模式。假设我们想要匹配像下面这样的 URL，以支持带有 `Public` 前缀的 URL：

`http://mydomain.com/Public/Home/Index`

我们可以通过使用如清单 13-11 所示的模式来实现这一点。

*清单 13-11. 包含静态段的 URL 模式*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace UrlsAndRoutes {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {

            routes.MapRoute("MyRoute", "{controller}/{action}",
                new { controller = "Home", action = "Index" });

            routes.MapRoute("", "Public/{controller}/{action}",
               new { controller = "Home", action = "Index" });
        }
    }
}
```

这个新模式只会匹配包含三个段的 URL，其中第一个段*必须*是 `Customers`。另外两个段可以包含任意值，并将用于 `controller` 和 `action` 变量。如果最后两个段被省略，则会使用默认值。

我们还可以创建包含同时具有静态和变量元素的段的 URL 模式，例如清单 13-12 中所示的模式。

*清单 13-12. 包含混合段的 URL 模式*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace UrlsAndRoutes {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {

            routes.MapRoute("", "X{controller}/{action}");

            routes.MapRoute("MyRoute", "{controller}/{action}",
                new { controller = "Home", action = "Index" });

            routes.MapRoute("", "Public/{controller}/{action}",
               new { controller = "Home", action = "Index" });
        }
    }
}
```

此路由中的模式匹配任何第一个段以字母 `X` 开头的两段式 URL。`controller` 的值取自第一个段（不包括 `X`）。`action` 的值取自第二个段。如果你启动应用程序并导航到 `/XHome/Index`，就可以看到此路由的效果，其结果如图 13-5 所示。

![Image](img/9781430242369_Fig13-05.jpg)

*图 13-5. 在单个段中混合静态和变量元素*

**路由顺序**

在清单 13-12 中，我们定义了一个新路由，并将其放在 `RegisterRoutes` 方法中所有其他路由之前。我们这样做是因为路由是按照它们在 `RouteCollection` 对象中出现的顺序应用的。`MapRoute` 方法会将路由添加到集合的末尾，这意味着路由通常是按照我们添加它们的顺序应用的。我们说“通常”是因为有一些方法允许我们将路由插入到特定位置。我们倾向于不使用这些方法，因为按照定义顺序应用路由可以使应用程序的路由理解起来更简单。

路由系统会尝试将传入的 URL 与最先定义的路由的 URL 模式进行匹配，并且仅在没有匹配项时才会继续匹配下一个路由。路由会按顺序依次尝试，直到找到匹配项或所有路由都已尝试完毕。这样做的结果是，我们必须首先定义最具体的路由。我们在清单 13-12 中添加的路由比其后面的路由更具体。假设我们颠倒路由的顺序，如下所示：

```
...
routes.MapRoute("MyRoute", "{controller}/{action}",
new { controller = "Home", action = "Index" });

routes.MapRoute("", "X{controller}/{action}");
...
```

那么，第一个路由（匹配*任何*包含零个、一个或两个段的 URL）将被使用。而更具体的路由（现在在列表中排在第二位）将永远不会被匹配到。新路由会排除 URL 开头的 `X`，但旧路由不会这样做。因此，像这样的 URL：

`http://mydomain.com/XHome/Index`

将被定向到一个名为 `XHome` 的控制器，而该控制器并不存在，因此会导致向用户发送 `404—未找到` 错误。

如果你还没有阅读关于单元测试传入 URL 的部分，我们建议你现在就去阅读。如果你只对 MVC 应用程序的一部分进行单元测试，那应该是你的 URL 架构。

我们可以结合静态 URL 段和默认值来为特定 URL 创建别名。如果你已经公开发布了你的 URL 架构，并且它已与用户形成了约定，这将非常有用。在这种情况下，如果你重构应用程序，则需要保留以前的 URL 格式，以便用户创建的任何 URL 收藏夹或宏脚本能够继续工作。假设我们以前有一个名为 `Shop` 的控制器，现在已被 `Home` 控制器取代。清单 13-13 展示了如何创建路由来保留旧的 URL 架构。

*清单 13-13. 混合静态 URL 段和默认值*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace UrlsAndRoutes {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {

            routes.MapRoute("ShopSchema", "Shop/{action}",
                new { controller = "Home" });

            routes.MapRoute("", "X{controller}/{action}");

            routes.MapRoute("MyRoute", "{controller}/{action}",
                new { controller = "Home", action = "Index" });

            routes.MapRoute("", "Public/{controller}/{action}",
               new { controller = "Home", action = "Index" });
        }
    }
}
```

我们添加的路由匹配任何第一个段为 `Shop` 的两段式 URL。`action` 的值取自第二个 URL 段。URL 模式不包含 `controller` 的变量段，因此会使用我们提供的默认值。这意味着对 `Shop` 控制器上某个操作的请求会被转换为对 `Home` 控制器的请求。你可以通过启动应用程序并导航到 `/Shop/Index` URL 来查看此路由的效果——如图 13-6 所示，我们添加的路由使 MVC 框架定位到 `Home` 控制器中的 `Index` 操作方法。

![Image](img/9781430242369_Fig13-06.jpg)

*图 13-6. 创建别名以保留 URL 架构*

我们还可以更进一步，为那些已被重构且不再存在于控制器中的操作方法创建别名。为此，我们只需创建一个静态 URL，并提供 `controller` 和 `action` 值作为默认值，如清单 13-14 所示。

*清单 13-14. 为控制器和操作创建别名*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace UrlsAndRoutes {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {

            routes.MapRoute("ShopSchema2", "Shop/OldAction",
                new { controller = "Home", action = "Index" });

            routes.MapRoute("ShopSchema", "Shop/{action}",
                new { controller = "Home" });

            routes.MapRoute("", "X{controller}/{action}");

            routes.MapRoute("MyRoute", "{controller}/{action}",
                new { controller = "Home", action = "Index" });
```


```csharp
routes.MapRoute("", "Public/{controller}/{action}",
    new { controller = "Home", action = "Index" });
```

请注意，我们再次将新路由放在首位进行定义。这是因为该路由比后续路由更为具体。例如，如果对 `Shop/OldAction` 的请求由下一个定义的路由处理，我们将得到与预期不同的结果。该请求将返回 `404—未找到` 错误，而不是为了维护与客户端的约定而进行转换。

### 单元测试：测试静态段

同样，我们可以使用辅助方法来测试 URL 模式包含静态段的路由。以下是我们添加到 `TestIncomingRoutes` 单元测试方法中的内容，用于测试清单 13-14 中添加的路由：

```csharp
[TestMethod]
public void TestIncomingRoutes() {
    TestRouteMatch("~/", "Home", "Index");
    TestRouteMatch("~/Customer", "Customer", "Index");
    TestRouteMatch("~/Shop/Index", "Home", "Index");
    TestRouteMatch("~/Customer/List", "Customer", "List");
    TestRouteFail("~/Customer/List/All");
}
```

### 定义自定义段变量

`controller` 和 `action` 段变量对 MVC 框架具有特殊含义，显然，它们对应于用于处理请求的控制器和操作方法。我们并不局限于这些内置段变量——我们也可以定义自己的变量，如清单 13-15 所示。（我们已移除上一节中的现有路由，以便重新开始。）

*清单 13-15. 在 URL 模式中定义附加变量*

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace UrlsAndRoutes {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {

            routes.MapRoute("MyRoute", "{controller}/{action}/{id}",
                new { controller = "Home", action = "Index",
                    id = "DefaultId" });
        }
    }
}
```

该路由的 URL 模式定义了标准的 `controller` 和 `action` 变量，以及一个名为 `id` 的自定义变量。此路由将匹配任何零到三段 URL。第三段的内容将分配给 `id` 变量，如果没有第三段，则使用默认值。

![Image](img/square.jpg) **警告** 某些名称是保留的，不能用作自定义段变量名。这些名称包括 `controller`、`action` 和 `area`。前两个的含义显而易见，我们将在下一章解释区域的作用。

我们可以通过使用 `RouteData.Values` 属性在操作方法中访问任何段变量。为了演示这一点，我们在 `HomeController` 类中添加了一个名为 `CustomVariable` 的操作方法，如清单 13-16 所示。

*清单 13-16. 在操作方法中访问自定义段变量*

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace UrlsAndRoutes.Controllers {
    public class HomeController : Controller {

        public ActionResult Index() {
            ViewBag.Controller = "Home";
            ViewBag.Action = "Index";
            return View("ActionName");
        }

        public ActionResult CustomVariable() {
            ViewBag.Controller = "Home";
            ViewBag.Action = "CustomVariable";
            ViewBag.CustomVariable = RouteData.Values["id"];
            return View();
        }
    }
}
```

此方法获取路由 URL 模式中自定义变量的值，并使用 `ViewBag` 将其传递给视图。在代码编辑器中右键单击新的操作方法，然后选择 `添加视图`。将视图名称设置为 `CustomVariable`，然后单击 `添加` 按钮。Visual Studio 将在 `/Views/Home` 文件夹中创建一个新的 `CustomVariable.cshtml` 文件。编辑该视图，使其内容与清单 13-17 所示一致。

*清单 13-17. 显示自定义段变量的值*

```html
@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>自定义变量</title>
</head>
<body>
    <div>控制器是：@ViewBag.Controller</div>
    <div>操作是：@ViewBag.Action</div>
    <div>自定义变量是：@ViewBag.CustomVariable</div>
</body>
</html>
```

要查看自定义段变量的效果，请启动应用程序并导航到 URL `/Home/CustomVariable/Hello`。将调用 `Home` 控制器中的 `CustomVariable` 操作方法，并从 `ViewBag` 中检索自定义段变量的值并传递给视图。您可以在图 13-7 中看到结果。

![Image](img/9781430242369_Fig13-07.jpg)

*图 13-7. 显示自定义段变量的值*

我们为 `id` 段变量提供了默认值，这意味着如果您导航到 `/Home/CustomVariable`，您将看到图 13-8 所示的结果。

![Image](img/9781430242369_Fig13-08.jpg)

*图 13-8. 自定义段变量的默认值*

### 单元测试：测试自定义段变量

我们在测试辅助方法中包含了测试自定义段变量的支持。`TestRouteMatch` 方法有一个可选参数，该参数接受一个匿名类型，其中包含我们要测试的属性名称及其预期值。以下是我们对 `TestIncomingRoutes` 测试方法所做的更改，以测试清单 13-15 中定义的路由：

```csharp
[TestMethod]
public void TestIncomingRoutes() {
    TestRouteMatch("~/", "Home", "Index", new { id = "DefaultId" });
    TestRouteMatch("~/Customer", "Customer", "index", new { id = "DefaultId" });
    TestRouteMatch("~/Customer/List", "Customer", "List",
        new { id = "DefaultId" });
    TestRouteMatch("~/Customer/List/All", "Customer", "List", new { id = "All" });
    TestRouteFail("~/Customer/List/All/Delete");
}
```


#### 使用自定义变量作为操作方法参数

使用 `RouteData.Values` 属性只是访问自定义路由变量的方式之一。另一种方式则更为优雅。如果我们为操作方法定义的参数名称与 URL 模式变量相匹配，MVC 框架就会将从 URL 中获取的值作为参数传递给该操作方法。例如，我们在清单 13-15 的路由中定义的自定义变量名为 `id`。我们可以修改 `CustomVariable` 操作方法，使其包含一个匹配的参数，如清单 13-18 所示。

*清单 13-18. 将自定义 URL 段变量映射到操作方法参数*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace UrlsAndRoutes.Controllers {
    public class HomeController : Controller {

        public ActionResult Index() {
            ViewBag.Controller = "Home";
            ViewBag.Action = "Index";
            return View("ActionName");
        }

        public ActionResult CustomVariable(string id) {
            ViewBag.Controller = "Home";
            ViewBag.Action = "CustomVariable";
            ViewBag.CustomVariable = id;
            return View();
        }
    }
}
```

当路由系统将 URL 与我们之前在清单 13-15 中定义的路由进行匹配时，URL 中第三个段的值会被赋给自定义变量 `id`。MVC 框架会将段变量列表与操作方法参数列表进行比较，如果名称匹配，则将 URL 中的值传递给该方法。

我们将 `id` 参数定义为 `string` 类型，但 MVC 框架会尝试将 URL 值转换为我们所定义的任何参数类型。如果我们将 `id` 参数声明为 `int` 或 `DateTime` 类型，那么我们将收到从 URL 解析为该类型实例的值。这是一个优雅且实用的功能，省去了我们自行处理类型转换的麻烦。

![Image](img/square.jpg) **注意** MVC 框架使用模型绑定系统将 URL 中包含的值转换为 .NET 类型，并且能够处理比本例中所示更复杂的情况。我们将在第 22 章中介绍模型绑定。

#### 定义可选 URL 段

*可选* URL 段是指用户无需指定，但也没有为其指定默认值的段。清单 13-19 展示了一个示例，我们通过将默认值设置为 `UrlParameter.Optional` 来指定某个段变量是可选的。

*清单 13-19. 指定可选 URL 段*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace UrlsAndRoutes {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {

            routes.MapRoute("MyRoute", "{controller}/{action}/{id}",
                new { controller = "Home", action = "Index",
                    id = UrlParameter.Optional });
        }
    }
}
```

无论是否提供了 `id` 段，此路由都会匹配相应的 URL。表 13-3 展示了该路由对不同 URL 的处理方式。

![Image](img/tab_13_3.jpg)

从表中可以看出，仅当传入的 URL 中存在对应的段时，`id` 变量才会被添加到变量集合中。如果你需要知道用户是否为某个段变量提供了值，这个特性会非常有用。当可选段变量没有提供值时，对应参数的值将为 `null`。我们在清单 13-20 中更新了控制器，使其能够在未为 `id` 段变量提供值时做出响应。

*清单 13-20. 检查是否为可选段变量提供了值*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace UrlsAndRoutes.Controllers {
    public class HomeController : Controller {

        public ActionResult Index() {
            ViewBag.Controller = "Home";
            ViewBag.Action = "Index";
            return View("ActionName");
        }

        public ActionResult CustomVariable(string id) {
            ViewBag.Controller = "Home";
            ViewBag.Action = "CustomVariable";
            ViewBag.CustomVariable = id == null ? "<no value>" : id;
            return View();
        }
    }
}
```

启动应用程序并导航到 `/Home/CustomVariable` 控制器 URL（该 URL 未为 `id` 段变量定义值）的结果，如图 13-9 所示。

![Image](img/9781430242369_Fig13-09.jpg)

*图 13-9. 检测 URL 何时不包含可选段变量的值*

##### 使用可选 URL 段来强制分离关注点

一些非常注重 MVC 模式中关注点分离的开发者不喜欢将段变量的默认值放在应用程序的路由中。如果这是一个问题，你可以结合使用 C# 可选参数和路由中的可选段变量来定义操作方法参数的默认值。例如，清单 13-21 展示了我们如何修改 `CustomVariable` 操作方法，为 `id` 参数定义一个默认值，当 URL 不包含该值时将使用此默认值。

*清单 13-21. 为操作方法参数定义默认值*

```
...
public ActionResult CustomVariable(string id = "DefaultId") {
    ViewBag.Controller = "Home";
    ViewBag.Action = "CustomVariable";
    ViewBag.CustomVariable = id;
    return View();
}
...
```

`id` 参数将始终有一个值（要么来自 URL，要么是默认值），因此我们移除了处理 `null` 值的代码。此操作方法结合我们在清单 13-19 中定义的路由，在功能上等同于我们在清单 13-15 中定义的这个路由：

```
...
routes.MapRoute("MyRoute", "{controller}/{action}/{id}",
    new { controller = "Home", action = "Index", id = "DefaultId" });
...
```

区别在于，`id` 段变量的默认值是在控制器代码中定义的，而不是在路由定义中。

**单元测试：可选 URL 段**

测试可选 URL 段时唯一需要注意的问题是，除非在 URL 中找到了值，否则段变量不会添加到 `RouteData.Values` 集合中。这意味着，除非你测试的 URL 包含可选段，否则不应在匿名类型中包含该变量。以下是我们针对清单 13-19 中定义的路由，对 `TestIncomingRoutes` 单元测试方法所做的修改。

```
...
[TestMethod]
public void TestIncomingRoutes() {

    TestRouteMatch("~/", "Home", "Index");
    TestRouteMatch("~/Customer", "Customer", "index");
    TestRouteMatch("~/Customer/List", "Customer", "List");
    TestRouteMatch("~/Customer/List/All", "Customer", "List", new { id = "All" });
    TestRouteFail("~/Customer/List/All/Delete");
}
...
```



### 定义可变长度路由

改变 URL 模式默认保守性的另一种方法是接受可变数量的 URL 段。这允许你在单个路由中路由任意长度的 URL。通过将其中一个段变量指定为*捕获所有*（catchall）来定义对可变段的支持，方法是在其前面加上星号（`*`），如清单 13-22 所示。

*清单 13-22. 指定捕获所有变量*

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace UrlsAndRoutes {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {

            routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
                new { controller = "Home", action = "Index",
                    id = UrlParameter.Optional });
        }
    }
}
```

我们扩展了上一个示例中的路由，添加了一个捕获所有段变量，我们富有想象力地将其命名为`catchall`。此路由现在将匹配*任何* URL，无论它包含多少个段或这些段的值是什么。前三个段分别用于设置`controller`、`action`和`id`变量的值。如果 URL 包含其他段，则它们都将分配给`catchall`变量，如表 13-4 所示。

![Image](img/tab_13_4.jpg)

此路由中的 URL 模式可以匹配的段数没有上限。请注意，由捕获所有变量捕获的段以`segment/segment/segment`的形式呈现。我们需要负责处理该字符串以分解出各个段。

**单元测试：测试捕获所有段变量**

我们可以像处理自定义变量一样处理捕获所有变量。唯一的区别是，我们必须期望多个段被连接成一个单一值，例如`segment/segment/segment`。请注意，我们不会收到前导或尾随的`/`字符。以下是对`TestIncomingRoutes`方法的修改，演示了如何使用清单 13-22 中定义的路由和表 13-4 中显示的 URL 来测试捕获所有段：

```csharp
...
[TestMethod]
public void TestIncomingRoutes() {

    TestRouteMatch("~/", "Home", "Index");
    TestRouteMatch("~/Customer", "Customer", "Index");
    TestRouteMatch("~/Customer/List", "Customer", "List");
    TestRouteMatch("~/Customer/List/All", "Customer", "List", new { id = "All" });
    TestRouteMatch("~/Customer/List/All/Delete", "Customer", "List",
        new { id = "All", catchall = "Delete" });
    TestRouteMatch("~/Customer/List/All/Delete/Perm", "Customer", "List",
        new { id = "All", catchall = "Delete/Perm" });
}
...
```

### 按命名空间优先处理控制器

当传入的 URL 匹配路由时，MVC 框架会获取`controller`变量的值并查找相应的名称。例如，当`controller`变量的值为`Home`时，MVC 框架会查找名为`HomeController`的控制器。这是一个*非限定*的类名，这意味着如果不同命名空间中有两个或多个名为`HomeController`的类，MVC 框架将不知道如何处理。

为了演示这个问题，在示例项目的根目录中创建一个名为`AdditionalControllers`的新文件夹，并添加一个新的`Home`控制器，将其内容设置为与清单 13-23 中的内容匹配。

*清单 13-23. 向示例项目添加第二个 Home 控制器*

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace UrlsAndRoutes.AdditionalControllers {
    public class HomeController : Controller {

        public ActionResult Index() {
            ViewBag.Controller = "Additional Controllers - Home";
            ViewBag.Action = "Index";
            return View("ActionName");
        }
    }
}
```

当你启动应用程序时，将看到图 13-10 中显示的错误。

![Image](img/9781430242369_Fig13-10.jpg)

*图 13-10. 当存在两个同名控制器时显示的错误*

MVC 框架搜索名为`HomeController`的类，并找到了两个：一个在我们的原始项目中，另一个在我们的`AdditionalControllers`项目中。如果你阅读图 13-10 中显示的错误文本，可以看到 MVC 框架友好地告诉我们它找到了哪些类。

这个问题比你预期的更常见，尤其是在处理一个大型 MVC 项目，并且使用了来自其他开发团队或第三方供应商的控制器库时。例如，将用户帐户相关的控制器命名为`AccountController`是很自然的，遇到命名冲突只是时间问题。

为了解决这个问题，我们可以告诉 MVC 框架在尝试解析控制器类的名称时优先考虑某些命名空间，如清单 13-24 所示。

*清单 13-24. 指定命名空间解析顺序*

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace UrlsAndRoutes {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {

            routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
                new { controller = "Home", action = "Index",
                    id = UrlParameter.Optional
                },
                new[] { "URLsAndRoutes.AdditionalControllers" });
        }
    }
}
```

我们将命名空间表示为一个字符串数组，并在清单中告诉 MVC 框架首先在`URLsAndRoutes.AdditionalControllers`命名空间中查找，然后再查找其他位置。

如果在该命名空间中找不到合适的控制器，则 MVC 框架将恢复其常规行为，并在所有可用的命名空间中查找。一旦你对路由进行了此添加并启动应用程序，你将看到图 13-11 中显示的结果，该图显示对根 URL 的请求（该请求被转换为对`Home`控制器中`Index`操作方法的请求）已被发送到我们在`AdditionalControllers`命名空间中定义的控制器。

![Image](img/9781430242369_Fig13-11.jpg)

*图 13-11. 优先处理指定命名空间中的控制器*



添加到路由中的命名空间具有同等优先级。MVC 框架不会在检查第一个命名空间后再检查第二个，以此类推。例如，假设我们将项目的两个命名空间都添加到路由中，如下所示：

```
routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
    new { controller = "Home", action = "Index",
        id = UrlParameter.Optional
    },
new[] { "URLsAndRoutes.AdditionalControllers", "UrlsAndRoutes.Controllers" });
```

我们会看到与图 13-10 相同的错误，因为 MVC 框架会尝试在我们添加到路由的*所有*命名空间中解析控制器类名。如果我们希望优先使用某个命名空间中的单个控制器，而让所有其他控制器在另一个命名空间中解析，则需要创建多个路由，如清单 13-25 所示。

*清单 13-25. 使用多个路由控制命名空间解析*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace UrlsAndRoutes {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {

            routes.MapRoute("AddContollerRoute", "Home/{action}/{id}/{*catchall}",
                new { controller = "Home", action = "Index",
                    id = UrlParameter.Optional },
                new[] { "URLsAndRoutes.AdditionalControllers" });

            routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
                new { controller = "Home", action = "Index",
                    id = UrlParameter.Optional },
                new[] { "URLsAndRoutes.Controllers" });
        }
    }
}
```

我们的第一个路由在用户显式请求第一个段为 `Home` 的 URL 时生效，并将目标定位到 `AdditionalControllers` 文件夹中的 `Home` 控制器。所有其他请求（包括未指定第一个段的请求）将由 `Controllers` 文件夹中的控制器处理。

我们可以指示 MVC 框架*仅*在我们指定的命名空间中查找。如果找不到匹配的控制器，框架将不会在其他地方搜索。清单 13-26 展示了如何使用此功能。

*清单 13-26. 禁用回退命名空间*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace UrlsAndRoutes {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {

            Route myRoute = routes.MapRoute("AddContollerRoute",
                        "Home/{action}/{id}/{*catchall}",
                    new { controller = "Home", action = "Index",
                        id = UrlParameter.Optional },
                    new[] { "URLsAndRoutes.AdditionalControllers" });

            myRoute.DataTokens["UseNamespaceFallback"] = false;
        }
    }
}
```

`MapRoute` 方法返回一个 `Route` 对象。在之前的示例中我们一直忽略这一点，因为我们不需要对创建的路由进行任何调整。要禁用对其他命名空间中控制器的搜索，我们获取 `Route` 对象，并将 `DataTokens` 集合属性中的 `UseNamespaceFallback` 键设置为 `false`。

此设置将传递给负责查找控制器的组件，该组件称为*控制器工厂*，我们将在第 17 章中详细讨论。添加此设置的效果是，无法由 `AdditionalControllers` 文件夹中的 `Home` 控制器满足的请求将会失败。

### 约束路由

在本章开头，我们描述了 URL 模式在匹配段的数量上是保守的，而在匹配段的内容上是宽松的。前面几节解释了控制保守程度的不同技术——使用默认值、可选变量等使路由匹配更多或更少的段。

现在，我们来看看如何控制匹配 URL 段内容时的宽松程度——如何限制路由将匹配的 URL 集合。一旦我们能够控制路由行为的这两个方面，就可以创建精确如激光般的 URL 模式。

#### 使用正则表达式约束路由

我们要介绍的第一种技术是使用正则表达式约束路由。清单 13-27 包含一个示例。

*清单 13-27. 使用正则表达式约束路由*

```
...
public static void RegisterRoutes(RouteCollection routes) {
     routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
        new { controller = "Home", action = "Index", id = UrlParameter.Optional },
        new { controller = "^H.*"},
        new[] { "URLsAndRoutes.Controllers"});
}
...
```

我们通过将约束作为参数传递给 `MapRoute` 方法来定义约束。与默认值一样，约束以匿名类型表示，其中类型的属性对应于我们想要约束的段变量的名称。

在此示例中，我们使用了一个带有正则表达式的约束，该正则表达式仅匹配 `controller` 变量值以字母 `H` 开头的 URL。

![Image](img/square.jpg) **注意** 默认值在检查约束之前使用。因此，例如，如果我们请求 URL `/`，则会应用 `controller` 的默认值 `Home`。然后检查约束，由于 `controller` 值以 `H` 开头，默认 URL 将匹配该路由。

#### 将路由约束到一组特定值

我们可以使用正则表达式来约束路由，使得只有 URL 段的特定值才能导致匹配。我们使用竖线（`|`）字符来实现这一点，如清单 13-28 所示。

*清单 13-28. 将路由约束到一组特定的段变量值*

```
...
public static void RegisterRoutes(RouteCollection routes) {

    routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
        new { controller = "Home", action = "Index", id = UrlParameter.Optional },
new { controller = "^H.*", action = "^Index$|^About$"},
        new[] { "URLsAndRoutes.Controllers"});
}
...
```

此约束将仅允许路由匹配 `action` 段值为 `Index` 或 `About` 的 URL。约束是共同应用的，因此对 `action` 变量施加的限制与对 `controller` 变量施加的限制相结合。这意味着清单 13-28 中的路由仅在 `controller` 变量以字母 `H` 开头且 `action` 变量为 `Index` 或 `About` 时才会匹配 URL。现在，你应该明白我们所说的创建非常精确的路由是什么意思了。



#### 使用 HTTP 方法约束路由

我们可以约束路由，使其仅在通过特定 HTTP 方法请求 URL 时才匹配，如代码清单 13-29 所示。

*代码清单 13-29\. 基于 HTTP 方法约束路由*

```
...
public static void RegisterRoutes(RouteCollection routes) {

    routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
        new { controller = "Home", action = "Index", id = UrlParameter.Optional },
        new { controller = "^H.*", action = "Index|About",
            httpMethod = new HttpMethodConstraint("GET") },
        new[] { "URLsAndRoutes.Controllers" });
}
...
```

指定 HTTP 方法约束的格式略显奇特。我们给属性起什么名字并不重要，只要将其赋值为 `HttpMethodConstraint` 类的实例即可。在清单中，我们将约束属性命名为 `httpMethod`，以便与之前定义的基于值的约束区分开来。

![Image](img/square.jpg) **注意** 通过 HTTP 方法约束路由的能力，与使用 `HttpGet` 和 `HttpPost` 等特性限制操作方法的能力无关。路由约束在请求管道中更早被处理，它们决定了处理请求所需的控制器和操作方法的名称。而操作方法特性则用于确定控制器将使用哪个具体的操作方法为请求提供服务。我们将在第 14 章中详细介绍如何处理不同类型的 HTTP 方法（包括更不常见的如 `PUT` 和 `DELETE` 等方法）。

我们将想要支持的 HTTP 方法名称作为字符串参数传递给 `HttpMethodConstraint` 类的构造函数。在清单中，我们将路由限制为仅响应 `GET` 请求，但我们也可以轻松地添加对其他方法的支持，如下所示：

```
...
httpMethod = new HttpMethodConstraint("GET", "POST") },
...
```

**单元测试：路由约束**

在测试受约束的路由时，同时测试能够匹配的 URL 和试图排除的 URL 非常重要，你可以使用本章开头介绍的辅助方法来完成此操作。以下是对 `TestIncomingRoutes` 测试方法的修改，用于测试代码清单 13-29 中定义的路由：

```
...
[TestMethod]
public void TestIncomingRoutes() {

    TestRouteMatch("~/", "Home", "Index");
    TestRouteMatch("~/Home", "Home", "Index");
    TestRouteMatch("~/Home/Index", "Home", "Index");

    TestRouteMatch("~/Home/About", "Home", "About");
    TestRouteMatch("~/Home/About/MyId", "Home", "About", new { id = "MyId" });
    TestRouteMatch("~/Home/About/MyId/More/Segments", "Home", "About",
        new {
            id = "MyId",
            catchall = "More/Segments"
        });

    TestRouteFail("~/Home/OtherAction");
    TestRouteFail("~/Account/Index");
    TestRouteFail("~/Account/About");
}
...
```

#### 定义自定义约束

如果标准约束无法满足你的需求，你可以通过实现 `IRouteConstraint` 接口来定义自己的自定义约束。为了演示此功能，我们在示例项目中添加了一个 `Infrastructure` 文件夹，并创建了一个名为 `UserAgentConstraint.cs` 的新类文件，其内容如代码清单 13-30 所示。

*代码清单 13-30\. 创建自定义路由约束*

```
using System.Web;
using System.Web.Routing;

namespace UrlsAndRoutes.Infrastructure {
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

`IRouteConstraint` 接口定义了 `Match` 方法，实现类可以通过该方法向路由系统指示其约束是否已满足。`Match` 方法的参数提供了对客户端请求、正在评估的路由、约束的参数名称、从 URL 中提取的段变量，以及请求是检查传入还是传出 URL 的详细信息。在我们的示例中，我们检查客户端请求的 `UserAgent` 属性值，看它是否包含传递给构造函数的值。代码清单 13-31 展示了在路由中使用自定义约束的情况。

*代码清单 13-31\. 在路由中应用自定义约束*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;
using UrlsAndRoutes.Infrastructure;

namespace UrlsAndRoutes {
    public class RouteConfig {

        public static void RegisterRoutes(RouteCollection routes) {

            routes.MapRoute("ChromeRoute", "{*catchall}",
                new { controller = "Home", action = "Index" },
                new {
                    customConstraint = new UserAgentConstraint("Chrome")
                },
                new[] { "UrlsAndRoutes.AdditionalControllers" });

            routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
                new { controller = "Home", action = "Index",
                    id = UrlParameter.Optional },
                new[] { "URLsAndRoutes.Controllers" });
        }
    }
}
```

在清单中，我们约束了第一个路由，使其仅匹配来自用户代理字符串包含 `Chrome` 的浏览器的请求。如果该路由匹配，则无论所请求 URL 的结构和内容如何，请求都将被发送到 `AdditionalControllers` 文件夹中定义的 `Home` 控制器的 `Index` 操作方法。我们的 URL 模式仅包含一个 catchall 段变量，这意味着 `controller` 和 `action` 段变量的值将始终取自默认值，而不是 URL 本身。

第二个路由将匹配所有其他请求，并定位到 `Controllers` 文件夹中的控制器。这些路由的效果是，某种浏览器最终总会访问应用程序中的同一个位置——你可以在图 13-12 中看到这一点，该图展示了使用 Google Chrome 浏览器导航到应用程序的效果。

![Image](img/9781430242369_Fig13-12.jpg)

*图 13-12\. 使用 Google Chrome 浏览器导航到应用程序*

图 13-13 展示了使用 Internet Explorer 导航到示例应用程序的结果。

![Image](img/9781430242369_Fig13-13.jpg)

*图 13-13\. 使用 Internet Explorer 导航到应用程序*

![Image](img/square.jpg) **注意** 需要说明的是，因为这是那种会让我们收到愤怒来信的事情，我们并不是建议你限制应用程序使其仅支持一种浏览器。我们使用用户代理字符串仅仅是为了演示自定义路由约束，并且我们相信所有浏览器都应享有平等机会。我们非常讨厌那些试图强迫用户使用其偏好的浏览器的网站。



### 磁盘文件的路由请求

并非所有针对 MVC 应用的请求都是针对控制器和操作的。我们仍然需要一种方式来提供诸如图片、静态 HTML 文件、JavaScript 库等内容。作为演示，我们使用 `HTML 页面` 项模板在示例 MVC 应用的 `Content` 文件夹中创建了一个名为 `StaticContent.html` 的文件。清单 13-32 展示了该文件的内容。

*清单 13-32\. StaticContent.html 文件*

```
<!DOCTYPE html>
<html >
    <head><title>静态 HTML 内容</title></head>
    <body>
        这是静态 html 文件 (~/Content/StaticContent.html)
    </body>
</html>
```

路由系统为提供此类内容提供了内置支持。如果你启动应用并请求 URL `/Content/StaticContent.html`，你将在浏览器中看到这个简单 HTML 文件的内容，如图 13-14 所示。

![图片](img/9781430242369_Fig13-14.jpg)

*图 13-14\. 请求静态内容文件*

默认情况下，路由系统会在评估应用的路由*之前*检查 URL 是否匹配磁盘文件，这就是为什么我们无需添加路由就能获得图 13-14 所示结果的原因。

如果请求的 URL 与磁盘上的文件匹配，则会提供该磁盘文件，并且应用定义的路由将永远不会被使用。我们可以反转此行为，以便在检查磁盘文件之前先评估我们的路由，方法是将 `RouteCollection` 的 `RouteExistingFiles` 属性设置为 `true`，如 清单 13-33 所示。

*清单 13-33\. 在文件检查之前启用路由评估*

```
public static void RegisterRoutes(RouteCollection routes) {

    routes.RouteExistingFiles = true;

    routes.MapRoute("ChromeRoute", "{*catchall}",
        new { controller = "Home", action = "Index" },
        new {
            customConstraint = new UserAgentConstraint("Chrome")
        },
        new[] { "UrlsAndRoutes.AdditionalControllers" });

    routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
        new { controller = "Home", action = "Index",
            id = UrlParameter.Optional },
        new[] { "URLsAndRoutes.Controllers" });
}
```

惯例是将此语句放在 `RegisterRoutes` 方法的顶部附近，尽管即使你在定义路由之后设置它，它也会生效。

#### 配置应用服务器

Visual Studio 2012 使用 IIS Express 作为 MVC 应用项目的应用服务器。我们不仅需要在 `RegisterRoutes` 方法中将 `RouteExistingFiles` 属性设置为 `true`，还需要告诉 IIS Express 在将磁盘文件请求传递给 MVC 路由系统之前不要拦截它们。

首先，启动 IIS Express——最简单的方法是从 Visual Studio 启动 MVC 应用，这将导致 IIS Express 图标出现在任务栏上。右键单击该图标，然后从弹出菜单中选择 `显示所有应用程序`。在 `站点名称` 列中单击 `UrlsAndRoutes` 以显示 IIS 配置信息，如图 13-15 所示。

![图片](img/9781430242369_Fig13-15.jpg)

*图 13-15\. IIS Express 配置信息*

单击窗口底部的 `配置` 链接，在 Visual Studio 中打开 IIS Express 配置文件。现在按 `Control+F` 并搜索 `UrlRoutingModule-4.0`。在配置文件的 `modules` 部分会找到一个条目，我们需要将 `preCondition` 属性设置为空字符串，如下所示：

```
<add name="UrlRoutingModule-4.0" type="System.Web.Routing.UrlRoutingModule"
preCondition="" />
```

现在在 Visual Studio 中重新启动应用，让修改后的设置生效，并导航到 `/Content/StaticContent.html` URL。你将看到图 13-16 中显示的错误消息，而不是文件内容——出现此错误是因为对 HTML 文件的请求已传递给 MVC 路由系统，但匹配该 URL 的路由将请求定向到了不存在的 `Content` 控制器。

![图片](img/9781430242369_Fig13-16.jpg)

*图 13-16\. 请求由路由系统处理的静态内容 URL*

![图片](img/square.jpg) **提示** 另一种方法是使用 Visual Studio 开发服务器，你可以在项目配置的 Web 部分激活它，当你从 Visual Studio 的 `项目` 菜单中选择 `UrlsAndRoutes 属性` 项时即可使用。开发服务器非常简单，不像 IIS Express 那样是 IIS 的简化版本，因此它不会以相同的方式拦截请求。

#### 为磁盘文件定义路由

一旦属性设置为 `true`，我们就可以定义匹配对应于磁盘文件的 URL 的路由，例如 清单 13-34 中所示的路由。

*清单 13-34\. URL 模式对应于磁盘文件的路由*

```
...
public static void RegisterRoutes(RouteCollection routes) {

    routes.RouteExistingFiles = true;

    routes.MapRoute("DiskFile", "Content/StaticContent.html",
        new {
            controller = "Customer",
            action = "List",
        });

    routes.MapRoute("ChromeRoute", "{*catchall}",
        new { controller = "Home", action = "Index" },
        new {
            customConstraint = new UserAgentConstraint("Chrome")
        },
        new[] { "UrlsAndRoutes.AdditionalControllers" });

    routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
        new { controller = "Home", action = "Index",
            id = UrlParameter.Optional },
        new[] { "URLsAndRoutes.Controllers" });
}
...
```

此路由将对 URL `Content/StaticContent.html` 的请求映射到 `Customer` 控制器的 `List` 操作。你可以在图 13-17 中看到 URL 映射的效果，我们通过启动应用并再次导航到 `/Content/StaticContent.html` URL 创建了该图。

![图片](img/9781430242369_Fig13-17.jpg)

*图 13-17\. 使用路由拦截对磁盘文件的请求*

对磁盘文件的路由请求需要仔细考虑，尤其是因为 URL 模式会像匹配其他任何 URL 一样急切地匹配这些类型的 URL。例如，正如你在上一节中看到的，对 `/Content/StaticContent.html` 的请求会被诸如 `{controller}/{action}` 之类的 URL 模式匹配。除非你非常小心，否则最终可能会得到一些异常奇怪的结果并降低性能。因此，启用此选项是万不得已的办法。



### 绕过路由系统

设置上一节演示的 `RouteExistingFiles` 属性，可以使路由系统更具包容性。通常会被路由系统绕过的请求，现在会根据我们定义的路由进行评估。

与此功能相对应的是，我们可以让路由系统*减少*包容性，阻止 URL 根据我们的路由进行评估。我们通过使用 `RouteCollection` 类的 `IgnoreRoute` 方法来实现这一点，如清单 13-35 所示。

*清单 13-35. 使用 IgnoreRoute 方法*

```
...
public static void RegisterRoutes(RouteCollection routes) {

    routes.RouteExistingFiles = true;

    routes.IgnoreRoute("Content/{filename}.html");

    routes.MapRoute("DiskFile", "Content/StaticContent.html",
        new {
            controller = "Customer",
            action = "List",
        });

    routes.MapRoute("ChromeRoute", "{*catchall}",
        new { controller = "Home", action = "Index" },
        new {
            customConstraint = new UserAgentConstraint("Chrome")
        },
        new[] { "UrlsAndRoutes.AdditionalControllers" });

    routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
        new { controller = "Home", action = "Index",
            id = UrlParameter.Optional },
        new[] { "URLsAndRoutes.Controllers" });
}
...
```

我们可以使用像 `{filename}` 这样的段变量来匹配一系列 URL。在这种情况下，URL 模式将匹配任何两段的 URL，其中第一段是 `Content`，第二段内容具有 `.html` 扩展名。

`IgnoreRoute` 方法在 `RouteCollection` 中创建一个条目，该条目的路由处理程序是 `StopRoutingHandler` 类的实例，而不是 `MvcRouteHandler`。路由系统被硬编码为识别此处理程序。如果传递给 `IgnoreRoute` 方法的 URL 模式匹配，则不会评估后续路由，就像匹配常规路由时一样。因此，调用 `IgnoreRoute` 方法的位置非常重要。如果你启动应用程序并再次导航到 `/Content/StaticContent.html` URL，你将看到 HTML 文件的内容，因为 `StopRoutingHandler` 对象在任何其他可能匹配该 URL 的路由之前被处理。

### 总结

在本章中，我们深入探讨了路由系统。你已经了解了传入 URL 是如何被匹配和处理的，以及如何通过更改 URL 段的匹配方式、使用默认值和可选段来自定义路由。我们还向你展示了如何约束路由以缩小它们匹配的请求范围，以及如何路由静态内容的请求。

在下一章中，我们将向你展示如何从视图中的路由生成传出 URL，以及如何使用 MVC 框架的区域功能，该功能依赖于路由系统，可用于管理大型且复杂的 MVC 框架应用程序。

## 第 14 章

![Image](img/3squ.jpg)

## 高级路由功能

在上一章中，我们向你展示了如何使用路由系统处理传入的 URL——但这只是故事的一部分。我们还需要能够使用我们的 URL 模式生成*传出 URL*，以便嵌入到视图中，这样用户就可以点击链接并将表单提交回我们的应用程序，从而定位到正确的控制器和操作。在本章中，我们将向你展示生成传出 URL 的不同技术，向你展示如何通过替换标准的 MVC 路由实现类来自定义路由系统，并使用 MVC 框架的*区域*功能，该功能允许你将大型复杂的 MVC 应用程序分解为可管理的块。在本章的最后，我们将提供一些关于 MVC 框架应用程序中 URL 模式的最佳实践建议。

### 准备示例项目

我们将继续使用上一章中的 `UrlsAndRoutes` 项目，但在开始之前，我们需要做一些更改。

首先，删除 `AdditionalControllers` 文件夹及其包含的 `HomeController.cs` 文件。我们创建这个文件夹和文件是为了演示如何对命名空间进行优先级排序，之后不再需要它们。要执行删除操作，请右键单击 `AdditionalControllers` 文件夹，然后从弹出菜单中选择 `Delete`。

我们需要做的另一项更改是简化应用程序中的路由。编辑你的 `App_Start/RouteConfig.cs` 文件，使其内容与清单 14-1 所示一致。

*清单 14-1. 简化 RouteConfig.cs 文件中的示例路由*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;
using UrlsAndRoutes.Infrastructure;

namespace UrlsAndRoutes {
    public class RouteConfig {

        public static void RegisterRoutes(RouteCollection routes) {

            routes.MapRoute("MyRoute", "{controller}/{action}/{id}",
                new { controller = "Home", action = "Index",
                    id = UrlParameter.Optional });
        }
    }
}
```

### 在视图中生成传出 URL

在几乎每个 MVC 框架应用程序中，你都会希望允许用户从一个视图导航到另一个视图，这通常依赖于在第一个视图中包含一个链接，该链接指向生成第二个视图的操作方法。

很容易想到直接添加一个静态的 `a` 元素，其 `href` 属性指向操作方法，如下所示：

```
<a href="/Home/CustomVariable">这是一个传出 URL</a>
```

这个 HTML 元素创建了一个链接，该链接将被处理为对 `Home` 控制器上 `CustomVariable` 操作方法的请求，并带有可选的段变量 `Hello`。像这样手动定义的 URL 创建起来快速简单。但它们也非常危险，当你更改应用程序的 URL 模式时，所有硬编码的 URL 都会失效。然后你必须遍历应用程序中的所有视图，并更新所有对控制器和操作方法的引用——这个过程繁琐、容易出错且难以测试。

更好的替代方案是使用路由系统生成传出 URL，这确保了 URL 模式被用来动态生成 URL，并且能够保证反映应用程序的 URL 模式。



#### 使用路由系统生成出站 URL

在视图中生成出站 URL 最简单的方法是调用 `Html.ActionLink` 辅助方法，如清单 14-2 所示，该清单展示了我们在 `/Views/Shared/ActionName.cshtml` 视图中添加的内容。

*清单 14-2\. 使用 `Html.ActionLink` 辅助方法生成出站 URL*

```
@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>ActionName</title>
</head>
<body>
    <div>The controller is: @ViewBag.Controller</div>
    <div>The action is: @ViewBag.Action</div>
    <div>
        @Html.ActionLink("This is an outgoing URL", "CustomVariable")
    </div>
</body>
</html>
```

`ActionLink` 方法的参数分别是链接的文本和链接应指向的操作方法的名称。启动应用程序并让浏览器导航到根 URL，即可看到此添加操作的结果，如图 14-1 所示。

![Image](img/9781430242369_Fig14-01.jpg)

*图 14-1\. 向视图添加出站 URL*

`ActionLink` 方法生成的 HTML 基于当前的路由配置。例如，使用清单 14-1 中定义的架构（并假设该视图是通过对 `Home` 控制器的请求呈现的），我们会得到以下 HTML：

```
<a href="/Home/CustomVariable">This is an outgoing URL</a>
```

现在，这看起来似乎是我们绕了一大圈来重新创建之前展示的手动定义的 URL，但这种方法的优势在于它能自动响应路由配置的变化。作为演示，我们修改了定义的路由，在 `RouteConfig.cs` 文件中添加了一条新路由，如清单 14-3 所示。

*清单 14-3\. 向示例应用程序添加路由*

```
...
public static void RegisterRoutes(RouteCollection routes) {

    routes.MapRoute("NewRoute", "App/Do{action}",
        new { controller = "Home" });

    routes.MapRoute("MyRoute", "{controller}/{action}/{id}",
        new { controller = "Home", action = "Index",
            id = UrlParameter.Optional });
}
...
```

新路由更改了针对 `Home` 控制器的请求的 URL 架构。如果启动应用程序，您会看到此更改已反映在 `ActionLink` HTML 辅助方法生成的 HTML 中，如下所示：

```
<a href="/App/DoCustomVariable">This is an outgoing URL</a>
```

您可以看到，以这种方式生成链接解决了维护问题。我们能够更改路由架构，并使视图中的出站链接自动反映这一更改。当然，当您点击链接时，出站 URL 会变成一个常规请求，因此路由系统会再次被用来正确定位操作方法——如图 14-2 所示。

![Image](img/9781430242369_Fig14-02.jpg)

*图 14-2\. 点击链接的效果是将出站 URL 转换为入站请求*

**理解出站 URL 路由匹配**

您已经看到，更改定义 URL 架构的路由会改变出站 URL 的生成方式。应用程序通常会定义多条路由，理解路由是如何被选中用于 URL 生成至关重要。路由系统按照路由添加到传递给 `RegisterRoutes` 方法的 `RouteCollection` 对象中的顺序来处理它们。每条路由都会被检查是否匹配，这需要满足三个条件：

*   URL 模式中定义的每个段变量都必须有一个可用的值。为了找到每个段变量的值，路由系统首先会查找我们提供的值（使用匿名类型的属性），然后查找当前请求的变量值，最后查找路由中定义的默认值。（我们将在本章后面部分回到这些值的第二个来源。）
*   我们为段变量提供的任何值都不能与路由中定义的仅默认变量冲突。这些变量是已提供默认值但未出现在 URL 模式中的变量。例如，在以下路由定义中，`myVar` 是一个仅默认变量：

```
          routes.MapRoute("MyRoute", "{controller}/{action}",
              new { myVar = "true" });
```

要使此路由匹配，我们必须注意不要为 `myVar` 提供值，或者确保我们提供的值与默认值匹配。

*   所有段变量的值必须满足路由约束。有关不同类型约束的示例，请参阅本章前面的“约束路由”部分。

需要明确的是：路由系统不会尝试找到提供*最佳*匹配的路由。它只找到*第一个*匹配的路由，然后使用该路由生成 URL；任何后续路由都会被忽略。因此，您应该首先定义最具体的路由。测试出站 URL 生成非常重要。如果您尝试生成一个找不到匹配路由的 URL，您将创建一个包含空 `href` 属性的链接，如下所示：

```
<a href="">About this application</a>
```

该链接会在视图中正常渲染，但当用户点击时无法按预期工作。如果您只生成 URL（我们将在本章后面部分展示如何操作），那么结果将是 `null`，在视图中渲染为空字符串。您可以通过使用命名路由来对路由匹配施加一些控制。有关详细信息，请参阅本章后面的“从特定路由生成 URL”部分。

第一个满足这些条件的 `Route` 对象将生成一个非 `null` 的 URL，并终止 URL 生成过程。选定的参数值将替换每个段参数，任何尾随的默认值序列将被省略。如果您提供了任何不对应于段参数或默认参数的显式参数，那么该方法会将它们作为一组查询字符串名称/值对附加。

**单元测试：测试出站 URL**

测试出站 URL 生成的最简单方法是使用静态的 `UrlHelper.GenerateUrl` 方法，该方法包含用于指导路由生成的各种方式的参数——例如，通过指定路由名称、控制器、操作、段值等。以下是一个测试方法，用于验证针对清单 14-3 中定义的路由的 URL 生成，我们将其添加到测试项目的 `RouteTests.cs` 文件中（因为它使用了我们在上一章中定义的测试实用方法）：

```
...
[TestMethod]
public void TestIncomingRoutes() {
   // ...代码已删除以防止测试失败...
}

[TestMethod]
public void TestOutgoingRoutes() {

    // 安排
    RouteCollection routes = new RouteCollection();
    RouteConfig.RegisterRoutes(routes);
    RequestContext context = new RequestContext(CreateHttpContext(),
        new RouteData());

    // 操作 - 生成 URL
    string result = UrlHelper.GenerateUrl(null, "Index", "Home", null,
        routes, context, true);

    // 断言
    Assert.AreEqual("/App/DoIndex", result);
}
...
```



我们生成的是 URL 而非链接，这样就不必担心测试周围的 HTML。`UrlHelper.GenerateUrl`方法需要一个`RequestContext`对象，我们使用`CreateHttpContext`测试辅助方法中的模拟`HttpContextBase`对象来创建该对象。有关`CreateHttpContext`的完整源代码，请参阅本章前面介绍的用于测试传入 URL 的单元测试。

我们从`TestIncomingRoutes`方法中移除了代码，因为我们的测试代码并未反映本章中对路由所做的更改，而且我们不想持续更新测试，因为我们专注于传出路由。

### 定位其他控制器

`ActionLink`方法的默认版本假定你要定位到与导致视图被渲染的同一控制器中的操作方法。若要创建指向不同控制器的传出 URL，可以使用允许指定控制器名称的不同重载，如清单 14-4 所示，该清单展示了我们对`ActionName.cshtml`视图所做的更改。

![图片](img/square.jpg) **注意** 路由系统在生成传出 URL 时，对应用程序的了解程度并不比处理传入请求时更多。这意味着你为操作方法和控制器提供的值不会被验证，因此必须注意不要指定不存在的目标。

*清单 14-4. 使用 ActionLink 辅助方法定位不同控制器*

```
@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>ActionName</title>
</head>
<body>
    <div>控制器是：@ViewBag.Controller</div>
    <div>操作是：@ViewBag.Action</div>
    <div>
        @Html.ActionLink("这是一个传出 URL", "CustomVariable")
    </div>
    <div>
        @Html.ActionLink("此链接指向另一个控制器", "Index", "Admin")
    </div>
</body>
</html>
```

渲染视图时，你将看到生成以下 HTML：

```
<a href="/Admin">此链接指向另一个控制器</a>
```

我们请求指向`Admin`控制器上`Index`操作方法的 URL，`ActionLink`方法将其表示为`/Admin`。路由系统相当智能，它知道应用程序中定义的路由默认会使用`Index`操作方法，因此可以省略不必要的段。

### 传递额外值

你可以使用匿名类型为段变量传递值，其属性代表各个段。清单 14-5 提供了一个示例，我们将其添加到了`ActionName.cshtml`视图文件中。

*清单 14-5. 为段变量提供值*

```
...
<body>
    <div>控制器是：@ViewBag.Controller</div>
    <div>操作是：@ViewBag.Action</div>
    <div>
        @Html.ActionLink("这是一个传出 URL",
"CustomVariable", new { id = "Hello" })
    </div>
</body>
...
```

在此示例中，我们为名为`id`的段变量提供了一个值。如果我们的应用程序使用清单 14-3 中所示的路由，那么渲染视图时会得到以下 HTML：

```
<a href="/App/DoCustomVariable?id=Hello">这是一个传出 URL</a>
```

请注意，我们提供的值已作为查询字符串的一部分添加，以适配清单 14-3 中添加的路由所描述的 URL 模式。这是因为该路由中没有与`id`对应的段变量。在清单 14-6 中，我们编辑了`RouteConfig.cs`文件中的路由，以便仅使用包含`id`段的路由。

*清单 14-6. 在配置中禁用路由*

```
...
public static void RegisterRoutes(RouteCollection routes) {

    // 这些语句已被注释掉
    //routes.MapRoute("NewRoute", "App/Do{action}",
    //    new { controller = "Home" });

    routes.MapRoute("MyRoute", "{controller}/{action}/{id}",
        new { controller = "Home", action = "Index",
            id = UrlParameter.Optional });
}
...
```

如果我们重新启动应用程序，`ActionName.cshtml`视图中的 URL 将生成以下 HTML 元素：

```
<a href="/Home/CustomVariable/Hello">这是一个传出 URL</a>
```

这次，我们分配给`id`属性的值被包含为 URL 段，这与应用程序配置中的活动路由保持一致。我们提到过路由系统相当智能吗？

**理解段变量重用**

当我们描述传出 URL 的路由匹配方式时，我们解释过，在尝试为路由 URL 模式中的每个段变量查找值时，路由系统会查看当前请求中的值。这种行为让许多程序员感到困惑，并可能导致长时间的调试过程。

假设我们的应用程序只有一个路由，如下所示：

```
routes.MapRoute("MyRoute", "{controller}/{action}/{color}/{page}");
```

现在假设用户当前位于 URL `/Catalog/List/Purple/123`，我们渲染一个链接如下：

```
@Html.ActionLink("Click me", "List", "Catalog", new {page=789}, null)
```

你可能期望路由系统无法匹配该路由，因为我们没有为`color`段变量提供值，并且也没有定义默认值。然而，你错了。路由系统*会*匹配我们定义的路由。它将生成以下 HTML：

```
<a href="/Catalog/List/Purple/789">Click me</a>
```

路由系统非常渴望匹配路由，以至于它会重用传入 URL 中的段变量值。在这种情况下，由于我们假设用户起始的 URL，`color`变量最终得到了值`Purple`。

这*不是*最后的手段。路由系统会将其作为常规路由评估的一部分来应用，即使后续存在一个无需重用当前请求中的值即可匹配的路由。路由系统只会为那些在 URL 模式中出现在提供给`Html.ActionLink`方法的任何参数之前的段变量重用值。假设我们尝试创建这样一个链接：

```
@Html.ActionLink("Click me", "List", "Catalog", new {color="Aqua"}, null)
```

我们为`color`提供了值，但没有为`page`提供。但`color`在 URL 模式中出现在`page`之前，因此路由系统*不会*重用传入 URL 中的值，并且该路由将无法匹配。

处理此行为的最佳方法是防止其发生。我们强烈建议你不要依赖此行为，并且为 URL 模式中的所有段变量提供值。依赖此行为不仅会使你的代码更难阅读，而且你最终会假设用户发出请求的顺序，这在你的应用程序进入维护阶段时最终会给你带来麻烦。



### 指定 HTML 属性

我们之前关注的是 `ActionLink` 辅助方法生成的 URL，但请记住，该方法生成的是一个完整的 HTML 锚点（`a`）元素。我们可以通过提供一个匿名类型来设置该元素的属性，该匿名类型的属性对应我们所需的属性。代码清单 14-7 展示了我们如何修改 `ActionName.cshtml` 视图，为 HTML `a` 元素设置一个 `id` 属性并分配一个类。

*代码清单 14-7\. 生成带属性的锚点元素*

```
...
<body>
    <div>控制器是：@ViewBag.Controller</div>
    <div>操作是：@ViewBag.Action</div>
    <div>
        @Html.ActionLink("这是一个出站 URL",
            "Index", "Home", null, new {id = "myAnchorID",
                @class = "myCSSClass"})
    </div>
</body>
...
```

我们创建了一个新的匿名类型，它包含 `id` 和 `class` 属性，并将其作为参数传递给 `ActionLink` 方法。我们为额外的分段变量值传递了 `null`，表示我们没有需要提供的值。

![图片](img/square.jpg) **提示** 请注意，我们在 `class` 属性前加了一个 `@` 字符。这是 C# 语言的一个特性，允许我们将保留关键字用作类成员的名称。

当这个对 `ActionLink` 的调用被渲染时，我们会得到以下 HTML：

```
<a class="myCSSClass" href="/" id="myAnchorID">这是一个出站 URL</a>
```

### 在链接中生成完全限定的 URL

到目前为止，我们生成的所有链接都包含相对 URL，但我们也可以使用 `ActionLink` 辅助方法来生成完全限定的 URL，如代码清单 14-8 所示。

*代码清单 14-8\. 生成完全限定的 URL*

```
...
<body>
    <div>控制器是：@ViewBag.Controller</div>
    <div>操作是：@ViewBag.Action</div>
    <div>
        @Html.ActionLink("这是一个出站 URL", "Index", "Home",
"https", "myserver.mydomain.com", " myFragmentName",
new { id = "MyId"},
new { id = "myAnchorID", @class = "myCSSClass"})
    </div>
</body>
...
```

这是参数最多的 `ActionLink` 重载版本，它允许我们提供协议（本例中为 `https`）、目标服务器名称（`myserver.mydomain.com`）和 URL 片段（`myFragmentName`）的值，以及你之前看到的所有其他选项。当在视图中渲染时，代码清单 14-8 中的调用会生成以下 HTML：

```
<a class="myCSSClass"
    href="https://myserver.mydomain.com/Home/Index/MyId#myFragmentName"
    id="myAnchorID">这是一个出站 URL</a>
```

我们建议尽可能使用相对 URL。完全限定的 URL 会对应用程序基础设施向用户呈现的方式产生依赖。我们见过许多大型应用程序，它们依赖的绝对 URL 因网络基础设施或域名策略的不协调变更而失效，而这些变更往往超出了程序员的控制范围。

### 生成 URL（而非链接）

`Html.ActionLink` 辅助方法生成完整的 HTML `<a>` 元素，这通常正是我们所需要的。然而，有时我们只需要一个 URL，这可能是因为我们想要显示该 URL、手动构建链接的 HTML、显示 URL 的值，或者将该 URL 作为数据元素包含在正在渲染的 HTML 页面中。

在这种情况下，我们可以使用 `Url.Action` 方法仅生成 URL，而不生成周围的 HTML。代码清单 14-9 展示了我们对 `ActionName.cshtml` 文件所做的修改，以使用 `Url.Action` 辅助方法创建一个 URL。

*代码清单 14-9\. 生成不带周围 HTML 的 URL*

```
@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>ActionName</title>
</head>
<body>
    <div>控制器是：@ViewBag.Controller</div>
    <div>操作是：@ViewBag.Action</div>
    <div>这是一个 URL：
        @Url.Action("Index", "Home", new { id = "MyId" })
    </div>
</body>
</html>
```

`Url.Action` 方法的工作方式与 `Html.ActionLink` 方法相同，区别仅在于它只生成 URL。这两个方法的重载版本及其接受的参数是相同的，你可以使用 `Url.Action` 完成我们在前面章节中用 `Html.ActionLink` 演示的所有操作。你可以在图 14-3 中看到代码清单 14-9 中的 URL 在视图中是如何渲染的。

![图片](img/9781430242369_Fig14-03.jpg)

*图 14-3\. 在视图中渲染 URL（与链接相对）*

### 在操作方法中生成出站 URL

大多数情况下，我们希望在视图中生成出站 URL，但有时我们也需要在操作方法内部执行类似的操作。如果我们只需要生成一个 URL，我们可以使用与视图中相同的辅助方法，如代码清单 14-10 所示，该清单展示了我们添加到 `Home` 控制器中的一个新操作方法。

*代码清单 14-10\. 在操作方法中生成出站 URL*

```
...
public ViewResult MyActionMethod() {

    string myActionUrl = Url.Action("Index", new { id = "MyID" });
    string myRouteUrl = Url.RouteUrl(new { controller = "Home", action = "Index" });

    //... 对 URL 进行一些处理...
    return View();
}
...
```

对于示例应用程序中的路由，`myActionUrl` 变量将被设置为 `/Home/Index/MyID`，而 `myRouteUrl` 变量将被设置为 `/`，这与在视图中调用这些辅助方法所产生的结果一致。

一个更常见的需求是将客户端浏览器重定向到另一个 URL。我们可以通过返回调用 `RedirectToAction` 方法的结果来实现这一点，如代码清单 14-11 所示。

*代码清单 14-11\. 重定向到另一个操作*

```
...
public RedirectToRouteResult MyActionMethod() {
return RedirectToAction("Index");
}
...
```

`RedirectToAction` 方法的结果是一个 `RedirectToRouteResult`，它指示 MVC 框架向一个将调用指定操作的 URL 发出重定向指令。`RedirectToAction` 方法有常见的重载版本，用于指定控制器和生成 URL 中分段变量的值。

如果你想使用仅由对象属性生成的 URL 发送重定向，可以使用 `RedirectToRoute` 方法，如代码清单 14-12 所示。

*代码清单 14-12\. 重定向到由匿名类型属性生成的 URL*

```
...
public RedirectToRouteResult MyActionMethod() {
    return RedirectToRoute(new {
        controller = "Home",
        action = "Index",
        id = "MyID" });
}
```

此方法也返回一个 `RedirectToRouteResult` 对象，并且与调用 `RedirectToAction` 方法的效果完全相同。



#### 从特定路由生成 URL

在前面的示例中，我们让路由系统自行选择用于生成 URL 或链接的路由。本节将展示如何控制这一过程并选择特定路由。在清单 14-13 中，我们修改了 `RouteConfig.cs` 文件中的路由信息，以便更好地演示此功能。

*清单 14-13. 更改示例应用的路由配置*

```
...
public static void RegisterRoutes(RouteCollection routes) {
    routes.MapRoute("MyRoute", "{controller}/{action}");
    routes.MapRoute("MyOtherRoute", "App/{action}", new { controller = "Home" });
}
...
```

我们为这两个路由分别指定了名称——`MyRoute` 和 `MyOtherRoute`。为路由命名有两个原因：

- 作为路由用途的提醒
- 以便能够选择特定路由来生成出站 URL

我们安排路由时，将特异性最低的路由放在列表最前面。这意味着，如果我们像这样使用 `ActionLink` 方法生成链接：

```
@Html.ActionLink("Click me", "Index", "Customer")
```

出站链接将始终使用 `MyRoute` 生成，如下所示：

```
<a href="/Customer/Index">Click me</a>
```

你可以通过使用 `Html.RouteLink` 方法来覆盖默认的路由匹配行为，该方法允许你指定要使用的路由，如下所示：

```
@Html.RouteLink("Click me", "MyOtherRoute","Index", "Customer")
```

结果是，辅助器生成的链接如下所示：

```
<a Length="8" href="/App/Index?Length=5">Click me</a>
```

在此例中，我们指定的控制器 `Customer` 被路由覆盖，链接转而指向 `Home` 控制器。

**不要：反对命名路由的理由**

依赖路由名称生成出站 URL 的问题在于，这样做打破了 MVC 设计模式中至关重要的关注点分离。在视图或操作方法中生成链接或 URL 时，我们应关注用户将被导向的操作和控制器，而非将要使用的 URL 格式。将不同路由的知识引入视图或控制器，会创建我们本应避免的依赖关系。

我们倾向于避免为路由命名（即为路由名称参数指定 `null`）。我们更愿意使用代码注释来提醒自己每个路由的用途。

### 自定义路由系统

你已经看到路由系统是多么灵活和可配置，但如果它不能满足你的需求，你可以自定义其行为。在本节中，我们将展示两种实现方法。

#### 创建自定义 RouteBase 实现

如果你不喜欢标准 `Route` 对象匹配 URL 的方式，或者想要实现一些特殊功能，你可以从 `RouteBase` 派生一个替代类。这使你可以控制 URL 的匹配方式、参数的提取方式以及出站 URL 的生成方式。

要从 `RouteBase` 派生类，你需要实现两个方法：

- `GetRouteData(HttpContextBase httpContext)`：这是*入站 URL 匹配*的工作机制。框架依次对每个 `RouteTable.Routes` 条目调用此方法，直到其中一个返回非 `null` 值。
- `GetVirtualPath(RequestContext requestContext, RouteValueDictionary values)`：这是*出站 URL 生成*的工作机制。框架依次对每个 `RouteTable.Routes` 条目调用此方法，直到其中一个返回非 `null` 值。

为了演示这种自定义，我们将创建一个处理旧版 URL 请求的 `RouteBase` 类。假设我们已将现有应用程序迁移到 MVC 框架，但有些用户已将迁移前的 URL 添加为书签，或将其硬编码到脚本中。我们仍然需要支持这些旧 URL。我们可以使用常规路由系统来处理，但这个问题为本节提供了一个很好的示例。

首先，我们需要创建一个用于接收旧版请求的控制器。我们将控制器命名为 `LegacyController`，其内容如清单 14-14 所示。

*清单 14-14. LegacyController 类*

```
using System.Web.Mvc;

namespace UrlsAndRoutes.Controllers {

    public class LegacyController : Controller {

        public ActionResult GetLegacyURL(string legacyURL) {
            return View((object)legacyURL);
        }
    }
}
```

在这个简单的控制器中，`GetLegacyURL` 操作方法接收参数并将其作为视图模型传递给视图。如果我们真的实现这个控制器，我们会使用此方法来检索所请求的文件，但就目前而言，我们只是在视图中显示 URL。

![图片](img/square.jpg) **提示** 请注意，我们在清单 14-14 中将参数强制转换后传递给 `View` 方法。`View` 方法的一个重载版本接受一个指定要渲染的视图名称的字符串，如果没有强制转换，C# 编译器会认为我们想要调用这个重载。为了避免这种情况，我们将其强制转换为 `object`，以便调用传递视图模型并使用默认视图的重载。我们也可以通过使用同时接受视图名称和视图模型的重载来解决这个问题，但如果我们能避免，我们更倾向于不在操作方法之间建立显式关联。

与此操作关联的视图名为 `GetLegacyURL.cshtml`，如清单 14-15 所示。

*清单 14-15. GetLegacyURL 视图*

```
@model string

@{
    ViewBag.Title = "GetLegacyURL";
    Layout = null;
}

<h2>GetLegacyURL</h2>

The URL requested was: @Model
```

同样，这非常简单。我们想要演示自定义路由行为，因此不会花时间创建复杂的操作和视图。现在，我们已经可以创建 `RouteBase` 的派生类了。



##### 路由传入的 URL

我们创建了一个名为 `LegacyRoute` 的类，并将其放在 `Infrastructure` 文件夹中（这是我们放置那些不属于其他任何地方的辅助类的地方）。该类如列表 14-16 所示。

*列表 14-16\. LegacyRoute 类*

```
using System;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace UrlsAndRoutes.Infrastructure {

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

该类的构造函数接受一个字符串数组，该数组表示此路由类将支持的各个 URL。我们将在稍后注册路由时指定这些 URL。在此列表 14 中值得注意的方法是 `GetRouteData`，路由系统会调用它来检查我们能否处理传入的 URL。

如果我们无法处理该请求，则只需返回 `null`，路由系统将继续处理列表中的下一个路由并重复该过程。如果我们*能够*处理该请求，则需要返回一个 `RouteData` 类的实例，其中包含 `controller` 和 `action` 变量的值，以及我们想要传递给 action 方法的任何其他内容。

创建 `RouteData` 对象时，需要传入我们希望用来处理所生成值的处理程序。我们将使用标准的 `MvcRouteHandler` 类，该类负责为 `controller` 和 `action` 值赋予含义：

```
result = new RouteData(this, new MvcRouteHandler());
```

对于绝大多数 MVC 应用程序来说，这是你需要的类，因为它将路由系统连接到 MVC 应用程序的控制器/action 模型。但你可以实现 `MvcRouteHandler` 的替代品，我们将在本章后面的“创建自定义路由处理程序”部分中向你展示。

在此路由实现中，我们愿意路由任何针对传递给构造函数的 URL 的请求。当我们收到这样的 URL 时，我们会将控制器和 action 方法的硬编码值添加到 `RouteValues` 对象中。我们还将请求的 URL 作为 `legacyURL` 属性传递。请注意，此属性的名称与我们 action 方法的参数名称匹配，从而确保我们在此处生成的值将通过参数传递给 action 方法。

最后一步是注册一个使用我们派生的 `RouteBase` 的新路由。你可以在列表 14-17 中看到如何执行此操作，该列表显示了添加到 `RouteConfig.cs` 文件中的内容。

*列表 14-17\. 注册自定义 RouteBase 实现*

```
...
public static void RegisterRoutes(RouteCollection routes) {

    routes.Add(new LegacyRoute(
            "~/articles/Windows_3.1_Overview.html",
            "~/old/.NET_1.0_Class_Library"));

    routes.MapRoute("MyRoute", "{controller}/{action}");
    routes.MapRoute("MyOtherRoute", "App/{action}", new { controller = "Home" });
}
...
```

我们创建了一个新的 `LegacyRoute` 类实例，并传入我们希望它路由的 URL。然后，我们使用 `Add` 方法将该对象添加到 `RouteCollection` 中。现在，当我们启动应用程序并请求我们定义的旧版 URL 之一时，该请求将由我们的自定义类路由并定向到我们的控制器，如图 14-4 所示。

![图片](img/9781430242369_Fig14-04.jpg)

*图 14-4\. 使用自定义 RouteBase 实现路由请求*

##### 生成传出 URL

为了支持传出 URL 的生成，我们需要在 `LegacyRoute` 类中实现 `GetVirtualPath` 方法。同样，如果我们无法处理该请求，则通过返回 `null` 来通知路由系统。否则，我们返回一个 `VirtualPathData` 类的实例。列表 14-18 展示了此方法的实现。

*列表 14-18\. 实现 GetVirtualPath 方法*

```
...
public override VirtualPathData GetVirtualPath(RequestContext requestContext,
    RouteValueDictionary values) {

    VirtualPathData result = null;

    if (values.ContainsKey("legacyURL") &&
        urls.Contains((string)values["legacyURL"], StringComparer.OrdinalIgnoreCase)) {
        result = new VirtualPathData(this,
            new UrlHelper(requestContext)
                .Content((string)values["legacyURL"]).Substring(1));
    }
    return result;
}
...
```

我们一直在使用匿名类型传递段变量和其他详细信息，但在幕后，路由系统已将它们转换为 `RouteValueDictionary` 对象。列表 14-19 显示了对 `ActionName.cshtml` 的添加，该添加使用我们的自定义路由生成传出 URL。

*列表 14-19\. 通过自定义路由生成传出 URL*

```
@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>ActionName</title>
</head>
<body>
    <div>控制器是: @ViewBag.Controller</div>
    <div>Action 是: @ViewBag.Action</div>
    <div>这是一个 URL:
        @Html.ActionLink("点击我", "GetLegacyURL",
        new { legacyURL = "~/articles/Windows_3.1_Overview.html" })
    </div>
</body>
</html>
```

当此视图被渲染时，`ActionLink` 辅助方法会生成以下 HTML，正如你所期望的那样：

```
<a href="/articles/Windows_3.1_Overview.html">点击我</a>
```

使用 `legacyURL` 属性创建的匿名类型被转换为一个包含同名键的 `RouteValueDictionary` 类。在此示例中，我们决定，如果存在名为 `legacyURL` 的键，并且其值是传递给构造函数的 URL 之一，我们就可以处理出站 URL 的请求。我们可以更具体地检查 `controller` 和 `action` 值，但对于一个简单的示例来说，这已经足够了。

如果匹配成功，我们会创建一个新的 `VirtualPathData` 实例，传入对当前对象的引用和出站 URL。我们使用了 `UrlHelper` 类的 `Content` 方法，将应用程序相对 URL 转换为可以传递给浏览器的 URL。路由系统会在 URL 前面附加一个额外的 `/`，因此我们必须注意从生成的 URL 中移除开头的字符。



#### 创建自定义路由处理器

我们在路由中一直依赖 `MvcRouteHandler`，因为它将路由系统与 MVC 框架连接起来。而且，由于我们的重点是 MVC，这几乎是我们始终需要的。即便如此，路由系统也允许我们通过实现 `IRouteHandler` 接口来定义自己的路由处理器。清单 14-20 展示了我们在示例项目的 `Infrastructure` 文件夹中添加的 `CustomRouteHandler` 类的内容。

*清单 14-20. 实现 IRouteHandler 接口*

```
using System.Web;
using System.Web.Routing;

namespace UrlsAndRoutes.Infrastructure {

    public class CustomRouteHandler : IRouteHandler {
        public IHttpHandler GetHttpHandler(RequestContext requestContext) {
            return new CustomHttpHandler();
        }
    }

    public class CustomHttpHandler : IHttpHandler {
        public bool IsReusable {
            get { return false; }
        }

        public void ProcessRequest(HttpContext context) {
            context.Response.Write("Hello");
        }
    }
}
```

`IRouteHandler` 接口的目的是提供一种生成 `IHttpHandler` 接口实现的方法，该接口负责处理请求。在这些接口的 MVC 实现中，会查找控制器、调用操作方法、渲染视图，并将结果写入响应。我们的实现则简单一些。它只是将单词 `Hello` 写入客户端（不是包含该单词的 HTML 文档，而只是文本）。我们可以在定义路由时，在 `RouteConfig.cs` 文件中注册自定义处理器，如清单 14-21 所示。

*清单 14-21. 在路由中使用自定义路由处理器*

```
...
public static void RegisterRoutes(RouteCollection routes) {

    routes.Add(new Route("SayHello", new CustomRouteHandler()));

    routes.Add(new LegacyRoute(
            "~/articles/Windows_3.1_Overview.html",
            "~/old/.NET_1.0_Class_Library"));

    routes.MapRoute("MyRoute", "{controller}/{action}");
    routes.MapRoute("MyOtherRoute", "App/{action}", new { controller = "Home" });
}
...
```

当我们请求 URL `/SayHello` 时，我们的处理器会被用来处理该请求。图 14-5 显示了结果。

![Image](img/9781430242369_Fig14-05.jpg)

*图 14-5. 使用自定义请求处理器*

实现自定义路由处理意味着要承担通常由系统为你处理的功能，例如控制器和操作方法的解析。但这确实给了你极大的自由度。你可以选择性地利用 MVC 框架的某些部分而忽略其他部分，甚至实现一个全新的架构模式。

### 使用区域

MVC 框架支持将 Web 应用程序组织成*区域*，每个区域代表应用程序的一个功能片段，例如管理、计费、客户支持等。这在大型项目中非常有用，因为将所有控制器、视图和模型放在单一文件夹集合中会变得难以管理。

每个 MVC 区域都有自己的文件夹结构，让你可以将所有内容分开。这使得应用程序的每个功能区域对应的项目元素更加清晰。这有助于多个开发人员在项目上协同工作而不会相互冲突。区域的支持主要依赖于路由系统，这就是我们选择在介绍 URL 和路由的同时介绍此功能的原因。在本节中，我们将向你展示如何在 MVC 项目中设置和使用区域。

#### 创建区域

要向示例 MVC 应用程序添加区域，请右键单击 `解决方案资源管理器` 窗口中的项目项，然后选择 `添加` ![Image](img/U001.jpg) `区域`。Visual Studio 将提示你输入区域名称，如图 14-6 所示。在此例中，我们创建了一个名为 `Admin` 的区域。这是一个非常常见的区域，因为许多 Web 应用程序需要将面向客户的功能和管理功能分开。单击 `添加` 按钮创建区域。

![Image](img/9781430242369_Fig14-06.jpg)

*图 14-6. 向 MVC 应用程序添加区域*

单击 `添加` 后，你将看到项目发生了一些变化。首先，项目包含一个名为 `Areas` 的新顶级文件夹。其中包含一个名为 `Admin` 的文件夹，代表我们刚刚创建的区域。如果我们创建其他区域，这里会创建其他文件夹。

在 `Areas/Admin` 文件夹内，你会看到我们有一个迷你 MVC 项目。其中有名为 `Controllers`、`Models` 和 `Views` 的文件夹。前两个是空的，但 `Views` 文件夹包含一个 `Shared` 文件夹（以及一个配置视图引擎的 `Web.config` 文件，但我们直到第 18 章才会关注视图引擎）。

另一个变化是有一个名为 `AdminAreaRegistration.cs` 的文件，它定义了 `AdminAreaRegistration` 类，如清单 14-22 所示。

*清单 14-22. AdminAreaRegistration 类*

```
using System.Web.Mvc;

namespace UrlsAndRoutes.Areas.Admin {
    public class AdminAreaRegistration : AreaRegistration {
        public override string AreaName {
            get {
                return "Admin";
            }
        }

        public override void RegisterArea(AreaRegistrationContext context) {
            context.MapRoute(
                "Admin_default",
                "Admin/{controller}/{action}/{id}",
                new { action = "Index", id = UrlParameter.Optional }
            );
        }
    }
}
```

这个类中值得关注的部分是 `RegisterArea` 方法。从清单中可以看出，此方法注册了一个 URL 模式为 `Admin/{controller}/{action}/{id}` 的路由。我们可以在此方法中定义其他路由，这些路由将专属于该区域。

![Image](img/square.jpg) **警告** 如果你为路由指定了名称，则必须确保这些名称在整个应用程序中是唯一的，而不仅仅是在其所属区域内。

我们无需采取任何操作来确保此注册方法被调用。它由 `Global.asax` 的 `Application_Start` 方法自动处理，你可以在清单 14-23 中看到。

*清单 14-23. 从 Global.asax 调用区域注册*

```
...
protected void Application_Start() {
    AreaRegistration.RegisterAllAreas();

    WebApiConfig.Register(GlobalConfiguration.Configuration);
    FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
    RouteConfig.RegisterRoutes(RouteTable.Routes);
    BundleConfig.RegisterBundles(BundleTable.Bundles);
}
...
```

调用静态方法 `AreaRegistration.RegisterAllAreas` 会使 MVC 框架遍历应用程序中的所有类，找到那些派生自 `AreaRegistration` 类的类，并对每个类调用 `RegisterArea` 方法。

![Image](img/square.jpg) **警告** 不要更改 `Application_Start` 方法中与路由相关的语句的顺序。如果在调用 `AreaRegistration.RegisterAllAreas` 之前调用 `RegisterRoutes`，那么你的路由将在区域路由之前定义。由于路由是按顺序评估的，这意味着对区域控制器的请求很可能会匹配到错误的路由。



传递给每个区域的`RegisterArea`方法的`AreaRegistrationContext`类公开了一组`MapRoute`方法，区域可以使用这些方法以与主应用程序在`Global.asax`的`RegisterRoutes`方法中相同的方式注册路由。

![Image](img/square.jpg) **注意**：`AreaRegistrationContext`类中的`MapRoute`方法会自动将你注册的路由限制为包含该区域控制器的命名空间。这意味着当你在区域中创建控制器时，必须将其保留在默认命名空间中；否则，路由系统将无法找到它。

#### 填充区域

你可以像在前面的示例中看到的那样，在区域中创建控制器、视图和模型。要创建控制器，请右键单击`Admin`区域中的`Controllers`文件夹，然后从弹出菜单中选择`Add` ![Image](img/U001.jpg) `Controller`。将显示`Add Controller`对话框，允许你输入新控制器类的名称，如图 14-7 所示。

![Image](img/9781430242369_Fig14-07.jpg)

*图 14-7. 向区域添加控制器*

单击`Add`会创建一个空控制器，如清单 14-24 所示。在此示例中，我们将类命名为`HomeController`，以演示应用程序中区域之间的分离。

*清单 14-24. 在 MVC 区域内创建的控制器*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace UrlsAndRoutes.Areas.Admin.Controllers {
    public class HomeController : Controller {

        public ActionResult Index() {
            return View();
        }

    }
}
```

为了完成这个简单的示例，我们可以通过右键单击`Index`操作方法内部并从弹出菜单中选择`Add View`来创建视图。我们接受了视图的默认名称（`Index`）。创建视图时，你会看到它出现在`Areas/Admin/Views/Home`文件夹中。我们创建的视图如清单 14-25 所示。

*清单 14-25. 区域控制器的简单视图*

```
@{
    ViewBag.Title = "Index";
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Index</title>
</head>
<body>
    <div>
        <h2>Admin Area Index</h2>
    </div>
</body>
</html>
```

所有这些的重点在于说明在区域内工作与在 MVC 项目主体部分工作几乎相同。你已经看到创建项目项的工作流程是相同的。我们创建了一个控制器和视图，它们与项目主体部分中的对应项共享名称。如果你启动应用程序并导航到`/Admin/Home/Index`，你将看到我们创建的视图，如图 14-8 所示。

![Image](img/9781430242369_Fig14-08.jpg)

*图 14-8. 渲染区域视图*

#### 解决歧义控制器问题

好吧，我们稍微撒了个谎——区域并不像它们看起来那样完全自包含。如果你导航到`/Home/Index` URL，你将看到图 14-9 中显示的错误。

![Image](img/9781430242369_Fig14-09.jpg)

*图 14-9. 歧义控制器错误*

当注册一个区域时，我们定义的任何路由都被限制在与该区域关联的命名空间中。这就是我们能够请求`/Admin/Home/Index`并获取`WorkingWithAreas.Areas.Admin.Controllers`命名空间中的`HomeController`类的原因。

然而，在`RouteConfig.cs`的`RegisterRoutes`方法中定义的路由没有类似的限制。在清单 14-26 中，作为提醒，我们列出了示例应用程序的当前路由配置。

*清单 14-26. 示例 MVC 应用程序的路由配置*

```
...
public static void RegisterRoutes(RouteCollection routes) {

    routes.Add(new Route("SayHello", new CustomRouteHandler()));

    routes.Add(new LegacyRoute(
            "~/articles/Windows_3.1_Overview.html",
            "~/old/.NET_1.0_Class_Library"));

    routes.MapRoute("MyRoute", "{controller}/{action}");
    routes.MapRoute("MyOtherRoute", "App/{action}", new { controller = "Home" });
}
...
```

名为`MyRoute`的路由将来自浏览器的传入 URL 转换为`Home`控制器的`Index`操作。此时，我们会收到一个错误，因为此路由没有命名空间限制，并且 MVC 框架可以看到两个`HomeController`类。为了解决这个问题，我们需要在所有可能导致冲突的路由中优先考虑主控制器命名空间，如清单 14-27 所示。

*清单 14-27. 解决区域命名空间冲突*

```
...
public static void RegisterRoutes(RouteCollection routes) {

    routes.Add(new Route("SayHello", new CustomRouteHandler()));

    routes.Add(new LegacyRoute(
            "~/articles/Windows_3.1_Overview.html",
            "~/old/.NET_1.0_Class_Library"));

    routes.MapRoute("MyRoute", "{controller}/{action}", null,
        new[] {"UrlsAndRoutes.Controllers"});
    routes.MapRoute("MyOtherRoute", "App/{action}",
new { controller = "Home" }, new[] { "UrlsAndRoutes.Controllers" });
}
...
```

此更改确保主项目中的控制器在解析请求时获得优先权。当然，如果你想优先考虑区域中的控制器，你也可以这样做。

#### 生成指向区域中操作的链接

你不需要采取任何特殊步骤来创建指向用户当前所在同一 MVC 区域中操作的链接。MVC 框架检测到当前请求与特定区域相关，然后出站 URL 生成将仅在该区域定义的路由中找到匹配项。例如，在`Admin`区域的视图中添加以下内容：

`@Html.ActionLink("Click me", "About")`

会生成以下 HTML：

`<a href="/Admin/Home/About">Click me</a>`

要创建指向不同区域或根本没有区域的操作的链接，你必须创建一个名为`area`的变量，并使用它来指定所需区域的名称，如下所示：

`@Html.ActionLink("Click me to go to another area", "Index", new { area = "Support" })`

正是出于这个原因，`area`被保留用作段变量名。此调用生成的 HTML 如下（假设你创建了一个名为`Support`的区域，并且该区域定义了标准路由）：

`<a href="/Support/Home">Click me to go to another area</a>`

如果你想链接到顶级控制器（`/Controllers`文件夹中的控制器）上的操作，则应将区域指定为空字符串，如下所示：

`@Html.ActionLink("Click me to go to another area", "Index", new { area = "" })`

### URL 架构最佳实践

在所有这些之后，你可能想知道从哪里开始设计你自己的 URL 架构。你可以只接受 Visual Studio 为你生成的默认架构，但仔细考虑你的架构会带来一些好处。

近年来，应用程序 URL 的设计越来越受到重视，并且出现了一些重要的设计原则。如果你遵循这些设计模式，你将提高应用程序的可用性、兼容性和搜索引擎排名。



#### 让 URL 简洁且人性化

用户会留意你应用程序中的 URL。如果你不同意，不妨回想一下上次试图给别人发送亚马逊 URL 的经历。以下是这本书的 URL：

`http://www.amazon.com/Pro-ASP-NET-MVC-Professional-Apress/dp/1430242361/ref=la_B001IU0SNK_1_5?ie=UTF8&qid=1349978167&sr=1-5`

通过电子邮件发送这样的 URL 已经够糟糕了，但试着在电话里念出来。最近我们遇到这种情况时，最终只能查 ISBN 号，然后让打电话的人自己去搜索。如果能用像下面这样的 URL 访问这本书，那就太好了：

`http://www.amazon.com/books/pro-aspnet-mvc4-framework`

这种 URL 我们*可以*在电话里念出来，而且看起来不像是在写邮件时不小心在键盘上乱按出来的。

![Image](img/square.jpg) **注意** 需要明确的是，我们对亚马逊怀有最高的敬意，他们销售的我们的书籍比所有其他渠道加起来都多。我们确信亚马逊团队的每一位成员都是极其聪明和优秀的人。他们绝不会因为像批评其 URL 格式这样的小事而停止销售我们的书籍。我们热爱亚马逊。我们崇拜亚马逊。我们只是希望他们能修复一下 URL。

以下是创建友好 URL 的一些简单指南：

*   设计 URL 时应描述其内容，而非应用程序的实现细节。使用 `/Articles/AnnualReport` 而不是 `/Website_v2/CachedContentServer/FromCache/AnnualReport`。
*   优先使用内容标题而非 ID 编号。使用 `/Articles/AnnualReport` 而不是 `/Articles/2392`。如果必须使用 ID 编号（用于区分标题相同的项目，或避免通过标题查找项目所需的额外数据库查询），则同时使用两者（例如 `/Articles/2392/AnnualReport`）。虽然输入时间更长，但对人类来说更有意义，并能提高搜索引擎排名。你的应用程序可以忽略标题，直接显示与该 ID 匹配的项目。
*   不要为 HTML 页面使用文件扩展名（例如 `.aspx` 或 `.mvc`），但可以为特定文件类型（如 `.jpg`、`.pdf` 和 `.zip`）使用扩展名。如果你正确设置了 MIME 类型，Web 浏览器并不关心文件扩展名，但人们仍然期望 PDF 文件以 `.pdf` 结尾。
*   创建层次结构感（例如 `/Products/Menswear/Shirts/Red`），这样访问者可以猜测父类别的 URL。
*   不区分大小写（有人可能想从打印的页面上输入 URL）。ASP.NET 路由系统默认不区分大小写。
*   避免使用符号、代码和字符序列。如果需要单词分隔符，请使用连字符（如 `/my-great-article`）。下划线不友好，URL 编码的空格则显得怪异（`/my+great+article`）或令人反感（`/my%20great%20article`）。
*   不要更改 URL。断开的链接等于失去业务。当你确实需要更改 URL 时，应通过永久（301）重定向尽可能长时间地支持旧的 URL 模式。
*   保持一致性。在整个应用程序中采用统一的 URL 格式。

URL 应该简短、易于输入、可破解（人类可编辑）、持久，并能直观地展示网站结构。可用性专家雅各布·尼尔森在 [`http://www.useit.com/alertbox/990321.html`](http://www.useit.com/alertbox/990321.html) 上对此主题进行了详细阐述。万维网发明者蒂姆·伯纳斯-李也提供了类似建议（参见 [`http://www.w3.org/Provider/Style/URI`](http://www.w3.org/Provider/Style/URI)）。

#### GET 和 POST：选择正确的方法

经验法则是，`GET` 请求应用于所有只读信息检索，而 `POST` 请求应用于任何改变应用程序状态的操作。从标准合规性角度来看，`GET` 请求用于*安全*交互（除了信息检索外没有副作用），而 `POST` 请求用于*不安全*交互（做出决定或更改某些内容）。这些约定由万维网联盟（W3C）制定，详见 [`http://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html`](http://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html)。

`GET` 请求是*可寻址的*——所有信息都包含在 URL 中，因此可以对这些地址进行书签标记和链接。

不要将 `GET` 请求用于改变状态的操作。许多 Web 开发者在 2005 年 Google Web Accelerator 公开发布时，通过惨痛教训学到了这一点。该应用程序会预取每个页面链接的所有内容，这在 HTTP 中是合法的，因为 `GET` 请求应该是安全的。不幸的是，许多 Web 开发者忽略了 HTTP 约定，在应用程序中放置了简单的“删除项目”或“添加到购物车”链接。混乱随之而来。

有一家公司认为其内容管理系统遭到了反复的恶意攻击，因为他们所有的内容不断被删除。后来他们发现，是一个搜索引擎爬虫找到了管理页面的 URL，并爬取了所有删除链接。身份验证或许能保护你免受此影响，但无法保护你免受 Web 加速器的影响。

### 总结

在本章中，我们向你展示了 MVC 框架路由系统的高级特性，演示了如何生成出站链接和 URL，以及如何自定义路由系统。在此过程中，我们引入了区域的概念，并阐述了我们对如何创建有用且有意义的 URL 模式的看法。

在下一章中，我们将转向控制器和动作，它们是 MVC 模型的核心。我们将详细解释它们的工作原理，并向你展示如何使用它们在你的应用程序中获得最佳效果。

## 第 15 章

![Image](img/3squ.jpg)

## 控制器和动作

每个到达应用程序的请求都由一个控制器处理。只要不越界进入模型和视图的职责范围，控制器可以以任何它认为合适的方式处理请求。这意味着我们不会将业务逻辑或数据存储逻辑放入控制器，也不会生成用户界面。

在 ASP.NET MVC 框架中，控制器是包含处理请求所需逻辑的 .NET 类。在第 3 章中，我们解释了控制器的角色是封装你的应用程序逻辑。这意味着控制器负责处理传入请求，对领域模型执行操作，并选择要渲染给用户的视图。

在本章中，我们将向你展示控制器是如何实现的，以及你可以使用控制器接收和生成输出的不同方式。MVC 框架并不限制你只能通过视图生成 HTML，我们将讨论其他可用的选项。我们还将展示动作方法如何使单元测试变得简单，并演示如何测试动作方法可能产生的每种结果。

### 控制器介绍

到目前为止，你几乎在所有章节中都看到了控制器的使用。现在是时候退一步，看看幕后发生了什么。首先，我们需要为示例创建一个项目。

### 准备示例项目

为了准备本章内容，我们使用 `Empty` 模板创建了一个名为 `ControllersAndActions` 的新 MVC 项目。我们选择 `Empty` 模板是因为我们将在本章中逐步创建所需的所有控制器和视图。

![Image](img/square.jpg) **提示** 如果你想跟随本章提供的示例测试，请不要忘记勾选创建单元测试项目的选项。



### 使用 `IController` 创建控制器

在 MVC 框架中，控制器类必须实现 `System.Web.Mvc` 命名空间下的 `IController` 接口，如清单 15-1 所示。

*清单 15-1\. `System.Web.Mvc.IController` 接口*

```
public interface IController {
    void Execute(RequestContext requestContext);
}
```

这是一个非常简单的接口。当请求指向控制器类时，会调用其唯一的方法 `Execute`。MVC 框架通过读取路由数据生成的 `controller` 属性值，来确定请求指向的是哪个控制器类。

你可以选择通过实现 `IController` 来创建控制器类，但这是一个相当底层的接口，你需要做大量工作才能完成任何有用的功能。清单 15-2 展示了一个名为 `BasicController` 的简单控制器，用于演示。

*清单 15-2\. `BasicController` 类*

```
using System.Web.Mvc;
using System.Web.Routing;

namespace ControllersAndActions.Controllers {

    public class BasicController : IController {

        public void Execute(RequestContext requestContext) {

            string controller = (string)requestContext.RouteData.Values["controller"];
            string action = (string)requestContext.RouteData.Values["action"];

            requestContext.HttpContext.Response.Write(
                string.Format("Controller: {0}, Action: {1}", controller, action));
        }
    }
}
```

为了创建这个类，我们在示例项目中右键点击 `Controllers` 文件夹，然后选择 `添加` ![Image](img/U001.jpg) `新建类`。接着，我们为控制器命名为 `BasicController`，并输入你在清单 15-2 中看到的代码。

在我们的 `Execute` 方法中，我们从与请求关联的 `RouteData` 对象中读取 `controller` 和 `action` 变量的值，并将它们写入结果。如果你运行应用程序并导航到 `/Basic/Index`，就可以看到我们的控制器生成的输出，如图 15-1 所示。

![Image](img/9781430242369_Fig15-01.jpg)

*图 15-1\. 由 `BasicController` 类生成的结果*

实现 `IController` 接口可以让你创建一个被 MVC 框架识别为控制器并发送请求的类，但要编写复杂的应用程序会相当困难。MVC 框架并未规定控制器如何处理请求，这意味着你可以采用任何你想要的方式。

![Image](img/square.jpg) **提示** 请注意，MVC 框架并未对我们的基本控制器强加任何视图引擎。如何生成响应由控制器自行决定，MVC 框架不会对将要使用的技术做任何假设。

### 通过派生自 `Controller` 类创建控制器

MVC 框架具有无限的可定制性和可扩展性。你可以实现 `IController` 接口来创建任何你需要的请求处理和结果生成方式。不喜欢操作方法？不关心渲染视图？那么你可以自行处理，编写一种更好、更快、更优雅的请求处理方式。或者，你也可以基于 MVC 框架团队提供的功能进行构建，这可以通过让你的控制器派生自 `System.Web.Mvc.Controller` 类来实现。

`System.Web.Mvc.Controller` 类提供了大多数 MVC 开发者所熟悉的请求处理支持。这正是我们在前几章的所有示例中一直使用的类。

`Controller` 类提供了三个关键特性：

> *   *操作方法*：控制器的行为被划分为多个方法（而不是只有一个单一的 `Execute()` 方法）。每个操作方法暴露在不同的 URL 上，并通过从传入请求中提取的参数进行调用。
> *   *操作结果*：你可以返回一个描述操作结果的对象（例如，渲染视图，或重定向到不同的 URL 或操作方法），然后该结果会代表你执行。*指定结果*与*执行结果*的分离简化了单元测试。
> *   *筛选器*：你可以将可重用的行为（例如，你在第 11 章中看到的身份验证）封装为筛选器，然后通过在源代码中添加 `[Attribute]` 将每个行为标记到一个或多个控制器或操作方法上。

除非你有*非常*特殊的需求，否则创建控制器的最佳方式是派生自 `Controller` 类，而且正如你所期望的，当 Visual Studio 响应 `添加` ![Image](img/U001.jpg) `控制器` 菜单项创建新类时，它正是这样做的。清单 15-3 展示了一个以这种方式创建的简单控制器。我们将这个类命名为 `DerivedController`。

*清单 15-3\. 一个派生自 `System.Web.Mvc.Controller` 类的简单控制器*

```
using System.Web.Mvc;

namespace ControllersAndActions.Controllers {

    public class DerivedController : Controller {

        public ActionResult Index() {
            ViewBag.Message = "Hello from the DerivedController Index method";
            return View("MyView");
        }
    }
}
```

基类 `Controller` 实现了 `Execute` 方法，并负责调用其名称与路由数据中的 `action` 值相匹配的操作方法。

`Controller` 类也是我们与 Razor 视图系统的连接点。在清单中，我们返回了 `View` 方法的结果，并将要渲染给客户端的视图名称作为参数传入。清单 15-4 展示了这个视图，它名为 `MyView.cshtml`，位于项目中的 `Views/Derived` 文件夹中。

*清单 15-4\. `MyView.cshtml` 文件*

```
@{
    ViewBag.Title = "MyView";
}

<h2>MyView</h2>

Message: @ViewBag.Message
```

如果你启动应用程序并导航到 `/Derived/Index`，我们定义的操作方法将被执行，并且我们指定的视图将被渲染，如图 15-2 所示。

![Image](img/9781430242369_Fig15-02.jpg)

*图 15-2\. 由 `DerivedController` 类生成的结果*

作为 `Controller` 类的派生类，我们的任务是实现操作方法，获取处理请求所需的任何输入，并生成适当的响应。我们实现这一目标的多种方式将在本章的其余部分进行介绍。

### 接收输入

控制器经常需要访问传入的数据，例如查询字符串值、表单值以及路由系统从传入 URL 中解析出的参数。访问这些数据主要有三种方式：

> *   从一组*上下文对象*中提取数据。
> *   将数据作为*参数*传递给操作方法。
> *   显式调用框架的*模型绑定*功能。

在这里，我们将探讨为操作方法获取输入的方法，重点介绍使用上下文对象和操作方法参数。在第 22 章中，我们将深入介绍模型绑定。



#### 从上下文对象获取数据

获取数据最直接的方式是自己动手获取。当你通过继承 `Controller` 基类创建控制器时，你可以访问一组便捷属性来获取请求的相关信息。这些属性包括 `Request`、`Response`、`RouteData`、`HttpContext` 和 `Server`。每个属性都提供请求不同方面的信息。我们将这些属性称为*便捷属性*，因为它们各自从请求的 `ControllerContext` 实例（可通过 `Controller.ControllerContext` 属性访问）中检索不同类型的数据。我们在表 15-1 中描述了一些最常用的上下文对象。

![图片](img/tab_15_1.jpg)

操作方法可以使用这些上下文对象中的任何一个来获取请求信息，如清单 15-5 以一个假设的操作方法形式所示。

*清单 15-5\. 使用上下文对象获取请求信息的操作方法*

```
...
public ActionResult RenameProduct() {
    // 从上下文对象访问各种属性
    string userName = User.Identity.Name;
    string serverName = Server.MachineName;
    string clientIP = Request.UserHostAddress;
    DateTime dateStamp = HttpContext.Timestamp;
    AuditRequest(userName, serverName, clientIP, dateStamp, "Renaming product");

    // 从 Request.Form 检索发布的数据
    string oldProductName = Request.Form["OldName"];
    string newProductName = Request.Form["NewName"];
    bool result = AttemptProductRename(oldProductName, newProductName);

    ViewData["RenameResult"] = result;
    return View("ProductRenamed");
}
...
```

你可以使用 IntelliSense（在操作方法中，键入 `this.` 并浏览弹出窗口）以及 Microsoft Developer Network（查找 `System.Web.Mvc.Controller` 及其基类，或 `System.Web.Mvc.ControllerContext`）来探索大量可用的请求上下文信息。

#### 使用操作方法参数

正如你在前几章中所见，操作方法可以接受参数。这是一种比手动从上下文对象中提取数据更简洁的接收传入数据的方式，并且它使你的操作方法更易于阅读。例如，假设我们有一个像这样使用上下文对象的操作方法：

```
...
public ActionResult ShowWeatherForecast() {
    string city = (string)RouteData.Values["city"];
    DateTime forDate = DateTime.Parse(Request.Form["forDate"]);
    // ... 在此实现天气预报 ...
    return View();
}
...
```

我们可以将其重写为使用参数，如下所示：

```
...
public ActionResult ShowWeatherForecast(string city, DateTime forDate) {
    // ... 在此实现天气预报 ...
    return View();
}
...
```

这不仅更易于阅读，而且还有助于单元测试——我们可以在无需模拟控制器类的便捷属性的情况下测试操作方法。

为了完整性，值得注意的一点是，操作方法不允许有 `out` 或 `ref` 参数。如果它们有这些参数，那将毫无意义，并且 ASP.NET MVC 如果看到这样的参数，就会直接抛出异常。

MVC 框架会通过代表我们检查上下文对象来为我们的参数提供值，这些上下文对象包括 `Request.QueryString`、`Request.Form` 和 `RouteData.Values`。我们的参数名称不区分大小写，因此名为 `city` 的操作方法参数可以由 `Request.Form["City"]` 中的值填充。

##### 理解参数对象是如何实例化的

基类 `Controller` 使用称为*值提供程序*和*模型绑定器*的 MVC 框架组件来获取操作方法参数的值。

值提供程序表示可用于控制器的数据项集合。有内置的值提供程序可以从 `Request.Form`、`Request.QueryString`、`Request.Files` 和 `RouteData.Values` 中获取数据项。然后，这些值被传递给模型绑定器，模型绑定器尝试将它们映射到你的操作方法所需的参数类型。

默认的模型绑定器可以创建和填充任何 .NET 类型的对象，包括集合和特定于项目的自定义类型。你在第 10 章中看到了一个这样的例子，当时来自管理员的表单发布以单个 `Product` 对象的形式呈现给我们的操作方法，尽管各个值分散在 HTML 表单的元素中。我们将在第 22 章中深入介绍值提供程序和模型绑定器。

##### 理解可选参数和必需参数

如果 MVC 框架找不到引用类型参数（例如 `string` 或 `object`）的值，操作方法仍会被调用，但该参数将使用 `null` 值。如果找不到值类型参数（例如 `int` 或 `double`）的值，则会抛出异常，并且操作方法将*不会*被调用。以下是另一种思考方式：

> *   值类型参数是必需的。要使它们成为可选的，要么指定一个默认值（请参阅下一节），要么将参数类型更改为可为 null 的类型（例如 `int?` 或 `DateTime?`），这样如果没有可用值，MVC 框架就可以传递 `null`。
> *   引用类型参数是可选的。要使它们成为必需的（以确保传递非 `null` 值），请在操作方法顶部添加一些代码来拒绝 `null` 值。例如，如果值等于 `null`，则抛出 `ArgumentNullException`。

##### 指定默认参数值

如果你想处理不包含操作方法参数值的请求，但又不想在代码中检查 `null` 值或让异常被抛出，你可以改用 C# 可选参数功能。清单 15-6 提供了一个演示。

*清单 15-6\. 在操作方法中使用 C# 可选参数功能*

```
...
public ActionResult Search(string query= "all", int page = 1) {
    // ...处理请求...
    return View();
}
...
```

我们通过在定义参数时赋值来将它们标记为可选的。在清单中，我们为 `query` 和 `page` 参数提供了默认值。MVC 框架会尝试从请求中获取这些参数的值，但如果没有可用值，则会使用我们指定的默认值。

对于 `string` 参数 `query`，这意味着我们不需要检查 `null` 值。如果我们正在处理的请求没有指定查询，那么我们的操作方法将以字符串 `all` 被调用。对于 `int` 参数，我们无需担心在没有 `page` 值时请求会导致错误。我们的方法将以默认值 `1` 被调用。

可选参数可用于*字面量类型*，即那些无需使用 `new` 关键字即可定义的类型，包括 `string`、`int` 和 `double`。

![图片](img/square.jpg) **注意** 如果请求*确实*包含某个参数的值，但该值无法转换为正确的类型（例如，如果用户为 `int` 参数提供了一个非数字字符串），那么框架将传递该参数类型的默认值（例如，对于 `int` 参数为 0），并将尝试的值注册为名为 `ModelState` 的特殊上下文对象中的验证错误。除非你在 `ModelState` 中检查验证错误，否则你可能会遇到奇怪的情况，即用户在表单中输入了错误数据，但请求却像用户未输入任何数据或输入了默认值一样被处理。有关验证和 `ModelState` 的详细信息，请参阅第 23 章，这些可用于避免此类问题。



### 生成输出

控制器处理完请求后，通常需要生成一个响应。当我们通过直接实现 `IController` 接口来创建裸机控制器时，我们需要负责处理请求的每一个方面，包括生成发送给客户端的响应。例如，如果我们想发送一个 HTML 响应，那么我们必须创建并组装 HTML 数据，然后使用 `Response.Write` 方法将其发送给客户端。同样，如果我们想将用户的浏览器重定向到另一个 URL，我们需要调用 `Response.Redirect` 方法并直接传递我们感兴趣的 URL。这两种方法都展示在清单 15-7 中，该清单展示了 `BasicController` 类的增强功能。

*清单 15-7. 在 IController 实现中生成结果*

```
using System.Web.Mvc;
using System.Web.Routing;

namespace ControllersAndActions.Controllers {

    public class BasicController : IController {

        public void Execute(RequestContext requestContext) {

            string controller = (string)requestContext.RouteData.Values["controller"];
            string action = (string)requestContext.RouteData.Values["action"];

            if (action.ToLower() == "redirect") {
                requestContext.HttpContext.Response.Redirect("/Derived/Index");
            } else {
                requestContext.HttpContext.Response.Write(
                    string.Format("Controller: {0}, Action: {1}",
                    controller, action));
            }
        }
    }
}
```

当你从 `Controller` 类派生控制器时，也可以使用相同的方法。在 `Execute` 方法中读取 `requestContext.HttpContext.Response` 属性时返回的 `HttpResponseBase` 类，可以通过 `Controller.Response` 属性获得，如清单 15-8 所示，该清单展示了 `DerivedController` 类的增强功能。

*清单 15-8. 使用 Response 属性生成输出*

```
using System.Web.Mvc;

namespace ControllersAndActions.Controllers {

    public class DerivedController : Controller {

        public ActionResult Index() {
            ViewBag.Message = "Hello from the DerivedController Index method";
            return View("MyView");
        }

        public void ProduceOutput() {
            if (Server.MachineName == "TINY") {
                Response.Redirect("/Basic/Index");
            } else {
                Response.Write("Controller: Derived, Action: ProduceOutput");
            }
        }
    }
}
```

`ProduceOutput` 方法使用 `Server.MachineName` 属性的值来决定向客户端发送什么响应。（TINY 是我们一台开发机器的名称）。

这种方法虽然可行，但存在一些问题：

- 控制器类必须包含 HTML 或 URL 结构的细节，这使得类更难阅读和维护。
- 很难对直接生成响应到输出的控制器进行单元测试。你需要创建 `Response` 对象的模拟实现，然后能够处理从控制器接收到的输出，以确定输出代表什么。例如，这可能意味着解析 HTML 以查找关键字，这是一个冗长且痛苦的过程。
- 以这种方式处理每个响应的细节既繁琐又容易出错。一些程序员会喜欢构建原始控制器所带来的绝对控制权，但普通人很快就会感到沮丧。

幸运的是，MVC 框架有一个很好的特性可以解决所有这些问题，称为*操作结果*。以下部分将介绍操作结果的概念，并向你展示使用它从控制器生成响应的不同方式。

### 理解操作结果

MVC 框架使用操作结果将*陈述我们的意图*与*执行我们的意图*分离开来。它的工作方式非常简单。

我们不再直接使用 `Response` 对象，而是返回一个从 `ActionResult` 类派生的对象，该对象描述了我们希望控制器响应是什么，例如渲染视图或重定向到另一个 URL 或操作方法。

![图片](img/square.jpg) **注意** 操作结果系统是*命令模式*的一个示例。这种模式描述了存储和传递描述要执行操作的对象的情况。有关更多详细信息，请参阅 [`http://en.wikipedia.org/wiki/Command_pattern`](http://en.wikipedia.org/wiki/Command_pattern)。

当 MVC 框架从操作方法接收到 `ActionResult` 对象时，它会调用该对象定义的 `ExecuteResult` 方法。然后，操作结果实现会为你处理 `Response` 对象，生成与你的意图相对应的输出。一个简单的例子是清单 15-9 中所示的 `CustomRedirectResult` 类，我们在示例项目中创建的一个新的 `Infrastructure` 文件夹中定义了它。

*清单 15-9. CustomRedirectResult 类*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace ControllersAndActions.Infrastructure {
    public class CustomRedirectResult : ActionResult {

        public string Url { get; set; }

        public override void ExecuteResult(ControllerContext context) {
            string fullUrl = UrlHelper.GenerateContentUrl(Url, context.HttpContext);
            context.HttpContext.Response.Redirect(fullUrl);
        }
    }
}
```

我们基于 `System.Web.Mvc.RedirectResult` 类的工作方式创建了这个类——MVC 框架是开源的，其好处之一就是你可以了解幕后发生的事情。我们的 `CustomRedirectResult` 类比 MVC 的等效类简单得多，但足以满足本章的目的。

当我们创建 `RedirectResult` 类的实例时，我们传入希望将用户重定向到的 URL。`ExecuteResult` 方法将在我们的操作方法完成后由 MVC 框架执行，它通过框架提供的 `ControllerContext` 对象获取查询的 `Response` 对象，并调用 `RedirectPermanent` 或 `Redirect` 方法，这正是我们在清单 15-8 中手动执行的操作。

你可以在清单 15-10 中看到我们如何使用 `CustomRedirectResult` 类，该清单展示了我们如何更改 `Derived` 控制器。

*清单 15-10. 在 Derived 控制器中使用 CustomRedirectResult 类*

```
using ControllersAndActions.Infrastructure;
using System.Web.Mvc;

namespace ControllersAndActions.Controllers {

    public class DerivedController : Controller {

        public ActionResult Index() {
            ViewBag.Message = "Hello from the DerivedController Index method";
            return View("MyView");
        }

        public ActionResult ProduceOutput() {
            if (Server.MachineName == "TINY") {
                return new CustomRedirectResult { Url = "/Basic/Index" };
            } else {
                Response.Write("Controller: Derived, Action: ProduceOutput");
                return null;
            }
        }
    }
}
```

请注意，我们必须将操作方法的结果类型更改为返回 `ActionResult`。如果我们不希望 MVC 框架在操作方法执行后执行任何操作，则返回 `null`，这就是我们在不返回 `CustomRedirectResult` 实例时所做的事情。

**对控制器和操作进行单元测试**

MVC 框架的许多部分都设计为便于单元测试，对于操作和控制器尤其如此。这种支持有几个原因：



> 你可以在 Web 服务器外部测试操作和控制器。上下文对象通过其基类（如`HttpRequestBase`）进行访问，这些基类易于模拟。

> 你无需解析任何 HTML 即可测试操作方法的结果。你可以检查返回的`ActionResult`对象，以确保收到了预期的结果。

> 你无需模拟客户端请求。MVC 框架模型绑定系统允许你编写将输入作为方法参数接收的操作方法。要测试操作方法，你只需直接调用该方法并提供你感兴趣的参数值。

在本章中，我们将向你展示如何为不同类型的操作结果创建单元测试。

不要忘记，单元测试并非全部。应用程序中的复杂行为是在操作方法按顺序调用时产生的。单元测试最好与其他测试方法结合使用。

现在你已经了解了自定义操作结果的工作原理，我们可以切换到 MVC 框架提供的结果，它具有更多功能，并且已经过 Microsoft 的全面测试。清单 15-11 展示了我们是如何进行更改的。

*清单 15-11. 使用内置的 RedirectResult 对象*

```
...
public ActionResult ProduceOutput() {
    return new RedirectResult("/Basic/Index");
}
...
```

我们从操作方法中移除了条件语句，这意味着如果你启动应用程序并导航到`/Derived/ProduceOutput`方法，你的浏览器将被重定向到`/Basic/Index` URL。

为了使操作方法代码更简洁，`Controller`类包含用于生成不同类型`ActionResult`对象的便捷方法。因此，作为一个例子，我们可以通过返回`Redirect`方法的结果来实现清单 15-11 中的效果，如清单 15-12 所示。

*清单 15-12. 使用控制器便捷方法创建操作结果*

```
...
public ActionResult ProduceOutput() {
    return Redirect("/Basic/Index");
}
...
```

操作结果系统中没有什么特别复杂的东西，但它有助于你最终得到更简单、更清晰和更一致的代码，这些代码更易于阅读和进行单元测试。

例如，在重定向的情况下，你可以简单地检查操作方法是否返回了`RedirectResult`的实例，并且`Url`属性是否包含你期望的目标。

MVC 框架包含许多内置的操作结果类型，如表 15-2 所示。所有这些类型都派生自`ActionResult`，并且其中许多在`Controller`类中都有便捷的辅助方法。在接下来的章节中，我们将向你展示如何使用这些结果类型。

![Image](img/tab_15_2.jpg)
![Image](img/tab_15_2a.jpg)

#### 通过呈现视图返回 HTML

来自操作方法最常见的响应是生成 HTML 并将其发送到浏览器。使用操作结果系统时，你可以通过创建`ViewResult`类的实例来指定要呈现的视图以生成 HTML，如清单 15-13 所示。

*清单 15-13. 使用 ViewResult 指定要呈现的视图*

```
using System.Web.Mvc;

namespace ControllersAndActions.Controllers {

    public class ExampleController : Controller {

        public ViewResult Index() {
            return View("Homepage");
        }
    }
}
```

在此清单中，我们使用`View`辅助方法创建了`ViewResult`类的实例，然后将其作为操作方法的结果返回。

![Image](img/square.jpg) **注意** 请注意，清单中操作方法的返回类型是`ViewResult`。如果我们指定了更通用的`ActionResult`类型，该方法同样可以编译并正常工作。实际上，一些 MVC 程序员会将每个操作方法的返回类型都定义为`ActionResult`，即使他们知道它总是会返回一个更具体的类型。在接下来的示例中，我们特别谨慎地遵循了这一做法，以明确说明如何使用每种结果类型，但在实际项目中，我们倾向于更宽松一些。

你使用`View`方法的参数来指定要呈现的视图。在此示例中，我们指定了`Homepage`视图。

![Image](img/square.jpg) **注意** 我们本可以显式地创建`ViewResult`对象（使用`return new ViewResult { ViewName = "Homepage" };`）。这是一种完全可以接受的方法，但我们更喜欢使用`Controller`类定义的便捷辅助方法。

当 MVC 框架调用`ViewResult`对象的`ExecuteResult`方法时，将开始搜索你指定的视图。如果你在项目中使用区域，则框架将在以下位置查找：

> *   `/Areas/`*`<AreaName>`*`/Views/`*`<ControllerName>`*`/`*`<ViewName>`*`.aspx`
> *   `/Areas/`*`<AreaName>`*`/Views/`*`<ControllerName>`*`/`*`<ViewName>`*`.ascx`
> *   `/Areas/`*`<AreaName>`*`/Views/Shared/`*`<ViewName>`*`.aspx`
> *   `/Areas/`*`<AreaName>`*`/Views/Shared/`*`<ViewName>`*`.ascx`
> *   `/Areas/`*`<AreaName>`*`/Views/`*`<ControllerName>`*`/`*`<ViewName>`*`.cshtml`
> *   `/Areas/`*`<AreaName>`*`/Views/`*`<ControllerName>`*`/`*`<ViewName>`*`.vbhtml`
> *   `/Areas/`*`<AreaName>`*`/Views/Shared/`*`<ViewName>`*`.cshtml`
> *   `/Areas/`*`<AreaName>`*`/Views/Shared/`*`<ViewName>`*`.vbhtml`

从列表中可以看出，框架会查找为旧版 ASPX 视图引擎（`.aspx`和`.ascx`文件扩展名）创建的视图，即使我们在创建项目时指定了 Razor。框架还会查找 C# 和 Visual Basic .NET Razor 模板（`.cshtml`文件是 C# 的，`.vbhtml`是 Visual Basic 的；这些文件中的 Razor 语法相同，但代码片段，顾名思义，使用不同的语言）。MVC 框架会依次检查这些文件是否存在。一旦找到匹配项，它就会使用该视图来呈现操作方法的结果。

如果你没有使用区域，或者你使用了区域但未找到前面列表中的任何文件，则框架将继续搜索，使用以下位置：

> *   `/Views/`*`<ControllerName>`*`/`*`<ViewName>`*`.aspx`
> *   `/Views/`*`<ControllerName>`*`/`*`<ViewName>`*`.ascx`
> *   `/Views/Shared/`*`<ViewName>`*`.aspx`
> *   `/Views/Shared/`*`<ViewName>`*`.ascx`
> *   `/Views/`*`<ControllerName>`*`/`*`<ViewName>`*`.cshtml`
> *   `/Views/`*`<ControllerName>`*`/`*`<ViewName>`*`.vbhtml`
> *   `/Views/Shared/`*`<ViewName>`*`.cshtml`
> *   `/Views/Shared/`*`<ViewName>`*`.vbhtml`



一旦 MVC 框架测试某个位置并找到文件，搜索就会停止，并使用找到的视图来渲染对客户端的响应。

在我们的示例应用程序中，我们没有使用区域，因此框架首先查找的位置将是 `/Views/Example/Index.aspx`。请注意，类名中的 `Controller` 部分被省略了，因此在 `ExampleController` 中创建 `ViewResult` 会导致搜索名为 `Example` 的目录。

##### 单元测试：渲染视图

要测试操作方法渲染的视图，你可以检查它返回的 `ViewResult` 对象。这并不完全等同于实际渲染过程——毕竟，你没有跟踪整个过程来检查最终生成的 HTML——但只要你对 MVC 框架的视图系统能正常工作有合理的信心，这就足够接近了。我们在 Visual Studio 解决方案中添加了一个新的 `Unit Test` 项目，并添加了一个名为 `ActionTests.cs` 的 `Unit Test` 文件来包含我们的测试方法。

需要测试的第一种情况是当操作方法选择特定视图时，如下所示：

```
public ViewResult Index() {
    return View("Homepage");
}
```

你可以通过读取 `ViewResult` 对象的 `ViewName` 属性来确定选择了哪个视图，如下面的测试方法所示。

```
using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using ControllersAndActions.Controllers;
using System.Web.Mvc;

namespace ControllersAndActions.Tests {
    [TestClass]
    public class ActionTests {

        [TestMethod]
        public void ViewSelectionTest() {

            // 安排 - 创建控制器
            ExampleController target = new ExampleController();

            // 操作 - 调用操作方法
            ViewResult result = target.Index();

            // 断言 - 检查结果
            Assert.AreEqual("Homepage", result.ViewName);
        }
    }
}
```

当你测试选择默认视图的操作方法时，会出现一个细微的变化，如下所示：

```
public ViewResult Index() {
    return View();
}
```

在这种情况下，你需要接受视图名称的空字符串 (`""`)，如下所示：

```
...
Assert.AreEqual("", result.ViewName);
...
```

MVC 框架搜索视图的目录顺序是约定优于配置的另一个例子。你无需向框架注册视图文件。只需将它们放在一组已知位置之一，框架就会找到它们。我们可以通过省略调用 `View` 方法时要渲染的视图名称来进一步推进这一约定，如清单 15-14 所示。

*清单 15-14\. 创建 ViewResult 而不指定视图*

```
using System.Web.Mvc;
using System;

namespace ControllersAndActions.Controllers {

    public class ExampleController : Controller {

        public ViewResult Index() {
            return View();
        }
    }
}
```

当我们这样做时，MVC 框架会假定我们想要渲染一个与操作方法同名的视图。这意味着对清单 15-14 中 `View` 方法的调用会启动对名为 `Index` 的视图的搜索。

![Image](img/square.jpg) **注意** 其效果是搜索与操作方法同名的视图，但视图的名称实际上是由 `RouteData.Values["action"]` 值决定的，我们在第 13 章和第 14 章中将其作为路由系统的一部分进行了解释。

`View` 方法有多个重载版本。它们对应于设置所创建的 `ViewResult` 对象的不同属性。例如，你可以通过显式命名替代布局来覆盖视图使用的布局，如下所示：

```
...
public ViewResult Index() {
    return View("Index", "_AlternateLayoutPage");
}
...
```

##### 通过路径指定视图

命名约定方法既方便又简单，但它确实限制了你能够渲染的视图。如果你想渲染一个特定的视图，可以通过提供显式路径并跳过搜索阶段来实现。以下是一个示例：

```
using System.Web.Mvc;

namespace ControllersAndActions.Controllers {

    public class ExampleController : Controller {

        public ViewResult Index() {
            return View("~/Views/Other/Index.cshtml");
        }
    }
}
```

当你像这样指定视图时，路径必须以 `/` 或 `~/` 开头，并且包含文件扩展名（例如，对于包含 C# 代码的 Razor 视图，扩展名为 `.cshtml`）。

如果你发现自己正在使用此功能，我们建议你花点时间问问自己到底想实现什么。如果你试图渲染属于另一个控制器的视图，那么最好将用户重定向到该控制器中的操作方法（有关示例，请参见本章后面的“重定向到操作方法”部分）。如果你试图绕过命名方案，因为它不适合你组织项目的方式，请参阅第 18 章，其中解释了如何实现自定义搜索顺序。

### 将数据从操作方法传递到视图

我们经常需要将数据从操作方法传递到视图。MVC 框架提供了多种不同的方式来实现这一点，我们将在以下各节中描述。在这些章节中，我们会涉及视图的主题，我们将在第 18 章中深入介绍。在本章中，我们将只讨论足够的视图功能来演示我们感兴趣的控制器特性。



#### 提供视图模型对象

你可以通过将对象作为参数传递给 `View` 方法来将其发送到视图，如清单 15-15 所示。

*清单 15-15. 指定视图模型对象*

```
...
public ViewResult Index() {
    DateTime date = DateTime.Now;
    return View(date);
}
...
```

我们传递了一个 `DateTime` 对象作为视图模型。我们可以使用 Razor 的 `Model` 关键字在视图中访问该对象，如清单 15-16 所示。

*清单 15-16. 在 Razor 视图中访问视图模型*

```
@{
    ViewBag.Title = "Index";
}

<h2>Index</h2>

The day is: @(((DateTime)Model).DayOfWeek)
```

清单 15-16 中显示的视图被称为*无类型*或*弱类型*视图。该视图对视图模型对象一无所知，并将其视为 `object` 的一个实例。要获取 `DayOfWeek` 属性的值，我们需要将对象强制转换为 `DateTime` 的实例。这种方法可行，但会导致视图混乱。我们可以通过创建强类型视图来改善这一点，在强类型视图中，我们告知视图模型对象的类型，如清单 15-17 所示。

*清单 15-17. 强类型视图*

```
@model DateTime
@{
    ViewBag.Title = "Index";
}

<h2>Index</h2>

The day is: @Model.DayOfWeek
```

我们使用 Razor 的 `model` 关键字指定视图模型类型。请注意，在指定模型类型时我们使用小写的 `m`，而在读取值时使用大写的 `M`。这不仅有助于整理视图，而且 Visual Studio 还为强类型视图提供 IntelliSense 支持，如图 15-3 所示。

![Image](img/9781430242369_Fig15-03.jpg)

*图 15-3. 强类型视图的 IntelliSense 支持*

**单元测试：视图模型对象**

你可以通过 `ViewResult.ViewData.Model` 属性访问从操作方法传递到视图的视图模型对象。以下是一个简单的操作方法：

```
public ViewResult Index() {
    return View((object)"Hello, World");
}
```

此操作方法将一个 `string` 作为视图模型对象传递。我们将其强制转换为 `object`，以便编译器不会认为我们想要使用指定视图名称的 `View` 重载。我们可以通过 `ViewData.Model` 属性访问视图模型对象，如下面的测试方法所示：

```
...
[TestMethod]
public void ViewSelectionTest() {

    // 安排 - 创建控制器
    ExampleController target = new ExampleController();

    // 操作 - 调用操作方法
    ViewResult result = target.Index();

    // 断言 - 检查结果
    Assert.AreEqual("Hello, World", result.ViewData.Model);
}
...
```

#### 使用 View Bag 传递数据

我们在第 2 章中介绍了 View Bag 功能。此功能允许你在动态对象上定义任意属性，并在视图中访问它们。动态对象通过 `Controller.ViewBag` 属性访问，如清单 15-18 所示。

*清单 15-18. 使用 View Bag 功能*

```
using System;
using System.Web.Mvc;

namespace ControllersAndActions.Controllers {

    public class ExampleController : Controller {

        public ViewResult Index() {

            ViewBag.Message = "Hello";
            ViewBag.Date = DateTime.Now;

            return View();
        }
    }
}
```

在清单中，我们通过简单地赋值来定义名为 `Message` 和 `Date` 的属性。在此之前，这些属性并不存在，我们也没有做任何创建它们的准备。要在视图中读取数据，我们只需获取在操作方法中设置的相同属性，如清单 15-19 所示。

*清单 15-19. 从 ViewBag 读取数据*

```
@{
    ViewBag.Title = "Index";
}

<h2>Index</h2>

The day is: @ViewBag.Date.DayOfWeek
<p />
The message is: @ViewBag.Message
```

与使用视图模型对象相比，`ViewBag` 的一个优势在于可以轻松地向视图发送多个对象。如果我们仅限于使用视图模型，那么为了达到与清单 15-18 和 15-19 相同的效果，就需要创建一个包含 `string` 和 `DateTime` 成员的新类型。

在使用动态对象时，你可以在视图中输入任意的方法和属性调用序列，如下所示：

```
The day is: @ViewBag.Date.DayOfWeek.Blah.Blah.Blah
```

Visual Studio 无法为任何动态对象（包括 `ViewBag`）提供 IntelliSense 支持，并且像这样的错误直到视图被渲染时才会暴露出来。

![Image](img/square.jpg) **提示** 我们喜欢 `ViewBag` 的灵活性，但我们倾向于坚持使用强类型视图。这并不妨碍我们在同一个视图中同时使用视图模型和 View Bag 功能。两者可以并行工作，互不干扰。

**单元测试：VIEWBAG**

你可以通过 `ViewResult.ViewBag` 属性读取 `ViewBag` 中的值。以下测试方法针对的是清单 15-18 中的操作方法：

```
...
[TestMethod]
public void ViewSelectionTest() {

    // 安排 - 创建控制器
    ExampleController target = new ExampleController();

    // 操作 - 调用操作方法
    ActionResult result = target.Index();

    // 断言 - 检查结果
    Assert.AreEqual("Hello", result.ViewBag.Message);
}
...
```

### 执行重定向

操作方法的一个常见结果不是直接产生任何输出，而是将用户的浏览器重定向到另一个 URL。大多数情况下，这个 URL 是应用程序中生成你想要用户看到的输出的另一个操作方法。

**POST/重定向/GET 模式**

重定向最常用于处理 HTTP `POST` 请求的操作方法中。正如我们在上一章中提到的，当你想要更改应用程序的状态时，会使用 `POST` 请求。如果在处理请求后直接返回 HTML，你可能会面临用户点击浏览器的重新加载按钮并再次提交表单的风险，从而导致意外和不良的结果。

为了避免这个问题，你可以遵循称为 Post/Redirect/Get 的模式。在此模式中，你接收一个 `POST` 请求，处理它，然后重定向浏览器，以便浏览器对另一个 URL 发出 `GET` 请求。`GET` 请求不应修改应用程序的状态，因此任何无意中重新提交此请求都不会引起问题。

当你执行重定向时，会向浏览器发送以下两种 HTTP 代码之一：

- 发送 HTTP 代码 302，表示*临时*重定向。这是最常用的重定向类型，在使用 Post/Redirect/Get 模式时，这是你想要发送的代码。
- 发送 HTTP 代码 301，表示永久重定向。应谨慎使用此代码，因为它指示 HTTP 代码的接收者不再请求原始 URL，而是使用随重定向代码一起提供的新 URL。如果你不确定，请使用临时重定向；即发送代码 302。



#### 重定向到字面 URL

重定向浏览器最基本的方法是调用 `Redirect` 方法，该方法会返回一个 `RedirectResult` 类的实例，如列表 15-20 所示。

*列表 15-20. 重定向到字面 URL*

```
using System;
using System.Web.Mvc;

namespace ControllersAndActions.Controllers {

    public class ExampleController : Controller {

        public ViewResult Index() {

            ViewBag.Message = "Hello";
            ViewBag.Date = DateTime.Now;

            return View();
        }

        public RedirectResult Redirect() {
            return Redirect("/Example/Index");
        }
    }
}
```

你想要重定向到的 URL 以字符串形式表示，并作为参数传递给 `Redirect` 方法。`Redirect` 方法发送一个临时重定向。你可以使用 `RedirectPermanent` 方法发送永久重定向，如列表 15-21 所示。

*列表 15-21. 永久重定向到字面 URL*

```
...
public RedirectResult Redirect() {
    return RedirectPermanent("/Example/Index");
}
...
```

![Image](img/square.jpg) **提示** 如果你愿意，可以使用 `Redirect` 方法的重载版本，它接受一个 `bool` 参数，用于指定重定向是否为永久性的。

**单元测试：字面重定向**

字面重定向很容易测试。你可以通过 `RedirectResult` 类的 `Url` 和 `Permanent` 属性来读取 URL 以及重定向是永久性的还是临时性的。以下是针对列表 15-21 中所示重定向的测试方法：

```
...
[TestMethod]
public void RedirectTest() {
    // 安排 - 创建控制器
    ExampleController target = new ExampleController();

    // 操作 - 调用操作方法
    RedirectResult result = target.Redirect();

    // 断言 - 检查结果
    Assert.IsFalse(result.Permanent);
    Assert.AreEqual("/Example/Index", result.Url);
}
...
```

#### 重定向到路由系统 URL

如果你要将用户重定向到应用程序的另一部分，你需要确保发送的 URL 在你的 URL 架构中是有效的，如前一章所述。使用字面 URL 进行重定向的问题在于，路由架构的任何变更都意味着你需要遍历代码并更新这些 URL。

作为替代方案，你可以使用路由系统通过 `RedirectToRoute` 方法生成有效的 URL，该方法会创建一个 `RedirectToRouteResult` 的实例，如列表 15-22 所示。

*列表 15-22. 重定向到路由系统 URL*

```
using System;
using System.Web.Mvc;

namespace ControllersAndActions.Controllers {

    public class ExampleController : Controller {

        public ViewResult Index() {

            ViewBag.Message = "Hello";
            ViewBag.Date = DateTime.Now;

            return View();
        }

        public RedirectToRouteResult Redirect() {
            return RedirectToRoute(new {
                controller = "Example",
                action = "Index",
                ID = "MyID"
            });
        }
    }
}
```

`RedirectToRoute` 方法发出一个临时重定向。对于永久重定向，请使用 `RedirectToRoutePermanent` 方法。这两个方法都接受一个匿名类型，其属性随后被传递给路由系统以生成 URL。有关此过程的更多详细信息，请参见第 14 章。

**单元测试：路由重定向**

以下是我们添加到 `ActionTests.cs` 文件中的一个单元测试，用于测试列表 15-22 中的操作方法：

```
...
[TestMethod]
public void RedirectValueTest() {

    // 安排 - 创建控制器
    ExampleController target = new ExampleController();

    // 操作 - 调用操作方法
    RedirectToRouteResult result = target.RedirectToRoute();

    // 断言 - 检查结果
    Assert.IsFalse(result.Permanent);

    Assert.AreEqual("Example", result.RouteValues["controller"]);
    Assert.AreEqual("Index", result.RouteValues["action"]);
    Assert.AreEqual("MyID", result.RouteValues["ID"]);
}
...
```

#### 重定向到操作方法

你可以通过使用 `RedirectToAction` 方法更优雅地重定向到某个操作方法。这仅仅是 `RedirectToRoute` 方法的一个包装器，它允许你指定操作方法和控制器的值，而无需创建匿名类型，如列表 15-23 所示。

*列表 15-23. 使用 RedirectToAction 方法重定向*

```
...
public RedirectToRouteResult RedirectToRoute() {
    return RedirectToAction("Index");
}
...
```

如果你只指定了一个操作方法，那么它假定你引用的是当前控制器中的操作方法。如果你想重定向到另一个控制器，你需要将控制器名称作为参数提供，如下所示：

```
...
public RedirectToRouteResult Redirect() {
    return RedirectToAction("Index", "Basic");
}
...
```

还有其他重载版本可用于为 URL 生成提供额外的值。这些值使用匿名类型表示，这确实可能会削弱便捷方法的目的，但仍然可以使你的代码更易于阅读。

![Image](img/square.jpg) **注意** 你为操作方法和控制器提供的值在传递给路由系统之前不会被验证。你有责任确保你指定的目标确实存在。

`RedirectToAction` 方法执行临时重定向。对于永久重定向，请使用 `RedirectToActionPermanent` 方法。

**在重定向过程中保留数据**

重定向会导致浏览器提交一个全新的 HTTP 请求，这意味着你无法访问原始请求的详细信息。如果你想将数据从一个请求传递到下一个请求，可以使用 Temp Data 功能。

`TempData` 类似于 `Session` 数据，不同之处在于 `TempData` 的值在被读取时会被标记为删除，并且在请求处理完成后会被移除。这对于你想要在重定向过程中持久保存的短期数据来说是一种理想的安排。以下是在使用 `RedirectToAction` 方法的操作方法中的一个简单示例：

```
...
public RedirectToRouteResult RedirectToRoute() {
    TempData["Message"] = "Hello";
    TempData["Date"] = DateTime.Now;
    return RedirectToAction("Index");
}
...
```

当此方法处理一个请求时，它会在 `TempData` 集合中设置值，然后将用户的浏览器重定向到同一控制器中的 `Index` 操作方法。你可以在目标操作方法中读取 `TempData` 值，然后将它们传递给视图，如下所示：

```
...
public ViewResult Index() {
    ViewBag.Message = TempData["Message"];
    ViewBag.Date = TempData["Date"];
    return View();
}
...
```

更直接的方法是在视图中读取这些值，如下所示：

```
@{
    ViewBag.Title = "Index";
}

<h2>Index</h2>

The day is: @(((DateTime)TempData["Date"]).DayOfWeek)
<p />
The message is: @TempData["Message"]
```

在视图中读取值意味着你不需要在操作方法中使用 View Bag 功能。但是，你必须将 `TempData` 的结果转换为适当的类型。

你可以通过使用 `Peek` 方法从 `TempData` 中获取值而不将其标记为删除，如下所示：

```
DateTime time = (DateTime)TempData.Peek("Date");
```

你可以通过使用 `Keep` 方法来保留一个否则会被删除的值，如下所示：

```
TempData.Keep("Date");
```

`Keep` 方法并不能永久保护一个值。如果该值再次被读取，它将再次被标记为删除。如果你想存储项目，使其在请求处理时不被删除，那么请改用会话数据。



### 返回错误与 HTTP 状态码

我们将介绍的内置 `ActionResult` 类中的最后一个，可用于向客户端发送特定的错误消息和 HTTP 结果代码。大多数应用程序不需要这些功能，因为 MVC 框架会自动生成这类结果。但是，如果你需要更直接地控制发送给客户端的响应，它们会非常有用。

#### 发送特定的 HTTP 结果代码

你可以使用 `HttpStatusCodeResult` 类向浏览器发送特定的 HTTP 状态码。控制器没有为此提供辅助方法，因此你必须直接实例化该类，如清单 15-24 所示。

*清单 15-24. 发送特定的状态码*

```
using System;
using System.Web.Mvc;

namespace ControllersAndActions.Controllers {

    public class ExampleController : Controller {

        public ViewResult Index() {

            ViewBag.Message = "Hello";
            ViewBag.Date = DateTime.Now;

            return View();
        }

        public RedirectToRouteResult Redirect() {
            return RedirectToAction("Index", "Basic");
        }

        public HttpStatusCodeResult StatusCode() {
            return new HttpStatusCodeResult(404, "URL cannot be serviced");
        }
    }
}
```

`HttpStatusCodeResult` 的构造函数参数是数字状态码和一个可选的描述性消息。在清单中，我们返回了代码 404，表示请求的资源不存在。

#### 发送 404 结果

我们可以使用更方便的 `HttpNotFoundResult` 类实现与清单 15-24 相同的效果。该类派生自 `HttpStatusCodeResult`，并且可以使用控制器的 `HttpNotFound` 便捷方法创建，如清单 15-25 所示。

*清单 15-25. 生成 404 结果*

```
...
public HttpStatusCodeResult StatusCode() {
    return HttpNotFound();
}
...
```

#### 发送 401 结果

另一个针对特定 HTTP 状态码的包装类是 `HttpUnauthorizedResult`，它返回 401 代码，用于指示请求未经授权。清单 15-26 提供了一个演示。

*清单 15-26. 生成 401 结果*

```
...
public HttpStatusCodeResult StatusCode() {
    return new HttpUnauthorizedResult();
}
...
```

`Controller` 类中没有用于创建 `HttpUnauthorizedResult` 实例的辅助方法，因此你必须直接创建。返回此类实例的效果通常是将用户重定向到身份验证页面，正如你在第 11 章中所见。

**单元测试：HTTP 状态码**

`HttpStatusCodeResult` 类遵循你之前在其他结果类型中看到的模式，并通过一组属性公开其状态。在本例中，`StatusCode` 属性返回数字 HTTP 状态码，`StatusDescription` 属性返回关联的描述性字符串。以下测试方法针对清单 15-26 中的操作方法：

```
...
[TestMethod]
public void StatusCodeResultTest() {

    // 安排 - 创建控制器
    ExampleController target = new ExampleController();

    // 操作 - 调用操作方法
    HttpStatusCodeResult result = target.StatusCode();

    // 断言 - 检查结果
    Assert.AreEqual(401, result.StatusCode);
}
...
```

### 总结

控制器是 MVC 设计模式中的关键构建块之一。在本章中，你了解了如何通过实现 `IController` 接口来创建“原始”控制器，以及如何通过派生自 `Controller` 类来创建更方便的控制器。你看到了操作方法在 MVC 框架控制器中的作用，以及它们如何简化单元测试。我们向你展示了从操作方法接收输入和生成输出的不同方式，并演示了使这一过程简单而灵活的各种 `ActionResult`。

在下一章中，我们将更深入地探讨控制器基础设施，向你介绍*过滤器*功能，该功能会改变请求的处理方式。

## 第 16 章

![Image](img/3squ.jpg)

##### 过滤器

*过滤器*向 MVC 框架的请求处理中注入额外的逻辑。它们提供了一种简单而优雅的方式来实现*横切关注点*。这个术语指的是在整个应用程序中使用的功能，并且不能整齐地归入任何一个地方，否则会破坏关注点分离模式。横切关注点的经典示例包括日志记录、授权和缓存。在本章中，我们将向你展示 MVC 框架支持的不同类别的过滤器，如何创建和使用过滤器，以及如何控制它们的执行。

### 使用过滤器

你已经在第 11 章中看到了一个过滤器的示例，当时我们将授权应用于 SportsStore 管理控制器的操作方法。我们希望操作方法仅由已通过身份验证的用户使用，这为我们提供了多种方法选择。我们可以在每个操作方法中检查请求的授权状态，如清单 16-1 所示。

*清单 16-1. 在操作方法中显式检查授权*

```
namespace SportsStore.WebUI.Controllers {

    public class AdminController : Controller {

        // ... 实例变量和构造函数

        public ViewResult Index() {
            if (!Request.IsAuthenticated) {
                FormsAuthentication.RedirectToLoginPage();
            }
            // ...操作方法的其余部分
        }

        public ViewResult Create() {
            if (!Request.IsAuthenticated) {
                FormsAuthentication.RedirectToLoginPage();
            }
            // ...操作方法的其余部分
        }

        public ViewResult Edit(int productId) {
            if (!Request.IsAuthenticated) {
                FormsAuthentication.RedirectToLoginPage();
            }
            // ...操作方法的其余部分
        }

        // ... 其他操作方法
    }
}
```

你可以看到这种方法存在大量重复，这就是我们决定改用过滤器的原因，如清单 16-2 所示。

*清单 16-2. 应用过滤器*

```
namespace SportsStore.WebUI.Controllers {

    [Authorize]
    public class AdminController : Controller {

        // ... 实例变量和构造函数

        public ViewResult Index() {
            // ...操作方法的其余部分
        }

        public ViewResult Create() {
            // ...操作方法的其余部分
        }

        public ViewResult Edit(int productId) {
            // ...操作方法的其余部分
        }

        // ... 其他操作方法
    }
}
```

过滤器是向请求处理管道添加额外步骤的 .NET 特性。我们在清单 16-2 中使用了 `Authorize` 过滤器，其效果与清单 16-1 中所有重复检查的效果相同。

**.NET 特性：快速回顾**

*特性*是派生自 `System.Attribute` 的特殊 .NET 类。你可以将它们附加到其他代码元素上，包括类、方法、属性和字段。其目的是将附加信息嵌入到编译后的代码中，以便稍后在运行时读取。

在 C# 中，特性使用方括号语法附加，并且你可以使用命名参数语法填充其公共属性（例如，`[MyAttribute(SomeProperty=value)]`）。按照 C# 编译器的命名约定，如果特性类名以单词 `Attribute` 结尾，你可以省略该部分（例如，你可以通过仅编写 `[Authorize]` 来应用 `AuthorizeAttribute`）。



#### 介绍四种基本筛选器类型

MVC 框架支持四种不同类型的筛选器。每种筛选器都允许你在请求处理的不同阶段引入逻辑。这四种筛选器类型在表 16-1 中进行了描述。

![Image](img/tab_16_1.jpg)

在 MVC 框架调用某个操作之前，它会检查该方法的定义，看它是否包含实现表 16-1 中列出的接口的特性。如果是，那么在请求管道的适当阶段，这些接口定义的方法就会被调用。该框架包含了实现这些筛选器接口的默认特性类。我们将在本章后面向你展示如何使用这些类。

![Image](img/square.jpg) **注意** `ActionFilterAttribute` 类同时实现了 `IActionFilter` 和 `IResultFilter` 接口。这个类是抽象的，这迫使你必须提供一个实现。其他类，`AuthorizeAttribute` 和 `HandleErrorAttribute`，包含有用的功能，并且可以直接使用，无需创建派生类。

#### 将筛选器应用于控制器和操作方法

筛选器可以应用于单个操作方法，也可以应用于整个控制器。在清单 16-2 中，我们将 `Authorize` 筛选器应用于 `AdminController` 类，其效果等同于将其应用于控制器中的每个操作方法，如清单 16-3 所示。

*清单 16-3. 将筛选器单独应用于操作方法*

```
namespace SportsStore.WebUI.Controllers {

    public class AdminController : Controller {

        // ... 实例变量和构造函数
        [Authorize]
        public ViewResult Index() {
            // ... 操作方法的其余部分
        }

        [Authorize]
        public ViewResult Create() {
            // ... 操作方法的其余部分
        }

        // ... 其他操作方法
    }
}
```

你可以应用多个筛选器，并混合搭配它们应用的层级——即，它们是应用于控制器还是单个操作方法。清单 16-4 展示了三个正在使用的不同筛选器。

*清单 16-4. 在控制器类中应用多个筛选器*

```
[Authorize(Roles="trader")] // 应用于所有操作
public class ExampleController : Controller {

    [ShowMessage]                   // 仅应用于此操作
    [OutputCache(Duration=60)]      // 仅应用于此操作
    public ActionResult Index() {
        // ... 操作方法主体
    }
}
```

此清单 16 中的某些筛选器带有参数。在我们探索不同类型的筛选器时，我们将向你展示它们是如何工作的。

![Image](img/square.jpg) **注意** 如果你为控制器定义了一个自定义基类，那么应用于该基类的任何筛选器都会影响派生类。

### 创建示例项目

对于本章，我们使用 `Empty` 模板选项创建了一个名为 `Filters` 的新 MVC 项目。我们创建了一个 `Home` 控制器，其中包含清单 16-5 中所示的操作方法。本章我们只关注控制器，因此我们从操作方法中返回字符串值，而不是 `ActionResult` 对象——这样做会使 MVC 框架绕过 Razor 视图引擎，直接将字符串值发送到浏览器。（我们这样做是为了简单起见——我们建议你在实际项目中使用视图。）

*清单 16-5. Filters 项目中的 Home 控制器*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace Filters.Controllers {
    public class HomeController : Controller {

        public string Index() {
            return "This is the Index action on the Home controller";
        }
    }
}
```

如果你启动示例应用程序，Visual Studio 为应用程序定义的默认路由会将浏览器请求的 `/` URL 映射到 `Home` 控制器中的 `Index` 操作方法，产生如图 16-1 所示的结果。

![Image](img/9781430242369_Fig16-01.jpg)

*图 16-1. 运行示例应用程序*

### 使用授权筛选器

授权筛选器是首先运行的筛选器——在其他类型的筛选器之前，并且在调用操作方法之前运行。顾名思义，这些筛选器强制执行你的授权策略，确保只有经过批准的用户才能调用操作方法。授权筛选器实现了 `IAuthorizationFilter` 接口，如清单 16-6 所示。

*清单 16-6. IAuthorizationFilter 接口*

```
namespace System.Web.Mvc {

    public interface IAuthorizationFilter {
        void OnAuthorization(AuthorizationContext filterContext);
    }
}
```

如果你愿意，可以创建一个实现 `IAuthorizationFilter` 接口的类，并创建你自己的安全逻辑。请参阅我们关于为什么这是一个非常糟糕主意的边栏。

**警告：编写安全代码是危险的**

我们总是对编写自己的安全代码保持警惕。编程史上充斥着那些程序员自认为知道如何编写良好安全代码的应用程序的残骸。这实际上是一项很少有人掌握的技能。通常会有一些被遗忘的细节或未经测试的边缘情况，在应用程序的安全性中留下一个大漏洞。如果你不相信我们，只需在 Google 上搜索 `security bug` 这个术语，然后开始阅读排名靠前的结果。

只要可能，我们喜欢使用经过广泛测试和验证的安全代码。在这种情况下，MVC 框架提供了一个功能齐全的授权筛选器，可以派生它来实现自定义授权策略。我们尽可能使用它，并建议你也这样做。至少，当你的机密应用程序数据在互联网上广泛传播时，你可以将部分责任推给微软。

一个更安全的方法是创建 `AuthorizeAttribute` 类的子类，该类处理所有棘手的事情，并使编写自定义授权代码变得容易。演示这一点的最佳方法是创建一个自定义筛选器，为此，我们在示例项目中添加了一个 `Infrastructure` 文件夹，并在其中创建了一个名为 `CustomAuthAttribute.cs` 的新类文件。你可以在清单 16-7 中看到此文件的内容。

*清单 16-7. 自定义身份验证筛选器类*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace Filters.Infrastructure {
    public class CustomAuthAttribute : AuthorizeAttribute {
        private bool localAllowed;

        public CustomAuthAttribute(bool allowedParam) {
            localAllowed = allowedParam;
        }

        protected override bool AuthorizeCore(HttpContextBase httpContext) {
            if (httpContext.Request.IsLocal) {
                return localAllowed;
            } else {
                return true;
            }
        }
    }
}
```

这是一个简单的授权筛选器。它允许你阻止对本地请求的访问（本地请求是指浏览器和应用程序服务器运行在同一设备上的请求，例如你的开发 PC）。

我们使用了创建授权筛选器的最简单方法，即子类化 `AuthorizeAttribute` 类，然后重写 `AuthorizeCore` 方法。这确保了我们能够受益于 `AuthorizeAttribute` 内置的功能。我们的筛选器的构造函数接受一个 `bool` 值，指示是否允许本地请求。



#### 过滤器类的有趣部分

我们过滤器类的有趣部分是`AuthorizeCore`方法的实现，MVC 框架通过该方法检查过滤器是否授权对请求的访问。该方法的参数是一个`HttpContextBase`对象，通过它我们可以获取正在处理的请求的信息。通过利用`AuthorizeAttribte`基类的内置功能，我们只需专注于授权逻辑：如果希望授权请求，则从`AuthorizeCore`方法返回`true`；如果不希望授权，则返回`false`。

##### 保持授权属性简单

![Image](img/square.jpg)**提示** `AuthorizeCore`方法接收一个`HttpContextBase`对象，该对象提供对请求信息的访问，但不提供有关应用了授权属性的控制器或操作方法的信息。开发者直接实现`IAuthorizationFilter`接口的主要原因是为了获取传递给`OnAuthorization`方法的`AuthorizationContext`，通过它可以获得更广泛的信息——包括路由详细信息以及当前控制器和操作方法。

我们不推荐这种方法——不仅仅是因为我们认为编写自己的安全代码是危险的。尽管授权是一个横切关注点，但在授权属性中构建与控制器结构紧密耦合的逻辑会破坏关注点分离，并导致测试和维护问题。请保持授权属性简单且专注于基于请求的授权——让被授权内容的上下文来自属性应用的位置。

#### 应用自定义授权过滤器

要使用我们的自定义授权过滤器，只需将属性应用于要保护的操作方法或控制器，如清单 16-8 所示，该清单展示了我们如何将过滤器应用于示例项目中`Home`控制器的`Index`操作方法。

*清单 16-8. 应用自定义授权过滤器*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using Filters.Infrastructure;

namespace Filters.Controllers {
    public class HomeController : Controller {

        [CustomAuth(false)]
        public string Index() {
            return "This is the Index action on the Home controller";
        }
    }
}
```

我们将过滤器的构造函数参数设置为`false`，这意味着本地请求将被拒绝访问`Index`操作方法。您可以通过启动应用程序来测试这一点——当浏览器请求根 URL 时，路由配置将定位到`Index`操作方法。如果发出请求的浏览器位于运行 Visual Studio 的机器上，您将看到图 16-2 中的结果。如果您从另一台计算机上的浏览器发出请求（或者将过滤器的构造函数参数更改为`true`并重新启动应用程序），过滤器将授权该请求。

![Image](img/9781430242369_Fig16-02.jpg)

*图 16-2. 自定义授权过滤器拒绝本地请求的访问*

#### 使用内置授权过滤器

尽管我们使用`AuthorizeAttribute`类作为自定义过滤器的基础，但它有自己的`AuthorizeCore`方法实现，可用于执行通用授权任务。

直接使用`AuthorizeAttribute`时，我们可以通过该类的两个公共属性指定授权策略，如表 16-2 所示。

![Image](img/tab_16_2.jpg)

清单 16-9 展示了如何使用内置过滤器通过这些属性保护操作方法。

*清单 16-9. 使用内置授权过滤器*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using Filters.Infrastructure;

namespace Filters.Controllers {
    public class HomeController : Controller {

        [Authorize(Users = "adam, steve, jacqui", Roles = "admin")]
        public string Index() {
            return "This is the Index action on the Home controller";
        }
    }
}
```

我们在清单中同时指定了用户和角色。这意味着只有同时满足两个条件时才会授予授权：用户名是`adam`、`steve`或`jacqui`*并且*用户具有`admin`角色。还有一个隐含条件，即请求是经过身份验证的。如果我们不指定任何用户或角色，则任何经过身份验证的用户都可以使用该操作方法。

![Image](img/square.jpg)**提示** `AuthorizeAttribute`处理授权，但不负责身份验证。您可以使用任何内置的 ASP.NET 身份验证系统或开发自己的系统（尽管如前所述，这可能不是一个好主意）。只要身份验证系统使用标准的 ASP.NET API，`AuthorizeAttribute`就能够限制对控制器和操作的访问。

对于大多数应用程序，`AuthorizeAttribute`提供的授权策略已经足够。如果您想实现特殊功能，可以像本章前面那样从该类派生。

### 使用异常过滤器

异常过滤器仅在调用操作方法时抛出未处理的异常时运行。异常可能来自以下位置：

> *   另一种过滤器（授权、操作或结果过滤器）
> *   操作方法本身
> *   执行操作结果时（有关操作结果的详细信息，请参见第 15 章）



#### 创建异常筛选器

异常筛选器必须实现 `IExceptionFilter` 接口，如清单 16-10 所示。

*清单 16-10\. IExceptionFilter 接口*

```
namespace System.Web.Mvc {
    public interface IExceptionFilter {
        void OnException(ExceptionContext filterContext);
    }
}
```

当出现未处理的异常时，会调用 `OnException` 方法。该方法的参数是一个 `ExceptionContext` 对象，它派生自 `ControllerContext`，并提供了一些有用的属性，可用于获取请求的相关信息，如表 16-3 所示。

![图片](img/tab_16_3.jpg)

除了从 `ControllerContext` 类继承的属性外，`ExceptionContext` 类还定义了一些在处理异常时非常有用的额外属性，如表 16-4 所示。

![图片](img/square.jpg) **提示** 我们将这些表格分开列出，因为还有其他筛选器上下文类继承自 `ControllerContext`，我们将在本章后续内容中介绍它们。

![图片](img/tab_16_4.jpg)

已抛出的异常可通过 `Exception` 属性获取。异常筛选器可以通过将 `ExceptionHandled` 属性设置为 `true` 来报告它已处理该异常。即使此属性设置为 `true`，应用于某个操作的所有异常筛选器仍会被调用，因此，良好的实践是检查是否有其他筛选器已经处理了该问题，以避免尝试从另一个筛选器已解决的问题中恢复。

![图片](img/square.jpg) **注意** 如果操作方法的所有异常筛选器均未将 `ExceptionHandled` 属性设置为 `true`，则 MVC 框架将使用默认的 ASP.NET 异常处理程序，该程序会显示令人恐惧的“黄色死亡屏幕”。

`Result` 属性由异常筛选器用于告知 MVC 框架要执行的操作。异常筛选器的两个主要用途是记录异常并向用户显示合适的消息。为了演示这一切如何协同工作，我们创建了一个名为 `RangeExceptionAttribute.cs` 的新类文件，并将其添加到示例项目的 `Infrastructure` 文件夹中。该文件的内容如清单 16-11 所示。

*清单 16-11\. 实现异常筛选器*

```
using System;
using System.Web.Mvc;

namespace Filters.Infrastructure {
    public class RangeExceptionAttribute : FilterAttribute, IExceptionFilter {

        public void OnException(ExceptionContext filterContext) {

            if (!filterContext.ExceptionHandled &&
                filterContext.Exception is ArgumentOutOfRangeException) {
                filterContext.Result
                    = new RedirectResult("~/Content/RangeErrorPage.html");
                filterContext.ExceptionHandled = true;
            }
        }
    }
}
```

此异常筛选器通过将用户的浏览器重定向到 `Content` 文件夹中名为 `RangeErrorPage.html` 的文件来处理 `ArgumentOutOfRangeException` 实例。

请注意，除了实现 `IExceptionFilter` 接口外，我们还让 `RangeExceptionAttribute` 类派生自 `FilterAttribute` 类。为了使 .NET 特性类被视为 MVC 筛选器，该类必须实现 `IMvcFilter` 接口。你可以直接实现该接口，但创建筛选器最简单的方法是让类派生自 `FilterAttribute`，该类实现了所需接口并提供了一些有用的基本功能，例如处理筛选器处理的默认顺序（我们将在本章后面介绍）。

#### 应用异常筛选器

在测试我们的异常筛选器之前，需要做一些准备工作。首先，我们需要在示例项目中创建一个 `Content` 文件夹，并在其中创建 `RangeErrorPage.html` 文件。我们将使用此文件显示一条简单的消息，如清单 16-12 所示。

*清单 16-12\. RangeErrorPage.html 文件的内容*

```
<!DOCTYPE html>
<html >
<head>
    <title>范围错误</title>
</head>
<body>
    <h2>抱歉</h2>
    <span>其中一个参数超出了预期范围。</span>
</body>
</html>
```

接下来，我们需要向 `Home` 控制器添加一个操作方法，该方法将抛出我们感兴趣的异常。你可以在清单 16-13 中看到添加的内容。

*清单 16-13\. 向 Home 控制器添加新操作*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using Filters.Infrastructure;

namespace Filters.Controllers {
    public class HomeController : Controller {

        [Authorize(Users = "adam, steve, jacqui", Roles = "admin")]
        public string Index() {
            return "这是 Home 控制器上的 Index 操作";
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

如果你启动应用程序并导航到 `/Home/RangeTest/50` URL，可以看到默认的异常处理。Visual Studio 为 MVC 项目创建的默认路由包含一个名为 `id` 的段变量，对于此 URL，该变量将被设置为 50，从而触发如图 16-3 所示的响应。（有关路由和 URL 段的详细信息，请参阅第 13 章和第 14 章。）

![图片](img/9781430242369_Fig16-03.jpg)

*图 16-3\. 默认的异常处理响应*

我们可以将异常筛选器应用于控制器或单个操作，如清单 16-14 所示。

*清单 16-14\. 应用筛选器*

```
...
[RangeException]
public string RangeTest(int id) {
    if (id > 100) {
        return String.Format("id 值为: {0}", id);
    } else {
        throw new ArgumentOutOfRangeException("id");
    }
}
...
```

如果你重新启动应用程序并再次导航到 `/Home/RangeTest/50` URL，可以看到效果，如图 16-4 所示。

![图片](img/9781430242369_Fig16-04.jpg)

*图 16-4\. 应用异常筛选器的效果*



#### 使用视图响应异常

根据你所处理的异常类型，显示一个静态内容页面可能是最简单、最安全的做法——这样几乎不会出错，也不会引发额外问题。然而，虽然你可以确信用户会看到这条消息，但这种方法对用户来说并不特别有用，他们只会收到一条通用警告，然后被踢出应用程序。

另一种方法是使用视图来显示问题的详细信息，并向用户提供一些上下文信息和可操作的选项，帮助他们解决问题。为此，我们对 `RangeExceptionAttribute` 类进行了一些修改，如清单 16-15 所示。

*清单 16-15\. 从异常筛选器返回视图*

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
                    ViewData = new ViewDataDictionary<int>(val)
                };
                filterContext.ExceptionHandled = true;
            }
        }
    }
}
```

我们创建了一个 `ViewResult` 对象，并设置了 `ViewName` 和 `ViewData` 属性的值，以指定视图的名称以及将传递给该视图的模型对象。这段代码看起来有些凌乱，因为我们直接操作 `ViewResult` 对象，而不是依赖我们在操作方法中使用的 `Controller` 类所定义的 `View` 方法。我们不打算深入讲解这段代码，因为我们在第 18 章中会深入介绍视图，并且下一节将要介绍的内置异常筛选器可以更优雅地实现相同的效果——我们只是想让你了解幕后是如何工作的。

我们的 `ViewResult` 对象指定了一个名为 `RangeError` 的视图，并将导致异常的参数的 `int` 值作为视图模型对象传递。然后，我们在 Visual Studio 项目中添加了一个 `Views/Shared` 文件夹，并在其中创建了 `RangeError.cshtml` 文件，其内容如清单 16-16 所示。

*清单 16-16\. RangeError.cshtml 视图文件的内容*

```
@model int

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>范围错误</title>
</head>
<body>
    <h2>抱歉</h2>
    <span>值 @Model 超出了预期范围。</span>
    <div>
        @Html.ActionLink("更改值并重试", "Index")
    </div>
</body>
</html>
```

该视图文件使用标准的 HTML 和 Razor 标签向用户呈现一条（稍微）更有用的消息。我们的示例应用程序功能非常有限，因此我们无法指导用户做任何有用的事情来解决问题，但我们使用了 `ActionLink` 辅助方法来创建一个指向另一个操作方法的链接，只是为了演示你可以使用完整的视图功能。如果你重新启动应用程序并导航到 `/Home/RangeTest/50` URL，就可以看到结果，如图 16-5 所示。

![Image](img/9781430242369_Fig16-05.jpg)

*图 16-5\. 使用视图显示来自异常筛选器的错误消息*

#### 避免错误的异常陷阱

使用视图显示错误的好处在于，你可以使用布局使错误消息与应用程序的其余部分保持一致，并生成动态内容，帮助用户理解出了什么问题以及他们可以采取什么措施。

缺点是，你必须彻底测试你的视图，以确保不会仅仅生成另一个异常。我们经常看到这种情况，测试的重点是应用程序的主要功能，而没有充分覆盖可能出现的不同错误情况。作为一个简单的演示，我们在 `RangeError.cshtml` 视图中添加了一个我们知道会抛出异常的 Razor 代码块，如清单 16-17 所示。

*清单 16-17\. 向视图添加会抛出异常的代码*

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
    <title>范围错误</title>
</head>
<body>
    <h2>抱歉</h2>
    <span>值 @Model 超出了预期范围。</span>
    <div>
        @Html.ActionLink("更改值并重试", "Index")
    </div>
</body>
</html>
```

当视图被渲染时，我们的代码会生成一个 `DivideByZeroException`。如果你启动应用程序并再次导航到 `/Home/RangeTest/50` URL，你会看到在尝试渲染视图时抛出的异常，而不是控制器抛出的异常，如图 16-6 所示。

![Image](img/9781430242369_Fig16-06.jpg)

*图 16-6\. 渲染视图时抛出的异常*

这并非一个真实的场景，但它演示了视图中出现问题时会发生什么——用户会看到一个令人困惑的错误，这个错误甚至与他们遇到的应用程序问题无关。当使用依赖视图的异常筛选器时，请务必非常彻底地测试该视图。

### 使用内置异常筛选器

我们向你展示了如何创建异常筛选器，因为我们认为了解 MVC 框架幕后的工作原理是一件好事。但在实际项目中，你通常不需要创建自己的筛选器，因为微软在 MVC 框架中包含了 `HandleErrorAttribute`，它是 `IExceptionFilter` 接口的内置实现。使用它，你可以通过表 16-5 中描述的属性来指定异常以及视图和布局的名称。

![Image](img/tab_16_5.jpg)

当遇到 `ExceptionType` 指定的类型的未处理异常时，此筛选器将渲染 `View` 属性指定的视图（使用默认布局或 `Master` 属性指定的布局）。

#### 准备使用内置异常筛选器

`HandleErrorAttribute` 筛选器仅在 `Web.config` 文件中启用了自定义错误时才起作用，我们通过在 `<system.web>` 节点内添加一个 `customErrors` 属性来实现这一点，如清单 16-18 所示。

*清单 16-18\. 在 Web.config 文件中启用自定义错误*

```
...
<system.web>
  <httpRuntime targetFramework="4.5" />
  <compilation debug="true" targetFramework="4.5" />
  <pages>
    <namespaces>
      <add namespace="System.Web.Helpers" />
      <add namespace="System.Web.Mvc" />
      <add namespace="System.Web.Mvc.Ajax" />
      <add namespace="System.Web.Mvc.Html" />
      <add namespace="System.Web.Routing" />
      <add namespace="System.Web.WebPages" />
    </namespaces>
  </pages>
  <customErrors mode="On" defaultRedirect="/Content/RangeErrorPage.html"/>
</system.web>
...
```

`mode` 属性的默认值是 `RemoteOnly`，这意味着在开发期间，`HandleErrorAttribute` 不会拦截异常，但当你部署到生产服务器并从另一台计算机发出请求时，`HandleErrorAttribute` 将生效。要查看最终用户将看到的内容，请确保将自定义错误模式设置为 `On`。`defaultRedirect` 属性指定了一个默认内容页面，当所有其他方法都失败时将显示该页面。



#### 应用内置异常过滤器

你可以在清单 16-19 中看到我们是如何将`HandleError`过滤器应用于`Home`控制器的。

*清单 16-19. 使用 HandleErrorAttribute 过滤器*

```
...
[HandleError(ExceptionType = typeof(ArgumentOutOfRangeException), View = "RangeError")]
public string RangeTest(int id) {
    if (id > 100) {
        return String.Format("The id value is: {0}", id);
    } else {
        throw new ArgumentOutOfRangeException("id", id, "");
    }
}
...
```

在此示例中，我们重现了使用自定义过滤器时遇到的情况：即通过向用户显示`RangeError`视图来处理`ArgumentOutOfRangeException`异常。

在渲染视图时，`HandleErrorAttribute`过滤器会传递一个`HandleErrorInfo`视图模型对象，该对象是异常的包装器，提供了可在视图中使用的附加信息。表 16-6 描述了`HandleErrorInfo`类定义的属性。

![Image](img/tab_16_6.jpg)

你可以在清单 16-20 中看到我们如何更新`RangeError.cshtml`视图以使用此模型对象。

*清单 16-20. 在 RangeError 视图中使用 HandleErrorInfo 模型对象*

```
@model HandleErrorInfo

@{
    ViewBag.Title = "抱歉，出现了一个问题！";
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
    <div style="display: none">
        @Model.Exception.StackTrace
    </div>
</body>
</html>
```

我们必须将`Model.Exception`属性的值强制转换为`ArgumentOutOfRangeException`类型，才能读取`ActualValue`属性，因为`HandleErrorInfo`类是一个通用模型对象，用于将任何异常传递给视图。

![Image](img/square.jpg) **注意** 使用`HandleError`过滤器时会出现一种奇怪的行为：除非视图中包含了`Model.Exception.StackTrace`属性的值，否则视图不会显示给用户。我们不想显示堆栈跟踪，因此将输出放在一个`div`元素中，并将其 CSS `display`属性设置为`none`，使其对用户不可见。

### 使用操作过滤器

操作过滤器是可以用于任何目的的过滤器。用于创建此类过滤器的内置接口`IActionFilter`如清单 16-21 所示。

*清单 16-21. IActionFilter 接口*

```
namespace System.Web.Mvc {

    public interface IActionFilter {
        void OnActionExecuting(ActionExecutingContext filterContext);
        void OnActionExecuted(ActionExecutedContext filterContext);
    }
}
```

该接口定义了两个方法。MVC 框架在调用操作方法*之前*调用`OnActionExecuting`方法。它在调用操作方法*之后*调用`OnActionExecuted`方法。

#### 实现 OnActionExecuting 方法

`OnActionExecuting`方法在调用操作方法之前被调用。你可以利用这个机会检查请求，并选择取消请求、修改请求，或启动一些跨越操作调用的活动。该方法的参数是一个`ActionExecutingContext`对象，它继承自`ControllerContext`类，并定义了表 16-7 中描述的两个附加属性。

![Image](img/tab_16_7.jpg)

你可以通过将参数的`Result`属性设置为一个操作结果来使用过滤器取消请求。为了演示这一点，我们在示例项目的`Infrastructure`文件夹中创建了一个名为`CustomActionAttribute`的自定义操作过滤器类，如清单 16-22 所示。

*清单 16-22. 在 OnActionExecuting 方法中取消请求*

```
using System.Web.Mvc;

namespace Filters.Infrastructure {
    public class CustomActionAttribute : FilterAttribute, IActionFilter {

        public void OnActionExecuting(ActionExecutingContext filterContext) {
            if (filterContext.HttpContext.Request.IsLocal) {
                filterContext.Result = new HttpNotFoundResult();
            }
        }

        public void OnActionExecuted(ActionExecutedContext filterContext) {
            // 尚未实现
        }
    }
}
```

在此示例中，我们使用`OnActionExecuting`方法来检查请求是否来自本地机器。如果是，则向用户返回`404—未找到`响应。

![Image](img/square.jpg) **注意** 从清单 16-22 可以看出，你不需要实现`IActionFilter`接口中定义的两个方法来创建一个可用的过滤器。注意不要抛出`NotImplementedException`异常（当你实现接口时，Visual Studio 会将其添加到类中）——MVC 框架会调用操作过滤器中的两个方法，如果抛出异常，则会触发异常过滤器。如果你不需要向某个方法添加任何逻辑，则将其留空即可。

你可以像应用任何其他特性一样应用操作过滤器。为了演示我们在清单 16-22 中创建的操作过滤器，我们在`Home`控制器中添加了一个新的操作方法，如清单 16-23 所示。

*清单 16-23. 向 Home 控制器添加新操作*

```
...
[CustomAction]
public string FilterTest() {
    return "这是 FilterTest 操作";
}
...
```

你可以通过启动应用程序并导航到`/Home/FilterTest` URL 来测试该过滤器。如果你是从本地机器发出请求，那么即使我们知道 URL 目标对应的控制器和操作存在，你也会看到图 16-7 所示的结果。

![Image](img/9781430242369_Fig16-07.jpg)

*图 16-7. 使用操作过滤器的效果*



#### 实现 `OnActionExecuted` 方法

你也可以使用筛选器来执行一些跨越操作方法执行过程的任务。作为一个简单示例，我们在 `Infrastructure` 文件夹中创建了一个名为 `ProfileActionAttribute` 的新类，用于测量操作方法执行所花费的时间。你可以在清单 16-24 中查看此筛选器的代码。

*清单 16-24. 一个更复杂的操作筛选器*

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
                    string.Format("<div>Action method elapsed time: {0}</div>",
                        timer.Elapsed.TotalSeconds));
            }
        }
    }
}
```

在此示例中，我们使用 `OnActionExecuting` 方法来启动计时器（使用 `System.Diagnostics` 命名空间中的高分辨率 `Stopwatch` 计时器类）。当操作方法完成时，会调用 `OnActionExecuted` 方法。清单 16-25 展示了我们如何将此特性应用于 `Home` 控制器（我们移除了之前创建的筛选器，以便本地请求不会被重定向）。

*清单 16-25. 将操作筛选器应用于 Home 控制器*

```
...
[ProfileAction]
public string FilterTest() {
    return "This is the ActionFilterTest action";
}
...
```

如果你启动应用程序并导航到 `/Home/FilterTest` URL，你将看到如图 16-8 所示的结果。

![Image](img/9781430242369_Fig16-08.jpg)

*图 16-8. 使用操作筛选器测量性能*

![Image](img/square.jpg) **提示** 请注意，性能信息在浏览器中显示在操作方法结果之前。这是因为操作筛选器在操作方法完成之后、结果被处理之前执行。

传递给 `OnActionExecuted` 方法的参数是一个 `ActionExecutedContext` 对象。该类定义了一些额外的属性，如表 16-8 所示。`Exception` 属性返回操作方法抛出的任何异常，而 `ExceptionHandled` 属性指示是否有其他筛选器已处理该异常。

![Image](img/tab_16_8.jpg)

如果自筛选器的 `OnActionExecuting` 方法被调用以来，另一个筛选器已取消请求（通过为 `Result` 属性设置值），则 `Canceled` 属性将返回 `true`。我们的 `OnActionExecuted` 方法仍会被调用，但仅用于清理和释放我们正在使用的任何资源。

### 使用结果筛选器

结果筛选器是通用筛选器，用于处理操作方法产生的结果。结果筛选器实现了 `IResultFilter` 接口，如清单 16-26 所示。

*清单 16-26. `IResultFilter` 接口*

```
namespace System.Web.Mvc {

    public interface IResultFilter {
        void OnResultExecuting(ResultExecutingContext filterContext);
        void OnResultExecuted(ResultExecutedContext filterContext);
    }
}
```

在第 15 章中，我们解释了操作方法如何返回操作结果，从而将操作方法的意图与其执行分离开来。当我们对操作方法应用结果筛选器时，`OnResultExecuting` 方法在操作方法返回操作结果之后、但在操作结果执行之前被调用。`OnResultExecuted` 方法在操作结果执行之后被调用。

这些方法的参数分别是 `ResultExecutingContext` 和 `ResultExecutedContext` 对象，它们与操作筛选器的对应参数非常相似。它们定义了相同的属性，具有相同的效果（参见表 16-8）。

为了演示一个简单的结果筛选器，我们在 `Infrastructure` 文件夹中创建了一个名为 `ProfileResultAttribute.cs` 的新类文件，并用它来定义清单 16-27 中所示的类。

*清单 16-27. 一个简单的结果筛选器*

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
                    string.Format("<div>Result elapsed time: {0}</div>",
                        timer.Elapsed.TotalSeconds));
        }
    }
}
```

此结果筛选器是我们在上一节中创建的操作筛选器的补充，用于测量执行结果所花费的时间。你可以在清单 16-28 中看到我们如何将此新筛选器应用于 `Home` 控制器。

*清单 16-28. 将结果筛选器应用于 Home 控制器*

```
...
[ProfileAction]
[ProfileResult]
public string FilterTest() {
    return "This is the ActionFilterTest action";
}
...
```

图 16-9 显示了启动应用程序并导航到 `/Home/FilterTest` URL 的效果。你可以看到两个筛选器都向发送到浏览器的响应中添加了数据——结果筛选器的输出当然会显示在操作方法结果之后，因为 MVC 框架只有在结果被妥善处理后才能执行 `OnResultExecuted` 方法——在本例中，这意味着将一个 `string` 值插入到结果中。

![Image](img/9781430242369_Fig16-09.jpg)

*图 16-9. 应用结果筛选器的效果*



### 使用内置的操作与结果筛选器类

MVC 框架包含一个可用于创建操作筛选器和结果筛选器的内置类。这个名为 `ActionFilterAttribute` 的类如清单 16-29 所示。

*清单 16-29\. `ActionFilterAttribute` 类*

```
public abstract class ActionFilterAttribute : FilterAttribute, IActionFilter,
    IResultFilter{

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

使用此类唯一的好处是，你无需重写并实现那些你不打算使用的方法——除此之外，与直接实现筛选器接口相比，它并无其他优势。

为了演示 `ActionFilterAttribute` 类的使用，我们在示例项目的 `Infrastructure` 文件夹中添加了一个名为 `ProfileAllAttribute.cs` 的新类文件，并用它来定义清单 16-30 中所示的类。

*清单 16-30\. 使用 `ActionFilterAttribute` 类*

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
                    string.Format("<div>Total elapsed time: {0}</div>",
                        timer.Elapsed.TotalSeconds));
        }
    }
}
```

`ActionFilterAttribute` 类实现了 `IActionFilter` 和 `IResultFilter` 接口，这意味着 MVC 框架会将派生类视为这两种类型的筛选器，即使并非所有方法都被重写。在我们的示例中，我们只实现了 `IActionFilter` 接口中的 `OnActionExecuting` 方法和 `IResultFilter` 接口中的 `OnResultExecuted` 方法，这使我们能够延续性能分析的主题，并将操作方法执行和结果处理作为一个整体来测量耗时。清单 16-31 展示了我们如何将此筛选器应用于 `Home` 控制器。

*清单 16-31\. 将筛选器应用于 `Home` 控制器*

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

如果你启动应用程序并导航到 `/Home/FilterTest` 方法，就能看到所有这些筛选器的效果。图 16-10 显示了结果。

![Image](img/9781430242369_Fig16-10.jpg)

*图 16-10\. 添加 `ProfileAll` 筛选器的效果*

### 使用其他筛选器功能

前面的示例为你提供了有效使用筛选器所需的所有信息。在接下来的章节中，我们将向你展示一些高级的 MVC 框架筛选功能，这些功能很有趣，但使用并不广泛。

#### 无特性筛选

使用筛选器的常规方法是应用特性，正如我们在前面章节中所演示的那样。然而，还有一种替代方案——`Controller` 类实现了 `IAuthorizationFilter`、`IActionFilter`、`IResultFilter` 和 `IExceptionFilter` 接口。它还为你已经见过的每个 `On`*`XXX`* 方法（例如 `OnAuthorization` 和 `OnException`）提供了空的 `virtual` 实现。在清单 16-32 中，我们更新了 `Home` 控制器以使用此功能，并创建了一个自我性能分析的控制器类。

*清单 16-32\. 使用控制器筛选器方法*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using Filters.Infrastructure;
using System.Diagnostics;

namespace Filters.Controllers {
    public class HomeController : Controller {
        private Stopwatch timer;

        [Authorize(Users = "adam, steve, jacqui", Roles = "admin")]
        public string Index() {
            return "This is the Index action on the Home controller";
        }

        [HandleError(ExceptionType = typeof(ArgumentOutOfRangeException),
            View = "RangeError")]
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

        protected override void OnResultExecuted(ResultExecutedContext filterContext) {
            timer.Stop();
            filterContext.HttpContext.Response.Write(
                string.Format("<div>Total elapsed time: {0}</div>",
                timer.Elapsed.TotalSeconds));
        }
    }
}
```

我们已经从 `FilterTest` 操作方法中移除了筛选器，因为它们不再需要——`Home` 控制器会为任何操作方法向响应中添加性能分析信息。图 16-11 显示了启动应用程序并导航到 `/Home/RangeTest/200` URL 的效果，该 URL 指向 `RangeTest` 操作，但不会触发我们为演示 `HandleError` 筛选器而设置的异常。

![Image](img/9781430242369_Fig16-11.jpg)

*图 16-11\. 直接在控制器中实现筛选器方法的效果*

当你创建一个基类，并且项目中多个控制器都派生自该类时，这种技术最为有用。筛选的整个意义在于将应用程序*各处*所需的代码放在一个可重用的位置，因此在一个不会用作控制器基类的类中使用这些方法意义不大。

![Image](img/square.jpg) **提示** 在我们的项目中，我们更倾向于使用特性。我们喜欢将控制器逻辑与筛选器逻辑分离。如果你正在寻找一种将筛选器应用于所有控制器的方法，请继续阅读，了解如何使用全局筛选器来实现这一点。



#### 使用全局筛选器

全局筛选器会应用于应用程序中所有控制器的所有操作方法。我们通过 `App_Start/FilterConfig.cs` 文件中定义的 `RegisterGlobalFilters` 方法，将常规筛选器转变为全局筛选器。清单 16-33 展示了如何将我们在清单 16-30 中创建的 `ProfileAll` 筛选器更改为全局筛选器。

*清单 16-33. 在 FilterConfig.cs 文件中创建全局筛选器*

```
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

`RegisterGlobalFilters` 方法从 `Global.asax` 文件中的 `Application_Start` 方法调用，这确保了当 MVC 应用程序启动时，全局筛选器会被注册。

![Image](img/square.jpg) **注意** Visual Studio 创建的默认 `RegisterGlobalFilters` 方法中的第一条语句设置了默认的 MVC 异常处理策略。当出现未处理的异常时，这将呈现 `/Views/Shared/Error.cshtml` 视图。默认情况下，此异常处理策略在开发环境中是禁用的。请参阅本章后面的“创建异常筛选器”部分，了解如何在 `Web.config` 文件中启用它。

`RegisterGlobalFilters` 方法的参数是一个 `GlobalFilterCollection`。你可以使用 `Add` 方法注册全局筛选器，如下所示：

```
filters.Add(new ProfileAllAttribute());
```

请注意，你必须使用完整的类名（`ProfileAllAttribute`）来引用筛选器，而不是将其作为特性应用时使用的短名称（`ProfileAll`）。一旦你这样注册了一个筛选器，它将应用于每一个操作方法。

为了演示全局筛选器，我们创建了一个名为 `Customer` 的新控制器，如清单 16-34 所示。我们创建了一个新控制器，因为我们想使用在前面任何小节中都没有应用过筛选器的代码。

*清单 16-34. Customer 控制器*

```
using System.Web.Mvc;

namespace Filters.Controllers {
    public class CustomerController : Controller {

        public string Index() {
            return "This is the Customer controller";
        }
    }
}
```

这是一个非常简单的控制器，其 `Index` 操作返回一个 `string`。图 16-12 展示了全局筛选器的效果，我们通过启动应用程序并导航到 `/Customer` URL 来获得此效果。即使我们没有直接将筛选器应用于控制器，全局筛选器也会添加图中所示的分析信息。

![Image](img/9781430242369_Fig16-12.jpg)

*图 16-12. 全局筛选器的效果*

#### 排序筛选器执行顺序

我们已经解释过，筛选器是按类型执行的。顺序是授权筛选器、操作筛选器，然后是结果筛选器。如果出现未处理的异常，框架会在任何阶段执行你的异常筛选器。然而，在每个类型类别中，你可以控制各个筛选器的使用顺序。

清单 16-35 展示了一个名为 `SimpleMessageAttribute` 的简单操作筛选器类，我们将其添加到 `Infrastructure` 文件夹中，以演示排序筛选器执行顺序。

*清单 16-35. 一个简单的操作筛选器*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace Filters.Infrastructure {

    [AttributeUsage(AttributeTargets.Method, AllowMultiple=true)]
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

当调用 `OnActionExecuting` 和 `OnActionExecuted` 方法时，此筛选器会向响应写入一条消息，其中部分内容通过 `Message` 属性指定。

我们可以将多个此筛选器的实例应用于一个操作方法，如清单 16-36 所示（注意，在 `AttributeUsage` 特性中，我们将 `AllowMultiple` 属性设置为 `true`）。

*清单 16-36. 将多个筛选器应用于一个操作*

```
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

我们创建了两个具有不同消息的筛选器：第一个的消息为 `A`，另一个的消息为 `B`。我们本可以使用两个不同的筛选器，但这种方法使我们能够创建一个更简单的示例。当你运行应用程序并导航到 `/Customer` URL 时，你会看到如图 16-13 所示的结果。

![Image](img/9781430242369_Fig16-13.jpg)

*图 16-13. 同一操作方法上的多个筛选器*

当我们运行此示例时，MVC 框架先执行 `A` 筛选器，后执行 `B` 筛选器，但顺序也可能反过来。MVC 框架不保证任何特定的顺序或执行方式。大多数情况下，顺序并不重要。当顺序确实重要时，你可以使用 `Order` 属性，如清单 16-37 所示。

*清单 16-37. 在筛选器中使用 Order 属性*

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

`Order` 参数接受一个 `int` 值，MVC 框架按升序执行筛选器。在清单中，我们给 `B` 筛选器赋予了最低的值，因此框架会先执行它，如图 16-14 所示。

![Image](img/9781430242369_Fig16-14.jpg)

*图 16-14. 指定筛选器执行顺序*

![Image](img/square.jpg) **注意** 请注意，`OnActionExecuting` 方法按照我们指定的顺序执行，但 `OnActionExecuted` 方法则按相反顺序执行。MVC 框架在执行操作方法之前会构建一个筛选器堆栈，然后在之后展开该堆栈。这种展开行为无法更改。

如果我们没有为 `Order` 属性指定值，它会被赋予默认值 `-1`。这意味着，如果你混合使用筛选器，使得一些筛选器具有 `Order` 值而另一些没有，那么没有这些值的筛选器将首先执行，因为它们具有最低的 `Order` 值。

如果多个相同类型（例如，操作筛选器）的筛选器具有相同的 `Order` 值（例如 `1`），那么 MVC 框架会根据筛选器的应用位置来确定执行顺序。全局筛选器首先执行，然后是应用于控制器类的筛选器，最后是应用于操作方法的筛选器。

![Image](img/square.jpg) **注意** 异常筛选器的执行顺序是相反的。如果异常筛选器以相同的 `Order` 值应用于控制器和操作方法，则操作方法上的筛选器将首先执行。具有相同 `Order` 值的全局异常筛选器最后执行。



### 使用内置筛选器

MVC 框架提供了一些内置筛选器，我们在表 16-9 中进行了描述。

![Image](img/tab_16_9.jpg)

其中大部分内容已在本书其他部分介绍过。然而，有两个筛选器——`RequireHttps` 和 `OutputCache`——并不适合归入其他章节，因此我们将在此处说明它们的用法。

#### 使用 RequireHttps 筛选器

`RequireHttps` 筛选器允许你强制对操作使用 HTTPS 协议。它会将用户的浏览器重定向到同一操作，但使用 `https://` 协议前缀。

你可以重写 `HandleNonHttpsRequest` 方法，以便在收到非安全请求时创建自定义行为。此筛选器仅适用于 `GET` 请求。如果以这种方式重定向 `POST` 请求，表单数据值将会丢失。

![Image](img/square.jpg) **注意** 如果在使用 `RequireHttps` 筛选器时难以控制筛选器的执行顺序，这是因为它是一个授权筛选器，而非操作筛选器。有关不同类型筛选器排序方式的详细信息，请参阅本章前面的“筛选器执行顺序”一节。

#### 使用 OutputCache 筛选器

`OutputCache` 筛选器告知 MVC 框架缓存操作方法输出的内容，以便相同的内容可以重复用于服务对同一 URL 的后续请求。缓存操作输出可以显著提升性能，因为避免了处理请求所需的大部分耗时活动（例如查询数据库）。当然，缓存的缺点是你只能对所有请求生成完全相同的响应，这并不适用于所有操作方法。

`OutputCache` 筛选器使用核心 ASP.NET 平台的输出缓存功能。如果你曾在 Web Forms 应用程序中使用过输出缓存，那么你会熟悉其配置选项。

`OutputCache` 筛选器可以通过影响 `Cache-Control` 标头中发送的值来控制客户端缓存。表 16-10 显示了你可以为此筛选器设置的参数。

![Image](img/tab_16_10.jpg)
![Image](img/tab_16_10a.jpg)

`OutputCache` 筛选器的一个优秀特性是你可以将其应用于子操作。*子操作* 是通过使用 `Html.Action` 辅助方法从视图中调用的。这允许你选择性地缓存响应的某些部分，而其他部分则动态生成。我们将在第 18 章中全面讨论子操作，但清单 16-38 通过一个名为 `SelectiveCache` 的新控制器提供了一个简单演示。

*清单 16-38. SelectiveCache 控制器*

```
using System;
using System.Web.Mvc;

namespace Filters.Controllers {
    public class SelectiveCacheController : Controller {
        public ActionResult Index() {
            Response.Write("操作方法正在运行：" + DateTime.Now);
            return View();
        }

        [OutputCache(Duration = 30)]
        public ActionResult ChildAction() {
            Response.Write("子操作方法正在运行：" + DateTime.Now);
            return View();
        }
    }
}
```

清单 16-38 中的控制器定义了两个操作方法：

- `ChildAction` 方法应用了 `OutputCache` 筛选器。这是我们将从视图中调用的操作方法。
- `Index` 操作方法将是父操作。

两个操作方法都将它们执行的时间写入 `Response` 对象。清单 16-39 显示了 `Index.cshtml` 视图（与 `Index` 操作方法关联）。

*清单 16-39. 调用缓存子操作的视图*

```
@{
    ViewBag.Title = "Index";
}

<h2>这是主操作视图</h2>

@Html.Action("ChildAction")
```

你可以看到我们在视图末尾调用了 `ChildAction` 方法。`ChildAction` 方法的视图如清单 16-40 所示。

*清单 16-40. ChildAction.cshtml 视图*

```
@{
    Layout = null;
}

<h4>这是子操作视图</h4>
```

启动应用程序并导航到 `/SelectiveCache` URL。第一次执行此操作时，你会看到父操作和子操作在其响应中包含的消息中报告了相同的时间。如果你重新加载页面（或使用不同的浏览器导航到同一 URL），你会看到父操作报告的时间发生变化，但子操作的时间保持不变。这告诉我们，我们看到的是来自原始调用的缓存输出，如图 16-15 所示。

![Image](img/9781430242369_Fig16-15.jpg)

*图 16-15. 缓存子操作的效果*

![Image](img/square.jpg) **提示** 你可能需要额外刷新页面一次，缓存才会开始生效——这是 MVC 框架应用程序首次启动时视图编译方式的一个方面（我们将在第 18 章中解释）。

### 总结

在本章中，你了解了如何将处理横切关注点的逻辑封装为筛选器。我们向你展示了可用的不同种类的筛选器以及如何实现每一种筛选器。你了解了如何将筛选器作为属性应用于控制器和操作方法，以及如何将它们作为全局筛选器应用。筛选器是一种扩展请求处理逻辑的方法，而无需将该逻辑包含在操作方法中。在下一章中，我们将向你展示如何更改和扩展 MVC 框架处理控制器的方式。

## 第 17 章

![Image](img/3squ.jpg)

## 控制器扩展性

在本章中，我们将向你展示一些用于处理控制器的高级 MVC 特性。我们首先探讨请求处理管道中导致操作方法执行的部分，并演示我们可以控制此过程的不同方式。图 17-1 显示了组件之间的基本控制流。

![Image](img/9781430242369_Fig17-01.jpg)

*图 17-1. 调用操作方法*

本章前半部分的重点是*控制器工厂*和*操作调用器*。这些组件的名称暗示了它们的用途。控制器工厂负责创建控制器实例以服务请求，而操作调用器负责查找并调用控制器类中的操作方法。MVC 框架包含了这两个组件的默认实现，我们将向你展示如何配置它们以控制其行为。我们还将向你展示如何完全替换这些组件并使用自定义逻辑。



### 创建示例项目

在本章中，我们使用`Empty`模板选项创建了一个名为`ControllerExtensibility`的新 MVC 项目。我们需要一些简单的控制器来配合本章内容，以便演示各种可用的扩展性功能。为了进行设置，我们在`Models`文件夹中创建了`Result.cs`文件，并用它定义了清单 17-1 中所示的`Result`类。

*清单 17-1. Result 模型对象*

```
namespace ControllerExtensibility.Models {
    public class Result {
        public string ControllerName { get; set; }
        public string ActionName { get; set; }
    }
}
```

下一步是创建`/Views/Shared`文件夹，并添加一个名为`Result.cshtml`的新视图。这是我们控制器类中所有操作方法都将渲染的视图，你可以在清单 17-2 中看到该文件的内容。

*清单 17-2. Result.cshtml 文件的内容*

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

该视图使用我们在清单 17-1 中定义的`Result`类作为其模型，并简单地显示`ControllerName`和`ActionName`属性的值。最后，我们需要创建一些基本的控制器。清单 17-3 展示了`Product`控制器。

*清单 17-3. Product 控制器*

```
using ControllerExtensibility.Models;
using System.Web.Mvc;

namespace ControllerExtensibility.Controllers {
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
}
```

清单 17-4 展示了`Customer`控制器。

*清单 17-4. Customer 控制器*

```
using ControllerExtensibility.Models;
using System.Web.Mvc;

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

我们的控制器除了通过`Result.cshtml`视图报告它们已被调用之外，没有执行任何有用的操作。本章只需要这些内容，本章主要讨论 MVC 框架如何允许我们自定义控制器和操作的管理方式。

### 创建自定义控制器工厂

与 MVC 框架的许多部分一样，理解控制器工厂工作原理的最佳方式是创建一个自定义实现。我们不建议你在实际项目中这样做，因为通过扩展内置工厂来创建自定义行为有更简单的方法——但这是演示 MVC 框架如何创建控制器实例的好方法。控制器工厂由`IControllerFactory`接口定义，如清单 17-5 所示。

*清单 17-5. IControllerFactory 接口*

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

在接下来的章节中，我们将创建一个简单的自定义控制器工厂，并逐步介绍我们对`IControllerFactory`接口中每个方法的实现。我们创建了一个`Infrastructure`文件夹，并在其中新建了一个名为`CustomControllerFactory.cs`的类文件。你可以在清单 17-6 中看到我们定义的自定义控制器工厂。

*清单 17-6. CustomControllerFactory.cs 文件的内容*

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

该接口中最重要的方法是`CreateController`，当 MVC 框架需要控制器来处理请求时会调用它。该方法的参数是一个`RequestContext`对象（允许工厂检查请求的详细信息）和一个字符串（包含来自路由 URL 的`controller`值）。`RequestContext`类定义了表 17-1 中描述的属性。

![Image](img/tab_17_1.jpg)

我们不建议以这种方式创建自定义控制器的原因之一是，在 Web 应用程序中查找控制器类并实例化它们非常复杂——你需要能够动态且一致地定位控制器，并处理各种潜在问题，例如消除不同命名空间中同名类的歧义、构造函数异常以及更多其他问题。



#### 自定义控制器工厂

在我们的示例项目中只有两个控制器，我们将直接实例化它们，这意味着将类名硬编码到控制器工厂中——这对于真实项目来说显然不是一个好主意。

`CreateController`方法的目的是创建能够处理当前请求的控制器类实例。对于如何实现这一点没有限制——唯一的规则是必须返回一个实现`IController`接口的对象作为方法结果。

本书中到目前为止你所看到的约定之所以存在，是因为默认控制器工厂就是这样编写的。例如，我们在代码中实现了其中一个约定——当我们收到对控制器的请求时，我们将`Controller`附加到类名上，这样对`Product`的请求就会导致实例化`ProductController`类。

在编写控制器工厂时，你可以自由遵循 MVC 框架约定，也可以抛弃它们并创建自己的约定以满足项目需求。我们认为仅仅为了约定而创建自己的约定并不明智，但了解 MVC 框架的灵活性是很有用的。

#### 处理回退控制器

自定义控制器工厂必须从`CreateController`方法返回一个实现`IController`接口的结果——否则，将向用户显示错误。这意味着当正在处理的请求没有针对项目中的任何控制器时，你需要有一个回退方案。你可以创建任何策略来处理这种情况：例如，可以定义一个呈现错误消息的特殊控制器，或者像我们一样将请求映射到一个已知存在的控制器类。

当我们收到一个不映射到项目中任何一个控制器的请求时，我们会定位到`ProductController`类。在真实项目中这可能不是最有用的做法，但它演示了控制器工厂在如何解释请求方面具有完全的灵活性。然而，你确实需要了解 MVC 框架中其他点的运作方式。

默认情况下，MVC 框架根据路由数据中的`controller`值来选择视图，而不是根据控制器类的名称。因此，在我们的示例中，如果我们希望回退方案能够与按控制器名称组织的约定视图配合使用，我们需要更改`controller`路由属性的值，如下所示：

`requestContext.RouteData.Values["controller"] = "Product";`

这一更改将导致 MVC 框架搜索与回退控制器关联的视图，而不是用户请求的控制器。

这里有两个重要点：第一，控制器工厂不仅负责将请求匹配到控制器，还可以*更改*请求以改变请求处理管道中后续步骤的行为。这是非常强大的功能，也是 MVC 框架的一个关键特性。

第二点，虽然你可以在控制器工厂中自由遵循任何你想要的约定，但你仍然需要了解 MVC 框架其他部分的约定——而且，由于这些其他组件也可以被自定义代码替换（正如我们在第 18 章中为视图演示的那样），尽可能多地遵循约定是有意义的，以便组件可以独立于彼此进行开发和使用。

#### 实例化控制器类

关于如何实例化控制器类没有规则，但最佳实践是使用我们在第 6 章中介绍的依赖解析器。这允许你将自定义控制器工厂专注于将请求映射到控制器类，而将依赖注入等问题留给整个应用程序单独处理。你可以看到我们如何使用`DependencyResolver`类来创建控制器实例：

`return targetType == null ? null :`
`(IController)DependencyResolver.Current.GetService(targetType);`

静态属性`DependencyResolver.Current`返回一个`IDependencyResolver`接口的实现，该接口定义了`GetService`方法。你向此方法传递一个`System.Type`对象，并返回其实例。有一个强类型的`GetService`方法版本，但由于我们事先不知道要处理的类型，我们必须使用返回`Object`的版本，然后显式转换为`IController`。

![Image](img/square.jpg) 提示 我们没有检查从`GetService`方法返回的对象是否真的是`IController`的实现，但在真实项目中这样做是个好主意——特别是如果有其他开发人员将创建你试图实例化的类时。

#### 实现其他接口方法

`IControllerFactory`接口中还有另外两个方法：

> *   `GetControllerSessionBehavior`方法由 MVC 框架用于确定是否应为控制器维护会话数据。我们将在本章后面的“使用无会话控制器”部分中回到这一点。
> *   `ReleaseController`方法在`CreateController`方法创建的控制器对象不再需要时被调用。在我们的实现中，我们检查该类是否实现了`IDisposable`接口。如果是，我们调用`Dispose`方法来释放任何可以释放的资源。

我们对`GetControllerSessionBehaviour`和`ReleaseController`方法的实现适用于大多数项目，并且可以直接使用（尽管你应该阅读本章后面关于无会话控制器的部分，以确保你理解可用的选项）。

#### 注册自定义控制器工厂

我们通过`ControllerBuilder`类告诉 MVC 框架使用我们的自定义控制器工厂。你需要在应用程序启动时注册自定义控制器工厂，这意味着使用`Global.asax.cs`文件中的`Application_Start`方法，如清单 17-7 所示。

*清单 17-7. 注册自定义控制器工厂*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Http;
using System.Web.Mvc;
using System.Web.Routing;
using ControllerExtensibility.Infrastructure;

namespace ControllerExtensibility {

    public class MvcApplication : System.Web.HttpApplication {
        protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();

            WebApiConfig.Register(GlobalConfiguration.Configuration);
            FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
            RouteConfig.RegisterRoutes(RouteTable.Routes);

            ControllerBuilder.Current.SetControllerFactory(new
            CustomControllerFactory());
        }
    }
}
```

一旦控制器工厂被注册，它将负责处理应用程序接收的所有请求。你可以通过启动应用程序来查看自定义工厂的效果——浏览器将请求根 URL，路由系统会将其映射到`Home`控制器。我们的自定义工厂将通过创建`ProductController`类的实例来处理对`Home`控制器的请求，这将产生如图 17-2 所示的结果。

![Image](img/9781430242369_Fig17-02.jpg)

*图 17-2. 使用自定义控制器工厂*



### 使用内置控制器工厂

我们展示了如何创建自定义控制器工厂，因为这是演示控制器工厂功能和作用最有效的方式。然而，对于大多数应用程序来说，名为 `DefaultControllerFactory` 的内置控制器工厂类已经足够完善。当它收到来自路由系统的请求时，该工厂会查看路由数据以找到 `controller` 属性的值（我们在第 13 章中介绍过），并尝试在 Web 应用程序中查找满足以下条件的类：

> *   该类必须是 `public` 的。
> *   该类必须是具体类（不能是 `abstract` 的）。
> *   该类*不能*包含泛型参数。
> *   类名必须以 `Controller` 结尾。
> *   该类必须实现 `IController` 接口。

`DefaultControllerFactory` 类会在应用程序中维护一个此类类的列表，这样它就不需要在每次请求到达时都执行搜索。如果找到合适的类，则会使用控制器激活器创建一个实例（我们将在接下来的“自定义 DefaultControllerFactory 控制器创建”部分中回到这一点），至此控制器的任务就完成了。如果没有匹配的控制器，则请求无法进一步处理。

请注意 `DefaultControllerFactory` 类是如何遵循“约定优于配置”模式的。你无需在配置文件中注册控制器，因为工厂会为你找到它们。你只需要创建满足工厂查找条件的类即可。

如果你想创建自定义的控制器工厂行为，可以配置默认工厂的设置或重写某些方法。这样，你就能在有用的“约定优于配置”行为基础上进行构建，而无需重新创建它——我们之前提到过，这项任务相当复杂且痛苦。在接下来的章节中，我们将向你展示定制控制器创建的不同方法。

#### 命名空间优先级

在第 14 章中，我们展示了如何在创建路由时为一个或多个命名空间设置优先级。这是为了解决控制器歧义问题，即控制器类名称相同但位于不同命名空间的情况。处理命名空间列表并为其设置优先级的是 `DefaultControllerFactory`。

![图片](img/square.jpg) **提示** 全局优先级会被特定路由的优先级覆盖。这意味着你可以定义全局策略，然后根据需要调整单个路由。有关为单个路由指定命名空间的详细信息，请参阅第 14 章。

如果你的应用程序包含大量路由，那么全局指定优先级命名空间会更方便，这样它们就会应用于所有路由。清单 17-8 展示了如何在 `Global.asax` 文件的 `Application_Start` 方法中执行此操作（我们将这些语句放在此处，但如果你愿意，也可以使用 `App_Start` 文件夹中的 `RouteConfig.cs` 文件）。

*清单 17-8. 全局命名空间优先级*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Http;
using System.Web.Mvc;
using System.Web.Routing;
using ControllerExtensibility.Infrastructure;

namespace ControllerExtensibility {

    public class MvcApplication : System.Web.HttpApplication {
        protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();

            WebApiConfig.Register(GlobalConfiguration.Configuration);
            FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
            RouteConfig.RegisterRoutes(RouteTable.Routes);

            ControllerBuilder.Current.DefaultNamespaces.Add("MyControllerNamespace");
            ControllerBuilder.Current.DefaultNamespaces.Add("MyProject.*");
        }
    }
}
```

我们使用静态方法 `ControllerBuilder.Current.DefaultNamespaces.Add` 来添加应优先考虑的命名空间。添加命名空间的顺序并不表示任何搜索顺序或相对优先级——所有通过 `Add` 方法定义的命名空间都被同等对待，其优先级是相对于那些未通过 `Add` 方法指定的命名空间而言的。这意味着，如果在 `Add` 方法定义的命名空间中找不到合适的控制器类，控制器工厂将搜索整个应用程序。

![图片](img/square.jpg) **提示** 请注意，我们在清单 17-8 中以粗体显示的第二条语句中使用了星号字符（`*`）。这允许我们指定控制器工厂应在 `MyProject` 命名空间及其包含的任何子命名空间中查找。虽然这看起来像正则表达式语法，但并非如此；你可以用 `.*` 结尾命名空间，但不能在 `Add` 方法中使用任何其他正则表达式语法。

#### 自定义 DefaultControllerFactory 控制器实例化

有多种方法可以自定义 `DefaultControllerFactory` 类实例化控制器对象的方式。到目前为止，自定义控制器工厂最常见的原因是为了添加对依赖注入（DI）的支持。有几种不同的方法可以实现这一点。最合适的技术取决于你在应用程序其他部分使用 DI 的方式。

##### 使用依赖解析器

如果存在可用的依赖解析器，`DefaultControllerFactory` 类将使用它来创建控制器。我们在第 6 章中介绍了依赖解析器，并向你展示了我们的 `NinjectDependencyResolver` 类，该类实现了 `IDependencyResolver` 接口以提供 Ninject DI 支持。在本章前面创建我们自己的自定义控制器工厂时，我们也演示了如何使用 `DependencyResolver` 类。

`DefaultControllerFactory` 将调用 `IDependencyResolver.GetService` 方法来请求控制器实例，这为你提供了解析和注入任何依赖项的机会。



### 使用控制器激活器

你也可以通过创建*控制器激活器*将依赖注入引入控制器。你需要实现 `IControllerActivator` 接口来创建此激活器，如清单 17-9 所示。

*清单 17-9\. IControllerActivator 接口*

```
namespace System.Web.Mvc {
    using System.Web.Routing;

    public interface IControllerActivator {
        IController Create(RequestContext requestContext, Type controllerType);
    }
}
```

该接口包含一个名为 `Create` 的方法，该方法接收一个描述请求的 `RequestContext` 对象和一个指定应实例化哪个控制器类的 `Type`。清单 17-10 展示了该接口的一个简单实现。

*清单 17-10\. 实现 IControllerActivator 接口*

```
using ControllerExtensibility.Controllers;
using System;
using System.Web.Mvc;
using System.Web.Routing;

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

我们的 `IControllerActivator` 实现非常简单——如果请求的是 `ProductController` 类，它会返回一个 `CustomerController` 类的实例。在实际项目中你不会想这样做，但这演示了如何使用 `IControllerActivator` 接口在控制器工厂和依赖解析器之间拦截请求。

要使用自定义激活器，我们需要将实现类的实例传递给 `DefaultControllerFactory` 构造函数，并在 `Global.asax` 文件的 `Application_Start` 方法中注册结果，如清单 17-11 所示。

*清单 17-11\. 注册自定义激活器*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Http;
using System.Web.Mvc;
using System.Web.Routing;
using ControllerExtensibility.Infrastructure;

namespace ControllerExtensibility {

    public class MvcApplication : System.Web.HttpApplication {
        protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();

            WebApiConfig.Register(GlobalConfiguration.Configuration);
            FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
            RouteConfig.RegisterRoutes(RouteTable.Routes);

            ControllerBuilder.Current.SetControllerFactory(new
            DefaultControllerFactory(new CustomControllerActivator()));
        }
    }
}
```

启动应用程序并导航到 `/Product` URL 时，你可以看到自定义激活器的效果。路由将定位到 `Product` 控制器，`DefaultControllerFactory` 会要求激活器实例化 `ProductController` 类——但我们的激活器拦截了这个请求，转而创建了一个 `CustomerController` 类的实例。你可以在图 17-3 中看到结果。

![Image](img/9781430242369_Fig17-03.jpg)

*图 17-3\. 使用自定义控制器激活器拦截实例化请求*

### 重写 DefaultControllerFactory 方法

你可以重写 `DefaultControllerFactory` 类中的方法来自定义控制器的创建过程。表 17-2 描述了三个可重写的方法，每个方法扮演的角色略有不同。

![Image](img/tab_17_2.jpg)

### 创建自定义操作调用器

一旦控制器工厂创建了类的实例，框架就需要一种在该实例上调用操作方法的方式。如果你的控制器派生自 `Controller` 类，那么这将是*操作调用器*的职责，这也是本节的主题。

![Image](img/square.jpg) **提示** 如果你直接从 `IController` 接口创建控制器，那么你需要自己负责执行操作——关于创建控制器的两种方法的详细信息，请参见第 15 章。操作调用器是 `Controller` 类中包含的功能的一部分。

操作调用器实现了 `IActionInvoker` 接口，如清单 17-12 所示。

*清单 17-12\. IActionInvoker 接口*

```
namespace System.Web.Mvc {

    public interface IActionInvoker {

        bool InvokeAction(ControllerContext controllerContext, string actionName);
    }
}
```

该接口只有一个成员：`InvokeAction`。参数是一个 `ControllerContext` 对象（我们在第 15 章中描述过）和一个包含要调用操作名称的字符串。返回值是一个 `bool`。返回 `true` 表示找到并调用了该操作。返回 `false` 表示控制器没有匹配的操作。

请注意，在此描述中我们并未使用*方法*一词。操作与方法之间的关联并非强制性的。尽管这是内置操作调用器采用的方法，但你可以自由选择任何方式处理操作。清单 17-13 展示了采用不同方法的 `IActionInvoker` 接口实现。

*清单 17-13\. 自定义操作调用器*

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

这个操作调用器不关心控制器类中的方法。实际上，它自己处理操作。如果请求的是 `Index` 操作，调用器会直接将消息写入 `Response`。如果请求的是任何其他操作，则返回 `false`，这会导致向用户显示 `404—未找到` 错误。

与控制器关联的操作调用器通过 `Controller.ActionInvoker` 属性获取。这意味着同一应用程序中的不同控制器可以使用不同的操作调用器。为了演示这一点，我们向示例项目添加了一个名为 `ActionInvoker` 的新控制器，其定义见清单 17-14。

*清单 17-14\. 在控制器中使用自定义操作调用器*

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

此控制器中没有操作方法。它依赖操作调用器来处理请求。启动应用程序并导航到 `/ActionInvoker/Index` URL 即可看到其工作原理。自定义操作调用器将生成如图 17-4 所示的响应。如果你导航到针对同一控制器上任何其他操作的 URL，则会看到 404 错误页面。

![Image](img/9781430242369_Fig17-04.jpg)

*图 17-4\. 自定义操作调用器的效果*



我们并不建议你实现自己的动作调用器。而且，如果你确实要这样做，我们也不建议你遵循这种方法。为什么？首先，内置支持具有一些非常有用的特性，你很快就会看到。其次，我们的示例存在一些问题：缺乏可扩展性、职责分离不佳，以及缺乏对任何视图的支持。但这个示例展示了 MVC 框架是如何组合在一起的，并再次证明了请求处理管道的几乎每个方面都可以被自定义或完全替换。

### 使用内置动作调用器

内置动作调用器，即`ControllerActionInvoker`类，拥有一些非常复杂的技术来将请求匹配到动作。并且，与我们上一节中的实现不同，默认的动作调用器对方法进行操作。

要符合动作的资格，一个方法必须满足以下条件：

> *   该方法必须是`public`。
> *   该方法必须*不*是`static`。
> *   该方法必须*不*存在于`System.Web.Mvc.Controller`或其任何基类中。
> *   该方法必须*不*具有特殊名称。

前两个条件很简单。对于下一个条件，排除任何存在于`Controller`类或其基类中的方法，意味着像`ToString`和`GetHashCode`这样的方法被排除——以及实现`IController`接口的方法。这是合理的，因为我们不希望将控制器的内部工作暴露给外部世界。最后一个条件意味着构造函数、属性和事件访问器被排除——实际上，任何具有来自`System.Reflection.MethodBase`的`IsSpecialName`标志的类成员都不会被用来处理动作。

![Image](img/square.jpg) **注意** 具有泛型参数的方法（例如`MyMethod<T>()`）满足所有条件，但如果你尝试调用这样的方法来处理请求，MVC 框架将抛出异常。

默认情况下，`ControllerActionInvoker`会查找与请求的动作同名的方法。因此，例如，如果路由系统产生的`action`值是`Index`，那么`ControllerActionInvoker`将查找一个名为`Index`且符合动作条件的方法。如果找到这样的方法，它将被调用来处理请求。这种行为在绝大多数情况下正是你想要的，但正如你所料，MVC 框架提供了一些机会来微调这个过程。

#### 使用自定义动作名称

通常，动作方法的名称决定了它所代表的动作。`Index`动作方法服务于对`Index`动作的请求。你可以使用`ActionName`属性覆盖此行为，我们已将其应用于`Customer`控制器，如清单 17-15 所示。

*清单 17-15. 使用自定义动作名称*

```
using ControllerExtensibility.Models;
using System.Web.Mvc;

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

在此清单中，我们将属性应用于`List`方法，传入参数值`Enumerate`。当动作调用器收到对`Enumerate`动作的请求时，它将使用`List`方法来服务该请求。

你可以通过启动应用程序并导航到`/Customer/Enumerate` URL 来查看`ActionName`属性的效果。你可以看到浏览器在图 17-5 中显示的结果来自`List`方法。

![Image](img/9781430242369_Fig17-05.jpg)

*图 17-5. `ActionName`属性的效果*

应用该属性会覆盖动作的名称。这意味着直接针对`List`方法的 URL 将不再有效，如图 17-6 所示。

![Image](img/9781430242369_Fig17-06.jpg)

*图 17-6. 在应用了`ActionName`属性后，使用方法名称作为动作*

你可能希望以这种方式覆盖方法名称，主要有两个原因：

> *   你可以接受一个在 C#中不合法的动作名称（例如，`[ActionName("User-Registration")]`）。
> *   如果你希望有两个不同的 C#方法，它们接受相同的参数集并应处理相同的动作名称，但针对不同的 HTTP 请求类型（例如，一个带有`[HttpGet]`，另一个带有`[HttpPost]`），你可以给这些方法不同的 C#名称以满足编译器，然后使用`[ActionName]`将它们都映射到同一个动作名称。

使用此属性时出现的一个奇怪现象是，Visual Studio 会在“添加视图”对话框中使用原始方法名称。因此，如果你右键单击`List`方法并选择“添加视图”，你会看到如图 17-7 所示的对话框。

![Image](img/9781430242369_Fig17-07.jpg)

*图 17-7. Visual Studio 未检测到`ActionName`属性*

这是一个问题，因为 MVC 框架将根据动作名称查找默认视图，在我们的示例中，该名称是由属性定义的`List`。为使用`ActionName`属性的动作方法创建默认视图时，你必须确保名称与属性值匹配，而不是与 C#方法名称匹配。



#### 使用操作方法选择

控制器中经常会出现多个同名操作方法的情况。这可能是由于存在多个参数不同的方法，或者是因为使用了 `ActionName` 特性，使得多个方法代表同一个操作。

在这些情况下，MVC 框架需要一些帮助来选择处理请求的适当操作。实现这一点的机制称为*操作方法选择*。它允许你定义某个操作愿意处理的请求类型。在构建 SportsStore 应用程序时，我们已经见过一个操作方法选择的例子：我们使用 `HttpPost` 特性限制了某个操作。在 `Cart` 控制器中，我们有两个名为 `Checkout` 的方法，并使用 `HttpPost` 特性来指示其中一个方法仅用于 HTTP `POST` 请求，如清单 17-16 所示。

*清单 17-16\. 使用 HttpPost 特性*

```
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace SportsStore.WebUI.Controllers {

    public class CartController : Controller {

        // ...为简洁起见，省略了其他实例成员...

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

        public ViewResult Checkout() {
            return View(new ShippingDetails());
        }

    }
}
```

操作调用器使用操作方法选择器来解决选择操作时的歧义。在清单 17-16 中，有两个 `Checkout` 操作的候选方法。调用器会优先选择带有选择器的操作。在这种情况下，会评估 `HttpPost` 选择器，以确定是否可以处理该请求。如果可以，则使用此方法；如果不行，则使用*另一个*方法。

有一些内置特性可作为不同 HTTP 请求类型的选择器：`HttpPost` 用于 `POST` 请求，`HttpGet` 用于 `GET` 请求，`HttpPut` 用于 `PUT` 请求，等等。另一个内置特性是 `NonAction`，它向操作调用器指示，某个原本会被视为有效操作方法的方法不应被使用。你可以在清单 17-17 中看到我们如何应用 `NonAction` 特性，我们在 Customer 控制器中定义了一个新的操作方法。

*清单 17-17\. 使用 NonAction 选择器*

```
using ControllerExtensibility.Models;
using System.Web.Mvc;

namespace ControllerExtensibility.Controllers {
    public class CustomerController : Controller {

        // ...为简洁起见，省略了其他操作方法...

        [NonAction]
        public ActionResult MyAction() {
            return View();
        }
    }
}
```

清单中的 `MyAction` 方法将不会被视作操作方法，即使它满足调用器查找的所有条件。这对于确保你不会将控制器类的工作方式暴露为操作非常有用。当然，通常此类方法应简单地标记为 `private`，这将阻止它们被作为操作调用；然而，如果出于某种原因你必须将此类方法标记为 `public`，那么 `[NonAction]` 就很有用。针对 `NonAction` 方法的 URL 请求将生成 `404—未找到` 错误，如图 17-8 所示。

![图片](img/9781430242369_Fig17-08.jpg)

*图 17-8\. 请求针对 NonAction 方法的 URL 所产生的效果*



### 创建自定义操作方法选择器

操作方法选择器派生自 `ActionMethodSelectorAttribute` 类，该类如清单 17-18 所示。

*清单 17-18\. `ActionMethodSelectorAttribute` 类*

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

`ActionMethodSelectorAttribute` 是一个抽象类，定义了一个抽象方法：`IsValidForRequest`。该方法的参数包括一个 `ControllerContext` 对象（允许你检查请求）和一个 `MethodInfo` 对象（可用于获取选择器所应用方法的信息）。如果该方法能够处理请求，则从 `IsValidForRequest` 返回 `true`，否则返回 `false`。我们在示例项目的 `Infrastructure` 文件夹中创建了一个名为 `LocalAttribute` 的自定义操作方法选择器，如清单 17-19 所示。

*清单 17-19\. 自定义操作方法选择器*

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

我们重写了 `IsValidForRequest` 方法，使其在请求来自本地机器时返回 `true`。为了演示自定义操作方法选择器，我们在示例项目中创建了一个 `Home` 控制器，如清单 17-20 所示。

*清单 17-20\. `Home` 控制器*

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

我们使用了 `ActionName` 特性来创建两个 `Index` 操作方法并存的情况。此时，当请求到达 `/Home/Index` URL 时，操作调用器无法确定应使用哪个方法，并会在收到此类请求时生成如图 17-9 所示的错误。

![Image](img/9781430242369_Fig17-09.jpg)

*图 17-9\. 操作方法名称不明确时显示的错误*

为了解决这种情况，我们可以将方法选择特性应用于其中一个不明确的方法，如清单 17-21 所示。

*清单 17-21\. 应用方法选择特性*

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

如果你重新启动应用程序，并从本地机器上运行的浏览器导航到根 URL，你会看到 MVC 框架考虑了方法选择特性，以解决控制器类中方法之间的歧义，如图 17-10 所示。

![Image](img/9781430242369_Fig17-10.jpg)

*图 17-10\. 使用方法选择特性解决操作方法歧义*

**操作方法消歧过程**

现在你已经了解了操作方法选择器基类的内部机制，可以理解操作调用器如何选择操作方法。调用器从候选方法列表开始，这些候选方法是满足操作方法条件的控制器方法。然后它执行以下过程：

> 调用器会丢弃任何基于名称不匹配的方法。只有与目标操作方法同名或具有合适 `ActionName` 特性的方法才会保留在列表中。
> 
> 调用器会丢弃任何其操作方法选择器特性对当前请求返回 `false` 的方法。
> 
> 如果恰好剩下一个带有选择器的操作方法，则使用该方法。如果存在多个带有选择器的方法，则会抛出异常，因为操作调用器无法在可用方法之间进行消歧。
> 
> 如果没有带有选择器的操作方法，则调用器会查看那些没有选择器的方法。如果恰好存在一个这样的方法，则调用该方法。如果存在多个没有选择器的方法，则会抛出异常，因为调用器无法在它们之间做出选择。

### 处理未知操作

如果操作调用器无法找到要调用的操作方法，它会从其 `InvokeAction` 方法返回 `false`。发生这种情况时，`Controller` 类会调用其 `HandleUnknownAction` 方法。默认情况下，此方法会向客户端返回 `404—未找到` 响应。对于大多数应用程序来说，这是控制器能做的最有用的事情，但如果你想要执行特殊操作，可以选择在控制器类中重写此方法。清单 17-22 演示了在 `Home` 控制器中重写 `HandleUnknownAction` 方法。

*清单 17-22\. 重写 `HandleUnknownAction` 方法*

```
using System.Web.Mvc;
using ControllerExtensibility.Infrastructure;
using ControllerExtensibility.Models;

namespace ControllerExtensibility.Controllers {
    public class HomeController : Controller {

        // ...为简洁起见，省略了其他操作方法...

        protected override void HandleUnknownAction(string actionName) {
            Response.Write(string.Format("你请求了 {0} 操作", actionName));
        }
    }
}
```

如果你启动应用程序并导航到一个指向不存在操作方法的 URL，你将看到如图 17-11 所示的响应。

![Image](img/9781430242369_Fig17-11.jpg)

*图 17-11\. 处理针对不存在操作方法的请求*

### 使用专用控制器提升性能

MVC 框架提供了两种特殊类型的控制器，它们可能会提升 MVC Web 应用程序的性能。与所有性能优化一样，这些控制器也代表了某种权衡，要么在易用性上，要么在功能上有所缩减。在接下来的章节中，我们将演示这两种控制器，并概述它们的优点和缺点。



#### 使用无会话控制器

默认情况下，控制器支持*会话状态*，可用于跨请求存储数据值，这为 MVC 程序员提供了便利。创建和维护会话状态是一个复杂的过程。必须存储和检索数据，同时还需管理会话本身以确保其适时过期。会话数据会消耗服务器内存或其他存储位置的空间，而需要在多台 Web 服务器间同步数据则会使应用程序在服务器群集上运行变得更加困难。

为了简化会话状态，ASP.NET 每次只处理给定会话的一个查询。如果客户端发出多个重叠请求，这些请求将被排队并由服务器依次处理。这样做的好处是无需担心多个请求同时修改同一数据。缺点则是无法获得理想的请求吞吐量。

并非所有控制器都需要会话状态功能。在这种情况下，可以通过避免维护会话状态的相关工作来提升应用程序性能。具体做法是使用*无会话控制器*。这些控制器与常规控制器类似，但有两个例外：当它们用于处理请求时，MVC 框架不会加载或存储会话状态，并且可以同时处理重叠请求。

#### 在自定义 `IControllerFactory` 中管理会话状态

本章开头我们提到，`IControllerFactory` 接口包含一个名为 `GetControllerSessionBehaviour` 的方法，该方法返回 `SessionStateBehaviour` 枚举中的值。该枚举包含四个值，用于控制控制器的会话状态配置。这四个值在表 17-3 中进行了说明。

![图片](img/tab_17_3.jpg)

直接实现 `IControllerFactory` 接口的控制器工厂通过从 `GetControllerSessionBehavior` 方法返回 `SessionStateBehavior` 值来设置控制器的会话状态行为。该方法的参数是一个 `RequestContext` 对象和一个包含控制器名称的字符串。你可以返回表中所示的四个值中的任意一个，并且可以为不同的控制器返回不同的值。我们在本章前面创建的 `CustomControllerFactory` 类中修改了 `GetControllerSessionBehavior` 方法的实现，如清单 17-23 所示。

*清单 17-23. 为控制器定义会话状态行为*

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

#### 使用 `DefaultControllerFactory` 管理会话状态

当使用内置控制器工厂时，可以通过将 `SessionState` 特性应用于各个控制器类来控制会话状态，如清单 17-24 所示，其中我们创建了一个名为 `FastController` 的新控制器。

*清单 17-24. 使用 `SessionState` 特性*

```
using System.Web.Mvc;
using System.Web.SessionState;
using ControllerExtensibility.Models;

namespace ControllerExtensibility.Controllers {

    [SessionState(SessionStateBehavior.Disabled)]
    public class FastController : Controller {

        public ActionResult Index() {
            return View("Result", new Result {
                ControllerName = "Fast ",ActionName = "Index"
            });
        }
    }
}
```

`SessionState` 特性应用于控制器类，并影响该控制器中的所有操作。该特性的唯一参数是 `SessionStateBehavior` 枚举中的一个值（参见表 17-3）。在示例中，我们完全禁用了会话状态，这意味着如果我们尝试在控制器中设置会话值，如下所示：

```
Session["Message"] = "Hello";
```

或尝试在视图中从会话状态读取数据，如下所示：

```
Message: @Session["Message"]
```

当调用操作或渲染视图时，MVC 框架将抛出异常。

![图片](img/square.jpg) **提示** 当会话状态为 `Disabled` 时，`HttpContext.Session` 属性返回 `null`。

如果指定了 `ReadOnly` 行为，则可以读取其他控制器已设置的值，但尝试设置或修改值仍会导致运行时异常。你可以通过 `HttpContext.Session` 对象获取会话的详细信息，但尝试更改任何值都会引发错误。

![图片](img/square.jpg) **提示** 如果只是尝试将数据从控制器传递到视图，请考虑改用 View Bag 功能，该功能不受 `SessionState` 特性的影响。



### 使用异步控制器

底层 ASP.NET 平台维护着一个用于处理客户端请求的 .NET 线程池。这个池被称为*工作线程池*，其中的线程被称为*工作线程*。当收到一个请求时，会从池中取出一个工作线程，并分配处理该请求的任务。请求处理完毕后，工作线程会返回池中，以便处理新到达的请求。对于 ASP.NET 应用程序，使用线程池有两个主要好处：

> * 通过重用工作线程，可以避免每次处理请求时创建新线程的开销。
> * 通过拥有固定数量的工作线程，可以避免同时处理的请求数量超出服务器处理能力的情况。

当请求能在短时间内处理完毕时，工作线程池的效果最佳。大多数 MVC 应用程序都属于这种情况。然而，如果你的操作依赖于其他服务器，并且需要很长时间才能完成，那么你可能会遇到所有工作线程都被占用，等待其他系统完成工作的情况。

![图片](img/square.jpg) **注意** 在本节中，我们假设你熟悉任务并行库（TPL）。如果你想了解 TPL，可以阅读 Adam 关于该主题的书籍，书名为 *Pro .NET Parallel Programming in C#*，由 Apress 出版。

你的服务器有能力做更多工作——毕竟，你只是在等待，这几乎不占用什么资源——但由于所有工作线程都被占用了，传入的请求只能排队等候。你会陷入一种奇怪的状态：应用程序逐渐停滞，而服务器却基本处于空闲状态。

![图片](img/square.jpg) **警告** 此时，有些读者会想，他们可以编写一个针对自己应用程序定制的工作线程池。*千万不要这样做*。编写并发代码很容易。但编写*能正常工作的*并发代码却很难。如果你是并发编程新手，那么你缺乏所需的技能。我们的建议是坚持使用默认的线程池。如果你在并发编程方面经验丰富，那么你已经知道，与编码和测试新线程池所付出的努力相比，其收益微乎其微。

解决这个问题的方法是使用*异步控制器*。这能提高应用程序的整体性能，但不会给异步操作的执行带来任何好处。

![图片](img/square.jpg) **注意** 异步控制器仅对 I/O 密集型或网络密集型操作有用，*而不适用于* CPU 密集型操作。你试图用异步控制器解决的问题，是线程池模型与你正在处理的请求类型之间的不匹配。线程池旨在确保每个请求都能获得合理的服务器资源份额，但最终你却得到了一组无所事事的工作线程。如果你为 CPU 密集型操作使用额外的后台线程，那么你将在过多的并发请求中稀释服务器资源。

#### 创建示例

为了开始探索异步控制器，我们将向你展示一个它们旨在解决的问题类型的示例。清单 17-25 展示了一个名为 `RemoteData` 的常规同步控制器，我们将其添加到了示例项目中。

*清单 17-25. 一个有问题的同步控制器*

```
using System.Web.Mvc;
using ControllerExtensibility.Models;

namespace ControllerExtensibility.Controllers {
    public class RemoteDataController : Controller {

        public ActionResult Data() {
            RemoteService service = new RemoteService();
            string data = service.GetRemoteData();
            return View((object)data);
        }
    }
}
```

该控制器包含一个名为 `Data` 的动作方法，它创建了模型类 `RemoteService` 的一个实例，并调用了其上的 `GetRemoteData` 方法。这个方法是一个耗时、低 CPU 活动的示例。`RemoteService` 类如清单 17-26 所示。

*清单 17-26. 一个包含耗时、低 CPU 方法的模型实体*

```
using System.Threading;

namespace ControllerExtensibility.Models {
    public class RemoteService {

        public string GetRemoteData() {
            Thread.Sleep(2000);
            return "Hello from the other side of the world";
        }
    }
}
```

好吧，我们承认——我们对 `GetRemoteData` 方法做了模拟。在现实世界中，这个方法可能通过一个慢速网络连接检索复杂数据，但为了简单起见，我们使用了 `Thread.Sleep` 方法来模拟两秒钟的延迟。我们还创建了一个名为 `Data.cshtml` 的简单视图，如清单 17-27 所示。

*清单 17-27. Data 视图*

```
@model string

@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Data</title>
</head>
<body>
    <div>
        Data: @Model
    </div>
</body>
</html>
```

当你运行应用程序并导航到 `/RemoteData/Data` URL 时，动作方法被调用，`RemoteService` 对象被创建，`GetRemoteData` 方法被调用。两秒钟后（模拟真实操作），数据从 `GetRemoteData` 方法返回，传递给视图并渲染——如图 17-12 所示。

![图片](img/9781430242369_Fig17-12.jpg)

*图 17-12. 导航到 /RemoteData/Data URL*

这里的问题是，处理我们请求的工作线程空闲了两秒钟——它没有做任何有用的事情，并且在等待期间无法用于处理其他请求。



#### 创建异步控制器

在向您展示了要解决的问题后，我们现在可以着手创建异步控制器了。创建异步控制器有两种方法。一种是实现 `System.Web.Mvc.Async.IAsyncController` 接口，它是 `IController` 的异步版本。我们不打算演示这种方法，因为它需要对 .NET 并发编程机制进行大量解释。

![Image](img/square.jpg) **提示** 并非异步控制器中的所有操作都必须是异步的。您也可以包含同步方法，它们会按预期方式运行。

我们希望专注于 MVC 框架，因此我们将演示第二种方法：让您的控制器类派生自 `System.Web.Mvc.AsyncController`，该类已为您实现了 `IAsyncController`。在 .NET Framework 的早期版本中，创建异步控制器是一个复杂的过程，需要将操作拆分为两个方法。我们在第 4 章中描述的新关键字 `await` 和 `async` 极大地简化了这一过程：您创建一个新的 `Task` 对象并 `await` 其响应，如清单 17-28 所示。

![Image](img/square.jpg) **提示** 创建异步操作方法的旧方法仍然受支持，尽管我们在此描述的方法更加优雅，也是我们推荐的方法。旧方法的一个遗留问题是，您不能使用以 `Async`（例如 `IndexAsync`）或 `Completed`（例如 `IndexCompleted`）结尾的操作方法名称。

*清单 17-28. 创建异步控制器而不修改其调用的方法*

```
using System.Web.Mvc;
using ControllerExtensibility.Models;
using System.Threading.Tasks;

namespace ControllerExtensibility.Controllers {
    public class RemoteDataController : AsyncController {

        public async Task<ActionResult> Data() {
            string data = await Task<string>.Factory.StartNew(() => {
                return new RemoteService().GetRemoteData();
            });

            return View((object)data);
        }
    }
}
```

我们已高亮显示了使 `RemoteData` 控制器异步所需的更改。除了将基类更改为 `AsyncController` 之外，我们还重构了操作方法，使其返回 `Task<ActionResult>`，应用了 `async` 和 `await` 关键字，并创建了一个负责调用 `GetRemoteData` 方法的 `Task<string>`。

#### 在控制器中使用异步方法

您还可以使用异步控制器来使用应用程序中其他位置的异步方法。为了演示这一点，我们在 `RemoteService` 类中添加了一个异步方法，如清单 17-29 所示。

*清单 17-29. 向 RemoteService 类添加异步方法*

```
using System.Threading;
using System.Threading.Tasks;

namespace ControllerExtensibility.Models {
    public class RemoteService {

        public string GetRemoteData() {
            Thread.Sleep(2000);
            return "Hello from the other side of the world";
        }

        public async Task<string> GetRemoteDataAsync() {
            return await Task<string>.Factory.StartNew(() => {
                Thread.Sleep(2000);
                return "Hello from the other side of the world";
            });
        }
    }
}
```

`GetRemoteDataAsync` 方法的结果是一个 `Task<string>`，它在完成时会产生与同步方法相同的消息。在清单 17-30 中，您可以看到我们如何在添加到 `RemoteData` 控制器的新操作方法中使用这个异步方法。

*清单 17-30. 在 RemoteData 控制器中使用异步方法*

```
using System.Web.Mvc;
using ControllerExtensibility.Models;
using System.Threading.Tasks;

namespace ControllerExtensibility.Controllers {
    public class RemoteDataController : AsyncController {

        public async Task<ActionResult> Data() {
            string data = await Task<string>.Factory.StartNew(() => {
                return new RemoteService().GetRemoteData();
            });

            return View((object)data);
        }

        public async Task<ActionResult> ConsumeAsyncMethod() {
            string data = await new RemoteService().GetRemoteDataAsync();
            return View("Data", (object)data);
        }
    }
}
```

您可以看到，这两个操作方法都遵循相同的基本模式，区别在于 `Task` 对象的创建位置。调用任一操作方法的结果是，在等待 `GetRemoteData` 调用完成期间，工作线程不会被占用——这意味着该线程可用于处理其他请求，这可以显著提高 MVC 框架应用程序的性能。

### 总结

在本章中，您了解了 MVC 框架如何创建控制器和调用方法。我们探索并自定义了关键接口的内置实现，并创建了自定义版本来演示它们的工作原理。您学习了如何使用操作方法选择器来区分不同的操作方法，并了解了一些可用于提高应用程序请求处理能力的专用控制器类型。

本章的主旨是可扩展性。MVC 框架的几乎每个方面都可以被修改或完全替换。对于大多数项目来说，默认行为完全足够。但是，了解 MVC 框架如何协同工作的实用知识，有助于您做出明智的设计和编码决策（而且这本身就很有趣）。

## 第 18 章

![Image](img/3squ.jpg)

## 视图

在第 15 章中，您了解了操作方法如何返回 `ActionResult` 对象。正如您所学到的，最常用的操作结果是 `ViewResult`，它会导致视图被渲染并返回给客户端。

您已经在许多示例中看到视图被使用，因此您大致了解它们的作用。在本章中，我们将聚焦并阐明这些知识。我们将首先向您展示 MVC 框架如何使用*视图引擎*处理 `ViewResults`，包括演示如何创建自定义视图引擎。接下来，我们将描述有效使用内置 Razor 视图引擎的技术。然后，我们将介绍如何创建和使用分部视图、子操作和 Razor 节。这些都是进行有效 MVC 开发的基本主题。



### 创建自定义视图引擎

本章我们将直接深入核心内容，创建一个自定义视图引擎。对于大多数项目而言，你并不需要这样做。MVC 框架内置了两个功能完备且经过充分测试的视图引擎：

> *   **Razor 引擎**，也是本书一直在使用的引擎，随 MVC 3 版本引入。它具有简洁优雅的语法，我们在第 5 章中已作介绍。
> *   **传统的 ASPX 引擎**（也称为 Web Forms 视图引擎）使用 ASP.NET Web Forms 的 `<%`...`%>` 标签语法。该引擎有助于保持与旧版 MVC 应用程序的兼容性。

创建自定义视图引擎的价值在于，它能演示请求处理管道的工作方式，并完善你对 MVC 框架运作机制的理解。这包括理解视图引擎在将 `ViewResult` 转换为客户端响应时究竟拥有多大的自由度。视图引擎实现了 `IViewEngine` 接口，如清单 18-1 所示。

*清单 18-1. `IViewEngine` 接口*

```
namespace System.Web.Mvc {
    public interface IViewEngine {
        ViewEngineResult FindPartialView(ControllerContext controllerContext,
            string partialViewName, bool useCache);

        ViewEngineResult FindView(ControllerContext controllerContext,
            string viewName, string masterName, bool useCache);

        void ReleaseView(ControllerContext controllerContext, IView view);
    }
}
```

视图引擎的作用是将对视图的请求转换为 `ViewEngineResult` 对象。接口中的前两个方法 `FindView` 和 `FindPartialView` 接收以下参数：描述请求及处理该请求的控制器的对象（一个 `ControllerContext` 对象）、视图名称及其布局，以及是否允许视图引擎重用其缓存中先前的结果。当处理 `ViewResult` 时会调用这些方法。最后一个方法 `ReleaseView` 在不再需要某个视图时被调用。

![Image](img/square.jpg) **注意** MVC 框架对视图引擎的支持由 `ControllerActionInvoker` 类实现，该类是 `IActionInvoker` 接口的内置实现，如第 15 章所述。如果你直接从 `IActionInvoker` 或 `IControllerFactory` 接口实现了自己的操作调用器或控制器工厂，你将无法自动访问视图引擎功能。

`ViewEngineResult` 类允许视图引擎在请求视图时向 MVC 框架做出响应。我们在清单 18-2 中展示了 `ViewEngineResult` 类。

*清单 18-2. `ViewEngineResult` 类*

```
using System.Collections.Generic;

namespace System.Web.Mvc {
    public class ViewEngineResult {

        public ViewEngineResult(IEnumerable<string> searchedLocations) {
            if (searchedLocations == null) {
                throw new ArgumentNullException("searchedLocations");
            }
            SearchedLocations = searchedLocations;
        }

        public ViewEngineResult(IView view, IViewEngine viewEngine) {
            if (view == null) { throw new ArgumentNullException("view");}
            if (viewEngine == null) { throw new ArgumentNullException("viewEngine");}
            View = view;
            ViewEngine = viewEngine;
        }

        public IEnumerable<string> SearchedLocations { get; private set; }
        public IView View { get; private set; }
        public IViewEngine ViewEngine { get; private set; }
    }
}
```

通过选择两个构造函数之一来表达结果。如果你的视图引擎能够为请求提供视图，则使用以下构造函数创建 `ViewEngineResult`：

```
public ViewEngineResult(IView view, IViewEngine viewEngine)
```

该构造函数的参数是 `IView` 接口的实现和一个视图引擎（以便稍后可以调用 `ReleaseView` 方法）。如果你的视图引擎无法为请求提供视图，则使用以下构造函数：

```
public ViewEngineResult(IEnumerable<string> searchedLocations)
```

此版本的参数是一个枚举，列出了你为查找视图而搜索过的位置。如果找不到任何视图，这些信息将显示给用户，我们稍后会演示这一点。

![Image](img/square.jpg) **注意** 如果你觉得 `ViewEngineResult` 类有点别扭，你并非个例。使用类构造函数的不同版本来表达结果是一种奇怪的方法，并且与 MVC 框架其余部分的设计并不协调。我们不知道设计者为何采用这种方法，但遗憾的是，我们只能接受它。我们曾希望这个问题能在 MVC 4 版本中得到解决，但可惜并没有。

视图引擎系统的最后一个构建块是 `IView` 接口，如清单 18-3 所示。

*清单 18-3. `IView` 接口*

```
using System.IO;

namespace System.Web.Mvc {
    public interface IView {
        void Render(ViewContext viewContext, TextWriter writer);
    }
}
```

我们将一个 `IView` 实现传递给 `ViewEngineResult` 对象的构造函数，然后该对象从我们的视图引擎方法中返回。MVC 框架会调用 `Render` 方法。`ViewContext` 参数为我们提供来自客户端的请求信息以及操作方法输出的信息。`TextWriter` 参数用于将输出写入客户端。

正如我们之前所说，了解其工作原理——即 `IViewEngine`、`IView` 和 `ViewEngineResult` 如何协同工作——最简单的方法就是创建一个视图引擎。我们将创建一个简单的视图引擎，它只返回一种视图。该视图将渲染一个结果，其中包含有关请求的信息以及由操作方法产生的视图数据。这种方法让我们能够演示视图引擎的运行方式，而无需陷入解析视图模板的细节中。

### 创建示例项目

本章的示例项目名为 `Views`，我们使用 `Empty` 模板选项创建了它。我们创建了一个 `Home` 控制器，如清单 18-4 所示。

*清单 18-4. `Views` 项目中的 Home 控制器*

```
using System;
using System.Web.Mvc;

namespace Views.Controllers {
    public class HomeController : Controller {

        public ActionResult Index() {

            ViewData["Message"] = "Hello, World";
            ViewData["Time"] = DateTime.Now.ToShortTimeString();
            return View("DebugData");
        }

        public ActionResult List() {
            return View();
        }
    }
}
```

我们没有为此项目创建任何视图，因为我们将实现一个自定义视图引擎，而不是依赖 Razor。



### 创建自定义 `IView`

我们将从创建自己的 `IView` 实现开始。我们在示例项目中添加了一个 `Infrastructure` 文件夹，并在其中创建了一个名为 `DebugDataView` 的新类文件，如列表 18-5 所示。

*列表 18-5\. 自定义 `IView` 实现*

```
using System.IO;
using System.Web.Mvc;

namespace Views.Infrastructure {
    public class DebugDataView : IView {

        public void Render(ViewContext viewContext, TextWriter writer) {

            Write(writer, "---路由数据---");
            foreach (string key in viewContext.RouteData.Values.Keys) {
                Write(writer, "键: {0}, 值: {1}",
                    key, viewContext.RouteData.Values[key]);
            }

            Write(writer, "---视图数据---");
            foreach (string key in viewContext.ViewData.Keys) {
                Write(writer, "键: {0}, 值: {1}", key,
                    viewContext.ViewData[key]);
            }
        }

        private void Write(TextWriter writer, string template, params object[] values) {
            writer.Write(string.Format(template, values) + "<p/>");
        }
    }
}
```

此视图演示了 `Render` 方法两个参数的使用：我们从 `ViewContext` 中获取值，并使用 `TextWriter` 将响应写入客户端。当我们创建更多自定义视图引擎实现后，你将看到此类如何运作。

### 创建 `IViewEngine` 实现

请记住，视图引擎的目的是生成一个 `ViewEngineResult` 对象，该对象包含一个 `IView` 或一个已搜索过合适视图的位置列表。现在我们有了一个可用的 `IView` 实现，就可以创建视图引擎了。我们在 `Infrastructure` 文件夹中创建了一个名为 `DebugDataViewEngine.cs` 的新类文件，其内容如列表 18-6 所示。

*列表 18-6\. 自定义 `IViewEngine` 实现*

```
using System.Web.Mvc;

namespace Views.Infrastructure {
    public class DebugDataViewEngine : IViewEngine {

        public ViewEngineResult FindView(ControllerContext controllerContext,
                string viewName, string masterName, bool useCache) {

            if (viewName == "DebugData") {
                return new ViewEngineResult(new DebugDataView(), this);
            } else {
                return new ViewEngineResult(new string[]
                    { "无视图 (调试数据视图引擎)" });
            }
        }

        public ViewEngineResult FindPartialView(ControllerContext controllerContext,
                string partialViewName, bool useCache) {

            return new ViewEngineResult(new string[]
                { "无视图 (调试数据视图引擎)" });
        }

        public void ReleaseView(ControllerContext controllerContext, IView view) {
            // 不执行任何操作
        }
    }
}
```

我们只支持一个名为 `DebugData` 的视图。当收到对该视图的请求时，我们将返回自定义 `IView` 实现的新实例，如下所示：

```
...
return new ViewEngineResult(new DebugDataView(), this);
...
```

如果我们要实现一个更正式的视图引擎，我们会利用这个机会搜索模板，并考虑布局和提供的缓存设置。就目前而言，我们这个简单的示例只需要创建 `DebugDataView` 类的新实例。如果收到对 `DebugData` 之外其他视图的请求，我们将返回一个 `ViewEngineResult`，如下所示：

```
...
return new ViewEngineResult(new string[] { "无视图 (调试数据视图引擎)" });
...
```

`IViewEngine` 接口假定视图引擎有需要查找视图的位置。这是一个合理的假设，因为视图通常是存储在项目中的模板文件。在我们的例子中，我们没有需要查找的位置，因此只返回一个虚拟位置，表明我们被要求提供一个无法提供的视图。

我们的自定义视图引擎不支持分部视图，因此我们从 `FindPartialView` 方法返回一个结果，表明我们没有可提供的视图。我们将在本章后面部分回到分部视图以及它们在 Razor 引擎中如何处理的话题。我们没有实现 `ReleaseView` 方法，因为我们的 `IView` 实现中没有需要释放的资源，而这通常是此方法的目的。

### 注册自定义视图引擎

我们在 `Global.asax` 的 `Application_Start` 方法中注册视图引擎，如列表 18-7 所示。

*列表 18-7\. 使用 `Global.asax` 注册自定义视图引擎*

```
using System.Web.Http;
using System.Web.Mvc;
using System.Web.Routing;
using Views.Infrastructure;

namespace Views {
    public class MvcApplication : System.Web.HttpApplication {
        protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();

ViewEngines.Engines.Add(new DebugDataViewEngine());

            WebApiConfig.Register(GlobalConfiguration.Configuration);
            FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
            RouteConfig.RegisterRoutes(RouteTable.Routes);
        }
    }
}
```

静态的 `ViewEngine.Engines` 集合包含应用程序中已安装的视图引擎集合。MVC 框架支持在单个应用程序中安装多个引擎的概念。当处理 `ViewResult` 时，操作调用器会获取已安装的视图引擎集合，并依次调用它们的 `FindView` 方法。

一旦操作调用器收到包含 `IView` 的 `ViewEngineResult` 对象，就会停止调用 `FindView` 方法。这意味着，如果两个或更多引擎能够处理对同一视图名称的请求，则引擎添加到 `ViewEngines.Engines` 集合的顺序就很重要。如果你希望自己的视图优先，则可以将它插入到集合的开头，如下所示：

```
...
ViewEngines.Engines.Insert(0, new DebugDataViewEngine());
...
```



#### 测试视图引擎

现在我们可以测试视图引擎了。启动应用程序后，浏览器会自动导航到项目的根 URL，该 URL 将映射到 `Home` 控制器中的 `Index` 操作。该操作方法使用 `View` 方法返回一个指定了 `DebugData` 视图的 `ViewResult` 对象。你可以在图 18-1 中看到结果。

![图片](img/9781430242369_Fig18-01.jpg)

*图 18-1. 使用自定义视图引擎*

这是我们能够处理的视图调用 `FindView` 方法所得到的结果。如果我们导航到 `/Home/List` URL，MVC 框架将调用 `List` 操作方法，该方法会调用 `View` 方法来请求其默认视图——而该视图并非我们支持的视图。你可以在图 18-2 中看到结果。

![图片](img/9781430242369_Fig18-02.jpg)

*图 18-2. 请求不支持的视图*

你可以看到，我们的消息被列为已搜索视图的位置之一。请注意，Razor 和 ASPX 视图也出现在列表中——这是因为这些视图引擎仍在被使用。如果我们想确保只使用自定义视图引擎，则必须在 `Global.asax` 文件中注册引擎之前调用 `Clear` 方法，如清单 18-8 所示。

*清单 18-8. 移除示例应用程序中的其他视图引擎*

```
using System.Web.Http;
using System.Web.Mvc;
using System.Web.Routing;
using Views.Infrastructure;

namespace Views {
    public class MvcApplication : System.Web.HttpApplication {
        protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();

            ViewEngines.Engines.Clear();
            ViewEngines.Engines.Add(new DebugDataViewEngine());

            WebApiConfig.Register(GlobalConfiguration.Configuration);
            FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
            RouteConfig.RegisterRoutes(RouteTable.Routes);
        }
    }
}
```

如果我们重新启动应用程序并再次导航到 `/Home/List`，则只会使用我们的视图引擎，如图 18-3 所示。

![图片](img/9781430242369_Fig18-03.jpg)

*图 18-3. 在示例应用程序中仅使用自定义视图引擎*

### 使用 Razor 引擎

在上一节中，我们仅通过实现两个接口就创建了一个自定义视图引擎。诚然，我们最终得到的是一个非常简单且生成视图非常丑陋的引擎，但你已经看到了 MVC 的可扩展性概念是如何贯穿整个请求处理管道的。

视图引擎的复杂性来自于视图模板系统，该系统包含代码片段、支持布局，并且经过编译以优化性能。我们在简单的自定义视图引擎中没有做任何这些事情，而且也不需要做，因为 Razor 引擎为我们处理了所有这些工作。几乎所有 MVC 应用程序所需的功能都可以在 Razor 中找到。只有极少数项目需要费心去创建自定义视图引擎。

提醒一下，Razor 是 MVC 3 引入的视图引擎，它取代了之前的视图引擎（称为 ASPX 或 Web Forms 引擎）。你仍然可以使用 ASPX 视图引擎，但我们建议你使用 Razor，因为这是微软投入精力的方向。我们在第 5 章中已经介绍了 Razor 语法的基础知识。在本章中，我们将向你展示如何使用其他功能来创建和渲染 Razor 视图。你还将学习如何自定义 Razor 引擎。

### 创建示例项目

在本章的这一部分，我们使用 `Basic` 模板选项创建了一个新的 MVC 项目。我们将项目命名为 `WorkingWithRazor`，并创建了一个 `Home` 控制器，如清单 18-9 所示。

*清单 18-9. WorkingWithRazor 项目中的 Home 控制器*

```
using System.Web.Mvc;

namespace WorkingWithRazor.Controllers {
    public class HomeController : Controller {

        public ActionResult Index() {
            string[] names = { "Apple", "Orange", "Pear" };
            return View(names);
        }
    }
}
```

我们为 `Home` 控制器创建了一个名为 `Index.cshtml` 的视图，并将其放置在 `/Views/Home` 文件夹中。你可以在清单 18-10 中看到该视图文件的内容。

*清单 18-10. View.cshtml 文件的内容*

```
@model string[]

@{
    ViewBag.Title = "Index";
}

This is a list of fruit names:

@foreach (string name in Model) {
    <span><b>@name</b></span>
}
```



#### 理解 Razor 视图渲染

Razor 视图引擎会编译应用程序中的视图以提升性能。视图会被转换为 C# 类，然后进行编译，这就是为什么你能如此轻松地包含 C# 代码片段。查看 Razor 视图生成的源代码很有启发性，因为它有助于将许多 Razor 特性置于上下文中理解。

MVC 应用程序中的视图在应用程序启动时才会被编译，因此要查看 Razor 创建的类，你需要启动应用程序并导航到 `/Home/Index` 操作。对 MVC 应用程序的初始请求会触发所有视图的编译过程。你可以在图 18-4 中看到我们请求的输出结果。

![图片](img/9781430242369_Fig18-04.jpg)

*图 18-4\. Home 控制器中 Index 操作方法输出的结果*

方便的是，从视图文件生成的类会作为 C# 代码文件写入磁盘，然后进行编译，这意味着你可以看到代表视图的 C# 语句。你可以在 Windows 7 和 Windows 8 系统的 `c:\Users\<你的登录名>\AppData\Local\Temp\Temporary ASP.NET Files` 目录中找到这些生成的文件。

要找到为特定视图生成的代码文件需要一番摸索。通常会有许多名称晦涩的文件夹，并且 `.cs` 文件的名称与其包含的类的名称并不对应。例如，我们在 `root\bdd11980\ec057b05` 文件夹中一个名为 `App_Web_cuymyfa4.0.cs` 的文件里，找到了清单 18-10 中视图的生成类。为了便于阅读，我们整理了系统中的这个类，如清单 18-11 所示。

*清单 18-11\. Razor 视图生成的 C# 类*

```
namespace ASP {
    using System;
    using System.Collections.Generic;
    using System.IO;
    using System.Linq;
    using System.Net;
    using System.Web;
    using System.Web.Helpers;
    using System.Web.Security;
    using System.Web.UI;
    using System.Web.WebPages;
    using System.Web.Mvc;
    using System.Web.Mvc.Ajax;
    using System.Web.Mvc.Html;
    using System.Web.Optimization;
    using System.Web.Routing;

    public class _Page_Views_Home_Index_cshtml : System.Web.Mvc.WebViewPage<string[]> {

        public _Page_Views_Home_Index_cshtml() {
        }

        public override void Execute() {
            ViewBag.Title = "Index";
            WriteLiteral("\r\n\r\nThis is a list of fruit names:\r\n\r\n");

            foreach (string name in Model) {
                WriteLiteral("    <span><b>");
                Write(name);
                WriteLiteral("</b></span>\r\n");
            }
        }
    }
}
```

首先，注意该类派生自 `WebViewPage<T>`，其中 `T` 是模型类型——在我们的示例中是 `WebViewPage<string[]>`。这就是强类型视图的处理方式。还要注意生成的类名：`_Page_Views_Home_Index_cshtml`。你可以看到视图文件的路径是如何编码到类名中的。这就是 Razor 将视图请求映射到已编译类实例的方式。

在 `Execute` 方法中，你可以看到视图中的语句和元素是如何被处理的。我们以 `@` 符号为前缀的代码片段直接表示为 C# 语句。HTML 元素通过 `WriteLiteral` 方法处理，该方法按原样将参数内容写入结果。这与 `Write` 方法相反，`Write` 方法用于 C# 变量，并对字符串值进行编码，使其在 HTML 页面中使用时安全。

`Write` 和 `WriteLiteral` 方法都将内容写入一个 `TextWriter` 对象。这个对象与传递给 `IView.Render` 方法的对象相同，你在本章开头已经看到过。编译后的 Razor 视图的目标是生成静态和动态内容，并通过 `TextWriter` 将其发送给客户端。当我们在本章后面介绍 HTML 辅助方法时，记住这一点很有用。

#### 配置视图搜索位置

Razor 视图引擎在查找视图时遵循 MVC 框架早期版本建立的约定。例如，如果你请求与 `Home` 控制器关联的 `Index` 视图，Razor 会搜索以下视图列表：

> *   `~/Views/Home/Index.cshtml`
> *   `~/Views/Home/Index.vbhtml`
> *   `~/Views/Shared/Index.cshtml`
> *   `~/Views/Shared/Index.vbhtml`

正如你现在所知，Razor 实际上并不是在磁盘上查找视图文件，因为它们已经被编译成 C# 类。Razor 查找的是代表这些视图的已编译类。`.cshtml` 文件是包含 C# 语句的模板（我们正在使用的类型），而 `.vbhtml` 文件包含 Visual Basic 语句。

你可以通过创建 `RazorViewEngine` 的子类来更改 Razor 搜索的视图文件。这个类是 Razor 的 `IViewEngine` 实现。它构建在一系列基类之上，这些基类定义了一组属性，用于确定搜索哪些视图文件。这些属性在表 18-1 中进行了描述。

![图片](img/tab_18_1.jpg)

这些属性在 Razor 引入之前就已存在，这就是为什么每组三个属性具有相同的值。每个属性都是一个字符串数组，使用复合字符串格式化表示法表示。以下是占位符对应的参数值：

> *   `{0}` 代表视图的名称。
> *   `{1}` 代表控制器的名称。
> *   `{2}` 代表区域的名称。

要更改搜索位置，你需要创建一个派生自 `RazorViewEngine` 的新类，并更改表 18-1 中描述的一个或多个属性的值。

为了演示如何更改搜索位置，我们在示例应用程序中添加了一个 `Infrastructure` 项目，并创建了一个名为 `CustomLocationViewEngine` 的视图引擎，如清单 18-12 所示。

*清单 18-12\. 更改 Razor 视图引擎中的搜索位置*

```
using System.Web.Mvc;

namespace WorkingWithRazor.Infrastructure {
    public class CustomLocationViewEngine : RazorViewEngine {

        public CustomLocationViewEngine() {
            ViewLocationFormats = new string[]
                {"~/Views/{1}/{0}.cshtml", "~/Views/Common/{0}.cshtml"};
        }
    }
}
```

我们为 `ViewLocationFormats` 设置了一个新值。我们的新数组只包含 `.cshtml` 文件的条目。此外，我们将搜索共享视图的位置更改为 `Views/Common`，而不是 `Views/Shared`。我们在 `Global.asax` 的 `Application_Start` 方法中使用 `ViewEngines.Engines` 集合注册我们派生的视图引擎，如清单 18-13 所示。

*清单 18-13\. 注册自定义视图引擎*

```
using System.Web.Http;
using System.Web.Mvc;
using System.Web.Optimization;
using System.Web.Routing;
using WorkingWithRazor.Infrastructure;

namespace WorkingWithRazor {

    public class MvcApplication : System.Web.HttpApplication {
        protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();

            ViewEngines.Engines.Clear();
            ViewEngines.Engines.Add(new CustomLocationViewEngine());

            WebApiConfig.Register(GlobalConfiguration.Configuration);
            FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
            RouteConfig.RegisterRoutes(RouteTable.Routes);
            BundleConfig.RegisterBundles(BundleTable.Bundles);
        }
    }
}
```



请记住，操作调用器会依次检查每个视图引擎，以确定能否找到视图。当我们能够将自己的视图添加到集合中时，集合中已经包含了标准的 Razor 视图引擎。为了避免与该实现冲突，我们调用 `Clear()` 方法来移除可能已注册的其他视图引擎，然后调用 `Add()` 方法来注册我们的自定义实现。

为了演示我们更改的位置，我们创建了 `/Views/Common` 文件夹，并添加了一个名为 `List.cshtml` 的视图文件。你可以在清单 18-14 中查看该文件的内容。

*清单 18-14\. /Views/Common/List.cshtml 文件的内容*

```
@{
    ViewBag.Title = "List";
}

<h3>这是 /Views/Common/List.cshtml 视图</h3>
```

为了显示此视图，我们在 `Home` 控制器中添加了一个新的操作方法，如清单 18-15 所示。

*清单 18-15\. 向 Home 控制器添加一个新的操作方法*

```
using System.Web.Mvc;

namespace WorkingWithRazor.Controllers {
    public class HomeController : Controller {

        public ActionResult Index() {
            string[] names = { "Apple", "Orange", "Pear" };
            return View(names);
        }

        public ActionResult List() {
            return View();
        }
    }
}
```

当我们启动应用程序并导航到 `/Home/List` URL 时，将使用我们自定义的位置来定位 `/Views/Common` 文件夹中的 `List.cshtml` 视图文件，如图 18-5 所示。

![Image](img/9781430242369_Fig18-05.jpg)

*图 18-5\. 视图引擎中自定义位置的效果*

### 向 Razor 视图添加动态内容

视图的全部目的是允许你将领域模型的部分内容渲染为用户界面。为此，你需要能够向视图添加*动态内容*。动态内容在运行时生成，并且每个请求都可能不同。这与*静态内容*（例如 HTML）相反，静态内容是在编写应用程序时创建的，并且每个请求都相同。你可以通过表 18-2 中描述的不同方式向视图添加动态内容。

![Image](img/tab_18_2.jpg)

其中两个选项在本书的其他部分有介绍，我们将在后续章节中描述其他选项。

#### 使用节

Razor 引擎支持*节*的概念，它允许你在布局中提供内容区域。Razor 节可以更好地控制视图的哪些部分插入到布局中以及它们放置的位置。为了演示节的功能，我们编辑了 `/Views/Home/Index.cshtml` 文件，如清单 18-16 所示。

*清单 18-16\. 在视图中定义节*

```
@model string[]

@{
    ViewBag.Title = "Index";
}

@section Header {
<div class="view">
@foreach (string str in new [] {"Home", "List", "Edit"}) {
    @Html.ActionLink(str, str, null, new { style = "margin: 5px" })
}
</div>
}
<div class="view">
    这是一个水果名称列表：

    @foreach (string name in Model) {
        <span><b>@name</b></span>
    }
</div>

@section Footer {
<div class="view">
这是页脚
</div>
}
```

我们使用 Razor 的 `@section` 标签后跟节名称来定义节。在我们的示例中，我们创建了名为 `Header` 和 `Footer` 的节。节的内容包含 HTML 标记和 Razor 标签的常规组合。

你可以使用 `@RenderSection()` 辅助方法指定希望在布局中显示节的位置。你可以在清单 18-17 中看到我们是如何做到这一点的，该清单显示了对 `~/Views/Shared/_Layout.cshtml` 文件所做的更改。

![Image](img/square.jpg) **提示** 我们的自定义视图引擎位置仍然有效，这意味着共享布局位于 `/Views/Shared` 文件夹中，即使共享视图位于 `/Views/Common` 文件夹中。

*清单 18-17\. 在布局中使用节*

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <style type="text/css">
        div.layout { background-color: lightgray;}
        div.view { border: thin solid black; margin: 10px 0;}
    </style>
    <title>@ViewBag.Title</title>
</head>
<body>
@RenderSection("Header")

    <div class="layout">
        这是布局的一部分
    </div>

@RenderBody()

    <div class="layout">
        这是布局的一部分
    </div>

@RenderSection("Footer")

    <div class="layout">
        这是布局的一部分
    </div>
</body>
</html>
```

当 Razor 解析布局时，`RenderSection()` 辅助方法会被视图中具有指定名称的节的内容替换。视图中未包含在节中的部分会使用 `RenderBody()` 辅助方法插入到布局中。

你可以通过启动应用程序来查看节的效果，如图 18-6 所示。我们添加了一些基本的 CSS 样式，以帮助更清楚地显示输出的哪些部分来自视图，哪些部分来自布局。这个结果并不美观，但它清晰地演示了如何将视图中的内容区域放置到布局中的特定位置。

![Image](img/9781430242369_Fig18-06.jpg)

*图 18-6\. 在视图中使用节来定位布局中的内容*

![Image](img/square.jpg) **注意** 视图只能定义布局中引用的节。如果你在视图中尝试定义布局中没有对应 `@RenderSection()` 辅助方法调用的节，MVC 框架将抛出异常。

将节与视图的其余部分混合在一起是不常见的。惯例是在视图的开头或结尾定义节，以便更容易看出哪些内容区域将被视为节，哪些将被 `RenderBody()` 辅助方法捕获。我们倾向于使用的另一种方法是完全根据节来定义视图，包括一个用于正文的节，如清单 18-18 所示。

*清单 18-18\. 根据 Razor 节定义视图*

```
@model string[]
```



```cs
@{
    ViewBag.Title = "Index";
}

@section Header {
    <div class="view">
        @foreach (string str in new [] {"Home", "List", "Edit"}) {
            @Html.ActionLink(str, str, null, new { style = "margin: 5px" })
        }
    </div>
}

@section Body {
<div class="view">
这是水果名称列表：

@foreach (string name in Model) {
<span><b>@name</b></span>
}
</div>
}

@section Footer {
    <div class="view">
        这是页脚
    </div>
}
```

我们发现这能让视图更清晰，并减少无关内容被 `RenderBody` 捕获的可能性。要使用这种方法，我们需要将对 `RenderBody` 辅助方法的调用替换为 `RenderSection("Body")`，如清单 18-19 所示。

*清单 18-19\. 使用 `RenderSection("Body")` 定义视图*

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <style type="text/css">
        div.layout { background-color: lightgray;}
        div.view { border: thin solid black; margin: 10px 0;}
    </style>
    <title>@ViewBag.Title</title>
</head>
<body>
    @RenderSection("Header")

    <div class="layout">
        这是布局的一部分
    </div>

    @RenderSection("Body")

    <div class="layout">
        这是布局的一部分
    </div>

    @RenderSection("Footer")

    <div class="layout">
        这是布局的一部分
    </div>
</body>
</html>
```

#### 测试节区

你可以从布局中检查视图是否定义了特定节区。这是一种有用的方法，可以在视图不需要或不想提供特定内容时，为节区提供默认内容。我们修改了 `_Layout.cshtml` 文件，以检查是否定义了 `Footer` 节区，如图 18-20 所示。

*清单 18-20\. 检查视图中是否定义了节区*

```html
...
@if (IsSectionDefined("Footer")) {
    @RenderSection("Footer")
} else {
    <h4>这是默认页脚</h4>
}
...
```

`IsSectionDefined` 辅助方法接受你想要检查的节区名称，如果正在渲染的视图定义了该节区，则返回 `true`。在示例中，我们使用此辅助方法来确定当视图未定义 `Footer` 节区时，是否应渲染一些默认内容。

#### 渲染可选节区

默认情况下，视图必须包含布局中所有存在 `RenderSection` 调用的节区。如果缺少节区，MVC 框架将向用户报告异常。为了演示这一点，我们在 `_Layout.cshtml` 文件中为名为 `scripts` 的节区添加了一个新的 `RenderSection` 调用，如清单 18-21 所示——这是当你使用 `Basic` 模板选项创建 MVC 项目时，Visual Studio 默认添加到布局中的节区，但我们在定义初始内容时将其移除了。

*清单 18-21\. 在布局中添加一个视图中没有对应节区的 `RenderSection` 调用*

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <style type="text/css">
        div.layout { background-color: lightgray;}
        div.view { border: thin solid black; margin: 10px 0;}
    </style>
    <title>@ViewBag.Title</title>
</head>
<body>
    @RenderSection("Header")

    <div class="layout">
        这是布局的一部分
    </div>

    @RenderSection("Body")

    <div class="layout">
        这是布局的一部分
    </div>

    @if (IsSectionDefined("Footer")) {
        @RenderSection("Footer")
    } else {
        <h4>这是默认页脚</h4>
    }

    @RenderSection("scripts")

    <div class="layout">
        这是布局的一部分
    </div>
</body>
</html>
```

当我们启动应用程序，Razor 引擎尝试渲染布局和视图时，会看到如图 18-7 所示的错误。

![图片](img/9781430242369_Fig18-07.jpg)

*图 18-7\. 缺少节区时显示的错误*

你可以使用 `IsSectionDefined` 方法来避免对视图未定义的节区进行 `RenderSection` 调用，但更优雅的方法是使用可选节区，即向 `RenderSection` 方法传递一个额外的 `false` 值，如清单 18-22 所示。

*清单 18-22\. 使节区变为可选*

```html
...
@RenderSection("scripts", false)
...
```

这将创建一个可选节区，如果视图定义了该节区，其内容将被插入到结果中；否则不会抛出异常。

### 使用分部视图

我们经常希望在应用程序的多个不同位置使用相同的 Razor 标签和 HTML 标记片段。与其重复内容，我们可以使用*分部视图*，它们是独立的视图文件，包含可被其他视图包含的标签和标记片段。在本节中，我们将向你展示如何创建和使用分部视图，解释其工作原理，并演示将视图数据传递给分部视图的可用技术。



#### 创建分部视图

首先，我们创建一个名为 `MyPartial` 的分部视图。创建分部视图的方法是：右键点击 `/Views/Shared` 文件夹，从弹出菜单中选择 `Add` ![Image](img/U001.jpg) `View`，并确保勾选了 `Create as Partial View` 选项，如图 Figure 18-8 所示。

![Image](img/9781430242369_Fig18-08.jpg)

*图 18-8. 创建分部视图*

分部视图在创建时是空的，我们添加了 Listing 18-23 中所示的内容。

*清单 18-23. MyPartial.cshtml 文件的内容*

```
<div>
    This is the message from the partial view.
    @Html.ActionLink("This is a link to the Index action", "Index")
</div>
```

我们想演示如何混合使用 HTML 标记和 Razor 标签，因此定义了一条简单的消息以及对 `ActionLink` 辅助方法的调用。

通过从另一个视图中调用 `Partial` HTML 辅助方法来使用分部视图。为了演示这一点，我们对 `~/Views/Common/List.cshtml` 视图文件进行了修改，如 Listing 18-24 所示。

*清单 18-24. 使用分部视图*

```
@{
    ViewBag.Title = "List";
    Layout = null;
}

<h3>This is the /Views/Common/List.cshtml View</h3>

@Html.Partial("MyPartial")
```

我们指定了视图文件的名称，但不包含文件扩展名。视图引擎会在常规位置查找我们指定的分部视图，这意味着当我们在为 `Home` 控制器渲染的视图中使用该分部视图时，引擎会查找 `/Views/Home` 和 `/Views/Shared` 文件夹。（我们将 `Layout` 变量设置为 null，这样就不必指定本章前面用到的节了。）

![Image](img/square.jpg) **提示** Razor 视图引擎查找分部视图的方式与查找常规视图相同（在 `~/Views/<controller>` 和 `~/Views/Shared` 文件夹中）。这意味着你可以创建特定于控制器的分部视图专用版本，并覆盖 `Shared` 文件夹中同名的分部视图。这看起来可能有些奇怪，但分部视图最常见的用途之一是在布局中渲染内容，而这一特性会非常方便。

启动应用程序并导航到 `/Home/List` URL，即可看到使用分部视图的效果，如图 Figure 18-9 所示。

![Image](img/9781430242369_Fig18-09.jpg)

*图 18-9. 使用分部视图的效果*

![Image](img/square.jpg) **提示** 我们在分部视图中对 `ActionLink` 辅助方法的调用会从正在处理的请求中获取其控制器信息。这意味着当我们指定 `Index` 方法时，`a` 元素将引用 `Home` 控制器，因为正是该控制器导致了分部视图的渲染。如果我们在另一个控制器渲染的视图中使用该分部视图，那么 `ActionLink` 将生成对该控制器的引用。我们将在第 19 章中回到 HTML 辅助方法这一主题。

#### 使用强类型分部视图

你可以创建强类型分部视图，然后传递视图模型对象，供分部视图渲染时使用。为了演示这一特性，我们在 `/Views/Shared` 文件夹中创建了一个名为 `MyStronglyTypedPartial.cshtml` 的新强类型分部视图。创建强类型分部视图与创建常规分部视图类似，但你需要为 `Model` 类选项选择或输入一个类型，如图 Figure 18-10 所示。我们为分部视图使用了 `IEnumerable<string>` 类型。

![Image](img/9781430242369_Fig18-10.jpg)

*图 18-10. 创建强类型分部视图*

你可以在 Listing 18-25 中看到我们对 Visual Studio 创建的分部视图文件所做的添加。文件创建时，只包含用于指定视图模型类型的 `@model` 标签。

*清单 18-25. 创建强类型分部视图*

```
@model IEnumerable<string>

<div>
This is the message from the partial view.
<ul>
@foreach (string str in Model) {
<li>@str</li>
}
</ul>
</div>
```

我们使用 Razor `@foreach` 标签将视图模型对象的内容显示为 HTML 列表中的项。为了演示此分部视图的使用，我们更新了 `/Views/Common/List.cshtml` 文件，如 Listing 18-26 所示。

*清单 18-26. 使用强类型分部视图*

```
@{
    ViewBag.Title = "List";
    Layout = null;
}

<h3>This is the /Views/Common/List.cshtml View</h3>

@Html.Partial("MyStronglyTypedPartial", new [] {"Apple", "Orange", "Pear"})
```

与上一个示例的不同之处在于，我们向 `Partial` 辅助方法传递了一个额外的参数，该参数定义了视图模型对象。启动应用程序并导航到 `/Home/List` URL，即可看到强类型分部视图的使用效果，如图 Figure 18-11 所示。

![Image](img/9781430242369_Fig18-11.jpg)

*图 18-11. 使用强类型分部视图*

### 使用子操作

子操作是从视图中调用的操作方法。这让你可以避免重复那些希望在应用程序多个位置使用的控制器逻辑。子操作之于操作，就如同分部视图之于视图。

当你想要显示某个数据驱动的小部件，该部件出现在多个页面上，并且包含与正在运行的主操作无关的数据时，你可能就会想使用子操作。我们在 SportsStore 示例中使用了这种技术，在每个页面上包含一个数据驱动的导航菜单，而无需直接从每个操作方法提供导航数据。导航数据由子操作独立提供。

#### 创建子操作

任何操作都可以用作子操作。为了演示子操作特性，我们向 `Home` 控制器添加了一个新的操作方法，如 Listing 18-27 所示。

*清单 18-27. 向 Home 控制器添加子操作*

```
using System.Web.Mvc;
using System;

namespace WorkingWithRazor.Controllers {
    public class HomeController : Controller {

        public ActionResult Index() {
            string[] names = { "Apple", "Orange", "Pear" };
            return View(names);
        }

        public ActionResult List() {
            return View();
        }

        [ChildActionOnly]
        public ActionResult Time() {
            return PartialView(DateTime.Now);
        }
    }
}
```

我们的操作方法名为 `Time`，它通过调用 `PartialView` 方法（我们在第 15 章中描述过）来渲染一个分部视图。`ChildActionOnly` 属性确保操作方法只能作为子方法从视图中调用。操作方法不一定需要此属性才能用作子操作，但我们倾向于使用此属性来防止操作方法因用户请求而被调用。

定义操作方法后，我们需要创建在调用该操作时将渲染的分部视图。子操作通常与分部视图关联，尽管这不是强制性的。Listing 18-28 显示了我们为此演示创建的 `/Views/Home/Time.cshtml` 视图。这是一个强类型分部视图，其视图模型是一个 `DateTime` 对象。

*清单 18-28. 用于子操作的分部视图*

```
@model DateTime

<p>The time is: @Model.ToShortTimeString()</p>
```



#### 渲染子动作

你可以使用 `Html.Action` 辅助器来调用子动作。通过该辅助器，动作方法会被执行，`ViewResult` 会被处理，其输出会被注入到发送给客户端的响应中。清单 18-29 展示了我们对 `/Views/Common/List.cshtml` 文件所做的修改，以渲染子动作。

*清单 18-29. 从列表视图调用子动作*

```
@{
    ViewBag.Title = "List";
    Layout = null;
}

<h3>这是 /Views/Common/List.cshtml 视图</h3>

@Html.Partial("MyStronglyTypedPartial", new [] {"Apple", "Orange", "Pear"})

@Html.Action("Time")
```

你可以通过启动应用程序并再次导航到 `/Home/List` URL 来查看子动作的效果，如图 图 18-12 所示。

![Image](img/9781430242369_Fig18-12.jpg)

*图 18-12. 使用子动作*

当我们在清单 18-29 中调用 `Action` 辅助器时，我们提供了一个参数，该参数指定了要调用的动作方法的名称。这会导致 MVC 框架在当前处理请求的控制器中查找动作方法。要调用其他控制器中的动作方法，请提供控制器名称，如下所示：

```
...
@Html.Action("Time", "MyController")
...
```

你可以通过提供一个匿名类型对象来向动作方法传递参数，该对象的属性与子动作方法参数的名称相对应。例如，如果我们有以下子动作：

```
...
[ChildActionOnly]
public ActionResult Time(DateTime time) {
    return PartialView(time);
}
...
```

那么我们可以从视图中按如下方式调用它：

```
...
@Html.Action("Time", new { time = DateTime.Now })
...
```

### 总结

在本章中，我们探讨了 MVC 视图系统和 Razor 视图引擎的细节。你已经了解了如何创建自定义视图引擎、如何自定义默认 Razor 引擎的行为，以及可用于将动态内容插入视图的不同技术。在下一章中，我们将重点介绍辅助方法，这些方法有助于生成可插入到视图中的内容。

