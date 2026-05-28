# 18. 依赖注入

在本章中，我将描述依赖注入（DI），这是一种有助于创建灵活应用程序并简化单元测试的技术。依赖注入可能是一个难以理解的主题，无论是关于它为何有用，还是如何执行。为此，我将循序渐进，从构建应用程序组件的传统方式开始，逐步解释依赖注入的工作原理及其重要性。表 18-1 将依赖注入置于上下文中。

**表 18-1.** 将依赖注入置于上下文中

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | 依赖注入使得创建松散耦合的组件变得容易，这通常意味着组件消费由接口定义的功能，而无需直接了解正在使用哪些实现类。 |
| 它为什么有用？ | 依赖注入通过更改实现定义应用程序功能的接口的组件，使得更改应用程序的行为更加容易。它还使得组件更容易被隔离以进行单元测试。 |
| 如何使用它？ | `Startup`类用于指定哪些实现类用于交付应用程序使用的接口所指定的功能。当创建新对象（如控制器）来处理请求时，它们会自动获得所需的实现类实例。 |
| 是否有任何陷阱或限制？ | 主要限制是类将其服务的使用声明为构造函数参数，这可能导致构造函数的唯一作用是接收依赖项并将其分配给实例字段。 |
| 是否有替代方案？ | 您不必在自己的代码中使用依赖注入，但了解它的工作原理是有帮助的，因为 MVC 使用它来为开发者提供功能。 |

表 18-2 总结了本章内容。

**表 18-2.** 章节总结

| 问题 | 解决方案 | 列表 |
| --- | --- | --- |
| 创建松散耦合的组件 | 通过接口隔离类，并使用外部映射将它们连接起来 | 9–16 |
| 在组件（如控制器）中声明依赖项 | 定义组件所需类型的构造函数参数 | |
| 配置服务映射 | 将映射添加到`Startup`类 | 18, 20–26 |
| 对具有依赖项的组件进行单元测试 | 创建服务接口的模拟实现，并在单元测试中创建组件时将其作为构造函数参数传递 | |
| 指定实现对象的创建方式 | 使用适合所管理服务的生命周期方法创建服务映射 | 27–31 |
| 在控制器的单个操作方法中接收依赖项 | 使用操作注入 | |
| 在控制器中手动请求实现对象 | 使用`HttpContext.RequestServices`属性 | |

## 准备示例项目

对于本章，我使用 ASP.NET Core Web 应用程序（.NET Core）模板创建了一个名为`DependencyInjection`的新空项目。列表 18-1 显示了`Startup`类，该类配置了项目的服务和中间件组件。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;

namespace DependencyInjection {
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

**列表 18-1.** `DependencyInjection`文件夹中`Startup.cs`文件的内容

## 创建模型和仓库

本章的示例需要一个简单的模型，我通过创建`Models`文件夹并添加一个名为`Product.cs`的类文件来创建该模型，我使用该文件定义了列表 18-2 中所示的类。

```csharp
namespace DependencyInjection.Models {
    public class Product {
        public string Name { get; set; }
        public decimal Price { get; set; }
    }
}
```

**列表 18-2.** `Models`文件夹中`Product.cs`文件的内容

为了管理模型，我向`Models`文件夹添加了一个名为`IRepository.cs`的类，并使用它定义了列表 18-3 中所示的接口。

```csharp
using System.Collections.Generic;

namespace DependencyInjection.Models {
    public interface IRepository {
        IEnumerable<Product> Products { get; }
        Product this[string name] { get; }
        void AddProduct(Product product);
        void DeleteProduct(Product product);
    }
}
```

**列表 18-3.** `Models`文件夹中`IRepository.cs`文件的内容

该接口定义了可以对`Product`对象集合执行的操作。为了提供该接口的实现，我向`Models`文件夹添加了一个名为`MemoryRepository.cs`的类文件，并定义了列表 18-4 中所示的类。

```csharp
using System.Collections.Generic;

namespace DependencyInjection.Models {
    public class MemoryRepository : IRepository {
        private Dictionary<string, Product> products;
        public MemoryRepository() {
            products = new Dictionary<string, Product>();
            new List<Product> {
                new Product { Name = "Kayak", Price = 275M },
                new Product { Name = "Lifejacket", Price = 48.95M },
                new Product { Name = "Soccer ball", Price = 19.50M }
            }.ForEach(p => AddProduct(p));
        }
        public IEnumerable<Product> Products => products.Values;
        public Product this[string name] => products[name];
        public void AddProduct(Product product) =>
            products[product.Name] = product;
        public void DeleteProduct(Product product) =>
            products.Remove(product.Name);
    }
}
```

**列表 18-4.** `Models`文件夹中`MemoryRepository.cs`文件的内容

`MemoryRepository`类将其模型对象存储在内存中，使用字典。这意味着没有持久化存储，停止或重启应用程序会将模型重置为构造函数中创建的示例数据对象。对于真实项目来说，这不是明智的做法，但对于本章来说已经足够，因为本章的重点是应用程序工作的不同方面。

## 创建控制器和视图

我创建了`Controllers`文件夹，添加了一个名为`HomeController.cs`的类文件，并用它来定义清单 18-5 所示的类。

# 依赖注入

该控制器只有一个动作方法，它使用`View`方法创建一个`ViewResult`，该结果将渲染默认视图。为了创建与该动作方法关联的视图，我创建了`Views/Home`文件夹，并添加了一个名为`Index.cshtml`的 Razor 文件。清单 18-6 显示了我添加到视图中的标记。

```csharp
using Microsoft.AspNetCore.Mvc;
namespace DependencyInjection.Controllers {
public class HomeController : Controller {
public ViewResult Index() => View();
}
}
```

```razor
@model IEnumerable
@{ Layout = null; }

Dependency Injection

@if (ViewData.Count > 0) {

@foreach (var kvp in ViewData) {
@kvp.Key@kvp.Value
}

}

NamePrice

@if (Model == null) {
No Model Data
} else {
@foreach (var p in Model) {

@p.Name
@string.Format("{0:C2}", p.Price)

}
}
```

该视图使用`Product`对象的枚举进行强类型化，视图的主要内容是一个 HTML 表格。如果控制器没有提供任何模型数据，则表格中仅显示一条消息。如果有模型数据，则为枚举中的每个`Product`对象向表格添加一行。还有一个表格，如果视图包中有任何键和值，则会枚举它们，否则隐藏。我将在本章后面使用此表格。

该视图依赖 Bootstrap CSS 包来设置 HTML 元素的样式。为了将 Bootstrap 添加到项目中，我使用了 Bower 配置文件项模板创建了`bower.json`文件，并将 Bootstrap 包添加到`dependencies`部分，如清单 18-7 所示。

```json
{
"name": "asp.net",
"private": true,
"dependencies": {
"bootstrap": "4.0.0-alpha.6"
}
}
```

最后的准备工作是在`Views`文件夹中创建`_ViewImports.cshtml`文件，该文件设置内置的标签助手以供 Razor 视图使用，并导入模型命名空间，如清单 18-8 所示。

```razor
@using DependencyInjection.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

## 创建单元测试项目

我使用了 xUnit 测试项目（.NET Core）模板创建了一个名为`DependencyInjection.Tests`的项目，遵循第 7 章中描述的过程。我删除了`UnitTest1.cs`文件，因此项目中没有任何测试。

如果你运行该应用程序，你将看到如图 18-1 所示的结果。

![A338050_7_En_18_Fig1_HTML.jpg](img/A338050_7_En_18_Fig1_HTML.jpg)

图 18-1. 运行示例应用程序

## 创建松散耦合的组件

图 18-1 显示没有模型数据的原因，是因为`HomeController`类（需要将模型数据传递给其视图）与`MemoryRepository`类（包含模型数据）之间没有关系。在 MVC 应用程序中连接组件时，目标是能够轻松地用相同功能的替代实现替换组件。

能够替换组件可以实现有效的单元测试，使得在不同托管环境（例如开发和生产服务器）中轻松更改应用程序行为成为可能，并简化长期应用程序维护。

在接下来的章节中，我将首先解释替代方法及其带来的问题。这似乎是一种解释依赖注入功能的间接方式，但 DI 面临的挑战之一是，它解决的问题在编写代码时并不总是显而易见，并且只在开发周期的后期才会出现。

## 审视依赖注入

依赖注入是读者最常联系我讨论的主题之一。大约一半的邮件抱怨我“强迫”他们使用 DI。奇怪的是，另一半则抱怨我没有足够强调 DI 的好处，其他读者可能没有意识到它有多有用。

依赖注入可能是一个难以理解的主题，其价值也存在争议。DI 可以是一个有用的工具，但并非每个人都喜欢它——或需要它。

如果你不进行单元测试，或者你正在一个小的、自包含且稳定的项目上工作，DI 提供的好处有限。理解 DI 的工作原理仍然有帮助，因为 DI 用于访问一些重要的 MVC 功能，但你并不总是需要在控制器和你编写的其他类中拥抱 DI。

我在自己的项目中使用 DI，主要是因为我发现项目往往会走向意想不到的方向，能够轻松地用新实现替换组件可以为我节省大量繁琐且容易出错的工作。我宁愿在项目开始时付出一些努力，也不愿在以后进行复杂的编辑。我对依赖注入并不教条——它解决的问题并非在每个项目中都会出现。只有你能确定你的项目是否需要 DI，也只有你能评估其收益和成本。

## 检查紧密耦合的组件

对于大多数开发者来说，自然的倾向是采取最直接的方式解决问题。对于示例应用程序，这意味着使用`new`关键字来创建控制器获取模型数据所需的仓库对象，如清单 18-9 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using DependencyInjection.Models;
namespace DependencyInjection.Controllers {
public class HomeController : Controller {
public ViewResult Index() => View(new MemoryRepository().Products);
}
}
```

这段代码的好处是它能工作。如果你运行应用程序，你将在浏览器中看到模型对象的详细信息，如图 18-2 所示。

![A338050_7_En_18_Fig2_HTML.jpg](img/A338050_7_En_18_Fig2_HTML.jpg)

图 18-2. 显示模型数据

坏处是`Home`控制器和`MemoryRepository`类现在紧密耦合，这意味着我无法在不修改`HomeController`类的情况下替换仓库。正如我在第 7 章中解释的，执行有效的单元测试意味着能够隔离单个组件，但我无法在不隐式测试仓库类的情况下测试清单 18-9 中的`Index`动作方法。如果我的单元测试失败，我将不知道问题是出在控制器、仓库还是仓库依赖的其他组件。实际上，`Home`控制器和`MemoryRepository`形成了一个单一的个体单元，如图 18-3 所示。

![A338050_7_En_18_Fig3_HTML.jpg](img/A338050_7_En_18_Fig3_HTML.jpg)

图 18-3. 紧密耦合组件的影响

## 解耦组件以进行单元测试