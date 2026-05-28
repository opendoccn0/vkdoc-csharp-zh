# 8. 使用 ASP.NET Core 完成 Web 应用程序

在这最后一章关于 .NET Core 的内容中，我们将深入探讨 ASP.NET Core 视图、视图组件和标记帮助程序，同时完成 SpyStore Web 应用程序的用户界面。

## 介绍 ASP.NET Core 中的“V”

在构建 ASP.NET Core 服务时，仅使用了 MVC 模式中的“M”（模型）和“C”（控制器）。用户界面是通过 MVC 模式中的“V”（即视图）来创建的。视图使用 HTML、JavaScript、CSS 和 Razor 代码构建，可以选择性地包含一个基础布局页面，并由控制器操作方法或视图组件进行渲染。如果你曾使用过 ASP.NET MVC，对此应该不会感到陌生。

ASP.NET Core 中有两个新功能对创建视图产生了重大影响，即`标记帮助程序`和`视图组件`。`标记帮助程序`是一种标记（自定义 HTML 标签或标准标签上的属性），它代表服务器端代码。然后，服务器端代码有助于塑造所生成的 HTML。`视图组件`是子操作和分部视图的组合。这两者都将在本章后面进行深入介绍。

### ViewResults

正如第 5 章中简要提到的，`ViewResults` 和 `PartialView` 结果是使用 `ControllerBase` 辅助方法从操作方法返回的 `ActionResults`。`PartialViewResult` 旨在另一个视图内部渲染，并且不使用布局页面，而 `ViewResult`（通常）会与布局页面一起渲染。

ASP.NET Core 中的约定（与 ASP.NET MVC 中一样）是 `View` 或 `PartialView` 渲染一个与方法同名的 `*.cshtml` 文件。例如，以下代码将渲染 `MyAction.cshtml` 视图：

```
public ActionResult MyAction()
{
return View();
}
```

要渲染一个与操作方法名称不同的视图，请传入文件名（不带 cshtml 扩展名）。以下代码将渲染 `CustomViewName.cshtml` 视图：

```
public ActionResult MyAction()
{
return View("CustomViewName");
}
```

最后两个重载允许传入一个数据对象，该对象将成为视图的模型。第一个示例使用默认视图名称，第二个示例指定了不同的视图名称：

```
public ActionResult MyAction()
{
var myModel = new MyActionViewModel();
return View(myModel);
}
public ActionResult MyAction()
{
var myModel = new MyActionViewModel();
return View("CustomViewName",myModel);
}
```

### Razor 视图引擎

Razor 视图引擎被设计为对 Web Forms 视图引擎的改进，并使用 Razor 作为核心语言。Razor 是嵌入到视图中的服务器端代码，基于 C#，并纠正了 Web Forms 视图引擎的许多烦人之处。将 Razor 整合到 HTML 和 CSS 中，使得代码更加简洁易读，因此也更易于支持和维护。

#### Razor 语法

Web Forms 视图引擎与 Razor 视图引擎的第一个区别是，你使用 `@` 符号来添加 Razor 代码。Razor 还内置了智能功能，消除了大量 Web Forms 的“代码块”（`<% %>`）。例如，Razor 足够智能，能够正确处理电子邮件地址中的 `@` 符号。

语句块以 `@` 开头，要么是自包含的语句（如 foreach），要么用大括号括起来，如下例所示：

```
@foreach (var item in Model)
{
}
@{
if (1 == foo)
{
}
}
```

代码块可以混合使用标记和代码。以标记开头的行被解释为 HTML，而以代码开头的行被解释为代码，如下所示：

```
@foreach (var item in Model)
{
int x = 0;

}
```

行也可以混合使用标记和代码，如下所示：

```
Hello, @username
```

变量前的 `@` 符号等同于 `Response.Write`，并且默认情况下，HTML 会对所有值进行编码。如果你想输出未编码的数据（即潜在的不安全数据），则必须使用 `@Html.Raw(username)` 语法。

要在 Razor 块中渲染文本或 HTML，请使用 `@:` 或 `<text></text>` 机制：

```
@: this is text
and so is this
```

在阅读本章剩余部分时，你将看到更多 Razor 的示例。

### 视图

视图是带有 `cshtml` 扩展名的特殊代码文件，使用 HTML 标记、CSS、JavaScript 和 Razor 语法的组合编写。如果你是 ASP.NET MVC 的新手，Razor 代码会执行服务器端代码，并有助于塑造返回给视图的客户端标记。

#### Views 目录

`Views` 文件夹是使用 MVC 模式的 ASP.NET Core 项目中存储视图的地方。在 `Views` 文件夹的根目录下，有两个文件：`_ViewStart.cshtml` 和 `_ViewImports.cshtml`。`_ViewStart.cshtml` 文件指定了当视图没有特别指定布局时要使用的默认布局。这将在“布局”部分更详细地讨论。`_ViewImports.cshtml` 文件定义了要应用于所有视图的默认 `using` 语句。这两个文件都适用于文件位置及其以下的所有视图，并在视图渲染之前执行。

### 注意

为什么 `_ViewStart.html`、`_ViewImports.cshtml` 和 `_Layout.cshtml` 要加下划线前缀？Razor 视图引擎最初是为 WebMatrix 创建的，WebMatrix 允许任何*不*以下划线开头的文件直接渲染，因此核心文件（如布局和配置文件）的名称都以**下划线**开头。这不是 MVC 关心的约定，因为 MVC 没有 WebMatrix 那样的相同问题，但下划线的传统仍然延续了下来。

每个控制器在 `Views` 文件夹下都有自己的目录，用于存储其特定的视图。目录名称与控制器的名称匹配（去掉“Controller”一词）。例如，`Views\Account` 目录保存了 `AccountController` 的所有视图。默认情况下，视图以操作方法命名，但名称可以更改，如前所示。

##### Shared 目录

`Views` 下有一个名为 `Shared` 的特殊目录。此目录保存了所有控制器和操作都可以使用的视图。如果在特定于控制器的目录中找不到请求的 `cshtml` 文件，则会搜索共享文件夹。

##### DisplayTemplates 文件夹

`DisplayTemplates` 文件夹保存了控制类型如何渲染的自定义模板。默认情况下，Razor 视图引擎会查找以正在渲染的类型命名的模板，例如，对于 `Customer` 类，会查找 `Customer.cshtml`。也可以为模板指定自定义名称。搜索路径从 `Views\{CurrentControllerName}\DisplayTemplates` 文件夹开始，如果未找到，则会在 `Views\Shared\DisplayTemplates` 文件夹中查找。

在 `Views\Shared` 文件夹下创建一个名为 `DisplayTemplates` 的新文件夹。右键单击该文件夹并选择“添加”➤“视图”来添加新视图。在“添加脚手架”对话框中选择“MVC 视图”，将视图命名为 `DateTime.cshtml`，并勾选“创建为分部视图”复选框。清除任何现有内容，并添加如清单 8-1 所示的 Razor 代码。

```
@model DateTime?
@if (Model == null)
{
@:Unknown
}
else
{
if (ViewData.ModelMetadata.IsNullableValueType)
{
@:@(Model.Value.ToString("d"))
}
else
{
@:@(((DateTime)Model).ToString("d"))
}
}
清单 8-1
DateTime 显示模板
```

此模板使用了与本应用程序中其他视图相同的许多技术。视图的 using 语句位于文件顶部，后面跟着 `@model` 指令。`@model` 指令为视图提供了强类型。其余代码是实际的模板。如果模型（传递给视图的数据）为 null，则模板显示单词“Unknown”。否则，它使用可为空类型的 `Value` 属性或实际的 `Model` 本身，以短日期格式显示日期。

##### EditorTemplates 文件夹

`EditorTemplates` 文件夹的工作方式与 `DisplayTemplates` 文件夹相同，只是这些模板用于编辑。你将在本章后面添加编辑器模板。

# 更新 `_ViewImports.cshtml` 文件

`_ViewImports.cshtml` 文件会在任何视图（位于 `_ViewStart.cshtml` 文件所在目录结构的下层）被渲染之前执行，并且用于放置所有常用的 `using` 语句。打开该文件（位于 `Views` 目录的根目录下），并将其内容更新为以下代码：

```csharp
@using SpyStore.Mvc
@using SpyStore.Mvc.Models
@using SpyStore.Models.Entities
@using SpyStore.Models.ViewModels
@using SpyStore.Mvc.Models.ViewModels
@using System.Collections.Generic
@using Microsoft.AspNetCore.Mvc.Rendering
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
@addTagHelper *, SpyStore.Mvc
```

## 布局

与 Web Forms 的母版页类似，MVC 也支持布局。MVC 视图可以（并且通常）基于一个基础布局，以使网站具有统一的外观和风格。导航到 `Views\Shared` 文件夹，并打开 `_Layout.cshtml` 文件。这是一个完整的 HTML 文件，包含 `<head>` 和 `<body>` 标签。

该文件是其他视图渲染的基础，它创建了网站一致的外观和风格。此外，由于页面的大部分内容（例如导航、页眉和/或页脚标记）都由布局页面处理，因此视图页面得以保持简洁小巧。在文件中向下滚动，直到看到以下 Razor 代码行：

```razor
@RenderBody()
```

这行代码指示布局页面渲染作为 `ViewResult` 返回的视图内容。现在，向下滚动到紧挨着结束 `</body>` 标签的前一行。以下代码为布局创建了一个新的节，并将其设置为可选：

```razor
@RenderSection("scripts", required: false)
```

通过将第二个参数设置为 `true`，也可以将节标记为 `required`，如下所示：

```razor
@RenderSection("Header",true)
```

`@section` Razor 代码块中的任何代码和/或标记都不会作为主体的一部分被渲染，而是按照布局页面中定义的顺序和位置进行渲染。例如，要向页面添加 `jQuery.Validate`，它必须在 `jQuery` 添加之后添加。由于 `jQuery` 是在布局页面的 `Scripts` 节之前加载的，因此以下代码将在适当的时间加载 `jQuery.Validate`：

```razor
@section Scripts {

}
```

## 注意

`_Layout.cshtml` 页面中的 `<environment>` 标签是标记助手的示例。这些内容将在本章后面介绍。

ASP.NET Core 中的两个新选项是 `IgnoreBody` 和 `IgnoreSection`。放置在布局中的这些方法将分别忽略渲染视图的主体或特定节。这使得可以根据条件逻辑（例如安全级别）从布局中开启或关闭视图的某些功能。

### 指定视图的默认布局

默认布局页面定义在 `_ViewStart.cshtml` 文件中。打开此文件并检查其内容，如下所示：

```razor
@{
Layout = "~/Views/Shared/_Layout.cshtml";
}
```

该文件只有一个 Razor 代码块，用于将布局设置为特定文件。如果某个视图没有指定自己的布局文件，则将使用此处指定的文件。同样的代码也可以添加到视图的顶部，以使用与默认布局不同的布局页面。

## 分部视图

分部视图在概念上类似于 Web Forms 中的用户控件。分部视图对于封装 UI 非常有用，可以减少（或消除）重复代码。分部视图不使用布局，而是被注入到另一个使用布局的视图中，或者通过视图组件（本章后面介绍）进行渲染。

## 向视图发送数据

MVC 视图是基于模型（或 `ViewModel`）的强类型视图。模型数据通过在操作方法中将对象传递给基础控制器的 `View` 方法而传入视图。

### 强类型视图和视图模型

当模型或 `ViewModel` 被传递给视图方法时，该值会被赋值给强类型视图的 `@model` 属性，如下所示：

```razor
@model IEnumerable
```

`@model` 设置了视图的类型，然后可以通过使用 `@Model` Razor 命令来访问它，如下所示：

```razor
@foreach (var item in Model)
{
//在这里做一些有趣的事情
}
```

### `ViewBag`、`ViewData` 和 `TempData`

`ViewBag`、`ViewData` 和 `TempData` 对象是将少量数据传入视图的机制。表 8-1 列出了从控制器向视图（除了 `Model` 属性之外）或从控制器向控制器传递数据的三种机制。

**表 8-1**

向视图发送数据的方式

| 数据传输对象 | 用途描述 |
| --- | --- |
| `TempData` | 这是一个短生命周期的对象，仅在当前请求和下一个请求期间有效。通常用于重定向到另一个操作方法时。 |
| `ViewData` | 一个字典，允许以名称/值对的形式存储值（例如，`ViewData["Title"] = "Foo"`）。 |
| `ViewBag` | `ViewData` 字典的动态包装器（例如，`ViewBag.Title = "Foo"`）。 |

## 标签帮助器

标签帮助器是 ASP.NET Core 中的一项新功能，它极大地改善了 MVC 视图的开发体验和可读性。与作为 Razor 方法调用的 HTML 帮助器不同，标签帮助器是添加到标准 HTML 元素或自定义 HTML 标签上的属性。标签帮助器封装了用于塑造附加元素的服务器端代码。如果你使用 Visual Studio 进行开发，那么内置的标签帮助器还能享受 IntelliSense 带来的额外好处。

例如，以下 HTML 帮助器为客户端的 `FullName` 创建了一个标签：

```razor
@Html.Label("FullName","Full Name:",new {@class="customer"})
```

这会生成以下 HTML：

```html
<label class="customer" for="FullName">Full Name:</label>
```

对于一直使用 ASP.NET MVC 和 Razor 的 C# 开发者来说，HTML 帮助器语法是可以理解的。但它并不直观，尤其是对于那些从事 HTML/CSS/JavaScript 而非 C# 开发的人来说。

相应的标签帮助器在视图中会这样编写：

```html
<label asp-for="FullName" class="customer"></label>
```

这会生成相同的输出。并且，如果 `FullName` 属性包含 `Display` 特性（它确实包含），那么以下标记将使用该特性上的 `Name` 属性来生成相同的输出：

```html
<label asp-for="FullName" class="customer"></label>
```

有许多内置的标签帮助器，它们被设计用来替代各自对应的 HTML 帮助器。然而，并非所有的 HTML 帮助器都有对应的标签帮助器。表 8-2 列出了可用的标签帮助器、它们对应的 HTML 帮助器以及可用的属性。除了已经讨论过的 `Label` 标签帮助器外，其余每个都将在接下来的章节中解释。

**表 8-2**

`内置标签帮助器`

| 标签帮助器 | HTML 帮助器 | 可用属性 |
| --- | --- | --- |
| `Form` | `Html.BeginForm` `Html.BeginRouteForm` `Html.AntiForgeryToken` | `asp-route` – 用于命名路由（不能与控制器或操作属性一起使用） `asp-antiforgery` – 是否应添加防伪令牌 `asp-area` – 区域名称 `asp-controller` – 定义控制器 `asp-action` – 定义操作 `asp-route-<ParameterName>` – 向路由添加参数，例如 `asp-route-id="1"` `asp-all-route-data` – 用于额外路由值的字典 – 自动添加 `antiforgery` 令牌 |

# ASP.NET Core 标签帮助器参考

| 标签 | HTML 帮助器 | 属性与说明 |
| :--- | :--- | :--- |
| `Anchor` | `Html.ActionLink` | `asp-route` – 用于命名路由（不能与控制器或操作属性一起使用）<br>`asp-area` – 区域名称<br>`asp-controller` – 定义控制器<br>`asp-action` – 定义操作<br>`asp-protocol` – http 或 https<br>`asp-fragment` – URL 片段<br>`asp-host` – 主机名<br>`asp-route-<ParameterName>` – 向路由添加参数，例如 `asp-route-id="1"`<br>`asp-all-route-data` – 用于额外路由值的字典 |
| `Input` | `Html.TextBox/TextBoxFor`<br>`Html.Editor/EditorFor` | `asp-for` – 一个模型属性。可以导航模型 `(Customer.Address.AddressLine1)` 并使用表达式 `(asp-for="@localVariable")`<br>`id` 和 `name` 属性是自动生成的。任何 HTML5 `data-val` 属性都是自动生成的。 |
| `TextArea` | `Html.TextAreaFor` | `asp-for` – 一个模型属性。可以导航模型 `(Customer.Address.Description)` 并使用表达式 `(asp-for="@localVariable")`<br>`id` 和 `name` 属性是自动生成的。任何 HTML5 `data-val` 属性都是自动生成的。 |
| `Label` | `Html.LabelFor` | `asp-for` – 一个模型属性。可以导航模型 `(Customer.Address.AddressLine1)` 并使用表达式 `(asp-for="@localVariable")` |
| `Partial` | `Html.Partial(Async)`<br>`Html.RenderPartial(Async)` | `name` – 分部视图的路径和名称<br>`for` – 当前表单上的模型表达式，用作分部视图中的模型<br>`model` – 用作分部视图模型的对象<br>`view-data` – 分部视图的 ViewData |
| `Select` | `Html.DropDownListFor`<br>`Html.ListBoxFor` | `asp-for` – 一个模型属性。可以导航模型 `(Customer.Address.AddressLine1)` 并使用表达式 `(asp-for="@localVariable")`<br>`asp-items` – 指定 `options` 元素<br>自动生成 `selected="selected"` 属性<br>`id` 和 `name` 属性是自动生成的。任何 HTML5 `data-val` 属性都是自动生成的。 |
| `Validation Message (Span)` | `Html.ValidationMessageFor` | `asp-validation-for` – 一个模型属性。可以导航模型 `(Customer.Address.AddressLine1)` 并使用表达式 `(asp-for="@localVariable")`<br>向 `span` 添加 `data-valmsg-for` 属性 |
| `Validation Summary (Div)` | `Html.ValidationSummaryFor` | `asp-validation-summary` – 选择 `All`、`ModelOnly` 或 `None` 之一<br>向 `div` 添加 `data-valmsg-summary` 属性 |
| `Link` | `N/A` | `asp-append-version` – 向文件名追加版本<br>`asp-fallback-href` – 如果主要文件不可用，则使用的备用文件，通常与 CDN 源一起使用<br>`asp-fallback-href-include` – 备用时要包含的文件的 glob 文件列表<br>`asp-fallback-href-exclude` – 备用时要排除的文件的 glob 文件列表<br>`asp-fallback-test-*` – 用于备用测试的属性。包括 `class`、`property` 和 `value`<br>`asp-href-include` – 要包含的文件的 glob 文件模式<br>`asp-href-exclude` – 要排除的文件的 glob 文件模式 |
| `Script` | `N/A` | `asp-append-version` – 向文件名追加版本<br>`asp-fallback-src` – 如果主要文件不可用，则使用的备用文件，通常与 CDN 源一起使用<br>`asp-fallback-src-include` – 备用时要包含的文件的 glob 文件列表<br>`asp-fallback-src-exclude` – 备用时要排除的文件的 glob 文件列表<br>`asp-fallback-test` – 用于备用测试的脚本方法<br>`asp-src-include` – 要包含的文件的 glob 文件模式<br>`asp-src-exclude` – 要排除的文件的 glob 文件模式 |
| `Image` | `N/A` | `asp-append-version` – 向文件名追加版本 |
| `Environment` | `N/A` | `name` – 单个主机环境名称或逗号分隔的名称列表，用于触发内容渲染（忽略大小写）<br>`include` – 与 `name` 属性工作方式相同<br>`exclude` – 与 `include` 属性工作方式相反 |

还有两个额外的标签帮助器，`Cache` 和 `Distributed Cache`，但此处未涉及。更多信息可以在 [`https://docs.microsoft.com/en-us/aspnet/core/mvc/views/tag-helpers/built-in/cache-tag-helper?view=aspnetcore-2.2`](https://docs.microsoft.com/en-us/aspnet/core/mvc/views/tag-helpers/built-in/cache-tag-helper%253Fview%253Daspnetcore-2.2) 和 [`https://docs.microsoft.com/en-us/aspnet/core/mvc/views/tag-helpers/built-in/distributed-cache-tag-helper?view=aspnetcore-2.2`](https://docs.microsoft.com/en-us/aspnet/core/mvc/views/tag-helpers/built-in/distributed-cache-tag-helper%253Fview%253Daspnetcore-2.2) 的文档中找到。除了预置的标签帮助器，还可以创建自定义的标签帮助器。

## 启用标签帮助器

标签帮助器必须对任何想要使用它们的代码可见。`_ViewImports.html` 文件包含以下行：

```
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

这使得 `Microsoft.AspNetCore.Mvc.TagHelpers` 程序集（其中包含所有内置的标签帮助器）中的所有标签帮助器对 `_ViewImports.cshtml` 文件所在目录级别及其下的所有视图可用。

## Form 标签帮助器

Form 标签帮助器替代了 `Html.BeginForm` 和 `Html.BeginRouteForm` HTML 帮助器。例如，要创建一个表单，该表单提交到 `CartController` 上 `AddToCart` 操作的 HTTP `Post` 版本，并带有两个参数 `CustomerId` 和 `ProductId`，请使用以下代码：

如果 `Form` 标签是通过 `CartController` 的 `AddToCart` 操作的 HTTP `Get` 版本在视图中渲染的，那么 `asp-controller` 和 `asp-action` 属性是可选的。然而，要成为一个真正的标签帮助器，必须存在至少一个 `asp-` 标签。只要存在一个 asp 标签，防伪令牌就会被添加到表单中。如果没有任何标签存在，那么它就是一个普通的 HTML 表单，必须手动添加防伪令牌。可以通过在表单标签中添加 `asp-antiforgery="false"` 来禁用防伪令牌。

## 锚点标签帮助器

锚点标签帮助器取代了 `Html.ActionLink` HTML 帮助器。例如，要为站点菜单创建一个链接，请使用以下代码：

```
@item.CategoryName
```

# 标签帮助器

该标签帮助器使用 `ProductsController`、`ProductList` 操作方法以及 `Id` 的当前值，从路由表创建 URL。`CategoryName` 属性成为锚点标签的文本。生成的 URL 如下所示：

```
Communications
```

## 输入标签帮助器

输入标签帮助器是最通用的标签帮助器之一。除了自动生成 HTML `id` 和 `name` 属性以及任何 HTML5 `data-val` 验证属性外，该标签帮助器还会根据目标属性的数据类型构建适当的 HTML 标记。表 8-3 列出了根据属性的 .NET 类型创建的 HTML 类型。

### 表 8-3：使用输入标签帮助器从 .NET 类型生成的 HTML 类型

| .NET 类型 | 生成的 HTML 类型 |
| --- | --- |
| `Bool` | `type="checkbox"` |
| `String` | `type="text"` |
| `DateTime` | `type="datetime"` |
| `Byte, Int, Single, Double` | `type="number"` |

此外，输入标签帮助器会根据数据注释添加 HTML5 类型属性。表 8-4 列出了一些最常见的注释以及生成的 HTML5 类型属性。

### 表 8-4：从 .NET 数据注释生成的 HTML5 类型属性

| .NET 数据注释 | 生成的 HTML5 类型属性 |
| --- | --- |
| `EmailAddress` | `type="email"` |
| `Url` | `type="url"` |
| `HiddenInput` | `type="hidden"` |
| `Phone` | `type="tel"` |
| `DataType(DataType.Password)` | `type="password"` |
| `DataType(DataType.Date)` | `type="date"` |
| `DataType(DataType.Time)` | `type="time"` |

例如，要显示一个文本框用于编辑模型上的 `Quantity` 值，请输入以下内容：

```
<input asp-for="Quantity" />
```

假设 `Quantity` 字段的值为 `3`，则会生成以下 HTML：

```
<input id="Quantity" name="Quantity" type="number" value="3" />
```

`id`、`name`、`value` 和验证属性都会自动添加。

## 文本区域标签帮助器

文本区域标签帮助器会自动添加 `id` 和 `name` 属性以及为该属性定义的任何 HTML5 验证标签。例如，以下代码行为 `Description` 属性创建一个 `textarea` 标签：

```
<textarea asp-for="Description"></textarea>
```

生成的标记如下：

```
<textarea id="Description" name="Description">Some initial text.</textarea>
```

伪装成打字机修正液（为简洁起见，省略其余部分）

## 选择标签帮助器

选择标签帮助器根据模型属性和集合构建输入选择标签。与其他输入标签帮助器一样，`id` 和 `name` 以及任何 HTML5 `data-val` 属性都会被添加到标记中。如果模型属性值与某个选择列表项的值匹配，则该选项会获得添加到标记中的 `selected` 属性。

例如，考虑一个具有名为 `Country` 的属性和名为 `Countries` 的 `SelectList` 的模型，列表定义如下：

```
public List<SelectListItem> Countries { get; } = new List<SelectListItem>
{
    new SelectListItem { Value = "MX", Text = "Mexico" },
    new SelectListItem { Value = "CA", Text = "Canada" },
    new SelectListItem { Value = "US", Text = "USA"  },
};
```

以下标记将渲染带有相应选项的 `select` 标签：

```
<select asp-for="Country" asp-items="Model.Countries"></select>
```

如果 `Country` 属性的值设置为 `CA`，则会将以下完整标记输出到视图：

```
<select id="Country" name="Country">
    <option value="MX">Mexico</option>
    <option selected="selected" value="CA">Canada</option>
    <option value="US">USA</option>
</select>
```

这只是对选择标签帮助器的初步介绍。有关更多信息，请参考此处的文档：[`https://docs.microsoft.com/en-us/aspnet/core/mvc/views/working-with-forms#the-select-tag-helper`](https://docs.microsoft.com/en-us/aspnet/core/mvc/views/working-with-forms%2523the-select-tag-helper)。

## 验证标签帮助器

验证消息和验证摘要标签帮助器与 `Html.ValidationMessageFor` 和 `Html.ValidationSummaryFor` HTML 帮助器非常相似。前者应用于模型中特定属性的 `span` HTML 标签，后者应用于 `div` 标签并代表整个模型。验证摘要可以选择 `All` 错误、`ModelOnly`（排除模型属性上的错误）或 `None`。

以下代码为模型级错误添加了一个验证摘要，并为模型的 `Quantity` 属性添加了一个验证消息：

```
<div asp-validation-summary="All"></div>
<span asp-validation-for="Quantity"></span>
```

如果存在模型级错误和 `Quantity` 属性上的错误，输出将类似于：

```
<div class="validation-summary-errors">
    <ul>
        <li>There was an error adding the item to the cart.</li>
    </ul>
</div>
<span class="field-validation-error">Quantity must not be greater than In Stock</span>
```

验证和模型绑定在第 7 章中有详细讨论。

## 链接和脚本标签帮助器

链接和脚本标签帮助器最常用的属性是 `asp-append-version` 和 `asp-fallback-*` 属性。`asp-append-version` 属性将文件的哈希值添加到名称中，以便在文件更改时使缓存失效并重新加载文件。以下是 `asp-append-version` 属性的示例：

```
<link rel="stylesheet" href="~/css/site.css" asp-append-version="true" />
<script src="~/js/site.js" asp-append-version="true"></script>
```

渲染后的代码如下：

```
<link rel="stylesheet" href="/css/site.css?v=AQAAAAIAAAABAAAAJDkx..." />
<script src="/js/site.js?v=AQAAAAIAAAABAAAAJDkx..."></script>
```

`asp-fallback-*` 属性通常与 CDN 文件源一起使用。例如，以下代码尝试从 Microsoft CDN 加载 `jQuery`。如果失败，则加载本地版本：

```
<script src="https://ajax.aspnetcdn.com/ajax/jquery/jquery-3.3.1.min.js"
        asp-fallback-src="~/lib/jquery/dist/jquery.min.js"
        asp-fallback-test="window.jQuery">
</script>
```

脚本标签的 `asp-fallback-test` 会在你的页面中嵌入一小段 JavaScript 来测试属性。如果测试失败（例如，属性未定义），则会加载回退文件。

链接标签的相同测试稍微复杂一些。在以下代码片段中，测试正在查找 CSS 类上属性的特定值，如果失败，将加载回退文件：

```
<link rel="stylesheet" href="https://ajax.aspnetcdn.com/ajax/bootstrap/3.3.7/css/bootstrap.min.css"
      asp-fallback-href="~/lib/bootstrap/dist/css/bootstrap.min.css"
      asp-fallback-test-class="sr-only"
      asp-fallback-test-property="position"
      asp-fallback-test-value="absolute" />
```

## 图像标签帮助器

图像标签帮助器提供了 `asp-append-version` 属性，其工作方式与链接和脚本标签帮助器中描述的相同。

## 环境标签帮助器

环境标签帮助器通常用于根据站点运行的当前环境有条件地加载文件。以下代码将在站点运行于开发环境时加载未压缩的文件，在站点运行于过渡或生产环境时加载压缩版本：

```
<environment include="Development">
    <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.css" />
</environment>
<environment exclude="Development">
    <link rel="stylesheet" href="https://ajax.aspnetcdn.com/ajax/bootstrap/3.3.7/css/bootstrap.min.css"
          asp-fallback-href="~/lib/bootstrap/dist/css/bootstrap.min.css"
          asp-fallback-test-class="sr-only"
          asp-fallback-test-property="position"
          asp-fallback-test-value="absolute" />
</environment>
```

在 SAP.NET Core 2.0 中新增的环境标签帮助器除了 `names` 属性外，还具有 `include` 和 `exclude` 属性。`include` 属性的工作方式与 `name` 属性相同，而 `exclude` 则完全相反。使用新属性，前面的代码片段现在可以这样编写：

```
<environment include="Development">
    <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.css" />
</environment>
<environment exclude="Development">
    <link rel="stylesheet" href="https://ajax.aspnetcdn.com/ajax/bootstrap/3.3.7/css/bootstrap.min.css"
          asp-fallback-href="~/lib/bootstrap/dist/css/bootstrap.min.css"
          asp-fallback-test-class="sr-only"
          asp-fallback-test-property="position"
          asp-fallback-test-value="absolute" />
</environment>
```

使用哪种格式取决于个人偏好。

## 自定义标签帮助器

也可以创建自定义标签帮助器。自定义标签帮助器有助于消除重复代码，例如创建 `mailto:` 链接。在 `SpyStore.MVC` 项目的根目录中创建一个名为 `TagHelpers` 的新文件夹。在此文件夹中，创建一个名为 `EmailTagHelper.cs` 的新类，并继承自 `TagHelper`，如下所示：

```
public class EmailTagHelper : TagHelper
{
}
```

将以下 `using` 语句添加到文件顶部：

```
using Microsoft.AspNetCore.Razor.TagHelpers;
```

添加两个属性来保存 `EmailName` 和 `EmailDomain`，如下所示：

```
public string EmailName { get; set; }
public string EmailDomain { get; set; }
```

公共属性作为标签帮助器的属性进行访问，并转换为小写短横线命名法。对于 `EmailTagHelper`，它们像这样传入值：

```
<email email-name="janedoe" email-domain="example.com"></email>
```

当调用标签助手时，会执行 `Process` 方法。`Process` 方法接受两个参数：`TagHelperContext` 和 `TagHelperOutput`。`TagHelperContext` 用于获取标签上的其他属性以及一个对象字典，该字典用于与针对子元素的其他标签助手通信。`TagHelperOutput` 用于生成渲染后的输出。将以下方法添加到 `EmailTagHelper` 类中：

```
public override void Process(TagHelperContext context, TagHelperOutput output)
{
    output.TagName = "a";
    var address = $"{EmailName}@{EmailDomain}";
    output.Attributes.SetAttribute("href", $"mailto:{address}");
    output.Content.SetContent(address);
}
```

# 视图组件

## 使自定义标签助手可见

要使自定义标签助手可见，必须在任何使用这些标签助手的视图中执行 `@addTagHelper` 命令。要将其应用于所有视图，请将该命令添加到 `_ViewImports.cshtml` 文件中。打开位于 `Views` 文件夹根目录下的 `_ViewImports.cshtml` 文件，并添加以下行，以使 `EmailTagHelper` 对应用程序中的视图可见：

```
@addTagHelper *, SpyStore.MVC
```

> **注意**
> 在之前的章节中已经添加了 `@addTagHelper` 这一行。

自定义标签助手将在本章后面使用。

## 视图组件

视图组件是 ASP.NET Core 中的另一个新功能。它们结合了分部视图和子操作的优点，用于渲染 UI 的各个部分。与分部视图一样，它们从另一个视图中调用，但与单独的分部视图不同，视图组件还具有服务器端组件。这种组合使其非常适合用于创建动态菜单（如下所示）、登录面板、侧边栏内容或任何需要运行服务器端代码但不适合作为独立视图的功能。

## 构建服务器端代码

SpyStore 网站的菜单是根据数据库中的类别动态构建的。菜单在每个页面上都可见，虽然 UI 可以通过分部视图处理，但视图需要类别列表，该列表必须作为主页面模型的一部分或通过 `ViewBag` 传递给分部视图。这是视图组件的完美用例。

在 `SpyStore.MVC` 项目的根目录中创建一个名为 `ViewComponents` 的新文件夹。在此文件夹中添加一个名为 `Menu.cs` 的新类文件。按照惯例，视图组件应像控制器一样命名，即 `MenuViewComponent`，而不仅仅是 `Menu`。但是，我喜欢让我的视图组件名称更简洁。我认为当从视图中调用它们时，这增加了可读性。稍后将演示这一点。将以下 `using` 语句添加到文件顶部：

```
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.ViewComponents;
using SpyStore.Mvc.Suport;
```

将类更改为公共类并继承自 `ViewComponent`。视图组件不必继承自 `ViewComponent` 基类，但与 `Controller` 基类一样，基类中有一些非常有用的方法。将类更新为：

```
public class Menu : ViewComponent
{
}
```

此视图组件需要调用 `SpyStoreServiceWrapper` 类上的 `GetCategoriesAsync` 方法。幸运的是，视图组件可以利用 ASP.NET Core 内置的 DI 容器。创建一个类级变量来保存 `SpyStoreServiceWrapper`，并创建一个接收实例的构造函数，如下所示：

```
public class Menu : ViewComponent
{
    private readonly SpyStoreServiceWrapper _serviceWrapper;
    public Menu(SpyStoreServiceWrapper serviceWrapper)
    {
        _serviceWrapper = serviceWrapper;
    }
}
```

当从视图渲染视图组件时，会调用公共方法 `InvokeAsync`。此方法返回一个 `IViewComponentResult`，它在概念上类似于 `PartialViewResult`，但更加精简。在 `InvokeAsync` 方法中，从服务获取 `Categories` 列表，如果成功，则使用返回的列表作为视图模型返回一个 `ViewComponentResult`。如果获取 `Categories` 的调用失败，则返回一个包含错误消息的 `ContentViewComponentResult`。将以下代码添加到 `Menu` 类中：

```
public async Task InvokeAsync()
{
    var cats = await _serviceWrapper.GetCategoriesAsync();
    if (cats == null)
    {
        return new ContentViewComponentResult("There was an error getting the categories");
    }
    return View("MenuView", cats);
}
```

来自基类 `ViewComponent` 的 `View` 辅助方法的工作方式与基类 `Controller` 的同名辅助方法类似，但有几个关键区别。第一个区别是默认视图文件名是 `Default.cshtml`，而不是方法的名称。第二个区别是视图的位置**必须**是以下三个目录之一：

```
Views/<ControllerName>/Components/<ViewComponentName>/
Views/Shared/Components/<ViewComponentName>/
Pages/Shared/Components/<ViewComponentName>/
```

> **注意**
> ASP.NET Core 2.x 引入了 Razor Pages 作为创建 Web 应用程序的另一种机制。本书侧重于 MVC 模式，不涵盖 Razor Pages。有关 Razor Pages 的更多信息，请参阅 [`https://docs.microsoft.com/en-us/aspnet/core/razor-pages/?view=aspnetcore-2.0&tabs=visual-studio`](https://docs.microsoft.com/en-us/aspnet/core/razor-pages/%253Fview%253Daspnetcore-2.0%2526tabs%253Dvisual-studio) 上的文档。

C# 类可以位于任何位置（甚至在其他程序集中），但 `<viewname>.cshtml` 必须位于前面列出的目录之一中。

## 构建分部视图

由菜单视图组件渲染的分部视图将遍历 `Category` 记录，将每个记录添加为要在 Bootstrap 菜单中显示的列表项。Featured 菜单项首先作为硬编码值添加。
在 `Views\Shared` 文件夹下创建一个名为 `Components` 的新文件夹。在此新文件夹中，再创建一个名为 `Menu` 的新文件夹。此文件夹名称必须与之前创建的视图组件类的名称匹配，减去 `ViewComponent` 后缀（如果存在）。在此文件夹中，通过选择“添加”➤“新建项”并从“添加新项”对话框中选择“MVC 视图页”，创建一个名为 `MenuView.cshtml` 的分部视图。

清除现有代码并添加以下标记：

```
@model IEnumerable<SpyStore.Models.Entities.Category>
<li class="nav-item">
    <a class="nav-link" href="#">Featured</a>
</li>
@foreach (var item in Model)
{
    <li class="nav-item">
        <a class="nav-link" href="/Store/Index/@item.Id">@item.CategoryName</a>
    </li>
}
```

## 调用视图组件

视图组件通常从视图中渲染（尽管也可以从控制器操作方法中渲染）。语法非常简单：`Component.Invoke(<string name of the view component>)`。与控制器一样，在调用视图组件时必须移除 `ViewComponent` 后缀。这就是我不为我的视图组件使用后缀的原因。省略它使我能够编写以下代码（无需像 `Controllers` 部分中演示的那样使用 `Replace` 字符串函数）：

```
@await Component.InvokeAsync(nameof(Menu))
```

## 将视图组件作为自定义标签助手调用

从 ASP.NET 1.1 开始引入，视图组件可以使用标签助手语法调用。
无需使用 `Component.InvokeAsync`，只需像这样调用视图组件：

```
<vc:menu></vc:menu>
```

为了使用这种调用视图组件的方法，必须使用 `@addTagHelper` 命令将它们添加为标签助手，并指定包含 `ViewComponent` 的程序集的名称。本章前面已经将其添加到 `_ViewImports.cshtml` 文件中，以启用自定义 Email 标签助手。作为提醒，以下是添加的行：

```
@addTagHelper *, SpyStore.MVC
```

菜单将在本章后面添加到布局页面中。

# 管理客户端库

客户端库（CSS 和 JavaScript）是 Web 应用程序开发的重要组成部分，而管理这些库也同样重要。过去，包含和更新文件的方式通常涉及从网站页面下载 zip 文件，解压到项目中，然后签入源代码管理。这个过程往好里说是繁琐，往坏里说则容易出错。

幸运的是，对于 ASP.NET Core 应用程序，这个过程不再是手动的。`LibraryManager` 项目（最初由 Mads Kristensen 构建）现在是 Visual Studio（2017 15.8+ 和 VS2019）的一部分，并且也可作为 `dotnet` 全局工具使用。`LibraryManager` 使用一个简单的 JSON 文件从 CDNJS.com、UNPKG.com 或文件系统中拉取 CSS 和 JavaScript 工具。

## 安装 Library Manager

在继续之前，请确保已在 Visual Studio 中或作为全局工具安装了该工具。

### Visual Studio

`LibraryManager` 随 Visual Studio 2017 15.8 及更高版本以及所有版本的 Visual Studio 2019 一起安装。通过打开“工具” ➤ “扩展和更新”并搜索“Microsoft Library Manager”来确认安装。如果它不在已安装的工具列表中，请在“扩展和更新”对话框中在线搜索它。

### 命令行

将 `LibraryManager` CLI 工具安装为全局工具：

```
dotnet tool install -g Microsoft.Web.LibraryManager.CLI
```

## 向 SpyStore.Mvc 添加客户端库

使用 MVC 模式的 ASP.NET Core 应用程序的默认模板会将一组基础文件安装到项目的 `wwwroot\lib` 文件夹中。删除 `lib` 文件夹及其包含的所有文件，因为后续步骤将替换所有这些文件。

### 添加 libman.json 文件

`libman.json` 文件控制安装的内容、来源以及安装文件的目标位置。

#### Visual Studio

如果你使用的是 Visual Studio，请右键单击 `SpyStore.Mvc` 项目，然后选择“管理客户端库”。这会将 `libman.json` 文件添加到项目的根目录。Visual Studio 中还有一个选项可以将 `LibraryManager` 关联到 MSBuild 进程。右键单击 `libman.json` 文件，然后选择“在生成时启用还原”。通常，这会提示你允许将另一个 Nuget 包（`Microsoft.Web.LibraryManager.Build`）还原到项目中。但是，你已经在第 7 章中将此包加载到了项目中。

#### 命令行

使用以下命令创建一个新的 `libman.json` 文件：

```
libman init --default-provider cdnjs
```

### 更新 libman.json 文件

在搜索要安装的库时，CDNJS.com 提供了一个易于阅读的 API。使用以下 URL 列出所有可用的库：

```
https://api.cdnjs.com/libraries?output=human
```

当你找到要安装的库时，使用列出的库名称更新 URL，以查看所有版本以及每个版本的文件。例如，要查看 jQuery 的所有可用内容，请输入：

```
https://api.cdnjs.com/libraries/jquery?output=human
```

一旦确定了要安装的版本和文件，请添加库名称（和版本）、目标位置（通常是 `wwwroot/lib/<库名称>`）以及要加载的文件。例如，要加载 jQuery，请在 `libraries` JSON 数组中输入以下内容：

```json
{
  "library": "jquery@3.4.1",
  "destination": "wwwroot/lib/jquery",
  "files": ["jquery.js", "jquery.min.js"]
},
```

整个文件如清单 8-2 所示。

```json
{
  "version": "1.0",
  "defaultProvider": "cdnjs",
  "libraries": [
    {
      "library": "jquery@3.4.1",
      "destination": "wwwroot/lib/jquery",
      "files": ["jquery.js", "jquery.min.js"]
    },
    {
      "library": "jquery-validate@1.19.0",
      "destination": "wwwroot/lib/jquery-validation",
      "files": ["jquery.validate.js", "jquery.validate.min.js", "additional-methods.js", "additional-methods.min.js"]
    },
    {
      "library": "jquery-validation-unobtrusive@3.2.11",
      "destination": "wwwroot/lib/jquery-validation-unobtrusive",
      "files": ["jquery.validate.unobtrusive.js", "jquery.validate.unobtrusive.min.js" ]
    },
    {
      "library": "font-awesome@4.7.0",
      "destination": "wwwroot/lib/fontawesome"
    },
    {
      "library": "twitter-bootstrap@4.3.1",
      "destination": "wwwroot/lib/bootstrap4",
      "files": [
        "css/bootstrap.css",
        "css/bootstrap.min.css",
        "js/bootstrap.bundle.js",
        "js/bootstrap.bundle.min.js",
      ]
    }
  ]
}
```

清单 8-2 `libman.json` 文件

保存文件后（在 Visual Studio 中），文件将被加载到 `SpyStore.Mvc` 项目的 `wwwroot\lib` 文件夹中。如果从命令行运行，请输入以下命令以重新加载所有文件：

```
libman restore
```

# WebOptimizer

还有其他命令行选项可用。输入 `libman -h` 以探索所有选项。

## 在添加和更新所有视图之前的最后一步是将 WebOptimizer 添加到 ASP.NET Core HTTP 管道中。WebOptimizer 是 Mads Kristensen 的另一个出色工具，用于处理 CSS 和 JavaScript 文件的捆绑、压缩和缓存。在将 WebOptimizer 添加到项目之前，让我们先大致了解一下捆绑和压缩。

> **注意**
> 在将 WebOptimizer 安装到项目之前，请务必检查其版本。1.X 版本适用于 ASP.NET Core 2.X，而 3.X 版本适用于 ASP.NET Core 3.X。

## 捆绑和压缩

客户端库的另外两个考虑因素是为了提高性能而进行的捆绑和压缩。

### 捆绑

Web 浏览器对从同一端点允许同时下载的文件数量有固定限制。如果你对 JavaScript 和 CSS 文件使用 SOLID 开发技术，将相关代码和样式分离到更小、更易于维护的文件中，这可能会带来问题。这提供了更好的开发体验，但在文件等待下载时会严重影响应用程序的性能。捆绑只是将文件连接在一起，以防止它们在等待浏览器下载限制时被阻塞。

### 压缩

同样，为了提高性能，压缩过程会更改 CSS 和 JavaScript 文件以使其更小。不必要的空白和行尾被移除，非关键字名称（例如函数名称）被缩短。虽然这使得文件几乎无法被人阅读，但功能不受影响，并且文件大小可以显著减小。这反过来加快了下载过程，从而提高了应用程序的性能。

## WebOptimizer 解决方案

现代开发工具（你将在本书后面了解到）会在构建过程中捆绑和压缩文件。这些方法当然有效，但更好的解决方案是将捆绑和压缩过程直接集成到 ASP.NET Core 管道中。这确保了捆绑和压缩后的文件能够准确地代表原始文件。更好的选择是缓存捆绑和压缩后的文件，以减少页面请求的磁盘读取次数。幸运的是，WebOptimizer 完成了所有这些工作。

## 更新 Startup.cs

第一步是将 WebOptimizer 添加到管道中。打开 SpyStore.Mvc 项目中的 `Startup.cs` 文件，导航到 `Configure` 方法，并添加以下行（在 `app.UseStaticFiles` 调用之前）：

```csharp
app.UseWebOptimizer();
```

下一步是配置要压缩和打包的内容。通常，在开发应用程序时，你希望看到文件的**非打包/非压缩版本**，但对于预发布和生产环境，则需要打包和压缩。在 `ConfigureServices` 方法中，添加以下代码块：

```csharp
if (_env.IsDevelopment() || _env.EnvironmentName == "Local")
{
    services.AddWebOptimizer(false,false);
}
```

上述代码禁用了所有打包和压缩功能。在此基础上，添加以下 `else` 条件：

```csharp
else
{
    services.AddWebOptimizer(options =>
    {
        options.MinifyCssFiles(); //压缩所有 CSS 文件
        //options.MinifyJsFiles(); //压缩所有 JS 文件
        options.MinifyJsFiles("js/site.js");
        options.AddJavaScriptBundle("js/validations/validationCode.js",
            "js/validations/**/*.js");
        //options.AddJavaScriptBundle("js/validations/validationCode.js",
        //    "js/validations/validators.js",
        //    "js/validations/errorFormatting.js");
    });
}
```

上述代码首先压缩了应用程序中的所有 CSS 文件。下一行（已被注释）展示了如何压缩所有 JavaScript 文件。它被注释掉是因为稍后代码中会进行打包操作。再下一行压缩了 `js/site.js` 文件（`wwwroot` 目录是隐含的）。打包后的文件也会被压缩。最后一行未注释的代码创建了一个包含 `wwwroot/js` 目录下所有 JavaScript 文件的包。最后一行（已注释）通过显式命名每个文件实现了相同的功能。
需要注意的是，压缩和打包后的文件实际上并不存在于磁盘上，而是被放入缓存中。打包后的文件也是如此。当更新视图以添加链接时，Visual Studio 会提示打包后的文件不存在。不用担心，它仍然可以正常渲染。

## 更新 _ViewImports.cshtml

最后一步是将 WebOptimizer 标签助手添加到系统中，其功能与本章前面介绍的 `asp-append-version` 标签助手相同，但会自动应用于所有打包和压缩的文件。将 `_ViewImports.cshtml` 文件更新为以下内容：

```cshtml
@using SpyStore.Mvc
@using SpyStore.Mvc.Models
@using SpyStore.Models.Entities
@using SpyStore.Models.ViewModels
@using SpyStore.Mvc.Models.ViewModels
@using System.Collections.Generic
@using Microsoft.AspNetCore.Mvc.Rendering
@addTagHelper *, WebOptimizer.Core
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
@addTagHelper *, SpyStore.Mvc
```

## 更新 _ValidationScriptsPartial.cshtml 视图

加载相关 JavaScript 文件的一种常见机制是将它们放入一个视图中，作为分部视图加载。打开 `Shared` 目录中名为 `_ValidationScriptsPartial.cshtml` 的视图。脚本标签当前引用了初始模板中的旧 `/dist` 文件夹。通过移除路径中的 `/dist` 部分来更新每个标签。第二个更改是将验证脚本（非压缩或打包版本）放入“Development”环境标签助手中，并将打包和压缩后的版本放入非开发环境标签助手中。整个文件如代码清单 8-3 所示。

```
代码清单 8-3
_ValidationScriptsPartial.cshtml 文件
```

现在，任何需要添加验证脚本的视图只需在标记中添加以下内容：

```cshtml
@section Scripts {
    @{
        await Html.RenderPartialAsync("_ValidationScriptsPartial");
    }
}
```

## 更新 _Layout.cshtml 视图

接下来需要更新脚本和链接引用的地方是 `_Layout.cshtml` 视图。打开此文件，并将文件顶部和底部的环境标签助手替换为代码清单 8-4 中的代码。请注意，`Site.Css` 和 `Site.JS` 文件位于标签助手之外，因为 WebOptimizer 负责处理压缩。

```
代码清单 8-4
文件顶部和底部的环境标签助手
```

# 布局视图和登录视图

现在是时候为应用程序添加（或更新）其余视图了。所有完成的视图都在 GitHub 仓库的 Chapter 8 文件夹中，因此，如果你不想手动输入所有标记，可以在阅读本章剩余部分时随意从那里复制。

> **注意**
> 如前所述，关于使用 MVC 模式的 ASP.NET Core Web 应用程序的两章是以串行、自下而上的方式布局的。我并不是建议你应该这样开发 ASP.NET Core 应用程序；只是对我来说，这是教授这些概念最清晰的方式，而不是在不同主题之间跳转。

## 应用程序的图像和 CSS

为了充分体验应用程序的外观和感觉，请从 Chapter 8 SpyStore.Mvc 项目的 `wwwroot\css` 文件夹复制 `site.css` 文件，并从 `wwwroot\images` 文件夹复制图像。没有这些文件，网站也能运行，所以如果你无法访问它们，仍然可以继续。

## 布局视图

`_Layout.cshtml` 视图是此应用程序中所有视图的基础布局。页面标题由 `ViewData` 设置，`ViewData` 由包含的视图提供。`head` 部分使用环境标签助手来选择加载哪个版本的 CSS 文件以及是否使用内容分发网络。这些标签及其内容已在“WebOptimizer”部分更新。

`body` 部分以 `header` 开始，它构建了 Bootstrap 导航系统。视图组件在 Bootstrap `navbar` 内部使用，作为标签助手加载（查找粗体文本）。`navbar` 的这一部分在较小的视口中创建了“汉堡菜单”。`header` 还加载了 `LoginView.cshtml`（接下来创建）作为分部视图。将现有的 … 标记替换为代码清单 8-5 中的标记。

```
SPY STORE
CATEGORIES
```

# Privacy

## 代码清单 8-5

### 布局页面的页眉部分

```
注释掉（或删除）渲染 `_CookieConsentPartial` 的行，因为本书不涉及 GDPR：
```

```
@**
```

布局的下一部分创建了页面容器，所有视图都将渲染到其中（注意粗体显示的 `@RenderBody` 方法）。将 `_CookieConsentPartial` 之后的 `div` 标签替换为代码清单 8-6 中显示的标记。

```
Privacy

@RenderBody()
```

## 代码清单 8-6

### 布局页面的主体部分

`footer` 部分使用电子邮件标签助手来渲染电子邮件链接，如代码清单 8-7 所示。

```
&copy; 2019 - SpyStore.Hol.Mvc - Privacy
```

## 代码清单 8-7

### 布局页面的页脚

在 JavaScript 环境标签助手之后，最终代码（来自原始模板）创建了可选的 `scripts` 部分，并关闭了 `body` 和 `html` 标签：

```
@RenderSection("scripts", required: false)
```

## LoginView 分部视图

布局的最后一部分是 `Login` 分部视图。虽然系统中没有内置任何真正的安全机制，但此分部视图负责提供对购物车和订单历史页面以及搜索表单的访问。购物车和订单历史页面通过锚点标签助手访问，而搜索文本框则包含在一个 HTML 表单中，并提交给控制器，这解释了 `Search` 操作方法上的 `HttpPost` 属性。

在 `Shared` 文件夹中添加一个名为 `LoginView.cshtml` 的新视图。清除现有内容，并将其替换为代码清单 8-8。

```
Hello Super Spy

Cart

LOGIN

Orders

SEARCH

Search
```

## 代码清单 8-8

### 登录分部视图

至此，应用程序的布局部分完成；下一节将创建主页视图，即 `ProductList` 视图。

## 产品视图

`ProductsList` 视图负责显示产品列表页面以及显示 `Search Action` 方法的结果。

### ProductList 视图

在 `Views` 文件夹下新建一个名为 `Products` 的文件夹，然后在该文件夹中添加一个名为 `ProductList.cshtml` 的新视图，并清空原有内容，替换为清单 8-9 中所示的标记和 Razor 代码。

```
@model IList

@{

ViewData["Title"] = ViewBag.Title;

}

@if (ViewBag.Featured != true)

{

查看特色产品 &raquo;

}

@ViewBag.Header

@for (int x = 0; x < Model.Count; x++)

{

var item = Model[x];

@await Html.PartialAsync("DisplayTemplates/ProductViewModel", item)

}
```

## 清单 8-9

### ProductList 视图

如果 `ViewBag.Featured` 属性（在生成此视图的操作方法中设置）为 `false`，则视图会渲染“查看特色产品”链接（样式化为按钮）。然后，视图会遍历记录，并使用 `ProductViewModel` 显示模板。

### ProductViewModel 显示模板

在 `Views\Products` 文件夹中新建一个名为 `DisplayTemplates` 的文件夹。在 `DisplayTemplates` 文件夹中创建一个名为 `ProductViewModel.cshtml` 的新文件。清空模板中的任何代码，并添加以下标记：

```
@model SpyStore.Mvc.Models.ViewModels.ProductViewModel

@Html.DisplayFor(x => x.CurrentPrice)

@Html.DisplayFor(x => x.Details.ModelName)

型号：

@Html.DisplayFor(x => x.Details.ModelNumber)

@if (ViewBag.ShowCategory)

{

@Model.CategoryName

}

加入购物车
```

## 清单 8-10

### ProductViewModel 显示模板

此模板以卡片形式显示产品的一般信息，并包含指向产品详情/加入购物车页面以及类别的链接。

## 运行 SpyStore 应用程序

现在布局和 `ProductList` 视图已经完成，您可以运行该应用程序了。为了运行 `SpyStore.Mvc` 应用程序，必须运行 `SpyStore.Service`。如果您按照本文操作，并为服务和数据访问层使用了 Docker，那么运行服务只需在与 `docker-compose.yml` 文件相同的目录中打开命令提示符，并输入以下命令：

```
docker-compose up
```

如果您没有使用 Docker，则在 `SpyStore.Service` 项目目录中打开命令提示符，并输入

```
dotnet run
```

服务启动并运行后，在 Visual Studio 中按 `F5`（将 `SpyStore.Mvc` 设为启动项目），或者在 `SpyStore.Mvc` 项目目录中打开命令窗口，再次输入

```
dotnet run
```

虽然产品列表页面都能正常工作，但“加入购物车”、“购物车”和“订单”页面尚未实现视图。接下来您将添加这些视图。

## 加入购物车视图

有两个用于将产品添加到购物车的视图。`AddToCart.cshtml` 视图是 `AddToCartViewModel.cshtml` 详细视图的包装器。这两个视图的组合也兼作产品详情视图。

### 加入购物车视图

在 `Views\Shared` 目录中添加一个名为 `AddToCart.cshtml` 的新视图。清空模板代码，并添加如清单 8-11 所示的标记。

```
@model SpyStore.Mvc.Models.ViewModels.AddToCartViewModel

@{

ViewData["Title"] = @ViewBag.Title;

}

@ViewBag.Header

@Html.EditorForModel()

@{

if (ViewBag.CameFromProducts != null && ViewBag.CameFromProducts)

{

返回列表

}

}

@section Scripts {

@{

}

}
```

## 清单 8-11

### 加入购物车视图

代码首先将视图强类型化为 `AddToCartViewModel` 类。设置标题并为页面添加页眉后，视图使用 `Form` 标签帮助器构建用于将 `Product` 添加到购物车的输入表单。在表单内部，`Html.EditorForModel` HTML 帮助器渲染 `AddToCartViewModel.cshtml` 模板（稍后展示）。这是以下代码行的快捷方式：

```
@Html.EditorFor(model=>model)
```

如果用户来自“产品”或“购物车”页面，则 `ViewBag.CameFromProducts` 值为 `true`，并提供“返回列表”链接。否则，该链接将被隐藏。最后的代码块添加了验证脚本。

### AddToCartViewModel 编辑器模板

在 `Views\Shared\EditorTemplates` 文件夹中添加一个名为 `AddToCartViewModel.cshtml` 的新文件。清空模板代码，并添加清单 8-12 中所示的标记。

```
@model SpyStore.Mvc.Models.ViewModels.AddToCartViewModel

@if (Model.Quantity == 0)

{

Model.Quantity = 1;

}

@Html.DisplayFor(x => x.ModelName)

产品图片

价格：

@Html.DisplayFor(x => x.CurrentPrice)

仅剩 @Html.DisplayFor(x => x.UnitsInStock) 件。

@Html.DisplayFor(x => x.Description)

型号：

@Html.DisplayFor(x => x.ModelNumber)

类别：

@Model.CategoryName

数量：

加入购物车

document.write('<a href="@Url.Action("Index", "Cart")">返回</a>');
```

## 清单 8-12

### 加入购物车视图显示模板

此视图利用本章前面讨论的许多标签帮助器，为包装此视图的 `AddToCart` 视图中的 HTML 表单构建数据。

## 购物车视图

在 `Views` 文件夹下创建一个名为 `Cart` 的新文件夹。此文件夹将存放 `CartController` 操作方法对应的视图。

### Index 视图

`Index` 视图列出当前 `Customer` 购物车中的所有商品。在 `Cart` 文件夹中添加一个名为 `Index.cshtml` 的新视图，清空现有代码，并添加清单 8-13 中所示的标记。这是视图的 HTML 和 Razor 代码。JavaScript 将在后面介绍。

# 购物车视图实现

## 购物车 Index 视图

```razor
@using SpyStore.Mvc.Models.ViewModels

@model SpyStore.Mvc.Models.ViewModels.CartViewModel

@{

    ViewData["Title"] = "Index";

    var cartTotal = 0M;

}

@ViewBag.Header

产品

价格

数量

库存

总计

@for (var x = 0; x < Model.CartRecords.Count; x++)

{

    @Html.DisplayFor(model => Model.CartRecords[x].ModelName)

    @Html.DisplayFor(model => Model.CartRecords[x].CategoryName)

    @Html.DisplayFor(model => Model.CartRecords[x].Description)

    @Html.DisplayFor(model => Model.CartRecords[x].CurrentPrice)

    @Html.EditorFor(model => Model.CartRecords[x].Quantity)

    @Html.DisplayFor(model => Model.CartRecords[x].UnitsInStock)

    cartTotal += Model.CartRecords[x].LineItemTotal;

    @Html.DisplayFor(model => Model.CartRecords[x].LineItemTotal)

}

&nbsp;

&nbsp;

&nbsp;

&nbsp;

@Html.FormatValue(cartTotal, "{0:C2}")

结算
```

清单 8-13 购物车 Index 视图 Razor 和 HTML

顶部的 Razor 代码块创建了一个变量来保存购物车总价，并设置了页面标题。在构建表格和表头的标准布局标记之后，下一个 Razor 代码块遍历 `CartViewModel` 中的 `CartRecords`。对于每条记录，`cartTotal` 变量会更新 `LineItemTotal`，然后使用 `Update.cshtml` 分部视图渲染 `CartRecord`。渲染完所有记录后，显示 `cartTotal`。最后的标记块使用 Form 标签帮助器渲染表单，以执行 `CartController` 上的 `Buy` 操作。

在结束的 `div` 标签之后，将以下 Razor 和 JavaScript 添加到 `Scripts` 部分，如清单 8-14 所示。

## JavaScript 代码

```javascript
@section Scripts

{

    function updateCart(form, url, id) {

        "option strict";

        var quantity = form.elements["Quantity"].value;

        var timeStamp = form.elements["TimeStamp"].value;

        var productId = form.elements["ProductId"].value;

        var customerId = form.elements["CustomerId"].value;

        var unitsInStock = form.elements["UnitsInStock"].value;

        var token =

            $('input[name="__RequestVerificationToken"]', form).val();

        var myData = { TimeStamp: timeStamp, Quantity: quantity,

            ProductId:productId, CustomerId: customerId,

            UnitsInStock:unitsInStock };

        var dataWithAntiforgeryToken =

            $.extend(myData, { '__RequestVerificationToken': token });

        $.ajax({

            url: url,

            type: "POST",

            data: dataWithAntiforgeryToken,

            success: function(data) {

                $("#row_" + id).replaceWith(data);

            },

            error: function(jqXHR, exception) {

                alert('发生错误：请重新加载页面并重试。');

            }

        })

        .done(updateCartPrice);

    }

    function getSum(total, num) {

        "use strict";

        return total + Math.round(num.innerText * 100) / 100;

    }

    function updateCartPrice() {

        "use strict";

        var list = $('span[id^="rawTotal"]');

        var total = $.makeArray(list).reduce(getSum, 0);

        $('#CartTotal')[0].innerText =

            '$' + parseFloat(total).toFixed(2).toString().replace(/(\d)(?=(\d\d\d)+(?!\d))/g, "$1,");

    }

    $(function() {

        updateCartPrice();

    });

}
```

清单 8-14 购物车 Index 视图 JavaScript

第一个 Razor 代码块加载了验证脚本。接下来的 JavaScript 代码块设置了用于 Ajax 回调服务器的事件处理程序。该回调由 `CartRecordViewModel.cshtml` 编辑器模板中的“更新购物车”链接触发。如果调用成功，整行将被替换为从 Update 操作方法返回的部分视图。如果调用失败，错误函数会指示用户重新加载页面。`done` 方法会在 Ajax 调用完成后（无论成功或失败）更新购物车。

`getSum` 方法是一个 reduce 函数，它遍历数组并返回所有元素的总和。在处理 JavaScript 中的货币时，建议使用 `Math.Round` 函数（同时乘以 100 再除以 100），以防止已知的舍入问题。`updateCartPrice` 方法获取所有行项目总价元素，将元素列表转换为真正的数组，然后使用 `getSum` 方法执行 `reduce` 函数。该方法的最后一行利用了一个 JavaScript 技巧，将数字正确格式化为美元货币。

## 更新部分视图

更新部分视图在 Index 视图上渲染每个单独的购物车记录，并调用 EditorTemplate。在 `Views\Cart` 文件夹中添加一个名为 `Update.cshtml` 的新视图，清空内容，并添加清单 8-15 中所示的标记。

```razor
@model SpyStore.Mvc.Models.ViewModels.CartRecordViewModel

@Html.DisplayFor(model => model.ModelName)

@Html.DisplayFor(model => model.CategoryName)

@Html.DisplayFor(model => model.Description)

@Html.DisplayFor(model => model.CurrentPrice)

@Html.EditorForModel()

@Html.DisplayFor(model => model.UnitsInStock)

@Model.LineItemTotal

@Html.DisplayFor(model => model.LineItemTotal)
```

清单 8-15 更新购物车部分视图（购物车索引视图）

每个表格行都根据 `CartRecordViewModel` 的 `Id` 被赋予一个唯一的名称，以便 Ajax 函数确切知道要替换什么。`CartRecord` 由 `CartRecordViewModel.cshtml` 编辑器模板渲染。

## 购物车记录视图模型编辑器模板

`CartController` 有一个编辑器模板，用于显示 `Quantity` 以及 `Update` 和 `Remove` 命令。在 `Views\Cart` 文件夹中创建一个名为 `EditorTemplates` 的新文件夹。在此文件夹中添加一个名为 `CartRecordViewModel.cshtml` 的新视图。清空现有标记，并添加清单 8-16 中所示的标记。

```razor
@using Newtonsoft.Json

@model CartRecordViewModel

@{

    var formName = "updateCartForm" + Model.Id;

    var ts = JsonConvert.SerializeObject(Model.TimeStamp).Replace("\"","");

}

<form asp-action="Update" asp-controller="Cart" asp-route-id="@Model.Id" name="@formName" method="post">

    <input type="hidden" name="timeStamp" value="@ts" />

    <label asp-for="Quantity"></label>

    <input asp-for="Quantity" />

    <button type="submit">更新</button>

</form>

<form asp-action="Remove" asp-controller="Cart" asp-route-id="@Model.Id" method="post">

    <input type="hidden" name="timeStamp" value="@ts" />

    <button type="submit">移除</button>

</form>
```

清单 8-16

# 购物车记录视图模型编辑器模板

该视图首先将 `TimeStamp` `byte[]` 序列化为字符串。虽然 ASP.NET Core 模型绑定可以处理 `byte[]` 的序列化和反序列化，但 Ajax 并不可靠。为了解决这个问题，视图将 `byte[]` 转换为字符串，而操作方法中的模型绑定则将字符串反序列化为 `byte[]`。

所有标记都包裹在一个 `nocache` 标签助手中，以辅助 Ajax 更新。然后，视图使用表单标签助手创建两个不同的表单，第一个用于更新 `Quantity`，第二个用于完全移除 `CartRecord`。由于 `byte[]` 的 Ajax 问题，两个 `TimeStamp` 隐藏输入元素没有使用输入标签助手，而是使用简单的 HTML 标签，其值为 Razor 变量。每个表单中各有一个：

```html
<input type="hidden" name="timeStamp" value="@ts" />
```

# 订单和订单详情视图

`OrdersController` 视图负责为当前登录的 `Customer` 显示 `Orders` 和 `OrderDetails`。在 `Views` 文件夹下创建一个名为 `Orders` 的新文件夹。

## 索引视图

Index 视图列出了 `Orders` 的顶层信息。在 `Views\Orders` 文件夹中添加一个名为 `Index.cshtml` 的新视图。清空模板代码，并将其替换为清单 8-17 中所示的代码。

```razor
@model IList<SpyStore.Models.ViewModels.OrderViewModel>

@ViewBag.Header

@for (int x = 0; x < Model.Count; x++)
{
    var item = Model[x];
    <tr>
        <td>
            @Html.DisplayFor(model => item.Id)
        </td>
        <td>
            @Html.DisplayFor(model => item.OrderDate)
        </td>
        <td>
            @Html.DisplayFor(model => item.ShipDate)
        </td>
        <td>
            @Html.DisplayFor(model => item.OrderTotal)
        </td>
        <td>
            @Html.ActionLink("订单详情", "Details", new { id = item.Id })
        </td>
    </tr>
}
```

清单 8-17 订单索引视图

该视图创建一个 HTML 表格，然后遍历记录以显示客户的订单历史。

## 详情视图

Details 视图显示订单中的各个商品。在 `Views\Orders` 文件夹中添加一个名为 `Details.cshtml` 的新视图。清空现有代码，并将其替换为清单 8-18 中所示的标记和代码。此视图也使用了 Email 视图组件。

```razor
@model OrderWithDetailsAndProductInfo
@{
    ViewData["Title"] = "详情";
}

@ViewBag.Header

<div>
    <h4>订单日期：</h4>
    @Html.DisplayFor(model => model.OrderDate)
</div>
<div>
    <h4>发货日期：</h4>
    @Html.DisplayFor(model => model.ShipDate)
</div>
<div>
    <h4>账单地址：</h4>
    <p>
        张三<br />
        123 州街<br />
        任意市, UT 55555<br />
        电话：(123) 456-7890
    </p>
</div>
<div>
    <h4>送货地址：</h4>
    <p>
        张三<br />
        123 州街<br />
        任意市, UT 55555<br />
        电话：(123) 456-7890
    </p>
</div>

<table>
    <thead>
        <tr>
            <th>产品</th>
            <th>价格</th>
            <th>数量</th>
            <th>总计</th>
        </tr>
    </thead>
    <tbody>
        @for (int x = 0; x < Model.OrderDetails.Count; x++)
        {
            var item = Model.OrderDetails[x];
            <tr>
                <td>
                    @Html.DisplayFor(model => item.ModelName)
                    <br />
                    @Html.DisplayFor(model => item.Description)
                </td>
                <td>
                    @Html.DisplayFor(model => item.UnitCost)
                </td>
                <td>
                    @Html.DisplayFor(model => item.Quantity)
                </td>
                <td>
                    @Html.DisplayFor(model => item.LineItemTotal)
                </td>
            </tr>
        }
    </tbody>
</table>

<div>
    <h4>订单总计：</h4>
    @Html.DisplayFor(model => model.OrderTotal)
</div>
<div>
    @Html.ActionLink("返回订单历史", "Index")
</div>
```

清单 8-18 订单详情视图

# 总结

本章涵盖了 SpyService.Mvc Web 应用程序的 UI 组件。在奠定了 ASP.NET Core 中视图工作原理的基础之后，我们继续介绍了标签助手和视图组件，这是 ASP.NET Core 中的两个新特性。接下来的两个部分涵盖了管理项目中的客户端库以及这些库的捆绑和压缩。最后一部分更新和/或添加了 SpyStore MVC 应用程序的其余视图。至此，本书的 .NET Core 部分结束。下一部分将向您介绍 TypeScript、JavaScript 构建工具，以及如何使用 Angular 和 React 构建 SpyStore Web 应用程序。

## 第二部分 客户端工具和 JavaScript 框架

### 9. JavaScript 应用程序工具

自互联网诞生以来，网站一直基于两个组件：服务器和客户端。虽然服务器端一直由众多框架和语言管理，但客户端一直由 JavaScript 主导。2009 年，Node.js (`http://nodejs.org`) 被编写为一个框架，用于使用 JavaScript 创建 I/O 优化的应用程序（如 Web 服务器），并由 Google 的 V8 JavaScript 引擎执行。Node.js 及其附带的包管理器 NPM（Node 包管理器）的发布，创造了一种在桌面和服务器上使用 JavaScript 的机制，提升了命令行工具在 Web 开发领域的普及度，同时也为开源软件（OSS）开发者向社区分发代码提供了一个急需的渠道。本章重点介绍其中一些工具的基本使用技巧，旨在帮助读者熟悉将在本书其余部分使用的工具。

#### 我们将介绍哪些工具？

如前所述，已经有许多为 Web 开发创建的工具。涵盖所有工具将是徒劳的。就本章而言，仅介绍之后会用到的工具。这并非旨在贬低任何未提及的工具。有许多优秀的工具，建议在为项目选择框架和工具做出重大决策时进行进一步研究。本章的其余部分将重点介绍以下工具：

*   Node.JS: (`http://nodejs.org`) 一个跨平台运行时环境，用于执行服务器端 JavaScript。
*   Gulp: (`http://gulpjs.com`) 一个基于 Node.js 构建的流式构建系统，可对代码文件执行任务。
*   SystemJS: (`https://github.com/systemjs/systemjs`) 一个模块加载器，在浏览器中提供 shim 以重写并启用模块加载功能。
*   WebPack: (`https://webpack.github.io/`) 一个构建时的模块加载器和打包器，可将你的应用程序文件合并为物理包，包含强大的配置机制，并为支持越来越多文件类型打包技术的加载器提供生态系统。
*   Parcel JS: (`https://parceljs.org/`) 一个模块加载器和打包器，其开发者体验与众不同。它速度极快，允许开发者以零配置快速上手并运行。

#### Node.js

Node.js 是本章的核心；讨论的其他工具都依赖于它。Node.js 是一个跨平台运行时环境，利用 Chrome V8 JavaScript 解释器的能力，在服务器或桌面机器上执行 JavaScript 代码。自发布以来，诸如 Web 服务器、服务主机、自动化测试运行器以及众多 Web 开发工具等都使用它创建。此外，Node.js 附带的包管理器 NPM 为开发者提供了一种分发和消费代码模块的方式，并极大地提高了他们的开发效率。

本书介绍了以下两种安装 Node.js 的方式：

1.  使用可下载的安装程序文件手动安装。
2.  使用命令行驱动的 Chocolatey 包管理器为 Windows 安装。

你只需使用其中一种机制即可让 Node.js 正常工作。请随意跳转到相应的章节，并在你的机器设置完成后继续阅读“Node 入门”部分。鉴于本书侧重于 Visual Studio，不涵盖使用 Mac 的安装。后续的许多说明与 Mac 类似，但如果你使用 Mac 作为主要机器，建议查阅在线文档。

##### 手动安装 Node.js

安装 Node.js 有多种不同的方式。安装 Node.js 的主要机制是遵循 Node.js 网站下载页面（如图 9-1 所示）上的说明，网址为 (`https://nodejs.org/en/download`)。在那里，你可以下载并运行安装程序，它将引导你完成安装步骤。

![../images/416920_2_En_9_Chapter/416920_2_En_9_Fig1_HTML.jpg](img/416920_2_En_9_Fig1_HTML.jpg)

图 9-1 Node.js 下载页面

安装完成后，你的机器上应该会有 `node` 命令。要测试这一点，请打开命令提示符并输入 `node -v`。如果该命令返回版本号，你可以继续阅读“Node 入门”部分。否则，请通过检查你的 Program Files 目录或 PATH 变量来验证安装。重启计算机或命令窗口进程通常可以解决此问题。

##### 使用 Chocolatey 包管理器安装 Node

除了可下载的安装程序外，用户还可以通过命令行驱动的包管理器安装 Node.js。这在其他平台上很常见，但一些 Windows 用户可能不知道可以使用名为 Chocolatey 的工具来实现这一点，该工具可在 `http://chocolatey.org/` 获取。

为了使用此技术安装 node，你首先需要安装 chocolatey。他们网站上的说明非常简单，只需将以下命令粘贴到管理员命令提示符中，chocolatey 即可使用：

```
@powershell -NoProfile -ExecutionPolicy Bypass -Command "iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))" && SET PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin
```

安装 chocolatey 后，输入以下命令，它应该会安装 node.js 并使其立即可在命令行中使用。一旦 Chocolatey 完成 node.js 的安装，你就可以继续阅读“Node 入门”部分：

```
choco install nodejs
```

##### 设置 Visual Studio 以使用最新版本的 Node

自 Visual Studio 2015 发布以来，该产品已附带其自己的 Node.js 版本以及其他基于命令行的 Web 工具。这对于希望安装 Visual Studio 并自动利用这些工具的用户非常有用。不幸的是，Visual Studio 安装的 Node.js 版本可能不是最新版本。这可能会导致一些问题，特别是在代码使用了依赖于 ECMAScript 6 的功能的情况下，而 ECMAScript 6 直到 Node.js v4 才得到支持（在本书出版时，Visual Studio 附带的是 Node.js v0.10.31，是的，Node.js 的版本从 v0.XX 跳到了 v4）。

要确定 Visual Studio 附带的 Node.js 版本，请打开命令提示符并导航到以下位置：

```
C:\Program Files (x86)\Microsoft Visual Studio\2019\Professional\MsBuild\Microsoft\VisualStudio\NodeJs
```

在那里，在命令行上执行 `node -v` 命令。这应该会告诉你 Visual Studio 当前使用的 node 版本。

> **注意**
> 在本书编写期间，Visual Studio 任务运行器中的 gulp 脚本抛出了一个错误：“`ReferenceError: Promise is not defined`。” `Promise` 被定义为 ES6 的一部分，它仅适用于 Node.js v4 或更高版本。使用这些 ES6 功能的项目必须确保 Visual Studio 使用的是最新版本的 Node.js。

Mads Kristensen 有一篇博客文章^(³) 深入描述了这个问题。让 Visual Studio 使用最新版本 Node.js 的最简单解决方案是使用前面描述的机制之一在你的机器上安装 Node.js。这应该会将 `node` 命令的引用作为 `PATH` 环境变量的一部分包含在内。然后，在 Visual Studio 中，依次进入“工具” ➤ “选项” ➤ “项目和解决方案” ➤ “Web 包管理” ➤ “外部 Web 工具”，你可以调整路径的优先级，使全局 `PATH` 引用的优先级高于捆绑版 node 所在的路径。图 9-2 显示了这些路径的正确设置，以确保 Visual Studio 和你的命令行使用相同版本的 node。

![../images/416920_2_En_9_Chapter/416920_2_En_9_Fig2_HTML.jpg](img/416920_2_En_9_Fig2_HTML.jpg)

**图 9-2**
Visual Studio 外部 Web 工具（即 NPM、Bower、Gulp 等）的选项

## Node.js 入门

现在 Node.js 已安装，你可以在桌面上自由运行 JavaScript 代码。与任何入门教程一样，练习创建一个基本的 Hello World 应用程序。首先，创建一个新目录。在此新目录中，创建一个名为 `app.js` 的新文件。在此文件中，输入以下代码：

```javascript
console.log("Hello World");
```

这段代码看起来应该非常类似于你在浏览器中编写用于记录某些内容的代码，这是因为它只是 JavaScript 代码。保存包含上述代码的 `app.js` 文件后，打开命令提示符并导航到新目录，然后运行 `node app.js`。你应该会看到与图 9-3 中相同的输出。

![../images/416920_2_En_9_Chapter/416920_2_En_9_Fig3_HTML.jpg](img/416920_2_En_9_Fig3_HTML.jpg)

**图 9-3**
Hello World 示例项目的 Node.js 结果

> **注意**
> Visual Studio Code 为 Node.js 提供了出色的跨平台开发和调试体验。虽然本书主要关注 Visual Studio 2019，但如果你安装了 Visual Studio Code，也可以打开之前的示例并顺利运行。只需打开文件夹，加载完成后，按 F5 即可运行应用程序。首次运行项目时，系统会提示你配置启动设置。选择 `Node.js` 作为调试环境，然后点击“确定”确认。

Node.js 的一大优势在于，任何 JavaScript 语法在此同样适用。你可以在 `app.js` 文件中尝试其他代码。你也可以直接在命令行中输入 `node` 进入 REPL（读取-求值-输出-循环）模式，直接与 Node 交互。顾名思义，该模式会读取提示符中的代码，对其执行 JavaScript 的 `eval` 命令，将结果输出到输出窗口，然后循环或重复执行。

## NPM 简介

虽然 JavaScript 本身非常强大，但 Node.js 的许多强大功能来自于你可以包含在项目中的模块。为了在应用程序中管理这些模块，Node.js 使用了一个配套工具，称为 Node 包管理器，简称 NPM。NPM 是作为 Node.js 的一部分安装的，因此如果你已经安装了 Node.js，应该就可以直接使用。

在接下来的示例中，我们将使用 NPM 引入一个名为 `request` 的模块，该模块可以读取网络请求的内容。然后，我们将在代码中使用该模块来读取来自 Web 服务器的结果。首先，返回命令提示符，并导航到项目目录。在此目录中，输入以下命令：

```bash
npm install request
```

此命令会访问 npm 注册表，并搜索 `request` 模块。如果找到该模块，它会将其安装到 `node_modules` 文件夹中，读取包描述文件，然后继续安装其所有依赖项。此过程会重复进行，直到所有包及其依赖项都解析完毕。

默认情况下，NPM 会将模块安装到 `node_modules` 文件夹中。该文件夹包含一个模块依赖项的层次结构。图 9-4 显示了安装 `request` 后的文件夹结构。

![../images/416920_2_En_9_Chapter/416920_2_En_9_Fig4_HTML.jpg](img/416920_2_En_9_Fig4_HTML.jpg)

**图 9-4**
Node 模块文件夹，左侧文件夹树中显示了包的层次结构

添加 `request` 模块后，就可以使用 `require('request')` 函数在代码中调用它。`require` 命令用于加载模块，本章后面会详细介绍。打开 `app.js` 文件，将你的 Hello World 代码替换为以下代码，然后保存文件：

```javascript
var request = require('request');

request('http://www.npmjs.com', function (error, response, body) {
    if (!error && response.statusCode == 200) {
        console.log(body)
    }
})
```

回到项目目录的命令提示符，再次输入命令 `node app.js`。这将访问 [`www.npmjs.com`](http://www.npmjs.com) 网站并下载 HTML。然后，在回调函数中，代码会检查响应并将 HTML 输出到命令窗口。

## 保存项目依赖项

虽然前面的示例在当前机器上运行良好，但尚未设置好在其他机器上运行。出于多种原因，包括文件大小和许可问题，不建议存储和传输实际的 `node_modules` 文件夹。在前面的示例中，`request` 的依赖项已安装到 `node_modules` 文件夹中，但并未存储该安装的记录。因此，如果在另一台机器上打开该项目，尝试加载所需模块时会收到错误。用户期望在下载项目时恢复包，但依赖项必须存储在包清单中，以便 NPM 知道要安装什么。

> **注意**
> 在 GitHub 上创建项目时，JavaScript 项目的默认 `.gitignore` 文件会忽略 `node_modules` 文件夹。这意味着，如果你从网上下载一个 JavaScript 项目，或者其他人下载你的代码，首要步骤之一就是使用 `npm install` 命令恢复项目所需的所有 `node_modules`（即依赖项）。

这就是 `package.json` 文件发挥作用的地方。`package.json` 是任何 Node.js 应用程序的应用程序清单。此文件包含有关项目的许多重要详细信息，包括存在哪些依赖项。`package.json` 文件本质上只是一个文本文件，可以手动创建，但通常更简单的方法是在目录中打开命令提示符并调用以下命令：

```bash
npm init
```

此命令将引导你完成一个向导，询问如何填充 `package.json` 文件。要选择默认值，只需不断按回车键，直到没有更多问题为止。在项目文件夹上运行 `npm init` 后，`npm` 会创建一个 `package.json` 文件，其内容类似于图 9-5。

![../images/416920_2_En_9_Chapter/416920_2_En_9_Fig5_HTML.jpg](img/416920_2_En_9_Fig5_HTML.jpg)

**图 9-5**
`npm init` 后的默认 `package.json`

现在 `package.json` 文件已设置好，它可以用来跟踪项目的依赖项。依赖项可以手动添加到 `package.json` 中，也可以通过 `npm` 的安装或链接命令添加。既然 `package.json` 文件已存在，请重新安装 `request` 包，不过这次使用 `--save` 标志进行安装：

```bash
npm install request --save
```

运行此命令将更新你的 `package.json`，并添加类似于以下内容：

```json
"dependencies": {
    "request": "².88.0"
},
```

# npm 依赖项与包管理

默认情况下，`npm` 将依赖项版本号存储为当前包版本或任何兼容版本。这由包版本号上的 `^` 符号表示。版本号采用 `semver` 格式管理，`semver` 代表语义化版本控制。完整的格式列表可在 [`https://github.com/npm/node-semver`](https://github.com/npm/node-semver) 找到。

一旦项目的依赖项配置完毕，你就可以分发源代码，而无需包含包依赖文件的额外臃肿内容。当项目被下载或 `node_modules` 文件夹被删除时，代码将无法运行，需要恢复这些包。要恢复项目的包，只需运行以下命令：

```
npm install
```

这个不带任何包名称参数的 `npm install` 命令会读取 `package.json`，并安装所有列为依赖项的包。

## 可执行包

除了可供项目使用的包之外，`NPM` 还可用于安装打包的可执行文件。这些可执行文件会像其他包一样安装到 `node_modules` 目录中。除了模块之外，还会在 `node_modules\.bin` 目录下创建一个 `.cmd` 脚本。

为了实际演示，让我们安装一个很棒的包，它可以将任何目录变成一个 Web 服务器。与其他包一样，首先需要安装它。要安装该包，请打开项目目录的命令行并输入以下命令：

```
npm install http-server
```

现在这个包已安装，查看一下 `node_modules` 目录（图 9-6）；注意会创建一个 `.bin` 目录，在该目录内，有一个 `http-service.cmd` 脚本。

![../images/416920_2_En_9_Chapter/416920_2_En_9_Fig6_HTML.jpg](img/416920_2_En_9_Fig6_HTML.jpg)

**图 9-6**
包含可执行包的 `node_modules` 目录

要运行该命令，请在项目目录的命令行中输入以下内容：

```
.\node_modules\.bin\http-server -o
```

这将在项目目录下的 8080 端口启动一个服务器。通过提供 `-o` 参数，它会自动在浏览器中打开该站点，如图 9-7 所示；如果没有自动打开，你可以直接在浏览器中访问 `http://localhost:8080`。

![../images/416920_2_En_9_Chapter/416920_2_En_9_Fig7_HTML.jpg](img/416920_2_En_9_Fig7_HTML.jpg)

图 9-7
使用 `http-server` 包在浏览器中运行的 `NodeHelloWorld` 项目文件夹

### 本地安装与全局安装包

在项目中拥有可执行包可以简化开发中的许多任务，但在某些情况下，你可能希望包在系统任何位置都可访问，而不仅限于项目文件夹。幸运的是，`NPM` 提供了全局安装包的选项。`Gulp`、`SystemJS`、`Webpack` 和 `Parcel` 就是通过这种方式安装的。本质上，全局安装会将包安装到 `%UserProfile%\AppData\Roaming\npm` 路径下，该路径在安装 `Node.JS` 时已被添加到 `PATH` 环境变量中。

要全局安装上一示例中的包，请使用以下命令。`-g` 或 `--global` 参数告诉 `npm` 在机器上全局安装该包：

```
npm install http-server -g
```

本节的目的是让你了解 `Node.js` 是什么，以及如何在项目中本地管理和使用不同的包，以及在系统上全局管理它们。虽然你可以用 `Node.js` 编写一些强大的代码，但本书侧重于其他框架，你只需掌握 `Node.js` 及其工具的使用知识即可。`Node.js` 和 `NPM` 非常强大，并且每天都有新包发布，其功能也在不断扩展。本章的其余部分将重点介绍本书中将使用的其他工具。

## Gulp

与 `.NET` 和其他托管语言不同，`JavaScript` 没有编译器；没有强制要求你创建可执行文件来运行网站的步骤。尽管如此，已经创建了许多框架和工具来检查和验证 `JavaScript` 代码。这些框架和工具需要在项目代码之上执行，并以某种方式对其进行操作，以便为生产环境做好准备。这些任务通常由任务运行器处理，它定义了在构建步骤中需要对代码执行的任务。

`Gulp` ([`http://gulpjs.com`](http://gulpjs.com)) 是一个用于构建 Web 应用程序的流行任务运行器。`Gulp` 是一个基于代码而非配置的框架，它利用了内置的 `Node Stream` 功能。其网站宣称有四大核心优势：

1.  `Gulp` 易于使用，因为它使用 `JavaScript` 代码而非自定义配置文件。
2.  `Gulp` 效率高，因为它使用流，无需中间 `I/O` 写入。
3.  `Gulp` 质量高，因为它对插件强制执行标准。
4.  `Gulp` 易于学习，因为它简单。

`Gulp` 可用于多种不同的任务。以下是你在工作中可能遇到的一些任务，这些任务可以通过任务运行器（如 `Gulp`）的自动化而受益：

*   将文件从一个位置复制到另一个位置
*   将多个 `JavaScript` 文件合并为一个
*   验证 `JavaScript` 语法是否正确并符合编码规范
*   向代码文件添加版本和头信息
*   根据目录中的文件注入代码或 `HTML`
*   转译 `JavaScript` 或 `TypeScript` 代码
*   准备用于部署到包管理注册表的包
*   将 `LESS/SASS` 代码编译为 `CSS` 文件
*   压缩 `JavaScript` 和 `CSS` 代码以减小文件大小，加快下载速度
*   执行特定于框架的功能，例如将 `HTML` 模板代码包装在 `Angular` 模板指令中

有关 `Gulp` 插件的完整列表，请参阅 `Gulp` 网站，其中包含可用插件列表 ([`http://gulpjs.com/plugins`](http://gulpjs.com/plugins))。你也可以在 `npm` 库中搜索以“gulp-”开头的包。本章接下来的几节将提供在本书创建的应用程序上下文中使用 `Gulp` 的示例。在运行第一个示例之前，需要先安装 `Gulp`；下一节将介绍如何使用 `npm` 安装 `Gulp`。

### 安装 Gulp

安装 `Gulp` 以及所有相关的 `gulp` 插件，在安装好 `npm` 后非常简单。使用 `NPM`，你可以全局安装 `gulp-cli`（即 `gulp` 命令行界面），这使得该命令在你的系统上可用。打开命令提示符到任意目录，运行以下命令安装 `gulp`：

```
npm install -g gulp-cli
```

此命令将 `gulp` 命令添加到当前系统的 `PATH` 变量中。此时，如果你在某个目录中运行 `gulp` 命令，将会收到一条错误消息，提示 `gulp` 未本地安装，如图 9-8 所示。接着，你需要导航到一个名为 `HelloGulp` 的新项目目录，并使用以下命令在你的项目中安装 `gulp`：

![../images/416920_2_En_9_Chapter/416920_2_En_9_Fig8_HTML.jpg](img/416920_2_En_9_Fig8_HTML.jpg)

图 9-8
当 `gulp` 未本地安装时出现的 `gulp` 安装错误

```
npm init
npm install gulp --save
```

现在项目目录已初始化且 `gulp` 已安装，你应该能够再次运行 `gulp`。这次，应该会出现一条新消息，提示 `No gulpfile found`（未找到 `gulpfile`），如图 9-9 所示。

![../images/416920_2_En_9_Chapter/416920_2_En_9_Fig9_HTML.jpg](img/416920_2_En_9_Fig9_HTML.jpg)

图 9-9
当前目录中不存在 `gulpfile` 时出现的 `gulp` 错误

此消息意味着 `gulp` 已安装并正常工作。这自然引出了下一节内容：在 `gulpfile` 中创建你的第一个 `gulp` 任务。

### 使用 Gulp 复制文件

使用 `gulp` 执行的最基本命令之一就是复制文件。无论你是将文件从 `node_modules` 文件夹移动到 `wwwroot` 文件夹，还是将文件复制到某个输出目录，命令都是相同的。

首先，导航到你的 `HelloGulp` 文件夹，并创建一个名为 `hello.txt` 的新文本文件。该文件可以包含任何文本；它仅用于演示复制操作。接下来，你需要创建一个 `gulpfile.js` 文件，它将作为你任务的定义文件。在这个新的 `gulpfile.js` 中，粘贴以下代码：

```javascript
const { src, dest } = require('gulp');

const copy = function() {
    return src('hello.txt')
        .pipe(dest('output/'));
};

exports.copy = copy;
exports.default = copy;
```

代码的第一行从 gulp 中提取了 `src` 和 `dest` 函数，它们是核心的文件系统管理函数。随后，定义了一个函数，该函数定义了要执行的任务。在前面的示例中，任务被命名为 `copy`。该函数的返回类型被设计为 Node.js Stream 对象。Stream 非常适合此任务，因为它无需将任何中间文件写入磁盘，仅需提供一个待完成活动的定义或管道。实际的执行由任务运行器在函数返回后处理。管道中的每个活动处理输入并返回输出，这些输出将作为下一个活动的输入。在前面的示例中，初始 Stream 由 `src("hello.txt")` 调用定义。这告诉 gulp，管道的输入是 `hello.txt` 文件。然后，该文件通过 `pipe` 命令传递到管道中的下一个活动。在这个简单的任务中，管道中唯一的其他活动是将文件写入由 `dest('output/')` 命令指定的新位置。图 9-10 展示了此任务运行的一个示例。如果你运行此命令，你会注意到 `hello.txt` 文件被复制到一个名为 output 的新目录中。

![../images/416920_2_En_9_Chapter/416920_2_En_9_Fig10_HTML.jpg](img/416920_2_En_9_Fig10_HTML.jpg)

图 9-10 运行第一个 gulp 复制示例的结果

**注意**
`Grunt` (`http://gruntjs.com`) 是另一个流行的任务运行器，它基于配置语法。由于 gulp 的速度、近期在社区中的流行度以及作者的偏好，本书选择在示例中重点介绍 Gulp。鼓励读者同时评估 Gulp 和 Grunt，以更好地理解各自的优缺点。

### Gulp 中的依赖关系
通常，在构建过程中，需要按顺序执行一系列任务，并确保前一步骤已成功完成。例如，在将 SASS 代码编译为 CSS 并复制到输出目录之前，或者将依赖文件复制到参考位置之后再构建项目。幸运的是，gulp 通过提供的重载的第二个参数内置了此功能。

为了演示这一点，将扩展 `copy` 任务，使其在运行复制逻辑之前先清理或删除输出目录的内容。清理任务需要一个额外的模块 `del`，该模块需要先通过 `npm` 安装才能使用。要添加此模块，请在命令行中运行以下命令：

```
npm install del --save
```

现在，所需的 `del` 模块已安装，打开 `gulpfile` 并修改它，使其包含以下代码：

```javascript
const { src, dest, series } = require('gulp');
const del = require('del');

const clean = function() {
  return del('output/');
};

const copy = function() {
  return src('hello.txt')
    .pipe(dest('output/'));
};

exports.clean = clean;
exports.copy = copy;
exports.build = series(clean, copy);
exports.default = exports.build;
```

现在有两个需要依次调用的任务，因此设置了一个名为 `build` 的附加任务。此任务通过添加到 gulp require 部分的一个名为 `series` 的新函数来设置。当运行 `exports.build` 任务时，会先调用 `clean` 任务，然后调用 `copy` 任务。要查看此示例的实际效果，请打开命令行并运行以下命令：

```
gulp build
```

图 9-11 展示了运行此命令的输出。即使只请求了 `copy` 任务，但在执行 `copy` 任务之前，`clean` 任务作为依赖项已先完成。

![../images/416920_2_En_9_Chapter/416920_2_En_9_Fig11_HTML.jpg](img/416920_2_En_9_Fig11_HTML.jpg)

图 9-11 定义了依赖任务后运行第一个 gulp 复制示例的结果

除了按顺序运行任务，gulp 还可以并行运行任务。这使得 gulp 能够创建定义上非常复杂的构建流程。以下是创建更复杂层次结构的示例：

```javascript
exports.tree =
  series(
    TaskA,
    parallel(TaskB1, TaskB2),
    TaskC,
    parallel(
      TaskD1,
      series(TaskD2A, TaskD2B),
      TaskD3
    )
  );
```

# 模块加载器与打包工具

虽然 `default` 任务需要 `Task1` 和 `Task2`，但 Gulp 实际上会将所有子任务解析为 `TaskA` 和 `TaskB`，并确定在运行 `Task1` 之前需要先运行 `TaskA`、`TaskB` 以及 `Task2`。图 9-12 展示了此示例的实际结果，并显示了任务的执行顺序。

![../images/416920_2_En_9_Chapter/416920_2_En_9_Fig12_HTML.jpg](img/416920_2_En_9_Fig12_HTML.jpg)

图 9-12 运行包含嵌套任务的 gulp 示例的结果

> **注意**
> 使用 `gulp` 的另一个常见示例是合并，即将多个 JavaScript 或 CSS 文件合并为一个文件的过程。随着浏览器和 Web 服务器采用 HTTP2 规范，此任务正在失去相关性。因此，本书中的代码不涉及合并。有关更多信息，请参阅 [`https://http2.github.io/`](https://http2.github.io/) 上的 http2 文档。

## Visual Studio 中的任务运行器资源管理器

另一个已添加到 Visual Studio 的新工具称为任务运行器资源管理器。它位于“视图” ➤ “其他窗口” ➤ “任务运行器资源管理器”下。此工具从 `gulp` 或 `grunt` 文件中读取任务，并提供一种在 Visual Studio 中双击即可执行任务的方式。图 9-13 展示了一个示例 Web 应用程序的任务运行器资源管理器示例。

![../images/416920_2_En_9_Chapter/416920_2_En_9_Fig13_HTML.jpg](img/416920_2_En_9_Fig13_HTML.jpg)

图 9-13 来自 Visual Studio 的任务运行器资源管理器

在任务运行器资源管理器的左侧是来自 `gulpfile.js` 的任务。双击它们会在右侧打开一个新选项卡，并在该新窗口中显示任务的输出。任务运行器资源管理器提供了一项功能，允许开发者将 `gulp` 任务绑定到项目的构建操作。右键单击左侧的任务会显示“绑定”选项。在绑定下拉菜单下，有选择或取消选择与所选任务关联的绑定选项。可用的绑定选项包括“生成前”、“生成后”、“清理”和“打开项目”。

## Gulp 总结

`gulp` 任务的可能性是无限的。许多常见用例都得到了其插件社区的支持，如图 9-14 所示，并且可以在线查找，网址为 [`https://gulpjs.com/plugins/`](https://gulpjs.com/plugins/)。

![../images/416920_2_En_9_Chapter/416920_2_En_9_Fig14_HTML.jpg](img/416920_2_En_9_Fig14_HTML.jpg)

图 9-14 支持您项目的 gulp 插件文档

对于传统的 .NET 开发者来说，学习 NPM 和 Gulp 这类工具确实存在一定的学习曲线。目前的趋势似乎是创建命令行工具来执行某些逻辑，然后在这些命令行工具之上创建 UI 和扩展以改善体验。Visual Studio 团队正以快速的节奏持续添加功能，这些功能以用户友好的方式暴露了越来越多的命令行工具。目前，开发者理解命令行和前端 UI 这两个世界都很重要。

## 什么是模块

模块化是 JavaScript 的核心概念，它使我们能够构建更大、更复杂的应用程序。最新版本的 JavaScript 在加载器规范（[`https://github.com/whatwg/loader/`](https://github.com/whatwg/loader/)）中原生支持模块。遗憾的是，在本书出版时，现代浏览器尚不支持模块。因此，如果你想使用模块，就必须使用第三方模块加载器。

在模块加载器方面，我们将介绍三种选择：`SystemJS`，一种用于浏览器的在线模块加载器；`WebPack`，一种构建时预打包工具，可提前将模块合并成一个可从文件系统加载的单一文件；以及 `ParcelJS`，它也是一种构建时预打包工具，且几乎无需配置。

> **注意**
> ASP.NET 长期以来一直有一个名为 ASP.NET Bundling 的功能。这些功能作为 Visual Studio 库中名为 Bundler & Minifier 的扩展项保留在 ASP.NET Core 中，可在 [`https://marketplace.visualstudio.com/items?itemName=MadsKristensen.BundlerMinifier`](https://marketplace.visualstudio.com/items%253FitemName%253DMadsKristensen.BundlerMinifier) 获取。虽然此功能可用且能产生类似效果，但如果你手动将包中所有文件包含进来，它缺乏读取 JavaScript 并根据代码确定其所需导入项的支持。

JavaScript 中的模块是一种表示可重用代码小单元的方式。在 JavaScript 中构建大型应用程序时，模块对于可维护性至关重要。事实上，本书介绍的许多单页应用框架都基于模块。即使之前不明显，本章前面也已经使用过模块。之前任何时候使用 `require` 命令，那都是在使用模块。

为了理解这个概念，我们来看一个简单的计算器。如下代码所示，该计算器保存为 `calculator.js`，代表了将由模块加载器使用的可重用计算器代码：

```javascript
module.exports = (function() {

function Calculator() {}

Calculator.prototype.add = function(left, right) {

return left + right;

};

return Calculator;

})();
```

这段代码代表 JavaScript 中 ES5 版本的类，该类包含方法。在这个例子中，有一个 `add` 方法，我们的应用程序将用它来将两个数字相加。在这段代码的第一行，它将 `module.exports` 的值设置为 `Calculator`。这个命令将计算器定义为一个可供其他代码重用的模块，并允许计算器被导入到应用程序的其他部分。

以下代码代表一个使用该计算器的简单应用程序；为了本示例的目的，假设这段代码位于名为 `app.js` 的文件中：

```javascript
var Calculator = require('./calculator.js');

var calculator = new Calculator();

var addButton = document.getElementById("addButton");

addButton.addEventListener('click', function() {

var var1Field = document.getElementById('var1');

var var2Field = document.getElementById('var2');

var resultField = document.getElementById('result');

var var1 = var1Field.value;

var var2 = var2Field.value;

var result = calculator.add(+var1, +var2);

resultField.value = result;

});
```

注意，应用程序代码通过其模块使用了前面代码中的计算器。为此，它使用 `require` 语句加载计算器。这将结果变量（此处为 `Calculator`）设置为前一个示例中的 `module.exports`。然后，可以使用该 `Calculator` 类引用来创建一个名为 `calculator` 的 `Calculator` 类新实例，进而可以调用 `add` 方法。

这个简单 JavaScript 计算器应用程序的最后一个组件是 HTML。以下代码代表应用程序所需的 HTML：

```html
使用 SystemJS 的计算器示例

计算器示例

+

=
```

# 应用程序的 HTML 与模块加载

应用程序的 HTML 非常简单。基本上有三个文本字段（两个用于输入，一个用于输出）和一个按钮。它们都通过 ID 关联，这些 ID 在 `app.js` 文件中使用。不幸的是，如果添加指向前面两段代码（`calculator.js` 和 `app.js`）的 `<script>` 标签，浏览器会抛出错误。这是因为浏览器不知道 `require` 语句是什么意思。在本书出版时，最新的浏览器不支持模块加载。为了解决这个问题，人们创建了模块加载器和打包工具来解析这些依赖关系。

## 模块加载器与打包工具

在前面的计算器示例中，浏览器原生不支持加载模块。在浏览器中支持此功能主要有两种技术：

*   **模块加载器**：顾名思义，这些工具解析并将模块加载到你的应用程序中，并提供一个垫片（shim）来覆盖浏览器的导入函数。
*   **打包工具**：这些工具在构建时解析导入项，并创建一个包含所有依赖项以及图片和其他资源的包。

许多最新的 Web 应用程序框架都包含自己的命令行界面（CLI），并且许多框架会自动提供模块加载器和/或打包工具。随着时间的推移，这些工具变得越来越抽象，但重要的是要知道，在底层，它们只是在组装代码并为浏览器提供垫片，以便浏览器能够从它们组装的地方适当地加载代码。

## SystemJS

`SystemJS` 是一个基于配置的模块加载器。`SystemJS` 为浏览器提供了一个垫片，该垫片会修改导入的 JavaScript 文件，并提供一种机制来启用模块的导出和导入。

为了在此应用程序中启用 `SystemJS`，必须将 `SystemJS` 库添加到项目中。以下代码可以在本章示例代码的 `SystemJsCalculator` 文件夹中找到。首先，打开一个新目录，并将三个文件（`app.js`、`calculator.js` 和 `index.html`）放入其中。然后，打开命令提示符并运行以下命令：

```bash
npm install systemjs
```

这会将 `systemjs` 库下载到 `node_modules` 文件夹中，以便使用。下载库后，将以下 `<script>` 标签添加到 HTML 文件的底部：

```html
<script src="node_modules/systemjs/dist/system.js"></script>
<script>
    System.import('app.js').catch(console.error.bind(console));
</script>
```

`SystemJS` 通过为应用程序提供一个根文件来工作。在本例中，添加代码以告诉 `SystemJS` 加载 `app.js` 文件。然后，`SystemJS` 将检查 `app.js` 文件，找到所有依赖项并确保它们被加载。以下代码指示 `SystemJS` 加载 `app.js` 文件：

```javascript
System.import('app.js').catch(console.error.bind(console));
```

有了这两个 `<script>` 标签，整个应用程序将被加载。在更大的应用程序中，这可能非常强大，无需任何额外代码即可加载大量应用程序和第三方脚本。此外，这段代码设置了一些基本的错误处理，以确保错误被输出到控制台。

现在，`index.html` 文件已被修改为使用 `SystemJS` 加载应用程序，可以通过本章前面讨论的 `http-server` 包来托管和启动该文件夹。如果你正在使用示例代码，`http-server` 调用已包含在 `package.json` 文件的 `scripts` 部分，并可以使用以下命令执行：

```bash
npm run serve
```

要了解 `SystemJS` 在做什么，请打开浏览器的开发者工具，检查加载的 `app.js` 和 `calculator.js` 文件的结果。查看 `calculator.js` 文件，你会看到原始文件已被修改，并且在其周围包裹了一些额外的代码。以下代码显示了 `SystemJS` 所做的更改：

```javascript
(function(System, SystemJS) {(function(require, exports, module, __filename, __dirname, global, GLOBAL) {
// 为简洁起见，原始 Calculator.js 代码已移除。
}).apply(__cjsWrapper.exports, __cjsWrapper.args);
})(System, System);
```

`SystemJS` 不仅检查了 `app.js` 并确定需要加载 `calculator.js` 文件，还为之前会抛出错误的代码（如 `module.exports` 和 `require`）提供了实现。这些替代实现（或称 shim）通过 `__cjsWrapper.args` 参数提供。

这段代码为手动为应用程序所需的所有内容包含多个 `<script>` 标签提供了一种不错的替代方案。此外，它还允许开发者在 JavaScript 应用程序的代码可维护性和模块化方面朝着正确的方向迈出步伐。

此示例旨在演示使用 `SystemJS` 进行模块加载的概念。还有更多的配置选项和多种构建应用程序的方式。有关 `SystemJS` 的更多信息，请查阅在线文档：[`https://github.com/systemjs/systemjs`](https://github.com/systemjs/systemjs)。

## WebPack

在前一个示例中，使用了 `SystemJS` 来提供一个浏览器内的 shim 以加载模块。虽然这实现了目标，但可能会导致浏览器负担加重，因为它需要加载多个文件。根据应用程序（包括其依赖项）的大小，可能需要加载数百个脚本。`WebPack` 通过在构建时打包代码，并将应用程序所需的众多文件合并成一个简洁的包，在近期获得了广泛欢迎。

与 `SystemJS` 不同，`WebPack` 是一个命令行构建工具，它在开发者的机器或构建机器上运行。要开始使用 `WebPack`，请使用以下命令在系统上全局安装 `webpack`：

```bash
npm install webpack-cli –g
```

`Webpack` 也需要安装在项目目录中。为此，请创建一个新目录，并包含上一节中的三个计算器文件：`app.js`、`calculator.js` 和 `index.html`。本章的示例代码还包含一个 `WebPackCalculator` 文件夹，其中包含此示例的完整代码。创建目录后，从命令行导航到该目录，并执行以下命令以在本地将 `webpack` 安装到项目中：

```bash
npm install webpack
```

现在 `webpack` 已安装，需要进行配置。与使用 `index.html` 文件配置模块加载器的 `SystemJS` 不同，`WebPack` 在开发者的机器上运行，因此需要单独配置。要配置 `webpack`，请创建一个名为 `webpack.config.js` 的新文件，并包含以下代码：

```javascript
module.exports = {
mode: "development",
entry: "./app.js",
output: {
path: __dirname + "/dist",
filename: "bundle.js"
}
};
```

`webpack` 配置中有两个配置选项。第一个是入口点 `app.js`。`WebPack` 从入口点开始扫描所有需要的文件，就像前一个示例中的 `SystemJS` 一样。第二个配置选项是输出。这告诉 `WebPack` 在合并应用程序内容后，应将内容写入何处。在此例中，应用程序中的所有 JavaScript 都将被写入一个名为 `dist/bundle.js` 的文件。还有许多不同的配置选项，包括使用不同类型的加载器。有关其他配置选项的信息，可以在 `WebPack` 网站上在线找到：[`https://webpack.github.io/`](https://webpack.github.io/)。

现在 `WebPack` 已安装并配置完毕，可以使用 `webpack` 命令来执行它。要执行 `WebPack` 并从应用程序代码生成 `bundle.js` 文件，请运行以下命令：

```bash
webpack
```

图 9-15 显示了调用 `webpack` 命令时显示的输出消息。

![../images/416920_2_En_9_Chapter/416920_2_En_9_Fig15_HTML.jpg](img/416920_2_En_9_Fig15_HTML.jpg)

**图 9-15** 在计算器项目上运行 `webpack` 命令时的输出消息

最后一步需要为这个新生成的 `bundle.js` 文件包含一个 `<script>` 标签。以下代码显示了需要包含在 `index.html` 文件底部的那一行：

```html
<script src="dist/bundle.js"></script>
```

此时，可以像前一个示例一样使用 `http-server` 运行应用程序。如果您使用的是示例代码，`package.json` 中包含一个内置脚本，允许您通过 npm 运行该命令。以下命令将运行应用程序并启动浏览器到计算器应用：

```bash
npm run serve
```

## Webpack 模块加载器工作原理

看到模块加载器仅用一个文件和极少的配置就能工作，这真是太棒了，但它是如何工作的呢？以下代码显示了为计算器项目生成的 `bundle.js` 文件。此输出根据您在配置文件中指定的模式（[`https://webpack.js.org/configuration/mode`](https://webpack.js.org/configuration/mode)）而有所不同；就以下代码而言，这些结果显示的是未压缩的开发模式输出：

```javascript
/******/ (function(modules) { // webpackBootstrap
/******/        // 模块缓存
/******/        var installedModules = {};
/******/
/******/        // require 函数
/******/        function __webpack_require__(moduleId) {
/******/
/******/                 // 检查模块是否在缓存中
/******/                 if(installedModules[moduleId]) {
/******/                         return installedModules[moduleId].exports;
/******/                 }
/******/                 // 创建一个新模块（并将其放入缓存）
/******/                 var module = installedModules[moduleId] = {
/******/                         i: moduleId,
/******/                         l: false,
/******/                         exports: {}
/******/                  };
/******/
/******/                  // 执行模块函数
/******/                  modules[moduleId].call(module.exports, module, module.exports, __webpack_require__);
/******/
/******/                  // 将模块标记为已加载
/******/                  module.l = true;
/******/
/******/                  // 返回模块的导出
/******/                  return module.exports;
/******/        }
/******/
/******/
/******/        // 暴露模块对象 (__webpack_modules__)
/******/        __webpack_require__.m = modules;
/******/
/******/        // 暴露模块缓存
/******/        __webpack_require__.c = installedModules;
/******/
/******/        // 为 harmony 导出定义 getter 函数
/******/        __webpack_require__.d = function(exports, name, getter) {
/******/                if(!__webpack_require__.o(exports, name)) {
/******/                        Object.defineProperty(exports, name, { enumerable: true, get: getter });
/******/                }
/******/        };
/******/
/******/        // 在导出上定义 __esModule
/******/        __webpack_require__.r = function(exports) {
/******/                if(typeof Symbol !== 'undefined' && Symbol.toStringTag) {
/******/                        Object.defineProperty(exports, Symbol.toStringTag, { value: 'Module' });
/******/                }
/******/                Object.defineProperty(exports, '__esModule', { value: true });
/******/        };
/******/
/******/        // 创建一个假的命名空间对象
/******/        // mode & 1: value 是一个模块 id，需要 require 它
/******/        // mode & 2: 将所有属性合并到 ns 中
/******/        // mode & 4: 如果已经是 ns 对象则返回 value
/******/        // mode & 8|1: 行为类似 require
/******/        __webpack_require__.t = function(value, mode) {
/******/                if(mode & 1) value = __webpack_require__(value);
/******/                if(mode & 8) return value;
/******/                if((mode & 4) && typeof value === 'object' && value && value.__esModule) return value;
/******/                var ns = Object.create(null);
/******/                __webpack_require__.r(ns);
/******/                Object.defineProperty(ns, 'default', { enumerable: true, value: value });
/******/                if(mode & 2 && typeof value != 'string') for(var key in value) __webpack_require__.d(ns, key, function(key) { return value[key]; }.bind(null, key));
/******/                return ns;
/******/        };
/******/
/******/        // 用于与非 harmony 模块兼容的 getDefaultExport 函数
/******/        __webpack_require__.n = function(module) {
/******/                var getter = module && module.__esModule ?
/******/                        function getDefault() { return module['default']; } :
/******/                        function getModuleExports() { return module; };
/******/                __webpack_require__.d(getter, 'a', getter);
/******/                return getter;
/******/        };
/******/
/******/        // Object.prototype.hasOwnProperty.call
/******/        __webpack_require__.o = function(object, property) { return Object.prototype.hasOwnProperty.call(object, property); };
/******/
```

# Webpack 与 Parcel 打包工具

## Webpack 代码示例

```javascript
/******/        // __webpack_public_path__

/******/        __webpack_require__.p = "";

/******/

/******/

/******/        // 加载入口模块并返回导出

/******/        return __webpack_require__(__webpack_require__.s = "./app.js");

/******/ })

/************************************************************************/

/******/ ({

/***/ "./app.js":

/*!****************!*\

!*** ./app.js ***!

\****************/

/*! 未发现静态导出 */

/***/ (function(module, exports, __webpack_require__) {

eval("var Calculator = __webpack_require__(/*! ./calculator.js */ \"./calculator.js\");\r\n\r\nvar calculator = new Calculator();\r\n\r\nvar addButton = document.getElementById(\"addButton\");\r\naddButton.addEventListener('click', function() {\r\n    var var1Field = document.getElementById('var1');\r\n    var var2Field = document.getElementById('var2');\r\n    var resultField = document.getElementById('result');\r\n    \r\n    var var1 = var1Field.value;\r\n    var var2 = var2Field.value;\r\n    var result = calculator.add(+var1, +var2);\r\n    resultField.value = result;\r\n});\n\n//# sourceURL=webpack:///./app.js?");

/***/ }),

/***/ "./calculator.js":

/*!***********************!*\

!*** ./calculator.js ***!

\***********************/

/*! 未发现静态导出 */

/***/ (function(module, exports) {

eval("module.exports = (function() {\r\n    function Calculator() {}\r\n    Calculator.prototype.add = function(left, right) {\r\n        return left + right;    \r\n    };\r\n    \r\n    return Calculator;\r\n})();\n\n//# sourceURL=webpack:///./calculator.js?");

/***/ })

/******/ });
```

## Webpack 说明

文件顶部有一堆以 `/******/` 开头的行，这是 webpack 的代码，包含了与 SystemJS 项目类似的垫片代码。此外，`app.js` 和 `calculator.js` 的内容也已作为该文件的一部分被包含进来，正如前面代码中 `app.js` 和 `calculator.js` 的注释所示。Webpack 并非用钩子包裹这些调用，而是直接修改文件；当你往下浏览示例代码时，请注意 `app.js` 文件中的 `require('./calculator.js')` 已被替换为 `__webpack_require__(/* ./calculator.js */ "./calculator.js")`。它们还可以用于加载不仅仅是 JavaScript 的内容，例如样式表和图片。更多信息，请参阅在线文档 [`https://webpack.github.io/`](https://webpack.github.io/)。

## Parcel JS

Parcel js 是一个新进入市场的打包工具。与 Webpack 类似，Parcel 是一个构建时打包工具。他们的网站宣称自己是一个专注于开发者体验的打包工具。他们提供了极速、无需配置的启动体验。当你需要快速构建某些东西时，这是一个易于上手的框架。

Parcel 是一个命令行工具，因此最好使用以下代码在系统上全局安装：

```bash
npm install –g parcel-bundler
```

正如你对一个无需配置的框架所期望的那样，开始使用 Parcel 非常简单。现在 Parcel 已安装，将其指向你的 `index.html` 运行，它就能工作。对本章开头展示的基本计算器代码运行 Parcel 也能工作，就是这么简单。`ParcelCalculator` 中提供的代码展示了 `app.js` 和 `calculator.js` 文件以及一个简单的 `index.html`。从该文件夹启动命令提示符，运行以下代码将创建包并托管一个用于运行应用程序的 Web 服务器：

```bash
parcel index.html
```

## 总结

虽然无需配置任何东西，但最终输出与 `WebPack` 非常相似。执行此命令后，会创建一个 `dist` 文件夹。在这个 `dist` 文件夹内，有计算器的 HTML 文件，以及一个 `app.js` 文件和一个映射文件。如果你检查 `app.js` 文件，会发现头部包含了来自 `Parcel` 的垫片代码，然后计算器模块和应用程序代码被直接合并到一个公共文件中。这是一种非常简单的方法，并且为尝试构建东西提供了非常棒的开发者体验。

打包工具有其吸引力，因为它们将所有代码合并成简单的包。这意味着查找模块依赖关系的所有工作都在命令运行时完成，并写入此文件，而不是由浏览器中的客户端完成。从性能角度来看，这有一些好处，但可能不那么明显的是，从以一致版本状态加载第三方模块中可能获得的缓存优势。通过将所有代码合并到一个文件中，任何更改，即使是微不足道的更改，都可能导致整个应用程序的缓存失效。有一些方法可以解决这个问题；事实上，本书未涉及的 `angular-cli`，在底层使用了 `WebPack`，它为第三方脚本和应用程序脚本创建了单独的包。

尽管存在差异，`SystemJS`、`WebPack` 和 `Parcel` 提供了类似的功能。这些章节只是浅尝辄止地介绍了这些工具的可能性。

希望本章对用于 Web 开发的工具进行了基本介绍，这样当它们在后续章节中出现时，就不会完全陌生。通过访问各自的网站并浏览其教程，可以对这些主题进行更深入的探索。

## 脚注

# TypeScript 简介

`TypeScript` 是一种相对较新的语言，它是在 `JavaScript` 之上设计和构建的。`TypeScript` 的语法与 `JavaScript` 相同，任何有效的 `JavaScript` 也可以被视为 `TypeScript`。作为一种语言，`TypeScript` 包含了一些原生 `JavaScript` 所不具备的强大特性，包括强类型、通过类和接口实现的面向对象能力、泛型以及对最新 `ECMAScript` 特性的访问。这些新特性中的许多将使 `C#` 开发者感觉 `TypeScript` 比原生 `JavaScript` 舒适得多。在其最底层，`TypeScript` 是一个 `JavaScript` 转译器。`转译器` 是一种源到源的编译器。转译器接受一种语言，并为其添加一些关键字和功能。然后，在构建时，这些额外的关键字和功能被编译回原始语言。总而言之，`TypeScript` 为 `JavaScript` 添加了特性，然后将这些特性编译回纯 `JavaScript` 以便部署。由于输出是标准的 `JavaScript`，它可以在任何平台上运行，无需任何更改或特殊要求。

用像 `TypeScript` 这样的（稍微）高级语言编写 `JavaScript`，然后在部署前将其转译成 `JavaScript` 的概念具有巨大的优势。将 `TypeScript` 代码转译为 `JavaScript` 的过程也提供了一个时机，让编译器可以通知开发者代码中的任何错误或警告。这种通过像错误的变量名这样简单的事情来“破坏”构建的简单概念，对于刚接触 `JavaScript` 的开发者来说，价值连城。

多年前，开发者们试图限制在其应用程序中使用的 `JavaScript` 数量，因为它缺乏他们在其他看似更强大的平台上所依赖的许多关键特性。`JavaScript` 是无类型的，不支持标准的面向对象能力，并且由于缺乏强大的工具和 IDE，难以编写和维护。随着时间的推移，由于 `JavaScript` 的广泛可用性和日益增长的采用率，许多这些障碍已被创新的开发者和急于填补这一空白的公司所克服。如今，`JavaScript` 享有任何语言中最强大的工具支持之一，并且得益于像 `TypeScript` 这样的转译器，许多其他感知到的局限性也得到了解决。现在，用 `JavaScript` 构建大型复杂的应用程序不仅比过去任何时候都容易得多，而且正迅速成为常态。

## 为什么选择 TypeScript？

也许真正的问题是：*为什么不选择 TypeScript？* 使用 `TypeScript` 并不会限制你的代码运行的设备或浏览器类型，因为最终输出的是纯 `JavaScript`。因此，你可以在不限制应用程序覆盖范围的情况下，获得更强大语言特性集的所有优势。你可以轻松地将你最喜欢的第三方 `JavaScript` 库与 `TypeScript` 集成。

> **注意**
> `TypeScript` 是 `C#` 开发者学习 `JavaScript` 的一个绝佳途径。如果你没有太多编写大规模 `JavaScript` 的经验，通过从 `TypeScript` 开始学习 `JavaScript` 是利用你已经掌握的许多概念的好方法。

`JavaScript` 开发面临的挑战之一，就是当应用程序规模增长时如何组织代码。使用纯 `JavaScript` 为应用添加一些小型的客户端调整很容易。然而，一旦你尝试将所有内容迁移到客户端（这是单页应用程序（SPA）的典型做法），事情就会迅速变得棘手。`TypeScript` 通过添加关键字和特性来促进客户端的 `SOLID` 开发实践，从而提供帮助。类型安全、继承和模块/命名空间等功能，使得大型复杂的客户端代码更易于组织、开发和维护。

`TypeScript` 添加的关键字和特性帮助开发者表达意图。这意味着开发者可以告诉 `TypeScript` 编译器某个变量是数字还是字符串。这有助于 IDE 提供 IntelliSense 并指出设计时的编译错误。例如，如果你试图将一个字符串赋值给一个定义为数字的变量，编译器会报错。像 `Visual Studio` 这样在后台进行编译的 IDE，会立即给你反馈。

`TypeScript` 允许开发者利用现代浏览器尚不支持的新 `ECMAScript` 特性。编译器对新特性的支持速度要快于浏览器对这些特性的支持。同样，`TypeScript` 对于必须支持旧版浏览器版本的项目也非常有帮助。它允许你选择需要支持的 `ECMAScript` 版本，并会编译出支持该版本的最优代码。

最后，`TypeScript` 拥有庞大的生态系统和支持网络。`TypeScript` 最初由微软的一个团队设计开发，该团队由 Anders Hejlsberg（他也是 `C#` 语言的发明者）领导。`TypeScript` 的语言设计和转译器都是开源的。尽管最初在微软内部开发，但 `TypeScript` 社区在微软之外也发展壮大。微软自家的开发工具，如 `Visual Studio` 和 `Visual Studio Code`，都提供了非常强大的 `TypeScript` 集成。此外，许多其他工具供应商也将 `TypeScript` 深度集成到他们的产品中。像 `Google Chrome` 这样的浏览器，在其开发者工具中提供了原生的 `TypeScript` 调试功能。其他 IDE，如 `JetBrain` 的 `WebStorm`，也为 `TypeScript` 开发和调试提供了强大的支持。

## TypeScript 基础

### TypeScript 语法概述

在我们开始编写自己的 `TypeScript` 代码之前，让我们回顾一下 `TypeScript` 语法的一些基础知识。在此过程中，我们将比较它如何增强标准 `JavaScript`，以及它与 `C#` 等语言的不同之处。完整描述 `TypeScript` 语言超出了本章介绍的范围，但演示一些关键概念非常容易，你会发现这些概念在你自己项目中采用该语言时最为有用。

### 数据类型

`TypeScript` 与标准 `JavaScript` 之间最明显的区别之一，就是支持为变量、方法参数和方法返回类型指定数据类型。`TypeScript` 支持的原生数据类型数量相对较少，但能够定义自己的类或接口，这允许你将任何变量或参数约束为你想要的任何类型。

`TypeScript` 支持的最常见的原生数据类型如下：

*   `Boolean`
*   `Number`
*   `String`

与你可能熟悉的其他语言相比，这个原生数据类型列表可能看起来很短（并且还有一些其他关键字可以用作数据类型，我们稍后会讨论）。由于所有 `TypeScript` 都必须编译成原生 `JavaScript`，因此支持更细粒度的原生数据类型划分并没有太大优势。`TypeScript` 语言的面向对象和模块化能力允许其他人根据需要为日期、强大的集合等提供自定义类型。`TypeScript` 还原生支持数组、可空变量、泛型以及许多其他你可能熟悉的特性，用于为你的应用程序定义正确的数据类型。

其核心是，`TypeScript` 中的类型系统的工作方式和行为，非常符合开发者基于 `C#` 等强类型语言的经验预期。一旦声明了变量或参数，其使用和赋值都会被强制要求正确。与 `C#` 一样，`TypeScript` 也支持在声明变量的同一行进行实例化，并从实例化中推断数据类型。

`TypeScript` 变量的声明方式与 `JavaScript` 相同（通过 `let` 或 `var`），但可以在声明后通过用数据类型修饰变量来指定类型。使用冒号（`:`）字符将变量名与数据类型分隔开。

让我们回顾以下几行代码，它们演示了在 `TypeScript` 语法中声明类型化变量的一些最基本方法：

```typescript
let x: number;       // 声明变量 x 为数字类型

var y: string;       // 声明变量 y 为字符串类型

x = 12;              // 有效赋值

x = "Hello";         // 会导致编译错误
```

# TypeScript 类型系统

## 基本类型推断与 `any` 类型

```typescript
let a: number = 10;  // 指定数字类型是多余的，它会从赋值中推断出来

var b = "Hello";     // b 被推断为字符串类型
```

正如你从之前的代码中看到的，在 TypeScript 中为变量指定“类型”的一般语法相对简单。如果没有为变量指定类型，则假定其为一种特殊类型，称为 `any`。`any` 关键字在 TypeScript 中也是有效的，适用于你不需要特定类型，并且希望变量可以被赋值为任何值的情况。以下代码演示了 TypeScript 中 `any` 关键字的用法：

```typescript
var x: any;

x = 123;            // 初始赋值为数字

x = "Hello";        // 将同一变量赋值为字符串

var y;              // 未指定具体数据类型，y 被推断为 any 类型

y = "World";
```

在前面的代码中，声明变量 `y` 时没有指定具体数据类型，这告诉 TypeScript 编译器将其数据类型推断为 `any`。由于所有原生 JavaScript 变量都是这样定义的，因此当未指定数据类型时使用 `any`，正是允许现有 JavaScript 代码在 TypeScript 文件中运行的原因。

## 方法参数与返回类型

正如 TypeScript 支持在基本变量上声明类型一样，相同的语法也用于指定方法参数和返回类型的类型。请参见以下简单的方法声明示例：

```typescript
calculateArea(length: number, width: number): number {
    return length * width;
}
```

在这个方法示例中，函数接受两个参数，并且两者都被声明为 `number` 数据类型。函数的返回类型也被声明为数字。在 TypeScript 语法中，返回类型位于方法声明的末尾。与变量声明一样，方法参数可以指定默认值。指定了默认值并且位于所有必需参数之后的参数，本质上被视为对方法的调用者是可选的。

TypeScript 还支持使用 `?` 符号将参数声明为可选的。使用 `?` 符号指定的可选方法参数必须位于所有必需参数之后。请参见以下 `searchPeople` 方法的实现：

```typescript
function searchPeople(searchFilter: string, maxResults?: number): string[] {
    if (maxResults == undefined)
    {
        maxResults = 10;
    }
    return null;
}
```

在这个函数实现中，`maxResults` 参数通过在其名称后添加 `?` 符号被指定为可选参数。在此场景下，没有给出默认值。当以这种方式指定可选参数且调用者未传递值时，该变量会被赋值为 `undefined`。可以通过 TypeScript 中的 `undefined` 关键字来检查这一点，如前面代码所示。

## 特殊类型：`undefined` 与 `null`

在 TypeScript 中，`undefined` 数据类型是与 `null` 并列的两个特殊数据类型之一。两者在语言中都有特定的用途，并且处理方式不同。`null` 数据类型可能因其在 C# 等语言中的使用而为人所熟悉。在早期版本的 TypeScript 中，任何数据类型的变量都可以被赋值为 `null`。自 TypeScript 2.0 发布以来，一个名为 `strictNullChecks` 的可选编译器设置允许反转此行为，除非另有指定，否则任何变量都不能被赋值为 `null`。

## 联合类型

在讨论 TypeScript 语言中的数据类型时，最后一个值得探讨的特性是使用“联合”类型的能力。让我们看看以下代码：

```typescript
var m: string | number;

m = "Go";

m = 123;

m = null;                      // 错误，不能赋值为 null
```

在同一行代码中，变量 `m` 被声明为联合数据类型，指定它可以被赋值为字符串*或*数字。赋值给任何其他数据类型都会产生错误。假设编译器设置为强制执行 `strictNullChecks`，那么将变量 `m` 赋值为 `null` 类型也会产生错误。

为了在适当的时候能够指定空值，我们可以使用联合数据类型的概念，并将 `null` 指定为变量可以支持的类型之一。这可以在以下代码中看到：

```typescript
var o: string | null;

o = "Huskers";

o = null;                     // 有效，o 可以被赋值为 null
```

联合数据类型可以在任何指定常规数据类型的地方使用：变量、方法参数、方法返回类型等。当访问声明为联合数据类型的变量时，你只能访问联合中每种数据类型共有的成员。

## 类型守卫

TypeScript 还提供了一些有用的类型守卫功能，在处理联合数据类型时尤其有用。这些包括使用 JavaScript 中的 `typeof` 和 `instanceof` 运算符。TypeScript 编译器会注意到变量在代码块中的特定用法，并使用 `typeof` 或 `instanceof` 来确保变量属于特定数据类型。然后，在此代码块内，可以安全地访问特定于类型的功能。以下示例演示了如何使用 `typeof` 运算符：

```typescript
var data: string | number | null;

data = 12;

if (typeof data === "number")
{
    // TypeScript 在此代码块中将 'data' 视为数字
    var asCurrency = data.toFixed(2);
}

data = "Kevin";

if (typeof data === "string")
{
    // TypeScript 在此代码块中将 'data' 视为字符串
    var isValid: boolean = data.startsWith("K");
}
```

## 枚举类型

TypeScript 语言的另一个非常有用的功能是指定数据类型为枚举。以下代码演示了一个简单的枚举：

```typescript
enum Status {
    Active,
    Inactive,
    Unknown
}

var _s = Status.Active;
```

虽然这段代码很简单，但 TypeScript 中的枚举要高级得多。它们支持常量枚举和计算枚举、标志以及其他强大功能。

## 类型信息的编译

关于在 TypeScript 中指定数据类型，最后值得指出的一点是，生成的 JavaScript 不包含任何指定的类型信息。在 TypeScript 编译过程中，所有类型规则都会被强制执行和验证。当生成最终的 JavaScript 时，所有类型信息都会从代码中剥离。由于 JavaScript 没有原生数据类型的概念，因此 TypeScript 预先验证并强制执行这些规则，然后生成无类型的 JavaScript 是合理的。

## 核心结构

我们不会花太多时间在 TypeScript 的核心语言语法上，因为如前所述，TypeScript 的语法就是 JavaScript。这意味着诸如 `for` 循环和条件语句等核心语言构造与 JavaScript 完全相同。

## 类

现在我们已经了解了 TypeScript 类型系统的工作原理，接下来让我们转向 TypeScript 语言的另一个关键且强大的特性：面向对象（OO）特性，例如类、接口和继承。经验丰富的 JavaScript 开发人员可以通过基于原型的继承来模拟这些功能，而 ECMAScript 6 将为 JavaScript 带来类和继承，但使用 TypeScript，开发人员现在就可以利用这些特性。

> **注意**
> 类和这些相关关键字在 ECMAScript 5 中不可用。它们已被添加到 ECMAScript 6 标准中。这意味着一旦现代浏览器实现了新标准，你将不再需要 TypeScript 来编译这些关键字。TypeScript 的好处在于，你现在就可以利用这些特性，并且它们可以在当前浏览器中运行。

本节不打算深入探讨面向对象的任何核心原则和模式，而是旨在概述在 TypeScript 中使用核心面向对象构造的实现细节。

为了直接了解 TypeScript 如何提供面向对象功能，请看以下类：

```typescript
class Person {
    constructor() {
    }
    nameFirst: string;
    nameLast: string;
    getDisplayName(): string {
        return this.nameFirst + " " + this.nameLast;
    }
}
```

# TypeScript 类

在这段代码片段中，我们声明了一个名为 `Person` 的简单类，并添加了一些属性和一个方法。定义类的语法始于使用 TypeScript 关键字 `class`，然后将适当的成员添加到类体中。

TypeScript 支持常见的 `public`、`private` 和 `protected` 修饰符。`public` 修饰符是默认的。这与 C# 不同，在 C# 中，类及其成员默认被视为 `private`，开发人员必须显式地将特定成员声明为 `public`。在 `Person` 类中，没有指定任何修饰符，因此该类及其所有成员都默认为 `public`。

在 TypeScript 类中声明构造函数的语法是通过使用一个名为 `constructor()` 的特殊命名函数。构造函数可以根据需要指定任意数量的参数。

`Person` 类指定了两个字段，分别称为 `nameFirst` 和 `nameLast`。该类的使用者可以将这些字段赋值为任何有效的字符串值。这些值本身在 `getDisplayName()` 函数中使用，以返回格式正确的全名。请注意在 `getDisplayName()` 函数中使用 `this` 关键字来正确访问函数本身之外的类级成员。在 C# 中，如果可以推断，则并不总是需要 `this` 关键字。TypeScript 要求开发人员在访问任何其他类级成员时指定 `this`。

在 C# 中使用类对大多数开发人员来说也应该很熟悉，因为使用了 `new` 关键字，如下例所示：

```typescript
var _person = new Person();
_person.nameFirst = "Michael";
_person.nameLast = "Jordan";
console.debug(_person.getDisplayName());
```

这段代码简单地实例化了 `Person` 类的一个新实例，为其字段赋值，然后调用 `getDisplayName()` 函数来获取格式化后的姓名。

TypeScript 类可以将数据公开为字段（如示例中的 `nameFirst` 和 `nameLast`），或者开发者可以指定自己的 `get` 和 `set` 访问器来控制对数据的访问。这相当于在 C# 中将数据公开为属性。以下示例演示了为特定类字段提供访问器的语法：

```typescript
private _description: string;
get description() {
    return this._description;
}
set description(value: string) {
    this._description = value;
}
```

虽然这个属性示例在 `get` 或 `set` 函数中都没有指定任何业务逻辑，但它确实演示了对存储在私有 `_description` 字段中的数据的封装。

## 继承

现在我们已经回顾了简单 TypeScript 类的基本语法，让我们通过以下示例来看看继承是如何实现的：

```typescript
abstract class BaseModel {
    constructor() {
    }
    id: string;
    protected logAction() {
    }
}
class Person extends BaseModel {
    constructor() {
        super();
    }
    nameFirst: string;
    nameLast: string;
    getDisplayName(): string {
        return this.id + ": " + this.nameFirst + " " + this.nameLast;
    }
}
```

前面的代码实现了一个名为 `BaseModel` 的简单基类。`BaseModel` 类的声明中指定了可选的 `abstract` 关键字，以表明我们打算让 `BaseModel` 作为其他类派生的基类，并且永远不应直接实例化。此功能与 C# 中的功能相同。`BaseModel` 提供了一个空的构造函数和一些成员。然后，`Person` 类使用 `extends` 关键字从 `BaseClass` 继承功能。`Person` 类本身的唯一补充是在构造函数内部调用了一个名为 `super()` 的方法。在 TypeScript 中，如果基类实现了构造函数，那么所有派生类都必须使用特殊命名的 `super()` 函数显式调用其基类的构造函数。如果派生类在其自身的构造函数中没有包含对 `super()` 的调用，编译器将抛出错误。如果基类的构造函数包含参数，那么这些参数必须在派生类构造函数对 `super()` 的调用中指定。

TypeScript 语言一个很好但有些人觉得有点困惑的特性是自动分配构造函数参数的能力。为了演示这个概念，让我们看看以下代码：

```typescript
class Person {
    private firstName: string;
    private lastName: string;
    constructor(firstName: string, lastName: string) {
        this.firstName = firstName;
        this.lastName = lastName;
    }
}
```

请注意，在这段代码中，`Person` 类的构造函数接受两个参数，然后在构造函数体内，每个参数的值都被分配给 `Person` 中的一个私有字段，以便在该实例的整个生命周期内保持这些值的可用性。这种模式在大多数语言（包括 C#）中都非常常见，也是大多数开发者经常做的事情。

TypeScript 语言的设计者决定简化这种模式，并为开发者提供一种更优雅、更简洁的语法来实现相同的目标。在 TypeScript 中，`Person` 的声明可以简化为以下形式：

```typescript
class Person {
    constructor(private firstName: string, private lastName: string) {
    }
}
```

在 `Person` 声明的较短版本中，构造函数参数前面带有 `public`、`private` 或 `protected` 修饰符。不需要其他更改。如果 TypeScript 编译器检测到带有这些修饰符之一的构造函数参数，它将自动在类内生成一个类似修饰的字段，并将此字段分配给传入的参数值。本质上，这使得第二个示例生成的代码看起来与第一个示例生成的代码相同，但工作量却少得多。

这是一个微妙但非常有用的特性，对于刚接触 TypeScript 的开发者来说，起初看起来有点奇怪。你会发现在大多数 TypeScript 代码库中，尤其是在像 Angular 这样严重依赖通过构造函数参数进行依赖注入的框架中，这个特性被大量使用。

## 接口

在 TypeScript 中使用接口也非常容易。以下代码片段演示了一个包含一个成员的简单接口以及一个实现该接口的类：

```typescript
interface IModel {
    id: string;
}
class Person implements IModel {
    id: string;
}
```

TypeScript 使用 `implements` 关键字来表示一个类实现了某个接口。与 C#（以及许多其他语言）一样，TypeScript 支持单一继承模型，即任何类只能从单个基类继承功能，但任何类可以实现任意数量的接口。

TypeScript 中的接口可能看起来非常简单，并且与你可能知道的其他语言一致，但是，由于 TypeScript 最终会编译成纯 JavaScript，因此接口的概念（包括何时以及如何强制执行）的实现方式略有不同。

首先，TypeScript 支持一种语法，可以直接将接口指定为数据类型或方法参数。这个概念可以在以下代码中看到：

```typescript
var _o: { nameFirst: string, nameLast: string };
_o = new Person();
```

在这里，我们看到声明了一个名为 `_o` 的变量，并且对于其数据类型，我们指定了一个简单的接口。我们基本上告诉编译器，`_o` 可以被赋值为任何具有两个名为 `nameFirst` 和 `nameLast` 的字符串属性的对象。我们之前没有声明这个接口，它的定义只是与变量声明内联指定的。当我们实例化一个新的 `Person` 对象并将其赋值给变量 `_o` 时，编译器会验证新对象是否满足声明 `_o` 时指定的接口定义。这与 C# 中的过程大不相同，在 C# 中，只有当开发者在类声明（或基类声明）中明确声明实现了接口时，才认为接口被实现。在 TypeScript 中，仅仅拥有与接口相同的成员就足够了。当你尝试将变量赋值给特定接口或将特定对象传递给期望具有接口类型参数的方法时，编译器会确保你实现了该接口。

内联声明接口的语法可以在任何可以声明数据类型的地方使用。我们在接受函数参数时看到了这一点：

```typescript
interface IModel {
    id: string;
}
function logData(model: { id: string }) {
}
function logData2(model: IModel) {
}
```

你可以看到 `logData()` 和 `logData2()` 方法本质上是相同的。两者都接受任何（至少）包含一个名为 `id` 的字符串类型属性的对象。第一个方法在声明 `model` 参数时在其签名中指定了此接口要求。第二个方法使用在其他地方声明的特定接口 (`IModel`) 作为其 `model` 参数的数据类型。由于这些接口是相同的，TypeScript 认为这两个方法签名也是相同的。作为开发者，你可以自由选择哪种接口定义语法适合你代码中的任何特定场景。

## 泛型

在讨论 TypeScript 时，下一个值得回顾的概念是开发者在 TypeScript 代码中使用泛型的能力。对泛型的完整讨论超出了本章的预期范围，但以下示例将快速介绍其语法和概念。熟悉在 C# 等语言中使用泛型的开发者会发现 TypeScript 中泛型的实现非常熟悉。

以下 `BaseService` 类的示例展示了在将泛型整合到自己的类中最简单的用法：

```typescript
class BaseService<T> {
    searchItems(filter: string): T[] {
        return new Array();
    }
    saveItem(item: T) : T {
        return item;
    }
}
```

`BaseService` 类指定了一个名为 `T` 的泛型参数。`T` 随后可以在整个类中用作数据类型占位符，该占位符将在编译时根据泛型类实例化时的用法来指定。例如，以下代码演示了如何通过继承以类型特定的方式使用泛型类 `BaseService`：

```typescript
class Person {
    nameFirst: string;
    nameLast: string;
}
class PersonService extends BaseService<Person> {
}
```

`PersonService` 类继承自 `BaseService`，并将泛型类型指定为 `Person`。这意味着，对于在其代码中使用 `PersonService` 的开发者来说，那些使用了之前“泛型”类型 `T` 的方法现在将被强类型化为 `Person` 类型。通过这种方式，我们可以构建定义特定接口但可互换处理其核心数据类型的类。

与 C# 一样，TypeScript 类可以在类或方法级别指定多个泛型参数。这些参数用逗号分隔。在某些场景下，泛型类型不能是 100% 通用的，需要应用某种类型的约束。在 TypeScript 中，这通过 `extends` 关键字的另一种用法来实现，如下面的类声明所示：

```typescript
class BaseService<T extends BaseModel> {
}
```

在 `BaseService` 的实现中，泛型参数 `T` 可以赋给任何派生自 `BaseModel` 的类。这为构建核心服务泛型实现的开发者提供了极大的灵活性，因为他们现在可以依赖这样一个事实：他们获得的类型具有特定的能力。

与 C# 中泛型的实现一样，其语法和实现的内容远不止我们在这一入门章节所能涵盖的。重要的是要注意，TypeScript 完全支持泛型，并且你可能熟悉的 C# 中的大多数概念和语法都已引入 TypeScript 生态系统。

## 编译器设置

与任何其他高级语言一样，在开发 TypeScript 应用程序时，你可能需要调整大量配置选项。TypeScript 编译器本身（一个名为 `TSC.exe` 的工具）可以接受这些设置作为通过命令行直接传递的参数，或者更常见的是，开发团队在其 TypeScript 项目中包含一个名为 `tsconfig.json` 的特殊格式 JSON 文件。

`tsconfig.json` 文件具有非常特定的 JSON 结构以及一组定义的选项和配置设置。以下 JSON 提供了一个 `tsconfig.json` 文件基本设置的示例：

```json
{
    "compilerOptions": {
        "noImplicitAny": false,
        "strictNullChecks": true,
        "noEmitOnError": true,
        "removeComments": false,
        "sourceMap": true,
        "target": "es5",
        "module": "commonjs",
        "outDir": "../output"
    },
    "compileOnSave": true,
    "exclude": [
        "node_modules",
        "wwwroot"
    ]
}
```

TypeScript 项目中经常配置的一些主要选项包括：
*   所有生成代码的目标 JavaScript 平台。在前面的示例中，这被设置为 ECMAScript 5 或 `es5`。
*   输出所有生成的 JavaScript 代码的目录。示例将其设置为指向名为 `output` 目录的相对路径。如果未指定此设置，所有生成的代码将直接出现在输入的 TypeScript 文件旁边。
*   要显式包含或排除的目录。示例没有指定任何要特别包含的文件，因此假设包含与 `tsconfig` 文件相同目录或其子目录中的所有 `*.ts` 文件。我们确实指定了要排除的特定文件夹，包括 NPM 包文件夹（`node_modules`）和一个名为 `wwwroot` 的文件夹。
*   在一个文件中引用另一个文件中的组件时要使用的模块系统。在 TypeScript 中使用模块将在下一节讨论。

`tsconfig` 文件中可用的编译器选项完整列表可在微软网站上找到：[`www.typescriptlang.org/docs/handbook/compiler-options.html`](https://www.typescriptlang.org/docs/handbook/compiler-options.html)。项目通常在其包含 TypeScript 代码的文件夹或项目的根目录下有一个 `tsconfig.json` 文件。也可以有多个 `tsconfig` 文件，并从根项目继承特定设置。

## 模块

构建大型 TypeScript（或 JavaScript）应用程序可能很棘手，并且需要考虑许多不同的因素。为了遵循行业最佳实践并利用我们描述的面向对象概念，强烈建议开发团队将代码按类型或接口分解到单独的文件中，并且当一个文件中的代码依赖于另一个文件中的类或其他结构时，必须相应地指定依赖关系，以便编译器知道包含另一个文件。

复杂的 JavaScript 项目已经开始严重依赖外部“模块”加载器来帮助简化这些依赖关系，并高效地按需包含所需代码。两个最流行的 JavaScript 模块加载器是 SystemJS 和 CommonJS（参见第 9 章）。如前所述，TypeScript 编译器可以配置为轻松输出代码以针对这两个系统（以及其他几个系统）。

TypeScript 提供了两个主要关键字来支持其与模块加载器的集成：`export` 和 `import`。让我们看一个简短的场景，并讨论这些关键字如何简化你对模块的使用。首先，想象一个项目，其中有一个名为 `Person` 的类，实现在名为 `Person.ts` 的文件中，如下所示：

```typescript
export class Person {
    id: string;
    nameFirst: string;
    nameLast: string;
}
```

请注意，在这个 `Person` 类的实现中，我们在类定义上添加了 `export` 关键字。这个关键字告诉 TypeScript，我们希望将这个类暴露给模块系统，因为我们想从其他文件中使用它。

鉴于这个 `Person` 实现，我们可能决定创建一个围绕远程 API 的包装器，以简化我们与服务器关于 `Person` 对象的交互。这可能会变成一个名为 `ApiService` 的类，实现在它自己的文件（`ApiService.ts`）中，如下所示：

```typescript
import { Person } from "./Person";
export class ApiService {
    getPeople(filter: string): Person[] {
        return new Array();
    }
}
```

## 实现一个基本的 TypeScript 应用程序

熟悉 TypeScript 语言的最佳方式是深入实践，看看添加 TypeScript 和调试生成的代码是多么容易。本章使用的示例非常简单，没有利用像 Angular 这样丰富的客户端框架，因为我们希望只专注于 TypeScript。本书的其余章节将在更高级的场景中使用 TypeScript。

如果您使用较新版本的 Visual Studio 进行开发，那么您已经拥有了将 TypeScript 集成到应用程序中所需的一切。如果您使用的是较旧的 IDE（如 Visual Studio 2015），则可能需要单独安装 TypeScript。在 Visual Studio 中，这可以通过“工具”➤“扩展”菜单完成。许多构建过程使用包管理器（如 NPM）来安装特定版本的 TypeScript，然后使用 Gulp 或 WebPack 等工具将所有编译作为构建过程的一部分执行。其中一些概念将在第 9 章中讨论。

## 设置示例项目

现在，让我们创建一个空白 Web 项目来试用 TypeScript。首先启动 Visual Studio，然后选择“文件”➤“新建”➤“项目”。在左侧栏中，选择 Visual C# 下的“Web”，选择“ASP.NET Core Web 应用程序”，并将名称更改为 `TypeScriptSample`，如图 10-1 所示。单击“确定”。

![../images/416920_2_En_10_Chapter/416920_2_En_10_Fig1_HTML.jpg](img/416920_2_En_10_Fig1_HTML.jpg)

图 10-1 创建新项目

在下一个屏幕上，选择 ASP.NET Core 模板下的“空”，然后单击“创建”，如图 10-2 所示。

![../images/416920_2_En_10_Chapter/416920_2_En_10_Fig2_HTML.jpg](img/416920_2_En_10_Fig2_HTML.jpg)

图 10-2 模板选择

现在，您将拥有一个空的 ASP.NET Core 项目。本章不会深入探讨 ASP.NET Core 或空项目结构。这些细节已在本书前面的 WebAPI 和 MVC 章节中讨论过。该项目需要配置为显示静态文件，以便能够运行 TypeScript 示例。

要配置项目以显示静态文件，我们需要向 `Startup.cs` 文件添加一些中间件。要打开此文件，请在解决方案资源管理器中展开 src ➤ `TypeScriptSample` 区域。然后，双击 `Startup.cs` 文件。默认情况下，它将如下所示：

```csharp
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
    }

    public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
    {
        loggerFactory.AddConsole();

        if (env.IsDevelopment())
        {
            app.UseDeveloperExceptionPage();
        }

        app.Run(async (context) =>
        {
            await context.Response.WriteAsync("Hello World!");
        });
    }
}
```

请注意，此代码只是将 `"Hello World!"` 写入页面。这不太有用。为了使用静态 HTML 文件，我们需要安装 `Microsoft.AspNet.StaticFiles` NuGet 包。在解决方案资源管理器中右键单击 `TypeScriptSample` 项目，然后单击“管理 NuGet 包…”。接下来，选择“浏览”并在搜索框中输入 `AspNet.StaticFiles`，如图 10-3 所示。

![../images/416920_2_En_10_Chapter/416920_2_En_10_Fig3_HTML.jpg](img/416920_2_En_10_Fig3_HTML.jpg)

图 10-3 NuGet 包管理器

选择 `Microsoft.AspNet.StaticFiles` 并安装（接受所有弹出的对话框）。现在，修改 `Startup.cs` 中的代码以使用默认文件和静态文件。删除 Hello World 代码，并将其替换为 `app.UseDefaultFiles` 和 `app.UseStaticFiles`，如下所示（粗体部分）：

```csharp
public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
{
    loggerFactory.AddConsole();

    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
    }

    app.UseStaticFiles();
    app.UseDefaultFiles();
}
```

现在，我们将在 `wwwroot` 文件夹中设置项目结构。首先，通过右键单击 `wwwroot` 文件夹并单击“添加”➤“新建项”，向项目添加一个静态 HTML 文件。在左侧栏中，选择 ASP.NET Core 下的“Web”，选择“HTML 页面”，并将名称更改为 `Index`，如图 10-4 所示。

![../images/416920_2_En_10_Chapter/416920_2_En_10_Fig4_HTML.jpg](img/416920_2_En_10_Fig4_HTML.jpg)

图 10-4 添加新的 HTML 页面

现在，创建一个文件夹来存放从 TypeScript 文件输出的 JavaScript。通过右键单击 `wwwroot` 文件夹并选择“添加”➤“新建文件夹”来添加该文件夹。将新文件夹命名为 `js`。我们将配置 TypeScript 编译器，将所有 JavaScript 生成到此文件夹中。

## 使用 TypeScript 文件

由于 TypeScript 文件被编译为 JavaScript 文件，它们通常不会随站点一起部署。相反，编译（或更准确地说，转译）`.ts` 文件后输出的 JavaScript 将随站点一起部署。在本地调试时，会生成源映射，将 `.js` 文件映射回 `.ts` 文件。这允许 Google Chrome 等现代浏览器正确调试 TypeScript。

在示例项目中，我们将所有 TypeScript 文件维护在 `wwwroot` 文件夹之外的一个名为 `src` 的文件夹中，该文件夹位于项目的根目录。要创建此文件夹，请右键单击 `TypeScriptSample` 项目，然后选择“添加”➤“新建文件夹”。将文件夹命名为 `src`。确保此文件夹不在 `wwwroot` 文件夹中，并且不会随站点一起部署。

`src` 文件夹用于存放所有 TypeScript 文件。`wwwroot\js` 文件夹则用于存放编译后的 JavaScript 文件。那么，编译器如何知道 TypeScript 文件的位置以及将 JavaScript 编译到哪个文件夹呢？如前所述，我们将在 `tsconfig.json` 文件中指定这些信息。

右键单击 `src` 文件夹，然后依次单击“添加” ➤ “新建项”，将此文件添加到项目中。在左侧窗格中，依次选择“Web”下的“ASP.NET Core”，然后选择“TypeScript JSON 配置文件”，并将名称保留为 `tsconfig.json`，如图 10-5 所示。

![../images/416920_2_En_10_Chapter/416920_2_En_10_Fig5_HTML.jpg](img/416920_2_En_10_Fig5_HTML.jpg)

图 10-5 添加新的 `tsconfig.json` 文件

此 JSON 文件包含 TypeScript 的编译器选项。该文件的基础知识已在前面讨论过，本章未涉及许多选项。有关完整的选项列表，请浏览 [`www.typescriptlang.org/docs/handbook/tsconfig.json.html`](http://www.typescriptlang.org/docs/handbook/tsconfig.json.html)。以下是该文件的默认内容：

```json
{
  "compilerOptions": {
    "noImplicitAny": false,
    "noEmitOnError": true,
    "removeComments": false,
    "sourceMap": true,
    "target": "es5"
  },
  "exclude": [
    "node_modules",
    "wwwroot"
  ]
}
```

这些默认设置大多适用于示例项目。但它确实还需要一些额外的选项。表 10-1 列出了我们需要为此示例配置的一些选项。

表 10-1 TypeScript 编译器选项

| 选项 | 含义 |
| --- | --- |
| `compileOnSave` | 告知 IDE 在保存 TypeScript 文件时生成 JavaScript 文件 |
| `inlineSourceMap` | 将 TypeScript 源映射包含在 JavaScript 文件中。仅用于调试 |
| `inlineSources` | 创建一个同时包含 TypeScript 和 JavaScript 的 JavaScript 文件。仅用于调试 |
| `outDir` | 编译后的 JavaScript 文件保存到的目录 |
| `module` | 生成 JavaScript 时预期的模块加载系统。在我们的示例中，我们将使用“system”来指定 SystemJS。 |

出于本示例的目的，让我们用此示例中配置的设置替换默认的 `tsconfig.json` 文件：

```json
{
  "compileOnSave": true,
  "compilerOptions": {
    "noImplicitAny": false,
    "noEmitOnError": true,
    "removeComments": false,
    "inlineSourceMap": true,
    "inlineSources": true,
    "module": "system",
    "moduleResolution": "Node",
    "target": "es5",
    "outDir": "../wwwroot/js"
  },
  "exclude": [
    "node_modules",
    "wwwroot"
  ]
}
```

请注意，它没有列出所有 TypeScript 文件，也没有提供 TypeScript 文件的目录。默认情况下，包含 `tsconfig.json` 文件的目录被视为 TypeScript 文件的根目录。由于我们将 `tsconfig.json` 文件添加到了 `src` 目录，因此该目录被视为根目录。

最后，出于本示例的目的，我们指定 TypeScript 编译器应使用 SystemJS 模块加载器。当我们向 `Index.html` 文件添加引导代码时，我们将看到如何将其用于简单的应用程序。

## NPM 包

为了演示任何现代 Web 开发项目中的常见步骤，我们将使用 Node 的包管理器 (NPM) 将一些项目安装到我们的项目中。这个概念将在后续章节中大量使用，以引入我们的客户端框架。在此示例中，我们将使用 NPM 安装当前的 TypeScript 编译器以及一些用于 jQuery 的 TypeScript“类型定义”，我们将在示例中使用它们。“类型定义”背后的概念将在我们利用它们并开始使用 jQuery 时进行讨论。

Visual Studio 2017 原生支持 NPM，我们可以通过右键单击项目并选择“添加” ➤ “新建项”来开始在项目中使用 NPM。在左侧窗格中，依次选择“Web”下的“ASP.NET Core”，然后选择“NPM 配置文件”，并将名称保留为 `package.json`，如图 10-6 所示。

![../images/416920_2_En_10_Chapter/416920_2_En_10_Fig6_HTML.jpg](img/416920_2_En_10_Fig6_HTML.jpg)

图 10-6 添加新的 NPM 配置文件

将 `package.json` 添加到项目根目录后，您可以使用 Visual Studio 的编辑器修改默认文件内容，通过添加以粗体突出显示的行来包含两个 `devDependencies`：

```json
{
  "version": "1.0.0",
  "name": "asp.net",
  "private": true,
  "dependencies": {},
  "devDependencies": {
    "typescript": "3.5.3",
    "@types/jquery": "3.3.30"
  }
}
```

如前所述，NPM 的全部功能将在本书的其他章节中描述和演示，但现在，我们只是利用它来确保将 TypeScript 和 jQuery 的类型定义添加到我们的项目中。

一旦我们修改文件以包含这些行（并保存），Visual Studio 将自动检测更改并在后台执行 NPM，以确保指定的包已安装到您的项目中。如果您是 NPM 新手，您会在项目根目录的一个名为 `node_modules` 的文件夹中找到所有已安装的包。此文件夹在 Visual Studio 解决方案资源管理器中会自动隐藏，因此要查看它，您必须通过 Windows 资源管理器导航到您的项目文件夹。Visual Studio 确实为其解决方案资源管理器提供了一个不错的扩展，让开发人员直观地看到当前安装了哪些包。这可以在“依赖项”节点下看到，如图 10-7 所示。

![../images/416920_2_En_10_Chapter/416920_2_En_10_Fig7_HTML.jpg](img/416920_2_En_10_Fig7_HTML.jpg)

图 10-7 解决方案资源管理器“依赖项”节点

请注意，解决方案资源管理器中的“依赖项”节点用于显示通过 NPM 安装的依赖项以及通过 NuGet 安装的依赖项。

## 添加 TypeScript

至此，我们已经建立了一个空项目，并设置了一些基础结构，为我们的 TypeScript 演示做好了准备。现在，这些示例将保持简单，以演示 TypeScript 的语法，而无需对正在解决的问题进行大量解释。它们不会连接到任何 API 或将数据保存到数据源。本书后面的章节将在评估更强大的客户端框架时，演示如何在更高级的场景中使用 TypeScript 语言。

以下示例的前提是提供一个产品列表及其价格。价格取决于登录的客户类型。客户类型包括匿名、青铜、白银和黄金。这个简单的结构将用于解释 TypeScript 的优势。

要开始查看 TypeScript 的实际效果，请右键单击 `TypeScriptSample` 项目中的 `src` 文件夹，然后依次单击“添加” ➤ “新建项”。在左侧窗格中，依次选择“Web”下的“Web”，然后选择“TypeScript 文件”，并将其命名为 `ICustomer.ts`，如图 10-8 所示。

![../images/416920_2_En_10_Chapter/416920_2_En_10_Fig8_HTML.jpg](img/416920_2_En_10_Fig8_HTML.jpg)

图 10-8 添加 TypeScript 文件

在新文件中，我们将使用以下代码创建第一个 TypeScript 接口：

```typescript
export interface ICustomer {
    name: string;
    numberOfYearsCustomer: number;
    discountPercent(): number;
}
```

请注意在 `ICustomer` 实现中使用了 `export` 关键字。这表明我们将在其他文件中使用此接口，并且模块加载器应相应地准备它。

`ICustomer` 接口声明了两个变量和一个方法：一个 `string` 变量、一个 `number` 变量，以及一个返回数字的方法。如前所述，在讨论数据类型时，只需在 `name` 变量后添加“: `string`”即可告知编译器它是一个字符串。现在，如果我们尝试为 `name` 变量分配一个数字，就会收到编译错误。下一节将给出相关示例。

该文件编译后，对应的 JavaScript 代码会是什么样子？请记住，TypeScript 定义了开发者的意图。JavaScript 并不提供接口的概念。因此，保存此文件后，你将在 `TypeScriptSample\wwwroot\js` 文件夹中看到一个 `ICustomer.js` 文件。打开该文件，你会发现它是空的。TypeScript 会使用 `ICustomer` 接口来编译 TypeScript 的其他部分，但不会向客户端发送任何 JavaScript 代码。

## 类与继承

现在 `ICustomer` 接口已经完成，需要有一个或多个类来实现它。在我们的示例中，我们将创建一个 `BaseCustomer` 类，然后创建四个具体的 `ICustomer` 接口实现，这些实现从 `BaseCustomer` 继承基础功能。为此，右键单击 `TypeScriptSample` 项目中的 `src` 文件夹，然后依次单击“添加”➤“新建项”。在左侧导航栏中，选择“ASP.NET Core”下的“Web”，选择“TypeScript 文件”，并将其命名为 `CustomerBase.ts`。

将以下抽象类添加到 `CustomerBase.ts` 中：

```typescript
import { ICustomer } from "./ICustomer";

export abstract class CustomerBase implements ICustomer {
    name = "Customer Base";
    numberOfYearsCustomer = 0;
    discountPercent() {
        return .01 * this.numberOfYearsCustomer;
    }
}
```

此类实现了 `ICustomer` 接口。它还使用了 `abstract` 关键字来表明它不能直接实例化。再次强调，这仅仅定义了编码者的意图。编译器输出的 JavaScript 在运行时不会是抽象的。它仅用于编译目的。

`CustomerBase` 类的另一个关键点是使用了 `import` 关键字，表明它需要使用在另一个文件中定义的 `ICustomer` 接口。

保存此文件后，终于可以看到一些 JavaScript 代码了！打开 `TypeScriptSample\wwwroot\js\CustomerBase.js` 文件。它应该看起来像这样：

```javascript
"use strict";
var CustomerBase = (function () {
    function CustomerBase() {
        this.name = "Customer Base";
        this.numberOfYearsCustomer = 0;
    }
    CustomerBase.prototype.discountPercent = function () {
        return .01 * this.numberOfYearsCustomer;
    };
    return CustomerBase;
}());
```

如果你不熟悉 JavaScript，这段代码可能看起来有些陌生。它使用了构造函数、原型、模块和揭示模块等 JavaScript 模式。这段代码可读且易于理解，但对于大多数开发者来说，TypeScript 代码更易于读写。TypeScript 隐藏了编写良好、可维护的 JavaScript 所涉及的一些复杂性。

> **注意**
> 不要直接修改此 JavaScript 代码。与所有代码生成/编译工具一样，一旦 TypeScript 文件再次保存，它将覆盖此文件。对 JavaScript 文件所做的任何更改都将丢失。

仔细查看这段代码，你会发现它不包含任何类型注解，也没有对 `ICustomer` 接口的引用。事实上，它也没有验证或强制执行这些类型。这证明了 TypeScript 的许多特性仅对编译过程重要。

现在有了客户基类，我们将继续构建四个具体的客户实现。右键单击 `TypeScriptSample` 项目中的 `src` 文件夹，然后依次单击“添加”➤“新建项”。在左侧导航栏中，选择“ASP.NET Core”下的“Web”，选择“TypeScript 文件”，并将其命名为 `CustomerAnonymous.ts`，如图 10-9 所示。

![../images/416920_2_En_10_Chapter/416920_2_En_10_Fig9_HTML.jpg](img/416920_2_En_10_Fig9_HTML.jpg)

图 10-9 添加新的 `CustomerAnonymous.ts` 文件

将以下抽象类添加到 `CustomerAnonymous.ts` 中：

```typescript
import { CustomerBase } from "./CustomerBase";

export class CustomerAnonymous extends CustomerBase {
    name = "Valued Customer";
}
```

此类仅扩展了客户基类并更改了 `name` 值。如果示例是从 API 调用中检索客户，它可能会实例化此类的一个对象，并根据检索到的客户设置名称。现在有了客户接口、客户基类和一个匿名客户类。示例项目还需要包含 `CustomerBronze.ts`、`CustomerSilver.ts` 和 `CustomerGold.ts` 文件。按照之前创建 `CustomerAnonymous.ts` 文件的方式，在 `src` 目录中创建这些文件。每个文件的内容如下所示：

**CustomerBronze.ts**

```typescript
import { CustomerBase } from "./CustomerBase";

export class CustomerBronze extends CustomerBase {
    name = "Bronze Customer";
}
```

# TypeScript 类继承与视图模型

## 客户类实现

```typescript
import { CustomerBase } from "./CustomerBase";

export class CustomerBronze extends CustomerBase {
    name = "Bronze Customer";
    numberOfYearsCustomer = 5;
}
```

### CustomerSilver.ts

```typescript
import { CustomerBase } from "./CustomerBase";

export class CustomerSilver extends CustomerBase {
    name = "Silver Customer";
    numberOfYearsCustomer = 10;
}
```

### CustomerGold.ts

```typescript
import { CustomerBase } from "./CustomerBase";

export class CustomerGold extends CustomerBase {
    name = "Gold Customer";
    numberOfYearsCustomer = 15;

    discountPercent() {
        return .20;
    }
}
```

青铜和白银客户只是简单地扩展了基类并重置了一些基类属性。这没什么特别的。黄金客户重置了属性，但它还重写了 `discountPercent` 方法。基类根据客户成为客户的年数来计算折扣百分比。该函数如下所示：

```typescript
discountPercent() {
    return .01 * this.numberOfYearsCustomer;
}
```

无论黄金客户成为客户多久，他们都将获得 20% 的折扣。这在面向对象编码模式中非常常见，并体现了多态性的概念。黄金客户类的行为与其他所有客户都不同。

请注意，每个具体的客户类型（匿名、青铜、白银和黄金）都导入了基类（`CustomerBase`）并继承了其核心功能。它们中的每一个也都通过这个基类实现了 `ICustomer` 接口，尽管它们没有显式指定。

示例项目现在应该类似于图 10-10。

![../images/416920_2_En_10_Chapter/416920_2_En_10_Fig10_HTML.jpg](img/416920_2_En_10_Fig10_HTML.jpg)

**图 10-10** 当前解决方案

## 添加产品列表

连接 TypeScript 示例的下一步是添加几个与管理产品列表相关的类，然后通过一个视图模型类将所有内容连接起来。一旦所有 TypeScript 代码就位，我们将向 `Index.html` 文件添加代码以引导所有内容，然后调试整个过程，确保一切正常运行。

让我们首先添加一个 TypeScript 文件，该文件将代表我们的“视图模型”或用于管理用户界面的核心代码。为此，右键单击 TypeScriptSample 项目中的 `src` 文件夹，然后依次单击“添加”➤“新建项”。在左侧导航栏中，选择“ASP.NET Core”下的“Web”，选择“TypeScript 文件”，并将其命名为 `IndexVM.ts`，如图 10-11 所示。

![../images/416920_2_En_10_Chapter/416920_2_En_10_Fig11_HTML.jpg](img/416920_2_En_10_Fig11_HTML.jpg)

图 10-11 添加一个新的 `IndexVM.ts` 文件

现在，在 `src` 文件夹内创建 `indexVM` 类。在此文件中，我们需要实例化一个全局变量，以便从页面中访问它：

```typescript
export class IndexVm {
}

export let indexVmInstance = new IndexVm();
```

`IndexVM.ts` 文件需要运行一些逻辑，以便在页面加载时实例化客户类。它还需要访问页面上的某些 HTML 元素并设置它们的值。有什么比使用 jQuery 更好的方法呢？jQuery 虽然有些失宠，但它仍然是进行一些简单页面操作的好方法。jQuery 是一个被广泛采用的第三方 JavaScript 库，与 TypeScript 语言没有直接关系。然而，与所有 JavaScript 文件一样，它可以通过 `script` 标签添加到页面中。这将使其对所有后续的 JavaScript 代码可用。那么，我们如何在使用 TypeScript 的同时使用它（或任何第三方 JavaScript 框架）而不产生编译错误呢？有几种方法可以实现这一点，如果你一直留意的话，我们已经为在项目中使用 jQuery 打下了一些基础。

首先，要使用像 jQuery 这样的第三方库，我们可以简单地从本地或远程（例如 CDN）源加载该库，然后直接从 TypeScript 中使用它。对于 jQuery，我们知道 `$` 符号是所有功能的根。为了允许我们使用 jQuery 的 `$` 而不引起 TypeScript 编译错误，我们需要包含所谓的*环境声明*。如果我们将以下代码行添加到文件顶部（或项目中始终加载的其他位置）：

```typescript
declare var $: any;
```

使用 TypeScript 的 `declare` 关键字，我们基本上告诉 TypeScript 编译器我们想要使用 `$` 符号，并且它应该被类型化为 `any`。这允许我们使用 `$`，并强制 TypeScript 编译器在访问此符号上的属性或函数时跳过任何类型检查。使用这种模式，我们在使用 `$` 时不会获得任何 IDE 智能感知或编译时验证。如果我们不小心打错字或以其他方式错误地使用它，我们只有在代码执行且浏览器记录错误时才会知道。

使用 `declare` 关键字，我们可以全局声明任何关键字可用且安全。当我们知道第三方 JavaScript 库的全局类名称时，这是一种快速简便的使用方法。

如果我们想使用像 jQuery 这样的库，并享受 TypeScript 提供的类型安全和智能感知，该怎么办？为此，我们需要找到 TypeScript 的“类型定义”文件，或者自己编写。在环境声明行中，我们指定 `$` 应被视为 `any` 类型。如果我们有一个 TypeScript 接口（或一组接口）定义了 `$`（如 jQuery 自己的 JavaScript 文件中实现的那样）的所有数据类型和方法签名，我们就可以使用它，并且 TypeScript 编译器将确保我们正确使用 `$`，并且所有调用都传递给实际的 jQuery 实现。这将是最佳方案。在 TypeScript 世界中，这个解决方案是通过“类型定义”文件或库来实现的。为了演示这个概念，让我们看看我们已经为 jQuery 设置了什么。

首先，当我们配置 NPM 将包加载到项目中时，我们在 `package.json` 中指定的两个包之一是：

```json
"@types/jquery": "1.10.31"
```

此包包含一个社区构建的 TypeScript 接口库，用于匹配 jQuery 库的签名。此包中加载的文件会自动下载到项目中的 `node_modules/@types/jquery` 文件夹中。TypeScript（以及大多数 IDE）会自动引用 `node_modules/@types` 文件夹下的类型定义。使用 `tsconfig.json` 文件，你可以调整此设置以显式指定要包含或排除的类型定义。在我们的示例中，我们不更改任何设置，并接受包含所有内容的默认行为。

TypeScript“类型定义”文件的标准命名约定是使用 `*.d.ts` 扩展名。这有助于将仅包含第三方 JavaScript 库类型接口的文件与包含实际应用程序代码的文件区分开来。如果你使用 Windows 资源管理器浏览到 `node_modules/@types/jquery` 文件夹，你会发现所有 jQuery 接口都包含在一个名为 `jquery.d.ts` 的文件中。

现在我们已经确保 `package.json` 包含了 jQuery 类型，我们可以看看拥有这些文件的好处。如果你打开 `IndexVM.ts` 文件并在文件末尾输入一个 `$`，你将看到一个非常强大的智能感知实现，它指示了 jQuery 包含哪些功能。这可以在图 10-12 中看到。

![../images/416920_2_En_10_Chapter/416920_2_En_10_Fig12_HTML.jpg](img/416920_2_En_10_Fig12_HTML.jpg)

图 10-12
带有 jQuery 类型定义的智能感知

如果你想了解第三方 JavaScript 库的 TypeScript 类型定义文件的数量，可以在网站 [`http://definitelytyped.org/`](http://definitelytyped.org/) 上查看。社区已经启动了一个公共 GitHub 仓库，目前为超过 1,700 个 JavaScript 库提供了类型定义。这使得将它们包含在你的 TypeScript 项目中并享受它们提供的所有类型安全和信息变得非常容易。

现在是时候开始构建一个简单的 UI 来执行 TypeScript 了。打开 TypeScriptSample 项目 `wwwroot` 文件夹中的 `Index.html` 页面。此文件的默认内容包含一些基本的 HTML，如下所示：

首先，我们需要引用 jQuery，因为示例应用程序将使用它。我们将使用内容分发网络（CDN）来引用它。CDN 取代了在示例项目中下载和提供 jQuery 文件的过程。出于性能原因，最佳做法是在 `body` 标签底部引用脚本。将 jQuery CDN 的引用添加到 `body` 标签中，如下面加粗的代码片段所示：

通常，你还会将项目中拥有的每个单独的 JavaScript 文件引用到 HTML 的同一区域。在我们的示例中，我们将重点介绍 SystemJS 模块加载器，以及如何使用它来简化加载复杂的 TypeScript 项目。为此，我们需要包含对 `system.js` 库本身的引用，我们将再次使用 CDN。这可以通过添加加粗突出显示的 `script` 标签来实现：

注意
这些 `script` 标签的顺序很重要。JavaScript 是一种解释型语言，将按顺序加载。当一个 `.js` 文件引用一个类、变量或函数时，它必须由之前的 `.js` 文件定义。

接下来，我们需要添加几行代码来配置 SystemJS，并告诉它打开我们应用程序的“入口点”。我们示例的入口点将是 IndexVM 文件。SystemJS 的设置在此代码片段中指定：

```
System.config({
    defaultJSExtensions: true
});
System.import('./js/indexvm.js');
```

`System` 类是 SystemJS 的根对象，在第一行代码中，我们配置了模块加载器，使其查找扩展名为 `*.js` 的模块。请记住，我们的 TypeScript 代码是在编译时编译的，并保存到 `wwwroot/js` 文件夹中。TypeScript 转译器生成的每个文件都将与源 TypeScript 文件同名，但扩展名为 JS。这一行代码确保我们的模块能被正确找到（因为我们的 TypeScript 文件中的 `import` 语句没有指定扩展名）。下一行代码调用了 `System.import`，并指定了作为应用程序入口点的文件：`indexvm.js`。如前所述，我们编写的每个 TypeScript 文件最终都会通过 `import` 语句（通常位于文件顶部）声明其自身的依赖关系。SystemJS 可以利用这些依赖声明按需加载任何所需的文件。因此，我们无需为任何单独的 TypeScript/JavaScript 文件（包括 IndexVM）添加 `script` 标签，而是告诉 SystemJS 从我们的入口点开始，并让其他所有内容按需加载。在更健壮的系统和构建流程中（例如使用 WebPack 的流程），我们会考虑不同的模块和打包策略，但对于这个示例，我们只需启动 `indexVM.js`，其他所有内容都会相应地加载。随着添加更多文件以及复杂性的增长，我们可能永远不需要修改用于引导/加载应用程序的初始脚本。

现在，我们的 `script` 标签已正确设置，并且 SystemJS 配置也已添加，我们可以向 `index.html` 文件添加更多标签。在页面中添加一些 HTML 元素，用于保存客户名称（如下面加粗的代码片段所示）、一些用于更改客户类型的按钮，以及一个用于显示产品列表的占位符。这些元素以粗体显示如下：

```
Login as Bronze
Login as Silver
Login as Gold
Product List
Welcome
System.config({
    defaultJSExtensions: true
});
System.import('./js/indexvm.js');
```

添加了基本的 `Index.html` 实现后，我们现在可以开始向 `src/IndexVM.ts` 文件添加代码，并开始查看示例项目到目前为止的结果。

向 IndexVM 文件添加代码的第一步是包含必要的 `import` 语句，这些语句将允许我们使用已在其他文件中实现的类和接口。你可以通过将以下代码添加到 `IndexVM.ts` 文件的顶部来实现这一点：

```
import { CustomerBase } from "./CustomerBase";
import { ICustomer } from "./ICustomer";
import { CustomerBronze } from "./CustomerBronze";
import { CustomerGold } from "./CustomerGold"
import { CustomerSilver } from "./CustomerSilver";
import { CustomerAnonymous } from "./CustomerAnonymous";
```

将这些导入语句放在文件顶部，可以告诉 TypeScript 编译器在哪里可以找到我们可能在此文件中使用的任何指定类或接口的实现细节。它们还告诉 SystemJS，此文件中的代码依赖于那些其他文件中导出的功能，以便 SystemJS 知道要加载它们。

接下来，让我们继续向 IndexVM 添加一些代码，以存储当前用户的私有实例，以及一个使用 jQuery 在屏幕上显示当前用户信息的方法：

```
export class IndexVm {
    private currentCustomer: ICustomer = new CustomerAnonymous();

    setWelcomeMsg() {
        var msg = `Welcome ${this.currentCustomer.name}`;
        $("#customerName")[0].innerText = msg;
    }
}
```

请注意，`currentCustomer` 变量的类型是 `ICustomer`。这允许应用程序将此变量设置为任何实现了此接口的客户。稍后，示例将利用这一点在匿名、青铜、白银和黄金客户之间切换。

最后一步是在页面加载时调用 `setWelcomeMsg` 方法，如下面加粗的代码所示。此代码应位于当前 IndexVM 文件的末尾（但不在 `IndexVM` 类内部）：

```
export let indexVmInstance = new IndexVm();
$(document).on('ready', () => {
    indexVmInstance.setWelcomeMsg();
});
```

# 调试 TypeScript

现在，我们准备运行应用程序，并查看代码的基本运行版本。按 `F5` 运行应用程序。它应该看起来像图 10-13。

![../images/416920_2_En_10_Chapter/416920_2_En_10_Fig13_HTML.jpg](img/416920_2_En_10_Fig13_HTML.jpg)

图 10-13 应用程序的初始测试

非常令人兴奋！应用程序正在显示匿名客户的名称。这是 `IndexVm` 类中 `currentCustomer` 变量的默认值。

可以使用现代浏览器提供的任何开发者工具来调试 TypeScript。请记住，本章前面我们设置了 `tsconfig.json` 文件，以在 `.js` 文件中包含源映射。TypeScript 调试之所以成为可能，正是由于这些源映射。本节将使用 Chrome 浏览器来演示调试。如果你使用的浏览器具有支持 TypeScript 调试的开发者工具，你可以使用你喜欢的任何浏览器。

首先，在 Visual Studio 中按 `F5` 运行应用程序。应用程序在浏览器中打开后，按 `F12` 启动开发者工具。接下来，单击开发者工具顶部菜单中的“Sources”（源代码）选项卡。请注意，`js` 和 `src` 文件夹都存在，如图 10-14 所示。

![../images/416920_2_En_10_Chapter/416920_2_En_10_Fig14_HTML.jpg](img/416920_2_En_10_Fig14_HTML.jpg)

图 10-14 TypeScript 源代码

单击 `src` 文件夹下的 `IndexVM.ts` 文件将其打开。此文件看起来与解决方案中的 TypeScript 文件完全一样。在第 8 行的 `setWelcomeMsg` 函数的 `msg` 变量声明处添加一个断点，如图 10-15 所示。

![../images/416920_2_En_10_Chapter/416920_2_En_10_Fig15_HTML.jpg](img/416920_2_En_10_Fig15_HTML.jpg)

图 10-15 设置断点

刷新页面，你将看到 TypeScript 中的断点被命中。如果将鼠标悬停在返回的 `currentCustomer` 变量上，你将看到该变量中的值，如图 10-16 所示。

![../images/416920_2_En_10_Chapter/416920_2_En_10_Fig16_HTML.jpg](img/416920_2_En_10_Fig16_HTML.jpg)

图 10-16 断点命中

显示匿名客户的名称是一个好的开始。现在，示例将添加在不同客户之间切换的功能，并显示带有每种客户价格的产品列表。我们将继续添加在客户之间切换的功能。该示例旨在展示 TypeScript 的工作原理，而不是提供一个复杂的登录和安全系统。因此，它将简单地在页面上添加一个按钮，模拟每种客户类型的登录。我们在上次对 `index.html` 文件进行更改时，已经添加了必要按钮的 HTML。现在，我们将继续将这些按钮连接起来，并允许用户在 `IndexVM` 类中更改客户类型。

在 `TypeScriptSample` 项目下的 `src` 文件夹中打开 `IndexVm.ts` 文件。为每种客户类型添加一个方法，该方法反映该客户的登录逻辑，如下面加粗的代码片段所示：

```typescript
export class IndexVm {
    private currentCustomer: ICustomer = new CustomerAnonymous();

    loginBronze() {
        this.currentCustomer = new CustomerBronze();
        this.setWelcomeMsg();
    }

    loginSilver() {
        this.currentCustomer = new CustomerSilver();
        this.setWelcomeMsg();
    }

    loginGold() {
        this.currentCustomer = new CustomerGold();
        this.setWelcomeMsg();
    }

    setWelcomeMsg() {
        var msg = `Welcome ${this.currentCustomer.name}`;
        $("#customerName")[0].innerText = msg;
    }
}
```

为了让用户能够点击 HTML 中定义的按钮，我们将使用 jQuery 来响应用户交互。在本书后续章节中，我们将演示 Angular、React 和 Vue 等各种 UI 框架如何简化此类交互，但目前 jQuery 足以满足我们的需求。处理按钮点击事件的代码以粗体突出显示：

```typescript
export let indexVmInstance = new IndexVm();

$(document).on('ready', () => {
    indexVmInstance.setWelcomeMsg();
});

$('#loginBronze').on('click', () => {
    indexVmInstance.loginBronze();
});

$('#loginSilver').on('click',  () => {
    indexVmInstance.loginSilver();
});

$('#loginGold').on('click', () => {
    indexVmInstance.loginGold();
});
```

在 Visual Studio 中按 `F5` 运行应用程序。点击每种客户类型的登录按钮。注意欢迎消息会随客户类型而变化。`setWelcomeMsg` 方法根据 `currentCustomer` 的设置提供不同的结果。之所以能够实现这一点，是因为每种客户类型都通过 `CustomerBase` 类实现了 `ICustomer` 接口。图 10-17 显示了点击“以 Silver 身份登录”按钮后的结果。

![../images/416920_2_En_10_Chapter/416920_2_En_10_Fig17_HTML.jpg](img/416920_2_En_10_Fig17_HTML.jpg)

图 10-17 Silver 客户类型已登录

如果我们尝试将 `IndexVM.ts` 文件中的 `currentCustomer` 变量设置为字符串，会发生什么？这会产生编译错误，因为 `currentCustomer` 变量的类型是 `ICustomer`。在纯 JavaScript 中，只有运行应用程序并点击按钮后，你才会发现这个错误。在编译时而不是运行时捕获这类错误要好得多。这是 TypeScript 中类型安全的一个示例。通过告诉 TypeScript 编译器 `currentCustomer` 变量的类型是 `ICustomer`，我们可以在运行时之前检测到错误。当应用程序规模扩大，并且有数百行代码分布在多个 TypeScript 文件中时，这变得非常方便。

# 通过添加产品列表完成应用程序

到目前为止，示例应用程序已经展示了 TypeScript 的许多关键特性。现在，利用更多这些特性来显示一些产品及其价格，从而完成应用程序。为此，我们需要在项目的 `src` 文件夹下添加两个 TypeScript 文件。这些文件将命名为 `IProduct.ts` 和 `Product.ts`，每个文件的代码如下：

```typescript
// IProduct.ts
import { ICustomer } from "./ICustomer";

export interface IProduct {
    name: string;
    currentPrice(customer: ICustomer);
}
```

```typescript
// Product.ts
import { IProduct } from "./IProduct";
import { ICustomer } from "./ICustomer";

export class Product implements IProduct {
    name = "";
    private basePrice = 0.0;

    constructor(nameValue: string, basePriceValue: number) {
        this.name = nameValue;
        this.basePrice = basePriceValue;
    }

    currentPrice(customer: ICustomer) {
        let discount = this.basePrice * customer.discountPercent();
        return this.basePrice - discount;
    }
}
```

# 产品类实现与前端集成

这个产品类实现了 `IProduct` 接口。`Product` 实例的初始状态在类构造函数中配置。它有一个私有变量 `basePrice`，只能由构造函数设置。`currentPrice` 方法使用客户变量中的折扣和私有变量 `basePrice` 来计算并返回价格。

产品接口和类现已完成。接下来，我们需要修改 `Index.html` 和 `IndexVM.ts` 文件以加载一些产品。为此，我们将再次使用 jQuery 来修改一个 HTML 元素，该元素我们已经添加到 `Index.html` 文件中。特定客户的产品列表将显示在粗体显示的 `<table>` 元素中：

```
TypeScript Sample

Login as Bronze

Login as Silver

Login as Gold

Product List

Welcome

System.config({
    defaultJSExtensions: true
});

System.import('./js/indexvm.js');
```

要构建并显示表格，请打开位于 TypeScriptSample 项目 `src` 文件夹中的 `IndexVM.ts` 文件。此代码将创建一个产品列表并将其加载到页面上。在 `IndexVm` 类中，将相应的 `import` 语句添加到文件顶部。接下来，创建一个私有数组变量来保存产品列表。同时，创建一个私有方法来加载产品，以及一个公共方法来显示该列表。最后，在页面加载时以及登录新客户类型时调用显示列表的方法。这些新增内容在以下粗体代码片段中显示：

```
import { IProduct } from "./IProduct"
import { Product } from "./Product"

export class IndexVm {
    private currentCustomer: ICustomer = new CustomerAnonymous();
    private productList: Array = new Array(0);

    loginBronze() {
        this.currentCustomer = new CustomerBronze();
        this.setWelcomeMsg();
        this.displayProducts();
    }

    loginSilver() {
        this.currentCustomer = new CustomerSilver();
        this.setWelcomeMsg();
        this.displayProducts();
    }

    loginGold() {
        this.currentCustomer = new CustomerGold();
        this.setWelcomeMsg();
        this.displayProducts();
    }

    displayProducts() {
        this.loadProducts();
        let htmlToDisplay: string = "Product NamePrice";
        this.productList.forEach(product => {
            htmlToDisplay += `${product.name}${product.currentPrice(this.currentCustomer)}`;
        });
        $("#productsTable")[0].innerHTML = htmlToDisplay;
    }

    private loadProducts() {
        this.productList.length = 0;
        this.productList.push(new Product("Product 1", 100.00));
        this.productList.push(new Product("Product 2", 200.00));
        this.productList.push(new Product("Product 3", 300.00));
        this.productList.push(new Product("Product 4", 400.00));
        this.productList.push(new Product("Product 5", 500.00));
        this.productList.push(new Product("Product 6", 600.00));
        this.productList.push(new Product("Product 7", 700.00));
        this.productList.push(new Product("Product 8", 800.00));
        this.productList.push(new Product("Product 9", 900.00));
        this.productList.push(new Product("Product 10", 1000.00));
    }

    setWelcomeMsg() {
        var msg = `Welcome ${this.currentCustomer.name}`;
        $("#customerName")[0].innerText = msg;
    }
}
```

## 总结

本章介绍了 TypeScript 的基本语法和设置。虽然 TypeScript 是众多 JavaScript 转译器之一，但它在极短的时间内获得了巨大的流行度。TypeScript 为核心 JavaScript 语言增加了许多强大的功能，允许开发者利用这些功能，同时仍然能够将原始 JavaScript 部署到没有现代浏览器的环境中。关键要记住，TypeScript 是“为 JavaScript 增加功能”。TypeScript 语法构建在 JavaScript 语法之上，所有代码最终都会被转译成原始 JavaScript，并针对你想要的任何 JavaScript 版本。这也使得在使用 TypeScript 的同时，仍然可以轻松地集成第三方 JavaScript 库。

TypeScript 语言提供的能力远不止本章这个简短的介绍性章节所讨论的内容。微软的在线文档和教程是进一步学习和拓宽 TypeScript 语言知识的绝佳途径。可以在这里找到：[`www.typescriptlang.org/docs/`](https://www.typescriptlang.org/docs/)。TypeScript 正在不断发展，在撰写本文时，其版本为 3.5.3。TypeScript 的生态系统非常活跃，新的产品和库不断发布，使开发者能够更好地利用这门语言。

本书的其余章节将利用 TypeScript 来演示几个客户端 UI 框架。在这些章节中，你将通过“实际应用”来进一步了解 TypeScript，这些章节实现的用户界面比本章使用的要高级得多。

## 11. 使用 Angular 构建 Spy Store Web 应用程序

### 涵盖内容

有许多不同的资源，包括 Angular 团队的详尽文档，可以用来指导你创建 Angular 应用程序。本章的目的不是成为 Angular 的全面指南，而是专注于 ASP.NET Core，以及 Angular 与后续章节中介绍的其他单页应用程序框架之间的常见可比差异。

为此，本章将带你完成使用 Angular 创建之前使用过的 SpyStore 应用程序的过程。本章将在创建 SpyStore 应用程序的整个过程中突出 Angular 的核心组件。它将尝试指出 Angular 中可能未涵盖的其他功能，以便引导读者关注未来可能研究的领域。在本章中，Angular 可能会简称为 Angular；如果指的是 AngularJS，则会明确说明。此外，Angular 是一个开源产品，可能会发生变化。所有信息均基于发布时的产品状态。

### 创建一个新的 Visual Studio Core 项目

创建 Angular 应用程序的方法有很多种。鉴于本书的重点是 ASP.NET Core 和 Visual Studio，本章将专门介绍如何使用 Visual Studio 创建新的 Angular 应用程序。首先，打开 Visual Studio 并创建一个新项目。在新项目对话框中，如图 11-1 所示，选择一个新的 **ASP.NET Core Web 应用程序 (.NET Core)**，然后单击 **确定**。

![../images/416920_2_En_11_Chapter/416920_2_En_11_Fig1_HTML.jpg](img/416920_2_En_11_Fig1_HTML.jpg)

**图 11-1**
创建新项目的对话框

确认选择后，将出现一个 **配置新项目** 对话框。为项目指定名称和位置后，单击 **创建**。项目配置完成后，将出现一个 **新建 ASP.NET Core Web 应用程序** 对话框，如图 11-2 所示。在此对话框中，选择 **Angular** 项目，然后单击 **确定**。这将创建一个新项目，并自动启动包还原过程。至此，你拥有了一个普通的 ASP.NET Core 应用程序，可以启动它，但尚未向项目添加任何特定于 Angular 的内容。

![../images/416920_2_En_11_Chapter/416920_2_En_11_Fig2_HTML.jpg](img/416920_2_En_11_Fig2_HTML.jpg)

**图 11-2**
创建新项目对话框的第二页

**注意**
有多种方法可以开始使用 Angular。随着 Angular 的发布，团队创建了一个新的 Angular 命令行界面 (`CLI`) 工具。此工具可用于创建初始项目，以及 Angular 使用的许多常见组件、指令和服务。有关 Angular `CLI` 的更多信息，请参阅在线文档：[`https://cli.angular.io/`](https://cli.angular.io/)。此方法不需要 Visual Studio 或 ASP.NET，许多团队使用此技术与 `VSCode`（Visual Studio 的轻量级编辑器同类产品）配合使用。

### ASP.NET 项目文件

项目最初创建时，是一个带有 `ClientApp` 文件夹的基本 ASP.NET Core MVC 应用程序。此时，在 Visual Studio 中单击“播放”按钮将在浏览器中启动新应用程序，你的第一个 Angular 项目就设置好了。在探索 Angular 代码之前，让我们先了解如何在 `Startup.cs` 文件中设置 ASP.NET 以启用 Angular。

### Startup 类

`Startup.cs` 文件中的大部分代码将类似于本书前面看到的 ASP.NET MVC 应用程序的配置。在 `Configure` 方法内部，添加了两行新代码。第一行 `app.UseSpaStaticFiles()` 告诉 ASP.NET 使用在 `ConfigureService` 方法中的 `AddSpaStaticFiles` 下声明的静态文件。添加到 Startup 文件中用于启用 Angular 的最后一部分是 `app.UseSpa` 行。这一行告诉路由引擎允许 Angular 处理任何未被 MVC 或静态文件声明捕获的路由。正如其文档所示，这一行应该放在链的末尾，以免干扰其他路由。

### 理解 App 组件设置

现在我们已经了解了 ASP.NET 主机应用程序是如何设置的，是时候了解应用程序的 Angular 部分了。新的项目模板会自动创建以下项目，我们将用于我们的应用程序：

*   一个 `index.html` 页面
*   应用程序浏览器引导程序
*   主应用程序模块
*   根应用程序组件和模板 HTML

下一节将逐一介绍这些组件，以理解它们的作用，因为它们将作为 SpyStore 应用程序的起点。

### 理解根 index.html 页面

Angular 应用程序从一个带有根组件的基本 html 页面开始。在 Visual Studio 中，你会在 `ClientApp/src` 文件夹中看到一个 `index.html` 文件。最新版本的 Angular 附带了 Webpack，它简化了这段代码，使其几乎为空。`index.html` 中的关键项是 `<base href="/"/>` 标签以及 `<app-root>` 组件，该组件引用了本章后面提到的应用程序组件起点：>)。带有 `<app-root>` 的 `<base href="/" />` 行告诉 html 解析器，无论当前 URL 是什么，它都应该对所有相对链接使用根“/”目录。如果你将项目部署到站点的子文件夹中，则应更新此地址。

项目发布后，会创建一个 `ClientApp/dist` 文件夹，其中包含一个更新后的 `index.html` 文件，该文件引用了相关的 JavaScript 文件。这个修改后的 `index.html` 文件也可以通过运行应用程序并查看页面源代码来查看，如图 11-3 所示。

![../images/416920_2_En_11_Chapter/416920_2_En_11_Fig3_HTML.jpg](img/416920_2_En_11_Fig3_HTML.jpg)

图 11-3
经 webpack 构建后的 index.html 文件

从生成的 HTML 中可以看出，webpack 自动包含了原始文件中没有的 `script` 标签。这些脚本文件由 webpack 自动打包。相关配置可以在 `ClientApp` 文件夹内的 `angular-cli.json` 文件中找到。有关 webpack 的更多信息，请参阅关于 JavaScript 工具的第 9 章。

你可以修改此 `index.html` 文件以满足项目的需求。在我们即将构建的 `spystore` 应用程序中，我们将添加自己的样式表。对于 SpyStore 应用程序，只有一个 CSS 文件。要添加它，请在页面的 `<head>` 中创建一个新的 `<link />`，如下所示：

```

此文件需要放置在指定的 `wwwroot` 文件夹下的 `css` 文件夹中。下一步是创建应用程序模块和根组件。

## 理解根应用组件

`index.html` 页面中的 `<app-root>` 元素代表根组件。要理解根组件的实现，你需要查看 TypeScript 中的根组件。为此，请打开 `src/app` 文件夹中名为 `app.component.ts` 的文件。在此文件中，包含以下代码：

```typescript
import { Component } from '@angular/core';
@Component({
selector: 'app-root',
templateUrl: './app.component.html',
styleUrls: ['./app.component.css']
})
export class AppComponent {
title = 'app';
}}
```

这段代码包含一个基本的 `AppComponent` 类；使其工作的关键是 `@Component` 装饰器，它定义了组件的两个重要细节。第一个是选择器，它是一种标准的 CSS 选择器表示法。在这种情况下，`app-root` 代表任何具有该名称的标签。第二个是文件的 `templateUrl`，它代表视图的 HTML。最后一个参数是 `styleUrls`，它是可选的，实际上在稍后展示的 SpyStore 演示应用程序中并未使用。

根组件的 `app.component.html` 模板位于同一目录中。此文件包含应用程序导航栏以及主要内容区域，该区域将通过内置的 Angular 路由（将在后续章节中描述）被其他页面的内容替换。应用程序组件中的 `<router-outlet>` 标签指示了这些页面应被渲染的位置。

## 理解应用程序模块

应用程序根组件和 HTML 定义了应用程序的视觉方面，但为了将它们连接起来，你需要引导一个主应用程序模块。这由 `app.module.ts` 文件处理。在该文件中，你将看到类似于以下的代码：

```typescript
// 为简洁起见，移除了导入语句
@NgModule({
declarations: [
AppComponent,
NavMenuComponent,
HomeComponent,
CounterComponent,
FetchDataComponent
],
imports: [
BrowserModule.withServerTransition({ appId: 'ng-cli-universal' }),
HttpClientModule,
FormsModule,
RouterModule.forRoot([
{ path: ", component: HomeComponent, pathMatch: 'full' },
{ path: 'counter', component: CounterComponent },
{ path: 'fetch-data', component: FetchDataComponent },
])
],
providers: [],
bootstrap: [AppComponent]
})
export class AppModule { }
```

`AppModule` 类完全是空的。同样重要的部分是装饰器。这个 `@NgModule` 装饰器包含了许多选项，如 [`https://angular.io/docs/ts/latest/guide/ngmodule.html`](https://angular.io/docs/ts/latest/guide/ngmodule.html) 所述。模板中包含的示例包括 `imports`，它声明了任何外部/框架模块，以及要包含的任何本地代码和组件的导入；`declarations`，它告诉应用程序运行所需的内容；以及一个 `bootstrap` 属性，它告诉应用程序哪个组件是根组件。

## 创建 Angular 引导程序

现在，应用程序已经有了根组件和模块定义，最后一步是引导应用程序。为此，你会在 `src` 目录中看到一个 `main.ts` 文件。此文件包含以下代码，用于引导应用程序并设置应用程序外部的任何提供者：

```typescript
import { enableProdMode } from '@angular/core';
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppModule } from './app/app.module';
import { environment } from './environments/environment';
export function getBaseUrl() {
return document.getElementsByTagName('base')[0].href;
}
const providers = [
{ provide: 'BASE_URL', useFactory: getBaseUrl, deps: [] }
];
if (environment.production) {
enableProdMode();
}
platformBrowserDynamic(providers).bootstrapModule(AppModule)
.catch(err => console.log(err));
```

至此，你已经了解了构成基本 Angular 应用程序的所有部分。为了继续，最好回顾一下 Angular 的一些核心概念。下一节将重点介绍本章剩余部分将使用的概念，并将用于构建 SpyStore Angular 应用程序。

> **注意**
> 本书重点介绍与创建 SpyStore 应用程序相关的 Angular 概念。有关 Angular 的完整教程，请参阅 [`http://angular.io`](http://angular.io) 上的文档。

## 核心概念

Angular 作为一个单页应用程序框架，在构建应用程序之前需要理解许多核心概念。表 11-1 概述了本节将介绍的概念，这些概念将在本章剩余部分用于构建 SpyStore Angular 应用程序。

**表 11-1 Angular 开发的核心概念**

| 核心概念 | 概念概述 |
| :--- | :--- |
| 应用程序初始化 | 也称为引导，通过启动提供给引导程序的主模块来初始化应用程序。此过程还管理依赖注入容器。 |
| 组件 | 组件是 Angular 的新部分，由视图和视图逻辑组成，类似于之前版本 Angular 中的指令。 |
| 服务 | 服务是一种在多个组件之间抽象和共享代码的机制。在 SpyStore 应用程序中，服务主要用于访问 SpyStore 服务 API。服务的生命周期由依赖注入容器管理。 |
| 模板 | 模板是 Angular 中的一项功能，允许根据组件逻辑显示数据和操作 HTML。存在用于处理对象和事件与组件之间的入站和出站绑定的机制。 |
| 路由 | 路由允许在应用程序中加载多个页面。在 SpyStore 应用程序的情况下，主根组件包含一个出口，所有其他组件都可以通过该出口加载，从而创建你在传统应用程序中看到的典型导航。 |

## 应用程序初始化

正如在入门应用程序中所见，应用程序初始化围绕两个核心功能：声明模块和引导应用程序。首先，让我们看看如何声明一个模块。

模块是 Angular 应用的构建块。它们允许开发者将服务、指令和组件组合成逻辑分组，并将其定义为一个层级结构，其中所有导入和依赖项都汇总到父模块。要使用 TypeScript 在 Angular 中定义模块，请导出一个空类，并像下面这样为该类添加 `@NgModule` 装饰器：

```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { AppComponent } from './app.component';
@NgModule({
imports: [ BrowserModule ],
declarations: [ AppComponent  ],
bootstrap: [ AppComponent  ]
})
export class AppModule {
}
```

`@NgModule` 装饰器接受一个参数，即模块的配置。一个新的基于浏览器的应用的基本配置需要 `imports`，它告诉模块要包含 `BrowserModule`；`declarations`，它告诉模块正在使用 `AppComponent` 组件；最后是一个引导组件，在本例中也是 `AppComponent`。

表 11-2 列出了使用 `NgModule` 装饰器进行应用初始化的所有可用选项。

**表 11-2 ngModel 装饰器上的选项**

| 选项 | 描述 |
| :--- | :--- |
| `providers` | 可注入对象或服务的数组，可以作为依赖注入容器的一部分包含进来 |
| `declarations` | 将在应用中使用的指令、组件或管道的数组 |
| `imports` | |

## 模块数组

这些模块导出的声明将在应用中使用。

- `exports`：当此模块被其他模块导入时可使用的对象数组。
- `entryComponents`：声明模块时应编译的组件数组。
- `bootstrap`：应用加载时应引导的组件数组。
- `schemas`：非 Angular 组件且应与模块一起声明的元素或属性数组。
- `id`：从 `getModuleFactory` 加载模块时使用的 id。

有关应用初始化的更多信息，请参阅 Angular 文档 [`https://angular.io/docs/ts/latest/guide/appmodule.html`](https://angular.io/docs/ts/latest/guide/appmodule.html)，有关 NgModule 选项的更多信息，请参阅 [`https://angular.io/docs/ts/latest/api/core/index/NgModule-interface.html`](https://angular.io/docs/ts/latest/api/core/index/NgModule-interface.html)。

## 组件

组件是 Angular 应用中任何应用的核心构建块之一。组件由两部分组成：视图和视图逻辑。以 SpyStore 应用为例，有一个根组件、每个页面对应一个组件，以及一个购物车记录组件。此外，组件可以与其他对象交互，例如通过依赖注入到组件类的服务，以及通过视图可用于与 DOM 交互的指令。

以下是一个取自产品详情页面的示例，其中视图（或 HTML）可以绑定到视图逻辑（或组件类）上的对象和属性。以下是产品详情页面的组件类：

```typescript
import { Component, OnInit } from '@angular/core';
import { ActivatedRoute, Params } from '@angular/router';
import { ProductService }   from '../product.service';
@Component({
templateUrl: "app/components/productDetail.html"
})
export class ProductDetailComponent implements OnInit {
product: any;
constructor(
private _route: ActivatedRoute,
private _productService: ProductService) {
this.product = {};
}
ngOnInit() {
let id: number;
this._route.params.forEach((params: Params) => {
id = +params['id'];
});
this.project = this._productService.getProduct(id);
}
}
```

此组件类定义了一个名为 `product` 的公共属性，该属性映射到从产品服务返回的值。然后在视图中，内容和 DOM 元素可以绑定到该对象内的值。有关模板和绑定的更多内容将在后面的“模板”部分讨论。以下代码突出显示了与上述产品详情组件相对应的视图：

```html
{{product.ModelName}}

产品图片

{{product.ModelName}}
价格：
{{product.CurrentPrice | currency:'USD':true:'1.2-2'}}

```

上述组件类和视图组合在一起构成了一个组件。这个概念在 Angular 应用中会重复多次。应用通常会使用组件的树状视图来映射其应用，以建立所谓的组件树。

在上述组件类中，有一个名为 `ngOnInit()` 的生命周期事件。当组件作为组件生命周期的一部分被初始化时，框架会调用此事件。有关生命周期事件的更多信息，请参阅 [`https://angular.io/docs/ts/latest/guide/lifecycle-hooks.html`](https://angular.io/docs/ts/latest/guide/lifecycle-hooks.html)。

## 服务

服务提供了一种很好的方式，可以将代码从单个组件中抽象出来，并允许其在不同的组件之间重用。服务最常用于数据访问，但也可用于所有类型的共享逻辑，或作为保持代码可维护性和可测试性的一个层。

在 Angular 中，使用 TypeScript 时，服务不过是一个类。该类可以像任何其他类一样拥有属性和方法。服务的真正好处在于，它们可以使用一种称为依赖注入（简称 DI）的技术注入到其他服务或组件中。所有依赖的服务都由依赖注入框架控制和管理，该框架会查看模块的提供者，构建它们，并在需要时将它们提供给组件和服务：

```typescript
export class MyDataService {
getData(): any[] {
return someArrayOfData;
}
}
```

为了使此服务对其他组件可用，必须在模块中注册它。为此，只需将类型添加到提供者列表中，如下所示：

```typescript
import { MyDataService } from './mydataservice';
@NgModule({
imports: [ /*...*/ ],
declarations: [ /*...*/ ],
providers: [ MyDataService ],
bootstrap: [ /*...*/ ]
})
export class AppModule {
}
```

随着应用中的服务不断扩展，服务可能依赖于其他服务，因此，服务也可能有需要注入到其构造函数中的依赖项。在 Angular 中，如果类包含 `@Injectable` 装饰器，则在创建时，它将可用于注入其依赖项。为了代码的未来兼容性和一致性，建议开发者在所有服务中都包含 `@Injectable` 装饰器，即使它们没有任何依赖项。以下代码展示了如何包含 `@Injectable` 装饰器的示例：

```typescript
import {Injectable} from '@angular/core';
@Injectable()
export class MyDataService {
/*...*/
}
```

通过在前面定义的应用模块中指定提供者，依赖项可以在该模块内的所有服务和组件之间共享。这对于共享数据和保持应用性能非常有益，因为数据不会随每个组件重新加载。虽然这通常是正确的，但在某些情况下，您可能不希望在所有组件之间共享一个公共实例，而是希望应用为每个组件定义服务的新实例。Angular 通过在组件级别定义 `providers` 属性来实现这一点。如果服务是在组件级别而不是模块级别定义为提供者，那么它将作为组件的一部分被创建和销毁。以下代码展示了如何在组件级别将服务指定为提供者：

```typescript
import { Component } from "@angular/core";
import { MyDataService } from './mydataservice';
@Component({
providers: [ MyDataService ],
templateUrl: "/app/components/products.html"
})
export class ProductsComponent {
constructor() { }
}
```

有关 Angular 依赖注入框架的更多信息，请参阅在线文档：[`https://angular.io/docs/ts/latest/guide/dependency-injection.html`](https://angular.io/docs/ts/latest/guide/dependency-injection.html)。

## 模板

组件之前已经讨论过，它由两部分组成：组件逻辑和视图。在我们的示例中，视图由 HTML 构成，定义了组件显示时渲染的内容。虽然纯 HTML 很好，但它不提供任何实际功能，也无法以有意义的方式与组件逻辑交互。这就是 Angular 中模板的作用。

学习模板的一个好起点是理解其语法，同时逐步讨论每个细节。

### 插值

与组件逻辑交互最基本的方式是将组件中的值渲染到视图上。一种常见的方法是使用称为**插值**的特性。例如，假设你有以下组件类：

```typescript
import {Component } from "@angular/core";
@Component( /* ... */)
export class ProductDetailComponent {
productName: string = 'Escape Vehicle';
}
```

使用插值显示组件产品名称的对应视图代码如下所示：

```html
{{productName}}
```

注意双花括号。这就是插值的语法。只要模板表达式是有效的非操作表达式，插值就可以通过多种不同方式工作。除了渲染简单属性外，一些有效模板表达式的示例包括：执行组件上的方法并渲染其返回值，或者计算值，例如 `{{price * taxRate}}` 来渲染税额。

# Angular 绑定与路由

人们可能会自然地认为 Angular 正在执行这些命令并渲染它们，但实际上，它在底层将这些命令转换为属性绑定语句。

## 属性绑定

属性绑定有两种形式：使用属性（attributes）或使用 Angular 的新语法来触发属性绑定。以下是之前相同绑定的示例，但这次使用的是属性绑定而非插值。

## 事件绑定

属性绑定和插值非常适合显示数据，但应用程序通常需要以事件处理程序的形式接受用户输入。Angular 处理事件的方式与典型的 JavaScript（注册事件处理程序）完全不同。Angular 使用一种类似于之前展示的属性绑定的绑定语法，称为**事件绑定**。为了演示这种技术，假设有以下组件逻辑：

```typescript
@Component( /* ... */)
export class ProductDetailComponent {
addToCart() {
// 添加到购物车的逻辑
}
}
```

使用事件绑定与此组件逻辑交互的关联视图如下所示：

```html
<button (click)="addToCart()">Add To Cart</button>
```

注意，在按钮点击事件内部，调用了组件逻辑中的函数 `addToCart()`。尽管有相似之处，但这并不像典型的 JavaScript 那样，当按钮被点击时，按钮点击事件会调用 `addToCart` 函数。实际上，视图上的 `(click)` 语法（带括号）由 Angular 解析，并在视图目标和组件逻辑之间建立了一个单向绑定契约。

这种语法对开发者来说既方便又非常易读。与属性绑定类似，这种技术也可以通过使用属性绑定（attribute binding）来实现。与事件绑定语法等效的属性绑定语法如下所示：

```html
<button bind-click="addToCart()">Add To Cart</button>
```

## 双向绑定

应用程序通常遇到的最后一种绑定语法是**双向数据绑定**的一种形式。这种语法涉及结合前面描述的两种技术。为了演示这一点，假设有以下组件逻辑：

```typescript
@Component( /* ... */)
export class ProductDetailComponent {
quantity: number = 1;
}
```

在视图上，有一个对应的文本输入框绑定到此 `quantity` 字段，代码如下所示：

```html
<input [(ngModel)]="quantity">
```

注意，此 `quantity` 字段的绑定语法绑定到了 Angular 的一个特殊属性 `ngModel`，但更重要的是，它使用了前面讨论的两种绑定语法语句的组合，同时包含了方括号和圆括号。Angular 团队在文档中将这种绑定称为“盒子里的香蕉”语法，以帮助开发者记住方括号和圆括号的顺序。

这种语法告诉 Angular 将视图绑定到组件逻辑中定义的字段值，同时当用户更改文本输入框的内容时，自动更新组件字段。

与之前讨论的其他绑定示例类似，双向绑定也可以使用属性绑定。以下代码表示双向绑定的属性绑定语法：

```html
<input bindon-ngModel="quantity">
```

**注意**

虽然 Angular 实际上并没有真正的双向绑定，但这种简写语法可以很好地提供类似的体验。有关此语法内部机制以及如何编写支持此语法的组件或指令的更多信息，请参阅以下博客文章：

[`http://blog.thoughtram.io/angular/2016/10/13/two-way-data-binding-in-angular-2.html`](http://blog.thoughtram.io/angular/2016/10/13/two-way-data-binding-in-angular-2.html)。

## 结构型绑定

最后一种绑定形式由几个内置的 Angular 指令使用，涉及**结构型绑定**，它将视图元素转换为嵌套模板。结构型绑定的两个示例是 `ngIf` 和 `ngFor`。为了演示这些，假设应用程序有以下组件逻辑：

```typescript
@Component( /* ... */)
export class ProductComponent {
products: any[];
}
```

与此组件逻辑对应的产品视图基于 `products` 字段支持的数组显示重复的产品列表：

```html
<div *ngFor="let product of products">
  {{product.productName}}
</div>
```

注意，这种绑定形式在其语法中包含一个 `*`。这种语法是这些结构型指令独有的。实际上，前面的代码是以下模板的简写：

```html
<template ngFor let-product [ngForOf]="products">
  <div>
    {{product.productName}}
  </div>
</template>
```

Angular 模板还有其他一些细微差别，最好通读提供的文档以充分理解其影响。有关 Angular 模板的更多信息，请参阅在线文档：[`https://angular.io/docs/ts/latest/guide/template-syntax.html`](https://angular.io/docs/ts/latest/guide/template-syntax.html)。

## 路由

路由是在 Angular 中构建 SpyStore 应用程序之前需要理解的最后一个关键组件。路由提供了一种在 Angular 中不同页面和视图之间导航的机制。

图 11-4 展示了路由工作原理的基本示意图。在图中，注意有一个根组件。在此组件内部，有一个 `router-outlet`。这是路由模块的一部分，是一个指令，定义了当用户导航应用程序时，路由组件将被渲染和替换的位置。

![../images/416920_2_En_11_Chapter/416920_2_En_11_Fig4_HTML.jpg](img/416920_2_En_11_Fig4_HTML.jpg)

图 11-4

路由示例

由于路由是 Angular 应用的可选功能，Angular 团队为此创建了一个独立的模块。如果你的模板应用在创建时未安装路由，那么为应用添加路由的第一步就是引入路由模块并将其设置为应用的一部分。如果你使用 NPM 安装 Angular 库，请运行以下命令来安装 Angular 路由：

```bash
npm install @angular/router --save
```

这会将 Angular 路由器安装到 `node_modules` 中。安装完成后，需要将其作为应用的一部分加载。在 `index.html` 页面中以 `<script>` 标签的形式引入路由器包，或者按照所选模块加载器的文档进行操作。

添加模块后，需要在 Angular 中进行配置。假设应用具有基本的双页面结构，请在应用模块中添加以下路由和导入：

```typescript
import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';
import {Page1Component} from "./components/page1.component";
import {Page2Component} from "./components/page2.component";
const routes: Routes = [
{
path: "",
redirectTo: '/page1',
pathMatch: 'full'
},
{ path: 'page1', component: Page1Component},
{ path: 'page2', component: Page2Component}
];
@NgModule({
imports: [
/* .. */
RouterModule.forRoot(routes)
],
declarations: [
/* .. */
Page1Component,
Page2Component
],
bootstrap: [ /* .. */ ]
})
export class AppModule {
}
```

这段代码通过一条导入命令同时定义了路由并添加了路由器模块。让路由器正常工作的最后一步是将 `<router-outlet>` 添加到根组件视图中。以下代码展示了如何设置路由器出口，并定义了一些基本的导航链接，以便在不同页面之间导航：

```html
<a routerLink="/page1">Page 1</a>
<a routerLink="/page2">Page 2</a>
<router-outlet></router-outlet>
```

前面的示例是路由的基本用法。路由的高级概念，例如嵌套路由，超出了本书的讨论范围。更多信息可以在 Angular 文档网站上找到，本章末尾提供了相关链接。在构建 SpyStore 应用之前，Angular 路由中唯一需要介绍的是路由参数。可以通过将路由修改为以下内容，为 `page2` 添加一个参数来扩展前面的示例：

```typescript
{ path: 'page2/:name', component: Page2Component}
```

`:name` 语法告诉路由器期望一个名为“name”的参数。为了向页面发送名称，可以将导航链接修改为以下内容：

```html
<a [routerLink]="['/page2', 'Bob']">Page 2 with Bob</a>
<a [routerLink]="['/page2', 'Jim']">Page 2 with Jim</a>
```

默认情况下，路由参数被设置为可观察对象（observables），这在组件被复用时非常有用，并允许参数随时间变化。关于组件复用的更多信息可以在在线文档中找到。不过，一个更简单的示例是不复用组件，而是使用快照（snapshot）机制来访问参数。假设 `Page2Component` 没有被复用，可以使用以下代码来访问参数：

```typescript
import {Component, OnInit} from "@angular/core";
import {ActivatedRoute} from '@angular/router';
@Component(/* ... */)
export class Page2Component implements OnInit {
constructor(private _route: ActivatedRoute) { }
ngOnInit() {
let name = this._route.snapshot.params['name'];
}
}
```

如前所述，Angular 中的新路由器功能非常丰富，无法在本节中全面介绍。有关路由的更多详细信息，请参阅 Angular 文档：[`https://angular.io/docs/ts/latest/guide/router.html`](https://angular.io/docs/ts/latest/guide/router.html) 和 [`https://angular.io/docs/ts/latest/tutorial/toh-pt5.html`](https://angular.io/docs/ts/latest/tutorial/toh-pt5.html)。

## 构建 SpyStore Angular 应用

既然已经介绍了 Angular 的核心概念，现在是时候构建 SpyStore 应用，并将这些概念应用到完整的应用中了。回到应用的第一步是添加路由，并设置产品目录页面以开始显示产品。

首先，找到本书提供的示例代码，打开 `Start-Part2` 代码，然后再继续阅读本章剩余部分。`Start-Part2` 的示例代码基于第一章创建的内容，并添加了一些额外的样式和图片，以便在构建 SpyStore 应用时提供更好的体验。如果你是从示例代码中打开本章，你需要先构建应用才能运行代码，否则会出错。

`Start-Part2` 项目已更新到最新版本的 Angular。与 Angular CLI 不同，Visual Studio 中新建项目的模板不会自动包含最新版本的 Angular。这个过程可能有点棘手；建议你尽早升级项目，以避免任何代码变更。幸运的是，Angular 团队有一个很棒的网站 [`https://update.angular.io/`](https://update.angular.io/)，你可以输入起始版本和结束版本，它会提供逐步指导，帮助你升级包到最新版本。此外，`Start-Part2` 代码中还包含对 `Startup.cs` 文件中 C# 代码的更改。

由于我们只修改 JavaScript 代码，我们将允许 Angular CLI Web 服务器作为开发时的主要 Web 服务器：

```csharp
// 每次更改都会重启 ASP.NET 和 Angular Web 服务器。
//spa.UseAngularCliServer(npmScript: "start");
// 这允许你单独运行 Angular Web 服务器，虽然这是一个手动过程，但如果你不经常更改 C# 代码，这样更好。
spa.UseProxyToSpaDevelopmentServer("http://localhost:4200");
```

使用此选项，你需要打开一个单独的命令提示符并运行 `ng serve` 命令。这将启动 Angular Web 服务器，并在每次文件更改时重新加载它。运行此命令后，你可以像往常一样在 Visual Studio 中运行应用。

你可能还想研究其他包，例如 Bootstrap，并在此时为你的项目升级它们。下一节将用到这些。

### 添加路由

以下步骤概述了为 SpyStore 应用添加路由所需的内容：

*   添加产品组件

*   创建路由

*   将路由器和组件添加到应用模块

*   在应用组件中设置路由器出口

#### 添加产品组件

在设置路由之前，你必须有一个可以路由到的组件。与之前设置的根组件类似，创建一个产品组件，该组件最终将显示来自 SpyStore API 的产品列表。产品组件需要一个组件逻辑类和一个视图。

> **注意**
> `products.component.ts` 的命名约定基于 Angular 团队推荐的样式。样式指南可以在线查阅：[`https://angular.io/docs/ts/latest/guide/style-guide.html`](https://angular.io/docs/ts/latest/guide/style-guide.html)。

SpyStore 应用的所有页面都将放入一个新文件夹中。在应用文件夹下为我们的组件创建一个名为 `products` 的新文件夹。在新的 `products` 文件夹中，创建一个名为 `products.component.ts` 的新 TypeScript 文件，并包含以下内容：

```typescript
import { Component, OnInit } from '@angular/core';
@Component({
templateUrl: './products.component.html',
})
export class ProductsComponent implements OnInit {
products: any[];
header: string;
constructor() { }
ngOnInit() {
this.header = 'Featured Products';
this.products = [];
}
}
```

本类为将从 SpyStore API 加载的产品设置了基本占位符。此外，还有一个 `@Component` 装饰器，用于指定视图。接下来，按照装饰器中 `templateUrl` 的指示，为视图创建 HTML 页面。

在 `app/products` 组件文件夹中创建一个名为 `products.component.html` 的新 HTML 文件。在该 HTML 文件中，包含以下代码：

```html
View Tech Deals &raquo;

{{header}}
```

此 HTML 使用了路由器的 `routerLink` 指令，并将产品页面指定为其目标。目前这只是一个指向自身的链接，但后续在产品页面加载不同类别的产品并允许搜索时将会用到。设置好产品组件和模板后，就可以创建路由并将其添加到模块中。

#### 创建路由

对于 SpyStore 应用，所有路由都将定义在一个单独的模块中，该模块将被导入到我们的应用中。要定义路由，请在 app 文件夹中创建一个名为 `app.routing.ts` 的新文件，并包含以下代码：

```typescript
import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';
import { ProductsComponent } from './products/products.component';
const routes: Routes = [
{
path: ",
redirectTo: '/products',
pathMatch: 'full'
},
{ path: 'products', component: ProductsComponent }
];
@NgModule({
imports: [RouterModule.forRoot(routes)],
exports: [RouterModule]
})
export class AppRoutingModule { }
export const routedComponents = [ProductsComponent];
```

该代码包含一个名为 `AppRoutingModule` 的类。这个类没有逻辑；它只有一个 `NgModule` 装饰器，用于指定已定义的路由导入。这个模块最终将被导入到我们的 `AppModule` 中，而作为导出部分的 `RouterModule` 最终将被导入到根应用模块中。

在模块的 imports 内部，调用了 `RouterModule.forRoot` 方法。该方法的唯一参数是对 `routes` 常量的引用，所有路由都将在此处配置。`routes` 常量是一个路径参数及其声明的数组。第一个声明的路径匹配站点的根 URL，由路径的空字符串值表示。此根路径被设置为重定向到产品路由，该路由在数组的下一个元素中设置。产品路由定义了 `products` 路径，并将其映射到之前设置并在文件顶部导入的 `ProductsComponent`。

前面代码中的最后一个 `const` 是一个名为 `routedComponents` 的导出。这只是一个便利措施；因为所有路由都已在此文件中导入，所以可以很方便地将它们包含在此处，以便稍后轻松导入到 `AppModule` 文件中。

## 将路由器和组件添加到应用模块

现在视图和路由器已经创建完成，需要将它们添加到应用模块中。需要更新 `app.module.ts` 文件，使其包含以下代码：

```typescript
import { NgModule }      from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { AppRoutingModule, routedComponents } from './app.routing';
import { AppComponent } from './app.component';
@NgModule({
imports: [
BrowserModule.withServerTransition({ appId: 'ng-cli-universal' }),
AppRoutingModule
],
declarations: [
AppComponent,
routedComponents
],
providers: [  ],
bootstrap: [AppComponent]
})
export class AppModule {
}
```

与第一个 `AppModule` 相比，这里的主要变化是添加了 `AppRoutingModule`，既在文件顶部的导入中，也在 `NgModule` 装饰器中。另外，请注意 `routedComponents` 数组，它聚合了所有组件，并作为 `declarations` 的一部分被包含进来。这很方便，因为它只需要一次导入，而不必为每个页面包含所有组件。至此，我们有了一个可供路由的组件，路由已经定义，并且路由器本身已作为 `AppModule` 的一部分被包含进来，使其对应用可访问。

## 在应用组件中设置路由器出口

之前导入路由器模块时，它同时导入了当前应用中路由的配置以及作为路由器模块一部分的路由器组件和指令。其中包含一个名为 `router-outlet` 的指令。这定义了主要的出口，也就是之前错误信息所暗示的。要添加它，请打开 `app/app.component.html` 文件，找到内容为 `-- App Pages Go Here --` 的 `card-body` 元素。将占位符文本替换为 `<router-outlet></router-outlet>` 指令。新的元素应类似于以下代码：

至此，应用可以像之前一样使用 `ng serve` 命令运行。应用的页面内容区域将不再是空壳，而是被 SpyStore 应用第一页的标题和起始内容所取代。在构建剩余页面之前，下一节将介绍如何连接到服务、检索数据，并将其显示在刚刚创建的 `ProductsComponent` 中。

## 连接到服务

在本节中，应用将被设置为连接到之前在第 6 章中创建的 SpyStore Web API 服务。

### 注意

为方便起见，服务项目的最终代码已包含在本书的示例代码中。在本章剩余部分，需要运行 SpyStore 服务才能使演示正常工作。要运行该服务，请在命令行中打开本应用示例代码中的 `SpyStore.Service` 文件夹。在命令行中，运行 `docker-compose up` 命令，该命令将启动服务及其相应的数据库。

鉴于 Web 服务将被多个组件使用，设置连接 Web 服务代码的最佳方式是使用 Angular 服务类。此外，应用模块需要添加对 `HttpModule` 的导入，这将在我们的新服务类中使用。在设置服务之前，请打开 `app.module.ts` 类，并按照以下代码所示添加 `HttpModule`：

```typescript
import { NgModule }      from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { HttpModule }    from '@angular/http';
import { AppRoutingModule, routedComponents } from './app.routing';
import { APP_CONFIG, SPYSTORE_CONFIG } from './app.config';
import { AppComponent } from './app.component';
@NgModule({
imports: [
BrowserModule,
HttpModule,
AppRoutingModule
],
declarations: [
AppComponent,
routedComponents
],
providers: [],
bootstrap: [AppComponent]
})
export class AppModule {
}
```

请注意，`HttpModule` 同时添加在了顶部的 `import` 语句和 `NgModule` 装饰器的 `imports` 配置中。

此外，还需要为服务设置一个环境变量。幸运的是，Angular 提供了一种机制来为应用提供环境变量。为了设置我们稍后将使用的服务 URL，请打开 `environments` 文件夹和 `environment.ts` 文件。以下显示了 `environment.ts` 文件中的代码，其中添加了 Web 服务基础 URL 的设置。如注释中所述，该 URL 是端口 55882 上的端点，由 `docker-compose` 配置设置。如果您手动运行服务或使用不同的机制，只需相应地更新此地址即可：

```typescript
export const environment = {
production: true,
apiEndpoint: 'http://localhost:55882/api/'
};
```

现在应用能够通过 HTTP 调用服务，接下来可以设置服务了。按照 Angular 风格指南，添加一个名为 `services` 的新文件夹，然后创建一个名为 `product.service.ts` 的新文件。在该文件中添加以下代码：

```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';
import { environment } from '../../environments/environment'
@Injectable()
export class ProductService {
constructor(private http: Http) { }
getFeaturedProducts(): Observable {
return this.http.get(environment.apiEndpoint + "product/featured");
}
}
```

这个服务类有一个名为 `getFeaturedProducts` 的方法。该方法使用导入的 `HttpModule` 来调用 SpyStore 服务中获取特色产品的端点。这个 `get` 方法调用返回一个 `observable`。服务本身除了设置一个管道来映射应用调用时的响应外，不对该响应做任何处理。这个映射代码将服务返回的 JSON 字符串转换为对象。该映射函数也可用于将响应转换为强类型对象。

### 注意

Angular 采用 Observables 而非 promises 作为其异步活动的主要机制。Observables 是 RxJs 框架的一部分，该框架基于 .NET 中 Reactive Extensions 框架的初始工作。从 promises 转向 Observables 的主要动机是为了支持多重重试场景和取消操作，这些在之前版本的 Promise 实现中是缺失的。`Http` 服务上的 Observable 与 `routeParameter` 侧的 observables 结合，也提供了一些独特的场景，允许组件复用并提升性能。

虽然 observables 在语法上与 Promises 相似，但存在一些关键差异。最常见且给开发者带来困扰的一点是，observables 在注册初始订阅者之前不会启动；这意味着你不能简单地调用一个返回 observable 的服务方法并期望得到结果。你必须先订阅结果并处理它，然后才会发起任何调用。

更多关于 observables 的信息可以在网上找到：[`https://angular.io/docs/ts/latest/tutorial/toh-pt6.html#!#observables`](https://angular.io/docs/ts/latest/tutorial/toh-pt6.html%2523%2521%2523observables)。

现在服务已经设置好，可以将产品组件注入该服务，并使用它来加载产品数组。以下代码展示了使用新服务更新后的产品组件：

```typescript
import { Component, OnInit } from "@angular/core";
import { ProductService } from '../services/product.service';
@Component({
templateUrl: "/app/components/products.html",
})
export class ProductsComponent implements OnInit {
products: any[];
header: string;
constructor(private _service: ProductService) { }
ngOnInit() {
this.header = "Featured Products";
this._service.getFeaturedProducts().subscribe(products =>
this.products = products);
}
}
```

除了为依赖注入添加构造函数外，新代码还在 `ngOnInit()` 函数中调用了服务。为了启动 observable，代码订阅了该 observable，并在第一个参数中提供了响应回调。在响应回调中，代码将 Web 服务的响应存储在组件的 `products` 数组中。

不过，在此之前，需要在模块中声明 `ProductService`。在 `app.module` 中添加以下代码行及其对应的 import 语句：

```typescript
@NgModule({
// ...
providers: [ ProductService ],
// ...
})
```

现在产品已填充了来自服务的实际产品数据，可以修改视图来显示它们。以下代码展示了新的产品视图：

```html
View Tech Deals &raquo;

{{header}}

{{product.CurrentPrice | currency:'USD':symbol:'1.2-2'}}

{{product.Details.ModelName}}

Model Number: {{product.ModelNumber}}
{{product.CategoryName}}
 Add to Cart

```

底部这个带有 "row" 类的新元素包含一个产品列表卡片循环，如图 11-5 所示。循环是通过 Angular 调用 `*ngFor` 实现的，该指令指定了组件上的产品数组，以及变量 `let product`，该变量被数组中的每个元素填充，并在子元素中使用。

![../images/416920_2_En_11_Chapter/416920_2_En_11_Fig5_HTML.jpg](img/416920_2_En_11_Fig5_HTML.jpg)

图 11-5

从服务加载后，产品目录页面上的产品卡片

在子元素内部，产品内容通过前面描述的插值进行绑定，这是一种将内容写入 DOM 的简写方式。在价格部分，插值调用还使用了 Angular 中的管道，指定属性 `CurrentPrice` 中的数字应格式化为货币。更多关于管道的信息可以在 [`https://angular.io/docs/ts/latest/guide/pipes.html`](https://angular.io/docs/ts/latest/guide/pipes.html) 找到。除了插值，底部的链接上还定义了 `[routerLink]` 属性；这将在下一节中使用，并为产品页面和产品详情页面定义路由链接，这些链接利用路由参数。现在可以运行应用，假设服务正在运行，它将显示产品列表。此时点击链接会抛出错误消息 "Cannot match any routes."。

下一节将介绍路由参数，以及如何使用它们来改变此产品页面上显示的结果产品。

## 路由参数

在开始本节之前，请在示例代码中打开 `Start-Part3`。此代码与上一节中列出的代码不同，它添加了一个新的 `CategoryLinksComponent`，该组件利用产品服务拉取所有类别的列表，并在顶部显示类别列表，如图 11-6 所示。此外，产品服务已扩展，包含应用所需的其他 API 调用，用于获取产品、类别和产品详情。新增了两个 API 服务来支持用户管理和购物车管理与 API 的交互。此版本还包括一个 `LoggingService` 和 `AppErrorHandler`，作为依赖注入框架的一部分，提供简单的日志记录和全局错误处理。

![../images/416920_2_En_11_Chapter/416920_2_En_11_Fig6_HTML.jpg](img/416920_2_En_11_Fig6_HTML.jpg)

图 11-6

页面顶部的类别链接从类别服务端点加载

**注意**

当打开示例代码的新部分时，读者需要在项目的命令行中运行 `npm install` 来下载所需的模块。对于这个 `Start-Part3` 项目，导航到 `<book-code-directory>\Chapter11-Angular\Start-Part3\src\SpyStore.Angular2\`，并在继续之前在那里运行 `npm install` 命令。

在本节中，SpyStore 应用将被修改为使用路由参数并加载所选类别的产品。此部分的示例代码已经包含了产品服务中本节所需的 API 调用。以下列表突出显示了更新应用所需的步骤。

*   向路由器添加参数化路由。

*   更新产品组件以处理路由参数。

为了向路由器添加参数化路由，打开 `app.routing.ts` 文件，并在 `routes` 常量中添加以下行：

```typescript
{ path: 'products/:categoryId', component: ProductsComponent }
```

最后，为了更新产品组件以处理路由参数，打开 `products.component.ts` 并将其更新为以下内容：

```typescript
import {Component, OnInit} from "@angular/core";
import { ActivatedRoute, Params } from '@angular/router';
import {ProductService}   from '../product.service';
import {LoggingService} from '../logging.service';
@Component({
templateUrl: "/app/components/products.html",
})
export class ProductsComponent implements OnInit {
products: any[];
header: string;
constructor(
private _route: ActivatedRoute,
private _service: ProductService,
private _loggingService: LoggingService) { }
ngOnInit() {
this._route.params.subscribe(params => {
if ("categoryId" in params) {
let categoryId: number = +params["categoryId"];
this._service.getCategory(categoryId).subscribe(category =>
this.header = category.CategoryName, err => this._loggingService.logError("Error Loading Category", err));
this._service.getProductsForACategory(categoryId).subscribe(products =>
this.products = products, err => this._loggingService.logError("Error Loading Products", err));
} else {
this._service.getFeaturedProducts().subscribe(products => {
this.header = "Featured Products";
this.products = products
}, err => this._loggingService.logError("Error Loading Featured Products", err));
}
});
}
}
```

在这段代码中，构造函数被更新以包含 `ActivatedRoute` 服务，该服务将在 `ngOnInit()` 中使用。`ngOnInit` 方法也已更新。当组件初始化时，代码不再直接调用产品服务，而是订阅 `params` 可观察对象上的事件。正如之前 HTTP 部分所述，路由参数使用可观察对象，这是 RxJS 框架的一部分；更多信息可参阅 [`https://angular.io/docs/ts/latest/guide/router.html#route-parameters`](https://angular.io/docs/ts/latest/guide/router.html%2523route-parameters)。`subscribe` 方法包含一个参数，即每当路由参数发生变化时触发的回调函数。这非常有用，因为它允许路由在不强制重新加载组件的情况下发生变化。在导航到不同类别并使用浏览器后退按钮时，可以观察到这一效果。在回调函数中，有一个条件语句，用于检查 `routeParameter` 中是否存在 `categoryId`；如果存在，则加载类别名称和特定类别的产品。否则，加载上一个示例中的特色产品。

此时，运行应用程序并点击菜单中的某个类别，产品列表将会发生变化。点击巨幕中的链接或 SpyStore 手表图标，将恢复到特色产品列表。

## 搜索页面

为了完善产品列表，需要添加的最终用户体验是搜索功能。点击 `SEARCH` 放大镜后，搜索文本框和按钮位于菜单的右上角，如图 11-7 所示。

![../images/416920_2_En_11_Chapter/416920_2_En_11_Fig7_HTML.jpg](img/416920_2_En_11_Fig7_HTML.jpg)

**图 11-7** 点击搜索按钮打开搜索文本框

由于搜索文本框和按钮位于页头中，因此需要同时对应用组件和产品组件进行修改。以下列表详细说明了实现搜索功能所需的更改。

*   将 `FormsModule` 添加到项目中。
*   为应用组件视图添加模型绑定。
*   为应用组件添加搜索事件的事件处理程序。
*   为产品组件添加对搜索 `queryParam` 的支持。

此功能中一个尚未在之前功能中介绍的核心新概念是双向数据绑定。搜索功能在搜索文本框上使用 `ngModel` 实现双向数据绑定。为了使用 `ngModel`，应用程序需要导入 `FormsModule`。为此，更新 `app.module.ts` 文件以包含 `FormsModule` 并将其添加到 `imports` 中：

```typescript
import { NgModule, ErrorHandler } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { FormsModule } from '@angular/forms';
// 为简洁起见，省略了其他导入
@NgModule({
imports: [
BrowserModule,
FormsModule,
// 省略了其他导入
],
// 省略了其他模块配置
})
export class AppModule {
}
```

添加 `FormsModule` 后，即可设置应用组件，将文本框绑定到应用组件上的一个属性。在绑定任何内容之前，打开 `nav-menu.component.ts` 文件，并在 `NavMenuComponent` 类的顶部添加以下字段：

```typescript
searchText: string;
```

现在，在 `nav-menu.component.html` 中，找到搜索文本框，并将其修改为将字段绑定到文本框，如下代码所示：

```html
<!-- 注意文本框上新增的双向绑定属性，即“盒子里的香蕉”语法。 -->
```

在 `app.html` 组件视图打开时，为搜索按钮添加点击事件处理程序，接下来将在 `app.component.ts` 文件中进行设置：

```html
<!-- 在此按钮中，点击事件绑定到组件上一个名为 `search` 的方法。 -->
```

让我们回到 `nav-menu.component.ts` 文件并实现 `search` 方法。以下代码展示了添加 `search` 方法后的新 `nav-menu.component.ts` 文件：

```typescript
import { Component } from '@angular/core';
import { Router, NavigationExtras } from '@angular/router';
@Component({
selector: 'app-nav-menu',
templateUrl: './nav-menu.component.html'
})
export class NavMenuComponent {
isExpanded = false;
searchText: string;
constructor(private _router: Router) {}
collapse() {
this.isExpanded = false;
}
toggle() {
this.isExpanded = !this.isExpanded;
}
search() {
const navigationExtras: NavigationExtras = {
queryParams: { 'searchText': this.searchText }
};
this._router.navigate(['/products'], navigationExtras);
}
}
```

为了处理搜索，导航菜单组件注入了 `Router` 服务，并使用 `NavigationExtras` 对象告诉路由器导航到产品页面，并将 `searchText` 作为查询字符串参数（也称为 `searchText`）传递。产品页面将处理此查询字符串参数。

在 `products.component.ts` 文件中，将 `ngOnInit` 方法更新为以下代码：

```typescript
ngOnInit() {
// 处理常规 URL 路由参数
this._route.params.subscribe(params => {
if ("categoryId" in params) {
let categoryId: number = +params["categoryId"];
this._service.getCategory(categoryId).subscribe(category =>
this.header = category.CategoryName,
err => this._loggingService.logError("Error Loading Category", err));
this._service.getProductsForACategory(categoryId).subscribe(products =>
this.products = products,
err => this._loggingService.logError("Error Loading Products", err));
} else if (!("searchText" in this._route.snapshot.queryParams)) {
this.getFeaturedProducts();
}
});
// 处理查询字符串参数
this._route.queryParams.subscribe(params => {
if ("searchText" in params) {
let searchText: string = params["searchText"];
this.header = "Search for: " + searchText;
this._service.getSearchProducts(searchText).subscribe(products =>
this.products = products,
err => this._loggingService.logError("Error Loading Products", err));
} else if (!("categoryId" in this._route.snapshot.params)) {
this.getFeaturedProducts();
}
});
}
getFeaturedProducts() {
this._service.getFeaturedProducts().subscribe(products => {
this.header = "Featured Products";
this.products = products
}, err => this._loggingService.logError("Error Loading Featured Products", err));
}
```

请注意，此方法现在包含两种订阅方式，而非一种。第一种方式已展示，用于处理 `categoryId` 路由参数。第二种方式订阅了 `queryParams` 可观察对象，与路由参数类似，每当路由上的查询字符串发生变化时，它都会更新。由于此方法的条件判断也会加载 `getFeaturedProducts`，并且为了避免代码重复，该逻辑已被提取到一个名为 `getFeaturedProducts()` 的可复用方法中。此外，请注意，由于路由参数和查询参数之间可能存在竞态条件，因此在 `else` 语句中增加了一个额外的条件检查，根据情况检查 `searchText` 或 `categoryId` 是否存在。由于这些检查是在某个时间点执行的，而非针对可观察对象，因此代码使用 `_route.snapshot` 属性来检查这些参数，该属性提供了当前时刻参数的同步快照。

至此，该功能已完成。运行应用程序，测试按类别和搜索功能筛选产品。尝试搜索包含“device”一词的产品，列表应显示 12 个匹配该搜索文本的产品，并且标题也应更新以反映正在搜索“device”。

## 产品详情页面

现在，产品目录已通过所有形式实现，从精选产品到按类别筛选，最后到搜索功能，接下来将进入产品详情页面。产品详情页面包含有关产品的更多信息，并允许将产品添加到购物车。产品详情页面需要进行以下更改：

*   设置 `ProductDetails` 组件。

*   实现 `CartService` 的 `Add To Cart` 方法。

*   设置产品详情路由。

### 设置 ProductDetails 组件

产品详情组件是应用程序中的新组件；首先，在 `app/product-details` 文件夹中创建一个名为 `product.component.ts` 的新文件。在 `product.component.ts` 文件中，包含以下代码：

```
import {Component, OnInit} from "@angular/core";
import {ActivatedRoute, Params, Router, RouterLink} from '@angular/router';
import {ProductService}   from '../product.service';
import {CartService}   from '../cart.service';
import {LoggingService}   from '../logging.service';
import {UserService, User}   from '../user.service';
@Component({
templateUrl: "./product-detail.component.html"
})
export class ProductDetailComponent implements OnInit {
message: string;
isAuthenticated: Boolean;
product: any;
quantity: any = 1;
constructor(
private _router: Router,
private _route: ActivatedRoute,
private _productService: ProductService,
private _cartService: CartService,
private _userService: UserService,
private _loggingService: LoggingService) {
this.product = {};
this.isAuthenticated = this._userService.IsAuthenticated;
}
ngOnInit() {
this.isAuthenticated = this._userService.IsAuthenticated;
this._userService.ensureAuthenticated().subscribe(_ =>
this.isAuthenticated = true);
this._route.params.subscribe((params: Params) => {
let id: number = +params['id'];
this._productService.getProduct(id).subscribe(product =>
this.product = product, err => this._loggingService.logError("Error Loading Product", err));
});
}
addToCart() {
this._cartService.addToCart({
ProductId: this.product.Id,
Quantity: this.quantity
}).subscribe((response) => {
if (response.status == 201) {
this._router.navigate(['/cart']);
}
else {
this._loggingService.log(response.statusText);
}
}, err => this._loggingService.logError("Error Adding Cart Item", err));
}
}
```

产品详情组件的主要职责是从 API 加载指定的产品。稍后在设置路由时，指定的产品 ID 将作为路由参数的一部分提供。为了访问指定的产品 ID，将使用路由的 `params` 可观察对象。此外，产品详情组件确保用户已通过身份验证，这对于稍后向购物车添加商品是必需的。

**注意**

应用程序中的身份验证有意简化。身份验证非常复杂，为了专注于各种单页应用程序的功能，它已从本章的讨论范围中移除。在生产应用程序中构建身份验证时，请谨慎考虑身份验证，并与组织内适当的安全顾问进行核实。

除了 `ngOnInit()` 方法之外，另一个方法是“添加到购物车”按钮的事件处理程序，该按钮是页面上唯一的按钮。购物车服务向 API 发送一个购物车记录 POST 请求，以便将商品添加到购物车。除了产品 ID 之外，购物车记录还包含一个数量字段，该字段由视图使用之前演示的 Forms 模块的 `ngModel` 属性提供。

产品详情组件在其组件装饰器中还包含一个 `templateUrl`。以下代码显示了关联的产品详情模板：

```
{{product.Details?.ModelName}}

产品图片

{{product.Details?.ModelName}}
价格：
{{product.CurrentPrice | currency:'USD':symbol:'1.2-2'}}
仅剩 {{product.UnitsInStock}} 件。

型号：N100Z1

类别：{{product.CategoryName}}

数量：

添加到购物车

返回列表

```

产品详情组件的模板包含多种不同的绑定技术，这些技术都在之前的模板部分中描述过。在视图底部，有一个 `div` 元素。该元素仅在用户通过身份验证后才会显示，如 `*ngIf="isAuthenticated"` 指令所示。在此元素内部，有一个数量文本框，它使用 `ngModel` 绑定来映射到组件上的 `quantity` 字段。还有一个 `(click)` 事件绑定在“添加到购物车”按钮上，该事件映射到组件上的 `addToCart()` 方法。

### CartService 的 Add To Cart 方法

产品详情组件上的 `addToCart()` 方法调用了 `cartService` 上的 `addToCart` 方法，该方法作为本节代码的一部分提供。以下代码显示了来自 `scripts` 文件夹中 `cart.service.ts` 类的 API POST 代码：

# Angular应用开发：购物车功能实现

## CartService 与 API 调用

```typescript
import { Injectable } from '@angular/core';
import { HttpClient, HttpHeaders, HttpResponse } from '@angular/common/http';
import { Observable } from 'rxjs';
import { map } from 'rxjs/operators';
import { environment } from '../../environments/environment';
import { UserService } from './user.service';
// 为简洁起见，省略了其他方法
export interface ShoppingCartRecord {
Id?: number;
CustomerId?: number;
ProductId: number;
Quantity: number;
TimeStamp?: any;
CurrentPrice?: number;
LineItemTotal?: number;
}
@Injectable()
export class CartService {
constructor(private http: HttpClient, private _userService: UserService) { }
getCart(): Observable {
return this.http.get(environment.apiEndpoint + 'shoppingcart/' + this._userService.User.Id)
.pipe(map(response => new Cart(response)));
}
addToCart(cartRecord: ShoppingCartRecord): Observable> {
const headers = new HttpHeaders({ 'Content-Type': 'application/json' });
return this.http.post(environment.apiEndpoint + 'shoppingcartrecord/' + this._userService.User.Id,
JSON.stringify(cartRecord), { headers: headers, observe: 'response' });
}
// 为简洁起见，省略了其他方法
}
```

`CartService` 中的 `addToCart` 方法与其他之前展示过的 API 调用并没有太大区别。主要区别在于，`http` 服务上调用的方法是 `post` 而不是 `get`；这会使用 POST 方法（而非 GET 方法）发送 HTTP 请求。此外，由于 WebAPI 服务是一个 REST 服务，发布的数据需要采用 JSON 格式。虽然调用 `JSON.stringify` 处理了实际的序列化工作，但 ASP.NET WebAPI 服务并不会自动检测该格式，而是使用请求的 content-type 标头来确定格式。为了告知 WebAPI 服务请求是以 JSON 格式传入的，代码创建了一个新的 `HttpHeaders` 对象，并添加了值为 `application/json` 的 `Content-Type` 标头。如果你正在跟随示例代码的 Start-Part3 部分进行操作，你还需要将这个新的 `CartService` 作为提供者添加到 `AppModule` 中，以便产品详情页面能够访问它。

## 设置产品详情路由

让产品详情组件正常工作的最后一步是将其添加到路由中。打开 `app.router.ts` 文件，并将相应的 `imports`、`routes` 以及 `routerComponents` 数组中的声明添加进去：

```typescript
import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';
import { ProductsComponent } from "./products/products.component";
import { ProductDetailComponent } from "./product-detail/product-detail.component";
const routes: Routes = [
{
path: ",
redirectTo: '/products',
pathMatch: 'full'
},
{ path: 'products', component: ProductsComponent },
{ path: 'products/:categoryId', component: ProductsComponent },
{ path: 'product/:id', component: ProductDetailComponent }
];
@NgModule({
imports: [RouterModule.forRoot(routes)],
exports: [RouterModule]
})
export class AppRoutingModule { }
export const routedComponents = [ ProductsComponent, ProductDetailComponent ];
```

产品详情组件的路由被定义为 `/product/:id`，其中 `:id` 代表产品 ID 的路由参数。访问此页面的路由器链接之前已在产品模板中添加产品列表时设置好了。

此时运行应用程序，首页将显示产品列表。点击特定产品的“添加到购物车”后，产品详情页面将加载并显示该产品的详细信息。此时，产品详情组件上的 `addToCart` 事件已设置好，并通过 API 添加了商品，但尚未设置路由，因此尝试导航到购物车页面时会出现错误，该路由将在下一步设置。

## 购物车页面

将产品添加到 API 后，产品详情组件会重定向到购物车页面。在本节中，将设置 `CartComponent`。该组件与其他组件最大的区别之一是，购物车页面为每条购物车记录包含一个嵌套组件。图 11-8 展示了购物车页面的组件树表示。

![../images/416920_2_En_11_Chapter/416920_2_En_11_Fig8_HTML.jpg](img/416920_2_En_11_Fig8_HTML.jpg)

图 11-8

带有组件的带注释购物车页面

以下列表描述了实现购物车页面所需的步骤：

*   创建购物车组件。

*   创建购物车记录组件。

*   创建购物车路由。

*   在应用模块中添加购物车记录组件。

### 创建购物车组件

为了创建购物车组件，创建一个名为 `app/cart` 的新文件夹，并添加一个名为 `cart.component.ts` 的文件。购物车组件中包含以下代码：

```typescript
import { Component, OnInit } from '@angular/core';
import { Cart, ShoppingCartRecord, CartService } from '../services/cart.service';
import { UserService } from '../services/user.service';
import { switchMap } from 'rxjs/operators';
@Component({
templateUrl: './cart.component.html'
})
export class CartComponent implements OnInit {
cart: Cart;
constructor(private _cartService: CartService, private _userService: UserService) { }
ngOnInit() {
this._userService.ensureAuthenticated().pipe(switchMap(_ => {
return this._cartService.getCart();
})).subscribe(cart => {
this.cart = cart;
});
}
onCartRecordRemoved(record: ShoppingCartRecord) {
const index: number = this.cart.CartRecords.indexOf(record, 0);
if (index > -1) {
this.cart.CartRecords.splice(index, 1);
}
}
}
```

由于购物车页面的架构设计将大部分更新和移除商品的逻辑包含在嵌套的购物车记录组件中，因此购物车组件的逻辑相当简单。在 `ngOnInit()` 方法中，购物车数据从 API 加载。幸运的是，这是唯一使用购物车的地方，因此直接在此处从服务加载是可以接受的。该组件中唯一另一个方法是 `onCartRecordRemoved`。此事件由购物车记录组件触发，稍后在我们实现购物车记录组件时会用到。该方法在购物车中找到该记录，并使用 JavaScript 的 `splice` 方法将其从 `CartRecords` 数组中移除。

## 创建购物车组件

创建购物车组件后，就该设置购物车视图了。以下代码显示了购物车视图的 HTML，该代码可以在 `cart.component.html` 文件中找到：

```
Cart

Product
Price
Quantity
Available
Total

&nbsp;
&nbsp;
&nbsp;
&nbsp;
{{cart?.CartTotal | currency:'USD':symbol:'1.2-2'}}

Checkout

```

与购物车组件类类似，HTML 也相当简单。这里的大部分逻辑由购物车记录组件处理，并包含在 `tbody` 中，其中 Angular 模板设置为使用 `*ngFor` 遍历购物车记录，并为数组中的每条购物车记录加载 `cart-record` 组件。购物车记录绑定了两个元素，稍后会展示：记录绑定到购物车记录组件，`onRecordRemoved` 事件绑定到之前设置的 `onCartRecordRemoved` 事件。

## 创建购物车记录组件

如果此时启动应用程序，将会抛出错误。为了使购物车视图正常工作，需要设置一个购物车记录组件。以下代码显示了购物车记录组件类。此代码应放在一个名为 `cart-record` 的新文件夹下，文件名为 `cart-record.component.ts`：

```
import {Component, Input, Output, EventEmitter} from '@angular/core';
import {CartService, ShoppingCartRecord} from '../services/cart.service';
import {LoggingService} from '../services/logging.service';
@Component({
// tslint:disable-next-line:component-selector
selector: '[cart-record]',
templateUrl: './cart-record.component.html',
})
export class CartRecordComponent {
@Input() record: ShoppingCartRecord;
@Output() recordRemoved = new EventEmitter();
constructor(private _cartService: CartService, private _loggingService: LoggingService) { }
updateItem() {
this.record.LineItemTotal = this.record.Quantity * this.record.CurrentPrice;
this._cartService.updateCartRecord(this.record).subscribe((response) => {
if (response.status === 201) {
this._cartService.getCartRecord(this.record).subscribe(newRecord => {
this.record.TimeStamp = newRecord.TimeStamp;
});
}
}, err => this._loggingService.logError('更新购物车项目时出错', err),
() => console.log('更新完成'));
}
removeItem() {
this._cartService.removeCartRecord(this.record).subscribe((response) => {
if (response.status === 204) {
this.recordRemoved.emit(this.record);
}
}, err => this._loggingService.logError('删除购物车项目时出错', err),
() => console.log('删除完成'));
}
}
```

从组件装饰器开始；与其他组件一样，这里有一个 `templateUrl`。同时还有一个选择器组件；注意选择器周围的方括号，这是 Angular 定义属性选择器的方式。使用属性选择器的原因是为了从 DOM 角度维护 `tr` 标签和表格结构的完整性。

在组件类中，接下来要注意的是类上的字段带有 `Input()` 和 `Output()` 装饰器。鉴于每个新组件都有自己独立的作用域，`cartRecord` 组件无法直接访问父组件上的 `record` 对象。为了显示记录信息，需要将该对象传入嵌套组件。`cartRecord` 上的 `Input()` 指令告诉 Angular，父组件通常可以通过绑定方式，将 `card record` 作为属性绑定指定给 `cart record` 组件。另一方面，`Output()` 装饰器则告诉 Angular，父组件可以为指定的事件指定事件处理器。`recordRemoved` 事件的字段类型是 `EventEmitter`，这是 Angular 的内置类型，提供了 `emit` 方法，并允许嵌套组件在需要时广播该事件。

除了用于依赖注入的构造函数外，`cart record` 组件还有两个方法。这两个方法用于处理组件上的操作，这些操作将绑定到模板中。第一个方法用于更新购物车。该方法调用 `CartService` 上的 `updateCart` 方法，该方法进而向 API 发送 PUT 请求以更新购物车。调用成功后，回调函数会更新记录，使其与后端保持同步，而不是从 API 重新加载记录或购物车。第二个方法类似，但它调用 `CartService` 上的 `removeCartRecord` 方法，该方法进而向 API 发送 DELETE 请求以移除购物车记录。该方法成功完成后，回调函数会触发 `recordRemoved` 事件，通知购物车组件从 UI 的表格中移除该购物车记录。

由于 `tr` 标签已作为购物车组件的一部分创建，因此购物车组件模板的内容以购物车记录的 `td` 开始。以下代码展示了购物车记录的模板：

```

{{record.ModelName}}
{{record.Description}}

{{record.CurrentPrice | currency:'USD':symbol:'1.2-2'}}

Update
Remove

{{record.UnitsInStock }}
{{record.LineItemTotal | currency:'USD':symbol:'1.2-2'}}
```

此模板中没有任何新内容；它包含插值表达式和属性绑定，以便与购物车记录组件交互。从作用域的角度来看，重要的是要记住，购物车记录模板只能访问购物车记录组件上的属性和方法，而不能访问其作用域之外的任何其他属性或方法。

## 创建购物车路由

现在，购物车组件和购物车记录组件都已创建完毕，可以将购物车路由添加到 `app.routing.ts` 文件中。如前所示，打开应用路由类并添加以下代码：

```
// 为简洁起见，省略了其他导入
import { CartComponent } from './cart/cart.component';
const routes: Routes = [
// 为简洁起见，省略了其他路由
{ path: 'cart', component: CartComponent }
];
// 为简洁起见，省略了路由模块
export const routedComponents = [ ProductsComponent, ProductDetailComponent, CartComponent ];
```

## 在应用模块中添加购物车记录组件

虽然购物车组件已被导入并定义为路由的一部分，但购物车记录组件并未如此。Angular 无法知道应将购物车记录组件类添加到模块中。要将购物车记录组件添加到模块，需要将其作为 `declarations` 的一部分包含在 `app.module.ts` 文件中。以下代码展示了将购物车记录添加到应用模块类的 `declarations` 中的情况：

## 结账

对于 SpyStore 应用程序，结账流程被有意简化了。一个真实的电子商务网站需要大量的逻辑，而演示这些逻辑会显得重复。出于 SpyStore 应用程序的目的，结账流程涉及设置一个结账页面（我们将购物车页面上的“结账”按钮链接到该页面），该页面包含一个按钮，该按钮绑定到结账组件上的一个事件以完成订单。以下步骤概述了设置结账页面所需的内容：

*   创建结账组件。
*   为结账组件添加路由。

### 创建结账组件

与其他组件类似，实现结账组件首先要创建一个新的 `checkout.component.ts` 文件，位于 `app/checkout` 文件夹中。以下代码展示了结账组件的代码：

```typescript
import { Component } from '@angular/core';
import { Router } from '@angular/router';
import { CartService } from '../cart.service';
import { LoggingService } from '../logging.service';

@Component({
  templateUrl: './checkout.component.html'
})
export class CheckoutComponent {
  constructor(private _cartService: CartService,
              private _router: Router,
              private _loggingService: LoggingService) { }

  checkout() {
    this._cartService.buy().subscribe((response) => {
      if (response.status == 201) {
        this._router.navigate(['/products']);
      } else {
        this._loggingService.log(response.statusText);
      }
    }, err => this._loggingService.logError("Error Checking out", err));
  }
}
```

结账组件包含一个名为 `checkout` 的方法。该方法调用购物车服务上的 `buy()` 方法，该方法进而向 API 发送 POST 请求并完成订单的购买。以下代码展示了结账组件的模板：

```html
<h2>Checkout</h2>
<p>Checkout automatically as the logged in user</p>
<p>(User typically needs to enter billing and shiping info here)</p>
<button (click)="checkout()">Auto-Checkout</button>
```

同样，由于 SpyStore 应用程序的结账流程被简化了，这个视图的内容并不多。该视图包含一个用于按钮点击事件的事件绑定。点击事件映射到组件上的 `checkout` 方法，该方法已在前面描述过。

### 为结账组件添加路由

结账流程的最后一步是将结账组件添加到路由中。以下代码展示了添加到 `app.routing.ts` 文件中以支持结账的代码：

```typescript
// 为简洁起见，省略了其他导入
import { CheckoutComponent } from "./checkout/checkout.component";

const routes: Routes = [
  // 为简洁起见，省略了其他路由
  { path: 'checkout', component: CheckoutComponent }
];

// 为简洁起见，省略了路由模块
export const routedComponents = [ProductsComponent, ProductDetailComponent, CartComponent, CheckoutComponent ];
```

至此，SpyStore 应用已具备基本功能，展示了使用 Angular 的具体示例。该应用可与服务一同运行，且 SpyStore 应用应能按预期正常工作。

## 总结

本章介绍了如何使用 Angular 构建应用程序。后续章节将涵盖其他 JavaScript 框架。近年来，Angular 获得了极高的人气，谷歌团队利用这一优势，通过 Angular 打造了新一代框架。它采用了 Web 领域许多最新及即将推出的规范，使应用开发变得简单直接。Angular 在设计之初就考虑到了 TypeScript，这为代码增加了类型安全性，并防止了一些棘手的 JavaScript 副作用。总体而言，Angular 是一个非常规范的框架，有助于开发者早期取得成功，并且是一个生产力极高的框架。

本章未涵盖更多功能。幸运的是，得益于团队的辛勤工作，Angular 团队提供了出色的文档。有关 Angular 的更多信息，请参阅 [`https://angular.io`](https://angular.io) 上的在线文档。

此外，社区非常强大，并公开利用 StackOverflow 和 GitHub 为开发者在学习 Angular 的旅程中提供反馈。

# 12. React

在本章中，我们将演示如何使用 Facebook 的 React 框架实现基本的 SpyStore 应用。与上一章关于 Angular 的内容类似，我们重点介绍 React 的关键方面，以及如何利用它们来开发强大的 Web 界面。

有许多书籍和其他资源专门关注 React，虽然我们希望本章能作为该框架的一个很好的入门介绍，但不应将其视为涵盖这个强大平台所有细微差别和功能的详尽指南。我们的目标是提供一个框架的参考示例，以便与本书中使用的其他框架进行比较。SpyStore 在 React 中的实现，其核心架构大部分与之前的 Angular 实现非常接近或相同。React 和 Angular 都是用于 Web 开发的非常强大的前端框架，虽然它们采用不同的方法来实现这一目标，但它们的工作方式也大致相同，并且确实有许多相似之处。我们不会花太多时间直接比较 Angular 和 React，但在回顾了之前演示的 Angular 实现和这里的 React 实现中相同的 SpyStore 解决方案后，您将能够亲眼看到这些框架相似的一些关键方式，以及使它们有所不同的实现选择。

许多开发者坚信 Angular 或 React（或直接的 .NET MVC）是所有 Web 前端需求的最佳选择。现实情况是，Angular 和 React 都非常强大；它们拥有庞大的社区支持，并受到各种规模网站开发者的广泛采用。它们都有各自的旗舰支持者，并且您会发现很容易找到针对这两个框架的培训和其他资源。

与 Angular 一样，React 是一个不断发展的框架，本章中的所有代码示例和内容均基于撰写本文时所有组件的指定版本。

## 解决方案概述

在深入探讨 SpyStore 应用的 React 实现之前，值得花点时间讨论一下我们在开发 React 版 SpyStore 解决方案时将做出的一些关键选择。其中一些选择将使我们的解决方案与本书中的其他框架示例非常相似（从而更容易比较各种实现），而解决方案和开发工作流程的其他方面将与您在其他章节中看到的截然不同。

首先，在本章中，我们将通过 React 实现的用户界面与之前用 HTML 和 Bootstrap 开发的 SpyStore 界面相同。之前章节中的所有核心 HTML 和样式资源（通过 SASS）都将在此处使用，并且在可能的情况下，我们将根据需要将任何必要的静态资源直接复制到我们的解决方案中。

接下来，在开发我们的 SpyStore React 解决方案时，我们将再次使用 TypeScript 语言来实现 SpyStore React 前端，尽管许多 React 开发者仍然使用原始 JavaScript 或 ES6。与原生使用 TypeScript 语言开发的 Angular 不同，React 作为一个纯粹的 JavaScript 库取得了巨大成功（并且不是用 TypeScript 原生编写的）。这一事实对我们选择使用 TypeScript 影响不大，因为 React 拥有一些非常好的 TypeScript 类型定义文件，并且使用 TypeScript 开发 React 解决方案的工具使得这种语言和库之间形成了非常强大的匹配。

我们将再次利用之前开发的 SpyStore API 解决方案。本章开发的所有代码都将假设托管 SpyStore API 和相关 SQL Server 数据库的相关 Docker 镜像正在运行，并在相应端口（32768）上监听流量。

此外，本书的上一版本在演示使用 React 作为 SpyStore 解决方案的前端框架时，使用了一组略有不同的技术。更现代的工具和实践已经消除了上一版本中许多必要的手动设置过程。本书的这一版本使用了一套更现代的实用程序来创建初始的 React 结构（Facebook 的 `CreateReactApp`），并自动生成与之前编写的 SpyStore API 交互所需的整套代理类和模型（一个名为 `NSwag` 的工具）。此外，上一版本书使用 .NET Core 主机来设置和部署最终的 React 应用，而本章的这一版本将演示如何通过一个使用 Linux 和 NGINX 的简单 Docker 容器来部署最终的 SpyStore React 前端。

在本章内容的另一项更新中，不会推荐特定的 IDE 来编辑我们实际的 React/TypeScript 代码。我们将使用 `CreateReactApp` CLI 工具来引导我们的 React 项目，并管理所有开发和构建过程。该工具支持简化的开发工作流程，使我们能够在众多非常强大的开发环境中的任何一个中进行编辑和调试。许多团队选择使用微软的 Visual Studio Code 进行此类项目，而其他团队则继续使用 Visual Studio 的完整版本。我的团队更喜欢在 Jetbrain 的 Webstorm IDE 中开发我们的 React 解决方案。还有许多其他优秀的解决方案。我的建议是找到一个能够为您和您的团队提供最佳编辑和调试体验的工具，以处理丰富的 Web 技术，例如 HTML、CSS/SASS、JavaScript、TypeScript，甚至我们将在下面讨论的 JSX/TSX 语法。前面提到的 IDE 只是您在编辑此类项目时会发现表现出色的一些工具。

## 创建应用

创建 Spystore React 应用的第一步是搭建文件夹结构、添加所有初始文件和组件、选择所有必要的 NPM 包，然后配置构建和部署流程。这些步骤虽然都可以手动完成，但过程会非常繁琐（且容易出错）。根据开发者对 React 的理解程度，他们需要了解所有必需的文件和组件，然后还要将解决方案的文件组织成一个不仅对自己、而且对整个团队都最优的文件夹结构。最后，他们还必须充分了解 WebPack 等工具，以便为开发者配置一个既能使用 React 进行开发、又能通过高效的打包和压缩管道进行部署的优化流程。

如前所述，在本书的上一版中，我们演示了实现上述每个目标的手动流程。这需要深入了解每个文件是如何创建的、需要哪些特定的 NPM 包，并且在能够看到任何代码成功执行的输出之前，先要搭建好所有的 WebPack 基础设施。在本章更新版中，我们将采用一条更简单、劳动密集度更低的路径来达到同样的目的，并且可以说能取得更好的效果。为此，我们将使用一个流行的 React 命令行界面（CLI），名为 `CreateReactApp`。针对本章的具体需求，我们将使用这个工具来创建初始项目和开发流程。关于此工具所有功能的更多详细信息，请访问其网站：[`https://create-react-app.dev/`](https://create-react-app.dev/)。

你可以通过打开命令提示符并执行以下语句，将此命令行工具安装到你的机器上：

```
npm install -g create-react-app
```

上述命令假设你的机器上已安装了较新版本的 Node。如果你发现尚未安装 Node，可以从 [`www.nodejs.org`](http://www.nodejs.org) 下载安装程序。本章将全程使用此工具。

一旦在你的机器上安装了 `CreateReactApp` CLI，我们就可以利用它来搭建初始项目结构。为此，请在控制台中导航到你想要创建新 React 项目的上级文件夹。进入该文件夹后，使用以下命令来创建你的初始 React 应用：

```
npx create-react-app spystore-react --typescript --use-npm
```

上述命令行利用 Node 包执行器（`npx`）来执行之前安装的 `CreateReactApp` CLI。传递给 CLI 的第一个参数是我们想要创建的 React 应用的名称（`spystore-react`）。一个以此命名的文件夹将在当前位置创建，所有生成的文件都将放入此文件夹中。我们传递给 CLI 的最后两个参数表明我们想要使用 TypeScript 语言（为了与本书其他章节保持一致），并且我们想要使用 NPM 作为项目的包管理器。CLI 的默认包管理器是 Yarn。如果你只想使用 Yarn，请不要指定最后一个标志（`--use-npm`）。如果未设置 `--typescript` 标志，生成的 React 应用将使用 ES6 和 Babel。

执行上述命令后，你应该会在控制台中看到输出，其中提供了一些关于所执行操作的信息。首先，整个解决方案文件夹结构会创建完成，其中包含一组创建基线（且为空）React 项目所必需的默认文件。这包括包含所有必要 React 包和用于运行及管理项目脚本的 `package.json` 文件、一个简单的 `Index.html`、一些基本样式以及一些简单的 React 组件。此外，CLI 会自动执行对 `npm install`（如果你保留了默认包管理器，则为 `yarn install`）的调用。这意味着所有必要的 React NPM 包将已经被下载到 `node_modules` 文件夹中。最后，新创建的文件夹将被初始化为一个 GIT 仓库。最终的文件夹结构应如下所示（在 Visual Studio Code 中查看）：

![../images/416920_2_En_12_Chapter/416920_2_En_12_Fig1_HTML.jpg](img/416920_2_En_12_Fig1_HTML.jpg)

图 12-1

初始项目结构

现在，你可以在你选择的 IDE 中打开该解决方案，并查看已生成的初始文件和结构。本章的剩余部分将花时间修改这个初始设置，以完成完整的 Spystore React 实现。我们将以此初始设置为起点，添加所有必要的代码和组件，以学习 React 并构建我们的初始解决方案。

## NPM 包和脚本

在我们深入探讨如何在我们新创建的应用中开始构建 Spystore React 应用之前，让我们先看看 `CreateReactApp` CLI 已经为我们完成的一些设置工作。首先，CLI 已经在我们的应用根文件夹中添加了一个 `package.json` 文件。在此文件中，它包含了我们在构建 React 应用时起步所需的最基本的 NPM 包。它还包含了一些非常有用的 NPM 脚本，这些脚本使我们能够在开发过程中轻松地处理我们的应用，并执行常见任务，例如为部署打包所有资源。

为我们创建的 `package.json` 文件如下所示：

```json
{
"name": "spystore-react",
"version": "0.1.0",
"private": true,
"dependencies": {
"@types/jest": "24.0.18",
"@types/node": "12.7.3",
"@types/react": "16.9.2",
"@types/react-dom": "16.9.0",
"react": "¹⁶.9.0",
"react-dom": "¹⁶.9.0",
"react-scripts": "3.1.1",
"typescript": "3.6.2"
},
"scripts": {
"start": "react-scripts start",
"build": "react-scripts build",
"test": "react-scripts test",
"eject": "react-scripts eject"
},
"eslintConfig": {
"extends": "react-app"
},
"browserslist": {
"production": [
">0.2%",
"not dead",
"not op_mini all"
],
"development": [
"last 1 chrome version",
"last 1 firefox version",
"last 1 safari version"
]
}
}
```

前述文件中包含几个重要部分，我们首先要关注的是“dependencies”（依赖项）部分。正是在这一部分，我们可以看到基础 React 应用所需的八个 NPM 包。

其中四个依赖项是 TypeScript 类型定义文件，其名称以 `@types` 开头。这些文件供您可能选择用于编辑 TypeScript 代码的各种 IDE 使用，使 IDE 能够为您的 TypeScript 代码提供丰富的开发体验和 IntelliSense（即智能提示）。由于 React 本身并非用 TypeScript 编写，而是一个纯 JavaScript 库，这些类型包为 IDE 提供了额外的类型信息。

`package.json` 中列出的接下来两个依赖项（“react”和“react-dom”）是构成 React 库本身的 NPM 模块。名为“react-scripts”的包作为 CreateReactApp CLI 的一部分被包含在内，它包含了管理项目以及自动化开发和构建过程所需的所有必要功能。最后一个依赖项是 TypeScript 编译器。

总的来说，这八个 NPM 包几乎是使用 TypeScript 语言高效开发 React 应用所需的最低限度（我们在通过 CLI 创建这个初始应用时选择了这样做）。在本章后面，我们将向此文件添加更多 NPM 包，用于构建 SpyStore 的 React 特定功能。

在生成的 `package.json` 文件中，我们要关注的第二个重要部分是“scripts”（脚本）块。这个块通常用于提供一系列预构建的命令行脚本，我们可以与开发团队共享这些脚本以执行特定任务。生成的 `package.json` 文件包含四个用于协助各种任务的脚本：

```json
"scripts": {
  "start": "react-scripts start",
  "build": "react-scripts build",
  "test": "react-scripts test",
  "eject": "react-scripts eject"
},
```

当您位于与 `package.json` 文件相同的文件夹中时，可以从命令行执行这些脚本。要执行 NPM 脚本，只需输入：

```
npm run <script-name>
```

对于“start”命令，您可以无需“run”参数即可执行，如下所示。以下两个命令都可以调用 `package.json` 中的“start”脚本：

```
npm start
```

或

```
npm run start
```

要执行“build”脚本，我们只需使用以下命令：

```
npm run build
```

在前面的脚本块中，我们可以看到提供的四个命令只是相对简单的命令行脚本（如“react-scripts start”）的快捷方式。正如我们之前提到的，新 React 应用中指定的 NPM 包之一叫做“react-scripts”。这个包包含一组命令行工具，我们可以利用它们来简化 React 应用的整体开发和构建步骤。例如，这个包遵循一系列行业公认的最佳实践，封装了所有必要的 WebPack 打包和部署功能。在本书的先前版本中，本章节重点介绍了配置 WebPack 以简化这些场景，而这一更现代的版本则依赖“react-scripts”包来执行所有相同的步骤，开发人员需要的手动设置少得多。需要注意的是，WebPack 仍然是底层工具，它自动化了将所有 React 资产打包和设置成高效的代码包以用于开发和部署的过程。我们只是不一定需要看到原始的 WebPack 配置，而是让 CLI 工具使用其默认的 WebPack 配置选项运行。

在继续讨论初始应用设置的其他细节之前，让我们先尝试一些我们之前提到的基本命令。如果您的命令提示符仍然打开，请通过输入以下命令导航到新创建的文件夹：

```
cd spystore-react
```

现在您当前的位置与 `package.json` 所在位置相同，请输入以下命令：

```
npm start
```

上述命令将执行 `package.json` 中指定的“react-scripts start”命令。此命令将使用内置的 WebPack 设置将所有 TypeScript 源代码编译为 JavaScript，收集应用运行所需的所有资产（包括图像、样式表等）到一组高效的“包”中，并将最终的包加载到内存中，然后由一个内存 Web 服务器（使用 Node）在特定端口（默认为 3000）上监听这些包。随后，它会打开一个指向此特定位置的 Web 浏览器，以便您查看 React 应用的默认视图。

如果一切顺利，您应该会看到简短的命令行输出，指示编译成功，并告知您 React 应用可以通过哪个 URL 访问。您还应该看到一个新的浏览器实例，其中包含一个简单的 HTML 输出，带有一个图像和“Learn React”链接（这是 CLI 生成的默认组件，用于确保一切正常工作）。

同样非常重要的一点是，您刚刚执行的命令（“npm start”）并未完全退出回到命令提示符，而是暂停并监视项目文件夹中所有文件的变化。如果您编辑任何文件，它将检测到更改并重新执行整个编译、打包和部署过程，然后刷新您的浏览器。这是一个`非常`重要的步骤，需要了解，因为在任何开发过程中，我们都需要打开一个终端，执行此命令（“npm start”）并等待更改。然后，我们可以使用自己选择的 IDE 编辑代码和应用内容，同时看到更改立即反映在关联的浏览器中。如果我们的代码或结构中出现错误，CLI 的 WebPack 编译器会将必要的错误信息和位置输出到控制台，以便我们解决问题。

要测试此设置，您可以在 IDE 中打开 `spystore-react` 文件夹并编辑 `/src/app.tsx` 文件。此文件的默认内容如下所示：

```tsx
import React from 'react';
import logo from './logo.svg';
import './App.css';

const App: React.FC = () => {
  return (
    <div className="App">
      <header className="App-header">
        <img src={logo} className="App-logo" alt="logo" />
        <p>
          Edit <code>src/App.tsx</code> and save to reload.
        </p>
        <a
          className="App-link"
          href="https://reactjs.org"
          target="_blank"
          rel="noopener noreferrer"
        >
          Learn React
        </a>
      </header>
    </div>
  );
}

export default App;
```

在您看到文本“Learn React”的地方，您可以将其更改为任何其他文本（例如“Learn React Now”）并保存文件。如果您打开了终端并且“npm start”命令正在运行，您应该会看到它检测到了对此文件的更改，并将重新编译您的代码并刷新浏览器。此更新将反映在控制台输出中，因为它会滚动显示正在执行的命令的信息。如果您正在查看浏览器，您应该会在保存更改后不久看到新文本出现在屏幕上。

正是这种修改代码并立即获得更改视觉反馈的高效循环，使得这种 UI 开发如此强大。在本章的剩余部分，我们将在实现 SpyStore React 应用时继续构建这一概念。在本章的后续部分，我们还将讨论 `package.json` 中的其他主要命令。

## TypeScript 配置

接下来我们要审查的默认应用设置中的另一部分是 TypeScript 的使用。由于我们选择了使用 TypeScript 语言，CLI 自动将 TypeScript 编译器（或者更准确地说，转译器）以及一些 TypeScript 类型定义添加到了我们的 `package.json` 文件中。当它执行内部的 WebPack 构建和部署时，也会注明我们使用了 TypeScript。它确保高效地编译我们的 TypeScript 代码，同时也能识别 `.TSX` 和 `.JSX` 文件格式（我们将在后面讨论），并处理这些文件的转译。

CLI 采取的另一个关键步骤是在项目根目录中包含一个名为 `tsconfig.json` 的文件。该文件能被 TypeScript 编译器识别，并提供了一组编译器在编译（或转译）代码时使用的默认设置。关于此文件及其使用的信息，可以在前一章关于 TypeScript 语言的内容中找到。基于我们对 React 的使用，该文件预设了许多默认配置值，使得在 React 中使用 TypeScript 变得非常容易。

以下展示了我们初始的 `tsconfig.json` 文件内容：

```json
{
  "compilerOptions": {
    "target": "es5",
    "lib": [
      "dom",
      "dom.iterable",
      "esnext"
    ],
    "allowJs": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "module": "esnext",
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react"
  },
  "include": [
    "src"
  ]
}
```

上述设置通常保持原样用于 React 开发，我们不会全面概述 TypeScript 编译器的所有选项及其影响。然而，指出几个关键设置及其对我们后续开发 React 应用的重要性是很有必要的。

首先，是包含了 `"jsx"` 选项及其值 `"react"`。这个选项告诉 TypeScript 编译器识别具有 JSX 或 TSX 扩展名的文件。这些文件格式以及 React 如何使用它们将在后面讨论，但如果没有在 `tsconfig.json` 文件中相应地设置此选项，TypeScript 编译器将无法识别它们，也无法将它们适当地转译为我们期望的格式。这实际上会使开发 React 应用变得不可能。

接下来，`tsconfig.json` 的最后一部分是一个 `"include"` 块，它是一个 TypeScript 编译器会识别的文件夹数组。该数组中列出的唯一文件夹是 `"src"` 文件夹。这意味着我们只应在 `"src"` 文件夹下添加 TypeScript 文件，否则编译器将无法正确找到它们。

## 初始项目结构

在开始实现 SpyStore React 应用之前，我们要审查的新应用文件夹的最后一个部分是项目的总体文件夹结构。默认设置相对扁平，只包含两个文件夹。

第一个文件夹名为 `"public"`，包含初始的图像、样式和一个（相对）空的 `index.html` 文件。此文件夹中的项目在构建周期中会被复制到部署文件夹的根目录。你可以根据需要在此文件夹中添加或编辑文件。这里找到的初始图像包括 CLI 生成的临时 UI 所使用的 React 标志。

默认应用结构中的第二个文件夹名为 `"src"`。我们将在这个文件夹中创建我们添加到项目中的大部分代码和其他资源。如前所述，TypeScript 编译器只会包含此文件夹下的代码。`"src"` 文件夹中包含的默认文件包括一些引导代码，用于将初始 React 组件附加到我们的 `index.html`（此过程将在后面讨论），以及一个名为 `App` 的初始 React 组件。

当我们深入创建实际的 SpyStore React 实现时，我们将从修改或删除其中一些初始文件开始。

最后，为了完整性，CLI 还在应用文件夹的根目录中生成了几个我们尚未讨论的额外文件。第一个是 `.gitignore` 文件，它告诉 Git 仓库在此类项目中不应跟踪哪些标准文件。第二个是 `readme.md` 标记文件，它描述了一些关键设置，并提供了关于前面章节讨论的 `package.json` 脚本的使用细节。

## React 简介

现在我们已经通过 CreateReactApp CLI 设置了初始项目结构，并讨论了它创建的项目的一些默认文件和结构，我们可以继续学习 React 的核心概念，并使用此框架实现 SpyStore 界面。

首先，重要的是要注意 React 非常专注于成为一个用于开发用户界面的框架。因此，在许多方面，React 在核心服务和其他“管道”方面比 Angular 包含的内容要少得多。React 不包含任何原生的依赖注入方式，也没有模块的概念（除了 NPM 包）。React 主要专注于通过组合一系列“组件”来构建强大的用户界面。它还支持强大的路由基础设施。在这两个领域内，React 的功能与 Angular 的功能有所重叠。除了基于组件的界面和路由之外，使用 React 的开发人员需要寻找外部库来替代 Angular 开发人员可能从核心 Angular 库中获得的一些功能。这种需求既不好也不坏，而是 Facebook 的 React 团队做出的设计决策。他们专注于一个强大的库，以做好一件事，并有意识地决定不包含超出实现这些目标所需的任何内容。另一方面，Google 的 Angular 团队决定包含一个更具意见性的框架和一组服务，以解决更广泛的架构难题，并鼓励（并在某些方面强制）一种更明确的实现模式。

## 组件

React 的核心概念之一是“组件”的概念。

React 中的组件与 ES6 中规定的组件基础设施能够很好地结合。React 中的组件概念类似于 Angular 或其他 Web 框架中的组件。

### 一个组件

通常是一个 HTML 视图或 HTML 视图的一部分（如果使用非 HTML 框架，例如 React Native，则可能是某种类型的 UI 视图）。它可以是一个完整的屏幕，也可以简单到像表格中的一行。任何规模的 React 应用程序实际上都是一系列包含其他组件的组件。“根”级组件可以被视为你的“页面”，而一个顶级组件可能由多个不同的较小组件构建而成。一个设计良好的 React 系统能够高效地利用组件来最大化复用，并将特定于屏幕某个区域的功能隔离到更小的组件中。像页眉、导航菜单和页脚这类元素传统上会被分离到它们自己的组件中。

组件可以按照多种不同的模式来构建。许多开发者在创建他们的 React 组件时会遵循不同的模式和实践。无论你使用的是 TypeScript 还是纯 JavaScript，或者你想采用更面向对象的方法还是函数式的方法来构建组件。

在 React 生态系统中，有大量优秀的开发者群体，他们遵循不同的架构模式和发展风格来使用这个框架。为了本章的目的，我们将采用一种更面向对象的方法，并将我们的 React 组件构建为继承自基类的 TypeScript 类。

遵循这种模式，在 React 中构建组件就像创建一个继承自（或在 TypeScript 中“扩展”）基类 `React.Component` 的类一样简单。由于 `@types/react` 已经作为依赖项包含在我们的 `package.json` 文件中，大多数现代的 TypeScript 开发环境都会为我们提供针对原生 React 类的完整 IntelliSense。以下示例演示了一个非常简单的名为 `App` 的 React 组件（假设在名为 `app.tsx` 的文件中）：

```typescript
import * as React from "react";
export class App extends React.Component {
  render() {
    return (
      <div>Hello World</div>
    )
  }
}
```

请注意，`App` 组件继承自 `React.Component`，这将使我们能够访问一些有用的工具方法和属性。它包含一个名为 `render()` 的单一方法。`render()` 方法不接受任何参数，并且目前没有指定返回类型（这意味着推断为 `any`）。

`render` 方法目前只有一行代码，用于返回一些标记。正如我们之前提到的，这个示例中的标记是直接放在 JavaScript 函数内部的。我们返回的不是像 `"<div>Hello World</div>"` 这样的字面字符串，而是将该标记直接嵌入到 JavaScript 中。React 通过规定组件必须有一个 `return` 方法来返回组件想要渲染的元素，从而实现其目的。React 使用其自己的“内存中”HTML 元素表示，这被称为“虚拟 DOM”。React 库包含许多用于构建其自身 DOM 层级结构表示的工具类和函数。

`render` 方法可以重写为手动创建其单个元素，如下所示：

```typescript
render() {
  return React.createElement('div', null, `Hello World`);
}
```

这段代码使用了 React 库的一个通用工具函数（`createElement`）来实例化一个新的 React 虚拟元素实例。React 渲染引擎知道要将此元素渲染为一个包含字符串 `“Hello World”` 的 `<div>` 标签。

这并不复杂，但可以想象，通过嵌套多次调用 `createElement` 来构建复杂的 HTML 用户界面将极其耗时、容易出错且效率低下。出于这个原因，React 开发者提出了一种名为 JSX 的新文件类型。JSX 文件只是普通的 JavaScript，通过一个预处理器运行，该预处理器会将任何原生标签转换为对应的 `React.createElement` 调用。实际上比这要复杂一些，但也不会复杂太多。我们在开发环境设置中简要使用过的 TSX 扩展名只是 JSX 的一个 TypeScript 变体。这表示标签的相同预处理将会发生，并且应该使用 TypeScript 编译器来将结果文件生成 JavaScript。

使用前面的代码示例，一个包含 React 组件 `render` 方法的 TSX 文件如下所示：

```tsx
render() {
  return (
    <div>Hello World</div>
  )
}
```

一旦 TSX 编译器完成其转换步骤，生成的 TypeScript 将如下所示：

```typescript
render() {
  return React.createElement('div', null, `Hello World`);
}
```

在这个小例子中很容易看出直接的关联，但想象一下更复杂的 UI，比如我们将作为 SpyStore 实现的一部分来开发的 UI。将我们的标记直接表示在组件的 TypeScript 中，比一组复杂的、用于创建 JavaScript 元素类的各种 React 方法调用要更容易管理和维护。

### JSX 语法

JSX 语法（由于我们使用了 TypeScript，即使我们使用的是 TSX 扩展名，我们也会这样称呼它）非常强大，但有一些你必须注意的怪癖。

首先，每个 React 组件的 `render` 方法必须返回包含单个根组件的标记。你可以通过将任何复杂内容包裹在 `<div>` 或 `<span>` 标签中来实现这一点。

其次，JSX 中的元素名称是区分大小写的。JSX 编译器假定它看到的所有小写元素都是 HTML 元素，并相应地将其逐字包装在 `React.createElement` 调用中。这对于标准的 HTML 标记标签（如 `<div>`、`<span>` 等）效果很好。

如果 JSX 处理器遇到一个首字母大写的标签，它会假定这是一个变量或子组件。

让我们看看下面这个名为 `Greeting` 的简单 React 组件：

```javascript
import * as React from "react";
export class Greeting extends React.Component {
  render() {
    return (
      <div>Hello { this.props.name}!</div>
    )
  }
}
```

这个组件与我们之前的简单示例非常相似，但在 JSX 标记中确实有一些不同的语法。我们稍后会讨论这一点。现在，让我们考虑另一个（再次）名为 `App` 的 React 组件：

```javascript
import * as React from "react";
import { Greeting } from "./Greeting";
export class App extends React.Component {
  render() {
    return (
      <div>
        <Greeting name="Kevin" />
      </div>
    )
  }
}
```

在 `App` 组件中，我们看到我们包含了一个引用 `Greeting` 组件的 `import` 语句。然后，在 `App` 组件的 `render` 方法中，我们通过包含一个名为 `Greeting` 的元素标签（大小写很重要）来引用 `Greeting` 组件。

这个强大的概念允许一个 React 组件仅仅通过导入其他组件并将其作为适当命名的标签包含进来，就能使用它们。请注意，`App` 不仅在其标记中使用了 `Greeting` 元素，还在该元素上设置了一个名为 `name` 的属性。`Greeting` 组件可以通过其 `props` 对象（通过基类 `React.Component` 暴露）访问这个属性。在 `Greeting` 组件的 `render` 方法中，你的一种做法是：

```javascript
render() {
  return (
    <div>Hello { this.props.Name}!</div>
  )
}
```

在 `render` 方法中，我们使用花括号语法将动态值注入到标记树中。在此示例中，输出将是 `"Hello Kevin"`。将属性从 React 组件传递到其子组件是一个强大的概念，我们稍后将详细讨论。React 中使用的花括号语法在某些方面类似于 Angular 模板引擎（在其他方面则略有不同）。使用此语法，任何 JavaScript 表达式都可以作为 JSX 标记的一部分进行求值。当我们开始整合 SpyStore 的 React 实现时，我们将列举许多关于如何使用此语法的示例。

关于 React 中 JSX 语法的另一个关键点是，它并非 100% 的 HTML。由于 React 的设计是使用 JSX 将标记直接混合到 JavaScript 中，因此必须对两个世界中都存在的关键字做出某些让步。一个重要的例子是向标记添加 CSS 类名。在原始 HTML 中，你可以有一个像 `<div class=”header”>` 这样的元素。尝试将相同的标记添加到 JSX 文件会导致问题，因为 JavaScript 语言有一个名为 `class` 的关键字，其含义不同。因此，在你的 JSX 中，你需要使用属性 `className` 而不是 `class`。当 JSX 文件被解析为 JavaScript，并最终在虚拟 DOM 和物理 DOM 元素保持同步时渲染为原始 HTML 元素时，它知道将 `className` 属性替换为 `class` 属性以兼容当前浏览器。有许多 DOM 元素在 TSX/JSX 文件中无法使用与纯 HTML 相同的名称来表示（由于与 JavaScript 语言的命名冲突）。这些元素的完整列表可在此链接找到：[`https://facebook.github.io/react/docs/dom-elements.html`](https://facebook.github.io/react/docs/dom-elements.html)。如果在你的 JSX 标记（或任何有效的 TypeScript）中发现错误，WebPack 构建过程将失败，并且有关错误详情的输出将在控制台窗口中显示为红色。

“引导”React 应用程序的第一步是包含一行代码，将你的第一个 React 组件直接渲染到 DOM 中。这是通过调用 `ReactDOM.render` 完成的。此函数接受两个参数：你想要渲染的 React 组件以及你想要替换的 DOM 元素。如果你查看 CLI 生成的 `index.tsx` 文件，你将找到以下代码（为清晰起见已简化）：

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';
ReactDOM.render(<App />, document.getElementById('root'));
```

在调用 `ReactDOM.render(<App />, document.getElementById('root'))` 时，我们指定了要直接作为 JSX 标记渲染的 React 组件。`document.getElementById` 在 `/public/index.html` 文件（我们应用中唯一的 HTML 文件，也是我们 UI 的根）中查找，并找到 `<div id="root"></div>` 元素作为 React 项目的根。如此简单，我们就可以将 JSX 标记渲染到实际的 DOM 中。

对于那些熟悉 Angular（或已完成上一章示例）的人来说，你可能已经注意到 Angular 管理 UI 标记的方式与 React 管理此标记的方式存在巨大差异。在 Angular 中，任何高级标记通常与 Angular 组件分开保存，并且标记和组件类（由 Angular 识别的 `@component` 装饰器定义）被“绑定”在一起。这种 UI 与代码的分离在大多数 MVVM 或 MVC 框架中很常见，许多开发者更喜欢这种方式。在 React 中，设计决策是允许开发者紧密混合代码和标记以提高速度，并消除 Angular 为支持其分离而需要的许多其他元素（例如指令）。React 在许多场景下更轻量、更快速，因为其实现通常需要更少的开销，并且专注于一个极快的 UI 渲染引擎。我们还没有讨论 React 如何仅使用其在 React 组件管理的虚拟 DOM 中检测到的更改来高效更新物理 DOM。这是 React 的强项之一，也是我们将在 SpyStore UI 整合过程中指出的内容。

React 及其组件结构还有很多内容，我们将在构建 SpyStore UI 时演示其中的许多概念。目前，对组件基础和 JSX 语法的概述应该足够了。

## 应用程序组织

在通过使用 React 实现 SpyStore UI 来进一步学习 React 之前，让我们讨论一些关于如何组织 React 代码的早期决策。在本章前面，我们决定所有自定义代码和其他 UI 资源将组织在项目根目录下的 `/src` 文件夹中。在该 `/src` 文件夹中，我们将创建三个子文件夹：`/components`、`/services` 和 `/styles`。SpyStore 应用程序的所有自定义 React 代码都将放置在 `/components` 文件夹中。

在每个文件夹下，我们可以轻松创建子文件夹以进一步组织代码和资源。虽然这种结构非常适合我们较小的应用程序，但在组织你自己的生产解决方案时，思考在你的环境和团队中哪种方式最有效总是有益的。

为了为我们的 SpyStore 实现奠定基础，我们将在 `/src` 下创建的三个文件夹将包含以下内容：

*   **Components**：我们所有的 React 组件都将组织到此文件夹中。如有必要，我们可以进一步将它们分组到子文件夹中，并附带相关文件，例如测试或特定于组件的 CSS 样式。
*   **Services**：此文件夹将包含我们在客户端应用程序中需要的任何工具类。在 SpyStore 示例中，我们将通过 NSwag（稍后讨论）将 API 代理类生成到此文件夹中。其他工具（或“服务”）类也可以放在此处。
*   **Styles**：此文件夹将包含我们的 CSS 和 SASS 文件，以及这些全局样式使用的一些图像。

随着我们向各个 `/src` 文件夹中添加项目，这些项目将被其他各种组件引用（或导入）并使用。CLI 使用的 WebPack 构建过程会自动识别这些新文件，并将它们相应地打包到我们的输出中。我们无需执行任何额外的配置步骤，也无需以任何方式修改开发流程。只需将文件添加到适当的位置，并根据需要使用这些文件即可。如果 WebPack 确定我们应用程序的某些方面依赖于这些文件，那么它们会在下一次刷新或发布时自动包含进来。

在进入 React 组件实现之前，接下来的两节将讨论我们计划如何在 React 应用程序中通过 API 访问数据。

## 模型

如前所述，TypeScript 的一大优势在于，它能够在编写 JavaScript 应用程序的同时，依赖类型安全的编译器来帮助强制执行编码标准并降低出错的可能性。我们仍然可以使用 TypeScript 并大量依赖无类型（即 `any`）对象，但这会让我们继续面临各种错误和不良编码实践的风险。因此，SpyStore React 实现将使用一组与 SpyStore API 返回类型相匹配的 TypeScript 类。这将使我们能够将 JSON API 结果转换为这些类，并确保其余的 TypeScript 代码相应地使用这些模型。如果我们拼错了属性名称，TypeScript 编译器会立即通知我们。

为了演示这一概念，通过 SpyStore API 暴露的 `Product` 类的 TypeScript 接口如下所示：

```typescript
export interface IProduct {
details?: ProductDetails | null;
isFeatured?: boolean | null;
unitCost?: number | null;
currentPrice?: number | null;
unitsInStock?: number | null;
categoryId: number;
shoppingCartRecords?: ShoppingCartRecord[] | null;
orderDetails?: OrderDetail[] | null;
categoryName?: string | null;
id?: number | null;
timeStamp?: string | null;
}
```

值得注意的是，前面的一些属性数据类型也是复杂对象。遵循这种模式，我们可以将所有必要的 API 输入和输出重新创建为 TypeScript 类或接口，从而使我们的客户端代码在处理发送到 API 或从 API 返回的代码时，能够享受 IntelliSense 和类型安全带来的好处。

我们可以手动编写所有这些类（或接口），但这既耗时又容易出错。而且，如果 API 中的结构添加或删除了属性，也很难一致地进行调整。因此，我们将演示一种通过名为 `NSwag` 的工具直接从 API 自动生成这些模型（以及用于进行实际 API 调用的代理服务）的方法。该工具及其使用过程将在下一节中讨论。

需要理解的一个重要点是，我们只会自动生成专门发送到 API 或从 API 返回的项目的模型类。这有助于保持客户端代码和 API 代码的同步。当然，在其他场景下，你可能需要编写自己的客户端模型，仅供客户端使用。

## API 服务

本书前面的章节演示了通用数据访问代码以及各种用户界面实现所使用的 API 包装器的实现。完整的 SpyStore API 封装在一个托管在 `Docker` 容器中的 .NET Core API 中，你应该已经在开发机器上运行了该容器，并且最终它将被部署到相同（或类似）容器中的托管环境中。本章中的 React 代码将利用此 API 及其端点来读写所有必要的数据。随着我们逐步深入本章并开始使用此处描述的服务来读取 SpyStore 数据，我们需要确保此 `Docker` 容器和相应的 API 服务正在运行，并在正确的端口上监听。

很难想象一个具有一定复杂度的 React 应用可以完全存在于浏览器中，而不需要通过某个远程 API 与数据进行交互。通常，我们必须找到一种方法来调用各种 API，并在发送到 API 之前处理数据，以及高效地处理从各种调用返回的数据。得益于 `Swagger` 和 `OpenAPI`（[`https://swagger.io/`](https://swagger.io/)）等技术，现在 API 暴露其提供的服务和数据的元数据变得极其容易（且常见），因此，额外的工具可以利用这些元数据来简化与这些 API 的交互。如本书第一部分所述，SpyStore API 支持这些标准，并暴露了一个 `swagger.json` 和一个 `Swagger UI`。

在 SpyStore React 应用程序中，我们希望快速高效地访问本书前面开发的所有 API 端点，并且希望尽可能高效地处理发送到这些 API 端点或从这些端点返回的数据（同时享有 TypeScript 提供的所有类型安全）。我们将通过使用一个名为 `NSwag` 的工具来自动生成一组用于调用 API 的 TypeScript 客户端类来实现这一点。该工具还将生成一组强类型的接口和模型类，这些接口和模型类代表了 API 作为参数或结果暴露的所有视图模型。该工具在很大程度上依赖于 SpyStore API 暴露的 `Swagger` 文档来实现其目标。如果 API 没有暴露 `Swagger` 文档，那么我们将被迫手动编写所有 API 客户端代码和所有模型类。本书的上一版本就是这种情况。

有许多工具可以帮助我们自动化这种代理生成。其中一个工具是 `Swagger` 社区提供的 `Swagger CodeGen`（[`https://swagger.io/tools/swagger-codegen/`](https://swagger.io/tools/swagger-codegen/)）。我们将使用的工具叫做 `NSwag`（[`https://github.com/RicoSuter/NSwag`](https://github.com/RicoSuter/NSwag)）。这两个工具类似，都可以指向一个 `Swagger` 文档（本地或通过 URL），并生成用于调用 API 的客户端代理。虽然 `NSwag` 的名称表明它是一个 .NET 工具（如果你愿意，实际上有一个用于运行它的 .NET Windows UI），但我们几乎总是在非 Windows 环境中以及针对 Angular 和 React 等项目将其作为命令行界面使用。

### 配置 NSwag

我们将通过 `NPM` 将 `NSwag` 作为 `devDependency` 添加到项目中。为此，请打开项目中的 `package.json` 文件，并在 `"dependencies"` 块之后添加以下 `"devDependencies"` 块：

```json
"devDependencies": {
"nswag": "13.0.6"
},
```

添加此块后，你需要再次运行 `"npm install"`，以确保新的依赖项被正确下载并安装到你的 `"node_modules"` 文件夹中。

现在 `NSwag` 已安装，你可以通过在终端中输入命令 `"npx nswag"` 来确认其可用性。这将使用无特定设置执行该工具，并输出默认的帮助文本，指示有哪些选项可用。

为了成功运行 `NSwag`，我们需要为其提供一个包含所需设置的配置文件。这些配置文件通常具有 `".nswag"` 扩展名。首先，在项目根目录下创建一个名为 `"spystore.react.nswag"` 的新文件。在此文件中，我们需要包含以下设置：

# NSwag 配置与环境变量

## 配置文件示例

以下是 NSwag 的一个配置文件示例：

```json
{
  "swaggerGenerator": {
    "fromSwagger": {
      "url": "http://localhost:32768/swagger/v1/swagger.json",
      "output": null
    }
  },
  "codeGenerators": {
    "swaggerToTypeScriptClient": {
      "rxJsVersion": 6.4,
      "className": "{controller}Client",
      "moduleName": "",
      "namespace": "",
      "typeScriptVersion": 3.3,
      "template": "Fetch",
      "promiseType": "Promise",
      "dateTimeType": "Date",
      "nullValue": "Null",
      "generateClientClasses": true,
      "generateClientInterfaces": false,
      "generateOptionalParameters": true,
      "wrapDtoExceptions": false,
      "clientBaseClass": null,
      "useTransformOptionsMethod": false,
      "useTransformResultMethod": false,
      "generateDtoTypes": true,
      "operationGenerationMode": "MultipleClientsFromOperationId",
      "markOptionalProperties": true,
      "generateCloneMethod": false,
      "injectionTokenType": "InjectionToken",
      "httpClass": "HttpClient",
      "typeStyle": "Class",
      "generateDefaultValues": true,
      "excludedTypeNames": [],
      "handleReferences": false,
      "generateConstructorInterface": true,
      "importRequiredTypes": true,
      "useGetBaseUrlMethod": false,
      "baseUrlTokenName": "ApiBaseUrl",
      "output": "./src/services/api.client.ts"
    }
  }
}
```

虽然上述设置文件有些冗长，但查看它应该能让你对 `NSwag` 工具的功能有所了解。文件的第一部分为 `NSwag` 提供了它应使用的 Swagger 文档的位置，以推导出 API 的结构。在我们的案例中，这是一个指向运行 API 的本地 Docker 容器的本地托管 URL。如果上述设置文件中使用的端口与你特定 Docker 文件使用的端口不匹配，请相应地进行调整。

下一部分提供了该工具应使用的所有配置选项。此 JSON 的外部部分表明我们正在使用 `SwaggerToTypescript` 客户端。此 JSON 块内的所有设置都专门针对该客户端。`NSwag` 还有许多其他内置客户端，用于生成 API 代理类。还有一个非常特定于 Angular 项目的客户端，它使用原生的 Angular HTTP 服务进行所有网络通信。我们选择的客户端将使用一个名为 `Fetch` 的流行 NPM 包进行网络通信。

你将在该文件中看到的另一个核心设置是，我们告诉 `NSwag` 将其生成的代码输出到一个名为 `./src/services/api.client.ts` 的文件中。一旦代码成功生成到那里，我们就可以从该文件将类导入到我们的 React 组件和其他代码中。

创建好文件并使用上述设置配置好内容后，你可以使用以下命令运行 `NSwag`：

```
npx nswag run spystore.react.nswag
```

如果你的 Docker 镜像已启动并且 API 正在正确的 URL 上监听，你应该会在终端输出中看到一条成功消息。你还应该看到在项目的 `/src/services` 文件夹中创建了一个新文件。

根据 Spystore API Swagger 文档的结构以及我们刚刚创建的文件中指定的设置，所有 API 客户端和模型都将在一个文件（`./src/services/api.client.ts`）中创建。

在我们能够使用这个新生成的代码成功编译应用程序之前，还需要执行一个额外的步骤，即向我们的 `package.json` 中添加几个 NPM 包。`NSwag` 生成的代码（基于上述设置）依赖于一个名为 `fetch` 的 NPM 包来执行其对 API 的实际网络调用。它还依赖于 `rxjs` 来提供清晰的异步接口（通过 Observables）。因此，我们需要将以下 NPM 包添加到 `package.json` 的 `dependencies` 部分：

```
"fetch": "1.1.0",
"rxjs": "6.5.2",
```

将上述行添加到 `package.json` 后，你需要运行 `npm install` 命令以确保它们被正确下载。

当后端 API 发生更改，并且 Docker 镜像更新了新的端点或模型时，你可以简单地使用相同的命令重新运行 `NSwag` 工具。如果 API 的结构发生了导致本地 React 代码中断的变化，你将立即知道这一点，并能够根据需要解决问题。这个过程是一种非常简化的方式，可以确保你的本地代码与 API 在所有端点、模型和属性上保持同步。它也比手动编写自己的代理类和模型高效得多。

当你开始在后文使用 API 客户端类时，你将开始理解它们以及它们如何用于与 API 交互。

## 环境变量

在我们讨论通过这个新生成的基础设施调用后端 API 的同时，我们还必须考虑我们的客户端使用什么基础 URL 来访问 API。这个基础 URL 在我们的开发环境中可能指向一个 localhost 端点，但在测试或预发布环境中需要是一个不同的 URL，当应用程序托管在生产环境中时，又需要是另一个不同的 URL。因此，我们需要一种干净的方法来外部化此类设置，并能够在各种环境中一致地更改它们。出于本书的目的，我们将使用环境变量。

为了演示这个概念，我们将在 `spystore-react` 产品的根目录下创建一个名为 `.env`（注意前面的点）的空文本文件。

在此文件中，粘贴以下行：

```
REACT_APP_SPYSTORE_API_URL=http://localhost:32768
REACT_APP_SPYSTORE_USERID=1
```

这个文件（及其非常具体的名称）将被我们的 React 应用程序用来向我们的应用提供外部设置。这些值可以在不同的环境中被特定于该环境的值覆盖。使用前缀 `REACT_APP_` 是 `CreateReactApp` 基础框架使用的一种约定（我们在此遵循了该约定）。

要在我们的代码中读取这些值中的任何一个，我们可以使用以下语法：

```
const baseUrl = process.env.REACT_APP_SPYSTORE_API_URL;
```

`CreateReactApp` 基础框架还提供了一种非常简单的方法，让你可以强类型地访问环境变量。

将以下代码添加到与我们初始项目一起创建的 `/src/react-app-env.d.ts` 文件中：

```
declare namespace NodeJS {
  interface ProcessEnv {
    REACT_APP_SPYSTORE_API_URL?: string;
    REACT_APP_SPYSTORE_USERID?: string;
  }
}
```

添加上述代码后，当你使用 `process.env` 对象时，你将能够通过 IntelliSense 看到指定的值。

当我们部署代码到不同的环境，例如通过 Kubernetes 的 Azure AppServices、Docker 容器或任何其他类型的服务器平台时，我们可以根据需要轻松覆盖任何环境变量，我们的代码将相应地获取新值。还有许多方法可以根据不同的文件名约定（`.env.local`、`.env.development` 等）提供特定的 `.env` 覆盖。这些选项在此不讨论，但可以在 `CreateReactApp` 网站上找到更多信息：[`https://create-react-app.dev/docs/adding-custom-environment-variables`](https://create-react-app.dev/docs/adding-custom-environment-variables)。

**注意**

如果你发现需要在 `.env` 文件中更改环境变量（或添加新的环境变量），你必须停止正在运行的应用程序，并使用 `npm start` 重新启动它。CLI 使用的 WebPack 文件监视器不会检测到对环境变量文件的更改。

## 初始组件

现在我们已经搭建好 React 项目的初始框架，并利用`NSwag`生成了一组与 SpyStore API 交互的模型和工具，接下来我们将着手创建必要的 React 组件，用于渲染 SpyStore 用户界面，并响应用户的导航请求及其他输入。在此过程中，我们将评估 React 的某些特性，展示各种实际场景，并说明 React 如何为开发者提供支持这些场景的手段。

如前文所述，基于 React 框架构建的应用程序由组件构成。我们将使用 TypeScript 编写 React 组件，这些组件将采用 TSX 扩展，从而将丰富的 HTML 直接嵌入 TypeScript 文件中。我们的用户界面将由多个组件“组合”而成：每个独立屏幕由一个组件构成，而屏幕中的各个部分也可能由一个或多个子组件组成。这种用组件组合 UI 的概念并非 React 独有，Angular 等其他框架也采用类似的组合架构。

在开始实现具体组件之前，我们先简要回顾一下实现 SpyStore 界面所需的各个组件：

*   `App`：`App` 组件可视为我们的“外壳”或“母版页”。它是承载其他界面组件的根用户界面，将包含主导航和页脚。
*   `Cart`：`Cart` 组件代表购物车主页面，用于显示用户购物车中的当前商品。
*   `CartRecord`：`CartRecord` 组件代表用户购物车中的单行记录。这是一个子组件，会从 `Cart` 组件中多次渲染。
*   `CategoryLinks`：该组件代表动态渲染的各种产品分类链接。此子组件将在每个页面上可见，并通过 `App` 组件渲染。
*   `ProductDetail`：该组件用于显示单个产品的详细信息。
*   `Products`：`Products` 组件代表产品卡片的主列表，将是 SpyStore 实现的默认页面。它用于显示各种产品列表，例如按分类展示的产品、搜索结果或特色产品。

每个 React 组件都将作为文件存放在`/src/components`文件夹中。如前所述，每个组件都将实现为一个继承自`React.Component`的 TypeScript 类。

> **注意**
> 在本书附带的完整 SpyStore React 实现中，还可以找到许多其他“占位”组件。这些组件仅为完整性而包含，除返回自身名称外不具备任何功能。

搭建完整 SpyStore 组件结构的第一步，是在`/src/components`文件夹中为每个组件创建一个新的 TSX 文件。每个 TypeScript 文件应以组件名称命名，扩展名为 TSX（例如`Products.tsx`）。在每个文件中，我们将编写一个非常基础的 React 组件，返回包含组件名称的基本 HTML。例如，`Products.tsx`文件的初始实现代码如下所示：

```javascript
import * as React from "react";
export class Products extends React.Component {
  render() {
    return <div>Products</div>;
  }
}
```

完成上述列表中每个组件的基础 React 组件设置后，我们将开始为每个组件添加完整实现。不过在此之前，我们需要介绍 React 中的路由概念，并演示 React 的路由基础设施如何影响当前对用户可见的组件。

## 路由

我们之前提到，React 框架仅专注于用户界面，为开发者提供构建健壮且可维护的应用前端的手段。其他框架承担的许多职责，React 都留给了其他工具。“路由”的概念是指让应用的界面与浏览器的 URL 保持同步的能力。React 路由框架利用浏览器的当前 URL 来决定哪些组件应对用户可见，并通过浏览器 URL 处理组件间的数据传递。React 路由框架提供了许多强大的功能，但就 React SpyStore 实现而言，我们将重点关注最常用的特性。

React 路由基础设施作为一个独立的 NPM 包进行维护，与核心 React 包分开。因此，我们需要在`package.json`中添加几行额外的配置。这些包包括：

```json
"@types/react-router": "5.0.3",
"@types/react-router-dom": "4.3.5",
"react-router": "5.0.1",
"react-router-dom": "5.0.1",
```

通过 NPM 添加并安装上述包后，我们就可以访问必要的基础设施，开始设计即将构建的应用中的 SpyStore UI 导航。

你可以将 React 路由框架视为代码中的“switch”语句，它根据当前 URL 的模式匹配来决定显示哪个（或哪些）组件。这通常是用户期望的行为。如果当前 URL 是“/products”，那么用户界面应显示与产品相关的数据。如果最终用户点击链接导航到名为“/productdetail/guitar”的 URL，他们期望进入显示吉他产品详情的页面。由于 React 通常是一个完全客户端的框架，这些界面的显示以及通过点击链接进行的页面导航通常不会触发向服务器请求新页面。相反，路由框架会检测导航变化或新 URL，并根据提供的配置决定哪些 React 组件现在应变为可见。

让我们看看以下代码，这是我们最终用于 SpyStore 实现的简化版本：

```javascript
import * as React from "react";
import { BrowserRouter as Router, Route, Link } from "react-router-dom";
import { Cart } from './cart';
import { Products } from './products';
import { CategoryLinks } from "./categoryLinks";
import { Login } from './login';
import { ProductDetail } from './productDetail';

export class RouteDemo extends React.Component {
  render() {
    return (
      <Router>
        <div>
          <Route path="/" component={CategoryLinks} />
          <Route path="/products" component={Products} />
          <Route path="/productdetail/:id" component={ProductDetail} />
          <Route path="/cart" component={Cart} />
          <Route path="/login" component={Login} />
        </div>
      </Router>
    );
  }
}
```

在前面的代码示例中，假设我们已经创建了上一节中描述的空组件。这些组件在示例代码的顶部附近被导入。我们还从“react-router-dom”包中导入了一些工具组件。

首先，前面代码片段中展示的一小段标记包含一个名为`Router`的组件。该组件必须放置在使用 React 路由基础设施的任何标记中，并且所有单独的`Route`组件都必须位于`Router`组件内部。

代码中下一个需要注意的重点是 TSX 标记中`Route`组件的使用。每个组件都配置了一个“path”选项，该选项作为与当前浏览器位置或 URL 匹配的模式。如果某个特定`Route`组件的模式与当前 URL 匹配，则显示指定的组件。当我们指示显示某个特定组件时，React 框架会调用该组件的“render”方法，并用该组件的内容替换`Route`元素的内容。

在前面的示例中，每个`Route`的路径值都是唯一的，以确保在单个时间点只能看到一个“视图”。最后两个`Route`组件（products 和 product）都具有唯一的路径属性，因为它们包含一个动态的“id”参数，该参数由冒号和参数名称（“:id”）指定。这表明数据将通过 URL 参数传递给这些组件，我们将在后面的章节中演示如何传递和使用这些数据。

另外，值得注意的是，第一个`Route`组件充当我们的“默认”路由，并对空路由执行精确匹配。

对于 SpyStore React 实现，我们将创建一个名为`App`的新组件（`/src/components/app`）作为我们的根组件，本质上就是应用程序的“主页面”。这种设计将允许`App`组件包含我们基本 UI 外壳的标记以及用户将看到的子页面的路由信息。初始的 CLI 设置包含一个直接位于`/src`文件夹中的名为`App`的组件。我们将需要删除此文件以及关联的`App.css`和`App.test.tsx`文件。在我们之前创建的`/src/components`文件夹中，我们需要创建一个名为`app.tsx`的新文件。

我们 SpyStore React 应用程序的根组件的完整实现将在下一节讨论。我们之前回顾的路由基础设施的简化版本将在此组件中完全实现，以及组件之间的一些初始导航。

## App 组件

有了路由基础设施，我们需要实现我们的主要导航和 UI。我们将通过完整实现`App`组件（`/src/components/app.tsx`）来做到这一点。

在此过程中，我们还将介绍几个新的 React 概念，这些概念将出现在大部分（如果不是全部）剩余的组件实现中。

由于渲染完整的 SpyStore React 实现所需的原始 HTML 长度较长，本文中的大部分标记将被简化。我们将转而关注 React 实现的关键元素，以演示 React 的工作原理。要查看完整的实现，我鼓励您查看本章附带的源代码。

`App`组件的第一部分如下所示：

## 代码示例

```typescript
interface AppState {
categories: Category[];
}
export class App extends React.Component {
constructor(props) {
super(props);
this.state = { categories: [] };
}
componentDidMount() {
this.loadCategories();
}
loadCategories()
{
const client = new Client(process.env.REACT_APP_SPYSTORE_API_URL);
client.getAllCategories().then((data) => {
var categories: Category[] = data || [];
this.setState({ categories: categories });
}).catch((err) => {
console.log(err);
this.setState({ categories: [] });
});
}
```

## 组件声明与泛型参数

前面的代码中有一些新概念需要讨论，其核心是使用我们的 API 包装器来加载类别列表。我们将使用这个类别列表来渲染 SpyStore 网站的主要导航。

首先，让我们回顾一下 `App` 组件本身的声明。您会注意到它继承自一个名为 `React.Component` 的类。这个基类将为我们提供许多有用的函数和生命周期钩子，我们将在本章的其余部分讨论这些内容。基类还暴露了两个泛型参数，我们可以（可选地）指定它们。这些泛型参数允许我们对 `props` 和 `state` 值进行强类型化。React 组件从父组件接收属性（我们称之为 `props`）并管理自身状态的能力是 React 强大功能的关键。TypeScript 为 React 带来的强类型系统的一个优势是，我们能够为任何给定组件的 `props`、`state` 或两者都强制执行特定类型。在我们的 `App` 组件的代码中，您会看到一个名为 `AppState` 的小接口。此接口包含一个单一的 `categories` 属性，并表明我们的 `App` 组件的状态将由一个 `Category` 对象集合组成。状态类型是第二个泛型参数，我们在此指定此接口。

## 构造函数与状态初始化

接下来，在 `App` 组件的构造函数中，我们接受一个 `props` 值，并通过调用 `super()` 立即将其传递给基类构造函数。然后，我们将状态值初始化为包含一个空的 `categories` 数组。这是通过直接给 `this.state` 赋值来完成的。在构造函数中给 `state` 赋值是我们唯一一次以这种方式赋值（如下所述）。我们希望在此处初始化默认状态值，以便在异步等待 API 返回数据时 UI 能正确渲染。值得注意的是，`state` 属性由基类 `React.Component` 暴露，并且被强类型化为我们之前指定的泛型类型。

## 生命周期方法

接下来，我们有一个名为 `componentDidMount()` 的方法，它由 React 渲染引擎在组件生命周期的特定点调用。这是我们第一个“生命周期钩子”的例子。React 组件生命周期非常简单，在此过程中，React 框架在创建组件并将其添加到 DOM（一个称为*挂载*的过程）以及当需要它们更新状态并可能更新其 UI（一个称为*更新*的过程）时，会在特定点调用所有 React 组件上的某些方法。

在初始化（或挂载）React 组件时，React 会按以下非常具体的顺序调用这些组件方法：

*   `constructor()`
*   `static getDerivedStateFromProps()`
*   `render()`
*   `componentDidMount()`

当 React 需要更新组件树并让所有（或特定）组件更新自身时，会调用以下组件方法。同样，这些调用的顺序非常具体：

*   `static getDerivedStateFromProps()`
*   `shouldComponentUpdate()`
*   `render()`
*   `getSnapshotBeforeUpdate()`
*   `componentDidUpdate()`

另一个值得指出的生命周期方法，用于 React 需要从 DOM 中移除组件时。该方法名为 `componentWillUnmount()`。

在实现 SpyStore 用户界面的过程中，我们将演示这些生命周期方法的常见用法。

## 状态管理

关于 React 组件的状态，每个组件都有一个 `state` 属性，可以直接从基类访问（即 `this.state`）。每个组件还有一个用于将状态设置为新值的函数，名为 `setState()`。在 React 组件内部使用状态时，一个非常重要的概念是状态应被视为不可变的。这意味着对 `state` 属性的访问应被视为只读。对状态的任何修改都应通过调用 `setState(newState)` 来完成，但在组件的构造函数内部除外（我们在 `App` 组件中已经这样做了）。我们在此不深入讨论不可变性的概念，但值得注意的是，React 依赖其组件的状态仅在调用 `setState()` 期间发生更改。这同样适用于状态的任何属性。对组件整体状态的任何部分所做的任何更改，都不应通过直接修改 `state` 属性本身的数据来实现。相反，应创建状态对象的副本，相应地设置新值，然后将新更新的状态副本传递给 `setState()` 调用。

由于 React 组件只是一个 TypeScript 类，在内存中实例化，并且如果组件可见则会保留在内存中，因此有理由问：为什么我们需要使用这种“状态”基础设施，以及为什么数据不应该仅作为组件类中可用的实例级字段或属性来跟踪？这是可行的，如果数据本身对组件的渲染方式没有影响，有时甚至是首选方案。React 会监视组件托管状态的变化（通过调用 `setState()`），并将这些变化作为触发器，重新执行组件的更新周期，并可能重新渲染 DOM 的任何变化。因此，普遍接受的最佳实践是，将用于渲染 UI 的任何组件数据都作为状态来跟踪。任何不影响组件 UI 的其他工具对象或其他内部数据，可以存储在状态对象之外，但必要时可存储在组件类本身内部。

## API 调用与数据加载

当组件完全挂载并添加到 DOM 后，我们使用之前生成的 API 客户端调用 SpyStore API，以获取类别列表。该调用成功完成后，我们再次调用 `setState()` 方法，用返回的数据更新组件的状态：

```typescript
componentDidMount() {
this.loadCategories();
}
loadCategories()
{
const client = new Client(process.env.REACT_APP_SPYSTORE_API_URL);
client.getAllCategories().then((data) => {
var categories: Category[] = data || [];
this.setState({ categories: categories });
}).catch((err) => {
console.log(err);
this.setState({ categories: [] });
});
}
```

正如我们将在 `App` 组件的 `render()` 方法中看到的，这些类别数据将被传递给子组件进行实际渲染。

上述代码还演示了我们首次使用上一节中使用 NSwag 工具生成的 API 代理。通过以下导入语句，我们可以访问 API 客户端和 `Category` 类：

```typescript
import { Category } from '../services/api.client';
import { Client } from '../services/api.client';
```

`Category` 类表示我们将在 `App` 组件中进行的单个 API 调用的结果。`Client` 类公开了我们想要对 SpyStore API 进行的每个 API 方法，并提供了一个围绕 RxJs Observables 构建的强类型异步接口。现在我们已经导入了这些特定类的定义，调用 API 就变得非常简单。`Client` 类公开了一个名为 `getAllCategories` 的方法，该方法不接受任何参数，我们可以直接调用。此方法（与 `Client` 类公开的所有 API 方法一样）返回一个 RxJs Observable 实例。这个 Observable 在成功时会调用一个名为“then”的方法。失败时，它会调用一个名为“catch”的方法。为了完整性，还有一个名为“finally”的最终方法，可以选择使用（并且总是在成功或失败后调用）。这种简单且异步的范式使得执行 API 调用变得非常容易且可重复。由于我们是根据 API 公开的 Swagger 信息自定义生成的这个 `Client` 对象，因此实际调用本身的所有复杂性都在后台处理了。使用了正确的 URL，正确选择了 HTTP 调用类型（PUT/POST/GET/DELETE），并且所有数据都被序列化到调用的正确位置，然后根据结果反序列化回强类型的 TypeScript 类。

既然我们已经搭建好了 `App` 组件的基本“管道”，并且能够将类别数据读取到组件的状态中，我们将继续介绍 `render()` 方法。

## App 组件的 `render()` 方法

`App` 组件的 `render()` 方法很直接，因为它包含了我们 UI“外壳”的基本标记。这个外壳本身构建于本书前面讨论过的相同 Bootstrap 接口之上。除了标准的 HTML 标记之外，`App` 组件的 `render()` 方法还依赖一些外部组件来渲染一个功能完整的页面。

首先，基于之前关于路由的讨论，`App` 组件负责托管子组件“视图”，用户将在每个单独的页面上与这些视图交互。这可以在 `App` 组件代码的底部附近找到，如下所示：

`App` 组件中包含上述 `Route` 组件列表的区域，将根据当前用户在应用程序中所处的页面，被相应组件的内容替换。如前所述，这是通过当前 URL 确定的，并与 `Route` 组件的“path”属性进行匹配。托管所有 `Route` 组件所需的 `Router` 元素位于 `App` 组件标记的根附近。

### Link 组件

`App` 组件使用的下一个新组件是 `Link` 组件。React 路由不使用传统的 HTML 锚点标签（`<href>`），而是使用一个名为 `Link` 的自定义 React 组件来渲染超链接。该组件渲染一个 HTML 锚点标签，但以 React 路由的原生方式实现。以下代码行演示了 `App` 组件如何使用 `Link` 标签：

```
SPY STORE
```

传递给 `Link` 组件的“to”属性指定了一个路由名称。该组件将使用此信息渲染一个路由感知的锚点标签，当点击时，会更新浏览器中的 URL，路由基础设施将使用正确的组件重新绘制其 `Route` 组件。对于最终用户来说，这将产生从一个页面导航到另一个页面的效果。还要注意 `Link` 组件的“className”属性的使用。这里所需的命名约定在前面已经描述过，该属性最终会渲染出一个简单的“class”属性。使用“className”这个词允许 JSX 和 TSX 文件简化在元素上渲染 CSS 类信息的过程，并且不会与 JavaScript 关键字（如“class”）冲突。

### CategoryLinks 子组件

在 `App` 组件中，最后值得注意的一点是使用了名为 `CategoryLinks` 的子组件来渲染指向各个分类的独立链接。要使用子组件，我们的首要需求是通过 `import` 在 `App.tsx` 文件顶部指定对其的依赖，如下所示：

```
import { CategoryLinks } from "./categoryLinks";
```

一旦通过 `import` 指定了依赖，我们就可以在标记中使用这个组件。你会看到 `App` 组件在其标记中通过以下代码指定了 `CategoryLinks` 子组件的使用：

```
请记住，标签名称的大写字母向 React（或者更具体地说，向 TSX/JSX 解析器）表明该标签是一个组件，而不是一个应原样渲染的原始 HTML 标签。
```

`CategoryLinks` 组件接收一个名为 `categories` 的单一属性。该属性直接在标记中作为参数传递，其实际值被赋值为 `this.state.categories` 的值。你应该能认出，这是使用了我们之前加载并存储在组件 `state` 对象中的分类数据。在分配 `categories` 属性的标记中，另一个需要注意的重要事项是 `{ this.state.categories }` 周围没有引号。只需使用花括号（`{}`），TSX 解析器就会自动将正确的对象（在我们的例子中是一个数组）分配给子组件的属性。在 React 组件中处理标记时，还有其他一些场景需要使用引号。

## CategoryLinks 组件

在我们之前讨论的 `App` 组件中，我们添加了对 `CategoryLinks` 组件的引用，并在标记中声明了它。这样做时，我们还向这个新组件传递了一个名为 `categories` 的单一属性。属性是理解 React 组件时另一个关键概念。`state` 是单个 React 组件管理自身数据（以不可变的方式）的概念，而 `properties` 则是组件将数据向下传递给子组件的能力。React 组件的状态可能会随时间更新，无论是由于从 API 加载数据还是用户交互。组件永远不能更改从其父组件接收到的属性。对从父组件接收到的属性的任何更改都应由父组件触发。简单来说：React 组件的状态可以改变，但它接收到的属性应被视为只读。此外，状态和属性都仅在组件内部可见。它们的值应被视为封装在组件内部。组件之间存在通信方式（例如事件），我们将在后面讨论，但重要的是要注意，仅仅更改组件的状态并不会使这些更改对其他组件可见。

为了举例说明 React 组件如何访问从父组件传递过来的属性，让我们回顾一下 `CategoryLinks` 组件的代码：

```
import * as React from "react";

import { Category } from '../services/api.client';

import { Link } from "react-router-dom";

interface CategoryLinkState {

categories: Category[];

}

interface CategoryLinkProps {

categories: Category[];

}

export class CategoryLinks extends React.Component {

render() {

const categories: Category[] = this.props.categories;

const links = categories.map((category,index) => {

return (

{ category.categoryName }

)

});

return (

Featured

{ links }

)

}

}
```

首先要注意的一点是，我们的泛型类型参数的指定方式与 `App` 组件略有不同。`CategoryLinks` 组件为属性和状态都指定了泛型类型。这些接口实际上是在组件类声明上方的代码中直接声明的。快速浏览一下会发现它们的签名是相同的，并且都包含一个简单的分类集合。尽管它们相同，但我们还是选择为状态和属性创建不同的接口，因为将来它们可能会有所不同。

在这个组件中，下一个值得注意的事项是子组件检索从父组件传递下来的属性是多么容易。这是通过直接访问基类中名为 `props` 的对象来实现的，如下面来自 `render()` 方法的代码行所示：

```
const categories: Category[] = this.props.categories;
```

接下来，让我们回顾一下 `CategoryLinks` 组件 `render()` 方法的其余部分：

```
const links = categories.map((category,index) => {

return (

{ category.categoryName }

)

});

return (

Featured

{ links }

)
```

这段代码的目标是渲染一个无序列表（即 `<ul>`），其中包含每个分类的链接。第一个块声明了一个名为“links”的局部作用域变量，并使用 JavaScript 数组的 `map` 方法遍历集合中的每个分类，以构建一个列表项。请注意，在 `map` 方法中，我们构建了一个局部 URL 变量来跟踪特定项的 URL，然后在该块的 `return` 语句中，我们在生成实际链接时（通过 `'react-router' <Link>` 组件）使用了该 URL。

在生成 `links` 变量时，最需要指出的一点是，`map` 方法遍历所有分类对象并返回一个包含标记的数组。让我们看看 `map` 函数中单行的一些关键元素：

```
return (

{ category.categoryName }

)
```

首先，我们用括号包裹标记本身，TSX 解析器会自动将其识别为标记，并由于我们的 `map` 操作而渲染一个正确类型的数组。其次，React DOM 解析器要求我们的 `<li>` 标签具有 `key` 属性。当我们使用 React 渲染 HTML 时，React 框架会在内存中构建 DOM 的表示（或“虚拟”DOM），并实时将其与浏览器中当前渲染的内容进行比较。如果检测到更改，它会快速更新浏览器中可见的内容。在某些场景下（主要是列表项，例如我们的分类链接），它需要能够唯一标识列表中的各个项，以便知道是否添加了新项或移除了项。为了高效地做到这一点，React 强制开发人员为 DOM 元素数组中的每个项指定一个唯一的键。在这段代码中，我们简单地使用 `Categories` 数组中项的 `id` 作为键。如果 React 基础设施触发了此组件的刷新，并且 `id` 属性相同，那么它可能会确定不需要刷新 UI。

`CategoryLinks` 组件中的最后一行代码只是另一个 `return` 语句，用于将分类链接列表包裹在 HTML `<ul>` 标签中，如下所示：

```
return (

Featured

{ links }

)
```

请注意，前面的代码行包含了从 API 调用生成的链接，还包含一个名为“Featured”的额外链接。这个 `Link` 组件将用户路由回默认路由 (`/`)。

结果是，我们的 SpyStore UI 的头部现在显示了一个格式良好的分类链接列表，如图 12-2 所示。

![../images/416920_2_En_12_Chapter/416920_2_En_12_Fig2_HTML.jpg](img/416920_2_En_12_Fig2_HTML.jpg)

图 12-2 分类链接

## Products 组件

现在，`App` 组件（即用户界面“外壳”）已经实现，我们将继续开发第一个“屏幕”组件。我们将从 `Products` 组件开始，该组件负责以卡片布局显示从 API 获取的产品列表。此界面的示例如图 12-3 所示。

![../images/416920_2_En_12_Chapter/416920_2_En_12_Fig3_HTML.jpg](img/416920_2_En_12_Fig3_HTML.jpg)

图 12-3 产品界面

与我们所有的组件一样，`Products` 组件将在我们解决方案的 `/src/components` 文件夹中的 `products.tsx` 文件中实现。

`Products` 组件将利用生成的 API 代理客户端与远程 API 进行交互，以检索要显示的适当产品列表。`Products` 组件用于检索数据有三种场景。如下所示：

*   获取特色产品列表
*   获取特定类别的产品列表
*   根据用户发起的搜索结果获取过滤后的产品列表

这些场景中的每一个都由 `Products` 组件的三个方法之一覆盖。每个方法都通过我们之前生成的 `API client` 调用所需的相应 API 方法。在成功调用 API 后，每个方法都会更新 `Product` 组件的状态，使其包含适当的产品列表和标题值。我们将在屏幕顶部相应地显示此标题：

```
loadFeaturedProducts() {
    const client = new Client(process.env.REACT_APP_SPYSTORE_API_URL);
    client.getFeaturedProducts().then((data) => {
        this.setState({ categoryId: null, header: 'Featured Products', products: data });
    }).catch(err => {
        this.setState( {categoryId: this.state.categoryId, header: '[Error Loading Products]', products: []});
        console.log(err);
    });
}

loadCategoryProducts(categoryId: number) {
    const client = new Client(process.env.REACT_APP_SPYSTORE_API_URL);
    client.getCategoryProducts(categoryId).then((data) => {
        const categoryName = data.length > 0 ? data[0].categoryName : 'Category';
        this.setState({ header: categoryName, products: data, categoryId: categoryId });
    }).catch(err => {
        this.setState( {categoryId: this.state.categoryId, header: '[Error Loading Products]', products: []});
        console.log(err);
    });
}

searchProducts(searchText: string) {
    const client = new Client(process.env.REACT_APP_SPYSTORE_API_URL);
    client.searchProducts(searchText).then((data) => {
        this.setState({ header: 'Search Results', products: data, categoryId: null });
    }).catch(err => {
        this.setState( {categoryId: this.state.categoryId, header: '[Error Loading Products]', products: []});
        console.log(err);
    });
}
```

为了支持正确调用这些加载数据的方法，我们将再次利用 React 的一些内置组件生命周期方法。这些生命周期方法的用法如下所示：

```
constructor(props) {
    super(props);
    this.state =  { header: “, products: [], categoryId: null };
}

componentDidMount() {
    this.refreshProducts();
}

componentDidUpdate(prevProps, prevState) {
    if (this.props.match && +this.props.match.params.id !== +prevProps.match.params.id) {
        this.refreshProducts();
    }
}

refreshProducts() {
    if (!this.props.match || !this.props.match.params.id) {
        this.loadFeaturedProducts();
    } else if (+this.props.match.params.id !== this.state.categoryId) {
        this.loadCategoryProducts(+this.props.match.params.id);
    }
}
```

和之前一样，`constructor` 中的代码只是初始化了我们的组件状态。接下来的两个生命周期方法（`componentDidMount()` 和 `componentDidUpdate()`）中的代码调用了 `refreshProducts()`。虽然我们之前见过 `componentDidMount()`，但 `componentDidUpdate()` 方法是新的。当从父组件传递下来的组件属性发生变化时，会调用此方法。它不会在组件使用初始属性首次挂载时被调用。相反，它仅在现有属性发生更改时执行。因此，我们需要从前面两个方法中调用 `refreshProducts()`。请注意，`componentDidUpdate()` 接受两个参数：`prevProps` 和 `prevState`。这些信息使我们能够选择性地执行更新，仅当 `id` 参数发生更改时才进行更新。

`refreshProducts()` 方法应该是不言自明的。如果我们在路由参数（来自 URL）中找不到 ID，则调用 `loadFeaturedProducts()` 方法来获取默认的产品列表。如果找到了 ID，则加载该类别特定的产品。

到目前为止，我们忽略了这个屏幕的一个方面，即它能够通过 React 的路由基础设施从 URL 中检索其产品 ID 值。以下代码片段来自之前讨论过的 App 组件，因为它与我们的 Spystore 应用的路由有关：

请注意，在前面的路由设置中，有两个路由都导航到 Products 组件。第一个路由是默认路由 (`/`)。此路径没有参数。第二个是 `/products` 路由。此路径接受一个名为“id”的参数，由完整路由路径“/products/:id”指定。由于这两个路由组件，我们遇到了一种情况，即 `id` 可能会也可能不会传递给 `Products` 组件。

在 `Products` 组件内部，我们需要能够接受这个可选属性，并利用它来正确显示我们的用户界面。我们通过指定希望路由参数通过 `Products` 组件类声明传递给我们来实现这一点，如下面的代码所示：

```
export class Products extends React.Component<RouteComponentProps<{ id: string }>, ProductsState> {
```

在第一个泛型参数中，我们指定了一个类型 `RouteComponentProps`，它接受另一个类型作为嵌套的泛型参数。第二个类型声明指示了我们期望通过路由基础设施传递给我们的值。在前面的场景中，它是一个包含名为“id”的字符串的简单对象。此值必须与我们在 `App` 组件的原始路由定义中设置的值完全匹配。

一旦我们指定了期望从路由接收的参数类型，我们就可以通过“props”属性在 `Products` 组件中访问这些数据，如下所示：

```
this.props.match.params.id
```

# Products 组件的 `render()` 方法

`Products` 组件的最后一个关键部分是 `render()` 方法，它负责实际向用户显示我们的产品列表。`Products render()` 方法的完整实现如下所示：

```javascript
render() {
    const featuredLink = this.state.header === 'Featured Products' ?  :
        View Featured Products;

    const products = this.state.products.map((product) => {
        const imageUrl = '/images/' + product.details.productImage;
        const isCurrentCategory = this.state.categoryId === product.categoryId;
        return (
            <div className="product-card">
                <img src={imageUrl} alt={product.details.modelName} />
                <h3>{ product.details.modelName }</h3>
                <p>Model Number: { product.details.modelNumber }</p>
                <p className="price">${ product.currentPrice.toFixed(2) }</p>
                { (isCurrentCategory) ? (
                    <span className="category">{ product.categoryName }</span>
                ) : (
                    <a href={`/category/${product.categoryId}`} className="category">{ product.categoryName }</a>
                ) }
                <button onClick={() => this.addToCart(product)}>Add to Cart</button>
            </div>
        );
    });

    return (
        <div className="products">
            <div className="featured-link">{ featuredLink }</div>
            <h2>{ this.state.header }</h2>
            <div className="product-list">{ products }</div>
        </div>
    );
}
```

`render()` 方法的第一部分会获取产品列表，并将结果映射回显示卡片集合所需的标记。这与之前在 `CategoryLinks` 组件中使用 `map` 函数的方式非常相似，但每个元素的标记更为复杂。

关于 React 如何处理生成此列表，有几个值得指出的有趣之处。首先，每个产品都关联了一张图片，我们在此循环中为产品图片生成了正确的 URL。当我们需要渲染图片时，可以通过一个简单的图片标签来完成，如下所示：

```jsx
<img src={imageUrl} alt={product.details.modelName} />
```

注意，包裹 `imageUrl` 变量名的花括号周围没有引号。

接下来，由于每个产品的价格以美元存储，我们使用以下代码来渲染显示内容。有许多 JavaScript 库可以针对不同文化进行正确的货币显示。以下代码仅使用内置的 JavaScript 功能来显示固定的小数位数。我们甚至直接在货币值之前硬编码了 `$` 字符：

```jsx
<p className="price">${ product.CurrentPrice.toFixed(2) }</p>
```

由于我们在此屏幕上显示的是任意产品项目列表，因此有可能在每个产品卡片上显示一个类别链接。如果当前项目并非全部来自同一类别（我们将其存储在 `Product` 类中），那么这样做是合理的。但是，如果正在显示的产品来自当前类别以外的其他产品类别，那么允许用户快速重新筛选结果以显示该类别中的产品将会非常方便。

在我们的 `map` 循环内部，我们声明了一个布尔变量，用于指示当前产品是否属于当前类别：

```javascript
var isCurrentCategory = this.state.categoryID == product.categoryID;
```

然后，在我们的标记中，我们使用这个布尔值来有条件地决定是渲染一个链接，还是仅渲染一个带有类别名称的标签：

```jsx
{ (isCurrentCategory) ? (
    <span className="category">{ product.categoryName }</span>
) : (
    <a href={`/category/${product.categoryId}`} className="category">{ product.categoryName }</a>
) }
```

这段 React 标记乍看之下有些不同寻常，但它很好地展示了如何评估一个 JavaScript 表达式（`isCurrentCategory`）来决定应该渲染两个标记块中的哪一个。请注意每个块周围的圆括号，它们用于向 TSX 解析器指定一个块的起始和结束位置。

`Products` 组件的最后一段代码是主要的 `return` 语句，它显示了界面的核心部分。代码如下：

```jsx
return (
    <div className="products">
        <div className="featured-link">{ featuredLink }</div>
        <h2>{ this.state.header }</h2>
        <div className="product-list">{ products }</div>
    </div>
);
```

正是在这里，我们渲染了页面顶部的横幅，显示了标题，然后插入了我们之前生成的产品卡片列表。

## ProductDetail 组件

本章我们将讨论的下一个 React 组件是 `ProductDetail` 组件。此组件如图 12-4 所示，用于显示单个产品的信息。通常通过 `Products` 组件页面上的链接访问。在审查此组件的关键代码时，我们将演示 React 如何处理诸如点击按钮之类的事件，以及它如何访问用户通过表单字段（即产品数量）提供的数据。

![../images/416920_2_En_12_Chapter/416920_2_En_12_Fig4_HTML.jpg](img/416920_2_En_12_Fig4_HTML.jpg)

图 12-4 ProductDetail 界面

关于 `ProductDetail` 组件，首先要注意的是其状态将由三部分组成：正在显示的产品模型、跟踪用户想要购买此产品数量的数量值，以及一个用户引用。

注意
出于本书及我们提供的示例应用程序的目的，我们不会关注健壮的安全实现。此选择是为了使文本简洁，并非因为安全性在我们正在开发的诸如 SpyStore 演示这样的电子商务系统中不会发挥关键作用。

我们在本书前面演示的 SpyStore API 确实支持用户的概念，并且我们为此组件和购物车组件所需的 API 端点将要求我们提供此数据。为了简化示例，我们在 `.env` 文件中硬编码了当前用户 ID 的值。

注意
将默认用户 ID 外部化到 `.env` 文件中的原因是由于 Windows 上的 SQL Server 与 Linux 或 Mac 上的 SQL Server 处理自动编号列的方式存在差异。在某些环境中，默认 ID 从 0 开始，而在其他环境中则从 1 开始。为了在本书包含的示例中解决此问题，我们已将此默认值外部化。

`ProductDetail` 组件的初始设置如下：

```typescript
interface ProductDetailState {
    product: Product | null;
    quantity: number;
    user: { id: number};
}

export class ProductDetail extends React.Component<{}, ProductDetailState> {
    constructor(props, context) {
        super(props, context);
        this.addToCart = this.addToCart.bind(this);
        let product = new Product();
        product.details = new ProductDetails();
        this.state = { product: product, quantity: 1, user: { id: +process.env.REACT_APP_SPYSTORE_USERID }};
    }

    componentDidMount() {
        const client = new Client(process.env.REACT_APP_SPYSTORE_API_URL);
        if (!this.props.match.params) {
            throw new Error('Invalid data');
        }
        client.getProduct(+this.props.match.params.id).then((data) => {
            const product: Product = data;
            this.setState({ quantity: 1, product: product, user: this.state.user});
        });
    }
}
```

与我们之前查看的组件非常相似，`ProductDetail` 组件为其属性（通过路由传递）和其状态（声明为单独的 TypeScript 接口）指定了数据类型。在构造函数内部，它还将自己的状态初始化为适当的默认值。构造函数还包含一行代码，将一个名为“`addToCart`”的函数绑定到“`this`”的值。我们将在后面审查如何将事件连接到各种 HTML 元素时讨论这一行。

`ProductDetail` 组件的 `render()` 方法包含一行代码，该代码返回所有必要的 HTML 标记，以适当的格式显示我们的产品详情。在此标记中，有几个值得指出的新 React 概念：通过 HTML 输入标签接受用户输入的能力，以及响应用户事件（如点击 DOM 元素）的能力。

首先，关于允许用户在将商品添加到购物车之前输入数量，让我们审查以下输入元素：

```jsx
<input
    type="number"
    min="1"
    value={this.state.quantity}
    onChange={(e) => this.setState({ quantity: +e.target.value })}
/>
```

# React 事件处理与状态更新

## 事件绑定与状态更新

此元素将其 `value` 属性绑定到我们在组件状态中添加的数量值。该行演示的另一个新概念是能够在用户更改此输入字段中的值时触发事件。

首先，React 中 DOM 事件的名称始终采用驼峰式大小写。在此场景中，事件被称为 `onChange`。其次，在 React 中，我们不是像在 HTML 中那样传入一个包含事件名称的字符串，而是使用 TSX 语法将事件绑定到 TypeScript 类中适当的函数（或内联声明）。在我们的示例中，我们使用箭头语法来指定事件触发时要执行的表达式。我们传递给方法的参数 `(e)` 代表 `SyntheticEvent` 类，React 使用它来提供有关事件及其目标的信息。此可选参数由 W3C 指定为标准，您将使用它来获取诸如输入控件更改后的当前值之类的内容。让我们看看 `quantityUpdated()` 方法的代码：

```javascript
quantityUpdated(event) {
  this.setState({quantity: event.target.value > 0 ? event.target.value : 0 , product: this.state.product, user: this.state.user});
  event.preventDefault();
}
```

该方法接受一个单一的事件参数，并简单地更新当前组件的状态。在更新组件状态时，它会保持 `product` 和 `user` 属性不变（将其设置为当前值），但更新 `quantity` 值以反映用户在数量输入字段中输入的内容。该值通过使用事件参数的 `target` 属性来获取。此值被设置为最终触发该事件的 HTML 元素。通过使用该元素的 `value` 属性，我们可以根据需要检索（或更新）输入字段的值。

## 事件处理中的 `this` 绑定问题

处理 React 事件时一个常见的“陷阱”是事件处理程序内部 `this` 变量的绑定问题。在前面的示例中，我们将 `onChange` 事件绑定到了一个箭头函数 `"(e) => this.quantityUpdated(e)"` 上。这种语法是必要的，以便我们能够在事件处理程序内部访问当前对象实例（`this`）。我们使用 `this` 引用来调用 `setState()` 并在事件处理程序中执行所需的操作。

为了了解绑定事件的另一种语法，让我们看看 React 如何允许我们处理“添加到购物车”按钮的 `click` 事件：

```jsx
<button onClick={this.addToCart}>添加到购物车</button>
```

在标记中，我们直接将 `onClick` 事件绑定到一个方法上，而没有使用箭头语法。我们用来处理此点击事件的 `addToCart` 方法如下：

```javascript
addToCart() {
  const client = new Client(process.env.REACT_APP_SPYSTORE_API_URL);
  if (this.state.user && this.state.quantity>0) {
    var cartRecord = new ShoppingCartRecord();
    cartRecord.customerId = this.state.user.id;
    cartRecord.productId = this.state.product.id;
    cartRecord.lineItemTotal = this.state.quantity;
    cartRecord.quantity = this.state.quantity;
    cartRecord.id = 0;
    client.addCartRecord(this.state.user.id, cartRecord).then((data) => {
      this.props.history.push("/cart");
    }).catch((err) => {
      alert('将商品添加到当前购物车时发生错误');
      console.log(err);
    })
  }
}
```

首先，我们注意到这个方法不接受任何参数。接受 `event` 参数是可选的，并非总是必要。对于 `addToCart()` 函数，我们不需要了解关于事件的任何具体信息，因此我们简单地不使用这个参数。其次，在此方法中，我们使用 `生成的` `API 客户端` 来调用相应的端点，并设置关于产品、用户以及我们想要添加的产品数量的信息。这部分应该是不言自明的。为了从组件的状态中获取必要的值，我们需要通过 `this` 关键字引用当前组件。不幸的是，由于前面描述的“陷阱”（即需要执行一些额外工作才能在 React 事件处理程序中使用 `this`），这将无法正常工作。为了解决这个问题，我们必须将 `addToCart()` 方法“绑定”到 `this`，通常需要在组件的构造函数中添加一行额外的代码。这可以在 `ProductDetail` 组件的构造函数中看到：

```javascript
this.addToCart = this.addToCart.bind(this);
```

一旦添加了这行代码，我们的 `addToCart()` 方法就能按预期工作了。因此，要处理 React 中的事件，要么必须通过使用箭头语法来绑定它们（在这种情况下，在处理程序中使用 `this` 将按预期工作），要么我们必须采取额外的步骤，在构造函数中将事件处理方法绑定到 `this`（这个额外步骤随后简化了我们绑定方法的语法）。

## React 事件系统概述

关于在 React 中使用事件，另一个值得指出的细微差别是它们不返回任何值。其他平台的事件有时会返回一个布尔值，指示浏览器是否应继续将此事件冒泡到可能正在监听的更高级别元素。React 使用前面提到的 `SyntheticEvent` 参数来实现此目标。要阻止事件在 DOM 树中进一步传播，我们只需在事件中使用以下代码行：

```javascript
event.preventDefault();
```

React 事件系统抽象了大部分（但不是全部）DOM 事件，并提供了一种更高级别的方式在 React 代码中对它们做出响应。使用 `SyntheticEvent` 系统允许 React 隐藏特定于平台的事件实现，并提供一致的语法和属性集来访问它们。有关 React 支持的事件的完整列表（以及可以在其处理程序中为每个事件获取的属性），请参阅以下链接：[`https://facebook.github.io/react/docs/events.html#supported-events`](https://facebook.github.io/react/docs/events.html%2523supported-events)。我们的示例仅演示了两种最常见的 React 事件：`onChange` 和 `onClick`。

在 `ProductDetail` 页面上，最后一行值得一提的代码位于 `addToCart()` 方法中。在调用 API 将商品添加到当前用户的购物车并返回成功值后，我们需要将用户导航到 `CartComponent` UI（我们将在下一节讨论）。为此，我们使用以下代码行：

```javascript
this.props.history.push('/cart');
```

上述代码使用了一个从本地 `props` 实例暴露出来的 `history` 对象。使用此对象，我们可以将一个新的 URL 推送到当前浏览器的堆栈中，并触发 React 路由基础设施的更新（从而更新 UI）。我们也可以通过构建一个包含任何必需参数的更健壮的 URL，将数据传递给下一个组件。在当前场景中，我们不需要向 `Cart` 组件传递任何信息，简单的导航推送就足够了。

## 购物车组件

我们将在 `SpyStore.React 解决方案` 中审查的最后一个主要 React 组件是用于向用户显示购物车信息的组件。该组件中使用的大多数 React 概念之前已经演示过，尽管有一些新概念值得回顾。

在我们深入探讨 `Cart` 组件（及其子组件 `CartRecord` 组件）的实现之前，让我们先看看我们将要实现的最终 UI。这可以在图 12-5 中看到。

![../images/416920_2_En_12_Chapter/416920_2_En_12_Fig5_HTML.jpg](img/416920_2_En_12_Fig5_HTML.jpg)

图 12-5 购物车界面

`Cart` 组件将利用 `生成的 API 客户端` 来读取用户购物车中的所有当前记录，并相应地显示它们。将允许用户从购物车中移除商品或更新之前添加商品的数量。`Cart` 组件本身将渲染表格的顶层，并负责所有数据访问。用户购物车中的每一行都将通过一个名为 `CartRecord` 的子组件进行渲染。`CartRecord` 组件将处理用户关于更改商品数量和从购物车中移除商品的输入。这些事件将从单个 `CartRecord` 组件传递回父级 `Cart` 组件，在那里将向 API 进行适当的数据访问调用，并使用更新后的数据刷新屏幕。

### Cart 组件的设置方法

首先，让我们看一下 `Cart` 组件的一些设置代码：

```typescript
interface CartState {
  total: number;
  items: CartRecordWithProductInfo[];
  user: { id: number};
}

export class Cart extends React.Component {
  constructor(props) {
    super(props);
    this.state = {total: 0, items: [], user: { id: +process.env.REACT_APP_SPYSTORE_USERID }};
  }

  componentDidMount() {
    this.loadCart();
  }

  loadCart() {
    const client = new Client(process.env.REACT_APP_SPYSTORE_API_URL);
    if (this.state.user) {
      client.getShoppingCart(this.state.user.id).then((data) => {
        if (data.cartRecords) {
          this.setState({total: this.calculateTotal(data.cartRecords), items: data.cartRecords, user: this.state.user});
        }
      }).catch(err => {
        this.setState({total: 0, items: [], user: this.state.user});
        console.log(err);
        alert('加载购物车时出错');
      });
    }
  }

  calculateTotal(items: ShoppingCartRecord[] | undefined): number {
    let total = 0;
    if (items && items.length > 0) {
      items.forEach((row: ShoppingCartRecord) => {
        total += row.lineItemTotal ? row.lineItemTotal : 0;
      });
    }
    return total;
  }
}
```

`Cart` 组件的设置方法规定了我们将拥有一个基本的组件状态：购物车中的商品、当前用户以及计算出的商品总价。`loadUser()` 方法同样会简单地加载当前用户的购物车（由于我们未实现健壮的安全基础设施，因此使用本地配置的用户 ID）。`loadCart()` 方法将使用 `API Client service` 来加载当前用户的购物车记录。如果成功返回，我们会将这些记录分配给组件状态，并使用 `calculateTotal()` 函数计算所有购物车记录的总和。

### Cart 组件的 render() 方法

现在，让我们来看一下 `Cart` 组件的 `render()` 方法。`render()` 方法的第一部分将当前购物车商品映射为一组最终用于显示它们的表格行。每一行最终由一个名为 `CartRecord` 的子组件管理。`render()` 方法的第一部分代码如下所示：

```typescript
let cartRows: any[] = [];
const records: ShoppingCartRecord[] = this.state.items;
if (records && records.length > 0) {
  cartRows = records.map((record: ShoppingCartRecord) => {
    var rowKey = record.productId + "." + record.quantity;
    return <CartRecord key={rowKey} item={record}
      onRowDeleted={ () => this.rowDeleted(record) }
      updateQuantity={ (record) => this.updateQuantity(record) }/>;
  });
}
```

在将购物车记录映射到相应标记的函数中，我们首先构建自己的值用作行键。该值是一个由产品 ID 及其数量组成的字符串。通过使用这两个值的混合体，我们可以绕过 React 在键未更改时尝试复用集合中组件的机制。这种优化通常是有益的，但在我们的场景中，当重新加载数据且数量发生变化时，我们希望 React 移除旧行并添加新行。有多种方法可以实现这一点，但生成唯一的行键足以满足我们的需求。接下来，我们生成多个 `CartRecord` 组件，并分配一个键、该行所代表的产品（“item”），然后为 `CartRecord` 将触发的几个自定义事件分配处理程序：`onRowDeleted` 和 `updateQuantity`。这些事件并非 React 原生事件，而是我们将在 `CartRecord` 中定义，并在用户点击单个产品行上的“更新”或“删除”链接时触发的事件。

如前所述，我们希望将所有 API 访问集中到 `Cart` 组件中。`CartRecord` 组件将仅用于显示和基本数据管理。其实现将响应用户在其所在行上的输入，并在需要调用 API 时触发相应事件。

方法的赋值将它们作为属性关联到 `CartRecord` 组件中。在 `CartRecord` 组件内部，我们可以通过如下代码调用这些已分配的函数（摘自 `CartRecord`）：

```typescript
updateQuantity() {
  if (this.props.updateQuantity) {
    this.props.updateQuantity(this.state.item);
  }
}

removeRow() {
  if (this.props.onRowDeleted) {
    this.props.onRowDeleted(this.state.item);
  }
}
```

如您所见，`CartRecord` 代码可以通过将这些函数作为普通属性（尽管是函数而非数据）访问来执行它们。为了安全并遵循防御性编程模式，我们首先检查父组件是否已为属性分配了函数，如果是，则执行该函数并将适当的数据作为参数传递。虽然这看起来很简单，但它是 React 中子组件与父组件之间通信的强大手段。这本质上为子组件提供了在关键用户操作发生或关键数据变化时触发事件以通知父组件的能力。在此场景中，每个子组件（`CartRecord`）处理其自身“更新”或“删除”链接上的 DOM 点击事件。每个行并非实现完全处理这些操作所需的代码，而是简单地调用适当的事件（`updateQuantity` 或 `removeRow`），并将其当前产品数据向上传递给 `Cart` 组件。

`Cart` 组件的 `render()` 方法中引入的另一个新概念是将元素的样式绑定到任意对象的能力。购物车表格标题的标记如下所示：

```html
<tr>
  <th>Product</th>
  <th>Price</th>
  <th>Quantity</th>
  <th>Available</th>
  <th>Total</th>
</tr>
```

在此标记中，第一列标题（`Product`）具有一个样式属性，该属性绑定到一个名为 `columnStyle` 的对象。在 `Cart` 组件的实现中，您会找到一个名为 `columnStyle` 的基本 JavaScript 对象的实现。在此对象中，我们可以定义任意数量的属性和值。这些属性和值将作为样式分配给 `Product` 标题元素。该对象的属性或值可以根据需要计算得出，React 将实时更新组件的 UI 以反映这些变化。在我们的应用程序中，`columnStyle` 的实现如下所示：

```javascript
columnStyle = {
    width: '70%'
};
```

`Cart` 组件的最后两个关键方法是用于处理每个 `CartRecord` 组件触发的关键操作的方法。这些方法如下所示：

```typescript
rowDeleted(row: ShoppingCartRecord) {
    const client = new Client(process.env.REACT_APP_SPYSTORE_API_URL);
    if (row && row.id !== undefined && row.id !== null) {
        client.deleteCartRecord(row.id, row).then((data) => {
            this.loadCart();
        }).catch((err) => {
            alert('从购物车删除行时出错');
            console.log(err);
        });
    }
}

updateQuantity(row: ShoppingCartRecord) {
    const client = new Client(process.env.REACT_APP_SPYSTORE_API_URL);
    if (row && row.id !== undefined && row.id !== null) {
        client.updateCartRecord(row.id, row).then((data) => {
            this.loadCart();
        }).catch((err) => {
            alert('更新商品数量时出错');
            console.log(err);
        });
    }
}
```

这两种方法非常相似，都只是验证输入，然后利用 API Client 进行适当的调用以执行必要的服务器端操作。API 调用成功后，每个方法都会触发对 `loadCart()` 的新调用。再次调用 `loadCart()` 会触发另一个 API 调用，以从 API 获取完整的购物车。此过程会刷新整个 `Cart` 组件，并构建一个新的 `CartRecord` 组件集合。此过程完成后，React 会将其虚拟 DOM 与当前在浏览器中呈现给用户的内容进行比较。任何更新都将立即重绘。整个过程非常高效。

## CartRecord 组件

我们将要查看的 SpyStore React 中的最后一个组件是 `CartRecord` 组件。如前所述，这个小组件主要负责渲染用户购物车的单行。该组件代表一行，如图 12-5 所示。

由于此组件非常小，我们将直接查看其完整代码：

```typescript
import * as React from "react";
import { Link } from "react-router-dom";
import {CartRecordWithProductInfo} from "../services/api.client";

interface CartRecordState {
    quantity: number;
    item: CartRecordWithProductInfo | null;
}

interface CartRecordProps {
    item: CartRecordWithProductInfo;
    updateQuantity: (item: CartRecordWithProductInfo) => void;
    onRowDeleted: (item: CartRecordWithProductInfo) => void;
}

export class CartRecord extends React.Component {
    constructor(props) {
        super(props);
        this.state = {quantity: -1, item: null };
    }

    componentDidMount() {
        this.setState({quantity: this.props.item.quantity, item: this.props.item});
    }

    quantityUpdated(event) {
        var quantity: number = Number(event.target.value);
        if (quantity > this.state.item.unitsInStock) {
            quantity = this.state.item.unitsInStock;
        }
        else if (quantity < 1) {
            quantity = 1;
        }
        this.setState({quantity: quantity});
    }

    updateQuantity() {
        this.props.item.quantity = this.state.quantity;
        this.props.updateQuantity(this.props.item);
    }

    removeRow() {
        this.props.onRowDeleted(this.props.item);
    }

    render() {
        return (
            <tr>
                <td>{ this.props.item.modelName }</td>
                <td>{ this.props.item.description }</td>
                <td>${ this.props.item.currentPrice.toFixed(2) }</td>
                <td>
                    <input type="number" value={this.state.quantity}
                        onChange={(e) => this.quantityUpdated(e)}/>
                </td>
                <td>
                    <button onClick={() => this.updateQuantity() }>更新</button>
                    <button onClick={() => this.removeRow() }>移除</button>
                </td>
                <td>{ this.props.item.unitsInStock }</td>
                <td>${ this.props.item.lineItemTotal.toFixed(2) }</td>
            </tr>
        );
    }
}
```

该组件本身的状态表示非常简单：它表示的商品（`Product`）以及用户购物车中该商品的当前数量。通过 `render()` 方法渲染的用户界面会显示该记录，并允许用户输入新的数量。数量输入框的 `onChange` 事件会调用一个名为 `quantityUpdated()` 的方法。在此方法中，我们执行一些基本的验证，以确保该值不低于 1 且不超过当前商品的可用数量。

该组件还为其属性提供了强类型表示。这使得父组件（`Cart`）能够向下传递要显示的商品引用（类型为 `CartRecordWithProductInfo`）。

最后，当用户点击“更新”或“移除”按钮时，我们会按照之前所述，向 `Cart` 组件触发相应的事件。

总的来说，`CartRecord` 组件的实现非常轻量，并且正如我们之前所说，我们有意将其设计为仅提供单行的视觉表示。所有与单行相关的复杂逻辑和功能（除了简单的验证之外）都由更高级别的 `Cart` 组件处理。

## 样式

到目前为止，我们在 SpyStore React 实现中忽略的一个关键部分是通过 CSS（在我们的案例中是 SASS）使用样式。此示例应用程序的 React 实现采用了与本书之前实现的 MVC 和 Angular 实现非常相似的美学风格。我们通过 `package.json` 文件包含了 Bootstrap 和其他几个必要的 NPM 包。这些包如下：

```json
"bootstrap": "4.3.1",
"font-awesome": "4.7.0",
"bootstrap-sass": "3.4.1",
"node-sass": "4.12.0"
```

在完成的项目中，我们决定使用 SASS（SCSS）文件，以与之前的示例实现保持一致。CLI 提供的 WebPack 设置将根据我们之前包含的“node-sass”包的可用性，自动转换任何 SASS 文件。所有与 SpyStore React 项目相关的自定义样式都包含在 `/src/styles` 文件夹中。

由于 React 高度依赖于使用模块系统来指定依赖关系，因此导入样式以供整个应用程序或单个组件使用时也采用了相同的方式。在 `App` 组件的导入部分，我们包含了以下行：

```javascript
import '../styles/spystore-bootstrap.scss';
```

这一行代码位于最顶层的组件（`App`）之一，它告诉 React 应用程序（以及负责打包它的 WebPack 设置）导入此 SASS 文档及其引用的任何其他样式文件。在 `spystore-bootstrap.scss` 文件中，我们找到了以下几行代码：

```scss
@import "~bootstrap/scss/functions";
@import "spystore/variables";
@import "~bootstrap/scss/bootstrap";
$fa-font-path: "font-awesome/fonts";
@import "spystore/site.scss";
```

## 样式文件的导入与作用域

此文件主要负责引入外部文件，例如 `bootstrap`、`font awesome` 以及另一个特定于站点的样式集（`site.scss`）。请注意，在几个导入中使用了波浪号（`~`）。这个波浪号是一个快捷方式，它让打包系统知道这些文件可以在 `node_modules` 文件夹中找到。`CreateReactApp` CLI 和 `react-scripts` 基础设施将导入限制为仅限 `/src` 文件夹内的文件。由于“node_modules”文件夹位于该文件夹之外，我们需要使用这种波浪号语法来获得所需的结果，同时不违反此限制。

虽然关于样式的完整讨论超出了本章的范围，但通常认为最佳实践是将样式范围限定在它们所关注的组件附近。您经常会发现项目文件结构中，一个组件文件（例如 `Product.ts`）和相应的样式文件（`Product.css`）彼此相邻。该组件将包含一个导入语句来引入其自身的样式。React 基础设施会将导入文件中的所有样式本地限定到特定组件。

## React应用的部署

我们将讨论的在 React 中实现 SpyStore UI 的最后一个主题，是将 React 应用程序部署到远程环境（例如预发布或生产环境）所需的步骤。

由于我们最初是通过 `CreateReactApp` CLI 创建 React 项目的，因此我们可以利用此平台的一些内置功能来打包和准备我们的代码以供部署。我们通过从项目根目录运行以下命令来实现这一点：

```
npm run build
```

上面的行执行了作为“react-scripts”包一部分提供的以下命令：

```
react-scripts build
```

在幕后，此构建步骤会指示 WebPack 将所有代码进行转译，并将部署所需的所有资源打包到一个名为 `/build` 的新文件夹中。如果在此过程中出现任何错误，这些错误将反映在控制台输出中。如果此过程成功，你应该能够在 `/build` 目录中看到最终输出。如果你打开这个新目录中的 `index.html` 文件，你会立刻注意到该文件已经过优化和压缩。如果你进一步深入查看该文件的内容，你会发现它包含少量用于导入运行 React 应用所需全部代码的 `<script>` 标签。这些标签并不包含在作为该文件初始模板的 `/public/index.html` 中。在我们之前触发的构建过程中，CLI（通过 WebPack）获取了 `/public/index.html` 文件，将所有必要的 `<script>` 标签注入其中，并在将输出复制到 `/build` 文件夹之前对结果进行了压缩。

你还会注意到 `/build` 文件夹现在包含多个其他文件夹：`/images` 和 `/static`。在 `/src` 文件夹的代码或样式中引用的所有图片都会被复制到 `images` 文件夹中。所有样式和 JavaScript 代码则被复制到 `/static` 文件夹下的不同位置。如果你展开 `/build/static/js` 文件夹，你会看到三个（看似）随机命名的 JavaScript 文件。

这些文件是对我们在 `/src` 文件夹下的各个组件中编写或导入的所有代码进行转译、打包和压缩后的最终输出。这些文件包含了 WebPack 识别为依赖项的任何 NPM 包中所有必需代码的压缩和打包版本。这包括所有核心 React 库以及我们在 `package.json` 中指定的任何 NPM 包（包括任何被引用包的所有依赖项）。生成的文件名看似随机，是因为其名称中包含了一个生成的哈希码。编辑 `/src` 文件夹中的任何代码，并使用命令行重新生成一组构建资源，都会导致这些文件名具有唯一名称（由于哈希值）。这有助于缓解现代浏览器的缓存问题。如果某个包中的任何代码（或依赖项）没有变化，那么生成的文件将包含相同的内容，并且该文件的哈希值也将相同。

得益于 `CreateReactApp` CLI 提供的设置，`/build` 文件夹中生成的文件经过了高度优化且非常高效。这一切都基于 CLI 在使用 WebPack 时遵循的一系列行业最佳实践。如果你想管理自己的 WebPack 设置，而不依赖默认配置，可以使用以下命令从项目中“弹出”默认配置，并让其为 WebPack 生成所有必要的配置文件，以便你进行调整：

```
npm run eject
```

“eject”命令只能运行一次，一旦完成，你就无法再回到默认的 WebPack 设置。从那时起，所有设置都必须在生成的文件中手动管理。我的团队很少使用这个命令，我们通常坚持使用工具的默认设置。

一旦我们将所有部署文件生成到 `/build` 文件夹中，就可以将它们部署到任何合适的 Web 服务器上，供最终用户使用。请注意，我们还需要在部署代码的任何远程服务器上提供必要的环境变量。

在现代场景中，使用 Docker 和 Kubernetes 等技术在容器化环境中部署 React 应用非常常见。为了演示这有多简单，你可以在项目根目录下添加一个名为“dockerfile”（无扩展名）的新文件。在这个空文件中，添加以下代码：

```
FROM node:alpine as builder

WORKDIR '/app'

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build

ENV REACT_APP_SPYSTORE_API_URL=http://localhost:32768

ENV REACT_APP_SPYSTORE_USERID=1

FROM nginx

EXPOSE 80

COPY --from=builder /app/build /usr/share/nginx/html
```

保存上述内容后，假设当前机器上已安装 Docker 基础设施，你可以将以下行添加到 `package.json` 文件的“scripts”块中：

```
"docker:stop": "docker stop spystorereact && docker rm spystorereact",
"docker:build": "docker build . --tag=spystorereact",
"docker:run": "docker run spystorereact",
"docker:all": "npm run docker:stop ; npm run docker:build && npm run docker:run"
```

这些行有助于简化 Docker 在团队中的使用，团队成员希望提高效率，但对 Docker 的工作原理了解有限。由于 `dockerfile` 和 `package.json` 都已提交到我们的源代码仓库中，任何使用远程源代码实例的开发人员都可以随时使用它们。

将这些行添加到你的 `package.json` 文件后，你可以使用以下命令构建并运行一个完整的 Docker 镜像，其中包含 SpyStore React 应用的优化版本：

```
npm run docker:all
```

正如你可能从我们刚刚添加的各种 NPM 脚本中推断出的那样，使用`docker:all`脚本会执行一个停止并移除镜像的命令（如果镜像已存在）。如果镜像不存在（例如首次执行此脚本时），停止并移除 Docker 镜像的步骤将会失败。这没关系，执行将继续进行，下一步是构建整个 Docker 镜像（我们将其标记为`spystorereact`），然后运行生成的 Docker 容器。

在我们之前创建的`dockerfile`中，我们指定了操作系统应基于 Linux Alpine 发行版。我们还为所需的环境变量提供了初始值。最后，我们使用了一个名为 NGINX ([`www.nginx.com/`](https://www.nginx.com/)) 的工具作为 Web 服务器来托管我们的 React 应用。

重要的是要认识到，一旦我们的 React 应用准备好部署，它只是一组静态文件和资源，只需要从任何 Web 服务器上提供即可。我们不执行任何服务器端处理，Web 服务器上的所有工作都在之前编写的 ASP.NET Core API（托管在另一个 Docker 容器中）中执行。因此，使用哪个 Web 服务器是任意的，选择像 NGINX 这样的高性能技术来提供我们的内容通常绰绰有余。

## 补充思考

通过审查提供的`spystore-react`实现的源代码，你应该能够很好地理解 React 库的核心概念。它的初衷是成为一个用于构建用户界面的强大框架。与 Angular 等其他框架不同，React 保持专注，仅提供与此目标相关的功能。

如果你将第 12 章中开发的 Angular 解决方案的总体架构与本章中开发的 React 解决方案进行比较，你应该会注意到一些主要的相似之处（以及许多不同之处）。两个 SpyStore 实现的整体组件结构非常相似。利用 TypeScript 语言为两个前端构建强大的客户端实现也是共同的。甚至组件和其他服务的总体组织方式看起来也很相似（正如我们的目标）。

在审视一个项目并开始构思架构和前端解决方案时，我倾向于采用的概念和核心结构非常相似，无论我们选择使用 Angular 还是 React。使用这两个框架的诀窍在于，开始将复杂的用户界面视为一系列相互连接的组件，以及它们如何交互并在彼此之间共享数据。通过一个健壮的 API 层隔离前端界面与服务器之间所有通信的概念非常普遍，无论你使用什么 UI 框架，实现方式都完全相同。我们还使用诸如 NPM 和 WebPack 之类的工具，在我们的项目中采用非常一致的开发流程和管道。无论是基于 Angular 还是 React 的应用程序，都会使用相同的管道。

虽然我们在本章中没有讨论单元测试，但 React 应用程序基于组件的结构极大地简化了你的单元测试过程。React 框架本身提供了几个钩子来简化测试，许多 React 团队成功地在诸如 Jasmine ([`https://jasmine.github.io/`](https://jasmine.github.io/)) 或 Jest ([`https://facebook.github.io/jest/`](https://facebook.github.io/jest/)) 等测试运行器中测试他们的 React 应用程序。

如果你现有的应用程序尚未使用 React 编写，你的团队仍然可以考虑为新的功能采用 React，或者当旧功能需要足够多的重构，以至于更好的 UI 库可能更合适时。React 的体量及其对构建界面的专注使其相对容易按需集成到现有的 Web 应用程序中。使用 React，你可以真正地挑选和选择如何将一组更模块化的 UI 组件集成到现有的基于 HTML 的结构中。我的团队处理许多遗留项目，这些项目混合了较旧的技术和更新的、更前沿的技术。我们与客户合作，寻找创造性和高效的方法来整合这些新框架，以便在遗留代码旁边利用它们的模式和功能。

关于 React，其社区非常活跃，并且有大量的可用资源。这是 React 和 Angular 都作为开发团队的极佳选择而脱颖而出的一个领域。这两个框架都得到了广泛采用，这导致了现成的培训材料、课程、书籍以及拥有使用这些框架实际经验的开发者组成的非常活跃的在线社区。除了培训资源之外，还有大量可用的 React 组件和其他包来补充核心框架。如果你发现自己需要一个漂亮的`DatePicker`组件，并且你正在使用 React，那么很可能存在许多选项，并且可以通过你现有的 NPM/WebPack 开发流程导入并快速使用。利用一个构建和维护这些包以支持其他 React 开发者的开发社区，是该框架本身如此受欢迎的另一个原因。

React 还得到了 IDE 社区的强力支持。Visual Studio Code 和大多数其他流行的 IDE 及源代码编辑器都原生支持 JSX 和 TSX 文件扩展名。这使得开发和调试 React 应用程序比几年前容易得多。随着框架的采用，对 React 的整体 IDE 支持也在增长，今天，我们通过一个非常精简的开发流程来享受这些好处。

为了帮助你继续 React 的学习之旅，我将为你提供一些可能有用的资源：

*   React 官方网站 ([`https://facebook.github.io/react/`](https://facebook.github.io/react/))：
    在这里，你可以找到官方文档和教程。

*   Redux ([`http://redux.js.org/`](http://redux.js.org/))：
    一个用于在 JavaScript 应用（例如使用 Angular 或 React 构建的应用）中高效管理集中式状态的框架。

*   React Native ([`https://facebook.github.io/react-native/`](https://facebook.github.io/react-native/))：
    一个使用 React 构建原生 iOS 和 Android 应用的平台。

## 总结

在本章中，我们使用 Facebook 的 React 框架提供了 SpyStore 电商系统的基本实现。在此过程中，我们继续利用了前几章开发的 SpyStore API。
在实现`SpyStore.React`解决方案时，我们首先使用 CreateReactApp CLI 和 NSwag 建立了一个健壮的开发工作流。在此生成的项目结构之上，我们实现了一系列组件，通过 React 渲染完整的 SpyStore 用户界面。

## 索引

A

AddMvc 调用

AddRange 方法

AddShoppingCartRecord 方法

AddToCartViewModel

AddValidation 方法

环境声明

美国信息交换标准代码 (ASCII)

锚点标签助手

Angular 开发

组件

核心概念

事件绑定

插值

属性绑定

路由

模块

导航链接

Page2Component

服务

结构型绑定

双向数据绑定

ApiController 特性

响应码

路由

源参数推断

API 服务

Docker 容器

元数据

NPM

npm install 命令

NSwag

SpyStore API

SwaggerToTypescript 客户端

API 服务包装器

ISpyStoreServiceWrapper 接口

SpyStoreServiceWrapper 类

参见 SpyStoreServiceWrapper 类

App 组件

CategoryLinks

Client 类

componentDidMount()

组件方法

DOM

Link 组件

主导航

React.Component 类

render() 方法

路由组件

setState()

SpyStore React 实现

App 组件设置

Angular 引导

应用模块

<app-root> 元素

index.html 文件

应用程序初始化

ASP.NET Core，MVC/WebAPI

操作

应用程序

基于云环境的配置系统

应用程序配置

IHostingEnvironment 属性

检索设置

ControllerBase 类

约定

Controllers 文件夹

命名约定

共享文件夹

Views 文件夹

依赖注入

过滤器

参见过滤器

框架，运行

轻量级且模块化的 HTTP 请求管道

模型绑定

Bind 特性

控制模型

定义

隐式 *vs* . 显式

ModelState 字典

模型验证

NuGet 包

路由

参见路由

运行应用程序

WebHost

Program.cs 文件

Startup.cs 文件，configure 方法

Startup.cs 文件，ConfigureService 方法

Startup.cs 文件，构造函数

Startup.cs 文件，服务

ASP.NET Core RESTful 服务

ASP.NET Core 验证

自定义验证

参见自定义验证特性

格式化客户端验证错误

特性路由

授权过滤器

AutoMapper

B

BaseTestClass

buy() 方法

C

calculateTotal() 函数

驼峰命名法

Cart 组件

calculateTotal() 函数

CartRecord 组件

columnStyle 对象

DOM 点击事件

事件

接口

关键方法

loadCart() 方法

loadUser() 方法

render() 方法

设置代码

值

Cart 控制器

AddToCart 操作

HTTP Get

HTTP Post

AutoMapper 配置

构造函数

HttpPost Buy 操作方法

HttpPost Delete 操作方法

HttpPost Update 操作方法

index 操作方法

CartRecord 组件

应用模块

文件夹

input() 装饰器

output() 装饰器

模板

CartRecordViewModel

CartRecordWithProductInfo 视图模型

创建

StoreContext

CartViewModel

CartWithCustomerInfo

CategoryController

CategoryLinks 组件

分类

代码

DOM 解析器

Featured 链接

泛型类型参数

链接

map 函数

map 方法

React 组件的状态

render() 方法

返回语句

TSX 解析器

ChangeTracker

Chocolatey 工具

ClientModelValidationContext

客户端库

库管理器

CLI 工具

Visual Studio

SpyStore.MVc，添加

libman.json 文件

Visual Studio

客户端验证

命令行界面 (CLI)

公共语言运行时 (CLR)

编译器

componentDidMount() 方法

componentDidUpdate() 方法

componentWillUnmount() 方法

配置，SpyStore 应用程序

CustomerId

appsettings.json 文件

BaseController 类

ServiceSettings

appsettings.Development.json 文件，更新

创建

DI 容器

IOptions 接口

IOptionsMonitor<ServiceSettings> 实例

SpyStoreServiceWrapper 类

Configure 方法

ConfigureServices 方法

CORS

EF Core

EF 依赖注入容器

JSON 格式化

MVC

构造函数

容器化

内容分发网络 (CDN)

控制器

购物车控制器

SeeCart 控制器

主页控制器

OrdersController

构造函数

details 操作方法

index 方法

ProductsController

构造函数

Details 操作方法

index 操作方法

ProductList 操作方法

常规路由

CreateDefaultBuilder 方法

CreateMap 方法

CreateReactApp 基础设施

CreateSolutionsAndProjects.cmd 文件

跨域请求 (CORS)

CustomerController

CustomerControllerTests

错误的客户

获取所有客户

获取一个客户

自定义标签助手

自定义验证属性

GreaterThanZero

客户端验证

构造函数与 FormatErrorMessage 重写

服务器端验证

GreaterThanZero 验证属性

MustNotBeGreaterThan 属性

客户端验证

构造函数与类级变量

服务器端验证

C# 版本

项目文件，编辑

项目属性 GUI

D

数据访问层

自定义异常

特定异常，创建

SpyStore，创建

数据访问层，测试

CategoryTest 类

EF CRUD 操作

Categories 属性

并发检查

删除类别记录

删除 EntityState

检索类别记录

更新类别记录

单元测试框架

数据库命令

数据库外观

数据库提供程序

数据库更新

数据初始化

加载/删除，示例数据

InitializeData 方法

重置标识列

SeedData 方法

示例数据，创建

类别和产品数据

GetAllCustomerRecords 方法

数据更新命令

DbContext 命令

DbContextOptions 类

DbQuery<T>

DbSet<T>

DbUpdateConcurrencyException

调试 TypeScript

断点

开发者工具

IndexVm.ts 文件

jQuery

登录逻辑

setWelcomeMsg 方法

源文件

类型安全

DefaultContractResolver 格式化程序

DeleteCartRecord 操作方法

依赖注入 (DI)

Details 操作方法

开发者工具，安装

Visual Studio Code

Visual Studio 2017

Visual Studio 2019

Docker

桌面社区版

显示，日志

环境变量

镜像

SQL Server 2017

docker-compose up 命令

Docker 支持与编排

docker-compose.Override.yml 文件

docker-compose.yml 文件

SpyStore.Service

SQL Server 容器

dotnet app host

E

预先加载

EF Core 功能

附加新实体和现有实体

并发检查 (1.0)

连接弹性 (1.1)

C# 字符串插值

自有类型

SaveChanges 方法

SQL 查询，LINQ

语句，批处理

UDF

EF Core 迁移

EF Core 到数据访问层

类库

命令行界面

全局工具

Microsoft.EntityFramework.SqlServer

测试项目

NuGet 包管理器 GUI

NuGet 包，安装/更新

EF Core 工具命令

EnsureCreated 方法

实体

实体配置

约定

数据注解

Fluent API

导航属性

实体设计器

实体框架核心 (EF Core)

创建记录

数据库列

实体状态

对象图，添加

SQL 生成

删除记录

并发检查

实体状态

SQL 语句

读取记录

显式加载数据

禁用全局查询过滤器

禁用跟踪

实体状态

筛选与排序

LINQ 执行

LINQ 语句

映射的 SQL Server 函数

ThenInclude 方法

更新记录

并发检查

实体状态

SQL 生成

环境标签助手

异常过滤器

添加

创建

ExceptionContext

IHostingEnvironment

OnException 处理程序

测试

显式加载

F

过滤器

定义

处理管道，添加到

类型

操作

授权

资源

结果

格式化客户端验证错误

FormatErrorMessage 方法

表单标签助手

框架库 (CoreFX)

FromSql 方法

G

GetAllCustomerRecords 方法

GetAll 方法

GetRange 方法

GetShoppingCartRecord 操作方法

GetShoppingCartRecords 方法

getSum 方法

gitignore 文件

全局查询过滤器

Gulp

优势

复制文件

定义

依赖项

文档

安装

任务运行器资源管理器

H

辅助方法

HomeController.cs 文件

HttpDelete 方法

HttpGet AddToCart 操作方法

HttpGet 方法

HttpPost AddToCart 操作方法

HttpPost Delete 操作方法

HttpPost 方法

HttpPut 方法

I

IClientModelValidator 接口

IHostingEnvironment 方法

图像标记帮助器

Include 方法

Index 操作方法

继承

BaseModel 类

示例

Person 类

Person 声明

@Injectable 装饰器

输入标记帮助器

Internet Information Services (IIS)

ISpyStoreServiceWrapper 接口

IsValid 方法

J, K

JavaScript

JavaScript 应用程序工具

Gulp

Node.JS

Parcel JS

SystemJS

WebPack

JavaScript 验证方法

jQuery

即时 (JIT) 编译器

L

语言编译器

链接和脚本标记帮助器

LINQ 查询

LINQ 语句

loadCart() 方法

loadFeaturedProducts() 方法

loadUser() 方法

LocalDb

长期支持 (LTS)

M

映射的 SQL Server 函数

MapRoute 方法

迁移

应用

创建

EnsureSchema 方法

初始迁移类

StoreContext

时间戳

Up 方法

执行

移除

SQL 脚本

SQL Server 对象

参见 SQL Server 对象

查看数据库

迁移帮助器

FunctionsHelper 类

SprocsHelper 类

Up 和 Down 方法

ViewsHelper 类

迁移命令

混合客户端-服务器评估

模型绑定

ModelState 字典

模型-视图-控制器 (MVC) 模式

控制器

模型

视图

模块加载器和打包工具

计算器

Parcel js

SystemJS

WebPack

计算器项目

命令

配置文件

MustBeGreaterThanZeroAttribute.cs

MustNotBeGreaterThanAttribute

N

.NET Core

组成

CoreCLR

CoreFX

语言编译器

SDK 工具

目标

跨平台支持

完整的命令行支持

互操作性

开源

性能

可移植类库

独立部署

.NET Core 框架 (CoreFX)

.NET Core 发布状态

.NET Core 发布版本

.NET Core 运行时 (CoreCLR)

.NET Core SDK 版本细分

.NET Core 2.1，安装

NGINX 工具

Node.js

命令提示符

定义

安装

本地包 *vs* 全局包

通过 Chocolatey 包管理器安装 Node

NPM

打包的可执行文件

保存项目依赖项

Visual Studio，设置

Node 包执行器 (npx)

Node 包管理器 (NPM)

配置文件

依赖项节点

node_modules

Visual Studio 编辑器

NSwag

NuGet 包

O

对象关系映射器 (ORM)

可观察对象

Order 类

API 配置

实体，更改

OrderDetail 类

API 配置

实体，更改

订单明细模型类

创建

导航属性

UnitCost 字段

OrderDetailsController

OrderDetailWithProductInfo 视图模型

Automapper

完整类

Create 方法

创建

StoreContext

Order 实体类

数据类型 / 默认值

模型级查询过滤器

导航属性

OrderBase.cs

订单类

OrdersController

自有对象类型 (2.1)

P

帕斯卡命名法

Post-Redirect-Get (PRG) 模式

ProductController

ProductDetail 组件

addToCart 方法

API 客户端

CartComponent UI

DOM 元素

接口

onChange 事件

onClick 事件

部分

quantityUpdated() 方法

React 事件系统

render() 方法

setState() 函数

设置

SyntheticEvent 参数

ProductDetails 类

配置

创建

导航属性

NotMapped 属性

Product.cs

SpyStoreContext 类

产品列表

应用程序，运行

CDN

编译器

declare 关键字

IndexVM 文件

IntelliSense

jQuery

脚本标签

setWelcomeMsg 方法

SystemJS 模块加载器

TypeScript 接口

TypeScript 转译器

类型定义文件

UI

用户信息

视图模型类

Products 组件

布尔变量

类声明

货币显示

id 属性

图像标签

接口

接口代码

JavaScript 表达式

方法

products.tsx 文件

props 属性

render() 方法

RouteComponentProps

路由

ProductViewModel

Q

quantityUpdated() 方法

R

Razor 视图引擎

React

组件

Angular

app.tsx

花括号语法

document.getElementById

DOM 元素

错误

Greeting

JavaScript 元素类

JSX 文件

name 属性

面向对象方法

模式

React.createElement

ReactDOM.render 函数

render() 方法

根级别

顶层

TSX 编译器

TSX 文件

虚拟 DOM

定义

环境变量

特性

框架

IDE 社区

模型

网站

SpyStore UI

单元测试过程

React.Component 类

React 初始组件

Products.tsx 文件

SpyStore 接口

TSX 扩展名

React 路由

App

默认路由

NPM 包

render 方法

Router

SpyStore 实现

switch 语句

RedirectToAction 方法

refreshProducts() 方法

render() 方法

仓库

实体仓库接口，添加

类别

自定义

订单

订单详情

产品

购物车

特定实体，实现

CategoryRepo.cs 类

CustomerRepo.cs 类

OrderDetail.cs 类

OrderRepo.cs 类

ProductRepo.cs 类

ShoppingCartRepo.cs 类

IRepo 接口，添加

IRepo 接口，实现

通用读取方法

构造函数

创建/更新/删除方法

辅助方法

SaveChanges 方法

语句

RESTful 服务，控制操作

结果过滤器

路由表

路由

优势

ASP.NET 服务

特性

传统

定义

HTTP 方法

API 服务路由

Web 应用路由

命名路由

路由表

URL 模式和路由令牌

路由，SpyStore

将路由器/组件添加到应用模块

创建

出口，应用组件

产品组件

S

SaveChanges 方法

Scaffold 命令

SDK 交叉引用

SDK 工具

SearchController

SeedData 方法

服务器端验证

SetOtherPropertyName 方法

ShoppingCartController

ShoppingCartRecord

DateCreated 列

实体基目录

模型级查询过滤器

导航属性

记录类

ShoppingCartRecordController

单页应用 (SPA)

单记录查询

解决方案和项目，创建

CLI

添加 NuGet 包

在项目之间添加引用

批处理文件

.NET Core SDK 版本

Visual Studio

API 服务项目

空白解决方案

类库，添加

项目引用

单元测试库

Web 应用项目

Visual Studio Code

SpyStore

应用

数据库

SpyStore Angular 应用

购物车页面

购物车组件

SeeCart 记录组件

组件

路由

结账组件

CLI Web 服务器

产品详情页面

addToCart() 方法

组件

路由

路由参数

路由

参见路由，SpyStore

搜索文本框

categoryId 路由参数

特性

FormsModule

nav-menu.component.html

products.component.ts 文件

_route.snapshot 属性

Web API 服务

目录页面

docker-compose 配置

getFeaturedProducts 方法

HttpModule

产品循环

ngOnInit() 函数

产品组件

SpyStore 实体

基实体类

类别实体类

配置

导航属性

配置实体基类

客户实体类

配置

创建

导航属性

唯一索引

SpyStoreExceptionFilter.cs 类

SpyStore.Mvc 应用

Spystore React 应用

创建

命令

CreateReactApp

包和脚本

工具

WebPack

Yarn

部署

构建过程

命令

Docker

Dockerfile

eject 命令

JavaScript 文件

NGINX

package.json

<script> 标签

spystorereact

NPM 包

依赖项

package.json 文件

react-scripts

项目结构

react-scripts

脚本

build 命令

NPM 脚本

react-scripts start 命令

start 命令

任务

样式

TypeScript

SpyStoreServiceWrapper 类

HttpDelete 方法

HttpGet 方法

HTTP Post 和 Put 调用

SQL Server 数据库选项

Docker

LocalDb

SQL Server 函数到 C#

SQL Server 管理服务器

SQL Server 对象

空白迁移

存储过程

T-SQL

用户定义函数

视图

独立部署

启动类

Startup.cs 文件

Configure 方法

ConfigureServices

参见 ConfigureServices 方法

构造函数

Cookie 策略选项

HttpDelete 方法

路由表设置

运行

语句

StoreContext 类

StoreContextFactory 类

客户端评估

完成文件

CreateDbContext 方法

DbContextOptionsBuilder

命名空间

结构绑定

super() 函数

Swagger

Swagger CodeGen

Swagger 文档

SwaggerGen

配置

launchsettings.json 文件

许可证文件

XML 文档文件

T

标签助手

Anchor

内置

自定义

定义

启用

环境

表单

HTML

图像

输入，HTML 类型

链接和脚本

Select

TextArea

验证消息

TextArea 标签助手

ThenInclude 方法

跟踪与不跟踪查询

TransactionScope

转译器

TSQL 迁移类

类型安全编译器

TypeScript

开发工具

ECMAScript 特性

模块

ApiService

外部加载器

import 语句

加载器

NPM

开源

示例项目

参见 Web 项目

小型客户端

TypeScript，添加

应用，运行

类和继承

BaseCustomer 类

CustomerAnonymous.ts

客户基类

客户类

客户类型

import 关键字

示例项目

ICustomer 接口

IProduct.ts

jQuery

loadProducts 方法

登录

私有方法

产品列表，添加

参见产品列表

公共方法

TypeScript 文件

TypeScriptSample 项目

TypeScript 类

访问器

C#

constructor()

ECMAScript 6

面向对象能力

public 修饰符

TypeScript 编译器

目录

模块系统

tsconfig.json 文件

TypeScript 文件

编译器选项

JavaScript 文件

根目录

SystemJS 模块加载器

tsconfig.json

wwwroot 文件夹

TypeScript 语法

核心结构

数据类型

编译过程

枚举

原生

可选方法参数

简单方法声明

strictNullChecks

类型化变量

typeof 运算符

类型系统

联合

泛型

BaseService 类

C#

接口

U

统一资源标识符 (URI)

更新后的 StoreContext 类

UpdateShoppingCartRecord 操作方法

用户定义函数 (UDF)

V

视图组件

定义

调用组件

分部视图，构建

服务器端代码，构建

标签助手语法，调用

视图辅助方法

视图模型

AddToCartViewModel

CartRecordViewModel.cs

CartViewModel.cs

ProductViewModel.cs

视图

购物车视图

添加

购物车记录视图模型编辑器模板

显示模板

索引视图列表

更新部分购物车

目录

DisplayTemplates 文件夹

EditorTemplates 文件夹

Shared

视图文件夹

_ViewImports.cshtml 文件，更新

布局

登录分部视图

订单和订单详情

详情视图

索引视图列表

分部视图

ProductsList

ProductViewModel 显示模板

Razor 视图引擎

结果

向视图发送数据

ViewBag、ViewData 和 TempData 对象

视图模型

SpyStore 应用，运行

Visual Studio Code

Visual Studio 核心项目，创建

Visual Studio 2015

W, X, Y, Z

WebOptimizer

捆绑

压缩

解决方案

更新 _Layout.cshtml 视图

更新 Startup.cs 文件

更新 _ValidationScriptsPartial.cshtml

更新 _ViewImports.cshtml 文件

WebPack

Web 项目

ASP.NET Core

HTML 文件

Microsoft.AspNet.Static 文件

NuGet 包管理器

Startup.cs 文件

模板选择

TypeScriptSample


