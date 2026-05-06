# 16. 高级路由功能

在上一章中，我向你展示了如何使用路由系统处理传入的 URL，但这只是故事的一部分。你还需要能够使用 URL 模式生成可以嵌入到视图中的传出 URL，以便用户可以单击链接和提交表单，以定位到正确的控制器和操作。

在本章中，我将向你展示生成传出 URL 的不同技术，如何通过替换标准 MVC 路由实现类来自定义路由系统，以及如何使用 MVC 区域功能，该功能允许你将大型复杂的 MVC 应用程序分解为可管理的模块。最后，我将提供一些关于 MVC 应用程序中 URL 模式的最佳实践建议。表 16-1 将高级路由功能置于上下文中。

**表 16-1：将高级路由功能置于上下文中**

| 问题 | 答案 |
|------|------|
| 它是什么？ | 路由系统提供的功能超越了匹配 HTTP 请求的 URL。它还支持在视图中生成 URL、用自定义类替换内置路由功能以及将应用程序结构化为隔离部分。 |
| 为什么它有用？ | 每个功能都有不同的用途。能够生成 URL 使得更改 URL 模式变得容易，而无需更新所有视图；能够使用自定义类使得路由系统可以根据你的需求进行定制；能够结构化应用程序使得构建复杂项目更加容易。 |
| 如何使用？ | 请参阅本章中的各节以获取详细信息。 |



## 注意事项与局限性

是否存在任何陷阱或局限性？

复杂应用程序的路由配置可能变得难以管理。

## 替代方案

没有。路由系统是 ASP.NET 的组成部分。

表 16-2 总结了本章内容。

**表 16-2. 章节总结**

| 问题 | 解决方案 | 列表 |
| --- | --- | --- |
| 生成带有 URL 的锚点元素 | 使用 `asp-action` 和 `asp-controller` 属性 | 2–5 |
| 为路由段提供值 | 使用带有 `asp-route-` 前缀的属性 | 6–7 |
| 生成完全限定的 URL | 使用 `asp-procotol`、`asp-host` 和 `asp-fragment` 属性 | |
| 选择路由以生成 URL | 使用 `asp-route` 属性 | 9–10 |
| 生成不带 HTML 元素的 URL | 在视图或操作方法中使用 `Url.Action` 辅助方法 | 11–12 |
| 自定义路由系统 | 使用 `Startup` 类中的 `Configure` 方法 | |
| 创建自定义路由类 | 实现 `IRouter` 接口 | 14–21 |
| 将应用程序拆分为功能模块 | 创建区域并使用 `Area` 属性 | 22–28 |

### 准备示例项目

我将继续使用上一章的 `UrlsAndRoutes` 项目。唯一需要更改的是 `Startup` 类，我将 `UseMvcWithDefaultRoute` 方法替换为具有相同效果的显式路由，如列表 16-1 所示。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
using Microsoft.AspNetCore.Routing;
using UrlsAndRoutes.Infrastructure;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.Configure(options =>
                options.ConstraintMap.Add("weekday", typeof(WeekDayConstraint)));
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
            app.UseDeveloperExceptionPage();
            app.UseStatusCodePages();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}/{id?}");
            });
        }
    }
}
```

*列表 16-1. 更改 UrlsAndRoutes 文件夹中 Startup.cs 文件的路由配置*

如果启动应用程序，浏览器将请求默认 URL，该 URL 将被发送到 `Home` 控制器的 `Index` 操作，如图 16-1 所示。

![A338050_7_En_16_Fig1_HTML.jpg](img/A338050_7_En_16_Fig1_HTML.jpg)

**图 16-1. 运行示例应用程序**

## 在视图中生成传出 URL

在几乎每个 MVC 应用程序中，您都希望允许用户从一个视图导航到另一个视图，这通常依赖于在第一个视图中包含一个链接，该链接指向生成第二个视图的操作方法。直接添加一个静态的 `a` 元素（称为锚点元素），其 `href` 属性指向操作方法是很诱人的，如下所示：

```html
<a href="/Home/CustomVariable">This is an outgoing URL</a>
```

假设应用程序使用默认路由配置，此 HTML 元素将创建一个链接，该链接将指向 `Home` 控制器上的 `CustomVariable` 操作方法。像这样手动定义的 URL 创建起来快速简单，但也极其危险——当您更改应用程序的 URL 方案时，所有硬编码的 URL 都将失效。然后您必须遍历应用程序中的所有视图，更新所有对控制器和操作方法的引用，这个过程繁琐、容易出错且难以测试。更好的替代方案是使用路由系统生成传出 URL，这确保使用 URL 方案动态生成 URL，并且保证反映应用程序的 URL 方案。

### 生成传出链接

在视图中生成传出 URL 的最简单方法是使用锚点标签助手，它将为 HTML `a` 元素生成 `href` 属性，如列表 16-2 所示，该列表显示了我对 `/Views/Shared/Result.cshtml` 视图所做的添加。

> **提示**
> 
> 我将在第 23 章详细解释标签助手的工作原理。

```html
@model Result
@{ Layout = null; }

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Routing</title>
</head>
<body>
    Controller:@Model.Controller
    Action:@Model.Action
    @foreach (string key in Model.Data.Keys) {
        @key :@Model.Data[key]
    }

    <a asp-action="CustomVariable">This is an outgoing URL</a>
</body>
</html>
```

*列表 16-2. 在 Views/Shared 文件夹的 Result.cshtml 文件中使用锚点标签助手*

`asp-action` 属性用于指定 `href` 属性中 URL 应指向的操作方法的名称。您可以通过启动应用程序来查看结果，如图 16-2 所示。

![A338050_7_En_16_Fig2_HTML.jpg](img/A338050_7_En_16_Fig2_HTML.jpg)

**图 16-2. 使用标签助手生成链接**

标签助手使用当前路由配置设置 `a` 元素上的 `href` 属性。如果您检查发送到浏览器的 HTML，您会发现它包含以下元素：

```html
<a href="/Home/CustomVariable">This is an outgoing URL</a>
```

这看起来像是为了重新创建我之前向您展示的手动定义 URL 而付出的额外努力，但这种方法的好处是它会自动响应路由配置的更改。为了演示，我在 `Startup.cs` 文件中添加了一个新路由，如列表 16-3 所示。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
using Microsoft.AspNetCore.Routing;
using UrlsAndRoutes.Infrastructure;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.Configure(options =>
                options.ConstraintMap.Add("weekday", typeof(WeekDayConstraint)));
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
            app.UseDeveloperExceptionPage();
            app.UseStatusCodePages();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "NewRoute",
                    template: "App/Do{action}",
                    defaults: new { controller = "Home" });
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}/{id?}");
            });
        }
    }
}
```

*列表 16-3. 在 UrlsAndRoutes 文件夹的 Startup.cs 文件中添加路由*

新路由更改了针对 `Home` 控制器的请求的 URL 方案。如果您启动应用程序，您将看到此更改反映在 `ActionLink` HTML 辅助方法生成的 HTML 中，如下所示：

```html
<a href="/App/DoCustomVariable">This is an outgoing URL</a>
```



### 使用标签助手生成链接

使用标签助手生成链接解决了一个重要的维护问题。我能够更改路由方案，而视图中的出站链接会自动反映这一变化，无需手动编辑应用程序中的视图。

当您点击链接时，出站 URL 用于创建入站 HTTP 请求，然后使用相同的路由来定位将处理该请求的操作方法和控制器，如图 16-3 所示。

![A338050_7_En_16_Fig3_HTML.jpg](img/A338050_7_En_16_Fig3_HTML.jpg)

图 16-3. 点击链接的效果是将出站 URL 转换为入站请求

### 理解出站 URL 路由匹配

您已经看到，更改定义 URL 方案的路由会改变出站 URL 的生成方式。应用程序通常会定义多个路由，理解它们如何被选中用于 URL 生成非常重要。路由系统按照路由定义的顺序进行处理，并依次检查每个路由是否匹配，这需要满足以下三个条件：

-   URL 模式中定义的每个段变量都必须有可用的值。为了找到每个段变量的值，路由系统首先查看您提供的值（使用匿名类型的属性），然后查看当前请求的变量值，最后查看路由中定义的默认值。（我将在本章后面部分回到这些值的第二个来源）。

-   为段变量提供的任何值都不能与路由中定义的仅默认变量冲突。这些变量是已提供默认值但未出现在 URL 模式中的变量。例如，在此路由定义中，`myVar` 是一个仅默认变量：

```
routes.MapRoute("MyRoute", "{controller}/{action}",
    new { myVar = "true" });
```

要使此路由匹配，我必须注意不要为 `myVar` 提供值，或者确保我提供的值与默认值匹配。

-   所有段变量的值必须满足路由约束。有关不同类型约束的示例，请参见上一章的“约束路由”部分。

需要明确的是，路由系统不会尝试找到提供最佳匹配的路由。它只找到第一个匹配项，然后使用该路由生成 URL；任何后续路由都将被忽略。因此，您应该首先定义最具体的路由。检查您的出站 URL 生成非常重要。如果您尝试生成一个找不到匹配路由的 URL，您将创建一个包含空 `href` 属性的链接，如下所示：

```
This is an outgoing URL
```

该链接将在视图中正确呈现，但当用户点击时无法按预期工作。如果您只生成 URL（我将在本章后面向您展示如何操作），那么结果将是 `null`，在视图中呈现为空字符串。您可以通过使用命名路由来对路由匹配施加一些控制。有关详细信息，请参见本章后面的“从特定路由生成 URL”部分。

### 定位其他控制器

当您在 `a` 元素上指定 `asp-action` 属性时，标签助手假定您想要定位导致视图被呈现的同一控制器中的操作。要创建定位到不同控制器的出站 URL，您可以使用 `asp-controller` 属性，如清单 16-4 所示。

```
@model Result
@{ Layout = null; }

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Routing</title>
</head>
<body>
    <table>
        <tr><th>Controller:</th><td>@Model.Controller</td></tr>
        <tr><th>Action:</th><td>@Model.Action</td></tr>
        @foreach (string key in Model.Data.Keys) {
            <tr><th>@key :</th><td>@Model.Data[key]</td></tr>
        }
    </table>
    <a asp-action="Index" asp-controller="Admin">This targets another controller</a>
</body>
</html>
```

清单 16-4. 在 `Views/Shared` 文件夹的 `Result.cshtml` 文件中定位不同的控制器

当您呈现视图时，您将看到生成的以下 HTML：

```
<a href="/Admin">This targets another controller</a>
```

针对 `Admin` 控制器上 `Index` 操作方法的 URL 请求已被标签助手表示为 `/Admin`。路由系统知道应用程序中定义的路由将默认使用 `Index` 操作方法，从而允许它省略不需要的段。

在确定如何定位给定的操作方法时，路由系统包括已使用 `Route` 属性定义的路由。在清单 16-5 中，`asp-controller` 属性定位 `Customer` 控制器中的 `Index` 操作，该控制器在第 15 章中应用了 `Route` 属性。

```
@model Result
@{ Layout = null; }

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Routing</title>
</head>
<body>
    <table>
        <tr><th>Controller:</th><td>@Model.Controller</td></tr>
        <tr><th>Action:</th><td>@Model.Action</td></tr>
        @foreach (string key in Model.Data.Keys) {
            <tr><th>@key :</th><td>@Model.Data[key]</td></tr>
        }
    </table>
    <a asp-controller="Customer" asp-action="Index">This is an outgoing URL</a>
</body>
</html>
```

清单 16-5. 在 `Views/Shared` 文件夹的 `Result.cshtml` 文件中定位一个操作

生成的链接如下：

```
<a href="/app/Customer/actions/Index">This is an outgoing URL</a>
```

这对应于我在第 15 章中应用于 `Customer` 控制器的 `Route` 属性。

```
...
[Route("app/[controller]/actions/[action]/{id:weekday?}")]
public class CustomerController : Controller {
...
```

### 传递额外值

您可以通过定义名称以 `asp-route-` 开头后跟段名称的属性，将段变量的值传递给路由系统，以便使用 `asp-route-id` 来设置 `id` 段的值，如清单 16-6 所示。

```
@model Result
@{ Layout = null; }

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Routing</title>
</head>
<body>
    <table>
        <tr><th>Controller:</th><td>@Model.Controller</td></tr>
        <tr><th>Action:</th><td>@Model.Action</td></tr>
        @foreach (string key in Model.Data.Keys) {
            <tr><th>@key :</th><td>@Model.Data[key]</td></tr>
        }
    </table>
    <a asp-controller="Home" asp-action="Index" asp-route-id="Hello">This is an outgoing URL</a>
</body>
</html>
```

清单 16-6. 在 `Views/Shared` 文件夹的 `Result.cshtml` 文件中为段变量提供值

我为名为 `id` 的段变量提供了一个值。如果应用程序使用清单 16-6 中所示的路由，则视图中将呈现以下 HTML：

```
<a href="/Home/Index/Hello">This is an outgoing URL</a>
```

请注意，段值已作为查询字符串的一部分添加，以适合路由描述的 URL 模式。这是因为该路由中没有对应于 `id` 的段变量。为了解决这个问题，我编辑了 `Startup.cs` 文件中的路由，只保留了一个确实具有 `id` 段的路由，如清单 16-7 所示。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
using Microsoft.AspNetCore.Routing;
using UrlsAndRoutes.Infrastructure;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.Configure(options =>
                options.ConstraintMap.Add("weekday", typeof(WeekDayConstraint)));
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
            app.UseDeveloperExceptionPage();
            app.UseStatusCodePages();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                //routes.MapRoute(
                //    name: "NewRoute",
                //    template: "App/Do{action}",
                //    defaults: new { controller = "Home" });
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}/{id?}");
            });
        }
    }
}
```

清单 16-7. 在 `UrlsAndRoutes` 文件夹的 `Startup.cs` 文件中编辑路由

再次运行应用程序，您将看到标签助手生成以下 HTML 元素，其中 `id` 属性的值作为 URL 段包含在内：

```
<a href="/Home/Index/Hello">This is an outgoing URL</a>
```

### 理解段变量重用



### 路由系统与 URL 生成

当我在描述出站 URL 的路由匹配方式时，我解释了当尝试为路由 URL 模式中的每个段变量查找值时，路由系统会查看当前请求中的值。这种行为让许多程序员感到困惑，并可能导致长时间的调试过程。

假设应用程序只有一条路由，如下所示：

```
...
app.UseMvc(routes => {
routes.MapRoute(name: "MyRoute",
template: "{controller}/{action}/{color}/{page}");
});
...
```

现在假设用户当前位于 URL `/Home/Index/Red/100`，我渲染了一个链接，如下所示：

```
...

This is an outgoing URL

...
```

你可能会认为路由系统无法匹配该路由，因为我没有为`color`段变量提供值，并且没有定义默认值。然而，你错了。路由系统会匹配我定义的路由。它将生成以下 HTML：

```
...
This is an outgoing URL
...
```

路由系统非常渴望匹配路由，以至于在生成出站 URL 时，它会重用来自入站 URL 的段变量值。在这种情况下，由于我的虚拟用户起始的 URL，我最终得到了`color`变量的值`Red`。

这不是一种最后手段的行为。路由系统会将此技术作为其常规路由评估的一部分应用，即使存在后续路由可以在不重用当前请求值的情况下匹配。

我强烈建议你不要依赖这种行为，而应该为 URL 模式中的所有段变量提供值。依赖这种行为不仅会使你的代码更难阅读，而且你最终会假设用户请求的顺序，这在你的应用程序进入维护阶段时最终会给你带来麻烦。

### 生成完全限定 URL

到目前为止生成的所有链接都包含相对 URL，但锚元素标签助手也可以生成完全限定 URL，如清单 16-8 所示。

```
@model Result
@{ Layout = null; }

Routing

Controller:@Model.Controller
Action:@Model.Action
@foreach (string key in Model.Data.Keys) {
@key :@Model.Data[key]
}

This is an outgoing URL

Listing 16-8.
Generating a Fully Qualified URL  in the Result.cshtml File in the Views/Shared Folder
```

`asp-protocol`、`asp-host`和`asp-fragment`属性用于指定协议（清单中的`https`）、服务器名称（`myserver.mydomain.com`）和 URL 片段（`myFragment`）。这些值与路由系统的输出结合，创建一个完全限定 URL，你可以通过运行应用程序并检查发送到浏览器的 HTML 来查看。

```
This is an outgoing URL

```

使用完全限定 URL 时要小心，因为它们会创建对应用程序基础设施的依赖，当基础设施发生变化时，你必须记住对 MVC 视图进行相应的更改。

### 从特定路由生成 URL

在前面的示例中，路由系统选择了用于生成 URL 的路由。如果以特定格式生成 URL 很重要，那么你可以指定用于生成出站 URL 的路由。为了演示这是如何工作的，我在`Startup.cs`文件中添加了一条新路由，使得示例应用程序中有两条路由，如清单 16-9 所示。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
using Microsoft.AspNetCore.Routing;
using UrlsAndRoutes.Infrastructure;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.Configure(options =>
options.ConstraintMap.Add("weekday", typeof(WeekDayConstraint)));
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
//routes.MapRoute(
//    name: "NewRoute",
//    template: "App/Do{action}",
//    defaults: new { controller = "Home" });
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}/{id?}");
routes.MapRoute(
name: "out",
template: "outbound/{controller=Home}/{action=Index}");
});
}
}
}
Listing 16-9.
Adding a Route in the Startup.cs File in the UrlsAndRoutes Folder
```

清单 16-10 中的视图包含两个锚元素，每个都指定了相同的控制器和操作。区别在于第二个元素使用`asp-route`标签助手属性来指定应使用`out`路由生成`href`属性的 URL。

```
@model Result
@{ Layout = null; }

Routing

Controller:@Model.Controller
Action:@Model.Action
@foreach (string key in Model.Data.Keys) {
@key :@Model.Data[key]
}

This is an outgoing URL
This is an outgoing URL

Listing 16-10.
Generating URLs in the Result.cshtml File in the Views/Shared Folder
```

`asp-route`属性只能在`asp-controller`和`asp-action`属性不存在时使用，这意味着你只能为导致视图被渲染的控制器和操作选择特定路由。如果你运行示例并请求`/Home/CustomVariable`URL，你将看到路由生成的两个不同 URL。

```
This is an outgoing URL
This is an outgoing URL
```

#### 反对命名路由的理由

依赖路由名称生成出站 URL 的问题在于，这样做打破了 MVC 设计模式中至关重要的关注点分离。在视图或操作方法中生成链接或 URL 时，我希望关注用户将被导向的操作和控制器，而不是将要使用的 URL 格式。通过将不同路由的知识引入视图或控制器，我创建了可以避免的依赖关系。在我自己的项目中，我倾向于不命名我的路由（通过为`name`参数指定`null`），并更喜欢使用代码注释来提醒自己每条路由的用途。

### 生成 URL（而非链接）

标签助手的局限性在于它们转换 HTML 元素，并且如果你需要为应用程序生成不带周围 HTML 的 URL，它们不容易被重新利用。

MVC 提供了一个辅助类，可以直接创建 URL，通过`Url.Action`方法可用，如清单 16-11 所示。

```
@model Result
@{ Layout = null; }

Routing

Controller:@Model.Controller
Action:@Model.Action
@foreach (string key in Model.Data.Keys) {
@key :@Model.Data[key]
}

URL: @Url.Action("CustomVariable", "Home", new { id = 100 })

Listing 16-11.
Generating a URL in the Result.cshtml File in the Views/Shared Folder
```

`Url.Action`方法的参数指定了操作方法、控制器以及任何段变量的值。清单 16-11 中添加的结果生成以下输出：

```
URL: /Home/CustomVariable/100
```

### 在操作方法中生成 URL



`Url.Action`方法也可以在动作方法中使用，用于在 C# 代码中创建 URL。在清单 16-12 中，我修改了`Home`控制器的一个动作方法，以使用`Url.Action`生成 URL。

```
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Models;
namespace UrlsAndRoutes.Controllers {
public class HomeController : Controller {
public ViewResult Index() => View("Result",
new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
public ViewResult CustomVariable(string id) {
Result r = new Result {
Controller = nameof(HomeController),
Action = nameof(CustomVariable),
};
r.Data["Id"] = id ?? "";
r.Data["Url"] = Url.Action("CustomVariable", "Home", new { id = 100 });
return View("Result", r);
}
}
}
```
清单 16-12. 在 Controllers 文件夹的 HomeController.cs 文件中的动作方法里生成 URL

如果你运行示例并请求`/Home/CustomVariable` URL，你会看到表格中有一行显示了该 URL，如图 16-4 所示。

![A338050_7_En_16_Fig4_HTML.jpg](img/A338050_7_En_16_Fig4_HTML.jpg)

图 16-4. 在动作方法中生成 URL

## 自定义路由系统

你已经看到了路由系统是多么灵活和可配置，但如果它不能满足你的需求，你可以自定义其行为。在本节中，我将展示实现此目的的不同方法。

### 更改路由系统配置

在第 15 章中，我向你展示了如何在`Startup.cs`文件中配置`RouteOptions`对象以设置自定义路由约束。`RouteOptions`对象也用于配置一些路由特性，使用表 16-3 中描述的属性。

表 16-3. RouteOptions 配置属性

| 名称 | 描述 |
| --- | --- |
| `AppendTrailingSlash` | 当为`true`时，此`bool`属性会在路由系统生成的 URL 后附加一个尾部斜杠。默认值为`false`。 |
| `LowercaseUrls` | 当为`true`时，此`bool`属性会将 URL 转换为小写，前提是控制器、动作或段值包含大写字符。默认值为`false`。 |

在清单 16-13 中，我向`Startup.cs`文件添加了语句，以设置表 16-3 中描述的两个配置属性。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
using Microsoft.AspNetCore.Routing;
using UrlsAndRoutes.Infrastructure;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.Configure(options => {
options.ConstraintMap.Add("weekday", typeof(WeekDayConstraint));
options.LowercaseUrls = true;
options.AppendTrailingSlash = true;
});
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}/{id?}");
routes.MapRoute(
name: "out",
template: "outbound/{controller=Home}/{action=Index}");
});
}
}
}
```
清单 16-13. 在 UrlsAndRoutes 文件夹的 Startup.cs 文件中配置路由系统

如果你运行应用程序并检查路由系统生成的 URL，你会看到更改配置属性后，URL 全部变为小写并附加了尾部斜杠，如图 16-5 所示。

![A338050_7_En_16_Fig5_HTML.jpg](img/A338050_7_En_16_Fig5_HTML.jpg)

图 16-5. 配置路由系统

### 创建自定义路由类

如果你不喜欢路由系统匹配 URL 的方式，或者需要为你的应用程序实现一些特定的功能，你可以创建自己的路由类并使用它们来处理 URL。ASP.NET 提供了`Microsoft.AspNetCore.Routing.IRouter`接口，你可以实现它来创建自定义路由。以下是`IRouter`接口的定义：

```
using System.Threading.Tasks;
namespace Microsoft.AspNetCore.Routing {
public interface IRouter {
Task RouteAsync(RouteContext context);
VirtualPathData GetVirtualPath(VirtualPathContext context);
}
}
```

要创建自定义路由，你需要实现`RouteAsync`方法来处理传入请求，并在你想要生成传出 URL 时实现`GetVirtualPath`方法。

为了演示，我将创建一个自定义路由类来处理遗留的 URL 请求。假设我已经将一个现有应用程序迁移到了 MVC，但一些用户已经将迁移前的 URL 添加到了书签或将其硬编码到了脚本中。我仍然希望支持这些旧 URL。我本可以使用常规路由系统来处理这个问题，但这个问题为本节提供了一个很好的示例。

#### 路由传入 URL

为了理解自定义路由的工作原理，我将首先创建一个处理请求所有方面的路由，而不使用控制器和视图。我在`Infrastructure`文件夹中创建了一个名为`LegacyRoute.cs`的类文件，并使用它来实现`IRouter`接口，如清单 16-14 所示。

```
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Routing;
using System;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
namespace UrlsAndRoutes.Infrastructure {
public class LegacyRoute : IRouter {
private string[] urls;
public LegacyRoute(params string[] targetUrls) {
this.urls = targetUrls;
}
public Task RouteAsync(RouteContext context) {
string requestedUrl = context.HttpContext.Request.Path
.Value.TrimEnd('/');
if (urls.Contains(requestedUrl, StringComparer.OrdinalIgnoreCase)) {
context.Handler = async ctx => {
HttpResponse response = ctx.Response;
byte[] bytes = Encoding.ASCII.GetBytes($"URL: {requestedUrl}");
await response.Body.WriteAsync(bytes, 0, bytes.Length);
};
}
return Task.CompletedTask;
}
public VirtualPathData GetVirtualPath(VirtualPathContext context) {
return null;
}
}
}
```
清单 16-14. Infrastructure 文件夹中 LegacyRoute.cs 文件的内容

`LegacyRoute`类实现了`IRouter`接口，但只定义了`RouteAsync`方法的代码，该方法用于处理传入请求；我稍后会添加对传出 URL 的支持。

`RouteAsync`方法中只有几条语句，但它们依赖于许多重要的 ASP.NET 类型来完成工作。最好从方法签名开始。

```
...
public async Task RouteAsync(RouteContext context) {
...
```

`RouteAsync`方法负责评估请求是否可以被处理，如果可以，则管理生成发送回客户端的响应的整个过程。这个过程是异步执行的，这就是为什么`RouteAsync`方法返回一个`Task`。

`RouteAsync`方法通过一个`RouteContext`参数被调用，该参数提供了对请求已知的所有信息的访问，并提供了将响应发送回客户端所需的功能。`RouteContext`类定义在`Microsoft.AspNetCore.Routing`命名空间中，并定义了表 16-4 中所示的三个属性。

表 16-4. RouteContext 类定义的属性

| 名称 | 描述 |
| --- | --- |
| `Handler` | 一个`RequestDelegate`，用于生成对客户端的响应。 |
| `HttpContext` | 一个`HttpContext`对象，提供对请求和响应详细信息的访问。 |
| `RouteData` | 一个`RouteData`对象，提供对路由变量和路由值的访问。 |



`RouteData`

该属性返回一个`Microsoft.AspNetCore.Routing.RouteData`对象。在编写依赖 MVC 功能的自定义路由时（如下一节所述），此对象用于定义处理请求所需的控制器、操作方法及参数。

`HttpContext`

该属性返回一个`Microsoft.AspNetCore.Http.HttpContext`对象，提供对 HTTP 请求详细信息的访问以及生成 HTTP 响应的途径。

`Handler`

该属性用于向路由系统提供处理请求的`RequestDelegate`。如果`RouteAsync`方法未设置此属性，路由系统将继续遍历应用程序配置中的路由集合。

路由系统会依次调用应用程序中每个路由的`RouteAsync`方法，并在每次调用后检查`Handler`属性的值。如果该属性已设置为`RequestDelegate`，则路由系统已获得可处理请求的委托，并调用该委托生成响应。以下是`RequestDelegate`的签名（定义于`Microsoft.AspNetCore.Http`命名空间）：

```
using System.Threading.Tasks;
namespace Microsoft.AspNetCore.Http {
public delegate Task RequestDelegate(HttpContext context);
}
```

该委托接受一个`HttpContext`对象，并返回一个生成响应的`Task`。如果没有任何路由设置`Handler`属性，路由系统将判定应用程序无法处理该请求，并生成`404 - Not Found`响应。

基于此，`RouteAsync`方法的实现必须确定自身能否处理该请求，这通常需要借助`HttpContext`。在示例中，我使用了`HttpContext.Request`属性，该属性返回一个描述请求的`Microsoft.AspNetCore.Http.HttpRequest`对象。`HttpRequest`对象提供对请求所有可用信息的访问，包括标头、正文以及请求来源的详细信息，但我关注的是`Path`属性，因为它提供了客户端请求的 URL 详情。`Path`属性返回一个`PathString`对象，该对象提供了用于组合和比较 URL 路径的有用方法，但我使用了`Value`属性，因为它能以字符串形式返回 URL 的整个路径部分，便于与`LegacyRoute`构造函数接收的支持 URL 集合进行比较。

```
...
string requestedUrl = context.HttpContext.Request.Path.Value.TrimEnd('/');
if (urls.Contains(requestedUrl, StringComparer.OrdinalIgnoreCase)) {
...
```

我使用`TrimEnd`方法移除 URL 末尾的斜杠（如果存在），该斜杠可能由用户或“更改路由系统配置”一节中描述的`AppendTrailingSlash`配置选项添加。

如果请求的路径是`LegacyRoute`已配置支持的路径，则使用 lambda 函数设置`Handler`属性以生成响应，如下所示：

```
...
context.Handler = async ctx => {
HttpResponse response = ctx.Response;
byte[] bytes = Encoding.ASCII.GetBytes($"URL: {requestedUrl}");
await response.Body.WriteAsync(bytes, 0, bytes.Length);
};
...
```

`HttpContext.Response`属性返回一个`HttpResponse`对象，可用于创建发送给客户端的响应，提供对将发送给客户端的标头和内容的访问。我使用`HttpResponse.Body.WriteAsync`方法异步写入一个简单的 ASCII 字符串作为响应。在实际项目中你不会这样做，但这使我无需选择和渲染视图即可生成响应（尽管我将在下一节展示如何让 MVC 为你完成此操作）。

当`Handler`属性被设置后，路由系统即知道其对路由的搜索已完成，并可以调用委托来生成对客户端的响应。

**应用自定义路由类**

我目前用于创建路由的`MapRoute`扩展方法不支持使用自定义路由类。要应用我的`LegacyRoute`类，我必须采用不同的方法，如清单 16-15 所示。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
using Microsoft.AspNetCore.Routing;
using UrlsAndRoutes.Infrastructure;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.Configure(options => {
options.ConstraintMap.Add("weekday", typeof(WeekDayConstraint));
options.LowercaseUrls = true;
options.AppendTrailingSlash = true;
});
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.Routes.Add(new LegacyRoute(
"/articles/Windows_3.1_Overview.html",
"/old/.NET_1.0_Class_Library"));
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}/{id?}");
routes.MapRoute(
name: "out",
template: "outbound/{controller=Home}/{action=Index}");
});
}
}
}
清单 16-15. 在 UrlsAndRoutes 文件夹的 Startup.cs 文件中应用自定义路由类
```

使用自定义类时，必须使用路由集合的`Add`方法来注册`IRouter`实现类。在示例中，`LegacyRoute`构造函数的参数是希望自定义路由支持的旧版 URL。启动应用程序并请求`/articles/Windows_3.1_Overview.html`即可看到效果。自定义路由会显示请求的 URL，如图 16-6 所示。

![A338050_7_En_16_Fig6_HTML.jpg](img/A338050_7_En_16_Fig6_HTML.jpg)

图 16-6. 使用自定义路由

**路由到 MVC 控制器**

匹配简单 URL 字符串与使用 MVC 的控制器、操作和 Razor 视图系统之间存在巨大差距。幸运的是，在创建自定义路由时，你无需自行实现此功能，因为 MVC 在后台使用的类可以完成所有繁重的工作。为准备使用 MVC 基础设施，我在`Controllers`文件夹中添加了一个名为`LegacyController.cs`的类文件，并用于定义清单 16-16 所示的控制器。

```
using Microsoft.AspNetCore.Mvc;
namespace UrlsAndRoutes.Controllers {
public class LegacyController : Controller {
public ViewResult GetLegacyUrl(string legacyUrl)
=> View((object)legacyUrl);
}
}
清单 16-16. Controllers 文件夹中 LegacyController.cs 文件的内容
```

在此控制器中，`GetLegacyUrl`操作方法接受一个包含客户端请求的旧版 URL 的参数。如果我在实际项目中实现此控制器，我会使用此方法来检索所请求的文件。但就目前而言，我只是在视图中显示该 URL。

**提示**



注意我将参数强制转换为`object`，如清单 16-16 中`View`方法所示。`View`方法的重载版本之一接受一个`string`参数，用于指定要渲染的视图名称。如果不进行强制转换，C#编译器会认为我想调用这个重载版本。为了避免这种情况，我将其强制转换为`object`，从而明确地调用传递视图模型并使用默认视图的重载版本。我也可以通过使用同时接受视图名称和视图模型的重载来解决这个问题，但我更倾向于在可能的情况下不显式关联操作方法（action methods）和视图。更多细节请参见第 17 章。

我创建了`Views/Legacy`文件夹，并添加了一个名为`GetLegacyUrl.cshtml`的视图，如清单 16-17 所示。该视图显示模型值，该值将显示客户端请求的 URL。

```
@model string
@{ Layout = null; }

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Routing</title>
</head>
<body>
    <h1>GetLegacyURL</h1>
    The URL requested was: @Model
</body>
</html>
```

清单 16-17. `Views/Legacy`文件夹中`GetLegacyUrl.cshtml`文件的内容

在清单 16-18 中，我更新了`LegacyRoute`类，使其处理的 URL 被路由到`Legacy`控制器上的`GetLegacyUrl`操作。

```
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Routing;
using System;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc.Internal;
using Microsoft.Extensions.DependencyInjection;

namespace UrlsAndRoutes.Infrastructure {
    public class LegacyRoute : IRouter {
        private string[] urls;
        private IRouter mvcRoute;

        public LegacyRoute(IServiceProvider services, params string[] targetUrls) {
            this.urls = targetUrls;
            mvcRoute = services.GetRequiredService<MvcRouteHandler>();
        }

        public async Task RouteAsync(RouteContext context) {
            string requestedUrl = context.HttpContext.Request.Path
                .Value.TrimEnd('/');

            if (urls.Contains(requestedUrl, StringComparer.OrdinalIgnoreCase)) {
                context.RouteData.Values["controller"] = "Legacy";
                context.RouteData.Values["action"] = "GetLegacyUrl";
                context.RouteData.Values["legacyUrl"] = requestedUrl;
                await mvcRoute.RouteAsync(context);
            }
        }

        public VirtualPathData GetVirtualPath(VirtualPathContext context) {
            return null;
        }
    }
}
```

清单 16-18. 在`LegacyRoute.cs`文件中路由到控制器

`Microsoft.AspNetCore.Mvc.Internal.MvcRouteHandler`类提供了这样一种机制：通过`controller`和`action`段变量来定位控制器类、执行操作方法并将结果返回给客户端。这个类被设计成可以由一个自定义的`IRouter`实现来调用，该实现提供`controller`和`action`值，以及任何其他必需的值，例如操作方法参数的值。

在清单 16-18 中，我创建了一个新的`MvcRouteHandler`类实例，并将定位控制器类的任务委托给它。为此，我需要提供路由数据，如下所示：

```
...
context.RouteData.Values["controller"] = "Legacy";
context.RouteData.Values["action"] = "GetLegacyUrl";
context.RouteData.Values["legacyUrl"] = requestedUrl;
...
```

`RouteContext.RouteData.Values`属性返回一个字典，用于向`MvcRouteHandler`类提供数据值。在默认的路由系统中，数据值是通过将 URL 模式应用于请求来创建的，但在我的自定义路由类中，我硬编码了这些值，以便始终定位到`Legacy`控制器上的`GetLegacyUrl`操作。不同请求之间唯一变化的是`legacyUrl`数据值，它被设置为请求 URL，并将作为操作方法接收的同名参数。

清单 16-18 中的最终更改将查找和使用控制器类来处理请求的责任委托出去。

```
...
await mvcRoute.RouteAsync(context);
...
```

现在包含`controller`、`action`和`legacyUrl`值的`RouteContext`对象被传递给`MvcRouteHandler`对象的`RouteAsync`方法，该方法负责对请求进行任何进一步的处理，包括设置`Handler`属性。结果是`LegacyRoute`类可以专注于决定它将处理哪些 URL，而不会陷入直接处理控制器的细节中。

在此示例中执行工作的`MvcRouteHandler`对象必须作为服务来请求，我将在第 18 章中解释这一点。为了向`LegacyRoute`构造函数提供其创建`MvcRouteHandler`所需的`IServiceProvider`对象，我更新了在`Startup`类中定义路由的语句，使其能够访问应用程序的服务，如清单 16-19 所示。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
using Microsoft.AspNetCore.Routing;
using UrlsAndRoutes.Infrastructure;

namespace UrlsAndRoutes {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.Configure<RouteOptions>(options => {
                options.ConstraintMap.Add("weekday", typeof(WeekDayConstraint));
                options.LowercaseUrls = true;
                options.AppendTrailingSlash = true;
            });
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
            app.UseDeveloperExceptionPage();
            app.UseStatusCodePages();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.Routes.Add(new LegacyRoute(
                    app.ApplicationServices,
                    "/articles/Windows_3.1_Overview.html",
                    "/old/.NET_1.0_Class_Library"));

                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}/{id?}");

                routes.MapRoute(
                    name: "out",
                    template: "outbound/{controller=Home}/{action=Index}");
            });
        }
    }
}
```

清单 16-19. 在`UrlsAndRoutes`文件夹的`Startup`类中提供服务访问

如果你启动应用程序并再次请求`/articles/Windows_3.1_Overview.html`，你会看到简单的文本响应现在被视图的输出所取代，如图 16-7 所示。

![A338050_7_En_16_Fig7_HTML.jpg](img/A338050_7_En_16_Fig7_HTML.jpg)

图 16-7. 委托处理控制器和操作

### 生成传出 URL

为了支持传出 URL 的生成，我需要在`LegacyRoute`类中实现`GetVirtualPath`方法，如清单 16-20 所示。



```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Routing;
using System;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc.Internal;
using Microsoft.Extensions.DependencyInjection;

namespace UrlsAndRoutes.Infrastructure {
    public class LegacyRoute : IRouter {
        private string[] urls;
        private IRouter mvcRoute;

        public LegacyRoute(IServiceProvider services, params string[] targetUrls) {
            this.urls = targetUrls;
            mvcRoute = services.GetRequiredService<MvcRouteHandler>();
        }

        public async Task RouteAsync(RouteContext context) {
            string requestedUrl = context.HttpContext.Request.Path
                .Value.TrimEnd('/');

            if (urls.Contains(requestedUrl, StringComparer.OrdinalIgnoreCase)) {
                context.RouteData.Values["controller"] = "Legacy";
                context.RouteData.Values["action"] = "GetLegacyUrl";
                context.RouteData.Values["legacyUrl"] = requestedUrl;
                await mvcRoute.RouteAsync(context);
            }
        }

        public VirtualPathData GetVirtualPath(VirtualPathContext context) {
            if (context.Values.ContainsKey("legacyUrl")) {
                string url = context.Values["legacyUrl"] as string;
                if (urls.Contains(url)) {
                    return new VirtualPathData(this, url);
                }
            }
            return null;
        }
    }
}
```
*清单 16-20：在 `Infrastructure` 文件夹的 `LegacyRoute.cs` 文件中生成传出 URL*

路由系统会调用 `Startup` 类中定义的每个路由的 `GetVirtualPath` 方法，让每个路由都有机会生成应用程序所需的传出 URL。`GetVirtualPath` 方法的参数是一个 `VirtualPathContext` 对象，它提供了所需 URL 的相关信息。表 16-5 描述了 `VirtualPathContext` 类的属性。

**表 16-5：** `VirtualPathContext` 类定义的属性

| 名称 | 描述 |
| --- | --- |
| `RouteName` | 此属性返回路由的名称。 |
| `Values` | 此属性返回一个字典，包含所有可用于段变量的值，按名称索引。 |
| `AmbientValues` | 此属性返回一个字典，包含有助于生成 URL 但不会合并到结果中的值。当你实现自己的路由类时，此字典通常为空。 |
| `HttpContext` | 此属性返回一个 `HttpContext` 对象，提供有关请求以及正在为其准备的响应的信息。 |

在示例中，我使用 `Values` 属性获取一个名为 `legacyUrl` 的值，如果该值与路由配置支持的某个 URL 匹配，则返回一个 `VirtualPathData` 对象，该对象向路由系统提供 URL 的详细信息。`VirtualPathData` 类的构造函数参数是生成 URL 的 `IRouter` 和 URL 本身。

```csharp
...
return new VirtualPathData(this, url);
...
```

在清单 16-21 中，我修改了 `Result.cshtml` 视图，使其需要指向自定义视图的传出 URL。

```html
@model Result
@{ Layout = null; }

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>路由</title>
</head>
<body>
    <table>
        <tr><th>控制器：</th><td>@Model.Controller</td></tr>
        <tr><th>操作：</th><td>@Model.Action</td></tr>
        @foreach (string key in Model.Data.Keys) {
            <tr><th>@key :</th><td>@Model.Data[key]</td></tr>
        }
    </table>
    <p>这是一个传出 URL</p>
    <p>URL: @Url.Action(null, null, new { legacyurl = "/articles/Windows_3.1_Overview.html" })</p>
</body>
</html>
```
*清单 16-21：在 `Views/Shared` 文件夹的 `Result.cshtml` 文件中生成传出 URL*

在此示例中，我不需要为标签助手指定传出路由的控制器和操作，因为它们不用于 URL 生成。考虑到这一点，我从 `a` 元素中省略了 `asp-controller` 和 `asp-action` 标签助手属性。仅生成 URL 时，出于同样的原因，我将 `Url.Action` 助手的前两个参数设置为 `null`。

如果你运行应用程序并检查默认 URL 响应的 HTML，你会看到自定义路由类已用于创建 URL，如下所示：

```
这是一个传出 URL

URL: /articles/windows_3.1_overview.html/
```

附加到 URL 的尾部斜杠是在 `Startup.cs` 文件中将 `AppendTrailingSlash` 配置选项设置为 `true` 的结果，并且传入路由匹配能够匹配已添加斜杠字符的 URL 这一点非常重要。

> **提示**
> 如果你在 HTML 响应中看到的 URL 具有不同的格式，例如 `/?legacyurl=%2Farticles%2FWindows_3.1_Overview.html`，则说明你的自定义路由尚未用于生成 URL，而是调用了应用程序中的其他路由。由于未指定控制器或操作，因此将定位 `Home` 控制器上的 `Index` 操作，并且 `legacyUrl` 值会添加到 URL 查询字符串中。如果发生这种情况，请确保你记得在 `GetVirtualPath` 方法中将 `IsBound` 属性设置为 `true`，并检查 `Startup.cs` 文件中的配置是否为 `LegacyRoute` 构造函数指定了正确的 URL，并且自定义路由是在任何其他路由之前定义的。

## 使用区域

ASP.NET Core MVC 支持将 Web 应用程序组织成区域，每个区域代表应用程序的一个功能部分，例如管理、计费、客户支持等。这在大型项目中非常有用，因为为所有控制器、视图和模型设置单个文件夹集可能难以管理。

每个 MVC 区域都有自己的文件夹结构，允许你将所有内容分开。这使得哪些项目元素与应用程序的每个功能区域相关更加明显，有助于多个开发人员在项目上协同工作而不会相互冲突。区域主要由路由系统支持，这就是我将此功能与 URL 和路由一起描述的原因。在本节中，我将向你展示如何在 MVC 项目中设置和使用区域。

### 创建区域

创建区域需要向项目添加文件夹。顶级文件夹称为 `Areas`，其中包含你需要的每个区域的文件夹，每个文件夹都包含自己的 `Controllers`、`Views` 和 `Models` 文件夹。在本章中，我将创建一个名为 `Admin` 的区域，这意味着创建表 16-6 中描述的文件夹集。要准备示例项目，请创建表中显示的所有文件夹。

**表 16-6：** 准备区域所需的文件夹

| 名称 | 描述 |
| --- | --- |
| `Areas` | 此文件夹将包含 MVC 应用程序中的所有区域。 |
| `Areas/Admin` | 此文件夹将包含 `Admin` 区域的类和视图。 |
| `Areas/Admin/Controllers` | 此文件夹将包含 `Admin` 区域的控制器。 |
| `Areas/Admin/Views` | 此文件夹将包含 `Admin` 区域的视图。 |
| `Areas/Admin/Views/Home` | 此文件夹将包含 `Admin` 区域中 `Home` 控制器的视图。 |
| `Areas/Admin/Models` | 此文件夹将包含 `Admin` 区域的模型。 |

尽管每个区域是分开使用的，但许多 MVC 功能依赖于标准的 C# 或 .NET 功能，例如命名空间。为了使区域更易于使用，我做的第一个添加是视图导入文件，它允许我在视图中使用区域中的模型，而无需包含命名空间，并利用标签助手。我在 `Areas/Admin/Views` 文件夹中创建了一个名为 `_ViewImports.cshtml` 的视图导入文件，并添加了清单 16-22 中所示的语句。

```csharp
@using UrlsAndRoutes.Areas.Admin.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```
*清单 16-22：`Areas/Admin/Views` 文件夹中 `_ViewImports.cshtml` 文件的内容*

### 创建区域路由

要利用区域，你必须向 `Startup.cs` 文件添加一个包含 `area` 段变量的路由，如清单 16-23 所示。



```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.AspNetCore.Routing.Constraints;
using Microsoft.AspNetCore.Routing;
using UrlsAndRoutes.Infrastructure;
namespace UrlsAndRoutes {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.Configure(options => {
options.ConstraintMap.Add("weekday", typeof(WeekDayConstraint));
options.LowercaseUrls = true;
options.AppendTrailingSlash = true;
});
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
app.UseDeveloperExceptionPage();
app.UseStatusCodePages();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(
name: "areas",
template: "{area:exists}/{controller=Home}/{action=Index}");
routes.Routes.Add(new LegacyRoute(
app.ApplicationServices,
"/articles/Windows_3.1_Overview.html",
"/old/.NET_1.0_Class_Library"));
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}/{id?}");
routes.MapRoute(
name: "out",
template: "outbound/{controller=Home}/{action=Index}");
});
}
}
}
```

**清单 16-23：在 `UrlsAndRoutes` 文件夹的 `Startup.cs` 文件中为区域添加路由**

`area` 段变量用于匹配针对特定区域中控制器的 URL。我在清单中遵循了标准 URL 模式，但你可以将 `area` 段添加到任何你需要的模式中。支持区域的路由应出现在特异性较低的路由之前，以确保 URL 能被正确匹配。`exists` 约束用于确保请求仅匹配到应用程序中已定义的区域。

### 填充区域

你可以像在 MVC 应用程序的主部分中一样，在区域中创建控制器、视图和模型。为了创建模型，我右键单击了 `Areas/Admin/Models` 文件夹，从弹出菜单中选择“添加 ➤ 类”，并创建了一个名为 `Person.cs` 的类文件，其内容如清单 16-24 所示。

```csharp
namespace UrlsAndRoutes.Areas.Admin.Models {
public class Person {
public string Name { get; set; }
public string City { get; set; }
}
}
```

**清单 16-24：`Areas/Admin/Models` 文件夹中 `Person.cs` 文件的内容**

为了创建控制器，我右键单击了 `Areas/Admin/Controllers` 文件夹，从弹出菜单中选择“添加 ➤ 类”，并创建了一个名为 `HomeController.cs` 的类文件，用于定义清单 16-25 中所示的控制器。

```csharp
using Microsoft.AspNetCore.Mvc;
using UrlsAndRoutes.Areas.Admin.Models;
namespace UrlsAndRoutes.Areas.Admin.Controllers {
[Area("Admin")]
public class HomeController : Controller {
private Person[] data = new Person[] {
new Person { Name = "Alice", City = "London" },
new Person { Name = "Bob", City = "Paris" },
new Person { Name = "Joe", City = "New York" }
};
public ViewResult Index() => View(data);
}
}
```

**清单 16-25：`Areas/Admin/Controllers` 文件夹中 `HomeController.cs` 文件的内容**

新的控制器完全是标准的，除了一点：要将控制器与区域关联，必须将 `Area` 特性应用于该类。

```csharp
...
[Area("Admin")]
public class HomeController : Controller {
...
```

如果没有 `Area` 特性，即使控制器定义在应用程序的主部分中，它们也不属于任何区域。省略 `Area` 特性可能会导致奇怪的结果。这是在使用区域时如果未获得预期结果时首先要检查的事项。

**提示：** 如果你像第 15 章所述使用特性来设置路由，则可以在 `Route` 特性的参数中使用 `[area]` 令牌来引用由 `Area` 特性指定的区域：`[Route("[area]/app/[controller]/actions/[action]/{id:weekday?}")]`。

我添加的最后一项是在 `Areas/Admin/Views/Home` 文件夹中名为 `Index.cshtml` 的 Razor 视图。我使用此文件定义了清单 16-26 中所示的视图。

```html
@model Person[]
@{ Layout = null; }

Areas

NameCity
@foreach (Person p in Model) {
@p.Name@p.City
}
```

**清单 16-26：`Areas/Admin/Views/Home` 文件夹中 `Index.cshtml` 文件的内容**

此视图的模型是一个 `Person` 对象数组。由于我在清单 16-26 中创建的视图导入文件，我无需命名空间即可引用 `Person` 类型。运行应用程序并请求 `/Admin` URL 来测试该区域，将产生如图 16-8 所示的结果。

![A338050_7_En_16_Fig8_HTML.jpg](img/A338050_7_En_16_Fig8_HTML.jpg)

**图 16-8：使用区域**

### 理解区域对 MVC 应用程序的影响

理解区域对应用程序其余部分的影响非常重要。我创建了一个名为 `Admin` 的区域，但应用程序的主部分中也有一个 `Admin` 控制器。在创建区域之前，对 `/Admin` 的请求将定位到应用程序主部分中 `Admin` 控制器的 `Index` 操作；现在它将定位到 `Admin` 区域中 `Home` 控制器的 `Index` 操作（区域根为 `controller` 和 `action` 段变量提供了默认值）。这种变化可能导致意外行为，使用区域的最佳方式是将它们的使用纳入项目的初始控制器命名方案中。如果你必须回头向已建立的应用程序添加区域，则必须仔细考虑对路由的影响。

### 生成指向区域中操作的链接

你无需采取任何特殊步骤来创建指向当前请求所涉及的同一 MVC 区域中操作的链接。MVC 会检测到请求与特定区域相关，并确保出站 URL 生成仅在该区域定义的路由中找到匹配项。例如，清单 16-27 显示了在 `Areas/Admin/Views/Home` 文件夹的 `Index.cshtml` 文件中添加了一个 `a` 元素。

```html
@model Person[]
@{ Layout = null; }

Areas

NameCity
@foreach (Person p in Model) {
@p.Name@p.City
}

Link
```

**清单 16-27：在 `Areas/Admin/Views/Home` 文件夹的 `Index.cshtml` 文件中添加锚点**

如果你运行应用程序并请求 `/admin` URL，你将看到响应包含以下元素：

```html
Link
```

路由系统已选择区域路由来生成出站链接，并考虑了 `controller` 和 `action` 段变量可用的默认值。

你必须为路由系统提供 `area` 段的值，才能创建指向不同区域或应用程序主部分中操作的链接，如清单 16-28 所示。

```html
@model Person[]
@{ Layout = null; }

Areas

NameCity
@foreach (Person p in Model) {
@p.Name@p.City
}

Link
Link
```

**清单 16-28：在 `Areas/Admin/Views/Home` 文件夹的 `Index.cshtml` 文件中定位不同区域**

`asp-route-area` 特性设置了区域段变量的值。在此例中，该特性被设置为空字符串，指定了应用程序的主部分，并生成了以下 HTML 元素：

```html
Link
```

如果你的控制器中有多个区域并希望路由到它们，请使用区域名称代替空字符串。

## URL 架构最佳实践



经过这一切，您可能会疑惑该从何处着手设计自己的 URL 方案。您可以直接接受默认方案，但花些心思设计自己的方案会带来诸多好处。近年来，应用程序 URL 的设计越来越受到重视，并涌现出一些重要的设计原则。遵循这些设计模式，您将提升应用程序的可用性、兼容性以及搜索引擎排名。

### 让 URL 简洁且人性化

用户会注意到您应用程序中的 URL。回想一下您上次试图向他人发送亚马逊 URL 的经历。以下是本书早期版本的 URL：

[`https://www.amazon.com/Pro-ASP-NET-Core-ADAM-FREEMAN/dp/1484203984`](https://www.amazon.com/Pro-ASP-NET-Core-ADAM-FREEMAN/dp/1484203984)

通过电子邮件发送这样的 URL 已经够糟糕了，但试着在电话里念出来试试。我最近需要这样做时，最终只能报出 ISBN 号码，让打电话的人自己去查。如果能通过像下面这样的 URL 访问这本书，那就太好了：

[`http://www.amazon.com/books/pro-aspnet-mvc6-framework`](http://www.amazon.com/books/pro-aspnet-mvc6-framework)

这种 URL 我可以在电话里念出来，而且看起来不像是在写邮件时不小心按到了键盘。

> **注意**  
> 需要说明的是，我对亚马逊怀有最高的敬意，它销售我的书籍数量超过其他所有渠道的总和。我确信亚马逊团队的每一位成员都是极其聪明和优秀的人。他们绝不会因为诸如批评其 URL 格式这样的小事而停止销售我的书。我爱亚马逊。我崇拜亚马逊。我只是希望他们能修复一下 URL。

以下是创建友好 URL 的一些简单指南：

-   设计 URL 来描述其内容，而不是应用程序的实现细节。使用 `/Articles/AnnualReport` 而不是 `/Website_v2/CachedContentServer/FromCache/AnnualReport`。
-   优先使用内容标题而非 ID 编号。使用 `/Articles/AnnualReport` 而不是 `/Articles/2392`。如果必须使用 ID 编号（以区分标题相同的项目，或避免通过标题查找项目所需的额外数据库查询），则同时使用两者（`/Articles/2392/AnnualReport`）。虽然输入时间更长，但对人类来说更有意义，并能提升搜索引擎排名。您的应用程序可以忽略标题，直接显示与该 ID 匹配的项目。
-   不要为 HTML 页面使用文件扩展名（例如 `.aspx` 或 `.mvc`），但可以为特定文件类型（如 `.jpg`、`.pdf` 和 `.zip`）使用扩展名。如果您正确设置了 MIME 类型，Web 浏览器并不关心文件扩展名，但用户仍然期望 PDF 文件以 `.pdf` 结尾。
-   创建层次结构感（例如 `/Products/Menswear/Shirts/Red`），以便访问者能猜出父类别的 URL。
-   不区分大小写（用户可能需要从打印页面上输入 URL）。ASP.NET Core 路由系统默认不区分大小写。
-   避免使用符号、代码和字符序列。如果需要单词分隔符，请使用连字符（如 `/my-great-article`）。下划线不友好，URL 编码的空格则显得怪异（`/my+great+article`）或令人反感（`/my%20great%20article`）。
-   不要更改 URL。失效链接等于业务损失。当您确实需要更改 URL 时，应尽可能长时间地通过重定向支持旧的 URL 方案。
-   保持一致性。在整个应用程序中采用统一的 URL 格式。

URL 应该简短、易于输入、可编辑（人类可编辑）、持久，并能直观地展示网站结构。可用性专家 Jakob Nielsen 在 [`www.useit.com/alertbox/990321.html`](http://www.useit.com/alertbox/990321.html) 上对此主题进行了详细阐述。万维网发明者 Tim Berners-Lee 也提供了类似建议（参见 [`www.w3.org/Provider/Style/URI`](http://www.w3.org/Provider/Style/URI)）。

### GET 与 POST：选择正确的方法

经验法则是：`GET` 请求应用于所有只读信息检索，而 `POST` 请求应用于任何改变应用程序状态的操作。从标准合规性角度来看，`GET` 请求用于安全交互（除信息检索外无副作用），`POST` 请求用于不安全交互（做出决定或更改某些内容）。这些约定由万维网联盟（W3C）制定，详见 [`www.w3.org/Protocols/rfc2616/rfc2616-sec9.html`](http://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html)。

`GET` 请求是可寻址的：所有信息都包含在 URL 中，因此可以对这些地址进行书签标记和链接。

不要将 `GET` 请求用于改变状态的操作。许多 Web 开发者在 2005 年 Google Web Accelerator 公开发布时，通过惨痛教训学到了这一点。该应用程序会预取每个页面链接的所有内容，这在 HTTP 中是合法的，因为 `GET` 请求应该是安全的。不幸的是，许多 Web 开发者忽略了 HTTP 约定，在应用程序中放置了简单的“删除项目”或“添加到购物车”链接。混乱随之而来。

有一家公司认为其内容管理系统遭到了反复的恶意攻击，因为他们所有的内容不断被删除。该公司后来发现，是一个搜索引擎爬虫访问了一个管理页面的 URL，并爬取了所有删除链接。身份验证或许能保护您免受此类攻击，但无法保护您免受网络加速器的影响。

## 总结

在本章中，我向您展示了路由系统的高级特性，演示了如何生成出站链接和 URL，以及如何自定义路由系统。在此过程中，我介绍了区域的概念，并阐述了我对如何创建有用且有意义的 URL 方案的看法。在下一章中，我将转向控制器和操作，它们是 ASP.NET Core MVC 的核心。我将详细解释它们的工作原理，并向您展示如何使用它们来为应用程序获得最佳效果。

## 17. 控制器与操作

发送到应用程序的每个请求都由一个控制器处理。在 ASP.NET Core MVC 中，控制器是包含处理请求所需逻辑的 .NET 类。在第 3 章中，我解释了控制器的角色是封装应用程序逻辑。这意味着控制器负责处理传入请求、对领域模型执行操作以及选择要呈现给用户的视图。

只要不越界进入模型和视图的职责范围，控制器可以以任何它认为合适的方式处理请求。这意味着控制器不包含或存储数据，也不生成用户界面。

在本章中，我将向您展示控制器是如何实现的，以及您可以使用控制器的不同方式来接收和生成输出。表 17-1 将控制器置于上下文中。

**表 17-1. 将控制器置于上下文中**

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 控制器包含接收请求、更新应用程序状态或模型以及选择将发送给客户端的响应的逻辑。 |
| 它们为什么有用？ | 控制器是 MVC 项目的核心，包含 Web 应用程序的领域逻辑。 |



## 它们是如何使用的？

控制器是 C#类，其公共方法被调用来处理 HTTP 请求。方法可以直接负责生成对客户端的响应，但更常见的做法是返回一个操作结果，告知 MVC 应如何准备响应。

## 是否存在陷阱或限制？

当你刚开始接触 MVC 开发时，很容易创建包含更适合模型或视图的功能的控制器。一个更具体的问题是，任何名称以`Controller`结尾的公共类都会被 MVC 假定为控制器；这意味着有可能在并非意图作为控制器的类中意外处理 HTTP 请求。

## 是否有替代方案？

没有，控制器是 MVC 应用程序的核心部分。

表 17-2 总结了本章内容。

**表 17-2. 章节总结**

| 问题 | 解决方案 | 代码清单 |
| --- | --- | --- |
| 定义一个控制器 | 创建一个名称以`Controller`结尾的公共类，或从`Controller`类派生 | 7–9 |
| 获取 HTTP 请求的详细信息 | 使用上下文对象或定义操作方法参数 | 10–13 |
| 从操作方法生成结果 | 直接操作结果上下文对象或创建操作结果对象 | 14–16 |
| 生成 HTML 结果 | 创建一个视图结果 | 17–24 |
| 重定向客户端 | 创建一个重定向结果 | 25–30 |
| 向客户端返回内容 | 创建一个内容结果 | 31–35 |
| 返回 HTTP 状态码 | 创建一个 HTTP 结果 | 36–37 |

### 准备示例项目

在本章中，我使用了 ASP.NET Core Web 应用程序（.NET Core）模板创建了一个名为`ControllersAndActions`的空项目。在代码清单 17-1 中，我向`Startup`类添加了语句以启用 MVC 框架和其他中间件组件。

**注意：** 本章包含关键功能的单元测试。为简洁起见，我没有在创建示例项目的说明中包含单元测试项目。你可以按照第 7 章所述的过程创建测试项目，或从本书的 GitHub 仓库（[`github.com/apress/pro-asp.net-core-mvc-2`](https://github.com/apress/pro-asp.net-core-mvc-2)）下载该项目。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;

namespace ControllersAndActions {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
            services.AddMemoryCache();
            services.AddSession();
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseSession();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

**代码清单 17-1.** 在`ControllersAndActions`文件夹的`Startup.cs`文件中添加 MVC 和其他中间件

`AddMemoryCache`和`AddSession`方法创建了会话管理所需的服务。`UseSession`方法向管道中添加了一个中间件组件，该组件将会话数据与请求关联，并向响应中添加 Cookie 以确保未来请求可被识别。`UseSession`方法必须在`UseMvc`方法之前调用，以便会话组件能在请求到达 MVC 中间件之前拦截请求，并在响应生成后修改它们。其他方法设置了我曾在第 14 章中描述的标准包。

## 准备视图

本章的重点是控制器及其操作方法，我将在本章中定义多个控制器类。为此，我将定义一些视图来帮助演示它们的工作原理。我在本节中创建的视图定义在`Views/Shared`文件夹中，以便我可以在本章稍后创建的任何控制器中使用它们。我创建了`Views/Shared`文件夹，在其中添加了一个名为`Result.cshtml`的 Razor 视图文件，并应用了代码清单 17-2 中所示的标记。

```
@model string
@{ Layout = null; }

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>控制器与操作</title>
</head>
<body>
    <h1>控制器与操作</h1>
    <div>模型数据: @Model</div>
</body>
</html>
```

**代码清单 17-2.** `Views/Shared`文件夹中`Result.cshtml`文件的内容

该视图的模型是一个`string`，这将允许我显示简单的消息。接下来，我还在`Views/Shared`文件夹中创建了一个名为`DictionaryResult.cshtml`的文件，并添加了代码清单 17-3 中所示的标记。该视图的模型是一个字典，用于显示比前一个视图更复杂的数据。

```
@model IDictionary<string, string>
@{ Layout = null; }

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>控制器与操作</title>
</head>
<body>
    <h1>控制器与操作</h1>
    <table>
        <thead>
            <tr><th>名称</th><th>值</th></tr>
        </thead>
        <tbody>
            @foreach (string key in Model.Keys) {
                <tr><td>@key</td><td>@Model[key]</td></tr>
            }
        </tbody>
    </table>
</body>
</html>
```

**代码清单 17-3.** `Views/Shared`文件夹中`DictionaryResult.cshtml`文件的内容

接下来，我还在`Views/Shared`文件夹中创建了一个名为`SimpleForm.cshtml`的文件，并用它定义了代码清单 17-4 中所示的视图。顾名思义，该视图包含一个简单的 HTML 表单，用于收集用户数据。

```
@{ Layout = null; }

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>控制器与操作</title>
</head>
<body>
    <h1>控制器与操作</h1>
    <form method="post" asp-action="ReceiveForm">
        <p>
            <label for="name">姓名:</label>
            <input type="text" name="name" />
        </p>
        <p>
            <label for="city">城市:</label>
            <input type="text" name="city" />
        </p>
        <button type="submit">提交</button>
    </form>
</body>
</html>
```

**代码清单 17-4.** `Views/Shared`文件夹中`SimpleForm.cshtml`文件的内容

这些视图使用内置的标签助手从路由系统生成 URL。为了启用标签助手，我在`Views`文件夹中创建了一个名为`_ViewImports.cshtml`的视图导入文件，并添加了代码清单 17-5 中所示的表达式。

```
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

**代码清单 17-5.** `Views`文件夹中`_ViewImports.cshtml`文件的内容

我在`Views/Shared`文件夹中创建的视图都依赖于 Bootstrap CSS 包。为了将 Bootstrap 添加到项目中，我使用了 Bower 配置文件模板创建了`bower.json`文件，并添加了代码清单 17-6 中所示的包。

```
{
  "name": "asp.net",
  "private": true,
  "dependencies": {
    "bootstrap": "4.0.0-alpha.6"
  }
}
```

**代码清单 17-6.** 在`ControllersAndActions`文件夹的`bower.json`文件中添加包

## 理解控制器

控制器是 C#类，其公共方法（称为操作或操作方法）负责处理 HTTP 请求并准备返回给客户端的响应。MVC 使用路由系统（在第 15 章和第 16 章中描述）来确定需要处理请求的控制器类和操作方法。MVC 创建控制器类的新实例，调用操作方法，并使用该方法的结果生成对客户端的响应。

MVC 为操作方法提供上下文数据，以便它们能够确定如何处理请求。可用的上下文数据范围很广，描述了当前请求、正在准备的响应、路由系统提取的数据以及用户身份详细信息的所有方面。

当 MVC 调用操作方法时，该方法的响应描述了应发送给客户端的响应。最常见的响应类型是通过渲染 Razor 视图创建的，因此操作方法使用其响应来告知 MVC 使用哪个视图以及应提供哪些视图模型数据。但还有其他类型的响应可用，操作方法可以执行从请求 MVC 向客户端发送 HTTP 重定向到发送复杂数据对象的各种操作。



这意味着理解控制器需要掌握三个关键功能领域。首先是理解如何定义控制器，以便 MVC 能利用它们处理请求。控制器只是 C# 类，但创建它们的方式有多种，理解其中的差异至关重要。我将在“创建控制器”一节中解释控制器的定义方式。

其次，理解 MVC 如何为操作方法提供上下文数据也很重要。获取所需的上下文数据对于高效的 Web 应用开发至关重要，而 MVC 通过定义一组用于描述操作方法所需一切内容的类，使这一过程变得简单。我将在“接收上下文数据”一节中解释 MVC 如何描述请求和响应。

最后，理解操作方法如何生成响应同样重要。操作方法通常无需自行生成 HTTP 响应，你需要知道如何指示 MVC 生成你所需的响应，我将在“生成响应”一节中对此进行说明。

## 创建控制器

到目前为止，你几乎在所有章节中都看到了控制器的使用。现在，是时候退一步，深入幕后了解它们是如何定义的了。在接下来的小节中，我将描述创建控制器的不同方式，并解释它们之间的差异。

#### 创建 POCO 控制器

MVC 遵循“约定优于配置”的原则，这意味着 MVC 应用中的控制器是自动发现的，而非在配置文件中定义。基本的发现过程很简单：任何名称以 `Controller` 结尾的 `public` 类都是控制器，它定义的任何 `public` 方法都是操作方法。为了演示其工作原理，我在项目中添加了一个 `Controllers` 文件夹，并在其中添加了一个名为 `PocoController.cs` 的类文件，用于定义清单 17-7 中所示的类。

**提示**

虽然约定是将控制器放在 `Controllers` 文件夹中，但你可以将它们放在项目的任何位置，MVC 仍然能找到它们。

```
namespace ControllersAndActions.Controllers {
public class PocoController {
public string Index() => "This is a POCO controller";
}
}
清单 17-7.
Controllers 文件夹中 PocoController.cs 文件的内容
```

`PocoController` 类符合 MVC 寻找控制器的简单标准。它定义了一个名为 `Index` 的 `public` 方法，该方法将用作操作方法，并返回一个 `string`。

`PocoController` 类是 POCO 控制器的一个示例，其中 POCO 代表“普通旧式 CLR 对象”，指的是该控制器使用标准的 .NET 功能实现，而不直接依赖于 ASP.NET Core MVC 提供的 API。

要测试 POCO 控制器，请启动应用程序并请求 URL `/Poco/Index`。路由系统将使用默认 URL 模式匹配该请求，并将其定向到 `PocoController` 类的 `Index` 方法，产生如图 17-1 所示的结果。

![A338050_7_En_17_Fig1_HTML.jpg](img/A338050_7_En_17_Fig1_HTML.jpg)

图 17-1. 使用 POCO 控制器

#### 使用属性调整控制器识别

对 POCO 控制器的支持并不总能按你的意愿工作。一个常见的问题是，MVC 会将为单元测试创建的假类识别为控制器。避免此问题的最简单方法是注意类的命名，避免使用像 `FakeController` 这样的名称。如果这不可行，你可以将 `Microsoft.AspNetCore.Mvc` 命名空间中定义的 `NonController` 属性应用于某个类，以告知 MVC 它不是控制器。还有一个 `NonAction` 属性可以应用于方法，以阻止它们被用作操作方法。

在某些项目中，你可能无法对应该用作 POCO 控制器的类遵循命名约定。你可以通过应用 `Controller` 属性（同样定义在 `Microsoft.AspNetCore.Mvc` 命名空间中）来告知 MVC 某个类是控制器，即使它不符合 POCO 选择标准。

#### 使用 MVC 控制器 API

`PocoController` 类很好地演示了 MVC 识别控制器的方式以及控制器可以多么简单。但是，纯粹的 POCO 控制器（不依赖于 `Microsoft.AspnetCore` 命名空间）并不是特别有用，因为它们无法访问 MVC 为处理请求提供的功能。

可以通过创建 `Microsoft.AspnetCore` 命名空间中类的新实例来访问 MVC API 的某些部分。举个简单的例子，POCO 类可以通过从其操作方法返回一个 `ViewResult` 对象来请求 MVC 渲染 Razor 视图，如清单 17-8 所示。（我将在“生成响应”一节中回过头来讨论 `ViewResult` 类。）

```
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
namespace ControllersAndActions.Controllers {
public class PocoController {
public ViewResult Index() => new ViewResult() {
ViewName = "Result",
ViewData = new ViewDataDictionary(
new EmptyModelMetadataProvider(),
new ModelStateDictionary()) {
Model = $"This is a POCO controller"
}
};
}
}
清单 17-8.
在 Controllers 文件夹的 PocoController.cs 文件中使用 ASP.NET API
```

这不再是一个纯粹的 POCO 控制器，因为它直接依赖于 MVC API。但抛开纯粹性不谈，它比之前的示例有用得多，因为它请求 MVC 渲染一个 Razor 视图。不幸的是，代码很复杂。要创建一个 `ViewResult` 对象，我需要创建 `ViewDataDictionary`、`EmptyModelMetadataProvider` 和 `ModelStateDictionary` 对象，这需要访问三个不同的命名空间。（我将在后续章节中描述这些类型所涉及的功能。）这个示例的重点是演示即使结果有些混乱，也可以直接访问 MVC 提供的功能。

清单中的更改使用一个 `string` 作为视图模型来渲染 `Result.cshtml` 视图。如果你运行应用程序并请求 `/Poco/Index` URL，你将看到如图 17-2 所示的响应。

![A338050_7_En_17_Fig2_HTML.jpg](img/A338050_7_En_17_Fig2_HTML.jpg)

图 17-2. 直接使用 MVC API

#### 使用 Controller 基类

前面的示例展示了如何从 POCO 控制器开始，并在此基础上构建以访问 MVC 功能。这种方法揭示了 MVC 的工作原理，如果你发现自己无意中创建了控制器，这些知识会很有用，但 POCO 控制器编写、阅读和维护起来都很麻烦。

创建控制器的一种更简单的方法是让类派生自 `Microsoft.AspNetCore.Mvc.Controller` 类，该类定义的方法和属性能够以更简洁、更有用的方式提供对 MVC 功能的访问。为了演示，我在 `Controllers` 文件夹中添加了一个名为 `DerivedController.cs` 的类文件，并用它定义了清单 17-9 中所示的控制器。

```
using Microsoft.AspNetCore.Mvc;
namespace ControllersAndActions.Controllers {
public class DerivedController : Controller {
public ViewResult Index() =>
View("Result", $"This is a derived controller");
}
}
清单 17-9.
在 Controllers 文件夹的 DerivedController.cs 文件中从 Controller 类派生
```

如果你运行应用程序并请求 `/Derived/Index` URL，你将看到如图 17-3 所示的结果。

![A338050_7_En_17_Fig3_HTML.jpg](img/A338050_7_En_17_Fig3_HTML.jpg)

图 17-3. 使用 Controller 基类



### 清单 17-9 中的控制器与清单 17-8 中的控制器功能相同（它要求 MVC 使用`string`视图模型渲染一个视图），但使用`Controller`基类意味着可以更简单地实现结果。

关键变化在于，我可以使用`View`方法创建渲染 Razor 视图所需的`ViewResult`对象，而不必在操作方法中直接实例化它（及其所需的其他类型）。`View`方法继承自`Controller`基类，`ViewResult`对象的创建方式仍然相同，只是代码不再杂乱地堆砌在操作方法中。从`Controller`类派生并不会改变控制器的运作方式；它只是简化了你为完成常见任务而编写的代码。

**注意**

MVC 会为每个需要处理的请求创建一个新的控制器类实例。这意味着你无需同步对操作方法或实例属性及字段的访问。共享对象（包括数据库和单例服务，我将在第 18 章中描述）可以并发使用，并且必须相应地编写代码。

### 接收上下文数据

无论你如何定义控制器，它们很少孤立存在，通常需要访问来自传入请求的数据，例如查询字符串值、表单值以及路由系统从 URL 解析的参数，这些统称为上下文数据。访问上下文数据主要有三种方式。

*   从一组上下文对象中提取数据
*   将数据作为操作方法的参数接收
*   显式调用框架的模型绑定功能

在这里，我将探讨为操作方法获取输入的方法，重点介绍使用上下文对象和操作方法参数。我将在第 26 章中介绍模型绑定。

### 从上下文对象获取数据

使用`Controller`基类创建控制器的主要优势之一是方便地访问一组上下文对象，这些对象描述了当前请求、正在准备的响应以及应用程序的状态。在表 17-3 中，我描述了最有用的`Controller`上下文属性。

**表 17-3. 用于上下文数据的有用控制器类属性**

| 名称 | 描述 |
| --- | --- |
| `Request` | 此属性返回一个`HttpRequest`对象，描述从客户端接收到的请求，如表 17-4 所述。 |
| `Response` | 此属性返回一个`HttpResponse`对象，用于创建对客户端的响应，如表 17-7 所述。 |
| `HttpContext` | 此属性返回一个`HttpContext`对象，它是其他属性（如`Request`和`Response`）返回的许多对象的来源。它还提供有关可用 HTTP 功能的信息，并允许访问 Web 套接字等底层功能。 |
| `RouteData` | 此属性返回路由系统在匹配请求时生成的`RouteData`对象，如第 15 章和第 16 章所述。 |
| `ModelState` | 此属性返回一个`ModelStateDictionary`对象，用于验证客户端发送的数据，如第 27 章所述。 |
| `User` | 此属性返回一个`ClaimsPrincipal`对象，描述发出请求的用户，如第 29 章和第 30 章所述。 |

许多控制器的编写无需使用表 17-3 中所示的属性，因为上下文数据也可以通过我在后续章节中描述的功能获得，这些功能更符合 MVC 开发风格。例如，大多数控制器不需要使用`Request`属性来获取正在处理的 HTTP 请求的详细信息，因为相同的信息可以通过我在第 26 章中描述的模型绑定过程获得。

但理解和使用上下文对象仍然很有用，并且它们对调试很有帮助。在清单 17-10 中，我使用了`Request`属性来访问 HTTP 请求中的标头。

```
using Microsoft.AspNetCore.Mvc;
using System.Linq;
namespace ControllersAndActions.Controllers {
public class DerivedController : Controller {
public ViewResult Index() =>
View("Result", $"这是一个派生控制器");
public ViewResult Headers() => View("DictionaryResult",
Request.Headers.ToDictionary(kvp => kvp.Key,
kvp => kvp.Value.First()));
}
}
```

**清单 17-10. 在 Controllers 文件夹的 DerivedController.cs 文件中使用上下文数据**

使用上下文对象意味着要遍历一系列不同的类型和命名空间。我在清单中用于获取 HTTP 请求上下文数据的`Controller.Request`属性返回一个`HttpRequest`对象。表 17-4 描述了在编写控制器时最有用的`HttpRequest`属性。

**表 17-4. 常用的 HttpRequest 属性**

| 名称 | 描述 |
| --- | --- |
| `Path` | 此属性返回请求 URL 的路径部分。 |
| `QueryString` | 此属性返回请求 URL 的查询字符串部分。 |
| `Headers` | 此属性返回一个按名称索引的请求标头字典。 |
| `Body` | 此属性返回一个可用于读取请求正文的流。 |
| `Form` | 此属性返回一个按名称索引的请求表单数据字典。 |
| `Cookies` | 此属性返回一个按名称索引的请求 Cookie 字典。 |

我使用了`Request.Headers`属性来获取标头字典，并使用 LINQ 进行处理。

```
...
View("DictionaryResult", Request.Headers.ToDictionary(kvp => kvp.Key,      kvp => kvp.Value.First()));
...
```

`Request.Headers`属性返回的字典使用`StringValues`结构存储每个标头的值，该结构在 ASP.NET 中用于表示字符串值序列。HTTP 客户端可以为 HTTP 标头发送多个值，但我只想显示第一个值。我使用 LINQ 的`ToDictionary`方法为每个标头接收一个`KeyValuePair<string, StringValues>`对象，并选择了第一个值。结果是一个包含`string`值的字典，可以由`DictionaryResult`视图显示。如果你运行应用程序并请求`/Derived/Headers` URL，你将看到类似于图 17-4 所示的输出。（标头集及其值将根据你使用的浏览器而有所不同。）

![A338050_7_En_17_Fig4_HTML.jpg](img/A338050_7_En_17_Fig4_HTML.jpg)

**图 17-4. 显示上下文数据**

### 在 POCO 控制器中获取上下文数据

即使在常规项目中不是特别有用，POCO 控制器也让我们得以窥探幕后，了解 MVC 是如何运作的。在 POCO 控制器中获取上下文数据是一个问题，因为你不能直接实例化自己的`HttpRequest`或`HttpResponse`对象；你需要的是由 ASP.NET 创建并由所有中间件组件在请求处理过程中更新其数据字段的对象。



## 获取上下文数据

要获取上下文数据，POCO 控制器必须请求 MVC 提供它。在清单 17-11 中，我更新了`PocoController`类，添加了一个显示 HTTP 请求头部的操作方法。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using System.Linq;

namespace ControllersAndActions.Controllers {
    public class PocoController {
        [ControllerContext]
        public ControllerContext ControllerContext { get; set; }

        public ViewResult Index() => new ViewResult() {
            ViewName = "Result",
            ViewData = new ViewDataDictionary(new EmptyModelMetadataProvider(),
                new ModelStateDictionary()) {
                Model = $"This is a POCO controller"
            }
        };

        public ViewResult Headers() =>
            new ViewResult() {
                ViewName = "DictionaryResult",
                ViewData = new ViewDataDictionary(
                    new EmptyModelMetadataProvider(),
                    new ModelStateDictionary()) {
                    Model = ControllerContext.HttpContext.Request.Headers
                        .ToDictionary(kvp => kvp.Key, kvp => kvp.Value.First())
                }
            };
    }
}
```
*清单 17-11：在 Controllers 文件夹的 PocoController.cs 文件中显示上下文数据*

为了获取上下文数据，我定义了一个名为`ControllerContext`的属性，其类型为`ControllerContext`，并且该属性已使用同样名为`ControllerContext`的特性进行了装饰。

有必要解析一下`ControllerContext`这个术语的三种不同用法。首先，`ControllerContext`类（定义在`Microsoft.AspNetCore.Mvc`命名空间中）是一个将所有控制器操作方法所需的上下文对象汇集在一起的类，它使用了表 17-5 中描述的属性。

**表 17-5：最重要的 ControllerContext 属性**

| 名称 | 描述 |
| --- | --- |
| `ActionDescriptor` | 该属性返回一个`ActionDescriptor`对象，用于描述操作方法。 |
| `HttpContext` | 该属性返回一个`HttpContext`对象，提供 HTTP 请求和将要返回的 HTTP 响应的详细信息。详情请参见表 17-6。 |
| `ModelState` | 该属性返回一个`ModelStateDictionary`对象，用于验证客户端发送的数据，如第 27 章所述。 |
| `RouteData` | 该属性返回一个`RouteData`对象，描述路由系统处理请求的方式，如第 15 章所述。 |

HTTP 相关数据通过`ControllerContext.HttpContext`属性访问，该属性返回一个`Microsoft.AspNetCore.Http.HttpContext`对象。`HttpContext`类整合了多个描述请求不同方面的对象，可通过表 17-6 中所示的属性进行访问。

**表 17-6：常用的 HttpContext 属性**

| 名称 | 描述 |
| --- | --- |
| `Connection` | 该属性返回一个`ConnectionInfo`对象，描述与客户端的底层连接。 |
| `Request` | 该属性返回一个`HttpRequest`对象，描述从客户端接收到的 HTTP 请求，如本章前面所述。 |
| `Response` | 该属性返回一个`HttpResponse`对象，用于创建将返回给客户端的响应，如“生成响应”部分所述。 |
| `Session` | 该属性返回一个`ISession`对象，描述与该请求关联的会话。 |
| `User` | 该属性返回一个`ClaimsPrincipal`对象，描述与请求关联的用户，如第 28 章所述。 |

`ControllerContext`特性用于装饰清单 17-11 中的属性，并告知 MVC 使用一个描述当前请求的`ControllerContext`对象来设置该属性值。这使用了一种称为依赖注入的技术，我将在第 18 章中描述。MVC 将在使用操作方法处理请求之前，使用此属性向控制器提供上下文数据。

最后，`ControllerContext`这个术语的第三种用法是作为属性的名称。你可以在自己的 POCO 控制器中使用任何合法的 C# 属性名称，但我选择这个名称是因为它是`Controller`类所使用的名称。在幕后，`Controller`类依赖同一个`ControllerContext`类来获取其上下文数据，并且该类也使用了相同的`ControllerContext`特性进行装饰。我在表 17-3 中描述的所有`Controller`属性，都只是直接使用`ControllerContext`属性的一种更方便、更简洁的替代方式，而这正是`Controller`类提供的属性所做的事情。例如，以下是`Controller`类中`HttpContext`属性的定义：

```csharp
...
public HttpContext HttpContext {
    get {
        return ControllerContext.HttpContext;
    }
}
...
```

`HttpContext`属性只是获取`ControllerContext.HttpContext`属性值的一种更方便的方式。`Controller`基类中没有什么魔法：它之所以能产生更简单、更清晰的控制器，是因为它将常见任务整合到了便捷的方法和属性中，如果你需要，完全可以在 POCO 控制器中自行重新创建所有这些功能。当你深入研究细节时，ASP.NET Core MVC 中的许多功能都出奇地简单，并没有什么特殊技巧——只有经过精心设计的一组 NuGet 包提供的深思熟虑的功能。如果你有时间，我建议你通过从 [`http://github.com/aspnet`](http://github.com/aspnet) 下载 MVC 源代码并自行探索来确认这一点。

### 使用操作方法参数

某些上下文数据也可以通过操作方法参数接收，这可以产生更自然、更优雅的代码。一个常见的例子是当操作方法需要接收用户提交的表单数据值时。为了进行比较，我将演示如何通过上下文对象获取表单数据，然后通过操作方法参数获取。

表单数据值通过`Controller`类的`Request.Form`属性访问。为了演示，我添加了一个名为`HomeController.cs`的类文件，并用它来定义清单 17-12 中所示的派生控制器。

```csharp
using Microsoft.AspNetCore.Mvc;

namespace ControllersAndActions.Controllers {
    public class HomeController : Controller {
        public ViewResult Index() => View("SimpleForm");

        public ViewResult ReceiveForm() {
            var name = Request.Form["name"];
            var city = Request.Form["city"];
            return View("Result", $"{name} lives in {city}");
        }
    }
}
```
*清单 17-12：Controllers 文件夹中 HomeController.cs 文件的内容*

此控制器中的`Index`操作方法渲染了我在本章开头在`Views/Shared`文件夹中创建的`SimpleForm`视图。值得关注的是`ReceiveForm`方法，因为它使用`HttpRequest`上下文对象从请求中获取表单数据值。

如表 17-4 所述，`HttpRequest`类定义的`Form`属性返回一个包含表单数据值的集合，该集合以关联的 HTML 元素的名称作为索引。`SimpleForm`视图中包含两个`input`元素（`name`和`city`），我从上下文对象中提取它们的值，并用它们创建一个字符串，然后将该字符串作为模型传递给`Result`视图。



如果您运行应用程序并请求 `/Home` URL，将会看到一个表单。填写字段并点击提交按钮后，浏览器会将表单数据作为 HTTP `POST` 请求的一部分发送，该请求将由 `ReceiveForm` 方法处理，生成如图 17-5 所示的结果。

![A338050_7_En_17_Fig5_HTML.jpg](img/A338050_7_En_17_Fig5_HTML.jpg)

图 17-5. 从上下文对象获取表单数据

清单 17-12 中展示的方法运行良好，但还有一种更优雅的替代方案。操作方法可以定义参数，MVC 使用这些参数将上下文数据传递给控制器，包括 HTTP 请求的详细信息。这比直接从上下文对象中提取数据更简洁，并且生成的操作方法更易于阅读。要接收表单数据，请在操作方法上声明参数，其名称与表单数据值相对应，如清单 17-13 所示。

```
using Microsoft.AspNetCore.Mvc;
namespace ControllersAndActions.Controllers {
public class HomeController : Controller {
public ViewResult Index() => View("SimpleForm");
public ViewResult ReceiveForm(string name, string city)
=> View("Result", $"{name} lives in {city}");
}
}
清单 17-13.
在 Controllers 文件夹的 HomeController.cs 文件中将上下文数据作为参数接收
```

修改后的操作方法产生相同的结果，但代码更易于阅读和理解。MVC 将通过自动检查上下文对象（包括 `Request.QueryString`、`Request.Form` 和 `RouteData.Values`）来为操作方法参数提供值。参数名称不区分大小写，例如，名为 `city` 的操作方法参数可以从 `Request.Form["City"]` 的值中填充。这种方法还使得操作方法更易于进行单元测试，因为操作方法所操作的值作为常规 C# 参数接收，无需模拟上下文对象。

## 生成响应

操作方法完成请求处理后，需要生成一个响应。操作方法有多种可用于生成输出的功能，我将在后续章节中介绍。

### 使用上下文对象生成响应

生成输出的最低级方式是使用 `HttpResponse` 上下文对象，这是 ASP.NET Core 提供对将发送给客户端的 HTTP 响应进行访问的方式。表 17-7 描述了 `HttpResponse` 类提供的基本功能，该类定义在 `Microsoft.AspNetCore.Http` 命名空间中。

表 17-7. 常用的 HttpResponse 属性

| 名称 | 描述 |
| --- | --- |
| `StatusCode` | 此属性用于设置响应的 HTTP 状态码。 |
| `ContentType` | 此属性用于设置响应的 `Content-Type` 标头。 |
| `Headers` | 此属性返回一个字典，包含将包含在响应中的 HTTP 标头。 |
| `Cookies` | 此属性返回一个集合，用于向响应添加 Cookie。 |
| `Body` | 此属性返回一个 `System.IO.Stream` 对象，用于写入响应的正文数据。 |

在清单 17-14 中，我更新了 `Home` 控制器，使其 `ReceivedForm` 操作使用 `Controller.Request` 属性返回的 `HttpResponse` 对象生成响应。

```
using Microsoft.AspNetCore.Mvc;
using System.Text;
namespace ControllersAndActions.Controllers {
public class HomeController : Controller {
public ViewResult Index() => View("SimpleForm");
public void ReceiveForm(string name, string city) {
Response.StatusCode = 200;
Response.ContentType = "text/html";
byte[] content = Encoding.ASCII
.GetBytes($"{name} lives in {city}");
Response.Body.WriteAsync(content, 0, content.Length);
}
}
}
清单 17-14.
在 Controllers 文件夹的 HomeController.cs 文件中生成响应
```

这是一种糟糕的生成响应方式，因为它使用 C# 字符串在操作方法中硬编码 HTML，这容易出错且难以进行单元测试。但它确实为理解响应如何在幕后创建提供了一个起点。

有比直接使用 `HttpResponse` 对象更好的替代方案。MVC 在低级响应之上构建了一个更有用的功能，该功能是控制器工作的核心：操作结果。

### 理解操作结果

MVC 使用操作结果将陈述意图与执行意图分离开来。一旦掌握，这个概念很简单，但一开始可能需要一些时间来理解这种方法，因为其中涉及一些间接性。

操作方法不是直接使用 `HttpResponse` 对象，而是返回一个实现 `Microsoft.AspNetCore.Mvc` 命名空间中 `IActionResult` 接口的对象。`IActionResult` 对象（称为操作结果）描述了控制器的响应应该是什么，例如渲染视图或将客户端重定向到另一个 URL。但是——这就是间接性所在——您不会直接生成响应。相反，MVC 会处理操作结果来为您生成结果。

**注意**

操作结果系统是命令模式的一个示例。这种模式描述了您存储和传递描述要执行操作的对象的情况。有关更多详细信息，请参阅 [`http://en.wikipedia.org/wiki/Command_pattern`](http://en.wikipedia.org/wiki/Command_pattern)。

以下是 MVC 源代码中 `IActionResult` 接口的定义：

```
using System.Threading.Tasks;
namespace Microsoft.AspNetCore.Mvc {
public interface IActionResult {
Task ExecuteResultAsync(ActionContext context);
}
}
```

这个接口可能看起来很简单，但那是因为 MVC 没有规定操作结果可以生成哪种类型的响应。当操作方法返回一个操作结果时，MVC 会调用其 `ExecuteResultAsync` 方法，该方法负责代表操作方法生成响应。`ActionContext` 参数提供了生成响应的上下文数据，包括 `HttpResponse` 对象。（`ActionContext` 类是 `ControllerContext` 的超类，并定义了表 17-5 中描述的所有属性。）

为了演示操作结果如何工作，我向项目添加了一个 `Infrastructure` 文件夹，并在其中添加了一个名为 `CustomHtmlResult.cs` 的类文件，用于定义清单 17-15 中所示的操作结果。

```
using Microsoft.AspNetCore.Mvc;
using System.Text;
using System.Threading.Tasks;
namespace ControllersAndActions.Infrastructure {
public class CustomHtmlResult : IActionResult {
public string Content { get; set; }
public Task ExecuteResultAsync(ActionContext context) {
context.HttpContext.Response.StatusCode = 200;
context.HttpContext.Response.ContentType = "text/html";
byte[] content = Encoding.ASCII.GetBytes(Content);
return context.HttpContext.Response.Body.WriteAsync(content,
0, content.Length);
}
}
}
清单 17-15.
Infrastructure 文件夹中 CustomHtmlResult.cs 文件的内容
```



`CustomHtmlResult`类实现了`IActionResult`接口，其`ExecuteResultAsync`方法使用`HttpResponse`对象写入包含名为`Content`的属性值的 HTML 响应。`ExecuteResultAsync`方法必须返回一个`Task`，以便能够异步生成响应；这与`CustomHtmlResult`类中的实现非常契合，该类依赖于表示响应体的`Stream`对象的`WriteAsync`方法，该方法返回一个`Task`，我可以用它作为方法结果。

在清单 17-16 中，我将动作结果类应用于`Home`控制器，简化了`Home`控制器的`ReceiveForm`动作方法。

```
using Microsoft.AspNetCore.Mvc;
using System.Text;
using ControllersAndActions.Infrastructure;
namespace ControllersAndActions.Controllers {
public class HomeController : Controller {
public ViewResult Index() => View("SimpleForm");
public IActionResult ReceiveForm(string name, string city)
=> new CustomHtmlResult {
Content = $"{name} lives in {city}"
};
}
}
```

清单 17-16. 在 Controllers 文件夹的 HomeController.cs 文件中使用动作结果

发送响应的代码现在与响应包含的数据分开定义，这简化了动作方法，并允许在其他动作方法中生成相同类型的响应，而无需重复相同的代码。

## 单元测试控制器和动作

ASP.NET Core MVC 的许多部分旨在促进单元测试，对于动作和控制器尤其如此。这种支持有几个原因。

*   你可以在 Web 服务器之外测试动作和控制器。
*   你无需解析任何 HTML 即可测试动作方法的结果。你可以检查返回的`IActionResult`对象，以确保收到了预期的结果。
*   你无需模拟客户端请求。MVC 模型绑定系统允许你编写将输入作为方法参数接收的动作方法。要测试动作方法，你只需直接调用动作方法并提供你感兴趣的参数值。

我将在本章中展示如何为不同类型的动作结果创建单元测试。有关设置单元测试项目的说明，请参阅第 7 章，或从本书的 GitHub 仓库（[`github.com/apress/pro-asp.net-core-mvc-2`](https://github.com/apress/pro-asp.net-core-mvc-2)）下载示例项目。

## 生成 HTML 响应

在上一节中，我能够使用动作结果将生成响应的代码从控制器类中提取出来。ASP.NET Core MVC 提供了一种更灵活的方法来生成响应：`ViewResult`类。

`ViewResult`类是提供对 Razor 视图引擎访问权限的动作结果，该引擎处理`.cshtml`文件以合并模型数据，并通过`HttpResponse`上下文引擎将结果发送到客户端。我在第 21 章中解释了视图引擎的工作原理，但在本章中，我的重点是使用`ViewResult`类作为动作结果。

在清单 17-17 中，我用`ViewResult`替换了自定义动作结果类，该`ViewResult`是通过`Controller`基类提供的`View`方法创建的。

```
using Microsoft.AspNetCore.Mvc;
using System.Text;
using ControllersAndActions.Infrastructure;
namespace ControllersAndActions.Controllers {
public class HomeController : Controller {
public ViewResult Index() => View("SimpleForm");
public ViewResult ReceiveForm(string name, string city)
=> View("Result", $"{name} lives in {city}");
}
}
```

清单 17-17. 在 Controllers 文件夹的 HomeController.cs 文件中使用 ViewResult 类

你可以直接创建`ViewResult`对象，就像我在本章开头的 POCO 控制器中演示的那样，但使用`View`方法更简单、更简洁。`Controller`类提供了几个不同版本的`View`方法，允许选择要渲染的视图并提供模型数据，如下表 17-8 所述。

表 17-8. Controller 的 View 方法

| 方法 | 描述 |
| :--- | :--- |
| `View()` | 此方法为与动作方法关联的默认视图创建一个`ViewResult`对象，例如，在名为`MyAction`的方法中调用`View()`将渲染名为`MyAction.cshtml`的视图。不使用模型数据。 |
| `View(view)` | 此方法创建一个`ViewResult`，它将渲染指定的视图，例如，调用`View("MyView")`将渲染名为`MyView.cshtml`的视图。不使用模型数据。 |
| `View(model)` | 此方法为与动作方法关联的默认视图创建一个`ViewResult`对象，并使用指定的对象作为模型数据。 |
| `View(view, model)` | 此方法为指定的视图创建一个`ViewResult`对象，并使用指定的对象作为模型数据。 |

如果你运行应用程序并提交表单，你将看到如图 17-6 所示的熟悉结果。

![A338050_7_En_17_Fig6_HTML.jpg](img/A338050_7_En_17_Fig6_HTML.jpg)

图 17-6. 使用 ViewResult 生成 HTML 响应

## 理解视图文件的搜索

当 MVC 调用`ViewResult`对象的`ExecuteResultAsync`方法时，将开始搜索你指定的视图。MVC 搜索视图的目录序列是约定优于配置的一个例子。你无需向框架注册视图文件。你只需将它们放在一组已知位置之一，框架就会找到它们。默认情况下，MVC 将在以下位置查找视图：

```
/Views/<ControllerName>/<ViewName>.cshtml
/Views/Shared/<ViewName>.cshtml
```

搜索从包含专用于当前控制器的视图的文件夹开始。此文件夹的名称省略了类名的`Controller`部分，因此`HomeController`类的文件夹是`Views/Home`。

如果`ViewResult`对象中未指定视图名称，则将使用路由数据中的`action`变量的值。对于大多数控制器，这意味着将使用方法名，因此与`Index`方法关联的默认视图文件是`Index.cshtml`。但是，如果你使用了`Route`属性，则与动作方法关联的视图名称可能会不同。

如果你的控制器属于某个区域（如第 16 章所述），则搜索位置会有所不同。

```
/Areas/<AreaName>/Views/<ControllerName>/<ViewName>.cshtml
/Areas/<AreaName>/Views/Shared/<ViewName>.cshtml
/Views/Shared/<ViewName>.cshtml
```

MVC 会依次检查这些文件是否存在。一旦找到匹配项，它就会使用该视图来渲染动作方法的结果。我在示例项目中没有使用区域，因此清单 17-17 中的动作方法导致 MVC 开始搜索`Views/Home/Result.cshtml`文件。没有这样的文件，因此搜索继续，MVC 查找`Views/Shared/Result.cshtml`，该文件确实存在，因此将用于渲染 HTML 响应。

## 单元测试：渲染视图

要测试动作方法渲染的视图，你可以检查它返回的`ViewResult`对象。这并不完全相同（毕竟，你没有跟踪整个过程来检查最终生成的 HTML），但只要你合理相信 MVC 视图系统工作正常，这就足够接近了。我在测试项目中添加了一个名为`ActionTests.cs`的新单元测试文件，用于保存本章的单元测试。



### 测试动作方法选择特定视图

我要测试的第一种情况是当动作方法选择特定视图时，如下所示：

```
...
public ViewResult ReceiveForm(string name, string city)
=> View("Result", $"{name} lives in {city}");
...
```

你可以通过读取`ViewResult`对象的`ViewName`属性来确定选择了哪个视图，如下面的测试方法所示：

```
using ControllersAndActions.Controllers;
using Microsoft.AspNetCore.Mvc;
using Xunit;
namespace ControllersAndActions.Tests {
public class ActionTests {
[Fact]
public void ViewSelected() {
// Arrange
HomeController controller = new HomeController();
// Act
ViewResult result = controller.ReceiveForm("Adam", "London");
// Assert
Assert.Equal("Result", result.ViewName);
}
}
}
```

当测试选择默认视图的动作方法时会出现一种变体，如下所示：

```
...
public ViewResult Result() => View();
...
```

在这种情况下，你需要确保视图名称为`null`，如下所示：

```
...
Assert.Null(result.ViewName);
...
```

`null`值是`ViewResult`对象向 MVC 发出信号的方式，表示已选择与该动作方法关联的默认视图。

### 通过路径指定视图

视图的命名约定方法既方便又简单，但它确实限制了你可以渲染的视图。如果你想渲染特定视图，可以通过提供显式路径并绕过搜索阶段来实现。以下是一个示例：

```
using Microsoft.AspNetCore.Mvc;
namespace ControllersAndActions.Controllers {
public class ExampleController : Controller {
public ViewResult Index() {
return View("/Views/Admin/Index");
}
}
}
```

当你像这样指定视图时，路径必须以`/`或`∼/`开头，并且可以包含文件扩展名（如果未指定，则假定为`.cshtml`）。

如果你发现自己使用此功能，我建议你花点时间问问自己想要实现什么。如果你试图渲染属于另一个控制器的视图，那么最好将用户重定向到该控制器中的动作方法（有关示例，请参见本章后面的“重定向到动作方法”部分）。如果你试图绕过视图文件命名方案，因为它不适合你组织项目的方式，请参阅第 21 章，其中解释了如何实现自定义搜索序列。

## 从动作方法向视图传递数据

当你使用`ViewResult`选择视图时，你可以从动作方法传递数据，以便在生成 HTML 内容时使用。MVC 提供了不同的方式让动作方法向视图传递数据，我将在以下部分中描述。这些功能自然涉及视图的主题，我将在第 21 章中深入描述。在本章中，我只讨论足以演示控制器功能的视图功能。

### 使用视图模型对象

你可以通过将对象作为参数传递给`View`方法将其发送到视图，这会产生设置所创建的`ViewResult`对象的`ViewData.Model`属性的效果。我在本章前面直接设置了此属性，以解释 POCO 控制器的工作原理，但`View`方法更简洁地处理了这一点。清单 17-18 显示了我添加到`Controllers`文件夹中的新`ExampleController`类，该类将视图模型对象传递给`View`方法。

```
using Microsoft.AspNetCore.Mvc;
using System;
namespace ControllersAndActions.Controllers {
public class ExampleController : Controller {
public ViewResult Index() => View(DateTime.Now);
}
}
Listing 17-18.
The Contents of the ExampleController.cs File in the Controllers Folder
```

我将`DateTime`对象传递给`View`方法以用作视图模型。要从视图中访问该对象，我使用 Razor 的`Model`关键字。我创建了`Views/Example`文件夹，并添加了一个名为`Index.cshtml`的视图，如清单 17-19 所示。

```
@{ Layout = null; }

Controllers and Actions

Model: @(((DateTime)Model).DayOfWeek)

Listing 17-19.
The Contents of the Index.cshtml File in the Views/Example Folder
```

这是一个无类型或弱类型视图。视图对视图模型对象一无所知，并将其视为`object`的实例。要获取`DayOfWeek`属性的值，我需要将对象强制转换为`DateTime`的实例，如下所示：

```
...
Model: @(((DateTime)Model).DayOfWeek)
...
```

这可行，但会产生混乱的视图。我可以通过创建强类型视图来整理它，其中视图包含视图模型对象的类型详细信息，如清单 17-20 所示。

```
@model DateTime
@{ Layout = null; }

Controllers and Actions

Model: @Model.DayOfWeek

Listing 17-20.
Adding Strong Typing to the Index.cshtml File in the Views/Example Folder
```

我使用 Razor 的`model`关键字指定了视图模型类型。请注意，在指定模型类型时我使用小写`m`，在读取值时使用大写`M`。

强类型不仅有助于整理视图，而且 Visual Studio 支持强类型视图的 IntelliSense，如图 17-7 所示。

![A338050_7_En_17_Fig7_HTML.jpg](img/A338050_7_En_17_Fig7_HTML.jpg)

Figure 17-7.

IntelliSense support for strongly typed views

### 单元测试：视图模型对象

视图模型对象被分配给`ViewResult.ViewData.Model`属性，这意味着你可以测试当使用`View`方法时动作方法是否发送了预期的数据。以下是一个测试方法，用于检查清单 17-20 中动作方法的模型类型：

```
...
[Fact]
public void ModelObjectType() {
//Arrange
ExampleController controller = new ExampleController();
// Act
ViewResult result = controller.Index();
// Assert
Assert.IsType(result.ViewData.Model);
}
...
```

`Assert.IsType`方法用于检查视图模型对象是否是`DateTime`的实例。

使用`View`方法时有一个需要注意的问题，即当你想要使用与动作关联的默认视图并向该视图提供`string`模型对象时，如清单 17-21 所示。

```
using Microsoft.AspNetCore.Mvc;
using System;
namespace ControllersAndActions.Controllers {
public class ExampleController : Controller {
public ViewResult Index() => View(DateTime.Now);
public ViewResult Result() => View("Hello World");
}
}
Listing 17-21.
Using the View Method in the ExampleController.cs File in the Controllers Folder
```

在新的`Result`动作方法中，我想使用渲染该动作默认视图的`View`方法并指定模型数据，这是表 17-8 中方法的第三个版本。但是，如果你运行应用程序并请求`/Example/Result` URL，你将看到如下错误：

```
InvalidOperationException: The view 'Hello, World' was not found.
The following locations were searched:
/Views/Example/Hello, World.cshtml
/Views/Shared/Hello, World.cshtml
```

问题在于我对`View`方法的调用（带有`string`参数）匹配了表 17-8 中`View`方法的第二个版本，这意味着`string`参数被解释为要渲染的视图名称，因此 MVC 尝试查找名为`Hello, World.cshtml`的视图文件，而不是`Result.cshtml`。这是一个常见问题，但通过将模型数据强制转换为`object`很容易修复，如清单 17-22 所示。



```csharp
using Microsoft.AspNetCore.Mvc;
using System;
namespace ControllersAndActions.Controllers {
public class ExampleController : Controller {
public ViewResult Index() => View(DateTime.Now);
public ViewResult Result() => View((object)"Hello World");
}
}
```
清单 17-22：在 `Controllers` 文件夹的 `ExampleController.cs` 文件中选择正确的 View 方法

将模型数据显式转换为 `object` 可确保调用匹配到正确的 `View` 方法版本，并渲染 `Result.cshtml` 文件。

### 使用 View Bag 传递数据

我在第 2 章介绍了视图包功能。此功能允许你在动态对象上定义属性，并在视图中访问它们。动态对象通过 `Controller` 类提供的 `ViewBag` 属性进行访问，如清单 17-23 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using System;
namespace ControllersAndActions.Controllers {
public class ExampleController : Controller {
public ViewResult Index() {
ViewBag.Message = "Hello";
ViewBag.Date = DateTime.Now;
return View();
}
public ViewResult Result() => View((object)"Hello World");
}
}
```
清单 17-23：在 `Controllers` 文件夹的 `ExampleController.cs` 文件中使用 View Bag 功能

我通过为视图包属性赋值，定义了名为 `Message` 和 `Date` 的属性。在此之前，这些属性并不存在，我也未做任何创建它们的准备。要在视图中读取数据，我获取了在操作方法中设置的相同属性，如清单 17-24 所示。

```html
@model DateTime
@{ Layout = null; }

Controllers and Actions

The day is: @ViewBag.Date.DayOfWeek
The message is: @ViewBag.Message
```
清单 17-24：在 `Views/Example` 文件夹的 `Index.cshtml` 文件中从 `ViewBag` 读取数据

与使用视图模型对象相比，`ViewBag` 的优势在于可以轻松地向视图发送多个对象。如果 MVC 仅支持视图模型，那么我需要创建一个包含 `string` 和 `DateTime` 成员的新类型才能达到同样的效果。

> **警告**  
> Visual Studio 无法为任何动态对象（包括 `ViewBag`）提供 IntelliSense 支持，并且错误只有在视图渲染时才会暴露。

### 单元测试：ViewBag

`ViewResult.ViewData` 属性返回一个字典，其键是操作方法定义的视图包属性的名称。以下是针对清单 17-24 中操作方法的测试方法：

```csharp
...
[Fact]
public void ModelObjectType() {
// 准备
ExampleController controller = new ExampleController();
// 执行
ViewResult result = controller.Index();
// 断言
Assert.IsType(result.ViewData["Message"]);
Assert.Equal("Hello", result.ViewData["Message"]);
Assert.IsType(result.ViewData["Date"]);
}
...
```

此测试方法使用 `Assert.IsType` 方法检查 `Message` 和 `Date` 属性的类型，并使用 `Assert.Equal` 方法检查 `Message` 属性的值。

## 执行重定向

操作方法的一个常见结果不是直接产生任何输出，而是将客户端重定向到另一个 URL。大多数情况下，此 URL 是应用程序中生成你希望用户看到的输出的另一个操作方法。执行重定向时，你会向浏览器发送两个 HTTP 代码之一。

- **HTTP 代码 302**，表示临时重定向。这是最常用的重定向类型，在使用 Post/Redirect/Get 模式时，这是你想要发送的代码。
- **HTTP 代码 301**，表示永久重定向。应谨慎使用此代码，因为它指示 HTTP 代码的接收者不再请求原始 URL，而是使用随重定向代码一起提供的新 URL。如有疑问，请使用临时重定向；即发送代码 302。

可以使用几种不同的操作结果来执行重定向，如表 17-9 所述。

**表 17-9. 重定向操作结果**

| 名称 | 控制器方法 | 描述 |
| --- | --- | --- |
| `RedirectResult` | `Redirect` `RedirectPermanent` | 此操作结果发送带有 HTTP 301 或 302 状态码的响应，将客户端重定向到新的 URL。 |
| `LocalRedirectResult` | `LocalRedirect` `LocalRedirectPermanent` | 此操作结果将客户端重定向到本地 URL。 |
| `RedirectToActionResult` | `RedirectToAction` `RedirectionToActionPermanent` | 此操作结果将客户端重定向到特定的操作和控制器。 |
| `RedirectToRouteResult` | `RedirectToRoute` `RedirectToRoutePermanent` | 此操作结果将客户端重定向到从特定路由生成的 URL。 |

### 重定向到字面 URL

重定向浏览器最基本的方法是调用 `Controller` 类提供的 `Redirect` 方法，该方法返回 `RedirectResult` 类的实例，如清单 17-25 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using System;
namespace ControllersAndActions.Controllers {
public class ExampleController : Controller {
public ViewResult Index() {
ViewBag.Message = "Hello";
ViewBag.Date = DateTime.Now;
return View();
}
public ViewResult Result() => View((object)"Hello World");
public RedirectResult Redirect() => Redirect("/Example/Index");
}
}
```
清单 17-25：在 `Controllers` 文件夹的 `ExampleController.cs` 文件中重定向到字面 URL

重定向 URL 以 `string` 参数的形式传递给 `Redirect` 方法，该方法产生一个临时重定向。你可以使用 `RedirectPermanent` 方法执行永久重定向，如清单 17-26 所示。

> **提示**  
> `LocalRedirectionResult` 是一种替代操作结果，如果控制器尝试重定向到任何非本地 URL，它将抛出异常。当你重定向到用户提供的 URL 时，这非常有用，因为此时可能会发生开放重定向攻击，试图将其他用户重定向到不受信任的站点。这种操作结果可以通过从 `Controller` 类继承的 `LocalRedirect` 方法创建。

```csharp
using Microsoft.AspNetCore.Mvc;
using System;
namespace ControllersAndActions.Controllers {
public class ExampleController : Controller {
public ViewResult Index() {
ViewBag.Message = "Hello";
ViewBag.Date = DateTime.Now;
return View();
}
public ViewResult Result() => View((object)"Hello World");
public RedirectResult Redirect() => RedirectPermanent("/Example/Index");
}
}
```
清单 17-26：在 `Controllers` 文件夹的 `ExampleController.cs` 文件中执行永久重定向

### 单元测试：字面重定向

字面重定向很容易测试。你可以读取 URL，并使用 `RedirectResult` 类的 `Url` 和 `Permanent` 属性测试重定向是永久性的还是临时性的。以下是针对清单 17-26 中永久重定向的测试方法：

```csharp
...
[Fact]
public void Redirection() {
// 准备
ExampleController controller = new ExampleController();
// 执行
RedirectResult result = controller.Redirect();
// 断言
Assert.Equal("/Example/Index", result.Url);
Assert.True(result.Permanent);
}
...
```

请注意，我已更新测试，以便在调用操作方法时接收 `RedirectResult`。

### 重定向到路由系统 URL



如果你将用户重定向到应用程序的不同部分，需要确保发送的 URL 在你的 URL 模式中有效。使用字面量 URL 进行重定向的问题在于，路由模式的任何变更都意味着你需要遍历代码并更新这些 URL。幸运的是，你可以使用路由系统通过`RedirectToRoute`方法生成有效的 URL，该方法会创建一个`RedirectToRouteResult`实例，如清单 17-27 所示。

**提示**

如果你按顺序学习本章中的示例，可能需要清除浏览器历史记录，才能使清单 17-27 中的代码生效。这是因为浏览器会记住清单 17-26 中的永久重定向，并将对`/Example/Redirect` URL 的请求转换为对`/Example/Index`的请求，而无需联系服务器。

```
using Microsoft.AspNetCore.Mvc;
using System;
namespace ControllersAndActions.Controllers {
public class ExampleController : Controller {
public ViewResult Index() {
ViewBag.Message = "Hello";
ViewBag.Date = DateTime.Now;
return View();
}
public ViewResult Result() => View((object)"Hello World");
public RedirectToRouteResult Redirect() =>
RedirectToRoute(new { controller = "Example",
action = "Index",
ID = "MyID" });
}
}
清单 17-27. 在 Controllers 文件夹的 ExampleController.cs 文件中重定向到路由 URL
```

`RedirectToRoute`方法发出临时重定向。对于永久重定向，请使用`RedirectToRoutePermanent`方法。这两个方法都接受一个匿名类型，其属性随后被传递给路由系统以生成 URL，如第 16 章所述。

**单元测试：路由重定向**

以下是清单 17-27 中操作方法的单元测试：

```
...
[Fact]
public void Redirection() {
// 准备
ExampleController controller = new ExampleController();
// 执行
RedirectToRouteResult result = controller.Redirect();
// 断言
Assert.False(result.Permanent);
Assert.Equal("Example", result.RouteValues["controller"]);
Assert.Equal("Index", result.RouteValues["action"]);
Assert.Equal("MyID", result.RouteValues["ID"]);
}
...
```

我通过查看`RedirectToRouteResult`对象提供的路由信息间接测试了结果，这意味着我不必解析 URL，而解析 URL 需要单元测试对应用程序使用的 URL 模式做出假设。

**重定向到操作方法**

你可以通过使用`RedirectToAction`方法（用于临时重定向）或`RedirectToActionPermanent`方法（用于永久重定向）更优雅地重定向到操作方法。这些方法只是`RedirectToRoute`方法的包装器，允许你为操作方法和控制器指定值，而无需创建匿名类型，如清单 17-28 所示。

```
using Microsoft.AspNetCore.Mvc;
using System;
namespace ControllersAndActions.Controllers {
public class ExampleController : Controller {
public ViewResult Index() {
ViewBag.Message = "Hello";
ViewBag.Date = DateTime.Now;
return View();
}
public RedirectToActionResult Redirect() => RedirectToAction(nameof(Index));
}
}
清单 17-28. 在 Controllers 文件夹的 ExampleController.cs 文件中使用 RedirectToAction 方法
```

如果你只指定一个操作方法，则假定你引用的是当前控制器中的操作方法。如果你想重定向到另一个控制器，则需要将控制器的名称作为参数提供，如下所示：

```
...
public RedirectToActionResult Redirect()
=> RedirectToAction(nameof(HomeController), nameof(HomeController.Index));
...
```

还有其他重载版本可用于为 URL 生成提供附加值。这些值使用匿名类型表示，这确实会削弱便捷方法的目的，但可以使你的代码更易于阅读。

**注意**

你为操作方法和控制器提供的值在传递给路由系统之前不会被验证。你有责任确保你指定的目标实际存在。

**单元测试：操作方法重定向**

以下是清单 17-28 中操作方法的单元测试：

```
...
[Fact]
public void Redirection() {
// 准备
ExampleController controller = new ExampleController();
// 执行
RedirectToActionResult result = controller.Redirect();
// 断言
Assert.False(result.Permanent);
Assert.Equal("Index", result.ActionName);
}
...
```

`RedirectToActionResult`类提供了`ControllerName`和`ActionName`属性，使得无需解析 URL 即可轻松检查控制器创建的重定向。

**使用 Post/Redirect/Get 模式**

重定向最常用于处理 HTTP `POST`请求的操作方法中。正如前一章所述，当你想要更改应用程序的状态时，会使用 POST 请求。如果在处理 POST 请求后仅返回 HTML 响应，则用户可能会单击浏览器重新加载按钮并再次提交表单，这可能会导致意外和不良后果。

你可以在示例应用程序的`Home`控制器中看到此问题。`ReceiveForm`方法接受从表单数据获取值的参数，并使用`View`方法返回`ViewResult`。

```
...
public ViewResult ReceiveForm(string name, string city)
=> View("Result", $"{name} lives in {city}");
...
```

要查看问题，请运行应用程序并请求`/Home` URL。提交表单，然后单击浏览器重新加载按钮。使用 F12 工具研究浏览器发出的 HTTP 请求，你将看到一个新的`POST`请求被发送到服务器。在这样一个简单的应用程序中没有影响，但如果`POST`请求最终重复删除数据、提交订单或执行用户未预期的其他重要任务，则此问题可能会造成严重破坏。

为避免此问题，你可以遵循称为 Post/Redirect/Get 的模式。在此模式中，你接收一个`POST`请求，处理它，然后重定向浏览器，以便浏览器为另一个 URL 发出`GET`请求。`GET`请求不应修改应用程序的状态，因此任何无意中重新提交此请求都不会造成任何问题。在清单 17-29 中，我添加了一个重定向，以便浏览器通过`GET`请求被重定向到不同的 URL。

```
using Microsoft.AspNetCore.Mvc;
using System.Text;
using ControllersAndActions.Infrastructure;
namespace ControllersAndActions.Controllers {
public class HomeController : Controller {
public ViewResult Index() => View("SimpleForm");
[HttpPost]
public RedirectToActionResult ReceiveForm(string name, string city)
=> RedirectToAction(nameof(Data));
public ViewResult Data() => View("Result");
}
}
清单 17-29. 在 Controllers 文件夹的 HomeController.cs 文件中的 Post/Redirect/Get 模式
```

`RedirectToActionResult`方法通过`POST`请求接收来自用户的数据，并将客户端重定向到`Data`操作方法。如果用户重新加载页面，则会向`Data`操作方法发送一个无害的`GET`请求。`HttpPost`属性（我将在第 20 章中描述）确保只有`POST`请求才能发送到`ReceiveForm`操作。

**使用临时数据**



### 重定向

重定向会导致浏览器发送一个全新的 HTTP 请求，这意味着无法访问原始请求中的表单数据。因此，`Data` 方法无法获知应显示给用户的 `name` 和 `city` 值。

你可以使用临时数据功能来保留从一个请求到另一个请求的数据。临时数据与会话数据类似（我在第 9 章中使用过），不同之处在于，临时数据值在被读取时会被标记为删除，并在请求处理完成后从数据存储中移除。这对于在 Post/Redirect/Get 模式中实现重定向所需的短期数据来说，是一种理想的安排。临时数据功能通过 `Controller` 类的一个名为 `TempData` 的属性提供，如清单 17-30 所示。

> **注意**：临时数据依赖于会话中间件。请参阅本章开头部分，了解此功能在 `Startup` 类中所需的中间件组件。

```
using Microsoft.AspNetCore.Mvc;
using System.Text;
using ControllersAndActions.Infrastructure;
namespace ControllersAndActions.Controllers {
public class HomeController : Controller {
public ViewResult Index() {
return View("SimpleForm");
}
[HttpPost]
public RedirectToActionResult ReceiveForm(string name, string city) {
TempData["name"] = name;
TempData["city"] = city;
return RedirectToAction(nameof(Data));
}
public ViewResult Data() {
string name = TempData["name"] as string;
string city = TempData["city"] as string;
return View("Result", $"{name} lives in {city}");
}
}
}
```

*清单 17-30. 在 Controllers 文件夹的 HomeController.cs 文件中使用临时数据*

`ReceiveForm` 方法使用 `TempData` 属性（该属性返回一个字典）来存储 `name` 和 `city` 值，然后将客户端重定向到 `Data` 操作。`Data` 方法使用相同的 `TempData` 属性来检索数据值，并使用这些值创建将由视图显示的模型数据。

> **提示**：`TempData` 字典还提供了一个 `Peek` 方法，允许你获取数据值而不将其标记为删除；以及一个 `Keep` 方法，可用于防止先前读取的值被删除。`Keep` 方法并不能永久保护一个值。如果该值再次被读取，它将再次被标记为删除。如果你希望存储项目，使其在请求处理完成后不被删除，请使用会话数据。

## 返回不同类型的内容

HTML 并非你的操作方法可以生成的唯一响应类型，表 17-10 显示了可用于不同类型数据的内置操作结果。

**表 17-10. 内容操作结果**

| 名称 | 控制器方法 | 描述 |
| --- | --- | --- |
| `JsonResult` | `Json` | 此操作结果将对象序列化为 JSON 并返回给客户端。 |
| `ContentResult` | `Content` | 此操作结果发送一个响应，其主体包含指定的对象。 |
| `ObjectResult` | 不可用 | 此操作结果将使用内容协商将对象发送给客户端。 |
| `OkObjectResult` | `Ok` | 此操作结果将使用内容协商将对象发送给客户端，如果内容协商成功，则附带 HTTP 200 状态码。 |
| `NotFoundObjectResult` | `NotFound` | 此操作结果将使用内容协商将对象发送给客户端，如果内容协商成功，则附带 HTTP 404 状态码。 |

### 生成 JSON 响应

JavaScript 对象表示法（JSON）格式已成为 Web 应用程序与其客户端之间传输数据的标准方式。JSON 在很大程度上取代了 XML 成为数据交换格式，因为它更易于使用，尤其是在编写客户端 JavaScript 时，因为 JSON 与 JavaScript 用于定义字面量数据值的语法密切相关。我将在第 20 章中回到 JSON 及其在 Web 应用程序中的作用这一主题，清单 17-31 展示了如何使用 `Json` 方法创建 `JsonResult` 对象。

```
using Microsoft.AspNetCore.Mvc;
using System;
namespace ControllersAndActions.Controllers {
public class ExampleController : Controller {
public JsonResult Index() => Json(new[] { "Alice", "Bob", "Joe" });
}
}
```

*清单 17-31. 在 Controllers 文件夹的 ExampleController.cs 文件中生成 JSON 响应*

运行示例并请求 `/Example` URL，你将看到一个响应，该响应以 JSON 格式表达了操作方法中的 C# `string` 数组，如下所示：

```
["Alice","Bob","Joe"]
```

大多数浏览器会内联显示 JSON 结果，但有些浏览器（包括 Microsoft Internet Explorer）要求你先将数据保存到文件中才能查看。

### 单元测试：非 HTML 操作结果

重要的是要记住，你对操作方法的单元测试应侧重于返回待格式化的数据，而不是格式化本身，后者由 MVC 处理，并且通常不在大多数测试项目的范围内。例如，以下是针对清单 17-31 中操作方法的单元测试：

```
...
[Fact]
public void JsonActionMethod() {
// Arrange
ExampleController controller = new ExampleController();
// Act
JsonResult result = controller.Index();
// Assert
Assert.Equal(new[] { "Alice", "Bob", "Joe" }, result.Value);
}
...
```

`JsonResult` 类提供了一个 `Value` 属性，该属性返回将被转换为 JSON 以生成对客户端响应的数据。在单元测试中，我将 `Value` 属性与我期望的数据进行比较。

### 使用对象生成响应

许多应用程序只需要来自控制器的 HTML 和 JSON 响应，并依赖对静态文件的支持来提供其他类型的内容，例如图像、JavaScript 文件和 CSS 样式表。但有时你可能需要在响应中返回特定的内容类型，并且有一些操作结果可以帮助实现这一点。最简单的是 `ContentResult` 类，通过 `Content` 方法创建，用于发送一个 `string` 值，并可选择指定 MIME 内容类型。在清单 17-32 中，我使用了 `Content` 方法手动重新创建了上一节中的 JSON 结果。

```
using Microsoft.AspNetCore.Mvc;
namespace ControllersAndActions.Controllers {
public class ExampleController : Controller {
public ContentResult Index()
=> Content("[\"Alice\",\"Bob\",\"Joe\"]", "application/json");
}
}
```

*清单 17-32. 在 Controllers 文件夹的 ExampleController.cs 文件中手动创建 JSON 结果*

当你的内容恰好是 `string` 格式，并且你知道客户端能够接受你指定的 MIME 类型时，这种类型的操作结果非常有用。这种方法的危险在于，你可能会以客户端不知道如何处理格式的响应发送给客户端。一种更稳健的方法是依赖内容协商，由 `ObjectResult` 执行，如清单 17-33 所示。

```
using Microsoft.AspNetCore.Mvc;
namespace ControllersAndActions.Controllers {
public class ExampleController : Controller {
public ObjectResult Index() => Ok(new string[] { "Alice", "Bob", "Joe" });
}
}
```

*清单 17-33. 在 Controllers 文件夹的 ExampleController.cs 文件中使用内容协商*



“内容协商”这个术语听起来像是一个复杂的系统，用于在浏览器和应用程序之间确定通用格式，但实际上，这是一个简单的过程。当浏览器发出 HTTP 请求时，它会包含 `Accept` 标头，指明它可以处理的格式。以下是我用于测试示例的 Google Chrome 浏览器版本中的标头：

```
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
```

支持的格式以 MIME 类型表示。MVC 拥有一组可用于数据值的格式，并将这些格式与浏览器支持的格式进行比较。MVC 首选的格式是 JSON，在大多数情况下都会使用它，除非某个操作返回 `string` 值，此时会使用纯文本。有关内容协商过程及其实现方式的更多详细信息，请参见第 20 章。

## 响应文件内容

大多数应用程序依赖静态文件中间件来提供文件内容，但也有一组操作结果可用于向客户端发送文件，如表 17-11 所述。

**表 17-11. 文件操作结果**

| 名称 | 控制器方法 | 描述 |
| --- | --- | --- |
| `FileContentResult` | `File` | 此操作结果将字节数组以指定的 MIME 类型发送给客户端。 |
| `FileStreamResult` | `File` | 此操作结果读取流并将内容发送给客户端。 |
| `VirtualFileResult` | `File` | 此操作结果从虚拟路径（相对于主机上的应用程序）读取流。 |
| `PhysicalFileResult` | `PhysicalFile` | 此操作结果从指定路径读取文件内容并将内容发送给客户端。 |

**警告**

使用这些操作结果时要小心，确保不要创建允许请求任意文件内容的应用程序。特别是，不要从请求的任何部分或用户可以通过请求修改的任何数据存储中获取要发送的文件路径。

在清单 17-34 中，我使用了从 `Controller` 类继承的 `File` 方法，将 Bootstrap CSS 文件作为 `Example` 控制器上 `Index` 操作方法的结果返回。

```
using Microsoft.AspNetCore.Mvc;
namespace ControllersAndActions.Controllers {
public class ExampleController : Controller {
public VirtualFileResult Index()
=> File("/lib/bootstrap/dist/css/bootstrap.css", "text/css");
}
}
```

**清单 17-34.** 在 Controllers 文件夹的 `ExampleController.cs` 文件中使用文件作为响应

为了使用此操作方法，我修改了 `SimpleForm.cshtml` 文件中的 `link` 元素，使其使用 `Url` 帮助器，如清单 17-35 所示。

```
@{ Layout = null; }

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Controllers and Actions</title>
    <link rel="stylesheet" href="@Url.Action("Index", "Example")" />
</head>
<body>
    <form method="post">
        <label>Name:</label>
        <input name="name" /><br />
        <label>City:</label>
        <input name="city" /><br />
        <button type="submit">Submit</button>
    </form>
</body>
</html>
```

**清单 17-35.** 在 `SimplerForm.cshtml` 文件中定位操作方法

如果你运行示例并请求 `/Home` URL，发送到浏览器的 HTML 响应将包含以下元素：

```
<link rel="stylesheet" href="/Example/Index" />
```

这将导致浏览器发送一个 HTTP 请求，目标指向清单 17-35 中的操作方法，该方法将发送对视图内容进行样式化所需的 CSS 文件。

**注意**

标签帮助器是提供 CSS 的更有用的工具，我将在第 25 章中描述。

## 返回错误和 HTTP 代码

最后一组内置的 `ActionResult` 类可用于向客户端发送特定的错误消息和 HTTP 结果代码，如表 17-12 所述。大多数应用程序不需要这些功能，因为 ASP.NET Core 和 MVC 会自动生成这类结果。但是，如果你需要更直接地控制发送给客户端的响应，它们会很有用。

**表 17-12. 状态码操作结果**

| 名称 | 控制器方法 | 描述 |
| --- | --- | --- |
| `StatusCodeResult` | `StatusCode` | 此操作结果向客户端发送指定的 HTTP 状态码。 |
| `OkResult` | `Ok` | 此操作结果向客户端发送 HTTP 200 状态码。 |
| `CreatedResult` | `Created` | 此操作结果向客户端发送 HTTP 201 状态码。 |
| `CreatedAtActionResult` | `CreatedAtAction` | 此操作结果向客户端发送 HTTP 201 状态码，并在 `Location` 标头中附带一个指向操作和控制器的 URL。 |
| `CreatedAtRouteResult` | `CreatedAtRoute` | 此操作结果向客户端发送 HTTP 201 状态码，并在 `Location` 标头中附带一个从特定路由生成的 URL。 |
| `BadRequestResult` | `BadRequest` | 此操作结果向客户端发送 HTTP 400 状态码。 |
| `UnauthorizedResult` | `Unauthorized` | 此操作结果向客户端发送 HTTP 401 状态码。 |
| `NotFoundResult` | `NotFound` | 此操作结果向客户端发送 HTTP 404 状态码。 |
| `UnsupportedMediaTypeResult` | `None` | 此操作结果向客户端发送 HTTP 415 状态码。 |

### 发送特定的 HTTP 结果代码

你可以使用 `StatusCode` 方法向浏览器发送特定的 HTTP 状态码，该方法会创建一个 `StatusCodeResult` 对象，如清单 17-36 所示。

```
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Http;
namespace ControllersAndActions.Controllers {
public class ExampleController : Controller {
public StatusCodeResult Index()
=> StatusCode(StatusCodes.Status404NotFound);
}
}
```

**清单 17-36.** 在 Controllers 文件夹的 `ExampleController.cs` 文件中发送特定状态码

`StatusCode` 方法接受一个 `int` 值，你可以直接使用它来指定状态码。`Microsoft.AspNetCore.Http` 命名空间中的 `StatusCodes` 类为 HTTP 支持的所有状态码定义了字段。在清单中，我使用了 `Status404NotFound` 字段来返回代码 404，表示请求的资源不存在。

### 使用便捷类发送 404 结果

表 17-12 中显示的其他操作结果扩展或依赖于 `StatusCodeResult` 类，这提供了一种更便捷的方式来发送特定状态码。我可以使用更便捷的 `NotFoundResult` 类实现与清单 17-36 相同的效果，该类派生自 `StatusCodeResult`，并且可以使用控制器的 `NotFound` 便捷方法创建，如清单 17-37 所示。

```
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Http;
namespace ControllersAndActions.Controllers {
public class ExampleController : Controller {
public StatusCodeResult Index() => NotFound();
}
}
```

**清单 17-37.** 在 Controllers 文件夹的 `ExampleController.cs` 文件中生成 404 结果

### 单元测试：HTTP 状态码

`StatusCodeResult` 类遵循你在其他结果类型中看到的模式，并通过一组属性使其状态可用。在这种情况下，`StatusCode` 属性返回数字 HTTP 状态码，`StatusDescription` 属性返回关联的描述性字符串。以下测试方法针对清单 17-37 中的操作方法：

```
...
[Fact]
public void NotFoundActionMethod() {
// 安排
ExampleController controller = new ExampleController();
// 操作
StatusCodeResult result = controller.Index();
// 断言
Assert.Equal(404, result.StatusCode);
}
...
```

## 理解其他操作结果类



### 其他操作结果类

一些额外的操作结果类与我在其他章节中描述的 MVC 功能密切相关。表 17-13 列出了这些类以及描述它们所涉及功能的章节。

**表 17-13.** 其他操作结果类

| 名称 | 控制器方法 | 描述 |
| --- | --- | --- |
| `PartialViewResult` | `PartialView` | 此操作结果用于选择分部视图，如第 21 章所述。 |
| `ViewComponentResult` | `ViewComponent` | 此操作结果用于选择视图组件，如第 22 章所述。 |
| `EmptyResult` | `None` | 此操作结果类不执行任何操作，并向客户端生成空响应。 |
| `ChallengeResult` | `None` | 此操作结果用于强制执行请求中的安全策略。详见第 30 章。 |

## 总结

控制器是 MVC 设计模式中的关键构建块之一，也是 MVC 开发的核心。在本章中，您已经了解了如何使用基本的 C#类创建 POCO 控制器，以及如何从`Controller`基类提供的便利中受益。您看到了操作结果在 MVC 控制器中的作用，以及它们如何简化单元测试。我向您展示了从操作方法接收输入和生成输出的不同方式，并演示了使这一过程简单灵活的内置操作结果。在下一章中，我将描述一个让 ASP.NET Core 开发者最困惑但又是有效 MVC 开发所必需的功能：依赖注入。

