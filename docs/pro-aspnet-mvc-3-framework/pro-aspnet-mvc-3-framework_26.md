# 第 11 章 ■ URL、路由与区域

![图 129](img/index-369_1.png)

*图 11-8. 使用自定义`RouteBase`实现的路由请求*

### 生成出站 URL

为了支持出站 URL 生成，我们需要实现`GetVirtualPath`方法。同样，如果无法处理该请求，我们通过返回`null`来告知路由系统。否则，我们返回一个`VirtualPathData`类的实例。清单 11-46 展示了我们的实现。

*清单 11-46. 实现`GetVirtualPath`方法*

```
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
```

我们一直在使用匿名类型传递段变量和其他细节，但在幕后，路由系统会将这些转换为`RouteValueDictionary`对象。因此，例如，当我们在视图中添加如下内容时：

```
@Html.ActionLink("点击我", "GetLegacyURL", new { legacyURL =
"~/articles/Windows_3.1_Overview.html" })
```

使用`legacyURL`属性创建的匿名类型会被转换为包含同名键的`RouteValueDictionary`类。在这个例子中，我们决定如果存在名为`legacyURL`的键，并且其值是传递给构造函数的 URL 之一，我们就可以处理出站 URL 的请求。我们可以更具体地检查`controller`和`action`的值，但对于一个简单的示例来说，这已经足够了。

如果匹配成功，我们会创建一个新的`VirtualPathData`实例，传入当前对象的引用和出站 URL。我们使用了`UrlHelper`类的`Content`方法，将应用程序相对 URL 转换为可以传递给浏览器的 URL。不幸的是，路由系统会在 URL 前额外添加一个`/`，因此我们必须注意从生成的 URL 中移除开头的字符。

### 创建自定义路由处理程序

我们在路由中一直依赖`MvcRouteHandler`，因为它将路由系统连接到 MVC 框架。而且，由于我们的重点是 MVC，这几乎是我们始终需要的。即便如此，路由系统允许我们通过实现`IRouteHandler`接口来定义自己的路由处理程序。清单 11-47 提供了一个演示。

*清单 11-47. 实现`IRouteHandler`接口*

```
using System.Web;
using System.Web.Routing;

namespace URLsAndRoutes.Infrastructure {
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

`IRouteHandler`接口的目的是提供一种生成`IHttpHandler`接口实现的方法，该接口负责处理请求。在这些接口的 MVC 实现中，会查找控制器、调用操作方法、渲染视图，并将结果写入响应。我们的实现稍微简单一些。它只是将单词`Hello`写入客户端（不是包含该单词的 HTML 文档，而只是文本）。我们可以在定义路由时注册自定义处理程序，如清单 11-48 所示。

![图 130](img/index-371_1.png)

*清单 11-48. 在路由中使用自定义路由处理程序*

```
public static void RegisterRoutes(RouteCollection routes) {
    routes.Add(new Route("SayHello", new CustomRouteHandler()));
    routes.MapRoute("MyRoute", "{controller}/{action}/{id}",
        new { controller = "Home", action = "Index", id = UrlParameter.Optional });
}
```



### 当我们请求 URL `/SayHello` 时，我们的处理程序会处理该请求。图 11-9 展示了结果。

*图 11-9. 使用自定义请求处理程序*

实现自定义路由处理意味着要承担通常由框架代为处理的功能，例如控制器和操作的解析。但这确实赋予了您极大的自由度。您可以选用 MVC 框架的某些部分而忽略其他部分，甚至可以实现一个全新的架构模式。

### 使用区域

MVC 框架支持将 Web 应用程序组织成*区域*，每个区域代表应用程序的一个功能片段，例如管理、计费、客户支持等。这在大型项目中非常有用，因为如果所有控制器、视图和模型都放在单一文件夹集中，管理起来会变得困难。

每个 MVC 区域都有自己的文件夹结构，使您能够将所有内容分开。这使得项目元素与应用程序的每个功能区域的对应关系更加清晰。这有助于多个开发人员在项目上协同工作，而不会相互冲突。

区域的支持主要依赖于路由系统，这就是为什么我们选择在介绍 URL 和路由的同时介绍此功能。在本节中，我们将向您展示如何在 MVC 项目中设置和使用区域。

我们为本部分内容创建了一个新的 MVC 项目。我们使用了 Internet 应用程序模板，并将项目命名为 `WorkingWithAreas`。

![图片 131](img/index-372_1.jpg)

第 11 章 ■ URL、路由和区域

### 创建区域

要向 MVC 应用程序添加区域，请在解决方案资源管理器窗口中右键单击项目项，然后选择“添加”→“区域”。Visual Studio 将提示您输入区域名称，如图 11-10 所示。在本例中，我们创建了一个名为 `Admin` 的区域。这是一个非常常见的区域，因为许多 Web 应用程序需要将面向客户的功能和管理功能分开。单击“添加”按钮创建区域。

*图 11-10. 向 MVC 应用程序添加区域*

单击“添加”后，您会看到项目发生了一些变化。首先，项目中包含了一个名为 `Areas` 的新顶级文件夹。该文件夹包含一个名为 `Admin` 的文件夹，代表我们刚刚创建的区域。如果我们创建其他区域，这里会创建其他文件夹。

在 `Areas/Admin` 文件夹内，您会看到我们有一个迷你 MVC 项目。其中有名为 `Controllers`、`Models` 和 `Views` 的文件夹。前两个是空的，但 `Views` 文件夹包含一个 `Shared` 文件夹（以及一个配置视图引擎的 `Web.config` 文件，但我们对此不感兴趣，直到第 15 章才会涉及）。

另一个变化是存在一个名为 `AdminAreaRegistration.cs` 的文件，其中包含 `AdminAreaRegistration` 类，如清单 11-49 所示。

*清单 11-49. `AdminAreaRegistration` 类*

```
using System.Web.Mvc;

namespace WorkingWithAreas.Areas.Admin {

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

这个类中值得关注的部分是 `RegisterArea` 方法。从清单中可以看出，此方法注册了一个 URL 模式为 `Admin/{controller}/{action}/{id}` 的路由。我们可以在此方法中定义其他路由，这些路由将专属于此区域。

> **警告** 如果您为路由指定了名称，则必须确保这些名称在整个应用程序中是唯一的，而不仅仅是在其所属的区域中。

我们无需采取任何操作来确保此注册方法被调用。它由 `Global.asax` 的 `Application_Start` 方法自动为我们处理，您可以在清单 11-50 中看到。

*清单 11-50. 从 `Global.asax` 调用的区域注册*


```csharp
protected void Application_Start() {

AreaRegistration.RegisterAllAreas();

RegisterGlobalFilters(GlobalFilters.Filters);

RegisterRoutes(RouteTable.Routes);

}
```

对静态方法 `AreaRegistration.RegisterAllAreas` 的调用会使 MVC 框架遍历应用程序中的所有类，找到那些派生自 `AreaRegistration` 类的类，并对每个类调用 `RegisterArea` 方法。

■ **警告** 不要更改 `Application_Start` 方法中与路由相关的语句顺序。如果在调用 `AreaRegistration.RegisterAllAreas` 之前调用 `RegisterRoutes`，那么你的路由将在区域路由之前定义。由于路由是按顺序评估的，这意味着对区域控制器的请求很可能会匹配到错误的路由。

传递给每个区域 `RegisterArea` 方法的 `AreaRegistrationContext` 类公开了一组 `MapRoute` 方法，区域可以使用这些方法以与主应用程序在 `Global.asax` 的 `RegisterRoutes` 方法中相同的方式注册路由。

![图片 132](img/index-374_1.png)

第 11 章 ■ URL、路由和区域

■ **注意** `AreaRegistrationContext` 类中的 `MapRoute` 方法会自动将你注册的路由限制在包含该区域控制器的命名空间内。这意味着当你在区域中创建控制器时，必须将其保留在默认命名空间中；否则，路由系统将无法找到它。

### 填充区域

你可以像在前面的示例中看到的那样，在区域中创建控制器、视图和模型。

要创建控制器，请右键单击区域内的 `Controllers` 文件夹，然后从弹出菜单中选择“添加 ➔ 控制器”。将显示“添加控制器”对话框，允许你输入新控制器类的名称，如图 11-11 所示。

*图 11-11. 向区域添加控制器*

单击“添加”会创建一个空控制器，如清单 11-51 所示。在此示例中，我们将类命名为 `HomeController`，以演示应用程序中区域之间的分离。

![图片 133](img/index-375_1.png)

第 11 章 ■ URL、路由和区域

*清单 11-51. 在 MVC 区域内创建的控制器*

```csharp
using System.Web.Mvc;

namespace WorkingWithAreas.Areas.Admin.Controllers {

public class HomeController : Controller {

public ActionResult Index() {

return View();

}

}

}
```

为了完成这个简单的示例，我们可以通过右键单击 `Index` 操作方法内部并从弹出菜单中选择“添加 ➔ 视图”来创建视图。我们接受了视图的默认名称（`Index`）。创建视图时，你会看到它出现在 `Areas/Admin/Views/Home` 文件夹中。我们创建的视图如清单 11-52 所示。

*清单 11-52. 区域控制器的简单视图*

```html
@{

ViewBag.Title = "Index";

}

<h2>Admin Area Index</h2>
```

所有这些的重点在于展示在区域内工作与在 MVC 项目主体部分工作几乎相同。你已经看到创建项目项的工作流程是相同的。

我们创建了一个控制器和视图，它们与项目主体部分中的对应项共享名称。如果你启动应用程序并导航到 `/Admin/Home/Index`，你将看到我们创建的视图，如图 11-12 所示。

*图 11-12. 渲染区域视图*

![图片 134](img/index-376_1.png)

第 11 章 ■ URL、路由和区域

### 解决控制器歧义问题

好吧，我们稍微撒了个谎。在前面的示例中，如果你导航到应用程序的根 URL，你会看到一个类似于图 11-13 所示的错误。

*图 11-13. 控制器歧义错误*

当注册一个区域时，我们定义的任何路由都被限制在与该区域关联的命名空间中。这就是我们能够请求 `/Admin/Home/Index` 并获取 `WorkingWithAreas.Areas.Admin.Controllers` 命名空间中的 `HomeController` 类的原因。

然而，在 `Global.asax` 的 `RegisterRoutes` 方法中定义的路由并没有类似的限制。

你可以在清单 11-53 中看到 Visual Studio 设置的默认路由配置。

第 11 章 ■ URL、路由和区域

*清单 11-53. 默认的 MVC 项目路由配置*

```csharp
public static void RegisterRoutes(RouteCollection routes) {

routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

routes.MapRoute(

"Default", // 路由名称

"{controller}/{action}/{id}", // 带参数的 URL

new { controller = "Home", action = "Index", id = UrlParameter.Optional }

);

}
```

名为 `Default` 的路由将来自浏览器的传入 URL 转换为 `Home` 控制器上的 `Index` 操作。此时，我们会收到一个错误，因为此路由没有命名空间限制，并且 MVC 框架可以看到两个 `HomeController` 类。为了解决这个问题，我们需要在 `Global.asax` 中优先考虑主控制器命名空间，如清单 11-54 所示。

*清单 11-54. 解决区域命名空间冲突*

```csharp
public static void RegisterRoutes(RouteCollection routes) {

routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

routes.MapRoute(

"Default", // 路由名称

"{controller}/{action}/{id}", // 带参数的 URL

new { controller = "Home", action = "Index", id = UrlParameter.Optional }, new[] {"WorkingWithAreas.Controllers"}

);

}
```

此更改确保主项目中的控制器在解析请求时获得优先权。

当然，如果你想优先考虑区域中的控制器，也可以这样做。

### 生成指向区域中操作的链接

你不需要采取任何特殊步骤来创建指向用户当前所在同一 MVC 区域中操作的链接。MVC 框架会检测到当前请求与特定区域相关，然后出站 URL 生成将仅在该区域定义的路由中找到匹配项。例如，在 Admin 区域的视图中添加以下代码：

```html
@Html.ActionLink("点击我", "About")
```

会生成以下 HTML：

```html
<a href="/Admin/Home/About">点击我</a>
```

要创建指向不同区域或完全不指向任何区域的操作的链接，你必须创建一个名为 `area` 的变量，并使用它来指定所需区域的名称，如下所示：

第 11 章 ■ URL、路由和区域

```html
@Html.ActionLink("点击我前往另一个区域", "Index", new { area = "Support" })
```

正是出于这个原因，`area` 被保留用作段变量名。此调用生成的 HTML 如下（假设你创建了一个名为 `Support` 的区域，并且该区域定义了标准路由）：

```html
<a href="/Support/Home">点击我前往另一个区域</a>
```

如果你想链接到顶级控制器（`/Controllers` 文件夹中的控制器）上的操作，则应将区域指定为空字符串，如下所示：

```html
@Html.ActionLink("点击我前往另一个区域", "Index", new { area = "" })
```

### URL 架构最佳实践

经过所有这些之后，你可能仍然想知道从哪里开始设计你自己的 URL 架构。你可以直接接受 Visual Studio 为你生成的默认架构，但仔细考虑你的架构会带来一些好处。

近年来，应用程序 URL 的设计越来越受到重视，并且出现了一些重要的设计原则。如果你遵循这些设计模式，将提高应用程序的可用性、兼容性和搜索引擎排名。

### 使你的 URL 简洁且人性化

用户会注意到你应用程序中的 URL。如果你不同意，那么回想一下你上次尝试向某人发送 Amazon URL 的情景。以下是本书的 URL：

[`www.amazon.com/Pro-ASP-NET-MVC-3-`](http://www.amazon.com/Pro-ASP-NET-MVC-3-Framework/dp/1430234040/ref=sr_1_13?s=books&ie=UTF8&qid=1294771153&sr=1-13)

[Framework/dp/1430234040/ref=sr_1_13?s=books&ie=UTF8&qid=1294771153&sr=1-13](http://www.amazon.com/Pro-ASP-NET-MVC-3-Framework/dp/1430234040/ref=sr_1_13?s=books&ie=UTF8&qid=1294771153&sr=1-13)


通过电子邮件发送这样的 URL 已经够糟糕了，但更别提在电话里念出来。最近我们不得不这样做时，最终只能查 ISBN 号，然后让来电者自己去搜索。如果能用这样的 URL 访问书籍就好了：

[`www.amazon.com/books/pro-aspnet-mvc3-framework`](http://www.amazon.com/books/pro-aspnet-mvc3-framework)

这种 URL 我们*可以*在电话里念出来，而且看起来不像是在写邮件时不小心在键盘上乱按出来的。

> **注意** 需要明确的是，我们对亚马逊只有最高的敬意，他们销售的我们的书籍比所有其他渠道加起来还多。我们确信亚马逊团队的每一位成员都是极其聪明和优秀的人。没有人会小气到因为对我们 URL 格式的批评这种小事就停止销售我们的书籍。我们热爱亚马逊。我们崇拜亚马逊。我们只是希望他们能修复一下 URL。

## 第 11 章 ■ URL、路由和区域

以下是创建友好 URL 的一些简单指南：

- 设计 URL 时应描述其内容，而非应用程序的实现细节。使用 `/Articles/AnnualReport` 而非 `/Website_v2/CachedContentServer/FromCache/AnnualReport`。
- 优先使用内容标题而非 ID 编号。使用 `/Articles/AnnualReport` 而非 `/Articles/2392`。如果必须使用 ID 编号（用于区分标题相同的项目，或避免通过标题查找项目所需的额外数据库查询），则同时使用两者（`/Articles/2392/AnnualReport`）。虽然输入时间更长，但对人类来说更有意义，并能提高搜索引擎排名。你的应用程序可以忽略标题，直接显示与该 ID 匹配的项目。
- 不要为 HTML 页面使用文件扩展名（例如 `.aspx` 或 `.mvc`），但可以为特定文件类型（如 `.jpg`、`.pdf` 和 `.zip`）使用扩展名。如果正确设置了 MIME 类型，Web 浏览器并不关心文件扩展名，但人类仍然期望 PDF 文件以 `.pdf` 结尾。
- 创建层次结构感（例如 `/Products/Menswear/Shirts/Red`），以便访问者能猜出父类别的 URL。
- 不区分大小写（有人可能需要从打印页面上输入 URL）。ASP.NET 路由系统默认不区分大小写。
- 避免使用符号、代码和字符序列。如果需要单词分隔符，请使用连字符（如 `/my-great-article`）。下划线不友好，URL 编码的空格则显得怪异（`/my+great+article`）或令人反感（`/my%20great%20article`）。
- 不要更改 URL。断开的链接等于失去业务。当确实需要更改 URL 时，应通过永久（301）重定向尽可能长时间地支持旧的 URL 模式。
- 保持一致性。在整个应用程序中采用一种 URL 格式。

URL 应简短、易于输入、可破解（人类可编辑）、持久，并能直观地展示网站结构。可用性大师雅各布·尼尔森在 [`www.useit.com/alertbox/990321.html`](http://www.useit.com/alertbox/990321.html) 上对此主题进行了详细阐述。万维网发明者蒂姆·伯纳斯-李也提供了类似建议（参见 [`www.w3.org/Provider/Style/URI`](http://www.w3.org/Provider/Style/URI)）。

### GET 和 POST：选择正确的方法

经验法则是，`GET` 请求应用于所有只读信息检索，而 `POST` 请求应用于任何改变应用程序状态的操作。从标准合规的角度来看，`GET` 请求用于*安全*交互（除信息检索外无副作用），而 `POST` 请求用于*不安全*交互（做出决定或更改某些内容）。这些约定由万维网联盟（W3C）制定，详见 [`www.w3.org/Provider/Style/URI`](http://www.w3.org/Provider/Style/URI)。

`GET` 请求是*可寻址的*——所有信息都包含在 URL 中，因此可以对这些地址添加书签和链接。

不要将 `GET` 请求用于改变状态的操作。许多 Web 开发者在 2005 年 Google Web Accelerator 公开发布时，通过惨痛教训学到了这一点。该应用程序会预取每个页面中链接的所有内容，这在 HTTP 中是合法的，因为 `GET` 请求应该是安全的。

不幸的是，许多 Web 开发者忽略了 HTTP 约定，在应用程序中放置了简单的“删除项目”或“添加到购物车”链接。混乱随之而来。

有一家公司认为其内容管理系统遭到了反复的恶意攻击，因为所有内容不断被删除。他们后来发现，是一个搜索引擎爬虫找到了管理页面的 URL，并爬取了所有删除链接。身份验证或许能保护你免受此影响，但无法保护你免受网络加速器的影响。

### 总结

在本章中，我们深入探讨了路由系统。你已经了解了传入 URL 如何被匹配和处理，以及如何生成传出路由。在此过程中，我们引入了区域的概念，并阐述了我们对如何创建有用且有意义的 URL 模式的看法。

在下一章中，我们将转向控制器和动作，它们是 MVC 模型的核心。我们将详细解释它们的工作原理，并向你展示如何使用它们来在你的应用程序中获得最佳效果。

## 第 12 章 ■ 控制器和动作

每个到达应用程序的请求都由一个控制器处理。只要不越界进入属于模型和视图的责任领域，控制器可以以任何它认为合适的方式处理请求。这意味着我们不会将业务或数据存储逻辑放入控制器，也不会生成用户界面。

在 ASP.NET MVC 框架中，控制器是包含处理请求所需逻辑的 .NET 类。在第 4 章中，我们解释了控制器的角色是封装应用程序逻辑。这意味着控制器负责处理传入请求、对领域模型执行操作，以及选择要渲染给用户的视图。

在本章中，我们将向你展示控制器是如何实现的，以及你可以使用控制器接收和生成输出的不同方式。MVC 框架并不限制你只能通过视图生成 HTML，我们将讨论其他可用的选项。我们还将展示动作方法如何使单元测试变得简单，并演示如何测试动作方法可能产生的每种结果。

### 控制器简介

到目前为止，你几乎在每一章中都看到了控制器的使用。现在是时候退一步，看看幕后发生了什么。首先，我们需要为示例创建一个项目。

### 准备项目

为准备本章内容，我们使用 Empty 模板创建了一个新的 MVC 3 项目，并将其命名为 `ControllersAndActions`。我们选择 Empty 模板是因为我们将在本章中逐步创建所需的所有控制器和视图。

### 使用 IController 创建控制器

在 MVC 框架中，控制器类必须实现 `System.Web.Mvc` 命名空间中的 `IController` 接口，如清单 12-1 所示。

*清单 12-1. `System.Web.Mvc.IController` 接口*

```
public interface IController {
    void Execute(RequestContext requestContext);
}
```

这是一个非常简单的接口。当请求针对控制器类时，会调用唯一的方法 `Execute`。MVC 框架通过读取路由数据生成的 `controller` 属性的值，来知道请求针对的是哪个控制器类。

你可以选择通过实现 `IController` 来创建控制器类，但这是一个相当底层的接口，你需要做大量工作才能完成任何有用的功能。清单 12-2 展示了一个名为 `BasicController` 的简单控制器，作为演示。



*列表 12-2\. `BasicController` 类*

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

要创建这个类，我们在示例项目中右键点击 `Controllers` 文件夹，然后选择“添加”→“新建类”。接着，我们为控制器命名为 `BasicController`，并输入你在列表 12-2 中看到的代码。

在我们的 `Execute` 方法中，我们从与请求关联的 `RouteData` 对象中读取 `controller` 和 `action` 变量的值，并将它们写入结果。如果你运行应用程序并导航到 `/Basic/Index`，就能看到我们的控制器生成的输出，如图 12-1 所示。

![图片 135](img/index-383_1.png)

第 12 章 ■ 控制器与操作

*图 12-1\. 由 `BasicController` 类生成的结果*

实现 `IController` 接口可以让你创建一个被 MVC 框架识别为控制器并接收请求的类，但要编写复杂的应用程序会相当困难。MVC 框架并未规定控制器如何处理请求，这意味着你可以创建任何你想要的方式。

### 通过派生自 `Controller` 类来创建控制器

MVC 框架具有无限的可定制性和可扩展性。你可以实现 `IController` 接口来创建任何你需要的请求处理和结果生成方式。不喜欢操作方法？不关心渲染视图？那么你可以自行处理，编写一种更好、更快、更优雅的请求处理方式。或者，你也可以使用 MVC 框架团队提供的功能，这可以通过让你的控制器派生自 `System.Web.Mvc.Controller` 类来实现。

`System.Web.Mvc.Controller` 类提供了大多数 MVC 开发者所熟悉的请求处理支持。这正是我们在前面所有章节的示例中一直使用的类。

`Controller` 类提供了三个关键特性：

- **操作方法**：控制器的行为被划分为多个方法（而不是只有一个单一的 `Execute()` 方法）。每个操作方法暴露在不同的 URL 上，并通过从传入请求中提取的参数进行调用。
- **操作结果**：你可以返回一个描述操作结果的对象（例如，渲染视图，或重定向到不同的 URL 或操作方法），然后该对象会代表你执行。*指定结果*与*执行结果*的分离简化了单元测试。
- **过滤器**：你可以将可重用的行为（例如，你在第 9 章中看到的身份验证）封装为过滤器，然后通过在源代码中添加 `[Attribute]` 将每个行为标记到一个或多个控制器或操作方法上。

除非你有*非常*特殊的需求，否则创建控制器的最佳方式是派生自 `Controller` 类，而且正如你所期望的，这正是 Visual Studio 在响应“添加”→“控制器”菜单项创建新类时所做的事情。列表 12-3 展示了一个以这种方式创建的简单控制器。我们将类命名为 `DerivedController`。

第 12 章 ■ 控制器与操作

*列表 12-3\. 一个派生自 `System.Web.Mvc.Controller` 类的简单控制器*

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

`Controller` 基类实现了 `Execute` 方法，并负责调用与路由数据中 `action` 值匹配的操作方法。



### 控制器类与视图系统

`Controller` 类也是我们连接视图系统的纽带。在代码清单中，我们返回了 `View` 方法的结果，并将要渲染给客户端的视图名称作为参数传入。清单 12-4 展示了这个名为 `MyView.cshtml` 的视图，它位于项目中的 `Views/Derived` 文件夹内。

*清单 12-4. `MyView.cshtml` 文件*

```
@{
    ViewBag.Title = "MyView";
}

<h2>MyView</h2>
Message: @ViewBag.Message
```

如果启动应用程序并导航到 `/Derived/Index`，我们定义的动作方法将被执行，指定的视图也会被渲染，如图 12-2 所示。

![图 136](img/index-385_1.png)

*图 12-2. 由 `DerivedController` 类生成的结果*

作为 `Controller` 类的派生类，我们的任务是实现动作方法，获取处理请求所需的任何输入，并生成适当的响应。我们实现这一目标的多种方式将在本章剩余部分介绍。

### 接收输入

控制器经常需要访问传入的数据，例如查询字符串值、表单值以及路由系统从传入 URL 中解析出的参数。访问这些数据主要有三种方式：

- 从一组*上下文对象*中提取数据。
- 将数据作为*参数*传递给动作方法。
- 显式调用框架的*模型绑定*功能。

这里，我们将探讨为动作方法获取输入的方法，重点介绍使用上下文对象和动作方法参数。在第 17 章中，我们将深入介绍模型绑定。

### 从上下文对象获取数据

获取数据最直接的方式是自己提取。当您通过派生自 `Controller` 基类创建控制器时，您可以访问一组便捷属性来获取请求的相关信息。这些属性包括 `Request`、`Response`、`RouteData`、`HttpContext` 和 `Server`。每个属性都提供请求的不同方面的信息。我们称这些为*便捷属性*，因为它们各自从请求的 `ControllerContext` 实例（可通过 `Controller.ControllerContext` 属性访问）中检索不同类型的数据。我们在表 12-1 中描述了一些最常用的上下文对象。

*表 12-1. 常用的上下文对象*

| 属性 | 类型 | 描述 |
|---|---|---|
| `Request.QueryString` | `NameValueCollection` | 随此请求发送的 GET 变量 |
| `Request.Form` | `NameValueCollection` | 随此请求发送的 POST 变量 |
| `Request.Cookies` | `HttpCookieCollection` | 浏览器随此请求发送的 Cookie |
| `Request.HttpMethod` | `string` | 用于此请求的 HTTP 方法（动词，例如 GET 或 POST） |
| `Request.Headers` | `NameValueCollection` | 随此请求发送的完整 HTTP 标头集 |
| `Request.Url` | `Uri` | 请求的 URL |
| `Request.UserHostAddress` | `string` | 发出此请求的用户的 IP 地址 |
| `RouteData.Route` | `RouteBase` | 为此请求选择的 `RouteTable.Routes` 条目 |
| `RouteData.Values` | `RouteValueDictionary` | 活动路由参数（从 URL 中提取或默认值） |
| `HttpContext.Application` | `HttpApplicationStateBase` | 应用程序状态存储 |
| `HttpContext.Cache` | `Cache` | 应用程序缓存存储 |
| `HttpContext.Items` | `IDictionary` | 当前请求的状态存储 |
| `HttpContext.Session` | `HttpSessionStateBase` | 访问者会话的状态存储 |
| `User` | `IPrincipal` | 关于已登录用户的身份验证信息 |
| `TempData` | `TempDataDictionary` | 为当前用户存储的临时数据项 |

动作方法可以使用这些上下文对象中的任何一个来获取请求信息，如清单 12-5 所示。

*清单 12-5. 使用上下文对象获取请求信息的动作方法*

```
public ActionResult RenameProduct() {
    // 从上下文对象访问各种属性
    string userName = User.Identity.Name;
    string serverName = Server.MachineName;
    string clientIP = Request.UserHostAddress;
    DateTime dateStamp = HttpContext.Timestamp;
}
```



`AuditRequest(userName, serverName, clientIP, dateStamp, "Renaming product");`

```csharp
// 从 Request.Form 中检索提交的数据
string oldProductName = Request.Form["OldName"];
string newProductName = Request.Form["NewName"];
bool result = AttemptProductRename(oldProductName, newProductName);
ViewData["RenameResult"] = result;
return View("ProductRenamed");
```

你可以使用 IntelliSense（在操作方法中，键入 `this.` 并浏览弹出列表）以及 Microsoft Developer Network（查阅 `System.Web.Mvc.Controller` 及其基类，或 `System.Web.Mvc.ControllerContext`）来探索大量可用的请求上下文信息。

### 使用操作方法参数

正如你在前几章所见，操作方法可以接受参数。这是一种比从上下文对象中手动提取数据更简洁的接收传入数据的方式，并且能让你的操作方法更易于阅读。例如，假设我们有一个像这样使用上下文对象的操作方法：

```csharp
public ActionResult ShowWeatherForecast(){
    string city = RouteData.Values["city"];
    DateTime forDate = DateTime.Parse(Request.Form["forDate"]);
    // ... 在此处实现天气预报逻辑 ...
}
```

我们可以将其重写为使用参数的形式，如下所示：

```csharp
public ActionResult ShowWeatherForecast(string city, DateTime forDate){
    // ... 在此处实现天气预报逻辑 ...
}
```

这不仅更易于阅读，还有助于单元测试——我们可以在无需模拟控制器类的便捷属性的情况下对操作方法进行单元测试。

为完整起见，值得注意的一点是：操作方法不允许包含 `out` 或 `ref` 参数。如果包含此类参数，将毫无意义。ASP.NET MVC 在检测到此类参数时会直接抛出异常。

MVC 框架会代表我们检查上下文对象（包括 `Request.QueryString`、`Request.Form` 和 `RouteData.Values`），从而为我们的参数提供值。参数名称不区分大小写，因此名为 `city` 的操作方法参数可以通过 `Request.Form["City"]` 中的值来填充。

### 理解参数对象的实例化方式

基类 `Controller` 使用名为*值提供程序*和*模型绑定器*的 MVC 框架组件来获取操作方法参数的值。

值提供程序表示可供控制器使用的数据项集合。内置的值提供程序会从 `Request.Form`、`Request.QueryString`、`Request.Files` 和 `RouteData.Values` 中获取数据项。这些值随后会被传递给模型绑定器，模型绑定器会尝试将这些值映射到操作方法所需的参数类型。

默认的模型绑定器可以创建并填充任何 .NET 类型的对象，包括集合和特定于项目的自定义类型。你在第 9 章中见过一个示例：当管理员的表单提交数据被呈现给我们的操作方法时，尽管各个值分散在 HTML 表单的元素中，但它们最终被整合为一个单独的 `Product` 对象。

我们将在第 17 章深入探讨值提供程序和模型绑定器。

### 理解可选参数与必需参数

如果 MVC 框架无法找到引用类型参数（例如 `string` 或 `object`）的值，操作方法仍会被调用，但该参数的值将为 `null`。如果无法找到值类型参数（例如 `int` 或 `double`）的值，则会抛出异常，并且操作方法*不会*被调用。以下是另一种理解方式：

- **值类型参数是必需的。** 若要使其成为可选参数，可以指定一个默认值（参见下一节），或者将参数类型更改为可为 null 的类型（例如 `int?` 或 `DateTime?`），这样在没有可用值时，MVC 框架可以传递 `null`。
- **引用类型参数是可选的。** 若要使其成为必需参数（确保传递非 null 值），可以在操作方法顶部添加一些代码来拒绝 `null` 值。例如，如果值等于 `null`，则抛出 `ArgumentNullException`。



■ **注意** 我们这里指的不是 UI 验证。如果你的目标是向用户提供关于必填表单字段的反馈，请参阅第 18 章。

### 指定默认参数值

如果你希望处理那些不包含操作方法参数值的请求，但又不想在代码中检查 `null` 值或引发异常，可以使用 C# 的可选参数功能。清单 12-6 对此进行了演示。

**第 12 章 ■ 控制器与操作**

*清单 12-6. 在操作方法中使用 C# 可选参数功能*

```
public ActionResult Search(string query= "all", int page = 1) {
    // ...
}
```

我们在定义参数时通过赋值将其标记为可选。在清单中，我们为 `query` 和 `page` 参数提供了默认值。MVC 框架会尝试从请求中获取这些参数的值，但如果请求中没有提供值，则会使用我们指定的默认值。

对于字符串参数 `query`，这意味着我们无需检查 `null` 值。如果我们处理的请求没有指定 `query`，那么我们的操作方法将使用字符串 `all` 被调用。对于 `int` 参数，我们无需担心当没有 `page` 值时请求会导致错误。我们的方法将使用默认值 `1` 被调用。

可选参数可用于*字面类型*，即任何无需使用 `new` 关键字即可定义的类型，例如 `string`、`int` 和 `double`。

■ **警告** 如果请求*确实*包含某个参数的值，但该值无法转换为正确的类型（例如，用户为 `int` 参数提供了非数字字符串），那么框架将传递该参数类型的默认值（例如，`int` 参数为 `0`），并将尝试的值作为验证错误注册到一个名为 `ModelState` 的特殊上下文对象中。除非你在 `ModelState` 中检查验证错误，否则可能会遇到奇怪的情况：用户在表单中输入了错误数据，但请求却像用户未输入任何数据或输入了默认值一样被处理。有关验证和 `ModelState` 的详细信息，请参阅第 18 章，这些可用于避免此类问题。

### 生成输出

控制器处理完请求后，通常需要生成一个响应。当我们通过直接实现 `IController` 接口来创建裸机控制器时，我们需要负责处理请求的每个方面，包括生成发送给客户端的响应。例如，如果我们想发送 HTML 响应，则必须创建并组装 HTML 数据，然后使用 `Response.Write` 方法将其发送给客户端。类似地，如果我们想将用户的浏览器重定向到另一个 URL，则需要调用 `Response.Redirect` 方法并直接传递我们感兴趣的 URL。这两种方法都在清单 12-7 中进行了演示。

*清单 12-7. 在 IController 实现中生成结果*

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

            // ... 或者 ...

            requestContext.HttpContext.Response.Redirect("/Some/Other/Url");
        }
    }
}
```

当你从 `Controller` 类派生控制器时，也可以使用相同的方法。

在 `Execute` 方法中读取 `requestContext.HttpContext.Response` 属性时返回的 `HttpResponseBase` 类，可以通过 `Controller.Response` 属性访问，如清单 12-8 所示。

*清单 12-8. 使用 Response 属性生成输出*

```
using System.Web.Mvc;

namespace ControllersAndActions.Controllers {
```

```csharp
public class DerivedController : Controller {

    public void Index() {

        string controller = (string)RouteData.Values["controller"];

        string action = (string)RouteData.Values["action"];

        Response.Write(

            string.Format("Controller: {0}, Action: {1}", controller, action));

        // ... 或 ...

        Response.Redirect("/Some/Other/Url");

    }

}
```

这种方法虽然可行，但存在几个问题：

- 控制器类必须包含 HTML 或 URL 结构的细节，这使得类更难阅读和维护。
- 对直接向输出生成响应的控制器进行单元测试非常困难。你需要创建 `Response` 对象的模拟实现，然后处理从控制器接收到的输出，以确定输出代表什么。例如，这可能意味着解析 HTML 中的关键字，这是一个冗长且痛苦的过程。
- 以这种方式处理每个响应的细节既繁琐又容易出错。有些程序员喜欢构建原始控制器所带来的绝对控制权，但普通人很快就会感到沮丧。

幸运的是，MVC 框架有一个很好的功能可以解决所有这些问题，称为*操作结果*。以下各节将介绍操作结果的概念，并向您展示使用它从控制器生成响应的不同方式。

### 理解操作结果

MVC 框架使用操作结果将*陈述我们的意图*与*执行我们的意图*分离开来。它的工作方式非常简单。我们不再直接使用 `Response` 对象，而是返回一个从 `ActionResult` 类派生的对象，该对象描述我们希望控制器做出的响应，例如呈现视图或重定向到另一个 URL 或操作方法。

> **注意** 操作结果系统是*命令模式*的一个示例。这种模式描述了存储和传递描述要执行操作的对象的情况。有关更多详细信息，请参见 [`en.wikipedia.org/wiki/Command_pattern`](http://en.wikipedia.org/wiki/Command_pattern)。

当 MVC 框架从操作方法接收到 `ActionResult` 对象时，它会调用该类定义的 `ExecuteResult` 方法。然后，操作结果实现会为您处理 `Response` 对象，生成与您的意图相对应的输出。一个简单的例子是清单 12-9 中所示的 `RedirectResult` 类。MVC 框架是开源的，其好处之一就是您可以了解幕后工作的原理。我们简化了这个类，使其更易于阅读。

*清单 12-9. System.Web.Mvc.RedirectResult 类*

```csharp
public class RedirectResult : ActionResult {

    public RedirectResult(string url): this(url, permanent: false) {
    }

    public RedirectResult(string url, bool permanent) {
        Permanent = permanent;
        Url = url;
    }

    public bool Permanent {
        get;
        private set;
    }

    public string Url {
        get;
        private set;
    }

    public override void ExecuteResult(ControllerContext context) {
        string destinationUrl = UrlHelper.GenerateContentUrl(Url, context.HttpContext);
        if (Permanent) {
            context.HttpContext.Response.RedirectPermanent(destinationUrl,
                endResponse: false);
        }
        else {
            context.HttpContext.Response.Redirect(destinationUrl, endResponse: false);
        }
    }
}
```

当我们创建 `RedirectResult` 类的实例时，我们传入希望将用户重定向到的 URL，并可选择指定这是永久重定向还是临时重定向。`ExecuteResult` 方法将在我们的操作方法完成后由 MVC 框架执行，它通过框架提供的 `ControllerContext` 对象获取查询的 `Response` 对象，并调用 `RedirectPermanent` 或 `Redirect` 方法，这正是我们在清单 12-8 中手动执行的操作。

### 对控制器和操作进行单元测试

MVC 框架的许多部分都旨在促进单元测试，对于操作和控制器尤其如此。这种支持有几个原因：


• 你可以在 Web 服务器外部测试操作和控制器。上下文对象通过其基类（例如 `HttpRequestBase`）进行访问，这些基类易于模拟。

• 你无需解析任何 HTML 即可测试操作方法的结果。你可以检查返回的 `ActionResult` 对象，以确保收到了预期的结果。

• 你无需模拟客户端请求。MVC 框架的模型绑定系统允许你编写将输入作为方法参数接收的操作方法。要测试操作方法，只需直接调用该方法并提供你关心的参数值即可。

## 第 12 章：控制器与操作

在本章中，我们将展示如何为不同类型的操作结果创建单元测试。

别忘了，单元测试并非全部。当操作方法按顺序调用时，应用程序中会出现复杂的行为。单元测试最好与其他测试方法结合使用。

我们可以通过创建 `RedirectResult` 类的新实例并从操作方法中返回它来使用该类。清单 12-10 展示了更新后的 `DerivedController` 类，它包含两个操作方法，其中一个使用 `RedirectResult` 将请求重定向到另一个。

*清单 12-10. 使用 `RedirectResult` 类*

```
using System.Web.Mvc;

namespace ControllersAndActions.Controllers {

    public class DerivedController : Controller {

        public void Index() {
            string controller = (string)RouteData.Values["controller"];
            string action = (string)RouteData.Values["action"];
            Response.Write(
                string.Format("Controller: {0}, Action: {1}", controller, action));
        }

        public ActionResult Redirect() {
            return new RedirectResult("/Derived/Index");
        }
    }
}
```

如果你启动应用程序并导航到 `/Derived/Redirect`，浏览器将被重定向到 `/Derived/Index`。为了使代码更简洁，`Controller` 类包含用于生成不同类型 `ActionResult` 的便捷方法。因此，例如，我们可以通过返回 `Redirect` 方法的结果来实现清单 12-10 中的效果，如清单 12-11 所示。

*清单 12-11. 使用控制器便捷方法创建操作结果*

```
public ActionResult Redirect() {
    return Redirect("/Derived/Index");
}
```

操作结果系统中没有任何复杂之处，最终你会得到更简单、更清晰且更一致的代码。此外，你可以非常轻松地对操作方法进行单元测试。例如，在重定向的情况下，你可以简单地检查操作方法是否返回了 `RedirectResult` 的实例，并且 `Url` 属性是否包含你期望的目标。

MVC 框架包含许多内置的操作结果类型，如表 12-2 所示。所有这些类型都派生自 `ActionResult`，并且其中许多在 `Controller` 类中都有对应的便捷辅助方法。

*表 12-2. 内置的 `ActionResult` 类型*

| 类型 | 描述 | 控制器辅助方法 |
| --- | --- | --- |
| `ViewResult` | 渲染指定的或默认的视图模板 | `View` |
| `PartialViewResult` | 渲染指定的或默认的部分视图模板 | `PartialView` |
| `RedirectToRouteResult` | 向操作方法或特定路由条目发出 HTTP 301 或 302 重定向，并根据路由配置生成 URL | `RedirectToAction`、`RedirectToActionPermanent`、`RedirectToRoute`、`RedirectToRoutePermanent` |
| `RedirectResult` | 向特定 URL 发出 HTTP 301 或 302 重定向 | `Redirect`、`RedirectPermanent` |
| `ContentResult` | 向浏览器返回原始文本数据，并可选择设置内容类型标头 | `Content` |
| `FileResult` | 将二进制数据（例如磁盘上的文件或内存中的字节数组）直接传输到浏览器 | `File` |
| `JsonResult` | 将 .NET 对象序列化为 JSON 格式，并将其作为响应发送 | `Json` |
| `JavaScriptResult` | 发送一段应由浏览器执行的 JavaScript 源代码（仅用于 AJAX 场景，详见第 19 章） | `JavaScript` |
| `HttpUnauthorizedResult` | 将响应 HTTP 状态码设置为 401（表示“未授权”），这会导致 | 无 |



### 活动身份验证机制

活动身份验证机制（表单身份验证或 Windows 身份验证）用于要求访问者登录。

