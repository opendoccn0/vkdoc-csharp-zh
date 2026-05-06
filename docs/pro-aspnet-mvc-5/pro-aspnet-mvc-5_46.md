# 第 24 章

![image](img/frontdot.jpg)

## 模型绑定

*模型绑定*是使用浏览器在 HTTP 请求中发送的数据创建 .NET 对象的过程。每次我定义一个接受参数的操作方法时，我都在依赖模型绑定过程。参数对象是通过模型绑定从请求中的数据创建的。在本章中，我将向你展示模型绑定系统的工作原理，并演示为高级使用而自定义它所需的技术。表 24-1 提供了本章的摘要。

表 24-1. 章节摘要

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 绑定到简单类型或集合 | 向操作方法添加参数。 | 1–6, 21–27 |
| 为模型绑定提供回退值 | 为操作方法参数使用可为 null 的类型或使用默认值。 | 7–8 |
| 绑定到复杂类型 | 确保视图生成的 HTML 包含嵌套的属性值。 | 9–13 |
| 覆盖定位嵌套复杂类型的默认方法 | 使用应用于操作方法参数的 `Bind` 属性的 `Prefix` 属性。 | 14–18 |
| 选择性地绑定属性 | 使用 `Bind` 属性的 `Include` 或 `Exclude` 属性，应用于操作方法参数或模型类。 | 19–20 |
| 手动调用模型绑定 | 调用 `UpdateModel` 或 `TryUpdateModel` 方法。 | 28–32 |
| 创建自定义值提供程序 | 实现 `IValueProvider` 接口。 | 33–37 |
| 创建自定义模型绑定器 | 实现 `IModelBinder` 接口。 | 38–40 |

## 准备示例项目

我使用“空”模板选项创建了一个名为 `MvcModels` 的新 Visual Studio 项目，并选中了包含核心 MVC 文件夹和引用的选项。我将使用你在前几章中看到的同一个模型类，因此在 `Models` 文件夹中创建一个名为 `Person.cs` 的新类文件，并确保其内容与清单 24-1 匹配。

**清单 24-1**. `Person.cs` 文件的内容

```
using System;

namespace MvcModels.Models {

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

我还定义了一个 `Home` 控制器，如清单 24-2 所示。该控制器定义了一个 `Person` 对象的示例集合，并定义了 `Index` 操作，该操作允许我通过 `PersonId` 属性的值选择一个 `Person`。

**清单 24-2**. `HomeController.cs` 文件的内容

```
using System.Linq;
using System.Web.Mvc;
using MvcModels.Models;

namespace MvcModels.Controllers {
    public class HomeController : Controller {
        private Person[] personData = {
            new Person {PersonId = 1, FirstName = "Adam", LastName = "Freeman",
                Role = Role.Admin},
            new Person {PersonId = 2, FirstName = "Jacqui", LastName = "Griffyth",
                Role = Role.User},
            new Person {PersonId = 3, FirstName = "John", LastName = "Smith",
                Role = Role.User},
            new Person {PersonId = 4, FirstName = "Anne", LastName = "Jones",
                Role = Role.Guest}
        };

public ActionResult Index(int id) {
            Person dataItem = personData.Where(p => p.PersonId == id).First();
            return View(dataItem);
        }
    }
}
```

我创建了一个名为 `/Views/Home/Index.cshtml` 的视图文件来支持操作方法。你可以在清单 24-3 中看到此文件的内容。我使用了模板化显示助手来显示 `Person` 视图模型的一些属性值。

**清单 24-3**. `/Views/Home/Index.cshtml` 文件的内容

```
@model MvcModels.Models.Person
@{
    ViewBag.Title = "Index";
    Layout = "∼/Views/Shared/_Layout.cshtml";
}
<h2>Person</h2>
<div><label>ID:</label>@Html.DisplayFor(m => m.PersonId)</div>
<div><label>First Name:</label>@Html.DisplayFor(m => m.FirstName)</div>
<div><label>Last Name:</label>@Html.DisplayFor(m => m.LastName)</div>
<div><label>Role:</label>@Html.DisplayFor(m => m.Role)</div>
```

最后，我创建了 `Views/Shared` 文件夹并向其中添加了一个名为 `_Layout.cshtml` 的布局，其内容见清单 24-4。

**清单 24-4**. `_Layout.cshtml` 文件的内容

```
<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <style>
        label { display: inline-block; width: 100px; font-weight: bold; margin: 5px; }
        form label { float: left; }
        input.text-box { float: left; margin: 5px; }
        button[type=submit] { margin-top: 5px; float: left; clear: left; }
        form div { clear: both; }
    </style>
</head>
<body>
    <div>
        @RenderBody()
    </div>
</body>
</html>
```

## 理解模型绑定

模型绑定是 HTTP 请求与定义操作的 C# 方法之间的一个优雅桥梁。大多数 MVC 框架应用程序都在一定程度上依赖模型绑定，包括我在上一节中创建的简单示例应用程序。要查看模型绑定的工作方式，请启动应用程序并导航到 `/Home/Index/1`。结果如图 24-1 所示。

![9781430265290_Fig24-01.jpg](img/9781430265290_Fig24-01.jpg)

**图 24-1**. 模型绑定的简单演示

URL 包含我想要查看的 `Person` 对象的 `PersonId` 属性的值，如下所示：

```
/Home/Index/1
```

MVC 框架翻译了 URL 的那一部分，并在调用 `Home` 控制器类中的 `Index` 方法来服务请求时将其用作参数：

```
...
public ActionResult Index(int id) {
...
```



URL 段被转换为 `int` 方法参数的过程是模型绑定的一个示例。在接下来的章节中，我将展示这个简单演示所启动的过程，然后继续解释一些更复杂的模型绑定特性。导致模型绑定的过程始于请求被路由引擎接收和处理。我没有更改示例应用程序的路由配置，Visual Studio 添加到 `/App_Start/RouteConfig.cs` 文件的默认路由被用于处理该请求。提醒一下，你可以在清单 24-5 中看到默认路由。

**清单 24-5**。`RouteConfig.cs` 文件的内容

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace MvcModels {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

            routes.MapRoute(
                name: "Default",
                url: "{controller}/{action}/{id}",
                defaults: new { controller = "Home", action = "Index",
                    id = UrlParameter.Optional }
            );
        }
    }
}
```

我在第 15 章和第 16 章中详细描述了路由是如何定义和工作的，因此这里不再重复。对于模型绑定过程，重要的部分是 `id` 可选段变量。当我导航到 `/Home/Index/1` URL 时，URL 的最后一段（指定了我感兴趣的 `Person` 对象）被赋值给 `id` 路由变量。

我在第 17 章中介绍的操作调用器（action invoker）利用路由信息确定需要 `Index` 操作方法（action method）来服务该请求，但在为方法参数提供有用的值之前，它无法调用 `Index` 方法。

默认的操作调用器 `ControllerActionInvoker`（在第 17 章中介绍）依赖于*模型绑定器*（model binders）来生成调用操作所需的数据对象。模型绑定器由 `IModelBinder` 接口定义，如清单 24-6 所示。我将在本章后面回到这个接口，向你展示如何创建自定义模型绑定器。

**清单 24-6**。MVC 框架中的 `IModelBinder` 接口

```
namespace System.Web.Mvc {

public interface IModelBinder {
        object BindModel(ControllerContext controllerContext,
            ModelBindingContext bindingContext);
    }
}
```

一个 MVC 应用程序中可以有多个模型绑定器，每个绑定器可以负责绑定一个或多个模型类型。当操作调用器需要调用一个操作方法时，它会查看该方法定义的参数，并为每个参数的类型找到负责的模型绑定器。

对于本节中的示例，操作调用器会检查 `Index` 方法，发现它有一个 `int` 参数。然后它会定位负责 `int` 值的绑定器，并调用其 `BindModel` 方法。

模型绑定器负责提供一个可用于调用 `Index` 方法的 `int` 值。这通常意味着转换请求数据中的某些元素（例如表单或查询字符串值），但 MVC 框架对数据获取方式没有任何限制。

我将在本章后面向你展示一些自定义绑定器的示例。我还会展示传递给 `IModelBinder.BindModel` 方法的 `ModelBindingContext` 类的一些特性。

## 使用默认模型绑定器

尽管应用程序可以定义自定义模型绑定器，但大多数应用程序仅依赖内置的绑定器类 `DefaultModelBinder`。当操作调用器找不到自定义绑定器来绑定类型时，就会使用这个绑定器。默认情况下，此模型绑定器会搜索四个位置（如表 24-2 所示），以查找与正在绑定的参数名称匹配的数据。

**表 24-2**。`DefaultModelBinder` 类查找参数数据的顺序

| 来源 | 描述 |
| --- | --- |
| `Request.Form` | 用户在 HTML 表单元素中提供的值 |
| `RouteData.Values` | 使用应用程序路由获得的值 |
| `Request.QueryString` | 请求 URL 的查询字符串部分中包含的数据 |
| `Request.Files` | 作为请求一部分上传的文件（参见第 12 章中关于上传文件的演示） |

这些位置按顺序搜索。例如，在我的简单示例中，`DefaultModelBinder` 按如下方式查找 `id` 参数的值：

1.  `Request.Form["id"]`
2.  `RouteData.Values["id"]`
3.  `Request.QueryString["id"]`
4.  `Request.Files["id"]`

一旦找到值，搜索就会停止。在该示例中，表单数据搜索未成功，但找到了一个名称正确的路由变量。这意味着查询字符串和上传文件的名称将根本不会被搜索。

![image](img/sq.jpg) **提示** 当依赖默认模型绑定器时，你的操作方法参数与你正在查找的数据属性匹配非常重要。我的示例应用程序之所以能工作，是因为操作方法参数的名称与路由变量的名称相对应。例如，如果我将操作方法参数命名为 `personId`，默认模型绑定器将无法找到匹配的数据值，我的请求就会失败。

## 绑定到简单类型

处理简单参数类型时，`DefaultModelBinder` 会尝试使用 `System.ComponentModel.TypeDescriptor` 类将从请求数据中获取的字符串值转换为参数类型。如果该值无法转换（例如，如果我为需要 `int` 值的参数提供了值 `apple`），那么 `DefaultModelBinder` 将无法绑定到模型。你可以通过启动示例应用程序并导航到 URL `/Home/Index/apple` 来看到这个问题。图 24-2 展示了服务器的响应。

![9781430265290_Fig24-02.jpg](img/9781430265290_Fig24-02.jpg)

**图 24-2**。处理模型属性时出错

默认模型绑定器有点固执。它看到需要一个 `int` 值，并尝试将我在 URL 中提供的值 `apple` 转换为 `int`，这导致了图中所示的错误。我可以通过使用可为 null 的类型来让模型绑定器的工作更轻松，这提供了一个回退位置。可空 `int` 参数不是要求一个数值，而是让模型绑定器在调用操作时可以选择将操作方法参数设置为 `null`。你可以在清单 24-7 中看到我如何将可为 null 的类型应用于 `Index` 操作。

**清单 24-7**。在 `HomeController.cs` 文件中为操作方法参数使用可为 null 的类型

```
...
public ActionResult Index(int? id) {
    Person dataItem = personData.Where(p => p.PersonId == id).First();
    return View(dataItem);
}
...
```

如果你运行应用程序并导航到 `/Home/Index/apple`，你会看到我只是改变了问题，而不是解决了问题，如图 24-3 所示。

![9781430265290_Fig24-03.jpg](img/9781430265290_Fig24-03.jpg)

**图 24-3**。请求 null 值



模型绑定器能够将`null`作为`Index`方法的`id`参数的值，但动作方法内部的代码并未检查`null`值。我可以通过显式检查`null`值来修复此问题，但也可以为参数设置一个默认值，该默认值将替代`null`被使用。你可以在清单 24-8 中看到我如何为`Index`动作方法应用默认参数值。

**清单 24-8**. 在`HomeController.cs`文件中应用默认参数值

```
...
public ActionResult Index(int id = 1) {
    Person dataItem = personData.Where(p => p.PersonId == id).First();
    return View(dataItem);
}
...
```

每当模型绑定器无法找到`id`参数的值时，将使用默认值`1`，这会产生选择`PersonId`属性值为`1`的`Person`对象的效果，如图 24-4 所示。

![9781430265290_Fig24-04.jpg](img/9781430265290_Fig24-04.jpg)

图 24-4. 在动作方法中使用默认参数值的效果

![image](img/sq.jpg) **提示** 请记住，我已经解决了模型绑定器非数值的问题，但我仍然可能获取到`Home`控制器未定义有效`Person`对象的`int`值。例如，模型绑定器会愉快地将`/Home/Index/-1`和`/Home/Index/500`等 URL 的最后一段转换为`int`值。这将允许动作方法使用真实值调用`Index`方法，但由于我在控制器中未执行任何额外检查，仍会导致错误。我建议你关注动作方法可能接收的参数值范围，并进行相应测试。

**文化敏感解析**

`DefaultModelBinder`类使用文化特定设置来执行来自请求数据不同区域的类型转换。从 URL（路由和查询字符串数据）获取的值使用文化不敏感解析进行转换，但从表单数据获取的值则考虑文化因素进行转换。

这导致的最常见问题与`DateTime`值相关。文化不敏感的日期预期采用通用格式`yyyy-mm-dd`。表单日期值预期采用服务器指定的格式。这意味着，设置为英国文化的服务器将期望日期格式为`dd-mm-yyyy`，而设置为美国文化的服务器将期望格式为`mm-dd-yyyy`，尽管在这两种情况下，`yyyy-mm-dd`格式也是可接受的。

如果日期格式不正确，则无法转换。这意味着你必须确保 URL 中包含的所有日期都以通用格式表示。在处理用户提供的日期值时也必须小心。默认绑定器假定用户将以服务器文化的格式表达日期，这在拥有国际用户的 MVC 应用程序中并不总是成立。

**绑定到复杂类型**

当动作方法参数是复杂类型（即任何无法使用`TypeConverter`类转换的类型）时，`DefaultModelBinder`类使用反射获取公共属性集，然后依次绑定到每个属性。为了演示其工作原理，我向`Home`控制器添加了两个新的动作方法，如清单 24-9 所示。

**清单 24-9**. 在`HomeController.cs`文件中添加新的动作方法

```
using System.Linq;
using System.Web.Mvc;
using MvcModels.Models;

namespace MvcModels.Controllers {
    public class HomeController : Controller {
        private Person[] personData = {
            new Person {PersonId = 1, FirstName = "Adam", LastName = "Freeman",
                Role = Role.Admin},
            new Person {PersonId = 2, FirstName = "Jacqui", LastName = "Griffyth",
                Role = Role.User},
            new Person {PersonId = 3, FirstName = "John", LastName = "Smith",
                Role = Role.User},
            new Person {PersonId = 4, FirstName = "Anne", LastName = "Jones",
                Role = Role.Guest}
        };

public ActionResult Index(int? id = 1) {
            Person dataItem = personData.Where(p => p.PersonId == id).First();
            return View(dataItem);
        }

public ActionResult CreatePerson() {
            return View(new Person());
        }

[HttpPost]
        public ActionResult CreatePerson(Person model) {
            return View("Index", model);
        }
    }
}
```

不带任何参数的`CreatePerson`重载创建一个新的`Person`对象并将其传递给`View`方法，这会产生渲染`/Views/Home/CreatePerson.cshtml`视图的效果。我创建该视图以支持动作方法，其内容见清单 24-10。

**清单 24-10**. `CreatePerson.cshtml`文件的内容

```
@model MvcModels.Models.Person
@{
    ViewBag.Title = "CreatePerson";
    Layout = "∼/Views/Shared/_Layout.cshtml";
}
<h2>Create Person</h2>
@using (Html.BeginForm()) {
    <div>@Html.LabelFor(m => m.PersonId)@Html.EditorFor(m => m.PersonId)</div>
    <div>@Html.LabelFor(m => m.FirstName)@Html.EditorFor(m => m.FirstName)</div>
    <div>@Html.LabelFor(m => m.LastName)@Html.EditorFor(m => m.LastName)</div>
    <div>@Html.LabelFor(m => m.Role)@Html.EditorFor(m => m.Role)</div>
    <button type="submit">Submit</button>
}
```

此视图为`Person`对象的属性渲染一组简单的标签和编辑器，并包含一个表单元素，该元素将编辑器数据回发到`CreatePerson`动作方法（带有`HttpPost`属性的版本）。该动作方法使用`/Views/Home/Index.cshtml`视图来显示表单包含的数据。你可以通过启动应用程序并导航到`/Home/CreatePerson`来查看新动作方法的工作方式，如图 24-5 所示。

![9781430265290_Fig24-05.jpg](img/9781430265290_Fig24-05.jpg)

图 24-5. 使用`CreatePerson`动作方法

当我将表单回发到`CreatePerson`方法时，我创建了一种不同类型的模型绑定情况。默认模型绑定器发现动作方法需要一个`Person`对象，并依次处理每个属性。对于每个简单类型属性，绑定器尝试定位一个请求值，就像在前一个示例中一样。例如，当遇到`PersonId`属性时，绑定器会查找`PersonId`数据值，并在请求的表单数据中找到它。

如果某个属性需要另一个复杂类型，则对新类型重复此过程。获取公共属性集，绑定器尝试为所有属性找到值。区别在于属性名称是嵌套的。例如，`Person`类的`HomeAddress`属性是`Address`类型，如清单 24-11 所示。

**清单 24-11**. `Person.cs`文件中的嵌套模型类

```
...
public class Address {
    public string Line1 { get; set; }
    public string Line2 { get; set; }
    public string City { get; set; }
    public string PostalCode { get; set; }
    public string Country { get; set; }
}
...
```



当查找`Line1`属性的值时，模型绑定器会查找`HomeAddress.Line1`的值，就像模型对象中的属性名称与属性类型中的属性名称组合在一起一样。

## 创建易于绑定的 HTML

使用前缀意味着我必须设计考虑这些前缀的视图，尽管辅助方法使这变得容易。在清单 24-12 中，你可以看到我如何更新了`CreatePerson.cshtml`视图文件，以便捕获`Address`类型的一些属性。

***清单 24-12***. 更新`CreatePerson.cshtml`文件

```
@model MvcModels.Models.Person
@{
    ViewBag.Title = "CreatePerson";
    Layout = "∼/Views/Shared/_Layout.cshtml";
}
<h2>Create Person</h2>
@using(Html.BeginForm()) {
    <div>@Html.LabelFor(m => m.PersonId)@Html.EditorFor(m=>m.PersonId)</div>
    <div>@Html.LabelFor(m => m.FirstName)@Html.EditorFor(m=>m.FirstName)</div>
    <div>@Html.LabelFor(m => m.LastName)@Html.EditorFor(m=>m.LastName)</div>
    <div>@Html.LabelFor(m => m.Role)@Html.EditorFor(m=>m.Role)</div>
    <div>
        @Html.LabelFor(m => m.HomeAddress.City)
        @Html.EditorFor(m=> m.HomeAddress.City)
    </div>
    <div>
        @Html.LabelFor(m => m.HomeAddress.Country)
        @Html.EditorFor(m=> m.HomeAddress.Country)
    </div>
    <button type="submit">Submit</button>
}
```

我使用了强类型的`EditorFor`辅助方法，并指定了要从`HomeAddress`属性编辑的属性。辅助方法会自动将`input`元素的`name`属性设置为与默认模型绑定器使用的格式相匹配，如下所示：

```
...
<input class="text-box single-line" id="HomeAddress_Country" name="HomeAddress.Country"
    type="text" value="" />
...
```

由于此功能，我不需要采取任何特殊操作来确保模型绑定器可以为`HomeAddress`属性创建`Address`对象。我可以通过编辑`/Views/Home/Index.cshtml`视图来演示这一点，当从表单提交`HomeAddress`属性时，显示它们，如清单 24-13 所示。

***清单 24-13***. 在`Index.cshtml`文件中显示`HomeAddress.City`和`HomeAddress.Country`属性

```
@model MvcModels.Models.Person
@{
    ViewBag.Title = "Index";
    Layout = "∼/Views/Shared/_Layout.cshtml";
}
<h2>Person</h2>
<div><label>ID:</label>@Html.DisplayFor(m => m.PersonId)</div>
<div><label>First Name:</label>@Html.DisplayFor(m => m.FirstName)</div>
<div><label>Last Name:</label>@Html.DisplayFor(m => m.LastName)</div>
<div><label>Role:</label>@Html.DisplayFor(m => m.Role)</div>
<div><label>City:</label>@Html.DisplayFor(m => m.HomeAddress.City)</div>
<div><label>Country:</label>@Html.DisplayFor(m => m.HomeAddress.Country)</div>
```

如果你启动应用程序并导航到`/Home/CreatePerson` URL，你可以为`City`和`Country`属性输入值，并通过提交表单来检查它们是否被绑定到模型对象，如图 24-6 所示。

![9781430265290_Fig24-06.jpg](img/9781430265290_Fig24-06.jpg)

图 24-6. 绑定到复杂对象中的属性

## 指定自定义前缀

有时，你生成的 HTML 与一种类型的对象相关，但你想将其绑定到另一种对象。这意味着包含视图的前缀将与模型绑定器期望的结构不匹配，你的数据将无法被正确处理。为了演示这种情况，我在`Models`文件夹中创建了一个名为`AddressSummary.cs`的新类文件。你可以在清单 24-14 中看到此文件的内容。

***清单 24-14***. `AddressSummary.cs`文件的内容

```
namespace MvcModels.Models {
    public class AddressSummary {
        public string City { get; set; }
        public string Country { get; set; }
    }
}
```

我在`Home`控制器中添加了一个使用`AddressSummary`类的新动作方法，如清单 24-15 所示。

***清单 24-15***. 在`HomeController.cs`文件中添加一个新的动作方法

```
using System.Linq;
using System.Web.Mvc;
using MvcModels.Models;

namespace MvcModels.Controllers {
    public class HomeController : Controller {

// ... 为简洁起见，省略了其他方法和语句 ...

public ActionResult DisplaySummary(AddressSummary summary) {
            return View(summary);
        }
    }
}
```

新的动作方法名为`DisplaySummary`。它有一个`AddressSummary`参数，并将其传递给`View`方法，以便通过默认视图显示。我在`/Views/Home`文件夹中创建了`DisplaySummary.cshtml`文件，你可以在清单 24-16 中看到其内容。

***清单 24-16***. `DisplaySummary.cshtml`文件的内容

```
@model MvcModels.Models.AddressSummary
@{
    ViewBag.Title = "DisplaySummary";
    Layout = "∼/Views/Shared/_Layout.cshtml";
}
<h2>Address Summary</h2>
<div><label>City:</label>@Html.DisplayFor(m => m.City)</div>
<div><label>Country:</label>@Html.DisplayFor(m => m.Country)</div>
```

此视图显示`AddressSummary`类定义的两个属性的值。为了演示在绑定到不同模型类型时前缀的问题，我将更改`/Views/Home/CreatePerson.cshtml`文件中`BeginForm`辅助方法的调用，以便将表单提交回新的`DisplaySummary`动作方法，如清单 24-17 所示。

***清单 24-17***. 更改`CreatePerson.cshtml`文件中表单的目标

```
@model MvcModels.Models.Person
@{
    ViewBag.Title = "CreatePerson";
    Layout = "∼/Views/Shared/_Layout.cshtml";
}
<h2>Create Person</h2>
@using(Html.BeginForm("DisplaySummary", "Home")) {
    <div>@Html.LabelFor(m => m.PersonId)@Html.EditorFor(m=>m.PersonId)</div>
    <div>@Html.LabelFor(m => m.FirstName)@Html.EditorFor(m=>m.FirstName)</div>
    <div>@Html.LabelFor(m => m.LastName)@Html.EditorFor(m=>m.LastName)</div>
    <div>@Html.LabelFor(m => m.Role)@Html.EditorFor(m=>m.Role)</div>
    <div>
        @Html.LabelFor(m => m.HomeAddress.City)
        @Html.EditorFor(m=> m.HomeAddress.City)
    </div>
    <div>
        @Html.LabelFor(m => m.HomeAddress.Country)
        @Html.EditorFor(m=> m.HomeAddress.Country)
    </div>
    <button type="submit">Submit</button>
}
```

如果你启动应用程序并导航到`/Home/CreatePerson` URL，你会看到问题所在。当你提交表单时，你为`City`和`Country`属性输入的值不会显示在`DisplaySummary`视图生成的 HTML 中。

问题在于表单中的`name`属性带有`HomeAddress`前缀，这不是模型绑定器在尝试绑定`AddressSummary`类型时所寻找的。我可以通过将`Bind`属性应用于动作方法参数来解决此问题，该属性告诉绑定器要查找哪个前缀，如清单 24-18 所示。

***清单 24-18***. 在`HomeController.cs`文件中应用`Bind`属性

```
...
public ActionResult DisplaySummary([Bind(Prefix="HomeAddress")] AddressSummary summary) {
    return View(summary);
}
...
```



语法虽然有些繁琐，但效果很实用。当填充 `AddressSummary` 对象的属性时，模型绑定器会在请求中查找 `HomeAddress.City` 和 `HomeAddress.Country` 数据值。在这个示例中，我为 `Person` 对象的属性显示了编辑器，但在提交表单数据时，却使用模型绑定器创建了 `AddressSummary` 类的实例，如图 24-7 所示。对于一个简单的问题来说，这似乎需要很长的设置过程，但绑定到不同类型对象的需求却出奇地常见，你很可能会在自己的项目中用到这种技术。

![9781430265290_Fig24-07.jpg](img/9781430265290_Fig24-07.jpg)

图 24-7 绑定到不同类型对象的属性

## 选择性绑定属性

假设 `AddressSummary` 类的 `Country` 属性特别敏感，我不希望用户能够为其指定值。我首先可以做的，就是阻止用户看到该属性，甚至阻止该属性包含在发送给浏览器的 HTML 中，这可以通过使用我在第 22 章中展示的属性来实现，或者干脆不在视图中为该属性添加编辑器。

然而，一个恶意的用户可以在提交表单数据时，简单地编辑发送给服务器的表单数据，并为他们自己选择合适的 `Country` 属性值。我真正想做的是告诉模型绑定器不要从请求中绑定 `Country` 属性的值，这可以通过在操作方法参数上使用 `Bind` 属性来实现。在清单 24-19 中，你可以看到我如何使用该属性来阻止用户在 `Home` 控制器的 `DisplaySummary` 操作方法中为 `Country` 属性提供值。

**清单 24-19** 在 `HomeController.cs` 文件中从模型绑定中排除一个属性

```
...
public ActionResult DisplaySummary(
    [Bind(Prefix="HomeAddress", Exclude="Country")]AddressSummary summary) {
    return View(summary);
}
...
```

`Bind` 属性的 `Exclude` 属性允许你从模型绑定过程中排除某些属性。你可以通过导航到 `/Home/CreatePerson` URL，输入一些数据并提交表单来查看效果。你会看到 `Country` 属性没有显示任何数据。（或者，你也可以使用 `Include` 属性来仅指定那些应该被绑定到模型中的属性；所有其他属性将被忽略。）

当 `Bind` 属性应用于操作方法参数时，它仅影响为该操作方法绑定的该类实例；所有其他操作方法将继续尝试绑定参数类型定义的所有属性。如果你想创建更广泛的效果，那么可以将 `Bind` 属性应用于模型类本身，如清单 24-20 所示，我将 `Bind` 方法应用于 `AddressSummary` 类，以便只有 `City` 属性包含在绑定过程中。

**清单 24-20** 在 `AddressSummary.cs` 文件中应用 `Bind` 属性

```
using System.Web.Mvc;

namespace MvcModels.Models {
    [Bind(Include="City")]
    public class AddressSummary {
        public string City { get; set; }
        public string Country { get; set; }
    }
}
```

![image](img/sq.jpg) **提示** 当 `Bind` 属性同时应用于模型类和操作方法参数时，只有当该属性的两次应用都没有排除某个属性时，该属性才会被包含在绑定过程中。这意味着，通过向操作方法参数应用限制较少的策略，无法覆盖应用于模型类的策略。

## 绑定到数组和集合

默认模型绑定器包含一些很好的支持，可以将请求数据绑定到数组和集合。我将在以下各节中演示这些功能，然后再向你展示如何自定义模型绑定过程。

### 绑定到数组

默认模型绑定器的一个优雅特性是它如何处理作为数组的操作方法参数。为了演示这一点，我在 `Home` 控制器中添加了一个名为 `Names` 的新方法，你可以在清单 24-21 中看到它。

**清单 24-21** 在 `HomeController.cs` 文件中添加 `Names` 操作方法

```
using System.Linq;
using System.Web.Mvc;
using MvcModels.Models;

namespace MvcModels.Controllers {
    public class HomeController : Controller {

// ... 为简洁起见，省略了其他方法和语句 ...

public ActionResult Names(string[] names) {
            names = names ?? new string[0];
            return View(names);
        }
    }
}
```

`Names` 操作方法接受一个名为 `names` 的 `string` 数组参数。模型绑定器会查找任何名为 `names` 的数据项，并创建一个包含这些值的数组。

![image](img/sq.jpg) **提示** 请注意，在此示例中，我必须在操作方法中检查参数是否为 `null`。你只能使用常量或字面值作为参数的默认值。

在清单 24-22 中，你可以看到 `/Views/Home/Names.cshtml` 视图文件，我创建它是为了展示数组绑定。

**清单 24-22** `Names.cshtml` 文件的内容

```
@model string[]
@{
    ViewBag.Title = "Names";
    Layout = "∼/Views/Shared/_Layout.cshtml";
}
<h2>Names</h2>
@if (Model.Length == 0) {
    using(Html.BeginForm()) {
        for (int i = 0; i < 3; i++) {
            <div><label>@(i + 1):</label>@Html.TextBox("names")</div>
        }
        <button type="submit">Submit</button>
    }
} else {
    foreach (string str in Model) {
        <p>@str</p>
    }
    @Html.ActionLink("Back", "Names");
}
```

此视图根据视图模型中项目的数量显示不同的内容。如果没有项目，那么我会显示一个包含三个相同输入元素的表单，如下所示：

```
...
<form action="/Home/Names" method="post">
    <div><label>1:</label><input id="names" name="names" type="text" value="" /></div>
    <div><label>2:</label><input id="names" name="names" type="text" value="" /></div>
    <div><label>3:</label><input id="names" name="names" type="text" value="" /></div>
    <button type="submit">Submit</button>
</form>
...
```

当我提交表单时，默认模型绑定器会看到操作方法需要一个 `string` 数组，并查找与参数同名的数据项。对于此示例，这意味着所有输入元素的内容被收集在一起以填充一个数组。你可以在图 24-8 中看到操作方法和视图是如何工作的。

![9781430265290_Fig24-08.jpg](img/9781430265290_Fig24-08.jpg)

图 24-8 数组的模型绑定

### 绑定到集合

我不仅可以绑定到数组，还可以使用 .NET 集合类。在清单 24-23 中，你可以看到我将 `Names` 操作方法参数的类型更改为强类型的 `List`。

**清单 24-23** 在 `HomeController.cs` 文件中使用强类型集合

```
using System.Collections.Generic;
using System.Linq;
using System.Web.Mvc;
using MvcModels.Models;

namespace MvcModels.Controllers {
    public class HomeController : Controller {

// ... 为简洁起见，省略了其他方法和语句 ...

public ActionResult Names(IList<string> names) {
            names = names ?? new List<string>();
            return View(names);
        }
    }
}
```



请注意，我使用了 `IList` 接口。我无需指定具体的实现类（当然，如果愿意，也可以指定）。在清单 24-24 中，你可以看到我如何修改了 `Names.cshtml` 视图文件，以使用新的模型类型。

**清单 24-24**. 在 `Names.cshtml` 文件中使用集合作为模型类型

```
@model IList<string>
@{
    ViewBag.Title = "Names";
    Layout = "∼/Views/Shared/_Layout.cshtml";
}
<h2>Names</h2>
@if (Model. Count == 0) {
    using(Html.BeginForm()) {
        for (int i = 0; i < 3; i++) {
            <div><label>@(i + 1):</label>@Html.TextBox("names")</div>
        }
        <button type="submit">Submit</button>
    }
} else {
    foreach (string str in Model) {
        <p>@str</p>
    }
    @Html.ActionLink("Back", "Names");
}
```

`Names` 操作的功能没有改变，但现在我可以使用集合类而不是数组。

## 绑定到自定义模型类型的集合

我还可以将单个数据属性绑定到自定义类型的数组，例如 `AddressSummary` 模型类。在清单 24-25 中，你可以看到我在 `Home` 控制器中添加了一个名为 `Address` 的新操作方法，该方法有一个强类型的集合参数，该参数依赖于一个自定义模型类。

**清单 24-25**. 在 `HomeController.cs` 文件中定义操作方法

```
using System.Collections.Generic;
using System.Linq;
using System.Web.Mvc;
using MvcModels.Models;

namespace MvcModels.Controllers {
    public class HomeController : Controller {

// ... 为简洁起见，省略了其他方法和语句 ...

public ActionResult Address(IList<AddressSummary> addresses) {
            addresses = addresses ?? new List<AddressSummary>();
            return View(addresses);
        }
    }
}
```

我为这个操作方法创建的视图是 `/Views/Home/Address.cshtml` 文件，你可以在清单 24-26 中看到它。

**清单 24-26**. `Address.cshtml` 文件的内容

```
@using MvcModels.Models
@model IList<AddressSummary>
@{
    ViewBag.Title = "Address";
    Layout = "∼/Views/Shared/_Layout.cshtml";
}
<h2>Addresses</h2>
@if (Model.Count() == 0) {
    using (Html.BeginForm()) {
        for (int i = 0; i < 3; i++) {
            <fieldset>
                <legend>Address @(i + 1)</legend>
                <div><label>City:</label>@Html.Editor("[" + i + "].City")</div>
                <div><label>Country:</label>@Html.Editor("[" + i + "].Country")</div>
            </fieldset>
        }
        <button type="submit">Submit</button>
    }
} else {
    foreach (AddressSummary str in Model) {
        <p>@str.City, @str.Country</p>
    }
    @Html.ActionLink("Back", "Address");
}
```

如果模型集合中没有项目，此视图会渲染一个表单元素。该表单由多对输入元素组成，这些元素的 `name` 属性都带有数组索引前缀，如下所示：

```
...
<fieldset>
    <legend>Address 1</legend>
    <div>
        <label>City:</label>
        <input class="text-box single-line" name="[0].City" type="text" value="" />
    </div>
    <div>
        <label>Country:</label>
        <input class="text-box single-line" name="[0].Country" type="text" value="" />
    </div>
</fieldset>
<fieldset>
    <legend>Address 2</legend>
    <div>
        <label>City:</label>
        <input class="text-box single-line" name="[1].City" type="text" value="" />
    </div>
    <div>
        <label>Country:</label>
        <input class="text-box single-line" name="[1].Country" type="text" value="" />
    </div>
</fieldset>
...
```

当表单提交时，默认模型绑定器会意识到它需要创建一个 `AddressSummary` 对象的集合，并使用 `name` 属性中的数组索引前缀来获取对象属性的值。前缀为 `[0]` 的属性用于第一个 `AddressSummary` 对象，前缀为 `[1]` 的属性用于第二个对象，依此类推。

`Address.cshtml` 视图为三个这样的索引对象定义了输入元素，并在模型集合包含项目时显示它们。在演示之前，我需要从 `AddressSummary` 模型类中移除 `Bind` 特性，如清单 24-27 所示；否则，模型绑定器将忽略 `Country` 属性。

**清单 24-27**. 从 `AddressSummary.cs` 文件中移除 `Bind` 特性

```
using System.Web.Mvc;

namespace MvcModels.Models {
    // 此特性已被注释掉
    //[Bind(Include="City")]
    public class AddressSummary {
        public string City { get; set; }
        public string Country { get; set; }
    }
}
```

你可以通过启动应用程序并导航到 `/Home/Address` URL 来了解自定义对象集合的绑定过程是如何工作的。输入一些城市和国家，然后单击“提交”按钮将表单发送到服务器。模型绑定器会查找并处理带索引的数据值，并使用它们创建 `AddressSummary` 对象的集合，然后将这些对象传递回视图并显示给你，如图 24-9 所示。

![9781430265290_Fig24-09.jpg](img/9781430265290_Fig24-09.jpg)

图 24-9. 绑定自定义对象的集合

## 手动调用模型绑定

当操作方法定义参数时，模型绑定过程会自动执行，但如果需要，我可以直接控制该过程。这可以更明确地控制模型对象的实例化方式、数据值的获取位置以及数据解析错误的处理方式。清单 24-28 演示了我如何更改 `Home` 控制器中的 `Address` 操作方法，以手动调用绑定过程。

**清单 24-28**. 在 `HomeController.cs` 文件中手动调用模型绑定过程

```
using System.Collections.Generic;
using System.Linq;
using System.Web.Mvc;
using MvcModels.Models;

namespace MvcModels.Controllers {
    public class HomeController : Controller {

// ... 为简洁起见，省略了其他方法和语句 ...

public ActionResult Address() {
            IList<AddressSummary> addresses = new List<AddressSummary>();
            UpdateModel(addresses);
            return View(addresses);
        }
    }
}
```

`UpdateModel` 方法接受一个我之前定义为参数的模型对象，并尝试使用标准绑定过程为其公共属性获取值。

当我手动调用绑定过程时，我可以将绑定过程限制为单一数据源。默认情况下，绑定器会在四个位置查找：表单数据、路由数据、查询字符串以及任何上传的文件。清单 24-29 展示了如何将绑定器限制为仅在单个位置（本例中为表单数据）搜索数据。

**清单 24-29**. 在 `HomeController.cs` 文件中将绑定器限制为仅使用表单数据

```
...
public ActionResult Address() {
    IList<AddressSummary> addresses = new List<AddressSummary>();
    UpdateModel(addresses, new FormValueProvider(ControllerContext));
    return View(addresses);
}
...
```



### 此版本的 `UpdateModel` 方法接受一个实现了 `IValueProvider` 接口的参数，该接口将成为绑定过程中数据值的唯一来源。四个默认数据位置中的每一个都由一个 `IValueProvider` 实现来表示，如表 24-3 所示。

表 24-3. 内置的 `IValueProvider` 实现

| 来源 | `IValueProvider` 实现 |
| --- | --- |
| `Request.Form` | `FormValueProvider` |
| `RouteData.Values` | `RouteDataValueProvider` |
| `Request.QueryString` | `QueryStringValueProvider` |
| `Request.Files` | `HttpFileCollectionValueProvider` |

表 24-3 中列出的每个类都接受一个 `ControllerContext` 构造函数参数，我通过 `Controller` 类定义的名为 `ControllerContext` 的属性来获取该参数，如代码清单所示。限制数据来源最常见的方法是仅查看表单值。我可以使用一个巧妙的绑定技巧，这样就不必创建 `FormValueProvider` 的实例，如清单 24-30 所示。

**清单 24-30**. 在 `HomeController.cs` 文件中限制绑定器数据源

```
...
public ActionResult Address(FormCollection formData) {
    IList<AddressSummary> addresses = new List<AddressSummary>();
    UpdateModel(addresses, formData);
    return View(addresses);
}
...
```

`FormCollection` 类实现了 `IValueProvider` 接口，如果我定义操作方法以接受此类型的参数，模型绑定器将为我提供一个对象，我可以直接将其传递给 `UpdateModel` 方法。

![image](img/sq.jpg) **提示** `UpdateModel` 方法还有其他重载版本，可以指定要搜索的前缀以及绑定过程中应包含哪些模型属性。

## 处理绑定错误

用户不可避免地会提供无法绑定到相应模型属性的值——例如，无效的日期或数值的文本。当我显式调用模型绑定时，我需要负责处理任何错误。模型绑定器通过抛出 `InvalidOperationException` 来表示绑定错误。错误的详细信息可以通过 `ModelState` 功能找到，我将在第 25 章中描述。但是，在使用 `UpdateModel` 方法时，我必须准备好捕获异常并使用 `ModelState` 向用户显示错误消息，如清单 24-31 所示。

**清单 24-31**. 在 `HomeController.cs` 文件中处理模型绑定错误

```
...
public ActionResult Address(FormCollection formData) {
    IList<AddressSummary> addresses = new List<AddressSummary>();
    try {
        UpdateModel(addresses, formData);
    } catch (InvalidOperationException ex) {
        // 向用户提供反馈
    }
    return View(addresses);
}
...
```

作为替代方法，我可以使用 `TryUpdateModel` 方法，如果模型绑定过程成功，该方法返回 `true`，如果存在错误则返回 `false`，如清单 24-32 所示。

**清单 24-32**. 在 `HomeController.cs` 文件中使用 `TryUpdateModel` 方法

```
...
public ActionResult Address(FormCollection formData) {
    IList<AddressSummary> addresses = new List<AddressSummary>();
    if (TryUpdateModel(addresses, formData)) {
        // 正常进行
    } else {
        // 向用户提供反馈
    }
    return View(addresses);
}
...
```

倾向于使用 `TryUpdateModel` 而非 `UpdateModel` 的唯一原因是你不喜欢捕获和处理异常。在模型绑定过程中，两者在功能上没有区别。

![image](img/sq.jpg) **提示** 当自动调用模型绑定时，绑定错误不会通过异常发出信号。相反，你必须通过 `ModelState.IsValid` 属性检查结果。我将在第 25 章中解释 `ModelState`。

## 自定义模型绑定系统

我已经向你展示了默认的模型绑定过程。正如你现在可能预料到的，有几种不同的方式可以自定义绑定系统。在以下各节中，我将向你展示一些示例。

### 创建自定义值提供程序

通过定义自定义值提供程序，我可以将自己的数据源添加到模型绑定过程中。值提供程序实现了 `IValueProvider` 接口，如清单 24-33 所示。

**清单 24-33**. MVC 框架中的 `IValueProvider` 接口

```
namespace System.Web.Mvc {
    public interface IValueProvider {

bool ContainsPrefix(string prefix);

ValueProviderResult GetValue(string key);
    }
}
```

模型绑定器调用 `ContainsPrefix` 方法来确定值提供程序是否可以解析给定前缀的数据。`GetValue` 方法返回给定数据键的值，如果提供程序没有任何合适的数据，则返回 `null`。

我向示例项目添加了一个 `Infrastructure` 文件夹，并创建了一个名为 `CountryValueProvider.cs` 的新类文件，我将用它来为 `Country` 属性提供值。你可以在清单 24-34 中看到此文件的内容。

**清单 24-34**. `CountryValueProvider.cs` 文件的内容

```
using System.Globalization;
using System.Web.Mvc;

namespace MvcModels.Infrastructure {
    public class CountryValueProvider : IValueProvider {

public bool ContainsPrefix(string prefix) {
            return prefix.ToLower().IndexOf("country") > -1;
        }

public ValueProviderResult GetValue(string key) {
            if (ContainsPrefix(key)) {
                return new ValueProviderResult("USA", "USA",
                    CultureInfo.InvariantCulture);
            } else {
                return null;
            }
        }
    }
}
```

此值提供程序仅响应针对 `Country` 属性值的请求，并且始终返回值 `USA`。对于所有其他请求，我返回 `null`，表示我无法提供数据。

我必须将数据值作为 `ValueProviderResult` 类返回。此类有三个构造函数参数。第一个是我想要与请求键关联的数据项。第二个参数是数据值的一个版本，可以安全地作为 HTML 页面的一部分显示。最后一个参数是与该值相关的区域性信息；我指定了 `InvariantCulture`。

要向应用程序注册值提供程序，我需要创建一个工厂类，该类将在 MVC 框架需要时创建提供程序的实例。工厂类必须派生自抽象类 `ValueProviderFactory`。在清单 24-35 中，你可以看到我添加到 `Infrastructure` 文件夹中的 `CustomValueProviderFactory.cs` 类文件的内容。

**清单 24-35**. `CustomValueProviderFactory.cs` 文件的内容

```
using System.Web.Mvc;

namespace MvcModels.Infrastructure {
    public class CustomValueProviderFactory : ValueProviderFactory {

public override IValueProvider GetValueProvider(ControllerContext
                controllerContext) {
            return new CountryValueProvider();
        }
    }
}
```

当模型绑定器想要获取绑定过程的值时，会调用 `GetValueProvider` 方法。此实现只是创建并返回一个 `CountryValueProvider` 类的实例，但你可以使用通过 `ControllerContext` 参数提供的数据，通过创建不同的值提供程序来响应不同类型的请求。



我需要将工厂类注册到应用程序中，这可以在 `Global.asax` 的 `Application_Start` 方法中完成，如清单 24-36 所示。

**清单 24-36**. 在 `Global.asax` 文件中注册值提供程序工厂

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;
using MvcModels.Infrastructure;

namespace MvcModels {

public class MvcApplication : System.Web.HttpApplication {
        protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();
            RouteConfig.RegisterRoutes(RouteTable.Routes);

ValueProviderFactories.Factories.Insert(0, new CustomValueProviderFactory());
        }
    }
}
```

我通过向静态的 `ValueProviderFactories.Factories` 集合中添加一个实例来注册工厂类。模型绑定器会按顺序检查值提供程序，这意味着如果我希望自定义工厂优先于内置提供程序，就必须使用 `Insert` 方法将其放在集合的第一个位置。

如果我希望自定义提供程序作为其他提供程序无法提供数据值时的备用方案，那么可以使用 `Add` 方法将工厂类追加到集合的末尾，如下所示：

```
...
ValueProviderFactories.Factories.Add(new CustomValueProviderFactory());
...
```

我希望自定义值提供程序在任何其他提供程序之前被使用，因此我使用了 `Insert` 方法。在测试值提供程序之前，我需要修改 `Address` 操作方法，这样模型绑定器就不会仅从表单数据中查找模型属性值。在清单 24-37 中，你可以看到我移除了对 `TryUpdateModel` 方法调用中值来源的限制。

**清单 24-37**. 移除 `HomeController.cs` 文件中模型属性值来源的限制

```
using System.Collections.Generic;
using System.Linq;
using System.Web.Mvc;
using MvcModels.Models;

namespace MvcModels.Controllers {
    public class HomeController : Controller {

// ... 为简洁起见，省略了其他方法和语句 ...

public ActionResult Address() {
            IList<AddressSummary> addresses = new List<AddressSummary>();
            UpdateModel(addresses);
            return View(addresses);
        }
    }
}
```

启动应用程序并导航到 `/Home/Address` URL，你就可以看到自定义值提供程序的工作效果。输入城市和国家数据，然后点击提交按钮。你会看到，自定义值提供程序（优先级高于内置提供程序）已被用于为模型绑定器创建的每个 `AddressSummary` 对象中的 `Country` 属性生成值，如图 Figure 24-10 所示。

![9781430265290_Fig24-10.jpg](img/9781430265290_Fig24-10.jpg)

Figure 24-10. 自定义值提供程序的效果

## 创建自定义模型绑定器

我可以为特定类型创建自定义模型绑定器，从而覆盖默认绑定器的行为。自定义模型绑定器实现了 `IModelBinder` 接口，我在本章前面已经介绍过这个接口。为了演示如何创建自定义绑定器，我在 `Infrastructure` 文件夹中添加了 `AddressSummaryBinder.cs` 类文件，其内容如清单 24-38 所示。

**清单 24-38**. `AddressSummaryBinder.cs` 文件的内容

```
using MvcModels.Models;
using System.Web.Mvc;

namespace MvcModels.Infrastructure {
    public class AddressSummaryBinder : IModelBinder {

public object BindModel(ControllerContext controllerContext,
                ModelBindingContext bindingContext) {

AddressSummary model = (AddressSummary)bindingContext.Model
                ?? new AddressSummary();
            model.City = GetValue(bindingContext, "City");
            model.Country = GetValue(bindingContext, "Country");
            return model;
        }

private string GetValue(ModelBindingContext context, string name) {
            name = (context.ModelName == "" ? "" : context.ModelName + ".") + name;

ValueProviderResult result = context.ValueProvider.GetValue(name);
            if (result == null || result.AttemptedValue == "") {
                return "<Not Specified>";
            } else {
                return (string)result.AttemptedValue;
            }
        }
    }
}
```

当 MVC 框架需要获取绑定器所支持的模型类型的实例时，它会调用 `BindModel` 方法。我稍后会展示如何注册模型绑定器，但 `AddressSummaryBinder` 类仅用于创建 `AddressSummary` 类的实例，这使得代码简单得多。（你可以创建支持多种类型的自定义绑定器，但我更倾向于每种类型对应一个绑定器。）

![image](img/sq.jpg) **提示** 我在此模型绑定器中未执行任何输入验证，这意味着我盲目地假设用户已为所有 `Person` 属性提供了有效值。我将在第 25 章中讨论验证，但目前，我想专注于基本的模型绑定过程。

`BindModel` 方法的参数包括一个 `ControllerContext` 对象（可用于获取当前请求的详细信息）和一个 `ModelBindingContext` 对象（提供所请求模型对象的详细信息，以及访问 MVC 应用程序中其余模型绑定功能的方式）。在表 24-4 中，我描述了 `ModelBindingContext` 类定义的最有用的属性。

表 24-4. `ModelBindingContext` 类定义的最有用的属性

| 属性 | 描述 |
| --- | --- |
| `Model` | 如果绑定是手动调用的，则返回传递给 `UpdateModel` 方法的模型对象 |
| `ModelName` | 返回正在绑定的模型的名称 |
| `ModelType` | 返回正在创建的模型的类型 |
| `ValueProvider` | 返回一个 `IValueProvider` 实现，可用于从请求中获取数据值 |

自定义模型绑定器很简单。当调用 `BindModel` 方法时，我会检查 `ModelBindingContext` 对象的 `Model` 属性是否已设置。如果已设置，这就是我将为其生成数据值的对象；如果没有，则创建一个新的 `AddressSummary` 类实例。我通过调用 `GetValue` 方法获取 `City` 和 `Country` 属性的值，并返回填充好的 `AddressSummary` 对象。

在 `GetValue` 方法中，我使用从 `ModelBindingContext.ValueProvider` 属性获取的 `IValueProvider` 实现来获取模型对象属性的值。

`ModelName` 属性告诉我是否需要将前缀附加到我要查找的属性名称上。你会记得，操作方法正在尝试创建 `AddressSummary` 对象的集合，这意味着各个输入元素的 name 属性值将带有 `[0]` 和 `[1]` 前缀。我在请求中查找的值将是 `[0].City`、`[0].Country` 等。最后一步，如果找不到属性的值，或者属性值为空字符串（当用户未在表单的输入元素中输入值时，会向服务器发送空字符串），我会提供一个默认值 `<Not Specified>`。

## 注册自定义模型绑定器

我必须注册自定义模型绑定器，以便 MVC 应用程序知道它可以支持哪些类型。我在 `Global.asax` 的 `Application_Start` 方法中执行此操作，如清单 24-39 所示。

**清单 24-39**. 注册自定义模型绑定器



```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;
using MvcModels.Infrastructure;
using MvcModels.Models;

namespace MvcModels {

public class MvcApplication : System.Web.HttpApplication {
        protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();
            RouteConfig.RegisterRoutes(RouteTable.Routes);

// 此语句已被注释掉
            //ValueProviderFactories.Factories.Insert(0,
            //    new CustomValueProviderFactory());

ModelBinders.Binders.Add(typeof(AddressSummary), new AddressSummaryBinder());
        }
    }
}
```

我通过 `ModelBinders.Binders.Add` 方法注册了绑定器，传入绑定器支持的类型以及绑定器类的实例。请注意，我已移除了注册自定义值提供程序的语句。你可以通过启动应用程序、导航至 `/Home/Address` URL 并仅填写部分表单元素来测试自定义模型绑定器。提交表单时，自定义模型绑定器会为你未输入值的所有属性使用 `<Not Specified>`，如图 24-11 所示。

![9781430265290_Fig24-11.jpg](img/9781430265290_Fig24-11.jpg)

图 24-11. 使用自定义模型绑定器的效果

## 使用特性注册模型绑定器

你还可以通过使用 `ModelBinder` 特性装饰模型类来注册自定义模型绑定器，这意味着你无需使用 `Global.asax` 文件。在清单 24-40 中，你可以看到我如何将 `AddressSummaryBinder` 指定为 `AddressSummary` 类的绑定器。

**清单 24-40**. 在 `AddressSummary.cs` 文件中使用 `ModelBinder` 特性

```csharp
using System.Web.Mvc;
using MvcModels.Infrastructure;

namespace MvcModels.Models {

[ModelBinder(typeof(AddressSummaryBinder))]
    public class AddressSummary {
        public string City { get; set; }
        public string Country { get; set; }
    }
}
```

## 本章小结

在本章中，我向你介绍了模型绑定过程的工作原理，展示了默认模型绑定器的运作方式以及该过程可被自定义的不同方式。许多 MVC 框架应用程序仅需默认模型绑定器即可，它能很好地处理辅助方法生成的 HTML。但对于更高级的应用程序，使用能以更高效或更特定方式创建模型对象的自定义绑定器会非常有用。在下一章中，我将向你展示如何验证模型对象，以及在接收到无效数据时如何向用户呈现有意义的错误信息。

