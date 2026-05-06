# 模型验证

在上一章中，我们展示了 MVC 框架如何通过模型绑定过程从 HTTP 请求创建模型对象。在那章中，我们始终基于用户提供的数据是有效的这一前提进行讨论。但现实情况是，用户经常会输入我们无法处理的数据，这就引出了本章的主题——`模型验证`。

`模型验证`是确保我们接收的数据适合绑定到模型的过程，当数据不合适时，则向用户提供有助于他们纠正问题的有用信息。

该过程的第一部分——检查我们接收的数据——是维护领域模型完整性的方式之一。通过拒绝在领域上下文中无意义的数据，我们可以防止应用程序中出现异常和不需要的状态。第二部分——帮助用户纠正问题——同样重要。如果我们不向用户提供他们所需的、以我们期望的方式与应用程序交互的信息和工具，他们就会感到沮丧和困惑。在面向公众的应用程序中，这意味着用户会直接停止使用该应用。在企业级应用程序中，这意味着我们将阻碍用户的工作流程。这两种结果都是不可取的。

幸运的是，MVC 框架为模型验证提供了广泛的支持。我们将向您展示如何使用基本功能，然后演示一些高级技术来微调验证过程。

### 创建项目

在开始之前，我们需要创建一个简单的 MVC 应用程序，以便应用不同的模型验证技术。为此，我们创建了一个名为 `Appointment` 的视图模型，如清单 18-1 所示。

*清单 18-1. 视图模型类*

```
using System;
using System.ComponentModel.DataAnnotations;

namespace MvcApp.Models {
    public class Appointment {
        public string ClientName { get; set; }
        [DataType(DataType.Date)]
        public DateTime Date { get; set; }
        public bool TermsAccepted { get; set; }
    }
}
```

清单 18-2 显示了为 `Appointment` 类呈现编辑器的视图，名为 `MakeBooking.cshtml`。

*清单 18-2. 编辑器视图*

```
@model MvcApp.Models.Appointment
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

清单 18-3 包含一个控制器类 `AppointmentController`，其中包含对 `Appointment` 对象进行操作的动作方法。

*清单 18-3. AppointmentController 类*

```
public class AppointmentController : Controller {
    private IAppointmentRepository repository;

    public AppointmentController(IAppointmentRepository repo) {
        repository = repo;
    }

    public ViewResult MakeBooking() {
        return View(new Appointment { Date = DateTime.Now });
    }

    [HttpPost]
    public ViewResult MakeBooking(Appointment appt) {
        repository.SaveAppointment(appt);
        return View("Completed", appt);
    }
}
```

该控制器遵循一个熟悉的模式。`MakeBooking` 动作方法呈现 `MakeBooking.cshtml` 视图。该视图包含一个表单，该表单会回发到接受 `Appointment` 参数的 `MakeBooking` 版本。模型绑定器根据请求中的 HTML 表单元素创建一个 `Appointment` 对象，并将其传递给动作方法，该方法将新创建的对象存储到通过依赖注入提供的存储库中。（我们只创建了一个虚拟存储库——预约数据会被静默丢弃，因为我们希望在本章中专注于验证）。在预约被传递给存储库后，控制器会呈现 `Completed.cshtml` 视图，向用户提供反馈。图 18-1 显示了视图的序列。



