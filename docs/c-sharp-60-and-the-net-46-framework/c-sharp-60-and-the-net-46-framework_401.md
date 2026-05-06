# Razor 总结

再次强调，我们不得不转向新的主题，因为本书篇幅有限，无法详细说明你可以用 Razor 做的所有事情。在阅读本章剩余部分时，你将看到更多 Razor 的示例。本节为你提供了扩展知识所需的基础。

## 布局

与 Web Forms 母版页类似，MVC 也支持布局。MVC 视图可以基于主布局，以使网站具有统一的外观和风格。回顾 图 34-12，有一个复选框显示“使用布局页”。如果在 `_ViewStart.cshtml` 文件中指定了布局，则将文本框留空。同样，回顾 `Views` 文件夹中的信息，有一个名为 `_ViewStart.cshtml` 的文件。现在打开此文件以查看其内容，如下所示：

```
@{
  Layout = "~/Views/Shared/_Layout.cshtml";
}
```

此文件只有一个 Razor 代码块，用于将布局设置为特定文件。这是一个回退值；如果视图中未指定布局，则默认使用此文件作为该视图的布局。

导航到 `Views/Shared` 文件夹并打开 `_Layout.cshtml` 文件。它是一个完整的 HTML 文件，包含 `<head>` 和 `<body>` 标签，并混合了 HTML 标记和 Razor HTML 帮助器。与 Web Forms 母版页一样，当使用 `_Layout.cshtml` 页面的视图被呈现时，`_Layout.cshtml` 页面是呈现给用户的核心内容。

在使用布局时，需要记住两个关键项：主体和节。主体是当视图和布局合并时，视图代码将被插入的位置。视图页面内容在布局中的放置位置由以下 Razor 代码行控制：

```
@RenderBody()
```

节是布局页面的区域，布局可以在运行时填充这些区域。它们可以是必需的或可选的，并通过 `RenderSection()` 引入布局页面。第一个参数命名节，第二个参数指示视图是否必须实现该节。在 `_Layout.cshtml` 中，以下代码行创建了一个名为 `scripts` 的节，该节对于视图是可选的：

```
@RenderSection("scripts", required: false)
```

节也可以通过传递 `true` 作为第二个参数来标记为必需。例如，如果你想创建一个名为 `Header` 的新必需节，你可以这样编码：

```
@RenderSection("Header",required: true)
```

要从视图中呈现一个节，你可以使用 `@section` Razor 块。例如，在 `Views/Inventory` 下的 `Edit.cshtml` 页面中，以下代码行将 jQuery 验证包添加到呈现的页面：

```
@section Scripts {
  @Scripts.Render("~/bundles/jqueryval")
}
```

## 使用特定的布局页面

除了依赖默认布局页面外，你还可以指定视图使用特定页面。为了演示这一点，将 `_Layout.cshtml` 复制到一个名为 `_LayoutNew.cshtml` 的新文件中。打开这个新文件，并在 `<body>` 标签之后立即添加以下代码行：

```
<div class="jumbotron">
  <h1>My MVC Application</h1>
</div>
```

现在，打开 `Views/Inventory` 下的 `Index.cshtml`，并在 `ViewBag` 行之后立即添加 `Layout="~/Views/Shared/_LayoutNew.cshtml"`。更新后的代码块应如下所示：

```
@{
  ViewBag.Title = "Index";
  Layout = "~/Views/Shared/_LayoutNew.cshtml";
}
```

此行指示视图使用新文件作为布局文件。运行应用程序并单击 Inventory 菜单，你将看到如 图 34-15 所示的屏幕。

![9781484213339_Fig34-15.jpg](img/image02078.jpeg)

图 34-15. 使用新布局的 Index 视图

## 分部视图

分部视图对于封装 UI 非常有用，可以减少（或消除）重复代码。



由于 Razor 视图不继承 `System.Web.Page`（并且没有 `Page` 指令），因此分部视图和常规视图之间唯一的*技术*区别在于它们从操作方法中的渲染方式。完整视图（通过控制器的 `View()` 方法返回）如果指定了布局页面，则会使用该布局页面，该布局页面可以是 `_ViewStart.cshtml` 中的默认布局，也可以通过 Layout Razor 语句指定。使用 `PartialView()` 方法（或 `Partial()` HTML 辅助方法）渲染的视图不会使用默认布局，但如果通过 Layout Razor 语句指定了布局，则仍会使用该布局。

为了演示这一点，打开 `InventoryController.cs` 类，并将 `Index()` 操作方法更改为返回分部视图而不是视图，如下所示：

```csharp
public async Task<ActionResult> Index() {
    return PartialView(await _repo.GetAllAsync());
}
```

现在打开 `Index.cshtml` 页面，删除你之前添加的 `Layout=` 行或将其注释掉，如下所示：

```cshtml
@{
    ViewBag.Title = "Index";
    //Layout = "~/Views/Shared/_LayoutNew.cshtml";
}
```

运行应用程序并点击 Inventory 菜单链接。你将看到与之前相同的数据，但没有任何布局，如图 34-16 所示。

![9781484213339_Fig34-16.jpg](img/image02079.jpeg)

**图 34-16.** 作为分部视图渲染的 Inventory Index 页面

确保将 `Index` 操作方法改回调用 `View()` 而不是 `PartialView()`。你可以保留 `//Layout = "~/Views/Shared/_LayoutNew.cshtml"` 行的注释状态，以便 Index 视图恢复使用默认布局。

除了使用 `PartialView()` 方法从操作方法渲染视图之外，你还可以使用 HTML 辅助方法将分部视图拉入另一个视图，类似于在 Web Forms 中加载用户控件。在 `_Layout.cshtml` 页面中，以下 Razor 代码块创建了每个页面中显示的登录 UI。

```cshtml
@Html.Partial("_LoginPartial")
```

## 向视图发送数据

正如本章前面所讨论的，MVC 模式依赖于一定程度的关注点分离。控制器向视图发送数据，视图请求操作，而模型作为应用程序的数据被传递。我已经介绍了视图如何请求操作，但尚未讨论如何将数据（模型）传递到视图中。

#### ViewBag、ViewData 和 TempData

`ViewBag`、`ViewData` 和 `TempData` 对象是将少量数据传递到视图的机制。一个例子是在每个 Inventory 视图的顶部，有一行设置 `ViewBag.Title` 属性的代码，如下面的 `Index.cshtml` 视图所示：

```cshtml
@{
    ViewBag.Title = "Index";
}
```

`ViewBag.Title` 用于将视图的标题发送到布局，以便在 `_Layout.cshtml` 的以下行中使用：

```html
<title>@ViewBag.Title - My ASP.NET Application</title>
```

表 34-9 列出了将数据从控制器传递到视图（除了下一节描述的 `Model` 属性）或从视图传递到视图的三种机制。

**表 34-9.** 向视图发送数据的方式

| 数据传输对象 | 生命周期含义 |
| :--- | :--- |
| `TempData` | 这是一个短生命周期对象，仅在当前请求和下一个请求期间有效。 |
| `ViewData` | 一个允许以名称-值对形式存储值的字典。示例：`ViewData["Title"] = "Foo"`。 |
| `ViewBag` | ViewData 字典的动态包装器。示例：`ViewBag.Title = "Foo"`。 |

#### 强类型视图和视图模型

对于较大量的数据（例如 `Index.cshtml` 视图使用的所有 `Inventory` 记录），你可以使用 `Model` 属性。检查 `Index.cshtml` 文件的第一行，你会看到这一行，它表明该视图是强类型的，其类型设置为 `IEnumerable<Inventory>`：

```cshtml
@model IEnumerable<AutoLotDAL.Models.Inventory>
```

`@model` 属性代表视图的类型。要在视图的其余部分访问它，你需要使用 `Model` 属性。请注意 `Model` 属性中的大写 *M* 和初始属性中的小写 *m*。当引用视图中包含的数据时，你使用 `Model`（大写 *M*），如下面的行所示，该行遍历每个 Inventory 记录：

```cshtml
@foreach (var item in Model) {
  //Do something interesting here
}
```

## Index 视图

现在是时候开始深入研究实际的视图了。打开 `Index.cshtml`，并检查以下代码：

```cshtml
@Html.DisplayNameFor(model => model.Make)
```

这使用了 `DisplayNameFor()` HTML 辅助方法来显示 lambda 表达式中引用的模型字段的显示名称（纯文本）。在此示例中，代码获取 `Inventory` 对象的 `Make` 属性的显示名称。

这对于 `Make` 和 `Color` 来说效果很好，但 `PetName` 显示为 “PetName”。你更希望它显示为 “Pet Name”。你可以更改代码并硬编码 “Pet Name” 这个词，但这仅针对此特定视图解决了问题。任何其他需要显示 `PetName` 字段的视图也必须硬编码此标签。更好的方法是在模型上使用数据注解来设置显示名称。你很快就会这样做。

由于用户不想看到时间戳值，请删除时间戳的标题，包括标记和 Razor 代码。同时删除 `for` 循环中的时间戳代码。

在 `for` 循环内部，每个项目的值使用另一个 HTML 辅助方法 `DisplayFor()` 显示。此 HTML 辅助方法会查看数据类型，并根据该数据类型的默认模板呈现值。在此示例中，数据字段是字符串，因此 HTML 辅助方法仅显示值。

### MVC 显示数据注解

除了用于定义模型以便 Entity Framework 可以创建数据库的数据注解（如第 23 章中所用）之外，还有其他数据注解可用于定义显示属性。虽然你可以将这些注解添加到模型类本身，但如果你使用 EF 从现有数据库创建模型类，则如果需要重新生成模型，你所做的任何更改都将被覆盖。为了防止这种情况，你可以将数据注解放在另一个文件中。

首先，导航到 AutoLotDAL 项目中的 `Models` 文件夹，并添加一个名为 `MetaData` 的新文件夹。在此文件夹中，添加一个名为 `InventoryMetaData.cs` 的新类。将类设为 `public`，并添加一个名为 `PetName` 的 `string` 类型属性。为此属性添加 `[Display(Name="Pet Name")]` 特性。你的类应如下所示：

```csharp
public class InventoryMetaData {
    [Display(Name="Pet Name")]
    public string PetName;
}
```

这不是一个完整的类定义文件；它仅用于加载你已分配的特性。因此，你不需要为此属性添加 `get/set` 语法，实际上也不应该添加。你可能会问框架如何知道这个类正在为 `Inventory` 类提供特性。目前，它不知道。你需要向 `Inventory.cs` 类添加一个类级别的特性，以便框架知道这个类为其保存了额外的特性。你接下来将进行此更改。

打开 `Models/Partials` 文件夹中的 `InventoryPartial.cs` 类，并向该类添加 `[MetadataType]` 特性，如下所示：

```csharp
[MetadataType(typeof(InventoryMetaData))]
public partial class Inventory {
    public override string ToString() =>
        $"{this.PetName ?? "**No Name**"} is a {this.Color} {this.Make} with ID {this.CarId}.";
}
```

现在运行应用程序，点击 Inventory 链接，你将看到 `PetName` 标签显示为 “Pet Name”，而无需更改视图中的任何代码。

### 使用 Bootstrap 更新视图

下一步是使用 Bootstrap 来美化 `Index.cshtml` 视图。



