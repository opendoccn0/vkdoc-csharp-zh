# 客户端验证原理

当`ClientName`属性的编辑器被渲染时，视图引擎会检查我们使用的元数据，找到我们的`IClientValidatable`实现，并生成我们在上一节中展示的 HTML 属性。当数据值被提交时，我们的`IsValid`方法用于再次检查数据。我们的属性用于客户端和服务器端验证，这比显式生成 HTML 更简洁、更安全、更一致。

## 创建自定义客户端验证规则

表 18-5 中展示的内置客户端验证规则很有用，但并不完全全面。

幸运的是，如果我们愿意编写一些 JavaScript，我们可以创建自己的规则。

我们仅限于为底层 `jQuery` 验证规则添加 MVC 客户端验证支持。本质上，这意味着我们可以以有用的方式调整现有规则，但如果想要创建更复杂的内容，则必须放弃 MVC 客户端验证支持，直接使用 `jQuery`。尽管如此，即使我们受到限制，我们仍然可以创建一些有用的支持。

例如，客户端验证功能不能正确处理复选框，就像我们之前看到的服务器端验证属性一样。我们可以创建一个新的客户端验证规则，将底层的 `jQuery` `required` 规则应用于复选框，如清单 18-29 所示。

*清单 18-29. 创建 MVC 客户端验证功能与 jQuery 之间的自定义映射*

```html
<!DOCTYPE html>

<html>

<head>

<title>@ViewBag.Title</title>

<link href="@Url.Content("~/Content/Site.css")" rel="stylesheet" type="text/css" />

<script src="http://ajax.aspnetcdn.com/ajax/jQuery/jquery-1.5.1.min.js" type="text/javascript"></script>

<script src="http://ajax.aspnetcdn.com/ajax/jquery.validate/1.7/jquery.validate.min.js" type="text/javascript"></script>

<script src="http://ajax.aspnetcdn.com/ajax/mvc/3.0/jquery.validate.unobtrusive.js" type="text/javascript"></script>

<script type="text/javascript">

jQuery.validator.unobtrusive.adapters.add("checkboxtrue", function (options) {

if (options.element.tagName.toUpperCase() == "INPUT" &&

options.element.type.toUpperCase() == "CHECKBOX") {

options.rules["required"] = true;

if (options.message) {

options.messages["required"] = options.message;

}

}

});

</script>

</head>

<body>

@RenderBody()

</body>

</html>
```

我们创建了一个名为`checkboxtrue`的新规则，通过将 `jQuery Validation` 的`required`规则应用于复选框元素，确保复选框被选中。我们将此脚本包含在项目的布局文件（`_Layout.cshtml`）中，以便在所有视图中可用。

> **注意**：添加新的验证规则是一个高级主题，需要扎实理解 `jQuery Validation` 库和 MVC 框架的客户端验证支持。我们不打算解释清单 18-29 中的脚本是如何工作的，但如果你想添加新的验证规则，一个好的起点是阅读`jquery.validate.unobtrusive.js`文件中的源代码。

创建了客户端验证规则后，我们可以创建一个引用它的属性。在本章前面，我们展示了如何创建一个确保复选框被选中的服务器端验证属性。在清单 18-30 中，我们扩展了属性类，使用清单 18-29 中的`checkboxtrue`规则添加客户端支持。

*清单 18-30. 为`MustBeTrueAttribute`类添加客户端验证支持*

```csharp
public class MustBeTrueAttribute : ValidationAttribute, IClientValidatable {

    public override bool IsValid(object value) {
        return value is bool && (bool)value;
    }

    public IEnumerable<ModelClientValidationRule> GetClientValidationRules(
        ModelMetadata metadata, ControllerContext context) {
        return new ModelClientValidationRule[] {
            new ModelClientValidationRule {
                ValidationType = "checkboxtrue",
                ErrorMessage = this.ErrorMessage
            }
        };
    }
}
```

然后，我们可以将`MustBeTrue`属性应用于模型类中的`bool`属性，以确保用户在将数据提交到服务器之前勾选复选框。

## 执行远程验证

本章我们将介绍的最后一个验证功能是*远程验证*。这是一种客户端验证技术，它调用服务器上的操作方法执行验证。

远程验证的一个常见示例是检查用户名在需要唯一名称的应用程序中是否可用；用户提交数据，然后执行客户端验证。作为此过程的一部分，会向服务器发送一个 Ajax 请求，以验证所请求的用户名。如果用户名已被占用，则会显示验证错误，以便用户输入其他值。

这看起来可能像常规的服务器端验证，但这种方法有一些好处。

首先，只有某些属性会被远程验证；客户端验证的好处仍然适用于用户输入的所有其他数据值。其次，请求相对轻量，专注于验证，而不是处理整个模型对象。这意味着我们可以最小化请求产生的性能影响。

第三个区别是远程验证在后台执行。用户无需单击提交按钮，然后等待新视图被渲染并返回。这提供了更响应的用户体验，尤其是在浏览器和服务器之间存在慢速网络时。

也就是说，远程验证是一种折衷方案；它允许我们在客户端和服务器端验证之间取得平衡，但它确实需要向应用程序服务器发送请求，并且验证速度不如常规客户端验证快。

> **提示**：我们将在第 19 章解释 MVC 框架对 Ajax 和 JSON 的支持。

使用远程验证的第一步是创建一个可以验证我们模型属性的操作方法。我们将验证`Appointment`模型的`Date`属性，以确保请求的预约是在未来（这是我们在本章开始时使用的原始验证规则之一）。清单 18-30 展示了我们添加到`AppointmentController`类中的`ValidateDate`方法。

*清单 18-30. 向控制器添加验证方法*

```csharp
public class AppointmentController : Controller {

    private IAppointmentRepository repository;

    public AppointmentController(IAppointmentRepository repo) {
        repository = repo;
    }

    public ViewResult MakeBooking() {
        return View(new Appointment { Date = DateTime.Now });
    }

    public JsonResult ValidateDate(string Date) {
        DateTime parsedDate;
        if (!DateTime.TryParse(Date, out parsedDate)) {
            return Json("Please enter a valid date (mm/dd/yyyy)",
                JsonRequestBehavior.AllowGet);
        } else if (DateTime.Now > parsedDate) {
            return Json("Please enter a date in the future", JsonRequestBehavior.AllowGet);
        } else {
            return Json(true, JsonRequestBehavior.AllowGet);
        }
    }

    [HttpPost]
    public ViewResult MakeBooking(Appointment appt) {
        if (ModelState.IsValid) {
            repository.SaveAppointment(appt);
            return View("Completed", appt);
        } else {
            return View();
        }
    }
}
```

支持远程验证的操作方法必须返回`JsonResult`类型，并且方法参数必须与正在验证的字段名称匹配；在我们的例子中，这是`Date`。我们确保可以从用户提交的值中解析出`DateTime`对象，如果可以，则检查日期是否在未来。