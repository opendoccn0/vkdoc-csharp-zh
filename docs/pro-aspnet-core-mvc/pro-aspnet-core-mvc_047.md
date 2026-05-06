# 自定义应用程序模型

MVC 有一些内置约定，在它用 `ControllerModel`、`PropertyModel`、`ActionModel` 和 `ParameterModel` 对象填充 `ApplicationModel` 以描述其发现的控制器时应用这些约定。

一些约定是显式的，例如从控制器类的名称中移除 `Controller`，并用它来设置 `ControllerModel` 对象的 `ControllerName` 属性。正是这个约定意味着您定义了一个诸如 `HomeController` 的类，但使用包含 `Home` 的 URL 段来定位它。

其他约定是隐式的，例如每个类用于创建一个控制器，每个方法用于创建一个操作。大多数 MVC 开发人员认为这些约定是理所当然的，并且不会刻意去思考它们，但应用程序模型的每个方面都可以更改。

在前面的章节中，我描述了更改 MVC 工作方式的属性，这些实际上是模型约定。表 31-8 描述了这些属性。

## 表 31-8. 更改默认应用程序约定的基本属性

| 名称 | 描述 |
| --- | --- |
| `ActionName` | 此属性允许显式指定 `ActionModel` 的 `ActionName` 属性的值，而不是从方法名称派生。 |
| `NonController` | 此属性阻止一个类被用来创建 `ControllerModel` 对象。 |



`NonAction`

此属性阻止方法被用于创建`ActionModel`对象。

在清单 31-8 中，我使用了`ActionName`属性来更改表示`HomeController`类中`List`方法所创建操作的名称。

```
using ConventionsAndConstraints.Models;
using Microsoft.AspNetCore.Mvc;
namespace ConventionsAndConstraints.Controllers {
public class HomeController : Controller {
public IActionResult Index() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
[ActionName("Details")]
public IActionResult List() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(List)
});
}
}
Listing 31-8.
Customizing the Application Model in the HomeController.cs File
```

我已指定应使用名称`Details`来创建操作，以替换默认名称`List`。您可以通过启动应用程序并请求`/Home/Details`URL 来查看效果。如图 31-2 所示，该请求由`List`方法处理。

![A338050_6_En_31_Fig2_HTML.jpg](img/A338050_6_En_31_Fig2_HTML.jpg)

Figure 31-2.

Customizing the application model

## 理解模型约定的作用

表 31-8 中描述的属性允许对应用程序模型进行基本更改，但其范围有限。对于更实质性的自定义，则需要模型约定（通常简称为约定）。

表 31-8 中的属性允许您在创建应用程序模型对象之前指定对其的更改，例如覆盖用于操作的名称。相比之下，创建模型约定允许您在模型对象创建后通过更改它们来修改应用程序模型，这允许应用更广泛的更改。有四种可用的模型约定，每种都由不同的接口定义，如表 31-9 所述。

Table 31-9.

The Application Model Convention Interfaces

| 名称 | 描述 |
| --- | --- |
| `IApplicationModelConvention` | 此接口用于将约定应用于`ApplicationModel`对象。 |
| `IControllerModelConvention` | 此接口用于将约定应用于应用程序模型中的`ControllerModel`对象。 |
| `IActionModelConvention` | 此接口用于将约定应用于应用程序模型中的`ActionModel`对象。 |
| `IParameterModelConvention` | 此接口用于将约定应用于应用程序模型中的`ParameterModel`对象。 |

所有四个接口的工作方式相同，只是它们在应用程序模型内操作的级别不同。例如，以下是`IControllerModelConvention`接口的定义：

```
namespace Microsoft.AspNetCore.Mvc.ApplicationModels {
public interface IControllerModelConvention {
void Apply(ControllerModel controller);
}
}
```

调用`Apply`方法是为了让模型约定有机会对其所应用的`ControllerModel`进行更改，该模型作为方法参数接收。其他接口也定义了`Apply`方法，每个方法接收它所修改类型的模型对象，例如`IActionModelConvention`接口接收`ActionModel`对象，`IParameterModelConvention`接口接收`ParameterModel`对象。

## 创建模型约定

控制器、操作和参数模型约定可以作为属性应用，这使得设置它们所应用更改的范围变得容易。作为演示，我创建了一个`Infrastructure`文件夹，并向其中添加了一个名为`ActionNamePrefixAttribute.cs`的类文件，用于定义清单 31-9 中所示的类。

```
using System;
using Microsoft.AspNetCore.Mvc.ApplicationModels;
namespace ConventionsAndConstraints.Infrastructure {
[AttributeUsage(AttributeTargets.Method, AllowMultiple = false)]
public class ActionNamePrefixAttribute : Attribute, IActionModelConvention {
private string namePrefix;
public ActionNamePrefixAttribute(string prefix) {
namePrefix = prefix;
}
public void Apply(ActionModel action) {
action.ActionName = namePrefix + action.ActionName;
}
}
}
Listing 31-9.
The Contents of the ActionNamePrefixAttribute.cs File in the Infrastructure Folder
```

`ActionNamePrefixAttribute`类派生自`Attribute`并实现了`IActionModelConvention`接口。其构造函数接受一个用作前缀的字符串，该前缀通过修改`Apply`方法接收的`ActionModel`对象的`ActionName`属性来应用。

**提示**

请注意，我已限制`ActionNamePrefix`属性的使用，使其只能应用于方法。当将模型约定作为属性应用时，控制器约定仅在应用于类时生效，操作约定仅在应用于方法时生效，参数约定仅在应用于参数时生效。在错误级别应用的约定将被忽略，而不会产生任何错误。为避免混淆，请使用`AttributeUsage`来限制您创建的属性的范围。

在清单 31-10 中，我将模型约定属性应用于`Home`控制器的一个操作方法。

```
using ConventionsAndConstraints.Models;
using Microsoft.AspNetCore.Mvc;
using ConventionsAndConstraints.Infrastructure;
namespace ConventionsAndConstraints.Controllers {
public class HomeController : Controller {
public IActionResult Index() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
[ActionNamePrefix("Do")]
public IActionResult List() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(List)
});
}
}
Listing 31-10.
Applying a Model Convention in the HomeController.cs File
```

当 MVC 执行其发现过程时，它将创建一个描述`List`方法的`ActionModel`对象，检测到`ActionNamePrefix`，并调用其`Apply`方法。您可以通过运行应用程序并请求`/Home/DoList`URL 来查看效果，该 URL 已替换了在默认约定下将定位到`List`方法的 URL，如图 31-3 所示。

![A338050_6_En_31_Fig3_HTML.jpg](img/A338050_6_En_31_Fig3_HTML.jpg)

Figure 31-3.

Applying a model convention

## 使用添加或删除模型的约定

模型约定的应用方式存在一个怪癖，即阻止它们在应用程序模型中添加或删除对象。例如，假设您想创建一个约定，使得某些方法可以通过两个不同的操作访问。为了演示这个问题，我向`Infrastructure`文件夹添加了一个名为`AddActionAttribute.cs`的类文件，并用它来定义清单 31-11 中所示的类。

```
using System;
using Microsoft.AspNetCore.Mvc.ApplicationModels;
namespace ConventionsAndConstraints.Infrastructure {
[AttributeUsage(AttributeTargets.Method, AllowMultiple = true)]
public class AddActionAttribute : Attribute, IActionModelConvention {
private string additionalName;
public AddActionAttribute(string name) {
additionalName = name;
}
public void Apply(ActionModel action) {
action.Controller.Actions.Add(new ActionModel(action) {
ActionName = additionalName
});
}
}
}
Listing 31-11.
The Contents of the AddActionAttribute.cs File in the Infrastructure Folder
```



此操作模型约定使用一个 `ActionModel` 构造函数，该函数复制现有对象的设置，然后更改新实例的 `ActionName` 属性。通过导航 `ActionModel.Controller` 属性，将新的 `ActionModel` 添加到控制器的操作集合中。在清单 31-12 中，你可以看到我如何将模型约定应用于 `Home` 控制器。

```
using ConventionsAndConstraints.Models;
using Microsoft.AspNetCore.Mvc;
using ConventionsAndConstraints.Infrastructure;
namespace ConventionsAndConstraints.Controllers {
public class HomeController : Controller {
public IActionResult Index() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
[AddAction("Details")]
public IActionResult List() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(List)
});
}
}
清单 31-12. 在 HomeController.cs 文件中应用模型约定
```

当你启动应用程序时，MVC 将开始其发现过程并报告以下错误：

```
InvalidOperationException: Collection was modified; enumeration operation may not execute.
```

模型约定试图在发现过程枚举操作模型对象集合时修改它们，这会导致异常。要避免此错误，需要采用不同的方法，如清单 31-13 所示。

```
using System;
using Microsoft.AspNetCore.Mvc.ApplicationModels;
using System.Linq;
namespace ConventionsAndConstraints.Infrastructure {
[AttributeUsage(AttributeTargets.Method, AllowMultiple = true)]
public class AddActionAttribute : Attribute {
public string AdditionalName { get; }
public AddActionAttribute(string name) {
AdditionalName = name;
}
}
[AttributeUsage(AttributeTargets.Class, AllowMultiple = false)]
public class AdditionalActionsAttribute : Attribute,
IControllerModelConvention {
public void Apply(ControllerModel controller) {
var actions = controller.Actions
.Select(a => new {
Action = a,
Names = a.Attributes.Select(attr =>
(attr as AddActionAttribute)?.AdditionalName)
});
foreach (var item in actions.ToList()) {
foreach (string name in item.Names) {
controller.Actions.Add(new ActionModel(item.Action) {
ActionName = name
});
}
}
}
}
}
清单 31-13. 在 AddActionAttribute.cs 文件中创建安全的模型约定
```

在操作模型约定中无法修改与控制器关联的操作集合，但我仍然需要某种方式来标记我所需的更改。因此，我将 `AddActionAttribute` 类仅作为一个属性，而不是一个模型约定。

在控制器模型约定中可以更改操作集合，这就是我创建 `AdditionalActionsAttribute` 类的原因。`Apply` 方法使用 LINQ 定位应用了 `AddActionAttribute` 类的方法，并使用指定的名称创建新的 `ActionModel` 对象。

此类最重要的部分是对 LINQ 结果调用 `ToList` 方法。

```
...
foreach (var item in actions.ToList()) {
...
```

此方法强制评估 LINQ 查询并将结果放入一个新集合中，这意味着 `foreach` 循环枚举的对象集与 MVC 在应用模型约定时枚举的对象集不同。如果没有 `ToList` 调用，我会收到与清单 31-12 中模型约定产生的相同错误消息；有了 `ToList` 调用，我就能创建新的操作模型对象。清单 31-14 展示了我如何将修订后的属性应用于 `Home` 控制器。

```
using ConventionsAndConstraints.Models;
using Microsoft.AspNetCore.Mvc;
using ConventionsAndConstraints.Infrastructure;
namespace ConventionsAndConstraints.Controllers {
[AdditionalActions]
public class HomeController : Controller {
public IActionResult Index() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
[AddAction("Details")]
public IActionResult List() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(List)
});
}
}
清单 31-14. 在 HomeController.cs 文件中应用修订后的模型约定
```

你可以通过启动应用程序并请求 `/Home/Details` 和 `/Home/List` URL 来查看修订后模型约定的效果。如图 31-4 所示，模型约定添加了一个由 `List` 方法处理的新操作，补充了默认创建的操作模型。

![A338050_6_En_31_Fig4_HTML.jpg](img/A338050_6_En_31_Fig4_HTML.jpg)

图 31-4. 创建操作模型的效果

## 理解模型约定执行顺序

模型约定按特定顺序应用，从最广泛的范围开始：首先应用控制器模型约定，然后是操作模型约定，最后是参数模型约定。为了演示此顺序，我将之前示例中创建的两个自定义约定应用于 `HomeController` 类的 `List` 方法，如清单 31-15 所示。

```
using ConventionsAndConstraints.Models;
using Microsoft.AspNetCore.Mvc;
using ConventionsAndConstraints.Infrastructure;
namespace ConventionsAndConstraints.Controllers {
[AdditionalActions]
public class HomeController : Controller {
public IActionResult Index() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
[ActionNamePrefix("Do")]
[AddAction("Details")]
public IActionResult List() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(List)
});
}
}
清单 31-15. 在 HomeController.cs 文件中应用多个模型约定
```

`AdditionalActions` 属性（一个控制器模型约定）首先被应用，并创建一个名为 `Details` 的新操作。接下来，应用 `ActionNamePrefix`（一个操作模型约定），它将 `Do` 前缀应用于与该方法关联的所有操作。结果是 `List` 方法实现了两个操作：`DoList` 和 `DoDetails`，可以通过 `/Home/DoList` 和 `/Home/DoDetails` URL 访问，如图 31-5 所示。

![A338050_6_En_31_Fig5_HTML.jpg](img/A338050_6_En_31_Fig5_HTML.jpg)

图 31-5. 模型约定执行顺序的效果

## 创建全局模型约定

如果你需要更改默认的模型约定，则可能必须对应用程序中的每个控制器、操作或参数都进行更改。如果是这种情况，你可以创建一个全局模型约定，而不必记住在每个控制器类上一致地应用属性。全局模型约定在 `Startup` 类中配置，如清单 31-16 所示。

```
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using ConventionsAndConstraints.Infrastructure;
namespace ConventionsAndConstraints {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddMvc().AddMvcOptions(options => {
options.Conventions.Add(new ActionNamePrefixAttribute("Do"));
options.Conventions.Add(new AdditionalActionsAttribute());
});
}
public void Configure(IApplicationBuilder app) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();
}
}
}
清单 31-16. 在 Startup.cs 文件中创建全局过滤器
```



`MvcOptions`对象通过`AddMvcOptions`扩展方法接收，并定义了一个`Conventions`属性。该属性返回一个列表集合，可以向其中添加模型约定对象。该列表全局应用了两种自定义模型约定，这意味着所有操作名称都将以`Do`为前缀，并且所有方法都将检查`AddAction`属性。由于这些模型约定是全局应用的，我已从`HomeController`类中移除了这些属性，如清单 31-17 所示。

```
using ConventionsAndConstraints.Models;
using Microsoft.AspNetCore.Mvc;
using ConventionsAndConstraints.Infrastructure;
namespace ConventionsAndConstraints.Controllers {
//[AdditionalActions]
public class HomeController : Controller {
public IActionResult Index() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
//[ActionNamePrefix("Do")]
[AddAction("Details")]
public IActionResult List() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(List)
});
}
}
清单 31-17. 在 HomeController.cs 文件中移除模型约定
```

全局模型约定在直接应用于类的约定之前应用。如果存在多个全局约定，则它们按注册顺序应用，而不考虑其类型。在清单 31-16 中，我先注册了操作模型约定，后注册了控制器模型约定，这意味着通过`AddAction`属性指定的`Details`操作是在`ActionNamePrefixAttribute`约定应用于所有操作名称之后创建的。结果是`List`方法实现了两个操作：`DoList`和`Details`，可以通过`/Home/DoList`和`/Home/Details`URL 访问，如图 31-6 所示。

![A338050_6_En_31_Fig6_HTML.jpg](img/A338050_6_En_31_Fig6_HTML.jpg)

图 31-6. 全局模型约定排序的效果

## 使用操作约束

操作约束决定一个操作方法是否适合处理特定请求，这可能会让你认为操作约束类似于我在第 19 章中描述的授权过滤器。

实际上，操作约束的使用要有限得多。当 MVC 收到 HTTP 请求时，它会经过一个选择过程来识别将用于处理该请求的操作方法。如果有多个操作可以处理该请求，那么 MVC 需要某种方式来决定使用哪一个，这就是操作约束的用武之地。表 31-10 将操作约束置于上下文中。

表 31-10. 将操作约束置于上下文中

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 操作约束是 MVC 用来确定请求是否可由特定操作处理的类。 |
| 为什么它们有用？ | 如果有两个或多个操作可以处理请求，那么 MVC 需要某种手段来决定哪一个最合适。操作约束用于提供该信息。 |
| 如何使用它们？ | 操作约束作为属性应用，这允许它们在应用程序中重用，并且意味着决定操作是否应处理请求的逻辑不必在操作方法本身中定义。 |
| 是否有任何陷阱或限制？ | 操作约束可能应用得过于宽泛，从而阻止请求被任何合适的操作方法处理，导致向客户端发送无用的`404 – Not Found`响应。 |
| 是否有替代方案？ | 如果你想在特定情况下限制对操作的访问，过滤器更有用，因为你可以将客户端重定向到显示有用错误页面的位置。 |
| 自 MVC 5 以来它们有变化吗？ | 操作约束现在是应用程序模型的一个组成部分，这在早期的 MVC 版本中是不存在的。 |

## 准备示例项目

操作约束的目的是帮助 MVC 在两个或多个相似的操作方法之间进行选择，当其中任何一个都可以用于处理请求时。这是我在清单 31-18 中通过向`Home`控制器添加一个新的操作方法所创建的情况。

```
using ConventionsAndConstraints.Models;
using Microsoft.AspNetCore.Mvc;
using ConventionsAndConstraints.Infrastructure;
namespace ConventionsAndConstraints.Controllers {
//[AdditionalActions]
public class HomeController : Controller {
public IActionResult Index() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
[ActionName("Index")]
public IActionResult Other() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Other)
});
//[ActionNamePrefix("Do")]
[AddAction("Details")]
public IActionResult List() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(List)
});
}
}
清单 31-18. 在 HomeController.cs 文件中创建两个同样合适的操作
```

我添加了一个名为`Other`的新方法，并应用了`ActionName`属性，使其产生一个名为`Index`的操作。我还更新了`Startup`类，以移除本章前面部分的全局模型约定，如清单 31-19 所示。

```
...
public void ConfigureServices(IServiceCollection services) {
services.AddMvc().AddMvcOptions(options => {
//options.Conventions.Add(new ActionNamePrefixAttribute("Do"));
//options.Conventions.Add(new AdditionalActionsAttribute());
});
}
...
清单 31-19. 在 Startup.cs 文件中移除模型约定
```

这意味着`Home`控制器上有两个名为`Index`的操作，如果你启动应用程序，你将看到如图 31-7 所示的错误，该错误表明 MVC 不知道应该使用哪个操作。

![A338050_6_En_31_Fig7_HTML.jpg](img/A338050_6_En_31_Fig7_HTML.jpg)

图 31-7. 创建两个同样合适的操作方法的效果

该错误在屏幕截图中可能难以阅读，以下是消息的相关部分：

```
AmbiguousActionException: Multiple actions matched. The following actions matched route data and had all constraints satisfied:
ConventionsAndConstraints.Controllers.HomeController.Index
ConventionsAndConstraints.Controllers.HomeController.Other
```

## 理解操作约束

操作约束用于告诉 MVC 一个操作方法是否可以用于处理请求，并实现`IActionConstraint`接口，该接口定义如下：

```
namespace Microsoft.AspNetCore.Mvc.ActionConstraints {
public interface IActionConstraint : IActionConstraintMetadata {
int Order { get; }
bool Accept(ActionConstraintContext context);
}
}
```

当 MVC 经历选择操作方法以处理请求的过程时，它会检查是否有与之关联的约束。如果有，则根据`Order`属性的值按顺序排列它们，并依次调用每个约束的`Accept`方法。如果任何约束从`Accept`方法返回`false`，则 MVC 知道该操作方法不能用于处理当前请求。

提示

`IActionConstraint`接口派生自`IActionConstraintMetadata`，后者是一个不定义任何成员的接口。它不直接使用，当你定义自定义约束时，应始终使用`IActionConstaint`接口；或者如果你想创建具有需要解析的依赖项的约束，则使用`IActionConstraintFactory`接口，如“解析操作约束中的依赖项”部分所述。



为了帮助动作约束做出判断，MVC 会向它们提供一个`ActionConstraintContext`类的实例作为上下文数据，该实例定义了表 31-11 中描述的属性。

**表 31-11. `ActionConstraintContext`属性**

| 名称 | 描述 |
| --- | --- |
| `Candidates` | 此属性返回一个`ActionSelectorCandidate`对象列表，这些对象描述了 MVC 为处理当前请求而筛选出的动作方法集合。 |
| `CurrentCandidate` | 此属性返回一个`ActionSelectorCandidate`对象，该对象描述了当前正在被约束评估的动作方法。 |
| `RouteContext` | 此属性返回一个`RouteContext`对象，该对象提供了关于路由数据（通过`RouteData`属性）和 HTTP 请求（通过`HttpContext`属性）的信息。 |

### 创建动作约束

最常见的约束类型是检查请求以确保满足某些策略，例如存在特定的 HTTP 头值。为了演示如何创建这种动作约束，我在示例项目的`Infrastructure`文件夹中添加了一个名为`UserAgentAttribute.cs`的类文件，并使用它来定义清单 31-20 中所示的类。

```csharp
using System;
using System.Linq;
using Microsoft.AspNetCore.Mvc.ActionConstraints;
namespace ConventionsAndConstraints.Infrastructure {
public class UserAgentAttribute : Attribute, IActionConstraint {
private string substring;
public UserAgentAttribute(string sub) {
substring = sub.ToLower();
}
public int Order { get; set; } = 0;
public bool Accept(ActionConstraintContext context) {
return context.RouteContext.HttpContext
.Request.Headers["User-Agent"]
.Any(h => h.ToLower().Contains(substring));
}
}
}
```
**清单 31-20. `Infrastructure`文件夹中`UserAgentAttribute.cs`文件的内容**

这是一个动作约束特性，当`User-Agent`头不包含指定字符串时，它会阻止请求匹配动作。在`Accept`方法中，我从`HttpContext`对象获取 HTTP 头，并使用 LINQ 来查看其中是否包含通过构造函数接收到的子字符串。

> **注意**：不要依赖`User-Agent`头来识别真实应用程序中的浏览器，因为头值通常具有误导性。例如，在我撰写本文时，当前版本的 Microsoft Edge 浏览器发送的`User-Agent`头包含`Android`、`Apple`、`Chrome`和`Safari`，这很容易让人误认为是其他浏览器。更可靠的方法是使用像 Modernizr ([`modernizr.com`](http://modernizr.com)) 这样的 JavaScript 库来检测你的应用程序所依赖的功能。

在清单 31-21 中，我将该约束应用到了`HomeController`类中的一个方法上。

```csharp
using ConventionsAndConstraints.Models;
using Microsoft.AspNetCore.Mvc;
using ConventionsAndConstraints.Infrastructure;
namespace ConventionsAndConstraints.Controllers {
//[AdditionalActions]
public class HomeController : Controller {
public IActionResult Index() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
[ActionName("Index")]
[UserAgent("Edge")]
public IActionResult Other() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Other)
});
//[ActionNamePrefix("Do")]
[AddAction("Details")]
public IActionResult List() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(List)
});
}
}
```
**清单 31-21. 在`HomeController.cs`文件中应用动作约束**

我将该特性应用到了`Other`方法上，并指定该动作不应允许接收其`User-Agent`头不包含`Edge`一词的请求。

如果你启动应用程序，并使用 Google Chrome 和 Microsoft Edge 浏览器请求`/Home/Index` URL，你会看到请求由不同的方法处理，如图 31-8 所示。

![A338050_6_En_31_Fig8_HTML.jpg](img/A338050_6_En_31_Fig8_HTML.jpg)

**图 31-8. 动作约束的效果**

### 理解约束对动作选择的影响

前面的例子揭示了使用约束的一个可能不那么明显的方面：对于一个请求，其`Accept`方法返回`true`的带有约束的动作，比没有应用任何约束的动作具有更高的优先级。

`Home`控制器定义了两个`Index`动作——分别由`Index`和`Other`方法创建——它们都可以用来处理`User-Agent`头包含字符串`Edge`的请求。之所以使用`Other`方法来处理来自 Edge 浏览器的请求，是因为它应用了一个约束，并且该约束的`Accept`方法返回了`true`。其思想是，一个具有约束且该约束已接受请求的动作，是比完全没有约束的动作更好的候选者。

### 创建比较性动作约束

通过`ActionConstraintContext`对象的`Candidates`和`CurrentCandidate`属性，约束可以获取到其他候选处理请求的动作的详细信息。每个潜在的匹配项都使用`ActionSelectorCandidate`类的实例来描述，该类定义了表 31-12 中所示的属性。

**表 31-12. `ActionSelectorCandidate`属性**

| 名称 | 描述 |
| --- | --- |
| `Action` | 此属性返回一个`ActionDescriptor`对象，该对象描述了候选动作。 |
| `Constraints` | 此属性返回一个`IActionConstraint`对象列表，该列表包含了已应用于候选动作的约束集合。 |

`ActionDescriptor`类通过表 31-13 中描述的属性来描述一个动作，其中许多属性与其他上下文对象提供的属性类似。

**表 31-13. 选定的`ActionDescriptor`属性**

| 名称 | 描述 |
| --- | --- |
| `Name` | 此属性返回动作的名称。 |
| `RouteConstraints` | 此属性返回一个`IList<IRouteConstraintProvider>`，用于限制路由如何定位到该动作。 |
| `Parameters` | 此属性返回一个`IList<PropertyModel>`，其中包含动作方法所需参数的描述。 |
| `ActionConstraints` | 此属性返回一个`IList<IActionConstraintMetadata>`，包含此动作的约束。 |

约束可以检查候选动作，并深入了解它们是如何以及在何处被应用的，这可以用来微调它们的工作方式。例如，考虑我在清单 31-22 中如何将约束应用于`Home`控制器。

```csharp
using ConventionsAndConstraints.Models;
using Microsoft.AspNetCore.Mvc;
using ConventionsAndConstraints.Infrastructure;
namespace ConventionsAndConstraints.Controllers {
public class HomeController : Controller {
public IActionResult Index() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Index)
});
[ActionName("Index")]
[UserAgent("Edge")]
public IActionResult Other() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(Other)
});
[UserAgent("Edge")]
public IActionResult List() => View("Result", new Result {
Controller = nameof(HomeController),
Action = nameof(List)
});
}
}
```
**清单 31-22. 在`HomeController.cs`文件中将约束应用于控制器**



