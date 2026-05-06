# 视图

在第 12 章中，您看到了操作方法如何返回`ActionResult`对象。如您所学，最常用的操作结果是`ViewResult`，它会导致视图被渲染并返回给客户端。

您已经在许多示例中看到视图的使用，因此您大致了解它们的作用。在本章中，我们将聚焦并澄清这些知识。我们将首先向您展示 MVC 框架如何使用*视图引擎*处理`ViewResult`，包括演示如何创建自定义视图引擎。

接下来，我们将描述有效使用内置 Razor 视图引擎的技术。然后，我们将介绍如何创建和使用分部视图、子操作和 Razor 节。这些都是有效进行 MVC 开发的基本主题。

### 创建自定义视图引擎

我们将从深入探讨开始本章。我们将创建一个自定义视图引擎。对于大多数项目，您不需要这样做。MVC 框架包含两个功能完善且广为人知的内置视图引擎：

- Razor 引擎，我们在本书中一直使用它，是在 MVC 版本 3 中引入的。它具有简单优雅的语法，我们在第 5 章中描述过。
- 传统的 ASPX 引擎（也称为 Web Forms 视图引擎）使用 ASP.NET Web Forms 的`<%...%>`标签语法。该引擎用于维护与旧版 MVC 应用程序的兼容性。

创建自定义视图引擎的价值在于演示请求处理管道的工作原理，并完善您对 MVC 框架如何运作的了解。这包括理解视图引擎在将`ViewResult`转换为对客户端的响应方面拥有多大的自由度。

视图引擎实现`IViewEngine`接口，如清单 15-1 所示。

*清单 15-1. `IViewEngine`接口*

```csharp
namespace System.Web.Mvc {

public interface IViewEngine {

ViewEngineResult FindView(ControllerContext controllerContext, string viewName,

string masterName, bool useCache);

ViewEngineResult FindPartialView(ControllerContext controllerContext,

string partialViewName, bool useCache);

void ReleaseView(ControllerContext controllerContext, IView view);

}

}
```

视图引擎的作用是将对视图的请求转换为`ViewEngineResult`对象。接口中的前两个方法`FindView`和`FindPartialView`接收描述请求和处理它的控制器（一个`ControllerContext`对象）、视图名称及其布局，以及是否允许视图引擎重用其缓存中先前结果的参数。当处理`ViewResult`时会调用这些方法。最后一个方法`ReleaseView`在不再需要视图时被调用。

> **注意** MVC 框架对视图引擎的支持由`ControllerActionInvoker`类实现，该类是`IActionInvoker`接口的内置实现，如第 14 章所述。如果您实现了自己的操作调用器或控制器工厂，您将无法自动访问视图引擎功能。

`ViewEngineResult`类允许视图引擎在请求视图时向 MVC 框架做出响应。您通过选择两个构造函数之一来表达结果。如果您的视图引擎能够为请求提供视图，则使用此构造函数创建`ViewEngineResult`：`public ViewEngineResult(IView view, IViewEngine viewEngine)`

此构造函数的参数是`IView`接口的实现和一个视图引擎（以便稍后可以调用`ReleaseView`方法）。

如果您的视图引擎无法为请求提供视图，则使用此构造函数：`public ViewEngineResult(IEnumerable<string> searchedLocations)`

此版本的参数是一个枚举，列出了为查找视图而搜索过的位置。如果找不到视图，此信息将显示给用户，我们稍后将演示。

> **注意** 如果您认为`ViewEngineResult`类有点笨拙，您并不孤单。使用类构造函数的不同版本来表达结果是一种奇怪的方法，并且与 MVC 框架设计的其余部分不太契合。我们不知道设计者为什么采用这种方法，但遗憾的是，我们不得不接受它——至少在框架的当前版本中是这样。

视图引擎系统的最后一个构建块是`IView`接口，如清单 15-2 所示。

*清单 15-2. `IView`接口*

```csharp
namespace System.Web.Mvc {

using System.IO;

public interface IView {

void Render(ViewContext viewContext, TextWriter writer);

}

}
```

我们将`IView`实现传递给`ViewEngineResult`对象的构造函数，然后该对象从我们的视图引擎方法中返回。MVC 框架调用`Render`方法。`ViewContext`参数为我们提供有关客户端请求和操作方法输出的信息。`TextWriter`参数用于将输出写入客户端。



正如我们之前所说，了解 `IViewEngine`、`IView` 和 `ViewEngineResult` 如何协同工作的最简单方法就是创建一个视图引擎。我们将创建一个简单的视图引擎，它只返回一种视图。该视图将渲染一个结果，其中包含有关请求的信息以及由操作方法生成的视图数据。这种方法让我们能够演示视图引擎的工作方式，而无需深入解析视图模板。

### 创建自定义 `IView`

我们将从创建 `IView` 的实现开始。这个类将负责生成对客户端的响应，如清单 15-3 所示。

*清单 15-3. 自定义 `IView` 实现*

```
using System.IO;
using System.Web.Mvc;

namespace Views.Infrastructure.CustomViewEngine {

    public class DebugDataView : IView {

        public void Render(ViewContext viewContext, TextWriter writer) {

            Write(writer, "---Routing Data---");
            foreach (string key in viewContext.RouteData.Values.Keys) {
                Write(writer, "Key: {0}, Value: {1}",
                    key, viewContext.RouteData.Values[key]);
            }

            Write(writer, "---View Data---");
            foreach (string key in viewContext.ViewData.Keys) {
                Write(writer, "Key: {0}, Value: {1}", key,
                    viewContext.ViewData[key]);
            }
        }

        private void Write(TextWriter writer, string template, params object[] values) {
            writer.Write(string.Format(template, values) + "<p/>");
        }
    }
}
```

此视图演示了 `Render` 方法两个参数的使用：我们从 `ViewContext` 中获取值，并使用 `TextWriter` 将响应写入客户端。

### 创建 `IViewEngine` 实现

请记住，视图引擎的目的是生成一个 `ViewEngineResult` 对象，该对象包含一个 `IView` 或一个已搜索过合适视图的位置列表。现在我们有了一个可用的 `IView` 实现，就可以创建视图引擎了，如清单 15-4 所示。

*清单 15-4. 自定义 `IViewEngine` 实现*

```
using System.Web.Mvc;

namespace Views.Infrastructure.CustomViewEngine {

    public class DebugDataViewEngine : IViewEngine {

        public ViewEngineResult FindView(ControllerContext controllerContext,
            string viewName, string masterName, bool useCache) {

            if (viewName == "DebugData") {
                return new ViewEngineResult(new DebugDataView(), this);
            } else {
                return new ViewEngineResult(new string[] { "Debug Data View Engine" });
            }
        }

        public ViewEngineResult FindPartialView(ControllerContext controllerContext,
            string partialViewName, bool useCache) {
            return new ViewEngineResult(new string[] { "Debug Data View Engine" });
        }

        public void ReleaseView(ControllerContext controllerContext, IView view) {
            // 不做任何操作
        }
    }
}
```

我们只支持一个名为 `DebugData` 的视图。当收到对该视图的请求时，我们将返回 `IView` 实现的一个新实例，如下所示：

```
return new ViewEngineResult(new DebugDataView(), this);
```

如果我们要实现一个更严肃的视图引擎，我们会利用这个机会搜索模板，同时考虑布局和提供的缓存设置。就目前而言，我们这个简单的示例只需要创建一个 `DebugDataView` 类的新实例。如果收到对 `DebugData` 之外的其他视图的请求，我们会返回一个 `ViewEngineResult`，如下所示：

```
return new ViewEngineResult(new string[] { "Debug Data View Engine" });
```

`IViewEngine` 接口假定视图引擎有需要查找视图的位置。这是一个合理的假设，因为视图通常是存储在项目中的模板文件。在我们的例子中，我们没有地方可找，所以只返回一个虚拟位置。

我们的自定义视图引擎不支持分部视图，因此我们从 `FindPartialView` 方法返回一个结果，表明我们没有可提供的视图。我们将在本章后面回到分部视图以及它们在 Razor 引擎中如何处理的话题。我们没有实现 `ReleaseView` 方法，因为我们的 `IView` 实现中没有任何需要释放的资源，而这正是此方法的通常用途。

### 注册自定义视图引擎

注册自定义视图引擎有几种不同的方法。第一种是在 `Global.asax` 的 `Application_Start` 方法中进行注册，如清单 15-5 所示。

*清单 15-5. 使用 `Global.asax` 注册自定义视图引擎*

```
protected void Application_Start() {
    AreaRegistration.RegisterAllAreas();
    ViewEngines.Engines.Add(new DebugDataViewEngine());
    RegisterGlobalFilters(GlobalFilters.Filters);
    RegisterRoutes(RouteTable.Routes);
}
```

静态的 `ViewEngines.Engines` 集合包含应用程序中已安装的视图引擎集。MVC 框架支持在单个应用程序中安装多个引擎的概念。当处理 `ViewResult` 时，操作调用器会获取已安装的视图引擎集，并依次调用它们的 `FindView` 方法。

一旦操作调用器收到一个包含 `IView` 的 `ViewEngineResult` 对象，它就会停止调用 `FindView` 方法。这意味着，如果有两个或更多引擎能够处理对同一视图名称的请求，那么引擎添加到 `ViewEngines.Engines` 集合的顺序就很重要。如果你希望你的视图优先，可以将其插入到集合的开头，如下所示：

```
ViewEngines.Engines.Insert(0, new DebugDataViewEngine());
```

另一种方法是使用应用程序范围的依赖解析器。当应用程序启动时，依赖解析器会被要求提供任何可用的 `IViewEngine` 接口实现。如果我们使用第 10 章中介绍的 `NinjectDependencyResolver` 类，我们可以在该类的 `AddBindings` 方法中注册视图引擎，如下所示：

```
private void AddBindings() {
    // 在此处放置绑定
    Bind<IViewEngine>().To<DebugDataViewEngine>();
}
```

使用这种方法时，你无法控制视图引擎的处理顺序，因此如果你担心视图引擎之间会相互竞争，最好使用 `ViewEngines.Engines` 集合。

现在我们可以测试我们的视图引擎了。我们创建了一个包含 `HomeController` 类的项目，并定义了 `Index` 操作方法，如下所示：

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
    }
}
```

重要的部分是操作方法使用 `View` 方法返回一个指定了 `DebugData` 视图的 `ViewResult`。如果你运行应用程序，Visual Studio 创建的默认路由将调用我们的操作方法，这将导致我们的视图引擎被使用。结果如图 15-1 所示。

*图 15-1. 自定义视图引擎的输出*

这是我们能够处理的视图的 `FindView` 方法被调用的结果。如果我们更改 `Index` 方法，使 `ViewResult` 请求一个所有已安装视图引擎都无法响应的视图，就可以看到虚拟位置的效果，如下所示：

```
return View("No_Such_View");
```

当我们运行应用程序时，操作调用器会遍历每个可用的视图引擎并调用其 `FindView` 方法。它们都无法处理此请求，并且每个引擎都会返回它们查找过的位置集合。你可以在图 15-2 中看到这种效果。

*图 15-2. 当没有视图引擎能处理请求时的错误*



### 你以前见过这个错误

当然，你以前见过这个错误，但请注意，我们添加的虚拟位置已被列入错误报告中包含的位置列表。

### 使用第三方视图引擎

除了 MVC 框架内置的视图引擎外，还有许多其他视图引擎可用。

幸运的是，它们的功能都比我们在本章中创建的引擎丰富得多。

最流行的四个第三方视图引擎是 `Spark`、`NHaml`、`Brail` 和 `NVelocity`。其中一些是从其他语言或 Web 平台移植过来的视图引擎。`NVelocity` 是 Java Apache Velocity 模板引擎的移植版本，而 `NHaml` 是 Ruby on Rails Haml 引擎的移植版本。最流行的 `Spark` 特别有趣，因为它允许在 HTML 元素的流程中表达编程逻辑，这可以使模板更具可读性。

我们没有花太多时间使用这些替代引擎，但我们认识一些优秀的程序员，他们非常推崇这些引擎。如果你的项目不需要 `Razor` 或 `ASPX` 引擎，你或许能在这些其他引擎中找到你需要的。

## 第 15 章：视图

### 使用 Razor 引擎

在上一节中，我们通过仅实现两个接口就创建了一个自定义视图引擎。诚然，我们最终得到的是一个非常简单且生成视图非常丑陋的引擎，但你看到了 MVC 可扩展性的概念是如何贯穿整个请求处理管道的。

视图引擎的复杂性来自于视图模板系统，该系统包含代码片段、支持布局，并且会编译以优化性能。在我们简单的自定义视图引擎中，我们没有做这些事情，而且也不需要做，因为 `Razor` 引擎为我们处理了所有这些。几乎所有 MVC 应用程序所需的功能都可以在 `Razor` 中找到。只有极少数项目需要费心去创建自定义视图引擎。

提醒一下，`Razor` 是 MVC 3 引入的视图引擎，它取代了之前的视图引擎（称为 `ASPX` 或 Web Forms 引擎）。你仍然可以使用 `ASPX` 视图引擎，微软也没有表示要弃用该引擎，但我们的感觉是，MVC 中视图引擎的未来显然是 `Razor`。

我们在第 5 章中向你介绍了新的 `Razor` 语法基础。在本章中，我们将向你展示如何应用该语法和其他功能来创建和渲染 `Razor` 视图。你还将学习如何自定义 `Razor` 引擎。

### 理解 Razor 视图渲染

`Razor` 视图引擎会编译应用程序中的视图以提高性能。视图被转换为 C# 类，然后进行编译，这就是为什么你能如此轻松地包含 C# 代码片段。查看 `Razor` 视图生成的源代码很有启发性，因为它有助于将许多 `Razor` 功能置于上下文中理解。清单 15-6 展示了一个简单的 `Razor` 视图，该视图将一个字符串数组作为视图模型对象。

**清单 15-6. 一个简单的 Razor 视图**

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

MVC 应用程序中的视图在应用程序启动之前不会被编译，因此要查看 `Razor` 创建的类，你需要启动应用程序并导航到一个操作方法。

任何操作方法都可以，因为对 MVC 应用程序的初始请求会触发视图编译过程。

方便的是，生成的类会作为 C# 代码文件写入磁盘，然后进行编译，这意味着你可以看到代表视图的 C# 语句。你可以在 Windows 7 的 `c:\Users\yourLoginName\AppData\Local\Temp\Temporary ASP.NET Files` 目录下，或你操作系统版本和安装位置对应的文件夹中找到这些生成的文件。



### 查找生成的代码文件

要查找为特定视图生成的代码文件，需要一番摸索。通常会有许多名称晦涩的文件夹，而且 `.cs` 文件的名称与其包含的类名并不对应。例如，我们在 `root\83e9350c\e84cb4ce` 文件夹下的 `App_Web_gvaxronl.1.cs` 文件中，找到了清单 15-6 中视图的生成类。为了便于阅读，我们对系统中的类进行了整理，如清单 15-7 所示。

*清单 15-7. Razor 视图生成的 C# 类*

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

using System.Web.Routing;

public class _Page_Views_Home_Index_cshtml : System.Web.Mvc.WebViewPage<string[]> {

public _Page_Views_Home_Index_cshtml() {

}

public override void Execute() {

WriteLiteral("\r\n");

ViewBag.Title = "Index";

WriteLiteral("\r\nThis is a list of fruit names:\r\n\r\n");

foreach (string name in Model) {

WriteLiteral(" <span><b>");

Write(name);

WriteLiteral("</b></span>\r\n");

}

}

}

}
```

首先，请注意该类派生自 `WebViewPage<T>`，其中 `T` 是模型类型。这就是强类型视图的处理方式。同时注意生成的类名。你可以看到视图文件的路径是如何编码到类名中的。这就是 Razor 将视图请求映射到已编译类实例的方式。

在 `Execute` 方法中，你可以看到视图中的语句和元素是如何被处理的。我们以 `@` 符号为前缀的代码片段直接以 C# 语句的形式呈现。

HTML 元素通过 `WriteLiteral` 方法处理，该方法按原样将参数内容写入结果。这与 `Write` 方法相反，后者用于 C# 变量，并对字符串值进行编码，使其在 HTML 页面中使用时安全。

`Write` 和 `WriteLiteral` 方法都将内容写入 `TextWriter` 对象。这与传递给 `IView.Render` 方法的对象相同，你在本章开头已经看到过。编译后的 Razor 视图的目标是生成静态和动态内容，并通过 `TextWriter` 将其发送到客户端。在本章后面介绍 HTML 辅助方法时，记住这一点会很有用。

### 向 Razor 视图添加依赖注入

MVC 请求处理管道的每个部分都支持 DI，Razor 视图引擎也不例外。然而，其技术与我们之前展示的不同，因为我们跨越了类与视图之间的界限。

假设我们有一个用于简单计算器功能的接口，该功能将对两个数值求和。我们的接口名为 `ICalculator`，如清单 15-8 所示。

*清单 15-8. ICalculator 接口*

```
namespace Views.Models {

public interface ICalculator {

int Sum(int x, int y);

}

}
```

如果我们希望视图能够使用 `ICalculator` 接口并注入其实现，那么我们需要创建一个派生自 `WebViewPage` 的抽象类，如清单 15-9 所示。

*清单 15-9. 从 WebViewPage 派生一个类*

```
using System.Web.Mvc;
using Ninject;

namespace Views.Models.ViewClasses {

public abstract class CalculatorView : WebViewPage {

[Inject]

public ICalculator Calulator { get; set; }

}

}
```

支持 DI 的最简单方法是使用*属性注入*，即我们的 DI 容器将依赖项注入到属性中，而不是构造函数中。为此，我们必须使用 `Inject` 属性来标注要注入的属性，如清单所示。要在视图中利用这一点，我们使用 Razor 的 `inherits` 元素，如清单 15-10 所示。

*清单 15-10. 在 Razor 视图中指定继承关系*

```
@inherits Views.Models.ViewClasses.CalculatorView

@{

ViewBag.Title = "Calculate";

}
```



### 计算

`@ViewBag.X` 和 `@ViewBag.Y` 的计算结果为 `@Calulator.Sum(ViewBag.X, ViewBag.Y)`。我们可以使用 `@inherits` 来指定在清单 15-7 中创建的基类。这使我们能够访问 `Calculator` 属性，进而获取 `ICalculator` 接口的实现，整个过程无需在视图和 `ICalculator` 实现之间建立依赖关系。

`inherits` 标签的作用是更改生成类的基类。清单 15-10 中 `inherits` 标签的效果是，视图的生成类定义如下：

```
public class _Page_Views_Home_Calculate_cshtml : Views.Models.ViewClasses.CalculatorView {
...
}
```

由于我们的生成类现在派生自抽象类，因此可以访问我们定义的 `Calculator` 属性。剩下的工作就是将 `ICalculator` 接口的实现注册到依赖项解析器中，以便 Ninject 能够用于创建视图类，并有机会执行属性注入。我们在 `NinjectDependencyResolver` 类的 `AddBindings` 方法中完成此操作，如下所示：

```
private void AddBindings() {
    // 在此处放置绑定
    Bind<ICalculator>().To<SimpleCalculator>();
}
```

就这样，我们为 Razor 视图实现了依赖注入。

### 配置视图搜索位置

Razor 视图引擎在查找视图时遵循 MVC 框架早期版本建立的约定。例如，如果你请求与 `Home` 控制器关联的 `Index` 视图，Razor 会查找以下视图列表：

- `~/Views/Home/Index.cshtml`
- `~/Views/Home/Index.vbhtml`
- `~/Views/Shared/Index.cshtml`
- `~/Views/Shared/Index.vbhtml`

如你所知，Razor 实际上并不是在磁盘上查找视图文件，因为它们已经被编译成 C# 类。Razor 查找的是代表这些视图的编译类。`.cshtml` 文件是包含 C# 语句（我们正在使用的类型）的模板，而 `.vbhtml` 文件包含 Visual Basic 语句。

你可以通过创建 `RazorViewEngine` 的子类来更改 Razor 搜索的视图文件。这个类是 Razor 的 `IViewEngine` 实现。它构建在一系列基类之上，这些基类定义了一组属性，用于确定搜索哪些视图文件。这些属性在表 15-1 中描述。

*表 15-1. Razor 视图引擎搜索属性*

| 属性 | 描述 | 默认值 |
| --- | --- | --- |
| `ViewLocationFormats` | 查找视图、分部视图和布局的位置 | `"~/Views/{1}/{0}.cshtml"`, `"~/Views/{1}/{0}.vbhtml"`, `"~/Views/Shared/{0}.cshtml"`, `"~/Views/Shared/{0}.vbhtml"` |
| `MasterLocationFormats` | （同上） | （同上） |
| `PartialViewLocationFormats` | （同上） | （同上） |
| `AreaViewLocationFormats` | 查找区域视图、分部视图和布局的位置 | `"~/Areas/{2}/Views/{1}/{0}.cshtml"`, `"~/Areas/{2}/Views/{1}/{0}.vbhtml"`, `"~/Areas/{2}/Views/Shared/{0}.cshtml"`, `"~/Areas/{2}/Views/Shared/{0}.vbhtml"` |
| `AreaMasterLocationFormats` | （同上） | （同上） |
| `AreaPartialViewLocationFormats` | （同上） | （同上） |

这些属性在 Razor 引入之前就已存在，这就是为什么每组三个属性具有相同的值。每个属性都是一个字符串数组，使用复合字符串格式表示法表示。以下是占位符对应的参数值：

- `{0}` 表示视图的名称。
- `{1}` 表示控制器的名称。
- `{2}` 表示区域的名称。

要更改搜索位置，你需要创建一个派生自 `RazorViewEngine` 的新类，并更改表 15-1 中描述的一个或多个属性的值。清单 15-11 演示了一个替换视图引擎，它更改了用于共享视图的文件夹名称，并且只查找 C# Razor 模板（具有 `.cshtml` 文件扩展名）。

*清单 15-11. 更改 Razor 视图引擎中的搜索位置*

```
using System.Web.Mvc;

namespace Views.Infrastructure {
    public class CustomRazorViewEngine : RazorViewEngine {
        public CustomRazorViewEngine() {
            ViewLocationFormats = new string[] {
                "~/Views/{1}/{0}.cshtml",
                "~/Views/Common/{0}.cshtml"
            };
        }
    }
}
```

我们为 `ViewLocationFormats` 设置了一个新值。我们的新数组只包含 `.cshtml` 文件的条目。此外，我们将查找共享视图的位置更改为 `Views/Common`，而不是 `Views/Shared`。

我们使用 `Global.asax` 的 `Application_Start` 方法中的 `ViewEngines.Engines` 集合注册派生的视图引擎，如下所示：

```
protected void Application_Start() {
    AreaRegistration.RegisterAllAreas();
    ViewEngines.Engines.Clear();
    ViewEngines.Engines.Add(new CustomRazorViewEngine());
    RegisterGlobalFilters(GlobalFilters.Filters);
    RegisterRoutes(RouteTable.Routes);
}
```

请记住，操作调用器会依次访问每个视图引擎，以查看是否可以找到视图。当我们能够将视图添加到集合中时，它已经包含了标准的 Razor 视图引擎。为了避免与该实现冲突，我们调用 `Clear` 方法移除可能已注册的任何其他视图引擎，然后调用 `Add` 方法注册我们的自定义实现。

### 向 Razor 视图添加动态内容

视图的全部目的是允许你将领域模型的部分内容呈现为用户界面。为此，你需要能够向视图添加*动态内容*。动态内容在运行时生成，并且每个请求都可能不同。这与*静态内容*（例如 HTML）相反，静态内容是在编写应用程序时创建的，并且每个请求都相同。

你可以通过表 15-2 中描述的四种方式向视图添加动态内容。

*表 15-2. 向视图添加动态内容*

| 技术 | 使用时机 |
| --- | --- |
| 内联代码 | 用于小型、自包含的视图逻辑片段，例如 `if` 和 `foreach` 语句。这是在视图中创建动态内容的基本工具，其他一些方法都建立在此之上。 |
| HTML 辅助方法 | 用于生成单个 HTML 元素或少量元素集合，通常基于视图模型或视图数据值。MVC 框架包含许多有用的 HTML 辅助方法，并且很容易创建自己的方法。正如我们将在本章后面展示的，任何返回 `MvcHtmlString` 对象的方法都可以是 HTML 辅助方法。 |
| 分部视图 | 用于在视图之间共享视图标记的子部分。分部视图可以包含内联代码、HTML 辅助方法以及对其他分部视图的引用。分部视图不调用操作方法，因此不能用于执行业务逻辑。 |
| 子操作 | 用于创建需要包含业务逻辑的可重用 UI 控件或小部件。使用子操作时，它会调用操作方法，呈现视图，并将结果注入响应流。 |

### 使用内联代码

生成动态内容最简单、最直接的方法是使用内联代码——一个或多个以 `@` 符号为前缀的 C# 语句。这是 Razor 视图引擎的核心，我们在本书中到目前为止的几乎所有示例中都使用了这种技术。

第 5 章涵盖了 Razor 语法，我们不会在本章重复这些信息。相反，我们将演示一些高级功能，既然我们已经解释了关于请求处理和视图引擎的更多细节，这些功能现在会更有意义。

**内联代码与关注点分离**

如果你是从 ASP.NET Web Forms 转到 MVC 框架，可能会想知道为什么我们如此热衷于内联代码。毕竟，Web Forms 的约定是尽可能多地将代码放在代码隐藏文件中。这很容易让人困惑，尤其是因为依赖代码隐藏文件的原因通常是为了保持关注点分离。



### 这种差异源于 ASP.NET MVC 与 ASP.NET Web Forms 在哪些关注点应被分离以及分界线应划在何处上持有不同理念。

Web Forms 将*声明式* *标记*与*过程式逻辑*相分离。ASPX 文件包含标记，而代码隐藏文件包含逻辑。相比之下，MVC 框架将*表示逻辑*与*应用程序逻辑*相分离。控制器和领域模型负责应用程序逻辑与领域逻辑，而视图则包含表示逻辑。因此，MVC 视图中的内联代码能够很好地契合 MVC 架构框架。Razor 语法使得创建可维护且可扩展的视图变得容易，这些视图能将领域模型实体转化为 UI 组件。

话虽如此，内联代码功能的灵活性也容易模糊应用程序各组件之间的界限，并导致关注点分离被破坏。需要一定程度的自律，才能以符合 MVC 设计模式的方式维持有效的关注点分离。我们建议，在刚开始使用 MVC 框架时，你应专注于理解可用的特性和功能。随着经验日益丰富，你将逐渐培养出对视图与其他 MVC 组件之间自然职责划分的直觉。

### 将命名空间导入视图

Razor 视图在编译时会附带一组针对常用命名空间的 `using` 语句，这样你在使用常用类时就无需指定命名空间。你可以在本章前面展示的清单 15-7 中看到这些被导入的命名空间集合。遗憾的是，这个命名空间列表并不包含我们项目中可能用到的那些。清单 15-12 展示了一个引用不在该列表中的类的示例。

*清单 15-12. 通过完全限定名称引用类*

```
@{
    ViewBag.Title = "Index";
}

这里有一些数据：@DynamicData.Infrastructure.MyUtility.GetUsefulData()
```

在此示例中，我们有一个名为 `MyUtility` 的类，它有一个我们想从视图中调用的方法 `GetUsefulData`。我们通过其完全限定名称来引用该类，因为包含该类的命名空间 `DynamicData.Infrastructure` 并不在视图编译时自动添加到生成类的命名空间之列。

像这样输入所有命名空间元素会变得繁琐，并且会使视图更难阅读。幸运的是，我们可以向由视图生成的类中添加 `using` 语句，如下面各节所述。

### 向视图添加 `@using` 标签

导入命名空间最简单的方法是在 Razor 视图中使用 `@using` 标签。其工作方式与常规的 C# `using` 语句类似。清单 15-13 对此进行了说明。

*清单 15-13. 向视图添加 `@using` 标签*

```
@using DynamicData.Infrastructure

@{
    ViewBag.Title = "Index";
}

这里有一些数据：@MyUtility.GetUsefulData()
```

当视图被编译时，我们指定的命名空间会通过一条 C# `using` 语句被导入。这允许你引用诸如本示例中的 `MyUtility` 等类，而无需用命名空间来限定类名。

### 将命名空间添加到 `Web.config`

`@using` 标签仅影响一个视图。如果你想将某个命名空间导入到项目中的所有视图，可以将该命名空间添加到 `Views/Web.config` 文件中，如清单 15-14 所示。

*清单 15-14. 将命名空间添加到 `Web.config` 文件*

```
<system.web.webPages.razor>
    <pages pageBaseType="System.Web.Mvc.WebViewPage">
        <namespaces>
            <add namespace="System.Web.Mvc" />
            <add namespace="System.Web.Mvc.Ajax" />
            <add namespace="System.Web.Mvc.Html" />
            <add namespace="System.Web.Routing" />
            <add namespace="DynamicData.Infrastructure"/>
        </namespaces>
    </pages>
</system.web.webPages.razor>
```

> **注意** 这是位于 `Views` 文件夹中的 `Web.config` 文件，*而非*项目的主 `Web.config` 文件。



### 为 `Views/Web.config` 添加命名空间

为 `Views/Web.config` 文件添加命名空间与使用 `@using` 标签效果相同，但意味着你无需在所有视图中重复导入相同的命名空间。

### 理解 Razor HTML 字符串编码

*跨站脚本攻击*（XSS）是一种针对网站的攻击方式。简而言之，攻击者将恶意脚本放入应用程序 HTML 表单的输入元素中，期望这些脚本会显示给其他用户。这可能导致攻击者接管其他用户的账户，或代表受害者执行操作。我们将在第 21 章展示一个 XSS 攻击的示例。

Razor 通过自动编码任何 `@` 标签的输出，使其能够安全显示，从而帮助防范 XSS 攻击。这意味着 HTML 中具有特殊含义的字符会被替换为对应的转义形式。例如，`<` 字符会被替换为 `&lt;`。

举个简单的例子，假设前面列表中的 `MyUtility` 类中的 `GetUsefulData` 方法返回一个实际上是脚本的字符串。清单 15-15 展示了我们的问题类。想象一下，这个方法返回的是用户之前输入到表单中的字符串。

*清单 15-15. 返回脚本的类*

```
namespace DynamicData.Infrastructure {

public class MyUtility {

public static string GetUsefulData() {

return "<form>Enter your password:<input type=text>

<input type=submit value=\"Log In\"/></form>";

}

}

}
```

这是一个简单的例子——真实的 XSS 攻击可能极其隐蔽，并且往往不会改变页面的外观——但问题显而易见。如果我们获取 `GetUsefulData` 方法的输出并将其注入到响应中，浏览器会将其视为页面常规 HTML 的一部分。这会导致用户看到我们本不想让他们看到的简单表单。

幸运的是，当我们使用 `@` 标签调用方法或读取变量时，结果会被编码。MVC 框架为该方法结果生成的编码 HTML 如下：

```
Here is some data: &lt;form&gt;Enter your password:&lt;input type=text&gt;&lt;input type=submit value=&quot;Log In&quot;/&gt;/form&gt;
```

你可以在图 15-3 中看到它在浏览器中的渲染效果。

![Image 153](img/index-504_1.png)
![Image 154](img/index-504_2.png)

第 15 章 ■ 视图

*图 15-3. 安全编码的 HTML*

你无需采取任何显式步骤来确保数据被编码，因为 Razor 默认会执行此操作。

如果你想禁用自动编码，有几种选项可用。第一种是返回 `MvcHtmlString` 的实例作为方法或属性的结果。此类型表示不需要进一步编码的 HTML 字符串。清单 15-16 展示了如何将其应用于我们的 `MyUtility` 类。

*清单 15-16. 使用 `MvcHtmlString` 类绕过内容编码*

```
using System.Web.Mvc;

namespace DynamicData.Infrastructure {

public class MyUtility {

public static MvcHtmlString GetUsefulData() {

return new MvcHtmlString("<form>Enter your password:<input type=text>

<input type=submit value=\"Log In\"/></form>");

}

}

}
```

字符串值作为构造函数参数传递给 `MvcHtmlString` 对象，并将按原样注入到发送给客户端的响应中。你可以在图 15-4 中看到此更改的效果。

*图 15-4. 绕过 HTML 字符串编码*

你可以看到原始字符串带来的问题。我们成功地在网页中插入了一个微小的 HTML 表单。

第 15 章 ■ 视图

**警告** 你可能会认为用户会注意到网页上的新增内容，例如图 15-4 中的内容。如果这是你安全策略的基础，那么麻烦即将来临。首先，真实的 XSS 攻击可能非常隐蔽和复杂，通常会在不改变外观的情况下改变页面行为。其次，你不能依赖用户的注意力来保护你的应用程序免受 XSS 攻击。安全是*我们*的工作，*不是*用户的责任，无论我们多么希望情况相反。

并非总是能够更改生成数据的类，但你可以在视图中使用 `@Html.Raw` 辅助方法来禁用编码，如清单 15-17 所示。

*清单 15-17. 在 Razor 视图中绕过 HTML 编码*

```
@{
ViewBag.Title = "Index";
}

Here is some data:
@Html.Raw(Model)
```

### 使用动态类型视图

当你创建强类型视图时，从视图生成的派生类继承自 `System.Web.Mvc.WebViewPage<T>`，其中 `T` 是视图模型类的类型。例如，此视图：

```
@model string

@{
ViewBag.Title = "Index";
}

.. *. rest of presentation logic and markup*
```

会生成一个如下定义的编译类：

```
public class _Page_Views_Home_Index_cshtml : System.Web.Mvc.WebViewPage<string> {
*... rest of class*
}
```

`@model` 的类型 `string` 用作生成类的类型参数。正如我们之前所解释的，这允许你使用视图模型类的成员而无需强制转换对象，既简洁又方便，并且使单元测试更简单。

如果你未指定模型的类型，则创建的是*动态类型视图*。例如，此视图未指定视图模型类型：

第 15 章 ■ 视图

```
@{
ViewBag.Title = "Index";
}

... rest of presentation logic and markup
```

从此视图生成的类定义如下：

```
public class _Page_Views_Home_InlineHelper_cshtml : System.Web.Mvc.WebViewPage<dynamic> {
... rest of class
}
```

请注意，基类的泛型类型参数是 `dynamic`。你仍然可以像强类型视图一样传递视图模型对象，但它们会以动态对象的形式呈现给视图，这意味着处理视图模型对象变得与处理 `ViewBag` 非常相似。

你可以在视图模型对象上调用任何成员，但直到运行时才会对其进行评估。

这样做的好处是，你可以从控制器向视图传递不同的视图模型类型。

缺点是，如果你传递的对象没有你在视图中调用的成员，则会发生意外的运行时错误。

清单 15-18 展示了一个动态类型视图。使用此功能的程序员通常希望获得像 Ruby 这样的动态语言的灵活性。他们知道自己从控制器传递到视图的值的类型。

*清单 15-18. 动态类型 Razor 视图*

```
@{
ViewBag.Title = "Index";
}

Dynamic view model: @Model[0]
Model contents are: @Model
```

**警告** 我们不建议随意使用此功能。如果你能对操作方法生成的对象施加任何控制，则应改用强类型视图。

### 使用 HTML 辅助方法

一个常见需求是在视图中重复生成相同的 HTML 块。一遍又一遍地复制相同的 HTML 元素和 Razor 标签既繁琐又容易出错。此外，如果你需要进行更改，则必须在多个位置进行。幸运的是，MVC 框架提供了一种解决该问题的机制，称为 *HTML 辅助方法*。在本节中，我们将向你展示如何创建两种不同类型的可用 HTML 辅助方法，并演示 MVC 框架中包含的内置辅助方法。

第 15 章 ■ 视图

### 创建内联 HTML 辅助方法

创建辅助方法最直接的方式是在视图中使用 Razor `@helper` 标签。清单 15-19 包含一个示例。

*清单 15-19. 创建内联辅助方法*

```
@{
ViewBag.Title = "InlineHelper";
}

@helper CreateList(string[] items) {
<ul>
@foreach (string item in items) {
<li>@item</li>
}
</ul>
}

<h4>InlineHelper</h4>
Days of the week: <p/>
@CreateList(ViewBag.Days)
<p />
Fruit I like: <p />
@CreateList(ViewBag.Fruits)
```

内联辅助方法具有类似于常规 C# 方法的名称和参数。在示例中，我们定义了一个名为 `CreateList` 的辅助方法，它接受一个字符串数组作为参数。



内联辅助器的主体遵循与 Razor 视图其余部分相同的语法。字面字符串被视为静态 HTML，而需要由 Razor 处理的语句则以`@`字符为前缀。示例中的辅助器混合了静态 HTML 和 Razor 标签，以从字符串数组创建一个无序列表。该视图的输出如图 15-5 所示。

![Image 155](img/index-508_1.png)

**图 15-5.** 使用内联辅助器

我们在视图中调用了两次辅助器来创建两个列表。如果没有辅助器，我们将需要重复每个列表所需的 HTML 和`foreach`循环。

尽管内联辅助器看起来像一个方法，但它没有返回值。辅助器主体的内容被处理并放入对客户端的响应中。

### 创建外部辅助器方法

内联辅助器很方便，但它们只能从声明它们的视图中使用。如果它们涉及太多代码，它们可能会占据整个视图并使其难以阅读。另一种方法是创建一个外部 HTML 辅助器方法，它被表示为 C# 扩展方法。清单 15-20 提供了一个演示。

**清单 15-20.** 创建外部 HTML 辅助器

```csharp
using System.Web.Mvc;

namespace DynamicData.Infrastructure.HtmlHelpers {

    public static class CustomHtmlHelpers {

        public static MvcHtmlString List(this HtmlHelper html, string[] listItems) {

            TagBuilder tag = new TagBuilder("ul");

            foreach (string item in listItems) {

                TagBuilder itemTag = new TagBuilder("li");

                itemTag.SetInnerText(item);

                tag.InnerHtml += itemTag.ToString();

            }

            return new MvcHtmlString(tag.ToString());

        }

    }

}
```

外部 HTML 辅助器方法的第一个参数是一个`HtmlHelper`对象，并用`this`关键字进行注解（这告诉 C# 编译器我们正在定义一个扩展方法）。你定义的任何其他参数将允许你将值从视图传递给辅助器。在我们的例子中，我们正在重新创建我们的内联辅助器，因此我们必须定义一个字符串数组参数，该参数将包含要渲染的列表项。

在辅助器方法中创建 HTML 的最简单方法是使用`TagBuilder`类，它允许你构建 HTML 字符串，而无需处理所有转义和特殊字符。`TagBuilder`类是`System.Web.WebPages`程序集的一部分，但使用了一种称为*类型转发*的特性，使其看起来像是`System.Web.Mvc`程序集的一部分。Visual Studio 会将这两个程序集都添加到 MVC 项目中，因此你可以轻松地使用`TagBuilder`类，但它不会出现在 Microsoft Developer Network (MSDN) API 文档中。

我们创建一个新的`TagBuilder`实例，将要构造的 HTML 元素作为构造函数参数传入。我们不需要在`TagBuilder`类中使用尖括号（`<`和`>`），这意味着我们可以像这样创建一个`ul`元素：

```csharp
TagBuilder tag = new TagBuilder("ul");
```

`TagBuilder`类最有用的成员在表 15-3 中描述。

**表 15-3.** `TagBuilder`类的部分成员

| 成员 | 描述 |
| :--- | :--- |
| `InnerHtml` | 一个属性，允许你将元素的内容设置为 HTML 字符串。分配给此属性的值不会被编码，这意味着它可以用于嵌套 HTML 元素。 |
| `SetInnerText(string)` | 设置 HTML 元素的文本内容。字符串参数被编码以使其安全显示（有关详细信息，请参阅本章前面的“HTML 字符串编码”部分）。 |
| `AddCssClass(string)` | 向 HTML 元素添加一个 CSS 类。 |
| `MergeAttribute(string, string, bool)` | 向 HTML 元素添加一个属性。第一个参数是属性的名称，第二个是值。`bool`参数指定是否应替换同名的现有属性。 |

HTML 辅助器方法的结果是一个`MvcHtmlString`对象，其内容直接写入对客户端的响应。请记住，`MvcHtmlString`的内容将直接传递到响应中而无需编码，这意味着你必须注意确保对任何可能存在 XSS 风险的数据进行编码。你可以通过使用`TagBuilder.SetInnerText`方法（它将为你编码字符串）或通过显式使用作为参数传递给辅助器方法的`HtmlHelper`对象的`Encode`方法来做到这一点。

> **注意** 为了使用自定义的外部 HTML 辅助器方法，你必须导入包含该类的命名空间。有关如何执行此操作的详细信息，请参阅本章前面的“将命名空间导入视图”部分。

### 使用内置 HTML 辅助器

MVC 框架包含一系列内置的 HTML 辅助器方法，这些方法生成经常需要的 HTML 片段或执行常见任务。我们在前面的章节中使用过其中一些辅助器。在以下部分中，我们将把它们放在上下文中并介绍一些新的辅助器。

> **注意** 使用 HTML 辅助器生成像表单和输入这样的 HTML 元素不是强制性的。如果你愿意，你可以使用静态 HTML 标签对它们进行编码，并使用视图数据或视图模型对象填充值。辅助器生成的 HTML 非常干净，并且属性值没有特殊含义。辅助器是为了方便而存在的，而不是因为它们创建了必不可少或特殊的 HTML。

### 创建表单

两个最有用（也是最常用）的辅助器是`Html.BeginForm`和`Html.EndForm`。这些辅助器创建 HTML 表单标签，并为表单生成一个基于应用程序路由机制的有效`action`属性。清单 15-21 展示了这些辅助器的使用。

**清单 15-21.** 使用`BeginForm`和`EndForm`辅助器

```csharp
@{Html.BeginForm("Index", "Home");}
@{ Html.EndForm();}
```

这两个辅助器都不会返回可以注入到输出中的值，因此你需要在 Razor 代码块中调用它们，这会导致语法丑陋。一种更优雅的方法是使用`using`语句，如清单 15-22 所示。

**清单 15-22.** 使用`BeginForm`和`using`语句创建 HTML

```csharp
@using (Html.BeginForm("Index", "Home")) {

}
```

这是一个巧妙的技巧，因为`BeginForm`方法创建了一个`MvcForm`类的实例，该类实现了`IDisposable`接口。当你退出`using`块时，.NET 框架会在`MvcForm`对象上调用`Dispose`方法，这会导致它发出闭合的`form`标签，并省去了你使用`EndForm`辅助器的需要。

清单 15-21 和 15-22 生成的 HTML 是相同的：

```html
<form action="/" method="post"></form>
```

`BeginForm`辅助器被重载，不同的形式允许你指定如何创建 HTML `form`元素的`action`属性。我们在清单 15-21 和 15-22 中使用的版本允许我们指定一个操作方法和一个控制器。这些细节与路由系统结合使用以生成`action`属性值。在这种情况下，`Home`控制器上的`Index`操作是应用程序的默认操作，因此操作 URL 被设置为`/`。有关路由系统及其如何用于创建 URL 的详细信息，请参阅第 11 章。

**创建回发到同一 URL 的表单**

`BeginForm`辅助器的默认重载不带参数，并生成一个引用回当前操作（即处理当前请求的操作）的 URL。这是 MVC 应用程序中的常见模式，其中相同的 URL 用于处理 GET 和 POST 请求。通常，GET 请求显示 HTML 表单，而 POST 请求验证并处理提交的数据。为了最有效地实现这一点，创建两个同名的操作方法，如下所示：

```csharp
public class SomeController : Controller {

    public ViewResult MyAction() {
        /* 显示表单 */
    }

    [HttpPost]
```


```csharp
public ActionResult MyAction(MyModel incomingData) {

/* 处理 POST 请求 */

}
```

`HttpPost`属性是一个操作方法选择器，我们在第 14 章中解释过。MVC 框架用于从提交的表单中获取数据项并生成`MyModel`对象（或我们项目中的等效对象）的过程在第 17 章中解释。

### 使用输入辅助方法

除非你同时创建一些输入元素，否则 HTML 表单是没有用的。表 15-4 显示了可用于创建输入元素的基本 HTML 辅助方法。每个辅助方法都有重载。该表显示了最简单的版本。第一个参数用于设置生成的 HTML 中的属性值，例如`id`和`name`。第二个参数用于设置输入元素的`value`属性（或`TextArea`的内部内容）。

**表 15-4. 基本输入 HTML 辅助方法**

| HTML 元素 | 示例 |
| :--- | :--- |
| 复选框 | `Html.CheckBox("myCheckbox", false)`<br>输出：<br>`<input id="myCheckbox" name="myCheckbox" type="checkbox" value="true" />`<br>`<input name="myCheckbox" type="hidden" value="false" />` |
| 隐藏字段 | `Html.Hidden("myHidden", "val")`<br>输出：`<input id="myHidden" name="myHidden" type="hidden" value="val" />` |
| 单选按钮 | `Html.RadioButton("myRadiobutton", "val", true)`<br>输出：`<input checked="checked" id="myRadiobutton" name="myRadiobutton" type="radio" value="val" />` |
| 密码 | `Html.Password("myPassword", "val")`<br>输出：`<input id="myPassword" name="myPassword" type="password" value="val" />` |
| 文本区域 | `Html.TextArea("myTextarea", "val", 5, 20, null)`<br>输出：`<textarea cols="20" id="myTextarea" name="myTextarea" rows="5"> val</textarea>` |
| 文本框 | `Html.TextBox("myTextbox", "val")`<br>输出：`<input id="myTextbox" name="myTextbox" type="text" value="val" />` |

> **注意** 请注意，复选框辅助方法（`Html.CheckBox`）会渲染*两个*输入元素。它渲染一个复选框，然后渲染一个同名的隐藏输入元素。这是因为当复选框未被选中时，浏览器不会提交其值。拥有隐藏控件可以确保当这种情况发生时，MVC 框架能从隐藏字段获取一个值。

如果你想指定一个值，你可以使用标准的 Razor `@`语法，像这样：

```csharp
@Html.CheckBox("myCheckBox", Model)
```

一个更有趣的重载接受一个单一的字符串参数，然后该参数用于搜索视图数据、`ViewBag`和视图模型。例如，如果你调用`@Html.TextBox("DataValue")`，MVC 框架会尝试找到与键`DataValue`对应的某个数据项。会检查以下位置：

*   `ViewBag.DataValue`
*   `ViewData["DataValue"]`
*   `@Model.DataValue`

**找到的第一个值用于设置生成的 HTML 的`value`属性。（最后一次检查`@Model.DataValue`仅在视图的视图模型包含名为`DataValue`的属性或字段时才有效。）**

如果我们指定一个像`DataValue.First.Name`这样的字符串，搜索会变得更复杂。MVC 框架会尝试点分隔元素的不同排列，例如：

*   `ViewBag.DataValue.First.Name`
*   `ViewBag.DataValue["First"].Name`
*   `ViewBag.DataValue["First.Name"]`
*   `ViewBag.DataValue["First"]["Name"]`
*   `ViewData["DataValue.First.Name"]`
*   `ViewData["DataValue"].First.Name`
*   `ViewData["DataValue.First"].Name`

**会检查许多排列组合。同样，找到的第一个值将被使用，并终止搜索。这种技术有明显的性能考虑，但请记住，`ViewBag`和`ViewData`中通常只有少数几个项目，因此搜索它们不需要太多时间。**

> **注意** 输入辅助方法会自动编码数据值，使其安全地显示。有关为什么这很重要的详细信息，请参阅本章前面的“理解 Razor HTML 字符串编码”部分。

### 使用强类型输入辅助方法

对于我们在表 15-4 中描述的每个基本输入辅助方法，都有相应的强类型辅助方法，我们可以在强类型视图中使用它们。表 15-5 显示了强类型输入辅助方法及其生成的 HTML 示例。这些辅助方法只能用于强类型视图。

**表 15-5. 强类型输入 HTML 辅助方法**

| HTML 元素 | 示例 |
| :--- | :--- |
| 复选框 | `Html.CheckBoxFor(x => x.IsApproved)`<br>输出：<br>`<input id="IsApproved" name="IsApproved" type="checkbox" value="true" />`<br>`<input name="IsApproved" type="hidden" value="false" />` |
| 隐藏字段 | `Html.HiddenFor(x => x.SomeProperty)`<br>输出：`<input id="SomeProperty" name="SomeProperty" type="hidden" value="value" />` |
| 单选按钮 | `Html.RadioButtonFor(x => x.IsApproved, "val")`<br>输出：`<input id="IsApproved" name="IsApproved" type="radio" value="val" />` |
| 密码 | `Html.PasswordFor(x => x.Password)`<br>输出：`<input id="Password" name="Password" type="password" />` |
| 文本区域 | `Html.TextAreaFor(x => x.Bio, 5, 20, new{})`<br>输出：`<textarea cols="20" id="Bio" name="Bio" rows="5"> Bio value</textarea>` |
| 文本框 | `Html.TextBoxFor(x => x.Name)`<br>输出：`<input id="Name" name="Name" type="text" value="Name value" />` |

强类型输入辅助方法基于 Lambda 表达式工作。传递给表达式的值是视图模型对象，你可以选择用于设置`value`属性的字段或属性。

### 向 HTML 添加属性

大多数 HTML 辅助方法都有一个重载版本，允许你向生成的 HTML 添加任意属性。你可以使用动态类型来表达属性和关联的值，如下所示：

```csharp
@Html.TextBox("MyTextBox", "MyValue",
    new { @class = "my-ccs-class", mycustomattribute = "my-value" })
```

这会创建一个文本框元素，该元素具有额外的属性`class`和`mycustomattribute`，如下所示：

```html
<input class="my-ccs-class" id="MyTextBox" mycustomattribute="my-value"
    name="MyTextBox" type="text" value="MyValue" />
```

以这种方式添加的最常见的属性之一是`class`，用于为元素分配 CSS 样式。你必须为`class`加上`@`字符前缀，以防止 C#编译器假定你在定义一个新类型。这个`@`字符的使用与 Razor 无关。它是标准的 C#特性，允许将保留字用作变量。

### 创建选择元素

表 15-6 显示了可用于创建`select`元素的 HTML 辅助方法。这些可用于从下拉列表中选择单个项目，或呈现允许多选项目的多选`select`元素。与其他表单元素一样，这些辅助方法有弱类型和强类型版本。

**表 15-6. 渲染选择元素的 HTML 辅助方法**

| HTML 元素 | 示例 |
| :--- | :--- |
| 下拉列表 | `Html.DropDownList("myList", new SelectList(new [] {"A", "B"}), "Choose")`<br>输出：<br>`<select id="myList" name="myList">`<br>`  <option value="">Choose</option>`<br>`  <option>A</option>`<br>`  <option>B</option>`<br>`</select>` |
| 下拉列表 | `Html.DropDownListFor(x => x.Gender, new SelectList(new [] {"M", "F"}))`<br>输出：<br>`<select id="Gender" name="Gender">`<br>`  <option>M</option>`<br>`  <option>F</option>`<br>`</select>` |
| 多选列表 | `Html.ListBox("myList", new MultiSelectList(new [] {"A", "B"}))`<br>输出：<br>`<select id="myList" multiple="multiple" name="myList">`<br>`  <option>A</option>`<br>`  <option>B</option>`<br>`</select>` |
| 多选列表 | `Html.ListBoxFor(x => x.Vals, new MultiSelectList(new [] {"A", "B"}))`<br>输出：<br>`<select id="Vals" multiple="multiple" name="Vals">`<br>`  <option>A</option>`<br>`  <option>B</option>`<br>`</select>` |

`select`辅助方法接受`SelectList`或`MultiSelectList`参数。这两个类之间的区别在于，`MultiSelectList`具有构造函数选项，允许你指定在页面初始渲染时应选择多个项目。


