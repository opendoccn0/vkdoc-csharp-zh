# 第 5 章

![image](img/frontdot.jpg)

## 使用 Razor

*视图引擎*处理 ASP.NET 内容并查找指令，通常用于将动态内容插入发送到浏览器的输出中，而 *Razor* 是 MVC 框架视图引擎的名称。MVC 5 中的 Razor 没有变化，如果你已经熟悉早期版本的语法，可以跳过本章。

在本章中，我将快速介绍 Razor 语法，以便你在看到 Razor 表达式时能够识别它们。我不打算在本章中提供详尽的 Razor 参考；请将其视为语法的速成课程。随着本书的深入，我将在其他 MVC 框架特性的背景下深入探讨 Razor。表 5-1 提供了本章的摘要。

表 5-1. 章节摘要

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 定义和访问模型类型 | 使用 `@model` 和 `@Model` 表达式 | 1–4, 15 |
| 减少视图中的重复 | 使用布局 | 5–7, 10–12 |
| 指定默认布局 | 使用视图起始视图 | 8, 9 |
| 从控制器向视图传递数据值 | 传递视图模型对象或视图包 | 13, 14 |
| 根据数据值生成不同内容 | 使用 Razor 条件语句 | 16, 17 |
| 枚举数组或集合 | 使用 `@foreach` 表达式 | 18, 19 |
| 向视图添加命名空间 | 使用 `@using` 表达式 | 20 |

## 准备示例项目

为了演示 Razor，我使用 ASP.NET MVC Web 应用程序模板创建了一个名为 `Razor` 的新 Visual Studio 项目。我选择了“空”选项，并勾选了获取 MVC 项目初始配置的复选框。

## 定义模型

我将从一个名为 `Product` 的简单领域模型开始，该模型定义在添加到 `Models` 文件夹的类文件 `Product.cs` 中。你可以在清单 5-1 中看到新文件的内容。

***清单 5-1***. `Product.cs` 文件的内容

```
namespace Razor.Models {

public class Product {
```


```csharp
public int ProductID { get; set; }
public string Name { get; set; }
public string Description { get; set; }
public decimal Price { get; set; }
public string Category { set; get; }
```

## 定义控制器

我将遵循 MVC 框架的约定，定义一个名为 `Home` 的控制器，作为项目的初始起点。在解决方案资源管理器中右键单击 `Controllers` 文件夹，选择“添加”→“控制器”，选择“MVC 5 控制器 - 空”，单击“添加”，并将名称设置为 `HomeController`。当你单击第二个“添加”按钮时，Visual Studio 将创建 `Controllers/HomeController.cs` 文件。编辑其内容，使其与列表 5-2 所示一致。

**列表 5-2.** `HomeController.cs` 文件的内容

```csharp
using System.Web.Mvc;
using Razor.Models;

namespace Razor.Controllers {

public class HomeController : Controller {
        Product myProduct = new Product {
            ProductID = 1,
            Name = "Kayak",
            Description = "A boat for one person",
            Category = "Watersports",
            Price = 275M
        };

public ActionResult Index() {
            return View(myProduct);
        }
    }
}
```

该控制器定义了一个名为 `Index` 的操作方法，在该方法中，我创建并填充了一个 `Product` 对象的属性。我将 `Product` 对象传递给 `View` 方法，以便在渲染视图时将其用作模型。在调用 `View` 方法时，我没有指定视图文件的名称，因此将使用该操作方法的默认视图。

## 创建视图

右键单击 `HomeController` 类中的 `Index` 方法，然后从弹出菜单中选择“添加视图”。确保视图名称为 `Index`，将模板更改为“空”，并为模型类选择 `Product`。（如果在模型选项中看不到 `Product`，请编译项目并重新开始）。取消选中“视图选项”复选框，然后单击“添加”以在 `Views/Home` 文件夹中创建 `Index.cshtml` 文件。新视图的初始内容如列表 5-3 所示。

**列表 5-3.** `Index.cshtml` 文件的内容

```html
@model Razor.Models.Product

@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Index</title>
</head>
<body>
    <div>

</div>
</body>
</html>
```

在接下来的章节中，我将介绍 Razor 视图的不同部分，并演示一些你可以用它做的不同事情。在学习 Razor 时，牢记视图的存在是为了向用户表达模型的一个或多个部分——这意味着生成显示从一个或多个对象中检索到的数据的 HTML。如果你记住我一直在尝试构建一个可以发送到客户端的 HTML 页面，那么 Razor 所做的一切就都说得通了。

> **注意：** 在接下来的章节中，我会重复一些已经在第 2 章中提及的信息。我想在参考资料中为你提供一个可以查阅 Razor 功能的地方，我认为少量的重复是值得的。

## 使用模型对象

让我们从视图的第一行开始：

```html
...
@model Razor.Models.Product
...
```

Razor 语句以 `@` 字符开头。在这种情况下，`@model` 语句声明了将从操作方法传递给视图的模型对象的类型。这允许我通过 `@Model` 引用视图模型对象的方法、字段和属性，如列表 5-4 所示，该列表展示了 `Index` 视图的一个简单添加。

**列表 5-4.** 在 `Index.cshtml` 文件中引用视图模型对象属性

```html
@model Razor.Models.Product

@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Index</title>
</head>
<body>
    <div>
        @Model.Name
    </div>
</body>
</html>
```

> **注意：** 请注意，我使用 `@model`（小写 m）声明视图模型对象类型，并使用 `@Model`（大写 M）访问 `Name` 属性。刚开始使用 Razor 时这有点令人困惑，但很快就会变得得心应手。

如果你启动项目，你将看到图 5-1 所示的输出。

![9781430265290_Fig05-01.jpg](img/9781430265290_Fig05-01.jpg)

**图 5-1.** 在视图中读取属性值的效果

通过使用 `@model` 表达式，我告诉 MVC 我将处理哪种类型的对象，Visual Studio 会以几种方式利用这一点。首先，在编写视图时，当你键入 `@Model` 后跟一个句点时，Visual Studio 会弹出成员名称的建议，如图 5-2 所示。这类似于传递给 HTML 辅助方法的 lambda 表达式的自动完成方式，我在第 4 章中描述过。

![9781430265290_Fig05-02.jpg](img/9781430265290_Fig05-02.jpg)

**图 5-2.** Visual Studio 基于 `@Model` 表达式提供成员名称建议

同样有用的是，当引用的视图模型对象成员出现问题时，Visual Studio 会标记错误。你可以在图 5-3 中看到一个示例，我尝试引用 `@Model.NotARealProperty`。Visual Studio 已经意识到我在模型类型中指定的 `Product` 类没有这样的属性，并在编辑器中高亮显示了错误。

![9781430265290_Fig05-03.jpg](img/9781430265290_Fig05-03.jpg)

**图 5-3.** Visual Studio 报告 `@Model` 表达式的问题

## 使用布局

`Index.cshtml` 视图文件中的另一个 Razor 表达式是：

```html
...
@{
    Layout = null;
}
...
```

这是一个 Razor *代码块*的示例，它允许我在视图中包含 C# 语句。代码块以 `@{` 开头，以 `}` 结尾，其中包含的语句在视图渲染时执行。

此代码块将 `Layout` 属性的值设置为 `null`。正如我在第 20 章中详细解释的那样，Razor 视图在 MVC 应用程序中被编译成 C# 类，所使用的基类定义了 `Layout` 属性。我将在第 20 章中向你展示这一切是如何工作的，但将 `Layout` 属性设置为 `null` 的效果是告诉 MVC 框架该视图是自包含的，并将渲染客户端所需的所有内容。

自包含视图对于简单的示例应用程序来说没问题，但一个真实项目可能有几十个视图。布局实际上是包含标记的模板，你可以使用这些标记在应用程序中创建一致性——这可以确保结果中包含正确的 JavaScript 库，或者在整个应用程序中使用共同的外观和感觉。

## 创建布局

要创建布局，请在解决方案资源管理器中右键单击 `Views` 文件夹，从“添加”菜单中单击“添加”→“新建项”，然后选择“MVC 5 布局页 (Razor)”模板，如图 5-4 所示。

![9781430265290_Fig05-04.jpg](img/9781430265290_Fig05-04.jpg)

**图 5-4.** 创建新布局

将文件名设置为 `_BasicLayout.cshtml`（注意第一个字符是下划线），然后单击“添加”按钮创建文件。列表 5-5 显示了 Visual Studio 创建的文件内容。


![image](img/sq.jpg) **注意** `Views` 文件夹中以下划线（`_`）开头的文件不会返回给用户，因此可以通过文件名区分需要渲染的视图和支持文件。作为支持文件的布局文件，其名称均以下划线开头。

***清单 5-5***. `_BasicLayout.cshtml` 文件的初始内容

```
<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title> @ViewBag.Title</title>
</head>
<body>
    <div>
        @RenderBody()
    </div>
</body>
</html>
```

布局是一种特殊形式的视图，我在清单中高亮显示了 `@` 表达式。对 `@RenderBody` 方法的调用会将操作方法指定的视图内容插入到布局标记中。布局中的另一个 Razor 表达式会在 `ViewBag` 中查找名为 `Title` 的属性，以便设置 `title` 元素的内容。

布局中的元素将应用于所有使用该布局的视图，这就是布局本质上是模板的原因。在清单 5-6 中，我向布局添加了一些简单的标记，以演示其工作原理。

***清单 5-6***. 向 `_BasicLayout.cshtml` 文件添加元素

```
<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
</head>
<body>
    <h1>产品信息</h1>
    <div style="padding: 20px; border: solid medium black; font-size: 20pt">
        @RenderBody()
    </div>
    <h2>访问 <a href="http://apress.com">Apress</a></h2>
</body>
</html>
```

我添加了几个标题元素，并为包含 `@RenderBody` 表达式的 `div` 元素应用了一些 CSS 样式，以便清晰地展示哪些内容来自布局，哪些内容来自视图。

## 应用布局

要将布局应用于视图，我只需设置 `Layout` 属性的值即可。布局包含了定义浏览器响应结构的 HTML 元素，因此我也可以从视图中移除这些元素。你可以在清单 5-7 中看到我如何应用布局，该清单展示了一个大幅简化的 `Index.cshtml` 文件。

![image](img/sq.jpg) **提示** 我还为 `ViewBag.Title` 属性设置了一个值，该值将用作发送回用户的 HTML 文档中 `title` 元素的内容——这是可选的，但属于良好实践。如果该属性没有值，MVC 框架将返回一个空的 `title` 元素。

***清单 5-7***. 在 `Index.cshtml` 文件中使用 `Layout` 属性

```
@model Razor.Models.Product

@{
    ViewBag.Title = "产品名称";
    Layout = "∼/Views/_BasicLayout.cshtml";
}

产品名称: @Model.Name
```

即使对于这样一个简单的视图，这种转变也是巨大的。最终的结果专注于向用户呈现来自视图模型对象的数据，这是非常理想的——它不仅让我可以使用更简单的标记，还意味着我不必在我创建的每个视图中重复公共元素。要查看布局的效果，请运行示例应用程序。结果如图 5-5 所示。

![9781430265290_Fig05-05.jpg](img/9781430265290_Fig05-05.jpg)

图 5-5. 将简单布局应用于视图的效果

## 使用视图起始文件

我仍然有一个小问题需要解决，那就是我必须在每个视图中指定所需的布局文件。这意味着，如果我需要重命名布局文件，就必须找到所有引用它的视图并进行修改，这将是一个容易出错的过程，并且与贯穿 MVC 框架的易于维护的总体主题相悖。

我可以通过使用*视图起始文件*来解决这个问题。当渲染视图时，MVC 框架会查找名为 `_ViewStart.cshtml` 的文件。该文件的内容将被视为视图文件本身的一部分，我可以利用此功能自动设置 `Layout` 属性的值。

要创建视图起始文件，请向 `Views` 文件夹添加一个新的布局文件，并将其名称设置为 `_ViewStart.cshtml`（再次注意前导下划线）。编辑新文件的内容，使其与清单 5-8 中所示的内容一致。

***清单 5-8***. `_ViewStart.cshtml` 文件的内容

```
@{
    Layout = "∼/Views/_BasicLayout.cshtml";
}
```

我的视图起始文件包含了 `Layout` 属性的值，这意味着我可以从 `Index.cshtml` 文件中移除相应的表达式，如清单 5-9 所示。

***清单 5-9***. 更新 `Index.cshtml` 文件以反映视图起始文件的使用

```
@model Razor.Models.Product

@{
    ViewBag.Title = "产品名称";
}

产品名称: @Model.Name
```

我不需要指定要使用视图起始文件。MVC 框架会自动定位该文件并使用其内容。视图文件中定义的值具有更高优先级，这使得覆盖视图起始文件变得容易。

![image](img/sq.jpg) **警告** 理解从视图文件中省略 `Layout` 属性与将其设置为 `null` 之间的区别非常重要。如果你的视图是自包含的，并且你不想使用布局，那么请将 `Layout` 属性设置为 `null`。如果你省略了 `Layout` 属性，那么 MVC 框架会假定你*确实*想要一个布局，并且应该使用它在视图起始文件中找到的值。

## 演示共享布局

作为一个快速简单的演示布局如何共享的例子，我向 `Home` 控制器添加了一个名为 `NameAndPrice` 的新操作方法。你可以在清单 5-10 中看到此方法的定义，该清单显示了我对 `HomeController.cs` 文件所做的更改。

***清单 5-10***. 向 `HomeController.cs` 文件添加新的操作方法

```
using System.Web.Mvc;
using Razor.Models;

namespace Razor.Controllers {

public class HomeController : Controller {
        Product myProduct = new Product {
            ProductID = 1,
            Name = "皮划艇",
            Description = "单人船",
            Category = "水上运动",
            Price = 275M
        };

public ActionResult Index() {
            return View(myProduct);
        }

public ActionResult NameAndPrice() {
            return View(myProduct);
        }
    }
}
```

该操作方法将 `myProduct` 对象传递给视图方法，就像 `Index` 操作方法所做的那样——在实际项目中你不会这样做，但我正在演示 Razor 功能，因此一个简单的示例就满足我的需求。右键单击 `NameAndPrice` 操作方法，然后从弹出菜单中选择“添加视图”。填写“添加视图”对话框，使其与图 5-6 匹配：将“视图名称”设置为 `NameAndPrice`；将“模板”设置为“空”，并将“模型类”设置为 `Product`。

![9781430265290_Fig05-06.jpg](img/9781430265290_Fig05-06.jpg)

图 5-6. 添加依赖布局的视图

确保选中“使用布局页”复选框——并注意文本框下方的文本。它说明，如果你已在视图起始文件中指定了要使用的视图，则应将该文本框留空。如果你此时单击“添加”按钮，则创建的视图将不包含 `Layout` 属性的值。



我想明确指定视图，因此点击文本字段右侧带有省略号标签（`...`）的按钮。Visual Studio 会弹出一个对话框，允许你选择一个布局文件，如图 5-7 所示。

![9781430265290_Fig05-07.jpg](img/9781430265290_Fig05-07.jpg)

图 5-7. 选择布局文件

MVC 项目的惯例是将布局文件放在 `Views` 文件夹中，但这只是一个惯例，因此对话框左侧面板允许你在项目中导航，以防你决定将它们放在其他位置。

我只定义了一个布局文件，因此选择 `_BasicLayout.cshtml` 并点击“确定”按钮返回“添加视图”对话框。你会看到布局文件的名称已填入文本框，如图 5-8 所示。

![9781430265290_Fig05-08.jpg](img/9781430265290_Fig05-08.jpg)

图 5-8. 创建视图时指定布局文件

点击“添加”按钮创建 `/Views/Home/NameAndPrice.cshtml` 文件。你可以在代码清单 5-11 中查看此文件的内容。

**代码清单 5-11**. `NameAndPrice.cshtml` 文件的内容

```
@model Razor.Models.Product

@{
    ViewBag.Title = "NameAndPrice";
    Layout = "∼/Views/_BasicLayout.cshtml";
}

<h2>NameAndPrice</h2>
```

当你指定布局时，Visual Studio 会为视图文件使用略有不同的默认内容，但你可以看到结果包含了我之前直接将布局应用于视图时使用的相同 Razor 表达式。为了完成这个示例，代码清单 5-12 展示了向 `NameAndPrice.cshtml` 文件添加的一个简单内容，用于显示视图模型对象中的数据值。

**代码清单 5-12**. 向 `NameAndPrice.cshtml` 文件添加内容

```
@model Razor.Models.Product

@{
    ViewBag.Title = "NameAndPrice";
    Layout = "∼/Views/_BasicLayout.cshtml";
}

<h2>NameAndPrice</h2>
The product name is @Model.Name and it costs $@Model.Price
```

如果你启动应用并导航到 `/Home/NameAndPrice`，你将看到图 5-9 所示的结果。正如你可能预料的那样，布局中定义的公共元素和样式已应用于视图，这演示了如何将布局用作模板来创建统一的观感（尽管在此示例中简单且不美观）。

![9781430265290_Fig05-09.jpg](img/9781430265290_Fig05-09.jpg)

图 5-9. 应用于 `NameAndPrice` 视图的布局文件中的内容

![image](img/sq.jpg) **注意** 如果我将“添加视图”对话框中的文本字段留空，并依赖视图启动文件，也会得到相同的结果。我明确指定文件只是为了向你展示 Visual Studio 的功能，该功能有助于你进行选择。

## 使用 Razor 表达式

现在我已经向你展示了视图和布局的基础知识，接下来我将介绍 Razor 支持的不同类型的表达式，以及如何使用它们来创建视图内容。在一个良好的 MVC 框架应用中，操作方法（Action Method）和视图（View）所扮演的角色之间有明确的分离。规则很简单，我在表 5-2 中进行了总结。

表 5-2. 操作方法和视图所扮演的角色

| 组件 | 执行的操作 | 不执行的操作 |
| --- | --- | --- |
| 操作方法 | 将视图模型对象传递给视图 | 将格式化数据传递给视图 |
| 视图 | 使用视图模型对象向用户呈现内容 | 更改视图模型对象的任何方面 |

我将在本书中反复讨论这个主题。为了充分利用 MVC 框架，你需要尊重并强制执行应用不同部分之间的分离。正如你将看到的，你可以用 Razor 做很多事情，包括使用 C# 语句——但你不应该使用 Razor 来执行业务逻辑或以任何方式操作领域模型对象。

同样，你也不应该格式化操作方法传递给视图的数据。相反，让视图自行确定需要显示的数据。你可以在本章的前面部分看到一个简单的例子。我定义了一个名为 `NameAndPrice` 的操作方法，它显示 `Product` 对象的 `Name` 和 `Price` 属性的值。尽管我知道需要显示哪些属性，但我还是将完整的 `Product` 对象传递给了视图模型，如下所示：

```
...
public ActionResult NameAndPrice() {
    return View(myProduct);
}
...
```

然后，我在视图中使用 Razor 的 `@Model` 表达式来获取我感兴趣的属性的值，如下所示：

```
...
The product name is @Model.Name and it costs $ @Model.Price
...
```

我本可以在操作方法中创建要显示的字符串，并将其作为视图模型对象传递给视图。这样做是可行的，但这种方法会削弱 MVC 模式的优势，并降低我未来应对变化的能力。正如我所说，我会再次回到这个主题，但你应该记住，MVC 框架并不会强制正确使用 MVC 模式，你必须时刻注意你所做的设计和编码决策的影响。

### 数据处理与数据格式化

区分*处理*数据和*格式化*数据非常重要。视图负责*格式化*数据，这就是为什么我在上一节中将 `Product` 对象传递给视图，而不是将对象的属性格式化为显示字符串。处理数据——包括选择要显示的数据对象——是控制器的职责，控制器会调用模型来获取和修改所需的数据。有时可能很难确定处理与格式化之间的界限，但根据经验法则，我建议谨慎行事，将除了最简单表达式之外的所有内容都从视图中移出，放入控制器中。

### 插入数据值

使用 Razor 表达式能做的最简单的事情就是将数据值插入到标记中。你可以使用 `@Model` 表达式来引用视图模型对象定义的属性和方法，或者使用 `@ViewBag` 表达式来引用你使用视图包功能（我在第 2 章中介绍过）动态定义的属性。

你已经看到过这两个表达式的示例，但为了完整性，我在 `Home` 控制器中添加了一个名为 `DemoExpressions` 的新操作方法，它使用模型对象和视图包将数据传递给视图。你可以在代码清单 5-13 中看到新操作方法的定义。

**代码清单 5-13**. `HomeController.cs` 文件中的 `DemoExpression` 操作方法

```
using System.Web.Mvc;
using Razor.Models;

namespace Razor.Controllers {
    public class HomeController : Controller {
        Product myProduct = new Product {
            ProductID = 1,
            Name = "Kayak",
            Description = "A boat for one person",
            Category = "Watersports",
            Price = 275M
        };

        public ActionResult Index() {
            return View(myProduct);
        }

        public ActionResult NameAndPrice() {
            return View(myProduct);
        }

        public ActionResult DemoExpression() {
            ViewBag.ProductCount = 1;
            ViewBag.ExpressShip = true;
            ViewBag.ApplyDiscount = false;
            ViewBag.Supplier = null;

            return View(myProduct);
        }
    }
}
```



我在 `Views/Home` 文件夹中创建了一个名为 `DemoExpression.cshtml` 的强类型视图，用于展示这些基本表达式。你可以在清单 5-14 中查看该视图文件的内容。

**清单 5-14.** `DemoExpression.cshtml` 文件的内容

```
@model Razor.Models.Product

@{
    ViewBag.Title = "DemoExpression";
}

<table>
    <thead>
        <tr><th>属性</th><th>值</th></tr>
    </thead>
    <tbody>
        <tr><td>名称</td><td>@Model.Name</td></tr>
        <tr><td>价格</td><td>@Model.Price</td></tr>
        <tr><td>库存级别</td><td>@ViewBag.ProductCount</td></tr>
    </tbody>
</table>
```

我创建了一个简单的 HTML 表格，并使用模型对象和视图包的属性来填充部分单元格的值。启动应用并导航至 `/Home/DemoExpression` URL 后，你可以看到如图 图 5-10 所示的结果。这仅仅是对我迄今为止在示例中一直使用的基本 Razor 表达式的再次确认。

![9781430265290_Fig05-10.jpg](img/9781430265290_Fig05-10.jpg)

图 5-10. 使用基本 Razor 表达式将数据值插入 HTML 标记

结果看起来并不美观，因为我尚未对视图和布局生成的 HTML 元素应用任何 CSS 样式，但此示例有助于强化基本 Razor 表达式可用于显示从操作方法传递到视图的数据这一方式。

## 设置属性值

到目前为止，我所有的示例都设置了元素的内容，但你也可以使用 Razor 表达式来设置元素*属性*的值。清单 5-15 展示了如何修改 `DemoExpression.cshtml` 视图，以使用视图包属性来设置属性值。

**清单 5-15.** 在 `DemoExpression.cshtml` 文件中使用 Razor 表达式设置属性值

```
@model Razor.Models.Product

@{
    ViewBag.Title = "DemoExpression";
    Layout = "∼/Views/_BasicLayout.cshtml";
}

<table>
    <thead>
        <tr><th>属性</th><th>值</th></tr>
    </thead>
    <tbody>
        <tr><td>名称</td><td>@Model.Name</td></tr>
        <tr><td>价格</td><td>@Model.Price</td></tr>
        <tr><td>库存级别</td><td>@ViewBag.ProductCount</td></tr>
    </tbody>
</table>

<div data-discount="@ViewBag.ApplyDiscount" data-express="@ViewBag.ExpressShip"
    data-supplier="@ViewBag.Supplier">
    包含此元素具有数据属性
</div>

折扣：<input type="checkbox" checked="@ViewBag.ApplyDiscount" />
快递：<input type="checkbox" checked="@ViewBag.ExpressShip" />
供应商：<input type="checkbox" checked="@ViewBag.Supplier" />
```

我使用了基本的 Razor 表达式来设置一个 `div` 元素上某些数据属性的值。

![image](img/sq.jpg) **提示** 数据属性，即名称以 `data-` 为前缀的属性，多年来一直是一种非正式的自定义属性创建方式，并已作为 HTML5 的一部分被纳入正式标准。我使用了 `ApplyDiscount`、`ExpressShip` 和 `Supplier` 视图包属性的值来设置这些属性的值。

启动示例应用，定位到操作方法，并查看用于渲染页面的 HTML 源代码。你会看到 Razor 已经像这样设置了属性的值：

```
...
<div data-discount="False" data-express="True" data-supplier="" >
    包含此元素具有数据属性
</div>
...
```

`False` 和 `True` 值对应于布尔类型的视图包值，但对于值为 `null` 的属性，Razor 做了合理的处理——将其渲染为空字符串。

但有趣的事情发生在视图的第二组新增内容中，这是一系列复选框，其 `checked` 属性被设置为与数据属性相同的视图包属性。Razor 渲染出的 HTML 如下所示：

```
...
折扣： <input type="checkbox" />
快递：  <input type="checkbox" checked="checked" />
供应商： <input type="checkbox" />
...
```

Razor 了解 `checked` 这类属性的使用方式：属性的存在与否（而非其值）会改变元素的配置（在 HTML 规范中称为*布尔属性*）。如果 Razor 将 `False`、`null` 或空字符串作为 `checked` 属性的值插入，那么浏览器显示的复选框将会被选中。相反，当值为 `false` 或 `null` 时，Razor 会完全从元素中删除该属性，从而产生与视图数据一致的效果，如图 5-11 所示。

![9781430265290_Fig05-11.jpg](img/9781430265290_Fig05-11.jpg)

图 5-11. 删除其存在即配置元素的属性的效果

## 使用条件语句

Razor 能够处理条件语句，这意味着我可以根据视图数据中的值来定制视图的输出。这类技术是 Razor 的核心，它允许你创建复杂且流畅的布局，同时这些布局仍然相当易于阅读和维护。在清单 5-16 中，我更新了 `DemoExpression.cshtml` 视图文件，使其包含一个条件语句。

**清单 5-16.** 在 `DemoExpression.cshtml` 文件中使用条件 Razor 语句

```
@model Razor.Models.Product

@{
    ViewBag.Title = "DemoExpression";
    Layout = "∼/Views/_BasicLayout.cshtml";
}

<table>
    <thead>
        <tr><th>属性</th><th>值</th></tr>
    </thead>
    <tbody>
        <tr><td>名称</td><td>@Model.Name</td></tr>
        <tr><td>价格</td><td>@Model.Price</td></tr>
        <tr>
            <td>库存级别</td>
            <td>
            @switch ((int)ViewBag.ProductCount) {
                case 0:
                    @: 缺货
                    break;
                case 1:
                    <b>库存不足 (@ViewBag.ProductCount)</b>
                    break;
                default:
                    @ViewBag.ProductCount
                    break;
            }
            </td>
        </tr>
    </tbody>
</table>
```

要开始一个条件语句，你需要在 C# 条件关键字（本例中为 `switch`）前放置一个 `@` 字符。与常规的 C# 代码块一样，你使用右花括号字符（`}`）来终止代码块。

![image](img/sq.jpg) **提示** 请注意，我必须将 `ViewBag.ProductCount` 属性的值强制转换为 `int` 类型，才能将其用于 `switch` 语句。这是必需的，因为 Razor 的 `switch` 表达式无法计算动态属性——你必须将其强制转换为特定类型，以便它知道如何执行比较。

在 Razor 代码块内部，你可以通过直接定义 HTML 和 Razor 表达式，将 HTML 元素和数据值包含到视图输出中，如下所示：

```
...
<b>库存不足 (@ViewBag.ProductCount)</b>
...
```

或者像这样：

```
...
@ViewBag.ProductCount
...
```

我不必将元素或表达式放在引号中，或以任何特殊方式标记它们——Razor 引擎会将这些解释为要处理的输出。但是，如果你想在视图中插入不在 HTML 元素内的纯文本，则需要给 Razor 一点帮助，并在行前加上如下前缀：

```
...
@: 缺货
...
```

`@:` 字符可防止 Razor 将此行解释为 C# 语句（这是遇到文本时的默认行为）。你可以在图 5-12 中看到条件语句的结果。

![9781430265290_Fig05-12.jpg](img/9781430265290_Fig05-12.jpg)

图 5-12. 在 Razor 视图中使用 `switch` 语句



### Razor 视图中的条件语句

条件语句在 Razor 视图中非常重要，因为它们允许根据视图从操作方法接收到的数据值来变化内容。作为额外演示，清单 5-17 展示了在 `DemoExpression.cshtml` 视图中添加了一个 `if` 语句。正如你所想，这是一个常用的条件语句。

**清单 5-17**：在 `DemoExpression.cshtml` 文件的 Razor 视图中使用 `if` 语句

```
@model Razor.Models.Product

@{
    ViewBag.Title = "DemoExpression";
    Layout = "∼/Views/_BasicLayout.cshtml";
}

<table>
    <thead>
        <tr><th>属性</th><th>值</th></tr>
    </thead>
    <tbody>
        <tr><td>名称</td><td>@Model.Name</td></tr>
        <tr><td>价格</td><td>@Model.Price</td></tr>
        <tr>
            <td>库存水平</td>
            <td>
                @if (ViewBag.ProductCount == 0) {
                    @:缺货
                } else if (ViewBag.ProductCount == 1) {
                    <b>低库存 (@ViewBag.ProductCount)</b>
                } else {
                    @ViewBag.ProductCount
                }
            </td>
        </tr>
    </tbody>
</table>
```

这个条件语句产生的结果与 `switch` 语句相同，但我想演示如何将 C# 条件语句与 Razor 视图融合。我将在第 20 章深入探讨视图时解释这一切的工作原理。

## 枚举数组和集合

在编写 MVC 应用程序时，你经常需要枚举数组或其他对象集合的内容，并生成详细描述每个对象的 HTML 内容。为了演示如何实现，我在 `Home` 控制器中定义了一个名为 `DemoArray` 的新操作方法，你可以在清单 5-18 中看到它。

**清单 5-18**：`HomeController.cs` 文件中的 `DemoArray` 操作方法

```
using System.Web.Mvc;
using Razor.Models;

namespace Razor.Controllers {

public class HomeController : Controller {

Product myProduct = new Product {
            ProductID = 1,
            Name = "Kayak",
            Description = "A boat for one person",
            Category = "Watersports",
            Price = 275M
        };

// ...为简洁起见，省略了其他操作方法...

public ActionResult DemoArray() {

Product[] array = {
                new Product {Name = "Kayak", Price = 275M},
                new Product {Name = "Lifejacket", Price = 48.95M},
                new Product {Name = "Soccer ball", Price = 19.50M},
                new Product {Name = "Corner flag", Price = 34.95M}
            };
            return View(array);
        }
    }
}
```

此操作方法创建一个包含简单数据值的 `Product[]` 对象，并将其传递给 `View` 方法，以便使用默认视图渲染数据。Visual Studio 的脚手架功能不允许你将数组指定为模型类型（我不知道为什么，因为 Razor 本身完全支持数组）。要为传递数组的操作方法创建视图，最佳方法是先创建一个无模型的视图，然后在文件创建后手动添加 `@model` 表达式。在清单 5-19 中，你可以看到我以这种方式在 `Views/Home` 文件夹中创建并编辑的 `DemoArray.cshtml` 文件的内容。

**清单 5-19**：`DemoArray.cshtml` 文件的内容

```
@model Razor.Models.Product[]

@{
    ViewBag.Title = "DemoArray";
    Layout = "∼/Views/_BasicLayout.cshtml";
}

@if (Model.Length > 0) {
    <table>
        <thead><tr><th>产品</th><th>价格</th></tr></thead>
        <tbody>
            @foreach (Razor.Models.Product p in Model) {
                <tr>
                    <td>@p.Name</td>
                    <td>$@p.Price</td>
                </tr>
            }
        </tbody>
    </table>
} else {
    <h2>无产品数据</h2>
}
```

我使用 `@if` 语句根据作为视图模型接收到的数组长度来变化内容，并使用 `@foreach` 表达式枚举数组内容，为每个元素在 HTML 表格中生成一行。你可以看到这些表达式与其 C# 对应项的匹配方式。你还可以看到我在 `foreach` 循环中创建了一个名为 `p` 的局部变量，然后使用 Razor 表达式 `@p.Name` 和 `@p.Price` 引用其属性。

结果是，如果数组为空，我会生成一个 `h2` 元素；否则，我会在 HTML 表格中为每个数组项生成一行。由于此示例中的数据是静态的，你始终会看到相同的结果，如图 5-13 所示。

![9781430265290_Fig05-13.jpg](img/9781430265290_Fig05-13.jpg)

图 5-13：使用 `foreach` 语句生成元素

## 处理命名空间

你会注意到，在上一个示例的 `foreach` 循环中，我不得不使用 `Product` 类的完全限定名称，如下所示：

```
...
@foreach (Razor.Models.Product p in Model) {
...
```

在复杂的视图中，这可能会变得很烦人，因为你会多次引用视图模型和其他类。我可以通过应用 `@using` 表达式将命名空间引入视图上下文来整理视图，就像在常规 C# 类中一样。清单 5-20 展示了如何将 `@using` 表达式应用于 `DemoArray.cshtml` 视图。

**清单 5-20**：在 `DemoArray.cshtml` 文件中应用 `@using` 表达式

```
@using Razor.Models
@model Product[]

@{
    ViewBag.Title = "DemoArray";
    Layout = "∼/Views/_BasicLayout.cshtml";
}

@if (Model.Length > 0) {
    <table>
        <thead><tr><th>产品</th><th>价格</th></tr></thead>
        <tbody>
            @foreach (Product p in Model) {
                <tr>
                    <td>@p.Name</td>
                    <td>$@p.Price</td>
                </tr>
            }
        </tbody>
    </table>
} else {
    <h2>无产品数据</h2>
}
```

一个视图可以包含多个 `@using` 表达式。我使用 `@using` 表达式导入了 `Razor.Models` 命名空间，这意味着我可以从 `@model` 表达式和 `foreach` 循环中移除该命名空间。

## 总结

在本章中，我向你概述了 Razor 视图引擎以及如何使用它生成 HTML。我向你展示了如何引用通过视图模型对象和视图包从控制器传递的数据，以及如何使用 Razor 表达式根据数据值为用户定制响应。在本书的其余部分，你将看到许多不同的 Razor 使用示例，我将在第 20 章中详细描述 MVC 视图机制的工作原理。在下一章中，我将介绍支撑 MVC 框架并帮助你从项目中获得最佳效果的基本开发和测试工具。

