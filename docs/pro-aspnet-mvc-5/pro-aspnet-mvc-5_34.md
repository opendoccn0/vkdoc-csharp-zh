# 高级路由特性

在上一章中，我向你展示了如何使用路由系统处理传入的 URL，但这只是故事的一部分。你还需要能够使用你的 URL 模式生成*传出 URL*，以便嵌入到视图中，使用户能够点击链接和提交表单，从而以定位到正确控制器和操作的方式返回你的应用程序。在本章中，我将向你展示生成传出 URL 的不同技术，向你展示如何通过替换标准的 MVC 路由实现类来自定义路由系统，以及如何使用 MVC 框架的*区域*功能，该功能允许你将大型复杂的 MVC 应用程序分解为可管理的块。在本章的最后，我将提供一些关于 MVC 框架应用程序中 URL 模式的最佳实践建议。表 16-1 提供了本章的总结。

表 16-1. 章节总结


| 问题 | 解决方案 | 列表 |
| --- | --- | --- |
| 生成一个带有出站 URL 的 `a` 元素 | 使用 `Html.ActionLink` 辅助方法 | 1–5, 9 |
| 为段变量提供值 | 向 `ActionLink` 辅助方法传递一个匿名对象，其属性与段变量名称对应 | 6, 7 |
| 为 `a` 元素定义属性 | 向 `ActionLink` 辅助方法传递一个匿名对象，其属性与属性名称对应 | 8 |
| 生成不带 `a` 元素的出站 URL | 使用 `Url.Action` 辅助方法 | 10–13 |
| 从特定路由生成 URL | 调用辅助方法时指定路由名称 | 14, 15 |
| 创建自定义 URL 匹配和生成策略 | 从 `RouteBase` 类派生 | 16–21 |
| 创建 URL 与操作方法之间的自定义映射 | 实现 `IRouteHandler` 接口 | 22, 23 |
| 将应用程序拆分为多个部分 | 创建区域或应用 `RouteArea` 特性 | 24–27, 30 |
| 解决区域中控制器名称的歧义 | 优先考虑控制器命名空间 | 28, 29 |
| 防止 IIS 和 ASP.NET 在处理静态文件请求之前将其传递给路由系统 | 使用 `RouteExistingFiles` 属性 | 31–33 |
| 阻止路由系统处理请求 | 使用 `IgnoreRoute` 方法 | 34 |

## 准备示例项目

我将继续使用上一章的 `UrlsAndRoutes` 项目，但需要做一些更改。首先，我删除了 `AdditionalControllers` 文件夹及其包含的 `HomeController.cs` 文件。要执行删除操作，请右键单击 `AdditionalControllers` 文件夹，然后从弹出菜单中选择“删除”。

### 简化路由

我需要简化应用程序中的路由。编辑 `App_Start/RouteConfig.cs` 文件，使其内容与列表 16-1 所示一致。

***列表 16-1***. 在 `RouteConfig.cs` 文件中简化示例路由

```
using System.Web.Mvc;
using System.Web.Routing;

namespace UrlsAndRoutes {
    public class RouteConfig {

public static void RegisterRoutes(RouteCollection routes) {

routes.MapMvcAttributeRoutes();

routes.MapRoute("MyRoute", "{controller}/{action}/{id}",
                new {
                    controller = "Home", action = "Index",
                    id = UrlParameter.Optional
                });
        }
    }
}
```

### 添加优化包

在本章后面，我将介绍*区域*功能，这需要在项目中安装一个新包。在 NuGet 控制台中输入以下命令：

```
Install-Package Microsoft.AspNet.Web.Optimization -version 1.1.0
    -projectname UrlsAndRoutes
```

该包包含用于优化项目中 JavaScript 和 CSS 文件的功能，我将在第 26 章中介绍。本章我不会直接使用此功能，但区域功能依赖于它。

### 更新单元测试项目

我需要更改单元测试项目的两处内容。第一处是删除 `TestIncomingRoutes` 方法，由于本章是关于生成出站路由的，因此我不会使用该方法。为避免测试失败，只需从 `RouteTests.cs` 文件中移除该方法即可。

第二处更改是添加对 `System.Web.Mvc` 命名空间的引用，我通过将 MVC NuGet 包安装到单元测试项目中来做到这一点。在 NuGet 控制台中输入以下命令：

```
Install-Package Microsoft.Aspnet.Mvc -version 5.0.0 -projectname UrlsAndRoutes.Tests
```

我需要添加 MVC 5 包，以便可以使用一些辅助方法来生成出站 URL。在上一章中我不需要这样做，因为处理入站 URL 的支持位于 `System.Web` 和 `System.Web.Routing` 命名空间中。

## 在视图中生成出站 URL

在几乎每个 MVC 框架应用程序中，您都希望允许用户从一个视图导航到另一个视图，这通常依赖于在第一个视图中包含一个链接，该链接指向生成第二个视图的操作方法。

直接添加一个静态的 `a` 元素，其 `href` 属性指向操作方法是很诱人的，如下所示：

```
<a href="/Home/CustomVariable">这是一个出站 URL</a>
```

使用标准路由配置，该 HTML 元素会创建一个链接，指向 `Home` 控制器上的 `CustomVariable` 操作方法。像这样手动定义的 URL 创建起来快速简单。但它们也非常危险，当您更改应用程序的 URL 方案时，所有硬编码的 URL 都会失效。然后您必须遍历应用程序中的所有视图，更新所有对控制器和操作方法的引用，这个过程繁琐、容易出错且难以测试。更好的替代方案是使用路由系统生成出站 URL，这确保 URL 方案被用来动态生成 URL，并且能够保证反映应用程序的 URL 方案。

### 使用路由系统生成出站 URL

在视图中生成出站 URL 的最简单方法是在视图中调用 `Html.ActionLink` 辅助方法，如列表 16-2 所示，该列表展示了我对 `/Views/Shared/ActionName.cshtml` 视图所做的添加。

***列表 16-2***. 在 `ActionName.cshtml` 文件中使用 `Html.ActionLink` 辅助方法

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
        @Html.ActionLink("这是一个出站 URL", "CustomVariable")
    </div>
</body>
</html>
```

`ActionLink` 方法的参数是链接的文本以及链接应指向的操作方法的名称。您可以通过启动应用程序并让浏览器导航到根 URL 来查看此添加的结果，如图 16-1 所示。

![9781430265290_Fig16-01.jpg](img/9781430265290_Fig16-01.jpg)

图 16-1. 向视图添加出站 URL

`ActionLink` 方法生成的 HTML 基于当前的路由配置。例如，使用列表 16-1 中定义的方案（并假设视图是由对 `Home` 控制器的请求呈现的），会生成以下 HTML：

```
<a href="/Home/CustomVariable">这是一个出站 URL</a>
```

现在，这看起来可能是一条很长的路来重新创建我之前向您展示的手动定义的 URL，但这种方法的好处是它会自动响应路由配置的变化。作为演示，我更改了定义的路由，并向 `RouteConfig.cs` 文件添加了一条新路由，如列表 16-3 所示。

***列表 16-3***. 向 `RouteConfig.cs` 文件添加路由

```
...
public static void RegisterRoutes(RouteCollection routes) {

routes.MapMvcAttributeRoutes();

routes.MapRoute("NewRoute", "App/Do{action}",
        new { controller = "Home" });

routes.MapRoute("MyRoute", "{controller}/{action}/{id}",
        new { controller = "Home", action = "Index",
            id = UrlParameter.Optional });
}
...
```

新路由更改了针对 `Home` 控制器的请求的 URL 方案。如果您启动应用程序，您将看到此更改反映在 `ActionLink` HTML 辅助方法生成的 HTML 中，如下所示：

```
<a href="/App/DoCustomVariable">这是一个出站 URL</a>
```



您可以看到，以这种方式生成链接解决了维护问题。我可以更改路由方案，视图中的出站链接会自动反映这一变化。当然，当您点击链接时，出站 URL 会变成一个常规请求，因此路由系统会再次被用来正确定位操作方法，如图 Figure 16-2 所示。

![9781430265290_Fig16-02.jpg](img/9781430265290_Fig16-02.jpg)

Figure 16-2. 点击链接的效果是将出站 URL 转换为入站请求

## 理解出站 URL 路由匹配

您已经看到，更改定义 URL 方案的路由会改变出站 URL 的生成方式。应用程序通常会定义多个路由，理解路由如何被选择用于 URL 生成至关重要。路由系统按照路由被添加到传递给 `RegisterRoutes` 方法的 `RouteCollection` 对象中的顺序来处理它们。每个路由都会被检查是否匹配，这需要满足三个条件：

*   必须为 URL 模式中定义的每个段变量提供一个值。为了找到每个段变量的值，路由系统首先查看您提供的值（使用匿名类型的属性），然后查看当前请求的变量值，最后查看路由中定义的默认值。（我将在本章后面部分回到这些值的第二个来源。）
*   为段变量提供的任何值都不能与路由中定义的仅默认变量冲突。这些变量是已提供默认值但未出现在 URL 模式中的变量。例如，在此路由定义中，`myVar` 是一个仅默认变量：

```
    routes.MapRoute("MyRoute", "{controller}/{action}",
             new { myVar = "true" });
```

要使此路由匹配，我必须注意不要为 `myVar` 提供值，或者确保我提供的值与默认值匹配。

*   所有段变量的值必须满足路由约束。有关不同类型约束的示例，请参见上一章的“约束路由”部分。

需要明确的是：路由系统不会试图找到提供*最佳*匹配的路由。它只找到*第一个*匹配，然后使用该路由生成 URL；任何后续路由都会被忽略。因此，您应该首先定义最具体的路由。测试出站 URL 生成非常重要。如果您尝试生成一个找不到匹配路由的 URL，您将创建一个包含空 `href` 属性的链接，如下所示：

```
<a href="">About this application</a>
```

该链接会在视图中正确渲染，但当用户点击时无法按预期工作。如果您只生成 URL（我将在本章后面部分向您展示如何操作），结果将是 `null`，在视图中渲染为空字符串。您可以通过使用命名路由来对路由匹配施加一些控制。有关详细信息，请参见本章后面的“从特定路由生成 URL”部分。

第一个满足这些条件的 `Route` 对象将生成一个非空 URL，并终止 URL 生成过程。选定的参数值将替换每个段参数，并省略任何尾随的默认值序列。如果您提供了与段参数或默认参数不对应的显式参数，该方法会将它们作为一组查询字符串名称/值对附加。

## 定位其他控制器

`ActionLink` 方法的默认版本假定您要定位导致视图被渲染的同一控制器中的操作方法。要创建定位*不同*控制器的出站 URL，您可以使用允许指定控制器名称的重载，如 Listing 16-4 所示。

***Listing 16-4***.  在 `ActionName.cshtml` 文件中定位不同的控制器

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
    <div>
        @Html.ActionLink("This targets another controller", "Index", "Admin")
    </div>
</body>
</html>
```

![image](img/sq.jpg)  **警告**  路由系统在生成出站 URL 时，对应用程序的了解并不比处理入站请求时多。这意味着您为操作方法和控制器提供的值不会被验证，您必须注意不要指定不存在的目标。

当您渲染视图时，您将看到生成的以下 HTML：

```
<a href="/Admin">This targets another controller</a>
```

我调用 URL 以定位 `Admin` 控制器上的 `Index` 操作方法，`ActionLink` 方法将其表示为 `/Admin`。路由系统相当智能，它知道应用程序中定义的路由将默认使用 `Index` 操作方法，从而允许它省略不需要的段。

在确定如何定位给定的操作方法时，路由系统会包含使用 `Route` 属性定义的路由。在 Listing 16-5 中，您可以看到我如何更改 `ActionLink` 调用中的控制器名称，使其定位 `Customer` 控制器中的 `Index` 操作。

***Listing 16-5***.  在 `ActionName.cshtml` 文件中定位使用 `Route` 属性装饰的操作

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
    <div>
        @Html.ActionLink("This targets another controller", "Index", "Customer")
    </div>
</body>
</html>
```

生成的链接如下：

```
<a href="/Test">This targets another controller</a>
```

这对应于我在 Chapter 15 中应用于 `Customer` 控制器中 `Index` 操作方法的 `Route` 属性：

```
...
[Route("∼/Test")]
public ActionResult Index() {
    ViewBag.Controller = "Customer";
    ViewBag.Action = "Index";
    return View("ActionName");
}
...
```

## 传递额外值

您可以使用匿名类型为段变量传递值，其属性代表各个段。Listing 16-6 提供了一个示例，我将其添加到 `ActionName.cshtml` 视图文件中。

***Listing 16-6***.  在 `ActionName.cshtml` 文件中为段变量提供值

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
        @Html.ActionLink("This is an outgoing URL",
            "CustomVariable", new { id = "Hello" })
    </div>
</body>
</html>
```



我已为 `id` 段变量提供了一个值。如果应用程序使用清单 16-3 中所示的路由，则视图中将渲染以下 HTML：

```html
<a href="/App/DoCustomVariable?id=Hello">This is an outgoing URL</a>
```

请注意，我提供的值已作为查询字符串的一部分添加，以符合路由描述的 URL 模式。这是因为该路由中没有对应于 `id` 的段变量。在清单 16-7 中，我编辑了 `RouteConfig.cs` 文件中的路由，只保留了一个*确实*包含 `id` 段的路由。

***清单 16-7***. 编辑 `RouteConfig.cs` 文件中的路由

```csharp
...
public static void RegisterRoutes(RouteCollection routes) {

routes.MapMvcAttributeRoutes();

routes.MapRoute("MyRoute", "{controller}/{action}/{id}",
        new {
            controller = "Home", action = "Index",
            id = UrlParameter.Optional
        });
}
...
```

再次启动应用程序，您将看到 `ActionName.cshtml` 视图中对 `ActionLink` 辅助方法的调用生成了以下 HTML 元素：

```html
<a href="/Home/CustomVariable/Hello">This is an outgoing URL</a>
```

这一次，我分配给 `id` 属性的值被包含为一个 URL 段，这与应用程序配置中的活动路由保持一致。

## 理解段变量重用

当我描述出站 URL 的路由匹配方式时，我解释过，当尝试为路由 URL 模式中的每个段变量查找值时，路由系统会查看当前请求中的值。这种行为常常让许多程序员感到困惑，并可能导致长时间的调试。

假设应用程序只有一个路由，如下所示：

```csharp
...
routes.MapRoute("MyRoute", "{controller}/{action}/{color}/{page}");
...
```

现在假设用户当前位于 URL `/Catalog/List/Purple/123`，并且我渲染了一个如下所示的链接：

```csharp
...
@Html.ActionLink("Click me", "List", "Catalog", new {page=789}, null)
...
```

您可能会认为路由系统无法匹配该路由，因为我没有为 `color` 段变量提供值，并且也没有定义默认值。然而，您错了。路由系统*会*匹配我定义的路由。它将生成以下 HTML：

```html
<a href="/Catalog/List/Purple/789">Click me</a>
```

路由系统非常渴望匹配路由，以至于它会重用来自传入 URL 的段变量值。在这种情况下，由于我假设的用户起始 URL，`color` 变量最终得到了值 `Purple`。

这*不是*最后的手段。路由系统会将此技术作为其常规路由评估的一部分来应用，即使存在后续路由可以在不需要重用当前请求值的情况下匹配。路由系统只会重用 URL 模式中较早出现的段变量的值，而不会重用提供给 `Html.ActionLink` 方法的任何参数。假设我尝试创建这样一个链接：

```csharp
...
@Html.ActionLink("Click me", "List", "Catalog", new {color="Aqua"}, null)
...
```

我为 `color` 提供了值，但没有为 `page` 提供。但是 `color` 在 URL 模式中出现在 `page` 之前，因此路由系统*不会*重用来自传入 URL 的值，并且该路由将无法匹配。

处理此行为的最佳方法是防止它发生。我强烈建议您不要依赖此行为，并且您应该为 URL 模式中的所有段变量提供值。依赖此行为不仅会使您的代码更难阅读，而且您最终会假设用户发出请求的顺序，这在您的应用程序进入维护阶段时最终会带来麻烦。

## 指定 HTML 属性

我一直专注于 `ActionLink` 辅助方法生成的 URL，但请记住，该方法会生成一个完整的 HTML 锚点（`a`）元素。我可以通过提供一个匿名类型来设置此元素的属性，该类型的属性对应于我需要的属性。清单 16-8 展示了如何修改 `ActionName.cshtml` 视图，为 HTML `a` 元素设置 `id` 属性和 `class` 属性。

***清单 16-8***. 在 `ActionName.cshtml` 文件中生成带属性的锚点元素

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
    <div>
        @Html.ActionLink("This is an outgoing URL",
            "Index", "Home", null, new {
                id = "myAnchorID",
                @class = "myCSSClass"
            })
    </div>
</body>
</html>
```

我创建了一个具有 `id` 和 `class` 属性的新匿名类型，并将其作为参数传递给 `ActionLink` 方法。我为额外的段变量值传递了 `null`，表示我没有要提供的值。

![image](img/sq.jpg) **提示** 请注意，我在 `class` 属性前添加了 `@` 字符。这是一个 C# 语言特性，允许将保留关键字用作类成员的名称。在本书第 1 部分的 SportsStore 应用程序中，我使用了此技术将元素分配给 Bootstrap 类。

当此对 `ActionLink` 的调用被渲染时，我得到以下 HTML：

```html
<a class="myCSSClass" href="/" id="myAnchorID">This is an outgoing URL</a>
```

## 在链接中生成完全限定的 URL

到目前为止，我生成的所有链接都包含相对 URL，但我也可以使用 `ActionLink` 辅助方法来生成完全限定的 URL，如清单 16-9 所示。

***清单 16-9***. 在 `ActionName.cshtml` 文件中生成完全限定的 URL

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
    <div>
        @Html.ActionLink("This is an outgoing URL", "Index", "Home",
            "https", "myserver.mydomain.com", " myFragmentName",
            new { id = "MyId" },
            new { id = "myAnchorID", @class = "myCSSClass" })
    </div>
</body>
</html>
```

这是参数最多的 `ActionLink` 重载，它接受协议（示例中的 `https`）、目标服务器名称（`myserver.mydomain.com`）和 URL 片段（`myFragmentName`）的值，以及您之前看到的所有其他选项。当在视图中渲染时，`ActionLink` 辅助方法会生成以下 HTML：

```html
<a class="myCSSClass"
     href="https://myserver.mydomain.com/Home/Index/MyId#myFragmentName"
     id="myAnchorID">This is an outgoing URL</a>
```

我建议尽可能使用相对 URL。完全限定的 URL 会创建对应用程序基础设施呈现给用户的方式的依赖。我见过一些大型应用程序，它们依赖于绝对 URL，却因网络基础设施或域名策略的不协调变更而崩溃，而这些变更通常不在程序员的控制范围内。

## 生成 URL（而非链接）



`Html.ActionLink`辅助方法生成完整的 HTML `<a>`元素，这通常是创建视图时所需要的，但有时你可能只需要一个 URL，而不需要周围的 HTML。在这种情况下，可以使用`Url.Action`方法仅生成 URL，而不生成周围的 HTML。清单 16-10 展示了我在`ActionName.cshtml`文件中所做的更改，以使用`Url.Action`辅助方法创建一个 URL。

**清单 16-10**. 在`ActionName.cshtml`文件中生成不带周围 HTML 的 URL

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
        This is a URL:
        @Url.Action("Index", "Home", new { id = "MyId" })
    </div>
</body>
</html>
```

`Url.Action`方法的工作方式与`Html.ActionLink`方法相同，区别在于它仅生成 URL。这两个方法的重载版本及其接受的参数是相同的，你可以使用`Url.Action`完成我在前面章节中用`Html.ActionLink`演示的所有操作。你可以在图 16-3 中看到清单 16-10 中的 URL 在视图中的渲染效果。

![9781430265290_Fig16-03.jpg](img/9781430265290_Fig16-03.jpg)

**图 16-3**. 在视图中渲染 URL（与链接相对）

## 在操作方法中生成出站 URL

大多数情况下，你需要在视图中生成出站 URL，但有时你可能需要在操作方法内部执行类似的操作。这可以通过使用与视图中相同的辅助方法来实现，如清单 16-11 所示，该清单展示了我在`Home`控制器中添加的一个新的操作方法。

**清单 16-11**. 在`HomeController.cs`文件中生成出站 URL

```
using System.Web.Mvc;

namespace UrlsAndRoutes.Controllers {
    public class HomeController : Controller {

public ActionResult Index() {
            ViewBag.Controller = "Home";
            ViewBag.Action = "Index";
            return View("ActionName");
        }

public ActionResult CustomVariable(string id = "DefaultId") {
            ViewBag.Controller = "Home";
            ViewBag.Action = "CustomVariable";
            ViewBag.CustomVariable = id;
            return View();
        }

public ViewResult MyActionMethod() {
            string myActionUrl = Url.Action("Index", new { id = "MyID" });
            string myRouteUrl = Url.RouteUrl(new { controller = "Home",
                action = "Index" });
            //... do something with URLs...
            return View();
        }
    }
}
```

对于示例应用程序中的路由，`myActionUrl`变量将被设置为`/Home/Index/MyID`，而`myRouteUrl`变量将被设置为`/`，这与在视图中调用这些辅助方法所产生的结果一致。

一个更常见的需求是将客户端浏览器重定向到另一个 URL，这可以通过返回调用`RedirectToAction`方法的结果来实现，如清单 16-12 所示。

**清单 16-12**. 在`HomeController.cs`文件中重定向到另一个操作

```
...
public RedirectToRouteResult MyActionMethod() {
    return RedirectToAction("Index");
}
...
```

`RedirectToAction`方法的结果是一个`RedirectToRouteResult`，它指示 MVC 框架向一个将调用指定操作的 URL 发出重定向指令。`RedirectToAction`方法有常见的重载版本，用于指定控制器和生成 URL 中段变量的值。

如果你想使用仅由对象属性生成的 URL 发送重定向，可以使用`RedirectToRoute`方法，如清单 16-13 所示。此方法也返回一个`RedirectToRouteResult`对象，并且其效果与调用`RedirectToAction`方法完全相同。

**清单 16-13**. 在`HomeController.cs`文件中重定向到 URL

```
...
public RedirectToRouteResult MyActionMethod() {
    return RedirectToRoute(new { controller = "Home", action = "Index", id = "MyID" });
}
...
```

## 从特定路由生成 URL

在前面的示例中，我让路由系统选择用于生成 URL 或链接的路由。在本节中，我将向你展示如何控制此过程并选择特定路由。在清单 16-14 中，我更改了`RouteConfig.cs`文件中的路由信息，以更好地演示此功能。

**清单 16-14**. 更改`RouteConfig.cs`文件中的路由配置

```
...
public static void RegisterRoutes(RouteCollection routes) {
    routes.MapMvcAttributeRoutes();
    routes.MapRoute("MyRoute", "{controller}/{action}");
    routes.MapRoute("MyOtherRoute", "App/{action}", new { controller = "Home" });
}
...
```

此配置中有两条路由，并且我为这两条路由都指定了名称：`MyRoute`和`MyOtherRoute`。为路由命名有两个原因：

*   作为路由用途的提醒
*   以便你可以选择特定的路由来生成出站 URL

我安排路由的顺序，使得最不具体的路由出现在列表的最前面。这意味着如果我使用`ActionLink`方法生成链接，如下所示：

```
...
@Html.ActionLink("Click me", "Index", "Customer")
...
```

出站链接将始终使用`MyRoute`生成，如下所示：

```
<a href="/Customer/Index">Click me</a>
```

你可以通过使用`Html.RouteLink`方法覆盖默认的路由匹配行为，该方法允许你指定要使用的路由，如下所示：

```
...
@Html.RouteLink("Click me", "MyOtherRoute","Index", "Customer")
...
```

结果是辅助方法生成的链接如下所示：

```
<a Length="8" href="/App/Index?Length=5">Click me</a>
```

在这种情况下，我指定的控制器`Customer`被路由覆盖，链接改为指向`Home`控制器。

你也可以为使用`Route`属性定义的路由指定名称。在清单 16-15 中，你可以看到我如何在`Customer`控制器中为这样的路由指定名称。

**清单 16-15**. 在`CustomerController.cs`文件中命名路由

```
...
[Route("Add/{user}/{id:int}", Name="AddRoute")]
public string Create(string user, int id) {
    return string.Format("Create Method - User: {0}, ID: {1}", user, id);
}
...
```

此示例中的新增内容是为`Name`属性设置一个值，我在第 15 章中描述过该属性。在此示例中，我将名称`AddRoute`分配给属性创建的路由，这允许我通过名称生成路由。

**关于命名路由的反对意见**

依赖路由名称来生成出站 URL 的问题在于，这样做打破了 MVC 设计模式中至关重要的关注点分离。在视图或操作方法中生成链接或 URL 时，我希望专注于用户将被导向的操作和控制器，而不是将要使用的 URL 格式。通过将不同路由的知识引入视图或控制器，我创建了本应避免的依赖关系。我倾向于避免为路由命名（即为路由名称参数指定`null`），并更倾向于使用代码注释来提醒自己每条路由的用途。

## 自定义路由系统



您已经了解了路由系统的灵活性和可配置性，但如果它不能满足您的需求，您可以自定义其行为。在本节中，我将向您展示实现此目的的两种方法。

## 创建自定义 `RouteBase` 实现

如果您不喜欢标准 `Route` 对象匹配 URL 的方式，或者想要实现一些特殊功能，您可以从 `RouteBase` 派生一个替代类。这使您可以控制 URL 的匹配方式、参数的提取方式以及出站 URL 的生成方式。要从 `RouteBase` 派生一个类，您需要实现两个方法：

- `GetRouteData(HttpContextBase httpContext)`：这是**入站 URL 匹配**的工作机制。框架会依次对 `RouteTable.Routes` 中的每个条目调用此方法，直到其中一个返回非空值。
- `GetVirtualPath(RequestContext requestContext, RouteValueDictionary values)`：这是**出站 URL 生成**的工作机制。框架会依次对 `RouteTable.Routes` 中的每个条目调用此方法，直到其中一个返回非空值。

为了演示这种自定义，我将创建一个处理旧版 URL 请求的 `RouteBase` 类。假设我已将现有应用程序迁移到 MVC 框架，但某些用户已将迁移前的 URL 添加为书签或将其硬编码到脚本中。我仍然希望支持这些旧 URL。我可以通过常规路由系统来处理此问题，但这个问题为本节提供了一个很好的示例。

首先，我需要创建一个接收旧版请求的控制器。我将此控制器命名为 `LegacyController`，其内容如清单 16-16 所示。

***清单 16-16***. `LegacyController.cs` 文件的内容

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

在这个简单的控制器中，`GetLegacyURL` 操作方法接收参数并将其作为视图模型传递给视图。如果我在实际项目中实现此控制器，我会使用此方法来检索所请求的文件。但在这里，我只是在视图中显示 URL。

![image](img/sq.jpg) **提示**：请注意，在清单 16-16 中，我将传递给 `View` 方法的参数强制转换为 `object`。`View` 方法的重载版本之一接受一个指定要渲染的视图名称的字符串，如果没有强制转换，这将是 C# 编译器认为我想要的重载。为了避免这种情况，我将其强制转换为 `object`，以便明确地调用传递视图模型并使用默认视图的重载。我也可以通过使用同时接受视图名称和视图模型的重载来解决此问题，但我更倾向于尽可能不将操作方法显式关联到视图。

在 `Views/Legacy` 文件夹中创建一个名为 `GetLegacyURL.cshtml` 的视图，并将新文件的内容设置为与清单 16-17 一致。

***清单 16-17***. `GetLegacyURL.cshtml` 文件的内容

```
@model string

@{
    ViewBag.Title = "GetLegacyURL";
    Layout = null;
}

<h2>GetLegacyURL</h2>

The URL requested was: @Model
```

我想演示自定义路由行为，因此我不会花时间创建复杂的操作和视图，而只是显示模型值。现在，我已经可以创建 `RouteBase` 类的自定义派生类了。

## 路由入站 URL

我在 `Infrastructure` 文件夹中添加了一个名为 `LegacyRoute.cs` 的类文件（我喜欢将不属于其他任何地方的辅助类放在这里）。此文件的内容如清单 16-18 所示。

***清单 16-18***. `LegacyRoute.cs` 文件的内容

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

此类的构造函数接受一个字符串数组，该数组表示此路由类将支持的各个 URL。我将在稍后注册路由时指定这些 URL。此类中值得注意的是 `GetRouteData` 方法，路由系统调用它来检查 `LegacyRoute` 类是否可以匹配传入的 URL。

如果该类无法匹配请求，则返回 `null`，路由系统将继续处理列表中的下一个路由并重复该过程。如果该类*可以*匹配请求，则返回一个包含控制器和操作变量值以及任何其他要传递给操作方法的值的 `RouteData` 实例。

当我创建 `RouteData` 对象时，需要传入我希望处理所生成值的处理程序。我使用标准的 `MvcRouteHandler` 类，该类负责为控制器和操作值赋予含义：

```
...
result = new RouteData(this, new MvcRouteHandler());
...
```

对于绝大多数 MVC 应用程序，这是您需要的类，因为它将路由系统连接到 MVC 应用程序的控制器/操作模型。但是，您可以实现 `MvcRouteHandler` 的替代品，我将在本章后面的“创建自定义路由处理程序”部分中进行演示。

在此自定义 `RouteBase` 实现中，我准备匹配对传递给构造函数的任何 URL 的请求。当我收到这样的 URL 时，我会将控制器和操作方法的硬编码值添加到 `RouteValues` 对象中。我还会将请求的 URL 作为 `legacyURL` 属性传递。请注意，此属性的名称与 `Legacy` 控制器中操作方法的参数名称匹配，从而确保我生成的值将通过参数传递给操作方法。

最后一步是注册一个使用自定义 `RouteBase` 类的新路由。您可以在清单 16-19 中看到如何执行此操作，该清单显示了添加到 `RouteConfig.cs` 文件中的内容。

***清单 16-19***. 在 `RouteConfig.cs` 文件中注册自定义 `RouteBase` 实现

```
using System.Web.Mvc;
using System.Web.Routing;
using UrlsAndRoutes.Infrastructure;

namespace UrlsAndRoutes {
    public class RouteConfig {

public static void RegisterRoutes(RouteCollection routes) {
            routes.MapMvcAttributeRoutes();

routes.Add(new LegacyRoute(
                    "∼/articles/Windows_3.1_Overview.html",
                    "∼/old/.NET_1.0_Class_Library"));

routes.MapRoute("MyRoute", "{controller}/{action}");
            routes.MapRoute("MyOtherRoute", "App/{action}", new { controller = "Home" });
        }

}
}
```



我创建了一个新的 `LegacyRoute` 类实例，并将希望其路由的 URL 传递给它。然后，我使用 `Add` 方法将该对象添加到 `RouteCollection` 中。现在，当我启动应用程序并请求我定义的某个旧版 URL 时，该请求将由 `LegacyRoute` 类路由，并定向到 `Legacy` 控制器，如图 16-4 所示。

![9781430265290_Fig16-04.jpg](img/9781430265290_Fig16-04.jpg)

图 16-4. 使用自定义 `RouteBase` 实现路由请求

## 生成传出 URL

为了支持传出 URL 的生成，我需要在 `LegacyRoute` 类中实现 `GetVirtualPath` 方法。如果该类无法生成特定的 URL，我通过返回 `null` 来告知路由系统。否则，我返回一个 `VirtualPathData` 类的实例。清单 16-20 展示了此方法的实现。

**清单 16-20**. 在 `LegacyRoute.cs` 文件中实现 `GetVirtualPath` 方法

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

在前面的章节中，我一直使用匿名类型来传递段变量和其他细节。但在幕后，路由系统会将这些转换为 `RouteValueDictionary` 对象，以便 `RouteBase` 实现能够处理它们。清单 16-21 展示了向 `ActionName.cshtml` 视图文件添加的内容，该文件使用自定义路由类生成传出 URL。

**清单 16-21**. 在 `ActionName.cshtml` 文件中通过自定义路由生成传出 URL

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
        This is a URL:
        @Html.ActionLink("Click me", "GetLegacyURL",
            new { legacyURL = "∼/articles/Windows_3.1_Overview.html" })
    </div>
</body>
</html>
```

当渲染此视图时，如果你请求一个像 `/Home/Index` 这样的 URL，`ActionLink` 辅助方法会生成以下 HTML，正如你所期望的那样：

```
<a href="/articles/Windows_3.1_Overview.html">Click me</a>
```

使用 `legacyURL` 属性创建的匿名类型会被转换为一个包含同名键的 `RouteValueDictionary` 类。在这个例子中，我决定，如果存在名为 `legacyURL` 的键，并且其值是被传递给构造函数的 URL 之一，那么我就能处理传出 URL 的请求。我可以更具体地检查 `controller` 和 `action` 的值，但对于一个简单的例子来说，这已经足够了。

如果匹配成功，我会创建一个新的 `VirtualPathData` 实例，传入当前对象的引用和传出 URL。我使用了 `UrlHelper` 类的 `Content` 方法，将应用程序相对 URL 转换为可以传递给浏览器的 URL。路由系统会在 URL 前额外添加一个 `/`，所以我必须注意从生成的 URL 中移除开头的字符。

## 创建自定义路由处理程序

在我的路由中，我一直依赖 `MvcRouteHandler`，因为它将路由系统连接到 MVC 框架，而这是本书的重点。即便如此，路由系统允许我通过实现 `IRouteHandler` 接口来定义自己的路由处理程序。清单 16-22 显示了我添加到示例项目 `Infrastructure` 文件夹中的 `CustomRouteHandler.cs` 类文件的内容。

**清单 16-22**. 在 `CustomRouteHandler.cs` 文件中实现 `IRouteHandler` 接口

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

`IRouteHandler` 接口的目的是提供一种生成 `IHttpHandler` 接口实现的方法，该接口负责处理请求。在这些接口的 MVC 实现中，会查找控制器、调用操作方法、渲染视图，并将结果写入响应。我的实现稍微简单一些：它只是将单词 `Hello` 写入客户端（不是包含该单词的 HTML 文档，而只是文本）。

![image](img/sq.jpg) **注意** `IHttpHandler` 接口由 ASP.NET 平台定义，是标准请求处理系统的一部分，我在 2014 年由 Apress 出版的《Pro ASP.NET MVC 5 Platform》一书中对此进行了描述。你不需要理解 ASP.NET 处理请求的方式来编写 MVC 框架应用程序，但有一些自定义和扩展该过程的功能，这些功能对于高级或复杂的应用程序可能很有用。

当我在 `RouteConfig.cs` 文件中定义路由时，我注册了自定义路由处理程序，如清单 16-23 所示。

**清单 16-23**. 在 `RouteConfig.cs` 文件中使用自定义路由处理程序

```
...
public static void RegisterRoutes(RouteCollection routes) {
    routes.MapMvcAttributeRoutes();

routes.Add(new Route("SayHello", new CustomRouteHandler()));

routes.Add(new LegacyRoute(
            "∼/articles/Windows_3.1_Overview.html",
            "∼/old/.NET_1.0_Class_Library"));

routes.MapRoute("MyRoute", "{controller}/{action}");
    routes.MapRoute("MyOtherRoute", "App/{action}", new { controller = "Home" });
}
...
```

当我请求 URL `/SayHello` 时，自定义路由处理程序被用来处理该请求。图 16-5 显示了结果。

![9781430265290_Fig16-05.jpg](img/9781430265290_Fig16-05.jpg)

图 16-5. 使用自定义请求处理程序

实现自定义路由处理意味着要承担通常由系统为你处理的功能的责任，例如控制器和操作解析。但这确实给了你极大的自由：你可以选择性地采用 MVC 框架的某些部分而忽略其他部分，甚至可以实现一个全新的架构模式。

## 使用区域

MVC 框架支持将 Web 应用程序组织成*区域*，每个区域代表应用程序的一个功能片段，例如管理、计费、客户支持等。这在大型项目中非常有用，因为如果所有控制器、视图和模型都放在一组文件夹中，管理起来会变得很困难。



每个 MVC 区域都有自己的文件夹结构，允许你将所有内容分开。这使得应用程序的哪些项目元素与每个功能区域相关更加明显，帮助多个开发人员在项目上工作而不会相互冲突。区域主要通过路由系统得到支持，这就是为什么我选择在 URL 和路由旁边介绍这个功能。在本节中，我将向你展示如何在 MVC 项目中设置和使用区域。

## 创建区域

要向示例 MVC 应用程序添加区域，右键单击`解决方案资源管理器`窗口中的`UrlsAndRoutes`项目项，然后从弹出菜单中选择`添加` ![image](img/arrow.jpg) `区域`。Visual Studio 将提示你输入区域名称，如图 16-6 所示。在这种情况下，我指定了一个名为`Admin`的区域。这是一个非常常见的区域，因为许多 Web 应用程序需要将面向客户的功能和管理功能分开。单击`添加`按钮创建区域。

![9781430265290_Fig16-06.jpg](img/9781430265290_Fig16-06.jpg)

图 16-6. 向 MVC 应用程序添加区域

单击`添加`后，Visual Studio 将向项目添加一个`Areas`文件夹。其中包含一个名为`Admin`的文件夹，代表我刚刚创建的区域。如果我创建其他区域，这里将创建其他文件夹。

在`Areas/Admin`文件夹内部，你会看到一个迷你 MVC 项目。其中有名为`Controllers`、`Models`和`Views`的文件夹。前两个是空的，但`Views`文件夹包含一个`Shared`文件夹（以及一个配置视图引擎的`web.config`文件，但我对视图引擎不感兴趣，直到第 20 章）。

`Areas`文件夹还包含一个名为`AdminAreaRegistration.cs`的文件，它定义了`AdminAreaRegistration`类，如清单 16-24 所示。

***清单 16-24***. `AdminAreaRegistration.cs`文件的内容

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

这个类的有趣部分是`RegisterArea`方法。从清单中可以看出，此方法注册了一个 URL 模式为`Admin/{controller}/{action}/{id}`的路由。我可以在此方法中定义其他路由，这些路由将特定于此区域。

![image](img/sq.jpg) **警告** 如果你为路由分配名称，必须确保它们在整个应用程序中是唯一的，而不仅仅是在它们所针对的区域中。

我不需要采取任何措施来确保调用此注册方法。Visual Studio 在创建项目时向`Global.asax`文件添加了一条语句，负责设置区域，你可以在清单 16-25 中看到。

***清单 16-25***. `Global.asax`文件中的区域注册设置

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

对静态方法`AreaRegistration.RegisterAllAreas`的调用导致 MVC 框架遍历应用程序中的所有类，找到那些派生自`AreaRegistration`类的类，并对每个类调用`RegisterArea`方法。

![image](img/sq.jpg) **警告** 不要更改`Application_Start`方法中与路由相关的语句的顺序。如果在调用`AreaRegistration.RegisterAllAreas`之前调用`RegisterRoutes`，那么你的路由将在区域路由之前定义。鉴于路由是按顺序评估的，这意味着对区域控制器的请求很可能会与错误的路由匹配。

传递给每个区域的`RegisterArea`方法的`AreaRegistrationContext`类公开了一组`MapRoute`方法，区域可以使用这些方法以与主应用程序在`Global.asax`的`RegisterRoutes`方法中相同的方式注册路由。

![image](img/sq.jpg) **注意** `AreaRegistrationContext`类中的`MapRoute`方法会自动将你注册的路由限制为包含该区域控制器的命名空间。这意味着当你在区域中创建控制器时，必须将其保留在默认命名空间中；否则，路由系统将无法找到它。

## 填充区域

你可以像在前面的示例中看到的那样，在区域中创建控制器、视图和模型。要创建控制器，右键单击`Admin`区域内的`Controllers`文件夹，然后从弹出菜单中选择`添加` ![image](img/arrow.jpg) `控制器`。从选项列表中选择`MVC 5 控制器 - 空`，单击`添加`按钮，设置控制器名称，然后单击`添加`按钮创建新的控制器类。

为了演示区域如何隔离应用程序的各个部分，我向`Admin`区域添加了一个`Home`控制器。你可以在清单 16-26 中看到`Areas/Admin/Controllers/HomeController.cs`文件的内容。

***清单 16-26***. `Areas/Admin/Controllers/HomeController.cs`文件的内容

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

我不打算更改控制器代码。仅渲染与`Index`操作方法关联的默认视图就足以满足此示例。创建`Areas/Admin/Views/Home`文件夹，在`解决方案资源管理器`中右键单击它，然后从菜单中选择`添加` ![image](img/arrow.jpg) `MVC 5 视图页（Razor）`。将名称设置为`Index.cshtml`，单击`确定`创建文件，并编辑内容以匹配清单 16-27 中所示的内容。

***清单 16-27***. `Areas/Admin/Views/Home/Index.cshtml`文件的内容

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

所有这些的重点是表明在区域内工作与在 MVC 项目的主部分中工作完全相同。如果你启动应用程序并导航到`/Admin/Home/Index`，你将看到添加到`Admin`区域的视图，如图 16-7 所示。

![9781430265290_Fig16-07.jpg](img/9781430265290_Fig16-07.jpg)

图 16-7. 渲染区域视图

## 解决控制器歧义问题

好吧，我稍微撒了个谎：区域并不像它们可能看起来那样完全自包含。如果你导航到`/Home/Index`URL，你将看到图 16-8 中显示的错误。

![9781430265290_Fig16-08.jpg](img/9781430265290_Fig16-08.jpg)



图 16-8. 存在歧义的控制器错误

当某个区域被注册后，该区域定义的所有路由都会被限制在与该区域关联的命名空间内。这就是为什么我能够请求 `/Admin/Home/Index` 并访问到 `UrlsAndRuutes.Areas.Admin.Controllers` 命名空间中的 `HomeController` 类。

然而，在 `RouteConfig.cs` 文件的 `RegisterRoutes` 方法中定义的路由则没有类似的限制。为方便回顾，我在清单 16-28 中列出了示例应用程序的当前路由配置。

**清单 16-28**. `RouteConfig.cs` 文件中示例 MVC 应用程序的路由配置

```
...
public static void RegisterRoutes(RouteCollection routes) {

routes.MapMvcAttributeRoutes();

routes.Add(new Route("SayHello", new CustomRouteHandler()));

routes.Add(new LegacyRoute(
        "∼/articles/Windows_3.1_Overview.html",
        "∼/old/.NET_1.0_Class_Library"));

routes.MapRoute("MyRoute", "{controller}/{action}");
    routes.MapRoute("MyOtherRoute", "App/{action}", new { controller = "Home" });
}
...
```

名为 `MyRoute` 的路由将浏览器传入的 URL 转换为 `Home` 控制器的 `Index` 操作。此时，我遇到了一个错误，因为该路由没有设置命名空间限制，而 MVC 框架能够看到两个 `HomeController` 类。为了解决这个问题，我需要在所有可能引发冲突的路由中优先指定主控制器的命名空间，如清单 16-29 所示。

**清单 16-29**. 在 `RouteConfig.cs` 文件中解决区域命名空间冲突

```
...
public static void RegisterRoutes(RouteCollection routes) {

routes.MapMvcAttributeRoutes();

routes.Add(new Route("SayHello", new CustomRouteHandler()));

routes.Add(new LegacyRoute(
            "∼/articles/Windows_3.1_Overview.html",
            "∼/old/.NET_1.0_Class_Library"));

routes.MapRoute("MyRoute", "{controller}/{action}", null,
        new[] {"UrlsAndRoutes.Controllers"});
    routes.MapRoute("MyOtherRoute", "App/{action}", new { controller = "Home" },
        new[] { "UrlsAndRoutes.Controllers" });
}
...
```

这一更改确保了主项目中的控制器在解析请求时获得优先权。当然，如果你希望优先考虑某个区域中的控制器，也可以反过来设置。

## 使用特性创建区域

你也可以通过将 `RouteArea` 特性应用于控制器类来创建区域。在清单 16-30 中，你可以看到我如何将 `Customer` 控制器中的操作方法分配到一个名为 `Services` 的新区域。

**清单 16-30**. 在 `CustomerController.cs` 文件中使用特性创建区域

```
using System.Web.Mvc;

namespace UrlsAndRoutes.Controllers {
    [RouteArea("Services")]
    [RoutePrefix("Users")]
    public class CustomerController : Controller {

[Route("∼/Test")]
        public ActionResult Index() {
            ViewBag.Controller = "Customer";
            ViewBag.Action = "Index";
            return View("ActionName");
        }

[Route("Add/{user}/{id:int}", Name="AddRoute")]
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

`RouteArea` 特性会将所有由 `Route` 特性定义的路由移动到指定的区域中。该特性与 `RoutePrefix` 特性结合的效果意味着，例如，要访问 `Create` 操作方法，我必须创建一个如下所示的 URL：

```
http://localhost:34855/Services/Users/Add/Adam/100
```

`RouteArea` 特性不会影响由 `Route` 特性定义但以 `∼/` 开头的路由。这意味着，例如，我仍然可以通过以下 URL 访问 `Index` 操作方法：

```
http://localhost:34855/Test/
```

`RouteArea` 对未定义 `Route` 特性的操作方法没有影响，这意味着 `List` 操作方法的路由由 `RouteConfig.cs` 文件决定，而非基于特性的路由。

## 生成指向区域内操作的链接

你无需采取任何特殊步骤来创建指向当前请求所属同一 MVC 区域内操作的链接。MVC 框架会检测到请求与特定区域相关，并确保出站 URL 生成仅在该区域定义的路由中找到匹配项。例如，在 `Admin` 区域的视图中添加对 `Html.ActionLink` 帮助器的调用，如下所示：

```
...
@Html.ActionLink("点击我", "About")
...
```

将生成以下 HTML：

```
<a href="/Admin/Home/About">点击我</a>
```

要创建指向*不同*区域或完全不指向任何区域的操作的链接，你必须创建一个名为 `area` 的变量，并使用它来指定所需区域的名称，如下所示：

```
...
@Html.ActionLink("点击我前往另一个区域", "Index", new { area = "Support" })
...
```

正因如此，`area` 被保留，不能用作片段变量名。此调用生成的 HTML 如下（假设你创建了一个名为 `Support` 的区域，并且该区域定义了合适的路由）：

```
<a href="/Support/Home">点击我前往另一个区域</a>
```

如果你想链接到顶层控制器（`/Controllers` 文件夹中的控制器）上的某个操作，则应将区域指定为空字符串，如下所示：

```
...
@Html.ActionLink("点击我前往另一个区域", "Index", new { area = "" })
...
```

## 路由对磁盘文件的请求

并非所有对 MVC 应用程序的请求都是针对控制器和操作的。大多数应用程序需要一种方式来提供诸如图片、静态 HTML 文件、JavaScript 库等内容。作为演示，我创建了一个 `Content` 文件夹，并使用 HTML 页面项模板在其中添加了一个名为 `StaticContent.html` 的文件。清单 16-31 显示了该 HTML 文件的内容。

**清单 16-31**. `StaticContent.html` 文件的内容

```
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
    <head><title>静态 HTML 内容</title></head>
    <body>
        这是静态 html 文件 (∼/Content/StaticContent.html)
    </body>
</html>
```

路由系统为提供此类内容提供了内置支持。如果你启动应用程序并请求 URL `/Content/StaticContent.html`，你将在浏览器中看到这个简单 HTML 文件的内容，如图 16-9 所示。

![9781430265290_Fig16-09.jpg](img/9781430265290_Fig16-09.jpg)

图 16-9. 请求静态内容文件

默认情况下，路由系统会在评估应用程序的路由*之前*检查 URL 是否与磁盘文件匹配，这就是为什么我无需添加路由就能获得图 16-9 所示结果的原因。

如果请求的 URL 与文件系统中的磁盘文件匹配，则会提供该磁盘文件，而应用程序定义的路由将永远不会被使用。可以通过将 `RouteCollection` 的 `RouteExistingFiles` 属性设置为 `true` 来反转此行为，以便在检查磁盘文件之前先评估路由，如清单 16-32 所示。



***清单 16-32***. 在 `RouteConfig.cs` 文件中启用文件检查前的路由评估

```
using System.Web.Mvc;
using System.Web.Routing;
using UrlsAndRoutes.Infrastructure;

namespace UrlsAndRoutes {
    public class RouteConfig {

public static void RegisterRoutes(RouteCollection routes) {

routes.RouteExistingFiles = true;

routes.MapMvcAttributeRoutes();

routes.Add(new Route("SayHello", new CustomRouteHandler()));

routes.Add(new LegacyRoute(
                    "∼/articles/Windows_3.1_Overview.html",
                    "∼/old/.NET_1.0_Class_Library"));

routes.MapRoute("MyRoute", "{controller}/{action}", null,
                new[] { "UrlsAndRoutes.Controllers" });
            routes.MapRoute("MyOtherRoute", "App/{action}", new { controller = "Home" },
                new[] { "UrlsAndRoutes.Controllers" });
        }
    }
}
```

惯例是将此语句放置在 `RegisterRoutes` 方法的开头附近，不过即使你在定义路由之后设置它，它也会生效。

## 配置应用程序服务器

Visual Studio 使用 IIS Express 作为 MVC 应用程序项目的应用程序服务器。我不仅需要在 `RegisterRoutes` 方法中将 `RouteExistingFiles` 属性设置为 `true`，还需要告诉 IIS Express 在将请求传递给 MVC 路由系统之前，不要拦截对磁盘文件的请求。

首先，启动 IIS Express。最简单的方法是从 Visual Studio 启动 MVC 应用程序，这会使 IIS Express 图标出现在任务栏上。右键单击该图标，然后从弹出菜单中选择“显示所有应用程序”。在“站点名称”列中单击 `UrlsAndRoutes`，以显示 IIS 配置信息，如图 16-10 所示。

![9781430265290_Fig16-10.jpg](img/9781430265290_Fig16-10.jpg)

图 16-10. IIS Express 配置信息

单击窗口底部的“配置”链接，在 Visual Studio 中打开 IIS Express 配置文件。现在键入 `Control+F` 并搜索 `UrlRoutingModule-4.0`。在配置文件的 `modules` 部分会找到一个条目，你需要将 `preCondition` 属性设置为空字符串，如下所示：

```
...
<add name="UrlRoutingModule-4.0" type="System.Web.Routing.UrlRoutingModule"
    preCondition="" />
...
```

现在在 Visual Studio 中重新启动应用程序，以使修改后的设置生效，并导航到 `/Content/StaticContent.html` URL。你将不会看到文件内容，而是看到图 16-11 中显示的错误消息。出现此错误的原因是，对 HTML 文件的请求已传递给 MVC 路由系统，但匹配该 URL 的路由将请求定向到了不存在的 `Content` 控制器。

![9781430265290_Fig16-11.jpg](img/9781430265290_Fig16-11.jpg)

图 16-11. 请求由路由系统处理的静态内容 URL

## 为磁盘文件定义路由

一旦将该属性设置为 `true`，我就可以定义匹配与磁盘文件对应的 URL 的路由，例如清单 16-33 中所示的路由。

***清单 16-33***. 在 `RouteConfig.cs` 文件中 URL 模式与磁盘文件对应的路由

```
using System.Web.Mvc;
using System.Web.Routing;
using UrlsAndRoutes.Infrastructure;

namespace UrlsAndRoutes {
    public class RouteConfig {

public static void RegisterRoutes(RouteCollection routes) {

routes.RouteExistingFiles = true;

routes.MapMvcAttributeRoutes();

routes.MapRoute("DiskFile", "Content/StaticContent.html",
                new {
                    controller = "Customer",
                    action = "List",
                });

routes.Add(new Route("SayHello", new CustomRouteHandler()));

routes.Add(new LegacyRoute(
                    "∼/articles/Windows_3.1_Overview.html",
                    "∼/old/.NET_1.0_Class_Library"));

routes.MapRoute("MyRoute", "{controller}/{action}", null,
                new[] { "UrlsAndRoutes.Controllers" });
            routes.MapRoute("MyOtherRoute", "App/{action}", new { controller = "Home" },
                new[] { "UrlsAndRoutes.Controllers" });
        }
    }
}
```

此路由将对 URL `Content/StaticContent.html` 的请求映射到 `Customer` 控制器的 `List` 操作。你可以在图 16-12 中看到 URL 映射的效果，该图是我通过启动应用程序并再次导航到 `/Content/StaticContent.html` URL 创建的。

![9781430265290_Fig16-12.jpg](img/9781430265290_Fig16-12.jpg)

图 16-12. 使用路由拦截对磁盘文件的请求

![image](img/sq.jpg) **提示** 你的浏览器可能会缓存旧的响应，尤其是在你使用我在第 14 章中描述的浏览器链接功能时。如果发生这种情况，请重新加载网页，你应该会看到图中所示的响应。

路由针对磁盘文件的请求需要仔细考虑，尤其是因为 URL 模式会像匹配其他 URL 一样急切地匹配这些类型的 URL。例如，正如你在上一节中看到的，对 `/Content/StaticContent.html` 的请求会被 `{controller}/{action}` 这样的 URL 模式匹配。除非你小心谨慎，否则最终可能会得到一些异常奇怪的结果并降低性能。因此，启用此选项是最后的手段。

## 绕过路由系统

我在上一节中演示的设置 `RouteExistingFiles` 属性，使路由系统更具包容性。通常绕过路由系统的请求现在会根据应用程序定义的路由进行评估。

此功能的对立面是使路由系统的包容性*降低*，并阻止 URL 被路由评估。这是通过使用 `RouteCollection` 类的 `IgnoreRoute` 方法实现的，如清单 16-34 所示。

***清单 16-34***. 在 `RouteConfig.cs` 文件中使用 `IgnoreRoute` 方法

```
using System.Web.Mvc;
using System.Web.Routing;
using UrlsAndRoutes.Infrastructure;

namespace UrlsAndRoutes {
    public class RouteConfig {

public static void RegisterRoutes(RouteCollection routes) {

routes.RouteExistingFiles = true;

routes.MapMvcAttributeRoutes();

routes.IgnoreRoute("Content/{filename}.html");

routes.Add(new Route("SayHello", new CustomRouteHandler()));

routes.Add(new LegacyRoute(
                    "∼/articles/Windows_3.1_Overview.html",
                    "∼/old/.NET_1.0_Class_Library"));

routes.MapRoute("MyRoute", "{controller}/{action}", null,
                new[] { "UrlsAndRoutes.Controllers" });
            routes.MapRoute("MyOtherRoute", "App/{action}", new { controller = "Home" },
                new[] { "UrlsAndRoutes.Controllers" });
        }
    }
}
```

你可以使用像 `{filename}` 这样的段变量来匹配一系列 URL。在这种情况下，URL 模式将匹配任何两段 URL，其中第一段是 `Content`，第二段内容具有 `.html` 扩展名。

`IgnoreRoute` 方法在 `RouteCollection` 中创建一个条目，其中路由处理程序是 `StopRoutingHandler` 类的实例，而不是 `MvcRouteHandler`。路由系统被硬编码为识别此处理程序。如果传递给 `IgnoreRoute` 方法的 URL 模式匹配，则不会评估后续路由，就像匹配常规路由时一样。因此，对 `IgnoreRoute` 方法的调用位置很重要。如果你启动应用程序并再次导航到 `/Content/StaticContent.html` URL，你将看到 HTML 文件的内容，因为 `StopRoutingHandler` 对象会在任何其他可能匹配该 URL 的路由之前被处理。



### URL 架构最佳实践

经过以上所有内容，您可能仍不知从何入手设计自己的 URL 架构。您可以直接接受 Visual Studio 为您生成的默认架构，但花些心思设计架构会带来诸多好处。近年来，应用程序 URL 的设计越来越受到重视，并涌现出一些重要的设计原则。遵循这些设计模式，将提升应用程序的可用性、兼容性以及搜索引擎排名。

## 让 URL 简洁且对用户友好

用户会注意到应用程序中的 URL。如果您不同意，不妨回想一下上次尝试向他人发送亚马逊 URL 的经历。以下是本书早期版本的 URL：

```
http://www.amazon.com/Pro-ASP-NET-MVC-Professional-Apress/dp/1430242361/ref=la_B001IU0SNK_1_5?ie=UTF8&qid=1349978167&sr=1-5
```

通过电子邮件发送这样的 URL 已经够糟糕了，但试着在电话里念出来呢？最近我需要这样做时，最终只能报出 ISBN 号码，让来电者自己去查找。如果能用这样的 URL 访问这本书，那就太好了：

```
http://www.amazon.com/books/pro-aspnet-mvc5-framework
```

这种 URL 我*可以*在电话里念出来，而且看起来不像是在写邮件时不小心按到了键盘。

![image](img/sq.jpg) **注意** 需要说明的是，我对亚马逊怀有最高的敬意，它销售的我的书籍数量超过其他所有渠道的总和。我确信亚马逊团队的每一位成员都是极其聪明和优秀的人。他们绝不会因为对我 URL 格式的批评这种小事而停止销售我的书籍。我爱亚马逊。我崇拜亚马逊。我只是希望他们能修复一下 URL。

以下是创建友好 URL 的一些简单指南：

*   设计 URL 来描述其内容，而非应用程序的实现细节。使用 `/Articles/AnnualReport` 而非 `/Website_v2/CachedContentServer/FromCache/AnnualReport`。
*   优先使用内容标题而非 ID 编号。使用 `/Articles/AnnualReport` 而非 `/Articles/2392`。如果必须使用 ID 编号（以区分标题相同的项目，或避免通过标题查找项目所需的额外数据库查询），则同时使用两者（`/Articles/2392/AnnualReport`）。虽然输入时间更长，但对人类来说更有意义，并能提升搜索引擎排名。您的应用程序可以忽略标题，直接显示与该 ID 匹配的项目。
*   HTML 页面*不要*使用文件扩展名（例如 `.aspx` 或 `.mvc`），但特定文件类型（如 `.jpg`、`.pdf` 和 `.zip`）*要*使用。如果正确设置了 MIME 类型，Web 浏览器并不关心文件扩展名，但用户仍然期望 PDF 文件以 `.pdf` 结尾。
*   创建层次结构感（例如 `/Products/Menswear/Shirts/Red`），以便访问者能猜出父类别的 URL。
*   不区分大小写（用户可能想从打印页面上输入 URL）。ASP.NET 路由系统默认不区分大小写。
*   避免使用符号、代码和字符序列。如果需要单词分隔符，请使用连字符（如 `/my-great-article`）。下划线不友好，URL 编码的空格则显得怪异（`/my+great+article`）或令人反感（`/my%20great%20article`）。
*   不要更改 URL。断开的链接等于失去业务。当您确实需要更改 URL 时，应尽可能长时间地通过永久（301）重定向来支持旧的 URL 架构。
*   保持一致性。在整个应用程序中采用统一的 URL 格式。

URL 应简短、易于输入、可破解（用户可编辑）、持久，并能可视化网站结构。可用性专家雅各布·尼尔森在 [`www.useit.com/alertbox/990321.html`](http://www.useit.com/alertbox/990321.html) 上对此主题进行了深入探讨。万维网发明者蒂姆·伯纳斯-李也提供了类似建议（参见 [`www.w3.org/Provider/Style/URI`](http://www.w3.org/Provider/Style/URI)）。

## GET 与 POST：选择正确的方法

经验法则是：GET 请求应用于所有只读信息检索，而 POST 请求应用于任何改变应用程序状态的操作。从标准合规性角度来说，GET 请求用于*安全*交互（除信息检索外无副作用），POST 请求用于*不安全*交互（做出决策或更改某些内容）。这些约定由万维网联盟（W3C）制定，详见 [`www.w3.org/Protocols/rfc2616/rfc2616-sec9.html`](http://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html)。

GET 请求是*可寻址的*：所有信息都包含在 URL 中，因此可以对这些地址进行书签标记和链接。

不要将 GET 请求用于改变状态的操作。许多 Web 开发者在 2005 年 Google Web Accelerator 公开发布时，通过惨痛教训学到了这一点。该应用程序会预取每个页面链接的所有内容，这在 HTTP 中是合法的，因为 GET 请求应该是安全的。不幸的是，许多 Web 开发者忽略了 HTTP 约定，在应用程序中放置了简单的“删除项目”或“添加到购物车”链接。混乱随之而来。

有一家公司认为其内容管理系统遭到了反复的恶意攻击，因为他们所有的内容不断被删除。后来他们发现，是一个搜索引擎爬虫访问了管理页面的 URL，并爬取了所有删除链接。身份验证或许能保护您免受此类攻击，但无法保护您免受 Web 加速器的影响。

## 总结

在本章中，我向您展示了 MVC 框架路由系统的高级功能，说明了如何生成出站链接和 URL，以及如何自定义路由系统。在此过程中，我介绍了区域的概念，并阐述了我对如何创建有用且有意义的 URL 架构的看法。在下一章中，我将转向控制器和操作，它们是 MVC 框架的核心。我将详细解释它们的工作原理，并向您展示如何使用它们来获得最佳应用程序效果。

