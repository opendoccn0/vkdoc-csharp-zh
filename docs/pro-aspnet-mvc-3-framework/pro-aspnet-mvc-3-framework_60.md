# 安全性与漏洞

攻击者因此能够在我们的应用程序的安全上下文中执行脚本。在这个例子中，攻击者只是添加了一个烦人的对话框，当鼠标移动时就会弹出，但同样的方法也可以用来危害我们的用户账户。

> **注意** 在这个简单的例子中，攻击代码以 URL 中查询字符串参数的形式出现。但表单参数（即 POST 参数）也并不更安全；攻击者可以设置一个包含表单的网页，该表单将攻击代码作为 POST 请求发送到你的网站，然后诱使受害者访问该页面。

问题出现的原因是，浏览器认为注入到页面中的脚本是我们发送的网页的合法部分。它会允许该脚本访问与我们的应用程序相关的 cookie、缓存对象和 HTML 内容。攻击者可以轻易窃取这些数据，并用它来访问我们的应用程序，或者巧妙地将用户重定向到一个虚假网站，以诱骗他们泄露信息（密码、信用卡详细信息等）。

### Razor HTML 编码

幸运的是，上述攻击默认情况下不会生效。Razor 视图引擎通过对我们使用 `@` 标签引用的任何数据进行编码，使其能够安全地显示为 HTML，从而帮助我们防御 XSS 攻击。这意味着，当我们请求清单 21-1 中所示的 URL 时，Razor 会处理 `returnUrl` 值并替换特殊字符，使 JavaScript 失效，如清单 21-3 所示。

*清单 21-3. 安全编码后的字符串*

```
<a href="&quot; onmousemove=&quot;alert(&#39;XSS!&#39;)&quot; style=&quot;position: absolute;left:0;top:0;width:100%;height:100%;">继续购物</a>
```

我们可以绕过自动 HTML 编码，尽管很少有充分的理由这样做。

Razor 视图引擎将 `MvcHtmlString` 对象的内容视为已编码，即使事实并非如此。清单 21-4 展示了如何使用 `Html.Raw` 辅助方法将我们的 `returnUrl` 值包含到网页中，而无需对其进行编码。

*清单 21-4. 使用 MvcHtmlString 类绕过 HTML 编码*

```
<a href="@Html.Raw(Model.ReturnUrl)">继续购物</a>
```

我们建议在使用此技术时极度谨慎，并且不应将其用于任何由用户提供的数据项。

> **提示** 有时你可能需要允许用户提供或编辑 HTML 标记，这些标记稍后会显示给其他用户，例如在内容管理系统中。在这种情况下，你必须以原始、未编码的形式输出用户提供的数据，这本质上非常危险。唯一可行的缓解措施是严格的、基于白名单的过滤：使用像 HTML Agility Pack (`http://htmlagilitypack.codeplex.com/`) 这样的库，以确保用户提供的标记*仅*包含你明确允许的标签，并且不包含任何标签属性、CSS 样式等。除非你极度多疑，否则 HTML 过滤很容易出错，因为恶意脚本可以嵌入看似无害的地方（例如，在 CSS 样式或 `<img>` 标签的 `src` 属性中）。

关于脚本可以隐藏的令人惊讶的方式，请参阅 Rsnake 著名的 XSS 速查表 (`http://ha.ckers.org/xss.html`)。

### 请求验证

第二道防线是 ASP.NET 的*请求验证*功能，它是核心 ASP.NET 平台的一部分。请求验证的目标是阻止潜在危险的数据到达应用程序。

如果用户尝试提交看起来像 HTML 的数据，那么 ASP.NET 会抛出一个异常。这发生在请求传递给 MVC 框架之前，因此我们的应用程序永远不会收到用户发送的数据。你可以在图 21-2 中看到一个异常示例，我们通过在表单输入元素中输入 `<Joe>` 创建了该示例。

![图片 214](img/index-708_1.png)

*图 21-2. 请求验证功能抛出的异常*

请求验证听起来比实际更有用。它确实能阻止真正的攻击，但也会产生大量误报，这可能会让用户感到沮丧。问题在于，请求验证会拒绝任何甚至略微类似于 HTML 标签的数据，这可能包括有效数据。例如，请求验证会拒绝一个完全有效的字符串，如 `我正在编写带有泛型的 C# 代码，例如 List<string>`，并且由于我们在 MVC 应用程序中从未看到该请求，我们无法向用户提供如何避免这些错误的指导。

> **警告** 我们发现请求验证最大的问题是它会造成一种虚假的安全感。开发人员依赖请求验证，但由于误报让用户过于沮丧，该功能通常在生产环境中被禁用，使应用程序无法抵御此类攻击。

### 禁用请求验证

我们可以通过三种方式禁用请求验证功能。第一种方法是将 `AllowHtml` 属性应用于模型类中的属性，如清单 21-5 所示。

*清单 21-5. 使用 AllowHtml 属性*

```csharp
public class Appointment {

    [AllowHtml]
    public string ClientName { get; set; }

    [DataType(DataType.Date)]
    public DateTime Date { get; set; }

    public bool TermsAccepted { get; set; }
}
```

该清单显示了应用于 `Appointment` 类的 `ClientName` 属性的属性，我们在前几章的示例中使用了该类。当我们应用此属性时，所有操作方法以及所有控制器中该属性的请求验证功能都被禁用。

第二种技术是将 `ValidateInput` 属性应用于控制器，如清单 21-6 所示。

*清单 21-6. 将 ValidateInput 属性应用于控制器*

```csharp
[ValidateInput(false)]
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
        if (ModelState.IsValid) {
            repository.SaveAppointment(appt);
            return View("Completed", appt);
        } else {
            return View();
        }
    }
}
```

向该属性传递 `false` 会禁用控制器中所有操作方法的请求验证。这意味着无论操作方法操作的数据类型如何，都不会应用请求验证。

一个更具体的变体是将 `ValidateInput` 属性应用于单个操作方法，如清单 21-7 所示。这会产生禁用对该操作方法的请求验证的效果，但保持对其他操作的验证启用。

*清单 21-7. 将 ValidateInput 属性应用于单个操作方法*

```csharp
public class AppointmentController : Controller {

    private IAppointmentRepository repository;

    public AppointmentController(IAppointmentRepository repo) {
        repository = repo;
    }

    public ViewResult MakeBooking() {
        return View(new Appointment { Date = DateTime.Now });
    }

    [ValidateInput(false)]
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

当我们对控制器或操作方法应用 `ValidateInput` 属性时，我们会禁用所有使用的类型的所有属性的请求验证。你可以自行判断请求验证的好处与其风险相比如何。但是，你*绝不能*仅依赖请求验证来提供足够的保护。

### JavaScript 字符串编码与 XSS

有时，我们想要将用户提供的数据值渲染到 JavaScript 代码块的中间。



