# 总结

在本章中，我向您概述了高效的 MVC 程序员需要了解的关键 C# 语言特性。C# 是一种足够灵活的语言，通常有不同的方法来解决任何问题，但这些是您在 Web 应用程序开发过程中最常遇到的功能，并且会在本书的示例中反复出现。在下一章中，我将介绍 Razor 视图引擎，并解释如何在 MVC Web 应用程序中使用它来生成动态内容。

## 5. 使用 Razor

在 ASP.NET Core MVC 应用程序中，使用一个称为视图引擎的组件来生成发送给客户端的内容。默认的视图引擎称为 Razor，它处理带注释的 HTML 文件，以获取将动态内容插入发送到浏览器的输出中的指令。

在本章中，我将快速介绍 Razor 语法，以便您在看到 Razor 表达式时能够识别它们。我不打算在本章中提供详尽的 Razor 参考；请将其视为语法的速成课程。在本书的后续章节中，我将在其他 MVC 功能的背景下深入探讨 Razor。表 5-1 展示了 Razor 的上下文。

**表 5-1. Razor 的上下文**

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | Razor 是负责将数据合并到 HTML 文档中的视图引擎。 |
| 它为什么有用？ | 动态生成内容的能力对于编写 Web 应用程序至关重要。Razor 提供的功能使得使用 C# 语句与 ASP.NET Core MVC 的其余部分轻松协作。 |
| 如何使用它？ | Razor 表达式被添加到视图文件中的静态 HTML 中。这些表达式被求值以生成对客户端请求的响应。 |
| 是否有任何陷阱或限制？ | Razor 表达式几乎可以包含任何 C# 语句，并且很难决定逻辑应该属于视图还是控制器，这可能会侵蚀 MVC 模式核心的分离关注点。 |
| 是否有替代方案？ | 您可以编写自己的视图引擎，如我在第 21 章中所述。有一些第三方视图引擎可用，但它们往往适用于小众情况，并且不会吸引长期支持。 |
| 自 MVC 5 以来是否有变化？ | Razor 的工作方式与 MVC 5 基本相同，但有一些有用的增强功能。视图导入文件用于指定在处理视图时将搜索类型的命名空间，并且还定义了标签助手（我将在第 23 章中描述）的位置。 |

表 5-2 总结了本章内容。

**表 5-2. 章节总结**

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 访问视图模型 | 使用 `@Model` 表达式定义模型类型，使用 `@model` 表达式访问模型对象 | 6, 15, 18 |
| 使用类型名称而无需用命名空间限定它们 | 创建视图导入文件 | 7–8 |
| 定义将被多个视图使用的内容 | 使用布局 | 9–11 |
| 指定默认布局 | 使用视图启动文件 | 12–14 |
| 从控制器向视图传递视图模型之外的数据 | 使用视图包 | 16–17 |
| 有选择地生成内容 | 使用 Razor 条件表达式 | 19, 20 |
| 为数组或集合中的每个项目生成内容 | 使用 Razor `foreach` 表达式 | 21–22 |

## 准备示例项目

为了演示 Razor 的工作原理，我使用 `Empty` 模板创建了一个名为 `Razor` 的 ASP.NET Core Web 应用程序（.NET Core）项目，就像上一章一样。我通过编辑 `project.json` 文件的 `dependencies` 部分添加了 MVC 程序集，如清单 5-1 所示。

```json
...
"dependencies": {
"Microsoft.NETCore.App": {
"version": "1.0.0",
"type": "platform"
},
"Microsoft.AspNetCore.Diagnostics": "1.0.0",
"Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
"Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
"Microsoft.Extensions.Logging.Console": "1.0.0",
"Microsoft.AspNetCore.Mvc": "1.0.0"
},
...
```

**清单 5-1. 在 `project.json` 文件中添加 MVC 程序集**

当您保存对 `project.json` 文件的更改时，Visual Studio 会将 `Microsoft.AspNetCore.Mvc` 程序集添加到项目中。接下来，我在 `Startup.cs` 文件中使用其默认配置启用了 MVC，如清单 5-2 所示。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
namespace Razor {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app, IHostingEnvironment env,
ILoggerFactory loggerFactory) {
app.UseMvcWithDefaultRoute();
}
}
}
```

**清单 5-2. 在 `Startup.cs` 文件中启用 MVC**

### 定义模型

接下来，我创建了一个 `Models` 文件夹，并向其中添加了一个名为 `Product.cs` 的类文件，我用它来定义清单 5-3 中所示的简单模型类。


```csharp
namespace Razor.Models {
public class Product {
public int ProductID { get; set; }
public string Name { get; set; }
public string Description { get; set; }
public decimal Price { get; set; }
public string Category { set; get; }
}
}
```
*列表 5-3. Models 文件夹中 Product.cs 文件的内容*

## 创建控制器

我在 `Startup.cs` 文件中设置的默认配置遵循 MVC 约定，默认将请求发送到名为 `Home` 的控制器。我创建了一个 `Controllers` 文件夹，并在其中添加了一个名为 `HomeController.cs` 的类文件，用于定义列表 5-4 中所示的简单控制器。

```csharp
using Microsoft.AspNetCore.Mvc;
using Razor.Models;
namespace Razor.Controllers {
public class HomeController : Controller {
public ViewResult Index() {
Product myProduct = new Product {
ProductID = 1,
Name = "Kayak",
Description = "A boat for one person",
Category = "Watersports",
Price = 275 M
};
return View(myProduct);
}
}
}
```
*列表 5-4. Controllers 文件夹中 HomeController.cs 文件的内容*

该控制器定义了一个名为 `Index` 的操作方法，在该方法中，我创建并填充了一个 `Product` 对象的属性。我将 `Product` 对象传递给 `View` 方法，以便在渲染视图时将其用作模型。调用 `View` 方法时，我没有指定视图文件的名称，因此将使用该操作方法的默认视图。

