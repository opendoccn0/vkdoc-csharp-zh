# 模型验证

在上一章中，我向你展示了 MVC 框架如何通过模型绑定过程从 HTTP 请求创建模型对象。在那整章中，我都是基于用户提供的数据是有效的前提进行讲解的。实际情况是，用户经常会输入无效且无法使用的数据，这便引出了本章的主题：*模型验证*。

模型验证是确保应用程序接收到的数据适合绑定到模型的过程，并且当数据不适合时，向用户提供有助于解释问题的有用信息。

该过程的第一部分，即检查接收到的数据，是维护领域模型完整性的关键方法之一。拒绝在领域上下文中无意义的数据可以防止应用程序中出现异常和不期望的状态。第二部分，即帮助用户纠正问题，同样重要。如果没有与应用程序交互所需的信息和反馈，用户会感到沮丧和困惑。在面向公众的应用程序中，这意味着用户将直接停止使用该应用程序。在企业应用程序中，这意味着用户的工作流程将受到阻碍。这两种结果都不可取。幸运的是，MVC 框架为模型验证提供了广泛的支持。我将向你展示如何使用基本功能，然后演示一些微调验证过程的高级技术。表 25-1 提供了本章的总结。

表 25-1. 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 显式验证模型 | 使用 `ModelState` 对象记录验证错误。 | 1–7 |
| 生成验证错误摘要 | 使用 `Html.ValidationSummary` 辅助方法。 | 8–10 |
| 显示属性级验证错误 | 使用 `Html.ValidationMessageFor` 辅助方法。 | 11 |
| 在模型类中定义验证规则 | 将特性应用于模型类的属性。 | 12 |
| 创建自定义验证特性 | 从 `ValidationAttribute` 类派生。 | 13–19 |
| 定义自验证模型 | 实现 `IValidatableObject` 接口。 | 20 |
| 使用客户端验证 | 将 Microsoft 非侵入式验证包添加到应用程序。 | 21–23 |
| 执行远程验证 | 定义一个返回 `JsonResult` 的操作方法，并将 `Remote` 特性添加到要验证的模型属性上。 | 24, 25 |

## 准备示例项目

对于本章，我使用 Visual Studio 空模板创建了一个名为 `ModelValidation` 的新项目，并勾选了添加核心 MVC 文件夹和引用的选项。创建项目后，我在 `Models` 文件夹中添加了一个名为 `Appointment.cs` 的新类文件，你可以在清单 25-1 中看到其内容。

清单 25-1. `Appointment.cs` 文件的内容

```csharp
using System;
using System.ComponentModel.DataAnnotations;

namespace ModelValidation.Models {
    public class Appointment {

public string ClientName { get; set; }

[DataType(DataType.Date)]
        public DateTime Date { get; set; }

public bool TermsAccepted { get; set; }
    }
}
```

`Appointment` 模型类定义了三个属性，我使用了 `DataType` 特性来指示 `Date` 属性应表示为不带时间组件的日期。我还为示例项目创建了一个 `Home` 控制器，并定义了操作 `Appointment` 模型类的操作方法，如清单 25-2 所示。

清单 25-2. `HomeController.cs` 文件的内容

```csharp
using System;
using System.Web.Mvc;
using ModelValidation.Models;

namespace ModelValidation.Controllers {
    public class HomeController : Controller {

public ViewResult MakeBooking() {
            return View(new Appointment { Date = DateTime.Now });
        }

[HttpPost]
        public ViewResult MakeBooking(Appointment appt) {

// 在实际项目中，此处应有将新 Appointment 存储到
            // 仓库的语句

return View("Completed", appt);
        }
    }
}
```

我定义了两个版本的 `MakeBooking` 操作方法。最值得关注的是应用了 `HttpPost` 特性的版本，因为此版本将使用模型绑定来构造 `Appointment` 参数对象。

注意：我添加了一条注释，用于指示在实际应用中，放置用于存储模型绑定器将创建的 `Appointment` 对象详细信息的语句的位置。我不会创建存储库，因为我希望专注于模型绑定和验证过程。但重要的是要记住，验证模型的主要原因是防止错误或无意义的数据被放入存储库并引发问题（无论是在尝试存储数据时，还是在稍后尝试处理数据时）。

## 创建布局

对于本章中的一些示例，我需要一个简单的布局。我创建了 `Views/Shared` 文件夹，并向其中添加了 `_Layout.cshtml` 文件，其内容见清单 25-3。

清单 25-3. `_Layout.cshtml` 文件的内容

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <style type="text/css">
        .field-validation-error { color: #f00;}
        .validation-summary-errors { color: #f00; font-weight: bold;}
         .input-validation-error { border: 2px solid #f00; background-color: #fee; }
        input[type="checkbox"].input-validation-error { outline: 2px solid #f00; }
    </style>
</head>
<body>
    @RenderBody()
</body>
</html>
```

我还创建了一个视图启动文件，以便布局自动应用于视图。我向 `Views` 文件夹添加了一个名为 `_ViewStart.cshtml` 的新视图文件，该新文件的内容见清单 25-4。（我在第 5 章中作为 Razor 功能概述的一部分介绍了视图启动文件。）

清单 25-4. `_ViewStart.cshtml` 文件的内容

```csharp
@{
    Layout = "∼/Views/Shared/_Layout.cshtml";
}
```

## 创建视图

为了完成准备工作，我创建了两个视图来支持操作方法，这两个视图都位于 `/Views/Home` 文件夹中。在清单 25-5 中，你可以看到 `MakeBooking.cshtml` 文件的内容，其中包含一个允许用户创建新预约的表单。

清单 25-5. `MakeBooking.cshtml` 文件的内容

```html
@model ModelValidation.Models.Appointment
@{
    ViewBag.Title = "Make A Booking";
}
<h4>Book an Appointment</h4>

@using (Html.BeginForm()) {
    <p>Your name: @Html.EditorFor(m => m.ClientName)</p>
    <p>Appointment Date: @Html.EditorFor(m => m.Date)</p>
    <p>@Html.EditorFor(m => m.TermsAccepted) I accept the terms & conditions</p>
    <input type="submit" value="Make Booking" />
}
```

当表单回发到应用程序时，`MakeBooking` 操作方法使用 `Completed.cshtml` 视图显示用户创建的预约详情，该视图见清单 25-6。

清单 25-6. `Completed.cshtml` 文件的内容

```
@model ModelValidation.Models.Appointment
@{
    ViewBag.Title = "Completed";
}
<h4>Your appointment is confirmed</h4>
<p>Your name is: <b>@Html.DisplayFor(m => m.ClientName)</b></p>
<p>The date of your appointment is: <b>@Html.DisplayFor(m => m.Date)</b></p>
```

你可能已经猜到，本章的示例围绕创建预约展开。你可以通过启动应用程序并导航到`/Home/MakeBooking` URL 来了解其工作原理。在表单中输入详细信息并单击“提交”按钮，数据将被发送到服务器，服务器执行模型绑定过程以创建`Appointment`对象，然后使用`Completed.cshtml`视图渲染该对象的详细信息，如图 25-1 所示。

![9781430265290_Fig25-01.jpg](img/9781430265290_Fig25-01.jpg)

图 25-1. 使用示例应用程序

目前，应用程序会接受用户提交的任何数据，但为了维护应用程序和领域模型的完整性，在确定用户提供了可接受的`Appointment`对象之前，我需要满足三个条件：

*   用户必须提供姓名。

*   用户必须提供未来的日期（格式为`mm/dd/yyyy`）。

*   用户必须已勾选复选框以接受条款和条件。

模型验证就是强制执行这些要求的过程。在以下各节中，我将向你展示用于检查用户提供的数据的不同技术，并在应用程序无法使用用户提交的数据时向用户提供反馈。

## 显式验证模型

验证模型最直接的方法是在操作方法中进行。清单 25-7 展示了如何在`HomeController.cs`文件中`MakeBooking`操作方法的`HttpPost`版本中，为`Appointment`类定义的每个属性添加显式检查。

***清单 25-7***. 在`HomeController.cs`文件中显式验证模型

```
using System;
using System.Web.Mvc;
using ModelValidation.Models;

namespace ModelValidation.Controllers {
    public class HomeController : Controller {

        public ViewResult MakeBooking() {
            return View(new Appointment { Date = DateTime.Now });
        }

        [HttpPost]
        public ViewResult MakeBooking(Appointment appt) {

            if (string.IsNullOrEmpty(appt.ClientName)) {
                ModelState.AddModelError("ClientName", "Please enter your name");
            }

            if (ModelState.IsValidField("Date") && DateTime.Now > appt.Date) {
                ModelState.AddModelError("Date", "Please enter a date in the future");
            }

            if (!appt.TermsAccepted) {
                ModelState.AddModelError("TermsAccepted", "You must accept the terms");
            }

            if (ModelState.IsValid) {
                // statements to store new Appointment in a
                // repository would go here in a real project
                return View("Completed", appt);
            } else {
                return View();
            }
        }
    }
}
```

我检查模型绑定器分配给参数对象属性的值，并将发现的任何错误注册到`ModelState`属性中，控制器从其基类继承该属性。例如，考虑我如何检查`ClientName`属性：

```
...
if (string.IsNullOrEmpty(appt.ClientName)) {
    ModelState.AddModelError("ClientName", "Please enter your name");
}
...
```

我希望用户为此属性提供一个值，因此我使用静态方法`string.IsNullOrEmpty`来检查该属性。如果我没有收到值，则使用`ModelState.AddModelError`方法指定存在问题的属性名称（`ClientName`）以及应显示给用户以帮助他们纠正问题的消息（`Please enter your name`）。

我可以通过使用`ModelState.IsValidField`属性来检查模型绑定器是否能够为属性赋值。我对`Date`属性执行此操作，以确保模型绑定器能够解析用户提交的值；如果无法从请求数据中解析出任何值，则无需执行额外检查或报告额外错误。

在验证了模型对象中的所有属性之后，我读取`ModelState.IsValid`属性以查看是否存在错误。如果我在检查期间调用了`ModelState.AddModelError`方法，或者模型绑定器在创建`Appointment`对象时遇到任何问题，此方法将返回`true`：

```
...
if (ModelState.IsValid) {
    // statements to store new Appointment in a
    // repository would go here in a real project
    return View("Completed", appt);
} else {
    return View();
}
...
```

我知道如果`IsValid`属性没有报告任何问题，我就拥有一个有效的`Appointment`对象，并且可以渲染`Completed.cshtml`视图（在实际项目中，还会将`Appointment`对象存储到仓库中）。如果`IsValid`属性返回`false`，则说明存在问题，我会通过调用`View`方法来渲染默认视图来处理。

## 向用户显示验证错误

通过调用`View`方法来处理验证错误可能看起来有些奇怪，但我在`MakeBooking.cshtml`视图中用于生成输入元素的模板化视图助手会检查视图模型是否存在验证错误。

如果相应属性报告了错误，这些助手会向输入元素添加一个名为`input-validation-error`的 CSS 类，这就是我在创建示例项目时向布局添加以下 CSS 样式的原因：

```
...
.input-validation-error { border: 2px solid #f00; background-color: #fee; }
input[type="checkbox"].input-validation-error { outline: 2px solid #f00; }
...
```

第一个样式为存在错误的任何元素设置了红色边框和粉色背景的效果。第二个样式为复选框元素应用了红色边框。这些元素难以设置样式，通常需要特殊处理。你可以通过启动应用程序、导航到`/Home/MakeBooking` URL，并在不输入任何数据的情况下点击“Make Booking”按钮来测试显式验证方法。结果如图 25-2 所示。

![9781430265290_Fig25-02.jpg](img/9781430265290_Fig25-02.jpg)

图 25-2. 错误导致元素高亮显示

### 设置复选框样式

设置复选框样式可能很困难，尤其是在较旧的浏览器中。我在`_Layout.cshtml`中定义的 CSS 样式的替代方案是，用自定义模板替换布尔编辑器模板（如`~/Views/Shared/EditorTemplates/Boolean.cshtml`文件），并将复选框包裹在另一个更易于设置样式的元素中。以下是我使用的模板类型，你可以根据自己的应用程序进行调整：
```

```
@model bool?
@if (ViewData.ModelMetadata.IsNullableValueType) {
    @Html.DropDownListFor(m => m, new SelectList(new[] { "Not Set", "True", "False" }, Model))
} else {
    ModelState state = ViewData.ModelState[ViewData.ModelMetadata.PropertyName];
    bool value = Model ?? false;
    if (state != null && state.Errors.Count > 0) {
        <span class="input-validation-error" style="padding: 0; margin: 1px">
            @Html.CheckBox("", value)
        </span>
    } else {
        @Html.CheckBox("", value)
    }
}
```

如果模板所应用的属性存在任何模型错误，此模板会将复选框包裹在一个`span`元素中，并应用`input-validation-error`样式。你可以在第 22 章中了解更多关于替换编辑器模板的信息。

当你提交表单而不输入任何数据时，由于未提供值，`ClientName`和`TermsAccepted`属性的错误会被高亮显示。`Date`属性显示的默认值是一个有效日期，但它不是未来的日期，因此也会被标记为验证错误。

在提交的表单数据能够被模型浏览器解析并通过`MakeBooking`操作方法中的显式验证检查之前，用户将不会看到`Completed.cshtml`视图。在此之前，提交表单将导致`MakeBooking.cshtml`视图与当前的验证错误一起被渲染。

## 显示验证消息

模板化助手方法应用于输入元素的类表明字段存在问题，但它们不会告诉用户问题是什么。幸运的是，有一些方便的助手方法可以帮助实现这一点。清单 25-8 展示了其中一个助手方法，我已将其应用于`MakeBooking.cshtml`视图（因为这是向用户显示验证错误的地方）。

### 清单 25-8. 在`MakeBooking.cshtml`文件中使用验证摘要助手方法

```
@model ModelValidation.Models.Appointment
@{
    ViewBag.Title = "Make A Booking";
}
<h4>Book an Appointment</h4>

@using (Html.BeginForm()) {
    @Html.ValidationSummary()
    <p>Your name: @Html.EditorFor(m => m.ClientName)</p>
    <p>Appointment Date: @Html.EditorFor(m => m.Date)</p>
    <p>@Html.EditorFor(m => m.TermsAccepted) I accept the terms & conditions</p>
    <input type="submit" value="Make Booking" />
}
```

`Html.ValidationSummary`助手会向用户添加验证错误的摘要。如果没有错误，则助手不会生成任何 HTML。图 25-3 演示了验证摘要的使用。我通过清除数据字段并提交表单来产生此效果。

![9781430265290_Fig25-03.jpg](img/9781430265290_Fig25-03.jpg)

图 25-3. 显示验证摘要

![image](img/sq.jpg) **注意** 本章中我为`Date`属性显示的值遵循美国日期格式（月/日/年）。如果你位于不同的区域，则可以使用本地格式输入有效日期（例如欧洲广泛使用的日/月/年），或者将`<globalization culture="en-US" uiCulture="en-US"/>`添加到示例项目的`Web.config`文件的`system.web`元素中，以强制 MVC 应用程序使用美国日期格式。

验证摘要显示我在`MakeBooking`操作方法中向`ModelState`注册的错误消息。以下是助手方法生成的 HTML：

```
...
<div class="validation-summary-errors" data-valmsg-summary="true">
    <ul>
        <li>Please enter your name</li>
        <li>Please enter a date in the future</li>
        <li>You must accept the terms</li>
    </ul>
</div>
...
```

错误以列表形式包含在一个`div`元素中，并应用了`validation-summary-errors`类。此类对应于我在本章开始时创建项目时在`_Layout.cshtml`文件中定义的样式之一：

```
...
.validation-summary-errors { color: #f00; font-weight: bold;}
...
```

`ValidationSummary`方法有多个重载版本，表 25-2 显示了最有用的一些。`ValidationSummary`助手方法的一些重载允许我指定仅显示*模型级错误*。到目前为止，我向`ModelState`注册的错误都是*属性级错误*，这意味着给定属性的值存在问题，更改该值可以解决问题。

表 25-2. `ValidationSummary`助手方法的有用重载

| 重载方法 | 描述 |
| --- | --- |
| `Html.ValidationSummary()` | 生成所有验证错误的摘要 |
| `Html.ValidationSummary(bool)` | 如果`bool`参数为`true`，则仅显示模型级错误（参见表后说明）。如果参数为`false`，则显示所有错误。 |
| `Html.ValidationSummary(string)` | 在所有验证错误的摘要之前显示一条消息（包含在`string`参数中） |
| `Html.ValidationSummary(bool, string)` | 在验证错误之前显示一条消息。如果`bool`参数为`true`，则仅显示模型级错误。 |

相比之下，当两个或多个属性值之间的交互出现问题时，可以使用模型级错误。举个简单的例子，假设名为 Joe 的客户不能在周一预约。清单 25-9 展示了如何在 `MakeBooking` 操作方法中通过显式验证检查来强制执行此规则，并将问题报告为模型级验证错误。

### 清单 25-9. `HomeController.cs` 文件中的模型级验证错误

```
...
[HttpPost]
public ViewResult MakeBooking(Appointment appt) {

if (string.IsNullOrEmpty(appt.ClientName)) {
        ModelState.AddModelError("ClientName", "请输入您的姓名");
    }

if (ModelState.IsValidField("Date") && DateTime.Now > appt.Date) {
        ModelState.AddModelError("Date", "请输入一个未来的日期");
    }

if (!appt.TermsAccepted) {
        ModelState.AddModelError("TermsAccepted", "您必须接受条款");
    }

if (ModelState.IsValidField("ClientName") && ModelState.IsValidField("Date")
        && appt.ClientName == "Joe" && appt.Date.DayOfWeek == DayOfWeek.Monday) {
        ModelState.AddModelError("", "Joe 不能在周一预约");
    }

if (ModelState.IsValid) {
        // 在实际项目中，此处会包含将新 Appointment 存储到
        // 仓库的语句
        return View("Completed", appt);
    } else {
        return View();
    }
}
...
```

在检查 Joe 是否试图在周一预约之前，我使用 `ModelState.IsValidField` 方法来确保拥有有效的 `ClientName` 和 `Date` 值可供使用。这意味着，除非之前对属性的检查已成功，否则我不会生成模型级错误。我通过将空字符串 (`""`) 作为第一个参数传递给 `ModelState.AddModelError` 方法来注册模型级错误，如下所示：

```
...
ModelState.AddModelError("" , "Joe 不能在周一预约");
...
```

然后，我可以更新 `MakeBooking.cshtml` 视图文件，使用接受 `bool` 参数的 `ValidationSummary` 辅助方法版本，仅显示模型级错误，如清单 25-10 所示。

`清单 25-10`. 在 `MakeBooking.cshtml` 文件中仅显示模型级错误

```
@model ModelValidation.Models.Appointment
@{
    ViewBag.Title = "进行预约";
}
<h4>预约</h4>

@using (Html.BeginForm()) {
    @Html.ValidationSummary(true)
    <p>您的姓名：@Html.EditorFor(m => m.ClientName)</p>
    <p>预约日期：@Html.EditorFor(m => m.Date)</p>
    <p>@Html.EditorFor(m => m.TermsAccepted) 我接受条款与条件</p>
    <input type="submit" value="进行预约" />
}
```

您可以在图 25-4 中看到这些更改的结果，其中我输入了姓名 Joe 并指定了一个日期（周一）。

![9781430265290_Fig25-04.jpg](img/9781430265290_Fig25-04.jpg)

图 25-4. 显示模型级错误的验证摘要信息

从图中可以看到有两个验证错误。第一个是 Joe 试图在周一预约导致的模型级错误。第二个是条款与条件复选框未被选中。由于我仅在验证摘要中显示模型级错误，用户将不会在摘要中看到关于第二个问题的任何信息，我将在下一节中解决这个问题。

## 显示属性级验证消息

您可能希望将验证摘要限制为仅显示模型级错误的原因，是为了将属性级错误与字段本身一起显示，在这种情况下，您将不希望重复显示特定于属性的消息。清单 25-11 展示了如何更新 `MakeBooking.cshtml` 视图，以在摘要中显示模型级错误，并在相应的输入字段旁边显示属性级错误。

`清单 25-11`. 在 `MakeBooking.cshtml` 文件中使用特定于属性的验证错误消息

```
@model ModelValidation.Models.Appointment
@{
    ViewBag.Title = "进行预约";
}
<h4>预约</h4>

@using (Html.BeginForm()) {
    @Html.ValidationSummary(true)
    <p>@Html.ValidationMessageFor(m => m.ClientName)</p>
    <p>您的姓名：@Html.EditorFor(m => m.ClientName)</p>
    <p>@Html.ValidationMessageFor(m => m.Date)</p>
    <p>预约日期：@Html.EditorFor(m => m.Date)</p>
    <p>@Html.ValidationMessageFor(m => m.TermsAccepted)</p>
    <p>@Html.EditorFor(m => m.TermsAccepted) 我接受条款与条件</p>
    <input type="submit" value="进行预约" />
}
```

`Html.ValidationMessageFor` 辅助方法显示单个模型属性的验证错误。您可以在图 25-5 中看到它对 `MakeBooking` 视图的影响。

![9781430265290_Fig25-05.jpg](img/9781430265290_Fig25-05.jpg)

图 25-5. 使用每个属性的验证消息辅助方法

仅当所应用的属性存在验证错误时，该辅助方法才会将 HTML 插入到响应中，并生成如下元素：

```
...
<p>
    <span class="field-validation-error" data-valmsg-for="ClientName"
            data-valmsg-replace="true">
        请输入您的姓名
    </span>
</p>
...
```

分配给这些元素的类对应于我在 `_Layout.cshtml` 文件中定义的样式之一：

```
...
.field-validation-error { color: #f00;}
...
```

## 使用替代验证技术

在操作方法中执行模型验证只是 MVC 框架中可用的验证技术之一。在以下各节中，我将展示不同的方法。

### 在模型绑定器中执行验证

默认模型绑定器在绑定过程中执行验证。例如，图 25-6 展示了如果我清空 `Date` 字段并提交表单会发生什么。

![9781430265290_Fig25-06.jpg](img/9781430265290_Fig25-06.jpg)

图 25-6. 来自模型绑定器的验证消息

为 `Date` 字段显示的错误是由模型绑定器添加的，因为它无法从表单中提交的空字段创建 `DateTime` 对象。模型绑定器对模型对象中的每个属性执行基本验证。如果未提供值，将显示图 25-6 中所示的消息。如果我提供一个无法解析为模型属性类型的值，则会显示不同的消息，如图 25-7 所示。

![9781430265290_Fig25-07.jpg](img/9781430265290_Fig25-07.jpg)

图 25-7. 模型绑定器显示的格式验证错误

内置的默认模型绑定器类 `DefaultModelBinder` 提供了一些有用的方法，可以重写这些方法以向绑定器添加验证。表 25-3 描述了这些方法。

表 25-3. 用于向模型绑定过程添加验证的 `DefaultModelBinder` 方法

| 方法 | 描述 | 默认实现 |
| --- | --- | --- |
| `OnModelUpdated` | 当绑定器尝试为模型对象中的所有属性赋值时调用 | 应用模型元数据定义的验证规则，并将任何错误注册到 `ModelState` 中。我将在本章后面介绍如何使用元数据进行验证。 |
| `SetProperty` | 当绑定器想要为特定属性应用值时调用 | 如果属性不能包含 null 值且没有要应用的值，则会将 `The <name> field is required` 错误注册到 `ModelState` 中。如果有值但无法解析，则会注册 `The value <value> is not valid for <name>` 错误。 |

在创建自定义模型绑定器时，我可以重写表 25-3 中所示的方法，将验证逻辑推入绑定过程，这一点我在第 24 章中演示过。然而，这并不是我喜欢的技术，因为感觉在 MVC 模式中，这不是放置验证逻辑的正确位置——尽管与 MVC 应用程序中的许多事情一样，这属于个人品味和偏好问题。我更喜欢使用应用于模型类的元数据来处理验证，这将在下一节中演示。

## 使用元数据指定验证规则

MVC 框架支持使用元数据来表达模型验证规则。使用元数据的好处在于，验证规则会在整个应用程序中应用绑定过程的任何地方强制执行，而不仅仅是在单个操作方法中。验证属性由内置的默认模型绑定器类 `DefaultModelBinder` 检测并强制执行，我在第 24 章中介绍过该类。在清单 25-12 中，你可以看到我如何将一些验证属性应用于 `Appointment` 模型类。

`清单 25-12.` `Appointment.cs` 文件中的验证规则

```
using System;
using System.ComponentModel.DataAnnotations;

namespace ModelValidation.Models {
    public class Appointment {

[Required]
        public string ClientName { get; set; }

[DataType(DataType.Date)]
        [Required(ErrorMessage="Please enter a date")]
        public DateTime Date { get; set; }

[Range(typeof(bool), "true", "true", ErrorMessage = "You must accept the terms")]
        public bool TermsAccepted { get; set; }
    }
}
```

我在清单中使用了两个验证属性：`Required` 和 `Range`。`Required` 属性指定如果用户未为属性提交值，则视为验证错误。`Range` 属性指定可接受值的子集。表 25-4 显示了 MVC 应用程序中可用的内置验证属性集。

**表 25-4.** 内置验证属性

| 属性 | 示例 | 描述 |
| --- | --- | --- |
| `Compare` | `[Compare("MyOtherProperty")]` | 两个属性必须具有相同的值。当你要求用户两次提供相同信息（例如电子邮件地址或密码）时，这非常有用。 |
| `Range` | `[Range(10, 20)]` | 数值（或任何实现 `IComparable` 的属性类型）不得超出指定的最小值和最大值。要仅在一侧指定边界，请使用 `MinValue` 或 `MaxValue` 常量——例如，`[Range(int.MinValue, 50)]`。 |
| `RegularExpression` | `[RegularExpression("pattern")]` | 字符串值必须匹配指定的正则表达式模式。请注意，该模式必须匹配用户提供的*整个*值，而不仅仅是其中的子字符串。默认情况下，它区分大小写匹配，但你可以通过应用 `(?i)` 修饰符使其不区分大小写——即 `[RegularExpression("(?i)mypattern")]`。 |
| `Required` | `[Required]` | 该值不能为空，也不能是仅由空格组成的字符串。如果你希望将空白视为有效，请使用 `[Required(AllowEmptyStrings = true)]`。 |
| `StringLength` | `[StringLength(10)]` | 字符串值不能超过指定的最大长度。你还可以指定最小长度：`[StringLength(10, MinimumLength=2)]`。 |

所有验证属性都支持通过设置 `ErrorMessage` 属性的值来指定自定义错误消息，如下所示：

```
...
[Required(ErrorMessage="Please enter a date")]
...
```

如果没有自定义错误消息，则将使用默认消息，例如我在本章前面展示的那些。内置验证属性是基本的，它们仅执行属性级别的验证。即便如此，有时也需要一些巧妙的手法才能使事情一致地工作。例如，考虑我应用于 `TermsAccepted` 属性的验证属性：

```
...
[Range(typeof(bool), "true", "true", ErrorMessage="You must accept the terms")]
...
```

我想确保用户勾选复选框以接受条款。我不能使用 `Required` 属性，因为用于布尔值的模板化帮助器会生成一个隐藏的 HTML 元素，以确保即使未勾选复选框也能获得一个值。为了解决这个问题，我使用了 `Range` 属性的一个功能，该功能允许我提供一个 `Type` 并将上下限指定为字符串值。通过将两个边界都设置为 `true`，我为使用复选框编辑的布尔属性创建了等效于 `Required` 属性的功能。

![image](img/sq.jpg) **提示** `DataType` 属性不能用于验证用户输入，只能用于为使用模板化帮助器（在第 22 章中描述）渲染值提供提示。因此，例如，不要期望 `DataType(DataType.EmailAddress)` 属性会强制执行特定格式。

## 创建自定义属性验证属性

使用 `Range` 属性来重现 `Required` 属性行为的技巧有点笨拙。幸运的是，验证不仅限于内置属性；我还可以通过从 `ValidationAttribute` 类派生并实现自定义验证逻辑来创建自己的属性。这要有用得多，为了演示其工作原理，我在示例项目中添加了一个 `Infrastructure` 文件夹，并在其中创建了一个名为 `MustBeTrueAttribute.cs` 的类文件。清单 25-13 显示了新类文件的内容。

**清单 25-13.** `MustBeTrueAttribute.cs` 文件中的自定义属性验证属性

```
using System.ComponentModel.DataAnnotations;

namespace ModelValidation.Infrastructure {
    public class MustBeTrueAttribute : ValidationAttribute {

public override bool IsValid(object value) {
            return value is bool && (bool)value;
        }
    }
}
```

### 自定义验证属性

这个类定义了一个名为 `MustBeTrueAttribute` 的新属性，它重写了基类的 `IsValid` 方法。模型绑定器将调用此方法来验证应用了该属性的属性，并将用户提供的值作为参数传入。

验证逻辑很简单：如果值是一个值为 `true` 的 `bool`，则该值有效。我通过从 `IsValid` 方法返回 `true` 来表示值有效。在清单 25-14 中，你可以看到我如何在 `Appointment` 类中用自定义的 `MustBeTrue` 属性替换了 `Range` 属性。

**清单 25-14.** 在 `Appointment.cs` 文件中应用自定义验证属性

```
using System;
using System.ComponentModel.DataAnnotations;
using ModelValidation.Infrastructure;

namespace ModelValidation.Models {
    public class Appointment {

[Required]
        public string ClientName { get; set; }

[DataType(DataType.Date)]
        [Required(ErrorMessage="Please enter a date")]
        public DateTime Date { get; set; }

[MustBeTrue(ErrorMessage="You must accept the terms")]
        public bool TermsAccepted { get; set; }
    }
}
```

这比滥用 `Range` 属性更简洁、更易于理解。你可以在图 25-8 中看到自定义模型验证属性的效果。

![9781430265290_Fig25-08.jpg](img/9781430265290_Fig25-08.jpg)

图 25-8. 来自自定义验证属性的错误消息

## 从内置验证属性派生

在前面的示例中，我从头开始构建了一个验证属性，但我也可以从内置属性派生新类，这使我能够扩展它们的行为。在清单 25-15 中，你可以看到我添加到 `Infrastructure` 文件夹中名为 `FutureDateAttribute.cs` 的新类文件的内容。

**清单 25-15.** `FutureDateAttribute.cs` 类文件的内容

```
using System;
using System.ComponentModel.DataAnnotations;

namespace ModelValidation.Infrastructure {
    public class FutureDateAttribute : RequiredAttribute {

public override bool IsValid(object value) {
            return base.IsValid(value) && ((DateTime)value) > DateTime.Now;
        }
    }
}
```

我从`RequiredAttribute`派生了新的`FutureDataAttribute`类，并重写了`IsValid`方法来验证日期是否在未来。由于我调用了`IsValid`方法的基类实现，自定义属性将执行`Required`属性中包含的所有基本验证步骤。你可以在清单25-16中看到我如何将新属性应用于`Appointment`模型类。

`清单 25-16`. 在`Appointment.cs`文件中应用自定义模型验证属性

```
using System;
using System.ComponentModel.DataAnnotations;
using ModelValidation.Infrastructure;
using System.Web.Mvc;

namespace ModelValidation.Models {
    public class Appointment {

[Required]
        public string ClientName { get; set; }

[DataType(DataType.Date)]
        [FutureDate(ErrorMessage="Please enter a date in the future")]
        public DateTime Date { get; set; }

[MustBeTrue(ErrorMessage="You must accept the terms")]
        public bool TermsAccepted { get; set; }
    }
}
```

## 创建模型验证属性

到目前为止，我创建的自定义验证属性都应用于单个模型属性，这意味着它们只能引发属性级别的验证错误。我也可以使用属性来验证整个模型，这允许我引发模型级别的错误。作为演示，我在`Infrastructure`文件夹中创建了`NoJoeOnMondaysAttribute.cs`类文件。新文件的内容如清单25-17所示。

`清单 25-17`. `NoJoeOnMondaysAttribute.cs`文件的内容

```
using System;
using System.ComponentModel.DataAnnotations;
using ModelValidation.Models;

namespace ModelValidation.Infrastructure {
    public class NoJoeOnMondaysAttribute : ValidationAttribute {

public NoJoeOnMondaysAttribute() {
            ErrorMessage = "Joe cannot book appointments on Mondays";
        }

public override bool IsValid(object value) {
            Appointment app = value as Appointment;
            if (app == null || string.IsNullOrEmpty(app.ClientName) ||
                    app.Date == null) {
                // I don't have a model of the right type to validate, or I don't have
                // the values for the ClientName and Date properties I require
                return true;
            } else {
                return !(app.ClientName == "Joe" &&
                    app.Date.DayOfWeek == DayOfWeek.Monday);
            }
        }
    }
}
```

当我对模型类（而不是单个属性）应用验证属性时，模型绑定器将传递给`IsValid`方法的`object`参数将是模型对象——在此示例中是一个`Appointment`。验证属性会检查我是否确实有一个`Appointment`对象，如果是，则检查我是否拥有可以使用的`ClientName`和`Date`属性的值。如果我有需要的数据，那么我会确保Joe不会试图在周一预约。在清单25-18中，你可以看到我如何将自定义属性应用于`Appointment`类。

`清单 25-18`. 在`Appointment.cs`文件中应用模型级自定义验证属性

```
using System;
using System.ComponentModel.DataAnnotations;
using ModelValidation.Infrastructure;

namespace ModelValidation.Models {
    [NoJoeOnMondays]
    public class Appointment {

[Required]
        public string ClientName { get; set; }

[DataType(DataType.Date)]
        [FutureDate(ErrorMessage="Please enter a date in the future")]
        public DateTime Date { get; set; }

[MustBeTrue(ErrorMessage="You must accept the terms")]
        public bool TermsAccepted { get; set; }
    }
}
```

此时，我在操作方法中执行了与验证属性相同类型的验证，这意味着用户将看到针对同一验证问题的两条相似错误消息。为了解决这个问题，我从`Home`控制器的`MakeBooking`操作方法中移除了显式的验证检查，如清单25-19所示，这使验证属性完全负责执行自定义验证检查。

`清单 25-19`. 从`HomeController.cs`文件中移除显式验证检查

```
using System;
using System.Web.Mvc;
using ModelValidation.Models;

namespace ModelValidation.Controllers {
    public class HomeController : Controller {

public ViewResult MakeBooking() {
            return View(new Appointment { Date = DateTime.Now });
        }

[HttpPost]
        public ViewResult MakeBooking(Appointment appt) {
            if (ModelState.IsValid) {
                // statements to store new Appointment in a
                // repository would go here in a real project
                return View("Completed", appt);
            } else {
                return View();
            }
        }
    }
}
```

### 模型验证与客户端验证

## 模型级验证与属性级验证

需要注意的一个重要点是，当检测到属性级问题时，模型级验证属性将不会被使用。要了解其工作原理，请启动应用程序并导航到`/Home/MakeBooking`URL。输入`Joe`作为姓名，`10/5/2020`作为日期，并保持复选框未选中。提交表单后，您将只看到关于复选框的警告。选中复选框并再次提交。此时您才会看到模型级错误，如图Figure 25-9所示。

![9781430265290_Fig25-09.jpg](img/9781430265290_Fig25-09.jpg)

Figure 25-9. 属性级错误在模型级错误之前显示

从用户的角度来看，问题在于我在第一个面板中没有为姓名和日期值标记错误，从而隐式接受了它们。这看起来可能是一个小问题，但值得仔细关注任何可能让用户感到困扰的情况。

## 定义自验证模型

另一种验证技术是创建*自验证模型*，其中验证逻辑是模型类的一部分。自验证模型实现了`IValidatableObject`接口，如Listing 25-20所示。

***Listing 25-20***. 在`Appointment.cs`文件中添加自验证

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using ModelValidation.Infrastructure;

namespace ModelValidation.Models {
    public class Appointment : IValidatableObject {

        public string ClientName { get; set; }

        [DataType(DataType.Date)]
        public DateTime Date { get; set; }

        public bool TermsAccepted { get; set; }

        public IEnumerable<ValidationResult> Validate(ValidationContext
                validationContext) {

            List<ValidationResult> errors = new List<ValidationResult>();

            if (string.IsNullOrEmpty(ClientName)) {
                errors.Add(new ValidationResult("Please enter your name"));
            }

            if (DateTime.Now > Date) {
                errors.Add(new ValidationResult("Please enter a date in the future"));
            }

            if (errors.Count == 0 && ClientName == "Joe"
                && Date.DayOfWeek == DayOfWeek.Monday) {

                errors.Add(
                    new ValidationResult("Joe cannot book appointments on Mondays"));
            }

            if (!TermsAccepted) {
                errors.Add(new ValidationResult("You must accept the terms"));
            }

            return errors;
        }
    }
}
```

`IValidatableObject`接口定义了一个方法`Validate`。该方法接受一个`ValidationContext`参数，尽管此类型并非 MVC 专用，且用途不大。`Validate`方法的结果是一个`ValidationResult`对象的枚举，每个对象代表一个验证错误。

如果模型类实现了`IValidatableObject`接口，那么在模型绑定器为每个模型属性赋值后，`Validate`方法将被调用。这种方法的好处在于，它结合了将验证逻辑放在操作方法中的灵活性，同时具有模型绑定过程创建模型类型实例时始终应用验证的一致性。

这种方法的一个好处是，模型级和属性级验证被合并到一处，这意味着所有错误会一起显示，如图 Figure 25-10 所示。有些程序员不喜欢将验证逻辑放在模型类中，但我认为它很好地契合了 MVC 设计模式——当然，我也喜欢它的灵活性和一致性。

![9781430265290_Fig25-10.jpg](img/9781430265290_Fig25-10.jpg)

Figure 25-10. 自验证模型类的效果

## 执行客户端验证

到目前为止，我演示的验证技术都是服务器端验证的示例。这意味着用户将数据提交到服务器，服务器验证数据并返回验证结果（要么成功处理数据，要么返回需要纠正的错误列表）。

在 Web 应用程序中，用户通常期望即时验证反馈——无需向服务器提交任何内容。这被称为*客户端验证*，并使用 JavaScript 实现。用户输入的数据在发送到服务器之前进行验证，为用户提供即时反馈和纠正问题的机会。

MVC 框架支持非侵入式客户端验证。术语*非侵入式*意味着验证规则通过添加到视图生成的 HTML 元素的属性来表达。这些属性由 MVC 框架附带的 JavaScript 库解释，该库进而配置 jQuery Validation 库，由后者执行实际的验证工作。在以下部分中，我将向您展示内置验证支持的工作原理，并演示如何扩展功能以提供自定义客户端验证。

![image](img/sq.jpg) **提示** 客户端验证侧重于验证单个属性。实际上，使用 MVC 框架内置支持很难设置模型级客户端验证。因此，大多数 MVC 应用程序对属性级问题使用客户端验证，而对整个模型依赖服务器端验证。

### 启用客户端验证

客户端验证由`Web.config`文件中的两个设置控制，如 Listing 25-21 所示。

***Listing 25-21***. 在`Web.config`文件中控制客户端验证

```xml
...
<appSettings>
  <add key="webpages:Version" value="3.0.0.0" />
  <add key="webpages:Enabled" value="false" />
  <add key="ClientValidationEnabled" value="true" />
  <add key="UnobtrusiveJavaScriptEnabled" value="true" />
</appSettings>
...
```

这两个设置都必须为`true`，客户端验证才能工作。当您首次创建 MVC 项目时，Visual Studio 会创建这些条目并将其设置为`true`。

![image](img/sq.jpg) **提示** 您还可以通过在 Razor 代码块中设置`HtmlHelper.ClientValidationEnabled`和`HtmlHelper.UnobtrusiveJavaScriptEnabled`来按视图配置客户端验证。

## 添加 NuGet 包

确保 MVC 框架生成验证所需的属性只是设置过程的一部分。我还需要添加处理这些属性并检查用户输入表单数据的 JavaScript 包。所有必需的包都可以通过 NuGet 获得，因此请从 Visual Studio Tools ![image](img/arrow.jpg) Library Package Manager 菜单中选择 Package Manager Console，然后输入以下命令：

```
Install-Package jQuery –version 1.10.2
Install-Package jQuery.Validation –version 1.11.1
Install-Package Microsoft.jQuery.Unobtrusive.Validation –version 3.0.0
```

这些包将文件添加到`Scripts`文件夹，然后我需要使用`script`元素将它们添加到布局中，如 Listing 25-22 所示。

***Listing 25-22***. 将验证库的脚本元素添加到`_Layout.cshtml`文件中

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <style type="text/css">
        .field-validation-error { color: #f00;}
        .validation-summary-errors { color: #f00; font-weight: bold;}
         .input-validation-error { border: 2px solid #f00; background-color: #fee; }
        input[type="checkbox"].input-validation-error { outline: 2px solid #f00; }
    </style>
    <script src="∼/Scripts/jquery-1.10.2.js"></script>
    <script src="∼/Scripts/jquery.validate.js"></script>
    <script src="∼/Scripts/jquery.validate.unobtrusive.js"></script>
</head>
<body>
    @RenderBody()
</body>
</html>
```

![image](img/sq.jpg) **提示** 在第 26 章中，我将向你展示捆绑功能，它能让项目中的 JavaScript 和 CSS 文件管理变得更加容易。

脚本元素在布局中的添加顺序很重要。你必须先添加 jQuery 库，然后是 jQuery Validation 库，最后才能添加 Microsoft 的非侵入式验证库。

## 使用客户端验证

一旦启用了客户端验证并确保在布局中引用了 JavaScript 库，我就可以开始执行客户端验证了。最简单的方法是应用我之前用于服务器端验证的元数据属性，例如`Required`、`Range`和`StringLength`。清单 25-23 展示了应用了这些注解的`Appointment`模型类。（我已移除了`IValidatableObject`接口的实现，该接口对客户端验证没有影响。）

***清单 25-23***. 应用于`Appointment.cs`文件中的验证属性

```csharp
using System;
using System.ComponentModel.DataAnnotations;

namespace ModelValidation.Models {
    public class Appointment {

[Required]
        [StringLength(10, MinimumLength = 3)]
        public string ClientName { get; set; }

[DataType(DataType.Date)]
        public DateTime Date { get; set; }

public bool TermsAccepted { get; set; }
    }
}
```

要让基本的客户端验证工作起来，我只需要做这些。我应用了略有不同的内置验证属性组合，以便演示一些客户端验证功能。但是，一旦你将 JavaScript 库包含在发送给客户端的 HTML 中，一切就会自动开始工作。你可以通过启动应用程序，导航到`/Home/MakeBooking` URL，并在名称字段中输入字母`X`来查看客户端验证的效果。按 Tab 键或点击其他输入元素，你将立即看到由浏览器中运行的 JavaScript 生成的验证消息，如图 25-11 所示。

![9781430265290_Fig25-11.jpg](img/9781430265290_Fig25-11.jpg)

图 25-11. 来自客户端验证功能的即时反馈

我在清单 25-23 中对`Appointment`类应用了`StringLength`验证属性，你在图中看到的正是该属性的错误消息。浏览器中呈现的反馈是即时的，并且没有向服务器发出任何请求。实际上，执行验证的 JavaScript 代码会阻止表单提交，直到所有验证错误都被解决。

当用户纠正错误时，反馈也是即时的。如果你返回名称字段并继续输入，当输入的名称长度达到三个或更多字符时，验证错误将被移除。但如果你继续输入直到第十一个字符，你会看到错误再次出现。这是因为我对`ClientName`属性使用`StringLength`属性指定了最小长度为三个字符，最大长度为十个字符。这种动态反馈有助于用户提供应用程序所需的数据，而无需将表单提交到服务器并等待响应。

## 理解客户端验证的工作原理

使用 MVC 框架客户端验证功能的好处之一是，我无需编写任何 JavaScript 代码。相反，验证规则是通过 HTML 属性来表达的。以下是当客户端验证禁用时，`Html.EditorFor`助手为`ClientName`属性渲染的 HTML：

```html
...
<input class="text-box single-line" id="ClientName" name="ClientName" type="text"
    value="" />
...
```

以下是当客户端验证启用时，为同一属性渲染的 HTML：

```html
...
<input class="text-box single-line" data-val="true"
    data-val-length="字段 ClientName 必须是长度在 3 到 10 之间的字符串。"
    data-val-length-max="10" data-val-length-min="3"
    data-val-required="ClientName 字段是必填的。" id="ClientName"
    name="ClientName" type="text" value="" />
...
```

MVC 客户端验证支持不会生成任何 JavaScript 或 JSON 数据来指导验证过程；与 MVC 框架的许多其他部分一样，验证依赖于约定。添加的第一个属性是`data-val`。jQuery Validation 库通过查找此属性来识别需要验证的字段。

各个验证规则使用`data-val-*<名称>*`形式的属性来指定，其中`名称`是要应用的规则。例如，我应用于模型类的`Required`属性在 HTML 中生成了一个`data-val-required`属性。与该属性关联的值是该规则对应的错误消息。某些规则需要额外的属性。你可以在长度规则中看到这一点，它包含`data-val-length-min`和`data-val-length-max`属性，用于指定允许的最小和最大字符串长度。`required`和`length`验证规则的解释由 jQuery Validation 库提供，MVC 客户端验证功能正是构建在该库之上的。

### 避免与浏览器验证冲突

当前一代的某些 HTML5 浏览器支持基于应用于输入元素的属性的简单客户端验证。其基本思想是，例如，应用了`required`属性的输入元素，当用户尝试提交表单而未提供值时，会导致浏览器显示验证错误。

如果你像我本章所做的那样从模型生成表单元素，那么你不会遇到浏览器验证的问题，因为 MVC 框架生成并使用`data`属性来表示验证规则（例如，必须包含值的输入元素用`data-val-required`属性表示，浏览器无法识别该属性）。

但是，如果你无法完全控制应用程序中的标记，则可能会遇到问题，这种情况通常发生在你传递其他地方生成的内容时。结果是 jQuery 验证和浏览器验证都可以对表单进行操作，这只会让用户感到困惑。为避免此问题，你可以向表单元素添加`novalidate`属性。

### MVC 客户端验证与远程验证

MVC 客户端验证的一个优秀特性是，用于指定验证规则的相同属性在客户端*和*服务器端都适用。这意味着，不支持 JavaScript 的浏览器提交的数据与支持 JavaScript 的浏览器提交的数据受到相同的验证，无需任何额外工作。

## MVC 客户端验证与 jQuery 验证

MVC 客户端验证功能构建在 `jQuery Validation` 库之上。如果你愿意，可以直接使用 `Validation` 库而忽略 MVC 功能。`Validation` 库灵活且功能丰富，值得深入探索，哪怕只是为了理解如何自定义 MVC 功能以充分利用可用的验证选项。我在同样由 Apress 出版的《Pro jQuery 2.0》一书中深入介绍了 `jQuery Validation` 库。

## 执行远程验证

本章要介绍的最后一个验证功能是远程验证。这是一种客户端验证技术，它会调用服务器上的操作方法（`action method`）来执行验证。

# 远程验证

远程验证的一个常见示例是检查用户名在需要唯一名称的应用程序中是否可用：用户提交数据，然后执行客户端验证。在此过程中，会向服务器发送一个 `Ajax` 请求，以验证所请求的用户名。如果用户名已被占用，则会显示验证错误，以便用户输入其他值。

这看起来可能像常规的服务器端验证，但这种方法有一些好处。首先，只有某些属性会进行远程验证；客户端验证的好处仍然适用于用户输入的所有其他数据值。其次，请求相对轻量，专注于验证，而不是处理整个模型对象。

第三个区别是远程验证在后台执行。用户无需单击提交按钮然后等待新视图渲染并返回。这提供了更灵敏的用户体验，尤其是在浏览器和服务器之间网络较慢的情况下。

话虽如此，远程验证是一种折衷方案。它在客户端验证和服务器端验证之间取得了平衡，但它确实需要向应用程序服务器发送请求，并且验证速度不如常规客户端验证快。

## 创建验证操作方法

使用远程验证的第一步是创建一个能够验证模型属性之一的操作方法。我将验证 `Appointment` 模型的 `Date` 属性，以确保请求的预约时间在未来。（这是本章开头使用的原始验证规则之一，但无法使用标准客户端验证功能进行验证。）在清单 25-24 中，你可以看到我添加到 `Home` 控制器的 `ValidateDate` 操作方法。

**清单 25-24**. 在 `HomeController.cs` 文件中添加验证操作方法

```csharp
using System;
using System.Web.Mvc;
using ModelValidation.Models;

namespace ModelValidation.Controllers {
    public class HomeController : Controller {

        public ViewResult MakeBooking() {
            return View(new Appointment { Date = DateTime.Now });
        }

        [HttpPost]
        public ViewResult MakeBooking(Appointment appt) {
            if (ModelState.IsValid) {
                // statements to store new Appointment in a
                // repository would go here in a real project
                return View("Completed", appt);
            } else {
                return View();
            }
        }

        public JsonResult ValidateDate(string Date) {
            DateTime parsedDate;

            if (!DateTime.TryParse(Date, out parsedDate)) {
                return Json("Please enter a valid date (mm/dd/yyyy)",
                    JsonRequestBehavior.AllowGet);
            } else if (DateTime.Now > parsedDate) {
                return Json("Please enter a date in the future",
                    JsonRequestBehavior.AllowGet);
            } else {
                return Json(true, JsonRequestBehavior.AllowGet);
            }
        }
    }
}
```

支持远程验证的操作方法必须返回 `JsonResult` 类型，这告诉 MVC 框架我正在处理 JSON 数据，如第 23 章所述。除了结果之外，验证操作方法必须定义一个参数，该参数名称与正在验证的数据字段名称相同：在此示例中为 `Date`。我确保能够从用户提交的值中解析出 `DateTime` 对象，如果可以，则检查该日期是否在未来。

![image](img/sq.jpg) **提示** 我本可以利用模型绑定，使我的操作方法的参数成为 `DateTime` 对象，但这样做意味着如果用户输入了无意义的值（例如 `apple`），验证方法将不会被调用。这是因为模型绑定器无法从 `apple` 创建 `DateTime` 对象，并在尝试时抛出异常。远程验证功能无法表达该异常，因此它会被静默丢弃。这会产生不幸的效果：*不*高亮显示该数据字段，从而造成用户输入的值有效的印象。作为一般规则，远程验证的最佳方法是接受操作方法中的字符串参数，并显式执行任何类型转换、解析或模型绑定。

## 表达验证结果

我使用 `Json` 方法表达验证结果，该方法会创建一个 JSON 格式的结果，客户端远程验证脚本可以解析和处理该结果。如果我正在处理的值满足我的要求，则将 `true` 作为参数传递给 `Json` 方法，如下所示：

```csharp
...
return Json(true, JsonRequestBehavior.AllowGet);
...
```

如果我对该值不满意，则将用户应看到的验证错误消息作为参数传递，如下所示：

```csharp
...
return Json("Please enter a date in the future", JsonRequestBehavior.AllowGet);
...
```

在这两种情况下，我还必须将 `JsonRequestBehavior.AllowGet` 值作为参数传递。这是因为 MVC 框架默认禁止产生 JSON 的 `GET` 请求，我必须覆盖此行为以处理验证请求。如果没有这个额外的参数，验证请求将静默失败，并且不会向客户端显示任何验证错误。

## 应用 Remote 属性

要使用远程验证方法，我将 `Remote` 属性应用于模型类中要验证的属性。在清单 25-25 中，你可以看到我如何将属性应用于 `Date` 属性。

**清单 25-25**. 在 `Appointment.cs` 文件中使用 `Remote` 属性

```csharp
using System;
using System.ComponentModel.DataAnnotations;
using System.Web.Mvc;

namespace ModelValidation.Models {
    public class Appointment {

        [Required]
        [StringLength(10, MinimumLength = 3)]
        public string ClientName { get; set; }

        [DataType(DataType.Date)]
        [Remote("ValidateDate", "Home")]
        public DateTime Date { get; set; }

        public bool TermsAccepted { get; set; }
    }
}
```

该属性的参数是用于生成 URL 的操作名称和控制器名称，JavaScript 验证库将调用该 URL 来执行验证——在此例中，是 `Home` 控制器上的 `ValidateDate` 操作。实际使用的 URL 将根据应用程序路由配置创建。