# 辅助方法

在本章中，我们将介绍*辅助方法*，它允许你将代码块和标记打包，以便在整个 MVC 框架应用程序中重用。我们首先向你展示如何创建自己的辅助方法。MVC 框架附带了一系列广泛的内置辅助方法，我们将在本章及后续章节中探讨它们，首先从可用于创建 HTML `form`、`input` 和 `select` 元素的辅助方法开始。

### 创建示例项目

对于本章，我们使用 `Basic` 模板选项创建了一个名为 `HelperMethods` 的新 Visual Studio MVC 项目。我们添加了一个 `Home` 控制器，你可以在清单 19-1 中看到它。

*清单 19-1. HelperMethods 项目中的 Home 控制器*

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

我们通过视图包功能向视图传递了一对 `string` 数组，并将模型对象设置为一个 `string`。我们在 `/Views/Home` 文件夹中创建了 `Index.cshtml` 视图文件，你可以在清单 19-2 中看到该文件的内容。这是一个强类型视图（其中模型类型为 `string`），并且我们没有使用布局。

*清单 19-2. Index.cshtml 文件的内容*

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

你可以通过启动应用程序来查看视图的渲染方式——Visual Studio 添加到项目中的默认路由配置会将浏览器自动请求的根 URL 映射到 `Home` 控制器的 `Index` 动作，如图 图 19-1 所示。

![Image](img/9781430242369_Fig19-01.jpg)

*图 19-1. 运行示例应用程序*

### 创建自定义辅助方法

我们将遵循过去几章建立的模式，通过创建自己的实现来向你介绍辅助方法。在接下来的章节中，我们将向你展示两种不同的创建自定义辅助方法的技术。



#### 创建内联辅助方法

最简单的辅助方法是*内联辅助方法*，它在视图中定义。我们可以使用 `@helper` 标签创建一个内联辅助方法来简化示例视图，如代码清单 19-3 所示。

*代码清单 19-3\. 创建内联辅助方法*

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
Here are the fruits: @ListArrayItems(ViewBag.Fruits)
    </div>
    <div>
Here are the cities: @ListArrayItems(ViewBag.Cities)
    </div>
    <div>
        Here is the message:
        <p>@Model</p>
    </div>
</body>
</html>
```

内联辅助方法拥有与常规 C# 方法类似的名称和参数。在示例中，我们定义了一个名为 `ListArrayItems` 的辅助方法，它接受一个字符串数组作为参数。虽然内联辅助方法看起来像方法，但它没有返回值。辅助方法体中的内容会被处理并放入发送给客户端的响应中。

![Image](img/square.jpg) **提示** 请注意，在使用内联辅助方法时，我们无需将 `ViewBag` 中的动态属性强制转换为字符串数组。这类辅助方法的一个特性是，它乐于在运行时评估类型。

内联辅助方法的主体遵循与 Razor 视图其余部分相同的语法。字面字符串被视为静态 HTML，而需要 Razor 处理的语句则以 `@` 字符为前缀。示例中的辅助方法混合了静态 HTML 和 Razor 标签来枚举数组中的项，其输出与原始视图相同，但减少了重复的代码和标记。

这种方法的好处是，如果我们想改变数组内容的显示方式，只需修改一处。举个简单的例子，在代码清单 19-4 中，你可以看到我们如何从直接输出值切换到使用 HTML 无序列表元素。

*代码清单 19-4\. 更改辅助方法的内容*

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

我们只需在一个地方进行更改，在如此简单的项目中这似乎是个微不足道的优势，但在实际项目中，这可能是保持视图简洁和一致性的有用方法。你可以在图 19-2 中看到此更改的结果。

![Image](img/square.jpg) **提示** 请注意，在此示例中，我们必须在 `foreach` 关键字前加上 `@`，但在代码清单 19-3 中则不需要。这是因为我们辅助方法体中的第一个元素变成了 HTML 元素，这意味着我们必须使用 `@` 来告诉 Razor 我们正在使用 C# 语句。在前一个示例中没有 HTML 元素，因此 Razor 假定内容为代码。这些解析器的小特性可能难以记住，但幸运的是，Visual Studio 会为你标记出此类错误。

![Image](img/9781430242369_Fig19-02.jpg)

*图 19-2\. 更改辅助方法中的标记*

#### 创建外部辅助方法

内联辅助方法很方便，但它们只能在其声明的视图中使用，而且如果它们过于复杂，可能会占据整个视图，使其难以阅读。

另一种选择是创建外部 HTML 辅助方法，它表示为 C# 扩展方法。外部辅助方法可以更广泛地使用，但编写起来稍微麻烦一些，因为 C# 本身并不能非常优雅地处理 HTML 元素的生成。

为了演示此功能，我们在示例项目中创建了一个 `Infrastructure` 文件夹，并在其中创建了一个新的 `CustomHelpers.cs` 类文件。你可以在代码清单 19-5 中看到此文件的内容。

*代码清单 19-5\. CustomerHelpers.cs 文件的内容*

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

我们创建的辅助方法执行与上一个示例中内联辅助方法相同的功能——它接受一个字符串数组，并生成一个 HTML `ul` 元素，其中包含数组中每个 `string` 对应的 `li` 元素。

辅助方法的第一个参数是一个 `HtmlHelper` 对象，前缀为 `this` 关键字，用于告诉 C# 编译器我们正在定义一个扩展方法。`HtmlHelper` 通过表 19-1 中描述的属性，提供对创建内容时有用的信息的访问。

![Image](img/tab_19_1.jpg)

当你想要创建适应正在处理的请求的内容时，`ViewContext` 属性最为有用。在表 19-2 中，我们描述了 `ViewContext` 类定义的一些最常用的属性。

![Image](img/tab_19_2.jpg)

你可以获取的关于请求的信息相当全面，但大多数情况下，辅助方法都很简单，用于保持格式一致。你可以使用内置的辅助方法来生成特定于请求的内容（我们将在本章后面介绍这些辅助方法），并且对于更复杂的任务，你可以使用分部视图或子操作（我们将在本章下一节中提供关于使用哪种方法的指导）。

在我们的示例辅助方法中，我们不需要任何关于请求的信息，但我们需要构造一些 HTML 元素。在辅助方法中创建 HTML 的最简单方法是使用 `TagBuilder` 类，它允许你构建 HTML 字符串，而无需处理所有转义和特殊字符。`TagBuilder` 类是 `System.Web.WebPages.Mvc` 程序集的一部分，但使用一种称为*类型转发*的功能，使其看起来像是 `System.Web.Mvc` 程序集的一部分。Visual Studio 会将这两个程序集添加到 MVC 项目中，因此你可以轻松使用 `TagBuilder` 类，但它不会出现在 Microsoft Developer Network (MSDN) API 文档中。

我们创建一个新的 `TagBuilder` 实例，将要构造的 HTML 元素的名称作为构造函数参数传入。我们不需要在 `TagBuilder` 类中使用尖括号（`<` 和 `>`），这意味着我们可以像这样创建一个 `ul` 元素：

```
...
TagBuilder tag = new TagBuilder("ul");
...
```

表 19-3 描述了 `TagBuilder` 类最有用的成员。

![Image](img/tab_19_3.jpg)
![Image](img/tab_19_3a.jpg)

HTML 辅助方法的结果是一个 `MvcHtmlString` 对象，其内容会直接写入发送给客户端的响应中。对于我们的示例辅助方法，我们将 `TagBuilder.ToString` 方法的结果传递给一个新的 `MvcHtmlString` 对象的构造函数，如下所示：

```
...
return new MvcHtmlString(tag.ToString());
...
```

此语句生成包含我们的 `ul` 和 `li` 元素的 HTML 片段，并将其返回给视图引擎，以便将其插入到响应中。



#### 使用自定义外部辅助方法

使用自定义外部辅助方法与使用内联辅助方法略有不同。在清单 19-6 中，你可以看到我们对 `/Views/Home/Index.cshtml` 文件所做的修改，用外部辅助方法替换了内联辅助方法。

*清单 19-6\. 在 Index.cshtml 视图文件中使用自定义外部辅助方法*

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

我们需要确保包含辅助扩展方法的命名空间在作用域内。我们通过 `@using` 标签实现了这一点，但如果你要开发大量自定义辅助方法，则应将包含它们的命名空间添加到 `/Views/Web.config` 文件中，以便它们在视图中始终可用。

我们使用 `@Html.<helper>` 来引用辅助方法，其中 `<helper>` 是扩展方法的名称——在我们的例子中，这意味着我们使用 `@Html.ListArrayItems`。此表达式中的 `Html` 部分引用视图基类定义的一个属性，该属性返回一个 `HtmlHelper` 对象——这正是我们在清单 19-5 中应用扩展方法的类型。

我们向辅助方法传递数据的方式与内联辅助方法或 C# 方法相同，尽管我们必须注意将 `ViewBag` 对象的动态属性转换为外部辅助方法定义的类型——在本例中是一个 `string` 数组。这种语法不如使用内联辅助方法优雅，但这是创建可在项目中任何视图中使用的辅助方法所必须付出的代价之一。

**了解何时使用辅助方法**

既然你已经了解了辅助方法的工作原理，你可能会想知道何时应该优先使用它们，而不是分部视图或子操作——尤其是这些功能之间存在重叠。

我们仅使用辅助方法来减少视图中的重复代码，就像我们在示例中所做的那样——并且仅用于最简单的内容。对于更复杂的标记和内容，我们使用分部视图；如果需要执行任何模型数据的操作，则使用子操作。我们建议你遵循相同的方法，并尽可能保持辅助方法的使用简单（如果我们的辅助方法包含超过几个 C# 语句——或者 C# 语句多于 HTML 元素——那么我们倾向于改用子操作）。

### 管理辅助方法中的字符串编码

MVC 框架通过自动编码数据来保护你免受恶意数据的侵害，以便数据可以安全地添加到网页中。你可以在我们的示例应用程序中看到这一点，我们将一个可能有问题的字符串作为模型对象传递给视图，如清单 19-7 所示，其中我们重复了 `Home` 控制器的代码。

*清单 19-7\. 示例项目中的 Home 控制器*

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
<p>This is an HTML element: &lt;input&gt;</p>
</div>
...
```

这是一项基本的安全预防措施，可防止数据值被浏览器解释为有效标记——这是常见网站攻击形式的基础，恶意用户会试图通过添加自己的 HTML 标记或 JavaScript 代码来破坏应用程序的行为。

Razor 在视图中使用数据值时自动对其进行编码，但辅助方法需要能够生成 HTML，因此视图引擎对它们给予了更高程度的信任——这可能需要一些仔细的关注。

#### 演示问题

为了演示这个问题，我们在 `CustomerHelpers` 类中创建了一个新的辅助方法，如清单 19-8 所示。此辅助方法接受一个字符串作为参数，并生成与我们在 `Index` 视图中包含的相同的 HTML。

*清单 19-8\. 定义一个新的辅助方法*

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

        public static MvcHtmlString DisplayMessage(this HtmlHelper html, string msg) {
            string result = String.Format("This is the message: <p>{0}</p>", msg);
            return new MvcHtmlString(result);
        }
    }
}
```

我们使用 `String.Format` 方法生成 HTML 标记，并将结果作为参数传递给 `MvcHtmlString` 构造函数。在清单 19-9 中，你可以看到我们如何修改 `/View/Home/Index.cshtml` 视图以使用新的辅助方法（我们还做了一些修改以突出显示来自辅助方法的内容）。

*清单 19-9\. 在 Index 视图中使用 DisplayMessage 辅助方法*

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

启动应用程序后，你可以看到辅助方法的效果，如图 19-3 所示。

![图片](img/9781430242369_Fig19-03.jpg)

*图 19-3\. 比较数据值的编码方式*

我们的辅助方法被信任可以生成安全的内容，这很不幸，因为它导致浏览器显示一个 `input` 元素，而这种行为可能被利用来破坏应用程序。



#### 编码辅助方法内容

解决这个问题有几种不同的方式，选择哪种方式取决于你的辅助方法所生成内容的性质。

最简单的解决方案是将辅助方法的返回类型改为 `string`，如清单 19-10 所示。这会告知视图引擎你的内容是不安全的，在将其添加到视图之前应当进行编码。

*清单 19-10. 确保 Razor 对辅助方法生成的内容进行编码*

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

这种技术会导致 Razor 对辅助方法返回的所有内容进行编码，当你在示例辅助方法中生成 HTML 元素时，这会成为一个问题，但在其他情况下却非常方便。你可以在图 19-4 中看到效果。

![图片](img/9781430242369_Fig19-04.jpg)

*图 19-4. 确保视图引擎对辅助方法的响应进行编码*

我们已经解决了 `input` 元素的问题，但我们的 `p` 元素也被编码了，这并不是我们需要的。在这些情况下，我们需要更有选择性，只对数据值进行编码。你可以在清单 19-11 中看到我们是如何做到这一点的。

*清单 19-11. 在辅助方法中选择性编码数据值*

```
...
public static MvcHtmlString DisplayMessage(this HtmlHelper html, string msg) {
    string encodedMessage = html.Encode(msg);
    string result = String.Format("This is the message: <p>{0}</p>", encodedMessage);
    return new MvcHtmlString(result);
}
...
```

`HtmlHelper` 类定义了一个名为 `Encode` 的实例方法，它解决了我们的问题，并对字符串值进行编码，使其可以安全地包含在视图中。这种技术的问题在于你必须记得使用它——我们在方法开头显式地编码所有数据值作为提醒，并建议你采用类似的方法。

你可以在图 19-5 中看到这一更改的结果，你会看到外部辅助方法生成的内容与直接在视图中使用模型值生成的内容相匹配。

![图片](img/9781430242369_Fig19-05.jpg)

*图 19-5. 在外部辅助方法中选择性编码内容的效果*

### 使用内置表单辅助方法

MVC 框架包含一系列内置的辅助方法，可帮助你管理 HTML `form` 元素的创建。在以下小节中，我们将把这些辅助方法置于上下文中，并向你展示如何使用它们。

#### 创建表单元素

Web 应用程序中最常见的交互形式之一是 HTML 表单，这也是许多不同辅助方法的主题。为了演示与表单相关的辅助方法，我们对示例项目进行了一些补充。我们首先在 `Models` 文件夹中创建了一个名为 `Person.cs` 的新类文件。你可以在清单 19-12 中看到此文件的内容——当我们演示表单相关辅助方法时，`Person` 类型将作为我们的视图模型类，而 `Address` 和 `Role` 类型将帮助我们展示一些更高级的功能。

*清单 19-12. Person 模型类*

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

我们还向 Home 控制器添加了新的操作方法以使用模型对象，如清单 19-13 所示。

*清单 19-13. 向 Home 控制器添加操作方法*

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

这是处理 HTML 表单的标准双方法方法，我们依赖模型绑定，以便 MVC 框架从表单数据创建一个 `Person` 对象，并将其传递给带有 `HttpPost` 属性的操作方法。（我们在第 16 章中解释了 `HttpPost` 属性，模型绑定是第 22 章的主题。）

我们没有以任何方式处理表单数据，因为我们专注于如何在视图中生成元素。我们的 `HttpPost` 操作方法仅调用 `View` 方法，并将接收到的 `Person` 对象作为参数传递，这具有向用户重新显示表单数据的效果。

我们将从一个标准的手动 HTML 表单开始，并向你展示如何使用辅助方法替换其不同部分。你可以在清单 19-14 中看到表单的初始版本，该清单显示了我们在 `/Views/Home` 文件夹中创建的 `CreatePerson.cshtml` 视图文件。

*清单 19-14. HTML 表单的初始版本*

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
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



此视图包含一个非常标准的手动创建的表单，其中我们使用模型对象设置了 `input` 元素的 `value` 属性。

![Image](img/square.jpg) **提示** 请注意，我们为所有 `input` 元素设置了 `name` 属性，使其与 `input` 元素所显示的模型属性相对应。MVC 框架默认模型绑定器在处理 POST 请求时，会使用 `name` 属性来确定哪些 `input` 元素包含模型类型属性的值；如果省略 `name` 属性，表单将无法正常工作。我们在第 22 章中全面介绍了模型绑定，包括如何更改此行为。

为了尽可能简化此示例，我们编辑了 `/Views/Shared/_Layout.cshtml` 文件的内容，如清单 19-15 所示。我们移除了对 Razor `@Scripts` 和 `@Styles` 标签的调用，这些标签将在第 24 章中介绍。

*清单 19-15. 简化布局文件*

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <link href="~/Content/Site.css" rel="stylesheet"/>
    <style type="text/css">
        label { display: inline-block; width: 100px;}
        .dataElem { margin: 5px;}
    </style>
</head>
<body>
    @RenderBody()
</body>
</html>
```

启动应用程序并导航到 `/Home/CreatePerson` URL，即可看到基本的表单功能。你可以在图 19-6 中看到包含一些示例数据的 HTML 表单。由于应用程序未以任何方式使用表单数据，点击 `Submit` 按钮只会重新显示表单中的任何数据。

![Image](img/9781430242369_Fig19-06.jpg)

*图 19-6. 在示例应用程序中使用简单的 HTML 表单*

在清单 19-16 中，你可以看到示例 MVC 应用程序发送到浏览器的 HTML——我们将使用它来展示辅助方法引起的更改。

*清单 19-16. 发送到浏览器的示例表单 HTML*

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>CreatePerson</title>
    <link href="/Content/Site.css" rel="stylesheet"/>
    <style type="text/css">
        label { display: inline-block; width: 100px;}
        .dataElem { margin: 5px;}
    </style>
</head>
<body>

<h2>CreatePerson</h2>

<form action="/Home/CreatePerson" method="post">
    <div class="dataElem">
        <label>PersonId</label>
        <input name="personId" value="0"/>
    </div>
    <div class="dataElem">
        <label>First Name</label>
        <input name="FirstName"/>
    </div>
    <div class="dataElem">
        <label>Last Name</label>
        <input name="lastName"/>
    </div>
    <input type="submit" value="Submit" />
</form>
</body>
</html>
```

![Image](img/square.jpg) **注意** 使用辅助方法生成 `form` 和 `input` 等 HTML 元素并非强制要求。如果你愿意，可以使用静态 HTML 标签编写它们，并使用视图数据或视图模型对象填充值，就像我们在本节中所做的那样。在后续章节中，我们通过辅助方法生成的 HTML 非常简洁，没有特殊的属性值或需要你使用它们的技巧——但它们可以轻松确保 HTML 与应用程序同步，例如，路由配置的更改将自动反映在你的表单中。这些辅助方法是为了方便而提供的，而不是因为它们创建了必要或特殊的 HTML，如果它们不适合你的开发风格，你不必使用它们。

#### 创建表单元素

两个最有用（也是最常用）的辅助方法是 `Html.BeginForm` 和 `Html.EndForm`。这些辅助方法创建 HTML `form` 标签，并基于应用程序的路由机制为表单生成一个有效的 `action` 属性。

`BeginForm` 方法有 13 种不同的重载版本，允许你越来越具体地指定如何生成最终的 `form` 元素。对于我们的示例应用程序，我们只需要最基本的版本，它不接受任何参数，并创建一个 `form` 元素，其 `action` 属性确保表单将回发到导致当前视图生成的同一操作方法。你可以在清单 19-17 中看到我们如何应用此 `BeginForm` 重载和 `EndForm` 辅助方法——`EndForm` 辅助方法只有一个定义，它只是通过向视图添加 `</form>` 来关闭表单元素。

*清单 19-17. 使用 BeginForm 和 EndForm 辅助方法*

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
}
<h2>CreatePerson</h2>

@Html.BeginForm()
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

请注意，我们必须将对 `EndForm` 辅助方法的调用视为 C# 语句——这是因为 `EndForm` 方法将其标签直接写入输出，并且不会像 `BeginForm` 那样返回可插入视图的结果。

这是一个糟糕的设计选择，但这并不重要，因为 `EndForm` 方法很少使用。一种更常见的方法是使用清单 19-18 中所示的方法，该方法将对 `BeginForm` 辅助方法的调用包装在 `using` 表达式中。在 `using` 块结束时，.NET 运行时调用 `BeginForm` 方法返回的对象的 `Dispose` 方法，该方法会为你调用 `EndForm` 方法。（你可以通过下载 MVC 框架的源代码并查看 `System.Web.Mvc.Html.FormExtensions` 类来了解其工作原理。）

*清单 19-18. 创建自闭合表单*

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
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

这种方法称为自闭合表单，是我们自己在项目中使用的——我们喜欢代码块包含表单的方式，并且清楚地显示哪些元素将出现在开始和结束 `form` 标签之间。

`BeginForm` 方法的其他 12 种变体允许你更改所创建的 `form` 元素的不同方面。这些重载中有很多重复，因为它们允许你逐步更具体地提供详细信息。在表 19-4 中，我们列出了最重要的重载，这些是你在 MVC 应用程序中经常使用的。`BeginForm` 方法的其他重载是为了与 C# 支持创建动态对象之前发布的 MVC 框架版本兼容而提供的。

![Image](img/tab_19_4.jpg)



我们已经展示了`BeginForm`方法的最简单版本，这对于我们的示例应用来说已经足够，但在清单 19-19 中，你可以看到最复杂的版本，其中我们指定了关于`form`元素应如何构建的额外信息。

*清单 19-19. 使用`BeginForm`方法最复杂的重载*

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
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

在这个示例中，我们显式指定了一些本应由 MVC 框架自动推断的细节，例如操作名称和控制器。我们还指定了表单应使用 HTTP POST 方法提交，而该方法本来也会被默认使用。

更有趣的参数是那些用于设置路由变量值和设置`form`元素属性的参数。我们使用路由值参数为默认路由中的`id`段变量指定了一个值（该路由由 Visual Studio 在项目创建时添加到`/App_Start/RouteConfig.cs`文件中），并定义了`class`属性和一个`data`属性（data 属性是自定义属性，你可以将其添加到元素中以方便处理 HTML 内容）。以下是调用`BeginForm`方法生成的 HTML `form`标签：

```
...
<form action="/Home/CreatePerson/MyIdValue" class="personClass" data-formType="person"
    method="post">
...
```

你可以看到，`id`属性的值已被附加到目标 URL 中，并且我们的`class`和`data`属性也已应用到该元素上。请注意，我们在调用`BeginForm`时指定了一个名为`data_formType`的属性，但最终输出中却出现了`data-formType`属性——你无法在动态对象中指定包含连字符的属性名称，因此我们使用下划线，它会自动映射到输出中的连字符，从而巧妙地解决了 C#和 HTML 语法之间的不匹配问题。（当然，我们还必须在属性名`class`前加上`@`前缀，以便能够将 C#保留关键字用作`class`属性的属性名。）

#### 指定表单使用的路由

当你使用`BeginForm`方法时，MVC 框架会在路由配置中找到第一个可用于生成目标操作和控制器 URL 的路由——本质上，路由选择由框架自动完成。如果你想确保使用特定的路由，则可以使用`BeginRouteForm`辅助方法。为了演示这一特性，我们在`/App_Start/RouteConfig.cs`文件中添加了一条新路由，如清单 19-20 所示。

*清单 19-20. 在示例应用的`RouteConfig.cs`文件中添加新路由*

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

如果我们在这种路由配置下调用`BeginForm`方法，最终生成的`form`元素的`action`属性将包含一个基于默认路由创建的 URL。在清单 19-21 中，你可以看到我们如何通过`BeginRouteForm`方法指定应使用新路由。

*清单 19-21. 指定创建表单 URL 时应使用的路由*

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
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

这将生成以下`form`标签，其`action`属性对应于新路由的结构：

```
...
<form action="/app/forms/Home/CreatePerson" class="personClass"
    data-formType="person" method="post">
...
```

![Image](img/square.jpg) **提示** `BeginRouteForm`方法有一系列不同的重载，允许你为`form`元素指定不同程度的细节，这与`BeginForm`方法类似。这些重载遵循与`BeginForm`对应重载相同的结构——详情请参阅 API 文档。



### 使用输入辅助方法

除非你同时创建一些 `input` 元素，否则 HTML 表单毫无用处。表 19-5 展示了可用于创建 `input` 元素的基本辅助方法，并给出了它们生成的 HTML 示例。对于所有这些辅助方法，第一个参数用于设置输入元素的 `id` 和 `name` 属性值，第二个参数用于设置 `value` 属性值。

![图片](img/tab_19_5.jpg)
![图片](img/tab_19_5a.jpg)

每个辅助方法都有多个重载。表格中展示的是最简单的版本，但你可以像上一节中对 `form` 元素所做的那样，提供一个额外的 `object` 参数来指定 HTML 属性。

![图片](img/square.jpg) **注意** 请注意，复选框辅助方法（`Html.CheckBox`）会渲染*两个* `input` 元素。它会渲染一个复选框，然后渲染一个同名的隐藏 `input` 元素。这是因为当复选框未被选中时，浏览器不会提交其值。拥有隐藏控件可以确保当这种情况发生时，MVC 框架能够从隐藏字段中获取一个值。

你可以在清单 19-22 中看到我们如何使用这些基本的 `input` 辅助方法。

*清单 19-22\. 使用基本输入元素辅助方法*

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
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

你可以在清单 19-23 中看到此视图生成的 HTML `input` 元素。输出结果与我们原始的 `form` 元素非常相似，但你可以看到 MVC 框架的一些痕迹，以一些 `data` 属性的形式出现，这些属性是为了支持表单验证而添加的（我们在第 2 章中介绍过，并在第 23 章中再次讨论）。

*清单 19-23\. 由基本输入辅助方法创建的输入元素*

```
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
```

![图片](img/square.jpg) **提示** 我们可以通过在 `Web.config` 文件中将 `UnobtrusiveJavaScriptEnabled` 的值设置为 `false`，来禁用整个应用程序中支持表单验证的 `data` 属性的生成。我们可以在单个视图中通过在 Razor 代码块内调用 `Html.EnableClientValidation(false)` 来禁用此功能——你可以在第 23 章中看到一个示例，我们在那里禁用了 `data` 属性，以便专注于一些更高级辅助方法生成的 HTML 元素。

#### 从模型属性生成输入元素

我们在上一节中使用的辅助方法没问题，但我们仍然必须确保作为第一个参数传递的值与作为第二个参数传递的模型值相对应——如果它们不一致，那么 MVC 框架将无法从表单数据重建我们的模型对象，因为 `input` 元素的 `name` 属性和表单值将不匹配。

对于我们在表 19-5 中列出的每个方法，都有一个替代重载，它接受一个`单一`字符串参数，我们在清单 19-24 中使用了这个重载。

*清单 19-24\. 从模型属性名称生成输入元素*

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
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

`string` 参数用于搜索视图数据、`ViewBag` 和视图模型，以找到可用于作为输入元素基础的数据项。例如，如果你调用 `@Html.TextBox("DataValue")`，MVC 框架会尝试找到与键 `DataValue` 对应的某个数据项。会检查以下位置：

- `ViewBag.DataValue`
- `@Model.DataValue`

找到的第一个值将用于设置生成的 HTML 的 `value` 属性。（最后一次检查，即 `@Model.DataValue`，仅当视图的视图模型包含名为 `DataValue` 的属性或字段时才有效。）

如果我们指定一个像 `DataValue.First.Name` 这样的字符串，搜索会变得更加复杂。MVC 框架会尝试点分隔元素的不同排列组合，例如以下内容：

- `ViewBag.DataValue.First.Name`
- `ViewBag.DataValue["First"].Name`
- `ViewBag.DataValue["First.Name"]`
- `ViewBag.DataValue["First"]["Name"]`

会检查许多排列组合。同样，找到的第一个值将被使用，并终止搜索。这种技术有明显的性能考虑，但请记住，视图包中通常只有少数几个项目，因此搜索它们不会花费太多时间。



#### 使用强类型输入辅助方法

对于我们在表 19-5 中描述的每个基本输入辅助方法，都有对应的强类型辅助方法。你可以在表 19-6 中看到这些辅助方法及其生成的 HTML 示例。这些辅助方法只能用于强类型视图。（其中一些辅助方法会生成有助于客户端表单验证的属性——为简洁起见，我们在表 19-6 中省略了这些属性。）

![Image](img/tab_19_6.jpg)

强类型输入辅助方法基于 lambda 表达式工作。传递给表达式的值是视图模型对象，你可以选择用于设置 `value` 属性的字段或属性。你可以在示例应用程序的 `CreatePerson.cshtml` 视图中看到我们如何使用这类辅助方法，如清单 19-25 所示。

*清单 19-25. 使用强类型输入辅助方法*

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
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

这些辅助方法生成的 HTML 并无不同，但我们在项目中会使用强类型辅助方法，因为它们能降低因属性名拼写错误而导致出错的可能性。

### 创建 Select 元素

表 19-7 展示了可用于创建 `select` 元素的辅助方法。这些方法可用于从下拉列表中选择单个项目，或呈现一个允许多选的 `select` 元素。与其他表单元素一样，这些辅助方法也有弱类型和强类型两种版本。

![Image](img/tab_19_7.jpg)
![Image](img/tab_19_7a.jpg)

`select` 辅助方法接受 `SelectList` 或 `MultiSelectList` 参数。这两个类的区别在于，`MultiSelectList` 的构造函数选项允许你指定在页面初始渲染时应选中多个项目。

这两个类都基于对象的 `IEnumerable` 序列进行操作。在表 19-7 中，我们创建了包含要显示列表项的内联数组，但 `SelectList` 和 `MultiSelectList` 的一个优点是，它们会从对象（包括模型对象）中提取列表项的值。你可以在清单 19-26 中看到我们如何为 `Person` 模型的 `Role` 属性创建 `select` 元素。

*清单 19-26. 为 Person.Role 属性创建 Select 元素*

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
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

我们将 `Role` 属性定义为同一类文件中 `Role` 枚举的一个值。由于 `SelectList` 和 `MultiSelectList` 对象基于 `IEnumerable` 对象操作，我们必须使用 `Enum.GetNames` 方法才能将 `Role` 枚举作为 `select` 元素的源。你可以在清单 19-27 中看到视图最新版本生成的 HTML，其中包含 select 元素。

*清单 19-27. CreatePerson 视图生成的 HTML*

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>CreatePerson</title>
    <link href="/Content/Site.css" rel="stylesheet"/>
    <style type="text/css">
        label { display: inline-block; width: 100px;}
        .dataElem { margin: 5px;}
    </style>
</head>
<body>

<h2>CreatePerson</h2>

<form action="/app/forms/Home/CreatePerson" class="personClass" data-formType="person"
method="post">    <div class="dataElem">
        <label>PersonId</label>
        <input data-val="true" data-val-number="The field PersonId must be a number." data-val-
required="The PersonId field is required." id="PersonId" name="PersonId" type="text" value="0"
/>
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

### 小结

在本章中，我们介绍了辅助方法的概念，你可以在视图中使用它们以可重用的方式生成内容块。我们首先展示了如何创建自定义的内联和外部辅助方法，然后介绍了可用于创建 HTML `form`、`input` 和 `select` 元素的辅助方法。在下一章中，我们将继续这个主题，向你展示如何使用*模板辅助方法*。

## 第 20 章

![Image](img/3squ.jpg)

## 模板化辅助方法

我们在上一章中介绍的 HTML 辅助方法（例如 `Html.CheckBoxFor` 和 `Html.TextBoxFor`）会生成特定类型的元素，这意味着我们必须预先决定应使用哪种元素来表示模型属性，并且如果属性类型发生变化，还需要手动更新视图。

在本章中，我们将演示*模板化辅助方法*，使用这些方法，我们只需指定要显示的属性，然后让 MVC 框架自行确定需要哪些 HTML 元素。这是一种向用户显示数据的更灵活的方法，尽管在初始设置时需要一些细心和关注。



### 回顾示例项目

本章我们将继续使用第 19 章中创建的`HelperMethod`项目。在该项目中，我们创建了一个`Person`模型类以及几个辅助类型。为方便回顾，我们在代码清单 20-1 中列出了这些类型。

*代码清单 20-1\. Person、Address 和 Role 类型*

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

示例项目包含一个非常简单的`Home`控制器，用于显示表单和接收表单提交——你可以在代码清单 20-2 中看到`HomeController`类的定义。

*代码清单 20-2\. HomeController 类*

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

本章将使用两个`CreatePerson`操作方法，它们都会渲染`/Views/Home/CreatePerson.cshtml`视图文件。在代码清单 20-3 中，你可以看到第 19 章末尾的`CreatePerson`视图。

*代码清单 20-3\. CreatePerson 视图*

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
    Html.EnableClientValidation(false);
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

自第 19 章以来，我们做了一处修改，已用粗体标出。默认情况下，辅助方法会为其生成的 HTML 元素添加`data`属性，以支持我们在第 9 章创建`SportsStore`应用程序时展示的那种表单验证。本章中我们不需要这些属性，因此使用`Html.EnableClientValidation`方法为`CreatePerson`视图禁用了它们。客户端验证功能在应用程序的其他部分仍然启用，我们将在第 23 章中详细解释验证的工作原理（包括`data`属性的用途）。

### 使用模板化辅助方法

我们将要介绍的第一个模板化辅助方法是`Html.Editor`和`Html.EditorFor`。`Editor`方法接受一个字符串参数，用于指定需要编辑器元素的属性——该辅助方法会按照第 18 章中描述的搜索过程，在视图包和模型对象中定位相应的属性。

`EditorFor`方法是强类型版本，允许你使用 lambda 表达式指定需要编辑器元素的模型属性。

在代码清单 20-4 中，你可以看到我们如何将`Editor`和`EditorFor`辅助方法添加到`CreatePerson`视图中。正如我们在第 19 章中提到的，我们更倾向于使用强类型辅助方法，因为它们能减少因属性名拼写错误而导致的错误，但本清单中我们同时使用了两种类型，只是为了演示你可以根据需要进行混合搭配。

*代码清单 20-4\. 使用 Editor 和 EditorFor 辅助方法*

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
    Html.EnableClientValidation(false);
}
<h2>CreatePerson</h2>

@using(Html.BeginRouteForm("FormRoute", new {}, FormMethod.Post,
    new { @class = "personClass", data_formType="person"})) {

    <div class="dataElem">
        <label>PersonId</label>
        @Html.Editor("PersonId")
    </div>
    <div class="dataElem">
        <label>First Name</label>
        @Html.Editor("FirstName")
    </div>
    <div class="dataElem">
        <label>Last Name</label>
        @Html.EditorFor(m => m.LastName)
    </div>
    <div class="dataElem">
        <label>Role</label>
        @Html.EditorFor(m => m.Role)
    </div>
    <div class="dataElem">
        <label>Birth Date</label>
        @Html.EditorFor(m => m.BirthDate)
    </div>
    <input type="submit" value="Submit" />
}
```

`Editor`和`EditorFor`方法创建的 HTML 元素是相同的——唯一的区别在于指定编辑器元素所针对属性的方式。你可以通过启动示例应用程序并导航到`/Home/CreatePerson` URL 来查看我们所做更改的效果，如图图 20-1 所示。

![Image](img/9781430242369_Fig20-01.jpg)

*图 20-1\. 在表单中使用 Editor 和 EditorFor 辅助方法*

除了添加了`BirthDate`属性之外，这看起来与我们在第 19 章中创建的表单类型并无不同。然而，有一个相当大的变化，如果你使用不同的浏览器就能看到。在图 20-2 中，你可以看到在 Opera 浏览器中显示的相同 URL（你可以从[`www.opera.com`](http://www.opera.com)获取）。

![Image](img/9781430242369_Fig20-02.jpg)

*图 20-2\. 显示使用 Editor 和 EditorFor 辅助方法创建的表单*

请注意，`PersonId`和`BirthDate`属性的元素看起来有所不同。`PersonId`元素带有微调箭头（允许你增加和减少数值），而`BirthDate`元素则显示了一个日期选择器。

HTML5 规范定义了不同类型的`input`元素，可用于编辑常见数据类型，例如数字和日期。`Helper`和`HelperFor`方法使用我们要编辑的属性的类型来选择这些新类型之一——你可以在代码清单 20-5 中看到这一点，其中我们展示了为图 20-1 和图 20-2 中的表单生成的 HTML。

*代码清单 20-5\. Editor 和 EditorFor 辅助方法创建的 HTML 输入元素*



```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>CreatePerson</title>
    <link href="/Content/Site.css" rel="stylesheet"/>
    <style type="text/css">
        label { display: inline-block; width: 100px;}
        .dataElem { margin: 5px;}
    </style>
</head>
<body>

<h2>CreatePerson</h2>

<form action="/app/forms/Home/CreatePerson" class="personClass"
    data-formType="person" method="post">    <div class="dataElem">
        <label>PersonId</label>
        <input class="text-box single-line" id="PersonId" name="PersonId"
type="number" value="0" />
    </div>
    <div class="dataElem">
        <label>First Name</label>
        <input class="text-box single-line" id="FirstName" name="FirstName"
type="text" value="" />
    </div>
    <div class="dataElem">
        <label>Last Name</label>
        <input class="text-box single-line" id="LastName" name="LastName"
type="text" value="" />
    </div>
    <div class="dataElem">
        <label>Role</label>
        <input class="text-box single-line" id="Role" name="Role"
type="text" value="Admin" />
    </div>
    <div class="dataElem">
        <label>Birth Date</label>
        <input class="text-box single-line" id="BirthDate" name="BirthDate"
type="datetime" value="01/01/0001 00:00:00" />
    </div>
    <input type="submit" value="Submit" />
</form>
</body>
</html>
```

`type` 属性指定了应显示哪种 `input` 元素。辅助方法已为 `PersonId` 和 `BirthDate` 属性指定了 `number` 和 `datetime` 类型，并为其他属性指定了默认的 `text` 类型。我们之所以只在 Opera 中看到这些类型，是因为 HTML5 功能仍然相当新，并非所有浏览器都支持它们（包括我们在本书中一直用于截图的 Internet Explorer 10）。

你可以看到，通过使用模板化辅助方法，我们能够根据内容定制表单元素——尽管这种方式并非特别实用，部分原因是并非所有浏览器都能显示 HTML5 `input` 元素类型，另一部分原因是某些属性（如 `Role`）的显示方式并不理想。我们将向你展示如何向 MVC 框架提供额外信息，以改进辅助方法生成的 HTML——但在深入细节之前，我们先介绍其他可用的模板化辅助方法。你可以在表 20-1 中看到完整的辅助方法集合，我们将在后续章节中逐一演示它们。

![Image](img/tab_20_1.jpg)
![Image](img/tab_20_1a.jpg)

#### 生成标签和显示元素

为了演示其他辅助方法，我们将在示例应用程序中添加一个新视图，用于显示 HTML 表单提交数据的只读视图。首先，我们更新了 Home 控制器中 `CreatePerson` 操作的 `HttpPost` 版本，如清单 20-6 所示。

*清单 20-6\. 在 Home 控制器中指定不同的视图*

```csharp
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
            return View(new Person { IsApproved = true });
        }

        [HttpPost]
        public ActionResult CreatePerson(Person person) {
return View("DisplayPerson", person);
        }
    }
}
```

我们在 `/Views/Home` 文件夹中创建了 `DisplayPerson.cshtml` 视图文件，你可以在清单 20-7 中看到该文件的内容。

*清单 20-7\. DisplayPerson.cshtml 文件的内容*

```html
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "DisplayPerson";
}
<h2>DisplayPerson</h2>
<div class="dataElem">
@Html.Label("PersonId")
@Html.Display("PersonId")
</div>
<div class="dataElem">
@Html.Label("FirstName")
@Html.Display("FirstName")
</div>
<div class="dataElem">
@Html.LabelFor(m => m.LastName)
@Html.DisplayFor(m => m.LastName)
</div>
<div class="dataElem">
@Html.LabelFor(m => m.Role)
@Html.DisplayFor(m => m.Role)
</div>
<div class="dataElem">
@Html.LabelFor(m => m.BirthDate)
@Html.DisplayFor(m => m.BirthDate)
</div>
```

你可以通过启动应用程序、导航到 `/Home/CreatePerson` URL、填写表单并单击 `Submit` 按钮来查看此新视图生成的输出。结果如图 20-3 所示，可以看到我们稍微退步了，因为 `Label` 和 `LabelFor` 辅助方法仅将属性名称用作标签内容。

![Image](img/9781430242369_Fig20-03.jpg)

*图 20-3\. 使用辅助方法生成 Person 对象的只读视图*

你可以在清单 20-8 中看到这些辅助方法生成的输出。请注意，`Display` 和 `DisplayFor` 方法默认不会生成 HTML 元素——它们仅输出所操作属性的值。

*清单 20-8\. 从 DisplayPerson 视图生成的 HTML*

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>DisplayPerson</title>
    <link href="/Content/Site.css" rel="stylesheet"/>
    <style type="text/css">
        label { display: inline-block; width: 100px;}
        .dataElem { margin: 5px;}
    </style>
</head>
<body>

<h2>DisplayPerson</h2>
<div class="dataElem">
    <label for="PersonId">PersonId</label>
100
</div>
<div class="dataElem">
<label for="FirstName">FirstName</label>
Adam
</div>
<div class="dataElem">
<label for="LastName">LastName</label>
Freeman
</div>
<div class="dataElem">
<label for="Role">Role</label>
Admin
</div>
<div class="dataElem">
<label for="BirthDate">BirthDate</label>
01/01/0001 00:00:00
</div>

</body>
</html>
```

尽管这些辅助方法目前看起来可能不是特别有用，但我们很快将向你展示如何改变它们的行为，以生成更符合你希望向用户展示的输出内容。



### 使用整个模型的模板化辅助方法

我们一直在使用为单个属性生成输出的模板化辅助方法，但 MVC 框架也定义了操作整个对象的辅助方法——这一过程被称为*脚手架*。可用的脚手架辅助方法如表 20-2 所示。

![图片](img/tab_20_2.jpg)

在代码清单 20-9 中，你可以看到我们如何使用 `LabelForModel` 和 `EditorForModel` 辅助方法来简化 `CreatePerson.cshtml` 视图。

*代码清单 20-9\. 在 CreatePerson 视图中使用脚手架辅助方法*

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
    Html.EnableClientValidation(false);
}

<h2>CreatePerson: @Html.LabelForModel()</h2>

@using(Html.BeginRouteForm("FormRoute", new {}, FormMethod.Post,
    new { @class = "personClass", data_formType="person"})) {

@Html.EditorForModel()

    <input type="submit" value="Submit" />
}
```

你可以在图 20-4 中看到脚手架辅助方法的效果。同样，你可以看到这些辅助方法试图做什么，但结果并不完全正确。`LabelForModel` 辅助方法没有生成有用的标签，虽然 `Person` 模型对象中显示的属性比我们在之前示例中手动定义的要多，但并非所有属性都可见（例如 `Address` 属性），而且可见的属性也不总是有用（例如 `Role` 属性，用 `select` 元素表示会比 `input` 元素更有用）。

![图片](img/9781430242369_Fig20-04.jpg)

*图 20-4\. 使用脚手架辅助方法为 Person 模型对象创建编辑器*

部分问题在于脚手架辅助方法生成的 HTML 与我们之前在第 19 章 添加到 `/Views/Shared/_Layout.cshtml` 文件中的 CSS 样式不匹配。以下是编辑 `FirstName` 属性时生成的 HTML 示例：

```
...
<div class="editor-label">
    <label for="FirstName">FirstName</label>
</div>
<div class="editor-field">
<input class="text-box single-line" id="FirstName" name="FirstName"
        type="text" value="" />
</div>
...
```

我们可以通过对样式进行简单调整来整理视图的外观，使其与脚手架辅助方法添加到 `div` 和 `input` 元素上的 CSS `class` 值相对应。在代码清单 20-10 中，你可以看到我们对 `_Layout.cshtml` 文件所做的更改。

*代码清单 20-10\. 修改 _Layout.cshtml 文件中定义的 CSS 样式*

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <link href="~/Content/Site.css" rel="stylesheet"/>
    <style type="text/css">
        label { display: inline-block; width: 100px;}
        .dataElem { margin: 5px;}
        h2 > label {width: inherit;}
        .editor-label, .editor-field {float: left;}
        .editor-label, .editor-label label, .editor-field input {height: 20px;}
        .editor-label {clear: left;}
        .editor-field { margin-left: 10px; margin-top: 10px;}
        input[type=submit] { float: left; clear: both; margin-top: 10px;}
        .column { float: left; margin: 10px;}
    </style>
</head>
<body>
    @RenderBody()
</body>
</html>
```

这些新样式产生的效果更符合我们在之前示例中使用的布局，如图 20-5 所示。（我们还添加了一些本章后面会用到的样式——你很快就会看到它们被应用在哪里。）

![图片](img/9781430242369_Fig20-05.jpg)

*图 20-5\. 使用脚手架辅助方法定义的类对元素进行样式设置的效果*

### 使用模型元数据

正如你所见，模板化辅助方法对我们的应用程序及其模型数据类型没有特殊了解，因此最终生成的 HTML 并不符合我们的要求。我们希望获得更简单视图带来的好处，但在认真使用这些辅助方法之前，需要提高它们生成输出的质量。

在这些情况下，我们不能责怪模板化辅助方法；生成的 HTML 是基于对我们需求的最佳猜测。幸运的是，我们可以使用模型元数据来指导辅助方法如何处理我们的模型类型。元数据通过 C# 特性来表达，其中特性和参数值为视图辅助方法提供了一系列指令。元数据应用于模型类，辅助方法在生成 HTML 元素时会参考这些元数据。在以下小节中，我们将向你展示如何使用元数据为标签、显示和编辑器的辅助方法提供指导。



#### 使用元数据控制编辑与可见性

在我们的 `Person` 类中，`PersonId` 属性是我们不希望用户看到或编辑的属性。大多数模型类至少有一个这样的属性，通常与底层存储机制相关——例如，由关系数据库管理的主键，我们在创建 `SportsStore` 应用程序时已经演示过这一点。

我们可以使用 `HiddenInput` 特性，该特性会促使帮助器渲染一个隐藏的输入字段。你可以在清单 20-11 中看到我们如何将 `HiddenAttribute` 应用于 `Person` 类。

*清单 20-11. 使用 HiddenInput 特性*

```
using System;
using System.Web.Mvc;

namespace HelperMethods.Models {

    public class Person {
        [HiddenInput]
        public int PersonId { get; set; }
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public DateTime BirthDate { get; set; }
        public Address HomeAddress { get; set; }
        public bool IsApproved { get; set; }
        public Role Role { get; set; }
    }
    // ...为简洁起见，清单 20 中省略了其他类型...
}
```

应用此特性后，`Html.EditorFor` 和 `Html.EditorForModel` 帮助器将渲染被修饰属性（即应用了特性的属性）的只读视图，如图 20-6 所示，该图展示了启动应用程序并导航到 `/Home/CreatePerson` URL 后的效果。

![图片](img/9781430242369_Fig20-06.jpg)

*图 20-6. 在编辑器中创建属性的只读表示形式*

`PersonId` 属性的值会显示出来，但用户无法编辑。为该属性生成的 HTML 如下所示：

```
...
<div class="editor-field">
    0
    <input id="PersonId" name="PersonId" type="hidden" value="0" />
</div>
...
```

属性的值（此处为 `0`）会以文本形式渲染，但帮助器还会为该属性包含一个隐藏的 `input` 元素。这对 HTML 表单很有帮助，因为它能确保在提交表单时提交该属性的值——我们将在第 22 章讨论模型绑定时以及第 23 章讨论模型验证时再次提到这一点。如果我们想完全隐藏一个属性，可以将 `DisplayName` 特性中的 `DisplayValue` 属性值设置为 `false`，如清单 20-12 所示。

*清单 20-12. 使用 HiddenInput 特性隐藏属性*

```
...
public class Person {
    [HiddenInput(DisplayValue=false)]
    public int PersonId { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public DateTime BirthDate { get; set; }
    public Address HomeAddress { get; set; }
    public bool IsApproved { get; set; }
    public Role Role { get; set; }
}
...
```

当我们在 `Person` 对象上使用 `Html.EditorForModel` 帮助器时，会创建一个隐藏的 `input`，以便 `PersonId` 属性的值能包含在任何表单提交中，但标签和文本值将被省略。这会产生向用户隐藏 `PersonId` 属性的效果，如图 20-7 所示。

![图片](img/9781430242369_Fig20-07.jpg)

*图 20-7. 向用户隐藏模型对象属性*

如果我们选择为单个属性渲染 HTML，仍然可以通过使用 `Html.EditorFor` 帮助器为 `PersonId` 属性创建隐藏输入，如下所示：

```
...
@Html.EditorFor(m => m.PersonId)
...
```

`HiddenInput` 特性会被检测到，如果 `DisplayValue` 为 `true`，则会生成以下 HTML：

```
...
<input id="PersonId" name="PersonId" type="hidden" value="1" />
...
```

**从基架中排除属性**

如果我们想从生成的 HTML 中排除某个属性，可以使用 `ScaffoldColumn` 特性。`HiddenInput` 特性会在隐藏的 input 元素中包含属性的值，而 `ScaffoldColumn` 特性则允许我们将属性标记为完全禁止参与基架过程。以下是该特性的使用示例：

```
...
[ScaffoldColumn(false)]
public int PersonId { get; set; }
...
```

当基架帮助器看到 `ScaffoldColumn` 特性时，它们会完全跳过该属性；不会创建隐藏的 `input` 元素，该属性的任何细节都不会包含在生成的 HTML 中。生成的 HTML 外观与使用 `HiddenInput` 特性时相同，但在表单提交期间不会返回该属性的值——这会影响模型绑定，我们将在本章后面讨论。`ScaffoldColumn` 特性对基于单个属性的帮助器（如 `EditorFor`）没有影响。如果在视图中调用 `@Html.EditorFor(m => m.PersonId)`，即使存在 `ScaffoldColumn` 特性，也会为 `PersonId` 属性生成编辑器。

#### 使用元数据控制标签

默认情况下，`Label`、`LabelFor`、`LabelForModel` 和 `EditorForModel` 帮助器使用属性名称作为它们生成的 `label` 元素的内容。例如，如果我们像这样渲染一个标签：

```
...
@Html.LabelFor(m => m.BirthDate)
...
```

生成的 HTML 元素将如下所示：

```
...
<label for="BirthDate">BirthDate</label>
...
```

当然，我们赋予属性的名称通常不是我们希望向用户显示的内容。为此，我们可以应用 `System.ComponentModel.DataAnnotations` 命名空间中的 `DisplayName` 特性，并将我们想要的值作为 `Name` 属性的值传入。清单 20-13 演示了将此特性应用于 `Person` 类。

*清单 20-13. 使用 DisplayName 特性定义标签*

```
using System;
using System.Web.Mvc;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel;

namespace HelperMethods.Models {

    [DisplayName("New Person")]
    public class Person {
        [HiddenInput(DisplayValue=false)]
        public int PersonId { get; set; }

        [Display(Name="First")]
        public string FirstName { get; set; }

        [Display(Name = "Last")]
        public string LastName { get; set; }

        [Display(Name = "Birth Date")]
        public DateTime BirthDate { get; set; }

        public Address HomeAddress { get; set; }

        [Display(Name="Approved")]
        public bool IsApproved { get; set; }
        public Role Role { get; set; }
    }

    // ...为简洁起见，清单 20 中省略了其他类型...
}
```

当标签帮助器为 `BirthDate` 属性渲染 label 元素时，它们会检测到 `Display` 特性，并使用 `Name` 参数的值作为内部文本，如下所示：

```
<label for="BirthDate">Birth Date</label>
```

帮助器也能识别 `DisplayName` 特性，该特性位于 `System.ComponentModel` 命名空间中。此特性的优点是可以应用于类，这使我们能够使用 `Html.LabelForModel` 帮助器——你可以在清单中看到我们如何将此特性应用于 `Person` 类。（我们也可以将 `DisplayName` 特性应用于属性，但我们通常只将其用于模型类，这仅仅是出于习惯。）你可以在图 20-8 中看到 `Display` 和 `DisplayName` 特性的效果。

![图片](img/9781430242369_Fig20-08.jpg)

*图 20-8. 使用 Display 和 DisplayName 特性控制标签*



#### 使用元数据控制数据值

我们还可以使用元数据来提供关于模型属性应如何显示的指令——例如，可以利用这一点来处理 `BirthDate` 属性在显示时附带时间信息，而我们实际上只需要日期的情况。我们通过 `DataType` 特性来控制数据值的显示方式，你可以在清单 20-14 中看到该特性应用于 `Person` 类的示例。

*清单 20-14. 将 DataType 特性应用于 Person 类*

```
...
[DisplayName("New Person")]
public class Person {
    [HiddenInput(DisplayValue=false)]
    public int PersonId { get; set; }

    [Display(Name="First")]
    public string FirstName { get; set; }

    [Display(Name = "Last")]
    public string LastName { get; set; }

    [Display(Name = "Birth Date")]
    [DataType(DataType.Date)]
    public DateTime BirthDate { get; set; }

    public Address HomeAddress { get; set; }

    [Display(Name="Approved")]
    public bool IsApproved { get; set; }
    public Role Role { get; set; }
}
...
```

`DataType` 特性接受 `DataType` 枚举中的一个值作为参数。在示例中，我们指定了 `DataType.Date` 值，这会导致模板化帮助器将 `BirthDate` 属性的值渲染为不带时间部分的日期，如图 Figure 20-9 所示。

![Image](img/square.jpg) **提示** 当使用对 HTML5 `input` 元素类型支持更好的 Web 浏览器查看应用程序时，这种变化会更加明显。

![Image](img/9781430242369_Fig20-09.jpg)

*图 20-9. 使用 DataType 特性控制 DateTime 值的显示*

表 20-3 描述了 `DataType` 枚举中最有用的值。

![Image](img/tab_20_3.jpg)

这些值的效果取决于它们所关联的属性类型以及我们使用的帮助器。例如，`MultilineText` 值会导致那些为属性创建编辑器的帮助器生成一个 HTML `textarea` 元素，但会被显示帮助器忽略。这很合理——`textarea` 元素允许用户编辑值，但当我们以只读形式显示数据时，编辑功能就没有意义了。同样，`Url` 值仅对显示帮助器有效，这些帮助器会渲染一个 HTML `a` 元素来创建链接。

#### 使用元数据选择显示模板

顾名思义，模板化帮助器使用显示模板来生成 HTML。所使用的模板基于正在处理的属性类型以及所使用的帮助器种类。我们可以使用 `UIHint` 特性来指定我们想要用于渲染属性 HTML 的模板，如清单 20-15 所示。

*清单 20-15. 使用 UIHint 特性*

```
...
[DisplayName("New Person")]
public class Person {
    [HiddenInput(DisplayValue=false)]
    public int PersonId { get; set; }

    [Display(Name="First")]
    [UIHint("MultilineText")]
    public string FirstName { get; set; }

    [Display(Name = "Last")]
    public string LastName { get; set; }

    [Display(Name = "Birth Date")]
    [DataType(DataType.Date)]
    public DateTime BirthDate { get; set; }

    public Address HomeAddress { get; set; }

    [Display(Name="Approved")]
    public bool IsApproved { get; set; }
    public Role Role { get; set; }
}
...
```

在清单中，我们指定了 `MultilineText` 模板，当与某个编辑器帮助器（如 `EditorFor` 或 `EditorForModel`）一起使用时，该模板会为 `FirstName` 属性渲染一个 HTML `textarea` 元素。表 20-4 显示了 MVC 框架包含的内置模板集。

![Image](img/tab_20_4.jpg)
![Image](img/tab_20_4a.jpg)

![Image](img/square.jpg) **警告** 使用 `UIHint` 特性时必须小心。如果我们选择的模板无法对应用该特性的属性类型进行操作，将会收到异常——例如，将 `Boolean` 模板应用于 `string` 属性。

`Object` 模板是一个特例——它是脚手架帮助器用于为视图模型对象生成 HTML 的模板。此模板会检查对象的每个属性，并为该属性类型选择最合适的模板。`Object` 模板会考虑诸如 `UIHint` 和 `DataType` 特性之类的元数据。

#### 将元数据应用于伙伴类

并不总是能够将元数据应用于实体模型类。当模型类是自动生成的（例如有时使用 ORM 工具如 Entity Framework 时，尽管我们在 SportsStore 应用程序中使用 Entity Framework 的方式并非如此）时，通常会出现这种情况。我们对自动生成的类所做的任何更改（例如应用特性）将在下次更新或重新生成类时丢失。

这个问题的解决方案是确保模型类被定义为 `partial`，并创建第二个包含元数据的 `partial` 类。许多自动生成类的工具（包括 Entity Framework）默认会创建 `partial` 类。清单 20-16 展示了修改后的 `Person` 类，使其看起来像是自动生成的——没有元数据，并且该类被定义为 `partial`。

*清单 20-16. 一个分部模型类*

```
using System;
using System.ComponentModel.DataAnnotations;

namespace HelperMethods.Models {

    [MetadataType(typeof(PersonMetaData))]
    public partial class Person {
        public int PersonId { get; set; }
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public DateTime BirthDate { get; set; }
        public Address HomeAddress { get; set; }
        public bool IsApproved { get; set; }
        public Role Role { get; set; }
    }

    // ...为简洁起见，清单中省略了其他类型...
}
```

我们通过 `MetadataType` 特性将伙伴类告知 MVC 框架，该特性以伙伴类的类型作为其参数。伙伴类必须在同一个命名空间中定义，并且也必须是 `partial` 类。为了演示其工作原理，我们在示例项目中添加了一个名为 `Models/Metadata` 的新文件夹。在此文件夹中，我们创建了一个名为 `PersonMetadata.cs` 的新类文件，其内容如清单 20-17 所示。

*清单 20-17. 定义元数据伙伴类*

```
using System;
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;
using System.Web.Mvc;

namespace HelperMethods.Models {

    [DisplayName("New Person")]
    public partial class PersonMetaData {
        [HiddenInput(DisplayValue=false)]
        public int PersonId { get; set; }

        [Display(Name="First")]
        public string FirstName { get; set; }

        [Display(Name = "Last")]
        public string LastName { get; set; }

        [Display(Name = "Birth Date")]
        [DataType(DataType.Date)]
        public DateTime BirthDate { get; set; }

        [Display(Name="Approved")]
        public bool IsApproved { get; set; }
    }
}
```

伙伴类只需要包含我们想要应用元数据的属性——例如，我们不必复制 `Person` 类的所有属性。

![Image](img/square.jpg) **提示** 要特别注意更改 Visual Studio 添加到新类文件的命名空间——伙伴类必须与模型类位于同一个命名空间中，对于我们的示例应用程序，该命名空间是 `HelperMethods.Models`。



#### 处理复杂类型属性

模板化过程依赖于我们在上一节中描述的 `Object` 模板。每个属性都会被检查，并选择一个模板来渲染 HTML，以表示该属性及其数据值。

你可能已经注意到，当我们使用 `EditorForModel` 时，`HomeAddress` 属性并未作为 `Person` 类的一部分被渲染。这是因为 `Object` 模板仅对*简单类型*进行操作——这意味着那些可以使用 `System.ComponentModel.TypeDescriptor` 类的 `GetConverter` 方法从 `string` 值解析出来的类型。支持的类型包括 C# 内置类型，如 `int`、`bool` 和 `double`，以及许多常见的框架类型，包括 `Guid` 和 `DateTime`。

结果是，脚手架辅助方法不是递归的。给定一个要处理的对象，脚手架模板辅助方法将仅为简单属性类型生成 HTML，并忽略任何属于复杂对象的属性。

虽然这可能不太方便，但这是一个合理的策略；MVC 框架不知道我们的模型对象是如何创建的，如果 `Object` 模板是递归的，那么我们很容易触发 ORM 的延迟加载功能，这将导致我们读取并渲染底层数据库中的每一个对象。如果我们想为复杂属性渲染 HTML，我们必须通过单独调用模板辅助方法来显式地完成。你可以在列表 20-18 中看到我们是如何做到这一点的，该列表展示了我们对 `CreatePerson.cshtml` 方法所做的更改。

*列表 20-18. 处理一个复杂类型的属性*

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
    Html.EnableClientValidation(false);
}
<h2>CreatePerson: @Html.LabelForModel()</h2>

@using(Html.BeginRouteForm("FormRoute", new {}, FormMethod.Post,
    new { @class = "personClass", data_formType="person"})) {

    <div class="column">
        @Html.EditorForModel()
    </div>
    <div class="column">
        @Html.EditorFor(m => m.HomeAddress)
    </div>
    <input type="submit" value="Submit" />
}
```

为了显示 `HomeAddress` 属性，我们添加了对强类型 `EditorFor` 辅助方法的调用。（我们还添加了一些 `div` 元素来为生成的 HTML 提供结构，这依赖于我们在列表 20-10 中为 `column` 类定义的 CSS 样式。）你可以在图 20-10 中看到结果。

![图片](img/9781430242369_Fig20-10.jpg)

*图 20-10. 显示一个复杂属性*

![图片](img/square.jpg) **提示** `HomeAddress` 属性的类型返回一个 `Address` 对象，我们可以像对 `Person` 类那样，将相同的元数据应用于 `Address` 类。当我们在 `HomeAddress` 属性上使用 `EditorFor` 辅助方法时，`Object` 模板会被显式调用，因此所有元数据约定都会得到遵守。

### 自定义模板化视图辅助系统

我们已经向你展示了如何使用元数据来塑造模板化辅助方法渲染数据的方式，但这是 MVC 框架，因此有一些高级选项可以让我们完全自定义模板化辅助方法。在接下来的部分中，我们将向你展示如何补充或替换内置支持，以创建非常具体的结果。

#### 创建自定义编辑器模板

自定义模板化辅助方法最简单的方法之一就是创建自定义模板。这允许我们为模型属性渲染我们想要的精确 HTML。

为了演示此功能的工作原理，我们将为 `Person` 类中的 `Role` 属性创建一个自定义模板。此属性的类型是 `Role` 枚举中的一个值，但默认的渲染方式是有问题的，因为模板化辅助方法只是创建一个常规的 `input` 元素，允许用户输入任何值，而不仅仅是枚举定义的值。

MVC 框架会在 `/Views/Shared/EditorTemplates` 文件夹中查找自定义编辑器模板，因此我们将此文件夹添加到示例项目中，然后在该文件夹中创建了一个名为 `Role.cshtml` 的新强类型分部视图。你可以在列表 20-19 中看到此文件的内容。

*列表 20-19. Role.cshtml 文件的内容*

```
@model HelperMethods.Models.Role

@Html.DropDownListFor(m => m,
    new SelectList(Enum.GetNames(Model.GetType()),
        Model.ToString()))
```

此视图的模型类型是 `Role` 枚举，我们使用 `Html.DropDownListFor` 辅助方法创建一个 `select` 元素，其中包含枚举值的 `option` 元素。我们向 `SelectList` 构造函数传递了一个附加值，该值指定了选中的值，我们从视图模型对象中获取该值。`DropDownListFor` 方法和 `SelectList` 对象操作的是 `string` 值，因此我们必须确保转换枚举中的值和视图模型值。

当我们使用任何模板化辅助方法为 `Role` 类型生成编辑器时，将使用我们的 `/Views/Shared/EditorTemplates/Role.cshtml` 文件，确保我们向用户呈现一致且可用的数据类型表示。你可以在图 20-11 中看到自定义模板的效果。

![图片](img/9781430242369_Fig20-11.jpg)

*图 20-11. 为 Role 枚举使用自定义模板的效果*

**理解模板搜索顺序**

我们的 `Role.cshtml` 模板之所以有效，是因为 MVC 框架在使用内置模板之前，会先查找给定 C# 类型的自定义模板。实际上，MVC 框架遵循一个非常具体的顺序来查找合适的模板：

1.  传递给辅助方法的模板——例如，`Html.EditorFor(m => m.SomeProperty, "MyTemplate")` 将导致使用 `MyTemplate`。
2.  由元数据属性（例如 `UIHint`）指定的任何模板。
3.  与元数据指定的任何数据类型（例如 `DataType` 属性）关联的模板。
4.  与正在处理的数据类型的 .NET 类名相对应的任何模板。
5.  如果正在处理的数据类型是简单类型，则使用内置的 `String` 模板。
6.  与数据类型的基类相对应的任何模板。
7.  如果数据类型实现了 `IEnumerable`，则将使用内置的 `Collection` 模板。如果所有其他方法都失败，则将使用 `Object` 模板——但受限于脚手架不是递归的这一规则。

其中一些步骤依赖于内置模板，这些模板在表 20-4 中进行了描述。在模板搜索过程的每个阶段，MVC 框架都会查找名为 `EditorTemplates/<name>`（用于编辑器辅助方法）或 `DisplayTemplates/<name>`（用于显示辅助方法）的模板。对于我们的 `Role` 模板，我们满足了搜索过程中的第 4 步；我们创建了一个名为 `Role.cshtml` 的模板，并将其放置在 `/Views/Shared/EditorTemplates` 文件夹中。

自定义模板的查找方式与常规视图相同，这意味着我们可以创建特定于控制器的自定义模板，并将其放置在 `~/Views/<controller>/EditorTemplates` 文件夹中，以覆盖在 `~/Views/Shared` 文件夹中找到的模板。在第 18 章中，我们更详细地解释了视图的定位方式。



#### 创建通用模板

我们并不局限于创建特定类型的模板。例如，我们可以创建一个适用于所有枚举的模板，然后通过 `UIHint` 特性指定使用该模板。如果你查看“理解模板搜索顺序”侧边栏中的模板搜索序列，你会发现使用 `UIHint` 特性指定的模板优先级高于特定类型的模板。

为了演示其工作原理，我们在 `/Views/Shared/EditorTemplates` 文件夹中创建了一个名为 `Enum.cshtml` 的新视图文件。该文件的内容如代码清单 20-20 所示。

*代码清单 20-20\. Enum.cshtml 的内容*

```
@model Enum

@Html.DropDownListFor(m => m, Enum.GetValues(Model.GetType())
    .Cast<Enum>()
    .Select(m => {
        string enumVal = Enum.GetName(Model.GetType(), m);
        return new SelectListItem() {
            Selected = (Model.ToString() == enumVal),
            Text = enumVal,
            Value = enumVal
        };
    }))
```

此模板的模型类型是 `Enum`，这使我们能够处理任何枚举。为了增加多样性，我们使用了一些 LINQ 来生成创建 `select` 和 `option` 元素所需的字符串。

然后，我们可以应用 `UIHint` 特性。我们的示例项目定义了一个元数据伙伴类，因此我们将该特性应用于 `PersonMetadata` 类，如代码清单 20-21 所示。（提醒一下，你可以在 `/Models/Metadata/PersonMetadata.cs` 文件中找到这个类的定义。）

*代码清单 20-21\. 使用 UIHint 特性指定自定义模板*

```
using System;
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;
using System.Web.Mvc;

namespace HelperMethods.Models {

    [DisplayName("New Person")]
    public partial class PersonMetaData {
        [HiddenInput(DisplayValue=false)]
        public int PersonId { get; set; }

        [Display(Name="First")]
        public string FirstName { get; set; }

        [Display(Name = "Last")]
        public string LastName { get; set; }

        [Display(Name = "Birth Date")]
        [DataType(DataType.Date)]
        public DateTime BirthDate { get; set; }

        [Display(Name="Approved")]
        public bool IsApproved { get; set; }

        [UIHint("Enum")]
        public Role Role { get; set; }
    }
}
```

这种方法提供了一个更通用的解决方案，你可以在整个应用程序中应用它，以确保所有 `Enum` 属性都使用 `select` 元素显示。我们倾向于创建特定模型类型的自定义模板，但拥有一个可以广泛应用的模板可能更方便。

#### 替换内置模板

如果我们创建的自定义模板与某个内置模板同名，MVC 框架将优先使用自定义版本而非内置版本。代码清单 20-22 显示了我们在 `/Views/Shared/EditorTemplates` 文件夹中创建的 `Boolean.cshtml` 文件的内容。此视图替换了用于渲染 `bool` 和 `bool?` 值的内置 `Boolean` 模板。

*代码清单 20-22\. 替换内置模板*

```
@model bool?

@if (ViewData.ModelMetadata.IsNullableValueType && Model == null) {
    @:(True) (False) <b>(Not Set)</b>
} else if (Model.Value) {
    @:<b>(True)</b> (False) (Not Set)
} else {
    @:(True) <b>(False)</b> (Not Set)
}
```

在此视图中，我们显示了所有可能的值，并高亮显示了与模型对象对应的那个值。你可以在图 20-12 中看到此模板的效果。

![Image](img/9781430242369_Fig20-12.jpg)

*图 20-12\. 覆盖内置编辑器模板的效果*

你可以看到自定义模板提供的灵活性，即使我们展示的示例并非特别实用，并且不允许用户更改属性值。如你所见，有多种不同的方式可以控制模型属性的显示和编辑方式，你可以选择最适合自己编程风格和应用程序的方法。

### 总结

在本章中，我们向你展示了可通过模板化视图辅助方法访问的模型模板系统。设置元数据和创建自定义模板可能需要一些时间，但结果会紧密贴合你的应用程序，并让你在视图模型数据的显示和编辑方式上拥有完全的灵活性。

