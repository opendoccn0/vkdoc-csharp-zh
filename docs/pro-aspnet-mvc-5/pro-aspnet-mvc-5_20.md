# 第 6 章

![image](img/frontdot.jpg)

## MVC 的基本工具

在本章中，我将介绍三种应该成为每个 MVC 程序员武器库一部分的工具：依赖注入（DI）容器、单元测试框架和模拟工具。

我为本书选择了这三种工具的具体实现，但每种工具都有许多替代方案。如果你无法适应我使用的工具，请不要担心。市面上有如此多的选择，你一定能找到适合你思维和工作流程的工具。



正如我在第 3 章中提到的，`Ninject`是我首选的 DI 容器。它简单、优雅且易于使用。虽然市面上有更复杂的替代方案，但我喜欢`Ninject`只需最少配置就能工作的方式。如果你不喜欢`Ninject`，我推荐尝试微软的替代方案`Unity`。

在单元测试方面，我将使用 Visual Studio 内置的测试工具。我以前使用过`NUnit`（一个流行的.NET 单元测试框架），但微软大力改进了 Visual Studio 中的单元测试支持，现在已将其包含在免费的 Visual Studio 版本中。结果是一个与 IDE 其他部分紧密集成的单元测试框架，而且实际上已经变得相当不错。

我选择的第三个工具是`Moq`，这是一个模拟工具包。我使用`Moq`创建接口的实现，用于单元测试。程序员对`Moq`要么爱要么恨，没有中间地带。你要么觉得它的语法优雅且富有表现力，要么每次尝试使用它时都会咒骂。如果你实在无法适应它，我建议看看`Rhino Mocks`，这是一个不错的替代方案。

我会逐一介绍这些工具并演示它们的核心功能，但不会提供这些工具的详尽介绍。每个工具本身都足以写成一本书。我提供的内容足以让你入门，更重要的是，足以让你理解本书后续的示例。表 6-1 提供了本章的总结。

表 6-1. 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 解耦类 | 引入接口，并在类构造函数中声明对接口的依赖 | 1–9, 13–16 |
| 自动解析通过接口表达的依赖关系 | 使用`Ninject`或其他依赖注入容器 | 10 |
| 将`Ninject`集成到 MVC 应用程序中 | 创建`IDependencyResolver`接口的实现，该实现调用`Ninject`内核，并通过调用`System.Web.Mvc.DependencyResolver.SetResolver`方法将其注册为解析器 | 11, 12 |
| 将属性和构造函数值注入新创建的对象 | 使用`WithPropertyValue`和`WithConstructorArgument`方法 | 17–20 |
| 为接口动态选择实现类 | 使用`Ninject`条件绑定 | 21, 22 |
| 控制`Ninject`创建的对象的生命周期 | 设置对象作用域 | 23–25 |
| 创建单元测试 | 向解决方案添加单元测试项目，并使用`TestClass`和`TestMethod`属性标注类文件 | 26, 27, 29, 30 |
| 在单元测试中检查预期结果 | 使用`Assert`类 | 28 |
| 将单元测试聚焦于组件的单一功能 | 使用模拟对象隔离测试目标 | 31–34 |

![image](img/sq.jpg) **注意** 本章假设你希望获得 MVC 框架带来的所有好处，包括支持大量测试的架构，以及强调创建易于修改和维护的应用程序。我喜欢这些东西，但我知道有些读者只想了解 MVC 框架提供的功能，而不想深入开发理念和方法论。我不会试图改变你的想法。这是个人决定，你知道自己需要做什么来完成项目。我建议你至少快速浏览本章，了解可用的内容，但如果你不是单元测试类型的开发者，可以跳到下一章，看看如何构建一个更贴近实际的 MVC 示例应用程序。

## 准备示例项目

我将首先创建一个名为`EssentialTools`的简单示例项目，本章将一直使用它。我使用了 ASP.NET MVC Web 应用程序模板，选择了“空”选项，并勾选了添加基本 MVC 项目内容的复选框。

### 创建模型类

我在`Models`项目文件夹中添加了一个名为`Product.cs`的类文件，并将其内容设置为清单 6-1 所示。这是前几章中的模型类，唯一的更改是命名空间与`EssentialTools`项目匹配。

**清单 6-1**. `Product.cs`文件的内容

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

我还想添加一个类，用于计算`Product`对象集合的总价。我在`Models`文件夹中添加了一个名为`LinqValueCalculator.cs`的新类文件，并将其内容设置为与清单 6-2 匹配。

**清单 6-2**. `LinqValueCalculator.cs`文件的内容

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

`LinqValueCalculator`类定义了一个名为`ValueProducts`的方法，该方法使用 LINQ 的`Sum`方法将传递给方法的可枚举集合中每个`Product`对象的`Price`属性值相加（这是一个我经常使用的很好的 LINQ 特性）。

我的最后一个模型类是`ShoppingCart`，它表示一个`Product`对象的集合，并使用`LinqValueCalculator`来确定总价值。我创建了一个名为`ShoppingCart.cs`的新类文件，并添加了清单 6-3 中所示的语句。

**清单 6-3**. `ShoppingCart.cs`文件的内容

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

## 添加控制器

我在`Controllers`文件夹中添加了一个名为`HomeController`的新控制器，并将其内容设置为与清单 6-4 匹配。`Index`操作方法创建了一个`Product`对象数组，并使用`LinqValueCalculator`对象生成总价值，然后将其传递给`View`方法。在调用`View`方法时，我没有指定视图，因此 MVC 框架将选择与该操作方法关联的默认视图（`Views/Home/Index.cshtml`文件）。

**清单 6-4**. `HomeController.cs`文件的内容

```
using System.Web.Mvc;
using System.Linq;
using EssentialTools.Models;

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

### 添加视图

项目的最后一个添加项是名为`Index`的视图。创建视图时，只要将其内容设置为与清单 6-5 所示匹配，勾选哪些选项并不重要。



***清单 6-5***。`Index.cshtml` 文件的内容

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

此视图使用 `@Model` 表达式来显示从操作方法传递的十进制数值。如果启动项目，您将看到由 `LinqValueCalculator` 类计算的总值，如图 6-1 所示。这是一个简单的项目，但它为本章中我将介绍的不同工具和技术奠定了基础。

![9781430265290_Fig06-01.jpg](img/9781430265290_Fig06-01.jpg)

图 6-1。测试示例应用

## 使用 Ninject

我在第 3 章中介绍了依赖注入（DI）。回顾一下，其理念是通过接口与 DI 容器的组合，将 MVC 应用程序中的组件解耦。DI 容器通过创建组件所依赖接口的实现，并将这些实现注入到构造函数中来创建对象实例。

在接下来的小节中，我将解释在本章示例中故意制造的一个问题，并展示如何使用 Ninject（我偏爱的 DI 容器）来解决它。如果您发现自己无法适应 Ninject，也不必担心——所有 DI 容器的基本原理都是相同的，并且有许多替代方案可供选择。

### 理解问题

在示例应用中，我创建了一个 DI 所要解决的基本问题的示例：紧密耦合的类。`ShoppingCart` 类与 `LinqValueCalculator` 类紧密耦合，而 `HomeController` 类则与 `ShoppingCart` 和 `LinqValueCalculator` 两者都紧密耦合。

这意味着，如果我想替换 `LinqValueCalculator` 类，就必须找到并修改与其紧密耦合的类中的引用。在这样一个简单的项目中这不是问题，但在实际项目中，这会变成一个繁琐且容易出错的过程，尤其是当我想在不同的计算器实现之间切换（例如，用于测试），而不仅仅是替换一个类时。

### 应用接口

我可以使用 C# 接口将计算器功能的定义与其实现分离，从而解决部分问题。为了演示这一点，我向 `Models` 文件夹中添加了 `IValueCalculator.cs` 类文件，并创建了清单 6-6 中所示的接口。

***清单 6-6***。`IValueCalculator.cs` 文件的内容

```
using System.Collections.Generic;

namespace EssentialTools.Models {
    public interface IValueCalculator {

decimal ValueProducts(IEnumerable<Product> products);
    }
}
```

然后，我可以在 `LinqValueCalculator` 类中实现此接口，如清单 6-7 所示。

***清单 6-7***。在 `LinqValueCalculator.cs` 文件中应用接口

```
using System.Collections.Generic;
using System.Linq;

namespace EssentialTools.Models {

public class LinqValueCalculator : IValueCalculator {

public decimal ValueProducts(IEnumerable<Product> products) {
            return products.Sum(p => p.Price);
        }
    }
}
```

该接口使我能够打破 `ShoppingCart` 和 `LinqValueCalculator` 类之间的紧密耦合，如清单 6-8 所示。

***清单 6-8***。在 `ShoppingCart.cs` 文件中应用接口

```
using System.Collections.Generic;

namespace EssentialTools.Models {
    public class ShoppingCart {
        private IValueCalculator calc;

public ShoppingCart(IValueCalculator calcParam) {
            calc = calcParam;
        }

public IEnumerable<Product> Products { get; set; }
```



```csharp
public decimal CalculateProductTotal() {
    return calc.ValueProducts(Products);
}
```

我取得了一些进展，但 C# 要求我在实例化接口时必须指定其实现类，这可以理解，因为它需要知道*具体*要使用哪个实现类——但这意味着我在 `Home` 控制器中创建 `LinqValueCalculator` 对象时仍然存在问题，如清单 6-9 所示。

**清单 6-9.** 将接口应用于 `HomeController.cs` 文件

```csharp
...
public ActionResult Index() {

IValueCalculator calc = new LinqValueCalculator();

ShoppingCart cart = new ShoppingCart(calc) { Products = products };

decimal totalValue = cart.CalculateProductTotal();

return View(totalValue);
}
...
```

我使用 Ninject 的目标是，只需指定要实例化 `IValueCalculator` 接口的实现，而具体使用哪个实现的细节不会出现在 `Home` 控制器的代码中。

这意味着要告诉 Ninject，`LinqValueCalculator` 是我希望它使用的 `IValueCalculator` 接口的实现，并更新 `HomeController` 类，使其通过 Ninject 获取对象，而不是使用 `new` 关键字。

## 将 Ninject 添加到 Visual Studio 项目

将 Ninject 添加到 MVC 项目的最简单方法是使用 Visual Studio 集成的 *NuGet* 支持，这可以轻松安装各种包并保持其更新。我在第 2 章中使用 NuGet 安装了 Bootstrap 库，但可用的包目录非常庞大，其中就包括 Ninject。

在 Visual Studio 中选择“工具”![image](img/arrow.jpg)“库包管理器”![image](img/arrow.jpg)“包管理器控制台”，打开 NuGet 命令行并输入以下命令：

```
Install-Package Ninject -version 3.0.1.10
Install-Package Ninject.Web.Common -version 3.0.0.7
Install-Package Ninject.MVC3 -Version 3.0.0.6
```

第一个命令安装 Ninject 核心包，其他命令安装核心扩展，使 Ninject 能够与 ASP.NET 应用程序良好配合（稍后我会解释）。不要被最后一个包名中的 MVC3 所困扰——它同样适用于 MVC 5。

我使用了 `version` 参数来安装这些包的特定版本。这些是我撰写本文时的最新版本。你应该使用 `version` 参数来确保本章示例获得正确结果，但在实际项目中可以省略该参数以获取最新（可能更新）的版本。

## Ninject 入门

实现基本 Ninject 功能需要三个步骤，你可以在清单 6-10 中看到所有步骤，该清单显示了我对 `Home` 控制器所做的更改。

![image](img/sq.jpg) **提示** 在本节及后续章节中，我会放慢节奏。依赖注入需要一些时间来理解，我不想跳过任何可能有助于减少困惑的内容。

**清单 6-10.** 在 `HomeController.cs` 文件的 `Index` 操作方法中添加基本 Ninject 功能

```csharp
using System.Web.Mvc;
using EssentialTools.Models;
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
```



`IValueCalculator calc = ninjectKernel.Get<IValueCalculator>();`

`ShoppingCart cart = new ShoppingCart(calc) { Products = products };`

`decimal totalValue = cart.CalculateProductTotal();`

`return View(totalValue);`

第一步是准备使用 Ninject。为此，我创建了一个 Ninject *内核*（kernel）实例，该对象负责解析依赖关系并创建新对象。当我需要一个对象时，我将使用内核，而不是 `new` 关键字。以下是从代码清单中创建内核的语句：

```
...
IKernel ninjectKernel = new StandardKernel();
...
```

我需要创建 `Ninject.IKernel` 接口的一个实现，具体做法是创建 `StandardKernel` 类的一个新实例。Ninject 可以扩展和定制以使用不同类型的内核，但本章中我只需要内置的 `StandardKernel`。（事实上，我已经使用 Ninject 多年，并且只用到过 `StandardKernel`。）

第二步是配置 Ninject 内核，使其了解对于我正在使用的每个接口，我希望使用哪个实现对象。以下是从代码清单中执行此操作的语句：

```
...
ninjectKernel.Bind< IValueCalculator >().To< LinqValueCalculator >();
...
```

Ninject 使用 C# 类型参数来建立关系：我将要使用的接口设置为 `Bind` 方法的类型参数，并对其返回的结果调用 `To` 方法。我将希望实例化的实现类设置为 `To` 方法的类型参数。这条语句告诉 Ninject，对 `IValueCalculator` 接口的依赖应通过创建 `LinqValueCalculator` 类的实例来解析。最后一步是使用 Ninject 创建一个对象，我通过内核的 `Get` 方法来完成，如下所示：

```
...
IValueCalculator calc = ninjectKernel.Get<IValueCalculator>() ;
...
```

`Get` 方法使用的类型参数告诉 Ninject 我关心的是哪个接口，而此方法返回的结果是片刻前我用 `To` 方法指定的实现类型的一个实例。

## 设置 MVC 依赖注入

我在上一节中展示的三个步骤的结果是，关于应实例化哪个实现类来满足 `IValueCalculator` 接口请求的知识已在 Ninject 中设置好。当然，我的应用程序并没有得到改进，因为该知识仍然定义在 `Home` 控制器中，这意味着 `Home` 控制器仍然与 `LinqValueCalculator` 类紧密耦合。

在接下来的几节中，我将向你展示如何将 Ninject 嵌入到 MVC 应用程序的核心中，这将使我能够简化控制器，扩大 Ninject 的影响范围使其在整个应用程序中工作，并将配置移出控制器。

### 创建依赖解析器

我要做的第一个更改是创建一个*自定义依赖解析器*。MVC 框架使用依赖解析器来创建它处理请求所需的类的实例。通过创建自定义解析器，我可以确保 MVC 框架在创建任何对象（例如，包括控制器实例）时都使用 Ninject。

为了设置解析器，我创建了一个名为 `Infrastructure` 的新文件夹，该文件夹用于存放不适合放在 MVC 应用程序其他文件夹中的类。我向该文件夹添加了一个名为 `NinjectDependencyResolver.cs` 的新类文件，其内容见清单 6-11。

***清单 6-11***。`NinjectDependencyResolver.cs` 文件的内容

```
using System;
using System.Collections.Generic;
using System.Web.Mvc;
using EssentialTools.Models;
using Ninject;

namespace EssentialTools.Infrastructure {
    public class NinjectDependencyResolver : IDependencyResolver {
        private IKernel kernel;

        public NinjectDependencyResolver(IKernel kernelParam) {
            kernel = kernelParam;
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

`NinjectDependencyResolver` 类实现了 `IDependencyResolver` 接口，该接口是 `System.Mvc` 命名空间的一部分，MVC 框架使用它来获取所需的对象。当 MVC 框架需要一个类的实例来处理传入请求时，它将调用 `GetService` 或 `GetServices` 方法。依赖解析器的工作就是创建该实例，我通过调用 Ninject 的 `TryGet` 和 `GetAll` 方法来执行此任务。`TryGet` 方法的工作方式与我之前使用的 `Get` 方法类似，但当没有合适的绑定时，它返回 `null` 而不是抛出异常。`GetAll` 方法支持单个类型的多个绑定，当有多个不同的实现对象可用时会用到它。

我的依赖解析器类也是我设置 Ninject 绑定的地方。在 `AddBindings` 方法中，我使用 `Bind` 和 `To` 方法来配置 `IValueCalculator` 接口和 `LinqValueCalculator` 类之间的关系。

### 注册依赖解析器

仅仅创建 `IDependencyResolver` 接口的实现是不够的——我还必须告诉 MVC 框架我要使用它。我通过 NuGet 添加的 Ninject 包在 `App_Start` 文件夹中创建了一个名为 `NinjectWebCommon.cs` 的文件，该文件定义了在应用程序启动时自动调用的方法，以便集成到 ASP.NET 请求生命周期中。（这是为了提供我将在本章后面描述的*作用域*功能。）在 `NinjectWebCommon` 类的 `RegisterServices` 方法中，我添加了一条语句，该语句创建我的 `NinjectDependencyResolver` 类的一个实例，并使用 `System.Web.Mvc.DependencyResolver` 类定义的静态 `SetResolver` 方法向 MVC 框架注册该解析器，如清单 6-12 所示。如果这看起来不完全合理，请不要担心。这条语句的效果是在 Ninject 和 MVC 框架对 DI 的支持之间建立一座桥梁。

***清单 6-12***。在 `NinjectWebCommon.cs` 文件中注册解析器

```
...
private static void RegisterServices(IKernel kernel) {
    System.Web.Mvc.DependencyResolver.SetResolver(new
        EssentialTools.Infrastructure.NinjectDependencyResolver(kernel));
}
...
```

### 重构 Home 控制器

最后一步是重构 `Home` 控制器，使其利用我在前面几节中设置的功能。你可以在清单 6-13 中看到我所做的更改。

***清单 6-13***。在 `HomeController.cs` 文件中重构控制器

```
using System.Web.Mvc;
using EssentialTools.Models;

namespace EssentialTools.Controllers {

    public class HomeController : Controller {
        private IValueCalculator calc;
        private Product[] products = {
            new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
            new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
            new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
            new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
        };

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



我做的**主要更改**是添加了一个类构造函数，它接受`IValueCalculator`接口的实现，并修改了`HomeController`类，使其声明了一个依赖关系。当`Ninject`创建控制器实例时，它将使用我在`NinjectDependencyResolver`类中设置的配置（见清单 6-10），提供一个实现`IValueCalculator`接口的对象。

我做的**另一个更改**是从控制器中移除了所有对`Ninject`或`LinqValueCalculator`类的引用。最终，我打破了`HomeController`和`LinqValueCalculator`类之间的紧耦合。

如果你运行这个示例，你将看到如图 6-2 所示的结果。当然，当我在控制器中直接实例化`LinqValueCalculator`类时，也得到了相同的结果。

![9781430265290_Fig06-02.jpg](img/9781430265290_Fig06-02.jpg)

图 6-2. 运行示例应用程序的效果

我创建了一个*构造函数注入*的示例，这是依赖注入的一种形式。以下是当你运行示例应用程序，并且 Internet Explorer 请求应用程序的根 URL 时发生的情况：

1.  MVC 框架接收到请求，并确定该请求是发给`Home`控制器的。（我将在第 17 章中解释 MVC 框架是如何确定这一点的）。
2.  MVC 框架要求我的自定义依赖解析器类创建一个`HomeController`类的新实例，并使用`GetService`方法的`Type`参数指定该类。
3.  我的依赖解析器要求`Ninject`创建一个新的`HomeController`类，并将`Type`对象传递给`TryGet`方法。
4.  `Ninject`检查了`HomeController`的构造函数，发现它声明了对`IValueCalculator`接口的依赖，而该接口有一个绑定。
5.  `Ninject`创建了一个`LinqValueCalculator`类的实例，并使用它来创建一个`HomeController`类的新实例。
6.  `Ninject`将`HomeController`实例传递给自定义依赖解析器，后者将其返回给 MVC 框架。MVC 框架使用该控制器实例来处理请求。

我详细解释这一点，是因为当你第一次看到 DI 时，它可能会有点令人费解。我在这里采用的方法的一个好处是，应用程序中的*任何*控制器都可以声明一个依赖关系，MVC 框架将使用`Ninject`来解析它。

最好的部分是，当我想要用另一个实现替换`LinqValueCalculator`时，我只需要修改我的依赖解析器类，因为这是我唯一需要指定用于满足`IValueCalculator`接口依赖关系的实现的地方。

## 创建依赖链

当你要求`Ninject`创建一个类型时，它会检查该类型声明的依赖关系。它还会查看这些依赖关系，看它们是否依赖于其他类型——或者换句话说，它们是否声明了自己的依赖关系。如果存在*额外的*依赖关系，`Ninject`会自动解析它们，并创建所有所需类的实例，沿着依赖链一路工作，以便最终能够创建你要求的类型的实例。

为了演示这个特性，我在`Models`文件夹中添加了一个名为`Discount.cs`的文件，并用它定义了一个新接口和一个实现该接口的类，如清单 6-14 所示。

**清单 6-14.** `Discount.cs`文件的内容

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



`IDiscountHelper`定义了`ApplyDiscount`方法，该方法将对`decimal`值应用折扣。`DefaultDiscounterHelper`类实现了`IDiscountHelper`接口，并应用固定的 10%折扣。我已修改`LinqValueCalculator`类，使其在执行计算时使用`IDiscountHelper`接口，如清单 6-15 所示。

**清单 6-15**. 在`LinqValueCalculator.cs`文件中添加依赖项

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
            return discounter.ApplyDiscount (products.Sum(p => p.Price));
        }
    }
}
```

新的构造函数声明了对`IDiscountHelper`接口的依赖。我将构造函数接收到的实现对象赋值给一个字段，并在`ValueProducts`方法中使用它，对`Product`对象的累计值应用折扣。

我在`NinjectDependencyResolver`类中使用 Ninject 内核将`IDiscountHelper`接口绑定到实现类，就像对`IValueCalculator`所做的那样，如清单 6-16 所示。

**清单 6-16**. 在`NinjectDependencyResolver.cs`文件中将另一个接口绑定到其实现

```
...
private void AddBindings() {
    kernel.Bind<IValueCalculator>().To<LinqValueCalculator>();
    kernel.Bind<IDiscountHelper>().To<DefaultDiscountHelper>();
}
...
```

我创建了一个依赖链。我的`Home`控制器依赖于`IValueCalculator`接口，我已告诉 Ninject 使用`LinqValueCalculator`类来解析该接口。`LinqValueCalculator`类依赖于`IDiscountHelper`接口，我已告诉 Ninject 使用`DefaultDiscountHelper`类来解析该接口。

Ninject 无缝地解析依赖链，创建解析每个依赖所需的对象，并最终在此示例中创建`HomeController`类的实例以处理 HTTP 请求。

## 指定属性和构造函数参数值

我可以通过在将接口绑定到其实现时提供要应用于属性的值的详细信息，来配置 Ninject 创建的对象。为了演示此功能，我修改了`DefaultDiscountHelper`类，使其定义了一个`DiscountSize`属性，我使用该属性来计算折扣金额，如清单 6-17 所示。

**清单 6-17**. 在`Discount.cs`文件中添加属性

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

当我告诉 Ninject 为接口使用哪个类时，我可以使用`WithPropertyValue`方法为`DefaultDiscountHelper`类中的`DiscountSize`属性设置值。您可以看到我对`NinjectDependencyResolver`类中`AddBindings`方法所做的更改，以进行此设置，如清单 6-18 所示。请注意，我将要设置的属性名称作为字符串值提供。

**清单 6-18**. 在`NinjectDependencyResolver.cs`文件中使用 Ninject 的`WithPropertyValue`方法

```
...
private void AddBindings() {
    kernel.Bind<IValueCalculator>().To<LinqValueCalculator>();
    kernel.Bind<IDiscountHelper>()
        .To<DefaultDiscountHelper>().WithPropertyValue("DiscountSize", 50M);
}
...
```

我不需要更改任何其他绑定，也不需要更改使用`Get`方法获取`ShoppingCart`类实例的方式。属性值在构造`DefaultDiscountHelper`类之后设置，其效果是将商品总价值减半。图 6-3 显示了此更改的结果。

![9781430265290_Fig06-03.jpg](img/9781430265290_Fig06-03.jpg)

**图 6-3**. 在解析依赖链时通过属性应用折扣的效果

如果您需要设置多个属性值，可以链式调用`WithPropertyValue`方法来覆盖所有属性。我也可以对构造函数参数执行相同的操作。清单 6-19 展示了重新设计的`DefaultDiscounterHelper`类，其中折扣大小作为构造函数参数传递。

**清单 6-19**. 在`Discount.cs`文件中使用构造函数属性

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

要使用 Ninject 绑定此类，我在`AddBindings`方法中使用`WithConstructorArgument`方法指定构造函数参数的值，如清单 6-20 所示。

**清单 6-20**. 在`NinjectDependencyResolver.cs`文件中指定构造函数参数

```
...
private void AddBindings() {
    kernel.Bind<IValueCalculator>().To<LinqValueCalculator>();
    kernel.Bind<IDiscountHelper>()
            .To<DefaultDiscountHelper>().WithConstructorArgument("discountParam", 50M);
}
...
```

同样，我可以将这些方法调用链式组合以提供多个值，并与依赖项混合搭配。Ninject 会计算出我需要什么并相应地创建它。

![image](img/sq.jpg) **提示** 请注意，我不仅将`WithPropertyValue`调用更改为`WithConstructorArgument`，还更改了目标成员的名称，使其符合 C#的参数命名约定。

## 使用条件绑定

Ninject 支持多种条件绑定方法，允许我指定内核在响应特定接口请求时应使用哪些类。为了演示此功能，我在示例项目的`Models`文件夹中添加了一个名为`FlexibleDiscountHelper.cs`的新文件，其内容如清单 6-21 所示。

**清单 6-21**. `FlexibleDiscountHelper.cs`文件的内容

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

`FlexibleDiscountHelper`类根据总金额的大小应用不同的折扣。现在我有多个实现`IDiscountHelper`接口的类可供选择，我可以修改`NinjectDependencyResolver`的`AddBindings`方法，告诉 Ninject 何时使用它们中的每一个，如清单 6-22 所示。

**清单 6-22**. 在`NinjectDependencyResolver.cs`文件中使用条件绑定



```csharp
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

新的绑定指定，Ninject 内核在创建 `LinqValueCalculator` 对象时，应使用 `FlexibleDiscountHelper` 类作为 `IDiscountHelper` 接口的实现。请注意，我保留了 `IDiscountHelper` 的原始绑定。Ninject 会尝试找到最佳匹配，而保留同一类或接口的默认绑定有助于 Ninject 在条件绑定的条件不满足时有一个回退方案。Ninject 支持多种不同的条件绑定方法，我在表 6-2 中列出了其中最有用的几种。

表 6-2. Ninject 条件绑定方法

| 方法 | 效果 |
| --- | --- |
| `When(predicate)` | 当谓词（一个 lambda 表达式）计算结果为 `true` 时使用该绑定。 |
| `WhenClassHas<T>()` | 当被注入的类带有由 `T` 指定类型的特性时使用该绑定。 |
| `WhenInjectedInto<T>()` | 当被注入的类类型为 `T` 时使用该绑定。 |

## 设置对象作用域

最后一个 Ninject 特性有助于定制 Ninject 创建的对象的生命周期，以满足应用程序的需求。默认情况下，每次请求对象时，Ninject 都会为解析每个依赖项所需的每个对象创建一个新实例。

为了演示效果，我修改了 `LinqValueCalculator` 类的构造函数，使其在创建新实例时向 Visual Studio 输出窗口写入一条消息，如清单 6-23 所示。

**清单 6-23**. 在 `LinqValueCalculator.cs` 文件中添加构造函数

```csharp
using System.Collections.Generic;
using System.Linq;

namespace EssentialTools.Models {

public class LinqValueCalculator : IValueCalculator {
        private IDiscountHelper discounter;
        private static int counter = 0;

public LinqValueCalculator(IDiscountHelper discountParam) {
            discounter = discountParam;
            System.Diagnostics.Debug.WriteLine(
                 string.Format("Instance {0} created", ++counter));
        }

public decimal ValueProducts(IEnumerable<Product> products) {
            return discounter.ApplyDiscount(products.Sum(p => p.Price));
        }
    }
}
```

`System.Diagnostics.Debug` 类包含许多可用于输出调试信息的方法，我发现它们在跟踪代码运行以了解其工作原理时非常有用。遗憾的是，我年纪大了，在我开始编写代码时，调试器还不够先进，因此在调试时我仍然会回归基础方法。

在清单 6-24 中，我修改了 Home 控制器，使其向 Ninject 请求两个 `IValueCalculator` 接口的实现。

**清单 6-24**. 在 `HomeController.cs` 文件中使用计算器类的多个实例

```csharp
...
public HomeController(IValueCalculator calcParam, IValueCalculator calc2) {
    calc = calcParam;
}
...
```

我没有对 Ninject 提供的对象执行任何有用的任务——重要的是我请求了该接口的两个实现。如果你运行示例并查看 Visual Studio 输出窗口，你会看到显示 Ninject 创建了两个 `LinqValueCalculator` 类实例的消息：

```
Instance 1 created
Instance 2 created
```

`LinqValueCalculator` 可以重复实例化而不会出现任何问题——但并非所有类都如此。对于某些类，你可能希望在整个应用程序中共享单个实例；而对于其他类，你可能希望为 ASP.NET 平台接收的每个 HTTP 请求创建一个新实例。Ninject 允许你使用一个称为*作用域*的特性来控制所创建对象的生命周期，该特性通过在设置接口与其实现类型之间的绑定时调用方法来表示。在清单 6-25 中，你可以看到我如何在 `NinjectDependencyResolver` 中将 MVC 框架应用程序最有用的作用域——*请求作用域*应用于 `LinqValueCalculator` 类。

**清单 6-25**. 在 `NinjectDependencyResolver.cs` 文件中使用请求作用域

```csharp
using System;
using System.Collections.Generic;
using System.Web.Mvc;
using EssentialTools.Models;
using Ninject;
using Ninject.Web.Common;

namespace EssentialTools.Infrastructure {
    public class NinjectDependencyResolver : IDependencyResolver {
        private IKernel kernel;

public NinjectDependencyResolver(IKernel kernelParam) {
            kernel = kernelParam;
            AddBindings();
        }

public object GetService(Type serviceType) {
            return kernel.TryGet(serviceType);
        }

public IEnumerable<object> GetServices(Type serviceType) {
            return kernel.GetAll(serviceType);
        }

private void AddBindings() {
            kernel.Bind<IValueCalculator>().To<LinqValueCalculator>().InRequestScope();
            kernel.Bind<IDiscountHelper>()
              .To<DefaultDiscountHelper>().WithConstructorArgument("discountParam", 50M);
            kernel.Bind<IDiscountHelper>().To<FlexibleDiscountHelper>()
              .WhenInjectedInto<LinqValueCalculator>();
        }
    }
}
```

`InRequestScope` 扩展方法（位于 `Ninject.Web.Common` 命名空间中）告诉 Ninject，对于 ASP.NET 接收的每个 HTTP 请求，它只应创建一个 `LinqValueCalculator` 类的实例。每个请求将获得其自己的独立对象，但在同一请求内解析的多个依赖项将使用该类的单个实例来解析。你可以通过启动应用程序并查看 Visual Studio 输出窗口来观察此更改的效果，该窗口将显示 Ninject 仅创建了一个 `LinqValueCalculator` 类的实例。如果你在不重新启动应用程序的情况下重新加载浏览器窗口，你将看到 Ninject 创建第二个对象。Ninject 提供了一系列不同的对象作用域，我在表 6-3 中总结了最有用的几种。

表 6-3. Ninject 作用域方法

| 名称 | 效果 |
| --- | --- |
| `InTransientScope()` | 这与不指定作用域相同，为每个解析的依赖项创建一个新对象。 |
| `InSingletonScope()` / `ToConstant(object)` | 创建一个在整个应用程序中共享的单个实例。如果使用 `InSingletonScope`，Ninject 将创建该实例；或者你也可以通过 `ToConstant` 方法提供该实例。 |
| `InThreadScope()` | 创建一个单个实例，用于解析单个线程请求的对象的依赖项。 |
| `InRequestScope()` | 创建一个单个实例，用于解析单个 HTTP 请求请求的对象的依赖项。 |

## 使用 Visual Studio 进行单元测试

在本书中，我使用 Visual Studio 自带的单元测试支持，但也有其他可用的 .NET 单元测试包。最流行的可能是 NUnit，但所有测试包的功能都大同小异。我选择 Visual Studio 测试工具的原因是，我喜欢它与 IDE 其他部分的集成。



为了演示 Visual Studio 的单元测试支持，我在示例项目中添加了`IDiscountHelper`接口的一个新实现。在`Models`文件夹中创建一个名为`MinimumDiscountHelper.cs`的新文件，并确保其内容与清单 6-26 所示一致。

**清单 6-26**. `MinumumDiscountHelper.cs`文件的内容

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

我在此示例中的目标是让`MinimumDiscountHelper`演示以下行为：

*   如果总额大于 100 美元，折扣为 10%。
*   如果总额在 10 美元到 100 美元之间（含），折扣为 5 美元。
*   总额低于 10 美元则不提供折扣。
*   对于负数总额，将抛出`ArgumentOutOfRangeException`。

`MinimumDiscountHelper`类尚未实现这些行为中的任何一个。我将遵循测试驱动开发（TDD）方法，先编写单元测试，然后再实现代码，如第 3 章所述。

## 创建单元测试项目

我采取的第一步是创建单元测试项目，方法是右键单击解决方案资源管理器中的顶级项（对于我的示例应用程序，其标签为`Solution 'EssentialTools'`），然后从弹出菜单中选择“添加”![image](img/arrow.jpg)“新建项目”。

![image](img/sq.jpg) **提示** 您可以在创建新的 MVC 项目时选择创建测试项目：在选择项目初始内容的对话框上有一个“添加单元测试”选项。

这将打开“添加新项目”对话框。从左侧面板的 Visual C# 模板部分选择“测试”，并确保在中间面板中选中“单元测试项目”，如图 6-4 所示。

![9781430265290_Fig06-04.jpg](img/9781430265290_Fig06-04.jpg)

**图 6-4**. 创建单元测试项目

将项目名称设置为`EssentialTools.Tests`，然后单击“确定”按钮创建新项目，Visual Studio 会将其与 MVC 应用程序项目一起添加到当前解决方案中。

我需要让测试项目引用应用程序项目，以便它能够访问这些类并对其执行测试。在解决方案资源管理器中，右键单击`EssentialTools.Tests`项目的“引用”项，然后从弹出菜单中选择“添加引用”。单击左侧面板中的“解决方案”，然后选中`EssentialTools`项旁边的复选框，如图 6-5 所示。

![9781430265290_Fig06-05.jpg](img/9781430265290_Fig06-05.jpg)

**图 6-5**. 添加对 MVC 项目的引用

## 创建单元测试

我将把单元测试添加到`EssentialTools.Tests`项目的`UnitTest1.cs`文件中。付费版的 Visual Studio 具有一些很好的功能，可以自动为类生成测试方法，这些功能在 Express 版中不可用，但我仍然可以创建有用且有意义的测试。首先，我进行了清单 6-27 所示的更改。

**清单 6-27**. 将测试方法添加到`UnitTest1.cs`文件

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
    }
}
```

我添加了一个单元测试。包含测试的类使用`TestClass`属性进行注释，单个测试是使用`TestMethod`属性注释的方法。单元测试类中的并非所有方法都必须是单元测试。为了演示这一点，我定义了`getTestObject`方法，我将用它来安排我的测试。由于此方法没有`TestMethod`属性，Visual Studio 不会将其视为单元测试。

![image](img/sq.jpg) **提示** 请注意，我必须添加一条`using`语句，将`EssentialTools.Models`命名空间导入到测试类中。测试类只是普通的 C# 类，对 MVC 项目没有特殊了解。正是`TestClass`和`TestMethod`属性为项目增添了测试魔力。

您可以看到，我在单元测试方法中遵循了我在第 3 章中描述的“安排/操作/断言”（A/A/A）模式。关于如何命名单元测试有无数种约定，但我的建议很简单：使用能够清楚表明测试检查内容的名称。我的单元测试方法名为`Discount_Above_100`，这对我来说清晰且有意义。但真正重要的是，您（和您的团队）理解您最终采用的任何命名模式，因此如果您不喜欢我的命名方式，可以采用不同的命名方案。

我通过调用`getTestObject`方法来设置测试方法，该方法创建了我将要测试的对象的一个实例：在本例中是`MinimumDiscountHelper`类。我还定义了将要用于测试的`total`值。这是单元测试的*安排*部分。

对于测试的*操作*部分，我调用了`MinimumDiscountHelper.ApplyDiscount`方法，并将结果分配给`discountedTotal`变量。最后，对于测试的*断言*部分，我使用`Assert.AreEqual`方法来检查我从`ApplyDiscount`方法返回的值是否是我开始时总额的 90%。

`Assert`类具有一系列静态方法，您可以在测试中使用它们。该类位于`Microsoft.VisualStudio.TestTools.UnitTesting`命名空间中，该命名空间还包含一些其他类，这些类对于设置和执行测试很有用。您可以在 [`msdn.microsoft.com/en-us/library/ms182530.aspx`](http://msdn.microsoft.com/en-us/library/ms182530.aspx) 上了解有关该命名空间中类的更多信息。

`Assert`类是我最常使用的类，我在表 6-4 中总结了最重要的方法。

**表 6-4**. `Assert`静态方法



| 方法 | 描述 |
| --- | --- |
| `AreEqual<T>(T, T)` `AreEqual<T>(T, T, string)` | 断言两个类型为 `T` 的对象具有相同的值。 |
| `AreNotEqual<T>(T, T)` `AreNotEqual<T>(T, T, string)` | 断言两个类型为 `T` 的对象不具有相同的值。 |
| `AreSame<T>(T, T)` `AreSame<T>(T, T, string)` | 断言两个变量引用同一个对象。 |
| `AreNotSame<T>(T, T)` `AreNotSame<T>(T, T, string)` | 断言两个变量引用不同的对象。 |
| `Fail()` `Fail(string)` | 断言失败：不检查任何条件。 |
| `Inconclusive()` `Inconclusive(string)` | 指示单元测试的结果无法明确确定。 |
| `IsTrue(bool)` `IsTrue(bool, string)` | 断言一个 `bool` 值为 true。最常用于评估返回 `bool` 结果的表达式。 |
| `IsFalse(bool)` `IsFalse(bool, string)` | 断言一个 `bool` 值为 false。 |
| `IsNull(object)` `IsNull(object, string)` | 断言变量未分配对象引用。 |
| `IsNotNull(object)` `IsNotNull(object, string)` | 断言变量已分配对象引用。 |
| `IsInstanceOfType(object, Type)` `IsInstanceOfType(object, Type, string)` | 断言对象属于指定类型或派生自指定类型。 |
| `IsNotInstanceOfType(object, Type)` `IsNotInstanceOfType(object, Type, string)` | 断言对象不属于指定类型。 |

`Assert` 类中的每个静态方法都允许你检查单元测试的某些方面，如果检查失败，这些方法会抛出异常。所有断言都必须成功，单元测试才能通过。

表中的每个方法都有一个重载版本，该版本接受一个 `string` 参数。如果断言失败，该字符串将作为异常的消息元素包含在内。`AreEqual` 和 `AreNotEqual` 方法有多个重载，用于比较特定类型。例如，有一个版本允许在比较字符串时不考虑大小写。

![image](img/sq.jpg) **提示** `Microsoft.VisualStudio.TestTools.UnitTesting` 命名空间中一个值得注意的成员是 `ExpectedException` 特性。这是一个断言，仅当单元测试抛出由 `ExceptionType` 参数指定类型的异常时，该断言才会成功。这是一种确保抛出异常的简洁方法，无需在单元测试中处理 `try...catch` 块。

现在我已经向你展示了如何组合一个单元测试，我在测试项目中添加了更多测试，以验证我为 `MinimumDiscountHelper` 类所需的其他行为。你可以在清单 6-28 中看到这些新增内容，但这些单元测试非常简短且简单（这通常是单元测试的特点），因此我不打算详细解释它们。

**清单 6-28.** 在 `UnitTest1.cs` 文件中定义其余测试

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

// 执行
            var discountedTotal = target.ApplyDiscount(total);

// 断言
            Assert.AreEqual(total * 0.9M, discountedTotal);
        }

[TestMethod]
        public void Discount_Between_10_And_100() {
            //安排
            IDiscountHelper target = getTestObject();

// 执行
            decimal TenDollarDiscount = target.ApplyDiscount(10);
            decimal HundredDollarDiscount = target.ApplyDiscount(100);
            decimal FiftyDollarDiscount = target.ApplyDiscount(50);

// 断言
            Assert.AreEqual(5, TenDollarDiscount, "$10 折扣错误");
            Assert.AreEqual(95, HundredDollarDiscount, "$100 折扣错误");
            Assert.AreEqual(45, FiftyDollarDiscount, "$50 折扣错误");
        }

[TestMethod]
        public void Discount_Less_Than_10() {
            //安排
            IDiscountHelper target = getTestObject();

// 执行
            decimal discount5 = target.ApplyDiscount(5);
            decimal discount0 = target.ApplyDiscount(0);

// 断言
            Assert.AreEqual(5, discount5);
            Assert.AreEqual(0, discount0);

}
        [TestMethod]
        [ExpectedException(typeof(ArgumentOutOfRangeException))]
        public void Discount_Negative_Total() {
            //安排
            IDiscountHelper target = getTestObject();

// 执行
            target.ApplyDiscount(-1);
        }
    }
}
```

## 运行单元测试（并失败）

Visual Studio 提供了测试资源管理器窗口来管理和运行测试。从 Visual Studio 的测试菜单中选择 Windows ![image](img/arrow.jpg) 测试资源管理器以查看该窗口，然后单击左上角附近的全部运行按钮。你将看到类似于图 6-6 所示的结果。

![9781430265290_Fig06-06.jpg](img/9781430265290_Fig06-06.jpg)

图 6-6. 运行项目中的测试

你可以在测试资源管理器窗口的左侧面板中看到我定义的测试列表。当然，所有测试都失败了，因为我还没有实现我正在测试的方法。你可以单击窗口中的任何测试以查看其失败原因的详细信息。测试资源管理器窗口提供了多种不同的方式来选择和筛选单元测试，以及选择要运行的测试。然而，对于我的简单示例项目，我只需单击全部运行来运行所有测试。

## 实现功能

我已经到了可以实现功能的地步，并且确信在完成后能够检查代码是否按预期工作。尽管做了所有准备，`MinimumDiscountHelper` 类的实现仍然很简单，如清单 6-29 所示。

**清单 6-29.** `MinimumDiscountHelper.cs` 文件的内容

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

## 测试和修复代码

我在代码中故意留下了一个错误，以演示如何使用 Visual Studio 进行迭代单元测试。如果你单击测试资源管理器窗口中的全部运行按钮，就可以看到该错误的影响。你可以在图 6-7 中看到测试结果。

![9781430265290_Fig06-07.jpg](img/9781430265290_Fig06-07.jpg)

图 6-7. 实现带有 bug 的功能的效果

Visual Studio 总是试图将最有用的信息提升到测试资源管理器窗口的顶部。在这种情况下，这意味着它会在通过的测试之前显示失败的测试。

你可以看到我通过了三个单元测试，但有一个问题被 `Discount_Between_10_And_100` 测试方法检测到了。当我单击失败的测试时，我可以看到我的测试期望结果为 5，但实际得到的值是 10。



此时，我回到代码中，发现我没有正确实现预期的行为。具体来说，我没有正确处理总额为`10`或`100`时的折扣。问题出在`MinumumDiscountHelper`类中的这条语句：

```
...
} else if (totalParam > 10 && totalParam < 100) {
...
```

我正在实现的规范规定了介于`$10`和`$100`（**含**）之间的值的行为，但我的实现排除了这些值，只检查大于`$10`的值，排除了恰好为`$10`的总额。解决方案很简单，如清单 6-30 所示。只需添加一个字符即可改变`if`语句的效果。

***清单 6-30***。修复`MinimumDiscountHelper.cs`文件中的功能代码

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

当我点击测试资源管理器窗口中的“全部运行”按钮时，结果显示我已经修复了问题，并且我的代码通过了所有测试（参见图 6-8）。

![9781430265290_Fig06-08.jpg](img/9781430265290_Fig06-08.jpg)

图 6-8。通过所有单元测试

这只是对单元测试的快速介绍，我将在后续章节中进一步演示单元测试。Visual Studio 中的单元测试支持相当不错，我建议你探索 MSDN 上的单元测试文档，你可以在[`msdn.microsoft.com/en-us/library/dd264975.aspx`](http://msdn.microsoft.com/en-us/library/dd264975.aspx)找到它。

## 使用 Moq

我能够在上一节中保持测试如此简单的原因之一，是我测试的是一个不依赖其他类即可运行的单一类。当然，这类对象存在于真实项目中，但你也需要测试那些无法独立运行的对象。在这些情况下，你需要能够专注于你感兴趣的类或方法，这样你就不会隐式地同时测试其依赖项。

一种有用的方法是使用*模拟对象*，它模拟项目中真实对象的功能，但以特定且可控的方式进行。模拟对象让你能够缩小测试范围，从而只检查你感兴趣的功能。

Visual Studio 的付费版本通过一个名为*fakes*的功能支持创建模拟对象，但我更喜欢使用一个名为 Moq 的库，它简单易用，并且可以与所有 Visual Studio 版本（包括免费版）一起使用。

### 理解问题

在我开始使用 Moq 之前，我想演示一下我试图解决的问题。在本节中，我将对`LinqValueCalculator`类进行单元测试，该类定义在示例项目的`Models`文件夹中。提醒一下，清单 6-31 展示了`LinqValueCalculator`类的定义。

***清单 6-31***。`LinqValueCalculator.cs`文件的内容

```
using System.Collections.Generic;
using System.Linq;

namespace EssentialTools.Models {

public class LinqValueCalculator : IValueCalculator {
        private IDiscountHelper discounter;
        private static int counter = 0;

public LinqValueCalculator(IDiscountHelper discountParam) {
            discounter = discountParam;
            System.Diagnostics.Debug.WriteLine(
                 string.Format("Instance {0} created", ++counter));
        }

public decimal ValueProducts(IEnumerable<Product> products) {
            return discounter.ApplyDiscount(products.Sum(p => p.Price));
        }
    }
}
```

为了测试这个类，我向测试项目添加了一个新的单元测试类。你可以通过右键单击解决方案资源管理器中的测试项目，然后从弹出菜单中选择“添加”![image](img/arrow.jpg)“单元测试”来完成此操作。如果你的“添加”菜单中没有“单元测试”项，请改为选择“新建项”并使用“基本单元测试”模板。你可以在清单 6-32 中看到我对新文件所做的更改，Visual Studio 默认将其命名为`UnitTest2.cs`。

***清单 6-32***。在`UnitTest2.cs`文件中为`ShoppingCart`类添加单元测试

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

// arrange
            var discounter = new MinimumDiscountHelper();
            var target = new LinqValueCalculator(discounter);
            var goalTotal = products.Sum(e => e.Price);

// act
            var result = target.ValueProducts(products);

// assert
            Assert.AreEqual(goalTotal, result);
        }
    }
}
```

我面临的问题是，`LinqValueCalculator`类依赖于`IDiscountHelper`接口的实现才能运行。在示例中，我使用了`MinimumDiscountHelper`类，这带来了两个不同的问题。

首先，我使我的单元测试变得复杂且脆弱。为了创建一个有效的单元测试，我需要考虑`IDiscountHelper`实现中的折扣逻辑，以计算出`ValueProducts`方法的预期值。脆弱性来自于这样一个事实：如果实现中的折扣逻辑发生变化，我的测试将会失败，即使`LinqValueCalculator`类可能运行正常。

其次，也是最麻烦的是，我扩展了单元测试的范围，使其隐式地包含了`MinimumDiscountHelper`类。当我的单元测试失败时，我将不知道问题出在`LinqValueCalculator`类还是`MinimumDiscountHelper`类。

最好的单元测试是简单且专注的，而我当前的设置无法实现这两个特性。在接下来的章节中，我将向你展示如何在你的 MVC 项目中添加和应用 Moq，以便你能够避免这些问题。

### 将 Moq 添加到 Visual Studio 项目

就像本章前面使用 Ninject 一样，将 Moq 添加到 MVC 项目的最简单方法是使用 Visual Studio 集成的*NuGet*支持。打开 NuGet 控制台并输入以下命令：

```
Install-Package Moq -version 4.1.1309.1617 -projectname EssentialTools.Tests
```

`projectname`参数允许我告诉 NuGet，我希望将 Moq 包安装到我的单元测试项目中，而不是主应用程序中。

### 向单元测试添加模拟对象

向单元测试添加模拟对象意味着告诉 Moq 你想要处理哪种类型的对象，配置其行为，然后将该对象应用于测试目标。你可以在清单 6-33 中看到我如何向`LinqValueCalculator`的单元测试添加模拟对象。



***清单 6-33***. 在 `UnitTest2.cs` 文件的单元测试中使用模拟对象

```
using EssentialTools.Models;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using System.Linq;
using Moq;

namespace EssentialTools.Tests {
    [TestClass]
    public class UnitTest2 {

private Product[] products = {
            new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
            new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
            new Product {Name = "Soccer ball", Category = "Watersports", Price = 19.50M},
            new Product {Name = "Corner flag", Category = "Watersports", Price = 34.95M}
        };

[TestMethod]
        public void Sum_Products_Correctly() {
            // 排列
            Mock<IDiscountHelper> mock = new Mock<IDiscountHelper>();
            mock.Setup(m => m.ApplyDiscount(It.IsAny<decimal>()))
                .Returns<decimal>(total => total);
            var target = new LinqValueCalculator(mock.Object);

// 操作
            var result = target.ValueProducts(products);

// 断言
            Assert.AreEqual(products.Sum(e => e.Price), result);
        }
    }
}
```

初次看到使用 `Moq` 的语法时可能会觉得有些奇怪，因此我将逐步讲解整个过程。

![image](img/sq.jpg) **提示** 请记住，市面上有许多不同的模拟库可供选择，因此如果你不喜欢 `Moq` 的工作方式，很可能找到其他替代方案，尽管 `Moq` 实际上是一个易于使用的库。其他一些流行的库可能会有长达数百页的手册。

## 创建模拟对象

第一步是告诉 `Moq` 你想要创建哪种类型的模拟对象。`Moq` 高度依赖类型参数，从下面我告诉 `Moq` 要创建一个模拟 `IDiscountHelper` 实现的方式中可以看出这一点：

```
...
Mock<IDiscountHelper> mock = new Mock<IDiscountHelper>();
...
```

我创建了一个强类型的 `Mock<IDiscountHelper>` 对象，这告诉 `Moq` 库它将处理的类型。这里用于我的单元测试的是 `IDiscountHelper` 接口，但它可以是任何你想要隔离以提升单元测试聚焦度的类型。

## 选择方法

除了创建强类型的 `Mock` 对象外，我还需要指定其行为方式。这是模拟过程的核心，它允许你确保在模拟对象中建立一个基线行为，从而在单元测试中测试目标对象的功能。以下是单元测试中设置所需行为的语句：

```
...
mock.Setup (m => m.ApplyDiscount(It.IsAny<decimal>())).Returns<decimal>(total => total);
...
```

我使用 `Setup` 方法向模拟对象添加一个方法。`Moq` 通过 LINQ 和 lambda 表达式工作。当我调用 `Setup` 方法时，`Moq` 会传递给我要求它实现的接口，并巧妙地封装在某种 LINQ 魔法中（这里我不打算深入探讨）。这让我能够通过 lambda 表达式选择要配置的方法。对于我的单元测试，我想定义 `ApplyDiscount` 方法的行为，这是 `IDiscountHelper` 接口中唯一的方法，也是我测试 `LinqValueCalculator` 类所需的方法。

我还必须告诉 `Moq` 我关心哪些参数值，这通过使用 `It` 类来实现，如下所示：

```
...
mock.Setup(m => m.ApplyDiscount(It.IsAny<decimal>())).Returns<decimal>(total => total);
...
```

`It` 类定义了许多与泛型类型参数一起使用的方法。在这个例子中，我使用 `decimal` 作为泛型类型调用了 `IsAny` 方法。这告诉 `Moq`，无论何时调用 `ApplyDiscount` 方法并传入任意十进制值，都应用我正在定义的行为。表 6-5 展示了 `It` 类提供的方法，这些方法都是静态的。

表 6-5. `It` 类的方法



| 方法 | 描述 |
| --- | --- |
| `Is<T>(predicate)` | 指定类型 `T` 中谓词将返回 `true` 的值。示例请参见清单 6-34。 |
| `IsAny<T>()` | 指定类型 `T` 的任意值。 |
| `IsInRange<T>(min, max, kind)` | 如果参数在定义的值之间且类型为 `T`，则匹配。最后一个参数是 `Range` 枚举中的一个值，可以是 `Inclusive` 或 `Exclusive`。 |
| `IsRegex(expr)` | 如果字符串参数与指定的正则表达式匹配，则匹配该参数。 |

稍后我将展示一个更复杂的示例，其中会用到其他一些 `It` 方法，但目前我将坚持使用 `IsAny<decimal>` 方法，它允许我对任何十进制值做出响应。

## 定义结果

`Returns` 方法允许我指定当调用被模拟的方法时 Moq 将返回的结果。我使用类型参数指定结果的类型，并使用 lambda 表达式指定结果本身。你可以看到我在示例中是如何做到这一点的：

```
...
mock.Setup(m => m.ApplyDiscount(It.IsAny<decimal>())).Returns<decimal>(total => total) ;
...
```

通过使用十进制类型参数调用 `Returns` 方法（即 `Returns<decimal>`），我告诉 Moq 我将返回一个十进制值。对于 lambda 表达式，Moq 会传递给我一个我在 `ApplyDiscount` 方法中接收到的类型的值。在示例中，我创建了一个*直通*方法，在该方法中，我返回传递给模拟 `ApplyDiscount` 方法的值，而不对其执行任何操作。这是最简单的模拟方法，但我很快就会向你展示更复杂的示例。

## 使用模拟对象

最后一步是在单元测试中使用模拟对象，我通过读取 `Mock<IDiscountHelper>` 对象的 `Object` 属性值来实现这一点：

```
...
var target = new LinqValueCalculator(mock.Object);
...
```

总结一下这个示例，`Object` 属性返回 `IDiscountHelper` 接口的一个实现，其中 `ApplyDiscount` 方法返回传递给它的十进制参数的值。

这使得执行单元测试变得很容易，因为我可以自己计算测试 `Product` 对象的价格总和，并检查从 `LinqValueCalculator` 对象返回的值是否相同：

```
...
Assert.AreEqual(products.Sum(e => e.Price), result);
...
```

以这种方式使用 Moq 的好处在于，我的单元测试只检查 `LinqValueCalculator` 对象的行为，而不依赖于 `Models` 文件夹中 `IDiscountHelper` 接口的任何真实实现。这意味着当我的测试失败时，我知道问题要么出在 `LinqValueCalculator` 实现中，要么出在我设置模拟对象的方式上，而解决这两个来源中的任何一个问题都比处理一连串真实对象及其之间的交互更简单、更容易。

## 创建更复杂的模拟对象

在上一节中，我向你展示了一个简单的模拟对象，但 Moq 的魅力之一在于能够构建复杂的行为来测试不同的情况。在清单 6-34 中，我在 `UnitTest2.cs` 文件中添加了一个新的单元测试，该测试模拟了 `IDiscountHelper` 接口的更复杂实现。实际上，我使用 Moq 来模拟 `MinimumDiscountHelper` 类的行为。

**清单 6-34**。在 `UnitTest2.cs` 文件中模拟 `MinimumDiscountHelper` 类的行为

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
```



```csharp
[TestMethod]
public void Sum_Products_Correctly() {
    // 安排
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
    // 安排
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
    Assert.AreEqual(10, TenDollarDiscount, "$10 Fail");
    Assert.AreEqual(45, FiftyDollarDiscount, "$50 Fail");
    Assert.AreEqual(95, HundredDollarDiscount, "$100 Fail");
    Assert.AreEqual(450, FiveHundredDollarDiscount, "$500 Fail");
    target.ValueProducts(createProduct(0));
}
```

在单元测试中，复制其他模型类的预期行为是一件奇怪的事情，但这完美地展示了 Moq 的一些不同特性。

我根据接收到的参数值为 `ApplyDiscount` 方法定义了四种不同的行为。最简单的是通用匹配，它针对任何十进制值返回一个值，如下所示：

```csharp
...
mock.Setup(m => m.ApplyDiscount(It.IsAny<decimal>())).Returns<decimal>(total => total);
...
```

这与前面示例中的行为相同，我在此处包含它是因为调用 `Setup` 方法的顺序会影响模拟对象的行为。Moq 会以相反的顺序评估行为，即它首先考虑最近对 `Setup` 方法的调用。这意味着你必须注意，创建模拟行为时要按照从最通用到最具体的顺序。`It.IsAny<decimal>` 条件是我在此示例中定义的最通用条件，因此我首先应用它。如果我颠倒 `Setup` 调用的顺序，此行为将捕获我对 `ApplyDiscount` 方法的所有调用，并生成错误的模拟结果。

## 针对特定值进行模拟（并抛出异常）

对于 `Setup` 方法的第二次调用，我使用了 `It.Is` 方法：

```csharp
...
mock.Setup(m => m.ApplyDiscount(It.Is<decimal>(v => v == 0)))
    .Throws<System.ArgumentOutOfRangeException>();
...
```

如果传递给 `ApplyDiscount` 方法的值为 0，我传递给 `Is` 方法的谓词将返回 `true`。我没有返回结果，而是使用了 `Throws` 方法，该方法导致 Moq 抛出一个我通过类型参数指定的异常的新实例。

我还使用 `Is` 方法来捕获大于 100 的值，如下所示：

```csharp
...
mock.Setup(m => m.ApplyDiscount(It.Is<decimal>(v => v > 100)))
    .Returns<decimal>(total => (total * 0.9M));
...
```

`It.Is` 方法是为不同参数值设置特定行为的最灵活方式，因为你可以使用任何返回 `true` 或 `false` 的谓词。这是我在创建复杂模拟对象时最常使用的方法。

## 针对值范围进行模拟

我对 `It` 对象的最后一种用法是使用 `IsInRange` 方法，该方法允许我捕获一个参数值范围：

```csharp
...
mock.Setup(m => m.ApplyDiscount(It.IsInRange<decimal>(10, 100, Range.Inclusive)))
    .Returns<decimal>(total => total - 5);
...
```

我将其包含在内是为了完整性，但在我的个人项目中，我倾向于使用 `Is` 方法和一个执行相同操作的谓词，如下所示：

```csharp
...
mock.Setup(m => m.ApplyDiscount(It.Is<decimal>(v => v >= 10 && v <= 100)))
    .Returns<decimal>(total => total - 5);
...
```

效果是一样的，但我发现谓词方法更灵活。Moq 拥有一系列极其有用的功能，你可以通过阅读 [`code.google.com/p/moq/wiki/QuickStart`](http://code.google.com/p/moq/wiki/QuickStart) 提供的快速入门指南来了解如何应用它们。

## 总结

在本章中，我介绍了我认为进行高效 MVC 开发所必需的三个工具：Ninject、Visual Studio 内置的单元测试支持以及 Moq。对于这三个工具，都有许多开源和商业替代品，如果你不喜欢我使用和推荐的这些工具，你也不会缺少其他选择。

你可能会发现自己不喜欢 TDD 或单元测试，或者你乐于手动执行 DI 和模拟。当然，这完全是你自己的选择。然而，我认为在开发周期中使用这三个工具会带来一些实质性的好处。如果你因为从未尝试过而犹豫是否采用它们，我鼓励你暂时放下怀疑，尝试一下，至少在这本书的阅读期间。

