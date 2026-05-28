# 二十八、使用控制器方法

在这一章中，你将把注意力转向动作方法——控制器的关键部分，它允许我们响应请求。我将向您展示如何最大限度地利用动作方法，从动作方法可以返回的不同类型的对象以及它们对 MVC 框架的影响开始。我还将向您展示如何将数据从动作方法传递到视图，如何消除同名动作方法的歧义，以及如何处理动作方法中出现的未处理异常。

### 准备项目

我们将建立在前一章的示例项目上，重点放在`Competition`控制器及其动作上。为了让我们有一个干净的石板来工作，重置`CompetitionController.cs`文件的内容，使它们匹配`清单 28-1`。

**清单 28-1。**competition controller . cs 文件的内容

```csharp
using System.Web.Mvc;

using EventRegistration.Models.Domain;

using EventRegistration.Models.Domain.Repository;

namespace EventRegistration.Controllers {

    public class CompetitionController : Controller {

        private IRepository repository;

        public CompetitionController(IRepository repo) {

            repository = repo;

        }

        public ActionResult Index() {

            return View(repository.Competitions);

        }

    }

}
```

我已经为`Index`动作方法创建了一个视图，如`清单 28-2`所示。这个视图简单地列举了视图模型对象来创建一个表，使用了 Razor 标签和您在前面章节中看到的技术。

**清单 28-2。**Views/Competition/index . cshtml 查看

```razor
@model IEnumerable<EventRegistration.Models.Domain.Competition>

@{

    ViewBag.Title = "Index";

}

<h3>Competitions</h3>

<table>

    <tr>

        <th>Name</th><th>Location</th><th>Date</th><th>Type</th><th>Registrations</th>

    </tr>

    @foreach (Competition comp in Model) {

        <tr>

            <td>@comp.Name</td>

            <td>@comp.Location</td>

            <td>@comp.Date.ToShortDateString()</td>

            <td>@comp.EventType</td>

            <td>@comp.Registrations.Count()</td>

        </tr>

    }

</table>
```

在前一章中，我们为应用添加了一个限制，它将阻止我们使用`Competition`控制器。重置`Global.asax`中`RegisterRoutes`方法的内容，使其与`清单 28-3`中的相匹配。

**清单 28-3。**重置应用的路由

```csharp
public static void RegisterRoutes(RouteCollection routes) {

    routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

    routes.MapRoute(

        "Default",

        "{controller}/{action}/{id}",

        new { controller = "Registration", action = "Index", id = UrlParameter.Optional }

    );   

}
```

如果我们启动应用并导航到`/Competition`（因为`Index`是应用路由的动作变量的默认值），我们会看到竞赛显示的细节，如图`28-1`中的所示。

![images](img/2801.jpg)

**图 28-1。**调用索引动作方法的渲染输出

如图所示，我在默认布局中定义了一些基本的 CSS，如`清单 28-4`所示。

**清单 28-4。**添加到 _Layout.cshtml 文件的 CSS

```html
…

<head>

    <title>@ViewBag.Title</title>

    <link href="@Url.Content("~/Content/Site.css")" rel="stylesheet" type="text/css" />

    <script src="@Url.Content("~/Scripts/jquery-1.5.1.min.js")"

        type="text/javascript"></script>

    <style type="text/css">

        table {border:thin solid black}

        th {background-color:Gray; color:White; padding: 5px; text-align:left}

        td {padding: 5px}

    </style>

</head>

…
```

有了这些变化，我们就可以更深入地研究控制器和动作方法了。

### 了解行动方法的结果

行动方法最重要的一个方面是它的*结果*。这指示 MVC 框架在处理请求时采取下一步。最简单的指令是什么都不做，我们可以通过定义一个没有返回值的动作方法来表达，使用 C# `void`关键字，如`清单 28-5`所示。

**清单 28-5。**定义没有定义下一步的行动方法

```csharp
using System.Linq;

using System.Web.Mvc;

using EventRegistration.Models.Domain;

using EventRegistration.Models.Domain.Repository;

namespace EventRegistration.Controllers {

    public class CompetitionController : Controller {

        private IRepository repository;

        public CompetitionController(IRepository repo) {

            repository = repo;

        }

        public ActionResult Index() {

            return View(repository.Competitions);

        }

        public void NoFurtherAction() {

            foreach (Competition comp in repository.Competitions.ToArray()) {

                comp.Date = comp.Date.AddMonths(1);

                repository.SaveCompetition(comp);

            }

        }

    }

}
```

这个我称之为`NoFurtherAction`的行动方法并没有定义下一步。但是，它会执行一个操作。为了让我们看到它已经被调用，我已经设置了 action 方法，这样它就向数据库中每个`Competition`记录的`Date`属性添加一个月。

![img](img/square.jpg) **注意** 注意，我通过在存储库的`Competitions`属性上调用`ToArray`来强制对实体查询的 LINQ 求值。这是我在第 25 章中描述的迭代问题的变体。因为我在`foreach`循环中调用了`SaveCompetition`方法，所以我试图在从服务器读取数据之前修改数据，这导致了一个异常。为了避免这个问题，我调用了`ToArray`方法，该方法强制将数据读入内存，并允许我根据自己的意愿进行更改。另一种方法是将调用推到`foreach`循环之外的`SaveCompetition`。调用此方法会导致实体框架保存所有更改。这就是我前面描述的关于关注点分离的那种妥协。我宁愿存储库的实现细节不要泄漏到控制器中(不管它可能是多么模糊和间接)，但是这很难实现。

如果我们启动应用并导航到`/Competition/NoFurtherAction` URL，那么我们将会看到……嗯，什么也没有。ASP.NET 服务器向浏览器发送一个 HTTP 200 (OK)代码并关闭连接。我们看到一个空的浏览器窗口。如果我们然后导航到`/Competition/Index`，我们可以看到对数据的影响，如图 28-2 中的所示。

![img](img/2802.jpg)

**图 28-2。无进一步行动方法的效果**

![img](img/square.jpg) **注意** `NoFurtherAction`方法打破了 web 应用的一个常见模式，即 HTTP `GET`请求应该是*安全的*，这样它们可以一遍又一遍地重复，而不会导致应用状态出现问题。通常，这意味着`GET`请求应该只读取数据。这是一个重要的约定，因为搜索引擎或加速缓存可以通过跟踪 HTML 中的所有`GET`链接来索引您的站点，并导致许多问题(如果这看起来不太可能，那么查看 Google 加速器产品的历史；这正是事情的经过)。相反，变化应该只作为`POST`请求的结果而发生。为了一个简单的例子，我打破了这个惯例——做我所说的，而不是我所做的。

## 从动作方法返回字符串

无指令的下一步非常简单，我们可以通过创建一个返回字符串的动作方法来完成，如清单 28-6 所示。

**清单 28-6。从动作方法返回一个字符串**

```
using System;
using System.Linq;
using System.Web.Mvc;
using EventRegistration.Models.Domain;
using EventRegistration.Models.Domain.Repository;

namespace EventRegistration.Controllers {
    public class CompetitionController : Controller {
        private IRepository repository;
        public CompetitionController(IRepository repo) {
            repository = repo;
        }
        public ActionResult Index() {
            return View(repository.Competitions);
        }
        public void NoFurtherAction() {
            foreach (Competition comp in repository.Competitions.ToArray()) {
                comp.Date = comp.Date.AddMonths(1);
                repository.SaveCompetition(comp);
            }
        }
        public string Time() {
            return string.Format("The time is: {0}", DateTime.Now.ToShortTimeString());
        }
    }
}
```

从一个动作方法返回一个`string`告诉 MVC 框架它的下一步是将那个字符串发送到浏览器。它不需要在任何 HTML 中包装字符串。它只是将字符串添加到响应中。大多数浏览器只会显示字符串，如图 28-3 所示。

![img](img/2803.jpg)

**图 28-3。从动作方法返回一个字符串**

## 了解行动结果

导致没有进一步步骤或返回简单字符串的操作是好的，但不是很有用。为了获得动作方法的真正能力和灵活性，我们需要返回`ActionResult`对象，这正是我在本章开始时添加到控制器中的`Index`方法所做的:

```
public ActionResult Index() {
    return View(repository.Competitions);
}
```

有一系列的`ActionResult`子类，返回每一类给 MVC 框架一个不同的指令。我在`Index`方法中使用的`View`方法告诉 MVC 框架呈现一个视图。在这种情况下，默认视图与动作方法相关联，使用`repository.Competitions`属性的值作为视图模型数据。

`View`方法返回一个`ViewResult`对象，这个对象是从`ActionResult`中派生出来的。如果我们愿意，我们可以像这样重写`Index`方法:

```
public ViewResult Index() {
    return View(repository.Competitions);
}
```

并得到同样的效果。

![img](img/square.jpg) **注意** 注意，我们不负责自己执行下一步。我们不需要找到视图，呈现它，并将结果作为响应发送给客户机。我们只是告诉 MVC 框架要做什么。这是 MVC 框架中组件之间区别的另一个例子。

在接下来的部分中，我将向您展示最常用的`ActionResult`子类和创建它们的方法，并解释它们的功能。

![img](img/square.jpg) **注意** 我们也可以从一个动作方法返回 JSON 数据来创建一个 web 服务。我会在第 30 章中解释如何做到这一点。

### 渲染视图

大多数操作方法都会导致呈现视图。这就是我们生成 HTML 的方式。如前所述，我们使用`View`方法来渲染视图，但是这个方法有几个重载，允许我们指定视图模型对象并选择渲染哪个视图。`View`方法最简单的重载没有定义参数，就像这样:

```
public ViewResult Index() {
    return View();
}
```

这告诉 MVC 框架使用与动作方法相同的名称(在我们的例子中是`Index`)来呈现视图，并且不指定任何视图模型对象。我们可以通过将视图名称作为字符串传递来指定特定的视图，如下所示:

```
public ViewResult Index() {
    return View("MyView");
}
```

有些重载允许我们指定视图模型对象，可以指定视图，也可以不指定视图。下面是我们如何提供视图数据并使用默认视图:

```
public ViewResult Index() {
    return View(MyDataObject);
}
```

下面是我们如何提供视图数据并选择特定模板:

```
public ViewResult Index() {
    return View("MyView", MyDataObject);
}
```

![img](img/square.jpg) **提示** 当您想要使用默认视图并且您的视图模型是`string`时，经常会出现混乱。您调用`View(MyModelString)`，MVC 框架抛出一个异常，报告它找不到视图。发生这种情况是因为我们无意中使用了错误的重载，视图模型`string`的值被作为所需的视图名。解决这个问题最简单的方法是将您的视图模型投射到一个`object`、`View((object)MyModelString)`。

最后，我们可以指定视图应该使用的布局，覆盖在视图或`_ViewStart.cshtml`文件中分配的`Layout`属性的值(关于布局的细节，参见第 25 章)。下面是有和没有视图数据的方法调用:

```
return View("MyView", "MyLayout", MyDataObject);    // with view data
return View("MyView", "MyLayout");    // without view data
```

![images](img/square.jpg) **注意** 你也可以渲染局部视图，我在`第 25 章`中描述过。呈现局部视图通常是作为子动作的一部分来完成的，我将在本章稍后描述。

## 执行重定向

重定向通常遵循一种叫做 post/redirect/get 的模式。当我们从一个 `POST` 请求返回数据时，我们冒着用户重新加载页面并重新提交表单的风险。这可能不是用户想要做的，并且会导致他们执行的最后一个操作的意外重复。为了解决这个问题，我们可以重定向用户的浏览器，让它发出一个 `GET` 请求。然后，用户可以重新加载页面，而无需向应用提交数据。

我们可以在两种重定向之间进行选择。第一个是临时重定向并将 HTTP 代码 `302` 发送到浏览器。这是我们在遵循 post/redirect/get 模式时以及在大多数其他情况下使用的。另一种选择是永久重定向，应该谨慎使用。它通过发送 HTTP 代码 `301` 告诉重定向的接收者不要再次请求原始 URL。几乎在所有情况下，临时重定向都更安全、更合适。我们可以用两种不同的方式重定向。

### 重定向到另一个操作方法

`RedirectToAction` 方法让我们执行重定向到同一个控制器中的另一个动作，并返回一个 `RedirectToRoute` 结果。`清单 28-7` 显示了一个使用这个方法执行重定向的动作方法。

**清单 28-7。在同一个控制器中执行重定向到另一个动作**

```csharp
using System.Web.Mvc;
using EventRegistration.Models.Domain.Repository;

namespace EventRegistration.Controllers {
    public class CompetitionController : Controller {
        private IRepository repository;

        public CompetitionController(IRepository repo) {
            repository = repo;
        }

        … other action methods omitted…

        public RedirectToRouteResult Redirect() {
            return RedirectToAction("Index");
        }
    }
}
```

如果我们只提供一个字符串参数，我们假设将用户重定向到当前控制器中的一个动作，所以如果我们导航到 `/CompetitionController/Redirect`，我们的浏览器将被重定向到 `CompetitionController` 类中的 `Index` 方法。如果我们希望将用户重定向到不同控制器中的操作方法，那么我们可以使用带两个字符串参数的方法重载，如下所示:

```csharp
return RedirectToAction("MyAction", "MyOtherController");
```

`RedirectToActionPermanent` 方法有两个相同的重载版本，并进行永久重定向。

### 重定向到文字 URL

我们可以通过使用 `Redirect` 方法并将目标 URL 作为 `string` 传入，将用户重定向到一个特定的 URL。`清单 28-8` 包含了一个演示。

**清单 28-8。重定向到文字网址**

```csharp
using System.Web.Mvc;
using EventRegistration.Models.Domain.Repository;

namespace EventRegistration.Controllers {
    public class CompetitionController : Controller {
        private IRepository repository;

        public CompetitionController(IRepository repo) {
            repository = repo;
        }

        … other action methods omitted…

        public RedirectToRouteResult Redirect() {
            return RedirectToAction("Index");
        }

        public RedirectResult RedirectLiteral() {
            return Redirect("http://www.asp.net");
        }
    }
}
```

如果我们导航到 `/Competition/RedirectLiteral`，我们的浏览器将被重定向到 `www.asp.net`。我建议你只使用文字重定向来重定向到你的 MVC 应用之外。否则，使用 `RedirectToAction` 方法。

![images](img/square.jpg) **注意** 注意，`Redirect` 方法返回一个 `RedirectResult` 对象，而 `RedirectToAction` 方法返回一个 `RedirectToRouteResult` 对象。如果您从一种类型的重定向切换到另一种类型的重定向，您还必须为您的操作方法更改结果类型。

## 返回错误和 HTTP 代码

我们可以使用 `HttpStatusCodeResult` 类向浏览器发送一个特定的 HTTP 状态代码。对此没有控制器助手方法，所以我们必须直接实例化这个类，如清单 28-9 所示。

**清单 28-9。发送特定状态码**

```csharp
public HttpStatusCodeResult StatusCode() {
    return new HttpStatusCodeResult(404, "URL cannot be processed");
}
```

`HttpStatusCodeResult` 的构造函数参数是数字状态代码和可选的描述性消息。在清单中，我们返回了代码 `404`，这表示请求的资源不存在。

### 发送 404 结果

我们可以使用更方便的 `HttpNotFoundResult` 类实现与 `清单 28-4` 相同的效果，该类是从 `HttpStatusCodeResult` 派生的，可以使用控制器 `HttpNotFound` 的方便方法创建，如 `清单 28-10` 所示。

**清单 28-10。生成 404 结果**

```csharp
public HttpStatusCodeResult StatusCode() {
    return HttpNotFound();
}
```

### 发送 401 结果

另一个针对特定 HTTP 状态代码的包装器类是 `HttpUnauthorizedResult`，它返回 `401` 代码，用于指示请求未经授权。`清单 28-11` 提供了一个演示。

**清单 28-11。生成 401 结果**

```csharp
public HttpStatusCodeResult StatusCode() {
    return new HttpUnauthorizedResult();
}
```

没有 helper 方法可用来创建 `HttpUnauthorizedResult` 的实例，所以我们必须直接这样做。返回这个类的一个实例的效果通常是将用户重定向到认证页面，我将在第 34 章中详细解释。

### 将数据从动作方法传递到视图

方法最常见的结果是一个 `ViewResult`，导致一个视图被渲染。除了最简单的视图之外，所有视图都需要某种形式的数据来进行操作，MVC 框架提供了一系列不同的方法来将数据从动作方法传递到视图。我们在前面的章节中已经遇到了一些这样的技术，但是为了完整起见，我将在这里重述它们。

![images](img/square.jpg) **注意** 我接下来描述的三种技术都是针对单个请求将数据从一个动作方法传递给一个视图。渲染视图后，数据会丢失。MVC 框架支持会话数据，如果你想传递数据是一种更长久的方式。有关使用会话数据的详细信息，请参见第 6 章。

#### 使用视图模型对象

视图模型对象是将数据从操作方法传递到视图的主要机制，不管视图是否是强类型的。我们通过本章前面描述的 `View` 方法设置视图模型对象。

我们可以传递任何对象作为视图对象。这包括来自我们的领域模型的类的实例，或者专门创建来将信息从动作传递到视图的类，称为视图模型类。

创建视图模型类通常是为了传递跨越多个对象的属性值。[清单 28-12](#list_28_12) 包含了一个视图模型对象的例子，它结合了包含在 `Registration` 和 `Competition` 域模型类中的属性。我喜欢将我的视图模型与我的领域模型分开，所以我在 `Models/View` 文件夹中创建了这个名为 `CompetitionNames` 的类。

***清单 28-12。**竞赛名称类*

```
using System.Collections.Generic;

namespace EventRegistration.Models.View {

    public class CompetitionNames {

        public string EventName { get; set; }

        public IEnumerable<string> RegistrantNames { get; set; }

    }

}
```

为了演示这个视图模型类，我在 `CompetitionController` 类中添加了一个新的动作方法，如[清单 28-13](#list_28_13) 所示。

***清单 28-13。**添加一个使用视图模型类的动作方法*

```
using System;

using System.Collections.Generic;

using System.Linq;

using System.Web.Mvc;

using EventRegistration.Models.Domain;

using EventRegistration.Models.Domain.Repository;

using EventRegistration.Models.View;

namespace EventRegistration.Controllers {

    public class CompetitionController : Controller {

        private IRepository repository;

        public CompetitionController(IRepository repo) {

            repository = repo;

        }

        public ActionResult Index() {

            return View(repository.Competitions);

        }

        public ViewResult Registrants() {

            IList<CompetitionNames> names = new List<CompetitionNames>();

            foreach (Competition comp in repository.Competitions) {

                names.Add(new CompetitionNames {

                    EventName = comp.Name,

                    RegistrantNames = comp.Registrations.Select(e => e.Name).Distinct()

                });

            }

            return View(names);

        }

    }

}
```

`Registrants` 动作方法从通过存储库可用的一组 `Competition` 和相关联的 `Registration` 对象中创建一个 `CompetitionNames` 对象的列表。然后这个列表被传递给 `View` 方法。

![images](img/square.jpg) **注意** 我本可以使用 Razor 从视图的存储库对象中提取事件名称和注册者姓名，但是我更喜欢在控制器中尽可能多地进行处理，以保持 MVC 模式的精神。我喜欢只做少量工作的视图，但是并不是每个人都同意在一个视图中有多少处理是可接受的，你会发现在这个主题上存在各种各样的观点。按照我之前的建议，我建议你找到适合你和你的项目的平衡点。

为了完成这个例子，我们需要一个视图。清单 28-14 显示了我为此创建的 `Views/Competition/Registrants.cshtml` 视图。

***清单 28-14。**注册人查看*

```
@model IEnumerable<EventRegistration.Models.View.CompetitionNames>

@{

    ViewBag.Title = "Registrants";

}

<h3>Registrants</h3>

<table>

    <tr>

        <th>Event Name</th>

        <th>Registrant Names</th>

        <th>Count</th>

    </tr>

    @foreach (var comp in Model) {

        <tr>

            <td>@comp.EventName</td>

            <td>@string.Join(", ", comp.RegistrantNames)</td>

            <td>@comp.RegistrantNames.Count()</td>

        </tr>

    }

</table>
```

如果我们启动应用并用浏览器导航到 `/Competition/Registrants`，我们可以看到渲染的视图，如图[图 28-4](#fig_28_4) 所示。

![images](img/2804.jpg)

***图 28-4。**渲染使用视图模型类的视图*

关于何时使用视图模型类的决定很大程度上是主观的。当我不得不使用一个 `Tuple` 来传递我需要的数据时，或者当我需要向 `ViewBag` 中添加许多条目时(将在本章后面描述)，我发现我自己在定义它们。在这些情况下，没有绝对的对错，但是您应该选择您认为对其他程序员最有意义并且随着时间的推移最容易维护的方法。

#### 使用视袋

我在[第二十三章](23.html#ch23)中介绍了 `ViewBag`。控制器和视图的基类中都有一个 `ViewBag` 属性，我们可以使用这些属性返回的动态对象将数据从控制器传递到视图。

因为 `ViewBag` 是动态的，我们可以通过给它们赋值来定义任意属性。这是一个简洁而方便的技巧。使用 `ViewBag`(与视图模型对象相反)的缺点是我们负责确保我们在控制器和视图中定义的属性名称是相同的，并且我们发送和期望的数据类型是相同的。[清单 28-15](#list_28_15) 显示了对 `Registrants` 动作方法的简单添加，它使用 `ViewBag` 向视图传递额外的数据。

***清单 28-15。**在动作方法中使用取景框*

```
public ViewResult Registrants() {

    IList<CompetitionNames> names = new List<CompetitionNames>();

    foreach (Competition comp in repository.Competitions) {

        names.Add(new CompetitionNames {

            EventName = comp.Name,

            RegistrantNames = comp.Registrations.Select(e => e.Name).Distinct()

        });

    }

    ViewBag.Time = DateTime.Now.ToShortTimeString();

    return View(names);

}
```

我发现最好对已经准备好在 HTML 中呈现为字符串的数据使用 `ViewBag`。在清单中，您可以看到我已经在 `DateTime` 对象上调用了 `ToShortTimeString` 方法，因此分配给 `ViewBag` 中的 `Time` 属性的值只是一个简单的字符串。这意味着我不必担心视图中的数据类型。我可以使用一个 Razor `@` 标签来引用 `ViewBag` 属性，并将其插入到响应中，如清单 28-16 所示。

***清单 28-16。**在视图中使用视图包*

```
@model IEnumerable<EventRegistration.Models.View.CompetitionNames>

@{

    ViewBag.Title = "Registrants";

}

<h3>Registrants</h3>

<table>

    <tr>

        <th>Event Name</th>

        <th>Registrant Names</th>

        <th>Count</th>

    </tr>

    @foreach (var comp in Model) {

        <tr>

            <td>@comp.EventName</td>

            <td>@string.Join(", ", comp.RegistrantNames)</td>

            <td>@comp.RegistrantNames.Count()</td>

        </tr>

    }

</table>

<p>Current Time: @ViewBag.Time</p>
```


```html
<th>Registrant Names</th>
<th>Count</th>
</tr>
@foreach (var comp in Model) {
    <tr>
        <td>@comp.EventName</td>
        <td>@string.Join(", ", comp.RegistrantNames)</td>
        <td>@comp.RegistrantNames.Count()</td>
    </tr>
}
</table>
<p />
```

Page rendered at: `@ViewBag.Time`

如果我没有在 action 方法中准备好`DateTime`对象，我可以在视图中这样做，就像这样:

```html
Page rendered at: @ViewBag.Time.ToShortTimeString()
```

我们不必显式地将`ViewBag.Time`属性的值转换为`DateTime`，但是我们必须确保我们设置为`Time`属性的值的任何对象都有一个可以调用的`ToShortTimeString`方法。这意味着我们必须注意保持行动方法和观点的同步。

我倾向于增量使用`ViewBag`。我将使用它来补充一个视图模型对象，但是如果我定义了多个属性，我会开始考虑使用一个视图模型类。

#### 使用视图数据

`ViewData`是`ViewBag`的前身，使用键/值方法将数据从动作方法传递到视图。[清单 28-17](#list_28_17) 显示了更新后使用`ViewData`的`Registrants`动作方法。

*清单 28-17。使用 ViewData 将数据从动作传递到视图*

```csharp
public ViewResult Registrants() {
    IList<CompetitionNames> names = new List<CompetitionNames>();
    foreach (Competition comp in repository.Competitions) {
        names.Add(new CompetitionNames {
            EventName = comp.Name,
            RegistrantNames = comp.Registrations.Select(e => e.Name).Distinct()
        });
    }
    ViewData["Time"] = DateTime.Now;
    return View(names);
}
```

`ViewData`特性被实现为一个字典，所以我们将键定义为字符串并为它们赋值，如清单所示。`ViewData`的主要缺点是我们必须执行类型转换才能操作数据对象，如[清单 28-18](#list_28_18) 所示。

*清单 28-18。在视图中使用视图数据*

```html
@model IEnumerable<EventRegistration.Models.View.CompetitionNames>
@{
    ViewBag.Title = "Registrants";
}
<h3>Registrants</h3>
<table>
    <tr><th>Event Name</th><th>Registrant Names</th><th>Count</th></tr>
    @foreach (var comp in Model) {
        <tr>
            <td>@comp.EventName</td>
            <td>@string.Join(", ", comp.RegistrantNames)</td>
            <td>@comp.RegistrantNames.Count()</td>
        </tr>
    }
</table>
<p />
Page rendered at: @(((DateTime)ViewData["Time"]).ToShortTimeString())
```

与使用`ViewBag`相比，这是相当丑陋的。`ViewBag`是在 MVC 版本 3 中引入的，使用`ViewData`的唯一原因是当处理针对 MVC 框架早期版本编写的应用时。

### 使用子动作

子动作是我们从视图中调用的动作方法。这让我们可以避免在控制器中重复我们希望在应用的几个地方使用的逻辑。

![images](img/square.jpg) **注意** 子动作之于动作，如同局部视图之于视图。局部视图详见[第二十五章](25.html#ch25)。

每当我们想要显示一些数据驱动的“小部件”时，我们可能会使用子动作，这些小部件出现在多个页面上，并且包含与正在运行的主动作无关的数据。当我们希望整个页面的一部分包含导航链接，而创建导航链接所需的数据与视图的主要部分显示的数据无关时，通常就是这种情况。

#### 创建子动作

任何操作都可以用作子操作。为了演示这个特性，我定义了清单 28-19 中的动作方法。

*清单 28-19。定义子动作*

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web.Mvc;
using EventRegistration.Models.Domain;
using EventRegistration.Models.Domain.Repository;
using EventRegistration.Models.View;

namespace EventRegistration.Controllers {
    public class CompetitionController : Controller {
        private IRepository repository;
        public CompetitionController(IRepository repo) {
            repository = repo;
        }
        public ActionResult Index() {
            return View(repository.Competitions);
        }
        public ViewResult Registrants() {
            IList<CompetitionNames> names = new List<CompetitionNames>();
            foreach (Competition comp in repository.Competitions) {
                names.Add(new CompetitionNames {
                    EventName = comp.Name,
                    RegistrantNames = comp.Registrations.Select(e => e.Name).Distinct()
                });
            }
            return View(names);
        }
        [ChildActionOnly]
        public PartialViewResult Footer() {
            ViewBag.CompCount = repository.Competitions.Count();
            ViewBag.RegCount = repository.Registrations.Count();
            return PartialView(DateTime.Now);
        }
        public void NoFurtherAction() {
            foreach (Competition comp in repository.Competitions.ToArray()) {
                comp.Date = comp.Date.AddMonths(1);
                repository.SaveCompetition(comp);
            }
        }
        public string Time() {
            return string.Format("The time is: {0}", DateTime.Now.ToShortTimeString());
```


### 渲染子动作

我们使用`Html.Action`助手调用一个子动作。执行动作方法，处理`ViewResult`或`PartialViewResult`，并将输出注入到对客户端的响应中。[清单 28-21](#list_28_21) 展示了我如何在`Registrants.cshtml`视图中添加一个对子动作的调用。

**清单 28-21。从视图中调用子动作**

```html
@model IEnumerable<EventRegistration.Models.View.CompetitionNames>

@{
    ViewBag.Title = "Registrants";
}

<h3>Registrants</h3>
<table>
    <tr><th>Event Name</th><th>Registrant Names</th><th>Count</th></tr>
    @foreach (var comp in Model) {
        <tr>
            <td>@comp.EventName</td>
            <td>@string.Join(", ", comp.RegistrantNames)</td>
            <td>@comp.RegistrantNames.Count()</td>
        </tr>
    }
</table>
<p />

@Html.Action("Footer")
```

你可以在[图 28-5](#fig_28_5) 中看到渲染这个视图的效果。

![images](img/2805.jpg)

**图 28-5。利用小孩动作**

当我调用清单中的`Action`助手时，我提供了一个参数，它指定了要调用的动作方法的名称。这导致 MVC 框架在处理当前请求的控制器中寻找一个动作方法。我们可以通过提供控制器名称来调用其他控制器中的操作方法，如下所示:

```csharp
@Html.Action("Footer", "MyController")
```

我们还可以通过提供一个匿名类型的对象来将参数传递给动作方法，该对象的属性与子动作方法参数的名称相对应。例如，如果我们有一个这样的子动作方法:

```csharp
[ChildActionOnly]
public ActionResult Time(DateTime time) {
    return PartialView(time);
}
```

然后我们可以从一个视图调用它，如下所示:

```csharp
@Html.Action("Time", new { time = DateTime.Now })
```

### 使用 HTTP 方法选择器属性

路由系统为 MVC 框架提供了被请求的 URL 指向哪个控制器和动作的细节。这些是分配给`controller`和`action`路由变量的值。

MVC 框架可以很容易地计算出哪个类对应于所请求的控制器（尽管当使用区域时，它有时确实需要一些帮助，正如我在[第 27 章](27.html#ch27)中解释的那样）。找出动作对应的方法更加复杂，因为 C# 允许我们创建多个同名但参数签名不同的方法。清单 28-22 显示了一个名为`Reports`的新控制器类，我已经将它添加到示例项目中，它包含两个名为`Index`的方法。

**清单 28-22。报告管理员**

```csharp
using System.Web.Mvc;
using EventRegistration.Models.Domain.Repository;

namespace EventRegistration.Controllers {
    public class ReportsController : Controller {
        private IRepository repository;

        public ReportsController(IRepository repo) {
            repository = repo;
        }

        public ActionResult Index() {
            return View();
        }

        public ActionResult Index(string report) {
            switch (report) {
                case "Competitions":
                    return View("CompetitionReport", repository.Competitions);
                case "Registrations":
                    return View("RegistrationReport", repository.Registrations);
                default:
                    return View();
            }
        }
    }
}
```

如果我们请求 URL `/Reports/Index`，MVC 框架将不能决定应该使用哪一个`Index`方法来处理请求，我们将会看到一个如图[图 28-6](#fig_28_6) 所示的错误。

![images](img/2806.jpg)

**图 28-6。MVC 框架无法决定调用哪个方法。**

我们必须为 MVC 框架提供一些指导，这可以通过使用 HTTP 方法选择器属性来实现。有四个这样的属性，对应四个 HTTP 方法:`HttpGet`、`HttpPost`、`HttpPut`和`HttpDelete`。

![images](img/square.jpg) **注意** 这里有一个不幸的术语冲突。HTTP 有许多被称为*方法*的动词（`GET`、`POST`、`DELETE`等等）。因此，`GET`请求是包含`GET`动词和`GET`方法的请求。这不同于我们在控制器类中定义的*动作方法*。

当我们将这些属性中的一个应用到一个动作方法时，我们告诉 MVC 框架这个动作方法可以用于通过相关的 HTTP 方法发出的请求。[清单 28-23](#list_28_23) 展示了应用这些属性之一来消除控制器中`Index`方法的歧义。

**清单 28-23。将 HTTP 方法选择器属性应用于动作方法**

```csharp
using System.Web.Mvc;
using EventRegistration.Models.Domain.Repository;

namespace EventRegistration.Controllers {
    public class ReportsController : Controller {
        private IRepository repository;

        public ReportsController(IRepository repo) {
            repository = repo;
        }

        public ActionResult Index() {
            return View();
        }

        [HttpPost]
```

public ActionResult Index(string report) {

    switch (report) {

        case "Competitions":

            return View("CompetitionReport", repository.Competitions);

        case "Registrations":

            return View("RegistrationReport", repository.Registrations);

        default:

            return View();

    }

}

}

}`

当 MVC 框架检查这些属性的存在时，它试图确定哪个`Index`方法应该处理一个请求。它优先选择具有对应于所请求的 HTTP 方法的属性的操作方法。如果没有匹配的属性，那么 MVC 框架会寻找一个完全没有属性的动作方法。这是一个后备位置，不指定任何属性会告诉 MVC 框架一个操作方法已经准备好处理所有 HTTP 方法的请求。

实际上，如果我们向`Reports`控制器中的`Index`动作发出一个`POST`请求，MVC 框架将检测到`HttpPost`属性并调用我们的第二个`Index`方法。如果我们发出一个`GET`请求，MVC 框架将寻找`HttpGet`属性，没有找到，因此调用第一个`Index`方法（因为它没有属性）。

我们可以对一个动作方法应用多个属性，以表明它能够处理不同种类的 HTTP 方法，但是我们必须注意确保每个属性最多使用一次。如果我们没有使用所有的属性，那么我们还必须确保最多有一个 action 方法根本没有任何属性。如果我们不遵循这些规则，那么 MVC 框架就不能计算出每个 HTTP 方法应该使用哪个动作方法。

我在清单中展示的模式通常用于处理表单。第一个`Index`方法响应`GET`请求，并负责生成包含`form`元素的 HTML。第二个`Index`方法将在表单提交时接收`POST`请求，并负责处理表单和为用户生成响应。我们将在第 29 章中看到更多关于模型绑定的细节。

### 处理异常

我们可以通过使用`HandleError`属性来处理异常。这是一个过滤器的例子，它允许我们处理*横切关注点*。正如我在[第 22 章](22.html#ch22)中解释的，横切关注点是通过应用使用的特性或功能，但是它们不完全符合我们的 MVC 模式。当我们在第 34 章中查看授权时，我们会看到另一个过滤器的例子。

在我们可以使用`HandleError`属性之前，我们必须对`Web.config`文件进行添加，如清单 28-24 中的[所示](#list_28_24)。

**清单 28-24。** 在 Web.config 中启用自定义错误

```xml
<configuration>
  …
  <system.web>
    <customErrors mode="On"/>
  </system.web>
  …
</configuration>
```

我们必须为`mode`属性定义值为`On`的`customErrors`元素。如果没有这个元素，MVC 框架将忽略我们对`HandleError`属性的使用，而使用标准的错误处理方法。

通过改变`Web.config`文件，我们改变了处理错误的方式。我们不再看到我在[第 7 章](07.html#ch7)中描述的核心 ASP.NET 平台产生的死亡黄屏。相反，我们得到的是 MVC 框架本身生成的响应。要查看区别，启动应用并导航到`/Reports/Index`。我们还没有为这个动作方法定义一个视图，所以将会抛出一个异常。您可以看到显示在[图 28-7](#fig_28_7)中的信息。

![images](img/2807.jpg)

**图 28-7。** 默认自定义错误信息

#### 设置全局错误处理程序

我们将从改进默认的错误处理开始，它设置在`Global.asax`文件中，如[清单 28-25](#list_28_25)所示。

**清单 28-25。** global.asax 文件中的全局错误过滤器

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;
using EventRegistration.Infrastructure;

namespace EventRegistration {
    public class MvcApplication : System.Web.HttpApplication {
        public static void RegisterGlobalFilters(GlobalFilterCollection filters) {
            filters.Add(new HandleErrorAttribute());
        }
        public static void RegisterRoutes(RouteCollection routes) {
            routes.IgnoreRoute("{resource}.axd/{*pathInfo}");
            routes.MapRoute(
                "Default",
                "{controller}/{action}/{id}",
                new { controller = "Registration", action = "Index",
                    id = UrlParameter.Optional }
            );  
        }
        protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();
            DependencyResolver.SetResolver(new CustomDependencyResolver());
            RegisterGlobalFilters(GlobalFilters.Filters);
            RegisterRoutes(RouteTable.Routes);
        }
    }
}
```

`Application_Start`方法调用了`RegisterGlobalFilters`方法，这又创建了一个新的`HandleErrorAttribute`实例。为了改变处理错误的方式，我们可以为`HandleErrorAttribute`定义的属性设置值。这些属性中最重要的是`View`，如清单 28-26 所示。

**清单 28-26。** 指定 `HandleErrorAttribute` 要使用的视图

```csharp
public static void RegisterGlobalFilters(GlobalFilterCollection filters) {
    filters.Add(new HandleErrorAttribute() { View = "CustomError"});
}
```

如果我们没有为`View`属性定义一个值，那么将使用`Views/Shared/Error.cshtml`视图。这是呈现图 28-7 中[所示内容的视图。在清单中，我已经指定使用一个不同的视图，名为`CustomError`。我在`Views/Shared`文件夹中创建了一个名为`CustomError.cshtml`的视图；内容如](#fig_28_7)[清单 28-27](#list_28_27)所示。

**清单 28-27。** customerror.cshtml 视图

```cshtml
@model HandleErrorInfo
@{
    ViewBag.Title = "Unhandled Error";
}
<h2>Unhandled Error</h2>
<table>
    <tr><th>Controller</th><td>@Model.ControllerName</td></tr>
    <tr><th>Action</th><td>@Model.ActionName</td></tr>
    <tr><th>Type</th><td>@Model.Exception.GetType()</td></tr>
</table>
```

## 设置特定于全局异常的错误处理程序

除了视图模型是一个`HandleErrorInfo`对象之外，错误视图类似于任何其他视图。`HandleErrorInfo`类定义了三个有用的属性，在[表 28-1](#tab_28_1) 中有描述。

![images](img/t2801.jpg)

在清单中，我使用这些属性来显示关于异常的一些简单信息。你可以在[图 28-8](#fig_28_8) 中看到视图是如何渲染的。

![images](img/2808.jpg)

***图 28-8。**渲染自定义错误视图*

![images](img/square.jpg) **提示**确保在呈现自定义错误视图时不抛出异常是很重要的。做到这一点的一个方法是尽可能保持视图的简单，但即使如此，您也应该进行彻底的测试，以确保视图总是能够呈现。如果抛出了一个异常，那么将使用默认的 ASP.NET 平台异常处理，您将看到黄色的死亡屏幕，这使得定义和使用自定义错误处理程序失去了意义。

我们可以注册额外的`HandleErrorAttribute`实例来处理特定类型的异常。为了演示这一点，我为`Index`动作方法（`Views/Reports/Index.cshtml`）创建了一个视图，它将抛出一个异常。[清单 28-28](#list_28_28) 显示了这个视图的内容。

***清单 28-28。**抛出异常的视图*

```
@{
    ViewBag.Title = "Index";
}
<h4>Index</h4>
@{
    throw new FormatException("This is my exception");
}
```

在这个视图中，我创建并抛出一个`FormatException`。我们可以为这种类型的异常创建一个处理程序，在`Global.asax`中定义一个新的`HandleErrorAttribute`对象，并为`ExceptionType`属性设置一个值，如[清单 28-29](#list_28_29) 所示。

***清单 28-29。**定义一个全局类型特定的处理程序*

```
public static void RegisterGlobalFilters(GlobalFilterCollection filters) {
    filters.Add(new HandleErrorAttribute() { View = "CustomError"});
    filters.Add(new HandleErrorAttribute() { ExceptionType=typeof(FormatException),
        View = "FormatError" });
}
```

这个增加告诉 MVC 框架，如果抛出了一个`FormatException`，应该通过显示`FormatError`视图来处理。[清单 28-30](#list_28_30) 显示了在`Views/Shared`项目文件夹中创建的这个视图的内容。

***清单 28-30。**format error . cshtml 视图*

```
@model HandleErrorInfo
@{
    ViewBag.Title = "Unhandled Format Error";
}
<h2>Format Error</h2>
<table>
    <tr><th>Controller</th><td>@Model.ControllerName</td></tr>
    <tr><th>Action</th><td>@Model.ActionName</td></tr>
    <tr><th>Message</th><td>@Model.Exception.Message</td></tr>
</table>
```

这是上一个错误视图的简单变化，但是足够明显，因此我们可以知道 MVC 框架何时使用它。如果你启动应用并导航到`/Reports/Index`，你会看到新的模板正在使用，如图 28-9 中的[所示。](#fig_28_9)

![images](img/2809.jpg)

***图 28-9。**由全局特定类型错误处理器呈现的视图*

## 定义本地错误处理程序

前面的例子已经演示了如何处理应用中任何地方发生的异常。我们还可以更具体地定义一个适用于单个动作方法的处理程序，如清单 28-31 所示。

***清单 28-31。**定义本地错误处理程序*

```
using System.Web.Mvc;
using EventRegistration.Models.Domain.Repository;
using System;
namespace EventRegistration.Controllers {
    public class ReportsController : Controller {
        private IRepository repository;
        public ReportsController(IRepository repo) {
            repository = repo;
        }
        [HandleError(ExceptionType=typeof(FormatException), View="CustomError")]
        public ActionResult Index() {
            return View();
        }
        [HttpPost]
        public ActionResult Index(string report) {
            switch (report) {
                case "Competitions":
                    return View("CompetitionReport", repository.Competitions);
                case "Registrations":
                    return View("RegistrationReport", repository.Registrations);
                default:
                    return View();
            }
        }
    }
}
```

该属性将被应用于处理控制器中某个`Index`动作方法中出现的任何异常，这包括渲染视图时抛出的任何异常。`ExceptionType`和`View`属性的含义与我们在`Global.asax`中使用`HandleErrorAttribute`类时的含义相同，所以这个属性告诉 MVC 框架在一个`FormatException`未被 action 方法处理时显示`CustomError`视图。

一个动作方法的属性优先于那些全局定义的属性，如果我们导航到`/Reports/Index`就可以看到。尽管全局策略是用`FormatError`视图处理`FormatException`实例，我们看到`CustomError`视图根据列表中的属性显示，如图[图 28-10](#fig_28_10) 所示。

![images](img/2810.jpg)

***图 28-10。**从动作方法属性呈现的错误视图*

### 总结

在这一章中，我们看了动作方法的一些重要方面，以及它们在控制器和更广泛的 MVC 框架应用中的作用。我向您展示了我们如何通过返回`ActionResult`对象来发出下一步指令，如何将数据从一个动作方法传递到一个视图，如何使用子动作来丰富视图，以及如何处理一个动作方法中出现的异常。我还向您展示了如何使用 HTTP 方法选择器属性。这些最常用于分离动作方法来处理`GET`和`POST`请求，以简化表单处理，这个主题我们将在下一章更深入地探讨。