# 视图与布局中的 Razor 表达式

现在我已经向你展示了视图和布局的基础知识，接下来我将介绍 Razor 支持的不同类型的表达式，以及如何使用它们创建视图内容。在一个良好的 MVC 应用程序中，操作方法（action method）和视图（view）所扮演的角色之间有清晰的分离。规则很简单；我在表 5-3 中总结了它们。

**表 5-3.** 操作方法和视图扮演的角色

| 组件 | 应该做 | 不应该做 |
| --- | --- | --- |
| 操作方法 | 将视图模型对象传递给视图 | 将格式化后的数据传递给视图 |
| 视图 | 使用视图模型对象向用户呈现内容 | 更改视图模型对象的任何方面 |

我将在本书中反复回到这个主题。为了从 MVC 中获得最佳效果，你需要尊重并强制执行应用程序不同部分之间的分离。正如你将看到的，你可以用 Razor 做很多事情，包括使用 C# 语句——但你不应该使用 Razor 来执行业务逻辑或以任何方式操作你的领域模型对象。

作为一个简单的例子，清单 5-15 展示了向 `Index` 视图添加一个新表达式。

```
@model Product
@{
ViewBag.Title = "Product Name";
}
Product Name: @Model.Name
Product Price: @($"{Model.Price:C2}")
```

**清单 5-15.** 向 `Index.cshtml` 文件添加表达式

我本可以在操作方法中格式化 `Price` 属性的值，然后将其传递给视图。这样做是可行的，但这种方法会削弱 MVC 模式的优势，并降低我未来应对变化的能力。正如我所说，我会再次回到这个主题，但你应该记住，ASP.NET Core MVC 并不会强制正确使用 MVC 模式，你必须时刻意识到你所做的设计和编码决策的影响。

## 处理数据与格式化数据

区分处理数据（processing data）和格式化数据（formatting data）非常重要。视图负责格式化数据，这就是为什么我在上一节中将 `Product` 对象传递给视图，而不是将对象的属性格式化为显示字符串。处理数据——包括选择要显示的数据对象——是控制器的职责，控制器会调用模型来获取和修改所需的数据。有时很难确定处理与格式化之间的界限在哪里，但根据经验法则，我建议谨慎行事，将除最简单表达式之外的所有内容从视图中移出，放入控制器中。

## 插入数据值

使用 Razor 表达式能做的最简单的事情就是将数据值插入到标记中。最常见的方式是使用 `@Model` 表达式。`Index` 视图已经包含了这种方式的示例，如下所示：

```
...
Product Name: @Model.Name
...
```

你也可以使用 `ViewBag` 功能插入值，我在布局中使用该功能设置了 `title` 元素的内容。`ViewBag` 可用于将数据从控制器传递到视图，作为模型的补充，如清单 5-16 所示。

```
using Microsoft.AspNetCore.Mvc;
using Razor.Models;
namespace Razor.Controllers {
public class HomeController : Controller {
public ViewResult Index() {
Product myProduct = new Product {
ProductID = 1,
Name = "Kayak",
Description = "A boat for one person",
Category = "Watersports",
Price = 275 M
};
ViewBag.StockLevel = 2;
return View(myProduct);
}
}
}
```

**清单 5-16.** 在 `HomeController.cs` 文件中使用 `ViewBag`

`ViewBag` 属性返回一个 `dynamic` 对象，可用于定义任意属性。在清单中，我定义了一个名为 `StockLevel` 的属性，并为其赋值为 2。由于 `ViewBag` 是动态的，我不需要提前声明属性名称，但这意味着 Visual Studio 无法为视图包属性提供自动完成建议。

何时使用视图包（view bag）以及何时应该扩展模型，这取决于经验和个人偏好。我个人的风格是仅使用视图包来给视图提供关于如何渲染数据的提示，而不将其用于向用户显示的数据值。但这只是适合我的做法。如果你确实使用视图包来存储要显示给用户的数据，那么你可以使用 `@ViewBag` 表达式访问这些值，如清单 5-17 所示。

```
@model Product
@{
ViewBag.Title = "Product Name";
}
Product Name: @Model.Name
Product Price: @($"{Model.Price:C2}")
Stock Level: @ViewBag.StockLevel
```

**清单 5-17.** 在 `Index.cshtml` 文件中显示视图包值

图 5-9 显示了新数据值的结果。

![A338050_6_En_5_Fig9_HTML.jpg](img/A338050_6_En_5_Fig9_HTML.jpg)

**图 5-9.** 使用 Razor 表达式插入数据值

## 设置属性值

到目前为止，所有示例都设置了元素的内容，但你也可以使用 Razor 表达式来设置元素属性的值。清单 5-18 展示了使用 `@Model` 和 `@ViewBag` 表达式来设置 `Index` 视图中元素属性的内容。

```
@model Product
@{
ViewBag.Title = "Product Name";
}

Product Name: @Model.Name
Product Price: @($"{Model.Price:C2}")
Stock Level: @ViewBag.StockLevel

```

**清单 5-18.** 在 `Index.cshtml` 文件中使用 Razor 表达式设置属性值

我使用了 Razor 表达式来设置 `div` 元素上某些 `data` 属性的值。

> **提示**
>
> 数据属性（data attributes）是指名称以 `data-` 为前缀的属性，多年来一直是一种非正式创建自定义属性的方式，并已作为 HTML5 的一部分被纳入正式标准。它们最常用于让 JavaScript 代码能够定位特定元素，或让 CSS 样式能够更精确地应用。

如果你运行示例应用程序并查看发送到浏览器的 HTML 源代码，你会看到 Razor 已经设置了这些属性的值。

```
Product Name: Kayak
Product Price: $275.00
Stock Level: 120
```

## 使用条件语句

Razor 能够处理条件语句，这意味着我可以根据视图数据中的值来定制视图的输出。这种技术是 Razor 的核心，它允许你创建复杂且流畅的布局，同时仍然保持合理的可读性和可维护性。在清单 5-19 中，我更新了 `Index` 视图，使其包含一个条件语句。

```
@model Product
@{
ViewBag.Title = "Product Name";
}

Product Name: @Model.Name
Product Price: @($"{Model.Price:C2}")
Stock Level:
@switch ((int)ViewBag.StockLevel) {
case 0:
@:Out of Stock
break;
case 1:
case 2:
case 3:
Low Stock (@ViewBag.StockLevel)
break;
default:
@: @ViewBag.StockLevel in Stock
break;
}
```

**清单 5-19.** 在 `Index.cshtml` 文件中使用条件 Razor 语句

要开始一个条件语句，你需要在 C# 条件关键字前放置一个 `@` 字符，在这个例子中是 `switch`。你使用右大括号字符（`}`）来终止代码块，就像在常规的 C# 代码块中一样。

> **提示**
>
> 请注意，我必须将 `ViewBag.ProductCount` 属性的值强制转换为 `int` 类型，才能将其用于 `switch` 语句。这是因为 Razor 的 `switch` 表达式无法评估动态属性——你必须将其强制转换为特定类型，以便它知道如何执行比较。

在 Razor 代码块中，你可以通过定义 HTML 和 Razor 表达式，将 HTML 元素和数据值包含到视图输出中，如下所示：

```
...
Low Stock (@ViewBag.StockLevel)
...
```

我不必将元素或表达式放在引号中或以任何特殊方式标记它们——Razor 引擎会将这些解释为要处理的输出。但是，如果你想在视图中插入不在 HTML 元素内的纯文本，则需要给 Razor 一些帮助，并在该行前加上前缀，如下所示：

```
...
@: Out of Stock
...
```

`@:` 字符可防止 Razor 将此行解释为 C# 语句（这是它遇到文本时的默认行为）。你可以在图 5-10 中看到条件语句的结果。

![A338050_6_En_5_Fig10_HTML.jpg](img/A338050_6_En_5_Fig10_HTML.jpg)

图 5-10. 在 Razor 视图中使用 `switch` 语句

条件语句在 Razor 视图中很重要，因为它们允许根据视图从操作方法接收的数据值来变化内容。作为额外的演示，清单 5-20 展示了在 `Index.cshtml` 视图中添加了一个 `if` 语句。可以想象，这是一种常用的条件语句。

```
@model Product
@{
ViewBag.Title = "Product Name";
}

Product Name: @Model.Name
Product Price: @($"{Model.Price:C2}")
Stock Level:
@if (ViewBag.StockLevel == 0) {
@:Out of Stock
} else if (ViewBag.StockLevel > 0 && ViewBag.StockLevel < 5) {
@:Low Stock (@ViewBag.StockLevel)
} else {
@: @ViewBag.StockLevel in Stock
}

Listing 5-20.
Using an if Statement in a Razor View in the Index.cshtml File
```

这个条件语句产生与 `switch` 语句相同的结果，但我想演示如何将 C# 条件语句与 Razor 视图结合起来。我将在第 21 章深入描述视图时解释其工作原理。

### 枚举数组和集合

在编写 MVC 应用程序时，你经常需要枚举数组或其他类型的对象集合的内容，并生成详细说明每个对象的输出。为了演示如何做到这一点，在清单 5-21 中，我修改了 `Home` 控制器中的 `Index` 操作，以将 `Product` 对象数组传递给视图。

```
using Microsoft.AspNetCore.Mvc;
using Razor.Models;
namespace Razor.Controllers {
public class HomeController : Controller {
public IActionResult Index() {
Product[] array = {
new Product {Name = "Kayak", Price = 275 M},
new Product {Name = "Lifejacket", Price = 48.95 M},
new Product {Name = "Soccer ball", Price = 19.50 M},
new Product {Name = "Corner flag", Price = 34.95 M}
};
return View(array);
}
}
}
Listing 5-21.
Using an Array in the HomeController.cs File
```

此操作方法创建一个 `Product[]` 对象，其中包含简单的数据值，并将它们传递给 `View` 方法，以便使用默认视图渲染数据。在清单 5-22 中，我更改了 `Index` 视图的模型类型，并使用 `foreach` 循环来枚举数组中的对象。

> **提示**
>
> 清单 5-22 中的 `Model` 术语不需要以 `@` 字符为前缀，因为它是更大 C# 表达式的一部分。可能很难确定何时需要 `@` 字符，何时不需要，但 Visual Studio 的 Razor 文件 IntelliSense 会通过下划线错误来告诉你何时出错。

```
@model Product[]
@{
ViewBag.Title = "Product Name";
}

NamePrice

@foreach (Product p in Model) {

@p.Name
@($"{p.Price:C2}")

}

Listing 5-22.
Enumerating an Array in the Index.cshtml File
```

`@foreach` 语句枚举模型数组的内容，并为每个对象在表中生成一行。你可以看到我如何在 `foreach` 循环中创建了一个名为 `p` 的局部变量，然后使用 Razor 表达式 `@p.Name` 和 `@p.Price` 引用其属性。你可以在图 5-11 中看到结果。

![A338050_6_En_5_Fig11_HTML.jpg](img/A338050_6_En_5_Fig11_HTML.jpg)

图 5-11. 使用 Razor 枚举数组