# 排版后的内容

`public ViewResult Index() {`
`int hour = DateTime.Now.Hour;`
`ViewData["greeting"] = hour < 12 ? "Good morning" : "Good afternoon";`
`return View();`
`}`

`[HttpGet]`
`public ViewResult RsvpForm() {`
`return View();`
`}`

`[HttpPost]`
`public ViewResult RsvpForm(GuestResponse guestResponse) {`
`// TODO: 将 guestResponse 通过电子邮件发送给活动组织者`
`return View("Thanks", guestResponse);`
`}`

我们已为现有的 `RsvpForm` 操作方法添加了 `HttpGet` 特性。这告诉 MVC 该方法仅应用于 `GET` 请求。随后，我们添加了 `RsvpForm` 的重载版本，该版本接受一个 `GuestResponse` 参数并应用了 `HttpPost` 特性。该特性告诉 MVC 新方法将处理 `POST` 请求。请注意，我们已导入 `PartyInvites.Models` 命名空间。这样我们就能引用 `GuestResponse` 模型类型，而无需限定类名。

### 使用模型绑定

`RsvpForm` 操作方法的第一个重载渲染了与之前相同的视图。它生成了图 3-15 所示的表单。第二个重载因参数而更有趣，但考虑到该操作方法将在响应 HTTP `POST` 请求时被调用，且 `GuestResponse` 类型是一个 C# 类，这两者是如何关联的呢？

答案是*模型绑定*，这是 MVC 一个极其有用的功能，它解析传入的数据，并使用键/值对来填充领域模型类型的属性。这个过程与使用 HTML 辅助方法相反；也就是说，在创建要发送给客户端的表单数据时，我们生成了 HTML `input` 元素，其中 `id` 和 `name` 属性的值源自模型类属性名称。相比之下，使用模型绑定时，`input` 元素的名称用于设置模型类实例中属性的值，然后该实例被传递给我们的支持 `POST` 的操作方法。

模型绑定是一个强大且可自定义的功能，它消除了处理 HTTP 请求的繁琐和辛劳，让我们能够使用 C# 对象，而不是处理 `Request.Form[]` 和 `Request.QueryString[]` 值。作为参数传递给操作方法的 `GuestResponse` 对象会自动填充表单字段中的数据。我们将在第 17 章深入探讨模型绑定的细节，包括如何自定义它。

### 渲染其他视图

`RsvpForm` 操作方法的第二个重载还演示了如何告诉 MVC 在响应请求时渲染特定视图。以下是相关语句：

`return View("Thanks", guestResponse);`

对 `View` 方法的调用告诉 MVC 查找并渲染一个名为 `Thanks` 的视图，并将我们的 `GuestResponse` 对象传递给该视图。要创建我们指定的视图，请在 `HomeController` 的某个方法内右键单击，然后从弹出菜单中选择 `添加视图`。将视图名称设置为 `Thanks`，如图 3-16 所示。

*图 3-16. 添加 Thanks 视图*

我们将创建另一个强类型视图，因此在 `添加视图` 对话框中勾选该复选框。我们为视图选择的数据类必须与使用 `View` 方法传递给视图的类相对应，因此从下拉列表中选择 `GuestResponse`。确保未勾选 `选择母版页` 选项，`视图引擎` 设置为 `Razor`，并且视图内容设置为 `空`。点击 `添加` 创建新视图。由于该视图与 `Home` 控制器关联，MVC 将视图创建为 `~/Views/Home/Thanks.cshtml`。编辑新视图，使其与清单 3-12 一致。

*清单 3-12. Thanks 视图*

```
@model PartyInvites.Models.GuestResponse

@{
    Layout = null;
}

<!DOCTYPE html>

<html>
```

### HTML 结构

```html
<head>
<title>Thanks</title>
</head>

<body>
<div>
<h1>Thank you, @Model.Name!</h1>

@if (Model.WillAttend == true) {
@:It's great that you're coming. The drinks are already in the fridge!
} else {
@:Sorry to hear that you can't make it, but thanks for letting us know.
}

</div>
</body>
</html>
```

### 视图说明

`Thanks` 视图使用 Razor 根据传递给 `RsvpForm` 操作方法中 `View` 方法的 `GuestResponse` 属性值来显示内容。Razor 的 `@model` 运算符指定了视图强类型化的领域模型类型。要访问领域对象中属性的值，我们使用 `Model.PropertyName`。例如，要获取 `Name` 属性的值，我们调用 `Model.Name`。如果 Razor 语法看起来难以理解，不必担心——我们将在第 5 章解释 Razor。

现在我们已经创建了 `Thanks` 视图，有了一个可运行的示例。在 Visual Studio 中启动应用程序，点击 `RSVP Now` 链接，向表单添加一些数据，然后点击 `Submit RSVP` 按钮。你将看到如图 3-17 所示的结果（如果你的名字不是 Joe 并且你表示无法参加，结果可能会有所不同）。

*图 3-17. 渲染后的 Thanks 视图*

### 添加验证

现在我们可以为应用程序添加验证了。如果不这样做，用户可能会输入无意义的数据，甚至提交空表单。

在 MVC 应用程序中，验证通常应用于领域模型，而不是用户界面。这意味着我们在一个地方定义验证标准，并且它在任何使用模型类的地方都生效。ASP.NET MVC 支持使用 `System.ComponentModel.DataAnnotations` 命名空间中的属性定义的声明性验证规则。清单 3-13 展示了如何将这些属性应用于 `GuestResponse` 模型类。

`第 3 章 ■ 你的第一个 MVC 应用程序`

*清单 3-13. 对 GuestResponse 模型类应用验证*

```csharp
using System.ComponentModel.DataAnnotations;

namespace PartyInvites.Models {

    public class GuestResponse {

        [Required(ErrorMessage="Please enter your name")]
        public string Name { get; set; }

        [Required(ErrorMessage="Please enter your email address")]
        [RegularExpression(".+\\@.+\\..+",
            ErrorMessage="Please enter a valid email address")]
        public string Email { get; set; }

        [Required(ErrorMessage="Please enter your phone number")]
        public string Phone { get; set; }

        [Required(ErrorMessage="Please specify whether you'll attend")]
        public bool? WillAttend { get; set; }
    }
}
```

验证规则以粗体显示。MVC 检测验证属性并在模型绑定过程中使用它们来验证数据。请注意，我们已导入包含验证的命名空间，因此无需限定名称即可引用它们。

**提示** 如前所述，我们对 `WillAttend` 属性使用了可空的 `bool` 类型。这样做是为了能够应用 `Required` 验证属性。如果我们使用常规的 `bool` 类型，通过模型绑定接收到的值只能是 `true` 或 `false`，并且我们无法判断用户是否选择了值。可空的 `bool` 类型有三个可能的值：`true`、`false` 和 `null`。如果用户没有选择值，将使用 `null` 值，这会导致 `Required` 属性报告验证错误。

# 第3章 你的第一个 MVC 应用程序

我们可以使用控制器类中的 `ModelState.IsValid` 属性来检查是否存在验证问题。清单 3-14 展示了如何在启用 `POST` 的 `RsvpForm` 操作方法中执行此操作。

## 清单 3-14. 检查表单验证错误

```csharp
[HttpPost]
public ViewResult RsvpForm(GuestResponse guestResponse) {
    if (ModelState.IsValid) {
        // TODO: Email guestResponse to the part organizer
        return View("Thanks", guestResponse);
    } else {
        // there is a validation error - redisplay the form
        return View();
    }
}
```

如果没有验证错误，我们像之前一样告诉 MVC 渲染 `Thanks` 视图。如果有验证错误，我们通过调用不带任何参数的 `View` 方法重新渲染 `RsvpForm` 视图。

我们需要向用户显示验证错误，可以通过在 `RsvpForm` 视图中使用 `Html.ValidationSummary` 辅助方法来实现，如清单 3-15 所示。

## 清单 3-15. 使用 `Html.ValidationSummary` 辅助方法

```html
...
<body>
@using (Html.BeginForm()) {
@Html.ValidationSummary()
<p>Your name: @Html.TextBoxFor(x => x.Name) </p>
<p>Your email: @Html.TextBoxFor(x => x.Email)</p>
...
```

如果没有错误，`Html.ValidationSummary` 方法会在表单中创建一个隐藏的列表项作为占位符。MVC 会使该占位符可见，并添加由验证属性定义的错误消息。你可以在图 3-18 中看到效果。

![Image 28](img/index-59_1.png)

*图 3-18. 验证摘要*

在应用于 `GuestResponse` 类的所有验证约束都满足之前，用户不会看到 `Thanks` 视图。请注意，我们在表单中输入的数据被保留下来，并在渲染带有验证摘要的视图时再次显示。这是我们从模型绑定中获得的好处。

> **注意** 如果你使用过 ASP.NET Web Forms，你会知道 Web Forms 有一个“服务器控件”的概念，它通过将值序列化为一个名为 `__VIEWSTATE` 的隐藏表单字段来保留状态。ASP.NET MVC 模型绑定与 Web Forms 的服务器控件、回发或视图状态概念无关。ASP.NET MVC 不会在你的渲染 HTML 页面中注入隐藏的 `__VIEWSTATE` 字段。

### 高亮无效字段

创建文本框、下拉列表和其他元素的 HTML 辅助方法有一个非常方便的特性，可以与模型绑定结合使用。保留用户在表单中输入的数据的相同机制，也可以用于高亮显示未通过验证检查的单个字段。

当模型类属性验证失败时，HTML 辅助方法会生成略有不同的 HTML。例如，以下是在没有验证错误时调用 `Html.TextBoxFor(x => x.Name)` 生成的 HTML：

```html
<input data-val="true" data-val-required="Please enter your name" id="Name" name="Name"
type="text" value="" />
```

以下是当用户未提供值时（这是一个验证错误，因为我们在 `GuestResponse` 模型类的 `Name` 属性上应用了 `Required` 属性）相同调用生成的 HTML：

```html
<input class="input-validation-error" data-val="true" data-val-required="Please enter your
name" id="Name" name="Name" type="text" value="" />
```

我们用粗体标出了差异。这个辅助方法添加了一个名为 `input-validation-error` 的 CSS 类。不同的辅助方法应用不同的 CSS 类，但它们都可以在 Visual Studio 添加到所有 MVC 项目的 `~/Content/Site.css` 样式表中找到。要使用此样式表，我们在 `RsvpForm` 视图的 `head` 部分添加一个新引用，如下所示：

```html
<link rel="Stylesheet" href="@Href("~/Content/Site.css")" type="text/css"/>
```

> **提示** 如果你使用过 ASPX 视图引擎，你可能习惯于直接使用波浪号（`~`）指定路径（例如：`href="~/Content/Site.css"`），并依赖视图引擎将其转换为浏览器可以跟随的 URL（例如 `../Content/Site.css`）。Razor 视图引擎采用了不同的方法。它需要 `Href` 运算符来转换 URL（例如：`href="@Href("~/Content/Site.css")"`）。你可以在第 5 章中找到关于 Razor 的更多细节。

现在，当用户提交导致验证错误的数据时，他将看到更有用的错误原因指示，如图 3-19 所示。

![Image 29](img/index-61_1.png)

*图 3-19. 自动高亮显示的验证错误*

### 完成示例

我们示例应用程序的最后一个要求是将完成的 RSVP 通过电子邮件发送给我们的朋友，即派对组织者。我们可以通过添加一个操作方法，使用 .NET Framework 中的电子邮件类来创建和发送电子邮件消息来实现这一点。相反，我们将使用 `WebMail` 辅助方法。这不是 MVC 框架的一部分，但它确实让我们能够在不陷入设置其他发送电子邮件形式的细节的情况下完成这个示例。

> **注意** 我们使用 `WebMail` 辅助方法是因为它让我们以最小的努力演示发送电子邮件消息。然而，通常我们更倾向于将此功能放在操作方法中。我们将在第 4 章描述 MVC 架构模式时解释原因。

我们希望电子邮件消息在渲染 `Thanks` 视图时发送。清单 3-16 显示了我们需要的更改。

## 清单 3-16. 使用 `WebMail` 辅助方法

```html
@model PartyInvites.Models.GuestResponse

@{
Layout = null;
}

<!DOCTYPE html>
<html>
<head>
<title>Thanks</title>
</head>
<body>
@{
try {
WebMail.SmtpServer = "smtp.example.com";
WebMail.SmtpPort = 587;
WebMail.EnableSsl = true;
WebMail.UserName = "mySmtpUsername";
WebMail.Password = "mySmtpPassword";
WebMail.From = "rsvps@example.com";
WebMail.Send("party-host@example.com", "RSVP Notification",
Model.Name + " is " + ((Model.WillAttend ?? false) ? "" : "not")
+ "attending");
} catch (Exception) {
@:<b>Sorry - we couldn't send the email to confirm your RSVP.</b>
}
}
<div>
<h1>Thank you, @Model.Name!</h1>
@if (Model.WillAttend == true) {
@:It's great that you're coming. The drinks are already in the fridge!
} else {
@:Sorry to hear that you can't make it, but thanks for letting us know.
}
</div>
</body>
</html>
```

我们添加了一个 Razor 代码块，使用 `WebMail` 辅助方法来配置电子邮件服务器的详细信息，包括服务器名称、服务器是否需要 SSL 连接以及账户详细信息。

一旦我们配置了所有详细信息，我们使用 `WebMail.Send` 方法发送电子邮件。

我们将所有电子邮件代码包含在一个 `try...catch` 块中，以便在电子邮件未发送时提醒用户。我们通过向 `Thanks` 视图的输出添加一个文本块来实现这一点。更好的方法是在无法发送电子邮件消息时显示一个单独的错误视图，但我们希望在我们的第一个 MVC 应用程序中保持简单。

### 总结

在本章中，我们创建了一个新的 MVC 项目，并用它构建了一个简单的 MVC 数据输入应用程序，让你初步了解了 MVC 框架的架构和方法。我们跳过了一些关键特性（包括 Razor 语法、路由和自动化测试），但我们将在后续章节中深入探讨这些主题。

在下一章中，我们将探讨 MVC 架构、设计模式以及我们将在本书中使用的技术。

# 第 4 章

## MVC 模式

在第 7 章中，我们将开始构建一个更复杂的 `ASP.NET MVC` 示例。在我们深入探讨 `ASP.NET MVC` 框架的细节之前，我们希望确保你熟悉 MVC 设计模式及其背后的思想。在本章中，我们将描述以下内容：

- MVC 架构模式

- 领域模型和仓库

- 使用依赖注入创建松散耦合的系统

- 自动化测试的基础知识