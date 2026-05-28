# 第 20 章

![image](img/frontdot.jpg)

## 视图

在第 17 章中，你了解了操作方法如何返回 `ActionResult` 对象。如你所知，最常用的操作结果是 `ViewResult`，它会导致视图被渲染并返回给客户端。你已经在许多示例中看到过视图的使用，因此大致了解它们的作用。在本章中，我将聚焦并阐明这些知识。我首先向你展示 MVC 框架如何使用*视图引擎*处理 `ViewResults`，包括演示如何创建自定义视图引擎。接下来，我将描述有效使用内置 Razor 视图引擎的技术。然后，我将介绍如何创建和使用分部视图、子操作和 Razor 节，这些都是高效进行 MVC 开发的基本主题。表 20-1 提供了本章的总结。

表 20-1. 章节总结

| 问题 | 解决方案 | 列表 |
| --- | --- | --- |
| 创建自定义视图引擎 | 实现 `IViewEngine` 和 `IView` 接口 | 1–8 |
| 自定义 Razor 视图引擎 | 从 `RazorViewEngine` 类派生 | 9–15 |
| 定义布局中使用的区域内容 | 使用 Razor 节 | 16 |
| 在布局中应用节 | 使用 `RenderSection` 和 `RenderBody` 辅助方法 | 17–22 |
| 定义可重用的标记片段 | 使用分部视图 | 23–26 |
| 定义可重用的业务逻辑 | 使用子操作 | 27–29 |

## 创建自定义视图引擎

我将直接深入实践，创建一个自定义视图引擎。对于大多数项目来说，你并不需要这样做，因为 MVC 框架内置了 Razor 视图引擎，我在第 5 章中描述了其语法，并且本书到目前为止的所有示例都在使用它。

![image](img/sq.jpg) **提示** 旧版本的 MVC 框架支持使用与 ASP.NET Web Forms 相同的标记和视图引擎创建的视图，这就是为什么你有时会在调试和错误消息中看到对 `.aspx` 文件的引用。

创建自定义视图引擎的价值在于演示请求处理管道的工作原理，并完善你对 MVC 框架运作方式的理解。这包括理解视图引擎在将 `ViewResult` 转换为对客户端的响应时拥有多大的自由度。视图引擎实现了 `IViewEngine` 接口，如列表 20-1 所示。

***列表 20-1***. MVC 框架中的 `IViewEngine` 接口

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

视图引擎的作用是将对视图的请求转换为 `ViewEngineResult` 对象。接口中的前两个方法 `FindView` 和 `FindPartialView` 接收的参数描述了请求和处理该请求的控制器（一个 `ControllerContext` 对象）、视图名称及其布局，以及是否允许视图引擎重用其缓存中的先前结果。这些方法在处理 `ViewResult` 时被调用。最后一个方法 `ReleaseView` 在不再需要某个视图时被调用。

![image](img/sq.jpg) **注意** MVC 框架对视图引擎的支持由 `ControllerActionInvoker` 类实现，该类是 `IActionInvoker` 接口的内置实现，如第 17 章所述。如果你直接从 `IActionInvoker` 或 `IControllerFactory` 接口实现了自己的操作调用器或控制器工厂，你将无法自动访问视图引擎功能。

`ViewEngineResult` 类允许视图引擎在请求视图时向 MVC 框架做出响应。列表 20-2 展示了 `ViewEngineResult` 类。

***列表 20-2***. MVC 框架中的 `ViewEngineResult` 类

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

你可以通过选择两个构造函数之一来表达结果。如果你的视图引擎能够为请求提供一个视图，那么你可以使用以下构造函数创建一个 `ViewEngineResult`：

```
...
public ViewEngineResult(IView view, IViewEngine viewEngine)
...
```

此构造函数的参数是 `IView` 接口的实现和一个视图引擎（以便稍后可以调用 `ReleaseView` 方法）。如果你的视图引擎无法为请求提供视图，则使用此构造函数：

```
...
public ViewEngineResult(IEnumerable<string> searchedLocations)
...
```

此版本的参数是一个枚举，列出了你搜索视图的位置。如果找不到任何视图，这些信息将显示给用户，我稍后会演示这一点。

![image](img/sq.jpg) **注意** 如果你觉得 `ViewEngineResult` 类有点别扭，你并不孤单。使用类构造函数的不同版本来表达结果是一种奇怪的方法，并且与 MVC 框架其余部分的设计不太契合。

视图引擎系统的最后一个构建块是 `IView` 接口，如列表 20-3 所示。

***列表 20-3***. MVC 框架中的 `IView` 接口

```
using System.IO;

namespace System.Web.Mvc {
    public interface IView {
        void Render(ViewContext viewContext, TextWriter writer);
    }
}
```

`IView` 实现被传递给 `ViewEngineResult` 对象的构造函数，然后从视图引擎方法返回。MVC 框架随后调用 `Render` 方法。`ViewContext` 参数提供来自客户端的请求信息以及来自操作方法的结果。`TextWriter` 参数用于将输出写入客户端。

`ViewContext` 对象定义的属性使你可以访问有关请求的信息以及 MVC 框架到目前为止处理该请求的详细信息。我在表 20-2 中描述了其中最有用的属性。

表 20-2. 有用的 `ViewContext` 属性

| 名称 | 描述 |
| --- | --- |
| `Controller` | 返回处理当前请求的 `IController` 实现 |
| `RequestContext` | 返回当前请求的详细信息 |
| `RouteData` | 返回当前请求的路由数据 |

| `TempData` | 返回与请求关联的临时数据 |
| --- | --- |
| `View` | 返回将处理请求的 `IView` 接口实现。显然，如果你正在创建自定义视图实现，这将是当前类。 |
| `ViewBag` | 返回表示视图包的对象 |
| `ViewData` | 返回视图模型数据的字典，其中也包含视图包和模型的元数据。详情请参见表 20-3。 |

这些属性中最有趣的是 `ViewData`，它返回一个 `ViewDataDictionary` 对象。`ViewDataDictionary` 类定义了许多有用的属性，可以访问视图模型、视图包和视图模型元数据。我在表 20-3 中描述了其中最有用的属性。

表 20-3. 有用的 `ViewDataDictionary` 属性

| 名称 | 描述 |
| --- | --- |
| `Keys` | 返回字典中数据的键值集合，可用于访问视图包属性 |
| `Model` | 返回请求的视图模型对象 |
| `ModelMetadata` | 返回一个 `ModelMetadata` 对象，可用于反射模型类型 |
| `ModelState` | 返回有关模型状态的信息，我将在第 25 章中详细描述 |

正如我之前所说，要了解 `IViewEngine`、`IView` 和 `ViewEngineResult` 如何协同工作，最简单的方法就是创建一个视图引擎。我将创建一个简单的视图引擎，它只返回一种视图。该视图将渲染一个结果，其中包含有关请求的信息以及由操作方法生成的视图数据。这种方法让我能够演示视图引擎的工作方式，而无需陷入解析视图模板的细节中。

## 准备示例项目

本章这部分内容的示例项目名为 `Views`，我使用 `Empty` 模板创建了它，并勾选了添加核心 MVC 文件夹和引用的选项。我创建了一个 `Home` 控制器，如清单 20-4 所示。

***清单 20-4***. `HomeController.cs` 文件的内容

```csharp
using System;
using System.Web.Mvc;

namespace Views.Controllers {
    public class HomeController : Controller {

        public ActionResult Index() {
            ViewBag.Message = "Hello, World";
            ViewBag.Time = DateTime.Now.ToShortTimeString();
            return View("DebugData");
        }

        public ActionResult List() {
            return View();
        }
    }
}
```

我没有为这个项目创建任何视图，因为我将实现一个自定义视图引擎，而不是依赖 Razor。

## 创建自定义 IView

我将从创建 `IView` 接口的实现开始。我在示例项目中添加了一个 `Infrastructure` 文件夹，并在其中创建了一个名为 `DebugDataView.cs` 的新类文件，如清单 20-5 所示。

***清单 20-5***. `DebugDataView.cs` 文件的内容

```csharp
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

该视图演示了 `Render` 方法两个参数的使用：我从 `ViewContext` 中获取值，并使用 `TextWriter` 将响应写入客户端。首先，我写出路由数据信息，然后是视图包数据。

![image](img/sq.jpg) **提示** 视图数据功能是 MVC 框架早期版本遗留的特性，当时 C# 还不支持动态对象（我在第 4 章中介绍过）。视图数据是视图包的前身，灵活性较差，现在除了在编写自定义 `IView` 实现时，可以方便地访问视图包对象上定义的属性外，已不再直接使用。

## 创建 IViewEngine 实现

请记住，视图引擎的目的是生成一个 `ViewEngineResult` 对象，该对象要么包含一个 `IView`，要么包含一个搜索过合适视图的位置列表。现在我已经有了一个可用的 `IView` 实现，可以创建视图引擎了。我在 `Infrastructure` 文件夹中添加了一个名为 `DebugDataViewEngine.cs` 的类文件，其内容如清单 20-6 所示。

***清单 20-6***. `DebugDataViewEngine.cs` 文件的内容

```csharp
using System.Web.Mvc;

namespace Views.Infrastructure {
    public class DebugDataViewEngine : IViewEngine {

        public ViewEngineResult FindView(ControllerContext controllerContext,
                string viewName, string masterName, bool useCache) {

            if (viewName == "DebugData") {
                return new ViewEngineResult(new DebugDataView(), this);
            } else {
                return new ViewEngineResult(new string[]
                    { "未找到视图 (调试数据视图引擎)" });
            }
        }

        public ViewEngineResult FindPartialView(ControllerContext controllerContext,
                string partialViewName, bool useCache) {

            return new ViewEngineResult(new string[]
                { "未找到视图 (调试数据视图引擎)" });
        }

        public void ReleaseView(ControllerContext controllerContext, IView view) {
            // 不执行任何操作
        }
    }
}
```

我只打算支持一个名为 `DebugData` 的视图。当收到对该视图的请求时，我将返回自定义 `IView` 实现的一个新实例，如下所示：

```csharp
...
return new ViewEngineResult(new DebugDataView(), this);
...
```

如果我正在实现一个更严肃的视图引擎，我会利用这个机会搜索模板，并考虑布局和提供的缓存设置。就目前而言，这个简单的示例只需要 `DebugDataView` 类的一个新实例。如果我收到对 `DebugData` 之外的其他视图的请求，我会返回一个 `ViewEngineResult`，如下所示：

```
...
return new ViewEngineResult(new string[] { "未找到视图 (调试数据视图引擎)" });
...
```

`IViewEngine` 接口假定视图引擎有需要查找视图的位置。这是一个合理的假设，因为视图通常是存储在项目中的模板文件。在本例中，我没有需要查找的位置，因此只返回一个虚拟位置，表明我被要求提供一个无法提供的视图。

自定义视图引擎不支持分部视图，因此我从 `FindPartialView` 方法返回一个结果，表明我没有可提供的视图。我将在本章后面回到分部视图以及它们在 Razor 引擎中如何处理的话题。我没有实现 `ReleaseView` 方法，因为在自定义 `IView` 实现中，没有需要释放的资源，而这通常是该方法的用途。

## 注册自定义视图引擎

我在 `Global.asax` 的 `Application_Start` 方法中注册视图引擎，如清单 20-7 所示。

`清单 20-7`. 使用 `Global.asax` 注册自定义视图引擎

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;
using Views.Infrastructure;

namespace Views {

    public class MvcApplication : System.Web.HttpApplication {
        protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();
            RouteConfig.RegisterRoutes(RouteTable.Routes);

            ViewEngines.Engines.Add(new DebugDataViewEngine());
        }
    }
}
```

静态的 `ViewEngine.Engines` 集合包含应用程序中安装的所有视图引擎。MVC 框架支持在单个应用程序中安装多个引擎的概念。当处理 `ViewResult` 时，操作调用器会获取已安装的视图引擎集合，并依次调用它们的 `FindView` 方法。

一旦操作调用器收到一个包含 `IView` 的 `ViewEngineResult` 对象，它就会停止调用 `FindView` 方法。这意味着，如果有两个或更多引擎能够处理对同一视图名称的请求，那么引擎添加到 `ViewEngines.Engines` 集合的顺序就很重要。如果你希望你的视图优先，可以将其插入到集合的开头，如下所示：

```
...
ViewEngines.Engines.Insert(0, new DebugDataViewEngine());
...
```

## 测试视图引擎

现在我可以测试自定义视图引擎了。应用程序启动后，浏览器会自动导航到项目的根 URL，该 URL 将被映射到 `Home` 控制器中的 `Index` 操作。该操作方法使用 `View` 方法返回一个指定了 `DebugData` 视图的 `ViewResult`。你可以在图 20-1 中看到结果。

![9781430265290_Fig20-01.jpg](img/9781430265290_Fig20-01.jpg)

图 20-1. 使用自定义视图引擎

这是针对我能处理的视图调用 `FindView` 方法的结果。如果你导航到 `/Home/List` URL，MVC 框架将调用 `List` 操作方法，该方法调用 `View` 方法来请求其默认视图，而该视图并不受支持。你可以在图 20-2 中看到结果。

![9781430265290_Fig20-02.jpg](img/9781430265290_Fig20-02.jpg)

图 20-2. 请求一个不支持的视图

你可以看到我的消息被报告为已搜索视图的位置之一。请注意，Razor 和 ASPX 视图也出现在列表中。这是因为这些视图引擎仍在被使用。如果我想确保只使用我的自定义视图引擎，那么我必须在 `Global.asax` 文件中注册我的引擎之前调用 `Clear` 方法，如清单 20-8 所示。

`清单 20-8`. 在 `Global.asax` 文件中移除其他视图引擎

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;
using Views.Infrastructure;

namespace Views {

public class MvcApplication : System.Web.HttpApplication {
        protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();
            RouteConfig.RegisterRoutes(RouteTable.Routes);

ViewEngines.Engines.Clear();
            ViewEngines.Engines.Add(new DebugDataViewEngine());
        }
    }
}
```

如果你重新启动应用程序并再次导航到 `/Home/List`，则只会使用自定义视图引擎，如图 20-3 所示。

![9781430265290_Fig20-03.jpg](img/9781430265290_Fig20-03.jpg)

图 20-3. 在示例应用程序中仅使用自定义视图引擎

## 使用 Razor 引擎

在上一节中，我通过仅实现两个接口就创建了一个自定义视图引擎。诚然，我最终得到的是一个生成丑陋视图的简单引擎，但你看到了 MVC 可扩展性概念是如何贯穿整个请求处理管道的。

视图引擎的复杂性来自于视图模板系统，该系统包含代码片段并支持布局，并且会被编译以优化性能。在我简单的自定义视图引擎中，我没有做这些事情——而且也没有太大必要——因为内置的 Razor 引擎为我处理了所有这些。几乎所有 MVC 应用程序所需的功能在 Razor 中都是可用的。只有极少数项目需要费心去创建自定义视图引擎。我在第 5 章中向你介绍了 Razor 语法的基础知识。在本章中，我将向你展示如何使用其他功能来创建和渲染 Razor 视图。你还将学习如何自定义 Razor 引擎。

## 准备示例项目

在本章的这一部分，我使用 `Empty` 模板选项创建了一个新的 MVC 项目，并勾选了添加核心 MVC 文件夹和引用的选项。我将项目命名为 `WorkingWithRazor`，并添加了一个 `Home` 控制器，如清单 20-9 所示。

`清单 20-9`. `HomeController.cs` 文件的内容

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

我还在 `Views/Home` 文件夹中创建了一个名为 `Index.cshtml` 的视图。你可以在清单 20-10 中看到视图文件的内容。

`清单 20-10`. `Index.cshtml` 文件的内容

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

## 理解 Razor 视图渲染

Razor 视图引擎会编译应用程序中的视图以提高性能。视图被转换为 C# 类，然后进行编译，这就是为什么你能如此轻松地包含 C# 代码片段。查看 Razor 视图生成的源代码是很有启发性的，因为它有助于将许多 Razor 功能置于上下文中理解。

# Razor视图编译与配置

MVC 应用程序中的视图直到应用程序启动时才会被编译，因此要查看 Razor 创建的类，你需要启动应用程序并导航到 `/Home/Index` 操作。对 MVC 应用程序的初始请求会触发所有视图的编译过程。你可以在图 20-4 中看到请求的输出。

![9781430265290_Fig20-04.jpg](img/9781430265290_Fig20-04.jpg)

图 20-4. `Home` 控制器上 `Index` 操作方法的输出

方便的是，从视图文件生成的类会作为 C# 代码文件写入磁盘，然后进行编译，这意味着你可以看到代表视图的 C# 语句。你可以在 Windows 7 和 Windows 8 上的 `c:\Users\<*你的登录名>*\AppData\Local\Temp\Temporary ASP.NET Files` 中找到生成的文件。

找到为特定视图生成的代码文件需要一些探索。通常会有许多名称晦涩的文件夹，并且 `.cs` 文件的名称与它们包含的类的名称并不对应。例如，我在 `root\7bbfc2bc\bd7485cd` 文件夹中一个名为 `App_Web_ihpp0d0l.0.cs` 的文件里找到了清单 20-10 中视图的生成类。我已经整理了我系统中的类，使其更易于阅读，如清单 20-11 所示。

**清单 20-11.** 为 Razor 视图生成的 C# 类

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

首先，注意该类派生自 `WebViewPage<T>`，其中 `T` 是模型类型：在此示例中为 `WebViewPage<string[]>`。这就是强类型视图的处理方式。还要注意生成的类的名称：`_Page_Views_Home_Index_cshtml`。你可以看到视图文件的路径是如何被编码到类名中的。这就是 Razor 将视图请求映射到已编译类实例的方式。

在 `Execute` 方法中，你可以看到视图中的语句和元素是如何被处理的。我使用 `@` 符号前缀的代码片段直接作为 C# 语句表达。HTML 元素通过 `WriteLiteral` 方法处理，该方法按原样将参数内容写入结果。这与 `Write` 方法相反，`Write` 方法用于 C# 变量，并对字符串值进行编码，使其在 HTML 页面中使用时安全。

`Write` 和 `WriteLiteral` 方法都将内容写入 `TextWriter` 对象。这与传递给 `IView.Render` 方法的对象相同，你在本章开头已经看到过。编译后的 Razor 视图的目标是生成静态和动态内容，并通过 `TextWriter` 发送给客户端。当我在后续章节中介绍 HTML 辅助方法时，记住这一点会很有用。

## 配置视图搜索位置

Razor 视图引擎在查找视图时遵循标准约定。例如，如果你请求与 `Home` 控制器关联的 `Index` 视图，Razor 会查找以下视图列表：

*   `∼/Views/Home/Index.cshtml`
*   `∼/Views/Home/Index.vbhtml`
*   `∼/Views/Shared/Index.cshtml`
*   `∼/Views/Shared/Index.vbhtml`

如你所知，Razor 实际上并不是在磁盘上查找视图文件，因为它们已经被编译成 C# 类。Razor 查找的是代表这些视图的编译类。`.cshtml` 文件是包含 C# 语句（我使用的类型）的模板，而 `.vbhtml` 文件包含 Visual Basic 语句。

你可以通过创建 `RazorViewEngine` 的子类来更改 Razor 搜索的视图文件。这个类是 Razor 的 `IViewEngine` 实现。它构建在一系列基类之上，这些基类定义了一组属性，用于确定搜索哪些视图文件。这些属性在表 20-4 中描述。

表 20-4. Razor 视图引擎搜索属性

| 属性 | 描述 | 默认值 |
| --- | --- | --- |
| `ViewLocationFormats` `MasterLocationFormats` `PartialViewLocationFormats` | 查找视图、分部视图和布局的位置 | `∼/Views/{1}/{0}.cshtml`, `∼/Views/{1}/{0}.vbhtml`, `∼/Views/Shared/{0}.cshtml`, `∼/Views/Shared/{0}.vbhtml` |
| `AreaViewLocationFormats` `AreaMasterLocationFormats` `AreaPartialViewLocationFormats` | 查找区域视图、分部视图和布局的位置 | `∼/Areas/{2}/Views/{1}/{0}.cshtml`, `∼/Areas/{2}/Views/{1}/{0}.vbhtml`, `∼/Areas/{2}/Views/Shared/{0}.cshtml`, `∼/Areas/{2}/Views/Shared/{0}.vbhtml` |

这些属性在 Razor 引入之前就已存在，这就是为什么每组三个属性具有相同的值。每个属性都是一个字符串数组，使用复合字符串格式表示法表示。以下是占位符对应的参数值：

*   `{0}` 表示视图的名称。
*   `{1}` 表示控制器的名称。
*   `{2}` 表示区域的名称。

要更改搜索位置，你需要创建一个派生自 `RazorViewEngine` 的新类，并更改表 20-4 中描述的一个或多个属性的值。

为了演示如何更改搜索位置，我在项目中添加了一个 `Infrastructure` 文件夹，并创建了一个名为 `CustomLocationViewEngine.cs` 的类文件，如清单 20-12 所示。

**清单 20-12.** `CustomLocationViewEngine.cs` 文件的内容

```
using System.Web.Mvc;

namespace WorkingWithRazor.Infrastructure {
    public class CustomLocationViewEngine : RazorViewEngine {

        public CustomLocationViewEngine() {
            ViewLocationFormats = new string[]
                {"∼/Views/{1}/{0}.cshtml", "∼/Views/Common/{0}.cshtml"};
        }
    }
}
```

我为 `ViewLocationFormats` 设置了一个新值。新数组只包含 `.cshtml` 文件的条目。此外，我将查找共享视图的位置更改为 `Views/Common`，而不是 `Views/Shared`。我使用 `ViewEngines.Engines` 集合在 `Global.asax` 的 `Application_Start` 方法中注册派生的视图引擎，如清单 20-13 所示。

**清单 20-13.** 在 `Global.asax` 文件中注册自定义视图引擎

## 向 Razor 视图添加动态内容

视图的全部目的是允许你将域模型的部分内容呈现为用户界面。为此，你需要能够向视图添加*动态内容*。动态内容在运行时生成，并且对于每个请求都可能不同。这与*静态内容*（例如 HTML）相反，静态内容是在编写应用程序时创建的，并且对于每个请求都是相同的。你可以通过表 20-5 中描述的不同方式向视图添加动态内容。

表 20-5. 向视图添加动态内容

| 技术 | 使用时机 |
| --- | --- |
| 内联代码 | 用于小型、自包含的视图逻辑片段，例如 `if` 和 `foreach` 语句。这是在视图中创建动态内容的基本工具，其他一些方法也建立在此基础之上。我在第 5 章中介绍了这项技术，此后各章中你也看到了无数示例。 |
| HTML 辅助方法 | 用于生成单个 HTML 元素或少量元素集合，通常基于视图模型或视图数据值。MVC 框架包含许多有用的 HTML 辅助方法，并且很容易创建你自己的方法。HTML 辅助方法是第 21 章的主题。 |
| 节 | 用于创建将插入到布局中特定位置的内容节。 |
| 分部视图 | 用于在视图之间共享视图标记的子部分。分部视图可以包含内联代码、HTML 辅助方法以及对其他分部视图的引用。分部视图不调用操作方法，因此不能用于执行业务逻辑。 |
| 子操作 | 用于创建需要包含业务逻辑的可重用 UI 控件或小部件。使用子操作时，它会调用一个操作方法，渲染一个视图，并将结果注入到响应流中。 |

其中两个选项——内联代码和 HTML 辅助方法——已在本书其他部分介绍，我将在后续章节中描述其余选项。

## 使用布局节

Razor 引擎支持*节*的概念，它允许你在布局中提供内容区域。Razor 节可以更精细地控制视图的哪些部分插入到布局中以及它们放置的位置。为了演示节的功能，我编辑了 `/Views/Home/Index.cshtml` 文件，如清单 20-16 所示。

## 清单 20-16. 在 `Index.cshtml` 文件中定义节

```
@model string[]

@{
    ViewBag.Title = "Index";
    Layout = "∼/Views/Shared/_Layout.cshtml";
}

@section Header {
    <div class="view">
        @foreach (string str in new [] {"Home", "List", "Edit"}) {
            @Html.ActionLink(str, str, null, new { style = "margin: 5px" })
        }
    </div>
}

<div class="view">
    This is a list of fruit names:

@foreach (string name in Model) {
        <span><b>@name</b></span>
    }
</div>

@section Footer {
    <div class="view">
        This is the footer
    </div>
}
```

节是使用 Razor `@section` 标签后跟节名称来定义的。在此清单中，我创建了名为 `Header` 和 `Footer` 的节。节的内容包含 HTML 标记和 Razor 标签的常规混合。节在视图中定义，但在布局中使用 `@RenderSection` 辅助方法应用。为了演示其工作原理，我创建了 `/Views/Shared/_Layout.cshtml` 文件，其内容见清单 20-17。

## 清单 20-17. 在 `_Layout.cshtml` 文件中使用节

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
        This is part of the layout
    </div>

@RenderBody()

<div class="layout">
        This is part of the layout
    </div>

@RenderSection("Footer")

<div class="layout">
        This is part of the layout
    </div>
</body>
</html>
```

![image](img/sq.jpg) **提示** 我的自定义视图引擎位置仍在使用中，但我在 `Index.cshtml` 文件中显式指定了视图，这意味着我的布局将从 `/Views/Shared` 文件夹获取，即使共享视图位于 `/Views/Common` 文件夹中。

---

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;
using WorkingWithRazor.Infrastructure;

namespace WorkingWithRazor {

    public class MvcApplication : System.Web.HttpApplication {
        protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();
            RouteConfig.RegisterRoutes(RouteTable.Routes);

            ViewEngines.Engines.Clear();
            ViewEngines.Engines.Add(new CustomLocationViewEngine());
        }
    }
}
```

请记住，操作调用器会依次访问每个视图引擎，以查看是否可以找到视图。当我能够将视图添加到集合中时，它已经包含了标准的 Razor 视图引擎。为了避免与该实现冲突，我调用`Clear`方法移除可能已注册的任何其他视图引擎，然后调用`Add`方法注册自定义实现。

为了演示更改后的位置，我创建了`/Views/Common`文件夹，并添加了一个名为`List.cshtml`的视图文件。你可以在清单 20-14 中看到此文件的内容。

## 清单 20-14. `/Views/Common/List.cshtml`文件的内容

```
@{
    ViewBag.Title = "List";
}

<h3>This is the /Views/Common/List.cshtml View</h3>
```

为了显示此视图，我向`Home`控制器添加了一个新的操作方法，如清单 20-15 所示。

## 清单 20-15. 在`HomeController.cs`文件中添加新的操作方法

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

当我启动应用程序并导航到`/Home/List` URL 时，将使用自定义位置在`/Views/Common`文件夹中找到`List.cshtml`视图文件，如图 20-5 所示。

![9781430265290_Fig20-05.jpg](img/9781430265290_Fig20-05.jpg)

图 20-5. 视图引擎中自定义位置的效果

当 Razor 解析布局时，`RenderSection` 辅助方法会被替换为视图中具有指定名称的节的内容。视图中未包含在节内的部分会使用 `RenderBody` 辅助方法插入到布局中。

你可以通过启动应用程序来查看节的效果，如图 20-6 所示。我添加了一些基本的 CSS 样式，以帮助更清晰地显示输出的哪些部分来自视图，哪些部分来自布局。这个结果并不美观，但它清晰地演示了如何将视图中的内容区域放置到布局中的特定位置。

![9781430265290_Fig20-06.jpg](img/9781430265290_Fig20-06.jpg)

图 20-6. 在视图中使用节将内容定位到布局中

![image](img/sq.jpg) **注意** 视图只能定义布局中引用的节。如果你试图在视图中定义布局中没有对应 `@RenderSection` 辅助方法调用的节，MVC 框架将抛出异常。

将节与视图的其余部分混合在一起是不常见的。惯例是在视图的开头或结尾定义节，以便更容易看出哪些内容区域将被视为节，哪些将被 `RenderBody` 辅助方法捕获。我倾向于使用的另一种方法是完全以节来定义视图，包括一个用于正文的节，如清单 20-18 所示。

**清单 20-18.** 在 `Index.cshtml` 文件中以 Razor 节定义视图

```
@model string[]

@{
    ViewBag.Title = "Index";
    Layout = "∼/Views/Shared/_Layout.cshtml";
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
        This is a list of fruit names:

@foreach (string name in Model) {
            <span><b>@name</b></span>
        }
    </div>
}

@section Footer {
    <div class="view">
        This is the footer
    </div>
}
```

我发现这能使视图更清晰，并减少无关内容被 `RenderBody` 捕获的可能性。为了使用这种方法，我必须将对 `RenderBody` 辅助方法的调用替换为 `RenderSection("Body")`，如清单 20-19 所示。

**清单 20-19.** 在 `_Layout.cshtml` 文件中使用 `RenderSection("Body")`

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
        This is part of the layout
    </div>

@RenderSection("Body")

<div class="layout">
        This is part of the layout
    </div>

@RenderSection("Footer")

<div class="layout">
        This is part of the layout
    </div>
</body>
</html>
```

## 测试节是否存在

你可以从布局中检查视图是否定义了特定节。这是一种有用的方法，可以在视图不需要或不想提供特定内容时为节提供默认内容。我修改了 `_Layout.cshtml` 文件，以检查是否定义了 `Footer` 节，如清单 20-20 所示。

**清单 20-20.** 在 `_Layout.cshtml` 文件中检查节是否已定义

```
...
@if (IsSectionDefined("Footer")) {
    @RenderSection("Footer")
} else {
    <h4>This is the default footer</h4>
}
...
```

`IsSectionDefined` 辅助方法接受你想要检查的节名称，如果当前渲染的视图定义了该节，则返回 `true`。在示例中，我使用该辅助方法判断当视图未定义 `Footer` 节时，是否应渲染一些默认内容。

### 渲染可选节

默认情况下，视图必须包含布局中所有通过 `RenderSection` 调用的节。如果缺少节，MVC 框架将向用户报告异常。为了演示这一点，我在 `_Layout.cshtml` 文件中为名为 `scripts` 的节添加了一个新的 `RenderSection` 调用，如清单 20-21 所示。这是使用 MVC 模板创建 MVC 项目时，Visual Studio 默认添加到布局中的节。

**清单 20-21.** `_Layout.cshtml` 文件中没有对应节的 `RenderSection` 调用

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
        This is part of the layout
    </div>

@RenderSection("Body")

<div class="layout">
        This is part of the layout
    </div>

@if (IsSectionDefined("Footer")) {
        @RenderSection("Footer")
    } else {
        <h4>This is the default footer</h4>
    }

@RenderSection("scripts")

<div class="layout">
        This is part of the layout
    </div>
</body>
</html>
```

当你启动应用程序，Razor 引擎尝试渲染布局和视图时，你将看到如图 20-7 所示的错误。

![9781430265290_Fig20-07.jpg](img/9781430265290_Fig20-07.jpg)

图 20-7. 缺少节时显示的错误

你可以使用 `IsSectionDefined` 方法避免对视图未定义的节进行 `RenderSection` 调用，但更优雅的方法是使用可选节，即向 `RenderSection` 方法传递一个额外的 `false` 值，如清单 20-22 所示。

**清单 20-22.** 使节变为可选

```
...
@RenderSection("scripts", false)
...
```

这将创建一个可选节，如果视图定义了该节，其内容将被插入到结果中；否则不会抛出异常。

## 使用分部视图

你经常需要在应用程序的不同位置使用相同的 Razor 标签和 HTML 标记片段。与其重复内容，不如使用*分部视图*，它们是包含标签和标记片段的独立视图文件，可以被包含在其他视图中。在本节中，我将展示如何创建和使用分部视图，解释它们的工作原理，并演示向分部视图传递视图数据的可用技术。

### 创建分部视图

我将从创建一个名为`MyPartial`的分部视图开始。右键点击`Views/Shared`文件夹，从弹出菜单中选择“添加”![image](img/arrow.jpg) “视图”。Visual Studio 将显示“添加视图”对话框，你在之前的章节中已经见过。将视图名称设置为`MyPartial`，模板设置为“空（无模型）”，并勾选“创建为分部视图”选项，如图 20-8 所示。

![9781430265290_Fig20-08.jpg](img/9781430265290_Fig20-08.jpg)

图 20-8. 创建分部视图

点击“添加”按钮，Visual Studio 将创建分部视图，初始为空。我添加了清单 20-23 所示的内容。

***清单 20-23***. `MyPartial.cshtml`文件的内容

```html
<div>
    这是来自分部视图的消息。
    @Html.ActionLink("这是一个指向 Index 操作的链接", "Index")
</div>
```

![image](img/sq.jpg) **提示** 脚手架功能仅为文件设置初始内容。视图之所以成为分部视图，取决于其内容（它仅包含 HTML 片段，而非完整的 HTML 文档，且不引用布局）以及使用方式（稍后我会介绍）。一旦你熟悉了不同类型的视图，就可以直接使用“添加”![image](img/arrow.jpg)“MVC 5 视图页 (Razor)”并直接设置所需内容。

我想演示如何在分部视图中混合使用 HTML 标记和 Razor 标签，因此我定义了一条简单的消息以及对 `ActionLink` 辅助方法的调用。分部视图通过从另一个视图中调用 `Html.Partial` 辅助方法来使用。为了演示这一点，我对 `~/Views/Common/List.cshtml` 视图文件进行了修改，如清单 20-24 所示。

***清单 20-24***。在 `List.cshtml` 文件中使用分部视图

```csharp
@{
    ViewBag.Title = "List";
    Layout = null;
}

<h3>这是 /Views/Common/List.cshtml 视图</h3>

@Html.Partial("MyPartial")
```

我指定了分部视图文件的名称，但不包含文件扩展名。视图引擎会在常规位置查找我指定的分部视图，对于此示例，这意味着 `/Views/Home` 和 `/Views/Shared` 文件夹，因为我是在为 `Home` 控制器渲染的视图中调用了 `Html.Partial` 方法。（我将 `Layout` 变量设置为 `null`，这样就不必指定本章前面使用的 `_Layout.cshtml` 文件中定义的部分。）

![image](img/sq.jpg) **提示** Razor 视图引擎查找分部视图的方式与查找常规视图相同（在 `~/Views/<controller>` 和 `~/Views/Shared` 文件夹中）。这意味着你可以创建特定于控制器的分部视图专用版本，并覆盖 `Shared` 文件夹中同名的分部视图。这看起来可能有些奇怪，但分部视图最常见的用途之一是在布局中渲染内容，而这一特性会非常方便。

你可以通过启动应用程序并导航到 `/Home/List` URL 来查看使用分部视图的效果，如图 20-9 所示。

![9781430265290_Fig20-09.jpg](img/9781430265290_Fig20-09.jpg)

图 20-9。使用分部视图的效果

![image](img/sq.jpg) **提示** 我在分部视图中对 `ActionLink` 辅助方法的调用会从正在处理的请求中获取其控制器信息。这意味着当我指定 `Index` 方法时，`a` 元素将引用 `Home` 控制器，因为正是该控制器导致了分部视图的渲染。如果我在为另一个控制器渲染的视图中使用该分部视图，那么 `ActionLink` 将生成对该控制器的引用。我将在第 21 章中继续讨论 HTML 辅助方法的话题。

## 使用强类型分部视图

你可以创建强类型分部视图，然后传递视图模型对象，以便在渲染分部视图时使用。为了演示这一特性，我在 `/Views/Shared` 文件夹中创建了一个名为 `MyStronglyTypedPartial.cshtml` 的新强类型分部视图。这次，我没有使用脚手架选项，而是选择了“添加”![image](img/arrow.jpg)“MVC 5 视图页 (Razor)”，将名称设置为 `MyStronglyTypedPartial`，然后单击“确定”按钮创建视图。正如我在上一节中解释的，文件本身没有任何东西表明它是分部视图，只有其内容以及在应用程序中的使用方式才能说明。我删除了 Visual Studio 添加到新视图文件的默认内容，并将其替换为清单 20-25 中所示的标记。

***清单 20-25***。`MyStronglyTypedPartial.cshtml` 文件的内容

```csharp
@model IEnumerable<string>

<div>
    这是来自分部视图的消息。
    <ul>
        @foreach (string str in Model) {
            <li>@str</li>
        }
    </ul>
</div>
```

我使用 Razor `@foreach` 循环将视图模型对象的内容显示为 HTML 列表中的项。为了演示此分部视图的使用，我更新了 `/Views/Common/List.cshtml` 文件，如清单 20-26 所示。

***清单 20-26***。在 `List.cshtml` 文件中使用强类型分部视图

```csharp
@{
    ViewBag.Title = "List";
    Layout = null;
}

<h3>这是 /Views/Common/List.cshtml 视图</h3>

@Html.Partial("MyStronglyTypedPartial", new [] {"Apple", "Orange", "Pear"})
```

与上一个示例的不同之处在于，我向 `Partial` 辅助方法传递了一个额外的参数，该参数定义了视图模型对象。你可以通过启动应用程序并导航到 `/Home/List` URL 来查看强类型分部视图的使用情况，如图 20-10 所示。

![9781430265290_Fig20-10.jpg](img/9781430265290_Fig20-10.jpg)

图 20-10。使用强类型分部视图

## 使用子操作

子操作是从视图中调用的操作方法。这可以让你避免重复在应用程序多个位置使用的控制器逻辑。子操作之于操作，正如分部视图之于视图。当你想要在多个页面上显示某些数据驱动的小部件，并且这些数据与正在运行的主操作无关时，就可以使用子操作。我在 SportsStore 示例中使用了这种技术，在每个页面上包含一个数据驱动的导航菜单，而无需直接从每个操作方法提供导航数据。导航数据由子操作独立提供。

### 创建子操作

任何操作都可以用作子操作。为了演示子操作特性，我向 `Home` 控制器添加了一个新的操作方法，如清单 20-27 所示。

***清单 20-27***。在 `HomeController.cs` 文件中添加子操作

```csharp
using System;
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

[ChildActionOnly]
        public ActionResult Time() {
            return PartialView(DateTime.Now);
        }
    }
}
```

该操作方法名为 `Time`，它通过调用 `PartialView` 方法（我在第 17 章中介绍过）来渲染分部视图。`ChildActionOnly` 属性确保操作方法*只能*从视图中作为子方法调用。操作方法不需要此属性即可用作子操作，但我倾向于使用它来防止操作方法因用户请求而被调用。

定义操作方法后，我需要创建在调用该操作时将渲染的分部视图。子操作通常与分部视图关联，尽管这不是强制性的。清单 20-28 显示了我为此演示创建的 `/Views/Home/Time.cshtml` 视图。这是一个强类型分部视图，其视图模型是一个 `DateTime` 对象。

***清单 20-28***。`Time.cshtml` 文件的内容

# Razor视图与子操作

```
@model DateTime

<p>当前时间是：@Model.ToShortTimeString()</p>
```

## 渲染子操作

子操作通过 `Html.Action` 辅助方法进行调用。使用该辅助方法时，会执行操作方法，处理 `ViewResult`，并将输出注入到发送给客户端的响应中。清单 20-29 展示了我对 `/Views/Common/List.cshtml` 文件所做的修改，以呈现子操作。

`清单 20-29`：在 `List.cshtml` 文件中调用子操作

```
@{
    ViewBag.Title = "List";
    Layout = null;
}

<h3>这是 /Views/Common/List.cshtml 视图</h3>

@Html.Partial("MyStronglyTypedPartial", new [] {"Apple", "Orange", "Pear"})

@Html.Action("Time")
```

您可以通过启动应用程序并再次导航到 `/Home/List` URL 来查看子操作的效果，如图 20-11 所示。

![9781430265290_Fig20-11.jpg](img/9781430265290_Fig20-11.jpg)

图 20-11：使用子操作

当我在清单 20-29 中调用 `Action` 辅助方法时，我提供了一个参数，该参数指定了要调用的操作方法名称。这会使 MVC 框架在处理当前请求的控制器中查找操作方法。要调用其他控制器中的操作方法，请提供控制器名称，如下所示：

```
...
@Html.Action("Time", "MyController")
...
```

您可以通过提供一个匿名类型对象来向操作方法传递参数，该对象的属性与子操作方法参数的名称相对应。例如，如果我有以下子操作：

```
...
[ChildActionOnly]
public ActionResult Time(DateTime time) {
    return PartialView(time);
}
...
```

那么我可以从视图中按如下方式调用它：

```
...
@Html.Action("Time", new { time = DateTime.Now })
...
```

## 本章小结

在本章中，我深入探讨了 MVC 视图系统和 Razor 视图引擎的细节。您已经了解了如何创建自定义视图引擎、如何自定义默认 Razor 引擎的行为，以及可用于向视图插入动态内容的不同技术。在下一章中，我将重点介绍辅助方法，这些方法有助于生成可插入到视图中的内容。