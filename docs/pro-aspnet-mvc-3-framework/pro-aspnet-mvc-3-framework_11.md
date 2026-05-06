# 排版后的内容

### 清单 5-5. 从自动属性还原为常规属性

```csharp
public class Product {

    private string name;

    public int ProductID { get; set; }

    public string Name {

        get { return ProductID + name;}

        set { name = value; }

    }

    public string Description { get; set;}

    public decimal Price { get; set; }

    public string Category { set; get;}

}
```

> **注意** 请注意，我们必须同时实现 getter 和 setter 才能还原为常规属性。C# 不支持混合使用自动风格和常规风格的 getter 和 setter。

### 使用对象和集合初始化器

另一项繁琐的编程任务是构造一个新对象，然后为属性赋值，如清单 5-6 所示。

### 清单 5-6. 使用属性构造并初始化对象

```csharp
using System;

class Program {

    static void Main(string[] args) {

        // 创建一个新的 Product 对象
        Product myProduct = new Product();

        // 设置属性值
        myProduct.ProductID = 100;
        myProduct.Name = "Kayak";
        myProduct.Description = "A boat for one person";
        myProduct.Price = 275M;
        myProduct.Category = "Watersports";

        // 处理产品
        ProcessProduct(myProduct);

    }

    private static void ProcessProduct(Product prodParam) {

        //... *以某种方式处理产品的语句*

    }

}
```

我们必须经过三个阶段才能创建一个 `Product` 对象并将其传递给 `ProcessProduct` 方法：创建对象、设置参数值，然后调用方法。幸运的是，我们可以使用*对象初始化器*功能，它允许我们一次性完成所有操作，如清单 5-7 所示。

### 清单 5-7. 使用对象初始化器功能

```csharp
class Program {

    static void Main(string[] args) {

        // 创建一个新的 Product 对象
        ProcessProduct(new Product {

            ProductID = 100, Name = "Kayak",

            Description = "A boat for one person",

            Price = 275M, Category = "Watersports"

        });

    }

    private static void ProcessProduct(Product prodParam) {

        //...以某种方式处理产品的语句

    }

}
```

`Product` 构造函数调用后的花括号（`{}`）就是初始化器。我们可以在构造过程中为参数提供值。这样得到的是一个 `Product` 类的实例，我们可以直接将其传递给 `ProcessProduct` 方法，这意味着在初始化过程中我们不需要使用局部变量来引用该 `Product`。同样的功能还允许我们在构造过程中初始化集合和数组的内容，如清单 5-8 所示。

### 清单 5-8. 初始化集合和数组

```csharp
using System.Collections.Generic;

class Program {

    static void Main(string[] args) {

        string[] stringArray = { "apple", "orange", "plum" };

        List<int> intList = new List<int> { 10, 20, 30, 40 };

        Dictionary<string, int> myDict = new Dictionary<string, int> {

            { "apple", 10 },

            { "orange", 20 },

            { "plum", 30 }

        };

    }

}
```

清单 5-8 演示了如何构造并初始化一个数组以及来自泛型集合库的两个类。这个功能是一种语法便利——它只是让 C# 使用起来更顺手，没有其他影响或好处。

### 使用扩展方法

扩展方法是一种便捷的方式，可以为那些你不拥有所有权因而无法直接修改的类添加方法。清单 5-9 展示了 `ShoppingCart` 类，它表示一个 `Product` 的集合。

### 清单 5-9. ShoppingCart 类

```csharp
using System.Collections.Generic;

public class ShoppingCart {

    public List<Product> Products { get; set; }

}
```

这是一个非常简单的类，充当 `Product` 对象的 `List` 的包装器（对于这个示例，我们只需要一个基本的类）。假设我们需要能够计算 `ShoppingCart` 类中 `Product` 对象的总价值，但我们无法修改该类本身，可能是因为它来自第三方，我们没有源代码。幸运的是，我们可以使用扩展方法来获得我们需要的功能，如清单 5-10 所示。

### 清单 5-10. 定义扩展方法

```csharp
public static class MyExtensionMethods {
```



```csharp
public static decimal TotalPrices(this ShoppingCart cartParam) {

    decimal total = 0;

    foreach (Product prod in cartParam.Products) {

        total += prod.Price;

    }

    return total;

}
```

`this`关键字在第一个参数前将`TotalPrices`标记为扩展方法。第一个参数告诉.NET 该扩展方法可应用于哪个类——此处为`ShoppingCart`。

我们可以通过`cartParam`参数引用已应用扩展方法的`ShoppingCart`实例。该方法枚举`ShoppingCart`中的`Products`，并返回`Product.Price`属性的总和。清单 5-11 展示了如何应用扩展方法。

> **注意**：扩展方法不允许突破类为其方法、字段和属性定义的访问规则。你可以通过扩展方法扩展类的功能，但只能使用你原本就有权访问的类成员。

## 第 5 章 ■ 核心语言特性

### 清单 5-11：应用扩展方法

```csharp
using System;
using System.Collections.Generic;

class Program {
    static void Main(string[] args) {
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
        Console.WriteLine("Total: {0:c}", cartTotal);
    }
}
```

清单 5-11 创建了一个`ShoppingCart`，并使用对象初始化器功能填充了`Product`对象。应用扩展方法的语句以粗体显示。如你所见，我们调用该方法时就像它是`ShoppingCart`类的一部分。另请注意，扩展方法并非定义在使用它的同一个类中。如果扩展类在当前类的范围内（即属于同一命名空间或位于`using`语句引用的命名空间中），.NET 会找到它们。以下是清单 5-11 中类的输出：`Total: $378.40`

### 将扩展方法应用于接口

我们还可以创建应用于接口的扩展方法，这样就能在所有实现该接口的类上调用该扩展方法。清单 5-12 展示了更新后的`ShoppingCart`类，它实现了`IEnumerable<Product>`接口。

### 清单 5-12：在 ShoppingCart 类中实现接口

```csharp
using System.Collections;
using System.Collections.Generic;

public class ShoppingCart : IEnumerable<Product> {
    public List<Product> Products { get; set; }

    public IEnumerator<Product> GetEnumerator() {
        return Products.GetEnumerator();
    }

    IEnumerator IEnumerable.GetEnumerator() {
        return GetEnumerator();
    }
}
```

现在我们可以更新扩展方法，使其处理`IEnumerable<Product>`，如清单 5-13 所示。

### 清单 5-13：在接口上工作的扩展方法

```csharp
using System.Collections.Generic;

public static class MyExtensionMethods {
    public static decimal TotalPrices(this IEnumerable<Product> productEnum) {
        decimal total = 0;
        foreach (Product prod in productEnum) {
            total += prod.Price;
        }
        return total;
    }
}
```

第一个参数类型已改为`IEnumerable<Product>`，这意味着方法体中的`foreach`循环直接作用于参数对象。除此之外，扩展方法保持不变。切换到接口意味着我们可以计算任何`IEnumerable<Product>`所枚举的`Product`的总价值，这包括`ShoppingCart`的实例，也包括`Product`数组，如清单 5-14 所示。

### 清单 5-14：将扩展方法应用于同一接口的不同实现

```csharp
using System;
using System.Collections.Generic;

class Program {
    static void Main(string[] args) {
        // 创建并填充 ShoppingCart
        IEnumerable<Product> products = new ShoppingCart {
```


```csharp
Products = new List<Product> {
    new Product {Name = "Kayak", Price = 275M},
    new Product {Name = "Lifejacket", Price = 48.95M},
    new Product {Name = "Soccer ball", Price = 19.50M},
    new Product {Name = "Corner flag", Price = 34.95M}
};
```

```csharp
// 创建并填充 Product 对象数组
Product[] productArray = {
    new Product {Name = "Kayak", Price = 275M},
    new Product {Name = "Lifejacket", Price = 48.95M},
    new Product {Name = "Soccer ball", Price = 19.50M},
    new Product {Name = "Corner flag", Price = 34.95M}
};

// 获取购物车中产品的总价
decimal cartTotal = products.TotalPrices();
decimal arrayTotal = products.TotalPrices();

Console.WriteLine("购物车总价: {0:c}", cartTotal);
Console.WriteLine("数组总价: {0:c}", arrayTotal);
```

> **注意** C# 数组实现 `IEnumerable<T>` 接口的方式有点奇怪。你在 MSDN 文档的实现接口列表中找不到它。这种支持由编译器处理，以便早期版本的 C# 代码仍能编译。虽然奇怪，但确实如此。在这个例子中，我们本可以使用其他泛型集合类，但我们想展示对 C# 规范中晦涩角落的了解。同样奇怪，但确实如此。

如果你编译并运行清单 5-14 中的类，你将看到以下结果，这表明无论 `Product` 对象如何收集，我们从扩展方法中得到的结果都是相同的：

```
购物车总价: $378.40
数组总价: $378.40
```

### 创建过滤扩展方法

关于扩展方法，我们最后想展示的是它们可以用于过滤对象集合。一个操作于 `IEnumerable<T>` 并返回 `IEnumerable<T>` 的扩展方法，可以使用 `yield` 关键字对源数据中的项目应用选择条件，从而生成一个缩减的结果集。清单 5-15 演示了这样一个方法。

*清单 5-15. 过滤扩展方法*

```csharp
public static IEnumerable<Product> FilterByCategory(
    this IEnumerable<Product> productEnum, string categoryParam) {
    foreach (Product prod in productEnum) {
        if (prod.Category == categoryParam) {
            yield return prod;
        }
    }
}
```

这个名为 `FilterByCategory` 的扩展方法接受一个额外参数，允许我们在调用方法时注入过滤条件。那些 `Category` 属性与参数匹配的 `Product` 对象会包含在结果 `IEnumerable<Product>` 中返回，而不匹配的则被丢弃。清单 5-16 展示了此方法的使用。

*清单 5-16. 使用过滤扩展方法*

```csharp
using System;
using System.Collections.Generic;

class Program {
    static void Main(string[] args) {
        // 创建并填充 ShoppingCart
        IEnumerable<Product> products = new ShoppingCart {
            Products = new List<Product> {
                new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
                new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
                new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
                new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
            }
        };

        foreach (Product prod in products.FilterByCategory("Soccer")) {
            Console.WriteLine("名称: {0}, 价格 {1:c}", prod.Name, prod.Price);
        }
    }
}
```

当我们在 `ShoppingCart` 上调用 `FilterByCategory` 方法时，只有属于 `Soccer` 类别的 `Product` 会被返回。如果我们编译并运行此方法，将得到以下结果：

```
名称: Soccer ball, 价格 $19.50
名称: Corner flag, 价格 $34.95
```

当然，我们可以像使用其他方法一样使用扩展方法，并将它们链接在一起。例如，我们可以先过滤出 `Soccer` 类别中的 `Product` 对象，然后将结果传递给 `TotalPrices` 方法来累加 `Price` 属性的值，如清单 5-17 所示。

*清单 5-17. 链式调用扩展方法*

```csharp
...
decimal total = products.FilterByCategory("Soccer").TotalPrices();
Console.WriteLine("过滤后总价: {0:c}", total);
...
```


以下是这些语句的结果：

筛选后总计：$54.45

### 使用 Lambda 表达式

我们可以使用委托来让 `FilterByCategory` 方法更加通用。这样一来，针对每个 `Product` 调用的委托就可以按照我们选择的任何方式来筛选对象，如清单 5-18 所示。

*清单 5-18. 在扩展方法中使用委托*

```
public static IEnumerable<Product> Filter(
    this IEnumerable<Product> productEnum,
    Func<Product, bool> selectorParam) {
    foreach (Product prod in productEnum) {
        if (selectorParam(prod)) {
            yield return prod;
        }
    }
}
```

我们使用 `Func` 作为筛选参数，这意味着我们无需将委托定义为一个类型。该委托接受一个 `Product` 参数并返回一个 `bool` 值，如果该 `Product` 应包含在结果中，则返回 `true`。这种安排的另一方面略显冗长，如清单 5-19 所示。

*清单 5-19. 使用带有 Func 的筛选扩展方法*

```
using System;
using System.Collections.Generic;

class Program {
    static void Main(string[] args) {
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

        IEnumerable<Product> filteredProducts = products.Filter(categoryFilter);

        foreach (Product prod in filteredProducts) {
            Console.WriteLine("Name: {0}, Price: {1:c}", prod.Name, prod.Price);
        }
    }
}
```

从某种意义上说，我们向前迈进了一步，因为现在我们可以使用委托中指定的任何条件来筛选 `Product` 对象，但我们必须为每个想要的条件定义一个 `Func`，这并不理想。更简洁的替代方案是使用 *lambda 表达式*，这是一种在委托中表达方法体的简洁格式。我们可以用它来替换委托定义，如清单 5-20 所示。

*清单 5-20. 使用 Lambda 表达式替换委托定义*

```
Func<Product, bool> categoryFilter = prod => prod.Category == "Soccer";
IEnumerable<Product> filteredProducts = products.Filter(categoryFilter);
```

lambda 表达式以粗体显示。参数无需指定类型，类型会被自动推断。`=>` 字符读作“goes to”，它将参数与 lambda 表达式的结果连接起来。在我们的示例中，名为 `prod` 的 `Product` 参数指向一个 `bool` 结果，如果 `prod` 的 `Category` 参数等于 `Soccer`，则该结果为 `true`。

我们可以完全去掉 `Func`，让语法更加紧凑，如清单 5-21 所示。

*清单 5-21. 不带 Func 的 Lambda 表达式*

```
IEnumerable<Product> filteredProducts = products.Filter(prod => prod.Category == "Soccer");
```

在这个示例中，我们将 lambda 表达式作为参数提供给 `Filter` 方法。

这是一种表达我们想要应用的筛选器的自然且优雅的方式。我们可以通过扩展 lambda 表达式的结果部分来组合多个筛选器，如清单 5-22 所示。

*清单 5-22. 扩展由 Lambda 表达式表达的筛选逻辑*

```
IEnumerable<Product> filteredProducts = products.Filter(prod =>
    prod.Category == "Soccer" || prod.Price > 20);
```

### Lambda 表达式的其他形式

我们不需要在 lambda 表达式中表达委托的逻辑。我们可以轻松地调用一个方法，如下所示：

```
prod => EvaluateProduct(prod)
```

如果我们需要一个用于具有多个参数的委托的 lambda 表达式，则必须将参数括在圆括号中，如下所示：

```
(prod, count) => prod.Price > 20 && count > 0
```

最后，如果我们需要在 lambda 表达式中执行需要多条语句的逻辑，我们可以使用花括号（`{}`）并以 `return` 语句结束，如下所示：

```
(prod, count) => {
    //... *多条代码语句*
    return result;
}
```

你不必在代码中使用 lambda 表达式，但它们是一种简洁、易读且清晰表达复杂函数的好方法。我们非常喜欢它们，你会在本书中频繁看到它们的使用。

### 使用自动类型推断

C# 的 `var` 关键字允许你在不显式指定变量类型的情况下定义局部变量，如清单 5-23 所示。这被称为*类型推断*，或*隐式类型化*。

*清单 5-23. 使用类型推断*

```
var myVariable = new Product { Name = "Kayak", Category = "Watersports", Price = 275M };
string name = myVariable.Name; // 合法
int count = myVariable.Count; // 编译器错误
```

这并不是说 `myVariable` 没有类型。只是我们要求编译器从代码中推断出它的类型。从后面的语句可以看出，编译器只允许调用推断出的类（本例中为 `Product`）的成员。

### 使用匿名类型

通过结合对象初始化器和类型推断，我们可以创建简单的数据存储对象，而无需定义相应的类或结构。清单 5-24 展示了一个示例。

*清单 5-24. 创建匿名类型*

```
var myAnonType = new {
    Name = "MVC",
    Category = "Pattern"
};
Console.WriteLine("Name: {0}, Type: {1}", myAnonType.Name, myAnonType.Category);
```

在这个示例中，`myAnonType` 是一个匿名类型对象。这并不意味着它是动态的，就像 JavaScript 变量是动态类型那样。它只是意味着类型定义将由编译器自动创建。强类型仍然被强制执行。例如，你只能获取和设置在初始化器中定义的属性。

C# 编译器会根据初始化器中参数的名称和类型生成类。

两个具有相同属性名称和类型的匿名类型对象将被分配给同一个自动生成的类。这意味着我们可以创建匿名类型对象的数组，如清单 5-25 所示。

*清单 5-25. 创建匿名类型对象数组*

```
var oddsAndEnds = new[] {
    new { Name = "MVC", Category = "Pattern"},
    new { Name = "Hat", Category = "Clothing"},
    new { Name = "Apple", Category = "Fruit"}
};

foreach (var item in oddsAndEnds) {
    Console.WriteLine("Name: {0}", item.Name);
}
```

请注意，我们使用 `var` 来声明变量数组。我们必须这样做，因为我们没有像在常规类型数组中那样可以指定的类型。即使我们没有为这些对象中的任何一个定义类，我们仍然可以枚举数组的内容并从每个对象中读取 `Name` 属性的值。这一点很重要，因为如果没有这个特性，我们根本无法创建匿名类型对象的数组。或者更确切地说，我们可以创建数组，但无法对它们进行任何有用的操作。

### 执行语言集成查询

到目前为止我们描述的所有特性都在 LINQ 功能中得到了很好的应用。我们热爱 LINQ。它是 .NET 中一个奇妙且异常引人注目的补充。如果你从未使用过 LINQ，那你一直错过了一个好东西。LINQ 是一种类似 SQL 的语法，用于查询类中的数据。想象一下，我们有一个 `Product` 对象的集合，我们想要找到价格最高的三个产品，并打印出它们的名称和价格。

如果没有 LINQ，我们最终会得到类似于清单 5-26 的代码。

*清单 5-26. 不使用 LINQ 进行查询*

```
using System;
using System.Collections.Generic;

class Program {
    static void Main(string[] args) {
        Product[] products = {
```


```csharp
new Product {Name = "Kayak", Category = "Watersports", Price = 275M}, new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M}, new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M}, new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
};

// 定义用于保存结果的数组
Product[] results = new Product[3];

// 对数组内容进行排序
Array.Sort(products, (item1, item2) => {
    return Comparer<decimal>.Default.Compare(item1.Price, item2.Price);
});

// 获取数组中的前三项作为结果
Array.Copy(products, results, 3);

// 打印名称
foreach (Product p in results) {
    Console.WriteLine("Item: {0}, Cost: {1}", p.Name, p.Price);
}
```

使用 LINQ，我们可以显著简化查询过程，如清单 5-27 所示。

*清单 5-27. 使用 LINQ 查询数据*

```csharp
using System;
using System.Linq;

class Program {
    static void Main(string[] args) {
        Product[] products = {
            new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
            new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
            new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
            new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
        };

        var results = from product in products
                      orderby product.Price descending
                      select new {
                          product.Name,
                          product.Price
                      };

        int count = 0;
        foreach (var p in results) {
            Console.WriteLine("Item: {0}, Cost: {1}", p.Name, p.Price);
            if (++count == 3) {
                break;
            }
        }
    }
}
```

这整洁多了。你可以看到类似 SQL 的查询以粗体显示。我们按降序对 `Product` 对象进行排序，并使用 `select` 关键字返回一个仅包含我们所需属性的匿名类型。这种 LINQ 风格被称为*查询语法*，也是大多数开发者熟悉的一种。这个查询的棘手之处在于，它为源查询中使用的数组中的每个 `Product` 返回一个匿名类型的对象，因此我们需要对结果进行处理，以获取前三个并打印出详细信息。

然而，如果我们愿意放弃查询语法的简洁性，我们可以从 LINQ 中获得更强大的功能。另一种选择是*点标记语法*，或*点标记法*，它基于扩展方法。清单 5-28 展示了如何使用这种替代语法来处理我们的 `Product` 对象。

*清单 5-28. 使用 LINQ 点标记法*

```csharp
using System;
using System.Linq;

class Program {
    static void Main(string[] args) {
        Product[] products = {
            new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
            new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
            new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
            new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
        };

        var results = products
            .OrderByDescending(e => e.Price)
            .Take(3)
            .Select(e => new { e.Name, e.Price });

        foreach (var p in results) {
            Console.WriteLine("Item: {0}, Cost: {1}", p.Name, p.Price);
        }
    }
}
```

我们首先承认，这个以粗体显示的 LINQ 查询，在视觉上不如用查询语法表达的那个美观，但并非所有 LINQ 功能都有对应的 C# 关键字。对于严肃的 LINQ 程序员来说，我们需要转而使用扩展方法。清单 5-28 中的每个 LINQ 扩展方法都应用于一个 `IEnumerable<T>` 并返回一个 `IEnumerable<T>`，这使我们能够将这些方法链接在一起，形成复杂的查询。

> **注意** 所有 LINQ 扩展方法都位于 `System.Linq` 命名空间中，你必须通过 `using` 语句将其引入作用域，然后才能进行查询。

`OrderByDescending` 方法重新排列数据源中的项。在这种情况下，lambda 表达式返回我们想要用于比较的值。`Take` 方法从结果的前面返回指定数量的项（这是使用查询语法无法做到的）。`Select` 方法允许我们投影结果，指定我们想要的结果。在本例中，我们投影了一个包含 `Name` 和 `Price` 属性的匿名对象。请注意，我们甚至不需要指定匿名类型中属性的名称。C# 已经根据我们在 `Select` 方法中选择的属性推断出了这些名称。

表 5-1 描述了最有用的 LINQ 扩展方法。在本书的其余部分，我们将大量使用 LINQ，当你遇到以前没见过的扩展方法时，可能会发现回到此表查阅很有用。表 5-1 中显示的所有 LINQ 方法都作用于 `IEnumerable<T>`。

*表 5-1. 一些有用的 LINQ 扩展方法*

| 扩展方法 | 描述 | 延迟执行 |
| --- | --- | --- |
| `All` | 如果源数据中的所有项都匹配谓词，则返回 `true` | 否 |
| `Any` | 如果源数据中至少有一项匹配谓词，则返回 `true` | 否 |
| `Contains` | 如果数据源包含特定项或值，则返回 `true` | 否 |
| `Count` | 返回数据源中的项数 | 否 |
| `First` | 返回数据源中的第一项 | 否 |
| `FirstOrDefault` | 返回数据源中的第一项，如果没有项则返回默认值 | 否 |
| `Last` | 返回数据源中的最后一项 | 否 |
| `LastOrDefault` | 返回数据源中的最后一项，如果没有项则返回默认值 | 否 |
| `Max` | 返回由 lambda 表达式指定的最大值或最小值 | 否 |
| `Min` | 返回由 lambda 表达式指定的最大值或最小值 | 否 |
| `OrderBy` | 根据 lambda 表达式返回的值对源数据进行排序 | 是 |
| `OrderByDescending` | 根据 lambda 表达式返回的值对源数据进行排序 | 是 |
| `Reverse` | 反转数据源中项的顺序 | 是 |
| `Select` | 从查询中投影结果 | 是 |
| `SelectMany` | 将每个数据项投影到一个项序列中，然后将所有这些结果序列连接成一个序列 | 是 |
| `Single` | 返回数据源中的第一项，如果有多个匹配项则抛出异常 | 否 |
| `SingleOrDefault` | 返回数据源中的第一项，如果没有项则返回默认值，如果有多个匹配项则抛出异常 | 否 |
| `Skip` | 跳过指定数量的元素，或在谓词匹配时跳过 | 是 |
| `SkipWhile` | 跳过指定数量的元素，或在谓词匹配时跳过 | 是 |
| `Sum` | 对谓词选择的值进行求和 | 否 |
| `Take` | 从数据源开头选择指定数量的元素，或在谓词匹配时选择项 | 是 |
| `TakeWhile` | 从数据源开头选择指定数量的元素，或在谓词匹配时选择项 | 是 |
| `ToArray` | 将数据源转换为数组或其他集合类型 | 否 |
| `ToDictionary` | 将数据源转换为数组或其他集合类型 | 否 |
| `ToList` | 将数据源转换为数组或其他集合类型 | 否 |
| `Where` | 从数据源中过滤掉不匹配谓词的项 | 是 |

### 理解延迟 LINQ 查询

你会注意到表 5-1 包含一个名为“延迟执行”的列。LINQ 查询中扩展方法的执行方式有一个有趣的差异。仅包含延迟方法的查询直到枚举 `IEnumerable<T>` 结果中的项时才会执行，如清单 5-29 所示。

*清单 5-29. 在查询中使用延迟的 LINQ 扩展方法*

```csharp
using System;
using System.Linq;

class Program {
    static void Main(string[] args) {
        Product[] products = {
            new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
            new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
            new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
            new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
        };

        var results = products
            .OrderByDescending(e => e.Price)
            .Take(3)
            .Select(e => new { e.Name, e.Price });

        products[2] = new Product { Name = "Stadium", Price = 79500M };

        foreach (var p in results) {
            Console.WriteLine("Item: {0}, Cost: {1}", p.Name, p.Price);
        }
    }
}
```



在本例中，我们创建了一个 `Product` 对象数组，然后定义了上一节使用的查询。定义查询后，我们修改了 `Product` 数组中的一个对象，然后枚举查询结果。该示例的输出如下：

```
Item: Stadium, Cost: 79500
Item: Kayak, Cost: 275
Item: Lifejacket, Cost: 48.95
```

可以看到，查询直到枚举结果时才被评估，因此我们所做的更改——将 `Stadium` 引入 `Product` 数组——会反映在输出中。相比之下，使用任何非延迟扩展方法都会导致 LINQ 查询立即执行。清单 5-30 提供了一个演示。

### 清单 5-30. 一个立即执行的 LINQ 查询

```
using System;
using System.Linq;

class Program {
    static void Main(string[] args) {
        Product[] products = {
            new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
            new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
            new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
            new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
        };

        var results = products.Sum(e => e.Price);
        products[2] = new Product { Name = "Stadium", Price = 79500M };
        Console.WriteLine("Sum: {0:c}", results);
    }
}
```

此示例使用了 `Sum` 方法，并产生以下结果：

```
Sum: $378.40
```

可以看到，价格高得多的 `Stadium` 项目并未包含在结果中。

### 重复使用延迟查询

延迟 LINQ 扩展方法的一个有趣特性是，每次枚举结果时，查询都会从头开始评估，如清单 5-31 所示。

### 清单 5-31. 重复执行延迟查询

```
using System;
using System.Linq;

class Program {
    static void Main(string[] args) {
        Product[] products = {
            new Product {Name = "Kayak", Category = "Watersports", Price = 275M},
            new Product {Name = "Lifejacket", Category = "Watersports", Price = 48.95M},
            new Product {Name = "Soccer ball", Category = "Soccer", Price = 19.50M},
            new Product {Name = "Corner flag", Category = "Soccer", Price = 34.95M}
        };

        var results = products
            .OrderByDescending(e => e.Price)
            .Take(3)
            .Select(e => new { e.Name, e.Price });

        foreach (var p in results) {
            Console.WriteLine("Item: {0}, Cost: {1}", p.Name, p.Price);
        }

        Console.WriteLine("---End of results---");

        products[2] = new Product { Name = "Stadium", Price = 79500M };

        foreach (var p in results) {
            Console.WriteLine("Item: {0}, Cost: {1}", p.Name, p.Price);
        }
    }
}
```

此示例创建数据，定义一个延迟 LINQ 查询，然后枚举查询结果。更改其中一个数据元素后，再次枚举结果。结果如下：

```
Item: Kayak, Cost: 275
Item: Lifejacket, Cost: 48.95
Item: Corner flag, Cost: 34.95
---End of results---
Item: Stadium, Cost: 79500
Item: Kayak, Cost: 275
Item: Lifejacket, Cost: 48.95
---End of results---
```

可以看到，第二次枚举结果时，数据的更改得到了反映。我们无需重新定义、更新或以任何方式修改 LINQ 查询。这意味着你可以始终依赖延迟查询来反映数据源的最新更改，但也意味着查询结果不会被缓存。如果你想缓存查询结果，应使用非延迟方法，例如 `ToArray`，这将强制立即执行查询。

### LINQ 与 `IQueryable<T>` 接口

LINQ 有多种变体，尽管使用方式几乎相同。其中一种变体是 LINQ to Objects，这也是本章到目前为止示例中一直在使用的。LINQ to Objects 允许你查询驻留在内存中的 C# 对象。另一种变体是 LINQ to XML，它是一种非常方便且强大的创建、处理和查询 XML 内容的方式。并行 LINQ 是 LINQ to Objects 的超集，支持在多个处理器或核心上并发执行 LINQ 查询。

我们特别感兴趣的是 LINQ to Entities，它允许对从实体框架获取的数据执行 LINQ 查询。实体框架是微软的 ORM 框架，是更广泛的 ADO.NET 平台的一部分。ORM 允许你使用 C# 对象处理关系数据，这也是本书中用于访问数据库中存储数据的机制。

你将在下一章看到如何使用实体框架和 LINQ to Entities，但我们想在介绍 LINQ 时提及 `IQueryable<T>` 接口。

`IQueryable<T>` 接口派生自 `IEnumerable<T>`，用于表示针对特定数据源执行的查询结果。在我们的示例中，这将是 SQL Server 数据库。无需直接使用 `IQueryable<T>`。LINQ 的一个优秀特性是，同一个查询可以在多种类型的数据源（对象、XML、数据库等）上执行。当你在后续章节的示例中看到我们使用 `IQueryable<T>` 时，是因为我们想明确表示正在处理来自数据库的数据。

### 理解 Razor 语法

Razor 是 MVC 3 中新型视图引擎的名称。ASP.NET 视图引擎处理网页，查找包含服务器端指令的特殊元素。如前所述，标准的 ASPX 视图引擎依赖于 `<%` 和 `%>` 元素，所有 ASP.NET 开发人员对此都很熟悉。

通过 Razor，MVC 开发团队引入了一套以 `@` 符号为中心的新语法元素。总的来说，如果你熟悉 `<% %>` 语法，使用 Razor 不会遇到太多问题，尽管有一些新规则。在本节中，我们将快速介绍 Razor 语法，以便你在看到新元素时能够识别。我们不会提供详尽的 Razor 参考；请将其视为语法的速成课程。随着本书的深入，我们将深入探讨 Razor。

### 创建项目

为了演示 Razor 的特性和语法，让我们创建一个 MVC 项目。按照第 3 章开头的说明，使用 MVC 3 模板创建一个空项目。我们将项目命名为 `Razor`。

### 定义模型

我们将使用一个非常简单的领域模型，其中包含一个名为 `Product` 的领域类。

在 `Models` 文件夹中添加一个名为 `Product.cs` 的文件，并确保其内容与清单 5-32 所示一致。

### 清单 5-32. 创建一个简单的领域模型类

```
namespace Razor.Models {
    public class Product {
        public int ProductID { get; set; }
        public string Name { get; set; }
        public string Description { get; set; }
        public decimal Price { get; set; }
        public string Category { set; get; }
    }
}
```

这与我们在上一节中用于演示语言特性的 `Product` 类相同。

### 定义控制器

右键单击项目中的 `Controllers` 文件夹，从弹出菜单中选择 **添加**，然后选择 **控制器**。将名称设置为 `ProductController`，并为模板选项选择 **空控制器**，如图 5-1 所示。

![图 34](img/index-113_1.png)

**图 5-1. 创建 `ProductController`**

单击 **添加** 按钮创建控制器类，然后编辑文件内容，使其与清单 5-33 一致。

### 清单 5-33. 一个简单的控制器

```
using System.Web.Mvc;
using Razor.Models;

namespace Razor.Controllers {
    public class ProductController : Controller {
```



```csharp
public ActionResult Index() {

Product myProduct = new Product {

ProductID = 1,

Name = "Kayak",

Description = "A boat for one person",

Category = "Watersports",

Price = 275M

};

![Image 35](img/index-114_1.png)

return View(myProduct);

}
```

我们在此关注的是 Razor，因此对 MVC 模型中控制器部分的要求会稍微宽松一些。`Index` 操作方法创建了一个 `Product` 实例，并将其传递给 `View` 方法，而无需使用存储库。

### 创建视图

要创建视图，请右键单击 `ProductController` 类的 `Index` 方法，然后选择**添加视图**。勾选创建强类型视图的选项，并从下拉列表中选择 `Product` 类，如图 5-2 所示。

*图 5-2. 添加 Index 视图*

> **注意** 如果下拉列表中没有 `Product` 类，请编译项目后再次尝试创建视图。Visual Studio 只有在模型类被编译后才会识别它们。

勾选使用布局或母版页的选项，但不要选择文件——只需将文本框留空，如图所示。单击**添加**创建视图，该视图将出现在 `Views/Product` 文件夹中，文件名为 `Index.cshtml`。

### 设置默认路由

为了方便起见，我们将告诉 MVC，应用程序对 `/` URL 的请求应定向到 `Product` 控制器的 `Index` 操作方法。为此，请打开 `Global.asax` 文件并找到 `RegisterRoutes` 方法。在该方法中，有一个对 `routes.MapRoute` 的调用。将分配给 `controller` 属性的值从 `Default` 更改为 `Product`，如清单 5-34 中粗体所示。

*清单 5-34. 为默认路由设置控制器*

```csharp
routes.MapRoute(
    "Default", // 路由名称
    "{controller}/{action}/{id}", // 带参数的 URL
    new { controller = "Product", action = "Index", id = UrlParameter.Optional }
);
```

将分配给 `controller` 属性的值从 `Default` 更改为 `Product`——您可以在清单中看到此更改以粗体显示。暂时不必担心路由系统。我们将在第 11 章解释其工作原理。

### 检查基本 Razor 视图

Razor 视图的文件扩展名为 `.cshtml`，而之前的 MVC 版本和 ASP.NET Web Forms 使用的是 `.aspx` 扩展名。您仍然可以在 MVC 3 项目中使用 ASPX 视图引擎，但我们更倾向于 Razor 引擎，而且它似乎是 Microsoft MVC 开发团队的重点关注领域。

如果您打开 `Index.cshtml` 文件进行编辑，您会发现其内容与清单 5-35 中所示类似。这是 Razor 视图的起点。

*清单 5-35. 一个简单的 Razor 视图*

```html
@model Razor.Models.Product

@{
    ViewBag.Title = "Index";
}

<h2>Index</h2>
```

### 使用模型对象

尽管清单 5-35 很简短，但其中包含了很多内容。让我们从视图的第一行开始：

```html
@model Razor.Models.Product
```

Razor 语句以 `@` 字符开头。在此例中，我们使用 `@model` 定义了可以在视图其余部分引用的模型视图。正如我们在第 3 章中讨论的，强类型视图允许我们将模型对象传递给视图。我们可以通过 `@Model` 属性引用方法、字段和属性，如清单 5-36 所示。

*清单 5-36. 引用模型对象*

```html
@model Razor.Models.Product

@{
    ViewBag.Title = "Index";
}

<h2>Name: @Model.Name</h2>
```

从视图清单中可以看出，除非我们使用代码块（稍后将介绍），否则通常不需要终止 Razor 语句。请注意，当我们指定模型的类型时，我们使用 `@model`（小写 `m`），但当我们引用模型对象时，我们使用 `@Model`（大写 `M`）。

如果您运行应用程序（从 Visual Studio 的**调试**菜单中选择**开始调试**），您将看到如图 5-3 所示的结果。

*图 5-3. 渲染清单 5-36 中的视图*

### 定义 Razor 代码

清单 5-36 展示了如何使用 Razor 调用代码，如下所示：

```html
<h2>Name: @Model.Name</h2>
```



### 内联标签与代码块

你不仅限于调用模型，但这是内联标签最常见的用法。你可以包含任何 C# 语句，如清单 5-37 所示。

## 第 5 章 ■ 基本语言特性

*清单 5-37. 使用 Razor 调用任意函数*

```
@model Razor.Models.Product

@{
    ViewBag.Title = "Index";
}

<h2>Name: @Model.Name</h2>
```

`Time view rendered: @DateTime.Now.ToShortTimeString()`

此调用将当前时间作为短字符串返回。使用 Razor 调用函数或属性会将结果插入到页面的 HTML 中。在调用`@Model.<propertyname>`的情况下，属性的值会被添加到页面中；而在清单 5-37 中，当前时间被插入。

Razor 可以以类似的方式处理复杂的代码块。我们从`@`字符开始，然后进入 C# 代码，如清单 5-38 所示。

*清单 5-38. 更复杂的代码块*

```
@model Razor.Models.Product

@{
    ViewBag.Title = "Index";
}

<h2>Name: @Model.Name</h2>

@if (Model.Category == "Watersports") {
    <p>@Model.Category <b>Splash!</b> </p>
}

Time view rendered: @DateTime.Now.ToShortTimeString()
```

在这个例子中，我们包含了一个`if`语句，当`Product`项的`Category`属性为`Watersports`时，该语句会向页面插入额外内容。Razor 足够智能，能够识别出`if`体中的语句以 HTML 标签开头，因此将其视为要输出的标记。它还会查找更多的`@`标签，处理它们，并将结果放入网页中，如图 5-4 所示。

![Image 37](img/index-118_1.png)

## 第 5 章 ■ 基本语言特性

*图 5-4. `if`语句的结果*

如果你希望在代码块中包含不以 HTML 元素开头的文本内容，你需要给 Razor 一些帮助。你可以使用`@:`标签来实现，如清单 5-39 所示。

*清单 5-39. 代码块中不以 HTML 元素开头的内容*

```
@model Razor.Models.Product

@{
    ViewBag.Title = "Index";
}

<h2>Name: @Model.Name</h2>

@if (@Model.Category == "Watersports") {
    @:Category: @Model.Category <b>Splash!</b>
}

<p />

Time view rendered: @DateTime.Now.ToShortTimeString()
```

当你只想在页面中插入一些文本时，这非常有用，通常这些文本是你之前在代码块之前打开的 HTML 元素的内容。当你在一行前面加上`@:`时，它会告诉 Razor 将该行视为以 HTML 元素开头——例如，扫描其他 Razor 标签，处理它们，并将结果放入渲染后的视图中。此添加的结果如图 5-5 所示。

![Image 38](img/index-119_1.png)

## 第 5 章 ■ 基本语言特性

*图 5-5. 使用`@:`标签*

如果你需要包含多行不以 HTML 元素开头的文本，可以使用`<text>`元素，如清单 5-40 所示。这相当于为元素中包含的每一行都加上`@:`前缀。

*清单 5-40. 使用`<text>`元素*

```
@model Razor.Models.Product

@{
    ViewBag.Title = "Index";
}

<h2>Name: @Model.Name</h2>

@if (@Model.Category == "Watersports") {
    <text>
        Category: @Model.Category <b>Splash!</b>
        <pre>
            Row, row, row your boat,
            Gently down the stream...
        </pre>
    </text>
}

<p />

Time view rendered: @DateTime.Now.ToShortTimeString()
```

你仍然可以在`<text>`块中包含 Razor 标签和 HTML 元素。当需要处理多行文本时，这比使用`@:`标签更方便。你可以在图 5-6 中看到渲染后的视图。

![Image 39](img/index-120_1.png)

## 第 5 章 ■ 基本语言特性

*图 5-6. 使用`<text>`元素*

### 在代码块中包含多个函数

你可以通过使用`@{`打开代码块并用`}`关闭它来将更大的代码和内容区域组合在一起。清单 5-41 提供了一个演示。

*清单 5-41. 创建更大的代码块*

```
@model Razor.Models.Product

@{
    ViewBag.Title = "Index";
}

<h2>Name: @Model.Name</h2>

@{
    if (Model.Category == "Watersports") {
        @:Category: @Model.Category <b>Splash!</b>
    }
    if (Model.Price > 10) {
        <h5>Pricey!</h5>
    }
}
```



### 这里有两个独立的 `if` 代码块，它们彼此独立运行。引用此视图的结果如图 5-7 所示。

![Image 40](img/index-121_1.png)

第 5 章 ■ 核心语言特性

*图 5-7. 使用大型代码块*

此类代码块更常见的用途是为变量赋值，正如你在视图页面顶部所看到的那样。目前那里只有一个语句（我们稍后会解释），但我们可以轻松地添加更多语句。

### 使用 View Bag 功能传递数据

在上一章中，我们了解了如何使用 View Data 功能将数据从控制器传递到视图。我们可以使用 View Bag 功能实现同样的操作。清单 5-42 展示了如何在 `Product` 控制器中实现这一点。

*清单 5-42. 在控制器中使用 View Bag*

```
using System;
using System.Web.Mvc;
using Razor.Models;

namespace Razor.Controllers {
    public class ProductController : Controller {
        public ActionResult Index() {
            Product myProduct = new Product {
                ProductID = 1,
                Name = "Kayak",
                Description = "A boat for one person",
                Category = "Watersports",
                Price = 275M
            };
            ViewBag.ProcessingTime = DateTime.Now.ToShortTimeString();
            return View(myProduct);
        }
    }
}
```

![Image 41](img/index-122_1.png)

第 5 章 ■ 核心语言特性

`ViewBag` 是一种动态类型，这意味着你可以通过赋值来定义属性。在我们为 `ProcessingTime` 赋值之前，它并不存在。我们在视图中使用相同的 `ViewBag` 格式来读取数据，如清单 5-43 所示。

*清单 5-43. 在视图中使用 View Bag*

```
@model Razor.Models.Product
@{
    ViewBag.Title = "Index";
}
<h2>Name: @Model.Name</h2>
@{
    if (Model.Category == "Watersports") {
        <text>
            <p>Description: @Model.Description <b>(Splash!)</b></p>
            <p>Category: @Model.Category</p>
        </text>
    } else {
        @:Description: @Model.Description
    }
}
View rendered at @ViewBag.ProcessingTime
```

你可以在图 5-8 中看到渲染后的视图。

*图 5-8. 在视图中从 View Bag 读取数据*

使用 `ViewBag` 相比 `ViewData` 并没有显著优势——可能只是少敲几个键，仅此而已。我们提到这个功能的原因是，在 Visual Studio 为我们创建的视图的第一个代码块中，它被这样使用：

![Image 42](img/index-123_1.png)

第 5 章 ■ 核心语言特性

```
@{
    ViewBag.Title = "Index";
}
```

这个代码块包含一个语句，它将字符串 `Index` 赋值给一个名为 `Title` 的属性。在下一节中，我们将解释其重要性。

### 使用布局

当我们创建视图时，我们指定了想要一个布局，但没有告诉 Visual Studio 是哪一个。如果你仔细查看“添加视图”对话框，你会看到一些有用的信息，如图 5-9 所示。

*图 5-9. 创建视图时指定 Razor 布局*

对话框告诉我们，如果布局已在 `_viewstart` 文件中设置，则留空布局引用。如果你查看 MVC 项目中的 `Views` 文件夹，你会看到一个名为 `_ViewStart.cshtml` 的文件，其内容如清单 5-46 所示。

*清单 5-46. `_ViewStart.cshtml` 文件*

```
@{
    Layout = "~/Views/Shared/_Layout.cshtml";
}
```

MVC 在渲染视图时会查找 `_ViewStart.cshtml` 文件，并读取和应用文件中定义的任何指令，就像它们被包含在视图文件本身中一样。在这个例子中，有一条指令，它将视图的布局设置为 `Views/Shared` 文件夹中的 `_Layout.cshtml` 文件。

> **注意：** 以下划线（`_`）开头的视图文件不会返回给用户，即使直接请求也是如此。

这就是我们能够勾选使用布局选项，但不告诉 Visual Studio 我们想要哪个布局，而让 MVC 自动处理的原因。当然，我们也可以在视图本身中显式定义布局，但这种方法意味着我们无需在项目中的每个视图中重复相同的设置。如果我们打开布局文件，就能最终理解 `Index` 视图中 `ViewBag` 调用的重要性。`_Layout.cshtml` 的内容如清单 5-44 所示。

*清单 5-44. `_Layout.cshtml` 文件*

```
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.Title</title>
    <link href="@Url.Content("~/Content/Site.css")" rel="stylesheet" type="text/css" />
    <script src="@Url.Content("~/Scripts/jquery-1.4.4.min.js")"
        type="text/javascript"></script>
</head>
<body>
    @RenderBody()
</body>
</html>
```

布局相当于 ASPX 的*母版页*。我们在 `Index` 视图中设置的 `ViewBag.Title` 属性会被读取并用作 HTML `title` 元素的内容。Razor 没有使用 ASPX 风格的内容占位符，而是通过 `@RenderBody()` 调用来包含视图的主体。与母版页非常相似，Razor 布局包含了你希望避免在视图中重复的 HTML、脚本和其他元素。在这个例子中，它包含了 HTML 文档的基本结构，而 `Index` 视图的内容将被渲染并插入作为 HTML `body` 元素的内容。

### 不使用布局

Razor 布局是可选的。如果你在创建视图时取消勾选布局选项，你将得到一个如清单 5-45 所示的模板。

*清单 5-45. 不使用布局的视图*

```
@{
    Layout = null;
}
<!DOCTYPE html>
<html>
<head>
    <title>IndexNoTemplate</title>
</head>
<body>
    <div>
    </div>
</body>
</html>
```

第 5 章 ■ 核心语言特性

由于没有布局，视图必须包含渲染一个有用 HTML 页面所需的所有内容，包括 `html`、`head` 和 `body` 元素。请注意，你必须显式地将 `Layout` 设置为 `null`。如果不这样做，视图将使用 `_ViewStart.cshtml` 文件中指定的布局——这种情况经常让我们措手不及。

### 总结

在本章中，我们首先概述了高效的 MVC 程序员需要了解的关键 C# 语言特性。这些特性被整合到 LINQ 中，我们将在本书中用它来查询数据。正如我们所说，我们是 LINQ 的忠实粉丝，它在 MVC 应用程序中扮演着重要角色。

我们还研究了 Razor 视图引擎的基本语法，这是 MVC 3 中的新特性。如果你习惯了 ASPX 的 `<%` 和 `%>` 标签，Razor 语法可能会有点奇怪，但一旦掌握了基础知识，你会发现它使用起来更快捷、更易读，并且整体上更具表现力。

在下一章中，我们将把注意力转向那些让创建和测试 MVC 应用程序更简单、更容易的关键工具。

**第 6 章**

---

**MVC 核心工具**

在本章中，我们将介绍三种应该成为每个 MVC 程序员武器库一部分的工具。我们在上一章中都提到过它们：一个 DI 容器、一个单元测试框架和一个模拟工具。

我们为本书选择了这三种工具的具体实现，但每种类型的工具都有很多替代方案。如果你不喜欢我们使用的这些，不用担心。市面上有如此多的选择，你一定能找到适合你思维和工作流程的工具。

如第 5 章所述，Ninject 是我们首选的 DI 容器。它简单、优雅且易于使用。虽然有更复杂的替代方案，但我们喜欢 Ninject 以最少配置工作的方式。我们认为模式是起点，而非法则，并且我们发现使用 Ninject 定制 DI 很容易。如果你不喜欢 Ninject，我们建议尝试 Unity，它是微软的替代方案之一。

对于单元测试，我们将使用 Visual Studio 2010 内置的支持。我们过去使用 NUnit，它是最流行的 .NET 单元测试框架之一。我们喜欢 NUnit，但我们发现 Visual Studio 2010 已经涵盖了足够多的重要用例，并且与集成开发环境（IDE）其他部分的紧密集成是一个不错的额外优势。



### 我们选择的第三个工具是 Moq，这是一个模拟工具包。我们使用 Moq 来创建接口的实现，以便在单元测试中使用。程序员对 Moq 要么爱要么恨，没有中间地带。你可能会觉得它的语法优雅且富有表现力，也可能每次尝试使用它时都会咒骂。如果你实在无法接受它，我们建议你看看 Rhino Mocks，这是一个不错的替代方案。

我们将逐一介绍这些工具并演示它们的核心功能。我们不会对这些工具进行详尽无遗的覆盖——每个工具本身都足以写成一本书——但我们提供了足够的内容让你入门，并且至关重要的是，能够跟随本书后续的示例进行学习。

### 使用 Ninject

我们在第 4 章介绍了依赖注入（DI）的概念。回顾一下，其思想是解耦 MVC 应用程序中的组件，我们通过结合接口和依赖注入来实现这一点。清单 6-1 展示了一个用于计算某些产品总价值的接口，以及该接口的一个具体实现。

*清单 6-1. 类、接口及其实现*

```
public class Product {
    public int ProductID { get; set; }
    public string Name { get; set; }
    public string Description { get; set; }
    public decimal Price { get; set; }
    public string Category { set; get; }
}

public interface IValueCalculator {
    decimal ValueProducts(params Product[] products);
}

public class LinqValueCalculator : IValueCalculator {
    public decimal ValueProducts(params Product[] products) {
        return products.Sum(p => p.Price);
    }
}
```

`Product` 类与我们在第 5 章中使用的相同。`IValueCalculator` 接口定义了一个方法，该方法接受一个或多个 `Product` 对象并返回累计值。我们在 `LinqValueCalculator` 类中实现了该接口，该类使用 LINQ 扩展方法 `Sum` 来简洁地计算 `Product` 对象的 `Price` 属性的总和。现在我们需要创建一个将使用 `IValueCalculator` 并专为依赖注入设计的类。该类如清单 6-2 所示。

*清单 6-2. 使用 IValueCalculator 接口*

```
public class ShoppingCart {
    private IValueCalculator calculator;

    public ShoppingCart(IValueCalculator calcParam) {
        calculator = calcParam;
    }

    public decimal CalculateStockValue() {
        // 定义要计算总价的产品集合
        Product[] products = {
            new Product() { Name = "Kayak", Price = 275M},
            new Product() { Name = "Lifejacket", Price = 48.95M},
            new Product() { Name = "Soccer ball", Price = 19.50M},
            new Product() { Name = "Stadium", Price = 79500M}
        };

        // 计算产品的总价值
        decimal totalValue = calculator.ValueProducts(products);

        // 返回结果
        return totalValue;
    }
}
```

这是一个非常简单的例子。`ShoppingCart` 类的构造函数接受一个 `IValueCalculator` 实现作为参数，为依赖注入做准备。`CalculateStockValue` 方法创建一个 `Product` 对象数组，然后调用 `IValueCalculator` 接口中的 `ValueProducts` 方法获取总和，并将其作为结果返回。我们成功地将 `ShoppingCart` 和 `LinqValueCalculator` 类解耦，如图 6-1 所示，该图展示了我们四个简单类型之间的关系。

*图 6-1. 四个简单类型之间的关系*

`ShoppingCart` 类和 `LinqValueCalculator` 类都依赖于 `IValueCalculator`，但 `ShoppingCart` 与 `LinqValueCalculator` 没有直接关系；事实上，它甚至不知道 `LinqValueCalculator` 的存在。我们可以更改 `LinqValueCalculator` 的实现，甚至替换为 `IValueCalculator` 的全新实现，而 `ShoppingCart` 类对此一无所知。

> **注意** `Product` 类与其他三种类型都有直接关系。我们对此并不担心。`Product` 相当于领域模型类型，我们期望此类与应用程序的其他部分紧密耦合。如果我们不是在构建 MVC 应用程序，我们可能会对此持不同看法，并将 `Product` 也解耦。

我们的目标是能够创建 `ShoppingCart` 的实例，并将 `IValueCalculator` 类的实现作为构造函数参数注入。这正是我们首选的依赖注入容器 Ninject 为我们扮演的角色。但在演示 Ninject 之前，我们需要在 Visual Studio 中进行设置。

![Image 43](img/index-129_1.png)

### 创建项目

我们将从一个简单的控制台应用程序开始。使用控制台应用程序模板在 Visual Studio 中创建一个新项目，你可以在 Windows 模板部分找到该模板。我们将项目命名为 `NinjectDemo`，但名称并不重要。根据前面清单 6-1 和 6-2 创建接口和类。我们将所有内容放在一个 C# 代码文件中。

### 添加 Ninject

要将 Ninject 添加到你的项目，你需要 Visual Studio 库包管理器。在解决方案资源管理器窗口中右键单击项目，然后从弹出菜单中选择**添加库包引用**，打开添加库包引用对话框。单击对话框左侧的**联机**，然后在右上角的搜索框中输入 `Ninject`。将出现多个条目，如图 6-2 所示。

*图 6-2. 将 Ninject 添加到 Visual Studio 项目*

你会看到几个与 Ninject 相关的包，但从名称和描述中可以清楚地看出哪个是核心 Ninject 库——其他条目将是 Ninject 的扩展，用于将其与不同的开发框架和工具集成。

单击条目右侧的**安装**按钮，将库添加到你的项目。你将在解决方案资源管理器窗口中看到 References 文件夹展开，并且 Ninject 程序集已下载并添加到项目引用中。

> **提示** 如果在安装 Ninject 包后编译项目时遇到问题，请选择**项目**菜单下的**项目属性**菜单项，并将**目标框架**设置从 `.NET Framework 4 Client Profile` 更改为 `.NET Framework 4`。客户端配置文件是一个精简版安装，省略了 Ninject 依赖的一个库。

### Ninject 入门

为了准备使用 Ninject，我们需要创建一个 Ninject *内核*的实例，该对象将用于与 Ninject 通信。我们将在 Visual Studio 作为控制台应用程序项目模板一部分创建的 `Program` 类中执行此操作。这是包含 `Main` 方法的类。创建内核的方法如清单 6-3 所示。

*清单 6-3. 准备 Ninject 内核*

```
using Ninject;

class Program {
    static void Main(string[] args) {
        IKernel ninjectKernel = new StandardKernel();
    }
}
```

创建内核后，使用 Ninject 有两个阶段。第一个阶段是绑定你想要与创建的接口关联的类型。在这种情况下，我们希望告诉 Ninject，当它收到对 `IValueCalculator` 实现的请求时，它应该创建并返回一个 `LinqValueCalculator` 类的实例。我们使用 `IKernel` 接口中定义的 `Bind` 和 `To` 方法来执行此操作，如清单 6-4 所示。

*清单 6-4. 将类型绑定到 Ninject*

```
class Program {
    static void Main(string[] args) {
        IKernel ninjectKernel = new StandardKernel();
        ninjectKernel.Bind<IValueCalculator>().To<LinqValueCalculator>();
    }
}
```

粗体语句将 `IValueCalculator` 接口绑定到 `LinqValueCalculator` 实现类。我们通过将要注册的接口用作 `Bind` 方法的泛型类型参数，并将我们想要的具体实现的类型作为泛型类型参数传递给 `To` 方法。第二个阶段是使用 Ninject 的 `Get` 方法创建一个对象。



实现该接口并将其传递给`ShoppingCart`类的构造函数，如清单 6-5 所示。

*清单 6-5. 通过 Ninject 实例化接口实现*

```
ninjectKernel.Bind<IValueCalculator>().To<LinqValueCalculator>();

// 获取接口实现
IValueCalculator calcImpl = ninjectKernel.Get<IValueCalculator>();

// 创建 ShoppingCart 实例并注入依赖
ShoppingCart cart = new ShoppingCart(calcImpl);

// 执行计算并输出结果
Console.WriteLine("Total: {0:c}", cart.CalculateStockValue());
```

我们通过`Get`方法的泛型类型参数指定需要实现的接口。Ninject 会遍历已定义的绑定，发现已将`IValueCalculator`绑定到`LinqValueCalculator`，并为我们创建一个新实例。然后我们将该实现注入到`ShoppingCart`类的构造函数中，并调用`CalculateStockValue`方法，该方法会调用接口中定义的方法。此代码的输出结果如下：

```
Total: $79,843.45
```

如果我们自己创建`LinqValueCalculator`的实例，可能会觉得安装和使用 Ninject 有些多此一举，如下所示：

```
ShoppingCart cart = new ShoppingCart(new LinqValueCalculator());
```

对于像这样简单的示例，使用 Ninject 似乎更费事，但随着应用程序复杂度的增加，Ninject 会迅速成为更省力的选择。在接下来的几节中，我们将逐步增加示例的复杂性，并演示 Ninject 的一些不同特性。

### 创建依赖链

当你要求 Ninject 创建一个类型时，它会检查该类型与其他类型之间的耦合关系。如果存在其他依赖项，Ninject 会解析它们并创建所有所需类的实例。为了演示这一特性，我们创建了一个新接口及其实现类，如清单 6-6 所示。

*清单 6-6. 定义新接口及其实现*

```
public interface IDiscountHelper {
    decimal ApplyDiscount(decimal totalParam);
}
```

```
public class DefaultDiscountHelper : IDiscountHelper {
    public decimal ApplyDiscount(decimal totalParam) {
        return (totalParam - (10m / 100m * totalParam));
    }
}
```

`IDiscountHelper`接口定义了`ApplyDiscount`方法，该方法将对十进制数值应用折扣。`DefaultDiscountHelper`类实现了该接口，并应用固定的 10%折扣。然后我们可以将`IDiscountHelper`接口作为依赖项添加到`LinqValueCalculator`中，如清单 6-7 所示。

*清单 6-7. 在 LinqValueCalculator 类中添加依赖*

```
public class LinqValueCalculator : IValueCalculator {
    private IDiscountHelper discounter;

    public LinqValueCalculator(IDiscountHelper discountParam) {
        discounter = discountParam;
    }

    public decimal ValueProducts(params Product[] products) {
        return discounter.ApplyDiscount(products.Sum(p => p.Price));
    }
}
```

该类新增的构造函数接受一个`IDiscountHelper`接口的实现，该实现随后在`ValueProducts`方法中用于对正在处理的`Product`对象的累计值应用折扣。我们像处理`IValueCalculator`一样，使用 Ninject 内核将`IDiscountHelper`接口绑定到实现类，如清单 6-8 所示。

*清单 6-8. 将另一个接口绑定到其实现*

```
IKernel ninjectKernel = new StandardKernel();
ninjectKernel.Bind<IValueCalculator>().To<LinqValueCalculator>();
ninjectKernel.Bind<IDiscountHelper>().To<DefaultDiscountHelper>();

// 获取接口实现
IValueCalculator calcImpl = ninjectKernel.Get<IValueCalculator>();
ShoppingCart cart = new ShoppingCart(calcImpl);
Console.WriteLine("Total: {0:c}", cart.CalculateStockValue());
```



清单 6-8 还使用了我们创建的类以及通过 Ninject 绑定的接口。我们无需对创建`IValueCalculator`实现的代码进行任何修改。

当请求`IValueCalculator`时，Ninject 知道我们希望实例化`LinqValueCalculator`类。它检查了这个类，发现它依赖于一个能够解析的接口。Ninject 创建了`DefaultDiscountHelper`的实例，将其注入到`LinqValueCalculator`类的构造函数中，并将结果作为`IValueCalculator`返回。Ninject 会以这种方式检查它实例化的每个类是否存在依赖关系，无论依赖链有多长或多复杂。

### 指定属性和参数值

我们可以通过提供绑定接口到其实现时的属性详细信息，来配置 Ninject 创建的类。我们修改了`StandardDiscountHelper`类，使其暴露一个便捷属性来指定折扣大小，如清单 6-9 所示。

*清单 6-9. 向实现类添加属性*

```csharp
public class DefaultDiscountHelper : IDiscountHelper {

    public decimal DiscountSize { get; set; }

    public decimal ApplyDiscount(decimal totalParam) {

        return (totalParam - (DiscountSize / 100m * totalParam));

    }
}
```

当使用 Ninject 将具体类绑定到类型时，我们可以使用`WithPropertyValue`方法来设置`DefaultDiscountHelper`类中`DiscountSize`属性的值，如清单 6-10 所示。

*清单 6-10. 使用 Ninject 的 WithPropertyValue 方法*

```csharp
...
IKernel ninjectKernel = new StandardKernel();
ninjectKernel.Bind<IValueCalculator>().To<LinqValueCalculator>();
ninjectKernel.Bind<IDiscountHelper>()
    .To<DefaultDiscountHelper>().WithPropertyValue("DiscountSize", 50M);
...
```

请注意，我们必须以字符串形式提供要设置的属性名称。我们无需更改任何其他绑定，也无需更改使用`Get`方法的方式，即可获取`ShoppingCart`方法的实例。属性值在`DefaultDiscountHelper`类构造完成后设置，其效果是将商品总价值减半。此更改的结果如下：总计：$39,921.73

如果你需要设置多个属性值，可以链式调用`WithPropertyValue`方法来覆盖所有属性。我们也可以对构造函数参数执行相同的操作。

清单 6-11 展示了重新设计的`DefaultDiscounter`类，其中折扣大小作为构造函数参数传递。

*清单 6-11. 在实现类中使用构造函数属性*

```csharp
public class DefaultDiscountHelper : IDiscountHelper {

    private decimal discountRate;

    public DefaultDiscountHelper(decimal discountParam) {
        discountRate = discountParam;
    }

    public decimal ApplyDiscount(decimal totalParam) {
        return (totalParam - (discountRate / 100m * totalParam));
    }
}
```

要使用 Ninject 绑定此类，我们使用`WithConstructorArgument`方法指定构造函数参数的值，如清单 6-12 所示。

*清单 6-12. 绑定到需要构造函数参数的类*

```csharp
...
IKernel ninjectKernel = new StandardKernel();
ninjectKernel.Bind<IValueCalculator>().To<LinqValueCalculator>();
ninjectKernel.Bind<IDiscountHelper>()
    .To<DefaultDiscountHelper>().WithConstructorArgument("discountParam", 50M);
...
```

此技术允许你将值注入构造函数。同样，我们可以链式调用这些方法来提供多个值，并与依赖关系混合搭配。Ninject 会计算出我们需要什么并相应地创建它。

### 使用自绑定

将 Ninject 完全集成到代码中的一个有用功能是*自绑定*，即可以从 Ninject 内核请求（并因此实例化）具体类。这看起来可能有些奇怪，但这意味着我们无需像这样手动执行初始依赖注入：

```csharp
IValueCalculator calcImpl = ninjectKernel.Get<IValueCalculator>();
```



`ShoppingCart cart = new ShoppingCart(calcImpl);`

相反，我们可以直接请求一个 `ShoppingCart` 实例，让 Ninject 来处理对 `IValueCalculator` 类的依赖。清单 6-13 展示了自绑定的用法。

## 第 6 章：MVC 必备工具

*清单 6-13. 使用 Ninject 自绑定*

```
ShoppingCart cart = ninjectKernel.Get<ShoppingCart>();
```

我们无需做任何准备工作即可自绑定一个类。当我们请求一个尚未绑定的具体类时，Ninject 会假定这正是我们想要的操作。

有些 DI 纯粹主义者不喜欢自绑定，但我们喜欢。它有助于处理应用程序中的第一个 DI，并将所有内容（包括具体对象）纳入 Ninject 的作用域。如果我们花时间注册一个自绑定类型，就可以使用接口可用的功能，例如为构造函数参数和属性指定值。要注册自绑定，我们使用 `ToSelf` 方法，如清单 6-14 所示。

*清单 6-14. 自绑定一个具体类型*

```
ninjectKernel.Bind<ShoppingCart>().ToSelf().WithParameter("<parameterName>", <paramvalue>);
```

此示例将 `ShoppingCart` 绑定到自身，然后调用 `WithParameter` 方法为（假设的）属性提供值。你只能对具体类进行自绑定。

### 绑定到派生类型

尽管我们一直专注于接口（因为这在 MVC 应用程序中最相关），但我们也可以使用 Ninject 绑定具体类。在上一节中，我们展示了如何将具体类绑定到自身，但我们也可以将具体类绑定到派生类。清单 6-15 展示了一个经过修改以支持轻松派生的 `ShoppingCart` 类，以及一个派生类 `LimitShoppingCart`，它通过排除所有价值超过指定价格限制的商品来增强其父类。

*清单 6-15. 创建派生购物车类*

```csharp
public class ShoppingCart {

    protected IValueCalculator calculator;

    protected Product[] products;

    public ShoppingCart(IValueCalculator calcParam) {

        calculator = calcParam;

        // 定义要计算总和的商品集合
        products = new[] {
            new Product() { Name = "Kayak", Price = 275M},
            new Product() { Name = "Lifejacket", Price = 48.95M},
            new Product() { Name = "Soccer ball", Price = 19.50M},
            new Product() { Name = "Stadium", Price = 79500M}
        };
    }

    public virtual decimal CalculateStockValue() {
        // 计算商品总价值
        decimal totalValue = calculator.ValueProducts(products);
        // 返回结果
        return totalValue;
    }
}

public class LimitShoppingCart : ShoppingCart {

    public LimitShoppingCart(IValueCalculator calcParam)
        : base(calcParam) {
        // 此处无需操作
    }

    public override decimal CalculateStockValue() {
        // 过滤掉任何超过限制的商品
        var filteredProducts = products
            .Where(e => e.Price < ItemLimit);
        // 执行计算
        return calculator.ValueProducts(filteredProducts.ToArray());
    }

    public decimal ItemLimit { get; set; }
}
```

我们可以绑定父类，这样当我们向 Ninject 请求其实例时，会创建派生类的实例，如清单 6-16 所示。

*清单 6-16. 将类绑定到派生版本*

```csharp
ninjectKernel.Bind<ShoppingCart>()
    .To<LimitShoppingCart>()
    .WithPropertyValue("ItemLimit", 200M);
```

这种技术特别适用于将抽象类绑定到其具体实现。

### 使用条件绑定

我们可以使用 Ninject 绑定同一接口的多个实现或同一类的多个派生，并提供在不同条件下应使用哪个的指令。为了演示此功能，我们创建了一个名为 `IterativeValueCalculator` 的 `IValueCalculator` 接口的新实现，如清单 6-17 所示。

*清单 6-17. IValueCalculator 的新实现*

```csharp
public class IterativeValueCalculator : IValueCalculator {
    public decimal ValueProducts(params Product[] products) {
        decimal totalValue = 0;
```



```csharp
foreach (Product p in products) {
    totalValue += p.Price;
}
return totalValue;
```

现在我们有了多种实现选择，就可以创建可选择性使用的 Ninject 绑定。清单 6-18 展示了一个示例。

**清单 6-18.** 条件式 Ninject 绑定

```csharp
ninjectKernel.Bind<IValueCalculator>().To<LinqValueCalculator>();
ninjectKernel.Bind<IValueCalculator>()
    .To<IterativeValueCalculator>()
    .WhenInjectedInto<LimitShoppingCart>();
```

这个新绑定指定：当依赖注入的目标对象是 `LimitShoppingCart` 类的实例时，应实例化 `IterativeValueCalculator` 类来服务对 `IValueCalculator` 接口的请求。我们保留了 `IValueCalculator` 的原始绑定。Ninject 会尝试寻找最佳匹配的绑定，如果条件绑定的条件无法满足，那么为同一类或接口保留一个默认绑定会很有帮助，这样 Ninject 就有了一个回退值。最常用的条件绑定方法如表 6-1 所示。

**表 6-1.** Ninject 条件绑定方法

| 方法 | 效果 |
|--------|--------|
| `When(predicate)` | 当谓词（lambda 表达式）计算结果为 `true` 时使用该绑定。 |
| `WhenClassHas<T>()` | 当被注入的类标注了由 `T` 指定类型的特性时使用该绑定。 |
| `WhenInjectedInto<T>()` | 当被注入的目标类为 `T` 类型时使用该绑定（参见清单 6-18 中的示例）。 |

### 将 Ninject 应用于 ASP.NET MVC

我们已经通过一个标准的 Windows 控制台应用程序展示了 Ninject 的核心功能，但将 Ninject 与 ASP.NET MVC 集成起来其实非常简单。第一步是创建一个派生自 `System.Web.Mvc.DefaultControllerFactory` 的类。MVC 默认依赖这个类来创建控制器类的实例。（在第 14 章中，我们将展示如何用自定义实现替换默认的控制器工厂。）我们的实现名为 `NinjectControllerFactory`，如清单 6-19 所示。

**清单 6-19.** `NinjectControllerFactory`

```csharp
using System;
using System.Web.Mvc;
using System.Web.Routing;
using Ninject;
using NinjectDemo.Models.Abstract;
using NinjectDemo.Models.Concrete;

namespace NinjectDemo.Infrastructure {
    public class NinjectControllerFactory : DefaultControllerFactory {
        private IKernel ninjectKernel;

        public NinjectControllerFactory() {
            ninjectKernel = new StandardKernel();
            AddBindings();
        }

        protected override IController GetControllerInstance(RequestContext requestContext,
            Type controllerType) {
            return controllerType == null
                ? null
                : (IController)ninjectKernel.Get(controllerType);
        }

        private void AddBindings() {
            // 在此处添加其他绑定
            ninjectKernel.Bind<IProductRepository>().To<FakeProductRepository>();
        }
    }
}
```

这个类创建了一个 Ninject 内核，并用它来服务通过 `GetControllerInstance` 方法发出的控制器类请求——当 MVC 框架需要控制器对象时会调用该方法。我们不需要使用 Ninject 显式绑定控制器类，因为控制器是派生自 `System.Web.Mvc.Controller` 的具体类，我们可以依赖默认的自绑定功能。

`AddBindings` 方法允许我们为希望保持松散耦合的仓库和其他组件添加其他 Ninject 绑定。我们也可以利用此方法绑定那些需要额外构造函数参数或属性值的控制器类。

创建此类后，我们需要将其注册到 MVC 框架中，这可以在 `Global.asax` 类的 `Application_Start` 方法中完成，如清单 6-20 所示。

**清单 6-20.** 向 MVC 框架注册 `NinjectControllerFactory` 类

```csharp
protected void Application_Start() {
    AreaRegistration.RegisterAllAreas();
    RegisterGlobalFilters(GlobalFilters.Filters);
    RegisterRoutes(RouteTable.Routes);
    ControllerBuilder.Current.SetControllerFactory(new NinjectControllerFactory());
}
```



### 现在，MVC 框架将使用我们的 `NinjectControllerFactory` 来获取控制器类的实例，而 `Ninject` 将自动处理控制器对象的依赖注入。

你可以看到，本示例中的代码清单引用了诸如 `IProductRepository`、`FakeProductRepository`、`Product` 等类型。我们创建了一个简单的 MVC 应用程序来演示 `Ninject` 的集成，这些正是演示所需的领域模型类型和仓库类型。我们不会深入探讨这个项目，因为你将在下一章中看到这些类的正确用法。但如果你对我们为此示例创建的内容感兴趣，可以在本书附带的源代码下载中找到该项目。

我们似乎走了很长一段路才得到一个简单的集成类，但我们认为，让你完全理解 `Ninject` 的工作原理至关重要。充分理解你的 DI 容器可以使开发和测试变得更简单、更容易。

### 使用 Visual Studio 进行单元测试

有很多 .NET 单元测试包，其中许多是开源且免费提供的。在本书中，我们将使用 Visual Studio 2010 自带的单元测试支持。这是第一个我们认为其测试支持既可靠又有用的 Visual Studio 版本。

还有许多其他可用的 .NET 单元测试包。最流行的可能是 `NUnit`。所有包的功能都大同小异，我们选择 Visual Studio 支持的原因是我们喜欢它与 IDE 其他部分的集成，这使得设置和运行测试比使用附加库更容易。在本节中，我们将向你展示如何创建单元测试项目并为其添加测试。

> **注意** Microsoft Visual Web Developer Express 不包含对单元测试的支持。这是微软区分免费版和商业版 Visual Studio 的方式之一。如果你使用的是 Web Developer Express，我们建议你使用 `NUnit`（[www.nunit.org](http://www.nunit.org)），它的工作方式与本章讨论的集成功能类似。

## 第 6 章 ■ MVC 必备工具

### 创建项目

我们将使用另一个控制台应用程序项目来演示单元测试。使用此模板创建一个项目。我们将项目命名为 `ProductApp`。创建项目后，定义接口和模型类型，如代码清单 6-21 所示。

*代码清单 6-21. 单元测试演示的接口和模型类型*

```
public class Product {

    public int ProductID { get; set; }

    public string Name { get; set; }

    public string Description { get; set; }

    public decimal Price { get; set; }

    public string Category { set; get; }

}

public interface IProductRepository {

    IEnumerable<Product> GetProducts();

    void UpdateProduct(Product product);

}

public interface IPriceReducer {

    void ReducePrices(decimal priceReduction);

}
```

`Product` 类与我们之前示例中使用的类完全相同。`IProductRepository` 接口定义了一个仓库，我们将通过它来获取和更新 `Product` 对象。`IPriceReducer` 接口指定了一个函数，该函数将应用于所有 `Product`，将其价格降低 `priceReduction` 参数指定的金额。

本示例的目标是创建一个满足以下条件的 `IPriceReducer` 实现：

- 仓库中所有 `Product` 项目的价格都应降低。
- 总降价金额应为 `priceReduction` 参数的值乘以产品数量。
- 应对每个 `Product` 对象调用仓库的 `UpdateProduct` 方法。
- 任何价格降低后不得低于 1 美元。

为了帮助我们构建此实现，我们创建了 `FakeRepository` 类，该类实现了 `IProductRepository` 接口，如代码清单 6-22 所示。

## 第 6 章 ■ MVC 必备工具

*代码清单 6-22. FakeRepository 类*

```
public class FakeRepository : IProductRepository {

    private Product[] products = {
```



```csharp
new Product() { Name = "Kayak", Price = 275M},
new Product() { Name = "Lifejacket", Price = 48.95M},
new Product() { Name = "Soccer ball", Price = 19.50M},
new Product() { Name = "Stadium", Price = 79500M}
};

public IEnumerable<Product> GetProducts() {
    return products;
}

public void UpdateProduct(Product productParam) {
    foreach(Product p in products
        .Where(e => e.Name == productParam.Name)
        .Select(e => e)) {
        p.Price = productParam.Price;
    }
    UpdateProductCallCount++;
}

public int UpdateProductCallCount { get; set; }

public decimal GetTotalValue() {
    return products.Sum(e => e.Price);
}
```

我们稍后会回到这个类。我们还编写了一个`MyPriceReducer`类的骨架版本，它将作为`IPriceReducer`类的实现。如清单 6-23 所示。

**清单 6-23.** `MyPriceReducer`类的骨架

```csharp
public class MyPriceReducer : IPriceReducer {
    private IProductRepository repository;

    public MyPriceReducer(IProductRepository repo) {
        repository = repo;
    }

    public void ReducePrices(decimal priceReduction) {
        throw new NotImplementedException();
    }
}
```

这个类尚未实现`ReducePrices`方法，但它有一个构造函数，允许我们注入`IProductRepository`接口的实现。

![图片 44](img/index-142_1.png)

## 第 6 章 ■ MVC 必备工具

最后一步是使用库包管理器或从 Ninject 网站下载的版本，将 Ninject 作为引用添加到项目中。

### 创建单元测试

我们将遵循 TDD 模式，在编写应用程序代码之前先编写单元测试。

在 Visual Studio 中右键单击`MyPriceReducer.ReducePrices`方法，然后从弹出菜单中选择**创建单元测试**，如图 6-3 所示。

**图 6-3.** 创建单元测试

Visual Studio 将显示**创建单元测试**对话框，如图 6-4 所示。项目中所有可用的类型都会显示出来，你可以勾选需要为其创建测试的类型。由于我们是从`MyPriceReducer`类的`ReducePrices`方法开始此过程的，因此该项已被勾选。

![图片 45](img/index-143_1.png)

![图片 46](img/index-143_2.jpg)

## 第 6 章 ■ MVC 必备工具

**图 6-4.** 创建第一个单元测试

单元测试是在与应用程序本身不同的项目中创建的。由于我们尚未创建这样的项目，**输出项目**选项设置为为我们创建一个新项目。单击**确定**按钮，Visual Studio 将提示你为测试项目命名，如图 6-5 所示。我们遵循的惯例是将项目命名为*<主项目名称>*.Tests。由于我们的项目名为`ProductApp`，因此测试项目将命名为`ProductApp.Tests`。

**图 6-5.** 选择测试项目的名称

单击**创建**按钮来创建项目和单元测试。Visual Studio 会将该项目添加到现有解决方案中。如果在**解决方案资源管理器**窗口中打开测试项目的**引用**项，你会看到 Visual Studio 已自动添加了我们所需的程序集引用，包括主项目的输出和 Ninject。

## 第 6 章 ■ MVC 必备工具

测试项目中已创建了一个名为`MyPriceReducerTest.cs`的新代码文件；它包含一些属性和方法，供我们入门使用。不过，我们将忽略这些内容，从头开始，只保留我们关心的项。编辑该类文件，使其与清单 6-24 一致。

**清单 6-24.** 单元测试类

```csharp
using System.Collections.Generic;
using System.Linq;
using Microsoft.VisualStudio.TestTools.UnitTesting;

namespace ProductApp.Tests {
    [TestClass]
    public class MyPriceReducerTest {
        [TestMethod]
        public void All_Prices_Are_Changed() {
            // Arrange
            FakeRepository repo = new FakeRepository();
            decimal reductionAmount = 10;
            IEnumerable<decimal> prices = repo.GetProducts().Select(e => e.Price);
            decimal[] initialPrices = prices.ToArray();
            MyPriceReducer target = new MyPriceReducer(repo);

            // Act
            target.ReducePrices(reductionAmount);
            prices.Zip(initialPrices, (p1, p2) => {
```



```csharp
if (p1 == p2) {
    Assert.Fail();
}
return p1;
```

`Listing 6-24` 包含了我们的第一个单元测试，以及 Visual Studio 在运行测试时查找的属性。`TestClass` 属性应用于包含测试的类，而 `TestMethod` 属性应用于包含单元测试的任何方法。没有此属性的方法被视为支持方法，并被 Visual Studio 忽略。

你可以看到，我们在单元测试方法中遵循了“安排/操作/断言”（A/A/A）模式。

关于如何命名单元测试，有无数种约定，但我们的指导原则很简单：使用能清晰表明测试检查内容的名称。我们的单元测试方法名为 `All_Prices_Are_Changed`，这对我们来说已经足够清晰了。但如果你不喜欢这种风格，真正重要的是你（和你的团队）能理解你所采用的任何命名约定。

在 `All_Prices_Are_Changed` 方法中，我们通过定义一个 LINQ 查询来进行设置，然后使用 `ToArray` 扩展方法调用该查询，以获取 `FakeRepository` 类所包含的 `Product` 项目的初始价格。接下来，我们调用目标方法，然后使用 LINQ 的 `Zip` 方法来确保每个价格都已更改。如果有任何元素未更改，我们就调用 `Assert.Fail` 方法，这会导致单元测试失败。

构建单元测试的方法有很多种。常见的一种是使用一个巨大的方法来测试某个功能的所有必要条件。我们更倾向于创建许多小的单元测试，每个测试只关注应用程序的一个方面。我们偏好这种做法有两个原因。第一个原因是，当一个小型单元测试失败时，你能确切地知道你的代码不满足哪个条件。第二个原因是，当我们为了让测试合理而进行各种调整时，多测试方法中往往会出现杂乱无章的代码。你可能比我们更专注于代码的整洁，但我们发现，干净地应用 A/A/A 模式对我们来说效果最好。

遵循 TDD 模式，我们继续定义了单元测试，如 `Listing 6-25` 所示。

*Listing 6-25. 剩余的单元测试*

```csharp
[TestMethod]
public void Correct_Total_Reduction_Amount() {
    // Arrange
    FakeRepository repo = new FakeRepository();
    decimal reductionAmount = 10;
    decimal initialTotal = repo.GetTotalValue();
    MyPriceReducer target = new MyPriceReducer(repo);

    // Act
    target.ReducePrices(reductionAmount);

    // Assert
    Assert.AreEqual(repo.GetTotalValue(),
        (initialTotal - (repo.GetProducts().Count() * reductionAmount)));
}

[TestMethod]
public void No_Price_Less_Than_One_Dollar() {
    // Arrange
    FakeRepository repo = new FakeRepository();
    decimal reductionAmount = decimal.MaxValue;
    MyPriceReducer target = new MyPriceReducer(repo);

    // Act
    target.ReducePrices(reductionAmount);

    // Assert
    foreach (Product prod in repo.GetProducts()) {
        Assert.IsTrue(prod.Price >= 1);
    }
}
```

这些方法中的每一个都遵循相同的模式。我们创建一个 `FakeRepository` 对象，并将其手动注入到 `MyPriceReducer` 类的构造函数中。然后，我们调用 `ReducePrices` 方法，并使用 `Assert` 类的方法检查结果。我们不打算逐一介绍这些测试，因为它们都非常简单。`Table 6-2` 展示了 `Assert` 类中可用于检查或报告测试状态的静态方法。

*Table 6-2. 静态 Assert 方法*

| 方法 | 描述 |
|--------|-------------|
| `AreEqual<T>(T, T)` | 断言类型 `T` 的两个对象具有相同的值。 |
| `AreEqual<T>(T, T, string)` | |
| `AreNotEqual<T>(T, T)` | 断言类型 `T` 的两个对象不具有相同的值。 |
| `AreNotEqual<T>(T, T, string)` | |
| `AreSame<T>(T, T)` | 断言两个变量引用同一个对象。 |
| `AreSame<T>(T, T, string)` | |
| `AreNotSame<T>(T, T)` | 断言两个变量引用不同的对象。 |
| `AreNotSame<T>(T, T, string)` | |
| `Fail()` | 使断言失败——不检查任何条件。 |
| `Fail(string)` | |
| `Inconclusive()` | 表示无法明确确定单元测试的结果。 |
| `Inconclusive(string)` | |
| `IsTrue(bool)` | |



### 断言布尔值为真——最常用于

`IsTrue(bool, string)`

评估返回布尔结果的表达式

`IsFalse(bool)`

断言布尔值为假

`IsFalse(bool, string)`

`IsNull(object)`

断言变量未分配对象

`IsNull(object, string)`

引用

`IsNotNull(object)`

断言变量已分配对象引用

`IsNotNull(object, string)`

`IsInstanceOfType(object, Type)`

断言对象属于指定类型，或

`IsInstanceOfType(object, Type, string)`

派生自指定类型

`IsNotInstanceOfType(object, Type)`

断言对象不属于指定类型

`IsNotInstanceOfType(object, Type, string)`

`Assert` 类中的每个静态方法都允许你检查单元测试的某个方面。如果断言失败，则会抛出异常，这意味着整个单元测试失败。每个单元测试都是单独处理的，因此其他测试将继续执行。

这些方法中的每一个都重载了一个接受字符串参数的版本。如果断言失败，该字符串将作为异常的消息元素包含在内。`AreEqual` 和 `AreNotEqual` 方法有多个重载，用于比较特定类型。例如，有一个版本允许在不考虑大小写的情况下比较字符串。

一个值得注意的特殊情况是 `ExceptionExpected` 属性。这是一个断言，仅当单元测试抛出由 `ExceptionType` 参数指定类型的异常时，该断言才会成功。这是一种确保抛出异常而不需要在单元测试中处理 `try...catch` 块的简洁方法。

### 运行单元测试（并失败）

使用表 6-2，你可以看到每个示例单元测试正在检查什么。要运行这些测试，请从 Visual Studio 的 **测试** 菜单中选择 **运行**，然后选择 **解决方案中的所有测试**。Visual Studio 将扫描当前解决方案中的所有类，查找 `TestClass` 和 `TestMethod` 属性。

> **提示** 如果从 **测试 > 调试** 菜单中选择 **全部运行**，Visual Studio 将执行单元测试，但在断言失败时中断到调试器。这是一个非常方便的功能，用于检查断言输入的值，以查看哪里出了问题。

**测试结果** 窗口会在执行每个测试时显示进度，并给出绿色或红色指示器来显示结果。我们尚未实现功能，因此所有四个单元测试都失败了，如图 6-6 所示。

*图 6-6. 初始单元测试结果*

> **提示** 如果你想知道测试失败的原因，请右键单击 **测试结果** 窗口中的某个项目，然后选择 **查看测试结果详细信息**。

### 实现功能

我们现在可以开始实现功能了，因为我们知道完成后能够检查代码质量。经过所有准备，`ReducePrices` 方法的实现非常简单，如清单 6-26 所示。

*清单 6-26. 实现功能*

```csharp
public class MyPriceReducer : IPriceReducer {

    private IProductRepository repository;

    public MyPriceReducer(IProductRepository repo) {
        repository = repo;
    }

    public void ReducePrices(decimal priceReduction) {
        foreach (Product p in repository.GetProducts()) {
            p.Price = Math.Max(p.Price - priceReduction, 1);
            repository.UpdateProduct(p);
        }
    }
}
```

现在让我们再次运行测试。这次，所有测试都通过了，如图 6-7 所示。

*图 6-7. 通过单元测试*

我们为你快速介绍了单元测试，并将在本书中继续演示单元测试。请注意，如果你对单元测试产生了兴趣，Visual Studio 还提供了高级功能。在下一节讨论模拟时，你将看到其中一些功能。

你还可以安排测试按顺序执行，按类别分组测试并一起运行，记录单元测试所花费的时间等等。我们建议你探索 MSDN 上的单元测试文档。

### 使用 Moq

在前面的示例中，我们创建了 `FakeRepository` 类来支持测试。我们尚未解释如何创建真正的存储库实现，因此我们需要一个替代品。即使我们有了真正的实现，我们可能也不想使用它，因为它会增加测试环境的复杂性（或者因为存储库的操作成本很高，或者出于其他一百个原因）。

`FakeRepository` 类是 `IProductRepository` 接口的一个*模拟*实现。我们没有实现真正存储库所需的功能。我们只做了足够编写单元测试的工作。并且我们添加了与存储库完全无关的功能。例如，一个测试要求我们确保 `UpdateProduct` 方法被调用了特定次数，我们通过添加一个属性来实现。另一个测试导致我们添加了一个方法，以便我们可以计算 `Product` 对象的总值。

我们手动创建了模拟实现并添加了额外的部分，这使得 `FakeRepository` 类成为一个手动模拟（我们保证这不是我们编造的术语）。本章这一部分的主题是 Moq，一个使模拟更快、更简单、更容易的框架。

### 将 Moq 添加到 Visual Studio 项目

我们将基于前面的示例，用使用 Moq 创建的模拟替换 `FakeRepository` 类。为了准备项目，我们必须添加 Moq 程序集，可以通过 **库包管理器** 或从 [`code.google.com/p/moq`](http://code.google.com/p/moq) 下载库来完成。将 `Moq.dll` 作为项目引用（使用下载或 **库包管理器**）添加到 `ProductApp.Tests` 项目（添加到单元测试项目，而不是应用程序项目）。

### 使用 Moq 创建模拟

使用模拟工具的好处是，我们可以创建功能恰到好处的模拟，以帮助我们在测试中工作。这意味着我们最终不会得到一个过于复杂的模拟实现。在真实项目中，与这些简单示例不同，你很容易达到模拟实现需要自己的测试的地步，因为它包含了太多代码。我们可以制作许多小的手动模拟，但要使其有效，我们需要将重复的代码移到一个基类中，这样我们又回到了过于复杂的情况。当测试小而专注，并且你尽可能保持其他一切简单时，单元测试效果最好。

使用 Moq 创建模拟有两个阶段。第一个是创建一个新的 `Mock<T>`，其中 `T` 是我们想要模拟的类型，如清单 6-27 所示。

*清单 6-27. 创建模拟*

```csharp
Mock<IProductRepository> mock = new Mock<IProductRepository>();
```

第二个阶段是设置我们希望实现展示的行为。Moq 会自动实现我们提供的类型的所有方法和属性，但它使用类型的默认值来实现。例如，`IProductRepository.GetProducts` 方法返回一个空的 `IEnumerable<Product>`。要更改 Moq 实现类型成员的方式，我们必须使用 `Setup` 方法，如清单 6-28 所示。

*清单 6-28. 使用 Moq 设置行为*

```csharp
Product[] products = new Product[] {
    new Product() { Name = "Kayak", Price = 275M},
    new Product() { Name = "Lifejacket", Price = 48.95M},
    new Product() { Name = "Soccer ball", Price = 19.50M},
    new Product() { Name = "Stadium", Price = 79500M}
};

mock.Setup(m => m.GetProducts()).Returns(products);
```

设置新的 Moq 行为时需要考虑三个要素，如下节所述。

### 使用 Moq 方法选择器


```markdown
### Moq 参数过滤与单元测试

第一个元素是所选的方法。Moq 使用 LINQ 和 lambda 表达式工作。当我们调用`Setup`方法时，Moq 会传递给我们要求它实现的接口。这被巧妙地封装在某种 LINQ 魔法中（我们不打算深入探讨），但它允许我们通过 lambda 表达式选择要配置或验证的方法。因此，当我们想要为`GetProducts`方法定义行为时，我们这样做：

```csharp
mock.Setup(m => m.GetProducts()).( /*<...other methods...>*/ );
```

我们不打算深入探讨其工作原理——只需知道它确实有效并据此使用即可。`GetProducts`方法很容易处理，因为它没有参数。如果我们想处理一个确实需要参数的方法，我们需要考虑第二个元素：参数过滤器。

### 使用 Moq 参数过滤器

我们可以告诉 Moq 根据传递给方法的参数值做出不同的响应。`GetProducts`方法不接受参数，因此我们将使用这个简单的接口来说明：

```csharp
public interface IMyInterface {
    string ProcessMessage(string message);
}
```

清单 6-29 展示了创建该接口的模拟实现的代码，该实现针对不同的参数值具有不同的行为。

*清单 6-29. 使用 Moq 参数过滤器*

```csharp
Mock<IMyInterface> mock = new Mock<IMyInterface>();

mock.Setup(m => m.ProcessMessage("hello")).Returns("Hi there");
mock.Setup(m => m.ProcessMessage("bye")).Returns("See you soon");
```

Moq 将这些语句解释为：当`ProcessMessage`方法的参数是`hello`时返回`Hi there`，当参数值是`bye`时返回`See you soon`。对于所有其他参数值，Moq 将返回方法结果类型的默认值，在本例中为`null`，因为我们使用的是字符串。

为所有可能出现的参数值设置响应很快就会变得繁琐。当处理更复杂的类型时，这会变得既繁琐又困难，因为你需要创建代表所有这些值的对象并进行比较。幸运的是，Moq 提供了`It`类，我们可以用它来表示广泛的参数值类别。示例如下：

```csharp
mock.Setup(m => m.ProcessMessage(It.IsAny<string>())).Returns("Message received");
```

`It`类定义了许多与泛型类型参数一起使用的方法。在本例中，我们使用`string`作为泛型类型调用了`IsAny`方法。这告诉 Moq，当`ProcessMessage`方法被任何字符串值调用时，它应该返回响应`Message received`。

表 6-3 显示了`It`类提供的方法，所有方法都是静态的。

*表 6-3. `It`类的静态方法*

| 方法 | 描述 |
|------|------|
| `Is<T>()` | 基于指定的谓词进行匹配（示例见清单 6-30） |
| `IsAny<T>()` | 如果参数是类型`T`的任何实例则匹配 |
| `IsInRange<T>` | 如果参数在两个定义值之间则匹配 |
| `IsRegex` | 如果字符串参数匹配指定的正则表达式则匹配 |

`Is<T>`方法是最灵活的，因为它允许你提供一个谓词，如果该谓词返回`true`，则导致参数匹配，如清单 6-30 所示。

*清单 6-30. 使用`It`参数过滤器*

```csharp
mock.Setup(m => m.ProcessMessage(It.Is<string>(s => s == "hello" || s == "bye")))
    .Returns("Message received");
```

此语句指示 Moq，如果字符串参数是`hello`或`bye`，则返回`Message received`。

### 返回结果

当我们设置行为时，通常是为了定义方法在被调用时将返回的结果。前面的示例都将`Returns`方法链接到`Setup`调用，以返回特定值。我们还可以将传递给被模拟方法的参数用作`Returns`方法的参数，以便基于输入推导出输出。清单 6-31 提供了一个演示。

*清单 6-31. 基于参数值返回结果*

```csharp
mock.Setup(m => m.ProcessMessage(It.IsAny<string>()))
    .Returns<string>(s => string.Format("Message received: {0}", s));
```

我们所做的就是使用与方法参数匹配的泛型类型参数调用`Returns`方法。Moq 将方法参数传递给我们的 lambda 表达式，我们可以生成动态结果——在本例中，我们创建了一个格式化字符串。

### 使用 Moq 进行单元测试

你可以看到使用 Moq 创建模拟实现是多么容易，尽管你可能会发现需要一点时间才能让语法变得自然。一旦你设置了所需的行为，就可以通过`Mock.Object`属性获取模拟实现。清单 6-32 展示了将 Moq 应用于我们的`Correct_Total_Reduction_Amount`单元测试。

*清单 6-32. 在测试方法中使用 Moq*

```csharp
[TestMethod]
public void Correct_Total_Reduction_Amount() {
    // Arrange
    Product[] products = new Product[] {
        new Product() { Name = "Kayak", Price = 275M},
        new Product() { Name = "Lifejacket", Price = 48.95M},
        new Product() { Name = "Soccer ball", Price = 19.50M},
        new Product() { Name = "Stadium", Price = 79500M}
    };

    Mock<IProductRepository> mock = new Mock<IProductRepository>();
    mock.Setup(m => m.GetProducts()).Returns(products);

    decimal reductionAmount = 10;
    decimal initialTotal = products.Sum(p => p.Price);
    MyPriceReducer target = new MyPriceReducer(mock.Object);

    // Act
    target.ReducePrices(reductionAmount);

    // Assert
    Assert.AreEqual(products.Sum(p => p.Price),
        (initialTotal - (products.Count() * reductionAmount)));
}
```

你可以看到，我们只实现了`IProductRepository`定义的功能中足够执行测试的部分。在本例中，这意味着实现`GetProducts`接口，使其返回我们的测试数据。

在清单 6-32 中，我们将所有内容放在单元测试方法中，以便快速演示 Moq，但我们可以通过使用一些 Visual Studio 测试功能来简化事情。我们知道所有测试方法都将使用相同的测试`Product`对象，因此我们可以将这些对象创建为测试类的一部分，如清单 6-33 所示。

*清单 6-33. 创建通用测试数据对象*

```csharp
[TestClass]
public class MyPriceReducerTest {
    private IEnumerable<Product> products;

    [TestInitialize]
    public void PreTestInitialize() {
        products = new Product[] {
            new Product() { Name = "Kayak", Price = 275M},
            new Product() { Name = "Lifejacket", Price = 48.95M},
            new Product() { Name = "Soccer ball", Price = 19.50M},
            new Product() { Name = "Stadium", Price = 79500M}
        };
    }
    // ...
}
```

我们希望每个单元测试都从干净的测试数据开始，因此我们创建了`products`字段，并使用 Visual Studio 测试功能来初始化数据。Visual Studio 会查找具有`TestInitialize`特性的方法。如果找到，它会在类中的每个单元测试之前调用该方法。在我们的例子中，这意味着`products`类变量将使用新的测试数据重新初始化。表 6-4 显示了 Visual Studio 支持的其他单元测试特性。

*表 6-4. Visual Studio 单元测试特性*

| 特性 | 描述 |
|------|------|
| `ClassInitialize` | 在类中的单元测试执行之前调用；必须应用于静态方法 |
| `ClassCleanup` | 在类中的所有单元测试执行之后调用；必须应用于静态方法 |
| `TestInitialize` | 在每个测试执行之前调用 |
| `TestCleanup` | 在每个测试执行之后调用 |

应用这些特性的方法名称无关紧要，因为 Visual Studio 只查找特性。当我们使用`TestInitialize`特性时，我们可以用两行代码创建和配置测试特定的模拟实现：

```csharp
Mock<IProductRepository> mock = new Mock<IProductRepository>();
mock.Setup(m => m.GetProducts()).Returns(products);
```
```


### Moq 的优势

在模拟更复杂的对象时，Moq 的优势会变得更加显著。在接下来的章节中，我们将介绍 Moq 的其他一些特性，并且随着本书的深入，我们还会向您展示不同的单元测试技术。

### 使用 Moq 进行验证

我们的测试标准之一是，对于每个被处理的 `Product` 对象，都必须调用 `UpdateProduct` 方法。在 `FakeRepository` 类中，我们通过定义一个属性并在 `UpdateProduct` 方法内部递增该属性来衡量这一点。使用 Moq，我们可以更优雅地实现相同的效果，如清单 6-34 所示。

*清单 6-34. 验证方法调用频率*

```
// 执行
target.ReducePrices(reductionAmount);

// 断言
foreach (Product p in products) {
    mock.Verify(m => m.UpdateProduct(p), Times.Once());
}
```

通过使用参数过滤器，我们能够验证对于每个测试 `Product` 对象，`UpdateProduct` 方法都恰好被调用了一次。当然，我们也可以使用手动模拟来实现这一点，但我们更喜欢模拟工具带来的简洁性。

### 总结

在本章中，我们介绍了我们认为对于高效 MVC 开发至关重要的三个工具——Ninject、Visual Studio 2010 内置的单元测试支持以及 Moq。对于这三个工具，都有许多开源和商业的替代方案。如果您不喜欢我们偏好的工具，您也不乏其他选择。

您可能会发现自己不喜欢 TDD 或单元测试，或者您乐于手动执行 DI 和模拟。这当然是您自己的选择。然而，我们认为在开发周期中同时使用这三个工具会带来一些实质性的好处。如果您因为从未尝试过而对采用它们犹豫不决，我们鼓励您暂时放下疑虑，尝试一下——至少在这本书的阅读期间。

## 第 7 章：SportsStore：一个真实的应用程序

我们已经构建了一个快速、简单的 MVC 应用程序。我们研究了 MVC 模式。我们重温了优秀的 MVC 开发人员所需的基本 C# 特性和工具。现在是时候将所有内容整合起来，构建一个真实的电子商务应用程序了。

我们的应用程序 SportsStore 将遵循各地在线商店的经典方法。

我们将创建一个在线产品目录，客户可以按类别和页面进行浏览；一个购物车，用户可以在其中添加和删除产品；以及一个结账页面，客户可以在其中输入他们的送货详细信息。我们还将创建一个管理区域，其中包含用于管理目录的创建、读取、更新和删除（CRUD）功能——并且我们会保护它，以便只有登录的管理员才能进行更改。

我们将要构建的应用程序不仅仅是一个浅显的演示。相反，我们将创建一个遵循当前最佳实践的坚实且真实的应用程序。随着我们构建所需的基础设施层，您可能会觉得进展有点慢。当然，使用 Web Forms，只需拖放直接绑定到数据库的控件，您*可以*更快地构建初始功能。但是，对 MVC 应用程序的初始投资会带来回报，为我们提供可维护、可扩展、结构良好的代码，并具有出色的单元测试支持。一旦我们有了基本的基础设施，我们就能够加快速度。

### 单元测试

我们多次强调了在 MVC 中进行单元测试的便利性，以及我们相信单元测试是开发过程的重要组成部分。您将在本书中看到这一信念的体现，因为我们在与关键 MVC 特性相关的地方包含了单元测试和技术的详细信息。

但我们知道这并非普遍信念。如果您不想进行单元测试，我们完全理解。因此，为此，当我们有纯粹关于单元测试或 TDD 的内容要讲时，我们会将其放在像这样的侧边栏中。如果您对单元测试不感兴趣，可以跳过这些部分，SportsStore 应用程序仍然可以正常运行。您无需进行任何类型的单元测试即可获得 ASP.NET MVC 的好处。

我们将要使用的一些 MVC 特性在本书后面有专门的章节。为了避免在此重复所有内容，我们只会告诉您足够让这个应用程序运行起来的信息，并引导您到其他章节获取深入信息。

![Image 49](img/index-156_1.png)

我们将指出构建应用程序所需的每个步骤，以便您了解 MVC 特性是如何组合在一起的。在创建视图时，您应该特别注意。如果您没有使用与我们相同的选项，可能会得到一些奇怪的结果。为了帮助您解决这个问题，我们在每次向项目添加视图时都包含了显示“添加视图”对话框的图示。

### 开始

如果您打算在自己的计算机上跟随我们编写 SportsStore 应用程序，则需要安装第 2 章中描述的软件。您也可以下载 SportsStore，它是本书附带的代码存档的一部分（可在 [www.apress.com](http://www.apress.com) 的源代码/下载区域获取）。我们在添加主要功能后包含了应用程序项目的快照，以便您了解应用程序在构建过程中的演变。

当然，您不必完全跟随操作。我们已尽力使屏幕截图和代码清单尽可能易于理解，以防您是在火车上、咖啡馆等地方阅读本书。

### 创建 Visual Studio 解决方案和项目

我们将创建一个包含三个项目的 Visual Studio 解决方案。一个项目将包含我们的领域模型，一个将是我们的 MVC 应用程序，第三个将包含我们的单元测试。首先，让我们使用 Visual Studio 空白解决方案模板创建一个空解决方案，您可以在“新建项目”对话框的“其他项目类型”>“Visual Studio 解决方案”部分找到该模板，如图 7-1 所示。

*图 7-1. 创建空白解决方案*

![Image 50](img/index-157_1.jpg)

将您的解决方案命名为 `SportsStore`，然后单击“确定”按钮创建它。创建解决方案后，您可以添加各个项目。我们需要的三个项目的详细信息如表 7-1 所示。

*表 7-1. 三个 SportsStore 项目*

| **项目名称** | **Visual Studio 项目模板** | **用途** |
|---|---|---|
| `SportsStore.Domain` | C# 类库 | 保存领域实体和逻辑；通过使用 Entity Framework 创建的存储库进行持久化设置 |
| `SportsStore.WebUI` | ASP.NET MVC 3 Web 应用程序（提示选择项目模板时选择“空”，并为视图引擎选择 Razor） | 保存控制器和视图；充当 SportsStore 应用程序的 UI |
| `SportsStore.UnitTests` | 测试项目 | 保存其他两个项目的单元测试 |

要创建这些项目中的每一个，请在解决方案资源管理器窗口中单击 `SportsStore` 解决方案，选择“添加”>“新建项目”，然后选择表中指定的模板。测试项目模板不在“测试项目”部分；您可以在 Visual C# 组中的“测试”类别中找到它，如图 7-2 所示。

*图 7-2. 创建单元测试项目*

![Image 51](img/index-158_1.png)

Visual Studio 将创建一些我们不会使用且可以删除的文件：`SportsStore.Domain` 项目中的 `Class1.cs` 文件和 `SportsStore.UnitTests` 项目中的 `UnitTest1.cs` 类。

完成后，您的解决方案资源管理器窗口应类似于图 7-3 所示。

*图 7-3. 解决方案资源管理器窗口中显示的项目*



为了更容易调试，请右键单击`SportsStore.WebUI`项目，然后从弹出菜单中选择“设置为启动项目”（你会看到项目名称变为粗体）。这意味着当你从“调试”菜单中选择“开始调试”或“不调试直接启动”时，启动的将是此项目。

**添加引用**

我们需要添加将要使用的工具库的引用。获取并引用这些库的最快方法是打开 Visual Studio 包管理器控制台（`View` ➤ `Other Windows` ➤ `Package Manager Console`），然后输入以下命令。请记住，你可以按`Tab`键来自动补全命令的名称，甚至包本身的名称。

```
Install-Package Ninject -Project SportsStore.WebUI
Install-Package Ninject -Project SportsStore.Domain
Install-Package Moq -Project SportsStore.WebUI
Install-Package Moq -Project SportsStore.Domain
```

或者，如果你愿意，可以从它们的项目网站下载`Ninject`和`Moq`，然后手动添加表 7-2 中所示的引用。我们还需要设置项目之间的依赖关系，如下表所列。

**表 7-2\. 必需的项目依赖关系**

| 项目名称 | 工具依赖项 | 项目依赖项 |
| :--- | :--- | :--- |
| `SportsStore.Domain` | 无 | 无 |
| `SportsStore.WebUI` | `Ninject` | `SportsStore.Domain` |
| `SportsStore.UnitTests` | `Ninject`<br>`Moq` | `SportsStore.Domain`<br>`SportsStore.WebUI` |

在解决方案资源管理器窗口中右键单击每个项目，选择“添加引用”，然后根据需要添加对工具库或其他项目的引用。

**设置 DI 容器**

我们将使用`Ninject`来创建我们的 MVC 应用程序控制器并处理依赖注入（DI）。为此，我们需要创建一个新类并进行一项配置更改。

在`SportsStore.WebUI`项目中创建一个名为`Infrastructure`的新文件夹，然后创建一个名为`NinjectControllerFactory`的类，并编辑该类文件，使其与清单 7-1 匹配。这与我们在第 6 章“将 Ninject 应用于 ASP.NET MVC”部分中展示的类非常相似。

> **注意**：在本章（以及本书的其余部分）中，我们通常不会给出明确的指令，告诉你何时需要添加`using`语句来将命名空间引入作用域。这样做会显得重复且占用大量篇幅，而且很容易推断出来。例如，如果 Visual Studio 在代码文件中给一个类名加了下划线，并警告你“找不到类型或命名空间名称`Product`”，那么很明显，你需要添加一个`using`语句，将`SportsStore.Domain.Entities`命名空间引入到你的类的作用域中。最好的方法是将光标放在导致错误的类型上方，然后按`Control+.`（点号）。Visual Studio 会找出所需的命名空间，并弹出一个菜单，让你自动添加`using`语句。如果为了查找某个类型而需要添加对程序集的引用，我们会给出明确的指示。

**清单 7-1\. `NinjectControllerFactory` 类**

```csharp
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

        protected override IController GetControllerInstance(RequestContext requestContext,
            Type controllerType) {
            return controllerType == null
                ? null
                : (IController)ninjectKernel.Get(controllerType);
        }

        private void AddBindings() {
            // put additional bindings here
        }
    }
}
```

我们还没有添加任何`Ninject`绑定，但当我们准备好时，可以使用`AddBindings`方法。我们需要告诉 MVC，我们想要使用`NinjectController`类来创建控制器对象，为此，我们需要将清单 7-2 中加粗显示的语句添加到`SportsStore.WebUI`项目中`Global.asax.cs`文件的`Application_Start`方法中。



