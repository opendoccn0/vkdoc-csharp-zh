# URL、路由与区域

链接在视图中会正确渲染，但当用户点击时却无法按预期工作。如果你只生成 URL（本章后续会介绍具体方法），结果将是`null`，在视图中会显示为空字符串。你可以通过使用命名路由来对路由匹配进行一定程度的控制。详情请参阅本章后面的“从特定路由生成 URL”一节。

## 第 11 章 ■ URL、路由与区域

第一个满足这些条件的`Route`对象将生成非空 URL，并终止 URL 生成过程。选定的参数值将替换每个段参数，并省略末尾的默认值序列。如果你提供了任何与段参数或默认参数不对应的显式参数，该方法会将其作为一组查询字符串名称/值对附加到 URL 末尾。

### 单元测试：测试出站 URL

测试出站 URL 生成最简单的方法是使用静态的`UrlHelper.GenerateUrl`方法，该方法包含各种参数，可用于控制路由生成的不同方式——例如，通过指定路由名称、控制器、操作、段值等。以下是一个测试方法，用于验证针对清单 11-29 中定义的路由生成的 URL：

```
[TestMethod]
public void TestOutgoingRoutes() {
    // 准备
    RouteCollection routes = new RouteCollection();
    MvcApplication.RegisterRoutes(routes);
    RequestContext context = new RequestContext(CreateHttpContext(), new RouteData());

    // 执行 - 生成 URL
    string result = UrlHelper.GenerateUrl(null, "Index", "Home", null, routes, context, true);

    // 断言
    Assert.AreEqual("/", result);
}
```

我们生成的是 URL 而非链接，这样就不需要测试周围的 HTML。

`UrlHelper.GenerateUrl`方法需要一个`RequestContext`对象，我们使用`CreateHttpContext`测试辅助方法中的模拟`HttpContextBase`对象来创建它。有关`CreateHttpContext`的完整源代码，请参阅本章前面介绍的用于测试入站 URL 的单元测试。

### 定位其他控制器

`ActionLink`方法的默认版本假定你要定位到导致视图被渲染的同一控制器中的操作方法。要创建指向不同控制器的出站 URL，可以使用另一个允许指定控制器名称的重载，如清单 11-32 所示。

#### 第 11 章 ■ URL、路由与区域

*清单 11-32. 使用 ActionLink 辅助方法定位不同控制器*

```
@Html.ActionLink("关于此应用程序", "About", "MyController")
```

渲染视图时，你将看到生成以下 HTML：

```
<a href="/MyController/About">关于此应用程序</a>
```

**注意** 路由系统在生成出站 URL 时，对应用程序的了解程度与处理入站请求时相同。这意味着你为操作方法和控制器提供的值不会经过验证，必须注意不要指定不存在的目标。

### 传递额外值

你可以使用匿名类型为段变量传递值，其属性代表各个段。清单 11-33 提供了一个示例。

*清单 11-33. 为段变量提供值*

```
@Html.ActionLink("关于此应用程序", "About", new { id = "MyID" })
```

在此示例中，我们为名为`id`的段变量提供了一个值。如果我们的应用程序使用清单 11-30 中所示的路由，则渲染视图时会得到以下 HTML：

```
<a href="/Home/About/MyID">关于此应用程序</a>
```

请注意，我们提供的值已作为 URL 段添加，以匹配应用程序路由的 URL 模式。

### 理解段变量重用

在描述出站 URL 的路由匹配方式时，我们提到，当尝试为路由 URL 模式中的每个段变量查找值时，路由系统会查看当前请求中的值。这种行为让许多程序员感到困惑，并可能导致长时间的调试。

假设我们的应用程序只有一条路由，如下所示：

```
routes.MapRoute("MyRoute", "{controller}/{action}/{color}/{page}");
```

现在假设用户当前位于 URL `/Catalog/List/Purple/123`，我们渲染一个链接如下：

```
@Html.ActionLink("点击我", "List", "Catalog", new {page=789}, null)
```

你可能认为路由系统无法匹配该路由，因为我们没有为`color`段变量提供值，并且也没有定义默认值。然而，你错了。路由系统*会*匹配我们定义的路由。它将生成以下 HTML：

```
<a href="/Catalog/List/Purple/789">点击我</a>
```

路由系统非常渴望匹配路由，以至于它会重用来自入站 URL 的段变量值。在这种情况下，由于我们假设用户起始的 URL，`color`变量最终得到了值`Purple`。

这*不是*最后的手段。路由系统会在其常规路由评估过程中应用此技术，即使后续存在无需重用当前请求值即可匹配的路由。路由系统只会重用那些在 URL 模式中出现在提供给`Html.ActionLink`方法的任何参数之前的段变量的值。

假设我们尝试创建这样一个链接：

```
@Html.ActionLink("点击我", "List", "Catalog", new {color="Aqua"}, null)
```

我们为`color`提供了值，但没有为`page`提供值。但`color`在 URL 模式中出现在`page`之前，因此路由系统*不会*重用来自入站 URL 的值，并且该路由将无法匹配。

处理此行为的最佳方法是防止其发生。我们强烈建议你不要依赖此行为，而是为 URL 模式中的所有段变量提供值。

依赖此行为不仅会使你的代码更难阅读，而且你最终会假设用户发出请求的顺序，这在应用程序进入维护阶段时最终会给你带来麻烦。

当我们为与段变量不对应的属性提供值时，这些值会作为查询字符串附加到出站 URL。例如，考虑以下对`ActionLink`辅助方法的调用：

```
@Html.ActionLink("关于此应用程序", "About",
    new { id = "MyID", myVariable = "MyValue" })
```

它生成以下 HTML：

```
<a href="/Home/About/MyID?myVariable=MyValue">关于此应用程序</a>
```

如果我们为某个变量提供的值恰好与路由中指定的默认值匹配，则路由系统会从出站 URL 中省略该变量。例如，考虑以下对`ActionLink`方法的调用：

```
@Html.ActionLink("关于此应用程序", "Index", "Home")
```

我们作为参数传递给操作方法和控制器的值与清单 11-27 所示路由的默认值匹配。此调用生成的 HTML 如下：

```
<a href="/">关于此应用程序</a>
```

路由系统会省略默认值，以生成段数最少的出站 URL，这样当链接被点击且 URL 再次入站时，该 URL 仍能匹配同一路由。

### 指定 HTML 属性

我们关注了`ActionLink`辅助方法生成的 URL，但请记住该方法生成的是完整的 HTML 锚点（`<a>`）元素。我们可以通过提供一个匿名类型来设置该元素的属性，该匿名类型的属性对应我们所需的属性。清单 11-34 提供了一个演示，为 HTML 元素设置了`id`属性和 CSS 类。

*清单 11-34. 生成带属性的锚点元素*

```
@Html.ActionLink("About this application", "Index", "Home", null, new {id = "myAnchorID", @class = "myCSSClass"})
```

我们创建了一个具有`id`和`class`属性的新匿名类型，并将其作为参数传递给`ActionLink`方法。我们为额外的分段变量值传递了`null`，表示没有需要提供的值。

■ **提示** 注意我们在`class`属性前添加了`@`字符。这是 C#语言的一个特性，允许我们将保留关键字用作类成员的名称。

当此`ActionLink`调用被渲染时，会生成以下 HTML：

```
<a class="myCSSClass" href="/" id="myAnchorID">About this application</a>
```

### 在链接中生成完全限定的 URL

到目前为止，我们生成的所有链接都包含相对 URL，但我们也可以使用`ActionLink`辅助方法生成完全限定的 URL，如清单 11-35 所示。

*清单 11-35. 生成完全限定的 URL*

# 生成 URL 和链接

## `Html.ActionLink` 辅助方法

```csharp
@Html.ActionLink("About this application", "Index", "Home",
"https", "myserver.mydomain.com", " myFragmentName",
new { id = "MyId"},
new { id = "myAnchorID", @class = "myCSSClass"})
```

这是参数最多的`ActionLink`重载，它允许我们提供协议（本例中为`https`）、目标服务器名称（`myserver.mydomain.com`）和 URL 片段（`myFragmentName`）的值，以及之前看到的所有其他选项。当在视图中渲染时，该清单中的调用会生成以下 HTML：

```html
<a class="myCSSClass" href="https://myserver.mydomain.com/Home/Index/MyId#myFragmentName" id="myAnchorID">About this application</a>
```

我们建议尽可能使用相对 URL。完全限定的 URL 会创建对应用程序基础设施呈现给用户的方式的依赖。我们见过许多大型应用程序依赖绝对 URL，而这些 URL 因网络基础设施或域名策略的不协调变更而失效，这些变更往往超出程序员的控制范围。

## 生成 URL（而非链接）

`Html.ActionLink`辅助方法生成完整的 HTML `<a>`元素，这通常正是我们所需要的。然而，有时我们只需要一个 URL，这可能是因为我们想显示 URL、手动构建链接的 HTML、显示 URL 的值，或者将 URL 作为数据元素包含在正在渲染的 HTML 页面中。

在这种情况下，我们可以使用`Url.Action`方法仅生成 URL，而不生成周围的 HTML，如清单 11-36 所示。

清单 11-36. 生成不带周围 HTML 的 URL

```csharp
...
My URL is: @Url.Action("Index", "Home", new { id = "MyId" })
...
```

`Url.Action`方法的工作方式与`Html.ActionLink`方法相同，区别在于它只生成 URL。这两个方法的重载版本及其接受的参数是相同的，并且你可以使用`Url.Action`完成我们在前面章节中用`Html.ActionLink`演示的所有操作。清单 11-36 在视图中渲染时会生成以下内容：`My URL is: /Home/Index/MyId`

## 从路由数据生成链接和 URL

如前所述，路由系统在处理 URL 时，不会为`controller`和`action`分段变量赋予任何特殊含义。这种含义是由 MVC 框架赋予的，这使得路由系统能够更广泛地用于其他类型的 ASP.NET 应用程序。

有时候，将控制器（controller）和动作（action）视为普通变量，并通过提供一组名称/值对来生成链接或 URL 是很有用的。我们可以通过使用非 MVC 特定的辅助方法来实现这一点，如清单 11-37 所示。

清单 11-37. 使用匿名类型生成链接

```csharp
@Html.RouteLink("Routed Link", new { controller = "Home", action = "About", id="MyID"})
```

`RouteLink`方法没有用于表达控制器和动作值的参数。我们必须将它们作为匿名类型的属性包含在内。清单中的调用在视图中渲染时会生成以下 HTML：

```html
<a href="/Home/About/MyID">Routed Link</a>
```

我们可以使用`Url.RouteUrl`辅助方法仅生成 URL，如清单 11-38 所示。

清单 11-38. 使用匿名类型生成 URL

```csharp
@Url.RouteUrl(new { controller = "Home", action = "About", id = "MyID" })
```

这些方法很少需要用到，因为我们通常知道并希望显式指定控制器和动作值。但了解这些方法的存在是好的，并且当您需要它们时，无论多么不频繁，它们都能让事情变得简单得多。

## 在动作方法中生成出站 URL

大多数情况下，我们希望在视图中生成出站 URL，但有时我们也需要在动作方法内部执行类似操作。如果我们只需要生成一个 URL，可以使用与视图中相同的辅助方法，如清单 11-39 所示。

清单 11-39. 在动作方法中生成出站 URL

```csharp
public ViewResult MyActionMethod() {
    string myActionUrl = Url.Action("Index", new { id = "MyID" });
    string myRouteUrl = Url.RouteUrl(new { controller = "Home", action = "Index" });
    // ... 对 URL 进行一些操作...
}
```

更常见的需求是将客户端浏览器重定向到另一个 URL。我们可以通过返回调用`RedirectToAction`方法的结果来实现，如清单 11-40 所示。

清单 11-40. 重定向到另一个动作

```csharp
public ActionResult MyActionMethod() {
    return RedirectToAction("Index");
}
```

`RedirectToAction`方法的结果是一个`RedirectToRouteResult`，它指示 MVC 框架向一个将调用指定动作的 URL 发出重定向指令。`RedirectToAction`方法有常见的重载版本，用于指定控制器和生成 URL 中段变量的值。

如果您想使用仅从对象属性生成的 URL 发送重定向，可以使用`RedirectToRoute`方法，如清单 11-41 所示。

清单 11-41. 重定向到从匿名类型属性生成的 URL

```csharp
public ActionResult MyOtherActionMethod() {
    return RedirectToRoute(new { controller = "Home", action = "Index", id = "MyID" });
}
```

此方法也返回一个`RedirectToRouteResult`对象，并且与调用`RedirectToAction`方法的效果完全相同。

## 从特定路由生成 URL

在本章中，我们为定义的每个路由都指定了一个名称。例如，当我们像这样定义路由时：

```csharp
routes.MapRoute("MyRoute", "{controller}/{action}");
routes.MapRoute("MyOtherRoute", "App/{action}", new { controller = "Home" });
```

我们创建的路由会被分配我们作为第一个参数传递给`MapRoute`方法的名称——在本例中，即`MyRoute`和`MyOtherRoute`。

为路由命名有两个原因：

- 作为路由用途的提醒

- 以便您可以选择一个特定的路由来生成出站 URL

我们已经对路由进行了排列，使得最不具体的路由出现在列表的最前面。这意味着如果我们使用`ActionLink`方法像这样生成一个链接：

```csharp
@Html.ActionLink("Click me", "About");
```

出站 URL 将始终使用`MyRoute`生成。

您可以通过使用`Html.RouteLink`方法来覆盖默认的路由匹配行为，该方法允许您指定要使用的路由，如下所示：

```csharp
@Html.RouteLink("Click me", "MyOtherRoute", new { action = "About" });
```