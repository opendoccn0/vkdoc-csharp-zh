# 辅助方法

在本章中，我将介绍*辅助方法*，它允许您将代码块和标记打包，以便在整个 MVC 框架应用程序中重用。我首先向您展示如何创建自己的辅助方法。MVC 框架提供了大量内置辅助方法，我将在本章及接下来的两章中探讨它们，首先从可用于创建 HTML 表单、输入和选择元素的辅助方法开始。表 21-1 提供了本章的摘要。

表 21-1：本章摘要

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 在视图中创建可重用的标记区域 | 创建内联辅助方法 | 1–4 |
| 创建可在多个视图中使用的标记 | 创建外部辅助方法 | 5–11 |
| 生成表单元素 | 使用 `Html.BeginForm` 和 `Html.EndForm` 辅助方法 | 12–19 |
| 使用特定路由生成表单元素 | 使用 `Html.BeginRouteForm` 辅助方法 | 20–21 |
| 生成输入元素 | 使用输入辅助方法 | 22–24 |
| 从模型对象生成输入元素 | 使用强类型输入辅助方法 | 25 |
| 生成选择元素 | 使用 `DropDownList` 和 `ListBox` 辅助方法及其强类型对应方法 | 26–27 |

## 准备示例项目

对于本章，我使用空模板创建了一个名为 `HelperMethods` 的新 Visual Studio MVC 项目，并勾选了添加核心 MVC 文件夹和引用的选项。我添加了一个 `Home` 控制器，您可以在清单 21-1 中看到它。

**清单 21-1**：`HomeController.cs` 文件的内容

```
using System.Web.Mvc;

namespace HelperMethods.Controllers {
    public class HomeController : Controller {

public ActionResult Index() {

ViewBag.Fruits = new string[] {"Apple", "Orange", "Pear"};
            ViewBag.Cities = new string[] { "New York", "London", "Paris" };

string message = "This is an HTML element: <input>";

return View((object)message);
        }
    }
}
```

在 `Index` 操作方法中，我通过视图包向视图传递了一对字符串数组，并将模型对象设置为一个字符串。我向 `Views/Home` 文件夹添加了一个名为 `Index.cshtml` 的视图。您可以在清单 21-2 中看到该视图文件的内容。这是一个强类型视图（其中模型类型为 `string`），并且我没有使用布局。

**清单 21-2**：`Index.cshtml` 文件的内容

```
@model string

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
        以下是水果：
        @foreach (string str in (string[])ViewBag.Fruits) {
            <b>@str </b>
        }
    </div>
    <div>
        以下是城市：
        @foreach (string str in (string[])ViewBag.Cities) {
            <b>@str </b>
        }
    </div>
    <div>
        以下是消息：
        <p>@Model</p>
    </div>
</body>
</html>
```

### 设置起始 URL

我希望 Visual Studio 从应用程序的根 URL 启动，而不是根据正在编辑的文件猜测 URL。从 Visual Studio 项目菜单中选择 `HelperMethods` 属性，切换到 Web 选项卡，然后在“启动操作”部分选中“特定页面”选项。您无需提供值，只需选中该选项即可。

### 测试示例应用程序

您可以通过启动应用程序来查看视图的呈现方式。Visual Studio 添加到项目中的默认路由配置将使浏览器自动请求的根 URL 映射到 `Home` 控制器的 `Index` 操作，如图 21-1 所示。

![9781430265290_Fig21-01.jpg](img/9781430265290_Fig21-01.jpg)

图 21-1：运行示例应用程序

## 创建自定义辅助方法

我将遵循前几章建立的模式，通过创建自己的自定义实现来向您介绍辅助方法。在接下来的部分中，我将向您展示两种不同的创建自定义辅助方法的技术。

### 创建内联辅助方法

最简单的一种辅助方法是*内联辅助方法*，它在视图内部定义。我可以使用 `@helper` 标签创建一个内联辅助方法来简化示例视图，如清单 21-3 所示。

**清单 21-3**：在 `Index.cshtml` 文件中创建内联辅助方法

```
@model string

@{
    Layout = null;
}

@helper ListArrayItems(string[] items) {
    foreach(string str in items) {
        <b>@str </b>
    }
}

<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Index</title>
</head>
<body>
    <div>
        以下是水果：@ListArrayItems(ViewBag.Fruits)
    </div>
    <div>
        以下是城市：@ListArrayItems(ViewBag.Cities)
    </div>
    <div>
        以下是消息：
        <p>@Model</p>
    </div>
</body>
</html>
```

内联辅助方法具有类似于常规 C# 方法的名称和参数。在示例中，我定义了一个名为 `ListArrayItems` 的辅助方法，它接受一个字符串数组作为参数。尽管内联辅助方法看起来像一个方法，但它没有返回值。辅助方法主体的内容会被处理并放入发送给客户端的响应中。



![image](img/sq.jpg) **提示** 请注意，在使用内联辅助方法时，我无需将 `ViewBag` 中的动态属性强制转换为字符串数组。这类辅助方法的一个优点在于，它乐于在运行时对类型进行求值。

内联辅助方法的主体遵循与 Razor 视图其余部分相同的语法。字面字符串被视为静态 HTML，而需要由 Razor 处理的语句则以 `@` 字符为前缀。示例中的辅助方法混合了静态 HTML 和 Razor 标签来枚举数组中的项，其输出结果与原始视图相同，但减少了视图中的重复代码。

这种方法的好处在于，如果我想更改数组内容的显示方式，只需在一处进行修改。举个简单的例子，在清单 21-4 中，你可以看到我将仅输出值的方式改为了使用 HTML 无序列表元素。

**清单 21-4**。在 `Index.cshtml` 文件中更改辅助方法的内容

```
...
@helper ListArrayItems(string[] items) {
    <ul>
        @foreach(string str in items) {
            <li>@str</li>
        }
    </ul>
}
...
```

我只需在一处进行修改，在这样一个简单的项目中，这看起来似乎微不足道，但在实际项目中，这却是保持视图简洁一致的有效方法。你可以在图 21-2 中看到此更改的结果。

![9781430265290_Fig21-02.jpg](img/9781430265290_Fig21-02.jpg)

图 21-2。更改辅助方法中的标记

![image](img/sq.jpg) **提示** 请注意，在此示例中，我必须在 `foreach` 关键字前加上 `@`，但在清单 21-4 中则不需要。这是因为辅助方法主体中的第一个元素变成了 HTML 元素，这意味着我必须使用 `@` 来告诉 Razor 我正在使用 C# 语句。在前一个示例中没有 HTML 元素，因此 Razor 假定内容为代码。这些细微差别可能难以记住，但 Visual Studio 会为你标记出此类错误。

## 创建外部辅助方法

内联辅助方法很方便，但它们只能在其声明的视图中使用，并且如果过于复杂，它们可能会占据整个视图，使其难以阅读。

另一种方法是创建外部 HTML 辅助方法，它表示为 C# 扩展方法。外部辅助方法可以更广泛地使用，但编写起来稍微麻烦一些，因为 C# 本身并不能优雅地处理 HTML 元素的生成。为了演示此功能，我在示例项目中添加了一个 `Infrastructure` 文件夹，并在其中创建了一个新的 `CustomHelpers.cs` 类文件。你可以在清单 21-5 中看到此文件的内容。

**清单 21-5**。`CustomHelpers.cs` 文件的内容

```
using System.Web.Mvc;

namespace HelperMethods.Infrastructure {
    public static class CustomHelpers {

public static MvcHtmlString ListArrayItems(this HtmlHelper html, string[] list) {

TagBuilder tag = new TagBuilder("ul");

foreach(string str in list) {
                TagBuilder itemTag = new TagBuilder("li");
                itemTag.SetInnerText(str);
                tag.InnerHtml += itemTag.ToString();
            }

return new MvcHtmlString(tag.ToString());
        }
    }
}
```

我创建的辅助方法执行与上一个示例中内联辅助方法相同的功能。它接收一个字符串数组，并生成一个 HTML `ul` 元素，其中包含数组中每个字符串对应的 `li` 元素。

辅助方法的第一个参数是一个 `HtmlHelper` 对象，前面加上 `this` 关键字，以告知 C# 编译器我正在定义一个扩展方法。`HtmlHelper` 通过表 21-2 中描述的属性，提供对创建内容时有用的信息的访问。

表 21-2。`HtmlHelper` 类定义的有用属性

| 属性 | 描述 |
| --- | --- |
| `RouteCollection` | 返回应用程序定义的路由集合 |
| `ViewBag` | 返回从操作方法传递到调用辅助方法的视图的视图包数据 |
| `ViewContext` | 返回一个 `ViewContext` 对象，该对象提供对请求详细信息及其处理方式的访问（下文将对此进行描述） |

当你想要创建适应正在处理的请求的内容时，`ViewContext` 属性最为有用。在表 21-3 中，我描述了 `ViewContext` 类定义的一些最常用的属性。

表 21-3。`ViewContext` 类定义的有用属性

| 属性 | 描述 |
| --- | --- |
| `Controller` | 返回处理当前请求的控制器 |
| `HttpContext` | 返回描述当前请求的 `HttpContext` 对象 |
| `IsChildAction` | 如果调用辅助方法的视图正在由子操作呈现，则返回 `true`（有关子操作的详细信息，请参见第 20 章） |
| `RouteData` | 返回请求的路由数据 |
| `View` | 返回调用辅助方法的 `IView` 实现的实例 |

你可以获取的关于请求的信息相当全面，但大多数情况下，辅助方法都很简单，用于保持格式的一致性。你可以使用内置的辅助方法来生成特定于请求的内容（我将在本章后面部分介绍这些辅助方法），对于更复杂的任务，你可以使用分部视图或子操作（我将在本章下一节中提供关于使用哪种方法的指导）。

在示例辅助方法中，我不需要任何关于请求的信息，但我确实需要构造一些 HTML 元素。在辅助方法中创建 HTML 的最简单方法是使用 `TagBuilder` 类，它允许你构建 HTML 字符串，而无需处理所有转义和特殊字符。`TagBuilder` 类是 `System.Web.WebPages.Mvc` 程序集的一部分，但它使用一种称为*类型转发*的功能，使其看起来像是 `System.Web.Mvc` 程序集的一部分。Visual Studio 会将这两个程序集都添加到 MVC 项目中，因此你可以轻松使用 `TagBuilder` 类，但它并未出现在 Microsoft Developer Network (MSDN) API 文档中。

我创建一个新的 `TagBuilder` 实例，将要构造的 HTML 元素名称作为构造函数参数传入。我不需要与 `TagBuilder` 类一起使用尖括号（`<` 和 `>`），这意味着我可以创建一个 `ul` 元素，如下所示：

```
...
TagBuilder tag = new TagBuilder("ul");
...
```

表 21-4 描述了 `TagBuilder` 类中最有用的成员。

表 21-4。`TagBuilder` 类的一些成员



| 成员 | 说明 |
| --- | --- |
| `InnerHtml` | 一个属性，允许你将元素内容设置为 HTML 字符串。分配给此属性的值不会被编码，这意味着它可以用于嵌套 HTML 元素。 |
| `SetInnerText(string)` | 设置 HTML 元素的文本内容。字符串参数会被编码以确保显示安全。 |
| `AddCssClass(string)` | 向 HTML 元素添加一个 CSS 类 |
| `MergeAttribute(string, string, bool)` | 向 HTML 元素添加一个属性。第一个参数是属性名称，第二个参数是值。布尔参数指定是否应替换同名的现有属性。 |

HTML 辅助方法的结果是一个 `MvcHtmlString` 对象，其内容会直接写入发送给客户端的响应中。对于示例辅助方法，我将 `TagBuilder.ToString` 方法的结果传递给新的 `MvcHtmlString` 对象的构造函数，如下所示：

```
...
return new MvcHtmlString(tag.ToString());
...
```

此语句生成包含 `ul` 和 `li` 元素的 HTML 片段，并将其返回给视图引擎，以便将其插入到响应中。

## 使用自定义外部辅助方法

使用自定义外部辅助方法与使用内联辅助方法略有不同。在清单 21-6 中，你可以看到我对 `/Views/Home/Index.cshtml` 文件所做的更改，将内联辅助方法替换为外部辅助方法。

**清单 21-6**。在 `Index.cshtml` 文件中使用自定义外部辅助方法

```
@model string
@using HelperMethods.Infrastructure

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
        Here are the fruits: @Html.ListArrayItems((string[])ViewBag.Fruits)
    </div>
    <div>
        Here are the cities: @Html.ListArrayItems((string[])ViewBag.Cities)
    </div>
    <div>
        Here is the message:
        <p>@Model</p>
    </div>
</body>
</html>
```

我需要确保包含辅助扩展方法的命名空间在作用域内。我通过使用 `@using` 标签实现了这一点，但如果你要开发大量自定义辅助方法，则应将包含它们的命名空间添加到 `/Views/Web.config` 文件中，以便它们在视图中始终可用。

我使用 `@Html.<helper>` 来引用辅助方法，其中 `<helper>` 是扩展方法的名称。在此例中，我使用 `@Html.ListArrayItems`。此表达式中的 `Html` 部分引用视图基类定义的一个属性，该属性返回一个 `HtmlHelper` 对象，而该对象正是我在清单 21-5 中应用扩展方法的类型。

我向辅助方法传递数据的方式与内联辅助方法或 C# 方法相同，尽管我必须注意将 `ViewBag` 对象的动态属性转换为外部辅助方法定义的类型（本例中为字符串数组）。这种语法不如使用内联辅助方法优雅，但这是创建可在项目中任何视图中使用的辅助方法所必须付出的部分代价。

### 了解何时使用辅助方法

既然你已经了解了辅助方法的工作原理，你可能想知道何时应该优先使用它们，而不是分部视图或子操作，尤其是这些功能的能力之间存在重叠。

我只使用辅助方法来减少视图中的重复内容，就像我在本例中所做的那样，并且仅用于最简单的内容。对于更复杂的标记和内容，我使用分部视图，并且当需要对模型数据执行任何操作时，我会使用子操作。我建议你遵循相同的方法，并尽可能保持辅助方法的使用简单。（如果我的辅助方法包含的 C# 语句超过几条——或者 C# 语句多于 HTML 元素——那么我倾向于改用子操作。）

### 管理辅助方法中的字符串编码



MVC Framework 会通过自动编码数据来保护你免受恶意数据的侵害，使其能够安全地添加到 HTML 页面中。你可以在示例应用程序的 `Home` 控制器中看到这一点，我将一个可能带来麻烦的字符串作为模型对象传递给视图，如清单 21-7 所示。

**清单 21-7**. `HomeController.cs` 文件的内容

```
using System.Web.Mvc;

namespace HelperMethods.Controllers {
    public class HomeController : Controller {

public ActionResult Index() {

ViewBag.Fruits = new string[] { "Apple", "Orange", "Pear" };
            ViewBag.Cities = new string[] { "New York", "London", "Paris" };

string message = "This is an HTML element: <input>";

return View((object)message);
        }
    }
}
```

模型对象包含一个有效的 HTML 元素，但当该值由 Razor 渲染时，会生成以下 HTML：

```
...
<div>
    Here is the message:
    <p>This is an HTML element:  &lt;input &gt;</p>
</div>
...
```

这是一项基本的安全预防措施，可防止数据值被浏览器解释为有效标记。这是常见攻击形式的基础，恶意用户会试图通过添加自己的 HTML 标记或 JavaScript 代码来破坏应用程序的行为。Razor 在视图中使用数据值时会自动对其进行编码，但辅助方法需要能够生成 HTML。因此，视图引擎赋予了它们更高层次的信任，这需要一些仔细的关注。

## 演示问题

为了演示这个问题，我在 `CustomHelpers` 类中创建了一个新的辅助方法，如清单 21-8 所示。该辅助方法接受一个字符串作为参数，并生成与我在 `Index` 视图中包含的相同的 HTML。

**清单 21-8**. 在 `CustomHelpers.cs` 文件中定义一个新的辅助方法

```
using System;
using System.Web.Mvc;

namespace HelperMethods.Infrastructure {
    public static class CustomHelpers {

public static MvcHtmlString ListArrayItems(this HtmlHelper html, string[] list) {

TagBuilder tag = new TagBuilder("ul");

foreach(string str in list) {
                TagBuilder itemTag = new TagBuilder("li");
                itemTag.SetInnerText(str);
                tag.InnerHtml += itemTag.ToString();
            }

return new MvcHtmlString(tag.ToString());
        }

public static MvcHtmlString DisplayMessage(this HtmlHelper html, string msg) {
            string result = String.Format("This is the message: <p>{0}</p>", msg);
            return new MvcHtmlString(result);
        }
    }
}
```

我使用 `String.Format` 方法生成 HTML 标记，并将结果作为参数传递给 `MvcHtmlString` 构造函数。在清单 21-9 中，你可以看到我如何更改 `/View/Home/Index.cshtml` 视图以使用新的辅助方法。（我还做了一些更改以强调来自辅助方法的内容。）

**清单 21-9**. 在 `Index.cshtml` 文件中使用 `DisplayMessage` 辅助方法

```
@model string
@using HelperMethods.Infrastructure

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
    <p>This is the content from the view:</p>
    <div style="border: thin solid black; padding: 10px">
        Here is the message:
        <p>@Model</p>
    </div>

<p>This is the content from the helper method:</p>
    <div style="border: thin solid black; padding: 10px">
        @Html.DisplayMessage(Model)
    </div>
</body>
</html>
```

你可以通过启动应用程序来查看新辅助方法的效果，如图 21-3 所示。

![9781430265290_Fig21-03.jpg](img/9781430265290_Fig21-03.jpg)

**图 21-3**. 比较数据值的编码方式

辅助方法被信任可以生成安全的内容，这很不幸，因为它会导致浏览器显示一个 `input` 元素，这是一种可能被利用来破坏应用程序的行为。

## 编码辅助方法内容

有几种不同的方法可以解决这个问题，选择哪种方法取决于你的辅助方法生成的内容的性质。最简单的解决方案是将辅助方法的返回类型更改为 `string`，如清单 21-10 所示。这会提醒视图引擎你的内容不安全，应在添加到视图之前进行编码。

**清单 21-10**. 确保 Razor 在 `CustomHelpers.cs` 文件中编码内容

```
using System.Web.Mvc;
using System;

namespace HelperMethods.Infrastructure {
    public static class CustomHelpers {

public static MvcHtmlString ListArrayItems(this HtmlHelper html, string[] list) {

TagBuilder tag = new TagBuilder("ul");

foreach(string str in list) {
                TagBuilder itemTag = new TagBuilder("li");
                itemTag.SetInnerText(str);
                tag.InnerHtml += itemTag.ToString();
            }

return new MvcHtmlString(tag.ToString());
        }

public static string DisplayMessage(this HtmlHelper html, string msg) {
            return String.Format("This is the message: <p>{0}</p>", msg);
        }
    }
}
```

这种技术会导致 Razor 对辅助方法返回的所有内容进行编码，这在生成 HTML 元素时（就像我在示例辅助方法中所做的那样）会成为一个问题，但在其他情况下则很方便。你可以在图 21-4 中看到效果。

![9781430265290_Fig21-04.jpg](img/9781430265290_Fig21-04.jpg)

**图 21-4**. 确保视图引擎对辅助方法的响应进行编码

我已经解决了 `input` 元素的问题，但我的 `p` 元素也被编码了，这不是我需要的。在这些情况下，我需要更有选择性，只对数据值进行编码，如清单 21-11 所示。

**清单 21-11**. 在 `CustomHelpers.cs` 文件中选择性地编码数据值

```
...
public static MvcHtmlString DisplayMessage(this HtmlHelper html, string msg) {
    string encodedMessage = html.Encode(msg);
    string result = String.Format("This is the message: <p>{0}</p>", encodedMessage);
    return new MvcHtmlString(result);
}
...
```

`HtmlHelper` 类定义了一个名为 `Encode` 的实例方法，它解决了问题并对字符串值进行编码，以便可以安全地包含在视图中。这种技术的问题在于你必须记住使用它。我明确地在方法开始时对所有数据值进行编码，以此作为提醒，并建议你采用类似的方法。

你可以在图 21-5 中看到此更改的结果，你会看到由外部辅助方法生成的内容与直接在视图中使用模型值生成的内容相匹配。

![9781430265290_Fig21-05.jpg](img/9781430265290_Fig21-05.jpg)

**图 21-5**. 在外部辅助方法中选择性编码内容的效果

## 使用内置表单辅助方法

MVC Framework 包含一系列内置的辅助方法，可帮助你管理 HTML 表单元素的创建。在以下部分中，我将把这些辅助方法放在上下文中，并向你展示如何使用它们。

## 创建表单元素



### HTML 表单辅助方法

Web 应用程序中最常见的交互形式之一是 HTML 表单，它也是许多不同辅助方法的主题。为了演示与表单相关的辅助方法，我对示例项目进行了一些补充。首先，我在 `Models` 文件夹中创建了一个名为 `Person.cs` 的新类文件。你可以在清单 21-12 中查看此文件的内容。`Person` 类型将作为演示表单相关辅助方法时的视图模型类，而 `Address` 和 `Role` 类型将帮助我展示一些更高级的功能。

**清单 21-12**。`Person.cs` 模型的内容

```
using System;

namespace HelperMethods.Models {

public class Person {
        public int PersonId { get; set; }
        public string FirstName { get; set; }
        public string LastName { get; set; }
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

public enum Role {
        Admin,
        User,
        Guest
    }
}
```

我还在 `Home` 控制器中添加了新的操作方法以使用模型对象，如清单 21-13 所示。

**清单 21-13**。在 `HomeController.cs` 文件中添加操作方法

```
using System.Web.Mvc;
using HelperMethods.Models;

namespace HelperMethods.Controllers {
    public class HomeController : Controller {

public ActionResult Index() {

ViewBag.Fruits = new string[] { "Apple", "Orange", "Pear" };
            ViewBag.Cities = new string[] { "New York", "London", "Paris" };

string message = "This is an HTML element: <input>";

return View((object)message);
        }

public ActionResult CreatePerson() {
            return View(new Person());
        }

[HttpPost]
        public ActionResult CreatePerson(Person person) {
            return View(person);
        }
    }
}
```

这是处理 HTML 表单的标准双方法方式，我依赖模型绑定，以便 MVC 框架将从表单数据创建一个 `Person` 对象，并将其传递给带有 `HttpPost` 属性的操作方法。（我在第 19 章中解释了 `HttpPost` 属性，模型绑定是第 24 章的主题）。

我没有以任何方式处理表单数据，因为我专注于如何在视图中生成元素。`HttpPost` 操作方法仅调用 `View` 方法并传递它作为参数接收的 `Person` 对象，这具有向用户重新显示表单数据的效果。

我将从一个标准的纯手工 HTML 表单开始，并向你展示如何使用辅助方法替换它的不同部分。你可以在清单 21-14 中看到表单的初始版本，该清单显示了我添加到 `/Views/Home` 文件夹中的 `CreatePerson.cshtml` 视图文件。

**清单 21-14**。`CreatePerson.cshtml` 文件的内容

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
    Layout = "/Views/Shared/_Layout.cshtml";
}

<h2>CreatePerson</h2>

<form action="/Home/CreatePerson" method="post">
    <div class="dataElem">
        <label>PersonId</label>
        <input name="personId" value="@Model.PersonId"/>
    </div>
    <div class="dataElem">
        <label>First Name</label>
        <input name="FirstName" value="@Model.FirstName"/>
    </div>
    <div class="dataElem">
        <label>Last Name</label>
        <input name="lastName" value="@Model.LastName"/>
    </div>
    <input type="submit" value="Submit" />
</form>
```



此视图包含一个标准的手动创建的表单，其中我使用模型对象设置了 `input` 元素的 `value` 属性值。

![image](img/sq.jpg) **提示** 请注意，我为所有 `input` 元素设置了 `name` 属性，使其与 `input` 元素所显示的模型属性相对应。MVC 框架的默认模型绑定器在处理 POST 请求时，会使用 `name` 属性来确定哪些 `input` 元素包含模型类型属性的值。如果省略 `name` 属性，表单将无法正常工作。我在第 24 章中详细介绍了模型绑定，包括如何更改此行为。

我创建了 `Views/Shared` 文件夹，并添加了一个名为 `_Layout.cshtml` 的布局文件，其内容如清单 21-15 所示。这是一个简单的布局，为表单中的 `input` 元素添加了一些 CSS 样式。

***清单 21-15***. `_Layout.cshtml` 文件的内容

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <style type="text/css">
        label { display: inline-block; width: 100px; }
        div.dataElem { margin: 5px; }
    </style>
</head>
<body>
    @RenderBody()
</body>
</html>
```

启动应用程序并导航到 `/Home/CreatePerson` URL，即可看到基本的表单功能，如图 21-6 所示。由于应用程序未以任何方式使用表单数据，因此单击“提交”按钮只会重新显示表单中的任何数据。

![9781430265290_Fig21-06.jpg](img/9781430265290_Fig21-06.jpg)

图 21-6. 在示例应用程序中使用简单的 HTML 表单

在清单 21-16 中，您可以看到示例 MVC 应用程序发送到浏览器的 HTML。我将以此向您展示辅助方法所带来的变化。

***清单 21-16***. 发送到浏览器的示例表单 HTML

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>CreatePerson</title>
    <style type="text/css">
        label { display: inline-block; width: 100px; }
        div.dataElem { margin: 5px; }
    </style>
</head>
<body>

<h2>CreatePerson</h2>

<form action="/Home/CreatePerson" method="post">
    <div class="dataElem">
        <label>PersonId</label>
        <input name="personId" value="0" />
    </div>
    <div class="dataElem">
        <label>First Name</label>
        <input name="FirstName" />
    </div>
    <div class="dataElem">
        <label>Last Name</label>
        <input name="lastName" />
    </div>
    <input type="submit" value="Submit" />
</form>
</body>
</html>
```

![image](img/sq.jpg) **注意** 使用辅助方法生成 `form` 和 `input` 等 HTML 元素并非强制要求。如果您愿意，可以使用静态 HTML 标签编写它们，并使用视图数据或视图模型对象填充值，就像我在本节中所做的那样。在后续章节中，我使用辅助方法生成的 HTML 是干净的，没有特殊的属性值或需要您必须使用它们的技巧。但它们可以轻松确保 HTML 与应用程序同步，例如，路由配置的更改将自动反映在您的表单中。辅助方法是为了方便而提供的，而不是因为它们创建了必不可少或特殊的 HTML，如果它们不适合您的开发风格，您不必使用它们。

## 创建表单元素

两个最有用（也是最常用）的辅助方法是 `Html.BeginForm` 和 `Html.EndForm`。这些辅助方法创建 HTML `form` 标签，并为表单生成一个基于应用程序路由机制的有效 `action` 属性。

`BeginForm` 方法有 13 种不同的重载版本，允许您越来越具体地指定如何生成最终的 `form` 元素。对于示例应用程序，我只需要最基本的版本，它不带任何参数，并创建一个 `form` 元素，其 `action` 属性确保表单将回发到导致当前视图生成的同一操作方法。您可以在清单 21-17 中看到我如何应用此 `BeginForm` 重载和 `EndForm` 辅助方法。`EndForm` 辅助方法只有一个定义，它只是通过向视图添加 `</form>` 来关闭 `form` 元素。

***清单 21-17***. 在 `CreatePerson.cshtml` 文件中使用 `BeginForm` 和 `EndForm` 辅助方法

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
    Layout = "/Views/Shared/_Layout.cshtml";
}
<h2>CreatePerson</h2>

@{Html.BeginForm();}
    <div class="dataElem">
        <label>PersonId</label>
        <input name="personId" value="@Model.PersonId"/>
    </div>
    <div class="dataElem">
        <label>First Name</label>
        <input name="FirstName" value="@Model.FirstName"/>
    </div>
    <div class="dataElem">
        <label>Last Name</label>
        <input name="lastName" value="@Model.LastName"/>
    </div>
    <input type="submit" value="Submit" />
@{Html.EndForm();}
```

请注意，我必须将对辅助方法的调用视为 C# 语句。这是因为辅助方法将其标签写入输出的方式。这是一个相当丑陋的结果，但这并不重要，因为这些辅助方法很少以这种方式使用。一种更常见的方法如清单 21-18 所示，它将 `BeginForm` 辅助方法的调用包装在 `using` 表达式中。在 `using` 块结束时，.NET 运行时调用 `BeginForm` 方法返回的对象的 `Dispose` 方法，该方法会为您调用 `EndForm` 方法。（您可以通过下载 MVC 框架的源代码并查看 `System.Web.Mvc.Html.FormExtensions` 类来了解其工作原理。）

***清单 21-18***. 在 `CreatePerson.cshtml` 文件中创建自闭合表单

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
    Layout = "/Views/Shared/_Layout.cshtml";
}
<h2>CreatePerson</h2>

@using(Html.BeginForm()) {
    <div class="dataElem">
        <label>PersonId</label>
        <input name="personId" value="@Model.PersonId"/>
    </div>
    <div class="dataElem">
        <label>First Name</label>
        <input name="FirstName" value="@Model.FirstName"/>
    </div>
    <div class="dataElem">
        <label>Last Name</label>
        <input name="lastName" value="@Model.LastName"/>
    </div>
    <input type="submit" value="Submit" />
}
```

这种方法被称为自闭合表单，是我在自己的项目中使用的。我喜欢代码块包含表单的方式，并且可以清楚地看到哪些元素将出现在开始和结束 `form` 标签之间。

`BeginForm` 方法的其他 12 种变体允许您更改所创建的 `form` 元素的不同方面。这些重载中有很多重复，因为它们允许您逐步更具体地提供详细信息。在表 21-5 中，我列出了最重要的重载，这些是您在 MVC 应用程序中会经常使用的。`BeginForm` 方法的其他重载（我已省略）是为了与 C# 支持创建动态对象之前发布的 MVC 框架版本兼容而提供的。

表 21-5. `BeginForm` 辅助方法的重载



| 重载方法 | 描述 |
| --- | --- |
| `BeginForm()` | 创建一个表单，该表单会回发到其来源的操作方法 |
| `BeginForm(action, controller)` | 创建一个表单，该表单会回发到以字符串形式指定的操作方法和控制器 |
| `BeginForm(action, controller, method)` | 与上一个重载方法类似，但允许你使用 `System.Web.Mvc.FormMethod` 枚举中的值来指定 `method` 属性的值 |
| `BeginForm(action, controller, method, attributes)` | 与上一个重载方法类似，但允许你为表单元素指定属性，该对象中的属性将用作属性名称 |
| `BeginForm(action, controller, routeValues, method, attributes)` | 与上一个重载方法类似，但允许你为应用程序路由配置中的可变路由段指定值，该对象中的属性与路由变量相对应 |

我已经向你展示了 `BeginForm` 方法最简单的版本，这也是示例应用所需的全部内容，但在清单 21-19 中，你可以看到最复杂的版本，其中我指定了关于如何构建表单元素的额外信息。

**清单 21-19.** 在 `CreatePerson.cs` 文件中使用 `BeginForm` 方法最复杂的重载

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
    Layout = "/Views/Shared/_Layout.cshtml";
}
<h2>CreatePerson</h2>

@using (Html.BeginForm("CreatePerson", "Home",
    new { id = "MyIdValue" }, FormMethod.Post,
    new { @class = "personClass", data_formType="person"})) {

<div class="dataElem">
        <label>PersonId</label>
        <input name="personId" value="@Model.PersonId"/>
    </div>
    <div class="dataElem">
        <label>First Name</label>
        <input name="FirstName" value="@Model.FirstName"/>
    </div>
    <div class="dataElem">
        <label>Last Name</label>
        <input name="lastName" value="@Model.LastName"/>
    </div>
    <input type="submit" value="Submit" />
}
```

在此示例中，我明确指定了一些本可由 MVC 框架自动推断的细节，例如操作名称和控制器。我还指定了表单应使用 HTTP POST 方法提交，而该方法本来也会被默认使用。

更有趣的参数是那些用于设置路由变量值以及为表单元素设置属性的参数。我使用路由值参数来为默认路由中的 `id` 段变量指定一个值（该路由由 Visual Studio 在创建项目时添加到 `/App_Start/RouteConfig.cs` 文件中），并定义了 `class` 和 `data` 属性。（数据属性是你可以添加到元素中的自定义属性，用于处理 HTML 内容。）以下是调用 `BeginForm` 方法生成的 HTML 表单标签：

```
...
<form action="/Home/CreatePerson/MyIdValue" class="personClass" data-formType="person"
    method="post">
...
```

你可以看到，`id` 属性的值已附加到目标 URL 中，并且 `class` 和 `data` 属性也已应用于该元素。请注意，我在调用 `BeginForm` 时指定了一个名为 `data_formType` 的属性，但最终输出中却出现了 `data-formType` 属性。你无法在动态对象中指定包含连字符的属性名称，因此我使用了下划线，它会自动映射到输出中的连字符，从而巧妙地避免了 C# 和 HTML 语法之间的不匹配。（当然，我还必须在属性名称 `class` 前加上 `@` 前缀，以便能够将 C# 保留关键字用作 `class` 属性的属性名称。）

## 指定表单使用的路由

当你使用 `BeginForm` 方法时，MVC 框架会在路由配置中找到第一个可用于生成 URL 的路由，该 URL 将指向所需的操作和控制器。本质上，你让框架自行决定路由选择。如果你希望确保使用特定的路由，则可以使用 `BeginRouteForm` 辅助方法。为了演示此功能，我在 `/App_Start/RouteConfig.cs` 文件中添加了一条新路由，如清单 21-20 所示。

**清单 21-20.** 向 `RouteConfig.cs` 文件添加新路由

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace HelperMethods {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

routes.MapRoute(
                name: "Default",
                url: "{controller}/{action}/{id}",
                defaults: new { controller = "Home", action = "Index",
                    id = UrlParameter.Optional }
            );

routes.MapRoute(
                name: "FormRoute",
                url: "app/forms/{controller}/{action}"
            );
        }
    }
}
```

如果我使用此路由配置调用 `BeginForm` 方法，最终将得到一个表单元素，其 `action` 属性包含的 URL 是根据默认路由创建的。在清单 21-21 中，你可以看到我如何通过 `BeginRouteForm` 方法指定应使用新路由。

**清单 21-21.** 在 `CreatePerson.cshtml` 文件中指定应使用的路由

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
    Layout = "/Views/Shared/_Layout.cshtml";
}
<h2>CreatePerson</h2>

@using(Html.BeginRouteForm("FormRoute", new {}, FormMethod.Post,
    new { @class = "personClass", data_formType="person"})) {

<div class="dataElem">
        <label>PersonId</label>
        <input name="personId" value="@Model.PersonId"/>
    </div>
    <div class="dataElem">
        <label>First Name</label>
        <input name="FirstName" value="@Model.FirstName"/>
    </div>
    <div class="dataElem">
        <label>Last Name</label>
        <input name="lastName" value="@Model.LastName"/>
    </div>
    <input type="submit" value="Submit" />
}
```

这将生成以下表单标签，其 `action` 属性与新路由的结构相对应：

```
...
<form action="/app/forms/Home/CreatePerson" class="personClass"
    data-formType="person" method="post">
...
```

![image](img/sq.jpg) **提示** `BeginRouteForm` 方法有一系列不同的重载，允许你为表单元素指定不同程度的细节，就像 `BeginForm` 方法一样。它们遵循与 `BeginForm` 对应方法相同的结构。有关详细信息，请参阅 API 文档。

## 使用输入辅助方法

除非你还创建一些输入元素，否则 HTML 表单毫无用处。表 21-6 显示了可用于创建输入元素的基本辅助方法，并给出了它们生成的 HTML 示例。对于所有这些辅助方法，第一个参数用于设置输入元素的 `id` 和 `name` 属性的值，第二个参数用于设置 `value` 属性。

**表 21-6.** 基本输入 HTML 辅助方法



| HTML 元素 | 示例 |
| --- | --- |
| 复选框 | `Html.CheckBox("myCheckbox", false)` 
输出:
`<input id="myCheckbox" name="myCheckbox" type="checkbox" value="true" />`
`<input name="myCheckbox" type="hidden" value="false" />` |
| 隐藏字段 | `Html.Hidden("myHidden", "val")` 
输出:
`<input id="myHidden" name="myHidden" type="hidden" value="val" />` |
| 单选按钮 | `Html.RadioButton("myRadiobutton", "val", true)` 
输出:
`<input checked="checked" id="myRadiobutton" name="myRadiobutton"type="radio" value="val" />` |
| 密码框 | `Html.Password("myPassword", "val")` 
输出:
`<input id="myPassword" name="myPassword" type="password" value="val" />` |
| 文本区域 | `Html.TextArea("myTextarea", "val", 5, 20, null)` 
输出:
`<textarea cols="20" id="myTextarea" name="myTextarea" rows="5"> val</textarea>` |
| 文本框 | `Html.TextBox("myTextbox", "val")` 
输出:
`<input id="myTextbox" name="myTextbox" type="text" value="val" />` |

每个辅助方法都有多个重载。表格中展示的是最简单的版本，但你可以提供一个额外的对象参数来指定 HTML 属性，就像我在上一节中对表单元素所做的那样。

![image](img/sq.jpg) **注意** 请注意，复选框辅助方法（`Html.CheckBox`）会渲染*两个* input 元素。它渲染一个复选框，然后渲染一个同名的隐藏 input 元素。这是因为当复选框未被选中时，浏览器不会提交其值。拥有隐藏控件可以确保 MVC 框架在这种情况下能从隐藏字段获取值。

你可以在清单 21-22 中看到我如何使用这些基本的输入辅助方法。

**清单 21-22.** 在 `CreatePerson.cshtml` 文件中使用基本输入元素辅助方法

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
    Layout = "/Views/Shared/_Layout.cshtml";
}
<h2>CreatePerson</h2>

@using(Html.BeginRouteForm("FormRoute", new {}, FormMethod.Post,
    new { @class = "personClass", data_formType="person"})) {

<div class="dataElem">
        <label>PersonId</label>
        @Html.TextBox("personId", @Model.PersonId)
    </div>
    <div class="dataElem">
        <label>First Name</label>
        @Html.TextBox("firstName", @Model.FirstName)
    </div>
    <div class="dataElem">
        <label>Last Name</label>
        @Html.TextBox("lastName", @Model.LastName)
    </div>
    <input type="submit" value="Submit" />
}
```

你可以在清单 21-23 中看到此视图生成的 HTML input 元素。输出与原始表单元素类似，但你可以看到 MVC 框架的一些痕迹，以一些数据属性的形式出现，这些属性是为了支持表单验证而添加的，我将在第 25 章中介绍。

**清单 21-23.** 由基本输入辅助方法创建的 Input 元素

```
...
<form action="/app/forms/Home/CreatePerson" class="personClass" data-formType="person"
        method="post">
    <div class="dataElem">
        <label>PersonId</label>
        <input data-val="true" data-val-number="The field PersonId must be a number."
            data-val-required="The PersonId field is required." id="personId"
            name="personId" type="text" value="0" />
    </div>
    <div class="dataElem">
        <label>First Name</label>
        <input id="firstName" name="firstName" type="text" value="" />
    </div>
    <div class="dataElem">
        <label>Last Name</label>
        <input id="lastName" name="lastName" type="text" value="" />
    </div>
    <input type="submit" value="Submit" />
</form>
...
```

## 从模型属性生成 Input 元素

我在上一节中使用的辅助方法没有问题，但我仍然需要确保作为第一个参数传递的值与作为第二个参数传递的模型值相对应。如果它们不一致，那么 MVC 框架将无法从表单数据重建模型对象，因为 input 元素的 name 属性和表单值将不匹配。对于我在表 21-6 中列出的每个方法，都有一个接受单个字符串参数的重载版本，我在清单 21-24 中使用了这个版本。

**清单 21-24.** 在 `CreatePerson.cshtml` 文件中根据模型属性名称生成 Input 元素

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
    Layout = "/Views/Shared/_Layout.cshtml";
}
<h2>CreatePerson</h2>

@using(Html.BeginRouteForm("FormRoute", new {}, FormMethod.Post,
    new { @class = "personClass", data_formType="person"})) {

<div class="dataElem">
        <label>PersonId</label>
        @Html.TextBox("PersonId")
    </div>
    <div class="dataElem">
        <label>First Name</label>
        @Html.TextBox("firstName")
    </div>
    <div class="dataElem">
        <label>Last Name</label>
        @Html.TextBox("lastName")
    </div>
    <input type="submit" value="Submit" />
}
```

该字符串参数用于搜索视图数据、`ViewBag` 和视图模型，以找到可用于作为 input 元素基础的数据项。例如，如果你调用 `@Html.TextBox("DataValue")`，MVC 框架会尝试查找与键 `DataValue` 对应的某个数据项。会检查以下位置：

*   `ViewBag.DataValue`
*   `@Model.DataValue`

找到的第一个值将用于设置生成的 HTML 的 value 属性。（最后一次检查 `@Model.DataValue` 仅在视图的视图模型包含名为 `DataValue` 的属性或字段时才有效。）

如果我指定一个像 `DataValue.First.Name` 这样的字符串，搜索会变得更加复杂。MVC 框架会尝试点分隔元素的不同排列组合，例如：

*   `ViewBag.DataValue.First.Name`
*   `ViewBag.DataValue["First"].Name`
*   `ViewBag.DataValue["First.Name"]`
*   `ViewBag.DataValue["First"]["Name"]`

会检查许多排列组合。同样，找到的第一个值将被使用，并终止搜索。这种技术有明显的性能考虑，但请记住，视图包中通常只有少数几个项目，因此搜索它们不会花费太多时间。

## 使用强类型输入辅助方法

对于我在表 21-6 中描述的每个基本输入辅助方法，都有对应的*强类型*辅助方法。你可以在表 21-7 中看到这些辅助方法以及它们生成的 HTML 示例。这些辅助方法只能用于强类型视图。（其中一些辅助方法会生成有助于客户端表单验证的属性。为简洁起见，我在表中省略了这些属性。）

表 21-7. 强类型输入 HTML 辅助方法



| HTML 元素 | 示例 |
| --- | --- |
| 复选框 | `Html.CheckBoxFor(x => x.IsApproved)` 输出：`<input id="IsApproved" name="IsApproved" type="checkbox" value="true" />` `<input name="IsApproved" type="hidden" value="false" />` |
| 隐藏字段 | `Html.HiddenFor(x => x.FirstName)` 输出：`<input id="FirstName" name="FirstName" type="hidden" value="" />` |
| 单选按钮 | `Html.RadioButtonFor(x => x.IsApproved, "val")` 输出：`<input id="IsApproved" name="IsApproved" type="radio" value="val" />` |
| 密码框 | `Html.PasswordFor(x => x.Password)` 输出：`<input id="Password" name="Password" type="password" />` |
| 文本区域 | `Html.TextAreaFor(x => x.Bio, 5, 20, new{})` 输出：`<textarea cols="20" id="Bio" name="Bio" rows="5">Bio value</textarea>` |
| 文本框 | `Html.TextBoxFor(x => x.FirstName)` 输出：`<input id="FirstName" name="FirstName" type="text" value="" />` |

强类型输入辅助方法基于 lambda 表达式工作。传递给表达式的值是视图模型对象，你可以选择用于设置 value 属性的字段或属性。你可以在示例应用的 `CreatePerson.cshtml` 视图中看到我如何使用这类辅助方法，详见清单 21-25。

**清单 21-25.** 在 `CreatePerson.cshtml` 文件中使用强类型输入辅助方法

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
    Layout = "/Views/Shared/_Layout.cshtml";
}
<h2>CreatePerson</h2>

@using(Html.BeginRouteForm("FormRoute", new {}, FormMethod.Post,
    new { @class = "personClass", data_formType="person"})) {

<div class="dataElem">
        <label>PersonId</label>
        @Html.TextBoxFor(m => m.PersonId)
    </div>
    <div class="dataElem">
        <label>First Name</label>
        @Html.TextBoxFor(m => m.FirstName)
    </div>
    <div class="dataElem">
        <label>Last Name</label>
        @Html.TextBoxFor(m => m.LastName)
    </div>
    <input type="submit" value="Submit" />
}
```

这些辅助方法生成的 HTML 并无不同，但我在自己的项目中使用强类型辅助方法，因为它们能减少因拼写属性名称错误而导致出错的可能性。

## 创建选择元素

表 21-8 展示了可用于创建选择元素的辅助方法。这些方法可用于从下拉列表中选择单个项目，或呈现一个允许多选项目的多选元素。与其他表单元素一样，这些辅助方法也有弱类型和强类型版本。

表 21-8. 渲染选择元素的 HTML 辅助方法

| HTML 元素 | 示例 |
| --- | --- |
| 下拉列表 | `Html.DropDownList("myList", new SelectList(new [] {"A", "B"}), "Choose")` 输出：`<select id="myList" name="myList"> <option value="">Choose</option> <option>A</option> <option>B</option> </select>` |
| 下拉列表 | `Html.DropDownListFor(x => x.Gender, new SelectList(new [] {"M", "F"}))` 输出：`<select id="Gender" name="Gender"> <option>M</option> <option>F</option> </select>` |
| 多选列表 | `Html.ListBox("myList", new MultiSelectList(new [] {"A", "B"}))` 输出：`<select id="myList" multiple="multiple" name="myList"> <option>A</option> <option>B</option> </select>` |
| 多选列表 | `Html.ListBoxFor(x => x.Vals, new MultiSelectList(new [] {"A", "B"}))` 输出：`<select id="Vals" multiple="multiple" name="Vals"> <option>A</option> <option>B</option> </select>` |

选择辅助方法接受 `SelectList` 或 `MultiSelectList` 参数。这两个类的区别在于，`MultiSelectList` 具有构造函数选项，允许你指定在页面初始渲染时应选择多个项目。

这两个类都操作对象的 `IEnumerable` 序列。在表 21-8 中，我创建了包含要显示的列表项的内联数组，但 `SelectList` 和 `MultiSelectList` 的一个不错特性是，它们可以从对象（包括模型对象）中提取列表项的值。你可以在清单 21-26 中看到我如何为 `Person` 模型的 `Role` 属性创建选择元素。

**清单 21-26.** 在 `CreatePerson.cshtml` 文件中为 `Person.Role` 属性创建选择元素

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
    Layout = "/Views/Shared/_Layout.cshtml";
}
<h2>CreatePerson</h2>

@using(Html.BeginRouteForm("FormRoute", new {}, FormMethod.Post,
    new { @class = "personClass", data_formType="person"})) {

<div class="dataElem">
        <label>PersonId</label>
        @Html.TextBoxFor(m => m.PersonId)
    </div>
    <div class="dataElem">
        <label>First Name</label>
        @Html.TextBoxFor(m => m.FirstName)
    </div>
    <div class="dataElem">
        <label>Last Name</label>
        @Html.TextBoxFor(m => m.LastName)
    </div>
    <div class="dataElem">
        <label>Role</label>
        @Html.DropDownListFor(m => m.Role,
            new SelectList(Enum.GetNames(typeof(HelperMethods.Models.Role))))
    </div>
    <input type="submit" value="Submit" />
}
```

我将 `Role` 属性定义为来自同一类文件中定义的 `Role` 枚举的值。由于 `SelectList` 和 `MultiSelectList` 对象操作的是 `IEnumerable` 对象，我必须使用 `Enum.GetNames` 方法才能将 `Role` 枚举用作选择元素的源。你可以在清单 21-27 中看到视图最新版本生成的 HTML，其中包括选择元素。

**清单 21-27.** `CreatePerson` 视图生成的 HTML

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>CreatePerson</title>
    <style type="text/css">
        label { display: inline-block; width: 100px;}
        .dataElem { margin: 5px;}
    </style>
</head>
<body>

<h2>CreatePerson</h2>

<form action="/app/forms/Home/CreatePerson" class="personClass"
            data-formType="person" method="post">
    <div class="dataElem">
        <label>PersonId</label>
        <input data-val="true" data-val-number="The field PersonId must be a number." data-val-required="The PersonId field is required." id="PersonId" name="PersonId" type="text" value="0" />
    </div>
    <div class="dataElem">
        <label>First Name</label>
        <input id="FirstName" name="FirstName" type="text" value="" />
    </div>
    <div class="dataElem">
        <label>Last Name</label>
        <input id="LastName" name="LastName" type="text" value="" />
    </div>
    <div class="dataElem">
        <label>Role</label>
        <select data-val="true" data-val-required="The Role field is required."
                id="Role" name="Role">
            <option selected="selected">Admin</option>
            <option>User</option>
            <option>Guest</option>
        </select>
    </div>
    <input type="submit" value="Submit" />
</form>
</body>
</html>
```

## 总结

在本章中，我介绍了辅助方法的概念，你可以在视图中使用它们以可重用的方式生成内容块。我首先向你展示了如何创建自定义的内联和外部辅助方法，然后介绍了可用于创建 HTML 表单、输入和选择元素的辅助方法。在下一章中，我将继续这个主题，并向你展示如何使用*模板化辅助方法*。

## 第 22 章

![image](img/frontdot.jpg)

模板化辅助方法



