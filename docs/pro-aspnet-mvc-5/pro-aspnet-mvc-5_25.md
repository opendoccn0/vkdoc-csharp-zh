# 文档排版

`@foreach (var link in Model) {
    @Html.RouteLink(link, new {
        controller = "Product",
        action = "List",
        category = link,
        page = 1
    }, new {
        @class = (horizontal ? "btn btn-default btn-sm"
            : "btn btn-block btn-default btn-lg" )
            + (link == ViewBag.SelectedCategory ? " btn-primary" : "")
    })
}`

`</div>`

消除重复的代价是视图变得更加复杂，需要能够生成两种方向的按钮，至于采用哪种方法则取决于个人偏好。如果你和我一样倾向于避免重复，那么这段代码展示了几种可应用于视图的有用特性。

第一个特性是能够直接从视图中访问路由信息。`ViewContext` 属性提供了当前正在处理的请求的状态信息，包括路由信息的细节，如下所示：

```
...
bool horizontal = ((bool)(ViewContext.RouteData.Values["horizontalLayout"] ?? false));
...
```

第二个特性是能够在视图中创建局部变量。之所以能做到这一点，是因为 Razor 视图会被编译成类（我在第 20 章中对此进行了描述），我创建了一个名为 `horizontal` 的局部变量，这样就不必在整个代码中反复检查路由数据来确定视图当前使用的是哪种方向。

![image](img/sq.jpg) **警告** 局部变量应谨慎使用，因为这会滑向创建难以维护和测试的视图的陡坡，但有时我会在类似这种情况下使用它们，将其视为简化视图的可接受代价。

一个相关的特性是 Razor 会根据变量有条件地设置属性。我在视图中将一串类名定义为局部变量，如下所示：

```
...
string wrapperClasses = horizontal ? "btn-group btn-group-sm btn-group-justified" : null;
...
```

`wrapperClasses` 变量的值要么是我用于水平布局的类名字符串，要么是 `null`。我将此变量应用于 `class` 属性，如下所示：

```
...
<div class="@wrapperClasses">
...
```

当变量为 `null` 时，Razor 足够智能，会完全移除 `div` 元素中的 `class` 属性，生成如下元素：

```
<div>
```

当变量不为 `null` 时，Razor 会插入该值并保留 `class` 属性，产生如下结果：

```
<div class="btn-group btn-group-sm btn-group-justified">
```

这是一种将 C# 特性与 HTML 语义相匹配的好方法，在编写复杂视图时非常有用，因为它不会将 `null` 值插入属性，也不会生成空属性，而空属性可能会给 CSS 选择器（以及使用属性选择元素的 JavaScript 库，如 jQuery）带来问题。

![image](img/sq.jpg) **注意** 条件属性适用于任何变量，而不仅仅是在视图中定义的变量。这意味着你可以将此特性应用于模型属性和视图包。

为了使用我整合后的视图，我需要修改 `Nav` 控制器中的 `Menu` 操作方法，如清单 10-8 所示。

**清单 10-8.** 更新 NavController.cs 文件中的 Menu 操作方法

```
...
public PartialViewResult Menu(string category = null) {

ViewBag.SelectedCategory = category;

IEnumerable<string> categories = repository.Products
                    .Select(x => x.Category)
                    .Distinct()
                    .OrderBy(x => x);

return PartialView("FlexMenu", categories);
}
...
```

我移除了接收方向的参数，并修改了对 `PartialView` 方法的调用，以便始终选择 `FlexMenu` 视图。这些更改的结果不会改变内容的布局或响应式设计的效果，但确实消除了视图中的重复，并且意味着你可以从 Visual Studio 项目中删除 `Menu.cshtml` 和 `MenuHorizontal.cshtml` 视图。现在，分类筛选按钮的两种方向都由 `FlexMenu.cshtml` 视图生成。

## 响应式设计的局限性

将响应式设计作为支持移动客户端的方式存在一些问题。首先，你最终会重复大量内容并将其发送到服务器，以便在不同场景下显示。你在上一节中已经看到了这一点，布局生成的 HTML 包含了页面标题和分类筛选按钮的多组元素。这些额外的元素在每次请求中并不多，但对于一个繁忙的应用程序来说，整体效果是所需配置的带宽急剧增加，从而导致运营成本相应上升。

第二个问题是响应式设计可能很繁琐，并且需要大量的测试才能做好。并非所有设备都能正确处理实现响应式设计的基础 CSS 特性（称为*媒体查询*），除非你非常彻底和仔细，否则最终你的应用程序会在每台设备上都提供尚可的体验，但在任何设备上都不出色，这是一种因平均处理所有设备特性而产生的平淡无奇。

如果运用得当，响应式设计会很有用，但它很容易导致应用程序充满妥协，无法为任何目标用户提供良好的体验。

## 创建移动端专属内容

响应式设计向所有设备提供相同的内容，并使用 CSS 来确定这些内容应如何呈现，这个过程不涉及应用程序的服务器端部分，并且假设你希望将所有设备视为同一基本主题的变体。另一种方法是使用服务器评估客户端浏览器的能力，并向不同类型的客户端发送不同的 HTML。如果你希望在桌面端和（例如）平板电脑上呈现应用程序完全不同的方面，这种方法效果很好。

![image](img/sq.jpg) **注意** 你不必在响应式设计和移动端专属内容之间做出选择，在大多数项目中，你需要同时使用两者才能在目标设备上获得良好效果。例如，你可以决定专门为平板电脑创建内容，并使用响应式设计来创建大多数平板电脑支持的水平方向和垂直方向。

MVC 框架支持一个称为*显示模式*的特性，它允许你根据发起请求的客户端创建不同的视图，这是 ASP.NET 框架提供的一个特性。我在我的《Pro ASP.NET MVC 5 Platform》一书中深入解释了如何创建和管理显示模式，但对于 SportsStore 应用程序，我将使用最简单的显示模式形式，即将所有移动设备视为相同。我的目标是使用流行的 jQuery Mobile 库为移动设备提供体验，同时为桌面设备保留现有内容。

![image](img/sq.jpg) **注意** 本书不会详细介绍 jQuery Mobile，仅演示如何使用它来提供移动端专属内容。有关 jQuery Mobile 的完整详细信息，请参阅我由 Apress 出版的《Pro jQuery 2.0》一书。

### 创建移动端布局

要创建移动端专属内容，我只需创建后缀为 `.Mobile.cshtml` 的视图和布局即可。我在 `Views/Shared` 文件夹中创建了一个名为 `_Layout.Mobile.cshtml` 的新布局，其内容如清单 10-9 所示。



![image](img/sq.jpg) **注意** 由于视图名称包含一个额外的句点，你需要通过右键单击 `Shared` 文件夹，然后从弹出菜单中选择“添加”![image](img/arrow.jpg)“MVC 5 布局页 (Razor)”来创建该视图。

***列表 10-9***。`_Layout.Mobile.cshtml` 文件的内容

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet"
          href="http://code.jquery.com/mobile/1.3.2/jquery.mobile-1.3.2.min.css" />
    <script src="http://code.jquery.com/jquery-1.9.1.min.js"></script>
    <script
          src="http://code.jquery.com/mobile/1.3.2/jquery.mobile-1.3.2.min.js"></script>
    <title>@ViewBag.Title</title>
</head>
<body>
    <div data-role="page" id="page1">
        <div data-theme="a" data-role="header" data-position="fixed">
            <h3>SportsStore</h3>
            @Html.Action("Menu", "Nav")
        </div>
        <div data-role="content">
            <ul data-role="listview" data-divider-theme="b" data-inset="false">
                @RenderBody()
            </ul>
        </div>
    </div>
</body>
</html>
```

此布局使用了 jQuery Mobile，我通过内容分发网络（CDN）获取它，这样就不必为所需的 JavaScript 和 CSS 文件安装 NuGet 包。

![image](img/sq.jpg) **注意** 我创建移动端专用视图只是浅尝辄止，因为我使用的是与桌面客户端相同的控制器和操作方法。拥有独立的视图允许你引入不同的控制器，这些控制器专用于特定客户端，并且可以用来为不同类型的客户端创建完全不同的特性和功能。

MVC 框架会自动识别移动客户端，并在渲染视图时使用 `_Layout.Mobile.cshtml` 文件，无缝替换用于其他客户端的 `_Layout.cshtml` 文件。你可以在图 10-7 中看到这一更改的影响。

![9781430265290_Fig10-07.jpg](img/9781430265290_Fig10-07.jpg)

图 10-7。在 SportsStore 应用程序中创建移动布局的效果

你可以看到布局有所不同，但整体效果一团糟，这是因为我需要为处理请求的主视图以及用于类别筛选按钮的部分视图创建移动版本。

## 创建移动端视图

我将从类别筛选开始，这意味着在 `Views/Nav` 文件夹中创建一个名为 `FlexMenu.Mobile.cshtml` 的视图，其内容如列表 10-10 所示。

***列表 10-10***。`FlexMenu.Mobile.html` 文件的内容

```
@model IEnumerable<string>

<div data-role="navbar">
    <ul>
        @foreach (var link in Model) {
            <li>
                @Html.RouteLink(link, new {
                    controller = "Product",
                    action = "List",
                    category = link,
                    page = 1
                }, new {
                    data_transition = "fade",
                    @class = (link == ViewBag.SelectedCategory
                        ? "ui-btn-active" : null)
                })
            </li>
        }
    </ul>
</div>
```

此视图使用 Razor 的 `foreach` 表达式为产品类别生成 `li` 元素，生成的元素按照 jQuery Mobile 对页面顶部导航栏的预期方式进行组织。你可以在图 10-8 中看到效果。

![9781430265290_Fig10-08.jpg](img/9781430265290_Fig10-08.jpg)

图 10-8。创建移动端专用视图的效果

![image](img/sq.jpg) **注意** jQuery Mobile 依赖数据属性来格式化元素。数据属性以 `data-` 为前缀，在成为 HTML5 标准的正式部分之前，多年来一直是一种非官方的自定义属性定义方式。在列表中，我需要向 `li` 元素添加一个 `data-transition` 属性，但我不能将 `data-transition` 用作匿名对象的属性名，因为这将是一个 C# 表达式。问题在于连字符，Razor 通过将属性名中的下划线转换为属性名中的连字符来解决这个问题，这样我就可以在列表中使用 `data_transition`，并在生成的元素上获得一个 `data-transition` 属性。

产品信息仍然一团糟，但类别按钮现在由新的移动端专用视图生成。值得花点时间思考一下 MVC 框架是如何渲染图 10-8 中的内容的。

来自浏览器的 HTTP 请求指向 `Product` 控制器中的 `List` 操作方法，该方法告诉 MVC 框架渲染 `List.cshtml` 视图文件。MVC 框架知道请求来自移动浏览器，因此它开始查找移动端专用视图。没有 `List.Mobile.cshtml`，因此改为处理 `List.cshtml` 文件。此视图依赖于 `_Layout.cshtml` 文件，但 MVC 框架注意到有一个移动端专用版本可用，因此它改用 `_Layout.Mobile.cshtml`。布局需要 `FlexMobile.cshtml` 文件，但该文件也有一个移动版本，依此类推。

结果是，对浏览器的响应是由移动端专用视图和通用视图混合生成的，MVC 框架使用最具体的可用视图文件，但在需要时无缝回退。

### 示例中的两个问题

本章的示例旨在演示 MVC 框架如何提供移动端专用内容，但如果我不指出此示例给 SportsStore 应用程序带来的两个潜在严重问题，那就是我的失职了。

第一个问题是，我在移动端视图中提供的功能少于桌面端视图。例如，页面标题中没有购物车摘要。我省略了一些功能以简化必须进行的更改，但我建议不要向*任何*设备提供缩减的功能，除非存在阻止设备支持该功能的技术限制。移动设备的能力日益增强，许多用户只会通过移动浏览器访问你的应用程序。你可以认为移动访问是桌面使用的补充的日子已经过去了。

第二个问题是，我没有给用户提供切换回桌面布局的机会。不要低估那些宁愿在移动设备上使用桌面布局的用户数量，即使这在较小的屏幕上可能有点不便，需要一些缩放和滚动。例如，一些移动设备允许连接更大的显示器，而 ASP.NET 框架用于识别移动设备的机制很少能检测到这一点。你应该始终让移动用户选择他们接收的布局。

这两个问题都不会阻止我部署应用程序，但它们正是困扰移动 Web 应用程序用户的那种挫败感。移动设备将是任何现代 Web 应用程序的重要组成部分，你应该采取一切预防措施，为这一重要用户群体提供良好的用户体验。

我的最后一个更改是创建生成产品摘要的视图的移动端专用版本。我在 `Views/Shared` 文件夹中创建了一个名为 `ProductSummary.Mobile.cshtml` 的视图文件，其内容如列表 10-11 所示。

***列表 10-11***。`ProductSummary.Mobile.cshtml` 文件的内容



```html
@model SportsStore.Domain.Entities.Product

<div data-role="collapsible" data-collapsed="false" data-content-theme="c">
    <h2>
        @Model.Name
    </h2>
    <div class="ui-grid-b">
        <div class="ui-block-a">
            @Model.Description
        </div>
        <div class="ui-block-b">
            <strong>(@Model.Price.ToString("c"))</strong>
        </div>
        <div class="ui-block-c">
            @using (Html.BeginForm("AddToCart", "Cart")) {
                @Html.HiddenFor(x => x.ProductID)
                @Html.Hidden("returnUrl", Request.Url.PathAndQuery)
                <input type="submit" data-inline="true"
                       data-mini="true" value="Add to cart" />
            }
        </div>
    </div>
</div>
```

此视图使用了一个 jQuery Mobile 小部件，允许用户展开和折叠内容区域。这并不是展示产品信息的理想方式，但它很简单，而且我在本节中的重点是移动端特定内容，而非 jQuery Mobile 库。你可以在图 10-9 中看到这个新视图的效果。

![9781430265290_Fig10-09.jpg](img/9781430265290_Fig10-09.jpg)

图 10-9. 移动端特定视图的效果

当然，在一个真实项目中，我会继续创建显示分页链接、购物车和结账表单的移动端特定视图版本。但我不会这样做，因为你已经了解了 MVC 框架如何让你针对移动设备进行开发。

## 总结

在本章中，我向你展示了处理移动设备的两种技术：响应式设计和移动端特定内容。响应式设计与 MVC 框架没有直接关系，它向所有浏览器发送相同的内容，让它们自行决定如何处理。但正如我所演示的，视图的工作方式存在一些限制，需要仔细思考，而一些巧妙的 Razor 特性可以简化整个过程。

创建移动端特定内容是 MVC 框架积极参与的事情，它会自动应用可用的移动端特定视图和布局，并将它们无缝地融入到为客户端渲染 HTML 的过程中。在下一章中，我将添加管理 SportsStore 产品目录所需的基本功能。

