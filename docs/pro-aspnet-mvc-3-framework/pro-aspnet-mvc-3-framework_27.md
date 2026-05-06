# 第 12 章 ■ 控制器与操作

### `HttpNotFoundResult`

返回 HTTP 404 – 未找到错误

`HttpNotFound`

### `HttpStatusCodeResult`

返回指定的 HTTP 状态码

无

### `EmptyResult`

不执行任何操作

无

在接下来的章节中，我们将展示如何使用这些结果，以及如何创建和使用自定义操作结果。

---

### 通过渲染视图返回 HTML

操作方法最常见的响应类型是生成 HTML 并将其发送到浏览器。在使用操作结果系统时，您可以通过创建`ViewResult`类的实例来实现这一点，该实例指定要渲染的视图以生成 HTML，如清单 12-12 所示。

*清单 12-12. 使用`ViewResult`指定要渲染的视图*

```csharp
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

> **注意** 请注意返回类型是`ViewResult`。如果我们指定了更通用的`ActionResult`类型，该方法同样可以编译并正常工作。实际上，一些 MVC 程序员会将每个操作方法的返回类型定义为`ActionResult`，即使他们知道该方法始终会返回更具体的类型。我们更倾向于返回方法实际会返回的最具体类型，这是一种通用的面向对象约定。在后续示例中，我们特别坚持这一做法，以明确说明如何使用每种结果类型。

您通过`View`方法的参数指定要渲染的视图。在此示例中，我们指定了`Homepage`视图。

> **注意** 我们也可以显式创建`ViewResult`对象（例如使用`return new ViewResult { ViewName = "Homepage" };`）。这是一种完全可以接受的方法，但我们更倾向于使用`Controller`类中定义的便捷辅助方法。

当 MVC 框架调用`ViewResult`对象的`ExecuteResult`方法时，将开始搜索您指定的视图。如果项目中使用了区域（Areas），框架将按以下位置进行查找：

- `/Areas/<AreaName>/Views/<ControllerName>/<ViewName>.aspx`
- `/Areas/<AreaName>/Views/<ControllerName>/<ViewName>.ascx`
- `/Areas/<AreaName>/Views/Shared/<ViewName>.aspx`
- `/Areas/<AreaName>/Views/Shared/<ViewName>.ascx`
- `/Areas/<AreaName>/Views/<ControllerName>/<ViewName>.cshtml`
- `/Areas/<AreaName>/Views/<ControllerName>/<ViewName>.vbhtml`
- `/Areas/<AreaName>/Views/Shared/<ViewName>.cshtml`
- `/Areas/<AreaName>/Views/Shared/<ViewName>.vbhtml`

从列表中可以看出，框架会查找为传统 ASPX 视图引擎（`.aspx`和`.ascx`文件扩展名）创建的视图，即使我们在创建项目时指定了 Razor。框架还会查找 C# 和 Visual Basic .NET 的 Razor 模板（`.cshtml`文件是 C# 版本，`.vbhtml`是 Visual Basic 版本；这些文件中的 Razor 语法相同，但代码片段使用不同的语言）。MVC 框架会依次检查这些文件是否存在。一旦找到匹配项，就会使用该视图来渲染操作方法的结果。

如果您没有使用区域，或者使用了区域但未找到上述列表中的任何文件，框架将继续搜索，使用以下位置：

- `/Views/<ControllerName>/<ViewName>.aspx`
- `/Views/<ControllerName>/<ViewName>.ascx`
- `/Views/Shared/<ViewName>.aspx`
- `/Views/Shared/<ViewName>.ascx`
- `/Views/<ControllerName>/<ViewName>.cshtml`
- `/Views/<ControllerName>/<ViewName>.vbhtml`
- `/Views/Shared/<ViewName>.cshtml`



• `/Views/Shared/*<ViewName>*.vbhtml`

与之前一样，一旦 MVC 框架测试某个位置并找到文件，搜索就会停止，并使用找到的视图来生成发送给客户端的响应。

## 第 12 章 ■ 控制器与操作

在清单 12-12 中，我们没有使用区域，因此框架首先查找的位置是 `/Views/Example/Index.aspx`。请注意，类名中的 `Controller` 部分被省略了，因此在 `ExampleController` 中创建 `ViewResult` 会导致搜索名为 `Example` 的目录。

### 单元测试：渲染视图

要测试操作方法所渲染的视图，你可以检查它返回的 `ViewResult` 对象。这虽然不完全等同于检查最终生成的 HTML——毕竟你没有跟踪整个过程——但只要你对 MVC 框架视图系统能正常工作有合理信心，这就足够接近了。

需要测试的第一种情况是操作方法选择特定视图时，如下所示：

```
public ViewResult Index() {
    return View("Homepage");
}
```

你可以通过读取 `ViewResult` 对象的 `ViewName` 属性来确定选择了哪个视图，如以下测试方法所示：

```
[TestMethod]
public void ViewSelectionTest() {
    // 准备 - 创建控制器
    ExampleController target = new ExampleController();
    // 操作 - 调用操作方法
    ActionResult result = target.Index();
    // 断言 - 检查结果
    Assert.AreEqual("Homepage", result.ViewName);
}
```

当测试选择默认视图的操作方法时，会出现一种细微的变化，如下所示：

```
public ViewResult Index() {
    return View();
}
```

在这种情况下，你需要接受视图名称的空字符串（`""`），如下所示：

```
Assert.AreEqual("", result.ViewName);
```

## 第 12 章 ■ 控制器与操作

MVC 框架搜索视图的目录顺序是约定优于配置的另一个例子。你无需向框架注册视图文件，只需将它们放在一组已知位置中的某一个，框架就能找到它们。

> **提示** 定位视图的命名约定是可定制的。我们将在第 15 章展示如何操作。

我们可以通过省略调用 `View` 方法时想要渲染的视图名称，将约定进一步推进，如清单 12-13 所示。

*清单 12-13. 创建 ViewResult 而不指定视图*

```
using System.Web.Mvc;

namespace ControllersAndActions.Controllers {
    public class ExampleController : Controller {
        public ViewResult Index() {
            return View();
        }
    }
}
```

当我们这样做时，MVC 框架会假定我们想要渲染一个与操作方法同名的视图。这意味着清单 12-13 中对 `View` 方法的调用会开始搜索名为 `Index` 的视图。

> **注意** 其效果是搜索与操作方法同名的视图，但视图名称实际上是由 `RouteData.Values["action"]` 值决定的，你在清单 12-7 中见过这个值，并在第 11 章中作为路由系统的一部分进行了解释。

`View` 方法有多个重载版本。它们对应于设置所创建的 `ViewResult` 对象的不同属性。例如，你可以通过显式命名替代布局来覆盖视图使用的布局，如下所示：

## 第 12 章 ■ 控制器与操作

```
public ViewResult Index() {
    return View("Index", "_AlternateLayoutPage");
}
```

### 通过路径指定视图

命名约定方法既方便又简单，但它确实限制了你可以渲染的视图。如果你想渲染特定视图，可以通过提供显式路径并跳过搜索阶段来实现。以下是一个示例：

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

当你像这样指定视图时，路径必须以 `/` 或 `~/` 开头，并包含文件扩展名（例如，包含 C# 代码的 Razor 视图使用 `.cshtml`）。



如果你发现自己正在使用这个功能，我们建议你暂停片刻，问问自己究竟想实现什么目标。如果你试图渲染一个属于其他控制器的视图，那么更好的做法是将用户重定向到该控制器中的操作方法（本章稍后的“重定向到操作方法”一节中有一个示例）。如果你试图绕过命名方案，因为它不符合你组织项目的方式，那么请参阅第 15 章，其中解释了如何实现自定义搜索顺序。

### 将数据从操作方法传递到视图

我们经常需要将数据从操作方法传递到视图。MVC 框架提供了多种不同的方式来实现这一点，我们将在以下各节中介绍。在这些章节中，我们会简要涉及视图的主题，并在第 15 章中深入探讨。在本章中，我们只讨论足以演示相关控制器功能所需的视图功能。

### 提供视图模型对象

你可以通过将对象作为参数传递给`View`方法来将其发送到视图，如清单 12-14 所示。

*清单 12-14. 指定视图模型对象*

```
public ViewResult Index() {
    DateTime date = DateTime.Now;
    return View(date);
}
```

我们传递了一个`DateTime`对象作为视图模型。在视图中，我们可以使用 Razor 的`Model`关键字访问该对象，如清单 12-15 所示。

*清单 12-15. 在 Razor 视图中访问视图模型*

```
@{
    ViewBag.Title = "Index";
}

<h2>Index</h2>
The day is: @(((DateTime)Model).DayOfWeek)
```

清单 12-15 中显示的视图被称为*无类型*或*弱类型*视图。该视图对视图模型对象一无所知，并将其视为`object`的实例。要获取`DayOfWeek`属性的值，我们需要将对象强制转换为`DateTime`实例。这种方法可行，但会导致视图变得混乱。我们可以通过创建强类型视图来改善这一点，即在视图中告知视图模型对象的类型，如清单 12-16 所示。

*清单 12-16. 强类型视图*

```
@model DateTime
@{
    ViewBag.Title = "Index";
}

<h2>Index</h2>
The day is: @Model.DayOfWeek
```

我们使用 Razor 的`model`关键字指定视图模型类型。请注意，在指定模型类型时使用小写`m`，而在读取值时使用大写`M`。这不仅有助于整理视图，而且 Visual Studio 还支持强类型视图的 IntelliSense，如图 12-3 所示。

![图 12-3](img/index-401_1.png)

*图 12-3. 强类型视图的 IntelliSense 支持*

**单元测试：视图模型对象**

你可以通过`ViewResult.ViewData.Model`属性访问从操作方法传递到视图的视图模型对象。以下是一个简单的操作方法：

```
public ViewResult Index() {
    return View((object)"Hello, World");
}
```

此操作方法将一个字符串作为视图模型对象传递。我们将其强制转换为`object`，以便编译器不会认为我们想要使用指定视图名称的`View`重载。我们可以通过`ViewData.Model`属性访问视图模型对象，如下面的测试方法所示：

```
[TestMethod]
public void ViewSelectionTest() {
    // 安排 - 创建控制器
    ExampleController target = new ExampleController();

    // 操作 - 调用操作方法
    ActionResult result = target.Index();

    // 断言 - 检查结果
    Assert.AreEqual("Hello, World", result.ViewData.Model);
}
```

### 使用 ViewBag 传递数据

我们在第 3 章中介绍了 ViewBag 功能。此功能允许你在动态对象上定义任意属性，并在视图中访问它们。该动态对象通过`Controller.ViewBag`属性进行访问，如清单 12-17 所示。

*清单 12-17. 使用 ViewBag 功能*

```
public ViewResult Index() {
    ViewBag.Message = "Hello";
    ViewBag.Date = DateTime.Now;
    return View();
}
```



在清单中，我们通过简单地为`Message`和`Date`属性赋值来定义它们。在此之前，这些属性并不存在，我们也没有做任何创建它们的准备。要在视图中读取数据，我们只需获取在操作方法中设置的相同属性，如清单 12-18 所示。

*清单 12-18. 从`ViewBag`读取数据*

```
@{
    ViewBag.Title = "Index";
}
<h2>Index</h2>
The day is: @ViewBag.Date.DayOfWeek
<p />
The message is: @ViewBag.Message
```

`ViewBag`相比使用视图模型对象的一个优势在于，它可以轻松地向视图发送多个对象。如果我们只能使用视图模型，那么为了获得与清单 12-17 和 12-18 相同的效果，就需要创建一个包含`string`和`DateTime`成员的新类型。

当使用动态对象时，你可以在视图中输入任何方法和属性调用的序列，例如：

```
The day is: @ViewBag.Date.DayOfWeek.Blah.Blah.Blah
```

Visual Studio 无法为任何动态对象（包括`ViewBag`）提供 IntelliSense 支持，像这样的错误直到视图被渲染时才会暴露出来。

第 12 章 ■ 控制器和动作

■ **提示** 我们喜欢`ViewBag`的灵活性，但我们倾向于使用强类型视图。这并不妨碍我们在同一个视图中同时使用视图模型和`ViewBag`功能。两者可以协同工作，互不干扰。

**单元测试：`ViewBag`**

你可以通过`ViewResult.ViewBag`属性读取`ViewBag`中的值。以下测试方法针对清单 12-17 中的操作方法：

```
[TestMethod]
public void ViewSelectionTest() {
    // Arrange - create the controller
    ExampleController target = new ExampleController();
    // Act - call the action method
    ActionResult result = target.Index();
    // Assert - check the result
    Assert.AreEqual("Hello", result.ViewBag.Message);
}
```

**使用视图数据传递数据**

`ViewBag`功能是在 MVC 3 版本中引入的。在此之前，使用视图模型对象的主要替代方案是视图数据。`View Data`功能与`ViewBag`功能类似，但它是通过`ViewDataDictionary`类而非动态对象实现的。`ViewDataDictionary`类类似于一个常规的键/值集合，并通过`Controller`类的`ViewData`属性进行访问，如清单 12-19 所示。

*清单 12-19. 在`ViewData`类中设置数据*

```
public ViewResult Index() {
    ViewData["Message"] = "Hello";
    ViewData["Date"] = DateTime.Now;
    return View();
}
```

在视图中读取这些值的方式与读取任何键/值集合相同，如清单 12-20 所示。

第 12 章 ■ 控制器和动作

*清单 12-20. 在视图中读取视图数据*

```
@{
    ViewBag.Title = "Index";
}
<h2>Index</h2>
The day is: @(((DateTime)ViewData["Date"]).DayOfWeek)
<p />
The message is: @ViewData["Message"]
```

可以看到，我们必须对从视图数据中获取的对象进行强制类型转换，这与我们在无类型视图中所做的类似。

■ **注意** 既然`ViewBag`功能已经可用，我们对`View Data`功能的喜爱程度有所降低，但我们仍然尽可能倾向于使用强类型视图和视图模型。

**单元测试：`View Data`**

你可以通过从`ViewResult.ViewData`读取值来测试使用`View Data`功能的操作方法。以下测试针对清单 12-19 中的操作方法：

```
[TestMethod]
public void ViewSelectionTest() {
    // Arrange - create the controller
    ExampleController target = new ExampleController();
    // Act - call the action method
    ActionResult result = target.Index();
    // Assert - check the result
    Assert.AreEqual("Hello", result.ViewData["Message"]);
}
```

第 12 章 ■ 控制器和动作

**执行重定向**

操作方法的一个常见结果不是直接产生任何输出，而是将用户的浏览器重定向到另一个 URL。大多数情况下，这个 URL 是应用程序中另一个生成你想要用户看到的输出的操作方法。

**POST/重定向/GET 模式**

重定向最常用于处理 HTTP POST 请求的操作方法中。正如我们在前一章提到的，当你想要改变应用程序的状态时，会使用 POST 请求。如果在处理请求后直接返回 HTML，你可能会面临用户点击浏览器的刷新按钮并再次提交表单的风险，从而导致意外和不良的结果。

为了避免这个问题，你可以遵循称为 Post/Redirect/Get 的模式。在这种模式中，你接收一个 POST 请求，处理它，然后重定向浏览器，以便浏览器对另一个 URL 发起 GET 请求。GET 请求不应修改应用程序的状态，因此任何无意的重新提交都不会引起问题。

当你执行重定向时，会向浏览器发送以下两种 HTTP 代码之一：

- 发送 HTTP 代码 302，这是一个*临时*重定向。这是最常用的重定向类型，并且在 MVC 3 之前，这是 MVC 框架唯一内置支持的类型。在使用 Post/Redirect/Get 模式时，这是你想要发送的代码。
- 发送 HTTP 代码 301，表示永久重定向。这应谨慎使用，因为它指示 HTTP 代码的接收者不要再请求原始 URL，而应使用随重定向代码一起提供的新 URL。如果你不确定，请使用临时重定向；即发送代码 302。

**重定向到字面 URL**

重定向浏览器最基本的方法是调用`Redirect`方法，该方法返回`RedirectResult`类的一个实例，如清单 12-21 所示。

*清单 12-21. 重定向到字面 URL*

```
public RedirectResult Redirect() {
    return Redirect("/Example/Index");
}
```

第 12 章 ■ 控制器和动作

你想要重定向到的 URL 以字符串形式表示，并作为参数传递给`Redirect`方法。`Redirect`方法发送一个临时重定向。你可以使用`RedirectPermanent`方法发送永久重定向，如清单 12-22 所示。

*清单 12-22. 永久重定向到字面 URL*

```
public RedirectResult Redirect() {
    return RedirectPermanent("/Example/Index");
}
```

■ **提示** 如果你愿意，可以使用`Redirect`方法的重载版本，它接受一个`bool`参数来指定重定向是否为永久的。

**单元测试：字面重定向**

字面重定向很容易测试。你可以使用`RedirectResult`类的`Url`和`Permanent`属性来读取 URL 以及重定向是永久的还是临时的。以下是针对清单 12-21 中重定向的测试方法。

```
[TestMethod]
public void RedirectTest() {
    // Arrange - create the controller
    ExampleController target = new ExampleController();
    // Act - call the action method
    RedirectResult result = target.Redirect();
    // Assert - check the result
    Assert.IsFalse(result.Permanent);
    Assert.AreEqual("/Example/Index", result.Url);
}
```

**重定向到路由系统 URL**

如果你要将用户重定向到应用程序的不同部分，需要确保发送的 URL 在你的 URL 模式中是有效的，如前一章所述。使用字面 URL 进行重定向的问题在于，路由模式的任何更改都意味着你需要遍历代码并更新 URL。

作为替代，你可以使用路由系统通过`RedirectToRoute`方法生成有效的 URL，该方法创建`RedirectToRouteResult`的一个实例，如清单 12-23 所示。

第 12 章 ■ 控制器和动作

*清单 12-23. 重定向到路由系统 URL*

```
public RedirectToRouteResult Redirect() {
    return RedirectToRoute(new {
        controller = "Example",
        action = "Index",
        ID = "MyID"
    });
}
```



`RedirectToRoute`方法会发出临时重定向。对于永久重定向，请使用`RedirectToRoutePermanent`方法。这两个方法都接受一个匿名类型，其属性会被传递给路由系统以生成 URL。关于此过程的更多细节，请参阅第 11 章的“生成出站 URL”一节。

### 单元测试：路由重定向

以下是一个测试清单 12-23 中操作方法的示例：

```
[TestMethod]
public void RedirectValueTest() {
    // 准备 - 创建控制器
    ExampleController target = new ExampleController();
    // 操作 - 调用操作方法
    RedirectToRouteResult result = target.Redirect();
    // 断言 - 检查结果
    Assert.IsFalse(result.Permanent);
    Assert.AreEqual("Example", result.RouteValues["controller"]);
    Assert.AreEqual("Index", result.RouteValues["action"]);
    Assert.AreEqual("MyID", result.RouteValues["ID"]);
}
```

### 重定向到操作方法

你可以通过使用`RedirectToAction`方法更优雅地重定向到操作方法。这仅仅是`RedirectToRoute`方法的一个包装器，允许你指定操作方法和控制器的值，而无需创建匿名类型，如清单 12-24 所示。

**清单 12-24. 使用`RedirectToAction`方法进行重定向**

```
public RedirectToRouteResult Redirect() {
    return RedirectToAction("Index");
}
```

如果你只指定了一个操作方法，则默认引用当前控制器中的操作方法。如果你想重定向到另一个控制器，需要将名称作为参数提供，如下所示：

```
return RedirectToAction("Index", "MyController");
```

还有其他重载版本可用于为 URL 生成提供额外值。这些值通过匿名类型表示，这虽然在一定程度上削弱了便捷方法的目的，但仍能使代码更易读。

> **注意**：你为操作方法和控制器提供的值在传递给路由系统之前不会被验证。你需要确保指定的目标确实存在。

`RedirectToAction`方法执行临时重定向。对于永久重定向，请使用`RedirectToActionPermanent`方法。

### 在重定向过程中保留数据

重定向会导致浏览器提交一个全新的 HTTP 请求，这意味着你无法访问原始请求的详细信息。如果你想将数据从一个请求传递到下一个请求，可以使用`TempData`功能。

`TempData`与会话数据类似，不同之处在于`TempData`值在读取时会被标记为删除，并在请求处理完毕后被移除。这对于希望在重定向过程中持久化的短期数据来说是一种理想的安排。以下是一个使用`RedirectToAction`方法的操作方法中的简单示例：

```
public RedirectToRouteResult Redirect() {
    TempData["Message"] = "Hello";
    TempData["Date"] = DateTime.Now;
    return RedirectToAction("Index");
}
```

当此方法处理请求时，它会在`TempData`集合中设置值，然后将用户的浏览器重定向到同一控制器中的`Index`操作方法。你可以在目标操作方法中读取`TempData`值，然后将其传递给视图，如下所示：

```
public ViewResult Index() {
    ViewBag.Message = TempData["Message"];
    ViewBag.Date = TempData["Date"];
    return View();
}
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

在视图中读取值意味着你无需在操作方法中使用`ViewBag`或`ViewData`功能。但是，你必须将`TempData`结果转换为适当的类型。

你可以通过使用`Peek`方法从`TempData`中获取值而不标记为删除，如下所示：`DateTime time = (DateTime)TempData.Peek("Date");`



