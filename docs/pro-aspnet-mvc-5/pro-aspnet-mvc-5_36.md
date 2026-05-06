# 控制器与操作

发送到应用程序的每个请求都由控制器处理。只要不越界进入模型和视图的职责范围，控制器可以自由地以任何认为合适的方式处理请求。这意味着控制器不包含或存储数据，也不生成用户界面。

在 ASP.NET MVC 框架中，控制器是包含处理请求所需逻辑的 .NET 类。在第 3 章中，我解释了控制器的角色是封装应用程序逻辑。这意味着控制器负责处理传入请求、对领域模型执行操作，以及选择要呈现给用户的视图。在本章中，我将向您展示控制器的实现方式，以及使用控制器接收和生成输出的不同方法。表 17-1 提供了本章的摘要。

表 17-1. 章节摘要



| 问题 | 解决方案 | 代码清单 |
| --- | --- | --- |
| 创建控制器 | 实现 `IController` 接口或派生自 `Controller` 类 | 1–4 |
| 获取请求信息 | 使用上下文对象和属性，或定义操作方法参数 | 5, 6 |
| 从直接实现 `IController` 接口的控制器生成响应 | 使用 `HttpResponse` 上下文对象 | 7–8 |
| 从派生自 `Controller` 类的控制器生成响应 | 使用操作结果 | 9–12 |
| 告知 MVC 框架渲染视图 | 使用 `ViewResult` | 13, 14 |
| 将数据从控制器传递到视图 | 使用视图模型对象或视图包 | 15–19 |
| 将浏览器重定向到新的 URL | 使用 `Redirect` 或 `RedirectPermanent` 方法 | 20–21 |
| 将浏览器重定向到由路由生成的 URL | 使用 `RedirectToRoute` 或 `RedirectToRoutePermanent` 方法 | 22 |
| 将浏览器重定向到另一个操作方法 | 使用 `RedirectToAction` 方法 | 23 |
| 向浏览器发送 HTTP 结果代码 | 返回 `HttpStatusCodeResult` 对象，或使用便捷方法（如 `HttpNotFound`）之一 | 24–26 |

## 准备示例项目

为准备本章内容，我使用空模板创建了一个名为 `ControllersAndActions` 的新项目，并勾选了 MVC 文件夹和引用的选项，同时创建了一个名为 `ControllersAndActions.Tests` 的单元测试项目。本章中创建的单元测试不需要模拟实现，因此无需安装 Moq 包，但我确实需要安装 MVC 包，以便测试能够访问基控制器类。在 Visual Studio NuGet 包管理器控制台中输入以下命令：

```
Install-Package Microsoft.Aspnet.Mvc -version 5.0.0 -projectname
     ControllersAndActions.Tests
```

### 设置起始 URL

创建项目后，从 Visual Studio 项目菜单中选择 `ControllersAndActions` 属性，切换到 Web 选项卡，并在启动操作部分勾选特定页面选项。你无需提供值，只需勾选该选项即可。

## 控制器简介

到目前为止，你几乎在所有章节中都看到了控制器的使用。现在是时候退一步，看看幕后发生了什么。

### 使用 IController 创建控制器

在 MVC 框架中，控制器类必须实现 `System.Web.Mvc` 命名空间中的 `IController` 接口，该接口如清单 17-1 所示。

**清单 17-1**。`System.Web.Mvc.IController` 接口

```
public interface IController {
    void Execute(RequestContext requestContext);
}
```

**提示** 我通过下载 MVC 框架源代码获得了此接口的定义，这对于了解幕后工作原理非常有用。你可以从 [`aspnet.codeplex.com`](http://aspnet.codeplex.com) 下载源代码。

这是一个简单的接口。当请求针对控制器类时，会调用唯一的方法 `Execute`。MVC 框架通过读取路由数据生成的 `controller` 属性值，或通过自定义路由类（如第 15 章和第 16 章所述）来确定请求中针对的控制器类。

你可以通过实现 `IController` 来创建控制器类，但这是一个低级接口，你需要做大量工作才能完成任何有用的功能。尽管如此，`IController` 接口对于演示控制器的运作方式非常有用，为此，我在 `Controllers` 文件夹中创建了一个名为 `BasicController.cs` 的新类文件，其内容如清单 17-2 所示。

**清单 17-2**。`BasicController.cs` 文件的内容

```
using System.Web.Mvc;
using System.Web.Routing;

namespace ControllersAndActions.Controllers {
```


```csharp
public class BasicController : IController {

    public void Execute(RequestContext requestContext) {

        string controller = (string)requestContext.RouteData.Values["controller"];
        string action = (string)requestContext.RouteData.Values["action"];

        requestContext.HttpContext.Response.Write(
            string.Format("Controller: {0}, Action: {1}", controller, action));
    }
}
```

`IController`接口的`Execute`方法被传入一个`System.Web.Routing.RequestContext`对象，该对象提供关于当前请求以及匹配该请求的路由（并导致此控制器被调用来处理该请求）的信息。`RequestContext`类定义了两个属性，我在表 17-2 中进行了描述。

**表 17-2. `RequestContext`类定义的属性**

| 名称 | 描述 |
| --- | --- |
| `HttpContext` | 返回一个描述当前请求的`HttpContextBase`对象 |
| `RouteData` | 返回一个描述匹配该请求的路由的`RouteData`对象 |

`HttpContextBase`对象提供对一组描述当前请求的对象的访问，这些对象被称为*上下文对象*，我将在本章后面部分讨论它们。`RouteData`对象描述路由。我在表 17-3 中描述了重要的`RouteData`属性。

**表 17-3. `RouteData`类定义的属性**

| 名称 | 描述 |
| --- | --- |
| `Route` | 返回匹配该路由的`RouteBase`实现 |
| `RouteHandler` | 返回处理该路由的`IRouteHandler` |
| `Values` | 返回一个按名称索引的段值集合 |

**以`Base`结尾的类名**

MVC 框架依赖 ASP.NET 平台来处理请求，这非常合理，因为 ASP.NET 平台经过验证、功能丰富且与 IIS 应用服务器集成良好。一个问题是，ASP.NET 平台用于提供请求信息的类不适合单元测试，而单元测试是使用 MVC 框架的一个关键优势。微软需要在保持与现有 ASP.NET Web Forms 应用程序兼容性的同时引入可测试性，因此引入了`Base`类，之所以这样命名，是因为它们与核心 ASP.NET 平台类同名，但后面跟了单词`Base`。例如，ASP.NET 平台通过`HttpContext`对象提供关于当前请求和一些关键应用程序服务的上下文信息。对应的`Base`类是`HttpContextBase`，它的一个实例被传递给`IController`接口定义的`Execute`方法（你将在后续示例中看到其他`Base`类）。原始类和`Base`类定义了相同的属性和方法，但`Base`类始终是抽象的，这意味着它们可以轻松地用于单元测试。

有时你会收到一个原始 ASP.NET 类的实例，例如`HttpContext`，但需要创建一个 MVC 友好的`Base`类，例如`HttpContextBase`。你可以使用一个`Wrapper`类来实现这一点，这些类的名称与原始类相同，但后面跟了单词`Wrapper`，例如`HttpContextWrapper`。`Wrapper`类派生自`Base`类，并且其构造函数接受一个原始类的实例，如下所示：

```csharp
...
HttpContext myContext = getOriginalObjectFromSomewhere();
HttpContextBase myBase = new HttpContextWrapper(myContext);
...
```

在`System.Web`命名空间中，原始类、`Base`类和`Wrapper`类随处可见，以便 ASP.NET 能够无缝支持 MVC 框架和较旧的 Web Forms 应用程序。

我在第 16 章中向你展示了如何使用`RouteBase`和`IRouteHandler`类型来自定义路由系统。在本例中，我使用`Values`属性来获取`controller`和`action`段变量的值，并将它们写入响应中。

![image](img/sq.jpg) **注意** 创建自定义控制器时的一个问题是，你无法访问视图等功能。这意味着你必须在较低级别上工作，这也是我直接将内容写入客户端的原因。`HttpContextBase.Response`属性返回一个`HttpResponseBase`对象，该对象允许你配置并添加到将发送给客户端的响应中。这是 ASP.NET 平台与 MVC 框架之间的另一个接触点，我将在 Apress 于 2014 年出版的*Pro ASP.NET MVC 5 Framework Platform*一书中深入描述这一点。

如果你运行应用程序并导航到`/Basic/Index`，你可以看到自定义控制器生成的输出，如图 17-1 所示。

![9781430265290_Fig17-01.jpg](img/9781430265290_Fig17-01.jpg)

**图 17-1. 从`BasicController`类生成的结果**

实现`IController`接口允许你创建一个 MVC 框架识别为控制器并将请求发送给它的类，而对请求的处理和响应方式没有任何限制。这是一个很好的例子，因为它向你展示了 MVC 框架的可扩展性，即使对于像控制器这样的关键构建块也是如此，但用这种方式编写复杂的应用程序会很困难。

**通过派生自`Controller`类来创建控制器**

正如前面的例子所示，MVC 框架是无限可定制和可扩展的。你可以实现`IController`接口来创建你需要的任何类型的请求处理和结果生成。不喜欢动作方法？不关心渲染视图？那么你可以自己动手，编写一种更好、更快、更优雅的请求处理方式。或者，你可以基于微软 MVC 框架团队提供的功能进行构建，这可以通过让你的控制器派生自`System.Web.Mvc.Controller`类来实现。

`System.Web.Mvc.Controller`是提供大多数 MVC 开发人员熟悉的请求处理支持的类。这是我在前面所有章节的示例中一直使用的类。`Controller`类提供了三个关键特性：

*   **动作方法**：控制器的行为被划分为多个方法（而不是只有一个单一的`Execute()`方法）。每个动作方法暴露在不同的 URL 上，并使用从传入请求中提取的参数进行调用。
*   **动作结果**：你可以返回一个描述动作结果的对象（例如，渲染视图，或重定向到不同的 URL 或动作方法），然后该结果会代表你执行。*指定结果*与*执行结果*的分离简化了单元测试。
*   **过滤器**：你可以将可重用的行为（例如，你在第 12 章中看到的身份验证）封装为过滤器，然后通过在源代码中添加特性，将每个行为标记到一个或多个控制器或动作方法上。

除非你有特定的需求，否则创建控制器的最佳方式是派生自`Controller`类，并且正如你所期望的那样，当 Visual Studio 响应“添加 ![image](img/arrow.jpg) 基架”菜单项创建新控制器时，它就是这样做的。清单 17-3 显示了一个以这种方式创建的简单控制器，名为`DerivedController`，使用“MVC 5 控制器 - 空”选项生成，并进行了一些简单的更改以设置`ViewBag`属性并选择一个视图。

***清单 17-3***. `DerivedController.cs`文件的内容

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace ControllersAndActions.Controllers {
    public class DerivedController : Controller {
```



`public ActionResult Index() {  
    ViewBag.Message = "Hello from the DerivedController Index method";  
    return View("MyView");  
}`

`Controller`类也是与 Razor 视图系统的连接点。在代码清单中，我返回了`View`方法的结果，并将要渲染给客户端的视图名称作为参数传入。要创建此视图，请创建`Views/Derived`文件夹，右键单击该文件夹，从菜单中选择“添加”![image](img/arrow.jpg)“MVC 5 视图页（Razor）”。将名称设置为`MyView.cshtml`，然后单击“确定”按钮创建视图文件。将视图文件的内容设置为与清单 17-4 匹配。

**清单 17-4.** `MyView.cshtml`文件的内容

```
@{
    ViewBag.Title = "MyView";
}

<h2>MyView</h2>

Message: @ViewBag.Message
```

如果启动应用程序并导航到`/Derived/Index`，将调用操作方法并渲染我指定的视图，如图 17-2 所示。

![9781430265290_Fig17-02.jpg](img/9781430265290_Fig17-02.jpg)

**图 17-2.** 由`DerivedController`类生成的结果

`Controller`类的派生类的职责是实现操作方法、获取处理请求所需的任何输入，并生成适当的响应。实现这一点的多种方式将在本章其余部分介绍。

## 接收请求数据

控制器经常需要访问传入请求中的数据，例如查询字符串值、表单值以及由路由系统从 URL 解析的参数。访问这些数据主要有三种方式：

*   从一组*上下文对象*中提取数据。
*   将数据作为*参数*传递给操作方法。
*   显式调用框架的*模型绑定*功能。

在这里，我将介绍为操作方法获取输入的方法，重点介绍使用上下文对象和操作方法参数。在第 24 章中，我将深入介绍模型绑定。

### 从上下文对象获取数据

当您通过派生自`Controller`基类创建控制器时，您可以访问一组便捷属性来获取有关请求的信息。这些属性包括`Request`、`Response`、`RouteData`、`HttpContext`和`Server`。每个属性都提供有关请求不同方面的信息。我将这些称为*便捷属性*，因为它们各自从请求的`ControllerContext`实例（可以通过`Controller.ControllerContext`属性访问）中检索不同类型的数据。我在表 17-4 中描述了一些最常用的上下文对象和属性。

**表 17-4.** 常用的上下文对象和属性

| 属性 | 类型 | 描述 |
| --- | --- | --- |
| `Request.QueryString` | `NameValueCollection` | 随此请求发送的 GET 变量 |
| `Request.Form` | `NameValueCollection` | 随此请求发送的 POST 变量 |
| `Request.Cookies` | `HttpCookieCollection` | 浏览器随此请求发送的 Cookie |
| `Request.HttpMethod` | `string` | 用于此请求的 HTTP 方法（动词，例如 GET 或 POST） |
| `Request.Headers` | `NameValueCollection` | 随此请求发送的完整 HTTP 标头集 |
| `Request.Url` | `Uri` | 请求的 URL |
| `Request.UserHostAddress` | `string` | 发出此请求的用户的 IP 地址 |
| `RouteData.Route` | `RouteBase` | 为此请求选择的`RouteTable.Routes`条目 |
| `RouteData.Values` | `RouteValueDictionary` | 活动路由参数（从 URL 提取或默认值） |
| `HttpContext.Application` | `HttpApplicationStateBase` | 应用程序状态存储 |
| `HttpContext.Cache` | `Cache` | 应用程序缓存存储 |
| `HttpContext.Items` | `IDictionary` | 当前请求的状态存储 |
| `HttpContext.Session` | `HttpSessionStateBase` | 访问者会话的状态存储 |
| `User` | `IPrincipal` | 关于已登录用户的身份验证信息 |
| `TempData` | `TempDataDictionary` | 为当前用户存储的临时数据项 |

我在此处提到的各个属性——`Request`、`HttpContext`等——提供了*上下文对象*。我不打算在本书中详细讨论它们（因为它们是 ASP.NET 平台的一部分），但它们提供了一些有用的信息和功能，值得探索。操作方法可以使用这些上下文对象中的任何一个来获取有关请求的信息，如清单 17-5 以假设操作方法的形式所示。

**清单 17-5.** 使用上下文对象获取请求信息的操作方法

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

您可以使用 IntelliSense（在操作方法中，键入`this.`并浏览弹出窗口）以及 Microsoft Developer Network（查找`System.Web.Mvc.Controller`及其基类，或`System.Web.Mvc.ControllerContext`）来探索大量可用的请求上下文信息。

### 使用操作方法参数

正如您在之前的章节中所见，操作方法可以接受参数。这是一种比从上下文对象手动提取数据更简洁的接收传入数据的方式，并且使您的操作方法更易于阅读。例如，假设我有一个使用上下文对象的操作方法，如下所示：

```
...
public ActionResult ShowWeatherForecast() {
    string city = (string)RouteData.Values["city"];
    DateTime forDate = DateTime.Parse(Request.Form["forDate"]);
    // ... 在此处实现天气预报 ...
    return View();
}
...
```

我可以将其重写为使用参数，如下所示：

```
...
public ActionResult ShowWeatherForecast(string city, DateTime forDate) {
    // ... 在此处实现天气预报 ...
    return View();
}
...
```

这不仅更易于阅读，而且有助于单元测试。我可以在不需要模拟控制器类的便捷属性的情况下测试操作方法。



![image](img/sq.jpg) **提示** 值得注意的是，操作方法不允许包含 `out` 或 `ref` 参数。如果包含此类参数将毫无意义，MVC 框架一旦检测到便会直接抛出异常。

MVC 框架会通过自动检查上下文对象和属性来为操作方法参数提供值，这些对象和属性包括 `Request.QueryString`、`Request.Form` 和 `RouteData.Values`。参数名称不区分大小写，例如，名为 `city` 的操作方法参数可以从 `Request.Form["City"]` 中获取值。

## 理解参数对象的实例化方式

基类 `Controller` 使用 MVC 框架中名为*值提供程序*和*模型绑定器*的组件来获取操作方法参数的值。值提供程序表示控制器可用的数据项集合。内置的值提供程序会从 `Request.Form`、`Request.QueryString`、`Request.Files` 和 `RouteData.Values` 中获取数据项。这些值随后被传递给模型绑定器，模型绑定器会尝试将它们映射到操作方法所需的参数类型。

默认的模型绑定器可以创建并填充任何 .NET 类型的对象，包括集合和项目特定的自定义类型。在第 11 章中，您曾见过一个示例：管理员提交的表单数据以单个 `Product` 对象的形式呈现给操作方法，尽管各个值分散在 HTML 表单的不同元素中。我将在第 24 章中深入介绍值提供程序和模型绑定器。

## 理解可选参数与必需参数

如果 MVC 框架无法找到引用类型参数（例如 `string` 或 `object`）的值，操作方法仍会被调用，但该参数的值将为 `null`。如果无法找到值类型参数（例如 `int` 或 `double`）的值，则会抛出异常，并且操作方法*不会*被调用。以下是另一种理解方式：

*   值类型参数是必需的。若要使其成为可选参数，可以指定默认值（参见下一节），或者将参数类型更改为可为 null 的类型（例如 `int?` 或 `DateTime?`），这样 MVC 框架在无可用值时可以传递 `null`。
*   引用类型参数是可选的。若要使其成为必需参数（确保传递非 null 值），可以在操作方法顶部添加代码来拒绝 `null` 值。例如，如果值等于 `null`，则抛出 `ArgumentNullException`。

## 指定默认参数值

如果您希望处理不包含操作方法参数值的请求，但又不想在代码中检查 `null` 值或让异常被抛出，可以使用 C# 的可选参数功能。清单 17-6 提供了一个演示。

**清单 17-6**：在操作方法中使用 C# 可选参数功能

```
...
public ActionResult Search(string query = "all" , int page = 1) {
    // ...处理请求...
    return View();
}
...
```

通过在定义参数时赋值，可以将参数标记为可选。在清单中，我为 `query` 和 `page` 参数提供了默认值。MVC 框架会尝试从请求中获取这些参数的值，但如果没有可用值，则会使用我指定的默认值。

对于 `string` 类型的 `query` 参数，这意味着我无需检查 `null` 值。如果我处理的请求未指定 `query`，则操作方法将以字符串 `all` 被调用。对于 `int` 类型的参数，我无需担心因缺少 `page` 值而导致请求出错：该方法将以默认值 `1` 被调用。可选参数可用于*字面类型*，即无需使用 `new` 关键字即可定义的类型，包括 `string`、`int` 和 `double`。

![image](img/sq.jpg) **警告** 如果请求*确实*包含某个参数的值，但该值无法转换为正确的类型（例如，用户为 `int` 参数提供了非数字字符串），则框架会传递该参数类型的默认值（例如，`int` 参数为 `0`），并将尝试的值作为验证错误注册到一个名为 `ModelState` 的特殊上下文对象中。除非您在 `ModelState` 中检查验证错误，否则可能会遇到奇怪的情况：用户在表单中输入了错误数据，但请求却像用户未输入任何数据或输入了默认值一样被处理。有关验证和 `ModelState` 的详细信息，请参阅第 25 章，这些机制可用于避免此类问题。

## 生成输出

控制器处理完请求后，通常需要生成响应。当我通过直接实现 `IController` 接口来创建裸机控制器时，我需要负责处理请求的各个方面，包括生成发送给客户端的响应。例如，如果要发送 HTML 响应，我必须创建并组装 HTML 数据，然后使用 `Response.Write` 方法将其发送给客户端。同样，如果我想将用户的浏览器重定向到另一个 URL，我需要调用 `Response.Redirect` 方法并直接传递感兴趣的 URL。这两种方法都在清单 17-7 中展示，该清单显示了对 `BasicController` 类的增强。

**清单 17-7**：在 `BasicController.cs` 文件中生成结果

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

当您的控制器派生自 `Controller` 类时，也可以使用相同的方法。在 `Execute` 方法中读取 `requestContext.HttpContext.Response` 属性时返回的 `HttpResponseBase` 类，可以通过 `Controller.Response` 属性访问，如清单 17-8 所示，该清单显示了对 `DerivedController` 类的增强。

**清单 17-8**：在 `DerivedController.cs` 文件中使用 `Response` 属性生成输出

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

`ProduceOutput` 方法使用 `Server.MachineName` 属性的值来决定向客户端发送什么响应。（TINY 是我的一台开发机器的名称。）这种方法可行，但存在一些问题：



控制器类必须包含 HTML 或 URL 结构的细节，这使得类更难阅读和维护。  
很难对直接向输出生成响应的控制器进行单元测试。你需要创建`Response`对象的模拟实现，然后处理从控制器接收的输出，以确定输出代表什么。这可能意味着需要解析 HTML 中的关键字，例如，这是一个冗长且痛苦的过程。  
以这种方式处理每个响应的细节既繁琐又容易出错。一些程序员会喜欢构建原始控制器所带来的绝对控制，但普通人很快就会感到沮丧。

幸运的是，MVC 框架有一个很好的特性可以解决所有这些问题，称为*操作结果*。以下各节将介绍操作结果的概念，并向你展示使用它从控制器生成响应的不同方式。

## 理解操作结果

MVC 框架使用操作结果来分离*陈述意图*与*执行意图*。一旦掌握了这个概念，它就会变得简单，但一开始需要花点时间才能理解这种方法，因为其中涉及一些间接性。

操作方法不是直接使用`Response`对象，而是返回一个派生自`ActionResult`类的对象，该对象描述了控制器将产生的响应，例如呈现视图或重定向到另一个 URL 或操作方法。但是——这就是间接性的来源——你不会直接生成响应。相反，你创建一个`ActionResult`对象，在操作方法被调用后，MVC 框架会处理该对象以为你生成结果。

![image](img/sq.jpg) **注意** 操作结果系统是*命令模式*的一个示例。这种模式描述了存储和传递描述要执行操作的对象的情况。有关更多详细信息，请参见 [`en.wikipedia.org/wiki/Command_pattern`](http://en.wikipedia.org/wiki/Command_pattern)。

当 MVC 框架从操作方法接收到`ActionResult`对象时，它会调用该对象定义的`ExecuteResult`方法。然后，操作结果实现会为你处理`Response`对象，生成与你的意图相对应的输出。为了演示这是如何工作的，我创建了一个`Infrastructure`文件夹，并向其中添加了一个名为`CustomRedirectResult.cs`的新类文件，然后使用它来定义自定义的`ActionResult`实现，如清单 17-9 所示。

***清单 17-9***。`CustomRedirectResult.cs`文件的内容

```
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

我基于`System.Web.Mvc.RedirectResult`类的工作方式创建了这个类。MVC 框架开源的好处之一是你可以看到幕后是如何工作的。`CustomRedirectResult`类比 MVC 的等效类简单得多，但对于本章的目的来说已经足够了。

当我创建`RedirectResult`类的实例时，我传入希望将用户重定向到的 URL。`ExecuteResult`方法（在操作方法完成后由 MVC 框架执行）通过框架提供的`ControllerContext`对象获取查询的`Response`对象，并调用`Redirect`方法，这正是我在清单 17-7 的裸机`IController`实现中所做的。你可以在清单 17-10 的`Derived`控制器中看到我如何使用`CustomRedirectResult`类。

***清单 17-10***。在`DerivedController.cs`文件中使用`CustomRedirectResult`类

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using ControllersAndActions.Infrastructure;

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

请注意，我必须将操作方法的结果更改为返回`ActionResult`。如果我不希望 MVC 框架在操作方法执行后执行任何操作，则返回`null`，这就是当我不返回`CustomRedirectResult`实例时所做的事情。

### 对控制器和操作进行单元测试

MVC 框架的许多部分都是为了便于单元测试而设计的，对于操作和控制器尤其如此。这种支持有几个原因：

*   你可以在 Web 服务器之外测试操作和控制器。上下文对象通过其基类（例如`HttpRequestBase`）访问，这些基类很容易模拟。
*   你不需要解析任何 HTML 来测试操作方法的结果。你可以检查返回的`ActionResult`对象，以确保收到了预期的结果。
*   你不需要模拟客户端请求。MVC 框架模型绑定系统允许你编写将输入作为方法参数接收的操作方法。要测试操作方法，只需直接调用操作方法并提供你感兴趣的参数值。

我将在本章中向你展示如何为不同类型的操作结果创建单元测试。

不要忘记单元测试并不是全部。当操作方法按顺序调用时，应用程序中会出现复杂的行为。单元测试最好与其他测试方法结合使用。

现在你已经了解了自定义重定向操作结果的工作原理，我可以切换到 MVC 框架提供的等效操作结果，它具有更多功能，并且已经过 Microsoft 的全面测试。清单 17-11 显示了对`Derived`控制器的更改。

***清单 17-11***。在`DerivedController.cs`文件中使用内置的`RedirectResult`对象

```
...
public ActionResult ProduceOutput() {
    return new RedirectResult("/Basic/Index");
}
...
```

我已从操作方法中删除了条件语句，这意味着如果你启动应用程序并导航到`/Derived/ProduceOutput`方法，你的浏览器将被重定向到`/Basic/Index` URL。



为了简化动作方法的代码，`Controller`类包含了一些便捷方法，用于生成不同类型的`ActionResult`对象。例如，在清单 17-11 中，我可以通过返回`Redirect`方法的结果来实现相同的效果，如清单 17-12 所示。

**清单 17-12. 在`DerivedController.cs`文件中使用控制器便捷方法**

```
...
public ActionResult ProduceOutput() {
    return Redirect("/Basic/Index");
}
...
```

动作结果系统本身并不复杂，但它有助于你编写更简单、更清晰、更一致的代码，这样的代码更易于阅读和进行单元测试。

例如，在重定向的情况下，你可以简单地检查动作方法是否返回了`RedirectResult`的实例，并且`Url`属性是否包含你期望的目标。

MVC 框架包含许多内置的动作结果类型，如表 17-5 所示。所有这些类型都派生自`ActionResult`，并且其中许多在`Controller`类中都有对应的便捷辅助方法。在接下来的章节中，我将向你展示如何使用这些最重要的结果类型。

**表 17-5. 内置的`ActionResult`类型**

| 类型 | 描述 | 辅助方法 |
| --- | --- | --- |
| `ViewResult` | 渲染指定的或默认的视图模板 | `View` |
| `PartialViewResult` | 渲染指定的或默认的部分视图模板 | `PartialView` |
| `RedirectToRouteResult` | 向一个动作方法或特定路由条目发出 HTTP 301 或 302 重定向，并根据路由配置生成 URL | `RedirectToAction` `RedirectToActionPermanent` `RedirectToRoute` `RedirectToRoutePermanent` |
| `RedirectResult` | 向一个特定的 URL 发出 HTTP 301 或 302 重定向 | `Redirect` `RedirectPermanent` |
| `ContentResult` | 向浏览器返回原始文本数据，并可选择设置`content-type`头 | `Content` |
| `FileResult` | 将二进制数据（例如磁盘上的文件或内存中的字节数组）直接传输到浏览器 | `File` |
| `JsonResult` | 将.NET 对象序列化为 JSON 格式并作为响应发送。这种响应通常使用 Web API 功能生成，我将在第 27 章中描述，但你可以在第 23 章中看到这种动作类型的使用。 | `Json` |
| `JavaScriptResult` | 发送一段应由浏览器执行的 JavaScript 源代码片段 | `JavaScript` |
| `HttpUnauthorizedResult` | 将响应的 HTTP 状态码设置为 401（表示“未授权”），这会触发活动的身份验证机制（表单身份验证或 Windows 身份验证）要求访问者登录 | 无 |
| `HttpNotFoundResult` | 返回 HTTP 404—未找到错误 | `HttpNotFound` |
| `HttpStatusCodeResult` | 返回指定的 HTTP 状态码 | 无 |
| `EmptyResult` | 不执行任何操作 | 无 |

## 通过渲染视图返回 HTML

动作方法最常见的响应类型是生成 HTML 并将其发送到浏览器。为了演示如何渲染视图，我向项目添加了一个名为`Example`的控制器。你可以在清单 17-13 中看到`ExampleController.cs`类文件的内容。

**清单 17-13. `ExampleController.cs`文件的内容**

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

当使用动作结果系统时，你通过`ViewResult`类的实例来指定希望 MVC 框架渲染的视图。最简单的方法是调用控制器的`View`方法，并将视图名称作为参数传递。在清单中，我调用了`View`方法，参数为`Homepage`，这指定了我希望使用`HomePage.cshtml`视图。

![image](img/sq.jpg) **注意** 请注意，清单中动作方法的返回类型是`ViewResult`。如果我指定了更通用的`ActionResult`类型，该方法同样可以编译并正常工作。实际上，一些 MVC 程序员会将每个动作方法的结果都定义为`ActionResult`，即使他们知道它总是会返回一个更具体的类型。

当 MVC 框架调用`ViewResult`对象的`ExecuteResult`方法时，将开始搜索你指定的视图。如果你在项目中使用了区域（Areas），框架将按以下顺序查找：

*   `/Areas/<AreaName>/Views/<ControllerName>/<ViewName>.aspx`
*   `/Areas/<AreaName>/Views/<ControllerName>/<ViewName>.ascx`
*   `/Areas/<AreaName>/Views/Shared/<ViewName>.aspx`
*   `/Areas/<AreaName>/Views/Shared/<ViewName>.ascx`
*   `/Areas/<AreaName>/Views/<ControllerName>/<ViewName>.cshtml`
*   `/Areas/<AreaName>/Views/<ControllerName>/<ViewName>.vbhtml`
*   `/Areas/<AreaName>/Views/Shared/<ViewName>.cshtml`
*   `/Areas/<AreaName>/Views/Shared/<ViewName>.vbhtml`

从列表中可以看出，框架会查找为旧版 ASPX 视图引擎（`.aspx`和`.ascx`文件扩展名）创建的视图，即使 MVC 框架使用的是 Razor。这是为了保持与早期使用 ASP.NET Web Forms 渲染功能的 MVC 框架版本的兼容性。

框架还会查找 C#和 Visual Basic .NET 的 Razor 模板（`.cshtml`文件是 C#的，`.vbhtml`文件是 Visual Basic 的。这些文件中的 Razor 语法相同，但正如名称所示，代码片段使用不同的语言）。MVC 框架会依次检查这些文件是否存在。一旦找到匹配项，就会使用该视图来渲染动作方法的结果。

如果你没有使用区域，或者使用了区域但未找到上述列表中的任何文件，框架将继续搜索，使用以下位置：

*   `/Views/<ControllerName>/<ViewName>.aspx`
*   `/Views/<ControllerName>/<ViewName>.ascx`
*   `/Views/Shared/<ViewName>.aspx`
*   `/Views/Shared/<ViewName>.ascx`
*   `/Views/<ControllerName>/<ViewName>.cshtml`
*   `/Views/<ControllerName>/<ViewName>.vbhtml`
*   `/Views/Shared/<ViewName>.cshtml`
*   `/Views/Shared/<ViewName>.vbhtml`

同样，一旦 MVC 框架测试某个位置并找到文件，搜索就会停止，并使用找到的视图来渲染对客户端的响应。

我在示例应用程序中没有使用区域，因此框架首先查找的位置将是`/Views/Example/Index.aspx`。请注意，类名中的`Controller`部分被省略了，因此在`ExampleController`中创建`ViewResult`会导致搜索名为`Example`的目录。

### 单元测试：渲染视图

要测试动作方法渲染的视图，你可以检查它返回的`ViewResult`对象。这并不完全相同（毕竟，你没有跟踪整个过程来检查最终生成的 HTML），但只要你对 MVC 框架的视图系统正常工作有合理的信心，这就足够了。我向测试项目添加了一个名为`ActionTests.cs`的新单元测试文件，用于存放本章的单元测试。

我想测试的第一种情况是动作方法选择特定视图时，如下所示：

```
...
public ViewResult Index() {
    return View("Homepage");
}
...
```



你可以通过读取 `ViewResult` 对象的 `ViewName` 属性来确定选择了哪个视图，如下面的测试方法所示。

```
using System.Web.Mvc;
using ControllersAndActions.Controllers;
using Microsoft.VisualStudio.TestTools.UnitTesting;

namespace ControllersAndActions.Tests {
    [TestClass]
    public class ActionTests {

        [TestMethod]
        public void ControllerTest() {

            // 准备 - 创建控制器
            ExampleController target = new ExampleController();

            // 操作 - 调用操作方法
            ViewResult result = target.Index();

            // 断言 - 检查结果
            Assert.AreEqual("Homepage", result.ViewName);
        }
    }
}
```

当测试选择默认视图的操作方法时，会出现一点细微的变化，如下所示：

```
...
public ViewResult Index() {
    return View();
}
...
```

在这种情况下，你需要接受视图名称的空字符串（`""`），如下所示：

```
...
Assert.AreEqual("", result.ViewName);
...
```

空字符串是 `ViewResult` 对象向 Razor 视图引擎发出的信号，表示已选择了与该操作方法关联的默认视图。

MVC 框架搜索视图的目录序列是**约定优于配置**的另一个例子。你无需向框架注册视图文件，只需将它们放在一组已知位置中的某一个，框架就能找到它们。我可以通过在调用 `View` 方法时省略要渲染的视图名称，将这一约定进一步推进，如清单 17-14 所示。

**清单 17-14**。在 `ExampleController.cs` 文件中创建 `ViewResult` 而不指定视图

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

MVC 框架假定我要渲染一个与操作方法同名的视图。这意味着清单 17-14 中对 `View` 方法的调用会启动对名为 `Index` 的视图的搜索。

![image](img/sq.jpg) **注意** MVC 框架实际上是从 `RouteData.Values["action"]` 值中获取操作方法名称的，我在第 15 章和第 16 章中将其作为路由系统的一部分进行了解释。如果你使用内置的路由类，操作方法名称和路由值将是相同的，但如果你实现了不遵循 MVC 框架约定的自定义路由类，情况可能并非如此。

`View` 方法有多个重载版本。它们对应于在创建的 `ViewResult` 对象上设置不同的属性。例如，你可以通过显式指定替代布局来覆盖视图使用的布局，如下所示：

```
...
public ViewResult Index() {
    return View("Index", "_AlternateLayoutPage");
}
...
```

## 通过路径指定视图

命名约定方法既方便又简单，但它确实限制了你可以渲染的视图。如果你想渲染一个特定的视图，可以通过提供显式路径并跳过搜索阶段来实现。以下是一个示例：

```
using System.Web.Mvc;

namespace ControllersAndActions.Controllers {

    public class ExampleController : Controller {

        public ViewResult Index() {

            return View("∼/Views/Other/Index.cshtml");
        }
    }
}
```

当你像这样指定视图时，路径必须以 `/` 或 `∼/` 开头，并包含文件扩展名（例如，包含 C# 代码的 Razor 视图的 `.cshtml`）。

如果你发现自己使用了这个功能，我建议你花点时间问问自己想要实现什么。如果你试图渲染属于另一个控制器的视图，那么更好的做法可能是将用户重定向到该控制器中的操作方法（参见本章后面的“重定向到操作方法”部分中的示例）。如果你试图绕过命名方案，因为它不适合你组织项目的方式，那么请参阅第 20 章，其中解释了如何实现自定义搜索顺序。

## 将数据从操作方法传递到视图

MVC 框架提供了多种不同的方式将数据从操作方法传递到视图，我将在以下各节中介绍。我会简要提及视图的主题，并在第 20 章中深入介绍。在本章中，我只讨论足以演示相关控制器功能的视图功能。

### 提供视图模型对象

你可以通过将对象作为参数传递给 `View` 方法来将其发送到视图，如清单 17-15 所示。

**清单 17-15**。在 `ExampleController.cs` 文件中指定视图模型对象

```
using System;
using System.Web.Mvc;

namespace ControllersAndActions.Controllers {

    public class ExampleController : Controller {

        public ViewResult Index() {
            DateTime date = DateTime.Now;
            return View(date);
        }
    }
}
```

我传递了一个 `DateTime` 对象作为视图模型，并且可以在视图中使用 Razor 的 `Model` 关键字访问该对象。为了演示 `Model` 关键字，我在 `Views/Example` 文件夹中添加了一个名为 `Index.cshtml` 的视图，其内容如清单 17-16 所示。

**清单 17-16**。在 `Index.cshtml` 文件中访问视图模型

```
@{
    ViewBag.Title = "Index";
}

<h2>Index</h2>

The day is: @(((DateTime)Model).DayOfWeek)
```

这是一个*无类型*或*弱类型*视图。视图对视图模型对象一无所知，并将其视为 `object` 的实例。为了获取 `DayOfWeek` 属性的值，我需要将对象强制转换为 `DateTime` 的实例。这虽然可行，但会导致视图混乱。我可以通过创建*强类型视图*来整理它，在强类型视图中，视图包含视图模型对象的类型详细信息，如清单 17-17 所示。

**清单 17-17**。为 `Index.cshtml` 文件添加强类型

```
@model DateTime
@{
    ViewBag.Title = "Index";
}

<h2>Index</h2>

The day is: @Model.DayOfWeek
```

我使用 Razor 的 `model` 关键字指定了视图模型类型。请注意，在指定模型类型时我使用小写的 `m`，而在读取值时使用大写的 `M`。这不仅有助于整理视图，而且 Visual Studio 还支持强类型视图的 IntelliSense，如图 17-3 所示。

![9781430265290_Fig17-03.jpg](img/9781430265290_Fig17-03.jpg)

图 17-3。强类型视图的 IntelliSense 支持

### 单元测试：视图模型对象

你可以通过 `ViewResult.ViewData.Model` 属性访问从操作方法传递到视图的视图模型对象。以下是针对清单 17-17 中操作方法的测试。你可以看到我使用了 `Assert.IsInstanceOfType` 方法来检查视图模型对象是否是 `DateTime` 的实例：

```
...
[TestMethod]
public void ViewSelectionTest() {

    // 准备 - 创建控制器
    ExampleController target = new ExampleController();

    // 操作 - 调用操作方法
    ViewResult result = target.Index();

    // 断言 - 检查结果
    Assert.AreEqual("", result.ViewName);
    Assert.IsInstanceOfType(result.ViewData.Model, typeof(System.DateTime));
}
...
```



我必须更改所检查视图的名称，以反映自上次向您展示的单元测试以来操作方法中的变化，如下所示：

```
...
[TestMethod]
public void ControllerTest() {

// Arrange - 创建控制器
    ExampleController target = new ExampleController();

// Act - 调用操作方法
    ViewResult result = target.Index();

// Assert - 检查结果
    Assert.AreEqual("", result.ViewName);
}
...
```

## 使用 View Bag 传递数据

我在第 2 章中介绍了 View Bag 功能。此功能允许您在动态对象上定义属性，并在视图中访问它们。动态对象通过 `Controller.ViewBag` 属性进行访问，如清单 17-18 所示。

**清单 17-18**。在 `ExampleController.cs` 文件中使用 View Bag 功能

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

我通过简单地给它们赋值，定义了名为 `Message` 和 `Date` 的 View Bag 属性。在此之前，这些属性并不存在，我也未做任何创建它们的准备。要在视图中读取数据，我只需获取在操作方法中设置的相同属性，如清单 17-19 所示。

**清单 17-19**。在 `Index.cshtml` 文件中从 `ViewBag` 读取数据

```
@{
    ViewBag.Title = "Index";
}

<h2>Index</h2>

The day is: @ViewBag.Date.DayOfWeek
<p />
The message is: @ViewBag.Message
```

与使用视图模型对象相比，`ViewBag` 的一个优势在于可以轻松地向视图发送多个对象。如果我只能使用视图模型，那么为了达到同样的效果，我需要创建一个包含 `string` 和 `DateTime` 成员的新类型。

在使用动态对象时，您可以在视图中输入任意序列的方法和属性调用，如下所示：

```
...
The day is: @ViewBag.Date.DayOfWeek.Blah.Blah.Blah
...
```

Visual Studio 无法为任何动态对象（包括 `ViewBag`）提供 IntelliSense 支持，并且像这样的错误直到视图被渲染时才会暴露出来。

## 单元测试：VIEWBAG

您可以通过 `ViewResult.ViewBag` 属性从 `ViewBag` 中读取值。以下测试方法针对的是清单 17-18 中的操作方法：

```
...
[TestMethod]
public void ControllerTest() {

// Arrange - 创建控制器
    ExampleController target = new ExampleController();

// Act - 调用操作方法
    ViewResult result = target.Index();

// Assert - 检查结果
    Assert.AreEqual("Hello", result.ViewBag.Message);
}
...
```

## 执行重定向

操作方法的一个常见结果不是直接产生任何输出，而是将用户的浏览器重定向到另一个 URL。大多数情况下，这个 URL 是应用程序中另一个生成您希望用户看到的输出的操作方法。

### POST/重定向/GET 模式

重定向最常用于处理 HTTP POST 请求的操作方法中。正如我在上一章中提到的，当您想要更改应用程序的状态时，会使用 POST 请求。如果在处理请求后直接返回 HTML，您将面临用户点击浏览器刷新按钮并再次重新提交表单的风险，从而导致意外和不期望的结果。

为了避免这个问题，您可以遵循称为 Post/Redirect/Get 的模式。在此模式中，您接收一个 POST 请求，处理它，然后重定向浏览器，以便浏览器对另一个 URL 发出 GET 请求。GET 请求不应修改应用程序的状态，因此任何对该请求的无意重新提交都不会引起问题。



当您执行重定向时，会向浏览器发送以下两种 HTTP 代码之一：

- 发送 HTTP 代码`302`，即*临时*重定向。这是最常用的重定向类型，在使用 Post/Redirect/Get 模式时，您需要发送此代码。
- 发送 HTTP 代码`301`，表示永久重定向。应谨慎使用此代码，因为它指示 HTTP 代码的接收者不再请求原始 URL，而是使用随重定向代码一起提供的新 URL。如果您不确定，请使用临时重定向；即发送代码`302`。

重定向到字面 URL

重定向浏览器最基本的方法是调用`Redirect`方法，该方法返回`RedirectResult`类的实例，如清单 17-20 所示。

***清单 17-20***。在`ExampleController.cs`文件中重定向到字面 URL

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

您想要重定向到的 URL 以字符串形式表示，并作为参数传递给`Redirect`方法。`Redirect`方法发送临时重定向。您可以使用`RedirectPermanent`方法发送永久重定向，如清单 17-21 所示。

***清单 17-21***。在`ExampleController.cs`文件中永久重定向到字面 URL

```
...
public RedirectResult Redirect() {
    return RedirectPermanent("/Example/Index");
}
...
```

![image](img/sq.jpg) **提示** 如果您愿意，可以使用`Redirect`方法的重载版本，该方法接受一个`bool`参数，用于指定重定向是否为永久性的。

单元测试：字面重定向

字面重定向易于测试。您可以使用`RedirectResult`类的`Url`和`Permanent`属性读取 URL，并测试重定向是永久性的还是临时性的。以下是针对清单 17-21 中所示重定向的测试方法：

```
...
[TestMethod]
public void ControllerTest() {

// Arrange - create the controller
    ExampleController target = new ExampleController();

// Act - call the action method
    RedirectResult result = target.Redirect();

// Assert - check the result
    Assert.IsTrue(result.Permanent);
    Assert.AreEqual("/Example/Index", result.Url);
}
...
```

请注意，我已更新测试，以便在调用操作方法时接收`RedirectResult`。

重定向到路由系统 URL

如果您要将用户重定向到应用程序的不同部分，则需要确保发送的 URL 在您的 URL 架构中有效。使用字面 URL 进行重定向的问题在于，路由架构的任何更改都意味着您需要遍历代码并更新 URL。幸运的是，您可以使用`RedirectToRoute`方法通过路由系统生成有效的 URL，该方法会创建`RedirectToRouteResult`的实例，如清单 17-22 所示。

***清单 17-22***。在`ExampleController.cs`文件中重定向到路由系统 URL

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



`RedirectToRoute`方法会发出临时重定向。对于永久重定向，请使用`RedirectToRoutePermanent`方法。这两个方法都接受一个匿名类型，其属性会被传递给路由系统以生成 URL。关于此过程的更多细节，请参阅第 15 章和第 16 章。

![image](img/sq.jpg) **提示** 请注意，`RedirectToRoute`方法返回一个`RedirectToRouteResult`对象，并且我已更新了操作方法以返回此类型。

## 单元测试：路由重定向

以下是清单 17-22 中操作方法的单元测试：

```
...
[TestMethod]
public void ControllerTest() {

// Arrange - create the controller
    ExampleController target = new ExampleController();

// Act - call the action method
    RedirectToRouteResult result = target.Redirect();

// Assert - check the result
    Assert.IsFalse(result.Permanent);
    Assert.AreEqual("Example", result.RouteValues["controller"]);
    Assert.AreEqual("Index", result.RouteValues["action"]);
    Assert.AreEqual("MyID", result.RouteValues["ID"]);
}
...
```

您可以看到，我通过检查`RedirectToRouteResult`对象提供的路由信息间接测试了结果，这意味着我不必解析 URL。

## 重定向到操作方法

您可以通过使用`RedirectToAction`方法（用于临时重定向）或`RedirectToActionPermanent`方法（用于永久重定向）更优雅地重定向到操作方法。这些方法只是`RedirectToRoute`方法的包装器，允许您指定操作方法和控制器的值，而无需创建匿名类型，如清单 17-23 所示。

***清单 17-23***。在`ExampleController.cs`文件中使用`RedirectToAction`方法进行重定向

```
...
public RedirectToRouteResult Redirect() {
    return RedirectToAction("Index");
}
...
```

如果您只指定一个操作方法，则假定您引用的是当前控制器中的操作方法。如果您想重定向到另一个控制器，则需要将名称作为参数提供，如下所示：

```
...
public RedirectToRouteResult Redirect() {
    return RedirectToAction("Index", "Basic");
}
...
```

还有其他重载版本可用于提供 URL 生成的附加值。这些值使用匿名类型表示，这确实会削弱便捷方法的目的，但仍可以使您的代码更易于阅读。

![image](img/sq.jpg) **注意** 您为操作方法和控制器提供的值在传递给路由系统之前不会被验证。您有责任确保您指定的目标实际存在。

## 跨重定向保留数据

重定向会导致浏览器提交一个全新的 HTTP 请求，这意味着您无法访问原始请求的详细信息。如果您想将数据从一个请求传递到下一个请求，可以使用 TempData 功能。

`TempData`类似于 Session 数据，不同之处在于`TempData`值在读取时会被标记为删除，并在请求处理完成后被移除。这对于希望在重定向过程中持久化的短期数据来说是一种理想的安排。以下是一个使用`RedirectToAction`方法的操作方法中的简单示例：

```
...
public RedirectToRouteResult RedirectToRoute() {
    TempData["Message"] = "Hello";
    TempData["Date"] = DateTime.Now;
    return RedirectToAction("Index");
}
...
```

当此方法处理请求时，它会在`TempData`集合中设置值，然后将用户的浏览器重定向到同一控制器中的`Index`操作方法。您可以在目标操作方法中读取`TempData`值，然后将它们传递给视图，如下所示：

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
The day is: @(((DateTime) TempData["Date"]).DayOfWeek)
<p />
The message is: @TempData["Message"]
```

在视图中读取值意味着您不需要在操作方法中使用 ViewBag 功能。但是，您必须将`TempData`结果转换为适当的类型。

您可以使用`Peek`方法从`TempData`中获取值而不标记为删除，如下所示：

```
...
DateTime time = (DateTime)TempData.Peek("Date");
...
```

您可以使用`Keep`方法保留一个否则会被删除的值，如下所示：

```
...
TempData.Keep("Date");
...
```

`Keep`方法并不能永久保护一个值。如果该值再次被读取，它将再次被标记为删除。如果您想存储项目以便在请求处理时不被删除，请改用 Session 数据。

## 返回错误和 HTTP 代码

我将介绍的最后一种内置`ActionResult`类可用于向客户端发送特定的错误消息和 HTTP 结果代码。大多数应用程序不需要这些功能，因为 MVC 框架会自动生成这类结果。但是，如果您需要更直接地控制发送给客户端的响应，它们会很有用。

### 发送特定的 HTTP 结果代码

您可以使用`HttpStatusCodeResult`类向浏览器发送特定的 HTTP 状态码。没有用于此的控制器辅助方法，因此您必须直接实例化该类，如清单 17-24 所示。

***清单 17-24***。在`ExampleController.cs`文件中发送特定的状态码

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
            return RedirectToAction("Index");
        }

public HttpStatusCodeResult StatusCode() {
            return new HttpStatusCodeResult(404, "URL cannot be serviced");
        }
    }
}
```

`HttpStatusCodeResult`的构造函数参数是数字状态码和一个可选的描述性消息。在清单中，我返回了代码 404，表示请求的资源不存在。

### 发送 404 结果

我可以使用更方便的`HttpNotFoundResult`类实现与清单 17-24 相同的效果，该类派生自`HttpStatusCodeResult`，并且可以使用控制器的`HttpNotFound`便捷方法创建，如清单 17-25 所示。

***清单 17-25***。在`ExampleController.cs`文件中生成 404 结果

```
...
public HttpStatusCodeResult StatusCode() {
    return HttpNotFound();
}
...
```

### 发送 401 结果

另一个特定 HTTP 状态码的包装类是`HttpUnauthorizedResult`，它返回 401 代码，用于指示请求未经授权。清单 17-26 提供了一个演示。

***清单 17-26***。在`ExampleController.cs`文件中生成 401 结果

```
...
public HttpStatusCodeResult StatusCode() {
    return new HttpUnauthorizedResult();
}
...
```

`Controller`类中没有用于创建`HttpUnauthorizedResult`实例的辅助方法，因此您必须直接创建。返回此类的实例的效果通常是将用户重定向到身份验证页面，如您在第 12 章中所见。

## 单元测试：HTTP 状态码



### `HttpStatusCodeResult` 类

`HttpStatusCodeResult` 类遵循了你在其他结果类型中见过的模式，并通过一组属性来公开其状态。在本例中，`StatusCode` 属性返回数字形式的 HTTP 状态码，而 `StatusDescription` 属性则返回相关的描述性字符串。以下测试方法针对的是 清单 17-26 中的操作方法：

```
[TestMethod]
public void ControllerTest() {

    // 安排 - 创建控制器
    ExampleController target = new ExampleController();

    // 操作 - 调用操作方法
    HttpStatusCodeResult result = target.StatusCode();

    // 断言 - 检查结果
    Assert.AreEqual(401, result.StatusCode);
}
```

## 总结

控制器是 MVC 设计模式中的关键构建块之一。在本章中，你了解了如何通过实现 `IController` 接口来创建“原始”控制器，以及如何通过派生自 `Controller` 类来创建更便捷的控制器。你看到了操作方法在 MVC 框架控制器中所扮演的角色，以及它们如何简化单元测试。我向你展示了从操作方法接收输入和生成输出的不同方式，并演示了不同类型的 `ActionResult`，这些类型使得这一过程既简单又灵活。在下一章中，我将深入探讨控制器基础设施，向你展示*筛选器*功能，该功能会改变请求的处理方式。

