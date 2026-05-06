# 使用 Razor

`Razor` 是微软在 MVC 3 中引入、并在 MVC 4 中进行了修订（尽管改动相对较小）的视图引擎的名称。视图引擎负责处理 ASP.NET 内容，并查找指令，通常用于将动态内容插入到发送给浏览器的输出中。微软维护着两个视图引擎——ASPX 引擎处理多年来 ASP.NET 开发中一直作为主力的 `<%` 和 `%>` 标签，而 Razor 引擎则处理以 `@` 字符标记的内容区域。

总的来说，如果你熟悉 `<% %>` 语法，那么使用 Razor 时不会遇到太多问题，尽管有一些新规则。在本节中，我们将快速介绍 Razor 语法，以便你在看到新元素时能够识别它们。我们不会在本章中提供详尽的 Razor 参考；请将其视为语法的速成课程。随着本书的深入，我们将深入探讨 Razor。

![Image](img/square.jpg) **提示** Razor 与 MVC 开发密切相关，但随着 ASP.NET 4.5 的引入，Razor 视图引擎也支持 ASP.NET Web Pages 开发。

### 创建示例项目

为了演示 `Razor` 的特性和语法，我们使用 ASP.NET MVC 4 Web 应用程序模板创建了一个新的 Visual Studio 项目，并选择了 `Empty` 选项。

#### 定义模型

我们将使用一个非常简单的领域模型，并重现本章第一部分中使用的同一个 `Product` 领域类。将一个类文件添加到你的 `Models` 文件夹中，命名为 `Product.cs`，并确保其内容与清单 5-1 所示一致。

*清单 5-1. 创建一个简单的领域模型类*

```
namespace Razor.Models {

    public class Product {

        public int ProductID { get; set; }
        public string Name { get; set; }
        public string Description { get; set; }
        public decimal Price { get; set; }
        public string Category { set; get; }
    }
}
```

#### 定义控制器

要向项目添加控制器，请右键单击项目中的 `Controllers` 文件夹，然后从弹出菜单中选择 `Add`，再选择 `Controller`。将名称设置为 `HomeController`，并为 `Template` 选项选择 `Empty MVC Controller`，如图 5-1 所示。

![Image](img/9781430242369_Fig05-01.jpg)

*图 5-1. 创建 ProductController*

单击 `Add` 按钮创建 `Controller` 类，然后编辑文件内容，使其与清单 5-2 一致。

*清单 5-2. 一个简单的控制器*

```
using Razor.Models;
using System;
using System.Collections.Generic;
using System.Web.Mvc;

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

我们定义了一个名为 `Index` 的操作方法，在其中创建并填充了一个 `Product` 对象的属性。我们将 `Product` 传递给 `View` 方法，以便在渲染视图时将其用作模型。调用 `View` 方法时，我们没有指定视图文件的名称，因此将使用该操作方法的默认视图（我们接下来将创建视图文件）。

#### 创建视图

要创建视图，请右键单击 `HomeController` 类中的 `Index` 方法，然后选择 `Add View`。勾选创建强类型视图的选项，并从下拉列表中选择 `Product` 类，如图 5-2 所示。

![Image](img/square.jpg) **注意** 如果下拉列表中没有出现 `Product` 类，请编译你的项目，然后再次尝试创建视图。Visual Studio 只有在模型类被编译后才会识别它们。

![Image](img/9781430242369_Fig05-02.jpg)

*图 5-2. 添加 Index 视图*

确保取消勾选使用布局或母版页的选项，如图所示。单击 `Add` 创建视图，该视图将出现在 `Views/Product` 文件夹中，文件名为 `Index.cshtml`。视图文件将打开以供编辑，你会看到这与我们在上一章中创建的基本视图文件相同，如清单 5-3 所示。

*清单 5-3. 一个简单的 Razor 视图*

```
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

在接下来的几节中，我们将介绍 Razor 视图的不同方面，并演示你可以用它做的一些不同事情。

在学习 Razor 时，牢记视图的存在是为了向用户展示模型的一个或多个部分——这意味着生成显示从一个或多个对象中检索到的数据的 HTML。如果你记住我们始终在努力构建一个可以发送给客户端的 HTML 页面，那么 Razor 所做的一切就都变得合理了。

![Image](img/square.jpg) **注意** 在接下来的几节中，我们会重复一些已经在第 2 章中涉及的信息。我们希望在参考中为你提供一个单一的位置，当你需要查找 Razor 功能时可以查阅，我们认为少量的重复是值得的。



#### 使用模型对象

让我们从视图中的第一行开始：

```
@model Razor.Models.Product
```

Razor 语句以 `@` 字符开头。在此例中，`@model` 语句声明了我们将从操作方法传递给视图的模型对象的类型。这使我们能够通过 `@Model` 引用视图模型对象的方法、字段和属性，如清单 5-4 所示，该清单展示了向 `Index` 视图添加的一个简单内容。

*清单 5-4. 在 Razor 视图中引用视图模型对象属性*

```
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

![Image](img/square.jpg) **注意**    请注意，我们使用 `@model`（小写 `m`）声明了视图模型对象类型，并使用 `@Model`（大写 `M`）访问 `Name` 属性。刚开始使用 Razor 时，这可能会让人有些困惑，但很快就会变得得心应手。

如果你启动项目，将会看到如图 5-3 所示的输出。你无需指定特定的 URL，因为 MVC 项目中的默认约定是，对根 URL (`/`) 的请求会被定向到 `Home` 控制器中的 `Index` 操作方法——不过我们将在第 13 章中展示如何更改这一设置。

![Image](img/9781430242369_Fig05-03.jpg)

*图 5-3. 在视图中读取属性值的效果*

通过使用 `@model` 表达式，我们告诉 MVC 将要处理哪种类型的对象，而 Visual Studio 会以多种方式利用这一信息。首先，在编写视图时，当你输入 `@Model` 后跟一个句点时，Visual Studio 会弹出成员名称的建议，如图 5-4 所示。这与我们之前在第 4 章中描述的传递给 HTML 辅助方法的 lambda 表达式的自动补全方式非常相似。

![Image](img/9781430242369_Fig05-04.jpg)

*图 5-4. Visual Studio 基于 `@Model` 表达式提供成员名称建议*

同样有用的是，当你引用的视图模型对象成员存在问题时，Visual Studio 会标记出错误。你可以在图 5-5 中看到一个示例，我们尝试引用了 `@Model.NotARealProperty` 方法。Visual Studio 已经意识到我们在模型类型中指定的 `Product` 类没有这样的属性，并在编辑器中高亮显示了错误。

![Image](img/9781430242369_Fig05-05.jpg)

*图 5-5. Visual Studio 报告 `@Model` 表达式的问题*

### 使用布局

`Index.cshtml` 视图文件中的另一个 Razor 表达式是：

```
@{
    Layout = null;
}
```

这是一个 Razor *代码块*的示例，它允许我们在视图中包含 C# 语句。代码块以 `@{` 开头，以 `}` 结束，其中包含的语句会在视图渲染时执行。

这个特定的代码块将 `Layout` 属性的值设置为 `null`。正如我们将在第 18 章中详细解释的那样，Razor 视图在 MVC 应用程序中被编译成 C# 类，而所使用的基类定义了 `Layout` 属性。我们将在第 18 章中展示这一切是如何工作的，但将 `Layout` 属性设置为 `null` 的效果是告诉 MVC 框架，我们的视图是自包含的，它将渲染我们需要返回给客户端的所有内容。

自包含视图对于简单的示例应用程序来说没问题，但一个真实项目可能包含数十个视图，而布局实际上是包含标记的模板，用于在整个 Web 应用程序中创建一致性——这可以确保结果中包含正确的 JavaScript 库，或者在整个应用程序中使用统一的风格。

#### 创建布局

要创建布局，请在解决方案资源管理器中右键单击 `Views` 文件夹，从 `添加` 菜单中单击 `添加新项`，然后选择 `MVC 4 布局页 (Razor)` 模板，如图 5-6 所示。

![Image](img/9781430242369_Fig05-06.jpg)

*图 5-6. 创建新布局*

将文件名设置为 `_BasicLayout.cshtml`，然后单击 `添加` 按钮创建文件。清单 5-5 显示了 Visual Studio 创建的文件内容。

![Image](img/square.jpg) **注意**    `Views` 文件夹中文件名以下划线 (`_`) 开头的文件不会返回给用户，这使我们能够通过文件名区分要渲染的视图和支持它们的文件。布局作为支持文件，其名称以加下划线为前缀。

*清单 5-5. 布局的初始内容*

```
<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
</head>
<body>
    <div>
        @RenderBody()
    </div>
</body>
</html>
```

布局是视图的一种特殊形式，你可以看到我们在清单中高亮显示了 `@` 表达式。对 `@RenderBody` 方法的调用会将操作方法指定的视图内容插入到布局标记中。布局中的另一个 Razor 表达式会在 `ViewBag` 中查找名为 `Title` 的属性，以设置 `title` 元素的内容。

布局中的任何元素都将应用于使用该布局的任何视图，这就是布局本质上是模板的原因。在清单 5-6 中，我们添加了一些简单的标记来演示其工作原理。

*清单 5-6. 向布局添加元素*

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

我们添加了几个标题元素，并对包含 `@RenderBody` 表达式的 `div` 元素应用了一些 CSS 样式，只是为了更清楚地显示哪些内容来自布局，哪些内容来自视图。



#### 应用布局

要将布局应用于视图，我们只需设置 `Layout` 属性的值。我们还可以移除构成完整 HTML 页面结构的元素，因为这些元素将来自布局。你可以在清单 5-7 中看到我们是如何应用布局的，该清单展示了一个大幅简化的 `Index.cshtml` 文件。

![Image](img/square.jpg) **提示** 我们还为 `ViewBag.Title` 属性设置了一个值，该值将用作发送回用户的 HTML 文档中 title 元素的内容——这是可选的，但属于良好实践。如果该属性没有值，MVC 框架将返回一个空的 `title` 元素。

*清单 5-7\. 使用 Layout 属性指定视图文件*

```
@model Razor.Models.Product

@{
    ViewBag.Title = "Product Name";
    Layout = "~/Views/_BasicLayout.cshtml";
}

Product Name: @Model.Name
```

这种转变非常显著，即使对于这样一个简单的视图也是如此。我们最终得到的内容专注于向用户呈现来自视图模型对象的数据，而 HTML 文档结构则消失了。

使用布局有许多好处。它允许我们简化视图（如清单所示），允许我们创建可应用于多个视图的通用 HTML，并且使维护更加容易，因为我们可以在一个地方更改通用 HTML，并知道它将应用于所有使用该布局的地方。要查看布局的效果，请运行示例应用程序。结果如图 5-7 所示。

![Image](img/9781430242369_Fig05-07.jpg)

*图 5-7\. 对视图应用简单布局的效果*

#### 使用视图起始文件

我们仍然有一个小问题需要解决，那就是我们必须在每个视图中指定所需的布局文件。这意味着，如果我们需要重命名布局文件，就必须找到所有引用它的视图并进行更改，这将是一个容易出错的过程，并且与贯穿 MVC 框架的易于维护的总体主题相悖。

我们可以通过使用视图起始文件来解决这个问题。当渲染视图时，MVC 框架会查找一个名为 `_ViewStart.cshtml` 的文件。该文件的内容将被视为包含在视图文件本身中，我们可以利用此功能自动设置 `Layout` 属性的值。

要创建视图起始文件，请使用我们之前展示的过程向 `Views` 文件夹添加一个新的布局文件。将文件名设置为 `_ViewStart.cshtml`，并将其内容设置为与清单 5-8 所示一致。

*清单 5-8\. 创建视图起始文件*

```
@{
    Layout = "~/Views/_BasicLayout.cshtml";
}
```

我们的视图起始文件包含 `Layout` 属性的值，这意味着我们可以从 `Index.cshtml` 文件中移除相应的语句，如清单 5-9 所示。

*清单 5-9\. 更新视图以反映视图起始文件的使用*

```
@model Razor.Models.Product

@{
    ViewBag.Title = "Product Name";
}

Product Name: @Model.Name
```

我们不需要以任何方式指定要使用视图起始文件。MVC 框架会自动定位该文件并使用其内容。视图文件中定义的值具有更高优先级，这使得覆盖视图起始文件变得容易。

![Image](img/square.jpg) **警告** 理解从视图文件中省略 `Layout` 属性与将其设置为 `null` 之间的区别非常重要。如果你的视图是自包含的，并且你不想使用布局，那么请将 `Layout` 属性设置为 `null`。如果你省略了 `Layout` 属性，那么 MVC 框架将假定你*确实*想要一个布局，并且它应该使用在视图起始文件中找到的值。

#### 演示共享布局

作为布局如何共享的一个快速而简单的演示，我们向 `Home` 控制器添加了一个名为 `NameAndPrice` 的新操作方法。你可以在清单 5-10 中看到此方法的定义，该清单显示了我们向 `/Controllers/HomeController.cs` 文件所做的更改。

*清单 5-10\. 向 Home 控制器添加新的操作方法*

```
using Razor.Models;
using System;
using System.Web.Mvc;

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
    }
}
```

该操作方法只是将 `myProduct` 对象传递给视图方法，就像 `Index` 操作方法所做的那样——在实际项目中你不会这样做，但我们正在演示 Razor 功能，因此一个非常简单的示例就符合我们的需求。

在编辑器中右键单击 `NameAndPrice` 方法，然后从弹出菜单中选择 `添加视图` 以显示 `添加视图` 对话框。勾选 `创建强类型视图` 选项，并从下拉列表中选择 `Product` 类。勾选 `使用布局或母版页` 选项，如图 5-8 所示。

![Image](img/9781430242369_Fig05-08.jpg)

*图 5-8\. 创建使用布局的视图*

请注意 `使用布局` 选项下方的文本。它说明如果你已在视图起始文件中指定了要使用的视图，则应将该文本框留空。如果你此时单击 `添加` 按钮，则创建的视图将不包含设置 `Layout` 属性值的 C# 语句。

我们将显式指定视图，因此请单击文本框右侧带有省略号标签（`...`）的按钮。Visual Studio 将显示一个对话框，允许你选择布局文件，如图 5-9 所示。

![Image](img/9781430242369_Fig05-09.jpg)

*图 5-9\. 选择布局文件*

MVC 项目的惯例是将布局文件放置在 `Views` 文件夹中，这就是对话框显示该文件夹内容供你选择的原因。但这只是一个惯例，这就是为什么对话框的左侧面板允许你在项目中导航，以防你决定不遵循该惯例。

我们只定义了一个布局文件，因此选择 `_BasicLayout.cshtml` 并单击 `确定` 按钮返回 `添加视图` 对话框。你将看到布局文件的名称已填入文本框，如图 5-10 所示。

![Image](img/9781430242369_Fig05-10.jpg)

*图 5-10\. 创建视图时指定布局文件*

单击 `添加` 按钮创建 `/Views/Home/NameAndPrice.cshtml` 文件。你可以在清单 5-11 中看到此文件的内容。

*清单 5-11\. NameAndPrice 视图的内容*

```
@model Razor.Models.Product

@{
    ViewBag.Title = "NameAndPrice";
    Layout = "~/Views/_BasicLayout.cshtml";
}

<h2>NameAndPrice</h2>
```

当你指定布局时，Visual Studio 会为视图文件使用略有不同的默认内容，但你可以看到结果包含我们之前自行将布局应用于视图时使用的相同 Razor 表达式。为了完成此示例，清单 5-12 显示了对 `NameAndPrice.cshtml` 文件的一个简单添加，该添加显示了来自视图模型对象的数据值。

*清单 5-12\. 添加到 NameAndPrice 布局*

```
@model Razor.Models.Product

@{
    ViewBag.Title = "NameAndPrice";
    Layout = "~/Views/_BasicLayout.cshtml";
}
```



### 名称与价格

产品名称为 `@Model.Name`，价格为 `$@Model.Price`

启动应用并导航至 `/Home/NameAndPrice` 后，您将看到如图 5-11 所示的结果。正如您所料，布局中定义的通用元素和样式已应用于该视图，这展示了如何将布局作为模板来创建统一的视觉风格（尽管本例中的风格简单且缺乏吸引力）。

![图片](img/9781430242369_Fig05-11.jpg)

*图 5-11. 布局文件中的内容应用于 NameAndPrice 视图*

![图片](img/square.jpg) **注意** 如果我们在“添加视图”对话框中保留文本框为空，并依赖视图启动文件，也会得到相同的结果。我们之所以显式指定文件，只是为了向您展示 Visual Studio 中帮助您进行选择的功能。

### 使用 Razor 表达式

现在我们已经向您展示了视图和布局的基础知识，接下来将介绍 Razor 支持的不同类型的表达式，以及如何使用它们来创建视图内容。

在优秀的 MVC 框架应用中，操作方法（Action Method）和视图（View）所扮演的角色之间有明确的界限。就本章而言，规则很简单，我们已在表 5-1 中进行了总结。

![图片](img/tab_5_1.jpg)

我们将在本书中反复探讨这一主题。为了充分利用 MVC 框架，您需要尊重并强制执行应用不同部分之间的分离。正如您将看到的，Razor 功能强大，甚至可以使用 C# 语句——但绝不能使用 Razor 执行业务逻辑或以任何方式操作领域模型对象。

同样，您也不应格式化操作方法传递给视图的数据。相反，应让视图自行确定需要显示的数据。在本章上一节中，您可以看到一个非常简单的例子。我们定义了一个名为 `NameAndPrice` 的操作方法，它显示 `Product` 对象的 `Name` 和 `Price` 属性值。尽管我们知道需要显示哪些属性，但我们还是将完整的 `Product` 对象传递给了视图模型，如下所示：

```
...
public ActionResult NameAndPrice() {
    return View(myProduct);
}
...
```

然后，我们在视图中使用 Razor 的 `@Model` 表达式来获取我们感兴趣的属性值，如下所示：

```
...
The product name is @Model.Name and it costs $@Model.Price
...
```

我们本可以在操作方法中创建好要显示的字符串，并将其作为视图模型对象传递给视图。这样做虽然可行，但这种方法会削弱 MVC 模式的优势，并降低我们未来应对变化的能力。正如我们所说，我们将再次回到这个主题，但您应该记住，MVC 框架并不会强制要求正确使用 MVC 模式，您必须时刻注意自己所做设计和编码决策的影响。

#### 插入数据值

使用 Razor 表达式能做的最简单的事情就是将数据值插入到标记中。您可以使用 `@Model` 表达式来引用视图模型对象定义的属性和方法，或者使用 `@ViewBag` 表达式来引用您通过视图包功能（我们在第 2 章中介绍过）动态定义的属性。

您已经见过这两种表达式的例子，但为了完整性，我们在 `Home` 控制器中添加了一个名为 `DemoExpressions` 的新操作方法，它通过模型对象和视图包将数据传递给视图。您可以在代码清单 5-13 中看到这个新操作方法的定义。

*代码清单 5-13. DemoExpression 操作方法*

```
using Razor.Models;
using System;
using System.Web.Mvc;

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

我们创建了一个名为 `DemoExpression.cshtml` 的强类型视图来展示这些基本表达式类型，您可以在代码清单 5-14 中看到该视图文件的内容。

*代码清单 5-14. DemoExpression 视图文件的内容*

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
        <tr><td>库存量</td><td>@ViewBag.ProductCount</td></tr>
    </tbody>
</table>
```

在此示例中，我们创建了一个简单的 HTML 表格，并使用模型对象和视图包中的属性来填充部分单元格的值。启动应用并导航至 `/Home/DemoExpression` URL 的结果如图 5-12 所示。这仅仅是对我们迄今为止在示例中一直使用的基本 Razor 表达式的再次确认。

![图片](img/9781430242369_Fig05-12.jpg)

*图 5-12. 使用基本 Razor 表达式将数据值插入 HTML 标记*

结果看起来并不美观，因为我们没有对视图和布局生成的 HTML 元素应用任何 CSS 样式，但这个示例有助于强化基本 Razor 表达式如何用于显示从操作方法传递到视图的数据这一概念。



#### 设置属性值

到目前为止，我们所有的示例都设置了元素的内容，但你也可以使用 Razor 表达式来设置元素属性的值。清单 5-15 展示了我们如何修改 `DemoExpression` 视图，使用视图包属性来设置属性值。Razor 在 MVC 4 中处理属性的方式相当巧妙，这也是自 MVC 3 以来得到改进的领域之一。

*清单 5-15. 使用 Razor 表达式设置属性值*

```
@model Razor.Models.Product

@{
    ViewBag.Title = "DemoExpression";
    Layout = "~/Views/_BasicLayout.cshtml";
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

折扣:<input type="checkbox" checked="@ViewBag.ApplyDiscount" />
快递:<input type="checkbox" checked="@ViewBag.ExpressShip" />
供应商:<input type="checkbox" checked="@ViewBag.Supplier" />
```

我们首先使用基本的 Razor 表达式来设置 `div` 元素上一些 `data` 属性的值。数据属性，即名称以 `name-` 为前缀的属性，多年来一直是一种非正式的自定义属性创建方式，并已作为 HTML5 的一部分被纳入正式标准。我们使用了 `ApplyDiscount`、`ExpressShip` 和 `Supplier` 视图包属性的值来设置这些属性的值。

启动示例应用程序，定位到操作方法，并查看用于渲染页面的 HTML 源代码。你会看到 Razor 已经像这样设置了属性的值：

```
...
<div data-discount="False" data-express="True" data-supplier="">
    包含此元素具有数据属性
</div>
...
```

`False` 和 `True` 值对应于布尔类型的视图包值，但对于值为 `null` 的属性，Razor 做了明智的处理，即渲染一个空字符串。

但当我们查看视图的第二个新增部分时，事情变得更有趣了，这是一系列复选框，其 `checked` 属性被设置为与数据属性相同的视图包属性。Razor 渲染的 HTML 如下：

```
...
折扣: <input type="checkbox" />
快递:  <input type="checkbox" checked="checked" />
供应商: <input type="checkbox" />
...
```

在 MVC 4 中，Razor 已经能够识别诸如 `checked` 这类属性的使用方式，即属性的存在与否（而非其值）会改变元素的配置。如果 Razor 将 `False`、`null` 或空字符串作为 `checked` 属性的值插入，那么浏览器显示的复选框将会被选中。相反，当值为 `false` 或 `null` 时，Razor 会完全从元素中删除该属性，从而创建与视图数据一致的效果，如图 5-13 所示。

![图片](img/9781430242369_Fig05-13.jpg)

*图 5-13. 删除其存在即配置元素的属性的效果*

#### 使用条件语句

Razor 能够处理条件语句，这意味着我们可以根据视图数据中的值来定制视图的输出。我们开始触及 Razor 的核心，它允许你创建复杂且灵活的布局，同时这些布局仍然相当易于阅读和维护。在清单 5-16 中，我们更新了 `DemoExpression.cshtml` 视图文件，加入了一个条件语句。

*清单 5-16. 使用条件 Razor 语句*

```
@model Razor.Models.Product

@{
    ViewBag.Title = "DemoExpression";
    Layout = "~/Views/_BasicLayout.cshtml";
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

要开始一个条件语句，你需要在 C# 条件关键字（本例中为 `switch`）前放置一个 `@` 字符。你使用右花括号字符（`}`）终止代码块，就像处理常规 C# 代码块一样。

![图片](img/square.jpg) **提示** 请注意，我们必须将 `ViewBag.ProductCount` 属性的值强制转换为 `int` 类型，才能将其用于 `switch` 语句。这是必需的，因为 `switch` 语句仅适用于一组特定的类型，并且如果不进行这样的强制转换，它无法评估动态属性。

在 Razor 代码块内部，你可以通过直接定义 HTML 和 Razor 表达式来将 HTML 元素和数据值包含到视图输出中，如下所示：

```
...
<b>库存不足 (@ViewBag.ProductCount)</b>
...
@ViewBag.ProductCount
...
```

我们不需要将元素或表达式放在引号中，或以任何特殊方式标记它们——Razor 引擎会将这些解释为要以正常方式处理的输出。但是，如果你想在视图中插入不包含在 HTML 元素中的纯文本，那么你需要给 Razor 一点帮助，并在行前加上如下前缀：

```
...
@: 缺货
...
```

`@:` 字符防止 Razor 将其解释为 C# 语句，这是 Razor 遇到文本时的默认行为。你可以在图 5-14 中看到我们条件语句的结果。

![图片](img/9781430242369_Fig05-14.jpg)

*图 5-14. 在 Razor 视图中使用 Switch 语句*

条件语句在 Razor 视图中很重要，因为它们允许你根据视图从操作方法接收到的数据值来调整内容。作为额外的演示，清单 5-17 展示了在 `DemoExpression.cshtml` 视图中添加一个 `if` 语句——正如你可能想象的那样，这是一个非常常用的条件语句。

*清单 5-17. 在 Razor 视图中使用 if 语句*

```
@model Razor.Models.Product

@{
    ViewBag.Title = "DemoExpression";
    Layout = "~/Views/_BasicLayout.cshtml";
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
                @if (ViewBag.ProductCount == 0) {
                    @:缺货
                } else if (ViewBag.ProductCount == 1) {
                    <b>库存不足 (@ViewBag.ProductCount)</b>
                } else {
                    @ViewBag.ProductCount
                }
            </td>
        </tr>
    </tbody>
</table>   
```

这个条件语句产生了与 `switch` 语句相同的结果，但我们只是想演示如何将 C# 条件语句与 Razor 视图结合起来。我们将在第 18 章深入探讨视图时解释这一切是如何工作的。



#### 枚举数组与集合

在编写 MVC 应用程序时，你经常需要枚举数组或其他对象集合的内容，并为每个元素生成详细内容。为了演示如何实现，我们在 `Home` 控制器中定义了一个名为 `DemoArray` 的新操作方法，如列表 5-18 所示。

*列表 5-18\. `DemoArray` 操作方法*

```
using Razor.Models;
using System;
using System.Collections.Generic;
using System.Web.Mvc;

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

此操作方法创建了一个包含一些简单数据值的 `Product[]` 对象，并将其传递给 `View` 方法，以便使用默认视图呈现数据。

当你创建视图时，Visual Studio 不会为你提供数组和集合的选项，因此你必须在“添加视图”对话框中手动输入所需类型的详细信息。你可以在图 5-15 中看到我们是如何操作的，该图展示了我们如何创建 `DemoArray.cshtml` 视图，并指定视图模型类型为 `Razor.Models.Product[]`。

![图片](img/9781430242369_Fig05-15.jpg)

*图 5-15\. 为强类型视图手动设置视图模型类型*

你可以在列表 5-19 中看到 `DemoArray.cshtml` 视图文件的内容，包括我们为向用户呈现数组项详细信息而添加的内容。

*列表 5-19\. `DemoArray.html` 文件的内容*

```
@model Razor.Models.Product[]

@{
    ViewBag.Title = "DemoArray";
    Layout = "~/Views/_BasicLayout.cshtml";
}

@if (Model.Length > 0) {
    <table>
        <thead><tr><th>Product</th><th>Price</th></tr></thead>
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
    <h2>No product data</h2>
}
```

我们使用了 `@if` 语句根据所处理数组的长度来改变内容，并使用 `@foreach` 表达式来枚举数组内容，并为每个元素在 HTML 表格中生成一行。你可以看到这些表达式如何与它们的 C# 对应项匹配，以及我们如何在 `foreach` 循环中创建了一个名为 `p` 的局部变量，然后使用 Razor 表达式 `@p.Name` 和 `@p.Price` 引用其属性。

结果是，如果数组为空，我们生成一个 `h2` 元素；否则，在 HTML `table` 中为每个数组项生成一行。由于此示例中的数据是静态的，你始终会看到相同的结果，如图 5-16 所示。

![图片](img/9781430242369_Fig05-16.jpg)

*图 5-16\. 使用 `foreach` 语句生成元素*

#### 处理命名空间

你会注意到，在上一个示例的 `foreach` 循环中，我们必须使用 `Product` 类的完全限定名称，如下所示：

```
...
@foreach (Razor.Models.Product p in Model) {
...
```

在复杂的视图中，这可能会变得很烦人，因为你会多次引用视图模型和其他类。我们可以通过应用 `@using` 表达式将命名空间引入视图上下文来整理视图，就像我们在常规 C# 类中所做的那样。列表 5-20 展示了我们如何将 `@using` 表达式应用于之前创建的 `DemoArray.cshtml` 视图。

*列表 5-20\. 应用 `@using` 表达式*

```
@using Razor.Models
@model Product[]

@{
    ViewBag.Title = "DemoArray";
    Layout = "~/Views/_BasicLayout.cshtml";
}

@if (Model.Length > 0) {
    <table>
        <thead><tr><th>Product</th><th>Price</th></tr></thead>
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
    <h2>No product data</h2>
}
```

一个视图可以包含多个 `@using` 表达式。我们使用 `@using` 表达式导入了 `Razor.Models` 命名空间，这意味着我们可以从 `@model` 表达式和 `foreach` 循环中移除该命名空间。

### 总结

在本章中，我们向你概述了 Razor 视图引擎以及如何使用它来生成 HTML。我们向你展示了如何引用通过视图模型对象和视图包从控制器传递的数据，并且展示了如何使用 Razor 表达式根据你正在处理的数据来定制对用户的响应。在本书的其余部分，你将看到许多关于如何使用 Razor 的不同示例，我们将在第 18 章中详细描述 MVC 视图机制的工作原理。在下一章中，我们将介绍支撑 MVC 框架并帮助你从项目中获得最佳效果的基本开发和测试工具。

## 第 6 章

![图片](img/3squ.jpg)



