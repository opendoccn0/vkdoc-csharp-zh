# 排版后的内容

这两个类都操作对象的`IEnumerable`序列。在表 15-6 中，我们创建了包含要显示的列表项的数组。`SelectList`和`MultiSelectList`的一个不错的功能是，它们会从对象中提取列表项的值。例如，假设我们有一个名为`Region`的类，如下所示：

```csharp
public class Region{
    public int RegionID { get; set; }
    public string RegionName { get; set; }
}
```

现在假设我们的动作方法将一个`SelectList`对象放入视图数据中，如下所示：

```csharp
List<Region> regionsData = new List<Region> {
    new Region { RegionID = 7, RegionName = "Northern" },
    new Region { RegionID = 3, RegionName = "Central" },
    new Region { RegionID = 5, RegionName = "Southern" },
};
ViewData["region"] = new SelectList(regionsData, // items
    "RegionID",   // dataValueField
    "RegionName", // dataTextField
    3);           // selectedValue
```

在这种情况下，`<%: Html.DropDownList("region", "Choose") %>`将渲染以下 HTML：

```html
<select id="region" name="region">
    <option value="">Choose</option>
    <option value="7">Northern</option>
    <option selected="selected" value="3">Central</option>
    <option value="5">Southern</option>
</select>
```

如您所见，`RegionID`和`RegionName`属性的值已用于`select`元素中包含的`option`项的内部文本和`value`属性。

## 创建链接和 URL

下一组 HTML 帮助器允许您使用路由系统的出站 URL 生成功能来渲染 HTML 链接和原始 URL，我们在第 11 章中讨论过这一点。表 15-7 描述了可用的 HTML 帮助器。这些帮助器的输出取决于 MVC 应用程序的路由配置。

**表 15-7. 渲染 URL 的 HTML 帮助器**

| 描述 | 示例 |
|------|------|
| 应用程序相对 URL | `Url.Content("~/my/content.pdf")` 输出: `/my/content.pdf` |
| 链接到命名的动作/控制器 | `Html.ActionLink("Hi", "About", "Home")` 输出: `<a href="/Home/About">Hi</a>` |
| 链接到绝对 URL | `Html.ActionLink("Hi", "About", "Home", "https", "www.example.com", "anchor", new{}, null)` 输出: `<a href="https://www.example.com/Home/About#anchor">Hi</a>` |
| 动作的原始 URL | `Url.Action("About", "Home")` 输出: `/Home/About` |
| 路由数据的原始 URL | `Url.RouteUrl(new { controller = "c", action = "a" })` 输出: `/c/a` |
| 链接到任意路由数据 | `Html.RouteLink("Hi", new { controller = "c", action = "a" }, null)` 输出: `<a href="/c/a">Hi</a>` |
| 链接到命名路由 | `Html.RouteLink("Hi", "myNamedRoute", new {})` 输出: `<a href="/url/for/named/route">Hi</a>` |

> **提示** 除了`Url.Content`之外，在所有情况下，您都可以提供额外的路由参数集合，以帮助路由系统生成 URL。这些参数以匿名类型中的属性和值表示。有关更多详细信息和示例，请参见第 11 章。

## 使用 WebGrid 帮助器

`WebGrid`帮助器使用 HTML `table`元素生成 HTML，以网格格式显示数据项。此帮助器是 ASP.NET Web Pages 控件的包装器。能够将其与 MVC 框架一起使用是一个不错的额外好处，但正如您将看到的，它有点笨拙。

描述`WebGrid`帮助器使其看起来比实际更复杂，仅仅是因为有太多的配置选项。首先，您需要一个要显示的项目源。我们创建了一个动作方法，该方法返回本书前面构建的 SportsStore 应用程序中的`Product`对象集合。清单 15-23 显示了该动作方法。

**清单 15-23. 创建将由 WebGrid 帮助器显示的对象序列**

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
    return View(productList);
}
```

该动作方法将`IEnumerable<Product>`作为视图模型对象传递。清单 15-24 显示了如何使用`WebGrid`帮助器显示此数据。

**清单 15-24. 使用 WebGrid 帮助器**

```csharp
@model IEnumerable<DynamicData.Models.Product>
@{
    var grid = new WebGrid(
        source: Model,
        rowsPerPage: 4);
}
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

我们在两个部分中使用`WebGrid`帮助器。第一部分包含在 Razor 代码块中，并定义`WebGrid`对象。在我们的示例中，我们将`source`参数设置为视图模型（`Product`对象的序列）。这些是将作为网格行显示的项目。我们将网格的定义和使用分为两个阶段（您很快就会看到为什么这很有用）。我们提供的另一个参数值是`rowsPerPage`。`WebGrid`支持通过多页表格进行分页。

您可以指定相当多的构造函数参数来定义生成的网格的行为。表 15-8 描述了一些最有用的参数。

**表 15-8. WebGrid 帮助器类的一些构造函数参数**

| 参数 | 默认值 | 描述 |
|------|--------|------|
| `source` | `null` | 设置要在网格中显示的项目 |

## WebGrid 配置与使用

| `columnNames` | `null` | 定义将用于列的数据源项目中的参数 |
|---|---|---|
| `rowsPerPage` | 10 | 指定网格每页应显示的行数 |
| `canPage` | `true` | 启用或禁用分页 |
| `canSort` | `true` | 启用或禁用用户单击列时对数据进行排序 |

使用`WebGrid`帮助器的第二部分是生成 HTML，我们通过调用之前创建的`WebGrid`对象上的`GetHtml`方法来完成。我们传递给此方法的参数让我们控制 HTML 的渲染方式，而构造函数参数则让我们设置整体配置。

### 表 15-9. WebGrid.GetHtml 方法的一些参数

| 参数 | 默认值 | 描述 |
|---|---|---|
| `tableStyle` | `null` | 设置`table`元素的 CSS 类 |
| `headerStyle` | `null` | 设置头部`tr`元素的 CSS 类 |
| `footerStyle` | `null` | 设置底部`tr`元素的 CSS 类 |
| `rowStyle` | `null` | 设置表格行的 CSS 类 |
| `alternatingRowStyle` | `null` | 设置交替表格行的 CSS 类 |
| `caption` | `null` | 设置`caption`元素的文本，显示在表格上方 |
| `displayHeader` | `true` | 启用或禁用`caption`元素 |
| `fillEmptyRows` | `false` | 如果为`true`，则向最后一页添加空行 |
| `previousText`和`nextText` | `null` | 设置上一个和下一个导航链接的文本 |
| `numericLinksCount` | `null` | 设置将在底部显示的页数 |
| `columns` | `null` | 允许您配置单个列（参见表后的示例） |
| `htmlAttributes` | `null` | 一个动态类型，指定`table`元素的额外属性（有关详细信息，请参见“向 HTML 添加属性”侧边栏） |

`columns`参数提供了一种配置表中单个列的方法。您使用`Columns`方法创建列配置的集合，每个列配置使用`Column`方法创建：

```
...
columns: grid.Columns (
    grid.Column("Name", "Item", style:"textCol"),
    grid.Column("Price", style: "numberCol",
```