# ASP.NET Core MVC 中的单元测试

市面上有多种不同的单元测试包可供选择。我在本书中使用的是 xUnit.net；之所以选择它，是因为它与 Visual Studio 集成良好，并且微软团队也使用它来为 ASP.NET 编写单元测试。表 7-2 对 xUnit.net 进行了背景介绍。

`表 7-2.` xUnit.net 背景介绍

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | xUnit.net 是一个单元测试框架，可用于测试 ASP.NET Core MVC 应用程序。 |
| 它为什么有用？ | xUnit 是一个编写良好的测试框架，可以轻松集成到 Visual Studio 中。 |
| 如何使用它？ | 测试被定义为使用 `Fact` 或 `Theory` 属性进行注解的方法。在方法体内，使用 `Assert` 类定义的方法来比较测试的预期结果与实际发生的情况。 |
| 是否存在任何陷阱或限制？ | 单元测试的主要陷阱是未能有效地隔离被测试的组件。有关更多详细信息，请参阅“隔离组件以进行单元测试”部分。xUnit.net 特有的最大问题是缺乏文档。在 `xunit.github.io` 上有一些基本信息，但高级用法需要一些试错。 |
| 是否有替代方案？ | 有很多可用的测试框架。两个流行的替代方案是 MSTest（来自微软）和 NUnit。 |
| 自 MVC 5 以来是否有变化？ | ASP.NET Core MVC 使得执行单元测试变得容易，但并不要求或强制使用它，也不要求任何特定的测试工具。你可以自由使用任何你喜欢的工具，或者根本不进行测试。 |

> **注意：** 单元测试中的几乎所有内容都是个人偏好问题，并且是激烈争论的主题。有些开发人员不喜欢将单元测试与应用程序代码分开，而更倾向于在同一项目甚至同一类文件中定义测试。我在这里描述的方法是常用的，也是我遵循的方法，但如果感觉不合适，你应该尝试不同的测试风格，直到找到你喜欢的方式。

## 创建单元测试项目

对于 ASP.NET Core 应用程序，你通常会创建一个单独的 Visual Studio 项目来存放单元测试，每个测试都定义为 C# 类中的一个方法。使用单独的项目意味着你可以部署应用程序而无需同时部署测试。

惯例是将单元测试项目命名为 `<ApplicationName>.Tests`，并在与 `src` 文件夹同级的 `test` 文件夹中创建它。对于 `WorkingWithVisualStudio` 应用程序，单元测试项目的名称将是 `WorkingWithVisualStudio.Tests`。图 7-2 显示了包含单元测试的 Visual Studio ASP.NET Core 项目的常规结构。

![A338050_6_En_7_Fig2_HTML.jpg](img/A338050_6_En_7_Fig2_HTML.jpg)

`图 7-2.` 进行单元测试时的常规项目结构

由于 Visual Studio 试图将解决方案的内容与磁盘上的文件分开，创建此结构需要一些工作。

第一步是使用文件资源管理器或命令提示符在 `WorkingWithVisualStudio` 解决方案文件夹中创建 `test` 文件夹，使其与现有的 `src` 文件夹并列。

> **提示：** Visual Studio 包含一个单元测试项目模板，但它并非为 .NET Core 设置，也不支持 `project.json` 文件等功能。

接下来，在 Visual Studio 解决方案资源管理器中右键单击 `WorkingWithVisualStudio` 解决方案项（包含所有其他内容的顶级项），从弹出菜单中选择 **添加 ➤ 新建解决方案文件夹**，并将新文件夹的名称设置为 `test`。（如果调试器正在运行，你将无法添加解决方案文件夹；请从 **调试** 菜单中选择 **停止调试**，然后重试。）

在解决方案资源管理器中右键单击 `test` 文件夹项，然后从弹出菜单中选择 **添加 ➤ 新建项目**。从 **已安装 ➤ Visual C# ➤ .NET Core** 类别中选择 **类库 (.NET Core)**，将项目名称设置为 `WorkingWithVisualStudio.Tests`，并将位置更改为 `test` 文件夹，如图 7-3 所示。

![A338050_6_En_7_Fig3_HTML.jpg](img/A338050_6_En_7_Fig3_HTML.jpg)

`图 7-3.` 创建测试项目

单击 **确定** 按钮创建项目。结果是解决方案资源管理器中显示的项目结构与文件系统上的项目结构相匹配。

## 配置单元测试项目

为了准备单元测试项目，请从 `WorkingWithVisualStudio.Tests` 项目中打开 `project.json` 文件，并将其内容替换为清单 7-5 中所示的内容。

> **警告：** 请务必更改单元测试项目中的 `project.json` 文件，而不是主应用程序项目中的文件。

```json
{
  "version": "1.0.0-*",
  "testRunner": "xunit",
  "dependencies": {
    "Microsoft.NETCore.App": {
      "type": "platform",
      "version": "1.0.0"
    },
    "xunit": "2.1.0",
    "dotnet-test-xunit": "2.2.0-preview2-build1029"
  },
  "frameworks": {
    "netcoreapp1.0": {
      "imports": ["dotnet5.6", "portable-net45+win8"]
    }
  }
}
```

`清单 7-5.` `WorkingWithVisualStudio.Tests` 项目中 `project.json` 文件的内容

此配置告诉 Visual Studio 需要三个包。`Microsoft.NETCore.App` 包提供 .NET Core API。`xunit` 包提供测试框架，`dotnet-test-xunit` 包提供 xUnit 和 Visual Studio 之间的集成。在撰写本文时，`dotnet-test-xunit` 包对 .NET Core 应用程序的支持仍处于预览阶段，当你阅读本章时，可能会发现更新的版本可用。

当你保存对 `project.json` 文件的更改时，Visual Studio 将下载并安装 xUnit NuGet 包及其依赖项。这可能需要一些时间，因为需要解析许多依赖项。为 ASP.NET Core MVC 应用程序创建单元测试项目的过程可能会在 Visual Studio 的未来版本中得到简化，并且这些额外的步骤将不再需要。

## 添加应用程序项目引用

为了能够测试应用程序中的类，我必须在测试项目的 `project.json` 文件中添加对应用程序项目的引用，如清单 7-6 所示。

```json
{
  "version": "1.0.0-*",
  "testRunner": "xunit",
  "dependencies": {
    "Microsoft.NETCore.App": {
      "type": "platform",
      "version": "1.0.0"
    },
    "xunit": "2.1.0",
    "dotnet-test-xunit": "2.2.0-preview2-build1029",
    "WorkingWithVisualStudio": "1.0.0"
  },
  "frameworks": {
    "netcoreapp1.0": {
      "imports": ["dotnet5.6", "portable-net45+win8"]
    }
  }
}
```

`清单 7-6.` 在测试项目的 `project.json` 文件中添加对应用程序项目的引用

## 编写和运行单元测试

现在所有准备工作都已完成，我可以编写一些测试了。首先，我在 `WorkingWithVisualStudio.Tests` 项目中添加了一个名为 `ProductTests.cs` 的类文件，并定义了清单 7-7 中所示的类。这是一个简单的类，但它包含了开始进行单元测试所需的一切。

> **注意：** `CanChangeProductPrice` 方法包含一个故意的错误，我将在本节后面解决它。

# 使用 xUnit.net 进行单元测试

```csharp
using WorkingWithVisualStudio.Models;
using Xunit;

namespace WorkingWithVisualStudio.Tests {
    public class ProductTests {
        [Fact]
        public void CanChangeProductName() {
            // Arrange
            var p = new Product { Name = "Test", Price = 100M };
            // Act
            p.Name = "New Name";
            //Assert
            Assert.Equal("New Name", p.Name);
        }

        [Fact]
        public void CanChangeProductPrice() {
            // Arrange
            var p = new Product { Name = "Test", Price = 100M };
            // Act
            p.Price = 200M;
            //Assert
            Assert.Equal(100M, p.Price);
        }
    }
}
```

**清单 7-7.** `ProductTests.cs` 文件的内容

`ProductTests`类中包含两个单元测试，每个测试都测试了`WorkingWithVisualStudio`项目中`Product`模型类的不同行为。一个测试项目可以包含多个类，每个类又可以包含多个单元测试。

按照惯例，测试方法的名称描述了测试的功能，而类的名称则描述了被测试的对象。这使得在项目中组织测试结构更加容易，并且在 Visual Studio 运行测试时，也更容易理解所有测试的结果。名称`ProductTests`表明该类包含针对`Product`类的测试，而方法名称则表明它们测试了更改`Product`对象名称和价格的能力。

`Fact`属性被应用于每个方法，以表明它是一个测试。在方法体内，单元测试遵循一种称为“安排、执行、断言”（A/A/A）的模式。“安排”指的是设置测试条件，“执行”指的是执行测试，“断言”指的是验证结果是否符合预期。

这些测试的“安排”和“执行”部分是常规的 C#代码，但“断言”部分由 xUnit.net 处理，它提供了一个名为`Assert`的类，其方法用于检查操作的结果是否符合预期。

> **提示**
>
> `Fact`属性和`Assert`类定义在`Xunit`命名空间中，每个测试类中都必须有对应的`using`语句。

`Assert`类的方法是静态的，用于在预期结果和实际结果之间执行不同类型的比较。表 7-3 展示了最常用的`Assert`方法。

## 表 7-3. 常用的 xUnit.net Assert 方法

| 名称 | 描述 |
| :--- | :--- |
| `Equal(expected, result)` | 该方法断言结果等于预期结果。该方法有多个重载版本，用于比较不同类型和集合。还有一个版本接受一个实现了`IEqualityComparer<T>`接口的对象作为额外参数，用于比较对象。 |
| `NotEqual(expected, result)` | 该方法断言结果不等于预期结果。 |
| `True(result)` | 该方法断言结果为`true`。 |
| `False(result)` | 该方法断言结果为`false`。 |
| `IsType(expected, result)` | 该方法断言结果是特定类型。 |
| `IsNotType(expected, result)` | 该方法断言结果不是特定类型。 |
| `IsNull(result)` | 该方法断言结果为`null`。 |
| `IsNotNull(result)` | 该方法断言结果不为`null`。 |
| `InRange(result, low, high)` | 该方法断言结果介于`low`和`high`之间。 |
| `NotInRange(result, low, high)` | 该方法断言结果不在`low`和`high`之间。 |
| `Throws(exception, expression)` | 该方法断言指定的表达式会抛出特定异常类型。 |

每个`Assert`方法都允许进行不同类型的比较，如果结果不符合预期，则会抛出异常。该异常用于指示测试失败。在清单 7-7 的测试中，我使用了`Equal`方法来确定属性的值是否已正确更改：

```
...
Assert.Equal("New Name", p.Name);
...
```

## 使用测试资源管理器运行测试

Visual Studio 通过“测试资源管理器”窗口支持查找和运行单元测试。该窗口可通过“测试” ➤ “窗口” ➤ “测试资源管理器”菜单打开，如图 7-4 所示。

![A338050_6_En_7_Fig4_HTML.jpg](img/A338050_6_En_7_Fig4_HTML.jpg)

**图 7-4. Visual Studio 测试资源管理器**

> **提示**
>
> 如果在“测试资源管理器”窗口中看不到单元测试，请生成解决方案。编译会触发发现单元测试的过程。

在“测试资源管理器”窗口中单击“全部运行”来运行测试。Visual Studio 将使用 xUnit.net 运行项目中的测试并显示结果。如前所述，`CanChangeProductPrice`测试包含一个导致测试失败的错误。问题出在`Assert.Equal`方法的参数上，它将测试结果与原始的`Price`属性值进行比较，而不是与更改后的值进行比较。清单 7-8 纠正了这个问题。

> **提示**
>
> 当测试失败时，在检查目标组件之前，最好先检查测试本身的准确性，特别是当测试是新的或最近被修改过时。

```csharp
using WorkingWithVisualStudio.Models;
using Xunit;
namespace WorkingWithVisualStudio.Tests {
public class ProductTests {
[Fact]
public void CanChangeProductName() {
// Arrange
var p = new Product { Name = "Test", Price = 100M };
// Act
p.Name = "New Name";
//Assert
Assert.Equal("New Name", p.Name);
}
[Fact]
public void CanChangeProductPrice() {
// Arrange
var p = new Product { Name = "Test", Price = 100M };
// Act
p.Price = 200M;
//Assert
Assert.Equal(200M, p.Price);
}
}
}
```

**清单 7-8. 纠正 ProductTests.cs 文件中的测试**

如果你有很多测试，全部执行可能需要一些时间。为了能够快速、迭代地工作，“测试资源管理器”窗口提供了不同的选项来选择要执行的测试子集。最有用的子集是已失败的测试集，如图 7-5 所示。再次运行修正后的测试，“测试资源管理器”将显示没有测试失败。

![A338050_6_En_7_Fig5_HTML.jpg](img/A338050_6_En_7_Fig5_HTML.jpg)

**图 7-5. 选择性运行测试**

## 隔离组件进行单元测试

为`Product`这样的模型类编写单元测试很容易。`Product`类不仅简单，而且是自包含的，这意味着当我对一个`Product`对象执行操作时，我可以确信我正在测试`Product`类提供的功能。

对于 MVC 应用程序中的其他组件，情况则更为复杂，因为它们之间存在依赖关系。我接下来要定义的一组测试将对控制器进行操作，检查在控制器和视图之间传递的`Product`对象序列。

当比较从自定义类实例化的对象时，你需要使用接受一个实现了`IEqualityComparer<T>`接口的参数的 xUnit.net `Assert.Equal`方法，以便能够比较这些对象。我的第一步是向单元测试项目添加一个名为`Comparer.cs`的类文件，并使用它来定义清单 7-9 中所示的辅助类。

## Comparer 类

```csharp
using System;
using System.Collections.Generic;
namespace WorkingWithVisualStudio.Tests {
public class Comparer {
public static Comparer Get(Func func) {
return new Comparer(func);
}
}
public class Comparer : Comparer, IEqualityComparer {
private Func comparisonFunction;
public Comparer(Func func) {
comparisonFunction = func;
}
public bool Equals(T x, T y) {
return comparisonFunction(x, y);
}
public int GetHashCode(T obj) {
return obj.GetHashCode();
}
}
}
```

## 清单 7-9. WorkingWithVisualStudio.Tests 项目中 Comparer.cs 文件的内容

这些类将允许我使用 lambda 表达式创建`IEqualityComparer<T>`对象，而不必为每种想要进行的比较类型定义一个新类。这不是必需的，但它将简化我的单元测试类中的代码，使其更易于阅读和维护。

现在我可以轻松地进行比较，从而说明应用程序中组件之间的依赖关系问题。我在`WorkingWithVisualStudio.Tests`项目中添加了一个名为`HomeControllerTests.cs`的新类，并用它来定义清单 7-10 中所示的单元测试。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using WorkingWithVisualStudio.Controllers;
using WorkingWithVisualStudio.Models;
using Xunit;
namespace WorkingWithVisualStudio.Tests {
public class HomeControllerTests {
[Fact]
public void IndexActionModelIsComplete() {
// Arrange
var controller = new HomeController();
// Act
var model = (controller.Index() as ViewResult)?.ViewData.Model
as IEnumerable;
// Assert
Assert.Equal(SimpleRepository.SharedRepository.Products, model,
Comparer.Get((p1, p2) => p1.Name == p2.Name
&& p1.Price == p2.Price));
}
}
}
```

## 清单 7-10. WorkingWithVisualStudio.Tests 项目中的 HomeControllerTests.cs 文件

该清单中的单元测试检查`Index`操作方法是否将存储库中的所有对象传递给视图。（暂时忽略测试的“执行”部分；我将在第 17 章中解释`ViewResult`类及其在 MVC 应用程序中的作用。目前，只需知道我正在获取由`Index`操作方法返回的模型数据即可。）

如果运行此测试，您将看到它失败，表明存储库中的对象集与`Index`方法返回的对象集不同。但在弄清楚测试失败的原因时，存在一个问题：测试本应对`Home`控制器进行操作，但控制器类依赖于`SimpleRepository`类，这使得很难判断测试揭示的是其目标类的问题，还是应用程序其他部分的问题。

这个示例应用程序足够简单，您只需查看`HomeController`和`SimpleRepository`类的代码就能轻松找出问题。但在实际应用程序中，视觉检查并不容易，因为依赖链可能使理解测试失败的原因变得困难。通常，存储库会依赖于某种持久化存储系统（例如数据库）以及提供对其访问权限的库，而单元测试可能会作用于整个复杂组件链，其中任何一个组件都可能导致问题。

当单元测试针对应用程序的小部分（例如单个方法或类）时，它们才有效。我需要的是将`Home`控制器与应用程序的其余部分隔离开来的能力，以便限制测试范围并排除存储库可能造成的任何影响。

## 隔离组件

隔离组件的关键是使用 C#接口。为了将控制器与存储库分离，我在`Models`文件夹中添加了一个名为`IRepository.cs`的新类文件，并用它来定义清单 7-11 中所示的接口。

```csharp
using System.Collections.Generic;
namespace WorkingWithVisualStudio.Models {
public interface IRepository {
IEnumerable Products { get; }
void AddProduct(Product p);
}
}
```

## 清单 7-11. Models 文件夹中 IRepository.cs 文件的内容

这个接口没有什么特别之处（除了它没有定义 Web 应用程序中通常需要的完整操作集；有关更真实和完整的示例，请参见第 8 章）。然而，添加这样的接口使我能够轻松地隔离组件以进行测试。第一步是更新`SimpleRepository`类，使其实现新接口，如清单 7-12 所示。

```csharp
using System.Collections.Generic;
namespace WorkingWithVisualStudio.Models {
public class SimpleRepository : IRepository {
private static SimpleRepository sharedRepository = new SimpleRepository();
private Dictionary products
= new Dictionary();
public static SimpleRepository SharedRepository => sharedRepository;
public SimpleRepository() {
var initialItems = new[] {
new Product { Name = "Kayak", Price = 275M },
new Product { Name = "Lifejacket", Price = 48.95M },
new Product { Name = "Soccer ball", Price = 19.50M },
new Product { Name = "Corner flag", Price = 34.95M }
};
foreach (var p in initialItems) {
AddProduct(p);
}
products.Add("Error", null);
}
public IEnumerable Products => products.Values;
public void AddProduct(Product p) => products.Add(p.Name, p);
}
}
```

## 清单 7-12. 在 SimpleRepository.cs 文件中实现接口

下一步是修改控制器，使其用于引用存储库的属性使用接口而不是类类型，如清单 7-13 所示。

> **提示**
>
> ASP.NET Core MVC 支持一种更优雅的方法来解决此问题，称为依赖注入，我将在第 18 章中描述。依赖注入常常引起混淆，因此在本章中，我将以更简单、更手动的方式隔离组件。

```csharp
using Microsoft.AspNetCore.Mvc;
using WorkingWithVisualStudio.Models;
using System.Linq;
namespace WorkingWithVisualStudio.Controllers {
public class HomeController : Controller {
public IRepository Repository = SimpleRepository.SharedRepository;
public IActionResult Index() => View(Repository.Products
.Where(p => p?.Price  View();
[HttpPost]
public IActionResult AddProduct(Product p) {
Repository.AddProduct(p);
return RedirectToAction("Index");
}
}
}
```

## 清单 7-13. 在 HomeController.cs 文件中添加 Repository 属性

这看起来可能不是一个重大的变化，但它允许我在测试期间更改控制器使用的存储库，这就是我隔离控制器的方式。在清单 7-14 中，我更新了控制器单元测试，使其使用存储库的特殊版本。

```
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using WorkingWithVisualStudio.Controllers;
using WorkingWithVisualStudio.Models;
using Xunit;
namespace WorkingWithVisualStudio.Tests {
public class HomeControllerTests {
class ModelCompleteFakeRepository : IRepository {
public IEnumerable Products { get; } = new Product[] {
new Product { Name = "P1", Price = 275M },
new Product { Name = "P2", Price = 48.95M },
new Product { Name = "P3", Price = 19.50M },
new Product { Name = "P3", Price = 34.95M }};
public void AddProduct(Product p) {
// do nothing - not required for test
}
}
[Fact]
public void IndexActionModelIsComplete() {
// Arrange
var controller = new HomeController();
controller.Repository = new ModelCompleteFakeRepository();
// Act
var model = (controller.Index() as ViewResult)?.ViewData.Model
as IEnumerable;
// Assert
Assert.Equal(controller.Repository.Products, model,
Comparer.Get((p1, p2) => p1.Name == p2.Name
&& p1.Price == p2.Price));
}
}
}
```

清单 7-14. 在 `HomeControllerTests.cs` 文件的单元测试中隔离控制器

我定义了一个`IRepository`接口的假实现，它只实现了测试所需的属性，并使用始终一致的数据（在使用真实数据库时可能并非如此，尤其是当您与其他会进行自己更改的开发人员共享数据库时）。

修订后的单元测试仍然失败，这表明问题是由`HomeController`类中的`Index`操作方法引起的，而不是它所依赖的组件。单元测试所作用的操作方法足够简单，以至于通过检查它就能明显看出问题所在。

```
...
public IActionResult Index() => View(Repository.Products.Where(p => p.Price < 50));
...
```

问题源于使用了 LINQ 的 `Where` 方法，该方法用于过滤掉所有 `Price` 属性值大于等于 50 的 `Product` 对象。此时，我已经对问题的原因有了明确的线索，但在进行修正之前，创建一个测试来确认问题是一个好习惯，如清单 7-15 所示。

**提示**

这些测试中存在大量重复。我将在下一节中描述如何简化测试。

```
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using WorkingWithVisualStudio.Controllers;
using WorkingWithVisualStudio.Models;
using Xunit;
namespace WorkingWithVisualStudio.Tests {
public class HomeControllerTests {
class ModelCompleteFakeRepository : IRepository {
public IEnumerable Products { get; } = new Product[] {
new Product { Name = "P1", Price = 275M },
new Product { Name = "P2", Price = 48.95M },
new Product { Name = "P3", Price = 19.50M },
new Product { Name = "P3", Price = 34.95M }};
public void AddProduct(Product p) {
// 不做任何操作——测试不需要
}
}
[Fact]
public void IndexActionModelIsComplete() {
// 准备
var controller = new HomeController();
controller.Repository = new ModelCompleteFakeRepository();
// 执行
var model = (controller.Index() as ViewResult)?.ViewData.Model
as IEnumerable;
// 断言
Assert.Equal(controller.Repository.Products, model,
Comparer.Get((p1, p2) => p1.Name == p2.Name
&& p1.Price == p2.Price));
}
class ModelCompleteFakeRepositoryPricesUnder50 : IRepository {
public IEnumerable Products { get; } = new Product[] {
new Product { Name = "P1", Price = 5M },
new Product { Name = "P2", Price = 48.95M },
new Product { Name = "P3", Price = 19.50M },
new Product { Name = "P3", Price = 34.95M }};
public void AddProduct(Product p) {
// 不做任何操作——测试不需要
}
}
[Fact]
public void IndexActionModelIsCompletePricesUnder50() {
// 准备
var controller = new HomeController();
controller.Repository = new ModelCompleteFakeRepositoryPricesUnder50();
// 执行
var model = (controller.Index() as ViewResult)?.ViewData.Model
as IEnumerable;
// 断言
Assert.Equal(controller.Repository.Products, model,
Comparer.Get((p1, p2) => p1.Name == p2.Name
&& p1.Price == p2.Price));
}
}
}
```

清单 7-15. 在 `HomeControllerTests.cs` 文件中添加测试

我定义了一个新的假存储库，其中只包含 `Price` 值小于 50 的 `Product` 对象，并在一个新测试中使用了它。如果你运行这个测试，你会发现它通过了，这进一步证实了问题是由 `Index` 操作方法中使用 `Where` 方法引起的。

在实际项目中，理解测试失败的原因是你需要将测试目的与应用程序规范进行协调的时刻。很可能 `Index` 方法本就应该按 `Price` 过滤 `Product` 对象，在这种情况下，测试需要被修订。这是一种常见的结果，测试失败并不总是意味着应用程序中存在真正的问题。另一方面，如果 `Index` 操作方法不应该过滤模型对象，那么就需要进行修正，如清单 7-16 所示。

## 理解测试驱动开发

在本章中，我遵循了最常用的单元测试风格，即先编写应用程序功能，然后进行测试以确保其按预期工作。这种方式很流行，因为大多数开发者首先考虑的是应用程序代码，测试是其次的（我当然也属于这一类）。

这种方法的问题在于，它往往会产生只关注应用程序代码中难以编写或需要大量调试部分的单元测试，从而导致功能的某些方面仅被部分测试或完全未被测试。

另一种方法是测试驱动开发（TDD）。TDD 有很多变体，但其核心思想是在实现功能之前先编写该功能的测试。先编写测试会让你更仔细地思考你正在实现的规范，以及如何判断一个功能是否已正确实现。TDD 不是直接深入实现细节，而是让你提前考虑成功或失败的衡量标准。

你编写的测试最初都会失败，因为你的新功能尚未实现。但随着你向应用程序添加代码，你的测试会逐渐从红色变为绿色，当功能完成时，所有测试都将通过。TDD 需要自律，但它确实能产生更全面的测试集，并可能带来更健壮、更可靠的代码。

```csharp
using Microsoft.AspNetCore.Mvc;
using WorkingWithVisualStudio.Models;
using System.Linq;
namespace WorkingWithVisualStudio.Controllers {
public class HomeController : Controller {
public IRepository Repository = SimpleRepository.SharedRepository;
public IActionResult Index() => View(Repository.Products);
[HttpGet]
public IActionResult AddProduct() => View(new Product());
[HttpPost]
public IActionResult AddProduct(Product p) {
Repository.AddProduct(p);
return RedirectToAction("Index");
}
}
}
```

清单 7-16. 在 `HomeController.cs` 文件中移除 LINQ 过滤器

如果再次运行测试，你会发现它们全部通过，如图 7-6 所示。

![A338050_6_En_7_Fig6_HTML.jpg](img/A338050_6_En_7_Fig6_HTML.jpg)

图 7-6. 所有测试通过

对于这样一个简单的问题，这可能看起来需要做很多工作，但在实际应用中，测试特定组件的能力至关重要。只有当你能够有效地隔离组件时，才能达到识别问题并编写测试来验证修复的程度。

## 改进单元测试

上一节介绍了编写单元测试和在 Visual Studio 中运行测试的基本方法，并强调了隔离被测试组件的重要性。在本节中，我将介绍一些更高级的工具和功能，你可以使用它们更简洁、更具表现力地编写测试。如果你深入单元测试的文化，你最终可能会拥有大量测试代码，而这些代码的清晰度就变得很重要，尤其是在开发及维护期间，你需要修改测试以反映它们所应用的应用程序的变化。

### 参数化单元测试

我为 `HomeController` 类编写的测试揭示了一个仅在某些数据值下才存在的问题。为了测试这种情况，我最终创建了两个相似的测试，每个测试都有自己的假存储库。这是一种重复的方法，尤其是因为这些测试之间的唯一区别是假存储库中 `Product` 对象的 `Price` 属性所使用的 `decimal` 值集合。

`xUnit.net` 支持参数化测试，其中测试中使用的数据被从测试中分离出来，以便单个方法可以用于多个测试。在清单 7-17 中，我使用了参数化测试功能来消除 `HomeController` 类测试中的重复。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using WorkingWithVisualStudio.Controllers;
using WorkingWithVisualStudio.Models;
using Xunit;
namespace WorkingWithVisualStudio.Tests {
public class HomeControllerTests {
class ModelCompleteFakeRepository : IRepository {
public IEnumerable Products { get; set; }
public void AddProduct(Product p) {
// 不做任何操作——测试不需要
}
}
[Theory]
[InlineData(275, 48.95, 19.50, 24.95)]
[InlineData(5, 48.95, 19.50, 24.95)]
public void IndexActionModelIsComplete(decimal price1, decimal price2,
decimal price3, decimal price4) {
// 准备
var controller = new HomeController();
controller.Repository = new ModelCompleteFakeRepository {
Products = new Product[] {
new Product {Name = "P1", Price = price1 },
new Product {Name = "P2", Price = price2 },
new Product {Name = "P3", Price = price3 },
new Product {Name = "P4", Price = price4 },
}
};
// 操作
var model = (controller.Index() as ViewResult)?.ViewData.Model
as IEnumerable;
// 断言
Assert.Equal(controller.Repository.Products, model,
Comparer.Get((p1, p2) => p1.Name == p2.Name
&& p1.Price == p2.Price));
}
}
}
```

清单 7-17. 在 `HomeControllerTests.cs` 文件中参数化单元测试

参数化单元测试使用 `Theory` 属性进行标记，而不是标准测试中使用的 `Fact` 属性。我还使用了 `InlineData` 属性，它允许我为单元测试方法定义的参数指定值。C# 限制了在属性中表达数据值的方式，因此我在测试方法上定义了四个 `decimal` 参数，并使用 `InlineData` 属性为它们提供值。我在测试方法中使用这些 `decimal` 值来生成一个 `Product` 对象数组，并用它来设置伪造仓库对象的 `Products` 属性。

每个 `Inline` 属性定义一个独立的单元测试，在 Visual Studio 测试资源管理器中显示为不同的条目，如图 7-7 所示。测试资源管理器条目会显示将用于单元测试方法参数的值。

![A338050_6_En_7_Fig7_HTML.jpg](img/A338050_6_En_7_Fig7_HTML.jpg)

图 7-7. Visual Studio 测试资源管理器中的参数化测试

## 从方法或属性获取测试数据

在属性中表达数据的限制削弱了 `InlineData` 属性的实用性，但另一种方法是创建一个静态方法或属性，返回测试所需的对象。在这种情况下，数据定义方式没有限制，你可以创建更广泛的测试值。为了演示其工作原理，我在单元测试项目中添加了一个名为 `ProductTestData.cs` 的类文件，并用它来定义清单 7-18 中所示的类。

```csharp
using System.Collections;
using System.Collections.Generic;
using WorkingWithVisualStudio.Models;
namespace WorkingWithVisualStudio.Tests {
public class ProductTestData : IEnumerable {
public IEnumerator GetEnumerator() {
yield return new object[] { GetPricesUnder50() };
yield return new object[] { GetPricesOver50 };
}
IEnumerator IEnumerable.GetEnumerator() {
return this.GetEnumerator();
}
private IEnumerable GetPricesUnder50() {
decimal[] prices = new decimal[] { 275, 49.95M, 19.50M, 24.95M };
for (int i = 0; i < prices.Length; i++) {
yield return new Product { Name = $"P{i + 1}", Price = prices[i] };
}
}
private IEnumerable GetPricesOver50() {
return new Product[] {
new Product { Name = "P1", Price = 5 },
new Product { Name = "P2", Price = 48.95M },
new Product { Name = "P3", Price = 19.50M },
new Product { Name = "P4", Price = 24.95M }};
}
}
}
```

清单 7-18. `WorkingWithVisualStudio.Tests` 项目中 `ProductTestData.cs` 文件的内容

# 隔离组件与模拟框架

有效隔离组件需要类的假实现来提供测试数据或检查组件的行为是否符合预期。在之前的示例中，我创建了一个实现`IRepository`接口的类。这是一种有效的方法，但它确实会导致为每种想要运行的测试创建实现类。例如，清单 7-20 展示了一个测试的添加，该测试检查`Index`操作方法仅调用`Products`方法一次。（当担心组件对存储库进行重复查询导致多次数据库查询时，这种测试很常见。）

测试数据通过一个实现了`IEnumerable<object[]>`接口的类提供，该类返回一个对象数组序列。序列中的每个对象数组包含一组将传递给测试方法的参数。我将重新定义测试方法，使其接受一个`Product`对象数组，这为测试数据增加了一层结构。这一层是对象数组的枚举，每个对象数组包含一个`Product`对象数组。测试数据中的这种深度结构可能会令人困惑，但正确理解它很重要，因为如果 Xunit.net 尝试传递给测试方法的参数数量与方法签名不匹配，你的测试将无法工作。

我喜欢这样构建测试数据类：用`private`方法或属性定义单独的测试数据集，然后通过`GetEnumerator`方法将它们组合成对象数组序列。为了演示不同的技术，我同时使用方法属性和属性创建了`Product`对象数组，但在自己的项目中我倾向于使用一种方法（具体选择哪种取决于我正在测试的数据类型）。清单 7-19 展示了如何使用带有`Theory`属性的测试数据类来设置测试。

**提示**
如果你想将测试数据与单元测试放在同一个类中，可以使用`MemberData`属性代替`ClassData`。`MemberData`属性通过一个字符串进行配置，该字符串指定一个静态方法的名称，该方法将提供`IEnumerable<object[]>`，其中序列中的每个对象数组都是测试方法的一组参数。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using WorkingWithVisualStudio.Controllers;
using WorkingWithVisualStudio.Models;
using Xunit;
namespace WorkingWithVisualStudio.Tests {
public class HomeControllerTests {
class ModelCompleteFakeRepository : IRepository {
public IEnumerable Products { get; set; }
public void AddProduct(Product p) {
// 不做任何操作——测试不需要
}
}
[Theory]
[ClassData(typeof(ProductTestData))]
public void IndexActionModelIsComplete(Product[] products ) {
// 准备
var controller = new HomeController();
controller.Repository = new ModelCompleteFakeRepository {
Products = products
};
// 操作
var model = (controller.Index() as ViewResult)?.ViewData.Model
as IEnumerable;
// 断言
Assert.Equal(controller.Repository.Products, model,
Comparer.Get((p1, p2) => p1.Name == p2.Name
&& p1.Price == p2.Price));
}
}
}
```

清单 7-19. 在`HomeControllerTests.cs`文件中使用测试数据类

`ClassData`属性通过测试数据类的类型进行配置，在本例中为`ProductTestData`。运行测试时，Xunit.net 会创建`ProductTestData`类的新实例，并使用它来获取测试的测试数据序列。

**注意**
如果你查看测试资源管理器中的测试列表，会发现`IndexActionModelIsComplete`测试只有一个条目，即使`ProductTestData`类提供了两组测试数据。当测试数据对象无法序列化时会发生这种情况，可以通过将`Serializable`属性应用于测试对象来解决。

## 改进伪造实现

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using WorkingWithVisualStudio.Controllers;
using WorkingWithVisualStudio.Models;
using Xunit;
using System;
namespace WorkingWithVisualStudio.Tests {
public class HomeControllerTests {
class ModelCompleteFakeRepository : IRepository {
public IEnumerable Products { get; set; }
public void AddProduct(Product p) {
// do nothing - not required for test
}
}
[Theory]
[ClassData(typeof(ProductTestData))]
public void IndexActionModelIsComplete(Product[] products ) {
// Arrange
var controller = new HomeController();
controller.Repository = new ModelCompleteFakeRepository {
Products = products
};
// Act
var model = (controller.Index() as ViewResult)?.ViewData.Model
as IEnumerable;
// Assert
Assert.Equal(controller.Repository.Products, model,
Comparer.Get((p1, p2) => p1.Name == p2.Name
&& p1.Price == p2.Price));
}
class PropertyOnceFakeRepository : IRepository {
public int PropertyCounter { get; set; } = 0;
public IEnumerable Products {
get {
PropertyCounter++;
return new[] { new Product { Name = "P1", Price = 100 } };
}
}
public void AddProduct(Product p) {
// do nothing - not required for test
}
}
[Fact]
public void RepositoryPropertyCalledOnce() {
// Arrange
var repo = new PropertyOnceFakeRepository();
var controller = new HomeController { Repository = repo };
// Act
var result = controller.Index();
// Assert
Assert.Equal(1, repo.PropertyCounter);
}
}
}
```

清单 7-20. 向`HomeControllerTests.cs`文件添加单元测试

# 使用Moq进行单元测试

假实现并不总是简单的数据源；它们也可以用来评估组件执行工作的方式。在这种情况下，我添加了一个简单的计数器属性，每次读取假存储库的`Products`属性时都会递增，并使用`Assert.Equal`方法确保该属性只被调用一次。

## 添加模拟框架

像这样创建假对象会变得难以控制，而重新控制局面的最佳方法是使用假框架，也称为模拟框架。（假对象和模拟对象之间存在技术差异，但现代测试工具为了易用性模糊了它们之间的界限，因此我将互换使用这些术语。）我在本章中使用的框架叫做 Moq，表 7-4 对其进行了描述。

**表 7-4. Moq 的上下文**

| 问题 | 答案 |
| --- | --- |
| 它是什么？ | Moq 是一个用于创建应用程序中组件假实现的软件包。 |
| 为什么它有用？ | 模拟框架使得创建假组件来隔离应用程序的各个部分以进行单元测试变得更加容易。 |
| 如何使用它？ | Moq 使用 lambda 表达式来定义假组件的功能，并且只需要定义测试中使用的功能。 |
| 是否有陷阱或限制？ | 熟悉语法可能需要一些努力。有关文档和示例，请参见[`https://github.com/Moq/moq4`](https://github.com/Moq/moq4)。 |
| 是否有替代方案？ | 有几种可选的框架可用，包括 NSubstitute（[`http://nsubstitute.github.io`](http://nsubstitute.github.io)）和 FakeItEasy（[`http://fakeiteasy.github.io`](http://fakeiteasy.github.io)）。所有这些框架都提供类似的功能，选择它们取决于你偏好的语法。 |
| 自 MVC 5 以来是否有变化？ | 模拟框架的使用特定于单元测试，不是 ASP.NET Core MVC 的要求。 |

在我撰写本章时，正值.NET Core 的早期阶段，主要的模拟包尚未支持它。微软创建了 Moq 项目的一个特殊分支，并将其移植以与.NET Core 一起工作，因此这就是我将在本书中使用的包。然而，由于这不是 Moq 的主流版本，需要额外的步骤来配置 NuGet 以下载微软包。

我从 Visual Studio 的“工具”菜单中选择“选项”，然后导航到“NuGet 包管理器”➤“包源”部分，如图 7-8 所示。这允许配置包的源。

![A338050_6_En_7_Fig8_HTML.jpg](img/A338050_6_En_7_Fig8_HTML.jpg)

**图 7-8. 配置 NuGet 包源**

我点击了绿色的加号按钮，并在“名称”和“源”字段中输入了表 7-5 中显示的详细信息。

**表 7-5. NuGet 源所需的设置**

| 字段 | 值 |
| --- | --- |
| 名称 | `ASP.NET Contrib` |
| 源 | `https://www.myget.org/F/aspnet-contrib/api/v3/index.json` |

我点击“更新”按钮以使用字段值，然后点击“确定”按钮关闭设置窗口。

> **提示**
> 使用微软版本的 Moq 是一种短期措施，一旦主要开发工作增加了对.NET Core 的支持，你就不必再使用它了。届时，你将能够按照[`http://github.com/moq/moq4`](http://github.com/moq/moq4)上的说明安装 Moq。

在清单 7-21 中，我将微软版本的 Moq 包（称为`moq.netcore`）添加到了单元测试项目的`project.json`文件中，同时添加了`moq.netcore`所依赖的`System.Diagnostics.TraceSource`包。

```json
{
  "version": "1.0.0-*",
  "testRunner": "xunit",
  "dependencies": {
    "Microsoft.NETCore.App": {
      "type": "platform",
      "version": "1.0.0"
    },
    "xunit": "2.1.0",
    "dotnet-test-xunit": "2.2.0-preview2-build1029",
    "WorkingWithVisualStudio": "1.0.0",
    "moq.netcore": "4.4.0-beta8",
    "System.Diagnostics.TraceSource": "4.0.0"
  },
  "frameworks": {
    "netcoreapp1.0": {
      "imports": ["dotnet5.6", "portable-net45+win8"]
    }
  }
}
```

**清单 7-21. 将 Moq 添加到 WorkingWithVisualStudio.Tests 项目的 project.json 文件中**

## 创建模拟对象

创建模拟对象意味着告诉 Moq 你想要什么类型的对象，配置其行为，并将该对象应用于测试的主题。在清单 7-22 中，我使用了 Moq 来替换`HomeController`测试中的两个假存储库。

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using WorkingWithVisualStudio.Controllers;
using WorkingWithVisualStudio.Models;
using Xunit;
using System;
using Moq;

namespace WorkingWithVisualStudio.Tests {
    public class HomeControllerTests {
        [Theory]
        [ClassData(typeof(ProductTestData))]
        public void IndexActionModelIsComplete(Product[] products ) {
            // 准备
            var mock = new Mock<IRepository>();
            mock.SetupGet(m => m.Products).Returns(products);
            var controller = new HomeController { Repository = mock.Object };

            // 执行
            var model = (controller.Index() as ViewResult)?.ViewData.Model
                as IEnumerable<Product>;

            // 断言
            Assert.Equal(controller.Repository.Products, model,
                Comparer.Get((p1, p2) => p1.Name == p2.Name
                    && p1.Price == p2.Price));
        }

        [Fact]
        public void RepositoryPropertyCalledOnce() {
            // 准备
            var mock = new Mock<IRepository>();
            mock.SetupGet(m => m.Products)
                .Returns(new[] { new Product { Name = "P1", Price = 100 } });
            var controller = new HomeController { Repository = mock.Object };

            // 执行
            var result = controller.Index();

            // 断言
            mock.VerifyGet(m => m.Products, Times.Once);
        }
    }
}
```

**清单 7-22. 在 `HomeControllerTests.cs` 文件中使用 Mock 对象**

使用 Moq 让我能够移除 `IRepository` 接口的虚假实现，并用几行代码取而代之。我不打算详细说明 Moq 支持的各种功能，但我会解释在示例中使用 Moq 的方式。（有关 Moq 的示例和文档，请参见 [`https://github.com/Moq/moq4`](https://github.com/Moq/moq4)。本书其余部分在解释如何对不同类型的 MVC 组件进行单元测试时，也会提供相关示例。）

第一步是创建一个新的 `Mock` 对象实例，并指定应实现的接口，如下所示：

```csharp
...
var mock = new Mock<IRepository>();
...
```

我创建的 `Mock` 对象将模拟 `IRepository` 接口。下一步是定义测试所需的功能。与接口的常规类实现不同，mock 对象仅配置测试所需的行为。对于第一个 mock 仓库，我需要实现 `Product` 属性，使其返回通过 `ClassData` 属性传递给测试方法的 `Product` 对象集合，如下所示：

```csharp
...
mock.SetupGet(m => m.Products).Returns(products);
...
```

`SetupGet` 方法用于实现属性的 getter。该方法的参数是一个 lambda 表达式，用于指定要实现的属性，在本例中为 `Products`。`Returns` 方法在 `SetupGet` 方法的结果上调用，用于指定读取属性值时返回的结果。我对第二个 mock 仓库采用了相同的方法，但指定了一个固定值，如下所示：

```csharp
mock.SetupGet(m => m.Products)
    .Returns(new[] { new Product { Name = "P1", Price = 100 } });
```

`Mock` 类定义了一个 `Object` 属性，该属性返回一个实现了指定接口并具有已定义行为的对象。在两个单元测试中，我都使用 `Object` 属性来获取仓库，以配置控制器，如下所示：

```csharp
var controller = new HomeController { Repository = mock.Object };
```

我使用的最后一个 Moq 功能是检查 `Products` 属性是否被调用了一次，如下所示：

```csharp
mock.VerifyGet(m => m.Products, Times.Once);
```

`VerifyGet` 方法是 `Mock` 类定义的方法之一，用于在测试完成后检查 mock 对象的状态。在本例中，`VerifyGet` 方法允许我检查 `Products` 属性方法被读取的次数。`Times.Once` 值指定：如果该属性未被恰好读取一次，`VerifyGet` 方法应抛出异常，这将导致测试失败。（测试中通常使用的 `Assert` 方法在测试失败时通过抛出异常来工作，这就是为什么在使用 mock 对象时，`VerifyGet` 方法可以替代 `Assert` 方法。）

# 总结

本章大部分内容聚焦于单元测试，这是提高代码质量的有力工具。单元测试并非适合每一位开发者，但值得尝试，即使仅用于复杂功能或问题诊断，它也能发挥作用。我描述了 `xUnit.net` 测试框架的使用，解释了隔离组件进行测试的重要性，并演示了一些简化单元测试代码的工具和技术。在下一章中，我将开始开发一个更贴近实际的 `MVC` 应用程序，向您展示不同的功能组件如何协同工作，然后再深入探讨本书第二部分中的各个细节。

## 8. SportsStore：一个真实的应用程序

在前几章中，我构建了快速而简单的 `MVC` 应用程序。我描述了 `MVC` 模式、关键的 `C#` 特性以及优秀的 `MVC` 开发者所需的工具类型。现在，是时候将所有内容整合起来，构建一个简单但真实的电子商务应用程序了。

我的应用程序名为 SportsStore，将遵循各地在线商店的经典方法。我将创建一个在线产品目录，客户可以按类别和页面进行浏览；一个购物车，用户可以在其中添加和删除产品；以及一个结账页面，客户可以在其中输入其配送详细信息。我还将创建一个管理区域，其中包含用于管理目录的创建、读取、更新和删除（`CRUD`）功能，并且我会对其进行保护，以便只有登录的管理员才能进行更改。

在本章及后续章节中，我的目标是通过创建一个尽可能真实的示例，让您了解真实的 `MVC` 开发是什么样的。当然，我想专注于 `ASP.NET Core MVC`，因此我简化了与外部系统（如数据库）的集成，并完全省略了其他系统（如支付处理）。

在构建所需的基础设施层级时，您可能会觉得进度有点慢，但对 `MVC` 应用程序的初始投入会带来回报，最终形成可维护、可扩展、结构良好的代码，并具备出色的单元测试支持。

### 单元测试

我一直在强调 `MVC` 中单元测试的便捷性，以及单元测试如何成为开发过程中重要且有用的一部分。您将在本书的这一部分中看到这一点，因为我将详细说明与关键 `MVC` 功能相关的单元测试和技术。

我知道这并非普遍观点。如果您不想进行单元测试，我完全理解。为此，当我有纯粹关于测试的内容要讲时，我会将其放在像这样的侧边栏中。如果您对单元测试不感兴趣，可以跳过这些部分，SportsStore 应用程序仍然可以正常运行。您无需进行任何单元测试即可获得 `ASP.NET Core MVC` 的技术优势，当然，对测试的支持是采用 `ASP.NET Core MVC` 的一个关键原因。

我在 SportsStore 应用程序中使用的大多数 `MVC` 功能在本书后面都有专门的章节。为了避免在此重复所有内容，我只会告诉您足够理解示例应用程序所需的信息，并引导您前往其他章节获取深入信息。

我将逐步说明构建应用程序所需的每个步骤，以便你了解 `MVC` 各功能如何协同工作。在创建视图时，请特别留意。如果你没有严格按照示例操作，可能会得到一些奇怪的结果。

> **注意**
> 微软已宣布，用于创建 `ASP.NET Core MVC` 应用程序的工具将在下一版 `Visual Studio` 中发生变化。请参阅本书在 Apress.com 上的页面，以获取新工具发布时的更新信息。

## 入门指南

如果你打算在阅读本书这部分内容时，在自己的电脑上编写 SportsStore 应用程序的代码，则需要安装 `Visual Studio`，并确保安装了 `LocalDB` 选项，这是持久化存储数据所必需的。

> **注意**
> 如果你只想跟随项目进度而不必重新创建项目，那么你可以从 Apress.com 提供的本书免费源代码下载中获取 SportsStore 项目。当然，你无需完全照做。我已经尽量让截图和代码清单易于理解，以防你是在火车上、咖啡馆等场所阅读本书。

## 创建 MVC 项目

我将沿用前几章使用的基本方法，即从一个空项目开始，然后添加所有需要的配置文件和组件。我首先从 `Visual Studio` 的“文件”菜单中选择“新建”➤“项目”，然后选择“ASP.NET Core Web 应用程序 (.NET Core)”项目模板，如图 8-1 所示。我将项目名称设置为 SportsStore，并单击“确定”按钮。

![A338050_6_En_8_Fig1_HTML.jpg](img/A338050_6_En_8_Fig1_HTML.jpg)

**图 8-1.** 选择项目类型

我选择了“空”模板，如图 8-2 所示，并单击“确定”按钮创建 SportsStore 项目。

![A338050_6_En_8_Fig2_HTML.jpg](img/A338050_6_En_8_Fig2_HTML.jpg)

**图 8-2.** 选择项目模板

## 添加 NuGet 包

“空”项目模板安装了基本的 `ASP.NET Core` 功能，但需要额外的包来提供 `MVC` 应用程序所需的功能。清单 8-1 显示了我对 `project.json` 文件所做的添加，以添加开始使用 SportsStore 应用程序所需的包。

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
    "Microsoft.AspNetCore.Razor.Tools": {
      "version": "1.0.0-preview2-final",
      "type": "build"
    },
    "Microsoft.AspNetCore.StaticFiles": "1.0.0",
    "Microsoft.AspNetCore.Mvc": "1.0.0"
  },
  "tools": {
    "Microsoft.AspNetCore.Razor.Tools": "1.0.0-preview2-final",
    "Microsoft.AspNetCore.Server.IISIntegration.Tools": "1.0.0-preview2-final"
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
    "configProperties": {
      "System.GC.Server": true
    }
  }
}
```

```markdown
"publishOptions": {

    "include": ["wwwroot","web.config"]

  },

  "scripts": {

    "postpublish": [ "dotnet publish-iis --publish-folder %publish:OutputPath% --framework %publish:FullTargetFramework%" ]

  }

}

```

**清单 8-1.** 在 `project.json` 文件中添加 NuGet 包

我添加到 `project.json` 文件 `dependencies` 部分的包提供了开始 MVC 开发所需的最基本功能。随着 SportsStore 应用程序的开发，我还会添加其他包，但这些包是一个很好的起点，如表 8-1 所述。

**表 8-1.** `project.json` 文件中额外的 NuGet 包

| 名称 | 描述 |
| --- | --- |
| ... | ... |

`Microsoft.AspNetCore.Mvc`
此包包含 ASP.NET Core MVC，并提供对控制器和 Razor 视图等核心功能的访问。

`Microsoft.AspNetCore.StaticFiles`
此包支持从 `wwwroot` 文件夹提供静态文件，例如图片、JavaScript 和 CSS。

`Microsoft.AspNetCore.Razor.Tools`
此包为 Razor 视图提供工具支持，包括内置标签帮助程序的 IntelliSense，我在 SportsStore 应用程序的视图中使用了这些帮助程序。

除了 `dependencies` 部分中的包之外，清单 8-1 还在 `project.json` 文件的 `tools` 部分中添加了一项配置，该配置将 `Microsoft.AspNetCore.Razor.Tools` 包配置为在 Visual Studio 中使用，并为内置标签帮助程序启用 IntelliSense，这些帮助程序用于创建针对 MVC 应用程序配置定制的 HTML 内容。

## 创建文件夹结构

下一步是添加将包含 MVC 应用程序所需应用程序组件的文件夹：模型、控制器和视图。对于表 8-2 中描述的每个文件夹，在解决方案资源管理器中右键单击 SportsStore 项目项（`src` 文件夹内的项），从弹出菜单中选择“添加 ➤ 新建文件夹”，然后设置文件夹名称。稍后还需要其他文件夹，但这些文件夹反映了 MVC 应用程序的主要部分，足以开始使用。

**表 8-2. SportsStore 项目所需的文件夹**

| 名称 | 描述 |
| --- | --- |
| `Models` | 此文件夹将包含模型类。 |
| `Controllers` | 此文件夹将包含控制器类。 |
| `Views` | 此文件夹包含与视图相关的所有内容，包括单个 Razor 文件、视图启动文件和视图导入文件。 |

## 配置应用程序

ASP.NET Core MVC 应用程序依赖于多个配置文件。首先，在安装 NuGet 包之后，我需要编辑 `Startup` 类来告诉 ASP.NET 使用它们，如清单 8-2 所示。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;

namespace SportsStore {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app,
                IHostingEnvironment env, ILoggerFactory loggerFactory) {
            app.UseDeveloperExceptionPage();
            app.UseStatusCodePages();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

**清单 8-2. 在 Startup.cs 文件中启用功能**

`ConfigureServices` 方法用于设置共享对象，这些对象可以通过依赖注入功能在整个应用程序中使用，我将在第 18 章中描述该功能。我在 `ConfigureServices` 方法中调用的 `AddMvc` 方法是一个扩展方法，用于设置 MVC 应用程序中使用的共享对象。

`Configure` 方法用于设置接收和处理 HTTP 请求的功能。我在 `Configure` 方法中调用的每个方法都是一个扩展方法，用于设置 HTTP 请求处理器，如表 8-3 所述。

**表 8-3. 在 Start 类中调用的初始功能方法**

| 方法 | 描述 |
| --- | --- |
| `UseDeveloperExceptionPage()` | 此扩展方法显示应用程序中发生的异常的详细信息，这在开发过程中非常有用。它不应在已部署的应用程序中启用，我将在第 12 章中禁用此功能。 |
| `UseStatusCodePages()` | 此扩展方法向原本没有正文的 HTTP 响应（例如 `404 - Not Found` 响应）添加一条简单消息。 |
| `UseStaticFiles()` | 此扩展方法用于启用从 `wwwroot` 文件夹提供静态内容的功能。 |
| `UseMvcWithDefaultRoute()` | 此扩展方法用于启用具有默认配置的 ASP.NET Core MVC（我将在后续开发过程中对其进行修改）。 |

> **注意**
> `Startup` 类是 ASP.NET Core 的一个重要特性。我将在第 14 章中详细描述它。

接下来，我需要为 Razor 视图准备应用程序。右键单击 `Views` 文件夹，从弹出菜单中选择 **添加 ➤ 新建项**，然后从 **ASP.NET** 类别中选择 **MVC 视图导入页** 项，如图 8-3 所示。

![A338050_6_En_8_Fig3_HTML.jpg](img/A338050_6_En_8_Fig3_HTML.jpg)

**图 8-3.** 创建视图导入文件

单击 **添加** 按钮创建 `_ViewImports.cshtml` 文件，并将新文件的内容设置为与清单 8-3 一致。

```cshtml
@using SportsStore.Models
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

**清单 8-3.** `Views` 文件夹中 `_ViewImports.cshtml` 文件的内容

`@using` 语句允许我在视图中使用 `SportsStore.Models` 命名空间中的类型，而无需引用该命名空间。`@addTagHelper` 语句启用了内置的标记帮助器，我稍后将使用它来创建反映 SportsStore 应用程序配置的 HTML 元素。

## 创建单元测试项目

创建单元测试项目的过程与第 7 章中描述的过程相同。首先，使用 Windows 文件资源管理器在 `SportsStore` 解决方案文件夹中，与现有的 `src` 文件夹并列创建一个名为 `test` 的新文件夹。

接下来，返回 Visual Studio，右键单击 **SportsStore 解决方案** 项（解决方案资源管理器中的顶级项），并创建一个名为 `test` 的新解决方案文件夹。右键单击解决方案资源管理器中的新 `test` 文件夹，然后从弹出菜单中选择 **添加 ➤ 新建项目**。

从 **已安装 ➤ Visual C# ➤ Windows ➤ .NET Core** 类别中选择 **类库 (.NET Core)** 项目模板，如图 8-4 所示，并将项目名称设置为 `SportsStore.Tests`。

![A338050_6_En_8_Fig4_HTML.jpg](img/A338050_6_En_8_Fig4_HTML.jpg)

**图 8-4.** 创建单元测试项目

单击 **浏览** 按钮并导航到 `test` 文件夹。单击 **确定** 选择该文件夹，然后再次单击 **确定** 创建单元测试项目。

创建单元测试项目后，编辑其包含的 `project.json` 文件，使其与清单 8-4 一致，并添加测试和创建模拟对象所需的包。

> **注意**
> 我在清单 8-4 中使用的 `moq.netcore` 包需要对 Visual Studio 进行配置更改，如第 7 章的“添加模拟框架”部分所述。如果您没有按照该章中的示例操作，现在需要按照该部分描述的进行配置更改。

```json
{
  "version": "1.0.0-*",
  "testRunner": "xunit",
  "dependencies": {
    "Microsoft.NETCore.App": {
      "type": "platform",
      "version": "1.0.0"
    },
    "xunit": "2.1.0",
    "dotnet-test-xunit": "2.2.0-preview2-build1029",
    "moq.netcore": "4.4.0-beta8",
    "System.Diagnostics.TraceSource": "4.0.0",
    "SportsStore": "1.0.0"
  },
  "frameworks": {
    "netcoreapp1.0": {
      "imports": ["dotnet5.6", "portable-net45+win8"]
    }
  }
}
```

**清单 8-4.** 单元测试项目中 `project.json` 文件的内容

## 检查并运行应用程序

应用程序和单元测试项目已创建并配置完毕，可以开始开发。解决方案资源管理器应包含图 8-5 中所示的项。如果您看到不同的项或项不在相同的位置，将会出现问题，因此请花点时间检查所有内容是否都存在且位于正确的位置。

![A338050_6_En_8_Fig5_HTML.jpg](img/A338050_6_En_8_Fig5_HTML.jpg)

**图 8-5.** SportsStore 应用程序和单元测试项目的解决方案资源管理器

如果您从 **调试** 菜单中选择 **开始调试**（或者如果您更喜欢我在第 6 章中描述的迭代开发风格，则选择 **开始执行(不调试)**），您将看到一个错误页面，如图 8-6 所示。显示错误消息是因为应用程序中目前没有控制器来处理请求，我稍后将解决这个问题。

![A338050_6_En_8_Fig6_HTML.jpg](img/A338050_6_En_8_Fig6_HTML.jpg)

**图 8-6.** 运行 SportsStore 应用程序

## 启动领域模型

所有项目都从领域模型开始，它是 MVC 应用程序的核心。由于这是一个电子商务应用程序，我最需要的模型是产品模型。我在 `Models` 文件夹中添加了一个名为 `Product.cs` 的类文件，并用它来定义清单 8-5 中所示的类。

```csharp
namespace SportsStore.Models {
    public class Product {
        public int ProductID { get; set; }
        public string Name { get; set; }
        public string Description { get; set; }
        public decimal Price { get; set; }
        public string Category { get; set; }
    }
}
```

**清单 8-5.** `Models` 文件夹中 `Product.cs` 文件的内容

## 创建仓库

我需要某种从数据库获取 `Product` 对象的方法。正如我在第 3 章中解释的，模型包含从持久化数据存储中存储和检索数据的逻辑。我现在不担心如何实现数据持久化，但我会开始为其定义接口。我在 `Models` 文件夹中添加了一个新的 C# 接口文件 `IProductRepository.cs`，并用它来定义清单 8-6 中所示的接口。

```csharp
using System.Collections.Generic;
namespace SportsStore.Models {
    public interface IProductRepository {
        IEnumerable<Product> Products { get; }
    }
}
```

**清单 8-6.** `Models` 文件夹中 `IProductRepository.cs` 文件的内容

此接口使用 `IEnumerable<T>` 允许调用者获取 `Product` 对象的序列，而不说明数据如何或在哪里存储或检索。依赖于 `IProductRepository` 接口的类可以获取 `Product` 对象，而无需知道它们来自何处或实现类将如何交付它们。我将在整个开发过程中重新审视 `IProductRepository` 接口以添加功能。

## 创建假仓库

既然我已经定义了一个接口，我可以实现持久化机制并将其连接到数据库，但我想先添加应用程序的其他部分。为此，我将创建一个 `IProductRepository` 接口的假实现，它将暂时替代，直到我回到数据存储的主题。为了创建假仓库，我在 `Models` 文件夹中添加了一个名为 `FakeProductRepository.cs` 的类文件，并用它来定义清单 8-7 中所示的类。

```csharp
using System.Collections.Generic;
namespace SportsStore.Models {
    public class FakeProductRepository : IProductRepository {
        public IEnumerable<Product> Products => new List<Product> {
            new Product { Name = "Football", Price = 25 },
            new Product { Name = "Surf board", Price = 179 },
            new Product { Name = "Running shoes", Price = 95 }
        };
    }
}
```

**清单 8-7.** `Models` 文件夹中 `FakeProductRepository.cs` 文件的内容

`FakeProductRepository` 类通过返回一个固定的 `Product` 对象集合作为 `Products` 属性的值来实现 `IProductRepository` 接口。

# 注册仓库服务

MVC 强调使用松散耦合的组件，这意味着你可以在不修改其他部分的情况下更改应用程序的某一部分。这种方法将应用程序的各个部分归类为服务，这些服务提供应用程序其他部分使用的功能。提供服务的类可以被修改或替换，而无需修改使用它的类。我将在第 18 章深入解释这一点，但对于 SportsStore 应用程序，我想创建一个仓库服务，它允许控制器获取实现 `IProductRepository` 接口的对象，而无需知道具体使用的是哪个类。这将使我能够使用上一节中创建的简单 `FakeProductRepository` 类开始开发应用程序，并在之后将其替换为真实的仓库，而无需修改所有需要访问仓库的类。服务在 `Startup` 类的 `ConfigureServices` 方法中注册，在清单 8-8 中，我为仓库定义了一个新服务。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using SportsStore.Models;

namespace SportsStore {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddTransient<IProductRepository, FakeProductRepository>();
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app,
            IHostingEnvironment env, ILoggerFactory loggerFactory) {
            app.UseDeveloperExceptionPage();
            app.UseStatusCodePages();
            app.UseStaticFiles();
            app.UseMvcWithDefaultRoute();
        }
    }
}
```

清单 8-8. 在 `Startup.cs` 文件中创建仓库服务

我添加到 `ConfigureServices` 方法中的语句告诉 ASP.NET，当一个组件（例如控制器）需要 `IProductRepository` 接口的实现时，它应该接收一个 `FakeProductRepository` 类的实例。`AddTransient` 方法指定，每次需要 `IProductRepository` 接口时，都应该创建一个新的 `FakeProductRepository` 对象。如果现在不理解这一点，请不要担心；你很快就会看到它如何融入应用程序，我将在第 18 章详细解释其原理。

### 显示产品列表

我本可以花掉本章剩余的时间来构建领域模型和仓库，而完全不碰应用程序的其他部分。不过，我认为你会觉得那样很无聊，所以我将转换思路，开始认真使用 MVC，并在需要时再回来添加模型和仓库功能。

在本节中，我将创建一个控制器和一个操作方法，用于显示仓库中产品的详细信息。目前，这仅针对虚假仓库中的数据，但我稍后会解决这个问题。我还将设置一个初始路由配置，以便 MVC 知道如何将对应用程序的请求映射到我创建的控制器。

### 使用 Visual Studio MVC 脚手架

在本书中，我通过右键单击解决方案资源管理器中的文件夹，从弹出菜单中选择“添加”>“新建项”，然后从“添加新项”窗口中选择一个项模板来创建 MVC 控制器和视图。还有一种替代方法，称为“脚手架”，Visual Studio 在“添加”菜单中提供了专门用于创建控制器和视图的项。当你选择这些菜单项时，系统会提示你为要创建的组件选择一个场景，例如具有读/写操作的控制器或包含用于创建特定模型对象的表单的视图。

我在本书中不使用脚手架。脚手架生成的代码和标记过于通用，几乎毫无用处，同时支持的场景集也很狭窄，无法解决常见的开发问题。我写这本书的目标不仅是确保你知道如何创建 MVC 应用程序，还要解释一切是如何在幕后工作的，而当创建组件的责任交给脚手架时，这一点就更难做到了。

话虽如此，这是另一种情况，你的开发风格可能与我不同，你可能会发现自己更喜欢使用脚手架。如果是这样，你可以通过对 `project.json` 文件进行一些添加来启用它。首先，`dependencies` 部分需要两个新的包，如下所示：

```json
...
"dependencies": {
    "Microsoft.NETCore.App": {
        "version": "1.0.0",
        "type": "platform"
    },
    "Microsoft.AspNetCore.Diagnostics": "1.0.0",
    "Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
    "Microsoft.AspNetCore.Server.Kestrel": "1.0.0",
    "Microsoft.Extensions.Logging.Console": "1.0.0",
    "Microsoft.AspNetCore.Razor.Tools": {
        "version": "1.0.0-preview2-final",
        "type": "build"
    },
    "Microsoft.AspNetCore.StaticFiles": "1.0.0",
    "Microsoft.AspNetCore.Mvc": "1.0.0",
    "Microsoft.VisualStudio.Web.CodeGeneration.Tools": {
        "version": "1.0.0-preview2-final",
        "type": "build"
    },
    "Microsoft.VisualStudio.Web.CodeGenerators.Mvc": {
        "version": "1.0.0-preview2-final",
        "type": "build"
    }
},
...
```

其次，这些包必须在 `tools` 部分注册，如下所示：

```json
...
"tools": {
    "Microsoft.AspNetCore.Razor.Tools": "1.0.0-preview2-final",
    "Microsoft.AspNetCore.Server.IISIntegration.Tools": "1.0.0-preview2-final",
    "Microsoft.VisualStudio.Web.CodeGeneration.Tools": {
        "version": "1.0.0-preview2-final",
        "imports": [
            "portable-net45+win8+dnxcore50",
            "portable-net45+win8"
        ]
    }
},
...
```

保存更改并且 Visual Studio 安装完这些包后，当你右键单击解决方案资源管理器中的文件夹时，你将看到新的菜单项。选择这些菜单项将显示对话框，让你选择用于创建控制器或视图的场景。

### 添加控制器

为了创建应用程序中的第一个控制器，我向 `Controllers` 文件夹添加了一个名为 `ProductController.cs` 的类文件，并定义了清单 8-9 中所示的类。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;

namespace SportsStore.Controllers {
    public class ProductController : Controller {
        private IProductRepository repository;

        public ProductController(IProductRepository repo) {
            repository = repo;
        }
    }
}
```

清单 8-9. `ProductController.cs` 文件的内容

# 依赖注入与视图配置

当 MVC 需要创建`ProductController`类的新实例来处理 HTTP 请求时，它将检查构造函数，并发现它需要一个实现`IProductRepository`接口的对象。为了确定应该使用哪个实现类，MVC 会查阅`Startup`类中的配置，该配置告诉它应该使用`FakeRepository`，并且每次都应创建一个新实例。MVC 创建一个新的`FakeRepository`对象，并使用它来调用`ProductController`构造函数，以创建将处理 HTTP 请求的控制器对象。

这被称为依赖注入，其方法允许`ProductController`通过`IProductRepository`接口访问应用程序的仓库，而无需知道已配置了哪个实现类。稍后，我将用真实的仓库替换虚假仓库，依赖注入意味着控制器将继续工作而无需更改。

注意：有些开发者不喜欢依赖注入，认为它会让应用程序变得更复杂。这不是我的观点，但如果你是依赖注入的新手，我建议你等到读完第 18 章后再做决定。

接下来，我添加了一个名为`List`的操作方法，它将渲染一个视图，显示仓库中产品的完整列表，如代码清单 8-10 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;

namespace SportsStore.Controllers {
    public class ProductController : Controller {
        private IProductRepository repository;

        public ProductController(IProductRepository repo) {
            repository = repo;
        }

        public ViewResult List() => View(repository.Products);
    }
}
```

代码清单 8-10. 在`ProductController.cs`文件中添加操作方法

像这样调用`View`方法（不指定视图名称）会告诉 MVC 渲染该操作方法的默认视图。将`List<Product>`（一个`Product`对象的列表）传递给`View`方法，可以为框架提供数据，以便在强类型视图中填充`Model`对象。

## 添加和配置视图

我需要创建一个视图来向用户呈现内容，但在此之前需要做一些准备工作，以便让编写视图变得更简单。首先是创建一个共享布局，该布局将定义包含在所有发送给客户端的 HTML 响应中的公共内容。共享布局是确保视图一致并包含重要的 JavaScript 文件和 CSS 样式表的有用方式，我在第 5 章中解释了它们的工作原理。

我创建了`Views/Shared`文件夹，并向其中添加了一个名为`_Layout.cshtml`的新 MVC 视图布局页面，这是 Visual Studio 分配给此项目类型的默认名称。代码清单 8-11 显示了`_Layout.cshtml`文件。我对默认内容做了一处修改，即将`title`元素的内容设置为`SportsStore`。

```html
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>SportsStore</title>
</head>
<body>
    @RenderBody()
</body>
</html>
```

代码清单 8-11. `Views/Shared`文件夹中`_Layout.cshtml`文件的内容

接下来，我需要配置应用程序，以便默认应用`_Layout.cshtml`文件。这是通过向`Views`文件夹添加一个名为`_ViewStart.cshtml`的 MVC 视图起始页文件来完成的。Visual Studio 添加的默认内容（如代码清单 8-12 所示）选择了一个名为`_Layout.cshtml`的布局，该布局对应于代码清单 8-11 中显示的文件。

```csharp
@{
    Layout = "_Layout";
}
```

代码清单 8-12. `Views`文件夹中`_ViewStart.cshtml`文件的内容

现在我需要添加当使用`List`操作方法处理请求时将显示的视图。我创建了`Views/Product`文件夹，并向其中添加了一个名为`List.cshtml`的 Razor 视图文件。然后我添加了代码清单 8-13 中所示的标记。

```html
@model IEnumerable<Product>

@foreach (var p in Model) {
    <div>
        <h3>@p.Name</h3>
        @p.Description
        <h4>@p.Price.ToString("c")</h4>
    </div>
}
```

代码清单 8-13. `Views/Product`文件夹中`List.cshtml`文件的内容

文件顶部的`@model`表达式指定该视图将从操作方法接收一个`Product`对象序列作为其模型数据。我使用`@foreach`表达式遍历该序列，并为接收到的每个`Product`对象生成一组简单的 HTML 元素。

该视图不知道`Product`对象来自何处、如何获取，也不知道它们是否代表了应用程序已知的所有产品。相反，视图只处理如何使用 HTML 元素显示每个`Product`的详细信息，这与我在第 3 章中描述的关注点分离原则是一致的。

> **提示**
> 我使用`ToString("c")`方法将`Price`属性转换为字符串，该方法会根据服务器上生效的区域设置将数值渲染为货币格式。例如，如果服务器设置为`en-US`，那么`(1002.3).ToString("c")`将返回`$1,002.30`；但如果服务器设置为`en-GB`，则相同的方法将返回`£1,002.30`。

## 设置默认路由

我需要告诉 MVC，它应该将发往应用程序根 URL（`http://mysite/`）的请求发送到`ProductController`类中的`List`操作方法。我通过编辑`Startup`类中设置处理 HTTP 请求的 MVC 类的语句来实现这一点，如代码清单 8-14 所示。

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using SportsStore.Models;

namespace SportsStore {
    public class Startup {
        public void ConfigureServices(IServiceCollection services) {
            services.AddTransient<IProductRepository, FakeRepository>();
            services.AddMvc();
        }

        public void Configure(IApplicationBuilder app,
            IHostingEnvironment env, ILoggerFactory loggerFactory) {
            app.UseDeveloperExceptionPage();
            app.UseStatusCodePages();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Product}/{action=List}/{id?}");
            });
        }
    }
}
```

代码清单 8-14. 在`Startup.cs`文件中更改默认路由

`Startup` 类的 `Configure` 方法用于设置请求管道，该管道由检查 HTTP 请求并生成响应的类（称为中间件）组成。`UseMvc` 方法设置 MVC 中间件，其中一个配置选项是用于将 URL 映射到控制器和操作方法的方案。我将在第 15 章和第 16 章中详细描述路由系统，但代码清单 8-14 中的更改告诉 MVC，除非请求 URL 另有指定，否则将请求发送到 `Product` 控制器的 `List` 操作方法。

> **提示**
> 请注意，我在代码清单 8-14 中将控制器名称设置为 `Product`，而不是类名 `ProductController`。这是 MVC 命名约定的一部分，其中控制器类名通常以 `Controller` 结尾，但在引用该类时省略名称的这一部分。我将在第 31 章中解释命名约定及其影响。

## 运行应用程序

所有基础工作都已就绪。我有一个控制器，其中包含一个操作方法，当请求应用程序的默认 URL 时，MVC 将使用该方法。MVC 将创建一个 `FakeRepository` 类的实例，并使用它来创建一个新的控制器对象来处理请求。这个伪造的仓库将为控制器提供一些简单的测试数据，控制器的操作方法将这些数据传递给 Razor 视图，以便发送给浏览器的 HTML 响应中包含每个产品的详细信息。在生成 HTML 响应时，MVC 会将操作方法选择的视图中的数据与共享布局中的内容结合起来，生成一个完整的 HTML 文档，浏览器可以解析并显示该文档。您可以通过启动应用程序来查看结果，如图 8-7 所示。

![A338050_6_En_8_Fig7_HTML.jpg](img/A338050_6_En_8_Fig7_HTML.jpg)

**图 8-7.** 查看基本应用程序功能

这是 ASP.NET Core MVC 的典型开发模式。最初需要投入时间进行所有设置，然后应用程序的基本功能就会快速组合在一起。

## 准备数据库

### 数据库设置与实体框架核心集成

我可以显示一个包含产品详细信息的简单视图，但它使用的是虚假仓库中包含的测试数据。在我能够使用真实数据实现真实仓库之前，我需要设置一个数据库并用一些数据填充它。

我将使用 `SQL Server` 作为数据库，并通过 `Entity Framework Core`（`EF Core`）访问数据库，这是 `Microsoft .NET` 对象关系映射（`ORM`）框架。`ORM` 框架通过常规的 `C#` 对象呈现关系数据库的表、列和行。

> **注意**
> 这是一个你可以从广泛工具和技术中进行选择的领域。不仅有可用的不同关系数据库，你还可以使用对象仓库、文档存储和一些深奥的替代方案。还有其他 `.NET ORM` 框架，每个框架采用略有不同的方法；这些变体可能更适合你的项目。

我使用 `Entity Framework Core` 有几个原因：它易于启动和运行，与 `LINQ` 的集成是一流的（我喜欢使用 `LINQ`），并且它与 `ASP.NET Core MVC` 配合得很好。早期版本有些问题，但当前版本优雅且功能丰富。

`Visual Studio` 和 `SQL Server` 的一个不错的功能是 `LocalDB`，这是一个专为开发人员设计的、无需管理的基本 `SQL Server` 功能实现。使用此功能，我可以在构建项目时跳过设置数据库的过程，稍后再部署到完整的 `SQL Server` 实例。大多数 `MVC` 应用程序部署到由专业管理员管理的托管环境中，因此 `LocalDB` 功能意味着数据库配置可以留给数据库管理员处理，开发人员可以继续编码。

> **提示**
> 如果你在安装 `Visual Studio` 时没有选择 `LocalDB`，那么你现在需要这样做。它是数据工具选项的一部分，或者可以作为 `SQL Server` 的一部分安装。

### 安装 Entity Framework Core

`Entity Framework Core` 使用 `NuGet` 安装，清单[8-15]显示了 `SportsStore` 应用程序项目的 `project.json` 文件的 `dependencies` 部分所需的添加内容。

```json
...

"dependencies": {

"Microsoft.NETCore.App": {

"version": "1.0.0",

"type": "platform"

},

"Microsoft.AspNetCore.Diagnostics": "1.0.0",

"Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",

"Microsoft.AspNetCore.Server.Kestrel": "1.0.0",

"Microsoft.Extensions.Logging.Console": "1.0.0",

"Microsoft.AspNetCore.Razor.Tools": {

"version": "1.0.0-preview2-final",

"type": "build"

},

"Microsoft.AspNetCore.StaticFiles": "1.0.0",

"Microsoft.AspNetCore.Mvc": "1.0.0",

"Microsoft.EntityFrameworkCore.SqlServer": "1.0.0",

"Microsoft.EntityFrameworkCore.Tools": "1.0.0-preview2-final"

},

...

```

*清单 8-15. 在 SportsStore 项目的 project.json 文件中添加 Entity Framework*

数据库使用命令行工具进行管理，这些工具设置在 `project.json` 文件的 `tools` 部分，如清单[8-16]所示。

```json
...

"tools": {

"Microsoft.AspNetCore.Razor.Tools": "1.0.0-preview2-final",

"Microsoft.AspNetCore.Server.IISIntegration.Tools": "1.0.0-preview2-final",

"Microsoft.EntityFrameworkCore.Tools": {

"version": "1.0.0-preview2-final",

"imports": [ "portable-net45+win8+dnxcore50", "portable-net45+win8" ]

}

},

...

```

*清单 8-16. 在 SportsStore 项目的 project.json 文件中注册 EF Core 工具*

当你保存 `project.json` 文件时，`Visual Studio` 将下载并安装 `EF Core` 并将其添加到项目中。

### 创建数据库类

数据库上下文类是应用程序与 `EF Core` 之间的桥梁，并使用模型对象提供对应用程序数据的访问。为了创建 `SportsStore` 应用程序的数据库上下文类，我添加了一个名为 `ApplicationDbContext.cs` 的类文件到 `Models` 文件夹，并定义了清单[8-17]中所示的类。

```csharp
using Microsoft.EntityFrameworkCore;

namespace SportsStore.Models {

public class ApplicationDbContext : DbContext {

public ApplicationDbContext(DbContextOptions options)

: base(options) {}

public DbSet Products { get; set; }

}

}

```

*清单 8-17. Models 文件夹中 ApplicationDbContext.cs 文件的内容*

`DbContext` 基类提供对 `Entity Framework Core` 底层功能的访问，`Products` 属性将提供对数据库中 `Product` 对象的访问。为了填充数据库并提供一些示例数据，我添加了一个名为 `SeedData.cs` 的类文件到 `Models` 文件夹，并定义了清单[8-18]中所示的类。

```csharp
using System.Linq;

using Microsoft.AspNetCore.Builder;

using Microsoft.Extensions.DependencyInjection;

namespace SportsStore.Models {

public static class SeedData {

public static void EnsurePopulated(IApplicationBuilder app) {

ApplicationDbContext context = app.ApplicationServices

.GetRequiredService();

if (!context.Products.Any()) {

context.Products.AddRange(
```

new Product {
    Name = "Kayak", Description = "A boat for one person",
    Category = "Watersports", Price = 275
},
new Product {
    Name = "Lifejacket",
    Description = "Protective and fashionable",
    Category = "Watersports", Price = 48.95m
},
new Product {
    Name = "Soccer Ball",
    Description = "FIFA-approved size and weight",
    Category = "Soccer", Price = 19.50m
},
new Product {
    Name = "Corner Flags",
    Description = "Give your playing field a professional touch",
    Category = "Soccer", Price = 34.95m
},
new Product {
    Name = "Stadium",
    Description = "Flat-packed 35,000-seat stadium",
    Category = "Soccer", Price = 79500
},
new Product {
    Name = "Thinking Cap",
    Description = "Improve brain efficiency by 75%",
    Category = "Chess", Price = 16
},
new Product {
    Name = "Unsteady Chair",
    Description = "Secretly give your opponent a disadvantage",
    Category = "Chess", Price = 29.95m
},
new Product {
    Name = "Human Chess Board",
    Description = "A fun game for the family",
    Category = "Chess", Price = 75
},
new Product {
    Name = "Bling-Bling King",
    Description = "Gold-plated, diamond-studded King",
    Category = "Chess", Price = 1200
}
);

context.SaveChanges();
}
}
}
}
```

*清单 8-18. Models 文件夹中 SeedData.cs 文件的内容*

静态方法`EnsurePopulated`接收一个`IApplicationBuilder`参数，该类用于`Startup`类的`Configure`方法中注册处理`HTTP`请求的中间件类，我将在此处确保数据库有内容。

`EnsurePopulated`方法通过`IApplicationBuilder`接口获取一个`ApplicationDbContext`对象，并使用它来检查数据库中是否有任何`Product`对象。如果没有对象，则使用`AddRange`方法通过`Product`对象集合填充数据库，然后使用`SaveChanges`方法写入数据库。

## 创建仓库类

目前可能看起来不明显，但设置数据库所需的大部分工作已经完成。下一步是创建一个实现`IProductRepository`接口并使用`Entity Framework Core`获取数据的类。我添加了一个名为`EFProductRepository.cs`的类文件到`Models`文件夹，并用它来定义清单[8-19]中所示的仓库类。

```csharp
using System.Collections.Generic;

namespace SportsStore.Models {
    public class EFProductRepository : IProductRepository {
        private ApplicationDbContext context;

        public EFProductRepository(ApplicationDbContext ctx) {
            context = ctx;
        }

        public IEnumerable Products => context.Products;
    }
}
```

**代码清单 8-19.** `Models` 文件夹中 `EFProductRepository.cs` 文件的内容

随着我为应用程序添加功能，我会逐步增加更多功能，但目前，该仓库实现仅将 `IProductRepository` 接口定义的 `Products` 属性映射到 `ApplicationDbContext` 类定义的 `Products` 属性。

### 定义连接字符串

连接字符串指定了数据库的位置和名称，并提供了应用程序应如何连接到数据库服务器的配置设置。连接字符串存储在一个名为 `appsettings.json` 的 JSON 文件中，该文件是我在 `SportsStore` 项目中，通过“添加新项”窗口的 ASP.NET 部分中的“ASP.NET 配置文件”项模板创建的。

Visual Studio 在创建 `appsettings.json` 文件时会添加一个占位符连接字符串，我在代码清单 8-20 中对其进行了编辑。

```json
{
    "Data": {
        "SportStoreProducts": {
            "ConnectionString": "Server=(localdb)\\MSSQLLocalDB;Database=SportsStore;Trusted_Connection=True;MultipleActiveResultSets=true"
        }
    }
}
```

**代码清单 8-20.** 编辑 `appsettings.json` 文件中的连接字符串

在配置文件的 `Data` 部分中，我将连接字符串的名称设置为 `SportsStoreProducts`。`ConnectionString` 项的值指定应使用 LocalDB 功能来连接名为 `SportsStore` 的数据库。

> **提示**
> 连接字符串必须表示为连续的一行，这在 Visual Studio 编辑器中没问题，但无法在打印页面上完整显示，这也解释了代码清单 8-20 中格式别扭的原因。在你自己的项目中定义连接字符串时，请确保 `ConnectionString` 项的值位于一行内。

## 配置应用程序

接下来的步骤是读取连接字符串，并配置应用程序以使用它连接到数据库。需要另一个 NuGet 包来从 `appsettings.json` 文件中读取连接字符串。代码清单 8-21 显示了对 `project.json` 文件中 `dependencies` 部分的更改。

```json
...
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
        "Microsoft.AspNetCore.Razor.Tools": {
            "version": "1.0.0-preview2-final",
            "type": "build"
        },
        "Microsoft.AspNetCore.StaticFiles": "1.0.0",
        "Microsoft.AspNetCore.Mvc": "1.0.0",
        "Microsoft.EntityFrameworkCore.SqlServer": "1.0.0",
        "Microsoft.EntityFrameworkCore.Tools": "1.0.0-preview2-final",
        "Microsoft.Extensions.Configuration.Json": "1.0.0"
    },
...
```

**代码清单 8-21.** 在 `SportsStore` 项目的 `project.json` 文件中添加包

该包允许从 JSON 文件（例如 `appsettings.json`）读取配置数据。需要在 `Startup` 类中进行相应的更改，以使用新包提供的功能从配置文件中读取连接字符串并设置 EF Core，如代码清单 8-22 所示。

```csharp
using Microsoft.AspNetCore.Builder;
```

# 在 Startup.cs 文件中配置应用程序

添加到 `Startup` 类的构造函数会加载 `appsettings.json` 文件中的配置设置，并通过名为 `Configuration` 的属性使其可用。我将在第 14 章中解释如何读取和访问配置数据。

在 `ConfigureServices` 方法中，我添加了一系列方法调用来设置 Entity Framework Core。

```csharp
services.AddDbContext(options =>
    options.UseSqlServer(Configuration["Data:SportStoreProducts:ConnectionString"]));
```

`AddDbContext` 扩展方法为我在代码清单 8-17 中创建的数据库上下文类设置 Entity Framework Core 提供的服务。正如我在第 14 章中解释的，`Startup` 类中使用的许多方法都允许通过选项参数来配置服务和中间件功能。`AddDbContext` 方法的参数是一个 lambda 表达式，它接收一个选项对象，该对象为上下文类配置数据库。在本例中，我使用 `UseSqlServer` 方法配置了数据库，并指定了从 `Configuration` 属性获取的连接字符串。

我在 `Startup` 类中做的下一个更改是用真实的仓库替换了模拟仓库，如下所示：

```csharp
services.AddTransient<IProductRepository, EFProductRepository>();
```

应用程序中使用 `IProductRepository` 接口的组件（目前只有 `Product` 控制器）在创建时将收到一个 `EFProductRepository` 对象，该对象将提供对数据库中数据的访问。我将在第 18 章中详细解释其工作原理，但效果是，无需更改 `ProductController` 类，模拟数据将被无缝替换为数据库中的真实数据。

`Startup` 类中的最后一个更改是调用 `SeedData.EnsurePopulated` 方法，该方法确保数据库中有一些示例数据，我从 `Startup` 类的 `Configure` 方法中调用它。当应用程序启动时，`Startup.ConfigureServices` 方法会在 `Startup.Configure` 方法之前被调用，这意味着在调用 `SeedData.EnsurePopulated` 方法时，我可以确保 Entity Framework Core 服务已经设置并配置完成。

```csharp
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using SportsStore.Models;
using Microsoft.Extensions.Configuration;
using Microsoft.EntityFrameworkCore;

namespace SportsStore {
    public class Startup {
        IConfigurationRoot Configuration;
        public Startup(IHostingEnvironment env) {
            Configuration = new ConfigurationBuilder()
                .SetBasePath(env.ContentRootPath)
                .AddJsonFile("appsettings.json").Build();
        }
        public void ConfigureServices(IServiceCollection services) {
            services.AddDbContext<AppDbContext>(options =>
                options.UseSqlServer(
                    Configuration["Data:SportStoreProducts:ConnectionString"]));
            services.AddTransient<IProductRepository, EFProductRepository>();
            services.AddMvc();
        }
        public void Configure(IApplicationBuilder app,
            IHostingEnvironment env, ILoggerFactory loggerFactory) {
            app.UseDeveloperExceptionPage();
            app.UseStatusCodePages();
            app.UseStaticFiles();
            app.UseMvc(routes => {
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Product}/{action=List}/{id?}");
            });
            SeedData.EnsurePopulated(app);
        }
    }
}
```

**代码清单 8-22.** 在 `Startup.cs` 文件中配置应用程序

## 创建并应用数据库迁移

Entity Framework Core 能够通过名为迁移的功能，利用模型类生成数据库架构。当你准备迁移时，EF Core 会创建一个 C# 类，其中包含准备数据库所需的 SQL 命令。如果你需要修改模型类，则可以创建一个新的迁移，其中包含反映这些更改所需的 SQL 命令。这样，你无需手动编写和测试 SQL 命令，只需专注于应用程序中的 C# 模型类即可。

EF Core 命令通过包管理器控制台执行，你可以通过 Visual Studio 的“工具” ➤ “NuGet 包管理器”菜单打开它。

在包管理器控制台中运行以下命令，创建将为数据库首次使用做好准备的迁移类：

```
Add-Migration Initial
```

此命令完成后，你将在 Visual Studio 的解决方案资源管理器窗口中看到一个 `Migrations` 文件夹。这是 Entity Framework Core 存储其迁移类的地方。其中一个文件名将是一个长数字后跟 `_Initial.cs`，这个类将用于创建数据库的初始架构。如果你检查此文件的内容，可以看到 `Product` 模型类是如何用于创建架构的。

运行以下命令来创建数据库并执行迁移命令：

```
Update-Database
```

创建数据库可能需要一些时间，但命令完成后，你可以通过启动应用程序来查看创建和使用数据库的效果。当浏览器请求应用程序的默认 URL 时，应用程序配置会告知 MVC 需要创建一个 `Product` 控制器来处理该请求。创建新的 `Product` 控制器意味着调用 `ProductController` 构造函数，该构造函数需要一个实现 `IProductRepository` 接口的对象，而新的配置会告知 MVC 应创建并使用一个 `EFProductRepository` 对象。`EFProductRepository` 利用了 EF Core 的功能，该功能从 SQL Server 加载关系数据并将其转换为 `Product` 对象。所有这些对 `ProductController` 类都是隐藏的，它只接收一个实现 `IProductRepository` 接口的对象，并处理该对象提供的数据。结果是浏览器窗口显示数据库中的示例数据，如图 8-8 所示。

![A338050_6_En_8_Fig8_HTML.jpg](img/A338050_6_En_8_Fig8_HTML.jpg)

图 8-8. 使用数据库存储库

这种让 Entity Framework Core 将 SQL Server 数据库呈现为一系列模型对象的方法简单易用，并且让我能够专注于 ASP.NET Core MVC。我跳过了 EF Core 如何运作以及大量可用配置选项的许多细节。我非常喜欢 Entity Framework Core，并建议你花些时间详细了解它。一个很好的起点是 Entity Framework Core 的 Microsoft 网站：`http:// ef.readthedocs.io`。

## 添加分页

从图 8-8 中可以看到，`List.cshtml` 视图在一个页面上显示了数据库中的所有产品。在本节中，我将添加对分页的支持，以便视图在每页上显示较少的产品，并且用户可以在页面之间移动以查看整个目录。为此，我将在 `Product` 控制器的 `List` 方法中添加一个参数，如清单 8-23 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
using System.Linq;

namespace SportsStore.Controllers {
    public class ProductController : Controller {
        private IProductRepository repository;
        public int PageSize = 4;
```

## 在 ProductController.cs 文件中向 List 操作方法添加分页支持

```csharp
public ProductController(IProductRepository repo) {

repository = repo;

}

public ViewResult List(int page = 1)

=> View(repository.Products

.OrderBy(p => p.ProductID)

.Skip((page - 1) * PageSize)

.Take(PageSize));

}

}
```

`PageSize` 字段指定我希望每页显示四个产品。稍后我将用更好的机制替换它。我向 `List` 方法添加了一个可选参数。这意味着如果我调用该方法时不带参数（`List()`），则我的调用被视为已提供了参数定义中指定的值（`List(1)`）。其效果是，当 MVC 不带参数调用该操作方法时，它会显示第一页的产品。在操作方法的主体中，我获取 `Product` 对象，按主键排序，跳过当前页开始之前的产品，并获取由 `PageSize` 字段指定数量的产品。

## 单元测试：分页

我可以通过创建一个模拟存储库，将其注入到 `ProductController` 类的构造函数中，然后调用 `List` 方法请求特定页面来对分页功能进行单元测试。然后，我可以将获得的 `Product` 对象与模拟实现中的测试数据所期望的结果进行比较。有关如何设置单元测试的详细信息，请参阅第 7 章。以下是我为此目的创建的单元测试，位于我添加到 `SportsStore.Tests` 项目中的名为 `ProductControllerTests.cs` 的类文件中：

```csharp
using System.Collections.Generic;

using System.Linq;

using Moq;

using SportsStore.Controllers;

using SportsStore.Models;

using Xunit;

namespace SportsStore.Tests {

public class ProductControllerTests {

[Fact]

public void Can_Paginate() {

// 准备

Mock mock = new Mock();

mock.Setup(m => m.Products).Returns(new Product[] {

new Product {ProductID = 1, Name = "P1"},

new Product {ProductID = 2, Name = "P2"},

new Product {ProductID = 3, Name = "P3"},

new Product {ProductID = 4, Name = "P4"},

new Product {ProductID = 5, Name = "P5"}

});

ProductController controller = new ProductController(mock.Object);

controller.PageSize = 3;

// 执行

IEnumerable result =

controller.List(2).ViewData.Model as IEnumerable;

// 断言

Product[] prodArray = result.ToArray();

Assert.True(prodArray.Length == 2);

Assert.Equal("P4", prodArray[0].Name);

Assert.Equal("P5", prodArray[1].Name);

}

}

}
```

从操作方法获取返回的数据有点麻烦。结果是一个 `ViewResult` 对象，我必须将其 `ViewData.Model` 属性的值转换为预期的数据类型。我将在第 17 章中解释操作方法可以返回的不同结果类型以及如何处理它们。

## 显示页面链接

如果你运行应用程序，你会看到页面上现在显示了四个项目。如果你想查看另一页，可以在 URL 末尾附加查询字符串参数，如下所示：

`http://localhost:60000/?page=2`

你需要更改 URL 的端口部分，以匹配分配给项目的端口。使用这些查询字符串，你可以浏览产品目录。

客户无法知道这些查询字符串参数的存在，即使知道，他们也不会想以这种方式导航。相反，我需要在每个产品列表的底部渲染一些页面链接，以便客户可以在页面之间导航。为此，我将实现一个标签助手，它生成我所需链接的 HTML 标记。

## 添加视图模型

为了支持标签助手，我将向视图传递关于可用页数、当前页以及仓库中产品总数的信息。最简单的方法是创建一个视图模型类，专门用于在控制器和视图之间传递数据。我在 `SportsStore` 项目中创建了一个 `Models/ViewModels` 文件夹，并在其中添加了一个名为 `PagingInfo.cs` 的类文件，如清单 8-24 所示。

```csharp
using System;

namespace SportsStore.Models.ViewModels {

public class PagingInfo {

public int TotalItems { get; set; }

public int ItemsPerPage { get; set; }

public int CurrentPage { get; set; }

public int TotalPages =>

(int)Math.Ceiling((decimal)TotalItems / ItemsPerPage);

}

}
```

*清单 8-24. `Models/ViewModels` 文件夹中 `PagingInfo.cs` 文件的内容*

## 添加标签助手类

现在有了视图模型，我可以创建一个标签助手类。我在 `SportsStore` 项目中创建了 `Infrastructure` 文件夹，并在其中添加了一个名为 `PageLinkTagHelper.cs` 的类文件，用于定义清单 8-25 中所示的类。标签助手是 ASP.NET Core MVC 的重要组成部分，我将在第 23 章至第 25 章中解释它们的工作原理及创建方法。

> **提示**
> `Infrastructure` 文件夹用于存放为应用程序提供基础支持但与应用程序领域无关的类。

```csharp
using Microsoft.AspNetCore.Mvc;

using Microsoft.AspNetCore.Mvc.Rendering;

using Microsoft.AspNetCore.Mvc.Routing;

using Microsoft.AspNetCore.Mvc.ViewFeatures;

using Microsoft.AspNetCore.Razor.TagHelpers;

using SportsStore.Models.ViewModels;

namespace SportsStore.Infrastructure {

[HtmlTargetElement("div", Attributes = "page-model")]

public class PageLinkTagHelper : TagHelper {

private IUrlHelperFactory urlHelperFactory;

public PageLinkTagHelper(IUrlHelperFactory helperFactory) {

urlHelperFactory = helperFactory;

}

[ViewContext]

[HtmlAttributeNotBound]

public ViewContext ViewContext { get; set; }

public PagingInfo PageModel { get; set; }

public string PageAction { get; set; }

public override void Process(TagHelperContext context,

TagHelperOutput output) {

IUrlHelper urlHelper = urlHelperFactory.GetUrlHelper(ViewContext);

TagBuilder result = new TagBuilder("div");

for (int i = 1; i <= PageModel.TotalPages; i++) {

TagBuilder tag = new TagBuilder("a");

tag.Attributes["href"] = urlHelper.Action(PageAction,

new { page = i });

tag.InnerHtml.Append(i.ToString());

result.InnerHtml.AppendHtml(tag);

}

output.Content.AppendHtml(result.InnerHtml);

}

}

}
```

}

`output.Content.AppendHtml(result.InnerHtml);`

}

}

}

```
*清单 8-25. `Infrastructure`文件夹中`PageLinkTagHelper.cs`文件的内容*

这个标签助手用与产品页面对应的`a`元素填充一个`div`元素。我现在不打算详细讨论标签助手；只需知道它们是将 C#逻辑引入视图的最有用方法之一即可。标签助手的代码可能看起来有些复杂，因为 C#和 HTML 不容易混合。但使用标签助手比在视图中包含 C#代码块更可取，因为标签助手可以轻松地进行单元测试。

大多数 MVC 组件（如控制器和视图）都是自动发现的，但标签助手需要注册。在清单 8-26 中，我在`Views`文件夹的`_ViewImports.cshtml`文件中添加了一条语句，告诉 MVC 在`SportsStore.Infrastructure`命名空间中查找标签助手类。我还添加了一个`@using`表达式，以便在视图中引用视图模型类时无需使用命名空间限定其名称。

```csharp
@using SportsStore.Models
@using SportsStore.Models.ViewModels
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
@addTagHelper SportsStore.Infrastructure.*, SportsStore
```
*清单 8-26. 在`_ViewImports.cshtml`文件中注册标签助手*

## 单元测试：创建页面链接

为了测试`PageLinkTagHelper`标签助手类，我使用测试数据调用`Process`方法，并提供一个`TagHelperOutput`对象来检查生成的 HTML，如下所示。我在`SportsStore.Tests`项目中的一个新`PageLinkTagHelperTests.cs`文件中定义了此测试：

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Routing;
using Microsoft.AspNetCore.Razor.TagHelpers;
using Moq;
using SportsStore.Infrastructure;
using SportsStore.Models.ViewModels;
using Xunit;

namespace SportsStore.Tests {
    public class PageLinkTagHelperTests {
        [Fact]
        public void Can_Generate_Page_Links() {
            // Arrange
            var urlHelper = new Mock<IUrlHelper>();
            urlHelper.SetupSequence(x => x.Action(It.IsAny<UrlActionContext>()))
                .Returns("Test/Page1")
                .Returns("Test/Page2")
                .Returns("Test/Page3");

            var urlHelperFactory = new Mock<IUrlHelperFactory>();
            urlHelperFactory.Setup(f =>
                f.GetUrlHelper(It.IsAny<ActionContext>()))
                .Returns(urlHelper.Object);

            PageLinkTagHelper helper =
                new PageLinkTagHelper(urlHelperFactory.Object) {
                    PageModel = new PagingInfo {
                        CurrentPage = 2,
                        TotalItems = 28,
                        ItemsPerPage = 10
                    },
                    PageAction = "Test"
                };

            TagHelperContext ctx = new TagHelperContext(
                new TagHelperAttributeList(),
                new Dictionary<object, object>(), "");

            var content = new Mock<TagHelperContent>();
            TagHelperOutput output = new TagHelperOutput("div",
                new TagHelperAttributeList(),
                (cache, encoder) => Task.FromResult(content.Object));

            // Act
            helper.Process(ctx, output);

            // Assert
            Assert.Equal(@"<a href=""Test/Page1"">1</a>"
                + @"<a href=""Test/Page2"">2</a>"
                + @"<a href=""Test/Page3"">3</a>",
                output.Content.GetContent());
        }
    }
}
```

这个测试的复杂性在于创建使用标签助手所需的对象。标签助手使用`IUrlHelperFactory`对象生成针对应用程序不同部分的 URL，我使用 Moq 创建了此接口以及相关`IUrlHelper`接口的实现，以提供测试数据。

测试的核心部分通过使用包含双引号的字符串字面量来验证标签助手的输出。C#完全能够处理此类字符串，只要字符串以`@`为前缀，并使用两组双引号（`""`）代替一组双引号。请务必记住不要将字符串字面量分成多行，除非您要比较的字符串也以相同方式分行。例如，我在测试方法中使用的字面量由于打印页面宽度较窄而换行显示。我没有添加换行符；如果添加了，测试将会失败。

## 添加视图模型数据

我还没有完全准备好使用标签助手，因为我尚未向视图提供`PagingInfo`视图模型类的实例。我可以使用视图包功能来实现，但我更愿意将所有要从控制器发送到视图的数据封装在一个视图模型类中。为此，我在`SportsStore`项目的`Models/ViewModels`文件夹中添加了一个名为`ProductsListViewModel.cs`的类文件。清单 8-27 显示了新文件的内容。

```csharp
using System.Collections.Generic;
using SportsStore.Models;

namespace SportsStore.Models.ViewModels {
    public class ProductsListViewModel {
        public IEnumerable<Product> Products { get; set; }
        public PagingInfo PagingInfo { get; set; }
    }
}
```
*清单 8-27. `Models/ViewModels`文件夹中`ProductsListViewModel.cs`文件的内容*

我可以更新`ProductController`类中的`List`操作方法，使用`ProductsListViewModel`类向视图提供要在页面上显示的产品详情以及分页详情，如清单 8-28 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
using System.Linq;
using SportsStore.Models.ViewModels;

namespace SportsStore.Controllers {
    public class ProductController : Controller {
        private IProductRepository repository;
        public int PageSize = 4;

        public ProductController(IProductRepository repo) {
            repository = repo;
        }

        public ViewResult List(int page = 1)
            => View(new ProductsListViewModel {
                Products = repository.Products
                    .OrderBy(p => p.ProductID)
                    .Skip((page - 1) * PageSize)
                    .Take(PageSize),
                PagingInfo = new PagingInfo {
                    CurrentPage = page,
                    ItemsPerPage = PageSize,
                    TotalItems = repository.Products.Count()
                }
            });
    }
}
```

# 更新控制器与视图以支持分页

**清单 8-28. 更新 `ProductController.cs` 文件中的 `List` 方法**

这些更改将一个 `ProductsListViewModel` 对象作为模型数据传递给视图。

## 单元测试：页面模型视图数据

我需要确保控制器将正确的分页数据发送到视图。以下是我在测试项目的 `ProductControllerTests` 类中添加的单元测试，以确保这一点：

```csharp
[Fact]
public void Can_Send_Pagination_View_Model() {
    // 准备
    Mock mock = new Mock();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
        new Product {ProductID = 4, Name = "P4"},
        new Product {ProductID = 5, Name = "P5"}
    });
    // 准备
    ProductController controller =
        new ProductController(mock.Object) { PageSize = 3 };
    // 执行
    ProductsListViewModel result =
        controller.List(2).ViewData.Model as ProductsListViewModel;
    // 断言
    PagingInfo pageInfo = result.PagingInfo;
    Assert.Equal(2, pageInfo.CurrentPage);
    Assert.Equal(3, pageInfo.ItemsPerPage);
    Assert.Equal(5, pageInfo.TotalItems);
    Assert.Equal(2, pageInfo.TotalPages);
}
```

我还需要修改之前包含在 `Can_Paginate` 方法中的分页单元测试。该测试依赖于 `List` 操作方法返回一个 `ViewResult`，其 `Model` 属性是 `Product` 对象的序列，但我已将该数据包装在另一个视图模型类型中。以下是修改后的测试：

```csharp
[Fact]
public void Can_Paginate() {
    // 准备
    Mock mock = new Mock();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
        new Product {ProductID = 4, Name = "P4"},
        new Product {ProductID = 5, Name = "P5"}
    });
    ProductController controller = new ProductController(mock.Object);
    controller.PageSize = 3;
    // 执行
    ProductsListViewModel result =
        controller.List(2).ViewData.Model as ProductsListViewModel;
    // 断言
    Product[] prodArray = result.Products.ToArray();
    Assert.True(prodArray.Length == 2);
    Assert.Equal("P4", prodArray[0].Name);
    Assert.Equal("P5", prodArray[1].Name);
}
```

鉴于这两个测试方法之间存在大量重复，我通常会创建一个公共的设置方法。但是，由于我是在像这样的独立边栏中提供单元测试，因此我将保持所有内容分离，以便您可以独立查看每个测试。

## 更新视图

视图当前期望接收一个 `Product` 对象序列，因此我需要更新 `List.cshtml` 文件，如清单 8-29 所示，以处理新的视图模型类型。

```html
@model ProductsListViewModel
@foreach (var p in Model.Products) {
    @p.Name
    @p.Description
    @p.Price.ToString("c")
}
```

**清单 8-29. 更新 `List.cshtml` 文件**

我已更改 `@model` 指令，以告知 Razor 我现在正在使用不同的数据类型。我更新了 `foreach` 循环，使数据源成为模型数据的 `Products` 属性。

## 显示页面链接

我已准备好所有内容，以便将页面链接添加到 `List` 视图中。我创建了包含分页信息的视图模型，更新了控制器以将此信息传递给视图，并更改了 `@model` 指令以匹配新的模型视图类型。剩下的就是添加一个 HTML 元素，标签帮助程序将处理该元素以创建页面链接，如清单 8-30 所示。

```html
@model ProductsListViewModel
@foreach (var p in Model.Products) {
    @p.Name
    @p.Description
    @p.Price.ToString("c")
}
```

**清单 8-30. 在 `List.cshtml` 文件中添加分页链接**

如果您运行应用程序，您将看到新的页面链接，如图 8-9 所示。样式仍然很基础，我将在本章后面部分进行修复。目前重要的是，这些链接允许用户在目录中逐页浏览，并探索待售产品。当 Razor 在 `div` 元素上找到 `page-model` 属性时，它会要求 `PageLinkTagHelper` 类转换该元素，从而生成图中所示的一组链接。

![A338050_6_En_8_Fig9_HTML.jpg](img/A338050_6_En_8_Fig9_HTML.jpg)

**图 8-9. 显示页面导航链接**

### 注意

如果您使用“开始调试”菜单启动应用程序，则可能会看到一个错误，警告您集合已被修改。这是 EF Core 中的一个错误，我希望在您阅读本章时它已被修复，但如果尚未修复，只需重新加载浏览器窗口即可解决问题并显示图中的内容。

### 为什么不直接使用 Gridview？

如果您以前使用过 ASP.NET，您可能会认为为了一个不起眼的结果做了大量工作。我花了大量篇幅才得到一个简单的分页产品列表。如果我使用的是 Web Forms，我本可以直接使用 ASP.NET Web Forms 的 `GridView` 或 `ListView` 控件，通过将其直接连接到 `Products` 数据库表，开箱即用地完成同样的事情。

我在本章中完成的工作可能看起来不多，但与将控件拖放到设计图面上有着根本的不同。首先，我正在构建一个具有健全且可维护架构的应用程序，该架构涉及适当的关注点分离。与 `ListView` 控件的最简单用法不同，我没有将 UI 和数据库直接耦合，这种方法虽然能快速得到结果，但随着时间的推移会带来痛苦和麻烦。其次，我在开发过程中一直在创建单元测试，这些测试使我能够以一种自然的方式验证应用程序的行为，而这对于复杂的 Web Forms 控件来说几乎是不可能的。最后，请记住，本章的大部分内容都用于创建构建应用程序所需的基础架构。例如，我只需要定义和实现一次存储库，现在我已经完成了，我将能够快速轻松地构建和测试新功能，后续章节将对此进行演示。

当然，这些都不会削弱 Web Forms 能够提供的即时结果，但正如我在第 3 章中解释的那样，这种即时性是有代价的，在大型复杂项目中可能会非常昂贵和痛苦。

## 改进 URL

页面链接已经可以工作，但它们仍然使用查询字符串将页面信息传递给服务器，如下所示：

`http://localhost/?page=2`

我通过创建一个遵循可组合 URL 模式的方案来创建更具吸引力的 URL。可组合 URL 是对用户有意义的 URL，如下所示：

`http://localhost/Page2`

MVC 使得在应用程序中更改 URL 方案变得简单，因为它使用了 ASP.NET 路由功能，该功能负责处理 URL，以确定它们指向应用程序的哪个部分。我只需要在 `Startup` 类的 `Configure` 方法中注册 MVC 中间件时添加一条新路由即可，如清单 8-31 所示。

```csharp
public void Configure(IApplicationBuilder app,
```

IHostingEnvironment env, ILoggerFactory loggerFactory) {

app.UseDeveloperExceptionPage();

app.UseStatusCodePages();

app.UseStaticFiles();

app.UseMvc(routes => {

routes.MapRoute(

name: "pagination",

template: "Products/Page{page}",

defaults: new { Controller = "Product", action = "List" });

routes.MapRoute(

name: "default",

template: "{controller=Product}/{action=List}/{id?}");

});

SeedData.EnsurePopulated(app);

}

...

清单 8-31. 在 Startup.cs 文件中添加新路由

```
IHostingEnvironment env, ILoggerFactory loggerFactory) {

    app.UseDeveloperExceptionPage();

    app.UseStatusCodePages();

    app.UseStaticFiles();

    app.UseMvc(routes => {

        routes.MapRoute(

            name: "pagination",

            template: "Products/Page{page}",

            defaults: new { Controller = "Product", action = "List" });

        routes.MapRoute(

            name: "default",

            template: "{controller=Product}/{action=List}/{id?}");

    });

    SeedData.EnsurePopulated(app);

}
```

重要的是，你必须在方法中已有的 `Default` 路由之前添加此路由。正如你将在第 15 章中看到的，路由系统按照列出的顺序处理路由，我需要新路由优先于现有路由。

这是更改产品分页 URL 方案所需的唯一修改。MVC 和路由功能紧密集成，因此应用程序会自动在所使用的 URL 中反映此类更改，包括由标签助手（例如我用来生成页面导航链接的标签助手）生成的 URL。如果现在路由对你来说没有意义，请不要担心。我将在第 15 章和第 16 章中详细解释。

如果你运行应用程序并单击分页链接，你将看到新的 URL 方案生效，如图 8-10 所示。

![A338050_6_En_8_Fig10_HTML.jpg](img/A338050_6_En_8_Fig10_HTML.jpg)

图 8-10. 浏览器中显示的新 URL 方案

## 样式化内容

我已经构建了大量的基础设施，应用程序的基本功能也开始成形，但我还没有关注外观。尽管本书并非关于设计或 CSS，但 SportsStore 应用程序的设计过于简陋，以至于削弱了其技术优势。在本节中，我将对此进行一些改进。我将实现一个带有页眉的经典两列布局，如图 8-11 所示。

![A338050_6_En_8_Fig11_HTML.jpg](img/A338050_6_En_8_Fig11_HTML.jpg)

图 8-11. SportsStore 应用程序的设计目标

### 安装 Bootstrap 包

我将使用 Bootstrap 包来提供将应用于应用程序的 CSS 样式。我将依靠 Visual Studio 对 Bower 的支持来为我安装 Bootstrap 包，因此我从“添加新项”对话框的“客户端”类别中选择了“Bower 配置文件”项模板，在 SportsStore 项目中创建了一个名为 `bower.json` 的文件，如第 6 章所述。然后，我将 Bootstrap 包添加到所创建文件的 `dependencies` 部分，如清单 8-32 所示。

```
{
    "name": "asp.net",
    "private": true,
    "dependencies": {
        "bootstrap": "3.3.6"
    }
}
```

清单 8-32. 在 SportsStore 项目的 bower.json 文件中添加 Bootstrap

当对 `bower.json` 文件的更改被保存时，Visual Studio 会使用 Bower 将 Bootstrap 包下载到 `wwwroot/lib/bootstrap` 文件夹中。Bootstrap 依赖于 jQuery 包，该包也会自动添加到项目中。

### 将 Bootstrap 样式应用于布局

在第 5 章中，我解释了 Razor 布局的工作原理、使用方法以及它们如何合并布局。我在本章开头添加的视图启动文件指定了一个名为 `_Layout.cshtml` 的文件应作为默认布局，并且初始的 Bootstrap 样式将应用于该文件，如清单 8-33 所示。

```
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <link rel="stylesheet" asp-href-include="lib/bootstrap/dist/css/*.css" />
    <title>SportsStore</title>
</head>
<body>
    <div class="navbar navbar-inverse navbar-fixed-top">
        <a class="navbar-brand" href="#">SPORTS STORE</a>
    </div>
    <div class="row panel">
        <div id="categories" class="col-xs-3">
            稍后在这里放些有用的内容
        </div>
        <div class="col-xs-8">
            @RenderBody()
        </div>
    </div>
</body>
</html>
```

清单 8-33. 将 Bootstrap CSS 应用于 Views/Shared 文件夹中的 _Layout.cshtml 文件

此清单中的 `link` 元素有一个 `asp-href-include` 属性，它代表了一个内置标签助手类的示例。在这种情况下，标签助手会查看该属性的值，并为所有匹配指定路径的文件生成 `link` 元素，路径中可以包含通配符。这是一个有用的功能，可以确保你能够在不破坏应用程序的情况下向 `wwwroot` 文件夹结构添加或删除文件，但是，正如我在第 25 章中解释的那样，需要谨慎操作，以确保你指定的通配符与你期望的文件匹配。

将 Bootstrap CSS 样式表添加到布局中意味着我可以在任何依赖该布局的视图中使用它定义的样式。在清单 8-34 中，你可以看到我应用于 `List.cshtml` 文件的样式。

```
@model ProductsListViewModel

@foreach (var p in Model.Products) {
    <div>
        <h3>@p.Name</h3>
        @p.Price.ToString("c")
        <p>@p.Description</p>
    </div>
}
```

清单 8-34. 在 List.cshtml 文件中样式化内容

我需要样式化由 `PageLinkTagHelper` 类生成的按钮，但我不想将 Bootstrap 类硬编码到 C# 代码中，因为这会使标签助手在应用程序的其他地方重用或更改按钮外观变得更加困难。相反，我在 `div` 元素上定义了自定义属性，这些属性指定了我需要的类，并且这些属性对应于我添加到标签助手类中的属性，然后这些属性用于样式化生成的 `a` 元素，如清单 8-35 所示。

```
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.AspNetCore.Mvc.Routing;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using Microsoft.AspNetCore.Razor.TagHelpers;
using SportsStore.Models.ViewModels;

namespace SportsStore.Infrastructure {

    [HtmlTargetElement("div", Attributes = "page-model")]
    public class PageLinkTagHelper : TagHelper {
        private IUrlHelperFactory urlHelperFactory;

        public PageLinkTagHelper(IUrlHelperFactory helperFactory) {
            urlHelperFactory = helperFactory;
        }

        [ViewContext]
        [HtmlAttributeNotBound]
        public ViewContext ViewContext { get; set; }
        public PagingInfo PageModel { get; set; }
        public string PageAction { get; set; }
        public bool PageClassesEnabled { get; set; } = false;
        public string PageClass { get; set; }
        public string PageClassNormal { get; set; }
        public string PageClassSelected { get; set; }

        public override void Process(TagHelperContext context,
                TagHelperOutput output) {
            IUrlHelper urlHelper = urlHelperFactory.GetUrlHelper(ViewContext);
            TagBuilder result = new TagBuilder("div");
            for (int i = 1; i <= PageModel.TotalPages; i++) {
                TagBuilder tag = new TagBuilder("a");
                tag.Attributes["href"] = urlHelper.Action(PageAction,
                    new { page = i });
                if (PageClassesEnabled) {
                    tag.AddCssClass(PageClass);
                    tag.AddCssClass(i == PageModel.CurrentPage
                        ? PageClassSelected : PageClassNormal);
                }
                tag.InnerHtml.Append(i.ToString());
                result.InnerHtml.AppendHtml(tag);
            }
            output.Content.AppendHtml(result.InnerHtml);
        }
    }
}
```

清单 8-35. 在 `PageLinkTagHelper.cs` 文件中向生成的元素添加类

```csharp
tag.InnerHtml.Append(i.ToString());

result.InnerHtml.AppendHtml(tag);

}

output.Content.AppendHtml(result.InnerHtml);

}

}

}
```

属性的值会自动用于设置标签助手属性值，同时会考虑 HTML 属性名称格式（`page-class-normal`）与 C# 属性名称格式（`PageClassNormal`）之间的映射关系。这使得标签助手能够根据 HTML 元素的属性做出不同响应，从而在 MVC 应用程序中创建更灵活的内容生成方式。

如果运行该应用程序，您会发现其外观得到了改善——至少稍有改观——如图 8-12 所示。

![A338050_6_En_8_Fig12_HTML.jpg](img/A338050_6_En_8_Fig12_HTML.jpg)

图 8-12. 设计增强后的 SportsStore 应用程序

## 创建分部视图

作为本章的收尾工作，我将重构应用程序以简化 `List.cshtml` 视图。我将创建一个分部视图，这是一种可嵌入到其他视图中的内容片段，类似于模板。我在第 21 章中详细介绍了分部视图，当需要在应用程序的不同位置显示相同内容时，它们有助于减少重复。无需将相同的 Razor 标记复制粘贴到多个视图中，只需在分部视图中定义一次即可。为了创建分部视图，我在 `Views/Shared` 文件夹中添加了一个名为 `ProductSummary.cshtml` 的 Razor 视图文件，并添加了清单 8-36 中所示的标记。

清单 8-36. `Views/Shared` 文件夹中 `ProductSummary.cshtml` 文件的内容

```razor
@model Product

@Model.Name

@Model.Price.ToString("c")

@Model.Description
```

现在我需要更新 `Views/Products` 文件夹中的 `List.cshtml` 文件，使其使用该分部视图，如清单 8-37 所示。

清单 8-37. 在 `List.cshtml` 文件中使用分部视图

```razor
@model ProductsListViewModel

@foreach (var p in Model.Products) {

@Html.Partial("ProductSummary", p)

}
```

我将原来位于 `List.cshtml` 视图 `foreach` 循环中的标记移到了新的分部视图中。我使用 `Html.Partial` 辅助方法调用分部视图，参数为视图名称和视图模型对象。像这样切换到分部视图是一种良好的实践，因为它允许将相同的标记插入到任何需要显示产品摘要的视图中。如图 8-13 所示，添加分部视图不会改变应用程序的外观；它只是改变了 Razor 查找用于生成发送给浏览器响应内容的位置。

![A338050_6_En_8_Fig13_HTML.jpg](img/A338050_6_En_8_Fig13_HTML.jpg)

图 8-13. 应用分部视图

## 本章小结

在本章中，我为 SportsStore 应用程序构建了核心基础设施。目前它还没有太多可以向客户展示的功能，但在幕后，已经建立了领域模型的雏形，其中包含由 SQL Server 和 Entity Framework Core 支持的产品仓库。有一个单一的控制器 `ProductController`，能够生成分页的产品列表，并且我设置了一个简洁友好的 URL 方案。

如果本章感觉做了大量准备工作却收效甚微，那么下一章将平衡这种局面。既然基本结构已经就位，我们可以继续前进，添加所有面向客户的功能：按类别导航、购物车以及结账流程的开始。

# 9. SportsStore：导航

在本章中，我继续构建 SportsStore 示例应用程序。在上一章中，我添加了对应用程序导航的支持，并开始构建购物车。

## 添加导航控件

如果客户能够按类别浏览产品，SportsStore 应用程序将更加实用。我将分三个阶段来实现这一目标。

* 增强 `ProductController` 类中的 `List` 操作模型，使其能够过滤仓库中的 `Product` 对象。
* 重新审视并增强 URL 方案。
* 创建一个类别列表，该列表将放置在网站的侧边栏中，突出显示当前类别并链接到其他类别。

### 过滤产品列表

我将从增强视图模型类 `ProductsListViewModel` 开始，该类是我在上一章中添加到 `SportsStore` 项目中的。我需要将当前类别传达给视图以渲染侧边栏，这是一个很好的起点。清单 9-1 显示了我对 `Models/ViewModels` 文件夹中 `ProductsListViewModel.cs` 文件所做的更改。

清单 9-1. 在 `ProductsListViewModel.cs` 文件中添加属性

```csharp
using System.Collections.Generic;

using SportsStore.Models;

namespace SportsStore.Models.ViewModels {

public class ProductsListViewModel {

public IEnumerable Products { get; set; }

public PagingInfo PagingInfo { get; set; }

public string CurrentCategory { get; set; }

}

}
```

我添加了一个名为 `CurrentCategory` 的属性。下一步是更新 `Product` 控制器，使 `List` 操作方法能够按类别过滤 `Product` 对象，并使用我添加到视图模型中的新属性来指示已选择的类别。清单 9-2 显示了这些更改。

清单 9-2. 在 `ProductController.cs` 文件中向 `List` 操作方法添加类别支持

```csharp
using Microsoft.AspNetCore.Mvc;

using SportsStore.Models;

using System.Linq;

using SportsStore.Models.ViewModels;

namespace SportsStore.Controllers {

public class ProductController : Controller {

private IProductRepository repository;

public int PageSize = 4;

public ProductController(IProductRepository repo) {

repository = repo;

}

public ViewResult List(string category, int page = 1)

=> View(new ProductsListViewModel {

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

});

}

}
```

我对操作方法做了三处更改。首先，添加了一个名为 `category` 的参数。这个 `category` 参数被清单中的第二处更改所使用，即对 LINQ 查询的增强：如果 `category` 不为 `null`，则只选择那些具有匹配 `Category` 属性的 `Product` 对象。最后一处更改是设置我添加到 `ProductsListViewModel` 类中的 `CurrentCategory` 属性的值。然而，这些更改意味着 `PagingInfo.TotalItems` 的值计算不正确，因为它没有考虑类别过滤器。我稍后会修复这个问题。

### 单元测试：更新现有单元测试

我更改了 `List` 操作方法的签名，这将导致一些现有的单元测试方法无法编译。为了解决这个问题，我需要在那些与控制器配合使用的单元测试中，将 `null` 作为第一个参数传递给 `List` 方法。例如，在 `ProductControllerTests.cs` 文件的 `Can_Paginate` 测试中，单元测试的操作部分变为如下所示：

```csharp
...

[Fact]

public void Can_Paginate() {

// 安排

Mock mock = new Mock();
```

# 单元测试：类别筛选

我需要一个单元测试来正确测试类别筛选功能，以确保筛选器能够正确生成指定类别中的产品。以下是我添加到 `ProductControllerTests` 类中的测试方法：

```csharp
...

[Fact]
public void Can_Filter_Products() {
    // 安排
    // - 创建模拟仓库
    Mock mock = new Mock();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1", Category = "Cat1"},
        new Product {ProductID = 2, Name = "P2", Category = "Cat2"},
        new Product {ProductID = 3, Name = "P3", Category = "Cat1"},
        new Product {ProductID = 4, Name = "P4", Category = "Cat2"},
        new Product {ProductID = 5, Name = "P5", Category = "Cat3"}
    });

    // 安排 - 创建控制器并将页面大小设为 3 项
    ProductController controller = new ProductController(mock.Object);
    controller.PageSize = 3;

    // 执行
    Product[] result =
        (controller.List("Cat2", 1).ViewData.Model as ProductsListViewModel)
        .Products.ToArray();

    // 断言
    Assert.Equal(2, result.Length);
    Assert.True(result[0].Name == "P2" && result[0].Category == "Cat2");
    Assert.True(result[1].Name == "P4" && result[1].Category == "Cat2");
}
...
```

这个测试创建了一个包含属于多个类别的 `Product` 对象的模拟仓库。通过操作方法请求一个特定类别，然后检查结果，确保返回的对象正确且顺序正确。

## 优化 URL 方案

没有人愿意看到或使用像 `/?category=Soccer` 这样丑陋的 URL。为了解决这个问题，我将在 `Startup` 类的 `Configure` 方法中更改路由配置，以创建一组更有用的 URL，如清单 9-3 所示。

> **注意**：务必按照清单 9-3 中所示的顺序添加新路由。路由按照定义的顺序应用，如果改变顺序，会产生一些奇怪的效果。

```csharp
...

public void Configure(IApplicationBuilder app,
    IHostingEnvironment env, ILoggerFactory loggerFactory) {
    app.UseDeveloperExceptionPage();
    app.UseStatusCodePages();
    app.UseStaticFiles();
    app.UseMvc(routes => {
        routes.MapRoute(
            name: null,
            template: "{category}/Page{page:int}",
            defaults: new { controller = "Product", action = "List" }
        );
        routes.MapRoute(
            name: null,
            template: "Page{page:int}",
            defaults: new { controller = "Product", action = "List", page = 1 }
        );
        routes.MapRoute(
            name: null,
            template: "{category}",
            defaults: new { controller = "Product", action = "List", page = 1 }
        );
        routes.MapRoute(
            name: null,
            template: "",
            defaults: new { controller = "Product", action = "List", page = 1 });
```

通过为 `category` 参数传入 `null`，我接收到了控制器从仓库中获取的所有 `Product` 对象，这与添加新参数之前的情况相同。我还需要对 `Can_Send_Pagination_View_Model` 测试进行同样的修改。

```csharp
...

[Fact]
public void Can_Send_Pagination_View_Model() {
    // 安排
    Mock mock = new Mock();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1"},
        new Product {ProductID = 2, Name = "P2"},
        new Product {ProductID = 3, Name = "P3"},
        new Product {ProductID = 4, Name = "P4"},
        new Product {ProductID = 5, Name = "P5"}
    });

    // 安排
    ProductController controller =
        new ProductController(mock.Object) { PageSize = 3 };

    // 执行
    ProductsListViewModel result =
        controller.List(null, 2).ViewData.Model as ProductsListViewModel;

    // 断言
    PagingInfo pageInfo = result.PagingInfo;
    Assert.Equal(2, pageInfo.CurrentPage);
    Assert.Equal(3, pageInfo.ItemsPerPage);
    Assert.Equal(5, pageInfo.TotalItems);
    Assert.Equal(2, pageInfo.TotalPages);
}
...
```

当你进入测试思维模式后，让单元测试与代码变更保持同步很快就会成为你的第二天性。

要查看类别筛选的效果，请启动应用程序，并使用以下查询字符串选择一个类别，将端口号改为 Visual Studio 为你的项目分配的端口号（注意 `Soccer` 中的 `S` 要大写）：

`http://localhost:60000/?category=Soccer`

你将只看到 `Soccer` 类别中的产品，如图 9-1 所示。

![A338050_6_En_9_Fig1_HTML.jpg](img/A338050_6_En_9_Fig1_HTML.jpg)

图 9-1. 使用查询字符串按类别筛选

显然，用户不会希望通过 URL 来导航类别，但你可以看到，一旦基本结构就位，微小的改动就能在 MVC 应用程序中产生巨大的影响。

## 清单 9-3. 在 `Startup.cs` 文件中更改路由方案

```csharp
routes.MapRoute(name: null, template: "{controller}/{action}/{id?}");

});

SeedData.EnsurePopulated(app);

}
```

表 9-1 描述了这些路由所代表的 URL 方案。我将在第 15 章和第 16 章中详细解释路由系统。

## 表 9-1. 路由摘要

| URL | 指向 |
| --- | --- |
| `/` | 列出所有类别的第一页产品 |
| `/Page2` | 列出指定页面（此处为第 `2` 页），显示所有类别的项目 |
| `/Soccer` | 显示特定类别（此处为 `Soccer` 类别）的第一页项目 |
| `/Soccer/Page2` | 显示指定类别（此处为 `Soccer`）中指定页面（此处为第 `2` 页）的项目 |

ASP.NET Core 路由系统被 MVC 用于处理来自客户端的传入请求，但它也生成符合 URL 方案且可嵌入网页的出站 URL。通过使用路由系统同时处理传入请求和生成出站 URL，我可以确保应用程序中的所有 URL 保持一致。

`IUrlHelper` 接口提供了对 URL 生成功能的访问。我在上一章创建的标签帮助器中使用了这个接口及其定义的 `Action` 方法。现在，我需要开始生成更复杂的 URL，因此需要一种方法从视图中接收额外信息，而无需向标签帮助器类添加额外属性。幸运的是，标签帮助器有一个很好的特性，允许将具有公共前缀的属性全部收集到一个集合中，如清单 9-4 所示。

## 清单 9-4. 在 `PageLinkTagHelper.cs` 文件中接收带前缀的属性值

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.AspNetCore.Mvc.Routing;
using Microsoft.AspNetCore.Mvc.ViewFeatures;
using Microsoft.AspNetCore.Razor.TagHelpers;
using SportsStore.Models.ViewModels;
using System.Collections.Generic;

namespace SportsStore.Infrastructure {
    [HtmlTargetElement("div", Attributes = "page-model")]
    public class PageLinkTagHelper : TagHelper {
        private IUrlHelperFactory urlHelperFactory;

        public PageLinkTagHelper(IUrlHelperFactory helperFactory) {
            urlHelperFactory = helperFactory;
        }

        [ViewContext]
        [HtmlAttributeNotBound]
        public ViewContext ViewContext { get; set; }

        public PagingInfo PageModel { get; set; }
        public string PageAction { get; set; }

        [HtmlAttributeName(DictionaryAttributePrefix = "page-url-")]
        public Dictionary<string, string> PageUrlValues { get; set; } = new Dictionary<string, string>();

        public bool PageClassesEnabled { get; set; } = false;
        public string PageClass { get; set; }
        public string PageClassNormal { get; set; }
        public string PageClassSelected { get; set; }

        public override void Process(TagHelperContext context, TagHelperOutput output) {
            IUrlHelper urlHelper = urlHelperFactory.GetUrlHelper(ViewContext);
            TagBuilder result = new TagBuilder("div");

            for (int i = 1; i <= PageModel.TotalPages; i++) {
                TagBuilder tag = new TagBuilder("a");
                PageUrlValues["page"] = i;
                tag.Attributes["href"] = urlHelper.Action(PageAction, PageUrlValues);

                if (PageClassesEnabled) {
                    tag.AddCssClass(PageClass);
                    tag.AddCssClass(i == PageModel.CurrentPage ? PageClassSelected : PageClassNormal);
                }

                tag.InnerHtml.Append(i.ToString());
                result.InnerHtml.AppendHtml(tag);
            }

            output.Content.AppendHtml(result.InnerHtml);
        }
    }
}
```

使用 `HtmlAttributeName` 特性修饰标签助手属性，可以指定元素上属性的前缀，在本例中前缀为 `page-url-`。任何名称以此前缀开头的属性值都会被添加到分配给 `PageUrlValues` 属性的字典中，然后该字典会被传递给 `IUrlHelper.Action` 方法，用于生成标签助手所生成的 `a` 元素的 `href` 属性的 URL。

在清单 9-5 中，我为标签助手处理的 `div` 元素添加了一个新属性，指定了用于生成 URL 的类别。我仅在视图中添加了一个新属性，但任何具有相同前缀的属性都会被添加到字典中。

## 清单 9-5. 在 `List.cshtml` 文件中添加新属性

```html
@model ProductsListViewModel

@foreach (var p in Model.Products) {
    @Html.Partial("ProductSummary", p)
}
```

在此更改之前，为分页链接生成的链接如下所示：

```
http://<服务器>:<端口>/Page1
```

如果用户点击这样的页面链接，类别筛选将会丢失，应用程序将显示包含所有类别产品的页面。通过添加从视图模型中获取的当前类别，我生成了如下所示的 URL：

```
http://<服务器>:<端口>/Chess/Page1
```

当用户点击此类链接时，当前类别将被传递给 `List` 操作方法，筛选条件将得以保留。完成此更改后，您可以访问诸如 `/Chess` 或 `/Soccer` 之类的 URL，您将看到页面底部的页面链接正确地包含了类别。

## 构建类别导航菜单

我需要为客户提供一种无需输入 URL 即可选择类别的方式。这意味着需要向他们展示可用类别的列表，并指示当前选中的是哪个类别（如果有的话）。在构建应用程序的过程中，我将在多个控制器中使用这个类别列表，因此我需要一个独立且可重用的组件。

ASP.NET Core MVC 具有视图组件的概念，这对于创建诸如可重用导航控件之类的项目非常理想。视图组件是一个 C# 类，它提供少量可重用的应用程序逻辑，并能够选择和显示 Razor 分部视图。我将在第 22 章中详细描述视图组件。

在本例中，我将创建一个渲染导航菜单的视图组件，并通过从共享布局中调用该组件将其集成到应用程序中。这种方法为我提供了一个常规的 C# 类，它可以包含我需要的任何应用程序逻辑，并且可以像其他任何类一样进行单元测试。这是一种在保持整体 MVC 方法的同时创建应用程序较小片段的绝佳方式。

### 创建导航视图组件

我创建了一个名为 `Components` 的文件夹，这是视图组件的常规存放位置，并在其中添加了一个名为 `NavigationMenuViewComponent.cs` 的类，用于定义清单 9-6 中所示的类。

```csharp
using Microsoft.AspNetCore.Mvc;

namespace SportsStore.Components {

    public class NavigationMenuViewComponent : ViewComponent {

        public string Invoke() {

            return "来自导航视图组件的问候";

        }

    }

}
```

清单 9-6. `Components` 文件夹中 `NavigationMenuViewComponent.cs` 文件的内容

当在 Razor 视图中使用视图组件时，会调用视图组件的 `Invoke` 方法，并且 `Invoke` 方法的结果会被插入到发送给浏览器的 HTML 中。我从一个返回字符串的简单视图组件开始，但稍后我将用动态 HTML 内容替换它。

我希望类别列表出现在所有页面上，因此我将在共享布局中使用视图组件，而不是在特定视图中。在视图中，视图组件通过 `@await Component.InvokeAsync` 表达式使用，如清单 9-7 所示。

```html
<!DOCTYPE html>

<html>

<head>

    <title>体育用品商店</title>

</head>

<body>

    <div>

        <h1>体育用品商店</h1>

        @await Component.InvokeAsync("NavigationMenu")

        @RenderBody()

    </div>

</body>

</html>
```

清单 9-7. 在 `_Layout.cshtml` 文件中使用视图组件

我移除了占位文本，并将其替换为对 `Component.InvokeAsync` 方法的调用。该方法的参数是组件类的名称，省略了类名中的 `ViewComponent` 部分，因此 `NavigationMenu` 指定了 `NavigationMenuViewComponent` 类。如果您运行应用程序，您将看到 `Invoke` 方法的输出包含在发送给浏览器的 HTML 中，如图 9-2 所示。

![A338050_6_En_9_Fig2_HTML.jpg](img/A338050_6_En_9_Fig2_HTML.jpg)

图 9-2. 使用视图组件

### 生成类别列表

现在我可以回到导航视图控制器，生成一组真实的类别。我可以像处理页面标签助手那样，以编程方式构建类别的 HTML，但使用视图组件的好处之一是它们可以渲染 Razor 分部视图。这意味着我可以使用视图组件生成类别列表，然后使用更具表现力的 Razor 语法来渲染显示它们的 HTML。第一步是更新视图组件，如清单 9-8 所示。

```csharp
using Microsoft.AspNetCore.Mvc;

using System.Linq;

using SportsStore.Models;

namespace SportsStore.Components {

    public class NavigationMenuViewComponent : ViewComponent {

        private IProductRepository repository;

        public NavigationMenuViewComponent(IProductRepository repo) {

            repository = repo;

        }

        public IViewComponentResult Invoke() {

            return View(repository.Products

                .Select(x => x.Category)

                .Distinct()

                .OrderBy(x => x));

        }

    }

}
```

清单 9-8. 在 `NavigationMenuViewComponent.cs` 文件中添加类别列表

清单 9-8 中定义的构造函数声明了一个 `IProductRepository` 参数。当 MVC 需要创建视图组件类的实例时，它会注意到需要提供此参数，并检查 `Startup` 类中的配置以确定应使用哪个实现对象。这与我在第 8 章的控制器中使用的依赖注入功能相同，效果也相同：允许视图组件在不了解将使用哪个存储库实现的情况下访问数据，如第 18 章所述。

在 `Invoke` 方法中，我使用 LINQ 选择并排序存储库中的类别集合，并将其作为参数传递给 `View` 方法，该方法会渲染默认的 Razor 分部视图，其详细信息通过 `IViewComponentResult` 对象从方法返回，我将在第 22 章更详细地描述这一过程。

### 单元测试：生成类别列表

对我生成类别列表能力的单元测试相对简单。目标是创建一个按字母顺序排序且不包含重复项的列表，最简单的方法是提供一些确实包含重复类别且未排序的测试数据，将其传递给标签助手类，并断言数据已被正确清理。以下是我在 `SportsStore.Tests` 项目中名为 `NavigationMenuViewComponentTests.cs` 的新类文件中定义的单元测试：

```csharp
using System.Collections.Generic;

using System.Linq;

using Microsoft.AspNetCore.Mvc.ViewComponents;

using Moq;

using SportsStore.Components;

using SportsStore.Models;

using Xunit;

namespace SportsStore.Tests {

public class NavigationMenuViewComponentTests {

[Fact]

public void Can_Select_Categories() {

// 准备

Mock<IProductRepository> mock = new Mock<IProductRepository>();

mock.Setup(m => m.Products).Returns(new Product[] {

new Product {ProductID = 1, Name = "P1", Category = "Apples"},

new Product {ProductID = 2, Name = "P2", Category = "Apples"},

new Product {ProductID = 3, Name = "P3", Category = "Plums"},

new Product {ProductID = 4, Name = "P4", Category = "Oranges"},

});

NavigationMenuViewComponent target =

new NavigationMenuViewComponent(mock.Object);

// 操作 = 获取类别集合

string[] results = ((IEnumerable<string>)(target.Invoke()

as ViewViewComponentResult).ViewData.Model).ToArray();

// 断言

Assert.True(Enumerable.SequenceEqual(new string[] { "Apples",
```

"Oranges", "Plums" }, results));

}

}

}

```

我创建了一个包含重复类别且未排序的模拟存储库实现。我断言重复项已被移除，并且强制按字母顺序排序。

# 创建视图

正如我在第 22 章中解释的，Razor 在处理由视图组件选择的视图时使用了不同的约定。视图的默认名称和搜索视图的位置都与控制器使用的不同。为此，我创建了`Views/Shared/Components/NavigationMenu`文件夹，并在其中添加了一个名为`Default.cshtml`的视图文件，并添加了清单 9-9 所示的内容。

```
@model IEnumerable

Home

@foreach (string category in Model) {

@category

}
```

清单 9-9.
`Views/Shared/Components/NavigationMenu` 文件夹中 `Default.cshtml` 文件的内容

此视图使用了一个内置的标签助手（我将在第 24 和 25 章中描述），来创建`a`元素，其`href`属性包含一个用于选择不同产品类别的 URL。

运行应用程序即可看到类别链接，如图 9-3 所示。如果点击某个类别，项目列表将更新，仅显示所选类别的项目。

![A338050_6_En_9_Fig3_HTML.jpg](img/A338050_6_En_9_Fig3_HTML.jpg)

图 9-3. 使用视图组件生成类别链接

## 高亮显示当前类别

目前没有向用户提供反馈来指示已选择了哪个类别。或许可以从列表中的项目推断出类别，但提供一些明确的视觉反馈似乎是个好主意。ASP.NET Core MVC 组件（如控制器和视图组件）可以通过请求上下文对象来接收有关当前请求的信息。大多数情况下，您可以依赖用于创建组件的基类来为您获取上下文对象，例如使用`Controller`基类创建控制器时。

`ViewComponent`基类也不例外，它通过一组属性提供对上下文对象的访问。其中一个属性名为`RouteData`，它提供有关路由系统如何处理请求 URL 的信息。

在清单 9-10 中，我使用`RouteData`属性访问请求数据，以获取当前所选类别的值。我可以通过创建另一个视图模型类将类别传递给视图（在实际项目中我会这样做），但为了多样化，我将使用我在第 2 章中介绍的视图包功能。

```
using Microsoft.AspNetCore.Mvc;

using System.Linq;

using SportsStore.Models;

namespace SportsStore.Components {

public class NavigationMenuViewComponent : ViewComponent {

private IProductRepository repository;

public NavigationMenuViewComponent(IProductRepository repo) {

repository = repo;

}

public IViewComponentResult Invoke() {

ViewBag.SelectedCategory = RouteData?.Values["category"];

return View(repository.Products

.Select(x => x.Category)

.Distinct()

.OrderBy(x => x));

}

}

}
```

清单 9-10.
在 `NavigationMenuViewComponent.cs` 文件中传递所选类别

在`Invoke`方法内部，我动态地为`ViewBag`对象分配了一个`SelectedCategory`属性，并将其值设置为当前类别，该类别通过`RouteData`属性返回的上下文对象获取。正如我在第 2 章中解释的，`ViewBag`是一个动态对象，允许我通过简单地赋值来定义新属性。

## 单元测试：报告所选类别

我可以通过在单元测试中读取`ViewBag`属性的值来测试视图组件是否正确添加了所选类别的详细信息，该值可通过`ViewViewComponentResult`类获得，如第 22 章所述。以下是我添加到`NavigatioMenuViewComponentTests`类中的测试：

```
...

[Fact]

public void Indicates_Selected_Category() {

// 准备

string categoryToSelect = "Apples";

Mock mock = new Mock();

mock.Setup(m => m.Products).Returns(new Product[] {

new Product {ProductID = 1, Name = "P1", Category = "Apples"},

new Product {ProductID = 4, Name = "P2", Category = "Oranges"},

});

NavigationMenuViewComponent target =

new NavigationMenuViewComponent(mock.Object);

target.ViewComponentContext = new ViewComponentContext {

ViewContext = new ViewContext {

RouteData = new RouteData()

}

};

target.RouteData.Values["category"] = categoryToSelect;

// 操作

string result = (string)(target.Invoke() as

ViewViewComponentResult).ViewData["SelectedCategory"];

// 断言

Assert.Equal(categoryToSelect, result);

}

...
```

此单元测试通过`ViewComponentContext`属性向视图组件提供路由数据，视图组件通过该属性接收所有上下文数据。`ViewComponentContext`属性通过其`ViewContext`属性提供对视图特定上下文数据的访问，而`ViewContext`又通过其`RouteData`属性提供对路由信息的访问。单元测试中的大部分代码用于创建上下文对象，这些对象将以与应用程序运行时相同的方式提供所选类别，此时上下文数据由 ASP.NET Core MVC 提供。

现在我已提供关于所选类别的信息，可以更新视图组件所选的视图以利用此信息，并改变用于样式化链接的 CSS 类，使代表当前类别的链接与其他链接区分开来。清单 9-11 显示了我对`Default.cshtml`文件所做的更改。

```
@model IEnumerable<string>

<li class="sidebar-item">

    <a class="nav-link @(category == null ? "btn-primary" : "btn-default")"

       asp-action="List" asp-controller="Product"

       asp-route-category="">Home</a>

</li>

@foreach (string category in Model) {

    <li class="sidebar-item">

        <a class="nav-link @(category == ViewBag.SelectedCategory ? "btn-primary" : "btn-default")"

           asp-action="List" asp-controller="Product"

           asp-route-category="@category"

           asp-route-productPage="1">@category</a>

    </li>

}
```

清单 9-11.
在 `Default.cshtml` 文件中高亮显示当前类别

## 更正页面计数

我需要更正页面链接，使其在选中类别时能正常工作。目前，页面链接的数量由仓库中的产品总数决定，而不是所选类别中的产品数量。这意味着客户可以点击`Chess`类别的第 2 页链接，最终看到一个空白页面，因为没有足够的棋类产品来填满两页。您可以在图 9-5 中看到这个问题。

![A338050_6_En_9_Fig5_HTML.jpg](img/A338050_6_En_9_Fig5_HTML.jpg)

图 9-5.
选中类别时显示错误的页面链接

我可以通过更新`Product`控制器中的`List`操作方法来解决这个问题，使分页信息考虑类别因素，如清单 9-12 所示。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
using System.Linq;
using SportsStore.Models.ViewModels;

namespace SportsStore.Controllers {
    public class ProductController : Controller {
        private IProductRepository repository;
        public int PageSize = 4;

        public ProductController(IProductRepository repo) {
            repository = repo;
        }

        public ViewResult List(string category, int page = 1)
            => View(new ProductsListViewModel {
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
                        repository.Products.Where(e =>
                            e.Category == category).Count()
                },
                CurrentCategory = category
            });
    }
}
```

清单 9-12.
在 `ProductController.cs` 文件中创建类别感知的分页数据

如果已选择类别，则返回该类别中的项目数量；否则返回产品总数。现在，当我查看某个类别时，页面底部的链接会正确反映该类别中的产品数量，如图 9-6 所示。

![A338050_6_En_9_Fig6_HTML.jpg](img/A338050_6_En_9_Fig6_HTML.jpg)

图 9-6.
显示特定类别的页面计数

## 单元测试：特定类别的产品计数

测试我能否为不同类别生成当前产品计数很简单。我创建一个包含已知数据的模拟仓库，这些数据分布在多个类别中，然后依次调用请求每个类别的`List`操作方法。以下是我添加到`ProductControllerTests`类中的单元测试方法：

```csharp
...

[Fact]
public void Generate_Category_Specific_Product_Count() {
    // Arrange
    Mock<IRepository> mock = new Mock<IRepository>();
    mock.Setup(m => m.Products).Returns(new Product[] {
        new Product {ProductID = 1, Name = "P1", Category = "Cat1"},
        new Product {ProductID = 2, Name = "P2", Category = "Cat2"},
        new Product {ProductID = 3, Name = "P3", Category = "Cat1"},
        new Product {ProductID = 4, Name = "P4", Category = "Cat2"},
        new Product {ProductID = 5, Name = "P5", Category = "Cat3"}
    });
    ProductController target = new ProductController(mock.Object);
    target.PageSize = 3;
    Func<IActionResult, ProductsListViewModel> GetModel = result =>
        result?.ViewData?.Model as ProductsListViewModel;

    // Action
    int? res1 = GetModel(target.List("Cat1"))?.PagingInfo.TotalItems;
    int? res2 = GetModel(target.List("Cat2"))?.PagingInfo.TotalItems;
    int? res3 = GetModel(target.List("Cat3"))?.PagingInfo.TotalItems;
    int? resAll = GetModel(target.List(null))?.PagingInfo.TotalItems;

    // Assert
    Assert.Equal(2, res1);
    Assert.Equal(2, res2);
    Assert.Equal(1, res3);
    Assert.Equal(5, resAll);
}

...
```

请注意，我还调用了`List`方法，不指定任何类别，以确保也能获得正确的总计数。

## 构建购物车

应用程序进展顺利，但在实现购物车之前，我无法销售任何产品。在本节中，我将创建如图 9-7 所示的购物车体验。任何曾在网上购物的人都会对此感到熟悉。

![A338050_6_En_9_Fig7_HTML.jpg](img/A338050_6_En_9_Fig7_HTML.jpg)

图 9-7.
基本购物车流程

目录中的每个产品旁边都会显示一个“添加到购物车”按钮。点击此按钮将显示客户已选择产品的摘要，包括总价。此时，用户可以点击“继续购物”按钮返回产品目录，或点击“立即结账”按钮完成订单并结束购物会话。

## 定义购物车模型

我首先在`Models`文件夹中添加了一个名为`Cart.cs`的类文件，并用它来定义清单 9-13 中所示的类。

```csharp
using System.Collections.Generic;
using System.Linq;

namespace SportsStore.Models {
    public class Cart {
        private List<CartLine> lineCollection = new List<CartLine>();

        public virtual void AddItem(Product product, int quantity) {
            CartLine line = lineCollection
                .Where(p => p.Product.ProductID == product.ProductID)
                .FirstOrDefault();
            if (line == null) {
                lineCollection.Add(new CartLine {
                    Product = product,
                    Quantity = quantity
                });
            } else {
                line.Quantity += quantity;
            }
        }

        public virtual void RemoveLine(Product product) =>
            lineCollection.RemoveAll(l => l.Product.ProductID == product.ProductID);

        public virtual decimal ComputeTotalValue() =>
            lineCollection.Sum(e => e.Product.Price * e.Quantity);

        public virtual void Clear() => lineCollection.Clear();
    }
}
```

## Cart类说明

```csharp
public virtual IEnumerable<CartLine> Lines => lineCollection;
}

public class CartLine {
    public int CartLineID { get; set; }
    public Product Product { get; set; }
    public int Quantity { get; set; }
}
}
```

清单 9-13. `Models`文件夹中`Cart.cs`文件的内容

`Cart`类使用在同一文件中定义的`CartLine`类来表示客户选择的产品以及用户想要购买的数量。我定义了以下方法：向购物车添加商品、从购物车中移除之前添加的商品、计算购物车中商品的总价，以及通过移除所有商品来重置购物车。我还提供了一个属性，通过`IEnumerable<CartLine>`访问购物车的内容。这些都是直接了当的内容，借助少量 LINQ 即可在 C#中轻松实现。

# 单元测试：测试购物车

`Cart`类相对简单，但它包含一系列必须正常运作的重要行为。功能异常的购物车会破坏整个 SportsStore 应用程序。我将这些功能分解开来，并逐一进行了测试。我在 `SportsStore.Tests` 项目中创建了一个名为 `CartTests.cs` 的新单元测试文件来包含这些测试。

第一个行为与向购物车添加商品有关。如果某个给定的 `Product` 是首次添加到购物车，我希望添加一个新的 `CartLine`。以下是测试代码，包括单元测试类的定义：

```csharp
using System.Linq;
using SportsStore.Models;
using Xunit;

namespace SportsStore.Tests {
    public class CartTests {
        [Fact]
        public void Can_Add_New_Lines() {
            // Arrange - 创建一些测试产品
            Product p1 = new Product { ProductID = 1, Name = "P1" };
            Product p2 = new Product { ProductID = 2, Name = "P2" };

            // Arrange - 创建一个新购物车
            Cart target = new Cart();

            // Act
            target.AddItem(p1, 1);
            target.AddItem(p2, 1);
            CartLine[] results = target.Lines.ToArray();

            // Assert
            Assert.Equal(2, results.Length);
            Assert.Equal(p1, results[0].Product);
            Assert.Equal(p2, results[1].Product);
        }
    }
}
```

然而，如果客户已经将某个 `Product` 添加到购物车，我希望增加对应 `CartLine` 的数量，而不是创建一个新的。以下是测试代码：

```csharp
...
[Fact]
public void Can_Add_Quantity_For_Existing_Lines() {
    // Arrange - 创建一些测试产品
    Product p1 = new Product { ProductID = 1, Name = "P1" };
    Product p2 = new Product { ProductID = 2, Name = "P2" };

    // Arrange - 创建一个新购物车
    Cart target = new Cart();

    // Act
    target.AddItem(p1, 1);
    target.AddItem(p2, 1);
    target.AddItem(p1, 10);
    CartLine[] results = target.Lines
        .OrderBy(c => c.Product.ProductID).ToArray();

    // Assert
    Assert.Equal(2, results.Length);
    Assert.Equal(11, results[0].Quantity);
    Assert.Equal(1, results[1].Quantity);
}
...
```

我还需要检查用户是否可以改变主意，从购物车中移除商品。此功能由 `RemoveLine` 方法实现。以下是测试代码：

```csharp
...
[Fact]
public void Can_Remove_Line() {
    // Arrange - 创建一些测试产品
    Product p1 = new Product { ProductID = 1, Name = "P1" };
    Product p2 = new Product { ProductID = 2, Name = "P2" };
    Product p3 = new Product { ProductID = 3, Name = "P3" };

    // Arrange - 创建一个新购物车
    Cart target = new Cart();

    // Arrange - 向购物车添加一些产品
    target.AddItem(p1, 1);
    target.AddItem(p2, 3);
    target.AddItem(p3, 5);
    target.AddItem(p2, 1);

    // Act
    target.RemoveLine(p2);

    // Assert
    Assert.Equal(0, target.Lines.Where(c => c.Product == p2).Count());
    Assert.Equal(2, target.Lines.Count());
}
...
```

接下来要测试的行为是计算购物车中商品总价的能力。以下是此行为的测试代码：

```csharp
...
[Fact]
public void Calculate_Cart_Total() {
    // Arrange - 创建一些测试产品
    Product p1 = new Product { ProductID = 1, Name = "P1", Price = 100M };
    Product p2 = new Product { ProductID = 2, Name = "P2", Price = 50M };

    // Arrange - 创建一个新购物车
    Cart target = new Cart();

    // Act
    target.AddItem(p1, 1);
    target.AddItem(p2, 1);
    target.AddItem(p1, 3);
    decimal result = target.ComputeTotalValue();

    // Assert
    Assert.Equal(450M, result);
}
...
```

最后一个测试很简单。我想确保重置购物车时，其内容能被正确清除。以下是测试代码：

```csharp
...
[Fact]
public void Can_Clear_Contents() {
    // Arrange - 创建一些测试产品
    Product p1 = new Product { ProductID = 1, Name = "P1", Price = 100M };
    Product p2 = new Product { ProductID = 2, Name = "P2", Price = 50M };

    // Arrange - 创建一个新购物车
    Cart target = new Cart();

    // Arrange - 添加一些商品
    target.AddItem(p1, 1);
    target.AddItem(p2, 1);

    // Act - 重置购物车
    target.Clear();

    // Assert
    Assert.Equal(0, target.Lines.Count());
}
...
```

有时，就像本例一样，测试一个类功能所需的代码比类本身更长、更复杂。不要让这阻碍你编写单元测试。简单类中的缺陷可能会产生巨大影响，尤其是像 `Cart` 在示例应用程序中扮演如此重要角色的类。

## 添加“加入购物车”按钮

我需要编辑 `Views/Shared/ProductSummary.cshtml` 分部视图，为产品列表添加按钮。为此，我在 `Infrastructure` 文件夹中添加了一个名为 `UrlExtensions.cs` 的类文件，并定义了清单 9-14 中所示的扩展方法。

```csharp
using Microsoft.AspNetCore.Http;

namespace SportsStore.Infrastructure {
    public static class UrlExtensions {
        public static string PathAndQuery(this HttpRequest request) =>
            request.QueryString.HasValue
```

# Infrastructure 文件夹中的 UrlExtensions.cs 文件

清单 9-14. Infrastructure 文件夹中 UrlExtensions.cs 文件的内容

```csharp
? $"{request.Path}{request.QueryString}"

: request.Path.ToString();

}
```

`PathAndQuery` 扩展方法作用于 `HttpRequest` 类，ASP.NET 使用该类来描述 HTTP 请求。该扩展方法生成一个 URL，浏览器在购物车更新后将返回到该 URL，并考虑查询字符串（如果有的话）。在清单 9-15 中，我将包含该扩展方法的命名空间添加到了视图导入文件中，以便在分部视图中使用它。

清单 9-15. 在 _ViewImports.cshtml 文件中添加命名空间

```cshtml
@using SportsStore.Models

@using SportsStore.Models.ViewModels

@using SportsStore.Infrastructure

@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers

@addTagHelper SportsStore.Infrastructure.*, SportsStore
```

在清单 9-16 中，我更新了描述每个产品的分部视图，使其包含一个“加入购物车”按钮。

清单 9-16. 向 ProductSummary.cshtml 文件视图添加按钮

```cshtml
@model Product

@Model.Name

@Model.Price.ToString("c")

@Model.Description

Add To Cart
```

我添加了一个 `form` 元素，其中包含隐藏的 `input` 元素，用于指定视图模型中的 `ProductID` 值以及购物车更新后浏览器应返回的 URL。`form` 元素和其中一个 `input` 元素是使用内置的标签助手配置的，这是一种生成包含模型值并针对应用程序中控制器和操作的表单的有用方法，如第 24 章所述。另一个 `input` 元素使用我创建的扩展方法来设置返回 URL。我还添加了一个 `button` 元素，用于将表单提交到应用程序。

`注意`

请注意，我将表单元素的 `method` 属性设置为 `post`，这会指示浏览器使用 HTTP `POST` 请求提交表单数据。你可以将其更改为使用 `GET` 方法，但应仔细考虑这样做。HTTP 规范要求 `GET` 请求必须是幂等的，这意味着它们不能引起更改，而将产品添加到购物车绝对是一种更改。关于此主题，我将在第 16 章中进一步说明，包括解释如果忽略幂等 `GET` 请求的要求可能会发生什么。

## 启用会话

我将使用会话状态来存储用户购物车的详细信息，会话状态是存储在服务器上并与用户发出的一系列请求相关联的数据。ASP.NET 提供了多种不同的方式来存储会话状态，包括将其存储在内存中，这也是我将采用的方法。这具有简单性的优点，但意味着当应用程序停止或重新启动时，会话数据会丢失。

第一步是向 SportsStore 应用程序添加一些新的 NuGet 包。清单 9-17 显示了我对 `project.json` 文件所做的添加。

清单 9-17. 在 SportsStore 项目的 project.json 文件中添加包

```json
...

"dependencies": {

"Microsoft.NETCore.App": {

"version": "1.0.0",

"type": "platform"

},

"Microsoft.AspNetCore.Diagnostics": "1.0.0",

"Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",

"Microsoft.AspNetCore.Server.Kestrel": "1.0.0",

"Microsoft.Extensions.Logging.Console": "1.0.0",

"Microsoft.AspNetCore.Razor.Tools": {

"version": "1.0.0-preview2-final",

"type": "build"

},

"Microsoft.AspNetCore.StaticFiles": "1.0.0",

"Microsoft.AspNetCore.Mvc": "1.0.0",

"Microsoft.EntityFrameworkCore.SqlServer": "1.0.0",

"Microsoft.EntityFrameworkCore.Tools": "1.0.0-preview2-final",

"Microsoft.Extensions.Configuration.Json": "1.0.0",

"Microsoft.AspNetCore.Session": "1.0.0",

"Microsoft.Extensions.Caching.Memory": "1.0.0",

"Microsoft.AspNetCore.Http.Extensions": "1.0.0"

},

...
```

启用会话需要在 `Startup` 类中添加服务和中间件，如清单 9-18 所示。

清单 9-18. 在 Startup.cs 文件中启用会话

```csharp
using Microsoft.AspNetCore.Builder;

using Microsoft.AspNetCore.Hosting;

using Microsoft.AspNetCore.Http;

using Microsoft.Extensions.DependencyInjection;

using Microsoft.Extensions.Logging;

using SportsStore.Models;

using Microsoft.Extensions.Configuration;

using Microsoft.EntityFrameworkCore;

namespace SportsStore {

public class Startup {

IConfigurationRoot Configuration;

public Startup(IHostingEnvironment env) {

Configuration = new ConfigurationBuilder()

.SetBasePath(env.ContentRootPath)

.AddJsonFile("appsettings.json").Build();

}

public void ConfigureServices(IServiceCollection services) {

services.AddDbContext(options =>

options.UseSqlServer(

Configuration["Data:SportStoreProducts:ConnectionString"]));

services.AddTransient();

services.AddMvc();

services.AddMemoryCache();

services.AddSession();

}

public void Configure(IApplicationBuilder app,

IHostingEnvironment env, ILoggerFactory loggerFactory) {

app.UseDeveloperExceptionPage();

app.UseStatusCodePages();

app.UseStaticFiles();

app.UseSession();

app.UseMvc(routes => {

// ...为简洁起见，路由配置已省略...

});

SeedData.EnsurePopulated(app);

}

}

}
```

`AddMemoryCache` 方法调用设置了内存数据存储。`AddSession` 方法注册了用于访问会话数据的服务，而 `UseSession` 方法允许会话系统在请求从客户端到达时自动将请求与会话关联起来。

## 实现购物车控制器

我需要一个控制器来处理“添加到购物车”按钮的点击。我在 `Controllers` 文件夹中添加了一个名为 `CartController.cs` 的新类文件，并用它来定义清单 9-19 中所示的类。

```csharp
using System.Linq;

using Microsoft.AspNetCore.Http;

using Microsoft.AspNetCore.Mvc;

using SportsStore.Infrastructure;

using SportsStore.Models;

namespace SportsStore.Controllers {

public class CartController : Controller {

private IProductRepository repository;
```

# CartController 与购物车功能

public CartController(IProductRepository repo) {

repository = repo;

}

public RedirectToActionResult AddToCart(int productId, string returnUrl) {

Product product = repository.Products

.FirstOrDefault(p => p.ProductID == productId);

if (product != null) {

Cart cart = GetCart();

cart.AddItem(product, 1);

SaveCart(cart);

}

return RedirectToAction("Index", new { returnUrl });

}

public RedirectToActionResult RemoveFromCart(int productId,

string returnUrl) {

Product product = repository.Products

.FirstOrDefault(p => p.ProductID == productId);

if (product != null) {

Cart cart = GetCart();

cart.RemoveLine(product);

SaveCart(cart);

}

return RedirectToAction("Index", new { returnUrl });

}

private Cart GetCart() {

Cart cart = HttpContext.Session.GetJson("Cart") ?? new Cart();

return cart;

}

private void SaveCart(Cart cart) {

HttpContext.Session.SetJson("Cart", cart);

}

}

}

清单 9-19. Controllers 文件夹中 `CartController.cs` 文件的内容

关于这个控制器，有几点需要注意。首先，我使用 ASP.NET 会话状态功能来存储和检索 `Cart` 对象，这也是 `GetCart` 方法的目的。我在上一节中注册的中间件使用 Cookie 或 URL 重写将来自用户的多个请求关联起来，形成一个单一的浏览会话。一个相关的功能是会话状态，它将数据与会话关联起来。这对于 `Cart` 类来说非常理想：我希望每个用户都有自己的购物车，并且希望购物车在请求之间保持持久性。与会话关联的数据在会话过期时（通常是因为用户有一段时间没有发出请求）会被删除，这意味着我不需要管理 `Cart` 对象的存储或生命周期。

对于 `AddToCart` 和 `RemoveFromCart` 操作方法，我使用的参数名称与 `ProductSummary.cshtml` 视图中创建的 HTML 表单中的 `input` 元素相匹配。这使得 MVC 能够将传入的表单 `POST` 变量与这些参数关联起来，意味着我不需要自己处理表单。这被称为模型绑定，是简化控制器类的强大工具，我将在第 26 章中解释。

## 定义会话状态扩展方法

ASP.NET Core 中的会话状态功能仅存储 `int`、`string` 和 `byte[]` 类型的值。由于我想存储一个 `Cart` 对象，我需要为 `ISession` 接口定义扩展方法，该接口提供对会话状态数据的访问，以便将 `Cart` 对象序列化为 JSON 并转换回来。我在 `Infrastructure` 文件夹中添加了一个名为 `SessionExtensions.cs` 的类文件，并定义了清单 9-20 中所示的扩展方法。

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Http.Features;
using Newtonsoft.Json;

namespace SportsStore.Infrastructure {
    public static class SessionExtensions {
        public static void SetJson(this ISession session, string key, object value) {
            session.SetString(key, JsonConvert.SerializeObject(value));
        }

        public static T GetJson<T>(this ISession session, string key) {
            var sessionData = session.GetString(key);
            return sessionData == null
                ? default(T) : JsonConvert.DeserializeObject<T>(sessionData);
        }
    }
}
```

清单 9-20. Infrastructure 文件夹中 `SessionExtensions.cs` 文件的内容

这些方法依赖于 Json.Net 包将对象序列化为 JavaScript 对象表示法格式，你将在第 20 章中再次遇到它。Json.Net 包不需要添加到 `package.json` 文件中，因为 MVC 已经在后台使用它来提供 JSON 辅助功能，如第 21 章所述。（有关直接使用 Json.Net 的信息，请参见 [`www.newtonsoft.com/json`](http://www.newtonsoft.com/json)）。

这些扩展方法使得存储和检索 `Cart` 对象变得容易。为了在控制器中将 `Cart` 添加到会话状态，我进行了如下赋值：

```csharp
...
HttpContext.Session.SetJson("Cart", cart);
...
```

`HttpContext` 属性由 `Controller` 基类提供（控制器通常派生自该类），并返回一个 `HttpContext` 对象，该对象提供有关已接收请求和正在准备的响应的上下文数据。`HttpContext.Session` 属性返回一个实现 `ISession` 接口的对象，我正是在这个类型上定义了 `SetJson` 方法，该方法接受指定键和将添加到会话状态的对象的参数。扩展方法序列化该对象，并使用 `ISession` 接口提供的底层功能将其添加到会话状态。

为了再次检索 `Cart`，我使用另一个扩展方法，指定相同的键，如下所示：

```csharp
...
Cart cart = HttpContext.Session.GetJson<Cart>("Cart");
...
```

类型参数让我能够指定期望检索的类型，该类型在反序列化过程中使用。

## 显示购物车内容

关于 `Cart` 控制器的最后一点是，`AddToCart` 和 `RemoveFromCart` 方法都调用了 `RedirectToAction` 方法。这会向客户端浏览器发送一个 HTTP 重定向指令，要求浏览器请求一个新的 URL。在本例中，我要求浏览器请求一个将调用 `Cart` 控制器的 `Index` 操作方法的 URL。

我将实现 `Index` 方法，并用它来显示 `Cart` 的内容。如果你回顾图 9-7，就会看到这是用户点击“添加到购物车”按钮时的工作流程。

我需要向显示购物车内容的视图传递两条信息：`Cart` 对象和用户点击“继续购物”按钮时要显示的 URL。我在 `SportsStore` 项目的 `Models/ViewModels` 文件夹中创建了一个名为 `CartIndexViewModel.cs` 的新类文件，并用它来定义清单 9-21 中所示的类。

```csharp
using SportsStore.Models;

namespace SportsStore.Models.ViewModels {
    public class CartIndexViewModel {
        public Cart Cart { get; set; }
        public string ReturnUrl { get; set; }
    }
}
```

清单 9-21. Models/ViewModels 文件夹中 `CartIndexViewModel.cs` 文件的内容

现在有了视图模型，我可以在 `Cart` 控制器类中实现 `Index` 操作方法，如清单 9-22 所示。

```csharp
using System.Linq;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using SportsStore.Infrastructure;
using SportsStore.Models;
using SportsStore.Models.ViewModels;

namespace SportsStore.Controllers {
    public class CartController : Controller {
```

private `IProductRepository` repository;

public `CartController`(`IProductRepository` repo) {

repository = repo;

}

public `ViewResult` `Index`(string returnUrl) {

return `View`(new `CartIndexViewModel` {

Cart = `GetCart`(),

ReturnUrl = returnUrl

});

}

// ...为简洁起见，省略了其他方法...

}

}

清单 9-22.

在 `CartController.cs` 文件中实现 `Index` 操作方法

`Index`操作从会话状态中检索`Cart`对象，并用它创建一个`CartIndexViewModel`对象，然后将其传递给`View`方法作为视图模型。

显示购物车内容的最后一步是创建`Index`操作将渲染的视图。我创建了`Views/Cart`文件夹，并在其中添加了一个名为`Index.cshtml`的 Razor 视图文件，其标记如清单 9-23 所示。

```
@model CartIndexViewModel

您的购物车

数量

商品

价格

小计

@foreach (var line in Model.Cart.Lines) {

@line.Quantity

@line.Product.Name

@line.Product.Price.ToString("c")

@((line.Quantity * line.Product.Price).ToString("c"))

}

总计：

@Model.Cart.ComputeTotalValue().ToString("c")

继续购物
```

清单 9-23.

`Views/Cart` 文件夹中 `Index.cshtml` 文件的内容

该视图枚举购物车中的行，并为每一行向 HTML 表格中添加行，同时显示每行总价和购物车总价。我为元素分配的类对应于 Bootstrap 的表格和文本对齐样式。

结果是购物车的基本功能已经就位。首先，商品会与“添加到购物车”按钮一起列出，如图 9-8 所示。

![A338050_6_En_9_Fig8_HTML.jpg](img/A338050_6_En_9_Fig8_HTML.jpg)

图 9-8.

“添加到购物车”按钮

其次，当用户点击“添加到购物车”按钮时，相应的商品会被添加到购物车中，并显示购物车摘要，如图 9-9 所示。点击“继续购物”按钮会使用户返回到他们之前所在的商品页面。

![A338050_6_En_9_Fig9_HTML.jpg](img/A338050_6_En_9_Fig9_HTML.jpg)

图 9-9.

显示购物车内容

## 本章小结

在本章中，我开始充实 SportsStore 应用中面向客户的部分。我提供了用户按类别导航的方式，并搭建了将商品添加到购物车的基本模块。我还有更多工作要做，将在下一章继续开发该应用。

# 10. SportsStore：完成购物车功能

在本章中，我继续构建 SportsStore 示例应用。在上一章中，我添加了对购物车的基本支持，现在我将改进并完善该功能。

## 使用服务优化购物车模型

我在上一章中定义了一个`Cart`模型类，并演示了如何使用会话功能存储它，从而允许用户构建一组待购买的商品。管理`Cart`类持久化的责任落在了`Cart`控制器上，它显式定义了获取和存储`Cart`对象的方法。

这种方法的问题在于，我必须在任何使用`Cart`对象的组件中重复获取和存储`Cart`对象的代码。在本节中，我将使用位于 ASP.NET Core 核心的服务功能来简化`Cart`对象的管理方式，使`Cart`控制器等各个组件无需直接处理这些细节。

服务最常用于向依赖它们的组件隐藏接口实现细节。当我在`IProductRepository`接口创建服务时，你已经看到了一个例子，这使我能够无缝地用 Entity Framework Core 仓库替换虚假仓库类。但服务也可以用来解决许多其他问题，并且可以用来塑造和重塑应用程序，即使你正在处理像`Cart`这样的具体类。

### 创建具有存储感知能力的购物车类

整理`Cart`类使用方式的第一步是创建一个知道如何使用会话状态存储自身的子类。我在`Models`文件夹中添加了一个名为`SessionCart.cs`的类文件，并用它来定义清单 10-1 中所示的类。

```
using System;

using Microsoft.AspNetCore.Http;

using Microsoft.Extensions.DependencyInjection;

using Newtonsoft.Json;

using SportsStore.Infrastructure;

namespace SportsStore.Models {

public class SessionCart : Cart {

public static Cart GetCart(IServiceProvider services) {

ISession session = services.GetRequiredService<IHttpContextAccessor>()?

.HttpContext.Session;

SessionCart cart = session?.GetJson<SessionCart>("Cart")

?? new SessionCart();

cart.Session = session;

return cart;

}

[JsonIgnore]

public ISession Session { get; set; }

public override void AddItem(Product product, int quantity) {

base.AddItem(product, quantity);

Session.SetJson("Cart", this);

}

public override void RemoveLine(Product product) {

base.RemoveLine(product);

Session.SetJson("Cart", this);

}

public override void Clear() {

base.Clear();

Session.Remove("Cart");

}

}

}
```

清单 10-1.

`Models` 文件夹中 `SessionCart.cs` 文件的内容

`SessionCart`类继承自`Cart`类，并重写了`AddItem`、`RemoveLine`和`Clear`方法，使它们先调用基类实现，然后使用我在第 9 章中定义的`ISession`接口扩展方法将会话更新后的状态存储起来。静态`GetCart`方法是一个工厂方法，用于创建`SessionCart`对象并为它们提供`ISession`对象，以便它们能够存储自身。

### 获取 `ISession` 对象

获取 `ISession` 对象的过程稍显复杂。我必须先获取 `IHttpContextAccessor` 服务的实例，通过它才能访问 `HttpContext` 对象，进而获得 `ISession`。之所以需要这种迂回的方式，是因为会话并未作为常规服务提供。

## 注册服务

下一步是为 `Cart` 类创建服务。我的目标是让 `SessionCart` 对象来满足对 `Cart` 对象的请求，这些对象将无缝地自行存储。清单 10-2 展示了如何创建该服务。

```
...

public void ConfigureServices(IServiceCollection services) {

    services.AddDbContext(options =>

        options.UseSqlServer(

            Configuration["Data:SportStoreProducts:ConnectionString"]));

    services.AddTransient<IProductRepository, EFProductRepository>();

    services.AddScoped(sp => SessionCart.GetCart(sp));

    services.AddSingleton<IHttpContextAccessor, HttpContextAccessor>();

    services.AddMvc();

    services.AddMemoryCache();

    services.AddSession();

}

...
```

清单 10-2.

在 `Startup.cs` 文件中创建购物车服务

# 购物车服务与功能实现

`AddScoped` 方法指定应使用同一个对象来满足对 `Cart` 实例的相关请求。请求之间的关联方式可以配置，但默认情况下，这意味着处理同一 HTTP 请求的组件所需的任何 `Cart` 都将收到同一个对象。

与为仓储提供类型映射不同，我在这里为 `AddScoped` 方法指定了一个 lambda 表达式，该表达式将被调用来满足 `Cart` 请求。该表达式接收已注册的服务集合，并将该集合传递给 `SessionCart` 类的 `GetCart` 方法。结果是，对 `Cart` 服务的请求将通过创建 `SessionCart` 对象来处理，这些对象在修改时会将自己序列化为会话数据。

我还使用 `AddSingleton` 方法添加了一个服务，该方法指定始终使用同一个对象。我创建的这个服务告诉 MVC，在需要 `IHttpContextAccessor` 接口的实现时，应使用 `HttpContextAccessor` 类。这个服务是必需的，这样我才能在清单 10-1 的 `SessionCart` 类中访问当前会话。

## 简化购物车控制器

创建此类服务的好处在于，它可以简化使用 `Cart` 对象的控制器。在清单 10-3 中，我重新编写了 `CartController` 类，以利用这个新服务。

```csharp
using System.Linq;
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
using SportsStore.Models.ViewModels;

namespace SportsStore.Controllers {
    public class CartController : Controller {
        private IProductRepository repository;
        private Cart cart;

        public CartController(IProductRepository repo, Cart cartService) {
            repository = repo;
            cart = cartService;
        }

        public ViewResult Index(string returnUrl) {
            return View(new CartIndexViewModel {
                Cart = cart,
                ReturnUrl = returnUrl
            });
        }

        public RedirectToActionResult AddToCart(int productId, string returnUrl) {
            Product product = repository.Products
                .FirstOrDefault(p => p.ProductID == productId);
            if (product != null) {
                cart.AddItem(product, 1);
            }
            return RedirectToAction("Index", new { returnUrl });
        }

        public RedirectToActionResult RemoveFromCart(int productId,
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

清单 10-3. 在 `CartController.cs` 文件中使用购物车服务

`CartController` 类通过声明构造函数参数来表明它需要一个 `Cart` 对象，这使我能够移除那些从会话中读写数据的方法以及更新写入所需的步骤。结果得到一个更简单的控制器，它专注于在应用程序中的角色，而无需担心 `Cart` 对象是如何创建或持久化的。而且，由于服务在整个应用程序中可用，任何组件都可以使用相同的技术获取用户的购物车。

## 完成购物车功能

现在我已经引入了 `Cart` 服务，是时候通过添加两个新功能来完成购物车功能了。第一个功能允许顾客从购物车中移除商品。第二个功能将在页面顶部显示购物车摘要。

### 从购物车中移除商品

我已经在控制器中定义并测试了 `RemoveFromCart` 操作方法，因此让顾客移除商品只需在视图中公开此方法即可。我将在购物车摘要的每一行中添加一个“移除”按钮来实现。清单 10-4 显示了对 `Views/Cart/Index.cshtml` 的更改。

```html
@model CartIndexViewModel

<h2>您的购物车</h2>
<table>
    <thead>
        <tr>
            <th>数量</th>
            <th>商品</th>
            <th>价格</th>
            <th>小计</th>
            <th></th>
        </tr>
    </thead>
    <tbody>
        @foreach (var line in Model.Cart.Lines) {
            <tr>
                <td>@line.Quantity</td>
                <td>@line.Product.Name</td>
                <td>@line.Product.Price.ToString("c")</td>
                <td>@((line.Quantity * line.Product.Price).ToString("c"))</td>
                <td>
                    <form asp-action="RemoveFromCart" method="post">
                        <input type="hidden" name="productId" value="@line.Product.ProductID" />
                        <input type="hidden" name="returnUrl" value="@Model.ReturnUrl" />
                        <button type="submit" class="btn btn-sm btn-danger">移除</button>
                    </form>
                </td>
            </tr>
        }
    </tbody>
    <tfoot>
        <tr>
            <td colspan="4" class="text-right">总计：</td>
            <td>@Model.Cart.ComputeTotalValue().ToString("c")</td>
        </tr>
    </tfoot>
</table>
<a href="@Model.ReturnUrl" class="btn btn-primary">继续购物</a>
```

清单 10-4. 在 `Views/Cart` 文件夹的 `Index.cshtml` 文件中引入移除按钮

我在表格的每一行中添加了一个新列，其中包含一个 `form` 表单，表单内包含隐藏的 `input` 元素，用于指定要移除的商品和返回 URL，以及一个提交表单的按钮。

您可以通过运行应用程序并向购物车添加商品来查看“移除”按钮的效果。请记住，购物车已经包含了移除功能，您可以通过点击其中一个新按钮来测试，如图 10-1 所示。

![A338050_6_En_10_Fig1_HTML.jpg](img/A338050_6_En_10_Fig1_HTML.jpg)

**图 10-1.** 从购物车中移除商品

### 添加购物车摘要小部件

我的购物车功能可能已经可以运行，但它在界面中的集成方式存在一个问题。顾客只能通过查看购物车摘要屏幕来了解购物车中的内容。而他们只有向购物车添加新商品后才能查看购物车摘要屏幕。

为了解决这个问题，我将添加一个小部件，用于汇总购物车内容，并且可以点击它来在整个应用程序中显示购物车内容。我将采用与添加导航小部件类似的方式来实现——作为一个视图组件，其输出可以包含在 Razor 共享布局中。

#### 添加 Font Awesome 包

作为购物车摘要的一部分，我将显示一个允许用户结账的按钮。我不想在按钮中显示“结账”字样，而是想使用一个购物车图标。由于我没有艺术天赋，我将使用 Font Awesome 包，这是一套优秀的开源图标集，以字体形式集成到应用程序中，字体中的每个字符都是一个不同的图像。您可以在 [http://fortawesome.github.io/Font-Awesome](http://fortawesome.github.io/Font-Awesome) 了解更多关于 Font Awesome 的信息，包括查看其中包含的图标。

我选择了 SportsStore 项目，并单击解决方案资源管理器顶部的“显示所有文件”按钮，以显示 `bower.json` 文件。然后，我将 Font Awesome 包添加到 `dependencies` 部分，如清单 10-5 所示。

```json
{
    "name": "asp.net",
    "private": true,
    "dependencies": {
        "bootstrap": "3.3.6",
        "fontawesome": "4.6.3"
    }
}
```

清单 10-5. 在 `bower.json` 文件中添加 Font Awesome 包

当 `bower.json` 文件被保存时，Visual Studio 会使用 Bower 在 `www/lib/fontawesome` 文件夹中下载并安装 Font Awesome 包。

## 创建视图组件类和视图

我在 `Components` 文件夹中添加了一个名为 `CartSummaryViewComponent.cs` 的类文件，并用它来定义清单 10-6 中所示的视图组件。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;

namespace SportsStore.Components {
    public class CartSummaryViewComponent : ViewComponent {
        private Cart cart;
        public CartSummaryViewComponent(Cart cartService) {
            cart = cartService;
        }
        public IViewComponentResult Invoke() {
            return View(cart);
        }
    }
}
```

清单 10-6. `Components` 文件夹中 `CartSummaryViewComponent.cs` 文件的内容

这个视图组件能够利用我在本章前面创建的服务，以便接收一个 `Cart` 对象作为构造函数参数。结果是一个简单的视图组件类，它将 `Cart` 传递给 `View` 方法，以生成将包含在布局中的 HTML 片段。为了创建布局，我创建了 `Views/Shared/Components/CartSummary` 文件夹，在其中添加了一个名为 `Default.cshtml` 的 Razor 视图文件，并添加了清单 10-7 中所示的标记。

```cshtml
@model Cart

@if (Model.Lines.Count() > 0) {
    <a class="btn btn-link" asp-action="Index" asp-controller="Cart">
        <i class="fa fa-shopping-cart"></i>
        您的购物车：
        @Model.Lines.Sum(x => x.Quantity) 件商品
        @Model.ComputeTotalValue().ToString("c")
    </a>
}
```

清单 10-7. `Views/Shared/Components/CartSummary` 文件夹中 `Default.cshtml` 文件的内容

该视图显示一个带有 Font Awesome 购物车图标的按钮，如果购物车中有商品，则会提供一个快照，详细说明商品数量及其总价值。现在我已经有了一个视图组件和一个视图，我可以修改共享布局，以便购物车摘要包含在应用程序控制器生成的响应中，如清单 10-8 所示。

```cshtml
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>SportsStore</title>
</head>
<body>
    <div class="navbar navbar-inverse bg-inverse">
        <a class="navbar-brand" href="#">SPORTS STORE</a>
        <div class="pull-right">
            @await Component.InvokeAsync("CartSummary")
        </div>
    </div>
    <div class="row m-1">
        <div class="col-3">
            @await Component.InvokeAsync("NavigationMenu")
        </div>
        <div class="col-9">
            @RenderBody()
        </div>
    </div>
</body>
</html>
```

清单 10-8. 在 `_Layout.cshtml` 文件中添加购物车摘要

您可以通过启动应用程序来查看购物车摘要。当购物车为空时，仅显示结账按钮。如果您向购物车添加商品，则会显示商品数量及其总价，如图 10-2 所示。通过这一添加，顾客可以了解购物车中的内容，并有一个明确的方式从商店结账。

![A338050_6_En_10_Fig2_HTML.jpg](img/A338050_6_En_10_Fig2_HTML.jpg)

图 10-2. 显示购物车摘要

## 提交订单

我现在已经完成了 SportsStore 中最终的客户功能：能够结账并完成订单。在接下来的部分中，我将扩展领域模型以支持捕获用户的配送详细信息，并添加应用程序支持来处理这些详细信息。

## 创建模型类

我在 `Models` 文件夹中添加了一个名为 `Order.cs` 的类文件，并编辑其内容以匹配清单 10-9 所示。这个类将用于表示客户的配送详细信息。

```csharp
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc.ModelBinding;

namespace SportsStore.Models {
    public class Order {
        [BindNever]
        public int OrderID { get; set; }

        [BindNever]
        public ICollection<CartLine> Lines { get; set; }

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

清单 10-9. `Models` 文件夹中 `Order.cs` 文件的内容

我使用了 `System.ComponentModel.DataAnnotations` 命名空间中的验证属性，就像我在第 2 章中所做的那样。我将在第 27 章中进一步描述验证。

我还使用了 `BindNever` 属性，它可以防止用户在 HTTP 请求中为这些属性提供值。这是模型绑定系统的一个特性，我将在第 26 章中描述。

### 添加结账流程

目标是让用户能够输入他们的配送详细信息并提交订单。首先，我需要向购物车摘要视图添加一个结账按钮。清单 10-10 显示了我对 `Views/Cart/Index.cshtml` 文件所做的更改。

```cshtml
...
<a class="btn btn-primary" asp-action="Checkout" asp-controller="Order">
    立即结账
</a>
...
```

清单 10-10. 在 `Views/Cart` 文件夹的 `Index.cshtml` 文件中添加立即结账按钮

此更改生成了一个链接，我已将其样式设置为按钮，点击该链接将调用 `Order` 控制器的 `Checkout` 操作方法，我将在下一节中创建该控制器。您可以在图 10-3 中看到此按钮的外观。

![A338050_6_En_10_Fig3_HTML.jpg](img/A338050_6_En_10_Fig3_HTML.jpg)

图 10-3. 结账按钮

我现在需要定义 `Order` 控制器。我在 `Controllers` 文件夹中添加了一个名为 `OrderController.cs` 的类文件，并用它来定义清单 10-11 中所示的类。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;

namespace SportsStore.Controllers {
    public class OrderController : Controller {
        public ViewResult Checkout() => View(new Order());
    }
}
```

清单 10-11. `Controllers` 文件夹中 `OrderController.cs` 文件的内容

`Checkout` 方法返回默认视图，并传递一个新的 `Order` 对象作为视图模型。为了创建视图，我创建了 `Views/Order` 文件夹，并添加了一个名为 `Checkout.cshtml` 的 Razor 视图文件，其标记如清单 10-12 所示。

```cshtml
@model Order

<h2>立即结账</h2>
<p>请输入您的详细信息，我们将立即发货！</p>

<h3>收货信息</h3>
<div class="form-group">
    <label>姓名：</label>
    <input asp-for="Name" class="form-control" />
</div>
<h3>地址</h3>
<div class="form-group">
    <label>地址行 1：</label>
    <input asp-for="Line1" class="form-control" />
</div>
<div class="form-group">
    <label>地址行 2：</label>
    <input asp-for="Line2" class="form-control" />
</div>
<div class="form-group">
    <label>地址行 3：</label>
    <input asp-for="Line3" class="form-control" />
</div>
<div class="form-group">
    <label>城市：</label>
    <input asp-for="City" class="form-control" />
</div>
<div class="form-group">
    <label>州/省：</label>
    <input asp-for="State" class="form-control" />
</div>
<div class="form-group">
    <label>邮政编码：</label>
    <input asp-for="Zip" class="form-control" />
</div>
<div class="form-group">
    <label>国家：</label>
    <input asp-for="Country" class="form-control" />
</div>
<h3>选项</h3>
<div class="checkbox">
    <label>
        <input asp-for="GiftWrap" /> 将这些商品作为礼物包装
    </label>
</div>
```

清单 10-12. `Views/Order` 文件夹中 `Checkout.cshtml` 文件的内容

对于模型中的每个属性，我都创建了一个`label`和`input`元素来捕获用户输入，并使用 Bootstrap 进行格式化。`input`元素上的`asp-for`属性由内置的标记助手处理，该助手根据指定的模型属性生成`type`、`id`、`name`和`value`属性，如第 24 章所述。

您可以通过启动应用程序、点击页面顶部的购物车按钮，然后点击结账按钮来查看新操作方法和视图的效果，如图 10-4 所示。您也可以通过请求`/Cart/Checkout` URL 来访问此页面。

![A338050_6_En_10_Fig4_HTML.jpg](img/A338050_6_En_10_Fig4_HTML.jpg)

图 10-4. 配送详情表单

## 实现订单处理

我将通过将订单写入数据库来处理订单。当然，大多数电子商务网站不会仅仅止步于此，而且我也没有提供对信用卡或其他支付方式的支持。但我想将重点放在 MVC 上，因此简单的数据库条目就足够了。

### 扩展数据库

一旦我在第 8 章中创建的基本管道就绪，向数据库添加新类型的模型就很简单了。首先，我向数据库上下文类添加了一个新属性，如代码清单 10-13 所示。

```csharp
using Microsoft.EntityFrameworkCore;

namespace SportsStore.Models {

public class ApplicationDbContext : DbContext {

public ApplicationDbContext(DbContextOptions options)

: base(options) { }

public DbSet Products { get; set; }

public DbSet Orders { get; set; }

}

}
```

代码清单 10-13. 在`ApplicationDbContext.cs`文件中添加属性

这一更改足以作为 Entity Framework Core 创建数据库迁移的基础，该迁移将允许`Order`对象存储在数据库中。要创建迁移，请从“工具”➤“NuGet 包管理器”菜单中打开“包管理器控制台”，然后运行以下命令：

```
Add-Migration Orders
```

此命令指示 EF Core 对应用程序进行新的快照，计算出它与先前数据库版本的不同之处，并生成一个名为`Orders`的新迁移。要更新数据库架构，请运行以下命令：

```
Update-Database
```

### 重置数据库

当您频繁更改模型时，迁移和数据库架构迟早会不同步。最简单的做法是删除数据库并重新开始。当然，这仅适用于开发阶段，因为您将丢失已存储的所有数据。

从 Visual Studio 的“视图”菜单中选择“SQL Server 对象资源管理器”项，然后单击“添加 SQL Server”按钮。在“服务器名称”字段中输入`(localdb)\mssqllocaldb`，然后单击“连接”按钮。SQL Server 对象资源管理器窗口中将出现一个新项，您可以展开它以查看已创建的 LocalDB 数据库。右键单击要删除的数据库，然后从弹出菜单中选择“删除”。选中关闭现有连接的选项，然后单击“确定”按钮删除数据库。

删除数据库后，从包管理器控制台运行以下命令以创建数据库并应用您已创建的迁移：

```
Update-Database
```

这将重置数据库，使其准确反映您的模型，并允许您继续开发应用程序。

### 创建订单仓库

我将遵循为产品仓库使用的相同模式来提供对`Order`对象的访问。我在`Models`文件夹中添加了一个名为`IOrderRepository.cs`的类文件，并用它来定义代码清单 10-14 中所示的接口。

```csharp
using System.Collections.Generic;

namespace SportsStore.Models {

public interface IOrderRepository {

IEnumerable Orders { get; }

void SaveOrder(Order order);

}

}
```

代码清单 10-14. `Models`文件夹中`IOrderRepository.cs`文件的内容

为了实现订单仓库接口，我在`Models`文件夹中添加了一个名为`EFOrderRepository.cs`的类文件，并定义了代码清单 10-15 中所示的类。

```csharp
using System.Collections.Generic;

using Microsoft.EntityFrameworkCore;

using System.Linq;

namespace SportsStore.Models {

public class EFOrderRepository : IOrderRepository {

private ApplicationDbContext context;

public EFOrderRepository(ApplicationDbContext ctx) {

context = ctx;

}

public IEnumerable Orders => context.Orders

.Include(o => o.Lines)

.ThenInclude(l => l.Product);

public void SaveOrder(Order order) {

context.AttachRange(order.Lines.Select(l => l.Product));

if (order.OrderID == 0) {

context.Orders.Add(order);

}

context.SaveChanges();

}

}

}
```

代码清单 10-15. `Models`文件夹中`EFOrderRepository.cs`文件的内容

此类使用 Entity Framework Core 实现`IOrderRepository`，允许检索已存储的`Order`对象集，并创建或更改订单。

#### 理解订单仓库

在代码清单 10-15 中实现订单仓库需要额外做一些工作。如果相关数据跨多个表，Entity Framework Core 需要指令来加载这些数据。在清单中，我使用了`Include`和`ThenInclude`方法来指定：当从数据库读取`Order`对象时，与`Lines`属性关联的集合以及与该集合中每个对象关联的每个`Product`对象也应被加载：

```csharp
...

public IEnumerable Orders => context.Orders

.Include(o => o.Lines)

.ThenInclude(l => l.Product);

...
```

这确保了我能接收到所需的所有数据对象，而无需直接执行查询并组装数据。

当我在数据库中存储`Order`对象时，还需要一个额外的步骤。当用户的购物车数据从会话存储中反序列化时，JSON 包会创建新的对象，这些对象对于 Entity Framework Core 来说是未知的，然后 EF Core 会尝试将所有对象写入数据库。对于`Product`对象，这意味着 EF Core 会尝试写入已经存储过的对象，从而导致错误。为了避免此问题，我通知 Entity Framework Core 这些对象已存在，并且除非被修改，否则不应存储到数据库中，如下所示：

```csharp
...

context.AttachRange(order.Lines.Select(l => l.Product));

...
```

这确保了 EF Core 不会尝试写入与`Order`对象关联的反序列化后的`Product`对象。

在代码清单 10-16 中，我在`Startup`类的`ConfigureServices`方法中将订单仓库注册为服务。

```csharp
...

public void ConfigureServices(IServiceCollection services) {

services.AddDbContext(options =>

options.UseSqlServer(

Configuration["Data:SportStoreProducts:ConnectionString"]));

services.AddTransient();

services.AddScoped(sp => SessionCart.GetCart(sp));

services.AddSingleton();

services.AddTransient();

services.AddMvc();

services.AddMemoryCache();

services.AddSession();

}

...
```

### 完成订单控制器

为了完成 `OrderController` 类，我需要修改构造函数，使其接收处理订单所需的服务，并添加一个新的操作方法，当用户单击“完成订单”按钮时，该方法将处理 HTTP 表单 `POST` 请求。代码清单 10-17 显示了这两项更改。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
using System.Linq;

namespace SportsStore.Controllers {
    public class OrderController : Controller {
        private IOrderRepository repository;
        private Cart cart;

        public OrderController(IOrderRepository repoService, Cart cartService) {
            repository = repoService;
            cart = cartService;
        }

        public ViewResult Checkout() => View(new Order());

        [HttpPost]
        public IActionResult Checkout(Order order) {
            if (cart.Lines.Count() == 0) {
                ModelState.AddModelError("", "抱歉，您的购物车是空的！");
            }
            if (ModelState.IsValid) {
                order.Lines = cart.Lines.ToArray();
                repository.SaveOrder(order);
                return RedirectToAction(nameof(Completed));
            } else {
                return View(order);
            }
        }

        public ViewResult Completed() {
            cart.Clear();
            return View();
        }
    }
}
```

清单 10-17. 在 `OrderController.cs` 文件中完成控制器

`Checkout` 操作方法使用了 `HttpPost` 特性进行修饰，这意味着它将在 `POST` 请求时被调用——在本例中，即用户提交表单时。我再次依赖模型绑定系统，以便能够接收 `Order` 对象，然后使用 `Cart` 中的数据完善该对象，并将其存储在仓库中。

MVC 会检查我通过数据注解特性应用于 `Order` 类的验证约束，任何验证问题都会通过 `ModelState` 属性传递给操作方法。我可以通过检查 `ModelState.IsValid` 属性来查看是否存在问题。如果购物车中没有商品，我会调用 `ModelState.AddModelError` 方法来注册一条错误消息。稍后我将解释如何显示此类错误，并且在第 27 章和第 28 章中，我还会详细介绍模型绑定和验证。

### 单元测试：订单处理

为了对 `OrderController` 类执行单元测试，我需要测试 `Checkout` 方法的 `POST` 版本的行为。虽然该方法看起来简短，但 MVC 模型绑定的使用意味着幕后有很多需要测试的逻辑。

只有当购物车中有商品且客户提供了有效的配送详情时，我才希望处理订单。在所有其他情况下，应向客户显示错误。以下是第一个测试方法，我在 `SportsStore.Tests` 项目中名为 `OrderControllerTests.cs` 的类文件中定义了它：

```csharp
using Microsoft.AspNetCore.Mvc;
using Moq;
using SportsStore.Controllers;
using SportsStore.Models;
using Xunit;

namespace SportsStore.Tests {
    public class OrderControllerTests {
        [Fact]
        public void Cannot_Checkout_Empty_Cart() {
            // 安排 - 创建模拟仓库
            Mock<IOrderRepository> mock = new Mock<IOrderRepository>();
            // 安排 - 创建空购物车
            Cart cart = new Cart();
            // 安排 - 创建订单
            Order order = new Order();
            // 安排 - 创建控制器实例
            OrderController target = new OrderController(mock.Object, cart);

            // 执行
            ViewResult result = target.Checkout(order) as ViewResult;

            // 断言 - 检查订单未被存储
            mock.Verify(m => m.SaveOrder(It.IsAny<Order>()), Times.Never);
            // 断言 - 检查方法返回的是默认视图
            Assert.True(string.IsNullOrEmpty(result.ViewName));
            // 断言 - 检查我向视图传递了无效模型
            Assert.False(result.ViewData.ModelState.IsValid);
        }
    }
}
```

此测试确保我无法使用空购物车进行结算。我通过以下方式进行检查：确保从未调用模拟的 `IOrderRepository` 实现的 `SaveOrder` 方法，确保方法返回的视图是默认视图（该视图将重新显示客户输入的数据，并让他们有机会更正），以及确保传递给视图的模型状态已被标记为无效。这看起来可能是一组多重保险的断言，但我需要全部三个断言来确保行为正确。下一个测试方法的工作方式大致相同，但会向视图模型注入一个错误，以模拟模型绑定器报告的问题（在生产环境中，当客户输入无效配送数据时会发生这种情况）：

```csharp
[Fact]
public void Cannot_Checkout_Invalid_ShippingDetails() {
    // 安排 - 创建模拟订单仓库
    Mock<IOrderRepository> mock = new Mock<IOrderRepository>();
    // 安排 - 创建包含一件商品的购物车
    Cart cart = new Cart();
    cart.AddItem(new Product(), 1);
    // 安排 - 创建控制器实例
    OrderController target = new OrderController(mock.Object, cart);
    // 安排 - 向模型添加错误
    target.ModelState.AddModelError("error", "error");

    // 执行 - 尝试结算
    ViewResult result = target.Checkout(new Order()) as ViewResult;

    // 断言 - 检查订单未被传递存储
    mock.Verify(m => m.SaveOrder(It.IsAny<Order>()), Times.Never);
    // 断言 - 检查方法返回的是默认视图
    Assert.True(string.IsNullOrEmpty(result.ViewName));
    // 断言 - 检查我向视图传递了无效模型
    Assert.False(result.ViewData.ModelState.IsValid);
}
```

在确定了空购物车或无效详情会阻止订单处理后，我需要确保在适当的情况下处理订单。以下是测试：

```csharp
[Fact]
public void Can_Checkout_And_Submit_Order() {
    // 安排 - 创建模拟订单仓库
    Mock<IOrderRepository> mock = new Mock<IOrderRepository>();
    // 安排 - 创建包含一件商品的购物车
    Cart cart = new Cart();
    cart.AddItem(new Product(), 1);
    // 安排 - 创建控制器实例
    OrderController target = new OrderController(mock.Object, cart);

    // 执行 - 尝试结算
    RedirectToActionResult result =
        target.Checkout(new Order()) as RedirectToActionResult;

    // 断言 - 检查订单已被存储
    mock.Verify(m => m.SaveOrder(It.IsAny<Order>()), Times.Once);
    // 断言 - 检查方法重定向到 Completed 操作
```

Assert.Equal("Completed", result.ActionName);

}

...

```

我不需要测试我能否识别有效的配送详情。模型绑定器会使用应用于 `Order` 类属性的特性自动为我处理此问题。

## 显示验证错误

MVC 将使用应用于 `Order` 类的验证特性来验证用户数据。但是，我需要做一个简单的更改来显示任何问题。这依赖于另一个内置的标记帮助程序，它会检查用户提供数据的验证状态，并为发现的每个问题添加警告消息。清单 10-18 显示了向 `Checkout.cshtml` 文件添加一个将由标记帮助程序处理的 HTML 元素。

```html
@model Order

立即结算

请输入您的详细信息，我们将立即发货！

收货地址

...

```

清单 10-18. 向 `Checkout.cshtml` 文件添加验证摘要

通过这个简单的更改，验证错误会报告给用户。要查看效果，请转到 `/Order/Checkout` URL，并尝试在不选择任何产品或填写任何配送详情的情况下进行结算，如图 10-5 所示。生成这些消息的标记帮助程序是模型验证系统的一部分，我将在第 27 章中详细描述。

![A338050_6_En_10_Fig5_HTML.jpg](img/A338050_6_En_10_Fig5_HTML.jpg)

图 10-5. 显示验证消息

**提示**

用户提交的数据在发送到服务器之前会进行验证，这被称为服务器端验证，MVC 对此提供了出色的支持。服务器端验证的问题在于，用户只有在数据被发送到服务器、处理完毕并生成结果页面之后（在繁忙的服务器上可能需要几秒钟）才能得知错误信息。因此，服务器端验证通常由客户端验证来补充，客户端验证使用 `JavaScript` 在表单数据发送到服务器之前检查用户输入的值。我将在第 27 章中描述客户端验证。

## 显示摘要页面

为了完成结账流程，我需要创建一个视图，该视图将在浏览器重定向到 `Order` 控制器上的 `Completed` 操作时显示。我在 `Views/Order` 文件夹中添加了一个名为 `Completed.cshtml` 的 Razor 视图文件，并添加了清单 10-19 中所示的标记。

```
Thanks!

Thanks for placing your order.

We'll ship your goods as soon as possible.

```

清单 10-19. `Views/Order` 文件夹中 `Completed.cshtml` 文件的内容

我无需对代码进行任何更改即可将此视图集成到应用程序中，因为我在清单 10-17 中定义 `Completed` 操作方法时已经添加了所需的语句。现在，客户可以完成从选择产品到结账的整个过程。如果他们提供了有效的送货详细信息（并且购物车中有商品），则在单击“完成订单”按钮时，他们将看到摘要页面，如图 10-6 所示。

![A338050_6_En_10_Fig6_HTML.jpg](img/A338050_6_En_10_Fig6_HTML.jpg)

图 10-6. 完成的订单摘要视图

# 总结

我已经完成了 SportsStore 面向客户部分的所有主要部分。这可能不足以让亚马逊感到担忧，但我拥有一个可以按类别和页面浏览的产品目录、一个简洁的购物车以及一个简单的结账流程。

这种良好分离的架构意味着我可以轻松更改应用程序任何部分的行为，而无需担心在其他地方引起问题或不一致。例如，我可以更改订单的存储方式，这不会对购物车、产品目录或应用程序的任何其他区域产生影响。在下一章中，我将添加管理 SportsStore 应用程序所需的功能。

# 11. SportsStore：管理

在本章中，我将继续构建 SportsStore 应用程序，以便为站点管理员提供管理订单和产品的方法。

## 管理订单

在上一章中，我添加了接收客户订单并将其存储在数据库中的支持。在本章中，我将创建一个简单的管理工具，该工具允许我查看已收到的订单并将其标记为已发货。

### 增强模型

我需要做的第一个更改是增强模型，以便记录哪些订单已发货。清单 11-1 显示了向 `Order` 类添加一个新属性，该类定义在 `Models` 文件夹的 `Order.cs` 文件中。

```csharp
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc.ModelBinding;

namespace SportsStore.Models {
    public class Order {
        [BindNever]
        public int OrderID { get; set; }

        [BindNever]
        public ICollection<CartLine> Lines { get; set; }

        [BindNever]
        public bool Shipped { get; set; }

        [Required(ErrorMessage = "Please enter a name")]
        public string Name { get; set; }

        [Required(ErrorMessage = "Please enter the first address line")]
        public string Line1 { get; set; }

        public string Line2 { get; set; }
        public string Line3 { get; set; }

        [Required(ErrorMessage = "Please enter a city name")]
        public string City { get; set; }

        [Required(ErrorMessage = "Please enter a state name")]
        public string State { get; set; }

        public string Zip { get; set; }

        [Required(ErrorMessage = "Please enter a country name")]
        public string Country { get; set; }

        public bool GiftWrap { get; set; }
    }
}
```

清单 11-1. 在 `Order.cs` 文件中添加属性

这种扩展和调整模型以支持不同功能的迭代方法是 MVC 开发的典型特征。在理想情况下，您可以在项目开始时完全定义模型类，并围绕它们构建应用程序，但这仅适用于最简单的项目。在实践中，随着对需求理解的深入和发展，迭代开发是意料之中的。

Entity Framework Core 迁移使此过程更加容易，因为您无需通过编写自己的 SQL 命令来手动保持数据库架构与模型类的同步。要更新数据库以反映向 `Order` 类添加了 `Shipped` 属性，请打开包管理器控制台并运行以下命令来创建新的迁移并将其应用于数据库：

```
Add-Migration ShippedOrders
Update-Database
```

### 添加操作和视图

显示和更新数据库中订单集所需的功能相对简单，因为它建立在我在前几章中创建的功能和基础设施之上。在清单 11-2 中，我向 `Order` 控制器添加了两个新的操作方法。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
using System.Linq;

namespace SportsStore.Controllers {
    public class OrderController : Controller {
        private IOrderRepository repository;
        private Cart cart;

        public OrderController(IOrderRepository repoService, Cart cartService) {
            repository = repoService;
            cart = cartService;
        }

        public ViewResult List() =>
            View(repository.Orders.Where(o => !o.Shipped));

        [HttpPost]
        public IActionResult MarkShipped(int orderID) {
            Order order = repository.Orders
                .FirstOrDefault(o => o.OrderID == orderID);
            if (order != null) {
                order.Shipped = true;
                repository.SaveOrder(order);
            }
            return RedirectToAction(nameof(List));
        }
    }
}
```

## 添加操作方法

```csharp
public ViewResult Checkout() => View(new Order());

[HttpPost]
public IActionResult Checkout(Order order) {
    if (cart.Lines.Count() == 0) {
        ModelState.AddModelError("", "Sorry, your cart is empty!");
    }
    if (ModelState.IsValid) {
        order.Lines = cart.Lines.ToArray();
        repository.SaveOrder(order);
        return RedirectToAction(nameof(Completed));
    } else {
        return View(order);
    }
}

public ViewResult Completed() {
    cart.Clear();
    return View();
}
}
}
```

**Listing 11-2.** 在 `OrderController.cs` 文件中添加操作方法

`List` 方法选择仓库中所有 `Shipped` 值为 `false` 的 `Order` 对象，并将它们传递给默认视图。这是我用来向管理员显示未发货订单列表的操作方法。

`MarkShipped` 方法将接收一个 POST 请求，该请求指定了一个订单的 ID，用于从仓库中定位相应的 `Order` 对象，以便将其 `Shipped` 属性设置为 `true` 并保存。

为了显示未发货订单列表，我在 `Views/Order` 文件夹中添加了一个名为 `List.cshtml` 的 Razor 视图文件，并添加了清单 11-3 中所示的标记。使用 `table` 元素来显示每个订单的部分详细信息，包括已购买产品的详细信息。

```html
@model IEnumerable<Order>

@{
    ViewBag.Title = "Orders";
    Layout = "_AdminLayout";
}

@if (Model.Count() > 0) {
    <table class="table table-striped">
        <thead>
            <tr>
                <th>Name</th>
                <th>Zip</th>
                <th colspan="2">Details</th>
            </tr>
        </thead>
        <tbody>
            @foreach (Order o in Model) {
                <tr>
                    <td>@o.Name</td>
                    <td>@o.Zip</td>
                    <td>Product</td>
                    <td>Quantity</td>
                </tr>
                @foreach (CartLine line in o.Lines) {
                    <tr>
                        <td colspan="2"></td>
                        <td>@line.Product.Name</td>
                        <td>@line.Quantity</td>
                    </tr>
                }
                <tr>
                    <td colspan="2"></td>
                    <td colspan="2">
                        <form asp-action="MarkShipped" method="post">
                            <input type="hidden" name="orderId" value="@o.OrderID" />
                            <button type="submit" class="btn btn-sm btn-danger">Ship</button>
                        </form>
                    </td>
                </tr>
            }
        </tbody>
    </table>
} else {
    <div class="text-center">No Unshipped Orders</div>
}
```

**Listing 11-3.** `Views/Order` 文件夹中 `List.cshtml` 文件的内容

每个订单都显示一个 `Ship` 按钮，该按钮将表单提交到 `MarkShipped` 操作方法。我使用 `Layout` 属性为 `List` 视图指定了不同的布局，该属性覆盖了 `_ViewStart.cshtml` 文件中指定的布局。

为了添加布局，我使用 MVC 视图布局页面项模板在 `Views/Shared` 文件夹中创建了一个名为 `_AdminLayout.cshtml` 的文件，并添加了清单 11-4 中所示的标记。

```html
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <link rel="stylesheet" asp-href-include="lib/twitter-bootstrap/css/*.css" />
</head>
<body>
    <div class="navbar navbar-inverse bg-inverse" role="navigation">
        <div class="container-fluid">
            <div class="navbar-header">
                <a class="navbar-brand" href="#">@ViewBag.Title</a>
            </div>
        </div>
    </div>
    <div class="container-fluid">
        @RenderBody()
    </div>
</body>
</html>
```

**Listing 11-4.** `Views/Shared` 文件夹中 `_AdminLayout.cshtml` 文件的内容

要在应用程序中查看和管理订单，请启动应用程序，选择一些产品，然后结账。然后导航到 `/Order/List` URL，您将看到您创建的订单摘要，如图 11-1 所示。单击 `Ship` 按钮；数据库将被更新，待处理订单列表将变为空。

![A338050_6_En_11_Fig1_HTML.jpg](img/A338050_6_En_11_Fig1_HTML.jpg)

**Figure 11-1.** 管理订单

> **注意**
> 目前，没有任何措施可以阻止客户请求 `/Order/List` URL 并管理他们自己的订单。我将在第 12 章中解释如何限制对操作方法的访问。

## 添加目录管理

管理更复杂项目集合的惯例是向用户呈现两种类型的页面：列表页面和编辑页面，如图 11-2 所示。

![A338050_6_En_11_Fig2_HTML.jpg](img/A338050_6_En_11_Fig2_HTML.jpg)

**Figure 11-2.** 产品目录的 CRUD UI 草图

这些页面共同允许用户创建、读取、更新和删除集合中的项目。这些操作统称为 CRUD。开发人员需要如此频繁地实现 CRUD，以至于 Visual Studio 脚手架包含了创建具有预定义操作方法的 CRUD 控制器的方案（我在第 8 章中解释了如何启用脚手架功能）。但与所有 Visual Studio 模板一样，我认为最好直接学习如何使用 ASP.NET Core MVC 的功能。

### 创建 CRUD 控制器

我将首先创建一个单独的控制器来管理产品目录。我在 `Controllers` 文件夹中添加了一个名为 `AdminController.cs` 的类文件，并添加了清单 11-5 中所示的代码。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;

namespace SportsStore.Controllers {
    public class AdminController : Controller {
        private IProductRepository repository;

        public AdminController(IProductRepository repo) {
            repository = repo;
        }

        public ViewResult Index() => View(repository.Products);
    }
}
```

**Listing 11-5.** `AdminController.cs` 文件的内容

控制器构造函数声明了对 `IProductRepository` 接口的依赖，该依赖将在创建实例时解析。控制器定义了一个名为 `Index` 的单一操作方法，该方法调用 `View` 方法来选择操作的默认视图，并将数据库中的产品集合作为视图模型传递。

### 单元测试：`Index` 操作

对于 `Admin` 控制器的 `Index` 方法，我关心的行为是它能否正确返回存储库中的 `Product` 对象。我可以通过创建一个模拟存储库实现，并将测试数据与操作方法返回的数据进行比较来测试这一点。以下是我放在 `SportsStore.UnitTests` 项目中的一个新单元测试文件 `AdminControllerTests.cs` 中的单元测试：

```csharp
using System.Collections.Generic;
using System.Linq;
using Microsoft.AspNetCore.Mvc;
using Moq;
using SportsStore.Controllers;
using SportsStore.Models;
using Xunit;

namespace SportsStore.Tests {
    public class AdminControllerTests {
        [Fact]
        public void Index_Contains_All_Products() {
            // Arrange - create the mock repository
            Mock<IProductRepository> mock = new Mock<IProductRepository>();
            mock.Setup(m => m.Products).Returns(new Product[] {
                new Product {ProductID = 1, Name = "P1"},
                new Product {ProductID = 2, Name = "P2"},
                new Product {ProductID = 3, Name = "P3"},
            });

            // Arrange - create a controller
            AdminController target = new AdminController(mock.Object);

            // Action
            Product[] result
                = GetViewModel<IEnumerable<Product>>(target.Index())?.ToArray();

            // Assert
            Assert.Equal(3, result.Length);
            Assert.Equal("P1", result[0].Name);
            Assert.Equal("P2", result[1].Name);
            Assert.Equal("P3", result[2].Name);
        }

        private T GetViewModel<T>(IActionResult result) where T : class {
            return (result as ViewResult)?.ViewData.Model as T;
        }
    }
}
```

return (result as ViewResult)?.ViewData.Model as T;

}

}

}

```

我向测试中添加了一个`GetViewModel`方法，用于解包操作方法的结果并获取视图模型数据。在本章后面，我将添加更多使用此方法的测试。

## 实现列表视图

下一步是为`Admin`控制器的`Index`操作方法添加一个视图。我创建了`Views/Admin`文件夹，并添加了一个名为`Index.cshtml`的 Razor 文件，其内容如清单 11-6 所示。

```html
@model IEnumerable

@{

ViewBag.Title = "All Products";

Layout = "_AdminLayout";

}

ID

Name

Price

Actions

@foreach (var item in Model) {

@item.ProductID

@item.Name

@item.Price.ToString("c")

Edit

Delete

}

Add Product
```

**清单 11-6.** `Views/Admin` 文件夹中 `Index.cshtml` 文件的内容

此视图包含一个表格，每个产品占一行，单元格中包含产品名称、价格以及允许通过向`Edit`和`Delete`操作发送请求来编辑或删除产品的按钮。除了表格之外，还有一个针对`Create`操作的“添加产品”按钮。我将在接下来的章节中添加`Edit`、`Delete`和`Create`操作，但您可以通过启动应用程序并请求`/Admin/Index` URL 来查看产品的显示方式，如图 11-3 所示。

![A338050_6_En_11_Fig3_HTML.jpg](img/A338050_6_En_11_Fig3_HTML.jpg)

**Figure 11-3.** 显示产品列表

提示：清单 11-6 中的“编辑”按钮位于`form`元素内部，这样两个按钮可以并排放置，以解决 Bootstrap 应用的间距问题。“编辑”按钮将向服务器发送 HTTP `GET`请求以获取产品的当前详细信息；这不需要`form`元素。但是，由于“删除”按钮会更改应用程序状态，我需要使用 HTTP `POST`请求——这确实需要`form`元素。

## 编辑产品

为了提供创建和更新功能，我将添加一个产品编辑页面，如图 11-2 所示。这项工作分为两部分：

*   显示一个允许管理员更改产品属性值的页面
*   添加一个可以在提交时处理这些更改的操作方法

### 创建`Edit`操作方法

清单 11-7 显示了我添加到`Admin`控制器中的`Edit`操作方法，该方法将接收用户在单击“编辑”按钮时浏览器发送的 HTTP 请求。

```csharp
using Microsoft.AspNetCore.Mvc;

using SportsStore.Models;

using System.Linq;

namespace SportsStore.Controllers {

public class AdminController : Controller {

private IProductRepository repository;

public AdminController(IProductRepository repo) {

repository = repo;

}

public ViewResult Index() => View(repository.Products);

public ViewResult Edit(int productId) =>

View(repository.Products

.FirstOrDefault(p => p.ProductID == productId));

}

}
```

**清单 11-7.** 在 `AdminController.cs` 文件中添加编辑操作方法

这个简单的方法会查找与 `productId` 参数对应的 ID 的产品，并将其作为视图模型对象传递给 `View` 方法。

### 单元测试：编辑操作方法

我想测试 `Edit` 操作方法中的两种行为。第一种是，当我提供一个有效的 ID 值时，能够获取到我请求的产品，以确保我正在编辑预期的产品。第二种要测试的行为是，当我请求一个存储库中不存在的 ID 值时，根本不会获取到任何产品。以下是我添加到 `AdminControllerTests.cs` 类文件中的测试方法：

```csharp
...

[Fact]

public void Can_Edit_Product() {

    // 准备 - 创建模拟存储库

    Mock<IProductRepository> mock = new Mock<IProductRepository>();

    mock.Setup(m => m.Products).Returns(new Product[] {

        new Product {ProductID = 1, Name = "P1"},

        new Product {ProductID = 2, Name = "P2"},

        new Product {ProductID = 3, Name = "P3"},

    });

    // 准备 - 创建控制器

    AdminController target = new AdminController(mock.Object);

    // 执行

    Product p1 = GetViewModel<Product>(target.Edit(1));

    Product p2 = GetViewModel<Product>(target.Edit(2));

    Product p3 = GetViewModel<Product>(target.Edit(3));

    // 断言

    Assert.Equal(1, p1.ProductID);

    Assert.Equal(2, p2.ProductID);

    Assert.Equal(3, p3.ProductID);

}

[Fact]

public void Cannot_Edit_Nonexistent_Product() {

    // 准备 - 创建模拟存储库

    Mock<IProductRepository> mock = new Mock<IProductRepository>();

    mock.Setup(m => m.Products).Returns(new Product[] {

        new Product {ProductID = 1, Name = "P1"},

        new Product {ProductID = 2, Name = "P2"},

        new Product {ProductID = 3, Name = "P3"},

    });

    // 准备 - 创建控制器

    AdminController target = new AdminController(mock.Object);

    // 执行

    Product result = GetViewModel<Product>(target.Edit(4));

    // 断言

    Assert.Null(result);

}

...
```

### 创建编辑视图

现在有了操作方法，我可以为其创建一个视图来显示内容。我在 `Views/Admin` 文件夹中添加了一个名为 `Edit.cshtml` 的 Razor 视图文件，并添加了清单 11-8 中所示的标记。

```html
@model Product

@{

    ViewBag.Title = "Edit Product";

    Layout = "_AdminLayout";

}

<form asp-action="Edit" method="post">

    <div class="form-group">

        <label asp-for="Name"></label>

        <input asp-for="Name" class="form-control" />

    </div>

    <div class="form-group">

        <label asp-for="Description"></label>

        <textarea asp-for="Description" class="form-control"></textarea>

    </div>

    <div class="form-group">

        <label asp-for="Price"></label>
```

# 编辑视图

```html
<input asp-for="Price" class="form-control" />

</div>

<div class="form-group">

    <label asp-for="Category"></label>

    <input asp-for="Category" class="form-control" />

</div>

<input type="hidden" asp-for="ProductID" />

<button type="submit" class="btn btn-primary">Save</button>

<a asp-action="Index" class="btn btn-secondary">Cancel</a>

</form>
```

### 清单 11-8. `Views/Admin` 文件夹中 `Edit.cshtml` 文件的内容

该视图包含一个 HTML 表单，该表单使用标签助手生成大部分内容，包括设置 `form` 和 `a` 元素的目标、设置 `label` 元素的内容，以及为 `input` 和 `textarea` 元素生成 `name`、`id` 和 `value` 属性。

您可以通过启动应用程序、导航到 `/Admin/Index` URL 并单击某个产品的“编辑”按钮来查看视图生成的 HTML，如图 11-4 所示。

![A338050_6_En_11_Fig4_HTML.jpg](img/A338050_6_En_11_Fig4_HTML.jpg)

#### 图 11-4. 显示用于编辑的产品值

> **提示**
> 为简单起见，我对 `ProductID` 属性使用了隐藏的输入元素。当 `Entity Framework Core` 存储新对象时，`ProductID` 的值会作为主键由数据库生成，安全地更改它可能是一个复杂的过程。

## 更新产品存储库

在处理编辑之前，我需要增强产品存储库，使其能够保存更改。首先，我向 `IProductRepository` 接口添加了一个新方法，如清单 11-9 所示。

```csharp
using System.Collections.Generic;

namespace SportsStore.Models {

    public interface IProductRepository {

        IEnumerable<Product> Products { get; }

        void SaveProduct(Product product);

    }

}
```

### 清单 11-9. 向 `IProductRespository.cs` 文件添加方法

然后，我可以将新方法添加到存储库的 `Entity Framework Core` 实现中，该实现在 `EFProductRepository.cs` 文件中定义，如清单 11-10 所示。

```csharp
using System.Collections.Generic;

using System.Linq;

namespace SportsStore.Models {

    public class EFProductRepository : IProductRepository {

        private ApplicationDbContext context;

        public EFProductRepository(ApplicationDbContext ctx) {

            context = ctx;

        }

        public IEnumerable<Product> Products => context.Products;

        public void SaveProduct(Product product) {

            if (product.ProductID == 0) {

                context.Products.Add(product);

            } else {

                    Product dbEntry = context.Products

                        .FirstOrDefault(p => p.ProductID == product.ProductID);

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

### 清单 11-10. 在 `EFProductRepository.cs` 文件中实现 `SaveProduct` 方法

`SaveChanges` 方法的实现会在 `ProductID` 为 `0` 时将产品添加到存储库；否则，它会将任何更改应用于数据库中的现有条目。

我不想深入探讨 `Entity Framework Core` 的细节，因为正如我之前解释的，它本身就是一个主题，不属于 `ASP.NET Core MVC` 的一部分。但是 `SaveProduct` 方法中有一些内容对 `MVC` 应用程序的设计有影响。

我知道当我收到一个 `ProductID` 不为零的 `Product` 参数时，我需要执行更新。我通过从存储库中获取一个具有相同 `ProductID` 的 `Product` 对象，并更新每个属性使其与参数对象匹配来实现这一点。

我可以这样做，因为 `Entity Framework Core` 会跟踪它从数据库创建的对象。传递给 `SaveChanges` 方法的对象是由 `MVC` 模型绑定功能创建的，这意味着 `Entity Framework Core` 对这个新的 `Product` 对象一无所知，并且在它被修改时不会对数据库应用更新。有很多方法可以解决这个问题，我采用了最简单的方法，即找到 `Entity Framework Core` 确实知道的相应对象并显式更新它。

在 `IProductRepository` 接口中添加新方法破坏了我之前在第 8 章中创建的虚假存储库类 `FakeProductRepository`。我使用虚假存储库来启动开发过程，并演示如何使用服务无缝替换接口实现，而无需修改依赖它们的组件。我不再需要虚假存储库，在清单 11-11 中，您可以看到我已从类声明中移除了该接口，这样在添加存储库功能时就不必一直修改该类。

```csharp
using System.Collections.Generic;

namespace SportsStore.Models {

    public class FakeProductRepository /* : IProductRepository */ {

        public IEnumerable<Product> Products => new List<Product> {

            new Product { Name = "Football", Price = 25 },

            new Product { Name = "Surf board", Price = 179 },

            new Product { Name = "Running shoes", Price = 95 }

        };

    }

}
```

### 清单 11-11. 在 `FakeProductRepository.cs` 文件中断开类与接口的连接

## 处理编辑 POST 请求

我准备在 `Admin` 控制器中实现 `Edit` 操作方法的一个重载，该重载将在管理员单击“保存”按钮时处理 `POST` 请求。清单 11-12 显示了新的操作方法。

```csharp
using Microsoft.AspNetCore.Mvc;

using SportsStore.Models;

using System.Linq;

namespace SportsStore.Controllers {

public class AdminController : Controller {

private IProductRepository repository;
```

# AdminController 与模型验证

## Edit 操作方法

```csharp
public AdminController(IProductRepository repo) {
    repository = repo;
}

public ViewResult Index() => View(repository.Products);

public ViewResult Edit(int productId) =>
    View(repository.Products
        .FirstOrDefault(p => p.ProductID == productId));

[HttpPost]
public IActionResult Edit(Product product) {
    if (ModelState.IsValid) {
        repository.SaveProduct(product);
        TempData["message"] = $"{product.Name} 已保存";
        return RedirectToAction("Index");
    } else {
        // 数据值存在问题
        return View(product);
    }
}
}
}
```

### 清单 11-12：在 AdminController.cs 文件中定义处理 POST 请求的 Edit 操作方法

我通过读取 `ModelState.IsValid` 属性的值，来检查模型绑定过程是否能够验证用户提交的数据。如果一切正常，我会将更改保存到仓库，并将用户重定向到 `Index` 操作，以便他们看到修改后的产品列表。如果数据存在问题，我会再次渲染默认视图，以便用户进行更正。

在将更改保存到仓库后，我会使用临时数据功能存储一条消息，这是 ASP.NET Core 会话状态功能的一部分。这是一个键/值字典，类似于我之前使用的会话数据和视图包功能。与会话数据的关键区别在于，临时数据会一直保留，直到被读取为止。

在这种情况下，我不能使用 `ViewBag`，因为 `ViewBag` 仅在控制器和视图之间传递数据，并且其数据无法在当前 HTTP 请求之后继续保留。当编辑成功时，浏览器会被重定向到一个新的 URL，因此 `ViewBag` 数据会丢失。我也可以使用会话数据功能，但那样消息会一直存在，直到我显式地将其删除，而我不希望这样做。

因此，临时数据功能是完美的选择。数据被限制在单个用户的会话中（这样用户就不会看到彼此的 `TempData`），并且会保留足够长的时间供我读取。我将在用户被重定向到的操作方法所渲染的视图中读取这些数据，该视图将在下一节中定义。

## 单元测试：编辑提交

对于处理 `POST` 请求的 `Edit` 操作方法，我需要确保作为方法参数接收到的 `Product` 对象的有效更新会被传递给产品仓库进行保存。我还想检查无效的更新（存在模型验证错误的情况）不会被传递给仓库。以下是我添加到 `AdminControllerTests.cs` 文件中的测试方法：

```csharp
...

[Fact]
public void Can_Save_Valid_Changes() {
    // 安排 - 创建模拟仓库
    Mock mock = new Mock();
    // 安排 - 创建模拟临时数据
    Mock tempData = new Mock();
    // 安排 - 创建控制器
    AdminController target = new AdminController(mock.Object) {
        TempData = tempData.Object
    };
    // 安排 - 创建一个产品
    Product product = new Product { Name = "Test" };
    // 执行 - 尝试保存产品
    IActionResult result = target.Edit(product);
    // 断言 - 检查仓库是否被调用
    mock.Verify(m => m.SaveProduct(product));
    // 断言 - 检查结果类型是否为重定向
    Assert.IsType(result);
    Assert.Equal("Index", (result as RedirectToActionResult).ActionName);
}

[Fact]
public void Cannot_Save_Invalid_Changes() {
    // 安排 - 创建模拟仓库
    Mock mock = new Mock();
    // 安排 - 创建控制器
    AdminController target = new AdminController(mock.Object);
    // 安排 - 创建一个产品
    Product product = new Product { Name = "Test" };
    // 安排 - 向模型状态添加一个错误
    target.ModelState.AddModelError("error", "error");
    // 执行 - 尝试保存产品
    IActionResult result = target.Edit(product);
    // 断言 - 检查仓库是否未被调用
    mock.Verify(m => m.SaveProduct(It.IsAny()), Times.Never());
    // 断言 - 检查方法结果类型
    Assert.IsType(result);
}

...
```

## 显示确认消息

我将在 `_AdminLayout.cshtml` 布局文件中处理使用 `TempData` 存储的消息，如清单 11-13 所示。通过在模板中处理消息，我可以在任何使用该模板的视图中创建消息，而无需创建额外的 Razor 表达式。

```html
@ViewBag.Title
@ViewBag.Title
@if (TempData["message"] != null) {
    @TempData["message"]
}
@RenderBody()
```

### 清单 11-13：在 _AdminLayout.cshtml 文件中处理 ViewBag 消息

**提示**

像这样在模板中处理消息的好处是，用户将在保存更改后渲染的任何页面上看到该消息。目前，我将他们返回到产品列表，但我可以更改工作流以渲染其他视图，用户仍然会看到该消息（只要下一个视图也使用相同的布局）。

现在，我已经具备了编辑产品的所有要素。要查看其工作原理，请启动应用程序，导航到 `/Admin/Index` URL，单击“编辑”按钮，然后进行更改。单击“保存”按钮。您将被重定向到 `/Admin/Index` URL，并且 `TempData` 消息将显示出来，如图 11-5 所示。如果您重新加载产品列表屏幕，该消息将消失，因为 `TempData` 在读取时会被删除。这很方便，因为我不希望旧消息一直存在。

![A338050_6_En_11_Fig5_HTML.jpg](img/A338050_6_En_11_Fig5_HTML.jpg)

**图 11-5：编辑产品并查看 TempData 消息**

## 添加模型验证

现在，我需要向模型类添加验证规则。目前，管理员可以输入负价格或空白描述，而 SportsStore 会愉快地将这些数据存储到数据库中。这些错误数据能否成功持久化，取决于它是否符合 Entity Framework Core 创建的 SQL 表中的约束，而对于大多数应用程序来说，这不足以提供保护。为了防止错误的数据值，我使用属性装饰了 `Product` 类的属性，如清单 11-14 所示，就像我在第 10 章中对 `Order` 类所做的那样。

```csharp
using System.ComponentModel.DataAnnotations;
using Microsoft.AspNetCore.Mvc.ModelBinding;

namespace SportsStore.Models {
    public class Product {
        public int ProductID { get; set; }

        [Required(ErrorMessage = "Please enter a product name")]
        public string Name { get; set; }

        [Required(ErrorMessage = "Please enter a description")]
        public string Description { get; set; }

        [Required]
        [Range(0.01, double.MaxValue,
            ErrorMessage = "Please enter a positive price")]
        public decimal Price { get; set; }
```

# 启用客户端验证

目前，数据验证仅在管理用户向服务器提交编辑时应用，但大多数用户希望在他们输入的数据出现问题时能立即得到反馈。这就是开发人员经常希望执行客户端验证的原因，即在浏览器中使用 JavaScript 检查数据。MVC 应用程序可以基于应用于领域模型类的数据注解来执行客户端验证。

第一步是将提供客户端功能的 JavaScript 库添加到应用程序中，这可以在`bower.json`文件中完成，如清单 11-17 所示。你可能需要选择 SportsStore 项目，并单击解决方案资源管理器顶部的“显示所有文件”按钮以显示`bower.json`文件。

> **注意**
> 除非你按照第 2 章所述替换 Visual Studio 的`git`工具，否则客户端验证包将无法正确安装。

```json
{
  "name": "asp.net",
  "private": true,
  "dependencies": {
    "bootstrap": "3.3.6",
    "fontawesome": "4.6.3",
    "jquery": "2.2.4",
    "jquery-validation": "1.15.0",
    "jquery-validation-unobtrusive": "3.2.6"
  }
}
```

`清单 11-17. 在 bower.json 文件中添加 JavaScript 包`

客户端验证构建在流行的 jQuery 库之上，该库简化了与浏览器 DOM API 的交互。下一步是将 JavaScript 文件添加到布局中，以便在使用 SportsStore 管理功能时加载它们，如清单 11-18 所示。

```html
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <style>
        .input-validation-error { border-color: red; background-color: #fee ; }
    </style>
</head>
<body>
    <div class="container">
        <h1>@ViewBag.Title</h1>
        @if (TempData["message"] != null) {
            <div class="alert alert-success">@TempData["message"]</div>
        }
        @RenderBody()
    </div>
    <environment include="Development">
        <script src="~/lib/jquery/dist/jquery.js"></script>
```

```csharp
[Required(ErrorMessage = "Please specify a category")]
public string Category { get; set; }
}
}
```

`清单 11-14. 在 Product.cs 文件中应用验证特性`

在第 10 章中，我使用了一个标签助手在表单顶部显示验证错误的摘要。在本例中，我将采用类似的方法，但会在`Edit`视图中将错误消息显示在单个表单元素旁边，如清单 11-15 所示。

```html
@model Product
@{
    ViewBag.Title = "Edit Product";
    Layout = "_AdminLayout";
}
<form asp-action="Edit" method="post">
    <div class="form-group">
        <label asp-for="Name"></label>
        <div><span asp-validation-for="Name" class="text-danger"></span></div>
        <input asp-for="Name" class="form-control" />
    </div>
    <div class="form-group">
        <label asp-for="Description"></label>
        <div><span asp-validation-for="Description" class="text-danger"></span></div>
        <input asp-for="Description" class="form-control" />
    </div>
    <div class="form-group">
        <label asp-for="Price"></label>
        <div><span asp-validation-for="Price" class="text-danger"></span></div>
        <input asp-for="Price" class="form-control" />
    </div>
    <div class="form-group">
        <label asp-for="Category"></label>
        <div><span asp-validation-for="Category" class="text-danger"></span></div>
        <input asp-for="Category" class="form-control" />
    </div>
    <button type="submit" class="btn btn-primary">Save</button>
    <a asp-action="Index" class="btn btn-secondary">Cancel</a>
</form>
```

`清单 11-15. 在 Edit.cshtml 文件中添加验证错误元素`

当应用于`span`元素时，`asp-validation-for`属性会应用一个标签助手，如果指定属性存在任何验证问题，该助手将添加一条验证错误消息。

这些标签助手会将错误消息插入到`span`元素中，并将该元素添加到`input-validation-error`类中，这使得可以轻松地将 CSS 样式应用于错误消息元素，如清单 11-16 所示。

```html
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>@ViewBag.Title</title>
    <style>
        .input-validation-error { border-color: red; background-color: #fee ; }
    </style>
</head>
<body>
    <div class="container">
        <h1>@ViewBag.Title</h1>
        @if (TempData["message"] != null) {
            <div class="alert alert-success">@TempData["message"]</div>
        }
        @RenderBody()
    </div>
</body>
</html>
```

`清单 11-16. 在 _AdminLayout.cshtml 文件中添加 CSS`

我定义的 CSS 样式会选择属于`input-validation-error`类的元素，并应用红色边框和背景颜色。

> **提示**
> 在使用像 Bootstrap 这样的 CSS 库时显式设置样式，当应用内容主题时可能会导致不一致。在第 27 章中，我将展示一种替代方法，该方法使用 JavaScript 代码将 Bootstrap 类应用于带有验证错误的元素，从而保持一切一致。

你可以在视图中的任何位置应用验证消息标签助手，但通常（且明智地）将其放在问题元素附近，以便为用户提供一些上下文。图 11-6 显示了显示的验证消息和提示，你可以通过运行应用程序、编辑产品并提交无效数据来查看。

![A338050_6_En_11_Fig6_HTML.jpg](img/A338050_6_En_11_Fig6_HTML.jpg)

`图 11-6. 编辑产品时的数据验证`

<script src="~/lib/jquery-validation/dist/jquery.validate.js"></script>
<script src="~/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.js"></script>
</environment>
<environment exclude="Development">
<script src="https://ajax.aspnetcdn.com/ajax/jquery/jquery-2.2.4.min.js"
        asp-fallback-src="~/lib/jquery/dist/jquery.min.js"
        asp-fallback-test="window.jQuery">
</script>
<script src="https://ajax.aspnetcdn.com/ajax/jquery.validate/1.15.0/jquery.validate.min.js"
        asp-fallback-src="~/lib/jquery-validation/dist/jquery.validate.min.js"
        asp-fallback-test="window.jQuery && window.jQuery.validator">
</script>
<script src="https://ajax.aspnetcdn.com/ajax/jquery.validation.unobtrusive/3.2.6/jquery.validate.unobtrusive.min.js"
        asp-fallback-src="~/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.min.js"
        asp-fallback-test="window.jQuery && window.jQuery.validator && window.jQuery.validator.unobtrusive">
</script>
</environment>
</body>
</html>
```

**清单 11-18. 将客户端验证库添加到 `_AdminLayout.cshtml` 文件中**

这些添加使用了一个标签助手来选择包含在`script`元素中的文件。我将在第 25 章中描述这个过程是如何工作的，这种方法允许我使用通配符来选择 JavaScript 文件，这意味着如果 Bower 包中的文件名在新版本发布时发生变化，应用程序不会中断。然而，需要谨慎一些，因为（正如我在第 25 章中解释的那样）很容易选择到你意想不到的文件。

启用客户端验证不会引起任何视觉变化，但应用于 C#模型类的属性所指定的约束会在浏览器中强制执行，从而阻止用户提交包含错误数据的表单，并在出现问题时提供即时反馈。更多详情请参见第 27 章。

## 创建新产品

接下来，我将实现`Create`操作方法，即主产品列表页面中“添加产品”链接所指定的方法。这将允许管理员向产品目录中添加新项目。添加创建新产品的能力需要对应用程序进行一处小的补充。这是一个很好的例子，展示了结构良好的 MVC 应用程序的强大功能和灵活性。首先，将清单 11-19 中所示的`Create`方法添加到`Admin`控制器中。

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
using System.Linq;

namespace SportsStore.Controllers {
    public class AdminController : Controller {
        private IProductRepository repository;

        public AdminController(IProductRepository repo) {
            repository = repo;
        }

        public ViewResult Index() => View(repository.Products);

        public ViewResult Edit(int productId) =>
            View(repository.Products
                .FirstOrDefault(p => p.ProductID == productId));

        [HttpPost]
        public IActionResult Edit(Product product) {
            if (ModelState.IsValid) {
                repository.SaveProduct(product);
                TempData["message"] = $"{product.Name} has been saved";
                return RedirectToAction("Index");
            } else {
                // there is something wrong with the data values
                return View(product);
            }
        }

        public ViewResult Create() => View("Edit", new Product());
    }
}
```

**清单 11-19. 将 `Create` 操作方法添加到 `AdminController.cs` 文件中**

`Create`方法不会渲染其默认视图。相反，它指定应使用`Edit`视图。一个操作方法使用通常与另一个视图关联的视图是完全可接受的。在这种情况下，我提供了一个新的`Product`对象作为视图模型，以便`Edit`视图填充空字段。

**注意**

我没有为此操作方法添加单元测试。这样做只会测试 ASP.NET Core MVC 处理操作方法结果的能力，这是你可以认为理所当然的事情。（除非你怀疑存在缺陷，否则通常不会为框架特性编写测试。）

之所以只需要这一处修改，是因为 `Edit` 操作方法已经配置好，能够从模型绑定系统接收 `Product` 对象并将其存储到数据库中。你可以通过启动应用程序、导航至 `/Admin/Index`、点击“添加产品”按钮、填写并提交表单来测试此功能。你在表单中指定的详细信息将用于在数据库中创建新产品，该产品随后会出现在列表中，如图 11-7 所示。

![A338050_6_En_11_Fig7_HTML.jpg](img/A338050_6_En_11_Fig7_HTML.jpg)

图 11-7. 向目录中添加新产品

## 删除产品

添加对删除项目的支持也很简单。首先，我在 `IProductRepository` 接口中添加一个新方法，如清单 11-20 所示。

```csharp
using System.Collections.Generic;

namespace SportsStore.Models {
    public interface IProductRepository {
        IEnumerable<Product> Products { get; }
        void SaveProduct(Product product);
        Product DeleteProduct(int productID);
    }
}
```

**清单 11-20. 在 `IProductRepository.cs` 文件中添加删除产品的方法**

接下来，我在 Entity Framework Core 仓库类 `EFProductRepository` 中实现此方法，如清单 11-21 所示。

```csharp
using System.Collections.Generic;
using System.Linq;

namespace SportsStore.Models {
    public class EFProductRepository : IProductRepository {
        private ApplicationDbContext context;

        public EFProductRepository(ApplicationDbContext ctx) {
            context = ctx;
        }
```

清单 11-21.

在 `EFProductRepository.cs` 文件中实现删除支持

```csharp
public IEnumerable Products => context.Products;

public void SaveProduct(Product product) {

if (product.ProductID == 0) {

context.Products.Add(product);

} else {

Product dbEntry = context.Products

.FirstOrDefault(p => p.ProductID == product.ProductID);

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

Product dbEntry = context.Products

.FirstOrDefault(p => p.ProductID == productID);

if (dbEntry != null) {

context.Products.Remove(dbEntry);

context.SaveChanges();

}

return dbEntry;

}

}

}
```

最后一步是在 `Admin` 控制器中实现一个 `Delete` 操作方法。此操作方法应仅支持 `POST` 请求，因为删除对象不是幂等操作。正如我在第 16 章中解释的，浏览器和缓存可以在未经用户明确同意的情况下自由发出 `GET` 请求，因此我必须小心避免因 `GET` 请求而做出更改。清单 11-22 展示了新的操作方法。

清单 11-22.

在 `AdminController.cs` 文件中添加 `Delete` 操作方法

```csharp
using Microsoft.AspNetCore.Mvc;
using SportsStore.Models;
using System.Linq;
namespace SportsStore.Controllers {
public class AdminController : Controller {
private IProductRepository repository;
public AdminController(IProductRepository repo) {
repository = repo;
}
public ViewResult Index() => View(repository.Products);
public ViewResult Edit(int productId) =>
View(repository.Products
.FirstOrDefault(p => p.ProductID == productId));
[HttpPost]
public IActionResult Edit(Product product) {
if (ModelState.IsValid) {
repository.SaveProduct(product);
TempData["message"] = $"{product.Name} has been saved";
return RedirectToAction("Index");
} else {
// there is something wrong with the data values
return View(product);
}
}
public IActionResult Create() => View("Edit", new Product());
[HttpPost]
public IActionResult Delete(int productId) {
Product deletedProduct = repository.DeleteProduct(productId);
if (deletedProduct != null) {
TempData["message"] = $"{deletedProduct.Name} was deleted";
}
return RedirectToAction("Index");
}
}
}
```

### 单元测试：删除产品

我想测试 `Delete` 操作方法的基本行为，即当传递一个有效的 `ProductID` 作为参数时，该操作方法会调用仓库的 `DeleteProduct` 方法，并传递正确的 `ProductID` 值进行删除。以下是我添加到 `AdminControllerTests.cs` 文件中的测试：

```csharp
...
[Fact]
public void Can_Delete_Valid_Products() {
// Arrange - create a Product
Product prod = new Product { ProductID = 2, Name = "Test" };
// Arrange - create the mock repository
Mock mock = new Mock();
mock.Setup(m => m.Products).Returns(new Product[] {
new Product {ProductID = 1, Name = "P1"},
prod,
new Product {ProductID = 3, Name = "P3"},
});
// Arrange - create the controller
AdminController target = new AdminController(mock.Object);
// Act - delete the product
target.Delete(prod.ProductID);
// Assert - ensure that the repository delete method was
// called with the correct Product
mock.Verify(m => m.DeleteProduct(prod.ProductID));
}
...
```

你可以通过启动应用程序、导航至 `/Admin/Index` 并点击产品列表页面中的某个“删除”按钮来查看删除功能，如图 11-8 所示。如图所示，我利用 `TempData` 变量在从目录中删除产品时显示一条消息。

![A338050_6_En_11_Fig8_HTML.jpg](img/A338050_6_En_11_Fig8_HTML.jpg)

图 11-8. 从目录中删除产品