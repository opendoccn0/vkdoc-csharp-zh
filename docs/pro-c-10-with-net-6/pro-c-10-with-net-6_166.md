# 表 33-4 列出了最常见的注解及其生成的 HTML5 类型属性。

**表 33-4.** 从 .NET 数据注解生成的 HTML5 类型属性

| .NET 数据注解 | 生成的 HTML5 类型属性 |
| --- | --- |
| `EmailAddress` | `type="email"` |
| `Url` | `type="url"` |
| `HiddenInput` | `type="hidden"` |
| `Phone` | `type="tel"` |
| `DataType(DataType.Password)` | `type="password"` |
| `DataType(DataType.Date)` | `type="date"` |
| `DataType(DataType.Time)` | `type="time"` |

`Car.cshtml` 编辑器模板包含 `PetName` 和 `Color` 属性的 `<input>` 标签。提醒一下，这里仅列出这些标签：

```html
<input asp-for="Petname" class="form-control" />
<input asp-for="Color" class="form-control" />
```

`<input>` 标签帮助器会向渲染后的标签添加 `name` 和 `id` 属性、属性的现有值（如果有的话）以及 HTML5 验证属性。这两个字段都是必填字段，且字符串长度限制为 50。以下是这两个属性渲染后的标记：

```html
<input class="form-control" type="text" data-val="true" data-val-length="The field Pet Name must be a string with a maximum length of 50." data-val-length-max="50" data-val-required="The Pet Name field is required." id="PetName" maxlength="50" name="PetName" value="">
<input class="form-control" type="text" data-val="true" data-val-length="The field Color must be a string with a maximum length of 50." data-val-length-max="50" data-val-required="The Color field is required." id="Color" maxlength="50" name="Color" value="">
```

## TextArea 标签帮助器

`<textarea>` 标签帮助器会自动添加 `id` 和 `name` 属性，以及为该属性定义的任何 HTML5 验证标签。例如，以下代码行为 `Description` 属性创建了一个 `<textarea>` 标签：

```html
<textarea asp-for="Description" ></textarea>
```

## Select 标签帮助器

`<select>` 标签帮助器根据模型属性和集合构建 `<select>` 输入标签。与 `<input>` 标签帮助器一样，`id` 和 `name` 会被添加到标记中，同时还会添加任何 HTML5 `data-val` 属性。如果模型属性值与某个选择列表项的值匹配，则该选项会获得 `selected` 属性并添加到标记中。

例如，假设一个模型具有名为 `Country` 的属性和一个名为 `Countries` 的 `SelectList`，列表定义如下：

```csharp
public List<SelectListItem> Countries { get; } = new List<SelectListItem>
{
    new SelectListItem { Value = "MX", Text = "Mexico" },
    new SelectListItem { Value = "CA", Text = "Canada" },
    new SelectListItem { Value = "US", Text = "USA" },
};
```

以下标记将渲染带有相应选项的 `<select>` 标签：

```html
<select asp-for="Country" asp-items="Model.Countries" ></select>
```

如果 `Country` 属性的值设置为 `CA`，则以下完整标记将输出到视图中：

```html
<select id="Country" name="Country">
    <option value="MX">Mexico</option>
    <option selected="selected" value="CA">Canada</option>
    <option value="US">USA</option>
</select>
```

## 验证标签帮助器

验证消息和验证摘要标签帮助器与 `Html.ValidationMessageFor` 和 `Html.ValidationSummaryFor` HTML 帮助器非常相似。前者应用于模型中特定属性的 HTML `<span>` 元素，后者应用于 `<div>` 标签并代表整个模型。验证摘要的选项包括：`All`（所有错误）、`ModelOnly`（排除模型属性上的错误）或 `None`。

回顾一下 `Car.cshtml` 文件的 `EditorTemplate` 中的验证标签帮助器（此处以粗体显示）：

```html
<div asp-validation-summary="All" class="text-danger"></div>
<div>
    <label asp-for="PetName" class="form-label"></label>
    <input asp-for="PetName" class="form-control" />
    <span asp-validation-for="PetName" class="text-danger"></span>
</div>
<div>
    <label asp-for="MakeId" class="form-label"></label>
    <select asp-for="MakeId" class="form-control" asp-items="ViewBag.MakeId"></select>
    <span asp-validation-for="MakeId" class="text-danger"></span>
</div>
<div>



```html
<label asp-for="Color" class="form-label"></label>

<input asp-for="Color" class="form-control"/>

<span asp-validation-for="Color" class="text-danger"></span>

</div>

这些帮助程序将显示绑定和验证产生的 `ModelState` 错误，如图 33-3 所示。

![](img/index-1546_1.png)

**图 33-3.** 验证标签帮助程序的实际应用

## 环境标签帮助程序

`<environment>` 标签帮助程序通常用于根据站点运行的环境，有条件地加载 JavaScript 和 CSS 文件（或任何相关标记）。打开 `_Head.cshtml` 分部视图，并将标记更新为以下内容：

```html
<meta charset="utf-8" />

<meta name="viewport" content="width=device-width, initial-scale=1.0" />

<title>@ViewData["Title"] - AutoLot.Mvc</title>

<environment include="Development">
    <link rel="stylesheet" href="~/lib/bootstrap/css/bootstrap.css" />
    <link rel="stylesheet" href="~/lib/font-awesome/css/all.css" />
</environment>

<environment exclude="Development">
    <link rel="stylesheet" href="~/lib/bootstrap/css/bootstrap.min.css" />
    <link rel="stylesheet" href="~/lib/font-awesome/css/all.min.css" />
</environment>

<link rel="stylesheet" href="~/css/site.css" asp-append-version="true" />
<link rel="stylesheet" href="~/AutoLot.Mvc.styles.css" asp-append-version="true" />
```

第一个 `<environment>` 标签帮助程序使用 `include="Development"` 属性，在环境设置为 `Development` 时包含其中的文件。在上述代码中，加载的是 Bootstrap 和 Font Awesome 的未压缩版本。第二个标签帮助程序使用 `exclude="Development"` 属性，在环境*不是* `Development` 时包含其中的文件，并加载压缩版本。最后两个文件由 `WebOptimizer` 进行压缩，该工具已配置为进行环境检查，因此它们被列在 `<environment>` 标签帮助程序之外。

此外，将 `_JavaScriptFiles.cshtml` 分部视图更新为以下内容（注意 `Development` 部分中的文件不再包含 `.min` 扩展名）：

```html
<environment include="Development">
    <script src="~/lib/jquery/jquery.js"></script>
    <script src="~/lib/bootstrap/js/bootstrap.bundle.js"></script>
</environment>

<environment exclude="Development">
    <script src="~/lib/jquery/jquery.min.js"></script>
    <script src="~/lib/bootstrap/js/bootstrap.bundle.min.js"></script>
</environment>

<script src="~/js/site.js" asp-append-version="true"></script>
```

## 链接标签帮助程序

`<link>` 标签帮助程序具有用于本地和远程 CSS 文件的属性。`asp-append-version` 属性用于本地文件，它会将文件的哈希值作为查询字符串参数添加到发送到浏览器的 URL 中。当文件发生变化时，哈希值也会改变，从而更新发送到浏览器的 URL。由于链接发生了变化，浏览器会清除该文件的缓存并重新加载它。

将 `_Head.cshtml` 文件中的所有链接标签更新为以下内容（注意 `site.css` 和 `AutoLot.Mvc.styles.css` 链接标签已经包含 `asp-append-version` 属性）：

```html
<environment include="Development">
    <link rel="stylesheet" href="~/lib/bootstrap/css/bootstrap.css" asp-append-version="true" />
    <link rel="stylesheet" href="~/lib/font-awesome/css/all.css" asp-append-version="true" />
</environment>

<environment exclude="Development">
    <link rel="stylesheet" href="~/lib/bootstrap/css/bootstrap.min.css" asp-append-version="true" />
    <link rel="stylesheet" href="~/lib/font-awesome/css/all.min.css" asp-append-version="true" />
</environment>

<link rel="stylesheet" href="~/css/site.css" asp-append-version="true" />
<link rel="stylesheet" href="~/AutoLot.Mvc.styles.css" asp-append-version="true" />
```

现在，发送到浏览器的 `site.css` 文件的链接类似于以下内容（你的哈希值可能会有所不同）：
```


`<link href="/css/site.css?v=v9cmzjNgxPHiyLIrNom5fw3tZj3TNT2QD7a0hBrSa4U" rel="stylesheet">` 从内容分发网络（CDN）加载 CSS 文件时，标签助手提供了一种测试机制，以确保文件被正确加载。该测试会检查特定 CSS 类（`sr-only`）的某个属性（`position`）是否具有特定值（`absolute`），如果属性不匹配，标签助手将加载回退文件。`Cross origin` 必须设置为 `anonymous`，这样就不会向 CDN 发送身份验证 cookie，而完整性检查则确保下载的文件是预期的文件。如果 CDN 文件的哈希值未通过完整性检查，标签助手将加载回退文件。更新由 `<environment exclude=”Development”>` 标签助手包围的 `link` 标签，使其匹配以下内容：

```
<environment exclude="Development">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/bootstrap/5.1.3/css/bootstrap.min.css"
          asp-fallback-href="~/lib/bootstrap/css/bootstrap.min.css"
          asp-append-version="true"
          asp-fallback-test-class="sr-only"
          asp-fallback-test-property="position"
          asp-fallback-test-value="absolute"
          crossorigin="anonymous"
          integrity="sha512-GQGU0fMMi238uA+a/bdWJfpUGKUkBdgfFdgBm72SUQ6BeyWjoY/ton0tEjH+OSH9iP4Dfh+7HM0I9f5eR0L/4w==" />
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.4/css/all.min.css"
          asp-fallback-href="~/lib/font-awesome/css/all.min.css"
          asp-append-version="true"
          asp-fallback-test-class="fab"
          asp-fallback-test-property="display"
          asp-fallback-test-value="inline-block"
          crossorigin="anonymous"
          integrity="sha512-1ycn6IcaQQ40/MKBW2W4Rhis/DbILU74C1vSrLJxCq57o941Ym01SwNsOMqvEBFlcgUa6xLiPY/NS5R+E6ztJQ==" />
</environment>
```

一个重要的注意事项，特别是如果你在 Windows 上进行开发/部署，完整性检查同时适用于 CDN 文件和本地文件。如果你的本地文件更改了行尾，那么本地文件的哈希值将与完整性属性中的哈希值不匹配，资源将被阻止。可以通过在 `link` 标签助手中添加 `asp-suppress-fallback-integrity="true"` 来不对回退文件进行完整性检查来解决此问题：

```
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/bootstrap/5.1.3/css/bootstrap.min.css"
      asp-fallback-href="~/lib/bootstrap/css/bootstrap.min.css"
      asp-append-version="true"
      asp-fallback-test-class="sr-only"
      asp-fallback-test-property="position"
      asp-fallback-test-value="absolute"
      asp-suppress-fallback-integrity="true"
      crossorigin="anonymous"
      integrity="sha512-GQGU0fMMi238uA+a/bdWJfpUGKUkBdgfFdgBm72SUQ6BeyWjoY/ton0tEjH+OSH9iP4Dfh+7HM0I9f5eR0L/4w==" />
```

```
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.4/css/all.min.css"
      asp-fallback-href="~/lib/font-awesome/css/all.min.css"
      asp-append-version="true"
      asp-fallback-test-class="fab"
      asp-fallback-test-property="display"
      asp-fallback-test-value="inline-block"
      asp-suppress-fallback-integrity="true"
      crossorigin="anonymous"
      integrity="sha512-1ycn6IcaQQ40/MKBW2W4Rhis/DbILU74C1vSrLJxCq57o941Ym01SwNsOMqvEBFlcgUa6xLiPY/NS5R+E6ztJQ==" />
```

> **注意：** 如果你决定跳过对本地文件的完整性检查，请确保有其他检查措施来验证本地文件确实是正确的文件，并且没有被篡改或攻击。

## 脚本标签助手

`<script>` 标签助手与 `<link>` 标签助手类似，具有缓存破坏和 CDN 回退设置。`asp-append-version` 属性对脚本的作用与对链接样式表的作用相同。`asp-fallback-*` 属性也用于 CDN 文件源。`asp-fallback-test` 仅检查 JavaScript 的真值，如果检查失败，则从回退源加载文件。

更新 `_JavaScriptFiles.cshtml` 分部视图，以使用缓存破坏和 CDN 回退功能。



`capabilities`（注意 `site.js` 脚本标签已经包含 `asp-append-version` 属性）：

```html
<environment include="Development">
    <script src="~/lib/jquery/jquery.js" asp-append-version="true"></script>
    <script src="~/lib/bootstrap/js/bootstrap.bundle.js" asp-append-version="true"></script>
</environment>

<environment exclude="Development">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.6.0/jquery.min.js"
            asp-append-version="true"
            asp-fallback-src="~/lib/jquery/jquery.min.js"
            asp-fallback-test="window.jQuery"
            asp-suppress-fallback-integrity="true"
            crossorigin="anonymous"
            integrity="sha512-894YE6QWD5I59HgZOGReFYm4dnWc1Qt5NtvYSaNcOP+u1T9qYdvdihz0PPSiiq n/+/3e7Jo4EaG7TubfWGUrMQ==">
    </script>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/js/bootstrap.bundle.min.js"
            asp-append-version="true"
            asp-fallback-src="~/lib/bootstrap/js/bootstrap.bundle.min.js"
            asp-fallback-test="window.jQuery && window.jQuery.fn && window.jQuery.fn.modal"
            asp-suppress-fallback-integrity="true"
            crossorigin="anonymous"
            integrity="sha384-ka7Sk0Gln4gmtz2MlQnikT1wXgYsOg+OMhuP+IlRH9sENBO0LRn5q+8nbTov4+1p">
    </script>
</environment>

<script src="~/js/site.js" asp-append-version="true"></script>
```

`_ValidationScriptsPartial.cshtml` 需要使用 `<environment>` 和 `<script>` 标签帮助程序进行更新。

```html
<environment include="Development">
    <script src="~/lib/jquery/dist/jquery.js" asp-append-version="true"></script>
    <script src="~/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.js" asp-append-version="true"></script>
</environment>

<environment exclude="Development">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery-validate/1.19.3/jquery.validate.min.js"
            asp-fallback-src="~/lib/jquery-validation/jquery.validate.min.js"
            asp-fallback-test="window.jQuery && window.jQuery.validator"
            asp-append-version="true"
            crossorigin="anonymous"
            integrity="sha512-37T7leoNS06R80c8Ulq7cdCDU5MNQBwlYoy1TX/ WUsLFC2eYNqtKlV0QjH7r8JpG/S0GUMZwebnVFLPd6SU5yg==">
    </script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery-validation-unobtrusive/3.2.12/jquery.validate.unobtrusive.min.js"
            asp-fallback-src="~/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.min.js"
            asp-fallback-test="window.jQuery && window.jQuery.validator && window.jQuery.validator.unobtrusive"
            asp-append-version="true"
            crossorigin="anonymous"
            integrity="sha512-o6XqxgrUsKmchwy9G5VRNWSSxTS4Urr4loO6/0hYdpWmFUfHqGzawGxeQGMDqY zxjY9sbktPbNlkIQJWagVZQg==">
    </script>
</environment>
```

## 图像标签帮助程序

图像标签帮助程序提供了 `asp-append-version` 属性，其工作方式与链接和脚本标签帮助程序中描述的一致。

## 自定义标签帮助程序

与内置的标签帮助程序一样，可以开发自定义标签帮助程序来帮助塑造 HTML 标签或创建自定义标签。在构建基于 CRUD 的用户界面时，每个屏幕通常都有一组链接，用于导航到应用程序中的其他屏幕。例如，详情页面包含编辑、删除和返回列表的链接。对于 `AutoLot.Mvc`，自定义标签帮助程序将替换用于在 Car CRUD 屏幕之间导航的 HTML，从而减少重复代码并提供一致的外观和感觉。

### 设置基础

自定义标签帮助程序使用 `UrlHelperFactory` 和 `IActionContextAccessor` 基于路由创建链接。

### 更新 Program.cs

为了从非控制器派生的类创建 `UrlFactory` 的实例，必须将 `IActionContextAccessor` 添加到服务集合中。在 `Program.cs` 中调用以下行，将 `IActionContextAccessor` 添加到服务集合中：

```csharp
builder.Services.TryAddSingleton<IActionContextAccessor, ActionContextAccessor>();
```

### 创建基类



# 在 `AutoLot.Mvc` 项目的根目录下创建一个名为 `TagHelpers` 的新文件夹

在此文件夹中，创建一个名为 `Base` 的新文件夹，并在该文件夹中创建一个名为 `ItemLinkTagHelperBase.cs` 的类，将该类设为公共抽象类，并继承自 `TagHelper`：

```csharp
namespace AutoLot.Mvc.TagHelpers.Base;

public abstract class ItemLinkTagHelperBase : TagHelper
{

}
```

添加一个构造函数，该函数接收 `IActionContextAccessor` 和 `IUrlHelperFactory` 的实例。使用 `UrlHelperFactory` 和 `ActionContextAccessor` 创建一个 `IUrlHelper` 实例，并将其存储在类级变量中。代码如下所示：

```csharp
protected readonly IUrlHelper UrlHelper;

protected ItemLinkTagHelperBase(IActionContextAccessor contextAccessor, IUrlHelperFactory urlHelperFactory)
{
    UrlHelper = urlHelperFactory.GetUrlHelper(contextAccessor.ActionContext);
}
```

在构造函数中，使用 `contextAccessor` 实例获取当前控制器，并将其赋值给一个类级字段：

```csharp
protected readonly IUrlHelper UrlHelper;
private readonly string _controllerName;

protected ItemLinkTagHelperBase(IActionContextAccessor contextAccessor, IUrlHelperFactory urlHelperFactory)
{
    UrlHelper = urlHelperFactory.GetUrlHelper(contextAccessor.ActionContext);
    _controllerName = contextAccessor.ActionContext.ActionDescriptor.RouteValues["controller"];
}
```

添加一个受保护的属性，以便派生类可以指定路由的操作名称：

```csharp
protected string ActionName { get; set; }
```

添加一个公共属性来保存项目的 `Id`，如下所示：

```csharp
public int? ItemId { get; set; }
```

自定义标签帮助器上的公共属性会作为 HTML 属性暴露在标签上。命名约定是将属性名称转换为小写连字符式命名（lower-kabob-casing）。这意味着每个大写字母都变为小写，并且在每个变为小写的字母前插入连字符（`-`）（第一个字母除外）。这会将 `ItemId` 转换为 `item-id`（就像烤肉串上的单词一样）。

当调用标签帮助器时，会调用 `Process()` 方法。`Process()` 方法接受两个参数：`TagHelperContext` 和 `TagHelperOutput`。`TagHelperContext` 用于获取标签上的任何其他属性以及一个对象字典，该字典用于与针对子元素的其他标签帮助器通信。`TagHelperOutput` 用于创建渲染后的输出。

由于这是一个基类，我们将添加一个名为 `BuildContent()` 的方法，派生类可以从 `Process()` 方法中调用它。添加以下方法和代码：

```csharp
protected void BuildContent(
    TagHelperOutput output, string cssClassName, string displayText, string fontAwesomeName)
{
    output.TagName = "a"; // 将 <item-> 标签替换为 <a> 标签
    var target = (ItemId.HasValue)
        ? UrlHelper.Action(ActionName, _controllerName, new {id = ItemId})
        : UrlHelper.Action(ActionName, _controllerName);
    output.Attributes.SetAttribute("href", target);
    output.Attributes.Add("class", cssClassName);
    output.Content.AppendHtml($@"{displayText} <i class=""fas fa-{fontAwesomeName}""></i>");
}
```

第一行将标签从标记中使用的标签更改为锚点标签。接下来使用 `UrlAction.Action()` 静态方法生成路由，如果存在路由参数则包含该参数。接下来的两行将锚点标签的 `HREF` 设置为生成的路由，并添加 CSS 类名。最后一行添加显示文本和一个 Font Awesome 字体作为向用户显示的文本。

作为最后一步，将以下全局 using 语句添加到 `GlobalUsings.cs` 文件中：

```csharp
global using AutoLot.Mvc.TagHelpers.Base;
```

## 项目详情标签帮助器

在 `TagHelpers` 文件夹中创建一个名为 `ItemDetailsTagHelper.cs` 的新类。将该类设为公共类，并继承自 `ItemLinkTagHelperBase`。

```csharp
namespace AutoLot.Mvc.TagHelpers;

public class ItemDetailsTagHelper : ItemLinkTagHelperBase
{

}
```

添加一个构造函数来接收所需的对象实例，并将它们传递给基类。构造函数还需要赋值 `ActionName`：

```csharp
public ItemDetailsTagHelper(
```



```csharp
IActionContextAccessor contextAccessor,
IUrlHelperFactory urlHelperFactory)
: base(contextAccessor, urlHelperFactory)
{
    ActionName = nameof(CarsController.DetailsAsync).RemoveAsyncSuffix();
}
```

关于在 `nameof()` 方法中使用的控制器名称，请注意：该方法返回的是方法名称（`DetailsAsync`），而控制器名称不会被输出。对于这些自定义标签帮助器，基类需要知道操作方法名称，并且所有基本的 CRUD 操作都在基控制器上。然而，对泛型 `BaseCrudController` 使用 `nameof()` 会有些混乱，因此我们替换了 `BaseCrudController` 的一个实现来使用 `nameof()` 方法。

重写 `Process()` 方法，调用基类中的 `BuildContent()` 方法。

```csharp
public override void Process(TagHelperContext context, TagHelperOutput output)
{
    BuildContent(output, "text-info", "Details", "info-circle");
}
```

这将使用 CSS 类 `text-info`、文本 "Details" 以及 Font Awesome 信息图标创建一个详情链接：

```html
<a asp-action="Details" asp-route-id="5" class="text-info">Details <i class="fas fa-info-circle"></i></a>
```

调用标签帮助器时，`TagHelper` 后缀会被移除，类名的剩余部分会转换为小写短横线命名。在本例中，HTML 标签为 `<item-details>`。`asp-route-id` 的值来自标签帮助器上的 `item-id` 属性：

```html
<item-details item-id="@item.Id"></item-details>
```

## Item Delete 标签帮助器

在 `TagHelpers` 文件夹中创建一个名为 `ItemDeleteTagHelper.cs` 的新类。将该类设为公共类，并继承自 `ItemLinkTagHelperBase`。添加构造函数以接收所需的对象实例，并使用 `DeleteAsync()` 方法名称设置 `ActionName`：

```csharp
public ItemDeleteTagHelper(
    IActionContextAccessor contextAccessor,
    IUrlHelperFactory urlHelperFactory)
    : base(contextAccessor, urlHelperFactory)
{
    ActionName = nameof(CarsController.DeleteAsync).RemoveAsyncSuffix();
}
```

重写 `Process()` 方法，调用基类中的 `BuildContent()` 方法。

```csharp
public override void Process(TagHelperContext context, TagHelperOutput output)
{
    BuildContent(output, "text-danger", "Delete", "trash");
}
```

这将使用 Font Awesome 垃圾桶图标创建一个删除链接。

```html
<a asp-action="Delete" asp-route-id="5" class="text-danger">Delete <i class="fas fa-trash"></i></a>
```

`asp-route-id` 的值来自标签帮助器上的 `item-id` 属性：

```html
<item-delete item-id="@item.Id"></item-delete>
```

## Item Edit 标签帮助器

在 `TagHelpers` 文件夹中创建一个名为 `ItemEditTagHelper.cs` 的新类。将该类设为公共类，继承自 `ItemLinkTagHelperBase`，并添加构造函数，将 `Edit` 赋值为 `ActionName`：

```csharp
namespace AutoLot.Mvc.TagHelpers;

public class ItemEditTagHelper : ItemLinkTagHelperBase
{
    public ItemEditTagHelper(
        IActionContextAccessor contextAccessor,
        IUrlHelperFactory urlHelperFactory)
        : base(contextAccessor, urlHelperFactory)
    {
        ActionName = nameof(CarsController.EditAsync).RemoveAsyncSuffix();
    }
}
```

重写 `Process()` 方法，调用基类中的 `BuildContent()` 方法。

```csharp
public override void Process(TagHelperContext context, TagHelperOutput output)
{
    BuildContent(output, "text-warning", "Edit", "edit");
}
```

这将使用 Font Awesome 铅笔图标创建一个编辑链接：

```html
<a asp-action="Edit" asp-route-id="5" class="text-warning">Edit <i class="fas fa-edit"></i></a>
```

`asp-route-id` 的值来自标签帮助器上的 `item-id` 属性：

```html
<item-edit item-id="@item.Id"></item-edit>
```

## Item Create 标签帮助器

在 `TagHelpers` 文件夹中创建一个名为 `ItemCreateTagHelper.cs` 的新类。将该类设为公共类，继承自 `ItemLinkTagHelperBase`，并添加构造函数，将 `"Create"` 赋值为 `ActionName`：

```csharp
namespace AutoLot.Mvc.TagHelpers;

public class ItemCreateTagHelper : ItemLinkTagHelperBase
{
    public ItemCreateTagHelper(
        IActionContextAccessor contextAccessor,
        IUrlHelperFactory urlHelperFactory)
        : base(contextAccessor, urlHelperFactory)
    {
        ActionName = nameof(CarsController.CreateAsync).RemoveAsyncSuffix();
    }
}
```



# 重写 `Process()` 方法，调用基类中的 `BuildContent()` 方法。

```
public override void Process(TagHelperContext context, TagHelperOutput output)
{
    BuildContent(output,"text-success","Create New","plus");
}
```

这将使用 Font Awesome 的加号图标创建“新建”链接：

`<a asp-action="Create" class="text-warning">新建 <I class="fas fa-plus"></i></a>`

“新建”操作没有路由参数：

`<item-create></item-create>`

## 列表项标签助手

在 `TagHelpers` 文件夹中创建一个名为 `ItemListTagHelper.cs` 的新类。将类设为公开，继承自 `ItemLinkTagHelperBase`，并添加将 `"List"` 赋值为 `ActionName` 的构造函数：

```
namespace AutoLot.Mvc.TagHelpers;

public class ItemListTagHelper : ItemLinkTagHelperBase
{
    public ItemListTagHelper(
        IActionContextAccessor contextAccessor,
        IUrlHelperFactory urlHelperFactory)
        : base(contextAccessor, urlHelperFactory)
    {
        ActionName = nameof(CarsController.IndexAsync).RemoveAsyncSuffix();
    }
}
```

重写 `Process()` 方法，调用基类中的 `BuildContent()` 方法。

```
public override void Process(TagHelperContext context, TagHelperOutput output)
{
    BuildContent(output,"text-default","Back to List","list");
}
```

这将使用 Font Awesome 的加号图标创建“索引”链接：

`<a asp-action="Index" class="text-default">返回列表 <i class="fas fa-list"></i></a>`

“新建”操作没有路由参数：

`<item-list></item-list>`

## 使自定义标签助手可见

要使自定义标签助手可见，必须对任何使用这些标签助手的视图执行 `@addTagHelper` 命令，或者将其添加到 `_ViewImports.cshtml` 文件中。打开 `Views` 文件夹根目录下的 `_ViewImports.cshtml` 文件，并添加以下行：

`@addTagHelper *, AutoLot.Mvc`

## HTML 助手

虽然标签助手已经取代了 ASP.NET MVC 中使用的许多 HTML 助手，但仍有一些没有对应的标签助手。表 33-5 列出了一些仍然常用的 HTML 助手（本章也会用到）。

**表 33-5.** 常用的 HTML 助手

| HTML 助手 | 用途 |
|---|---|
| `Html.DisplayFor()` | 显示由表达式定义的对象 |
| `Html.DisplayForModel()` | 使用默认模板或自定义模板显示模型 |
| `Html.DisplayNameFor()` | 获取显示名称（如果存在），否则获取属性名称 |
| `Html.EditorFor()` | 显示由表达式定义的对象的编辑器 |
| `Html.EditorForModel()` | 使用默认模板或自定义模板显示模型的编辑器 |

### `DisplayFor` HTML 助手

`DisplayFor()` 助手显示由表达式定义的对象。如果存在针对所显示类型的显示模板，则会使用该模板来生成该项的 HTML。例如，在 `RazorSyntax` 视图中，可以使用以下代码显示视图的 Car 的 Make 信息：

`@Html.DisplayFor(x=>x.MakeNavigation);`

由于没有可访问的 `Make` 类的自定义模板（位于当前控制器目录的 `DisplayTemplates` 文件夹或 `Shared` 目录中），视图引擎会使用反射来生成以下 HTML：

```
<div class="display-label">名称</div>
<div class="display-label">宝马</div>
<div class="display-label">Id</div>
<div class="display-label">5</div>
```

如果存在一个名为 `Make.cshtml` 的视图并且可访问，则会使用该视图来渲染 HTML（请记住，模板名称查找基于对象的类型，而不是其属性名称）。

如果存在一个名为 `ShowMake.cshtml` 的视图（例如），则可以通过以下调用使用它来渲染对象：

`@Html.DisplayFor(x=>x.MakeNavigation, "ShowMake");`

如果未指定模板，并且没有针对类名的模板，则会使用反射来生成用于显示的 HTML。

### `DisplayForModel` HTML 助手

`DisplayForModel()` 助手显示视图的模型。如果存在针对所显示类型的显示模板，则会使用该模板来生成该项的 HTML。将以下内容添加到 `RazorSyntax` 视图的底部：

`@Html.DisplayForModel();`

与 `DisplayFor()` 助手一样，如果存在以该类型命名的显示模板，则会使用它。有一个 `Car.cshtml` 显示模板，但它位于 `Cars` 目录结构中，而不是 `RazorSyntax` 视图所在的 `Home` 目录结构中。要从另一个目录结构使用模板，您不仅需要指定视图的名称，还需要指定完整路径和文件扩展名：

`@Html.DisplayForModel("../Cars/DisplayTemplates/Car.cshtml")`

也可以使用命名模板。例如，要使用 `CarWithColors.html` 显示模板显示 Car，请使用以下调用（假设模板位于同一目录结构或 `Shared` 目录中）：

`@Html.DisplayForModel("CarWithColors");`

### `EditorFor` 和 `EditorForModel` HTML 助手

`EditorFor()` 和 `EditorForModel()` 助手的功能与其对应的显示助手相同。区别在于，模板在 `EditorTemplates` 目录中搜索，并且显示的是 HTML 编辑器，而不是对象的只读表示形式。

## Car 视图

本节将完成存根视图，并为 `CarsController` 添加其余视图。如果您将 `appsettings.Development.json` 中的 `RebuildDatabase` 标志设置为 `true`，那么您在测试这些视图时所做的任何更改都将在下次启动应用程序时重置。

### Car 列表分部视图

索引页面有两个可用视图。一个显示所有汽车库存，另一个按制造商显示汽车列表。由于用户界面相同，列表将使用分部视图进行渲染。

在 `Views\Cars` 目录下创建一个名为 `Partials` 的新目录。在此目录中，添加一个名为 `_CarListPartial.cshtml` 的新视图，并清除现有代码。将类型设置为 `IEnumerable<Car>`（无需完全限定，因为我们已经将 `AutoLot.Models.Entities` 命名空间添加到了 `_ViewImports.cshtml` 文件中）。

`@model IEnumerable< Car>`

接下来，添加一个 Razor 代码块，其中包含一组布尔变量，指示是否应显示制造商。当此分部视图用于整个库存列表时，应显示制造商。当它仅显示单个制造商时，应隐藏制造商字段。

```
@{
    var showMake = true;
    if (bool.TryParse(ViewBag.ByMake?.ToString(), out bool byMake))
    {
        showMake = !byMake;
    }
}
```

下一个标记使用 `ItemCreateTagHelper` 创建一个指向 Create HTTP Get 方法的链接。提醒一下，使用自定义标签助手时，名称采用小写短横线命名法。这意味着 `TagHelper` 后缀被删除，然后每个 Pascal 大小写的单词被转换为小写并用连字符分隔：

```
<p>
    <item-create></item-create>
</p>
```

在表头中，使用 Razor HTML 助手获取每个属性的 `DisplayName`。`DisplayName` 将选择 `Display` 或 `DisplayName` 属性的值，如果两者都未设置，则使用属性名称。本节使用 Razor 代码块根据之前设置的视图级变量显示制造商信息。

```
<table class="table">
    <thead>
        <tr>
            @if (showMake)
            {
                <th>@Html.DisplayNameFor(model => model.MakeId)</th>
            }
            <th>@Html.DisplayNameFor(model => model.Color)</th>
            <th>@Html.DisplayNameFor(model => model.PetName)</th>
            <th>@Html.DisplayNameFor(model => model.Price)</th>
            <th>@Html.DisplayNameFor(model => model.DateBuilt)</th>
            <th>@Html.DisplayNameFor(model => model.IsDrivable)</th>
            <th></th>
        </tr>
    </thead>
```

最后一部分循环遍历记录，并使用 `DisplayFor` Razor HTML 助手显示表格记录。此助手将查找与类型匹配的 `DisplayTemplate` 模板名称。



##### 排版后的内容

该属性如果未找到，将以默认方式创建标记。例如，`DateBuilt` 属性将使用本章前面创建的 `DateTime.cshtml` 显示模板。

此代码块还使用了 `item-edit`、`item-details` 和 `item-delete` 自定义标签帮助程序。提醒一下，当向自定义标签帮助程序的公共属性传递值时，属性名称会转换为小写短横线命名法，并作为属性添加到标签中。

```html
<tbody>
    @foreach (var item in Model)
    {
        <tr>
            @if (showMake)
            {
                <td>@Html.DisplayFor(modelItem => item.MakeNavigation.Name)</td>
            }
            <td>@Html.DisplayFor(modelItem => item.Color) </td>
            <td>@Html.DisplayFor(modelItem => item.PetName)</td>
            <td>@Html.DisplayFor(modelItem => item.Price)</td>
            <td>@Html.DisplayFor(modelItem => item.DateBuilt)</td>
            <td>@Html.DisplayFor(modelItem => item.IsDrivable)</td>
            <td>
                <item-edit item-id="@item.Id"></item-edit> |
                <item-details item-id="@item.Id"></item-details> |
                <item-delete item-id="@item.Id"></item-delete>
            </td>
        </tr>
    }
</tbody>
</table>
```

![](img/index-1560_1.png)

## 第 33 章 ■ 使用 MVC 的 Web 应用程序

### Index 视图

有了 `_CarListPartial` 分部视图后，Index 视图变得非常简洁，这展示了使用分部视图来减少重复标记的好处。在 `Views\Cars` 目录中创建一个名为 `Index.cshtml` 的新视图。清除所有生成的代码并添加以下内容：

```html
@model IEnumerable<Car>

@{
    ViewData["Title"] = "Index";
}

<h1>车辆库存</h1>

<partial name="Partials/_CarListPartial" model="@Model"/>
```

分部视图 `_CarListPartial` 被调用时，会通过 `model` 属性传入包含视图的模型值（`IEnumerable<Car>`）。这将分部视图的模型设置为传递给 `<partial>` 标签帮助程序的对象。回想一下，`BaseCrudController` 的 `Index()` 操作方法会返回该类型的所有记录。

要查看此视图的实际效果，请运行应用程序并导航到 `https://localhost:5001/Cars/Index`，您将看到如图 33-4 所示的列表。

***图 33-4.** 汽车库存页面*

### ByMake 视图

ByMake 视图与 Index 视图类似，但设置分部视图不显示制造商信息，仅在页面标题中显示。在 `Views\Cars` 目录中创建一个名为 `ByMake.cshtml` 的新视图。清除所有生成的代码并添加以下内容：

![](img/index-1561_1.png)

```html
@model IEnumerable<Car>

@{
    ViewData["Title"] = "Index";
}

<h1>@ViewBag.MakeName 的车辆库存</h1>

@{
    var mode = new ViewDataDictionary(ViewData) {{"ByMake", true}};
}

<partial name="Partials/_CarListPartial" model="Model" view-data="@mode"/>
```

这里有两个明显的区别。首先，它创建了一个新的 `ViewDataDictionary`，其中包含来自 `ViewBag` 的 `ByMake` 属性。然后，这个字典与模型一起被传递到分部视图中，两者都会被 `_CarListPartial` 视图使用。

现在您已经创建了 Index 视图，运行应用程序并导航到 `https://localhost:5001/Cars/ByMake/5/BMW`，您将看到如图 33-5 所示的列表。

***图 33-5.** 特定制造商的车辆库存*

### Details 视图

在 `Views\Cars` 目录中创建一个名为 `Details.cshtml` 的新视图。清除所有生成的代码并添加以下内容：

```html
@model Car

@{
    ViewData["Title"] = "Details";
}

<h1>@Model.PetName 的详细信息</h1>

@Html.DisplayForModel()

<div>
    <item-edit item-id="@Model.Id"></item-edit>
    <item-delete item-id="@Model.Id"></item-delete>
    <item-list></item-list>
</div>
```

![](img/index-1562_1.png)

`@Html.DisplayForModel()` 使用本节前面构建的显示模板（`Car.cshtml`）来显示汽车详细信息。运行应用程序并导航到 `https://localhost:5001/Cars/Details/5`，您将看到如图 33-6 所示的屏幕。

***图 33-6.** 特定汽车的详细信息*

`@Html.DisplayForModel()` 这一行可以替换为 `@Html.DisplayForModel("CarWithColors")`，以显示在显示中使用颜色的模板。

### Create 视图



# 创建视图

`Create` 视图之前已经启动。以下是该完整视图的代码清单：

```
@model Car

@{
    ViewData["Title"] = "Create";
}

<h1>创建新车</h1>

<hr/>

<form asp-controller="Cars" asp-action="Create">
    <div class="row">
        <div class="col-md-4">
            <div asp-validation-summary="ModelOnly" class="text-danger"></div>

            @Html.EditorForModel()
        </div>
    </div>
    <div class="d-flex flex-row mt-3">
        <button type="submit" class="btn btn-success">创建 <i class="fas fa-plus"></i></button>
        &nbsp;&nbsp;|&nbsp;&nbsp;
        <item-list></item-list>
    </div>
</form>

@section Scripts {
    <partial name="_ValidationScriptsPartial" />
}
```

`@Html.EditorForModel()` 方法使用本节前面构建的编辑器模板（`Car.cshtml`）来显示 `Car` 的编辑界面。

此视图还在 `Scripts` 部分引入了 `_ValidationScriptsPartial`。回想一下，在布局中，该部分位于*加载* jQuery *之后*。这种 sections 模式有助于确保在加载该部分内容之前，已加载正确的依赖项。

创建表单可在 `/Cars/Create` 查看，如图 33-7 所示。

**图 33-7.** 创建视图

# 编辑视图

在 `Views\Cars` 目录中创建一个名为 `Edit.cshtml` 的新视图。清除所有生成的代码并添加以下内容：

```
@model Car

@{
    ViewData["Title"] = "Edit";
}

@if (ViewData["Error"] != null)
{
    <div class="alert alert-danger" role="alert">
        @ViewData["Error"]
    </div>
}
else
{
    <h1>编辑 @Model.PetName</h1>
    <hr />
    <form asp-area="" asp-controller="Cars" asp-action="Edit" asp-route-id="@Model.Id">
        <div class="row">
            <div class="col-md-4">
                @Html.EditorForModel()
            </div>
        </div>
        <div class="d-flex flex-row mt-3">
            <input type="hidden" asp-for="Id" />
            <input type="hidden" asp-for="TimeStamp" />
            <button type="submit" class="btn btn-primary">
                保存 <i class="fas fa-save"></i>
            </button>&nbsp;&nbsp;|&nbsp;&nbsp;
            <item-list></item-list>
        </div>
    </form>
}

@section Scripts {
    <partial name="_ValidationScriptsPartial" />
}
```

此视图检查是否有从控制器传递过来的错误，如果有，则显示一个警告并停止处理。否则，显示编辑表单。此视图也使用了 `@Html.EditorForModel()` 方法和 `_ValidationScriptsPartial`，但它还包含了 `Id` 和 `TimeStamp` 的两个隐藏输入。这些字段将随表单数据的其余部分一起提交，但不应由用户编辑。如果没有 `Id` 和 `TimeStamp`，则无法保存更新。

编辑表单可在 `/Cars/Edit/1` 查看，如图 33-8 所示。

**图 33-8.** 编辑视图

# 删除视图

在 `Views\Cars` 目录中创建一个名为 `Delete.cshtml` 的新视图。清除所有生成的代码并添加以下内容：

```
@model Car

@{
    ViewData["Title"] = "Delete";
}

@if (ViewData["Error"] != null)
{
    <div class="alert alert-danger" role="alert">
        @ViewData["Error"]
    </div>
}
else
{
    <h1>删除 @Model.PetName</h1>
    <h3>您确定要删除这辆车吗？</h3>
    <div>
        <div asp-validation-summary="All" class="text-danger"></div>

        @Html.DisplayForModel()

        <form asp-action="Delete">
            <input type="hidden" asp-for="Id"/>
            <input type="hidden" asp-for="TimeStamp"/>
            <button type="submit" class="btn btn-danger">删除 <i class="fas fa-trash"></i></button>&nbsp;&nbsp;|&nbsp;&nbsp;
            <item-list></item-list>
        </form>
    </div>
}
```

此视图也检查错误，如果发现错误则显示警告。否则，它使用 `@Html.DisplayForModel()` 方法以及 `Id` 和 `TimeStamp` 的两个隐藏输入。这些将是作为表单数据提交的唯一字段。

删除表单可在 `/Cars/Delete/5` 查看，如图 33-9 所示。

**图 33-9.** 删除视图

至此，`Car` 实体的视图和控制器部分已完成。

# 视图组件



# ASP.NET Core 中的视图组件

视图组件是 ASP.NET Core 中的另一项新功能。它们结合了分部视图和子操作的优势，用于渲染 UI 的各个部分。与分部视图类似，它们从其他视图中调用，但与单独的分部视图不同，视图组件还包含一个服务器端组件。这种组合使其非常适合实现诸如创建动态菜单（稍后将展示）、登录面板、侧边栏内容，或任何需要运行服务器端代码但不适合作为独立视图的功能。

> **注意** 经典 ASP.NET MVC 中的子操作是控制器上的操作方法，不能作为面向客户端的终结点。它们在 ASP.NET Core 中已不存在。

对于 AutoLot 项目，视图组件将根据数据库中的制造商动态创建菜单。该菜单在每个页面上都可见，因此其逻辑位置在 `_Layout.cshtml` 中。但 `_Layout.cshtml` 没有服务器端组件（与视图不同），因此应用程序中的每个操作都必须向 `_Layout.cshtml` 提供数据。这可以在控制器的 `OnActionExecuting` 事件处理程序中完成，并将记录放入 `ViewBag` 中，但这可能难以维护。服务器端功能与 UI 封装的结合使得此场景成为视图组件的完美用例。

## 服务器端代码

在 `AutoLot.Mvc` 项目的根目录中创建一个名为 `ViewComponents` 的新文件夹。将一个新的类文件 `MenuViewComponent.cs` 添加到此文件夹中。约定是使用 `ViewComponent` 后缀命名视图组件类，就像控制器一样。并且与控制器一样，在调用视图组件时会省略 `ViewComponent` 后缀。

将类更改为 `public` 并继承自 `ViewComponent`。视图组件不必继承自 `ViewComponent` 基类，但与 `Controller` 基类一样，继承自 `ViewComponent` 可以简化大部分工作。创建一个构造函数，该函数接受一个 `IMakeDataService` 接口的实例，并将其分配给一个类级别的字段。此时的代码如下所示：

```csharp
namespace AutoLot.Mvc.ViewComponents;

public class MenuViewComponent : ViewComponent
{
    private readonly IMakeDataService _dataService;

    public MenuViewComponent(IMakeDataService dataService)
    {
        _dataService = dataService;
    }
}
```

视图组件有两种可用的方法：`Invoke()` 和 `InvokeAsync()`。必须实现其中之一，并且由于 `IMakeDataService` 仅进行异步调用，因此添加 `InvokeAsync()` 方法，如下所示：

```csharp
public async Task<IViewComponentResult> InvokeAsync()
{
}
```

当从视图渲染视图组件时，会调用公共方法 `Invoke()`/`InvokeAsync()`。此方法返回一个 `IViewComponentResult`，它在概念上类似于 `PartialViewResult`，但更加精简。在 `Invoke()` 方法中，从数据服务获取制造商列表，如果成功，则使用制造商列表作为视图模型返回一个 `ViewViewComponentResult`（不，这不是笔误；它实际上是该类型的名称）。如果获取制造商记录的调用失败，则返回一个包含错误消息的 `ContentViewComponentResult`。将方法更新为以下内容：

```csharp
public async Task<IViewComponentResult> InvokeAsync()
{
    var makes = (await _dataService.GetAllAsync()).ToList();
    if (!makes.Any())
    {
        return new ContentViewComponentResult("Unable to get the makes");
    }
    return View("MenuView", makes);
}
```

来自基类 `ViewComponent` 的 `View` 辅助方法与 `Controller` 类中同名的辅助方法类似，但有几个关键区别。第一个区别是默认视图文件名是 `Default.cshtml`，而不是方法的名称。但是，与控制器视图辅助方法一样，只要将名称（不带 `.cshtml` 扩展名）传递给方法调用，视图的名称可以是任何名称。第二个区别是视图的位置**必须**是以下三个目录之一：

- `Views/<controller>/Components/<view_component_name>/<view_name>`
- `Views/Shared/Components/<view_component_name>/<view_name>`
- `Pages/Shared/Components/<view_component_name>/<view_name>`

C# 类可以位于任何位置（甚至在其他程序集中），但 `<viewname>.cshtml` 必须位于前面列出的目录之一中。

## 构建分部视图

由 `MenuViewComponent` 渲染的分部视图将遍历制造商记录，将每条记录添加为要在 Bootstrap 菜单中显示的列表项。首先将“全部”菜单项作为硬编码值添加。

在 `Views\Shared` 文件夹下创建一个名为 `Components` 的新文件夹。在此新文件夹中，再创建一个名为 `Menu` 的新文件夹。此文件夹名称必须与之前创建的视图组件类的名称匹配，减去 `ViewComponent` 后缀。在此文件夹中，创建一个名为 `MenuView.cshtml` 的分部视图。清除现有代码并添加以下标记：

```html
@model IEnumerable<Make>

<div class="dropdown-menu">
    <a class="dropdown-item text-dark" asp-area="" asp-controller="Cars" asp-action="Index">全部</a>
    @foreach (var item in Model)
    {
        <a class="dropdown-item text-dark" asp-controller="Cars" asp-action="ByMake" asp-route-makeId="@item.Id" asp-route-makeName="@item.Name">@item.Name</a>
    }
</div>
```

## 调用视图组件

视图组件通常从视图中渲染（尽管也可以从控制器操作方法中渲染）。语法很简单：`Component.Invoke(<view component name>)` 或 `@await Component.InvokeAsync(<view component name>)`。与控制器一样，在调用视图组件时必须移除 `ViewComponent` 后缀。

```csharp
@await Component.InvokeAsync("Menu") //异步版本
@Component.Invoke("Menu") //非异步版本
```

![视图组件](img/index-1569_1.png)

视图组件可以使用标记帮助程序语法进行调用。无需使用 `Component.InvokeAsync()`/`Component.Invoke()`，只需像这样调用视图组件：

```html
<vc:menu></vc:menu>
```

要使用这种调用视图组件的方法，您的应用程序必须选择使用它们。这通过添加 `@addTagHelper` 命令并指定包含视图组件的程序集名称来完成。必须将以下行添加到 `_ViewImports.cshtml` 文件中（该文件已为自定义标记帮助程序添加）：

```csharp
@addTagHelper *, AutoLot.Mvc
```

## 更新菜单

打开 `_Menu.cshtml` 分部视图，导航到映射到 `Home/Index` 操作方法的 `<li></li>` 块之后。将以下标记复制到该分部视图中：

```html
<li class="nav-item">
    <a class="nav-link text-dark" asp-area="" asp-controller="Home" asp-action="Index">首页
    <i class="fa fa-home"></i></a>
</li>
<li class="nav-item dropdown">
    <a class="nav-link dropdown-toggle text-dark" data-bs-toggle="dropdown">库存
    <i class="fa fa-car"></i></a>
    <vc:menu></vc:menu>
</li>
```

在“首页”菜单项中，我添加了 Font Awesome 的首页图标。下一行创建了一个 Bootstrap 下拉菜单，并且 `MenuViewComponent` 在该下拉菜单内渲染。

现在，当您运行应用程序时，您将看到“库存”菜单，其中列出了作为子菜单项的制造商，如图 33-10 所示。

**图 33-10.** 由 `MenuViewComponent` 提供的菜单

## 自定义验证属性

ASP.NET Core 和 EF Core 包含大量的数据注释和验证属性。



# 自定义验证属性

您可以对模型（和视图模型）应用这些属性。如您所见，这些属性提供了客户端和服务器端验证。当启用客户端验证时，数据在请求发送到服务器之前进行检查，并与验证标签助手配合，向用户报告错误。如果禁用了 JavaScript（或未加载 jQuery Validation 和 jQuery Validation Unobtrusive 库），则会执行服务器端验证，并更新`ModelState`。如您所见，如果`ModelState`无效，操作方法会将数据和错误返回给视图，产生与客户端验证相同的效果。

有时内置验证不够用，需要自定义验证来满足业务需求。虽然您可以在每次需要时编写自定义 C# 代码（用于服务器端验证）和 JavaScript（用于客户端验证），但这可能会导致大量重复代码。更好的做法是将验证代码封装到可重用的组件中，以数据注解属性的形式添加到模型上。

对于 AutoLot，我们需要两个自定义验证属性。第一个要求值大于零，第二个要求模型上的值小于或等于另一个属性。

## 准备工作

在构建验证属性之前，我们需要创建视图、视图模型和操作方法。

###### 视图模型

常见的做法是，在将商品添加到购物车之前，验证所选商品数量大于零且小于或等于可用数量。基于此，在`AutoLot.Services`项目的`ViewModels`文件夹中创建一个名为`AddToCartViewModel`的新类：

```csharp
namespace AutoLot.Services.ViewModels;

public class AddToCartViewModel
{
    public int Id { get; set; }
    public int StockQuantity { get; set; }
    public int ItemId { get; set; }
    public int Quantity { get; set; }
}
```

在`AutoLot.Services`项目的`GlobalUsings.cs`文件中添加以下全局 using 语句：

```csharp
global using System.ComponentModel;
global using System.ComponentModel.DataAnnotations;
global using System.Reflection;
```

###### 视图

在`AutoLot.Mvc`项目的`Views\Home`文件夹中添加一个名为`Validation.cshtml`的新空白 Razor 视图。清除脚手架注释并将标记更新为以下内容：

```html
@model AddToCartViewModel
@{
    ViewData["Title"] = "Validation";
}
<h1>Validation</h1>
<h4>Add To Cart</h4>
<hr />
<div class="row">
    <div class="col-md-4">
        <form asp-action="Validation">
            <div asp-validation-summary="ModelOnly" class="text-danger"></div>
            <div>
                <label asp-for="Id" class="col-form-label"></label>
                <input asp-for="Id" class="form-control" />
                <span asp-validation-for="Id" class="text-danger"></span>
            </div>
            <div>
                <label asp-for="StockQuantity" class="col-form-label"></label>
                <input asp-for="StockQuantity" class="form-control" />
                <span asp-validation-for="StockQuantity" class="text-danger"></span>
            </div>
            <div>
                <label asp-for="ItemId" class="col-form-label"></label>
                <input asp-for="ItemId" class="form-control" />
                <span asp-validation-for="ItemId" class="text-danger"></span>
            </div>
            <div>
                <label asp-for="Quantity" class="col-form-label"></label>
                <input asp-for="Quantity" class="form-control" />
                <span asp-validation-for="Quantity" class="text-danger"></span>
            </div>
            <div style="margin-top:5px">
                <input type="submit" value="Save" class="btn btn-primary" />
            </div>
        </form>
    </div>
</div>
@section Scripts {
    @{await Html.RenderPartialAsync("_ValidationScriptsPartial");}
}
```

### 验证操作方法

此示例的服务器端代码非常简单：一个 HTTP GET 方法返回带有新视图模型实例的视图，以及一个 HTTP POST 方法验证从用户接收的数据。在`HomeController`中添加以下操作方法：

```csharp
[HttpGet]
public IActionResult Validation()
{
    var vm = new AddToCartViewModel
    {
        Id = 1,
        ItemId = 1,
```



```csharp
StockQuantity = 2,
Quantity = 0
};
return View(vm);
}

[HttpPost]
public IActionResult Validation(AddToCartViewModel viewModel)
{
    if (!ModelState.IsValid)
    {
        return View(viewModel);
    }
    return RedirectToAction(nameof(Validation));
}
```

## 验证菜单项

在添加验证属性之前的最后一步是添加一个菜单项，用于导航到`Validation`视图。在菜单列表末尾（在闭合的`</ul>`标签之前）添加以下内容：

```html
<li class="nav-item">
    <a class="nav-link text-dark" asp-area="" asp-controller="Home" asp-action="Validation"
       title="Validation Example">Validation<i class="fas fa-check"></i></a>
</li>
```

## 服务器端验证

尽管大多数现代网站要求启用 JavaScript，但最佳实践仍是为所有自定义验证属性添加服务器端验证。

### `MustBeGreaterThanZero` 验证属性

在`AutoLot.Services`项目中添加一个名为`Validation`的新目录，并在该目录中添加一个名为`MustBeGreaterThanZeroAttribute`的新类。将类设为公开，并继承自`ValidationAttribute`，同时将该属性配置为仅适用于属性：

```csharp
namespace AutoLot.Services.Validation;

[AttributeUsage(AttributeTargets.Property)]
public class MustBeGreaterThanZeroAttribute : ValidationAttribute
{
    //实现代码在此处
}
```

验证属性具有内置消息，但也支持使用自定义消息。自定义验证属性也应遵循此模式。添加构造函数：一个提供默认消息，另一个允许自定义消息。然后将错误消息传递给基类构造函数，并赋值给受保护的`ErrorMessageString`属性：

```csharp
public MustBeGreaterThanZeroAttribute() : this("{0} must be greater than 0")
{
}

public MustBeGreaterThanZeroAttribute(string errorMessage) : base(errorMessage)
{
}
```

注意默认消息中的格式字符串。基类的`FormatMessage()`方法会使用此字符串，该方法需要被重写：

```csharp
public override string FormatErrorMessage(string name)
{
    return string.Format(ErrorMessageString, name);
}
```

服务器端验证通过虚拟基方法`IsValid()`执行。如果该方法返回`ValidationResult.Success`，则属性被视为有效。如果返回包含消息的`ValidationResult`，则该消息会被添加到`ModelState`中，并且属性被标记为无效。此逻辑的检查非常简单：如果属性的值（作为对象传入）为 null、不是`int`类型，或者小于等于零，则验证失败。否则，返回`ValidationResult.Success`。注意，`ValidationContext`实例提供了`DisplayName`属性，如果配置了`DisplayName`或`Display(Name="")`值，该属性会返回相应的值。

```csharp
protected override ValidationResult IsValid(object value, ValidationContext validationContext)
{
    if (!int.TryParse(value.ToString(), out int result))
    {
        return new ValidationResult(FormatErrorMessage(validationContext.DisplayName));
    }

    return result > 0
        ? ValidationResult.Success
        : new ValidationResult(FormatErrorMessage(validationContext.DisplayName));
}
```

在`GlobalUsings.cs`文件中添加以下 using 语句：

```csharp
global using AutoLot.Services.Validation;
```

接下来，将属性添加到视图模型中（注意，`Attribute`后缀被省略）：

```csharp
[MustBeGreaterThanZero]
public int Quantity { get; set; }
```

完成上述设置后，运行应用程序，导航到`Validation`页面，然后点击**保存**（将`Quantity`设置为零或负数），你将看到如图 33-11 所示的验证消息。

**图 33-11.** 数量为零时的自定义验证消息

如果你清空`Quantity`字段中的所有值并点击**保存**，你将看到一条消息，提示该值是必需的。这是因为该属性被定义为`int`类型，而非可空类型`int?`。

### `MustNotBeGreaterThan` 验证属性



# 自定义验证属性

此自定义属性将正在验证的属性与模型上的另一个属性进行比较。在`Validation`目录中添加一个名为`MustNotBeGreaterThanAttribute`的新类。将该类设为`public`并继承自`ValidationAttribute`。此属性可以多次添加到同一属性上，因此需要配置为允许多次使用：

```csharp
namespace AutoLot.Services.Validation;

[AttributeUsage(AttributeTargets.Property, AllowMultiple = true)]
public class MustNotBeGreaterThanAttribute : ValidationAttribute
{
    //implementation goes here
}
```

该属性需要知道用于比较的另一个属性，并且验证消息必须引用另一个属性才能对用户有意义。此外，另一个属性可能具有绑定前缀。这对于客户端验证是必要的。创建一个提供默认消息和前缀的构造函数，以及另一个允许自定义消息和可选前缀的构造函数。将另一个属性名称和前缀赋值给类级别字段：

```csharp
readonly string _otherPropertyName;
readonly string _prefix;

public MustNotBeGreaterThanAttribute(string otherPropertyName, string prefix = "")
    : this(otherPropertyName, "{0} must not be greater than {1}", prefix)
{
}

public MustNotBeGreaterThanAttribute(string otherPropertyName, string errorMessage, string prefix = "")
    : base(errorMessage)
{
    _otherPropertyName = otherPropertyName;
    _prefix = prefix;
}
```

`MustBeGreaterThanZero`属性展示了如何从`ValidationContext`获取目标属性的显示名称。要获取另一个属性的显示名称，必须使用反射。创建一个名为`SetOtherPropertyName()`的方法，该方法从`Display`或`DisplayName`属性中检索显示名称，并将其赋值给一个类级别字段：

```csharp
string _otherPropertyDisplayName;

internal void SetOtherPropertyName(PropertyInfo otherPropertyInfo)
{
    var displayAttribute =
        otherPropertyInfo.GetCustomAttributes<DisplayAttribute>().FirstOrDefault();
    if (displayAttribute != null)
    {
        _otherPropertyDisplayName = displayAttribute.Name;
        return;
    }

    var displayNameAttribute =
        otherPropertyInfo.GetCustomAttributes<DisplayNameAttribute>().FirstOrDefault();
    if (displayNameAttribute != null)
    {
        _otherPropertyDisplayName = displayNameAttribute.DisplayName;
        return;
    }

    _otherPropertyDisplayName = _otherPropertyName;
}
```

配置好另一个属性的显示名称后，重写`FormatErrorMessage()`方法：

```csharp
public override string FormatErrorMessage(string name)
{
    return string.Format(ErrorMessageString, name, _otherPropertyDisplayName);
}
```

`IsValid()`重写方法在值为`null`时返回`Success`，因为如果值为`null`，它不可能大于任何其他值。然后检查该值是否可以解析为`int`，如果不能，则验证失败。如果可以解析且值为零，则验证成功。接下来，使用反射获取另一个属性的值，如果另一个值为`null`或非数字，则验证失败。最后，比较这些值，如果目标属性大于比较属性，则验证失败：

```csharp
protected override ValidationResult IsValid(object value, ValidationContext validationContext)
{
    if (value is null)
    {
        return ValidationResult.Success;
    }

    if (!int.TryParse(value.ToString(), out int toValidate))
    {
        return new ValidationResult($"{validationContext.DisplayName} must be numeric.");
    }

    if (toValidate == 0)
    {
        return ValidationResult.Success;
    }

    var otherPropertyInfo = validationContext.ObjectType.GetProperty(_otherPropertyName);
    SetOtherPropertyName(otherPropertyInfo);
    var otherValue = otherPropertyInfo.GetValue(validationContext.ObjectInstance, null);

    if (otherValue is null)
    {
        return new ValidationResult($"{_otherPropertyDisplayName} must not be null.");
    }

    if (!int.TryParse(otherValue.ToString(), out int toCompare))
    {
        return new ValidationResult($"{_otherPropertyDisplayName} must be numeric.");
    }

    return toValidate > toCompare
        ? new ValidationResult(FormatErrorMessage(validationContext.DisplayName))
        : ValidationResult.Success;
}
```



```csharp
? new ValidationResult(FormatErrorMessage(validationContext.DisplayName))

: ValidationResult.Success;

}
```

接下来，将特性添加到视图模型：

```csharp
[MustBeGreaterThanZero]
[MustNotBeGreaterThan(nameof(StockQuantity))]
public int Quantity { get; set; }
```

完成上述设置后，运行应用程序，导航到验证页面，将 `Quantity` 设置为高于 `Stock Quantity` 的数字，然后点击保存，你将看到如图 33-12 所示的验证消息：

**图 33-12.** 数量大于库存数量时的自定义验证消息

## 客户端验证

通过实现 `IClientValidator` 接口并编写与 jQuery 验证库配合使用的自定义 JavaScript，可以为自定义特性添加客户端验证支持。首先，在 `AutoLot.Services` 项目的 `GlobalUsings.cs` 中添加以下全局 using 语句：

```csharp
global using Microsoft.AspNetCore.Mvc.ModelBinding.Validation;
```

### 客户端错误格式化

在完成自定义验证特性之前，我们将向 jQuery 验证流程中添加一些自定义样式。在 `AutoLot.Mvc` 项目的 `wwwroot\js` 目录下新建一个名为 `validations` 的目录。在该新目录中添加一个名为 `errorFormatting.js` 的文件，并将代码更新为以下内容：

```javascript
$.validator.setDefaults({
    highlight: function (element, errorClass, validClass) {
        if (element.type === "radio") {
            this.findByName(element.name).addClass(errorClass).removeClass(validClass);
        } else {
            $(element).addClass(errorClass).removeClass(validClass);
            $(element).closest('div').addClass('has-error');
        }
    },
    unhighlight: function (element, errorClass, validClass) {
        if (element.type === "radio") {
            this.findByName(element.name).removeClass(errorClass).addClass(validClass);
        } else {
            $(element).removeClass(errorClass).addClass(validClass);
            $(element).closest('div').removeClass('has-error');
        }
    }
});
```

该方法的主体部分重复了 jQuery-Validate 中已有的功能。加粗的两行代码为出现错误的元素最近的 `<div>` 标签添加了自定义样式。最后一步是将自定义样式添加到 `site.css` 文件中：

```css
.has-error {
    border: 3px solid red;
    padding: 0px 5px;
    margin: 5px 0;
}
```

这会在标签和出现错误的控件周围创建一个红色边框，如图 33-13 所示：

**图 33-13.** 更新后的错误样式

## `MustBeGreaterThanZero` 验证特性

更新 `MustBeGreaterThanZeroAttribute` 类，使其实现 `IClientValidator` 接口和 `AddValidation()` 方法：

```csharp
[AttributeUsage(AttributeTargets.Property)]
public class MustBeGreaterThanZeroAttribute : ValidationAttribute, IClientModelValidator
{
    // 为简洁起见，省略了部分代码
    public void AddValidation(ClientModelValidationContext context)
    {
        // 实现代码写在这里
    }
}
```

`ClientModelValidationContext` 用于向标记中添加 HTML5 风格的 `data-val` 属性。该属性的格式为 `data-val-[要执行的函数]='错误消息'`。在此特性中，需要使用目标属性的 `DisplayName`（如果已分配）或属性名称（如果未分配 `DisplayName`）以及错误消息来正确格式化消息。将 `AddValidation()` 方法更新为以下内容：

```csharp
public void AddValidation(ClientModelValidationContext context)
{
    string propertyDisplayName =
        context.ModelMetadata.DisplayName ?? context.ModelMetadata.PropertyName;
    string errorMessage = FormatErrorMessage(propertyDisplayName);
    context.Attributes.Add("data-val-greaterthanzero", errorMessage);
}
```

完成上述设置后，渲染后的输入元素将变为以下形式：

```html
<input class="form-control valid" type="number" data-val="true" data-val-greaterthanzero="Quantity must be greater than 0" data-val-required="The Quantity field is required." id="Quantity" name="Quantity" value="0" aria-describedby="Quantity-error" aria-invalid="false">
```



接下来是将`greaterthanzero()`方法添加到 jQuery 验证系统中，使用`validator`对象上的`addMethod()`函数。在`AutoLot.Mvc`项目的`js\validations`目录下创建一个名为`validators.js`的新文件。将代码更新为以下内容：

```javascript
$.validator.addMethod("greaterthanzero", function (value, element, params) {
    return value > 0;
});
```

现在，当解析`data-val`属性时，`data-val-greaterthanzero`属性将导致该方法执行，如果值大于零则返回`true`。否则返回`false`，并且该控件被标记为无效。

最后一步是设置验证的规则和消息。这是一个单控件验证，因此`rules`属性简单地设置为`true`（以启用验证），消息从`data-val-greaterthanzero`属性中检索：

```javascript
$.validator.unobtrusive.adapters.add("greaterthanzero", function (options) {
    options.rules["greaterthanzero"] = true;
    options.messages["greaterthanzero"] = options.message;
});
```

## `MustNotBeGreaterThan`验证属性

更新`MustNotBeGreaterThanAttribute`类以实现`IClientValidator`接口和`AddValidation()`方法：

```csharp
[AttributeUsage(AttributeTargets.Property, AllowMultiple = true)]
public class MustNotBeGreaterThanAttribute : ValidationAttribute, IClientModelValidator
{
    // 为简洁起见省略
    public void AddValidation(ClientModelValidationContext context)
    {
        // 实现代码在此处
    }
}
```

此属性的 JavaScript 和设置比`MustBeGreaterThanZeroAttribute`稍微复杂一些，因为它需要访问 HTML 表单上的另一个属性。第一步是获取另一个属性的显示名称和格式化后的错误消息，并将其分配给`data-val-notgreaterthan`属性：

```csharp
public void AddValidation(ClientModelValidationContext context)
{
    string propertyDisplayName = context.ModelMetadata.GetDisplayName();
    var propertyInfo = context.ModelMetadata.ContainerType.GetProperty(_otherPropertyName);
    SetOtherPropertyName(propertyInfo);
    string errorMessage = FormatErrorMessage(propertyDisplayName);
    context.Attributes.Add("data-val-notgreaterthan", errorMessage);
}
```

可以通过扩展`data-val-`属性向验证过程添加额外数据。在这种情况下，需要添加另一个属性名称和前缀：

```csharp
public void AddValidation(ClientModelValidationContext context)
{
    // 为简洁起见省略
    context.Attributes.Add("data-val-notgreaterthan-otherpropertyname", _otherPropertyName);
    context.Attributes.Add("data-val-notgreaterthan-prefix", _prefix);
}
```

完成此操作后，渲染的输入将变为：

```html
<input class="form-control valid" type="number" data-val="true" data-val-greaterthanzero="Quantity must be greater than 0" data-val-notgreaterthan="Quantity must not be greater than Stock Quantity" data-val-notgreaterthan-otherpropertyname="StockQuantity" data-val-notgreaterthan-prefix="" data-val-required="The Quantity field is required." id="Quantity" name="Quantity" value="0" aria-describedby="Quantity-error" aria-invalid="false">
```

下一步是设置验证的规则和消息。`rules`属性设置为另一个属性的完全限定 HTML id。额外的属性值（`prefix`、`otherpropertyname`）通过`options`参数检索。消息从`data-val-greaterthanzero`属性中检索。将以下内容添加到`validators.js`文件中：

```javascript
$.validator.unobtrusive.adapters.add("notgreaterthan", ["otherpropertyname","prefix"], function(options) {
    options.rules["notgreaterthan"] = "#" + options.params.prefix + options.params.otherpropertyname;
    options.messages["notgreaterthan"] = options.message;
});
```

最后，将`notgreaterthan()`方法添加到 jQuery 验证系统中。另一个属性的 HTML id 可从`params`参数中获取：

```javascript
$.validator.addMethod("notgreaterthan", function (value, element, params) {
    return +value <= +$(params).val();
});
```



# 第 33 章 ■ 使用 MVC 构建 Web 应用程序

## 更新验证脚本分部视图

在将新的 JavaScript 文件添加到`_ValidationScriptsPartial`分部视图之前，先更新`Program.cs`顶层语句中对`AddWebOptimizer()`的调用，以打包这些新文件：

```
builder.Services.AddWebOptimizer(options =>
{
    // 为简洁起见省略部分代码
    options.AddJavaScriptBundle("/js/validationCode.js",
        "js/validations/validators.js", "js/validations/errorFormatting.js");
});
```

接下来，更新`_ValidationScriptsPartial`分部视图，使其在开发环境中包含原始文件，在非开发环境中包含打包/压缩后的文件：

```
<environment include="Development">
    <script src="~/js/validations/errorFormatting.js" asp-append-version="true" ></script>
    <script src="~/js/validations/validators.js" asp-append-version="true" ></script>
</environment>
<environment exclude="Development">
    <script src="~/js/validationCode.js"></script>
</environment>
```

## 通用数据保护条例支持

通用数据保护条例（GDPR）由欧盟颁布，旨在保护在线用户。该条例包含多项规定，包括要求用户同意任何跟踪型 Cookie。尽管这是欧盟法规，但它适用于任何可由欧盟公民访问的网站，即使该网站并非位于欧盟境内。

**注意** 该条例的详细文档请参见[`ec.europa.eu/info/law/law-topic/data-protection/reform/what-does-general-data-protection-regulation-gdpr-govern_en`](https://ec.europa.eu/info/law/law-topic/data-protection/reform/what-does-general-data-protection-regulation-gdpr-govern_en)。本书仅涵盖 ASP.NET Core 对 Cookie 条款和隐私政策页面的支持，并不确保完全符合该条例。请咨询法律顾问以获取完整的合规信息。

ASP.NET Core 从 2.1 版本开始增加了对跟踪型 Cookie 条款以及隐私政策页面的 API 支持。当前模板仅包含隐私页面，而您网站的隐私和 Cookie 政策需要放置在该页面中。

## 添加 Cookie 政策支持

政策的一部分要求用户必须同意在您的网站上使用 Cookie，如果用户不同意，则不能使用非必要的 Cookie。要启用默认的 Cookie 同意功能，首先将配置好的`CookiePolicyOptions`添加到服务集合中。在`AutoLot.Mvc`项目的`Program.cs`文件的顶层语句中添加以下代码：

```
builder.Services.Configure<CookiePolicyOptions>(options =>
{
    // 此 lambda 表达式决定对于给定请求是否需要用户同意非必要 Cookie
    options.CheckConsentNeeded = context => true;
    options.MinimumSameSitePolicy = SameSiteMode.None;
});
```

默认情况下，Session 和 TempData 的 Cookie 不被视为必要 Cookie。要将其改为必要 Cookie，请在配置`CookiePolicyOptions`之后立即添加以下两行代码：

```
// TempData 提供程序 Cookie 不是必要的。将其设为必要，
// 以便在跟踪功能禁用时 TempData 仍能正常工作。
builder.Services.Configure<CookieTempDataProviderOptions>(options => { options.Cookie.IsEssential = true; });
builder.Services.AddSession(options => { options.Cookie.IsEssential = true; });
```

对顶层语句的最后一项修改是向 HTTP 管道添加 Cookie 政策支持：

```
app.UseStaticFiles();
app.UseCookiePolicy();
app.UseRouting();
```

## Cookie 支持分部视图

下一步是提供一个用户界面，允许尚未同意的用户选择是否同意使用 Cookie。在`Views\Shared`目录中创建一个名为`_CookieConsentPartal.cshtml`的新空视图。如果用户已经同意，则不显示 UI 横幅。在视图顶部添加一个 Razor 代码块，用于检查`ITrackingConsentFeature`，以确认用户是否已经同意；如果已同意，则不显示横幅。



最后，使用同意功能创建 Cookie 字符串：

```
@{
    var consentFeature = Context.Features.Get<ITrackingConsentFeature>();
    var showBanner = !consentFeature?.CanTrack ?? false;
    var cookieString = consentFeature?.CreateConsentCookie();
}
```

接下来，如果用户尚未同意，则显示一个横幅，展示网站的 Cookie 政策，并提供一个供用户同意的按钮。如果用户同意，一个 JavaScript 函数将向浏览器添加 Cookie，表明用户已同意：

```
@if (showBanner)
{
    <div id="cookieConsent" class="alert alert-info alert-dismissible fade show" role="alert">
        Use this space to summarize your privacy and cookie use policy.
        <a asp-area="" asp-controller="Home" asp-action="Privacy">Learn More</a>.
        <button type="button" class="accept-policy close" data-dismiss="alert" aria-label="Close" data-cookie-string="@cookieString">
            <span aria-hidden="true">Accept</span>
        </button>
    </div>
}
```

![index-1584_1.jpg](img/index-1584_1.jpg)

## 第 33 章 ■ 使用 MVC 的 Web 应用程序

```
<script>
    (function () {
        var button = document.querySelector("#cookieConsent button[data-cookie-string]");
        button.addEventListener("click", function (event) {
            document.cookie = button.dataset.cookieString;
            window.location = '@Url.Action(nameof(HomeController.Index), nameof(HomeController).RemoveControllerSuffix())';
        }, false);
    })();
</script>
```

最后，将分部视图添加到 `_Layout` 分部视图中：

```
<div class="container">
    <partial name="_CookieConsentPartial" />
    <main role="main" class="pb-3">
        @RenderBody()
    </main>
</div>
```

完成此设置后，运行应用程序时，您将看到 Cookie 同意横幅，如图 33-14 所示：

***图 33-14.** Cookie 同意横幅*

如果用户点击“接受”，则会创建 `.AspNet.Content` Cookie。下次加载网站时，该横幅将不再显示。

## 支持接受/撤销 Cookie 政策同意的菜单

对应用程序的最后一项更改是添加菜单支持，以授予或撤销同意。在 `HomeController` 中添加以下两个操作方法。每个方法都使用 `ITrackingConsentFeature` 来授予或撤销同意，然后将用户重定向到 `Index` 视图：

```
[HttpGet]
public IActionResult GrantConsent()
{
    HttpContext.Features.Get<ITrackingConsentFeature>().GrantConsent();
    return RedirectToAction(nameof(Index), nameof(HomeController).RemoveControllerSuffix(),
        new { area = "" });
}

[HttpGet]
public IActionResult WithdrawConsent()
{
    HttpContext.Features.Get<ITrackingConsentFeature>().WithdrawConsent();
    return RedirectToAction(nameof(Index), nameof(HomeController).RemoveControllerSuffix(),
        new { area = "" });
}
```

![index-1585_1.png](img/index-1585_1.png)
![index-1585_2.png](img/index-1585_2.png)

## 第 33 章 ■ 使用 MVC 的 Web 应用程序

打开 `_Menu.cshtml` 分部视图，并添加一个 Razor 代码块来检查用户是否已授予同意：

```
@{
    var consentFeature = Context.Features.Get<ITrackingConsentFeature>();
    var showBanner = !consentFeature?.CanTrack ?? false;
}
```

如果横幅正在显示（用户尚未授予同意），则显示菜单链接供用户接受 Cookie 政策。如果用户已授予同意，则显示撤销同意的菜单链接。以下代码还更新了“隐私”链接，为其添加了一个代表“秘密”的 Font Awesome 图标：

```
<li class="nav-item">
    <a class="nav-link text-dark" asp-area="" asp-controller="Home" asp-action="Privacy"> Privacy <i class="fa fa-user-secret"></i> </a>
</li>

@if (showBanner)
{
    <li class="nav-item">
        <a class="nav-link text-dark" asp-controller="Home" asp-action="GrantConsent"
           title="Accept Cookie Policy">Accept Cookie Policy <i class="fas fa-cookie-bite"></i></a>
    </li>
}
else
{
    <li class="nav-item">
        <a class="nav-link text-dark" asp-controller="Home" asp-action="WithdrawConsent"
           title="Revoke Cookie Policy">Revoke Cookie Policy <i class="fas fa-cookie"></i></a>
    </li>
}
```

完成此设置后，您可以看到两个菜单选项，第一个如图 33-15 所示。

***图 33-15.** 授予 Cookie 同意的菜单*

第二个如图 33-16 所示。



### 图 33-16. 撤回 Cookie 同意菜单

## 第 33 章 ■ 使用 MVC 的 Web 应用程序

### 完成管理区域

完成 `AutoLot.Mvc` 应用程序的最后一步是为管理区域添加剩余的视图。

将四个空的 Razor 视图 `Create.cshtml`、`Delete.cshtml`、`Details.cshtml` 和 `Edit.cshtml` 添加到 `Areas\Admin\Views\Make` 目录中。这些视图都遵循与 Cars 视图相同的模式，因此此处仅列出它们：

```cshtml
//Create.cshtml
@model Make
@{ ViewData["Title"] = "Create"; }
<h1>创建</h1>
<h4>Make</h4>
<hr/>
<form asp-action="Create">
    <div class="row">
        <div class="col-md-4">
            <div asp-validation-summary="ModelOnly" class="text-danger"></div>
            <label asp-for="Name" class="col-form-label"></label>
            <input asp-for="Name" class="form-control"/>
            <span asp-validation-for="Name" class="text-danger"></span>
        </div>
    </div>
    <div class="d-flex flex-row mt-3">
        <input type="submit" value="创建" class="btn btn-primary"/>&nbsp;&nbsp;|&nbsp;&nbsp;
        <item-list></item-list>
    </div>
</form>
@section Scripts {
    @{ await Html.RenderPartialAsync("_ValidationScriptsPartial"); }
}
```

```cshtml
//Delete.cshtml
@model Make
@{ ViewData["Title"] = "Delete"; }
<h1>删除</h1>
<h3>您确定要删除此项吗？</h3>
<div>
    <h4>Make</h4>
    <hr />
    <dl class="row">
        <dt class = "col-sm-2">@Html.DisplayNameFor(model => model.Name)</dt>
        <dd class = "col-sm-10">@Html.DisplayFor(model => model.Name)</dd>
    </dl>
    <form asp-action="Delete">
        <input type="hidden" asp-for="Id" />
        <input type="submit" value="删除" class="btn btn-danger" /> |
        <item-list></item-list>
    </form>
</div>
```

```cshtml
//Details.cshtml
@model Make
@{ ViewData["Title"] = "Details"; }
<h1>详情</h1>
<div>
    <h4>Make</h4>
    <hr/>
    <dl class="row">
        <dt class="col-sm-2">@Html.DisplayNameFor(model => model.Name)</dt>
        <dd class="col-sm-10">@Html.DisplayFor(model => model.Name) </dd>
    </dl>
</div>
<div>
    <item-edit item-id="@Model.Id"></item-edit>
    <item-list></item-list>
</div>
```

```cshtml
//Edit.cshtml
@model Make
@{ ViewData["Title"] = "Edit"; }
<h1>编辑</h1>
<h4>Make</h4>
<hr/>
<form asp-action="Edit">
    <div class="row">
        <div class="col-md-4">
            <div asp-validation-summary="ModelOnly" class="text-danger"></div>
            <div>
                <label asp-for="Name" class="col-form-label"></label>
                <input asp-for="Name" class="form-control"/>
                <span asp-validation-for="Name" class="text-danger"></span>
            </div>
            <input type="hidden" asp-for="Id"/>
            <input type="hidden" asp-for="TimeStamp"/>
        </div>
    </div>
    <div class="d-flex flex-row mt-3">
        <input type="submit" value="保存" class="btn btn-primary"/> &nbsp;&nbsp;|&nbsp;&nbsp;
        <item-list></item-list>
    </div>
</form>
@section Scripts {
    @{ await Html.RenderPartialAsync("_ValidationScriptsPartial"); }
}
```

```cshtml
//Index.cshtml
@model IEnumerable<Make>
@{
    ViewData["Title"] = "Index";
}
<h1>索引</h1>
<p><a asp-action="Create">创建新项</a></p>
<table class="table">
    <thead>
        <tr>
            <th>@Html.DisplayNameFor(model => model.Name) </th>
            <th></th>
        </tr>
    </thead>
    <tbody>
        @foreach (var item in Model) {
            <tr>
                <td>@Html.DisplayFor(modelItem => item.Name)</td>
                <td>
                    <item-edit item-id="@item.Id"></item-edit> |
                    <item-details item-id="@item.Id"></item-details> |
                    <item-delete item-id="@item.Id"></item-delete>
                </td>
            </tr>
        }
    </tbody>
</table>
```

接下来，更新 `_Menu.cshtml` 以添加管理区域的菜单链接：

```html
<li class="nav-item">
    <a class="nav-link text-dark" asp-area="Admin" asp-controller="Makes" asp-action="Index"
       title="Makes 管理">Makes 管理 <i class="fas fa-cog"></i></a>
</li>
```

### 同时运行 `AutoLot.Mvc` 和 `AutoLot.Api`

到目前为止，所有演示都使用了数据访问层的数据服务。要切换到使用 `AutoLot.Api` 服务作为后端，请将 `appsettings.Development.json` 中的 `UseApi` 标志更改为 `true`。当运行 `AutoLot.Mvc` 时，`AutoLot.Api` 必须正在运行。这可以通过 Visual Studio、命令行或两者的组合来完成。

> **注意：** 请记住，`AutoLot.Mvc` 和 `AutoLot.Api` 都可以配置为每次启动时重建数据库。请确保至少关闭其中一个，否则它们会发生冲突。为了加快调试速度，在测试不更改任何数据的功能时，请关闭两个项目中的该标志。

#### 使用 Visual Studio

您可以配置 Visual Studio 同时运行多个项目。这可以通过在解决方案资源管理器中右键单击解决方案，选择**设置启动项目**，并将 `AutoLot.Api` 和 `AutoLot.Mvc` 的操作设置为**启动**来完成，如图 33-17 所示。

![图 33-17](img/index-1589_1.jpg)

**图 33-17.** 在 Visual Studio 中设置多个启动项目

当您按下 `F5`（或单击绿色运行箭头）时，两个项目都将启动。这样做时会有一些复杂性。首先，Visual Studio 会记住上次用于运行应用程序的配置文件。这意味着如果您使用 IIS Express 运行 `AutoLot.Api`，那么同时运行两者时，`AutoLot.Api` 将使用 IIS Express 运行，并且服务设置中的端口将不正确。这很容易修复。要么更改 `appsettings.Development.json` 文件中的端口，要么在配置多个启动选项之前使用 Kestrel 运行应用程序。

第二个问题与时间有关。两个项目基本上同时启动。如果您将 `AutoLot.Api` 配置为每次运行时重新创建数据库，那么当 `ViewComponent` 执行以构建菜单时，它将无法为 `AutoLot.Mvc` 准备好。快速刷新 `AutoLot.Mvc` 浏览器（一旦您在 `AutoLot.Api` 中看到 SwaggerUI）即可解决此问题。

#### 使用命令行

在每个项目目录中打开一个命令提示符，然后输入 `dotnet watch run`。这允许您控制顺序和时间，并且还将确保应用程序使用 Kestrel 而不是 IIS 执行。有关从命令行运行时调试的信息，请参阅第 30 章。

#### 总结

本章完成了 `AutoLot.Mvc` 应用程序。首先深入探讨了视图、分部视图以及编辑器和显示模板。接下来的一组主题涵盖了客户端库，包括项目中库的管理以及捆绑和压缩。

开发了 `BaseCrudController` 和 `CarsController`，探讨了区域，并完成了 `MakesController`。接下来检查了标记帮助程序并创建了项目的自定义标记帮助程序。创建了 Cars 视图，并开发了 `MenuViewComponent` 以使菜单动态化。接下来，开发了两个自定义验证属性，添加了 GDPR 对 Cookie 同意的支持，并完成了管理区域。

下一章将完成 `AutoLot.Web` 应用程序。

## 第 34 章 ■ 使用 Razor Pages 的 Web 应用程序

本章基于您在前一章中学到的知识，并完成基于 `AutoLot.Web` Razor Page 的应用程序。基于 Razor Page 的应用程序的底层架构与 MVC 风格的应用程序非常相似，主要区别在于它们是基于页面而不是基于控制器的。本章将在构建 `AutoLot.Web` 应用程序时重点介绍这些差异，并假设您已阅读了前面关于 ASP.NET Core 的章节。

> **注意：** 本章的示例代码位于本书仓库的 Chapter 34 目录中。请随意继续使用您在之前 ASP.NET Core 章节中开始的解决方案。

### Razor Page 的结构

与 MVC 风格的应用程序不同，基于 Razor Page 的应用程序中的视图是页面的一部分。为了演示，在 `AutoLot.Web` 项目中右键单击 `Pages` 目录，添加一个名为 `RazorSyntax` 的新空 Razor Page。



在 Visual Studio 的项目中，选择“添加” ➤ “Razor Page”，然后选择“Razor Page – Empty”模板。你会看到创建了两个文件：`RazorSyntax.cshtml` 和 `RazorSyntax.cshtml.cs`。`RazorSyntax.cshtml` 文件是页面的视图，而 `RazorSyntax.cshtml.cs` 文件是视图的代码隐藏文件。

在继续之前，将以下全局 using 语句添加到 `AutoLot.Web` 项目的 `GlobalUsings.cs` 文件中：

```csharp
global using AutoLot.Models.Entities;
global using Microsoft.AspNetCore.Mvc;
global using Microsoft.AspNetCore.Mvc.RazorPages;
global using AutoLot.Services.DataServices.Interfaces;
global using Microsoft.Build.Framework;
```

## Razor Page 的 `PageModel` 类和页面处理程序方法

Razor Page 的代码隐藏文件派生自 `PageModel` 基类，并以 `Model` 后缀命名，例如 `RazorSyntaxModel`。`PageModel` 基类，类似于 MVC 风格应用程序中的 `Controller` 基类，提供了许多用于构建 Web 应用程序的有用辅助方法。与 `Controller` 类不同，Razor Pages 绑定到单个视图，具有基于目录结构的路由，并拥有一组页面处理程序方法来服务 HTTP GET（`OnGet()`/`OnGetAsync()`）和 POST（`OnPost()`/`OnPostAsync()`）请求。

修改生成的 `RazorSyntaxModel` 类，使 `OnGet()` 页面处理程序方法变为异步，并将名称更新为 `OnGetAsync()`。接下来，为 HTTP POST 请求添加一个异步的 `OnPostAsync()` 页面处理程序方法：

```csharp
namespace AutoLot.Web.Pages;

public class RazorSyntaxModel : PageModel
{
    public async Task OnGetAsync()
    {
    }

    public async Task OnPostAsync()
    {
    }
}
```

> **注意**：默认名称可以更改。这将在本章后面部分介绍。

请注意，页面处理程序方法不像它们的操作方法对应项那样返回值。当页面处理程序方法确实返回一个值时，页面会隐式返回与该页面关联的视图。Razor Page 处理程序方法也支持返回 `IActionResult`，这需要显式返回一个 `IActionResult`。如果方法要返回类的视图，则返回 `Page()` 方法。该方法也可以重定向到另一个页面。以下代码示例展示了这两种情况：

```csharp
public async Task<IActionResult> OnGetAsync()
{
    return Page();
}

public async Task OnPostAsync()
{
    return RedirectToPage("Index")
}
```

派生的 `PageModel` 类同时支持方法注入和构造函数注入。使用方法注入时，参数必须使用 `[FromService]` 属性标记，如下所示：

```csharp
public async Task OnGetAsync([FromServices] ICarDataService carDataService)
{
    // 获取一个 Car 实例
}
```

由于 `PageModel` 类专注于单个视图，因此使用构造函数注入比方法注入更常见。通过添加一个接受 `ICarDataService` 实例并将其赋值给类级别字段的构造函数来更新 `RazorSyntaxModel` 类：

```csharp
private readonly ICarDataService _carDataService;

public RazorSyntaxModel(ICarDataService carDataService)
{
    _carDataService = carDataService;
}
```

如果你检查 `Page()` 方法，你会发现它没有一个接受对象的重载。虽然 MVC 中相关的 `View()` 方法用于将模型传递给视图，但 Razor Pages 使用 `PageModel` 类上的属性将数据发送到视图。向 `RazorSyntaxModel` 类添加一个名为 `Entity` 的 `Car` 类型的新公共属性：

```csharp
public Car Entity { get; set; }
```

现在，使用数据服务获取一条 `Car` 记录并将其赋值给公共属性（如果 `appsettings.Development.json` 中的 `UseApi` 标志设置为 `true`，请确保 `AutoLot.Api` 正在运行）：

```csharp
public async Task<IActionResult> OnGetAsync()
{
    Entity = await _carDataService.FindAsync(6);
    return Page();
}
```

Razor Pages 可以使用隐式绑定从视图获取数据，就像 MVC 操作方法一样。


```csharp
public async Task<IActionResult> OnPostAsync(**Car entity**)
{
    //执行一些有趣的操作
    return RedirectToPage("Index");
}
```

Razor Pages 也支持显式绑定：

```csharp
public async Task<IActionResult> OnPostAsync()
{
    var newCar = new Car();
    if (await TryUpdateModelAsync(newCar, "Entity",
        c => c.Id,
        c => c.TimeStamp,
        c => c.PetName,
        c => c.Color,
        c => c.IsDrivable,
        c => c.MakeId,
        c => c.Price
    ))
    {
        //执行一些有趣的操作
    }
}
```

# 第 34 章 ■ 使用 Razor Pages 的 Web 应用程序

然而，常见的做法是将 HTTP GET 方法使用的属性声明为`BindProperty`：

```csharp
[BindProperty]
public Car Entity { get; set; }
```

该属性随后会在 HTTP POST 请求期间被隐式绑定，而`OnPost()`/`OnPostAsync()`方法则使用这个已绑定的属性：

```csharp
public async Task<IActionResult> OnPostAsync()
{
    await _carDataService.UpdateAsync(Entity);
    return RedirectToPage("Index");
}
```

## Razor Page 视图

Razor Pages 视图专为特定的 Razor `PageModel`而设计，以`@page`指令开头，并指定其后置代码文件的类型，如下所示（以自动生成的 RazorSyntax 页面为例）：

```razor
@page
@model AutoLot.Web.Pages.RazorSyntaxModel
@{
}
```

请注意，视图并非绑定到`BindProperty`（如果存在的话），而是绑定到`PageModel`派生类。`PageModel`派生类上的属性（例如`RazorSyntax`页面上的`Entity`属性）是`@Model`的扩展。为了创建测试不同绑定场景所需的表单，请将以下内容添加到`RazorSyntax.cshtml`视图中，运行应用程序，然后导航至`https://localhost:5021/RazorSyntax`：

```html
<h1>Razor 语法</h1>
<form asp-page="RazorSyntaxModel">
    <input type="hidden" asp-for="@Model.Entity.Id"/>
    <input type="hidden" asp-for="@Model.Entity.TimeStamp"/>
    <input asp-for="@Model.Entity.PetName"/>
    <input asp-for="@Model.Entity.Color"/>
    <input asp-for="@Model.Entity.IsDrivable"/>
    <input asp-for="@Model.Entity.MakeId"/>
    <input asp-for="@Model.Entity.Price"/>
    <input asp-for="@Model.Entity.DateBuilt"/>
    <button type="submit">提交</button>
</form>
```

请注意，要在视图中访问这些值，属性并不需要是`BindProperty`。只有为了让 HTTP POST 方法能够隐式绑定这些值，才需要将其声明为`BindProperty`。

与基于 MVC 的应用程序一样，HTML、CSS、JavaScript 和 Razor 在 Razor Page 视图中协同工作。上一章探讨的所有基本 Razor 语法在 Razor Page 视图中都受支持，包括标签助手和 HTML 助手。唯一的区别在于引用模型上的属性的方式，如前所述。为了确认这一点，请从第[33](https://doi.org/10.1007/978-1-4842-7869-7_33)章的示例中添加以下内容来更新视图，其中粗体部分为更改内容（关于语法的完整讨论，请参考上一章）：1562

```html
<h1>Razor 语法</h1>
@for (int i = 0; i < 15; i++)
{
    //执行某些操作
}
@{
    //代码块
    var foo = "Foo";
    var bar = "Bar";
    var htmlString = "<ul><li>一</li><li>二</li></ul>";
}
@foo<br />
@htmlString<br />
@foo.@bar<br />
@foo.ToUpper()<br/>
@Html.Raw(htmlString)<br/>
<hr />
@{
    @:直接文本
    <div>值: @Model.Entity.Id</div>
    <text>
        不带 HTML 标签的行
    </text>
    <br />
}
<hr/>
电子邮件地址处理:<br/>
foo@foo.com<br />
@@foo<br/>
test@foo<br/>
test@(foo)<br />
@*
多行注释
你好。
*@
@functions {
    public static IList<string> SortList(IList<string> strings) {
        var list = from s in strings orderby s select s;
        return list.ToList();
    }
}
@{
    var myList = new List<string> {"C", "A", "Z", "F"};
    var sortedList = SortList(myList);
}
@foreach (string s in sortedList)
{
    @s@:&nbsp;
}
<hr/>
@{
    Func<dynamic, object> b = @<strong>@item</strong>;
}
这将显示为粗体: @b("Foo")
<hr/>
名为 @Model.Entity.PetName 的汽车是一辆 <span style="color:@Model.Entity.Color"> @Model.Entity.Color</span> @Model.Entity.MakeNavigation.Name
<hr/>
DisplayFor 示例
品牌:
@Html.DisplayFor(x=>x.Entity.MakeNavigation)
汽车:
@Html.DisplayFor(c=>c.Entity)
```


`@Html.EditorFor(c => c.Entity)`

注意最后两行的变化。`DisplayForModel()` / `EditorForModel()` 方法在 Razor Pages 中的行为有所不同，因为视图绑定到 `PageModel`，而不是像 MVC 应用程序中那样绑定到实体或视图模型。

## Razor 视图

MVC 风格的 Razor 视图（没有派生自 `PageModel` 类作为代码后置）和部分视图在 Razor Pages 应用程序中也受支持。这包括位于 `\Pages` 目录下的 `_ViewStart.cshtml`、`_ViewImports.cshtml` 以及位于 `Pages\Shared` 目录下的 `_Layout.cshtml` 文件。这三个文件都提供与基于 MVC 的应用程序相同的功能。关于 Razor Pages 的布局将在稍后介绍。

### `_ViewStart` 和 `_ViewImports` 视图

`_ViewStart.cshtml` 在任何其他 Razor Page 视图渲染之前执行其代码，用于设置默认布局。`_ViewStart.cshtml` 文件内容如下：

```
@{
    Layout = "_Layout";
}
```

`_ViewImports.cshtml` 文件用于导入共享指令，例如 `@using` 语句。其内容适用于 `_ViewImports` 文件所在目录或其子目录中的所有视图。该文件相当于 C# 代码中 `GlobalUsings.cs` 文件的视图版本。

```
@using AutoLot.Web
@namespace AutoLot.Web.Pages
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

`@namespace` 声明定义了应用程序页面所在的默认命名空间。

### Shared 目录

`Pages` 目录下的 `Shared` 目录存放着部分视图、显示和编辑器模板以及布局，这些资源对所有 Razor Pages 都可用。

## DisplayTemplates 文件夹

显示模板在 MVC 和 Razor Pages 中的工作方式相同。它们被放置在一个名为 `DisplayTemplates` 的目录中，并控制当调用 `DisplayFor()` 方法时类型的渲染方式。搜索路径从 `Pages\{CurrentPageRoute}\DisplayTemplates` 目录开始，如果未找到，则继续在 `Pages\Shared\DisplayTemplates` 文件夹中查找。与 MVC 一样，引擎会查找与正在渲染的类型同名的模板，或者查找与传递给方法的名称匹配的模板。

### DateTime 显示模板

在 `Pages\Shared` 文件夹下创建一个名为 `DisplayTemplates` 的新文件夹。在该文件夹中添加一个名为 `DateTime.cshtml` 的新视图。清除所有生成的代码和注释，并将其替换为以下内容：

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
```

请注意，用于强类型化视图的 `@model` 指令使用的是小写 `m`。在 Razor 中引用模型的赋值值时，使用大写 `M`。在此示例中，模型定义可为空。

如果传递给视图的模型值为 `null`，模板将显示单词 `Unknown`。否则，它将使用可为空类型的 `Value` 属性或实际模型本身，以短日期格式显示日期。

有了这个模板，如果你运行应用程序并导航到 `RazorSyntax` 页面，可以看到 `BuiltDate` 值被格式化为短日期。

### Car 显示模板

在 `Pages` 目录下创建一个名为 `Cars` 的新目录，并在 `Cars` 目录下添加一个名为 `DisplayTemplates` 的目录。在该文件夹中添加一个名为 `Car.cshtml` 的新视图。清除所有生成的代码和注释，并将其替换为以下代码，该代码用于显示一个 `Car` 实体：

```
@model AutoLot.Models.Entities.Car

<dl class="row">
    <dt class="col-sm-2">
        @Html.DisplayNameFor(model => model.MakeId)
    </dt>
    <dd class="col-sm-10">
        @Html.DisplayFor(model => model.MakeNavigation.Name)
    </dd>
    <dt class="col-sm-2">
        @Html.DisplayNameFor(model => model.Color)
    </dt>
    <dd class="col-sm-10">
        @Html.DisplayFor(model => model.Color)
    </dd>
    <dt class="col-sm-2">
        @Html.DisplayNameFor(model => model.PetName)
    </dt>
    <dd class="col-sm-10">
        @Html.DisplayFor(model => model.PetName)
    </dd>
</dl>
```



`@Html.DisplayNameFor(model => model.Price)`

</dt>

<dd class="col-sm-10">

`@Html.DisplayFor(model => model.Price)`

</dd>

<dt class="col-sm-2">

`@Html.DisplayNameFor(model => model.DateBuilt)`

</dt>

<dd class="col-sm-10">

`@Html.DisplayFor(model => model.DateBuilt)`

</dd>

<dt class="col-sm-2">

`@Html.DisplayNameFor(model => model.IsDrivable)`

</dt>

<dd class="col-sm-10">

`@Html.DisplayFor(model => model.IsDrivable)`

</dd>

</dl>

`DisplayNameFor()` HTML helper 显示属性的名称，除非该属性使用了 `Display(Name="")` 或 `DisplayName("")` 特性进行修饰，在这种情况下会显示指定的显示值。`DisplayFor()` 方法显示表达式中指定的模型属性的值。注意，导航属性 `MakeNavigation` 被用于获取制造商名称。

要使用来自其他目录结构的模板，必须指定视图的名称以及完整路径和文件扩展名。要在 `RazorSyntax` 视图上使用此模板，请将 `DisplayFor()` 方法更新为以下内容：

`@Html.DisplayFor(c=>c.Entity,"Cars/DisplayTemplates/Car.cshtml")`

另一种选择是将显示模板移动到 `Pages\Shared\DisplayTemplates` 目录。

## 带颜色的汽车显示模板

将 `Car.cshtml` 视图复制到 `Cars\DisplayTemplates` 目录中的另一个名为 `CarWithColors.cshtml` 的视图。区别在于，此模板会根据模型的 `Color` 属性值更改 *Color* 文本的颜色。将新模板中 `Color` 的 `<dd>` 标签更新为以下内容：

`<dd class="col-sm-10" **style="color:@Model.Color"** >`

`@Html.DisplayFor(model => model.Color)`

`</dd>`

## EditorTemplates 文件夹

`EditorTemplates` 文件夹的工作方式与 `DisplayTemplates` 文件夹相同，只是这些模板用于编辑。

### 汽车编辑模板

在 `Pages\Cars` 目录下创建一个名为 `EditorTemplates` 的新目录。在该文件夹中添加一个名为 `Car.cshtml` 的新视图。清除所有生成的代码和注释，并将其替换为以下代码，这些代码表示用于编辑 `Car` 实体的标记：

```
@model Car

<div asp-validation-summary="All" class="text-danger"></div>

<div>
    <label asp-for="MakeId" class="col-form-label"></label>
    <select asp-for="MakeId" class="form-control" asp-items="@ViewBag.LookupValues"></select>
    <span asp-validation-for="MakeId" class="text-danger"></span>
</div>

<div>
    <label asp-for="Color" class="col-form-label"></label>
    <input asp-for="Color" class="form-control"/>
    <span asp-validation-for="Color" class="text-danger"></span>
</div>

<div>
    <label asp-for="PetName" class="col-form-label"></label>
    <input asp-for="PetName" class="form-control" />
    <span asp-validation-for="PetName" class="text-danger"></span>
</div>

<div>
    <label asp-for="Price" class="col-form-label"></label>
    <input asp-for="Price" class="form-control"/>
    <span asp-validation-for="Price" class="text-danger"></span>
</div>

<div>
    <label asp-for="DateBuilt" class="col-form-label"></label>
    <input asp-for="DateBuilt" class="form-control"/>
    <span asp-validation-for="DateBuilt" class="text-danger"></span>
</div>

<div>
    <label asp-for="IsDrivable" class="col-form-label"></label>
    <input asp-for="IsDrivable" />
    <span asp-validation-for="IsDrivable" class="text-danger"></span>
</div>
```

编辑器模板通过 `EditorFor()` HTML helper 调用。要在 `RazorSyntax` 页面中使用它，请将对 `EditorFor()` 的调用更新为以下内容：

`@Html.EditorFor(c=>c.Entity,"Cars/EditorTemplates/Car.cshtml")`

## 视图 CSS 隔离

Razor Pages 也支持 CSS 隔离。右键单击 `\Pages` 目录，选择 **添加** ➤ **新建项**，在左侧导航栏中导航到 **ASP.NET Core/Web/Content**，选择 **样式表** 并将其命名为 `Index.cshtml.css`。将内容更新为以下内容：

```
h1 {
    background-color: blue;
}
```

此更改会使 `Index` Razor Page 上的 `<h1>` 标签变为蓝色，但不会影响任何其他页面。Razor Pages 中视图 CSS 隔离的规则与 MVC 相同：CSS 文件仅针对特定页面生成。



##### 排版后的内容

当在开发环境中运行或站点发布时。要在其他环境中查看 CSS，您需要选择启用：

```csharp
// 在非部署会话中启用 CSS 隔离
if (!builder.Environment.IsDevelopment())
{
    builder.WebHost.UseWebRoot("wwwroot");
    builder.WebHost.UseStaticWebAssets();
}
```

## 布局（Layouts）

Razor Pages 中的布局与 MVC 应用程序中的布局功能相同，只是它们位于`Pages\Shared`目录而非`Views\Shared`目录。`_ViewStart.cshtml`用于指定目录结构的默认布局，Razor Page 视图可以使用 Razor 块显式定义其布局：

```csharp
@{
    Layout = "_MyCustomLayout";
}
```

## 注入数据（Injecting Data）

将以下内容添加到`_Layout.cshtml`文件的顶部，用于注入`IWebHostEnvironment`：

```csharp
@inject IWebHostEnvironment _env
```

接下来，更新页脚以显示应用程序当前运行的环境：

```html
&copy; 2021 - AutoLot.Web **- @_env.EnvironmentName** - <a asp-area="" asp-page="/Privacy">隐私政策</a>
```

## 分部视图（Partial Views）

Razor Pages 中分部视图的主要区别在于，Razor Page 视图不能作为分部视图渲染。在 Razor Pages 中，分部视图用于封装 UI 元素，并从另一个视图或视图组件加载。接下来，我们将把布局拆分为多个分部视图，以使标记更易于维护。

### 创建分部视图

在`Shared`目录下创建一个名为`Partials`的新目录。右键单击新目录，选择“添加” ➤ “新建项”。在搜索框中输入`Razor View`，然后选择“Razor View - 空”。创建三个空视图，分别命名为`_Head.cshtml`、`_JavaScriptFiles.cshtml`和`_Menu.cshtml`。

将布局中位于`<head></head>`标签之间的内容剪切并粘贴到`_Head.cshtml`文件中。在`_Layout.cshtml`中，将删除的标记替换为渲染新分部视图的调用：

```html
<head>
    <partial name="Partials/_Head"/>
</head>
```

对于菜单分部视图，剪切`<header></header>`标签（注意不是`<head></head>`标签）之间的所有标记，并粘贴到`_Menu.cshtml`文件中。更新`_Layout`以渲染菜单分部视图：

```html
<header>
    <partial name="Partials/_Menu"/>
</header>
```

此时的最后一步是，剪切 JavaScript 文件的`<script>`标签（位于`</footer>`标签之后），并粘贴到`_JavaScriptFiles.cshtml`分部视图中。确保保留`RenderSection`标签在原位：

```html
</footer>
<partial name="Partials/_JavaScriptFiles" />
@await RenderSectionAsync("Scripts", required: false)
```

### 向分部视图发送数据

派生自`PageModel`的属性可以通过`<partial>`标签助手传递到分部视图中，如下所示：

```html
<partial name="Partials/_CarListPartial" model="@Model.Entities" />
```

## ViewBag、ViewData 和 TempData

Razor Pages 也支持`ViewBag`、`ViewData`和`TempData`对象。回想一下，`_Layout.cshtml`视图的`<head>`部分（现在位于`_Head.cshtml`中）使用`ViewData`来设置页面的标题：

```html
<title>@ViewData["Title"] - AutoLot.Web</title>
```

在 Razor Pages 中，您可以在视图的 Razor 块中引用`ViewData`：

```csharp
@page
@model AutoLot.Web.Pages.RazorSyntaxModel
@{
    ViewData["Title"] = "Razor 语法";
}
```

您还可以通过使用`[ViewData]`属性装饰`PageModel`属性来设置`ViewData`属性。以下代码实现了与上一个代码示例中视图 Razor 块相同的结果：

```csharp
[ViewData]
public string Title => "Razor 语法";
```

现在，当您运行应用程序并导航到`https://localhost:5001/Home/RazorSyntax`时，您将在浏览器标签页中看到标题“Razor 语法 – AutoLot.Web”。

这对于`TempData`的工作方式相同。

## 向 AutoLot.Web 添加客户端库

默认模板将 CSS 和 JavaScript 库加载到`wwwroot\lib`目录中。要切换到使用 LibraryManager 管理库，请先删除整个`lib`目录及其包含的所有子目录和文件。

### 添加 libman.json 文件

`libman.json`文件控制安装哪些内容、从哪些源安装以及安装文件的目标位置。



# Visual Studio

如果使用 Visual Studio，请右键单击 `AutoLot.Web` 项目，然后选择“管理客户端库”。

这会将 `libman.json` 文件添加到项目的根目录。Visual Studio 中还有一个选项可以将库管理器与 MSBuild 流程绑定。如果你在添加 `libman.json` 文件之前没有安装 `Microsoft.Web.LibraryManager.Build` NuGet 包（我们在第 30 章构建项目时已经安装过），请右键单击 `libman.json` 文件并选择“在生成时启用还原”。这会提示你允许将 NuGet 包添加到项目中。如果出现提示，请允许安装该包。通过先安装该包，项目会自动设置为在生成时还原。

# 命令行

使用以下命令创建一个新的 `libman.json` 文件（这会将默认提供程序设置为 `cdnjs.com`）：`libman init --default-provider cdnjs`

如果你选择不在命令行中设置默认提供程序，系统会提示你选择一个，默认值为 `cdnjs`。

# 更新 `libman.json` 文件

添加完此应用所需的所有文件后，完整的 `libman.json` 文件如下所示：

```json
{
  //https://api.cdnjs.com/libraries?output=human
  //https://api.cdnjs.com/libraries/jquery?output=human
  "version": "1.0",
  "defaultProvider": "cdnjs",
  "defaultDestination": "wwwroot/lib",
  "libraries": [
    {
      "library": "jquery@3.6.0",
      "destination": "wwwroot/lib/jquery",
      "files": [ "jquery.js", "jquery.min.js", "jquery.min.map" ]
    },
    {
      "library": "jquery-validate@1.19.3",
      "destination": "wwwroot/lib/jquery-validation",
      "files": [ "jquery.validate.js", "jquery.validate.min.js", "additional-methods.js",
        "additional-methods.min.js" ]
    },
    {
      "library": "jquery-validation-unobtrusive@3.2.12",
      "destination": "wwwroot/lib/jquery-validation-unobtrusive",
      "files": [ "jquery.validate.unobtrusive.js", "jquery.validate.unobtrusive.min.js" ]
    },
    {
      "library": "bootstrap@5.1.3",
      "destination": "wwwroot/lib/bootstrap",
      "files": [
        "css/bootstrap.css",
        "css/bootstrap.css.map",
        "css/bootstrap.min.css",
        "css/bootstrap.min.css.map",
        "js/bootstrap.bundle.js",
        "js/bootstrap.bundle.js.map",
        "js/bootstrap.bundle.min.js",
        "js/bootstrap.bundle.min.js.map",
        "js/bootstrap.js",
        "js/bootstrap.js.map",
        "js/bootstrap.min.js",
        "js/bootstrap.min.js.map"
      ]
    },
    {
      "library": "font-awesome@5.15.4",
      "destination": "wwwroot/lib/font-awesome/",
      "files": [
        "js/all.js",
        "js/all.min.js",
        "css/all.css",
        "css/all.min.css",
        "sprites/brands.svg",
        "sprites/regular.svg",
        "sprites/solid.svg",
        "webfonts/fa-brands-400.eot",
        "webfonts/fa-brands-400.svg",
        "webfonts/fa-brands-400.ttf",
        "webfonts/fa-brands-400.woff",
        "webfonts/fa-brands-400.woff2",
        "webfonts/fa-regular-400.eot",
        "webfonts/fa-regular-400.svg",
        "webfonts/fa-regular-400.ttf",
        "webfonts/fa-regular-400.woff",
        "webfonts/fa-regular-400.woff2",
        "webfonts/fa-solid-900.eot",
        "webfonts/fa-solid-900.svg",
        "webfonts/fa-solid-900.ttf",
        "webfonts/fa-solid-900.woff",
        "webfonts/fa-solid-900.woff2"
      ]
    }
  ]
}
```

保存文件后（在 Visual Studio 中），文件将被加载到项目的 `wwwroot\lib` 文件夹中。如果从命令行运行，请输入以下命令以重新加载所有文件：

`libman restore`

还有其他命令行选项可用。输入 `libman -h` 可查看所有选项。

# 更新 JavaScript 和 CSS 引用

由于 JavaScript 和 CSS 库的位置发生了变化，需要更新分部视图。此时还将添加 `<environment>` 和 `<link>` 标签帮助程序。首先将 `_Head.cshtml` 文件更新为以下内容：

```html
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>@ViewData["Title"] - AutoLot.Web</title>

<environment include="Development">
  <link rel="stylesheet" href="~/lib/bootstrap/css/bootstrap.css" asp-append-version="true" />
  <link rel="stylesheet" href="~/lib/font-awesome/css/all.css" asp-append-version="true"/>
</environment>
```



```html
<environment>
```

```html
<environment exclude="Development">
```

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/bootstrap/5.1.3/css/bootstrap.min.css"
      asp-fallback-href="~/lib/bootstrap/css/bootstrap.min.css"
      asp-append-version="true"
      asp-fallback-test-class="sr-only"
      asp-fallback-test-property="position"
      asp-fallback-test-value="absolute"
      asp-suppress-fallback-integrity="true"
      crossorigin="anonymous"
      integrity="sha512-GQGU0fMMi238uA+a/bdWJfpUGKUkBdgfFdgBm72SUQ6BeyWjoY/ton0tEjH+OSH9iP4Dfh+7HM0I9f5eR0L/4w=="/>
```

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.4/css/all.min.css"
      asp-fallback-href="~/lib/font-awesome/css/all.min.css"
      asp-append-version="true"
      asp-fallback-test-class="fab"
      asp-fallback-test-property="display"
      asp-fallback-test-value="inline-block"
      asp-suppress-fallback-integrity="true"
      crossorigin="anonymous"
      integrity="sha512-1ycn6IcaQQ40/MKBW2W4Rhis/DbILU74C1vSrLJxCq57o941Ym01SwNsOMqvEBFlcgUa6xLiPY/NS5R+E6ztJQ=="/>
```

```html
</environment>
```

```html
<link rel="stylesheet" href="~/css/site.css" asp-append-version="true" />
```

```html
<link rel="stylesheet" href="~/AutoLot.Web.styles.css" asp-append-version="true" />
```

接下来，更新 `_JavaScriptFiles.cshtml` 以更改位置，并添加 `<environment>` 和 `<script>` 标签帮助器。

```html
<environment include="Development">
    <script src="~/lib/jquery/jquery.js" asp-append-version="true"></script>
    <script src="~/lib/bootstrap/js/bootstrap.bundle.js" asp-append-version="true"></script>
</environment>
```

```html
<environment exclude="Development">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.6.0/jquery.min.js"
            asp-append-version="true"
            asp-fallback-src="~/lib/jquery/jquery.min.js"
            asp-fallback-test="window.jQuery"
            asp-suppress-fallback-integrity="true"
            crossorigin="anonymous"
            integrity="sha512-894YE6QWD5I59HgZOGReFYm4dnWc1Qt5NtvYSaNcOP+u1T9qYdvdihz0PPSiiqn+//3e7Jo4EaG7TubfWGUrMQ==">
    </script>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/js/bootstrap.bundle.min.js"
            asp-append-version="true"
            asp-fallback-src="~/lib/bootstrap/js/bootstrap.bundle.min.js"
            asp-fallback-test="window.jQuery && window.jQuery.fn && window.jQuery.fn.modal"
            asp-suppress-fallback-integrity="true"
            crossorigin="anonymous"
            integrity="sha384-ka7Sk0Gln4gmtz2MlQnikT1wXgYsOg+OMhuP+IlRH9sENBO0LRn5q+8nbTov4+1p">
    </script>
</environment>
```

```html
<script src="~/js/site.js" asp-append-version="true"></script>
```

最后的更改是更新 `jquery.validation` 的位置，并在 `_ValidationScriptsPartial.cshtml` 分部视图中添加 `<environment>` 和 `<script>` 标签帮助器。

```html
<environment include="Development,Local">
    <script src="~/lib/jquery-validation/jquery.validate.js" asp-append-version="true"></script>
    <script src="~/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.js" asp-append-version="true"></script>
</environment>
```

```html
<environment exclude="Development,Local">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery-validate/1.19.3/jquery.validate.min.js"
            asp-fallback-src="~/lib/jquery-validation/jquery.validate.min.js"
            asp-fallback-test="window.jQuery && window.jQuery.validator"
            crossorigin="anonymous"
            integrity="sha512-37T7leoNS06R80c8Ulq7cdCDU5MNQBwlYoy1TX/WUsLFC2eYNqtKlV0QjH7r8JpG/S0GUMZwebnVFLPd6SU5yg==">
    </script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery-validation-unobtrusive/3.2.12/jquery.validate.unobtrusive.min.js"
            asp-fallback-src="~/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.min.js"
            asp-fallback-test="window.jQuery && window.jQuery.validator && window.jQuery.validator.unobtrusive"
            crossorigin="anonymous"
            integrity="sha512-o6XqxgrUsKmchwy9G5VRNWSSxTS4Urr4loO6/0hYdpWmFUfHqGzawGxeQGMDqYzxjY9sbktPbNlkIQJWagVZQg==">
    </script>
</environment>
```



# 添加并配置 WebOptimizer

打开 `AutoLot.Web` 项目中的 `Program.cs` 文件，并添加以下代码行（放在 `app.UseStaticFiles()` 调用之前）：

```
app.UseWebOptimizer();
```

下一步是配置需要压缩和捆绑的内容。开源库已通过库管理器下载了压缩版本，因此唯一需要压缩的文件是项目特定的文件，包括使用 CSS 隔离时生成的 CSS 文件。在 `Program.cs` 文件中，在 `var app = builder.Build()` 之前添加以下代码块：

```
if (builder.Environment.IsDevelopment() || builder.Environment.IsEnvironment("Local"))
{
    builder.Services.AddWebOptimizer(false,false);
    /*
    builder.Services.AddWebOptimizer(options =>
    {
        options.MinifyCssFiles("AutoLot.Web.styles.css");
        options.MinifyCssFiles("css/site.css");
        options.MinifyJsFiles("js/site.js");
    });
    */
}
else
{
    builder.Services.AddWebOptimizer(options =>
    {
        options.MinifyCssFiles("AutoLot.Web.styles.css");
        options.MinifyCssFiles("css/site.css");
        options.MinifyJsFiles("js/site.js");
    });
}
```

在开发环境中，代码已设置好，你可以注释/取消注释不同的选项，以便在不切换到生产环境的情况下模拟生产环境。

最后一步是将 WebOptimizer 标签助手添加到系统中。将以下代码行添加到 `_ViewImports.cshtml` 文件的末尾：

```
@addTagHelper *, WebOptimizer.Core
```

## 标签助手

Razor Pages 视图（以及布局和部分视图）也支持标签助手。它们的功能与 MVC 应用程序中的相同，只有少数差异。任何涉及路由的标签助手都使用以页面为中心的属性，而不是以 MVC 为中心的属性。表 34-1 列出了使用路由的标签助手、它们对应的 HTML 助手以及可用的 Razor Page 属性。差异将在表格之后详细说明。

**表 34-1.** 常用的内置标签助手

| 标签助手 | HTML 助手 | 可用属性 |
|---|---|---|
| Form | `Html.BeginForm` `Html.BeginRouteForm` `Html.AntiForgeryToken` | `asp-route`—用于命名路由（不能与 controller、page 或 action 属性一起使用）。`asp-antiforgery`—是否应添加防伪令牌（默认为 true）。`asp-area`—区域的名称。`asp-route-<ParameterName>`—将参数添加到路由，例如 `asp-route-id="1"`。`asp-page`—Razor Page 的名称。`asp-page-handler`—Razor Page 处理程序的名称。`asp-all-route-data`—用于附加路由值的字典。 |
| Form Action（按钮或 input type=image） | 无 | `asp-route`—用于命名路由（不能与 controller、page 或 action 属性一起使用）。`asp-antiforgery`—是否应添加防伪令牌（默认为 true）。`asp-area`—区域的名称。`asp-route-<ParameterName>`—将参数添加到路由，例如 `asp-route-id="1"`。`asp-page`—Razor Page 的名称。`asp-page-handler`—Razor Page 处理程序的名称。`asp-all-route-data`—用于附加路由值的字典。 |
| Anchor | `Html.ActionLink` | `asp-route`—用于命名路由（不能与 controller、page 或 action 属性一起使用）。`asp-area`—区域的名称。`asp-protocol`—HTTP 或 HTTPS。`asp-fragment`—URL 片段。`asp-host`—主机名。`asp-route-<ParameterName>`—将参数添加到路由，例如 `asp-route-id="1"`。`asp-page`—Razor Page 的名称。`asp-page-handler`—Razor Page 处理程序的名称。`asp-all-route-data`—用于附加路由值的字典。 |

## 启用标签助手

必须在项目的 `_ViewImports.html` 文件中通过添加以下代码行来启用标签助手（默认模板已添加）：

```
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

## Form 标签助手

在 Razor Pages 中，`<form>` 标签助手使用 `asp-page` 而不是 `asp-controller` 和 `asp-action`：

```
<form method="post" asp-page="Edit" asp-route-id="@Model.Entity.Id" >
    <!-- 为简洁起见省略了内容 -->
</form>
```

另一个可用的选项是指定页面处理程序方法的名称。当修改



# 命名规范与标签助手

## 命名规范

必须遵循`On<Verb><CustomName>()`（如`OnPostCreateNewCar()`）或`On<Verb><CustomName>Async()`（如`OnPostCreateNewCarAsync()`）的格式。当 HTTP POST 方法被重命名后，处理程序方法的指定方式如下：

```html
<form method="post" asp-page="Create" asp-page-handler="CreateNewCar">
    <!-- 为简洁起见，此处省略 -->
</form>
```

## 第 34 章 ■ 使用 Razor Pages 的 Web 应用程序

所有 Razor Page HTTP POST 处理程序方法会自动检查防伪造令牌，该令牌在使用`<form>`标签助手时会被添加。

### 表单操作按钮/图像标签助手

表单操作标签助手用于按钮和图像，以更改包含它们的表单的操作，并支持与`<form>`标签助手相同的方式使用`asp-page`和`asp-page-handler`属性。

```html
<button type="submit" asp-page="Create">索引</button>
```

### 锚点标签助手

`<anchor>`标签助手替代了`Html.ActionLink` HTML 助手，并使用许多与`<form>`标签助手相同的路由标签。例如，要为`RazorSyntax`视图创建链接，请使用以下代码：

```html
<a class="nav-link text-dark" asp-area="" asp-page="/RazorSyntax">Razor 语法</a>
```

要为`RazorSyntax`页面添加导航菜单项，请将`_Menu.cshtml`更新为以下内容，在"首页"和"隐私"菜单项之间添加新的菜单项：

```html
...
<li class="nav-item">
    <a class="nav-link text-dark" asp-area="" asp-page="/Index">首页</a>
</li>
<li class="nav-item">
    <a class="nav-link text-dark" asp-area="" asp-page="/RazorSyntax">Razor 语法 <i class="fas fa-cut"></i></a>
</li>
<li class="nav-item">
    <a class="nav-link text-dark" asp-area="" asp-page="/Privacy">隐私</a>
</li>
```

锚点标签助手可以与视图模型结合使用。例如，使用`RazorSyntax`页面中的`Car`实例，以下锚点标签会路由到`Details`页面，并将`Id`作为路由参数传递：

```html
<a asp-page="Cars/Details" asp-route-id="@Model.Entity.Id">@Model.Entity.PetName</a>
```

## 自定义标签助手

为 Razor Pages 构建自定义标签助手与为 MVC 应用程序构建它们非常相似。它们都继承自`TagHelper`，并且必须实现`Process()`方法。对于`AutoLot.Web`，与 MVC 版本的区别在于链接的创建方式，因为路由不同。在开始之前，请将以下全局 using 语句添加到`GlobalUsings.cs`文件中：

```csharp
global using Microsoft.AspNetCore.Mvc.Infrastructure;
global using Microsoft.AspNetCore.Mvc.Routing;
global using Microsoft.AspNetCore.Razor.TagHelpers;
global using Microsoft.Extensions.DependencyInjection.Extensions;
```

### 更新 Program.cs

我们需要再次使用`UrlHelperFactory`和`IActionContextAccessor`来基于路由创建链接。要从非`PageModel`派生类创建`UrlFactory`的实例，必须将`IActionContextAccessor`添加到服务集合中。在`Program.cs`中调用以下行，将`IActionContextAccessor`添加到服务集合中：

```csharp
builder.Services.TryAddSingleton<IActionContextAccessor, ActionContextAccessor>();
```

### 创建基类

在`AutoLot.Web`项目的根目录中创建一个名为`TagHelpers`的新文件夹。在此文件夹中，创建一个名为`Base`的新文件夹，并在该文件夹中创建一个名为`ItemLinkTagHelperBase.cs`的类，将类设置为`public`和`abstract`，并继承自`TagHelper`：

```csharp
namespace AutoLot.Web.TagHelpers.Base;

public abstract class ItemLinkTagHelperBase : TagHelper
{
}
```

添加一个接受`IActionContextAccessor`和`IUrlHelperFactory`实例的构造函数。使用`UrlHelperFactory`与`ActionContextAccessor`创建`IUrlHelper`的实例，并将其存储在类级变量中。代码如下所示：

```csharp
protected readonly IUrlHelper UrlHelper;

protected ItemLinkTagHelperBase(IActionContextAccessor contextAccessor, IUrlHelperFactory urlHelperFactory)
{
    UrlHelper = urlHelperFactory.GetUrlHelper(contextAccessor.ActionContext);
}
```

在构造函数中，使用`contextAccessor`实例获取当前页面并将其赋值给一个类级变量。



##### 排版后的内容

`level` 字段。页面路由值的格式为 `<目录>/<页面名称>`，例如 `Cars/Index`：该字符串会被拆分以仅获取目录名称：

```
protected readonly IUrlHelper UrlHelper;

private readonly string _pageName;

protected ItemLinkTagHelperBase(IActionContextAccessor contextAccessor, IUrlHelperFactory urlHelperFactory)
{
    UrlHelper = urlHelperFactory.GetUrlHelper(contextAccessor.ActionContext);
    _pageName = contextAccessor.ActionContext.ActionDescriptor.RouteValues["page"]?.Split("/", StringSplitOptions.RemoveEmptyEntries)[0];
}
```

添加一个受保护的属性，以便派生类可以指定路由的操作名称：

```
protected string ActionName { get; set; }
```

添加一个公共属性来保存项目的 Id，如下所示：

```
public int? ItemId { get; set; }
```

提醒一下，自定义标签帮助程序上的公共属性会作为标签上的 HTML 属性公开。命名约定是将属性名称转换为小写连字符形式（lower-kabob-casing）。这意味着每个大写字母都会转换为小写，并且在每个被转换为小写的字母（首字母除外）之前插入连字符（`-`）。这会将 `ItemId` 转换为 `item-id`（就像烤肉串上的单词一样）。

派生类会调用 `BuildContent()` 方法来构建要渲染的 HTML，以替代标签帮助程序：

```
protected void BuildContent(TagHelperOutput output, string cssClassName, string displayText, string fontAwesomeName)
{
    output.TagName = "a";
    var target = (ItemId.HasValue)
        ? UrlHelper.Page($"/{_pageName}/{ActionName}", new { id = ItemId })
        : UrlHelper.Page($"/{_pageName}/{ActionName}");
    output.Attributes.SetAttribute("href", target);
    output.Attributes.Add("class", cssClassName);
    output.Content.AppendHtml($@"{displayText} <i class=""fas fa-{fontAwesomeName}""></i>");
}
```

第一行将标签更改为锚点标签。接下来使用 `UrlHelper.Page()` 静态方法生成路由，如果存在路由参数则包含该参数。接下来的两行将锚点标签的 HREF 设置为生成的路由，并添加 CSS 类名。最后一行添加显示文本和一个 Font Awesome 字体，作为显示给用户的文本。

作为最后一步，将以下全局 using 语句添加到 `GlobalUsings.cs` 文件中：

```
global using AutoLot.Web.TagHelpers.Base;
```

## 项目详情标签帮助程序

在 `TagHelpers` 文件夹中创建一个名为 `ItemDetailsTagHelper.cs` 的新类。将该类设为公共类，并继承自 `ItemLinkTagHelperBase`。

```
namespace AutoLot.Web.TagHelpers;

public class ItemDetailsTagHelper : ItemLinkTagHelperBase
{
}
```

添加一个构造函数，用于接收所需的对象实例并将其传递给基类。构造函数还需要分配 `ActionName`：

```
public ItemDetailsTagHelper(IActionContextAccessor contextAccessor, IUrlHelperFactory urlHelperFactory)
    : base(contextAccessor, urlHelperFactory)
{
    ActionName = "Details";
}
```

重写 `Process()` 方法，调用基类中的 `BuildContent()` 方法。

```
public override void Process(TagHelperContext context, TagHelperOutput output)
{
    BuildContent(output, "text-info", "Details", "info-circle");
}
```

这将创建一个详情链接，使用 CSS 类 `text-info`、文本“Details”以及 Font Awesome 的 info 图标：

```
<a asp-page="Cars/Details" asp-route-id="5" class="text-info">Details <i class="fas fa-info-circle"></i></a>
```

调用标签帮助程序时，会去掉 `TagHelper` 后缀，并将类名的剩余部分转换为小写连字符形式。在这种情况下，HTML 标签是 `<item-details>`。`asp-route-id` 的值来自标签帮助程序上的 `item-id` 属性：

```
<item-details item-id="@item.Id"></item-details>
```

## 项目删除标签帮助程序

在 `TagHelpers` 文件夹中创建一个名为 `ItemDeleteTagHelper.cs` 的新类。将该类设为公共类，并继承自 `ItemLinkTagHelperBase`。添加构造函数以接收所需的对象实例，并使用 `DeleteAsync()` 方法名称设置 `ActionName`：

```
public ItemDeleteTagHelper(IActionContextAccessor contextAccessor, IUrlHelperFactory urlHelperFactory)
    : base(contextAccessor, urlHelperFactory)
{
    ActionName = "DeleteAsync";
}
```


```csharp
IUrlHelperFactory urlHelperFactory)

: base(contextAccessor, urlHelperFactory)

{

ActionName = "Delete";

}
```

重写 `Process()` 方法，调用基类中的 `BuildContent()` 方法。

```csharp
public override void Process(TagHelperContext context, TagHelperOutput output)

{

BuildContent(output,"text-danger","Delete","trash");

}
```

这将创建带有 Font Awesome 垃圾桶图标的删除链接。

```html
<a asp-page="Cars/Delete" asp-route-id="5" class="text-danger">Delete <i class="fas fa-trash"></i></a>
```

`asp-route-id` 的值来自标签帮助器上的 `item-id` 属性：

```html
<item-delete item-id="@item.Id"></item-delete>
```

## 项目编辑标签帮助器

在 `TagHelpers` 文件夹中创建一个名为 `ItemEditTagHelper.cs` 的新类。将类设为公开，继承自 `ItemLinkTagHelperBase`，并添加将 `Edit` 赋值为 `ActionName` 的构造函数：

```csharp
namespace AutoLot.Web.TagHelpers;

public class ItemEditTagHelper : ItemLinkTagHelperBase

{

public ItemEditTagHelper(

IActionContextAccessor contextAccessor,

IUrlHelperFactory urlHelperFactory)

: base(contextAccessor, urlHelperFactory)

{

ActionName = "Edit";

}

}
```

重写 `Process()` 方法，调用基类中的 `BuildContent()` 方法。

```csharp
public override void Process(TagHelperContext context, TagHelperOutput output)

{

BuildContent(output,"text-warning","Edit","edit");

}
```

这将创建带有 Font Awesome 铅笔图标的编辑链接：

```html
<a asp-page="Edit" asp-route-id="5" class="text-warning">Edit <i class="fas fa-edit"></i></a>
```

`asp-route-id` 的值来自标签帮助器上的 `item-id` 属性：

```html
<item-edit item-id="@item.Id"></item-edit>
```

## 项目创建标签帮助器

在 `TagHelpers` 文件夹中创建一个名为 `ItemCreateTagHelper.cs` 的新类。将类设为公开，继承自 `ItemLinkTagHelperBase`，并添加将 `Create` 赋值为 `ActionName` 的构造函数：

```csharp
namespace AutoLot.Web.TagHelpers;

public class ItemCreateTagHelper : ItemLinkTagHelperBase

{

public ItemCreateTagHelper(

IActionContextAccessor contextAccessor,

IUrlHelperFactory urlHelperFactory)

: base(contextAccessor, urlHelperFactory)

{

ActionName = "Create";

}

}
```

重写 `Process()` 方法，调用基类中的 `BuildContent()` 方法。

```csharp
public override void Process(TagHelperContext context, TagHelperOutput output)

{

BuildContent(output,"text-success","Create New","plus");

}
```

这将创建带有 Font Awesome 加号图标的创建链接：

```html
<a asp-page="Cars/Create" class="text-warning">Create New <i class="fas fa-plus"></i></a>
```

创建操作没有路由参数：

```html
<item-create></item-create>
```

## 项目列表标签帮助器

在 `TagHelpers` 文件夹中创建一个名为 `ItemListTagHelper.cs` 的新类。将类设为公开，继承自 `ItemLinkTagHelperBase`，并添加将 `List` 赋值为 `ActionName` 的构造函数：

```csharp
namespace AutoLot.Web.TagHelpers;

public class ItemListTagHelper : ItemLinkTagHelperBase

{

public ItemListTagHelper(

IActionContextAccessor contextAccessor,

IUrlHelperFactory urlHelperFactory)

: base(contextAccessor, urlHelperFactory)

{

ActionName = "IndexAsync";

}

}
```

重写 `Process()` 方法，调用基类中的 `BuildContent()` 方法。

```csharp
public override void Process(TagHelperContext context, TagHelperOutput output)

{

BuildContent(output,"text-default","Back to List","list");

}
```

这将创建带有 Font Awesome 加号图标的索引链接：

```html
<a asp-page="Cars/Index" class="text-default">Back to list <i class="fas fa-list"></i></a>
```

创建操作没有路由参数：

```html
<item-list></item-list>
```

## 使自定义标签帮助器可见

要使自定义标签帮助器可见，必须对任何使用这些标签帮助器的视图执行 `@addTagHelper` 命令，或将其添加到 `_ViewImports.cshtml` 文件中。打开 `Views` 文件夹根目录下的 `_ViewImports.cshtml` 文件，并添加以下行：

```razor
@addTagHelper *, AutoLot.Web
```

## Cars Razor Pages
```


接下来，我们将创建一个基类，用于处理所有页面中的通用代码。在开始之前，请将以下全局 using 语句添加到 `GlobalUsings.cs` 文件中：

```csharp
global using AutoLot.Models.Entities.Base;
```

## `BasePageModel` 类

在 `Pages` 目录中新建一个名为 `Base` 的子目录。在该子目录中，添加一个名为 `BasePageModel` 的新类。将其设为抽象类、泛型类（接受一个实体类型用于数据访问，以及一个类类型用于日志记录），并继承自 `PageModel`：

```csharp
namespace AutoLot.Web.Pages.Base;

public abstract class BasePageModel<TEntity, TPageModel> : PageModel
    where TEntity : BaseEntity, new()
{
}
```

接下来，添加一个受保护的构造函数，该函数接受一个 `IAppLogging<TPageModel>` 实例、一个 `IDataServiceBase<TEntity>` 实例以及一个用于页面标题的字符串。接口实例被赋值给受保护的类字段，字符串被赋值给 `Title` 的 `ViewData` 属性。

```csharp
protected readonly IAppLogging<TPageModel> AppLoggingInstance;
protected readonly IDataServiceBase<TEntity> DataService;

[ViewData]
public string Title { get; init; }

protected BasePageModel(
    IAppLogging<TPageModel> appLogging,
    IDataServiceBase<TEntity> dataService,
    string pageTitle)
{
    AppLoggingInstance = appLogging;
    DataService = dataService;
    Title = pageTitle;
}
```

基类包含三个公共属性：一个作为 `BindProperty` 的 `TEntity` 实例、一个用于查找值的 `SelectList`，以及一个用于在视图中错误横幅中显示消息的 `Error` 属性：

```csharp
[BindProperty]
public TEntity Entity { get; set; }

public SelectList LookupValues { get; set; }

public string Error { get; set; }
```

接下来，添加一个方法，该方法接受一个 `IDataServiceBase` 实例、`dataValue` 和 `dataText` 属性名称，并构建 `SelectList`：

```csharp
protected async Task GetLookupValuesAsync<TLookupEntity>(
    IDataServiceBase<TLookupEntity> lookupService, string lookupKey, string lookupDisplay)
    where TLookupEntity : BaseEntity, new()
{
    LookupValues = new(await lookupService.GetAllAsync(), lookupKey, lookupDisplay);
}
```

`GetOneAsync()` 方法尝试通过 `Id` 获取 `TEntity` 记录。如果 `id` 参数为 `null` 或无法找到记录，则设置 `Error` 属性。否则，将记录赋值给 `Entity` 的 `BindProperty`：

```csharp
protected async Task GetOneAsync(int? id)
{
    if (!id.HasValue)
    {
        Error = "Invalid request";
        Entity = null;
        return;
    }

    Entity = await DataService.FindAsync(id.Value);
    if (Entity == null)
    {
        Error = "Not found";
        return;
    }

    Error = string.Empty;
}
```

`SaveOneAsync()` 方法检查 `ModelState` 的有效性，然后尝试保存或更新记录。如果 `ModelState` 无效，则数据会在视图中显示，供用户修正。如果在保存/更新调用期间发生错误，异常消息会被添加到 `Error` 属性和 `ModelState` 中，然后将视图返回给用户。该方法接受一个 `Func<TEntity, bool, Task<TEntity>>` 参数，以便可以同时用于 `AddAsync()` 和 `UpdateAsync()`：

```csharp
protected virtual async Task<IActionResult> SaveOneAsync(Func<TEntity, bool, Task<TEntity>> persistenceTask)
{
    if (!ModelState.IsValid)
    {
        return Page();
    }

    try
    {
        await persistenceTask(Entity, true);
    }
    catch (Exception ex)
    {
        Error = ex.Message;
        ModelState.AddModelError(string.Empty, ex.Message);
        AppLoggingInstance.LogAppError(ex, "An error occurred");
        return Page();
    }

    return RedirectToPage("./Details", new { id = Entity.Id });
}
```

`SaveWithLookupAsync()` 方法执行与 `SaveOneAsync()` 相同的过程，但在必要时还会重新填充 `SelectList`。它接受用于获取查找值的数据服务，以及用于构建 `SelectList` 的 `dataValue` 和 `dataText` 属性名称：

```csharp
protected virtual async Task<IActionResult> SaveWithLookupAsync<TLookupEntity>(
    Func<TEntity, bool, Task<TEntity>> persistenceTask,
    IDataServiceBase<TLookupEntity> lookupService, string lookupKey, string lookupDisplay)
    where TLookupEntity : BaseEntity, new()
{
    if (!ModelState.IsValid)
    {
        // 方法体未完整提供，此处保留原样
    }
}
```



```csharp
await GetLookupValuesAsync(lookupService, lookupKey, lookupDisplay);

return Page();

}

try

{

await persistenceTask(Entity, true);

}

catch (Exception ex)

{

Error = ex.Message;

ModelState.AddModelError(string.Empty, ex.Message);

await GetLookupValuesAsync(lookupService, lookupKey, lookupDisplay);

AppLoggingInstance.LogAppError(ex, "An error occurred");

return Page();

}

return RedirectToPage("./Details", new { id = Entity.Id });

}
```

