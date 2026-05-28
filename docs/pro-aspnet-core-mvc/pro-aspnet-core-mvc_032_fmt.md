# 显示属性级验证消息

尽管自定义错误消息比默认消息更有意义，但它仍然没有太大帮助，因为它没有向用户清楚地指出问题所在。对于此类错误，更有效的方法是将验证错误消息与包含问题数据的 HTML 元素一起显示。这可以使用 `ValidationMessageTag` 标签助手来完成，它会查找具有 `asp-validation-for` 属性的 `span` 元素，该属性用于指定应显示错误消息的模型属性。

在清单 27-14 中，我为表单中的每个 `input` 元素添加了属性级验证消息元素。我还删除了 `scripts` 部分，因为单独的验证消息将提供足够的突出显示来指示哪些元素存在验证错误。

```
@model Appointment
@{ Layout = "_Layout"; }
@section scripts {

$(document).ready(function () {
$("input.input-validation-error")
.closest(".form-group").addClass("has-error");
});

}
Book an Appointment

Your name:

Appointment Date:

I accept the terms & conditions

Make Booking
```

### 清单 27-14：在 `MakeBooking.cshtml` 文件中添加属性级验证消息

由于 `span` 元素是内联显示的，因此需要谨慎呈现验证消息，以便用户清楚该消息与哪个元素相关。运行应用程序并在不输入任何数据的情况下提交表单，即可看到新验证消息的效果，如图 27-5 所示。

![A338050_6_En_27_Fig5_HTML.jpg](img/A338050_6_En_27_Fig5_HTML.jpg)

**图 27-5.** 使用属性级验证消息

### 显示模型级消息

验证摘要消息似乎有些多余，因为它只是重复了属性级消息，而属性级消息通常对用户更有帮助，因为它们会出现在需要解决问题的表单元素旁边。但摘要有一个有用的技巧，即能够显示适用于整个模型而不仅仅是单个属性的消息。这意味着你可以报告由多个属性组合产生的错误，例如，当某个日期仅在与特定名称组合时才有效时。

在清单 27-15 中，我添加了一个验证检查，以防止名为 `Joe` 的客户在周一预约。

```
using System;
using Microsoft.AspNetCore.Mvc;
using ModelValidation.Models;
using Microsoft.AspNetCore.Mvc.ModelBinding;
namespace ModelValidation.Controllers {
public class HomeController : Controller {
public IActionResult Index() =>
View("MakeBooking", new Appointment() { Date = DateTime.Now });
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
if (ModelState.GetValidationState(nameof(appt.Date))
== ModelValidationState.Valid
&& ModelState.GetValidationState(nameof(appt.ClientName))
== ModelValidationState.Valid
&& appt.ClientName.Equals("Joe", StringComparison.OrdinalIgnoreCase)
&& appt.Date.DayOfWeek == DayOfWeek.Monday) {
ModelState.AddModelError("",
"Joe 不能在周一预约");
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

**清单 27-15.** 在 `HomeController.cs` 文件中执行模型级验证

这段代码看起来比实际更复杂，这正是数据验证的本质。在检查指定日期是否为`周一`以及`ClientName`属性是否为`Joe`之前，我先通过检查模型状态来确保收到了有效的`ClientName`和`Date`值。如果 `Joe` 试图预约周一，那么我使用空字符串 (`""`) 作为第一个参数调用 `AddModelError` 方法，这表示该错误适用于整个模型，而不仅仅是单个属性。

在清单 27-16 中，我将 `asp-validation-summary` 属性的值更改为 `ModelOnly`，这会排除属性级错误，意味着摘要将仅显示适用于整个模型的错误。

```
@model Appointment
@{ Layout = "_Layout"; }
@section scripts {

$(document).ready(function () {
$("input.input-validation-error")
.closest(".form-group").addClass("has-error");
});

}
预约

您的姓名：

预约日期：

我接受条款与条件

提交预约
```

**清单 27-16.** 在 `MakeBooking.cshtml` 文件中显示模型级验证错误

运行应用程序，在 `ClientName` 字段中输入 `Joe`，并选择一个你知道是周一的日期（例如 2027 年 1 月 18 日），即可看到效果。提交表单后，你将看到如图 27-6 所示的响应。

![A338050_6_En_27_Fig6_HTML.jpg](img/A338050_6_En_27_Fig6_HTML.jpg)

**图 27-6.** 使用模型级和属性级验证消息

### 使用元数据指定验证规则

将验证逻辑放入操作方法的一个问题是，它最终会在每个接收用户数据的操作方法中被重复。为了帮助减少重复，验证过程支持使用特性直接在模型类中表达模型验证规则，从而确保无论使用哪个操作方法处理请求，都会应用同一组验证规则。

在清单 27-17 中，我将特性应用于 `Appointment` 类，以强制执行我在上一节中使用的同一组属性级验证规则。

```
using System;
using System.ComponentModel.DataAnnotations;
namespace ModelValidation.Models {
public class Appointment {
[Required]
[Display(Name = "姓名")]
public string ClientName { get; set; }
[UIHint("Date")]
[Required(ErrorMessage = "请输入日期")]
public DateTime Date { get; set; }
[Range(typeof(bool), "true", "true",
ErrorMessage = "您必须接受条款")]
public bool TermsAccepted { get; set; }
}
}
```

**清单 27-17.** 在 `Appointment.cs` 文件中应用验证特性

我在清单中使用了两个验证特性：`Required` 和 `Range`。`Required` 特性指定如果用户未为属性提交值，则视为验证错误。`Range` 特性指定可接受值的子集。表 27-7 显示了 MVC 应用程序中可用的一组内置验证特性。

**表 27-7.** 内置验证特性

| 特性 | 示例 | 描述 |
| --- | --- | --- |
| `Compare` | `[Compare("OtherProperty")]` | 此特性确保属性必须具有相同的值，这在要求用户两次提供相同信息（例如电子邮件地址或密码）时非常有用。 |

## 使用验证特性

| `Range` | `[Range(10, 20)]` | 此特性确保数值（或任何实现 `IComparable` 的属性类型）不超过指定的最小值和最大值。要仅指定一侧的边界，请使用 `MinValue` 或 `MaxValue` 常量——例如，`[Range(int.MinValue, 50)]`。 |
| --- | --- | --- |
| `RegularExpression` | `[RegularExpression("pattern")]` | 此特性确保字符串值与指定的正则表达式模式匹配。请注意，模式必须匹配用户提供的整个值，而不仅仅是其中的子字符串。默认情况下，它区分大小写，但你可以通过应用 `(?i)` 修饰符使其不区分大小写——即 `[RegularExpression("(?i)mypattern")]`。 |
| `Required` | `[Required]` | 此特性确保值不为空或仅由空格组成的字符串。如果你希望将空白视为有效，请使用 `[Required(AllowEmptyStrings = true)]`。 |
| `StringLength` | `[StringLength(10)]` | 此特性确保字符串值的长度不超过指定的最大长度。你还可以指定最小长度：`[StringLength(10, MinimumLength=2)]`。 |

所有验证特性都支持通过设置 `ErrorMessage` 属性的值来指定自定义错误消息，如下所示：

```
...
[UIHint("Date")]
[Required(ErrorMessage = "请输入日期")]
public DateTime Date { get; set; }
...
```

如果没有自定义错误消息，则会使用默认消息，但这些默认消息往往会暴露模型类的详细信息，除非同时使用 `Display` 属性（这也是我对 `ClientName` 属性采用的组合方式），否则这些信息对用户来说毫无意义。

```
...
[Required]
[Display(Name = "name")]
public string ClientName { get; set; }
...
```

由 `Required` 属性生成的默认消息会反映 `Display` 属性指定的名称，因此不会向用户暴露属性名称。

要使这种验证一致地工作，需要一些注意。例如，考虑应用于 `TermsAccepted` 属性的特性：

```
...
[Range(typeof(bool), "true", "true", ErrorMessage="You must accept the terms")]
public bool TermsAccepted { get; set; }
...
```

我想确保用户勾选了接受条款的复选框。我不能使用 `Required` 属性，因为如果用户没有选中单选按钮，浏览器会为此属性发送 `false` 值。为了解决这个问题，我使用了 `Range` 属性的一个特性，该特性允许我提供一个 `Type`，并将上下限指定为字符串值。通过将两个边界都设置为 `true`，我为使用复选框编辑的 `bool` 属性创建了等效于 `Required` 属性的功能。可能需要一些实验来确保验证属性和浏览器发送的数据能够协同工作。

在模型类上使用验证属性意味着可以简化控制器中的操作方法，如清单 27-18 所示。

```
using System;
using Microsoft.AspNetCore.Mvc;
using ModelValidation.Models;
using Microsoft.AspNetCore.Mvc.ModelBinding;
namespace ModelValidation.Controllers {
public class HomeController : Controller {
public IActionResult Index() =>
View("MakeBooking", new Appointment() { Date = DateTime.Now });
[HttpPost]
public ViewResult MakeBooking(Appointment appt) {
if (ModelState.GetValidationState(nameof(appt.Date))
== ModelValidationState.Valid
&& ModelState.GetValidationState(nameof(appt.ClientName))
== ModelValidationState.Valid
&& appt.ClientName.Equals("Joe", StringComparison.OrdinalIgnoreCase)
&& appt.Date.DayOfWeek == DayOfWeek.Monday) {
ModelState.AddModelError("",
"Joe cannot book appointments on Mondays");
}
if (ModelState.IsValid) {
return View("Completed", appt);
} else {
return View();
}
}
}
}
清单 27-18. 在 HomeController.cs 文件中移除属性级验证
```

验证属性在操作方法被调用之前应用，这意味着在执行模型级验证时，我仍然可以依赖模型状态来确定各个属性是否有效。要查看验证属性的实际效果，请启动应用程序并在不输入任何数据的情况下提交表单，如图 27-7 所示。

![A338050_6_En_27_Fig7_HTML.jpg](img/A338050_6_En_27_Fig7_HTML.jpg)

图 27-7. 使用验证属性

### 创建自定义属性验证属性

可以通过创建一个实现 `IModelValidator` 接口的属性来扩展验证过程。为了演示，我创建了一个 `Infrastructure` 文件夹，并向其中添加了一个名为 `MustBeTrueAttribute.cs` 的类文件，在该文件中定义了清单 27-19 所示的类。

```
using System;
using System.Collections.Generic;
using System.Linq;
using Microsoft.AspNetCore.Mvc.ModelBinding.Validation;
namespace ModelValidation.Infrastructure {
public class MustBeTrueAttribute : Attribute, IModelValidator {
public bool IsRequired => true;
public string ErrorMessage { get; set; } = "This value must be true";
public IEnumerable Validate(
ModelValidationContext context) {
bool? value = context.Model as bool?;
if (!value.HasValue || value.Value == false) {
return new List {
new ModelValidationResult("", ErrorMessage)
};
} else {
return Enumerable.Empty();
}
}
}
}
清单 27-19. Infrastructure 文件夹中 MustBeTrueAttribute.cs 文件的内容
```

`IModelValidator` 接口定义了一个 `IsRequired` 属性，用于指示此类的验证是否是必需的（这有点误导，因为此属性返回的值仅用于对验证属性进行排序，以便先执行必需的属性）。`Validate` 方法用于执行验证，并通过 `ModelValidationContext` 类的实例接收信息，其最有用的属性在表 27-8 中描述。

表 27-8. 有用的 `ModelValidationContext` 类

| 名称 | 描述 |
| --- | --- |
| `Model` | 此属性返回要验证的属性值，在示例中将是 `TermsAccepted` 属性的值。 |
| `Container` | 此属性返回包含该属性的对象，在示例中将是 `Appointment` 对象。 |
| `ActionContext` | 此属性返回一个 `ActionContext` 对象，该对象提供上下文数据并描述将处理请求的操作方法。 |
| `ModelMetadata` | 此属性返回一个 `ModelMetadata` 对象，该对象详细描述了正在验证的模型类。 |

`Validate`方法返回一个`ModelValidationResult`对象序列，每个对象描述一个单独的验证错误。在示例属性中，如果模型值不为`true`，则创建一个`ModelValidationResult`。`ModelValidationResult`构造函数的第一个参数是与错误关联的属性名称，在验证单个属性时指定为空字符串。第二个参数是向用户显示的错误消息。在清单 27-20 中，我用自定义属性替换了`Range`属性。

```csharp
using System;
using System.ComponentModel.DataAnnotations;
using ModelValidation.Infrastructure;
namespace ModelValidation.Models {
public class Appointment {
[Required]
[Display(Name = "name")]
public string ClientName { get; set; }
[UIHint("Date")]
[Required(ErrorMessage = "Please enter a date")]
public DateTime Date { get; set; }
[MustBeTrue(ErrorMessage = "You must accept the terms")]
public bool TermsAccepted { get; set; }
}
}
```
清单 27-20. 在 Appointment.cs 文件中应用自定义验证属性

使用自定义验证属性的结果与使用`Range`属性完全相同，但自定义属性的目的在阅读代码时更加明显。

### 执行客户端验证

到目前为止，我演示的验证技术都是服务器端验证的示例。这意味着用户将其数据提交到服务器，服务器验证数据并发回验证结果（要么是处理数据成功，要么是需要更正的错误列表）。

在 Web 应用程序中，用户通常期望立即获得验证反馈——无需向服务器提交任何内容。这被称为客户端验证，并使用 JavaScript 实现。用户输入的数据在发送到服务器之前进行验证，为用户提供即时反馈和纠正问题的机会。

MVC 支持非侵入式客户端验证。所谓“非侵入式”，是指验证规则通过添加到视图生成的 HTML 元素上的属性来表达。这些属性由 MVC 附带的一个 JavaScript 库解释，该库进而配置 jQuery Validation 库，由后者执行实际的验证工作。在接下来的章节中，我将向你展示内置验证支持的工作原理，并演示如何扩展功能以提供自定义客户端验证。

> **提示**
>
> 客户端验证侧重于验证单个属性。事实上，使用 MVC 自带的内置支持很难设置模型级别的客户端验证。因此，大多数 MVC 应用程序将客户端验证用于属性级别的问题，并依赖服务器端验证来处理整个模型。

第一步是使用 Bower 向应用程序添加新的 JavaScript 包，如清单 27-21 所示。

```json
{
  "name": "asp.net",
  "private": true,
  "dependencies": {
    "bootstrap": "3.3.6",
    "jquery": "2.2.4",
    "jquery-validation": "1.15.0",
    "jquery-validation-unobtrusive": "3.2.5"
  }
}
```
清单 27-21. 在 bower.json 文件中添加包

使用客户端验证意味着要向视图中添加三个 JavaScript 文件：jQuery 库、jQuery Validation 库和 Microsoft 非侵入式验证库，所有这些文件如清单 27-22 所示。

```html
@model Appointment
@{ Layout = "_Layout"; }
@section scripts {
  <script src="~/lib/jquery/dist/jquery.min.js"></script>
  <script src="~/lib/jquery-validation/dist/jquery.validate.min.js"></script>
  <script src="~/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.min.js"></script>
}
<h1>预约</h1>
<form asp-action="MakeBooking" method="post">
  <p>您的姓名：<input asp-for="ClientName" /></p>
  <p>预约日期：<input asp-for="Date" /></p>
  <p><input asp-for="TermsAccepted" /> 我接受条款和条件</p>
  <input type="submit" value="进行预约" />
</form>
```
清单 27-22. 在 MakeBooking.cshtml 文件中添加验证 JavaScript 元素

这些文件必须按所示顺序添加。当标签助手转换 `input` 元素时，它们会检查应用于模型类属性的验证属性，并将这些属性添加到输出元素中。如果你运行应用程序并检查发送到浏览器的 HTML，你会看到类似这样的元素：

```html
<input data-val="true" data-val-required="“日期”字段是必填的。" id="Date" name="Date" type="datetime-local" value="" />
```

JavaScript 代码会查找带有 `data-val` 属性的元素，并在用户提交表单时在浏览器中执行本地验证，而无需向服务器发送 HTTP 请求。你可以通过运行应用程序并提交表单来查看效果，同时使用 F12 工具注意观察，即使没有向服务器发送 HTTP 请求，验证错误消息也会显示出来。

## 避免与浏览器验证冲突

当前一代的某些 HTML5 浏览器支持基于应用于 `input` 元素的属性的简单客户端验证。其基本思想是，例如，一个应用了 `required` 属性的 `input` 元素，当用户尝试提交表单而未提供值时，会导致浏览器显示验证错误。

如果你像本章中一直做的那样从模型生成表单元素，那么你不会遇到浏览器验证的问题，因为 MVC 生成并使用数据属性来表示验证规则（例如，必须包含值的 `input` 元素用 `data-val-required` 属性表示，浏览器无法识别该属性）。

但是，如果你无法完全控制应用程序中的标记，则可能会遇到问题，这种情况在你传递其他地方生成的内容时经常发生。结果是 jQuery 验证和浏览器验证都可以对表单进行操作，这只会让用户感到困惑。为避免此问题，你可以向 `form` 元素添加 `novalidate` 属性。

MVC 客户端验证的一个优点是，用于指定验证规则的相同属性既在客户端应用，也在服务器端应用。这意味着来自不支持 JavaScript 的浏览器的数据与支持 JavaScript 的浏览器受到相同的验证，无需任何额外工作。然而，这确实意味着自定义验证属性不支持客户端验证，因为 JavaScript 代码无法在客户端实现自定义逻辑。或者换句话说，如果你想使用客户端验证，你需要坚持使用表 27-7 中描述的内置属性。

## MVC 客户端验证与 jQuery 验证

MVC 客户端验证功能构建在 jQuery Validation 库之上。如果你愿意，可以直接使用 Validation 库而忽略 MVC 功能。Validation 库灵活且功能丰富。即使只是为了了解如何自定义 MVC 功能以充分利用可用的验证选项，它也值得探索。我在我的 *Pro jQuery 2.0* 一书中深入介绍了 jQuery Validation 库，该书也由 Apress 出版。

## 执行远程验证

本章描述的最后一个验证功能是远程验证。这是一种客户端验证技术，它调用服务器上的操作方法执行验证。

远程验证的一个常见示例是检查用户名在应用程序中是否可用，当用户名必须唯一时，用户提交数据，并执行客户端验证。作为此过程的一部分，会向服务器发送一个 Ajax 请求来验证所请求的用户名。如果用户名已被占用，则会显示验证错误，以便用户输入其他值。

这看起来可能像常规的服务器端验证，但这种方法有一些好处。首先，只有某些属性会进行远程验证；客户端验证的好处仍然适用于用户输入的所有其他数据值。其次，请求相对轻量，专注于验证，而不是处理整个模型对象。

第三个区别是远程验证在后台执行。用户无需单击提交按钮然后等待新视图被渲染并返回。这提供了更灵敏的用户体验，尤其是在浏览器和服务器之间存在慢速网络时。

话虽如此，远程验证是一种折衷方案。它在客户端验证和服务器端验证之间取得了平衡，但它确实需要向应用程序服务器发送请求，并且验证速度不如普通客户端验证快。

# 使用远程验证的第一步是创建一个可以验证模型属性之一的操作方法

我将验证 `Appointment` 模型的 `Date` 属性，以确保请求的预约是在未来。（这是我在本章开头使用的原始验证规则之一，但无法使用标准客户端验证功能进行验证。）清单 27-23 显示了向 `Home` 控制器添加 `ValidateDate` 操作方法。

```csharp
using System;
using Microsoft.AspNetCore.Mvc;
using ModelValidation.Models;
using Microsoft.AspNetCore.Mvc.ModelBinding;
namespace ModelValidation.Controllers {
public class HomeController : Controller {
public IActionResult Index() =>
View("MakeBooking", new Appointment() { Date = DateTime.Now });
[HttpPost]
public ViewResult MakeBooking(Appointment appt) {
if (ModelState.GetValidationState(nameof(appt.Date))
== ModelValidationState.Valid
&& ModelState.GetValidationState(nameof(appt.ClientName))
== ModelValidationState.Valid
&& appt.ClientName.Equals("Joe", StringComparison.OrdinalIgnoreCase)
&& appt.Date.DayOfWeek == DayOfWeek.Monday) {
ModelState.AddModelError("",
"Joe cannot book appointments on Mondays");
}
if (ModelState.IsValid) {
return View("Completed", appt);
} else {
return View();
}
}
public JsonResult ValidateDate(string Date) {
DateTime parsedDate;
if (!DateTime.TryParse(Date, out parsedDate)) {
return Json("Please enter a valid date (mm/dd/yyyy)");
} else if (DateTime.Now > parsedDate) {
return Json("Please enter a date in the future");
} else {
return Json(true);
}
}
}
}
```

支持远程验证的操作方法必须返回 `JsonResult` 类型，这告诉 MVC 我正在处理 JSON 数据，如第 20 章所述。除了返回结果外，验证操作方法还必须定义一个参数，其名称与被验证的数据字段名称相同；在本例中为 `Date`。在操作方法内部，通过将值解析为 `DateTime` 对象并检查其是否属于未来日期来执行验证。

## 提示

我本可以利用模型绑定，使操作方法的参数成为 `DateTime` 对象，但这样做意味着如果用户输入了无意义的值（例如 `apple`），验证方法将不会被调用。这是因为模型绑定器无法从 `apple` 创建 `DateTime` 对象，并在尝试时抛出异常。远程验证功能无法表达该异常，因此会被静默丢弃。这会产生不良效果，即数据字段不会被高亮标记，从而给用户造成其输入值有效的印象。作为一般规则，远程验证的最佳方法是在操作方法中接受 `string` 参数，并显式执行任何类型转换、解析或模型绑定。

我使用 `Json` 方法表达验证结果，该方法会创建一个 JSON 格式的结果，供客户端远程验证脚本解析和处理。如果值有效，则将 `true` 作为参数传递给 `Json` 方法，如下所示：

```csharp
...
return Json(true);
...
```

如果存在问题，则将用户应看到的验证错误消息作为参数传递，如下所示：

```csharp
...
return Json("Please enter a date in the future");
...
```

要使用远程验证方法，我将 `Remote` 特性应用于模型类中的属性，如清单 27-24 所示。

```csharp
using System;
using System.ComponentModel.DataAnnotations;
using ModelValidation.Infrastructure;
using Microsoft.AspNetCore.Mvc;
namespace ModelValidation.Models {
public class Appointment {
[Required]
[Display(Name = "name")]
public string ClientName { get; set; }
[UIHint("Date")]
[Required(ErrorMessage = "Please enter a date")]
[Remote("ValidateDate", "Home")]
public DateTime Date { get; set; }
[MustBeTrue(ErrorMessage = "You must accept the terms")]
public bool TermsAccepted { get; set; }
}
}
```

该特性的参数是用于生成 URL 的操作和控制器名称，JavaScript 验证库将调用该 URL 执行验证——在本例中，是 `Home` 控制器上的 `ValidateDate` 操作。

你可以通过启动应用程序、导航到 `/Home` URL 并输入一个过去的日期来查看远程验证的工作方式。当你选择一个值并且焦点移动到另一个元素时，验证消息将出现，如图 27-8 所示。

![A338050_6_En_27_Fig8_HTML.jpg](img/A338050_6_En_27_Fig8_HTML.jpg)

## 警告

当用户首次提交表单时，验证操作方法将被调用，之后每次编辑数据时都会再次调用。对于文本输入元素，每次按键都会导致对服务器的调用。对于某些应用程序，这可能会产生大量请求，在指定应用程序生产环境所需的服务器容量和带宽时必须考虑到这一点。此外，对于验证成本较高的属性（例如，必须查询速度较慢的服务器以确定用户名是否唯一），你可能选择不使用远程验证。