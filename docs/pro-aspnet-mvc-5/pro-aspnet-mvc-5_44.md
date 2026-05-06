# 排版后的内容

上一章中我介绍的 HTML 辅助方法，例如 `Html.CheckBoxFor` 和 `Html.TextBoxFor`，会生成特定类型的元素，这意味着我必须预先决定用哪种元素来表示模型属性，并且如果属性类型发生变化，还需要手动更新视图。

在本章中，我将演示*模板化辅助方法*，使用这些方法时，我只需指定要显示的属性，然后让 MVC 框架自行决定需要哪些 HTML 元素。这是一种向用户显示数据的更灵活的方法，尽管它需要一些初始的细心和关注来进行设置。表 22-1 提供了本章的总结。

表 22-1. 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 生成可用于编辑模型属性的元素 | 使用 `Html.Editor` 和 `Html.EditorFor` 辅助方法 | 1–5, 18 |
| 为模型属性生成标签和只读表示 | 使用 `Html.Label` 和 `Html.Display` 辅助方法 | 6–8 |
| 为完整的模型对象生成元素 | 使用 `DisplayForModel`、`EditorForModel` 和 `LabelForModel` 辅助方法 | 9–10 |
| 在使用全模型辅助方法生成元素时，对用户隐藏某个元素或阻止其被编辑 | 将 `HiddenInput` 属性应用于该属性 | 11–12 |
| 设置用于显示模型属性的标签 | 使用 `DisplayName` 和 `Display` 属性 | 13 |
| 指定模型属性的显示方式 | 使用 `DataType` 属性 | 14 |
| 指定用于显示模型属性的模板 | 使用 `UIHint` 属性 | 15 |
| 独立于模型类型定义模型元数据 | 创建一个伙伴类并使用 `MetadataType` 属性 | 16–17 |
| 更改为模型属性生成的元素 | 创建自定义模板 | 19–22 |

## 准备示例项目

在本章中，我将继续使用我在第 21 章中创建的 `HelperMethod` 项目。在该项目中，我创建了一个 `Person` 模型类以及几个支持类型。作为提醒，我在清单 22-1 中列出了这些内容。

***清单 22-1***. `Person.cs` 文件的内容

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

示例项目包含一个简单的 `Home` 控制器，我使用它来显示表单和接收表单提交。你可以在清单 22-2 中看到 `HomeController` 类的定义。

***清单 22-2***. `HomeController.cs` 文件的内容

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

我将在本章中使用的是这两个 `CreatePerson` 操作方法，它们都会渲染 `/Views/Home/CreatePerson.cshtml` 视图文件。在清单 22-3 中，你可以看到上一章末尾的 `CreatePerson` 视图，并做了一处简单的更改。

***清单 22-3***. `CreatePerson.cshtml` 文件的内容

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
    Layout = "/Views/Shared/_Layout.cshtml";
    Html.EnableClientValidation(false);
}
<h2>CreatePerson</h2>

@using (Html.BeginRouteForm("FormRoute", new { }, FormMethod.Post,
    new { @class = "personClass", data_formType = "person" })) {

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

我做了一处添加，已用粗体标出。默认情况下，辅助方法会向它们生成的 HTML 元素添加 data 属性，以支持我在创建 `SportsStore` 应用程序时向你展示的那种表单验证。在本章中我不需要这些属性，因此我使用了 `Html.EnableClientValidation` 方法为 `CreatePerson` 视图禁用了它们。客户端验证功能在应用程序的其余部分仍然启用，我将在第 25 章中详细解释验证的工作原理（包括 data 属性的用途）。

## 使用模板化辅助方法

我要介绍的第一个模板化辅助方法是 `Html.Editor` 和 `Html.EditorFor`。`Editor` 方法接受一个字符串参数，该参数指定需要为其生成编辑器元素的属性。该辅助方法遵循我在第 20 章中描述的搜索过程，在视图包和模型对象中定位相应的属性。`EditorFor` 方法是其强类型等效方法，允许你使用 lambda 表达式来指定你想要为其生成编辑器元素的模型属性。

在清单 22-4 中，你可以看到我如何将 `Editor` 和 `EditorFor` 辅助方法应用到 `CreatePerson` 视图中。正如我在上一章中提到的，我更喜欢使用强类型辅助方法，因为它们减少了因输入属性名称错误而导致错误的可能性，但我在本清单中同时使用了这两种类型，只是为了演示你可以根据需要混合搭配使用它们。

***清单 22-4***. 在 `CreatePerson.cshtml` 文件中使用 `Editor` 和 `EditorFor` 辅助方法

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
    Layout = "/Views/Shared/_Layout.cshtml";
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



由`Editor`和`EditorFor`方法创建的 HTML 元素是相同的。唯一的区别在于指定编辑器元素所针对属性的方式。您可以通过启动示例应用程序并导航到`/Home/CreatePerson`URL 来查看我所做更改的效果，如图 22-1 所示。

![9781430265290_Fig22-01.jpg](img/9781430265290_Fig22-01.jpg)

图 22-1. 在表单中使用`Editor`和`EditorFor`辅助方法

除了添加了`BirthDate`属性之外，这看起来与我在第 21 章中创建的表单类型并无不同。然而，有一个相当大的变化，如果您使用不同的浏览器就能看到。在图 22-2 中，您可以看到在 Opera 浏览器中显示的相同 URL（您可以从[www.opera.com](http://www.opera.com)获取该浏览器）。

![9781430265290_Fig22-02.jpg](img/9781430265290_Fig22-02.jpg)

图 22-2. 显示使用`Editor`和`EditorFor`辅助方法创建的表单

请注意，`PersonId`和`BirthDate`属性的元素看起来不同。`PersonId`元素带有微调箭头（允许您增加和减少值），而`BirthDate`元素则显示了一个日期选择器。

HTML5 规范定义了不同类型的`input`元素，可用于编辑常见的数据类型，例如数字和日期。`Helper`和`HelperFor`方法使用我想要编辑的属性的类型来选择这些新的`input`元素类型之一。您可以在清单 22-5 中看到这一点，其中我展示了为表单生成的 HTML。

**清单 22-5.** 由`Editor`和`EditorFor`辅助方法创建的 HTML 输入元素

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

`type`属性指定了浏览器应显示哪种类型的`input`元素。辅助方法为`PersonId`和`BirthDate`属性指定了`number`和`datetime`类型，并为其他属性指定了默认的`text`类型。我们只在 Opera 中看到这些类型的原因是，即使在最新版本的 Internet Explorer 和 Chrome 中，HTML5 特性仍未得到广泛支持。

![image](img/sq.jpg) **提示** 大多数 Web UI 工具包都包含日期选择器，您可以使用它们来代替依赖 HTML5 的`input`元素类型。如果您尚未为项目选择此类工具包，那么我建议您从 jQuery UI（[`jqueryui.com`](http://jqueryui.com)）开始，这是一个基于 jQuery 构建的开源工具包。

您可以看到，通过使用模板化辅助方法，我已经能够根据内容定制表单元素，尽管这种方式并非特别有用，部分原因是并非所有浏览器都能显示 HTML5 的`input`元素类型，另一部分原因是某些属性（如`Role`）没有以有用的方式显示。我将向您展示如何向 MVC 框架提供额外信息，以改进辅助方法生成的 HTML。但在深入细节之前，我将先介绍其他可用的模板化辅助方法。您可以在表 22-2 中看到完整的辅助方法集合，我将在后续章节中逐一演示它们。

表 22-2. MVC 模板化 HTML 辅助方法

| 辅助方法 | 示例 | 描述 |
| --- | --- | --- |
| `Display` | `Html.Display("FirstName")` | 呈现指定模型属性的只读视图，根据属性的类型和元数据选择 HTML 元素 |
| `DisplayFor` | `Html.DisplayFor(x => x.FirstName)` | 上一个辅助方法的强类型版本 |
| `Editor` | `Html.Editor("FirstName")` | 为指定模型属性呈现编辑器，根据属性的类型和元数据选择 HTML 元素 |
| `EditorFor` | `Html.EditorFor(x => x.FirstName)` | 上一个辅助方法的强类型版本 |
| `Label` | `Html.Label("FirstName")` | 呈现一个引用指定模型属性的 HTML `<label>`元素 |
| `LabelFor` | `Html.LabelFor(x => x.FirstName)` | 上一个辅助方法的强类型版本 |

## 生成 Label 和 Display 元素

为了演示其他辅助方法，我将在示例中添加一个新的操作方法（action method）和视图，用于显示从 HTML 表单提交的数据的只读视图。首先，我更新了`Home`控制器中`CreatePerson`操作的`HttpPost`版本，如清单 22-6 所示。

**清单 22-6.** 在`HomeController.cs`文件中指定不同的视图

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
            return View("DisplayPerson", person);
        }
    }
}
```

我将`DisplayPerson.cshtml`视图文件添加到了`/Views/Home`文件夹中，您可以在清单 22-7 中看到该文件的内容。

**清单 22-7.** `DisplayPerson.cshtml`文件的内容

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "DisplayPerson";
    Layout = "/Views/Shared/_Layout.cshtml";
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



启动应用程序，导航至 `/Home/CreatePerson` URL，填写表单并点击提交按钮，即可看到这个新视图产生的输出。结果如图 Figure 22-3 所示，你会发现我稍微退了一步，因为 `Label` 和 `LabelFor` 辅助方法只是将属性名称用作标签的内容。

![9781430265290_Fig22-03.jpg](img/9781430265290_Fig22-03.jpg)

图 22-3 使用辅助方法生成 `Person` 对象的只读视图

你可以在 Listing 22-8 中看到这些辅助方法产生的输出。请注意，`Display` 和 `DisplayFor` 方法默认不会生成 HTML 元素，它们只是输出所操作属性的值。

**清单 22-8** 从 `DisplayPerson` 视图生成的 HTML

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>DisplayPerson</title>
    <style type="text/css">
        label { display: inline-block; width: 100px;}
        .dataElem { margin: 5px;}
    </style>
</head>
<body>

<h2>DisplayPerson</h2>
<div class="dataElem">
    <label for="PersonId">PersonId</label>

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

虽然这些辅助方法目前看起来可能没什么特别用处，但我很快就会向你展示如何改变它们的行为，以生成更符合你期望展示给用户的输出。

## 使用全模型模板化辅助方法

我一直在使用为单个属性生成输出的模板化辅助方法，但 MVC 框架也定义了操作整个对象的辅助方法，这一过程称为*脚手架*。可用的脚手架辅助方法如表 Table 22-3 所示。

表 22-3 MVC 脚手架模板化辅助方法

| 辅助方法 | 示例 | 描述 |
| --- | --- | --- |
| `DisplayForModel` | `Html.DisplayForModel()` | 渲染整个模型对象的只读视图 |
| `EditorForModel` | `Html.EditorForModel()` | 为整个模型对象渲染编辑器元素 |
| `LabelForModel` | `Html.LabelForModel()` | 渲染引用整个模型对象的 HTML `<label>` 元素 |

![image](img/sq.jpg) **提示** 这与微软添加到 Visual Studio 中用于创建 MVC 组件（如控制器和视图）的脚手架不同，但基本思想相同，即根据数据类型的特征生成输出。在 Visual Studio 中，脚手架的输出是一个类或 Razor 文件，而对于模板化辅助方法，输出是 HTML。

在 Listing 22-9 中，你可以看到我如何使用 `LabelForModel` 和 `EditorForModel` 辅助方法来简化 `CreatePerson.cshtml` 视图。

**清单 22-9** 在 `CreatePerson.cshtml` 文件中使用脚手架辅助方法

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
    Layout = "/Views/Shared/_Layout.cshtml";
    Html.EnableClientValidation(false);
}

<h2>CreatePerson: @Html.LabelForModel()</h2>

@using(Html.BeginRouteForm("FormRoute", new {}, FormMethod.Post,
    new { @class = "personClass", data_formType="person"})) {

@Html.EditorForModel()

<input type="submit" value="Submit" />
}
```

你可以在 Figure 22-4 中看到脚手架辅助方法的效果。同样，你可以看到辅助方法试图做什么，但结果并不完全正确。`LabelForModel` 辅助方法没有生成有用的标签。虽然 `Person` 模型对象中显示的属性比我之前示例中手动定义的要多，但并非所有属性都可见（例如 `Address` 属性），而且可见的属性也不总是有用（例如 `Role` 属性，如果表示为选择框而不是输入元素会更有用）。

![9781430265290_Fig22-04.jpg](img/9781430265290_Fig22-04.jpg)

图 22-4 使用脚手架辅助方法为 `Person` 模型对象创建编辑器

部分问题在于脚手架辅助方法生成的 HTML 与我在上一章 `/Views/Shared/_Layout.cshtml` 文件中定义的 CSS 样式不匹配。以下是用于编辑 `FirstName` 属性生成的 HTML 示例：

```
... 
<div class="editor-label" >
    <label for="FirstName">FirstName</label>
</div>
<div class="editor-field" >
    <input class="text-box single-line" id="FirstName" name="FirstName" type="text" value="" />
</div>
... 
```

我可以通过向布局中添加与脚手架辅助方法添加到 `div` 和 `input` 元素上的 CSS 类值相对应的样式来整理视图的外观。在 Listing 22-10 中，你可以看到我对 `_Layout.cshtml` 文件所做的更改。

**清单 22-10** 修改 `_Layout.cshtml` 文件中定义的 CSS 样式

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
        h2 > label { width: inherit; }
        .editor-label, .editor-field { float: left; margin-top: 10px;}
        .editor-field input { height: 20px; }
        .editor-label { clear: left;}
        .editor-field { margin-left: 10px;  }
        input[type=submit] { float: left; clear: both; margin-top: 10px; }
        .column { float: left; margin: 10px;}
    </style>
</head>
<body>
    @RenderBody()
</body>
</html>
```

这些新样式产生的效果更符合我之前示例中使用的布局，如图 Figure 22-5 所示。

![9781430265290_Fig22-05.jpg](img/9781430265290_Fig22-05.jpg)

图 22-5 使用脚手架辅助方法定义的类对元素进行样式设置的效果

## 使用模型元数据

正如你所见，模板化辅助方法对应用程序及其模型数据类型没有特殊了解，因此最终生成的 HTML 并不完全符合我的期望。我希望获得更简单视图带来的好处，但在认真使用这些辅助方法之前，我需要提高它们生成输出的质量。

在这些情况下，我不能责怪模板化辅助方法；生成的 HTML 是基于对我需求的最佳猜测。当然，这也是所有脚手架面临的问题，它必须基于对应用程序的通用理解做出最大努力。幸运的是，可以通过使用模型元数据来改进模板化辅助方法，为如何处理模型类型提供指导。元数据使用 C# 属性表示，其中属性和参数值为视图辅助方法提供一系列指令。元数据应用于模型类，辅助方法在生成 HTML 元素时会查询这些元数据。在以下部分中，我将向你展示如何使用元数据为标签、显示和编辑器的辅助方法提供指示。

### 使用元数据控制编辑和可见性



在`Person`类中，`PersonId`属性是我不希望用户能够看到或编辑的属性。大多数模型类至少有一个这样的属性，通常与底层存储机制相关——例如，由关系数据库管理的主键，我在创建`SportsStore`应用程序时演示过这一点。我可以使用`HiddenInput`特性，它会使辅助器渲染一个隐藏的输入字段。你可以在清单 22-11 中看到我如何将`HiddenInput`特性应用于`Person`类。

**清单 22-11**：在`Person.cs`文件中使用`HiddenInput`特性

```csharp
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

// ... 为简洁起见，省略了其他类型 ...
}
```

当应用此特性后，`Html.EditorFor`和`Html.EditorForModel`辅助器将渲染被装饰属性的只读视图（“被装饰”是指应用了特性的属性），如图 22-6 所示，该图展示了启动应用程序并导航到`/Home/CreatePerson` URL 的效果。

![9781430265290_Fig22-06.jpg](img/9781430265290_Fig22-06.jpg)

**图 22-6**：在编辑器中创建属性的只读表示

`PersonId`属性的值会显示出来，但用户无法编辑它。为该属性生成的 HTML 如下：

```html
... 
<div class="editor-field">

<input id="PersonId" name="PersonId" type="hidden" value="0" />
</div>
... 
```

属性的值（此处为`0`）会原样渲染，但辅助器还会为该属性包含一个隐藏的`input`元素，这对 HTML 表单很有帮助，因为它确保该属性的值会随表单的其余部分一起提交。我将在第 24 章讨论模型绑定时，以及在第 25 章讨论模型验证时，再回到这一点。如果我想完全隐藏一个属性，可以将`DisplayName`特性中的`DisplayValue`属性设置为`false`，如清单 22-12 所示。

**清单 22-12**：在`Person.cshtml`文件中使用`HiddenInput`特性隐藏属性

```csharp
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

当我在`Person`对象上使用`Html.EditorForModel`辅助器时，会创建一个隐藏的`input`，以便`PersonId`属性的值会包含在任何表单提交中，但标签和值将被省略。这会产生对用户隐藏`PersonId`属性的效果，如图 22-7 所示。

![9781430265290_Fig22-07.jpg](img/9781430265290_Fig22-07.jpg)

**图 22-7**：对用户隐藏模型对象属性

如果我选择为各个属性渲染 HTML，我仍然可以通过使用`Html.EditorFor`辅助器为`PersonId`属性创建隐藏的`input`，如下所示：

```csharp
... 
@Html.EditorFor(m => m.PersonId)
... 
```

`HiddenInput`属性会被检测到，如果`DisplayValue`为`true`，则会生成以下 HTML：

```html
... 
<input id="PersonId" name="PersonId" type="hidden" value="1" />
... 
```

**从脚手架中排除属性**

要完全从生成的 HTML 中排除某个属性，我可以使用`ScaffoldColumn`特性。`HiddenInput`特性会在隐藏的`input`元素中包含属性的值，而`ScaffoldColumn`特性可以将属性标记为完全禁止脚手架过程处理。以下是该特性的使用示例：

```csharp
...
[ScaffoldColumn(false)]
public int PersonId { get; set; }
...
```

当脚手架辅助器看到以这种方式应用的`ScaffoldColumn`特性时，它们会完全跳过该属性；不会创建隐藏的`input`元素，并且该属性的任何细节都不会包含在生成的 HTML 中。生成的 HTML 外观将与使用`HiddenInput`特性时相同，但在表单提交期间不会返回该属性的值。这会影响模型绑定，我将在第 24 章中讨论这一点。`ScaffoldColumn`特性对逐属性辅助器（如`EditorFor`）没有影响。如果在视图中调用`@Html.EditorFor(m => m.PersonId)`，即使存在`ScaffoldColumn`特性，也会为`PersonId`属性生成一个编辑器。

**使用元数据定义标签**

默认情况下，`Label`、`LabelFor`、`LabelForModel`和`EditorForModel`辅助器使用属性名称作为它们生成的`label`元素的内容。例如，如果我像这样渲染一个标签：

```csharp
...
@Html.LabelFor(m => m.BirthDate)
... 
```

生成的 HTML 元素将如下所示：

```html
... 
<label for="BirthDate">BirthDate</label>
... 
```

当然，赋予属性的名称通常不适合向用户显示。为此，我可以应用来自`System.ComponentModel.DataAnnotations`命名空间的`DisplayName`特性，将所需的值作为`Name`属性的值传入。清单 22-13 演示了将此特性应用于`Person`类。

**清单 22-13**：在`Person.cs`文件中使用`DisplayName`特性定义标签

```csharp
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

// ...为简洁起见，省略了其他类型...
}
```

当标签辅助器为`BirthDate`属性渲染`label`元素时，它们会检测到`Display`特性，并使用`Name`参数的值作为内部文本，如下所示：

```html
... 
<label for="BirthDate">Birth Date</label>
... 
```

辅助器也能识别`DisplayName`特性，该特性位于`System.ComponentModel`命名空间中。这个特性的优点是可以应用于类，这允许我使用`Html.LabelForModel`辅助器。你可以在清单中看到我如何将此特性应用于`Person`类。（我也可以将`DisplayName`特性应用于属性，但我通常只对模型类使用此特性，这仅仅是出于习惯。）你可以在图 22-8 中看到`Display`和`DisplayName`特性的效果。

![9781430265290_Fig22-08.jpg](img/9781430265290_Fig22-08.jpg)

**图 22-8**：使用`Display`和`DisplayName`特性控制标签

**使用元数据定义数据值**



我还可以使用元数据来提供关于模型属性应如何显示的指令。例如，当`BirthDate`属性显示时带有时间，而我实际上只想要日期时，就可以利用这一点。我通过`DataType`属性来控制数据值的显示方式，你可以在清单 22-14 中看到它被应用于`Person`类。

**清单 22-14.** 将`DataType`属性应用于`Person.cs`文件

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

`DataType`属性接受`DataType`枚举中的一个值作为参数。在示例中，我指定了`DataType.Date`值，这会导致模板化帮助器将`BirthDate`属性的值渲染为不含时间部分的日期，如图 22-9 所示。

![9781430265290_Fig22-09.jpg](img/9781430265290_Fig22-09.jpg)

图 22-9. 使用`DataType`属性控制`DateTime`值的显示

![image](img/sq.jpg) **提示** 当使用对 HTML5 输入元素类型支持更好的 Web 浏览器查看应用程序时，这种变化会更加明显。

表 22-4 描述了`DataType`枚举中最有用的值。

表 22-4. `DataType`枚举的值

| 值 | 描述 |
| --- | --- |
| DateTime | 显示日期和时间（这是`System.DateTime`值的默认行为） |
| Date | 显示`DateTime`的日期部分 |
| Time | 显示`DateTime`的时间部分 |
| Text | 显示单行文本 |
| PhoneNumber | 显示电话号码 |
| MultilineText | 在`textarea`元素中渲染值 |
| Password | 显示数据，使单个字符被遮蔽不可见 |
| Url | 将数据显示为 URL（使用 HTML `a`元素） |
| EmailAddress | 将数据显示为电子邮件地址（使用带有`mailto` href 的`a`元素） |

这些值的效果取决于它们所关联的属性类型以及所使用的帮助器。例如，`MultilineText`值会导致那些为属性创建编辑器的帮助器生成一个 HTML `textarea`元素，但会被显示帮助器忽略。这是合理的。`textarea`元素允许用户编辑值，而在以只读形式显示数据时则不需要这样做。同样，`Url`值仅对显示帮助器有效，这些帮助器会渲染一个 HTML `a`元素来创建链接。

## 使用元数据选择显示模板

顾名思义，模板化帮助器使用显示模板来生成 HTML。所使用的模板基于正在处理的属性的类型以及所使用的帮助器种类。我可以使用`UIHint`属性来指定用于为属性渲染 HTML 的模板，如清单 22-15 所示。

**清单 22-15.** 在`Person.cshtml`文件中使用`UIHint`属性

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

在清单中，我指定了`MultilineText`模板，当与某个编辑器帮助器（如`EditorFor`或`EditorForModel`）一起使用时，该模板会为`FirstName`属性渲染一个 HTML `textarea`元素。表 22-5 显示了 MVC 框架包含的内置模板集。

表 22-5. 内置的 MVC 框架视图模板

| 值 | 效果（编辑器） | 效果（显示） |
| --- | --- | --- |
| Boolean | 为`bool`值渲染一个复选框。对于可为空的`bool?`值，会创建一个包含 True、False 和 Not Set 选项的`select`元素。 | 与编辑器帮助器相同，但额外添加了`disabled`属性，用于渲染只读的 HTML 控件 |
| Collection | 为`IEnumerable`序列中的每个元素渲染相应的模板。序列中的元素不必是同一类型。 | 与编辑器帮助器相同 |
| Decimal | 渲染一个单行文本框输入元素，并将数据值格式化为显示两位小数 | 渲染格式化为两位小数的数据值 |
| DateTime | 渲染一个`type`属性为`datetime`的输入元素，其中包含完整的日期和时间 | 渲染`DateTime`变量的完整值 |
| Date | 渲染一个`type`属性为`date`的输入元素，其中包含日期部分（但不包含时间） | 渲染`DateTime`变量的日期部分 |
| EmailAddress | 在单行文本框输入元素中渲染值 | 使用 HTML `a`元素和格式化为`mailto` URL 的`href`属性渲染一个链接 |
| HiddenInput | 创建一个隐藏的输入元素 | 渲染数据值并创建一个隐藏的输入元素 |
| Html | 在单行文本框输入元素中渲染值 | 使用 HTML `a`元素渲染一个链接 |
| MultilineText | 渲染一个包含数据值的 HTML `textarea`元素 | 渲染数据值 |
| Number | 渲染一个`type`属性设置为`number`的输入元素 | 渲染数据值 |
| Object | 见本表后的说明 | 见本表后的说明 |
| Password | 在单行文本框输入元素中渲染值，使字符不显示但可编辑 | 渲染数据值——字符不会被遮蔽 |
| String | 在单行文本框输入元素中渲染值 | 渲染数据值 |
| Text | 与`String`模板相同 | 与`String`模板相同 |
| Tel | 渲染一个`type`属性设置为`tel`的输入元素 | 渲染数据值 |
| Time | 渲染一个`type`属性为`time`的输入元素，其中包含时间部分（但不包含日期） | 渲染`DateTime`变量的时间部分 |
| Url | 在单行文本框输入元素中渲染值 | 使用 HTML `a`元素渲染一个链接。内部 HTML 和`href`属性都设置为数据值。 |

![image](img/sq.jpg) **警告** 使用`UIHint`属性时必须小心。如果我选择的模板无法对应用该属性的属性类型进行操作，则会收到异常，例如，将`Boolean`模板应用于`string`属性。

`Object`模板是一个特例。它是脚手架帮助器用于为视图模型对象生成 HTML 的模板。此模板检查对象的每个属性，并为属性类型选择最合适的模板。`Object`模板会考虑诸如`UIHint`和`DataType`属性之类的元数据。

## 将元数据应用于伙伴类



并非总能将元数据应用于实体模型类。当模型类是自动生成的（例如有时使用 ORM 工具如 Entity Framework 时，尽管我在 SportsStore 应用中使用的 Entity Framework 方式并非如此）时，通常就是这种情况。对自动生成的类所做的任何更改（例如应用特性），在下次更新或重新生成类时都会丢失。

解决此问题的方法是确保模型类被定义为 `partial`，并创建另一个包含元数据的分部类。许多自动生成类的工具（包括 Entity Framework）默认会创建分部类。清单 22-16 展示了修改后的 `Person` 类，使其看起来像是自动生成的。该类没有元数据，并且被定义为 `partial`。

**清单 22-16. Person.cs 文件中的分部模型类**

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

我通过 `MetadataType` 特性告诉 MVC 框架关于伙伴类的信息，该特性将伙伴类的类型作为其参数。伙伴类必须在同一个命名空间中定义，并且也必须是分部类。为了演示其工作原理，我在示例项目中添加了一个名为 `Models/Metadata` 的新文件夹。在此文件夹中，我创建了一个名为 `PersonMetadata.cs` 的新类文件，其内容如清单 22-17 所示。

**清单 22-17. PersonMetadata.cs 文件的内容**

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

伙伴类只需包含应用了元数据的属性。例如，我不必复制 `Person` 类的所有属性。

![image](img/sq.jpg) **提示** 请特别注意更改 Visual Studio 添加到新类文件中的命名空间。伙伴类必须与模型类位于同一个命名空间中，对于示例项目而言，该命名空间是 `HelperMethods.Models`。

## 处理复杂类型属性

模板过程依赖于我在上一节中描述的 `Object` 模板。每个属性都会被检查，并选择一个模板来生成表示该属性及其数据值的 HTML。

你可能已经注意到，当我使用 `EditorForModel` 帮助器时，`HomeAddress` 属性并未作为 `Person` 类的一部分被渲染。这是因为 `Object` 模板仅对*简单类型*进行操作，这意味着那些可以使用 `System.ComponentModel.TypeDescriptor` 类的 `GetConverter` 方法从字符串值解析的类型。支持的类型包括 C# 内置类型（如 `int`、`bool` 和 `double`）以及许多常见的框架类型（包括 `Guid` 和 `DateTime`）。

结果是，脚手架帮助器不是递归的。给定一个要处理的对象，脚手架模板化帮助器方法将仅为简单属性类型生成 HTML，并忽略任何作为复杂对象的属性。

尽管这可能不方便，但这是一个合理的策略。MVC 框架不知道模型对象是如何创建的。如果 `Object` 模板是递归的，那么它很容易触发 ORM 的延迟加载功能，这将导致它读取并渲染底层数据库中的每个对象。如果我想为复杂属性渲染 HTML，我必须通过单独调用模板化帮助器方法来显式地完成。你可以在清单 22-18 中看到我是如何做到这一点的，该清单显示了我对 `CreatePerson.cshtml` 视图所做的更改。

**清单 22-18. 在 CreatePerson.cshtml 文件中处理复杂类型的属性**

```
@model HelperMethods.Models.Person

@{
    ViewBag.Title = "CreatePerson";
    Layout = "/Views/Shared/_Layout.cshtml";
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

为了显示 `HomeAddress` 属性，我添加了对强类型 `EditorFor` 帮助器方法的调用。（我还添加了一些 `div` 元素来为生成的 HTML 提供结构，这依赖于我在清单 22-10 中为 `column` 类定义的 CSS 样式。）你可以在图 22-10 中看到结果。

![9781430265290_Fig22-10.jpg](img/9781430265290_Fig22-10.jpg)

图 22-10. 显示复杂属性

![image](img/sq.jpg) **提示** `HomeAddress` 属性的类型返回一个 `Address` 对象，我可以像对 `Person` 类一样，将相同的元数据应用于 `Address` 类。当我在 `HomeAddress` 属性上使用 `EditorFor` 帮助器时，`Object` 模板会被显式调用，因此所有元数据约定都会得到遵守。

## 自定义模板化视图帮助器系统

我已经向你展示了如何使用元数据来塑造模板化帮助器渲染数据的方式，但这是 MVC 框架，因此有一些高级选项可以完全自定义模板化帮助器。在以下部分中，我将向你展示如何补充或替换内置支持以创建特定结果。

### 创建自定义编辑器模板

自定义模板化帮助器最简单的方法之一是创建自定义模板。这允许我为模型属性渲染我想要的精确 HTML。

为了演示此功能的工作原理，我将为 `Person` 类中的 `Role` 属性创建一个自定义模板。此属性的类型是 `Role` 枚举中的一个值，但默认的渲染方式存在问题，因为模板化帮助器只是创建一个常规的输入元素，允许用户输入任何值，而不仅仅是枚举定义的值。

MVC 框架会在 `/Views/Shared/EditorTemplates` 文件夹中查找自定义编辑器模板，因此我在示例项目中创建了此文件夹，然后在该文件夹中创建了一个名为 `Role.cshtml` 的新强类型分部视图。你可以在清单 22-19 中看到此文件的内容。

**清单 22-19. Role.cshtml 文件的内容**

```
@model HelperMethods.Models.Role

@Html.DropDownListFor(m => m,
    new SelectList(Enum.GetNames(Model.GetType()), Model.ToString()))
```



此视图的模型类型是 `Role` 枚举，我使用 `Html.DropDownListFor` 辅助方法来创建一个 `select` 元素，其选项对应枚举中的值。我向 `SelectList` 构造函数传递了一个额外参数，用于指定从视图模型对象中获取的选中值。`DropDownListFor` 方法和 `SelectList` 对象都基于字符串值进行操作，因此我必须确保对枚举值和视图模型值进行类型转换。

当我使用任何模板化辅助方法为 `Role` 类型生成编辑器时，系统将使用我的 `/Views/Shared/EditorTemplates/Role.cshtml` 文件，从而确保向用户呈现一致且可用的数据类型表示形式。你可以在图 22-11 中看到自定义模板的效果。

![9781430265290_Fig22-11.jpg](img/9781430265290_Fig22-11.jpg)

图 22-11. `Role` 枚举的自定义模板效果

## 理解模板搜索顺序

`Role.cshtml` 模板之所以能生效，是因为 MVC 框架在调用内置模板之前，会先查找给定 C# 类型的自定义模板。实际上，MVC 框架会按照特定顺序来查找合适的模板：

1.  传递给辅助方法的模板。例如，`Html.EditorFor(m => m.SomeProperty, "MyTemplate")` 将导致使用 `MyTemplate`。
2.  由元数据属性（如 `UIHint`）指定的任何模板。
3.  与元数据指定的任何数据类型（如 `DataType` 属性）关联的模板。
4.  与正在处理的数据类型的 .NET 类名对应的任何模板。
5.  如果正在处理的数据类型是简单类型，则使用内置的 `String` 模板。
6.  与数据类型的基类对应的任何模板。
7.  如果数据类型实现了 `IEnumerable`，则将使用内置的 `Collection` 模板。
8.  如果以上均不适用，则将使用 `Object` 模板，但需遵循脚手架不递归的规则。

其中一些步骤依赖于内置模板，这些模板在表 22-5 中进行了描述。在模板搜索过程的每个阶段，MVC 框架都会查找名为 `EditorTemplates/<name>`（用于编辑器辅助方法）或 `DisplayTemplates/<name>`（用于显示辅助方法）的模板。对于 `Role` 模板，我满足了搜索过程中的第 4 步；我创建了一个名为 `Role.cshtml` 的模板，并将其放置在 `/Views/Shared/EditorTemplates` 文件夹中。

自定义模板的查找模式与常规视图相同，这意味着我可以创建特定于控制器的自定义模板，并将其放置在 `~/Views/<controller>/EditorTemplates` 文件夹中，以覆盖 `~/Views/Shared/EditorTemplates` 文件夹中找到的模板。

## 创建通用模板

我并不局限于创建特定类型的模板。例如，我可以创建一个适用于所有枚举的模板，然后通过 `UIHint` 属性指定使用此模板。如果你查看“理解模板搜索顺序”边栏中的模板搜索序列，你会发现使用 `UIHint` 属性指定的模板优先于特定类型的模板。

为了演示其工作原理，我在 `/Views/Shared/EditorTemplates` 文件夹中创建了一个名为 `Enum.cshtml` 的新视图文件。该文件的内容如清单 22-20 所示。

**清单 22-20.** `Enum.cshtml` 文件的内容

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

此模板的模型类型是 `Enum`，这使我能够处理任何枚举。为了增加多样性，我使用了一些 LINQ 来生成创建 `select` 和 `option` 元素所需的字符串（尽管这不是通用模板的必需条件：我只是喜欢 LINQ）。

然后，我可以应用 `UIHint` 属性。示例项目定义了一个元数据伙伴类，因此我将该属性应用于 `PersonMetadata` 类，如清单 22-21 所示。（提醒一下，你可以在 `/Models/Metadata/PersonMetadata.cs` 文件中找到此类定义。）

**清单 22-21.** 在 `PersonMetadata.cs` 文件中使用 `UIHint` 属性指定自定义模板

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

这种方法提供了一个更通用的解决方案，你可以在整个应用程序中应用它，以确保所有 `Enum` 属性都使用 `select` 元素显示。我更喜欢创建特定于模型类型的自定义模板，但拥有一个可以广泛应用的模板可能更方便。

## 替换内置模板

如果我创建了一个与内置模板同名的自定义模板，MVC 框架将优先使用自定义版本而不是内置版本。清单 22-22 显示了我添加到 `/Views/Shared/EditorTemplates` 文件夹中的 `Boolean.cshtml` 文件的内容。此视图替换了用于渲染 `bool` 和 `bool?` 值的内置 `Boolean` 模板。

**清单 22-22.** `Boolean.cshtml` 文件的内容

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

在此视图中，我显示了所有可能的值，并突出显示了与模型对象对应的值。你可以在图 22-12 中看到此模板的效果。

![9781430265290_Fig22-12.jpg](img/9781430265290_Fig22-12.jpg)

图 22-12. 覆盖内置编辑器模板的效果

你可以看到自定义模板提供的灵活性，即使我展示的示例并非特别有用，并且不允许用户更改属性值。如你所见，有多种不同的方法可以控制模型属性的显示和编辑方式，你可以选择最适合你编程风格和应用程序的方法。

## 总结

在本章中，我向你展示了可通过模板化视图辅助方法访问的模型模板系统。设置元数据和创建自定义模板可能需要一些时间，但结果会紧密贴合你的应用程序，并使你在视图模型数据的显示和编辑方面拥有完全的灵活性。

