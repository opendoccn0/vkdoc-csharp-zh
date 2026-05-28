# 创建混合控制器/视图组件类

视图组件通常提供由控制器深入处理的功能的摘要或快照。例如，对于汇总购物车的视图组件，通常会有一个链接指向一个控制器，该控制器提供购物车中产品的详细列表，并可用于结账和完成购买。

在这种情况下，你可以创建一个既是控制器又是视图组件的类，这有助于将相关功能分组在一起，并减少代码重复。为了演示，我在 `Controllers` 文件夹中添加了一个名为 `CityController.cs` 的类文件，并用它来定义清单 22-30 中所示的控制器。

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.ViewComponents;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using UsingViewComponents.Models;
namespace UsingViewComponents.Controllers {
[ViewComponent(Name = "ComboComponent")]
public class CityController : Controller {
private ICityRepository repository;
public CityController(ICityRepository repo) {
repository = repo;
}
public ViewResult Create() => View();
[HttpPost]
public IActionResult Create(City newCity) {
repository.AddCity(newCity);
return RedirectToAction("Index", "Home");
}
public IViewComponentResult Invoke() => new ViewViewComponentResult() {
ViewData = new ViewDataDictionary<IEnumerable<City>>(ViewData,
repository.Cities)
};
}
}
```

清单 22-30. `Controllers` 文件夹中 `CityController.cs` 文件的内容

`ViewComponent` 属性应用于那些不继承自 `ViewComponent` 基类且名称不以 `ViewComponent` 结尾的类，这意味着正常的发现过程通常不会将该类归类为视图组件。`Name` 属性设置了在父视图中使用 `@Component.Invoke` 表达式应用该类时，可以引用该类的名称。在此示例中，我使用 `Name` 属性将类的视图组件部分的名称设置为 `ComboComponent`。此名称将用于调用视图组件，并用于定位其视图。

由于混合类不继承自 `ViewComponent` 基类，因此它们无法使用创建 `IViewComponentResult` 对象的便捷方法，这意味着我必须直接创建 `ViewViewComponentResult` 对象，就像在 POCO 视图组件中需要做的那样。

## 创建混合视图

混合类需要两套视图：一套在类用作控制器时渲染，另一套在类用作视图组件时渲染。首先，我创建了 `Views/City` 文件夹，并添加了一个名为 `Create.cshtml` 的视图文件，其内容如清单 22-31 所示。

```cshtml
@model City

@{
ViewData["Title"] = "Create City";
Layout = "_Layout";
}

名称：
国家：
人口：
创建
取消
```

清单 22-31. `Views/City` 文件夹中 `Create.cshtml` 文件的内容

该视图提供了一个用于创建新 `City` 对象的简单表单。`创建`按钮向 `City` 控制器的 `Create` 操作发送 `POST` 请求，而`取消`按钮则向 `Home` 控制器的 `Index` 操作发送 `GET` 请求。

接下来，我创建了 `Views/Shared/Components/ComboComponent` 文件夹，并添加了一个名为 `Default.cshtml` 的视图文件，其内容如清单 22-32 所示。我将该分部视图放在 `Views/Shared` 文件夹中，因为使用该视图组件的控制器将包含在用于定位视图的路径中。

```cshtml
@model IEnumerable<City>

最大城市：
@Model.OrderByDescending(c => c.Population).First().Name

创建城市
```

清单 22-32. `Views/Shared/Components/ComboComponent` 文件夹中 `Default.cshtml` 文件的内容

该分部视图接收一个 `City` 对象序列，并使用 LINQ 对其进行排序，以选择 `Population` 值最大的那个。还有一个锚点元素，格式化为按钮样式，指向 `City` 控制器的 `Create` 操作。

**提示**

请注意，在清单 22-32 中，我为 `a` 元素显式指定了 `City` 控制器。URL 是使用父视图提供的上下文数据生成的，这意味着默认控制器是处理请求的控制器，而不是同时作为视图组件的那个控制器。如果我省略了 `asp-controller` 属性，链接将指向 `Home` 控制器的 `Create` 方法。

## 应用混合类

最后一步是使用 `ViewComponent` 属性指定的名称，在共享布局中将混合类作为视图组件应用，如清单 22-33 所示。

```cshtml
@ViewBag.Title

产品

@await Component.InvokeAsync("ComboComponent")

@RenderBody()
```

清单 22-33. 在 `_Layout.cshtml` 文件中应用混合类

结果是一个由自身集成控制器支持的视图组件（或者，如果你愿意，也可以说是一个拥有自身集成视图组件的控制器）。如果你运行应用程序，你会看到 `London` 被列为人口最多的城市。点击`创建城市`按钮，你将看到一个表单，允许你向应用程序添加新的 `City`。填写并提交表单后，控制器将接收数据，更新存储库，并将浏览器重定向到应用程序的默认 URL。如果你添加的 `City` 人口超过存储库中的其他城市，那么视图组件的输出将会改变，如图 22-9 所示。

![A338050_6_En_22_Fig9_HTML.jpg](img/A338050_6_En_22_Fig9_HTML.jpg)

图 22-9. 使用混合控制器/视图组件类

# 总结

本章介绍了视图组件，这是 ASP.NET Core MVC 中的一个新特性，取代了之前 MVC 版本中的子操作功能。我演示了如何创建 POCO 视图组件以及如何使用 `ViewComponent` 基类，并向你展示了视图组件可以产生的三种不同类型的结果，包括选择用于包含在父视图中的分部视图。在本章的最后，我演示了如何向控制器类添加视图组件功能，以减少代码重复并简化应用程序。在下一章中，我将介绍标签助手，它用于转换视图中的 HTML 元素。

# 23. 理解标签助手

标签助手是 ASP.NET Core MVC 中引入的一个新特性，它们是用于转换视图中 HTML 元素的 C# 类。标签助手的常见用途包括：使用应用程序的路由配置为表单生成 URL、确保特定类型的元素样式一致，以及用常用的内容片段替换自定义的简写元素。在本章中，我将描述标签助手的工作原理，以及如何创建和应用自定义标签助手。在第 24 章中，我将介绍支持 HTML 表单的内置标签助手，在第 25 章中，我将介绍 MVC 提供的其他内置标签助手。表 23-1 将标签助手置于上下文中。

**表 23-1.** 标签助手上下文

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 标签助手是操作 HTML 元素的类，可以以某种方式更改它们、用附加内容补充它们，或者完全用新内容替换它们。 |
| 它们为什么有用？ | 标签助手允许使用 C# 逻辑生成或转换视图内容，确保发送给客户端的 HTML 反映应用程序的状态。 |
| 如何使用它们？ | 应用标签助手的 HTML 元素是根据类的名称或通过使用 `HTMLTargetElement` 属性来选择的。当视图被渲染时，元素会被标签助手转换，并包含在发送给客户端的 HTML 中。 |
| 是否有任何陷阱或限制？ | 很容易过度使用标签助手生成复杂的 HTML 内容部分，而使用视图组件（如第 22 章所述）更容易实现这一点。 |
| 是否有替代方案？ | 你不必使用标签助手，但它们使得在 MVC 应用程序中生成复杂的 HTML 变得容易。 |
| 自 MVC 5 以来它们有变化吗？ | 标签助手是 ASP.NET Core MVC 中的新增功能，取代了 HTML 助手提供的功能。 |

表 23-2 总结了本章内容。

**表 23-2.** 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 转换 HTML 元素 | 创建一个标签助手，并使用 `@addTagHelper` 表达式在视图或视图导入文件中注册它 | 1–13 |
| 管理标签助手的范围 | 使用 `HtmlTargetElement` 属性 | 14–18 |
| 支持简写元素 | 使用 `TagHelperOutput` 对象生成替换元素 | 19, 20 |
| 在目标元素周围或内部插入内容 | 使用 `TagHelperOutput` 类提供的 Pre- 和 Post- 属性 | 21–24 |
| 在标签助手中接收上下文数据 | 使用 `ViewContext` 和 `HtmlAttributeNotBound` 属性装饰属性 | 25, 26 |
| 访问视图模型 | 使用 `ModelExpression` 属性 | 27, 28 |
| 协调标签助手 | 使用 `TagHelperContext.Items` 属性 | 29, 30 |
| 抑制元素 | 使用 `SuppressOutput` 方法 | 31, 32 |

## 准备示例项目

在本章中，我使用 ASP.NET Core Web 应用程序（.NET Core）模板创建了一个名为 `Cities` 的新空项目。我将所需的 NuGet 包添加到了 `project.json` 文件的 `dependencies` 部分，并在 `tools` 部分设置了 Razor 工具，如清单 23-1 所示。我移除了本章不需要的部分。

```json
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
    "Microsoft.AspNetCore.Server.IISIntegration.Tools": "1.0.0-preview2-final",
    "Microsoft.AspNetCore.Razor.Tools": "1.0.0-preview2-final"
  },
  "frameworks": {
    "netcoreapp1.0": {
      "imports": ["dotnet5.6", "portable-net45+win8"]
    }
  },
  "buildOptions": {
    "emitEntryPoint": true,
    "preserveCompilationContext": true
  },
  "runtimeOptions": {
    "configProperties": { "System.GC.Server": true }
  }
}
```

清单 23-1. 在 `project.json` 文件中添加包

### 创建模型和仓库

我创建了 `Models` 文件夹，添加了一个名为 `City.cs` 的文件，并用它定义了清单 23-2 中所示的类。

```csharp
namespace Cities.Models {
    public class City {
        public string Name { get; set; }
        public string Country { get; set; }
        public int? Population { get; set; }
    }
}
```

清单 23-2. `Models` 文件夹中 `City.cs` 文件的内容

为了为 `City` 对象创建一个仓库，我在 `Models` 文件夹中添加了一个名为 `Repository.cs` 的类文件，并用它定义了清单 23-3 中所示的接口和实现类。

```csharp
using System.Collections.Generic;

namespace Cities.Models {
    public interface IRepository {
        IEnumerable<City> Cities { get; }
        void AddCity(City newCity);
    }

    public class MemoryRepository : IRepository {
        private List<City> cities = new List<City> {
            new City { Name = "London", Country = "UK", Population = 8539000},
            new City { Name = "New York", Country = "USA", Population = 8406000 },
            new City { Name = "San Jose", Country = "USA", Population = 998537 },
            new City { Name = "Paris", Country = "France", Population = 2244000 }
        };

        public IEnumerable<City> Cities => cities;

        public void AddCity(City newCity) {
            cities.Add(newCity);
        }
    }
}
```

清单 23-3. `Models` 文件夹中 `Repository.cs` 文件的内容

## 创建控制器、布局和视图

本章的示例只需要一个控制器。我创建了 `Controllers` 文件夹，添加了一个名为 `HomeController.cs` 的类文件，并用它定义了清单 23-4 中所示的控制器。

```csharp
using Microsoft.AspNetCore.Mvc;
using Cities.Models;

namespace Cities.Controllers {
    public class HomeController : Controller {
        private IRepository repository;

        public HomeController(IRepository repo) {
            repository = repo;
        }

        public ViewResult Index() => View(repository.Cities);
        public ViewResult Create() => View();

        [HttpPost]
        public IActionResult Create(City city) {
            repository.AddCity(city);
            return RedirectToAction("Index");
        }
    }
}
```

清单 23-4. `Controllers` 文件夹中 `HomeController.cs` 文件的内容

该控制器提供了一个 `Index` 操作，用于列出仓库中的对象，以及一对 `Create` 方法，允许用户通过表单创建新的 `City` 对象，遵循与前面章节示例相同的模式。

此应用程序中的视图将使用共享布局。我创建了 `Views/Shared` 文件夹，在 `Views/Shared` 文件夹中添加了一个名为 `_Layout.cshtml` 的布局文件，并添加了清单 23-5 中所示的标记。

> **注意**
>
> 由于本章旨在演示标签助手的工作原理，示例应用的布局和视图仅使用标准 HTML 元素编写，这些元素将在引入不同标签助手时被替换。

```html
<html>
<head>
    <title>Cities</title>
</head>
<body>
    @RenderBody()
</body>
</html>
```

清单 23-5. `Views/Shared` 文件夹中 `_Layout.cshtml` 文件的内容

接下来，我创建了 `Views/Home` 文件夹，并添加了一个名为 `Index.cshtml` 的文件，其标记如清单 23-6 所示。

```html
@model IEnumerable<City>
@{  Layout = "_Layout"; }

<table>
    <thead>
        <tr><th>名称</th><th>国家</th><th>人口</th></tr>
    </thead>
    <tbody>
        @foreach (var city in Model) {
            <tr>
                <td>@city.Name</td>
                <td>@city.Country</td>
                <td>@city.Population?.ToString("#,###")</td>
            </tr>
        }
    </tbody>
</table>
<a asp-action="Create">创建</a>
```

清单 23-6. `Views/Home` 文件夹中 `Index.cshtml` 文件的内容

此视图使用 `City` 对象序列填充表格，并包含一个指向 `/Home/Create` URL 的 `a` 元素，该元素使用 `Bootstrap` 样式化为按钮。对于第二个视图，我向 `Views/Home` 文件夹添加了一个名为 `Create.cshtml` 的文件，其标记如清单 23-7 所示。

```html
@model City
@{  Layout = "_Layout"; }

<form asp-action="Create" method="post">
    <div>
        <label>名称：</label>
        <input asp-for="Name" />
    </div>
    <div>
        <label>国家：</label>
        <input asp-for="Country" />
    </div>
    <div>
        <label>人口：</label>
        <input asp-for="Population" />
    </div>
    <button type="submit">添加</button>
    <a asp-action="Index">取消</a>
</form>
```

清单 23-7. `Views/Home` 文件夹中 `Create.cshtml` 文件的内容

我在 `Views` 文件夹中创建了一个名为 `_ViewImports.cshtml` 的视图导入文件，并添加了清单 23-8 中所示的表达式。这使我无需使用命名空间即可引用 `Models` 文件夹中的类。

```csharp
@using Cities.Models
```

清单 23-8. `Views` 文件夹中 `_ViewImports.cshtml` 文件的内容

此示例中的视图依赖于 `Bootstrap` CSS 包。为了将 `Bootstrap` 添加到示例项目，我使用了 `Bower` 配置文件项模板，在项目的根文件夹中创建了一个名为 `bower.json` 的文件，并将清单 23-9 中所示的包添加到 `dependencies` 部分。

```json
{
    "name": "asp.net",
    "private": true,
    "dependencies": {
        "bootstrap": "3.3.6"
    }
}
```

清单 23-9. 在 `bower.json` 文件中添加 `Bootstrap`

## 配置应用程序

最后的准备步骤是配置应用程序，如清单 23-10 所示。这与本书本部分所有示例项目中一直使用的基本配置相同，只是额外使用单例生命周期将存储库注册为服务。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Cities.Models;

namespace Cities {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddSingleton<IRepository, Repository>();
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app) {
            app.UseStatusCodePages();
            app.UseDeveloperExceptionPage();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

清单 23-10. `Startup.cs` 文件的内容

如果运行应用程序，你将看到存储库默认创建的 `City` 对象列表。单击“创建”按钮，填写表单，然后单击“添加”按钮；一个新对象将被添加到存储库中，如图 23-1 所示。

![A338050_6_En_23_Fig1_HTML.jpg](img/A338050_6_En_23_Fig1_HTML.jpg)

图 23-1. 运行应用程序

## 创建标签助手

与许多 MVC 功能一样，理解标签助手的最佳方式是创建一个，这可以揭示它们如何运作以及如何融入应用程序。在接下来的章节中，我将逐步介绍创建和应用一个标签助手的过程，该助手将为 `button` 元素应用 `Bootstrap` CSS 类，以便像这样的元素：

```html
<button>添加</button>
```

将被转换为：

```html
<button class="btn btn-primary">添加</button>
```

该标签助手将识别 `bs-button-color` 属性，并使用其值来设置发送到浏览器的元素上的 `class` 属性。这不是最引人注目——或最有用——的转换，但它为解释标签助手如何工作提供了基础。

### 定义标签助手类

标签助手可以定义在项目中的任何位置，但将它们放在一起会有所帮助，因为与大多数 MVC 组件不同，它们需要先注册才能使用。我将在 `Infrastructure/TagHelpers` 文件夹中创建标签助手，该文件夹已添加到项目中。

标签助手派生自 `TagHelper` 类，该类定义在 `Microsoft.AspNetCore.Razor.TagHelpers` 命名空间中。为了创建一个标签助手，我向 `Infrastructure/TagHelpers` 文件夹添加了一个名为 `ButtonTagHelper.cs` 的文件，并使用它来定义清单 23-11 中所示的类。

```csharp
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace Cities.Infrastructure.TagHelpers {
    public class ButtonTagHelper : TagHelper {
        public string BsButtonColor { get; set; }

        public override void Process(TagHelperContext context,
                TagHelperOutput output) {
            output.Attributes.SetAttribute("class",
                $"btn btn-{BsButtonColor}");
        }
    }
}
```

清单 23-11. `Infrastructure/TagHelpers` 文件夹中 `ButtonTagHelper.cs` 文件的内容

`TagHelper` 类定义了一个 `Process` 方法，子类通过重写该方法来实现转换元素的行为。标签助手的名称由它要转换的元素名称后跟 `TagHelper` 组成。在本例中，类名 `ButtonTagHelper` 告诉 MVC 这是一个作用于 `button` 元素的标签助手。标签助手的范围可以使用属性来扩大或缩小，我将在“管理标签助手的范围”一节中描述，但这是默认行为。

**提示**

可以通过重写 `ProcessAsync` 方法而不是 `Process` 方法来创建异步标签助手，但大多数助手不需要这样做，因为它们往往对 HTML 元素进行小而集中的更改。`ProcessAsync` 的默认实现会调用 `Process` 方法。你可以在第 24 章中看到一个异步标签助手的示例。

### 接收上下文数据

标签助手通过 `TagHelperContext` 类的实例接收有关它们正在转换的元素的信息，该实例作为参数传递给 `Process` 方法，并定义了表 23-3 中描述的属性。

**表 23-3.** `TagHelperContext` 属性

| 名称 | 描述 |
| --- | --- |
| `AllAttributes` | 此属性返回一个只读字典，包含应用于正在转换的元素的属性，按名称和索引索引。 |
| `Items` | 此属性返回一个字典，用于在标签助手之间进行协调，如“在标签助手之间协调”一节所述。 |
| `UniqueId` | 此属性返回正在转换的元素的唯一标识符。 |

虽然你可以通过 `AllAttributes` 字典访问元素属性的详细信息，但更方便的方法是定义一个名称与你感兴趣的属性相对应的属性，如下所示：

```csharp
public string BsButtonColor { get; set; }
```

当使用标签助手时，MVC 会检查它定义的属性，并设置任何名称与 HTML 元素上应用的属性匹配的属性的值。作为此过程的一部分，MVC 将尝试转换属性值以匹配 C# 属性的类型，以便 `bool` 属性可用于接收 `true` 和 `false` 属性值，`int` 属性可用于接收诸如 `1` 和 `2` 之类的数字属性值。

### HTML 助手发生了什么？

早期版本的 ASP.NET MVC 使用 HTML 助手来生成表单元素。HTML 助手是通过以 `@Html` 开头的 Razor 表达式访问的方法，因此为 `Population` 属性创建 `input` 元素可以这样完成：

```razor
@Html.TextBoxFor(m => m.Population)
```

HTML helper 表达式的问题在于它们不符合 HTML 元素的结构，这会导致像下面这样笨拙的表达式，该表达式为生成的元素添加了 Bootstrap 样式：

```razor
@Html.TextBoxFor(m => m.Population, new { @class = "form-control" })
```

属性必须在动态对象中表达，并且如果它们是 C# 的保留字（例如 `class`），则必须加上 `@` 前缀。随着所需 HTML 元素变得复杂，HTML helper 表达式也变得更加笨拙。Tag helper 通过使用 HTML 属性消除了这种笨拙，如下所示：

```html
<input asp-for="Population" class="form-control" />
```

结果是与 HTML 的本质更加自然地契合，并生成更易于阅读和理解的视图。MVC 仍然支持 HTML helper（实际上，tag helper 在幕后使用了 HTML helper），因此您可以在最初为 MVC 5 开发的视图中使用它们以实现向后兼容，但新视图应利用 tag helper 提供的更自然的方法。

属性名称会自动从默认的 HTML 样式 `bs-button-color` 转换为 C# 样式 `BsButtonColor`。您可以使用除 `asp-`（微软使用）和 `data-`（保留用于发送到客户端的自定义属性）之外的任何属性前缀。在示例中，我使用此属性来接收要应用于 `Process` 方法中 `button` 元素的配色方案，如下所示：

```csharp
output.Attributes.SetAttribute("class", $"btn btn-{BsButtonColor}");
```

没有对应 HTML 元素属性的属性不会被设置，这意味着您应检查以确保您没有处理 `null` 或默认值。有关更改 tag helper 范围以便仅在使用您所依赖属性的元素上使用它的详细信息，请参阅“管理 Tag Helper 范围”部分。

**提示**

使用 HTML 属性名称作为 tag helper 属性并不总能带来可读或可理解的类。您可以使用 `HtmlAttributeName` 属性来打破属性名称与其所代表属性之间的链接，该属性可用于指定该属性将代表的 HTML 属性。

### 生成输出

`Process` 方法通过配置作为参数接收的 `TagHelperOutput` 对象来转换元素。`TagHelperOutput` 最初描述 Razor 视图中出现的 HTML 元素，并通过表 23-4 中描述的属性和方法进行修改。

**表 23-4. `TagHelperOutput` 的属性和方法**

| 名称 | 描述 |
| --- | --- |
| `TagName` | 此属性用于获取或设置输出元素的标签名称。 |
| `Attributes` | 此属性返回一个包含输出元素属性的字典。 |
| `Content` | 此属性返回一个 `TagHelperContent` 对象，用于设置元素的内容。 |
| `PreElement` | 此属性返回一个 `TagHelperContext` 对象，用于在输出元素之前向视图插入内容。请参阅“前置和追加内容及元素”部分。 |
| `PostElement` | 此属性返回一个 `TagHelperContext` 对象，用于在输出元素之后向视图插入内容。请参阅“前置和追加内容及元素”部分。 |
| `PreContent` | 此属性返回一个 `TagHelperContext` 对象，用于在输出元素的内容之前插入内容。请参阅“前置和追加内容及元素”部分。 |
| `PostContent` | 此属性返回一个 `TagHelperContext` 对象，用于在输出元素的内容之后插入内容。请参阅“前置和追加内容及元素”部分。 |
| `TagMode` | 此属性使用 `TagMode` 枚举中的值指定输出元素的写入方式。请参阅“创建简写元素”部分。 |
| `SupressOuput()` | 调用此方法可防止该元素包含在视图中。请参阅“抑制输出元素”部分。 |

在 `ButtonTagHelper` 类中，我使用了 `Attributes` 字典向 HTML 元素添加了一个 `class` 属性，该属性指定了按钮的 Bootstrap 样式，包括 `BsButtonColor` 属性的值，这意味着可以使用 Bootstrap 名称（如 `primary`、`info` 和 `danger`）指定不同的颜色。

### 注册 Tag Helper

Tag helper 类只有在使用 Razor `@addTagHelper` 表达式注册后才能使用。tag helper 将应用于哪些视图集取决于 `@addTagHelper` 表达式的使用位置。对于单个视图，该表达式出现在视图本身中。对于应用程序中的一部分视图，该表达式出现在包含这些视图或其父文件夹的 `_ViewImports.cshtml` 文件中，例如，`/Views/Home/_ViewImports.cshtml` 文件中的 `@addTagHelper` 表达式会为与 `Home` 控制器关联的所有视图注册 tag helper。我希望本章中创建的 tag helper 在应用程序的所有视图中都可用，因此我使用了最后一个选项，即将 `@addTagHelper` 表达式添加到 `Views/_ViewImports.cshtml` 文件中，如清单 23-12 所示。

```razor
@using Cities.Models
@addTagHelper Cities.Infrastructure.TagHelpers.*, Cities
```

**清单 23-12. 在 `_ViewImports.cshtml` 文件中注册 Tag Helper**

参数的第一部分指定 tag helper 类的名称（支持通配符），第二部分指定定义这些类的程序集名称。在清单中，我注册了来自 `Cities` 程序集的 `Cities.Infrastructure.TagHelpers` 命名空间中的任何 tag helper。

### 使用 Tag Helper

最后一步是使用 tag helper 来转换元素。在清单 23-13 中，我从 `Create.cshtml` 视图的 `button` 元素中移除了 `class` 属性，并将其替换为 `ButtonTagHelper` 类所查找的属性。

```razor
@model City
@{  Layout = "_Layout"; }
<label>Name:</label>
<input asp-for="Name" />
<label>Country:</label>
<input asp-for="Country" />
<label>Population:</label>
<input asp-for="Population" />
<button type="submit" bs-button-color="primary">Add</button>
<a asp-action="Index" class="btn btn-secondary">Cancel</a>
```

**清单 23-13. 在 `Create.cshtml` 文件中使用 Tag Helper**

如果您运行应用程序并单击“Create”按钮，浏览器将请求`/Home/Create` URL，您将看到“Add”按钮的样式和颜色已更改，如图 23-2 所示。

![A338050_6_En_23_Fig2_HTML.jpg](img/A338050_6_En_23_Fig2_HTML.jpg)

**图 23-2. 使用 `tag helper` 设置按钮样式**

### 单元测试 Tag Helper

对 `tag helper` 类进行单元测试是一个相对简单的过程，关键在于为`Process`方法提供有意义的内容来处理。以下是清单 23-11 中 `tag helper` 的单元测试示例：

```csharp
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Cities.Infrastructure.TagHelpers;
using Microsoft.AspNetCore.Razor.TagHelpers;
using Xunit;

namespace Cities.Tests {
    public class TagHelperTests {
        [Fact]
        public void TestTagHelper() {
            // Arrange
            var context = new TagHelperContext(
                new TagHelperAttributeList(),
                new Dictionary<object, object>(),
                "myuniqueid");
            var output = new TagHelperOutput("button",
                new TagHelperAttributeList(), (cache, encoder) =>
                    Task.FromResult(
                        new DefaultTagHelperContent()));

            // Act
            var tagHelper = new ButtonTagHelper {
                BsButtonColor = "testValue"
            };
            tagHelper.Process(context, output);

            // Assert
            Assert.Equal($"btn btn-{tagHelper.BsButtonColor}",
                output.Attributes["class"].Value);
        }
    }
}
```

### 单元测试中的标签助手设置

本单元测试的大部分工作在于设置`TagHelperContext`和`TagHelperOutput`对象，以便将它们传递给标签助手的`Process`方法，并检查以确保 HTML 元素已被正确转换。准备测试标签助手所需的工作量，自然取决于它所操作的 HTML 的复杂性以及转换的程度。然而，大多数标签助手相对简单，可以通过遵循前面展示的基本模式进行测试。

### 管理标签助手的范围

标签助手会应用于给定类型的所有元素，这意味着上一节创建的`ButtonTagHelper`类的`Process`方法将为应用程序中每个视图中的每个`button`元素调用。这并不总是有用的。为了举例说明这个问题，我在`Create.cshtml`视图中添加了另一个`button`元素，如清单 23-14 所示。

```html
@model City
@{  Layout = "_Layout"; }

<label asp-for="Name">Name:</label>
<input asp-for="Name" />

<label asp-for="Country">Country:</label>
<input asp-for="Country" />

<label asp-for="Population">Population:</label>
<input asp-for="Population" />

<button type="submit" class="btn btn-primary">Add</button>
<button type="reset" class="btn btn-secondary">Reset</button>
<button type="button" class="btn btn-danger">Cancel</button>
```

**清单 23-14. 在 `Create.cshtml` 文件中添加一个按钮元素**

新的`button`元素已经有一个`class`属性，不需要`ButtonTagHelper`类执行的转换。但是，如果你运行应用程序并请求`/Home/Create` URL，你会发现出现了问题，如图 23-3 所示。

![A338050_6_En_23_Fig3_HTML.jpg](img/A338050_6_En_23_Fig3_HTML.jpg)

**图 23-3. 标签助手默认范围的效果**

通过查看发送到浏览器的 HTML，你可以看到格式不佳的原因，这揭示了`class`属性的问题，如下所示：

```html
<button type="reset">Reset</button>
```

MVC 将`ButtonTagHelper`应用于新的`button`元素，但没有为`BsButtonColor`属性设置值，因为 HTML 元素上没有对应的`bs-button-color`属性。结果，标签助手用一个未正确指定 Bootstrap 样式的`class`属性替换了原有的`class`属性，从而产生了一个格式不佳的元素。

### 缩小标签助手的范围

解决这个问题有两种可能的方法。第一种是修改`ButtonTagHelper`类，使其能够感知可能遇到的不同`button`元素。对于示例应用程序，这将涉及检查是否存在`bs-button-color`属性，并确保如果已定义了`class`属性则不替换它。这种方法的问题在于，随着包含`button`元素的视图添加到应用程序中，标签助手类会变得越来越复杂，并且所有新增的复杂性都描述了`ButtonTagHelper`类不执行其转换的条件。

第二种方法是允许标签助手描述其使用方式的限制，从而缩小其应用范围。标签助手的限制通过`HtmlTargetElement`属性应用，如清单 23-15 所示。

```csharp
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace Cities.Infrastructure.TagHelpers {
    [HtmlTargetElement("button", Attributes = "bs-button-color", ParentTag = "form")]
    public class ButtonTagHelper : TagHelper {
        public string BsButtonColor { get; set; }

        public override void Process(TagHelperContext context,
            TagHelperOutput output) {
            output.Attributes.SetAttribute("class", $"btn btn-{BsButtonColor}");
        }
    }
}
```

**清单 23-15. 在 `ButtonTagHelper.cs` 文件中缩小范围**

`HtmlTargetElement`属性描述了标签助手所应用的元素。第一个参数指定元素类型，并支持表 23-5 中描述的附加命名属性。

**Table 23-5. `HtmlTargetElement`属性**

| 名称 | 描述 |
| --- | --- |
| `Attributes` | 此属性用于指定标签助手应仅应用于具有给定属性集的元素，属性集以逗号分隔列表形式提供。元素必须拥有所有指定的属性。以星号结尾的属性名称将被视为前缀，因此`bs-button-*`将匹配`bs-button-color`、`bs-button-size`等。 |
| `ParentTag` | 此属性用于指定标签助手应仅应用于包含在特定类型元素内的元素。 |
| `TagStructure` | 此属性用于指定标签助手应仅应用于其标签结构与`TagStructure`枚举中给定值对应的元素，该枚举定义了`Unspecified`、`NormalOrSelfClosing`和`WithoutEndTag`。 |

在清单 23-15 中，我限制了`ButtonTagHelper`类，使其仅应用于具有`bs-button-color`属性且父元素为`form`元素的`button`元素。如果你运行应用程序并请求`/Home/Create` URL，你将看到 Reset 按钮不再被转换，因为它缺少所需的属性，如图 23-4 所示。

![A338050_6_En_23_Fig4_HTML.jpg](img/A338050_6_En_23_Fig4_HTML.jpg)

**Figure 23-4. 缩小标签助手的范围**

## 扩大标签助手的范围

`HtmlTargetElement`属性也可以用于扩大标签助手的范围，使其匹配更广泛的元素。当需要对多种元素类型执行相同的转换时，这很有用，这与基于标签助手类名匹配元素的前提相悖，如清单 23-16 所示。

```csharp
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace Cities.Infrastructure.TagHelpers {

[HtmlTargetElement(Attributes = "bs-button-color", ParentTag = "form")]

public class ButtonTagHelper : TagHelper {

public string BsButtonColor { get; set; }

public override void Process(TagHelperContext context,

TagHelperOutput output) {

output.Attributes.SetAttribute("class", $"btn btn-{BsButtonColor}");

}

}

}
```

**Listing 23-16. 在 `ButtonTagHelper.cs` 文件中扩大标签助手的范围**

此清单省略了`HtmlTargetElement`的元素类型，这意味着标签助手将应用于任何具有`bs-button-color`属性的元素，无论元素类型如何。在清单 23-17 中，我修改了表单中的`a`元素，它使用与`button`元素相同的 Bootstrap 样式集，以便它将被标签助手转换。

```html
@model City

@{  Layout = "_Layout"; }

<label asp-for="Name">Name:</label>

<input asp-for="Name" />

<label asp-for="Country">Country:</label>

<input asp-for="Country" />

<label asp-for="Population">Population:</label>

<input asp-for="Population" />

<a asp-action="Index" class="btn btn-primary">Add</a>

<button type="reset" class="btn btn-secondary">Reset</button>

<button type="button" class="btn btn-danger">Cancel</button>
```

**Listing 23-17. 在 `Create.cshtml` 文件中修改一个锚点元素**

扩大标签助手的范围意味着你不必创建在不同元素类型上重复相同操作的标签助手。然而，需要谨慎，因为随着应用程序中视图内容的演变，很容易创建一个将来会过于广泛地匹配元素的标签助手。一种更平衡的方法是多次应用`HtmlTargetElement`属性，将将被转换的完整元素集指定为窄定义匹配的组合，如清单 23-18 所示。

```csharp
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace Cities.Infrastructure.TagHelpers {

[HtmlTargetElement("button", Attributes = "bs-button-color", ParentTag = "form")]

[HtmlTargetElement("a", Attributes = "bs-button-color", ParentTag = "form")]

public class ButtonTagHelper : TagHelper {

public string BsButtonColor { get; set; }

public override void Process(TagHelperContext context,

TagHelperOutput output) {

output.Attributes.SetAttribute("class", $"btn btn-{BsButtonColor}");

}

}

}
```

**清单 23-18. 在 `ButtonTagHelper.cs` 文件中平衡标记帮助程序的作用域**

此配置对应用程序具有相同的效果，但确保如果我在开发后期出于不同原因开始向不同元素类型添加 `bs-button-color` 属性，标记帮助程序不会引发问题。

## 排序标记帮助程序的执行

作为一般规则，最好在任何给定的 HTML 元素上只使用一个标记帮助程序。这是因为很容易造成一个标记帮助程序覆盖另一个标记帮助程序应用的转换，从而覆盖属性值或内容的情况。如果确实需要应用多个标记帮助程序，则可以通过设置从 `TagHelper` 基类继承的 `Order` 属性来控制它们的执行顺序。管理顺序有助于最大限度地减少标记帮助程序之间的冲突，尽管仍然很容易遇到问题。

## 高级标记帮助程序功能

上一节演示了如何创建基本的标记帮助程序，但这只是冰山一角。在接下来的章节中，我将展示标记帮助程序的更高级用法及其提供的功能。

### 创建速记元素

标记帮助程序不仅限于转换标准 HTML 元素，还可以用于将自定义元素替换为常用内容。这对于使视图更简洁并使其意图更明显来说是一个有用的功能。为了演示，我将 `Create.cshtml` 视图中的 `button` 元素替换为清单 23-19 中所示的自定义元素。

```html
@model City

@{  Layout = "_Layout"; }

<label>名称：</label>

<input asp-for="Name" />

<label>国家：</label>

<input asp-for="Country" />

<label>人口：</label>

<input asp-for="Population" />

<formbutton type="submit" bg-color="success" />

<formbutton type="reset" bg-color="warning" />
```

**清单 23-19. 在 `Create.cshtml` 文件中添加自定义 HTML 元素**

`formbutton` 元素不是 HTML 规范的一部分，浏览器无法理解。相反，我将使用这些元素作为生成表单所需的 `button` 元素的速记。我在 `Infrastructure/TagHelper` 文件夹中添加了一个名为 `FormButtonTagHelper.cs` 的类文件，并定义了清单 23-20 中所示的类。

**提示：** 在处理不属于 HTML 规范的自定义元素时，必须应用 `HtmlTargetElement` 属性并指定元素名称，如清单 23-20 所示。基于类名将标记帮助程序应用于元素的约定仅适用于标准元素名称。

```csharp
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace Cities.Infrastructure.TagHelpers {

[HtmlTargetElement("formbutton")]

public class FormButtonTagHelper : TagHelper {

public string Type { get; set; }

public string BgColor { get; set; }

public override void Process(TagHelperContext context,

TagHelperOutput output) {

output.TagName = "button";

output.Attributes.SetAttribute("type", Type);

output.Attributes.SetAttribute("class", $"btn btn-{BgColor}");

}

}

}
```

public class FormButtonTagHelper : TagHelper {

public string Type { get; set; } = "Submit";

public string BgColor { get; set; } = "primary";

public override void Process(TagHelperContext context,

TagHelperOutput output) {

output.TagName = "button";

output.TagMode = TagMode.StartTagAndEndTag;

output.Attributes.SetAttribute("class", $"btn btn-{BgColor}");

output.Attributes.SetAttribute("type", Type);

output.Content.SetContent(Type == "submit" ? "添加" : "重置");

}

}

}

```

## 清单 23-20. `Infrastructure/TagHelpers` 文件夹中的 `FormButtonTagHelper.cs` 文件

`Process` 方法使用 `TagHelperOuput` 对象的属性来生成一个完全不同的元素：`TagName` 属性用于指定一个 `button` 元素，`TagMode` 属性用于指定该元素使用开始和结束标签编写，`Attributes.SetAttribute` 方法用于定义带有 Bootstrap 样式的 `class` 属性，`Content` 属性用于设置元素内容。

**提示：** 请注意，我在清单 23-20 中为输出元素设置了 `type` 属性。这是因为标记帮助程序定义了属性的任何属性都会从输出元素中省略。这通常是一个好主意，因为它可以防止用于配置标记帮助程序的属性出现在发送到浏览器的 HTML 中。但是，在这种情况下，我使用 `type` 属性来配置标记帮助程序，并且我希望它也出现在输出元素中。

设置 `TagName` 属性很重要，因为默认情况下，输出元素以与自定义元素相同的样式编写。在清单 23-19 中，我使用了自闭合标签，如下所示：

```html
<formbutton type="submit" bg-color="success" />
<formbutton type="reset" bg-color="warning" />
```

由于我希望输出元素包含内容，因此我必须显式指定 `TagMode.StartTagAndEndTag` 枚举值，以便使用单独的起始和结束标签。

`Content` 属性返回 `TagHelperContent` 类的一个实例，该类用于设置元素的内容。表 23-6 描述了最重要的 `TagHelperContent` 方法。

### 表 23-6. 有用的 `TagHelperContent` 方法

| 名称 | 描述 |
| --- | --- |
| `SetContent(text)` | 此方法设置输出元素的内容。`string` 参数经过编码，以确保其安全地包含在 HTML 元素中。 |
| `SetHtmlContent(html)` | 此方法设置输出元素的内容。`string` 参数假定已安全编码。请谨慎使用。 |
| `Append(text)` | 此方法安全地编码指定的 `string` 并将其添加到输出元素的内容中。 |
| `AppendHtml(html)` | 此方法将指定的 `string` 添加到输出元素的内容中，而不执行任何编码。请谨慎使用。 |
| `Clear()` | 此方法移除输出元素的内容。 |

在清单 23-20 中，标记帮助程序使用 `SetContent` 方法根据通过 `Type` 属性提供的 `type` 属性的值来设置输出元素的内容。如果你运行应用程序并请求 `/Home/Create` URL，你将看到自定义的 `formbutton` 元素已被替换为标准 HTML 元素，因此这些元素：

```html
<formbutton type="submit" bg-color="success" />
<formbutton type="reset" bg-color="warning" />
```

被转换为这些元素：

```html
<button class="btn btn-success" type="submit">添加</button>
<button class="btn btn-warning" type="reset">重置</button>
```

### 前置和追加内容与元素

`TagHelperOutput` 类提供了四个属性，可以轻松地将新内容注入到视图中，使其环绕元素或元素的内容，如表 23-7 所述。在接下来的章节中，我将解释如何在目标元素周围和内部插入内容。

### 表 23-7. 用于追加上下文和元素的 `TagHelperOutput` 属性

| 名称 | 描述 |
| --- | --- |
| `PreElement` | 此属性用于在目标元素之前将元素插入到视图中。 |
| `PostElement` | 此属性用于在目标元素之后将元素插入到视图中。 |
| `PreContent` | 此属性用于在目标元素内的任何现有内容之前插入内容。 |
| `PostContent` | 此属性用于在目标元素内的任何现有内容之后插入内容。 |

## Tag Helper 属性：`PreElement` 和 `PostElement`

`TagHelperOuput` 的第一个属性是 `PreElement` 和 `PostElement`，它们用于在输出元素之前和之后向视图插入元素。作为演示，我添加了一个名为 `ContentWrapperTagHelper.cs` 的类文件，并用它创建了清单 23-21 中所示的标签助手类。

```csharp
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace Cities.Infrastructure.TagHelpers {

[HtmlTargetElement("div", Attributes = "title")]

public class ContentWrapperTagHelper : TagHelper {

public bool IncludeHeader { get; set; } = true;

public bool IncludeFooter { get; set; } = true;

public string Title { get; set; }

public override void Process(TagHelperContext context,

TagHelperOutput output) {

output.Attributes.SetAttribute("class", "panel-body");

TagBuilder title = new TagBuilder("h1");

title.InnerHtml.Append(Title);

TagBuilder container = new TagBuilder("div");

container.Attributes["class"] = "bg-info panel-body";

container.InnerHtml.AppendHtml(title);

if (IncludeHeader) {

output.PreElement.SetHtmlContent(container);

}

if (IncludeFooter) {

output.PostElement.SetHtmlContent(container);

}

}

}

}
```

## 在输出元素内部插入内容

`PreContent` 和 `PostContent` 属性用于在输出元素内部插入内容，包围原始内容。作为演示，我向 `Infrastructure/TagHelpers` 文件夹添加了一个名为 `TableCellTagHelper.cs` 的类，并用它定义了清单 23-23 中所示的类。

```csharp
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace Cities.Infrastructure.TagHelpers {

[HtmlTargetElement("td", Attributes = "wrap")]

public class TableCellTagHelper : TagHelper {

public override void Process(TagHelperContext context,

TagHelperOutput output) {

output.PreContent.SetHtmlContent("<b><i>");

output.PostContent.SetHtmlContent("</i></b>");

}

}

}
```

*清单 23-23. `Infrastructure/TagHelpers` 文件夹中的 `TableCellTagHelper.cs` 文件*

此标签助手操作具有 `wrap` 属性的 `td` 元素，并在输出元素的内容周围插入 `b` 和 `i` 元素。在清单 23-24 中，我将 `wrap` 属性添加到了 `Index.cshtml` 视图文件中的一个表格单元格中。

```html
@model IEnumerable<City>

@{  Layout = "_Layout"; }

<div class="panel-body">

    <table class="table table-striped table-bordered">

        <tr><th>Name</th><th>Country</th><th>Population</th></tr>

        @foreach (var city in Model) {

            <tr>

                <td wrap>@city.Name</td>

                <td>@city.Country</td>

                <td>@city.Population?.ToString("#,###")</td>

            </tr>

        }

    </table>

    <a asp-action="Create" class="btn btn-primary">Create</a>

</div>
```

*清单 23-24. 在 `Index.cshtml` 文件中添加 HTML 属性*

如果你运行应用程序，你会看到表格中列出 `City` 对象的第一列单元格以粗斜体文本显示。检查发送到浏览器的 HTML，你会看到通过 `PreContent` 和 `PostContent` 属性添加的内容出现在元素原始内容的两侧，如下所示：

```html
...

<tr>

    <td wrap><b><i>London</i></b></td>

    <td>UK</td>

    <td>8,539,000</td>

</tr>

...
```

**提示**

请注意，`wrap` 属性保留在了输出元素上。这是因为我没有在标签助手类中定义与此属性对应的属性。如果你希望防止属性包含在输出中，请在标签助手类中为它们定义一个属性，即使你不需要使用该属性值。

## 获取视图上下文数据并使用依赖注入

标签助手（包括我在第 24 章和第 25 章中描述的内置助手）最常见的用途之一是转换元素，使其包含当前请求或当前视图模型的详细信息。作为示例，我向 `Infrastructure/TagHelpers` 文件夹添加了一个名为 `FormTagHelper.cs` 的类文件，并定义了清单 23-25 中所示的类。

```csharp
using Microsoft.AspNetCore.Mvc;

using Microsoft.AspNetCore.Mvc.Rendering;

using Microsoft.AspNetCore.Mvc.Routing;

using Microsoft.AspNetCore.Mvc.ViewFeatures;

using Microsoft.AspNetCore.Razor.TagHelpers;

namespace Cities.Infrastructure.TagHelpers {

public class FormTagHelper : TagHelper {

private IUrlHelperFactory urlHelperFactory;

public FormTagHelper(IUrlHelperFactory factory) {

urlHelperFactory = factory;

}

[ViewContext]

[HtmlAttributeNotBound]

public ViewContext ViewContextData { get; set; }

public string Controller { get; set; }

public string Action { get; set; }

public override void Process(TagHelperContext context,

TagHelperOutput output) {

IUrlHelper urlHelper = urlHelperFactory.GetUrlHelper(ViewContextData);

output.Attributes.SetAttribute("action", urlHelper.Action(

Action ??

ViewContextData.RouteData.Values["action"].ToString(),

Controller ??

ViewContextData.RouteData.Values["controller"].ToString()));

}

}

}
```

# 标签助手

## FormTagHelper

*清单 23-25. Infrastructure/TagHelpers 文件夹中 FormTagHelper.cs 文件的内容*

顾名思义，`FormTagHelper` 类操作 `form` 元素，设置其 `action` 属性以指定表单数据将发送到哪里。如果 `form` 元素具有 `controller` 和 `action` 属性，则将使用这些值来生成目标 URL；否则，将使用当前请求的路由数据中的 `controller` 和 `action` 值。

为了获取上下文数据，我添加了一个名为 `ViewContextData` 的属性，并用两个属性装饰它，如下所示：

```csharp
[ViewContext]
[HtmlAttributeNotBound]
public ViewContext ViewContextData { get; set; }
```

`ViewContext` 属性表示，当创建 `FormTagHelper` 类的新实例时，此属性的值应被分配一个 `ViewContext` 对象，如第 18 章所述。`ViewContext` 类提供有关正在渲染的视图、路由数据和当前 HTTP 请求的详细信息，如第 21 章所述。

`HtmlAttributeNotBound` 属性阻止 MVC 在 `input` HTML 元素上存在 `view-context` 属性时为此属性赋值。这是良好的实践，尤其是在为其他开发者编写标签助手时。

### 提示

`form` 类有一个内置的标签助手，可用于定位操作方法，你应该在实际项目中使用它。本节中的助手仅用于演示如何使用上下文数据。有关内置标签助手的详细信息，请参见第 24 章。

标签助手可以在其构造函数中声明对服务的依赖，这些依赖通过依赖注入功能解析。在此示例中，我声明了对 `IUrlHelperFactory` 服务的依赖，该服务允许根据路由数据创建出站 URL（并且是第 16 章中描述的 `Controller` 类提供的 `Url` 属性背后的服务）。在 `Process` 方法中，标签助手使用 `IUrlHelperFactory.GetUrlHelper` 方法获取一个 `IUrlHelper` 对象，该对象使用 `ViewContext` 对象进行配置，然后用于为输出元素上的 `action` 属性创建 URL。清单 23-26 显示了视图的准备过程，其中我移除了 `action` 属性，以便标签助手可以设置它。

```html
@model City
@{  Layout = "_Layout"; }
<form>
    <div class="form-group">
        <label>Name:</label>
        <input class="form-control" name="Name" />
    </div>
    <div class="form-group">
        <label>Country:</label>
        <input class="form-control" name="Country" />
    </div>
    <div class="form-group">
        <label>Population:</label>
        <input class="form-control" name="Population" type="number" />
    </div>
    <button type="submit" class="btn btn-primary">Submit</button>
    <a asp-action="Index" class="btn btn-secondary">Cancel</a>
</form>
```

*Listing 23-26. Removing a Form Element Attribute in the Create.cshtml File*

如果你运行应用程序，请求 `/Home/Create` URL，并检查发送到浏览器的 HTML，你将看到 `form` 元素有一个 `action` 属性，其值是使用上下文数据获取的，如下所示：

```html
<form method="post" action="/Home/Create">
    ...
</form>
```

## 使用视图模型

标签助手可以操作视图模型，定制它们执行的转换或创建的输出。为了演示，我在 `Infrastructure/TagHelpers` 文件夹中添加了一个名为 `LabelAndInputTagHelper.cs` 的文件，并用它来定义清单 23-27 中所示的类。

```csharp
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace Cities.Infrastructure.TagHelpers {

    [HtmlTargetElement("label", Attributes = "helper-for")]
    [HtmlTargetElement("input", Attributes = "helper-for")]
    public class LabelAndInputTagHelper : TagHelper {

        public ModelExpression HelperFor { get; set; }

        public override void Process(TagHelperContext context,
                TagHelperOutput output) {

            if (output.TagName == "label") {
                output.TagMode = TagMode.StartTagAndEndTag;
                output.Content.Append(HelperFor.Name);
                output.Attributes.SetAttribute("for", HelperFor.Name);
            } else if (output.TagName == "input") {
                output.TagMode = TagMode.SelfClosing;
                output.Attributes.SetAttribute("name", HelperFor.Name);
                output.Attributes.SetAttribute("class", "form-control");
                if (HelperFor.Metadata.ModelType == typeof(int?)) {
                    output.Attributes.SetAttribute("type", "number");
                }
            }
        }
    }
}
```

*Listing 23-27. The LabelAndInputTagHelper.cs File in the Infrastructure/TagHelpers Folder*

此标签助手转换具有 `helper-for` 属性的 `label` 和 `input` 元素。此标签助手的重要部分是 `HelperFor` 属性的类型，它用于接收 `helper-for` 属性的值。

```csharp
public ModelExpression HelperFor { get; set; }
```

当你想要操作视图模型的一部分时，会使用 `ModelExpression` 类，这通过直接跳转并展示标签助手在视图中的应用方式最容易解释，如清单 23-28 所示。

```html
@model Cities.Models.City
@{  Layout = "_Layout"; }
<form>
    <div class="form-group">
        <label helper-for="Name"></label>
        <input helper-for="Name" />
    </div>
    <div class="form-group">
        <label helper-for="Country"></label>
        <input helper-for="Country" />
    </div>
    <div class="form-group">
        <label helper-for="Population"></label>
        <input helper-for="Population" />
    </div>
    <button type="submit" class="btn btn-primary">Submit</button>
    <a asp-action="Index" class="btn btn-secondary">Cancel</a>
</form>
```

*Listing 23-28. Applying a Tag Helper that Operates on the Model in the Create.cshtml File*

`helper-for` 属性的值是 `Model` 类的一个属性，由 MVC 检测并作为 `ModelExpression` 对象呈现给标签助手。

我不打算详细描述 `ModelExpression` 类，因为任何对类型的自省都会导致无休止的类和属性列表。此外，MVC 附带了一组有用的内置标签助手，它们使用视图模型来转换元素，如第 24 章所述，这意味着你不需要创建自己的标签助手。

对于示例标签助手，我使用了两个值得描述的基本功能。第一个是获取模型属性的名称，以便我可以将其包含在输出元素中，如下所示：

```csharp
output.Content.Append(HelperFor.Name);
output.Attributes.SetAttribute("for", HelperFor.Name);
```

`Name` 属性返回模型属性的名称。第二个功能是获取模型属性的类型，以便我可以更改 `input` 元素上 `type` 属性的值，如下所示：

```csharp
if (HelperFor.Metadata.ModelType == typeof(int?)) {
    output.Attributes.SetAttribute("type", "number");
}
```

如果你运行示例，请求 `/Home/Create` URL，并检查发送到浏览器的 HTML，你将看到以下元素：

```html
<label for="Name">Name</label>
<input name="Name" class="form-control" />
<label for="Country">Country</label>
<input name="Country" class="form-control" />
<label for="Population">Population</label>
<input name="Population" class="form-control" type="number" />
```

`Population input` 元素的 `type` 属性已设置为 `number`，以反映 C# 类中的 `City.Population` 属性是 `int` 类型，展示了标签助手生成的 HTML 如何反映模型的不同特征。根据你使用的浏览器，此 `input` 元素将只允许输入数字。

## 在标签助手之间协调

`TagHelperContext.Items` 属性提供了一个字典，用于在操作元素的标签助手和操作其后代元素的标签助手之间进行协调。为了演示 `Items` 集合的使用，我在 `Infrastructure/TagHelpers` 文件夹中添加了一个名为 `CoordinatingTagHelpers.cs` 的类文件，并用它来定义清单 23-29 中所示的一对标签助手。

```csharp
using Microsoft.AspNetCore.Razor.TagHelpers;
```

namespace Cities.Infrastructure.TagHelpers {

[HtmlTargetElement("div", Attributes = "theme")]

public class ButtonGroupThemeTagHelper : TagHelper {

public string Theme { get; set; }

public override void Process(TagHelperContext context,

TagHelperOutput output) {

context.Items["theme"] = Theme;

}

}

[HtmlTargetElement("button", ParentTag = "div")]

[HtmlTargetElement("a", ParentTag = "div")]

public class ButtonThemeTagHelper : TagHelper {

public override void Process(TagHelperContext context,

TagHelperOutput output) {

if (context.Items.ContainsKey("theme")) {

output.Attributes.SetAttribute("class",

$"btn btn-{context.Items["theme"]}");

}

}

}

}

### Listing 23-29. The CoordinatingTagHelpers.cs File in the Infrastructure/TagHelpers Folder

第一个标签助手是`ButtonGroupThemeTagHelper`类，它操作具有`theme`属性的`div`元素。协调标签助手可以转换它们自己的元素，但此示例只是将`theme`属性的值添加到`Items`字典中，以便操作`div`元素内包含的元素的标签助手可以使用它。

第二个标签助手是`ButtonThemeTagHelper`类，它操作包含在`div`元素内的`button`和`a`元素。此助手使用`Items`字典中的`theme`值来为其输出元素设置 Bootstrap 样式。清单 23-30 显示了一组将应用这些助手的元素。

```cshtml
@model Cities.Models.City

@{  Layout = "_Layout"; }

<div theme="danger">
    <button> Add </button>
    <a> Reset </a>
    <a> Cancel </a>
</div>
```

### Listing 23-30. Applying Coordinating Tag Helpers in the Create.cshtml File

如果你运行应用程序并请求 `/Home/Create` URL，你会看到一组按钮的样式完全相同。如果将 `div` 元素上的 `theme` 属性值更改为其他 Bootstrap 主题设置（例如 `info`、`danger` 或 `primary`），然后重新加载页面，你将看到按钮样式随之变化，如图 23-6 所示。

![A338050_6_En_23_Fig6_HTML.jpg](img/A338050_6_En_23_Fig6_HTML.jpg)

图 23-6. 协调标签助手

## 抑制输出元素

标签助手可用于阻止某个元素被包含在发送给浏览器的 HTML 中，方法是调用作为 `Process` 方法参数接收的 `TagHelperOutput` 对象上的 `SuppressOuput` 方法。在清单 23-31 中，我在共享布局中添加了一个元素，该元素显示一条非常显眼的消息，但我只希望在对特定操作的请求中显示它。

```cshtml
<!DOCTYPE html>
<html>
<head>
    <title>Cities</title>
</head>
<body>
    <div show-for-action="Create">
        <h3>重要消息</h3>
    </div>
    @RenderBody()
</body>
</html>
```

清单 23-31. 在 _Layout.cshtml 文件中添加一条可见消息

`show-for-action` 属性指定了我希望显示警告的操作名称。在真实应用程序中，这并非控制内容包含的有用方式，但对于只有一个控制器和两个操作名称的示例应用程序来说已经足够。清单 23-32 展示了 `SelectiveTagHelper.cs` 类文件的内容，我已将其添加到 `Infrastructure/TagHelpers` 文件夹中。

```csharp
using System;
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace Cities.Infrastructure.TagHelpers {

[HtmlTargetElement(Attributes = "show-for-action")]
    public class SelectiveTagHelper : TagHelper {

public string ShowForAction { get; set; }

[ViewContext]
        [HtmlAttributeNotBound]
        public ViewContext ViewContext { get; set; }

public override void Process(TagHelperContext context,
                                TagHelperOutput output) {

if (!ViewContext.RouteData.Values["action"].ToString()
                .Equals(ShowForAction, StringComparison.OrdinalIgnoreCase)) {

output.SuppressOutput();
            }
        }
    }
}
```

清单 23-32. Infrastructure/TagHelpers 文件夹中的 SelectiveTagHelper.cs 文件

此标签助手使用 `ViewContext` 从路由数据中获取 `action` 值，并将其与 HTML 元素上 `show-for-action` 属性的值进行比较。如果不匹配，则调用 `SuppressOutput` 方法。要查看效果，请启动应用程序并请求 `/Home/Index` 和 `/Home/Create` URL。如图 23-7 所示，仅当目标为 `Index` 操作时才会显示该消息。

![A338050_6_En_23_Fig7_HTML.jpg](img/A338050_6_En_23_Fig7_HTML.jpg)

图 23-7. 使用标签助手抑制元素

# 本章小结

在本章中，我介绍了标签助手的使用，这是 ASP.NET Core MVC 的新增功能。我解释了它们在 Razor 视图中扮演的角色，并演示了如何创建、注册和应用自定义标签助手。我向你展示了如何控制标签助手的范围，并描述了标签助手转换 HTML 元素的不同方式。在下一章中，我将介绍用于处理 HTML 表单元素的标签助手。

# 24. 使用表单标签助手

MVC 提供了一组内置标签助手，用于对 HTML 元素执行常见的必要转换。在本章中，我介绍操作 HTML 表单的标签助手，其中包括 `form`、`input`、`label`、`select`、`option` 和 `textarea` 元素。在第 25 章中，我将介绍其他提供非表单功能的内置标签助手。表 24-1 将表单标签助手置于上下文中。

**表 24-1. 表单标签助手上下文**

| 问题 | 答案 |
| --- | --- |
| 它们是什么？ | 表单标签助手用于转换 HTML 表单元素，这样你就不必编写自定义标签助手来解决最常见的问题。 |
| 它们为什么有用？ | 表单标签助手确保 HTML 表单元素（包括表单内部的元素，如 `label` 和 `input`）能够一致地生成。在大多数情况下，标签助手确保使用视图模型类直接设置 `id`、`name` 和 `for` 等重要属性，但某些标签助手也可以生成内容，例如用 `option` 元素填充 `select` 元素。 |
| 如何使用它们？ | 内置标签助手会查找以 `asp-` 为前缀的属性，例如 `asp-for`。 |
| 是否有任何陷阱或限制？ | 唯一的限制是必须将模型数据提供给在 `select` 元素内部生成 `option` 元素的标签助手的方式。在“使用 Select 和 Option 元素”一节中，我描述了该问题并提供了一个解决该问题的自定义标签助手。 |
| 是否有替代方案？ | 你可以在视图中编写 HTML 表单，完全不使用标签助手属性。你也可以使用我在第 23 章中描述的技术编写自己的标签助手。 |
| 自 MVC 5 以来它们是否有变化？ | 表单标签助手是 ASP.NET Core MVC 中的一项新功能，提供了比先前 MVC 版本中提供类似功能的 HTML 助手更优雅的方法。有关更多详细信息，请参阅“HTML 助手发生了什么变化？”侧边栏。 |

表 24-2 总结了本章内容。

**表 24-2. 本章总结**

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 在 `form` 元素上设置 `action` 属性 | 使用 `form` 元素标签助手 | 1–5 |
| 防止跨站请求伪造 | 将 `ValidateAntiForgeryToken` 属性应用于操作方法，并可选地在 `form` 元素上将 `asp-antiforgery` 属性设置为 `true` | 6, 7 |
| 在 `input` 元素上设置 `id`、`name` 和 `value` 属性 | 应用 `asp-for` 属性 | |
| 格式化 `input` 元素显示的值 | 将 `asp-format` 属性应用于 `input` 元素，或在模型类中应用 `DisplayFormat` 属性 | 9–12 |
| 设置 `label` 元素的 `for` 属性和内容 | 应用 `asp-for` 属性 | |
| 更改已应用 `asp-for` 属性的 `label` 元素的内容 | 将 `Display` 属性应用于模型类属性，并使用 `Name` 属性指定内容 | |
| 在 `select` 元素上设置 `id` 和 `name` 属性 | 应用 `asp-for` 属性 | |
| 生成 `option` 元素 | 应用 `asp-items` 属性 | 16–21 |
| 在 `textarea` 元素上设置 `id` 和 `name` 属性 | 应用 `asp-for` 属性 | 22, 23 |

## 准备示例项目

在本章中，我继续使用在第 23 章中创建的 Cities 项目。需要进行一些准备工作来禁用自定义标签助手、将视图重置为标准 HTML，以及添加本章后面将依赖的 NuGet 包。

### 更改标签助手注册

在本章中，我想启用 MVC 自带的内置标签助手，并禁用我在第 23 章中创建的自定义助手。清单 24-1 显示了我对视图导入文件所做的更改，其中我将 `Cities` 程序集中助手类的 `@addTagHelper` 表达式替换为设置 MVC 标签助手的表达式。

```
@using Cities.Models

@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

清单 24-1. 更改 `_ViewImports.cshtml` 文件中的标签助手

内置的标签助手定义在名为 `Microsoft.AspNetCore.Mvc.TagHelpers` 的程序集中，该程序集作为 `project.json` 文件中列出的 `Microsoft.AspNetCore.Mvc` 包的依赖项添加到项目中。

### 重置视图和布局

清单 24-2 展示了 `Index.cshtml` 视图的内容，其中我移除了自定义标签助手类所使用的属性。

```
@model IEnumerable

@{  Layout = "_Layout"; }

名称

国家

人口

@foreach (var city in Model) {

@city.Name

@city.Country

@city.Population?.ToString("#,###")

}

创建
```

清单 24-2. `Index.cshtml` 文件的内容

清单 24-3 展示了 `Create.cshtml` 文件的相应更改，我已将其恢复为使用标准 HTML 元素，而不使用第 23 章中使用的属性。

```
@model City

@{  Layout = "_Layout"; }

名称：

国家：

人口：

添加

取消
```

清单 24-3. `Create.cshtml` 文件的内容

最后的更改是共享布局，如清单 24-4 所示。

```
城市

@RenderBody()
```

清单 24-4. `_Layout.cshtml` 文件的内容

如果你运行应用程序，你将看到城市列表，并且可以点击“创建”按钮并填写表单以向服务器提交新数据，如图 24-1 所示。

![A338050_6_En_24_Fig1_HTML.jpg](img/A338050_6_En_24_Fig1_HTML.jpg)

图 24-1. 运行示例应用程序

## 使用表单元素

`FormTagHelper` 类是 `form` 元素的内置标签助手，用于管理 HTML 表单的配置，使其根据应用程序的路由配置指向正确的操作方法。该标签助手支持表 24-3 中描述的属性。

表 24-3. 表单元素的内置标签助手属性

| 名称 | 描述 |
| --- | --- |
| `asp-controller` | 此属性用于为 `action` 属性 URL 的路由系统指定 `controller` 值。如果省略，则将使用渲染视图的控制器。 |
| `asp-action` | 此属性用于为 `action` 属性 URL 的路由系统指定操作方法。如果省略，则将使用渲染视图的操作。 |
| `asp-route-*` | 名称以 `asp-route-` 开头的属性用于为 `action` 属性 URL 指定附加值，以便 `asp-route-id` 属性用于为路由系统提供 `id` 段的值。 |
| `asp-route` | 此属性用于指定将用于生成 `action` 属性 URL 的路由名称。 |
| `asp-area` | 此属性用于指定将用于生成 `action` 属性 URL 的区域名称。 |
| `asp-antiforgery` | 此属性控制是否将防伪信息添加到视图中，如“使用防伪功能”部分所述。 |

### 设置表单目标

`FormTagHelper` 类的主要目的是使用应用程序的路由配置来设置 `form` 元素的 `action` 属性，确保表单数据始终发送到正确的 URL，即使路由方案发生变化也是如此。在清单 24-5 中，我使用了 `asp-action` 和 `asp-controller` 属性来定位 `Home` 控制器上的 `Create` 操作方法。

**注意：** 标签助手不会设置 `method` 属性，如果你从 `form` 元素中省略它，那么浏览器将使用 `GET` 请求将表单数据发送到客户端。正如我在第 17 章中解释的那样，如果表单数据用于修改应用程序中的数据，这可能会导致问题。即使你确实想要 `GET` 请求，设置 `method` 属性也是一种好的做法，这样可以明确表明你没有忘记选择方法类型。

```
@model City

@{  Layout = "_Layout"; }

<label asp-for="Name"></label>
<input asp-for="Name" />

<label asp-for="Country"></label>
<input asp-for="Country" />

<label asp-for="Population"></label>
<input asp-for="Population" />

<button type="submit">Add</button>
<a asp-action="Index">Cancel</a>
```

清单 24-5. 在 `Create.cshtml` 文件中设置表单目标

如果你运行应用程序，请求 `/Home/Create` URL，并检查发送到客户端的 HTML，你将看到标签助手向 `form` 元素添加了一个 `action` 属性，并使用路由系统设置其值，如下所示：

```
<form action="/Home/Create" method="post">
    ...
</form>
```

### 使用防伪功能

跨站请求伪造（CSRF）是一种利用 Web 应用程序来利用用户请求认证方式的方法。大多数 Web 应用程序——包括使用 ASP.NET Core 创建的应用程序——使用 cookie 来识别哪些请求与特定会话相关，而用户身份通常与会话关联。

CSRF——也称为会话劫持——在 [`http://en.wikipedia.org/wiki/Cross-site_request_forgery`](http://en.wikipedia.org/wiki/Cross-site_request_forgery) 中有详细描述，但它依赖于用户在使用你的 Web 应用程序后访问恶意网站，并且没有通过点击“注销”按钮明确结束其会话。应用程序仍然认为用户的会话处于活动状态，并且浏览器存储的 cookie 尚未过期。恶意网站包含一些 JavaScript 代码，这些代码向你的应用程序发送一个表单请求，在未经用户同意的情况下执行操作，操作的性质取决于被攻击的应用程序。由于 JavaScript 代码由用户的浏览器执行，因此对应用程序的请求包含会话 cookie，应用程序在用户不知情或未经同意的情况下执行该操作。

如果一个 `form` 元素不包含 `action` 属性——因为它正在通过 `asp-controller` 和 `asp-action` 属性从路由系统生成——那么 `FormTagHelper` 类会自动启用防 CSRF 功能，从而将安全令牌以隐藏的 `input` 元素形式添加到发送给客户端的 HTML 表单中，同时还会添加一个 cookie。应用程序仅当请求同时包含 cookie 和表单中的隐藏值时才会处理该请求，而恶意网站无法访问这些值。每次请求表单都会生成一组新的、唯一的安全令牌。

如果你运行应用程序，请求 `/Home/Create` URL，并查看发送到浏览器的 HTML，你将看到一个隐藏的 `input` 元素，如下所示：

```
<input name="__RequestVerificationToken" type="hidden" value="CfDJ8I...some-token...Qz4" />
```

如果你使用浏览器的 F12 工具，你还可以看到添加到响应中的相应 cookie。将安全令牌添加到 HTML 响应只是过程的一部分；它们还必须由控制器进行验证，如清单 24-6 所示。

```
using Microsoft.AspNetCore.Mvc;
using Cities.Models;

namespace Cities.Controllers {
    public class HomeController : Controller {
        private IRepository repository;

        public HomeController(IRepository repo) {
            repository = repo;
        }

        public ViewResult Index() => View(repository.Cities);
        public ViewResult Create() => View();

        [HttpPost]
        [ValidateAntiForgeryToken]
        public IActionResult Create(City city) {
            repository.AddCity(city);
            return RedirectToAction("Index");
        }
    }
}
```

清单 24-6. 在 `HomeController.cs` 文件中验证防伪令牌

`ValidateAntiForgeryToken` 属性确保请求包含有效的防 CSRF 令牌，如果令牌缺失或不包含预期值，则会抛出异常。

`FormTagHelper` 类提供了 `asp-antiforgery` 属性，用于覆盖默认的反 CSRF 行为。如果该属性的值为 `true`，则安全令牌将包含在响应中，即使 `form` 元素具有 `action` 属性也是如此。如果该属性的值为 `false`，则安全令牌将被禁用。在清单 24-7 中，我显式启用了该功能，尽管由于 `form` 元素上没有定义 `action` 属性，安全令牌本来也会被添加。

```
@model City

@{  Layout = "_Layout"; }

<form asp-action="Create" asp-controller="Home" asp-antiforgery="true">
    <label asp-for="Name"></label>
    <input asp-for="Name" />

    <label asp-for="Country"></label>
    <input asp-for="Country" />

    <label asp-for="Population"></label>
    <input asp-for="Population" />

    <button type="submit">Add</button>
    <a asp-action="Index">Cancel</a>
</form>
```

清单 24-7. 在 `Create.cshtml` 文件中启用防 CSRF 功能

**提示**

测试反 CSRF 功能有点棘手。我的做法是请求包含表单的 URL（例如`/Home/Create`），然后使用浏览器的 F12 开发者工具定位并删除表单中的隐藏`input`元素（或更改该元素的值）。当我填写表单并将其发送到应用程序时，浏览器缺少所需数据的一部分，请求应该失败并显示错误页面。

## 处理输入元素

`input`元素是 HTML 表单的支柱，提供了用户向应用程序提供非结构化数据的主要方式。`InputTagHelper`类用于转换`input`元素，使其反映它们用于收集的视图模型属性的数据类型和格式，并使用表 24-4 中描述的属性。

**表 24-4. 输入元素的内置标签助手属性**

| 名称 | 描述 |
| --- | --- |
| `asp-for` | 此属性用于指定`input`元素所代表的视图模型属性。 |
| `asp-format` | 此属性用于指定输入元素所代表的视图模型属性值的格式。 |

## 配置输入元素

`asp-for`属性设置为视图模型属性的名称，然后用于设置`input`元素的`name`、`id`、`type`和`value`属性。在清单 24-8 中，我将`asp-for`属性应用于`Create.cshtml`视图中的`input`元素。

```
@model City

@{  Layout = "_Layout"; }

<label asp-for="Name"></label>

<input asp-for="Name" />

<label asp-for="Country"></label>

<input asp-for="Country" />

<label asp-for="Population"></label>

<input asp-for="Population" />

<button type="submit">Add</button>

<a asp-action="Index">Cancel</a>
```

*清单 24-8. 在 Create.cshtml 文件中配置输入元素*

如果你运行应用程序并请求`/Home/Create` URL，你会看到标签助手已使用`asp-for`属性指定的属性来定制每个`input`元素，如下片段所示（省略了反 CSRF 安全令牌）：

```
<input type="text" id="Name" name="Name" value="">

<input type="text" id="Country" name="Country" value="">

<input type="number" id="Population" name="Population" value="">
```

`input`元素的`type`属性告诉浏览器如何在表单中显示该元素。你可以在`Population`属性的`input`元素中看到此过程的一个简单结果，其`type`属性已设置为`number`。这是因为`Population`属性的 C#类型是`int?`，因此标签助手使用`type`属性向浏览器指示只接受数值。

**注意**

`type`属性的解释方式由浏览器决定。并非所有浏览器都响应 HTML5 规范中定义的所有`type`值，即使它们响应，实现方式也存在差异。`type`属性可以成为你在表单中期望的数据类型的有用提示，但你应该使用模型验证功能来确保用户提供可用的数据，如第 27 章所述。

表 24-5 描述了不同的 C#属性类型如何用于设置`input`元素的类型属性。

**表 24-5. C#属性类型及其生成的输入元素类型**

| C# 类型 | 输入元素类型属性 |
| --- | --- |
| `byte`, `sbyte`, `int`, `uint`, `short`, `ushort`, `long`, `ulong` | `number` |
| `float`, `double`, `decimal` | `text`，并附带用于模型验证的附加属性，如下文所述 |
| `bool` | `checkbox` |
| `string` | `text` |
| `DateTime` | `datetime` |

`float`、`double` 和 `decimal` 类型生成的 `input` 元素，其 `type` 属性为 `text`，因为并非所有浏览器都支持用于表达此类合法值的全部字符范围。为了向用户提供帮助，标签帮助器会向 `input` 元素添加与模型验证功能配合使用的属性，我将在第 27 章中对此进行描述。

你可以通过在 `input` 元素上定义 `type` 属性来覆盖表 24-5 中所示的默认映射。标签帮助器不会覆盖你定义的值，这使你可以利用不同的 `input` 元素类型，例如 `password` 或 `hidden`，或者 HTML5 中新增的类型，例如 `number`。

这种方法的一个缺点是，你必须在所有为给定模型属性生成 `input` 元素的视图中记住设置 `type` 属性。如果你需要在多个视图中覆盖默认映射，则可以在 C# 模型类中对该属性应用 `UIHint` 属性，并将表 24-6 中所示的值之一指定为属性参数。

## 表 24-6. UIHint 参数及其生成的输入元素类型

| 值 | 输入元素类型属性 |
| --- | --- |
| `HiddenInput` | `hidden` |
| `Password` | `password` |
| `Text` | `text` |
| `PhoneNumber` | `tel` |
| `Url` | `url` |
| `EmailAddress` | `email` |
| `Time` | `time`（此值用于显示 `DateTime` 对象的时间部分） |
| `Date` | `date`（此值用于显示 `DateTime` 对象的日期部分） |
| `DateTime-local` | `datetime-local`（此值用于显示不提供时区信息的 `DateTime` 对象） |

**提示：** 如果模型属性不属于表 24-5 中的任何类型，并且未使用 `UIHint` 属性进行修饰，则标签帮助器会将 `input` 元素的 `type` 属性设置为 `text`。

## 格式化数据值

当操作方法向视图提供视图模型对象时，标签帮助器会使用赋予 `asp-for` 属性的属性值来设置 `input` 元素的 `value` 属性。`asp-format` 属性用于指定该数据值的格式化方式。

为了演示，我在 `Home` 控制器中添加了一个新的操作方法，如清单 24-9 所示。该操作方法从存储库中选择第一个 `City` 对象，并将其用作 `Create` 视图的视图模型。

```
using Microsoft.AspNetCore.Mvc;

using Cities.Models;

using System.Linq;

namespace Cities.Controllers {

    public class HomeController : Controller {

        private IRepository repository;

        public HomeController(IRepository repo) {

            repository = repo;

        }

        public ViewResult Index() => View(repository.Cities);

        public ViewResult Edit() => View("Create", repository.Cities.First());

        public ViewResult Create() => View();

        [HttpPost]

        [ValidateAntiForgeryToken]

        public IActionResult Create(City city) {

            repository.AddCity(city);

            return RedirectToAction("Index");

        }

    }

}
```

*清单 24-9. 在 HomeController.cs 文件中添加操作方法*

如果你运行应用程序，请求 `/Home/Edit` URL，并检查已发送到浏览器的 HTML，你将看到 `value` 属性已使用视图模型对象填充，如下所示：

```
<input type="text" id="Name" name="Name" value="">

<input type="text" id="Country" name="Country" value="">

<input type="number" id="Population" name="Population" value="">
```

`asp-format` 属性接受一个值，该值将传递给标准的 C# 字符串格式化系统，如清单 24-10 所示。

```
@model City

@{  Layout = "_Layout"; }

<form asp-action="Create" method="post">
```

## 通过模型类应用格式化

如果你始终希望对模型属性使用相同的格式化，则可以使用 `DisplayFormat` 属性来修饰 C# 类，该属性定义在 `System.ComponentModel.DataAnnotations` 命名空间中。`DisplayFormat` 属性需要两个参数来格式化数据值：`DataFormatString` 参数指定格式化字符串，`ApplyFormatInEditMode` 参数指定在编辑值时是否应应用格式化。在清单 24-11 中，我使用 `DisplayFormat` 属性修饰了 `Population` 属性，使用的格式可以被应用程序和浏览器作为数字处理。

```csharp
using System.ComponentModel.DataAnnotations;

namespace Cities.Models {

    public class City {

        public string Name { get; set; }

        public string Country { get; set; }

        [DisplayFormat(DataFormatString = "{0:F2}", ApplyFormatInEditMode = true)]

        public int? Population { get; set; }

    }

}
```

*清单 24-11. 在 City.cs 文件中向模型类应用格式化属性*

`asp-format` 属性优先于 `DisplayFormat` 属性，因此我已从视图中移除了该属性，如清单 24-12 所示。

```html
@model City

@{  Layout = "_Layout"; }

<form asp-action="Create" method="post">

    <div>

        <label asp-for="Name">名称：</label>

        <input asp-for="Name" />

    </div>

    <div>

        <label asp-for="Country">国家：</label>

        <input asp-for="Country" />

    </div>

    <div>

        <label asp-for="Population">人口：</label>

        <input asp-for="Population" />

    </div>

    <button type="submit">添加</button>

    <a asp-action="Index">取消</a>

</form>
```

*清单 24-12. 在 Create.cshtml 文件中移除格式化属性*

如果你运行应用程序并请求 `/Home/Edit` URL，你将看到 `Population` 值已格式化为带有两位小数，如下所示：

```
1234567.89
```

## 使用 Label 元素

`label` 元素由 `LabelTagHelper` 类转换，该类使用视图模型类来确保标签无拼写错误且保持一致。只有一个受支持的属性，如表 24-7 所述。

### 表 24-7. Label 元素的内置标签帮助器属性

| 名称 | 描述 |
| --- | --- |
| `asp-for` | 此属性用于指定 `label` 元素所代表的视图模型属性。 |

标签帮助器将使用视图模型属性的名称来设置 `for` 属性的值和 `label` 元素的内容。在清单 24-13 中，我将 `asp-for` 属性应用于表单中的 `label` 元素，这些元素将由标签帮助器转换。

```html
@model City

@{  Layout = "_Layout"; }

<form asp-action="Create" method="post">

    <div>

        <label asp-for="Name"></label>

        <input asp-for="Name" />

    </div>

    <div>

        <label asp-for="Country"></label>

        <input asp-for="Country" />

    </div>

    <div>

        <label asp-for="Population"></label>

        <input asp-for="Population" />

    </div>

    <button type="submit">添加</button>

    <a asp-action="Index">取消</a>

</form>
```

*清单 24-13. 在 Create.cshtml 文件中应用 Label 标签帮助器*

由于 `label` 元素为空，标签助手将使用模型属性名称作为元素内容，并设置 `for` 属性，该属性告知浏览器每个 `label` 与哪个 `input` 元素关联。如果运行示例，请求 `/Home/Create` 或 `/Home/Edit` URL，并检查发送到浏览器的 HTML，你将看到以下输出元素：

```
Name

Country

Population

Add

Cancel
```

你可以通过将 `Display` 特性应用于模型类属性来覆盖用作 `label` 元素内容的值，如清单 24-14 所示。

```csharp
using System.ComponentModel.DataAnnotations;

namespace Cities.Models {

public class City {

[Display(Name = "City")]

public string Name { get; set; }

public string Country { get; set; }

[DisplayFormat(DataFormatString = "{0:F2}", ApplyFormatInEditMode = true)]

public int? Population { get; set; }

}

}
```

`Name` 参数指定要使用的值，以替代属性名称。如果运行示例，请求 `/Home/Create` URL，并检查发送到浏览器的 HTML，你将看到 `label` 元素的内容已更改，如下所示：

```
City
```

请注意，`for` 属性的值没有改变，因此浏览器知道 `label` 元素与特定的 `input` 元素关联，这不受 `Display` 特性的影响。

**提示**：你可以通过自行定义 `label` 元素的内容来阻止标签助手设置它。如果你希望 `label` 元素包含的内容不仅仅是属性名称（这是内置标签助手所能提供的全部），这将非常有用。

## 使用 Select 和 Option 元素

`select` 和 `option` 元素用于向用户提供一组固定的选择，而不是像 `input` 元素那样允许开放式数据输入。`SelectTagHelper` 负责转换 `select` 元素，并支持表 24-8 中描述的特性。

**表 24-8.** `select` 元素的内置标签助手特性

| 名称 | 描述 |
| --- | --- |
| `asp-for` | 此特性用于指定 `select` 元素所代表的视图模型属性。 |
| `asp-items` | 此特性用于指定 `select` 元素内包含的 `option` 元素的值来源。 |

`asp-for` 特性设置 `for` 和 `id` 属性的值，以反映它接收到的模型属性。在清单 24-15 中，我将 `Country` 属性的 `input` 元素替换为定义了 `asp-for` 特性的 `select` 元素。

```
@model City

@{  Layout = "_Layout"; }

Select a Country

UK

USA

France

China

Add

Cancel
```

我手动填充了 `select` 元素，其中包含提供一系列国家供用户选择的 `option` 元素。如果运行应用程序并请求 `/Home/Create` URL，你将看到发送到浏览器的 HTML 包含以下 `select` 元素：

```
Select a Country

UK

USA

France

China
```

如果请求 `/Home/Edit` URL 并检查发送到浏览器的 HTML，你将看到视图模型对象的 `Country` 属性值已用于更改选中的 `option` 元素，如下所示：

```
Select a Country

UK

USA

France

China
```

选择 `option` 元素的任务由 `OptionTagHelper` 类执行，它通过 `TagHelperContext.Items` 集合接收来自 `SelectTagHelper` 的指令。正如我在第 23 章中解释的，这个集合被需要协同工作的标签助手使用，在下一节中，我将利用 `SelectTagHelper` 添加到 `Items` 集合中的数据，创建一个自定义标签助手来解决内置标签助手的一个限制。

## 使用数据源填充 `select` 元素

为 `select` 元素显式定义 `option` 元素是一种有用的方法，适用于那些总是具有相同可能值的选择，但当你需要提供来自数据模型的选项，或者需要在多个视图中使用相同的选项集且不想手动维护重复内容时，这种方法就不太适用了。

### 从 `enum` 生成 Option 元素

如果你有一组固定的选项要呈现给用户，并且不想在应用程序的多个视图中重复它们，那么你可以使用 `enum`。我在 `Models` 文件夹中添加了一个名为 `CountryNames.cs` 的类文件，并用它定义了清单 24-16 中所示的 `enum`。

```
namespace Cities.Models {

public enum CountryNames {

UK,

USA,

France,

China

}

}
```

你不能直接在 `asp-items` 特性中使用 `enum`，因为标签助手期望处理的是 `SelectListItem` 对象的序列。不过，有一个方便的辅助方法可以执行所需的转换，如清单 24-17 所示。

```
@model City

@{  Layout = "_Layout"; }

Select a Country

Add

Cancel
```

使用枚举时，生成 `option` 元素的最佳方法是为 `asp-items` 特性提供一个 `SelectList` 对象，该对象填充了 `enum` 值的名称。在幕后，`SelectTagHelper` 类从 `IEnumerable<SelectListItem>` 生成 `option` 元素，而 `SelectList` 类实现了此接口。

如果运行应用程序并请求 `/Home/Create` 或 `/Home/Edit` URL，你将看到发送到浏览器的 HTML 包含一组与 `enum` 中的值相对应的 `option` 元素，如下所示：

```
Select a Country

UK

USA

France

China
```

请注意，标签助手保留了占位符 `option` 元素。你显式定义的任何 `option` 元素都会保留在原位，这意味着你不必在数据值中混入占位符。

### 从模型生成 Option 元素

如果你需要生成 `option` 元素以反映模型中的数据，那么最简单的方法是通过视图包提供生成元素所需的数据，如清单 24-18 所示。

```
using Microsoft.AspNetCore.Mvc;

using Cities.Models;

using System.Linq;

using Microsoft.AspNetCore.Mvc.Rendering;

namespace Cities.Controllers {

public class HomeController : Controller {

private IRepository repository;

public HomeController(IRepository repo) {

repository = repo;

}

public ViewResult Index() => View(repository.Cities);

public ViewResult Edit() {

ViewBag.Countries = new SelectList(repository.Cities

.Select(c => c.Country).Distinct());

return View("Create", repository.Cities.First());

}

public ViewResult Create() {

ViewBag.Countries = new SelectList(repository.Cities

.Select(c => c.Country).Distinct());

return View();

}

[HttpPost]

[ValidateAntiForgeryToken]

public IActionResult Create(City city) {

repository.AddCity(city);

return RedirectToAction("Index");

}

}

}
```

`Edit` 和 `Create` 操作方法将 `ViewBag.Countries` 属性设置为一个 `SelectList` 对象，该对象使用存储库中 `City.Country` 属性的唯一值进行填充。在清单 24-19 中，我使用了 `asp-items` 属性来告知标签助手从此视图包属性中获取 `option` 元素的数据。

```
@model City

@{  Layout = "_Layout"; }

Select a Country

Add

Cancel

Listing 24-19.

Using the View Bag for option Elements in the Create.cshtml File
```

如果你运行应用程序并请求 `/Home/Create` 或 `/Home/Edit` URL，你将看到 `option` 元素被创建如下：

```
Select a Country

UK

USA

France
```

### 使用自定义标签助手从模型生成 `Option` 元素

通过视图包传递 `option` 元素所需数据的问题在于，你必须记住在每个渲染使用该标签助手的视图的操作方法中生成数据。这会导致代码重复（你可以在清单 24-18 中感受到这一点），并使测试和维护控制器变得更加困难。

更好的方法是创建一个自定义标签助手来补充内置的 `SelectTagHelper` 类。我在 `Infrastructure/TagHelper` 文件夹中添加了一个名为 `SelectOptionTagHelper.cs` 的类文件，并定义了清单 24-20 中所示的类。

```
using System;

using System.Collections.Generic;

using System.Linq;

using System.Reflection;

using System.Threading.Tasks;

using Cities.Models;
```

using `Microsoft.AspNetCore.Mvc.Rendering`;

using `Microsoft.AspNetCore.Mvc.TagHelpers`;

using `Microsoft.AspNetCore.Mvc.ViewFeatures`;

using `Microsoft.AspNetCore.Razor.TagHelpers`;

namespace `Cities.Infrastructure.TagHelpers` {

[`HtmlTargetElement("select", Attributes = "model-for")`]

public class `SelectOptionTagHelper` : `TagHelper` {

private `IRepository` repository;

public `SelectOptionTagHelper`(`IRepository` repo) {

repository = repo;

}

public `ModelExpression` ModelFor { get; set; }

public override async Task `ProcessAsync`(`TagHelperContext` context,

`TagHelperOutput` output) {

output.Content.Append(

(await output.GetChildContentAsync(false)).GetContent());

object selected;

context.Items.TryGetValue(typeof(`SelectTagHelper`), out selected);

IEnumerable selectedValues = (selected as IEnumerable)

?? Enumerable.Empty();

PropertyInfo property = typeof(`City`)

.GetTypeInfo().GetDeclaredProperty(ModelFor.Name);

foreach (string country in repository.Cities

.Select(c => property.GetValue(c)).Distinct()) {

if (selectedValues.Any(s => s.Equals(country,

StringComparison.OrdinalIgnoreCase))) {

output.Content

.AppendHtml($"{country}");

} else {

output.Content.AppendHtml($"{country}");

}

}

}

}

}

**Listing 24-20.**

The `SelectOptionTagHelper.cs` File in the `Infrastructure/TagHelper` Folder

```
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.AspNetCore.Mvc.TagHelpers;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using Microsoft.AspNetCore.Razor.TagHelpers;

namespace Cities.Infrastructure.TagHelpers {

[HtmlTargetElement("select", Attributes = "model-for")]
    public class SelectOptionTagHelper : TagHelper {
        private IRepository repository;

        public SelectOptionTagHelper(IRepository repo) {
            repository = repo;
        }

        public ModelExpression ModelFor { get; set; }

        public override async Task ProcessAsync(TagHelperContext context,
                TagHelperOutput output) {
            output.Content.Append(
                (await output.GetChildContentAsync(false)).GetContent());
            object selected;
            context.Items.TryGetValue(typeof(SelectTagHelper), out selected);
            IEnumerable selectedValues = (selected as IEnumerable)
                ?? Enumerable.Empty();
            PropertyInfo property = typeof(City)
                .GetTypeInfo().GetDeclaredProperty(ModelFor.Name);
            foreach (string country in repository.Cities
                    .Select(c => property.GetValue(c)).Distinct()) {
                if (selectedValues.Any(s => s.Equals(country,
                        StringComparison.OrdinalIgnoreCase))) {
                    output.Content
                        .AppendHtml($"<option selected>{country}</option>");
                } else {
                    output.Content.AppendHtml($"<option>{country}</option>");
                }
            }
        }
    }
}
```

此标签助手操作带有`model-for`属性的`select`元素，并使用依赖注入来接收一个存储库对象，该对象使其能够独立于渲染视图的控制器访问模型数据。此标签助手定义了异步的`ProcessAsync`方法，因为它简化了获取和保留`select`元素任何现有内容的过程，这是通过`GetChildContentAsync`方法完成的。

`SelectTagHelper`通过使用其自身类型作为键的`Items`集合中的条目来指示应被选中的`option`元素的名称。标签助手获取选中项的列表，并将其与 LINQ 查询的结果结合使用，为存储库中的每个唯一值生成`option`元素。在清单 24-21 中，我更新了`select`元素，将`asp-items`属性替换为`model-for`属性，并添加了一个`@addTagHelper`表达式，仅为该视图启用自定义标签助手。

```
@model City
@addTagHelper Cities.Infrastructure.TagHelpers.SelectOptionTagHelper, Cities
@{  Layout = "_Layout"; }

<h2>Create</h2>
<form asp-action="Create" method="post">
    <div class="form-group">
        <label asp-for="Name"></label>
        <input class="form-control" asp-for="Name" />
    </div>
    <div class="form-group">
        <label asp-for="Country"></label>
        <select class="form-control" model-for="Country"></select>
    </div>
    <div class="form-group">
        <label asp-for="Population"></label>
        <input class="form-control" asp-for="Population" />
    </div>
    <button type="submit" class="btn btn-primary">Add</button>
    <a asp-action="Index" class="btn btn-secondary">Cancel</a>
</form>
```

**Listing 24-21.**

Enabling the Custom Tag Helper in the `Create.cshtml` File

新的标签助手生成相同的输出，但无需内置助手所需的视图包数据。我喜欢这种方法，因为它使操作方法专注于其特定任务，并保持了应用程序的整体结构。

### 处理文本区域

`textarea`元素用于向用户征求大量文本，通常用于非结构化数据，如备注或观察结果。`TextAreaTagHelper`负责转换`textarea`元素，并支持表 24-9 中描述的单一属性。

**表 24-9.** `TextArea` 元素的内置标签助手属性

| 名称 | 描述 |
| --- | --- |
| `asp-for` | 此属性用于指定`textarea`元素所代表的视图模型属性。 |

`TextAreaTagHelper`相对简单，为`asp-for`属性提供的值用于设置`textarea`元素上的`id`和`name`属性。为了演示此标签助手，我向`City`模型类添加了一个新属性，如清单 24-22 所示。

```
using System.ComponentModel.DataAnnotations;

namespace Cities.Models {
    public class City {
        [Display(Name = "City")]
        public string Name { get; set; }
        public string Country { get; set; }
        [DisplayFormat(DataFormatString = "{0:F2}", ApplyFormatInEditMode = true)]
        public int? Population { get; set; }
        public string Notes { get; set; }
    }
}
```

**Listing 24-22.**

Adding a Property in the `City.cs` File

在清单 24-23 中，我向`Create.cshtml`视图添加了一个`textarea`元素，使用`asp-for`属性将该元素与`City`类的`Notes`属性关联起来。

```
@model City
@addTagHelper Cities.Infrastructure.TagHelpers.SelectOptionTagHelper, Cities
@{  Layout = "_Layout"; }

<h2>Create</h2>
<form asp-action="Create" method="post">
    <div class="form-group">
        <label asp-for="Name"></label>
        <input class="form-control" asp-for="Name" />
    </div>
    <div class="form-group">
        <label asp-for="Country"></label>
        <select class="form-control" model-for="Country"></select>
    </div>
    <div class="form-group">
        <label asp-for="Population"></label>
        <input class="form-control" asp-for="Population" />
    </div>
    <div class="form-group">
        <label asp-for="Notes"></label>
        <textarea class="form-control" asp-for="Notes"></textarea>
    </div>
    <button type="submit" class="btn btn-primary">Add</button>
    <a asp-action="Index" class="btn btn-secondary">Cancel</a>
</form>
```

**Listing 24-23.**

Adding a Text Area in the `Create.cshtml` File

如果你运行应用程序并请求`/Home/Create`或`/Home/Edit` URL，你将看到发送到浏览器的 HTML 包含一个如下所示的`textarea`元素：

```
<textarea class="form-control" id="Notes" name="Notes"></textarea>
```

`TextAreaTagHelper`相对简单，但它与本章中描述的其他表单元素标签助手保持了一致性。

### 理解验证表单标签助手

还有另外两个与 HTML 表单相关的标签助手，为了完整性，我在表 24-10 中进行了描述，但将在第 27 章中详细说明。这些助手用于在用户提供的数据不符合应用程序期望时向用户提供反馈。

**表 24-10. 验证标签助手类**

| 名称 | 描述 |
| --- | --- |
| `ValidationMessage` | 此标签助手用于提供关于单个表单元素的验证反馈。 |
| `ValidationSummary` | 此标签助手用于提供关于表单中所有元素的验证反馈。 |

## 总结

在本章中，我描述了用于转换 HTML 表单元素的内置标签助手。这些标签助手确保表单直接从模型类生成，从而减少了出错的可能性，并为编写 Razor 视图提供了一致的方法。在下一章中，我将描述其余的内置标签助手，它们操作于一系列不同的 HTML 元素。

# ASP.NET Core MVC 中的标签助手

我在第 24 章中描述的标签助手主要用于生成 HTML 表单，但它们并非 ASP.NET Core MVC 提供的唯一内置标签助手。在本章中，我将介绍用于管理 JavaScript 和 CSS 样式表、为锚点元素生成 URL、为图片元素提供缓存破坏功能以及支持数据缓存的标签助手。此外，我还会介绍一个支持应用程序相对 URL 的标签助手，这有助于确保当应用程序部署到与其他应用共享的环境中时，浏览器能够访问静态内容。表 25-1 总结了本章内容。

## 表 25-1. 章节总结

| 问题 | 解决方案 | 代码清单 |
| --- | --- | --- |
| 根据托管环境包含内容 | 使用 `environment` 元素 | 1, 2, 6 |
| 选择 JavaScript 文件 | 在 `script` 元素上应用 `asp-src-include` 和 `asp-src-exclude` 属性 | 3–5 |
| 为 JavaScript 文件使用 CDN | 在 `script` 元素上应用 `asp-fallback` 属性 | 7, 8 |
| 选择 CSS 文件 | 在 `link` 元素上应用 `asp-href-include` 和 `asp-href-exclude` 属性 | |
| 为 CSS 文件使用 CDN | 在 `link` 元素上应用 `asp-fallback` 属性 | |
| 为 `anchor` 元素生成 URL | 使用 `AnchorTagHelper` 辅助工具 | |
| 确保检测到图片的更改 | 在 `img` 元素上应用 `asp-append-version` 属性 | |
| 缓存数据 | 使用 `cache` 元素 | 13–21 |
| 创建应用程序相对 URL | 在 URL 前加上 `~` 字符 | 22–24 |

## 准备示例项目

我将继续使用第 24 章中的 Cities 项目。为准备本章内容，我创建了 `wwwroot/images` 文件夹，并添加了一个名为 `city.png` 的图片文件。这是一张纽约市天际线的公共领域全景图，如图 25-1 所示。

![A338050_6_En_25_Fig1_HTML.jpg](img/A338050_6_En_25_Fig1_HTML.jpg)

**图 25-1.** 向项目中添加图片

该图片文件包含在本章的源代码下载中，可从 Apress.com 免费获取。如果你不想下载示例项目，也可以使用自己的图片替代。

本章所需的另一项更改是向项目中添加 jQuery，如代码清单 25-1 所示。单击解决方案资源管理器顶部的“显示所有文件”按钮，即可显示 `bower.json` 文件。

```json
{
  "name": "asp.net",
  "private": true,
  "dependencies": {
    "bootstrap": "3.3.6",
    "jquery": "2.2.4"
  }
}
```

**代码清单 25-1.** 向 `bower.json` 文件中添加 jQuery

如果运行该应用程序，你将能够列出存储库中的对象并创建新对象，如图 25-2 所示。

![A338050_6_En_25_Fig2_HTML.jpg](img/A338050_6_En_25_Fig2_HTML.jpg)

**图 25-2.** 运行示例应用程序

## 使用托管环境标签助手

`EnvironmentTagHelper` 类应用于自定义的 `environment` 元素，并根据托管环境（我在第 14 章中介绍过）决定是否将某个区域的内容包含在发送给浏览器的 HTML 中。这看起来可能不是一个令人兴奋的起点，但该标签助手对于充分利用我稍后将介绍的一些相关功能是必需的。`environment` 元素依赖于 `names` 属性，我在表 25-2 中对其进行了描述，以便将来快速参考。

### 表 25-2. `environment` 元素的内置标签助手属性

| 名称 | 描述 |
| --- | --- |
| `names` | 该属性用于指定一个以逗号分隔的托管环境名称列表，当环境匹配时，`environment` 元素中包含的内容将包含在发送给客户端的 HTML 中。 |

在清单 25-2 中，我在共享布局中添加了`environment`元素，为开发和生产托管环境在视图中包含不同的内容。

```html
@{
    Layout = "_Layout";
}

<h1>Cities</h1>

<environment names="Development">
    <div>This is Development</div>
</environment>

<environment names="Production">
    <div>This is Production</div>
</environment>

@RenderBody()
```

**代码清单 25-2.** 在 `_Layout.cshtml` 文件中使用 `environment` 元素

图 25-3 展示了在开发和生产托管环境中运行应用程序的效果。`environment`元素会检查当前的托管环境名称，并决定是包含其内部的内容还是将其省略（`environment`元素本身始终会从发送给客户端的 HTML 中省略）。

![A338050_6_En_25_Fig3_HTML.jpg](img/A338050_6_En_25_Fig3_HTML.jpg)

图 25-3. 使用托管环境管理内容

## 使用 JavaScript 和 CSS 标签助手

下一类内置标签助手用于通过`script`和`link`元素管理 JavaScript 文件和 CSS 样式表，这些元素通常包含在共享布局中。正如你将在后续章节中看到的，这些标签助手功能强大且灵活，但需要密切关注以避免产生意外结果。

### 管理 JavaScript 文件

`ScriptTagHelper`类是`script`元素的内置标签助手，用于管理视图中 JavaScript 文件的包含，它使用表 25-3 中描述的属性，我将在后续章节中对其进行描述。

**表 25-3. `script`元素的内置标签助手属性**

| 名称 | 描述 |
| --- | --- |
| `asp-src-include` | 此属性用于指定将包含在视图中的 JavaScript 文件。 |
| `asp-src-exclude` | 此属性用于指定将从视图中排除的 JavaScript 文件。 |
| `asp-append-version` | 此属性用于缓存破坏，如“理解缓存破坏”侧边栏中所述。 |
| `asp-fallback-src` | 此属性用于指定在内容交付网络出现问题时使用的备用 JavaScript 文件。 |
| `asp-fallback-src-include` | 此属性用于选择在内容交付网络出现问题时将使用的 JavaScript 文件。 |
| `asp-fallback-src-exclude` | 此属性用于排除 JavaScript 文件，以防止在内容交付网络出现问题时使用它们。 |
| `asp-fallback-test` | 此属性用于指定一段 JavaScript 代码片段，该片段将用于判断 JavaScript 代码是否已从内容交付网络正确加载。 |

### 选择 JavaScript 文件

`asp-src-include`属性用于使用通配模式在视图中包含 JavaScript 文件。正如我在第 7 章中解释的，通配模式支持一组用于匹配文件的通配符。作为提醒，表 25-4 描述了最常见的通配模式。

**表 25-4. 常见通配模式**

| 模式 | 示例 | 描述 |
| --- | --- | --- |
| `?` | `js/src?.js` | 此模式匹配除`/`之外的任何单个字符。该示例匹配`js`目录中任何文件名以`src`开头、后跟任意一个字符、并以`.js`结尾的文件，例如`js/src1.js`和`js/srcX.js`，但不匹配`js/src123.js`或`js/mydir/src1.js`。 |
| `*` | `js/*.js` | 此模式匹配除`/`之外的任意数量的字符。该示例匹配`js`目录中任何具有`.js`文件扩展名的文件，例如`js/src1.js`和`js/src123.js`，但不匹配`js/mydir/src1.js`。 |
| `**` | `js/**/*.js` | 此模式匹配包括`/`在内的任意数量的字符。该示例匹配`js`目录或其任何子目录中任何具有`.js`扩展名的文件，例如`/js/src1.js`和`/js/mydir/src1.js`。 |

在`asp-src-include`属性中使用`globbing`模式意味着视图将始终包含应用程序中的 JavaScript 文件，即使文件的名称或路径发生变化，或者文件被添加或删除。在清单 25-3 中，我选择了 jQuery 包的 JavaScript 文件，Bower 会将这些文件安装到`wwwroot/lib/jquery/dist`文件夹中。

```
Cities

@RenderBody()
```

清单 25-3. 在 `_Layout.cshtml` 文件中选择 JavaScript 文件

我在这个示例中使用的模式是一种常见模式。模式在`wwwroot`文件夹内进行评估，jQuery 库以名为`jquery.js`的单个 JavaScript 文件形式提供。

`globbing`模式试图选择 jQuery 文件，同时适应 jQuery 分发方式的任何未来变化，例如更改 JavaScript 文件名。如果你运行该示例并检查发送给客户端的 HTML，你会发现其中存在一个问题，如下所示：

```
Cities
```

`ScriptTagHelper`类会为每个与传递给`asp-src-include`属性的模式匹配的文件生成一个`script`元素。它不仅选择了`jquery.js`文件，还包含了`jquery.min.js`文件的元素，后者是`jquery.js`文件的压缩版本，大多数应用程序都会使用它，因为它包含相同的代码，但表达方式更紧凑、可读性较差。你可能没有意识到 jQuery 分发版包含一个压缩文件，因为 Visual Studio 默认会隐藏它。要显示`wwwroot/lib/jquery/dist`文件夹的完整内容，你需要在解决方案资源管理器中展开`jquery.js`项，然后再次展开`jquery.min.js`项，如图 25-4 所示。

![A338050_6_En_25_Fig4_HTML.jpg](img/A338050_6_En_25_Fig4_HTML.jpg)

图 25-4. 在解决方案资源管理器中显示目录的完整内容

我在清单 25-3 中使用的模式将 jQuery 代码以原始形式和压缩形式两次发送到浏览器，这浪费了带宽并降低了应用程序的速度。对于某些库，这还可能导致错误或意外行为。有三种方法可以解决这个问题，我将在以下各节中介绍。

### 使用源映射

JavaScript 文件被压缩以使其更小，这意味着它们可以更快地发送到客户端，并且占用更少的带宽。压缩过程会移除文件中的所有空白，并重命名函数和变量，以便像`myHelpfullyNamedFunction`这样有意义的名称会被更少的字符表示，例如`x1`。当使用浏览器的 JavaScript 调试器来追踪压缩代码中的问题时，像`x1`这样的名称几乎不可能让你跟踪代码的执行过程。

`jquery.min.map`文件是一个源映射，某些浏览器可以使用它来帮助调试压缩代码，它提供了压缩代码与开发者可读的未压缩源文件之间的映射。

在我撰写本文时，源映射并非一个普遍支持的功能，但你可以在最新版本的 Chrome 和 Edge 中使用它们。例如，在 Chrome 中，如果开发者工具窗口打开，浏览器会自动请求源映射文件，这意味着你可以始终将压缩版本的 JavaScript 文件发送到浏览器，并且仍然能够轻松调试它们。

### 缩小 Globbing 模式的范围

许多包都提供其 JavaScript 文件的常规版本和压缩版本，如果你只打算使用压缩版本，那么你可以限制`globbing`模式匹配的文件集，如清单 25-4 所示。如果你预计不需要调试 jQuery 库（该库编写良好且问题很少），或者你知道目标浏览器支持源映射，那么这是一种不错的方法。

```
Cities

@RenderBody()
```

清单 25-4. 在 `_Layout.cshtml` 文件中仅选择压缩后的 JavaScript 文件

如果你运行示例并检查发送到浏览器的 HTML，你会看到只包含了压缩后的 jQuery 文件。

### 排除文件

使用常规版本的 JavaScript 文件而非压缩版本会更困难，因为通配模式使得排除文件变得不易。幸运的是，你可以使用`asp-src-exclude`属性从`asp-src-include`属性匹配的列表中移除文件，如清单 25-5 所示。

```
Cities

@RenderBody()
```

清单 25-5. 在 `_Layout.cshtml` 文件中排除文件

如果你运行应用程序并检查发送到浏览器的 HTML，你会看到只包含了常规版本的 JavaScript 文件。

### 使用托管环境选择文件

一种常见的方法是在开发过程中使用常规的 JavaScript 文件，这便于调试，而在生产环境中使用压缩文件，以减少带宽消耗。这可以通过使用`environment`元素根据托管环境有选择地包含`script`元素来实现，如清单 25-6 所示。

```
Cities

@RenderBody()
```

### 清单 25-6. 在 `_Layout.cshtml` 文件中使用托管环境选择文件

这种方法的优势在于使应用程序适应托管环境，但确实意味着你需要编写并维护多组 `script` 元素。

### 理解缓存破坏

静态内容（如图片、CSS 样式表和 JavaScript 文件）通常会被缓存，以阻止对很少更改的内容的请求到达应用服务器。缓存可以通过不同方式实现：浏览器可以被服务器告知缓存内容，应用程序可以使用缓存服务器来补充应用服务器，或者内容可以通过内容分发网络进行分发。并非所有缓存都在你的控制之下。例如，大型企业通常会安装缓存以减少带宽需求，因为相当大比例的请求往往指向相同的站点或应用程序。

缓存的一个问题是，当你部署静态文件的新版本时，客户端不会立即收到，因为它们的请求仍然由之前缓存的内容提供服务。最终，缓存的内容会过期，新内容将被使用，但这会留下一段时期，在此期间应用程序控制器生成的动态内容与缓存提供的静态内容不同步。这可能导致布局问题或意外的应用程序行为，具体取决于已更新的内容。

解决这个问题被称为缓存破坏。其理念是允许缓存处理静态内容，但同时立即反映服务器端所做的任何更改。标签助手类通过在静态内容的 URL 中添加一个包含校验和（作为版本号）的查询字符串来支持缓存破坏。例如，对于 JavaScript 文件，`ScriptTagHelper` 类通过 `asp-append-version` 属性支持缓存破坏，如下所示：

```html
<script src="~/lib/jquery/dist/jquery.min.js" asp-append-version="true"></script>
```

启用缓存破坏功能后，在发送到浏览器的 HTML 中会生成如下元素：

```html
<script src="~/lib/jquery/dist/jquery.min.js?v=U2b7hWnW0"></script>
```

标签助手将使用相同的版本号，直到你更改文件内容（例如通过更新 JavaScript 库），此时会计算出不同的校验和。版本号的添加意味着每次更改文件时，客户端都会请求一个不同的 URL，缓存会将其视为对新内容的请求，而之前缓存的内容无法满足该请求，因此会将其传递给应用服务器。然后，该内容会像往常一样被缓存，直到下一次更新，届时会产生另一个带有不同版本的 URL。

### 使用内容分发网络

内容分发网络（CDN）用于将应用程序内容的请求卸载到更靠近用户的服务器。浏览器不是从你的服务器请求 JavaScript 文件，而是从一个解析为地理上本地服务器的主机名请求文件，这减少了加载文件所需的时间，并减少了你需要为应用程序配置的带宽。如果你拥有大量地理分布广泛的用户，那么注册 CDN 在商业上是有意义的，但即使是最小、最简单的应用程序也可以从使用大型科技公司运营的免费 CDN 中受益，以交付常见的 JavaScript 包，例如 jQuery。

在本章中，我将使用 Microsoft CDN，它提供对流行包的免费访问，其列表可在 `www.asp.net/ajax/cdn` 找到。我使用的是 jQuery 2.2.4，该版本的 Microsoft CDN 有三个 URL：

*   `http://ajax.aspnetcdn.com/ajax/jQuery/jquery-2.2.4.js`
*   `http://ajax.aspnetcdn.com/ajax/jQuery/jquery-2.2.4.min.js`
*   `http://ajax.aspnetcdn.com/ajax/jQuery/jquery-2.2.4.min.map`

这些 URL 提供了常规 JavaScript 文件、压缩后的 JavaScript 文件以及压缩文件的源映射。在清单 25-7 中，我将本地文件替换为从 CDN 获取的压缩文件。

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>@ViewData["Title"] - Cities</title>
    <script src="http://ajax.aspnetcdn.com/ajax/jQuery/jquery-2.2.4.min.js"></script>
</head>
<body>
    @RenderBody()
</body>
</html>
```

### 清单 25-7. 在 `_Layout.cshtml` 文件中使用 CDN

指定 CDN 意味着对 jQuery 的请求不会到达应用程序的服务器。CDN 的问题在于它们不受你所在组织的控制，这意味着它们可能会失败，导致你的应用程序仍在运行但无法按预期工作，因为 CDN 内容不可用。为了帮助解决这个问题，`ScriptTagHelper` 类提供了在客户端无法加载 CDN 内容时回退到本地文件的能力，如清单 25-8 所示。

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>@ViewData["Title"] - Cities</title>
    <script src="http://ajax.aspnetcdn.com/ajax/jQuery/jquery-2.2.4.min.js"
            asp-fallback-src="~/lib/jquery/dist/jquery.min.js"
            asp-fallback-test="window.jQuery">
    </script>
</head>
<body>
    @RenderBody()
</body>
</html>
```

### 清单 25-8. 在 `_Layout.cshtml` 文件中使用 CDN 回退

`asp-fallback-src-include` 和 `asp-fallback-src-exclude` 属性用于选择和排除本地文件，这些文件将在 CDN 无法提供常规 `src` 属性指定的文件时使用。为了判断 CDN 是否正常工作，`asp-fallback-test` 属性用于定义一个 JavaScript 片段，该片段将在浏览器中评估。如果该片段评估为 `false`，则会请求回退文件。

要了解其工作原理，请运行应用程序并检查发送到客户端的 HTML。你会看到 `ScriptTagHelper` 类已从 `asp-fallback-test` 属性中获取片段，并用它创建了另一个 `script` 元素，如下所示：

```html
<script>
    (window.jQuery||document.write("\u003Cscript
    src=\u0022\/lib\/jquery\/dist\/jquery.min.js
    \u0022\u003E\u003C\/script\u003E"));
</script>
```

你在 `asp-fallback-test` 属性中指定的 JavaScript 片段必须返回 `true`（如果来自 CDN 的文件已加载），否则返回 `false`。最简单的方法通常是检查 JavaScript 代码提供的功能的入口点。`jQuery` 库在全局 `window` 对象上创建了一个名为 `jQuery` 的函数，这就是我在清单 25-8 中测试的内容。你需要为从 CDN 加载的每个文件找到等效的测试。

测试回退设置非常重要，因为只有当 CDN 停止工作且用户无法访问你的应用时，你才会发现它们是否失效。检查回退最简单的方法是，将 `src` 属性指定的文件名改为一个你确定不存在的名称（我通常在文件名后附加 `FAIL` 这个词），然后使用 F12 开发者工具查看浏览器发出的网络请求。你应该会看到 CDN 文件出现错误，随后是对回退文件的请求。

## 注意

CDN 回退功能依赖于浏览器按照定义顺序同步加载并执行 `script` 元素的内容。目前有多种技术通过异步处理来加速 JavaScript 的加载和执行，但这可能导致在浏览器从 CDN 获取文件并执行其内容之前，回退测试就已经执行了。这会导致即使 CDN 正常工作，也会请求回退文件，从而首先破坏了使用 CDN 的意义。请勿将异步脚本加载与 CDN 回退功能混合使用。

## 管理 CSS 样式表

`LinkTagHelper` 类是用于 `link` 元素的内置标记帮助程序，用于在视图中管理 CSS 样式表的包含。此标记帮助程序支持表 25-5 中描述的属性，我将在以下各节中进行演示。

### 表 25-5. `link` 元素的内置标记帮助程序属性

| 名称 | 描述 |
| --- | --- |
| `asp-href-include` | 此属性用于为输出元素的 `href` 属性选择文件。 |
| `asp-href-exclude` | 此属性用于从输出元素的 `href` 属性中排除文件。 |
| `asp-append-version` | 此属性用于启用缓存破坏，如“了解缓存破坏”侧边栏中所述。 |
| `asp-fallback-href` | 此属性用于在 CDN 出现问题时指定回退文件。 |
| `asp-fallback-href-include` | 此属性用于选择在 CDN 出现问题时将使用的文件。 |
| `asp-fallback-href-exclude` | 此属性用于从 CDN 出现问题时将使用的文件集中排除文件。 |
| `asp-fallback-href-test-class` | 此属性用于指定将用于测试 CDN 的 CSS 类。 |
| `asp-fallback-href-test-property` | 此属性用于指定将用于测试 CDN 的 CSS 属性。 |
| `asp-fallback-href-test-value` | 此属性用于指定将用于测试 CDN 的 CSS 值。 |

### 选择样式表

`LinkTagHelper` 与 `ScriptTagHelper` 共享许多功能，包括支持使用通配符模式来选择或排除 CSS 文件，这样就不必单独指定它们。能够精确选择 CSS 文件与选择 JavaScript 文件同样重要，因为样式表也有常规版本和压缩版本，并且也支持源映射。我在本书中一直用于设置 HTML 元素样式的流行 Bootstrap 包，将其 CSS 样式表包含在 `wwwroot/lib/bootstrap/dist/css` 文件夹中。如果你在解决方案资源管理器中展开所有项目，你会看到有四个可用文件，如图 25-5 所示。

![A338050_6_En_25_Fig5_HTML.jpg](img/A338050_6_En_25_Fig5_HTML.jpg)

`图 25-5.` Bootstrap 分发文件

`boostrap.css` 文件是常规样式表，`boostrap.min.css` 文件是压缩版本，`bootstrap.css.map` 文件是源映射。其他文件是默认的 Bootstrap 主题，同样也有常规、压缩和源映射文件。在清单 25-9 中，我使用了 `asp-href-include` 属性来选择压缩后的样式表。（我还移除了加载 jQuery 的 `script` 元素，它已不再需要。）

```
Cities

@RenderBody()
```

清单 25-9. 在 `_Layout.cshtml` 文件中选择样式表

选择 CSS 文件时，需要与选择 JavaScript 文件时同样注意细节，因为很容易为同一文件的多个版本或你不想要的文件生成 `link` 元素。你可以采用我在上一节中为 JavaScript 文件描述的三种方法来控制所选文件：缩小通配符模式、使用 `asp-href-exclude` 属性排除文件，以及使用 `environment` 元素在重复的元素集之间进行选择。

### 使用内容分发网络

`LinkTag` 帮助程序类提供了一组属性，用于在 CDN 不可用时回退到本地内容，尽管测试样式表是否已加载的过程比测试 JavaScript 文件要稍微复杂一些。在清单 25-10 中，我使用了 Bootstrap 库的 MaxCDN URL，只是为了展示微软平台之外的一个替代方案（MaxCDN 是 Bootstrap 项目推荐的 CDN）。

```
Cities

@RenderBody()
```

清单 25-10. 在 `_Layout.cshtml` 文件中使用 CDN 加载 CSS

`href` 属性用于指定 CDN URL，我使用了 `asp-fallback-href-include` 属性来选择在 CDN 不可用时将使用的文件。然而，测试 CDN 是否工作需要使用三个不同的属性，并且需要理解所使用的 CSS 样式表定义的 CSS 类。

CSS 回退功能的工作原理是向文档中添加一个 `meta` 元素，该元素被添加到由 `asp-fallback-test-class` 属性定义的类中。我在清单中指定了 `btn` 类，这意味着像下面这样的元素将被添加到发送给浏览器的 HTML 中：

```
<meta class="btn" />
```

你指定的 CSS 类必须定义在将从 CDN 加载的样式表中。我指定的 `btn` 类为 Bootstrap 按钮元素提供了基本格式。

`asp-fallback-test-property` 属性用于指定由 CSS 类设置的 CSS 属性，`asp-fallback-test-value` 属性用于指定该属性将被设置的值。标记帮助程序向视图添加 JavaScript，该 JavaScript 测试 `meta` 元素上 CSS 属性的值，以确定样式表是否已加载，如果没有，则为回退文件添加 `link` 元素。Bootstrap 的 `btn` 类将 `display` 属性设置为 `inline-block`，这提供了测试浏览器是否能够从 CDN 加载 Bootstrap 样式表的方法。

**提示**

找出如何测试像 Bootstrap 这样的第三方包的最简单方法是使用浏览器的 F12 开发者工具。为了确定清单 25-10 中的测试，我将一个元素分配给了 `btn` 类，然后在浏览器中检查它，查看该类更改的各个 CSS 属性。我发现这比试图通读冗长复杂的样式表要容易得多。

### 使用定位点元素

`a` 元素是在应用程序中导航以及向应用程序发送 `GET` 请求以请求不同内容的基本工具。`AnchorTagHelper` 类用于转换 `a` 元素的 `href` 属性，使其指向使用路由系统生成的 URL，使用表 25-6 中描述的属性。

### 表 25-6.