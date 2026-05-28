# 5. 使用 ASP.NET Core MVC 构建 SpyStore 应用程序

上一章构建了 Core MVC Web 应用程序项目以及 SpyStore MVC 应用程序所需的基础设施，并涵盖了许多 Core MVC 概念。本章几乎完全基于代码，但也涵盖了 Core MVC 的两个最新功能——标签助手和视图组件。

注意：本章从上一章结束的地方开始。可下载代码中有一个名为 `Start` 的文件夹，其中包含第 4 章的完整代码。

## 标记帮助程序

标记帮助程序是 Core MVC 中的一项新功能，极大地改善了 MVC 视图的开发体验和可读性。与作为 Razor 方法调用的 HTML 帮助程序不同，标记帮助程序是添加到 HTML 元素上的属性。标记帮助程序封装了用于塑造所附加元素的服务器端代码。如果你使用 Visual Studio 进行开发，那么内置标记帮助程序还能额外提供 IntelliSense 支持。

例如，以下 HTML 帮助程序为客户端的 `FullName` 创建了一个标签：

```
@Html.Label("FullName","Full Name:",new {@class="customer"})
```

这会生成以下 HTML：

```
Full Name:
```

对于一直使用 ASP.NET MVC 和 Razor 的 C# 开发者来说，HTML 帮助程序语法是可以理解的。但它并不直观，尤其对于从事 HTML/CSS/JavaScript 而非 C# 开发的人员而言。

对应的标记帮助程序在视图中编写如下：

```
Full Name:
```

这会生成相同的输出。并且，如果 `FullName` 属性包含 `Display` 特性（它确实包含），那么以下标记将使用该特性上的 `Name` 属性来生成相同的输出：

```

```

有许多内置的标记帮助程序，它们被设计用来替代各自的 HTML 帮助程序。然而，并非所有 HTML 帮助程序都有对应的标记帮助程序。表 5-1 列出了可用的标记帮助程序、它们对应的 HTML 帮助程序以及可用的属性。除已讨论过的标签标记帮助程序外，其余每个将在后续章节中解释。

表 5-1. 内置标记帮助程序

| 标记帮助程序 | HTML 帮助程序 | 可用属性 |
| :--- | :--- | :--- |
| `Form` | `Html.BeginForm` `Html.BeginRouteForm` `Html.AntiForgeryToken` | `asp-route` – 用于命名路由（不能与控制器或操作属性同时使用）<br>`asp-antiforgery` – 是否应添加防伪令牌<br>`asp-area` – 区域名称<br>`asp-controller` – 定义控制器<br>`asp-action` – 定义操作<br>`asp-route-<ParameterName>` – 向路由添加参数，例如 `asp-route-id="1"`<br>`asp-all-route-data` – 用于额外路由值的字典<br>自动添加 `antiforgery` 令牌 |
| `Anchor` | `Html.ActionLink` | `asp-route` – 用于命名路由（不能与控制器或操作属性同时使用）<br>`asp-area` – 区域名称<br>`asp-controller` – 定义控制器<br>`asp-action` – 定义操作<br>`asp-protocol` – http 或 https<br>`asp-fragment` – URL 片段<br>`asp-host` – 主机名<br>`asp-route-<ParameterName>` – 向路由添加参数，例如 `asp-route-id="1"`<br>`asp-all-route-data` – 用于额外路由值的字典 |
| `Input` | `Html.TextBox`/`TextBoxFor` `Html.Editor`/`EditorFor` | `asp-for` – 一个模型属性。可以导航模型 `(Customer.Address.AddressLine1)` 并使用表达式 `(asp-for="@localVariable")`<br>`id` 和 `name` 属性自动生成<br>任何 HTML5 `data-val` 属性自动生成 |
| `TextArea` | `Html.TextAreaFor` | `asp-for` – 一个模型属性。可以导航模型 `(Customer.Address.Description)` 并使用表达式 `(asp-for="@localVariable")`<br>`id` 和 `name` 属性自动生成<br>任何 HTML5 `data-val` 属性自动生成 |
| `Label` | `Html.LabelFor` | `asp-for` – 一个模型属性。可以导航模型 `(Customer.Address.AddressLine1)` 并使用表达式 `(asp-for="@localVariable")` |
| `Select` | `Html.DropDownListFor` `Html.ListBoxFor` | `asp-for` – 一个模型属性。可以导航模型 `(Customer.Address.AddressLine1)` 并使用表达式 `(asp-for="@localVariable")`<br>`asp-items` – 指定 `options` 元素<br>自动生成 `selected="selected"` 属性<br>`id` 和 `name` 属性自动生成<br>任何 HTML5 `data-val` 属性自动生成 |
| `Validation Message (Span)` | `Html.ValidationMessageFor` | `asp-validation-for` – 一个模型属性。可以导航模型 `(Customer.Address.AddressLine1)` 并使用表达式 `(asp-for="@localVariable")`<br>向 `span` 添加 `data-valmsg-for` 属性 |
| `Validation Summary (Div)` | `Html.ValidationSummaryFor` | `asp-validation-summary` – 选择 `All`、`ModelOnly` 或 `None` 之一<br>向 `div` 添加 `data-valmsg-summry` 属性 |
| `Link` | `N/A` | `asp-append-version` – 向文件名追加版本号<br>`asp-fallback-href` – 主文件不可用时使用的回退文件；通常与 CDN 源一起使用<br>`asp-fallback-href-include` – 回退时包含的文件 glob 列表<br>`asp-fallback-href-exclude` – 回退时排除的文件 glob 列表<br>`asp-fallback-test-*` – 用于回退测试的属性。包括 `class`、`property` 和 `value`<br>`asp-href-include` – 要包含的文件 glob 模式<br>`asp-href-exclude` – 要排除的文件 glob 模式 |
| `Script` | `N/A` | `asp-append-version` – 向文件名追加版本号<br>`asp-fallback-src` – 主文件不可用时使用的回退文件；通常与 CDN 源一起使用<br>`asp-fallback-src-include` – 回退时包含的文件 glob 列表<br>`asp-fallback-src-exclude` – 回退时排除的文件 glob 列表<br>`asp-fallback-test` – 回退测试中使用的脚本方法<br>`asp-src-include` – 要包含的文件 glob 模式<br>`asp-src-exclude` – 要排除的文件 glob 模式 |
| `Image` | `N/A` | `asp-append-version` – 向文件名追加版本号 |
| `Environment` | `N/A` | `name` – `Development`、`Staging` 或 `Production` 之一 |

除了预置的标记帮助程序外，还可以创建自定义标记帮助程序。

### 启用标记帮助程序

标记帮助程序与任何其他代码一样，必须对想要使用它们的代码可见。`_ViewImports.html` 文件包含以下行：

```
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

# 标记帮助程序

这使得 `Microsoft.AspNetCore.Mvc.TagHelpers` 程序集（包含所有内置标记帮助程序）中的所有标记帮助程序对所有视图可用。

## 表单标记帮助程序

表单标记帮助程序替代了 `Html.BeginForm` 和 `Html.BeginRouteForm` HTML 帮助程序。例如，要创建一个表单，该表单提交到 `CartController` 上 `AddToCart` 操作的 HTTP `Post` 版本，并带有两个参数 `CustomerId` 和 `ProductId`，请使用以下代码：

如果 `Form` 标签是由 `CartController` 的 `AddToCart` 操作的 HTTP `Get` 版本在视图中呈现的，那么 `asp-controller` 和 `asp-action` 属性是可选的。如表 5-1 所述，防伪令牌默认由表单标记帮助程序自动呈现。

## 定位点标记帮助程序

定位点标记帮助程序替代了 `Html.ActionLink` HTML 帮助程序。例如，要为站点菜单创建一个链接，请使用以下代码：

```html
<a asp-controller="Products" asp-action="ProductList" asp-route-id="@item.Id">
    @item.CategoryName
</a>
```

标记帮助程序使用 `ProductsController`、`ProductList` 操作方法以及 `Id` 的当前值，从路由表创建 URL。`CategoryName` 属性成为定位点标签文本。生成的 URL 如下所示：

```html
<a href="/Products/ProductList/42">Communications</a>
```

## 输入标记帮助程序

输入标记帮助程序是标记帮助程序中功能最丰富的。除了自动生成 HTML `id` 和 `name` 属性以及任何 HTML5 `data-val` 验证属性外，该标记帮助程序还会根据目标属性的数据类型构建适当的 HTML 标记。表 5-2 列出了根据属性的 .NET 类型创建的 HTML 类型。

**表 5-2. 使用输入标记帮助程序从 .NET 类型生成的 HTML 类型**

| .NET 类型 | 生成的 HTML 类型 |
| --- | --- |
| `Bool` | `type="checkbox"` |
| `String` | `type="text"` |
| `DateTime` | `type="datetime"` |
| `Byte, Int, Single, Double` | `type="number"` |

此外，输入标签帮助程序会根据数据注释添加 HTML5 类型属性。表 5-3 列出了一些最常见的注释及其生成的 HTML5 类型属性。

**表 5-3. 从 .NET 数据注释生成的 HTML5 类型属性**

| .NET 数据注释 | 生成的 HTML5 类型属性 |
| --- | --- |
| `EmailAddress` | `type="email"` |
| `Url` | `type="url"` |
| `HiddenInput` | `type="hidden"` |
| `Phone` | `type="tel"` |
| `DataType(DataType.Password)` | `type="password"` |
| `DataType(DataType.Date)` | `type="date"` |
| `DataType(DataType.Time)` | `type="time"` |

例如，要显示一个用于编辑模型中 `Quantity` 值的文本框，请输入以下内容：

```html
<input asp-for="Quantity" />
```

假设 `Quantity` 字段的值为 `3`，则会生成以下 HTML：

```html
<input id="Quantity" name="Quantity" type="number" value="3" />
```

`id`、`name`、`value` 和验证属性都会自动添加。

## 文本区域标签帮助程序

文本区域标签帮助程序会自动添加 `id` 和 `name` 属性，以及为该属性定义的任何 HTML5 验证标签。例如，以下代码行为 `Description` 属性创建了一个 `textarea` 标签：

```html
<textarea asp-for="Description"></textarea>
```

生成的标记如下：

```html
<textarea id="Description" name="Description">伪装成打字机修正液（为简洁起见，省略其余部分）</textarea>
```

## 选择标签帮助程序

选择标签帮助程序根据模型属性和集合构建输入选择标签。与其他输入标签帮助程序一样，`id` 和 `name` 会被添加到标记中，同时还会添加任何 HTML5 `data-val` 属性。如果模型属性值与某个选择列表项的值匹配，则该选项会获得添加到标记中的 selected 属性。

例如，假设一个模型具有名为 `Country` 的属性和名为 `Countries` 的 `SelectList`，列表定义如下：

```csharp
public List<SelectListItem> Countries { get; } = new List<SelectListItem>
{
    new SelectListItem { Value = "MX", Text = "Mexico" },
    new SelectListItem { Value = "CA", Text = "Canada" },
    new SelectListItem { Value = "US", Text = "USA"  },
};
```

以下标记将渲染带有相应选项的 `select` 标签：

```html
<select asp-for="Country" asp-items="Model.Countries"></select>
```

如果 `Country` 属性的值设置为 CA，则会将以下完整标记输出到视图：

```html
<select id="Country" name="Country">
    <option value="MX">Mexico</option>
    <option selected="selected" value="CA">Canada</option>
    <option value="US">USA</option>
</select>
```

这只是选择标签帮助程序的冰山一角。有关更多信息，请参阅此处的文档：[`https://docs.microsoft.com/en-us/aspnet/core/mvc/views/working-with-forms#the-select-tag-helper`](https://docs.microsoft.com/en-us/aspnet/core/mvc/views/working-with-forms#the-select-tag-helper)。

## 验证标签帮助程序

验证消息和验证摘要标签帮助程序与 `Html.ValidationMessageFor` 和 `Html.ValidationSummaryFor` HTML 帮助程序非常相似。前者应用于模型中特定属性的 `span` HTML 标签，后者应用于 `div` 标签，并代表整个模型。验证摘要具有 `All` 错误、`ModelOnly`（排除模型属性上的错误）或 `None` 选项。

以下代码为模型级错误添加了一个验证摘要，并为模型的 `Quantity` 属性添加了一个验证消息：

```html
<div asp-validation-summary="All"></div>
<span asp-validation-for="Quantity"></span>
```

如果存在模型级错误和 `Quantity` 属性上的错误，输出将类似于：

```html
<div class="validation-summary-errors">
    <ul>
        <li>There was an error adding the item to the cart.</li>
    </ul>
</div>
<span class="field-validation-error">Quantity must not be greater than In Stock</span>
```

验证和模型绑定将在本章后面详细讨论。

## 链接和脚本标签帮助程序

链接和脚本标签帮助程序最常用的属性是 `asp-append-version` 和 `asp-fallback-*` 属性。`asp-append-version` 属性将文件的哈希值添加到名称中，以便在文件更改时使缓存失效并重新加载文件。以下是 `asp-append-version` 属性的示例：

```html
<link rel="stylesheet" href="~/css/site.css" asp-append-version="true" />
```

渲染后的代码如下：

```html
<link rel="stylesheet" href="/css/site.css?v=AQAAAAIAAAABAAAA..." />
```

`asp-fallback-*` 属性通常与 CDN 文件源一起使用。例如，以下代码尝试从 Microsoft CDN 加载 `jquery`。如果失败，则加载本地版本：

```html
<script src="https://ajax.aspnetcdn.com/ajax/jquery/jquery-3.3.1.min.js"
        asp-fallback-src="~/lib/jquery/dist/jquery.min.js"
        asp-fallback-test="window.jQuery"
        crossorigin="anonymous"
        integrity="sha384-tsqFSSRq/uGbPpaUzdzB9TQxdC6oDokdQGRB1+8zC/+NSukr83HveUZ3ynjTnwm">
</script>
```

## 图像标签助手

图像标签助手提供了 `asp-append-version` 属性，其工作原理与链接和脚本标签助手中描述的一致。

## 环境标签助手

环境标签助手通常用于根据网站当前运行的环境来有条件地加载文件。以下代码将在开发环境中加载未压缩的文件，在预发布或生产环境中加载压缩后的版本：

```html
<environment include="Development">
    <script src="~/lib/jquery/dist/jquery.js"></script>
</environment>
<environment exclude="Development">
    <script src="https://ajax.aspnetcdn.com/ajax/jquery/jquery-3.3.1.min.js"
            asp-fallback-src="~/lib/jquery/dist/jquery.min.js"
            asp-fallback-test="window.jQuery"
            crossorigin="anonymous"
            integrity="sha384-tsqFSSRq/uGbPpaUzdzB9TQxdC6oDokdQGRB1+8zC/+NSukr83HveUZ3ynjTnwm">
    </script>
</environment>
```

## 自定义标签助手

也可以创建自定义标签助手。自定义标签助手有助于消除重复代码，例如创建 `mailto:` 链接。在 `SpyStore.MVC` 项目的根目录下创建一个名为 `TagHelpers` 的新文件夹。在此文件夹中，创建一个名为 `EmailTagHelper.cs` 的新类，并继承自 `TagHelper`，如下所示：

```csharp
public class EmailTagHelper : TagHelper
{
}
```

在文件顶部添加以下 `using` 语句：

```csharp
using Microsoft.AspNetCore.Razor.TagHelpers;
```

添加两个属性来保存 `EmailName` 和 `EmailDomain`，如下所示：

```csharp
public string EmailName { get; set; }
public string EmailDomain { get; set; }
```

公共属性作为标签助手的属性进行访问，并转换为小写短横线命名法。对于 `EmailTagHelper`，其传入的值如下所示：

# 构建控制器

该应用程序由三个控制器组成，分别用于 `Products`、`Orders` 和 `ShoppingCart`。`Products` 和 `Orders` 控制器都非常简单，因为它们用于构建仅显示页面。`ShoppingCartController` 是此示例应用程序的主力，将在最后介绍。

如果尚未删除 `HomeController` 文件，请将其删除，因为此应用程序未使用它。

## 产品控制器

在 `Controllers` 目录中创建一个名为 `ProductsController.cs` 的新文件。更新 `using` 语句以匹配以下内容：

```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using SpyStore.Models.ViewModels.Base;
using SpyStore.MVC.Models;
using SpyStore.MVC.WebServiceAccess.Base;
```

将类更改为公共类并继承自 `Controller`，如下所示：

```csharp
public class ProductsController : Controller
```

### 构造函数

`ProductsController` 需要一个 `IWebApiCalls` 类的实例来调用服务以获取产品数据。在类顶部添加以下属性以及以下构造函数代码：

```csharp
private readonly IWebApiCalls _webApiCalls;

public ProductsController(IWebApiCalls webApiCalls)
{
    _webApiCalls = webApiCalls;
}
```

### 错误操作

当应用程序中出现未处理的错误且应用程序未在开发环境中运行时，会调用 `Error` 操作。这是在 `Startup.cs` 类的 `Configure` 方法中配置的，如下所示：

```csharp
if (env.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
    app.UseBrowserLink();
}
else
{
    app.UseExceptionHandler("/Products/Error");
}
```

该操作仅返回一个 `ViewResult`，用于渲染 `Error.cshtml` 视图：

```csharp
[HttpGet]
public ActionResult Error()
{
    return View();
}
```

### 详细信息操作

`Details` 操作使用 `RedirectToAction` 方法重定向到 `CartController` 的 `AddToCart` 操作。`RedirectToAction` 方法有多个重载，在此实例中，所有参数均被使用。第一个参数是操作方法名称，第二个参数是控制器名称，两者均以字符串形式传入。C# 的 `nameof` 方法用于从 C# 对象中获取字符串名称，以帮助防止拼写错误以及在名称更改时出现运行时错误。MVC 在创建路由时会剥离控制器名称的 `Controller` 后缀，因此使用 `Replace` 函数从 `nameof` 函数的结果中移除字符串“`Controller`”。最后一个参数是一个包含路由值的匿名对象。前两个值（`customerId` 和 `productId`）用于创建路由。其他值可以作为简单参数传入操作方法，并使用一个 `bool` 值来指示请求来源是 `ProductController Details` 操作方法。

```csharp
public ActionResult Details(int id)
{
    return RedirectToAction(
        nameof(CartController.AddToCart),
        nameof(CartController).Replace("Controller", ""),
        new { customerId = ViewBag.CustomerId, productId = id, cameFromProducts = true });
}
```

**注意**：在添加 `CartController` 之前，此代码无法编译，这进一步说明了使用 `nameof` 函数的好处。

### GetListOfProducts 辅助方法

SpyStore 网站的主页显示了一个特色 `Products` 列表。用户可以选择一个 `Category` 值来显示该类别中的所有产品，也可以搜索包含搜索短语的产品。所有这些操作都需要一个 `ProductAndCategoryBase` 记录的 `List`，并将该列表传递给 `ProductList.cshtml` 视图。创建一个 `internal` 方法，该方法使用 `WebApiCalls` 工具获取适当的列表（基于调用方法传入的参数），并返回以该列表作为视图模型的 `ProductList` 视图。如果未找到任何产品，则返回 `NotFound IActionResult`。

```csharp
internal async Task<IActionResult> GetListOfProducts(
    int id = -1, bool featured = false, string searchString = "")
{
    IList<ProductAndCategoryBase> prods;
    if (featured)
    {
        prods = await _webApiCalls.GetFeaturedProductsAsync();
    }
    else if (!string.IsNullOrEmpty(searchString))
    {
        prods = await _webApiCalls.SearchAsync(searchString);
    }
    else
    {
        prods = await _webApiCalls.GetProductsForACategoryAsync(id);
    }
    if (prods == null)
    {
        return NotFound();
    }
    return View("ProductList", prods);
}
```

### Index、Featured 和 Search 操作

前面的辅助方法简化了 `Featured`、`ProductList` 和 `Search` 操作方法。

#### Index 和 Featured 操作

对于 `Index` 和 `Featured` 操作，只需设置正确的 `ViewBag` 属性，然后调用 `GetListOfProducts` 辅助方法即可。`Featured` 和 `ProductList` 方法如下所示：

当调用标签助手时，会调用 `Process` 方法。`Process` 方法接受两个参数：`TagHelperContext` 和 `TagHelperOutput`。`TagHelperContext` 用于获取标签上的任何其他属性以及一个对象字典，该字典用于与针对子元素的其他标签助手进行通信。`TagHelperOutput` 用于创建渲染后的输出。

将以下方法添加到 `EmailTagHelper` 类中：

```csharp
public override void Process(TagHelperContext context, TagHelperOutput output)
{
    output.TagName = "a";    // 将 <email> 替换为 <a> 标签
    var address = EmailName + "@" + EmailDomain;
    output.Attributes.SetAttribute("href", "mailto:" + address);
    output.Content.SetContent(address);
}
```

## 使自定义标签助手可见

要使自定义标签助手可见，必须为任何使用这些标签助手的视图执行 `@addTagHelper` 命令。要将其应用于所有视图，请将该命令添加到 `_ViewImports.cshtml` 文件中。打开 `Views` 文件夹根目录下的 `_ViewImports.cshtml` 文件，并添加以下行，以使 `EmailTagHelper` 对应用程序中的视图可见：

```csharp
@addTagHelper *, SpyStore.MVC
```

# 控制器实现

## Search 操作

`Search` 操作方法的代码与前两个方法非常相似。主要有两个区别。第一个是将搜索字符串添加到路由中，第二个是将该方法设置为响应 HTTP `Post` 请求而不是 HTTP `Get` 请求。

正如你在第 3 章中所见，路由值可以放置在 `HttpPost` 和 `HttpGet` 特性的构造函数中。需要注意的是，混合使用 `RouteTable` 和特性路由是行不通的。因此，必须使用 `Route` 特性来定义基本路由。将以下代码添加到 `ProductsController` 中：

```csharp
[Route("[controller]/[action]")]
[HttpPost("{searchString}")]
public async Task Search(string searchString)
{
    ViewBag.Title = "Search Results";
    ViewBag.Header = "Search Results";
    ViewBag.ShowCategory = true;
    ViewBag.Featured = false;
    return await GetListOfProducts(searchString:searchString);
}
```

`{searchString}` 路由值也可以放在 `Route` 特性本身中。这样 `HttpPost` 特性就为空，如下所示：

```csharp
[Route("[controller]/[action]/{searchString}")]
[HttpPost]
```

路由的编码方式属于个人偏好。我更喜欢让最终路由由 `HttpGet` 或 `HttpPost` 特性控制。

## Orders 控制器

在 `Controllers` 目录中创建一个名为 `OrdersController.cs` 的新文件。更新 `using` 语句以匹配以下内容：

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
using SpyStore.MVC.WebServiceAccess.Base;
```

将类更改为 public 并继承自 `Controller`，如下所示：

```csharp
public class OrdersController : Controller
```

### 路由

`OrdersController` 的路由与默认路由略有不同。`OrdersController` 不需要一个名为 `id` 的可选整数值，而是需要一个名为 `customerId` 的必需整数值。将以下 `Route` 特性添加到类的顶部，如下所示：

```csharp
[Route("[controller]/[action]/{customerId}")]
public class OrdersController : Controller
{
    //为简洁起见，省略了其他内容
}
```

### 构造函数

`OrdersController` 需要一个 `IWebApiCalls` 类的实例来调用服务以获取产品数据（看到正在形成的模式了吗？）。将以下属性添加到类的顶部，并添加以下构造函数代码：

```csharp
private readonly IWebApiCalls _webApiCalls;
public OrdersController(IWebApiCalls webApiCalls)
{
    _webApiCalls = webApiCalls;
}
```

### Index 操作

`Index` 操作列出特定客户的所有订单。为 `Index` 操作方法添加以下代码：

```csharp
[HttpGet]
public async Task Index(int customerId)
{
    ViewBag.Title = "Order History";
    ViewBag.Header = "Order History";
    IList orders = await _webApiCalls.GetOrdersAsync(customerId);
    if (orders == null) return NotFound();
    return View(orders);
}
```

### 详细信息操作

`Details` 操作方法返回单个订单的所有详细信息。使用 `HttpGet` 特性将 `orderId` 添加到路由中。添加以下代码以完成 `OrdersController`：

```csharp
[HttpGet("{orderId}")]
public async Task Details(int customerId, int orderId)
{
    ViewBag.Title = "Order Details";
    ViewBag.Header = "Order Details";
    OrderWithDetailsAndProductInfo orderDetails =
        await _webApiCalls.GetOrderDetailsAsync(customerId, orderId);
    if (orderDetails == null) return NotFound();
    return View(orderDetails);
}
```

## 购物车控制器

在 `Controllers` 目录中创建一个名为 `CartController.cs` 的新文件。更新 `using` 语句以匹配以下内容：

```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using AutoMapper;
using Microsoft.AspNetCore.Mvc;
using SpyStore.Models.Entities;
using SpyStore.Models.ViewModels;
using SpyStore.MVC.WebServiceAccess.Base;
using SpyStore.MVC.ViewModels;
using SpyStore.Models.ViewModels.Base;
using Newtonsoft.Json;
```

将类更改为 public 并继承自 `Controller`，如下所示：

```csharp
public class CartController : Controller
```

### 路由

最后要添加的控制器是示例应用程序的主力。除了返回客户的一个或全部购物车记录外，还实现了 `Add`、`Update` 和 `Delete` 方法。最后一个方法执行存储过程以完成购买。`CartController` 的路由与 `OrdersController` 的路由相同。按如下方式更新类声明和路由：

```csharp
[Route("[controller]/[action]/{customerId}")]
public class CartController : Controller
{
    //为简洁起见，省略了代码
}
```

### 构造函数

`ProductsController` 需要一个 `IWebApiCalls` 类的实例来调用服务以获取产品数据。添加以下属性和构造函数代码：

```csharp
private readonly IWebApiCalls _webApiCalls;
public CartController(IWebApiCalls webApiCalls)
{
    _webApiCalls = webApiCalls;
}
```

# 创建 AutoMapper 配置

AutoMapper（由 Jimmy Bogard 创建并维护）使用反射快速轻松地将一个对象转换为另一个对象。在转换类型之前，必须配置类型映射。创建一个类级变量来保存配置，然后将构造函数更新为以下内容：

```csharp
readonly MapperConfiguration _config;

public CartController(IWebApiCalls webApiCalls)
{
    _webApiCalls = webApiCalls;
    _config = new MapperConfiguration(cfg =>
    {
        cfg.CreateMap();
        cfg.CreateMap();
        cfg.CreateMap();
    });
}
```

语法很简单——`CreateMap` 命令在调用中创建从第一个类型到第二个类型的映射。例如，此命令允许将 `CartRecordViewModel` 转换为 `ShoppingCartRecord`：

```csharp
cfg.CreateMap();
```

## Index 操作

两个 `Index` 操作方法返回购物车中的项目列表。它需要获取 `Cart` 和 `Customer` 信息，并将 `CartRecordWithProductInfo` 记录转换为 `CartRecordViewModel` 记录。然后将 `Customer` 和 `CartRecordViewModel` 记录添加到 `CartViewModel` 中。最后，它返回 `Index.cshtml` 视图，并使用 `CartRecordViewModel` 作为视图的数据源。添加以下代码：

```csharp
[HttpGet]
public async Task Index(int customerId)
{
    ViewBag.Title = "Cart";
    ViewBag.Header = "Cart";
    var cartItems = await _webApiCalls.GetCartAsync(customerId);
    var customer = await _webApiCalls.GetCustomerAsync(customerId);
    var mapper = _config.CreateMapper();
    var viewModel = new CartViewModel
    {
        Customer = customer,
        CartRecords = mapper.Map>(cartItems)
    };
    return View(viewModel);
}
```

## 模型绑定

在继续介绍 `AddToCart`、`Update` 和 `Delete` 方法之前，需要进一步解释模型绑定。模型绑定在第 3 章中简要提及。作为复习，模型绑定是从提交的名称/值对创建特定类型实例的过程。首先创建目标类型的新实例，然后将目标类型上的属性列表（通过反射获取）与提交的名称值对中的名称列表进行比较。对于属性名称和提交名称之间的每次匹配，提交的值都会分配给新实例上的该属性。类型转换中的错误通过 `ModelState` 对象跟踪，稍后将讨论。目标类型中没有匹配项的任何名称/值对都将被忽略。

存在隐式模型绑定和显式模型绑定。当数据类型是操作方法的参数时，会发生隐式模型绑定，如下所示：

```csharp
[ActionName("AddToCart"),HttpPost("{productId}"),ValidateAntiForgeryToken]
public async Task AddToCartPost(
    int customerId, int productId, AddToCartViewModel item)
{
    //为简洁起见，省略了代码
}
```

当开发者通过代码而不是通过方法参数请求时，会发生显式模型绑定。以下代码展示了如何实现与前一个代码块相同的结果，但使用了显式模型绑定：

```csharp
[ActionName("AddToCart"),HttpPost("{productId}"),ValidateAntiForgeryToken]
public async Task AddToCartPost(int customerId, int productId)
{
    AddToCartViewModel vm = null;
    var success = await TryUpdateModelAsync(vm);
    //为简洁起见，省略了代码
}
```

绑定尝试的结果存储在一个名为 `ModelState` 的特殊对象中。该对象有一个 `IsValid` 属性，该属性根据绑定的成功或失败进行设置。如果所有匹配的属性都成功分配，则 `ModelState.IsValid = true`。如果任何值由于任何原因无法分配给它们各自的属性，则 `ModelState.IsValid` 属性将设置为 `false`。

值分配失败的典型原因是数据类型转换问题和/或验证错误。数据类型转换问题可能发生，因为提交的值以字符串形式出现。例如，如果用户在用户界面中为日期值输入 `"Sept 31, 2017"`，则模型绑定器将无法将该值分配给类型为 `DateTime` 的属性。绑定引擎不会抛出异常，而是保持该值未分配并将模型属性 `IsValid` 设置为 `false`。

除了 `IsValid` 属性之外，`ModelState` 的字符串索引器是一个 `ModelStateDictionary`。此字典包含每个失败属性的任何错误信息以及任何模型级别的错误信息。属性的错误使用属性名称访问。例如，以下代码获取名为 `Foo` 的属性失败的错误：

```csharp
var errorReason = ModelState[nameof(Foo)];
```

可以像这样手动将错误消息添加到 `ModelState` 中：

```csharp
ModelState.AddModelError("Name","Name is required");
```

如果要为整个模型添加错误，请使用 `string.Empty` 作为属性名称，如下所示：

```csharp
ModelState.AddModelError(string.Empty, $"Unable to create record: {ex.Message}");
```

`ModelState` 的服务器端错误处理将在“构建控制器”部分（下一节）中介绍，任何错误的客户端显示将在“视图”部分中介绍。

## AddToCart 操作

添加、删除和更新通常使用两个操作方法进行。第一个响应 HTTP `Get` 请求，并设置用于从用户收集数据的视图。第二个响应 HTTP `Post` 请求并执行数据更改。如果更改成功，用户将被重定向到另一个 HTTP `Get` 操作。这可以防止双重提交问题。如果更改失败，视图将重新加载用户输入和任何验证消息。

`Details` 操作（来自 `ProductController`）和 `AddToCart` 操作渲染相同的视图文件。根据用户如何到达此方法，UI 中显示的内容略有不同。如果来自某个 `Product` 列表页面或 `ShoppingCart`，则屏幕上会添加一个 `Back` 链接。如果用户单击了某个产品列表页面上的“添加到购物车”链接，则不会渲染 `Back` 链接。

### HTTP Get 操作

此操作的路由需要添加 `Product Id`，以便在 UI 中显示正确的 `Product` 并可能将其添加到 `ShoppingCart`。该操作还需要一个 `cameFromProducts` 布尔参数，该参数不是路由的一部分，而是从 `ProductController` 的 `Details` 操作中的 `RedirectToRoute ActionResult` 发送的。以下是来自 `Details` 操作的路由值：

```csharp
new { customerId = ViewBag.CustomerId, productId = id, cameFromProducts = true });
```

该方法设置 `ViewBag`，然后从服务中获取 `ProductAndCategoryBase` 的实例。如果使用传递给方法的 `ProductId` 未找到 `Product`，则该方法返回 `NotFoundResult`。如果找到，则将实例映射到 `AddToCartViewModel`，`Quantity` 默认为 1，并返回 `AddToCart.cshtml` 视图，并将 `AddToCartViewModel` 作为数据。将以下代码添加到类中：

```csharp
[HttpGet("{productId}")]
public async Task AddToCart(
    int customerId, int productId, bool cameFromProducts = false)
{
    ViewBag.CameFromProducts = cameFromProducts;
    ViewBag.Title = "Add to Cart";
    ViewBag.Header = "Add to Cart";
```

# 购物车操作

## HTTP Post 操作

当用户提交来自 `AddToCart` HTTP `Get` 方法的数据时，浏览器会提交一个 HTTP `Post` 请求。该方法必须包含带有 `{productid}` 路由参数的 `HttpPost` 属性。MVC 视图也使用防伪令牌，因此该方法需要 `ValidateAntiForgeryToken` 属性。除了 `customerId` 和 `productId` 参数外，该方法还接受一个 `AddToCartViewModel` 参数，该参数将通过隐式模型绑定填充。如果方法名称与预期路由不完全匹配，则需要添加 `ActionName` 参数。请按如下方式添加方法签名：

```csharp
[HttpPost("{productId}"),ValidateAntiForgeryToken, ActionName("AddToCart")]
public async Task AddToCartPost(
    int customerId, int productId, AddToCartViewModel item)
{
}
```

该方法的主体首先检查 `ModelState`。如果无效，则返回 `AddToCart.cshtml` 视图，并将 `AddToCartViewModel` 的当前值（包括 `ModelState` 错误）作为数据。如果 `ModelState` 有效，则执行 `AddToCartAsync` 方法将产品添加到购物车。如果成功，用户将被重定向回 Index 视图。如果将商品添加到购物车时出错，则会在 `ModelState` 中添加一个模型级错误，并返回 `AddToCart.cshtml` 视图，以便用户可以重试。完整方法如下所示：

```csharp
[ActionName("AddToCart"),HttpPost("{productId}"),ValidateAntiForgeryToken]
public async Task AddToCartPost(
    int customerId, int productId, AddToCartViewModel item)
{
    if (!ModelState.IsValid) return View(item);
    try
    {
        await _webApiCalls.AddToCartAsync(customerId, productId, item.Quantity);
    }
    catch (Exception ex)
    {
        ModelState.AddModelError(string.Empty, "There was an error adding the item to the cart.");
        return View(item);
    }
    return RedirectToAction(nameof(CartController.Index), new { customerId });
}
```

## 更新 HTTP Post 操作

`Update` 操作仅具有 HTTP `Post` 实现。此操作方法作为来自购物车列表（`Index.cshtml` 视图）的 AJAX 请求调用，该视图提供购物车记录的 HTTP `Get` 显示。路由需要在 `HttpPost` 属性中包含 `ShoppingCartRecord` 的 ID，并且需要 `ValidateAntiForgeryToken` 属性，这与所有 MVC HTTP `Post` 方法一样。除了 `customerId` 和 `id` 参数外，该方法还接受一个将作为表单值传入的 `timeStampString` 参数和一个将通过隐式模型绑定填充的 `CartRecordViewModel` 参数。请添加以下签名：

```csharp
[HttpPost("{id}"),ValidateAntiForgeryToken]
public async Task Update(int customerId, int id,
    string timeStampString, CartRecordViewModel item)
{
}
```

该方法首先将 `timeStampString` 参数反序列化回 `byte[]`，并将其分配给 `CartRecordViewModel` 实例。这样做是为了解决 AJAX 调用在调用之间缓存值的问题，虽然还有其他方法可以解决此问题（例如手动使缓存失效），但这是最快、最简单的方法。然后检查 `ModelState`，如果无效，则返回 `Update.cshtml` 分部视图作为 AJAX 结果。

如果 `ModelState` 有效，则将视图模型转换回 `ShoppingCartRecord` 以进行更新。如果更新成功，则将更新后的项映射回 `CartRecordViewModel`，并返回 `Update.cshtml` 分部视图。如果更新不成功，则添加一个模型级 `ModelState` 错误，并返回原始项及 `Update.cshtml` 分部视图，以便用户可以重试。将 `action` 方法更新为以下代码：

```csharp
[HttpPost("{id}"),ValidateAntiForgeryToken]
public async Task Update(int customerId, int id,
    string timeStampString, CartRecordViewModel item)
{
    item.TimeStamp = JsonConvert.DeserializeObject($"\"{timeStampString}\"");
    if (!ModelState.IsValid) return PartialView(item);
    var mapper = _config.CreateMapper();
    var newItem = mapper.Map(item);
    try
    {
        await _webApiCalls.UpdateCartItemAsync(newItem);
        var updatedItem = await _webApiCalls.GetCartRecordAsync(customerId, item.ProductId);
        var newViewModel = mapper.Map(updatedItem);
        return PartialView(newViewModel);
    }
    catch (Exception ex)
    {
        ModelState.AddModelError(string.Empty,
            "An error occurred updating the cart. Please reload the page and try again.");
        return PartialView(item);
    }
}
```

## 删除 HTTP Post 操作

与 `Update` 操作类似，`Delete` 操作仅需要 HTTP `Post` 实现。与 `Update` 操作不同，此操作不是通过 AJAX 调用的，因此在方法结束时，用户会被重定向到 `Index` 操作。请添加以下代码：

```csharp
[HttpPost("{id}"),ValidateAntiForgeryToken]
public async Task Delete(int customerId, int id, ShoppingCartRecord item)
{
    await _webApiCalls.RemoveCartItemAsync(customerId, id, item.TimeStamp);
    return RedirectToAction(nameof(Index), new { customerId });
}
```

**注意**：此方法也可以使用 AJAX 进行改进，但为了简单起见，这里演示了将用户重定向回 Index 视图。

## 购买 HTTP Post 操作

此方法使用（现在）熟悉的技术来调用 `PurchaseCartAsync` 方法。生产版本应添加错误处理，如前面的代码示例所示。请添加以下代码：

```csharp
[HttpPost,ValidateAntiForgeryToken]
public async Task Buy(int customerId, Customer customer)
{
    int orderId = await _webApiCalls.PurchaseCartAsync(customer);
    return RedirectToAction(
```

# 验证

## 注意

本节中的示例演示了开发 Core MVC 控制器时可用的许多功能，但肯定不是全部。有关更多信息，请参阅官方文档：[`https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/actions`](https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/actions)。

## 验证

Core MVC 应用程序中的验证应在客户端和服务器端进行。客户端验证使用 JavaScript 进行，对用户响应迅速。但是，如果用户在浏览器中禁用了 JavaScript，则验证不会执行，并且可能将有害数据（或脚本攻击）发送到服务器。

数据访问层中已使用的许多内置数据注释（例如 `MaxLength` 和 `Required`）也参与验证（服务器端和客户端）。例如，以下 `FullName` 属性的长度限制为 50 个字符：

```csharp
[DataType(DataType.Text), MaxLength(50), Display(Name = "Full Name")]
public string FullName { get; set; }
```

如果提交的值超过 50 个字符，客户端验证将阻止该值发送到服务器，并在验证标记帮助程序中显示错误消息。客户端验证将在稍后详细介绍。

### 服务器端验证

如果客户端验证因任何原因被禁用，当数据发送到服务器时，模型绑定引擎将使 `FullName` 属性验证失败，设置 `ModelState.IsValid = false`，并向 `ModelState` 实例添加以下错误信息：

```
The field Full Name must be a string or array type with a maximum length of '50'.
```

值 `Full Name` 来自 `Display` 属性。如果未提供此属性，则消息中将使用字段名称（本例中为 `FullName`）。`ModelStateDictionary` 中某个字段（或模型）的错误集合提供了对特定 `ErrorMessage` 和 `Exception`（如果存在）的访问。例如，以下代码获取 `FullName` 属性的第一个错误消息：

```csharp
var message = ModelState[nameof(Customer.FullName)].Errors[0].ErrorMessage
```

大多数属性可以在其构造函数中分配自定义消息。自定义消息会覆盖由内置属性生成的自动消息。要为 `FullName` 属性上的 `MaxLength` 验证属性添加自定义消息，请使用以下代码：

```csharp
[DataType(DataType.Text), MaxLength(50,ErrorMessage="Please make it shorter"), Display(Name = "Full Name")]
```

### 自定义服务器端验证

可以通过继承 `ValidationAttribute` 来创建自定义验证属性。`SpyStore.MVC` 应用程序使用了两个自定义验证属性，一个用于验证数字是否大于零，另一个用于验证一个属性是否不大于另一个属性。

#### 大于零属性

在 `SpyStore.MVC` 项目中创建一个名为 `Validations` 的新目录。添加一个名为 `MustBeGreaterThanZeroAttribute` 的新类，添加必要的 `using` 语句，将类设为公共类，并继承自 `ValidationAttribute`，如下所示：

```csharp
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc.ModelBinding.Validation;

public class MustBeGreaterThanZeroAttribute : ValidationAttribute
{
}
```

基类在其构造函数中接收一个错误消息。为该类创建两个构造函数。第一个构造函数没有参数，用于为验证创建默认错误消息并将其传递给第二个构造函数。第二个构造函数接收来自属性（或默认构造函数）的错误消息并将其传递给基类。构造函数如下所示：

```csharp
public MustBeGreaterThanZeroAttribute(): this("{0} must be greater than 0") { }
public MustBeGreaterThanZeroAttribute(string errorMessage): base(errorMessage) { }
```

重写 `FormatErrorMessage` 方法以在运行时格式化错误消息。这通常用于将属性名称添加到消息中，该名称是方法的唯一参数。如果属性上存在 `DisplayNameAttribute`，则该值将作为参数传入。否则，将使用实际的属性名称。重写该方法并按如下方式实现：

```csharp
public override string FormatErrorMessage(string name)
{
    return string.Format(ErrorMessageString, name);
}
```

最后一个要重写的方法是 `IsValid` 方法。此方法接收提交的字符串值和 `ValidationContext` 的实例。验证上下文提供对正在验证的属性（包括其 `DisplayName`）以及其所属类实例的其余部分的访问。

此方法检查传入的值是否可以转换为整数，如果可以，则验证转换后的值是否大于零。如果这两个条件都为真，则返回 `ValidationResult.Success`。否则，使用 `ValidationResult` 辅助方法返回一个包含格式化错误消息的 `ValidationResult` 类实例。当返回除 `ValidationResult.Success` 之外的任何内容时，`ModelState IsValid` 属性将被设置为 `false`，并且会向 `ModelStateDictionary` 中添加该属性的一个条目。代码如下所示：

```csharp
protected override ValidationResult IsValid(object value, ValidationContext validationContext)
{
    if (!int.TryParse(value.ToString(), out int result))
    {
        return new ValidationResult(FormatErrorMessage(validationContext.DisplayName));
    }
    if (result > 0)
    {
        return ValidationResult.Success;
    };
    return new ValidationResult(FormatErrorMessage(validationContext.DisplayName));
}
```

#### 不大于属性

在 `Validations` 目录中添加一个名为 `MustNotBeGreaterThanAttribute` 的新类。添加以下 `using` 语句：

```csharp
using System;
using System.ComponentModel.DataAnnotations;
using System.Linq;
using System.Reflection;
using Microsoft.AspNetCore.Mvc.ModelBinding.Validation;
```

此属性检查目标属性是否小于或等于类上的另一个属性。此检查可能需要对多个其他属性进行，因此必须将该属性设置为允许在同一属性上多次使用。这通过 `AttributeUsage` 实现。该类还需要继承 `ValidationAttribute`。按如下方式更新类定义：

```csharp
[AttributeUsage(AttributeTargets.Property, AllowMultiple = true)]
public class MustNotBeGreaterThanAttribute : ValidationAttribute
{
}
```

除了错误消息之外，构造函数还需要要比较的属性的名称。该属性也可以在属性名称有前缀的情况下工作，例如在列表中显示时。这也需要传入，默认为空字符串。添加以下两个构造函数和类级变量（用于保存其他属性的名称和显示名称），如下所示：

```csharp
readonly string _otherPropertyName;
string _otherPropertyDisplayName;
readonly string _prefix;
```

# 客户端验证

服务端验证只是故事的一半。除了服务端验证之外，还需要实现客户端验证，以避免浪费服务器调用和降低用户体验。客户端验证通过 JavaScript 和 HTML5 属性的组合来完成。默认情况下，Core MVC 使用 `jQuery.Validate` 和 `jQuery.Validate.Unobtrusive` 库作为核心验证框架。

验证框架使用 `data-val` HTML5 属性来指示该元素需要验证。例如，`Required` 属性会向元素添加以下属性：

```
data-val-required="The Quantity field is required." data-val="true"
```

`data-val="true"` 属性启用客户端验证。即使分配了多个验证属性，此属性也只会添加一次。`data-val-required="The Quantity field is required."` 属性指示用于验证的 JavaScript 函数名为 `required`，并且错误消息设置为 `"The Quantity field is required."`。

对于内置的验证属性，客户端验证已经配置好。只需将适当的 JavaScript 库添加到页面即可。

## 自定义客户端验证

为了使自定义验证在客户端和服务端都能工作，验证器必须实现 `IClientModelValidator` 接口和 `AddValidation` 方法。此外，还必须编写自定义 JavaScript 并将其添加到视图中。

### 大于零属性：属性更新

打开 `MustBeGreaterThanZeroAttribute.cs` 类，并添加 `IClientModelValidator` 接口和 `AddValidation` 方法，如下所示：

```csharp
public class MustBeGreaterThanZeroAttribute : ValidationAttribute, IClientModelValidator
{
    // 为简洁起见省略
    public void AddValidation(ClientModelValidationContext context)
    {
    }
}
```

`AddValidation` 方法用于将所需的 HTML5 属性添加到目标元素。对于此验证，添加的属性将是 `data-val-greaterthanzero` 和格式化后的错误消息。

该方法首先使用 `ClientModelValidationContext` 获取正在验证的属性的显示名称（如果存在，则使用显示名称；如果不存在，则使用实际属性名称）。这用于构建格式化后的错误消息，然后将格式化后的 HTML5 属性添加到元素中。将 `AddValidation` 方法更新为以下内容：

```csharp
public void AddValidation(ClientModelValidationContext context)
{
    string propertyDisplayName =
        context.ModelMetadata.DisplayName ?? context.ModelMetadata.PropertyName;
    string errorMessage = FormatErrorMessage(propertyDisplayName);
    context.Attributes.Add("data-val-greaterthanzero", errorMessage);
}
```

### 大于零属性：JavaScript

打开 `wwwroot\js\validations` 下的 `validators.js` 文件，并输入以下代码：

```javascript
$.validator.addMethod("greaterthanzero", function (value, element, params) {
    return value > 0;
});

$.validator.unobtrusive.adapters.add("greaterthanzero", function (options) {
    options.rules["greaterthanzero"] = true;
    options.messages["greaterthanzero"] = options.message;
});
```

第一个代码块定义了 `greaterthanzero` 方法，它简单地比较值并返回一个 `boolean`。第二个代码块将验证方法注册到 jQuery 验证框架中。`options.rules` 值作为 `params` 之一传递给验证函数。即使没有参数要传递给函数，也必须设置 `options.rules["greaterthanzero"]` 才能启用适配器。最后，将错误消息注册到验证框架中。尽管这是在 `AddValidation` 方法中设置的，但这里也必须执行此操作。

### 不得大于属性：属性更新

打开 `MustNotBeGreaterThanAttribute.cs` 类，并添加 `IClientModelValidator` 接口和 `AddValidation` 方法，如下所示：

```

# 不得大于属性：JavaScript

打开 `wwwroot\js\validations` 下的 `validators.js` 文件，并输入以下代码：

```javascript
$.validator.addMethod("notgreaterthan", function (value, element, params) {
    return +value <= +$(params).val();
});

$.validator.unobtrusive.adapters.add("notgreaterthan", ["otherpropertyname", "prefix"], function (options) {
    options.rules["notgreaterthan"] =
        "#" + options.params.prefix + options.params.otherpropertyname;
    options.messages["notgreaterthan"] = options.message;
});
```

这与之前的验证器非常相似。第一个代码块定义了 `notgreaterthan` 方法。第二个代码块将验证方法注册到验证框架中。`options.rules` 值将前缀与另一个属性名称组合起来，该组合值将作为参数传递给 `notgreaterthan` 函数。

# 指定客户端验证错误的格式

客户端验证的最后一项是更改发生错误时的显示默认值。打开 `errorFormatting.js` 文件并输入以下代码：

```javascript
$.validator.setDefaults({
    highlight: function (element, errorClass, validClass) {
        if (element.type === "radio") {
            this.findByName(element.name).addClass(errorClass).removeClass(validClass);
        } else {
            $(element).addClass(errorClass).removeClass(validClass);
            $(element).closest('.form-group').addClass('has-error');
        }
    },
    unhighlight: function (element, errorClass, validClass) {
        if (element.type === "radio") {
            this.findByName(element.name).removeClass(errorClass).addClass(validClass);
        } else {
            $(element).removeClass(errorClass).addClass(validClass);
            $(element).closest('.form-group').removeClass('has-error');
        }
    }
});
```

上述代码连接到验证框架的 `highlight` 和 `unhighlight` 事件，以设置在 `spystore-bootstrap.css` 样式表中定义的特定样式。

# 更新视图模型

验证链的最后一步是更新 `AddToCartViewModel` 和 `CartRecordViewModel`。两者都不应允许用户将 `Quantity` 更新为大于可用 `Inventory` 的值，此外，`AddToCartViewModel` 现在不应允许数量为零。

打开 `AddToCartViewModel` 类，为 `SpyStore.MVC.Validation` 命名空间添加一个 `using`，并将 `Quantity` 属性更新为以下内容：

```csharp
using SpyStore.MVC.Validation;

public class AddToCartViewModel :CartViewModelBase
{
    [MustNotBeGreaterThan(nameof(UnitsInStock)), MustBeGreaterThanZero]
    public int Quantity { get; set; }
}
```

接下来，打开 `CartRecordViewModel` 类，为 `SpyStore.MVC.Validation` 命名空间添加一个 `using`，并将 `Quantity` 更新为以下内容：

```csharp
using SpyStore.MVC.Validation;

public class CartRecordViewModel : CartViewModelBase
{
    [MustNotBeGreaterThan(nameof(UnitsInStock))]
    public int Quantity { get; set; }
}
```

# 视图组件

视图组件（View Components）是 Core MVC 中的另一个新特性。它们结合了分部视图和子操作的优点，用于渲染 UI 的各个部分。与分部视图一样，它们从另一个视图中被调用，但与单纯的分部视图不同，视图组件还包含一个服务器端组件。这种组合使其非常适合实现诸如创建动态菜单（稍后将展示）、登录面板、侧边栏内容，或任何需要运行服务器端代码但又不适合作为独立视图的功能。

## 构建服务器端代码

网站的主页面包含一个横跨顶部的菜单，该菜单根据数据库中的类别名称生成。根据视口的大小，菜单要么水平排列在顶部，要么隐藏在 Bootstrap 响应式菜单系统提供的“汉堡”图标后面，如图 5-1 所示。

![A416920_1_En_5_Fig1_HTML.jpg](img/A416920_1_En_5_Fig1_HTML.jpg)

图 5-1. 标准菜单布局及其响应式版本

出现在多个位置的相同代码应被封装以便重用，但由于需要执行服务器端代码，分部视图在此处并不适用。这正是视图组件的完美用例。

在 `SpyStore.MVC` 项目的根目录下创建一个名为 `ViewComponents` 的新文件夹。在此文件夹中添加一个名为 `Menu.cs` 的新类文件。按照惯例，视图组件应像控制器一样命名，即 `MenuViewComponent`，而不是仅仅 `Menu`。不过，我喜欢让视图组件的名称更简洁。我认为当它们从视图中被调用时，这能增加可读性。稍后将对此进行演示。在文件顶部添加以下 `using` 语句：

```csharp
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.ViewComponents;
using SpyStore.MVC.WebServiceAccess.Base;
```

将类改为公共类，并继承自 `ViewComponent`。视图组件并非必须继承自 `ViewComponent` 基类，但和 `Controller` 基类一样，基类中包含一些非常有用的方法。将类更新为如下形式：

```csharp
public class MenuViewComponent : ViewComponent
{
    // ... 类实现
}
```

# 视图组件

## 创建视图组件

首先，定义一个空的视图组件类：

```csharp
public class Menu : ViewComponent
{
}
```

此视图组件需要调用 `WebApiCalls` 类上的 `GetCategoriesAsync` 方法。幸运的是，视图组件可以利用 Core MVC 内置的 DI 容器。创建一个类级别的变量来保存 `IWebApiCalls` 接口的实例，并创建一个接收该接口实例的构造函数，如下所示：

```csharp
public class Menu : ViewComponent
{
    private readonly IWebApiCalls _webApiCalls;

    public Menu(IWebApiCalls webApiCalls)
    {
        _webApiCalls = webApiCalls;
    }
}
```

当从视图中渲染视图组件时，会调用公共方法 `InvokeAsync`。该方法返回一个 `IViewComponentResult`，它在概念上类似于 `PartialViewResult`，但更加精简。在 `InvokeAsync` 方法中，从服务获取 `Categories` 列表，如果成功，则使用返回的列表作为视图模型返回一个 `ViewComponentResult`。如果获取 `Categories` 的调用失败，则返回一个包含错误消息的 `ContentViewComponentResult`。将以下代码添加到 `Menu` 类中。

```csharp
public async Task InvokeAsync()
{
    var cats = await _webApiCalls.GetCategoriesAsync();
    if (cats == null)
    {
        return new ContentViewComponentResult("There was an error getting the categories");
    }
    return View("MenuView", cats);
}
```

来自基类 `ViewComponent` 的 `View` 辅助方法的工作方式与基类 `Controller` 中同名的方法类似，但有几个关键区别。第一个区别是默认的视图文件名是 `Default.cshtml`，而不是 `Action` 方法的名称。第二个区别是视图的位置必须位于以下两个目录之一：

```
Views/<ControllerName>/Components/<ViewComponentName>/
Views/Shared/Components/<ViewComponentName>/
```

C# 类可以位于任何位置（甚至在其他程序集中），但 `<viewname>.cshtml` 必须位于上面列出的目录之一。

完整的类如下所示：

```csharp
public class Menu : ViewComponent
{
    private readonly IWebApiCalls _webApiCalls;

    public Menu(IWebApiCalls webApiCalls)
    {
        _webApiCalls = webApiCalls;
    }

    public async Task InvokeAsync()
    {
        var cats = await _webApiCalls.GetCategoriesAsync();
        if (cats == null)
        {
            return new ContentViewComponentResult("There was an error getting the categories");
        }
        return View("MenuView", cats);
    }
}
```

## 构建客户端代码

由菜单视图组件渲染的视图将遍历类别记录，将每个记录添加为列表项，以便在 Bootstrap 菜单中显示。特色菜单项首先作为硬编码值添加。

在 `Views\Shared` 文件夹下创建一个名为 `Components` 的新文件夹。在此新文件夹中，再创建一个名为 `Menu` 的新文件夹。此文件夹名称必须与上面创建的视图组件类的名称匹配。在此文件夹中，通过选择“添加 ➤ 新建项”并从“添加新项”对话框中选择“MVC 视图页”，创建一个名为 `MenuView.cshtml` 的分部视图。

清除现有代码并添加以下标记：

```html
@model IEnumerable<Category>

<li class="dropdown">
    <a href="#" class="dropdown-toggle" data-toggle="dropdown" role="button" aria-haspopup="true" aria-expanded="false">Featured <span class="caret"></span></a>
    <ul class="dropdown-menu">
        @foreach (var item in Model)
        {
            <li><a asp-controller="Store" asp-action="Categories" asp-route-id="@item.Id">@item.CategoryName</a></li>
        }
    </ul>
</li>
```

## 调用视图组件

视图组件通常从视图中渲染（尽管也可以从控制器操作方法中渲染）。语法非常简单：`Component.Invoke(<string name of the view component>)`。与控制器一样，在调用视图组件时必须移除 `ViewComponent` 后缀。这就是我不为我的视图组件使用该后缀的原因。省略它使我能够编写以下代码（无需像 `Controllers` 部分演示的那样使用 `Replace` 字符串函数）：

```html
@await Component.InvokeAsync(nameof(Menu))
```

### 将视图组件作为自定义标记帮助程序调用

在 ASP.NET 1.1 中新增的功能，视图组件可以作为标记帮助程序调用。无需使用 `Component.InvokeAsync`，只需像这样调用视图组件：

```html
<menu></menu>
```

为了使用这种调用视图组件的方法，必须使用 `@addTagHelper` 命令将它们添加为标记帮助程序。本章前面已经将其添加到 `_ViewImports.cshtml` 文件中，以启用自定义电子邮件标记帮助程序。作为复习，以下是添加的那行代码：

```html
@addTagHelper *, SpyStore.MVC
```

## 更新和添加视图

终于到了为应用程序添加（或更新）视图的时候了。为了节省您打字（或复制粘贴）的时间，所有视图都位于可下载代码的 `Views` 文件夹中。

> **注意**
> 如前所述，关于 Core MVC Web 应用程序的两章是以自下而上的顺序展开的。我并不是说您应该这样开发 Core MVC 应用程序，只是这对我来说是教授这些概念最清晰的方式，而不是在各个主题之间跳来跳去。

### ViewImports 文件

作为复习，`_ViewImports.cshtml` 文件在任何视图（位于 `_ViewStart.cshtml` 文件位置之下的目录结构中）被渲染之前执行。该文件已经更新，添加了自定义标记帮助程序和视图组件。最后一步是将常用的 `using` 语句添加到文件中，这样就不必在每个视图中都添加了。将文件更新为以下内容：

```html
@using SpyStore.MVC
@using SpyStore.MVC.WebServiceAccess
@using SpyStore.MVC.WebServiceAccess.Base
@using SpyStore.MVC.ViewModels
@using SpyStore.Models.Entities
@using SpyStore.Models.ViewModels
@using SpyStore.Models.ViewModels.Base
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
@addTagHelper *, SpyStore.MVC
```

### 共享视图

`Shared` 文件夹包含应用程序中所有控制器和操作都可以访问的视图。VS2017 模板提供的 `Error.cshtml` 对于此应用程序来说已经足够，无需更新。

### 登录分部视图

登录局部视图封装了菜单栏的右上角，如图 5-2 所示（搜索框已展开）。

![A416920_1_En_5_Fig2_HTML.jpg](img/A416920_1_En_5_Fig2_HTML.jpg)

图 5-2. 基础布局页面的登录视图部分

在 `Shared` 目录中创建一个名为 `LoginView.cshtml` 的新 MVC 视图页面。清除现有内容并添加以下标记：

```html
@if (ViewBag.CustomerName != null)
{
    <p class="navbar-text navbar-right">
        Hello <strong>@ViewBag.CustomerName</strong>!
        <a asp-controller="Cart" asp-action="Index" class="navbar-link">Cart</a>
        <a asp-controller="Orders" asp-action="Index" class="navbar-link">Orders</a>
    </p>
}
<form asp-controller="Search" asp-action="Index" class="navbar-form navbar-right" method="post">
    <div class="input-group">
        <input type="text" class="form-control" placeholder="SEARCH" name="searchString" id="searchString">
        <div class="input-group-btn">
            <button class="btn btn-default" type="submit">
                <i class="glyphicon glyphicon-search"></i>
            </button>
        </div>
    </div>
</form>
```

该视图在文件顶部使用锚点标记帮助器创建指向 `CartController` 和 `OrdersController` 的 `Index Action` 方法的链接。然后，视图使用表单标记帮助器构建搜索表单，并在表单内使用标准 HTML 控件。

### 布局视图

`_Layout.cshtml` 视图是此应用程序中所有视图的基础布局。页面标题通过 `ViewData` 设置，该数据由包含的视图提供。头部使用环境标记帮助器选择加载哪个版本的 CSS 文件（压缩版或未压缩版）。CSS 文件使用链接标记帮助器加载，以解决缓存问题：

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>@ViewData["Title"] - SpyStore.MVC</title>

    <environment include="Development">
        <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.css" />
        <link rel="stylesheet" href="~/css/site.css" />
    </environment>
    <environment exclude="Development">
        <link rel="stylesheet" href="https://ajax.aspnetcdn.com/ajax/bootstrap/3.3.7/css/bootstrap.min.css"
              asp-fallback-href="~/lib/bootstrap/dist/css/bootstrap.min.css"
              asp-fallback-test-class="sr-only" asp-fallback-test-property="position" asp-fallback-test-value="absolute" />
        <link rel="stylesheet" href="~/css/site.min.css" asp-append-version="true" />
    </environment>
</head>
<body>
    @await Html.PartialAsync("_LoginView")
    @RenderBody()
    @await Html.PartialAsync("_Footer")
    <environment include="Development">
        <script src="~/lib/jquery/dist/jquery.js"></script>
        <script src="~/lib/bootstrap/dist/js/bootstrap.js"></script>
        <script src="~/js/site.js" asp-append-version="true"></script>
    </environment>
    <environment exclude="Development">
        <script src="https://ajax.aspnetcdn.com/ajax/jquery/3.3.1/jquery.min.js"
                asp-fallback-src="~/lib/jquery/dist/jquery.min.js"
                asp-fallback-test="window.jQuery"
                crossorigin="anonymous"
                integrity="sha384-tsQFqpEReu7ZLhBVfeVkOqX1qIc4Tt3eRs7pGmSHHeADxm3tIA7I9HM6yLykYW+u">
        </script>
        <script src="https://ajax.aspnetcdn.com/ajax/bootstrap/3.3.7/bootstrap.min.js"
                asp-fallback-src="~/lib/bootstrap/dist/js/bootstrap.min.js"
                asp-fallback-test="window.jQuery && window.jQuery.fn && window.jQuery.fn.modal"
                crossorigin="anonymous"
                integrity="sha384-7mZI4b+2b3b2y3q2pH6Qm1T0R2t93hytEz7HmzFt1pFgYy9BtXEsh7dBZ7ICBGYZ4c">
        </script>
        <script src="~/js/site.min.js" asp-append-version="true"></script>
    </environment>

    @RenderSection("Scripts", required: false)
</body>
</html>
```

# ASP.NET MVC 视图与模板

## 布局结构

`body` 以 `header` 开头，用于构建 Bootstrap 导航系统。视图组件在 Bootstrap `navbar` 内部使用，作为标记帮助器加载（传统的调用调用已被注释掉）。`navbar` 的这一部分在较小的视口中创建了“汉堡菜单”。`header` 还将 `LoginView.cshtml` 作为局部视图加载。

```html
Toggle navigation

SpyStore.MVC

CATEGORIES

@*@await Component.InvokeAsync(nameof(Menu))*@

@Html.Partial("LoginView")
```

布局的下一部分创建页面容器，所有视图都将使用 Bootstrap 样式渲染到该容器中以管理布局。该部分在站点徽标周围使用锚点标记帮助器，并使用菜单视图组件渲染标准菜单栏。`RenderBody` Razor 方法将请求的视图加载到布局中的该位置。

```cshtml
@RenderBody()
```

`footer` 部分使用电子邮件标记帮助器渲染电子邮件链接：

```html
&copy; 2016 - SpyStore.MVC PBK Productions
```

在页脚之后，使用环境标记帮助器加载站点的 JavaScript 文件。如果站点在开发模式下运行，则加载原始文件。如果站点在暂存或生产模式下运行，则为本地内容加载压缩和捆绑的文件，并为框架文件使用 Microsoft CDN。

最终代码创建了可选的 `scripts` 部分（在所有框架文件加载之后），并关闭了 `body` 和 `html` 标签：

```cshtml
@RenderSection("scripts", required: false)
```

## 验证脚本局部视图

加载相关 JavaScript 文件的一种常见机制是将它们放入一个视图中，作为局部视图加载。在 `Shared` 目录中创建一个名为 `_ValidationScriptsPartial.cshtml` 的新 MVC 视图页面。清除现有代码并将其替换为对环境标记帮助器的使用：

现在，任何需要添加验证脚本的视图只需在标记中添加以下内容：

```cshtml
@section Scripts {

@{

await Html.RenderPartialAsync("_ValidationScriptsPartial");

}

}
```

## 添加到购物车视图

添加到购物车视图兼作产品详情视图，如“构建控制器”部分所述。该视图如图 5-3 所示。

![A416920_1_En_5_Fig3_HTML.jpg](img/A416920_1_En_5_Fig3_HTML.jpg)

图 5-3. 添加到购物车视图

要创建该视图，请添加一个名为 `AddToCart.cshtml` 的新 MVC Razor 页面。清除模板代码并添加以下标记：

```cshtml
@model AddToCartViewModel

@{

ViewData["Title"] = @ViewBag.Title;

}

@ViewBag.Header

@Html.EditorForModel()

@{

if (ViewBag.CameFromProducts != null && ViewBag.CameFromProducts)

{

Back to List

}

}

@section Scripts {

@{

await Html.RenderPartialAsync("_ValidationScriptsPartial");

}

}
```

代码首先将视图强类型化为 `AddToCartViewModel` 类。设置标题并为页面添加页眉后，视图使用表单标记帮助器构建用于将 `Product` 添加到购物车的输入表单。在表单内部，`Html.EditorForModel` Razor 帮助器渲染 `AddToCartViewModel.cshtml` 模板（稍后显示）。这是以下代码行的快捷方式：

```cshtml
@Html.EditorFor(model=>model)
```

如果用户来自产品页面或购物车页面，则 `ViewBag.CameFromProducts` 值为 true，并提供“返回列表”链接。否则，它将被隐藏。最后的代码块添加了验证脚本。

## 显示模板

`Boolean.cshtml` 显示模板已提前添加。该站点还使用一个共享显示模板来显示格式正确的日期。

### 日期时间显示模板

在 `Views\Shared\DisplayTemplates` 文件夹中创建一个名为 `DateTime.cshtml` 的新文件。清除模板中的任何代码并添加以下标记：

```cshtml
@using System.Threading.Tasks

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

如果属性可为 null 且没有值，则模板显示“Unknown”。否则，它确保值格式化为短日期。

## 编辑器模板

除了布尔编辑器模板之外，该站点还有一个共享编辑器模板，即 `AddToCartViewModel` 模板。此模板由“添加到购物车”视图使用，如前文图 5-3 所示。

### AddToCartViewModel 编辑器模板

将名为 `AddToCartViewModel.cshtml` 的新文件添加到 `Views\Shared\EditorTemplates` 文件夹。清除模板代码并添加以下标记：

```cshtml
@model AddToCartViewModel

@if (Model.Quantity == 0)

{

Model.Quantity = 1;

}

@Html.DisplayFor(x => x.ModelName)

PRODUCT IMAGES

@Html.DisplayFor(x => x.ModelName)

Price:

@Html.DisplayFor(x => x.CurrentPrice)

Only @Html.DisplayFor(x => x.UnitsInStock) left.

@Html.DisplayFor(x => x.Description)

MODEL NUMBER: @Html.DisplayFor(x => x.ModelNumber)

CATEGORY:

@Model.CategoryName

QUANTITY:
```

## 购物车视图

在 `Views` 文件夹下创建一个名为 `Cart` 的新文件夹。此文件夹将存放 `CartController Action` 方法的视图。该视图如图 5-4 所示。

![A416920_1_En_5_Fig4_HTML.jpg](img/A416920_1_En_5_Fig4_HTML.jpg)

图 5-4. 购物车索引页面

### 索引视图

索引视图列出当前登录的 `Customer` 的所有 `Orders`。向 `Cart` 文件夹添加一个新的 MVC 视图页面，清除现有代码，并添加以下标记：

```cshtml
@model CartViewModel

@{

ViewData["Title"] = "Index";

var cartTotal = 0M;

}

@ViewBag.Header

Product

Price

Quantity

Available

Total

@for (var x = 0; x

&nbsp;

&nbsp;

&nbsp;

&nbsp;

@Html.FormatValue(cartTotal, "{0:C2}")

Checkout
```

顶部的 Razor 块创建了一个变量来保存购物车的总价，并设置了页面标题。在标准布局标记之后，下一个 Razor 块遍历 `CartViewModel` 中的 `CartRecords`。对于每条记录，`cartTotal` 变量会使用 `LineItemTotal` 进行更新，然后使用 `Update.cshtml` 局部视图渲染 `CartRecord`。渲染完所有记录后，显示 `cartTotal`。最后的标记块使用表单标记帮助器渲染表单，以在 `CartController` 上执行 `Buy` 操作。

在结束的 `div` 标签之后，将以下 Razor 和 JavaScript 添加到 `Scripts` 部分：

```cshtml
@section Scripts

{

@{

await Html.RenderPartialAsync("_ValidationScriptsPartial");

}

}
```

```javascript
function success(data, textStatus, jqXHR) {

"use strict";

updateCartPrice();

}
```

# 第一个 Razor 块

加载验证脚本。接下来的 JavaScript 块设置了 Ajax 函数的事件处理程序（在 `CartRecordViewModel.cshtml` 编辑器模板中介绍）。如果调用成功，则更新总费用。如果调用失败，错误函数会指示用户重新加载页面。`complete` 方法仅用于说明目的——在此示例中它不执行任何操作。该方法将在 Ajax 调用完成后执行，无论成功或失败。

`getSum` 方法是一个 `reduce` 函数，它遍历数组并返回所有元素的总和。在 JavaScript 中处理货币时，建议使用 `Math.Round` 函数（同时乘以 100 再除以 100），以防止众所周知的舍入问题。最后一个方法获取所有行项目总金额元素，将元素列表转换为真正的数组，然后使用 `getSum` 方法执行 `reduce` 函数。最后一行利用了一个 JavaScript 技巧，将数字正确格式化为美元货币格式。

```javascript
function error(jqXhr, textStatus, errorThrown) {
    "use strict";
    alert('发生错误：请重新加载页面并重试。');
}

function complete(jqXhr, textStatus) {
    "use strict";
    // 在 AJAX 调用完成后执行，无论成功或失败
}

function getSum(total, num) {
    "use strict";
    return total + Math.round(num.innerText * 100)/100;
}

function updateCartPrice() {
    "use strict";
    var list = $('span[id^="rawTotal"]');
    var total = $.makeArray(list).reduce(getSum, 0);
    $('#CartTotal')[0].innerText = '$' + parseFloat(total).toFixed(2).toString().replace(/(\d)(?=(\d\d\d)+(?!\d))/g, "$1,");
}
```

## 更新分部视图

在 Index 视图上渲染每个单独的购物车记录。新建一个名为 `Update.cshtml` 的 MVC 视图页面，清除内容，并添加以下标记：

```razor
@model CartRecordViewModel

@Html.DisplayFor(model => model.ModelName)
@Html.DisplayFor(model => model.CategoryName)
@Html.DisplayFor(model => model.Description)
@Html.DisplayFor(model => model.CurrentPrice)
@Html.EditorForModel()
@Html.DisplayFor(model => model.UnitsInStock)
@Model.LineItemTotal
@Html.DisplayFor(model => model.LineItemTotal)
```

每个 `tr` 都根据 `CartRecordViewModel` 的 `Id` 被赋予了一个唯一的名称，以便 Ajax 函数确切知道要替换什么。`CartRecord` 由 `CartRecordViewModel.cshtml` 编辑器模板渲染。

## 编辑器模板

`CartController` 有一个编辑器模板，用于显示 `Quantity` 以及 `Update` 和 `Remove` 命令。

### CartRecordViewModel 编辑器模板

在 `Views\Cart` 文件夹中创建一个名为 `EditorTemplates` 的新文件夹。将名为 `CartRecordViewModel.cshtml` 的新 MVC 视图页面添加到此文件夹中。清除现有标记并添加以下内容：

```razor
@model CartRecordViewModel

更新
移除
```

该视图使用表单标记帮助器创建两个不同的表单。第一个用于更新 `Quantity`，第二个用于完全移除 `CartRecord`。以下两个隐藏的 input 元素不使用 Input 标记帮助器，而是使用旧的 Razor 语法来设置其名称和属性。这是为了绕过 Input 标记帮助器的 Ajax 缓存问题：

在 `Update` 表单中，有一些之前未讨论过的标签。`data-ajax` 标签由 `jQuery-ajax-unobtrusive` JavaScript 库提供。如果您在以前版本的 ASP.NET MVC 中使用过 Ajax 表单帮助器，那么这是实现 Ajax 表单的新的改进方法。

表 5-4 列出了由 `jQuery-ajax-unobtrusive.js` 库引入的 `data-ajax` 属性。

**表 5-4. jQuery-ajax-unobtrusive JavaScript 库提供的 Ajax 标签**

| HTML5 data-ajax 标签 | 映射到 JavaScript Ajax 调用 |
| :--- | :--- |
| `data-ajax` | `True` 或 `False`，用于启用或禁用 `Form` 提交上的 AJAX。 |
| `data-ajax-mode` | AJAX 调用应如何影响 `data-ajax-update` 元素。可选值为 `Before`、`After` 或 `REPLACE-WITH`。 |
| `data-ajax-update` | 在 AJAX 返回调用时要更新的 HTML 元素。 |
| `data-ajax-method` | `POST` 或 `GET` |
| `data-ajax-success` | AJAX 调用成功后要调用的 JavaScript 方法。 |
| `data-ajax-failure` | AJAX 调用失败后要调用的 JavaScript 方法。映射到 `error` 方法。 |
| `data-ajax-complete` | AJAX 调用完成后要调用的 JavaScript 方法。 |

## 订单视图

`OrdersController` 的视图负责为当前登录的 `Customer` 显示 `Orders` 和 `OrderDetails`。在 `Views` 文件夹下创建一个名为 `Orders` 的新文件夹。

### 索引视图

索引视图列出了 `Orders` 的顶层信息，如图 5-5 所示。

![A416920_1_En_5_Fig5_HTML.jpg](img/A416920_1_En_5_Fig5_HTML.jpg)

**图 5-5. 订单历史视图**

在 `Views\Orders` 文件夹中添加一个名为 `Index.cshtml` 的新 MVC 视图页面。清除模板代码并替换为以下内容：

```razor
@model IList<Order>

@ViewBag.Header

@for(int x=0;x<Model.Count;x++)
{
    var item = Model[x];
    <tr>
        <td>订单编号</td>
        <td>@Html.DisplayFor(model => item.Id)</td>
        <td>@Html.DisplayFor(model => item.OrderDate)</td>
        <td>@Html.DisplayFor(model => item.ShipDate)</td>
        <td>@Html.DisplayFor(model => item.OrderTotal)</td>
        <td>订单详情</td>
    </tr>
}
```

该视图使用 Bootstrap 网格系统进行布局，并混合使用标签助手和 Razor 助手来显示数据。

### 详情视图

详情视图显示订单中的各个项目，如图 5-6 所示。

![A416920_1_En_5_Fig6_HTML.jpg](img/A416920_1_En_5_Fig6_HTML.jpg)

**图 5-6. 订单详情视图**

在 `Views\Orders` 文件夹中添加一个名为 `Details.cshtml` 的新 MVC 视图页面。清除现有代码并替换为以下内容：

```razor
@model OrderWithDetailsAndProductInfo

@{
    ViewData["Title"] = "详情";
}

@ViewBag.Header

@Html.DisplayFor(model => model.OrderDate)
@Html.DisplayFor(model => model.ShipDate)

账单地址：
张三
123 州街 任意市, UT 55555
电话：(123) 456-7890

送货地址：
张三
123 州街 任意市, UT 55555
电话：(123) 456-7890

产品
价格
数量
总计

@for (int x=0;x<Model.OrderDetails.Count;x++)
{
    var item = Model.OrderDetails[x];
    <tr>
        <td>@Html.DisplayFor(model => item.ModelName)</td>
        <td>@Html.DisplayFor(model => item.Description)</td>
    </tr>
}
```

# Razor代码示例

```razor
@Html.DisplayFor(model => item.UnitCost)

@Html.DisplayFor(model => item.Quantity)

@Html.DisplayFor(model => item.LineItemTotal)

}

&nbsp;

&nbsp;

&nbsp;

@Html.DisplayFor(model => model.OrderTotal)

返回订单历史

```

## 产品视图

`ProductsList` 视图负责显示产品列表页面以及显示 `搜索操作` 方法的结果。通信类别的产品列表如图 5-7 所示。

![A416920_1_En_5_Fig7_HTML.jpg](img/A416920_1_En_5_Fig7_HTML.jpg)

图 5-7. 展示通信类别的产品列表

### ProductList 视图

在 `Views` 文件夹下创建一个名为 `Products` 的新文件夹，然后在 `View\Products` 文件夹中添加一个名为 `ProductList.cshtml` 的新 MVC 视图页面。清除现有内容并替换为以下内容：

```razor
@model IEnumerable

@{

ViewData["Title"] = ViewBag.Title;

}

@if (ViewBag.Featured != true)

{

查看特色产品 &raquo;

}

@ViewBag.Header

@for (int x=0;x item)

}

```

如果操作方法返回的数据不是特色产品列表，该视图会渲染“查看特色产品”链接（使用 Bootstrap 样式呈现为按钮）。然后视图会遍历记录，使用 `ProductAndCategoryBase` 显示模板。

## 显示模板

在 `Views\Products` 文件夹中创建一个名为 `DisplayTemplates` 的新文件夹。

### ProductAndCategoryBase 显示模板

在 `Views\Shared\DisplayTemplates` 文件夹中创建一个名为 `ProductAndCategoryBase.cshtml` 的新文件。清除模板中的任何代码并添加以下标记：

```razor
@model ProductAndCategoryBase

@Html.DisplayFor(x => x.CurrentPrice)

@Html.DisplayFor(x => x.ModelName)

型号：@Html.DisplayFor(x => x.ModelNumber)

@if (ViewBag.ShowCategory)

{

@Model.CategoryName

}

添加到购物车

```

至此，Core MVC Web 应用程序已完成。下一节（也是最后一节）将讨论如何结合 Core MVC RESTful 服务来运行该应用程序。

## 运行应用程序

现在所有 .NET 代码都已编写完成，是时候运行应用程序并查看您辛勤工作的成果了。如果您此时直接按 F5，应用程序将因大量错误而无法运行，因为全部工作被拆分到了三个不同的解决方案中。虽然这比将所有内容放在一个解决方案中更佳（并且使 JavaScript 前端能够按原样重用 EF 和 Core MVC RESTful 项目），但这意味着在 Visual Studio 中调试站点需要进行一些设置。Core MVC 服务（在第 3 章中构建）必须正在运行，Core Web 应用程序才能正常工作。在开发环境中运行 Core MVC 服务有两种选择——您可以从 Visual Studio 运行，也可以使用 .NET CLI 运行。当然，您也可以完全部署该服务应用程序，但这超出了本书的范围。

### 使用 Visual Studio 2017

从 Visual Studio 运行是最简单的方法，但它也消耗最多的内存。如果您有一台性能强劲的开发机器，这不成问题。加载 `SpyStore.Service` 解决方案，然后按 F5。这将以开发模式启动服务应用程序，运行在端口 8477 上（如果您在第 3 章中更改了端口）。通过打开 `launchSettings.json` 文件并检查以下 JSON 块来确认端口：

```json
"iisSettings": {

"windowsAuthentication": false,

"anonymousAuthentication": true,

"iisExpress": {

"applicationUrl": "http://localhost:8477/",

"sslPort": 0

}

},

```

接下来，打开 `SpyStore.MVC` 应用程序中的 `appsetting.json` 文件，并更新以下 JSON 以匹配上述端口号：

```json
"WebServiceLocator": {

"ServiceAddress": "http://localhost:8477/"

}
```

### 使用 .NET 命令行界面 (CLI)

只要当前目录与 `SpyStore.Service.csproj` 文件所在位置相同，就可以使用 .NET Core CLI 运行 Core MVC 应用程序（无论是作为服务还是 Web 应用程序）。需要注意的是，为了加载示例数据，环境必须设置为 Development。

打开命令提示符，导航到 `SpyStore.Service.csproj` 文件所在的目录。输入以下命令来设置环境，然后运行应用程序：

```bash
set aspnetcore_environment=development

dotnet restore

dotnet build

dotnet run

```

第一行将开发环境设置为 Development。其余行现在您应该很熟悉了。NuGet 包被还原，代码被编译，应用程序被运行。在本章的下载文件中，有一个名为 `run_development.cmd` 的命令文件，它正是执行此操作的。

如果您按照本书的步骤操作，服务应用程序的端口是 40001。这可以通过打开 `Program.cs` 文件并检查 `Main` 方法中的代码来确认：

```csharp
public static void Main(string[] args)

{

var host = new WebHostBuilder()

.UseKestrel()

.UseUrls("http://*:40001/")

.UseContentRoot(Directory.GetCurrentDirectory())

.UseIISIntegration()

.UseStartup()

.Build();

host.Run();

}
```

确认 `SpyStore.MVC` 应用程序在 `appsetting.json` 文件中使用了端口 40001：

```json
"WebServiceLocator": {

"ServiceAddress": "http://localhost:40001/"

}
```

# 使用组合解决方案

我意识到这个应用程序中有很多移动部件，包括三个解决方案、自定义 NuGet 包和其他配置细节。在本章的可下载代码中，有两个文件夹包含通过直接引用项目（而不是使用本地 NuGet 文件夹）的应用程序。`SpyStore.Service.Combined` 文件夹包含 Core MVC RESTful 服务。第二个是 `SpyStore.MVCComplete`，它包含 Core MVC Web 应用程序。

需要检查端口配置（如前面章节所述），以确保 Core MVC Web 应用程序能够找到 RESTful 服务。

## 源代码

完整的 `SpyStore.MVCComplete` 解决方案可以在下载文件的 `Chapter 05` 子目录中找到。

## 总结

本章通过完成 `SpyStore.MVC` Web 应用程序，完成了本书中 .NET 的覆盖范围。标签助手是 Core MVC 中两大新特性之一，从一开始就进行了介绍。接下来，构建了所有控制器，包括对模型绑定的更深入讨论。

下一节讨论了服务器端和客户端绑定，创建了两个自定义验证属性和客户端 JavaScript。

接下来，介绍了 View Components（Core MVC 中的另一个重大新特性），并在项目中添加了一个自定义 View Component。

接下来的大节涵盖了应用程序中的所有视图，本节完成了 `SpyStore.MVC` Web 应用程序。最后一节演示了如何运行该应用程序。

# 第二部分

## 客户端工具和 JavaScript 框架

### 6. JavaScript 应用程序工具

自互联网诞生以来，网站一直基于两个组件：服务器和客户端。虽然服务器端一直由众多框架和语言管理，但客户端一直由 JavaScript 主导。2009 年，Node.js ( [`http://nodejs.org`](http://nodejs.org) ) 被编写为一个框架，用于使用 JavaScript 创建 I/O 优化的应用程序（如 Web 服务器），并由 Google 的 V8 JavaScript 引擎执行。Node.js 及其附带的包管理器（Node Package Manager——NPM）的发布创建了一种在桌面和服务器上使用 JavaScript 的机制，提升了命令行工具在 Web 开发领域的受欢迎程度，同时也为开源软件 (OSS) 开发者向社区分发代码提供了一个急需的渠道。本章重点介绍其中一些工具的基本使用技术，旨在帮助读者熟悉将在本书其余部分使用的工具。

#### 我们将介绍哪些工具？

如前所述，已经为 Web 开发创建了许多工具。介绍所有工具将是徒劳的。就本章而言，仅介绍此后将使用的工具。这并非旨在贬低任何未提及的工具。有许多优秀的工具，在为您项目选择框架和工具做出重大决策时，建议进行进一步研究。本章的其余部分重点介绍以下工具。

*   `Node.JS` ( [`http://nodejs.org`](http://nodejs.org) )：用于执行服务器端 JavaScript 的跨平台运行时环境。

*   `Bower` ( [`http://bower.io`](http://bower.io) )：针对客户端框架优化的包管理器。基于 Node.js 和 Git 构建。

*   `Gulp` ( [`http://gulpjs.com`](http://gulpjs.com) )：一个流式构建系统，对代码文件运行任务，基于 Node.js 构建。

*   `SystemJS` ( [`https://github.com/systemjs/systemjs`](https://github.com/systemjs/systemjs) )：一个模块加载器，在浏览器中提供一个 shim 来重写并启用模块加载功能。

*   `WebPack` ( [`https://webpack.github.io/`](https://webpack.github.io/) )：一个构建时模块加载器，将 JavaScript 文件打包成物理包。

#### Node.js

Node.js 是本章的核心内容；文中讨论的其他工具都依赖于它。Node.js 是一个跨平台运行时环境，它利用 Chrome V8 JavaScript 解释器的能力，在服务器或桌面机器上执行 JavaScript 代码。自发布以来，诸如 Web 服务器、服务主机、自动化测试运行器以及众多 Web 开发工具等都是用它构建的。此外，Node.js 自带的包管理器 NPM 为开发者提供了一种分发和使用代码模块的方式，极大地提高了他们的开发效率。

本书介绍了以下两种安装 Node.js 的方法。

*   使用可下载的安装程序文件手动安装
*   使用 Windows 的命令行驱动的 Chocolatey 包管理器安装

如果已经安装了 Node.js v4.0 或更高版本，可以跳过本节。否则，请使用其中一种机制来让 Node.js 运行起来。可以随意跳转到相应的章节，一旦机器设置完毕，再继续阅读“Node.js 入门”部分。鉴于本书侧重于 Visual Studio，因此不介绍在 Mac 上的安装。许多后续说明与 Mac 上的操作类似，但如果您使用 Mac 作为主要机器，建议查阅在线文档。

##### 手动安装 Node.js

安装 Node.js 有多种方法。安装 Node.js 的主要机制是遵循 Node.js 网站下载页面（图 6-1）上的说明，该页面位于 [`https://nodejs.org/en/download`](https://nodejs.org/en/download)。在那里，您可以下载并运行安装程序，它将引导您完成安装步骤。

![A416920_1_En_6_Fig1_HTML.jpg](img/A416920_1_En_6_Fig1_HTML.jpg)

图 6-1.

Node.js 下载页面

安装完成后，您的机器上应该就有了 `node` 命令。要测试这一点，请打开命令提示符并输入 `node -v`。如果该命令返回了版本号，您就可以继续阅读“Node.js 入门”部分。否则，请通过检查您的 Program Files 目录或 `PATH` 变量来验证安装。重启计算机或命令窗口进程通常可以解决此问题。

##### 使用 Chocolatey 包管理器安装 Node

除了可下载的安装程序外，用户还可以通过命令行驱动的包管理器来安装 Node.js。这在其他平台上很常见，但一些 Windows 用户可能不知道可以通过一个名为 Chocolatey 的工具来实现这一点，该工具可在 [`http://chocolatey.org/`](http://chocolatey.org/) 获取。

要使用此技术安装 Node，首先需要安装 Chocolatey。网站上的说明非常简单；只需将以下命令粘贴到管理员命令提示符中，Chocolatey 即可使用。

```
@powershell -NoProfile -ExecutionPolicy Bypass -Command "iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))" && SET PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin
```

安装 Chocolatey 后，输入以下命令。它应该会安装 Node.js 并使其立即可用于命令行。一旦 Chocolatey 完成 Node.js 的安装，您就可以继续阅读“Node.js 入门”部分。

```
choco install nodejs
```

##### 设置 Visual Studio 以使用最新版本的 Node

自 Visual Studio 2015 发布以来，该产品自带了自己的 Node.js 版本和其他基于命令行的 Web 工具。这对于想要安装 Visual Studio 并自动利用这些工具的用户来说非常有用。不幸的是，Visual Studio 安装的 Node.js 版本可能不是最新版本。这可能会引发一些问题，特别是在代码使用了依赖于 ECMAScript 6 特性的情况下，而 ECMAScript 6 直到 Node.js v4 才得到支持（在本书出版时，Visual Studio 自带的是 Node.js v0.10.31，是的，Node.js 的版本号从 v0.XX 跳到了 v4）。

要确定 Visual Studio 附带的 Node.js 版本，请打开命令提示符并导航到以下位置。

```
C:\Program Files (x86)\Microsoft Visual Studio\2017\Professional\Web\External
```

在那里，在命令行上执行 `node -v` 命令。这将告诉您 Visual Studio 当前使用的 Node 版本。

**注意**

在本书撰写期间，Visual Studio 任务运行器中的 gulp 脚本抛出了错误 `ReferenceError: Promise is not defined`。`Promise` 被定义为 ES6 的一部分，它仅适用于 Node.js v4 或更高版本。使用这些 ES6 特性的项目必须确保 Visual Studio 使用的是最新版本的 Node.js。

Mads Kristensen 有一篇博客文章¹深入描述了这个问题。让 Visual Studio 使用最新版本 Node.js 的最简单方法是使用前面描述的某种机制在您的机器上安装 Node.js。这应该会将 `node` 命令的引用作为 `PATH` 环境变量的一部分包含进来。然后，在 Visual Studio 中，依次进入“工具” ➤ “选项” ➤ “项目和解决方案” ➤ “Web 包管理” ➤ “外部 Web 工具”，您可以调整路径的优先级，使得全局 `PATH` 引用比自带 Node 版本的路径具有更高的优先级。图 6-2 显示了这些路径的正确设置，以确保 Visual Studio 和您的命令行使用相同版本的 Node。

![A416920_1_En_6_Fig2_HTML.jpg](img/A416920_1_En_6_Fig2_HTML.jpg)

图 6-2. Visual Studio 外部 Web 工具选项（NPM、Bower、Gulp 等）

## Node.js 入门

现在 Node.js 已安装，您可以在桌面上自由运行 JavaScript 代码。与任何入门教程一样，首先要练习创建一个基本的 Hello World 应用程序。首先，创建一个新目录。在这个新目录中，创建一个名为 `app.js` 的新文件。在此文件中，输入以下代码：

```javascript
console.log("Hello World");
```

这段代码看起来应该非常类似于您在浏览器中编写用于记录日志的代码。这是因为它只是 JavaScript 代码。一旦保存了包含此代码的 `app.js` 文件，请打开命令提示符并导航到该新目录，然后运行 `node app.js`。您应该会看到与图 6-3 中相同的输出。

![A416920_1_En_6_Fig3_HTML.jpg](img/A416920_1_En_6_Fig3_HTML.jpg)

图 6-3. Hello World 示例项目的 Node.js 结果

**注意**

Visual Studio Code 为 Node.js 提供了出色的跨平台开发和调试体验。虽然本书侧重于 Visual Studio 2017，但如果您安装了 Visual Studio Code，则可以打开前面的示例并运行它，效果很好。只需打开该文件夹，加载完成后，按 F5 即可运行应用程序。首次运行项目时，系统会提示您配置启动设置。为调试环境选择 Node.js，然后单击“确定”确认。

Node.js 的妙处在于，任何 JavaScript 语法在这里也同样适用。你可以在这个 `app.js` 文件中尝试其他代码。你也可以直接在命令行中输入 `node` 来进入 REPL（读取、求值、输出、循环）环境，从而直接体验 Node.js。正如其名，REPL 会读取提示符处的代码，对该代码执行 JavaScript 的 `eval` 命令，将输出打印到输出窗口，然后循环或重复执行。

## NPM 简介

虽然 JavaScript 本身非常强大，但 Node.js 的许多强大功能来自于你可以包含在项目中的模块。为了在你的应用程序中管理这些模块，Node.js 使用了一个名为 Node 包管理器（简称 NPM）的配套工具。NPM 是作为 Node.js 的一部分安装的，所以如果你已经安装了 Node.js，那么应该可以直接使用。

在接下来的示例中，将使用 NPM 引入一个名为 `request` 的模块，该模块可以读取网络请求的内容。然后，我们将在代码中使用这个模块来读取来自网络服务器的结果。首先，回到命令提示符，并导航到项目目录。在此目录中，输入以下命令：

```bash
npm install request
```

此命令会访问 `npm` 注册表，并搜索 `request` 模块。如果找到该模块，它会将其安装到 `node_modules` 文件夹中，读取包描述文件，然后继续安装其所有依赖项。此过程会重复进行，直到所有包及其依赖项都得到解析。

默认情况下，NPM 会将模块安装到 `node_modules` 文件夹中。此文件夹包含一个模块依赖项的层级结构。图 6-4 显示了安装 `request` 后的文件夹结构。

![A416920_1_En_6_Fig4_HTML.jpg](img/A416920_1_En_6_Fig4_HTML.jpg)

图 6-4. Node 模块文件夹，左侧文件夹树中标注了包的层级结构

**注意**

NPM 和 Node.js 最初是为服务器端使用而设计的，其依赖项可能会变得相当庞大。这并不特别适合前端 Web 应用程序库。Bower 是另一种包管理解决方案，它试图解决这个问题，本章后面会进行更深入的介绍。

一旦添加了 `request` 模块，就可以使用 `require('request')` 函数在你的代码中使用它。`require` 命令用于加载模块，本章后面会进行介绍。打开 `app.js` 文件，将你的 Hello World 代码替换为以下代码。然后保存文件。

```javascript
var request = require('request');

request('http://www.npmjs.com', function (error, response, body) {
    if (!error && response.statusCode == 200) {
        console.log(body)
    }
})
```

回到项目目录的命令提示符，再次输入命令 `node app.js`。这将访问 [`http://www.npmjs.com`](http://www.npmjs.com) 网站并下载 HTML。然后在回调函数中，代码会检查响应并将 HTML 输出到命令窗口。

## 保存项目依赖项

虽然前面的示例在当前机器上运行良好，但它尚未设置成可以在其他机器上运行。出于多种原因，包括文件大小和许可协议，不建议存储和传输实际的 `node_modules` 文件夹。在前面的示例中，`request` 的依赖项被安装到了 `node_modules` 文件夹中，但并未存储该安装的记录。因此，如果项目在其他机器上打开，尝试加载所需模块时将会收到错误。用户期望在下载项目时恢复包，但依赖项必须存储在包清单中，以便 NPM 知道要安装什么。

**注意**

在 GitHub 上创建项目时，JavaScript 项目的默认 `.gitignore` 文件会忽略 `node_modules` 文件夹。这意味着，如果你从网上下载一个 JavaScript 项目，或者其他人下载了你的代码，首要步骤之一就是使用 `npm install` 命令恢复项目所需的所有 `node_modules` 或依赖项。

这就是 `package.json` 文件发挥作用的地方。`package.json` 是任何 Node.js 应用程序的应用程序清单。此文件包含有关项目的许多重要详细信息，包括存在哪些依赖项。`package.json` 文件只不过是一个文本文件，可以手动创建，但通常更简单的方法是在目录中打开命令提示符并调用以下命令。

```bash
npm init
```

此命令将引导你完成一个向导，询问如何填充 `package.json` 文件。要选择默认值，只需一直按回车键，直到没有更多问题为止。在项目文件夹上运行 `npm init` 后，`npm` 会创建一个 `package.json` 文件，其内容类似于图 6-5。

![A416920_1_En_6_Fig5_HTML.jpg](img/A416920_1_En_6_Fig5_HTML.jpg)

图 6-5. npm init 后的默认 package.json

现在 `package.json` 文件已设置好，它可以用来跟踪项目的依赖项。依赖项可以手动添加到 `package.json` 中，也可以通过 `npm` 安装或链接来添加。既然 `package.json` 文件已存在，请重新安装 `request` 包，但这次使用 `--save` 标志进行安装。

```bash
npm install request –save
```

运行此命令将更新你的 `package.json`，并添加类似于以下内容的内容。

```json
"dependencies": {
    "request": "².72.0"
},
```

# npm 依赖项管理

默认情况下，`npm` 会将依赖项的版本号存储为当前包版本或任何兼容版本。这由包版本号上的 `^` 符号表示。版本号采用 semver 格式进行管理，该格式代表语义化版本控制。完整的格式列表可在 [`https://github.com/npm/node-semver`](https://github.com/npm/node-semver) 上找到。

一旦项目的依赖项配置完成，你就可以自由地分发你的源代码，而无需包含包依赖文件的额外臃肿内容。当项目被下载或 `node_modules` 文件夹被删除时，代码将无法工作，需要恢复这些包。要恢复项目的包，你只需运行以下命令。

```
npm install
```

这个不带任何包名称参数的 `npm install` 命令会读取 `package.json`，并安装所有列为依赖项的包。

## 可执行包

除了可供项目使用的包之外，NPM 还可用于安装打包的可执行文件。这些可执行文件会像其他包一样被安装到 `node_modules` 目录中。除了模块之外，还会在 `node_modules\.bin` 目录下创建一个 `.cmd` 脚本。

为了实际演示这一点，让我们安装一个很棒的包，它可以将任何目录变成一个网络服务器。像其他包一样，首先需要安装它。要安装该包，请打开项目目录的命令行并输入以下命令。

```
npm install http-server
```

现在这个包已经安装好了，请查看图 6-6 中的 `node_modules` 目录。注意，创建了一个 `.bin` 目录，并且在该目录中有一个 `http-service.cmd` 脚本。

![A416920_1_En_6_Fig6_HTML.jpg](img/A416920_1_En_6_Fig6_HTML.jpg)

图 6-6. 包含可执行包的 `node_modules` 目录

要运行该命令，请在项目目录的命令行中输入以下内容。

```
.\node_modules\.bin\http-server -o
```

这将在项目目录下启动一个服务器，端口为 8080。通过提供 `-o` 参数，它会自动在浏览器中打开该站点（图 6-7），但如果未自动打开，你也可以直接打开浏览器访问 `http://localhost:8080`。

![A416920_1_En_6_Fig7_HTML.jpg](img/A416920_1_En_6_Fig7_HTML.jpg)

图 6-7. 使用 `http-server` 包在浏览器中运行的 NodeHelloWorld 项目文件夹

## 本地安装包与全局安装包

在项目中拥有可执行包可以简化开发过程中的许多任务，但在某些情况下，你可能希望包能在任何地方访问，而不仅仅是在项目文件夹中。幸运的是，NPM 提供了全局安装包的选项。Bower、Gulp 和 WebPack 就是通过这种方式安装的。本质上，全局安装会将包安装到 `%UserProfile%\AppData\Roaming\npm`，这个路径在安装 Node.js 时已被添加到 `PATH` 环境变量中。

要全局安装上一示例中的包，请使用以下命令。`-g` 或 `--global` 参数告诉 `npm` 在机器上全局安装该包。

```
npm install http-server -g
```

本节的目的是让你了解 Node.js 是什么，以及如何在项目本地和系统全局上管理和使用不同的包。虽然你可以用 Node.js 编写一些强大的代码，但本书侧重于其他框架，你只需掌握 Node.js 及其工具的相关知识即可。

Node.js 和 NPM 非常强大，并且随着每天都有新包发布，它们的功能也在不断扩展。本章的剩余部分将重点介绍本书中会使用的其他工具。

## Bower

虽然 Node.js 最初是为服务器端设计的，但它在 JavaScript 社区中的流行度及其包管理能力也使其对客户端开发者和框架极具吸引力。不幸的是，由于一些核心的包存储策略，`npm` 并不适合在浏览器中使用。有多种技术可以规避这些问题。作为 NPM 的替代方案，专门为最终部署到 Web 的客户端框架设计的 Bower [`http://bower.io`](http://bower.io) 应运而生。

要完全理解使用 NPM v2 或更早版本与使用针对客户端框架优化的 Bower 之间的区别，最好通过一个示例来看。假设有两个包都依赖于 jQuery：`jquery-daterangepicker` 和 `jquery-file-upload`。使用 NPM 安装这两个包时，模块的最终文件夹结构将类似于图 6-8。

![A416920_1_En_6_Fig8_HTML.jpg](img/A416920_1_En_6_Fig8_HTML.jpg)

图 6-8. 每个项目中嵌套了重复的 jQuery 依赖项的 `node_modules` 文件夹

通过 Bower 安装相同的两个包将产生如图 6-9 所示的文件夹结构。

![A416920_1_En_6_Fig9_HTML.jpg](img/A416920_1_En_6_Fig9_HTML.jpg)

图 6-9. 展示依赖项如何被扁平化的 `bower_components` 文件夹

> **注意**
> NPM 版本 3 对其依赖解析策略进行了一些改进，[`https://docs.npmjs.com/how-npm-works/npm3`](https://docs.npmjs.com/how-npm-works/npm3)。这些特性挑战了 Bower 的许多价值主张，但 Bower 仍然很受欢迎。`npm` 中也有一些选项，例如 `browserify` 和 `dedupe`，它们会强制 `npm` 更好地与前端包协同工作。

注意上述两种结构中 jQuery 的存储方式；它们之间的区别在于嵌套依赖项的处理。在 NPM 中，嵌套依赖项作为其父级的一部分进行连接和版本控制。这对于桌面和服务器组件来说效果很好。而使用 Bower 时，所有依赖项都在全局范围内解析，并以扁平结构存储。这减少了重复，并将冲突解决过程提前到包安装时。

减少重复对于 Web 应用的性能至关重要。它还能减少潜在的 bug 以及需要部署到 Web 服务器的文件数量。

### Bower 和 Visual Studio

与 Node.js 类似，Visual Studio 也捆绑了 Bower 及其组件的一个版本。如果你打算使用 Visual Studio 内置的（本章后面会介绍）Bower 包管理工具，则无需按照以下说明安装 Bower。如果你除了 Visual Studio 之外，还希望从命令行访问 Bower，建议你按照这些安装说明进行操作。

### 安装 Bower 的先决条件

安装 Bower 非常简单，说明文字实际上只有四行。虽然安装 Bower 很容易，但它确实需要一些先决条件才能正常工作。第一个先决条件是 Node.js，本章前面已经介绍过。使用 Bower 的第二个先决条件是 Git。如果已经安装了 Git，只需确认它位于你的 `PATH` 环境变量中并且可以从命令行访问即可。如果命令有效，则继续执行“安装 Bower”部分。

### 安装 Git

安装 Git 有多种选择。要获取最新说明，最好查看 Git 网站上的官方说明：[`https://git-scm.com/book/en/v2/Getting-Started-Installing-Git`](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)。对于 Windows 系统，你可以从 Git 网站下载可执行文件并手动安装。该安装程序会提示一些关于文件类型处理和行尾字符的安装问题。屏幕会提供详细说明，因此请为你和你的团队选择最佳选项，然后继续完成安装。

或者，也可以像之前的 Node 示例一样，使用 Chocolatey 来安装 Git。安装 Chocolatey 后，以管理员权限打开命令提示符。在该提示符下，输入以下命令。

```
choco install git
```

这将启动 Chocolatey 安装程序，它会下载工具并将其安装到你的机器上。安装完成后，在命令行输入 `git` 命令。如果安装正确，应该会显示 Git 帮助文档。如果收到命令无法识别的消息，请尝试关闭所有命令提示符实例并重新启动。如果之后仍有问题，你可能需要确保 Git 所在的路径位于 `PATH` 环境变量中。默认情况下，Git 安装在 `C:\Program Files\Git\cmd`。

### 安装 Bower

安装完所有先决条件后，你就可以安装 Bower 了。官方说明可以在线找到：[`http://bower.io`](http://bower.io)。为了保持其说明的简洁性，以下是安装 Bower 所需的一行命令。

```
npm install -g bower
```

# 使用 Bower

现在 Bower 已安装，应该可以从命令提示符访问该命令了。使用 Bower 类似于使用 `npm`。许多命令应该都很熟悉。

与使用 NPM 一样，你可以通过使用 `bower install` 命令直接将包安装到一个新文件夹中。不过，如果你正在构建一个可能被其他开发人员使用的项目，你应该初始化目录并保存对所需包的引用。为此，请打开命令提示符，进入项目的新文件夹，然后运行以下命令。

```
bower init
```

此命令会提示一些基本问题来描述你的项目。要接受默认值，只需按 Enter 键，直到返回命令提示符。回答完问题后，项目目录中会生成一个 `bower.json` 文件（图 6-10）。此文件包含有关你的项目及其依赖项的配置信息。与 `package.json` 文件一样，如果项目被发布，也会用到此文件。

![A416920_1_En_6_Fig10_HTML.jpg](img/A416920_1_En_6_Fig10_HTML.jpg)

图 6-10. 示例项目的 `bower.json` 配置文件

## 安装 Bower 包

许多前端 JavaScript 框架都可以通过 Bower 获取。要查看完整的包列表并搜索不同的选项，请访问 Bower 网站 [`http://bower.io`](http://bower.io)（图 6-11）。

![A416920_1_En_6_Fig11_HTML.jpg](img/A416920_1_En_6_Fig11_HTML.jpg)

图 6-11. Bower 网站的搜索包页面

在注册表中找到包后，打开命令提示符并进入项目根目录。在那里，输入命令 `bower install <pkgname> --save`，其中 `<pkgname>` 是要安装的包的名称。以下是一个用于在选定项目中安装 bootstrap 的命令示例。与 NPM 类似，安装时使用 `--save` 标志会将包记录为 `bower.json` 文件中的依赖项。

```
bower install bootstrap --save
```

> **注意**
> Visual Studio 团队在 Visual Studio 中包含了多项功能，以简化这些工具在 IDE 中的使用。例如，如果项目中安装了包（无论是 `npm`、Bower 还是 NuGet 包），则在打开项目时，这些包将自动还原。

## 使用 Visual Studio 安装 Bower 包

除了在命令行中使用 Bower 之外，Visual Studio 2015 还在 IDE 中集成了包管理体验，其工作方式与 NuGet 工具类似。要查看实际效果，你需要一个全新的 ASP.NET Core 项目作为起点。

首先，打开 Visual Studio，从“开始”页面的“新建项目”部分选择“ASP.NET Core Web 应用程序 (ASP.NET Core)”，或者选择“更多项目模板”并在列表中找到它。输入与示例项目匹配的名称，然后单击“确定”。将出现“新建 ASP.NET 项目”对话框。在该对话框中，选择屏幕左上角的“空 ASP.NET 模板”，如图 6-12 所示，然后单击“确定”。

![A416920_1_En_6_Fig12_HTML.jpg](img/A416920_1_En_6_Fig12_HTML.jpg)

图 6-12. 新建 ASP.NET 项目对话框

创建新项目后，在“解决方案资源管理器”中右键单击该项目，然后选择“管理 Bower 包”。这将启动 Visual Studio Bower 包管理器 UI，如图 6-13 所示。

![A416920_1_En_6_Fig13_HTML.jpg](img/A416920_1_En_6_Fig13_HTML.jpg)

图 6-13. Visual Studio 中的管理 Bower 包 UI

> **注意**
> 此处的示例展示了 ASP.NET Core 项目的“管理 Bower 包”UI。在 Visual Studio 中管理 Bower 包适用于 ASP.NET 和 ASP.NET Core 项目类型。

在“管理 Bower 包”UI 中有三个选项卡：“浏览”、“已安装”和“可用更新”。“浏览”选项卡提供了一种搜索注册表并从在线安装包的方法。“已安装”选项卡显示已随项目安装的包列表。这些包不必实际安装为 `bower.json` 文件的一部分。Bower 包只是从 `bower_components` 文件夹中读取。最后一个选项卡是“可用更新”，它使得使用 Visual Studio 变得非常强大。此选项卡显示服务器上存在更新版本的任何特定包，并提供一键升级包的简便机制。这是命令行工具难以实现的功能。

> **注意**
> 在发布时，Visual Studio 没有为 NPM 包提供类似于 Bower 包管理器的包管理解决方案。Visual Studio 确实在 ASP.NET Core 项目的“解决方案资源管理器”中提供了 Bower 和 NPM 包作为依赖项的列表，但无法编辑或查看 NPM 包。

决定何时使用 Bower 和 NPM 可能很棘手。许多包同时发布在这两个地方，并且网上有大量文章给出相互矛盾的建议。但一般来说，Bower 用于客户端框架，而 NPM 用于所有其他包。更令人困惑的是，这个领域出现了一个名为 JSPM（[`http://jspm.io`](http://jspm.io)）的新手，即 JavaScript 包管理器。他们的目标是通过创建他们所谓的无摩擦包管理解决方案来解决 NPM 和 Bower 的问题，该解决方案旨在与稍后将讨论的模块加载器一起使用。在发布时，许多框架尚未完全采用 JSPM 来替代 NPM 和 Bower，但鉴于 JavaScript 生态系统的变化速度，随着时间的推移，流行度的转变并不令人惊讶。不过，在大多数情况下，这些工具的功能有所重叠，Web 开发人员使用其中任何一种都能取得成功。

# Gulp

与 .NET 和其他托管语言不同，JavaScript 没有编译器。没有强制要求你创建可执行文件来运行你的网站。尽管如此，已经创建了许多框架和工具来检查和验证 JavaScript 代码。这些框架和工具需要在项目代码之上执行，并以某种方式对其进行操作，以便为生产使用做好准备。这些任务通常由任务运行器处理，它定义了在构建步骤中需要对代码执行的任务。

Gulp（[`http://gulpjs.com`](http://gulpjs.com)）是一个用于构建 Web 应用程序的流行任务运行器。Gulp 是一个基于代码而非配置的框架，它利用了内置的 Node Stream 功能。其网站宣称有四个核心优势：

*   Gulp 易于使用，因为它使用 JavaScript 代码而非自定义配置文件。
*   Gulp 高效，因为它使用流，无需中间 I/O 写入。
*   Gulp 高质量，因为它对插件强制执行标准。
*   Gulp 易于学习，因为它简单。

Gulp 可用于许多不同的任务。以下是你可能遇到的一些任务列表，这些任务将受益于诸如 Gulp 之类的任务运行器的自动化。

*   将文件从一个位置复制到另一个位置。
*   将多个 JavaScript 文件合并为一个。
*   验证 JavaScript 语法是否正确并符合编码规范。
*   向代码文件添加版本和标头信息。
*   根据目录中的文件注入代码或基于 HTML 的内容。
*   转译 JavaScript 或 TypeScript 代码。
*   准备用于部署到包管理注册表的包。
*   将 LESS/SASS 代码编译为 CSS 文件。
*   压缩 JavaScript 和 CSS 代码以缩小文件大小，从而加快下载速度。
*   执行特定于框架的功能，例如将 HTML 模板代码包装在 Angular 模板指令中。

有关 Gulp 插件的完整列表，请参阅 Gulp 网站。它包含可用插件列表（[`http://gulpjs.com/plugins`](http://gulpjs.com/plugins)）。你也可以在 NPM 库中搜索以 `gulp-` 开头的包。本章接下来的几节将提供在本书创建的应用程序上下文中使用 Gulp 的示例。在运行第一个示例之前，需要安装 Gulp。下一节将介绍使用 NPM 安装 Gulp。

## 安装 Gulp

一旦安装了 NPM，安装 Gulp 以及所有相关的 Gulp 插件就非常容易。使用 NPM，你可以全局安装 `gulp-cli`，即 Gulp 命令行界面，这使该命令在你的系统上可用。打开命令提示符并进入任意目录，运行以下命令来安装 Gulp。

```
npm install -g gulp-cli
```

此命令会将 `gulp` 命令添加到当前系统的 `PATH` 变量中。如果你在某个目录下运行 `gulp` 命令，此时会收到一条错误消息，提示 Gulp 未在本地安装，如图 6-14 所示。接下来，你需要导航到一个名为 `HelloGulp` 的新项目目录，并使用以下命令在你的项目中安装 Gulp。

![A416920_1_En_6_Fig14_HTML.jpg](img/A416920_1_En_6_Fig14_HTML.jpg)

图 6-14. Gulp 未在本地安装时的安装错误

npm init

npm install gulp --save

现在项目目录已初始化且 Gulp 已安装，你应该能够再次运行 Gulp。这次应该会出现一条新消息，提示 `No gulpfile found`，如图 6-15 所示。

![A416920_1_En_6_Fig15_HTML.jpg](img/A416920_1_En_6_Fig15_HTML.jpg)

图 6-15.

当前目录中不存在 gulpfile 时的 Gulp 错误。

此消息意味着 Gulp 已安装并正常工作。这自然引出了下一节内容：在 gulpfile 中创建你的第一个 gulp 任务。

## 使用 Gulp 复制文件

使用 Gulp 最基本且最常用的命令之一就是复制文件。无论你是将文件从 `node_modules` 或 `bower_components` 文件夹移动到 `wwwroot` 文件夹，还是将文件复制到某个输出目录，命令都是相同的。

首先，导航到你的 `HelloGulp` 文件夹，并创建一个名为 `hello.txt` 的新文本文件。此文件可以包含任何文本；它仅用于演示复制操作。接下来，你需要创建一个 `gulpfile.js`，它将作为你任务的定义文件。将以下代码粘贴到这个新的 `gulpfile.js` 中。

```javascript
var gulp = require('gulp');

gulp.task('copy', function() {

return gulp.src('hello.txt')

.pipe(gulp.dest('./output/'));

});
```

代码的第一行指定了运行此代码需要 Gulp。之后，它调用了一个函数来定义要执行的任务。一个任务包含名称、逻辑以及可选的依赖任务或子任务，这些将在后续章节中讨论。在上面的例子中，任务被命名为 `copy`。下一个参数是一个函数，当任务运行时执行。该函数的返回类型预期是一个 Node.js `Stream` 对象。流非常适合此任务，因为它不需要将任何中间文件写入磁盘，它只是提供了一个要完成活动的定义或管道。实际的执行由任务运行器在函数返回后处理。管道中的每个活动处理输入并返回输出，这些输出将作为下一个活动的输入。在上面的例子中，初始流由 `gulp.src("hello.txt")` 调用定义。这告诉 Gulp，管道的输入是 `hello.txt` 文件。然后，该文件通过 `pipe` 命令传递到管道中的下一个活动。在这个简单的任务中，管道中唯一的其他活动是将文件写入由 `gulp.dest('./output/')` 命令指定的新位置。图 6-16 展示了此任务运行的一个示例。如果你运行此命令，你会注意到 `hello.txt` 文件被复制到了一个名为 `output` 的新目录中。

![A416920_1_En_6_Fig16_HTML.jpg](img/A416920_1_En_6_Fig16_HTML.jpg)

图 6-16.

运行第一个 Gulp 复制示例的结果

**注意**

Grunt ([`http://gruntjs.com`](http://gruntjs.com)) 是另一个流行的任务运行器，它基于配置语法。由于 Gulp 的速度、近期在社区中的流行度以及作者的个人偏好，本书选择在示例中重点介绍 Gulp。鼓励读者同时评估 Gulp 和 Grunt，以便更好地理解各自的优缺点。

## Gulp 中的依赖关系

在构建过程中，你经常需要按顺序执行一系列任务，并确保前一步骤已成功完成。例如，在将 SASS 代码复制到输出目录之前，需要先将其编译为 CSS，或者在构建项目之前将依赖文件复制到引用位置。幸运的是，Gulp 通过提供的重载的第二个参数内置了此功能。

为了演示这一点，我们将扩展 `copy` 任务，使其在运行复制逻辑之前先清理（即删除）输出目录的内容。清理任务需要一个额外的模块 `del`，该模块需要先通过 NPM 安装才能使用。要添加此模块，请在命令行中运行以下命令。

```bash
npm install del --save
```

现在所需的 `del` 模块已安装，打开 gulpfile 并修改它，使其包含以下代码。

```javascript
var gulp = require('gulp');

var del = require('del');

gulp.task('clean', function() {

return del('./output/');

});

gulp.task('copy', ['clean'], function() {

return gulp.src('hello.txt')

.pipe(gulp.dest('./output/'));

});
```

此任务与之前示例的不同之处在于第二个参数。与之前的匿名函数不同，`copy` 任务的第二个参数是一个表示依赖任务的字符串数组，而任务函数则作为第三个参数提供。这意味着当调用 `copy` 任务时，它会先调用 `clean`。要查看此示例的实际效果，请打开命令行并运行以下命令。

```bash
gulp copy
```

## Visual Studio 中的任务运行器资源管理器

Visual Studio 中新增的另一个工具称为任务运行器资源管理器。它位于“视图” ➤ “其他窗口” ➤ “任务运行器资源管理器”下。此工具读取 Gulp 或 Grunt 文件中的任务，并提供一种在 Visual Studio 中双击执行任务的方式。图 6-19 展示了一个示例 Web 应用程序的任务运行器资源管理器示例。

![A416920_1_En_6_Fig19_HTML.jpg](img/A416920_1_En_6_Fig19_HTML.jpg)
图 6-19. 来自 Visual Studio 的任务运行器资源管理器

在任务运行器资源管理器的左侧，列出了来自 `gulpfile.js` 的任务。双击这些任务会在右侧打开一个新标签页，并在该新窗口中显示任务的输出。

任务运行器资源管理器提供了一项功能，允许开发者将 gulp 任务绑定到项目的生成操作上。右键单击左侧的任务会显示绑定选项。在“绑定”下拉菜单中，可以选择或取消选择与所选任务的绑定关联。可用的绑定选项包括：生成前、生成后、清理和项目打开。

## Gulp 总结

Gulp 任务的可能性非常多。幸运的是，Gulp 文档以他们称之为“配方”的格式提供了许多此类任务的示例。这些配方，如图 6-20 所示，可以在线查阅，网址为 [`https://github.com/gulpjs/gulp/tree/master/docs/recipes`](https://github.com/gulpjs/gulp/tree/master/docs/recipes)。

![A416920_1_En_6_Fig20_HTML.jpg](img/A416920_1_En_6_Fig20_HTML.jpg)
图 6-20. Gulp 的文档包含了用于启发思路的配方

对于传统的 .NET 开发者来说，学习 NPM、Bower 和 Gulp 这类工具确实存在一定的学习曲线。目前的趋势似乎是先创建一个命令行工具来执行某些逻辑，然后在这些命令行工具之上构建用户界面和扩展以改善体验。Visual Studio 团队正以快速的节奏持续添加功能，这些功能以用户友好的方式暴露了越来越多的命令行工具。目前，开发者理解命令行和前端用户界面这两个世界都很重要。

## 模块加载器

模块化是 JavaScript 中的一个核心概念，它使我们能够构建更大、更复杂的应用程序。最新版本的 JavaScript 在加载器规范（[`https://github.com/whatwg/loader/`](https://github.com/whatwg/loader/)）中原生支持模块。不幸的是，在本书出版时，现代浏览器并不支持模块。因此，如果你想使用模块，就必须使用第三方模块加载器。

在模块加载器方面，将介绍两个选项——SystemJS（一个用于浏览器的在线模块加载器）和 WebPack（一个构建时预打包工具，它提前将模块组合成一个可以从文件系统加载的单个文件）。本节将涵盖这两个模块加载器。

> **注意**
> ASP.NET 长期以来一直有一个名为 ASP.NET Bundling 的功能。这些功能作为名为 Bundler & Minifier 的 Visual Studio 库项保留在 ASP.NET Core 中，可在 [`https://marketplace.visualstudio.com/items?itemName=MadsKristensen.BundlerMinifier`](https://marketplace.visualstudio.com/items?itemName=MadsKristensen.BundlerMinifier) 获取。虽然此功能可用且能产生类似的结果，但如果你手动将捆绑包中的所有文件包含进来，它缺乏读取 JavaScript 并根据代码确定其所需导入的支持。

### 什么是模块

JavaScript 中的模块是一种表示可重用代码小单元的方式。在使用 JavaScript 构建大型应用程序时，它们对于可维护性至关重要。事实上，本书涵盖的许多单页应用框架都是基于模块的。即使之前不明显，本章中其实已经使用过模块。之前任何时候使用 `require` 命令，那都是在使用模块。

为了理解这个概念，让我们以一个简单的计算器为例。这个计算器，如下代码所示并保存为 `calculator.js`，代表了将由模块加载器使用的可重用计算器代码。

```javascript
module.exports = (function() {
    function Calculator() {}
    Calculator.prototype.add = function(left, right) {
        return left + right;
    };
    return Calculator;
})();
```

这段代码代表了 JavaScript 中类的 ES5 版本，该类包含方法。在这个例子中，有一个 `add` 方法，我们的应用程序将用它来对两个数字进行加法运算。在这段代码的第一行，它将 `module.exports` 的值设置为 `Calculator`。这个命令将计算器定义为一个可供其他代码重用的模块，并允许将计算器导入到应用程序的其他部分。

以下代码代表了一个使用该计算器的简单应用程序。为了本示例的目的，假设这段代码位于一个名为 `app.js` 的文件中。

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

注意，`app` 类通过其模块使用了前一段代码中的计算器。为此，它使用 `require` 语句加载了计算器。这将结果变量（在本例中为 `Calculator`）设置为前一个示例中的 `module.exports`。然后，可以使用那个 `Calculator` 类引用来创建一个名为 `calculator` 的 `Calculator` 类的新实例，然后可以使用该实例来调用 `add` 方法。

这个简单的 JavaScript 计算器应用程序的最后一个组件是 HTML。以下代码代表了该应用程序所需的 HTML。

```html
<!DOCTYPE html>
<html>
<head>
    <title>Calculator Example with SystemJS</title>
</head>
<body>
    <input id="var1" type="number" />
    <input id="var2" type="number" />
    <button id="addButton">Add</button>
    <input id="result" type="number" />
    <script src="https://ga.jspm.io/npm:systemjs@0.19.27/dist/system.js"></script>
    <script>
        System.import('./app.js');
    </script>
</body>
</html>
```

# Calculator Example with SystemJS

应用程序的 HTML 非常简单。基本上有三个文本字段——两个用于输入，一个用于输出——以及一个按钮。它们都通过 `app.js` 文件使用的 ID 进行关联。

不幸的是，如果添加了前两段代码（`calculator.js` 和 `app.js`）的 `script` 标签，浏览器会抛出错误。这是因为浏览器不知道 `require` 语句是什么意思。在本书出版时，最新的浏览器不支持模块加载。这就是模块加载器发挥作用的地方。对于 SystemJS 和 WebPack 模块加载器的示例，都将使用这个计算器代码。

## SystemJS

SystemJS 是一个基于配置的模块加载器。SystemJS 为浏览器提供了一个垫片（shim），它可以修改导入的 JavaScript 文件，并提供一种机制来启用模块的导出和导入。

为了在这个应用程序中启用 SystemJS，必须将 SystemJS 库添加到项目中。这段代码可以在本章示例代码的 SystemJS 文件夹中找到。在示例代码中，SystemJS 库是通过 NPM 添加的。为此，请创建一个新目录，并将三个文件——`app.js`、`calculator.js` 和 `index.html`——放入其中。然后，打开命令提示符并运行以下命令。

```
npm install systemjs
```

这会将 `systemjs` 库下载到 `node_modules` 文件夹中，以便使用。下载完库后，在 HTML 文件底部注释所指的位置包含以下 `script` 标签。

本例所需的最小配置是告诉 SystemJS 应用程序的根文件是什么。在这种情况下，添加代码是为了告诉 SystemJS 加载 `app.js` 文件。然后，SystemJS 会检查 `app.js` 文件，找到所有依赖项并确保它们被加载。以下代码指示 SystemJS 加载 `app.js` 文件。

```
System.import('app.js').catch(console.error.bind(console));
```

有了这两个 `script` 标签，整个应用程序就会被加载。在更大的应用程序中，这可以非常强大，无需任何额外代码即可加载大量应用程序和第三方脚本。此外，这段代码还设置了一些基本的错误处理，以确保错误被输出到控制台。

现在，`index.html` 文件已被修改为使用 SystemJS 加载应用程序，因此可以通过本章前面讨论的 `http-server` 包来托管和启动该文件夹。如果你使用的是示例代码，`http-server` 调用已包含在 `package.json` 文件的 `scripts` 部分中，如下所示。

```
"scripts": {
    "serve": "http-server -o"
},
```

要执行此命令，请使用 `npm run` 命令运行 serve 任务，如下所示。

```
npm run serve
```

要了解 SystemJS 正在做什么，请打开浏览器中的开发者工具，并检查已加载的 `app.js` 和 `calculator.js` 文件的结果。查看 `calculator.js` 文件，你会发现原始文件已被修改，并且包裹了一些额外的代码。以下代码显示了 SystemJS 所做的更改。

```
(function(System, SystemJS) {(function(require, exports, module, __filename, __dirname, global, GLOBAL) {
    // 为简洁起见，删除了原始的 Calculator.js 代码。
}).apply(__cjsWrapper.exports, __cjsWrapper.args);
})(System, System);
```

SystemJS 不仅检查了 `app.js` 并确定需要加载 `calculator.js` 文件，还为之前会抛出错误的代码（例如 `module.exports` 和 `require`）提供了实现。这些替代实现（或称 shim）在 `__cjsWrapper.args` 参数中提供。

这段代码为手动为应用程序所需的所有内容包含多个 `script` 标签提供了一种不错的替代方案。此外，它允许开发者在 JavaScript 应用程序的代码可维护性和模块化方面朝着正确的方向迈出步伐。此示例旨在演示使用 SystemJS 进行模块加载的概念。还有更多的配置选项和多种构建应用程序的方式。有关 SystemJS 的更多信息，请查阅 [`https://github.com/systemjs/systemjs`](https://github.com/systemjs/systemjs) 上的在线文档。

## WebPack

在前面的示例中，SystemJS 被用来提供一个浏览器内的 shim 来加载模块。虽然这实现了目标，但它可能会给浏览器带来一些负担，因为它需要加载多个文件。根据应用程序及其依赖项的大小，可能需要加载数百个脚本。WebPack 近年来变得流行，它提供了构建时的模块加载能力。它将应用程序所需的众多文件连接成一个简洁的包或一组打包文件。

与 SystemJS 不同，WebPack 是一个命令行构建工具，在开发者的机器或构建机器上运行。要开始使用 WebPack，请使用以下命令在系统上全局安装 WebPack。

```
npm install webpack –g
```

WebPack 也需要安装在项目目录中。为此，请创建一个新目录，并包含上一节中的三个计算器文件——`app.js`、`calculator.js` 和 `index.html`。本章的示例代码还包含一个 `WebPackCalculator` 文件夹，其中包含此示例的完整代码。创建目录后，从命令行导航到该目录，并执行以下命令以在本地为项目安装 WebPack。

```
npm install webpack
```

现在 WebPack 已安装，需要对其进行配置。与使用 `index.html` 文件配置模块加载器的 SystemJS 不同，WebPack 在开发者的机器上运行，因此需要单独配置。要配置 WebPack，请创建一个名为 `webpack.config.js` 的新文件，并包含以下代码。

```
module.exports = {
    entry: "./app.js",
    output: {
        path: __dirname + "/dist",
        filename: "bundle.js"
    }
};
```

WebPack 配置中有两个配置选项。第一个是入口点 `app.js`。WebPack 从入口点开始扫描所有需要的文件，就像 SystemJS 在前一个示例中所做的那样。第二个配置选项是输出。这告诉 WebPack 在合并应用程序内容后应将内容写入何处。在这种情况下，应用程序中的所有 JavaScript 都将被写入一个名为 `dist/bundle.js` 的文件。有许多不同的配置选项，包括使用不同类型的加载器。有关其他配置选项的信息，可以在 WebPack 网站 [`https://webpack.github.io/`](https://webpack.github.io/) 上在线找到。

现在 WebPack 已安装并配置完毕，可以使用 `webpack` 命令执行它。要执行 WebPack 并从应用程序代码生成 `bundle.js` 文件，请运行以下命令。

```
webpack
```

图 6-21 显示了调用 `webpack` 命令时显示的输出消息。

![A416920_1_En_6_Fig21_HTML.jpg](img/A416920_1_En_6_Fig21_HTML.jpg)

图 6-21. 在计算器项目上运行 webpack 命令时的输出消息

最后一步需要包含一个指向这个新生成的 `bundle.js` 文件的 `script` 标签。以下代码显示了需要包含在 `index.html` 文件底部的那一行。

此时，可以像上一个示例一样使用 `http-server` 运行应用程序。如果你使用的是示例代码，`package.json` 中包含一个内置脚本，允许你通过 NPM 运行该命令。以下命令将运行应用程序并启动浏览器到计算器应用。

```
npm run serve
```

看到模块加载器仅用一个文件和极少的配置就能工作，这真是太棒了，但它是如何工作的呢？以下代码显示了为计算器项目生成的 `bundle.js` 文件。

```
/******/ (function(modules) { // webpackBootstrap
/******/        // The module cache
/******/        var installedModules = {};
/******/        // The require function
/******/        function __webpack_require__(moduleId) {
```


/******/                // Check if module is in cache

/******/                if(`installedModules`[`moduleId`])

/******/                        return `installedModules`[`moduleId`].`exports`;

/******/                // Create a new module (and put it into the cache)

/******/                var `module` = `installedModules`[`moduleId`] = {

/******/                        `exports`: {},

/******/                        `id`: `moduleId`,

/******/                        `loaded`: false

/******/                };

/******/                // Execute the module function

/******/                `modules`[`moduleId`].`call`(`module`.`exports`, `module`, `module`.`exports`, `__webpack_require__`);

/******/                // Flag the module as loaded

/******/                `module`.`loaded` = true;

/******/                // Return the exports of the module

/******/                return `module`.`exports`;

/******/        }

/******/        // expose the modules object (`__webpack_modules__`)

/******/        `__webpack_require__`.`m` = `modules`;

/******/        // expose the module cache

/******/        `__webpack_require__`.`c` = `installedModules`;

/******/        // `__webpack_public_path__`

/******/        `__webpack_require__`.`p` = "";

/******/        // Load entry module and return exports

/******/        return `__webpack_require__`(0);

/******/ })

/************************************************************************/

/******/ ([

/* 0 */

/***/ function(`module`, `exports`, `__webpack_require__`) {

var `Calculator` = `__webpack_require__`(1);

var `calculator` = new `Calculator`();

var `addButton` = `document`.`getElementById`("addButton");

`addButton`.`addEventListener`('click', function() {

var `var1Field` = `document`.`getElementById`('var1');

var `var2Field` = `document`.`getElementById`('var2');

var `resultField` = `document`.`getElementById`('result');

var `var1` = `var1Field`.`value`;

var `var2` = `var2Field`.`value`;

var `result` = `calculator`.`add`(+`var1`, +`var2`);

`resultField`.`value` = `result`;

});

/***/ },

/* 1 */

/***/ function(`module`, `exports`) {

`module`.`exports` = (function() {

function `Calculator`() {}

`Calculator`.`prototype`.`add` = function(`left`, `right`) {

return `left` + `right`;

};

return `Calculator`;

})();

/***/ }

/******/ ]);


# 7. TypeScript 简介

首先，请注意文件顶部以 `/*******/` 开头的一堆行。这是 WebPack 代码，包含与 SystemJS 项目类似的垫片代码。此外，`app.js` 和 `calculator.js` 的内容也已作为该文件的一部分包含在内，如代码中的 0 和 1 注释所示。WebPack 并非用钩子包装这些调用，而是修改文件本身，当你浏览示例代码时，会注意到 `app.js` 文件中的 `require('./calculator.js')` 已被替换为 `__webpack_require__(1)`。

将这段代码以及 WebPack 的架构与 SystemJS 进行比较，你会发现 WebPack 将所有代码合并到这一个文件中。这意味着，查找模块依赖关系的所有工作都在命令运行时完成，并写入此文件，而不是由浏览器中的客户端完成。从性能角度来看，这有一些好处，但可能不那么明显的是，从缓存角度来看，将第三方模块以一致的版本化状态加载可能带来的好处。通过将所有代码合并到一个文件中，任何更改，即使是微不足道的更改，都可能导致整个应用程序的缓存失效。有一些方法可以解决这个问题，事实上，`angular-cli`（本书未涉及）在底层使用了 WebPack，并为第三方脚本和应用程序脚本创建了单独的包。

尽管存在差异，SystemJS 和 WebPack 提供了类似的功能。这些章节只是浅尝辄止地介绍了这些工具的可能性。它们还可以用于加载不仅仅是 JavaScript 的内容，例如样式表和图像。更多信息，请参阅在线文档 [`https://webpack.github.io/`](https://webpack.github.io/)。

## 源代码

本章的源代码可以在下载文件的 `Chapter 06` 子目录下找到。

## 总结

希望本章能为你提供用于 Web 开发工具的基本介绍，以便在后续章节中遇到它们时不会完全陌生。通过访问各自的网站并浏览其教程，可以探索更多关于这些主题的内容。

## 脚注

[`https://blogs.msdn.microsoft.com/webdev/2015/03/19/customize-external-web-tools-in-visual-studio-2015/`](https://blogs.msdn.microsoft.com/webdev/2015/03/19/customize-external-web-tools-in-visual-studio-2015/)

TypeScript 是一种相对较新的语言，设计并构建在 JavaScript “之上”。TypeScript 的语法与 JavaScript 相同，任何有效的 JavaScript 也可以被视为 TypeScript。作为一种语言，TypeScript 包含原生 JavaScript 所不具备的几个强大特性，包括强类型、通过类和接口实现的面向对象能力、泛型以及对最新 ECMAScript 特性的访问。这些新特性中的许多将使 C# 开发人员感觉 TypeScript 比原生 JavaScript 舒适得多。在其最底层，TypeScript 是一个 JavaScript 转译器。转译器是一种源到源的编译器。转译器接受一种语言并为其添加一些关键字和功能。然后，在构建时，这些额外的关键字和功能被编译回原始语言。总而言之，TypeScript 为 JavaScript 添加了特性，然后将这些特性编译回纯 JavaScript 以供部署。由于输出是标准的 JavaScript，它可以在任何平台上运行，无需任何更改或特殊要求。

用像 TypeScript 这样（稍微）高级的语言编写 JavaScript，然后在部署前将其转译为 JavaScript 的概念具有巨大的优势。将 TypeScript 代码转译为 JavaScript 的过程也提供了一个时机，编译器可以在此时通知开发人员代码中的任何错误或警告。这种通过像错误的变量名这样简单的事情来“破坏”构建的简单概念，对于刚接触 JavaScript 的开发人员来说，价值连城。

多年前，开发人员试图限制他们在应用程序中使用的 JavaScript 数量，因为它缺乏他们在其他看似更强大的平台上学会依赖的许多关键特性。JavaScript 是无类型的，不支持标准的面向对象能力，并且由于缺乏强大的工具和 IDE，难以编写和维护。随着时间的推移，由于 JavaScript 的广泛可用性和日益增长的采用率，许多这些障碍已被创新开发者和急于填补这一空白的公司所克服。如今，JavaScript 享有任何语言中最强大的工具支持之一，并且得益于像 TypeScript 这样的转译器，许多其他被认为的局限性也得到了解决。现在，用 JavaScript 构建大型复杂应用程序不仅比以往任何时候都容易得多，而且正迅速成为常态。

## 为什么选择 TypeScript？

也许真正的问题是：为什么不选择 TypeScript？使用 TypeScript 不会限制你的代码运行的设备或浏览器类型，因为最终输出的是纯 JavaScript。因此，你可以在不限制应用程序覆盖范围的情况下，获得更强大语言特性集的所有优势。你可以轻松地将你最喜欢的第三方 JavaScript 库与 TypeScript 集成。

> **注意**
> TypeScript 是 C# 开发者学习 JavaScript 的绝佳途径。如果你没有太多编写大规模 JavaScript 的经验，通过 TypeScript 入门 JavaScript 可以很好地利用你已经掌握的许多概念。

JavaScript 开发面临的挑战之一是如何在应用规模增长时组织代码。使用纯 JavaScript 为应用添加小型客户端调整很容易。然而，一旦你尝试将所有内容迁移到客户端（这在单页应用（SPA）中很常见），事情就会迅速变得棘手。TypeScript 通过添加关键字和特性来促进客户端的 **SOLID** 开发实践，从而提供帮助。类型安全、继承和模块/命名空间等功能使得大型复杂的客户端代码更易于组织、开发和维护。

TypeScript 添加的关键字和特性帮助开发者表达意图。这意味着开发者可以告诉 TypeScript 编译器某个变量是数字还是字符串。这有助于 IDE 提供 IntelliSense 并指出设计时的编译错误。例如，如果你尝试将一个字符串赋值给定义为数字的变量，编译器会报错。像 Visual Studio 这样在后台进行编译的 IDE 会立即给你反馈。

TypeScript 允许开发者利用现代浏览器尚不支持的新 ECMAScript 特性。编译器对新特性的支持速度比浏览器对这些特性的支持速度更快。同样，TypeScript 对于必须支持旧版浏览器版本的项目也非常有帮助。它允许你选择需要支持的 ECMAScript 版本，并编译出针对该版本优化的代码。

最后，TypeScript 拥有庞大的生态系统和支持网络。TypeScript 最初由微软的 Anders Hejlsberg（他也是 C# 语言的发明者）领导的团队设计和开发。TypeScript 的语言设计和转译器都是开源的。尽管最初在微软内部开发，但 TypeScript 社区在微软之外也显著壮大。微软自己的开发工具，如 Visual Studio 和 Visual Studio Code，都提供了非常强大的 TypeScript 集成。此外，许多其他工具供应商也将 TypeScript 集成深度嵌入到他们的产品中。像谷歌 Chrome 这样的浏览器在其开发者工具中提供了原生的 TypeScript 调试功能。其他 IDE，如 JetBrain 的 WebStorm，为 TypeScript 开发和调试提供了强大的支持。

## TypeScript 基础

### TypeScript 语法概述

在我们开始编写自己的 TypeScript 代码之前，让我们回顾一下 TypeScript 语法的一些基础知识。在此过程中，我们将比较它如何增强标准 JavaScript，以及它与 C# 等语言的不同之处。完整描述 TypeScript 语言超出了本入门章节的范围，但演示一些关键概念非常容易，你会发现这些概念在你自己的项目中采用该语言时非常有用。

### 数据类型

TypeScript 与标准 JavaScript 之间最明显的区别之一是对变量、方法参数和方法返回类型指定数据类型的支持。TypeScript 支持相对较少的原生数据类型，但能够定义自己的类或接口，允许你将任何变量或参数约束为你喜欢的任何类型。

TypeScript 支持的最常见的原生数据类型是：

*   `boolean`
*   `number`
*   `string`

与你可能熟悉的其他语言相比，这个原生数据类型列表可能看起来很短（还有一些其他关键字可以用作数据类型，我们稍后会讨论）。由于所有 TypeScript 都必须编译为原生 JavaScript，因此支持更细粒度的原生数据类型划分并没有太大优势。TypeScript 语言的面向对象和模块化能力允许其他人根据需要为日期、强大的集合等提供自定义类型。TypeScript 还原生支持数组、可空变量、泛型以及你在为应用程序定义正确数据类型时可能熟悉的许多其他特性。

从核心上讲，TypeScript 中的类型系统的工作方式和行为与开发者基于 C# 等强类型语言的预期非常相似。一旦声明了变量或参数，其使用和赋值都会被强制要求正确。与 C# 一样，TypeScript 也支持在声明变量的同一行进行实例化，并从其实例化中推断数据类型。

TypeScript 变量的声明方式与 JavaScript 相同（通过 `let` 或 `var`），但可以在声明后通过使用数据类型修饰变量来指定类型。使用冒号（`:`）字符将变量名与数据类型分隔开。

让我们回顾以下几行代码，它们演示了在 TypeScript 语法中声明类型化变量的一些最基本方法：

```

# TypeScript 类型系统概述

## 变量声明与类型推断

```typescript
let x: number;       // 声明变量 x 为数字类型

var y: string;       // 声明变量 y 为字符串类型

x = 12;              // 有效赋值

x = "Hello";         // 会导致编译错误

let a: number = 10;  // 指定数字类型是多余的，它会从赋值中推断出来

var b = "Hello";     // b 被推断为字符串类型
```

从前面的代码可以看出，在 TypeScript 中为变量指定“类型”的一般语法相对简单。如果没有为变量指定类型，则假定其为一种特殊类型，称为 `any`。`any` 关键字在 TypeScript 中也是有效的，适用于你不需要特定类型，并且希望变量可以被赋值为任何值的情况。以下代码演示了 TypeScript 中 `any` 关键字的用法：

```typescript
var x: any;

x = 123;            // 初始赋值为数字

x = "Hello";        // 将同一变量赋值为字符串

var y;              // 未指定具体数据类型，y 被推断为 any 类型

y = "World";
```

在前面的代码中，声明变量 `y` 时没有指定具体数据类型，这告诉 TypeScript 编译器将其数据类型推断为 `any`。由于所有原生 JavaScript 变量都是这样定义的，因此在未指定数据类型时使用 `any` 使得现有 JavaScript 代码能够在 TypeScript 文件中正常运行。

## 方法声明与参数类型

正如 TypeScript 支持在基本变量上声明类型一样，同样的语法也用于指定方法参数和返回类型的类型。请参见以下简单的方法声明示例：

```typescript
calculateArea(length: number, width: number): number {
    return length * width;
}
```

在这个方法示例中，函数接受两个参数，并且两者都被声明为 `number` 数据类型。函数的返回类型也被声明为数字。在 TypeScript 语法中，返回类型位于方法声明的末尾。

## 可选参数

与变量声明一样，方法参数可以指定默认值。指定默认值并且位于所有必需参数之后的参数，本质上被视为对方法的调用者是可选的。

TypeScript 还支持使用 `?` 符号将参数声明为可选。使用 `?` 符号指定的可选方法参数必须位于所有必需参数之后。请参见以下 `searchPeople` 方法的实现：

```typescript
function searchPeople(searchFilter: string, maxResults?: number): string[] {
    if (maxResults == undefined)
    {
        maxResults = 10;
    }
    return null;
}
```

在这个函数实现中，`maxResults` 参数通过在其名称后添加 `?` 符号被指定为可选参数。在此场景下，没有给出默认值。当以这种方式指定可选参数且调用方未传递值时，该变量会被赋值为 `undefined`。可以通过 TypeScript 中的 `undefined` 关键字来检查这种情况，如上述代码所示。

## 联合类型

在 TypeScript 中，`undefined` 数据类型是与 `null` 并列的两个特殊数据类型之一。两者在语言中都有特定用途，且处理方式不同。`null` 数据类型可能因在 C# 等语言中的使用而为人所熟知。在早期版本的 TypeScript 中，任何数据类型的变量都可以被赋值为 `null`。自 TypeScript 2.0 发布以来，一个名为 `strictNullChecks` 的可选编译器设置允许反转此行为，除非另有指定，否则任何变量都不能被赋值为 `null`。

在讨论 TypeScript 语言中的数据类型时，最后一个值得探讨的特性是使用“联合”类型的能力。让我们看看以下代码：

```typescript
var m: string | number;
m = "Go";
m = 123;
m = null;                      // 错误，不能赋值为 null
```

在同一行代码中，变量 `m` 被声明为联合数据类型，指定它可以被赋值为字符串或数字。赋值为任何其他数据类型都会产生错误。假设编译器设置为强制执行 `strictNullChecks`，那么将变量 `m` 赋值为 `null` 类型也会产生错误。

为了在适当的时候能够指定空值，我们可以使用联合数据类型的概念，并将 `null` 指定为变量可以支持的类型之一。这可以在以下代码中看到：

```typescript
var o: string | null;
o = "Huskers";
o = null;                     // 有效，o 可以被赋值为 null
```

联合数据类型可以在任何指定常规数据类型的地方使用：变量、方法参数、方法返回类型等。当访问声明为联合数据类型的变量时，你只能访问联合中每种数据类型共有的成员。

## 类型保护

TypeScript 还提供了一些有用的类型保护功能，在处理联合数据类型时尤其有用。这些包括使用 JavaScript 中的 `typeof` 和 `instanceof` 运算符。TypeScript 编译器会注意到变量在代码块中的特定用法，并使用 `typeof` 或 `instanceof` 来确保变量属于特定数据类型。然后，在此代码块内，可以安全地访问特定于类型的功能。以下示例演示了如何使用 `typeof` 运算符。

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

## 枚举

TypeScript 语言的另一个非常有用的特性是指定数据类型为枚举的能力。以下代码演示了一个简单的枚举：

```typescript
enum Status {
    Active,
    Inactive,
    Unknown
}
var _s = Status.Active;
```

虽然这段代码很简单，但 TypeScript 中的枚举要高级得多。它们支持常量枚举和计算枚举、标志以及其他强大功能。

关于在 TypeScript 中指定数据类型，最后要指出的一点是，生成的 JavaScript 不包含任何指定的类型信息。在 TypeScript 编译过程中，所有类型规则都会被强制执行和验证。当生成最终的 JavaScript 时，所有类型信息都会从代码中剥离。由于 JavaScript 没有原生数据类型的概念，因此 TypeScript 预先验证并强制执行这些规则，然后生成无类型的 JavaScript 是合理的。

## 核心语法与类

我们不会花太多时间在 TypeScript 的核心语言语法上，因为如前所述，TypeScript 的语法就是 JavaScript。这意味着诸如 `for` 循环和条件语句之类的核心语言构造与 JavaScript 完全相同。

现在我们已经了解了 TypeScript 类型系统的工作原理，让我们继续讨论 TypeScript 语言的另一个关键且强大的特性：面向对象特性，例如类、接口和继承。有经验的 JavaScript 开发人员可以通过基于原型的继承来模拟这些能力，而 ECMAScript 6 将为 JavaScript 带来类和继承。但使用 TypeScript，开发人员现在就可以利用这些特性。

> **注意**
> 类和这些相关关键字在 ECMAScript 5 中不可用。它们已被添加到 ECMAScript 6 标准中。这意味着一旦现代浏览器实现了新标准，你将不再需要 TypeScript 来编译这些关键字。TypeScript 的好处在于，你现在就可以利用这些特性，并且它们可以在当前浏览器中运行。

本节不打算深入探讨面向对象的任何核心原则和模式，而是旨在概述在 TypeScript 中使用核心面向对象构造的实现细节。

为了直接了解 TypeScript 如何提供面向对象能力，请看以下类：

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

在这段代码片段中，我们声明了一个名为 `Person` 的简单类，并添加了一些属性和一个方法。定义类的语法从使用 TypeScript 关键字 `class` 开始，然后将适当的成员添加到类体中。

TypeScript 支持常见的 `public`、`private` 和 `protected` 修饰符。`public` 修饰符是默认的。这与 C# 不同，在 C# 中，类及其成员默认被视为 `private`，开发人员必须显式地将特定成员声明为 `public`。在 `Person` 类中，没有指定任何修饰符，因此该类及其所有成员默认为 `public`。

在 TypeScript 类中声明构造函数的语法是通过使用一个名为 `constructor()` 的特殊命名函数。构造函数可以根据需要指定任意数量的参数。

`Person` 类指定了两个字段：`nameFirst` 和 `nameLast`。该类的使用者可以将这些字段赋值为任何有效的字符串值。这些值本身在 `getDisplayName()` 函数中使用，以返回格式正确的全名。请注意在 `getDisplayName()` 函数中使用 `this` 关键字来正确访问函数本身之外的类级成员。在 C# 中，如果可以推断出来，则并不总是需要 `this` 关键字。TypeScript 要求开发人员在访问任何其他类级成员时指定 `this`。

在 C# 中使用类对大多数开发人员来说也应该很熟悉，因为使用了 `new` 关键字，如下例所示：

```typescript
var _person = new Person();
_person.nameFirst = "Michael";
_person.nameLast = "Jordan";
console.debug(_person.getDisplayName());
```

这段代码简单地实例化了一个 `Person` 类的新对象，为其字段赋值，然后调用 `getDisplayName()` 函数来获取格式化后的名称。

TypeScript 类可以将数据暴露为字段（如示例中的 `nameFirst` 和 `nameLast`），开发者也可以指定自己的 `get` 和 `set` 访问器来控制对数据的访问。这相当于在 C# 中将数据暴露为属性。以下示例演示了为特定类字段提供访问器的语法。

```typescript
private _description: string;

get description() {
    return this._description;
}

set description(value: string) {
    this._description = value;
}
```

虽然这个属性示例在 `get` 或 `set` 函数中未指定任何业务逻辑，但它确实演示了存储在私有 `_description` 字段中的数据的封装性。

## 继承

现在我们已经回顾了简单 TypeScript 类的基本语法，接下来通过以下示例看看继承是如何实现的：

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

上述代码实现了一个名为 `BaseModel` 的简单基类。`BaseModel` 类的声明中指定了可选的 `abstract` 关键字，以表明我们打算让 `BaseModel` 作为其他类派生的基类，并且永远不应直接实例化。此功能与 C# 中的功能相同。`BaseModel` 提供了一个空的构造函数和几个成员。

然后，`Person` 类使用 `extends` 关键字从 `BaseClass` 继承功能。`Person` 类本身唯一的额外添加是在构造函数内部包含了对名为 `super()` 的方法的调用。在 TypeScript 中，如果基类实现了构造函数，那么所有派生类都必须使用特殊命名的 `super()` 函数显式调用其基类的构造函数。如果派生类在其自身的构造函数中没有包含对 `super()` 的调用，编译器将抛出错误。如果基类的构造函数包含参数，那么这些参数必须在派生类构造函数中对 `super()` 的调用中指定。

TypeScript 语言一个很好但有些人觉得有点令人困惑的特性是自动分配构造函数参数的能力。为了演示这个概念，让我们看看以下代码：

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

TypeScript 语言的设计者决定简化这种模式，并为开发者提供一种更优雅、更简洁的语法来实现相同目标。在 TypeScript 中，`Person` 的声明可以简化为以下形式：

```typescript
class Person {
    constructor(private firstName: string, private lastName: string) {
    }
}
```

在 `Person` 声明的较短版本中，构造函数参数前面带有 `public`、`private` 或 `protected` 修饰符。无需其他更改。如果 TypeScript 编译器检测到带有这些修饰符之一的构造函数参数，它将自动在类中生成一个类似修饰的字段，并将该字段分配给传入的参数值。从本质上讲，这使得第二个示例生成的代码看起来与第一个示例生成的代码相同，但工作量却少得多。

这是一个微妙但非常有用的特性，对于刚接触 TypeScript 的开发者来说，起初看起来有点奇怪。你会发现在大多数 TypeScript 代码库中，尤其是在像 Angular 2 这样严重依赖通过构造函数参数进行依赖注入的框架中，这个特性被大量使用。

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

TypeScript 中的接口可能看起来非常简单，并且与你可能知道的其他语言一致，但由于 TypeScript 最终会编译为纯 JavaScript，因此接口的概念（包括何时以及如何强制执行）的实现方式略有不同。

首先，TypeScript 支持一种语法，可以直接将接口指定为数据类型或方法参数。这个概念可以在以下代码中看到：

```typescript
var _o: { nameFirst: string, nameLast: string };
_o = new Person();
```

在这里，我们看到声明了一个名为 `_o` 的变量，并且为其数据类型指定了一个简单的接口。我们基本上告诉编译器，`_o` 可以被赋值为任何具有两个名为 `nameFirst` 和 `nameLast` 的字符串属性的对象。我们之前没有声明这个接口，它的定义只是与变量声明内联指定的。当我们实例化一个新的 `Person` 对象并将其赋值给变量 `_o` 时，编译器会验证该新对象是否满足声明 `_o` 时指定的接口定义。这与 C# 中的过程截然不同，在 C# 中，只有当开发者在类声明（或基类声明）中明确声明实现了接口时，才认为接口被实现。在 TypeScript 中，仅仅拥有与接口相同的成员就足够了。当你尝试将变量赋值给特定接口或将特定对象传递给期望具有接口类型参数的方法时，编译器会确保你实现了该接口。

在任何可以声明数据类型的地方，都可以使用内联声明接口的语法。我们在接受函数参数时看到了这一点：

```typescript
interface IModel {
    id: string;
}

function logData(model: { id: string }) {
}

function logData2(model: IModel) {
}
```

## 泛型

在讨论 TypeScript 时，另一个值得回顾的概念是开发者在其 TypeScript 代码中使用泛型的能力。对泛型的完整讨论超出了本章的预期范围，但以下示例将快速介绍其语法和概念。熟悉在 C# 等语言中使用泛型的开发者会发现 TypeScript 中泛型的实现非常熟悉。

以下 `BaseService` 类的示例展示了将泛型整合到自定义类中最简单的用法：

```typescript
class BaseService<T> {
    searchItems(filter: string): T[] {
        return new Array();
    }
    saveItem(item: T): T {
        return item;
    }
}
```

`BaseService` 类指定了一个名为 `T` 的泛型参数。`T` 可以在整个类中用作数据类型占位符，该占位符将在编译时根据泛型类实例化时的用法来指定。例如，以下代码演示了如何通过继承将泛型类 `BaseService` 以类型特定的方式使用。

```typescript
class Person {
    nameFirst: string;
    nameLast: string;
}
class PersonService extends BaseService<Person> {
}
```

`PersonService` 类继承自 `BaseService`，并将泛型类型指定为 `Person`。这意味着，对于在代码中使用 `PersonService` 的开发者来说，那些使用之前“泛型”类型 `T` 的方法现在将被强类型化为 `Person` 类型。通过这种方式，我们可以构建定义特定接口但核心数据类型可互换的类。

与 C# 一样，TypeScript 类可以在类或方法级别指定多个泛型参数。这些参数用逗号分隔。在某些场景下，泛型类型不能是 100% 泛型的，需要应用某种类型的约束。这在 TypeScript 中通过 `extends` 关键字的另一种用法实现，如下面的类声明所示：

```typescript
class BaseService<T extends BaseModel> {
}
```

在 `BaseService` 的实现中，泛型参数 `T` 可以被赋值为任何派生自 `BaseModel` 的类。这为构建核心服务泛型实现的开发者提供了极大的灵活性，因为他们现在可以依赖这样一个事实：他们获得的类型具有特定的能力。

与 C# 中泛型的实现一样，其语法和实现内容远不止我们在这一入门章节中所能涵盖的。重要的是要认识到，TypeScript 完全支持泛型，并且你可能熟悉的 C# 中的大多数概念和语法都已引入 TypeScript 生态系统。

## 编译器设置

与其他高级语言一样，在开发 TypeScript 应用程序时，你可能需要调整大量配置选项。TypeScript 编译器本身（一个名为 `TSC.exe` 的工具）可以接受这些设置，这些设置可以直接通过命令行传递，或者更常见的是，开发团队在其 TypeScript 项目中包含一个名为 `tsconfig.json` 的特殊格式 JSON 文件。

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
*   显式包含或排除的目录。示例没有指定任何要特别包含的文件，因此假设是包含与 `tsconfig` 文件相同目录或子目录中的所有 `*.ts` 文件。我们确实指定了要排除的特定文件夹，包括 NPM 包文件夹（`node_modules`）和一个名为 `wwwroot` 的文件夹。
*   从一个文件引用另一个文件中的组件时要使用的模块系统。在 TypeScript 中使用模块将在下一节讨论。

`tsconfig` 文件中可用的编译器选项完整列表可在微软网站上找到：[`https://www.typescriptlang.org/docs/handbook/compiler-options.html`](https://www.typescriptlang.org/docs/handbook/compiler-options.html)。

项目通常在其包含 TypeScript 代码的文件夹或项目的根目录下有一个 `tsconfig.json` 文件。也可以有多个 `tsconfig` 文件，并从根项目继承特定设置。

## 模块

构建大型 TypeScript（或 JavaScript）应用程序可能很棘手，需要考虑许多不同的因素。为了遵循行业最佳实践并利用我们描述的面向对象概念，强烈建议开发团队将代码按类型或接口拆分为单独的文件，并且当一个文件中的代码依赖于另一个文件中的类或其他结构时，必须相应地指定依赖关系，以便编译器知道包含另一个文件。

复杂的 JavaScript 项目已经开始严重依赖外部“模块”加载器来帮助简化这些依赖关系，并高效地按需包含所需代码。两个最流行的 JavaScript 模块加载器是 `SystemJS` 和 `CommonJS`。如前所述，TypeScript 编译器可以配置为轻松输出代码以针对这些系统（以及其他几个系统）。

TypeScript 提供了两个主要关键字来支持其与模块加载器的集成：`export` 和 `import`。让我们看一个简短的场景，并讨论这些关键字如何简化你对模块的使用。首先，想象一个项目，其中有一个名为 `Person` 的类，实现在名为 `Person.ts` 的文件中，如下所示：

```typescript
export class Person {
    id: string;
    nameFirst: string;
    nameLast: string;
}
```

请注意，在此 `Person` 类的实现中，我们在类定义上添加了 `export` 关键字。这个关键字告诉 TypeScript 我们希望将这个类暴露给模块系统，因为我们想从其他文件中使用它。

鉴于这个 `Person` 实现，我们可能决定围绕远程 API 创建一个包装器，以简化我们与服务器关于 `Person` 对象的交互。这可能会变成一个名为 `ApiService` 的类，实现在其自己的文件（`ApiService.ts`）中，如下所示：

```typescript
import { Person } from "./Person";
export class ApiService {
    getPeople(filter: string): Person[] {
        return new Array();
    }
}
```

# 实现一个基本的 TypeScript 应用程序

熟悉 TypeScript 语言的最佳方式是深入实践，看看添加 TypeScript 和调试生成的代码是多么容易。我们在本章中使用的示例非常简单，没有利用像 Angular 这样丰富的客户端框架，因为我们希望只关注 TypeScript。本书的其余章节将在更高级的场景中使用 TypeScript。

如果您使用 Visual Studio 2017 进行开发，那么您已经拥有了将 TypeScript 集成到应用程序中所需的一切。如果您使用的是较旧的 IDE，例如 Visual Studio 2015，则可能需要单独安装 TypeScript。在 Visual Studio 中，这是通过“工具”>“扩展”菜单完成的。许多构建过程使用包管理器（如 NPM）来安装特定版本的 TypeScript，然后使用 Gulp 或 WebPack 等工具在构建过程中执行所有编译。其中一些概念将在第 6 章中讨论。

## 设置示例项目

现在让我们创建一个空白 Web 项目来试用 TypeScript。首先启动 Visual Studio，然后选择“文件”>“新建”>“项目”。在左侧栏中，选择 Visual C# 下的“Web”，选择“ASP.NET Core Web 应用程序”，并将名称更改为 `TypeScriptSample`，如图 7-1 所示。单击“确定”。

![A416920_1_En_7_Fig1_HTML.jpg](img/A416920_1_En_7_Fig1_HTML.jpg)

图 7-1. 创建新项目

在下一个屏幕上，在“ASP.NET Core 模板”下选择“空”，然后单击“确定”，如图 7-2 所示。

![A416920_1_En_7_Fig2_HTML.jpg](img/A416920_1_En_7_Fig2_HTML.jpg)

图 7-2. 模板选择

现在您将拥有一个空的 ASP.NET Core 项目。本章不会立即深入探讨 ASP.NET Core 或空项目结构。这些细节将在本书前面的 WebAPI 和 MVC 章节中讨论。需要将项目配置为显示静态文件，以便它可以运行 TypeScript 示例。

要将项目配置为显示静态文件，我们需要在 `Startup.cs` 文件中添加一些中间件。要打开此文件，请在解决方案资源管理器中展开 src ➤ `TypeScriptSample` 区域。然后双击 `Startup.cs` 文件。默认情况下，它将如下所示。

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

请注意，此代码只是将 `"Hello World!"` 写入页面。不是很有用。为了使用静态 HTML 文件，我们需要安装 `Microsoft.AspNet.StaticFiles` NuGet 包。在解决方案资源管理器中右键单击 `TypeScriptSample` 项目，然后单击“管理 NuGet 包…”。接下来选择“浏览”，然后在搜索框中输入 `AspNet.StaticFiles`，如图 7-3 所示。

![A416920_1_En_7_Fig3_HTML.jpg](img/A416920_1_En_7_Fig3_HTML.jpg)

图 7-3. NuGet 包管理器

选择 `Microsoft.AspNet.Static` 文件并安装它们（接受所有弹出的对话框）。现在修改 `Startup.cs` 中的代码以使用默认文件和静态文件。删除 Hello World 代码，并将其替换为 `app.UseDefaultFiles` 和 `app.UseStaticFiles`，如粗体所示：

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

# 设置项目结构

现在我们将设置 `wwwroot` 文件夹中的项目结构。首先，我们通过右键单击 `wwwroot` 文件夹并单击“添加”>“新建项”来向项目添加一个静态 HTML 文件。在左侧栏中，选择 ASP.NET Core 下的“Web”，选择“HTML 页面”，并将名称更改为 `Index`，如图 7-4 所示。

![A416920_1_En_7_Fig4_HTML.jpg](img/A416920_1_En_7_Fig4_HTML.jpg)

图 7-4. 添加新的 HTML 页面

现在创建一个文件夹来存放从 TypeScript 文件输出的 JavaScript。通过右键单击 `wwwroot` 文件夹并选择“添加”>“新建文件夹”来添加该文件夹。将新文件夹命名为 `js`。我们将配置 TypeScript 编译器将所有 JavaScript 生成到此文件夹中。

## 使用 TypeScript 文件

由于 TypeScript 文件被编译为 JavaScript 文件，它们通常不会随站点一起部署。相反，编译（或更准确地说，转译）`.ts` 文件输出的 JavaScript 将随站点一起部署。在本地调试时，会生成源映射，将 `.js` 文件映射回 `.ts` 文件。这允许 Google Chrome 等现代浏览器正确调试 TypeScript。

在示例项目中，我们将所有 TypeScript 文件维护在 `wwwroot` 文件夹之外的一个名为 `src` 的文件夹中，该文件夹位于项目的根目录中。要创建此文件夹，请右键单击 TypeScriptSample 项目，然后选择“添加”>“新建文件夹”。将文件夹命名为 `src`。确保此文件夹不在 `wwwroot` 文件夹中，并且不会随站点一起部署。

`src` 文件夹是添加所有 TypeScript 文件的位置。`wwwroot\js` 文件夹是编译后的 JavaScript 文件所在的位置。那么编译器如何知道 TypeScript 文件在哪里以及将 JavaScript 编译到哪个文件夹呢？如前所述，我们将在 `tsconfig.json` 文件中指定这一点。通过右键单击 `src` 文件夹并单击“添加”>“新建项”将此文件添加到项目中。在左侧栏中，选择 ASP.NET Core 下的“Web”，选择“TypeScript JSON 配置文件”，并将名称保留为 `tsconfig.json`，如图 7-5 所示。

![A416920_1_En_7_Fig5_HTML.jpg](img/A416920_1_En_7_Fig5_HTML.jpg)

图 7-5. 添加新的 `tsconfig.json` 文件

## 配置 `tsconfig.json`

此 JSON 文件包含 TypeScript 的编译器选项。本章前面已讨论过该文件的基础知识，但还有许多选项未涉及。如需完整的选项列表，请浏览 [`http://www.typescriptlang.org/docs/handbook/tsconfig.json.html`](http://www.typescriptlang.org/docs/handbook/tsconfig.json.html)。以下是该文件的默认内容：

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

这些默认设置对于示例项目来说大多有效，但仍需额外配置几个选项。表 7-1 列出了本示例需要配置的部分选项。

表 7-1. TypeScript 编译器选项

| 选项 | 含义 |
| --- | --- |
| `compileOnSave` | 指示 IDE 在保存 TypeScript 文件时生成 JavaScript 文件。 |
| `inlineSourceMap` | 将 TypeScript 源映射包含在 JavaScript 文件中。仅用于调试。 |
| `inlineSources` | 创建一个同时包含 TypeScript 和 JavaScript 的 JavaScript 文件。仅用于调试。 |
| `outDir` | 编译后的 JavaScript 文件保存的目录。 |
| `module` | 生成 JavaScript 时预期的模块加载系统。在我们的示例中，将使用“system”来指定 SystemJS。 |

出于本示例的目的，让我们用本示例中配置的设置替换默认的 `tsconfig.json` 文件：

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

请注意，它并未列出所有 TypeScript 文件，也未提供 TypeScript 文件的目录。默认情况下，包含 `tsconfig.json` 文件的目录被视为 TypeScript 文件的根目录。由于我们将 `tsconfig.json` 文件添加到了 `src` 目录中，因此该目录被视为根目录。

最后，出于本示例的目的，我们指定 TypeScript 编译器应使用 SystemJS 模块加载器。当我们向 `Index.html` 文件添加引导代码时，我们将看到如何将其用于简单的应用程序。

## NPM 包

为了演示任何现代 Web 开发项目中的常见步骤，我们将使用 Node 包管理器 (NPM) 向项目中安装一些内容。这个概念将在后续章节中大量使用，以引入我们的客户端框架。在本示例中，我们将使用 NPM 安装当前的 TypeScript 编译器以及一些用于 iQuery 的 TypeScript“类型定义”，我们将在示例中使用它们。当我们利用“类型定义”并开始使用 jQuery 时，将讨论其背后的概念。

Visual Studio 2017 原生支持 NPM，我们可以通过右键单击项目并选择“添加”➤“新建项”来开始在项目中使用 NPM。在左侧栏中，选择“ASP.NET Core”下的“Web”，选择“NPM 配置文件”，并将名称保留为 `package.json`，如图 7-6 所示。

![A416920_1_En_7_Fig6_HTML.jpg](img/A416920_1_En_7_Fig6_HTML.jpg)

图 7-6. 添加新的 NPM 配置文件

将 `package.json` 添加到项目根目录后，您可以使用 Visual Studio 的编辑器修改默认文件内容，通过添加以粗体突出显示的行来包含两个 `devDependencies`：

```json
{
  "version": "1.0.0",
  "name": "asp.net",
  "private": true,
  "dependencies": {},
  "devDependencies": {
    "typescript": "2.1.4",
    "@types/jquery": "1.10.31"
  }
}
```

如前所述，NPM 的全部功能将在本书的其他章节中描述和演示，但目前，我们只是利用它来确保将 TypeScript 和 jQuery 的类型定义添加到我们的项目中。

一旦我们修改文件并保存这些代码行后，Visual Studio 会自动检测到更改并在后台执行 NPM，以确保指定的包已安装到项目中。如果你不熟悉 NPM，你会在项目根目录下的 `node_modules` 文件夹中找到所有已安装的包。该文件夹在 Visual Studio 解决方案资源管理器中默认隐藏，因此要查看它，你需要通过 Windows 资源管理器导航到项目文件夹。不过，Visual Studio 为解决方案资源管理器提供了一个不错的扩展，让开发者能直观地看到当前已安装的包。这可以在“依赖项”节点下看到，如图 7-7 所示。

![A416920_1_En_7_Fig7_HTML.jpg](img/A416920_1_En_7_Fig7_HTML.jpg)

图 7-7.
解决方案资源管理器中的依赖项节点

请注意，解决方案资源管理器中的“依赖项”节点用于显示通过 NPM 和 NuGet 安装的依赖项。

## 添加 TypeScript

至此，我们已经建立了一个空项目，并预先配置了一些基础结构，为 TypeScript 演示做好了准备。接下来，这些示例将保持简单，旨在演示 TypeScript 的语法，而无需过多解释所要解决的问题。它们不会连接任何 API，也不会将数据保存到数据源。本书后续章节将在评估更强大的客户端框架时，演示 TypeScript 语言在更高级场景中的用法。

以下示例的前提是提供一个产品及其价格的列表。价格由登录的客户类型决定。客户类型包括匿名、青铜、白银和黄金。这个简单的结构将用于解释 TypeScript 的优势。

要开始体验 TypeScript，请在 `TypeScriptSample` 项目中右键单击 `src` 文件夹，然后点击“添加” ➤ “新建项”。在左侧窗格中，依次选择“Web”下的“Web”，然后选择“TypeScript 文件”，并将其命名为 `ICustomer.ts`，如图 7-8 所示。

![A416920_1_En_7_Fig8_HTML.jpg](img/A416920_1_En_7_Fig8_HTML.jpg)

图 7-8.
添加 TypeScript 文件

在新文件中，我们将使用以下代码创建第一个 TypeScript 接口：

```typescript
export interface ICustomer {
    name: string;
    numberOfYearsCustomer: number;
    discountPercent(): number;
}
```

请注意在 `ICustomer` 实现中使用了 `export` 关键字。这表明我们将在其他文件中使用此接口，并且模块加载器应相应地准备它。

`ICustomer` 接口声明了两个变量和一个方法：一个 `string` 变量、一个 `number` 变量，以及一个返回数字的方法。如前所述，在讨论数据类型时，只需在 `name` 变量后添加“: `string`”，即可告知编译器它是一个字符串。现在，如果我们尝试为 `name` 变量分配一个数字，就会收到编译错误。下一节将给出一个示例。

编译后，这个文件的 JavaScript 代码是什么样的？请记住，TypeScript 定义了开发者的意图。JavaScript 并不提供接口的概念。因此，保存此文件后，你会在 `TypeScriptSample\wwwroot\js` 文件夹中看到一个 `ICustomer.js` 文件。如果你打开这个文件，会发现它是空的。TypeScript 将使用 `ICustomer` 接口来编译其他 TypeScript 部分，但不会生成发送到客户端的 JavaScript 代码。

## 类与继承

现在 `ICustomer` 接口已经完成，需要有一个或多个类来实现它。在我们的示例中，我们将创建一个 `BaseCustomer` 类，然后创建四个具体的 `ICustomer` 接口实现，这些实现将继承 `BaseCustomer` 的基础功能。

为此，请在 `TypeScriptSample` 项目中右键单击 `src` 文件夹，然后点击“添加” ➤ “新建项”。在左侧窗格中，依次选择“ASP.NET Core”下的“Web”，然后选择“TypeScript 文件”，并将其命名为 `CustomerBase.ts`。

将以下抽象类添加到 `CustomerBase.ts` 文件中。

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

该类实现了 `ICustomer` 接口。它还使用了 `abstract` 关键字来表明它不能被直接实例化。再次强调，这仅仅是在定义编码者的意图。编译器输出的 JavaScript 在运行时将不会是抽象的。它仅用于编译目的。

`CustomerBase` 类的另一个关键部分是使用了 `import` 关键字，表明它需要使用在另一个文件中定义的 `ICustomer` 接口。

保存此文件后，就可以查看生成的 JavaScript 代码了（终于！）。打开 `TypeScriptSample\wwwroot\js\CustomerBase.js` 文件。它应该看起来像这样：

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

如果你不熟悉 JavaScript，这段代码可能看起来有些陌生。它使用了构造函数、原型、模块和揭示模块等 JavaScript 模式。这段代码是可读且可理解的，但对于大多数开发者来说，TypeScript 代码更易于读写。TypeScript 隐藏了编写良好、可维护的 JavaScript 所涉及的一些复杂性。

**注意**
不要直接修改这段 JavaScript 代码。与所有代码生成/编译工具一样，一旦 TypeScript 文件再次保存，它将覆盖此文件。对 JavaScript 文件所做的任何更改都将丢失。

仔细查看这段代码，你会发现它不包含任何类型注解，也没有对 `ICustomer` 接口的引用。实际上，它也没有验证或强制执行这些类型。这证明了 TypeScript 的许多特性仅对编译过程重要。

现在有了一个客户基类，我们将继续构建四个具体的客户实现。在 `TypeScriptSample` 项目中，右键单击 `src` 文件夹，然后点击“添加” ➤ “新建项”。在左侧导航栏中，选择“ASP.NET Core”下的“Web”，选择“TypeScript 文件”，并将其命名为 `CustomerAnonymous.ts`，如图 7-9 所示。

![A416920_1_En_7_Fig9_HTML.jpg](img/A416920_1_En_7_Fig9_HTML.jpg)

图 7-9.
添加新的 CustomerAnonymous.ts 文件

将以下抽象类添加到 `CustomerAnonymous.ts` 中。

```typescript
import { CustomerBase } from "./CustomerBase";

export class CustomerAnonymous extends CustomerBase {
    name = "Valued Customer";
}
```

这个类简单地继承了客户基类并更改了 `name` 值。如果示例是从 API 调用中检索客户，它可能会实例化这个类的一个对象，并根据检索到的客户设置名称。现在有了一个客户接口、一个客户基类和一个匿名客户类。示例项目还需要包含 `CustomerBronze.ts`、`CustomerSilver.ts` 和 `CustomerGold.ts` 文件。按照之前创建 `CustomerAnonymous.ts` 文件的方式，在 `src` 目录中创建这些文件。每个文件的内容如下所示：

`CustomerBronze.ts`

```typescript
import { CustomerBase } from "./CustomerBase";

export class CustomerBronze extends CustomerBase {
    name = "Bronze Customer";
}
```

# 客户类的实现与多态性

`numberOfYearsCustomer = 5;`

}

```

`CustomerSilver.ts`

```

import { CustomerBase } from "./CustomerBase";

export class CustomerSilver extends CustomerBase {

name = "Silver Customer";

numberOfYearsCustomer = 10;

}

```

`CustomerGold.ts`

```

import { CustomerBase } from "./CustomerBase";

export class CustomerGold extends CustomerBase {

name = "Gold Customer";

numberOfYearsCustomer = 15;

discountPercent() {

return .20;

}

}

```

青铜和白银客户只是简单地继承了基类并重置了一些基类属性。这没什么特别的。黄金客户重置了属性，但它还重写了 `discountPercent` 方法。基类根据客户成为客户的年数来计算折扣百分比。该函数如下所示：

```

discountPercent() {

return .01 * this.numberOfYearsCustomer;

}

```

无论黄金客户成为客户多久，他们都将获得 20% 的折扣。这在面向对象编码模式中非常常见，并体现了多态性的概念。黄金客户类的行为与其他所有客户都不同。

请注意，每个具体的客户类型（匿名、青铜、白银和黄金）都导入了基类（`CustomerBase`）并继承了其核心功能。它们也都通过这个基类实现了 `ICustomer` 接口，尽管它们没有显式地指定。

示例项目现在应该看起来像图 7-10 所示。

![A416920_1_En_7_Fig10_HTML.jpg](img/A416920_1_En_7_Fig10_HTML.jpg)

图 7-10. 当前解决方案

## 添加产品列表

连接 TypeScript 示例的下一步是添加几个与管理产品列表相关的类，然后通过一个视图模型类将所有内容连接起来。一旦所有 TypeScript 就位，我们将向 `Index.html` 文件添加代码来引导所有内容，然后通过调试过程让一切运行起来。

让我们首先添加一个 TypeScript 文件，它将代表我们的“视图模型”或用于管理用户界面的核心代码。为此，在 `TypeScriptSample` 项目中右键单击 `src` 文件夹，然后点击“添加” ➤ “新建项”。在左侧导航栏中，选择“ASP.NET Core”下的“Web”，选择“TypeScript 文件”，并将其命名为 `IndexVM.ts`，如图 7-11 所示。

![A416920_1_En_7_Fig11_HTML.jpg](img/A416920_1_En_7_Fig11_HTML.jpg)

图 7-11. 添加新的 `IndexVM.ts` 文件

现在，在 `src` 文件夹内创建 `indexVM` 类。在此文件中，我们需要实例化它的一个全局变量，以便我们可以从页面访问它：

```

export class IndexVm {

}

export let indexVmInstance = new IndexVm();

```

`IndexVM.ts` 文件需要运行一些逻辑，以便在页面加载时实例化客户类。它还需要访问页面上的某些 HTML 元素并设置它们的值。还有什么比使用 jQuery 更好的方法呢？jQuery 虽然有些失宠，但它仍然是进行一些简单页面操作的好方法。jQuery 是一个被广泛采用的第三方 JavaScript 库，与 TypeScript 语言没有直接关系。然而，与所有 JavaScript 文件一样，它可以通过 `script` 标签添加到页面中。这将使其对所有后续的 JavaScript 代码可用。那么，我们如何在使用 TypeScript 时使用它（或任何第三方 JavaScript 框架）而不产生编译错误呢？有几种方法可以实现这一点，如果你一直留意的话，我们已经为在我们的项目中使用 jQuery 打下了一些基础。

首先，要使用像 jQuery 这样的第三方库，我们可以简单地从本地或远程（例如 CDN）源加载该库，然后直接从我们的 TypeScript 中使用它。对于 jQuery，我们知道 `$` 符号是所有功能的根。为了允许我们使用 jQuery 的 `$` 而不引起 TypeScript 编译错误，我们需要包含所谓的环境声明。如果我们将以下代码行添加到文件顶部（或项目中始终加载的其他位置）：

```

declare var $: any;

```

使用 TypeScript 的 `declare` 关键字，我们实际上是在告诉 TypeScript 编译器，我们想要使用 `$` 符号，并且它的类型应为 `any`。这允许我们使用 `$`，并强制 TypeScript 编译器在访问此符号上的属性或函数时跳过任何类型检查。使用这种模式，我们在使用 `$` 时不会获得任何 IDE 智能提示或编译时验证。如果我们不小心拼写错误或以其他方式错误地使用它，我们只有在代码执行并且浏览器记录错误时才会知道。

使用 `declare` 关键字，我们可以全局声明任何关键字为可用且安全供我们使用。当我们知道第三方 JavaScript 库的全局类名称时，这是一种快速简便的使用方法。

如果我们想使用像 jQuery 这样的库，并享受 TypeScript 提供的类型安全和智能提示，该怎么办？为此，我们需要找到 TypeScript 的“类型定义”文件，或者自己编写。在环境声明行中，我们指定 `$` 应被视为类型 `any`。如果我们有一个 TypeScript 接口（或一组接口）定义了 `$`（如 jQuery 自己的 JavaScript 文件中实现的那样）的所有数据类型和方法签名，我们就可以使用它，并且 TypeScript 编译器将确保我们正确使用 `$`，并且所有调用都传递给实际的 jQuery 实现。这将是最佳方案。在 TypeScript 世界中，这种解决方案是通过“类型定义”文件或库来实现的。为了演示这个概念，让我们看看我们已经为 jQuery 设置了什么。

首先，当我们配置 NPM 将包加载到项目中时，我们在 `package.json` 中指定的两个包之一是：

```

"@types/jquery": "1.10.31"

```

此包包含一个社区构建的 TypeScript 接口库，以匹配 jQuery 库的签名。此包中加载的文件会自动下载到项目中的 `node_modules/@types/jquery` 文件夹中。TypeScript（以及大多数 IDE）会自动引用 `node_modules/@types` 文件夹下的类型定义。使用 `tsconfig.json` 文件，您可以调整此设置以显式包含或排除类型定义。在我们的示例中，我们不更改任何设置，并接受包含所有内容的默认行为。

TypeScript“类型定义”文件的标准命名约定是使用 `*.d.ts` 扩展名。这有助于区分那些仅包含第三方 JavaScript 库类型接口的文件和包含实际应用程序代码的文件。如果您使用 Windows 资源管理器浏览到 `node_modules/@types/jquery` 文件夹，您会发现所有 jQuery 接口都包含在一个名为 `jquery.d.ts` 的单个文件中。

## 现在我们已经确保 `package.json` 包含了 jQuery 类型

我们可以看看拥有这些文件的好处。如果您打开 `IndexVM.ts` 文件并在文件末尾附近输入一个 `$`，您将看到一个非常强大的智能提示实现，它指示了 jQuery 包含哪些功能。这可以在图 7-12 中看到。

![A416920_1_En_7_Fig12_HTML.jpg](img/A416920_1_En_7_Fig12_HTML.jpg)

图 7-12. 带有 jQuery 类型定义的智能提示

如果您想了解第三方 JavaScript 库的 TypeScript 类型定义文件的数量，您可以在网站 [`http://definitelytyped.org/`](http://definitelytyped.org/) 上查看。社区已经启动了一个公共 GitHub 仓库，目前为超过 1,700 个 JavaScript 库提供了类型定义。这使得将它们包含在您的 TypeScript 项目中并享受它们提供的所有类型安全和信息变得非常容易。

## 现在是时候开始构建一个简单的 UI 来执行 TypeScript 了

打开位于 TypeScriptSample 项目的 `wwwroot` 文件夹中的 `Index.html` 页面。此文件的默认内容包含一些基本的 HTML，如下所示：

首先，我们需要引用 jQuery，因为示例应用程序将使用它。我们将使用内容分发网络（CDN）来引用它。CDN 取代了在示例项目中下载和提供 jQuery 文件的过程。出于性能原因，最佳做法是在 `body` 标签底部引用脚本。将 jQuery CDN 的引用添加到 `body` 标签，如下面加粗的代码片段所示。

通常，您还会将您自己项目中的每个单独的 JavaScript 文件引用到 HTML 的同一区域。在我们的示例中，我们将重点介绍 SystemJS 模块加载器以及如何使用它来简化加载复杂的 TypeScript 项目。为此，我们需要包含对 `system.js` 库本身的引用，我们将再次使用 CDN。这可以通过添加加粗显示的 `script` 标签来实现：

注意

这些 `script` 标签的顺序很重要。JavaScript 是一种解释型语言，将按顺序加载。当一个 `.js` 文件引用一个类、变量或函数时，它必须已经由之前的 `.js` 文件定义。

### 接下来，我们需要添加几行代码来配置 SystemJS

并告诉它打开我们应用程序的“入口点”。我们示例的入口点将是 IndexVM 文件。SystemJS 的设置在此代码片段中指定：

```
System.config({
    defaultJSExtensions: true
});
System.import('./js/indexvm.js');
```

`System` 类是 SystemJS 的根，在第一行，我们配置模块加载器以查找扩展名为 `*.js` 的模块。请记住，我们的 TypeScript 在编译时被编译并保存到 `wwwroot/js` 文件夹。TypeScript 转译器生成的每个文件将与源 TypeScript 文件同名，但扩展名为 JS。这一行确保我们的模块被相应地找到（因为我们的 TypeScript 文件中的 `import` 语句没有指定扩展名）。

下一行代码调用 `System.import` 并指定将作为应用程序入口点的文件：`indexvm.js`。如前所述，我们编写的每个 TypeScript 文件最终都会通过 `import` 语句（通常在文件顶部）声明自己的依赖项。SystemJS 可以使用这些依赖声明按需加载任何所需的文件。因此，我们不需要为任何单独的 TypeScript/JavaScript 文件（包括 IndexVM）添加 `script` 标签，而是告诉 SystemJS 从我们的入口点开始，并让其他所有内容按需加载。在更健壮的系统和构建过程（例如使用 WebPack 的过程）中，我们将有不同的模块和打包考虑，但对于此示例，我们只需启动 `indexvm.js`，其他所有内容都会相应地加载。随着添加更多文件以及复杂性的增加，我们可能永远不需要修改引导/加载应用程序的初始脚本。

现在我们的 `script` 标签已正确设置，并且 SystemJS 配置已添加，我们可以向 `index.html` 文件添加更多标签。向页面添加一些 HTML 元素，这些元素将保存客户名称（如下面加粗的代码片段所示）、一些用于更改客户类型的按钮，以及一个我们将用于显示产品列表的占位符。这些元素在此处以粗体显示：

```
以青铜身份登录
以白银身份登录
以黄金身份登录
产品列表
欢迎
System.config({
    defaultJSExtensions: true
});
System.import('./js/indexvm.js');
```

随着基础 `Index.html` 实现的添加，我们现在可以开始向我们的 `src/IndexVM.ts` 文件添加代码，并开始看到示例项目迄今为止的结果。

### 向我们的 IndexVM 文件添加代码的第一步是包含必要的 `import` 语句

这些语句将允许我们使用已在其他文件中实现的类和接口。您可以通过将以下代码添加到 `IndexVM.ts` 文件的顶部来实现：

```
import { CustomerBase } from "./CustomerBase";
import { ICustomer } from "./ICustomer";
import { CustomerBronze } from "./CustomerBronze";
import { CustomerGold } from "./CustomerGold"
import { CustomerSilver } from "./CustomerSilver";
import { CustomerAnonymous } from "./CustomerAnonymous";
```

将这些导入语句放在文件顶部，可以告知 TypeScript 编译器在本文件中可能使用的任何指定类或接口的实现细节位于何处。同时，它们也告知 SystemJS 本文件中的代码依赖于其他文件中导出的功能，以便 SystemJS 知道需要加载这些文件。

接下来，我们继续向 `IndexVM` 中添加一些代码，用于存储当前用户的私有实例，以及一个使用 jQuery 在屏幕上显示当前用户信息的方法。

```
export class IndexVm {
    private currentCustomer: ICustomer = new CustomerAnonymous();
    setWelcomeMsg() {
        var msg = `Welcome ${this.currentCustomer.name}`;
        $("#customerName")[0].innerText = msg;
    }
}
```

请注意，`currentCustomer` 变量的类型是 `ICustomer`。这使得应用程序可以将此变量设置为任何实现了此接口的客户类型。稍后的示例将利用这一点在匿名、青铜、白银和黄金客户之间进行切换。

### 最后一步是在页面加载时调用 `setWelcomeMsg` 方法

如加粗代码所示。这段代码应放在当前 `IndexVM` 文件的末尾（但不在 `IndexVM` 类内部）。

```
export let indexVmInstance = new IndexVm();
$(document).ready(() => {
    indexVmInstance.setWelcomeMsg();
});
```

## 现在，我们可以运行应用程序，查看代码的基本运行版本。按 `F5` 运行应用程序。它应该看起来像图 7-13。

![A416920_1_En_7_Fig13_HTML.jpg](img/A416920_1_En_7_Fig13_HTML.jpg)

图 7-13. 应用程序的初始测试

相当令人兴奋！应用程序显示了匿名客户的名称。这是 `IndexVm` 类中 `currentCustomer` 变量的默认值。

## 调试 TypeScript

可以使用现代浏览器提供的任何开发者工具来调试 TypeScript。请记住，本章前面我们设置了 `tsconfig.json` 文件，使其包含 `.js` 文件的源映射。TypeScript 调试之所以成为可能，正是因为有这些源映射。本节将使用 Chrome 浏览器演示调试过程。您可以使用任何您偏好的浏览器，只要其开发者工具支持 TypeScript 调试。

首先，在 Visual Studio 中按 `F5` 运行应用程序。应用程序在浏览器中打开后，按 `F12` 启动开发者工具。接着，点击开发者工具顶部菜单中的“Sources”（源代码）选项卡。请注意，`js` 和 `src` 文件夹都存在，如图 7-14 所示。

![A416920_1_En_7_Fig14_HTML.jpg](img/A416920_1_En_7_Fig14_HTML.jpg)

图 7-14. TypeScript 源代码

点击 `src` 文件夹下的 `IndexVM.ts` 文件将其打开。这个文件看起来与解决方案中的 TypeScript 文件完全一样。在 `setWelcomeMsg` 函数中第 8 行的 `msg` 变量声明处添加一个断点，如图 7-15 所示。

![A416920_1_En_7_Fig15_HTML.jpg](img/A416920_1_En_7_Fig15_HTML.jpg)

图 7-15. 设置断点

刷新页面，您会看到 TypeScript 中的断点被命中。如果将鼠标悬停在返回的 `currentCustomer` 变量上，您将看到该变量中的值，如图 7-16 所示。

![A416920_1_En_7_Fig16_HTML.jpg](img/A416920_1_En_7_Fig16_HTML.jpg)

图 7-16. 断点命中

显示匿名客户的名称是一个良好的开端。现在，示例将添加在不同客户之间切换的功能，并显示一个包含每种客户对应价格的产品列表。

我们将继续添加在客户之间切换的能力。该示例旨在展示 TypeScript 的工作原理，而非提供一个复杂的登录和安全系统。因此，它只会简单地在页面上添加一个按钮，用于模拟每种客户类型的登录。在我们上次对 `index.html` 文件进行修改时，已经添加了必要按钮的 HTML。现在，我们将继续将这些按钮连接起来，并允许用户在 `IndexVM` 类中更改客户类型。

在 TypeScriptSample 项目下的 `src` 文件夹中打开 `IndexVm.ts` 文件。为每种客户类型添加一个方法，该方法反映该客户的登录逻辑，如下面的代码片段所示。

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

为了让用户能够点击 HTML 中定义的按钮，我们将使用 jQuery 来响应用户交互。在本书的后续部分，我们将演示 Angular 和 React 等各种 UI 框架如何简化此类交互，但目前 jQuery 足以满足我们的需求。处理按钮点击事件的代码如下：

```typescript
export let indexVmInstance = new IndexVm();

$(document).ready(() => {
    indexVmInstance.setWelcomeMsg();
});

$('#loginBronze').click(function () {
    indexVmInstance.loginBronze();
});

$('#loginSilver').click(function () {
    indexVmInstance.loginSilver();
});

$('#loginGold').click(function () {
    indexVmInstance.loginGold();
});
```

在 Visual Studio 中按 `F5` 运行应用程序。点击每种客户类型的登录按钮。请注意，欢迎信息会随客户类型而变化。`setWelcomeMsg` 方法根据 `currentCustomer` 的设置提供不同的结果。这是可能的，因为每种客户类型都通过 `CustomerBase` 类实现了 `ICustomer` 接口。图 7-17 显示了点击“以白银客户身份登录”按钮后的结果。

![A416920_1_En_7_Fig17_HTML.jpg](img/A416920_1_En_7_Fig17_HTML.jpg)

图 7-17. 已登录的白银客户类型

如果我们尝试将 `IndexVM.ts` 文件中的 `currentCustomer` 变量设置为一个字符串，会发生什么？这会产生一个编译错误，因为 `currentCustomer` 变量的类型是 `ICustomer`。在纯 JavaScript 中，您只有运行应用程序并点击按钮后才会知道这个错误。在编译时而不是运行时捕获这类错误要好得多。

这是 TypeScript 类型安全的一个例子。通过告知 TypeScript 编译器 `currentCustomer` 变量的类型是 `ICustomer`，我们可以在运行时之前检测到错误。当应用程序规模增长，并且有数百行代码在多个 TypeScript 文件之间共享时，这一点变得非常方便。

## 通过添加产品列表完成应用程序

到目前为止，示例应用程序已经演示了 TypeScript 的许多关键特性。让我们利用更多特性来显示一些产品及其价格，从而完成这个示例。为此，我们需要在项目的 `src` 文件夹下再添加两个 TypeScript 文件。这两个文件将分别命名为 `IProduct.ts` 和 `Product.ts`，每个文件的代码如下：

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

这个产品类实现了 `IProduct` 接口。`Product` 实例的初始状态在类构造函数中配置。它有一个私有变量 `basePrice`，只能由构造函数设置。`currentPrice` 方法使用客户变量中的折扣和私有变量 `basePrice` 来计算并返回价格。

产品接口和类现已完成。接下来，我们需要修改 `Index.html` 和 `IndexVM.ts` 文件以加载一些产品。为此，我们将再次使用 jQuery 来修改一个 HTML 元素，该元素已添加到 `Index.html` 文件中。特定客户的产品列表将以粗体显示在 `<table>` 元素中。

```

# TypeScript 示例

## 以青铜会员身份登录

## 以白银会员身份登录

## 以黄金会员身份登录

### 产品列表

### 欢迎

```
System.config({
    defaultJSExtensions: true
});
System.import('./js/indexvm.js');
```

要构建并显示表格，请打开位于 `TypeScriptSample` 项目 `src` 文件夹中的 `IndexVM.ts` 文件。此代码将创建一个产品列表并将其加载到页面上。在 `IndexVm` 类内部，将相应的 `import` 语句添加到文件顶部。接下来，创建一个私有数组变量来保存产品列表。同时，创建一个私有方法来加载产品，以及一个公共方法来显示该列表。最后，在页面加载时以及新客户类型登录时调用显示列表的方法。这些新增内容如下面的粗体代码片段所示。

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
        let htmlToDisplay: string = "产品名称价格";
        this.productList.forEach(product => {
            htmlToDisplay += `${product.name}${product.currentPrice(this.currentCustomer)}`;
        });
        $("#productsTable")[0].innerHTML = htmlToDisplay;
    }

    private loadProducts() {
        this.productList.length = 0;
        this.productList.push(new Product("产品 1", 100.00));
        this.productList.push(new Product("产品 2", 200.00));
        this.productList.push(new Product("产品 3", 300.00));
        this.productList.push(new Product("产品 4", 400.00));
        this.productList.push(new Product("产品 5", 500.00));
        this.productList.push(new Product("产品 6", 600.00));
        this.productList.push(new Product("产品 7", 700.00));
        this.productList.push(new Product("产品 8", 800.00));
        this.productList.push(new Product("产品 9", 900.00));
        this.productList.push(new Product("产品 10", 1000.00));
    }

    setWelcomeMsg() {
        var msg = `欢迎 ${this.currentCustomer.name}`;
        $("#customerName")[0].innerText = msg;
    }
}
```

# 总结

本章介绍了 TypeScript 的基本语法和设置。虽然 TypeScript 是众多 JavaScript 转译器之一，但它在极短的时间内迅速流行起来。TypeScript 为核心 JavaScript 语言增加了许多强大的功能，并允许开发人员利用这些功能，同时仍能将原始 JavaScript 部署到没有现代浏览器的环境中。关键是要记住 TypeScript 为 JavaScript“增加了功能”。TypeScript 语法构建在 JavaScript 语法之上，所有代码最终都会转译成原始 JavaScript，并针对你想要的任何 JavaScript 版本。这也使得在使用 TypeScript 的同时，可以轻松集成第三方 JavaScript 库。

TypeScript 语言提供的功能远不止这个简短的入门章节所讨论的内容。微软的在线文档和教程是学习更多知识、拓宽 TypeScript 语言知识的绝佳资源。可以在这里找到：[`https://www.typescriptlang.org/docs/`](https://www.typescriptlang.org/docs/)。TypeScript 正在不断发展，在撰写本文时，版本为 2.1.4。TypeScript 的生态系统非常活跃，新的产品和库不断发布，使开发人员能够更好地利用这种语言。

本书的其余章节将利用 TypeScript 来演示几个客户端 UI 框架。在这些章节中，你将通过“实际应用”来进一步了解 TypeScript，这些应用实现的用户界面比这里使用的要先进得多。

## 8. Angular 2

有许多不同的资源，包括 Angular 2 团队的详尽文档，可以用来指导你创建 Angular 2 应用程序。本章的目的不是成为 Angular 2 的全面指南，而是侧重于 ASP.NET Core 以及 Angular 2 与后续章节中介绍的其他单页应用程序框架之间的常见可比差异。

为此，本章将带你逐步创建之前使用过的 SpyStore 应用程序，并采用 **Angular 2** 进行开发。本章将在创建 SpyStore 应用程序的整个过程中，重点介绍 Angular 2 的核心组件。同时，也会尝试指出 Angular 2 中可能未涉及的其他特性，旨在引导读者关注未来可能的研究方向。在本章中，Angular 2 可能会简称为 Angular，如果特指 Angular 1，则会明确说明。此外，Angular 2 是一个开源产品，可能会发生变化。所有信息均基于发布时的产品状态。

### 创建新的 Visual Studio Core 项目

创建 Angular 2 应用程序有多种方法。鉴于本书侧重于 ASP.NET Core 和 Visual Studio，本章将专门介绍如何使用 Visual Studio 创建新的 Angular 2 应用程序。首先，打开 Visual Studio 并创建一个新项目。在“新建项目”对话框（如图 8-1 所示）中，选择“ASP.NET Core Web 应用程序 (.NET Core)”，将名称更改为 `SpyStore.Angular2`，然后单击“确定”。

![A416920_1_En_8_Fig1_HTML.jpg](img/A416920_1_En_8_Fig1_HTML.jpg)

图 8-1. 用于创建新项目的对话框

确认选择后，将出现“新建 ASP.NET Core Web 应用程序”对话框，如图 8-2 所示。在此对话框中，选择“空”项目（应为默认选项），然后单击“确定”。这将创建一个新项目，并自动启动包还原过程。至此，你拥有一个普通的 ASP.NET Core 应用程序，可以启动它，但尚未向项目添加任何特定于 Angular 2 的内容。

![A416920_1_En_8_Fig2_HTML.jpg](img/A416920_1_En_8_Fig2_HTML.jpg)

图 8-2. 用于创建新项目的对话框的第二页

> **注意**
> 有多种方法可以快速上手 Angular 2。随着 Angular 2 的发布，团队创建了一个新的 Angular 2 命令行界面 (CLI) 工具。此工具可用于创建初始项目以及 Angular 2 使用的许多常见组件、指令和服务。有关 Angular 2 CLI 的更多信息，请参阅在线文档 [`https://cli.angular.io/`](https://cli.angular.io/)。

### 项目文件

项目初始创建时，包含两个项目文件和一个 `web.config`。鉴于 Angular 2 是一个单页应用程序框架，并使用其自身的内部路由，因此需要对这两个基础文件进行一些调整才能开始使用。这些调整主要围绕将 ASP.NET Core 中间件设置为静态文件服务器。与 ASP.NET Core 中的所有中间件组件一样，首先需要将关联的包添加为 NuGet 引用；在本例中，添加 `Microsoft.AspNetCore.StaticFiles` 包。图 8-3 显示了将用于静态文件的 NuGet 包添加到项目中的过程，该包允许为应用程序提供静态 HTML 文件服务。

![A416920_1_En_8_Fig3_HTML.jpg](img/A416920_1_En_8_Fig3_HTML.jpg)

图 8-3. 添加 StaticFiles NuGet 包

添加 NuGet 包后，依赖项将被添加到项目中，供下一步使用。

### 设置 Startup 类

现在 `StaticFiles` 依赖项已添加到项目中，应用程序可以使用它了。但在使用之前，必须将其添加到 ASP.NET Core 管道中，该管道在 `Startup.cs` 文件中设置。在 `Startup.cs` 文件中，找到 `configure` 方法。在 `configure` 方法中，你将找到以下代码。

```csharp
app.Run(async (context) =>
{
    await context.Response.WriteAsync("Hello World!");
});
```

将此代码替换为用于提供静态文件服务的中间件代码。

```csharp
app.UseStaticFiles();
```

在同一文件中，应该还有一些代码（当前可能已被注释掉）用于使用默认文件。这允许在请求目录时提供默认的 `index.html` 文件。取消注释该代码，或者将以下行添加到 `Startup` 类中。

```csharp
app.UseDefaultFiles();
```

仅添加此中间件即可提供诸如依赖的 JavaScript、应用程序 JavaScript 和 HTML 视图之类的文件。不幸的是，这并不能解决路由问题。鉴于 Angular 2 使用基于 HTML5 的 URL 路由，而不是先前版本中的哈希 (`#`) 路由，因此需要将服务器设置为忽略 URL 中的这些路由参数，提供根 `index.html` 文件，允许 Angular 解析路由，并将用户引导到相应的页面。解决此问题的一个简单方法是创建一个自定义中间件函数，该函数检查缺少文件扩展名的缺失文件，并将它们全部路由到根页面。以下代码显示了实现此功能的自定义中间件函数。该函数对于用 ASP.NET 编写的任何类型的单页应用程序都很有用。

```csharp
// 在文件顶部包含 using System.IO;

// 将所有未知请求路由到应用程序根目录
app.Use(async (context, next) =>
{
    await next();
    // 如果没有可用文件且请求不包含扩展名，则将请求重写为使用应用程序根目录
    if (context.Response.StatusCode == 404 && !Path.HasExtension(context.Request.Path.Value))
    {
        context.Request.Path = "/index.html";
    }
});
```

## NPM 安装

现在网站已定制为支持 Angular 2 并能提供静态文件服务，我们可以开始添加必要的 Angular 2 依赖项了。下一节将使用 NPM 来完成此操作。

对于此项目，我们需要使用 NPM 安装许多不同的项目依赖项。表 8-1 列出了应用程序所需的依赖项。

**表 8-1. SpyStore Angular 2 应用程序所需的 NPM 包**

| 包 | 保存模式 |
| :--- | :--- |
| `core-js` | `--save` |
| `ng2-bootstrap` | `--save` |
| `reflect-metadata` | `--save` |
| `Rxjs` | `--save` |
| `systemjs` | `--save` |
| `zone.js` | `--save` |
| `@angular/core` | `--save` |
| `@angular/common` | `--save` |
| `@angular/compiler` | `--save` |
| `@angular/platform-browser` | `--save` |
| `@angular/platform-browser-dynamic` | `--save` |
| `@angular/http` | `--save` |
| `@angular/router` | `--save` |
| `@angular/forms` | `--save` |
| `gulp` | `--save-dev` |

如前所述，在 NPM 章节中，在安装这些 NPM 包之前，你需要通过从命令行运行 NPM 初始化程序来初始化项目。为此，打开项目目录的命令行并运行以下命令。

```
npm init
```

对于表 8-1 中列出的每个依赖项，使用 `npm install` 命令进行安装。

```
npm install  [--save|--save-dev]
```

安装完所有节点包后，你可以继续设置应用程序以使用这些包。

## Gulp 设置

在此应用程序中，使用 Gulp 的目的仅用于复制文件。其他应用程序的需求可能有所不同。鉴于样式和图像位于特定的 bootstrap 主题项目中，并且 `node_modules` 默认存储在 `wwwroot` 文件夹之外，因此此应用程序的 Gulp 脚本专注于将文件复制到 `wwwroot` 文件夹中的适当位置。Angular 2 应用程序的 Gulp 脚本可以在项目的示例代码中找到，它由一个根 `copy` 任务和一个子任务 `copy:node` 组成。

```javascript
var gulp = require('gulp');

gulp.task('copy', ['copy:node']);

gulp.task('copy:node', function () {
    return gulp.src([
        'node_modules/@angular/**/bundles/*',
        'node_modules/core-js/client/shim.min.js',
        'node_modules/zone.js/dist/zone.js',
        'node_modules/reflect-metadata/Reflect.js',
        'node_modules/systemjs/dist/system.src.js',
        'node_modules/rx*/**',
        'node_modules/core-js*/**',
        'node_modules/ng2-*/dropdown/**/*.ts',
        'node_modules/ng2-*/dropdown/**/*.js',
    ]).pipe(gulp.dest('./wwwroot/lib/'));
});
```

将 `gulpfile.js` 文件添加到项目后，你可以在命令行中运行以下命令。

```
gulp copy
```

运行 `copy` 任务后，所有 Angular 文件和样式代码都将位于应用程序的 `wwwroot` 文件夹中，并可供下一节使用，你将在其中创建应用程序组件和 `index.html` 文件。

> **注意**
> 如果你查看 Angular 2 文档 [`https://angular.io/docs/ts/latest/quickstart.html`](https://angular.io/docs/ts/latest/quickstart.html) ，它会使用 Node 来运行和构建 TypeScript 文件。由于本书侧重于 ASP.NET Core 和 Visual Studio，因此本项目将通过 Visual Studio 运行，并使用 Visual Studio 来构建 TypeScript 文件。

## TypeScript 设置

至此，用于提供文件的 ASP.NET Core 应用程序已设置完毕，站点的第三方依赖文件也已加载。在编写 Angular 2 代码之前，最后需要完成的工作是设置项目以启用 TypeScript，本应用程序将使用 TypeScript。

要设置 TypeScript，请在项目的根目录下创建一个名为 `scripts` 的新文件夹，TypeScript 文件将放置在此处。之后，在项目的 `scripts` 文件夹中创建一个名为 `tsconfig.json` 的新文件，并添加以下代码。

```json
{
  "compilerOptions": {
    "target": "es6",
    "module": "commonjs",
    "moduleResolution": "node",
    "sourceMap": true,
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "noEmitOnError": true,
    "noImplicitAny": false,
    "outDir": "../wwwroot/js/app/",
    "removeComments": false
  },
  "exclude": [
    "../node_modules",
    "../wwwroot"
  ]
}
```

# 主 SpyStore 应用程序组件设置

## 注意

Angular 2 是使用 TypeScript 构建的，因此通常也使用 TypeScript 来构建应用程序。Angular 网站上提供了关于使用其他语言构建应用程序的文档。SpyStore 应用程序将使用 TypeScript，本章剩余部分将重点介绍 TypeScript 示例。如有需要，请参考前一章关于 TypeScript 的内容。

添加此文件后，Visual Studio 将自动识别 TypeScript 文件，并将其作为项目构建过程的一部分进行构建。至此，Angular 2 项目的 Visual Studio 设置完成。下一节将介绍如何设置基本的 Angular 2 文件和模块加载器，以便在页面上加载脚本。

现在项目的基本设置已完成，是时候开始构建 SpyStore Angular 2 应用程序了。以下列表概述了设置基本项目所需的步骤。

*   创建根页面
*   创建应用程序模块和根应用程序组件
*   创建根应用程序视图

以下部分将逐步介绍如何创建一个基本的 Angular 2 应用程序，该应用程序将在此基础上扩展以创建 SpyStore 应用程序。

## 创建根 index.html 页面

Angular 2 应用程序从一个包含根组件的基本 HTML 页面开始。在 Visual Studio 中，右键单击 `wwwroot` 文件夹，然后创建一个新的 `index.html` 文件，如图 8-4 所示。

![A416920_1_En_8_Fig4_HTML.jpg](img/A416920_1_En_8_Fig4_HTML.jpg)

图 8-4. 用于创建新 `index.html` 文件的对话框

这将创建一个非常基本的 HTML 文件。为了将其用作 Angular 2 应用程序，需要进行以下修改。

首先，找到结束的 head 标签（`</head>`）。在其正上方的一行，添加 `<base href="/" />`。这告诉 HTML 解析器，无论当前页面是什么，所有相对链接都应使用根目录 `'/'`。

其次，在应用程序的主体部分，创建一个新的根组件元素，名为 `<spystore-app>Loading...</spystore-app>`。请注意，此元素的内容包含单词 `Loading`。这会在 Angular 2 应用程序加载之前显示在屏幕上，你可以将其设置为任何内容。当应用程序加载时，它将被覆盖。

启动并运行 Angular 2 应用程序的最后一步是添加第三方工具的 `script` 标签引用。手动添加 `<script />` 标签即可实现，但最近模块加载器在此任务中变得流行，它们消除了每次添加新文件时维护 `script` 标签的需要。模块加载器在前一章中有更深入的介绍。此版本的 SpyStore 应用程序使用 SystemJS 作为其选择的模块加载器。要设置 SystemJS，请在页面底部、结束的 `body` 标签之前添加以下标签。

```javascript
/**

* System configuration for Angular 2 samples

* Adjust as necessary for your application needs.

*/

(function (global) {

System.config({

paths: {

// paths serve as alias

'npm:': 'node_modules/'

},

// map tells the System loader where to look for things

map: {

// our app is within the app folder

app: '/js/app',

// angular bundles

'@angular/core': '/lib/core/bundles/core.umd.js',

'@angular/common': '/lib/common/bundles/common.umd.js',

'@angular/compiler': '/lib/compiler/bundles/compiler.umd.js',

'@angular/platform-browser': '/lib/platform-browser/bundles/platform-browser.umd.js',

'@angular/platform-browser-dynamic': '/lib/platform-browser-dynamic/bundles/platform-browser-dynamic.umd.js',

'@angular/http': '/lib/http/bundles/http.umd.js',

'@angular/router': '/lib/router/bundles/router.umd.js',

'@angular/forms': '/lib/forms/bundles/forms.umd.js',

// other libraries

'rxjs': '/lib/rxjs',

'ng2-bootstrap/dropdown': '/lib/ng2-bootstrap/dropdown/index.js',

'ng2-bootstrap': '/lib/ng2-bootstrap'            },

// packages tells the System loader how to load when no filename and/or no extension

packages: {

js: {

defaultExtension: 'js'

},

app: {

//boot: './boot.js',

defaultExtension: 'js'

},

rxjs: {

defaultExtension: 'js'

},

'ng2-bootstrap': {

defaultExtension: 'js'

},

'angular2-in-memory-web-api': {

main: './index.js',

defaultExtension: 'js'

}

}

});

})(this);

System.import('js/app/boot').catch(function (err) { console.error(err); });
```

除了 Angular 2 设置代码之外，现在也是添加应用程序中任何现有样式表的好时机。对于 SpyStore 应用程序，有一个单独的 CSS 文件作为 Gulp 任务的一部分被复制过来。要添加此文件，请在页面的 `<head>` 中创建一个新的 `<link />`。

现在运行应用程序将得到一个基本的应用程序，它使用 SpyStore 应用程序的样式显示加载消息。下一步是创建应用程序模块和根组件。

## 创建根应用程序组件

添加到 `index.html` 页面中的 `<spystore-app>` 元素代表根组件。要创建根组件的实现，你需要在 TypeScript 中声明根组件。为此，请在 scripts 文件夹中创建一个名为 `app.component.ts` 的新文件。在此文件中，包含以下代码。

```typescript
import { Component } from "@angular/core";
@Component({
selector: "spystore-app",
templateUrl: "/app/app.html",
})
export class AppComponent {
constructor() {
}
}
```

这段代码包含一个基本的 `AppComponent` 类；其关键之处在于 `@Component` 装饰器，它定义了该组件的两个重要细节。第一个是选择器（`selector`），这是一种标准的 CSS 选择器表示法。在本例中，`spystore-app` 代表任何具有该名称的标签。第二个是文件的 `templateUrl`，它代表了视图的 HTML。

根组件的 `app.html` 模板包含在示例代码中，可以在 `End-Part1/app/app.html` 下找到。请将此文件包含在您的项目中，位置需与组件 `templateUrl` 中指定的路径一致。

## 创建应用模块

现在，应用程序的根组件已经设置完毕。但遗憾的是，它实际上还不能运行任何东西，因为它还没有被连接成一个真正的 Angular 模块。为此，请在 `scripts` 文件夹中创建一个名为 `app.module.ts` 的新文件。在该文件中，包含以下代码。

```typescript
// (此处应包含 app.module.ts 的代码)
```

# Angular 2 应用程序初始化与核心概念

## 应用程序模块

```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { AppComponent } from './app.component';
@NgModule({
  imports: [
    BrowserModule
  ],
  declarations: [
    AppComponent
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule {
}
```

`AppModule`类完全是空的。关键部分再次是装饰器。

这个`@NgModule`装饰器包含许多选项，如[`https://angular.io/docs/ts/latest/guide/ngmodule.html`](https://angular.io/docs/ts/latest/guide/ngmodule.html)所述。基本选项包括`imports`，它声明了`BrowserModule`并使 Angular 应用程序能够在浏览器中运行 HTML；`declarations`，它告诉应用程序运行所需的内容；以及`bootstrap`属性，它告诉应用程序哪个组件是根组件。

## 创建 Angular 引导程序

现在，已经有了根组件和为应用定义的模块，最后一步是引导应用程序。为此，请在`scripts`目录中创建一个新的`boot.ts`文件。此文件包含以下代码，用于引导应用程序。

```typescript
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppModule } from './app.module';
const platform = platformBrowserDynamic();
platform.bootstrapModule(AppModule);
```

此时，运行应用程序将启动一个带有根组件的基本 Angular 2 应用程序。为了继续，最好回顾一下 Angular 2 的一些核心概念。下一节将重点介绍在本应用程序其余设置过程中会使用到的概念。

> **注意**
> 本书侧重于与创建 SpyStore 应用程序相关的 Angular 2 概念。有关 Angular 2 的完整教程，请参阅[`http://angular.io`](http://angular.io)上的文档。

## 核心概念

Angular 作为一个单页应用框架，在构建应用程序之前需要理解许多核心概念。表 8-2 概述了本节将介绍的概念，这些概念将在本章的其余部分用于构建 SpyStore Angular 2 应用程序。

**表 8-2. Angular 2 开发的核心概念**

| 核心概念 | 概念概述 |
| --- | --- |
| 应用程序初始化 | 也称为引导，通过启动提供给引导程序的主模块来初始化应用程序。此过程还管理依赖注入容器。 |
| 组件 | 组件是 Angular 的新部分，由视图和视图逻辑组成，类似于之前 Angular 版本中的指令。 |
| 服务 | 服务是一种在多个组件之间抽象和共享代码的机制。在 SpyStore 应用程序中，服务主要用于访问 SpyStore API。服务的生命周期由依赖注入容器管理。 |
| 模板 | 模板是 Angular 2 中的一项功能，允许根据组件逻辑显示数据和操作 HTML。与 Angular 1 相比，Angular 2 拥有全新的模板语法。存在用于处理对象和事件与组件之间的入站和出站绑定的机制。 |
| 路由 | 路由允许在应用程序内加载多个页面。在 SpyStore 应用程序中，主根组件包含一个出口，所有其他组件都可以通过该出口加载，从而创建您在传统应用程序中看到的典型导航。 |

### 应用程序初始化

应用程序初始化，正如在首次设置应用程序时所看到的，基于两个核心功能——声明模块和引导应用程序。首先，让我们看看如何声明一个模块。

模块是 Angular 应用程序的构建块。它们允许开发者将服务、指令和组件组合成逻辑组，并将它们定义为一个层次结构，其中所有导入和依赖项都汇总到父模块。为了在 Angular 2 中使用 TypeScript 定义模块，导出一个空类，并添加`@NgModule`装饰器到该类，如下所示。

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

`NgModule`装饰器接受一个参数，即模块的配置。基于浏览器的新应用程序的基本配置需要`imports`，它告诉模块包含`BrowserModule`；`declarations`，它告诉模块正在使用`AppComponent`组件；最后是`bootstrap`组件，在本例中也是`AppComponent`。

表 8-3 列出了使用`NgModule`装饰器进行应用程序初始化的所有可用选项。

**表 8-3. ngModel 装饰器的选项**

| 选项 | 描述 |
| --- | --- |
| `providers` | 可注入对象或服务的数组，可以作为依赖注入容器的一部分包含在内。 |
| `declarations` | 将在应用程序中使用的指令、组件或管道的数组。 |
| `imports` | 模块的数组，这些模块导出的声明将在应用程序中使用。 |
| `exports` | 当此模块被其他模块导入时可以使用的对象数组。 |
| `entryComponents` | 声明模块时应编译的组件数组。 |
| `bootstrap` | 应用程序加载时应引导的组件数组。 |
| `schemas` | 非 Angular 组件且应与模块一起声明的元素或属性数组。 |
| `id` | 从`getModuleFactory`加载模块时使用的 ID。 |

有关应用程序初始化的更多信息，请参阅 Angular 文档[`https://angular.io/docs/ts/latest/guide/appmodule.html`](https://angular.io/docs/ts/latest/guide/appmodule.html)，有关`NgModule`选项的更多信息，请参阅[`https://angular.io/docs/ts/latest/api/core/index/NgModule-interface.html`](https://angular.io/docs/ts/latest/api/core/index/NgModule-interface.html)。

### 组件

组件是 Angular 中任何应用程序的核心构建块之一。组件由两部分组成：视图和视图逻辑。在 SpyStore 应用程序中，有一个根组件、每个页面一个组件，以及购物车记录的一个组件。

此外，组件可以与其他对象交互，例如通过依赖注入到组件类中的服务，以及通过视图用于与 DOM 交互的指令。

以下代码取自产品详情页面示例，其中视图（即 HTML）可以绑定到视图逻辑（即组件类）中的对象和属性。以下是产品详情页面的组件类。

# Angular组件与服务

## 组件定义

```typescript
import {Component, OnInit} from "@angular/core";
import {ActivatedRoute, Params } from '@angular/router';
import {ProductService}   from '../product.service';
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

该组件类定义了一个名为 `product` 的公共属性，该属性映射到产品服务返回的值。然后在视图中，内容和DOM元素可以绑定到该对象中的值。关于模板和绑定的更多内容将在后面的“模板”部分讨论。以下代码展示了与产品详情组件对应的视图。

```html
{{product.ModelName}}

产品图片

{{product.ModelName}}
价格：
{{product.CurrentPrice | currency:'USD':true:'1.2-2'}}

```

组件类与视图共同构成一个组件。这个概念在Angular应用中会反复出现。应用通常使用组件的树状视图进行映射，以建立所谓的组件树。

在组件类中，有一个名为 `ngOnInit()` 的生命周期事件。当组件作为组件生命周期的一部分被初始化时，框架会调用此事件。有关生命周期事件的更多信息，请参阅 [`https://angular.io/docs/ts/latest/guide/lifecycle-hooks.html`](https://angular.io/docs/ts/latest/guide/lifecycle-hooks.html)。

## 服务

服务提供了一种很好的方式，可以将代码从单个组件中抽象出来，并允许在不同组件之间复用。服务最常用于数据访问，但也可用于所有类型的共享逻辑，或作为保持代码可维护性和可测试性的一个层。

在Angular中使用TypeScript时，服务不过是类而已。该类可以像其他任何类一样拥有属性和方法。服务的真正好处在于，它们可以通过一种称为依赖注入（DI）的技术注入到其他服务或组件中。所有依赖服务都由依赖注入框架控制和维护，该框架会查看模块的提供者，构建它们，并在需要时将它们提供给组件和服务。

```typescript
export class MyDataService {
getData(): any[] {
return someArrayOfData;
}
}
```

为了使该服务对其他组件可用，必须在模块中注册它。为此，只需将类型添加到此处显示的提供者列表中即可。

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

随着应用中的服务不断扩展，服务可能依赖于其他服务，因此，服务也可能有需要注入到其构造函数中的依赖项。在Angular中，如果类包含可注入装饰器，则在创建时，其依赖项将可被注入。为了代码的未来兼容性和一致性，建议开发者在所有服务中都包含 `@Injectable` 装饰器，即使它们没有任何依赖项。以下代码展示了如何包含 `@Injectable` 装饰器的示例。

```typescript
import {Injectable} from '@angular/core';
@Injectable()
export class MyDataService {
/*...*/
}
```

通过按此处定义的方式在应用模块中指定提供者，依赖项可以在该模块的所有服务和组件之间共享。这对于共享数据和保持应用性能非常有益，因为数据不会随每个组件重新加载。虽然这通常是正确的，但在某些情况下，您可能不希望所有组件共享一个公共实例，而是希望应用为每个组件定义新的服务实例。Angular通过在组件级别定义 `providers` 属性来实现这一点。如果服务是在组件级别（而非模块级别）定义为提供者，那么它将作为组件的一部分被创建和销毁。以下代码展示了如何在组件级别将服务指定为提供者。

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

有关Angular依赖注入框架的更多信息，请参阅在线文档 [`https://angular.io/docs/ts/latest/guide/dependency-injection.html`](https://angular.io/docs/ts/latest/guide/dependency-injection.html)。

## 模板

前面讨论过，组件由两部分组成——组件逻辑和视图。在我们的示例中，视图由HTML构成，它定义了组件显示时将渲染的内容。虽然纯HTML很好，但它不提供任何实际功能，也无法以有意义的方式与组件逻辑交互。这就是Angular中模板的作用所在。

学习模板的一个好起点是理解其语法，同时逐一讨论每个细节。

### 插值

与组件逻辑交互最基本的方式是将组件中的值渲染到视图上。一种常见的方法是使用称为插值的特性。对于此示例，假设您有以下组件类。

```typescript
import {Component } from "@angular/core";
@Component( /* ... */)
export class ProductDetailComponent {
productName: string = 'Escape Vehicle';
}
```

使用插值显示组件产品名称的对应视图如下所示。

```html
{{productName}}
```

注意双花括号。这就是插值的语法。只要模板表达式是有效的非操作表达式，插值就可以通过多种不同方式工作。除了渲染简单属性外，有效模板表达式的一些示例包括：执行组件上的方法并渲染其返回值，或计算值，例如 `{{price * taxRate}}` 来渲染税额。

人们可能会自然地认为Angular是在执行这些命令并渲染它们，但实际上，它在底层将这些命令转换成了属性绑定语句。

### 属性绑定

属性绑定有两种形式：使用属性，或使用Angular的新语法来触发属性绑定。以下是相同绑定的示例，但使用的是属性绑定而非插值。

### 事件绑定

属性绑定和插值非常适合显示数据，但应用通常需要以事件处理程序的形式接受用户输入。Angular处理事件的方式与典型的JavaScript（需要注册事件处理程序）完全不同。Angular使用一种类似于前面展示的属性绑定的绑定语法，称为事件绑定。为了演示这种技术，假设有以下组件逻辑。

```typescript
@Component( /* ... */)
export class ProductDetailComponent {
addToCart() {
// 添加到购物车的逻辑
}
}
```

使用事件绑定与此组件逻辑交互的关联视图如下所示。

```html
添加到购物车
```

请注意，在按钮点击事件内部调用了组件逻辑中的一个名为 `addToCart()` 的函数。尽管看起来相似，但这并不像典型的JavaScript那样工作——在典型的JavaScript中，按钮点击事件会在按钮被点击时调用 `addToCart` 函数。

实际上，视图上带有括号的 `(click)` 语法会被Angular解析，并在视图目标与组件逻辑之间建立单向绑定契约。

这种语法对开发者来说既方便又非常易读。与属性绑定类似，这种技术也可以通过使用属性绑定来实现。

与事件绑定语法等价的属性绑定语法如下所示。

```html
添加到购物车
```

### 双向绑定

应用程序通常遇到的最后一种绑定语法是双向数据绑定。这种语法结合了前面描述的两种技术。

为了演示这一点，假设组件逻辑如下所示。

## 双向绑定

在视图上有一个对应的文本输入框，它绑定到了这个 `quantity` 字段，代码如下所示。

请注意，这个 `quantity` 字段的语法绑定到了 Angular 的一个特殊 `ngModel` 属性上，但更重要的是，它使用了前面讨论过的两种绑定语法的组合进行绑定，并且同时包含了方括号和圆括号。Angular 团队在文档中将这种绑定称为“盒子里的香蕉”语法，以帮助开发者记住方括号和圆括号的顺序。

这种语法告诉 Angular 将视图绑定到组件逻辑中定义的字段值，同时，当用户更改文本输入框的内容时，自动更新组件字段。

与之前讨论的其他绑定示例类似，双向绑定也可以使用属性绑定。以下代码代表了双向绑定的属性绑定语法。

注意：虽然 Angular 实际上并没有真正的双向绑定，但这种简写语法可以极大地提供类似的体验。有关此语法内部机制以及如何编写支持此语法的组件或指令的更多信息，请参阅以下博客文章 `http://blog.thoughtram.io/angular/2016/10/13/two-way-data-binding-in-angular-2.html`。

## 结构型绑定

最后一种绑定形式被一些内置的 Angular 指令使用，涉及结构型绑定，它将视图元素转换为嵌套模板。这些结构型绑定的两个例子是 `ngIf` 和 `ngFor`。为了演示这些，假设应用程序的组件逻辑如下。

```typescript
@Component( /* ... */)
export class ProductComponent {
products: any[];
}
```

与该组件逻辑对应的产品视图会根据 `products` 字段所支持的数组显示一个重复的产品列表。

```html
{{product.productName}}
```

请注意，这种绑定形式在其语法中包含一个 `*`。这种语法是这些结构型指令所独有的。实际上，该代码是以下模板的简写形式。

```html
<ng-template ngFor let-product [ngForOf]="products">
  {{product.productName}}
</ng-template>
```

Angular 模板化还有一些其他的细微差别，最好阅读提供的文档以充分理解它们的影响。有关 Angular 模板的更多信息，请参阅在线文档 `https://angular.io/docs/ts/latest/guide/template-syntax.html`。

## 路由

路由是在 Angular 中构建 SpyStore 应用程序之前需要理解的最后一个关键组件。路由提供了一种在 Angular 中不同页面和视图之间导航的机制。

图 8-5 展示了路由工作原理的基本示意图。在图中，注意有一个根组件。在这个组件内部，有一个 `router-outlet`。这是路由模块的一部分的一个指令，它定义了当用户导航应用程序时，被路由的组件将被渲染和替换的位置。

![A416920_1_En_8_Fig5_HTML.jpg](img/A416920_1_En_8_Fig5_HTML.jpg)

图 8-5. 路由示例

由于路由是 Angular 应用程序的一个可选方面，Angular 团队为路由创建了一个单独的模块。为应用程序添加路由的第一步是包含路由模块并将其设置为应用程序的一部分。如果您使用 NPM 安装 Angular 库，请运行以下命令来安装 Angular 路由。

```bash
npm install @angular/router --save
```

这会将 Angular 路由器包含在 `node_modules` 中。一旦包含进来，它需要作为应用程序的一部分被加载。将路由器包作为 `script` 标签包含在 `index.html` 页面中，或者按照所选模块加载器的文档进行操作。

在模块可用于路由之前需要的最后一步是将 `<base />` 标签添加到主页面。此标签需要添加到最后一个 `<head>` 标签中，并且通常设置为站点的根地址，如下代码所述。

在将模块添加到应用程序 HTML 之后，需要在 Angular 中设置路由。假设应用程序有一个基本的两页结构，请将以下路由和 `import` 添加到应用程序模块。

```typescript
import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';
import {Page1Component} from "./components/page1.component";
import {Page2Component} from "./components/page2.component";
const routes: Routes = [
{
path: '',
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

这段代码在一个 `import` 命令中定义了路由并添加了路由器模块。让路由器工作的最后一步是将 `<router-outlet>` 添加到根组件视图中。以下代码展示了如何设置路由器出口，并定义了一些基本的导航链接，以便在不同页面之间导航。

```html
<a routerLink="/page1">Page 1</a>
<a routerLink="/page2">Page 2</a>
<router-outlet></router-outlet>
```

这个示例是路由的一个基本示例。路由的高级概念，例如嵌套路由，超出了本书的范围。更多信息可以在 Angular 文档网站上找到，使用本节末尾提供的链接。在构建 SpyStore 应用程序之前，Angular 路由唯一需要涵盖的剩余方面是使用路由参数。可以通过将路由更改为以下内容来扩展此示例，使其包含 `page2` 的参数。

```typescript
{ path: 'page2/:name', component: Page2Component}
```

`:name` 语法告诉路由器期望一个名为 `name` 的参数。为了向页面发送一个名称，导航链接可以更改为以下内容。

```html
<a [routerLink]="['/page2', 'Bob']">Page 2 with Bob</a>
<a [routerLink]="['/page2', 'Jim']">Page 2 with Jim</a>
```

默认情况下，路由参数被设置为可观察对象，这在组件被重用时非常有用，并允许参数随时间变化。有关组件重用的更多信息可以在在线文档中找到。一个更简单的示例是不重用组件，而是使用快照机制来访问参数。

假设 `Page2Component` 没有被重用，可以使用以下代码来访问参数。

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

如前所述，Angular 2 中的新路由器功能强大，内容广泛，无法在本节中全面涵盖。有关路由的更多详细信息，请参阅 Angular 文档：`https://angular.io/docs/ts/latest/guide/router.html` 和 `https://angular.io/docs/ts/latest/tutorial/toh-pt5.html`。

## 构建 SpyStore Angular 应用

既然已经介绍了 Angular 的核心概念，现在是时候回到构建 SpyStore 应用，并将这些概念应用到完整应用中了。回到应用的第一步是添加路由，并设置产品目录页面以开始显示产品。

首先，找到本书提供的示例代码，打开`Start-Part2`代码，然后再继续阅读本章剩余部分。`Part2`的示例代码基于第一章创建的内容，并添加了一些额外的样式和图片，以便在构建过程中为SpyStore应用提供更好的体验。

### 注意

当打开示例代码的新部分时，读者需要在项目的命令行中运行`npm install`来下载所需的模块。对于这个`Start-Part3`项目，请导航至`<book-code-directory>\Chapter09-Angular2\Start-Part3\src\SpyStore.Angular2\`，并在继续之前在此处运行`npm install`命令。

## 添加路由

以下步骤概述了为SpyStore应用添加路由所需的内容。

*   添加产品组件
*   创建路由
*   将路由和组件添加到应用模块
*   在应用组件中设置路由器出口

## 添加产品组件

在设置路由之前，你需要一个可以路由到的组件。与之前设置的根组件类似，你需要创建一个`products`组件，该组件最终将显示来自SpyStore API的产品列表。`products`组件需要一个组件逻辑类和一个视图。

### 注意

`products.component.ts`的命名约定基于Angular团队的风格建议。该风格指南可以在线找到，网址为[`https://angular.io/docs/ts/latest/guide/style-guide.html`](https://angular.io/docs/ts/latest/guide/style-guide.html)。

SpyStore应用的所有页面都将放入一个新文件夹中。在`scripts`文件夹下创建一个名为`components`的新文件夹。在新的`components`文件夹中，创建一个名为`products.component.ts`的新TypeScript文件，并包含以下内容。

```
import { Component, OnInit } from "@angular/core";
@Component({
templateUrl: "/app/components/products.html",
})
export class ProductsComponent implements OnInit {
products: any[];
header: string;
constructor() { }
ngOnInit() {
this.header = "Featured Products";
this.products = [];
}
}
```

这个类为将从SpyStore API加载的产品设置了基本的占位符。此外，还有一个`Component`装饰器，用于指定视图。接下来，按照装饰器中`templateUrl`的指示，为视图创建HTML页面。

在`wwwroot/app`中创建一个名为`components`的新文件夹。在新的`components`文件夹中，创建一个名为`products.html`的新HTML文件。在HTML文件中，包含以下代码。

```
View Tech Deals &raquo;

{{header}}
```

这个HTML使用了路由器的`routerLink`指令，并将产品页面指定为其目标。目前这只是一个指向自身的链接，但稍后当产品页面加载不同类别的产品并允许搜索时，将会用到它。设置好产品组件和模板后，就可以创建路由并将其添加到模块中。

## 创建路由

对于SpyStore应用，所有路由都将在一个单独的模块中定义，该模块将被导入到应用中。要定义路由，请在`scripts`文件夹中创建一个名为`app.routing.ts`的新文件，并包含以下代码。

```
import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';
import { ProductsComponent } from "./components/products.component";
const routes: Routes = [
{
path: '',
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

这段代码包含一个名为`AppRoutingModule`的类。这个类没有逻辑；它只有一个`NgModule`装饰器，用于指定已定义的路由导入。这最终将被导入到我们的`AppModule`和`RouterModule`中。这是最终将被导入到根应用模块的导出的一部分。

在模块导入内部，调用了`RouterModule.forRoot`方法。该方法的唯一参数是对路由`const`的引用，所有路由都将在此处配置。路由`const`是一个路径参数及其声明的数组。第一个声明的路径与站点的根URL匹配，如路径的空字符串值所示。这个根路径被设置为重定向到产品路由，该路由在数组的下一个元素中设置。产品路由定义了产品的路径，并将其映射到之前设置并在文件顶部导入的`ProductsComponent`。

这段代码中的最后一个`const`是一个名为`routedComponents`的导出。这只是一个便利，因为所有路由都已在此文件中导入。将它们包含在此处很容易，以便稍后可以轻松地将它们导入到`AppModule`文件中。

## 将路由器和组件添加到应用模块

现在视图和路由器已经创建，需要将它们添加到应用模块中。需要更新`app.module.ts`文件，使其包含以下代码。

```
import { NgModule }      from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { AppRoutingModule, routedComponents } from './app.routing';
import { AppComponent } from './app.component';
@NgModule({
imports: [
BrowserModule,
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

与第一个`AppModule`相比，这里的主要变化是添加了`AppRoutingModule`，既在文件顶部的`import`中，也在`NgModule`装饰器中。还要注意，聚合了所有组件的`routedComponents`数组被包含在声明中。这很好，因为它只需要通过一个`import`包含进来，而不必为每个页面包含所有组件。此时，已经有了一个可以路由到的组件，路由已经定义，并且路由器本身已作为`AppModule`的一部分包含进来，使应用可以访问它。如果此时运行应用，将会出现一个错误，提示`Error: Cannot find primary outlet to load ProductsComponent`。这是因为在`AppComponent`中没有定义`router-outlet`。这将在下一步中介绍。

## 在应用组件中设置路由器出口

当之前导入路由器模块时，它不仅导入了当前应用中路由的配置，还导入了作为路由器模块一部分的路由器组件和指令。其中包括一个名为`router-outlet`的指令。这定义了主要出口，也就是之前错误信息中提到的内容。要添加此内容，请打开`wwwroot/app/app.html`文件，找到显示`-- App Pages Go Here --`的`panel-body`元素。将占位符文本替换为`<router-outlet></router-outlet>`指令。新的元素应类似于以下代码。

此时，应用已可运行，不再是一个空壳，其内容区域将被SpyStore应用首页的标题和起始内容所替换。在构建其余页面之前，下一节将介绍如何连接服务、检索数据，并将其显示在刚刚创建的`ProductsComponent`中。

## 连接服务

在本节中，将设置应用以连接之前在第3章中创建的SpyStore Web API服务。

### 注意

为方便起见，服务项目的最终代码已包含在本章的示例代码中。在本章剩余部分，需要运行 SpyStore 服务才能使演示正常工作。

## 运行服务

要运行该服务，请在命令行中打开本应用示例代码中的 `SpyStore.Service` 文件夹。在命令行中，运行 `run_development` 命令，该命令会启动 `run_development.cmd` 脚本来运行服务。

## 设置 Angular 服务

鉴于多个组件将使用 Web 服务，设置连接 Web 服务代码的最佳位置是使用 Angular 服务类。此外，应用模块需要添加 `HttpModule` 的 `import`，这将在新的服务类中使用。在设置服务之前，请打开 `app.module.ts` 类，并按代码所示添加 `HttpModule`。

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
providers: [
{ provide: APP_CONFIG, useValue: SPYSTORE_CONFIG }
],
bootstrap: [AppComponent]
})
export class AppModule {
}
```

请注意，在顶部的 `import` 语句和 `NgModule` 装饰器的 `imports` 配置中都添加了 `HttpModule`。

## 应用配置

此外，还添加了一个应用配置，用于存储 `apiEndpoint` URL。应用配置作为非类依赖项提供，在 providers 中使用 `useValue` 参数。应用配置由三部分组成，这是为依赖注入提供基于值的提供者所必需的。有关值提供者的更多信息，请在线查阅 [`https://angular.io/docs/ts/latest/guide/dependency-injection.html#non-class-dependencies`](https://angular.io/docs/ts/latest/guide/dependency-injection.html#non-class-dependencies)。

应用配置的值需要在一个新文件中设置。为此，请在 scripts 文件夹中创建一个名为 `app.config.ts` 的新文件。在该文件中，添加以下代码。

```typescript
import { OpaqueToken } from '@angular/core';
export interface AppConfig {
apiEndpoint: string;
}
export let APP_CONFIG = new OpaqueToken('AppConfig');
export const SPYSTORE_CONFIG: AppConfig = {
apiEndpoint: 'http://localhost:40001/api/'
};
```

应用配置由三部分组成。第一部分是接口。该接口在将配置注入到未来服务时提供了类型约束。接下来是一个 `OpaqueToken`，它定义了提供者类型的声明。这是必需的，因为 TypeScript 接口在转译时实际上不会在 JavaScript 中写出任何内容。最后的 `const` 是实际配置的值。它在 providers 部分的 `useValue` 中使用，用于在服务或组件请求该对象时为其定义一个常量值。

## 创建产品服务

现在应用能够通过 HTTP 调用服务，接下来可以设置服务了。根据 Angular 风格指南，创建一个名为 `product.service.ts` 的新文件。在该文件中，添加以下代码。

```typescript
import { Injectable, Inject } from '@angular/core';
import { Http, Response } from '@angular/http';
import { Observable, Observer } from 'rxjs/Rx';
import 'rxjs/Rx';
import 'rxjs/add/operator/map'
import { AppConfig, APP_CONFIG } from './app.config'
@Injectable()
export class ProductService {
constructor(private http: Http, @Inject(APP_CONFIG) private config: AppConfig) { }
getFeaturedProducts(): Observable {
return this.http.get(this.config.apiEndpoint + "product/featured").map(response =>
response.json());
}
}
```

这个服务类有一个名为 `getFeaturedProducts` 的方法。该方法使用导入的 `HttpModule` 来调用 SpyStore 服务的特色产品端点。对 `Get` 方法的调用返回一个 observable。服务本身不对该响应做任何处理，只是设置了一个管道，以便在应用调用时映射响应。这个映射代码将服务返回的 JSON 字符串转换为一个对象。这个映射函数也可以用来将响应转换为强类型对象。

关于这个类，还有另外两点需要注意。首先，如前所述，`AppConfig` 只是 TypeScript 中的一个接口。当 TypeScript 转译为代码时，接口实际上不会在 JavaScript 中写出任何内容，这意味着 JavaScript 不知道 `AppConfig` 是什么。为了在这种情况下支持依赖注入，该类需要通过应用 `@Inject` 装饰器在参数上并指定之前声明的 `OpaqueToken`，来告诉 Angular 要注入什么。

### 关于 Observable 的说明

Angular 2 采用 observable 而非 promise 作为其异步活动的主要机制。Observable 是 RxJs 框架的一部分，该框架基于 .NET 中 Reactive Extensions 框架的初始工作。从 promise 转向 observable 的主要动机是为了支持多种重试场景和取消操作，而这些在之前版本的 promise 实现中是缺失的。HTTP 服务上的 observable 与 `routeParameter` 侧的 observable 结合，也提供了一些独特的场景，允许组件重用并可以提高性能。

虽然 observable 在语法上与 promise 类似，但存在一些关键区别。最常给开发者带来问题的一个区别是，observable 在注册初始订阅者之前不会启动，这意味着你不能简单地调用一个返回 observable 的服务方法并期望得到结果。你必须在任何调用发生之前订阅结果并处理它。

有关 observable 的更多信息，请在线查阅 [`https://angular.io/docs/ts/latest/tutorial/toh-pt6.html#!#observables`](https://angular.io/docs/ts/latest/tutorial/toh-pt6.html%23!%23observables)。

## 在组件中使用服务

现在服务已设置好，可以将服务注入到产品组件中，并用于加载其产品数组。以下代码显示了使用新服务更新后的产品组件。

```typescript
import { Component, OnInit } from "@angular/core";
import { ProductService } from '../product.service';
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

除了为依赖注入添加构造函数外，新代码还在 `ngOnInit()` 函数中调用了服务。为了启动可观察对象，代码订阅了该可观察对象，并在第一个参数中提供了响应回调。在响应回调中，代码将 Web 服务响应存储到组件的 `products` 数组中。现在，`products` 数组已填充了来自服务的实际产品，因此可以修改视图来显示它们。以下代码展示了新的产品视图。

```
View Tech Deals &raquo;

{{header}}

{{product.CurrentPrice | currency:'USD':true:'1.2-2'}}

{{product.ModelName}}

Model Number: {{product.ModelNumber}}
{{product.CategoryName}}
 Add to Cart

```

这个底部带有 `row` 类的新元素包含一个产品列表卡片循环，如图 8-6 所示。循环的发生是因为 Angular 调用了 `*ngFor`，它指定了组件上的 `products` 数组和变量 `let product`，该变量被数组中的每个元素填充，并用于子元素中。

![A416920_1_En_8_Fig6_HTML.jpg](img/A416920_1_En_8_Fig6_HTML.jpg)

图 8-6. 从服务加载后产品目录页面上的产品卡片

在子元素内部，产品内容通过前面描述的插值进行绑定，这是一种将内容写入 DOM 的简写方式。在价格部分下方，插值调用还使用了 Angular 中的管道来指定 `CurrentPrice` 属性中的数字应格式化为货币。有关管道的更多信息，请访问 [`https://angular.io/docs/ts/latest/guide/pipes.html`](https://angular.io/docs/ts/latest/guide/pipes.html)。

除了插值之外，底部链接上还定义了一个 `[routerLink]` 属性，该属性将在下一节中使用。此属性为产品页面和产品详情页面定义了路由器链接，这些链接利用了路由参数。现在可以运行应用程序，假设服务正在运行，它将显示产品列表。此时点击链接将抛出错误消息，提示 `Cannot match any routes`。

下一节将介绍路由参数以及如何使用它们来改变产品页面上显示的结果产品。

## 路由参数

在开始本节之前，请在示例代码中打开 `Start-Part3`。此代码与上一节中列出的代码不同，并添加了一个新的 `CategoryLinksComponent`，它利用产品服务拉取所有类别的列表，并在顶部显示类别列表，如图 8-7 所示。此外，产品服务已扩展，包含应用程序所需的用于获取产品、类别和产品详情的其他 API 调用。已添加两个新的 API 服务来支持用户管理和购物车管理与 API 的交互。此版本还包含一个 `LoggingService` 和 `AppErrorHandler`，它们作为依赖注入框架的一部分提供简单的日志记录和全局错误处理。

![A416920_1_En_8_Fig7_HTML.jpg](img/A416920_1_En_8_Fig7_HTML.jpg)

图 8-7. 从类别服务端点加载的页面顶部的类别链接

在本节中，将修改 SpyStore 应用程序以使用路由参数并加载所选类别的产品。此部分的示例代码已包含产品服务中本节所需的 API 调用。以下列表重点介绍了更新应用程序所需的步骤。

*   向路由器添加参数化路由
*   更新产品组件以处理路由参数

为了向路由器添加参数化路由，请打开 `app.routing.ts` 文件，并将以下行添加到 `routes` 常量中。

```
{ path: 'products/:categoryId', component: ProductsComponent }
```

最后，要更新产品组件以处理路由参数，请打开 `products.component.ts` 并将其更新为以下内容。

```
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

在这段代码中，构造函数已更新，包含了 `ActivatedRoute` 服务，该服务将在 `ngOnInit()` 中使用。`ngOnInit` 方法也已更新。当组件初始化时，代码不再直接调用产品服务，而是订阅参数可观察对象上的事件。正如之前在 HTTP 部分所述，路由参数使用可观察对象，这些对象是 RxJS 框架的一部分。更多信息请访问 [`https://angular.io/docs/ts/latest/guide/router.html#route-parameters`](https://angular.io/docs/ts/latest/guide/router.html#route-parameters)。`subscribe` 方法包含一个参数，即每当路由参数更改时触发的回调函数。这很有用，因为它允许路由更改而无需强制组件重新加载。这在导航到不同类别以及使用浏览器后退按钮时可以看到效果。在回调函数中有一个条件语句，它检查 `routeParameter` 中是否存在 `categoryId`，如果存在，则加载类别名称和特定类别的产品。否则，它加载上一个示例中的特色产品。

此时，运行应用程序并单击菜单中的某个类别将更改产品列表。单击巨幕中的链接或 SpyStore 手表图标将返回到特色产品列表。

## 搜索页面

为了完善产品列表，需要添加的最终用户体验是搜索。单击搜索放大镜后，搜索文本框和按钮位于菜单的右上角，如图 8-8 所示。

![A416920_1_En_8_Fig8_HTML.jpg](img/A416920_1_En_8_Fig8_HTML.jpg)

图 8-8. 单击搜索按钮打开搜索文本框

鉴于搜索文本框和按钮位于页眉中，此功能的更改将需要在应用程序组件和产品组件中进行。以下列表详细说明了实现搜索功能所需的更改。

*   将 `FormsModule` 添加到项目中
*   向应用程序组件视图添加模型绑定
*   为搜索事件向应用程序组件添加事件处理程序
*   向产品组件添加对搜索 `queryParam` 的支持

此功能中尚未在之前功能中引入的核心新概念之一是双向数据绑定。搜索功能使用带有搜索文本框上 `ngModel` 的双向数据绑定。为了使用 `ngModel`，应用程序需要导入 `FormsModule`。为此，请更新 `app.module.ts` 文件以包含 `FormsModule` 并将其添加到 `imports` 中。

## 产品详情页面

现在，产品目录的所有形式（从特色产品到按类别浏览，最后到搜索）都已实现。接下来，我们进入产品详情页面。产品详情页面包含产品的附加信息，并允许将产品添加到购物车。产品详情页面需要实现以下更改。

### 设置 ProductDetails 组件

### 实现 CartService 的 Add to Cart 方法

### 设置产品详情路由

### 设置 ProductDetails 组件

产品详情组件是应用程序中的新组件。首先，在`scripts/components`文件夹中创建一个名为`product.component.ts`的新文件。在`product.component.ts`文件中，包含以下代码。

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

一旦添加了`FormsModule`，就可以设置应用组件，将文本框绑定到应用组件上的一个属性。在绑定任何内容之前，请打开`app.component.ts`文件，并在`AppComponent`类的顶部添加以下字段。

```
searchText: string;
```

现在，在`wwwroot/app`文件夹中的`app.html`文件里，找到搜索文本框，并按照以下代码所示进行修改，使其将字段绑定到文本框。

```

请注意文本框中新增的具有双向绑定（即“盒子里的香蕉”语法）的属性。在`app.html`组件视图打开的情况下，为搜索按钮添加点击事件处理程序，该处理程序将在接下来的`app.component.ts`文件中设置。

```

在此按钮中，点击事件被绑定到组件上一个名为`search`的方法。让我们回到`app.component.ts`文件并实现`search`方法。以下代码展示了添加`search`方法后的新`app.component.ts`文件。

```
import { Component, OnInit } from "@angular/core";
import { Router, NavigationExtras } from "@angular/router";
@Component({
selector: "spystore-app",
templateUrl: "/app/app.html"
})
export class AppComponent implements OnInit {
searchText: string;
constructor(private _router: Router) {
}
ngOnInit() {
}
search() {
let navigationExtras: NavigationExtras = {
queryParams: { 'searchText': this.searchText }
};
this._router.navigate(['/products'], navigationExtras);
}
}
```

为了处理搜索功能，应用组件注入了`Router`服务，并使用`NavigationExtras`对象告诉路由器导航到产品页面，同时将`searchText`作为查询字符串参数（也称为`searchText`）传递。产品页面将处理这个查询字符串参数。

在`products.component.ts`文件中，将`ngOnInit`方法更新为以下代码。

```
ngOnInit() {
this._route.params.subscribe(params => {
if ("categoryId" in params) {
let categoryId: number = +params["categoryId"];
this._service.getCategory(categoryId).subscribe(category =>
this.header = category.CategoryName,
err => this._loggingService.logError("加载类别时出错", err));
this._service.getProductsForACategory(categoryId).subscribe(products =>
this.products = products,
err => this._loggingService.logError("加载产品时出错", err));
} else if (!("searchText" in this._route.snapshot.queryParams)) {
this.getFeaturedProducts();
}
});
this._route.queryParams.subscribe(params => {
if ("searchText" in params) {
let searchText: string = params["searchText"];
this.header = "搜索: " + searchText;
this._service.getSearchProducts(searchText).subscribe(products =>
this.products = products,
err => this._loggingService.logError("加载产品时出错", err));
} else if (!("categoryId" in this._route.snapshot.params)) {
this.getFeaturedProducts();
}
});
}
getFeaturedProducts() {
this._service.getFeaturedProducts().subscribe(products => {
this.header = "特色产品";
this.products = products
}, err => this._loggingService.logError("加载特色产品时出错", err));
}
```

请注意，此方法现在包含两个订阅方法，而不是一个。第一个方法已经展示过，用于处理`categoryId`路由参数。第二个方法订阅了`queryParams`可观察对象，与路由参数类似，每当路由上的查询字符串发生变化时，它都会更新。该方法的条件判断也会加载`getFeaturedProducts`，并且为了避免代码重复，此逻辑已被提取到一个名为`getFeaturedProducts()`的可复用方法中。另外请注意，由于路由参数和查询参数之间可能存在竞态条件，因此在`else`语句中增加了一个额外的条件检查，根据情况检查是否存在`searchText`或`categoryId`。由于这些检查是在某个时间点进行的，而不是针对可观察对象，因此代码使用`_route.snapshot`属性来检查这些参数，该属性提供了当前时刻参数的同步快照。

至此，该功能已完成。运行应用程序，测试按类别浏览产品和搜索功能。尝试搜索包含单词`device`的产品，列表应显示十二个匹配该搜索文本的产品。标题也应更新为反映正在搜索`device`。

# 产品详情组件

```typescript
import {Component, OnInit} from "@angular/core";
import {ActivatedRoute, Params, Router, RouterLink} from '@angular/router';
import {ProductService}   from '../product.service';
import {CartService}   from '../cart.service';
import {LoggingService}   from '../logging.service';
import {UserService, User}   from '../user.service';
@Component({
templateUrl: "app/components/productDetail.html"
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
this.product = product, err => this._loggingService.logError("加载产品时出错", err));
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
}, err => this._loggingService.logError("添加购物车项时出错", err));
}
}
```

产品详情组件的主要职责是从 API 加载指定的产品。稍后设置路由时，指定的产品 ID 将作为路由参数的一部分提供。为了访问指定的产品 ID，将使用路由的 `params` 可观察对象。

此外，产品详情组件确保用户已通过身份验证，这是后续将商品添加到购物车所必需的。

> **注意**
> 应用程序中的身份验证被有意简化。身份验证以其复杂性著称，为了专注于各种单页应用程序的功能，本章将其排除在讨论范围之外。在生产应用程序中构建身份验证时，请谨慎考虑，并与组织内相应的安全顾问进行核实。

除了 `ngOnInit()` 方法之外，另一个方法是“添加到购物车”按钮的事件处理程序，该按钮是页面上唯一的按钮。购物车服务通过 `POST` 方式向 API 发送购物车记录，以便将商品添加到购物车。除了产品 ID 之外，购物车记录还包含一个数量字段，该字段由视图通过之前演示的表单模块的 `ngModel` 属性提供。

产品详情组件还包含一个 `templateUrl`，作为其组件装饰器的一部分。以下代码显示了相关的产品详情模板。

```html
{{product.ModelName}}

产品图片

{{product.ModelName}}
价格：
{{product.CurrentPrice | currency:'USD':true:'1.2-2'}}
仅剩 {{product.UnitsInStock}} 件。

型号：N100Z1

类别：{{product.CategoryName}}

数量：

添加到购物车

返回列表

```

产品详情组件的模板包含多种不同的绑定技术，这些技术都在之前的模板部分中描述过。在视图底部，有一个 `div` 元素。该元素仅在用户通过身份验证后才会显示，如 `*ngIf="isAuthenticated"` 指令所示。在此元素内部，有一个使用 `ngModel` 绑定到组件上数量字段的数量文本框。此外，“添加到购物车”按钮上还有一个 `(click)` 事件，该事件映射到组件上的 `addToCart()` 方法。

## CartService 添加到购物车

产品详情组件上的 `addToCart()` 方法调用了 `cartService` 上的 `addToCart` 方法，该方法作为本节代码的一部分提供。以下代码显示了 `scripts` 文件夹中 `cart.service.ts` 类中用于 API 的 `POST` 代码。

```typescript
import {Injectable, Inject} from '@angular/core';
import {Http, Headers, Response} from '@angular/http';
import {Observable, Observer} from 'rxjs/Rx';
import { UserService, User } from './user.service';
import { APP_CONFIG, AppConfig } from './app.config';
import 'rxjs/Rx';
import 'rxjs/add/operator/map'
// 为简洁起见，省略了部分代码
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
constructor(private http: Http, private _userService: UserService, @Inject(APP_CONFIG) private config: AppConfig) { }
addToCart(cartRecord: ShoppingCartRecord): Observable {
var headers = new Headers();
headers.append('Content-Type', 'application/json');
return this.http.post(this.config.apiEndpoint + "shoppingcart/" + this._userService.User.Id, JSON.stringify(cartRecord), { headers: headers });
}
// 为简洁起见，省略了其他方法
}
```

`CartService` 上的 `addToCart` 方法与之前展示的其他 API 调用没有太大区别。主要区别在于，`http` 服务上调用的方法是 `post` 而不是 `get`。这会使用 `Post` 方法（而非 `Get` 方法）发送 HTTP 请求。此外，由于 WebAPI 服务是一个 REST 服务，发布的数据需要采用 JSON 格式。虽然 `JSON.stringify` 调用处理了实际的序列化，但 ASP.NET WebAPI 服务不会自动检测该格式，而是使用请求的 content-type 标头来确定格式。为了告知 WebAPI 服务请求是以 JSON 格式传入的，代码创建了一个新的 `Headers` 对象，并添加了值为 `application/json` 的 `Content-Type` 标头。

## 设置产品详情路由

使产品详情组件正常工作的最后一步是将其添加到路由中。打开`app.router.ts`文件，并将相应的`import`、路由和声明添加到`routerComponents`数组中。

```typescript
import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';
import { ProductsComponent } from "./components/products.component";
import { ProductDetailComponent } from "./components/productDetail.component";
const routes: Routes = [
{
path: '',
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

产品详情组件的路由定义为`/product/:id`，其中`:id`代表产品ID的路由参数。访问此页面的路由器链接之前已在添加产品列表时的产品模板中设置好。

此时运行应用程序将在主页上显示产品列表。点击特定产品的“添加到购物车”后，产品详情页面将加载并显示该产品的详细信息。此时，产品详情组件上的`addToCart`事件已设置好，并通过API添加商品，但尚未设置路由。因此，尝试导航到购物车页面时会出现错误，该页面将在下一步设置。

## 购物车页面

将产品添加到API后，产品详情组件会重定向到购物车页面。在本节中，将设置`CartComponent`。该组件与其他组件最大的区别之一是，购物车页面为每条购物车记录包含一个嵌套组件。图8-9展示了购物车页面的组件树表示。

![A416920_1_En_8_Fig9_HTML.jpg](img/A416920_1_En_8_Fig9_HTML.jpg)

图8-9. 带注释的购物车页面及其组件

以下列表描述了实现购物车页面所需的步骤。

*   创建购物车组件
*   创建购物车记录组件
*   创建购物车路由
*   将购物车记录组件添加到应用模块

### 创建购物车组件

为了创建购物车组件，请在`scripts/components`文件夹中添加一个名为`cart.component.ts`的新文件。购物车组件中包含以下代码。

```typescript
import {Component, OnInit} from "@angular/core";
import {Cart, ShoppingCartRecord, CartService}   from '../cart.service';
import {CartRecordComponent} from './cartRecord.component'
@Component({
templateUrl: "app/components/cart.html"
})
export class CartComponent implements OnInit {
cart: Cart;
constructor(private _cartService: CartService) { }
ngOnInit() {
this._cartService.getCart().subscribe(cart =>
this.cart = cart);
}
onCartRecordRemoved(record: ShoppingCartRecord) {
var index :number = this.cart.CartRecords.indexOf(record, 0);
if (index > -1) {
this.cart.CartRecords.splice(index, 1);
}
}
}
```

由于购物车页面的架构设计将大部分更新和删除商品的操作都封装在嵌套的购物车记录组件中，因此购物车组件的逻辑相当简单。在`ngOnInit()`方法中，购物车数据从API加载。幸运的是，这是唯一使用购物车的地方，因此直接在此处从服务加载数据是可以接受的。该组件中唯一的另一个方法是`onCartRecordRemoved`。此事件由购物车记录组件触发，将在我们稍后实现购物车记录组件时使用。该方法在购物车中查找记录，并使用JavaScript的`splice`方法将其从`CartRecords`数组中移除。

创建购物车组件后，就该设置购物车视图了。以下代码展示了购物车视图的HTML。

```html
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
{{cart?.CartTotal | currency:'USD':true:'1.2-2'}}

Checkout

```

与购物车组件类类似，HTML也相当简单。这里的大部分逻辑由购物车记录组件处理，并包含在`tbody`中，其中使用Angular模板通过`*ngFor`循环遍历购物车记录，并为数组中的每条购物车记录加载`cart-record`组件。购物车记录绑定了两个元素，稍后会展示——记录绑定到购物车记录组件，`onRecordRemoved`事件绑定到之前设置的`onCartRecordRemoved`事件。

### `创建购物车记录组件`

如果此时启动应用，将会抛出错误。为了使购物车视图正常工作，需要设置一个购物车记录组件。以下代码展示了购物车记录组件类。

```typescript
import {Component, Input, Output, EventEmitter} from "@angular/core";
import {CartService, ShoppingCartRecord}   from '../cart.service';
import {LoggingService} from '../logging.service';
@Component({
selector: "[cart-record]",
templateUrl: "app/components/cartRecord.html",
})
export class CartRecordComponent {
@Input() record: ShoppingCartRecord;
@Output() onRecordRemoved = new EventEmitter();
constructor(private _cartService: CartService, private _loggingService: LoggingService) { }
updateItem() {
this._cartService.updateCartRecord(this.record).subscribe((response) => {
if (response.status == 201) {
this.record.LineItemTotal = this.record.Quantity * this.record.CurrentPrice;
this.record.TimeStamp = response.json().TimeStamp;
}
}, err => this._loggingService.logError("Error Updating Cart Item", err),
() => console.log('Update Complete'));
}
removeItem() {
this._cartService.removeCartRecord(this.record).subscribe((response) => {
if (response.status == 204) {
this.onRecordRemoved.emit(this.record);
}
}, err => this._loggingService.logError("Error Deleting Cart Item", err),
() => console.log('Delete Complete'));
}
}
```

从组件装饰器开始，它有一个 `templateUrl`，与其他组件一样。还有一个选择器组件；注意选择器周围的方括号，这是 Angular 定义属性选择器的方式。使用属性选择器的原因是为了从 DOM 角度维护 `tr` 标签和表格结构的完整性。

接下来要注意组件类中的字段，它们带有 `Input()` 和 `Output()` 装饰器。鉴于每个新组件都有自己独立的作用域，`cartRecord` 组件无法直接访问父组件上的记录对象。为了显示记录信息，需要将该对象传递到嵌套组件中。购物车记录上的 `Input()` 指令告诉 Angular，父组件可以通过绑定方式将购物车记录作为属性绑定指定给购物车记录组件。另一方面，`Output()` 装饰器告诉 Angular，父组件可以为指定的事件指定事件处理程序。`onRecordRemoved` 事件的字段类型是 `EventEmitter`，这是 Angular 的内置类型，提供了 `emit` 方法，并允许嵌套组件在需要时广播事件。

除了用于依赖注入的构造函数外，购物车记录组件上还有两个方法。这两个方法用于处理组件上的操作，这些操作将绑定到模板中。第一个方法用于更新购物车。该方法调用 `CartService` 上的 `updateCart` 方法，该方法进而向 API 发送 `PUT` 请求以更新购物车。调用成功后，回调函数会更新记录，使其与后端保持同步，而不是从 API 重新加载记录或购物车。第二个方法类似，但它调用 `CartService` 上的 `removeCartRecord` 方法，该方法进而向 API 发送 `DELETE` 请求以移除购物车记录。该方法成功完成后，回调函数会触发 `onRecordRemoved` 事件，通知购物车组件从 UI 的表格中移除该购物车记录。

由于 `tr` 标签已作为购物车组件的一部分创建，购物车组件模板的内容从购物车记录的 `td` 开始。以下代码展示了购物车记录的模板。

```html
<td>{{record.ModelName}}</td>
<td>{{record.Description}}</td>
<td>{{record.CurrentPrice | currency:'USD':true:'1.2-2'}}</td>
<td><button (click)="updateCart()">Update</button></td>
<td><button (click)="removeCartRecord()">Remove</button></td>
<td>{{record.UnitsInStock }}</td>
<td>{{record.LineItemTotal | currency:'USD':true:'1.2-2'}}</td>
```

此模板中没有任何新内容；它包含插值以及属性绑定，以便与购物车记录组件交互。从作用域的角度来看，重要的是要记住购物车记录模板只能访问购物车记录组件上的属性和方法，而不能访问其作用域之外的任何其他属性或方法。

## 创建购物车路由

现在购物车组件和购物车记录组件都已创建，可以将购物车路由添加到 `app.routing.ts` 文件中。如前所示，打开应用路由类并添加以下代码。

```typescript
// 为简洁起见，省略了其他导入
import { CartComponent } from "./components/cart.component";
const routes: Routes = [
// 为简洁起见，省略了其他路由
{ path: 'cart', component: CartComponent }
];
// 为简洁起见，省略了路由模块
export const routedComponents = [ ProductsComponent, ProductDetailComponent, CartComponent ];
```

## 将购物车记录组件添加到应用模块

虽然购物车组件已导入并定义为路由的一部分，但购物车记录组件并未如此。Angular 无法知道应将购物车记录组件类添加到模块中。要将购物车记录组件添加到模块，需要将其作为 `app.module.ts` 文件中 `declarations` 的一部分包含进来。以下代码展示了将购物车记录添加到应用模块类的 `declarations` 中。

```typescript
// 为简洁起见，省略了其他导入
import { CartRecordComponent } from "./components/cartRecord.component";
@NgModule({
// 为简洁起见，省略了其他模块装饰器配置
declarations: [
AppComponent,
CategoryLinksComponent,
CartRecordComponent,
routedComponents
],
})
export class AppModule {
}
```

现在运行该应用程序将提供近乎完整的购物体验，包括浏览和搜索商品、显示商品详情以及操作购物车。本示例中将要实现的最后一个功能是结账。下一节将逐步介绍如何创建结账流程。

## 结账

SpyStore 应用程序有意简化了结账流程。真实的电商网站需要大量逻辑，在本章中重复演示这些逻辑会显得冗余。就 SpyStore 应用程序而言，结账流程包括设置一个结账页面（我们将购物车页面上的“结账”按钮链接到该页面），该页面包含一个按钮，该按钮绑定到结账组件上的一个事件以完成订单。以下步骤概述了设置结账页面所需的内容。

*   创建结账组件
*   为结账组件添加路由

### 创建结账组件

与其他组件类似，实现结账组件首先要创建一个新的 `checkout.component.ts` 文件，位于 `scripts/components` 文件夹中。以下代码展示了结账组件的代码。

```typescript
import { Component } from "@angular/core";
import { Router } from '@angular/router';
import { CartService } from '../cart.service';
import { LoggingService } from '../logging.service';
@Component({
templateUrl: "app/components/checkout.html"
})
export class CheckoutComponent {
constructor(private _cartService: CartService,
private _router: Router,
private _loggingService: LoggingService) { }
checkout() {
this._cartService.buy().subscribe((response) => {
if (response.status == 201) {
this._router.navigate(['/products']);
}
else {
this._loggingService.log(response.statusText);
}
}, err => this._loggingService.logError("Error Checking out", err));
}
}
```

结账组件包含一个名为 `checkout` 的方法。该方法调用购物车服务上的 `buy()` 方法，该方法进而向 API 发送 `POST` 请求并完成购买。

以下代码展示了结账组件的模板。

```html
<h2>结账</h2>
<p>以当前登录用户身份自动结账</p>
<p>（用户通常需要在此处输入账单和收货信息）</p>
<button (click)="checkout()">自动结账</button>
```

同样，鉴于 SpyStore 应用程序的结账流程已被简化，此视图内容不多。该视图包含一个按钮点击事件的事件绑定。点击事件映射到组件上的结账方法，该方法已在前面描述过。

### 为结账组件添加路由

结账流程的最后一步是将结账组件添加到路由中。以下代码展示了添加到 `app.routing.ts` 文件中以支持结账的代码。

```typescript
// 为简洁起见，省略了其他导入
import { CheckoutComponent } from "./components/checkout.component";
const routes: Routes = [
// 为简洁起见，省略了其他路由
{ path: 'checkout', component: CheckoutComponent }
];
// 为简洁起见，省略了路由模块
export const routedComponents = [ProductsComponent, ProductDetailComponent, CartComponent, CheckoutComponent ];
```

至此，SpyStore 应用程序已具备基本功能，展示了使用 Angular 2 的具体示例。该应用程序可以与服务一起运行，并且 SpyStore 应用程序应能按预期工作。

## 总结

# 本章介绍了如何使用 Angular 2 构建应用程序。后续章节将介绍其他 JavaScript 框架。近年来，Angular 获得了极高的人气，Google 团队利用这一人气创建了下一代框架 Angular 2。它使用了 Web 领域许多最新和即将推出的规范，使应用程序开发变得简单直接。Angular 2 在设计时就考虑到了 TypeScript，这为代码增加了类型安全性，并防止了一些棘手的 JavaScript 副作用。总体而言，Angular 2 是一个非常规范的框架，通过提供一个高效的框架，帮助开发者快速上手。

还有许多功能超出了本章的讨论范围。幸运的是，得益于团队的辛勤工作，Angular 团队提供了出色的文档。有关 Angular 的更多信息，请参阅在线文档 [`https://angular.io`](https://angular.io)。此外，社区非常强大，并公开利用 StackOverflow 和 GitHub 为开发者在学习 Angular 的旅程中提供反馈。

## 9. React

在本章中，我们将演示如何使用 Facebook 的 React 框架实现基本的 SpyStore 应用程序。与上一章关于 Angular 2 的内容类似，我们将重点介绍 React 的关键方面，以及如何利用它们来开发强大的 Web 界面。

有许多书籍和其他资源专门介绍 React，虽然我们希望本章能作为该框架的一个很好的入门介绍，但它不应被视为涵盖这个强大平台所有细微差别和功能的详尽指南。我们的目标是提供一个框架的参考示例，以便与本书中使用的其他框架进行比较。SpyStore 在 React 中的实现，其核心架构与之前的 Angular 实现非常接近或相同。React 和 Angular 都是用于 Web 开发的非常强大的前端框架，虽然它们实现这一目标的方法不同，但它们的工作方式也非常相似，并且确实有许多共同点。我们不会花太多时间直接比较 Angular 和 React，但在回顾了之前演示的 Angular 实现和这里的 React 实现的相同 SpyStore 解决方案后，您将能够亲眼看到这些框架相似的一些关键方式，以及使它们不同的一些实现选择。

许多开发者坚信 Angular 或 React（或直接的 MVC）是他们所有 Web 前端需求的最佳选择。现实情况是，Angular 和 React 都非常强大；它们拥有庞大的社区支持，并被各种规模网站的开发者广泛采用。它们都有各自的旗舰支持者，并且您会发现很容易找到针对这两个框架的培训和其他资源。

与 Angular 一样，React 是一个不断发展的框架，本章中的所有代码示例和内容均基于撰写时的当前版本（15.4.2）。

## 解决方案概述

在深入探讨 SpyStore 应用程序的 React 实现之前，有必要花点时间讨论一下我们在开发 SpyStore 的 React 解决方案时将做出的一些关键选择。其中一些选择将使我们的解决方案与本书中的其他框架示例非常相似（从而更容易比较各种实现），而我们的解决方案和开发工作流程的其他方面将与您在其他章节中看到的截然不同。

首先，在本章中，我们将通过 React 实现的用户界面与之前用 HTML 和 Bootstrap 开发的 SpyStore 界面相同。之前章节中的所有核心 HTML 和样式资源都将在此使用，我们只需将必要的静态资源复制到解决方案中即可。

接下来，在开发 SpyStore React 解决方案时，我们将再次使用 TypeScript 语言来实现 SpyStore React 前端，尽管许多 React 开发者仍在使用原生 JavaScript 或 ES6。与原生使用 TypeScript 语言开发的 Angular 2 不同，React 作为纯 JavaScript 库取得了巨大成功（并且并非原生使用 TypeScript 编写）。这一事实对我们选择使用 TypeScript 影响不大，因为 React 拥有非常优秀的 TypeScript 类型定义文件，并且使用 TypeScript 开发 React 解决方案的工具使得该语言与库之间形成了非常强大的匹配。

我们将再次利用之前开发的 SpyStore API 解决方案。本章开发的所有代码都将假设 SpyStore API 正在运行并监听 40001 端口。

### 注意

为方便起见，服务项目的最终代码已包含在本章的示例代码中。在本章的剩余部分，需要运行 SpyStore 服务才能使演示正常工作。要运行该服务，请在命令行中打开本应用程序示例代码中的 `SpyStore.Service` 文件夹。在命令行中，运行 `run_development` 命令，该命令会启动 `run_development.cmd` 脚本来运行服务。

我们将继续使用 NPM 作为包管理器，以高效地将远程资源收集到我们的解决方案中。除了 NPM，我们还将使用一个名为 WebPack 的流行模块打包工具（[`https://webpack.github.io/`](https://webpack.github.io/)）。第 06 章简要介绍了 WebPack，在本章中，我们将基于这些概念构建更丰富的开发流程。关于 Angular 的上一章利用 Bower 和 Gulp 来操作本地资源和代码，作为其开发工作流程的一部分。对于 React 解决方案，我们将演示如何使用 WebPack 来执行许多相同的任务。选择 WebPack 还会影响我们开发 Web 前端的方式，以及我们的代码和其他资源在开发期间以及准备发布到其他环境时如何打包和部署。在本章中，我们将演示其中的许多概念，并展示如何利用 WebPack 快速建立一个非常高效的开发工作流程。

我们的主要开发工具将再次是 Visual Studio 2017，但我们将建立的整体开发工作流程和工具在很大程度上将独立于 Visual Studio。正如您将看到的，WebPack 将用于将所有客户端 TypeScript 编译成 JavaScript。在之前的章节中，这是直接在 Visual Studio 中完成的。WebPack 还将在开发和调试周期中发挥关键作用，并负责启动 Web 服务器并在开发期间托管我们的资源。由于这些原因，SpyStore UI 的 React 实现将较少依赖 Visual Studio 的内部功能，而更多地将其 IDE 用于编辑功能，而非完整的调试堆栈。

我们还将仅利用 ASP.NET Core 基础架构来提供静态内容（此外，它还是通过第 3 章实现的解决方案负责所有数据访问和 API 开发的堆栈）。这本身无所谓好坏，只是为了演示 Web 界面的另一种开发工作流程。许多开发者选择在 Visual Studio 中进行服务器端 C# 开发，并使用其他编辑器（如 Visual Studio Code 或 JetBrain 的 WebStorm）来处理客户端资源。我们将在本章中演示的工作流程将展示这可以多么容易。

## 创建新的 Visual Studio Core 项目

为我们的 React 解决方案设置项目的初始步骤将与上一章关于 Angular 的步骤相同。如前所述，我们的 React 项目将依赖 ASP.NET Core 运行时，仅作为提供静态文件的一种方式。首先，打开 Visual Studio 并创建一个新项目。在“新建项目”对话框中，如图 9-1 所示，选择一个新的 ASP.NET Core Web 应用程序 (.NET Core)，然后单击“确定”。

![A416920_1_En_9_Fig1_HTML.jpg](img/A416920_1_En_9_Fig1_HTML.jpg)

图 9-1. 创建新项目的对话框

确认选择后，将出现一个“新建 ASP.NET Core Web 应用程序”对话框，如图 9-2 所示。在此对话框中，选择一个空项目（应为默认选择），然后单击“确定”。这将创建一个新项目并自动启动包还原过程。此时，我们有了一个配置好但没有任何功能的 ASP.NET Core 项目。我们将使用此项目来托管我们所有的项目资源，并设置 SpyStore 界面的 React 实现。

![A416920_1_En_9_Fig2_HTML.jpg](img/A416920_1_En_9_Fig2_HTML.jpg)

图 9-2. 创建新项目对话框的第二页

### 项目文件

正如您之前在本节中所见，我们现在拥有的空 ASP.NET Core 项目包含的文件非常少。到目前为止，主要文件之一和主要代码包含在 `startup.cs` 文件中。与许多 ASP.NET Core 项目一样，我们需要做的第一件事是决定我们的应用程序需要哪些功能，并配置我们的 `startup.cs` 类以支持必要的 Web 请求管道。对于我们的 React 应用程序，我们将主要使用 ASP.NET Core 来提供静态文件。为此，我们需要通过外部 NuGet 包添加静态文件功能。如之前的解决方案所示，`Microsoft.AspNetCore.StaticFiles` 包就是我们需要的。图 9-3 显示了将用于静态文件的 NuGet 包添加到项目中，这允许从我们的 Web 服务器提供任何静态内容。

![A416920_1_En_9_Fig3_HTML.jpg](img/A416920_1_En_9_Fig3_HTML.jpg)

图 9-3.

## 添加 StaticFiles NuGet 包

## 设置 Startup 类

支持在 ASP.NET Core 中提供静态文件的下一步是修改 ASP.NET Core 管道，该管道在 `Startup.cs` 文件中设置。我们将向此文件添加与上一章关于 Angular 中使用的基本相同的代码。在 `Startup.cs` 文件中，找到 `configure` 方法。在 `configure` 方法中，您将找到以下代码。

```
app.Run(async (context) =>
{
await context.Response.WriteAsync("Hello World!");
});
```

将整个代码块替换为提供静态文件所需的单行中间件代码。

```
app.UseStaticFiles();
```

同样在 `startup.cs` 中，我们需要添加一些代码来指示我们希望服务器处理默认文件的响应。这允许在请求目录时提供默认的 `index.html` 文件。在 `Startup` 类中，在指示使用静态文件的行下方直接添加以下行：

```
app.UseDefaultFiles();
```

正如你将在本章后续内容中看到的，React 框架使用的路由基础设施提供了与 Angular 路由基础设施类似的功能集。为了实现这一点，React 路由通常也会包含无法直接映射到服务器上文件的 URL。在这些情况下，React 的路由配置会使用 URL 来决定为某个视图渲染哪些组件。如果用户刷新浏览器，浏览器会尝试使用当前 URL 向服务器发送一个 HTTP `Get` 请求。这会导致问题，因为虽然客户端 React 代码知道某个路由应该显示什么内容，但服务器却找不到任何对应的内容，并会返回一个 HTTP 404 `"Not Found"` 错误。为了解决这个问题，我们需要配置 ASP.NET Core 中间件，使其能够处理这种情况：对于服务器磁盘上能找到的任何内容，返回静态文件；对于找不到的内容，则返回一个固定的文件。在我们的案例中，我们希望这个文件是 `index.html`。

为了实现这个目标，请添加以下代码：

`using System.IO`

```
...
// 将所有未知请求路由到应用根目录
app.Use(async (context, next) =>
{
await next();
// 如果没有可用的文件且请求不包含扩展名，则将请求重写为使用应用根目录
if (context.Response.StatusCode == 404 && !Path.HasExtension(context.Request.Path.Value))
{
context.Request.Path = "/index.html";
await next();
}
});
```

至此，我们的 ASP.NET Core 管道已定制为支持静态文件，这对于大多数框架（包括 Angular、React 或 Aurelia）来说都是必要的一步。需要提醒你的是，虽然我们修改了 `startup.cs` 文件作为设置项目以支持 React 的初始步骤，但我们即将建立的实际开发工作流，在最终将网站部署到测试或生产服务器之前，并不会利用 ASP.NET Core 运行时。在日常开发任务中，我们将利用 WebPack 内置的开发 Web 服务器来提供和调试文件。这种场景会跳过我们的 ASP.NET Core 服务器端代码（包括对 `startup.cs` 的任何自定义修改）。

## NPM 包

配置过程的下一步是决定我们需要哪些包来支持 React 前端以及我们想要使用的开发工作流。之前的 NPM 使用示例都是列出单个包，并指导读者通过命令行使用 `–save` 或 `–save-dev` 标志来安装它们，以告知 NPM 将指定信息添加到项目的 `package.json` 文件中。对于我们的解决方案，我们将通过 Visual Studio 的“添加新项”对话框，直接将一个 `package.json` 文件添加到项目中，如图 9-4 所示。

![A416920_1_En_9_Fig4_HTML.jpg](img/A416920_1_En_9_Fig4_HTML.jpg)

图 9-4.

向项目添加 NPM 配置文件

添加此文件后，我们将直接在 Visual Studio 中编辑它。在许多场景下，手动编辑此文件来维护 NPM 包依赖列表，比通过命令行逐个添加它们更可取。Visual Studio 能够识别名为 `package.json` 的文件是 NPM 配置文件，并为开发者提供强大的编辑工具，例如完整的 IntelliSense。这使得使用 NPM 变得更加容易。以下链接提供了 Visual Studio 2017 中 NPM 集成的精彩概述：[`https://webtooling.visualstudio.com/package-managers/npm/`](https://webtooling.visualstudio.com/package-managers/npm/)。

对于我们的 SpyStore React 解决方案，我们需要几个库的依赖项，例如 React 本身，以及支持我们开发工作流的工具，例如 WebPack。我们将首先向 `package.json` 文件添加以下内容（替换其默认内容）：

```
{
"version": "1.0.0",
"name": "SpyStore.React",
"private": true,
"dependencies": {
"jquery": "3.1.1",
"react": "15.4.2",
"react-dom": "15.4.2",
"react-router": "3.0.2"
},
"devDependencies": {
"@types/jquery": "1.10.31",
"@types/react": "0.0.0",
"@types/react-router": "².0.41",
"typescript": "2.1.6",
"tslint": "4.4.2",
"webpack": "2.2.1",
"webpack-dev-middleware": "1.10.0",
"webpack-dev-server": "2.3.0",
"webpack-md5-hash": "0.0.5",
"webpack-merge": "2.6.1",
"awesome-typescript-loader": "3.0.4-rc.2",
"url-loader": "0.5.7",
"ts-helpers": "1.1.2",
"ts-loader": "2.0.0",
"ts-node": "2.1.0",
"tslint-loader": "3.3.0",
"open-browser-webpack-plugin": "0.0.3",
"extract-text-webpack-plugin": "1.0.1",
"file-loader": "0.10.0",
"html-loader": "0.4.4",
"html-webpack-plugin": "2.28.0",
"compression-webpack-plugin": "0.3.2",
"copy-webpack-plugin": "4.0.1",
"source-map-loader": "0.1.6"
}
}
```

如果你手动将此 JSON 输入到 `package.json` 文件中，你会注意到 Visual Studio 2017 中的 IntelliSense 有助于验证包名称，并会为你提供当前版本。每个包的版本在撰写本文时都是最新的，并已用于开发完整的 SpyStore React 解决方案。本章提供的源代码也包含此文件，有些人可能会发现从那里复制其内容更容易。

在依赖项列表中，我们的解决方案只有很少的“标准”依赖项。这些是核心的 React 库以及 jQuery（我们将使用其 Ajax 组件为 SpyStore API 构建一个可重用的包装器）。大部分依赖项最终将用于自动化我们的开发过程，它们与 WebPack 及其各种插件和加载器相关。这些将在后面更详细地解释，但现在值得注意它们的用途。

一旦你将此内容添加到 `package.json` 文件中，Visual Studio 2017 应该会自动开始恢复包的过程。Visual Studio 会监视此文件的更改，并在后台执行 NPM 恢复，因此许多包可能在你输入时就已经加载了（假设你没有等到最后才保存进度）。如果你认为包没有恢复，可以在解决方案资源管理器中右键单击 `package.json` 文件，然后选择“恢复包”选项。

如前面章节所述，通过 NPM 将“包”安装到解决方案中，会将所有必要的包文件和依赖项复制到项目根目录下一个名为 `node_modules` 的文件夹中。默认情况下，此文件夹及其内容在 Visual Studio 的解决方案资源管理器中是隐藏的。Visual Studio 2017 提供了在解决方案资源管理器中的 `Dependencies/npm` 节点下查看当前已安装的 NPM 包的功能。示例如图 9-5 所示。

## TypeScript 设置

配置项目以支持我们所需开发流程的下一步是向项目添加一个 `tsconfig.json` 文件，并使用它来指定我们希望 TypeScript 编译器在工作流中遵循的选项。

你可能在前一节中注意到，我们的 NPM 包文件中包含一个名为“TypeScript”的包。如前所述，我们不打算使用 Visual Studio 自带的 TypeScript 编译器，而是使用 NPM 下载特定版本的 TypeScript（2.1.4）。我们最终将使用 WebPack 在其打包和开发过程中使用这个 TypeScript 编译器。这个编译器仍然是官方的 TypeScript 编译器，但通过在我们的工作流中这样使用它，我们可以更好地控制在所有开发机器和构建服务器上具体使用哪个版本。

尽管我们使用 NPM 来获取 TypeScript 编译器，但它仍然依赖于一个 `tsconfig.json` 文件来读取其配置。我们需要在项目的根目录下添加一个以此命名的文件，并添加以下内容：

```json
{
"compilerOptions": {
"strictNullChecks": true,
"noImplicitAny": false,
"noEmitOnError": true,
"removeComments": false,
"sourceMap": true,
"target": "es5",
"module": "commonjs",
"jsx": "react"
},
"exclude": [
"node_modules",
"wwwroot"
],
"compileOnSave": false
}
```

这里包含的设置与我们之前在本书中使用的 `tsconfig.json` 文件有显著不同。我们添加了一个名为 `jsx` 的新设置，并将其值设为 `react`。我们将在本章中详细讨论 JSX 文件，但重要的是要注意 TypeScript 原生支持它们。

`compileOnSave` 设置已被设为 `false`。这会告诉 Visual Studio 在我们保存和编辑 TypeScript 文件时不要自动编译它们。相反，我们将依赖 WebPack 来监视更改，重新运行我们的开发工作流并更新浏览器。

## 初始项目文件夹

在我们深入使用 WebPack 设置开发流程之前，我们将先设置初始的项目文件夹结构。我们已创建的 ASP.NET Core 项目包含一个 `wwwroot` 文件夹，我们最终发布后的文件将存放在那里。对于我们将要构建的 React 解决方案，我们将在项目中创建一个名为 `src` 的新文件夹。此文件夹将作为我们所有客户端内容的根目录。在 `src` 文件夹内，你需要再创建三个文件夹：`app`、`images` 和 `css`。出于开发目的，我们所有的代码（即 TypeScript）和其他资源都将组织到这三个文件夹中。我们将配置 WebPack 来打包我们所需的一切，并将部署所需的文件移动到 `wwwroot` 文件夹中，这是我们的测试和生产环境所期望的位置。我们将在下一节中了解如何实现这一点。目前，只需注意这个组织结构，并在你的项目中创建好这些文件夹，如图 9-6 所示。

![A416920_1_En_9_Fig6_HTML.jpg](img/A416920_1_En_9_Fig6_HTML.jpg)

图 9-6. SpyStore React 实现的初始文件夹结构

随着我们的进展，我们还会添加一些额外的文件夹，但图 9-6 中显示的这些文件夹将作为我们大部分内容的根目录。

在我们继续使用 WebPack 设置开发工作流之前，我们需要向 `src` 文件夹添加一些初始文件。首先，直接在 `src` 文件夹内，添加一个名为 `index.html` 的新文件。这将是我们的解决方案中唯一的静态 HTML 文件，并且将作为提供给托管我们 React 内容的用户的文件。修改 `index.html` 文件的内容，使其与以下内容一致：

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>SpyStore - React</title>
</head>
<body>
    <div id="app"></div>
</body>
</html>
```

这个 HTML 文件尽可能简单。稍后我们将稍微修改此文件，以引用 SpyStore 界面所需的 CSS。

添加完 `index.html` 文件后，再在此项目的 `/src/app` 文件夹中添加另一个文件。此文件将命名为 `index.tsx`。正如我们将在本章剩余部分详细讨论的那样，`*.tsx` 扩展名表明此文件是一个 TypeScript JSX 文件。JSX 是 React 使用的一种特殊扩展，允许开发者轻松地将 HTML 直接混合到他们的 JavaScript 中。我们稍后会对此进行更多解释，但现在，请使用 Visual Studio 中的“添加新文件”对话框，将一个新的 `index.tsx` 文件添加到项目的 `/src/app` 文件夹中，如图 9-7 所示。

![A416920_1_En_9_Fig7_HTML.jpg](img/A416920_1_En_9_Fig7_HTML.jpg)

图 9-7. 向项目添加一个新的 TypeScript JSX 文件

将 `index.tsx` 文件添加到项目后，打开它并添加以下代码（这是临时的，在我们深入 React 实现的具体细节时将被替换）：

```tsx
import * as React from "react";
import * as ReactDOM from "react-dom";
ReactDOM.render((
<div>Hello World</div>
), document.getElementById('app'));
```

你可能会注意到此示例中有一个不寻常的语法。我们将 `"Hello World"` 这些词直接包裹在 `<div>` 标签中，没有引号，并且直接放在 JavaScript 文件中。这是正确的语法，我们将在本章后面详细讨论。现在，先接受它。

添加完 `index.tsx` 文件后，我们需要收集先前 SpyStore 实现中使用的样式和图像，以便我们的 React 解决方案可以模仿相同的观感。这些资源需要复制到我们自己的项目结构中，而各个 SpyStore 组件的标记将在稍后作为我们 React 组件树的一部分进行开发。

我们需要的资源可以从上一章的 `SpyStore.Angular` 解决方案中复制，或者可以在本书提供的源代码中的 `SpyStore.React.Initial` 解决方案中找到。它们包括图像和字体，以及 `SpyStore-bootstrap.css` 文件，该文件包含我们界面所需的所有 CSS 样式。

添加完这些文件后，你的解决方案结构应如图 9-8 所示。

![A416920_1_En_9_Fig8_HTML.jpg](img/A416920_1_En_9_Fig8_HTML.jpg)

图 9-8. 包含核心 UI 文件的初始项目结构

请注意，在图 9-8 中，一个名为 `config` 的文件夹中有几个 JavaScript 文件。这些文件与我们接下来要讨论的 WebPack 配置有关。它们将在讨论过程中被添加到你的项目中。

## WebPack

设置项目的下一步是配置 WebPack 基础设施，以执行我们实现顺畅开发和部署流程所需的任务。使用 WebPack 并非 React 项目所特有。WebPack 已被大量采用于使用其他框架（如 Angular 和 Aurelia）的项目中。任何通过模块系统（如 CommonJS，我们稍后将演示和讨论）声明依赖关系的前端 JavaScript 框架都可以利用 WebPack。

在之前的 AngularJS 章节中，我们使用了一个 Gulp 脚本，有选择地将资源从各个目录复制到 `wwwroot` 文件夹中，ASP.NET Core 基础设施会从该文件夹向客户端提供文件。在开发大型 JavaScript 应用程序时，许多开发者使用 Grunt、Gulp 或 Bower 等工具来自动化开发过程中的关键任务。这些任务范围从简单地复制文件到压缩 JavaScript 文件、强制执行标准、编译（或转译）代码，或者你在 JavaScript 构建或调试周期中可能需要自动化的任何其他低级任务。WebPack 是执行这些任务的另一个选择，并且提供了其他工具难以实现的许多好处。

在我们深入探讨 WebPack 是什么以及我们如何在当前项目中配置它之前，有必要再次重申，使用 WebPack 还是使用其他提到的工具，是一个选择问题。我曾与一些团队合作过，他们使用 Grunt 或 Gulp 实现了非常高效的构建周期，从未考虑过像 WebPack 这样的替代方案。我也见过一些团队使用 WebPack，但流程设计不佳或效率低下。与比较本书中介绍的各种 Web 框架一样，你也应该评估各种选项，以便为你的 Web 资源开发一个高效的构建周期。为此，我们将在本章中实现 WebPack。

# WebPack 简介

首先，简单介绍一下 WebPack 是什么以及不是什么。WebPack 是一个“模块打包器”，专门为通过开发流水线高效管理 JavaScript 资源而设计和编写。虽然前面提到的其他一些工具是由大型插件库支持的、更通用的“任务运行器”，但 WebPack 的使命是高效扫描和打包 JavaScript 资源，使其通过一系列加载器和插件。这些工具大多可以移动文件、压缩 JavaScript 或将 SASS 文件编译为 CSS。WebPack 也能执行这些任务。但它真正的闪光点在于，能将你的模块化 JavaScript 应用程序优化为一小组输出包，其中仅包含执行所必需的依赖项。这一能力在使用 React 的项目中与使用 Angular 或 Aurelia 的项目中同样宝贵。

WebPack 是一个通过 `NPM` 下载到项目中的开发工具。我们在前面的章节中看到，许多初始的 `NPM` 开发依赖项都与 WebPack 相关。一旦通过 `NPM` 安装了 WebPack 以及任何额外的加载器或插件，你就可以直接从命令行执行 WebPack。你可以直接从命令行执行大多数 WebPack 任务，但对于大多数复杂用途（包括本章的设置），你需要设置一个或多个 WebPack 使用的配置文件。WebPack 配置文件只是指定 WebPack 流水线配置的 JavaScript 文件。对于我们的项目，我们将在项目根目录下创建一个名为 `config` 的新文件夹。在这个 `config` 文件夹中，我们将添加两个新的 JavaScript 文件：`webpack.dev.js` 和 `webpack.prod.js`。这可以在图 9-9 的截图中看到。

![A416920_1_En_9_Fig9_HTML.jpg](img/A416920_1_En_9_Fig9_HTML.jpg)

图 9-9. 添加到项目中的 WebPack 配置文件

请注意，这些文件的名称是任意的，因为我们将把具体的文件名传递给 WebPack 命令行工具。你的项目可能需要两个以上的不同配置，并且也可以（而且很容易）拥有第三个文件，其中包含生产环境和开发环境设置之间通用的任何配置。出于本章的目的，我们不会演示如何共享配置，而只是复制生产环境和开发环境之间的任何通用设置。

## WebPack 配置文件

关于 WebPack 配置文件，首先要了解的是，它是一个有效的 JavaScript 文件，通过用 JavaScript 编写的 JavaScript `Node` 模块导出其配置。这与一些其他工具的做法截然不同，但一旦你习惯了，你会发现它非常直接，而且你的大部分 WebPack 配置设置很可能只是从项目到项目复制非常相似的文件。同样重要的是要注意，每次运行 WebPack 命令行并指定一个特定的配置文件时，该配置文件中的代码都会被执行。这意味着你可以根据需要，使用其他实用程序库或将信息记录到控制台。这是一个强大的功能，我们将在自己的配置文件中加以利用。

接下来，让我们看一个非常基础的 WebPack 配置文件的开始部分。这段代码将使用 `Node` 自带的 `path` 包（我们通过 `NPM` 使用它）来帮助我们清晰地构建指向项目各个关键文件夹的相对路径。这样做是为了简化我们剩余的代码，并便于在控制台中查看我们的路径是否正确。我们的 WebPack 配置中与构建相对路径相关的部分包含以下内容：

```javascript
const path = require('path');
const webpack = require('webpack');
var paths = {
root: path.resolve(__dirname, ".."),
src: path.resolve(__dirname, "..", "src"),
css: path.resolve(__dirname, "..", "src", "css"),
images: path.resolve(__dirname, "..", "src", "images"),
app: path.resolve(__dirname, "..", "src", "app"),
output: path.resolve(__dirname, "..", "wwwroot"),
scripts: path.resolve(__dirname, "..", "wwwroot", "scripts")
};
```

构建一个包含一些路径属性的小型实用对象将简化后续工作。请注意，此代码中生成的所有路径都是相对于 WebPack 配置文件的位置的。正是出于这个原因，我们使用 `path.resolve` 来向上返回一级目录（通过 `..`）。

现在我们有了轻松找到项目中内容路径位置的方法，我们将开始添加代码来配置 WebPack 本身。网上和书籍中有许多优秀的参考资料，提供了 WebPack 如何运作的完整细节。出于本章的目的，我们将提供两个预先写好的配置文件，并简要讨论各个部分及其用途。它们可以“按原样”使用，但我鼓励所有希望用 WebPack 做更多事情的读者进行研究，并为所提供的基本构建过程添加更多功能。外面有一个庞大的 WebPack 社区和数十个优秀的插件及工具，它们可以极大地有益于你的项目。

## 生产环境配置

让我们先看看“生产环境”WebPack 配置文件的内容。当我们说它是“生产环境”时，意味着它的工作是运行所有必要的构建步骤，并在 ASP.NET Core 项目的 `wwwroot` 文件夹中生成必要的输出文件和结构。这些步骤将在部署到远程环境之前执行，或者作为持续集成构建的一部分执行。我们生产环境 WebPack 配置文件的完整代码如下。此代码可以在 `SpyStore.React.Initial` 项目的 `config` 文件夹中找到。它的名称是 `webpack.prod.js`。

```javascript
const path = require('path');
const CopyWebpackPlugin = require('copy-webpack-plugin');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const webpack = require('webpack');
var paths = {
root: path.resolve(__dirname, ".."),
src: path.resolve(__dirname, "..", "src"),
css: path.resolve(__dirname, "..", "src", "css"),
images: path.resolve(__dirname, "..", "src", "images"),
app: path.resolve(__dirname, "..", "src", "app"),
output: path.resolve(__dirname, "..", "wwwroot"),
scripts: path.resolve(__dirname, "..", "wwwroot", "scripts")
};
console.log("Src: " + paths.src);
console.log("Out: " + paths.output);
module.exports = {
entry: paths.app + "/index.tsx",
output: {
filename: "bundle.js",
path: paths.scripts
},
resolve: {
extensions: [".ts", ".tsx", ".js"]
},
module: {
loaders: [
// 所有扩展名为 '.ts' 或 '.tsx' 的文件将由 'awesome-typescript-loader' 处理。
{ test: /\.tsx?$/, loader: "awesome-typescript-loader" }
]
},
plugins: [
new CopyWebpackPlugin([{ from: paths.css, to: path.resolve(paths.output, 'css') }]),
new CopyWebpackPlugin([{ from: paths.images, to: path.resolve(paths.output, 'images') }]),
new HtmlWebpackPlugin({
template: path.resolve(paths.src, 'index.html'),
output: path.resolve(paths.output, 'index.html')
}),
new webpack.NoErrorsPlugin(),
new webpack.optimize.UglifyJsPlugin(),
]
};
```

我们来讨论一下这个文件的一些关键方面。

## Webpack 配置文件解析

首先，文件顶部声明的常量使用 `require` 函数来解析其他模块的内容。当我们调用 `require('webpack')` 时，`'webpack'` 模块的解析过程足够智能，能够查找 `node_modules` 文件夹并找到正确的资源。我们在文件顶部 `require` 的模块，要么是 Node 自带的（例如 `path`），要么是我们之前在 NPM 包配置中包含的、并且应该已经下载到 `node_modules` 文件夹中的模块。我们只需通过将它们“导入”到一个可访问的变量中，就能在 WebPack 配置中使用它们。

下一段代码负责将我们的路径生成一个名为 `paths` 的清晰结构。这个结构将在配置的其余部分被使用。请注意，我们通过调用 `console.log` 将两个主要路径输出到控制台。当执行这个 WebPack 脚本时，这能让您直观地确认文件是否被放到了正确的位置。

下一个主要（也是最令人困惑的）部分是 WebPack 配置本身。在 WebPack 配置中，您会看到几个关键部分，我们将在其中指定设置、路径或称为插件（`plugins`）或加载器（`loaders`）的特定项目（这些术语在 WebPack 世界中至关重要）。

### 入口点

首先，WebPack 需要知道您的应用程序从何处“启动”。它称之为“入口点”。可能有一个文件启动一切，也可能有许多独立的文件。WebPack 可以支持您能想到的大多数配置。在我们的 SpyStore 实现中，我们之前创建的 `/src/app/index.tsx` 文件将是我们的单一“入口点”。所有其他需要运行的屏幕和功能，都可以通过查看该文件、找出它的依赖项，然后找出这些文件的依赖项，依此类推。这是 WebPack 最关键的功能，我们稍后将进一步讨论并演示。

### 输出

WebPack 需要的下一个重要配置信息是您希望它生成的“输出”写入到哪里。它接收您的输入（例如，我们的 `index.tsx`），遍历它们的所有依赖项，通过一个定义的管道运行所有内容以执行任务，并将生成的“包”写入我们指定的一个或多个位置。在生产配置中，我们指定文件夹 `/scripts/bundle.js` 作为我们希望结果写入的位置。这是通过以下代码完成的：

```javascript
output: {
  filename: "bundle.js",
  path: paths.scripts
},
```

请注意，输出最终将位于我们的 `wwwroot/scripts/bundle.js` 文件夹中。

### 加载器

接下来，我们需要指定当 WebPack 找到文件时，我们希望使用哪些加载器来处理这些文件。加载器是 WebPack 生态系统的核心部分，有许多可用的加载器来执行各种任务。在使用 WebPack 加载器时，我们必须首先告诉 WebPack 哪些文件类型需要被加载器处理。这是通过以下代码完成的：

```javascript
resolve: {
  extensions: [".ts", ".tsx", ".js"]
},
```

`resolve` 部分只是提供了一个文件扩展名列表，WebPack 将使用它来确定一个文件是否应由任何加载器处理。正如您将看到的，各个加载器可以指定它们具体需要处理哪些文件。`resolve` 部分应该包含您已为其指定了至少一个加载器的所有文件类型的扩展名。通过以下代码，我们只指定了一个加载器：

```javascript
module: {
  loaders: [
    // 所有扩展名为 '.ts' 或 '.tsx' 的文件都将由 'awesome-typescript-loader' 处理。
    { test: /\.tsx?$/, loader: "awesome-typescript-loader" }
  ]
},
```

当我们将加载器添加到集合中时，我们指定了一个正则表达式的“测试”，该测试针对每个已解析的文件类型运行，以查看此加载器是否应处理该文件。我们生产配置文件中的这个单一加载器测试 `ts` 或 `tsx` 文件类型。这指定了我们的加载器应处理它解析到的任何 TypeScript 文件。它不会用于任何其他文件类型。我们为加载器指定的下一个参数是其名称。我们使用的加载器叫做 `awesome-typescript-loader`，该名称直接关联到之前加载的某个 NPM 模块。这些加载器名称将通过 `node_modules` 文件夹被找到并解析。

那么 `awesome-typescript-loader` 是做什么的呢？它使用 TypeScript 编译器来高效地编译我们所有的 TypeScript 文件（包括那些带有我们稍后将讨论的 TSX 扩展名的文件）。作为 WebPack 加载过程的一部分，TypeScript 文件的内容被传入此加载器，编译（或转译）后的 JavaScript 从另一端返回。有关此插件的更多信息，请参见：[`https://github.com/s-panferov/awesome-typescript-loader`](https://github.com/s-panferov/awesome-typescript-loader)。

### 插件

我们当前生产 WebPack 配置的最后一部分是 `plugins` 部分。在这里，我们指定希望在加载器处理完所有文件后运行的任何 WebPack 插件。我们的插件部分包含以下内容：

```javascript
plugins: [
  new CopyWebpackPlugin([{ from: paths.css, to: path.resolve(paths.output, 'css') }]),
  new CopyWebpackPlugin([{ from: paths.images, to: path.resolve(paths.output, 'images') }]),
  new HtmlWebpackPlugin({
    template: path.resolve(paths.src, 'index.html'),
    output: path.resolve(paths.output, 'index.html')
  }),
  new webpack.optimize.UglifyJsPlugin(),
]
```

在这里，我们实例化并配置了几个预定义的插件来执行各种任务。前两个插件是 `CopyWebpackPlugin` 类型（我们在配置文件顶部附近解析了它）。这个插件通常用于复制文件。我们在这里使用它将所有内容从 `/src/css` 文件夹移动到 `/wwwroot/css` 文件夹。我们同样将图片从 `/src/images` 移动到 `/wwwroot/images`。

我们指定的下一个插件叫做 `HtmlWebpackPlugin`。这个插件非常酷，但乍一看有点令人困惑。这个插件接收我们的 `index.html` 文件（当前位于 `/src` 文件夹中，内容为空）的路径。它指定了一个输出位置 `/wwwroot/index.html`。人们最初可能会认为这个插件的工作就是复制该文件（它确实复制了）。使这个插件独特的是，它不仅将 `index.html` 复制到输出文件夹，还在 `<body>` 标签的底部为所有 WebPack 输出注入 HTML 脚本标签。使用我们指定的配置设置，在将 `index.html` 保存到其输出目录之前，会向其中注入以下标签：

```html
<script type="text/javascript" src="bundle.js"></script>
```

如果我们指定了多个输出包，那么多个脚本标签将被放入我们的 `index.html` 文件中。这一步非常方便，因为我们不再需要手动跟踪我们自己的根 HTML 文件中所有引用的包文件。在这样一个简单的例子中，可能很难看出这一步的好处，但在更大、更复杂的项目中，这绝对是一个优势。

我们指定的最后一个插件是 `UglifyJsPlugin`。这个插件直接与 WebPack 打包在一起。这个插件执行最后一步：移除注释并压缩所有 JavaScript。在生产发布配置文件中，这是一个很好的步骤，但在开发过程中使用的 WebPack 脚本中，您可能不会使用这个插件（因为它会使调试复杂化）。

## 更多可能性

还有许多其他有用的 WebPack 插件和加载器，我们在本书中有意不使用它们，但您可能希望利用它们。您可以使用 WebPack 插件和加载器来做诸如以下事情：

*   将 SASS 文件编译为 CSS，并将 CSS 打包到一个文件中
*   运行诸如 TSLint 或 JSLint 之类的代码检查工具，以帮助强制执行我们的编码标准
*   对 CSS 和 JavaScript 文件进行 GZip 压缩，以加快下载速度
*   从所有生产环境的 JavaScript 中移除对诸如 `log` 等函数的任意调用

这些只是 WebPack 生态系统中可用插件强大功能的几个例子。随着我们在不同项目之间切换并发现更方便的 WebPack 工具，我们不断改进通用的配置设置，并优化我们的开发流程。

## 运行配置

现在，我们已经简要讨论了 `config/webpack.prod.js` 文件中指定的各种选项，接下来让我们看看它的实际运行效果。首先，请确保该文件存在于你的项目中，并且其内容与我们之前指定的内容一致。如果你不想经历大量输入的麻烦，可以随意从本章提供的代码中获取该文件的内容。下一步是打开一个命令行控制台，并导航到项目的根目录。在本章中，我们会频繁使用命令行控制台，因此手边常备一个会很方便。导航到项目根目录后，执行以下命令：

```bash
npm run build
```

# Webpack 配置与使用

## 生产环境配置

执行以下命令来运行 Webpack 并指定生产环境配置文件：

```
webpack --config config\webpack.prod.js --progress --profile
```

这行代码从命令行执行 Webpack，并指定了我们的配置文件。最后两个参数只是告诉工具在控制台输出时更详细一些，并为各个步骤提供一些时间信息。这些参数并非必需，但如果你是该工具的新手，它们会有些用处。

如果在执行 Webpack 配置文件期间发生任何错误，你需要相应地排查配置文件中的问题。错误会以亮红色输出到控制台，以便它们能够突出显示。

如果你足够幸运，第一次就能让一切顺利运行（即没有错误），那么你应该能够导航到 ASP.NET Core 项目的 `wwwroot` 文件夹，并看到类似图 9-10 所示的内容。

![A416920_1_En_9_Fig10_HTML.jpg](img/A416920_1_En_9_Fig10_HTML.jpg)

图 9-10. Webpack 在 `wwwroot` 文件夹中生成的内容

如果你打开 `index.html` 文件，你会看到来自 `src` 文件夹版本的原始内容，并额外添加了一个 `<script>` 标签来引用 `/scripts/bundle.js` 文件。如果你打开 `bundle.js` 文件，你会看到一行很长的 JavaScript 代码。这个单一文件包含了我们的代码（目前仅包含我们放在 `src/app/index.tsx` 中的内容）以及所有依赖项。由于我们到目前为止包含的几行代码引用了 React 组件（即 `react` 和 `react-dom`），这些库（来自 `node_modules`）也被解析并包含在输出包中。在我的系统上，`bundle.js` 文件大小为 214KB，包含了我的应用运行所需的一切（包括 React）。如果我向应用程序添加另一个 TypeScript 文件，并从当前入口点（`index.tsx`）引用它，然后重新运行 Webpack 命令行，新文件将自动被找到并包含进来。

在当前配置文件中，我们生成一个单一的输出文件（`bundle.js`），它将包含我们所有的代码以及所有来自第三方库的引用代码。这对某些人来说可能看起来不寻常，而且这种设置并不适合所有应用程序。我们现在为了简单起见使用它，但在更健壮的应用程序中，通常更倾向于拥有少量几个输出包。我们经常将我们自己的代码打包到一个输出文件中，而将像 React 或 Angular 这样的第三方库打包到它们自己的包中。由于这些库的变更频率低于我们自己的代码，即使我们自己的代码发生更改，它们也能保留在客户端浏览器缓存中。

## 开发环境配置

现在我们已经完成了生产环境的 Webpack 配置文件，我们将把相同的配置复制到我们的开发配置文件中，并对其进行修改以适应略有不同的流程。我们创建了开发配置文件 `/config/webpack.dev.js`。现在，将 `/config/webpack.prod.js` 文件的内容复制到 `/config/webpack.dev.js` 文件中。

接下来，我们需要在开发配置文件的顶部添加另一个插件。你可以通过添加这行代码来实现：

```javascript
const OpenBrowserPlugin = require('open-browser-webpack-plugin');
```

这是我们已经通过 NPM 下载的另一个插件。稍后将使用它来打开一个网页浏览器。

接下来，我们将向配置中添加一些新内容，这些内容专门用于开发流程。如前所述，我们需要移除指示 `UglifyJsPlugin` 的那一行。然后，我们需要在插件栈中添加两个新的 Webpack 插件，如粗体行所示：

```javascript
plugins: [
    new CopyWebpackPlugin([{ from: paths.css, to: path.resolve(paths.output, 'css') }]),
    new CopyWebpackPlugin([{ from: paths.images, to: path.resolve(paths.output, 'images') }]),
    new HtmlWebpackPlugin({
        template: path.resolve(paths.src, 'index.html'),
        output: path.resolve(paths.output, 'index.html')
    }),
    new webpack.NoEmitOnErrorsPlugin(),
    new OpenBrowserPlugin({ url: 'http://localhost:3001/' })
],
```

接下来，我们需要在模块的根级别添加几个名为 `devServer` 的新部分。这些部分应该放在与 `entry`、`output` 或 `plugins` 相同的层级（确保不要将这些部分嵌套在其他部分中）。这些部分的内容如下：

```javascript
devtool: "source-map",
devServer: {
    host: '0.0.0.0',
    port: 3001,
    historyApiFallback: true,
    stats: 'minimal'
}
```

与生产配置相比，开发配置更改的关键目的是在开发过程中利用 Webpack 的管道。为了简化这一过程，我们将使用另一个已经加载的 Node 模块，名为 `webpack-dev-server`。我们刚刚添加到开发配置中的一些配置选项就是专门针对这个环境的。要查看此过程的实际效果，请转到项目根目录的命令行并执行以下命令：

```
webpack-dev-server --config config/webpack.dev.js --progress --profile --watch --content-base src/
```

# WebPack 开发服务器使用指南

如果一切按计划进行，你应该会看到 WebPack 打包你的资源并执行你的插件的控制台输出（就像你在生产配置中看到的那样）。在该过程结束时，`webpack-dev-server` 应该会打开一个浏览器，你应该会看到一个包含 `"Hello World"` 字样的页面。这里涉及很多活动部件，因此，如果你没有看到这些结果或遇到错误，可能需要进行一些故障排除。

此命令告诉 WebPack 执行配置文件中指定的任务（`webpack.dev.js`），并且由于我们最近在配置文件中添加了 `devServer` 配置设置，它将在内存中启动一个 Node Web 服务器，并在内存中托管所有生成的资源，URL 为 `localhost:3001`（正如我们在配置中指定的那样）。我们在命令行中指定的最后两个参数（`--watch –content-base src/`）告诉工具保持打开状态，并监视我们项目中 `/src` 文件夹下的所有文件。如果它检测到任何文件发生更改，它将重新执行整个 WebPack 开发流程并刷新浏览器。这意味着我们可以编辑我们的 TypeScript 代码以及 `/src` 文件夹下的所有其他资源，并非常快速地看到浏览器中反映的所有更改。我们甚至可以充分利用现代浏览器（如 Chrome）的完整 TypeScript 调试功能。如果 WebPack 进程因任何原因失败（例如 TypeScript 代码中的错误），我们将在控制台中看到错误输出（以红色显示），并且当前浏览器不会刷新。

以下是关于使用 WebPack 开发 Web 服务器编写和调试代码时需要注意的一些重要事项。

## 注意事项

*   首先，此过程中没有任何文件写入磁盘。整个 WebPack 过程都在内存中运行，文件也托管在内存中，并附加到 Node Web 服务器上作为静态文件提供。这意味着你无法在磁盘上实际找到任何这些文件。如果你使用 WebPack 命令行执行 `/config/webpack.prod.js` 配置文件，你会看到在 `/wwwroot` 文件夹中生成了物理文件。而 `/config/webpack.dev.js` 文件则被配置为由开发服务器在内存中生成。

*   其次，当使用 Chrome 等浏览器在浏览器中调试你的 TypeScript 代码时（如第 7 章所述），你会在 Chrome 的 Sources 选项卡下的 `webpack` 节点中找到所有打包后的 TypeScript 文件，如图 9-11 所示。

![A416920_1_En_9_Fig11_HTML.jpg](img/A416920_1_En_9_Fig11_HTML.jpg)

图 9-11. 在 Chrome 中使用 WebPack 调试 TypeScript

我们开发配置中的设置告诉 WebPack 不要压缩任何输出，并包含 TypeScript 及其对应的 JavaScript 映射文件。展开 Chrome 中的 `webpack://` 节点并导航到 `./src/app` 文件夹，我们就可以看到单个 TypeScript 文件。在这里，我们可以设置断点并进行相应的调试。这一切都能与 WebPack 构建过程无缝协作，在 Visual Studio 2017（或任何其他编辑器或 IDE）中编辑 `/src` 文件夹下的任何文件，都会导致该过程重新运行，并将所有资源重新附加到你的浏览器。唯一的要求是保持命令行窗口打开，并已执行了 `webpack-dev-server` 命令。

## 简化命令行

在处理复杂命令行语句以确保开发流程顺畅时，通常最好尽可能简化事情。对于我们的项目，我们利用了 NPM 的 `packages.json` 文件中的 scripts 部分。我们在 `package.json` 文件中添加了如下部分：

```json
"scripts": {
    "dev": "webpack-dev-server --config config/webpack.dev.js --progress --profile --watch --content-base src/",
    "pack:dev": "webpack --config config/webpack.dev.js --progress --profile",
    "pack:release": "webpack --config config/webpack.prod.js --progress --profile",
    "publish": "npm prune && npm install && npm run pack:release",
    "start": "npm run dev"
}
```

添加完此部分后，我们可以通过从项目根目录执行以下命令来运行这些脚本：

```bash
npm start         # 执行 webpack-dev-server 进程并打开浏览器，以便我们进行开发
npm run publish   # 执行 webpack.prod.js 配置文件，并将所有内容生成到 /wwwroot 文件夹中
```

# React 简介

既然我们已经建立了一个健壮的开发周期，我们可以继续学习 React 的核心概念，并使用 React 实现 SpyStore 界面。

首先，重要的是要注意 React 非常专注于成为一个用于开发用户界面的框架。因此，在许多方面，React 在核心服务方面比 Angular 少得多。React 不包含任何原生的依赖注入方式，没有模块的概念，也没有用于模块等事物的核心服务。React 主要专注于通过组合一系列“组件”来构建健壮的用户界面。它还支持强大的路由基础设施。在这两个领域内，React 的功能与 Angular 的功能有所重叠。除了基于组件的界面和路由之外，使用 React 的开发人员需要借助外部库来替换 Angular 开发人员可能从核心 Angular 库中获得的一些功能。这种需求既不好也不坏，而是 Facebook 的 React 团队做出的设计决策。他们专注于一个健壮的库，以出色地完成一件事，并有意识地决定不包含任何超出实现这些目标所需的内容。另一方面，Google 的 Angular 团队决定包含一个更具主见性的框架和一组服务，以解决更广泛的架构难题，并鼓励（并且在某些方面强制）一种更明确的实现模式。

## 组件

React 的核心概念之一是“组件”。React 中的组件与 ES6 中指定的组件基础设施很好地契合。React 中的组件概念类似于 Angular 或其他 Web 框架中的组件。

一个组件通常是一个 HTML 视图或 HTML 视图的一部分。它可以是一个完整的屏幕，也可以简单到像表格中的一行。任何规模的 React 应用程序实际上都是一系列包含其他组件的组件。“根”级组件可以被视为你的“页面”，而一个顶级组件可能由各种较小的组件构建而成。一个设计良好的 React 系统能够高效地利用组件来最大化复用，并将特定于屏幕某个区域的功能隔离到更小的组件中。像页眉、导航菜单和页脚这样的东西传统上会被分离到它们自己的组件中。

在 React 中构建组件，只需创建一个继承自（或在 TypeScript 中“扩展”）基础类 `React.Component` 的类即可。由于我们已将 `@types/react` 包含在 NPM 模块列表中，大多数现代 TypeScript 开发环境都会为原生 React 类提供完整的 IntelliSense。以下示例演示了一个名为 `App` 的非常简单的 React 组件（假设位于 `app.tsx` 文件中）。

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

请注意，`App` 组件继承自 `React.Component`，这将使我们能够访问一些实用的方法和属性。它包含一个名为 `render()` 的方法。`render()` 方法不接受任何参数，并且当前没有指定返回类型（这意味着会推断为 `any`）。

`render` 方法目前只有一行代码，用于返回一些标记。正如我们之前提到的，此示例中的标记直接放置在 JavaScript 函数内部。我们返回的不是像 `“<div>Hello World</div>”` 这样的字面字符串，而是将标记直接嵌入到 JavaScript 中。React 通过规定组件必须有一个返回组件想要渲染的元素的 `return` 方法来实现其目的。React 使用所谓的“虚拟 DOM”来构建其自身的 HTML 元素“内存中”表示。React 库包含许多用于构建其自身 DOM 层次结构表示的实用类和函数。`render` 方法可以重写为手动创建其单个元素，如下所示：

```javascript
render() {
  return React.createElement('div', null, `Hello World`);
}
```

这段代码使用了 React 库的一个通用实用函数（`createElement`）来实例化一个新的 React 虚拟元素实例。React 渲染引擎知道将此元素渲染为一个包含字符串 `'Hello World'` 的 `<div>` 标签。这并不复杂，但可以想象，通过嵌套多次调用 `createElement` 来构建复杂的 HTML 用户界面将极其耗时、容易出错且效率低下。因此，React 开发者提出了一种名为 JSX 的新文件类型。JSX 文件只是普通的 JavaScript，通过预处理器运行，该预处理器会将任何原生标签转换为对应的 `React.createElement` 调用。实际情况比这稍微复杂一些，但也差不多。我们在开发环境设置中简要使用过的 TSX 扩展名只是 JSX 的 TypeScript 变体。这表明将发生相同的标签预处理，并且应使用 TypeScript 编译器将结果文件生成 JavaScript。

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

在这个小例子中很容易看出直接的相关性，但想象一下像我们将在 SpyStore 实现中开发的那样稍微复杂的 UI。与为创建 JavaScript 元素类而进行的一系列复杂 React 方法调用相比，直接在组件的 TypeScript 中表示我们的标记更易于管理和维护。

JSX 语法（尽管由于我们使用 TypeScript 而使用了 TSX 扩展名，但我们仍将这样称呼它）非常强大，但有一些你必须注意的特殊之处。

首先，React 组件的每个 `render` 方法必须返回包含单个根组件的标记。你可以通过将任何复杂内容包裹在 `<div>` 或 `<span>` 标签中来实现这一点。

其次，JSX 中的元素名称是区分大小写的。JSX 编译器假定它看到的所有小写元素都是 HTML 元素，并相应地将其逐字包装在 `React.createElement` 调用中。这对于标准 HTML 标记标签（如 `<div>`、`<span>` 等）非常有效。如果 JSX 处理器遇到大写名称的标签，它会假定这是一个变量或子组件。

让我们看看下面这个名为 `Greeting` 的简单 React 组件：

```tsx
import * as React from "react";

export class Greeting extends React.Component {
```

render() {
  return (
    <div>Hello { this.props.Name}!</div>
  )
}
```

这个组件与我们之前的简单示例非常相似，但在 JSX 标记中有一些不同的语法。我们稍后会讨论这一点。现在让我们考虑另一个（再次）名为 `App` 的 React 组件：

```javascript
import * as React from "react";
import { Greeting } from "./Greeting";

export class App extends React.Component {
  render() {
    return (
      <Greeting name="Kevin" />
    )
  }
}
```

在 `App` 组件中，我们看到包含了一个引用 `Greeting` 组件的 `import` 语句。然后，在 `App` 组件的 `render` 方法中，我们通过包含一个名为 `Greeting`（大小写很重要）的元素标签来引用 `Greeting` 组件。这个强大的概念允许 React 组件仅通过导入其他组件并将其作为标签包含来使用它们。请注意，`App` 不仅在其标记中使用了 `Greeting` 元素，还对该元素设置了一个名为 `name` 的属性。`Greeting` 组件可以通过其 `props` 对象（通过基类 `React.Component` 暴露）访问此属性。在 `Greeting` 组件的 `render` 中实现此操作的一种方式如下：

```javascript
render() {
  return (
    <div>Hello { this.props.Name}!</div>
  )
}
```

在 `render` 方法中，我们使用花括号语法将动态值注入到我们的标记树中。在这种情况下，输出将是 `"Hello Kevin"`。将属性从一个 React 组件传递到其子组件是一个强大的概念，我们稍后将更详细地讨论。

React 中使用的花括号语法在某些方面类似于 Angular 模板引擎中使用的语法（而在其他方面略有不同）。使用此语法，任何 JavaScript 表达式都可以作为 JSX 标记的一部分进行求值。当我们开始整合 SpyStore 的 React 实现时，我们将指出许多使用此语法的示例。

关于 React 中 JSX 语法的另一个关键点是，它并非 100% 的 HTML。由于 React 的设计是使用 JSX 将标记直接混合到 JavaScript 中，因此必须对两个世界中都存在的关键字做出某些让步。一个重要的例子是向标记添加 CSS 类名。在原始 HTML 中，你可以有一个像 `<div class="header">` 这样的元素。尝试将相同的标记添加到 JSX 文件会导致问题，因为 JavaScript 语言有一个名为 `class` 的关键字，其含义不同。因此，在你的 JSX 中，你需要使用属性 `className` 而不是 `class`。当 JSX 文件被解析为 JavaScript，然后最终在虚拟 DOM 和物理 DOM 元素保持同步时渲染为原始 HTML 元素时，它知道将 `className` 属性替换为 `class` 属性以与当前浏览器兼容。有许多 DOM 元素在 TSX/JSX 文件中无法使用与纯 HTML 相同的名称来表示（由于与 JavaScript 语言的命名冲突）。这些元素的完整列表可以在以下链接中找到：[`https://facebook.github.io/react/docs/dom-elements.html`](https://facebook.github.io/react/docs/dom-elements.html)。

如果在你的 JSX 标记（或任何有效的 TypeScript）中发现错误，WebPack 构建过程将失败，并且有关错误详情的说明将以红色输出在你的控制台窗口中。

启动 React 应用的**第一步**是添加一行代码，将你的第一个 React 组件直接渲染到 DOM 中。这通过调用 `ReactDOM.render` 来实现。该函数接受两个参数：你想要渲染的 React 组件，以及你想要替换的 DOM 元素。我们通过以下代码很早就实现了这一点：

```javascript
import * as React from "react";
import * as ReactDOM from "react-dom";

ReactDOM.render(
  <div>Hello World</div>,
  document.getElementById('app')
);
```

# React组件渲染与应用组织

在调用 `ReactDOM.render` 时，我们直接将 React 组件指定为 JSX 标记。`document.getElementById` 在 `index.html` 文件（我们应用中唯一的 HTML 文件，也是 UI 的根文件）中查找，并找到了 `<div id="app"/>` 元素，将其用作 React 项目的根元素。就这样，我们简单地将 JSX 标记渲染到了实际的 DOM 中。

对于那些熟悉 Angular 2（或已完成上一章示例）的人来说，你可能已经注意到 Angular 管理 UI 标记的方式与 React 管理标记的方式存在巨大差异。在 Angular 中，任何高级标记通常都与 Angular 组件分离，标记和组件类（由 Angular 识别的 `@component` 装饰器定义）被“绑定”在一起。这种 UI 与代码的分离在大多数 MVVM 或 MVC 框架中很常见，许多开发者更喜欢这种方式。而在 React 中，其设计决策是允许开发者将代码和标记紧密混合，以提高速度，并消除 Angular 为支持其分离（例如指令）而需要的许多其他元素。React 在许多场景下更轻量、更快速，因为它实现了更少的开销，并且只专注于一个极速的 UI 渲染引擎。我们还没有讨论 React 如何仅通过检测 React 组件管理的虚拟 DOM 中的变化来高效地更新物理 DOM。这是 React 的强项之一，也是我们在 SpyStore UI 整合过程中会指出的内容。

React 及其组件结构远不止于此，我们将在构建 SpyStore UI 时演示其中的许多概念。目前，对组件基础和 JSX 语法的概述应该足够了。

## 应用组织

在我们通过使用 React 实现 SpyStore UI 来进一步学习 React 之前，让我们先讨论一些关于如何组织 React 代码的早期决策。在本章前面，我们决定将所有自定义代码和其他 UI 资源组织在项目根目录下的 `/src` 文件夹中。在该 `/src` 文件夹中，我们创建了三个子文件夹：`/app`、`/css` 和 `/images`。SpyStore 应用的所有自定义 React 代码都将放在 `/app` 文件夹中。

在我们的项目 `/src/app` 文件夹中，我们将把 React 代码组织到三个独立的文件夹中：`components`、`services` 和 `models`。这种结构非常适合我们较小的应用，但一如既往，在组织你自己的生产解决方案时，思考在你的环境中什么最有效总是有益的。

为了为我们的 SpyStore 实现奠定基础，我们将在 `/src/app` 下创建三个文件夹，它们将包含以下内容：

*   **Components**：我们所有的 React 组件都将组织到这个文件夹中。如有必要，我们可以进一步将它们分组到子文件夹中，并附带相关文件，例如测试或特定于组件的 CSS 样式。
*   **Services**：此文件夹将包含我们在客户端应用程序中需要的任何工具类。在 SpyStore 示例中，这些主要是负责封装与 SpyStore API 交互的类。
*   **Models**：此文件夹将包含 TypeScript 类，这些类代表我们将在 TypeScript 应用程序其余部分中使用的实体模型。我们将向 SpyStore 服务发出 API 调用，结果将映射到这些模型类型，以为我们提供一定程度的强类型支持。

当我们向每个 `/src/app` 文件夹添加项目时，它们将被其他各种组件引用（或导入）和使用。我们在本章前面建立的 WebPack 构建和开发过程将自动拾取这些新文件，并将它们相应地打包到我们的输出中。我们不需要执行任何额外的配置步骤或以任何方式修改我们的开发过程。只需将文件添加到适当的位置，并根据需要使用这些文件。如果 WebPack 确定我们应用的某些方面依赖于这些文件，那么它们将在下一次刷新或发布时自动包含在内。

在我们进入 React 组件实现之前，接下来的两节将讨论我们的应用程序将使用的各种模型和服务的设置。

## 模型

如前所述，TypeScript 的一大优势是能够编写 JavaScript 应用程序，同时依赖类型安全的编译器来帮助强制执行编码标准并降低出错的可能性。仍然可以使用 TypeScript 并严重依赖无类型（即 `any`）对象，但我们会继续让自己面临各种错误和不良编码实践。因此，SpyStore React 实现将使用一组与 SpyStore API 返回类型匹配的 TypeScript 类。这将允许我们将 JSON API 结果转换为这些类，并确保我们其余的 TypeScript 代码相应地使用这些模型。如果我们拼错了属性名称，TypeScript 编译器会立即通知我们。这可能需要额外的工作，但我认为为了享受强类型模型的好处，这种开销是值得的。在我们的许多项目中，我们通过各种工具和 IDE 插件自动化了这个过程，这些插件可以从服务器端 C# 类文件自动生成相应的 TypeScript 类。这种工具的一个例子是名为 TypeWriter 的 Visual Studio 插件：[`https://frhagn.github.io/Typewriter/`](https://frhagn.github.io/Typewriter/)。

对于 SpyStore React 实现，所有模型都将手动编码。我们不会在此处包含每个模型的完整源代码，但它们都可以在与该章节相关的代码中找到。需要注意的是，我们为实现数据表示而创建的 TypeScript 类与 React 没有任何关系。我们将从 React 组件中大量使用这些模型，但 React 并不规定我们的数据如何表示。选择将 API 结果从 JSON 转换为模型类是我们为了简化应用程序而做出的决定，而不是因为 React 的要求。

基于我们对 SpyStore API 的了解，我们知道从 API 返回的每个模型都有一些共同的属性。为了简化我们的 TypeScript，我们可以在 `/src/app/models` 文件夹中添加一个名为 `baseModel.ts` 的文件。在此文件中，我们可以添加以下代码：

```typescript
export abstract class BaseModel {
    Id: number;
    TimeStamp: any;
}
```

`BaseModel` 类将作为我们其余强类型模型的基类，并使我们不必多次添加 `Id` 或 `TimeStamp` 属性。如果在此基级别添加任何其他共同的属性或功能可能有益，那么这就是它们所在的位置。

SpyStore UI 使用的主要模型之一是显示 SpyStore 目录中的产品。产品的相应 TypeScript 定义如下所示：

```typescript
import { BaseModel } from "./baseModel";

export class Product extends BaseModel {
    Description: string;
    ModelName: string;
    IsFeatured: boolean;
    ModelNumber: string;
    ProductImage: string;
    ProductImageLarge: string;
    UnitCost: number;
    CurrentPrice: number;
    UnitsInStock: number;
    CategoryId: number;
}
```

## 服务

请注意，`Product` 类继承自 `BaseModel` 类，然后对其进行扩展，以添加从 API 返回的与 `Product` 相关的所有属性。我们最终将执行一个简单的类型转换，将匿名 JSON 结果转换为 `Product` 类的实例。在我们的简单场景中，这是可行的，因为 `Product` 类仅包含属性，只要 JSON 属性与我们的类属性匹配，类型转换就能正常工作。如果我们需要 `Product` 类包含方法或函数，则需要调整 API 服务层，在设置属性值之前实例化新的 `Product` 实例，而不是执行简单的类型转换。这是必要的，因为需要使用 TypeScript 的 `new` 关键字来配置 JavaScript 对象的原型，并用必要的方法或函数对其进行扩展。

以下模型类遵循了与创建模型相同的模式：

*   `Cart`
*   `Category`
*   `Customer`
*   `Order`
*   `OrderDetails`

我们 SpyStore React 实现的其余部分将利用这些强类型模型类，无论是从服务器端 API 检索数据，还是需要操作本地数据。您可以在提供的源代码中查看每个模型类的最终实现。

本书前面的章节演示了通用数据访问代码以及各种用户界面实现所使用的 API 包装器的实现。本章中的 React 代码将利用相同的 API 端点来读写所有必要的数据。随着本章内容的深入，并开始使用接下来描述的服务来读取 SpyStore 数据，我们需要确保相应的 API 服务正在运行，并在正确的端口上监听。

对于 SpyStore 的 React 实现，我们将实现一组称为“服务”的 TypeScript 类，它们将作为 SpyStore API 的强类型“包装器”。在应用程序的其他区域使用这些服务类将简化我们对 API 的使用，并确保数据正确地序列化到 API 以及从 API 反序列化。所有服务类都将放置在我们项目的 `/src/app/services` 文件夹中，我们将为每个 API 端点（最终对应于第 3 章中开发的每个 ASP.NET API 控制器）提供一个服务包装器。

我们的每个 API 服务类都将继承自一个名为 `BaseService` 的简单抽象类。

```typescript
export abstract class BaseService {
    getRootUrl() {
        return "http://localhost:40001/api";
    }
}
```

这个简单的基类目前只提供了一个名为 `getRootUrl()` 的实用函数。该函数为派生类提供了获取 API 服务基础 URL 的方法。此配置数据可以集中在应用程序的其他位置，但就我们的目的而言，将其放在所有 API 服务的基类中是一种便捷的管理方式。

为了进行 API 调用，我们将使用 jQuery Ajax 工具。像 Angular 这样的框架提供了自己的原生类（HTTP）来执行 API 调用，但 React 只专注于 UI，其库中不提供此类功能。因此，如果您选择使用 React，则需要自行选择从浏览器代码与 JSON API 端点交互的方式。您很快就会看到，只需引用 jQuery 库并使用 jQuery 对象上的 Ajax 方法，您就可以访问一组非常强大的功能。还有其他库可以实现相同的功能，您可能需要研究哪种库最适合您的代码库。

值得注意的是，我们已经在 NPM 配置文件中将 jQuery 添加为依赖包，并且本章中我们将使用的 jQuery 的唯一功能是用于对 API 进行 Ajax 调用。React 将为我们提供渲染用户界面和操作 HTML 所需的所有功能。我们使用 jQuery 库仅仅是为了进行 HTTP 调用。

我们将演示的第一个“服务”是 `ProductService`。`ProductService` 的代码如下：

```typescript
import * as $ from "jquery";
import { BaseService } from "./baseService";
import { Product } from "../models/product";
import { Category } from "../models/category";

export class ProductService extends BaseService{
    getProducts(): JQueryPromise {
        return $.getJSON(this.getRootUrl() + "/product");
    }
    getFeaturedProducts(): JQueryPromise {
        return $.getJSON(this.getRootUrl() + "/product/featured");
    }
    getProduct(id: number | string): JQueryPromise {
        return $.getJSON(this.getRootUrl() + "/product/" + id);
    }
    getProductsForACategory(id: number | string): JQueryPromise {
        return $.getJSON(this.getRootUrl() + "/category/" + id + "/products");
    }
    getCategories(): JQueryPromise {
        return $.getJSON(this.getRootUrl() + "/category");
    }
    getCategory(id: number | string): JQueryPromise {
        return $.getJSON(this.getRootUrl() + "/category/" + id);
    }
    searchProducts(searchText: string): JQueryPromise {
        return $.getJSON(this.getRootUrl() + "/search/" + encodeURIComponent(searchText));
    }
}
```

让我们来看看这个服务实现。首先，有几个 `import` 语句值得回顾。

```typescript
import * as $ from "jquery";
import { BaseService } from "./baseService";
import { Product } from "../models/product";
import { Category } from "../models/category";
```

第一个 `import` 语句引用了 jQuery 库，并将其根模块别名为 `$`。这将使我们能够使用常用的 `$` 符号对 jQuery 进行强类型访问。如果此类恰好是 WebPack 在打包应用程序时扫描到的第一个引用 jQuery 的类，WebPack 会注意到 jQuery 现在是一个依赖项，并将其包含在所有生成的包中（它确实会这样做）。

接下来的三个 `import` 语句引用了我们在实现 `ProductService` 期间需要的类。如前所述，`BaseService` 将为此实现提供根 URL，并且是我们将派生的类。`Product` 和 `Category` 模型是 `Product` API 处理的特定数据类型。当调用 `Product` API 时，不同的端点要么返回 `Product` 或 `Category` 类型的数据，要么接受这些类型的数据。正如您可能从 `ProductService` 实现中注意到的，对此 API 的每次调用都是 HTTP GET（或读取），因此不同的调用会返回一个或多个 `Product` 或 `Category` 对象。

让我们看一下 `ProductService` 类的一个方法：

```typescript
getProducts(): JQueryPromise {
    return $.getJSON(this.getRootUrl() + "/product");
}
```

该方法封装了对 SpyStore API 的调用，用于获取所有产品的列表。该方法返回一个 `JQueryPromise<Product[]>` 类型的结果。此返回类型表明数据本身不会直接返回，而是返回一个“Promise”（承诺）。在处理 API 调用等异步操作时，Promise 的概念非常常见。本章不会深入探讨 Promise 的概念，但会大量使用它们。

在此之前，让我们继续查看 `getProducts` 代码。该方法的主体仅包含一行代码。对 jQuery 的 `getJSON` 方法的调用接受一个参数：执行 HTTP `Get` 请求的 URL。使用从基类获取的根 URL，并附加字符串 `'/product'`，我们可以构建指向所需端点的完整 URL。对此 URL 执行 `Get` 请求将返回一个 JSON 结果，其中包含代表产品列表的数据数组。`getJSON` 调用本身并不直接返回 JSON，而是返回一个 Promise，该 Promise 在 HTTP 调用完成后，将返回请求的数据，或者引发错误（如果某些情况未按预期发生）。jQuery 的 TypeScript 类型信息暴露了一个通用的 jQuery Promise 类，我们可以利用它来利用 Promise 的概念，同时保持最终结果的强类型。

让我们通过以下示例来看看消费者如何使用上述代码：

```javascript
var prodService = new ProductService();

prodService.getProducts().then(data => {

// 成功时

this.products = data;

},err => {

// 错误时

console.log(err);

},

() => {

// 最终执行

});
```

这段代码演示了对 `getProducts` 的简单调用，以及它如何利用 Promise 为调用者提供响应成功 API 调用或处理任何可能错误的方法。`getProducts` 返回的 Promise 暴露了一个名为 `then` 的方法，该方法接受多个函数作为其参数。第一个参数是在 Promise 成功完成时调用的函数。此函数有一个参数，其数据类型与最终结果期望的一致（在我们的例子中是 `Product` 类的数组）。第二个函数在发生错误时被调用，并传递一个包含错误信息的对象。传递给 `then` 的最后一个（可选）函数可以被视为一个最终执行的代码块，并在成功或错误时执行。此函数不接受任何参数。在前面的示例中，我们指定了所有三个函数，并演示了如何在成功的 API 调用后保留数据，以及如何在发生错误时将错误记录到控制台。

Promise 的概念远不止于此，但为了在我们的 API 服务层中使用它们，前面的讨论应该足以让你理解我们将在本章剩余部分中如何在 SpyStore 实现中使用它们。

回顾 `ProductService` 方法的其余部分，我们会发现它们都是对 jQuery 的 `getJSON` 方法的非常简单的调用。每个 API 调用都需要了解 API 本身的具体实现细节。这包括固有地了解每个调用的 URL 结构以及发送到 API 或从 API 返回的数据结构。

以下用于获取给定类别所有产品的 API 包装器演示了向 API 本身传递数据的一种方式：

```typescript
getProductsForACategory(id: number | string): JQueryPromise {

return $.getJSON(this.getRootUrl() + "/category/" + id + "/products");

}
```

在这段代码中，包装器方法接受一个名为 `id` 的参数（可以是数字或字符串）。在构建获取数据所需的 URL 时，会使用此值。

并非每个 API 调用都是 HTTP `Get`，jQuery 对象轻松支持所有必要的 HTTP 动词，例如 `Get`、`Put`、`Post` 和 `Delete`。以下示例演示了如何使用 `Post` 将复杂对象发送到 API 端点：

```typescript
addToCart(userId: number, productId: number, quantity: number): JQueryPromise {

var cartRecord = new ShoppingCartRecord();

cartRecord.CustomerId = userId;

cartRecord.ProductId = productId;

cartRecord.Quantity = quantity;

return $.ajax({

url: this.getRootUrl() + "/shoppingcart/" + userId,

data: JSON.stringify(cartRecord),

method: 'post',

headers: {

'Content-Type': 'application/json'

}

});

}
```

在 `addToCart` 方法中，我们接受三个参数。然后使用这些参数实例化一个 `ShoppingCartRecord` 类型的对象。jQuery Ajax 方法用于执行 HTTP `Post`。在调用此方法时，我们传入一个对象，其中包含 URL、数据、要执行的 HTTP 方法（`Post`）以及我们希望在 POST 请求中包含的任何标头（在本例中为 `content-type`，告知 API 我们传递的是 JSON）。

当我们指定要发布到 URL 的数据时，我们使用 `JSON.stringify` 函数将我们的 `ShoppingCartRecord` 转换为有效的 JSON。

使用这些模式，我们在 `/src/app/services` 中为以下内容实现了 API 包装器：

*   `Cart.Service.ts`

*   `Logging.Service.ts`

*   `Order.Service.ts`

*   `Product.Service.ts`

*   `User.Service.ts`

这些服务类中的每一个都为调用相应 ASP.NET API 控制器方法（在第 3 章中实现）的所有必要端点实现了包装器方法。你可以在本章的最终代码中找到每个服务的完整实现。

## 初始组件

现在，我们的 TypeScript 模型和 API 服务层已经就位，我们将开始放置必要的 React 组件，以渲染 SpyStore 用户界面，并响应导航请求和用户的其他输入。在此过程中，我们将评估 React 的一些特性，并演示各种真实场景，以及 React 如何为开发者提供支持这些场景的方法。

正如本章前面提到的，基于 React 框架构建的应用程序由组件组成。我们将使用 TypeScript 编写 React 组件，并且这些组件将利用 TSX 扩展，使我们能够将丰富的 HTML 直接嵌入到 TypeScript 文件中。我们的用户界面将由各种组件“组合”而成，而每个单独的屏幕都由一个组件组成，并且该屏幕的各个部分也可能由一个或多个单独的子组件组成。用组件组合 UI 的概念并非 React 独有，Angular 和其他框架中也存在相同的通用组合架构。

在我们开始实现单个组件之前，让我们先简要回顾一下实现 SpyStore 界面所需的各种组件：

*   `App`：`App` 组件可以被视为我们的“外壳”或“母版页”。这是托管其他界面组件的根用户界面。它将包含我们的主导航和页脚。

*   `Cart`：`Cart` 组件代表主要的购物车页面。它将显示用户购物车中当前的项目。

*   `CartRecord`：`CartRecord` 组件代表用户购物车中的单行。这是一个子组件，将从 `Cart` 组件中多次渲染。

*   `CategoryLinks`：此组件代表动态渲染的各种产品类别的链接。此子组件将在每个页面上可见，并通过 `App` 组件渲染。

*   `ProductDetail`：此组件将显示单个产品的信息。

*   `Products`：`Products` 组件代表了产品卡片的主列表，并将成为我们 SpyStore 实现的默认页面。它用于显示各种产品列表，例如按类别分类的产品、搜索结果或特色产品。

这些 React 组件中的每一个都将作为文件实现，存放在 `/src/app/components` 文件夹中。如前所述，每个组件都将实现为一个继承自 `React.Component` 的 TypeScript 类。

构建完整 SpyStore 组件结构的第一步是为 `/src/app/components` 文件夹中的每个组件创建一个新的 TSX 文件。每个 TypeScript 文件都应包含组件名称和扩展名 TSX（例如 `Products.tsx`）。在每个文件中，我们将简单地编写一个非常基础的 React 组件，该组件返回一些包含组件名称的基本 HTML。例如，`Products.tsx` 文件的初始实现如下所示：

```typescript
import * as React from "react";

export class Products extends React.Component {

render() {

return <div>Products</div>;

}

}
```

}

一旦你为前面列表中命名的每个组件都设置好了一个非常基础的 React 组件，我们将开始为每个组件实现完整功能的过程。不过，在此之前，我们需要介绍 React 中的路由概念，并演示 React 的路由基础设施如何影响当前对用户可见的组件。

## 路由

我们之前曾说过，React 框架只专注于用户界面，并为开发者提供构建健壮且可维护的应用程序前端的方法。许多其他框架承担的责任，React 都留给了别人。“路由”的概念是指能够使应用程序的界面与浏览器的 URL 保持同步。React 路由框架使用浏览器的当前 URL 来决定哪些组件应对用户可见，并处理通过浏览器 URL 在组件之间传递数据的过程。React 路由框架提供了许多强大的功能，但出于 React SpyStore 实现的目的，我们将专注于最常用的功能。

在本章前面，我们简要讨论了 React 是如何“引导”的，或者说是如何初始配置 React 框架以及初始 React 组件如何被渲染到浏览器的 DOM 中。当时，这是通过使用 React 框架中一个名为 `ReactDOM` 的类以及调用该类的 `render` 方法来完成的。如下所示：

```javascript
import * as React from "react";
import * as ReactDOM from "react-dom";

ReactDOM.render((
  <div>Hello World</div>
), document.getElementById('app'));
```

这段代码仅在当前显示的 HTML 包含一个 ID 为 `app` 的元素时才有效，正如我们在之前添加到项目中的 `index.html` 文件中所看到的：

```html
<div id="app">SpyStore - React</div>
```

在调用 `ReactDOM.render` 方法之后，字符串 `"Hello World"` 将被添加到指定的 `div` 标签中。这是对 React 引导基础设施的一个简单使用，但它确实展示了我们将在应用程序中初始配置 React 路由的关键点。

我们的初始路由设置将在项目 `/src/app` 文件夹中的 `index.tsx` 文件中完成。之前，我们在这个文件中包含了一个简单的 `ReactDOM.render` 调用，向用户显示 `Hello World` 字符串。现在，我们将用以下代码替换 `index.tsx` 的内容：

```javascript
import * as React from "react";
import * as ReactDOM from "react-dom";
import { render } from 'react-dom'
import { Router, Route, hashHistory, IndexRoute } from 'react-router'
import { App } from "./components/app";
import { Products } from './components/products';
import { OrderDetail } from './components/orderDetail';
import { Cart } from './components/cart';
import { Login } from './components/login';
import { ProductDetail } from './components/productDetail';
import { CheckOut } from './components/checkOut';

ReactDOM.render((
  <Router history={hashHistory}>
    <Route path="/" component={App}>
      <IndexRoute component={Products} />
      <Route path="products" component={Products} />
      <Route path="product/:id" component={ProductDetail} />
      <Route path="cart" component={Cart} />
      <Route path="order" component={OrderDetail} />
      <Route path="login" component={Login} />
      <Route path="checkout" component={CheckOut} />
    </Route>
  </Router>
), document.getElementById('app'));
```

这段代码假设我们已经创建了上一节中描述的基础组件（即使此时它们都只是渲染自己的名称）。

代码中需要注意的第一个要点是，我们的路由配置是通过一个名为 `Router` 的 React 组件渲染的，该组件位于 `react-router` NPM 包中，我们之前已将其包含在 `package.json` 中。`index.tsx` 代码中指定的 `<Router>` 元素是大写的，因此，正如我们之前讨论过的，这意味着 React 渲染引擎假定这个元素是一个 React 组件。这个特定的 `<Router>` 组件是从 `react-router` 库中导入的。

`<Router>` 组件是标记的根元素，包含一个配置参数，指定我们要使用 `hashHistory` 作为跟踪浏览器历史的机制。这意味着我们的 URL 将包含一个井号，看起来像 `http://localhost:3001/#/products`。跟踪历史的另一个选项是将此值设置为 `browserHistory`，这样哈希（`#`）就不会出现在我们的 URL 中，但我们需要确保我们的 Web 服务器不会尝试解析所有 URL。出于本演示的目的，我们将在 URL 中使用哈希。

在 `<Router>` 组件内部，是一组嵌套（以及子嵌套）的 `<Route>` 组件。`<Route>` 组件也位于（并从）`react-router` 包中导入。每个 `<Route>` 组件指定它应该匹配的 URL 路径，以及如果匹配该路径则应渲染的组件。

在前面的例子中，我们有一个根 `<Route>` 路径，如下所示：

```jsx
<Route path="/" component={App}>
```

这个根路由包含了我们配置中的所有其他路由。这意味着 `App` 组件（`/src/app/components/app.tsx`）将作为主页面并“托管”所有其他页面。我们稍后将演示这是如何实现的。

嵌套在根路由下的是我们应用程序基本导航的其余 `<Route>` 元素。这些元素中的第一个是一个名为 `<IndexRoute>` 的新 React 组件。该路由定义为：

```jsx
<IndexRoute component={Products} />
```

`<IndexRoute>` 本质上定义了默认路由，如果用户导航到 `http://localhost:3001/`，将渲染该路由。在这种情况下，`App` 组件将被渲染，在其下方，渲染 `Products` 组件。为了使这种组件嵌套生效，我们需要对 `App.tsx` 文件做一个简单的修改，将其替换为以下代码：

```javascript
import * as React from "react";
export class App extends React.Component {
  render() {
    return <div>{ this.props.children }</div>;
  }
}
```

`App.tsx` 的新实现是让 `render` 方法返回一个简单的 `<div>` 标签，其中包含计算 `this.props.children` 的结果。我们将在接下来的几节中更详细地讨论 React 组件和 `props` 的使用，但现在请注意，React 路由器会将子组件分配给这个属性。调用子组件的 `render()` 方法的结果将被放置在这里，从而将当前页面的详细信息嵌套在主页面中。

嵌套在 `App` 路由下的其余 `<Route>` 元素如下所示：

```jsx
<Route path="products" component={Products} />
<Route path="product/:id" component={ProductDetail} />
<Route path="cart" component={Cart} />
<Route path="order" component={OrderDetail} />
<Route path="login" component={Login} />
<Route path="checkout" component={CheckOut} />
```

每个都应该不言自明。如果用户导航到 `http://localhost:3001/Cart`，那么 `Cart` 组件将在 `App` 组件内部渲染并显示给用户。

上一节列表中有两个 `<Route>` 组件值得回顾。第一个是 `/product` 路由的配置：

```jsx
<Route path="product/:id" component={ProductDetail} />
```

该路由配置指定，导航到 `/product` 页面的用户需要额外指定一个路由参数。在本例中，该参数是我们想要查看详情的产品的 `id`。请注意使用冒号来指定路由参数。参数名称（此处为 `id`）是任意的，但稍后在我们实现 `ProductDetail` 组件并希望检索此值以显示正确信息时将会用到。

第二个值得回顾的 `<Route>` 组件是 `/products` 页面的配置。该配置如下所示：

```jsx
<Route path="products" component={Products} />
```

此路由配置也指定了一个名为 `id` 的参数，但在此例中，该参数被括号括起来，表示该参数是可选的。在后续章节实现 `Products` 组件时，我们需要考虑到它可能未被指定的情况。

至此，直接在 `index.tsx` 文件中配置的路由配置告诉 React 应如何处理各种 URL，以及这些 URL 如何转换为要渲染的组件。在实现每个组件时，我们将回顾 React 路由基础设施的一些额外特性，以及如何利用它们轻松渲染用于导航的锚标签，以及如何查找和处理从 URL 传递给组件的参数。

## App 组件

有了路由基础设施，我们需要实现主要的导航和用户界面。我们将通过完整实现 `App` 组件（`/src/app/components/app.tsx`）来完成此操作。在此过程中，我们还将介绍几个新的 React 概念，这些概念将出现在大多数（如果不是全部）剩余组件的实现中。

由于渲染完整的 SpyStore React 实现所需的原始 HTML 长度较长，本文中的大部分标记将被简化。我们将转而关注 React 实现的关键元素，以演示 React 的工作原理。要查看完整实现，我鼓励您查阅本章附带的源代码。

`App` 组件的第一部分如下所示：

# React 组件生命周期

前面的代码中有一些新概念需要讨论，其核心职责是使用我们的 API 包装器加载类别列表。我们将使用此类别列表来渲染 SpyStore 网站的主导航。

首先，我们看到有两个小方法叫做 `componentWillMount()` 和 `componentDidMount()`。这些方法是 React 组件生命周期的一部分，您通常需要将某些类型的初始化代码放在此类方法中。

React 组件生命周期非常直接。在此过程中，React 框架在创建组件并将其添加到 DOM（称为挂载的过程）时，以及在需要它们更新状态和可能更新 UI（称为更新的过程）时，会在特定时间点调用所有 React 组件上的某些方法。

## 挂载过程

在初始化（或挂载）React 组件时，React 会按以下非常具体的顺序调用这些组件方法：

*   `constructor()`
*   `componentWillMount()`
*   `render()`
*   `componentDidMount()`

## 更新过程

当 React 需要更新组件树并让所有（或特定）组件更新自身时，会调用以下组件方法。同样，这些调用的顺序非常具体：

*   [`componentWillReceiveProps`](https://facebook.github.io/react/docs/react-component.html#componentwillreceiveprops) `()`
*   [`shouldComponentUpdate`](https://facebook.github.io/react/docs/react-component.html#shouldcomponentupdate) `()`
*   [`componentWillUpdate`](https://facebook.github.io/react/docs/react-component.html#componentwillupdate) `()`
*   [`render`](https://facebook.github.io/react/docs/react-component.html#render) `()`
*   [`componentDidUpdate`](https://facebook.github.io/react/docs/react-component.html#componentdidupdate) `()`

还有一个值得指出的生命周期方法，它在 React 需要从 DOM 中移除组件时使用。这个方法叫做 `componentWillUnmount()`。

在我们实现 SpyStore UI 的过程中，我们将演示这些生命周期方法的常见用法。

## App 组件的实现

`App` 组件最初提供了自己的 `componentWillMount()` 方法实现。正如我们刚才所见，此方法在组件被“挂载”（或添加到 DOM）之前调用。`App` 对此方法的实现如下所示：

```javascript
componentWillMount() {
  this.setState({ categories: [] });
}
```

每个 React 组件都可以通过核心 `React.Component` 类的一些特定功能来管理自己的状态。每个 React 组件都可以访问基类的一个名为 `state` 的属性。当我们最初声明 app 组件本身时，我们指定了要继承（或扩展）`React.Component` 类。此声明还指定了两个泛型类型参数。在我们的声明中，我们简单地将两者都指定为 `any` 类型。

```typescript
export class App extends React.Component {
}
```

这些泛型参数用于指定 React 组件属性和状态的类型。属性和状态的概念是高效使用 React 组件的关键，在查看每个 SpyStore React 组件时，我们将大量演示和讨论这两者。我们现在指出这些参数的原因是，通过将两者都指定为 `any` 类型，我们实际上是在告诉 React，对于我们的 `App` 组件，我们将放弃为属性或状态提供具体的类型或接口。相反，我们将它们视为“无类型”，并在组件内将它们设置为我们想要的任何值。有些人可能认为这是一种不好的做法，但就本书而言，这将节省演示这些概念时的一些额外步骤。同样值得注意的是，第一个泛型参数指定了组件 `Properties` 的类型（我们尚未涉及）。第二个参数指定了 `State` 的类型。

关于 React 组件的状态，每个组件都有一个状态属性，可以直接从基类访问（即 `this.state`）。每个组件还有一个名为 `setState()` 的函数，用于将状态设置为新值。在 React 组件内部使用状态时，一个非常重要的概念是状态应被视为不可变的。这意味着对状态属性的访问应被视为只读。对此状态的任何修改都应通过调用 `setState(newState)` 来完成。我们不会在此详细讨论不可变性的概念，但值得注意的是，React 依赖其组件的状态仅在调用 `setState()` 期间发生更改。这包括状态的任何属性。对组件整体状态的任何部分的任何更改，都不应通过直接更改 `state` 属性本身的数据来进行。相反，应创建状态对象的副本，相应地设置新值，然后将新更新的状态副本传递给 `setState()` 调用。

由于 React 组件本质上是一个 TypeScript 类，当组件可见时，它会在内存中被实例化并保留，因此我们自然会问：为什么需要使用这种“状态”基础设施？为什么数据不能直接作为组件类中的实例级字段或属性来追踪？如果数据本身不影响组件的渲染方式，这种做法是可行的，有时甚至是首选。React 会监控组件托管状态的变化（通过调用 `setState()`），并将这些变化作为触发器，重新执行组件的更新周期，并可能重新渲染 DOM 中的任何变化。因此，普遍接受的最佳实践是：将任何用于渲染 UI 的组件数据都作为状态来追踪。任何不影响组件 UI 的其他工具对象或内部数据，可以存储在状态对象之外，但如有必要，仍可保留在组件类本身中。

在 `App` 组件的 `componentWillMount()` 方法中，我们只需通过以下代码行将组件的状态初始化为一个空数组：

```javascript
this.setState({ categories: [] });
```

然后，当组件完全挂载并添加到 DOM 后，我们使用之前实现的 `ProductService` API 工具调用 SpyStore API，以获取类别列表。调用成功后，我们再次调用 `setState()` 方法，用返回的数据更新组件的状态。

```javascript
componentDidMount() {
  this.loadCategories();
}
loadCategories() {
  var _service = new ProductService();
  _service.getCategories().then((data) => {
    var categories: Category[] = data || [];
    this.setState({ categories: categories });
  });
}
```

正如我们将在 `App` 组件的 `render()` 方法中看到的，这些类别数据将被传递给子组件进行实际渲染。

`App` 组件的 `render()` 方法很直接，它包含了我们 UI“外壳”的基本标记。根据之前的路由配置，该组件会与网站内的每个页面一起渲染，并“托管”提供特定页面接口的其他组件。在 `App` 组件标记的中间部分，你会看到以下内容：

```jsx
{this.props.children}
```

正是在 `App` 组件标记的这个区域，子组件将被渲染。

在该组件的 `render()` 方法中，另一个可见的新概念是导航。由于 `App` 旨在成为我们整体的 UI“外壳”，因此在其标记中找到一些全局导航是合理的。为了便于渲染适当的链接，我们需要能够轻松地与我们之前配置的路由设置集成。幸运的是，React 让这变得非常简单。

在 `App.tsx` 文件的顶部，我们从 `react-router` 包中导入了一个名为 `Link` 的新组件，如下所示：

```typescript
import { Link } from 'react-router'
```

然后，在我们的标记中，可以在原本使用 HTML 锚标签的地方使用这个新组件。`Link` 组件：

```jsx
<Link to="/cart">CART</Link>
```

`<Link>` 标签会渲染一个功能完整的锚标签，它了解 React 的路由配置，并能相应地导航到正确的路由（由 `Link` 组件的 `to` 属性指定）。当使用 React 的路由基础设施时，`Link` 组件是在标记中渲染锚标签的正确方式。

## App 组件与 CategoryLinks 子组件

`App` 组件中值得注意的最后一点是，它使用了一个子组件（`CategoryLinks`）来渲染指向各个类别的单独链接。要使用子组件，我们的首要需求是通过在 `App.tsx` 文件顶部使用 `import` 来指定对其的依赖，如下所示：

```typescript
import { CategoryLinks } from "./categoryLinks";
```

一旦通过 `import` 指定了依赖关系，我们就可以在标记中使用这个组件了。你会看到 `App` 组件通过以下代码行在其标记中指定使用 `CategoryLinks` 子组件：

```tsx
<CategoryLinks categories={ this.state.categories } />
```

请记住，标签名称的大写字母向 React（或者更具体地说，向 TSX/JSX 解析器）表明该标签是一个组件，而不是一个应原样渲染的原始 HTML 标签。

`CategoryLinks` 组件接收一个名为 `categories` 的单一属性。该属性直接在标记中作为参数传递，其实际值被赋值为 `this.state.categories` 的值。你应该能认出，这使用了我们之前加载并存储在组件 `state` 对象中的类别。在分配 `categories` 属性的标记中，另一个需要注意的重要事项是 `{ this.state.categories }` 周围没有引号。只需要使用花括号（`{}`），TSX 解析器就会自动将正确的对象（在我们的例子中是一个数组）分配给子组件的属性。在 React 组件中处理标记时，还有其他情况需要引号。

## CategoryLinks 组件详解

在我们之前讨论的 `App` 组件中，我们添加了对 `CategoryLinks` 组件的引用，并在标记中声明了它。这样做时，我们还向这个新组件传递了一个名为 `categories` 的单一属性。属性是使用 React 组件时需要理解的另一个关键概念。`state` 是单个 React 组件管理自身数据（以不可变的方式）的概念，而 `properties` 则是组件将数据向下传递给子组件的能力。React 组件的状态可能会随时间变化，无论是由于从 API 加载数据还是用户交互。组件从其父组件接收到的属性永远不能由组件本身更改。对从父组件接收到的属性的任何更改都应由父组件触发。

简单来说：React 组件的状态可以改变，因此它接收到的属性应被视为只读。此外，状态和属性都只在组件内部可见。它们的值应被视为封装在组件内部。组件之间存在通信方式（例如事件），我们将在后面讨论，但重要的是要注意，仅仅更改组件的状态并不会使这些更改对其他组件可见。

为了举例说明 React 组件如何访问从父组件传递过来的属性，让我们回顾一下 `CategoryLinks` 组件的代码：

```typescript
import * as React from "react";
import { Category } from "../models/category";
import { Link } from "react-router";

export class CategoryLinks extends React.Component<{ categories: Category[] }, undefined> {
    render() {
        var categories: Category[] = this.props.categories;
        var links = categories.map((category,index) => {
            var url = "products/" + category.Id;
            return (
                <li key={index}>
                    <Link to={url}>{ category.CategoryName }</Link>
                </li>
            );
        });
        return (
            <ul>{ links }</ul>
        );
    }
}
```

首先要注意的一点是，我们的泛型类型参数指定方式与 `App` 组件略有不同。`CategoryLinks` 组件将第二个参数（用于 `state`）指定为 `undefined`。这仅仅意味着我们不打算在这个组件中使用状态，如果我们尝试使用，TypeScript 编译器的类型检查会发出警告（因为访问未定义的值会导致编译器错误）。

```typescript
export class CategoryLinks extends React.Component<{ categories: Category[] }, undefined> {
}
```

这个组件中另一个值得注意的地方是，子组件检索从父组件传递下来的属性是多么容易。这是通过直接访问基类上一个名为 `props` 的对象来实现的，如下面来自 `render()` 方法的代码行所示：

```typescript
var categories: Category[] = this.props.categories;
```

这个对象上存在一个名为 `categories` 的值，是因为我们在标记中声明 `CategoryLinks` 组件时，在 `App` 组件中选择了这个名称。由于我们将 `CategoryLinks` 组件的 `props` 对象视为无类型（即 `any`），TypeScript 编译器不会进行类型检查来确保这些名称匹配，因此需要我们开发者自己小心。在实际环境中，通常更推荐为 React 组件的状态和属性都声明接口。通过在声明组件时将这些接口指定为泛型类型参数，TypeScript 编译器将有助于确保我们始终正确地赋值和读取值。

接下来，让我们回顾一下 `CategoryLinks` 的 `render()` 方法的其余部分：

```typescript
var links = categories.map((category,index) => {
    var url = "products/" + category.Id;
    return (
        <li key={index}>
            <Link to={url}>{ category.CategoryName }</Link>
        </li>
    );
});
return (
    <ul>{ links }</ul>
);
```

这段代码的目标是渲染一个无序列表（即 `<ul>`），其中包含每个分类的链接。第一个代码块声明了一个名为 `links` 的局部作用域变量，并使用 JavaScript 数组的 `map` 方法遍历集合中的每个分类，以构建一个项目列表。请注意，在 `map` 方法中，我们构建了一个本地 `url` 变量来跟踪特定项目的 URL，然后在该代码块的 `return` 语句中，我们在生成实际链接时（通过 `'react-router' <Link>` 组件）使用了该 URL。

在生成 `links` 变量时，最需要指出的一点是，`map` 方法遍历所有分类对象并返回一个包含标记的数组。让我们看看这些代码行的一些关键元素：

```typescript
var url = "products/" + category.Id;
return (
    <li key={index}>
        <Link to={url}>{ category.CategoryName }</Link>
    </li>
);
```

首先，我们用括号包裹标记本身，TSX 解析器会自动将其识别为标记，并由于我们的 `map` 操作而渲染一个正确类型的数组。其次，React DOM 解析器要求我们的 `<li>` 标签具有 `key` 属性。当我们使用 React 渲染 HTML 时，React 框架会构建一个 DOM 的内存表示（或“虚拟”DOM），并实时将其与浏览器中当前渲染的内容进行比较。如果检测到变化，它会快速更新浏览器可见的内容。在某些场景下（主要是项目列表，例如我们的分类链接），它需要能够唯一标识列表中的单个项目，以便知道是否添加了新项目或移除了项目。为了高效地做到这一点，React 强制开发者为 DOM 元素数组中的每个项目指定一个唯一的键。在这段代码中，我们简单地使用项目在 `Categories` 数组中的索引作为键。在其他场景中，当渲染 DOM 元素列表时，我们可能会使用数据库生成的 ID 或其他唯一值作为数据。

最后，在渲染实际的 `<Link>` 元素本身时，我们可以利用任何作用域内的变量来分配正确的属性。我们通过在 `return` 语句之前生成 URL，并使用它来分配 `<Link>` 元素的 `to` 属性来演示这一点。当 TSX 解析器评估标记花括号中的语句（即 `{ url }`）时，它会评估当前作用域中的任何 JavaScript 表达式。由于 TSX 解析器会评估任何 JavaScript 表达式，`return` 语句也可以写成：

```typescript
return (
    <li key={index}>
        <Link to={"products/" + category.Id}>{ category.CategoryName }</Link>
    </li>
);
```

`CategoryLinks` 组件中的最后一行代码只是另一个 `return` 语句，用于将分类链接列表包裹在一个 HTML `<ul>` 标签中，如下所示：

```typescript
return (
    <ul>{ links }</ul>
);
```

## 结果是，我们的 SpyStore UI 的头部现在显示了一个格式良好的分类链接列表，如图 9-12 所示。

![A416920_1_En_9_Fig12_HTML.jpg](img/A416920_1_En_9_Fig12_HTML.jpg)

图 9-12. 分类链接

## Products 组件

现在 `App` 组件，即用户界面“外壳”已经实现，我们将继续实现我们的第一个“屏幕”组件。我们将从 `Products` 组件开始，它负责以卡片布局显示从 API 检索到的产品列表。该界面的一个示例如图 9-13 所示。

![A416920_1_En_9_Fig13_HTML.jpg](img/A416920_1_En_9_Fig13_HTML.jpg)

图 9-13. Products 界面

与我们所有的组件一样，`Products` 组件将在我们解决方案的 `/src/app/components` 文件夹中一个名为 `Products.tsx` 的文件中实现。

`Products` 组件将利用 `ProductsService` 与远程 API 交互，以检索适当的产品列表进行显示。`Products` 组件将用于检索数据有三种场景。它们是：

*   获取特色产品列表
*   获取特定分类的产品列表
*   根据用户发起的搜索结果获取过滤后的产品列表

这些场景中的每一个都由 `Products` 组件的三个方法之一覆盖。每个方法都通过我们之前实现的 `ProductService` 调用所需的相应 API 方法。在成功调用 API 后，每个方法都会更新 `Product` 组件的状态，使其包含适当的产品列表和标题值。我们将相应地在该屏幕顶部显示此标题。

```typescript
loadFeaturedProducts() {
    var service = new ProductService();
    this.categoryID = null;
    service.getFeaturedProducts().then((data) => {
        this.setState({ header: "Featured Products", products: data});
    });
}

loadCategoryProducts(categoryId: string) {
    var service = new ProductService();
    service.getProductsForACategory(categoryId).then((data) => {
        this.setState({ header: "Category", products: data });
        this.updateCategoryName();
    });
}

searchProducts(searchText: string) {
    var _service = new ProductService();
    _service.searchProducts(searchText).then((data) => {
        this.setState({ header: "Search Results", products: data});
    });
}
```

为了支持正确调用这些加载数据的方法，我们将再次利用 React 的一些内置组件生命周期方法。这些方法如下所示：

```typescript
componentWillMount() {
    this.setState({ header: "", products: [] });
}

componentDidMount() {
    this.refreshProducts();
}

componentDidUpdate(prevProps, prevState) {
    if (this.props.params.id != prevProps.params.id) {
        this.refreshProducts();
    }
}
```

和之前一样，`componentWillMount()` 中的代码只是初始化我们的组件状态。接下来两个生命周期方法（`componentDidMount()` 和 `componentDidUpdate()`）中的代码会调用 `refreshProducts()`。虽然我们之前见过 `componentDidMount()`，但 `componentDidUpdate()` 方法是新的。当从父组件传递下来的组件属性发生变化时，会调用此方法。它不会在组件使用初始属性首次挂载时被调用。相反，它仅在现有属性发生变化时执行。因此，我们需要从前面两个方法中都调用 `refreshProducts()`。请注意，`componentDidUpdate()` 接受两个参数：`prevProps` 和 `prevState`。这些信息使我们能够仅在 `id` 参数发生变化时有选择地执行更新。

我们在 `Product` 组件中需要的另外两个实用方法是 `refreshProducts()` 方法和一个用于更新标题上分类名称的方法（这是必要的，因为我们的 URL 路由只包含所选分类的 ID，而不包含完整名称）。这些方法如下所示：

```typescript
categoryID: number | null = null;

refreshProducts() {
    if (!this.props.params.id) {
        this.loadFeaturedProducts();
    }
    else if (this.props.params.id != this.categoryID) {
        this.categoryID = this.props.params.id;
        this.loadCategoryProducts(this.props.params.id);
    }
}

updateCategoryName() {
    if (this.categoryID != null) {
        var service = new ProductService();
        service.getCategory(this.categoryID).then((data) => {
            if (data && data.CategoryName) {
                this.setState({ header: data.CategoryName, products: this.state.products});
            }
        });
    }
}
```

`refreshProducts()` 方法应该相当不言自明。如果在路由参数（来自 URL）中未找到 ID，我们会调用 `loadFeaturedProducts()` 方法来获取默认的产品列表。如果找到了 ID，则加载该类别下的特定产品。这段代码的一个独特之处在于，`Products` 组件类本身维护了一个名为 `categoryID` 的类级变量，用于跟踪当前显示的类别。如果尝试使用相同的类别信息刷新页面，我们会跳过从 API 加载数据的调用，而是保持当前显示的数据不变。这是一种性能优化，旨在尽量减少不必要的 API 调用。

`updateCategoryName()` 方法使用前面提到的类级变量中当前显示的类别 ID，发起另一个 API 调用来获取产品的详细信息。如果调用成功，组件的状态会更新以反映这个名称。

`Products` 组件的最后一个关键部分是 `render()` 方法，它负责实际向用户展示产品列表。`Products` 组件的 `render()` 方法的完整实现如下所示：

```typescript
render() {
    var products = this.state.products.map((product) => {
        var imageUrl = '/images/' + product.ProductImage;
        var isCurrentCategory = this.categoryID == product.categoryID;
        return (
            <div className="card">
                <img className="card-img-top" src={imageUrl} alt={product.ModelName} />
                <div className="card-block">
                    <h4 className="card-title">${ product.CurrentPrice.toFixed(2) }</h4>
                    <p className="card-text">{ product.ModelName }</p>
                    <p className="card-text"><small className="text-muted">Model Number:  {product.ModelNumber }</small></p>
                    {(isCurrentCategory) ? (
                        <p className="card-text"><small className="text-muted">{ product.CategoryName } </small></p>
                    ) : (
                        <p className="card-text"><small className="text-muted">{ product.CategoryName }</small></p>
                    )}
                    <button className="btn btn-primary">Add to Cart</button>
                </div>
            </div>
        )
    });
    return
        <div>
            <h2>{ this.state.header }</h2>
            <div className="row">
                { products }
            </div>
        </div>
}
```

`render()` 方法的第一部分获取产品列表，并将结果映射回显示卡片集合所需的标记。这类似于之前在 `CategoryLinks` 组件中使用 `map` 函数的方式。

关于 React 如何处理生成这个列表，有几点值得注意。首先，每个产品都关联了一张图片，我们在这个循环中为产品图片生成了正确的 URL。当需要渲染图片时，可以使用一个简单的图片标签，如下所示：

```jsx
<img className="card-img-top" src={imageUrl} alt={product.ModelName} />
```

注意，`imageUrl` 变量名周围的花括号没有引号。

接下来，由于每个产品的价格以美元存储，我们使用以下代码来渲染显示。有许多 JavaScript 库可以针对不同文化进行正确的货币显示。以下代码仅使用内置的 JavaScript 功能来显示固定的小数位数。我们甚至直接在货币值前硬编码了 `$` 字符。

```
${ product.CurrentPrice.toFixed(2) }
```

由于我们在屏幕上显示的是任意产品列表，因此有可能在每个产品卡片上显示一个类别链接。如果当前项目并非全部来自同一类别（我们将其存储在 `Product` 类中），这样做是合理的。但是，如果显示的产品来自当前类别以外的其他类别，那么允许用户快速重新筛选结果以显示该类别下的产品会更好。

在我们的 `map` 循环内部，我们声明了一个布尔变量，用于判断当前产品是否属于当前类别：

```
var isCurrentCategory = this.categoryID == product.categoryID;
```

然后，在我们的标记中，我们使用这个布尔值有条件地决定是渲染一个链接，还是仅渲染一个带有类别名称的标签：

```
{(isCurrentCategory) ?
({ product.CategoryName } ) :
({ product.CategoryName } )}
```

这段 React 标记片段乍看之下有些不同寻常，但它很好地展示了如何评估一个 JavaScript 表达式（`isCurrentCategory`）来决定应该渲染两个标记块中的哪一个。注意每个块周围的括号，用于向 TSX 解析器指定一个块的起始和结束位置。

`Products` 组件的最后一个片段是主要的 `return` 语句，它显示了界面的核心部分。代码如下：

```
return

{ this.state.header }

{ products }

```

正是在这里，我们渲染了页面顶部的横幅，显示了标题，然后插入了之前生成的产品卡片列表。

这段标记中唯一值得注意的地方是用于在巨幕图像中间显示按钮的那一行。

```

通常，React 渲染引擎会阻止（或至少很难）向页面中注入有害的 HTML 或脚本。当你需要渲染一些已知包含标记的内容时，你需要采取一些额外的步骤来让框架了解你的意图。在这个例子中，我们使用了一个名为 `dangerouslySetInnerHTML` 的属性来指定要显示的标记。这是 React 对 HTML 中 `innerHTML` 属性的替代方案。它还要求你传入一个包含 `__html` 属性（两个下划线后跟 `html`）的对象。这是他们强制你记住你的决定并主动确保渲染原始标记是你的意图的方式。

## ProductDetail 组件

本章接下来要讨论的 React 组件是 `ProductDetail` 组件。该组件如图 9-14 所示，用于显示单个产品的信息。通常通过 `Products` 组件页面上的链接访问。在审查此组件的关键代码时，我们将演示 React 如何处理诸如点击按钮之类的事件，以及它如何访问用户通过表单字段（例如产品数量）提供的数据。

![A416920_1_En_9_Fig14_HTML.jpg](img/A416920_1_En_9_Fig14_HTML.jpg)

图 9-14. ProductDetail 界面

关于 `ProductDetail` 组件，首先要注意的是，它的状态将由三部分组成：正在显示的产品模型、跟踪用户想要购买该产品数量的数量值，以及一个用户（或客户）的引用。

**注意**

出于本书及我们提供的示例应用程序的目的，我们不会关注健壮的安全实现。做出这个选择是为了文本的简洁，而不是因为安全性在像我们正在开发的 SpyStore 演示这样的电子商务系统中不会扮演关键角色。

我们之前在书中演示的 SpyStore API 确实支持客户的概念，并且我们为此组件和购物车组件所需的 API 端点将要求我们提供这些数据。因此，我们将调用 API 来检索结果中的第一个用户，作为我们将在整个订购过程中模拟的用户。

`ProductDetail` 组件的初始生命周期事件如下：

```
componentWillMount() {

this.setState({ product: {}, quantity: 1, user: {}});

}

componentDidMount() {

var service = new ProductService();

this.loadUser();

service.getProduct(this.props.params.id).then((data) => {

this.setState({ quantity: 1, product: data, user: this.state.user});

});

}

loadUser() {

var userService = new UserService();

userService.getUsers().then((data) => {

if (data && data.length>0)

{

this.setState({ quantity: this.state.quantity, product: this.state.product, user: data[0]});

}

});

}
```

这段代码配置了我们组件的状态，并从 API 加载相应的用户和产品信息。当前产品的 ID 从其父组件传递到此组件中，正如我们在其他组件交互场景中所见。

`ProductDetail` 组件的 `render()` 方法包含一行代码，该代码返回所有必要的 HTML 标记，以适当的格式显示我们的产品详情。在这些标记中，有几个值得指出的新 React 概念：通过 HTML 输入标签接受用户输入的能力，以及响应用户事件（如点击 DOM 元素）的能力。

首先，关于允许用户在将商品添加到购物车之前输入数量，让我们回顾一下以下输入元素：

```
 this.quantityUpdated(e)} className="cart-quantity form-control"/>
```

前面的元素将其 `value` 属性绑定到我们在组件状态中添加的数量值。该行中演示的另一个新概念是，当用户更改此输入字段中的值时，能够触发一个事件。

首先，React 中 DOM 事件的名称始终采用驼峰式命名。在此场景中，该事件被称为 `onChange`。其次，与在 HTML 中传入事件名称的字符串不同，在 React 中，我们使用 TSX 语法将事件绑定到相应的事件处理程序。在我们的示例中，我们使用箭头语法来指定事件触发时要执行的表达式。我们传入方法的参数 `(e)` 代表 `SyntheticEvent` 类，React 使用它来提供有关事件及其目标的信息。这个可选参数由 W3C 指定为标准，你可以用它来获取输入控件更改后的当前值等。让我们看一下 `quantityUpdated()` 方法的代码：

```
quantityUpdated(event) {
this.setState({quantity: event.target.value > 0 ? event.target.value : 0 , product: this.state.product, user: this.state.user});
}
```

此方法接受一个事件参数，并简单地更新当前组件的状态。在更新组件状态时，它保持 `product` 和 `user` 属性不变（将它们设置为当前值），但更新 `quantity` 值以反映用户在数量输入字段中输入的内容。该值通过使用事件参数的 `target` 属性来获取。此值被设置为最终触发该事件的 HTML 元素。使用此元素的 `value` 属性，我们可以根据需要检索（或更新）输入字段的值。

处理 React 事件时一个常见的“陷阱”是在事件处理程序本身内部绑定 `this` 变量。在前面的示例中，我们将 `onChange` 事件绑定到了一个箭头函数 `("(e) => this.quantityUpdated(e)")`。这种语法是必要的，以便我们能够在事件处理程序本身内部访问当前对象实例（`this`）。我们使用 `this` 引用来调用 `setState()` 并在事件处理程序中执行所需的操作。

为了了解绑定事件的另一种语法，让我们看看 React 如何允许我们处理“添加到购物车”按钮的 `click` 事件：

```
Add to Cart
```

在标记中，我们直接将 `onClick` 事件绑定到一个方法，而没有使用箭头语法。我们用来处理此点击事件的 `addToCart` 方法如下：

# addToCart 方法与 React 事件处理

首先，我们注意到此方法不接受任何参数。接受 `event` 参数是可选的，并非总是必要。对于 `addToCart()` 函数，我们不需要具体了解事件的任何信息，因此我们根本不使用此参数。其次，在此方法中，我们使用 `CartService` 来调用购物车 API，并设置关于产品、用户以及我们想要添加的产品数量的信息。这部分应该是不言自明的。要从组件状态中获取必要的值，我们需要通过 `this` 关键字引用当前组件。不幸的是，由于前面描述的“陷阱”，即需要做一些额外的工作才能在 React 事件处理程序中使用 `this`，这将无法正常工作。为了解决这个问题，我们必须通过传统上添加到组件构造函数中的一行额外代码，将 `addToCart()` 方法“绑定”到 `this`。这可以在 `ProductDetail` 组件的构造函数中看到：

```javascript
constructor() {
    super();
    this.addToCart = this.addToCart.bind(this);
}
```

一旦添加了这行代码，我们的 `addToCart()` 方法就能按预期工作。因此，要处理 React 中的事件，必须使用箭头语法进行绑定（在这种情况下，在事件处理程序中使用 `this` 将按预期工作），或者我们必须采取额外的步骤，在构造函数中将事件处理程序方法绑定到 `this`（这个额外步骤随后简化了我们绑定方法的语法）。

## React 事件系统

关于在 React 中使用事件，另一个值得指出的细微差别是它们不返回任何值。其他平台的事件有时会返回一个布尔值，指示浏览器是否应继续将此事件冒泡到可能正在监听的更高级别元素。React 使用前面提到的 `SyntheticEvent` 参数来实现此目标。要阻止事件在 DOM 树中向上传播，我们只需在事件中使用以下代码行：

```javascript
event.preventDefault();
```

React 事件系统抽象了许多（但不是全部）DOM 事件，并提供了一种更高级别的方式在你的 React 代码中响应它们。使用 `SyntheticEvent` 系统允许 React 隐藏特定于平台的事件实现，并提供一致的语法和属性集来访问它们。有关 React 支持的事件的完整列表（以及你可以在其处理程序中为每个事件获取的属性），请参阅以下链接：[`https://facebook.github.io/react/docs/events.html#supported-events`](https://facebook.github.io/react/docs/events.html#supported-events)。我们的示例仅演示了两个最常见的 React 事件：`onChange` 和 `onClick`。

## 导航与路由

在 `ProductDetail` 页面上，最后一行值得一提的代码位于 `addToCart()` 方法中。在调用 API 将商品添加到当前用户的购物车并返回成功值后，我们需要将用户导航到 `CartComponent` 用户界面（我们接下来将讨论）。为此，我们使用一个名为 `hashHistory` 的组件，我们通过以下行从 `react-router` 包中导入它：

```javascript
import { hashHistory } from "react-router";
```

一旦导入了 `hashHistory` 组件，我们就可以使用它将新路由“推入”堆栈，React 路由器将相应地更新用户界面。我们在 `addToCart()` 中使用以下行执行此操作：

```javascript
hashHistory.push("/cart");
```

也可以通过 `push()` 方法将参数传递给下一个路由。在前面的场景中，我们不需要传递任何额外信息，而只需要显示 `Cart` 组件。

# 购物车组件

我们将在 `SpyStore.React solution` 中审查的最后一个主要 React 组件是用于向用户显示购物车信息的组件。此组件中使用的大多数 React 概念之前已经演示过，尽管有一些新概念值得回顾。

在开始实现 `Cart` 组件（及其子组件 `CartRecord`）之前，我们先来看一下最终要实现的用户界面。如图 9-15 所示。

![A416920_1_En_9_Fig15_HTML.jpg](img/A416920_1_En_9_Fig15_HTML.jpg)

图 9-15. 购物车界面

`Cart` 组件将利用 `CartService` 读取用户购物车中的所有当前记录并相应地显示它们。用户将能够从购物车中移除商品或更新商品数量。`Cart` 组件本身将渲染表格的顶层，并负责所有数据访问。用户购物车中的每一行将通过一个名为 `CartRecord` 的子组件进行渲染。`CartRecord` 组件将处理用户关于更改商品数量和从购物车中移除商品的操作。这些事件将从单个 `CartRecord` 组件传递回父组件 `Cart`，在父组件中将对 API 进行适当的数据访问调用，并使用更新后的数据刷新屏幕。

## Cart 组件实现

首先，让我们看一下 `Cart` 组件的一些设置代码：

```javascript
componentWillMount() {
    this.setState({ total: 0, items: {}, user: {}});
}
componentDidMount() {
    this.loadUser();
}
loadUser() {
    var userService = new UserService();
    var loggingService = new LoggingService();
    userService.getUsers().then((data) => {
        if (data && data.length>0)
        {
            this.setState({ total: this.calculateTotal(this.state.items), items: this.state.items, user: data[0]});
            this.loadCart();
        }
    }).fail((err) => {
        loggingService.logError(err);
    });
}
loadCart() {
    var _service = new CartService();
    var _loggingService = new LoggingService();
    if (this.state.user) {
        _service.getCart(this.state.user.Id).then((data) => {
            if (data) {
                data.forEach(item => item.OriginalQuantity = item.Quantity);
                this.setState({total: this.calculateTotal(data), items: data, user: this.state.user});
            }
        }).fail((err) => {
            _loggingService.logError(err);
        });
    }
}
calculateTotal(items: ShoppingCartRecord[] | undefined): number {
    var total = 0;
    if (items && items.length>0)
    {
        items.forEach((row: ShoppingCartRecord) => {
            total += row.LineItemTotal;
        });
    }
    return total;
}
```

`Cart` 组件的设置方法表明我们将拥有一个基本的组件状态：购物车中的商品、当前用户以及计算出的商品总价。`loadUser()` 方法将再次简单地加载从 API 返回的第一个用户，因为我们没有实现健壮的安全基础设施。`loadCart()` 方法将使用 `CartService` 加载当前用户的购物车记录。如果成功返回，我们将它们分配给组件状态，并使用 `calculateTotal()` 函数获取所有购物车记录的总和。在 `loadCart()` 记录中，我们还更新每条购物车记录以跟踪其原始数量。这样做是为了优化我们的客户端代码，如果记录数量相对于原始值没有变化，则不会尝试更新该记录的数量。

# Cart 组件与 CartRecord 组件详解

现在让我们来看一下 `Cart` 组件的 `render()` 方法。`render()` 方法的第一部分将当前的购物车商品映射到一组最终将显示它们的表格行。每一行最终由一个名为 `CartRecord` 的子组件管理。`render()` 方法的第一部分可以在以下代码中看到：

```javascript
var cartRows: any[] = [];
var records: ShoppingCartRecord[] = this.state.items;
if (records && records.length > 0) {
cartRows = records.map((record: ShoppingCartRecord) => {
var rowKey = record.ProductId + "." + record.Quantity;
return  this.rowDeleted(record) }
updateQuantity={ (record) => this.updateQuantity(record) }/>;
});
}
```

在将购物车记录映射到适当标记的函数中，我们首先构建自己的值用作行键。这个值是一个由产品 ID 及其数量组成的字符串。通过使用这两个值的混合体，我们可以绕过 React 在集合中重用键未更改的组件的尝试。这种优化通常很好，但在我们的场景中，当我们重新加载数据并且数量发生变化时，我们希望 React 移除旧行并添加新行。有几种方法可以适应这一点，但生成唯一的行键可以满足我们的目的。接下来，我们生成一些 `CartRecord` 组件，并分配一个键、该行代表的产品（“item”），然后为 `CartRecord` 将触发的几个自定义事件分配一些处理程序：`onRowDeleted` 和 `updateQuantity`。这些事件不是原生的 React 事件，而是我们将在 `CartRecord` 中定义的事件，当用户单击单个产品行上的“更新”或“移除”链接时触发。

如前所述，我们希望将所有数据访问集中在 `Cart` 组件中。`CartRecord` 组件将仅用于显示和基本数据管理。它的实现将响应用户在其单行上的输入，并在需要调用 API 时触发正确的事件。

箭头样式方法的分配将它们作为属性关联到 `CartRecord` 组件中。在 `CartRecord` 组件内部，我们可以使用如下代码调用这些分配的函数（取自 `CartRecord`）：

```javascript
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

如您所见，`CartRecord` 代码可以通过将这些函数作为普通属性（尽管是函数而非数据）访问来执行它们。为了安全并遵循防御性模式，我们首先检查父组件是否已为属性分配了函数，如果是，则执行该函数并将适当的数据作为参数传递。虽然这看起来很简单，但它是 React 中子组件与其父组件之间通信的强大手段。这本质上为子组件提供了在关键操作发生或关键数据更改时触发事件以通知父组件的手段。在此场景中，每个子组件（`CartRecord`）处理其自身“更新”或“移除”链接上的 DOM 点击事件。每一行不是实现完全处理这些操作所需的代码，而是简单地调用适当的事件（`updateQuantity` 或 `removeRow`）并将其当前产品数据向上传递到 `Cart` 组件。

`Cart` 组件的 `render()` 方法中引入的另一个新概念是将元素的样式绑定到任意对象的能力。购物车表格标题的标记如下所示：

```html
Product
Price
Quantity
Available
Total

```

在此标记中，第一列标题（`Product`）具有一个绑定到名为 `columnStyle` 的对象的样式属性。在 `Cart` 组件实现的早期，您会找到一个名为 `columnStyle` 的基本 JavaScript 对象的实现。在此对象中，我们可以定义任意数量的属性和值。这些属性和值将作为样式分配给 `Product` 标题元素。此对象的属性或值可以根据需要计算，React 将实时更新组件的 UI 以反映这些更改。我们应用程序中 `columnStyle` 的实现如下所示：

```javascript
columnStyle = {
width: '70%'
};
```

`Cart` 组件的最后两个关键方法是我们用来处理由每个 `CartRecord` 组件触发的关键操作的方法。这些方法如下所示：

```javascript
rowDeleted(row: ShoppingCartRecord) {
var _service = new CartService();
var _loggingService = new LoggingService();
if (this.state.user != null) {
_service.removeCartRecord(this.state.user.Id, row).then((data) => {
this.loadCart();
}).fail((err) => {
if (err.responseJSON.Error) {
alert(err.responseJSON.Error);
}
_loggingService.logError(err);
});
}
}
updateQuantity(row: ShoppingCartRecord) {
var _service = new CartService();
var _loggingService = new LoggingService();
if (this.state.user != null && row.Quantity != row.OriginalQuantity) {
_service.updateCartRecord(this.state.user.Id, row).then((data) => {
this.loadCart();
}).fail((err) => {
if (err.responseJSON.Error) {
alert(err.responseJSON.Error);
}
_loggingService.logError(err);
});
}
}
```

这两个方法非常相似，都只是验证输入，然后利用 API 包装器向 API 发出相应的调用。API 调用成功后，每个方法都会触发对 `loadCart()` 的新调用。调用 `loadCart()` 会再次触发另一个 API 调用，以从 API 检索完整的购物车。此过程会刷新整个 `Cart` 组件，并构建一个新的 `CartRecord` 组件集合。此过程完成后，React 会将其虚拟 DOM 与当前在浏览器中呈现给用户的内容进行比较。任何更新都会立即重绘。整个过程非常高效。

## CartRecord 组件

我们将要查看的 SpyStore React 中的最后一个组件是 `CartRecord` 组件。如前所述，这个小组件主要负责渲染用户购物车中的单行记录。该组件代表一行，如图 9-15 所示。

由于这个组件非常小，我们直接完整地查看它：

```javascript
import * as React from "react";
import {Link} from "react-router";
export class CartRecord extends React.Component {
componentWillMount() {
this.setState({quantity: -1, item: {}});
}
componentDidMount() {
this.setState({quantity: this.props.item.Quantity, item: this.props.item});
}
quantityUpdated(event) {
var quantity: number = Number(event.target.value);
if (quantity > this.state.item.UnitsInStock) {
quantity = this.state.item.UnitsInStock;
}
else if (quantity

{ this.props.item.ModelName }
{ this.props.item.Description }

${ this.props.item.CurrentPrice.toFixed(2) }

this.quantityUpdated(e) }/>
 this.updateQuantity() }>更新
 this.removeRow() }>移除

{ this.props.item.UnitsInStock }
${ this.props.item.LineItemTotal.toFixed(2) }

}
}
```

# 该组件本身具有非常基本的状态表示：它表示的商品（产品）以及用户购物车中该商品的当前数量。通过 `render()` 方法渲染的用户界面会显示该记录，并允许用户输入新的数量。数量输入的 `onChange` 事件会调用一个名为 `quantityUpdated()` 的方法。在此方法中，我们执行一些基本验证，以确保该值不低于 1 且不超过当前商品的可用数量。

最后，当用户点击“更新”或“移除”按钮时，我们会像之前描述的那样，向 `Cart` 组件触发相应的事件。

总的来说，`CartRecord` 组件的实现非常轻量，正如我们之前所说，我们有意将其设计为仅提供单行记录的可视化表示。与单行记录相关的所有复杂逻辑和功能（超出简单验证的范围）都由更高级别的 `Cart` 组件处理。

## 补充思考

查看所提供的 `SpyStore.React` 实现的源代码，应该能让您很好地理解 React 库的核心概念。它的目标是成为一个用于构建用户界面的强大框架。与 Angular 等其他框架不同，React 保持专注，仅提供与此目标相关的功能。

如果您将第 8 章中开发的 Angular 解决方案的总体架构与本章中开发的 React 解决方案进行比较，您应该会注意到一些主要的相似之处。两个 SpyStore 实现的整体组件结构非常相似。利用 TypeScript 语言构建两个前端强大的客户端实现也是共同的。甚至组件和其他服务的总体组织方式看起来也很相似（正如我们的目标）。

在审视一个项目并开始构思架构和前端解决方案时，无论我们选择使用 Angular 还是 React，我所倾向的概念和核心结构都非常相似。使用这两个框架的诀窍在于，开始将复杂的用户界面视为一系列相互连接的组件，以及它们之间如何交互和共享数据。通过一个健壮的 API 层隔离前端界面与服务器之间的所有通信，这一概念非常普遍，并且无论您使用哪种 UI 框架，其实现方式都完全相同。我们还使用非常一致的开发流程和管道，例如使用 NPM 和 WebPack 等工具。无论是基于 Angular 还是 React 的应用程序，都会使用相同的管道。

虽然我们在本章中没有讨论单元测试，但 React 应用程序基于组件的结构极大地简化了单元测试过程。React 框架本身提供了几个钩子来简化测试，许多 React 团队在诸如 Jasmine ([`https://jasmine.github.io/`](https://jasmine.github.io/)) 或 Jest ([`https://facebook.github.io/jest/`](https://facebook.github.io/jest/)) 等测试运行器中成功测试了他们的 React 应用程序。

如果您现有的应用程序尚未使用 React 编写，您的团队仍可以考虑为新功能采用 React，或者当旧功能需要大量重构以至于更好的 UI 库可能更合适时采用 React。React 的体量及其对构建界面的专注，使其相对容易根据需要集成到现有的 Web 应用程序中。使用 React，您可以真正地挑选和选择如何将一组更模块化的 UI 组件集成到现有的基于 HTML 的结构中。我的团队处理许多遗留项目，这些项目混合了较旧的技术和更新的、更前沿的技术。我们与客户合作，寻找创造性和高效的方法，将这些新框架与更传统的代码一起使用，以利用它们的模式和功能。

关于 React，其社区非常活跃，并且有大量的资源可用。这是 React 和 Angular 都成为开发团队极其可行选择的领域之一。这两个框架都得到了广泛采用，从而带来了现成的培训材料、课程、书籍，以及由拥有实际使用经验的开发者组成的非常活跃的在线社区。除了培训资源之外，还有大量可用的 React 组件和其他包来补充核心框架。如果您发现自己需要一个漂亮的 `DatePicker` 组件，并且您正在使用 React，那么很可能存在许多选项，并且可以通过您现有的 NPM/WebPack 开发流程导入并快速使用。利用一个构建和维护这些包以支持其他 React 开发者的开发社区，是该框架本身如此受欢迎的另一个原因。

React 也获得了 IDE 社区的强力支持。Visual Studio 2017 以及大多数其他流行的 IDE 和源代码编辑器都原生支持 JSX 和 TSX 文件扩展名。这使得开发和调试 React 应用比几年前容易得多。随着该框架的普及，对 React 的整体 IDE 支持也在增长，如今我们能够通过一个非常流畅的开发流程来享受这些好处。

为了帮助你继续学习 React 的旅程，我将为你提供一些可能有用的资源：

*   React 官方网站 ( [`https://facebook.github.io/react/`](https://facebook.github.io/react/) )。在这里你可以找到官方文档和教程。
*   Redux ( [`http://redux.js.org/`](http://redux.js.org/) )。一个用于在 JavaScript 应用（例如使用 Angular 或 React 构建的应用）中高效管理集中式状态的框架。
*   React Native ( [`https://facebook.github.io/react-native/`](https://facebook.github.io/react-native/) )。一个使用 React 构建原生 iOS 和 Android 应用的平台。

## 总结

在本章中，我们使用 Facebook 的 React 框架提供了 SpyStore 电子商务系统的基本实现。在此过程中，我们继续利用了前面章节中开发的 SpyStore API。

在实现 `SpyStore.React` 解决方案时，我们首先使用 Visual Studio 2017、ASP.NET Core、NPM 和 WebPack 建立了一个健壮的开发工作流。配置好该环境后，我们复制了 SpyStore 界面所需的静态资源。

为了建立一个干净的 SpyStore React 实现，我们实现了一组强类型的“包装器”类，以简化 React UI 与 SpyStore API 之间的集成。

最后，我们逐一实现了所有关键的 React 组件，以提供用户与 SpyStore 界面交互所需的必要体验。

## 索引

### A
Angular 2
应用程序初始化
组件
核心概念
事件绑定
插值
属性绑定
路由
服务
结构绑定
模板化
双向数据绑定
Visual Studio
Gulp 设置
NPM 包
项目创建
项目文件
`Startup` 类
TypeScript 设置
ASP.NET Core MVC Web API
属性路由
依赖注入
HTTP 请求
与 .NET Core
NuGet 包
数据访问层
更新与添加
项目模板
路由
运行时实体
“超级”包
URL 模板
Web 应用程序

### B
引导
Bower
命令
文件夹结构
安装 Git
NPM
包
先决条件
搜索包页面
Visual Studio
捆绑与压缩
配置
定义
构建时启用捆绑
JavaScript 文件
.NET Core CLI
生成输出文件
任务运行器资源管理器
Visual Studio 集成

### C
类
编译器设置
`Configure` 方法
`ConfigureServices` 方法
连接策略
构造函数
控制器
与动作
类别
`CategoryController` 类
客户
调试配置文件
格式化响应
`Get` 方法
HTTP Get 命令
HTTP 状态码
`launchsettings.json` 文件
订单
产品
构造函数
`Details` 动作
`Error` 动作
`GetListOfProducts` 辅助方法
`Index` 和 `Featured` 动作
`Search` 动作
`RedirectActionResult`
搜索
购物车
`AddToCart` 动作
`AutoMapper`
构造函数
HTTP get 动作
HTTP post 动作
`Index` 动作
模型绑定
路由
Core MVC Web 应用程序
Bower 包
捆绑
参见 捆绑与压缩
控制器
假身份验证
文件和文件夹
`appsettings.json`
`Configure` 方法
`ConfigureServices` 方法
控制器
JavaScript
`lib` 和 `favicon.ico`
`program.cs`
站点 CSS 和图像文件
`Startup.cs`
视图
`wwwroot`
布局
NuGet 包
项目创建
Razor 视图引擎
路由
表格
URL 模板和默认值
视图
`WebApiCalls` 类
参见 `WebApiCalls` 类
Web 服务定位器
CRUD 操作
并发检查
创建记录
删除记录
`EntityState`
无跟踪查询
读取记录
更新记录

### D
数据访问层
数据创建
`Down()` 方法
外键
初始化器
迁移创建
迁移部署
迁移
模型类
参见 模型类
导航属性
NuGet 包
`ordertotal` 计算字段
仓库
类别
客户

## 接口
- `ICategoryRepo` 接口
- `ICustomerRepo` 接口
- `IOrderDetailRepo` 接口
- `IOrderRepo` 接口
- `IProductRepo` 接口
- `IShoppingCartRepo` 接口
- `Repository interface` 仓库接口

## 类与模型
- `InvalidQuantityException` 异常
- `order` 订单
- `OrderDetail` 订单详情
- `product` 产品
- `ShoppingCartRecords` 购物车记录
- `DbContext` 类
- `DbSet<T>` 集合类型
- `StoreContext` 类
- `entitybase` 类
- `category model class` 类别模型类
- `category model` 类别模型
- `customer model` 客户模型
- `order detail model` 订单详情模型
- `order model` 订单订单模型
- `product model` 产品模型
- `shopping cart record model` 购物车记录模型
- `Model classes` 模型类

## 方法与操作
- `Up()` 方法
- `Down()` 方法
- `CRUD` 操作
- `configure` 方法
- `ConfigureServices` 方法
- `constructor` 构造函数
- `loadFeaturedProducts()` 方法
- `refreshProducts()` 方法
- `render()` 方法
- `setState()` 方法
- `addToCart` 方法

## 概念与特性
- `View models` 视图模型
- `Data access layer` 数据访问层
- `Dependency injection (DI)` 依赖注入
- `Display` 特性
- `convention` 约定
- `data annotations support` 数据注解支持
- `stored procedures and functions` 存储过程和函数
- `Exception filters` 异常筛选器
- `Fake authentication` 伪身份验证
- `Foreign keys` 外键
- `Generics` 泛型
- `Inheritance` 继承
- `Interfaces` 接口
- `Interpolation` 插值
- `Model binding` 模型绑定
- `Model-View-Controller (MVC)` 模型-视图-控制器
- `Modules` 模块
- `Navigation properties` 导航属性
- `Object Relational Mapping (ORM)` 对象关系映射
- `Routing` 路由
- `Fluent API` 流畅 API

## 项目与数据库
- `SpyStore.DAL` 项目
- `SpyStore` 数据库
- `SpyStore Angular 2`
- `SpyStoreExceptionFilter` 异常筛选器
- `NuGet` 包
- `framework migrations` 框架迁移
- `Migrations` 迁移
- `creating and executing` 创建和执行
- `removal` 移除
- `SQL scripts creation` SQL 脚本创建
- `update` 更新
- `connection strategy` 连接策略
- `testing` 测试
- `action` 操作
- `benefits` 优势
- `copying files` 复制文件
- `dependencies` 依赖项
- `installation` 安装
- `nested tasks` 嵌套任务
- `Task Runner Explorer` 任务运行程序资源管理器
- `adding project` 添加项目
- `adding SpyStore` 添加 SpyStore
- `creation` 创建
- `file globbing` 文件通配
- `target framework, update` 目标框架，更新
- `add routing` 添加路由
- `app component` 应用组件
- `and components to app module` 以及将组件添加到应用模块
- `creating route` 创建路由
- `product component` 产品组件
- `angular bootstrap` Angular 引导
- `app module` 应用模块
- `app root components` 应用根组件
- `cart page` 购物车页面
- `cart record component` 购物车记录组件
- `cart route` 购物车路由
- `components` 组件
- `checkout process` 结账流程
- `base repository` 基础仓库
- `category repository` 类别仓库
- `Running application` 运行应用程序
- `Solution and projects` 解决方案和项目
- `project creation` 项目创建
- `project files` 项目文件
- `wwwroot folder` wwwroot 文件夹

## 技术栈与工具
- `Entity Framework Core`
- `EF 6.x`
- `Gulp`
- `Bower`
- `NPM`
- `Node.js`
- `Chocolatey package manager` Chocolatey 包管理器
- `executable packages` 可执行包
- `locally vs. globally, install` 本地安装与全局安装
- `manual installation` 手动安装
- `project creation` 项目创建
- `saving project dependencies` 保存项目依赖项
- `Visual Studio set up` Visual Studio 设置
- `SystemJS`
- `WebPack`
- `JavaScript application tools` JavaScript 应用程序工具
- `command` 命令
- `folder structure` 文件夹结构
- `installing Git` 安装 Git
- `prerequisites` 先决条件
- `search packages page` 搜索包页面
- `Visual Studio`
- `.NET Core Command Line Interface (CLI)` .NET Core 命令行界面
- `Core MVC Web applications` Core MVC Web 应用程序
- `packages restoring` 包还原
- `CLI`
- `manually` 手动
- `PMC`
- `project reference` 项目引用
- `Package Manager Console (PMC)` 包管理器控制台
- `Razor View Engine` Razor 视图引擎
- `React`
- `cart component` 购物车组件
- `CartRecord component` 购物车记录组件
- `CategoryLinks component` 类别链接组件
- `Initial components` 初始组件
- `models` 模型
- `ProductDetail component` 产品详情组件
- `products component` 产品组件
- `built-in methods` 内置方法
- `interface` 接口
- `ProductService` 产品服务
- `project folder` 项目文件夹
- `services` 服务
- `solution` 解决方案
- `Startup class` Startup 类
- `TypeScript setup` TypeScript 设置
- `configuration` 配置
- `loader` 加载器
- `paths` 路径
- `plugins section` 插件部分
- `production` 生产环境
- `resolve section` 解析部分
- `TypeScript code` TypeScript 代码
- `Startup services` 启动服务
- `program.cs` 文件
- `appsettings.json` 文件
- `Startup.cs`
- `controllers` 控制器


## C
connecting to service 连接到服务

## P
product detail route 产品详情路由

product details component 产品详情组件

product details page 产品详情页面

## R
root app component 根应用组件

root page 根页面

route parameters 路由参数

## S
search page 搜索页面

SpyStore 数据库

SpyStore MVC application SpyStore MVC 应用程序

controller 控制器

orders 订单

products 产品

shopping cart 购物车

running application 运行应用程序

validation 验证

请参阅验证

View Components 视图组件

请参阅视图组件

SpyStore.React solution SpyStore.React 解决方案

请参阅 React

`StoreContext` 类

Stored procedures and functions 存储过程和函数

“Super” packages “超级”包

SystemJS

## T
Tag Helpers 标记帮助程序

anchor 锚点

built-in tag 内置标记

custom 自定义

environment 环境

form 表单

HTML Helper HTML 帮助程序

image 图像

input 输入

link and script 链接和脚本

select 选择

TextArea 文本区域

validation 验证

Transpiler 转译器

TypeScript

adding files 添加文件

classes 类

compiler settings 编译器设置

`currentPrice` method `currentPrice` 方法

`CustomerAnonymous.ts`

datatypes 数据类型

debugging 调试

ECMAScript features ECMAScript 特性

generics 泛型

inheritance 继承

interfaces 接口

`loadProducts` method `loadProducts` 方法

modules 模块

NPM 包

product interface 产品接口

product list 产品列表

project creation 项目创建

adding HTML page 添加 HTML 页面

compiler options 编译器选项

NuGet package manager NuGet 包管理器

template selection 模板选择

`tsconfig.json` 文件

SPAs 单页应用程序

transpiler 转译器

## U
Unit testing 单元测试

category record 类别记录

adding 添加

delete 删除

retrieve 检索

update 更新

`CategoryTests` 类

concurrency checking 并发检查

creating and running 创建和运行

CRUD 操作

`Up()` 方法

## V
Validation 验证

client side 客户端

server side 服务端

View Components 视图组件

Add to Cart 添加到购物车

Cart 购物车

client side code 客户端代码

custom tag helpers 自定义标记帮助程序

Details view 详情视图

display template 显示模板

editor template 编辑器模板

Index view 索引视图

layout view 布局视图

Login Partial View 登录分部视图

orders 订单

products view 产品视图

server side code 服务端代码

shared folder 共享文件夹

Update partial view 更新分部视图

validation scripts 验证脚本

View models 视图模型

cart record 购物车记录

order detail 订单详情

Product and Category 产品和类别

Views 视图

`CartViewModelBase`

folder 文件夹

partial 分部

`ProductAndCategoryBase`

Razor View Engine Razor 视图引擎

sending data 发送数据

strongly typed 强类型

Visual Studio

CLI

installation 安装

launch settings 启动设置

.NET Core SDKs .NET Core SDK

## W, X, Y, Z
`WebApiCalls` 类

Base class 基类

Base HTTP delete calls 基础 HTTP 删除调用

Base HTTP Get calls 基础 HTTP 获取调用

Base HTTP Post and Put calls 基础 HTTP 发布和放置调用

class creation 类创建

DI container DI 容器

`IWebApiCalls` 接口

WebPack

app component 应用组件

configuration 配置

loader 加载器

NPM

`package.json` 文件

paths 路径

plugins section 插件部分

production 生产环境

resolve section 解析部分

TypeScript code TypeScript 代码

`wwwroot` folder `wwwroot` 文件夹
