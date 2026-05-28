# 显示验证消息

## 验证摘要标签助手

标签助手应用于 `input` 元素的 CSS 类表明表单字段存在问题，但并未告知用户具体问题是什么。要向用户提供更多信息，需要使用另一个标签助手，它会在视图中添加问题摘要，如清单 27-12 所示。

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

Listing 27-12.
Displaying a Validation Summary in the MakeBooking.cshtml File
```

`ValidationSummaryTagHelper` 类会检测 `div` 元素上的 `asp-validation-summary` 属性，并通过添加描述操作方法检测到的任何验证错误的消息来做出响应。`asp-validation-summary` 属性的值是 `ValidationSummary` 枚举中的一个值，该枚举定义了表 27-5 中所示的值，我稍后将进行演示。

## ValidationSummary 枚举值

**表 27-5.** `ValidationSummary` 值

| 名称 | 描述 |
| --- | --- |
| `All` | 此值用于显示所有已记录的验证错误。 |
| `ModelOnly` | 此值用于仅显示整个模型的验证错误，排除为各个属性记录的验证错误，如“显示模型级消息”部分所述。 |
| `None` | 此值用于禁用标签助手，使其不转换 HTML 元素。 |

## 验证摘要的显示

如果你运行应用程序并在不做任何更改的情况下提交表单，你将看到标签助手生成的摘要。此示例的文本颜色由 `text-danger` Bootstrap 类定义，确保文本颜色与用于突出显示文本字段的颜色相匹配，如图 27-3 所示。

![A338050_6_En_27_Fig3_HTML.jpg](img/A338050_6_En_27_Fig3_HTML.jpg)

**图 27-3.** 向用户显示验证摘要

如果你查看浏览器接收到的 HTML，你会看到验证消息已作为列表发送，如下所示：

```
Please enter your name
Please enter a date in the future
You must accept the terms
```