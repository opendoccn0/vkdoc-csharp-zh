# 高级 URL 路由

本章将向你展示路由功能提供的高级特性，包括一系列自定义选项，让你能够完全控制请求的路由方式。这些是大多数项目不需要的高级技术。不过，即使你暂时不需要应用这些技术，我们也建议你阅读本章——你将更深入地了解路由系统的内部工作原理，这有助于诊断即使是简单路由配置中的问题。

## 准备示例项目

我们将继续使用第 23 章中开始的 `Routing` 项目，但需要为本章做一些修改。首先，我们不希望 `RouteTest` 模块拦截我们的请求。在清单 24-1 中，你可以看到我们如何在 `Web.config` 文件中注释掉模块注册元素。

***清单 24-1***. 在 `Web.config` 文件中注释掉模块注册元素

```xml
<?xml version="1.0"?>
<configuration>
  <system.web>
    <compilation debug="true" targetFramework="4.5" />
    <httpRuntime targetFramework="4.5" />
  </system.web>

  <system.webServer>
    <modules>
      <!--<add name="RouteTest" type="Routing.RouteTestModule"/>-->
    </modules>
  </system.webServer>
</configuration>
```

接下来，我们将从路由配置中移除一些条目，以便专注于本章相关的特性。在清单 24-2 中，你可以看到本章开始时简化后的 `/App_Start/RouteConfig.cs` 文件。

***清单 24-2***. 减少 `/App_Start/RouteConfig.cs` 文件中的路由

```csharp
using System.Web.Routing;

namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.MapPageRoute("default", "", "∼/Default.aspx");
        }
    }
}
```

这就是我们需要做的所有修改。在接下来的章节中，我们将深入探讨路由系统的细节。

## 使用高级约束

在第 23 章中，我们展示了如何通过添加可变段并使用约束来限制它们与正则表达式匹配的值，从而改变单个路由的范围。在本节中，我们将展示如何通过内置功能和自定义方式，以更复杂的方法来约束路由。我们还将展示如何将约束应用于整个 URL 路由功能，并最终应用于整个 ASP.NET Framework。

### 按 HTTP 方法限制路由

我们要演示的第一项技术是约束路由，使其仅匹配使用特定 HTTP 方法（例如 `GET` 和 `POST`）发出的请求。当你希望单个 URL 根据请求方式指向不同的 Web Forms 时，这最为有用。为了演示这一点，我们在项目中添加了一对新的 Web Forms。第一个名为 `GetTest.aspx`，其内容见清单 24-3。

***清单 24-3***. `GetTest.aspx` Web Form 的内容

```html
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="GetTest.aspx.cs" Inherits="Routing.GetTest" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    <form action="/methodtest" method="post">
        <p>这是 GetTest.aspx Web Form</p>
        <p>城市：<input name="city" /></p>
        <p><button type="submit">发起 POST 请求</button></p>
    </form>
</body>
</html>
```

该 Web Form 包含一个 HTML `form` 元素。与本书迄今为止展示的大多数示例不同，我们直接设置了 `action` 和 `method` 属性，而不是让 ASP.NET 在生成 HTML 响应时自动处理。点击按钮将向 `/methodtest` URL 发起一个 `POST` 请求。另一个 Web Form 名为 `PostTest.aspx`。该文件的内容见清单 24-4。

***清单 24-4***. `PostTest.aspx` 文件的内容

```html
<%@ Page Language="C#" AutoEventWireup="true"
    CodeBehind="PostTest.aspx.cs" Inherits="Routing.PostTest" %>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
</head>
<body>
    <p>这是 PostTest.aspx Web Form</p>
    <a href="/methodtest">发起 GET 请求</a>
</body>
</html>
```

这个 Web Form 包含一个 `a` 元素，其 `href` 属性指向相同的 `/methodtest` URL，但由于我们使用的是 `a` 元素，请求将使用 `GET` 方法发起。现在我们有了这两个 Web Forms，可以在 `/App_Start/RouteConfig.cs` 文件中创建路由，将这两个表单与同一个 URL 关联起来，如清单 24-5 所示。

***清单 24-5***. 在 `/App_Start/RouteConfig.cs` 文件中创建带有 HTTP 方法约束的路由

```csharp
using System.Web.Routing;

namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.MapPageRoute("default", "", "∼/Default.aspx");
            routes.MapPageRoute("postTest", "methodtest", "∼/PostTest.aspx",
                false, null,
                new RouteValueDictionary {
                    {"httpMethod", new HttpMethodConstraint("POST")}
                });
            routes.MapPageRoute("getTest", "methodtest", "∼/GetTest.aspx",
                false, null, null);
        }
    }
}
```

我们定义的两个路由都指向同一个 `/methodtest` URL。它们的区别在于，第一个路由的约束集合中包含一个 `HttpMethodConstraint` 对象。这会产生一个效果：仅允许该路由匹配针对 `/methodtest` *且*为 `POST` 请求的请求。此类请求将被定向到 `PostTest.aspx` Web Form。该路由不会匹配其他类型的请求，因此下一个没有此类约束的路由将用于将请求路由到 `GetTest.aspx` Web Form。

![image](img/sq.jpg) **提示** 我们仅按 HTTP 方法约束了路由，但你可以通过添加其他约束（包括正则表达式和自定义约束，我们稍后会演示）为相同的 URL 创建大量路由。但请小心——路由系统仍会使用第一个匹配 URL 的路由。如果你创建了太多变体，将很难跟踪实际情况。对于我们的项目，如果同一个 URL 有超过两三个路由，我们会重新审视配置，并寻找更简单的方法来实现相同的效果。

# HTTP方法约束

我们定义 HTTP 方法约束的方式有点奇怪。我们不是向约束 `RouteValueDictionary` 添加正则表达式，而是使用键 `httpMethod` 添加 `HttpMethodConstraint` 对象。当路由系统寻找匹配时，它会找到 `HttpMethodConstraint` 并使用它来评估请求是否应由该路由匹配。（在 Web Forms 应用程序中，将键命名为 `httpMethod` 只是一种约定。只要不与可变段名称冲突，你可以使用任何你喜欢的值。）

结果是，对 `/methodtest` URL 的请求会根据 HTTP 请求的类型被定向到不同的 Web Forms。你可以通过启动应用程序并请求 `/methodtest` URL 来测试这一点。点击按钮将创建一个 `POST` 请求，该请求会被路由到 `PostTest.aspx` Web Form。

点击链接会创建一个 `GET` 请求，将你带回 `GetTest.aspx` Web 窗体。

![image](img/sq.jpg)

`提示`：我们已约束路由使其仅匹配一种 HTTP 方法，但 `HttpMethodConstraint` 的构造函数允许你指定多个要匹配的方法类型，用逗号分隔。

对于新项目，我们不常使用此功能，但在支持正在重新实现为 Web 窗体的旧版应用程序的 URL 方案时，我们发现它非常宝贵。能够使用相同的 URL 但定位不同的 Web 窗体，使我们能够绕过一些多年来失控的糟糕 URL 方案。

### 创建自定义路由约束

如果正则表达式和 HTTP 方法无法满足你的需求，你可以创建自定义路由约束。自定义约束实现 `System.Web.Routing` 命名空间中的 `IRouteConstraint` 接口，并定义 `Match` 方法。为了演示自定义路由约束，我们创建了一个名为 `FormDataConstraint.cs` 的类文件，其内容见清单 24-6。

***清单 24-6***。`FormDataConstraint.cs` 文件的内容

```csharp
using System.Web;
using System.Web.Routing;

namespace Routing {
    public class FormDataConstraint : IRouteConstraint {
        private string targetValue;

        public FormDataConstraint(string value) {
            targetValue = value;
        }

        public bool Match(HttpContextBase context,
                Route route, string parameterName,
                RouteValueDictionary values, RouteDirection direction) {

            string actualValue = context.Request.Form[parameterName];
            return actualValue != null && actualValue == targetValue;
        }
    }
}
```

当路由系统寻找匹配项时，会调用 `Match` 方法，如果路由满足该类表示的约束则返回 `true`，否则返回 `false`。`Match` 方法有五个参数，用于提供关于正在处理的请求的信息，如表 24-1 所述。

#### 理解基类和包装类

一些用于扩展和自定义路由系统的方法使用的对象名称中包含 `Base`。例如，`IRouteConstraint` 接口定义的 `Match` 方法接收一个 `HttpContextBase` 对象。

这些是允许你创建自己实现的抽象类。它们已被改造到 ASP.NET 框架中，以支持 MVC 框架及其单元测试理念。在处理像路由这样的新底层功能时，你最常见到它们的使用。

除了 `Base` 类，`System.Web` 命名空间还定义了 `Wrapper` 类，例如 `HttpContextWrapper`。这些是 `Base` 实现，其功能派生自上下文对象，如 `HttpContext`。因此，如果你尝试调用需要 `HttpContextBase` 对象的方法，可以像这样创建一个：

`HttpContextBase mybase = new HttpContextWrapper(myHttpContext);`

在定义新功能的命名空间内没有包装类。例如，`Route` 类派生自 `RouteBase`。这是一种更自然的方法，但在较旧的命名空间中需要包装类以保持与旧版 ASP.NET 应用程序的兼容性。

**表 24-1**。传递给 `IRouteConstraint.Match` 方法的参数

| 名称 | 描述 |
| --- | --- |
| `context` | 一个 `HttpContext` 对象，通过它可以访问上下文对象，最常见的是 `HttpRequest` 对象 |
| `route` | 一个 `Route` 对象，表示正在评估的路由 |
| `parameterName` | 一个 `string`，表示 `IRouteConstraint` 实现对象与路由关联的名称 |
| `values` | 一个 `RouteValueDictionary`，包含路由定义的变量段的值 |
| `direction` | 来自 `RouteDirection` 枚举的值，指示路由是作为传入请求的匹配项（`RouteDirection.IncomingRequest`）还是传出 URL 的生成（`RouteDirection.UrlGeneration`）进行评估 |

我们的 `FormDataConstraint` 类实现了 `IRouteConstraint` 接口。它使用 `Match` 方法查找与约束关联路由的名称相对应的表单数据值。我们正在寻找的值作为构造函数参数传递。当你看到我们如何将类的实例应用于路由时，这会更有意义，如清单 24-7 所示。

***清单 24-7***。在 `/App_Start/RouteConfig.cs` 文件中应用 `FormDataConstraint` 类

```csharp
using System.Web.Routing;

namespace Routing {

    public class RouteConfig {

        public static void RegisterRoutes(RouteCollection routes) {

            routes.MapPageRoute("default", "", "∼/Default.aspx");
            routes.MapPageRoute("postTest", "methodtest", "∼/PostTest.aspx",
             false, null,
             new RouteValueDictionary {
                    {"httpMethod", new HttpMethodConstraint("POST")},
                    {"city", new FormDataConstraint("London")}
                });
            routes.MapPageRoute("getTest", "methodtest", "∼/GetTest.aspx",
                false, null, null);
        }
    }
}
```

我们的添加项约束了路由，使其仅匹配包含名为 `city` 且值为 `London` 的表单值的请求。你可以通过启动应用程序、请求 `/methodtest` URL 并提交不同值的表单来测试这一点。当值为 `London` 时，约束路由匹配，你会看到由 `PostTest.aspx` Web 窗体生成的响应。即使请求类型满足了 `HttpMethodConstraint` 对象，路由也不会匹配其他值。（这是因为在路由匹配之前，*所有*约束都必须满足。）

创建自定义约束的能力比初看起来更强大和有用。这是我们在创建支持旧版 URL 方案的路由配置时最常使用的路由自定义功能，它使我们能够调整路由配置以达到理想效果。

### 路由文件请求

默认情况下，路由系统会忽略针对项目中文件的请求。这是一个合理的默认配置，因为它防止路由系统覆盖或绕过你创建的任何自定义处理程序或模块。（详情请参见侧边栏。）

#### 为什么路由会影响模块和处理程序？

路由系统定义了一个模块，用于检查 ASP.NET 框架接收的请求。如果请求匹配路由，该模块会使用 `HttpContext.RemapHandler` 方法抢占默认处理程序选择过程，并将其替换为感知路由系统的处理程序。（我们将在本章后面的“使用路由处理程序”部分解释其工作原理，并展示如何自定义该过程。）

对`RemapHandler`方法的调用是在触发`PostResolveRequestCache`事件时执行的。正如我们在第 17 章中解释的，这是请求生命周期中可以通过这种方式指定处理程序的最后一点。

这意味着任何先前的处理程序选择都将被路由系统忽略，这可能会影响请求的处理方式。理解针对项目中文件的请求路由效果非常重要。你可以使用路由处理程序将自定义处理程序功能集成到路由系统中（请参阅“创建自定义路由处理程序”一节），但还需要确保模块行为适用于那些不匹配路由且路由系统不会替换处理程序的请求。在本章的“阻止对请求的路由”一节中，我们将展示如何阻止路由系统抢占特定 URL 的选择过程。

默认策略的问题在于，它阻止我们对传统 ASP.NET 虚拟路径（如`/Default.aspx`）进行请求路由。这在项目初期很少成为问题，但一旦进入维护周期，你通常需要将针对旧 Web Form 的请求路由到新的 Web Form。如果旧 Web Form 已被完全移除，则不会出现问题，因为项目中不存在路由系统可检测到的文件。但默认配置会阻止路由系统在 Web Form 仍属于项目一部分且你仅需路由部分请求时被使用。

幸运的是，我们可以扩展路由系统的覆盖范围，使其包含针对项目文件的请求。你可以在清单 24-8 中看到具体实现方法。

***清单 24-8***. 在`/App_Start/RoutingConfig.cs`文件中启用对项目文件的路由

```
using System.Web.Routing;

namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.RouteExistingFiles = true;
            routes.MapPageRoute("oldToNew", "Loop.aspx", "∼/Default.aspx",
                false, null, new RouteValueDictionary {
                    {"httpMethod", new HttpMethodConstraint("GET")}
                });
            routes.MapPageRoute("default", "", "∼/Default.aspx");
            // ...other routes omitted for brevity...
        }
    }
}
```

`RouteCollection`类定义了`RouteExistingFiles`属性，该属性控制路由系统是否处理针对文件的请求。默认值为`false`，但在清单中我们将其设置为`true`。这对于我们在清单中定义的路由是必需的，该路由将对`Loop.aspx` Web Form 的`GET`请求定向到`Default.aspx`。

如果我们没有将`RouteExistingFiles`属性设置为`true`，那么路由系统会发现`Loop.aspx`文件存在并停止路由请求，从而有效地禁用我们定义的路由。

## 禁用单个路由的文件请求

启用对现有文件的路由会创建可能过度匹配的路由——尽管这种情况仅在非常特定和狭窄的场景下发生。示例项目包含一个名为`Store`的文件夹，其中包含`Cart.aspx` Web Form。

假设`Store`文件夹曾经包含多个 Web Form 文件，但除了`Cart.aspx`之外的所有文件都已被移除，并替换为`Default.aspx` Web Form 中的功能。在这种情况下，我们将创建一个如清单 24-9 所示的路由。

***清单 24-9***. 在`/App_Start/RouteConfig.cs`文件中定义一个路由

```
using System.Web.Routing;

namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.RouteExistingFiles = true;
            routes.MapPageRoute("oldToNew", "Loop.aspx", "∼/Default.aspx",
                false, null, new RouteValueDictionary {
                    {"httpMethod", new HttpMethodConstraint("GET")}
                });
            routes.MapPageRoute("store", "store/{target}", "∼/Default.aspx");
            routes.MapPageRoute("default", "", "∼/Default.aspx");
            // ...other routes omitted for brevity...
        }
    }
}
```

这带来的问题是，对`/Store/Cart.aspx`的请求将不再到达 Web Form。通过启用`RouteExistingFiles`属性，我们导致所有针对`Store`文件夹的请求都被定向到`Default.aspx`。要解决此问题，我们需要为单个路由禁用文件路由，如清单 24-10 所示。

***清单 24-10***. 在`/App_Start/RouteConfig.cs`文件中禁用单个路由的文件路由

```
using System.Web.Routing;

namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.RouteExistingFiles = true;
            routes.MapPageRoute("oldToNew", "Loop.aspx", "∼/Default.aspx",
                false, null, new RouteValueDictionary {
                    {"httpMethod", new HttpMethodConstraint("GET")}
                });
            Route wr = new Route("store/{target}",
                new PageRouteHandler("∼/Default.aspx"));
            wr.RouteExistingFiles = false;
            routes.Add("store", wr);
            routes.MapPageRoute("default", "", "∼/Default.aspx");
            // ...other routes omitted for brevity...
        }
    }
}
```

我们一直使用的`MapPageRoute`方法是一个便捷方法。要获得所需效果，我们必须直接使用`Add`方法和路由系统提供的路由对象。

第一步是创建一个新的`Route`对象，其构造函数接受我们想要支持的虚拟路径和一个`IRouteHandler`接口的实现。我们将在本章后面详细描述此接口，但现在我们创建了`MapPageRoute`方法使用的同一实现类的实例——`PageRouteHandler`类，其构造函数接受我们要处理路由请求的 Web Form 路径（本例中为`Default.aspx`）。

`Route`对象是从`RouteBase`派生的内置类，我们在第 24 章中描述并使用了它，它负责强制执行约束和我们演示的其他功能。它还定义了`RouteExistingFiles`属性，该属性允许仅为该路由禁用文件路由。在清单中，创建`Route`对象后，我们通过将`RouteExistingFiles`属性设置为`false`来禁用文件路由。

最后一步是使用路由系统注册`Route`对象，我们通过调用`RouteCollection.Add`方法来实现。`Add`方法的参数是我们希望路由已知的名称（用于生成传出 URL 时）和`Route`对象。效果是启用了文件路由，但由我们在清单中定义的路由匹配的请求除外。这允许对`/Store/Cart.aspx`的请求由 Web Form 处理，而其他以`/store`开头的请求则被路由到`Default.aspx`。

![image](img/sq.jpg) **注意**：当`RouteCollection.RouteExistingFiles`属性设置为`true`时，你可以使用`Route.RouteExistingFiles`属性为单个路由禁用文件路由。相反配置无效，换句话说，当`RouteCollection.RouteExistingFiles`属性设置为`false`时，为单个路由启用文件路由无效。

### 使用路由处理程序

当我们直接使用`RouteCollection.Add`方法创建路由时，需要提供`IRouteHandler`接口的实现，该实现将用于处理请求。

当路由匹配到请求时，会使用`IRouteHandler`实现，其职责是提供一个`IHttpHandler`实现对象，该对象可以为该请求生成响应。（我们在第 15 章中详细介绍了`IHttpHandler`接口。）ASP.NET 框架包含两个内置的`IRouteHandler`实现。最常用的是`PageRouteHandler`，这是我们在上一个示例中使用的类。它返回一个从路由目标 Web Form 生成的类的实例。在本节中，我们将向您展示如何使用另一个内置实现，并演示一个简单的自定义处理程序。

### 阻止对请求的路由

另一个内置的`IRouteHandler`实现是`StopRoutingHandler`类，您可以使用它来阻止对某些请求进行路由。您可以在清单 24-11 中看到我们是如何做到这一点的。

***清单 24-11***. 在`/App_Start/RouteConfig.cs`文件中阻止对某些请求进行路由

```csharp
using System.Web.Routing;

namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.RouteExistingFiles = true;
            routes.Add("stop", new Route("methodtest", new StopRoutingHandler()));

            routes.MapPageRoute("default", "", "∼/Default.aspx");
            // ...other routes omitted for brevity...
        }
    }
}
```

我们为`methodtest` URL 添加了一个新路由，并指定该请求由`StopRoutingHandler`类处理。路由按指定的顺序进行评估，当请求匹配到由`StopRoutingHandler`类处理的路由时，路由评估过程将终止。我们新路由的效果是阻止路由系统处理任何针对`/methodtest` URL 的请求。

`RouteCollection`类提供了一个名为`Ignore`的便捷方法，该方法封装了`Route`和`StopRoutingHandler`对象的创建。我们使用此方法来简化代码，如清单 24-12 所示。

***清单 24-12***. 在`/App_Start/RouteConfig.cs`文件中使用`Ignore`方法

```csharp
using System.Web.Routing;

namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.RouteExistingFiles = true;
            routes.Ignore("methodtest");
            // ...other routes omitted for brevity...
        }
    }
}
```

`StopRoutingHandler`类阻止路由系统处理该请求，但这并不意味着 ASP.NET 的其他部分不会处理它。当路由模块将请求匹配到由`StopRoutingHandler`对象处理的路由时，不会调用`HttpContext.RemapHandler`方法来抢占处理程序选择过程。这仅意味着由另一个模块执行的抢占将生效，或者，如果没有抢占，则执行默认的处理程序选择过程。（您可以在第 13 章和第 17 章中了解更多关于处理程序抢占和选择的信息。）

我们使用此技术来补偿`RouteExistingFiles`属性的影响，因为它允许我们指定 URL，通过这些 URL 可以选择和使用默认处理程序（或由我们的模块提供的处理程序）。

![image](img/sq.jpg) **提示** 我们经常使用`Ignore`方法进行调试。它允许我们关闭路由，而无需编辑或注释掉单个路由。它与我们在第 23 章中介绍的诊断模块配合得很好。

### 避免常见陷阱

`Ignore`方法（以及隐含的`StopRoutingHandler`类）是路由系统引起很多混淆的原因。

我们经常看到项目在路由配置中包含如下语句，这些语句旨在阻止针对 ASPX 文件的请求工作：

```csharp
...
routes.RouteExistingFiles = true;
routes.Ignore("{path}.aspx/{*info}");
...
```

这些语句阻止路由系统处理直接针对 ASPX 文件的请求——但这并不会阻止默认的 ASP.NET 处理程序。路由系统将忽略该请求，但这意味着将应用正常的处理程序选择过程，该过程仍会定位到 Web Form。我们将在本章后面的“综合应用”部分向您展示如何正确阻止 ASPX 请求。

### 选择性过滤请求

`StopRoutingHandler`方法的一个更细致的用法是将其用作过滤器，以阻止请求穿透并匹配后续路由，这有助于简化复杂路由集合的表达方式。我们将分小步骤介绍这个过程，因为它会引起很多混淆，即使对于熟悉 ASP.NET 的程序员也是如此。

首先，考虑清单 24-13 中所示的路由配置。我们专注于`/methodtest` URL，并已从前面的部分中移除了对`Ignore`方法的调用以及其他路由。

***清单 24-13***. 在`/App_Start/RouteConfig.cs`文件中的路由配置

```csharp
using System.Web.Routing;

namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.RouteExistingFiles = true;

            routes.MapPageRoute("default", "", "∼/Default.aspx");
            routes.MapPageRoute("postTest", "methodtest", "∼/PostTest.aspx",
                false, null,
                new RouteValueDictionary {
                    {"httpMethod", new HttpMethodConstraint("POST")},
                    {"city", new FormDataConstraint("London")}
                });
            routes.MapPageRoute("getTest", "methodtest", "∼/GetTest.aspx",
                false, null, null);
        }
    }
}
```

当我们在本章开头最初添加对`/methodtest` URL 的支持时，我们使用了一个`HttpMethodConstraint`对象来将请求拆分为使用`POST`方法发出的请求（这些请求转到`PostTest.aspx` Web Form）和其他所有请求（发送到`GetTest.aspx`）。后来，我们添加了一个自定义约束，该约束仅当请求还包含一个名为`city`且值为`London`的表单值时，才将`POST`请求定向到`PostTest.aspx`。

在添加第二个约束时，我们重现了一个常见情况——路由配置中出现了一个不希望的漏洞。我们的`GetTest.aspx` Web Form 将开始接收没有正确表单值的`POST`请求。如果在`GetTest.aspx`代码中对请求类型做出了假设，这将是一个问题。为了阻止`GetTest.aspx`接收`POST`请求，我们需要添加一个新的约束，您可以在清单 24-14 中看到。

## 清单 24-14. 通过添加额外约束来填补路由`/App_Start/RouteConfig.cs`文件中的漏洞

```csharp
using System.Web.Routing;

namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.RouteExistingFiles = true;

            routes.MapPageRoute("default", "", "∼/Default.aspx");
            routes.MapPageRoute("postTest", "methodtest", "∼/PostTest.aspx",
                false, null,
                new RouteValueDictionary {
                    {"httpMethod", new HttpMethodConstraint("POST")},
                    {"city", new FormDataConstraint("London")}
                });
            routes.MapPageRoute("getTest", "methodtest", "∼/GetTest.aspx",
                false, null,
                new RouteValueDictionary {
                    {"httpMethod", new HttpMethodConstraint("GET")}
                });
        }
    }
}
```

```aspx
routes.MapPageRoute("getTest", "methodtest", "∼/GetTest.aspx",
    false, null,
    new RouteValueDictionary {
        {"httpMethod", new HttpMethodConstraint("GET", "PUT", "DELETE",
            "HEAD", "OPTIONS", "PATCH", "CONNECT")}
    });
```

我们添加了一个新的 `HttpMethodConstraint` 对象，用于阻止第二条路由匹配 `POST` 请求。可以看到，为此我们不得不列出除 `POST` 之外的所有 HTTP 方法——这正是问题的核心。用这种方式填补路由配置中的漏洞既冗长又容易出错。风险在于，我们可能会遗漏某个我们确实希望 `GetTest.aspx` Web 窗体处理的请求类型——随着时间推移，通过添加新功能，路由配置会变得越来越复杂，这个问题也会愈发突出。我们可以通过应用 `StopRoutingHandler` 来简化处理 `/methodtest` URL 的方式，如清单 24-15 所示。

## 清单 24-15. 简化 `/App_Start/RouteConfig.cs` 文件中的路由配置

```csharp
using System.Web.Routing;

namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.RouteExistingFiles = true;

            routes.MapPageRoute("default", "", "∼/Default.aspx");

            routes.MapPageRoute("postTest", "methodtest", "∼/PostTest.aspx",
                false, null,
                new RouteValueDictionary {
                    {"httpMethod", new HttpMethodConstraint("POST")},
                    {"city", new FormDataConstraint("London")}
                });

            routes.Add("stop", new Route("methodtest", null,
                new RouteValueDictionary {
                    {"httpMethod", new HttpMethodConstraint("POST")}
                }, new StopRoutingHandler()));

            routes.MapPageRoute("getTest", "methodtest", "∼/GetTest.aspx",
                false, null, null);
        }
    }
}
```

我们使用了 `Route` 构造函数，该构造函数允许我们为变量段提供默认值（此处设为 `null`）以及一组约束（其中包含一个将匹配 `POST` 请求的 `HttpMethodConstraint` 对象）。这个新路由阻止了 `POST` 请求继续向下匹配到下一个路由，从而避免其指向 `GetTest.aspx` Web 窗体。最后一步是使用 `Ignore` 方法重写这段代码，该方法有一个接受一组约束的重载版本，如清单 24-16 所示。

## 清单 24-16. 在 `/App_Start/RouteConfig.cs` 文件中使用带约束的 `Ignore` 方法

```csharp
using System.Web.Routing;

namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.RouteExistingFiles = true;

            routes.MapPageRoute("default", "", "∼/Default.aspx");

            routes.MapPageRoute("postTest", "methodtest", "∼/PostTest.aspx",
                false, null,
                new RouteValueDictionary {
                    {"httpMethod", new HttpMethodConstraint("POST")},
                    {"city", new FormDataConstraint("London")}
                });

            routes.Ignore("methodtest",
                new { httpMethod = new HttpMethodConstraint("POST") });

            routes.MapPageRoute("getTest", "methodtest", "∼/GetTest.aspx",
                false, null, null);
        }
    }
}
```

请注意，我们使用动态对象而非 `RouteValueDictionary` 来表达约束。这是 MVC 框架中指定大多数配置选项的方式，出于某种原因，微软在这里也沿用了这种方式。键以属性的形式表示，值则通过等号赋值。

这样做的结果是，我们对 `Ignore` 方法的调用阻止了那些不匹配 `postTest` 路由的 `POST` 请求继续向下匹配到 `getTest` 路由。

### 创建自定义路由处理程序

内置的 `IRouteHandler` 实现相当有限，我们经常需要创建自定义实现来扩展路由系统的功能。在本节中，我们将向您展示一个简单的路由处理程序，它可以将请求重定向到外部 URL——这是默认处理程序无法实现的。我们创建了一个名为 `RedirectionRouteHandler.cs` 的类文件，并用它来创建清单 24-17 所示的路由处理程序。

## 清单 24-17. `RedirectionRouteHandler.cs` 文件的内容

# 自定义路由处理程序

```csharp
using System.Web;
using System.Web.Routing;

namespace Routing {
    public class RedirectionRouteHandler : IRouteHandler {
        public IHttpHandler GetHttpHandler(RequestContext requestContext) {
            return new RedirectionHandler {
                TargetURL = requestContext.RouteData.DataTokens["target"].ToString()
            };
        }
    }

    public class RedirectionHandler : IHttpHandler {
        public string TargetURL { get; set; }
        public void ProcessRequest(HttpContext context) {
            context.Response.Redirect(TargetURL);
        }
        public bool IsReusable { get { return false; }}
    }
}
```

`IRouteHandler` 接口定义了一个名为 `GetHttpHandler` 的方法。该方法负责返回用于生成请求响应的 `IHttpHandler` 实现，并接收一个 `RequestContext` 对象作为参数。`RequestContext` 类是对请求上下文信息（以及匹配该请求的路由）的封装，并定义了表 24-2 中描述的属性。

**表 24-2.** `RequestContext` 对象描述的属性

| 名称 | 描述 |
| --- | --- |
| `HttpContext` | 返回一个 `HttpContext` 对象，用于获取请求的详细信息以及应用程序的状态。（有关 `HttpContext` 类的概述，请参见第 13 章。） |
| `RouteData` | 返回一个 `RouteData` 对象，该对象描述了匹配请求的路由，并且路由处理程序与该路由相关联。（有关 `RouteData` 类的概述，请参见第 23 章。） |

我们的自定义路由处理程序通过返回 `RedirectionHandler` 类的实例来实现 `GetHttpHandler` 方法，该类在同一文件中定义，并将客户端重定向到作为构造函数参数传入的 URL。

我们从 `RouteData.DataTokens` 属性获取目标 URL，该属性返回一个 `RouteValueDictionary` 对象，其中包含配置路由时指定的键/值对。`DataTokens` 集合使得自定义路由处理程序的配置变得简单。您可以在清单 24-18 中看到我们如何使用它们，该清单展示了我们添加到 `/App_Start/RouteConfig.cs` 文件中的一个新路由。

**清单 24-18.** 向 `/App_Start/RouteConfig.cs` 文件添加带有自定义处理程序的路由

```csharp
using System.Web.Routing;

namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.RouteExistingFiles = true;

            routes.MapPageRoute("default", "", "∼/Default.aspx");

            routes.Add("apress", new Route("apress", null, null,
                new RouteValueDictionary { { "target", "http://apress.com " } },
                new RedirectionRouteHandler()));

            // ...为简洁起见，省略了其他路由...
```

我们定义了一个名为 `apress` 的新路由，它使用了 `RedirectionRouteHandler` 类，并通过 `DataTokens` 集合指定了 URL。（`MapPageRoute` 便捷方法没有提供设置数据令牌和自定义处理器的选项，因此我们必须直接使用 `Add` 方法。）您可以通过启动应用程序并请求 `/apress` URL 来测试此处理器。您的浏览器将被重定向到 `apress.com` 网站。

![image](img/sq.jpg)

**提示** 在本章后面的“综合应用”部分，我们将向您展示其他自定义路由处理器的实现。

## 创建自定义的 `RouteBase` 实现

我们在本章及第 23 章中描述的一些关键行为，是在我们用于定义路由配置的 `Route` 类中实现的。这些特性包括可变段、默认值和约束，它们使我们能够创建丰富且复杂的 URL 方案。

`Route` 类派生自 `RouteBase`。我们可以从 `RouteBase` 派生自己的类，以实现完全不同的路由方法。在本节中，我们将向您展示如何创建一个自定义的 `RouteBase` 子类，该子类颠倒了默认 `Route` 类的行为。`Route` 类能够将一系列 URL 映射到单个 Web 窗体，但我们的实现将反其道而行之，将单个 URL 映射到多个 Web 窗体，具体选择取决于发起请求的浏览器。

![image](img/sq.jpg)

**注意** 我们费尽心思才想出一个演示自定义 `RouteBase` 实现的例子，因为我们一直觉得 `Route` 类的特性即使对于复杂项目也足够使用，并且我们倾向于为非标准需求创建自定义路由处理器。因此，这是一个“了解即可”的部分，如果您确实遇到了可以用不同方式处理的边界情况，您就会知道可以通过自定义 `RouteBase` 实现来解决它。如果您确实找到了这样做的充分理由，请通过 Apress 联系我们——我们很乐意了解它，以便在未来的版本中添加一个真实世界的例子。

要创建自定义的 `RouteBase` 实现，我们必须重写两个方法：`GetRouteData`（用于匹配传入请求）和 `VirtualPathData`（用于生成传出 URL）。我们在示例项目中添加了一个名为 `BrowserRoute.cs` 的类文件，并用它来创建我们的 `RouteBase` 实现，如清单 24-19 所示。

**清单 24-19.** `BrowserRoute.cs` 文件的内容

```markdown
# 自定义路由实现与高级配置

## 代码示例

```csharp
using System.Collections.Generic;
using System.Web;
using System.Web.Routing;

namespace Routing {
    public enum Browser {
        IE10, CHROME, OTHER
    }

    public class BrowserRoute : RouteBase {
        private string targetPath;
        private IDictionary<Browser, string> targetPages;

        public BrowserRoute(string path, IDictionary<Browser, string> dict) {
            targetPath = path.ToLower();
            targetPages = dict;
        }

        public override RouteData GetRouteData(HttpContextBase httpContext) {
            Browser browser;
            if (httpContext.Request.CurrentExecutionFilePath.ToLower()
                    == "/" + targetPath && targetPages.ContainsKey(browser =
                        IdentifyBrowser(httpContext.Request))) {
                    return new RouteData {
                        Route = this,
                        RouteHandler = new PageRouteHandler(targetPages[browser])
                    };
            } else {
                return null;
            }
        }

        private Browser IdentifyBrowser(HttpRequestBase request) {
            string uaString = request.Headers["user-agent"] ?? "";
            if (uaString.IndexOf("MSIE 10") != -1) {
                return Browser.IE10;
            } else if (uaString.IndexOf("Chrome") != -1) {
                return Browser.CHROME;
            } else {
                return Browser.OTHER;
            }
        }

        public override VirtualPathData GetVirtualPath(RequestContext requestContext,
                RouteValueDictionary values) {
            return new VirtualPathData(this, targetPath);
        }
    }
}
```

在解释这段代码如何工作之前，先看看我们如何在`/App_Start/RouteConfig.cs`文件中配置路由会有所帮助，如清单 24-20 所示。

**清单 24-20**. 在`/App_Start/RouteConfig.cs`文件中应用`BrowserRoute`

```csharp
using System.Web.Routing;
using System.Collections.Generic;

namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.RouteExistingFiles = true;

            routes.MapPageRoute("default", "", "∼/Default.aspx");

            routes.Add("browser", new BrowserRoute("browser",
                new Dictionary<Browser, string> {
                    { Browser.IE10, "∼/Calc.aspx"},
                    { Browser.CHROME, "∼/Loop.aspx"},
                    { Browser.OTHER, "∼/Default.aspx"}
                }));
            // ...other routes omitted for brevity...
        }
    }
}
```

`BrowserRoute`对象的构造函数参数是路由适用的 URL（在本例中是`/browser`，表示时不带前导的`/`字符）以及一个集合，该集合将`Browser`枚举（我们在`BrowserRoute.cs`文件中定义的）定义的值映射到 Web 窗体路径。

当收到请求时，会依次评估每个路由，并调用`GetRouteData`方法。我们通过检查请求的 URL 是否是我们配置要使用的 URL，以及我们是否有针对该浏览器类型的映射来做出响应。我们从传递给`GetRouteData`方法的`HttpContextBase`对象中获取所需的请求信息。

如果 URL 匹配并且我们有要定位的 Web 窗体，则返回一个`RouteData`对象，这告诉 ASP.NET 我们的路由匹配了该请求，并阻止进一步评估其他路由。`RouteData`对象的构造函数需要匹配请求的`RouteBase`对象以及将生成`IHttpHandler`（用于生成响应）的`IRouteHandler`实现。我们使用了标准的`PageRouteHandler`，并通过`Dictionary`构造函数参数接收到的数据对其进行配置。

如果我们无法匹配请求（要么因为 URL 不是我们要找的，要么因为我们没有浏览器映射），则返回`null`。`GetRouteData`方法返回`null`值告诉 ASP.NET 此路由不匹配该请求，并且路由评估应继续。`GetVirtualPath`方法用于生成传出 URL。对于我们的自定义类，这仅仅是我们正在寻找的 URL，因为我们不支持可变段和默认值。

您可以通过启动应用程序并使用不同的浏览器请求`/browser` URL 来测试我们的自定义`RouteBase`实现。来自 IE10 的请求将被路由到`Calc.aspx`，来自 Chrome 的请求将被路由到`Loop.aspx`，如图 24-1 所示。来自所有其他浏览器的请求将被路由到`Default.aspx`。

![9781430242543_Fig24-01.jpg](img/9781430242543_Fig24-01.jpg)

图 24-1. 使用自定义`RouteBase`实现按浏览器路由到 Web 窗体

## 综合应用

现在我们已经向您展示了控制或自定义路由系统的不同方法，接下来我们将向您展示一些实现特定效果的技术。

这些无疑是大多数项目不需要的专业任务——但当我们在第 23 章中展示的基本技术无法精确满足你的需求时，它们都变得非常宝贵。

## 禁用 ASPX 请求

我们将演示的第一项技术是禁用直接使用 ASPX 文件扩展名（如`/Default.aspx`或`/Store/Cart.aspx`）针对 Web Forms 的请求。禁用 ASPX 请求的好处在于，它完全切断了应用程序支持的 URL 与项目文件之间的链接。这让你能够完全自由地重命名或移除 Web Forms，并通过调整路由配置来保留支持的 URL。

### ASPX 文件名如何变得公开

你可能想知道 ASPX URL 最初是如何被发现的。毕竟，除了使用`Default.aspx`的约定之外，没有其他方法可以知道 Web Forms 的名称。

问题通常由有权访问你源代码仓库的程序员引起。任何有 ASP.NET 经验的程序员都知道可以直接定位 ASPX 文件，但相对较少的人能很好地掌握路由系统，因为它太新了。
```

我们曾参与过一些项目团队，其中其他服务在未经我们知晓的情况下直接依赖于我们的 ASPX 文件。这后来导致当我们移除或重命名 Web Form 时，其他服务发生中断。当你的更新导致另一个服务崩溃时，再争论为时已晚，你将不得不添加一条路由来恢复 ASPX URL，即使其他团队本应更清楚。

如果你在项目一开始就禁用 ASPX URL，就可以防止这类问题，从而从一开始就避免依赖关系的产生。

我们需要创建一个自定义的 `IRouteHandler`，它将返回一个 `IHttpHandler`，进而为响应生成一个 `404` 状态码。实现这两个处理程序接口很简单。我们可以将它们合并到一个类中，如清单 24-21 所示，其中展示了我们添加到项目中的 `StopASPXRouteHandler.cs` 文件的内容。

**清单 24-21**. `StopASPXRouteHandler.cs` 文件的内容

```csharp
using System.Web;
using System.Web.Routing;

namespace Routing {
    public class StopASPXRouteHandler : IRouteHandler, IHttpHandler {

        public IHttpHandler GetHttpHandler(RequestContext requestContext) {
            return this;
        }

        public void ProcessRequest(HttpContext context) {
            context.Response.StatusCode = 404;
            context.ApplicationInstance.CompleteRequest();
        }

        public bool IsReusable {
            get { return false; }
        }
    }

    public static class StopASPXRoutingHelper {

        public static void StopASPXRequests(this RouteCollection routes) {
            routes.RouteExistingFiles = true;
            routes.Add("noaspx", new Route("{*path}", null,
                new RouteValueDictionary { { "path", @"?i:^.*\.aspx.*$" } },
                new StopASPXRouteHandler()));
        }
    }
}
```

该类通过返回当前实例作为 `IHttpHandler` 来响应 `GetHttpHandler` 调用。它通过将响应状态码设置为 `404` 并调用 `HttpApplication.CompleteRequest` 方法来终止请求处理，从而响应 `ProcessRequest` 方法。

这个 `StopASPXRouteHandler` 只有在 `RouteExistingFiles` 属性设置为 `true` 时才能禁用 ASPX 请求，并且需要一个复杂的正则表达式约束来匹配 ASPX 请求。出于这些原因，我们在同一个文件中定义了静态的 `StopASPXRoutingHelper` 类，并创建了 `StopASPXRequests` 扩展方法。（我们在第 3 章中解释了扩展方法的工作原理。）这使我们能够通过一个简单步骤应用路由处理程序，如清单 24-22 所示。

**清单 24-22**. 在 `/App_Start/RouteConfig.cs` 文件中应用 `StopASPXRouteHandler`

```csharp
using System.Web.Routing;
using System.Collections.Generic;

namespace Routing {

    public class RouteConfig {

        public static void RegisterRoutes(RouteCollection routes) {
            routes.RouteExistingFiles = true;

            routes.StopASPXRequests();

            routes.MapPageRoute("default", "", "∼/Default.aspx");
            // ...other routes omitted for brevity...
        }
    }
}
```

通过这一添加，我们的应用程序将对直接定位 Web Form 文件的请求响应 `404` 状态码，表示无法找到目标。

![image](img/sq.jpg) **提示** 你不能将本路由处理程序与我们在第 23 章中构建的诊断工具一起使用，因为它会覆盖 `404` 状态码，从而抵消效果。

## 路由到其他文件类型

内置的 `IRouteHandler` 实现 `PageRouteHandler` 只会将请求路由到 Web Forms。如果你希望将其他 `IHttpHandler` 实现无缝集成到路由 URL 方案中，这可能是个问题。我们可以通过创建一个自定义的 `IRouteHandler` 实现来解决这个问题，该实现将定位其他处理程序。（有关 `IHttpHandler` 接口以及如何使用它创建自己的处理程序的详细信息，请参见第 15 章。）

为了测试这一点，我们在示例项目中添加了两个处理程序。第一个是一个名为 `GenHandler.ashx` 的泛型处理程序，你可以在清单 24-23 中看到其代码隐藏文件。

**清单 24-23**. `GenHandler.ashx.cs` 文件的内容

```csharp
using System.Web;

namespace Routing {
    public class GenHandler : IHttpHandler {

        public void ProcessRequest(HttpContext context) {
            context.Response.ContentType = "text/plain";
            context.Response.Write("This is the Generic Handler");
        }

        public bool IsReusable {
            get {
                return false;
            }
        }
    }
}
```

我们的第二个添加是一个自定义处理程序，我们通过添加一个名为 `CustomHandler.cs` 的类文件来创建它，其内容如清单 24-24 所示。

**清单 24-24**. `CustomHandler.cs` 文件的内容

# ASP.NET 路由中的自定义处理程序与工厂

```csharp
using System.Web;

namespace Routing {

    public class CustomHandlerFactory : IHttpHandlerFactory {
        public IHttpHandler GetHandler(HttpContext context, string requestType,
                string url, string pathTranslated) {
            return new CustomHandler() { FactoryCreated = true };
        }

        public void ReleaseHandler(IHttpHandler handler) {
            // do nothing
        }
    }

    public class CustomHandler : IHttpHandler {
        public void ProcessRequest(HttpContext context) {
            context.Response.ContentType = "text/plain";
            context.Response.Write("This is the Custom Handler");
            if (FactoryCreated) {
                context.Response.Write(" (Created via the Factory)");
            } else {
                context.Response.Write(" (Created directly)");
            }
        }

        public bool FactoryCreated { get; set; }

        public bool IsReusable {
            get { return false; }
        }
    }
}
```

该文件包含一个自定义处理程序（名为`CustomHandler`）和一个处理程序工厂（`CustomHandlerFactory`）。`CustomHandler`类被设置为报告其创建方式——要么直接实例化，要么通过工厂创建。

![image](img/sq.jpg)

**提示**：我们不需要在`Web.config`中注册处理程序或处理程序工厂。`config`文件，因为我们只想支持路由 URL。如果你计划同时支持基于文件扩展名的 URL，请参阅第 15 章了解处理程序注册的详细信息。

## 创建路由处理程序

我们创建了一个名为`FlexibleRouteHandler.cs`的新类文件，并用它来定义`IRouteHandler`的实现，你可以在清单 24-25 中看到。

**清单 24-25.** `FlexibleRouteHandler.cs`文件的内容

```
using System;
using System.Web;
using System.Web.Routing;

namespace Routing {
    public class FlexibleRouteHandler : IRouteHandler {

        public string HandlerType { get; set; }

        public IHttpHandler GetHttpHandler(RequestContext requestContext) {
            IHttpHandler handler = null;

            if (HandlerType != null) {
                object target = Activator.CreateInstance(Type.GetType(HandlerType));
                if (target is IHttpHandlerFactory
                        && requestContext.HttpContext is HttpContextWrapper) {

                    handler = (target as IHttpHandlerFactory).GetHandler(
                        HttpContext.Current,
                        requestContext.HttpContext.Request.RequestType,
                        requestContext.HttpContext.Request.RawUrl,
                        requestContext.HttpContext.Request.PhysicalApplicationPath);

                } else if (target is IHttpHandler) {
                    handler = target as IHttpHandler;
                }
            }
            return handler;
        }
    }
}
```

我们定义了一个名为`HandlerType`的属性，它被设置为将为请求生成响应的`IHttpHandler`或`IHttpHandlerFactory`实现的完全限定名称。因此，例如，如果我们想使用`CustomHandler`类，我们会指定`Routing.CustomHandler`。

当调用`GetHttpHandler`方法时，我们使用`System.Activator.CreateInstance`方法来创建指定类型的新实例。如果处理的是`IHttpHandler`实现，那么我们就得到了所需的结果；但如果创建的是`IHttpHandlerFactory`实现，那么我们会调用它的`GetHandler`方法来获取一个`IHttpHandler`。

## 注册路由

为了演示`FlexibleRouteHandler`类的使用，我们在`/App_Start/RouteConfig.cs`文件中添加了三个路由，如清单 24-26 所示。

**清单 24-26.** 向`/App_Start/RouteConfig.cs`文件添加路由

```
using System.Web.Routing;
using System.Collections.Generic;

namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.RouteExistingFiles = true;

            routes.StopASPXRequests();
            routes.MapPageRoute("default", "", "∼/Default.aspx");
            routes.Add("flex1", new Route("generichandler",
                new FlexibleRouteHandler { HandlerType = "Routing.GenHandler"}));
            routes.Add("flex2", new Route("customhandlerfactory",
                new FlexibleRouteHandler {
                    HandlerType = "Routing.CustomHandlerFactory"
            }));
            routes.Add("flex3", new Route("customhandler",
                new FlexibleRouteHandler { HandlerType = "Routing.CustomHandler" }));
            // ... 为简洁起见，省略了其他路由...
        }
    }
}
```

这三个路由将请求映射到通用处理程序、自定义处理程序和处理程序工厂。你可以通过启动应用程序并请求 `/generichandler`、`/customhandlerfactory` 和 `/customhandler` URL 来测试该功能，如图 24-2 所示。

![9781430242543_Fig24-02.jpg](img/9781430242543_Fig24-02.jpg)

图 24-2.

### 扩展可路由的处理程序范围

### 让 ASP.NET 为传出 URL 选择路由

当我们在第 23 章中生成传出 URL 时，我们指定了要使用的路由。作为提醒，清单 24-27 展示了第 23 章中的 `Out.aspx.cs` 代码隐藏类，其中我们调用 `GetRouteUrl` 方法使用 `calc` 路由生成一个 URL。（不必担心路由本身——我们稍后会向你展示。）

**清单 24-27.** `Out.aspx.cs` 文件的内容

```csharp
using System.Web.Routing;

namespace Routing {
    public partial class Out : System.Web.UI.Page {

        protected string GenerateURL() {
            return GetRouteUrl("calc", new RouteValueDictionary {
                    {"first", "10"}, {"operation", "plus"},{"second", "20"}});
        }
    }
}
```

我们删除了 `Out.aspx.cs` 最初用于生成 URL 的路由，因此我们将其重新添加到了 `/App_Start/RouteConfig.cs` 文件中，并借此机会移除了本章中创建的大部分其他路由。你可以在清单 24-28 中看到简化后的路由配置。

**清单 24-28.** 修订后的 `/App_Start/RouteConfig.cs` 文件

```csharp
using System.Web.Routing;

namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.RouteExistingFiles = true;
            routes.MapPageRoute("default", "", "∼/Default.aspx");
            routes.MapPageRoute("calc", "calc/{first}/{operation}/{second}",
                "∼/Calc.aspx", false, null, new RouteValueDictionary {
                {"first", "[0-9]*"},{ "second", "[0-9]*"},
                    { "operation", "plus|minus"}});
        }
    }
}
```

我们只剩下两个路由，但这足以满足我们的需求。要查看调用 `GetRouteUrl` 生成的传出 URL，请启动应用程序并请求 `Out.aspx` URL。如果你查看响应的 HTML 源代码，会看到类似这样的元素：

```html
<a href="/calc/10/plus/20">Link to Loop.aspx Web Form</a>
```

这是一个不错的系统，但在调用 `GetRouteUrl` 方法时指定路由名称会在你的代码和路由配置之间创建依赖关系。在清单 24-27 中，我们依赖于名为 `calc` 的路由，这意味着如果不修改 `Out.aspx.cs` 文件以及所有其他引用 `calc` 路由的地方，我们就无法更改或重命名此路由。幸运的是，`GetRouteUrl` 方法还有另一个版本，它不接收名称参数，而是让路由系统自动选择路由，我们在清单 24-29 中使用了这个版本。

![image](img/sq.jpg) **提示** 你可以通过在 `/App_Start/RouteConfig.cs` 文件中创建路由时不将名称指定为 `null` 来阻止按名称生成传出路由。这正是我们在第 7 章中对 `SportsStore` 应用程序所做的。这会强制使用自动路由选择功能。

**清单 24-29.** 在 `Out.aspx.cs` 文件中通过自动路由选择生成 URL

```csharp
using System.Web.Routing;

namespace Routing {
    public partial class Out : System.Web.UI.Page {

        protected string GenerateURL() {
            return GetRouteUrl(new RouteValueDictionary {
                    {"first", "10"}, {"operation", "plus"},{"second", "20"}});
        }
    }
}
```

这个版本的 `GetGenerateUrl` 方法省略了名称参数。路由系统会依次检查每个路由，并选择第一个可用于生成响应的路由。

如果你运行应用程序并请求 `Out.aspx` Web 表单，响应将包含如下元素：

```html
<a href="/?first=10&amp;operation=plus&amp;second=20">Link to Loop.aspx Web Form</a>
```

这并不是我们预期或想要的 URL。如果你在浏览器中点击该链接，会发现它跳转到了 `Default.aspx` Web 表单。问题在于，路由系统在匹配用于生成传出 URL 的路由时过于简单。它只是假设，如果没有合适的变量段，我们提供的值就应该以查询字符串的形式表达。因此，我们的第一个路由被选中了。

### 更改路由顺序

解决此问题的第一个方法是应用我们在第 23 章中给出的建议：先定义最具体的路由。对于我们的简单路由配置，只需交换路由的顺序即可，如清单 24-30 所示。

**清单 24-30**. 在 `/App_Start/RouteConfig.cs` 文件中重新排列路由顺序

```csharp
using System.Web.Routing;

namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.RouteExistingFiles = true;
            routes.MapPageRoute("calc", "calc/{first}/{operation}/{second}",
                "∼/Calc.aspx", false, null, new RouteValueDictionary {
                {"first", "[0-9]*"},{ "second", "[0-9]*"},
                    { "operation", "plus|minus"}});
            routes.MapPageRoute("default", "", "∼/Default.aspx");
        }
    }
}
```

这解决了问题，因为路由是按照定义的顺序进行评估的，所以 `calc` 路由被用于生成 URL。

### 添加自定义方向约束

重新排序路由是合理的，但有时传入请求所需的顺序与传出 URL 所需的顺序之间会产生冲突。我们的解决方法是按传入请求的顺序排列路由，并应用一个自定义约束来阻止路由被用于传出 URL。我们在项目中添加了一个名为 `IncomingOnly.cs` 的类文件，并用它来定义清单 24-31 中所示的约束类。

**清单 24-31**. `IncomingOnly.cs` 文件的内容

```
using System.Web;
using System.Web.Routing;

namespace Routing {
    public class IncomingOnly : IRouteConstraint {

        public bool Match(HttpContextBase httpContext, Route route,
                string parameterName, RouteValueDictionary values,
                RouteDirection routeDirection) {

            return routeDirection == RouteDirection.IncomingRequest;
        }
    }
}
```

该类使用 `RouteDirection` 参数来防止它所应用的路由匹配传出 URL 生成请求。我们可以将此约束应用于不希望生成传出 URL 的路由，如清单 24-32 所示。

## 清单 24-32. 在 `/App_Start/RouteConfig.cs` 文件中应用方向约束

```
using System.Web.Routing;

namespace Routing {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.RouteExistingFiles = true;

            routes.MapPageRoute("default", "", "∼/Default.aspx", false,
                null, new RouteValueDictionary {{"direction", new IncomingOnly()}});
            routes.MapPageRoute("calc", "calc/{first}/{operation}/{second}",
                "∼/Calc.aspx", false, null, new RouteValueDictionary {
                {"first", "[0-9]*"},{ "second", "[0-9]*"},
                    { "operation", "plus|minus"}});
        }
    }
}
```

我们恢复了原始的路由顺序，并对名为 `default` 的路由应用了 `IncomingOnly` 约束。对 `/` URL 的传入请求仍将路由到 `Default.aspx` Web 表单，但该路由将不再用于生成传出请求，从而迫使路由系统评估其他路由。

![image](img/sq.jpg) **注意** 我们在一些项目中分享过这种技术，但后来发现有人又创建了一个 `OutgoingOnly` 约束。然后这些约束被用来定义完全独立的传入和传出路由配置。请不要这样做。从用于处理传入路由的同一配置中生成传出 URL 的最大好处是，生成的 URL 保证是准确的——而在两个地方复制相同路径时则无法保证这一点。`IncomingOnly` 约束是一种高级技术，应谨慎使用，仅用于对通用路由配置进行微调。

### 总结

在本章中，我们通过展示自定义和控制请求路由及传出 URL 生成方式的高级技术，完成了对路由功能的描述。正如我们在本章开头所解释的，大多数项目不需要这些技术，但当标准路由方法无法获得所需结果时，这些自定义选项就变得非常宝贵。在下一章中，我们将把注意力转向身份验证和授权，这是识别用户并确定他们能够访问哪些 Web 表单的过程。
```