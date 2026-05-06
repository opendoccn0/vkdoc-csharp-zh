# MVC 必备工具

本章将介绍三种每位 MVC 程序员都应掌握的工具：依赖注入（DI）容器、单元测试框架和模拟工具。

我们为本书选择了这三种工具的具体实现，但每种工具都有多种替代方案。如果你不习惯我们使用的工具，也不必担心。市面上有众多选择，你一定能找到符合你思维和工作流程的工具。

正如我们在第 3 章中提到的，`Ninject` 是我们首选的 DI 容器。它简单、优雅且易于使用。虽然存在更复杂的替代方案，但我们喜欢 `Ninject` 只需最少配置即可工作的方式。我们将模式视为起点而非法则，并且发现使用 `Ninject` 定制 DI 以适应不同项目和工作流程非常容易。如果你不喜欢 `Ninject`，我们推荐尝试 `Unity`，它是微软的替代方案之一。

对于单元测试，我们将使用 Visual Studio 内置的支持。我们过去使用 `NUnit`，这是最流行的 .NET 单元测试框架，但微软大力改进了 Visual Studio 中的单元测试支持（现在已包含在免费的 Visual Studio 版本中）。结果是一个与 IDE 其他部分紧密集成的单元测试框架，并且实际上已经变得相当不错。

我们选择的第三个工具是 `Moq`，这是一个模拟工具包。我们使用 `Moq` 创建接口的实现，用于单元测试。程序员对 `Moq` 要么爱要么恨，没有中间地带。你要么觉得其语法优雅且富有表现力，要么每次使用它时都会咒骂。如果你实在无法接受它，我们建议看看 `Rhino Mocks`，这是一个不错的替代方案。

我们将介绍这些工具中的每一个，并演示它们的核心功能。我们不会对这些工具进行详尽无遗的覆盖——每个工具本身都足以写成一本书——但我们提供了足够的信息让你入门，并且关键的是，能够跟随本书其余部分的示例。

![Image](img/square.jpg)**注意** 本章假设你希望获得 MVC 框架带来的所有好处，包括支持大量测试的架构，以及强调创建易于修改和维护的应用程序。我们热爱这些东西，没有它就不会构建应用程序，但我们知道有些读者只想了解 MVC 框架提供的功能，而不想深入开发理念和方法论。我们不会试图改变你——这是个人决定，你知道如何最好地交付你的项目。我们建议你至少快速浏览本章，了解有哪些可用内容，但如果你不是单元测试类型，可以跳到下一章，看看如何构建一个实际的 MVC 示例应用程序。

### 创建示例项目

我们将首先创建一个简单的示例项目，用于本章的演示。我们使用 `ASP.NET MVC 4 Web Application` 模板创建了一个新的 Visual Studio 项目，并选择了 `Empty` 选项来创建一个没有初始内容的 MVC 项目。这与我们迄今为止所有章节中开始的项目类型相同，我们将此示例项目命名为 `EssentialTools`。

#### 创建模型类

接下来，在 `Models` 项目文件夹中添加一个名为 `Product.cs` 的类文件，并将其内容设置为与清单 6-1 匹配。这与前几章使用的模型类相同，唯一的更改是命名空间与 `EssentialTools` 项目的命名空间匹配。

*清单 6-1. Product 模型类*

```
namespace EssentialTools.Models {
    public class Product {

        public int ProductID { get; set; }
        public string Name { get; set; }
        public string Description { get; set; }
        public decimal Price { get; set; }
        public string Category { set; get; }
    }
}
```

我们还想添加一个类，用于计算 `Product` 对象集合的总价。在 `Models` 文件夹中添加一个名为 `LinqValueCalculator.cs` 的新类文件，并将其内容设置为与清单 6-2 匹配。

*清单 6-2. LinqValueCalculator 类*

```
using System.Collections.Generic;
using System.Linq;

namespace EssentialTools.Models {

    public class LinqValueCalculator {

        public decimal ValueProducts(IEnumerable<Product> products) {
            return products.Sum(p => p.Price);
        }
    }
}
```

`LinqValueCalculator` 类定义了一个名为 `ValueProducts` 的方法，该方法使用 LINQ 的 `Sum` 方法将传递给方法的可枚举对象中每个 `Product` 对象的 `Price` 属性值相加（这是我们经常使用的一个很好的 LINQ 特性）。

我们的最后一个模型类名为 `ShoppingCart`，它表示一个 `Product` 对象的集合，并使用 `LinqValueCalculator` 来确定总价值。创建一个名为 `ShoppingCart.cs` 的新类文件，并确保其内容与清单 6-3 所示一致。

*清单 6-3. ShoppingCart 类*

```
using System.Collections.Generic;

namespace EssentialTools.Models {
    public class ShoppingCart {
        private LinqValueCalculator calc;

        public ShoppingCart(LinqValueCalculator calcParam) {
            calc = calcParam;
        }

        public IEnumerable<Product> Products { get; set; }

        public decimal CalculateProductTotal() {
            return calc.ValueProducts(Products);
        }
    }
}
```

#### 添加控制器

在 `Controllers` 文件夹中添加一个名为 `HomeController` 的新控制器，并将其内容设置为与清单 6-4 匹配。`Index` 操作方法创建一个 `Product` 对象数组，并使用 `LinqValueCalculator` 类计算总价值，然后将结果传递给 `View` 方法。我们在调用 `View` 方法时未指定视图，因此将使用默认视图。

*清单 6-4. Home 控制器*

```
using EssentialTools.Models;
using System.Web.Mvc;
using System.Linq;

namespace EssentialTools.Controllers {
    public class HomeController : Controller {
        private Product[] products = {
            new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
            new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
            new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
            new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
        };

        public ActionResult Index() {

            LinqValueCalculator calc = new LinqValueCalculator();

            ShoppingCart cart = new ShoppingCart(calc) { Products = products };

            decimal totalValue = cart.CalculateProductTotal();

            return View(totalValue);            
        }
    }
}
```



#### 添加视图

项目中最后要添加的是视图。在 `Home` 控制器中右键单击 `Index` 操作方法，然后选择 `添加视图`。创建一个名为 `Index` 的视图，该视图是强类型的，视图模型对象为 `decimal`。创建文件后，修改其内容，使其与代码清单 6-5 一致。

*代码清单 6-5\. Index.cshtml 文件*

```
@model decimal

@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Value</title>
</head>
<body>
    <div>
        Total value is $@Model    
    </div>
</body>
</html>
```

这是一个非常简单的视图，它使用 `@Model` 表达式来显示从操作方法传递过来的 `decimal` 值。如果启动项目，你将看到由 `LinqValueCalculator` 类计算出的总值，如图 6-1 所示。

![Image](img/9781430242369_Fig06-01.jpg)

*图 6-1\. 测试示例应用*

这是一个非常简单的项目，但它为我们在本章中描述的不同工具和技术奠定了基础。

### 使用 Ninject

我们在第 3 章中介绍了 DI 的概念。回顾一下，其思想是解耦 MVC 应用程序中的组件，我们通过接口和 DI 的组合来实现这一点。在接下来的章节中，我们将解释我们在示例应用中故意制造的问题，并展示如何使用我们最喜欢的 DI 包 Ninject 来解决它。

#### 理解问题

在示例应用中，我们创建了一个 DI 可以解决的问题示例。我们简单的示例项目依赖于紧密耦合的类：`ShoppingCart` 类与 `LinqValueCalculator` 类紧密耦合，而 `HomeController` 类与 `ShoppingCart` 和 `LinqValueCalculator` 都紧密耦合。这意味着，如果我们想替换 `LinqValueCalculator` 类，就必须找到并修改与其紧密耦合的类中的引用。对于这样一个简单的项目来说，这不是问题，但在实际项目中，这会变成一个繁琐且容易出错的过程，尤其是当我们想要在不同的计算器实现之间切换，而不仅仅是替换一个类时。

##### 应用接口

我们可以通过使用 C# 接口将计算器功能的定义与其实现分离，从而解决部分问题。为了演示这一点，我们将 `IValueCalculator.cs` 文件添加到 `Models` 文件夹，并创建了如代码清单 6-6 所示的接口。

*代码清单 6-6\. IValueCalculator 接口*

```
using System.Collections.Generic;

namespace EssentialTools.Models {
    public interface IValueCalculator {

        decimal ValueProducts(IEnumerable<Product> products);
    }
}
```

然后，我们可以在 `LinqValueCalculator` 类中实现这个接口，如代码清单 6-7 所示。

*代码清单 6-7\. 将接口应用于 LinqValueCalculator 类*

```
using System.Collections.Generic;
using System.Linq;

namespace EssentialTools.Models {

    public class LinqValueCalculator: IValueCalculator {

        public decimal ValueProducts(IEnumerable<Product> products) {
            return products.Sum(p => p.Price);
        }
    }
}
```

该接口允许我们打破 `ShoppingCart` 和 `LinqValueCalculator` 类之间的紧密耦合，如代码清单 6-8 所示。

*代码清单 6-8\. 将接口应用于 ShoppingCart 类*

```
using System.Collections.Generic;

namespace EssentialTools.Models {
    public class ShoppingCart {
private IValueCalculator calc;

        public ShoppingCart(IValueCalculator calcParam) {
            calc = calcParam;
        }

        public IEnumerable<Product> Products { get; set; }

        public decimal CalculateProductTotal() {
            return calc.ValueProducts(Products);
        }
    }
}
```

我们取得了一些进展，但 C# 要求我们在实例化时为接口指定实现类，这很合理，因为它需要知道我们想要使用*哪个*实现类。这意味着在 `Home` 控制器中，当我们创建 `LinqValueCalculator` 对象时，仍然存在问题：

```
...
public ActionResult Index() {

    IValueCalculator calc = new LinqValueCalculator();

    ShoppingCart cart = new ShoppingCart(calc) { Products = products };

    decimal totalValue = cart.CalculateProductTotal();

    return View(totalValue);            
}
...
```

我们使用 Ninject 的目标是达到这样一种状态：我们指定要实例化 `IValueCalculator` 接口的一个实现，但具体需要哪个实现的细节并不包含在 `Home` 控制器的代码中。

#### 将 Ninject 添加到 Visual Studio 项目

将 Ninject 添加到 MVC 项目的最简单方法是使用 Visual Studio 集成的 *NuGet* 支持，这可以轻松安装各种包并使其保持最新。选择 `工具` ![Image](img/U002.jpg) `库包管理器` ![Image](img/U002.jpg) `管理解决方案的 NuGet 包` 以打开 NuGet 包对话框。单击左侧面板中的 `联机`，然后在对话框右上角的搜索框中输入 `Ninject`。你将看到一系列 Ninject 包，类似于图 6-2 中显示的包。（你可能会看到不同的搜索结果集，这反映了自我们编写本章以来发布的更新）。

![Image](img/9781430242369_Fig06-02.jpg)

*图 6-2\. 从 NuGet 包中选择 Ninject*

单击 Ninject 库的 `安装` 按钮，Visual Studio 将引导你完成下载库并将其安装到项目中的过程——你将在项目的 `引用` 部分看到 Ninject 项。

NuGet 是获取和维护 Visual Studio 项目中使用的包的绝佳方式，我们建议你使用它。然而，对于本书，我们需要采用不同的方法，因为使用 NuGet 会向项目添加大量依赖项和版本跟踪信息，以便它能够保持包的同步和更新。这些额外数据会使我们简单示例项目的大小翻倍。这会使从 `Apress.com` 提供的源代码下载对于许多读者来说太大而无法下载。

相反，我们从 Ninject 网站 ([`www.ninject.org`](http://www.ninject.org)) 下载了该库的最新版本，并通过从 Visual Studio `项目` 菜单中选择 `添加引用`，单击 `浏览` 按钮，然后导航到我们解压 Ninject zip 文件内容的文件位置，手动安装了它。我们选择了 `Ninject.dll` 文件并手动将其添加到项目中。这与使用 NuGet 的初始效果相同，但当然，我们无法获得简单更新和包依赖项管理的好处。

![Image](img/square.jpg)**注意** 需要明确的是，我们手动添加 Ninject 库的唯一原因是为了控制本书附带的源代码下载的大小。在我们自己的项目中，我们使用 NuGet，额外的几兆字节数据不会造成任何影响。我们也建议你使用 NuGet。



### Ninject 入门指南

要让基本的 Ninject 功能正常工作，需要经历三个阶段，你可以在清单 6-9 中看到所有这些阶段，该清单突出显示了我们对 `Home` 控制器所做的更改。

*清单 6-9\. 向 Index 操作方法添加基本的 Ninject 功能*

```
using EssentialTools.Models;
using System.Web.Mvc;
using System.Linq;
using Ninject;

namespace EssentialTools.Controllers {
    public class HomeController : Controller {
        private Product[] products = {
            new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
            new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
            new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
            new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
        };

        public ActionResult Index() {

            IKernel ninjectKernel = new StandardKernel();
            ninjectKernel.Bind<IValueCalculator>().To<LinqValueCalculator>();

            IValueCalculator calc = ninjectKernel.Get<IValueCalculator>();

            ShoppingCart cart = new ShoppingCart(calc) { Products = products };

            decimal totalValue = cart.CalculateProductTotal();

            return View(totalValue);            
        }
    }
}
```

第一阶段是准备使用 Ninject。我们需要创建一个 Ninject *内核*的实例，该对象将用于与 Ninject 通信并请求接口的实现。以下是清单中创建内核的语句：

```
...
IKernel ninjectKernel = new StandardKernel();
...
```

我们需要创建一个 `Ninject.IKernel` 接口的实现，通过创建 `StandardKernel` 类的新实例来完成。这使我们能够执行第二阶段，即建立应用程序中接口与我们要使用的实现类之间的关系。以下是清单中执行此操作的语句：

```
...
ninjectKernel.Bind<IValueCalculator>().To<LinqValueCalculator>();
...
```

Ninject 使用 C# 类型参数来创建关系：我们将要使用的接口设置为 `Bind` 方法的类型参数，并在其返回的结果上调用 `To` 方法。我们将要实例化的实现类设置为 `To` 方法的类型参数。这条语句告诉 Ninject，当请求 `IValueCalculator` 接口的实现时，它应通过创建 `LinqValueCalculator` 类的新实例来满足该请求。

最后一步是实际使用 Ninject，我们通过 `Get` 方法来完成，如下所示：

```
...
IValueCalculator calc = ninjectKernel.Get<IValueCalculator>();
...
```

`Get` 方法使用的类型参数告诉 Ninject 我们感兴趣的是哪个接口，该方法返回的结果是刚才我们用 `To` 方法指定的实现类型的一个实例。

#### 设置 MVC 依赖注入

我们在上一个清单中展示的三个步骤的结果是，关于哪个实现类应用于满足 `IValueCalculator` 接口请求的知识已在 Ninject 中设置好。但是，我们当然还没有改进我们的应用程序，因为该知识仍然定义在 `Home` 控制器中——这意味着 `Home` 控制器仍然与 `LinqValueCalculator` 类紧密耦合。

在接下来的部分中，我们将向你展示如何将 Ninject 嵌入到示例 MVC 应用程序的核心，这将使我们能够简化控制器，扩展 Ninject 的影响范围，使其在整个应用程序中工作，并为展示一些额外的 Ninject 功能做好铺垫。

#### 创建依赖解析器

我们要做的第一个更改是创建一个*自定义依赖解析器*。MVC 框架使用依赖解析器来创建它处理请求所需的类的实例。通过创建自定义解析器，我们确保在创建任何对象时都会使用 Ninject。

在示例项目中添加一个名为 `Infrastructure` 的新文件夹，并添加一个名为 `NinjectDependencyResolver.cs` 的新类文件。确保该文件的内容与清单 6-10 中所示的内容一致。

*清单 6-10\. `NinjectDependencyResolver.cs` 文件的内容*

```
using System;
using System.Collections.Generic;
using System.Web.Mvc;
using Ninject;
using Ninject.Parameters;
using Ninject.Syntax;
using System.Configuration;
using EssentialTools.Models;

namespace EssentialTools.Infrastructure {
    public class NinjectDependencyResolver : IDependencyResolver {
        private IKernel kernel;

        public NinjectDependencyResolver() {
            kernel = new StandardKernel();
            AddBindings();
        }

        public object GetService(Type serviceType) {
            return kernel.TryGet(serviceType);
        }

        public IEnumerable<object> GetServices(Type serviceType) {
            return kernel.GetAll(serviceType);
        }

        private void AddBindings() {
            kernel.Bind<IValueCalculator>().To<LinqValueCalculator>();
        }
    }
}
```

当 MVC 框架需要某个类的实例来处理传入请求时，它会调用 `GetService` 或 `GetServices` 方法。依赖解析器的工作就是创建该实例——我们通过调用 Ninject 的 `TryGet` 和 `GetAll` 方法来完成此任务。`TryGet` 方法的工作方式与我们之前使用的 `Get` 方法类似，但当没有合适的绑定时，它会返回 `null`，而不是抛出异常。`GetAll` 方法支持单个类型的多个绑定，当有多个不同的服务提供者可用时会用到它。

我们的依赖解析器类也是设置 Ninject 绑定的地方。在 `AddBindings` 方法中，我们使用 `Bind` 和 `To` 方法来建立 `IValueCalculator` 接口与 `LinqValueCalculator` 类之间的关系。

#### 注册依赖解析器

我们必须告诉 MVC 框架我们要使用自己的依赖解析器，这通过修改 `Global.asax.cs` 文件来完成。你可以在清单 6-11 中看到我们对文件中包含的 `MvcApplication` 类所做的添加。

*清单 6-11\. 注册依赖解析器*

```
using EssentialTools.Infrastructure;
using System.Web.Http;
using System.Web.Mvc;
using System.Web.Routing;

namespace EssentialTools {
    public class MvcApplication : System.Web.HttpApplication {
        protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();

            DependencyResolver.SetResolver(new NinjectDependencyResolver());

            WebApiConfig.Register(GlobalConfiguration.Configuration);
            FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
            RouteConfig.RegisterRoutes(RouteTable.Routes);

        }
    }
}
```

通过此添加，Ninject 将有机会创建 MVC 框架所需的任何对象实例，从而将依赖注入置于示例 MVC 应用程序的核心位置。



#### 重构 Home 控制器

最后一步是重构 `Home` 控制器，使其能够利用我们在前几节中设置的功能。你可以在清单 6-12 中看到我们所做的更改。

*清单 6-12\. 重构 Home 控制器*

```
using EssentialTools.Models;
using System.Web.Mvc;
using System.Linq;

namespace EssentialTools.Controllers {
    public class HomeController : Controller {
        private Product[] products = {
            new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
            new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
            new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
            new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
        };
        private IValueCalculator calc;

        public HomeController(IValueCalculator calcParam) {
            calc = calcParam;
        }

        public ActionResult Index() {
            ShoppingCart cart = new ShoppingCart(calc) { Products = products };

            decimal totalValue = cart.CalculateProductTotal();

            return View(totalValue);            
        }
    }
}
```

我们在此所做的主要更改是添加了一个类构造函数，该函数接受一个 `IValueCalculator` 接口的实现。我们没有指定要使用*哪个*实现，而是添加了一个名为 `calc` 的实例变量，我们可以在整个控制器类中使用它来引用在构造函数中接收到的 `IValueCalculator`。

我们做的另一个更改是移除了所有对 Ninject 代码或 `LinqValueCalculator` 类的引用——我们终于打破了 `HomeController` 和 `LinqValueCalculator` 类之间的紧耦合。如果你运行该示例，将会看到如图 6-3 所示的结果。当然，当我们在控制器中直接实例化 `LinqValueCalculator` 类时，也得到了相同的结果。

![Image](img/9781430242369_Fig06-03.jpg)

*图 6-3\. 运行示例应用程序的效果*

我们所创建的是一个*构造函数注入*的示例，这是依赖注入的一种形式。以下是当你运行示例应用程序并且 Internet Explorer 请求应用程序的根 URL 时发生的情况：

> 1.  MVC 框架接收到请求，并确定该请求是发给 `Home` 控制器的（我们将在第 15 章中解释 MVC 框架是如何确定这一点的）。
> 2.  MVC 框架要求我们的自定义依赖项解析器类创建一个新的 `HomeController` 类实例，并通过 `GetService` 方法的 `Type` 参数指定该类。
> 3.  我们的依赖项解析器通过将 `Type` 对象传递给 `TryGet` 方法，要求 Ninject 创建一个新的 `HomeController` 类。
> 4.  Ninject 检查了 `HomeController` 构造函数，发现它需要一个 `IValueCalculator` 实现，并且 Ninject 知道它有一个针对该接口的绑定。
> 5.  Ninject 创建一个 `LinqValueCalculator` 类的实例，并使用它来创建一个新的 `HomeController` 类实例。
> 6.  Ninject 将新创建的 `HomeController` 实例传递给自定义依赖项解析器，后者将其返回给 MVC 框架。MVC 框架使用该控制器实例来处理请求。

我们对此稍作赘述，因为当你第一次看到 DI 时，它可能会有点令人费解。我们在此采用的方法的一个好处是，任何控制器都可以在其构造函数中声明它需要一个 `IValueCalculator`，并且将通过我们的自定义依赖项解析器使用 Ninject 来创建我们在 `AddBindings` 方法中指定的实现的实例。

最棒的部分是，当我们想要用另一个实现替换 `LinqValueCalculator` 时，我们只需要修改依赖项解析器类，因为这是我们唯一需要指定用于满足 `IValueCalculator` 接口请求的实现的地方。

#### 创建依赖链

当你要求 Ninject 创建一个类型时，它会检查该类型与其他类型之间的耦合。如果存在额外的依赖项，Ninject 会自动解析它们并创建所有所需类的实例。为了演示此功能，我们在项目的 `Models` 文件夹中添加了一个名为 `Discount.cs` 的文件，并定义了一个新接口和一个实现该接口的类，如清单 6-13 所示。

*清单 6-13\. 定义新接口和实现*

```
namespace EssentialTools.Models {

    public interface IDiscountHelper {
        decimal ApplyDiscount(decimal totalParam);
    }

    public class DefaultDiscountHelper : IDiscountHelper {

        public decimal ApplyDiscount(decimal totalParam) {
            return (totalParam - (10m / 100m * totalParam));
        }
    }

}
```

`IDiscountHelper` 定义了 `ApplyDiscount` 方法，该方法将对一个 `decimal` 值应用折扣。`DefaultDiscounterHelper` 类实现了该接口，并应用固定的 10% 折扣。我们修改了 `LinqValueCalculator` 类，使其在执行计算时使用 `IDiscountHelper` 接口，如清单 6-14 所示。

*清单 6-14\. 在 LinqValueCalculator 类中添加依赖项*

```
using System.Collections.Generic;
using System.Linq;

namespace EssentialTools.Models {

    public class LinqValueCalculator: IValueCalculator {
        private IDiscountHelper discounter;

        public LinqValueCalculator(IDiscountHelper discountParam) {
            discounter = discountParam;
        }

        public decimal ValueProducts(IEnumerable<Product> products) {
            return discounter.ApplyDiscount(products.Sum(p => p.Price));
        }
    }
}
```

新添加的类构造函数接受一个 `IDiscountHelper` 接口的实现，然后在 `ValueProducts` 方法中使用该实现来对正在处理的 `Product` 对象的累计值应用折扣。

我们在 `NinjectDependencyResolver` 类中使用 Ninject 内核将 `IDiscountHelper` 接口绑定到实现类，就像我们对 `IValueCalculator` 所做的那样，如清单 6-15 所示。

*清单 6-15\. 将另一个接口绑定到其实现*

```
using System;
using System.Collections.Generic;
using System.Web.Mvc;
using Ninject;
using Ninject.Parameters;
using Ninject.Syntax;
using System.Configuration;
using EssentialTools.Models;

namespace EssentialTools.Infrastructure {
    public class NinjectDependencyResolver : IDependencyResolver {
        private IKernel kernel;

        public NinjectDependencyResolver() {
            kernel = new StandardKernel();
            AddBindings();
        }

        public object GetService(Type serviceType) {
            return kernel.TryGet(serviceType);
        }

        public IEnumerable<object> GetServices(Type serviceType) {
            return kernel.GetAll(serviceType);
        }

        private void AddBindings() {
            kernel.Bind<IValueCalculator>().To<LinqValueCalculator>();
            kernel.Bind<IDiscountHelper>().To<DefaultDiscountHelper>();
        }
    }
}
```



我们创建了一个依赖链，Ninject 使用我们在自定义依赖解析器中定义的绑定轻松地解析了该链。为了满足对`HomeController`类的请求，Ninject 意识到它需要为`IValueCalculator`类创建一个实现，它通过查看其绑定并发现我们对该接口的策略是使用`LinqValueCalculator`类来实现这一点。但是，为了创建`LinqValueCalculator`对象，Ninject 意识到它需要使用`IDiscountHelper`实现，因此它查看绑定并创建一个`DefaultDiscountHelper`对象。它创建`DefaultDiscountHelper`并将其传递给`LinqValueCalculator`对象的构造函数，然后将其传递给`HomeController`类的构造函数，后者随后用于服务来自用户的请求。Ninject 以这种方式检查它实例化的每个类是否存在依赖关系，无论依赖链有多长或多复杂。

#### 指定属性和构造函数参数值

我们可以通过提供在将接口绑定到其实现时我们希望应用于属性的值的详细信息，来配置 Ninject 创建的类。为了演示此功能，我们修改了`DefaultDiscountHelper`类，使其定义了一个`DiscountSize`属性，该属性用于计算折扣金额，如清单 6-16 所示。

*清单 6-16. 向实现类添加属性*

```
namespace EssentialTools.Models {

    public interface IDiscountHelper {
        decimal ApplyDiscount(decimal totalParam);
    }

    public class DefaultDiscountHelper : IDiscountHelper {

        public decimal DiscountSize { get; set; }

        public decimal ApplyDiscount(decimal totalParam) {
            return (totalParam - (DiscountSize / 100m * totalParam));
        }
    }
}
```

当我们使用 Ninject 将具体类绑定到类型时，我们可以使用`WithPropertyValue`方法为`DefaultDiscountHelper`类中的`DiscountSize`属性设置值。您可以在`NinjectDependencyResolver`类的`AddBindings`方法中看到我们所做的更改，如清单 6-17 所示。

*清单 6-17. 使用 Ninject 的 WithPropertyValue 方法*

```
...
private void AddBindings() {
    kernel.Bind<IValueCalculator>().To<LinqValueCalculator>();
    kernel.Bind<IDiscountHelper>()
        .To<DefaultDiscountHelper>().WithPropertyValue("DiscountSize", 50M);
}
...
```

请注意，我们必须将要设置的属性名称作为字符串值提供。我们不需要更改任何其他绑定，也不需要更改使用`Get`方法获取`ShoppingCart`类实例的方式。

属性值是在构造`DefaultDiscountHelper`类之后设置的，其效果是将商品总价值减半。此更改的结果如图 6-4 所示。

![Image](img/9781430242369_Fig06-04.jpg)

*图 6-4. 在解析依赖链时通过属性应用折扣的效果*

如果您需要设置多个属性值，您可以链式调用`WithPropertyValue`方法来覆盖所有属性。我们可以对构造函数参数执行相同的操作。清单 6-18 展示了重新设计的`DefaultDiscounterHelper`类，其中折扣大小作为构造函数参数传递。

*清单 6-18. 在实现类中使用构造函数属性*

```
namespace EssentialTools.Models {

    public interface IDiscountHelper {
        decimal ApplyDiscount(decimal totalParam);
    }

    public class DefaultDiscountHelper : IDiscountHelper {
        public decimal discountSize;

        public DefaultDiscountHelper(decimal discountParam) {
            discountSize = discountParam;
        }

        public decimal ApplyDiscount(decimal totalParam) {
            return (totalParam - (discountSize / 100m * totalParam));
        }
    }
}
```

要使用 Ninject 绑定此类，我们在`AddBindings`方法中使用`WithConstructorArgument`方法指定构造函数参数的值，如清单 6-19 所示。

*清单 6-19. 绑定到需要构造函数参数的类*

```
...
private void AddBindings() {
    kernel.Bind<IValueCalculator>().To<LinqValueCalculator>();
    kernel.Bind<IDiscountHelper>()
            .To<DefaultDiscountHelper>().WithConstructorArgument("discountParam", 50M);
}
...
```

此技术允许您将值注入构造函数。同样，我们可以将这些方法调用链式连接起来以提供多个值，并与依赖关系混合搭配。Ninject 将找出我们需要什么并相应地创建它。

![Image](img/square.jpg)**提示** 请注意，我们不仅将`WithPropertyValue`调用更改为`WithConstructorArgument`。我们还更改了目标成员的名称，使其符合 C# 参数名称的约定。

#### 使用条件绑定

Ninject 支持多种条件绑定方法，允许我们指定哪些类应用于响应特定请求。为了演示此功能，我们在示例项目的`Models`文件夹中添加了一个名为`FlexibleDiscountHelper.cs`的新文件，其内容如清单 6-20 所示。

*清单 6-20. FlexibleDiscountHelper.cs 文件的内容*

```
namespace EssentialTools.Models {
    public class FlexibleDiscountHelper : IDiscountHelper {

        public decimal ApplyDiscount(decimal totalParam) {
            decimal discount = totalParam > 100 ? 70 : 25;
            return (totalParam - (discount / 100m * totalParam));
        }
    }
}
```

`FlexibleDiscountHelper`类根据被折扣的总金额大小应用不同的折扣。然后，我们可以修改`NinjectDependencyResolver`的`AddBindings`方法，告诉 Ninject 何时使用`FlexibleDiscountHelper`以及何时使用`DefaultDiscountHelper`，如清单 6-21 所示。

*清单 6-21. 更新 AddBindings 方法以使用条件绑定*

```
...
private void AddBindings() {
    kernel.Bind<IValueCalculator>().To<LinqValueCalculator>();
    kernel.Bind<IDiscountHelper>()
            .To<DefaultDiscountHelper>().WithConstructorArgument("discountParam", 50M);

    kernel.Bind<IDiscountHelper>().To<FlexibleDiscountHelper>()
        .WhenInjectedInto<LinqValueCalculator>();

}
...
```

新的绑定指定，当 Ninject 要将`IDiscountHelper`接口的实现注入到`LinqValueCalculator`对象中时，应使用`FlexibleDiscountHelper`类。

我们保留了`IDiscountHelper`的原始绑定。Ninject 会尝试找到最佳匹配，并且为同一个类或接口保留一个默认绑定是有帮助的，这样如果条件绑定的条件无法满足，Ninject 就有一个回退方案。Ninject 支持多种不同的条件绑定方法，我们在表 6-1 中列出了最有用的方法。

![Image](img/tab_6_1.jpg)



### 使用 Visual Studio 进行单元测试

.NET 单元测试包有很多，其中许多是开源且免费提供的。在本书中，我们将使用 Visual Studio 自带的单元测试支持，但还有其他可用的 .NET 单元测试包。最流行的可能是 `NUnit`，但所有测试包的功能都大同小异。我们选择 Visual Studio 支持的原因是我们喜欢它与 IDE 其他部分的集成，不过随着 Visual Studio 2012 的发布，微软已经使得将第三方测试库集成到 IDE 中成为可能，从而创造出与内置测试工具类似的体验。

为了演示 Visual Studio 的单元测试支持，我们将在示例项目中添加一个 `IDiscountHelper` 接口的新实现。在 `Models` 文件夹中创建一个名为 `MinimumDiscountHelper.cs` 的新文件。确保其内容与清单 6-22 所示一致。

*清单 6-22. `MinumumDiscountHelper.cs` 文件的内容*

```
using System;

namespace EssentialTools.Models {
    public class MinimumDiscountHelper : IDiscountHelper {

        public decimal ApplyDiscount(decimal totalParam) {
            throw new NotImplementedException();
        }
    }
}
```

本示例的目标是让 `MinimumDiscountHelper` 演示以下行为：

- 如果总额大于 100 美元，折扣为 10%。
- 如果总额在 10 美元到 100 美元之间（含），折扣为 5 美元。
- 总额低于 10 美元则不应用折扣。
- 对于负数总额，将抛出 `ArgumentOutOfRangeException`。

我们的 `MinimumDiscountHelper` 类尚未实现这些行为中的任何一个——我们将遵循测试驱动开发（TDD）方法，先编写单元测试，然后再实现代码。

#### 创建单元测试项目

我们需要采取的第一步是创建单元测试项目，方法是右键单击解决方案资源管理器中的顶级项（对于我们的示例应用程序，该项标记为 `Solution 'EssentialTools'`），然后从弹出菜单中选择 `添加` ![Image](img/U002.jpg) `新建项目`。

![Image](img/square.jpg)**提示** 创建新的 MVC 项目时，您可以选择创建一个测试项目：在您为 MVC 项目选择初始内容的对话框中，有一个 `创建单元测试项目` 选项。

这将打开 `添加新项目` 对话框。从左侧面板的 `Visual C#` 模板部分选择 `测试`，并确保在中间面板中选中 `单元测试项目`，如图 6-5 所示。

![Image](img/9781430242369_Fig06-05.jpg)

*图 6-5. 创建单元测试项目*

将项目名称设置为 `EssentialTools.Tests`，然后单击 `确定` 按钮创建新项目，该项目将与 MVC 应用程序项目一起添加到当前的 Visual Studio 解决方案中。

我们需要向测试项目添加一个引用，以便用它来对 MVC 项目中的类执行测试。在解决方案资源管理器中，右键单击 `EssentialTools.Tests` 项目的 `引用` 项，然后从弹出菜单中选择 `添加引用`。单击左侧面板中的 `解决方案`，然后选中 `EssentialTools` 项旁边的复选框，如图 6-6 所示。

![Image](img/9781430242369_Fig06-06.jpg)

*图 6-6. 添加对 MVC 项目的引用*

#### 创建单元测试

我们将把单元测试添加到 `EssentialTools.Tests` 项目中的 `UnitTest1.cs` 文件里。付费版的 Visual Studio 有一些很好的功能，可以自动为类生成测试方法，这些功能在 Express 版中不可用，但我们仍然可以创建有用且有意义的测试（而且我们对自动生成测试的体验是成败参半）。首先，我们做了清单 6-23 中所示的更改。

*清单 6-23. 将测试方法添加到 `UnitTest1.cs` 文件*

```
using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using EssentialTools.Models;

namespace EssentialTools.Tests {

    [TestClass]
    public class UnitTest1 {

        private IDiscountHelper getTestObject() {
            return new MinimumDiscountHelper();
        }

        [TestMethod]
        public void Discount_Above_100() {
            // 安排
            IDiscountHelper target = getTestObject();
            decimal total = 200;

            // 行动
            var discountedTotal = target.ApplyDiscount(total);

            // 断言
            Assert.AreEqual(total * 0.9M, discountedTotal);
        }
    }
}
```

我们刚刚添加了一个单元测试。包含测试的类使用 `TestClass` 属性进行注释，各个测试方法是使用 `TestMethod` 属性注释的方法。并非单元测试类中的所有方法都必须是单元测试。为了演示这一点，我们定义了 `getTestObject` 方法，该方法将用于安排我们的测试——因为此方法没有 `TestMethod` 属性，Visual Studio 不会将其视为单元测试。

![Image](img/square.jpg)**提示** 请注意，我们必须添加一条 `using` 语句，将 `EssentialTools.Models` 命名空间导入到测试类中。测试类只是普通的 C# 类，对您的 MVC 项目没有特殊了解——正是 `TestClass` 和 `TestMethod` 属性为项目增添了测试魔力。

您可以看到我们在单元测试方法中遵循了安排/行动/断言（A/A/A）模式。关于如何命名单元测试有无数的约定，但我们的指导原则很简单：使用能够清楚表明测试检查内容的名称。我们的单元测试方法名为 `Discount_Above_100`，这对我们来说清晰且有意义。但真正重要的是您（和您的团队）理解您最终采用的任何命名模式，所以如果您不喜欢我们的命名方式，可以采用不同的命名方案。

在我们的测试方法中，我们通过调用 `getTestObject` 方法进行设置，该方法创建了我们将要测试的对象实例——在本例中是 `MinimumDiscountHelper` 类。我们还定义了将要测试的 `total` 值。这是单元测试的*安排*部分。

对于测试的*行动*部分，我们调用 `MinimumDiscountHelper.ApplyDiscount` 方法，并将结果赋值给 `discountedTotal` 变量。最后，对于测试的*断言*部分，我们使用 `Assert.AreEqual` 方法来检查从 `ApplyDiscount` 方法返回的值是否为我们开始时总额的 90%。

`Assert` 类有一系列静态方法，您可以在测试中使用。该类可以在 `Microsoft.VisualStudio.TestTools.UnitTesting` 命名空间中找到，该命名空间还包含一些其他类，这些类对于设置和执行测试很有用。您可以在 [`http://msdn.microsoft.com/en-us/library/ms182530.aspx`](http://msdn.microsoft.com/en-us/library/ms182530.aspx) 了解有关该命名空间中类的更多信息。

`Assert` 类是我们最常使用的类，我们在表 6-2 中总结了最重要的方法（尽管还有更多方法值得探索）。

![Image](img/tab_6_2.jpg)



`Assert`类中的每个静态方法都允许你检查单元测试的某个方面。如果断言失败，则会抛出异常，这意味着整个单元测试失败。每个单元测试都是单独处理的，因此其他测试将继续执行。

这些方法中的每一个都重载了一个接受`string`参数的版本。如果断言失败，该字符串将作为异常的`message`元素包含在内。`AreEqual`和`AreNotEqual`方法有许多重载，用于比较特定类型。例如，有一个版本允许在不考虑大小写的情况下比较字符串。

![Image](img/square.jpg)**提示** `Microsoft.VisualStudio.TestTools.UnitTesting`命名空间中一个值得注意的成员是`ExpectedException`属性。这是一个断言，仅当单元测试抛出由`ExceptionType`参数指定的类型的异常时，该断言才会成功。这是一种确保抛出异常而不需要在单元测试中处理`try...catch`块的简洁方法。

现在我们已经展示了如何组合一个单元测试，我们向测试项目添加了测试，以验证我们为`MinimumDiscountHelper`描述的其他行为。你可以在清单 6-24 中看到添加的内容，但这些单元测试非常简短且简单（这通常是单元测试的特点），我们不会详细解释它们。

*清单 6-24. 定义剩余的测试*

```
using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using EssentialTools.Models;

namespace EssentialTools.Tests {

    [TestClass]
    public class UnitTest1 {

        private IDiscountHelper getTestObject() {
            return new MinimumDiscountHelper();
        }

        [TestMethod]
        public void Discount_Above_100() {
            // arrange
            IDiscountHelper target = getTestObject();
            decimal total = 200;

            // act
            var discountedTotal = target.ApplyDiscount(total);

            // assert
            Assert.AreEqual(total * 0.9M, discountedTotal);
        }

        [TestMethod]
        public void Discount_Between_10_And_100() {
            //arrange
            IDiscountHelper target = getTestObject();

            // act
            decimal TenDollarDiscount = target.ApplyDiscount(10);
            decimal HundredDollarDiscount = target.ApplyDiscount(100);
            decimal FiftyDollarDiscount = target.ApplyDiscount(50);

            // assert
            Assert.AreEqual(5, TenDollarDiscount, "$10 discount is wrong");
            Assert.AreEqual(95, HundredDollarDiscount, "$100 discount is wrong");
            Assert.AreEqual(45, FiftyDollarDiscount, "$50 discount is wrong");
        }

        [TestMethod]
        public void Discount_Less_Than_10() {
            //arrange
            IDiscountHelper target = getTestObject();

            // act
            decimal discount5 = target.ApplyDiscount(5);
            decimal discount0 = target.ApplyDiscount(0);

            // assert
            Assert.AreEqual(5, discount5);
            Assert.AreEqual(0, discount0);

        }

        [TestMethod]
        [ExpectedException(typeof(ArgumentOutOfRangeException))]
        public void Discount_Negative_Total() {
            //arrange
            IDiscountHelper target = getTestObject();

            // act
            target.ApplyDiscount(-1);
        }
    }
}
```

##### 运行单元测试（并失败）

Visual Studio 2012 引入了一个更有用的`Test Explorer`窗口，用于管理和运行测试。从 Visual Studio 的`Test`菜单中选择`Windows` ![Image](img/U002.jpg) `Test Explorer`以查看新窗口，然后单击左上角附近的`Run All`按钮。你将看到类似于图 6-7 所示的结果。

![Image](img/9781430242369_Fig06-07.jpg)

*图 6-7. 在项目中运行测试*

你可以在`Test Explorer`窗口的左侧面板中看到我们定义的测试列表。当然，所有测试都失败了，因为我们尚未实现正在测试的方法。你可以单击窗口中的任何测试，失败原因的详细信息将显示在窗口的右侧面板中。`Test Explorer`窗口提供了多种不同的方式来选择和筛选单元测试，以及选择要运行哪些测试。然而，对于我们的简单示例项目，我们只需单击`Run All`按钮来运行所有测试。

##### 实现功能

我们已经到了可以实现该功能的阶段，并且确信在完成后能够检查代码是否按预期工作。经过所有准备，`MinimumDiscountHelper`类的实现非常简单，如清单 6-25 所示。

*清单 6-25. `MinimumDiscountHelper`类的实现*

```
using System;

namespace EssentialTools.Models {
    public class MinimumDiscountHelper : IDiscountHelper {

        public decimal ApplyDiscount(decimal totalParam) {
            if (totalParam < 0) {
                throw new ArgumentOutOfRangeException();
            } else if (totalParam > 100) {
                return totalParam * 0.9M;
            } else if (totalParam > 10 && totalParam <= 100) {
                return totalParam -5;
            } else {
                return totalParam;
            }
        }
    }
}
```



##### 测试与修复代码

我们故意在代码中留下了一个错误，以演示如何使用 Visual Studio 进行迭代式单元测试。如果你点击 `测试资源管理器` 窗口中的 `全部运行` 按钮，就能看到该错误的效果。测试结果如图 6-8 所示。

![Image](img/9781430242369_Fig06-08.jpg)

*图 6-8\. 实现带缺陷功能的效果*

Visual Studio 始终尝试将最有用的信息置顶到 `测试资源管理器` 窗口。在这种情况下，这意味着失败的测试会显示在通过的测试之前。

你可以看到我们通过了三个单元测试，但有一个问题被 `Discount_Between_10_And_100` 测试方法检测到了。当我们点击失败的测试时，可以看到测试期望得到的结果是 `5`，但实际得到的值是 `10`。

此时，我们返回代码，发现并未正确实现预期的行为——具体来说，对于总额为 `10` 或 `100` 的折扣处理不当。问题出在 `MinumumDiscountHelper` 类的这条语句中：

```
} else if (totalParam > 10 && totalParam < 100) {
```

我们遵循的简单规范定义了介于 $10 和 $100 *之间（含两端）* 的值的行为，但我们的实现排除了这些边界值，仅检查大于 $10 的值，从而遗漏了恰好为 $10 的总额。解决方案很简单，如清单 6-26 所示——只需添加一个字符即可改变 `if` 语句的效果。

*清单 6-26\. 修复功能代码*

```
using System;

namespace EssentialTools.Models {
    public class MinimumDiscountHelper : IDiscountHelper {

        public decimal ApplyDiscount(decimal totalParam) {
            if (totalParam < 0) {
                throw new ArgumentOutOfRangeException();
            } else if (totalParam > 100) {
                return totalParam * 0.9M;
            } else if (totalParam >= 10 && totalParam <= 100) {
                return totalParam -5;
            } else {
                return totalParam;
            }
        }
    }
}
```

当我们点击 `测试资源管理器` 窗口中的 `全部运行` 按钮时，结果显示问题已修复，代码通过了所有测试（参见图 6-9）。

![Image](img/9781430242369_Fig06-09.jpg)

*图 6-9\. 通过所有单元测试*

我们为你快速介绍了单元测试，后续章节还会继续演示。Visual Studio 的单元测试支持相当不错，我们建议你查阅 MSDN 上的单元测试文档，地址是 [`http://msdn.microsoft.com/en-us/library/dd264975.aspx`](http://msdn.microsoft.com/en-us/library/dd264975.aspx)。

### 使用 Moq

上一节中我们能够保持测试如此简单的原因之一，是因为我们测试的是一个不依赖其他类即可运行的单一类。当然，真实项目中确实存在这样的对象，但你也会遇到无法独立运行的对象需要测试。在这种情况下，你需要能够专注于你感兴趣的类或方法，从而避免隐式地测试其所依赖的类。

一种有用的方法是使用*模拟对象*，它模拟项目中真实对象的功能，但以一种非常特定且可控的方式进行。模拟对象让你能够缩小测试范围，从而只检查你感兴趣的功能。

Visual Studio 2012 的付费版本通过一个名为 *fakes* 的功能支持创建模拟对象，但我们更倾向于使用一个名为 Moq 的库，它简单易用，并且可以用于所有 Visual Studio 版本，包括免费版。

#### 理解问题

在开始使用 Moq 之前，我们想先演示一下我们要解决的问题。在本节中，我们将对 `LinqValueCalculator` 类进行单元测试，该类定义在示例项目的 `Models` 文件夹中。作为提醒，清单 6-27 展示了 `LinqValueCalculator` 类的定义。

*清单 6-27\. LinqValueCalculator 类*

```
using System.Collections.Generic;
using System.Linq;

namespace EssentialTools.Models {

    public class LinqValueCalculator : IValueCalculator {
        private IDiscountHelper discounter;

        public LinqValueCalculator(IDiscountHelper discounterParam) {
            discounter = discounterParam;
        }

        public decimal ValueProducts(IEnumerable<Product> products) {
            return  discounter.ApplyDiscount(products.Sum(p => p.Price));
        }
    }
}
```

为了测试这个类，我们在测试项目中添加了一个新的单元测试类。操作方法是在解决方案资源管理器中右键点击测试项目，从弹出菜单中选择 `添加` ![Image](img/U002.jpg) `单元测试`。如果你的 `添加` 菜单中没有 `单元测试` 项，请选择 `新建项`，然后使用 `基本单元测试` 模板。你可以在清单 6-28 中看到我们对新文件所做的更改，Visual Studio 默认将其命名为 `UnitTest2.cs`。

*清单 6-28\. 为 ShoppingCart 类添加单元测试*

```
using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using EssentialTools.Models;
using System.Linq;

namespace EssentialTools.Tests {
    [TestClass]
    public class UnitTest2 {

        private Product[] products = {
            new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
            new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
            new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
            new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
        };

        [TestMethod]
        public void Sum_Products_Correctly() {

            // 安排
            var discounter = new MinimumDiscountHelper();
            var target = new LinqValueCalculator(discounter);
            var goalTotal = products.Sum(e => e.Price);

            // 执行
            var result = target.ValueProducts(products);

            // 断言
            Assert.AreEqual(goalTotal, result);
        }
    }
}
```

我们面临的问题是，`LinqValueCalculator` 类依赖于 `IDiscountHelper` 接口的实现才能运行。在示例中，我们使用了 `MinimumDiscountHelper` 类，这带来了两个不同的问题。

首先，我们的单元测试变得复杂且脆弱。为了创建一个能正常工作的单元测试，我们需要考虑 `IDiscountHelper` 实现中的折扣逻辑，才能计算出 `ValueProducts` 方法的预期值。脆弱性在于，如果该实现中的折扣逻辑发生变化，我们的测试就会失败。

其次，也是更麻烦的一点，我们扩展了单元测试的范围，使其隐式地包含了 `MinimumDiscountHelper` 类。当我们的单元测试失败时，我们将无法知道问题出在 `LinqValueCalculator` 类还是 `MinimumDiscountHelper` 类。

单元测试在简单且专注时效果最佳，而我们当前的设置无法满足这两个特性。在接下来的章节中，我们将向你展示如何在 MVC 项目中添加和应用 Moq，从而避免这些问题。



#### 将 Moq 添加到 Visual Studio 项目

与本章前面添加 `Ninject` 类似，向 MVC 项目添加 `Moq` 最简单的方法是使用 Visual Studio 集成的 *NuGet* 支持，这可以轻松安装各种包并使其保持最新。选择 `Tools` ![Image](img/U002.jpg) `Library Package Manager` ![Image](img/U002.jpg) `Manage NuGet Packages for Solution` 打开 NuGet 包对话框。

单击左侧面板中的 `Online`，然后在对话框右上角的搜索框中输入 `Moq`。您将看到一系列 Moq 包，类似于图 6-10 中显示的包。

![Image](img/9781430242369_Fig06-10.jpg)

*图 6-10\. 从 NuGet 包中选择 Ninject*

单击 Moq 库的 `Install` 按钮，Visual Studio 将引导您完成下载库并将其安装到项目中的过程——您将看到项目 `References` 部分中出现一个 Moq 项。

![Image](img/square.jpg) **警告**    我们将在单元测试项目中使用 Moq，而不是 MVC 项目——请确保将库添加到正确的项目中。

再次强调，我们建议您使用 NuGet 获取 Moq，但为了保持本书随附源代码下载的大小可控，我们直接从项目网站 ([`http://code.google.com/p/moq`](http://code.google.com/p/moq)) 下载了该库并手动安装。我们通过从 Visual Studio `Project` 菜单中选择 `Add Reference`，单击 `Browse` 按钮，导航到我们解压 Moq zip 文件内容的文件位置，并选择 `Moq.dll` 文件来手动安装它。

![Image](img/square.jpg)**注意**    我们想重复在手动安装 Ninject 时给出的信息：我们手动添加 Moq 库的唯一原因是为了保持本书随附源代码下载的大小可控。我们在自己的项目中使用 NuGet，额外几兆字节的数据不会造成任何影响，我们建议您也使用 NuGet。

#### 向单元测试添加模拟对象

向单元测试添加模拟对象意味着告诉 Moq 您要处理哪种类型的对象，配置其行为，然后将该对象应用于被测试的目标。您可以在清单 6-29 中看到我们如何向 `LinqValueCalculator` 的单元测试添加模拟对象。

*清单 6-29\. 在单元测试中使用模拟对象*

```
using EssentialTools.Models;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Moq;
using System.Linq;

namespace EssentialTools.Tests {
    [TestClass]
    public class UnitTest2 {

        private Product[] products = {
            new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
            new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
            new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
            new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
        };

        [TestMethod]
        public void Sum_Products_Correctly() {
            // arrange
            Mock<IDiscountHelper> mock = new Mock<IDiscountHelper>();
            mock.Setup(m => m.ApplyDiscount(It.IsAny<decimal>()))
                .Returns<decimal>(total => total);
            var target = new LinqValueCalculator(mock.Object);

            // act
            var result = target.ValueProducts(products);

            // assert
            Assert.AreEqual(products.Sum(e => e.Price), result);
        }
    }
}
```

第一次看到使用 Moq 的语法时可能有点奇怪，因此我们将逐步介绍该过程的每个阶段。

![Image](img/square.jpg)**提示**    请记住，有许多不同的模拟库可用，因此如果您不喜欢 Moq 的工作方式，很有可能找到适合您的替代方案——尽管 Moq 实际上是一个易于使用的库。您可以预料到其他一些流行库的手册可能有数百页之长。

##### 创建模拟对象

第一步是告诉 Moq 您要处理哪种类型的模拟对象。Moq 严重依赖泛型类型参数，您可以在我们告诉 Moq 要创建模拟 `IDiscountHelper` 实现的方式中看到这一点：

```
...
Mock<IDiscountHelper> mock = new Mock<IDiscountHelper>();
...
```

我们创建了一个强类型的 `Mock<IDiscountHelper>` 对象，它告诉 `Moq` 库将要处理的类型——当然，对于我们的单元测试，这是 `IDiscountHelper` 接口，但它可以是您想要隔离以改善单元测试重点的任何类型。

##### 选择方法

除了创建强类型的 `Mock` 对象外，我们还需要指定其行为方式——这是模拟过程的核心，它允许您确保在模拟对象中建立基线行为，您可以使用该行为在单元测试中测试目标对象的功能。这是单元测试中设置我们所需行为的语句：

```
...
mock.Setup(m => m.ApplyDiscount(It.IsAny<decimal>())).Returns<decimal>(total => total);
...
```

我们使用 `Setup` 方法向模拟对象添加一个方法。Moq 使用 LINQ 和 lambda 表达式工作。当我们调用 `Setup` 方法时，Moq 会传递给我们要求它实现的接口。这巧妙地封装在一些我们不会深入探讨的 LINQ 魔法中，但它允许我们通过 lambda 表达式选择要配置的方法。对于我们的单元测试，我们想要定义 `ApplyDiscount` 方法的行为，这是 `IDiscountHelper` 接口中唯一的方法，也是我们测试 `LinqValueCalculator` 类所需的方法。

我们还必须告诉 Moq 我们关心哪些参数值，我们使用 `It` 类来实现这一点，如下所示：

```
...
mock.Setup(m => m.ApplyDiscount(It.IsAny<decimal>())).Returns<decimal>(total => total);
...
```

`It` 类定义了许多与泛型类型参数一起使用的方法。在这种情况下，我们使用 `decimal` 作为泛型类型调用了 `IsAny` 方法。这告诉 Moq，只要使用任何十进制值调用 `ApplyDiscount` 方法，就应该应用我们正在定义的行为。表 6-3 显示了 `It` 类提供的方法，所有这些方法都是静态的。

![Image](img/tab_6_3.jpg)

我们将在本章后面向您展示一个更复杂的示例，该示例使用其他一些 `It` 方法，但目前我们将坚持使用 `IsAny<decimal>` 方法，该方法允许我们响应任何十进制值。

##### 定义结果

`Returns` 方法允许我们指定调用模拟方法时将返回的结果。我们使用类型参数指定结果的类型，并使用 lambda 表达式指定结果本身。您可以看到我们是如何为示例执行此操作的：

```
...
mock.Setup(m => m.ApplyDiscount(It.IsAny<decimal>())).Returns<decimal>(total => total);
...
```

通过使用 `decimal` 类型参数（即 `Returns<decimal>`）调用 `Returns` 方法，我们告诉 Moq 我们将返回一个 `decimal` 值。对于 lambda 表达式，Moq 会传递给我们一个在 `ApplyDiscount` 方法中接收的类型的值——我们在示例中创建了一个*直通*方法，在该方法中，我们返回传递给模拟 `ApplyDiscount` 方法的值，而不对其执行任何操作。这是最简单的模拟方法，但我们稍后将向您展示更复杂的示例。



### 使用 Mock 对象

最后一步是在单元测试中使用 mock 对象，我们通过读取 `Mock<IDiscountHelper>` 对象的 `Object` 属性值来实现：

```
var target = new LinqValueCalculator(mock.Object);
```

总结一下，在我们的示例中，`Object` 属性返回了一个 `IDiscountHelper` 接口的实现，其中 `ApplyDiscount` 方法会返回它所接收的 `decimal` 参数的值。

这使得执行单元测试变得非常容易，因为我们可以自己计算测试 `Product` 对象的价格总和，然后检查从 `LinqValueCalculator` 对象返回的值是否相同：

```
Assert.AreEqual(products.Sum(e => e.Price), result);
```

以这种方式使用 Moq 的好处在于，我们的单元测试只检查 `LinqValueCalculator` 对象的行为，而不依赖于 `Models` 文件夹中 `IDiscountHelper` 接口的任何真实实现。这意味着当测试失败时，我们知道问题要么出在 `LinqValueCalculator` 的实现中，要么出在我们设置 mock 对象的方式上——从这两个来源中任何一个解决问题，都比处理一连串真实对象及其之间的交互更简单、更容易。

### 创建更复杂的 Mock 对象

我们在上一节中展示了一个非常简单的 mock 对象，但 Moq 的妙处之一在于能够快速构建复杂的行为来测试不同的场景。在代码清单 6-30 中，我们在 `UnitTest2.cs` 文件中添加了一个新的单元测试，它模拟了 `IDiscountHelper` 接口的一个更复杂的实现——实际上，我们使用了 Moq 来模拟 `MinimumDiscountHelper` 类的行为。

*代码清单 6-30. 模拟 MinimumDiscountHelper 类的行为*

```
using EssentialTools.Models;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Moq;
using System.Linq;

namespace EssentialTools.Tests {
    [TestClass]
    public class UnitTest2 {

        private Product[] products = {
            new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
            new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
            new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
            new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
        };

        [TestMethod]
        public void Sum_Products_Correctly() {
            // 准备
            Mock<IDiscountHelper> mock = new Mock<IDiscountHelper>();
            mock.Setup(m => m.ApplyDiscount(It.IsAny<decimal>()))
                .Returns<decimal>(total => total);
            var target = new LinqValueCalculator(mock.Object);

            // 执行
            var result = target.ValueProducts(products);

            // 断言
            Assert.AreEqual(products.Sum(e => e.Price), result);
        }

        private Product[] createProduct(decimal value) {
            return new[] { new Product { Price = value } };
        }

        [TestMethod]
        [ExpectedException(typeof(System.ArgumentOutOfRangeException))]
        public void Pass_Through_Variable_Discounts() {
            // 准备
            Mock<IDiscountHelper> mock = new Mock<IDiscountHelper>();
            mock.Setup(m => m.ApplyDiscount(It.IsAny<decimal>()))
                .Returns<decimal>(total => total);
            mock.Setup(m => m.ApplyDiscount(It.Is<decimal>(v => v == 0)))
                .Throws<System.ArgumentOutOfRangeException>();
            mock.Setup(m => m.ApplyDiscount(It.Is<decimal>(v => v > 100)))
                .Returns<decimal>(total => (total * 0.9M));
            mock.Setup(m => m.ApplyDiscount(It.IsInRange<decimal>(10, 100,
                Range.Inclusive))).Returns<decimal>(total => total - 5);
            var target = new LinqValueCalculator(mock.Object);

            // 执行
            decimal FiveDollarDiscount = target.ValueProducts(createProduct(5));
            decimal TenDollarDiscount = target.ValueProducts(createProduct(10));
            decimal FiftyDollarDiscount = target.ValueProducts(createProduct(50));
            decimal HundredDollarDiscount = target.ValueProducts(createProduct(100));
            decimal FiveHundredDollarDiscount = target.ValueProducts(createProduct(500));

            // 断言
            Assert.AreEqual(5, FiveDollarDiscount, "$5 Fail");
            Assert.AreEqual(5, TenDollarDiscount, "$10 Fail");
            Assert.AreEqual(45, FiftyDollarDiscount, "$50 Fail");
            Assert.AreEqual(95, HundredDollarDiscount, "$100 Fail");
            Assert.AreEqual(450, FiveHundredDollarDiscount, "$500 Fail");
            target.ValueProducts(createProduct(0));
        }
    }
}
```

从单元测试的角度来看，复制另一个模型类的预期行为（例如像这样）可能是一件奇怪的事情，但它完美地展示了我们可以使用 Moq 的一些不同方式。

你可以看到，我们根据接收到的参数值为 `ApplyDiscount` 方法定义了四种不同的行为。最简单的是通用匹配，它为任何 `decimal` 值返回一个值，如下所示：

```
mock.Setup(m => m.ApplyDiscount(It.IsAny<decimal>())).Returns<decimal>(total => total);
```

这与前面示例中使用的行为相同，我们在这里包含它是因为调用 `Setup` 方法的顺序会影响 mock 对象的行为。Moq 会以相反的顺序评估它所获得的行为，因此最近对 `Setup` 方法的调用会优先被考虑。这意味着你必须注意，要按照从最通用到最具体的顺序来创建你的 mock 行为。`It.IsAny<decimal>` 条件是我们在此示例中定义的最通用的条件，因此我们首先应用它——如果我们颠倒 `Setup` 调用的顺序，这个行为将捕获我们对 `ApplyDiscount` 方法的所有调用，并生成错误的 mock 结果。

#### 针对特定值进行模拟（并抛出异常）

对于我们对 `Setup` 方法的第二次调用，我们使用了 `It.Is` 方法：

```
mock.Setup(m => m.ApplyDiscount(It.Is<decimal>(v => v == 0)))
    .Throws<System.ArgumentOutOfRangeException>();
```

我们传递给 `Is` 方法的谓词，如果传递给 `ApplyDiscount` 方法的值为 `0`，则返回 `true`。我们没有返回结果，而是使用了 `Throws` 方法，这会导致 Moq 抛出一个我们通过类型参数指定的异常的新实例。

我们还使用 `Is` 方法来捕获大于 100 的值，如下所示：

```
mock.Setup(m => m.ApplyDiscount(It.Is<decimal>(v => v > 100)))
    .Returns<decimal>(total => (total * 0.9M));
```

`It.Is` 方法是为不同参数值设置特定行为的最灵活的方式，因为你可以使用任何返回 `true` 或 `false` 的谓词。这是我们在创建复杂 mock 对象时最常使用的方法。



#### 模拟一系列值

`It` 对象的最后一种用法是配合 `IsInRange` 方法，该方法允许我们捕获一个参数值范围：

```
mock.Setup(m => m.ApplyDiscount(It.IsInRange<decimal>(10, 100, Range.Inclusive)))
    .Returns<decimal>(total => total - 5);
```

我们将其收录在此是为了内容的完整性，但在我们自己的项目中，我们倾向于使用 `Is` 方法配合一个实现相同功能的谓词，如下所示：

```
mock.Setup(m => m.ApplyDiscount(It.Is<decimal>(v => v >= 10 && v <= 100)))
    .Returns<decimal>(total => total - 5);
```

效果是一样的，但我们发现谓词方法更加灵活。Moq 拥有一系列极其有用的功能，你可以通过阅读 [`http://code.google.com/p/moq/wiki/QuickStart`](http://code.google.com/p/moq/wiki/QuickStart) 提供的快速入门指南来了解其中许多功能的应用方式。

### 本章小结

在本章中，我们探讨了我们认为进行高效 MVC 开发所必需的三个工具——Ninject、Visual Studio 内置的单元测试支持以及 Moq。对于这三个工具，都有许多开源和商业的替代方案。如果你不喜欢我们喜欢和使用的这些工具，你也不乏其他选择。

你可能会发现自己并不喜欢 TDD 或单元测试，或者你乐于手动进行依赖注入和模拟。这当然完全是你自己的选择。然而，我们认为在开发周期中同时使用这三个工具会带来一些实质性的好处。如果你因为从未尝试过而对是否采用它们犹豫不决，我们鼓励你暂且放下疑虑，尝试一下——至少在这本书的阅读期间。

## 第 7 章

![图片](img/3squ.jpg)

## SportsStore——一个真实的应用程序

在前面的章节中，我们构建了一个快速而简单的 MVC 应用程序。我们研究了 MVC 模式。我们回顾了关键的 C# 特性，并描述了优秀的 MVC 开发者所需的各种工具。现在是时候将所有内容整合起来，构建一个简单但真实的电子商务应用程序了。

我们的应用程序 SportsStore 将遵循各地在线商店的经典方法。我们将创建一个在线产品目录，客户可以按类别和页面进行浏览；一个购物车，用户可以在其中添加和删除产品；以及一个结账流程，客户可以在其中输入他们的送货详细信息。我们还将创建一个管理区域，其中包含用于管理目录的创建、读取、更新和删除（CRUD）功能——并且我们会对其进行保护，以便只有登录的管理员才能进行更改。

我们将要构建的应用程序不仅仅是一个浅显的演示。相反，我们将创建一个遵循最佳实践的、坚实且真实的应用程序。在构建所需的基础设施层时，你可能会觉得进度有点慢。当然，使用 Web Forms，通过直接拖放绑定到数据库的控件，你*可以*更快地构建出初始功能。但是，在 MVC 应用程序上的初始投资会带来回报，它为我们提供了可维护、可扩展、结构良好的代码，并且对单元测试有极好的支持。一旦我们建立了基本的基础设施，我们就能够加快速度。

**单元测试**

我们之前已经多次强调过 MVC 中单元测试的便捷性，以及我们相信单元测试是开发过程中的一个重要部分。你将在本书的这一部分中看到这一信念的体现，因为我们包含了与关键 MVC 特性相关的单元测试和技术的详细内容。

但我们知道这并非普遍认同的观点。如果你不想进行单元测试，我们完全理解。因此，为此，当我们有纯粹关于单元测试或 TDD 的内容要说明时，我们会将其放在像这样的侧边栏中。如果你对单元测试不感兴趣，可以直接跳过这些部分，SportsStore 应用程序仍然可以正常运行。你不需要进行任何类型的单元测试就能获得 ASP.NET MVC 的技术优势——当然，如果你想获得开发和测试方面的优势，单元测试是必不可少的。

我们将要使用的一些 MVC 特性在本书后面有专门的章节介绍。为了避免在此重复所有内容，我们只会提供足够理解示例应用程序所需的信息，并引导你查阅其他章节以获取深入信息。

我们将指出构建应用程序所需的每个步骤，以便你了解 MVC 特性是如何组合在一起的。在创建视图时，你应特别注意。如果你没有使用与我们相同的选项，可能会得到一些奇怪的结果。为了帮助你，我们在每次向项目添加视图时都包含了显示“添加视图”对话框的图示。

### 开始之前

如果你打算在自己的电脑上跟随我们一起编写 SportsStore 应用程序的代码，你需要安装第 2 章中描述的软件。你也可以下载 SportsStore，它包含在本书附带的代码存档中（可从 [`apress.com`](http://apress.com) 获取）。我们在添加主要功能后包含了应用程序项目的快照，这样你就可以看到应用程序在构建过程中是如何演变的。

当然，你不需要完全跟随。我们已尽力使屏幕截图和代码清单尽可能易于理解，以防你是在火车上、咖啡馆或类似场所阅读本书。



#### 创建 Visual Studio 解决方案和项目

我们将创建一个包含三个项目的 Visual Studio 解决方案。一个项目将包含我们的领域模型，一个将是我们的 MVC 应用程序，第三个将包含我们的单元测试。首先，我们使用`空白解决方案`模板创建了一个名为`SportsStore`的新 Visual Studio 解决方案，你可以在`新建项目`对话框的`其他项目类型`部分找到该模板，如图 7-1 所示。点击`确定`按钮创建解决方案。

![Image](img/9781430242369_Fig07-01.jpg)

*图 7-1\. 创建新的 Visual Studio 解决方案*

Visual Studio 解决方案是一个或多个项目的容器。我们的示例应用程序需要三个项目，我们在表 7-1 中进行了描述。你可以通过右键单击解决方案资源管理器中的`解决方案`条目，然后从弹出菜单中选择`添加` ![Image](img/U002.jpg) `新建项目`来添加项目。

![Image](img/tab_7_1.jpg)

我们使用的是 ASP.NET MVC 4 Web 应用程序模板的`基本`版本，因为它包含一些有用的附加功能，包括`Scripts`文件夹中的一组常用 JavaScript 库（包括 jQuery、jQuery UI、Knockout 和 Modernizr）、`Views`文件夹中的基本布局，以及`Content`文件夹中的一些 CSS 样式（包括我们在第 2 章中手动添加到项目中的表单验证样式）。

![Image](img/square.jpg)**注意** 我们在第 24 章中描述了`基本` MVC 项目模板中包含的 JavaScript 库文件。Steve 是 Knockout 库的创建者。Adam 在他的书 *Pro JavaScript for Web Apps*（Apress，2012）中撰写了关于 Knockout 的内容，以及 Modernizr 和其他一些重要的 JavaScript 库和 HTML5 API。Adam 还在他的书 *Pro jQuery*（Apress，2012）中撰写了关于 jQuery、jQuery UI 和 jQuery Mobile 的内容。你可能已经猜到，这是我们俩都非常感兴趣的领域，并且我们认为，除非你认真对待客户端，否则无法创建出色的服务器端应用程序。

你可以删除`SportsStore.Domain`项目中的`Class1.cs`文件——我们不会用到它。完成后，你的`解决方案资源管理器`窗口应类似于图 7-2 所示。

![Image](img/9781430242369_Fig07-02.jpg)

*图 7-2\. 解决方案资源管理器窗口中显示的项目*

为了更方便调试，请右键单击`SportsStore.WebUI`项目，然后从弹出菜单中选择`设为启动项目`（你会看到名称变为粗体）。这意味着当你从`调试`菜单中选择`启动调试`或`不调试直接启动`时，将启动此项目。

#### 设置 DI 容器

在第 6 章中，我们向你展示了如何使用 Ninject 创建自定义依赖项解析器，MVC 框架将使用该解析器在整个应用程序中实例化对象。对于此示例，我们将采用不同的做法，即创建一个*自定义控制器工厂*。这是 MVC 框架中众多扩展点之一的一个示例，你可以在这些扩展点中添加自定义代码，用于更改 MVC 框架的行为，或者像我们在这里所做的那样，将 DI 限制在应用程序的某个部分。通常的模式是使用依赖项解析器来处理 DI，并使用自定义控制器工厂来更改定位控制器类的方式（我们将在第 15 章中回到这个主题），但在此示例应用程序中，我们只打算使用控制器工厂，因为我们想向你展示 MVC 框架尽可能多的不同方面。

在`SportsStore.WebUI`项目中创建一个名为`Infrastructure`的新文件夹，然后创建一个名为`NinjectControllerFactory`的类，并编辑该类文件，使其与清单 7-1 匹配。

*清单 7-1\. NinjectControllerFactory 类*

```
using System;
using System.Web.Mvc;
using System.Web.Routing;
using Ninject;

namespace SportsStore.WebUI.Infrastructure {

    public class NinjectControllerFactory : DefaultControllerFactory {
        private IKernel ninjectKernel;

        public NinjectControllerFactory() {
            ninjectKernel = new StandardKernel();
            AddBindings();
        }

        protected override IController GetControllerInstance(RequestContext
            requestContext, Type controllerType) {

            return controllerType == null
                ? null
                : (IController)ninjectKernel.Get(controllerType);
        }

        private void AddBindings() {
            // 在此处放置绑定
        }
    }
}
```

我们还没有添加任何 Ninject 绑定，但当我们准备好时，可以使用`AddBindings`方法。我们需要告诉 MVC 我们想要使用`NinjectController`类来创建控制器对象，为此，我们在`SportsStore.WebUI`项目的`Global.asax.cs`的`Application_Start`方法中添加了清单 7-2 中以粗体显示的代码。

*清单 7-2\. 向 MVC 框架注册 NinjectControllerFactory*

```
using SportsStore.WebUI.Infrastructure;
using System.Web.Http;
using System.Web.Mvc;
using System.Web.Optimization;
using System.Web.Routing;

namespace SportsStore.WebUI {

    public class MvcApplication : System.Web.HttpApplication {
        protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();

            WebApiConfig.Register(GlobalConfiguration.Configuration);
            FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
            RouteConfig.RegisterRoutes(RouteTable.Routes);
            BundleConfig.RegisterBundles(BundleTable.Bundles);

            ControllerBuilder.Current.SetControllerFactory(new
                NinjectControllerFactory());
        }
    }
}
```

#### 启动应用程序

如果你从`调试`菜单中选择`启动调试`，你将看到一个错误页面。这是因为你请求了一个与控制器关联的 URL，而 Ninject 没有该控制器的绑定，如图 7-3 所示。

![Image](img/9781430242369_Fig07-03.jpg)

*图 7-3\. 错误页面*

如果你已经进行到这一步，说明你的 Visual Studio 2012 和 ASP.NET MVC 开发环境已按预期正常工作。如果你的默认浏览器是 Internet Explorer，你可以通过关闭浏览器窗口来停止调试。或者，你可以切换回 Visual Studio，然后从`调试`菜单中选择`停止调试`。

**更简便的调试方法**

当你从`调试`菜单运行项目时，Visual Studio 会创建一个新的浏览器窗口来显示应用程序。作为一种更快捷的方式，你可以让应用程序在独立的浏览器窗口中保持打开状态。为此，假设你至少已经启动过一次调试器，请右键单击系统托盘中的 IIS Express 图标，然后从弹出菜单中选择你应用程序的 URL，如下面的屏幕截图所示。

![Image](img/p167-01.jpg)

这样，每次对应用程序进行更改时，你都不需要启动新的调试会话就能看到效果。你只需在 Visual Studio 中按 F6 或选择`生成` ![Image](img/U002.jpg) `生成解决方案`来编译解决方案，然后切换到浏览器窗口并重新加载网页即可。



### 启动领域模型

我们将从领域模型开始。MVC 应用程序中的几乎所有内容都围绕领域模型展开，因此它是完美的起点。

由于这是一个电子商务应用程序，我们最需要的领域实体是产品。在 `SportsStore.Domain` 项目中创建一个名为 `Entities` 的新文件夹，然后在该文件夹中创建一个名为 `Product` 的新 C# 类。你可以在图 7-4 中看到我们期望的结构。

![图片](img/9781430242369_Fig07-05.jpg)

*图 7-4. 创建 Product 类*

你已经熟悉 `Product` 类的内容，因为我们将使用与前几章相同的类。编辑你的 `Product` 类文件，使其与清单 7-3 匹配。

*清单 7-3. Product 类文件*

```
namespace SportsStore.Domain.Entities {

    public class Product {
        public int ProductID { get; set; }
        public string Name { get; set; }
        public string Description { get; set; }
        public decimal Price { get; set; }
        public string Category { get; set; }
    }
}
```

我们遵循了在单独的 Visual Studio 项目中定义领域模型的惯例，这意味着该类必须标记为 `public`。你不必遵循此惯例，但我们发现这有助于将模型与控制器分离。

#### 创建抽象仓库

我们知道需要某种从数据库获取 `Product` 实体的方法。正如我们在第 3 章中解释的那样，我们希望将持久化逻辑与领域模型实体分离——我们通过使用*仓库模式*来实现这一点。目前我们无需担心如何实现持久化，但我们将开始为其定义接口。

在 `SportsStore.Domain` 项目中创建一个名为 `Abstract` 的新顶级文件夹，并创建一个名为 `IProductsRepository` 的新接口，其内容如清单 7-4 所示。你可以通过右键单击 `Abstract` 文件夹，选择 `添加` ![图片](img/U002.jpg) `新建项`，然后选择 `接口` 模板来添加新接口。

*清单 7-4. IProductRepository 接口文件*

```
using System.Linq;
using SportsStore.Domain.Entities;

namespace SportsStore.Domain.Abstract {
    public interface IProductRepository {

        IQueryable<Product> Products { get; }
    }
}
```

此接口使用 `IQueryable<T>` 接口来获取 `Product` 对象的序列，而不说明数据如何或在哪里存储，也不说明如何检索数据。使用 `IProductRepository` 接口的类可以获取 `Product` 对象，而无需知道它们来自何处或如何传递。这就是仓库模式的本质。我们将在整个开发过程中重新审视此接口以添加功能。

#### 创建模拟仓库

既然我们已经定义了抽象接口，就可以实现持久化机制并将其连接到数据库。我们将在本章稍后部分进行此操作。为了能够开始编写应用程序的其他部分，我们将创建 `IProductRepository` 接口的模拟实现。我们将在 `SportsStore.WebUI` 项目的 `NinjectControllerFactory` 类的 `AddBindings` 方法中执行此操作，如清单 7-5 所示。

*清单 7-5. 添加模拟 IProductRepository 实现*

```
using System;
using System.Web.Mvc;
using System.Web.Routing;
using Ninject;
using SportsStore.Domain.Entities;
using SportsStore.Domain.Abstract;
using System.Collections.Generic;
using System.Linq;
using Moq;

namespace SportsStore.WebUI.Infrastructure {

    public class NinjectControllerFactory : DefaultControllerFactory {
        private IKernel ninjectKernel;

        public NinjectControllerFactory() {
            ninjectKernel = new StandardKernel();
            AddBindings();
        }

        protected override IController GetControllerInstance(RequestContext
            requestContext, Type controllerType) {

            return controllerType == null
                ? null
                : (IController)ninjectKernel.Get(controllerType);
        }

        private void AddBindings() {

            Mock<IProductRepository> mock = new Mock<IProductRepository>();
            mock.Setup(m => m.Products).Returns(new List<Product> {
                new Product { Name = "Football", Price = 25 },
                new Product { Name = "Surf board", Price = 179 },
                new Product { Name = "Running shoes", Price = 95 }
            }.AsQueryable());

            ninjectKernel.Bind<IProductRepository>().ToConstant(mock.Object);
        }
    }
}
```

为此添加，我们必须在文件中添加多个命名空间，但我们用于创建模拟仓库实现的过程使用了与第 4 章中介绍的相同的 Moq 技术。`AsQueryable` 方法是一个 LINQ 扩展方法，它将 `IEnumerable<T>` 转换为 `IQueryable<T>`，我们需要它来匹配我们的接口签名。

我们希望 Ninject 在收到对 `IProductRepository` 接口实现的请求时返回相同的模拟对象，这就是我们使用 `ToConstant` 方法的原因，如下所示：

```
...
ninjectKernel.Bind<IProductRepository>().ToConstant(mock.Object);
...
```

Ninject 不会每次都创建实现对象的新实例，而是始终使用模拟对象来满足对 `IProductRepository` 接口的请求。

### 显示产品列表

我们可以用本章剩余的时间来构建领域模型和仓库，完全不碰 UI 项目。但我们认为你会觉得这很无聊，因此我们将转换方向，开始认真使用 MVC 框架。我们将根据需要向模型和仓库添加功能。

在本节中，我们将创建一个控制器和一个操作方法，用于显示仓库中产品的详细信息。目前，这仅针对模拟仓库中的数据，但我们稍后会解决这个问题。我们还将设置一个初始的*路由配置*，以便 MVC 知道如何将对应用程序的请求映射到我们将要创建的控制器。



#### 添加控制器

在 `SportsStore.WebUI` 项目中，右键点击 `Controllers` 文件夹，然后从弹出菜单中选择 `Add` ![Image](img/U002.jpg) `Controller`。将控制器名称改为 `ProductController`，并确保 `Template` 选项设置为 `Empty controller`。当 Visual Studio 打开文件供你编辑时，你可以删除自动添加的默认操作方法，使文件内容与清单 7-6 所示一致。

*清单 7-6. Product 控制器的初始定义*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Controllers {
    public class ProductController : Controller {
        private IProductRepository repository;

        public ProductController(IProductRepository productRepository) {
            this.repository = productRepository;
        }
    }
}
```

除了删除 `Index` 操作方法外，我们还添加了一个接受 `IProductRepository` 参数的构造函数。这将允许 Ninject 在实例化控制器类时注入产品仓库的依赖项。我们还导入了 `SportsStore.Domain` 命名空间，以便在引用仓库和模型类时无需使用完全限定名称。

接下来，我们添加了一个名为 `List` 的操作方法，它将渲染一个显示完整产品列表的视图，如清单 7-7 所示。

*清单 7-7. 添加操作方法*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Controllers {
    public class ProductController : Controller {
        private IProductRepository repository;

        public ProductController(IProductRepository productRepository) {
            this.repository = productRepository;
        }

        public ViewResult List() {
            return View(repository.Products);
        }
    }
}
```

像这样调用 `View` 方法（不指定视图名称）会告知框架渲染该操作方法的默认视图。通过将 `Product` 对象的 `List` 传递给 `View` 方法，我们为框架提供了数据，用于在强类型视图中填充 `Model` 对象。

#### 添加视图

现在我们需要为 `List` 操作方法添加默认视图。在代码编辑器中右键点击 `List` 方法，然后从弹出菜单中选择 `Add View`。将视图命名为 `List`，并勾选创建强类型视图的选项，如图 7-5 所示。

![Image](img/9781430242369_Fig07-06.jpg)

*图 7-5. 添加 List 视图*

对于模型类，输入 `IEnumerable<SportsStore.Domain.Entities.Product>`。你需要手动输入此项；它不会出现在下拉列表中，因为下拉列表不包含领域对象的枚举。

我们将使用 `Basic` MVC 项目模板中包含的默认 Razor 布局，稍后为我们的视图添加一致的外观，因此请勾选使用布局的选项，但将文本框留空，如图所示。点击 `Add` 按钮创建视图。

##### 渲染视图数据

知道视图中的模型是 `IEnumerable<Product>` 意味着我们可以使用 Razor 中的 `foreach` 循环来创建列表，如清单 7-8 所示。

*清单 7-8. List.cshtml 视图*

```
@model IEnumerable<SportsStore.Domain.Entities.Product>

@{
    ViewBag.Title = "Products";    
}

@foreach (var p in Model) {
    <div class="item">
        <h3>@p.Name</h3>
        @p.Description
        <h4>@p.Price.ToString("c")</h4>       
    </div>    
}
```

我们还更改了页面标题。请注意，我们不需要使用 Razor 的 `text` 或 `@:` 元素来显示视图数据。这是因为代码主体中的每一行内容要么是 Razor 指令，要么以 HTML 元素开头。

![Image](img/square.jpg) **提示**   请注意，我们使用 `ToString("c")` 方法将 `Price` 属性转换为字符串，该方法会根据服务器上生效的区域性设置将数值渲染为货币格式。例如，如果服务器设置为 `en-US`，那么 `(1002.3).ToString("c")` 将返回 `$1,002.30`；但如果服务器设置为 `en-GB`，则相同的方法将返回 `£1,002.30`。你可以通过在 `Web.config` 文件的 `<system.web>` 节点中添加如下节来更改服务器的区域性设置：`<globalization culture="en-GB" uiCulture="en-GB" />`。

### 设置默认路由

我们现在需要做的就是告诉 MVC 框架，发往我们站点根目录（`http://mysite/`）的请求应映射到 `ProductController` 类中的 `List` 操作方法。我们通过编辑 `App_Start/RouteConfig.cs` 文件中 `RegisterRoutes` 方法内的语句来实现这一点，如清单 7-9 所示。

*清单 7-9. 添加默认路由*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace SportsStore.WebUI {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

            routes.MapRoute(
                name: "Default",
                url: "{controller}/{action}/{id}",
                defaults: new { controller = "Product", action = "List",
                    id = UrlParameter.Optional }
            );
        }
    }
}
```

你可以看到以粗体显示的更改——将 `Home` 改为 `Product`，将 `Index` 改为 `List`，如清单所示。我们将在第 13 章中详细介绍 ASP.NET 路由功能。目前，只需知道此更改会将默认 URL 的请求定向到我们定义的操作方法即可。

![Image](img/square.jpg) **提示**   请注意，我们在清单 7-9 中将控制器的值设置为 `Product`，而不是类名 `ProductController`。这是 ASP.NET MVC 命名方案的一部分，其中控制器类*始终*以 `Controller` 结尾，而在引用该类时，需要省略名称的这一部分。

### 运行应用程序

我们已经具备了所有基础。我们有一个控制器，其中包含一个在请求默认 URL 时被调用的操作方法。该操作方法依赖于我们仓库接口的模拟实现，该实现会生成一些简单的测试数据。测试数据被传递给我们与该操作方法关联的视图，然后视图为每个产品创建一个简单的详细信息列表。如果你运行应用程序，可以看到结果，如图 7-6 所示。

![Image](img/9781430242369_Fig07-07.jpg)

*图 7-6. 查看基本应用程序功能*

这是 ASP.NET MVC 框架的典型开发模式。我们投入相对较长的时间进行所有设置，然后应用程序的基本功能开始快速成型。



### 准备数据库

我们已经能够显示包含产品详细信息的简单视图，但目前显示的仍然是模拟的 `IProductRepository` 返回的测试数据。在实现真正的仓库之前，我们需要先设置一个数据库并向其中填充一些数据。

我们将使用 SQL Server 作为数据库，并通过 .NET ORM 框架——实体框架（Entity Framework，简称 EF）来访问数据库。ORM 框架允许我们使用常规的 C# 对象来处理关系型数据库中的表、列和行。我们在第 6 章中提到过，LINQ 可以处理不同来源的数据，实体框架就是其中之一。稍后您将看到这如何简化工作。

这是另一个您可以从多种工具和技术中进行选择的领域。不仅有不同的关系型数据库可用，您还可以使用对象仓库、文档存储以及一些非常深奥的替代方案。同样也有许多 ORM 框架，每个框架的方法都略有不同——这些差异可能会让您找到更适合自己项目的方案。

我们使用实体框架有几个原因。首先，它简单易用，易于启动和运行。其次，它与 LINQ 的集成是一流的，而我们喜欢使用 LINQ。第三个原因是它确实相当不错。早期版本有些良莠不齐，但当前版本既优雅又功能丰富。

#### 创建数据库

Visual Studio 2012 和 SQL Server 2012 的一个不错的附加功能是 *LocalDB* 功能，这是一个专为开发人员设计的、无需管理的核心 SQL Server 功能实现。使用此功能，我们可以在构建项目时跳过设置数据库的过程，然后在部署时再部署到完整的 SQL Server 实例。大多数 MVC 应用程序都部署在由专业管理员管理的托管环境中，因此 LocalDB 功能意味着数据库配置可以交给 DBA 处理，而开发人员可以继续编写代码。LocalDB 功能会随 Visual Studio Express 2012 for Web 自动安装，但如果您愿意，也可以直接从 [`www.microsoft.com/sqlserver`](http://www.microsoft.com/sqlserver) 下载。

第一步是在 Visual Studio 中创建数据库连接。从“视图”菜单中打开“数据库资源管理器”窗口，然后单击“连接到数据库”按钮（该按钮看起来像一根带有绿色加号的电源线）。

您将看到“添加连接”对话框。将服务器名称设置为 `(localdb)\v11.0`——这是一个特殊名称，表示您要使用 LocalDB 功能。确保选中“使用 Windows 身份验证”选项，并将数据库名称设置为 `SportsStore`，如图 7-7 所示。

![图片](img/9781430242369_Fig07-08.jpg)

*图 7-7. 设置 SportsStore 数据库*

单击“确定”按钮，系统将提示您创建新数据库。单击“是”按钮，一个新条目将出现在“数据库资源管理器”窗口中。您可以展开此项以查看新创建的数据库的不同方面，如图 7-8 所示。

![图片](img/9781430242369_Fig07-09.jpg)

*图 7-8. 数据库资源管理器窗口中显示的 LocalDB 数据库*

您应该会看到非常相似的内容，但数据库连接的名称会有所不同，尤其是因为它会包含本地 PC 的名称（我们的叫做 `tiny`）。

#### 定义数据库架构

我们的数据库中只需要一个表，用于存储 `Product` 数据。使用“数据库资源管理器”窗口，展开您刚刚创建的数据库，以便看到“表”项，然后右键单击它。从菜单中选择“添加新表”，如图 7-9 所示。

![图片](img/9781430242369_Fig07-10.jpg)

*图 7-9. 添加新表*

将显示用于创建新表的设计器。您可以使用设计器的可视化部分创建新的数据库表，但我们将使用 T-SQL 窗口，因为它是一种更简洁、更准确的方式来描述我们所需的表规范。输入清单 7-10 中所示的 SQL 语句，然后单击表设计窗口左上角的“更新”按钮。

*清单 7-10. 在 SportsStore 数据库中创建表的 SQL 语句*

```
CREATE TABLE Products
(
    [ProductID] INT NOT NULL PRIMARY KEY IDENTITY,
    [Name] NVARCHAR(100) NOT NULL,
    [Description] NVARCHAR(500) NOT NULL,
    [Category] NVARCHAR(50) NOT NULL,
    [Price] DECIMAL(16, 2) NOT NULL
)
```

此语句创建一个名为 `Products` 的表，该表包含我们在本章前面定义的 `Product` 模型类中各个属性的列。

![图片](img/square.jpg) **提示**    为 `ProductID` 列设置 `IDENTITY` 属性意味着，当我们向此表添加数据时，SQL Server 将生成唯一的主键值。在 Web 应用程序中使用数据库时，由于用户请求是并发到达的，生成唯一主键可能非常困难。启用此功能意味着我们可以存储新的表行，并依靠 SQL Server 为我们处理唯一值。

单击“更新”按钮后，将显示该语句效果的摘要，如图 7-10 所示。

![图片](img/9781430242369_Fig07-11.jpg)

*图 7-10. SQL 语句效果的摘要*

单击“更新数据库”按钮以执行 SQL 并在数据库中创建 `Products` 表。如果您单击“数据库资源管理器”窗口中的“刷新”按钮，您将能够看到更新的效果。“表”部分显示了新的 `Product` 表以及每一行的详细信息。

![图片](img/square.jpg) **提示**    更新数据库后，您可以关闭 `dbo.Products` 窗口。Visual Studio 将为您提供保存用于创建数据库的 SQL 脚本的机会。对于本章，您无需保存该脚本，但在实际项目中，如果您需要配置多个数据库，它可能会很有用。

#### 向数据库添加数据

我们将手动向数据库添加一些数据，以便在第 10 章添加目录管理功能之前有一些数据可以使用。

在“数据库资源管理器”窗口中，展开 `SportsStore` 数据库的“表”项，右键单击 `Products` 表，然后选择“显示表数据”。输入图 7-11 中所示的数据。您可以使用 Tab 键在行之间移动。在每行末尾，按 Tab 键将移动到下一行并更新数据库中的数据。

![图片](img/square.jpg) **注意**    您必须将 `ProductID` 列留空。它是一个标识列，因此当您按 Tab 键移动到下一行时，SQL Server 将生成一个唯一值。

![图片](img/9781430242369_Fig07-12.jpg)

*图 7-11. 向 Products 表添加数据*



### 创建 Entity Framework 上下文

最新版本的 Entity Framework 包含一个名为 *code-first* 的实用功能。其理念是，我们可以在模型中定义类，然后根据这些类生成数据库。

这对于全新开发项目来说非常棒，但这类项目少之又少。相反，我们将向你展示 code-first 的一种变体，即将我们的模型类与现有数据库关联起来。第一步是将 Entity Framework 5.0 版本添加到我们的 `SportsStore.Domain` 项目中。右键单击 `解决方案资源管理器` 中的 `References` 项，然后从弹出菜单中选择 `管理 NuGet 包`。在搜索框中输入 `entity`，找到 `EntityFramework` 包，如 图 7-12 所示，然后点击 `安装` 按钮。Visual Studio 将下载并安装最新版本的 Entity Framework 包。

![Image](img/9781430242369_Fig07-13.jpg)

*图 7-12\. 添加 EntityFramework 库包*

下一步是创建一个上下文类，将我们的简单模型与数据库关联起来。创建一个名为 `Concrete` 的新文件夹，并在其中添加一个名为 `EFDbContext` 的新类。编辑类文件的内容，使其与 清单 7-11 一致。

*清单 7-11\. EFDbContext 类*

```
using SportsStore.Domain.Entities;
using System.Data.Entity;

namespace SportsStore.Domain.Concrete {

    public class EFDbContext : DbContext {
        public DbSet<Product> Products { get; set; }
    }
}
```

为了利用 code-first 功能，我们需要创建一个派生自 `System.Data.Entity.DbContext` 的类。然后，这个类会自动为我们想要操作的数据库中的每个表定义一个属性。

属性的名称指定了表名，`DbSet` 结果的类型参数指定了 Entity Framework 应用于表示该表中行的模型。在我们的例子中，属性名是 `Products`，类型参数是 `Product`。我们希望使用 `Product` 模型类型来表示 `Products` 表中的行。

我们需要告诉 Entity Framework 如何连接到数据库，方法是在 `SportsStore.WebUI` 项目的 `Web.config` 文件中添加一个与上下文类同名的数据库连接字符串，如 清单 7-12 所示。

![Image](img/square.jpg) **提示**    请注意，我们在这里切换了项目。我们在 `SportsStore.Domain` 项目中定义模型和仓储逻辑，但数据库连接信息放在 `SportsStore.WebUI` 项目的 `Web.config` 文件中。

*清单 7-12\. 添加数据库连接*

```
...
<connectionStrings>
    <add name="EFDbContext" connectionString="Data Source=(localdb)\v11.0;Initial
        Catalog=SportsStore;Integrated Security=True"
        providerName="System.Data.SqlClient"/>
  </connectionStrings>
...
```

![Image](img/square.jpg) **警告**    我们不得不将连接字符串分成多行以适合页面，但重要的是，在 `Web.config` 文件中必须将所有内容放在一行。

`Web.config` 文件的 `connectionStrings` 部分中可能还有另一个 `add` 元素。Visual Studio 默认会创建此元素，你可以忽略它，或者像我们一样将其从 `Web.config` 文件中删除。

### 创建产品仓储

现在，我们已经拥有了真正实现 `IProductRepository` 类所需的一切。在 `SportsStore.Domain` 项目的 `Concrete` 文件夹中添加一个名为 `EFProductRepository` 的类。编辑你的类文件，使其与 清单 7-13 一致。

*清单 7-13\. EFProductRepostory.cs*

```
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using System.Linq;

namespace SportsStore.Domain.Concrete {

    public class EFProductRepository : IProductRepository {
        private EFDbContext context = new EFDbContext();

        public IQueryable<Product> Products {
            get { return context.Products; }
        }
    }
}
```

这是我们的仓储类。它实现了 `IProductRepository` 接口，并使用 `EFDbContext` 的实例通过 Entity Framework 从数据库检索数据。随着我们向仓储添加功能，你将看到我们如何使用 Entity Framework（以及它有多么简单）。

最后一步是用真实仓储的绑定替换模拟仓储的 Ninject 绑定。编辑 `SportsStore.WebUI` 项目中的 `NinjectControllerFactory` 类，使 `AddBindings` 方法如 清单 7-14 所示。

*清单 7-14\. 添加真实仓储绑定*

```
using System;
using System.Web.Mvc;
using System.Web.Routing;
using Ninject;
using SportsStore.Domain.Entities;
using SportsStore.Domain.Abstract;
using System.Collections.Generic;
using System.Linq;
using Moq;
using SportsStore.Domain.Concrete;

namespace SportsStore.WebUI.Infrastructure {

    public class NinjectControllerFactory : DefaultControllerFactory {
        private IKernel ninjectKernel;

        public NinjectControllerFactory() {
            ninjectKernel = new StandardKernel();
            AddBindings();
        }

        protected override IController GetControllerInstance(RequestContext
            requestContext, Type controllerType) {

            return controllerType == null
                ? null
                : (IController)ninjectKernel.Get(controllerType);
        }

        private void AddBindings() {
            ninjectKernel.Bind<IProductRepository>().To<EFProductRepository>();
        }
    }
}
```

新的绑定以粗体显示。它告诉 Ninject，我们希望创建 `EFProductRepository` 类的实例来服务于 `IProductRepository` 接口的请求。现在剩下的就是再次运行应用程序。结果如 图 7-13 所示，你可以看到我们的列表现在包含了我们放入数据库的产品数据。

![Image](img/9781430242369_Fig07-14.jpg)

*图 7-13\. 实现真实仓储的结果*

这种让 Entity Framework 将 SQL Server 数据库呈现为一系列模型对象的方法简单易行，并且使我们能够将注意力集中在 MVC 框架上。但是，当然，我们跳过了 Entity Framework 如何运作以及大量可用的不同配置选项的许多细节。我们非常喜欢 Entity Framework，并建议你花些时间详细了解它。一个很好的起点是 Entity Framework 的 Microsoft 网站：[`http://msdn.microsoft.com/data/ef`](http://msdn.microsoft.com/data/ef)。



### 添加分页功能

从图 7-13 可以看出，数据库中所有产品都显示在一个页面上。在本节中，我们将添加分页支持，以便每页只显示一定数量的产品，用户可以通过翻页浏览整个产品目录。为此，我们将在 `Product` 控制器的 `List` 方法中添加一个参数，如代码清单 7-15 所示。

*代码清单 7-15\. 为 Product 控制器的 List 方法添加分页支持*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Controllers {
    public class ProductController : Controller {
        private IProductRepository repository;
        public int PageSize = 4;

        public ProductController(IProductRepository productRepository) {
            this.repository = productRepository;
        }

        public ViewResult List(int page = 1) {
            return View(repository.Products
                .OrderBy(p => p.ProductID)
                .Skip((page - 1) * PageSize)
                .Take(PageSize));
        }
    }
}
```

对控制器类的添加部分以粗体显示。`PageSize` 字段指定每页显示四个产品。稍后我们会回来用一个更好的机制替换它。我们为 `List` 方法添加了一个*可选参数*。这意味着，如果我们不带参数调用该方法（`List()`），则调用会被视为我们提供了参数定义中指定的值（`List(1)`）。这样做的效果是，当我们未指定页码时，会得到第一页。LINQ 让分页变得非常简单。在 `List` 方法中，我们从仓库获取 `Product` 对象，按主键排序，跳过当前页开始之前的产品，然后获取由 `PageSize` 字段指定数量的产品。

**单元测试：分页**

我们可以通过创建一个模拟仓库，将其注入到 `ProductController` 类的构造函数中，然后调用 `List` 方法请求特定页面，来对分页功能进行单元测试。然后，我们可以将得到的 `Product` 对象与模拟实现中测试数据的预期结果进行比较。有关如何设置单元测试的详细信息，请参见第 6 章。以下是我们为此目的创建的单元测试：

```
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Moq;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Controllers;
using System.Collections.Generic;
using System.Linq;

namespace SportsStore.UnitTests {
    [TestClass]
    public class UnitTest1 {

        [TestMethod]
        public void Can_Paginate() {

            // 准备
            Mock<IProductRepository> mock = new Mock<IProductRepository>();
            mock.Setup(m => m.Products).Returns(new Product[] {
                new Product {ProductID = 1, Name = "P1"},
                new Product {ProductID = 2, Name = "P2"},
                new Product {ProductID = 3, Name = "P3"},
                new Product {ProductID = 4, Name = "P4"},
                new Product {ProductID = 5, Name = "P5"}
            }.AsQueryable());

            ProductController controller = new ProductController(mock.Object);
            controller.PageSize = 3;

            // 执行
            IEnumerable<Product> result =
                (IEnumerable<Product>)controller.List(2).Model;

            // 断言
            Product[] prodArray = result.ToArray();
            Assert.IsTrue(prodArray.Length == 2);
            Assert.AreEqual(prodArray[0].Name, "P4");
            Assert.AreEqual(prodArray[1].Name, "P5");
        }
    }
}
```

请注意，获取控制器方法返回的数据是多么容易。我们在结果上调用 `Model` 属性，以获取在 `List` 方法中生成的 `IEnumerable<Product>` 序列。然后我们可以检查数据是否符合预期。在这个例子中，我们将序列转换为数组，并检查了数组的长度以及各个对象的值。

##### 显示页面链接

如果你运行应用程序，你会看到页面上只显示了四个项目。如果你想查看另一页，可以在 URL 末尾附加查询字符串参数，如下所示：

`http://localhost:23081/?page=2`

你需要更改 URL 的端口部分，以匹配你的 ASP.NET 开发服务器正在运行的端口。使用这些查询字符串，我们可以在产品目录中导航。

当然，只有我们知道这一点。客户无法得知可以使用这些查询字符串参数，即使他们知道，我们也可以确信客户不会想用这种方式导航。我们需要在每个产品列表的底部渲染一些页面链接，以便客户可以在页面之间导航。为此，我们将实现一个可重用的 HTML 辅助方法，类似于我们在第 2 章中使用的 `Html.TextBoxFor` 和 `Html.BeginForm` 方法。我们的辅助方法将生成我们所需的导航链接的 HTML 标记。

##### 添加视图模型

为了支持 HTML 辅助方法，我们将向视图传递关于可用页数、当前页以及仓库中产品总数的信息。最简单的方法是创建一个视图模型，我们在第 3 章中简要提到过。将代码清单 7-16 中名为 `PagingInfo` 的类添加到 `SportsStore.WebUI` 项目的 `Models` 文件夹中。

*代码清单 7-16\. PagingInfo 视图模型类*

```
using System;

namespace SportsStore.WebUI.Models {

    public class PagingInfo {
        public int TotalItems { get; set; }
        public int ItemsPerPage { get; set; }
        public int CurrentPage { get; set; }

        public int TotalPages {
            get { return (int)Math.Ceiling((decimal)TotalItems / ItemsPerPage); }
        }
    }
}
```

视图模型不是我们领域模型的一部分。它只是一个用于在控制器和视图之间传递数据的便捷类。为了强调这一点，我们将此类放在 `SportsStore.WebUI` 项目中，使其与领域模型类分开。



##### 添加 HTML 辅助方法

现在我们有了视图模型，接下来实现 HTML 辅助方法，我们将其命名为 `PageLinks`。在 `SportsStore.WebUI` 项目中新建一个名为 `HtmlHelpers` 的文件夹，并添加一个名为 `PagingHelpers` 的静态类。该类的文件内容如代码清单 7-17 所示。

*代码清单 7-17\. PagingHelpers 类*

```
using System;
using System.Text;
using System.Web.Mvc;
using SportsStore.WebUI.Models;

namespace SportsStore.WebUI.HtmlHelpers {

    public static class PagingHelpers {

        public static MvcHtmlString PageLinks(this HtmlHelper html,
                                              PagingInfo pagingInfo,
                                              Func<int, string> pageUrl) {

            StringBuilder result = new StringBuilder();
            for (int i = 1; i <= pagingInfo.TotalPages; i++) {
                TagBuilder tag = new TagBuilder("a"); // 构造一个 <a> 标签
                tag.MergeAttribute("href", pageUrl(i));
                tag.InnerHtml = i.ToString();
                if (i == pagingInfo.CurrentPage)
                    tag.AddCssClass("selected");
                result.Append(tag.ToString());
            }

            return MvcHtmlString.Create(result.ToString());
        }
    }
}
```

`PageLinks` 扩展方法利用 `PagingInfo` 对象提供的信息生成一组页面链接的 HTML。`Func` 参数允许传入一个委托，用于生成查看其他页面的链接。

**单元测试：创建页面链接**

为了测试 `PageLinks` 辅助方法，我们使用测试数据调用该方法，并将结果与预期的 HTML 进行比较。单元测试方法如下：

```
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Moq;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Controllers;
using SportsStore.WebUI.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web.Mvc;
using SportsStore.WebUI.HtmlHelpers;

namespace SportsStore.UnitTests {
    [TestClass]
    public class UnitTest1 {

        [TestMethod]
        public void Can_Paginate() {
// ...为简洁起见，省略了语句...
        }

        [TestMethod]
        public void Can_Generate_Page_Links() {

            // 准备 - 定义一个 HTML 辅助对象 - 我们需要这样做
            // 以便应用扩展方法
            HtmlHelper myHelper = null;

            // 准备 - 创建 PagingInfo 数据
            PagingInfo pagingInfo = new PagingInfo {
                CurrentPage = 2,
                TotalItems = 28,
                ItemsPerPage = 10
            };

            // 准备 - 使用 lambda 表达式设置委托
            Func<int, string> pageUrlDelegate = i => "Page" + i;

            // 执行
            MvcHtmlString result = myHelper.PageLinks(pagingInfo, pageUrlDelegate);

            // 断言
            Assert.AreEqual(result.ToString(), @"<a href=""Page1"">1</a>"
                + @"<a class=""selected"" href=""Page2"">2</a>"
                + @"<a href=""Page3"">3</a>");
        }
    }
}
```

该测试通过使用包含双引号的字符串字面量来验证辅助方法的输出。C# 完全能够处理此类字符串，只要我们记得在字符串前加上 `@` 前缀，并使用两组双引号（`""`）代替一组双引号。我们还必须注意不要将字符串字面量拆分成多行，除非我们比较的字符串也进行了类似拆分。例如，测试方法中使用的字符串字面量由于印刷页面宽度较窄而换行显示。我们并没有添加换行符；如果添加了，测试将会失败。

只有当包含扩展方法的命名空间在作用域内时，该扩展方法才可用。在代码文件中，这通过 `using` 语句实现；但对于 Razor 视图，我们必须向 `Web.config` 文件添加配置项，或者向视图本身添加 `@using` 语句。容易混淆的是，Razor MVC 项目中有两个 `Web.config` 文件：主文件位于应用程序项目的根目录，而视图专用的文件位于 `Views` 文件夹中。我们需要修改的是 `Views/Web.config` 文件，如代码清单 7-18 所示。

*代码清单 7-18\. 将 HTML 辅助方法命名空间添加到 Views/Web.config 文件*

```
...
<system.web.webPages.razor>
    <host factoryType="System.Web.Mvc.MvcWebRazorHostFactory, System.Web.Mvc,
        Version=4.0.0.0, Culture=neutral, PublicKeyToken=31BF3856AD364E35" />
    <pages pageBaseType="System.Web.Mvc.WebViewPage">
    <namespaces>
      <add namespace="System.Web.Mvc" />
      <add namespace="System.Web.Mvc.Ajax" />
      <add namespace="System.Web.Mvc.Html" />
      <add namespace="System.Web.Optimization"/>
      <add namespace="System.Web.Routing" />
      <add namespace="SportsStore.WebUI.HtmlHelpers"/>
    </namespaces>
  </pages>
</system.web.webPages.razor>
...
```

在 Razor 视图中需要引用的每个命名空间都必须通过这种方式声明，或者在视图本身中使用 `@using` 语句声明。



##### 添加视图模型数据

我们还没有完全准备好使用 HTML 辅助方法。我们还需要向视图提供 `PagingInfo` 视图模型类的实例。虽然可以通过视图包功能实现，但我们更倾向于将所有从控制器发送到视图的数据封装在单个视图模型类中。为此，请在 `SportsStore.WebUI` 项目的 `Models` 文件夹中添加一个名为 `ProductsListViewModel` 的新类。该类的内容如代码清单 7-19 所示。

*代码清单 7-19\. ProductsListViewModel 类*

```
using System.Collections.Generic;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Models {
    public class ProductsListViewModel {

        public IEnumerable<Product> Products { get; set; }
        public PagingInfo PagingInfo { get; set; }
    }
}
```

现在我们可以更新 `ProductController` 类中的 `List` 方法，使其使用 `ProductsListViewModel` 类向视图提供页面上要显示的产品详情以及分页信息，如代码清单 7-20 所示。

*代码清单 7-20\. 更新 List 方法*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Models;

namespace SportsStore.WebUI.Controllers {
    public class ProductController : Controller {
        private IProductRepository repository;
        public int PageSize = 4;

        public ProductController(IProductRepository productRepository) {
            this.repository = productRepository;
        }

        public ViewResult List(int page = 1) {

            ProductsListViewModel model = new ProductsListViewModel {
                Products = repository.Products
                .OrderBy(p => p.ProductID)
                .Skip((page - 1) * PageSize)
                .Take(PageSize),
                PagingInfo = new PagingInfo {
                    CurrentPage = page,
                    ItemsPerPage = PageSize,
                    TotalItems = repository.Products.Count()
                }
            };

            return View(model);
        }
    }
}
```

这些更改会将 `ProductsListViewModel` 对象作为模型数据传递给视图。

**单元测试：页面模型视图数据**

我们需要确保控制器向视图发送了正确的分页数据。以下是我们添加到测试项目中用于验证此功能的单元测试：

```
[TestMethod]
public void Can_Send_Pagination_View_Model() {

    // 准备
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
        new Product {ProductID = 4, Name = "P4"},
        new Product {ProductID = 5, Name = "P5"}
    }.AsQueryable());

    // 准备
    ProductController controller = new ProductController(mock.Object);
    controller.PageSize = 3;

    // 执行
    ProductsListViewModel result = (ProductsListViewModel)controller.List(2).Model;

    // 断言
    PagingInfo pageInfo = result.PagingInfo;
    Assert.AreEqual(pageInfo.CurrentPage, 2);
    Assert.AreEqual(pageInfo.ItemsPerPage, 3);
    Assert.AreEqual(pageInfo.TotalItems, 5);
    Assert.AreEqual(pageInfo.TotalPages, 2);
}
```

我们还需要修改之前包含在 `Can_Paginate` 方法中的分页单元测试。该测试依赖于 `List` 操作方法返回一个 `ViewResult`，其 `Model` 属性是 `Product` 对象的序列，但现在我们已经将该数据包装在另一个视图模型类型中。以下是修改后的测试：

```
[TestMethod]
public void Can_Paginate() {

    // 准备
    // - 创建模拟仓库
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
        new Product {ProductID = 4, Name = "P4"},
        new Product {ProductID = 5, Name = "P5"}
    }.AsQueryable());

    // 创建控制器并将页面大小设为 3 项
    ProductController controller = new ProductController(mock.Object);
    controller.PageSize = 3;

    // 执行
    ProductsListViewModel result = (ProductsListViewModel)controller.List(2).Model;

    // 断言
    Product[] prodArray = result.Products.ToArray();
    Assert.IsTrue(prodArray.Length == 2);
    Assert.AreEqual(prodArray[0].Name, "P4");
    Assert.AreEqual(prodArray[1].Name, "P5");
}
```

鉴于这两个测试方法之间存在大量重复代码，我们通常会创建一个公共的设置方法。但由于我们是在像这样的独立边栏中提供单元测试，因此我们将保持所有内容分离，以便您可以单独查看每个测试。

目前，视图期望接收的是 `Product` 对象的序列，因此我们需要更新 `List.cshtml`，如代码清单 7-21 所示，以处理新的视图模型类型。

*代码清单 7-21\. 更新 List.cshtml 视图*

```
@model SportsStore.WebUI.Models.ProductsListViewModel

@{
    ViewBag.Title = "Products";
}

@foreach (var p in Model.Products) {
    <div class="item">
        <h3>@p.Name</h3>
        @p.Description
        <h4>@p.Price.ToString("c")</h4>       
    </div>
}
```

我们更改了 `@model` 指令，以告知 Razor 我们现在正在使用不同的数据类型。同时还需要更新 `foreach` 循环，使数据源变为模型数据的 `Products` 属性。



##### 显示页面链接

我们已经准备好所有要素，可以将页面链接添加到`List`视图中。我们创建了包含分页信息的视图模型，更新了控制器以便将此信息传递给视图，并修改了`@model`指令以匹配新的模型视图类型。剩下的工作就是从视图中调用我们的 HTML 辅助方法，如代码清单 7-22 所示。

*代码清单 7-22. 调用 HTML 辅助方法*

```
@model SportsStore.WebUI.Models.ProductsListViewModel

@{
    ViewBag.Title = "商品";
}

@foreach (var p in Model.Products) {
    <div class="item">
        <h3>@p.Name</h3>
        @p.Description
        <h4>@p.Price.ToString("c")</h4>       
    </div>    
}

<div class="pager">
   @Html.PageLinks(Model.PagingInfo, x => Url.Action("List", new {page = x}))
</div>
```

如果运行应用程序，你会看到我们已经添加了页面链接，如图图 7-14 所示。样式仍然很基础，我们将在本章后面进行优化。目前重要的是，这些链接能让我们在商品目录中逐页浏览，并探索在售商品。

![图片](img/9781430242369_Fig07-15.jpg)

*图 7-14. 显示页面导航链接*

**为什么不用 GridView？**

如果你之前使用过 ASP.NET，可能会觉得为了一个并不惊艳的效果做了大量工作。我们花了大量篇幅才得到一个页面列表。如果使用 Web Forms，我们可以直接通过 ASP.NET Web Forms 的`GridView`控件，将其连接到`Products`数据库表，开箱即用地实现同样的功能。

到目前为止我们所完成的工作看起来并不起眼，但这与将`GridView`拖拽到设计界面上截然不同。首先，我们正在构建一个架构合理且可维护的应用程序，其中包含了恰当的关注点分离。与`GridView`最简单的用法不同，我们没有将 UI 和数据库直接耦合——那种方法虽然能快速见效，但长期来看会带来痛苦和麻烦。其次，我们在开发过程中一直在创建单元测试，这些测试让我们能够以一种自然的方式验证应用程序的行为，而这在使用 Web Forms 的`GridView`控件时几乎是不可能实现的。

最后，请记住，本章大部分内容都用于创建应用程序所依赖的基础架构。例如，我们只需要定义和实现一次仓库，现在我们已经完成了，接下来就能快速轻松地构建和测试新功能，后续章节将证明这一点。

##### 优化 URL

页面链接已经可以工作，但它们仍然使用查询字符串将页面信息传递给服务器，如下所示：

`http://localhost/?page=2`

我们可以做得更好，具体来说，就是创建一个遵循*可组合 URL*模式的方案。可组合 URL 对用户来说是有意义的，例如：

`http://localhost/Page2`

幸运的是，MVC 让更改 URL 方案变得非常容易，因为它使用了 ASP.NET 的*路由*功能。我们只需要在`RouteConfig.cs`文件（位于`App_Start`文件夹中）的`RegisterRoutes`方法中添加一条新路由即可。你可以在代码清单 7-23 中看到我们对这个文件所做的更改。

*代码清单 7-23. 添加新路由*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace SportsStore.WebUI {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {
            routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

            routes.MapRoute(
                name: null,
                url: "Page{page}",
                defaults: new { Controller = "Product", action = "List" }
            );

            routes.MapRoute(
                name: "Default",
                url: "{controller}/{action}/{id}",
                defaults: new { controller = "Product", action = "List",
                    id = UrlParameter.Optional }
            );
        }
    }
}
```

请务必在文件中已有的`Default`路由之前添加此路由。正如你将在第 13 章中看到的，路由会按照列出的顺序进行处理，我们需要新路由优先于现有路由。

这是更改产品分页 URL 方案所需的唯一修改。MVC 框架与路由功能紧密集成，因此这样的更改会自动反映在`Url.Action`方法（我们在`List.cshtml`视图中使用该方法生成页面链接）产生的结果中。如果现在你对路由还不太理解，不必担心——我们将在第 13 章中详细解释。如果你运行应用程序并导航到某个页面，就会看到新的 URL 方案生效，如图 7-15 所示。

![图片](img/9781430242369_Fig07-16.jpg)

*图 7-15. 浏览器中显示的新 URL 方案*

### 样式化内容

我们已经构建了大量的基础架构，应用程序也开始初具规模，但我们还没有关注它的外观。尽管本书并非关于 Web 设计或 CSS，但 SportsStore 应用程序的设计过于简陋，以至于削弱了其技术优势。在本节中，我们将对此进行一些改进。

![图片](img/square.jpg) **注意** 在本章的这部分内容中，我们会要求你添加 CSS 样式，但不会解释其含义。Adam 在他的著作《HTML5 权威指南》（Apress, 2011）中详细介绍了 CSS。

我们将实现一个带有页眉的经典两栏布局，如图 7-16 所示。

![图片](img/9781430242369_Fig07-17.jpg)

*图 7-16. SportsStore 应用程序的设计目标*

#### 在布局中定义公共内容

在第 5 章中，我们解释了 Razor 布局的工作原理及其应用方式。当我们为`Product`控制器创建`List.cshtml`视图时，我们要求你勾选使用布局的选项，但将指定布局的文本框留空。这样会使用默认布局`_Layout.cshtml`，该文件位于`SportsStore.WebUI`项目的`Views/Shared`文件夹中。打开此文件并修改其内容，使其与代码清单 7-24 一致。

*代码清单 7-24. 修改默认 Razor 布局*

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <link href="~/Content/Site.css" type="text/css" rel="stylesheet" />
</head>
<body>
    <div id="header">
        <div class="title">体育用品商店</div>
    </div>
    <div id="categories">
        我们稍后会在这里放一些有用的内容
    </div>
    <div id="content">
        @RenderBody()
    </div>
</body>
</html>
```

![图片](img/square.jpg) **注意** 你会注意到我们让你从视图中移除了`@Styles`和`@Scripts`的 Razor 标签。这些是 MVC 4 中 Razor 的新增功能，我们将在第 24 章中正式介绍它们，届时会讨论优化 MVC 应用程序向客户端交付内容的方法。目前，我们希望将重点放在核心 MVC 功能上。



#### 添加 CSS 样式

清单 7-24 中的 HTML 标记是 ASP.NET MVC 应用程序的典型特征。它简洁且纯粹是语义化的。它描述了内容，但并未说明内容应如何在屏幕上布局。我们将使用 CSS 来告诉浏览器我们刚刚添加的元素应如何布局。

当我们使用 `Basic` 选项创建 MVC 项目时，Visual Studio 会自动为我们创建一个 CSS 文件。这个名为 `Site.css` 的文件可以在 `SportsStore.WebUI` 项目的 `Content` 文件夹中找到。我们让你对 `_Layout.cshtml` 文件所做的修改之一就是添加一个链接元素来引用此文件：

```
...
<link href="~/Content/Site.css" type="text/css" rel="stylesheet" />
...
```

打开 `Site.css` 文件，并将清单 7-25 中显示的样式添加到文件底部（不要删除 `Site.css` 中的现有内容）。你无需手动输入这些内容。你可以作为本书附带的代码示例的一部分下载这些 CSS 新增内容以及项目的其余部分。

*清单 7-25. 定义 CSS*

```
...
BODY { font-family: Cambria, Georgia, "Times New Roman"; margin: 0; }
DIV#header DIV.title, DIV.item H3, DIV.item H4, DIV.pager A {
    font: bold 1em "Arial Narrow", "Franklin Gothic Medium", Arial;
}
DIV#header { background-color: #444; border-bottom: 2px solid #111; color: White; }
DIV#header DIV.title { font-size: 2em; padding: .6em; }
DIV#content { border-left: 2px solid gray; margin-left: 9em; padding: 1em; }
DIV#categories { float: left; width: 8em; padding: .3em; }

DIV.item { border-top: 1px dotted gray; padding-top: .7em; margin-bottom: .7em; }
DIV.item:first-child { border-top:none; padding-top: 0; }
DIV.item H3 { font-size: 1.3em; margin: 0 0 .25em 0; }
DIV.item H4 { font-size: 1.1em; margin:.4em 0 0 0; }

DIV.pager { text-align:right; border-top: 2px solid silver;
    padding: .5em 0 0 0; margin-top: 1em; }
DIV.pager A { font-size: 1.1em; color: #666; text-decoration: none;
      padding: 0 .4em 0 .4em; }
DIV.pager A:hover { background-color: Silver; }
DIV.pager A.selected { background-color: #353535; color: White; }
...
```

如果你运行该应用程序，你会看到外观有所改善——至少是稍微改善了一点。这些变化如图 7-17 所示。

![Image](img/9781430242369_Fig07-18.jpg)

*图 7-17. 设计增强后的 SportsStore 应用程序*

#### 创建分部视图

作为本章的收尾技巧，我们将重构应用程序以简化 `List.cshtml` 视图。我们将创建一个*分部视图*，它是嵌入到另一个视图中的内容片段。分部视图包含在它们自己的文件中，并且可以在多个视图中重用，这有助于减少重复——特别是当你在应用程序的多个位置需要渲染相同类型的数据时。

要添加分部视图，请右键单击 `SportsStore.WebUI` 项目中的 `/Views/Shared` 文件夹，然后从弹出菜单中选择 `Add` ![Image](img/U002.jpg) `View`。将视图名称设置为 `ProductSummary`。我们想要显示产品的详细信息，因此从 `Model class` 下拉菜单中选择 `Product` 类，或键入完整的类名。选中 `Create as a partial view` 选项，如图 7-18 所示。

![Image](img/9781430242369_Fig07-19.jpg)

*图 7-18. 创建分部视图*

单击 `Add` 按钮，Visual Studio 将在 `Views/Shared/ProductSummary.cshtml` 处创建一个分部视图文件。分部视图与常规视图非常相似，不同之处在于，当它被渲染时，它生成的是 HTML 片段，而不是完整的 HTML 文档。如果你打开 `ProductSummary` 视图，你会看到它只包含模型视图指令，该指令设置为我们的 `Product` 领域模型类。应用清单 7-26 中所示的更改。

*清单 7-26. 向 ProductSummary 分部视图添加标记*

```
@model SportsStore.Domain.Entities.Product

<div class="item">
    <h3>@Model.Name</h3>
    @Model.Description
    <h4>@Model.Price.ToString("c")</h4>
</div>
```

现在我们需要更新 `Views/Products/List.cshtml`，以便它使用分部视图。你可以在清单 7-27 中看到更改。

*清单 7-27. 从 List.cshtml 使用分部视图*

```
@model SportsStore.WebUI.Models.ProductsListViewModel

@{
    ViewBag.Title = "Products";    
}

@foreach (var p in Model.Products) {
    Html.RenderPartial("ProductSummary", p);
}

<div class="pager">
   @Html.PageLinks(Model.PagingInfo, x => Url.Action("List", new {page = x}))
</div>
```

我们已将之前位于 `List.cshtml` 视图的 `foreach` 循环中的标记移到了新的分部视图中。我们使用 `Html.RenderPartial` 辅助方法来调用分部视图。参数是视图的名称和视图模型对象。

![Image](img/square.jpg) **提示**   `RenderPartial` 方法不像大多数其他辅助方法那样返回 HTML 标记。相反，它直接将内容写入响应流，这就是为什么我们必须像调用一行完整的 C# 代码一样，使用分号来调用它。这比缓冲来自分部视图的渲染 HTML 稍微高效一些，因为它无论如何都会被写入响应流。如果你更喜欢一致的语法，可以使用 `Html.Partial` 方法，它的作用与 `RenderPartial` 方法相同，但返回一个 HTML 片段，并且可以像 `@Html.Partial("ProductSummary", p)` 这样使用。

像这样切换到分部视图是一种很好的做法，但它不会改变应用程序的外观。如果你运行它，你会看到显示效果和之前一样，如图 7-19 所示。

![Image](img/9781430242369_Fig07-20.jpg)

*图 7-19. 应用分部视图*

### 总结

在本章中，我们构建了 SportsStore 应用程序的大部分核心基础设施。目前它还没有多少可以向客户展示的功能，但在幕后，我们已经有了一个领域模型的雏形，其中包含一个由 SQL Server 和 Entity Framework 支持的产品仓库。我们有一个控制器 `ProductController`，它可以生成分页的产品列表，并且我们已经设置了依赖注入以及一个简洁友好的 URL 方案。

如果本章感觉像是做了很多设置工作但收益甚微，那么下一章将会平衡这种局面。既然我们已经解决了基本要素，我们就可以继续前进，添加所有面向客户的功能：按类别导航、购物车和结账流程。

## 第 8 章

![Image](img/3squ.jpg)

## SportsStore：导航

在上一章中，我们设置了 SportsStore 应用程序的核心基础设施。现在我们将利用该基础设施为应用程序添加关键功能，你将开始看到在基本框架上的投入是如何得到回报的。我们将能够简单轻松地添加重要的面向客户的功能。在此过程中，你将看到 MVC 框架提供的一些附加功能。

### 添加导航控件

如果我们允许客户按类别浏览产品，SportsStore 应用程序的可用性将大大提高。我们将分三部分来完成这项工作：

*   增强 `ProductController` 类中的 `List` 操作模型，使其能够过滤仓库中的 `Product` 对象。
*   重新审视并增强我们的 URL 方案，并修改我们的路由策略。
*   创建将放置在网站侧边栏中的类别列表，突出显示当前类别并链接到其他类别。



### 筛选产品列表

我们首先来增强上一章添加到 `SportsStore.WebUI` 项目中的视图模型类 `ProductsListViewModel`。我们需要将当前类别传递给视图，以便渲染侧边栏，这是一个很好的起点。代码清单 8-1 展示了我们所做的修改。

*代码清单 8-1\. 增强 ProductsListViewModel 类*

```
using System.Collections.Generic;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Models {
    public class ProductsListViewModel {

        public IEnumerable<Product> Products { get; set; }
        public PagingInfo PagingInfo { get; set; }
        public string CurrentCategory { get; set; }
    }
}
```

我们添加了一个名为 `CurrentCategory` 的新属性。下一步是更新 `ProductController` 类，使 `List` 操作方法能够按类别筛选 `Product` 对象，并使用我们添加到视图模型中的新属性来指示已选中的类别。修改内容如代码清单 8-2 所示。

*代码清单 8-2\. 为 List 操作方法添加类别支持*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Models;

namespace SportsStore.WebUI.Controllers {
    public class ProductController : Controller {
        private IProductRepository repository;
        public int PageSize = 4;

        public ProductController(IProductRepository productRepository) {
            this.repository = productRepository;
        }

        public ViewResult List(string category, int page = 1) {

            ProductsListViewModel viewModel = new ProductsListViewModel {
                Products = repository.Products
                    .Where(p => category == null || p.Category == category)
                    .OrderBy(p => p.ProductID)
                    .Skip((page - 1) * PageSize)
                    .Take(PageSize),
                PagingInfo = new PagingInfo {
                    CurrentPage = page,
                    ItemsPerPage = PageSize,
                    TotalItems = repository.Products.Count()
                },
                CurrentCategory = category
            };
            return View(viewModel);
        }
    }
}
```

我们对操作方法做了三处修改。首先，添加了一个名为 `category` 的新参数。第二个修改是对 LINQ 查询的增强，它使用了这个 `category` 参数——如果 `category` 不为 `null`，则只选择那些 `Category` 属性匹配的 `Product` 对象。最后一处修改是设置我们添加到 `ProductsListViewModel` 类中的 `CurrentCategory` 属性的值。然而，这些修改导致 `PagingInfo.TotalItems` 的值计算不正确——我们稍后会修复这个问题。

**单元测试：更新现有单元测试**

我们修改了 `List` 操作方法的签名，这会导致一些现有的单元测试方法无法编译。为了解决这个问题，在与控制器相关的单元测试中，将 `null` 作为第一个参数传递给 `List` 方法。例如，在 `Can_Paginate` 测试中，单元测试的操作部分变为如下形式：

```
...
[TestMethod]
public void Can_Paginate() {

    // 准备
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
        new Product {ProductID = 4, Name = "P4"},
        new Product {ProductID = 5, Name = "P5"}
    }.AsQueryable());

    // 创建一个控制器，并将页面大小设为 3 项
    ProductController controller = new ProductController(mock.Object);
    controller.PageSize = 3;

    // 操作
    ProductsListViewModel result
        = (ProductsListViewModel)controller.List(null, 2).Model;

    // 断言
    Product[] prodArray = result.Products.ToArray();
    Assert.IsTrue(prodArray.Length == 2);
    Assert.AreEqual(prodArray[0].Name, "P4");
    Assert.AreEqual(prodArray[1].Name, "P5");
}
...
```

通过使用 `null`，我们接收到了控制器从仓库中获取的所有 `Product` 对象，这与我们添加新参数之前的情况相同。

即使只做了这些小的修改，我们也能开始看到筛选的效果。例如，假设你启动应用程序，并使用查询字符串选择一个类别，如下所示：

`http://localhost:61576/?category=Soccer`

你将只会看到 `Soccer` 类别中的产品，如图 8-1 所示。

![图片](img/9781430242369_Fig08-01.jpg)

*图 8-1\. 使用查询字符串按类别筛选*

**单元测试：类别筛选**

我们需要一个单元测试来正确测试类别筛选功能，以确保我们能够正确筛选，并且只接收指定类别中的产品。以下是该测试：

```
...
[TestMethod]
public void Can_Filter_Products() {

    // 准备
    // - 创建模拟仓库
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1", Category = "Cat1"},
        new Product {ProductID = 2, Name = "P2", Category = "Cat2"},
        new Product {ProductID = 3, Name = "P3", Category = "Cat1"},
        new Product {ProductID = 4, Name = "P4", Category = "Cat2"},
        new Product {ProductID = 5, Name = "P5", Category = "Cat3"}
    }.AsQueryable());

    // 准备 - 创建一个控制器，并将页面大小设为 3 项
    ProductController controller = new ProductController(mock.Object);
    controller.PageSize = 3;

    // 操作
    Product[] result = ((ProductsListViewModel)controller.List("Cat2", 1).Model)
        .Products.ToArray();

    // 断言
    Assert.AreEqual(result.Length, 2);
    Assert.IsTrue(result[0].Name == "P2" && result[0].Category == "Cat2");
    Assert.IsTrue(result[1].Name == "P4" && result[1].Category == "Cat2");
}
...
```

该测试创建了一个包含属于多个类别的 `Product` 对象的模拟仓库。通过 `Action` 方法请求一个特定类别，并检查结果，以确保结果是顺序正确的正确对象。



### 优化 URL 方案

没有人愿意看到或使用像 `/?category=Soccer` 这样丑陋的 URL。为了解决这个问题，我们将重新审视路由方案，创建一种更适合我们（以及我们的客户）的 URL 处理方式。为了实现新方案，请修改 `App_Start/RouteConfig.cs` 文件中的 `RegisterRoutes` 方法，使其与代码清单 8-3 一致，替换上一章中我们使用的方法内容。

*代码清单 8-3\. 新的 URL 方案*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Routing;

namespace SportsStore.WebUI {
    public class RouteConfig {
        public static void RegisterRoutes(RouteCollection routes) {

routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

routes.MapRoute(null,
"",
new {
controller = "Product", action = "List",
category = (string)null, page = 1
}
);

routes.MapRoute(null,
"Page{page}",
new { controller = "Product", action = "List", category = (string)null },
new { page = @"\d+" }
);

routes.MapRoute(null,
"{category}",
new { controller = "Product", action = "List", page = 1 }
);

routes.MapRoute(null,
"{category}/Page{page}",
new { controller = "Product", action = "List" },
new { page = @"\d+" }
);

routes.MapRoute(null, "{controller}/{action}");
        }
    }
}
```

![Image](img/square.jpg) **警告** 务必按照代码清单 8-3 中所示的顺序添加新路由。路由是按照定义的顺序应用的，如果改变顺序，将会产生一些奇怪的效果。

表 8-1 描述了这些路由所代表的 URL 方案。我们将在第 13 章 中详细解释路由系统。

![Image](img/tab_8_1.jpg)

MVC 使用 ASP.NET 路由系统来处理来自客户端的*传入*请求，但它也会生成符合我们 URL 方案的*传出* URL，以便嵌入到网页中。这样，我们就能确保应用程序中的所有 URL 保持一致。

![Image](img/square.jpg) **注意** 我们将在第 13 章 中展示如何对路由配置进行单元测试。

`Url.Action` 方法是生成传出链接最便捷的方式。在上一章中，我们在 `List.cshtml` 视图中使用了这个辅助方法来显示页面链接。现在，由于我们添加了对类别筛选的支持，需要回过头来将这些信息传递给辅助方法，如代码清单 8-4 所示。

*代码清单 8-4\. 向分页链接添加类别信息*

```
@model SportsStore.WebUI.Models.ProductsListViewModel

@{
    ViewBag.Title = "Products";    
}

@foreach (var p in Model.Products) {
    Html.RenderPartial("ProductSummary", p);
}

<div class="pager">
@Html.PageLinks(Model.PagingInfo, x => Url.Action("List",
new {page = x, category = Model.CurrentCategory}))
</div>
```

在此更改之前，我们为分页链接生成的链接是这样的：

`http://<myserver>:<port>/Page2`

如果用户点击这样的页面链接，他所应用的类别筛选将会丢失，并且会看到一个包含所有类别产品的页面。通过添加当前类别（我们从视图模型中获取），我们生成的 URL 变成了这样：

`http://<myserver>:<port>/Chess/Page2`

当用户点击此类链接时，当前类别将被传递给 `List` 操作方法，筛选条件得以保留。完成此更改后，您可以访问诸如 `/Chess` 或 `/Soccer` 之类的 URL，并会看到页面底部的页面链接正确地包含了类别信息。

### 构建类别导航菜单

我们需要为客户提供一种选择类别的方式。这意味着我们需要向他们展示可用类别的列表，并指示他们选择了哪个类别（如果有的话）。在构建应用程序的过程中，我们将在多个控制器中使用这个类别列表，因此我们需要一个自包含且可重用的组件。

ASP.NET MVC 框架具有*子操作*的概念，这对于创建可重用的导航控件等元素非常理想。子操作依赖于名为 `RenderAction` 的 HTML 辅助方法，该方法允许您将任意操作方法中的输出包含到当前视图中。在这种情况下，我们可以创建一个新的控制器（我们将其命名为 `NavController`），其中包含一个操作方法（此处为 `Menu`），用于渲染导航菜单，并将该方法的输出注入到布局中。

这种方法为我们提供了一个真正的控制器，它可以包含我们需要的任何应用程序逻辑，并且可以像其他任何控制器一样进行单元测试。这是一种在保留整体 MVC 框架方法的同时，创建应用程序较小片段的绝佳方式。



#### 创建导航控制器

在 `SportsStore.WebUI` 项目中右键点击 `Controllers` 文件夹，然后从弹出菜单中选择 `添加` → `控制器`。将新控制器的名称设置为 `NavController`，从 `模板` 菜单中选择 `空 MVC 控制器` 选项，然后点击 `添加` 来创建该类。

删除 Visual Studio 默认创建的 `Index` 方法，并添加代码清单 8-5 中所示的 `Menu` 操作方法。

*代码清单 8-5. Menu 操作方法*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace SportsStore.WebUI.Controllers {
    public class NavController : Controller {

        public string Menu() {
            return "Hello from NavController";
        }
    }
}
```

该方法返回一个静态消息字符串，但这足以让我们在将子操作集成到应用程序其余部分时开始工作。我们希望类别列表出现在所有页面上，因此我们将在布局中渲染子操作，而不是在特定视图中。编辑 `Views/Shared/_Layout.cshtml` 文件，使其调用 `RenderAction` 辅助方法，如代码清单 8-6 所示。

*代码清单 8-6. 在 Razor 布局中添加 `RenderAction` 调用*

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <link href="~/Content/Site.css" type="text/css" rel="stylesheet" />
</head>
<body>
    <div id="header">
        <div class="title">SPORTS STORE</div>
    </div>
    <div id="categories">
        @{ Html.RenderAction("Menu", "Nav"); }
    </div>
    <div id="content">
        @RenderBody()
    </div>
</body>
</html>
```

我们删除了在第 7 章中添加的占位文本，并将其替换为对 `RenderAction` 方法的调用。该方法的参数是我们想要调用的操作方法（`Menu`）和我们想要使用的控制器（`Nav`）。

![Image](img/square.jpg) **注意** `RenderAction` 方法会将其内容直接写入响应流，就像第 5 章中介绍的 `RenderPartial` 方法一样。这意味着该方法返回 `void`，因此不能与常规的 Razor `@` 标签一起使用。相反，我们必须将对方法的调用包含在 Razor 代码块中（并记得用分号结束语句）。如果你不喜欢这种代码块语法，可以使用 `Action` 方法作为替代。

如果你运行该应用程序，你会看到 `Menu` 操作方法的输出包含在每个页面中，如图 8-2 所示。

![Image](img/9781430242369_Fig08-02.jpg)

*图 8-2. 显示 `Menu` 操作方法的输出*

#### 生成类别列表

现在我们可以回到控制器并生成一组真实的类别。我们不想在控制器中生成类别 URL。我们将在视图中使用辅助方法来执行此操作。我们在 `Menu` 操作方法中需要做的就是创建类别列表，这在代码清单 8-7 中已完成。

*代码清单 8-7. 实现 `Menu` 方法*

```
using SportsStore.Domain.Abstract;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace SportsStore.WebUI.Controllers {
    public class NavController : Controller {
        private IProductRepository repository;

        public NavController(IProductRepository repo) {
            repository = repo;
        }

        public PartialViewResult Menu() {
            IEnumerable<string> categories = repository.Products
                .Select(x => x.Category)
                .Distinct()
                .OrderBy(x => x);

            return PartialView(categories);
        }
    }
}
```

我们的第一个更改是添加一个构造函数，该函数接受一个 `IProductRepository` 实现作为其参数——当控制器被实例化时，Ninject 将使用我们在上一章中设置的绑定来提供该实现。

我们的第二个更改是对 `Menu` 操作方法的修改，它现在使用 LINQ 查询从存储库中获取类别列表并将其传递给视图。请注意，由于我们在此控制器中使用的是分部视图，因此我们在操作方法中调用了 `PartialView` 方法，并且结果是 `PartialViewResult` 对象。

**单元测试：生成类别列表**

对我们生成类别列表能力的单元测试相对简单。我们的目标是创建一个按字母顺序排序且不包含重复项的列表。最简单的方法是提供一些*确实*包含重复类别且*未*排序的测试数据，将其传递给 `NavController`，并断言数据已被正确清理。以下是我们使用的单元测试：

```
...
[TestMethod]
public void Can_Create_Categories() {

    // 准备
    // - 创建模拟存储库
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1", Category = "Apples"},
        new Product {ProductID = 2, Name = "P2", Category = "Apples"},
        new Product {ProductID = 3, Name = "P3", Category = "Plums"},
        new Product {ProductID = 4, Name = "P4", Category = "Oranges"},
    }.AsQueryable());

    // 准备 - 创建控制器
    NavController target = new NavController(mock.Object);

    // 执行 - 获取类别集合
    string[] results = ((IEnumerable<string>)target.Menu().Model).ToArray();

    // 断言
    Assert.AreEqual(results.Length, 3);
    Assert.AreEqual(results[0], "Apples");
    Assert.AreEqual(results[1], "Oranges");
    Assert.AreEqual(results[2], "Plums");
}
...
```

我们创建了一个包含重复类别且类别未排序的模拟存储库实现。我们断言重复项已被移除，并且已强制按字母顺序排序。



#### 创建分部视图

由于导航列表只是整个页面的一部分，因此为 `Menu` 操作方法创建分部视图是合理的。在 `NavController` 类中右键单击 `Menu` 方法，然后从弹出菜单中选择 `添加视图`。

将视图名称保留为 `Menu`，勾选创建强类型视图的选项，并输入 `IEnumerable<string>` 作为模型类类型，如图 8-3 所示。

![图片](img/9781430242369_Fig08-03.jpg)

*图 8-3. 创建 Menu 分部视图*

勾选 `创建为分部视图` 选项，然后单击 `添加` 按钮创建视图。编辑视图内容，使其与清单 8-8 所示内容一致。

*清单 8-8. Menu 分部视图*

```
@model IEnumerable<string>

@Html.ActionLink("Home", "List", "Product")

@foreach (var link in Model) {
    @Html.RouteLink(link, new {
        controller = "Product",
        action = "List",
        category = link,
        page = 1
    })
}
```

我们添加了一个名为 `Home` 的链接，它将出现在类别列表的顶部，并将用户带回到所有产品列表的第一页，且不应用任何类别筛选。我们使用 `ActionLink` 辅助方法实现了这一点，该方法利用我们之前配置的路由信息生成一个 HTML 锚点元素。

然后，我们枚举了类别名称，并使用 `RouteLink` 方法为每个类别创建了链接。该方法与 `ActionLink` 类似，但它允许我们提供一组名称/值对，在根据路由配置生成 URL 时会考虑这些值。如果这些关于路由的讨论让你感到困惑，不必担心——我们将在第 13 章 中深入解释所有内容。

默认情况下，我们生成的链接看起来相当难看，因此我们定义了一些 CSS 来改善它们的外观。将清单 8-9 中显示的样式添加到 `SportsStore.WebUI` 项目中 `/Content/Site.css` 文件的末尾。

*清单 8-9. 类别链接的 CSS*

```
...
DIV#categories A
{
    font: bold 1.1em "Arial Narrow","Franklin Gothic Medium",Arial; display: block;
    text-decoration: none; padding: .6em; color: Black;
    border-bottom: 1px solid silver;
}
DIV#categories A.selected { background-color: #666; color: White; }
DIV#categories A:hover { background-color: #CCC; }
DIV#categories A.selected:hover { background-color: #666; }
...
```

运行应用程序即可看到类别链接，如图 8-4 所示。如果单击某个类别，项目列表将更新，仅显示所选类别中的项目。

![图片](img/9781430242369_Fig08-04.jpg)

*图 8-4. 类别链接*

#### 高亮显示当前类别

目前，我们没有向用户指示他们正在查看哪个类别。用户或许可以从列表中的项目推断出来，但我们更倾向于提供一些明确的视觉反馈。

我们可以通过创建一个包含类别列表和所选类别的视图模型来实现这一点，事实上，这通常正是我们采用的做法。但为了多样化，我们将使用第 2 章 中介绍的视图包功能。该功能允许我们在不使用视图模型的情况下将数据从控制器传递到视图。清单 8-10 展示了 `Nav` 控制器中 `Menu` 操作方法的更改。

*清单 8-10. 使用视图包功能*

```
using SportsStore.Domain.Abstract;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace SportsStore.WebUI.Controllers {
    public class NavController : Controller {
        private IProductRepository repository;

        public NavController(IProductRepository repo) {
            repository = repo;
        }

        public PartialViewResult Menu(string category = null) {

            ViewBag.SelectedCategory = category;

            IEnumerable<string> categories = repository.Products
                                            .Select(x => x.Category)
                                            .Distinct()
                                            .OrderBy(x => x);

            return PartialView(categories);
        }
    }
}
```

我们为 `Menu` 操作方法添加了一个名为 `category` 的参数。该参数的值将由路由配置自动提供。在方法体内，我们在 `ViewBag` 对象中动态创建了一个 `SelectedCategory` 属性，并将其值设置为类别参数的值。正如我们在第 2 章 中解释的，`ViewBag` 是一个动态对象，我们只需为其设置值即可创建新属性。

**单元测试：报告所选类别**

我们可以通过读取单元测试中 `ViewBag` 属性的值（可通过 `ViewResult` 类获取）来测试 `Menu` 操作方法是否正确添加了所选类别的详细信息。以下是测试代码：

```
...
[TestMethod]
public void Indicates_Selected_Category() {

    // 准备
    // - 创建模拟仓库
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1", Category = "Apples"},
        new Product {ProductID = 4, Name = "P2", Category = "Oranges"},
    }.AsQueryable());

    // 准备 - 创建控制器
    NavController target = new NavController(mock.Object);

    // 准备 - 定义要选择的类别
    string categoryToSelect = "Apples";

    // 操作
    string result = target.Menu(categoryToSelect).ViewBag.SelectedCategory;

    // 断言
    Assert.AreEqual(categoryToSelect, result);
}
...
```

请注意，我们不需要对 `ViewBag` 中的属性值进行类型转换。这是优先使用 `ViewBag` 对象而非 `ViewData` 的优势之一。

既然我们提供了关于所选类别的信息，就可以更新视图以利用这一点，并为表示所选类别的 HTML 锚点元素添加一个 CSS 类。清单 8-11 展示了 `Menu.cshtml` 分部视图的更改。

*清单 8-11. 高亮显示所选类别*

```
@model IEnumerable<string>

@Html.ActionLink("Home", "List", "Product")

@foreach (var link in Model) {
    @Html.RouteLink(link, new {
        controller = "Product",
        action = "List",
        category = link,
        page = 1
    },
    new {
        @class = link == ViewBag.SelectedCategory ? "selected" : null
    })
}
```



我们利用了一个重载版本的`RouteLink`方法，该方法允许我们提供一个对象，其属性将作为特性添加到 HTML 锚点元素中。在这种情况下，代表当前选中类别的链接被赋予了`selected` CSS 类。

![Image](img/square.jpg) **注意**：请注意，我们在传递给`RouteLink`辅助方法的新参数的匿名对象中使用了`@class`。这不是 Razor 标签。我们使用的是标准 C#语言特性，以避免 HTML 关键字`class`（用于为元素分配 CSS 样式）与 C#中相同单词的用法（用于表示.NET 类）之间的冲突。`@`字符允许我们使用 C#保留关键字而不会混淆编译器。如果我们直接调用参数`class`（不带`@`），编译器会假定我们正在定义一个新的 C#类型。当我们使用`@`字符时，编译器知道我们想要在匿名类型中创建一个*名为*`class`的参数，从而得到我们所需的结果。

运行应用程序会显示类别高亮的效果，您也可以在图 8-5 中看到。

![Image](img/9781430242369_Fig08-05.jpg)

*图 8-5. 高亮显示选中的类别*

##### 修正页面计数

我们需要修正页面链接，使其在选中某个类别时能正常工作。目前，页面链接的数量由仓库中产品的总数决定，而不是所选类别中的产品数量。这意味着客户可以点击`Chess`类别的第 2 页链接，最终却看到一个空白页面，因为没有足够的国际象棋产品来填满第二页。您可以在图 8-6 中看到这种情况。

![Image](img/9781430242369_Fig08-06.jpg)

*图 8-6. 选中类别时显示错误的页面链接*

我们可以通过更新`ProductController`中的`List`操作方法来解决这个问题，使分页信息考虑类别因素。您可以在清单 8-12 中看到所需的更改。

*清单 8-12. 创建类别感知的分页数据*

```
...
public ViewResult List(string category, int page = 1) {

    ProductsListViewModel viewModel = new ProductsListViewModel {
        Products = repository.Products
            .Where(p => category == null || p.Category == category)
            .OrderBy(p => p.ProductID)
            .Skip((page - 1) * PageSize)
            .Take(PageSize),
        PagingInfo = new PagingInfo {
            CurrentPage = page,
            ItemsPerPage = PageSize,
            TotalItems = category == null ?
                repository.Products.Count() :
                repository.Products.Where(e => e.Category == category).Count()
        },
        CurrentCategory = category
    };
    return View(viewModel);
}
...
```

如果选中了一个类别，我们返回该类别中的项目数量；如果没有，则返回产品总数。

**单元测试：特定类别的产品计数**

测试我们能否为不同类别生成当前产品计数非常简单——我们创建一个模拟仓库，其中包含一系列类别的已知数据，然后依次调用请求每个类别的`List`操作方法。以下是单元测试：

```
...
[TestMethod]
public void Generate_Category_Specific_Product_Count() {
    // Arrange
    // - create the mock repository
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1", Category = "Cat1"},
        new Product {ProductID = 2, Name = "P2", Category = "Cat2"},
        new Product {ProductID = 3, Name = "P3", Category = "Cat1"},
        new Product {ProductID = 4, Name = "P4", Category = "Cat2"},
        new Product {ProductID = 5, Name = "P5", Category = "Cat3"}
    }.AsQueryable());

    // Arrange - create a controller and make the page size 3 items
    ProductController target = new ProductController(mock.Object);
    target.PageSize = 3;

    // Action - test the product counts for different categories
    int res1 = ((ProductsListViewModel)target
        .List("Cat1").Model).PagingInfo.TotalItems;
    int res2 = ((ProductsListViewModel)target
        .List("Cat2").Model).PagingInfo.TotalItems;
    int res3 = ((ProductsListViewModel)target
        .List("Cat3").Model).PagingInfo.TotalItems;
    int resAll = ((ProductsListViewModel)target
        .List(null).Model).PagingInfo.TotalItems;

    // Assert
    Assert.AreEqual(res1, 2);
    Assert.AreEqual(res2, 2);
    Assert.AreEqual(res3, 1);
    Assert.AreEqual(resAll, 5);
}
...
```

请注意，我们还调用了不指定类别的`List`方法，以确保也能获得正确的总计数。

现在，当我们查看某个类别时，页面底部的链接会正确反映该类别中的产品数量，如图 8-7 所示。

![Image](img/9781430242369_Fig08-07.jpg)

*图 8-7. 显示特定类别的页面计数*

### 构建购物车

我们的应用程序进展顺利，但在实现购物车之前，我们无法销售任何产品。在本节中，我们将创建如图 8-8 所示的购物车体验。这对于任何曾在网上购物的人来说都很熟悉。

![Image](img/9781430242369_Fig08-08.jpg)

*图 8-8. 基本的购物车流程*

一个`Add to cart`按钮将显示在我们目录中每个产品的旁边。点击此按钮将显示客户迄今为止所选产品的摘要，包括总成本。此时，用户可以点击`Continue shopping`按钮返回产品目录，或点击`Checkout now`按钮完成订单并结束购物会话。



#### 定义购物车实体

购物车是我们应用程序业务领域的一部分，因此通过在领域模型中创建一个实体来表示购物车是合理的。在 `SportsStore.Domain` 项目的 `Entities` 文件夹中添加一个名为 `Cart` 的类文件，并定义代码清单 8-13 中所示的类。

*代码清单 8-13\. Cart 和 CartLine 类*

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace SportsStore.Domain.Entities {

    public class Cart {
        private List<CartLine> lineCollection = new List<CartLine>();

        public void AddItem(Product product, int quantity) {
            CartLine line = lineCollection
                .Where(p => p.Product.ProductID == product.ProductID)
                .FirstOrDefault();

            if (line == null) {
                lineCollection.Add(new CartLine { Product = product,
                    Quantity = quantity });
            } else {
                line.Quantity += quantity;
            }
        }

        public void RemoveLine(Product product) {
            lineCollection.RemoveAll(l => l.Product.ProductID == product.ProductID);
        }

        public decimal ComputeTotalValue() {
            return lineCollection.Sum(e => e.Product.Price * e.Quantity);

        }
        public void Clear() {
            lineCollection.Clear();
        }

        public IEnumerable<CartLine> Lines {
            get { return lineCollection; }
        }
    }

    public class CartLine {
        public Product Product { get; set; }
        public int Quantity { get; set; }
    }
}
```

`Cart` 类使用在同一文件中定义的 `CartLine` 来表示客户选择的商品以及用户想要购买的数量。我们定义了以下方法：向购物车添加商品、从购物车中移除之前添加的商品、计算购物车中商品的总价，以及通过移除所有选择来重置购物车。我们还提供了一个属性，允许通过 `IEnumerable<CartLine>` 访问购物车的内容。这些都是非常直接的内容，借助一点 LINQ 即可在 C# 中轻松实现。

**单元测试：测试购物车**

`Cart` 类相对简单，但它具有一系列重要的行为，我们必须确保这些行为正常工作。功能不佳的购物车会破坏整个 SportsStore 应用程序。我们将这些功能分解并逐一测试。我们在 `SportsStore.UnitTests` 项目中创建了一个名为 `CartTests.cs` 的新单元测试文件来包含这些测试。

第一个行为与向购物车添加商品有关。如果某个给定的 `Product` 是首次添加到购物车，我们希望添加一个新的 `CartLine`。以下是测试代码，包括单元测试类的定义：

```
using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using SportsStore.Domain.Entities;
using System.Linq;

namespace SportsStore.UnitTests {
    [TestClass]
    public class CartTests {

        [TestMethod]
        public void Can_Add_New_Lines() {

            // 准备 - 创建一些测试商品
            Product p1 = new Product { ProductID = 1, Name = "P1" };
            Product p2 = new Product { ProductID = 2, Name = "P2" };

            // 准备 - 创建一个新的购物车
            Cart target = new Cart();

            // 操作
            target.AddItem(p1, 1);
            target.AddItem(p2, 1);
            CartLine[] results = target.Lines.ToArray();

            // 断言
            Assert.AreEqual(results.Length, 2);
            Assert.AreEqual(results[0].Product, p1);
            Assert.AreEqual(results[1].Product, p2);
        }

    }
}
```

然而，如果客户已经将某个 `Product` 添加到购物车，我们希望增加对应 `CartLine` 的数量，而不是创建一个新的。以下是测试代码：

```
..
[TestMethod]
public void Can_Add_Quantity_For_Existing_Lines() {

    // 准备 - 创建一些测试商品
    Product p1 = new Product { ProductID = 1, Name = "P1" };
    Product p2 = new Product { ProductID = 2, Name = "P2" };

    // 准备 - 创建一个新的购物车
    Cart target = new Cart();

    // 操作
    target.AddItem(p1, 1);
    target.AddItem(p2, 1);
    target.AddItem(p1, 10);
    CartLine[] results = target.Lines.OrderBy(c => c.Product.ProductID).ToArray();

    // 断言
    Assert.AreEqual(results.Length, 2);
    Assert.AreEqual(results[0].Quantity, 11);
    Assert.AreEqual(results[1].Quantity, 1);
}
...
```

我们还需要检查用户是否可以改变主意并从购物车中移除商品。此功能由 `RemoveLine` 方法实现。以下是测试代码：

```
...
[TestMethod]
public void Can_Remove_Line() {

    // 准备 - 创建一些测试商品
    Product p1 = new Product { ProductID = 1, Name = "P1" };
    Product p2 = new Product { ProductID = 2, Name = "P2" };
    Product p3 = new Product { ProductID = 3, Name = "P3" };

    // 准备 - 创建一个新的购物车
    Cart target = new Cart();
    // 准备 - 向购物车添加一些商品
    target.AddItem(p1, 1);
    target.AddItem(p2, 3);
    target.AddItem(p3, 5);
    target.AddItem(p2, 1);

    // 操作
    target.RemoveLine(p2);

    // 断言
    Assert.AreEqual(target.Lines.Where(c => c.Product == p2).Count(), 0);
    Assert.AreEqual(target.Lines.Count(), 2);
}
...
```

接下来要测试的行为是计算购物车中商品总价的能力。以下是此行为的测试代码：

```
...
[TestMethod]
public void Calculate_Cart_Total() {

    // 准备 - 创建一些测试商品
    Product p1 = new Product { ProductID = 1, Name = "P1", Price = 100M};
    Product p2 = new Product { ProductID = 2, Name = "P2" , Price = 50M};

    // 准备 - 创建一个新的购物车
    Cart target = new Cart();

    // 操作
    target.AddItem(p1, 1);
    target.AddItem(p2, 1);
    target.AddItem(p1, 3);
    decimal result = target.ComputeTotalValue();

    // 断言
    Assert.AreEqual(result, 450M);
}
...
```

最后一个测试非常简单。我们想要确保在重置购物车时，其内容被正确移除。以下是测试代码：

```
...
[TestMethod]
public void Can_Clear_Contents() {

    // 准备 - 创建一些测试商品
    Product p1 = new Product { ProductID = 1, Name = "P1", Price = 100M };
    Product p2 = new Product { ProductID = 2, Name = "P2", Price = 50M };

    // 准备 - 创建一个新的购物车
    Cart target = new Cart();

    // 准备 - 添加一些商品
    target.AddItem(p1, 1);
    target.AddItem(p2, 1);

    // 操作 - 重置购物车
    target.Clear();

    // 断言
    Assert.AreEqual(target.Lines.Count(), 0);
}
...
```

有时，就像本例一样，测试某个类型功能所需的代码比该类型本身要长得多、复杂得多。不要让这阻碍你编写单元测试。简单类中的缺陷，尤其是像 `Cart` 这样在应用程序中扮演重要角色的类，可能会产生巨大的影响。



#### 添加“加入购物车”按钮

我们需要编辑 `Views/Shared/ProductSummary.cshtml` 分部视图，为产品列表添加按钮。具体更改如代码清单 8-14 所示。

*代码清单 8-14. 向产品摘要分部视图添加按钮*

```
@model SportsStore.Domain.Entities.Product

<div class="item">
    <h3>@Model.Name</h3>
    @Model.Description

    @using(Html.BeginForm("AddToCart", "Cart")) {
        @Html.HiddenFor(x => x.ProductID)
        @Html.Hidden("returnUrl", Request.Url.PathAndQuery)
        <input type="submit" value="+ 加入购物车" />
    }

    <h4>@Model.Price.ToString("c")</h4>
</div>
```

我们添加了一个 Razor 代码块，为列表中的每个产品创建了一个小型 HTML 表单。提交此表单时，它将调用 `Cart` 控制器中的 `AddToCart` 操作方法（我们稍后将实现此方法）。

![Image](img/square.jpg) **注意：** 默认情况下，`BeginForm` 辅助方法会创建一个使用 HTTP `POST` 方法的表单。你可以将其更改为使用 `GET` 方法，但应谨慎考虑。HTTP 规范要求 `GET` 请求必须是*幂等的*，这意味着它们不能引起更改，而将产品添加到购物车显然是一种更改。我们将在第 14 章中进一步讨论此主题，包括解释如果忽略 `GET` 请求的幂等性要求可能导致的后果。

我们希望保持这些按钮的样式与应用程序其余部分一致，因此将代码清单 8-15 中所示的 CSS 添加到 `Content/Site.css` 文件的末尾。

*代码清单 8-15. 设置按钮样式*

```
...
FORM { margin: 0; padding: 0; }
DIV.item FORM { float:right; }
DIV.item INPUT {
    color:White; background-color: #333; border: 1px solid black; cursor:pointer;
}
...
```

**在页面中创建多个 HTML 表单**

在每个产品列表中使用 `Html.BeginForm` 辅助方法意味着每个“加入购物车”按钮都在其独立的 HTML `form` 元素中呈现。如果你一直使用 ASP.NET Web Forms 进行开发，可能会对此感到惊讶，因为 Web Forms 限制每个页面只能有一个表单。ASP.NET MVC 不限制每页的表单数量，你可以根据需要创建任意多个。

从技术上讲，我们并非必须为每个按钮创建一个表单。然而，由于每个表单都会回发到同一个控制器方法，但带有不同的参数值集，因此这是一种处理按钮点击的简洁方法。

#### 实现购物车控制器

我们需要创建一个控制器来处理“加入购物车”按钮的点击。创建一个名为 `CartController` 的新控制器，并编辑其内容，使其与代码清单 8-16 一致。

*代码清单 8-16. 创建购物车控制器*

```
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace SportsStore.WebUI.Controllers {

    public class CartController : Controller {
        private IProductRepository repository;

        public CartController(IProductRepository repo) {
            repository = repo;
        }

        public RedirectToRouteResult AddToCart(int productId, string returnUrl) {
            Product product = repository.Products
                .FirstOrDefault(p => p.ProductID == productId);

            if (product != null) {
                GetCart().AddItem(product, 1);
            }
            return RedirectToAction("Index", new { returnUrl });
        }

        public RedirectToRouteResult RemoveFromCart(int productId, string returnUrl) {
            Product product = repository.Products
                .FirstOrDefault(p => p.ProductID == productId);

            if (product != null) {
                GetCart().RemoveLine(product);
            }
            return RedirectToAction("Index", new { returnUrl });
        }

        private Cart GetCart() {

            Cart cart = (Cart)Session["Cart"];
            if (cart == null) {
                cart = new Cart();
                Session["Cart"] = cart;
            }
            return cart;
        }
    }
}
```

关于此控制器，有几点需要注意。首先，我们使用 ASP.NET 会话状态功能来存储和检索 `Cart` 对象。这就是 `GetCart` 方法的目的。ASP.NET 有一个很好的会话功能，它使用 Cookie 或 URL 重写将来自同一用户的请求关联起来，形成一个单一的浏览会话。一个相关的功能是会话状态，它允许我们将数据与会话关联起来。这非常适合我们的 `Cart` 类。我们希望每个用户都有自己的购物车，并且希望购物车在请求之间保持持久性。与会话关联的数据在会话过期时（通常是因为用户有一段时间没有发出请求）会被删除，这意味着我们不需要管理 `Cart` 对象的存储或生命周期。要将对象添加到会话状态，我们在 `Session` 对象上设置一个键的值，如下所示：

```
...
Session["Cart"] = cart;
...
```

要再次检索对象，我们只需读取相同的键，如下所示：

```
...
Cart cart = (Cart)Session["Cart"];
...
```

![Image](img/square.jpg) **提示：** 默认情况下，会话状态对象存储在 ASP.NET 服务器的内存中，但你可以配置一系列不同的存储方法，包括使用 SQL 数据库。

对于 `AddToCart` 和 `RemoveFromCart` 方法，我们使用的参数名称与我们在 `ProductSummary.cshtml` 视图中创建的 HTML 表单中的 `input` 元素相匹配。这使得 MVC 框架能够将传入的表单 `POST` 变量与这些参数关联起来，意味着我们无需自行处理表单。



#### 显示购物车内容

关于 `Cart` 控制器，最后需要注意的一点是，`AddToCart` 和 `RemoveFromCart` 方法都调用了 `RedirectToAction` 方法。这会产生向客户端浏览器发送 HTTP 重定向指令的效果，要求浏览器请求一个新的 URL。在本例中，我们要求浏览器请求一个 URL，该 URL 将调用 `Cart` 控制器的 `Index` 操作方法。

我们将实现 `Index` 方法，并用它来显示 `Cart` 的内容。如果你回顾一下图 8-8，就会看到当用户点击 `Add to cart` 按钮时，这就是我们的工作流程。

我们需要向显示购物车内容的视图传递两条信息：`Cart` 对象和用户点击 `Continue shopping` 按钮时要显示的 URL。为此，我们将创建一个简单的视图模型类。在 `SportsStore.WebUI` 项目的 `Models` 文件夹中创建一个名为 `CartIndexViewModel` 的新类。该类的内容如代码清单 8-17 所示。

*代码清单 8-17\. CartIndexViewModel 类*

```
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Models {
    public class CartIndexViewModel {
        public Cart Cart { get; set; }
        public string ReturnUrl { get; set; }
    }
}
```

现在我们有了视图模型，就可以在 `Cart` 控制器类中实现 `Index` 操作方法，如代码清单 8-18 所示。

*代码清单 8-18\. Index 操作方法*

```
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace SportsStore.WebUI.Controllers {

    public class CartController : Controller {
        private IProductRepository repository;

        public CartController(IProductRepository repo) {
            repository = repo;
        }

        public ViewResult Index(string returnUrl) {
            return View(new CartIndexViewModel {
                Cart = GetCart(),
                ReturnUrl = returnUrl
            });
        }

        // ...为简洁起见，省略了其他操作方法...
    }

}
```

显示购物车内容的最后一步是创建新视图。右键单击 `Index` 方法，从弹出菜单中选择 `Add View`。将视图名称设置为 `Index`，勾选创建强类型视图的选项，并选择 `CartIndexViewModel` 作为模型类，如图 8-9 所示。

![Image](img/9781430242369_Fig08-09.jpg)

*图 8-9\. 添加 Index 视图*

我们希望购物车内容的显示方式与应用程序其他页面保持一致，因此请确保勾选使用布局的选项，并保持文本框为空，以便使用默认的 `_Layout.cshtml` 文件。点击 `Add` 创建视图，并编辑其内容，使其与代码清单 8-19 一致。

*代码清单 8-19\. Index 视图*

```
@model SportsStore.WebUI.Models.CartIndexViewModel

@{
    ViewBag.Title = "Sports Store: Your Cart";
}

<h2>Your cart</h2>
<table width="90%" align="center">
    <thead><tr>
        <th align="center">Quantity</th>
        <th align="left">Item</th>
        <th align="right">Price</th>
        <th align="right">Subtotal</th>
    </tr></thead>
    <tbody>
        @foreach(var line in Model.Cart.Lines) {
            <tr>
                <td align="center">@line.Quantity</td>
                <td align="left">@line.Product.Name</td>
                <td align="right">@line.Product.Price.ToString("c")</td>
                <td align="right">@((line.Quantity
                    * line.Product.Price).ToString("c"))</td>
            </tr>
        }
    </tbody>
    <tfoot><tr>
        <td colspan="3" align="right">Total:</td>
        <td align="right">
            @Model.Cart.ComputeTotalValue().ToString("c")
        </td>
    </tr></tfoot>
</table>
<p align="center" class="actionButtons">
    <a href="@Model.ReturnUrl">Continue shopping</a>
</p>
```

这个视图看起来比实际复杂。它只是枚举购物车中的行，并为每一行向 HTML 表格添加一行，同时显示每行总价和购物车总价。最后一步是添加一些额外的 CSS。将代码清单 8-20 中显示的样式添加到 `Site.css` 文件中。

*代码清单 8-20\. 用于显示购物车内容的 CSS*

```
...
H2 { margin-top: 0.3em }
TFOOT TD { border-top: 1px dotted gray; font-weight: bold; }
.actionButtons A, INPUT.actionButtons {
    font: .8em Arial; color: White; margin: .5em;
    text-decoration: none; padding: .15em 1.5em .2em 1.5em;
    background-color: #353535; border: 1px solid black;
}
...
```

现在，购物车的基本功能已经就绪。首先，产品列表会附带一个“添加到购物车”按钮，如图 8-10 所示。

![Image](img/9781430242369_Fig08-10.jpg)

*图 8-10\. “添加到购物车”按钮*

其次，当我们点击 `Add to cart button` 时，相应的产品会被添加到购物车中，并显示购物车摘要，如图 8-11 所示。我们可以点击 `Continue shopping` 按钮，返回到之前的产品页面——整个过程非常流畅和优雅。

![Image](img/9781430242369_Fig08-11.jpg)

*图 8-11\. 显示购物车内容*

### 本章小结

在本章中，我们开始充实 SportsStore 应用程序面向客户的部分。我们提供了用户按类别导航的方式，并搭建了将商品添加到购物车的基本框架。我们还有更多工作要做，将在下一章继续。

## 第 9 章

![Image](img/3squ.jpg)

## SportsStore：完成购物车功能

在本章中，我们将继续构建 SportsStore 示例应用程序。在上一章中，我们添加了对购物车的基本支持，现在我们将改进并完善该功能。

### 使用模型绑定

MVC 框架使用一个称为*模型绑定*的系统，从 HTTP 请求创建 C# 对象，以便将它们作为参数值传递给操作方法。例如，这就是 MVC 处理表单的方式。框架会查看目标操作方法的参数，并使用*模型绑定器*获取表单输入元素的值，并将其转换为同名参数的类型。

模型绑定器可以从请求中可用的任何信息创建 C# 类型。这是 MVC 框架的核心特性之一。我们将创建一个自定义模型绑定器来改进我们的 `CartController` 类。

我们喜欢在 `Cart` 控制器中使用会话状态功能来存储和管理 `Cart` 对象，但我们不喜欢必须采用的方式。这与我们基于操作方法参数的应用程序模型的其他部分不符。除非我们模拟基类的 `Session` 参数，否则无法正确地对 `CartController` 类进行单元测试，这意味着要模拟 `Controller` 类以及一大堆我们宁愿不处理的其他东西。

为了解决这个问题，我们将创建一个自定义模型绑定器，用于获取会话数据中包含的 `Cart` 对象。然后，MVC 框架将能够创建 `Cart` 对象，并将它们作为参数传递给 `CartController` 类中的操作方法。模型绑定功能非常强大且灵活。我们将在第 22 章 中更深入地探讨此功能，但这里是一个很好的入门示例。



#### 创建自定义模型绑定器

我们通过实现 `IModelBinder` 接口来创建自定义模型绑定器。在 `SportsStore.WebUI` 项目中新建一个名为 `Binders` 的文件夹，并在该文件夹中创建 `CartModelBinder` 类。清单 清单 9-1 展示了 `CartModelBinder` 类的定义。

*清单 9-1\. CartModelBinder 类*

```
using System;
using System.Web.Mvc;
using SportsStore.Domain.Entities;

namespace SportsStore.WebUI.Binders {

    public class CartModelBinder : IModelBinder {
        private const string sessionKey = "Cart";

        public object BindModel(ControllerContext controllerContext,
            ModelBindingContext bindingContext) {

            // 从会话中获取 Cart
            Cart cart = (Cart)controllerContext.HttpContext.Session[sessionKey];
            // 如果会话数据中没有 Cart，则创建一个
            if (cart == null) {
                cart = new Cart();
                controllerContext.HttpContext.Session[sessionKey] = cart;
            }
            // 返回 cart
            return cart;
        }
    }
}
```

`IModelBinder` 接口定义了一个方法：`BindModel`。提供这两个参数是为了能够创建领域模型对象。`ControllerContext` 提供了对控制器类所拥有的所有信息的访问，包括来自客户端的请求细节。`ModelBindingContext` 则提供了关于你被要求构建的模型对象的信息，以及一些简化绑定过程的工具。我们将在第 22 章中再次讨论这个类。

就我们的目的而言，`ControllerContext` 类是我们感兴趣的。它有一个 `HttpContext` 属性，该属性又有一个 `Session` 属性，允许我们获取和设置会话数据。我们通过从会话数据中读取一个键值来获取 `Cart`，如果会话中不存在，则创建一个 `Cart`。

我们需要告诉 MVC 框架，它可以使用我们的 `CartModelBinder` 类来创建 `Cart` 的实例。我们在 `Global.asax` 的 `Application_Start` 方法中完成此操作，如清单 清单 9-2 所示。

*清单 9-2\. 注册 CartModelBinder 类*

```
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Binders;
using SportsStore.WebUI.Infrastructure;
using System.Web.Http;
using System.Web.Mvc;
using System.Web.Optimization;
using System.Web.Routing;

namespace SportsStore.WebUI {

    public class MvcApplication : System.Web.HttpApplication {
        protected void Application_Start() {
            AreaRegistration.RegisterAllAreas();

            WebApiConfig.Register(GlobalConfiguration.Configuration);
            FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
            RouteConfig.RegisterRoutes(RouteTable.Routes);
            BundleConfig.RegisterBundles(BundleTable.Bundles);

            ControllerBuilder.Current
                .SetControllerFactory(new NinjectControllerFactory());
            ModelBinders.Binders.Add(typeof(Cart), new CartModelBinder());
        }
    }
}
```

现在我们可以更新 `CartController` 类，移除 `GetCart` 方法，并依赖我们的模型绑定器，MVC 框架会自动应用它。清单 清单 9-3 展示了这些更改。

*清单 9-3\. 在 CartController 中依赖模型绑定器*

```
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace SportsStore.WebUI.Controllers {

    public class CartController : Controller {
        private IProductRepository repository;

        public CartController(IProductRepository repo) {
            repository = repo;
        }

        public ViewResult Index(Cart cart, string returnUrl) {
            return View(new CartIndexViewModel {
                Cart = cart,
                ReturnUrl = returnUrl
            });
        }

        public RedirectToRouteResult AddToCart(Cart cart, int productId,
                string returnUrl) {
            Product product = repository.Products
                .FirstOrDefault(p => p.ProductID == productId);

            if (product != null) {
                cart.AddItem(product, 1);
            }
            return RedirectToAction("Index", new { returnUrl });
        }

        public RedirectToRouteResult RemoveFromCart(Cart cart, int productId,
                string returnUrl) {
            Product product = repository.Products
                .FirstOrDefault(p => p.ProductID == productId);

            if (product != null) {
                cart.RemoveLine(product);
            }
            return RedirectToAction("Index", new { returnUrl });
        }
    }
}
```

我们已经移除了 `GetCart` 方法，并为每个操作方法添加了一个 `Cart` 参数。当 MVC 框架收到一个需要调用（例如）`AddToCart` 方法的请求时，它首先会查看该操作方法的参数。它会检查可用的绑定器列表，并尝试找到一个能够创建每个参数类型实例的绑定器。我们的自定义绑定器被要求创建一个 `Cart` 对象，它通过与会话状态功能协作来完成此操作。通过我们的绑定器和默认绑定器，MVC 框架能够创建调用操作方法所需的一组参数，从而允许我们重构控制器，使其在收到请求时无需了解 `Cart` 对象是如何创建的。

像这样使用自定义模型绑定器有几个好处。首先，我们将用于创建 `Cart` 的逻辑与控制器逻辑分离开来，这允许我们更改存储 `Cart` 对象的方式，而无需更改控制器。第二个好处是，任何处理 `Cart` 对象的控制器类都可以简单地将它们声明为操作方法参数，并利用自定义模型绑定器。第三个好处，也是我们认为最重要的一个，是现在我们可以对 `Cart` 控制器进行单元测试，而无需模拟大量的 ASP.NET 基础结构。

**单元测试：CART 控制器**

我们可以通过创建 `Cart` 对象并将其传递给操作方法，来对 `CartController` 类进行单元测试。我们想要测试该控制器的三个方面：

- `AddToCart` 方法应将所选产品添加到客户的购物车中。
- 将产品添加到购物车后，应重定向到 `Index` 视图。
- 用户可用来返回目录的 URL 应正确传递给 `Index` 操作方法。

以下是我们添加到 `SportsStore.UnitTests` 项目的 `CartTests.cs` 文件中的单元测试：

```
using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using SportsStore.Domain.Entities;
using System.Linq;
using Moq;
using SportsStore.Domain.Abstract;
using SportsStore.WebUI.Controllers;
using System.Web.Mvc;
using SportsStore.WebUI.Models;

namespace SportsStore.UnitTests {
    [TestClass]
    public class CartTests {

        //...为简洁起见，省略了现有的测试方法...

        [TestMethod]
        public void Can_Add_To_Cart() {

            // 准备 - 创建模拟仓储
            Mock<IProductRepository> mock = new Mock<IProductRepository>();
            mock.Setup(m => m.Products).Returns(new Product[] {
                new Product {ProductID = 1, Name = "P1", Category = "Apples"},
            }.AsQueryable());

            // 准备 - 创建一个 Cart
            Cart cart = new Cart();

            // 准备 - 创建控制器
            CartController target = new CartController(mock.Object);
```



```csharp
// 操作 - 将商品添加到购物车
target.AddToCart(cart, 1, null);

// 断言
Assert.AreEqual(cart.Lines.Count(), 1);
Assert.AreEqual(cart.Lines.ToArray()[0].Product.ProductID, 1);
}

[TestMethod]
public void Adding_Product_To_Cart_Goes_To_Cart_Screen() {
    // 安排 - 创建模拟仓库
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1", Category = "Apples"},
    }.AsQueryable());

    // 安排 - 创建购物车
    Cart cart = new Cart();

    // 安排 - 创建控制器
    CartController target = new CartController(mock.Object);

    // 操作 - 将商品添加到购物车
    RedirectToRouteResult result = target.AddToCart(cart, 2, "myUrl");

    // 断言
    Assert.AreEqual(result.RouteValues["action"], "Index");
    Assert.AreEqual(result.RouteValues["returnUrl"], "myUrl");
}

[TestMethod]
public void Can_View_Cart_Contents() {
    // 安排 - 创建购物车
    Cart cart = new Cart();

    // 安排 - 创建控制器
    CartController target = new CartController(null);

    // 操作 - 调用 Index 操作方法
    CartIndexViewModel result
        = (CartIndexViewModel)target.Index(cart, "myUrl").ViewData.Model;

    // 断言
    Assert.AreSame(result.Cart, cart);
    Assert.AreEqual(result.ReturnUrl, "myUrl");
}
```

### 完成购物车功能

现在我们已经引入了自定义模型绑定器，是时候通过添加两个新功能来完成购物车功能了。第一个功能将允许顾客从购物车中移除商品。第二个功能将在页面顶部显示购物车摘要。

#### 从购物车中移除商品

我们已经在控制器中定义并测试了 `RemoveFromCart` 操作方法，因此让顾客移除商品只需在视图中公开此方法即可。我们将通过在购物车摘要的每一行中添加一个“移除”按钮来实现这一点。对 `Views/Cart/Index.cshtml` 的修改如清单 9-4 所示。

*清单 9-4\. 引入移除按钮*

```html
...
<tbody>
    @foreach(var line in Model.Cart.Lines) {
        <tr>
            <td align="center">@line.Quantity</td>
            <td align="left">@line.Product.Name</td>
            <td align="right">@line.Product.Price.ToString("c")</td>
            <td align="right">@((line.Quantity
                * line.Product.Price).ToString("c"))</td>
            <td>
                @using (Html.BeginForm("RemoveFromCart", "Cart")) {        
                    @Html.Hidden("ProductId", line.Product.ProductID)
                    @Html.HiddenFor(x => x.ReturnUrl)
                    <input class="actionButtons" type="submit"
                        value="移除" />
                }
            </td>
        </tr>
    }
</tbody>
...
```

![图片](img/square.jpg) **注意** 我们可以使用强类型的 `Html.HiddenFor` 辅助方法为 `ReturnUrl` 模型属性创建隐藏字段，但对于产品 ID 字段，则需要使用基于字符串的 `Html.Hidden` 辅助方法。如果我们写成 `Html.HiddenFor(x => line.Product.ProductID)`，辅助方法会渲染一个名称为 `line.Product.ProductID` 的隐藏字段。该字段名称与 `CartController.RemoveFromCart` 操作方法的参数名称不匹配，这将阻止默认模型绑定器正常工作，因此 MVC 框架将无法调用该方法。

您可以通过运行应用程序、向购物车添加一些商品，然后点击其中一个“移除”按钮来查看其效果。结果如图图 9-1 所示。

![图片](img/9781430242369_Fig09-01.jpg)

*图 9-1\. 从购物车中移除商品*



### 添加购物车摘要

我们有一个可用的购物车，但在将购物车集成到界面时存在一个问题。顾客只能通过查看购物车摘要页面来了解购物车中的内容，而他们只有向购物车添加新商品后才能看到该页面。

为了解决这个问题，我们将添加一个小组件，用于汇总购物车内容，并且可以通过点击该组件来显示购物车详情。我们将采用与添加导航组件类似的方式来实现——即创建一个操作，并将其输出注入到 Razor 布局中。

首先，我们需要在 `CartController` 类中添加 代码清单 9-5 所示的简单方法。

*代码清单 9-5. 向购物车控制器添加摘要方法*

```
...
public PartialViewResult Summary(Cart cart) {
    return PartialView(cart);
}
...
```

可以看到，这是一个非常简洁的方法。它只需要渲染一个视图，并将当前的 `Cart`（将通过自定义模型绑定器获取）作为视图数据传递。我们需要创建一个分部视图，用于响应 `Summary` 方法的调用。右键单击 `Summary` 方法，从弹出菜单中选择 `添加视图`。将视图名称设置为 `Summary`，勾选强类型视图选项，并将模型类设置为 `Cart`，如 图 9-2 所示。我们需要一个分部视图，因为它将被注入到整体页面中，因此请勾选 `创建为分部视图` 选项。

![图片](img/9781430242369_Fig09-02.jpg)

*图 9-2. 添加 Summary 视图*

编辑新的分部视图，使其与 代码清单 9-6 一致。

*代码清单 9-6. Summary 分部视图*

```
@model SportsStore.Domain.Entities.Cart

<div id="cart">
    <span class="caption">
        <b>您的购物车：</b>
        @Model.Lines.Sum(x => x.Quantity) 件商品，            
        @Model.ComputeTotalValue().ToString("c")
    </span>

    @Html.ActionLink("结算", "Index", "Cart",
        new { returnUrl = Request.Url.PathAndQuery }, null)  
</div>
```

这是一个简单的视图，显示购物车中的商品数量、总价以及一个指向购物车内容的链接。现在我们已经定义了 `Summary` 操作方法返回的视图，接下来可以将渲染结果包含在 `_Layout.cshtml` 文件中，如 代码清单 9-7 所示。

*代码清单 9-7. 向布局中添加购物车摘要分部视图*

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <link href="~/Content/Site.css" type="text/css" rel="stylesheet" />
</head>
<body>
    <div id="header">
        @{Html.RenderAction("Summary", "Cart");}
        <div class="title">体育用品商店</div>
    </div>
    <div id="categories">
        @{ Html.RenderAction("Menu", "Nav"); }
    </div>
    <div id="content">
        @RenderBody()
    </div>
</body>
</html>
```

最后一步是添加一些额外的 CSS 规则来格式化分部视图中的元素。将 代码清单 9-8 中的样式添加到 `SportsStore.WebUI` 项目的 `Site.css` 文件中。

*代码清单 9-8. 向 Site.css 添加样式*

```
...
DIV#cart { float:right; margin: .8em; color: Silver;
   background-color: #555; padding: .5em .5em .5em 1em; }
DIV#cart A { text-decoration: none; padding: .4em 1em .4em 1em; line-height:2.1em;
   margin-left: .5em; background-color: #333; color:White; border: 1px solid black;}
...
```

运行应用程序即可看到购物车摘要。随着您向购物车添加商品，商品数量和总价会随之增加，如 图 9-3 所示。

![图片](img/9781430242369_Fig09-03.jpg)

*图 9-3. 购物车摘要组件*

通过这一添加，我们现在可以让顾客了解购物车中的内容，并提供一个明显的结算入口。您再次看到，使用 `RenderAction` 将操作方法渲染的输出嵌入到网页中是多么简单。这是一种将应用程序功能分解为独立、可重用模块的绝佳技术。

### 提交订单

现在我们已经到达 SportsStore 的最后一个客户功能：能够结算并完成订单。在接下来的章节中，我们将扩展领域模型以支持捕获用户的配送详情，并添加处理这些详情的功能。

#### 扩展领域模型

在 `SportsStore.Domain` 项目的 `Entities` 文件夹中添加一个名为 `ShippingDetails` 的类。这个类将用于表示客户的配送详情。其内容如 代码清单 9-9 所示。

*代码清单 9-9. ShippingDetails 类*

```
using System.ComponentModel.DataAnnotations;

namespace SportsStore.Domain.Entities {

    public class ShippingDetails {
        [Required(ErrorMessage = "请输入姓名")]
        public string Name { get; set; }

        [Required(ErrorMessage = "请输入第一行地址")]
        public string Line1 { get; set; }
        public string Line2 { get; set; }
        public string Line3 { get; set; }

        [Required(ErrorMessage = "请输入城市名称")]
        public string City { get; set; }

        [Required(ErrorMessage = "请输入州/省名称")]
        public string State { get; set; }

        public string Zip { get; set; }

        [Required(ErrorMessage = "请输入国家名称")]
        public string Country { get; set; }

        public bool GiftWrap { get; set; }
    }
}
```

从 代码清单 9-9 中可以看到，我们使用了 `System.ComponentModel.DataAnnotations` 命名空间中的验证特性，这与我们在 第 2 章 中的做法相同。我们将在 第 23 章 中进一步探讨验证。

![图片](img/square.jpg) **注意** `ShippingDetails` 类没有任何功能，因此没有可以进行合理单元测试的内容。



### 添加结账流程

我们的目标是让用户能够输入收货详情并提交订单。为此，首先需要在购物车摘要视图中添加一个`Checkout now`按钮。清单 清单 9-10 展示了需要对`Views/Cart/Index.cshtml`文件进行的修改。

*清单 9-10. 添加立即结账按钮*

```
...
</table>
<p align="center" class="actionButtons">
    <a href="@Model.ReturnUrl">继续购物</a>
    @Html.ActionLink("立即结账", "Checkout")
</p>
...
```

这一处修改会生成一个链接，点击该链接将调用`Cart`控制器的`Checkout`操作方法。你可以在图 图 9-4 中看到这个按钮的显示效果。

![Image](img/9781430242369_Fig09-04.jpg)

*图 9-4. 立即结账按钮*

正如你所料，现在需要在`CartController`类中定义`Checkout`方法，如清单 清单 9-11 所示。

*清单 9-11. Checkout 操作方法*

```
...
public ViewResult Checkout() {
    return View(new ShippingDetails());
}
...
```

`Checkout`方法返回默认视图，并传递一个新的`ShippingDetails`对象作为视图模型。要创建对应的视图，请右键点击`Checkout`方法，选择`添加视图`，然后按图 图 9-5 所示填写对话框。我们将使用`ShippingDetails`领域类作为强类型视图的基础。勾选使用布局的选项，因为我们要渲染一个完整页面，并希望它与应用程序的其他部分保持一致。

![Image](img/9781430242369_Fig09-05.jpg)

*图 9-5. 添加结账视图*

将视图的内容设置为与清单 清单 9-12 中所示的标记相匹配。

*清单 9-12. Checkout.cshtml 视图*

```
@model SportsStore.Domain.Entities.ShippingDetails

@{
    ViewBag.Title = "体育用品商店：结账";
}

<h2>立即结账</h2>
请输入您的详细信息，我们将立即发货！
@using (Html.BeginForm()) {
    <h3>收货人</h3>
    <div>姓名：@Html.EditorFor(x => x.Name)</div>

    <h3>地址</h3>
    <div>地址行 1：@Html.EditorFor(x => x.Line1)</div>
    <div>地址行 2：@Html.EditorFor(x => x.Line2)</div>
    <div>地址行 3：@Html.EditorFor(x => x.Line3)</div>
    <div>城市：@Html.EditorFor(x => x.City)</div>
    <div>州/省：@Html.EditorFor(x => x.State)</div>
    <div>邮政编码：@Html.EditorFor(x => x.Zip)</div>
    <div>国家：@Html.EditorFor(x => x.Country)</div>

    <h3>选项</h3>
    <label>
        @Html.EditorFor(x => x.GiftWrap)
        为这些商品提供礼品包装
    </label>

    <p align="center">
        <input class="actionButtons" type="submit" value="完成订单" />
    </p>
}
```

你可以通过运行应用程序、向购物车添加商品并点击`立即结账`按钮来查看此视图的渲染效果。如图 图 9-6 所示，该视图被渲染为一个用于收集客户收货详情的表单。

![Image](img/9781430242369_Fig09-06.jpg)

*图 9-6. 收货详情表单*

我们使用`Html.EditorFor`辅助方法为每个表单字段渲染了`input`元素。此方法是*模板化视图辅助方法*的一个示例。我们让 MVC 框架自行判断视图模型属性需要哪种类型的`input`元素，而不是显式指定（例如使用`Html.TextBoxFor`）。

我们将在第 20 章中详细解释模板化视图辅助方法，但从图中可以看出，MVC 框架足够智能，能够为`bool`属性（如礼品包装选项）渲染复选框，并为字符串属性渲染文本框。

![Image](img/square.jpg) **提示** 我们可以更进一步，用对`Html.EditorForModel`辅助方法的单次调用来替换视图中的大部分标记，该方法会为`ShippingDetails`视图模型类中的所有属性生成标签和输入框。但是，我们希望将元素分开，以便姓名、地址和选项出现在表单的不同区域，因此直接引用每个属性会更简单。

### 实现订单处理器

我们的应用程序需要一个组件，用于接收订单详情并进行处理。遵循 MVC 模型的原则，我们将为此功能定义一个接口，编写该接口的实现，然后通过依赖注入容器 Ninject 将两者关联起来。

#### 定义接口

在`SportsStore.Domain`项目的`Abstract`文件夹中添加一个名为`IOrderProcessor`的新接口，并编辑其内容，使其与清单 清单 9-13 匹配。

*清单 9-13. IOrderProcessor 接口*

```
using SportsStore.Domain.Entities;

namespace SportsStore.Domain.Abstract {

    public interface IOrderProcessor {

        void ProcessOrder(Cart cart, ShippingDetails shippingDetails);
    }
}
```



#### 实现接口

我们的 `IOrderProcessor` 实现将通过电子邮件将订单发送给站点管理员来处理订单。当然，我们简化了销售流程。大多数电子商务网站不会简单地通过电子邮件发送订单，而且我们也没有提供对信用卡或其他支付方式的支持。但我们希望将重点放在 MVC 上，因此就采用电子邮件方式。

在 `SportsStore.Domain` 项目的 `Concrete` 文件夹中创建一个名为 `EmailOrderProcessor` 的新类，并编辑其内容，使其与清单 清单 9-14 匹配。该类使用 .NET Framework 库中包含的内置 SMTP 支持来发送电子邮件。

*清单 9-14. EmailOrderProcessor 类*

```
using System.Net.Mail;
using System.Text;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using System.Net;

namespace SportsStore.Domain.Concrete {

    public class EmailSettings {
        public string MailToAddress = "orders@example.com";
        public string MailFromAddress = "sportsstore@example.com";
        public bool UseSsl = true;
        public string Username = "MySmtpUsername";
        public string Password = "MySmtpPassword";
        public string ServerName = "smtp.example.com";
        public int ServerPort = 587;
        public bool WriteAsFile = false;
        public string FileLocation = @"c:\sports_store_emails";
    }

    public class EmailOrderProcessor :IOrderProcessor {
        private EmailSettings emailSettings;

        public EmailOrderProcessor(EmailSettings settings) {
            emailSettings = settings;
        }

        public void ProcessOrder(Cart cart, ShippingDetails shippingInfo) {

            using (var smtpClient = new SmtpClient()) {

                smtpClient.EnableSsl = emailSettings.UseSsl;
                smtpClient.Host = emailSettings.ServerName;
                smtpClient.Port = emailSettings.ServerPort;
                smtpClient.UseDefaultCredentials = false;
                smtpClient.Credentials
                    = new NetworkCredential(emailSettings.Username,
                          emailSettings.Password);

                if (emailSettings.WriteAsFile) {
                    smtpClient.DeliveryMethod
                        = SmtpDeliveryMethod.SpecifiedPickupDirectory;
                    smtpClient.PickupDirectoryLocation = emailSettings.FileLocation;
                    smtpClient.EnableSsl = false;
                }

                StringBuilder body = new StringBuilder()
                    .AppendLine("已提交新订单")
                    .AppendLine("---")
                    .AppendLine("商品:");

                foreach (var line in cart.Lines) {
                    var subtotal = line.Product.Price * line.Quantity;
                    body.AppendFormat("{0} x {1} (小计: {2:c}", line.Quantity,
                                      line.Product.Name,
                                      subtotal);
                }

                body.AppendFormat("订单总价值: {0:c}", cart.ComputeTotalValue())
                    .AppendLine("---")
                    .AppendLine("收货地址:")
                    .AppendLine(shippingInfo.Name)
                    .AppendLine(shippingInfo.Line1)
                    .AppendLine(shippingInfo.Line2 ?? "")
                    .AppendLine(shippingInfo.Line3 ?? "")
                    .AppendLine(shippingInfo.City)
                    .AppendLine(shippingInfo.State ?? "")
                    .AppendLine(shippingInfo.Country)
                    .AppendLine(shippingInfo.Zip)
                    .AppendLine("---")
                    .AppendFormat("礼品包装: {0}",
                        shippingInfo.GiftWrap ? "是" : "否");

                MailMessage mailMessage = new MailMessage(
                                       emailSettings.MailFromAddress,   // 发件人
                                       emailSettings.MailToAddress,     // 收件人
                                       "新订单已提交!",                  // 主题
                                       body.ToString());                // 正文

                if (emailSettings.WriteAsFile) {
                    mailMessage.BodyEncoding = Encoding.ASCII;
                }

                smtpClient.Send(mailMessage);
            }
        }
    }
}
```

为简化操作，我们在清单 清单 9-14 中也定义了 `EmailSettings` 类。`EmailOrderProcessor` 构造函数需要该类的实例，它包含了配置 .NET 电子邮件类所需的所有设置。

![图片](img/square.jpg) **提示：** 如果您没有可用的 SMTP 服务器，不必担心。如果将 `EmailSettings.WriteAsFile` 属性设置为 `true`，电子邮件消息将作为文件写入 `FileLocation` 属性指定的目录。该目录必须存在且可写。文件将以 `.eml` 扩展名写入，但可以使用任何文本编辑器读取。



#### 注册实现

现在我们有了`IOrderProcessor`接口的实现以及配置它的方法，就可以使用 Ninject 来创建其实例了。编辑`SportsStore.WebUI`项目中的`NinjectControllerFactory`类，并对`AddBindings`方法进行清单 9-15 所示的修改。

*清单 9-15 为 IOrderProcessor 添加 Ninject 绑定*

```
using System;
using System.Web.Mvc;
using System.Web.Routing;
using Ninject;
using SportsStore.Domain.Entities;
using SportsStore.Domain.Abstract;
using System.Collections.Generic;
using System.Linq;
using Moq;
using SportsStore.Domain.Concrete;
using System.Configuration;

namespace SportsStore.WebUI.Infrastructure {

    public class NinjectControllerFactory : DefaultControllerFactory {
        private IKernel ninjectKernel;

        public NinjectControllerFactory() {
            ninjectKernel = new StandardKernel();
            AddBindings();
        }

        protected override IController GetControllerInstance(RequestContext
            requestContext, Type controllerType) {

            return controllerType == null
                ? null
                : (IController)ninjectKernel.Get(controllerType);
        }

        private void AddBindings() {
            ninjectKernel.Bind<IProductRepository>().To<EFProductRepository>();

            EmailSettings emailSettings = new EmailSettings {
                WriteAsFile = bool.Parse(ConfigurationManager
                    .AppSettings["Email.WriteAsFile"] ?? "false")
            };

            ninjectKernel.Bind<IOrderProcessor>()
                .To<EmailOrderProcessor>()
                .WithConstructorArgument("settings", emailSettings);
        }
    }
}
```

我们创建了一个`EmailSettings`对象，并将其与 Ninject 的`WithConstructorArgument`方法配合使用，这样在创建新实例以处理`IOrderProcessor`接口的请求时，就可以将其注入到`EmailOrderProcessor`构造函数中。在清单 9-15 中，我们只为`EmailSettings`的一个属性`WriteAsFile`指定了值。我们通过`ConfigurationManager.AppSettings`属性读取该属性的值，该属性允许我们访问已放置在`Web.config`文件（位于根项目文件夹中）中的应用程序设置，这些设置如清单 9-16 所示。

*清单 9-16 Web.config 文件中的应用程序设置*

```
...
<appSettings>
  <add key="webpages:Version" value="2.0.0.0" />
  <add key="webpages:Enabled" value="false" />
  <add key="PreserveLoginUrl" value="true" />
  <add key="ClientValidationEnabled" value="true" />
  <add key="UnobtrusiveJavaScriptEnabled" value="true" />
  <add key="Email.WriteAsFile" value="true"/>
</appSettings>
...
```

### 完成购物车控制器

为了完成`CartController`类，我们需要修改构造函数，使其要求提供`IOrderProcessor`接口的实现，并添加一个新的操作方法，当用户点击`完成订单`按钮时，该方法将处理 HTTP 表单的`POST`请求。清单 9-17 展示了这两项修改。

*清单 9-17 完成 CartController 类*

```
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace SportsStore.WebUI.Controllers {

    public class CartController : Controller {
        private IProductRepository repository;
        private IOrderProcessor orderProcessor;

        public CartController(IProductRepository repo, IOrderProcessor proc) {
            repository = repo;
            orderProcessor = proc;
        }

        public ViewResult Index(Cart cart, string returnUrl) {
            return View(new CartIndexViewModel {
                Cart = cart,
                ReturnUrl = returnUrl
            });
        }

        public ViewResult Summary(Cart cart) {
            return View(cart);
        }

        [HttpPost]
        public ViewResult Checkout(Cart cart, ShippingDetails shippingDetails) {
            if (cart.Lines.Count() == 0) {
                ModelState.AddModelError("", "抱歉，您的购物车是空的！");
            }

            if (ModelState.IsValid) {
                orderProcessor.ProcessOrder(cart, shippingDetails);
                cart.Clear();
                return View("Completed");
            } else {
                return View(shippingDetails);
            }
        }

        public ViewResult Checkout() {
            return View(new ShippingDetails());
        }

        // ...为简洁起见，省略了其他操作方法...
    }
}
```

可以看到，我们添加的`Checkout`操作方法使用了`HttpPost`特性进行修饰，这意味着它将在`POST`请求时被调用——在本例中，即用户提交表单时。我们再次依赖模型绑定系统，既用于`ShippingDetails`参数（使用 HTTP 表单数据自动创建），也用于`Cart`参数（使用我们的自定义绑定器创建）。

![图片](img/square.jpg) **注意** 构造函数的修改迫使我们更新为`CartController`类创建的单元测试。将新构造函数参数传递为`null`即可让单元测试通过编译。

MVC 框架会检查我们通过清单 9-17 中的数据注解特性应用于`ShippingDetails`的验证约束，任何违反约束的情况都会通过`ModelState`属性传递到我们的操作方法中。我们可以通过检查`ModelState.IsValid`属性来查看是否存在问题。请注意，如果购物车中没有商品，我们会调用`ModelState.AddModelError`方法来注册一条错误消息。我们稍后将解释如何显示此类错误，并且在第 22 章和第 23 章中，我们还会更详细地讨论模型绑定和验证。

**单元测试：订单处理**

为了完成对`CartController`类的单元测试，我们需要测试`Checkout`方法新重载版本的行为。虽然该方法看起来简短且简单，但使用 MVC 框架的模型绑定意味着后台有很多需要测试的逻辑。

只有当购物车中有商品*并且*客户提供了有效的配送信息时，我们才应处理订单。在所有其他情况下，应向客户显示错误。以下是第一个测试方法：

```
...
[TestMethod]
public void Cannot_Checkout_Empty_Cart() {
```


```csharp
// 安排 - 创建一个模拟订单处理器
Mock<IOrderProcessor> mock = new Mock<IOrderProcessor>();
// 安排 - 创建一个空购物车
Cart cart = new Cart();
// 安排 - 创建配送详情
ShippingDetails shippingDetails = new ShippingDetails();
// 安排 - 创建控制器实例
CartController target = new CartController(null, mock.Object);

// 执行
ViewResult result = target.Checkout(cart, shippingDetails);

// 断言 - 检查订单是否未被传递给处理器
mock.Verify(m => m.ProcessOrder(It.IsAny<Cart>(), It.IsAny<ShippingDetails>()),
    Times.Never());
// 断言 - 检查方法是否返回默认视图
Assert.AreEqual("", result.ViewName);
// 断言 - 检查我们是否向视图传递了无效模型
Assert.AreEqual(false, result.ViewData.ModelState.IsValid);
}
...
```

此测试确保我们无法使用空购物车结账。我们通过确保模拟的 `IOrderProcessor` 实现的 `ProcessOrder` 从未被调用、方法返回的视图是默认视图（该视图将重新显示客户输入的数据，并让他们有机会更正），以及传递给视图的模型状态已被标记为无效来检查这一点。这看起来像是一套多重保险的断言，但我们需要这三者来确保行为正确。下一个测试方法的工作方式大致相同，但会在视图模型中注入一个错误，以模拟模型绑定器报告的问题（当客户输入无效配送数据时，在生产环境中会发生这种情况）：

```csharp
...
[TestMethod]
public void Cannot_Checkout_Invalid_ShippingDetails() {

    // 安排 - 创建一个模拟订单处理器
    Mock<IOrderProcessor> mock = new Mock<IOrderProcessor>();
    // 安排 - 创建一个包含商品的购物车
    Cart cart = new Cart();
    cart.AddItem(new Product(), 1);

    // 安排 - 创建控制器实例
    CartController target = new CartController(null, mock.Object);
    // 安排 - 向模型添加一个错误
    target.ModelState.AddModelError("error", "error");

    // 执行 - 尝试结账
    ViewResult result = target.Checkout(cart, new ShippingDetails());

    // 断言 - 检查订单是否未被传递给处理器
    mock.Verify(m => m.ProcessOrder(It.IsAny<Cart>(), It.IsAny<ShippingDetails>()),
        Times.Never());
    // 断言 - 检查方法是否返回默认视图
    Assert.AreEqual("", result.ViewName);
    // 断言 - 检查我们是否向视图传递了无效模型
    Assert.AreEqual(false, result.ViewData.ModelState.IsValid);
}
...
```

在确定了空购物车或无效详情会阻止订单处理后，我们需要确保在适当的情况下确实会处理订单。以下是测试代码：

```csharp
...
[TestMethod]
public void Can_Checkout_And_Submit_Order() {
    // 安排 - 创建一个模拟订单处理器
    Mock<IOrderProcessor> mock = new Mock<IOrderProcessor>();
    // 安排 - 创建一个包含商品的购物车
    Cart cart = new Cart();
    cart.AddItem(new Product(), 1);
    // 安排 - 创建控制器实例
    CartController target = new CartController(null, mock.Object);

    // 执行 - 尝试结账
    ViewResult result = target.Checkout(cart, new ShippingDetails());

    // 断言 - 检查订单是否已被传递给处理器
    mock.Verify(m => m.ProcessOrder(It.IsAny<Cart>(), It.IsAny<ShippingDetails>()),
        Times.Once());
    // 断言 - 检查方法是否返回 Completed 视图
    Assert.AreEqual("Completed", result.ViewName);
    // 断言 - 检查我们是否向视图传递了有效模型
    Assert.AreEqual(true, result.ViewData.ModelState.IsValid);
}
...
```

请注意，我们不需要测试能否识别有效的配送详情。模型绑定器会根据我们应用于 `ShippingDetails` 类属性的特性自动为我们处理。

#### 显示验证错误

如果用户输入了无效的配送信息，包含问题的各个表单字段会被高亮显示，但不会显示任何消息。更糟糕的是，如果用户尝试用空购物车结账，我们不会让他们完成订单，但他们根本看不到任何错误消息。为了解决这个问题，我们需要在视图中添加一个验证摘要，就像我们在第 2 章中所做的那样。清单 9-18 显示了对 `Checkout.cshtml` 视图的添加内容。

*清单 9-18\. 添加验证摘要*

```html
...
<h2>现在结账</h2>
请输入您的详细信息，我们将立即发货！
@using (Html.BeginForm()) {

    @Html.ValidationSummary()

    <h3>收货信息</h3>
    <div>姓名: @Html.EditorFor(x => x.Name)</div>
...
```

现在，当客户提供无效的配送数据或尝试用空购物车结账时，他们会看到有用的错误消息，如图 图 9-7 所示。

![图片](img/9781430242369_Fig09-07.jpg)

*图 9-7\. 显示验证消息*

#### 显示摘要页面

为了完成结账流程，我们将向客户显示一个页面，确认订单已处理并感谢他们的惠顾。右键单击 `CartController` 类中的任意操作方法，然后从弹出菜单中选择 `添加视图`。将视图名称设置为 `Completed`，如图 图 9-8 所示。

![图片](img/9781430242369_Fig09-08.jpg)

*图 9-8\. 创建 Completed 视图*

我们不希望此视图是强类型的，因为我们不会在控制器和视图之间传递任何视图模型。我们确实希望使用布局，以便摘要页面与应用程序的其余部分保持一致。单击 `添加` 按钮创建视图，并编辑其内容，使其与清单 9-19 匹配。

*清单 9-19\. Completed.cshtml 视图*

```html
@{
    ViewBag.Title = "SportsStore: 订单已提交";
}

<h2>谢谢！</h2>
感谢您下订单。我们将尽快发货。
```

现在，客户可以完成从选择商品到结账的整个流程。如果他们提供了有效的配送详情（并且购物车中有商品），当他们点击 `完成订单` 按钮时，将看到摘要页面，如图 图 9-9 所示。

![图片](img/9781430242369_Fig09-09.jpg)

*图 9-9\. 感谢页面*

### 总结

我们已经完成了 SportsStore 面向客户部分的所有主要功能。这或许还不足以让亚马逊感到担忧，但我们拥有了一个可按类别和页面浏览的产品目录、一个简洁的购物车以及一个简单的结账流程。

这种良好分离的架构意味着我们可以轻松更改应用程序任何部分的行为，而无需担心在其他地方引起问题或不一致。例如，我们可以通过将订单存储在数据库中来处理订单，这不会对购物车、产品目录或应用程序的任何其他区域产生影响。

在下一章中，我们将通过添加管理功能来完成 SportsStore 应用程序，这将使我们能够管理产品目录，并为每个产品上传、存储和显示图片。

## 第 10 章

![图片](img/3squ.jpg)

## SportsStore：管理

在本章中，我们继续构建 SportsStore 应用程序，以便为网站管理员提供管理产品目录的方式。我们将支持在产品仓库中创建、编辑和删除商品，以及在目录中为产品上传和显示图片。


### 添加目录管理

管理项目集合的惯例是向用户展示两种类型的页面：*列表*页面和*编辑*页面，如图 10-1 所示。

![Image](img/9781430242369_Fig10-01.jpg)

*图 10-1. 产品目录的 CRUD 用户界面草图*

这两个页面共同允许用户创建、读取、更新和删除集合中的项目。这些操作统称为 *CRUD*。开发者需要频繁地实现 CRUD，以至于 Visual Studio 试图通过提供生成包含 CRUD 操作动作方法的 MVC 控制器以及支持这些操作的视图模板来提供帮助。

#### 创建 CRUD 控制器

我们将创建一个新的控制器来处理管理功能。右键单击 `SportsStore.WebUI` 项目中的 `Controllers` 文件夹，然后从弹出菜单中选择 `添加` ![Image](img/U001.jpg) `控制器`。将控制器名称设置为 `AdminController`，并确保从 `模板` 下拉列表中选择了 `空 MVC 控制器`，如图 10-2 所示。

![Image](img/square.jpg) **提示** Visual Studio 提供了一些包含 CRUD 方法的控制器类模板。正如我们提到的，我们不喜欢这些模板，更倾向于从头开始构建我们的控制器类。

![Image](img/9781430242369_Fig10-02.jpg)

*图 10-2. 使用“添加控制器”对话框创建控制器*

单击 `添加` 按钮创建控制器。为了支持图 10-1 中所示的列表页面，我们需要添加一个动作方法，该方法将显示仓库中的所有产品。按照 MVC 框架的惯例，我们将此方法命名为 `Index`。编辑控制器类的内容，使其与 清单 10-1 匹配。

*清单 10-1. Index 动作方法*

```
using SportsStore.Domain.Abstract;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace SportsStore.WebUI.Controllers {

    public class AdminController : Controller {
        private IProductRepository repository;

        public AdminController(IProductRepository repo) {
            repository = repo;
        }

        public ViewResult Index() {
            return View(repository.Products);
        }
    }
}
```

**单元测试：INDEX 动作**

对于 `Index` 方法，我们关心的行为是它能否正确返回仓库中的 `Product` 对象。我们可以通过创建一个模拟仓库实现，并将测试数据与动作方法返回的数据进行比较来测试这一点。以下是单元测试，我们将其放入一个名为 `AdminTests.cs` 的新单元测试文件中：

```
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Moq;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Controllers;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web.Mvc;

namespace SportsStore.UnitTests {
    [TestClass]
    public class AdminTests {

        [TestMethod]
        public void Index_Contains_All_Products() {
            // Arrange - 创建模拟仓库
            Mock<IProductRepository> mock = new Mock<IProductRepository>();
            mock.Setup(m => m.Products).Returns(new Product[] {
                new Product {ProductID = 1, Name = "P1"},
                new Product {ProductID = 2, Name = "P2"},
                new Product {ProductID = 3, Name = "P3"},
            }.AsQueryable());

            // Arrange - 创建一个控制器
            AdminController target = new AdminController(mock.Object);

            // Action
            Product[] result = ((IEnumerable<Product>)target.Index().
                ViewData.Model).ToArray();

            // Assert
            Assert.AreEqual(result.Length, 3);
            Assert.AreEqual("P1", result[0].Name);
            Assert.AreEqual("P2", result[1].Name);
            Assert.AreEqual("P3", result[2].Name);
        }
    }
}
```

#### 创建新布局

我们将创建一个新的布局，用于 SportsStore 管理视图。这将是一个简单的布局，提供一个单一的位置，我们可以将更改应用到所有管理视图。

要创建布局，请右键单击 `SportsStore.WebUI` 项目中的 `Views/Shared` 文件夹，然后选择 `添加` ![Image](img/U001.jpg) `新建项`。选择 `MVC 4 布局页 (Razor)` 模板，并将名称设置为 `_AdminLayout.cshtml`，如图 10-3 所示。单击 `添加` 按钮创建新文件。

![Image](img/9781430242369_Fig10-03.jpg)

*图 10-3. 创建新的 Razor 布局*

如前所述，惯例是以下划线 (`_`) 开头命名布局。Razor 也被另一种名为 WebMatrix 的 Microsoft 技术使用，该技术使用下划线来防止布局页面被提供给浏览器。MVC 不需要这种保护，但命名布局的惯例仍然延续到了 MVC 应用程序中。

我们希望在布局中创建一个对 CSS 文件的引用，如 清单 10-2 所示。

*清单 10-2. _AdminLayout.cshtml 文件*

```
<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <link href="~/Content/Admin.css" rel="stylesheet" type="text/css" />
    <title></title>
</head>
<body>
    <div>
        @RenderBody()
    </div>
</body>
</html>
```

添加的内容（以粗体显示）是对 `Content` 文件夹中名为 `Admin.css` 的 CSS 文件的引用。要创建 `Admin.css` 文件，请右键单击 `Content` 文件夹，选择 `添加` ![Image](img/U001.jpg) `新建项`，选择 `样式表` 模板，并将名称设置为 `Admin.css`，如图 10-4 所示。

![Image](img/9781430242369_Fig10-04.jpg)

*图 10-4. 创建 Admin.css 文件*

将 `Admin.css` 文件的内容替换为 清单 10-3 中所示的样式。

*清单 10-3. 管理视图的 CSS 样式*

```
...
BODY, TD { font-family: Segoe UI, Verdana }
H1 { padding: .5em; padding-top: 0; font-weight: bold;
     font-size: 1.5em; border-bottom: 2px solid gray; }
DIV#content { padding: .9em; }
TABLE.Grid TD, TABLE.Grid TH { border-bottom: 1px dotted gray; text-align:left; }
TABLE.Grid { border-collapse: collapse; width:100%; }
TABLE.Grid TH.NumericCol, Table.Grid TD.NumericCol {
    text-align: right; padding-right: 1em; }
FORM {margin-bottom: 0px;   }
DIV.Message { background: gray; color:White; padding: .2em; margin-top:.25em; }

.field-validation-error { color: red; display: block; }
.field-validation-valid { display: none; }
.input-validation-error { border: 1px solid red; background-color: #ffeeee; }
.validation-summary-errors { font-weight: bold; color: red; }
.validation-summary-valid { display: none; }
...
```



### 实现列表视图

创建好新布局后，我们就可以为`Admin`控制器的`Index`操作方法添加一个视图。在`Index`方法内部右键单击，从弹出菜单中选择`添加` `视图`。将视图名称设置为`Index`，如图 10-5 所示。

![图片](img/9781430242369_Fig10-05.jpg)

*图 10-5. 创建 Index 视图*

我们将使用*支架视图*，Visual Studio 会检查我们为强类型视图选择的类，并创建一个包含针对该模型类型定制的标记的视图。为此，从模型类列表中选择`Product`，并从支架模板中选择`List`，如图 10-5 所示。

![图片](img/square.jpg) **注意** 使用`List`支架时，Visual Studio 假定你处理的是模型视图类型的`IEnumerable`序列，因此只需从列表中选择类的单数形式即可。

我们希望应用新创建的布局，因此勾选为视图使用布局的选项，并从`Views/Shared`文件夹中选择`_AdminLayout.cshtml`文件。点击`添加`按钮创建视图。Visual Studio 创建的支架视图如代码清单 10-4 所示（我们对其进行了略微整理，使其在页面上更紧凑易读）。

*代码清单 10-4. List 视图的支架*

```
@model IEnumerable<SportsStore.Domain.Entities.Product>

@{
    ViewBag.Title = "Index";
    Layout = "~/Views/Shared/_AdminLayout.cshtml";
}
<h2>Index</h2>
<p>
    @Html.ActionLink("Create New", "Create")
</p>
<table>
    <tr>
        <th>@Html.DisplayNameFor(model => model.Name)</th>
        <th>@Html.DisplayNameFor(model => model.Description)</th>
        <th>@Html.DisplayNameFor(model => model.Price)</th>
        <th>@Html.DisplayNameFor(model => model.Category)</th>
        <th></th>
    </tr>

@foreach (var item in Model) {
    <tr>
        <td>@Html.DisplayFor(modelItem => item.Name)</td>
        <td>@Html.DisplayFor(modelItem => item.Description)</td>
        <td>@Html.DisplayFor(modelItem => item.Price)</td>
        <td>@Html.DisplayFor(modelItem => item.Category)</td>
        <td>
            @Html.ActionLink("Edit", "Edit", new { id=item.ProductID }) |
            @Html.ActionLink("Details", "Details", new { id=item.ProductID }) |
            @Html.ActionLink("Delete", "Delete", new { id=item.ProductID })
        </td>
    </tr>
}

</table>
```

Visual Studio 会检查视图模型对象的类型，并在表格中生成与其定义的属性相对应的元素。启动应用程序并导航到`/Admin/Index` URL，即可看到此视图的渲染效果。图 10-6 显示了结果。

![图片](img/9781430242369_Fig10-06.jpg)

*图 10-6. 渲染支架 List 视图*

支架视图在为我们设置初始结构方面做得相当不错。`Product`类中的每个属性都有对应的列，并且提供了指向同一控制器中其他 CRUD 操作方法的链接。不过，标记略显冗长。此外，我们希望视图能与之前创建的 CSS 样式相匹配。请编辑`Index.cshtml`文件，使其与代码清单 10-5 一致。

*代码清单 10-5. 修改 Index.cshtml 视图*

```
@model IEnumerable<SportsStore.Domain.Entities.Product>

@{
    ViewBag.Title = "Admin: All Products";
    Layout = "~/Views/Shared/_AdminLayout.cshtml";
}

<h1>All Products</h1>
<table class="Grid">
    <tr>
        <th>ID</th>
        <th>Name</th>
        <th class="NumericCol">Price</th>
        <th>Actions</th>
    </tr>
    @foreach (var item in Model) {
        <tr>
            <td>@item.ProductID</td>
            <td>@Html.ActionLink(item.Name, "Edit", new { item.ProductID })</td>
            <td class="NumericCol">@item.Price.ToString("c")</td>
            <td>
                @using (Html.BeginForm("Delete", "Admin")) {
                    @Html.Hidden("ProductID", item.ProductID)
                    <input type="submit" value="Delete"/>
                }
            </td>
        </tr>
    }
</table>
<p>@Html.ActionLink("Add a new product", "Create")</p>
```

此视图以更紧凑的形式呈现信息，省略了`Product`类中的部分属性，并采用了不同的方式来布局指向特定产品的链接。你可以在图 10-7 中看到此视图的渲染效果。

![图片](img/9781430242369_Fig10-07.jpg)

*图 10-7. 渲染修改后的 Index 视图*

现在我们有了一个漂亮的列表页面。管理员可以查看目录中的产品，并且有添加、删除和查看产品的链接或按钮。在接下来的章节中，我们将添加支持这些操作的功能。

##### 编辑产品

为了提供创建和更新功能，我们将添加一个产品编辑页面，类似于图 10-1 所示。这项工作分为两部分：

- 显示一个页面，允许管理员更改产品属性的值。
- 添加一个操作方法，以便在提交更改时处理这些更改。



#### 创建编辑操作方法

列表 10-6 展示了我们添加到 `AdminController` 类中的 `Edit` 方法。这是在 `Index` 视图中调用 `Html.ActionLink` 辅助方法时指定的操作方法。

*列表 10-6\. Edit 方法*

```csharp
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace SportsStore.WebUI.Controllers {

    public class AdminController : Controller {
        private IProductRepository repository;

        public AdminController(IProductRepository repo) {
            repository = repo;
        }

        public ViewResult Index() {
            return View(repository.Products);
        }

        public ViewResult Edit(int productId) {
            Product product = repository.Products
                .FirstOrDefault(p => p.ProductID == productId);
            return View(product);
        }
    }
}
```

这个简单的方法会查找与 `productId` 参数对应的 ID 的产品，并将其作为视图模型对象传递。

**单元测试：编辑操作方法**

我们想要测试 `Edit` 操作方法的两种行为。第一种是，当我们提供有效的 ID 值时，能够获取到我们请求的产品。显然，我们希望确保正在编辑的是预期的产品。第二种行为是，当我们请求一个仓库中不存在的 ID 值时，不会获取到任何产品。以下是我们添加到 `AdminTests.cs` 单元测试文件中的测试方法：

```csharp
...
[TestMethod]
public void Can_Edit_Product() {

    // 准备 - 创建模拟仓库
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
    }.AsQueryable());

    // 准备 - 创建控制器
    AdminController target = new AdminController(mock.Object);

    // 执行
    Product p1 = target.Edit(1).ViewData.Model as Product;
    Product p2 = target.Edit(2).ViewData.Model as Product;
    Product p3 = target.Edit(3).ViewData.Model as Product;

    // 断言
    Assert.AreEqual(1, p1.ProductID);
    Assert.AreEqual(2, p2.ProductID);
    Assert.AreEqual(3, p3.ProductID);
}

[TestMethod]
public void Cannot_Edit_Nonexistent_Product() {

    // 准备 - 创建模拟仓库
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
    }.AsQueryable());

    // 准备 - 创建控制器
    AdminController target = new AdminController(mock.Object);

    // 执行
    Product result = (Product)target.Edit(4).ViewData.Model;

    // 断言
    Assert.IsNull(result);
}
...
```

#### 创建编辑视图

现在我们有了操作方法，就可以为其创建视图来进行渲染了。在 `Edit` 操作方法中右键单击，然后选择 `添加视图`。将视图名称保留为 `Edit`，勾选强类型视图选项，并确保选择 `Product` 类作为模型类，如图 10-8 所示。

![图片](img/9781430242369_Fig10-08.jpg)

*图 10-8\. 创建 Edit 视图*

对于 Edit CRUD 操作，有一个脚手架视图，如果你有兴趣查看 Visual Studio 创建的内容，可以选择它。我们将再次使用自己的标记，因此从脚手架选项列表中选择了 `空`。不要忘记勾选将布局应用于视图的选项，并选择 `_AdminLayout.cshtml` 作为要使用的视图。单击 `添加` 按钮创建视图，该视图将放置在 `Views/Admin` 文件夹中。编辑视图，使其内容与 列表 10-7 匹配。

*列表 10-7\. Edit 视图*

```html
@model SportsStore.Domain.Entities.Product

@{
    ViewBag.Title = "Admin: Edit " + @Model.Name;
    Layout = "~/Views/Shared/_AdminLayout.cshtml";
}

<h1>Edit @Model.Name</h1>

@using (Html.BeginForm()) {
    @Html.EditorForModel()
    <input type="submit" value="Save" />
    @Html.ActionLink("Cancel and return to List", "Index")
}
```

我们没有手动为每个标签和输入框编写标记，而是调用了 `Html.EditorForModel` 辅助方法。此方法要求 MVC 框架为我们创建编辑界面，它通过检查模型类型（在本例中为 `Product` 类）来实现这一点。

要查看从 `Edit` 视图生成的页面，请运行应用程序并导航到 `/Admin/Index`。单击其中一个产品名称，您将看到如图 10-9 所示的页面。

![图片](img/9781430242369_Fig10-09.jpg)

*图 10-9\. 使用 EditorForModel 辅助方法生成的页面*

说实话——`EditorForModel` 方法很方便，但它产生的结果并不美观。此外，我们不希望管理员能够看到或编辑 `ProductID` 属性，而且 `Description` 属性的文本框也太小了。

我们可以通过使用*模型元数据*来指示 MVC 框架如何为属性创建编辑器。这允许我们将属性应用于新模型类的属性，以影响 `Html.EditorForModel` 方法的输出。列表 10-8 展示了如何在 `SportsStore.Domain` 项目中的 `Product` 类上使用元数据。

*列表 10-8\. 使用模型元数据*

```csharp
using System.ComponentModel.DataAnnotations;
using System.Web.Mvc;

namespace SportsStore.Domain.Entities {

    public class Product {

        [HiddenInput(DisplayValue = false)]
        public int ProductID { get; set; }
        public string Name { get; set; }

        [DataType(DataType.MultilineText)]
        public string Description { get; set; }
        public decimal Price { get; set; }
        public string Category { get; set; }
    }
}
```

`HiddenInput` 属性告诉 MVC 框架将属性渲染为隐藏的表单元素，而 `DataType` 属性允许我们指定值的呈现和编辑方式。在本例中，我们选择了 `MultilineText` 选项。`HiddenInput` 属性属于 `System.Web.Mvc` 命名空间，`DataType` 属性属于 `System.ComponentModel.DataAnnotations` 命名空间，这就是为什么我们在第 7 章中让你向 `SportsStore.Domain` 项目添加对这些命名空间程序集的引用。

图 10-10 展示了应用元数据后的 `Edit` 页面。您将无法再看到或编辑 `ProductId` 属性，并且有一个多行文本框用于输入描述。然而，用户界面看起来仍然很简陋。



![Image](img/9781430242369_Fig10-10.jpg)

*图 10-10. 应用元数据的效果*

我们可以使用 CSS 进行一些简单的改进。当 MVC 框架为每个属性创建输入字段时，它会为它们分配不同的 CSS 类。查看图 10-10 所示页面的源代码，你可以看到为产品描述创建的 `textarea` 元素被分配了 `"text-box-multi-line"` CSS 类：

```
...
<textarea class="text-box multi-line" id="Description" name="Description">
    Give your playing field a professional touch
</textarea>
...
```

其他 HTML 元素也被分配了类似的类，我们可以通过将清单 10-9 中所示的样式添加到 `SportsStore.WebUI` 项目的 `Content` 文件夹中的 `Admin.css` 文件，来改善 `Edit` 视图的外观。这些样式针对的是 `EditorForModel` 辅助方法添加到 HTML 元素的不同类。

*清单 10-9. 编辑器元素的 CSS 样式*

```
...
.editor-field { margin-bottom: .8em; }
.editor-label { font-weight: bold; }
.editor-label:after { content: ":" }
.text-box { width: 25em; }
.multi-line { height: 5em; font-family: Segoe UI, Verdana; }
...
```

图 10-11 展示了这些样式对 `Edit` 视图的影响。渲染后的视图仍然相当基础，但功能齐全，足以满足我们的管理需求。

![Image](img/9781430242369_Fig10-11.jpg)

*图 10-11. 将 CSS 应用于编辑器元素*

正如你在本例中所见，像 `EditorForModel` 这样的模板辅助方法创建的页面并不总能满足你的需求。我们将在第 20 章详细讨论使用和自定义模板辅助方法。

#### 更新产品仓库

在处理编辑操作之前，我们需要增强产品仓库，以便能够保存更改。首先，我们将向 `IProductRepository` 接口添加一个新方法，如清单 10-10 所示。（提醒一下，你可以在 `SportsStore.Domain` 项目的 `Abstract` 文件夹中找到此接口。）

*清单 10-10. 向仓库接口添加方法*

```
using System.Linq;
using SportsStore.Domain.Entities;

namespace SportsStore.Domain.Abstract {
    public interface IProductRepository {

        IQueryable<Product> Products { get; }

        void SaveProduct(Product product);
    }
}
```

然后，我们可以将此方法添加到仓库的 Entity Framework 实现中，即 `Concrete/EFProductRepository` 类，如清单 10-11 所示。

*清单 10-11. 实现 SaveProduct 方法*

```
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using System.Linq;

namespace SportsStore.Domain.Concrete {

    public class EFProductRepository : IProductRepository {
        private EFDbContext context = new EFDbContext();

        public IQueryable<Product> Products {
            get { return context.Products; }
        }

        public void SaveProduct(Product product) {

            if (product.ProductID == 0) {
                context.Products.Add(product);
            } else {
                Product dbEntry = context.Products.Find(product.ProductID);
                if (dbEntry != null) {
                    dbEntry.Name = product.Name;
                    dbEntry.Description = product.Description;
                    dbEntry.Price = product.Price;
                    dbEntry.Category = product.Category;
                }
            }
            context.SaveChanges();
        }
    }
}
```

`SaveChanges` 方法的实现逻辑是：如果 `ProductID` 为 `0`，则将产品添加到仓库；否则，将任何更改应用到数据库中已有的条目。

我们不想深入探讨 Entity Framework 的细节，因为正如我们之前所说，它本身就是一个庞大的主题——但 `SaveProduct` 方法中有一点与 MVC 应用程序的设计相关。

我们知道，当接收到一个 `ProductID` 不为零的 `Product` 参数时，需要执行更新操作。我们通过从仓库中获取一个具有相同 `ProductID` 的 `Product` 对象，并更新其每个属性以匹配参数对象来实现这一点。

我们这样做是因为 Entity Framework 会跟踪它从数据库创建的对象。传递给 `SaveChanges` 方法的对象是由 MVC 框架使用默认模型绑定器创建的，这意味着 Entity Framework 对该参数对象一无所知，因此不会对数据库执行更新。解决这个问题的方法有很多，我们采用了最简单的一种，即找到 Entity Framework *确实*知道的对应对象，并显式更新它。

另一种方法是创建一个自定义模型绑定器，该绑定器仅从仓库获取对象。这看起来可能是一种更优雅的方法，但它要求我们向仓库接口添加查找功能，以便能够通过 `ProductID` 值定位 `Product` 对象。

这种方法的缺点在于，为了绕过具体实现的限制，我们不得不向仓库的抽象定义中添加功能。如果将来我们切换仓库实现，可能会面临必须实现查找功能的风险，而新的存储技术可能并不直接支持该功能。利用 MVC 框架的灵活性来避免像 `SaveProduct` 方法中那样的变通方案可能很有诱惑力，但这样做可能会损害应用程序的设计。


#### 处理编辑 POST 请求

至此，我们准备在 `Admin` 控制器中实现 `Edit` 操作方法的一个重载，该重载将处理管理员点击 `Save` 按钮时发出的 `POST` 请求。新方法如代码清单 10-12 所示。

*代码清单 10-12. 添加处理 POST 请求的 Edit 操作方法*

```
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace SportsStore.WebUI.Controllers {

    public class AdminController : Controller {
        private IProductRepository repository;

        public AdminController(IProductRepository repo) {
            repository = repo;
        }

        public ViewResult Index() {
            return View(repository.Products);
        }

        public ViewResult Edit(int productId) {
            Product product = repository.Products
                .FirstOrDefault(p => p.ProductID == productId);
            return View(product);
        }

        [HttpPost]
        public ActionResult Edit(Product product) {
            if (ModelState.IsValid) {
                repository.SaveProduct(product);
                TempData["message"] = string.Format("{0} has been saved", product.Name);
                return RedirectToAction("Index");
            } else {
                // 数据值存在问题
                return View(product);
            }
        }
    }
}
```

我们通过读取 `ModelState.IsValid` 属性的值来检查模型绑定器是否能够验证用户提交的数据。如果一切正常，我们将更改保存到仓库，然后调用 `Index` 操作方法，将用户返回到产品列表。如果数据存在问题，我们会再次渲染 `Edit` 视图，以便用户进行更正。

在将更改保存到仓库后，我们使用 *Temp Data* 功能存储一条消息。这是一个键/值字典，类似于我们之前使用的会话数据和视图包功能。与会话数据的关键区别在于，临时数据会在 HTTP 请求结束时被删除。

请注意，我们从 `Edit` 方法返回了 `ActionResult` 类型。到目前为止，我们一直使用 `ViewResult` 类型。`ViewResult` 派生自 `ActionResult`，当你希望框架渲染视图时使用它。然而，还有其他类型的 `ActionResult` 可用，其中一种由 `RedirectToAction` 方法返回。我们在 `Edit` 操作方法中使用它来调用 `Index` 操作方法。

在这种情况下，我们不能使用 `ViewBag`，因为用户正在被重定向。`ViewBag` 在控制器和视图之间传递数据，并且其数据不能超过当前 HTTP 请求的持续时间。我们本可以使用会话数据功能，但那样消息会一直存在，直到我们显式删除它，这是我们不希望做的。因此，Temp Data 功能是完美的选择。数据被限制在单个用户的会话中（这样用户就不会看到彼此的 `TempData`），并且会一直存在直到我们读取它。我们将在重定向用户后，由操作方法渲染的视图中读取该数据。

**单元测试：编辑提交**

对于处理 `POST` 的 `Edit` 操作方法，我们需要确保模型绑定器创建的有效 `Product` 对象更新被传递给产品仓库进行保存。我们还需要检查无效的更新（即存在模型错误的情况）不会被传递给仓库。以下是测试方法：

```
[TestMethod]
public void Can_Save_Valid_Changes() {

    // 安排 - 创建模拟仓库
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    // 安排 - 创建控制器
    AdminController target = new AdminController(mock.Object);
    // 安排 - 创建一个产品
    Product product = new Product {Name = "Test"};

    // 操作 - 尝试保存产品
    ActionResult result = target.Edit(product);

    // 断言 - 检查仓库是否被调用
    mock.Verify(m => m.SaveProduct(product));
    // 断言 - 检查方法结果类型
    Assert.IsNotInstanceOfType(result, typeof(ViewResult));
}

[TestMethod]
public void Cannot_Save_Invalid_Changes() {

    // 安排 - 创建模拟仓库
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    // 安排 - 创建控制器
    AdminController target = new AdminController(mock.Object);
    // 安排 - 创建一个产品
    Product product = new Product { Name = "Test" };
    // 安排 - 向模型状态添加一个错误
    target.ModelState.AddModelError("error", "error");

    // 操作 - 尝试保存产品
    ActionResult result = target.Edit(product);

    // 断言 - 检查仓库未被调用
    mock.Verify(m => m.SaveProduct(It.IsAny<Product>()), Times.Never());
    // 断言 - 检查方法结果类型
    Assert.IsInstanceOfType(result, typeof(ViewResult));
}
```

#### 显示确认消息

我们将在 `_AdminLayout.cshtml` 布局文件中处理使用 `TempData` 存储的消息。通过在模板中处理消息，我们可以在任何使用该模板的视图中创建消息，而无需创建额外的 Razor 代码块。代码清单 10-13 显示了对该文件的更改。

*代码清单 10-13. 在布局中处理 ViewBag 消息*

```
<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <link href="~/Content/Admin.css" rel="stylesheet" type="text/css" />
    <title></title>
</head>
<body>
    <div>
        @if (TempData["message"] != null) {
            <div class="Message">@TempData["message"]</div>
        }
        @RenderBody()
    </div>
</body>
</html>
```

![Image](img/square.jpg) **提示** 像这样在模板中处理消息的好处是，用户将在保存更改后渲染的任何页面上看到该消息。目前，我们将他们返回到产品列表，但我们可以更改工作流以渲染其他视图，用户仍然会看到该消息（只要下一个视图也使用相同的布局）。

现在，我们拥有了测试编辑产品所需的所有元素。运行应用程序，导航到 `Admin/Index` URL，并进行一些编辑。点击 `Save` 按钮。您将被返回到列表视图，并且 `TempData` 消息将显示出来，如图 10-12 所示。

![Image](img/9781430242369_Fig10-12.jpg)

*图 10-12. 编辑产品并查看 TempData 消息*

如果您重新加载产品列表屏幕，该消息将消失，因为 `TempData` 在读取时会被删除。这非常方便，因为我们不希望旧消息一直存在。



### 添加模型验证

与往常一样，我们需要为模型实体添加验证规则。目前，管理员可以输入负价格或空白描述，而 SportsStore 会愉快地将这些数据存入数据库。清单 10-14 展示了我们如何像上一章为 `ShippingDetails` 类所做的那样，将数据注解属性应用于 `Product` 类。

*清单 10-14. 将验证属性应用于 Product 类*

```
using System.ComponentModel.DataAnnotations;
using System.Web.Mvc;

namespace SportsStore.Domain.Entities {

    public class Product {

        [HiddenInput(DisplayValue = false)]
        public int ProductID { get; set; }

        [Required(ErrorMessage = "请输入产品名称")]
        public string Name { get; set; }

        [DataType(DataType.MultilineText)]
        [Required(ErrorMessage = "请输入描述")]
        public string Description { get; set; }

        [Required]
        [Range(0.01, double.MaxValue, ErrorMessage = "请输入正价格")]
        public decimal Price { get; set; }

        [Required(ErrorMessage = "请指定类别")]
        public string Category { get; set; }
    }
}
```

![Image](img/square.jpg) **注意** 现在 `Product` 类中的属性数量已经少于注解数量。如果你觉得注解让类变得难以阅读，不必担心。你可以将注解移到另一个类中，并告诉 MVC 在哪里找到它们。我们将在第 23 章中展示如何做到这一点。

当我们使用 `Html.EditorForModel` 辅助方法来创建编辑 `Product` 的表单元素时，MVC 框架添加了标记并应用了 CSS 类，以便内联显示验证错误。图 10-13 展示了当你编辑产品并输入违反我们应用于 `Product` 类的验证规则的数据时，界面会如何显示。

![Image](img/9781430242369_Fig10-13.jpg)

*图 10-13. 编辑产品时的数据验证*

### 启用客户端验证

目前，我们的数据验证仅在管理员向服务器提交编辑时才会应用。大多数 Web 用户期望在输入数据出现问题时能立即得到反馈。这就是 Web 开发人员经常希望执行*客户端验证*的原因，即在浏览器中使用 JavaScript 检查数据。MVC 框架可以根据我们应用于领域模型类的数据注解来执行客户端验证。

此功能默认是启用的，但之前一直未生效，因为我们没有添加所需 JavaScript 库的链接。添加这些链接最简单的位置是在 `_AdminLayout.cshtml` 文件中，这样客户端验证就可以在使用此布局的任何页面上工作。清单 10-15 显示了对布局的更改。MVC 客户端验证功能基于 jQuery JavaScript 库，这可以从脚本文件的名称推断出来。

*清单 10-15. 导入用于客户端验证的 JavaScript 文件*

```
<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <link href="~/Content/Admin.css" rel="stylesheet" type="text/css" />
    <script src="~/Scripts/jquery-1.7.1.js"></script>
    <script src="~/Scripts/jquery.validate.min.js"></script>
    <script src="~/Scripts/jquery.validate.unobtrusive.min.js"></script>
    <title></title>
</head>
<body>
    <div>
        @if (TempData["message"] != null) {
            <div class="Message">@TempData["message"]</div>
        }
        @RenderBody()
    </div>
</body>
</html>
```

有了这些添加，客户端验证将适用于我们的管理视图。错误消息对用户的显示方式与之前相同，因为服务器验证使用的 CSS 类同样被客户端验证使用——但响应是即时的，无需向服务器发送请求。在大多数情况下，客户端验证是一个有用的功能，但如果出于某种原因你不想在客户端进行验证，则需要使用以下语句：

```
...
HtmlHelper.ClientValidationEnabled = false;
HtmlHelper.UnobtrusiveJavaScriptEnabled = false;
...
```

如果你将这些语句放在视图或控制器中，则仅对当前操作禁用客户端验证。你可以通过在 `Global.asax` 的 `Application_Start` 方法中使用这些语句，或者向 `Web.config` 文件添加值来为整个应用程序禁用客户端验证，如下所示：

```
...
<configuration>
    <appSettings>
        <add key="ClientValidationEnabled" value="false"/>
        <add key="UnobtrusiveJavaScriptEnabled" value="false"/>
    </appSettings>
</configuration>
...
```

### 创建新产品

接下来，我们将实现 `Create` 操作方法，即产品列表页面中“添加新产品”链接所指定的方法。这将允许管理员向产品目录中添加新项目。添加创建新产品的功能只需要对我们的应用程序进行一处小的添加和一处小的修改。这是一个经过深思熟虑的 MVC 应用程序强大性和灵活性的绝佳示例。首先，将清单 10-16 中所示的 `Create` 方法添加到 `AdminController` 类中。

*清单 10-16. 向 Admin 控制器添加 Create 操作方法*

```
...
public ViewResult Create() {
    return View("Edit", new Product());
}
...
```

`Create` 方法不渲染其默认视图。相反，它指定应使用 `Edit` 视图。一个操作方法使用通常与另一个视图关联的视图是完全允许的。在这种情况下，我们注入一个新的 `Product` 对象作为视图模型，以便 `Edit` 视图填充空字段。

这就引出了我们的修改。我们通常期望表单回发到渲染它的操作，这也是 `Html.BeginForm` 在生成 HTML 表单时默认假设的行为。然而，这对我们的 `Create` 方法不起作用，因为我们希望表单回发到 `Edit` 操作，以便我们可以保存新创建的产品数据。为了解决这个问题，我们可以使用 `Html.BeginForm` 辅助方法的重载版本来指定在 `Edit` 视图中生成的表单的目标是 `Admin` 控制器的 `Edit` 操作方法，如清单 10-17 所示，该清单说明了我们对 `Views/Admin/Edit.cshtml` 视图文件所做的更改。

*清单 10-17. 为表单显式指定操作方法及控制器*

```
@model SportsStore.Domain.Entities.Product

@{
    ViewBag.Title = "管理: 编辑 " + @Model.Name;
    Layout = "~/Views/Shared/_AdminLayout.cshtml";
}

<h1>编辑 @Model.Name</h1>

@using (Html.BeginForm("Edit", "Admin")) {
    @Html.EditorForModel()
    <input type="submit" value="保存" />
    @Html.ActionLink("取消并返回列表", "Index")
}
```

现在，无论哪个操作渲染了表单，表单都将始终提交到 `Edit` 操作。我们可以通过单击“添加新产品”链接并填写详细信息来创建产品，如图 10-14 所示。

![Image](img/9781430242369_Fig10-14.jpg)

*图 10-14. 向目录中添加新产品*



#### 删除产品

添加对删除项目的支持相当简单。首先，我们在 `IProductRepository` 接口中添加一个新方法，如代码清单 10-18 所示。

*代码清单 10-18\. 添加删除产品的方法*

```
using System.Linq;
using SportsStore.Domain.Entities;

namespace SportsStore.Domain.Abstract {
    public interface IProductRepository {

        IQueryable<Product> Products { get; }

        void SaveProduct(Product product);

        Product DeleteProduct(int productID);
    }
}
```

接下来，我们在 Entity Framework 仓储类 `EFProductRepository` 中实现该方法，如代码清单 10-19 所示。

*代码清单 10-19\. 在 Entity Framework 仓储类中实现删除支持*

```
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using System.Linq;

namespace SportsStore.Domain.Concrete {

    public class EFProductRepository : IProductRepository {
        private EFDbContext context = new EFDbContext();

        public IQueryable<Product> Products {
            get { return context.Products; }
        }

        public void SaveProduct(Product product) {

            if (product.ProductID == 0) {
                context.Products.Add(product);
            } else {
                Product dbEntry = context.Products.Find(product.ProductID);
                if (dbEntry != null) {
                    dbEntry.Name = product.Name;
                    dbEntry.Description = product.Description;
                    dbEntry.Price = product.Price;
                    dbEntry.Category = product.Category;
                }
            }
            context.SaveChanges();
        }

        public Product DeleteProduct(int productID) {
            Product dbEntry = context.Products.Find(productID);
            if (dbEntry != null) {
                context.Products.Remove(dbEntry);
                context.SaveChanges();
            }
            return dbEntry;
        }
    }
}
```

最后一步是在 `Admin` 控制器中实现一个 `Delete` 操作方法。该操作方法应仅支持 `POST` 请求，因为删除对象不是幂等操作。正如我们将在第 14 章中解释的，浏览器和缓存可以在未经用户明确同意的情况下自由发起 `GET` 请求，因此我们必须小心避免因 `GET` 请求而导致的更改。代码清单 10-20 展示了新的操作方法。

*代码清单 10-20\. Delete 操作方法*

```
...
[HttpPost]
public ActionResult Delete(int productId) {
    Product deletedProduct = repository.DeleteProduct(productId);
    if (deletedProduct != null) {
        TempData["message"] = string.Format("{0} was deleted",
            deletedProduct.Name);
    }
    return RedirectToAction("Index");
}
...
```

**单元测试：删除产品**

我们想要测试 `Delete` 操作方法的基本行为：当传入一个有效的 `ProductID` 作为参数时，该操作方法会调用仓储的 `DeleteProduct` 方法，并传入正确的 `ProductID` 值进行删除。以下是测试代码：

```
... [TestMethod]
public void Can_Delete_Valid_Products() {

    // 准备 - 创建一个产品
    Product prod = new Product { ProductID = 2, Name = "Test" };

    // 准备 - 创建模拟仓储
    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        prod,
        new Product {ProductID = 3, Name = "P3"},
    }.AsQueryable());

    // 准备 - 创建控制器
    AdminController target = new AdminController(mock.Object);

    // 执行 - 删除产品
    target.Delete(prod.ProductID);

    // 断言 - 确保仓储的删除方法被调用，并传入了正确的产品
    mock.Verify(m => m.DeleteProduct(prod.ProductID));
}
...
```

你可以通过点击产品列表页面中的任意一个 `Delete` 按钮来查看新功能的效果，如图 10-15 所示。如图所示，我们利用 `TempData` 变量在从目录中删除产品时显示一条消息。

![图片](img/9781430242369_Fig10-15.jpg)

*图 10-15\. 从目录中删除产品*

### 总结

在本章中，我们介绍了管理功能，并向你展示了如何实现 CRUD 操作，使管理员能够从仓储中创建、读取、更新和删除产品。在下一章中，我们将展示如何保护管理功能，使其不对所有用户开放，并添加最后的润色以完成 SportsStore 的功能。

## 第 11 章

![图片](img/3squ.jpg)

## SportsStore：安全与最终完善

在上一章中，我们添加了对 SportsStore 应用程序的管理支持，你可能已经注意到，如果现在部署该应用程序，任何人都能够修改产品目录。别人只需要知道管理功能可通过 `Admin/Index` URL 访问即可。在本章中，我们将向你展示如何通过密码保护整个 `Admin` 控制器的访问权限，来防止无关人员使用管理功能。

完成安全设置后，我们将通过添加产品图片支持来完善 SportsStore 应用程序。这看起来可能是一个简单的功能，但它需要一些有趣的 MVC 技术。



### 保护管理控制器

由于 ASP.NET MVC 构建在 ASP.NET 核心平台之上，我们可以使用 ASP.NET 表单身份验证功能，这是一个用于跟踪登录用户的通用系统。但对于我们的示例应用程序，我们将仅向您展示如何设置最基本的配置。

如果您打开 `Web.config` 文件（位于项目根目录中的那个），您将能够找到一个名为 `authentication` 的节，如下所示：

```
...
<authentication mode="Forms">
    <forms loginUrl="~/Account/Login" timeout="2880"/>
</authentication>
...
```

如您所见，在使用 `Basic` 模板创建的 MVC 应用程序中，表单身份验证是自动启用的。`loginUrl` 属性告诉 ASP.NET 当用户需要验证身份时应被重定向到哪个 URL——在本例中，是 `~/Account/Login` 页面。`timeout` 属性指定用户在登录后保持身份验证状态的时间长度。默认情况下，这是 48 小时（2880 分钟）。

![Image](img/square.jpg) **注意** 表单身份验证的主要替代方案是 *Windows 身份验证*，它使用操作系统凭据来识别用户。如果您正在部署 Intranet 应用程序，并且所有用户都在同一个 Windows 域中，这是一个很好的功能，但它不适用于 Internet 应用程序。

如果您使用 `Internet Application` 或 `Mobile Application` 选项创建 MVC 应用程序项目，Visual Studio 将自动创建一个 `AccountController` 类，该类将使用 ASP.NET *成员资格* 功能处理身份验证请求。

我们在创建 `SportStore.WebUI` 项目时选择了 `Basic` 选项，这意味着在 `Web.config` 文件中启用了表单身份验证，但我们需要负责创建处理身份验证的控制器。这意味着我们可以实现任何我们选择的身份验证模型，这很有用，因为对于我们的示例项目来说，ASP.NET 成员资格功能过于复杂，而一个更简单的身份验证就足以介绍 MVC 安全功能了。

首先，我们将创建一个用户名和密码，用于授予对 SportsStore 管理功能的访问权限。清单 11-1 显示了对 `Web.config` 文件中身份验证节所做的更改。

*清单 11-1. 定义用户名和密码*

```
...
<authentication mode="Forms">
  <forms loginUrl="~/Account/Login" timeout="2880">
    <credentials passwordFormat="Clear">
      <user name="admin" password="secret" />
    </credentials>
  </forms>
</authentication>
...
```

我们保持事情非常简单，并在 `Web.config` 文件中硬编码了一个用户名（`admin`）和密码（`secret`）。本章的重点是将基本安全性应用于 MVC 应用程序，因此硬编码的凭据非常适合我们。

![Image](img/square.jpg) **警告** 显然，我们不建议在具有如此基本安全级别的真实应用程序中部署。我们只是想演示核心 MVC 框架的安全功能，而静态和硬编码的密码对于实际项目来说是不够的。

#### 使用筛选器应用授权

MVC 框架有一个名为 *筛选器* 的强大功能。这些是您可以应用于操作方法或控制器类的 .NET 属性。它们在处理请求时引入额外的逻辑。有不同类型的筛选器可用，您也可以创建自己的自定义筛选器，我们将在第 16 章中解释。目前我们感兴趣的筛选器是默认的授权筛选器 `Authorize`。我们将把它应用于 `AdminController` 类，如清单 11-2 所示。

*清单 11-2. 向控制器类添加 Authorize 属性*

```
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace SportsStore.WebUI.Controllers {

    [Authorize]
    public class AdminController : Controller {
        private IProductRepository repository;

        public AdminController(IProductRepository repo) {
            repository = repo;
        }

// ...为简洁起见，省略了操作方法...
    }
}
```

当不带任何参数应用时，`Authorize` 属性会在用户通过身份验证后授予对控制器操作方法的访问权限。这意味着，如果您通过了身份验证，您将自动被授权使用管理功能。这对于 SportsStore 来说很好，因为这里只有一组受限的操作方法和一个用户。

![Image](img/square.jpg) **注意** 您可以将筛选器应用于单个操作方法或控制器。当您将筛选器应用于控制器时，其效果等同于将其应用于控制器类中的每个操作方法。在清单 11-2 中，我们将 `Authorize` 筛选器应用于该类，因此 `Admin` 控制器中的所有操作方法仅对经过身份验证的用户可用。

您可以通过运行应用程序并导航到 `/Admin/Index` URL 来查看 `Authorize` 筛选器的效果。您将看到一个类似于图 11-1 所示的错误。

![Image](img/9781430242369_Fig11-01.jpg)

*图 11-1. Authorize 筛选器的效果*

当您尝试访问 `Admin` 控制器的 `Index` 操作方法时，MVC 框架会检测到 `Authorize` 筛选器。由于您尚未通过身份验证，您将被重定向到 `Web.config` 表单身份验证节中指定的 URL：`/Account/Login`。我们尚未创建 `Account` 控制器——这正是导致图中所示错误的原因——但 MVC 框架尝试实例化 `AccountController` 类这一事实表明 `Authorize` 属性正在工作。



#### 创建身份验证提供程序

使用表单身份验证功能需要调用 `System.Web.Security.FormsAuthentication` 类的两个静态方法：

- `Authenticate` 方法用于验证用户提供的凭据。
- `SetAuthCookie` 方法向浏览器响应中添加一个 Cookie，这样用户就不需要在每次发出请求时都进行身份验证。

在操作方法中调用静态方法的问题在于，这会使控制器的单元测试变得困难。诸如 Moq 之类的模拟框架只能模拟实例成员。出现此问题的原因是 `FormsAuthentication` 类的设计早于 MVC 对单元测试友好的设计。

解决此问题的最佳方法是使用接口将控制器与包含静态方法的类解耦，这样做还有一个额外的好处，即符合更广泛的 MVC 设计模式，并且以后更容易切换到不同的身份验证系统。

我们首先定义身份验证提供程序接口。在 `SportsStore.WebUI` 项目的 `Infrastructure` 文件夹中创建一个名为 `Abstract` 的新文件夹，并添加一个名为 `IAuthProvider` 的新接口。该接口的内容如清单 11-3 所示。

*清单 11-3\. IAuthProvider 接口*

```
namespace SportsStore.WebUI.Infrastructure.Abstract {
    public interface IAuthProvider {

        bool Authenticate(string username, string password);
    }
}
```

现在，我们可以创建此接口的一个实现，作为 `FormsAuthentication` 类静态方法的包装器。在 `Infrastructure` 中再创建一个新文件夹——这次命名为 `Concrete`——并创建一个名为 `FormsAuthProvider` 的新类。此类的内容如清单 11-4 所示。

*清单 11-4\. FormsAuthProvider 类*

```
using System.Web.Security;
using SportsStore.WebUI.Infrastructure.Abstract;

namespace SportsStore.WebUI.Infrastructure.Concrete {

    public class FormsAuthProvider : IAuthProvider {

        public bool Authenticate(string username, string password) {

            bool result = FormsAuthentication.Authenticate(username, password);
            if (result) {
                FormsAuthentication.SetAuthCookie(username, false);
            }
            return result;
        }
    }
}
```

`Authenticate` 方法的实现调用了我们原本希望排除在控制器之外的静态 `FormsAuthentication` 方法。最后一步是在 `NinjectControllerFactory` 类的 `AddBindings` 方法中注册 `FormsAuthProvider`，如清单 11-5 所示（更改部分以粗体显示）。

*清单 11-5\. 添加身份验证提供程序的 Ninject 绑定*

```
using System;
using System.Web.Mvc;
using System.Web.Routing;
using Ninject;
using SportsStore.Domain.Entities;
using SportsStore.Domain.Abstract;
using System.Collections.Generic;
using System.Linq;
using Moq;
using SportsStore.Domain.Concrete;
using System.Configuration;
using SportsStore.WebUI.Infrastructure.Abstract;
using SportsStore.WebUI.Infrastructure.Concrete;

namespace SportsStore.WebUI.Infrastructure {

    public class NinjectControllerFactory : DefaultControllerFactory {
        private IKernel ninjectKernel;

        public NinjectControllerFactory() {
            ninjectKernel = new StandardKernel();
            AddBindings();
        }

        protected override IController GetControllerInstance(RequestContext
            requestContext, Type controllerType) {

            return controllerType == null
                ? null
                : (IController)ninjectKernel.Get(controllerType);
        }

        private void AddBindings() {
            ninjectKernel.Bind<IProductRepository>().To<EFProductRepository>();

            EmailSettings emailSettings = new EmailSettings {
                WriteAsFile = bool.Parse(ConfigurationManager
                    .AppSettings["Email.WriteAsFile"] ?? "false")
            };

            ninjectKernel.Bind<IOrderProcessor>()
                .To<EmailOrderProcessor>()
                .WithConstructorArgument("settings",emailSettings);

            ninjectKernel.Bind<IAuthProvider>().To<FormsAuthProvider>();
        }
    }
}
```

#### 创建 Account 控制器

下一个任务是创建 `Account` 控制器和 `Web.config` 文件中引用的 `Login` 操作方法。实际上，我们将创建两个版本的 `Login` 方法。第一个将呈现一个包含登录提示的视图，另一个将在用户提交凭据时处理 `POST` 请求。

首先，我们将创建一个视图模型类，用于在控制器和视图之间传递数据。在 `SportsStore.WebUI` 项目的 `Models` 文件夹中添加一个名为 `LoginViewModel` 的新类，并编辑其内容，使其与清单 11-6 一致。

*清单 11-6\. LoginViewModel 类*

```
using System.ComponentModel.DataAnnotations;

namespace SportsStore.WebUI.Models {

    public class LoginViewModel {
        [Required]
        public string UserName { get; set; }

        [Required]
        [DataType(DataType.Password)]
        public string Password { get; set; }
    }
}
```

此类包含用户名和密码的属性，并使用数据注解特性指定这两个值都是必需的。此外，我们使用 `DataType` 特性来告知 MVC 框架我们希望如何显示 `Password` 属性的编辑器。

鉴于只有两个属性，您可能会倾向于不使用视图模型，而依赖 `ViewBag` 将数据传递给视图。然而，定义视图模型是一种良好的实践，这样可以确保从控制器传递到视图以及从模型绑定器传递到操作方法的数类型保持一致。这使我们能够更轻松地使用模板视图辅助方法。

接下来，创建一个名为 `AccountController` 的新控制器，如清单 11-7 所示。

*清单 11-7\. AccountController 类*

```
using System.Web.Mvc;
using SportsStore.WebUI.Infrastructure.Abstract;
using SportsStore.WebUI.Models;

namespace SportsStore.WebUI.Controllers {

    public class AccountController : Controller {
        IAuthProvider authProvider;

        public AccountController(IAuthProvider auth) {
            authProvider = auth;
        }

        public ViewResult Login() {
            return View();
        }

        [HttpPost]
        public ActionResult Login(LoginViewModel model, string returnUrl) {

            if (ModelState.IsValid) {
                if (authProvider.Authenticate(model.UserName, model.Password)) {
                    return Redirect(returnUrl ?? Url.Action("Index", "Admin"));
                } else {
                    ModelState.AddModelError("", "用户名或密码不正确");
                    return View();
                }
            } else {
                return View();
            }
        }
    }
}
```



#### 创建视图

在 `Account` 控制器类中，右键单击某个操作方法，然后从弹出菜单中选择 `添加` `视图`。创建一个名为 `Login` 的强类型视图，并使用 `LoginViewModel` 作为视图模型类型，如图 11-2 所示。勾选使用布局的选项，并选择 `_AdminLayout.cshtml` 文件。

![图片](img/9781430242369_Fig11-02.jpg)

*图 11-2. 添加 Login 视图*

点击 `添加` 按钮创建视图，并编辑标记，使其与清单 11-8 一致。

*清单 11-8. Login 视图*

```
@model SportsStore.WebUI.Models.LoginViewModel

@{
    ViewBag.Title = "Admin: Log In";
    Layout = "~/Views/Shared/_AdminLayout.cshtml";
}

<h1>Log In</h1>

<p>Please log in to access the administrative area:</p>
@using(Html.BeginForm()) {
    @Html.ValidationSummary(true)
    @Html.EditorForModel()
    <p><input type="submit" value="Log in" /></p>
}
```

启动应用程序并导航到 `/Admin/Index` URL，即可看到视图的显示效果，如图 11-3 所示。

![图片](img/9781430242369_Fig11-03.jpg)

*图 11-3. Login 视图*

`DataType` 属性使 MVC 框架将 `Password` 属性的编辑器呈现为 HTML 密码输入元素，这意味着密码中的字符不可见。我们应用于视图模型属性的 `Required` 属性通过客户端验证强制执行（我们在第 10 章的 `_AdminLayout.cshtml` 文件中包含了所需的 JavaScript 库）。用户只有在提供了用户名和密码后才能提交表单，而当我们调用 `FormsAuthentication.Authenticate` 方法时，会在服务器端执行身份验证。

![图片](img/square.jpg) **警告** 通常，使用客户端数据验证是个好主意。它可以减轻服务器的一些工作负担，并让用户立即获得关于所提供数据的反馈。但是，不应尝试在客户端执行身份验证，因为这通常需要将有效凭据发送到客户端，以便用于检查用户输入的用户名和密码，或者至少信任客户端关于是否成功通过身份验证的报告。身份验证必须始终在服务器端完成。

当收到错误的凭据时，我们会向 `ModelState` 添加一个错误，并重新呈现视图。这会使我们的消息显示在验证摘要区域中，我们通过在视图中调用 `Html.ValidationSummary` 辅助方法创建了该区域。

![图片](img/square.jpg) **注意** 请注意，我们在清单 11-8 中调用 `Html.ValidationSummary` 辅助方法时，将 `bool` 参数值设置为 `true`。这样做可以排除任何属性验证消息的显示。如果我们没有这样做，任何属性验证错误都会在摘要区域以及相应的输入元素旁边重复显示。

#### 单元测试：身份验证

测试 `Account` 控制器需要检查两种行为：当提供有效凭据时，用户应通过身份验证；当提供无效凭据时，用户应*不*通过身份验证。我们可以通过创建 `IAuthProvider` 接口的模拟实现，并检查控制器 `Login` 方法结果的类型和性质来执行这些测试。我们在名为 `AdminSecurityTests.cs` 的新单元测试文件中创建了以下测试：

```
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Moq;
using SportsStore.WebUI.Controllers;
using SportsStore.WebUI.Infrastructure.Abstract;
using SportsStore.WebUI.Models;
using System.Web.Mvc;

namespace SportsStore.UnitTests {
    [TestClass]
    public class AdminSecurityTests {

        [TestMethod]
        public void Can_Login_With_Valid_Credentials() {

            // 安排 - 创建一个模拟的身份验证提供程序
            Mock<IAuthProvider> mock = new Mock<IAuthProvider>();
            mock.Setup(m => m.Authenticate("admin", "secret")).Returns(true);

            // 安排 - 创建视图模型
            LoginViewModel model = new LoginViewModel {
                UserName = "admin",
                Password = "secret"
            };

            // 安排 - 创建控制器
            AccountController target = new AccountController(mock.Object);

            // 操作 - 使用有效凭据进行身份验证
            ActionResult result = target.Login(model, "/MyURL");

            // 断言
            Assert.IsInstanceOfType(result, typeof(RedirectResult));
            Assert.AreEqual("/MyURL", ((RedirectResult)result).Url);
        }

        [TestMethod]
        public void Cannot_Login_With_Invalid_Credentials() {

            // 安排 - 创建一个模拟的身份验证提供程序
            Mock<IAuthProvider> mock = new Mock<IAuthProvider>();
            mock.Setup(m => m.Authenticate("badUser", "badPass")).Returns(false);

            // 安排 - 创建视图模型
            LoginViewModel model = new LoginViewModel {
                UserName = "badUser",
                Password = "badPass"
            };

            // 安排 - 创建控制器
            AccountController target = new AccountController(mock.Object);

            // 操作 - 使用有效凭据进行身份验证
            ActionResult result = target.Login(model, "/MyURL");

            // 断言
            Assert.IsInstanceOfType(result, typeof(ViewResult));
            Assert.IsFalse(((ViewResult)result).ViewData.ModelState.IsValid);
        }
    }
}
```

这样就保护了 SportsStore 管理功能。用户只有在提供了有效凭据并收到 cookie（该 cookie 将附加到后续请求中）后，才能访问这些功能。

### 图片上传

我们将通过一些更复杂的功能来完善 SportsStore 的用户体验。我们将为管理员添加上传产品图片的功能，并将图片存储在数据库中，以便在产品目录中显示。

#### 扩展数据库

打开 Visual Studio 的 `数据库资源管理器` 窗口，导航到我们在第 7 章 创建的数据库中的 `Products` 表。数据连接的名称可能已更改为 `EFDbContext`，这是我们在第 7 章 的 `Web.config` 文件中为连接指定的名称。Visual Studio 在重命名连接时有时会不一致，因此您可能还会看到创建连接时显示的原始名称。

右键单击该表，然后从弹出菜单中选择 `打开表定义`。添加图 11-4 中所示的两个新列的定义。确保正确设置列的详细信息，并且不要忘记为两个新列勾选 `允许 Null 值` 选项。

![图片](img/9781430242369_Fig11-04.jpg)

*图 11-4. 向 Products 表添加新列*

点击 `更新` 按钮，以便 Visual Studio 计算出需要发送到数据库以更新数据库的 SQL 语句，这些语句将显示在“预览数据库更新”对话框中，如图 11-5 所示。

![图片](img/9781430242369_Fig11-05.jpg)

*图 11-5. 数据库更新预览*

点击 `更新数据库` 按钮，在数据库中创建新列。



#### 增强领域模型

我们需要在 `SportsStore.Domain` 项目的 `Products` 类中添加两个新字段，这两个字段与我们添加到数据库中的列相对应。新增内容以粗体显示在清单 11-9 中。

*清单 11-9\. 向 Product 类添加属性*

```
using System.ComponentModel.DataAnnotations;
using System.Web.Mvc;

namespace SportsStore.Domain.Entities {

    public class Product {

        [HiddenInput(DisplayValue=false)]
        public int ProductID { get; set; }

        [Required(ErrorMessage = "Please enter a product name")]
        public string Name { get; set; }

        [Required(ErrorMessage = "Please enter a description")]
        [DataType(DataType.MultilineText)]
        public string Description { get; set; }

        [Required]
        [Range(0.01, double.MaxValue, ErrorMessage = "Please enter a positive price")]
        public decimal Price { get; set; }

        [Required(ErrorMessage = "Please specify a category")]
        public string Category { get; set; }

        public byte[] ImageData { get; set; }

        [HiddenInput(DisplayValue = false)]
        public string ImageMimeType { get; set; }
    }
}
```

我们不希望 MVC 框架在为我们渲染编辑器时显示这两个新属性。为此，我们在 `ImageMimeType` 属性上使用了 `HiddenInput` 特性。我们无需对 `ImageData` 属性做任何处理，因为框架不会为字节数组渲染编辑器。它只对“简单”类型（例如 `int`、`string`、`DateTime` 等）执行此操作。

![Image](img/square.jpg) **警告** 请确保你添加到 `Product` 类中的属性名称与你添加到数据库中的新列名称完全一致。

#### 创建上传用户界面元素

下一步是添加对处理文件上传的支持。这涉及创建一个管理员可以用来上传图片的 UI。修改 `Views/Admin/Edit.cshtml` 视图，使其与清单 11-10 一致（新增内容以粗体显示）。

*清单 11-10\. 添加对图片的支持*

```
@model SportsStore.Domain.Entities.Product

@{
    ViewBag.Title = "Admin: Edit " + @Model.Name;
    Layout = "~/Views/Shared/_AdminLayout.cshtml";
}

<h1>Edit @Model.Name</h1>

@using (Html.BeginForm("Edit", "Admin",
    FormMethod.Post, new { enctype = "multipart/form-data" })) {

    @Html.EditorForModel()

    <div class="editor-label">Image</div>
    <div class="editor-field">
        @if (Model.ImageData == null) {
            @:None
        } else {
            <img width="150" height="150"
                src="@Url.Action("GetImage", "Product", new { Model.ProductID })" />
        }
        <div>Upload new image: <input type="file" name="Image" /></div>
    </div>

    <input type="submit" value="Save" />
    @Html.ActionLink("Cancel and return to List", "Index")
}
```

你可能已经知道，只有当 HTML `form` 元素将 `enctype` 值定义为 `multipart/form-data` 时，Web 浏览器才能正确上传文件。换句话说，要成功上传，`form` 元素必须如下所示：

```
<form action="/Admin/Edit" enctype="multipart/form-data" method="post">
...
</form>
```

如果没有 `enctype` 属性，浏览器将只传输文件名而不传输其内容，这对我们毫无用处。为了确保出现 `enctype` 属性，我们必须使用 `Html.BeginForm` 辅助方法的一个重载，该重载允许我们指定 HTML 属性，如下所示：

```
...
@using (Html.BeginForm("Edit", "Admin", FormMethod.Post,
new { enctype = "multipart/form-data" })) {
...
```

请注意，如果正在显示的 `Product` 具有非 `null` 的 `ImageData` 属性值，我们会添加一个 `img` 元素，并将其 `src` 设置为调用 `Product` 控制器的 `GetImage` 操作方法的结果。我们稍后将实现此功能。

#### 将图片保存到数据库

我们需要增强 `AdminController` 类中 `Edit` 操作方法的 `POST` 版本，以便获取上传到我们的图片数据并将其保存到数据库中。清单 11-11 显示了所需的更改。

*清单 11-11\. 在 AdminController 类中处理图片数据*

```
...
[HttpPost]
public ActionResult Edit(Product product, HttpPostedFileBase image) {
    if (ModelState.IsValid) {
        if (image != null) {
            product.ImageMimeType = image.ContentType;
            product.ImageData = new byte[image.ContentLength];
            image.InputStream.Read(product.ImageData, 0, image.ContentLength);
        }
        repository.SaveProduct(product);
        TempData["message"] = string.Format("{0} has been saved", product.Name);
        return RedirectToAction("Index");
    } else {
        // there is something wrong with the data values
        return View(product);
    }
}
...
```

我们为 `Edit` 方法添加了一个新参数，MVC 框架使用该参数将上传的文件数据传递给我们。我们检查参数值是否为 `null`；如果不是，我们将数据和 MIME 类型从参数复制到 `Product` 对象，以便将其保存到数据库。

![Image](img/square.jpg) **注意** 你需要更新单元测试，以反映清单 11-11 中的新参数。提供一个 `null` 参数值即可满足编译器要求。

我们还必须更新 `SportsStore.Domain` 项目中的 `EFProductRepository` 类，以确保分配给 `ImageData` 和 `ImageMimeType` 属性的值存储在数据库中。清单 11-12 显示了 `SaveProduct` 方法所需的更改。

*清单 11-12\. 确保图片值存储在数据库中*

```
...
public void SaveProduct(Product product) {

    if (product.ProductID == 0) {
        context.Products.Add(product);
    } else {
        Product dbEntry = context.Products.Find(product.ProductID);
        if (dbEntry != null) {
            dbEntry.Name = product.Name;
            dbEntry.Description = product.Description;
            dbEntry.Price = product.Price;
            dbEntry.Category = product.Category;
            dbEntry.ImageData = product.ImageData;
            dbEntry.ImageMimeType = product.ImageMimeType;
        }
    }
    context.SaveChanges();
}
...
```



#### 实现 `GetImage` 操作方法

在列表 11-10 中，我们添加了一个 `img` 元素，其内容通过 `GetImage` 操作方法获取。我们将实现此方法，以便能够显示数据库中包含的图像。列表 11-13 展示了我们添加到 `ProductController` 类中的方法。

*列表 11-13\. `GetImage` 操作方法*

```
...
public FileContentResult GetImage(int productId) {
    Product prod = repository.Products.FirstOrDefault(p => p.ProductID == productId);
    if (prod != null) {
        return File(prod.ImageData, prod.ImageMimeType);
    } else {
        return null;
    }
}
...
```

此方法尝试查找与参数指定的 ID 匹配的产品。当我们要向客户端浏览器返回文件时，操作方法会返回 `FileContentResult` 类，并通过基控制器类的 `File` 方法创建其实例。我们将在第 15 章中讨论可以从操作方法返回的不同类型的结果。

**单元测试：检索图像**

我们希望确保 `GetImage` 方法从存储库中返回正确的 MIME 类型，并确保当我们请求一个不存在的产品 ID 时不返回任何数据。以下是我们创建的测试方法，并添加到了一个名为 `ImageTests.cs` 的新单元测试文件中：

```
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Moq;
using SportsStore.Domain.Abstract;
using SportsStore.Domain.Entities;
using SportsStore.WebUI.Controllers;
using System.Linq;
using System.Web.Mvc;

namespace SportsStore.UnitTests {
    [TestClass]
    public class ImageTests {

        [TestMethod]
        public void Can_Retrieve_Image_Data() {

            // 准备 - 创建一个包含图像数据的产品
            Product prod = new Product {
                ProductID = 2,
                Name = "Test",
                ImageData = new byte[] { },
                ImageMimeType = "image/png"
            };

            // 准备 - 创建模拟存储库
            Mock<IProductRepository> mock = new Mock<IProductRepository>();
            mock.Setup(m => m.Products).Returns(new Product[] {
                new Product {ProductID = 1, Name = "P1"},
                prod,                            
                new Product {ProductID = 3, Name = "P3"}
            }.AsQueryable());

            // 准备 - 创建控制器
            ProductController target = new ProductController(mock.Object);

            // 执行 - 调用 GetImage 操作方法
            ActionResult result = target.GetImage(2);

            // 断言
            Assert.IsNotNull(result);
            Assert.IsInstanceOfType(result, typeof(FileResult));
            Assert.AreEqual(prod.ImageMimeType, ((FileResult)result).ContentType);
        }

        [TestMethod]
        public void Cannot_Retrieve_Image_Data_For_Invalid_ID() {

            // 准备 - 创建模拟存储库
            Mock<IProductRepository> mock = new Mock<IProductRepository>();
            mock.Setup(m => m.Products).Returns(new Product[] {
                new Product {ProductID = 1, Name = "P1"},
                new Product {ProductID = 2, Name = "P2"}
            }.AsQueryable());

            // 准备 - 创建控制器
            ProductController target = new ProductController(mock.Object);

            // 执行 - 调用 GetImage 操作方法
            ActionResult result = target.GetImage(100);

            // 断言
            Assert.IsNull(result);
        }
    }
}
```

当处理有效的产品 ID 时，我们检查是否从操作方法中获得了 `FileResult` 结果，并且内容类型是否与模拟数据中的类型匹配。`FileResult` 类不允许我们访问文件的二进制内容，因此我们只能满足于一个不太完美的测试。当我们请求一个无效的产品 ID 时，我们只需检查结果是否为 `null`。

现在，管理员可以为产品上传图像。你可以通过启动应用程序，导航到 `/Admin/Index` URL 并编辑其中一个产品来亲自尝试。图 11-6 展示了一个示例。

![Image](img/9781430242369_Fig11-06.jpg)

*图 11-6\. 向产品列表添加图像*

#### 显示产品图像

剩下的工作就是在产品目录中，将图像与产品描述一起显示出来。编辑 `Views/Shared/ProductSummary.cshtml` 视图，以反映列表 11-14 中以粗体显示的更改。

*列表 11-14\. 在产品目录中显示图像*

```
@model SportsStore.Domain.Entities.Product

<div class="item">

    @if (Model.ImageData != null) {
        <div style="float:left;margin-right:20px">
            <img width="75" height="75" src="@Url.Action("GetImage", "Product",
                new { Model.ProductID })" />
        </div>
    }

    <h3>@Model.Name</h3>
    @Model.Description

    <div class="item">

    @using(Html.BeginForm("AddToCart", "Cart")) {
        @Html.HiddenFor(x => x.ProductID)
        @Html.Hidden("returnUrl", Request.Url.PathAndQuery)
        <input type="submit" value="+ 加入购物车" />
    }

    </div>

    <h4>@Model.Price.ToString("c")</h4>
</div>
```

完成这些更改后，当客户浏览目录时，他们将看到图像作为产品描述的一部分显示出来，如图 11-7 所示。

![Image](img/9781430242369_Fig11-07.jpg)

*图 11-7\. 显示产品图像*

### 总结

在本章及之前的章节中，我们演示了如何使用 ASP.NET MVC 框架创建一个真实的电子商务应用程序。这个扩展示例介绍了该框架的许多关键特性：控制器、操作方法、路由、视图、模型绑定、元数据、验证、布局、身份验证等等。你还了解了如何使用与 MVC 相关的一些关键技术，包括实体框架、Ninject、Moq 以及 Visual Studio 对单元测试的支持。

我们最终得到了一个具有清晰、面向组件架构的应用程序，它分离了各种关注点，留下了一个易于扩展和维护的代码库。本书的第二部分将深入探讨每个 MVC 框架组件，为你提供其功能的完整指南。

## 第 2 部分

## ASP.NET MVC 4 详解

到目前为止，你已经了解了 ASP.NET MVC 框架存在的原因，并对其架构和底层设计目标有了深入理解。通过构建一个真实的电子商务应用程序，你已经对它进行了充分且长时间的测试。现在是时候打开引擎盖，揭示框架机制的完整细节了。

在本书的第 2 部分中，我们将探讨细节。我们将从探索 ASP.NET MVC 应用程序的结构以及请求的处理方式开始。然后，我们将重点关注各个特性，例如路由（第 13 章和第 14 章）、控制器和操作（第 15 章至第 17 章）、MVC 视图和辅助系统（第 18 章至第 21 章），以及 MVC 与领域模型协同工作的方式（第 22 章和第 23 章）。

在本书的最后几章中，我们将向你展示使客户端开发更轻松的 MVC 框架特性（第 24 章和第 25 章），并展示如何准备和部署 MVC 框架应用程序（第 26 章）。

## 第 12 章

![Image](img/3squ.jpg)



