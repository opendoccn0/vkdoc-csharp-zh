# 26. 模型绑定

模型绑定是利用 HTTP 请求中的数据创建 .NET 对象的过程，旨在为 action 方法提供其所需的参数。在本章中，我将描述模型绑定系统的工作方式；展示它如何绑定简单类型、复杂类型和集合；并演示如何控制该过程，以指定请求的哪一部分为你的 action 方法提供数据值。表 26-1 将模型绑定置于上下文中。

**表 26-1.** 模型绑定上下文

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | 模型绑定是利用从 HTTP 请求中获取的数据值，创建 action 方法所需参数对象的过程。 |
| 它为什么有用？ | 模型绑定允许 action 方法使用 C# 类型声明参数，并自动从请求中接收数据，而无需直接检查、解析和处理数据。 |
| 如何使用它？ | 在最简单的形式中，action 方法声明参数，其名称用于从 HTTP 请求中检索数据值。可以通过向 action 方法参数应用特性来配置用于获取数据的请求部分。 |
| 是否有任何陷阱或限制？ | 主要的陷阱是从请求的错误部分获取数据。我将在“理解模型绑定”部分解释请求如何被搜索数据，并且可以使用我在“指定模型绑定源”部分描述的特性来显式指定搜索位置。 |
| 是否有替代方案？ | Action 方法可以完全不声明参数，而使用我在第 17 章中描述的上下文对象直接从 HTTP 请求中获取数据。然而，这会导致代码更复杂，难以阅读和维护。 |

表 26-2 总结了本章内容。

**表 26-2.** 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 绑定到简单类型或集合 | 向 action 方法添加参数 | 1–10, 23–29 |
| 绑定到复杂类型 | 确保视图生成的 HTML 结构良好 | 11–19 |
| 选择性绑定属性 | 使用 `Bind` 特性指定数据值的名称，或使用 `BindNever` 特性将模型属性排除在绑定过程之外 | 20–22 |
| 指定数据绑定值的来源 | 向 action 方法参数或模型属性应用一个特性，该特性标识绑定值的来源 | 30–38 |

### 准备示例项目

对于本章，我使用了 ASP.NET Core Web 应用程序 (.NET Core) 模板创建了一个名为 `MvcModels` 的新空项目。

### 创建模型和仓库

我创建了 `Models` 文件夹，并添加了一个名为 `Person.cs` 的类文件，用于定义清单 26-1 中所示的类和枚举。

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

清单 26-1. `Models` 文件夹中 `Person.cs` 文件的内容

接下来，我在 `Models` 文件夹中添加了一个名为 `Repository.cs` 的类文件，并定义了清单 26-2 中所示的接口和实现类。

```csharp
using System.Collections.Generic;
namespace MvcModels.Models {
public interface IRepository {
IEnumerable<Person> People { get; }
Person this[int id] { get; set; }
}
public class MemoryRepository : IRepository {
private Dictionary<int, Person> people
= new Dictionary<int, Person> {
[1] = new Person {PersonId = 1, FirstName = "Bob",
LastName = "Smith", Role = Role.Admin},
[2] = new Person {PersonId = 2, FirstName = "Anne",
LastName = "Douglas", Role = Role.User},
[3] = new Person {PersonId = 3, FirstName = "Joe",
LastName = "Able", Role = Role.User},
[4] = new Person {PersonId = 4, FirstName = "Mary",
LastName = "Peters", Role = Role.Guest}
};
public IEnumerable<Person> People => people.Values;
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

清单 26-2. `Models` 文件夹中 `Repository.cs` 文件的内容

`IRepository` 接口定义了一个 `People` 属性用于检索模型中的所有对象，以及一个索引器用于检索或存储单个 `Person` 对象。`MemoryRepository` 类使用一个包含一些默认内容的字典来实现该接口。该仓库实现不是持久化的，因此当应用程序停止或重启时，其状态将恢复为默认内容。

### 创建控制器和视图

我创建了 `Controllers` 文件夹，添加了一个名为 `HomeController.cs` 的类文件，并用它来定义清单 26-3 中所示的控制器。该控制器依赖依赖注入来接收一个仓库，并在 `Index` 方法中使用该仓库，通过 `PersonId` 属性的值从仓库中选择一个 `Person` 对象。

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

清单 26-3. `Controllers` 文件夹中 `HomeController.cs` 文件的内容

为了给 action 方法提供一个视图，我创建了 `Views/Home` 文件夹，并添加了一个名为 `Index.cshtml` 的 Razor 文件，其标记如清单 26-4 所示，该文件在一个表格中展示了模型对象的一些属性。

```html
@model Person
@{ Layout = "_Layout"; }
<table>
<tr><th>PersonId:</th><td>@Model.PersonId</td></tr>
<tr><th>First Name:</th><td>@Model.FirstName</td></tr>
<tr><th>Last Name:</th><td>@Model.LastName</td></tr>
<tr><th>Role:</th><td>@Model.Role</td></tr>
</table>
```

清单 26-4. `Views/Home` 文件夹中 `Index.cshtml` 文件的内容

`Index.cshtml` 视图依赖于一个共享布局。我创建了 `Views/Shared` 文件夹，并向其中添加了一个名为 `_Layout.cshtml` 的布局，其内容见清单 26-5。

```html
<!DOCTYPE html>
<html>
<head>
<title>@ViewBag.Title</title>
</head>
<body>
@RenderSection("scripts", false)
@RenderBody()
</body>
</html>
```

清单 26-5. `Views/Shared` 文件夹中 `_Layout.cshtml` 文件的内容

布局包含一个用于 Bootstrap 样式表的`link`元素，并渲染视图的内容。还有一个可选的`scripts`部分，我将在本章后面使用。为了简化本章使用的视图，我将包含模型类的命名空间添加到了`Views`文件夹中的`_ViewImports.cshtml`文件中，如清单 26-6 所示。

```
@using MvcModels.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
清单 26-6. 在 Views 文件夹的 _ViewImports.cshtml 文件中导入命名空间
```

视图依赖于 Bootstrap CSS 框架，我通过使用 Bower 配置文件项模板创建项目根文件夹中的`bower.json`文件，并添加清单 26-7 所示的包，将其添加到项目中。

```
{
"name": "asp.net",
"private": true,
"dependencies": {
"bootstrap": "4.0.0-alpha.6"
}
}
清单 26-7. 在 MvcModels 文件夹的 bower.json 文件中添加包
```

## 配置应用程序

为了完成示例应用程序的初始设置，我在`Startup`类中启用了 MVC 框架和其他对开发有用的中间件，如清单 26-8 所示。我还为仓库创建了一个服务，以便控制器能够访问数据模型。

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using MvcModels.Models;
namespace MvcModels {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddSingleton();
            services.AddMvc();
        }
        public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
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
清单 26-8. MvcModels 文件夹中 Startup.cs 文件的内容
```

启动应用程序并请求`/Home/Index/1` URL，以产生图 26-1 所示的结果。（默认 URL 目前会产生错误。）

![A338050_7_En_26_Fig1_HTML.jpg](img/A338050_7_En_26_Fig1_HTML.jpg)

图 26-1. 运行示例应用程序

## 理解模型绑定

模型绑定是 HTTP 请求与 C# 操作方法之间的优雅桥梁。大多数 MVC 应用程序在一定程度上依赖模型绑定，包括本章的示例应用程序。在上一节测试示例应用程序时，我使用了模型绑定。我请求的 URL 包含了我想要查看的`Person`对象的`PersonId`属性值，如下所示：

```
/Home/Index/1
```

MVC 将该部分 URL 转换，并在调用`Home`控制器类中的`Index`方法来处理请求时，将其用作参数。

```
...
public ViewResult Index(int id) => View(repository[id]);
...
```

为了能够调用`Index`方法，MVC 需要为`id`参数提供一个值，而提供该值是模型绑定系统的职责，该系统负责提供可用于调用操作方法的数据值。

模型绑定系统依赖于模型绑定器，这些组件负责从请求或应用程序的某一部分提供数据值。默认的模型绑定器在以下三个位置查找数据值：

*   表单数据值

*   路由变量

*   查询字符串

每个数据源都会按顺序检查，直到找到参数的值。示例应用程序中没有表单数据，因此在那里找不到任何值。但在清单 26-8 使用的应用程序配置中，有一个名为`id`的路由段，这使得模型绑定系统能够为 MVC 提供一个可用于调用`Index`方法的值。在找到合适的数据值后，搜索停止，这意味着不会在查询字符串中搜索数据值。

> 提示：在“指定模型绑定源”部分，我将解释如何使用属性指定模型绑定数据的来源。这允许你指定数据值从例如查询字符串中获取，即使表单或路由数据中也有合适的数据。

了解数据值的查找顺序很重要，因为一个请求可能包含多个值，例如以下 URL：

```
/Home/Index/3?id=1
```

路由系统将处理请求，并将 URL 模板中的`id`段与值`3`匹配，而查询字符串包含值为`1`的`id`。由于在查询字符串之前会搜索路由数据，因此`Index`操作方法将接收值`3`，而查询字符串值将被忽略。

另一方面，如果你请求一个没有`id`段的 URL，则会检查查询字符串，这意味着像这样的 URL 也将允许模型绑定系统为 MVC 提供`id`参数的值，以便调用`Index`方法：

```
/Home/Index?id=1
```

你可以在图 26-2 中看到这两个 URL 的效果。

![A338050_7_En_26_Fig2_HTML.jpg](img/A338050_7_En_26_Fig2_HTML.jpg)

图 26-2. 模型绑定数据源排序的效果

## 理解默认绑定值

模型绑定是一种尽力而为的功能，这意味着 MVC 将使用模型绑定尝试获取调用操作方法所需的值，但即使无法提供数据值，它仍会调用该方法。这可能会导致一些意外行为。例如，请求 URL`/Home/Index`会产生图 26-3 所示的异常。

![A338050_7_En_26_Fig3_HTML.jpg](img/A338050_7_En_26_Fig3_HTML.jpg)

图 26-3. 处理模型属性时出错

此异常并非由模型绑定系统报告。相反，它发生在处理由`Index`操作方法选择的`Index`视图时。为了调用`Index`方法，MVC 必须为`id`参数提供一个值，因此它要求每个模型绑定器检查其负责的请求部分并提供值。

示例中没有表单数据，没有`id`路由段的值，URL 中也没有查询字符串，这意味着模型绑定系统无法提供数据值。MVC 必须为`id`参数提供某个值才能调用`Index`方法，因此它使用默认值并希望一切顺利。对于`int`参数，默认值为`0`，这正是导致异常的原因。`Index`方法的定义使用`id`参数的值从仓库中检索模型对象。

```
...
public ViewResult Index(int id) => View(repository[id]);
...
```

当 MVC 使用默认值时，操作方法尝试检索`id`为`0`的数据模型对象。没有这样的对象，仓库返回`null`，然后将其传递给控制器的`View`方法，以向`Index.cshtml`视图提供视图模型数据。当`Index.cshtml`文件中的 Razor 表达式尝试访问视图模型对象的属性时，它们会导致图 26-3 所示的`NullReferenceException`。

这意味着 action 方法必须能够处理模型绑定系统提供的默认值，这可以通过几种方式实现。你可以向路由 URL 模式添加默认值（如第 15 章所述），为 action 方法参数分配默认值，或者确保 action 方法不会在其响应中传递错误的数据值。最佳方法取决于 action 方法的具体行为；在清单 26-9 中，我采用了最后一种方法，即修改 action 方法，使其确保始终将一个 `Person` 对象传递给 `View` 方法，即使 `id` 参数与数据模型中的对象不匹配。

# ASP.NET MVC 模型绑定

```csharp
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

清单 26-9. 在 Controllers 文件夹的 `HomeController.cs` 文件中防范默认值

该 action 方法使用 LINQ 和 null 合并运算符，在 `id` 参数未检索到对象时，返回仓库中的第一个对象。

## 绑定简单类型

当存在合适的值时，它必须被转换为 C# 值，以便用于调用 action 方法。简单类型是源自请求中单个数据项的值，可以从字符串解析。这包括数值、`bool` 值、日期，当然还有 `string` 值。

`Index` action 方法的 `id` 参数是一个 `int`，因此模型绑定过程通过将 `id` 段变量解析为 `int` 值，为 MVC 提供一个值。

如果请求值无法转换（例如，我为需要 `int` 值的参数提供了 `apple` 值），则模型绑定过程将无法为应用程序提供值，并将使用默认值。

这带来了一个问题，因为这意味着 action 方法将在两种情况下收到默认值零。第一种情况是请求包含无法解析为参数类型的值，例如 URL `/Home/Index/Apple`。第二种情况是请求确实包含一个可以解析的值，并且该值恰好为零，例如 URL `/Home/Index/0`。

大多数应用程序需要能够区分这些情况，最简单的方法是使用可为 null 的类型作为 action 方法参数，如清单 26-10 所示。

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
}
}
```

清单 26-10. 在 Controllers 文件夹的 `HomeController.cs` 文件中使用可为 null 的类型

可为 null 类型的默认值是 `null`，这使我能够区分请求不包含可解析为 `int` 的值和请求包含可解析的值但该 `int` 值恰好为零这两种情况。此示例中 `Index` 方法的实现使用 `NotFound` 方法，在可为 null 的参数没有值或该值与模型中的对象不对应时返回 404 错误，这比简单地希望模型中的第一个对象合适（这是我在上一节中采用的方法）更为健壮。

## 绑定复杂类型

当 action 方法参数是复杂类型（即任何无法从单个字符串值解析的类型）时，模型绑定过程会使用反射获取目标类型的一组公共属性，并依次对每个属性执行绑定过程。为了演示其工作原理，我向 `Home` 控制器添加了两个 action 方法，如清单 26-11 所示。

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

清单 26-11. 在 Controllers 文件夹的 `HomeController.cs` 文件中添加 Action 方法

不带参数的 `Create` 方法版本会创建一个新的 `Person` 对象并将其传递给 `View` 方法，这会产生选择与该 action 关联的默认视图的效果。我在 `Views/Home` 文件夹中添加了一个名为 `Create.cshtml` 的视图文件，并添加了清单 26-12 中所示的标记。

```html
@model Person
@{
ViewBag.Title = "Create Person";
Layout = "_Layout";
}

Submit

```

清单 26-12. `Views/Home` 文件夹中 `Create.cshtml` 文件的内容

此视图包含一个表单，允许提供 `Person` 对象某些属性的值，并包含一个 `form` 元素，该元素将数据回发到 `Home` 控制器中已使用 `HttpPost` 属性修饰的 `Create` 方法版本。

接收表单数据的 action 方法使用 `/Views/Home/Index.cshtml` 视图来显示它。您可以通过启动应用程序、导航到 `/Home/Create`、填写表单并单击 `Submit` 按钮来查看其工作原理，如图 26-4 所示。

![A338050_7_En_26_Fig4_HTML.jpg](img/A338050_7_En_26_Fig4_HTML.jpg)

图 26-4. 使用 `CreatePerson` action 方法

当表单数据发送到服务器时，模型绑定过程发现 action 方法需要一个复杂类型：一个 `Person` 对象。系统会检查 `Person` 类以发现其公共属性。对于每个返回简单属性类型的公共属性，模型绑定器会尝试定位一个请求值，就像在前一个示例中所做的那样。

例如，模型绑定器找到 `PersonId` 属性，并在与上一节中搜索 `id` 值相同的位置查找 `PersonId` 值。由于表单数据包含一个合适的值（该值是通过 `input` 元素上的 `asp-for` 标签帮助器设置的），因此将使用此值。

如果某个属性需要另一个复杂类型，则会对新类型重复此过程。获取公共属性集，然后绑定器尝试查找所有属性的值。不同之处在于属性名称是嵌套的。例如，`Person` 类的 `HomeAddress` 属性是 `Address` 类型，如下所示：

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

当查找`Line1`属性的值时，模型绑定器会查找`HomeAddress.Line1`的值，就像模型对象中属性名称与嵌套模型类型中属性名称的组合一样。

## 创建易于绑定的 HTML

使用前缀意味着视图必须包含模型绑定器要查找的信息。使用标签助手可以轻松实现这一点，它们会自动向所转换的元素添加所需的前缀。在清单 26-13 中，我扩展了表单，使其能够接收地址数据。

```
@model Person
@{
ViewBag.Title = "Create Person";
Layout = "_Layout";
}

Submit

Listing 26-13.
Updating the Form in the Create.cshtml File in the Views/Home Folder
```

使用标签助手时，嵌套属性名称使用 C#约定指定，因此外部和嵌套属性名称用句点分隔：`HomeAddress.Country`。

如果运行应用程序，请求`/Home/Create`URL，并检查发送到浏览器的 HTML，您会看到某些属性使用了不同的约定。

```
City

Country

```

`input`元素上的`name`属性遵循 C#风格，但`label`元素上的`for`属性和`input`元素上的`id`属性使用下划线分隔属性名称。如果您希望在没有标签助手的情况下定义 HTML 元素，则应确保使用相同的命名方案。

由于此特性，我无需采取任何特殊操作来确保模型绑定器能够为`HomeAddress`属性创建`Address`对象。我可以通过编辑`Index.cshtml`视图来演示这一点，该视图在从表单提交时显示`HomeAddress`属性，如清单 26-14 所示。

```
@model Person
@{ Layout = "_Layout"; }
Person

PersonId:@Model.PersonId
First Name:@Model.FirstName
Last Name:@Model.LastName
Role:@Model.Role
City:@Model.HomeAddress?.City
Country:@Model.HomeAddress?.Country

Listing 26-14.
Displaying the HomeAddress Properties in the Index.cshtml File in the Views/Home Folder
```

如果启动应用程序并导航到`/Home/Create`URL，您可以输入`City`和`Country`属性的值，并通过提交表单来检查它们是否已绑定到模型对象，如图 26-5 所示。

![A338050_7_En_26_Fig5_HTML.jpg](img/A338050_7_En_26_Fig5_HTML.jpg)

## 图 26-5. 绑定到复杂对象中的属性

## 指定自定义前缀

有时，您生成的 HTML 与一种类型的对象相关，但您希望将其绑定到另一种类型的对象。这意味着包含视图的前缀将与模型绑定器期望的结构不匹配，并且您的数据将无法正确处理。为了演示此问题，我在`Models`文件夹中添加了一个名为`AddressSummary.cs`的文件，并使用它来定义清单 26-15 中所示的类。

```
namespace MvcModels.Models {
public class AddressSummary {
public string City { get; set; }
public string Country { get; set; }
}
}
Listing 26-15.
The Contents of the AddressSummary.cs File in the Models Folder
```

我在`Home`控制器中添加了一个新的操作方法，该方法使用`AddressSummary`类，如清单 26-16 所示。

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
public ViewResult Create() => View(new Person());
[HttpPost]
public ViewResult Create(Person model) => View("Index", model);
public ViewResult DisplaySummary(AddressSummary summary) => View(summary);
}
}
Listing 26-16.
Adding an Action Method in the HomeController.cs File in the Controllers Folder
```

新的操作方法名为`DisplaySummary`。它有一个`AddressSummary`参数，并将其传递给`View`方法，以便通过默认视图显示。我在`/Views/Home`文件夹中创建了`DisplaySummary.cshtml`文件，并添加了清单 26-17 中所示的标记。

```
@model AddressSummary
@{
ViewBag.Title = "DisplaySummary";
Layout = "_Layout";
}
Address

City:@Model.City
Country:@Model.Country

Listing 26-17.
The Contents of the DisplaySummary.cshtml File in the Views/Home Folder
```

此视图显示`AddressSummary`类定义的两个属性的值。为了演示绑定到不同模型类型时前缀的问题，我更改了`Create.cshtml`视图中的`form`元素，使其将数据发送到`DisplaySummary`操作，如清单 26-18 所示。

```
@model Person
@{
ViewBag.Title = "Create Person";
Layout = "_Layout";
}

Listing 26-18.
Changing the Form Target Action in the Create.cshtml File in the Views/Home Folder
```

您可以通过启动应用程序并导航到`/Home/Create`URL 来查看会发生什么。当您提交表单时，您为`City`和`Country`属性输入的值不会显示在`DisplaySummary`视图生成的 HTML 中。

问题在于表单中的`name`属性带有`HomeAddress`前缀，这不是模型绑定器在尝试绑定`AddressSummary`类型时要查找的内容。

要解决此问题，可以将`Bind`属性应用于操作方法参数，该参数指定模型绑定期间应使用的前缀，如清单 26-19 所示。

## 选择性绑定属性

假设`AddressSummary`类的`Country`属性特别敏感，用户不应能为其指定值。我首先可以确保在应用程序的视图中不包含任何引用该属性的 HTML 元素，从而阻止用户看到或编辑该属性。

然而，恶意用户可以在提交表单数据时简单地编辑发送到服务器的表单数据，并选择对他们有利的`Country`属性值。我真正想做的是告诉模型绑定器不要从请求中为`Country`属性绑定值，这可以通过在操作方法参数上配置`Bind`属性来实现，指定我只想绑定的属性名称，如清单 26-20 所示。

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

清单 26-20. 在 Controllers 文件夹的 HomeController.cs 文件中指定属性

`Bind`属性的第一个参数是一个逗号分隔的列表，列出了应包含在模型绑定过程中的属性名称。在清单中，我指定了`City`属性应包含在此过程中，由于`Country`属性未列出，这意味着它将被排除。

如果你运行应用程序，请求`/Home/Create` URL，填写并提交表单，你会看到`Country`属性没有显示任何值，即使浏览器作为 HTTP `POST`请求的一部分发送了该值，如图 26-7 所示。

![A338050_7_En_26_Fig7_HTML.jpg](img/A338050_7_En_26_Fig7_HTML.jpg)

**图 26-7. 从模型绑定过程中排除属性**

当`Bind`属性应用于操作方法参数时，它仅影响为该操作方法绑定的该类实例；所有其他操作方法将继续尝试绑定参数类型定义的所有属性。如果你想创建更广泛的效果，可以将`Bind`属性应用于模型类本身，如清单 26-21 所示。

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

清单 26-21. 在 Models 文件夹的 AddressSummary.cs 文件中应用 Bind 属性

你还可以通过使用`BindNever`属性装饰属性来显式排除它们，如清单 26-22 所示，但这确实意味着添加到模型类的新属性将包含在模型绑定过程中，除非你记得对它们应用该属性。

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

清单 26-22. 在 Models 文件夹的 AddressSummary.cs 文件中应用 NeverBind 属性

**提示** 还有一个`BindRequired`属性，它告诉模型绑定过程请求必须包含属性的值。如果请求没有所需的值，则会产生模型验证错误，如第 27 章所述。

## 绑定到数组和集合

模型绑定过程具有一些很好的功能，用于将请求数据绑定到数组和集合，我将在以下部分中演示这些功能。

### 绑定到数组

默认模型绑定器的一个优雅特性是它如何支持作为数组的操作方法参数。为了演示这一点，我向`Home`控制器添加了一个名为`Names`的新方法，你可以在清单 26-23 中看到。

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
```


[Bind(nameof(AddressSummary.City), Prefix = nameof(Person.HomeAddress))]

AddressSummary summary) => View(summary);

public ViewResult Names(string[] names) => View(names ?? new string[0]);

}

}

```

清单 26-23. 在 Controllers 文件夹的 HomeController.cs 文件中添加操作方法

`Names`操作方法有一个名为`names`的`string`数组参数。模型绑定器将查找任何名为`names`的数据项，并创建一个包含这些值的数组。为了给操作方法提供视图，我在`Views/Home`文件夹中创建了一个名为`Names.cshtml`的 Razor 文件，并添加了清单 26-24 中所示的标记。

```html
@model string[]

@{
    ViewBag.Title = "Names";
    Layout = "_Layout";
}

@if (Model.Length == 0) {
    @for (int i = 0; i < 3; i++) {
        <div>Name @(i + 1): <input name="names" /></div>
    }
    <button>Submit</button>
} else {
    @foreach (string name in Model) {
        <div>Name:@name</div>
    }
    <a asp-action="Names">Back</a>
}
```

清单 26-24. Views/Home 文件夹中 Names.cshtml 文件的内容

此视图根据视图模型中项目的数量显示不同的内容。如果没有项目，则视图显示一个包含三个相同`input`元素的表单，如下所示：

```
...
<div>Name 1: <input name="names" /></div>
<div>Name 2: <input name="names" /></div>
<div>Name 3: <input name="names" /></div>
<button>Submit</button>
...
```

当提交表单时，模型绑定过程会看到目标操作方法接受一个数组，并查找与操作方法参数同名的数据项。对于此示例，这意味着所有`name`属性为`names`的`input`元素的值将被收集在一起以创建一个数组，并用作调用操作方法的参数。要查看效果，请启动应用程序，导航到`/Home/Names` URL，并填写表单。当你提交表单时，你将看到你输入的所有值都会显示出来，如图 26-8 所示。

![A338050_7_En_26_Fig8_HTML.jpg](img/A338050_7_En_26_Fig8_HTML.jpg)

图 26-8. 数组的模型绑定

### 绑定到集合

模型绑定过程不仅可以创建数组。它还支持集合类。在清单 26-25 中，我将`Names`操作方法参数的类型更改为强类型列表。

```csharp
using Microsoft.AspNetCore.Mvc;
using MvcModels.Models;
using System.Collections.Generic;

namespace MvcModels.Controllers {
    public class HomeController : Controller {
        private IRepository repository;

        public HomeController(IRepository repo) {
            repository = repo;
        }

        // ...为简洁起见，省略了其他操作方法...

        public ViewResult Names(IList<string> names) =>
            View(names ?? new List<string>());
    }
}
```

清单 26-25：在 `Controllers` 文件夹的 `HomeController.cs` 文件中使用强类型集合

我使用了 `IList<T>` 接口。虽然也可以指定具体的实现类，但并非必须。在清单 26-26 中，我修改了 `Names.cshtml` 视图文件，以使用新的模型类型。

```html
@model IList<string>

@{
    ViewBag.Title = "Names";
    Layout = "_Layout";
}

@if (Model.Count == 0) {
    @for (int i = 0; i < 3; i++) {
        <div>Name @(i + 1): <input name="names" /></div>
    }
    <button>Submit</button>
} else {
    @foreach (string name in Model) {
        <div>Name:@name</div>
    }
    <a asp-action="Names">Back</a>
}
```

清单 26-26：在 `Views/Home` 文件夹的 `Names.cshtml` 文件中使用集合作为模型类型

`Names` 操作的功能未变，但现在我可以使用集合类而非数组。

### 绑定到复杂类型的集合

你还可以将单个数据值绑定到复杂类型的数组，这样就能从单个请求中收集多个对象（例如示例中的 `AddressSummary` 模型类）。在清单 26-27 中，我向 `Home` 控制器添加了一个名为 `Address` 的操作方法，其参数是 `AddressSummary` 对象的列表。

```csharp
using Microsoft.AspNetCore.Mvc;
using MvcModels.Models;
using System.Collections.Generic;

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

        public ViewResult Names(IList<string> names) =>
            View(names ?? new List<string>());

        public ViewResult Address(IList<AddressSummary> addresses) =>
            View(addresses ?? new List<AddressSummary>());
    }
}
```

清单 26-27：在 `Controllers` 文件夹的 `HomeController.cs` 文件中定义操作方法

为了给新的操作方法提供视图，我在 `Views/Home` 文件夹中添加了一个名为 `Address.cshtml` 的文件，并添加了清单 26-28 中所示的标记。

```html
@model IList<AddressSummary>

@{
    ViewBag.Title = "Address";
    Layout = "_Layout";
}

@if (Model.Count() == 0) {
    @for (int i = 0; i < 3; i++) {
        <div>Address @(i + 1)</div>
        <div>City: <input name="[@(i)].City" /></div>
        <div>Country: <input name="[@(i)].Country" /></div>
    }
    <button>Submit</button>
} else {
    <table>
        <tr><th>City</th><th>Country</th></tr>
        @foreach (var address in Model) {
            <tr><td>@address.City</td><td>@address.Country</td></tr>
        }
    </table>
    <a asp-action="Address">Back</a>
}
```

清单 26-28：`Views/Home` 文件夹中 `Address.cshtml` 文件的内容

如果模型集合中没有项目，此视图会渲染一个 `form` 元素。该 `form` 由多对 `input` 元素组成，其 `name` 属性以数组索引为前缀，如下所示：

```html
...
<div>Address 1</div>
<div>City: <input name="[0].City" /></div>
<div>Country: <input name="[0].Country" /></div>
<div>Address 2</div>
<div>City: <input name="[1].City" /></div>
<div>Country: <input name="[1].Country" /></div>
<div>Address 3</div>
<div>City: <input name="[2].City" /></div>
<div>Country: <input name="[2].Country" /></div>
<button>Submit</button>
...
```


提交表单时，模型绑定器会意识到需要创建 `AddressSummary` 对象的集合，并使用 `name` 属性中的数组索引前缀来获取对象属性的值。以 `[0]` 为前缀的属性用于第一个 `AddressSummary` 对象，以 `[1]` 为前缀的属性用于第二个对象，以此类推。

`Address.cshtml` 视图为三个这样的索引对象定义了 `input` 元素，并在模型集合包含项目时显示它们。在演示之前，我需要从 `AddressSummary` 模型类中移除 `BindNever` 属性，如 `清单 26-29` 所示；否则，模型绑定器将忽略 `Country` 属性。

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.ModelBinding;

namespace MvcModels.Models {
    public class AddressSummary {
        public string City { get; set; }
        //[BindNever]
        public string Country { get; set; }
    }
}
```

`清单 26-29`：从 `Models` 文件夹的 `AddressSummary.cs` 文件中移除 `BindNever` 属性

你可以通过启动应用程序并导航到 `/Home/Address` URL 来了解自定义对象集合的绑定过程。输入一些城市和国家，然后点击 Submit 按钮将表单提交到服务器。

模型绑定过程将查找并处理索引数据值，使用它们创建 `AddressSummary` 对象的集合，这些对象被提供给操作方法，然后操作方法使用 `View` 便捷方法将它们传递回视图进行显示，如图 26-9 所示。

![A338050_7_En_26_Fig9_HTML.jpg](img/A338050_7_En_26_Fig9_HTML.jpg)

`图 26-9`：绑定自定义对象的集合

## 指定模型绑定源

正如我在本章开头所解释的，默认的模型绑定过程会在三个位置查找数据：表单数据值、路由数据和请求查询字符串。

默认的搜索顺序并不总是有用，要么是因为你希望数据始终来自请求的特定部分，要么是因为你想使用默认情况下不被搜索的数据源。模型绑定功能包含一组用于覆盖默认搜索行为的属性，如表 26-3 所述。

`表 26-3`：模型绑定源属性

| 名称 | 描述 |
| --- | --- |
| `FromForm` | 此属性用于选择表单数据作为绑定数据的源。默认情况下，使用参数名称来定位表单值，但可以通过 `Name` 属性更改，以指定不同的名称。 |
| `FromRoute` | 此属性用于选择路由系统作为绑定数据的源。默认情况下，使用参数名称来定位路由数据值，但可以通过 `Name` 属性更改，以指定不同的名称。 |
| `FromQuery` | 此属性用于选择查询字符串作为绑定数据的源。默认情况下，使用参数名称来定位查询字符串值，但可以通过 `Name` 属性更改，以指定不同的查询字符串键。 |
| `FromHeader` | 此属性用于选择请求头作为绑定数据的源。默认情况下，使用参数名称作为头名称，但可以通过 `Name` 属性更改，以指定不同的头名称。 |
| `FromBody` | 此属性用于指定请求体应作为绑定数据的源，当你希望从非表单编码的请求（例如 API 控制器中的请求）接收数据时，需要使用此属性。 |

### 选择标准绑定源

`FromForm`、`FromRoute` 和 `FromQuery` 属性允许你指定模型绑定数据将从标准位置之一获取，但无需遵循正常的搜索顺序。在本章前面，我使用了以下 URL：

```
/Home/Index/3?id=1
```

此 URL 包含两个可能的值，可用于 `Home` 控制器中 `Index` 操作方法上的 `id` 参数。路由系统会将 URL 的最后一段分配给名为 `id` 的变量，该变量在 `Startup` 类的 URL 模式中定义，而查询字符串也包含一个 `id` 值。默认搜索模式意味着模型绑定数据将从路由数据中获取，而查询字符串将被忽略。

要改变此行为，在清单 26-30 中，我将 `FromQuery` 特性应用于操作方法。为简化示例，我还移除了之前示例中定义的所有其他操作方法。

```csharp
using Microsoft.AspNetCore.Mvc;
using MvcModels.Models;

namespace MvcModels.Controllers {
    public class HomeController : Controller {
        private IRepository repository;

        public HomeController(IRepository repo) {
            repository = repo;
        }

        public IActionResult Index([FromQuery] int? id) {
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

`清单 26-30`：在 Controllers 文件夹的 `HomeController.cs` 文件中选择查询字符串

我已将 `FromQuery` 特性应用于 `id` 参数，这意味着当模型绑定过程查找 `id` 数据值时，将仅使用查询字符串。

`提示`

在指定模型绑定源（如查询字符串）时，你仍然可以绑定复杂类型。对于参数类型中的每个简单属性，模型绑定过程将查找具有相同名称的查询字符串键。

### 使用请求头作为绑定源

`FromHeader` 特性允许将 HTTP 请求头用作绑定数据的源。在清单 26-31 中，我向 `Home` 控制器添加了一个简单的操作方法，该方法接收一个使用标准 HTTP 请求头数据绑定的参数。

```csharp
using Microsoft.AspNetCore.Mvc;
using MvcModels.Models;

namespace MvcModels.Controllers {
    public class HomeController : Controller {
        private IRepository repository;

        public HomeController(IRepository repo) {
            repository = repo;
        }

        public IActionResult Index([FromQuery] int? id) {
            Person person;
            if (id.HasValue && (person = repository[id.Value]) != null) {
                return View(person);
            } else {
                return NotFound();
            }
        }

        public string Header([FromHeader]string accept) => $"Header: {accept}";
    }
}
```

`清单 26-31`：在 Controllers 文件夹的 `HomeController.cs` 文件中从请求头进行模型绑定

`Header` 操作方法定义了一个 `accept` 参数，其值将从当前请求的 `Accept` 请求头中获取，并作为方法结果返回。如果你运行应用程序并请求 `/Home/Header` URL，你将看到类似如下的结果（尽管确切结果可能因你使用的浏览器而异）：

```
Header: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
```

并非所有 HTTP 请求头名称都能通过依赖操作方法参数的名称轻松选择，因为模型绑定系统不会将 C# 命名约定转换为 HTTP 请求头使用的命名约定。在这些情况下，你必须使用 `Name` 属性配置 `FromHeader` 特性以指定请求头的名称，如清单 26-32 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using MvcModels.Models;

namespace MvcModels.Controllers {
    public class HomeController : Controller {
        private IRepository repository;

        public HomeController(IRepository repo) {
            repository = repo;
        }

        public IActionResult Index([FromQuery] int? id) {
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

return NotFound();

}

}

public string Header([FromHeader(Name = "Accept-Language")] string accept)

=> $"Header: {accept}";

}

}

清单 26-32. 在 Controllers 文件夹的 `HomeController.cs` 文件中指定请求头的名称

```

我不能将`Accept-Language`用作 C# 参数的名称，并且模型绑定器不会自动将`AcceptLanguage`这样的名称转换为`Accept-Language`以匹配请求头。相反，我使用了`Name`属性来配置特性，使其匹配正确的请求头。如果你启动应用程序并请求`/Home/Header` URL，你将看到类似如下的响应，该响应将根据你的区域设置而变化：

```

Header: en-US,en;q=0.8

```

### 从请求头绑定复杂类型

尽管这是一个不常见的需求，但你可以通过将`FromHeader`特性应用于模型类的属性，使用请求头值绑定复杂类型。作为示例，我在`Models`文件夹中添加了一个名为`HeaderModel.cs`的文件，并定义了清单 26-33 中所示的类。

```

using Microsoft.AspNetCore.Mvc;

namespace MvcModels.Models {

public class HeaderModel {

[FromHeader]

public string Accept { get; set; }

[FromHeader(Name = "Accept-Language")]

public string AcceptLanguage { get; set; }

[FromHeader(Name = "Accept-Encoding")]

public string AcceptEncoding { get; set; }

}

}

清单 26-33. Models 文件夹中 `HeaderModel.cs` 文件的内容

```

此类定义了三个属性，每个属性都使用了`FromHeader`特性进行修饰。我在其中两个特性上使用了`Name`属性来指定无法表示为 C# 参数名称的请求头名称。在清单 26-34 中，我更新了`Home`控制器中的`Header`操作方法，使其接收一个`HeaderModel`对象。

```

using Microsoft.AspNetCore.Mvc;

using MvcModels.Models;

namespace MvcModels.Controllers {

public class HomeController : Controller {

private IRepository repository;

public HomeController(IRepository repo) {

repository = repo;

}

public IActionResult Index([FromQuery] int? id) {

Person person;

if (id.HasValue && (person = repository[id.Value]) != null) {

return View(person);

} else {

return NotFound();

}

}

public ViewResult Header(HeaderModel model) => View(model);

}

}

清单 26-34. 在 Controllers 文件夹的 `HomeController.cs` 文件中使用请求头模型类

```

为了完成示例，我在`Views/Home`文件夹中添加了一个名为`Header.cshtml`的视图文件，并添加了清单 26-35 中所示的标记。

```

@model HeaderModel

@{

ViewBag.Title = "Headers";

Layout = "_Layout";

}

Accept:@Model.Accept

Accept-Encoding:@Model.AcceptEncoding

Accept-Language:@Model.AcceptLanguage

清单 26-35. Views/Home 文件夹中 `Header.cshtml` 文件的内容

```

模型绑定过程将检查复杂类型的属性，查找表 26-3 中描述的特性。这使我能够使用`FromHeader`特性定义一个复杂类型，其属性从请求头进行模型绑定，你可以通过运行应用程序并请求`/Home/Header` URL 来查看效果，该操作将产生如图 26-10 所示的结果。

![A338050_7_En_26_Fig10_HTML.jpg](img/A338050_7_En_26_Fig10_HTML.jpg)

**图 26-10.** 从请求头模型绑定复杂类型

## 使用请求体作为绑定源

客户端发送的数据并非全部以表单数据形式发送，例如当 JavaScript 客户端向 API 控制器发送 JSON 数据时。`FromBody` 属性指定应对请求体进行解码，并将其用作模型绑定数据的来源。在清单 26-36 中，我添加了新的 `Body` 操作方法，以演示其工作原理。

```

using Microsoft.AspNetCore.Mvc;

using MvcModels.Models;

namespace MvcModels.Controllers {

    public class HomeController : Controller {

        private IRepository repository;

        public HomeController(IRepository repo) {

            repository = repo;

        }

        public IActionResult Index([FromQuery] int? id) {

            Person person;

            if (id.HasValue && (person = repository[id.Value]) != null) {

                return View(person);

            } else {

                return NotFound();

            }

        }

        public ViewResult Header(HeaderModel model) => View(model);

        public ViewResult Body() => View();

        [HttpPost]

        public Person Body([FromBody]Person model) => model;

    }

}

```

清单 26-36. 在 Controllers 文件夹的 `HomeController.cs` 文件中添加操作方法

我使用 `FromBody` 属性装饰了接受 `POST` 请求的 `Body` 方法的参数，这意味着请求体内容将被解码并用于模型绑定。正如我在第 20 章中解释的，MVC 拥有一个可扩展的数据格式处理系统，但默认情况下仅设置为处理 JSON 数据。

接下来，我编辑了 `bower.json` 文件，为应用程序添加了 jQuery，如清单 26-37 所示。

```

{

    "name": "asp.net",

    "private": true,

    "dependencies": {

        "bootstrap": "4.0.0-alpha.6",

        "jquery": "3.2.1"

    }

}

```

清单 26-37. 在 MvcModels 文件夹的 `bower.json` 文件中添加 jQuery

为了向操作方法提供所需的数据，我在 `Views/Home` 文件夹中添加了一个名为 `Body.cshtml` 的文件，并添加了清单 26-38 所示的内容。

```

@{

    ViewBag.Title = "Address";

    Layout = "_Layout";

}

@section scripts {

    <script>

        $(document).ready(function () {

            $("button").click(function (e) {

                $.ajax("/Home/Body", {

                    method: "post",

                    contentType: "application/json",

# 总结

在本章中，我描述了模型绑定过程，该过程用于使用正在处理的 HTTP 请求中的数据值为操作方法提供其所需的参数。我解释了简单类型和复杂类型是如何进行模型绑定的，数组和集合是如何处理的，以及通过将属性应用于操作方法参数或模型类属性来控制模型绑定过程的方式。在下一章中，我将介绍模型验证功能。

# 27. 模型验证

在上一章中，我向您展示了 MVC 如何通过模型绑定过程从 HTTP 请求创建模型对象。在该章中，我基于用户提供的数据是有效的这一前提进行工作。现实情况是，用户经常会输入无效且无法使用的数据，这引出了本章的主题：模型验证。

模型验证是确保应用程序接收到的数据适合绑定到模型的过程，并且当数据不适合时，向用户提供有助于解释问题的有用信息。

该过程的第一部分，即检查接收到的数据，是维护领域模型完整性的关键方法之一。拒绝在领域上下文中无意义的数据可以防止应用程序中出现异常和不需要的状态。第二部分，即帮助用户纠正问题，同样重要。没有与应用程序交互所需的信息和反馈，用户会感到沮丧和困惑。在面向公众的应用程序中，这意味着用户将直接停止使用该应用程序。在企业应用程序中，这意味着用户的工作流程将受到阻碍。这两种结果都不可取，但幸运的是，MVC 为模型验证提供了广泛的支持。表 27-1 将模型验证置于上下文中。

*表 27-1. 将模型验证置于上下文中*

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | 模型验证是确保请求中提供的数据在应用程序中有效使用的过程。 |
| 它为什么有用？ | 用户并不总是输入有效数据，在应用程序中使用无效数据可能会产生意外和不期望的错误。 |
| 如何使用它？ | 控制器检查验证过程的结果，并使用标记帮助器在向用户显示的视图中包含验证反馈。验证在模型绑定过程中自动执行，通常通过在控制器类中使用自定义验证或使用验证属性来补充。 |
| 是否有任何陷阱或限制？ | 测试验证代码的有效性非常重要，以确保它能防止应用程序可能接收到的所有值范围。 |
| 是否有替代方案？ | 没有，模型验证已紧密集成到 ASP.NET Core MVC 中。 |

表 27-2 总结了本章内容。

*表 27-2. 章节总结*

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 显式验证模型 | 使用 `ModelState` 记录验证错误 | 9–10 |
| 生成验证错误摘要 | 将 `asp-validation-summary` 属性应用于 `div` 元素 | 11–13 |
| 更改默认模型绑定消息 | 在模型绑定消息提供程序中重新定义消息函数 | 14, 15 |
| 生成属性级验证错误 | 将 `asp-validation-for` 属性应用于 `span` 元素 | 16, 17 |
| 生成模型级验证错误 | 使用 `ModelState` 记录不与特定属性关联的验证错误，并在 `div` 元素中使用 `ModelOnly` 值作为 `asp-validation-summary` 属性 | 18, 19 |
| 定义自验证模型 | 将数据验证属性应用于模型属性 | 20, 21 |
| 创建自定义验证属性 | 实现 `IModelValidator` 接口 | 18–19 |
| 执行客户端验证 | 使用 jQuery 验证和 jQuery 非侵入式验证包 | 20, 21 |
| 执行远程验证 | 定义一个执行验证的操作方法，并将 `Remote` 属性应用于模型属性 | 22, 23 |

### 准备示例项目

在本章中，我使用 ASP.NET Core Web 应用程序（.NET Core）模板创建了一个名为 `ModelValidation` 的新空项目。清单 27-1 展示了 `Startup` 类，其中我添加了 MVC 框架并启用了对开发有用的中间件组件。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;

namespace ModelValidation {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }
        public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

*清单 27-1：`ModelValidation` 文件夹中 `Startup.cs` 文件的内容*

### 创建模型

我创建了 `Models` 文件夹，添加了一个名为 `Appointment.cs` 的类文件，并用它定义了清单 27-2 中所示的类。

```csharp
using System;
using System.ComponentModel.DataAnnotations;

namespace ModelValidation.Models {
    public class Appointment {
        public string ClientName { get; set; }

        [UIHint("Date")]
        public DateTime Date { get; set; }
```

清单 26-38. Views/Home 文件夹中 Body.cshtml 文件的内容

```javascript
data: JSON.stringify({
    firstName: "Bob",
    lastName: "Smith"
}),
success: function (data) {
    $("#firstName").text(data.firstName);
    $("#lastName").text(data.lastName);
}
});
});
});
</script>
```

```html
<label>First Name: <span id="firstName"></span></label>
<label>Last Name: <span id="lastName"></span></label>
<button type="button">Submit</button>
```

为简单起见，此视图包含一些内联 JavaScript 代码，这些代码使用 jQuery 在点击 `button` 元素时向 `/Home/Body` URL 发送包含 JSON 数据的 HTTP `POST` 请求。服务器对通过模型绑定创建的对象进行编码，并将其以 JSON 格式发送回客户端。您可以通过运行应用程序、请求 `/Home/Body` URL 并单击 Submit 按钮来查看效果，如图 26-11 所示。

![A338050_7_En_26_Fig11_HTML.jpg](img/A338050_7_En_26_Fig11_HTML.jpg)

*图 26-11. 使用请求体进行模型绑定*

> **提示**
>
> 并非所有 JavaScript 客户端代码都需要使用 `FromBody` 属性。在此示例中，我必须避免使用 jQuery 发送 Ajax `POST` 请求的便捷方法，因为它会将数据编码为表单数据。相反，我必须使用另一种允许我发送 JSON 数据的方法。

`FromBody` 属性只能用于对一个操作方法参数进行模型绑定，如果对单个方法多次使用该属性，则会抛出异常。如果您需要从请求体创建多个模型对象，则必须创建一个包含所有所需属性的简单数据传输类，并使用其包含的数据在操作方法内部创建所需的对象。

# 模型验证示例

```csharp
        public bool TermsAccepted { get; set; }

    }

}
```

*清单 27-2：`Models` 文件夹中 `Appointment.cs` 文件的内容*

`Appointment` 模型类定义了三个属性，我使用了 `UIHint` 属性来指示 `Date` 属性应表示为不带时间组件的日期。

## 创建控制器

我创建了 `Controllers` 文件夹，添加了一个名为 `HomeController.cs` 的类文件，并用它定义了清单 27-3 中所示的控制器，该控制器对 `Appointment` 模型类进行操作。

```csharp
using System;
using Microsoft.AspNetCore.Mvc;
using ModelValidation.Models;

namespace ModelValidation.Controllers {
    public class HomeController : Controller {
        public IActionResult Index() =>
            View("MakeBooking", new Appointment { Date = DateTime.Now });

        [HttpPost]
        public ViewResult MakeBooking(Appointment appt) =>
            View("Completed", appt);
    }
}
```

*清单 27-3：`Controllers` 文件夹中 `HomeController.cs` 文件的内容*

`Index` 操作使用一个新的 `Appointment` 对象作为视图模型来渲染 `MakeBooking` 视图。`MakeBooking` 操作方法在本章中更有趣，因为这是将执行模型验证的方法。

> **注意：** 示例应用程序非常简单，我没有定义存储库，也不需要添加任何代码来存储模型绑定过程产生的 `Appointment` 对象。话虽如此，重要的是要记住，验证模型的主要原因是防止错误或无意义的数据进入存储库并导致问题（无论是在尝试存储数据时，还是在尝试稍后处理数据时）。

## 创建布局和视图

对于本章中的一些示例，我将需要一个简单的布局。我创建了 `Views/Shared` 文件夹并向其中添加了 `_Layout.cshtml` 文件，其内容见清单 27-4。

```html
<!DOCTYPE html>
<html>
<head>
    <title>模型验证</title>
    <link href="~/lib/bootstrap/dist/css/bootstrap.min.css" rel="stylesheet" />
</head>
<body>
    <div class="container">
        @RenderSection("scripts", false)
        @RenderBody()
    </div>
</body>
</html>
```

*清单 27-4：`Views/Shared` 文件夹中 `_Layout.cshtml` 文件的内容*

为了给操作方法提供视图，我创建了 `Views/Home` 文件夹，并添加了一个名为 `MakeBooking.cshtml` 的文件，其标记如清单 27-5 所示。

```html
@model Appointment
@{ Layout = "_Layout"; }

<h4>预约</h4>
<form asp-action="MakeBooking" method="post">
    <div class="form-group">
        <label asp-for="ClientName">您的姓名：</label>
        <input asp-for="ClientName" class="form-control" />
    </div>
    <div class="form-group">
        <label asp-for="Date">预约日期：</label>
        <input asp-for="Date" class="form-control" />
    </div>
    <div class="checkbox">
        <label>
            <input asp-for="TermsAccepted" /> 我接受条款和条件
        </label>
    </div>
    <button type="submit" class="btn btn-primary">进行预约</button>
</form>
```

*清单 27-5：`Views/Home` 文件夹中 `MakeBooking.cshtml` 文件的内容*

当 `Index.cshtml` 文件中包含的表单被回发到应用程序时，`MakeBooking` 操作方法使用 `Views/Home` 文件夹中的 `Completed.cshtml` 视图显示用户创建的预约详情，如清单 27-6 所示。

```html
@model Appointment
@{ Layout = "_Layout"; }

<h4>您的预约</h4>
<p>您的姓名是：@Model.ClientName</p>
<p>您的预约日期是：@Model.Date.ToString("d")</p>
<a asp-action="Index" class="btn btn-primary">进行另一次预约</a>
```

*清单 27-6：`Views/Home` 文件夹中 `Completed.cshtml` 文件的内容*

这些视图依赖于 Bootstrap CSS 包来设置 HTML 元素的样式。为了将 Bootstrap 添加到项目中，我使用了 Bower 配置文件项模板创建了 `bower.json` 文件，并将 Bootstrap 包添加到了 `dependencies` 部分，如清单 27-7 所示。我还将 jQuery 添加到了项目中，稍后将在本章中使用它。

```json
{
    "name": "asp.net",
    "private": true,
    "dependencies": {
        "bootstrap": "4.0.0-alpha.6",
        "jquery": "3.2.1"
    }
}
```

*清单 27-7：在 `bower.json` 文件中添加 Bootstrap 包*

最后的准备工作是在 `Views` 文件夹中创建 `_ViewImports.cshtml` 文件，该文件设置了内置的标记助手以供 Razor 视图使用，并导入了模型命名空间，如清单 27-8 所示。

```csharp
@using ModelValidation.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

*清单 27-8：`Views` 文件夹中 `_ViewImports.cshtml` 文件的内容*

您可能已经猜到，本章的示例围绕创建预约展开。您可以通过启动应用程序并请求默认 URL 来了解其工作原理。在表单中输入详细信息并单击“进行预约”按钮会将数据发送到服务器，服务器执行模型绑定过程以创建一个 `Appointment` 对象，然后使用 `Completed.cshtml` 视图渲染该对象的详细信息，如图 27-1 所示。

![A338050_7_En_27_Fig1_HTML.jpg](img/A338050_7_En_27_Fig1_HTML.jpg)

*图 27-1. 使用示例应用程序*

## 理解模型验证的必要性

模型验证是强制执行应用程序对其从客户端接收的数据的要求的过程。如果没有验证，应用程序将尝试对接收到的任何数据进行操作，这可能导致立即出现的异常和意外行为，或者随着存储库被错误、不完整或恶意数据填充而逐渐出现的长期问题。

目前，示例应用程序将接受用户提交的任何数据。为了维护应用程序和领域模型的完整性，在确定用户提供了可接受的 `Appointment` 对象之前，我需要满足以下三个条件：

- 用户必须提供姓名。
- 用户必须提供一个未来的日期。
- 用户必须选中复选框以接受条款和条件。

在接下来的部分中，我将演示如何通过检查应用程序接收到的数据，并在应用程序无法使用用户提交的数据时向用户提供反馈，来使用模型验证强制执行这些要求。

## 显式验证模型

验证模型最直接的方法是在操作方法中进行。在清单 27-9 中，我在 `MakeBooking` 操作方法中为 `Appointment` 类定义的每个属性添加了显式检查。

```csharp
using System;
```

# 在 `Controllers` 文件夹的 `HomeController.cs` 文件中显式验证模型

```csharp
using Microsoft.AspNetCore.Mvc;
using ModelValidation.Models;
using Microsoft.AspNetCore.Mvc.ModelBinding;

namespace ModelValidation.Controllers
{
    public class HomeController : Controller
    {
        public IActionResult Index() =>
            View("MakeBooking", new Appointment { Date = DateTime.Now });

        [HttpPost]
        public ViewResult MakeBooking(Appointment appt)
        {
            if (string.IsNullOrEmpty(appt.ClientName))
            {
                ModelState.AddModelError(nameof(appt.ClientName),
                    "请输入您的姓名");
            }
            if (ModelState.GetValidationState("Date")
                == ModelValidationState.Valid && DateTime.Now > appt.Date)
            {
                ModelState.AddModelError(nameof(appt.Date),
                    "请输入一个未来的日期");
            }
            if (!appt.TermsAccepted)
            {
                ModelState.AddModelError(nameof(appt.TermsAccepted),
                    "您必须接受条款");
            }
            if (ModelState.IsValid)
            {
                return View("Completed", appt);
            }
            else
            {
                return View();
            }
        }
    }
}
```

我检查模型绑定器分配给参数对象属性的值，并使用从 `Controller` 基类继承的 `ModelState` 属性返回的 `ModelStateDictionary` 对象注册发现的任何错误。

顾名思义，`ModelStateDictionary` 类是一个字典，用于跟踪模型对象状态的详细信息，重点在于验证错误。表 27-3 描述了最重要的 `ModelStateDictionary` 成员。

## 表 27-3. 选定的 `ModelStateDictionary` 成员

| 名称 | 描述 |
| --- | --- |
| `AddModelError(property, message)` | 此方法用于记录指定属性的模型验证错误。 |
| `GetValidationState(property)` | 此方法用于确定特定属性是否存在模型验证错误，结果以 `ModelValidationState` 枚举值的形式表示。 |
| `IsValid` | 如果所有模型属性均有效，此属性返回 `true`，否则返回 `false`。 |

作为使用 `ModelStateDictionary` 的示例，请考虑如何验证 `ClientName` 属性。

```csharp
...
if (string.IsNullOrEmpty(appt.ClientName))
{
    ModelState.AddModelError(nameof(appt.ClientName), "请输入您的姓名");
}
...
```

其中一个示例验证目标是确保用户为此属性提供值，因此我使用静态方法 `string.IsNullOrEmpty` 来测试模型绑定过程从请求中提取的属性值。如果 `ClientName` 属性为 `null` 或空字符串，则表明我的验证目标未达成，我便使用 `ModelState.AddModelError` 方法注册一个验证错误，指定属性名称（`ClientName`）和一条将向用户显示以解释问题性质的消息（`请输入您的姓名`）。

模型绑定系统也使用 `ModelStateDictionary` 来记录查找和分配模型属性值时出现的任何问题。`GetValidationState` 方法用于查看模型属性是否记录了任何错误，这些错误可能来自模型绑定过程，也可能因为在操作方法中的显式验证期间调用了 `AddModelError` 方法。`GetValidationState` 方法返回 `ModelValidationState` 枚举中的一个值，该枚举定义了表 27-4 中描述的值。

## 表 27-4. `ModelValidationState` 值

| 名称 | 描述 |
| --- | --- |
| `Unvalidated` | 此值表示尚未对模型属性执行验证，通常是因为请求中没有与属性名称对应的值。 |
| `Valid` | 此值表示与属性关联的请求值是有效的。 |
| `Invalid` | 此值表示与属性关联的请求值无效，不应使用。 |
| `Skipped` | 此值表示模型属性尚未处理，这通常意味着验证错误过多，继续执行验证检查已无意义。 |

对于 `Date` 属性，我检查模型绑定过程是否报告了将浏览器发送的值解析为 `DateTime` 对象时出现问题，如下所示：

```csharp
...
if (ModelState.GetValidationState("Date") == ModelValidationState.Valid
    && DateTime.Now > appt.Date)
{
    ModelState.AddModelError(nameof(appt.Date), "请输入一个未来的日期");
}
...
```

我对 `Date` 属性的验证目标是确保用户提供一个有效的未来日期。我使用 `GetValidationState` 方法，通过检查 `ModelValidationState.Valid` 值来查看模型绑定过程是否能够将请求值解析为 `DateTime` 对象。如果存在有效日期，则我会检查该日期是否在未来，如果不是，则使用 `AddModelError` 方法记录验证问题。

在验证完模型对象中的所有属性后，我检查 `ModelState.IsValid` 属性以查看是否存在错误。如果在检查期间调用了 `ModelState.AddModelError` 方法，或者模型绑定器在创建 `Appointment` 对象时遇到任何问题，此方法将返回 `true`。

```csharp
...
if (ModelState.IsValid)
{
    return View("Completed", appt);
}
else
{
    return View();
}
...
```

如果 `IsValid` 属性返回 `true`，则 `Appointment` 对象有效，此时操作方法会呈现 `Completed.cshtml` 视图。如果 `IsValid` 属性返回 `false`，则存在验证问题，通过调用 `View` 方法呈现默认视图来处理。

## 向用户显示验证错误

通过调用 `View` 方法来处理验证错误可能看起来很奇怪，但 MVC 提供给视图的上下文数据包含模型验证错误的详细信息，这些信息会被用于转换 `input` 元素的标签助手自动检测并使用。

要了解其工作原理，请启动应用程序，然后单击“Make Booking”按钮，不要填写任何表单详细信息。浏览器窗口中不会显示任何可见变化，但如果您检查 MVC 从 `POST` 请求返回的 HTML，您会看到表单元素的 `class` 属性发生了变化。以下是提交表单之前 `ClientName` 元素的样子：

```html
<input class="form-control" type="text" id="ClientName" name="ClientName" value="">
```

以下是提交空表单时发送的输入元素：

```html
<input class="form-control input-validation-error" type="text" id="ClientName" name="ClientName" value="">
```

标签助手将验证失败的元素添加到 `input-validation-error` 类中，然后可以通过样式设置来向用户突出显示问题。

您可以通过在样式表中定义自定义 CSS 样式来实现这一点，但如果您想使用 Bootstrap 等 CSS 库提供的内置验证样式，则需要额外做一些工作。添加到表单元素的类名无法更改，这意味着需要一些 JavaScript 代码来映射 MVC 使用的名称和 Bootstrap 提供的 CSS 错误类。

**提示**

使用这样的 JavaScript 代码可能会很麻烦，即使在使用 Bootstrap 这样的 CSS 库时，也可能会倾向于使用自定义 CSS 样式。但是，Bootstrap 中用于验证类的颜色可以通过使用主题或自定义包并定义自己的样式来覆盖，这意味着您必须确保对主题的任何更改都与您定义的任何自定义样式的相应更改相匹配。理想情况下，Microsoft 会在 ASP.NET Core MVC 的未来版本中使验证类名可配置，但在此之前，使用 JavaScript 应用 Bootstrap 样式比创建自定义样式表更可靠。

在清单 27-10 中，我向 `MakeBooking` 视图添加了 jQuery 代码，用于查找 `input-validation-error` 类中的元素，定位最近的被分配了 `form-group` 类的父元素，并将该元素添加到 `has-danger` 类中（Bootstrap 使用该类为表单元素设置错误颜色）。

```
@model Appointment

@{ Layout = "_Layout"; }

@section scripts {

$(document).ready(function () {

$("input.input-validation-error")

.closest(".form-group").addClass("has-danger");

});

}

Book an Appointment

Your name:

Appointment Date:

I accept the terms & conditions

Make Booking

Listing 27-10.

Assigning Validation Classes in the MakeBooking.cshtml File in the Views/Home Folder
```

当浏览器完成解析 HTML 文档中的所有元素后，jQuery 代码开始运行，其效果是突出显示那些被分配了 `input-validaton-error` 类的 `input` 元素。你可以通过运行应用程序并提交表单（不填写任何字段）来观察效果，结果如图 27-2 所示。

![A338050_7_En_27_Fig2_HTML.jpg](img/A338050_7_En_27_Fig2_HTML.jpg)

图 27-2. 突出显示验证错误

当你未输入任何数据就提交表单时，所有三个属性的错误都会被突出显示。在用户提交的数据能够被模型浏览器解析并通过 `MakeBooking` 操作方法中的显式验证检查之前，用户将不会看到 `Completed.cshtml` 视图。在此之前，提交表单将导致 `MakeBooking.cshtml` 视图连同当前的验证错误一起被渲染。

显示验证消息

标签助手应用于 `input` 元素的 CSS 类表明表单字段存在问题，但它们并未告知用户具体问题是什么。要向用户提供更多信息，需要使用不同的标签助手，该助手会在视图中添加问题摘要，如清单 27-11 所示。

```
@model Appointment

@{ Layout = "_Layout"; }

@section scripts {

$(document).ready(function () {

$("input.input-validation-error")

.closest(".form-group").addClass("has-danger");

});

}

Book an Appointment

Your name:

Appointment Date:

I accept the terms & conditions

Make Booking

Listing 27-11.

Displaying a Summary in the MakeBooking.cshtml File in the Views/Home Folder
```

`ValidationSummaryTagHelper` 类会检测 `div` 元素上的 `asp-validation-summary` 属性，并通过添加描述操作方法检测到的任何验证错误的消息来响应。`asp-validation-summary` 属性的值来自 `ValidationSummary` 枚举，该枚举定义了表 27-5 中所示的值，我将在稍后演示。

表 27-5. `ValidationSummary` 值

| 名称 | 描述 |
| --- | --- |
| `All` | 此值用于显示所有已记录的验证错误。 |
| `ModelOnly` | 此值用于仅显示整个模型的验证错误，排除为单个属性记录的错误，如“显示模型级消息”部分所述。 |
| `None` | 此值用于禁用标签助手，使其不转换 HTML 元素。 |

如果你运行应用程序并在不做任何更改的情况下提交表单，你可以看到标签助手生成的摘要。此示例的文本颜色由 `text-danger` Bootstrap 类定义，这确保了文本颜色与用于突出显示文本字段的颜色相匹配，如图 27-3 所示。

![A338050_7_En_27_Fig3_HTML.jpg](img/A338050_7_En_27_Fig3_HTML.jpg)

图 27-3. 向用户显示验证摘要

如果你查看浏览器接收到的 HTML，你会看到验证消息已作为列表发送，如下所示：

```
Please enter your name

Please enter a date in the future

You must accept the terms
```

配置默认验证错误消息

我在第 26 章中描述的模型绑定过程在尝试提供调用操作方法所需的数据值时，会执行其自身的验证。要了解其工作原理，请启动应用程序，清除“预约日期”字段的内容，然后提交表单。你会看到显示的一条验证错误消息已更改，并且与传递给操作方法中 `AddModelError` 方法的任何字符串都不匹配。

```
The value '' is invalid
```

当模型绑定过程找不到属性的值，或者找到了值但无法解析时，此消息会被添加到 `ModelStateDictionary` 中。在这种情况下，出现错误是因为表单数据中发送的空字符串无法被解析为 `Appointment` 类的 `Date` 属性的 `DateTime` 对象。

模型绑定器有一组预定义的消息用于验证错误。可以使用 `DefaultModelBindingMessageProvider` 类定义的方法将这些消息替换为自定义消息，如表 27-6 所述。

表 27-6. `DefaultModelBindingMessageProvider` 方法

| 名称 | 描述 |
| --- | --- |
| `SetValueMustNotBeNullAccessor` | 分配给此属性的函数用于在模型属性的值为 `null`（且该属性不可为空）时生成验证错误消息。 |
| `SetMissingBindRequiredValueAccessor` | 分配给此属性的函数用于在请求不包含必需属性的值时生成验证错误消息。 |
| `SetMissingKeyOrValueAccessor` | 分配给此属性的函数用于在字典模型对象所需的数据包含空键或空值时生成验证错误消息。 |
| `SetAttemptedValueIsInvalidAccessor` | 分配给此属性的函数用于在模型绑定系统无法将数据值转换为所需的 C# 类型时生成验证错误消息。 |
| `SetUnknownValueIsInvalidAccessor` | 分配给此属性的函数用于在模型绑定系统无法将数据值转换为所需的 C# 类型时生成验证错误消息。 |
| `SetValueMustBeANumberAccessor` | 分配给此属性的函数用于在数据值无法解析为 C# 数值类型时生成验证错误消息。 |
| `SetValueIsInvalidAccessor` | 分配给此属性的函数用于生成作为最后手段的回退验证错误消息。 |

表中描述的每个方法都接受一个函数，该函数被调用来获取要显示给用户的验证消息。这些方法在 `Startup` 类中用于配置应用程序，如清单 27-12 所示，其中我替换了当值为 `null` 时显示的默认消息。

```csharp
using System;

using System.Collections.Generic;

using System.Linq;

using System.Threading.Tasks;

using Microsoft.AspNetCore.Builder;

using Microsoft.AspNetCore.Hosting;
```

# 在 ASP.NET Core 中自定义模型验证消息

## 替换绑定消息

在 `ModelValidation` 文件夹的 `Startup.cs` 文件中，可以替换默认的模型绑定消息。

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;

namespace ModelValidation {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc().AddMvcOptions(opts =>
                opts.ModelBindingMessageProvider
                    .SetValueMustNotBeNullAccessor(value => "Please enter a value")
            );
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

**清单 27-12.** 在 `ModelValidation` 文件夹的 `Startup.cs` 文件中替换绑定消息

您指定的函数会接收用户提供的值，不过在处理空值时，这个功能并不是特别有用。要查看自定义消息，请重启应用程序，并在清除 `Appointment Date` 字段后提交表单，如图 27-4 所示。

![A338050_7_En_27_Fig4_HTML.jpg](img/A338050_7_En_27_Fig4_HTML.jpg)

**图 27-4.** 更改模型绑定错误消息

## 显示属性级验证消息

虽然自定义错误消息比默认消息更有意义，但它仍然不够有用，因为它没有向用户清晰地指出问题所在。对于这类错误，更有效的方法是将验证错误消息显示在包含问题数据的 HTML 元素旁边。这可以通过使用 `ValidationMessageTag` 标签助手来实现，它会查找带有 `asp-validation-for` 属性的 `span` 元素，该属性用于指定应显示错误消息的模型属性。

在清单 27-13 中，我为表单中的每个 `input` 元素添加了属性级验证消息元素。我还移除了 `scripts` 部分，因为单独的验证消息将提供足够的提示，以指示哪些元素存在验证错误。

```html
@model Appointment
@{ Layout = "_Layout"; }

@section scripts {
    $(document).ready(function () {
        $("input.input-validation-error")
            .closest(".form-group").addClass("has-danger");
    });
}

Book an Appointment
Your name:
Appointment Date:
I accept the terms & conditions
Make Booking
```

**清单 27-13.** 在 `Views/Home` 文件夹的 `MakeBooking.cshtml` 文件中添加属性级消息

由于 `span` 元素是内联显示的，因此需要谨慎处理验证消息的呈现方式，以便用户能清楚知道消息与哪个元素相关。您可以通过运行应用程序并在不输入任何数据的情况下提交表单来查看新验证消息的效果，如图 27-5 所示。

![A338050_7_En_27_Fig5_HTML.jpg](img/A338050_7_En_27_Fig5_HTML.jpg)

**图 27-5.** 使用属性级验证消息

## 显示模型级消息

验证摘要消息似乎是多余的，因为它只是重复了属性级消息，而属性级消息通常对用户更有帮助，因为它们出现在需要解决问题的表单元素旁边。但摘要有一个有用的技巧，即能够显示适用于整个模型而不仅仅是单个属性的消息。这意味着您可以报告由多个属性组合产生的错误，例如，当某个特定日期只有与特定名称组合时才有效。

在清单 27-14 中，我添加了一个验证检查，以防止名为 Joe 的客户在星期一预约。

```csharp
using System;
using Microsoft.AspNetCore.Mvc;
using ModelValidation.Models;
using Microsoft.AspNetCore.Mvc.ModelBinding;

namespace ModelValidation.Controllers {
    public class HomeController : Controller {
        public IActionResult Index() =>
            View("MakeBooking", new Appointment() { Date = DateTime.Now });

        [HttpPost]
        public ViewResult MakeBooking(Appointment appt) {
            if (string.IsNullOrEmpty(appt.ClientName)) {
                ModelState.AddModelError(nameof(appt.ClientName),
                    "Please enter your name");
            }
            if (ModelState.GetValidationState("Date")
                == ModelValidationState.Valid && DateTime.Now > appt.Date) {
                ModelState.AddModelError(nameof(appt.Date),
                    "Please enter a date in the future");
            }
            if (!appt.TermsAccepted) {
                ModelState.AddModelError(nameof(appt.TermsAccepted),
                    "You must accept the terms");
            }
            if (ModelState.GetValidationState(nameof(appt.Date))
                == ModelValidationState.Valid
                && ModelState.GetValidationState(nameof(appt.ClientName))
                    == ModelValidationState.Valid
                && appt.ClientName.Equals("Joe", StringComparison.OrdinalIgnoreCase)
                && appt.Date.DayOfWeek == DayOfWeek.Monday) {
                ModelState.AddModelError("",
                    "Joe cannot book appointments on Mondays");
            }
            if (ModelState.IsValid) {
                return View("Completed", appt);
            } else {
                return View();
            }
        }
    }
}
```

**清单 27-14.** 在 `Controllers` 文件夹的 `HomeController.cs` 文件中执行模型级验证

这段代码看起来比实际更复杂，这正是数据验证的本质。在检查指定日期是否为 `Monday` 以及 `ClientName` 属性是否为 `Joe` 之前，我通过检查模型状态来确保已收到有效的 `ClientName` 和 `Date` 值。如果 Joe 试图预约星期一，那么我调用 `AddModelError` 方法，并使用空字符串 (`""`) 作为第一个参数，这表明该错误适用于整个模型，而不仅仅是单个属性。

在清单 27-15 中，我将 `asp-validation-summary` 属性的值更改为 `ModelOnly`，这会排除属性级错误，这意味着摘要将只显示适用于整个模型的错误。

```html
@model Appointment
@{ Layout = "_Layout"; }

@section scripts {
    $(document).ready(function () {
        $("input.input-validation-error")
            .closest(".form-group").addClass("has-danger");
    });
}

Book an Appointment
Your name:
Appointment Date:
I accept the terms & conditions
Make Booking
```

## 清单 27-15. 在 `Views/Home` 文件夹的 `MakeBooking.cshtml` 文件中显示模型级错误

您可以通过运行应用程序，在 `ClientName` 字段中输入 Joe，并选择一个您知道是星期一的日期（例如 01/18/2027）来查看效果。提交表单后，您将看到如图 27-6 所示的响应。

![A338050_7_En_27_Fig6_HTML.jpg](img/A338050_7_En_27_Fig6_HTML.jpg)

`图 27-6.` 使用模型级和属性级验证消息

## 使用元数据指定验证规则

将验证逻辑放入操作方法的一个问题是，它最终会在每个接收用户输入的操作方法中被重复。为了帮助减少重复，验证过程支持使用属性直接在模型类中表达模型验证规则，从而确保无论使用哪个操作方法处理请求，都会应用同一组验证规则。

在清单 27-16 中，我将属性应用于 `Appointment` 类，以强制执行我在上一节中使用的那组属性级验证规则。

```csharp
using System;
using System.ComponentModel.DataAnnotations;

namespace ModelValidation.Models {
    public class Appointment {
        [Required]
        [Display(Name = "name")]
        public string ClientName { get; set; }

        [UIHint("Date")]
        [Required(ErrorMessage = "Please enter a date")]
        public DateTime Date { get; set; }

        [Range(typeof(bool), "true", "true", ErrorMessage = "You must accept the terms")]
        public bool TermsAccepted { get; set; }
    }
}
```

`清单 27-16：在 Models 文件夹的 Appointment.cs 文件中应用验证特性`

我在清单中使用了两个验证特性：`Required` 和 `Range`。`Required` 特性指定如果用户未为属性提交值，则视为验证错误。`Range` 特性指定可接受值的子集。表 27-7 显示了 MVC 应用程序中可用的内置验证特性集。

### 表 27-7：内置验证特性

| 特性 | 示例 | 描述 |
| --- | --- | --- |
| `Compare` | `[Compare("OtherProperty")]` | 此特性确保属性必须具有相同的值，当您要求用户两次提供相同信息（例如电子邮件地址或密码）时非常有用。 |
| `Range` | `[Range(10, 20)]` | 此特性确保数值（或任何实现 `IComparable` 的属性类型）不超过指定的最小值和最大值。要仅指定一侧的边界，请使用 `MinValue` 或 `MaxValue` 常量——例如，`[Range(int.MinValue, 50)]`。 |
| `RegularExpression` | `[RegularExpression("pattern")]` | 此特性确保字符串值与指定的正则表达式模式匹配。请注意，模式必须匹配用户提供的整个值，而不仅仅是其中的子字符串。默认情况下，它区分大小写匹配，但您可以通过应用 `(?i)` 修饰符使其不区分大小写——即 `[RegularExpression("(?i)mypattern")]`。 |
| `Required` | `[Required]` | 此特性确保值不为空或仅由空格组成的字符串。如果您希望将空白视为有效，请使用 `[Required(AllowEmptyStrings = true)]`。 |
| `StringLength` | `[StringLength(10)]` | 此特性确保字符串值不超过指定的最大长度。您还可以指定最小长度：`[StringLength(10, MinimumLength=2)]`。 |

所有验证特性都支持通过设置 `ErrorMessage` 属性的值来指定自定义错误消息，如下所示：

```csharp
...
[UIHint("Date")]
[Required(ErrorMessage = "Please enter a date")]
public DateTime Date { get; set; }
...
```

如果没有自定义错误消息，则将使用默认消息，但这些消息往往会透露模型类的细节，除非您同时使用 `Display` 特性（正如我对 `ClientName` 属性所做的组合），否则这些细节对用户来说毫无意义。

```csharp
...
[Required]
[Display(Name = "name")]
public string ClientName { get; set; }
...
```

`Required` 特性生成的默认消息反映了使用 `Display` 特性指定的名称，因此不会向用户透露属性的名称。

要使这种验证一致地工作，需要一些注意。例如，考虑应用于 `TermsAccepted` 属性的这个特性：

```csharp
...
[Range(typeof(bool), "true", "true", ErrorMessage="You must accept the terms")]
public bool TermsAccepted { get; set; }
...
```

我想确保用户选中复选框以接受条款。我不能使用 `Required` 特性，因为如果用户未选中单选按钮，浏览器将为该属性发送 `false` 值。为了解决这个问题，我使用了 `Range` 特性的一个功能，该功能允许我提供一个 `Type` 并将上下限指定为字符串值。通过将两个边界都设置为 `true`，我为使用复选框编辑的 `bool` 属性创建了等效于 `Required` 特性的功能。可能需要一些实验来确保验证特性和浏览器发送的数据能够协同工作。

在模型类上使用验证特性意味着控制器中的操作方法可以简化，如清单 27-17 所示。

```csharp
using System;
using Microsoft.AspNetCore.Mvc;
using ModelValidation.Models;
using Microsoft.AspNetCore.Mvc.ModelBinding;

namespace ModelValidation.Controllers {
    public class HomeController : Controller {
        public IActionResult Index() =>
            View("MakeBooking", new Appointment() { Date = DateTime.Now });

        [HttpPost]
        public ViewResult MakeBooking(Appointment appt) {
            if (ModelState.GetValidationState(nameof(appt.Date))
                == ModelValidationState.Valid
                && ModelState.GetValidationState(nameof(appt.ClientName))
                == ModelValidationState.Valid
                && appt.ClientName.Equals("Joe", StringComparison.OrdinalIgnoreCase)
                && appt.Date.DayOfWeek == DayOfWeek.Monday) {
                ModelState.AddModelError("",
                    "Joe cannot book appointments on Mondays");
            }

            if (ModelState.IsValid) {
                return View("Completed", appt);
            } else {
                return View();
            }
        }
    }
}
```

## 创建自定义属性验证特性

通过创建实现 `IModelValidator` 接口的特性，可以扩展验证过程。为了演示，我创建了一个 `Infrastructure` 文件夹，并在其中添加了一个名为 `MustBeTrueAttribute.cs` 的类文件，其中定义了清单 27-18 所示的类。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using Microsoft.AspNetCore.Mvc.ModelBinding.Validation;

namespace ModelValidation.Infrastructure {
    public class MustBeTrueAttribute : Attribute, IModelValidator {
        public bool IsRequired => true;
        public string ErrorMessage { get; set; } = "This value must be true";

        public IEnumerable<ModelValidationResult> Validate(
            ModelValidationContext context) {
            bool? value = context.Model as bool?;
            if (!value.HasValue || value.Value == false) {
                return new List<ModelValidationResult> {
                    new ModelValidationResult("", ErrorMessage)
                };
            } else {
                return Enumerable.Empty<ModelValidationResult>();
            }
        }
    }
}
```

*清单 27-18：`Infrastructure` 文件夹中 `MustBeTrueAttribute.cs` 文件的内容*

`IModelValidator` 接口定义了一个 `IsRequired` 属性，用于指示此类的验证是否是必需的（这有点误导，因为此属性返回的值仅用于对验证特性进行排序，以便先执行必需的验证）。`Validate` 方法用于执行验证，并通过 `ModelValidationContext` 类的实例接收信息，其最有用的属性在表 27-8 中描述。

**表 27-8：有用的 `ModelValidationContext` 类**

| 名称 | 描述 |
| --- | --- |
| `Model` | 此属性返回要验证的属性值，在示例中为 `TermsAccepted` 属性的值。 |
| `Container` | 此属性返回包含该属性的对象，在示例中为 `Appointment` 对象。 |
| `ActionContext` | 此属性返回一个 `ActionContext` 对象，该对象提供上下文数据并描述将处理请求的操作方法。 |
| `ModelMetadata` | 此属性返回一个 `ModelMetadata` 对象，该对象详细描述正在验证的模型类。 |

`Validate` 方法返回一个 `ModelValidationResult` 对象的序列，每个对象描述一个单独的验证错误。在示例属性中，如果模型值不为 `true`，则创建一个 `ModelValidationResult`。`ModelValidationResult` 构造函数的第一个参数是与错误关联的属性名称，在验证单个属性时指定为空字符串。第二个参数是向用户显示的错误消息。在清单 27-19 中，我用自定义属性替换了 `Range` 属性。

```csharp
using System;
using System.ComponentModel.DataAnnotations;
using ModelValidation.Infrastructure;

namespace ModelValidation.Models {
    public class Appointment {
        [Required]
        [Display(Name = "name")]
        public string ClientName { get; set; }

        [UIHint("Date")]
        [Required(ErrorMessage = "Please enter a date")]
        public DateTime Date { get; set; }

        [MustBeTrue(ErrorMessage = "You must accept the terms")]
        public bool TermsAccepted { get; set; }
    }
}
```

使用自定义验证属性的结果与使用 `Range` 属性完全相同，但自定义属性的目的在阅读代码时更加明显。

## 执行客户端验证

到目前为止，我演示的验证技术都是服务器端验证的示例。这意味着用户将其数据提交到服务器，服务器验证数据并发回验证结果（要么成功处理数据，要么返回需要更正的错误列表）。

在 Web 应用程序中，用户通常期望立即获得验证反馈——无需向服务器提交任何内容。这被称为客户端验证，并使用 JavaScript 实现。用户输入的数据在发送到服务器之前进行验证，为用户提供即时反馈和纠正任何问题的机会。

MVC 支持非侵入式客户端验证。术语“非侵入式”意味着验证规则使用添加到视图生成的 HTML 元素的属性来表达。这些属性由作为 MVC 一部分包含的 JavaScript 库解释，该库进而配置执行实际验证工作的 jQuery Validation 库。在以下部分中，我将向您展示内置验证支持的工作原理，并演示如何扩展功能以提供自定义客户端验证。

### 提示

客户端验证侧重于验证单个属性。实际上，使用 MVC 附带的内置支持很难设置模型级别的客户端验证。为此，大多数 MVC 应用程序对属性级别的问题使用客户端验证，并依赖服务器端验证来处理整个模型。

第一步是使用 Bower 向应用程序添加新的 JavaScript 包，如清单 27-20 所示。

```json
{
  "name": "asp.net",
  "private": true,
  "dependencies": {
    "bootstrap": "4.0.0-alpha.6",
    "jquery": "3.2.1",
    "jquery-validation": "1.17.0",
    "jquery-validation-unobtrusive": "3.2.6"
  }
}
```

使用客户端验证意味着向视图添加三个 JavaScript 文件：jQuery 库、jQuery 验证库和 Microsoft 非侵入式验证库，所有这些都显示在清单 27-21 中。

### 提示

Bower 工具并不总是能正确安装验证包。如果您发现 `wwwroot/lib` 文件夹不包含所需的文件，请删除 `wwwroot/lib` 及其内容。打开一个新的 PowerShell 窗口，导航到项目文件夹，并依次运行 `bower cache clean` 和 `bower install` 以下载验证包的新副本。

```html
@model Appointment
@{ Layout = "_Layout"; }

@section scripts {
    <script src="~/lib/jquery/jquery.js"></script>
    <script src="~/lib/jquery-validation/dist/jquery.validate.js"></script>
    <script src="~/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.js"></script>
}

<h2>Book an Appointment</h2>

<div asp-validation-summary="All"></div>

<form asp-action="BookAppointment" method="post">
    <div>
        <label>Your name:</label>
        <input asp-for="ClientName" />
    </div>
    <div>
        <label>Appointment Date:</label>
        <input asp-for="Date" />
    </div>
    <div>
        <label>I accept the terms & conditions</label>
        <input asp-for="TermsAccepted" />
    </div>
    <button type="submit">Make Booking</button>
</form>
```

文件必须按照显示的顺序添加。当标签助手转换 `input` 元素时，它们会检查应用于模型类属性的验证属性，并将属性添加到输出元素。如果您运行应用程序并检查发送到浏览器的 HTML，您将看到类似这样的元素：

```html
<input class="form-control" data-val="true" data-val-required="The name field is required." id="ClientName" name="ClientName" type="text" value="" />
```

JavaScript 代码查找具有 `data-val` 属性的元素，并在用户提交表单时在浏览器中执行本地验证，而无需向服务器发送 HTTP 请求。您可以通过运行应用程序并在使用 F12 工具时提交表单来查看效果，注意即使没有向服务器发送 HTTP 请求，也会显示验证错误消息。

## 避免与浏览器验证冲突

某些 HTML5 浏览器支持基于应用于 `input` 元素的属性的简单客户端验证。总体思路是，例如，应用了 `required` 属性的 `input` 元素将导致浏览器在用户尝试提交表单而未提供值时显示验证错误。

如果您像我一样从模型生成表单元素，则不会遇到浏览器验证问题，因为 MVC 生成并使用数据属性来表示验证规则（例如，必须具有值的 `input` 元素使用 `data-val-required` 属性表示，浏览器无法识别该属性）。

但是，如果您无法完全控制应用程序中的标记，则可能会遇到问题，这种情况通常发生在您传递其他地方生成的内容时。结果是 jQuery 验证和浏览器验证都可以对表单进行操作，这只会让用户感到困惑。为避免此问题，您可以将`novalidate`属性添加到`form`元素。

MVC 客户端验证的一个不错的功能是，用于指定验证规则的相同属性在客户端和服务器端都适用。这意味着来自不支持 JavaScript 的浏览器的数据与支持 JavaScript 的浏览器受到相同的验证，无需任何额外工作。然而，这确实意味着自定义验证属性不支持客户端验证，因为 JavaScript 代码无法在客户端实现自定义逻辑。换句话说，如果您想使用客户端验证，则需要坚持使用表 27-7 中描述的内置属性。

## MVC 客户端验证与 jQuery 验证

### MVC 客户端验证功能

MVC 客户端验证功能构建于 `jQuery Validation` 库之上。如果你愿意，可以直接使用 `Validation` 库而忽略 MVC 功能。`Validation` 库灵活且功能丰富，即使只是为了了解如何自定义 MVC 功能以充分利用可用的验证选项，也值得深入探索。我在同样由 Apress 出版的《`Pro jQuery 2.0`》一书中深入介绍了 `jQuery Validation` 库。

## 执行远程验证

本章介绍的最后一个验证功能是远程验证。这是一种客户端验证技术，它会调用服务器上的操作方法执行验证。

远程验证的一个常见示例是，在用户名必须唯一的应用程序中，当用户提交数据并执行客户端验证时，检查用户名是否可用。作为此过程的一部分，会向服务器发送一个 Ajax 请求，以验证所请求的用户名。如果用户名已被占用，则会显示验证错误，以便用户输入其他值。

这看起来可能像常规的服务器端验证，但这种方法有一些好处。首先，只有部分属性会进行远程验证；客户端验证的优势仍然适用于用户输入的所有其他数据值。其次，请求相对轻量，专注于验证，而不是处理整个模型对象。

第三个区别是远程验证在后台执行。用户无需点击提交按钮，然后等待新视图渲染并返回。这带来了更灵敏的用户体验，尤其是在浏览器和服务器之间网络较慢的情况下。

话虽如此，远程验证是一种折中方案。它在客户端验证和服务器端验证之间取得了平衡，但确实需要向应用程序服务器发送请求，并且验证速度不如常规客户端验证快。

使用远程验证的第一步是创建一个能够验证模型属性的操作方法。我将验证 `Appointment` 模型的 `Date` 属性，以确保预约的日期是将来的。（这是本章开头使用的原始验证规则之一，但无法使用标准客户端验证功能进行验证。）清单 27-22 展示了向 `Home` 控制器添加 `ValidateDate` 操作方法。

```
using System;
using Microsoft.AspNetCore.Mvc;
using ModelValidation.Models;
using Microsoft.AspNetCore.Mvc.ModelBinding;
namespace ModelValidation.Controllers {
public class HomeController : Controller {
public IActionResult Index() =>
View("MakeBooking", new Appointment() { Date = DateTime.Now });
[HttpPost]
public ViewResult MakeBooking(Appointment appt) {
if (ModelState.GetValidationState(nameof(appt.Date))
== ModelValidationState.Valid
&& ModelState.GetValidationState(nameof(appt.ClientName))
== ModelValidationState.Valid
&& appt.ClientName.Equals("Joe", StringComparison.OrdinalIgnoreCase)
&& appt.Date.DayOfWeek == DayOfWeek.Monday) {
ModelState.AddModelError("",
"Joe cannot book appointments on Mondays");
}
if (ModelState.IsValid) {
return View("Completed", appt);
} else {
return View();
}
}
public JsonResult ValidateDate(string Date) {
DateTime parsedDate;
if (!DateTime.TryParse(Date, out parsedDate)) {
return Json("Please enter a valid date (mm/dd/yyyy)");
} else if (DateTime.Now > parsedDate) {
return Json("Please enter a date in the future");
} else {
return Json(true);
}
}
}
}
```

清单 27-22. 在 Controllers 文件夹的 `HomeController.cs` 文件中添加一个操作

支持远程验证的操作方法必须返回 `JsonResult` 类型，这告诉 MVC 我正在处理 JSON 数据，如第 20 章所述。除了结果之外，验证操作方法必须定义一个参数，其名称与被验证的数据字段名称相同；在本例中为 `Date`。在操作方法内部，通过将值解析为 `DateTime` 对象并检查其是否是将来的日期来执行验证。

### 提示

我本可以利用模型绑定，使操作方法的参数成为 `DateTime` 对象，但这样做意味着如果用户输入了无意义的值（例如 `apple`），验证方法将不会被调用。这是因为模型绑定器无法从 `apple` 创建 `DateTime` 对象，并在尝试时抛出异常。远程验证功能无法表达该异常，因此会被静默丢弃。这会产生不幸的效果，即不会高亮显示数据字段，从而造成用户输入的值是有效的印象。作为一般规则，远程验证的最佳方法是接受操作方法中的 `string` 参数，并显式执行任何类型转换、解析或模型绑定。

我使用 `Json` 方法表达验证结果，该方法创建一个 JSON 格式的结果，客户端远程验证脚本可以解析和处理该结果。如果值有效，则将 `true` 作为参数传递给 `Json` 方法，如下所示：

```
...
return Json(true);
...
```

如果存在问题，则将用户应看到的验证错误消息作为参数传递，如下所示：

```
...
return Json("Please enter a date in the future");
...
```

要使用远程验证方法，我将 `Remote` 属性应用于模型类中的属性，如清单 27-23 所示。

```
using System;
using System.ComponentModel.DataAnnotations;
using ModelValidation.Infrastructure;
using Microsoft.AspNetCore.Mvc;
namespace ModelValidation.Models {
public class Appointment {
[Required]
[Display(Name = "name")]
public string ClientName { get; set; }
[UIHint("Date")]
[Required(ErrorMessage = "Please enter a date")]
[Remote("ValidateDate", "Home")]
public DateTime Date { get; set; }
[MustBeTrue(ErrorMessage = "You must accept the terms")]
public bool TermsAccepted { get; set; }
}
}
```

清单 27-23. 在 Models 文件夹的 `Appointment.cs` 文件中使用 `Remote` 属性

该属性的参数是操作名称和控制器名称，用于生成 JavaScript 验证库将调用的 URL 以执行验证——在本例中，是 `Home` 控制器上的 `ValidateDate` 操作。

你可以通过启动应用程序、导航到 `/Home` URL 并输入一个过去的日期来查看远程验证的工作原理。当你选择一个值并且焦点移动到另一个元素时，将显示验证消息，如图 27-8 所示。

### 警告

# 远程验证

当用户首次提交表单时，`验证操作方法`将被调用，之后每次编辑数据时都会再次调用。对于文本输入元素，每次按键都会导致对服务器的调用。对于某些应用程序，这可能是大量的请求，在指定应用程序在生产环境中所需的服务器容量和带宽时必须考虑到这一点。此外，你可能选择不对验证成本较高的属性使用`远程验证`（例如，如果你必须查询速度较慢的服务器以确定用户名是否唯一）。

![A338050_7_En_27_Fig8_HTML.jpg](img/A338050_7_En_27_Fig8_HTML.jpg)
*图 27-8. 执行远程验证*

## 总结