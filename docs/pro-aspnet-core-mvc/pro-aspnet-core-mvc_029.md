# 总结

在本章中，我描述了模型绑定过程，该过程用于使用正在处理的 HTTP 请求中的数据值为操作方法提供所需的参数。我解释了简单类型和复杂类型如何进行模型绑定，如何处理数组和集合，以及如何通过将属性应用于操作方法参数或模型类属性来控制模型绑定过程。在下一章中，我将介绍模型验证功能。

## 27. 模型验证

在上一章中，我向你展示了 MVC 如何通过模型绑定过程从 HTTP 请求创建模型对象。在该章中，我基于用户提供的数据是有效的这一前提进行讲解。实际情况是，用户经常会输入无效且无法使用的数据，这引出了本章的主题：模型验证。

模型验证是确保应用程序接收到的数据适合绑定到模型的过程，并且当数据不合适时，向用户提供有助于解释问题的有用信息。

该过程的第一部分，即检查接收到的数据，是维护领域模型完整性的关键方法之一。拒绝在领域上下文中无意义的数据可以防止应用程序中出现异常和不需要的状态。第二部分，即帮助用户纠正问题，同样重要。如果没有与应用程序交互所需的信息和反馈，用户会感到沮丧和困惑。在面向公众的应用程序中，这意味着用户将直接停止使用该应用程序。在企业应用程序中，这意味着用户的工作流程将受到阻碍。这两种结果都不理想，但幸运的是，MVC 为模型验证提供了广泛的支持。表 27-1 将模型验证置于上下文中。

**表 27-1.** 模型验证的上下文

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | 模型验证是确保请求中提供的数据在应用程序中有效可用的过程。 |
| 它为什么有用？ | 用户并不总是输入有效数据，在应用程序中使用这些数据可能会产生意外和不期望的错误。 |
| 如何使用它？ | 控制器检查验证过程的结果，并使用标记帮助器在显示给用户的视图中包含验证反馈。验证在模型绑定过程中自动执行，通常通过在控制器类中使用自定义验证或使用验证属性来补充。 |
| 是否有任何陷阱或限制？ | 测试验证代码的有效性非常重要，以确保它能防止应用程序可能接收到的所有值范围。 |
| 是否有替代方案？ | 没有，模型验证已紧密集成到 ASP.NET Core MVC 中。 |
| 自 MVC 5 以来是否有变化？ | 执行验证的基本方法与早期版本的 MVC 相同，但一些底层类和接口已更改。 |

表 27-2 总结了本章内容。

**表 27-2.** 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 显式验证模型 | 使用 `ModelState` 记录验证错误 | 1–11 |
| 生成验证错误摘要 | 将 `asp-validation-summary` 属性应用于 `div` 元素 | 12–14 |
| 更改默认模型绑定消息 | 在模型绑定消息提供程序中重新定义消息函数 | 15, 16 |
| 生成属性级验证错误 | 将 `asp-validation-for` 属性应用于 `span` 元素 | 17, 18 |
| 生成模型级验证错误 | 使用 `ModelState` 记录不与特定属性关联的验证错误，并在 `div` 元素中使用 `ModelOnly` 值作为 `asp-validation-summary` 属性 | 19–20 |
| 定义自验证模型 | 将数据验证属性应用于模型属性 | 21, 22 |
| 创建自定义验证属性 | 实现 `IModelValidator` 接口 | 23, 24 |
| 执行客户端验证 | 使用 jQuery 验证和 jQuery 非侵入式验证包 | 25, 26 |
| 执行远程验证 | 定义一个操作方法执行验证，并将 `Remote` 属性应用于模型属性 | 27, 28 |

## 准备示例项目

对于本章，我使用 ASP.NET Core Web 应用程序 (.NET Core) 模板创建了一个名为 `ModelValidation` 的新空项目。我将所需的 NuGet 包添加到 `project.json` 文件的 `dependencies` 部分，并在 `tools` 部分设置了 Razor 工具，如清单 27-1 所示。我删除了本章不需要的部分。

```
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
    "emitEntryPoint": true,
    "preserveCompilationContext": true
  },
  "runtimeOptions": {
    "configProperties": { "System.GC.Server": true }
  }
}
```

**清单 27-1.** 在 `project.json` 文件中添加包

清单 27-2 显示了 `Startup` 类，它配置了 NuGet 包提供的功能。

```
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;

namespace ModelValidation {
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

**清单 27-2.** `Startup.cs` 文件的内容

## 创建模型

我创建了 `Models` 文件夹，添加了一个名为 `Appointment.cs` 的类文件，并使用它来定义清单 27-3 中所示的类。



```csharp
using System;
using System.ComponentModel.DataAnnotations;
namespace ModelValidation.Models {
public class Appointment {
public string ClientName { get; set; }
[UIHint("Date")]
public DateTime Date { get; set; }
public bool TermsAccepted { get; set; }
}
}
```
**清单 27-3. `Models` 文件夹中 `Appointment.cs` 文件的内容**

`Appointment` 模型类定义了三个属性，我使用了 `UIHint` 特性来指示 `Date` 属性应表示为不含时间部分的日期。

## 创建控制器

我创建了 `Controllers` 文件夹，添加了一个名为 `HomeController.cs` 的类文件，并用它定义了清单 27-4 中所示的控制器，该控制器对 `Appointment` 模型类进行操作。

```csharp
using System;
using Microsoft.AspNetCore.Mvc;
using ModelValidation.Models;
namespace ModelValidation.Controllers {
public class HomeController : Controller {
public IActionResult Index() =>
View("MakeBooking", new Appointment { Date = DateTime.Now });
[HttpPost]
public ViewResult MakeBooking(Appointment appt) =>
View("Completed", appt);
}
}
```
**清单 27-4. `Controllers` 文件夹中 `HomeController.cs` 文件的内容**

`Index` 动作方法使用一个新的 `Appointment` 对象作为视图模型来渲染 `MakeBooking` 视图。在本章中，`MakeBooking` 动作方法更有趣，因为这是执行模型验证的方法。

> **注意**
> 示例应用程序非常简单，我没有定义存储库，也不需要添加任何代码来存储模型绑定过程产生的 `Appointment` 对象。尽管如此，务必牢记，验证模型的主要原因是防止错误或无意义的数据进入存储库并引发问题（无论是在尝试存储数据时，还是在稍后尝试处理数据时）。

## 创建布局和视图

本章中的一些示例需要一个简单的布局。我创建了 `Views/Shared` 文件夹，并向其中添加了 `_Layout.cshtml` 文件，其内容如清单 27-5 所示。

```html
<!DOCTYPE html>
<html>
<head>
    <title>模型验证</title>
    <link href="~/lib/bootstrap/dist/css/bootstrap.min.css" rel="stylesheet" />
</head>
<body>
    <div class="panel panel-primary">
        <div class="panel-heading">@RenderSection("scripts", false)</div>
        <div class="panel-body">
            @RenderBody()
        </div>
    </div>
</body>
</html>
```
**清单 27-5. `Views/Shared` 文件夹中 `_Layout.cshtml` 文件的内容**

为了给动作方法提供视图，我创建了 `Views/Home` 文件夹，并添加了一个名为 `MakeBooking.cshtml` 的文件，其标记如清单 27-6 所示。

```html
@model Appointment
@{ Layout = "_Layout"; }
<div class="panel-heading">预约</div>
<div class="panel-body">
    <form asp-action="MakeBooking" method="post">
        <div class="form-group">
            <label asp-for="ClientName">您的姓名：</label>
            <input asp-for="ClientName" class="form-control" />
        </div>
        <div class="form-group">
            <label asp-for="Date">预约日期：</label>
            <input asp-for="Date" class="form-control" />
        </div>
        <div class="checkbox">
            <label>
                <input asp-for="TermsAccepted" /> 我接受条款和条件
            </label>
        </div>
        <button type="submit" class="btn btn-primary">进行预约</button>
    </form>
</div>
```
**清单 27-6. `Views/Home` 文件夹中 `MakeBooking.cshtml` 文件的内容**

当 `Index.cshtml` 文件中包含的表单被回发到应用程序时，`MakeBooking` 动作方法会使用 `Views/Home` 文件夹中的 `Completed.cshtml` 视图显示用户创建的预约详情，该视图如清单 27-7 所示。

```html
@model Appointment
@{ Layout = "_Layout"; }
<div class="panel-heading">您的预约</div>
<div class="panel-body">
    <p>您的姓名是：@Model.ClientName</p>
    <p>您的预约日期是：@Model.Date.ToString("d")</p>
    <a asp-action="Index" class="btn btn-primary">进行另一个预约</a>
</div>
```
**清单 27-7. `Views/Home` 文件夹中 `Completed.cshtml` 文件的内容**

这些视图依赖 Bootstrap CSS 包来设置 HTML 元素的样式。为了将 Bootstrap 添加到项目中，我使用了 Bower 配置文件项模板创建了 `bower.json` 文件，并将 Bootstrap 包添加到了 `dependencies` 部分，如清单 27-8 所示。我还将 jQuery 添加到了项目中，稍后会在本章中使用它。

```json
{
  "name": "asp.net",
  "private": true,
  "dependencies": {
    "bootstrap": "3.3.6",
    "jquery": "2.2.4"
  }
}
```
**清单 27-8. 在 `bower.json` 文件中添加 Bootstrap 包**

最后的准备工作是在 `Views` 文件夹中创建 `_ViewImports.cshtml` 文件，该文件设置了内置的标记帮助程序以供 Razor 视图使用，并导入了模型命名空间，如清单 27-9 所示。

```csharp
@using ModelValidation.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```
**清单 27-9. `Views` 文件夹中 `_ViewImports.cshtml` 文件的内容**

您可能已经猜到，本章的示例围绕创建预约展开。您可以通过启动应用程序并请求默认 URL 来了解其工作原理。在表单中输入详细信息并单击“进行预约”按钮，会将数据发送到服务器，服务器执行模型绑定过程以创建一个 `Appointment` 对象，然后使用 `Completed.cshtml` 视图渲染该对象的详细信息，如图 27-1 所示。

![A338050_6_En_27_Fig1_HTML.jpg](img/A338050_6_En_27_Fig1_HTML.jpg)

**图 27-1. 使用示例应用程序**

## 理解模型验证的必要性

模型验证是对应用程序从客户端接收的数据强制执行要求的过程。如果没有验证，应用程序将尝试对接收到的任何数据进行操作，这可能导致立即出现的异常和意外行为，或者随着存储库中填充了错误、不完整或恶意数据而逐渐出现的长期问题。

目前，示例应用程序会接受用户提交的任何数据。为了维护应用程序和领域模型的完整性，在确认用户提供了可接受的 `Appointment` 对象之前，我需要满足以下三个条件：

* 用户必须提供姓名。
* 用户必须提供一个未来的日期。
* 用户必须选中复选框以接受条款和条件。

在接下来的部分中，我将演示如何通过检查应用程序接收到的数据，并在应用程序无法使用用户提交的数据时向用户提供反馈，从而使用模型验证来强制执行这些要求。

## 显式验证模型

验证模型最直接的方法是在动作方法中进行。在清单 27-10 中，我在 `MakeBooking` 动作方法中为 `Appointment` 类定义的每个属性添加了显式检查。

```csharp
using System;
using Microsoft.AspNetCore.Mvc;
using ModelValidation.Models;
using Microsoft.AspNetCore.Mvc.ModelBinding;
namespace ModelValidation.Controllers {
public class HomeController : Controller {
public IActionResult Index() =>
View("MakeBooking", new Appointment { Date = DateTime.Now });
[HttpPost]
public ViewResult MakeBooking(Appointment appt) {
if (string.IsNullOrEmpty(appt.ClientName)) {
ModelState.AddModelError(nameof(appt.ClientName),
"请输入您的姓名");
}
if (ModelState.GetValidationState("Date")
== ModelValidationState.Valid && DateTime.Now > appt.Date) {
ModelState.AddModelError(nameof(appt.Date),
"请输入一个未来的日期");
}
if (!appt.TermsAccepted) {
ModelState.AddModelError(nameof(appt.TermsAccepted),
"您必须接受条款");
}
if (ModelState.IsValid) {
return View("Completed", appt);
} else {
return View();
}
}
}
}
```
**清单 27-10. 在 `HomeController.cs` 文件中显式验证模型**

我检查模型绑定器分配给参数对象属性的值，并使用从 `Controller` 基类继承的 `ModelState` 属性返回的 `ModelStateDictionary` 对象注册发现的任何错误。

顾名思义，`ModelStateDictionary` 类是一个字典，用于跟踪模型对象的状态细节，重点是验证错误。表 27-3 描述了最重要的 `ModelStateDictionary` 成员。

**表 27-3. 选定的 `ModelStateDictionary` 成员**

| 名称 | 描述 |
|------|-------------|
| `IsValid` | 如果没有验证错误，则返回 `true`。 |
| `AddModelError(string key, string errorMessage)` | 为指定的模型属性注册一个验证错误。 |
| `GetValidationState(string key)` | 返回指定模型属性的验证状态。 |



`AddModelError(property, message)`
- 此方法用于为指定属性记录模型验证错误。

`GetValidationState(property)`
- 此方法用于确定特定属性是否存在模型验证错误，返回值为`ModelValidationState`枚举中的值。

`IsValid`
- 此属性在所有模型属性均有效时返回`true`，否则返回`false`。

以使用`ModelStateDictionary`为例，考虑`ClientName`属性的验证过程。

```
...
if (string.IsNullOrEmpty(appt.ClientName)) {
    ModelState.AddModelError(nameof(appt.ClientName), "Please enter your name");
}
...
```

验证目标之一是确保用户为该属性提供了值，因此我使用静态方法`string.IsNullOrEmpty`来测试模型绑定过程从请求中提取的属性值。如果`ClientName`属性为`null`或空字符串，则表明验证目标未达成，此时我调用`ModelState.AddModelError`方法注册一个验证错误，并指定属性名称（`ClientName`）和向用户显示的消息（`Please enter your name`）以说明问题性质。

模型绑定系统也会使用`ModelStateDictionary`来记录查找和赋值模型属性时出现的任何问题。`GetValidationState`方法用于检查模型属性是否已记录任何错误，这些错误可能来自模型绑定过程，也可能因为在操作方法中的显式验证过程中调用了`AddModelError`方法。`GetValidationState`方法返回`ModelValidationState`枚举中的一个值，该枚举定义了表 27-4 中描述的值。

**表 27-4. `ModelValidationState`值**

| 名称 | 描述 |
| --- | --- |
| `Unvalidated` | 此值表示尚未对模型属性执行验证，通常是因为请求中没有与属性名称对应的值。 |
| `Valid` | 此值表示与属性关联的请求值是有效的。 |
| `Invalid` | 此值表示与属性关联的请求值无效，不应使用。 |
| `Skipped` | 此值表示模型属性尚未处理，通常意味着验证错误过多，继续执行验证检查已无意义。 |

对于`Date`属性，我检查模型绑定过程是否报告了将浏览器发送的值解析为`DateTime`对象时出现问题，如下所示：

```
...
if (ModelState.GetValidationState("Date") == ModelValidationState.Valid
    && DateTime.Now > appt.Date) {
    ModelState.AddModelError(nameof(appt.Date), "Please enter a date in the future");
}
...
```

我对`Date`属性的验证目标是确保用户提供一个有效的未来日期。我使用`GetValidationState`方法检查模型绑定过程是否能够将请求值解析为`DateTime`对象，通过检查`ModelValidationState.Valid`值来实现。如果存在有效日期，则进一步检查该日期是否在未来，如果不是，则使用`AddModelError`方法记录验证问题。

在验证完模型对象中的所有属性后，我检查`ModelState.IsValid`属性以查看是否存在错误。如果在检查过程中调用了`Model.State.AddModelError`方法，或者模型绑定器在创建`Appointment`对象时遇到任何问题，此方法将返回`true`。

```
...
if (ModelState.IsValid) {
    return View("Completed", appt);
} else {
    return View();
}
...
```

如果`IsValid`属性返回`true`，则`Appointment`对象有效，此时操作方法会渲染`Completed.cshtml`视图。如果`IsValue`属性返回`false`，则存在验证问题，通过调用`View`方法渲染默认视图来处理。

### 向用户显示验证错误

通过调用`View`方法来处理验证错误可能看起来有些奇怪，但 MVC 提供给视图的上下文数据包含了模型验证错误的详细信息，这些信息会被用于转换`input`元素的标签助手自动检测和使用。

要了解其工作原理，请启动应用程序，并在不填写任何表单详细信息的情况下单击“Make Booking”按钮。浏览器窗口中不会显示任何可见变化，但如果您检查 MVC 从`POST`请求返回的 HTML，您会看到表单元素的`class`属性发生了变化。以下是表单提交前`ClientName`元素的样子：

```
<input class="form-control" id="ClientName" name="ClientName" type="text" value="">
```

以下是提交空表单后发送的`input`元素：

```
<input class="form-control input-validation-error" id="ClientName" name="ClientName" type="text" value="">
```

标签助手将验证失败的元素添加到`input-validation-error`类中，然后可以通过样式设置来向用户突出显示问题。

您可以通过在样式表中定义自定义 CSS 样式来实现这一点，但如果想使用 Bootstrap 等 CSS 库提供的内置验证样式，则需要额外做一些工作。添加到表单元素的类名无法更改，这意味着需要一些 JavaScript 代码来在 MVC 使用的名称和 Bootstrap 提供的 CSS 错误类之间进行映射。

> **提示**
> 使用这样的 JavaScript 代码可能会有些棘手，即使在使用 Bootstrap 等 CSS 库时，使用自定义 CSS 样式也很有诱惑力。但是，Bootstrap 中用于验证类的颜色可以通过使用主题或自定义包并定义自己的样式来覆盖，这意味着您必须确保对主题的任何更改都与您定义的任何自定义样式进行相应的更改。理想情况下，Microsoft 会在 ASP.NET Core MVC 的未来版本中使验证类名可配置，但在那之前，使用 JavaScript 应用 Bootstrap 样式比创建自定义样式表更稳健。

在清单 27-11 中，我向`MakeBooking`视图添加了 jQuery 代码，用于查找`input-validation-error`类中的元素，定位已分配了`form-group`类的最近父元素，并将该元素添加到`has-error`类中（Bootstrap 使用此类设置表单元素的错误颜色）。

```
@model Appointment
@{ Layout = "_Layout"; }
@section scripts {
<script>
$(document).ready(function () {
    $("input.input-validation-error")
        .closest(".form-group").addClass("has-error");
});
</script>
}
<h2>Book an Appointment</h2>
<form asp-action="MakeBooking" method="post">
    <div class="form-group">
        <label asp-for="ClientName">Your name:</label>
        <input asp-for="ClientName" class="form-control" />
    </div>
    <div class="form-group">
        <label asp-for="Date">Appointment Date:</label>
        <input asp-for="Date" class="form-control" />
    </div>
    <div class="form-group">
        <label asp-for="TermsAccepted">I accept the terms & conditions</label>
        <input asp-for="TermsAccepted" />
    </div>
    <button type="submit" class="btn btn-primary">Make Booking</button>
</form>
```

**清单 27-11. 在 MakeBooking.cshtml 文件中将元素分配给验证类**

当浏览器完成解析 HTML 文档中的所有元素后，jQuery 代码开始运行，其效果是突出显示已分配给`input-validation-error`类的`input`元素。您可以通过运行应用程序并提交未填写任何字段的表单来查看效果，结果如图 27-2 所示。

![A338050_6_En_27_Fig2_HTML.jpg](img/A338050_6_En_27_Fig2_HTML.jpg)

**图 27-2. 突出显示验证错误**

当您不输入任何数据就提交表单时，所有三个属性的错误都会被突出显示。只有在提交的数据能够被模型浏览器解析并通过`MakeBooking`操作方法中的显式验证检查时，用户才会看到`Completed.cshtml`视图。在此之前，提交表单将导致使用当前验证错误渲染`MakeBooking.cshtml`视图。



