# 帮助器、函数和委托

Razor 支持代码封装，以提高工作效率并减少重复代码。你可以将这些代码内联放置、放在 `App_Code` 文件夹中，或作为静态代码放置。

## HTML 帮助器

Razor HTML 帮助器用于呈现标记。有许多内置的帮助器可供广泛使用，例如你之前在库存屏幕中使用的 `@Html.ActionLink()`。你也可以构建自己的 HTML 帮助器，以减少（或消除）重复代码。例如，你可以编写一个帮助器来输出 `Inventory` 记录的详细信息。为此，请将以下 HTML 帮助器代码放在 `Index.cshtml` 视图文件的顶部（在 `@model` 行之后），如下所示：

```
@using AutoLotDAL.Models
@helper ShowInventory(Inventory item) {
  @item.Make<text>-</text>@item.Color<text>(</text>@item.PetName<text>)</text>
}
```

在 `@foreach` 之后，添加对 `ShowInventory()` 的调用，如下所示：

```
@foreach (var item in Model) {
    @ShowInventory(item)
    <!-- 为简洁起见，省略了其余部分 -->
}
```

运行应用程序，导航到 `Inventory` 索引页面，你将看到每条记录的详细信息显示为一个单独的字符串。在真正的 HTML 帮助器中，你会添加格式和标记，以保持与网站外观和风格的一致性。由于这只是一个如何创建 HTML 帮助器的示例，并非你希望在网站中实际使用的内容，请使用 Razor 注释（即 `@* … *@`）将该行注释掉，如下所示：

```
@*@ShowInventory(item)*@
```

## Razor 函数

Razor 函数不返回标记，而是用于封装可重用的代码。要查看实际效果，请在 `Index.cshtml` 视图页面的 HTML 帮助器之后添加以下 `SortCars()` 函数。该函数接收一个 `Inventory` 项列表，并按 `PetName` 对其进行排序：

```
@functions {
  public IList<Inventory> SortCars(IList<Inventory> cars)
  {
    var list = from s in cars orderby s.PetName select s;
    return list.ToList();
  }
}
```

更新 `@foreach` 以调用该函数。`Model` 变量表示一个 `IEnumerable<Inventory>`，因此你必须在调用中添加 `ToList()` 方法，如下所示：

```
@foreach (var item in SortCars(Model.ToList())) {
    <!-- 为简洁起见，省略了其余部分 -->
}
```

## Razor 委托

最后一个示例展示了 Razor 委托，其工作方式与 C# 委托完全相同。例如，在 `Index.cshtml` 视图文件的 `SortCars()` 函数之后立即添加以下委托代码。此委托将使标记的字符变为粗体。

```
@{
  Func<dynamic, object> b = @<strong>@item</strong>;
}
```

要查看实际效果，请在定义委托的代码块之后立即添加以下代码行：

```
This will be bold: @b("Foo")
```

当然，这个示例很简单，但重复出现的更复杂代码可以通过包装在委托中而受益。本质上，C# 委托的所有优缺点在此同样适用。运行应用程序并导航到 `Inventory` 索引页面后，你将看到单词 *Foo* 以粗体显示。

请继续注释掉对该委托的调用，因为后续示例中不再需要它。

