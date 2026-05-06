# 可用属性

## 表单

`Html.BeginForm`

- `asp-route` — 用于命名路由（不能与 `Html.BeginRouteForm` 的控制器或操作属性同时使用）。
- `asp-antiforgery` — 是否应添加 `Html.AntiForgeryToken` 防伪令牌（默认为 true）。
- `asp-area` — 区域名称。
- `asp-controller` — 控制器名称。
- `asp-action` — 操作名称。
- `asp-route-<ParameterName>` — 向路由添加参数，例如 `asp-route-id="1"`。
- `asp-all-route-data` — 用于附加路由值的字典。

## 表单操作（按钮或 input type=image）

不适用

- `asp-route` — 用于命名路由（不能与控制器或操作属性同时使用）。
- `asp-antiforgery` — 是否应添加防伪令牌（默认为 true）。
- `asp-area` — 区域名称。
- `asp-controller` — 控制器名称。
- `asp-action` — 操作名称。
- `asp-route-<ParameterName>` — 向路由添加参数，例如 `asp-route-id="1"`。
- `asp-all-route-data` — 用于附加路由值的字典。

## 锚点

`Html.ActionLink`

- `asp-route` — 用于命名路由（不能与控制器或操作属性同时使用）。
- `asp-area` — 区域名称。
- `asp-controller` — 定义控制器。
- `asp-action` — 定义操作。
- `asp-protocol` — HTTP 或 HTTPS。
- `asp-fragment` — URL 片段。
- `asp-host` — 主机名。
- `asp-route-<ParameterName>` — 向路由添加参数，例如 `asp-route-id="1"`。
- `asp-all-route-data` — 用于附加路由值的字典。

## 输入

`Html.TextBox` / `TextBoxFor`  
`Html.Editor` / `EditorFor`

- `asp-for` — 模型属性。可以导航模型（`Customer.Address.AddressLine1`）并使用表达式（`asp-for="@localVariable"`）。`id` 和 `name` 属性会自动生成。任何 HTML5 `data-val` 属性和 `type` 属性都会自动生成。
- `asp-format` — 用于格式化 `asp-for` 结果的格式字符串。

## 文本区域

`Html.TextAreaFor`

- `asp-for` — 模型属性。可以导航模型（`Customer.Address.Description`）并使用表达式（`asp-for="@localVariable"`）。`id` 和 `name` 属性会自动生成。任何 HTML5 `data-val` 属性和 `type` 属性都会自动生成。

## 标签

`Html.LabelFor`

- `asp-for` — 模型属性。可以导航模型（`Customer.Address.AddressLine1`）并使用表达式（`asp-for="@localVariable"`）。如果存在 `Display` 属性，则显示其值；否则使用属性名称。

（*续*）

第 33 章 ■ 使用 MVC 的 Web 应用程序

**表 33-2.** （*续*）

| 标签助手 | HTML 助手 | 可用属性 |
|---|---|---|
| Partial | `Html.Partial(Async)` `Html.RenderPartial(Async)` | `name` — 分部视图的路径和名称。 `for` — 当前表单上的模型表达式，用作分部视图中的模型。 `model` — 用作分部视图模型的对象。 `view-data` — 分部视图的 `ViewData`。 `fallback-name` — 如果找不到命名视图时加载的视图。 `optional` — 当为可选时，如果找不到视图，分部视图将无操作，而不是抛出错误。 |
| Select | `Html.DropDownListFor` `Html.ListBoxFor` | `asp-for` — 模型属性。可以导航模型（`Customer.Address.AddressLine1`）并使用表达式（`asp-for="@localVariable"`）。 `asp-items` — 指定选项元素。自动生成 `selected="selected"` 属性。`id` 和 `name` 属性会自动生成。任何 HTML5 `data-val` 属性都会自动生成。 |
| 验证消息（span） | `Html.ValidationMessageFor` | `asp-validation-for` — 模型属性。可以导航模型（`Customer.Address.AddressLine1`）并使用表达式（`asp-for="@localVariable"`）。向 span 添加 `data-valmsg-for` 属性。 |
| 验证摘要（div） | `Html.ValidationSummaryFor` | `asp-validation-summary` — 选择 `All`、`ModelOnly` 或 `None` 之一。向 div 添加 `data-valmsg-summary` 属性。 |
| 链接 | 不适用 | `asp-append-version` — 将文件的哈希值作为版本指示符附加到文件名（作为查询字符串），用于缓存破坏。 `href` — 内容分发网络版本源的地址。 `asp-fallback-href` — 如果主文件不可用时使用的备用文件；通常与 CDN 源一起使用。 `asp-fallback-href-include` — 在回退时要包含的文件的通配符文件列表。 `asp-fallback-href-exclude` — 在回退时要排除的文件的通配符文件列表。 `asp-fallback-test-*` — 用于回退测试的属性。包括 class， |



##### 第 33 章：使用 MVC 构建 Web 应用程序

## 表 33-2（续）

| 标签助手 | HTML 助手 | 可用属性 |
|------------|-------------|---------------------|
| Script | 无 | `asp-append-version`—将文件的哈希值作为版本标识符附加到文件名后（作为查询字符串），用于缓存清除。`src`—内容分发网络版本的源地址。`asp-fallback-src`—当主源不可用时使用的备用文件；通常与 CDN 源一起使用。`asp-fallback-src-include`—备用时包含的全局文件列表。`asp-fallback-src-exclude`—备用时排除的全局文件列表。`asp-fallback-test`—用于备用测试的脚本方法。`asp-suppress-fallback-integrity`—指示是否应对备用文件进行完整性检查。默认为`true`。`asp-src-include`—要包含的全局文件模式。`asp-src-exclude`—要排除的全局文件模式。 |
| Image | 无 | `asp-append-version`—将文件的哈希值作为版本标识符附加到文件名后（作为查询字符串），用于缓存清除。 |
| Environment | 无 | `names`—单个主机环境名称或逗号分隔的名称列表，用于触发内容渲染（忽略大小写）。`include`—单个主机环境名称或逗号分隔的名称列表，用于触发内容渲染（忽略大小写）。`exclude`—单个主机环境名称或逗号分隔的名称列表，用于排除内容渲染（忽略大小写）。会覆盖并去重`include`或`names`中的内容。 |

## 启用标签助手

标签助手必须在项目中启用，因为它们是一项可选功能。标准模板中的`_ViewImports.html`文件已包含以下行，用于启用 ASP.NET Core 框架内置的标签助手：

```
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

这使得`Microsoft.AspNetCore.Mvc.TagHelpers`程序集（包含所有内置标签助手）中的所有标签助手，对`_ViewImports.cshtml`文件所在目录层级及其子目录下的所有视图可用。

## 表单标签助手

`<form>`标签助手替代了`Html.BeginForm`和`Html.BeginRouteForm` HTML 助手。例如，要创建一个表单，提交到`CarsController`上`EditAsync`操作的 HTTP Post 版本（带有一个参数`Id`），请使用以下代码和标记：

```html
<form method="post" asp-controller="Cars" asp-action="Edit" asp-route-id="@Model.Id">
    <!-- 为简洁起见，省略了其他内容 -->
</form>
```

从严格的 HTML 角度来看，`<form>`标签在没有标签助手属性的情况下也能正常工作。如果没有任何标签助手属性，那么它只是一个普通的 HTML 表单，并且必须手动添加防伪令牌。然而，一旦添加了任何一个标签助手，防伪令牌就会被自动添加到表单中。可以通过在表单标签中添加`asp-antiforgery="false"`来禁用防伪令牌。

## Cars 创建表单

`Car`实体的创建表单将提交到`CarsController`的`Create`操作方法。在`Views\Cars`目录中新建一个名为`Create.cshtml`的空 Razor 视图。将视图更新为以下内容：

```html
@model Car

@{
    ViewData["Title"] = "Create";
}

<h1>创建新车</h1>

<hr/>

<div class="row">
    <div class="col-md-4">
        <form asp-controller="Cars" asp-action="Create">
        </form>
    </div>
</div>
```

这并不是完整的视图，但足以展示我们目前所涵盖的内容以及表单标签助手。回顾一下，第一行将视图强类型化为`Car`实体类。Razor 代码块设置了页面的视图特定标题。HTML `<form>`标签具有`asp-controller`和`asp-action`属性，这些属性在服务器端执行，用于塑造标签并添加防伪令牌。

现在运行应用程序，并导航到`http://localhost:5001/Cars/Create`。检查源代码...



##### 排版后的内容

查看生成的 HTML，会发现表单具有基于`asp-controller`和`asp-action`的`action`属性，`method`设置为`post`，并且`__RequestVerificationToken`被添加为隐藏的表单输入。

```html
<form action="/Cars/Create" method="post">
    <input name="__RequestVerificationToken" type="hidden" value="CfDJ8EjcsTI5JRZFr8oJwqQ58PWHFcqWGyXdpU8sT-ELjcFZcI_6ks7lkomVuPQBOk00tmlFSCxCk6JK6CZP4Q9Lvo2niGpfIXnHHPQXJGESFUOXSwr__XAuG9csJAoBrKDmEFr9KNERleQUD7T5obT3VM8">
</form>
```

现在更新`<form>`标签以禁用防伪令牌：

```html
<form asp-controller="Cars" asp-action="Create" asp-antiforgery="false">
</form>
```

如果运行应用程序并检查页面源代码，令牌不再存在。如果用户尝试将此表单提交回来，请求将失败，因为`CreateAsync()`方法具有`[ValidateAntiForgeryToken]`属性。该请求看起来像跨站点请求，因此被阻止。

## 手动添加令牌

要手动将令牌添加回来，请将`asp-antiforgery`值更改为`true`，完全删除该属性（默认值为`true`），或使用`Html.AntiForgeryToken()`帮助器添加令牌：

```html
<form asp-controller="Cars" asp-action="Create" asp-antiforgery="false">
    @Html.AntiForgeryToken()
</form>
```

再次查看生成的 HTML，可以看到令牌已恢复原位。将令牌放入表单的推荐方法是省略`asp-antiforgery`属性，使用默认设置。

## 表单操作按钮/图像标签帮助器

表单操作标签帮助器用于按钮和图像，以更改包含它们的表单的操作。例如，添加到编辑表单的以下按钮将使 POST 请求转到当前控制器的`Create`端点：

```html
<button type="submit" asp-action="Create">Index</button>
```

## 锚点标签帮助器

`<anchor>`标签帮助器替代了`Html.ActionLink` HTML 帮助器。它使用许多与`<form>`标签帮助器相同的路由标签。例如，要为`RazorSyntax`视图创建链接，请使用以下代码：

```html
<a class="nav-link text-dark" asp-area="" asp-controller="Home" asp-action="RazorSyntax">Razor Syntax</a>
```

要为`RazorSyntax`页面添加导航菜单项，请将`_Menu.cshtml`更新为以下内容，在“Home”和“Privacy”菜单项之间添加新的菜单项（使用 Bootstrap 菜单时需要`<li>`标签包围`<anchor>`标签）：

```html
...
<li class="nav-item">
    <a class="nav-link text-dark" asp-area="" asp-controller="Home" asp-action="Index">Home</a>
</li>
<li class="nav-item">
    <a class="nav-link text-dark" asp-area="" asp-controller="Home" asp-action="RazorSyntax">Razor Syntax <i class="fas fa-cut"></i></a>
</li>
<li class="nav-item">
    <a class="nav-link text-dark" asp-area="" asp-controller="Home" asp-action="Privacy">Privacy</a>
</li>
```

“Razor Syntax”文本后的标记是一个 FontAwesome 图标，用于美化菜单。

锚点标签帮助器可以与视图的模型结合使用。例如，使用`RazorSyntax`视图中的`Car`实例，以下锚点标签路由到`Details`方法，并将`Id`作为路由参数传递：

```html
<a asp-controller="Cars" asp-action="Details" asp-route-id="@Model.Id">@Model.PetName</a>
```

## 输入标签帮助器

`<input>`标签帮助器是最通用的标签帮助器之一。除了自动生成 HTML 的`id`和`name`属性以及任何 HTML5 `data-val`验证属性外，该标签帮助器还会根据目标属性的数据类型构建适当的 HTML 标记。表 33-3 列出了根据属性的.NET 类型创建的 HTML 类型。

**表 33-3.** 使用输入标签帮助器从.NET 类型生成的 HTML 类型

| .NET 类型 | 生成的 HTML 类型 |
|----------|----------------|
| `Bool` | `type="checkbox"` |
| `String` | `type="text"` |
| `DateTime` | `type="datetime"` |
| `Byte`, `Int`, `Single`, `Double` | `type="number"` |

此外，`<input>`标签帮助器会根据数据注解添加 HTML5 `type`属性。



