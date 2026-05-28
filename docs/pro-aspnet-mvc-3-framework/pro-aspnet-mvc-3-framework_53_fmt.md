# 第 18 章 模型验证

*图 18-1：示例应用程序中视图的演进过程*

目前，我们的应用程序会接受用户提交的任何数据，但为了维护应用程序和领域模型的完整性，在接收用户提交的`Appointment`之前，我们需要确保满足三个条件：

- 用户必须提供姓名。
- 用户必须提供未来日期（格式为`mm/dd/yyyy`）。
- 用户必须勾选复选框以接受条款和条件。

模型验证就是强制执行这些要求的过程。在接下来的章节中，我们将介绍可用于检查用户提供数据的不同技术，以及当无法使用用户提交的数据时，如何向用户提供反馈。

## 显式验证模型

验证模型最直接的方式是在操作方法中进行。清单 18-4 展示了如何实现这一点。

*清单 18-4：显式验证模型*

```csharp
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
        repository.SaveAppointment(appt);
        return View("Completed", appt);
    } else {
        return View();
    }
}
```

我们检查模型绑定器分配给参数对象属性的值，并将发现的任何错误注册到`ModelState`属性中，该属性是我们的控制器从其基类继承而来的。例如，考虑我们如何检查`ClientName`属性：

```csharp
if (string.IsNullOrEmpty(appt.ClientName)) {
    ModelState.AddModelError("ClientName", "Please enter your name");
}
```

我们希望用户为此属性提供一个值，因此我们使用静态方法`string.IsNullOrEmpty`来检查该属性。如果未收到值，我们使用`ModelState.AddModelError`方法指定存在问题的属性名称（`ClientName`）以及应显示给用户以帮助他们纠正问题的消息（`Please enter your name`）。

我们可以通过使用`ModelState.IsValidField`方法来检查模型绑定器是否能够为属性赋值。我们对`Date`属性执行此操作，以确保模型绑定器能够解析用户提交的值；如果不能，则无需执行额外的检查并报告额外的错误。

![Image 182](img/index-597_1.png)

在验证了模型对象中的所有属性之后，我们读取`ModelState.IsValid`属性以查看是否存在错误。如果我们注册了任何问题，或者模型绑定器遇到了任何问题，此属性将返回`false`：

```csharp
if (ModelState.IsValid) {
    repository.SaveAppointment(appt);
    return View("Completed", appt);
} else {
    return View();
}
```

如果没有问题，我们通过存储库保存预约并渲染`Completed`视图。如果存在问题，我们只需调用不带参数的`View`方法。这会导致当前视图被重新渲染，以便用户可以看到错误并更正输入值。

用于生成模型属性编辑器的模板化视图帮助器会检查验证错误。如果某个属性报告了错误，则帮助器会向输入元素添加一个名为`input-validation-error`的 CSS 类。`~/Content/Site.css`文件包含此样式的默认定义，如下所示：

```css
.input-validation-error {
    border: 1px solid #ff0000;
    background-color: #ffeeee;
}
```

这会在存在错误的任何元素上设置红色边框和粉色背景。图 18-2 展示了示例中所有三个属性的效果。

*图 18-2：错误导致元素高亮显示*

## 复选框样式设置

某些浏览器（包括 Chrome 和 Firefox）会忽略应用于复选框的样式，导致视觉反馈不一致。解决方案是：在 `~/Views/Shared/EditorTemplates/Boolean.cshtml` 中创建自定义模板来替换布尔编辑器模板，并将复选框包裹在 `div` 元素中。以下是我们使用的一个模板，你可以根据自身应用进行调整：

```html
@model bool?

@if (ViewData.ModelMetadata.IsNullableValueType) {
    @Html.DropDownListFor(m => m, new SelectList(new [] {"未设置", "是", "否"}, Model))
} else {
    ModelState state = ViewData.ModelState[ViewData.ModelMetadata.PropertyName];
    bool value = Model ?? false;
    if (state != null && state.Errors.Count > 0) {
        <div class="input-validation-error" style="float:left">
            @Html.CheckBox("", value)
        </div>
    } else {
        @Html.CheckBox("", value)
    }
}
```

如果应用该模板的属性存在任何模型错误，此模板会将复选框包裹在一个应用了 `input-validation-error` 样式的 `div` 元素中。你可以在第 16 章中了解更多关于替换编辑器模板的内容。

## 显示验证消息

模板化辅助方法应用于输入元素的 CSS 样式表明字段存在问题，但并未告知用户具体问题是什么。幸运的是，有一些便捷的 HTML 辅助方法可以帮助我们实现这一点。清单 18-5 展示了其中一种辅助方法在 `MakeBooking` 视图中的应用。

*清单 18-5. 使用验证摘要辅助方法*

```html
@model MvcApp.Models.Appointment
@{
    ViewBag.Title = "进行预约";
}
<h4>预约</h4>
@using (Html.BeginForm()) {
    @Html.ValidationSummary()
    <p>您的姓名：@Html.EditorFor(m => m.ClientName)</p>
    <p>预约日期：@Html.EditorFor(m => m.Date)</p>
    <p>@Html.EditorFor(m => m.TermsAccepted) 我接受条款与条件</p>
    <input type="submit" value="进行预约" />
}
```

`Html.ValidationSummary` 辅助方法会将我们已注册的验证错误摘要添加到显示给用户的页面中。如果没有错误，该辅助方法不会生成任何 HTML。

图 18-3 演示了验证摘要的使用。

*图 18-3. 显示验证摘要*

验证摘要会显示我们在操作方法中使用 `ModelState` 注册的错误消息。清单 18-6 展示了该辅助方法生成的 HTML。

*清单 18-6. `ValidationSummary` 辅助方法生成的 HTML*

```html
<div class="validation-summary-errors" data-valmsg-summary="true">
    <ul>
        <li>请输入您的姓名</li>
        <li>请输入未来的日期</li>
        <li>您必须接受条款</li>
    </ul>
</div>
```

错误以包含在 `div` 元素中的列表形式呈现，并应用了 `validation-summary-errors` 样式。此样式在 `~/Content/Site.css` 中定义，可根据需要更改。默认样式使错误文本变为粗体红色，如下所示：

# ValidationSummary 方法与模型验证

```css
.validation-summary-errors {
    font-weight: bold;
    color: #ff0000;
}
```

`ValidationSummary` 方法有多个重载版本；表 18-1 列出了最常用的几个。

**表 18-1. `ValidationSummary` 辅助方法的有用重载**

| 重载方法 | 描述 |
|-------------------|-------------|
| `Html.ValidationSummary()` | 为所有验证错误生成摘要。 |
| `Html.ValidationSummary(bool)` | 如果 `bool` 参数为 `true`，则仅显示模型级错误（参见表后说明）。如果参数为 `false`，则显示所有错误。 |
| `Html.ValidationSummary(string)` | 在所有验证错误摘要之前显示一条消息（包含在 `string` 参数中）。 |
| `Html.ValidationSummary(bool, string)` | 在验证错误之前显示一条消息。如果 `bool` 参数为 `true`，则仅显示模型级错误。 |

`ValidationSummary` 辅助方法的一些重载允许我们指定仅显示*模型级错误*。到目前为止，我们使用 `ModelState` 注册的错误都是*属性级错误*，这意味着给定属性提供的值存在问题，更改该值可以解决问题。

相比之下，当两个或多个属性值之间的交互产生问题时，可以使用模型级错误。举个简单的例子，假设名为 Joe 的客户不能在周一进行预约。清单 18-7 展示了如何强制执行此规则并将任何问题报告为模型级验证错误。

**清单 18-7. 模型级验证错误**

```csharp
public ViewResult MakeBooking(Appointment appt) {
    if (string.IsNullOrEmpty(appt.ClientName)) {
        ModelState.AddModelError("ClientName", "请输入您的姓名");
    }
    if (ModelState.IsValidField("Date") && DateTime.Now > appt.Date) {
        ModelState.AddModelError("Date", "请输入未来的日期");
    }
    if (!appt.TermsAccepted) {
        ModelState.AddModelError("TermsAccepted", "您必须接受条款");
    }
    if (ModelState.IsValidField("ClientName") && ModelState.IsValidField("Date")
        && appt.ClientName == "Joe" && appt.Date.DayOfWeek == DayOfWeek.Monday) {
        ModelState.AddModelError("", "Joe 不能在周一进行预约");
    }
    if (ModelState.IsValid) {
        repository.SaveAppointment(appt);
        return View("Completed", appt);
    } else {
        return View();
    }
}
```

在检查 Joe 是否试图在周一预约之前，我们使用 `ModelState.IsValidField` 方法确保有有效的 `ClientName` 和 `Date` 值可供使用。这意味着，除非之前对属性的检查成功，否则我们不会生成模型级错误。我们通过将空字符串 (`""`) 作为第一个参数传递给 `ModelState.AddModelError` 方法来注册模型级错误，如下所示：

```csharp
ModelState.AddModelError("", "Joe 不能在周一进行预约");
```

使用接受 `bool` 参数的 `ValidationSummary` 重载，我们可以仅显示模型级错误，如图 18-4 所示。

**图 18-4. 仅显示模型级错误**

从图中可以看到有两个验证错误。第一个是 Joe 试图在周一预约产生的模型级错误。第二个是条款与条件复选框未被选中。由于我们在验证摘要中仅显示模型级错误，用户将看不到关于此问题的任何信息。

### 显示属性级验证消息

我们可能希望将验证摘要限制为仅显示模型级错误的原因是，我们可以将属性级错误显示在字段旁边。如果这样做，我们就不想重复显示属性特定的消息。清单 18-8 展示了更新后的 `MakeBooking` 视图，它在摘要中显示模型级错误，并在相应的输入字段旁边显示属性级错误。

**清单 18-8. 使用属性特定的验证错误消息**

```razor
@model MvcApp.Models.Appointment
@{
    ViewBag.Title = "进行预约";
}
<h4>预约</h4>
@using (Html.BeginForm()) {
    @Html.ValidationSummary(true)
    <p>
        您的姓名：@Html.EditorFor(m => m.ClientName)
        @Html.ValidationMessageFor(m => m.ClientName)
    </p>
    <p>
        预约日期：@Html.EditorFor(m => m.Date)
        @Html.ValidationMessageFor(m => m.Date)
    </p>
    <p>
        @Html.EditorFor(m => m.TermsAccepted) 我接受条款与条件
        @Html.ValidationMessageFor(m => m.TermsAccepted)
    </p>
    <input type="submit" value="进行预约" />
}
```

`Html.ValidationMessageFor` 辅助方法显示单个模型属性的验证错误。图 18-5 展示了此辅助方法的效果。

**图 18-5. 使用逐属性验证消息辅助方法**

### 使用替代验证技术

在操作方法中执行模型验证只是 MVC 框架中可用的验证技术之一。在接下来的章节中，我们将向你展示如何使用一些不同的方法。

### 在模型绑定器中执行验证

默认的模型绑定器会在绑定过程中执行验证。例如，图 18-7 展示了当我们清空 `Date` 字段并提交表单时会发生什么。

**图 18-7. 来自模型绑定器的验证消息**

你可以看到 `Date` 字段显示了一个错误（我们已切换回在验证摘要中显示所有消息）。此消息由模型绑定器添加，因为它无法根据我们在表单中提交的空字段创建 `DateTime` 对象。

模型绑定器会对模型对象中的每个属性执行一些基本验证。如果未提供值，则会显示图 18-7 所示的消息。如果我们提供的值无法解析为模型属性类型，则会显示不同的消息，如图 18-8 所示。

**图 18-8. 模型绑定器显示的格式验证错误**

内置的默认模型绑定器类 `DefaultModelBinder` 为我们提供了一些有用的方法，我们可以重写这些方法以向绑定器添加验证。表 18-2 描述了这些方法。

**表 18-2. 用于向模型绑定过程添加验证的 `DefaultModelBinder` 方法**

| 方法 | 描述 | 默认实现 |
|--------|-------------|------------------------|
| `OnModelUpdated` | 当绑定器尝试为模型对象中的所有属性赋值时调用 | 应用由模型元数据定义的验证规则，并将任何错误注册到 `ModelState` 中。我们将在本章后面描述元数据在验证中的使用。 |
| `SetProperty` | 当绑定器想要为特定属性应用值时调用 | 如果属性不能包含 null 值且没有要应用的值，则会将 `The <name> field is required` 错误注册到 `ModelState` 中（见图 18-7）。如果有值但无法解析，则会将 `The value <value> is not valid for <name>` 错误注册到 `ModelState` 中（见图 18-8）。 |

我们可以重写表 18-2 中所示的方法，将我们的验证逻辑推入绑定器中。清单 18-8 提供了一个演示。我们包含此示例是为了展示可能性，但我们建议使用本章后面讨论的验证提供程序。

**清单 18-8. 从 `DefaultModelBinder` 派生以将验证推入绑定过程**

# 自定义模型绑定器验证

```csharp
using System;
using System.ComponentModel;
using System.Web.Mvc;
using MvcApp.Models;

namespace MvcApp.Infrastructure {
    public class ValidatingModelBinder : DefaultModelBinder {
        protected override void SetProperty(ControllerContext controllerContext,
            ModelBindingContext bindingContext, PropertyDescriptor propertyDescriptor,
            object value) {
            // 确保我们调用基类实现
            base.SetProperty(controllerContext, bindingContext, propertyDescriptor, value);

            // 执行我们的属性级验证
            switch (propertyDescriptor.Name) {
                case "ClientName":
                    if (string.IsNullOrEmpty((string)value)) {
                        bindingContext.ModelState.AddModelError("ClientName",
                            "Please enter your name");
                    }
                    break;
                case "Date":
                    if (bindingContext.ModelState.IsValidField("Date") &&
                        DateTime.Now > ((DateTime)value)) {
                        bindingContext.ModelState.AddModelError("Date",
                            "Please enter a date in the future");
                    }
                    break;
                case "TermsAccepted":
                    if (!((bool)value)) {
                        bindingContext.ModelState.AddModelError("TermsAccepted",
                            "You must accept the terms");
                    }
                    break;
            }
        }

        protected override void OnModelUpdated(ControllerContext controllerContext,
            ModelBindingContext bindingContext) {

            // 确保调用基类实现
            base.OnModelUpdated(controllerContext, bindingContext);

            // 获取模型
            Appointment model = bindingContext.Model as Appointment;

            // 应用模型级验证
            if (model != null &&
                bindingContext.ModelState.IsValidField("ClientName") &&
                bindingContext.ModelState.IsValidField("Date") &&
                model.ClientName == "Joe" &&
                model.Date.DayOfWeek == DayOfWeek.Monday) {
                bindingContext.ModelState.AddModelError("",
                    "Joe 不能在周一预约");
            }
        }
    }
}
```

## 模型绑定器验证逻辑

模型绑定器的验证看起来比实际复杂。验证逻辑与我们在操作方法中包含它时完全相同。我们在 `SetProperty` 方法中执行属性级验证。`SetProperty` 方法会为每个模型属性调用。在绑定过程的这个阶段，模型对象尚未完全构建，因此我们依赖方法的参数来执行验证。我们从 `PropertyDescriptor` 参数获取属性名称，从 `object` 参数获取将要分配给属性的值，并通过 `BindingContext` 参数访问 `ModelState`。

我们在 `OnModelUpdated` 方法中执行模型级验证。在绑定过程的这个阶段，值已应用于模型对象，因此我们可以读取模型属性来执行验证。

> **注意** 当以这种方式使用绑定器执行模型验证时，调用 `SetProperty` 和 `OnModelUpdated` 方法的基类实现非常重要。如果不这样做，我们将失去对某些关键功能的支持，例如使用元数据验证模型（本章稍后讨论）。

我们必须在 `Global.asax` 的 `Application_Start` 方法中注册验证绑定器，如下所示：

```csharp
protected void Application_Start() {
    AreaRegistration.RegisterAllAreas();
    ModelBinders.Binders.Add(typeof(Appointment), new ValidatingModelBinder());
    RegisterGlobalFilters(GlobalFilters.Filters);
    RegisterRoutes(RouteTable.Routes);
}
```

由于我们已经将 `Appointment` 模型类的验证逻辑移到了绑定器中，因此可以简化操作方法，如清单 18-9 所示。

**清单 18-9.** *简化的操作方法*

```csharp
[HttpPost]
public ViewResult MakeBooking(Appointment appt) {
    if (ModelState.IsValid) {
        repository.SaveAppointment(appt);
        return View("Completed", appt);
    } else {
        return View();
    }
}
```

我们在绑定器中注册的任何错误都会出现在操作方法的 `ModelState` 中。这意味着我们可以检查 `ModelState.IsValid` 属性，如果绑定器已注册验证错误，则该属性将为 `false`。如果没有验证错误，则保存 `Appointment` 对象并呈现 `Completed` 视图。如果有验证错误，则呈现当前视图并向用户显示错误消息。

### 使用元数据指定验证规则

我们不必以编程方式指定验证逻辑。MVC 框架支持使用元数据来表达模型验证规则。使用元数据的好处是，我们的验证规则会在绑定过程应用于模型类的任何地方强制执行，而不是仅存在于单个操作方法中。验证属性由内置的默认模型绑定器类 `DefaultModelBinder` 检测并强制执行。这些属性应用于模型类，如清单 18-10 所示。

**清单 18-10.** *使用属性定义验证规则*

# 第 18 章 ■ 模型验证

```csharp
using System;
using System.ComponentModel.DataAnnotations;
using MvcApp.Infrastructure;

namespace MvcApp.Models {
    public class Appointment {
        [Required]
        public string ClientName { get; set; }

        [DataType(DataType.Date)]
        [Required(ErrorMessage="请输入日期")]
        public DateTime Date { get; set; }

        [Range(typeof(bool), "true", "true", ErrorMessage="您必须接受条款")]
        public bool TermsAccepted { get; set; }
    }
}
```

我们在清单中使用了两个验证属性——`Required` 和 `Range`。`Required` 属性指定如果用户未提交属性的值，则视为验证错误。`Range` 属性指定仅接受值的子集。表 18-3 显示了一组内置验证属性。

### 表 18-3. 内置验证属性

| 属性 | 示例 | 描述 |
|-----------|---------|-------------|
| `Compare` | `[Compare("MyOtherProperty")]` | 两个属性必须具有相同的值。当您要求用户两次提供相同信息（例如电子邮件地址或密码）时，这很有用。 |
| `Range` | `[Range(10, 20)]` | 数值（或任何实现 `IComparable` 的属性类型）不得超出指定的最小值和最大值。要仅指定一侧的边界，请使用 `MinValue` 或 `MaxValue` 常量——例如，`[Range(int.MinValue, 50)]`。 |
| `RegularExpression` | `[RegularExpression("pattern")]` | 字符串值必须匹配指定的正则表达式模式。请注意，模式必须匹配用户提供的`整个`值，而不仅仅是其中的子字符串。默认情况下，它区分大小写匹配，但您可以通过应用 `(?i)` 修饰符使其不区分大小写——即 `[RegularExpression("(?i)mypattern")]`。 |
| `Required` | `[Required]` | 值不能为空或仅由空格组成的字符串。如果您希望将空格视为有效，请使用 `[Required(AllowEmptyStrings = true)]`。 |
| `StringLength` | `[StringLength(10)]` | 字符串值不能超过指定的最大长度。我们还可以指定最小长度：`[StringLength(10, MinimumLength=2)]`。 |

所有验证属性都允许我们通过设置 `ErrorMessage` 属性的值来指定自定义错误消息，如下所示：

```csharp
[Required(ErrorMessage="请输入日期")]
```

如果我们不提供自定义错误消息，则将使用默认消息，例如我们在图 18-7 和 18-8 中看到的那些。验证属性非常基础，它们只允许我们执行属性级验证。即便如此，我们仍然需要使用一些技巧来使事情一致地工作。例如，考虑我们应用于 `TermsAccepted` 属性的验证属性：

```csharp
[Range(typeof(bool), "true", "true", ErrorMessage="您必须接受条款")]
public bool TermsAccepted { get; set; }
```

我们想确保用户勾选了接受条款的复选框。我们不能使用 `Required` 属性，因为 `bool` 值的模板化帮助器会生成一个隐藏的 HTML 元素，以确保即使未勾选复选框，我们也能获得一个值。为了解决这个问题，我们使用了 `Range` 属性的一个功能，该功能允许我们提供一个 `Type` 并将上下限指定为字符串值。通过将两个边界都设置为 `true`，我们为使用复选框编辑的 `bool` 属性创建了等效于 `Required` 属性的功能。

> **提示** `DataType` 属性不能用于验证用户输入——只能用于使用模板化帮助器（在第 16 章中描述）呈现值时提供提示。因此，例如，不要期望 `DataType(DataType.EmailAddress)` 属性强制执行特定格式。

### 创建自定义属性验证属性

使用 `Range` 属性重新创建 `Required` 属性行为的技巧有点笨拙。幸运的是，我们不仅限于内置属性；我们还可以通过从 `ValidationAttribute` 类派生并实现我们自己的验证逻辑来创建自己的属性。清单 18-11 提供了一个演示。

**清单 18-11.** *自定义属性验证属性*

```csharp
public class MustBeTrueAttribute : ValidationAttribute {
    public override bool IsValid(object value) {
        return value is bool && (bool)value;
    }
}
```

### 自定义验证属性

我们的新属性`MustBeTrueAttribute`重写了基类的`IsValid`方法。绑定器会调用此方法，并将用户提供的值作为参数传入。在这个示例中，我们的验证逻辑很简单：如果值是布尔类型且为`true`，则该值有效。我们通过从`IsValid`方法返回`true`来表示值有效。我们可以按如下方式应用自定义属性：

```csharp
[MustBeTrue(ErrorMessage="You must accept the terms")]
public bool TermsAccepted { get; set; }
```

这比滥用`Range`属性更简洁、更易于理解。我们还可以从内置验证属性派生以扩展其功能。例如，清单 18-12 展示了如何基于`Required`属性构建，以确保提供了日期值，并且如果提供了，它满足我们的要求。

**清单 18-12.** *从内置验证属性派生*

```csharp
public class FutureDateAttribute : RequiredAttribute {
    public override bool IsValid(object value) {
        return base.IsValid(value) &&
               value is DateTime &&
               ((DateTime)value) > DateTime.Now;
    }
}
```

我们在基类验证逻辑的基础上应用自定义验证逻辑。我们以与上一个属性相同的方式应用此属性：

```csharp
[DataType(DataType.Date)]
[FutureDate(ErrorMessage="Please enter a date in the future")]
public DateTime Date { get; set; }
```

### 创建模型验证属性

到目前为止我们演示的验证属性应用于单个模型属性，这意味着它们只能引发属性级别的验证错误。我们也可以使用元数据来验证整个模型，如清单 18-13 所示。

**清单 18-13.** *模型验证属性*

```csharp
public class AppointmentValidatorAttribute : ValidationAttribute {
    public AppointmentValidatorAttribute() {
        ErrorMessage = "Joe cannot book appointments on Mondays";
    }

    public override bool IsValid(object value) {
        Appointment app = value as Appointment;
        if (app == null || string.IsNullOrEmpty(app.ClientName) || app.Date == null) {
            // 我们没有正确类型的模型进行验证，或者没有所需的 ClientName 和 Date 属性值
            return true;
        } else {
            return !(app.ClientName == "Joe" && app.Date.DayOfWeek == DayOfWeek.Monday);
        }
    }
}
```

![Image 189](img/index-612_1.png)

# 第 18 章 ■ 模型验证

模型绑定器传递给`IsValid`方法的`object`参数将是`Appointment`模型对象。我们必须将模型验证属性应用于模型类本身，如下所示：

```csharp
[AppointmentValidator]
public class Appointment {
    [Required]
    public string ClientName { get; set; }

    [DataType(DataType.Date)]
    [FutureDate(ErrorMessage="Please enter a date in the future")]
    public DateTime Date { get; set; }

    [MustBeTrue(ErrorMessage="You must accept the terms")]
    public bool TermsAccepted { get; set; }
}
```

如果任何属性级别的属性注册了验证错误，我们的模型验证器属性将不会被使用。这与我们将验证逻辑放在操作方法中的效果不完全相同。我们有可能延长用户纠正输入的过程。例如，如果用户为`ClientName`和`Date`属性提供了值，但没有勾选条款和条件复选框，那么`MustBeTrue`属性将报告验证错误；如图 18-9 左侧面板所示。

*图 18-9. 逐步揭示输入值的问题*

用户纠正问题并重新提交数据——结果却收到不同的错误消息，如图 18-9 右侧面板所示。从用户的角度来看，问题在于我们在第一个面板中没有标记名称和日期值的错误，从而隐含地接受了它们。这可能看起来是一个小问题，但值得仔细考虑任何会让用户感到沮丧的情况。

## 定义自验证模型

另一种验证技术是创建*自验证模型*，其中验证逻辑是模型类的一部分。我们通过实现`IValidatableObject`接口来表示自验证模型类，如清单 18-14 所示。

*清单 18-14. 自验证模型类*

```csharp
public class Appointment : IValidatableObject {
    public string ClientName { get; set; }

    [DataType(DataType.Date)]
    public DateTime Date { get; set; }

    public bool TermsAccepted { get; set; }

    public IEnumerable<ValidationResult> Validate(ValidationContext validationContext) {
        List<ValidationResult> errors = new List<ValidationResult>();

        if (string.IsNullOrEmpty(ClientName)) {
            errors.Add(new ValidationResult("Please enter your name"));
        }

        if (DateTime.Now > Date) {
            errors.Add(new ValidationResult("Please enter a date in the future"));
        }

        if (errors.Count == 0 && ClientName == "Joe"
            && Date.DayOfWeek == DayOfWeek.Monday) {
            errors.Add(new ValidationResult("Joe cannot book appointments on Mondays"));
        }

        if (!TermsAccepted) {
            errors.Add(new ValidationResult("You must accept the terms"));
        }

        return errors;
    }
}
```

`IValidatableObject`接口定义了一个方法`Validate`。此方法接受一个`ValidationContext`参数，尽管此类型不是 MVC 特有的，并且用处不大。`Validate`方法的结果是`ValidationResult`对象的枚举，每个对象代表一个验证错误。

如果我们的模型类实现了`IValidatableObject`接口，那么在模型绑定器为每个模型属性赋值后，将调用`Validate`方法。这种方法结合了将验证逻辑放在操作方法中的灵活性，以及每次模型绑定过程创建模型类型实例时都会应用验证的一致性。

有些程序员不喜欢将验证逻辑放在模型类中，但我们认为它很好地契合了 MVC 设计模式——当然，我们也喜欢它的灵活性和一致性。

## 创建自定义验证提供程序

另一种验证方法是创建自定义*验证提供程序*。我们通过从`ModelValidationProvider`类派生并重写`GetValidators`方法来实现。清单 18-15 显示了一个自定义验证提供程序，我们将其命名为`CustomValidationProvider`。

*清单 18-15. 自定义验证提供程序类*

```csharp
public class CustomValidationProvider : ModelValidatorProvider {
    public override IEnumerable<ModelValidator> GetValidators(ModelMetadata metadata, ControllerContext context) {
        if (metadata.ContainerType == typeof(Appointment)) {
            return new ModelValidator[] {
                new AppointmentPropertyValidator(metadata, context)
            };
        } else if (metadata.ModelType == typeof(Appointment)) {
            return new ModelValidator[] {
                new AppointmentValidator(metadata, context)
            };
        }
        return Enumerable.Empty<ModelValidator>();
    }
}
```

`GetValidation`方法为模型上的每个属性调用一次，然后为模型本身调用一次。该方法的结果是`ModelValidator`对象的枚举。我们返回的每个`ModelValidator`对象都将被要求验证属性或模型。

我们可以以任何方式响应`GetValidation`方法调用。如果我们不想为某个属性或模型提供验证，只需返回一个空枚举。为了演示验证提供程序功能，我们选择为`Appointment`类中的属性实现一个验证器，并为`Appointment`类本身实现一个验证器。

我们通过读取作为参数传递给方法的`ModelMetadata`对象中的属性值来确定我们需要为哪个对象提供验证器。表 18-4 描述了我们使用的三个参数。

*表 18-4. `ModelMetadata`类的有用属性*

| 属性 | 描述 |
|------|------|
| `ContainerType` | 当我们需要为模型属性提供验证器时，此属性会返回包含该属性的模型对象的类型。例如，如果我们需要为 `Appointment.ClientName` 属性提供验证器，`ContainerType` 将返回 `Appointment` 类的类型。 |
| `PropertyName` | 返回我们需要为其提供验证器的属性名称。例如，如果我们需要为 `Appointment.ClientName` 属性提供验证器，`PropertyName` 将返回 `ClientName`。 |
| `ModelType` | 如果我们需要为模型提供验证器，那么此属性将返回模型对象的类型。 |

> **提示** 我们展示以下示例仅用于说明自定义验证器提供程序如何接入框架。在常规验证场景中，您*不*应使用此技术，因为元数据属性或 `IValidatableObject` 就足够了，而且简单得多。自定义验证器提供程序仅用于高级场景，例如，从数据库动态加载验证规则或实现您自己的验证框架。

清单 18-16 展示了我们为属性派生的 `ModelBinder` 类。

*清单 18-16. 属性级模型验证器*

## 自定义验证

```csharp
public class AppointmentPropertyValidator : ModelValidator {

    public AppointmentPropertyValidator(ModelMetadata metadata, ControllerContext context)
        : base(metadata, context) {
    }

    public override IEnumerable<ModelValidationResult> Validate(object container) {
        Appointment appt = container as Appointment;
        if (appt != null) {
            switch (Metadata.PropertyName) {
                case "ClientName":
                    if (string.IsNullOrEmpty(appt.ClientName)) {
                        return new ModelValidationResult[] {
                            new ModelValidationResult {
                                MemberName = "ClientName",
                                Message = "请输入您的姓名"
                            }
                        };
                    }
                    break;
                case "Date":
                    if (appt.Date == null || DateTime.Now > appt.Date) {
                        return new ModelValidationResult[] {
                            new ModelValidationResult {
                                MemberName = "Date",
                                Message = "请输入一个未来的日期"
                            }
                        };
                    }
                    break;
                case "TermsAccepted":
                    if (!appt.TermsAccepted) {
                        return new ModelValidationResult[] {
                            new ModelValidationResult {
                                MemberName = "TermsAccepted",
                                Message = "您必须接受条款"
                            }
                        };
                    }
                    break;
            }
        }
        return Enumerable.Empty<ModelValidationResult>();
    }
}
```

作为构造函数参数传递的 `ModelMetadata` 对象告诉我们 `AppointmentPropertyValidator` 类的此实例负责验证哪个属性。当调用 `Validate` 方法时，我们根据 `Metadata.PropertyName` 值进行切换并执行相应的验证。

如果存在错误，我们返回一个包含单个 `ModelValidationResult` 的枚举。模型验证系统允许我们在需要时返回多个错误，但我们不需要这样做，因为我们对每个 `Appointment` 属性只执行一次检查。

验证整个模型的过程略有不同。列表 18-17 展示了验证器类。

*列表 18-17. 模型级自定义验证器*

```csharp
public class AppointmentValidator : ModelValidator {

    public AppointmentValidator(ModelMetadata metadata, ControllerContext context)
        : base(metadata, context) {
    }

    public override void Validate(Appointment container,
        IList<ModelValidationResult> errors) {
        Appointment appt = (Appointment)Metadata.Model;

        if (appt.ClientName == "Joe" && appt.Date.DayOfWeek == DayOfWeek.Monday) {
            errors.Add(new ModelValidationResult {
                MemberName = "",
                Message = "Joe 不能在星期一预约"
            });
        }
    }
}
```

当验证模型时，没有容器，因此 `container` 参数为 `null`。我们通过 `Metadata.Model` 属性获取模型，然后执行验证。要报告模型级验证错误，我们将 `ModelValidationResult` 对象的 `MemberName` 属性设置为空字符串 (`""`)。

> **提示** 仅当没有任何属性验证器报告验证错误时，MVC 框架才会调用我们的模型验证器。这是完全合理的，并假设如果存在属性级问题，我们就无法验证模型。

### 注册自定义验证提供程序

我们必须向 MVC 框架注册我们的自定义验证提供程序，我们在 `Global.asax` 的 `Application_Start` 方法中执行此操作。列表 18-18 展示了我们如何注册 `Appointment` 验证提供程序类。

*列表 18-18. 注册自定义验证提供程序*

```csharp
protected void Application_Start() {
    AreaRegistration.RegisterAllAreas();
    ModelValidatorProviders.Providers.Add(new CustomValidationProvider());
    RegisterGlobalFilters(GlobalFilters.Filters);
    RegisterRoutes(RouteTable.Routes);
}
```

我们使用 `ModelValidatorProviders.Providers.Add` 方法将我们类的一个实例添加到验证提供程序集合中。我们的提供程序将作为内置提供程序的补充，这意味着本章演示的其他技术也可以使用。如果我们想移除其他提供程序，可以在添加自定义提供程序之前使用 `Clear` 方法，如下所示：

```csharp
ModelValidatorProviders.Providers.Clear();
```

### 执行客户端验证

到目前为止，我们演示的验证技术都是*服务器端验证*的示例。这意味着用户将其数据提交到服务器，服务器验证数据并发回验证结果（要么是成功处理数据，要么是需要更正的错误列表）。

在 Web 应用程序中，用户通常期望立即获得验证反馈——无需向服务器提交任何内容。这被称为*客户端验证*，通常使用 JavaScript 实现。用户输入的数据在发送到服务器之前会被验证，从而为用户提供即时反馈和更正任何问题的机会。

MVC 框架支持*非侵入式客户端验证*。术语*非侵入式*意味着验证规则是通过添加到我们生成的 HTML 元素上的属性来表达的。这些属性由作为 MVC 框架一部分包含的 JavaScript 库解释，该库使用属性值来配置 jQuery Validation 库，而 jQuery Validation 库则执行实际的验证工作。

> **提示** MVC 3 版本引入了对 jQuery Validation 的支持，而早期版本则依赖于微软生产的 JavaScript 库。这些库评价不高，虽然它们仍然包含在 MVC 框架中，但没有理由再使用它们。

您会看到`非侵入式`这个词在 JavaScript 的上下文中被更广泛地使用。这是一个宽泛的术语，具有三个关键特征。第一个特征是执行验证的 JavaScript 与 HTML 元素分离，这意味着我们不必将客户端验证逻辑包含到视图中，并且我们生成的 HTML 更易于阅读。

第二个特征是使用`渐进增强`来执行验证。这意味着如果用户的浏览器不支持客户端验证所需的所有 JavaScript 功能，那么将使用更简单的技术执行验证。例如，如果用户禁用了 JavaScript，那么服务器端验证将无缝执行，而不会给用户带来其他不便（没有令人不快的错误消息或需要采取的特别步骤）。

第三个特征是一组最佳实践，用于减轻浏览器不一致和行为的影响。我们将在第 20 章研究核心 jQuery JavaScript 库时回到这个话题。

在以下部分中，我们将向您展示内置验证支持的工作原理，并演示如何扩展功能以提供自定义客户端验证。

### 提示

客户端验证专注于验证单个属性。实际上，使用 MVC 框架内置的支持很难设置模型级别的客户端验证。因此，大多数 MVC 3 应用程序使用客户端验证处理属性级别的问题，并依赖服务器端验证处理整个模型，使用本章前面部分介绍的技术之一。

### 启用和禁用客户端验证

客户端验证由`Web.config`文件中的两个设置控制，如清单 18-19 所示。

*清单 18-19. 控制客户端验证*

```xml
<configuration>
  <appSettings>
    <add key="ClientValidationEnabled" value="true"/>
    <add key="UnobtrusiveJavaScriptEnabled" value="true"/>
  </appSettings>
  ...
```

这两个设置都必须为`true`，客户端验证才能工作。当你首次创建 MVC 3 项目时，Visual Studio 会创建这些条目并将其默认设置为`true`。作为替代方案，我们可以在`Global.asax`中以编程方式控制这些设置，如清单 18-20 所示。

*清单 18-20. 以编程方式控制客户端验证*

```csharp
protected void Application_Start() {
    AreaRegistration.RegisterAllAreas();
    HtmlHelper.ClientValidationEnabled = true;
    HtmlHelper.UnobtrusiveJavaScriptEnabled = true;
    RegisterGlobalFilters(GlobalFilters.Filters);
    RegisterRoutes(RouteTable.Routes);
}
```

我们还可以为单个视图启用或禁用客户端验证。这会覆盖之前显示的配置选项。清单 18-21 展示了如何在 Razor 代码块中使用编程选项来禁用特定视图的验证。

*清单 18-21. 控制特定视图的客户端验证*

```html
@model MvcApp.Models.Appointment
@{
    ViewBag.Title = "Make A Booking";
    HtmlHelper.ClientValidationEnabled = false;
}
...
```

所有这些设置都必须为`true`，客户端验证才能工作，这意味着我们只需将其中一个设置为`false`即可禁用该功能。除了配置设置之外，我们还必须确保引用了三个特定的 JavaScript 库，如清单 18-22 所示。

*清单 18-22. 引用客户端验证所需的 JavaScript 库*

```html
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.Title</title>
    <link href="@Url.Content("~/Content/Site.css")" rel="stylesheet" type="text/css" />
    <script src="@Url.Content("~/Scripts/jquery-1.5.1.min.js")"
            type="text/javascript"></script>
    <script src="@Url.Content("~/Scripts/jquery.validate.min.js")"
            type="text/javascript"></script>
    <script src="@Url.Content("~/Scripts/jquery.validate.unobtrusive.min.js")"
            type="text/javascript"></script>
</head>
<body>
    @RenderBody()
</body>
</html>
```

我们可以将这些文件添加到每个想要使用客户端验证的视图中，但通常更简单的方法是从布局文件中引用这些文件，这正是我们在清单中所做的。

### 注意

jQuery 文件的引用顺序很重要。如果更改顺序，你会发现客户端验证无法执行。

`Scripts`文件夹包含每个 JavaScript 库的两个版本。名称以`min.js`结尾的版本是`最小化`版本，这意味着所有空白、注释和其他非必要内容都已被移除，以减小库文件的大小。最小化文件可以小得多，通常在生产环境中使用，以减少客户端下载的数据量。在开发过程中，通常使用未最小化的版本，以便在出现问题时可以调试（或阅读）JavaScript。

### 使用 CDN 提供 JavaScript 库

在清单 18-22 中，我们从应用程序的`~/Scripts`文件夹引用了 jQuery 库文件。另一种方法是从 Microsoft Ajax `内容分发网络`（CDN）加载这些文件。这是 Microsoft 提供的一项免费服务；有一组地理分布的服务器，它们会使用离每个用户最近的服务器来处理对 MVC JavaScript 库文件的请求。

使用 CDN 有几个好处。首先，用户浏览器加载应用程序的时间可以减少，因为 CDN 服务器比应用程序服务器更快且更接近用户。如果用户之前通过使用另一个需要相同文件（来自同一 CDN）的应用程序，已经在浏览器缓存中获得了所需的文件，那么这个好处会更加明显。

第二个好处是，它减少了我们为交付应用程序而必须提供的服务器容量和带宽。在 MVC 应用程序中，jQuery 文件通常是传输到浏览器的一些最大文件，让浏览器从 Microsoft 的服务器获取这些文件有助于降低运营成本。要利用 CDN，我们必须将`script`元素的`src`属性更改为引用以下 URL：

- `http://ajax.aspnetcdn.com/ajax/jQuery/jquery-1.5.1.min.js`
- `http://ajax.aspnetcdn.com/ajax/jquery.validate/1.7/jquery.validate.min.js`
- `http://ajax.aspnetcdn.com/ajax/mvc/3.0/jquery.validate.unobtrusive.min.js`

例如，引用核心 jQuery 库的`script`元素变为：

```html
<script src="http://ajax.aspnetcdn.com/ajax/jQuery/jquery-1.5.1.min.js"
        type="text/javascript"></script>
```

CDN 服务器托管每个 jQuery 库的多个版本，因此我们必须为每个文件选择正确的 URL。你可以在`www.asp.net/ajaxlibrary/cdn.ashx`查看所有可用文件（及其 URL）的完整列表。

CDN 服务对于面向 Internet 的应用程序很有用，但如果你的项目是针对内联网的，你会发现 CDN 没有太大帮助。通常让客户端从应用程序服务器获取 JavaScript 库会更快捷、更便宜。

### 使用客户端验证

一旦我们启用了客户端验证并确保在视图中引用了 jQuery 库，就可以开始执行客户端验证了。最简单的方法是应用我们之前用于服务器端验证的元数据属性，例如`Required`、`Range`和`StringLength`。清单 18-23 展示了应用了这些注解的`Appointment`模型类。

*清单 18-23. 应用于 Appointment 模型对象的验证属性*

```csharp
public class Appointment {
    [Required]
    [StringLength(10, MinimumLength=3)]
    public string ClientName { get; set; }

    [DataType(DataType.Date)]
    [Required(ErrorMessage="Please enter a date")]
    public DateTime Date { get; set; }

    public bool TermsAccepted { get; set; }
}
```

你可以在本章前面的“使用元数据指定验证规则”部分了解更多关于这些属性的信息。客户端验证在使用验证摘要和验证消息时显示验证错误的方式略有不同，因此我们更新了 `MakingBooking` 视图以同时使用两者，如清单 18-24 所示。

*清单 18-24. 向 HTML 表单添加每个输入元素的验证摘要*

```html
@model MvcApp.Models.Appointment
@{
    ViewBag.Title = "Make A Booking";
}
<h4>Book an Appointment</h4>
@using (Html.BeginForm()) {
    @Html.ValidationSummary()
    <p>Your name: @Html.EditorFor(m => m.ClientName)
    @Html.ValidationMessageFor(m => m.ClientName)</p>
    <p>Appointment Date: @Html.EditorFor(m => m.Date)
    @Html.ValidationMessageFor(m => m.Date)</p>

    <p>@Html.EditorFor(m => m.TermsAccepted) 我接受条款与条件
    @Html.ValidationMessageFor(m => m.TermsAccepted)</p>

    <input type="submit" value="进行预订" />
}
```

当我们在控制器中发起一个调用 `MakeBooking` 动作方法的请求时，我们会渲染 `MakeBooking.cshtml` 视图——这些都是标准操作。然而，当我们点击提交按钮时，我们添加到 `Appointment` 类中的验证规则会通过 JavaScript 在浏览器中应用，如图 18-10 所示。

![图 190](img/index-623_1.png)

*图 18-10. 客户端验证错误消息*

显示的验证错误看起来与服务器端验证产生的错误完全相同，但它们是在不向服务器发出请求的情况下生成的。如果你在单台开发机器上同时运行浏览器和服务器，可能很难察觉到速度差异，但通过互联网或繁忙的企业内部网，差异会非常巨大。还有另一个区别：客户端验证在用户提交表单时首次执行，但之后每次用户按键或更改 HTML 表单上的焦点时都会再次执行。我们在 `ClientName` 字段中输入了字母 J，这满足了我们在 `Appointment` 类中应用于相应属性的 `Required` 特性。然而，现在我们违反了应用的 `StringLength` 特性，如图 18-11 中输入字段旁边的验证消息所示。

![图 191](img/index-624_1.png)

*图 18-11. 客户端验证错误会自动更新。*

字段旁边的错误消息发生了变化。我们无需采取任何特殊步骤就能实现这一点；我们只是在输入字段中输入了一个字符。客户端验证再次执行，并显示了新的错误。

`提示` 请注意，我们使用 `Html.ValidationSummary` 辅助方法创建的验证摘要没有改变——它在我们再次点击“进行预订”按钮之前不会更新。这就是我们之前所说的，在使用客户端验证时，摘要的工作方式与逐字段消息不同。

我们继续输入，当输入到 Joe 中的 e 时，我们满足了应用于 `Appointment` 类中 `ClientName` 属性的两个验证规则。已提供了值，并且该值在 3 到 10 个字符之间。此时，输入字段旁边的错误消息消失，字段的高亮显示也被移除，如图 18-12 所示。

![图 192](img/index-625_1.png)

![图 193](img/index-625_2.png)

*图 18-12. 验证错误消息会自动清除。*

用户不仅在出现验证错误时能立即得到反馈，而且错误状态会随着用户的输入而更新。这很难通过一系列截图来表达，但这是一种更有说服力的表单数据验证方式。它不仅为用户提供了更好的体验，而且意味着需要发送到应用服务器供我们处理的 POST 请求更少。一旦我们为 `ClientName` 属性输入了一个满意的值，我们再次提交表单。只有此时，验证摘要才会更新，如图 18-13 所示。

*图 18-13. 提交表单会更新验证摘要*

更新频率较低使得验证摘要对用户的吸引力不如每个输入字段的消息，尤其是当一个字段关联了多个验证规则时。这并不意味着我们不应该使用摘要方法，但我们应该谨慎使用，考虑到它对用户体验的影响。

### 理解客户端验证的工作原理

使用 MVC 框架客户端验证功能的好处之一是，我们无需编写任何 JavaScript。相反，验证规则是通过 HTML 属性来表达的。以下是当客户端验证禁用时，`Html.EditorFor` 辅助方法为 `ClientName` 属性渲染的 HTML：

```html
<input class="text-box single-line" id="ClientName" name="ClientName"
       type="text" value="" />
```

当我们启用验证并渲染编辑器时，我们会看到这些新增内容：

```html
<input class="text-box single-line" data-val="true" data-val-length="字段 ClientName 必须是长度在 3 到 10 之间的字符串。" data-val-length-max="10" data-val-length-min="3" data-val-required="ClientName 字段是必填的。"
       id="ClientName" name="ClientName" type="text" value="" />
```

MVC 客户端验证支持不会生成任何 JavaScript 或 JSON 数据来指导验证过程；与 MVC 框架的许多其他部分一样，我们依赖于约定。

添加的第一个属性是 `data-val`。jQuery Validation 库通过查找此属性来识别需要验证的字段。

各个验证规则使用 `data-val-*<名称>*` 形式的属性来指定，其中名称是要应用的规则。例如，我们应用于模型类的 `Required` 特性在 HTML 中产生了一个 `data-val-required` 属性。与该属性关联的值是该规则对应的错误消息。某些规则需要额外的属性；你可以从长度规则中看到这一点，它有 `data-val-length-min` 和 `data-val-length-max` 属性，用于指定允许的最小和最大字符串长度。

所需和长度验证规则的解释由 jQuery Validation 库提供，MVC 客户端验证功能正是构建在该库之上的。

MVC 客户端验证的一个不错特性是，我们用于指定验证规则的相同属性在客户端*和*服务器端都会被应用。这意味着来自不支持 JavaScript 的浏览器的数据与支持 JavaScript 的浏览器受到相同的验证，无需我们付出额外的努力。

`MVC 客户端验证与 jQuery 验证`

MVC 客户端验证功能构建在 jQuery Validation 库之上，如果你愿意，可以直接使用 Validation 库而忽略 MVC 功能。Validation 库非常灵活且功能丰富；非常值得探索，哪怕只是为了了解如何自定义 MVC 功能以充分利用可用的验证选项。然而，使用 jQuery Validation 库确实需要你对 JavaScript 有一定了解。以下是所需脚本类型的一个简单示例：

```javascript
$(document).ready(function () {
  $('form').validate({
    errorLabelContainer: '#validtionSummary',
    wrapper: 'li',
    rules: {
      ClientName: {
        required: true,
      }
    },
    messages: {
      ClientName: "请输入您的姓名"
    }
  });
});
```

# MVC 客户端验证

MVC 客户端验证功能隐藏了 JavaScript，并且它们具有对客户端和服务器端验证都生效的优势。在 MVC 应用程序中可以使用任何一种方法，但如果你倾向于在单个视图中混合使用这两种方法，则需要小心，因为可能会产生一些不良的交互。有关如何使用 jQuery Validation 库的详细信息，请参阅 [`bassistance.de/jquery-plugins`](http://bassistance.de/jquery-plugins)。

## 自定义客户端验证

对客户端验证的内置支持很不错，但它仅限于本章前面表 18-3 中描述的六个特性。jQuery Validation 库支持一些更复杂的验证规则，幸运的是，MVC 的非侵入式验证库让我们只需稍加额外工作就能利用它们。

## 显式创建验证 HTML 属性

利用额外验证规则最直接的方式是在视图中手动生成所需属性，如清单 18-25 所示。

*清单 18-25. 手动生成验证 HTML 属性*

```csharp
@model MvcApp.Models.Appointment

@{
    ViewBag.Title = "Make A Booking";
}

<h4>Book an Appointment</h4>

@using (Html.BeginForm()) {
    @Html.ValidationSummary()
    <p>Your name:
        @Html.TextBoxFor(m => m.ClientName, new { data_val = "true",
            data_val_email = "Enter a valid email address",
            data_val_required = "Please enter your name"})
        @Html.ValidationMessageFor(m => m.ClientName)</p>
    <p>Appointment Date: @Html.EditorFor(m => m.Date)
        @Html.ValidationMessageFor(m => m.Date)</p>
    <p>@Html.EditorFor(m => m.TermsAccepted) I accept the terms & conditions
        @Html.ValidationMessageFor(m => m.TermsAccepted)</p>
    <input type="submit" value="Make Booking" />
}
```

如果我们还想提供额外属性，就不能使用模板化辅助器为属性生成编辑器，因此我们改用 `Html.TextBoxFor` 辅助器，并使用接受匿名类型来指定 HTML 属性的版本。

**提示** HTML 属性名称的各段之间用连字符（`-`）分隔，但这对 C# 变量名来说是非法字符。为解决此问题，我们使用下划线（`_`）指定属性名称，生成 HTML 时会自动转换为连字符。

渲染视图时，我们为 `ClientName` 属性生成以下 HTML：

```html
<input data-val="true" data-val-email="Enter a valid email address"
       data-val-required="Please enter your name" id="ClientName"
       name="ClientName" type="text" value="" />
```

必填规则与使用 `Required` 属性生成的规则相同。电子邮件规则确保如果字段中输入了值，其格式必须是有效的电子邮件地址。表 18-5 描述了我们可以使用的验证规则集。

*表 18-5. 实用的 jQuery 验证规则*

| 验证规则 | 验证属性 | 描述 |
| :--- | :--- | :--- |
| Required | `Required` | 要求输入值；这是 `Required` 验证属性使用的规则。 |
| Length | `StringLength` | 值必须具有最小和/或最大字符数。最小长度由 `data-val-length-min` 属性指定，最大长度由 `data-val-length-max` 属性指定。如果我们只想限制值长度的某一方面，可以只提供 `-min` 或 `-max` 属性。 |
| Range | `Range` | 值必须在 `data-val-required-min` 和 `data-val-required-max` 属性指定的范围内。我们可以只提供其中一个属性来仅验证值的下限或上限。 |
| Regex | `RegularExpression` | 值必须匹配 `data-val-regexp-pattern` 属性指定的正则表达式。 |
| Equalto | `Compare` | 值必须与 `data-val-equalto-other` 属性指定的输入元素的值相同。 |
| Email | - | 值必须是有效的电子邮件地址。 |
| Url | - | 值必须是有效的 URL。 |
| Date | - | 值必须是有效的日期。 |
| Number | - | 值必须是数字（可包含小数位）。 |
| Digits | - | 值必须全部是数字。 |
| Creditcard | - | 值必须是有效的信用卡号。 |

没有对应 C# 属性的验证规则会检查值的*格式*，但无法确保该值真正有效。例如，`creditcard` 验证规则检查值是否符合信用卡号的正确格式，以及是否符合 *Luhn* 编码方案（有效信用卡遵循的校验和）；当然，这并不能保证用户提供的值代表由合法金融机构发行的有效信用卡。

同样，`email` 和 `url` 规则确保电子邮件地址或 URL 的格式有效，但不会检查电子邮件账户或网页是否可访问。如果需要执行更严格的验证，一个很好的支持功能是*远程验证*，本章稍后会介绍。

## 创建支持客户端验证的模型属性

向视图元素添加 HTML 属性简单直接，但这意味着验证仅在客户端进行。我们可以通过在操作方法或模型绑定器中执行相同的验证来解决此问题，但更简洁的方法是创建自定义验证属性，其工作方式与内置属性相同，并触发客户端和服务器端验证。清单 18-26 显示了一个对电子邮件地址执行服务器端验证的验证属性。

*清单 18-26. 对电子邮件地址执行服务器端验证的属性*

```csharp
public class EmailAddressAttribute : ValidationAttribute {
    private static readonly Regex emailRegex = new Regex(".+@.+\\..+");

    public EmailAddressAttribute() {
        ErrorMessage = "Enter a valid email address";
    }

    public override bool IsValid(object value) {
        return !string.IsNullOrEmpty((string)value) &&
               emailRegex.IsMatch((string)value);
    }
}
```

这与本章前面展示的创建服务器端验证属性的方法相同；我们从 `ValidationAttribute` 派生一个类，并重写 `IsValid` 方法来实现验证逻辑。

**注意** 我们使用了一个非常简单的正则表达式来验证电子邮件地址，只是为了保持示例简单。你可以在网上轻松找到更全面的模式。

要启用客户端验证，我们必须实现 `IClientValidatable` 接口，如清单 18-27 所示。

*清单 18-27. IClientValidatable 接口*

```csharp
public interface IClientValidatable {
    IEnumerable<ModelClientValidationRule> GetClientValidationRules(ModelMetadata metadata, ControllerContext context);
}
```

该接口定义了一个方法 `GetClientValidationRules`，该方法返回 `ModelClientValidationRule` 对象的枚举。每个 `ModelClientValidationRule` 对象描述我们要应用的客户端验证规则、违反规则时显示的错误消息以及规则运行所需的任何参数。清单 18-28 展示了如何为清单 18-26 中的 `EmailAddressAttribute` 类添加客户端支持。

*清单 18-28. 为 EmailAddressAttribute 类添加客户端支持*

```
public class EmailAddressAttribute : ValidationAttribute, IClientValidatable {
    private static readonly Regex emailRegex = new Regex(".+@.+\\..+");

    public EmailAddressAttribute() {
        ErrorMessage = "Enter a valid email address";
    }

    public override bool IsValid(object value) {
        return !string.IsNullOrEmpty((string)value) &&
               emailRegex.IsMatch((string)value);
    }

    public IEnumerable<ModelClientValidationRule> GetClientValidationRules(
        ModelMetadata metadata, ControllerContext context) {
        return new List<ModelClientValidationRule> {
            new ModelClientValidationRule {
                ValidationType = "email",
                ErrorMessage = this.ErrorMessage
            },
            new ModelClientValidationRule {
                ValidationType = "required",
                ErrorMessage = this.ErrorMessage
            }
        };
    }
}
```

我们可以根据需要返回任意数量的`ModelClientValidationRule`对象，以完整捕获强制执行验证规则所需的客户端规则集。在示例中，我们指定应使用`email`和`required`规则（通过设置`ModelClientValidationRule`类的`ValidationType`属性实现），并且两个规则都应使用属性中的错误消息（通过设置`ErrorMessage`属性实现）。我们像使用其他验证属性一样将属性应用于模型类：

```
public class Appointment {
    [EmailAddress]
    public string ClientName { get; set; }
    ...
```