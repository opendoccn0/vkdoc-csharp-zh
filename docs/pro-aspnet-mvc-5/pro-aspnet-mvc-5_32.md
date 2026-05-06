# 第 15 章

![image](img/frontdot.jpg)

## URL 路由

在引入 MVC 框架之前，ASP.NET 假定请求的 URL 与服务器硬盘上的文件之间存在直接关系。服务器的任务是接收来自浏览器的请求，并交付相应文件的输出。

这种方法对于 Web Forms 来说效果很好，其中每个 ASPX 页面既是一个文件，也是对请求的独立响应。但对于 MVC 应用程序来说，这*并不*合理，因为请求由控制器类中的操作方法处理，并且与磁盘上的文件不存在一一对应关系。

为了处理 MVC URL，ASP.NET 平台使用了*路由系统*。在本章中，我将向你展示如何使用路由系统为你的项目创建强大且灵活的 URL 处理。正如你将看到的，路由系统允许你创建任何你想要的 URL 模式，并以清晰简洁的方式表达它们。路由系统有两个功能：

*   检查*传入的 URL*，并确定请求是针对哪个控制器和操作。
*   生成*传出 URL*。这些 URL 出现在从视图渲染的 HTML 中，以便用户在点击链接时调用特定的操作（此时，它又变成了传入 URL）。

在本章中，我将重点介绍定义路由并使用它们处理传入 URL，以便用户能够访问你的控制器和操作。在 MVC 框架应用程序中创建路由有两种方式：*基于约定的路由*和*属性路由*。如果你使用过早期版本的 MVC 框架，你会熟悉基于约定的路由，但属性路由是 MVC 5 的新特性。我将在本章中介绍这两种方法。

然后，在下一章中，我将向你展示如何使用这些相同的路由来生成需要在视图中包含的传出 URL，并展示如何自定义路由系统以及使用一个名为*区域*的相关功能。表 15-1 提供了本章的摘要。

表 15-1. 章节摘要

| 问题 | 解决方案 | 列表 |
| --- | --- | --- |
| 在 URL 和操作方法之间建立映射 | 定义路由 | 1–8 |
| 允许省略 URL 段 | 为段变量定义默认值 | 9, 10 |
| 匹配没有对应路由变量的 URL 段 | 使用静态段 | 11–14 |
| 将 URL 段传递给操作方法 | 定义自定义段变量 | 15–18 |
| 允许省略没有默认值的 URL 段 | 定义可选段 | 19–22 |
| 定义匹配任意数量 URL 段的路由 | 使用通配符段 | 23 |
| 避免控制器名称混淆 | 在路由中指定优先级命名空间 | 24–27 |
| 限制路由可以匹配的 URL | 应用路由约束 | 28–34 |
| 启用属性路由 | 调用 `MapMvcAttributeRoutes` 方法 | 35 |
| 在控制器内定义路由 | 将 `Route` 属性应用于操作方法 | 36, 37 |
| 约束属性路由 | 对路由模式中的段变量应用约束 | 38, 39 |
| 为控制器中的所有属性路由定义公共前缀 | 将 `RoutePrefix` 属性应用于控制器类 | 40 |

## 准备示例项目

为了演示路由系统，我需要一个可以添加路由的项目。我使用 Empty 模板创建了一个新的 MVC 应用程序，并将项目命名为 `UrlsAndRoutes`。我通过勾选 `Add Unit Tests`（添加单元测试）选项，向 Visual Studio 解决方案添加了一个名为 `UrlsAndRoutes.Tests` 的测试项目，如图 15-1 所示。

![9781430265290_Fig15-01.jpg](img/9781430265290_Fig15-01.jpg)

图 15-1. 创建带有单元测试的 Empty MVC 应用程序项目

我在 SportsStore 章节中向你展示了如何手动创建单元测试，但这会产生相同的结果，并自动处理项目之间的引用。然而，你仍然需要添加 Moq，因此在 NuGet 控制台中输入以下命令：

```
Install-Package Moq -version 4.1.1309.1617 -projectname UrlsAndRoutes.Tests
```

### 创建示例控制器

为了演示路由功能，我将向示例应用程序添加一些简单的控制器。我只关心 URL 如何被解释以调用操作方法，因此我使用的视图模型是视图包中的字符串值，用于报告控制器和操作方法名称。首先，创建一个 `Home` 控制器，并将其内容设置为与列表 15-1 中的内容一致。

***列表 15-1***.  `HomeController.cs` 文件的内容

```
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

创建一个 `Customer` 控制器，并将其内容设置为与列表 15-2 中的内容一致。

***列表 15-2***.  `CustomerController.cs` 文件的内容

```
using System.Web.Mvc;
```


```csharp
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

创建一个 `Admin` 控制器，并将其内容编辑为与清单 15-3 中所示的代码一致。

**清单 15-3.** `AdminController.cs` 文件的内容

```csharp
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

## 创建视图

我在这些控制器的所有操作方法中都指定了 `ActionName` 视图，这样我就可以定义一个视图并在整个示例应用程序中使用它。在 `Views` 文件夹中创建一个名为 `Shared` 的文件夹，然后向其中添加一个名为 `ActionName.cshtml` 的新视图，并将视图内容设置为与清单 15-4 一致。

**清单 15-4.** `ActionName.cshtml` 文件的内容

```html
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

## 设置起始 URL 并测试应用程序

正如我在本书第 1 部分中解释的那样，Visual Studio 会尝试根据启动调试器时正在编辑的文件来确定你想要浏览器请求的 URL。这个想法本身不错，但很快就会变得烦人，因此我始终禁用此功能。从 Visual Studio 的 `Project` 菜单中选择 `UrlsAndRoutes Properties`，切换到 `Web` 选项卡，然后勾选 `Start Action` 部分中的 `Specific Page` 选项。你无需提供值——只需勾选该选项即可。如果启动示例应用程序，你将看到图 15-2 中所示的响应。

![9781430265290_Fig15-02.jpg](img/9781430265290_Fig15-02.jpg)

图 15-2. 运行示例应用程序

## 介绍 URL 模式

路由系统通过一组*路由*来施展其魔力。这些路由共同构成了应用程序的 URL *模式*或*方案*，即你的应用程序将识别并响应的 URL 集合。

我不需要手动输入我打算在应用程序中支持的所有单个 URL。相反，每条路由都包含一个 *URL 模式*，该模式会与传入的 URL 进行比较。如果某个 URL 与该模式匹配，路由系统就会使用该模式来处理该 URL。让我们从示例应用程序的一个 URL 开始：

```
http://mysite.com/Admin/Index
```

URL 可以分解为*段*。这些是 URL 中除主机名和查询字符串之外的部分，由 `/` 字符分隔。在示例 URL 中，有两个段，如图 15-3 所示。

![9781430265290_Fig15-03.jpg](img/9781430265290_Fig15-03.jpg)

图 15-3. 示例 URL 中的段

第一个段包含单词 `Admin`，第二个段包含单词 `Index`。对人类来说，很明显第一个段与控制器相关，第二个段与操作相关。但是，我当然需要以一种路由系统能够理解的方式来表达这种关系。下面是一个实现此目的的 URL 模式：

```
{controller}/{action}
```

在处理传入请求时，路由系统的工作是将请求的 URL 与某个模式进行匹配，并从 URL 中为模式中定义的*段变量*提取值。段变量使用大括号（`{` 和 `}` 字符）表示。示例模式有两个段变量，名称分别为 `controller` 和 `action`，因此 `controller` 段变量的值将是 `Admin`，而 `action` 段变量的值将是 `Index`。

我说的是匹配*某个*模式，因为一个 MVC 应用程序通常会有多个路由，路由系统会将传入的 URL 与每个路由的 URL 模式进行比较，直到找到匹配项为止。

![image](img/sq.jpg) **注意** 路由系统对控制器和操作没有任何特殊认知。它只是提取段变量的值。直到请求处理过程的后期，当请求到达 MVC 框架本身时，才会为 `controller` 和 `action` 变量赋予含义。这就是路由系统可以用于 Web Forms 和 Web API 的原因。（我将在第 27 章中介绍 Web API，并在我的 *Pro ASP.NET MVC 5 Platform* 一书中详细描述 ASP.NET 请求处理过程。）

默认情况下，URL 模式将匹配任何具有正确段数的 URL。例如，模式 `{controller}/{action}` 将匹配任何具有两个段的 URL，如表 15-2 所示。

表 15-2. 匹配 URL

| 请求 URL | 段变量 |
| --- | --- |
| [`mysite.com/**Admin/Index**`](http://mysite.com/) | `controller` = `Admin` `action` = `Index` |
| [`mysite.com/**Index/Admin**`](http://mysite.com/) | `controller` = `Index` `action` = `Admin` |
| [`mysite.com/**Apples/Oranges**`](http://mysite.com/) | `controller` = `Apples` `action` = `Oranges` |
| [`mysite.com/**Admin**`](http://mysite.com/) | 不匹配——段数太少 |
| [`mysite.com/**Admin/Index/Soccer**`](http://mysite.com/) | 不匹配——段数太多 |

表 15-2 突出了 URL 模式的两个关键行为：

*   URL 模式是*保守的*，只会匹配与模式具有相同段数的 URL。你可以在表中的第四个和第五个示例中看到这一点。
*   URL 模式是*宽松的*。如果某个 URL *确实*具有正确的段数，那么无论段变量是什么，模式都会提取其值。

这些是默认行为，是理解 URL 模式如何运作的关键。我将在本章后面向你展示如何更改这些默认值。

如前所述，路由系统对 MVC 应用程序一无所知，因此即使没有与从 URL 中提取的值相对应的控制器或操作，URL 模式也会匹配。你可以在表 15-2 的第二个示例中看到这一点。我交换了 URL 中的 `Admin` 和 `Index` 段，因此从 URL 中提取的值也被交换了，即使示例项目中不存在 `Index` 控制器。

## 创建并注册一个简单路由

一旦你心中有了一个 URL 模式，就可以用它来定义一条路由。路由在 `RouteConfig.cs` 文件中定义，该文件位于 `App_Start` 项目文件夹中。你可以在清单 15-5 中看到 Visual Studio 为此文件定义的初始内容。

**清单 15-5.** `RouteConfig.cs` 文件的默认内容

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
            routes.IgnoreRoute("{resource}.axd/{*pathInfo}");
```


`routes.MapRoute(
    name: "Default",
    url: "{controller}/{action}/{id}",
    defaults: new { controller = "Home", action = "Index",
        id = UrlParameter.Optional }
);
```

在 `RouteConfig.cs` 文件中定义的静态 `RegisterRoutes` 方法，由 `Global.asax.cs` 文件调用，该方法在应用程序启动时设置了一些核心的 MVC 功能。你可以在清单 15-6 中看到 `Global.asax.cs` 文件的默认内容，我已高亮显示了对 `RouteConfig.RegisterRoutes` 方法的调用，该调用来自 `Application_Start` 方法。

**清单 15-6**. `Global.asax.cs` 文件的默认内容

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace UrlsAndRoutes {

public class MvcApplication : System.Web.HttpApplication {
        protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();
            RouteConfig.RegisterRoutes(RouteTable.Routes);
        }
    }
}
```

当 MVC 应用程序首次启动时，底层 ASP.NET 平台会调用 `Application_Start` 方法，进而导致 `RouteConfig.RegisterRoutes` 方法被调用。该方法的参数是静态属性 `RouteTable.Routes` 的值，它是 `RouteCollection` 类的一个实例，我稍后会介绍这个类。

![image](img/sq.jpg) **提示** `Application_Start` 方法中的另一个调用设置了一个名为 *区域* 的相关功能，我将在下一章中介绍。

清单 15-7 展示了如何在 `RouteConfig.cs` 文件的 `RegisterRoutes` 方法中，使用上一节中的示例 URL 模式创建路由。（我已移除该方法中的其他语句，以便专注于示例。）

**清单 15-7**. 在 `RouteConfig.cs` 文件中注册路由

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

我使用一个 URL 模式作为构造函数参数创建了一个新的 `Route`，该模式以字符串形式表示。我还将 `MvcRouteHandler` 的一个实例传递给构造函数。不同的 ASP.NET 技术提供了不同的类来定制路由行为，而这是用于 ASP.NET MVC 应用程序的类。创建路由后，我使用 `Add` 方法将其添加到 `RouteCollection` 对象中，同时传入我希望该路由被识别的名称以及路由本身。

![image](img/sq.jpg) **提示** 为路由命名是可选的，并且存在一种哲学观点认为，这样做会牺牲路由本应带来的清晰关注点分离。我对命名持宽松态度，但我将在第 16 章的“从特定路由生成 URL”一节中解释为什么这可能成为一个问题。

一种更方便的路由注册方式是使用 `RouteCollection` 类定义的 `MapRoute` 方法。清单 15-8 展示了如何使用此方法注册路由，其效果与上一个示例相同，但语法更简洁。

**清单 15-8**. 在 `RouteConfig.cs` 文件中使用 `MapRoute` 方法注册路由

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

这种方法更紧凑，主要是因为我不需要创建 `MvcRouteHandler` 类的实例（它在幕后为我完成了）。`MapRoute` 方法仅用于 MVC 应用程序。ASP.NET Web Forms 应用程序可以使用同样在 `RouteCollection` 类中定义的 `MapPageRoute` 方法。

## 使用简单路由

你可以通过启动示例应用程序来查看我对路由所做更改的效果。当浏览器尝试导航到应用程序的根 URL 时，你会看到一个错误，但如果你导航到与 `{controller}/{action}` 模式匹配的路由，你将看到类似图 15-4 所示的结果，该图展示了导航到 `/Admin/Index` 的效果。

![9781430265290_Fig15-04.jpg](img/9781430265290_Fig15-04.jpg)

图 15-4. 使用简单路由进行导航

我在清单 15-8 中的简单路由并未告知 MVC 框架如何响应根 URL 的请求，并且仅支持一个单一的、特定的 URL 模式。我暂时退一步，不采用 Visual Studio 在创建项目时添加到 `RouteConfig.cs` 文件中的功能，但我将在本章的其余部分向你展示如何构建更复杂的模式和路由。

## 单元测试：测试传入的 URL

我建议你对路由进行单元测试，以确保它们按预期处理传入的 URL，即使你选择不对应用程序的其余部分进行单元测试。在大型应用程序中，URL 模式可能会变得相当复杂，并且很容易创建出具有意外结果的东西。

在前面的章节中，为了避免创建在测试之间共享的通用辅助方法，我保持了每个单元测试描述的自包含性。对于本章，我采取了不同的方法。当你可以将多个测试批量放入单个方法时，测试应用程序的路由模式最为方便，而借助一些辅助方法，这会变得容易得多。

为了测试路由，我需要模拟 MVC 框架中的三个类：`HttpRequestBase`、`HttpContextBase` 和 `HttpResponseBase`。（最后一个类用于测试传出 URL，我将在下一章中介绍。）这些类共同重建了足以支持路由系统的 MVC 基础设施。我在 `UrlsAndRoutes.Tests` 单元测试项目中添加了一个名为 `RouteTests.cs` 的新单元测试文件，我的第一个添加项是创建模拟 `HttpContextBase` 对象的辅助方法，如下所示：

```
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Moq;
using System;
using System.Reflection;
using System.Web;
using System.Web.Routing;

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
```



```csharp
// 创建模拟上下文，使用请求和响应
Mock<HttpContextBase> mockContext = new Mock<HttpContextBase>();
mockContext.Setup(m => m.Request).Returns(mockRequest.Object);
mockContext.Setup(m => m.Response).Returns(mockResponse.Object);
// 返回模拟的上下文
return mockContext.Object;
```

这里的设置比看起来要简单。我通过 `HttpRequestBase` 类的 `AppRelativeCurrentExecutionFilePath` 属性暴露要测试的 URL，并通过模拟的 `HttpContextBase` 类的 `Request` 属性暴露 `HttpRequestBase`。我的下一个辅助方法让我能够测试路由：

```csharp
private void TestRouteMatch(string url, string controller, string action,
    object routeProperties = null, string httpMethod = "GET") {

    // 准备
    RouteCollection routes = new RouteCollection();
    RouteConfig.RegisterRoutes(routes);

    // 执行 - 处理路由
    RouteData result
        = routes.GetRouteData(CreateHttpContext(url, httpMethod));

    // 断言
    Assert.IsNotNull(result);
    Assert.IsTrue(TestIncomingRouteResult(result, controller,
        action, routeProperties));
}
```

这个方法的参数让我可以指定要测试的 URL、控制器和操作段变量的预期值，以及一个包含我已定义的任何其他变量预期值的对象。我将在本章和下一章中向你展示如何创建此类变量。我还为 HTTP 方法定义了一个参数，我将在“约束路由”部分对此进行解释。

`TestRouteMatch` 方法依赖于另一个方法 `TestIncomingRouteResult`，用于将路由系统获得的结果与我预期的段变量值进行比较。此方法使用 .NET 反射，以便我可以使用匿名类型来表达任何额外的段变量。如果这个方法看起来难以理解，不必担心，这只是为了让测试更方便；它并不是理解 MVC 的必要条件。以下是 `TestIncomingRouteResult` 方法：

```csharp
private bool TestIncomingRouteResult(RouteData routeResult,
    string controller, string action, object propertySet = null) {

    Func<object, object, bool> valCompare = (v1, v2) => {
        return StringComparer.InvariantCultureIgnoreCase
            .Compare(v1, v2) == 0;
    };

    bool result = valCompare(routeResult.Values["controller"], controller)
        && valCompare(routeResult.Values["action"], action);

    if (propertySet != null) {
        PropertyInfo[] propInfo = propertySet.GetType().GetProperties();
        foreach (PropertyInfo pi in propInfo) {
            if (!(routeResult.Values.ContainsKey(pi.Name)
                    && valCompare(routeResult.Values[pi.Name],
                    pi.GetValue(propertySet, null)))) {

                result = false;
                break;
            }
        }
    }
    return result;
}
```

我还需要一个方法来检查某个 URL 是否无效。正如你将看到的，这可能是定义 URL 架构的重要部分。

```csharp
private void TestRouteFail(string url) {

    // 准备
    RouteCollection routes = new RouteCollection();
    RouteConfig.RegisterRoutes(routes);

    // 执行 - 处理路由
    RouteData result = routes.GetRouteData(CreateHttpContext(url));

    // 断言
    Assert.IsTrue(result == null || result.Route == null);
}
```

`TestRouteMatch` 和 `TestRouteFail` 包含对 `Assert` 方法的调用，如果断言失败，该方法会抛出异常。由于 C# 异常会沿着调用堆栈向上传播，我可以创建简单的测试方法来测试一组 URL，并获得我所需的测试行为。以下是一个测试方法，用于测试我在清单 15-8 中定义的路由：

```csharp
[TestMethod]
public void TestIncomingRoutes() {

    // 检查期望的 URL
    TestRouteMatch("∼/Admin/Index", "Admin", "Index");

    // 检查值是否从段中获取
    TestRouteMatch("∼/One/Two", "One", "Two");

    // 确保段数过多或过少时无法匹配
    TestRouteFail("∼/Admin/Index/Segment");
    TestRouteFail("∼/Admin");
}
```

此测试使用 `TestRouteMatch` 方法检查我期望的 URL，并检查相同格式的 URL，以确保控制器和操作值能够正确地从 URL 段中获取。我使用 `TestRouteFail` 方法来确保应用程序不会接受具有不同段数的 URL。测试时，我必须在 URL 前加上波浪号（`∼`）字符，因为这是 ASP.NET 框架向路由系统呈现 URL 的方式。

请注意，我无需在测试方法中定义路由。这是因为我是通过 `RouteConfig` 类中的 `RegisterRoutes` 方法直接加载它们的。

## 定义默认值

当我请求应用程序的默认 URL 时出现错误，原因是它与我定义的路由不匹配。默认 URL 在路由系统中表示为 `∼/`，而此字符串中没有可以与简单路由模式定义的控制器和操作变量匹配的段。

我之前解释过，URL 模式是保守的，它们只会匹配具有指定段数的 URL。我还说过这是默认行为，改变此行为的一种方法是使用*默认值*。当 URL 不包含可以匹配到值的段时，就会应用默认值。清单 15-9 提供了一个包含默认值的路由示例。

**清单 15-9.** 在 `RouteConfig.cs` 文件中提供默认值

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
            routes.MapRoute("MyRoute", "{controller}/{action}",
                new { action = "Index" });
        }
    }
}
```

默认值作为匿名类型中的属性提供。在清单 15-9 中，我为操作变量提供了一个默认值 `Index`。此路由将匹配所有两段的 URL，与之前一样。例如，如果请求 URL [`mydomain.com/Home/Index`](http://mydomain.com/Home/Index)，路由将提取 `Home` 作为控制器的值，`Index` 作为操作的值。

现在我已经为操作段提供了默认值，该路由*也*将匹配单段 URL。处理单段 URL 时，路由系统将从唯一的 URL 段中提取控制器值，并使用操作变量的默认值。这样，我可以请求 URL [`mydomain.com/Home`](http://mydomain.com/Home) 并调用 `Home` 控制器上的 `Index` 操作方法。

我还可以更进一步，定义根本不包含任何段变量的 URL，仅依靠默认值来标识操作和控制器。例如，清单 15-10 展示了如何通过为两个段都提供默认值来映射应用程序的根 URL。

**清单 15-10.** 在 `RouteConfig.cs` 文件中提供操作和控制器默认值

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
            routes.MapRoute("MyRoute", "{controller}/{action}",
                new { controller = "Home", action = "Index" });
        }
    }
}
```



通过为`controller`和`action`变量提供默认值，我创建了一个能够匹配包含零个、一个或两个段落的 URL 的路由，如表 15-3 所示。

**表 15-3：匹配的 URL**

| 段落数量 | 示例 | 映射结果 |
| --- | --- | --- |
| 0 | `mydomain.com` | `controller = Home`，`action = Index` |
| 1 | `mydomain.com/Customer` | `controller = Customer`，`action = Index` |
| 2 | `mydomain.com/Customer/List` | `controller = Customer`，`action = List` |
| 3 | `mydomain.com/Customer/List/All` | 无匹配——段落过多 |

传入 URL 中包含的段落越少，我就越依赖默认值，直到接收到一个不含任何段落的 URL，此时仅使用默认值。您可以通过重新启动示例应用程序来观察默认值的效果。这次，当浏览器请求应用程序的根 URL 时，将使用`controller`和`action`段变量的默认值，这将引导 MVC 框架调用`Home`控制器上的`Index`操作方法，如图 15-5 所示。

![图 15-5](img/9781430265290_Fig15-05.jpg)

**图 15-5：使用默认值来扩展路由的匹配范围**

**单元测试：默认值**

我无需采取任何特殊操作即可使用辅助方法来测试定义了默认值的路由。以下是我在`RouteTests.cs`文件中为清单 15-10 中定义的路由对`TestIncomingRoutes`测试方法所做的修订：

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

唯一需要注意的是，我必须将默认 URL 指定为`~/`，因为这是 ASP.NET 向路由系统呈现 URL 的方式。如果我指定了用于定义路由的空字符串（`""`）或`/`，路由系统将抛出异常，测试将失败。

## 使用静态 URL 段

URL 模式中的段落并非都必须是变量。您也可以创建包含**静态段**的模式。假设我想匹配如下 URL，以支持以`Public`为前缀的 URL：

```
http://mydomain.com/Public/Home/Index
```

我可以通过使用如清单 15-11 所示的模式来实现这一点。

***清单 15-11：在`RouteConfig.cs`文件中包含静态段的 URL 模式***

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

这个新模式将只匹配包含三个段落的 URL，其中第一个段落**必须**是`Public`。另外两个段落可以包含任何值，并将用于`controller`和`action`变量。如果最后两个段落被省略，则将使用默认值。

我还可以创建包含同时具有静态和可变元素的段落的 URL 模式，例如清单 15-12 中所示的模式。

***清单 15-12：在`RouteConfig.cs`文件中包含混合段的 URL 模式***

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

此路由中的模式匹配任何第一个段落以字母`X`开头的两段 URL。`controller`的值取自第一个段落（不包括`X`）。`action`的值取自第二个段落。如果您启动应用程序并导航到`/XHome/Index`，可以观察到此路由的效果，其结果如图 15-6 所示。

![图 15-6](img/9781430265290_Fig15-06.jpg)

**图 15-6：在单个段落中混合静态和可变元素**

**路由顺序**

在清单 15-12 中，我定义了一个新路由，并将其放置在`RegisterRoutes`方法中所有其他路由之前。我这样做是因为路由是按照它们在`RouteCollection`对象中出现的顺序应用的。`MapRoute`方法将一个路由添加到集合的末尾，这意味着路由通常按照它们被定义的顺序应用。我说“通常”是因为存在一些方法可以将路由插入到特定位置。我倾向于不使用这些方法，因为按照定义顺序应用路由可以使应用程序的路由理解更简单。

路由系统尝试将传入的 URL 与最先定义的路由的 URL 模式进行匹配，并且仅在没有匹配时才继续到下一个路由。路由按顺序尝试，直到找到匹配项或路由集被耗尽。这样做的结果是，最具体的路由必须首先定义。我在清单 15-12 中添加的路由比其后的路由更具体。假设我颠倒了路由的顺序，如下所示：

```
...
routes.MapRoute("MyRoute", "{controller}/{action}",
    new { controller = "Home", action = "Index" });
routes.MapRoute("", "X{controller}/{action}");
...
```

那么，第一个路由（匹配**任何**包含零个、一个或两个段落的 URL）将被使用。更具体的路由（现在在列表中排在第二位）将永远不会被访问。新路由会排除 URL 开头的`X`，但旧路由不会这样做。因此，像这样的 URL：

```
http://mydomain.com/XHome/Index
```

将被定向到一个名为`XHome`的控制器，该控制器不存在，因此将向用户发送 404 未找到错误。

我可以结合静态 URL 段和默认值来为特定 URL 创建别名。如果您已经公开发布了您的 URL 模式，并且它与您的用户形成了约定，这将非常有用。在这种情况下，如果您重构应用程序，则需要保留以前的 URL 格式，以便用户创建的任何 URL 收藏夹、宏或脚本能够继续工作。假设我之前有一个名为`Shop`的控制器，现在已被`Home`控制器取代。清单 15-13 展示了如何创建路由来保留旧的 URL 模式。

***清单 15-13：在`RouteConfig.cs`文件中混合静态 URL 段和默认值***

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
```


```csharp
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

我添加的路由匹配任何两段式 URL，其中第一段是 `Shop`。操作值取自第二段 URL。URL 模式不包含控制器的变量段，因此会使用我提供的默认值。这意味着对 `Shop` 控制器上某个操作的请求会被转换为对 `Home` 控制器的请求。启动应用程序并导航到 `/Shop/Index` URL，即可看到此路由的效果。如图 15-7 所示，新路由使 MVC 框架定位到 `Home` 控制器中的 `Index` 操作方法。

![9781430265290_Fig15-07.jpg](img/9781430265290_Fig15-07.jpg)

图 15-7. 创建别名以保留 URL 架构

我可以更进一步，为那些已被重构且不再存在于控制器中的操作方法创建别名。为此，我创建一个静态 URL，并提供控制器和操作值作为默认值，如清单 15-14 所示。

**清单 15-14.**  在 `RouteConfig.cs` 文件中为控制器和操作创建别名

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

routes.MapRoute("ShopSchema2", "Shop/OldAction",
                new { controller = "Home", action = "Index" });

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

请注意，我再次将新路由放在首位定义。这是因为它比后续路由更具体。例如，如果对 `Shop/OldAction` 的请求由下一个定义的路由处理，那么得到的结果将不是我想要的。该请求将返回 404 未找到错误，而不是为了维护与客户端的约定而进行转换。

## 单元测试：测试静态段

我再次使用辅助方法来测试 URL 模式包含静态段的路由。以下是我添加到 `TestIncomingRoutes` 单元测试方法中的内容，用于测试清单 15-14 中添加的路由：

```csharp
...
[TestMethod]
public void TestIncomingRoutes() {
    TestRouteMatch("∼/", "Home", "Index");
    TestRouteMatch("∼/Customer", "Customer", "Index");
    TestRouteMatch("∼/Customer/List", "Customer", "List");
    TestRouteFail("∼/Customer/List/All");
    TestRouteMatch("∼/Shop/Index", "Home", "Index");
}
...
```

## 定义自定义段变量

控制器和操作段变量对 MVC 框架具有特殊含义，显然，它们对应于用于处理请求的控制器和操作方法。但这只是内置的段变量。我也可以定义自己的变量，如清单 15-15 所示。（我已删除上一节中的现有路由，以便重新开始。）

**清单 15-15.**  在 `RouteConfig.cs` 文件的 URL 模式中定义附加变量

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

路由的 URL 模式定义了标准的控制器和操作变量，以及一个名为 `id` 的自定义变量。此路由将匹配任何零到三段 URL。第三段的内容将分配给 `id` 变量，如果没有第三段，则使用默认值。

![image](img/sq.jpg) **警告**  某些名称是保留的，不能用作自定义段变量名。这些名称是 `controller`、`action` 和 `area`。前两个的含义显而易见，我将在下一章解释*区域*。

我可以通过使用 `RouteData.Values` 属性在操作方法中访问任何段变量。为了演示这一点，我在 `Home` 控制器中添加了一个名为 `CustomVariable` 的操作方法，如清单 15-16 所示。

**清单 15-16.**  在 `HomeController.cs` 文件的操作方法中访问自定义段变量

```csharp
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

此方法获取路由 URL 模式中自定义变量的值，并使用 `ViewBag` 将其传递给视图。要为操作方法创建视图，请创建 `Views/Home` 文件夹，右键单击该文件夹，从弹出菜单中选择“添加”![image](img/arrow.jpg) “MVC 5 视图页（Razor）”，并将名称设置为 `CustomVariable.cshtml`。单击“确定”按钮创建视图，并编辑内容以匹配清单 15-17。

**清单 15-17.**  `CustomVariable.cshtml` 文件的内容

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

要查看自定义段变量的效果，请启动应用程序并导航到 URL `/Home/CustomVariable/Hello`。将调用 `Home` 控制器中的 `CustomVariable` 操作方法，并从 `ViewBag` 中检索自定义段变量的值并传递给视图。您可以在图 15-8 中看到结果。

![9781430265290_Fig15-08.jpg](img/9781430265290_Fig15-08.jpg)

图 15-8. 显示自定义段变量的值

我在路由中为 `id` 段变量提供了默认值，这意味着如果您导航到 `/Home/CustomVariable`，将看到如图 15-9 所示的结果。

![9781430265290_Fig15-09.jpg](img/9781430265290_Fig15-09.jpg)

图 15-9. 自定义段变量的默认值

## 单元测试：测试自定义段变量


我在测试辅助方法中添加了对自定义路由段变量的支持。`TestRouteMatch` 方法现在有一个可选参数，该参数接受一个匿名类型，其中包含我要测试的属性名称及其预期值。以下是我对 `TestIncomingRoutes` 测试方法所做的修改，用于测试清单 15-15 中定义的路由：

```
...
[TestMethod]
public void TestIncomingRoutes() {
    TestRouteMatch("∼/", "Home", "Index", new { id = "DefaultId" });
    TestRouteMatch("∼/Customer", "Customer", "index", new { id = "DefaultId" });
    TestRouteMatch("∼/Customer/List", "Customer", "List",
        new { id = "DefaultId" });
    TestRouteMatch("∼/Customer/List/All", "Customer", "List", new { id = "All" });
    TestRouteFail("∼/Customer/List/All/Delete");
}
...
```

## 使用自定义变量作为操作方法参数

使用 `RouteData.Values` 属性只是访问自定义路由变量的方法之一。另一种方法则优雅得多。如果我定义的操作方法参数名称与 URL 模式变量名称匹配，MVC 框架就会将从 URL 中获取的值作为参数传递给操作方法。例如，我在清单 15-15 的路由中定义的自定义变量名为 `id`。我可以修改 `Home` 控制器中的 `CustomVariable` 操作方法，使其包含一个匹配的参数，如清单 15-18 所示。

**清单 15-18. 在 HomeController.cs 文件中添加操作方法参数**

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

当路由系统将 URL 与清单 15-18 中定义的路由匹配时，URL 中第三个段的值会被赋给自定义变量 `id`。MVC 框架会将段变量列表与操作方法参数列表进行比较，如果名称匹配，则将 URL 中的值传递给该方法。

我将 `id` 参数定义为 `string` 类型，但 MVC 框架会尝试将 URL 值转换为我所定义的任何参数类型。如果我将 `id` 参数声明为 `int` 或 `DateTime` 类型，那么我将收到从 URL 解析并转换为该类型实例的值。这是一个优雅且实用的功能，省去了我自己处理类型转换的麻烦。

![image](img/sq.jpg) **注意** MVC 框架使用*模型绑定*功能将 URL 中包含的值转换为 .NET 类型，并且可以处理比本例中更复杂的情况。我将在第 24 章中介绍模型绑定。

## 定义可选 URL 段

*可选* URL 段是指用户无需指定，但也没有为其指定默认值的段。清单 15-19 展示了一个示例，你可以看到，我通过将默认值设置为 `UrlParameter.Optional` 来指定一个段变量是可选的。

**清单 15-19. 在 RouteConfig.cs 文件中指定可选 URL 段**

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

无论是否提供了 `id` 段，此路由都会匹配 URL。表 15-4 展示了不同 URL 的匹配情况。

**表 15-4. 使用可选段变量匹配 URL**

| 段数 | 示例 URL | 映射到 |
| --- | --- | --- |
| 0 | [mydomain.com](http://mydomain.com) | controller = Home, action = Index |
| 1 | [mydomain.com/**Customer**](http://mydomain.com/Customer) | controller = Customer, action = Index |
| 2 | [mydomain.com/**Customer/List**](http://mydomain.com/Customer/List) | controller = Customer, action = List |
| 3 | [mydomain.com/**Customer/List/All**](http://mydomain.com/Customer/List/All) | controller = Customer, action = List, id = All |
| 4 | [mydomain.com/**Customer/List/All/Delete**](http://mydomain.com/Customer/List/All/Delete) | 不匹配——段数过多 |

从表中可以看出，只有当传入的 URL 中存在对应的段时，`id` 变量才会被添加到变量集合中。如果你需要知道用户是否为某个段变量提供了值，这个功能会很有用。当可选段变量没有提供值时，对应参数的值将为 `null`。我在清单 15-20 中更新了控制器，使其能够在未提供 `id` 段变量值时做出响应。

**清单 15-20. 在 HomeController.cs 文件中检查可选段变量**

```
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
            ViewBag.CustomVariable = id ?? "<no value>";
            return View();
        }

}
}
```

你可以在图 15-10 中看到启动应用程序并导航到 `/Home/CustomVariable` 控制器 URL（该 URL 未为 `id` 段变量定义值）的结果。

![9781430265290_Fig15-10.jpg](img/9781430265290_Fig15-10.jpg)

**图 15-10.** 检测 URL 何时不包含可选段变量的值

## 使用可选 URL 段强制关注点分离

一些专注于 MVC 模式中关注点分离的开发者不喜欢将段变量的默认值放在应用程序的路由中。如果这是一个问题，你可以结合使用 C# 可选参数和路由中的可选段变量来定义操作方法参数的默认值。例如，清单 15-21 展示了 `CustomVariable` 操作方法，为 `id` 参数定义了一个默认值，当 URL 不包含该值时将使用此默认值。

**清单 15-21. 在 HomeController.cs 文件中定义操作方法参数的默认值**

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

`id` 参数将始终有一个值（要么来自 URL，要么是默认值），因此我可以删除处理 `null` 值的代码。此操作方法结合我在清单 15-21 中定义的路由，在功能上等同于清单 15-22 中所示的路由：



### 等效路由

```
...
routes.MapRoute("MyRoute", "{controller}/{action}/{id}",
    new { controller = "Home", action = "Index", id = "DefaultId" });
...
```

区别在于，`id` 段变量的默认值是在控制器代码中定义的，而不是在路由定义中。

### 单元测试：可选 URL 段

测试可选 URL 段时需要注意的问题是：除非在 URL 中找到了值，否则该段变量不会添加到 `RouteData.Values` 集合中。这意味着，除非你正在测试包含可选段的 URL，否则不应在匿名类型中包含该变量。以下是针对清单 15-22 中定义的路由，对 `TestIncomingRoutes` 单元测试方法所做的更改。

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

改变 URL 模式默认保守性的另一种方法是接受可变数量的 URL 段。这允许你在单个路由中路由任意长度的 URL。通过将其中一个段变量指定为 *catchall*（通配符）来定义对可变段的支持，方法是在其前面加上星号（`*`），如清单 15-23 所示。

#### 在 RouteConfig.cs 文件中指定通配符变量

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

routes.MapRoute("MyRoute", "{controller}/{action}/{id}/ {*catchall}",
                new { controller = "Home", action = "Index",
                    id = UrlParameter.Optional });
        }
    }
}
```

我扩展了上一个示例中的路由，添加了一个通配符段变量，我富有想象力地将其命名为 `catchall`。现在，此路由将匹配*任何* URL，无论它包含多少个段，也无论这些段的值是什么。前三个段分别用于设置 `controller`、`action` 和 `id` 变量的值。如果 URL 包含其他段，则它们都将分配给 `catchall` 变量，如表 15-5 所示。

#### 使用通配符段变量匹配 URL

| 段数 | 示例 URL | 映射到 |
| --- | --- | --- |
| 0 | `/` | `controller = Home`, `action = Index` |
| 1 | `/Customer` | `controller = Customer`, `action = Index` |
| 2 | `/Customer/List` | `controller = Customer`, `action = List` |
| 3 | `/Customer/List/All` | `controller = Customer`, `action = List`, `id = All` |
| 4 | `/Customer/List/All/Delete` | `controller = Customer`, `action = List`, `id = All`, `catchall = Delete` |
| 5 | `/Customer/List/All/Delete/Perm` | `controller = Customer`, `action = List`, `id = All`, `catchall = Delete/Perm` |

此路由中的 URL 模式可以匹配的段数没有上限。请注意，通配符捕获的段以 *段* / *段* / *段* 的形式呈现。我需要负责处理该字符串以分解出各个段。

### 单元测试：测试通配符段变量

我可以像处理自定义变量一样处理通配符变量。唯一的区别是，我必须预期多个段会连接成一个值，例如 *段* / *段* / *段*。请注意，我不会收到前导或尾随的 `/` 字符。以下是使用清单 15-23 中定义的路由和表 15-5 中显示的 URL，对 `TestIncomingRoutes` 方法所做的更改，以演示如何测试通配符段：

```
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

### 按命名空间优先选择控制器

当传入的 URL 匹配路由时，MVC 框架会获取 `controller` 变量的值并查找相应的名称。例如，当 `controller` 变量的值为 `Home` 时，MVC 框架会查找名为 `HomeController` 的控制器。这是一个*非限定*的类名，这意味着如果不同命名空间中有两个或多个名为 `HomeController` 的类，MVC 框架将不知道该如何处理。

为了演示这个问题，在示例项目的根目录中创建一个名为 `AdditionalControllers` 的新文件夹，并添加一个新的 `Home` 控制器，将其内容设置为与清单 15-24 中的内容一致。

#### AdditionalControllers/HomeController.cs 文件的内容

```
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

当你启动应用程序时，将看到图 15-11 中所示的错误。

![9781430265290_Fig15-11.jpg](img/9781430265290_Fig15-11.jpg)

#### 当存在两个同名控制器时显示的错误

MVC 框架搜索名为 `HomeController` 的类，并找到了两个：一个在原始的 `RoutesAndUrls.Controllers` 命名空间中，另一个在新的 `RoutesAndUrls.AdditionalControllers` 命名空间中。如果你阅读图 15-11 中显示的错误文本，可以看到 MVC 框架友好地报告了它找到的类。

这个问题出现的频率可能比你预期的要高，尤其是在处理大型 MVC 项目，并且使用了来自其他开发团队或第三方供应商的控制器库时。例如，将与用户帐户相关的控制器命名为 `AccountController` 是很自然的，遇到命名冲突只是时间问题。

为了解决这个问题，我可以告诉 MVC 框架在尝试解析控制器类的名称时优先考虑某些命名空间，如清单 15-25 所示。

#### 在 RouteConfig.cs 文件中指定命名空间解析顺序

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
```



```csharp
routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
                new { controller = "Home", action = "Index",
                    id = UrlParameter.Optional
                } , new[] { "URLsAndRoutes.AdditionalControllers" });
        }
    }
}
```

我将命名空间表示为一个字符串数组，并在上述代码中告知 MVC 框架，在查找其他位置之前，优先在 `URLsAndRoutes.AdditionalControllers` 命名空间中查找。

如果在该命名空间中找不到合适的控制器，MVC 框架将恢复其常规行为，在所有可用的命名空间中查找。当你将此路由添加完成后启动应用，将看到如图 15-12 所示的结果。该图显示，对根 URL 的请求（该请求被转换为对 `Home` 控制器中 `Index` 操作方法的请求）已被发送至 `AdditionalControllers` 命名空间中的控制器。

![9781430265290_Fig15-12.jpg](img/9781430265290_Fig15-12.jpg)

图 15-12 优先使用指定命名空间中的控制器

添加到路由中的命名空间具有同等优先级。MVC 框架不会先检查第一个命名空间，再检查第二个，以此类推。例如，假设我将两个项目命名空间都添加到路由中，如下所示：

```csharp
...
routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
    new { controller = "Home", action = "Index", id = UrlParameter.Optional },
    new[] { "URLsAndRoutes.AdditionalControllers", "UrlsAndRoutes.Controllers" });
...
```

我会看到与图 15-11 相同的错误，因为 MVC 框架会尝试在添加到路由的*所有*命名空间中解析控制器类名。如果我希望优先使用一个命名空间中的某个控制器，而让所有其他控制器在另一个命名空间中解析，则需要创建多个路由，如清单 15-26 所示。

***清单 15-26*** 在 `RouteConfig.cs` 文件中使用多个路由控制命名空间解析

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

第一个路由适用于用户显式请求第一个段为 `Home` 的 URL 时，并将目标指向 `AdditionalControllers` 文件夹中的 `Home` 控制器。所有其他请求（包括未指定第一个段的请求）将由 `Controllers` 文件夹中的控制器处理。

我可以指示 MVC 框架*仅*在我指定的命名空间中查找。如果找不到匹配的控制器，框架将不会在其他位置搜索。清单 15-27 展示了如何使用此功能。

***清单 15-27*** 在 `RouteConfig.cs` 文件中禁用回退命名空间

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

`MapRoute` 方法返回一个 `Route` 对象。在之前的示例中，我一直忽略了这个返回值，因为我不需要对创建的路由进行任何调整。要禁用在其他命名空间中搜索控制器，我获取 `Route` 对象，并将 `DataTokens` 集合属性中的 `UseNamespaceFallback` 键设置为 `false`。

此设置将传递给负责查找控制器的组件，该组件称为*控制器工厂*，我将在第 19 章中详细讨论。添加此设置的效果是，无法由 `AdditionalControllers` 文件夹中的 `Home` 控制器满足的请求将会失败。

## 约束路由

在本章开头，我描述了 URL 模式在匹配段数时如何保守，而在匹配段内容时如何宽松。前几节解释了控制保守程度的不同技术：使用默认值、可选变量等使路由匹配更多或更少的段。

现在是时候看看如何控制匹配 URL 段内容时的宽松程度了：如何限制路由将匹配的 URL 集合。一旦我能够控制路由行为的这两个方面，我就可以创建精确如激光般的 URL 模式。

### 使用正则表达式约束路由

第一种技术是使用正则表达式约束路由。清单 15-28 包含一个示例。

***清单 15-28*** 在 `RouteConfig.cs` 文件中使用正则表达式约束路由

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
               new { controller = "Home", action = "Index", id = UrlParameter.Optional },
               new { controller = "^H.*" },
               new[] { "URLsAndRoutes.Controllers" });
        }
    }
}
```

约束通过将其作为参数传递给 `MapRoute` 方法来定义。与默认值类似，约束以匿名类型表示，其中类型的属性对应于它们所约束的段变量的名称。在此示例中，我使用了一个带有正则表达式的约束，该正则表达式仅匹配 `controller` 变量值以字母 `H` 开头的 URL。

![image](img/sq.jpg) **注意** 默认值在检查约束之前应用。因此，例如，如果我请求 URL `/`，则会应用 `controller` 的默认值 `Home`。然后检查约束，由于 `controller` 值以 `H` 开头，默认 URL 将匹配该路由。

### 将路由约束到一组特定值

正则表达式可以约束路由，使得只有 URL 段的特定值才能导致匹配。我使用竖线（`|`）字符来实现这一点，如清单 15-29 所示。

***清单 15-29*** 在 `RouteConfig.cs` 文件中将路由约束到一组特定的段变量值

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
```



`routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
               new { controller = "Home", action = "Index", id = UrlParameter.Optional },
               new { controller = "^H.*", action = "^Index$|^About$" },
               new[] { "URLsAndRoutes.Controllers" });
        }
    }
}
```

此约束将允许路由仅匹配 `action` 段值为 `Index` 或 `About` 的 URL。约束是共同应用的，因此对 `action` 变量值的限制与对 `controller` 变量值的限制相结合。这意味着 Listing 15-29 中的路由仅在 `controller` 变量以字母 `H` 开头且 `action` 变量为 `Index` 或 `About` 时匹配 URL。现在您应该明白我所说的创建精确路由的含义了。

## 使用 HTTP 方法约束路由

可以通过约束路由，使其仅在通过特定 HTTP 方法请求时才匹配 URL，如 Listing 15-30 所示。

***Listing 15-30***. 在 `RouteConfig.cs` 文件中基于 HTTP 方法约束路由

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

routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
               new { controller = "Home", action = "Index", id = UrlParameter.Optional },
               new {
                   controller = "^H.*", action = "Index|About",
                   httpMethod = new HttpMethodConstraint("GET")
               },
               new[] { "URLsAndRoutes.Controllers" });
        }
    }
}
```

指定 HTTP 方法约束的格式略显奇特。属性的名称无关紧要，只要它被赋值为 `HttpMethodConstraint` 类的实例即可。在清单中，我将约束属性命名为 `httpMethod`，以帮助将其与我之前定义的基于值的约束区分开来。

![image](img/sq.jpg) **注意** 通过 HTTP 方法约束路由的能力与使用 `HttpGet` 和 `HttpPost` 等属性限制操作方法的能力无关。路由约束在请求管道中更早地被处理，它们决定了处理请求所需的控制器和操作方法的名称。操作方法属性用于确定控制器将使用哪个具体的操作方法来处理请求。我将在 第 16 章 中详细介绍如何处理不同类型的 HTTP 方法（包括更不常见的如 `PUT` 和 `DELETE`）。

我将想要支持的 HTTP 方法名称作为字符串参数传递给 `HttpMethodConstraint` 类的构造函数。在清单中，我将路由限制为 `GET` 请求，但我可以轻松地添加对其他方法的支持，如下所示：

```
...
httpMethod = new HttpMethodConstraint("GET", "POST") },
...
```

### 单元测试：路由约束

在测试受约束的路由时，测试将要匹配的 URL 以及您试图排除的 URL 非常重要，这可以通过使用本章开头介绍的辅助方法来完成。以下是我用于测试 Listing 15-30 中定义的路由的 `TestIncomingRoutes` 测试方法的更改：

```
...
[TestMethod]
public void TestIncomingRoutes() {
    **TestRouteMatch("~/", "Home", "Index");**
    **TestRouteMatch("~/Home", "Home", "Index");**
    **TestRouteMatch("~/Home/Index", "Home", "Index");**

**TestRouteMatch("~/Home/About", "Home", "About");**
    **TestRouteMatch("~/Home/About/MyId", "Home", "About", new { id = "MyId" });**
    **TestRouteMatch("~/Home/About/MyId/More/Segments", "Home", "About",**
        **new {**
            **id = "MyId",**
            **catchall = "More/Segments"**
**});**

**TestRouteFail("~/Home/OtherAction");**
    **TestRouteFail("~/Account/Index");**
    **TestRouteFail("~/Account/About");**
}
...
```

## 使用类型和值约束

MVC 框架包含许多内置约束，可用于根据段变量的类型和值来限制路由匹配的 URL。在 Listing 15-31 中，您可以看到我如何将其中一个约束应用于示例应用程序的路由配置。

***Listing 15-31***. 在 `RouteConfig.cs` 文件中使用内置的类型/值约束

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;
using System.Web.Mvc.Routing.Constraints;

namespace UrlsAndRoutes {
    public class RouteConfig {

public static void RegisterRoutes(RouteCollection routes) {

routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
               new { controller = "Home", action = "Index", id = UrlParameter.Optional },
               new {
                   controller = "^H.*", action = "Index|About",
                   httpMethod = new HttpMethodConstraint("GET"),
                   id = new RangeRouteConstraint(10, 20)
               },
               new[] { "URLsAndRoutes.Controllers" });
        }
    }
}
```

在位于 `System.Web.Mvc.Routing.Constraints` 命名空间中的约束类中，检查段变量是否为不同 C# 类型的值，并可以执行基本检查。在清单中，我使用了 `RangeRouteConstraint` 类，它检查为段变量提供的值是否为有效的 `int` 值，并且该值落在两个边界之间——在本例中为 10 和 20。Table 15-6 描述了完整的约束类集合。并非所有约束都接受参数，因此我展示了类名，因为它们将用于配置路由。暂时忽略 *Attribute Constraint* 列。我将在本章后面介绍属性路由功能时再提及它。

Table 15-6. 路由约束类

| 名称 | 描述 | 属性约束 |
| --- | --- | --- |
| `AlphaRouteConstraint()` | 匹配字母字符，不区分大小写（A–Z, a–z） | `alpha` |
| `BoolRouteConstraint()` | 匹配可以解析为 `bool` 的值 | `bool` |
| `DateTimeRouteConstraint()` | 匹配可以解析为 `DateTime` 的值 | `datetime` |
| `DecimalRouteConstraint()` | 匹配可以解析为 `decimal` 的值 | `decimal` |
| `DoubleRouteConstraint()` | 匹配可以解析为 `double` 的值 | `double` |
| `FloatRouteConstraint()` | 匹配可以解析为 `float` 的值 | `float` |
| `IntRouteConstraint()` | 匹配可以解析为 `int` 的值 | `int` |
| `LengthRouteConstraint(len)` `LengthRouteConstraint(min, max)` | 匹配具有指定字符数的值，或长度在 `min` 和 `max` 字符之间的值。 | `length(len)` `length(min, max)` |
| `LongRouteConstraint()` | 匹配可以解析为 `long` 的值 | `long` |
| `MaxRouteConstraint(val)` | 匹配小于 `val` 的 `int` 值 | `max(val)` |
| `MaxLengthRouteConstraint(len)` | 匹配不超过 `len` 个字符的字符串 | `maxlength(len)` |
| `MinRouteConstraint(val)` | 匹配大于 `val` 的 `int` 值 | `min(val)` |
| `MinLengthRouteConstraint(len)` | 匹配至少 `len` 个字符的字符串 | `minlength(len)` |
| `RangeRouteConstraint(min, max)` | 匹配介于 `min` 和 `max` 之间的 `int` 值 | `range(min, max)` |



您可以通过使用`CompoundRouteConstraint`类为单个段变量组合不同的约束，该类接受一个约束数组作为其构造函数参数。在清单 15-32 中，您可以看到我如何使用此功能将`AlphaRouteConstraint`和`MinLengthRouteConstraint`同时应用于`id`段变量，以确保路由仅匹配那些完全由字母组成且长度至少为六个字符的字符串值。

**清单 15-32**. 在`RouteConfig.cs`文件中组合路由约束

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;
using System.Web.Mvc.Routing.Constraints;

namespace UrlsAndRoutes {
    public class RouteConfig {

public static void RegisterRoutes(RouteCollection routes) {

routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
               new { controller = "Home", action = "Index", id = UrlParameter.Optional },
               new {
                   controller = "^H.*", action = "Index|About",
                   httpMethod = new HttpMethodConstraint("GET"),
                   id = new CompoundRouteConstraint(new IRouteConstraint[] {
                        new AlphaRouteConstraint(),
                        new MinLengthRouteConstraint(6)
                    })
               },
               new[] { "URLsAndRoutes.Controllers" });
        }
    }
}
```

**定义自定义约束**

如果标准约束无法满足您的需求，您可以通过实现`IRouteConstraint`接口来定义自己的自定义约束。为了演示此功能，我在示例项目中添加了一个`Infrastructure`文件夹，并创建了一个名为`UserAgentConstraint.cs`的新类文件，其内容如清单 15-33 所示。

**清单 15-33**. `UserAgentConstraint.cs`文件的内容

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

`IRouteConstraint`接口定义了`Match`方法，实现类可以使用该方法向路由系统指示其约束是否已满足。`Match`方法的参数提供了对客户端请求、正在评估的路由、约束的参数名称、从 URL 中提取的段变量以及请求是检查传入还是传出 URL 的详细信息。在此示例中，我检查了客户端请求的`UserAgent`属性值，看它是否包含传递给构造函数的值。清单 15-34 展示了在路由中使用自定义约束的情况。

**清单 15-34**. 在`RouteConfig.cs`文件的路由中应用自定义约束

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;
using System.Web.Mvc.Routing.Constraints;
using UrlsAndRoutes.Infrastructure;

namespace UrlsAndRoutes {
    public class RouteConfig {

public static void RegisterRoutes(RouteCollection routes) {

routes.MapRoute("ChromeRoute", "{*catchall}",
                new { controller = "Home", action = "Index" },
                new { customConstraint = new UserAgentConstraint("Chrome") },
                new[] { "UrlsAndRoutes.AdditionalControllers" });

routes.MapRoute("MyRoute", "{controller}/{action}/{id}/{*catchall}",
               new { controller = "Home", action = "Index", id = UrlParameter.Optional },
               new {
                   controller = "^H.*", action = "Index|About",
                   httpMethod = new HttpMethodConstraint("GET"),
                   id = new CompoundRouteConstraint(new IRouteConstraint[] {
                        new AlphaRouteConstraint(),
                        new MinLengthRouteConstraint(6)
                    })
               },
               new[] { "URLsAndRoutes.Controllers" });
        }
    }
}
```

在此清单中，我约束了第一个路由，使其仅匹配来自用户代理字符串包含`Chrome`的浏览器的请求。如果路由匹配，则无论所请求 URL 的结构和内容如何，请求都将被发送到`AdditionalControllers`文件夹中定义的`Home`控制器的`Index`操作方法。URL 模式仅包含一个全捕获段变量，这意味着`controller`和`action`段变量的值将始终取自默认值，而不是 URL 本身。

第二个路由将匹配所有其他请求，并定位到`Controllers`文件夹中的控制器，但需遵守我在上一节中应用的类型和值约束。这些路由的效果是，一种浏览器始终会到达应用程序中的同一位置。您可以在图 15-13 中看到这一点，该图显示了使用 Google Chrome 导航到应用程序的效果。

![9781430265290_Fig15-13.jpg](img/9781430265290_Fig15-13.jpg)

**图 15-13**. 使用 Google Chrome 浏览器导航到应用程序

图 15-14 显示了使用 Internet Explorer 导航到示例应用程序的结果。（请注意，由于我在上一节中应用的约束，我必须添加一个包含六个或更多字母字符的第三个段，才能使第二个路由匹配 URL。）

![9781430265290_Fig15-14.jpg](img/9781430265290_Fig15-14.jpg)

**图 15-14**. 使用 Internet Explorer 导航到应用程序

![image](img/sq.jpg) **注意** 需要说明的是，因为这是我经常收到愤怒来信的原因，我并不是建议您限制应用程序使其仅支持一种浏览器。我使用用户代理字符串仅仅是为了演示自定义路由约束，并且我相信所有浏览器都应享有平等机会。我真的很讨厌那些试图将其浏览器偏好强加给用户的网站。

**使用属性路由**

本章到目前为止的所有示例都是使用一种称为*基于约定的路由*的技术定义的。MVC 5 增加了一种称为*属性路由*的新技术支持，在这种技术中，路由是通过直接应用于控制器类的 C#属性来定义的。在接下来的几节中，我将向您展示如何使用属性创建和配置路由，这些属性可以与标准的基于约定的路由自由混合使用。

**约定路由与属性路由**

属性路由是 MVC 5 的主要新增功能之一，但我必须承认我并不是它的粉丝。正如我在第 3 章中所述，MVC 模式的主要目标之一是将应用程序的不同部分分离，使其更易于编写、测试和维护。我更喜欢基于约定的路由，因为控制器对应用程序的路由配置没有了解或依赖。相比之下，我发现属性路由混淆了问题，模糊了应用程序两个重要组件之间的界限。




话虽如此，从 MVC 5 开始，属性路由作为 MVC 框架的一部分得到支持，你应该阅读以下部分并自行判断。我不喜欢某个功能这一事实，不应阻止你对其在项目中的使用给予应有的考虑。

好消息是，这两种创建路由的方法都使用相同的基础设施，这意味着，正如你将在后续章节中看到的，你可以在单个项目中同时使用这两种方法，而不会产生不良影响。

## 启用和应用属性路由

属性路由默认是禁用的，需要通过 `MapMvcAttributeRoutes` 扩展方法来启用，该方法在传递给静态 `RegisterRoutes` 方法的 `RouteCollection` 对象上调用。我已在 清单 15-35 的 `RouteConfig.cs` 文件中添加了此方法调用，并简化了应用程序中的路由，以便专注于使用属性。

**清单 15-35.** 在 `RouteConfig.cs` 文件中启用属性路由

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

routes.MapMvcAttributeRoutes();

routes.MapRoute("Default", "{controller}/{action}/{id}",
                new { controller = "Home", action = "Index",
                    id = UrlParameter.Optional },
                new[] { "UrlsAndRoutes.Controllers" });
        }
    }
}
```

调用 `MapMvcAttributeRoutes` 方法会使路由系统检查应用程序中的控制器类，并查找配置路由的属性。最重要的属性是 `Route`，你可以在 清单 15-36 中看到我如何将其应用于 `Customer` 控制器。

**清单 15-36.** 在 `CustomerController.cs` 文件中应用 `Route` 属性

```
using System.Web.Mvc;

namespace UrlsAndRoutes.Controllers {
    public class CustomerController : Controller {

[Route("Test")]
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

这是 `Route` 属性的基本用法，即为操作方法定义静态路由。`Route` 定义了两个属性，如 表 15-7 所述。

表 15-7. `Route` 属性支持的参数

| 名称 | 描述 |
| --- | --- |
| Name | 为路由分配一个名称，用于从特定路由生成传出 URL |
| Template | 定义用于匹配目标操作方法的 URL 的模式 |

如果你在应用 `Route` 属性时只提供一个值（就像我在清单中所做的那样），则该值被视为用于匹配路由的模式。`Route` 属性的模式遵循与基于约定的路由相同的结构，尽管在约束路由匹配方面存在一些差异（我将在本章后面的“应用路由约束”部分中描述）。在此示例中，我使用 `Route` 属性指定可以通过 URL `/Test` 访问 `Customer` 控制器上的 `Index` 操作。你可以在 图 15-15 中看到结果。我将在第 16 章中向你展示如何使用 `Name` 属性。

![9781430265290_Fig15-15.jpg](img/9781430265290_Fig15-15.jpg)

图 15-15. 应用 `Route` 属性创建静态路由的效果

当操作方法使用 `Route` 属性修饰时，它将无法再通过 `RouteConfig.cs` 文件中定义的基于约定的路由进行访问。对于我的示例，这意味着无法再通过 `/Customer/Index` URL 访问 `Customer` 控制器的 `Index` 操作。

![image](img/sq.jpg) **警告** 即使属性路由被禁用，`Route` 属性也会阻止基于约定的路由定位到操作方法。请务必在 `RouteConfig.cs` 文件中调用 `MapMvcAttributeRoutes` 方法，否则你将创建无法访问的操作方法。

`Route` 属性仅影响它所应用的方法，这意味着虽然可以通过 `/Test` URL 访问 `Customer` 控制器中的 `Index` 操作方法，但 `List` 操作仍必须使用 `/Customer/List` URL 来定位。

![image](img/sq.jpg) **提示** 你可以多次将 `Route` 属性应用于同一个操作方法，每次应用都会创建一个新路由。

## 使用段变量创建路由

属性路由功能支持基于约定的路由的所有相同功能，尽管是通过属性来表达的。这包括创建包含段变量的路由，你可以在 清单 15-37 中看到此类路由的示例。

**清单 15-37.** 在 `CustomerController.cs` 文件中创建包含段变量的属性路由

```
using System.Web.Mvc;

namespace UrlsAndRoutes.Controllers {
    public class CustomerController : Controller {

[Route("Test")]
        public ActionResult Index() {
            ViewBag.Controller = "Customer";
            ViewBag.Action = "Index";
            return View("ActionName");
        }

[Route("Users/Add/{user}/{id}")]
        public string Create(string user, int id) {
            return string.Format("User: {0}, ID: {1}", user, id);
        }

public ActionResult List() {
            ViewBag.Controller = "Customer";
            ViewBag.Action = "List";
            return View("ActionName");
        }
    }
}
```

我添加了一个名为 `Create` 的操作方法，它接受 `string` 和 `int` 参数。为简单起见，我从该方法返回一个 `string` 结果，这样我就不必创建视图。我使用 `Route` 属性定义的路由将静态前缀 (`Users/Add`) 与对应于方法参数的 `user` 和 `id` 段变量混合在一起。MVC 框架使用模型绑定功能（我在第 25 章中描述）将段变量值转换为正确的类型，以便调用 `Create` 方法。图 15-16 显示了导航到 URL `/Users/Add/Adam/100` 的效果。

![9781430265290_Fig15-16.jpg](img/9781430265290_Fig15-16.jpg)

图 15-16. 导航到包含段变量的 URL

请注意，`Route` 属性的每个实例都是独立运行的，这意味着我可以创建完全不同的路由来定位控制器中的每个操作方法，如 表 15-8 所述。

表 15-8. Customer 控制器中的操作及其定位路由

| 操作 | URL |
| --- | --- |
| Index | `/Test` |
| Create | `/Users/Add/Adam/100`（或最后两个段的任意值） |
| List | `/Customer/List`（通过 `RouteConfig.cs` 文件中定义的路由） |

## 应用路由约束

使用属性定义的路由可以像在 `RouteConfig.cs` 文件中定义的路由一样进行约束，尽管技术更直接。为了演示其工作原理，我向 `Customer` 控制器添加了一个额外的操作方法，如 清单 15-38 所示。

**清单 15-38.** 向 `CustomerController.cs` 文件添加操作方法和路由

```
using System.Web.Mvc;
```


```csharp
namespace UrlsAndRoutes.Controllers {
    public class CustomerController : Controller {

        [Route("Test")]
        public ActionResult Index() {
            ViewBag.Controller = "Customer";
            ViewBag.Action = "Index";
            return View("ActionName");
        }

        [Route("Users/Add/{user}/{id:int}")]
        public string Create(string user, int id) {
            return string.Format("Create Method - User: {0}, ID: {1}", user, id);
        }

        [Route("Users/Add/{user}/{password}")]
        public string ChangePass(string user, string password) {
            return string.Format("ChangePass Method - User: {0}, Pass: {1}",
                user, password);
        }

        public ActionResult List() {
            ViewBag.Controller = "Customer";
            ViewBag.Action = "List";
            return View("ActionName");
        }
    }
}
```

新的操作方法 `ChangePass` 接受两个字符串参数。但我使用了 `Route` 特性，将该操作与 `Create` 操作方法相同的 URL 模式关联起来：静态前缀 `/Users/Add`，后跟两个段变量。为了区分这两个操作，我对 `Create` 方法的 `Route` 特性应用了一个约束，如下所示：

```csharp
...
[Route("Users/Add/{user}/{id :int }")]
...
```

我在段变量名 `id` 后面加了一个冒号，然后是 `int`。这告诉路由系统，`Create` 操作方法只应处理那些为 `id` 段提供的值是有效 `int` 值的请求。`int` 约束对应于 `IntRouteConstraint` 约束类，表 15-6 列出了可用于访问内置类型和值约束的约束名称集。

你可以通过启动应用程序并请求 `/Users/Add/Adam/100` 和 `/Users/Add/Adam/Secret` URL 来查看约束的效果。第一个 URL 的最后一个段是有效的 `int`，因此被定向到 `Create` 方法。第二个 URL 的最后一个段不是 `int` 值，因此被定向到 `ChangePass` 方法，如图 15-17 所示。

![9781430265290_Fig15-17.jpg](img/9781430265290_Fig15-17.jpg)

图 15-17. 通过 `Route` 特性应用约束的效果

## 组合约束

你可以对段变量应用多个约束，以进一步限制路由匹配的值范围。在清单 15-39 中，你可以看到我如何为 `ChangePass` 方法的路由组合了 `alpha` 和 `length` 约束。

**清单 15-39**. 在 `CustomerController.cs` 文件中向路由应用多个约束

```csharp
...
[Route("Users/Add/{user}/{password :alpha:length(6) }")]
public string ChangePass(string user, string password) {
    return string.Format("ChangePass Method - User: {0}, Pass: {1}",
        user, password);
}
...
```

多个约束使用与单个约束相同的格式链接在一起：一个冒号，后跟约束名称，如果需要，再跟括号中的值。此示例中特性创建的路由将只匹配恰好包含六个字符的字母字符串。

![image](img/sq.jpg) **警告** 应用约束时要小心。由 `Route` 特性定义的路由与在 `RouteConfig.cs` 文件中定义的路由工作方式相同，对于无法匹配到操作方法的 URL，浏览器将收到 404—未找到结果。始终定义一个无论 URL 包含什么值都能匹配的回退路由。

## 使用路由前缀

你可以使用 `RoutePrefix` 特性定义一个公共前缀，该前缀将应用于控制器中定义的所有路由。当你有多个操作方法应使用相同的 URL 根目录进行定位时，这非常有用。在清单 15-40 中，你可以看到我如何将 `RoutePrefix` 特性应用于 `CustomerController`。

**清单 15-40**. 在 `CustomerController.cs` 文件中设置公共路由前缀

```csharp
using System.Web.Mvc;

namespace UrlsAndRoutes.Controllers {
    [RoutePrefix("Users")]
    public class CustomerController : Controller {

        [Route("∼/Test")]
        public ActionResult Index() {
            ViewBag.Controller = "Customer";
            ViewBag.Action = "Index";
            return View("ActionName");
        }

        [Route("Add/{user}/{id:int}")]
        public string Create(string user, int id) {
            return string.Format("Create Method - User: {0}, ID: {1}", user, id);
        }

        [Route("Add/{user}/{password}")]
        public string ChangePass(string user, string password) {
            return string.Format("ChangePass Method - User: {0}, Pass: {1}",
                user, password);
        }

        public ActionResult List() {
            ViewBag.Controller = "Customer";
            ViewBag.Action = "List";
            return View("ActionName");
        }
    }
}
```

我使用 `RoutePrefix` 特性指定操作方法的路由应以 `Users` 作为前缀。定义了前缀后，我可以更新 `Create` 和 `ChangePass` 操作方法的 `Route` 特性，以移除前缀。MVC 框架在创建路由时会自动将前缀与 URL 模式组合起来。

请注意，我还更改了应用于 `Index` 操作方法的 `Route` 特性的 URL 模式，如下所示：

```csharp
...
[Route("∼/Test")]
...
```

在 URL 前加上 `∼/` 告诉 MVC 框架，我不想将 `RoutePrefix` 特性应用于 `Index` 操作方法，这意味着它仍然可以通过 URL `/Test` 访问。

## 总结

在本章中，我深入探讨了路由系统。你已经了解了如何通过约定或特性来定义路由。你已经了解了传入的 URL 是如何匹配和处理的，以及如何通过更改 URL 段的匹配方式、使用默认值和可选段来自定义路由。我还向你展示了如何使用内置约束和自定义约束类来约束路由，以缩小它们匹配的请求范围。

在下一章中，我将向你展示如何从视图中的路由生成传出 URL，以及如何使用 MVC 框架的*区域*功能，该功能依赖于路由系统，可用于管理大型和复杂的 MVC 框架应用程序。

