# 第 4 章：核心语言特性

本章中，我向你介绍了 MVC 架构模式，并将其与你可能见过或听说过的其他模式进行了比较。我讨论了领域模型的重要性，并介绍了依赖注入——这种技术使我们能够解耦组件，从而在应用程序各部分之间实施严格的分离。我演示了一个简单的单元测试，你看到了解耦组件和依赖注入如何让单元测试变得简单易行。在下一章中，我将描述 MVC 框架应用程序中使用的核心 C#语言特性。

![image](img/frontdot.jpg)

## 核心语言特性

C#是一门功能丰富的语言，并非所有程序员都熟悉我在本书中依赖的所有特性。在本章中，我将描述优秀的 MVC 程序员需要了解、并且我会在全书示例中使用的 C#语言特性。

我仅对每个特性提供简短总结。如果你想更深入地了解 C#或 LINQ，我的另外三本书可能会引起你的兴趣。如需完整的 C#指南，请参阅 *Introducing Visual C#*；如需深入了解 LINQ，请查阅 *Pro LINQ in C#*；如需详细研究.NET 对异步编程的支持，请参见 *Pro .Net Parallel Programming in C#*。所有这些书籍均由 Apress 出版。表 4-1 提供了本章的总结。

表 4-1. 章节总结

| 问题 | 解决方案 | 清单 |
| --- | --- | --- |
| 简化 C#属性 | 使用自动实现的属性 | 1–7 |
| 一步创建对象并设置其属性 | 使用对象或集合初始化器 | 8–10 |
| 为无法修改的类添加功能 | 使用扩展方法 | 11–18 |
| 简化委托的使用 | 使用 Lambda 表达式 | 19–23 |
| 使用隐式类型 | 使用`var`关键字 | 24 |
| 无需定义类型即可创建对象 | 使用匿名类型 | 25–26 |
| 像查询数据库一样查询对象集合 | 使用 LINQ | 27–31 |
| 简化异步方法的使用 | 使用`async`和`await`关键字 | 32–33 |

## 准备示例项目

为了演示本书这部分的语言特性，我使用 ASP.NET MVC Web 应用程序模板创建了一个名为`LanguageFeatures`的新 Visual Studio 项目。我选择了初始内容的空选项，并勾选了 MVC 文件夹和引用的选项，就像我在第 2 章中所做的那样。我在此章中描述的语言特性并非 MVC 特有，但 Visual Studio Express 2013 for Web 不支持创建可写入控制台的项目，因此如果你想跟着示例操作，就必须创建一个 MVC 应用程序。我需要一个简单的控制器来演示这些语言特性，所以我在`Controllers`文件夹中创建了`HomeController.cs`文件——具体操作是：在解决方案资源管理器中右键单击`Controllers`文件夹，从弹出菜单中选择添加![image](img/arrow.jpg)控制器，从添加脚手架菜单中选择 MVC 5 控制器 - 空，然后点击添加按钮。在添加控制器对话框中，我将名称设置为`HomeController`，然后点击添加按钮创建控制器类文件，其编辑后的内容见清单 4-1。

***清单 4-1***. `HomeController.cs`文件的初始内容

```
using System;
using System.Web.Mvc;
using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {

public string Index() {
            return "Navigate to a URL to show an example";
        }
    }
}
```

我将为每个示例创建操作方法，因此`Index`操作方法的结果是一条基本消息，以保持项目简单。

![image](img/sq.jpg) **注意** `HomeController`类目前无法编译，因为它导入了`LanguageFeatures.Models`命名空间。这个命名空间要等到我向`Models`文件夹添加一个类时才会创建，这将在下一节的第一个示例中完成。

为了显示我的操作方法的结果，我右键单击了`Index`操作方法，选择添加视图，并创建了一个名为`Result`的新视图。视图文件的内容见清单 4-2。（你在添加视图对话框中选择哪个选项并不重要，因为你将用清单中显示的标记替换文件的初始内容）。

***清单 4-2***. `Result.cshtml`文件的内容

```
@model String

@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>Result</title>
</head>
<body>
    <div>
        @Model
    </div>
</body>
</html>
```

你可以看到这是一个强类型视图，其中模型类型是`String`——在大多数情况下，接下来的示例并不复杂，我可以将结果表示为简单的字符串。

### 添加`System.Net.Http`程序集

在本章后面，我将使用一个依赖于`System.Net.Http`程序集的示例，该程序集默认不会添加到 MVC 项目中。从 Visual Studio 项目菜单中选择添加引用，打开引用管理器窗口。确保左侧选中了程序集部分，找到并勾选`System.Net.Http`项，如图 4-1 所示。

![9781430265290_Fig04-01.jpg](img/9781430265290_Fig04-01.jpg)

图 4-1. 向项目添加程序集

## 使用自动实现的属性

常规的 C#属性功能让你能够以将数据与其设置和检索方式解耦的方式，从类中公开一段数据。清单 4-3 包含一个名为`Product`的类中的简单示例，我将其添加到了`LanguageFeatures`项目的`Models`文件夹中，类文件名为`Product.cs`。

***清单 4-3***. 在`Product.cs`文件中定义属性

```
namespace LanguageFeatures.Models {
    public class Product {
        private string name;

public string Name {
            get { return name; }
            set { name = value; }
        }
    }
}
```

名为`Name`的属性以粗体显示。`get`代码块（称为*getter*）中的语句在读取属性值时执行，`set`代码块（称为*setter*）中的语句在为属性赋值时执行（特殊变量`value`表示所赋的值）。其他类使用属性时就像使用字段一样，如清单 4-4 所示，该清单显示了我添加到 Home 控制器中的`AutoProperty`操作方法。

***清单 4-4***. 在`HomeController.cs`文件中使用属性

```
using System;
using System.Web.Mvc;
using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {

public string Index() {
            return "Navigate to a URL to show an example";
        }

public ViewResult AutoProperty() {
            // 创建一个新的 Product 对象
            Product myProduct = new Product();

// 设置属性值
            myProduct.Name = "Kayak";

// 获取属性
            string productName = myProduct.Name;

// 生成视图
            return View("Result",
                (object)String.Format("Product name: {0}", productName));
        }
    }
}
```



你可以看到，属性值的读取和设置就像普通字段一样。使用属性比使用字段更可取，因为你可以更改 `get` 和 `set` 块中的语句，而无需更改依赖于该属性的类。

![image](img/sq.jpg) **提示** 你可能注意到，在清单 4-4 中，我将传递给 `View` 方法的第二个参数强制转换为对象。这是因为 `View` 方法有一个接受两个 `String` 参数的重载，其含义与接受一个 `String` 和一个对象的重载不同。为了避免调用错误的重载，我显式地转换了第二个参数。我将在第 20 章中回到 `View` 方法及其重载的讨论。

你可以通过启动项目并导航到 `/Home/AutoProperty`（该路径指向 `AutoProperty` 操作方法，并且将是本章测试每个示例的模式）来查看此示例的效果。因为我从操作方法向视图传递了一个字符串，所以我会以文本形式（而非屏幕截图）向你展示结果。以下是访问清单 4-4 中操作方法的结果：

```
Product name: Kayak
```

属性本身很好用，但当你有一个包含大量属性的类时，它们会变得繁琐，所有这些属性都充当访问字段的中介，导致类文件冗长且不必要，如清单 4-5 所示，该清单展示了我在 `Product.cs` 文件中向 `Product` 类添加的一些额外属性。

**清单 4-5.** `Product.cs` 文件中的冗长属性定义

```
namespace LanguageFeatures.Models {

public class Product {
        private int productID;
        private string name;
        private string description;
        private decimal price;
        private string category;

public int ProductID {
            get { return productID; }
            set { productID = value; }
        }

public string Name {
            get { return name; }
            set { name = value; }
        }

public string Description {
            get { return description; }
            set { description = value; }
        }

//...等等...
    }
}
```

我想要的是属性的灵活性，但又不必重复编写 getter 和 setter。解决方案是*自动实现的属性*，也称为*自动属性*。通过自动属性，你可以创建字段支持属性的模式，而无需定义字段或指定 getter 和 setter 中的代码，如清单 4-6 所示。

**清单 4-6.** 在 `Product.cs` 文件中使用自动实现的属性

```
namespace LanguageFeatures.Models {

public class Product {
        public int ProductID { get; set; }
        public string Name { get; set; }
        public string Description { get; set; }
        public decimal Price { get; set; }
        public string Category { set; get; }
    }
}
```

请注意，我没有定义 getter 和 setter 的主体，也没有定义属性所支持的字段。这两者都由 C# 编译器在编译类时为我完成。使用自动属性与使用常规属性没有区别；清单 4-4 中操作方法中的代码无需任何修改即可工作。

通过使用自动属性，我节省了一些打字工作，创建了更易于阅读的代码，同时仍然保留了属性提供的灵活性。如果有一天我需要更改属性的实现方式，我可以回到常规属性格式。作为演示，清单 4-7 展示了如果我需要更改 `Name` 属性的组合方式，我需要做什么。

**清单 4-7.** 在 `Product.cs` 文件中从自动属性回退到常规属性

```
namespace LanguageFeatures.Models {

public class Product {
        private string name;

public int ProductID { get; set; }

public string Name {
            get {
                return ProductID + name;
            }
            set {
                name = value;
            }
        }

public string Description { get; set; }
        public decimal Price { get; set; }
        public string Category { set; get; }
    }
}
```

![image](img/sq.jpg) **注意** 请注意，我必须同时实现 getter 和 setter 才能回到常规属性。C# 不支持在单个属性中混合使用自动样式和常规样式的 getter 和 setter。

## 使用对象和集合初始化器

另一个繁琐的编程任务是构造一个新对象，然后为属性赋值，如清单 4-8 所示，该清单展示了向 `Home` 控制器添加 `CreateProduct` 操作方法。

**清单 4-8.** 在 `HomeController.cs` 文件中使用属性构造和初始化对象

```
using System;
using System.Web.Mvc;
using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {

public string Index() {
            return "Navigate to a URL to show an example";
        }

public ViewResult AutoProperty() {
            // ...为简洁起见省略了语句...
        }

public ViewResult CreateProduct() {

// 创建一个新的 Product 对象
            Product myProduct = new Product();

// 设置属性值
            myProduct.ProductID = 100;
            myProduct.Name = "Kayak";
            myProduct.Description = "A boat for one person";
            myProduct.Price = 275M;
            myProduct.Category = "Watersports";

return View("Result",
                (object)String.Format("Category: {0}", myProduct.Category));
        }
    }
}
```

我经历了三个阶段来创建一个 `Product` 对象并生成结果：创建对象、设置参数值，然后调用 `View` 方法以便通过视图显示结果。幸运的是，我可以使用*对象初始化器*功能，它允许我在一个步骤中创建并填充 `Product` 实例，如清单 4-9 所示。

**清单 4-9.** 在 `HomeController.cs` 文件中使用对象初始化器功能

```
...
public ViewResult CreateProduct() {

// 创建并填充一个新的 Product 对象
    Product myProduct = new Product {
        ProductID = 100, Name = "Kayak",
        Description = "A boat for one person",
        Price = 275M, Category = "Watersports"
    };

return View("Result",
        (object)String.Format("Category: {0}", myProduct.Category));
}
...
```

在 `Product` 名称调用后的花括号（`{}`）构成了*初始化器*，我使用它在构造过程中为参数提供值。同样的功能让我可以在构造过程中初始化集合和数组的内容，如清单 4-10 所示。

**清单 4-10.** 在 `HomeController.cs` 文件中初始化集合和数组

```
using System;
using System.Collections.Generic;
using System.Web.Mvc;
using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {

public string Index() {
            return "Navigate to a URL to show an example";
        }

// ...为简洁起见省略了其他操作方法...

public ViewResult CreateCollection() {
            string[] stringArray = { "apple", "orange", "plum" };

List<int> intList = new List<int> { 10, 20, 30, 40 };
```



```csharp
Dictionary<string, int> myDict = new Dictionary<string, int> {
    { "apple", 10 }, { "orange", 20 }, { "plum", 30 }
};

return View("Result", (object)stringArray[1]);
```

该清单演示了如何构造并初始化一个数组以及来自泛型集合库的两个类。此功能是一种语法便利——它只是让 C# 用起来更顺手，但没有任何其他影响或益处。

## 使用扩展方法

扩展方法是一种便捷的方式，可以为那些你不拥有且无法直接修改的类添加方法。清单 4-11 展示了一个 `ShoppingCart` 类，我将其添加到 `Models` 文件夹下的 `ShoppingCart.cs` 文件中，该类表示一个 `Product` 对象的集合。

**清单 4-11**. `ShoppingCart.cs` 文件中的 `ShoppingCart` 类

```csharp
using System.Collections.Generic;

namespace LanguageFeatures.Models {

public class ShoppingCart {
        public List<Product> Products { get; set; }
    }
}
```

这是一个简单的类，作为 `Product` 对象 `List` 的包装器（此示例中我只需要一个基础类）。假设我需要能够计算 `ShoppingCart` 类中 `Product` 对象的总价值，但我无法修改该类本身，可能是因为它来自第三方且我没有源代码。我可以使用扩展方法来添加所需的功能。清单 4-12 展示了我在 `Models` 文件夹下的 `MyExtensionMethods.cs` 文件中添加的 `MyExtensionMethods` 类。

**清单 4-12**. 在 `MyExtensionMethods.cs` 文件中定义扩展方法

```csharp
namespace LanguageFeatures.Models {

public static class MyExtensionMethods {

public static decimal TotalPrices(this ShoppingCart cartParam) {
            decimal total = 0;
            foreach (Product prod in cartParam.Products) {
                total += prod.Price;
            }
            return total;
        }
    }
}
```

第一个参数前的 `this` 关键字将 `TotalPrices` 标记为扩展方法。第一个参数告诉 .NET 该扩展方法可以应用于哪个类——此处是 `ShoppingCart`。我可以通过 `cartParam` 参数来引用应用了该扩展方法的 `ShoppingCart` 实例。我的方法枚举了 `ShoppingCart` 中的 `Products`，并返回 `Product.Price` 属性的总和。清单 4-13 展示了我在 `Home` 控制器中添加的一个名为 `UseExtension` 的新操作方法中如何应用扩展方法。

**清单 4-13**. 在 `HomeController.cs` 文件中应用扩展方法

```csharp
using System;
using System.Collections.Generic;
using System.Web.Mvc;
using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {

public string Index() {
            return "Navigate to a URL to show an example";
        }

// ...为简洁起见，省略了其他操作方法...

public ViewResult UseExtension() {
            // 创建并填充 ShoppingCart
            ShoppingCart cart = new ShoppingCart {
                Products = new List<Product> {
                    new Product {Name = "Kayak", Price = 275M},
                    new Product {Name = "Lifejacket", Price = 48.95M},
                    new Product {Name = "Soccer ball", Price = 19.50M},
                    new Product {Name = "Corner flag", Price = 34.95M}
                }
            };

// 获取购物车中产品的总价值
            decimal cartTotal = cart.TotalPrices();

return View("Result",
                (object)String.Format("Total: {0:c}", cartTotal));
        }
    }
}
```

> **注意**：扩展方法并不能让你突破类为其方法、字段和属性定义的访问规则。你可以通过扩展方法来扩展类的功能，但只能使用你本来就有权访问的类成员。

关键语句是这一行：

```csharp
...
decimal cartTotal = cart.TotalPrices();
...
```

我在 `ShoppingCart` 对象上调用了 `TotalPrices` 方法，就好像它是 `ShoppingCart` 类的一部分一样，尽管它完全是由另一个类定义的扩展方法。如果扩展类在当前类的范围内（即它们属于同一个命名空间，或者属于某个 `using` 语句所引用的命名空间），.NET 就会找到它们。以下是 `UseExtension` 操作方法的结果，你可以通过启动应用程序并导航到 `/Home/UseExtension` URL 来查看：

```
Total: $378.40
```

## 将扩展方法应用于接口

我还可以创建应用于接口的扩展方法，这允许我在所有实现该接口的类上调用该扩展方法。清单 4-14 展示了更新后的 `ShoppingCart` 类，它实现了 `IEnumerable<Product>` 接口。

**清单 4-14**. 在 `ShoppingCart.cs` 文件中实现接口

```csharp
using System.Collections;
using System.Collections.Generic;

namespace LanguageFeatures.Models {

public class ShoppingCart : IEnumerable<Product> {

public List<Product> Products { get; set; }

public IEnumerator<Product> GetEnumerator() {
            return Products.GetEnumerator();
        }

IEnumerator IEnumerable.GetEnumerator() {
            return GetEnumerator();
        }
    }
}
```

我现在可以更新扩展方法，使其处理 `IEnumerable<Product>`，如清单 4-15 所示。

**清单 4-15**. 在 `MyExtensionMethods.cs` 文件中作用于接口的扩展方法

```csharp
using System.Collections.Generic;

namespace LanguageFeatures.Models {

public static class MyExtensionMethods {

public static decimal TotalPrices(this IEnumerable<Product> productEnum) {
            decimal total = 0;
            foreach (Product prod in productEnum) {
                total += prod.Price;
            }
            return total;
        }
    }
}
```

第一个参数类型已更改为 `IEnumerable<Product>`，这意味着方法体中的 `foreach` 循环直接作用于 `Product` 对象。切换到接口意味着我可以计算任何 `IEnumerable<Product>` 所枚举的 `Product` 对象的总价值，这包括 `ShoppingCart` 的实例，也包括 `Products` 数组，如清单 4-16 所示。

**清单 4-16**. 在 `HomeController.cs` 文件中将扩展方法应用于接口的实现

```csharp
using System;
using System.Collections.Generic;
using System.Web.Mvc;
using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {

public string Index() {
            return "Navigate to a URL to show an example";
        }

// ...为简洁起见，省略了其他操作方法...

public ViewResult UseExtensionEnumerable() {

IEnumerable<Product> products = new ShoppingCart {
                Products = new List<Product> {
                    new Product {Name = "Kayak", Price = 275M},
                    new Product {Name = "Lifejacket", Price = 48.95M},
                    new Product {Name = "Soccer ball", Price = 19.50M},
                    new Product {Name = "Corner flag", Price = 34.95M}
                }
            };
```



```csharp
// 创建并填充一个 Product 对象数组
Product[] productArray = {
    new Product {Name = "Kayak", Price = 275M},
    new Product {Name = "Lifejacket", Price = 48.95M},
    new Product {Name = "Soccer ball", Price = 19.50M},
    new Product {Name = "Corner flag", Price = 34.95M}
};

// 获取购物车中产品的总价
decimal cartTotal = products.TotalPrices();
decimal arrayTotal = products.TotalPrices();

return View("Result",
    (object)String.Format("Cart Total: {0}, Array Total: {1}",
        cartTotal, arrayTotal));
}
}
}
```

![image](img/sq.jpg) **注意**  C# 数组实现 `IEnumerable<T>` 接口的方式有点不寻常。你不会在 MSDN 文档的已实现接口列表中找到它。这种支持由编译器处理，以便早期版本的 C# 代码仍能编译。虽然奇怪，但确实如此。我本可以在本例中使用另一个泛型集合类，但我想展示我对 C# 规范中晦涩角落的了解。同样奇怪，但确实如此。

如果你启动项目并定位到该操作方法，你将看到以下结果，这表明无论 `Product` 对象是如何收集的，我从扩展方法中得到的结果都是相同的：

```
Cart Total: 378.40, Array Total: 378.40
```

## 创建过滤扩展方法

关于扩展方法，我想向你展示的最后一点是，它们可以用来过滤对象集合。一个操作于 `IEnumerable<T>` 并返回 `IEnumerable<T>` 的扩展方法，可以使用 `yield` 关键字对源数据中的项应用选择条件，从而生成一个缩减后的结果集。清单 4-17 演示了这样一个方法，我已将其添加到 `MyExtensionMethods` 类中。

***清单 4-17***.  `MyExtensionMethods.cs` 文件中的过滤扩展方法

```csharp
using System.Collections.Generic;

namespace LanguageFeatures.Models {

public static class MyExtensionMethods {

public static decimal TotalPrices(this IEnumerable<Product> productEnum) {
            decimal total = 0;
            foreach (Product prod in productEnum) {
                total += prod.Price;
            }
            return total;
        }

public static IEnumerable<Product> FilterByCategory(
                this IEnumerable<Product> productEnum, string categoryParam) {

foreach (Product prod in productEnum) {
                if (prod.Category == categoryParam) {
                    yield return prod;
                }
            }
        }
    }
}
```

这个名为 `FilterByCategory` 的扩展方法接受一个额外的参数，允许我在调用该方法时注入一个过滤条件。那些 `Category` 属性与参数匹配的 `Product` 对象会包含在返回的 `IEnumerable<Product>` 结果中，而不匹配的则被丢弃。清单 4-18 展示了此方法的使用。

***清单 4-18***.  在 `HomeController.cs` 文件中使用过滤扩展方法

```csharp
using System;
using System.Collections.Generic;
using System.Web.Mvc;
using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {

public class HomeController : Controller {

public string Index() {
            return "Navigate to a URL to show an example";
        }

// ... 为简洁起见，省略了其他操作方法...

public ViewResult UseFilterExtensionMethod() {

IEnumerable<Product> products = new ShoppingCart {
                Products = new List<Product> {
                    new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
                    new Product {Name = "Lifejacket", Category = "Watersports",
                       Price = 48.95M},
                    new Product {Name = "Soccer ball", Category = "Soccer",
                       Price = 19.50M},
                    new Product {Name = "Corner flag", Category = "Soccer",
                       Price = 34.95M}
                }
            };

decimal total = 0;
            foreach (Product prod in products.FilterByCategory("Soccer")) {
                total += prod.Price;
            }

return View("Result", (object)String.Format("Total: {0}", total));
        }
    }
}
```

当我在 `ShoppingCart` 上调用 `FilterByCategory` 方法时，只有属于 `Soccer` 类别的 `Products` 会被返回。如果你启动项目并定位到 `UseFilterExtensionMethod` 操作方法，你将看到以下结果，即 `Soccer` 产品价格的总和：

```
Total: 54.45
```

## 使用 Lambda 表达式

我可以使用委托来使我的 `FilterByCategory` 方法更加通用。这样，针对每个 `Product` 调用的委托可以按照我选择的任何方式过滤对象，如清单 4-19 所示，该清单展示了我在 `MyExtensionMethods` 类中添加的 `Filter` 扩展方法。

***清单 4-19***.  在 `MyExtensionMethods.cs` 文件的扩展方法中使用委托

```csharp
using System;
using System.Collections.Generic;

namespace LanguageFeatures.Models {

public static class MyExtensionMethods {

public static decimal TotalPrices(this IEnumerable<Product> productEnum) {
            decimal total = 0;
            foreach (Product prod in productEnum) {
                total += prod.Price;
            }
            return total;
        }

public static IEnumerable<Product> FilterByCategory(
                this IEnumerable<Product> productEnum, string categoryParam) {

foreach (Product prod in productEnum) {
                if (prod.Category == categoryParam) {
                    yield return prod;
                }
            }
        }

public static IEnumerable<Product> Filter(
              this IEnumerable<Product> productEnum, Func<Product, bool> selectorParam) {

foreach (Product prod in productEnum) {
                if (selectorParam(prod)) {
                    yield return prod;
                }
            }
        }
    }
}
```

我使用了一个 `Func` 作为过滤参数，这意味着我不需要将委托定义为一个类型。该委托接受一个 `Product` 参数并返回一个 `bool`，如果该 `Product` 应包含在结果中，则返回 `true`。这种安排的另一方面有点冗长，如清单 4-20 所示，该清单展示了我在 `Home` 控制器的 `UseFilterExtensionMethod` 操作方法中所做的更改。

***清单 4-20***.  在 `HomeController.cs` 文件中使用带有 `Func` 的过滤扩展方法

```csharp
...
public ViewResult UseFilterExtensionMethod() {

// 创建并填充 ShoppingCart
    IEnumerable<Product> products = new ShoppingCart {
        Products = new List<Product> {
            new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
            new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
            new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
            new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
        }
    };

Func<Product, bool> categoryFilter = delegate(Product prod) {
        return prod.Category == "Soccer";
    };

decimal total = 0;
```



```  
foreach (Product prod in products.Filter(categoryFilter)) {  
    total += prod.Price;  
}  
return View("Result", (object)String.Format("Total: {0}", total));  
}  
...  
```  

从某种意义上说，我已经向前迈进了一步，因为现在我可以使用委托中指定的任何条件来过滤 `Product` 对象，但我必须为每种想要的过滤方式定义一个 `Func`，这并不理想。更简洁的替代方案是使用 *lambda 表达式*，这是一种在委托中表达方法体的简洁格式。我可以用它来替换操作方法中的委托定义，如清单 4-21 所示。

**清单 4-21.** 在 `HomeController.cs` 文件中使用 Lambda 表达式替换委托定义

```  
...  
public ViewResult UseFilterExtensionMethod() {  

    // 创建并填充 ShoppingCart  
    IEnumerable<Product> products = new ShoppingCart {  
        Products = new List<Product> {  
            new Product {Name = "Kayak", Category = "Watersports", Price = 275M},  
            new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},  
            new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},  
            new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}  
        }  
    };  

    Func<Product, bool> categoryFilter = prod => prod.Category == "Soccer";  

    decimal total = 0;  

    foreach (Product prod in products.Filter(categoryFilter)) {  
        total += prod.Price;  
    }  
    return View("Result", (object)String.Format("Total: {0}", total));  
}  
...  
```  

lambda 表达式以粗体显示。参数无需指定类型，编译器会自动推断。`=>` 字符读作“goes to”，它将参数与 lambda 表达式的结果连接起来。在我的示例中，名为 `prod` 的 `Product` 参数指向一个 `bool` 结果，如果 `prod` 的 `Category` 参数等于 `Soccer`，则该结果为 `true`。我还可以通过完全省略 `Func` 来使语法更加紧凑，如清单 4-22 所示。

**清单 4-22.** 在 `HomeController.cs` 文件中不使用 `Func` 的 Lambda 表达式

```  
...  
public ViewResult UseFilterExtensionMethod() {  

    IEnumerable<Product> products = new ShoppingCart {  
        Products = new List<Product> {  
            new Product {Name = "Kayak", Category = "Watersports", Price = 275M},  
            new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},  
            new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},  
            new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}  
        }  
    };  

    decimal total = 0;  

    foreach (Product prod in products.Filter (prod => prod.Category == "Soccer")) {  
        total += prod.Price;  
    }  
    return View("Result", (object)String.Format("Total: {0}", total));  
}  
...  
```  

在这个示例中，我将 lambda 表达式作为参数提供给 `Filter` 方法。这是一种表达我想要应用的过滤器的简洁而自然的方式。我可以通过扩展 lambda 表达式的结果部分来组合多个过滤器，如清单 4-23 所示。

**清单 4-23.** 在 `HomeController.cs` 文件中扩展 Lambda 表达式所表达的过滤条件

```  
...  
public ViewResult UseFilterExtensionMethod() {  

    IEnumerable<Product> products = new ShoppingCart {  
        Products = new List<Product> {  
            new Product {Name = "Kayak", Category = "Watersports", Price = 275M},  
            new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},  
            new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},  
            new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}  
        }  
    };  

    decimal total = 0;  

    foreach (Product prod in products  
                .Filter(prod => prod.Category == "Soccer" || prod.Price > 20)) {  
        total += prod.Price;  
    }  
    return View("Result", (object)String.Format("Total: {0}", total));  
}  
...  
```  

这个修改后的 lambda 表达式将匹配属于 `Soccer` 类别或 `Price` 属性大于 20 的 `Product` 对象。

### Lambda 表达式的其他形式

我不需要在 lambda 表达式中表达委托的逻辑。我也可以轻松地调用一个方法，如下所示：

`prod => EvaluateProduct(prod)`

如果我需要一个具有多个参数的委托的 lambda 表达式，我必须将参数括在括号中，如下所示：

`(prod, count) => prod.Price > 20 && count > 0`

最后，如果我在 lambda 表达式中需要包含多条语句的逻辑，我可以使用花括号（`{}`）并以 `return` 语句结束，如下所示：

`(prod, count) => {  
    //...多条代码语句  
    return result;  
}`

你不必在代码中使用 lambda 表达式，但它们是一种简洁、易读且清晰表达复杂函数的好方法。我非常喜欢它们，你会在本书中频繁看到它们的使用。

## 使用自动类型推断

C# 的 `var` 关键字允许你在不显式指定变量类型的情况下定义局部变量，如清单 4-24 所示。这被称为*类型推断*，或*隐式类型*。

**清单 4-24.** 使用类型推断

```  
..  
var myVariable = new Product { Name = "Kayak", Category = "Watersports", Price = 275M };  

string name = myVariable.Name;  // 合法  
int count = myVariable.Count;   // 编译器错误  
...  
```  

这并不是说 `myVariable` 没有类型。只是我要求编译器从代码中推断出它的类型。从后面的语句中你可以看到，编译器只允许调用推断出的类（本例中为 `Product`）的成员。

## 使用匿名类型

通过结合对象初始化器和类型推断，我可以创建简单的数据存储对象，而无需定义相应的类或结构。清单 4-25 展示了一个示例。

**清单 4-25.** 创建匿名类型

```  
...  
var myAnonType = new {  
    Name = "MVC",  
    Category = "Pattern"  
};  
...  
```  

在这个示例中，`myAnonType` 是一个匿名类型的对象。这并不意味着它像 JavaScript 变量那样是动态的。它只是意味着类型定义将由编译器自动创建。强类型仍然被强制执行。例如，你只能获取和设置在初始化器中定义的属性。

C# 编译器根据初始化器中参数的名称和类型生成类。具有相同属性名称和类型的两个匿名类型对象将被分配给同一个自动生成的类。这意味着我可以创建匿名类型对象的数组，如清单 4-26 所示，该清单展示了我在 `Home` 控制器中添加的 `CreateAnonArray` 操作方法。

**清单 4-26.** 在 `HomeController.cs` 文件中创建匿名类型对象数组

```  
using System;  
using System.Collections.Generic;  
using System.Text;  
using System.Web.Mvc;  
using LanguageFeatures.Models;  

namespace LanguageFeatures.Controllers {  
    public class HomeController : Controller {  

        public string Index() {  
            return "Navigate to a URL to show an example";  
        }  

        // ...为简洁起见，省略了其他操作方法...  

        public ViewResult CreateAnonArray() {  

            var oddsAndEnds = new[] {  
                new { Name = "MVC", Category = "Pattern"},  
                new { Name = "Hat", Category = "Clothing"},  
                new { Name = "Apple", Category = "Fruit"}  
            };  
```



```csharp
StringBuilder result = new StringBuilder();
foreach (var item in oddsAndEnds) {
    result.Append(item.Name).Append("");
}

return View("Result", (object)result.ToString());
```

请注意，我使用 `var` 来声明变量数组。我必须这样做，因为我没有一个类型可以指定，就像在常规类型化数组中那样。尽管我没有为这些对象中的任何一个定义类，但我仍然可以枚举数组的内容，并从每个对象中读取 `Name` 属性的值。这一点很重要，因为如果没有这个特性，我根本无法创建匿名类型对象的数组。或者更确切地说，我*可以*创建数组，但我无法对它们进行任何有用的操作。如果你运行示例并定位到该操作方法，你将看到以下结果：

```
MVC Hat Apple
```

## 执行语言集成查询

到目前为止，我所描述的所有特性都在 LINQ 中得到了很好的应用。我喜欢 LINQ。它是 .NET 中一个精彩且引人注目的补充。如果你从未使用过 LINQ，那你一直错过了一个好东西。LINQ 是一种类似 SQL 的语法，用于查询类中的数据。想象一下，我有一个 `Product` 对象的集合，我想找出价格最高的三个，并将它们传递给 `View` 方法。如果没有 LINQ，我最终会得到类似于清单 4-27 的代码，它展示了我在 `Home` 控制器中添加的 `FindProducts` 操作方法。

**清单 4-27.** 在 `HomeController.cs` 文件中不使用 LINQ 进行查询

```csharp
...
public ViewResult FindProducts() {

Product[] products = {
        new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
        new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
        new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
        new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
    };

// 定义用于保存结果的数组
    Product[] foundProducts = new Product[3];
    // 对数组内容进行排序
    Array.Sort(products, (item1, item2) => {
        return Comparer<decimal>.Default.Compare(item1.Price, item2.Price);
    });
    // 获取数组中的前三个项目作为结果
    Array.Copy(products, foundProducts, 3);

// 创建结果
    StringBuilder result = new StringBuilder();
    foreach (Product p in foundProducts) {
        result.AppendFormat("Price: {0} ", p.Price);
    }

return View("Result", (object)result.ToString());
}
...
```

使用 LINQ，我可以显著简化查询过程，如清单 4-28 所示。

**清单 4-28.** 在 `HomeController.cs` 文件中使用 LINQ 查询数据

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Web.Mvc;
using LanguageFeatures.Models;

namespace LanguageFeatures.Controllers {
    public class HomeController : Controller {

public string Index() {
            return "Navigate to a URL to show an example";
        }

// ...为简洁起见，省略了其他操作方法...

public ViewResult FindProducts() {

Product[] products = {
             new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
             new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
             new Product {Name = "Soccer ball", Category = "Watersports", Price = 19.50M},
             new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
            };

var foundProducts = from match in products
                                orderby match.Price descending
                                select new { match.Name, match.Price };

// 创建结果
            int count = 0;
            StringBuilder result = new StringBuilder();
            foreach (var p in foundProducts) {
                result.AppendFormat("Price: {0} ", p.Price);
                if (++count == 3) {
                    break;
                }
            }

return View("Result", (object)result.ToString());
        }
    }
}
```

这整洁多了。你可以看到以粗体显示的类似 SQL 的查询。我按降序对 `Product` 对象进行排序，并使用 `select` 关键字返回一个仅包含 `Name` 和 `Price` 属性的匿名类型。这种 LINQ 风格被称为*查询语法*，这是开发人员在开始使用 LINQ 时感觉最舒服的一种。这个查询的一个小问题是，它为源查询中使用的数组中的每个 `Product` 返回一个匿名类型对象，所以我需要处理结果以获取前三个并打印出详细信息。

然而，如果你愿意放弃查询语法的简洁性，你可以从 LINQ 中获得更强大的功能。另一种选择是*点标记语法*，或*点表示法*，它基于扩展方法。清单 4-29 展示了用于处理 `Product` 对象的这种替代语法。

**清单 4-29.** 在 `HomeController.cs` 文件中使用 LINQ 点表示法

```csharp
...
public ViewResult FindProducts() {

Product[] products = {
        new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
        new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
        new Product {Name = "Soccer ball", Category = "Watersports", Price = 19.50M},
        new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
    };

var foundProducts = products.OrderByDescending(e => e.Price)
                            .Take(3)
                            .Select(e => new { e.Name, e.Price });

StringBuilder result = new StringBuilder();
    foreach (var p in foundProducts) {
        result.AppendFormat("Price: {0} ", p.Price);
    }

return View("Result", (object)result.ToString());
}
...
```

这个以粗体显示的 LINQ 查询，看起来不如用查询语法表达的那个美观，但并非所有 LINQ 特性都有对应的 C# 关键字。对于复杂的 LINQ 查询，我需要转而使用扩展方法。清单中的每个 LINQ 扩展方法都应用于 `IEnumerable<T>`，并且也返回一个 `IEnumerable<T>`，这允许我将这些方法链接在一起以形成复杂的查询。

![image](img/sq.jpg) **注意** 所有 LINQ 扩展方法都在 `System.Linq` 命名空间中，你必须通过 `using` 语句将其引入作用域，然后才能进行查询。Visual Studio 会自动将 `System.Linq` 命名空间添加到控制器类中，但在 MVC 项目的其他地方，你可能需要手动添加它。

`OrderByDescending` 方法重新排列数据源中的项目。在这种情况下，lambda 表达式返回我想要用于比较的值。`Take` 方法从结果的前面返回指定数量的项目（这是我使用查询语法无法做到的）。`Select` 方法允许我投影结果，指定我想要的形状。在这种情况下，我投影了一个包含 `Name` 和 `Price` 属性的匿名对象。

![image](img/sq.jpg) **提示** 请注意，我无需指定匿名类型中属性的名称。C# 已经从我选择的 `Select` 方法中的属性推断出了这一点。

表 4-2 描述了最有用的 LINQ 扩展方法。在本书的其余部分，我会大量使用 LINQ，当你遇到一个以前没见过的扩展方法时，回头查阅此表可能会很有帮助。表中显示的所有 LINQ 方法都作用于 `IEnumerable<T>`。

表 4-2. 一些有用的 LINQ 扩展方法



| 扩展方法 | 描述 | 延迟执行 |
| --- | --- | --- |
| `All` | 如果源数据中的所有项都匹配谓词，则返回 true | 否 |
| `Any` | 如果源数据中至少有一项匹配谓词，则返回 true | 否 |
| `Contains` | 如果数据源包含特定项或值，则返回 true | 否 |
| `Count` | 返回数据源中的项数 | 否 |
| `First` | 返回数据源中的第一项 | 否 |
| `FirstOrDefault` | 返回数据源中的第一项，如果没有项则返回默认值 | 否 |
| `Last` | 返回数据源中的最后一项 | 否 |
| `LastOrDefault` | 返回数据源中的最后一项，如果没有项则返回默认值 | 否 |
| `Max` `Min` | 返回由 lambda 表达式指定的最大值或最小值 | 否 |
| `OrderBy` `OrderByDescending` | 根据 lambda 表达式返回的值对源数据进行排序 | 是 |
| `Reverse` | 反转数据源中项的顺序 | 是 |
| `Select` | 从查询中投影结果 | 是 |
| `SelectMany` | 将每个数据项投影到一个项序列中，然后将所有结果序列连接成一个序列 | 是 |
| `Single` | 返回数据源中的第一项，如果有多个匹配项则抛出异常 | 否 |
| `SingleOrDefault` | 返回数据源中的第一项，如果没有项则返回默认值，如果有多个匹配项则抛出异常 | 否 |
| `Skip` `SkipWhile` | 跳过指定数量的元素，或在谓词匹配时跳过 | 是 |
| `Sum` | 对谓词选择的值进行求和 | 否 |
| `Take` `TakeWhile` | 从数据源开头选择指定数量的元素，或在谓词匹配时选择项 | 是 |
| `ToArray` `ToDictionary` `ToList` | 将数据源转换为数组或其他集合类型 | 否 |
| `Where` | 从数据源中筛选出不匹配谓词的项 | 是 |

## 理解延迟执行的 LINQ 查询

你会注意到表 2 中包含一个“延迟执行”列。LINQ 查询中扩展方法的执行方式存在一种有趣的变化。仅包含延迟执行方法的查询在枚举结果中的项之前不会执行，如清单 4-30 所示，该清单展示了 `FindProducts` 操作方法的一个简单更改。

**清单 4-30.** 在 `HomeController.cs` 文件的查询中使用延迟执行的 LINQ 扩展方法

```
...
public ViewResult FindProducts() {

Product[] products = {
        new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
        new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
        new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
        new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
    };

var foundProducts = products.OrderByDescending(e => e.Price)
                            .Take(3)
                            .Select(e => new {
                                e.Name,
                                e.Price
                            });

products[2] = new Product { Name = "Stadium", Price = 79600M };

StringBuilder result = new StringBuilder();
    foreach (var p in foundProducts) {
        result.AppendFormat("Price: {0} ", p.Price);
    }

return View("Result", (object)result.ToString());
}
...
```

在定义 LINQ 查询和枚举结果之间，我更改了 `products` 数组中的一项。此示例的输出如下：

```
Price: 79600 Price: 275 Price: 48.95
```

你可以看到，查询直到枚举结果时才被评估，因此我所做的更改——将 `Stadium` 引入 `Product` 数组——会反映在输出中。

![image](img/sq.jpg) **提示** 延迟执行的 LINQ 扩展方法带来的一个有趣特性是，每次枚举结果时都会从头开始评估查询，这意味着你可以随着源数据的变化重复执行查询，并获得反映源数据当前状态的结果。

相比之下，使用任何非延迟执行的扩展方法都会导致 LINQ 查询立即执行。清单 4-31 展示了我添加到 `Home` 控制器的 `SumProducts` 操作方法。

**清单 4-31.** 在 `HomeController.cs` 文件中立即执行的 LINQ 查询

```
...
public ViewResult SumProducts() {

Product[] products = {
        new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
        new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
        new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
        new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
    };

var results = products.Sum(e => e.Price);

products[2] = new Product { Name = "Stadium", Price = 79500M };

return View("Result",
        (object)String.Format("Sum: {0:c}", results));
}
...
```

此示例使用了非延迟执行的 `Sum` 方法，并产生以下结果：

```
Sum: $378.40
```

你可以看到，价格高得多的 `Stadium` 项并未包含在结果中——这是因为 `Sum` 方法的结果在方法调用时就被评估了，而不是延迟到结果被使用时。

## 使用异步方法

C# 近期的一大新增功能是改进了处理*异步方法*的方式。异步方法会在后台执行工作，并在完成时通知你，从而允许你的代码在后台工作执行期间处理其他事务。异步方法是消除代码瓶颈的重要工具，并允许应用程序利用多个处理器和处理器核心并行执行工作。

C# 和 .NET 对异步方法提供了出色的支持，但代码往往冗长，不熟悉并行编程的开发人员常常会被不寻常的语法所困扰。例如，清单 4-32 展示了一个名为 `GetPageLength` 的异步方法，我在一个名为 `MyAsyncMethods` 的类中定义了它，并将其添加到 `Models` 文件夹中一个名为 `MyAsyncMethods.cs` 的类文件中。

**清单 4-32.** 在 `MyAsyncMethods.cs` 文件中的一个简单异步方法

```
using System.Net.Http;
using System.Threading.Tasks;

namespace LanguageFeatures.Models {

public class MyAsyncMethods {

public static Task<long?> GetPageLength() {

HttpClient client = new HttpClient();

var httpTask = client.GetAsync("http://apress.com");

// 我们可以在等待 HTTP 请求完成时在这里做其他事情

return httpTask.ContinueWith((Task<HttpResponseMessage> antecedent) => {
                return antecedent.Result.Content.Headers.ContentLength;
            });
        }
    }
}
```

![image](img/sq.jpg) **警告** 此示例需要 `System.Net.Http` 程序集，我在本章开始时已将其添加到项目中。

这是一个简单的方法，它使用 `System.Net.Http.HttpClient` 对象请求 Apress 主页的内容并返回其长度。我高亮显示了该方法中容易引起混淆的部分，这是一个*任务延续*的示例。


.NET 中，异步执行的工作以 `Task` 表示。`Task` 对象根据后台工作产生的结果进行强类型化。因此，当我调用 `HttpClient.GetAsync` 方法时，返回的是一个 `Task<HttpResponseMessage>`。这告诉我，请求将在后台执行，并且请求的结果将是一个 `HttpResponseMessage` 对象。

![image](img/sq.jpg) **提示** 当我使用像 *background* 这样的词时，我跳过了很多细节，以便突出对 MVC 世界至关重要的关键点。总的来说，.NET 对异步方法和并行编程的支持非常出色，如果你想创建能够充分利用多核和多处理器硬件的高性能应用程序，我鼓励你进一步了解它。我将在第 19 章中回到 MVC 的异步方法这个话题。

大多数程序员感到困惑的部分是 *continuation*，这是一种机制，用于指定后台任务完成时你想要发生的事情。在示例中，我使用了 `ContinueWith` 方法来处理从 `HttpClient.GetAsync` 方法获得的 `HttpResponseMessage` 对象，我通过一个 lambda 表达式来实现，该表达式返回一个属性的值，这个属性返回我从 Apress Web 服务器获取的内容的长度。请注意，我使用了两次 `return` 关键字：

```
...
return httpTask.ContinueWith((Task<HttpResponseMessage> antecedent) => {
    return antecedent.Result.Content.Headers.ContentLength;
});
...
```

这就是让人头疼的部分。第一次使用 `return` 关键字指定我返回一个 `Task<HttpResponseMessage>` 对象，当任务完成时，它将返回 `ContentLength` 头的长度。`ContentLength` 头返回一个 `long?` 结果（一个可为空的 `long` 值），这意味着我的 `GetPageLength` 方法的结果是 `Task<long?>`，如下所示：

```
...
public static Task<long?> GetPageLength() {
...
```

如果这让你感到困惑，请不要担心——你并不是唯一感到困惑的人。而且这只是一个简单的例子——复杂的异步操作可以使用 `ContinueWith` 方法将大量任务链接在一起，这会创建难以阅读且更难维护的代码。

## 应用 `async` 和 `await` 关键字

微软为 C# 引入了两个关键字，专门用于简化像 `HttpClient.GetAsync` 这样的异步方法的使用。这两个关键字是 `async` 和 `await`，你可以在清单 4-33 中看到我如何使用它们来简化我的示例方法。

***清单 4-33***. 在 `MyAsyncMethods.cs` 文件中使用 `async` 和 `await` 关键字

```
using System.Net.Http;
using System.Threading.Tasks;

namespace LanguageFeatures.Models {

public class MyAsyncMethods {

public async static Task<long?> GetPageLength() {

HttpClient client = new HttpClient();

var httpMessage = await client.GetAsync("http://apress.com");

// 在等待 HTTP 请求完成时，我们可以在这里做其他事情
            return httpMessage.Content.Headers.ContentLength;
        }
    }
}
```

我在调用异步方法时使用了 `await` 关键字。这告诉 C# 编译器，我想要等待 `GetAsync` 方法返回的 `Task` 的结果，然后继续执行同一个方法中的其他语句。

应用 `await` 关键字意味着我可以将 `GetAsync` 方法的结果视为一个常规方法，并直接将返回的 `HttpResponseMessage` 对象赋值给一个变量。更棒的是，我可以以正常方式使用 `return` 关键字从其他方法产生结果——在这个例子中，就是 `ContentLength` 属性的值。这是一种更自然的技术，意味着我不必担心 `ContinueWith` 方法和多次使用 `return` 关键字。

当你使用 `await` 关键字时，还必须像我在示例中所做的那样，在方法签名中添加 `async` 关键字。方法结果类型不会改变——我的示例 `GetPageLength` 方法仍然返回一个 `Task<long?>`。这是因为 `await` 和 `async` 是通过一些巧妙的编译器技巧实现的，这意味着它们允许更自然的语法，但不会改变应用它们的方法中实际发生的事情。调用我的 `GetPageLength` 方法的人仍然需要处理一个 `Task<long?>` 结果，因为仍然有一个后台操作会产生一个可为空的 `long`——当然，该程序员也可以选择使用 `await` 和 `async` 关键字。

![image](img/sq.jpg) **注意** 你会注意到，我没有提供一个 MVC 示例供你测试 `async` 和 `await` 关键字。这是因为在 MVC 控制器中使用异步方法需要一种特殊的技术，在我于第 19 章中介绍它之前，我有大量信息要呈现给你。

## 总结

在本章中，我向你概述了一个高效的 MVC 程序员需要了解的关键 C# 语言特性。这些特性被整合在 LINQ 中，我将在本书中一直使用它来查询数据。正如我所说，我是 LINQ 的忠实粉丝，它在 MVC 应用程序中扮演着重要角色。我还向你展示了 `async` 和 `await` 关键字，它们使得使用异步方法更加容易——我将在第 19 章中回到这个话题，届时我将向你展示一种将异步编程集成到 MVC 控制器中的高级技术。

在下一章中，我将把注意力转向 Razor 视图引擎，这是将动态数据插入视图的机制。

