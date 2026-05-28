# 总结

在本章中，我描述了那些与 HTML 表单无关的内置标签助手。这些标签助手有助于管理对 JavaScript 文件和 CSS 样式表的访问，为锚点元素创建 URL，对图像执行缓存破坏，缓存数据以及转换应用程序相对 URL。在下一章中，我将介绍模型绑定系统，该系统用于处理 HTTP 请求中的数据，以便在 MVC 应用程序中轻松使用。

## 26. 模型绑定

模型绑定是使用 HTTP 请求中的数据创建 .NET 对象的过程，以便为操作方法提供它们所需的参数。在本章中，我将描述模型绑定系统的工作方式；展示它如何绑定简单类型、复杂类型和集合；并演示如何控制该过程以指定请求的哪一部分提供你的操作方法所需的数据值。表 26-1 将模型绑定置于上下文中。

**表 26-1.** 模型绑定的上下文

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | 模型绑定是使用从 HTTP 请求中获取的数据值创建操作方法所需参数对象的过程。 |
| 它为什么有用？ | 模型绑定允许操作方法使用 C# 类型声明参数，并自动从请求中接收数据，而无需直接检查、解析和处理数据。 |
| 如何使用？ | 在其最简单的形式中，操作方法声明参数，其名称用于从 HTTP 请求中检索数据值。通过将属性应用于操作方法参数，可以配置用于获取数据的请求部分。 |
| 是否有任何陷阱或限制？ | 主要的陷阱是从请求的错误部分获取数据。我将在“理解模型绑定”部分解释请求如何搜索数据，并且可以使用我在“指定模型绑定源”部分中描述的属性显式指定搜索位置。 |
| 是否有替代方案？ | 操作方法根本不必声明参数，可以使用我在第 17 章中描述的上下文对象直接从 HTTP 请求获取数据。然而，这会导致代码更复杂，难以阅读和维护。 |
| 自 MVC 5 以来是否有变化？ | 模型绑定功能已为 ASP.NET Core MVC 重写，但其工作方式与先前版本相同。最显著的变化是 `Bind` 属性不能再用于从绑定过程中排除模型属性，现在使用 `BindNever` 属性来完成。有关详细信息，请参阅“选择性绑定属性”部分。 |

**表 26-2.** 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 绑定到简单类型或集合 | 向操作方法添加参数 | 1–11, 24–30 |
| 绑定到复杂类型 | 确保视图生成的 HTML 结构良好 | 12-20 |
| 选择性绑定属性 | 使用 `Bind` 属性指定数据值的名称，或使用 `BindNever` 属性从绑定过程中排除模型属性 | 21-23 |
| 指定数据绑定值的来源 | 将标识绑定值来源的属性应用于操作方法参数或模型属性 | 31-39 |

## 准备示例项目

对于本章，我使用 ASP.NET Core Web 应用程序（.NET Core）模板创建了一个名为 `MvcModels` 的新空项目。我将所需的 NuGet 包添加到 `project.json` 文件的 `dependencies` 部分，并在 `tools` 部分设置了 Razor 工具，如清单 26-1 所示。我删除了本章不需要的部分。

```
{
"dependencies": {
"Microsoft.NETCore.App": {
"version": "1.0.0",
"type": "platform"
},
"Microsoft.AspNetCore.Diagnostics": "1.0.0",
"Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
"Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
"Microsoft.Extensions.Logging.Console": "1.0.0",
"Microsoft.AspNetCore.Mvc": "1.0.0",
"Microsoft.AspNetCore.StaticFiles": "1.0.0",
"Microsoft.AspNetCore.Razor.Tools": {
"version": "1.0.0-preview2-final",
"type": "build"
}
},
"tools": {
"Microsoft.AspNetCore.Razor.Tools": "1.0.0-preview2-final",
"Microsoft.AspNetCore.Server.IISIntegration.Tools": "1.0.0-preview2-final"
},
"frameworks": {
"netcoreapp1.0": {
"imports": ["dotnet5.6","portable-net45+win8"]
}
},
"buildOptions": {
"emitEntryPoint": true, "preserveCompilationContext": true
},
"runtimeOptions": {
"configProperties": { "System.GC.Server": true }
}
}
```

清单 26-1. 在 `project.json` 文件中添加包

### 创建模型和仓库

我创建了 `Models` 文件夹并添加了一个名为 `Person.cs` 的类文件，用于定义清单 26-2 中所示的类和枚举。

```csharp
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

清单 26-2. `Models` 文件夹中 `Person.cs` 文件的内容

接下来，我在 `Models` 文件夹中添加了一个名为 `Repository.cs` 的类文件，并定义了清单 26-3 中所示的接口和实现类。

```csharp
using System.Collections.Generic;
namespace MvcModels.Models {
public interface IRepository {
IEnumerable People { get; }
Person this[int id] { get; set; }
}
public class MemoryRepository : IRepository {
private Dictionary people
= new Dictionary {
[1] = new Person {PersonId = 1, FirstName = "Bob",
LastName = "Smith", Role = Role.Admin},
[2] = new Person {PersonId = 2, FirstName = "Anne",
LastName = "Douglas", Role = Role.User},
[3] = new Person {PersonId = 3, FirstName = "Joe",
LastName = "Able", Role = Role.User},
[4] = new Person {PersonId = 4, FirstName = "Mary",
LastName = "Peters", Role = Role.Guest}
};
public IEnumerable People => people.Values;
public Person this[int id] {
get {
return people.ContainsKey(id) ? people[id] : null;
}
set {
people[id] = value;
}
}
}
}
```

清单 26-3. `Models` 文件夹中 `Repository.cs` 文件的内容

`IRepository` 接口定义了一个 `People` 属性，用于检索模型中的所有对象，以及一个索引器，用于检索或存储单个 `Person` 对象。`MemoryRepository` 类使用一个包含一些默认内容的字典来实现该接口。该存储库实现不是持久化的，因此当应用程序停止或重新启动时，其状态将恢复为默认内容。

### 创建控制器和视图

我创建了 `Controllers` 文件夹，添加了一个名为 `HomeController.cs` 的类文件，并用它来定义清单 26-4 中所示的控制器。该控制器依赖依赖注入来接收一个存储库，并在 `Index` 方法中使用该存储库，根据 `PersonId` 属性的值从存储库中选择一个 `Person` 对象。

```csharp
using Microsoft.AspNetCore.Mvc;
using MvcModels.Models;
namespace MvcModels.Controllers {
public class HomeController : Controller {
private IRepository repository;
public HomeController(IRepository repo) {
repository = repo;
}
public ViewResult Index(int id) => View(repository[id]);
}
}
```

清单 26-4. `Controllers` 文件夹中 `HomeController.cs` 文件的内容

为了给操作方法提供一个视图，我创建了 `Views/Home` 文件夹，并添加了一个名为 `Index.cshtml` 的 Razor 文件，其标记如清单 26-5 所示，该文件以表格形式呈现了模型对象的一些属性。

```html
@model Person
@{ Layout = "_Layout"; }
<h2>Person</h2>
<table>
<tr><th>PersonId:</th><td>@Model.PersonId</td></tr>
<tr><th>First Name:</th><td>@Model.FirstName</td></tr>
<tr><th>Last Name:</th><td>@Model.LastName</td></tr>
<tr><th>Role:</th><td>@Model.Role</td></tr>
</table>
```

清单 26-5. `Views/Home` 文件夹中 `Index.cshtml` 文件的内容

`Index.cshtml` 视图依赖于一个共享布局。我创建了 `Views/Shared` 文件夹，并向其中添加了一个名为 `_Layout.cshtml` 的布局，其内容见清单 26-6。

```html
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.Title</title>
    <link href="~/lib/bootstrap/dist/css/bootstrap.min.css" rel="stylesheet" />
</head>
<body>
    @RenderSection("scripts", false)
    @RenderBody()
</body>
</html>
```

清单 26-6. `Views/Shared` 文件夹中 `_Layout.cshtml` 文件的内容

该布局包含一个用于 Bootstrap 样式表的 `link` 元素，并呈现视图的内容。还有一个可选的 `scripts` 节，我将在本章后面用到它。为了简化本章中使用的视图，我将包含模型类的命名空间添加到了 `Views` 文件夹中的 `_ViewImports.cshtml` 文件中，如清单 26-7 所示。

```csharp
@using MvcModels.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

清单 26-7. 在 `_ViewImports.cshtml` 文件中导入命名空间

这些视图依赖于 Bootstrap CSS 框架，我通过使用 Bower 配置文件项模板在项目的根文件夹中创建 `bower.json` 文件，并添加清单 26-8 中所示的包，将其添加到项目中。

```json
{
"name": "asp.net",
"private": true,
"dependencies": {
"bootstrap": "3.3.6"
}
}
```

清单 26-8. 在 `bower.json` 文件中添加包

## 配置应用程序

清单 26-9 显示了 `Startup` 类，它配置了 NuGet 包提供的功能以及存储库服务。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using MvcModels.Models;
namespace MvcModels {
public class Startup {
public void ConfigureServices(IServiceCollection services) {
services.AddSingleton<IRepository, MemoryRepository>();
services.AddMvc();
}
public void Configure(IApplicationBuilder app) {
app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvc(routes => {
routes.MapRoute(
name: "default",
template: "{controller=Home}/{action=Index}/{id?}");
});
}
}
}
```

清单 26-9. `Startup.cs` 文件的内容

启动应用程序并请求 `/Home/Index/1` URL，将产生如图 26-1 所示的结果。（默认 URL 目前会产生错误。）

![A338050_6_En_26_Fig1_HTML.jpg](img/A338050_6_En_26_Fig1_HTML.jpg)

图 26-1. 运行示例应用程序

## 理解模型绑定

模型绑定是 HTTP 请求与 C# 操作方法之间的一座优雅桥梁。大多数 MVC 应用程序都在一定程度上依赖模型绑定，包括我在上一节中创建的简单示例应用程序。

在上一节测试示例应用程序时，就使用了模型绑定。我请求的 URL 包含了我想要查看的 `Person` 对象的 `PersonId` 属性的值，如下所示：

```
/Home/Index/1
```

MVC 翻译了 URL 的那一部分，并在调用 `Home` 控制器类中的 `Index` 方法来处理请求时，将其用作参数。

```csharp
...
public ViewResult Index(int id) => View(repository[id]);
...
```

为了能够调用 `Index` 方法，MVC 需要为 `id` 参数提供一个值，而提供该值正是模型绑定系统的职责，该系统负责提供可用于调用操作方法的数据值。

模型绑定系统依赖于模型绑定器，这些组件负责从请求或应用程序的某一部分提供数据值。默认的模型绑定器会在以下三个位置查找数据值：

*   表单数据值

*   路由变量

*   查询字符串

每个数据源都会按顺序被检查，直到找到参数的值。示例应用程序中没有表单数据，因此在那里找不到任何值。但是，在我用于清单 26-9 的应用程序配置中，有一个名为 `id` 的路由段，这使得模型绑定系统能够为 MVC 提供一个可用于调用 `Index` 方法的值。在找到合适的数据值后，搜索就会停止，这意味着不会在查询字符串中搜索数据值。

**提示**

在“指定模型绑定源”一节中，我解释了如何使用属性来指定模型绑定数据的来源。这允许你指定数据值从例如查询字符串中获取，即使表单或路由数据中也存在合适的数据。

了解数据值的查找顺序很重要，因为一个请求可能包含多个值，例如以下 URL：

```
/Home/Index/3?id=1
```

路由系统将处理该请求，并将 URL 模板中的 `id` 段匹配为值 `3`，而查询字符串包含一个值为 `1` 的 `id`。由于在查询字符串之前会先搜索路由数据，因此 `Index` 操作方法将接收到值 `3`，而查询字符串的值将被忽略。

另一方面，如果你请求一个没有 `id` 段的 URL，那么将检查查询字符串，这意味着像下面这样的 URL 也将允许模型绑定系统为 `id` 参数提供一个值，以便 MVC 能够调用 `Index` 方法：

```
/Home/Index?id=1
```

你可以在图 26-2 中看到这两个 URL 的效果。

![A338050_6_En_26_Fig2_HTML.jpg](img/A338050_6_En_26_Fig2_HTML.jpg)

图 26-2. 模型绑定数据源排序的效果

## 理解默认绑定值

模型绑定是一个尽力而为的功能，这意味着 MVC 将使用模型绑定来尝试获取调用操作方法所需的值，但即使无法提供数据值，它仍然会调用该方法。这可能会导致一些意外行为。例如，请求 URL`/Home/Index`会产生图 26-3 所示的异常。

![A338050_6_En_26_Fig3_HTML.jpg](img/A338050_6_En_26_Fig3_HTML.jpg)

图 26-3. 处理模型属性时出错

此异常并非由模型绑定系统报告。相反，它发生在处理`Index`操作方法选择的`Index`视图时。为了调用`Index`方法，MVC 必须为`id`参数提供一个值，因此它要求每个模型绑定器检查其负责的请求部分并提供一个值。

示例中没有表单数据，没有`id`路由段的值，URL 中也没有查询字符串，这意味着模型绑定系统无法提供数据值。MVC 必须为`id`参数提供某个值才能调用`Index`方法，因此它使用默认值并寄希望于一切顺利。对于`int`参数，默认值是`0`，这导致了异常。`Index`方法的定义使用`id`参数的值从存储库中检索模型对象。

```
...
public ViewResult Index(int id) => View(repository[id]);
...
```

当 MVC 使用默认值时，操作方法尝试检索`id`为`0`的数据模型对象。没有这样的对象，存储库返回`null`，然后将其传递给控制器的`View`方法，以向`Index.cshtml`视图提供视图模型数据。当`Index.cshtml`文件中的 Razor 表达式尝试访问视图模型对象的属性时，它们会导致图 26-3 中所示的`NullReferenceException`。

这意味着必须编写操作方法以应对模型绑定系统提供的默认值，这可以通过几种方式实现。你可以向路由 URL 模式添加默认值（如第 15 章所述），为操作方法参数分配默认值，或者确保操作方法不会在其响应中传递错误的数据值。最佳方法取决于操作方法正在执行的操作；在清单 26-10 中，我采用了最后一种方法，即修改操作方法，以确保即使`id`参数不对应于数据模型中的对象，也始终将`Person`对象传递给`View`方法。

```
using Microsoft.AspNetCore.Mvc;
using MvcModels.Models;
using System.Linq;
namespace MvcModels.Controllers {
public class HomeController : Controller {
private IRepository repository;
public HomeController(IRepository repo) {
repository = repo;
}
public ViewResult Index(int id) =>
View(repository[id] ?? repository.People.First());
}
}
```

清单 26-10. 在 HomeController.cs 文件中防范默认模型绑定值

该操作方法使用 LINQ 和空合并运算符，在`id`参数的值未检索到对象时，返回存储库中的第一个对象。

## 绑定简单类型

当存在合适的数据值时，必须将其转换为 C#值，以便用于调用操作方法。简单类型是源自请求中单个数据项的值，可以从字符串解析。这包括数值、布尔值、日期，当然还有`string`值。

`Index`操作方法的`id`参数是一个`int`，因此模型绑定过程通过将`id`段变量解析为`int`值来为 MVC 提供一个值。

如果请求值无法转换（例如，如果我为需要`int`值的参数提供了值`apple`），那么模型绑定过程将无法为应用程序提供值，并将使用默认值。

这带来了一个问题，因为这意味着有两种情况操作方法会收到默认值零。第一种是请求包含无法解析为参数类型的值，例如 URL`/Home/Index/Apple`。第二种是请求确实包含一个可以解析的值，并且该值恰好是 0，例如 URL`/Home/Index/0`。

大多数应用程序需要能够区分这些情况，最简单的方法是使用可为空的类型作为操作方法参数，如清单 26-11 所示。

```
using Microsoft.AspNetCore.Mvc;
using MvcModels.Models;
namespace MvcModels.Controllers {
public class HomeController : Controller {
private IRepository repository;
public HomeController(IRepository repo) {
repository = repo;
}
public IActionResult Index(int? id) {
Person person;
if (id.HasValue && (person = repository[id.Value]) != null) {
return View(person);
} else {
return NotFound();
}
}
}
}
```

清单 26-11. 在 HomeController.cs 文件中使用可为空类型

可为空类型的默认值是`null`，这使我能够区分请求不包含可解析为`int`的值和请求包含可解析的值但该`int`值恰好为零这两种情况。此示例中`Index`方法的实现使用`NotFound`方法，在可为空参数没有值或该值不对应于模型中的对象时返回 404 错误，这比简单地希望模型中的第一个对象合适（这是我在上一节中采用的方法）更健壮。

## 绑定复杂类型

当操作方法参数是复杂类型（即无法从单个字符串值解析的任何类型）时，模型绑定过程会使用反射获取目标类型公共属性的集合，并依次对每个属性执行绑定过程。为了演示其工作原理，我在`Home`控制器中添加了两个操作方法，如清单 26-12 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using MvcModels.Models;
namespace MvcModels.Controllers {
public class HomeController : Controller {
private IRepository repository;
public HomeController(IRepository repo) {
repository = repo;
}
public IActionResult Index(int? id) {
Person person;
if (id.HasValue && (person = repository[id.Value]) != null) {
return View(person);
} else {
return NotFound();
}
}
public ViewResult Create() => View(new Person());
[HttpPost]
public ViewResult Create(Person model) => View("Index", model);
}
}
```

不带参数的`Create`方法会创建一个新的`Person`对象，并将其传递给`View`方法，这会导致选择与该操作关联的默认视图。我在`Views/Home`文件夹中添加了一个名为`Create.cshtml`的视图文件，并添加了清单 26-13 所示的标记。

```html
@model Person
@{
ViewBag.Title = "Create Person";
Layout = "_Layout";
}

Submit
```

该视图包含一个表单，允许为`Person`对象的某些属性提供值，并包含一个`form`元素，该元素将数据回发到`Home`控制器中带有`HttpPost`属性的`Create`方法版本。

接收表单数据的操作方法使用`/Views/Home/Index.cshtml`视图来显示数据。您可以通过启动应用程序、导航到`/Home/Create`、填写表单并单击“提交”按钮来查看其工作原理，如图 26-4 所示。

![A338050_6_En_26_Fig4_HTML.jpg](img/A338050_6_En_26_Fig4_HTML.jpg)

当表单数据发送到服务器时，模型绑定过程发现操作方法需要一个复杂类型：一个`Person`对象。系统会检查`Person`类以发现其公共属性。对于每个简单属性类型，模型绑定器会尝试定位一个请求值，就像上一个示例中所做的那样。

例如，模型绑定器找到`PersonId`属性，并在与上一节中搜索`id`值相同的位置查找`PersonId`值。由于表单数据包含一个合适的值（通过`input`元素上的`asp-for`标签助手设置），因此将使用该值。

如果某个属性需要另一个复杂类型，则会对新类型重复该过程。获取公共属性集合，然后绑定器尝试为所有属性查找值。区别在于属性名称是嵌套的。例如，`Person`类的`HomeAddress`属性是`Address`类型，如下所示：

```csharp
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

在查找`Line1`属性的值时，模型绑定器会查找`HomeAddress.Line1`的值，就像模型对象中的属性名称与嵌套模型类型中的属性名称组合在一起一样。

## 创建易于绑定的 HTML

使用前缀意味着视图必须包含模型绑定器要查找的信息。使用标签助手可以轻松实现这一点，它会自动将所需的前缀添加到其转换的元素中。在清单 26-14 中，我扩展了表单以包含地址数据。

```html
@model Person
@{
    ViewBag.Title = "Create Person";
    Layout = "_Layout";
}
<form asp-action="Create" method="post">
    <div class="form-group">
        <label asp-for="FirstName"></label>
        <input asp-for="FirstName" class="form-control" />
    </div>
    <div class="form-group">
        <label asp-for="LastName"></label>
        <input asp-for="LastName" class="form-control" />
    </div>
    <div class="form-group">
        <label asp-for="HomeAddress.City"></label>
        <input asp-for="HomeAddress.City" class="form-control" />
    </div>
    <div class="form-group">
        <label asp-for="HomeAddress.Country"></label>
        <input asp-for="HomeAddress.Country" class="form-control" />
    </div>
    <button type="submit" class="btn btn-primary">Submit</button>
</form>
```

使用标签助手时，嵌套属性名称使用 C#约定指定，因此外部和嵌套属性名称用句点分隔：`HomeAddress.Country`。如果您运行应用程序，请求`/Home/Create` URL，并检查发送到浏览器的 HTML，您会看到某些属性使用了不同的约定。

```html
<input name="HomeAddress.City" ... />
<label for="HomeAddress_City">City</label>
<input id="HomeAddress_City" ... />
```

`input`元素上的`name`属性遵循 C#风格，但`label`元素上的`for`属性和`input`元素上的`id`属性使用下划线分隔属性名称。如果您更喜欢在没有标签助手的情况下定义 HTML 元素，则应确保使用相同的命名方案。

作为此功能的结果，我无需采取任何特殊操作来确保模型绑定器能够为`HomeAddress`属性创建`Address`对象。我可以通过编辑`Index.cshtml`视图来演示这一点，以便在从表单提交时显示`HomeAddress`属性，如清单 26-15 所示。

```html
@model Person
@{ Layout = "_Layout"; }
<h2>Person</h2>
<div class="p-2">
    <div>PersonId: @Model.PersonId</div>
    <div>First Name: @Model.FirstName</div>
    <div>Last Name: @Model.LastName</div>
    <div>Role: @Model.Role</div>
    <div>City: @Model.HomeAddress?.City</div>
    <div>Country: @Model.HomeAddress?.Country</div>
</div>
```

如果您启动应用程序并导航到`/Home/Create` URL，您可以输入`City`和`Country`属性的值，并通过提交表单来检查它们是否已绑定到模型对象，如图 26-5 所示。

![A338050_6_En_26_Fig5_HTML.jpg](img/A338050_6_En_26_Fig5_HTML.jpg)

## 指定自定义前缀

有时，您生成的 HTML 与一种类型的对象相关，但您希望将其绑定到另一种类型的对象。这意味着视图中包含的前缀将与模型绑定器期望的结构不匹配，并且您的数据将无法正确处理。为了演示此问题，我在`Models`文件夹中添加了一个名为`AddressSummary.cs`的文件，并使用它来定义清单 26-16 中所示的类。

```csharp
namespace MvcModels.Models {
    public class AddressSummary {
        public string City { get; set; }
        public string Country { get; set; }
    }
}
```

我在`Home`控制器中添加了一个新的操作方法，该方法使用`AddressSummary`类，如清单 26-17 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using MvcModels.Models;
namespace MvcModels.Controllers {
    public class HomeController : Controller {
        private IRepository repository;
        public HomeController(IRepository repo) {
            repository = repo;
        }
        public IActionResult Index(int? id) {
            Person person;
            if (id.HasValue && (person = repository[id.Value]) != null) {
                return View(person);
            } else {
                return NotFound();
            }
        }
        public ViewResult Create() => View(new Person());
        [HttpPost]
        public ViewResult Create(Person model) => View("Index", model);
        public ViewResult DisplaySummary(AddressSummary summary) => View(summary);
    }
}
```

新的操作方法名为`DisplaySummary`。它有一个`AddressSummary`参数，并将该参数传递给`View`方法，以便默认视图能够显示它。我在`/Views/Home`文件夹中创建了`DisplaySummary.cshtml`文件，并添加了清单 26-18 所示的标记。

```html
@model AddressSummary
@{
    ViewBag.Title = "DisplaySummary";
    Layout = "_Layout";
}
<h2>地址</h2>
<div class="p-2">
    <div>城市：@Model.City</div>
    <div>国家：@Model.Country</div>
</div>
```

该视图显示了`AddressSummary`类定义的两个属性的值。为了演示绑定到不同模型类型时前缀带来的问题，我修改了`Create.cshtml`视图中的`form`元素，使其将数据发送到`DisplaySummary`操作，如清单 26-19 所示。

```html
@model Person
@{
    ViewBag.Title = "Create Person";
    Layout = "_Layout";
}
<form asp-action="DisplaySummary" method="post">
    <!-- 表单内容保持不变 -->
</form>
```

你可以通过启动应用程序并导航到`/Home/Create` URL 来查看效果。提交表单时，你为`City`和`Country`属性输入的值不会显示在`DisplaySummary`视图生成的 HTML 中。

问题在于表单中的`name`属性带有`HomeAddress`前缀，而模型绑定器在尝试绑定`AddressSummary`类型时，并不会查找这个前缀。

为了解决这个问题，可以将`Bind`属性应用于操作方法参数，该属性指定了模型绑定期间应使用的前缀，如清单 26-20 所示。

# 模型绑定与属性选择

## 选择性绑定属性

假设 `AddressSummary` 类的 `Country` 属性特别敏感，用户不应能够为其指定值。我首先要做的是确保应用程序的视图中不包含任何引用该属性的 HTML 元素，从而阻止用户看到或编辑该属性。

然而，恶意用户可以在提交表单数据时简单地编辑发送到服务器的表单数据，并为他们自己选择合适的 `Country` 属性值。我真正想做的是告诉模型绑定器不要从请求中绑定 `Country` 属性的值，这可以通过在操作方法参数上配置 `Bind` 属性来实现，仅指定我想要绑定的属性名称，如清单 26-21 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using MvcModels.Models;
namespace MvcModels.Controllers {
public class HomeController : Controller {
private IRepository repository;
public HomeController(IRepository repo) {
repository = repo;
}
public IActionResult Index(int? id) {
Person person;
if (id.HasValue && (person = repository[id.Value]) != null) {
return View(person);
} else {
return NotFound();
}
}
public ViewResult Create() => View(new Person());
[HttpPost]
public ViewResult Create(Person model) => View("Index", model);
public ViewResult DisplaySummary(
[Bind(nameof(AddressSummary.City), Prefix = nameof(Person.HomeAddress))]
AddressSummary summary) => View(summary);
}
}
```

清单 26-21. 在 `HomeController.cs` 文件中指定用于模型绑定的属性

`Bind` 属性的第一个参数是一个逗号分隔的列表，列出了应包含在模型绑定过程中的属性名称。在清单中，我指定了 `City` 属性应包含在过程中，而由于 `Country` 属性未被列出，这意味着它将被排除在外。

如果你运行应用程序，请求 `/Home/Create` URL，填写并提交表单，你将看到 `Country` 属性没有显示任何值，即使浏览器作为 HTTP `POST` 请求的一部分发送了该值，如图 26-7 所示。

![A338050_6_En_26_Fig7_HTML.jpg](img/A338050_6_En_26_Fig7_HTML.jpg)

图 26-7. 从模型绑定过程中排除属性

当 `Bind` 属性应用于操作方法参数时，它仅影响为该操作方法绑定的该类实例；所有其他操作方法将继续尝试绑定参数类型定义的所有属性。如果你想产生更广泛的影响，则可以将 `Bind` 属性应用于模型类本身，如清单 26-22 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
namespace MvcModels.Models {
[Bind(nameof(City))]
public class AddressSummary {
public string City { get; set; }
public string Country { get; set; }
}
}
```

清单 26-22. 在 `AddressSummary.cs` 文件中应用 `Bind` 属性

你也可以通过使用 `BindNever` 属性显式排除属性，如清单 26-23 所示，但这确实意味着添加到模型类的新属性将被包含在模型绑定过程中，除非你记得为它们应用该属性。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.ModelBinding;
namespace MvcModels.Models {
public class AddressSummary {
public string City { get; set; }
[BindNever]
public string Country { get; set; }
}
}
```

清单 26-23. 在 `AddressSummary.cs` 文件中应用 `BindNever` 属性

### 提示

还有一个 `BindRequired` 属性，它告诉模型绑定过程，请求必须包含某个属性的值。如果请求没有所需的值，则会产生模型验证错误，如第 27 章所述。