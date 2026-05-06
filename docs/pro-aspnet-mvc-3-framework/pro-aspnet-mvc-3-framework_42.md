# 第 15 章 ■ 视图

此示例从源对象中为第一列选取了 `Name` 属性，并指定列标题为 `Item`，CSS 样式为 `textCol`。第二列是 `Price` 属性，我们对该列进行了格式化，使数值以美元货币金额形式显示。

表 15-10 描述了可传递给 `Column` 方法的参数。

**表 15-10.** `WebGrid.Column` 方法的参数

| 参数           | 描述                                                         |
| -------------- | ------------------------------------------------------------ |
| `CanSort`      | 启用或禁用此列的排序功能                                     |
| `ColumnName`   | 要在该列中显示的源对象的属性或字段                           |
| `Format`       | 指定用于格式化数据的 `Func`                                  |
| `Header`       | 设置该列的标题文本                                           |
| `Style`        | 设置该列的 CSS 样式                                          |

清单 15-24 中视图的输出结果如图 15-6 所示。我们添加了一些 CSS 样式，以匹配在 `GetHtml` 方法中分配给各个元素的样式。

![图 15-6 使用 WebGrid 帮助器的结果](img/index-521_1.png)

如果你点击任一列标题或表格底部的导航链接，就能看到 `WebGrid` 帮助器的拿手好戏。`WebGrid` 会自动设置行的排序和分页功能。

例如，如果你点击底部的导航链接 `2`，页面将重新加载并显示下一组数据。

`WebGrid` 通过再次调用操作方法（但附带一些额外参数）来支持这些功能。当你点击 `2` 链接时，浏览器会显示以下 URL：

```
http://localhost:1223/Home/Grid?sortdir=ASC&page=2
```

可以看到，URL 中包含了 `sortdir` 和 `page` 的查询字符串值。这些值会被我们的操作方法忽略，但会被我们在视图中创建的 `WebGrid` 对象检测并处理。

> **提示：** 请记住，每当用户点击列标题或导航链接时，操作方法都会被调用。这意味着表格中要显示的数据会从存储库中检索出来，而除当前页之外的所有数据都会被丢弃。如果操作存储库是一项开销很大的操作，那么在使用 `WebGrid` 帮助器时，应考虑缓存数据。

我们喜欢 `WebGrid` 帮助器，但不喜欢在视图中定义 `WebGrid` 对象——这感觉像是应该在操作方法中完成的事情。为此，我们倾向于创建 `WebGrid` 并通过 `ViewBag` 将其传递给视图，如下所示：

```csharp
public ActionResult Grid() {
    IEnumerable<Product> productList = new List<Product> {
        new Product {Name = "Kayak", Category = "Watersports", Price = 275m},
        new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95m},
        new Product {Name = "Soccer ball", Category = "Football", Price = 19.50m},
        new Product {Name = "Corner flags", Category = "Football", Price = 34.95m},
        new Product {Name = "Stadium", Category = "Football", Price = 79500m},
        new Product {Name = "Thinking cap", Category = "Chess", Price = 16m}
    };

    ViewBag.WebGrid = new WebGrid(source: productList, rowsPerPage: 4);
    return View(productList);
}
```

然后，我们在视图中检索它，如下所示：

```html
@model IEnumerable<DynamicData.Models.Product>

@{ var grid = (WebGrid)ViewBag.WebGrid;}

@grid.GetHtml(
    tableStyle: "grid",
    headerStyle: "header",
    rowStyle: "row",
    footerStyle: "footer",
    alternatingRowStyle: "altRow",
    columns: grid.Columns (
        grid.Column("Name", "Item", style:"textCol"),
        grid.Column("Price", style: "numberCol",
            format: @<text>$@string.Format("{0:F2}", item.Price) </text>)
    ))
```

我们仍然在视图中定义了一个局部变量，因为在设置列时需要在 `WebGrid` 对象上调用方法。两种方法之间没有特别的优劣之分，但我们倾向于尽可能保持视图的简洁。

### 使用图表帮助器

顾名思义，图表帮助器用于生成图表和图形。这是另一个你可以在 MVC 框架应用程序中使用的 ASP.NET Web Forms 控件（因此使用起来略显笨拙）。与其他帮助器不同，图表帮助器生成的是图像而非 HTML。

图表帮助器拥有众多选项，可以显示各种不同的图表类型和样式——数量之多，以至于本书只能给你做一个最简短的介绍。要了解更多关于此帮助器的功能，最好的方法是通过实践探索。MSDN 上关于 MVC 的部分细节描述较少，但 Web Forms 中关于 `Chart` 控件的介绍更有帮助。使用图表帮助器最简单的方法是定义一个返回 `void` 的操作方法，如清单 15-25 所示。

**清单 15-25.** 使用图表帮助器

```csharp
public void ChartImage() {
    IEnumerable<Product> productList = new List<Product> {
        new Product {Name = "Kayak", Category = "Watersports", Price = 275m},
        new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95m},
        new Product {Name = "Soccer ball", Category = "Football", Price = 19.50m},
        new Product {Name = "Corner flags", Category = "Football", Price = 34.95m},
        new Product {Name = "Stadium", Category = "Football", Price = 150m},
        new Product {Name = "Thinking cap", Category = "Chess", Price = 16m}
    };

    Chart chart = new Chart(400, 200,
        @"<Chart BackColor=""Gray"" BackSecondaryColor=""WhiteSmoke""
            BackGradientStyle=""DiagonalRight"" AntiAliasing=""All""
            BorderlineDashStyle = ""Solid"" BorderlineColor = ""Gray"">
            <BorderSkin SkinStyle = ""Emboss"" />
            <ChartAreas>
                <ChartArea Name=""Default"" _Template_=""All"" BackColor=""Wheat""
                    BackSecondaryColor=""White"" BorderColor=""64, 64, 64, 64""
                    BorderDashStyle=""Solid"" ShadowColor=""Transparent"">
                </ChartArea>
            </ChartAreas>
        </Chart>");

    chart.AddSeries(
        chartType: "Column",
        yValues: productList.Select(e => e.Price).ToArray(),
        xValue: productList.Select(e => e.Name).ToArray()
    );

    chart.Write();
}
```

![图像 157](img/index-524_1.jpg)

我们创建了一个 `Product` 对象序列作为图表的数据。我们降低了 `Stadium` 产品的价格，这样在显示图表时它就不会显得过于突出。

我们首先创建一个 `Chart` 对象。前两个构造函数参数是我们想要生成的图像的宽度和高度，以像素为单位。第三个参数比较棘手。图表的几乎所有配置选项都通过一个 XML 文档来表达。底层的图表组件功能极其丰富。它支持 35 种不同的图表样式，可以渲染 2D 和 3D 图表，并且几乎允许配置图表外观的每一个方面。不幸的是，所有这些复杂性最终都体现在 XML 文件及其数百个选项中。

创建 `Chart` 对象后，我们可以使用 `AddSeries` 方法添加单个数据系列。在这个例子中，我们只有一个数据系列，即 `Product` 对象的价格。我们使用 `chartType` 参数指定图表类型，并使用 LINQ 选择我们想要的属性来设置 X 轴和 Y 轴的值。请注意，我们将 LINQ 查询的结果转换为数组以执行查询。

关键方法是 `Chart.Write`，它直接将图表作为图像生成到响应中。

清单 15-25 中的示例生成的图像如图 15-7 所示。

![图 15-7 使用图表帮助器创建简单图表](img/index-524_1.jpg)

将图表包含在网页中最简单的方法是通过分部视图，我们将在本章后面详细描述。

### 使用其他内置帮助器

我们已经介绍了最常用的内置帮助器，但还有其他可用的帮助器。这些在表 15-11 中进行了描述。

**表 15-11.** 其他内置帮助器

| 帮助器      | 描述                                                         |
| ----------- | ------------------------------------------------------------ |
| `Crypto`    | 提供对常见加密哈希函数的访问                                  |
| `WebMail`   | 通过 SMTP 发送电子邮件，如 `PartyInvites` 应用程序中所用      |
| `Json`      | 提供 JSON 序列化/反序列化功能                                 |



### 编码与解码 JSON 数据

### ServerInfo

提供关于服务器的信息

### WebImage

加载图像并执行基本的图像处理

我们没有提供这些辅助器的示例，原因是我们认为你不应该使用它们。这些辅助器源自其他技术（例如 WebMatrix 和 ASP.NET Web Forms），它们执行的操作我们认为更适合在操作方法中作为代码来处理（`WebMail` 辅助器是个例外，我们在第 3 章中演示过）。例如，如果需要生成 JSON 数据，我们更倾向于使用第 12 章中描述的 `JsonResult` 操作结果类型。当需要执行加密功能时，我们更倾向于在操作方法内部使用 .NET Framework 提供的广泛加密支持。

**提示** MVC 源代码（可从 [`codeplex.com/aspnet`](http://codeplex.com/aspnet) 下载）在 `Microsoft.Web.Helpers` 程序集中包含了一些额外的辅助器。这些辅助器包括用于集成搜索引擎、网络分析服务、社交网络等的辅助器。

## 第 15 章：视图

### 使用节

Razor 引擎支持*节*的概念，它允许你在布局中提供内容区域。Razor 节让你能更精确地控制视图的哪些部分插入到布局中以及它们的位置。清单 15-26 展示了一个定义了一些节的视图。

*清单 15-26. 在视图中定义一个节*

```
@{
    ViewBag.Title = "Index";
}

<h4>这是视图</h4>

@section Header {
    @foreach (string str in new [] {"Home", "List", "Edit"}) {
        <div style="float:left; padding:5px">
            @Html.ActionLink(str, str)
        </div>
    }
    <div style="clear:both" />
}

<h4>这是位于页眉节和页脚节之间的视图内容</h4>

@section Footer {
    <h4>这是页脚</h4>
}

<h4>这是视图的再次出现</h4>
```

你可以使用 Razor 的 `@section` 标签后跟节名称来创建节。在我们的示例中，我们创建了名为 `Header` 和 `Footer` 的节。节的主体只是 Razor 语法和静态标记的一个片段。

清单 15-27 展示了一个使用我们新节的布局。

*清单 15-27. 在布局中使用节*

```
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.Title</title>
    <link href="@Url.Content("~/Content/Site.css")" rel="stylesheet" type="text/css" />
    <script src="@Url.Content("~/Scripts/jquery-1.4.4.min.js")" type="text/javascript"></script>
</head>
<body>
    @RenderSection("Header")
    <h4>这是位于页眉和主体之间的布局内容</h4>
    @RenderBody()
    <h4>这是位于主体和页脚之间的布局内容</h4>
    @RenderSection("Footer")
</body>
</html>
```

我们使用 `RenderSection` 辅助器将节的内容插入到布局中，并传入节的名称。视图中未包含在节中的部分可通过 `RenderBody` 辅助器获取。该辅助器会插入视图中所有未包含在 `@section` 块中的内容，这就是为什么我们在清单 15-27 中将 `Header` 和 `Footer` 节与其余内容混合在一起的原因。

图 15-8 展示了布局和视图的渲染方式。你可以看到节是如何从视图中提取出来，并显示在布局中 `RenderSection` 辅助器出现的位置。同时请注意，`RenderBody` 辅助器插入了所有围绕节的内容。

*图 15-8. 渲染带有节的布局*

**注意** 视图只能定义布局中引用的节。如果你在视图中定义了布局中没有对应 `@RenderSection` 辅助器调用的节，MVC 框架将抛出异常。

将节与视图的其余部分混合在一起并不常见。惯例是将节定义在视图的开头或结尾，以便更容易看出哪些内容区域将被视为节，哪些将被 `RenderBody` 辅助器捕获。另一种方法是完全用节来定义视图，包括一个用于主体的节，如清单 15-28 所示。

*清单 15-28. 用 Razor 节定义视图*

```
@{
    ViewBag.Title = "Index";
}

@section Header {
    @foreach (string str in new [] {"Home", "List", "Edit"}) {
        <div style="float:left; padding:5px">
            @Html.ActionLink(str, str)
        </div>
    }
    <div style="clear:both" />
}

@section Body {
    <h4>这是主体节</h4>
}

@section Footer {
    <h4>这是页脚</h4>
}
```

我们发现这能使视图更清晰，并减少无关内容被 `RenderBody` 捕获的可能性。当然，我们可以使用 `RenderSection("Body")` 来代替 `RenderBody`，如清单 15-29 所示。

*清单 15-29. 使用 `RenderSection("Body")` 定义视图*

```
...
<body>
    @RenderSection("Header")
    <h4>这是位于页眉和主体之间的布局内容</h4>
    @RenderSection("Body")
    <h4>这是位于主体和页脚之间的布局内容</h4>
    @RenderSection("Footer")
</body>
...
```

### 测试节是否存在

你可以从布局中检查视图是否定义了特定的节。这是一种有用的方法，可以在视图不需要或不想提供特定内容时为节提供默认内容。清单 15-30 提供了一个示例。

*清单 15-30. 检查视图中是否定义了节*

```
...
@if (IsSectionDefined("Footer")) {
    @RenderSection("Footer")
} else {
    <h4>这是默认的页脚</h4>
}
...
```

`IsSectionDefined` 辅助器接受要检查的节名称，如果正在渲染的视图定义了该节，则返回 `true`。在示例中，我们使用此辅助器来确定当视图未定义 `Footer` 节时是否应渲染一些默认内容。

### 渲染可选节

另一种测试节是否定义的方法是使节成为可选的，如清单 15-31 所示。

*清单 15-31. 渲染可选节*

```
...
<body>
    @RenderSection("Header")
    <h4>这是位于页眉和主体之间的布局内容</h4>
    @RenderSection("Body")
    <h4>这是位于主体和页脚之间的布局内容</h4>
    @RenderSection("Footer", false)
</body>
...
```

`RenderSection` 的重载版本接受一个参数，用于指定节是否是必需的。通过传入 `false`，我们使节成为可选的，这样如果视图定义了 `Footer` 节，布局将包含其内容，但如果未定义，也不会抛出异常。

### 使用分部视图

我们经常需要在多个不同的地方使用相同的 Razor 标记片段。为了避免重复标记，我们使用*分部视图*。这些是包含标记片段的独立视图文件，可以包含在其他视图中。

在本节中，我们将向你展示如何创建和使用分部视图，解释它们的工作原理，并演示可用于将视图数据传递给分部视图的技术。

### 创建分部视图

要创建分部视图，请在 `/Views` 下的文件夹内右键单击，从弹出菜单中选择“添加”→“视图”，并确保选中“**创建为分部视图**”选项，如图 15-9 所示。

*图 15-9. 创建分部视图*

分部视图在创建时是空的。我们使用分部视图向布局添加了一条简单的消息。我们通过 `Html.Partial` 辅助器使用分部方法，如清单 15-32 所示。

*清单 15-32. 使用 `Partial` 辅助器渲染分部方法*

```
@{
    ViewBag.Title = "Partial Views";
}

<p>这是由操作方法渲染的方法</p>
@Html.Partial("MyPartial")
<p>这是由操作方法再次渲染的方法</p>
```

我们传递给 `Partial` 辅助器的参数是要渲染的分部视图的名称。



框架会渲染视图，并将生成的内容添加到发送给客户端的响应中，如图 15-10 所示。

**提示** Razor 视图引擎查找分部视图的方式与查找常规视图相同（在`~/Views/<控制器>`和`~/Views/Shared`文件夹中）。这意味着你可以创建特定于控制器的分部视图专用版本，并覆盖`Shared`文件夹中同名的分部视图。这看起来可能有些奇怪，但分部视图最常见的用途之一是在布局中渲染内容，而这一特性会非常方便。

*图 15-10. 渲染分部视图*

### 使用强类型分部视图

你可以创建强类型分部视图，然后传递视图模型对象，供分部视图渲染时使用。要创建强类型分部视图，只需勾选**创建强类型视图**选项并输入视图模型类型即可。图 15-11 显示了名为`MyStronglyTypedPartial`的分部视图的**添加视图**对话框，该视图使用`IEnumerable<string>`作为其视图模型类型。

![Image 161](img/index-532_1.png)

*图 15-11. 创建强类型分部视图*

强类型分部视图的内容正如你所料。清单 15-33 展示了一个简单示例。同样，我们显式禁用了布局的使用。

*清单 15-33. 强类型分部视图*

```
@model IEnumerable<string>

<p>这是我的强类型分部视图</p>
<ul>
@foreach (string val in Model) {
    <li>@val</li>
}
</ul>
```

此视图使用`foreach`循环为视图模型枚举中的每个元素创建列表项。

默认情况下，强类型分部视图会从强类型父视图继承视图模型对象。如果你不想从父视图传播视图模型，或者是从弱类型视图中渲染分部视图，则必须将视图模型对象作为参数传递给`Html.Partial`辅助方法，如清单 15-34 所示。

*清单 15-34. 渲染强类型分部视图*

```
@{
    ViewBag.Title = "分部视图";
}

<p>这是由操作方法渲染的方法</p>
@Html.Partial("MyStronglyTypedPartial", new [] {"苹果", "芒果", "橙子"})
<p>这又是操作方法渲染的方法</p>
```

渲染分部视图不会调用操作方法（如果需要调用，请参阅下一节），因此分部视图的视图模型对象必须源自父视图。在此示例中，我们传递了一个字符串数组作为分部视图的视图模型对象。渲染清单 15-35 中的视图（因此也隐式渲染了清单 15-34 中的分部视图）的结果如图 15-12 所示。

*图 15-12. 渲染强类型分部视图*

### 使用子操作

子操作是从视图中调用的操作方法。这可以让你避免重复在应用程序多个位置使用的控制器逻辑。子操作之于操作，就如同分部视图之于视图。

当你想要显示一个数据驱动的“小部件”，该部件出现在多个页面上，并且包含与正在运行的主操作无关的数据时，你可能希望使用子操作。我们在 SportsStore 示例中使用了这种技术，在每个页面上包含一个数据驱动的导航菜单，而无需直接从每个操作方法提供导航数据。导航数据由子操作独立提供。

### 创建子操作

任何操作都可以用作子操作。为了演示子操作功能，我们定义了清单 15-35 中所示的操作方法。

*清单 15-35. 子操作*

```
[ChildActionOnly]
public ActionResult Time() {
    return PartialView(DateTime.Now);
}
```

`ChildActionOnly`属性确保操作方法只能从视图中作为子方法调用。操作方法不需要此属性即可用作子操作，但我们倾向于使用此属性来防止操作方法因用户请求而被调用。

定义操作方法后，我们需要创建调用该操作时要渲染的内容。子操作通常与分部视图关联，尽管这不是强制性的。清单 15-36 显示了为此演示创建的`Time.cshtml`视图。

*清单 15-36. 用于子操作的分部视图*

```
@model DateTime

<p>当前时间是：@Model.ToShortTimeString()</p>
```

### 渲染子操作

你可以使用`Html.Action`辅助方法调用子操作。使用此辅助方法时，操作方法会被执行，`ViewResult`会被处理，输出会被注入到发送给客户端的响应中。清单 15-37 显示了一个 Razor 视图，它调用了清单 15-35 中的操作。

*清单 15-37. 调用子操作*

```
@{
    ViewBag.Title = "子操作演示";
}

<p>这是由操作方法渲染的方法</p>
@Html.Action("Time")
<p>这又是操作方法渲染的方法</p>
```

你可以在图 15-13 中看到渲染此视图的效果。

![Image 163](img/index-535_1.png)

*图 15-13. 使用子操作*

当我们在清单 15-38 中调用`Action`辅助方法时，我们提供了一个参数，指定了要调用的操作方法名称。这会使 MVC 框架在当前处理请求的控制器中查找操作方法。要调用其他控制器中的操作方法，请提供控制器名称，如下所示：

```
@Html.Action("Time", "MyController")
```

你可以通过提供一个匿名类型对象来向操作方法传递参数，该对象的属性与子操作方法参数的名称相对应。例如，如果我们有一个如下的子操作方法：

```
[ChildActionOnly]
public ActionResult Time(DateTime time) {
    return PartialView(time);
}
```

那么我们可以从视图中如下调用它：

```
@Html.Action("Time", new { time = DateTime.Now })
```

### 总结

在本章中，我们探讨了 MVC 视图系统和 Razor 视图引擎的细节。你了解了可用于将动态内容插入视图的不同技术，并浏览了内置的辅助方法。我们演示了如何通过使用分部视图和子操作来避免重复，以及如何使用节将内容注入布局。

在本书的这个阶段，你应该对路由、控制器、操作和视图有了扎实的了解。在下一章中，我们将深入探讨 MVC 中的*M*——模型。

---

**第 16 章**

**模型模板**

我们在前一章中介绍的 HTML 辅助方法，例如`Html.CheckBoxFor`和`Html.TextBoxFor`，指定了编辑数据所需的 HTML 元素。MVC 框架支持另一种方法，称为*模板化视图辅助方法*，我们指定要显示或编辑的模型对象或属性，然后让 MVC 框架自行决定应使用哪些 HTML 元素。

在本章中，我们将向你介绍模板化视图辅助方法，并演示如何微调、自定义以及完全替换模型模板系统的部分内容。

### 使用模板化视图辅助方法

模板化视图辅助方法的思想是它们更加灵活。我们无需担心指定表示模型属性的 HTML 元素——只需说明要显示哪个属性，然后将细节留给 MVC 框架处理。当我们更新视图模型时，无需手动更新视图；MVC 框架会自动确定所需内容。例如，清单 16-1 显示了一个用于演示的简单模型类型。

*清单 16-1. 简单的模型类*

```
public class Person {
    public int PersonId { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
}
```


```csharp
public DateTime BirthDate { get; set; }

public Address HomeAddress { get; set; }

public bool IsApproved { get; set; }

public Role Role { get; set; }

}

public class Address {

public string Line1 { get; set; }

public string Line2 { get; set; }

public string City { get; set; }

public string PostalCode { get; set; }

public string Country { get; set; }

}
```

![Image 164](img/index-537_1.png)

