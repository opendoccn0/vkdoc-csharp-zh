# 总结

在本章中，我向您展示了 ASP.NET Core Identity 支持的一些高级功能。我演示了自定义用户属性的使用，以及如何使用数据库迁移来更新数据库模式以支持这些属性。我解释了声明的工作原理，以及如何使用它们通过策略创建更灵活的用户授权方式。我还解释了如何使用策略来控制对应用程序管理的单个资源的访问。在本章的最后，我向您展示了如何通过 Google 对用户进行身份验证，这建立在声明使用背后的理念之上。在下一章中，我将向您展示 MVC 应用程序中使用的一些最重要的约定是如何实际实现的，以及如何在您自己的应用程序中自定义它们。

## 31. 模型约定和操作约束

在本书中，我一直强调 MVC 开发中不存在魔法，只需稍微窥探幕后，就能发现一切是如何协同工作，以提供我在前几章中描述的功能。

在本书的最后一章中，我将介绍两个有用的功能，它们允许您自定义 MVC 应用程序的工作方式。模型约定允许您替换用于创建控制器和操作的约定，覆盖默认应用的约定。操作约束允许您指定一个操作可以用于哪种类型的请求，这为 MVC 在选择处理请求的操作时提供了指导。

如果您愿意，可以跳过本章（您可能想跳过，因为某些部分内容较为繁重），但请记住，当您的应用程序出现异常行为时，可以回过头来参考。您可能不需要经常使用我在本章中描述的功能——甚至根本用不到——但您对 MVC 工作原理了解得越多，就越有能力在问题出现时处理它们。表 31-1 总结了本章内容。

表 31-1. 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 自定义应用程序模型 | 使用内置属性之一或创建自定义模型约定 | 1–15 |
| 在整个应用程序中应用自定义 | 定义全局模型约定 | 16, 17 |
| 区分两个可能处理请求的操作方法 | 使用操作约束 | 18–26 |

## 准备示例项目

对于本章，我使用了 ASP.NET Core Web 应用程序（.NET Core）模板创建了一个名为 `ConventionsAndConstraints` 的新空项目。我将所需的 NuGet 包添加到了 `project.json` 文件的 `dependencies` 部分，并在 `tools` 部分设置了 Razor 工具，如清单 31-1 所示。我删除了本章不需要的部分。

```json
{
"dependencies": {
"Microsoft.NETCore.App": {
"version": "1.0.0",
"type": "platform"
},
"Microsoft.AspNetCore.Diagnostics": "1.0.0",
"Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
"Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
"Microsoft.Extensions.Logging.Console": "1.0.0",
"Microsoft.AspNetCore.Mvc": "1.0.0",
"Microsoft.AspNetCore.StaticFiles": "1.0.0",
"Microsoft.AspNetCore.Razor.Tools": {
"version": "1.0.0-preview2-final",
"type": "build"
}
},
"tools": {
"Microsoft.AspNetCore.Razor.Tools": "1.0.0-preview2-final",
"Microsoft.AspNetCore.Server.IISIntegration.Tools": "1.0.0-preview2-final"
},
"frameworks": {
"netcoreapp1.0": {
"imports": ["dotnet5.6","portable-net45+win8"]
}
},
"buildOptions": {
"emitEntryPoint": true, "preserveCompilationContext": true
},
"runtimeOptions": {
"configProperties": { "System.GC.Server": true }
}
}
```

清单 31-1. 在 `project.json` 文件中添加包

清单 31-2 展示了 `Startup` 类，该类配置了 NuGet 包提供的功能。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
namespace ConventionsAndConstraints {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc();
}
public void Configure(IApplicationBuilder app) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
```

清单 31-2. `Startup.cs` 文件的内容

## 创建视图模型、控制器和视图

对于本章中的许多示例，了解用于响应请求的方法会很有帮助。为此，我创建了一个 `Models` 文件夹，并在其中添加了一个名为 `Result.cs` 的类文件，用于定义清单 31-3 中所示的类。该类将允许本章中的控制器向视图传递关于请求处理方式的信息。

```csharp
using System.Collections.Generic;
namespace ConventionsAndConstraints.Models {
public class Result {
public string Controller { get; set; }
public string Action { get; set; }
}
}
```

清单 31-3. `Models` 文件夹中 `Result.cs` 文件的内容

本章我只需要一个控制器和一个视图。我创建了 `Controllers` 文件夹，添加了一个名为 `HomeController.cs` 的类文件，并用它来定义清单 31-4 中所示的类。

```csharp
using ConventionsAndConstraints.Models;
using Microsoft.AspNetCore.Mvc;
namespace ConventionsAndConstraints.Controllers {
public class HomeController : Controller {
public IActionResult Index() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
public IActionResult List() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(List)
});
}
}
```

清单 31-4. `Controllers` 文件夹中 `HomeController.cs` 文件的内容

该控制器中的两个操作方法都渲染一个名为 `Result` 的视图。我通过创建 `Views/Home` 文件夹并添加一个包含清单 31-5 所示标记的视图文件来定义该视图。

```html
@model Result
@{ Layout = null; }

Result

Controller:@Model.Controller
Action:@Model.Action
```

清单 31-5. `Views/Home` 文件夹中 `Result.cshtml` 文件的内容

该视图依赖 Bootstrap CSS 包来设置 HTML 元素的样式。为了将 Bootstrap 添加到项目中，我使用了 Bower 配置文件项模板创建了 `bower.json` 文件，并将 Bootstrap 包添加到了 `dependencies` 部分，如清单 31-6 所示。

```json
{
"name": "asp.net",
"private": true,
"dependencies": {
"bootstrap": "3.3.6"
}
}
```

清单 31-6. 在 `bower.json` 文件中添加 Bootstrap 包

最后的准备工作是在 `Views` 文件夹中创建 `_ViewImports.cshtml` 文件，该文件设置了在 Razor 视图中使用的内置标签助手，并导入了模型命名空间，如清单 31-7 所示。

# 使用应用程序模型和模型约定

MVC 倾向于约定优于配置，这就是为什么你可以简单地创建一个名称以 `Controller` 结尾的类，然后开始定义操作方法。在运行时，MVC 使用一个发现过程来定位应用程序中的所有控制器和操作，并检查它们是否使用了诸如过滤器之类的功能。

发现过程的最终结果是应用程序模型，它由描述每个已发现的控制器类、操作方法和参数的对象组成。MVC 所依赖的约定在构建应用程序模型时被应用。例如，当发现一个控制器类时，该类的名称被用作模型中代表它的控制器的基础；换句话说，`HomeController` 类被用来创建一个 `Home` 控制器。当路由系统识别出一个必须由 `Home` 控制器处理的请求时，正是应用程序模型提供了到 `HomeController` 类的映射。

应用程序模型可以使用模型约定进行自定义，模型约定是检查应用程序模型内容并进行调整的类，例如合成新的操作或更改用于创建控制器的类的方式。在接下来的章节中，我将解释应用程序模型的结构，介绍不同类型的模型约定，并演示使用约定的方法。表 31-2 将应用程序模型和模型约定置于上下文中。

## 表 31-2. 将应用程序模型和模型约定置于上下文中

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 应用程序模型是对应用程序中已发现的控制器和操作的完整描述。模型约定允许对应用程序模型应用自定义更改。 |
| 它们为什么有用？ | 模型约定很有用，因为它们允许更改类和方法映射到控制器和操作的方式。还可以执行其他自定义，例如限制操作接受的 HTTP 方法或应用操作约束（本章后面会介绍）。 |
| 如何使用它们？ | 模型约定使用一系列接口（将在以下章节中描述）来定义，并作为特性应用或在 `Startup` 类中进行配置。 |
| 是否有任何陷阱或限制？ | 模型约定的应用方式存在一些奇怪之处，将在以下章节中描述。 |
| 是否有替代方案？ | 没有，但如果默认的应用程序模型不适合你的需求，你可以引入自己的组件来创建自定义的应用程序模型。 |
| 自 MVC 5 以来它们是否发生了变化？ | 应用程序模型是 MVC 的新增内容。 |

# 理解应用程序模型

## 应用程序模型

在发现过程中，MVC 会创建一个 `ApplicationModel` 类的实例，并用其发现的控制器和操作的详细信息填充该实例。发现过程完成后，将应用模型约定以进行您指定的任何自定义更改。理解应用程序模型的起点是检查 `Microsoft.AspNetCore.Mvc.ApplicationModels.ApplicationModel` 类定义的属性，这些属性在表 31-3 中进行了描述。

## 表 31-3. 选定的 `ApplicationModel` 属性

| 名称 | 描述 |
| --- | --- |
| `Controllers` | 此属性返回一个 `IList<ControllerModel>`，其中包含应用程序中的所有控制器。 |
| `Filters` | 此属性返回一个 `IList<IFilterMetadata>`，其中包含应用程序中的全局筛选器。 |

> **注意：** 这看起来可能是一个枯燥的起点，特别是如果您想深入了解细节，但值得花点时间来体会本节描述的类是如何完整地描述 MVC 应用程序核心部分的。理解应用程序模型的工作原理将帮助您理解更高级的功能如何在幕后工作，这将使您能够更好地诊断问题，当您在项目中遇到意外结果时。

本章的重要属性是 `Controllers`，它返回一个列表，其中包含一个 `ControllerModel` 对象，对应于在应用程序中发现的每个控制器。表 31-4 描述了最重要的 `ControllerModel` 属性。

## 表 31-4. 选定的 `ControllerModel` 属性

| 名称 | 描述 |
| --- | --- |
| `ControllerName` | 此 `string` 属性定义控制器的名称。此名称将用于匹配 `controller` 路由段。 |
| `ControllerType` | 此 `TypeInfo` 定义控制器类的类型。 |
| `ControllerProperties` | 此属性返回一个 `IList<PropertyModel>`，描述控制器定义的所有属性，如表 31-5 所述。 |
| `Actions` | 此属性返回一个 `IList<ActionModel>`，描述控制器定义的所有操作，如表 31-6 所述。 |
| `Filters` | 此属性返回一个 `IList<IFilterMetadata>`，其中包含应用于控制器中所有操作的筛选器。 |
| `RouteConstraints` | 此属性返回一个 `IList<IRouteConstraintProvider>`，用于限制路由如何定位控制器定义的操作。 |
| `Selectors` | 此属性返回一个 `IList<SelectorModel>`，其中包含操作约束（在“使用操作约束”一节中描述）以及通过属性应用于控制器的路由信息的详细信息，如第 15 章所述。 |

您可以看到 MVC 的一些核心功能是如何通过应用程序模型类捕获的。例如，`ControllerName` 属性用于设置路由系统将用于匹配 URL 的名称，而 `ControllerType` 属性用于设置该名称所关联的控制器类。

`ControllerProperties` 属性返回一个 `PropertyModel` 对象列表，每个对象描述控制器定义的一个属性。表 31-5 描述了最重要的 `PropertyModel` 属性。

## 表 31-5. 选定的 `PropertyModel` 属性

| 名称 | 描述 |
| --- | --- |
| `PropertyName` | 此 `string` 属性返回属性的名称。 |
| `Attributes` | 此属性返回已应用于该属性的属性列表。 |

`Actions` 属性返回一个 `ActionModel` 对象列表，每个对象描述由单个控制器类定义的一个操作方法。表 31-6 描述了 `ActionModel` 类最重要的属性。

## 表 31-6. 选定的 `ActionModel` 属性

| 名称 | 描述 |
| --- | --- |
| `ActionName` | 此 `string` 属性定义操作的名称，该名称将用于匹配 `action` 路由段。 |
| `ActionMethod` | 此 `MethodInfo` 属性用于指定实现该操作的方法。 |
| `Controller` | 此属性返回 `ControllerModel`，描述此操作所属的控制器。 |
| `Filters` | 此属性返回一个 `IList<IFilterMetadata>`，其中包含应用于该操作的筛选器。 |
| `Parameters` | 此属性返回一个 `IList<PropertyModel>`，其中包含操作方法所需参数的描述。 |
| `RouteConstraints` | 此属性返回一个 `IList<IRouteConstraintProvider>`，用于限制路由如何定位该操作。 |
| `Selectors` | 此属性返回一个 `IList<SelectorModel>`，其中包含操作约束（在“使用操作约束”一节中描述）以及通过属性应用于控制器的路由信息的详细信息，如第 15 章所述。 |

最后一级细节通过 `Parameters` 属性访问，该属性返回一个 `ParameterModel` 对象列表，描述操作方法定义的每个参数。表 31-7 描述了 `ParameterModel` 类最重要的属性。

## 表 31-7. 选定的 `ParameterModel` 属性

| 名称 | 描述 |
| --- | --- |
| `ParameterName` | 此 `string` 属性用于参数的名称。 |
| `ParameterInfo` | 此 `PropertyInfo` 属性用于指定参数。 |
| `BindingInfo` | 此 `BindingInfo` 属性用于配置模型绑定过程，如第 27 章所述。 |

这些类型——`ApplicationModel`、`ControllerModel`、`PropertyModel`、`ActionModel` 和 `ParameterModel`——用于描述应用程序中控制器类的各个方面，以及它们的方法、属性和每个方法定义的参数。

---

**清单 31-7. `Views` 文件夹中 `_ViewImports.cshtml` 文件的内容**

```
@using ConventionsAndConstraints.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

如果你启动应用程序，将会看到图 31-1 所示的结果。

![A338050_6_En_31_Fig1_HTML.jpg](img/A338050_6_En_31_Fig1_HTML.jpg)

图 31-1. 运行示例应用程序