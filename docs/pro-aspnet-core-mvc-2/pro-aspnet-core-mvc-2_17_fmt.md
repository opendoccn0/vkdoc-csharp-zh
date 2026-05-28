# 21. 视图

在第 17 章中，你看到了操作方法如何返回`ViewResult`对象，这告诉 MVC 渲染一个视图并向客户端返回 HTML 响应。

在本书中，你已经看到许多示例中使用了视图，因此你大致了解它们的作用，但本章我将深入探讨细节。

我首先向你展示 MVC 如何使用视图引擎处理`ViewResult`对象，包括演示如何创建自定义视图引擎。我还描述了有效使用内置 Razor 视图引擎的技术，包括使用部分视图和布局节，这些是高效 MVC 开发的关键主题。表 21-1 将视图置于上下文中。

**表 21-1. 将视图置于上下文中**

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 视图是 MVC 模式中用于向用户显示内容的部分。在 ASP.NET Core MVC 应用程序中，视图是一个包含 HTML 元素和 C#代码的文件，经过处理后会生成响应。 |
| 为什么它们有用？ | 视图允许将数据的呈现与处理请求的逻辑分离。由于许多控制器可以使用同一个视图，视图还允许在整个应用程序中应用相同的呈现。 |
| 如何使用它们？ | 大多数 MVC 应用程序使用 Razor 视图引擎，它使得混合 HTML 和 C#内容变得容易。通过返回`ViewResult`对象作为操作方法的结果来选择视图，如第 17 章所述。 |
| 是否有任何陷阱或限制？ | 习惯使用 Razor 及其 HTML 和 C#的混合可能需要一段时间。在本章中，我将解释 Razor 的工作原理，这有助于揭开其某些操作的神秘面纱。 |
| 是否有替代方案？ | MVC 有多个第三方视图引擎可用，但它们的用途有限。 |

表 21-2 总结了本章内容。

**表 21-2. 章节总结**

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 创建自定义视图引擎 | 实现`IViewEngine`和`IView`接口 | 3–6 |
| 轻松创建混合 HTML 和 C#代码的响应 | 使用 Razor 视图引擎 | 7–11 |
| 定义用于布局的内容区域 | 使用 Razor 节 | 12–18 |
| 创建可重用的标记片段 | 使用部分视图 | 19–22 |
| 向视图添加 JSON 内容 | 使用`@Json.Serialize`表达式 | 23–25 |
| 更改 Razor 搜索视图的位置 | 创建视图位置扩展器 | 26–30 |

## 准备示例项目

对于本章，我使用 ASP.NET Core Web 应用程序（.NET Core）模板创建了一个名为`Views`的新空项目。为了启用 MVC 框架和其他对开发有用的中间件组件，我对`Startup`类进行了清单 21-1 中所示的更改。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;

namespace Views {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

**清单 21-1. `Startup.cs`文件的内容**

我创建了`Controllers`文件夹，添加了一个名为`HomeController.cs`的类文件，并用它来定义清单 21-2 中所示的控制器。

```csharp
using System;
using Microsoft.AspNetCore.Mvc;

namespace Views.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() {
            ViewBag.Message = "Hello, World";
            ViewBag.Time = DateTime.Now.ToString("HH:mm:ss");
            return View("DebugData");
        }

        public ViewResult List() => View();
    }
}
```

**清单 21-2. `Controllers`文件夹中`HomeController.cs`文件的内容**

## 创建自定义视图引擎

我将直接深入并创建一个自定义视图引擎。对于大多数项目，你不需要这样做，因为 MVC 包含了 Razor 视图引擎，其语法我在第 5 章中描述过，并且到目前为止在本书的所有示例中我都在使用它（稍后我将继续使用它）。

创建自定义视图引擎的价值在于了解幕后发生的事情，并扩展你对 MVC 工作原理的认识，包括理解视图引擎在将`ViewResult`转换为客户端响应方面拥有多大的自由度。

视图引擎是实现`IViewEngine`接口的类，该接口定义在`Microsoft.AspNetCore.Mvc.ViewEngines`命名空间中。以下是`IViewEngine`接口的定义：

```csharp
namespace Microsoft.AspNetCore.Mvc.ViewEngines {
    public interface IViewEngine {
        ViewEngineResult GetView(string executingFilePath, string viewPath, bool isMainPage);
        ViewEngineResult FindView(ActionContext context, string viewName, bool isMainPage);
    }
}
```

视图引擎的作用是将对视图的请求转换为`ViewEngineResult`对象。当 MVC 需要一个视图时，它首先调用`GetView`方法，这使视图引擎有机会仅通过名称提供视图。

如果`GetView`方法无法提供视图，则会调用`FindView`方法，以便视图引擎有机会使用`ActionContext`对象搜索视图，该对象提供了有关创建`ViewResult`对象的操作方法的信息。

视图引擎的工作是为 MVC 提供可用于生成响应的`ViewEngineResult`对象。`ViewEngineResult`类不能直接实例化，但提供了用于创建实例的静态方法，如表 21-3 所述。

**表 21-3. `ViewEngineResult`类的静态方法**

| 名称 | 描述 |
| --- | --- |
| `Found(name, view)` | 调用此方法向 MVC 提供请求的视图，该视图通过`view`参数设置。视图实现`IView`接口。 |
| `NotFound(name, locations)` | 调用此方法创建一个`ViewEngineResult`对象，告诉 MVC 找不到请求的视图。`locations`参数是一个`string`值的枚举，描述了视图引擎查找视图的位置。 |

编写视图引擎时，你需要从表 21-3 所述的方法中选择一种，来指示视图请求的结果。`Found`方法会创建一个`ViewEngineResult`对象，表示请求成功，并向 MVC 提供待处理的视图。`NotFound`方法则创建一个`ViewEngineResult`对象，表示请求失败，并向 MVC 提供视图引擎在查找视图时所搜索的位置列表（这些位置将作为错误信息的一部分显示给开发者）。

视图引擎系统的另一个基础组件是`IView`接口，它用于描述视图提供的功能，无论这些视图是由哪个视图引擎创建的。以下是`IView`接口：

# IView 接口与视图引擎

```csharp
using Microsoft.AspNetCore.Mvc.Rendering;
using System.Threading.Tasks;
namespace Microsoft.AspNetCore.Mvc.ViewEngines {
    public interface IView {
        string Path { get; }
        Task RenderAsync(ViewContext context);
    }
}
```

`Path`属性返回视图的路径，这假设视图以文件形式存储在磁盘上。MVC 会调用`RenderAsync`方法来生成对客户端的响应。上下文数据通过`ViewContext`类的实例传递给视图，该类派生自`ActionContext`。除了从其父类继承的上下文属性（提供对请求、路由数据、控制器等的访问）之外，`ViewContext`类还提供了对渲染响应有用的属性，其中最有用的属性已在表 21-4 中描述。

### 表 21-4. 有用的 ViewContext 属性

| 名称 | 描述 |
| --- | --- |
| `ViewData` | 此属性返回一个`ViewDataDictionary`对象，其中包含控制器提供的视图数据。 |
| `TempData` | 此属性返回一个包含临时数据的字典（如第 17 章所述）。 |
| `Writer` | 此属性返回一个`TextWriter`，用于写入视图的输出。 |

这些属性中最有趣的是`ViewData`，它返回一个`ViewDataDictionary`对象。`ViewDataDictionary`类定义了许多有用的属性，用于访问视图模型、视图包和视图模型元数据。我在表 21-5 中描述了其中最有用的属性。

### 表 21-5. 有用的 ViewDataDictionary 属性

| 名称 | 描述 |
| --- | --- |
| `Model` | 此`object`属性返回控制器提供的模型数据。 |
| `ModelMetadata` | 此属性返回一个`ModelMetadata`对象，可用于反射模型数据的类型。 |
| `ModelState` | 此属性返回模型的状态，我将在第 27 章中描述。 |
| `Keys` | 此属性返回一个键值枚举，可用于访问`ViewBag`数据。 |

了解其工作原理——即`IViewEngine`、`ViewEngineResult`和`IView`如何协同工作——最简单的方法是创建一个视图引擎。我将创建一个简单的视图引擎，它只返回一种视图。该视图将渲染一个结果，其中包含关于请求以及操作方法产生的视图数据的信息。这种方法让我能够演示视图引擎的运行方式，而无需陷入解析视图模板和重新创建 Razor 提供的其他功能的泥潭。

## 创建自定义 IView

我将从创建`IView`接口的实现开始。我在示例项目中添加了一个`Infrastructure`文件夹，并创建了一个名为`DebugDataView.cs`的新类文件，如清单 21-3 所示。

```csharp
using System;
using System.Text;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.AspNetCore.Mvc.ViewEngines;
namespace Views.Infrastructure {
    public class DebugDataView : IView {
        public string Path => String.Empty;
        public async Task RenderAsync(ViewContext context) {
            context.HttpContext.Response.ContentType = "text/plain";
            StringBuilder sb = new StringBuilder();
            sb.AppendLine("---Routing Data---");
            foreach (var kvp in context.RouteData.Values) {
                sb.AppendLine($"Key: {kvp.Key}, Value: {kvp.Value}");
            }
            sb.AppendLine("---View Data---");
            foreach (var kvp in context.ViewData) {
                sb.AppendLine($"Key: {kvp.Key}, Value: {kvp.Value}");
            }
            await context.Writer.WriteAsync(sb.ToString());
        }
    }
}
```

*清单 21-3. Infrastructure 文件夹中 DebugDataView.cs 文件的内容*

当此视图被渲染时，它会使用`RenderAsync`方法的`ViewContext`参数获取路由数据和视图数据的详细信息并输出。响应是纯文本，因此我使用了上下文对象将响应的`Content-Type`头设置为`text/plain`。如果不这样做，ASP.NET 默认会使用`text/html`，这将导致浏览器将数据显示为一整行不间断的字符。

## 创建 IViewEngine 实现

视图引擎的目的是生成一个`ViewEngineResult`对象，该对象包含一个`IView`或一个已搜索过合适视图的位置列表。既然我已经有了一个可用的`IView`实现，就可以创建视图引擎了。我在`Infrastructure`文件夹中添加了一个名为`DebugDataViewEngine.cs`的类文件，其内容如清单 21-4 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.ViewEngines;
namespace Views.Infrastructure {
    public class DebugDataViewEngine : IViewEngine {
        public ViewEngineResult GetView(string executingFilePath, string viewPath,
            bool isMainPage) {
            return ViewEngineResult.NotFound(viewPath,
                new string[] { "(Debug View Engine - GetView)" });
        }
        public ViewEngineResult FindView(ActionContext context, string viewName,
            bool isMainPage) {
            if (viewName == "DebugData") {
                return ViewEngineResult.Found(viewName, new DebugDataView());
            } else {
                return ViewEngineResult.NotFound(viewName,
                    new string[] { "(Debug View Engine - FindView)" });
            }
        }
    }
}
```

*清单 21-4. Infrastructure 文件夹中 DebugDataViewEngine.cs 文件的内容*

此视图引擎中的`GetView`方法始终返回`NotFound`响应。`FindView`方法只支持一个名为`DebugData`的视图。当收到对该名称视图的请求时，它会返回`DebugDataView`类的新实例，如下所示：

```csharp
...
if (viewName == "DebugData") {
    return ViewEngineResult.Found(viewName, new DebugDataView());
}
...
```

如果我要实现一个完整的视图引擎，我会利用这个机会搜索模板。但就目前而言，这个简单的示例只需要`DebugDataView`类的新实例。如果收到对`DebugData`之外视图的请求，我会创建一个`NotFound`响应，如下所示：

```csharp
...
return ViewEngineResult.NotFound(viewName,
    new string[] { "(Debug View Engine - FindView)" });
...
```

`ViewEngineResult.NotFound`方法假设视图引擎有需要查找视图的位置。这是一个合理的假设，因为视图通常是存储在项目中的模板文件。在这种情况下，我没有需要查找的位置，因此只返回一个虚拟位置，该位置将指示调用的是哪个方法来定位视图。

## 注册自定义视图引擎

视图引擎通过在`Startup`类中配置`MvcViewOptions`对象来注册，如清单 21-5 所示。

```markdown
# 自定义视图引擎

清单 21-5. 在 `Startup.cs` 文件中注册自定义视图引擎

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Mvc;
using Views.Infrastructure;
namespace Views {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
services.Configure(options => {
options.ViewEngines.Insert(0, new DebugDataViewEngine());
});
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```

`MvcViewOptions`类定义了一个`ViewEngines`属性，它是一个`IViewEngine`对象的集合。Razor 通过`AddMvc`方法被添加到`ViewEngine`集合中，而我则用自定义类补充了默认视图引擎。

当 MVC 从操作方法接收到`ViewResult`时，它会调用`MvcViewOptions.ViewEngines`集合中每个视图引擎的`FindView`方法，直到收到一个通过`Found`方法创建的`ViewEngineResult`。

如果两个或多个引擎能够处理同一视图名称的请求，则引擎添加到`ViewEngines.Engines`集合中的顺序至关重要。如果你希望你的视图优先，则应将其插入到视图引擎集合的开头，如清单 21-5 所示。

## 测试视图引擎

当应用程序启动时，浏览器会自动导航到项目的根 URL，该 URL 将映射到`Home`控制器中的`Index`操作。操作方法使用`View`方法返回一个指定了`DebugData`视图的`ViewResult`。

MVC 将转向视图引擎集合并开始调用它们的`FindView`方法。由于请求的视图是自定义视图引擎设置要处理的视图，因此它为 MVC 提供了一个视图，该视图产生的结果如图 21-1 所示。

![A338050_7_En_21_Fig1_HTML.jpg](img/A338050_7_En_21_Fig1_HTML.jpg)

图 21-1. 使用自定义视图引擎

要查看当没有视图引擎可以提供视图时会发生什么，请请求`/Home/List` URL。这将创建一个指定名为`List`的视图的`ViewResult`，而 Razor 和自定义视图引擎都无法提供该视图。你将看到如图 21-2 所示的错误。

![A338050_7_En_21_Fig2_HTML.jpg](img/A338050_7_En_21_Fig2_HTML.jpg)

图 21-2. 请求无法提供的视图

你可以看到，自定义视图引擎生成的消息会与 Razor 检查过的位置一起，在已搜索`List`视图的位置列表中报告。

如果我想确保只使用我的视图引擎，则必须调用视图引擎集合上的`Clear`方法来移除 Razor，如清单 21-6 所示。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Mvc;
using Views.Infrastructure;
namespace Views {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
services.Configure(options => {
options.ViewEngines.Clear();
options.ViewEngines.Insert(0, new DebugDataViewEngine());
});
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```

清单 21-6. 在 Views 项目的 `Startup.cs` 文件中移除其他视图引擎

如果你启动应用程序并再次导航到`/Home/List`，则只会使用自定义视图引擎，如图 21-3 所示。

![A338050_7_En_21_Fig3_HTML.jpg](img/A338050_7_En_21_Fig3_HTML.jpg)

图 21-3. 在示例应用程序中仅使用自定义视图引擎

## 使用 Razor 引擎

在上一节中，我通过仅实现两个接口就创建了一个自定义视图引擎。诚然，我最终得到的是一个生成丑陋内容的简单东西，但你看到了 MVC 使得添加或替换核心功能变得多么容易。

视图引擎的复杂性来自于视图模板系统，该系统包括代码片段、支持布局和性能优化。我在简单的自定义视图引擎中没有做这些事情——而且也没有太大必要——因为内置的 Razor 引擎提供了所有这些功能以及更多。事实上，几乎所有 MVC 应用程序所需的功能都可以在 Razor 中找到。只有极少数项目需要费心创建自定义视图引擎。

我在第 5 章中向你介绍了 Razor 语法的基础知识，在本节中，我将向你展示如何使用其他功能来创建和渲染 Razor 视图。你还将学习如何自定义 Razor 引擎。

### 准备示例项目

需要对示例项目进行一些更改才能利用 Razor。首先，我更改了`Home`控制器的`Index`操作，使其选择默认视图并提供一些模型数据，如清单 21-7 所示。

```csharp
using System;
using Microsoft.AspNetCore.Mvc;
namespace Views.Controllers {
public class HomeController : Controller {
public ViewResult Index() =>
View(new string[] { "Apple", "Orange", "Pear" });
public ViewResult List() => View();
}
}
```

清单 21-7. 更改 Controllers 文件夹中 `HomeController.cs` 文件的 `Index` 操作

为了给`Index`操作方法提供一个视图，我创建了`Views/Home`文件夹，并添加了一个名为`Index.cshtml`的视图文件，其内容如清单 21-8 所示。

```html
@model string[]
@{ Layout = null; }

Razor

This is a list of fruit names:
@foreach (string name in Model) {
@name
}
```

清单 21-8. `Views/Home` 文件夹中 `Index.cshtml` 文件的内容

该视图依赖于 Bootstrap CSS 库。为了将 Bootstrap 添加到示例项目中，我使用 Bower 配置文件模板在项目的根文件夹中创建了`bower.json`文件，并添加了如清单 21-9 所示的内容。

```json
{
"name": "asp.net",
"private": true,
"dependencies": {
"bootstrap": "4.0.0-alpha.6"
}
}
```

清单 21-9. `bower.json` 文件的内容
```

我在`Views`文件夹中创建了一个名为`_ViewImports.cshtml`的视图导入文件，其中包含如清单 21-10 所示的表达式，以启用内置的标签助手。

```html
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

清单 21-10. Views 文件夹中 `_ViewImports.cshtml` 文件的内容

最后的准备步骤是在`Startup`类中重置视图引擎，以移除自定义引擎并移除禁用 Razor 的`Clear`方法调用，如清单 21-11 所示。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Mvc;
using Views.Infrastructure;
namespace Views {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
//services.Configure(options => {
//    options.ViewEngines.Clear();
//    options.ViewEngines.Insert(0, new DebugDataViewEngine());
//});
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```

清单 21-11. 在 `Startup.cs` 文件中重置视图引擎

如果运行该项目，您将看到如图 21-4 所示的结果。

![A338050_7_En_21_Fig4_HTML.jpg](img/A338050_7_En_21_Fig4_HTML.jpg)

图 21-4. 运行示例应用程序

## 揭秘 Razor 视图

稍微了解 Razor 的工作原理，有助于将大量功能置于上下文中理解，并揭开 CSHTML 文件处理过程的神秘面纱。

那么，Razor 是如何将 HTML 元素和 C# 语句混合，并为 HTTP 响应生成内容的呢？答案既简单又巧妙，它建立在您在前几章中已经学过的 MVC 功能之上。Razor 将 CSHTML 文件转换为 C# 类，编译它们，然后在每次需要视图生成结果时创建新的实例。以下是 Razor 为清单 21-8 中所示的 `Index.cshtml` 视图创建的 C# 类：

```csharp
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Razor;
using Microsoft.AspNetCore.Mvc.Razor.Internal;
using Microsoft.AspNetCore.Mvc.Rendering;
namespace Asp {
public class ASPV_Views_Home_Index_cshtml : RazorPage {
public IUrlHelper Url { get; private set; }
public IViewComponentHelper Component { get; private set; }
public IJsonHelper Json { get; private set; }
public IHtmlHelper Html { get; private set; }
public override async Task ExecuteAsync() {
Layout = null;
WriteLiteral(@"

Razor

This is a list of fruit names:");
foreach (string name in Model) {
WriteLiteral("");
Write(name);
WriteLiteral("");
}
WriteLiteral("");
}
}
}
```

我整理了类中的代码，使其更易于阅读，并移除了 Razor 在生成类时为检测而添加的一些 C# 语句。我将在接下来的章节中分解这个类，并解释编译后的视图是如何工作的。

> **注意**
>
> 过去，查看早期版本 Razor 创建的类很容易，因为每个视图都会在磁盘上生成一个 C# 文件，然后编译以供应用程序使用。检查类只需找到正确的文件即可。当前版本的 Razor 依赖于 C# 编译器的进步，允许在内存中生成和编译代码，这提高了性能，但也使得查看具体发生了什么变得更加困难。为了得到前面展示的类，我不得不重新利用 ASP.NET Core MVC 源代码中包含的一些单元测试，这些测试为我提供了 Razor 定位和处理视图文件所依赖的类的模拟实现。这在日常开发中您不需要做，但这个过程能揭示很多关于视图工作原理的信息。

### 理解类名

最好的起点是 Razor 创建的类的名称。

```csharp
...
public class ASPV_Views_Home_Index_cshtml : RazorPage {
...
```

Razor 需要某种方式将 CSHTML 文件的名称和路径转换为其在解析文件时创建的类，它通过在类名中编码这些信息来实现这一点。Razor 在类名前加上 `ASPV`，然后是项目名称、控制器名称，最后是视图文件名；这种组合使得当 MVC 通过本章前面描述的 `IViewEngine` 请求视图时，可以轻松检查某个类是否可用。

### 理解基类

Razor 的许多核心功能（例如能够将视图模型引用为 `@Model`）之所以成为可能，是因为生成的类所派生的基类。

```csharp
...
public class ASPV_Views_Home_Index_cshtml : RazorPage {
...
```

视图类继承自 `RazorPage` 类，或者如果使用了 `@model` 指令指定了模型类型，则继承自 `RazorPage<T>` 类。`RazorPage` 类提供了可在 CSHTML 文件中使用的方法和属性，以访问 MVC 功能，其中最有用的在表 21-6 中进行了描述。

表 21-6. 视图开发中实用的 `RazorPage<T>` 属性

| 名称 | 描述 |
| --- | --- |
| `Model` | 此属性返回由操作方法提供的模型数据。 |
| `ViewData` | 此属性返回一个 `ViewDataDictionary` 对象，该对象提供对其他视图数据功能的访问。 |
| `ViewContext` | 此属性返回一个 `ViewContext` 对象，如表 21-4 所述。 |
| `Layout` | 此属性用于指定布局，如第 5 章所述，并在本章的“使用布局节”部分中再次提及。 |
| `ViewBag` | 此属性提供对视图包对象的访问，如第 17 章所述。 |
| `TempData` | 此属性提供对临时数据的访问，如第 17 章所述。 |
| `Context` | 此属性返回一个 `HttpContext` 对象，该对象描述当前请求和正在准备的响应。 |
| `User` | 此属性返回与此请求关联的用户配置文件。有关用户身份验证和授权的详细信息，请参见第 28 章。 |
| `RenderSection()` | 此方法用于将视图中的内容节插入到布局中，如本章的“使用布局节”部分所述。 |
| `RenderBody()` | 此方法将视图中未包含在节中的所有内容插入到布局中。有关详细信息，请参见“使用布局节”。 |
| `IsSectionDefined()` | 此方法用于确定视图是否定义了一个节。 |

### 理解 Razor Pages

在 ASP.NET Core 2 中，微软增加了对 Razor Pages 的支持，这打破了 MVC 模型，并将支持视图所需的代码关联到一个与 Razor 视图关联的文件中。这与 ASP.NET Web Forms 的结构类似，是一种微软定期回归的设计方法，试图在避免旧版 Web Pages 平台缺点（在第 1 章中描述过）的同时，重新捕捉其简单性。

不要将本节描述的 `RazorPage` 基类与 Razor Pages 功能混淆。尽管它们名称相似，但 `RazorPage` 基类为 MVC 框架使用的 Razor 视图引擎提供了基础。本书不描述 Razor Pages 功能，因为它不符合 MVC 模型，也不是 MVC 平台的一部分。

Razor 还提供了一些可在视图中用于生成内容的辅助属性，如表 21-7 所述。

**表 21-7.** Razor 辅助属性

| 名称 | 描述 |
| --- | --- |
| `HtmlEncoder` | 此属性返回一个 `HtmlEncoder` 对象，可用于安全地对视图中的 HTML 内容进行编码。 |
| `Component` | 此属性返回一个视图组件帮助器，如第 22 章所述。 |
| `Json` | 此属性返回一个 JSON 帮助器，如“向视图添加 JSON 内容”一节所述。 |
| `Url` | 此属性返回一个 URL 帮助器，可用于使用路由配置生成 URL，如第 16 章所述。 |
| `Html` | 此属性返回一个 HTML 帮助器，可用于生成动态内容。此功能在很大程度上已被标签帮助器取代，但仍用于分部视图，如本章“使用分部视图”一节所述。 |

表 21-6 和表 21-7 中描述的属性是你在日常 MVC 开发中用于访问模型数据、配置视图和执行其他重要任务的属性。这些属性揭开了使用 Razor 的神秘面纱，并将其牢固地置于广为人知的 C# 世界中。例如，当你使用 `@Model` 指令访问视图模型对象或使用 `@TempData` 检索临时数据值时，你引用的正是由 `RazorPage` 类定义的属性。

## 理解视图渲染

除了为开发者提供功能的属性和方法之外，`RazorPage` 类还负责通过其 `ExecuteAsync` 方法生成响应内容。此方法展示了 Razor 如何将 `Index.cshtml` 文件处理为一组 C# 语句：

```
...
public override async Task ExecuteAsync() {
Layout = null;
WriteLiteral(@"

Razor

This is a list of fruit names:");
foreach (string name in Model) {
WriteLiteral("");
Write(name);
WriteLiteral("");
}
WriteLiteral("");
}
...
```

数据值（例如来自 `Model` 属性的值）通过 `Write` 方法发送给客户端，该方法会对字符串进行转义，使其不会被浏览器解释为 HTML 元素。这一点很重要，因为它可以防止恶意数据值向应用程序的输出中添加内容。`WriteLiteral` 方法不会转义字符串，用于 `Index.cshtml` 文件中的静态内容，当然，浏览器应将这些内容解释为 HTML 元素。结果是，CSHTML 文件的静态和动态内容都包含在一个常规的 C# 类中，并通过一个简单的方法调用来发出。

## 向 Razor 视图添加动态内容

视图的全部目的是让你能够向用户呈现领域模型的部分内容。为此，你需要能够向视图添加动态内容。动态内容在运行时生成，并且每个请求都可能不同。这与静态内容（例如 HTML）相反，静态内容是在编写应用程序时创建的，并且每个请求都相同。你可以通过表 21-8 中描述的不同方式向视图添加动态内容。

**表 21-8.** 向视图添加动态内容

| 技术 | 使用时机 |
| --- | --- |
| 内联代码 | 用于小型、自包含的视图逻辑片段，例如 `if` 和 `foreach` 语句。这是在视图中创建动态内容的基本工具，其他一些方法都建立在此基础之上。我在第 5 章中介绍了此技术，此后各章中你已看到无数示例。 |
| 标签帮助器 | 用于在 HTML 元素上生成属性。我在第 23、24 和 25 章中描述了标签帮助器。 |
| 节 | 用于创建将在特定位置插入到布局中的内容节，如本节后面所述。 |
| 分部视图 | 用于在视图之间共享视图标记的子部分。分部视图可以包含内联代码、HTML 帮助器方法以及对其他分部视图的引用。分部视图不调用操作方法，因此不能用于执行业务逻辑。分部视图将在本节后面描述。 |
| 视图组件 | 用于创建需要包含业务逻辑的可重用 UI 控件或小部件。我在第 22 章中描述了视图组件。 |

### 使用布局节

Razor 视图引擎支持节的概念，它允许你在布局内提供内容区域。Razor 节可以更好地控制视图的哪些部分插入到布局中以及它们放置的位置。为了演示节的功能，我编辑了 `/Views/Home/Index.cshtml` 文件，如清单 21-12 所示。

```
@model string[]
@{ Layout = "_Layout"; }
@section Header {

@foreach (string str in new [] {"Home", "List", "Edit"}) {
@str
}

}
This is a list of fruit names:
@foreach (string name in Model) {
@name
}
@section Footer {

This is the footer

}
清单 21-12.
在 Views/Home 文件夹的 Index.cshtml 文件中定义节
```

我已从视图中移除了一些 HTML 元素，并设置了 `Layout` 属性，以指定应使用名为 `_Layout.cshtml` 的布局文件来渲染内容。

我还向视图添加了一些节。节是使用 Razor `@section` 表达式后跟节名称来定义的。我创建了名为 `Header` 和 `Footer` 的节。节的内容包含你在其他示例中在节外看到的 HTML 标记和 Razor 表达式的常见组合。

节在视图中定义，但在布局中使用 `@RenderSection` 表达式应用。为了演示其工作原理，我创建了 `Views/Shared` 文件夹，并添加了一个名为 `_Layout.cshtml` 的布局，其内容如清单 21-13 所示。

```
@ViewBag.Title

@RenderSection("Header")

This is part of the layout

@RenderBody()

This is part of the layout

@RenderSection("Footer")

This is part of the layout

清单 21-13.
Views/Shared 文件夹中 _Layout.cshtml 文件的内容
```

当 Razor 解析布局时，`RenderSection` 帮助器方法会被视图中具有指定名称的节的内容所替换。视图中未包含在节内的部分会使用 `RenderBody` 帮助器插入到布局中。

你可以通过启动应用程序来查看节的效果，如图 21-5 所示。我使用了一些 Bootstrap 样式来帮助清晰地显示输出的哪些部分来自视图，哪些部分来自布局。这个结果并不美观，但它清晰地演示了如何将视图中的内容区域放置到布局中的特定位置。

![A338050_7_En_21_Fig5_HTML.jpg](img/A338050_7_En_21_Fig5_HTML.jpg)

**图 21-5.** 在视图中使用节将内容定位到布局中

> **注意：** 视图只能定义布局中引用的节。如果你尝试在视图中定义布局中没有对应 `@RenderSection` 表达式的节，MVC 将抛出异常。

将节与视图的其余部分混合在一起并不常见。惯例是在视图的开头或结尾定义节，以便更容易看出哪些内容区域将被视为节，哪些将被 `RenderBody` 帮助器捕获。另一种方法是完全用节来定义视图，包括一个用于正文的节，如清单 21-14 所示。

```
@model string[]
@{ Layout = "_Layout"; }
@section Header {

@foreach (string str in new [] {"Home", "List", "Edit"}) {
@str
}

}
@section Body {
This is a list of fruit names:
@foreach (string name in Model) {
@name
}
}
@section Footer {
```

这是页脚

```
}
清单 21-14. 在 Views/Home 文件夹的 Index.cshtml 文件中使用 Razor 区域定义视图
```

我发现这能让视图更清晰，并减少 `RenderBody` 捕获无关内容的可能性。要使用这种方法，我必须将对 `RenderBody` 帮助器的调用替换为 `RenderSection("Body")`，如清单 21-15 所示。

## 测试区域

你可以从布局中检查视图是否定义了特定区域。这是一种有用的方法，可以在视图不需要或不想提供特定内容时为区域提供默认内容。我修改了`_Layout.cshtml`文件，以检查是否定义了`Footer`区域，如清单 21-16 所示。

```
@ViewBag.Title

@RenderSection("Header")

这是布局的一部分

@RenderSection("Body")

这是布局的一部分

@if (IsSectionDefined("Footer")) {
@RenderSection("Footer")
} else {
这是默认页脚
}

这是布局的一部分

清单 21-16. 在 Views/Shared 文件夹的 _Layout.cshtml 文件中检查是否定义了区域
```

`IsSectionDefined`帮助器接受你想要检查的区域名称，如果正在渲染的视图定义了该区域，则返回`true`。在示例中，我使用这个帮助器来确定当视图没有定义`Footer`区域时，是否应该渲染一些默认内容。

## 渲染可选区域

默认情况下，视图必须包含布局中所有存在`RenderSection`调用的区域。如果缺少区域，MVC 将向用户报告异常。为了演示，我在`_Layout.cshtml`文件中为名为`scripts`的区域添加了一个新的`RenderSection`调用，如清单 21-17 所示。

```
@ViewBag.Title

@RenderSection("Header")

这是布局的一部分

@RenderSection("Body")

这是布局的一部分

@if (IsSectionDefined("Footer")) {
@RenderSection("Footer")
} else {
这是默认页脚
}
@RenderSection("scripts")

这是布局的一部分

清单 21-17. 在 Views/Shared 文件夹的 _Layout.cshtml 文件中渲染一个不存在的区域
```

当你启动应用程序，Razor 引擎尝试渲染布局和视图时，你将看到如图 21-6 所示的错误。

![A338050_7_En_21_Fig6_HTML.jpg](img/A338050_7_En_21_Fig6_HTML.jpg)

图 21-6. 缺少区域时显示的错误

你可以使用`IsSectionDefined`方法来避免对视图未定义的区域进行`RenderSection`调用，但更优雅的方法是使用可选区域，即向`RenderSection`方法传递一个额外的`false`参数，如清单 21-18 所示。

```
...
@RenderSection("scripts", false)
...
清单 21-18. 使区域变为可选
```

这将创建一个可选区域，如果视图定义了该区域，其内容将被插入到结果中；否则不会抛出异常。

## 使用分部视图

你经常需要在应用程序的多个不同位置使用相同的 Razor 标签和 HTML 标记片段。与其重复内容，不如使用分部视图，它们是包含标签和标记片段的独立视图文件，可以被包含在其他视图中。在本节中，我将向你展示如何创建和使用分部视图，解释它们的工作原理，并演示可用于将视图数据传递给分部视图的技术。

### 创建分部视图

分部视图只是普通的 CSHTML 文件，是它们的使用方式使其与常规的 Razor 视图区分开来。Visual Studio 提供了一些工具支持来创建预填充的分部视图，但创建分部视图最简单的方法是使用 MVC 视图页面项模板创建一个常规视图。为了演示，我在`Views/Home`文件夹中添加了一个名为`MyPartial.cshtml`的文件，并添加了清单 21-19 所示的内容。

```
这是来自分部视图的消息。
这是一个指向 Index 操作的链接

清单 21-19. Views/Home 文件夹中 MyPartial.cshtml 文件的内容
```

我想演示你可以在分部视图中混合静态和动态内容，所以我定义了一条简单的消息，并添加了一个使用标签帮助器的锚点元素。

### 应用分部视图

通过从另一个视图中调用`@Html.Partial`表达式来使用分部视图。为了演示，我在`Views/Home`文件夹中创建了一个名为`List.cshtml`的新文件，并添加了清单 21-20 所示的内容。

```
@{ Layout = null; }

Razor

这是列表视图
@Html.Partial("MyPartial")

清单 21-20. Views/Home 文件夹中 List.cshtml 文件的内容
```

`Partial`方法是一个扩展方法，应用于 Razor 从视图文件生成的类中的`Html`属性。这是一个 HTML 帮助器的例子，在早期版本的 MVC 中，它曾是视图中生成动态内容的方式，但现已大部分被标签帮助器取代。传递给`Partial`方法的参数是分部视图的名称，其内容将被插入到发送给客户端的输出中。

**提示：** Razor 查找分部视图的方式与查找常规视图相同（在`Views/<controller>`和`Views/Shared`文件夹中）。这意味着你可以创建特定于控制器的分部视图专用版本，并覆盖`Shared`文件夹中同名的分部视图。

你可以通过启动应用程序并导航到`/Home/List` URL 来查看使用分部视图的效果，如图 21-7 所示。

![A338050_7_En_21_Fig7_HTML.jpg](img/A338050_7_En_21_Fig7_HTML.jpg)

图 21-7. 使用分部视图

### 使用强类型分部视图

你可以创建强类型分部视图，并为它们提供视图模型对象，以便在渲染分部视图时使用。为了演示此功能，我在`Views/Home`文件夹中创建了一个名为`MyStronglyTypedPartial.cshtml`的新视图文件，并添加了清单 21-21 所示的内容。

```
@model IEnumerable

这是来自分部视图的消息。

@foreach (string str in Model) {
@str
}

清单 21-21. Views/Home 文件夹中 MyStronglyTypedPartial.cshtml 文件的内容
```

视图模型类型使用标准的`@model`表达式定义，我使用`@foreach`循环将视图模型对象的内容显示为 HTML 列表中的项。为了演示此分部视图的使用，我更新了`/Views/Common/List.cshtml`文件，如清单 21-22 所示。

```
@{ Layout = null; }

Razor

这是列表视图
@Html.Partial("MyStronglyTypedPartial",
new string[] { "Apple", "Orange", "Pear" })

清单 21-22. 在 Views/Common 文件夹的 List.cshtml 文件中使用强类型分部视图
```

与上一个示例的不同之处在于，我向`Partial`帮助器方法传递了一个额外的参数，该参数提供了视图模型。你可以通过启动应用程序并导航到`/Home/List` URL 来查看强类型分部视图的使用情况，如图 21-8 所示。

![A338050_7_En_21_Fig8_HTML.jpg](img/A338050_7_En_21_Fig8_HTML.jpg)

图 21-8. 使用强类型分部视图

## 向视图添加 JSON 内容

JSON 通常被包含在视图中，为客户端 JavaScript 代码提供可用于动态生成内容的数据。为了准备这个示例，我通过编辑`bower.json`文件将 jQuery 包添加到了应用程序中，如清单 21-23 所示。这将使得当 JSON 数据作为 HTML 文档的一部分被浏览器接收时，更容易处理这些数据。

```
{
"name": "asp.net",
"private": true,
"dependencies": {
"bootstrap": "4.0.0-alpha.6",
"jquery": "3.2.1"
}
}
清单 21-23.
在 bower.json 文件中添加 jQuery
```

清单 21-24 展示了添加到`List.cshtml`视图中的内容，该视图使用 Razor 将 JSON 数据包含在发送给浏览器的响应中。

```
@{ Layout = null; }

Razor

@Json.Serialize(new string[] { "Apple", "Orange", "Pear" })

This is the List View

清单 21-24.
在 Views/Common 文件夹的 List.cshtml 文件中使用 JSON 数据
```

`@Json.Serialize`表达式接受一个对象并将其序列化为 JSON 格式。在清单中，我在视图中添加了一个包含 JSON 数据的`script`元素。当视图被渲染并发送到浏览器时，它会包含一个如下所示的元素：

```
...
["Apple","Orange","Pear"]
...
```

为了使用这些 JSON 数据，清单 21-25 展示了添加 jQuery 库和一些内联 JavaScript 代码，这些代码使用 jQuery 解析 JSON 数据并动态创建一些 HTML 元素。

```
@{ Layout = null; }

Razor

@Json.Serialize(new string[] { "Apple", "Orange", "Pear" })

$(document).ready(function () {
var list = $("#list")
JSON.parse($("#jsonData").text()).forEach(function (val) {
console.log("Val: " + val);
list.append($("<li>").text(val));
});
});

This is the List View

清单 21-25.
在 Views/Common 文件夹的 List.cshtml 文件中使用 JSON 数据
```

如果你运行示例应用程序并请求`/Home/List` URL，你将看到图 21-9 所示的内容。这并不是 JSON 数据最激动人心的用途，但它确实演示了如何将 JSON 数据包含在视图中。

![A338050_7_En_21_Fig9_HTML.jpg](img/A338050_7_En_21_Fig9_HTML.jpg)

图 21-9. 在视图中使用 JSON 数据

## 配置 Razor

Razor 可以使用`RazorViewEngineOptions`类进行配置，该类定义在`Microsoft.AspNetCore.Mvc.Razor`命名空间中。这个类定义了两个配置属性，如表 21-9 所述。

表 21-9. RazorViewEngineOptions 属性

| 名称 | 描述 |
| --- | --- |
| `FileProvider` | 此属性用于设置向 Razor 提供文件和目录内容的对象。该功能由`Microsoft.AspNetCore.FileProviders.IFileProvider`接口定义，默认实现是`PhysicalFileProvider`，它从磁盘读取文件。 |
| `ViewLocationExpanders` | 此属性用于配置视图扩展器，这些扩展器用于改变 Razor 定位视图的方式。 |

提示：如果你真的想深入研究，你可以通过创建实现`Microsoft.AspNetCore.Mvc.Razor`命名空间中接口的类，并在`Startup`类中向服务提供者注册它们来替换内部的 Razor 组件。这是大多数开发者永远不需要做的事情，也不应该轻易尝试，但如果你想完全控制应用程序中内容的处理方式，这是一个有用的选项。从[`http://github.com/aspnet`](http://github.com/aspnet)下载 Razor 源代码即可开始。

`FileProvider`属性并不是许多应用程序需要更改的属性，因为从磁盘读取视图文件正是大多数项目所需要的，并且 Razor 仅在应用程序首次运行时使用该提供者加载视图以便编译。然而，`ViewLocationExpanders`属性更有用，因为它允许应用程序将自定义逻辑应用于 Razor 定位视图的方式。

## 理解视图位置扩展器

Razor 使用视图位置扩展器来构建一个应被搜索的位置列表。视图位置扩展器实现了`IViewLocationExpander`接口，其定义如下：

```csharp
using System.Collections.Generic;
namespace Microsoft.AspNetCore.Mvc.Razor {
public interface IViewLocationExpander {
void PopulateValues(ViewLocationExpanderContext context);
IEnumerable<string> ExpandViewLocations(ViewLocationExpanderContext context,
IEnumerable<string> viewLocations);
}
}
```

在接下来的章节中，我将解释视图位置扩展器的工作原理，并创建一个`IViewLocationExpander`接口的自定义实现。为了准备创建视图位置扩展器，在清单 21-26 中，我更改了`Home`控制器的`Index`操作方法，使其请求一个不存在的视图。由此产生的错误消息将显示 Razor 搜索该视图的位置以及视图位置扩展器对它们的影响。

```csharp
using System;
using Microsoft.AspNetCore.Mvc;
namespace Views.Controllers {
public class HomeController : Controller {
public ViewResult Index() =>
View("MyView", new string[] { "Apple", "Orange", "Pear" });
public ViewResult List() => View();
}
}
```

清单 21-26. 在 Controllers 文件夹的 HomeController.cs 文件中请求一个不存在的视图

如果你启动应用程序并请求默认 URL，你将在错误消息中看到默认的视图搜索位置，如下所示：

```
/Views/Home/MyView.cshtml
/Views/Shared/MyView.cshtml
```

## 创建一个简单的视图位置扩展器

最简单的视图位置扩展器只是改变 Razor 查找所有视图的位置集合。这是通过实现`ExpandViewLocations`方法并返回你想要支持的位置列表来完成的。为了演示，我在`Infrastructure`文件夹中添加了一个名为`SimpleExpander.cs`的类文件，并创建了清单 21-27 中所示的类。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc.Razor;
namespace Views.Infrastructure {
public class SimpleExpander : IViewLocationExpander {
public void PopulateValues(ViewLocationExpanderContext context) {
// do nothing - not required
}
public IEnumerable<string> ExpandViewLocations(
ViewLocationExpanderContext context,
IEnumerable<string> viewLocations) {
foreach (string location in viewLocations) {
yield return location.Replace("Shared", "Common");
}
yield return "/Views/Legacy/{1}/{0}/View.cshtml";
}
}
}
```

清单 21-27. Infrastructure 文件夹中 SimpleExpander.cs 文件的内容

Razor 在需要搜索位置列表时调用`ExpandViewLocations`方法，并将默认位置作为字符串序列通过`viewLocations`参数提供。位置被表示为带有操作名称和控制器名称占位符的模板。以下是在不使用路由区域的应用程序中默认使用的位置模板：

```
"/Views/{1}/{0}.cshtml"
"/Views/Shared/{0}.cshtml"
```

占位符`{0}`用于引用操作方法的名称，`{1}`是控制器名称的占位符。视图位置扩展器的工作是返回应被搜索的位置集合，在清单中，我使用`string.Replace`方法将默认位置中的`Shared`更改为`Common`，并添加了我自己的遵循不同文件和文件夹结构的位置。

## 应用视图位置扩展器

在清单 21-28 中，我通过在 `Startup` 类中配置 Razor 来设置视图位置扩展器。`ViewLocationExpanders` 属性返回一个 `List<IViewLocationExpander>` 对象，我对其调用了 `Add` 方法。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Mvc;
using Views.Infrastructure;
using Microsoft.AspNetCore.Mvc.Razor;
namespace Views {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
services.Configure(options => {
options.ViewLocationExpanders.Add(new SimpleExpander());
});
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```

清单 21-28：在 `Startup.cs` 文件中配置 Razor

如果运行该示例，错误消息将显示自定义视图位置扩展器提供给 Razor 的位置集合。

```
/Views/Home/MyView.cshtml
/Views/Common/MyView.cshtml
/Views/Legacy/Home/MyView/View.cshtml
```

## 为请求选择特定视图

视图位置扩展器可以轻松更改所有请求的搜索位置，但也可以更改单个请求的搜索位置。在前一个示例中，我只实现了 `ExpandViewLocations` 方法，但真正的强大之处在于 `PopulateValues` 方法，它是 `IViewLocationExpander` 接口中的另一个方法。

每次 Razor 需要视图时，它都会调用其视图位置扩展器的 `PopulateValues` 方法，并提供一个 `ViewLocationExpanderContext` 对象作为上下文数据。`ViewLocationExpanderContext` 类定义了表 21-10 中所示的属性。

表 21-10：`ViewLocationExpanderContext` 属性

| 名称 | 描述 |
| --- | --- |
| `ActionContext` | 此属性返回一个 `ActionContext` 对象，该对象描述了请求视图的动作方法，并包含有关请求和响应的详细信息。 |
| `ViewName` | 此属性返回动作方法请求的视图名称。 |
| `ControllerName` | 此属性返回包含该动作方法的控制器名称。 |
| `AreaName` | 此属性返回包含该控制器的区域名称（如果已定义区域）。 |
| `IsMainPage` | 如果 Razor 正在查找分部视图，此属性返回 `false`；否则返回 `true`。 |
| `Values` | 此属性返回一个 `IDictionary<string, string>`，视图位置扩展器向其添加唯一标识请求类别的键/值对，如下文所述。 |

`PopulateValues` 方法的目的是通过向上下文对象的 `Values` 属性返回的字典中添加键/值对来对请求进行分类。Razor 不关心请求如何分类，填充字典的方法完全由视图位置扩展器决定。通过一个示例最容易解释这一点，因此我在 `Infrastructure` 文件夹中添加了一个名为 `ColorExpander.cs` 的类文件，并用它来定义清单 21-29 中所示的类。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc.Razor;
namespace Views.Infrastructure {
public class ColorExpander : IViewLocationExpander {
private static Dictionary Colors
= new Dictionary {
["red"] = "Red", ["green"] = "Green", ["blue"] = "Blue"
};
public void PopulateValues(ViewLocationExpanderContext context) {
var routeValues = context.ActionContext.RouteData.Values;
string color;
if (routeValues.ContainsKey("id")
&& Colors.TryGetValue(routeValues["id"] as string, out color)
&& !string.IsNullOrEmpty(color)) {
context.Values["color"] = color;
}
}
public IEnumerable ExpandViewLocations(
ViewLocationExpanderContext context,
IEnumerable viewLocations) {
string color;
context.Values.TryGetValue("color", out color);
foreach (string location in viewLocations) {
if (!string.IsNullOrEmpty(color)) {
yield return location.Replace("{0}", color);
} else {
yield return location;
}
}
}
}
}
```

清单 21-29：`Infrastructure` 文件夹中 `ColorExpander.cs` 文件的内容

`PopulateValues` 方法使用 `ActionContext` 获取路由数据，并查找 `id` URL 段的值。如果存在 `id` 段且其值为 `red`、`green` 或 `blue`，则视图位置扩展器会向 `Values` 字典添加一个 `color` 属性。这就是分类过程：`id` 段匹配颜色的请求会被归类为具有 `color` 键，其值派生自该段的值。

接下来，Razor 调用 `ExpandViewLocations` 方法，并提供与 `PopulateValues` 方法相同的上下文对象。这允许视图位置扩展器查看先前执行的分类，并生成 Razor 应查找视图的位置集合。在示例中，我使用 `string.Replace` 方法将 `{0}` 占位符替换为颜色名称。

**提示**

Razor 会为每个视图请求调用 `PopulateValues` 方法，但会缓存 `ExpandViewLocations` 方法返回的搜索位置集合。这意味着对于后续请求，如果 `PopulateValues` 方法生成相同的分类键和值集合，则无需调用 `ExpandViewLocations` 方法。

在清单 21-30 中，我配置 Razor 使用 `ColorExpander` 类。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Mvc;
using Views.Infrastructure;
using Microsoft.AspNetCore.Mvc.Razor;
namespace Views {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
services.Configure(options => {
options.ViewLocationExpanders.Add(new SimpleExpander());
options.ViewLocationExpanders.Add(new ColorExpander());
});
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```

清单 21-30：在 Views 文件夹的 `Startup.cs` 文件中添加视图位置扩展器

您可以通过启动应用程序并请求`/Home/Index/red` URL 来查看新视图位置扩展器的效果，这将导致 Razor 在以下位置进行搜索：

```
/Views/Home/Red.cshtml
/Views/Common/Red.cshtml
/Views/Legacy/Home/Red/View.cshtml
```

类似地，请求`/Home/Index/green` URL 将导致 Razor 在以下位置进行搜索：

```
/Views/Home/Green.cshtml
/Views/Common/Green.cshtml
/Views/Legacy/Home/Green/View.cshtml
```

注册视图位置扩展器的顺序很重要，因为一个扩展器的`ExpandViewLocations`方法生成的位置集将作为列表中下一个扩展器的`viewLocations`参数。你可以在之前显示的位置中看到这一点，其中`Views/Common`和`Views/Legacy`位置由`SimpleExpander`类生成，该类在`Startup`类中位于`ColorExpander`之前。

## 总结

在本章中，我演示了如何创建自定义视图引擎，并解释了 Razor 如何通过将 CSHTML 文件转换为 C#类来工作。我向你展示了如何使用布局节和分部视图，并演示了如何更改 Razor 用于定位视图文件的位置。在下一章中，我将描述视图组件，这些组件用于提供逻辑以支持分部视图。

## 视图组件

我在本章中描述视图组件，它们是 ASP.NET Core MVC 中的新增功能，并取代了以前版本中的子操作功能。视图组件是提供操作式逻辑以支持分部视图的类，这意味着复杂的内容可以嵌入到视图中，同时使支持它的 C#代码易于维护和进行单元测试。表 22-1 将视图组件置于上下文中。

**表 22-1. 将视图组件置于上下文中**

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 视图组件是提供应用程序逻辑以支持分部视图或将 HTML 或 JSON 数据的小片段注入到父视图中的类。 |
| 它们为什么有用？ | 没有视图组件，很难以一种易于维护和单元测试的方式创建嵌入式功能，例如购物篮或登录面板。 |
| 如何使用它们？ | 视图组件通常派生自`ViewComponent`类，并使用`@await Component.InvokeAsync`表达式在父视图中应用。 |
| 是否有任何陷阱或限制？ | 没有，视图组件是一个简单且可预测的功能。主要的陷阱是不使用它们，并试图在视图中包含应用程序逻辑，这很难测试和维护。 |
| 是否有任何替代方案？ | 你可以将数据访问和处理逻辑直接放在分部视图中，但结果难以处理且难以有效测试。 |

表 22-2 总结了本章内容。

**表 22-2. 章节总结**

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 为分部视图提供其自己的逻辑和数据 | 使用视图组件 | |
| 调用视图组件 | 在视图中使用`@await Component.InvokeAsync`表达式 | |
| 简化对上下文数据和结果的访问 | 派生自`ViewComponent`类 | 14–16 |
| 选择分部视图 | 使用`View`方法创建并返回一个`ViewViewComponentResult`对象 | 17–19 |
| 创建 HTML 片段 | 返回`Content`方法以创建`ContentViewComponentResult`对象，或者显式创建一个`HtmlContentViewComponentResult`对象（如果你不希望该片段被编码） | 20, 21 |
| 使用请求的详细信息生成结果 | 使用视图组件上下文数据 | |
| 在调用视图组件时提供上下文数据 | 向`InvokeAsync`方法提供参数 | 23–25 |
| 创建异步视图组件 | 实现`InvokeAsync`方法并返回一个产生所需结果的`Task` | 26–29 |
| 创建混合控制器/视图组件 | 将`ViewComponent`属性应用于控制器类 | 30–33 |

### 准备示例项目

对于本章，我使用 ASP.NET Core Web 应用程序（.NET Core）模板创建了一个名为`UsingViewComponents`的新空项目。

### 创建模型和仓库

我需要两个不同的数据源来演示视图组件如何工作。应用程序的一部分将操作一组产品描述；为此，我创建了`Models`文件夹并添加了一个名为`Product.cs`的文件，我用它来定义清单 22-1 中所示的类。

```csharp
namespace UsingViewComponents.Models {
public class Product {
public string Name { get; set; }
public decimal Price { get; set; }
}
}
```

**清单 22-1. Models 文件夹中 `Product.cs` 文件的内容**

为了创建`Product`对象的仓库，我向`Models`文件夹添加了一个名为`ProductRepository.cs`的文件，并定义了清单 22-2 中所示的接口和实现类。

```csharp
using System.Collections.Generic;
namespace UsingViewComponents.Models {
public interface IProductRepository {
IEnumerable Products { get; }
void AddProduct(Product newProduct);
}
public class MemoryProductRepository : IProductRepository {
private List products = new List {
new Product { Name = "Kayak", Price = 275M },
new Product { Name = "Lifejacket", Price = 48.95M },
new Product { Name = "Soccer ball", Price = 19.50M }
};
public IEnumerable Products => products;
public void AddProduct(Product newProduct) {
products.Add(newProduct);
}
}
}
```

**清单 22-2. Models 文件夹中 `ProductRepository.cs` 文件的内容**

`IProductRepository`接口定义了一组有限的仓库功能，而`MemoryProductRepository`类使用内存中的`List`实现了该接口。

应用程序的另一部分将操作城市的描述。为此，我向`Models`文件夹添加了一个名为`City.cs`的类文件，并用它来定义清单 22-3 中所示的类。

# 使用视图组件

## 模型

```
namespace UsingViewComponents.Models {
public class City {
public string Name { get; set; }
public string Country { get; set; }
public int Population { get; set; }
}
}
```

**清单 22-3. Models 文件夹中 `City.cs` 文件的内容**

对于`City`对象的仓库，我创建了一个名为`CityRepository.cs`的类文件，并用它来定义清单 22-4 中所示的接口和实现类。

```
using System.Collections.Generic;
namespace UsingViewComponents.Models {
public interface ICityRepository {
IEnumerable Cities { get; }
void AddCity(City newCity);
}
public class MemoryCityRepository : ICityRepository {
private List cities = new List {
new City { Name = "London", Country = "UK", Population = 8539000},
new City { Name = "New York", Country = "USA", Population = 8406000 },
new City { Name = "San Jose", Country = "USA", Population = 998537 },
new City { Name = "Paris", Country = "France", Population = 2244000 }
};
public IEnumerable Cities => cities;
public void AddCity(City newCity) {
cities.Add(newCity);
}
}
}
```

**清单 22-4. Models 文件夹中 `CityRepository.cs` 文件的内容**

`ICityRepository`接口提供了一组有限的仓库功能，而`MemoryCityRepository`类使用内存中的列表实现了该接口。

### 创建控制器和视图

我只需要一个控制器来开始，因此我创建了`Controllers`文件夹，向`Controllers`文件夹添加了一个名为`HomeController.cs`的文件，并用它来定义清单 22-5 中所示的类。

```csharp
using Microsoft.AspNetCore.Mvc;
using UsingViewComponents.Models;
namespace UsingViewComponents.Controllers {
public class HomeController : Controller {
private IProductRepository repository;
public HomeController(IProductRepository repo) {
repository = repo;
}
public ViewResult Index() => View(repository.Products);
public ViewResult Create() => View();
[HttpPost]
public IActionResult Create(Product newProduct) {
repository.AddProduct(newProduct);
return RedirectToAction("Index");
}
}
}
```

**清单 22-5：`Controllers` 文件夹中 `HomeController.cs` 文件的内容**

`Home`控制器通过其构造函数声明了对`IProductRepository`接口的依赖，当该控制器用于处理请求时，服务提供程序将解析此依赖。`Index`操作从存储库中检索所有`Product`对象，并使用默认视图呈现它们。两个`Create`方法使用 Post/Redirect/Get 模式，通过客户端提供的表单数据向存储库添加新对象。

此示例的视图将共享一个通用布局。我创建了`Views/Shared`文件夹，并添加了一个名为`_Layout.cshtml`的文件，其标记如清单 22-6 所示。

```html
@ViewBag.Title

Products

City Placeholder

@RenderBody()
```

**清单 22-6：`Views/Shared` 文件夹中 `_Layout.cshtml` 文件的内容**

该布局定义了一个标题，其中包含一个占位符，用于放置我将在本章后面使用城市存储库创建的内容。接下来，我创建了`Views/Home`文件夹，并添加了一个名为`Index.cshtml`的文件，其标记如清单 22-7 所示，该文件以表格形式列出了`Product`对象的详细信息。

```html
@model IEnumerable
@{
ViewData["Title"] = "Products";
Layout = "_Layout";
}

NamePrice

@foreach (var product in Model) {

@product.Name
@product.Price

}

Create
```

**清单 22-7：`Views/Home` 文件夹中 `Index.cshtml` 文件的内容**

`Index`视图中的最后一个元素是一个`a`元素，我将其样式设置为按钮，并指向`Create`操作，以便用户可以在存储库中创建新的`Product`对象。为了提供用户填写的表单，我向`Views/Home`文件夹添加了一个`Create.cshtml`文件，并添加了如清单 22-8 所示的标记。

```html
@model Product
@{
ViewData["Title"] = "Create Product";
Layout = "_Layout";
}

Name:

Price:

Create
Cancel
```

**清单 22-8：`Views/Home` 文件夹中 `Create.cshtml` 文件的内容**

这些视图使用了内置的标记帮助程序，我通过在`Views`文件夹中创建`_ViewImports.cshtml`文件并添加清单 22-9 中所示的表达式来启用它们，这些表达式还使得`Models`文件夹中的类无需命名空间即可使用。

```csharp
@using UsingViewComponents.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

**清单 22-9：`Views` 文件夹中 `_ViewImports.cshtml` 文件的内容**

这些视图还依赖 Bootstrap CSS 包来设置内容样式。我使用 Bower 配置文件项模板在项目的根文件夹中创建了`bower.json`文件，并将 Bootstrap 包添加到`dependencies`部分，如清单 22-10 所示。

```json
{
"name": "asp.net",
"private": true,
"dependencies": {
"bootstrap": "4.0.0-alpha.6"
}
}
```

**清单 22-10：将 Bootstrap 添加到 `UsingViewComponents` 文件夹中的 `bower.json` 文件**

## 配置应用程序

最后的准备步骤是配置应用程序，如清单 22-11 所示。除了设置 MVC 服务和中间件之外，我还为两个数据存储库创建了单例服务。

```markdown
# 理解视图组件

应用程序通常需要将内容嵌入到与应用程序主要目的无关的视图中。常见的示例包括站点导航工具和身份验证面板，它们允许用户无需访问单独页面即可登录。

所有这些示例的共同点是，显示嵌入内容所需的数据并非从操作传递到视图的模型数据的一部分。正是出于这个原因，我在示例应用程序中创建了两个存储库：我将显示一些使用 `City` 存储库生成的内容，这在接收来自其操作的 `Product` 存储库数据的视图中并不容易实现。

在第 21 章中，我描述了如何使用分部视图来创建视图中所需的可重用标记，从而避免在应用程序的多个位置重复相同的内容。分部视图是一个有用的功能，但它们仅包含 HTML 和 Razor 指令的片段，并且它们操作的数据是从父视图接收的。如果您需要显示不同的数据，那么就会遇到问题。您可以直接从分部视图访问所需的数据，但这会破坏支撑 MVC 模式的关注点分离，并导致数据检索和处理逻辑被放置在无法进行单元测试的视图文件中。或者，您可以扩展应用程序使用的视图模型，使其包含所需的数据，但这意味着您必须更改每个操作方法，并且很难隔离操作方法的功能以进行有效测试。

这就是视图组件的用武之地。视图组件是一个 C# 类，它独立于父视图和呈现它的操作，为分部视图提供其所需的数据。在这方面，可以将视图组件视为一个专门的操作，但仅用于为分部视图提供数据；它无法接收 HTTP 请求，并且它提供的内容将始终包含在父视图中。

# 创建视图组件

可以通过三种不同的方式创建视图组件：定义 POCO 视图组件、从 `ViewComponent` 基类派生以及使用 `ViewComponent` 属性。我将在接下来的章节中介绍 POCO 和基类技术，并在本章后面的“创建混合控制器/视图组件类”部分中解释属性的使用。

## 创建 POCO 视图组件

POCO 视图组件是一种不依赖任何 MVC API 即可提供视图组件功能的类。与 POCO 控制器类似，这种视图组件使用起来不太方便，但有助于理解其工作原理。POCO 视图组件是名称以 `ViewComponent` 结尾并定义了 `Invoke` 方法的类。视图组件类可以定义在应用程序的任何位置，但惯例是将它们集中放在项目根目录下名为 `Components` 的文件夹中。我创建了这个文件夹，并添加了一个名为 `PocoViewComponent.cs` 的类文件，用于定义清单 22-12 中所示的类。

```csharp
using System.Linq;
using UsingViewComponents.Models;
namespace UsingViewComponents.ViewComponents {
public class PocoViewComponent {
private ICityRepository repository;
public PocoViewComponent(ICityRepository repo) {
repository = repo;
}
public string Invoke() {
return $"{repository.Cities.Count()} cities, "
+ $"{repository.Cities.Sum(c => c.Population)} people";
}
}
}
```

**清单 22-12. `Components` 文件夹中 `PocoViewComponent.cs` 文件的内容**

视图组件可以利用依赖注入来获取所需的服务。在此示例中，POCO 视图组件声明了对 `ICityRepository` 接口的依赖，该接口随后在 `Invoke` 方法中用于创建一个描述城市数量和总人口的 `string`。

要使用视图组件，需要使用 Razor 的 `@await Component.InvokeAsync` 表达式。通过提供类名（不带 `ViewComponent` 结尾）作为参数来选择视图组件。在清单 22-13 中，我移除了共享布局中的占位符，并改用 POCO 视图组件。

```html
@ViewBag.Title

Products

@await Component.InvokeAsync("Poco")

@RenderBody()
```

**清单 22-13. 在 `Views/Shared` 文件夹的 `_Layout.cshtml` 文件中应用视图组件**

为了应用该视图组件，我指定了 `Poco` 作为 `InvokeAsync` 方法的参数。当视图使用此布局时，它会定位到 `PocoViewComponent` 类，调用其 `Invoke` 方法，并将结果插入到父视图的输出中，如图 22-2 所示。

![A338050_7_En_22_Fig2_HTML.jpg](img/A338050_7_En_22_Fig2_HTML.jpg)

**图 22-2. 使用一个简单的视图组件**

这是一个简单的示例，但它展示了视图组件的一些重要特性。首先，`PocoViewComponent` 类能够获取所需的数据，而无需依赖处理 HTTP 请求的操作或其父视图。其次，在 C# 类中定义获取和处理 `City` 摘要所需的逻辑，意味着它可以方便地进行单元测试（有关示例，请参见本章后面的“单元测试视图组件”边栏）。第三，应用程序无需为了在专注于 `Product` 对象的视图模型中包含 `City` 对象而扭曲其结构。简而言之，视图组件是一个自包含的可重用功能块，可以应用于整个应用程序，并且可以独立开发和测试。

**注意**

在视图中应用视图组件时，必须包含 `await` 关键字。如果仅调用 `@Component.InvokeAsync`，你不会看到错误，但会显示一个 `Task` 的字符串表示形式，类似于：`System.Threading.Tasks.Task`1[Microsoft.AspNetCore.Html.IHtmlContent]`。

## 从 `ViewComponent` 基类派生

POCO 视图组件的功能有限，除非它们利用 MVC API，这虽然可行，但比更常见的方法（即从 `ViewComponent` 类派生）需要更多的努力。`ViewComponent` 类定义在 `Microsoft.AspNetCore.Mvc` 命名空间中，它提供了对上下文数据的便捷访问，并使生成结果更加容易。清单 22-14 显示了 `CitySummary.cs` 文件的内容，我将其添加到了 `Components` 文件夹中。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using UsingViewComponents.Models;
namespace UsingViewComponents {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton();
services.AddSingleton();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```

**清单 22-11：`UsingViewComponents` 文件夹中 `Startup.cs` 文件的内容**

如果运行该应用程序，您将看到产品存储库中的 `Product` 对象列表。您可以通过单击“Create”按钮、填写表单并将其提交到服务器来添加新产品，服务器随后会将浏览器重定向回列表，如图 22-1 所示。由于应用程序中的视图共享一个通用布局，因此在此过程中会有一个用于城市数据的占位符。

![A338050_7_En_22_Fig1_HTML.jpg](img/A338050_7_En_22_Fig1_HTML.jpg)

**图 22-1：运行示例应用程序**
```

# 理解视图组件结果

将简单的字符串值插入父视图的能力并不是特别有用，但幸运的是，视图组件的能力远不止于此。通过让 `Invoke` 方法返回一个实现 `IViewComponentResult` 接口的对象，可以实现更复杂的效果。有三个内置类实现了 `IViewComponentResult` 接口，它们在表 22-3 中进行了描述，同时还有 `ViewComponent` 基类提供的用于创建它们的便捷方法。我将在接下来的章节中描述每种结果类型的使用。

**注意**

如果你使用 POCO 视图组件，可以直接创建这些类的实例，尽管它们可能难以使用，因为它们具有复杂的构造函数参数，而 `ViewComponent` 类提供的便捷方法则简化了这些参数。

表 22-3. 内置的 `IViewComponentResult` 实现类

| 名称 | 描述 |
| :--- | :--- |
| `ViewViewComponentResult` | 此类用于指定一个 Razor 视图，并可附带可选的视图模型数据。此类的实例通过 `View` 方法创建。 |
| `ContentViewComponentResult` | 此类用于指定一个文本结果，该结果将被安全编码以便包含在 HTML 文档中。此类的实例通过 `Content` 方法创建。 |
| `HtmlContentViewComponentResult` | 此类用于指定一段 HTML 片段，该片段将直接包含在 HTML 文档中，而不会进行进一步编码。没有用于创建此类型结果的 `ViewComponent` 方法。 |

有两种结果类型需要特殊处理。如果视图组件返回一个 `string`，则会用它来创建一个 `ContentViewComponentResult` 对象，这也是我在之前的示例中所依赖的方式。如果视图组件返回一个 `IHtmlContent` 对象，则会用它来创建一个 `HtmlContentViewComponentResult` 对象。

## 返回分部视图

最有用的响应是名称略显笨拙的 `ViewViewComponentResult` 对象，它告诉 Razor 渲染一个分部视图，并将结果包含在父视图中。`ViewComponent` 基类提供了用于创建 `ViewViewComponentResult` 对象的 `View` 方法，该方法有四个可用版本，如表 22-4 所述。

表 22-4. `ViewComponent.View` 方法

| 名称 | 描述 |
| :--- | :--- |
| `View()` | 使用此方法为视图组件选择默认视图，并且不提供视图模型。 |
| `View(model)` | 使用此方法选择默认视图，并使用指定的对象作为视图模型。 |
| `View(viewName)` | 使用此方法选择指定的视图，并且不提供视图模型。 |
| `View(viewName, model)` | 使用此方法选择指定的视图，并使用指定的对象作为视图模型。 |

这些方法对应于 `Controller` 基类提供的方法，并且使用方式大致相同。我在 `Models` 文件夹中添加了一个名为 `CityViewModel.cs` 的类文件，并用它来定义清单 22-17 中所示的视图模型。

```csharp
namespace UsingViewComponents.Models {
    public class CityViewModel {
        public int Cities { get; set; }
        public int Population { get; set; }
    }
}
```

清单 22-17. `Models` 文件夹中 `CityViewModel.cs` 文件的内容

在清单 22-18 中，我修改了 `CitySummary` 视图组件的 `Invoke` 方法，使其使用 `View` 方法来选择一个分部视图，并使用 `CityViewModel` 对象提供视图数据。

```csharp
using System.Linq;
using Microsoft.AspNetCore.Mvc;
using UsingViewComponents.Models;
namespace UsingViewComponents.Components {
    public class CitySummary : ViewComponent {
        private ICityRepository repository;
        public CitySummary(ICityRepository repo) {
            repository = repo;
        }
        public IViewComponentResult Invoke() {
            return View(new CityViewModel{
                Cities = repository.Cities.Count(),
                Population = repository.Cities.Sum(c => c.Population)
            });
        }
    }
}
```

清单 22-18. `Components` 文件夹中 `CitySummary.cs` 文件中选择分部视图

在视图组件中选择分部视图类似于在控制器中选择视图，但有两个重要区别：Razor 会在不同的位置查找视图，并且如果未指定名称，则使用不同的默认视图名称。

由于我尚未为视图组件创建分部视图，当你运行应用程序时，将会看到一个错误消息，其中揭示了 Razor 正在查找的文件。

*   `/Views/Home/Components/CitySummary/Default.cshtml`
*   `/Views/Shared/Components/CitySummary/Default.cshtml`

如果未指定名称，则 Razor 会查找名为 `Default.cshtml` 的文件。Razor 在两个位置查找分部视图。第一个位置考虑了处理 HTTP 请求的控制器名称，这允许每个控制器拥有自己的自定义视图。第二个位置在所有控制器之间共享。

**提示**

请注意，共享的分部视图仍然按视图组件区分，这意味着视图组件之间不共享分部视图。你可以通过在调用 `View` 方法时在视图名称中包含路径来覆盖此行为，例如调用 `View("Views/Shared/Components/Common/Default.html")` 将覆盖正常的搜索位置。

---

当从基类派生时，你不需要在类名中包含 `ViewComponent`。除了使用基类之外，此视图组件在功能上与 POCO 视图组件相同。在接下来的章节中，我将向你展示如何使用基类提供的便捷功能来使用不同的视图组件特性。

**提示**

请注意，在清单 22-14 中并未重写 `Invoke` 方法。`ViewComponent` 类没有提供 `Invoke` 方法的默认实现，该方法必须显式定义。

为了演示视图组件的特性，我更改了共享布局中使用的组件，如清单 22-15 所示。我没有使用字面字符串来指定视图组件名称，而是使用了 `nameof`，如第 4 章所述，这减少了拼错类名的可能性。

```html
@ViewBag.Title

Products

@await Component.InvokeAsync(nameof(CitySummary))

@RenderBody()
```

清单 22-15. 在 `Views/Shared` 文件夹的 `_Layout.cshtml` 文件中更改视图组件

为了能够在 `nameof` 表达式中引用 `CitySummary` 类而无需命名空间，我对视图导入文件进行了清单 22-16 所示的更改。

```csharp
@using UsingViewComponents.Models
@using UsingViewComponents.Components
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

清单 22-16. 在 `Views` 文件夹的 `_ViewImports.cshtml` 文件中添加命名空间

```csharp
using System.Linq;
using Microsoft.AspNetCore.Mvc;
using UsingViewComponents.Models;
namespace UsingViewComponents.Components {
    public class CitySummary : ViewComponent {
        private ICityRepository repository;
        public CitySummary(ICityRepository repo) {
            repository = repo;
        }
        public string Invoke() {
            return $"{repository.Cities.Count()} cities, "
                + $"{repository.Cities.Sum(c => c.Population)} people";
        }
    }
}
```

清单 22-14. `Components` 文件夹中 `CitySummary.cs` 文件的内容

为了完成示例，我创建了`Views/Home/Components/CitySummary`文件夹，并向其中添加了一个名为`Default.cshtml`的新文件，并添加了清单 22-19 中所示的标记。

```
@model CityViewModel

Cities:

@Model.Cities

Population:

@Model.Population.ToString("#,###")
```

*清单 22-19. Views/Home/Components/CitySummary 文件夹中 Default.cshtml 文件的内容*

视图组件的分部视图的工作方式与控制器的相同。在此示例中，我创建了一个强类型视图，它期望一个`CityViewModel`对象，并在表格中显示其`Cities`和`Population`属性值，如图 22-3 所示。

![A338050_7_En_22_Fig3_HTML.jpg](img/A338050_7_En_22_Fig3_HTML.jpg)

*图 22-3. 使用视图组件渲染视图*

## 返回 HTML 片段

`ContentViewComponentResult`类用于在不使用视图的情况下将 HTML 片段包含在父视图中。`ContentViewComponentResult`类的实例是通过`ViewComponent`基类继承的`Content`方法创建的，该方法接受一个`string`值。清单 22-20 演示了`Content`方法的使用。除了`Content`方法之外，`Invoke`方法也可以返回一个`string`，MVC 会自动将其转换为`ContentViewComponentResult`。

```
using System.Linq;
using Microsoft.AspNetCore.Mvc;
using UsingViewComponents.Models;
namespace UsingViewComponents.Components {
public class CitySummary : ViewComponent {
private ICityRepository repository;
public CitySummary(ICityRepository repo) {
repository = repo;
}
public IViewComponentResult Invoke() {
return Content("This is a string");
}
}
}
```

*清单 22-20. Components 文件夹中 CitySummary.cs 文件中使用 Content 方法*

`Content`方法接收的字符串会被编码，以确保其安全地包含在 HTML 文档中。这在处理由用户或外部系统提供的内容时尤其重要，因为它可以防止 JavaScript 内容被嵌入到应用程序生成的 HTML 中。在此示例中，我传递给`Content`方法的`string`包含一些基本的 HTML 标签，如果你运行应用程序，你会看到它们已被安全地编码，如图 22-4 所示。

![A338050_7_En_22_Fig4_HTML.jpg](img/A338050_7_En_22_Fig4_HTML.jpg)

*图 22-4. 使用视图组件返回编码后的 HTML 片段*

如果你查看视图组件生成的 HTML，你会看到尖括号已被替换，以便浏览器不会将内容解释为 HTML 元素，如下所示：

```
...
This is a &lt;h3&gt;&lt;i&gt;string&lt;/i&gt;&lt;/h3&gt;
...
```

如果你信任内容的来源并希望将其解释为 HTML，则无需对内容进行编码。`Content`方法总是对其参数进行编码，因此你必须直接创建`HtmlContentViewComponentResult`对象，并为其构造函数提供一个`HtmlString`对象，该对象表示一个你确信可以安全显示的字符串，无论是因为它来自你信任的源，还是因为你确信它已经被编码，如清单 22-21 所示。

```csharp
using System.Linq;
using Microsoft.AspNetCore.Mvc;
using UsingViewComponents.Models;
using Microsoft.AspNetCore.Mvc.ViewComponents;
using Microsoft.AspNetCore.Html;
namespace UsingViewComponents.Components {
public class CitySummary : ViewComponent {
private ICityRepository repository;
public CitySummary(ICityRepository repo) {
repository = repo;
}
public IViewComponentResult Invoke() {
return new HtmlContentViewComponentResult(
new HtmlString("This is a string"));
}
}
}
```

*清单 22-21. 在 `Components` 文件夹的 `CitySummary.cs` 文件中返回受信任的 HTML 片段*

此技术应谨慎使用，且仅适用于内容来源不可篡改并自行执行编码的情况。如果运行应用程序，您将看到尖括号未经修改地包含在父视图中，这使得浏览器能够将视图组件的输出解释为 HTML 元素，如图 22-5 所示。

![A338050_7_En_22_Fig5_HTML.jpg](img/A338050_7_En_22_Fig5_HTML.jpg)

*图 22-5. 使用视图组件返回未编码的 HTML 片段*

## 获取上下文数据

关于当前请求和父视图的详细信息通过 `ViewComponentContext` 类的属性提供给视图组件；表 22-5 描述了它提供的最有用的属性。

**表 22-5. `ViewComponentContext` 属性**

| 名称 | 描述 |
| --- | --- |
| `Arguments` | 此属性返回视图提供的参数字典，这些参数也可以通过 `Invoke` 方法接收。 |
| `HtmlEncoder` | 此属性返回一个 `HtmlEncoder` 对象，可用于安全地编码 HTML 片段。 |
| `ViewComponentDescriptor` | 此属性返回一个 `ViewComponentDescriptor`，它提供视图组件的描述。 |
| `ViewContext` | 此属性返回父视图中的 `ViewContext` 对象。有关此类提供的功能的详细信息，请参见第 21 章。 |
| `ViewData` | 此属性返回一个 `ViewDataDictionary`，提供对为视图组件提供的视图数据的访问。 |

`ViewComponent` 基类提供了一组便捷属性，使访问特定上下文信息更加容易，如表 22-6 所述。

**表 22-6. `ViewComponent` 便捷属性**

| 名称 | 描述 |
| --- | --- |
| `ViewComponentContext` | 此属性返回 `ViewComponentContext` 对象。 |
| `HttpContext` | 此属性返回一个 `HttpContext` 对象，描述当前请求和正在准备的响应。 |
| `Request` | 此属性返回一个 `HttpRequest` 对象，描述当前的 HTTP 请求。 |
| `User` | 此属性返回一个 `IPrincipal` 对象，描述当前用户，如第 28 章所述。 |
| `RouteData` | 此属性返回一个 `RouteData` 对象，描述当前请求的路由数据，如第 15 章所述。 |
| `ViewBag` | 此属性返回 `dynamic` 视图包对象，可用于在视图组件和视图之间传递数据。 |
| `ModelState` | 此属性返回一个 `ModelStateDictionary`，提供模型绑定过程的详细信息，如第 26 章所述。 |
| `ViewContext` | 此属性返回提供给父视图的 `ViewContext` 对象，如第 21 章所述。 |
| `ViewData` | 此属性返回一个 `ViewDataDictionary`，提供对为视图组件提供的视图数据的访问。 |
| `Url` | 此属性返回一个 `IUrlHelper` 对象，可用于生成 URL，如第 15 章所述。 |

上下文数据可以以任何有助于视图组件完成其工作的方式使用，包括改变数据选择方式或渲染不同内容/视图。在清单 22-22 中，我使用路由数据来缩小 `City` 对象的选择范围。

## 使用参数从父视图提供上下文

父视图可以通过 `@await Component.InvokeAsync` 表达式中的参数提供额外的上下文数据。此功能可用于提供来自父视图模型的数据，或指导视图组件应生成的内容类型。为了演示此功能，我在 `Views/Home/Component/CitySummary` 文件夹中创建了一个名为 `CityList.cshtml` 的视图文件，并添加了清单 22-23 中所示的标记。

```csharp
using System.Linq;
using Microsoft.AspNetCore.Mvc;
using UsingViewComponents.Models;
using Microsoft.AspNetCore.Mvc.ViewComponents;
using Microsoft.AspNetCore.Mvc.Rendering;
namespace UsingViewComponents.Components {
public class CitySummary : ViewComponent {
private ICityRepository repository;
public CitySummary(ICityRepository repo) {
repository = repo;
}
public IViewComponentResult Invoke() {
string target = RouteData.Values["id"] as string;
var cities = repository.Cities
.Where(city => target == null ||
string.Compare(city.Country, target, true) == 0);
return View(new CityViewModel{
Cities = cities.Count(),
Population = cities.Sum(c => c.Population)
});
}
}
}
```

**清单 22-22.** 在 `Components` 文件夹的 `CitySummary.cs` 文件中使用上下文数据

浏览器使用路由中的 `id` 段来指定国家，LINQ 利用该国家过滤仓库中的对象。如果启动应用程序并请求默认 URL，则会显示所有城市。你可以通过请求诸如 `/Home/Index/USA` 之类的 URL 来缩小选择范围，这将把选择范围缩小到美国的城市，如图 22-6 所示。

![A338050_7_En_22_Fig6_HTML.jpg](img/A338050_7_En_22_Fig6_HTML.jpg)

**图 22-6.** 在视图组件中使用上下文数据

```html
@model IEnumerable<City>

@foreach (var city in Model) {
    <tr><td>@city.Name</td></tr>
    <tr><td>@city.Population.ToString("#,###")</td></tr>
}

<tr><td>Total:</td></tr>
<tr><td>@Model.Sum(p => p.Population).ToString("#,###")</td></tr>
```

**清单 22-23.** `Views/Home/Component/CitySummary` 文件夹中 `CityList.cshtml` 文件的内容

添加第二个视图允许视图组件在它们之间进行选择，这是基于添加到 `Invoke` 方法的参数来完成的，如清单 22-24 所示。

```csharp
using System.Linq;
using Microsoft.AspNetCore.Mvc;
using UsingViewComponents.Models;
using Microsoft.AspNetCore.Mvc.ViewComponents;
using Microsoft.AspNetCore.Mvc.Rendering;
namespace UsingViewComponents.Components {
public class CitySummary : ViewComponent {
private ICityRepository repository;
public CitySummary(ICityRepository repo) {
repository = repo;
}
public IViewComponentResult Invoke(bool showList) {
if (showList) {
return View("CityList", repository.Cities);
} else {
return View(new CityViewModel {
Cities = repository.Cities.Count(),
Population = repository.Cities.Sum(c => c.Population)
});
}
}
}
}
```

**清单 22-24.** 在 `Components` 文件夹的 `CitySummary.cs` 文件中选择视图

如果 `Invoke` 方法的 `showList` 参数为 `true`，则视图组件选择 `CityList` 并将仓库中的所有 `City` 对象作为视图模型传递。如果 `showList` 参数为 `false`，则选择默认视图，并为视图模型提供一个 `CitySummary` 对象。

最后一步是在父视图中应用视图组件时提供上下文数据，这是通过向 `Invoke` 方法传递一个匿名对象来完成的，如清单 22-25 所示。

```html
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.Title</title>
</head>
<body>
    <h1>Products</h1>
    @await Component.InvokeAsync("CitySummary", new { showList = true })
    @RenderBody()
</body>
</html>
```

**清单 22-25.** 在 `Views/Shared` 文件夹的 `_Layout.cshtml` 文件中提供上下文数据

如果运行应用程序，视图组件将接收父视图指定的值并做出相应响应，如图 22-7 所示。

![A338050_7_En_22_Fig7_HTML.jpg](img/A338050_7_En_22_Fig7_HTML.jpg)

**图 22-7.** 向视图组件提供上下文数据

## 视图组件的单元测试

视图组件遵循通用的 MVC 方法，将选择和处理模型数据的逻辑与格式化并呈现数据的视图标记分离开来，这使得执行单元测试变得容易。以下是示例应用程序中 `CitySummary` 的单元测试示例：

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc.ViewComponents;
using Moq;
using UsingViewComponents.Models;
using UsingViewComponents.Components;
using Xunit;
namespace UsingViewComponents.Tests {
public class SummaryViewComponentTests {
[Fact]
public void TestSummary() {
// Arrange
var mockRepository = new Mock<ICityRepository>();
mockRepository.SetupGet(m => m.Cities).Returns(new List<City> {
new City { Population = 100 },
new City { Population = 20000 },
new City { Population = 1000000 },
new City { Population = 500000 }
});
var viewComponent
= new CitySummary(mockRepository.Object);
// Act
ViewViewComponentResult result
= viewComponent.Invoke(false) as ViewViewComponentResult;
// Assert
Assert.IsType(typeof(CityViewModel), result.ViewData.Model);
Assert.Equal(4, ((CityViewModel)result.ViewData.Model).Cities);
Assert.Equal(1520100,
((CityViewModel)result.ViewData.Model).Population);
}
}
}
```

为了安排测试，我创建了一个模拟仓库，并将其传递给`CitySummary`类的构造函数，以创建视图组件的新实例。在测试的执行部分，我调用了`Invoke`方法，该方法为我提供了一个结果对象。视图组件选择了一个 Razor 视图，因此我将结果转换为`ViewViewComponentResult`，并通过其提供的`ViewData.Model`属性访问视图模型对象。在测试的断言部分，我检查了视图模型数据的类型及其包含的值。

## 创建异步视图组件

本章到目前为止的所有示例都是同步视图组件，可以通过它们定义了`Invoke`方法来识别。如果你的视图组件依赖于异步 API，那么你可以通过定义一个返回`Task`的`InvokeAsync`方法来创建异步视图组件。当 Razor 从`InvokeAsync`方法接收到`Task`时，它将等待其完成，然后将结果插入到主视图中。为了准备此示例，请在解决方案资源管理器中右键单击`UsingViewComponents`项目项，选择编辑`UsingViewComponents.csproj`，并进行清单 22-26 中所示的更改，以向项目添加新包。

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>netcoreapp2.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="System.Net.Http" Version="4.3.3" />
  </ItemGroup>
</Project>
```

**清单 22-26.** 在`UsingViewComponents.csproj`文件中添加包

`System.Net.Http`包提供了用于发出异步 HTTP 请求的 API，我将使用它来查询 Apress.com 网站。清单 22-27 显示了我添加到`Components`文件夹并用于创建异步视图组件的类文件`PageSize.cs`的内容。

```csharp
using System.Net.Http;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
namespace UsingViewComponents.Components {
public class PageSize : ViewComponent {
public async Task<IViewComponentResult> InvokeAsync() {
HttpClient client = new HttpClient();
HttpResponseMessage response
= await client.GetAsync("http://apress.com");
return View(response.Content.Headers.ContentLength);
}
}
}
```

**清单 22-27.** `Components`文件夹中`PageSize.cs`文件的内容

`InvokeAsync`方法使用`async`和`await`关键字（在第 4 章中描述）来消费`HttpClient`类提供的异步 API，并获取向 Apress.com 发送`GET`请求后返回内容的长度。该长度被传递给`View`方法，该方法选择与视图组件关联的默认分部视图。

为了创建视图，我将`Views/Shared/Components/PageSize`文件夹添加到项目中，并添加了一个名为`Default.cshtml`的视图文件，其内容如清单 22-28 所示。

```
@model long
Page size: @Model
```

**清单 22-28.** `Views/Shared/Components/PageSize`文件夹中`Default.cshtml`文件的内容

最后一步是使用该组件，我已在`_Layout.cshtml`文件中完成，如清单 22-29 所示。

```
@ViewBag.Title

Products

@await Component.InvokeAsync("CitySummary",
new { showList = true })

@RenderBody()
@await Component.InvokeAsync("PageSize")
```

**清单 22-29.** 在`Views/Shared`文件夹中的`_Layout.cshtml`文件中使用异步组件

如果你启动应用程序，你将在浏览器呈现的内容中看到一个新的添加项，如图 22-8 所示。当你运行示例时，显示的数字可能会发生变化，因为 Apress 经常更新其网站。

![A338050_7_En_22_Fig8_HTML.jpg](img/A338050_7_En_22_Fig8_HTML.jpg)

**Figure 22-8.** 创建异步视图组件

## 创建混合控制器/视图组件类

视图组件通常提供由控制器深入处理的功能的摘要或快照。例如，对于一个汇总购物篮的视图组件，通常会有一个链接指向一个控制器，该控制器提供购物篮中产品的详细列表，并可用于结账和完成购买。

在这种情况下，你可以创建一个既是控制器又是视图组件的类，这允许将相关功能分组在一起，并减少代码重复。为了演示，我向`Controllers`文件夹添加了一个名为`CityController.cs`的类文件，并用它来定义清单 22-30 中所示的控制器。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.ViewComponents;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using UsingViewComponents.Models;
namespace UsingViewComponents.Controllers {
[ViewComponent(Name = "ComboComponent")]
public class CityController : Controller {
private ICityRepository repository;
public CityController(ICityRepository repo) {
repository = repo;
}
public ViewResult Create() => View();
[HttpPost]
public IActionResult Create(City newCity) {
repository.AddCity(newCity);
return RedirectToAction("Index", "Home");
}
public IViewComponentResult Invoke() => new ViewViewComponentResult() {
ViewData = new ViewDataDictionary<IEnumerable<City>>(ViewData,
repository.Cities)
};
}
}
```

**清单 22-30.** `Controllers`文件夹中`CityController.cs`文件的内容

`ViewComponent`属性应用于那些不继承自`ViewComponent`基类且名称不以`ViewComponent`结尾的类，这意味着正常的发现过程通常不会将该类归类为视图组件。`Name`属性设置了在父视图中使用`@Component.Invoke`表达式应用该类时可以引用的名称。在此示例中，我使用`Name`属性将类的视图组件部分的名称设置为`ComboComponent`。此名称将用于调用视图组件并用于定位其视图。

由于混合类不继承自`ViewComponent`基类，它们无法访问用于创建`IViewComponentResult`对象的便捷方法，这意味着我必须直接创建`ViewViewComponentResult`对象，就像在 POCO 视图组件中所要求的那样。

### 创建混合视图

一个混合类需要两组视图：一组是当该类用作控制器时渲染的视图，另一组是当该类用作视图组件时渲染的视图。首先，我创建了`Views/City`文件夹，并添加了一个名为`Create.cshtml`的视图文件，其内容如清单 22-31 所示。

# 22. 使用混合控制器/视图组件类

此视图呈现一个用于创建新`City`对象的简单表单。`Create`按钮向`City`控制器上的`Create`操作发送`POST`请求，而`Cancel`按钮向`Home`控制器上的`Index`操作发送`GET`请求。

接下来，我创建了`Views/Shared/Components/ComboComponent`文件夹，并添加了一个名为`Default.cshtml`的视图文件，其内容如清单 22-32 所示。我将分部视图放在`Views/Shared`文件夹中，因为其视图将使用视图组件的控制器，该控制器的名称将包含在用于定位视图的路径中。

此分部视图接收一个`City`对象序列，并使用 LINQ 对其进行排序，以选择具有最大`Population`值的对象。还有一个锚点元素，格式化为按钮样式，它指向`City`控制器上的`Create`操作。

> **提示**
>
> 请注意，我在清单 22-32 中为`a`元素显式指定了`City`控制器。URL 是使用父视图提供的上下文数据生成的，这意味着默认控制器是处理请求的控制器，而不是同时也是视图组件的那个控制器。如果我省略了`asp-controller`属性，链接将指向`Home`控制器上的`Create`方法。

## 应用混合类

最后一步是使用`ViewComponent`属性指定的名称，在共享布局中将混合类作为视图组件应用，如清单 22-33 所示。

结果是一个视图组件，它由自己集成的控制器支持（或者，如果你愿意，也可以说是一个拥有自己集成视图组件的控制器）。如果你运行应用程序，你将看到`London`被列为人口最多的城市。点击`Create City`按钮，你将看到一个表单，允许你向应用程序添加一个新的`City`。填写并提交表单，控制器将接收数据，更新存储库，并将浏览器重定向到应用程序的默认 URL。如果你添加了一个人口超过存储库中其他城市的`City`，那么视图组件的输出将会改变，如图 22-9 所示。

![A338050_7_En_22_Fig9_HTML.jpg](img/A338050_7_En_22_Fig9_HTML.jpg)

*Figure 22-9. Using a hybrid controller/view component class*

## 总结

我在本章中介绍了视图组件，这是 ASP.NET Core MVC 的新特性，用于替代之前 MVC 版本中的子操作功能。我演示了如何创建 POCO 视图组件以及如何使用 `ViewComponent` 基类，并向你展示了视图组件可以生成的三种不同类型的结果，包括选择用于包含在父视图中的分部视图。在本章结尾，我演示了如何向控制器类添加视图组件功能，以减少代码重复并简化应用程序。在下一章中，我将介绍标签助手，它用于转换视图中的 HTML 元素。

# 23. 理解标签助手

标签助手是 ASP.NET Core MVC 引入的新特性，是用于转换视图中 HTML 元素的 C# 类。标签助手的常见用途包括：使用应用程序的路由配置为表单生成 URL、确保特定类型的元素样式一致，以及用常用的内容片段替换自定义简写元素。在本章中，我将描述标签助手的工作原理，以及如何创建和应用自定义标签助手。在第 24 章中，我将介绍支持 HTML 表单的内置标签助手，在第 25 章中，我将介绍 MVC 提供的其他内置标签助手。表 23-1 将标签助手置于上下文中。

## 标签助手组件

ASP.NET Core 2 平台引入了标签助手组件，这些类可以修改发送给客户端的响应中的特定 HTML 片段，并且可以被标签助手使用。我不描述此功能，因为其实现方式较为笨拙，对大多数 MVC 开发者来说用处不大。如果你想转换发送给客户端的响应内容，请使用本章描述的标签助手功能。

**表 23-1.** 标签助手上下文

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 标签助手是操作 HTML 元素的类，可以以某种方式改变它们、用额外内容补充它们，或者完全用新内容替换它们。 |
| 它们为什么有用？ | 标签助手允许使用 C# 逻辑生成或转换视图内容，确保发送给客户端的 HTML 反映应用程序的状态。 |
| 如何使用它们？ | 应用标签助手的 HTML 元素根据类名或通过使用 `HTMLTargetElement` 属性来选择。当视图被渲染时，元素会被标签助手转换并包含在发送给客户端的 HTML 中。 |
| 是否有任何陷阱或限制？ | 很容易过度使用标签助手生成复杂的 HTML 内容片段，而使用第 22 章描述的视图组件更容易实现这一点。 |
| 是否有替代方案？ | 你不必使用标签助手，但它们使得在 MVC 应用程序中生成复杂 HTML 变得容易。 |

表 23-2 总结了本章内容。

**表 23-2.** 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 转换 HTML 元素 | 创建标签助手，并使用视图或视图导入文件中的 `@addTagHelper` 表达式注册它 | 10–12 |
| 管理标签助手的范围 | 使用 `HtmlTargetElement` 属性 | 13–17 |
| 支持简写元素 | 使用 `TagHelperOutput` 对象生成替换元素 | 18, 19 |
| 在目标元素周围或内部插入内容 | 使用 `TagHelperOutput` 类提供的 `Pre` 和 `Post` 属性 | 22–23 |
| 在标签助手中接收上下文数据 | 使用 `ViewContext` 和 `HtmlAttributeNotBound` 属性修饰属性 | 24, 25 |
| 访问视图模型 | 使用 `ModelExpression` 属性 | 26, 27 |
| 协调标签助手 | 使用 `TagHelperContext.Items` 属性 | 28, 29 |
| 抑制元素 | 使用 `SuppressOutput` 方法 | 30, 31 |

## 准备示例项目

对于本章，我使用 ASP.NET Core Web 应用程序（.NET Core）模板创建了一个名为 `Cities` 的新空项目。

## 创建模型和仓库

我创建了 `Models` 文件夹，添加了一个名为 `City.cs` 的文件，并用它定义了清单 23-1 中所示的类。

```csharp
namespace Cities.Models {
    public class City {
        public string Name { get; set; }
        public string Country { get; set; }
        public int? Population { get; set; }
    }
}
```

`清单 23-1.` `Models` 文件夹中 `City.cs` 文件的内容

为了为 `City` 对象创建仓库，我在 `Models` 文件夹中添加了一个名为 `Repository.cs` 的类文件，并用它定义了清单 23-2 中所示的接口和实现类。

```csharp
using System.Collections.Generic;

namespace Cities.Models {
    public interface IRepository {
        IEnumerable<City> Cities { get; }
        void AddCity(City newCity);
    }

    public class MemoryRepository : IRepository {
        private List<City> cities = new List<City> {
            new City { Name = "London", Country = "UK", Population = 8539000},
            new City { Name = "New York", Country = "USA", Population = 8406000 },
            new City { Name = "San Jose", Country = "USA", Population = 998537 },
            new City { Name = "Paris", Country = "France", Population = 2244000 }
        };

        public IEnumerable<City> Cities => cities;

        public void AddCity(City newCity) {
            cities.Add(newCity);
        }
    }
}
```

`清单 23-2.` `Models` 文件夹中 `Repository.cs` 文件的内容

## 创建控制器、布局和视图

本章示例只需要一个控制器。我创建了 `Controllers` 文件夹，添加了一个名为 `HomeController.cs` 的类文件，并用它定义了清单 23-3 中所示的控制器。

```csharp
using Microsoft.AspNetCore.Mvc;
using Cities.Models;

namespace Cities.Controllers {
    public class HomeController : Controller {
        private IRepository repository;

        public HomeController(IRepository repo) {
            repository = repo;
        }

        public ViewResult Index() => View(repository.Cities);

        public ViewResult Create() => View();

        [HttpPost]
        public IActionResult Create(City city) {
            repository.AddCity(city);
            return RedirectToAction("Index");
        }
    }
}
```

`清单 23-3.` `Controllers` 文件夹中 `HomeController.cs` 文件的内容

该控制器提供了一个 `Index` 操作，用于列出仓库中的对象，以及一对 `Create` 方法，允许用户使用表单创建新的 `City` 对象，遵循与前面章节示例相同的模式。

此应用程序中的视图将使用共享布局。我创建了 `Views/Shared` 文件夹，在 `Views/Shared` 文件夹中添加了一个名为 `_Layout.cshtml` 的布局文件，并添加了清单 23-4 中所示的标记。

> **注意：** 由于本章的目的是演示标签助手的工作原理，示例应用程序的布局和视图仅使用标准 HTML 元素编写，这些元素将在引入不同标签助手时被替换。

```html
<!DOCTYPE html>
<html>
<head>
    <title>Cities</title>
</head>
<body>
    @RenderBody()
</body>
</html>
```

`清单 23-4.` `Views/Shared` 文件夹中 `_Layout.cshtml` 文件的内容

接下来，我创建了 `Views/Home` 文件夹，并添加了一个名为 `Index.cshtml` 的文件，其中包含清单 23-5 中所示的标记。

```html
@model IEnumerable<City>
@{  Layout = "_Layout"; }

<table>
    <tr>
        <th>Name</th>
        <th>Country</th>
        <th>Population</th>
    </tr>
    @foreach (var city in Model) {
        <tr>
            <td>@city.Name</td>
            <td>@city.Country</td>
            <td>@city.Population?.ToString("#,###")</td>
        </tr>
    }
</table>
<a href="/Home/Create">Create</a>
```

`清单 23-5.` `Views/Home` 文件夹中 `Index.cshtml` 文件的内容

此视图使用 `City` 对象序列填充表格，并包含一个指向 `/Home/Create` URL 的 `a` 元素，该元素使用 Bootstrap 样式化为按钮。对于第二个视图，我在 `Views/Home` 文件夹中添加了一个名为 `Create.cshtml` 的文件，其标记如清单 23-6 所示。

```html
@model City
@{  Layout = "_Layout"; }

名称：

国家：

人口：

添加
取消
```

`清单 23-6.` `Views/Home` 文件夹中 `Create.cshtml` 文件的内容

我在 `Views` 文件夹中创建了一个名为 `_ViewImports.cshtml` 的视图导入文件，并添加了清单 23-7 中所示的表达式。这使我无需使用命名空间即可引用 `Models` 文件夹中的类。

```csharp
@using Cities.Models
```

`清单 23-7.` `Views` 文件夹中 `_ViewImports.cshtml` 文件的内容

此示例中的视图依赖于 Bootstrap CSS 包。为了将 Bootstrap 添加到示例项目中，我使用了 Bower 配置文件项模板，在项目的根文件夹中创建了一个名为 `bower.json` 的文件，并将清单 23-8 中所示的包添加到了 `dependencies` 部分。

```json
{
"name": "asp.net",
"private": true,
"dependencies": {
"bootstrap": "4.0.0-alpha.6"
}
}
```

`清单 23-8.` 在 `Cities` 文件夹的 `bower.json` 文件中添加 Bootstrap

## 配置应用程序

最后的准备步骤是配置应用程序，如清单 23-9 所示。这与本书本部分所有示例项目中一直使用的基本配置相同，只是多了一条使用单例生命周期将存储库注册为服务的语句。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Cities.Models;
namespace Cities {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton();
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```
清单 23-9. `Cities` 文件夹中 `Startup.cs` 文件的内容

如果运行应用程序，您将看到存储库默认创建的 `City` 对象列表。单击“创建”按钮，填写表单，然后单击“添加”按钮；一个新对象将被添加到存储库中，如图 23-1 所示。

![A338050_7_En_23_Fig1_HTML.jpg](img/A338050_7_En_23_Fig1_HTML.jpg)

图 23-1. 运行应用程序

## 创建标签助手

与许多 MVC 功能一样，理解标签助手的最佳方式是创建一个，这可以揭示它们如何运作以及如何融入应用程序。在接下来的章节中，我将逐步介绍创建和应用一个标签助手的过程，该助手将为 `button` 元素应用 Bootstrap CSS 类，以便像这样的元素：

```
...
添加
...
```

将被转换为：

```
...
添加
...
```

该标签助手将识别 `bs-button-color` 属性，并使用其值来设置发送到浏览器的元素上的 `class` 属性。这不是最引人注目——或最有用——的转换，但它为解释标签助手的工作原理奠定了基础。

### 定义标签助手类

标签助手可以在项目中的任何位置定义，但将它们放在一起会有所帮助，因为与大多数 MVC 组件不同，它们需要先注册才能使用。我将在添加到项目中的 `Infrastructure/TagHelpers` 文件夹中创建标签助手。

标签助手派生自 `TagHelper` 类，该类定义在 `Microsoft.AspNetCore.Razor.TagHelpers` 命名空间中。为了创建一个标签助手，我在 `Infrastructure/TagHelpers` 文件夹中添加了一个名为 `ButtonTagHelper.cs` 的文件，并用它来定义清单 23-10 中所示的类。

```
using Microsoft.AspNetCore.Razor.TagHelpers;
namespace Cities.Infrastructure.TagHelpers {
public class ButtonTagHelper : TagHelper {
public string BsButtonColor { get; set; }
public override void Process(TagHelperContext context,
TagHelperOutput output) {
output.Attributes.SetAttribute("class", $"btn btn-{BsButtonColor}");
}
}
}
```
清单 23-10. `Infrastructure/TagHelpers` 文件夹中 `ButtonTagHelper.cs` 文件的内容

`TagHelper` 类定义了一个 `Process` 方法，子类通过重写该方法来实现转换元素的行为。标签助手的名称结合了它要转换的元素名称，后跟 `TagHelper`。在此示例中，类名 `ButtonTagHelper` 告诉 MVC 这是一个作用于 `button` 元素的标签助手。标签助手的范围可以使用属性来扩大或缩小，我将在“管理标签助手的范围”一节中描述，但这是默认行为。

> **提示：** 可以通过重写 `ProcessAsync` 方法而不是 `Process` 方法来创建异步标签助手，但这对大多数助手来说并非必需，它们往往对 HTML 元素进行小而集中的更改。`ProcessAsync` 的默认实现会调用 `Process` 方法。您可以在第 24 章中看到一个异步标签助手的示例。

### 接收上下文数据

标签助手通过 `TagHelperContext` 类的实例接收有关它们正在转换的元素的信息，该实例作为参数传递给 `Process` 方法，并定义了表 23-3 中描述的属性。

**表 23-3. `TagHelperContext` 属性**

| 名称 | 描述 |
| --- | --- |
| `AllAttributes` | 此属性返回一个只读字典，包含应用于正在转换的元素的属性，按名称和索引索引。 |
| `Items` | 此属性返回一个字典，用于在标签助手之间进行协调，如“在标签助手之间协调”一节所述。 |
| `UniqueId` | 此属性返回正在转换的元素的唯一标识符。 |

虽然您可以通过 `AllAttributes` 字典访问元素属性的详细信息，但更方便的方法是定义一个属性，其名称与您感兴趣的属性相对应，如下所示：

```
...
public string BsButtonColor { get; set; }
...
```

当使用标签助手时，MVC 会检查它定义的属性，并设置任何名称与应用于 HTML 元素的属性匹配的属性的值。作为此过程的一部分，MVC 将尝试转换属性值以匹配 C# 属性的类型，以便 `bool` 属性可用于接收 `true` 和 `false` 属性值，`int` 属性可用于接收诸如 `1` 和 `2` 之类的数字属性值。

### HTML 助手发生了什么？

早期版本的 ASP.NET MVC 使用 HTML 助手来生成表单元素。HTML 助手是通过以 `@Html` 开头的 Razor 表达式访问的方法，因此为 `Population` 属性创建一个 `input` 元素可以这样完成：

```
...
@Html.TextBoxFor(m => m.Population)
...
```

HTML 助手表达式的问题在于它们与 HTML 元素的结构不匹配，这导致了像这样笨拙的表达式，它为生成的元素添加了 Bootstrap 样式：

```
...
@Html.TextBoxFor(m => m.Population, new { @class = "form-control" })
...
```

### 特性

特性必须在动态对象中表示，如果它们是 C# 的保留字（例如 `class`），则必须以 `@` 为前缀。随着所需 HTML 元素变得复杂，HTML 帮助器表达式也变得更加笨拙。标签帮助器通过使用 HTML 特性来消除这种笨拙感，如下所示：

```
...
...
```

其结果是与 HTML 的本质更加自然地契合，并生成更易于阅读和理解的视图。MVC 仍然支持 HTML 帮助器（实际上，标签帮助器在幕后也使用 HTML 帮助器），因此你可以在最初为 MVC 5 开发的视图中使用它们以实现向后兼容，但新视图应充分利用标签帮助器提供的更自然的方法。

特性的名称会自动从默认的 HTML 风格 `bs-button-color` 转换为 C# 风格 `BsButtonColor`。你可以使用除 `asp-`（微软使用）和 `data-`（保留给发送到客户端的自定义特性）之外的任何特性前缀。在示例中，我使用此特性来接收要应用于 `Process` 方法中 `button` 元素的配色方案，如下所示：

```
...
output.Attributes.SetAttribute("class", $"btn btn-{BsButtonColor}");
...
```

没有对应 HTML 元素特性的属性不会被设置，这意味着你应该检查以确保没有处理 `null` 或默认值。有关更改标签帮助器作用域（使其仅用于定义你所依赖特性的元素）的详细信息，请参阅“管理标签帮助器的作用域”部分。

> **提示**  
> 为标签帮助器属性使用 HTML 特性名称并不总能带来可读或易于理解的类。你可以使用 `HtmlAttributeName` 特性来打破属性名称与其所代表的特性之间的关联，该特性可用于指定属性将代表的 HTML 特性。

### 生成输出

`Process` 方法通过配置作为参数接收的 `TagHelperOutput` 对象来转换元素。`TagHelperOutput` 最初描述的是 Razor 视图中出现的 HTML 元素，并通过表 23-4 中描述的属性和方法进行修改。

**表 23-4. `TagHelperOutput` 属性和方法**

| 名称 | 描述 |
| --- | --- |
| `TagName` | 此属性用于获取或设置输出元素的标签名称。 |
| `Attributes` | 此属性返回一个包含输出元素特性的字典。 |
| `Content` | 此属性返回一个 `TagHelperContent` 对象，用于设置元素的内容。 |
| `PreElement` | 此属性返回一个 `TagHelperContext` 对象，用于在输出元素之前向视图中插入内容。请参阅“前置和追加内容及元素”部分。 |
| `PostElement` | 此属性返回一个 `TagHelperContext` 对象，用于在输出元素之后向视图中插入内容。请参阅“前置和追加内容及元素”部分。 |
| `PreContent` | 此属性返回一个 `TagHelperContext` 对象，用于在输出元素的内容之前插入内容。请参阅“前置和追加内容及元素”部分。 |
| `PostContent` | 此属性返回一个 `TagHelperContext` 对象，用于在输出元素的内容之后插入内容。请参阅“前置和追加内容及元素”部分。 |
| `TagMode` | 此属性使用 `TagMode` 枚举中的值指定输出元素的写入方式。请参阅“创建简写元素”部分。 |
| `SupressOuput()` | 调用此方法会将元素从视图中排除。请参阅“抑制输出元素”部分。 |

在 `ButtonTagHelper` 类中，我使用了 `Attributes` 字典向 HTML 元素添加了一个 `class` 特性，该特性指定了按钮的 Bootstrap 样式，包括 `BsButtonColor` 属性的值，这意味着可以使用 Bootstrap 名称（如 `primary`、`info` 和 `danger`）指定不同的颜色。

## 注册标签帮助器

标签帮助器类只有在使用 Razor `@addTagHelper` 表达式注册后才能使用。标签帮助器将应用到的视图集取决于 `@addTagHelper` 表达式的使用位置。对于单个视图，该表达式出现在视图本身中。对于应用程序中的一部分视图，该表达式出现在包含这些视图或其父文件夹的 `_ViewImports.cshtml` 文件中，例如，`/Views/Home/_ViewImports.cshtml` 文件中的 `@addTagHelper` 表达式会为与 `Home` 控制器关联的所有视图注册标签帮助器。我希望本章中创建的标签帮助器在应用程序的所有视图中都可用，因此我使用了最后一个选项，即将 `@addTagHelper` 表达式添加到 `Views/_ViewImports.cshtml` 文件中，如清单 23-11 所示。

```
@using Cities.Models
@addTagHelper Cities.Infrastructure.TagHelpers.*, Cities
```

**清单 23-11.** 在 `Views` 文件夹的 `_ViewImports.cshtml` 文件中注册标签帮助器

参数的第一部分指定标签帮助器类的名称（支持通配符），第二部分指定定义这些类的程序集的名称。在清单中，我注册了来自 `Cities` 程序集的 `Cities.Infrastructure.TagHelpers` 命名空间中的所有标签帮助器。

## 使用标签帮助器

最后一步是使用标签帮助器来转换元素。在清单 23-12 中，我从 `Create.cshtml` 视图的 `button` 元素中移除了 `class` 特性，并将其替换为 `ButtonTagHelper` 类所查找的特性。

```
@model City
@{  Layout = "_Layout"; }

名称：

国家：

人口：

添加
取消
```

**清单 23-12.** 在 `Views/Home` 文件夹的 `Create.cshtml` 文件中使用标签帮助器

如果你运行应用程序并单击“创建”按钮，浏览器将请求 `/Home/Create` URL，你将看到“添加”按钮的样式和颜色已更改，如图 23-2 所示。

![A338050_7_En_23_Fig2_HTML.jpg](img/A338050_7_En_23_Fig2_HTML.jpg)

**图 23-2.** 使用标签帮助器设置按钮样式

## 对标签帮助器进行单元测试

对标签帮助器类进行单元测试是一个相对简单的过程，其关键在于为 `Process` 方法提供有意义的内容以供其处理。以下是清单 23-12 中标签帮助器的单元测试示例：

```
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Cities.Infrastructure.TagHelpers;
using Microsoft.AspNetCore.Razor.TagHelpers;
using Xunit;
namespace Cities.Tests {
public class TagHelperTests {
[Fact]
public void TestTagHelper() {
// 安排
var context = new TagHelperContext(
new TagHelperAttributeList(),
new Dictionary(),
"myuniqueid");
var output = new TagHelperOutput("button",
new TagHelperAttributeList(), (cache, encoder) =>
Task.FromResult
(new DefaultTagHelperContent()));
// 执行
var tagHelper = new ButtonTagHelper {
BsButtonColor = "testValue"
};
tagHelper.Process(context, output);
// 断言
Assert.Equal($"btn btn-{tagHelper.BsButtonColor}",
output.Attributes["class"].Value);
}
}
}
```

### 该单元测试的大部分工作在于设置 `TagHelperContext` 和 `TagHelperOutput` 对象，以便将它们传递给标签帮助器的 `Process` 方法，并检查以确保 HTML 元素已被正确转换。准备测试标签帮助器所需的工作量，自然取决于其操作的 HTML 的复杂程度以及转换的程度。不过，大多数标签帮助器相对简单，可以通过遵循前面展示的基本模式进行测试。

## 管理标签帮助器的作用域

标签帮助器会应用于给定类型的所有元素，这意味着上一节创建的 `ButtonTagHelper` 类的 `Process` 方法将针对应用程序中每个视图中的每个 `button` 元素被调用。这并不总是有用的。为了举例说明这个问题，我在 `Create.cshtml` 视图中添加了另一个按钮元素，如清单 23-13 所示。

```
@model City
@{  Layout = "_Layout"; }

名称：

国家：

人口：

添加
重置
取消

清单 23-13.
在 Views/Home 文件夹的 Create.cshtml 文件中添加一个按钮元素
```

新的按钮元素已经有一个 `class` 属性，并且不需要 `ButtonTagHelper` 类执行的转换。但是，如果你运行应用程序并请求 `/Home/Create` URL，你会发现问题出现了，如图 23-3 所示。

![A338050_7_En_23_Fig3_HTML.jpg](img/A338050_7_En_23_Fig3_HTML.jpg)

图 23-3. 标签帮助器默认作用域的效果

通过查看发送到浏览器的 HTML，你可以发现格式不佳的原因，这揭示了 `class` 属性的问题，如下所示：

```
重置
```

MVC 将 `ButtonTagHelper` 应用到了新的 `button` 元素，但由于 HTML 元素上没有对应的 `bs-button-color` 属性，因此没有为 `BsButtonColor` 属性设置值。结果，标签帮助器用一个未能正确指定 Bootstrap 样式的 `class` 属性替换了原有的 `class` 属性，从而产生了一个格式不佳的元素。

### 缩小标签帮助器的作用域

解决这个问题有两种可能的方法。第一种是修改 `ButtonTagHelper` 类，使其能够感知可能遇到的不同按钮元素。对于示例应用程序，这将涉及检查是否存在 `bs-button-color` 属性，并确保如果已定义了 `class` 属性，则不要替换它。这种方法的问题在于，随着包含 `button` 元素的视图被添加到应用程序中，标签帮助器类会变得越来越复杂，并且所有新增的复杂性都描述了 `ButtonTagHelper` 类不会执行其转换的条件。

第二种方法是允许标签帮助器描述对其使用方式的限制，从而缩小其应用的作用域。标签帮助器的限制通过使用 `HtmlTargetElement` 属性来应用，如清单 23-14 所示。

```csharp
using Microsoft.AspNetCore.Razor.TagHelpers;
namespace Cities.Infrastructure.TagHelpers {
[HtmlTargetElement("button", Attributes = "bs-button-color", ParentTag = "form")]
public class ButtonTagHelper : TagHelper {
public string BsButtonColor { get; set; }
public override void Process(TagHelperContext context,
TagHelperOutput output) {
output.Attributes.SetAttribute("class", $"btn btn-{BsButtonColor}");
}
}
}
```

清单 23-14. 在 `Infrastructure/TagHelpers` 文件夹的 `ButtonTagHelper.cs` 文件中缩小作用域

`HtmlTargetElement` 属性描述了标签帮助器所应用的元素。第一个参数指定元素类型，并支持表 23-5 中描述的其他命名属性。

表 23-5. `HtmlTargetElement` 属性

| 名称 | 描述 |
| --- | --- |
| `Attributes` | 此属性用于指定标签帮助器仅应用于具有给定属性集的元素，属性集以逗号分隔列表的形式提供。元素必须拥有所有指定的属性。以星号结尾的属性名称将被视为前缀，因此 `bs-button-*` 将匹配 `bs-button-color`、`bs-button-size` 等。 |
| `ParentTag` | 此属性用于指定标签帮助器仅应用于包含在给定类型元素内部的元素。 |
| `TagStructure` | 此属性用于指定标签帮助器仅应用于其标签结构与 `TagStructure` 枚举中给定值相对应的元素，该枚举定义了 `Unspecified`、`NormalOrSelfClosing` 和 `WithoutEndTag`。 |

在清单 23-14 中，我限制了 `ButtonTagHelper` 类，使其仅应用于具有 `bs-button-color` 属性且父元素为 `form` 元素的 `button` 元素。如果你运行应用程序并请求 `/Home/Create` URL，你会看到“重置”按钮不再被转换，因为它缺少所需的属性，如图 23-4 所示。

![A338050_7_En_23_Fig4_HTML.jpg](img/A338050_7_En_23_Fig4_HTML.jpg)

图 23-4. 缩小标签帮助器的作用域

#### 扩大标签帮助器的作用域

`HtmlTargetElement` 属性也可以用来扩大标签帮助器的作用域，使其匹配更广泛的元素。当你需要对多种元素类型执行相同的转换时，这很有用，这与基于标签帮助器类名匹配元素的前提相悖，如清单 23-15 所示。

```csharp
using Microsoft.AspNetCore.Razor.TagHelpers;
namespace Cities.Infrastructure.TagHelpers {
[HtmlTargetElement(Attributes = "bs-button-color", ParentTag = "form")]
public class ButtonTagHelper : TagHelper {
public string BsButtonColor { get; set; }
public override void Process(TagHelperContext context,
TagHelperOutput output) {
output.Attributes.SetAttribute("class", $"btn btn-{BsButtonColor}");
}
}
}
```

清单 23-15. 在 `Infrastructure/TagHelpers` 文件夹的 `ButtonTagHelper.cs` 文件中扩大作用域

此清单省略了 `HtmlTargetElement` 的元素类型，这意味着标签帮助器将应用于任何具有 `bs-button-color` 属性的元素，无论元素类型如何。在清单 23-16 中，我修改了表单中的 `a` 元素，它使用了与 `button` 元素相同的 Bootstrap 样式集，以便它将被标签帮助器转换。

```html
@model City
@{  Layout = "_Layout"; }

<form asp-action="Create" method="post">
    <div class="form-group">
        <label asp-for="Name">名称：</label>
        <input asp-for="Name" class="form-control" />
    </div>
    <div class="form-group">
        <label asp-for="Country">国家：</label>
        <input asp-for="Country" class="form-control" />
    </div>
    <div class="form-group">
        <label asp-for="Population">人口：</label>
        <input asp-for="Population" class="form-control" />
    </div>
    <button type="submit" class="btn btn-primary">添加</button>
    <button type="reset" class="btn btn-secondary">重置</button>
    <a asp-action="Index" class="btn btn-secondary">取消</a>
</form>
```

清单 23-16. 在 `Views/Home` 文件夹的 `Create.cshtml` 文件中修改一个锚点元素

扩大标签帮助器的作用域意味着你不必创建在不同元素类型上重复相同操作的标签帮助器。然而，需要小心谨慎，因为随着应用程序中视图内容的演变，很容易创建一个在未来会过于广泛地匹配元素的标签帮助器。一种更平衡的方法是多次应用 `HtmlTargetElement` 属性，将完整的元素集指定为狭义定义匹配的组合，如清单 23-17 所示。

```csharp
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace Cities.Infrastructure.TagHelpers {

[HtmlTargetElement("button", Attributes = "bs-button-color", ParentTag = "form")]

[HtmlTargetElement("a", Attributes = "bs-button-color", ParentTag = "form")]

public class ButtonTagHelper : TagHelper {

public string BsButtonColor { get; set; }

public override void Process(TagHelperContext context,

TagHelperOutput output) {

output.Attributes.SetAttribute("class", $"btn btn-{BsButtonColor}");

}

}

}
```

清单 23-17. 在 `Infrastructure/TagHelpers` 文件夹的 `ButtonTagHelper.cs` 文件中平衡作用域

此配置对应用程序具有相同的效果，但确保如果我在开发后期出于不同原因开始向不同元素类型添加 `bs-button-color` 属性，标签帮助器不会引发问题。

## 排序标签帮助器执行

作为一般规则，最好在任何给定的 HTML 元素上只使用一个标签帮助器。这是因为很容易造成一个标签帮助器覆盖另一个标签帮助器所应用的转换，从而覆盖属性值或内容。如果确实需要应用多个标签帮助器，则可以通过设置从 `TagHelper` 基类继承的 `Order` 属性来控制它们的执行顺序。管理顺序有助于最大限度地减少标签帮助器之间的冲突，尽管仍然很容易遇到问题。

## 高级标签帮助器功能

上一节演示了如何创建基本的标签帮助器，但这只是冰山一角。在接下来的章节中，我将展示标签帮助器的更高级用法及其提供的功能。

### 创建速记元素

标签帮助器不仅限于转换标准 HTML 元素，还可以用于将自定义元素替换为常用内容。这对于使视图更简洁并使其意图更明显来说是一个有用的功能。为了演示，我将 `Create.cshtml` 视图中的 `button` 元素替换为清单 23-18 中所示的自定义元素。

```html
@model City
@{  Layout = "_Layout"; }

<form asp-action="Create" method="post">
    <div class="form-group">
        <label asp-for="Name">名称：</label>
        <input asp-for="Name" class="form-control" />
    </div>
    <div class="form-group">
        <label asp-for="Country">国家：</label>
        <input asp-for="Country" class="form-control" />
    </div>
    <div class="form-group">
        <label asp-for="Population">人口：</label>
        <input asp-for="Population" class="form-control" />
    </div>
    <button type="submit" class="btn btn-primary">添加</button>
    <button type="reset" class="btn btn-secondary">重置</button>
    <a asp-action="Index" class="btn btn-secondary">取消</a>
</form>
```

# 标签帮助器

```html
<label asp-for="Country">国家：</label>
<input asp-for="Country" class="form-control" />
</div>
<div class="form-group">
<label asp-for="Population">人口：</label>
<input asp-for="Population" class="form-control" />
</div>
<div class="form-group">
<formbutton type="submit" bg-color="primary">取消</formbutton>
<formbutton type="reset" bg-color="secondary">重置</formbutton>
</div>
</form>
```

*清单 23-18. 在 `Create.cshtml` 文件中添加自定义 HTML 元素*

`formbutton` 元素不是 HTML 规范的一部分，浏览器无法理解。相反，我将使用这些元素作为生成表单所需按钮元素的速记方式。我在 `Infrastructure/TagHelper` 文件夹中添加了一个名为 `FormButtonTagHelper.cs` 的类文件，并定义了清单 23-19 中所示的类。

> **提示：** 在处理不属于 HTML 规范的自定义元素时，必须应用 `HtmlTargetElement` 属性并指定元素名称，如清单 23-19 所示。基于类名将标签帮助器应用于元素的约定仅适用于标准元素名称。

```csharp
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace Cities.Infrastructure.TagHelpers {

[HtmlTargetElement("formbutton")]

public class FormButtonTagHelper : TagHelper {

public string Type { get; set; } = "Submit";

public string BgColor { get; set; } = "primary";

public override void Process(TagHelperContext context,

TagHelperOutput output) {

output.TagName = "button";

output.TagMode = TagMode.StartTagAndEndTag;

output.Attributes.SetAttribute("class", $"btn btn-{BgColor}");

output.Attributes.SetAttribute("type", Type);

output.Content.SetContent(Type == "submit" ? "添加" : "重置");

}

}

}
```

*清单 23-19. `Infrastructure/TagHelpers` 文件夹中的 `FormButtonTagHelper.cs` 文件*

`Process` 方法使用 `TagHelperOuput` 对象的属性来生成一个完全不同的元素：`TagName` 属性用于指定一个 `button` 元素，`TagMode` 属性用于指定该元素使用开始和结束标签编写，`Attributes.SetAttribute` 方法用于定义带有 Bootstrap 样式的 `class` 属性，`Content` 属性用于设置元素内容。

> **提示：** 请注意，我在清单 23-19 中为输出元素设置了 `type` 属性。这是因为标签帮助器定义了属性的任何属性都会从输出元素中省略。这通常是一个好主意，因为它可以防止用于配置标签帮助器的属性出现在发送到浏览器的 HTML 中。但是，在这种情况下，我使用 `type` 属性来配置标签帮助器，并且我希望它也出现在输出元素中。

设置 `TagName` 属性很重要，因为默认情况下输出元素的编写风格与自定义元素相同。在清单 23-18 中，我使用了自闭合标签，如下所示：

```html
<formbutton type="submit" bg-color="primary" />
<formbutton type="reset" bg-color="secondary" />
```

由于我希望输出元素包含内容，因此我必须显式指定 `TagMode.StartTagAndEndTag` 枚举值，以便使用独立的开始和结束标签。

`Content` 属性返回 `TagHelperContent` 类的一个实例，该类用于设置元素的内容。表 23-6 描述了最重要的 `TagHelperContent` 方法。

**表 23-6. 有用的 `TagHelperContent` 方法**

| 名称 | 描述 |
| --- | --- |
| `SetContent(text)` | 此方法设置输出元素的内容。`string` 参数经过编码，以确保其安全地包含在 HTML 元素中。 |
| `SetHtmlContent(html)` | 此方法设置输出元素的内容。假定 `string` 参数已安全编码。请谨慎使用。 |
| `Append(text)` | 此方法安全地编码指定的 `string` 并将其添加到输出元素的内容中。 |
| `AppendHtml(html)` | 此方法将指定的 `string` 添加到输出元素的内容中，而不执行任何编码。请谨慎使用。 |
| `Clear()` | 此方法移除输出元素的内容。 |

在清单 23-19 中，标签帮助器使用 `SetContent` 方法根据通过 `Type` 属性提供的 `type` 属性的值来设置输出元素的内容。如果运行应用程序并请求 `/Home/Create` URL，您将看到自定义的 `formbutton` 元素已被替换为标准 HTML 元素，因此这些元素：

```html
<formbutton type="submit" bg-color="primary" />
<formbutton type="reset" bg-color="secondary" />
```

被转换为这些元素：

```html
<button class="btn btn-primary" type="submit">添加</button>
<button class="btn btn-secondary" type="reset">重置</button>
```

## 前置和追加内容与元素

`TagHelperOutput` 类提供了四个属性，可以轻松地将新内容注入到视图中，使其环绕元素或元素的内容，如表 23-7 所述。在接下来的章节中，我将解释如何在目标元素周围和内部插入内容。

**表 23-7. 用于追加上下文和元素的 `TagHelperOutput` 属性**

| 名称 | 描述 |
| --- | --- |
| `PreElement` | 此属性用于在目标元素之前将元素插入到视图中。 |
| `PostElement` | 此属性用于在目标元素之后将元素插入到视图中。 |
| `PreContent` | 此属性用于在目标元素内、任何现有内容之前插入内容。 |
| `PostContent` | 此属性用于在目标元素内、任何现有内容之后插入内容。 |

### 在输出元素周围插入内容

第一个 `TagHelperOuput` 属性是 `PreElement` 和 `PostElement`，它们用于在输出元素之前和之后向视图插入元素。作为演示，我添加了一个名为 `ContentWrapperTagHelper.cs` 的类文件，并用它创建了清单 23-20 中所示的标签助手类。

```csharp
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace Cities.Infrastructure.TagHelpers {

[HtmlTargetElement("div", Attributes = "title")]

public class ContentWrapperTagHelper : TagHelper {

public bool IncludeHeader { get; set; } = true;

public bool IncludeFooter { get; set; } = true;

public string Title { get; set; }

public override void Process(TagHelperContext context,

TagHelperOutput output) {
```

## 清单 23-20. Infrastructure/TagHelpers 文件夹中的 ContentWrapperTagHelper.cs 文件

```csharp
output.Attributes.SetAttribute("class", "m-1 p-1");

TagBuilder title = new TagBuilder("h1");

title.InnerHtml.Append(Title);

TagBuilder container = new TagBuilder("div");

container.Attributes["class"] = "bg-info m-1 p-1";

container.InnerHtml.AppendHtml(title);

if (IncludeHeader) {

output.PreElement.SetHtmlContent(container);

}

if (IncludeFooter) {

output.PostElement.SetHtmlContent(container);

}

}

}

}
```

这个标签助手会转换带有 `title` 属性的 `div` 元素，其工作原理是利用 `PreElement` 和 `PostElement` 属性来添加一个页眉和一个页脚元素，这些元素将环绕在输出元素周围。

在生成新的 HTML 元素时，你可以使用标准的 C# 字符串格式化来创建所需的内容，但对于除最简单元素之外的所有元素来说，这是一个笨拙且容易出错的过程。一种更稳健的方法是使用 `TagBuilder` 类，该类定义在 `Microsoft.AspNetCore.Mvc.Rendering` 命名空间中，允许以更结构化的方式创建元素。`TagHelperContent` 类定义了接受 `TagBuilder` 对象的方法，这使得在标签助手中创建 HTML 内容变得容易。

这个标签助手使用 `TagBuilder` 类创建一个 `h1` 元素，该元素包含在一个已使用 `Bootstrap` 类设置样式的 `div` 元素中。还有可选的 `bool include-header` 和 `include-footer` 属性，用于指定内容注入的位置，默认是在输出元素之前和之后添加元素。在清单 23-21 中，我更新了共享布局，使其包含一个将被标签助手转换的元素。

## 清单 23-21. 在 Views/Shared 文件夹中的 _Layout.cshtml 文件中启用标签助手

```html
Cities

@RenderBody()
```

如果你运行应用程序，你会看到标签助手在整个应用程序中生效，并为每个页面添加了页眉和页脚，如图 23-5 所示。

![A338050_7_En_23_Fig5_HTML.jpg](img/A338050_7_En_23_Fig5_HTML.jpg)

图 23-5. 使用标签助手插入 HTML 元素

### 在输出元素内部插入内容

`PreContent` 和 `PostContent` 属性用于在输出元素内部插入内容，环绕原始内容。作为演示，我在 `Infrastructure/TagHelpers` 文件夹中添加了一个名为 `TableCellTagHelper.cs` 的类，并用它定义了清单 23-22 中所示的类。

## 清单 23-22. Infrastructure/TagHelpers 文件夹中的 TableCellTagHelper.cs 文件

```csharp
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace Cities.Infrastructure.TagHelpers {

[HtmlTargetElement("td", Attributes = "wrap")]

public class TableCellTagHelper : TagHelper {

public override void Process(TagHelperContext context,

TagHelperOutput output) {

output.PreContent.SetHtmlContent("");

output.PostContent.SetHtmlContent("");

}

}

}
```

这个标签助手作用于带有 `wrap` 属性的 `td` 元素，并在输出元素的内容周围插入 `b` 和 `i` 元素。在清单 23-23 中，我将 `wrap` 属性添加到了 `Index.cshtml` 视图文件中的一个表格单元格中。

## 清单 23-23. 在 Views/Home 文件夹中的 Index.cshtml 文件中添加 HTML 属性

```html
@model IEnumerable

@{  Layout = "_Layout"; }

Name

Country

Population

@foreach (var city in Model) {

@city.Name

@city.Country

@city.Population?.ToString("#,###")

}

Create
```

如果你运行应用程序，你会看到列出 `City` 对象的表格中第一列单元格以粗体、斜体文本显示。检查发送到浏览器的 HTML，你会看到通过 `PreContent` 和 `PostContent` 属性添加的内容如何出现在元素原始内容的两侧，如下所示：

```html
...

London

UK

8,539,000

...
```

**提示**

请注意，`wrap` 属性保留在了输出元素上。这是因为我没有在标签助手类中定义与此属性对应的属性。如果你希望阻止属性包含在输出中，那么即使在标签助手类中不需要使用该属性值，也要为它们定义一个属性。

### 获取视图上下文数据并使用依赖注入

标签助手（包括我在第 24 章和第 25 章中描述的内置助手）最常见的用途之一是转换元素，使其包含当前请求或当前视图模型的详细信息。作为示例，我在 `Infrastructure/TagHelpers` 文件夹中添加了一个名为 `FormTagHelper.cs` 的类文件，并定义了清单 23-24 中所示的类。

## 清单 23-24. Infrastructure/TagHelpers 文件夹中的 FormTagHelper.cs 文件内容

```csharp
using Microsoft.AspNetCore.Mvc;

using Microsoft.AspNetCore.Mvc.Rendering;

using Microsoft.AspNetCore.Mvc.Routing;

using Microsoft.AspNetCore.Mvc.ViewFeatures;

using Microsoft.AspNetCore.Razor.TagHelpers;

namespace Cities.Infrastructure.TagHelpers {

public class FormTagHelper : TagHelper {

private IUrlHelperFactory urlHelperFactory;

public FormTagHelper(IUrlHelperFactory factory) {

urlHelperFactory = factory;

}

[ViewContext]

[HtmlAttributeNotBound]

public ViewContext ViewContextData { get; set; }

public string Controller { get; set; }

public string Action { get; set; }

public override void Process(TagHelperContext context,

TagHelperOutput output) {

IUrlHelper urlHelper = urlHelperFactory.GetUrlHelper(ViewContextData);

output.Attributes.SetAttribute("action", urlHelper.Action(

Action ??

ViewContextData.RouteData.Values["action"].ToString(),

Controller ??

ViewContextData.RouteData.Values["controller"].ToString()));

}

}

}
```

顾名思义，`FormTagHelper` 类作用于 `form` 元素，设置其 `action` 属性以指定表单数据将发送到哪里。如果 `form` 元素具有 `controller` 和 `action` 属性，则将使用这些值来生成目标 URL；否则，将使用当前请求的路由数据中的 `controller` 和 `action` 值。

为了获取上下文数据，我添加了一个名为 `ViewContextData` 的属性，并用两个属性对其进行了修饰，如下所示：

```csharp
...

[ViewContext]
```

# 标签助手

## 属性与视图上下文

`[HtmlAttributeNotBound]`

```csharp
public ViewContext ViewContextData { get; set; }
```

`ViewContext` 属性表示，当创建 `FormTagHelper` 类的新实例时，此属性的值应被赋予一个 `ViewContext` 对象，如第 18 章所述。`ViewContext` 类提供了正在渲染的视图、路由数据以及当前 HTTP 请求的详细信息，如第 21 章所述。

`HtmlAttributeNotBound` 属性阻止 MVC 在 `input` HTML 元素上存在 `view-context` 属性时为此属性赋值。这是良好的实践，特别是当你为其他开发者编写标签助手时。

### 提示

`form` 类有一个内置的标签助手，可用于定位操作方法，你应该在实际项目中使用它。本节中的助手仅用于演示如何使用上下文数据。有关内置标签助手的详细信息，请参见第 24 章。

标签助手可以在其构造函数中声明对服务的依赖，这些依赖通过依赖注入功能解析。在此示例中，我声明了对 `IUrlHelperFactory` 服务的依赖，该服务允许从路由数据创建出站 URL（并且是第 16 章中描述的 `Controller` 类提供的 `Url` 属性背后的服务）。在 `Process` 方法中，标签助手使用 `IUrlHelperFactory.GetUrlHelper` 方法获取一个 `IUrlHelper` 对象，该对象使用 `ViewContext` 对象进行配置，然后用于为输出元素上的 `action` 属性创建 URL。清单 23-25 显示了视图的准备过程，其中我移除了 `action` 属性，以便标签助手可以设置它。

```razor
@model City

@{  Layout = "_Layout"; }

<label>Name:</label>

<input name="Name" />

<label>Country:</label>

<input name="Country" />

<label>Population:</label>

<input name="Population" />

<button type="submit">Cancel</button>
```

**清单 23-25. 在 Create.cshtml 文件中移除表单元素属性**

如果你运行应用程序，请求 `/Home/Create` URL，并检查发送到浏览器的 HTML，你将看到 `form` 元素有一个 `action` 属性，其值是使用上下文数据获取的，如下所示：

```html
...

<form action="/Home/Create" method="post">...

...
```

## 使用视图模型

标签助手可以操作视图模型，定制它们执行的转换或创建的输出。为了演示，我在 `Infrastructure/TagHelpers` 文件夹中添加了一个名为 `LabelAndInputTagHelper.cs` 的文件，并用它来定义清单 23-26 中所示的类。

```csharp
using Microsoft.AspNetCore.Mvc.ViewFeatures;

using Microsoft.AspNetCore.Razor.TagHelpers;

namespace Cities.Infrastructure.TagHelpers {

[HtmlTargetElement("label", Attributes = "helper-for")]

[HtmlTargetElement("input", Attributes = "helper-for")]

public class LabelAndInputTagHelper : TagHelper {

public ModelExpression HelperFor { get; set; }

public override void Process(TagHelperContext context,

TagHelperOutput output) {

if (output.TagName == "label") {

output.TagMode = TagMode.StartTagAndEndTag;

output.Content.Append(HelperFor.Name);

output.Attributes.SetAttribute("for", HelperFor.Name);

} else if (output.TagName == "input") {

output.TagMode = TagMode.SelfClosing;

output.Attributes.SetAttribute("name", HelperFor.Name);

output.Attributes.SetAttribute("class", "form-control");

if (HelperFor.Metadata.ModelType == typeof(int?)) {

output.Attributes.SetAttribute("type", "number");

}

}

}

}

}
```

**清单 23-26. Infrastructure/TagHelpers 文件夹中的 LabelAndInputTagHelper.cs 文件**

此标签助手转换具有 `helper-for` 属性的 `label` 和 `input` 元素。这个标签助手的重要部分是 `HelperFor` 属性的类型，它用于接收 `helper-for` 属性的值。

```csharp
...

public ModelExpression HelperFor { get; set; }

...
```

`ModelExpression` 类在你想要操作视图模型的一部分时使用，这通过直接跳转并展示标签助手如何在视图中应用来最容易解释，如清单 23-27 所示。

```razor
@model Cities.Models.City

@{  Layout = "_Layout"; }

<label helper-for="Name"></label>

<input helper-for="Name" />

<label helper-for="Country"></label>

<input helper-for="Country" />

<label helper-for="Population"></label>

<input helper-for="Population" />

<button type="submit">Cancel</button>
```

**清单 23-27. 在 Views/Home 文件夹的 Create.cshtml 文件中应用标签助手**

`helper-for` 属性的值是 `Model` 类的一个属性，由 MVC 检测并作为 `ModelExpression` 对象呈现给标签助手。

我不打算详细描述 `ModelExpression` 类，因为对类型的任何内省都会导致无休止的类和属性列表。此外，MVC 附带了一组有用的内置标签助手，它们使用视图模型来转换元素，如第 24 章所述，这意味着你不需要创建自己的标签助手。

对于示例标签助手，我使用了两个值得描述的基本功能。第一个是获取模型属性的名称，以便我可以将其包含在输出元素中，如下所示：

```csharp
...

output.Content.Append(HelperFor.Name);

output.Attributes.SetAttribute("for", HelperFor.Name);

...
```

`Name` 属性返回模型属性的名称。第二个功能是获取模型属性的类型，以便我可以更改 `input` 元素上 `type` 属性的值，如下所示：

```csharp
...

if (HelperFor.Metadata.ModelType == typeof(int?)) {

output.Attributes.SetAttribute("type", "number");

}

...
```

如果你运行示例，请求 `/Home/Create` URL，并检查发送到浏览器的 HTML，你将看到以下元素：

```html
<label for="Name">Name</label>

<input class="form-control" id="Name" name="Name" type="text" />

<label for="Country">Country</label>

<input class="form-control" id="Country" name="Country" type="text" />

<label for="Population">Population</label>

<input class="form-control" id="Population" name="Population" type="number" />
```

`Population input`元素的`type`属性已设置为`number`，以反映 C#类中的`City.Population`属性是`int`，展示了标签助手生成的 HTML 如何反映模型的不同特征。根据你使用的浏览器，此`input`元素将只允许输入数字。

## 在标签助手之间协调

`TagHelperContext.Items`属性提供了一个字典，用于在操作元素的标签助手和操作其后代的标签助手之间进行协调。为了演示`Items`集合的使用，我在`Infrastructure/TagHelpers`文件夹中添加了一个名为`CoordinatingTagHelpers.cs`的类文件，并用它来定义清单 23-28 中所示的一对标签助手。

```csharp
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace Cities.Infrastructure.TagHelpers {

[HtmlTargetElement("div", Attributes = "theme")]

public class ButtonGroupThemeTagHelper : TagHelper {

public string Theme { get; set; }

public override void Process(TagHelperContext context,

TagHelperOutput output) {

context.Items["theme"] = Theme;

}

}

[HtmlTargetElement("button", ParentTag = "div")]

[HtmlTargetElement("a", ParentTag = "div")]

public class ButtonThemeTagHelper : TagHelper {

public override void Process(TagHelperContext context,

TagHelperOutput output) {

if (context.Items.ContainsKey("theme")) {

output.Attributes.SetAttribute("class",

$"btn btn-{context.Items["theme"]}");

}

}

}

}
```

清单 23-28. `Infrastructure/TagHelpers`文件夹中的`CoordinatingTagHelpers.cs`文件

第一个标签助手是`ButtonGroupThemeTagHelper`类，它操作具有`theme`属性的`div`元素。协调标签助手可以转换它们自己的元素，但此示例只是将`theme`属性的值添加到`Items`字典中，以便它可以用于操作`div`元素内包含的元素的标签助手。

第二个标签助手是`ButtonThemeTagHelper`类，它操作包含在`div`元素内的`button`和`a`元素。此助手使用`Items`字典中的`theme`值来为其输出元素设置 Bootstrap 样式。清单 23-29 显示了一组将应用这些助手的元素。

```razor
@model Cities.Models.City

@{  Layout = "_Layout"; }

<div theme="primary">

<button>Add</button>

<a href="/">Reset</a>

<button type="submit">Cancel</button>

</div>
```

清单 23-29. 在`Views/Home`文件夹中的`Create.cshtml`文件中应用协调标签助手

如果你运行应用程序并请求 `/Home/Create` URL，你会看到这组按钮的样式完全相同。如果你将 `div` 元素上的 `theme` 属性值改为另一个 Bootstrap 主题设置（例如 `info` 或 `danger`），然后重新加载页面，你会看到按钮的样式随之改变，如图 23-6 所示。

![A338050_7_En_23_Fig6_HTML.jpg](img/A338050_7_En_23_Fig6_HTML.jpg)

图 23-6. 协调标签助手

### 抑制输出元素

标签助手可用于阻止某个元素被包含在发送给浏览器的 HTML 中，方法是调用 `Process` 方法接收到的 `TagHelperOutput` 对象上的 `SuppressOuput` 方法。在清单 23-30 中，我在共享布局中添加了一个元素，用于显示一条非常显眼的消息，但我只希望该消息在对特定操作的请求中显示。

```html
<div class="alert alert-danger">
    <strong>重要消息</strong>
</div>
@RenderBody()
```

清单 23-30. 在`Views/Shared`文件夹中的`_Layout.cshtml`文件中添加一条可见消息

`show-for-action` 属性指定了我希望显示警告的操作名称。在真实应用中，这并非控制内容包含的有用方式，但对于只有一个控制器和两个操作名称的示例应用来说已经足够了。清单 23-31 展示了 `SelectiveTagHelper.cs` 类文件的内容，我将其添加到了 `Infrastructure/TagHelpers` 文件夹中。

```csharp
using System;
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace Cities.Infrastructure.TagHelpers {

[HtmlTargetElement(Attributes = "show-for-action")]
public class SelectiveTagHelper : TagHelper {

public string ShowForAction { get; set; }

[ViewContext]
[HtmlAttributeNotBound]
public ViewContext ViewContext { get; set; }

public override void Process(TagHelperContext context,
TagHelperOutput output) {
if (!ViewContext.RouteData.Values["action"].ToString()
.Equals(ShowForAction, StringComparison.OrdinalIgnoreCase)) {
output.SuppressOutput();
}
}
}
}
```

清单 23-31. `Infrastructure/TagHelpers`文件夹中的`SelectiveTagHelper.cs`文件

# 24. 使用表单标签助手

这个标签助手使用 `ViewContext` 从路由数据中获取 `action` 值，并将其与 HTML 元素上 `show-for-action` 属性的值进行比较。如果它们不匹配，则会调用 `SuppressOutput` 方法。要查看效果，请启动应用程序并请求 `/Home/Index` 和 `/Home/Create` URL。如图 23-7 所示，只有当目标操作是 `Index` 时，才会显示该消息。

![A338050_7_En_23_Fig7_HTML.jpg](img/A338050_7_En_23_Fig7_HTML.jpg)

图 23-7. 使用标签助手抑制元素

## 本章小结

在本章中，我描述了标签助手的使用，这是 ASP.NET Core MVC 的新增功能。我解释了它们在 Razor 视图中扮演的角色，并演示了如何创建、注册和应用自定义标签助手。我向你展示了如何控制标签助手的范围，并描述了标签助手转换 HTML 元素的不同方式。在下一章中，我将介绍用于处理 HTML 表单元素的标签助手。

MVC 提供了一组内置的标签助手，用于对 HTML 元素执行常见的必要转换。在本章中，我将介绍操作 HTML 表单的标签助手，其中包括 `form`、`input`、`label`、`select`、`option` 和 `textarea` 元素。在第 25 章中，我将介绍其他内置的标签助手，它们提供与表单无关的功能。表 24-1 将表单标签助手置于上下文中。

表 24-1. 将表单标签助手置于上下文中

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 表单标签助手用于转换 HTML 表单元素，这样你就不必编写自定义标签助手来解决最常见的问题。 |
| 它们为什么有用？ | 表单标签助手确保 HTML 表单元素（包括表单内部的元素，如 `label` 和 `input`）能够一致地生成。在大多数情况下，标签助手确保诸如 `id`、`name` 和 `for` 等重要属性直接通过视图模型类设置，但某些标签助手也可以生成内容，例如用 `option` 元素填充 `select` 元素。 |
| 它们如何使用？ | 内置标签助手会查找以 `asp-` 为前缀的属性，例如 `asp-for`。 |
| 是否存在任何陷阱或限制？ | 唯一的限制在于，必须将模型数据提供给生成 `select` 元素内部 `option` 元素的标签助手。在“使用 Select 和 Option 元素”一节中，我描述了这个问题，并提供了一个解决该问题的自定义标签助手。 |
| 是否有替代方案？ | 你可以在视图中编写 HTML 表单，完全不使用标签助手属性。你也可以使用我在第 23 章中描述的技术，编写自己的标签助手。 |

表 24-2 总结了本章内容。

**表 24-2. 本章总结**

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 设置 `form` 元素上的 `action` 属性 | 使用 `form` 元素标签助手 | |
| 防止跨站请求伪造 | 将 `ValidateAntiForgeryToken` 属性应用于操作方法，并可选择在 `form` 元素上将 `asp-antiforgery` 属性设置为 `true` | 6, 7 |
| 设置 `input` 元素上的 `id`、`name` 和 `value` 属性 | 应用 `asp-for` 属性 | |
| 格式化 `input` 元素显示的值 | 将 `asp-format` 属性应用于 `input` 元素，或在模型类中应用 `DisplayFormat` 属性 | 9–12 |
| 设置 `label` 元素的 `for` 属性和内容 | 应用 `asp-for` 属性 | |
| 更改已应用 `asp-for` 属性的 `label` 元素的内容 | 将 `Display` 属性应用于模型类属性，并使用 `Name` 属性指定内容 | |
| 设置 `select` 元素上的 `id` 和 `name` 属性 | 应用 `asp-for` 属性 | |
| 生成 `option` 元素 | 应用 `asp-items` 属性 | 16–21 |
| 设置 `textarea` 元素上的 `id` 和 `name` 属性 | 应用 `asp-for` 属性 | 22, 23 |

### 准备示例项目

在本章中，我继续使用在第 23 章中创建的 `Cities` 项目。对于本章，我想启用 MVC 自带的内置标签助手，并禁用我在第 23 章中创建的自定义助手。清单 24-1 显示了我对视图导入文件所做的更改，其中我将 `Cities` 程序集中助手类的 `@addTagHelper` 表达式替换为设置 MVC 标签助手的表达式，这些标签助手定义在名为 `Microsoft.AspNetCore.Mvc.TagHelpers` 的程序集中。

```
@using Cities.Models

@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

清单 24-1. 更改 Views 文件夹中 `_ViewImports.cshtml` 文件中的标签助手

### 重置视图和布局

清单 24-2 显示了 `Index.cshtml` 视图的内容，其中我移除了自定义标签助手类使用的属性。

```
@model IEnumerable<City>

@{  Layout = "_Layout"; }

<th>名称</th>
<th>国家</th>
<th>人口</th>

@foreach (var city in Model) {
    <tr>
        <td>@city.Name</td>
        <td>@city.Country</td>
        <td>@city.Population?.ToString("#,###")</td>
    </tr>
}

<a asp-action="Create">创建</a>
```

清单 24-2. Views/Home 文件夹中 `Index.cshtml` 文件的内容

清单 24-3 显示了对 `Create.cshtml` 文件的相应更改，我已将其恢复为使用标准 HTML 元素，而不使用第 23 章中使用的属性。

```
@model City

@{  Layout = "_Layout"; }

<div>
    <label>名称:</label>
    <input type="text" />
</div>
<div>
    <label>国家:</label>
    <input type="text" />
</div>
<div>
    <label>人口:</label>
    <input type="text" />
</div>
<button type="submit">添加</button>
<a asp-action="Index">取消</a>
```

清单 24-3. Views/Home 文件夹中 `Create.cshtml` 文件的内容

最后的更改是针对共享布局的，如清单 24-4 所示。

```
<html>
<head>
    <title>城市</title>
</head>
<body>
    @RenderBody()
</body>
</html>
```

清单 24-4. Views/Shared 文件夹中 `_Layout.cshtml` 文件的内容

如果你运行应用程序，你将看到城市列表，并且可以单击“创建”按钮并填写表单以向服务器提交新数据，如图 24-1 所示。

![A338050_7_En_24_Fig1_HTML.jpg](img/A338050_7_En_24_Fig1_HTML.jpg)

图 24-1. 运行示例应用程序

## 使用表单元素

`FormTagHelper` 类是 `form` 元素的内置标签助手，用于管理 HTML 表单的配置，以便它们根据应用程序的路由配置定位到正确的操作方法。此标签助手支持表 24-3 中描述的属性。

表 24-3. 表单元素的内置标签助手属性

| 名称 | 描述 |
| --- | --- |
| `asp-controller` | 此属性用于为 `action` 属性 URL 向路由系统指定 `controller` 值。如果省略，则将使用呈现视图的控制器。 |
| `asp-action` | 此属性用于为 `action` 属性 URL 向路由系统指定操作方法。如果省略，则将使用呈现视图的操作。 |
| `asp-route-*` | 名称以 `asp-route-` 开头的属性用于为 `action` 属性 URL 指定附加值，以便 `asp-route-id` 属性用于向路由系统提供 `id` 段的值。 |
| `asp-route` | 此属性用于指定将用于生成 `action` 属性 URL 的路由名称。 |
| `asp-area` | 此属性用于指定将用于生成 `action` 属性 URL 的区域名称。 |
| `asp-antiforgery` | 此属性控制是否将防伪信息添加到视图中，如“使用防伪功能”一节所述。 |

### 设置表单目标

`FormTagHelper` 类的主要目的是使用应用程序的路由配置来设置 `form` 元素的 `action` 属性，确保表单数据始终发送到正确的 URL，即使路由方案发生变化也是如此。在清单 24-5 中，我使用了 `asp-action` 和 `asp-controller` 属性来定位 `Home` 控制器上的 `Create` 操作方法。

**注意：** 标签助手不会设置 `method` 属性，如果你从 `form` 元素中省略它，那么浏览器将使用 `GET` 请求将表单数据发送到客户端。正如我在第 17 章中解释的那样，如果表单数据用于修改应用程序中的数据，这可能会导致问题。即使你确实想要 `GET` 请求，设置 `method` 属性也是一种好习惯，这样可以明显看出你没有忘记选择方法类型。

```
@model City

@{  Layout = "_Layout"; }

名称:

国家:

人口:

添加

取消

清单 24-5.

在 Views/Home 文件夹的 Create.cshtml 文件中设置表单目标
```

如果你运行应用程序，请求 `/Home/Create` URL，并检查发送到客户端的 HTML，你将看到标签助手向 `form` 元素添加了一个 `action` 属性，并使用路由系统设置其值，如下所示：

## 使用防伪功能

### 跨站请求伪造 (CSRF)

跨站请求伪造（CSRF）是一种利用 Web 应用程序对用户请求认证方式的漏洞进行攻击的手段。大多数 Web 应用程序（包括使用 ASP.NET Core 创建的应用程序）都使用 Cookie 来识别哪些请求与特定会话相关，而用户身份通常与该会话关联。

CSRF（也称为会话劫持）在 [`http://en.wikipedia.org/wiki/Cross-site_request_forgery`](http://en.wikipedia.org/wiki/Cross-site_request_forgery) 中有详细描述，但其原理是：用户在使用你的 Web 应用程序后，在没有通过点击“注销”按钮明确结束会话的情况下，访问了一个恶意网站。此时，应用程序仍认为用户的会话处于活动状态，且浏览器存储的 Cookie 尚未过期。恶意网站包含一些 JavaScript 代码，这些代码会向你的应用程序发送一个表单请求，在未经用户同意的情况下执行某个操作，该操作的性质取决于被攻击的应用程序。由于 JavaScript 代码由用户的浏览器执行，因此向应用程序发出的请求会包含会话 Cookie，而应用程序会在用户不知情或未同意的情况下执行该操作。

如果一个 `form` 元素没有包含 `action` 属性（因为它是由路由系统通过 `asp-controller` 和 `asp-action` 属性生成的），那么 `FormTagHelper` 类会自动启用反 CSRF 功能。该功能会向发送给客户端的 HTML 表单中添加一个隐藏的 `input` 元素，其中包含一个安全令牌，同时还会设置一个 Cookie。只有当请求同时包含 Cookie 和表单中的隐藏值时，应用程序才会处理该请求，而恶意网站无法获取这些信息。每次请求表单时，都会生成一组新的、唯一的令牌。

如果你运行应用程序，请求 `/Home/Create` URL，并查看发送给浏览器的 HTML，你会看到一个隐藏的 `input` 元素，如下所示：

如果你使用浏览器的 F12 工具，你还可以看到添加到响应中的相应 Cookie。将安全令牌添加到 HTML 响应只是过程的一部分；它们还必须由控制器进行验证，如清单 24-6 所示。

```
using Microsoft.AspNetCore.Mvc;
using Cities.Models;
namespace Cities.Controllers {
public class HomeController : Controller {
private IRepository repository;
public HomeController(IRepository repo) {
repository = repo;
}
public ViewResult Index() => View(repository.Cities);
public ViewResult Create() => View();
[HttpPost]
[ValidateAntiForgeryToken]
public IActionResult Create(City city) {
repository.AddCity(city);
return RedirectToAction("Index");
}
}
}
清单 24-6. 在 Controllers 文件夹的 HomeController.cs 文件中验证防伪造令牌
```

`ValidateAntiForgeryToken` 特性确保请求包含有效的反 CSRF 令牌，如果令牌缺失或不包含预期值，则会抛出异常。

`FormTagHelper` 类提供了 `asp-antiforgery` 属性，用于覆盖默认的反 CSRF 行为。如果该属性的值为 `true`，则即使 `form` 元素包含 `action` 属性，响应中也会包含安全令牌。如果该属性的值为 `false`，则会禁用安全令牌。在清单 24-7 中，我显式启用了该功能，尽管由于 `form` 元素上没有定义 `action` 属性，安全令牌本来也会被添加。

```
@model City
@{  Layout = "_Layout"; }

名称：

国家：

人口：

添加
取消

清单 24-7. 在 Views/Home 文件夹的 Create.cshtml 文件中启用反 CSRF 功能
```

**提示**

测试反 CSRF 功能有点棘手。我的做法是：请求包含表单的 URL（本例中为 `/Home/Create`），然后使用浏览器的 F12 开发者工具找到并从表单中移除隐藏的 `input` 元素（或更改该元素的值）。当我填写表单并将其发送到应用程序时，浏览器缺少所需数据的一部分，请求应该会失败并显示错误页面。

## 使用 Input 元素

`input` 元素是 HTML 表单的支柱，是用户向应用程序提供非结构化数据的主要方式。`InputTagHelper` 类用于转换 `input` 元素，使其反映它们所用于收集的视图模型属性的数据类型和格式，并使用表 24-4 中描述的属性。

表 24-4. Input 元素的内置标记帮助器属性

| 名称 | 描述 |
| --- | --- |
| `asp-for` | 此属性用于指定 `input` 元素所代表的视图模型属性。 |
| `asp-format` | 此属性用于指定 `input` 元素所代表的视图模型属性值的格式。 |

### 配置 Input 元素

`asp-for` 属性被设置为视图模型属性的名称，然后用于设置 `input` 元素的 `name`、`id`、`type` 和 `value` 属性。在清单 24-8 中，我将 `asp-for` 属性应用到了 `Create.cshtml` 视图中的 `input` 元素上。

# 清单 24-8. 在 Views/Home 文件夹的 Create.cshtml 文件中配置 Input 元素

```razor
@model City
@{  Layout = "_Layout"; }

名称：

国家：

人口：

添加
取消
```

如果你运行应用程序并请求 `/Home/Create` URL，你会看到标记帮助器已使用 `asp-for` 属性指定的属性来定制每个 `input` 元素，如下面的片段所示（省略了反 CSRF 安全令牌）：

```html
名称：

国家：

人口：

添加
取消
```

`input` 元素的 `type` 属性告诉浏览器如何在表单中显示该元素。你可以在 `Population` 属性的 `input` 元素中看到此过程的一个简单结果，其 `type` 属性被设置为 `number`。这是因为 `Population` 属性的 C# 类型是 `int?`，所以标记帮助器使用 `type` 属性向浏览器指示只接受数值。

**注意**

`type` 属性的解释方式由浏览器决定。并非所有浏览器都能响应 HTML5 规范中定义的所有 `type` 值，即使能响应，其实现方式也存在差异。`type` 属性可以作为一个有用的提示，表明你在表单中期望的数据类型，但你应该使用模型验证功能来确保用户提供可用的数据，如第 27 章所述。

## 表 24-5. C# 属性类型及其生成的 Input 元素类型

| C# 类型 | Input 元素 Type 属性 |
| --- | --- |
| `byte`, `sbyte`, `int`, `uint`, `short`, `ushort`, `long`, `ulong` | `number` |
| `float`, `double`, `decimal` | `text`，并附带用于模型验证的附加属性，如下文所述 |
| `bool` | `checkbox` |
| `string` | `text` |
| `DateTime` | `datetime` |

`float`、`double` 和 `decimal` 类型生成的 `input` 元素的 `type` 为 `text`，因为并非所有浏览器都允许使用可以表示这些类型合法值的全部字符范围。为了向用户提供帮助，标记帮助器会向 `input` 元素添加与模型验证功能一起使用的属性，我将在第 27 章中对此进行描述。

您可以通过在 `input` 元素上定义 `type` 属性来覆盖表 24-5 中显示的默认映射。标签助手不会覆盖您定义的值，这使您可以利用不同的 `input` 元素类型，例如 `password` 或 `hidden`，或者 HTML5 中新增的类型，如 `number`。

这种方法的一个缺点是，您必须记住在给定模型属性生成 `input` 元素的所有视图中设置 `type` 属性。如果需要在多个视图中覆盖默认映射，则可以在 C# 模型类中对该属性应用 `UIHint` 属性，并将表 24-6 中显示的值之一指定为属性参数。

**提示**

如果模型属性不属于表 24-5 中的任何类型，并且未使用 `UIHint` 属性进行修饰，则标签助手会将 `input` 元素的 `type` 属性设置为 `text`。

## 表 24-6. UIHint 参数及其生成的输入元素类型

| 值 | 输入元素类型属性 |
| --- | --- |
| `HiddenInput` | `hidden` |
| `Password` | `password` |
| `Text` | `text` |
| `PhoneNumber` | `tel` |
| `Url` | `url` |
| `EmailAddress` | `email` |
| `Time` | `time`（此值用于显示 `DateTime` 对象的时间部分） |
| `Date` | `date`（此值用于显示 `DateTime` 对象的日期部分） |
| `DateTime-local` | `datetime-local`（此值用于显示不提供时区信息的 `DateTime` 对象） |

## 格式化数据值

当操作方法向视图提供视图模型对象时，标签助手会使用赋予 `asp-for` 属性的属性值来设置 `input` 元素的 `value` 属性。`asp-format` 属性用于指定如何格式化该数据值。

为了演示，我在 `Home` 控制器中添加了一个新的操作方法，如清单 24-9 所示。该操作方法从存储库中选择第一个 `City` 对象，并将其用作 `Create` 视图的视图模型。

```csharp
using Microsoft.AspNetCore.Mvc;
using Cities.Models;
using System.Linq;

namespace Cities.Controllers {
    public class HomeController : Controller {
        private IRepository repository;

        public HomeController(IRepository repo) {
            repository = repo;
        }

        public ViewResult Index() => View(repository.Cities);

        public ViewResult Edit() => View("Create", repository.Cities.First());

        public ViewResult Create() => View();

        [HttpPost]
        [ValidateAntiForgeryToken]
        public IActionResult Create(City city) {
            repository.AddCity(city);
            return RedirectToAction("Index");
        }
    }
}
```

*清单 24-9. 在 Controllers 文件夹的 HomeController.cs 文件中添加操作方法*

如果您运行应用程序，请求 `/Home/Edit` URL，并检查发送到浏览器的 HTML，您将看到 `value` 属性已使用视图模型对象填充，如下所示：

```html
<input type="text" id="Name" name="Name" value="London">
<input type="text" id="Country" name="Country" value="UK">
<input type="number" id="Population" name="Population" value="8500000">
```

`asp-format` 属性接受一个值，该值将传递给标准的 C# 字符串格式化系统，如清单 24-10 所示。

```razor
@model City
@{  Layout = "_Layout"; }

<form asp-action="Create" method="post">
    <div>
        <label asp-for="Name">Name:</label>
        <input asp-for="Name" />
    </div>
    <div>
        <label asp-for="Country">Country:</label>
        <input asp-for="Country" />
    </div>
    <div>
        <label asp-for="Population">Population:</label>
        <input asp-for="Population" asp-format="{0:N0}" />
    </div>
    <button type="submit">Add</button>
    <a asp-action="Index">Cancel</a>
</form>
```

*清单 24-10. 在 Views/Home 文件夹的 Create.cshtml 文件中格式化数据值*

属性值按原样使用，这意味着您必须包含花括号字符和 `0:` 引用，以及您需要的格式。如果您运行应用程序并请求 `/Home/Edit` URL，您将看到 `Population` 值已按如下方式格式化：

```html
<input type="number" id="Population" name="Population" value="8,500,000">
```

应谨慎使用此功能，因为您必须确保应用程序的其余部分已配置为支持您使用的格式。在这种情况下，我通过格式化`Population`值造成了一个问题。标签助手已使用表 24-5 中描述的`Population`属性的默认映射，将`input`元素的`type`属性设置为`number`，但我指定的格式字符串生成了一个包含非数字字符的`value`属性。结果是，尊重`number`元素类型的浏览器（请记住，并非所有浏览器都支持）可能不会在元素中显示任何值。

您还必须确保应用程序能够解析您使用的格式的值。示例应用程序期望接收可以解析为`int`的`Population`值，而包含非数字字符的值将导致验证错误，如第 27 章所述。

## 通过模型类应用格式化

如果您始终希望对模型属性使用相同的格式，则可以使用`DisplayFormat`属性来装饰 C#类，该属性定义在`System.ComponentModel.DataAnnotations`命名空间中。`DisplayFormat`属性需要两个参数来格式化数据值：`DataFormatString`参数指定格式化字符串，`ApplyFormatInEditMode`参数指定在编辑值时也应使用格式化。在清单 24-11 中，我使用`DisplayFormat`属性装饰了`Population`属性，使用的格式可以被应用程序和浏览器作为数字处理。

```csharp
using System.ComponentModel.DataAnnotations;

namespace Cities.Models {
    public class City {
        public string Name { get; set; }
        public string Country { get; set; }
        [DisplayFormat(DataFormatString = "{0:F2}", ApplyFormatInEditMode = true)]
        public int? Population { get; set; }
    }
}
```

*清单 24-11. 在 Models 文件夹的 City.cs 文件中向模型类应用格式化属性*

`asp-format`属性优先于`DisplayFormat`属性，因此我已从视图中移除了该属性，如清单 24-12 所示。

```html
@model City
@{  Layout = "_Layout"; }

<form asp-action="Create" method="post">
    <div>
        <label asp-for="Name">Name:</label>
        <input asp-for="Name" />
    </div>
    <div>
        <label asp-for="Country">Country:</label>
        <input asp-for="Country" />
    </div>
    <div>
        <label asp-for="Population">Population:</label>
        <input asp-for="Population" />
    </div>
    <button type="submit">Add</button>
    <a asp-action="Index">Cancel</a>
</form>
```

*清单 24-12. 在 Views/Home 文件夹的 Create.cshtml 文件中移除格式化属性*

如果您运行应用程序并请求`/Home/Edit` URL，您将看到`Population`值已格式化为带有两位小数，如下所示：

```html
<input type="number" id="Population" name="Population" value="8500000.00">
```

## 使用 Label 元素

`label`元素由`LabelTagHelper`类转换，该类使用视图模型类确保标签无拼写错误且保持一致。只有一个受支持的属性，如表 24-7 所述。

### 表 24-7. Label 元素的内置标签助手属性

| 名称 | 描述 |
| --- | --- |
| `asp-for` | 此属性用于指定`label`元素所代表的视图模型属性。 |

标签助手将使用视图模型属性的名称来设置`for`属性的值和`label`元素的内容。在清单 24-13 中，我将`asp-for`属性应用于表单中的`label`元素，这些元素将由标签助手转换。

```html
@model City
@{  Layout = "_Layout"; }

<form asp-action="Create" method="post">
    <div>
        <label asp-for="Name"></label>
        <input asp-for="Name" />
    </div>
    <div>
        <label asp-for="Country"></label>
        <input asp-for="Country" />
    </div>
    <div>
        <label asp-for="Population"></label>
        <input asp-for="Population" />
    </div>
    <button type="submit">Add</button>
    <a asp-action="Index">Cancel</a>
</form>
```

*清单 24-13. 在 Views/Home 文件夹的 Create.cshtml 文件中应用 Label 标签助手*

由于`label`元素是空的，标签助手将使用模型属性名称作为元素的内容，并设置`for`属性，该属性告诉浏览器每个`label`与哪个`input`元素关联。如果您运行示例，请求`/Home/Create`或`/Home/Edit` URL，并检查发送到浏览器的 HTML，您将看到以下输出元素：

```html
<label for="Name">Name</label>
<label for="Country">Country</label>
<label for="Population">Population</label>
```

你可以通过将`Display`特性应用于模型类属性来覆盖用作`label`元素内容的值，如清单 24-14 所示。

```csharp
using System.ComponentModel.DataAnnotations;

namespace Cities.Models {
    public class City {
        [Display(Name = "City")]
        public string Name { get; set; }
        public string Country { get; set; }
        [DisplayFormat(DataFormatString = "{0:F2}", ApplyFormatInEditMode = true)]
        public int? Population { get; set; }
    }
}
```

*清单 24-14. 在 Models 文件夹的 City.cs 文件中更改模型属性的描述*

`Name`参数指定了用于替代属性名的值。如果你运行示例，请求`/Home/Create` URL，并检查发送到浏览器的 HTML，你会看到`label`元素的内容已经改变，如下所示：

```html
<label for="Name">City</label>
```

请注意，`for` 属性的值没有改变，因此浏览器知道 `label` 元素与特定的 `input` 元素相关联，这不受 `Display` 特性的影响。

**提示**

你可以通过自行定义来阻止标签帮助器设置 `label` 元素的内容。当你希望 `label` 元素包含的内容不仅仅是属性名称时，这非常有用，因为内置标签帮助器只能提供属性名称。

## 使用 Select 和 Option 元素

`select` 和 `option` 元素用于向用户提供一组固定的选择，而不是像 `input` 元素那样允许开放式数据输入。`SelectTagHelper` 负责转换 `select` 元素，并支持表 24-8 中描述的特性。

**表 24-8.** `select` 元素的内置标签帮助器特性

| 名称 | 描述 |
| --- | --- |
| `asp-for` | 此特性用于指定 `select` 元素所代表的视图模型属性。 |
| `asp-items` | 此特性用于为 `select` 元素中包含的 `option` 元素指定值来源。 |

`asp-for` 特性会设置 `for` 和 `id` 属性的值，以反映其接收到的模型属性。在清单 24-15 中，我将 `Country` 属性的 `input` 元素替换为一个定义了 `asp-for` 特性的 `select` 元素。

```
@model City

@{  Layout = "_Layout"; }

选择一个国家

英国

美国

法国

中国

添加

取消

清单 24-15.

在 Views/Home 文件夹的 Create.cshtml 文件中使用 select 元素
```

我手动为 `select` 元素填充了 `option` 元素，这些元素提供了一系列国家供用户选择。如果你运行应用程序并请求 `/Home/Create` URL，你会看到发送到浏览器的 HTML 包含以下 `select` 元素：

```
选择一个国家

英国

美国

法国

中国
```

如果你请求 `/Home/Edit` URL 并检查发送到浏览器的 HTML，你会看到视图模型对象的 `Country` 属性值已被用来更改选中的 `option` 元素，如下所示：

```
选择一个国家

英国

美国

法国

中国
```

选择 `option` 元素的任务由 `OptionTagHelper` 类执行，它通过 `TagHelperContext.Items` 集合接收来自 `SelectTagHelper` 的指令。正如我在第 23 章中解释的，这个集合被需要协同工作的标签帮助器使用，在下一节中，当我创建一个自定义标签帮助器以解决内置标签帮助器的局限性时，我将利用 `SelectTagHelper` 添加到 `Items` 集合中的数据。

## 使用数据源填充 `select` 元素

为 `select` 元素显式定义 `option` 元素是一种有用的方法，适用于那些总是具有相同可能值的选择，但当需要提供来自数据模型的选项，或者需要在多个视图中使用相同的选项集且不想手动维护重复内容时，这种方法就无济于事了。

### 从 `enum` 生成 Option 元素

如果你有一组固定的选项要呈现给用户，并且不想在应用程序的视图中重复它们，那么你可以使用 `enum`。我在 `Models` 文件夹中添加了一个名为 `CountryNames.cs` 的类文件，并用它来定义清单 24-16 中所示的 `enum`。

```
namespace Cities.Models {

public enum CountryNames {

英国,

美国,

法国,

中国

}

}

清单 24-16.

Models 文件夹中 CountryNames.cs 文件的内容
```

你不能直接在 `asp-items` 特性中使用 `enum`，因为标签帮助器期望处理的是 `SelectListItem` 对象的序列。但是，有一个方便的辅助方法可以执行所需的转换，如清单 24-17 所示。

```
@model City

@{  Layout = "_Layout"; }

选择一个国家

添加

取消

清单 24-17.

在 Views/Home 文件夹的 Create.cshtml 文件中使用 enum
```

使用枚举时，生成 `option` 元素的最佳方法是为 `asp-items` 特性提供一个 `SelectList` 对象，该对象填充了 `enum` 值的名称。在幕后，`SelectTagHelper` 类从 `IEnumerable<SelectListItem>` 生成 `option` 元素，而 `SelectList` 类实现了这个接口。

如果你运行应用程序并请求 `/Home/Create` 或 `/Home/Edit` URL，你会看到发送到浏览器的 HTML 包含一组与 `enum` 中的值相对应的 `option` 元素，如下所示：

```
选择一个国家

英国

美国

法国

中国
```

请注意，标签帮助器保留了占位符 `option` 元素。你显式定义的任何 `option` 元素都会保留在原位，这意味着你不必将占位符与数据值混合在一起。

### 从模型生成 Option 元素

如果你需要生成 `option` 元素以反映模型中的数据，那么最简单的方法是通过视图包提供生成元素所需的数据，如清单 24-18 所示。

```
using Microsoft.AspNetCore.Mvc;

using Cities.Models;

using System.Linq;

using Microsoft.AspNetCore.Mvc.Rendering;

namespace Cities.Controllers {

public class HomeController : Controller {

private IRepository repository;

public HomeController(IRepository repo) {

repository = repo;

}

public ViewResult Index() => View(repository.Cities);

public ViewResult Edit() {

ViewBag.Countries = new SelectList(repository.Cities

.Select(c => c.Country).Distinct());

return View("Create", repository.Cities.First());

}

public ViewResult Create() {

ViewBag.Countries = new SelectList(repository.Cities

.Select(c => c.Country).Distinct());

return View();

}

[HttpPost]

[ValidateAntiForgeryToken]

public IActionResult Create(City city) {

repository.AddCity(city);

return RedirectToAction("Index");

}

}

}

清单 24-18.

在 Controllers 文件夹的 HomeController.cs 文件中通过视图包提供数据
```

`Edit` 和 `Create` 操作方法将 `ViewBag.Countries` 属性设置为一个 `SelectList` 对象，该对象填充了存储库中 `City.Country` 属性的唯一值。在清单 24-19 中，我使用了 `asp-items` 特性来告诉标签帮助器从这个视图包属性中获取 `option` 元素的数据。

```
@model City

@{  Layout = "_Layout"; }

选择一个国家

添加

取消

清单 24-19.

在 Views/Home 文件夹的 Create.cshtml 文件中使用视图包获取 option 元素
```

### 使用自定义标签助手从模型生成选项元素

如果你运行应用程序并请求 `/Home/Create` 或 `/Home/Edit` URL，你会看到 `option` 元素按如下方式创建：

```
Select a Country
UK
USA
France
```

### 使用自定义标签助手从模型生成选项元素

通过视图包传递 `option` 元素所需数据的问题在于，你必须在每个渲染使用该标签助手的视图的动作方法中记住生成数据。这会导致代码重复（你可以在清单 24-18 中感受到这一点），并且使得正确测试和维护控制器变得更加困难。

更好的方法是创建一个自定义标签助手来补充内置的 `SelectTagHelper` 类。我在 `Infrastructure/TagHelper` 文件夹中添加了一个名为 `SelectOptionTagHelper.cs` 的类文件，并定义了清单 24-20 中所示的类。

```
using System;
using System.Linq;
using System.Reflection;
using System.Threading.Tasks;
using Cities.Models;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using Microsoft.AspNetCore.Razor.TagHelpers;
namespace Cities.Infrastructure.TagHelpers {
[HtmlTargetElement("select", Attributes = "model-for")]
public class SelectOptionTagHelper : TagHelper {
private IRepository repository;
public SelectOptionTagHelper(IRepository repo) {
repository = repo;
}
public ModelExpression ModelFor { get; set; }
public override async Task ProcessAsync(TagHelperContext context,
TagHelperOutput output) {
output.Content.AppendHtml(
(await output.GetChildContentAsync(false)).GetContent());
string selected = ModelFor.Model as string;
PropertyInfo property = typeof(City)
.GetTypeInfo().GetDeclaredProperty(ModelFor.Name);
foreach (string country in repository.Cities
.Select(c => property.GetValue(c)).Distinct()) {
if (selected != null && selected.Equals(country,
StringComparison.OrdinalIgnoreCase)) {
output.Content
.AppendHtml($"{country}");
} else {
output.Content.AppendHtml($"{country}");
}
}
output.Attributes.SetAttribute("Name", ModelFor.Name);
output.Attributes.SetAttribute("Id", ModelFor.Name);
}
}
}
```

## 清单 24-20. `Infrastructure/TagHelper`文件夹中的`SelectOptionTagHelper.cs`文件

这个标签助手操作带有`model-for`属性的`select`元素，并使用依赖注入接收一个仓库对象，该对象可以独立于渲染视图的控制器来访问模型数据。这个标签助手定义了异步的`ProcessAsync`方法，因为它简化了获取和保留`select`元素任何现有内容的过程，这是通过`GetChildContentAsync`方法完成的。

`SelectTagHelper`通过使用其自身类型作为键的`Items`集合中的条目来指示应被选中的`option`元素的名称。标签助手获取选中项的列表，并将其与 LINQ 查询的结果结合使用，为仓库中的每个唯一值生成`option`元素。在清单 24-21 中，我更新了`select`元素，将`asp-items`属性替换为`model-for`属性，并添加了一个`@addTagHelper`表达式，仅为该视图启用自定义标签助手。

```
@model City
@addTagHelper Cities.Infrastructure.TagHelpers.SelectOptionTagHelper, Cities
@{  Layout = "_Layout"; }

Select a Country

Add
Cancel
```

## 清单 24-21. 在`Views/Home`文件夹中的`Create.cshtml`文件中启用自定义标签助手

新的标签助手生成相同的输出，但无需内置助手所需的视图包数据。我喜欢这种方法，因为它使动作方法专注于其特定任务，并保持了应用程序的整体结构。

## 处理文本区域

`textarea`元素用于向用户征求大量文本，通常用于非结构化数据，如备注或观察结果。`TextAreaTagHelper`负责转换`textarea`元素，并支持表 24-9 中描述的单个属性。

### 表 24-9. TextArea 元素的内置标签助手属性

| 名称 | 描述 |
| --- | --- |
| `asp-for` | 此属性用于指定`textarea`元素所代表的视图模型属性。 |

`TextAreaTagHelper`相对简单，为`asp-for`属性提供的值用于设置`textarea`元素的`id`和`name`属性。为了演示这个标签助手，我向`City`模型类添加了一个新属性，如清单 24-22 所示。

```
using System.ComponentModel.DataAnnotations;
namespace Cities.Models {
public class City {
[Display(Name = "City")]
public string Name { get; set; }
public string Country { get; set; }
[DisplayFormat(DataFormatString = "{0:F2}", ApplyFormatInEditMode = true)]
public int? Population { get; set; }
public string Notes { get; set; }
}
}
```

## 清单 24-22. 在`Models`文件夹中的`City.cs`文件中添加属性

在清单 24-23 中，我向`Create.cshtml`视图添加了一个`textarea`元素，使用`asp-for`属性将该元素与`City`类的`Notes`属性关联。

```
@model City
@addTagHelper Cities.Infrastructure.TagHelpers.SelectOptionTagHelper, Cities
@{  Layout = "_Layout"; }

Select a Country

Add
Cancel
```

## 清单 24-23. 在`Views/Home`文件夹中的`Create.cshtml`文件中添加文本区域

如果你运行应用程序并请求`/Home/Create`或`/Home/Edit` URL，你会看到发送到浏览器的 HTML 包含一个如下所示的`textarea`元素：

```
Notes
```

`TextAreaTagHelper`相对简单，但它与本章中描述的其他表单元素标签助手保持了一致性。

## 理解验证表单标签助手

还有另外两个与 HTML 表单相关的标签助手，我在表 24-10 中进行了完整描述，但将在第 27 章中更详细地描述。这些助手用于在用户提供的数据不符合应用程序期望时向用户提供反馈。

### 表 24-10. 验证标签助手类

| 名称 | 描述 |
| --- | --- |
| `ValidationMessage` | 此标签助手用于为单个表单元素提供验证反馈。 |
| `ValidationSummary` | 此标签助手用于为表单中的所有元素提供验证反馈。 |

## 总结

在本章中，我描述了用于转换 HTML 表单元素的内置标签助手。这些标签助手确保表单直接从模型类生成，从而减少了出错的可能性，并为编写 Razor 视图提供了一致的方法。在下一章中，我将描述其余的内置标签助手，它们操作一系列 HTML 元素。