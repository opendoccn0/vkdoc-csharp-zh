# 第 13 章 ■ LINQ to Objects

## 探究 C# LINQ 查询运算符

C# 内置了许多查询运算符。表 13-2 列出了一些更常用的查询运算符。除了表 13-2 中显示的部分运算符列表外，`System.Linq.Enumerable` 类还提供了一组方法，这些方法没有直接的 C# 查询运算符简写形式，而是作为扩展方法公开。可以调用这些泛型方法以各种方式转换结果集（`Reverse<>()`、`ToArray<>()`、`ToList<>()` 等）。有些用于从结果集中提取单个元素，有些执行各种集合操作（`Distinct<>()`、`Union<>()`、`Intersect<>()` 等），还有一些用于聚合结果（`Count<>()`、`Sum<>()`、`Min<>()`、`Max<>()` 等）。

**表 13-2.** 常用 LINQ 查询运算符

| 查询运算符 | 含义 |
|---|---|
| `from`, `in` | 用于定义任何 LINQ 表达式的基础，允许你从合适的容器中提取数据子集。 |
| `where` | 用于定义从容器中提取哪些项的约束条件。 |
| `select` | 用于从容器中选择一个序列。 |
| `join`, `on`, `equals`, `into` | 基于指定的键执行联接。请记住，这些“联接”不必与关系数据库中的数据有任何关系。 |
| `orderby`, `ascending`, `descending` | 允许结果子集按升序或降序排序。 |
| `groupby` | 生成一个按指定值分组的子集。 |

为了开始深入探究更复杂的 LINQ 查询，创建一个名为 `FunWithLinqExpressions` 的新控制台应用程序项目。接下来，你需要定义一个包含一些示例数据的数组或集合。对于此项目，你将创建一个 `ProductInfo` 对象数组，定义如下代码所示：

```csharp
namespace FunWithLinqExpressions;

class ProductInfo
{
    public string Name {get; set;} = "";
    public string Description {get; set;} = "";
    public int NumberInStock {get; set;} = 0;
}
```

```csharp
public override string ToString()
    => $"Name={Name}, Description={Description}, Number in Stock={NumberInStock}";
```

现在，在你的调用代码中，用一个包含多个 `ProductInfo` 对象的数组来填充数据。

```csharp
Console.WriteLine("***** 查询表达式乐趣多 *****\n");

// 这个数组将作为我们测试的基础...
ProductInfo[] itemsInStock = new[] {
    new ProductInfo{ Name = "Mac's Coffee", Description = "带劲的咖啡",
        NumberInStock = 24},
    new ProductInfo{ Name = "Milk Maid Milk", Description = "奶牛喜爱的牛奶",
        NumberInStock = 100},
    new ProductInfo{ Name = "Pure Silk Tofu", Description = "清淡至极",
        NumberInStock = 120},
    new ProductInfo{ Name = "Crunchy Pops", Description = "芝士胡椒的美味",
        NumberInStock = 2},
    new ProductInfo{ Name = "RipOff Water", Description = "从水龙头到你的钱包",
        NumberInStock = 100},
    new ProductInfo{ Name = "Classic Valpo Pizza", Description = "人人都爱披萨！",
        NumberInStock = 73}
};

// 我们将在各处调用各种方法！
Console.ReadLine();
```

## 基本选择语法

由于 LINQ 查询表达式的语法正确性是在编译时验证的，你需要记住这些操作符的顺序至关重要。简单来说，每个 LINQ 查询表达式都是使用 `from`、`in` 和 `select` 操作符构建的。以下是需要遵循的通用模板：

```csharp
var result =
    from matchingItem in container
    select matchingItem;
```

`from` 操作符后面的项代表一个匹配 LINQ 查询条件的项，你可以随意命名。`in` 操作符后面的项代表要搜索的数据容器（数组、集合、XML 文档等）。

下面是一个简单的查询，它所做的只是选择容器中的每一项（行为类似于数据库中的 `Select *` SQL 语句）。请看以下代码：

```csharp
static void SelectEverything(ProductInfo[] products)
{
    // 获取所有内容！
    Console.WriteLine("所有产品详情：");
    var allProducts = from p in products select p;
    foreach (var prod in allProducts)
    {
        Console.WriteLine(prod.ToString());
    }
}
```

说实话，这个查询表达式并不是特别有用，因为你的子集与传入参数中的数据完全相同。如果你愿意，可以使用以下选择语法仅提取每辆车的 `Name` 值：

```csharp
static void ListProductNames(ProductInfo[] products)
{
    // 现在只获取产品的名称。
    Console.WriteLine("仅产品名称：");
    var names = from p in products select p.Name;
    foreach (var n in names)
    {
        Console.WriteLine("名称: {0}", n);
    }
}
```

## 获取数据子集

要从容器中获取特定的子集，你可以使用 `where` 操作符。此时，通用模板变为以下代码：

```csharp
var result =
    from item
    in container
    where BooleanExpression
    select item;
```

请注意，`where` 操作符需要一个解析为 `Boolean` 的表达式。例如，要从 `ProductInfo[]` 参数中仅提取库存超过 25 件的商品，你可以编写以下代码：

```csharp
static void GetOverstock(ProductInfo[] products)
{
    Console.WriteLine("库存过剩的商品！");
    // 仅获取库存超过 25 件的商品。
    var overstock =
        from p
        in products
        where p.NumberInStock > 25
        select p;
    foreach (ProductInfo c in overstock)
    {
        Console.WriteLine(c.ToString());
    }
}
```

正如本章前面所示，在构建 `where` 子句时，可以使用任何有效的 C# 操作符来构建复杂的表达式。例如，回忆一下这个查询，它只提取速度至少为 100 MPH 的宝马车：

```csharp
// 获取速度至少为 100 MPH 的宝马车。
var onlyFastBMWs =
    from c
    in myCars
    where c.Make == "BMW" && c.Speed >= 100
    select c;
```

## 数据分页

如果你需要获取特定数量的记录，可以使用 `Take()` / `TakeWhile()` / `TakeLast()` 以及

`Skip()`/`SkipWhile()`/`SkipLast()` 方法。第一组方法返回指定数量的记录（`Take()`）、所有满足条件的记录（`TakeWhile()`）或最后指定数量的记录（`TakeLast()`）。第二组方法跳过指定数量的记录（`Skip()`）、跳过所有满足条件的记录（`SkipWhile()`）或跳过最后指定数量的记录（`SkipLast()`）。

这些方法通过 `IEnumerable` 接口公开，因此虽然不能直接在 LINQ 语句上使用分页运算符，但可以在 LINQ 语句的结果上使用它们。

首先创建一个名为 `PagingWithLinq()` 的新方法。第一个示例将从列表中获取前三条记录，然后将结果传递给一个本地函数进行显示。分页方法（如 `where` 子句）参与延迟执行，因此返回类型也是 `IEnumerable<T>`。以下是包含第一个示例和本地辅助函数的方法：

```csharp
static void PagingWithLINQ(ProductInfo[] products)
{
    Console.WriteLine("Paging Operations");
    IEnumerable<ProductInfo> list = (from p in products select p).Take(3);
    OutputResults("The first 3", list);

    static void OutputResults(string message, IEnumerable<ProductInfo> products)
    {
        Console.WriteLine(message);
        foreach (ProductInfo c in products)
        {
            Console.WriteLine(c.ToString());
        }
    }
}
```

`TakeWhile()` 方法在条件为真时持续获取记录。条件以 lambda 表达式的形式传递给该方法，如下所示：

```csharp
list = (from p in products select p).TakeWhile(x => x.NumberInStock > 20);
OutputResults("All while number in stock > 20", list);
```

上述代码返回列表中的前三条记录，因为第四条记录（"Crunchy Pops"）的库存只有两件。需要注意的是，当条件失败时，该方法会停止获取记录，即使后面还有两条记录本应满足条件。如果需要考虑所有记录，则在调用 `TakeWhile()` 之前向列表添加 `orderby` 子句。

`TakeLast()` 方法获取最后指定数量的记录。

```csharp
list = (from p in products select p).TakeLast(2);
OutputResults("The last 2", list);
```

`Skip()` 和 `SkipWhile()` 方法的工作方式相同，只是跳过记录而非获取记录。下一个示例跳过前三条记录，然后返回其余记录：

```csharp
list = (from p in products select p).Skip(3);
OutputResults("Skipping the first 3", list);
```

要跳过库存数量大于 20 的记录，请使用以下代码。请注意，`SkipWhile()` 与 `TakeWhile()` 存在相同的排序问题。这两种方法在记录已按相应顺序排序时效果最佳。

```csharp
list = (from p in products select p).SkipWhile(x => x.NumberInStock > 20);
OutputResults("Skip while number in stock > 20", list);
```

`SkipLast()` 方法获取除最后指定数量之外的所有记录：

```csharp
list = (from p in products select p).SkipLast(2);
OutputResults("All but the last 2", list);
```

这些方法可以组合使用，以实现真正的数据“分页”。要跳过三条记录并获取两条，请执行以下代码：

```csharp
list = (from p in products select p).Skip(3).Take(2);
OutputResults("Skip 3 take 2", list);
```

## 使用范围进行数据分页（10.0 新增）

在 .NET 6/C# 10 中，`Take()` 方法增加了对范围的支持，使得无需同时使用 `Take()` 和 `Skip()` 方法即可实现分页。请注意，`TakeWhile()` 和 `SkipWhile()` 方法尚未更新以支持范围。

以下是一个名为 `PagingWithRanges()` 的新方法，它重复了上一个示例中对 `Take()` 和 `Skip()` 的调用，但使用范围来检索相同的数据：

```csharp
static void PagingWithRanges(ProductInfo[] products)
{
    Console.WriteLine("Paging Operations");
    IEnumerable<ProductInfo> list = (from p in products select p).Take(..3);
    OutputResults("The first 3", list);

    list = (from p in products select p).Take(3..);
    OutputResults("Skipping the first 3", list);

    list = (from p in products select p).Take(²..);
}
```

```csharp
OutputResults("最后两个", list);

list = (from p in products select p).Take(3..5);

OutputResults("跳过 3 个取 2 个", list);

list = (from p in products select p).Take(..²);

OutputResults("跳过最后两个", list);

static void OutputResults(string message, IEnumerable<ProductInfo> products)
{
    Console.WriteLine(message);
    foreach (ProductInfo c in products)
    {
        Console.WriteLine(c.ToString());
    }
}
```

## 使用数据块进行分页（C# 10 新特性）

`Chunk()` 是 .NET 6/C# 10 中新增的另一种分页方法。该方法接受一个参数（`size`），然后将源数据拆分为一个由多个 `Enumerable` 组成的 `Enumerable`。例如，如果我们对 `ProductInfo` 列表应用 `Chunk(2)`，返回值将是一个包含三个列表的列表，每个内部列表包含两条记录。如果列表无法均匀拆分，最后一个列表中的记录数将较少。

下面是一个名为 `PagingWithChunks()` 的新方法，用于演示 `Chunk()` 方法：

```csharp
static void PagingWithChunks(ProductInfo[] products)
{
    Console.WriteLine("分块操作");
    IEnumerable<ProductInfo[]> chunks = products.Chunk(size: 2);
    var counter = 0;
    foreach (var chunk in chunks)
    {
        OutputResults($"第 #{++counter} 块", chunk);
    }

    static void OutputResults(string message, IEnumerable<ProductInfo> products)
    {
        Console.WriteLine(message);
        foreach (ProductInfo c in products)
        {
            Console.WriteLine(c.ToString());
        }
    }
}
```

## 投影新数据类型

## 投影新数据形式

我们还可以从现有数据源中投影出新的数据形式。假设你想接收传入的 `ProductInfo[]` 参数，并获取一个仅包含每个项目名称和描述的结果集。为此，你可以定义一个 `select` 语句，动态生成一个新的匿名类型。

```csharp
static void GetNamesAndDescriptions(ProductInfo[] products)
{
    Console.WriteLine("名称和描述：");
    var nameDesc =
        from p
        in products
        select new { p.Name, p.Description };
    foreach (var item in nameDesc)
    {
        // 也可以直接使用 Name 和 Description 属性。
        Console.WriteLine(item.ToString());
    }
}
```

### 使用 `var` 关键字

请始终记住，当你使用投影的 LINQ 查询时，你无法知道底层数据类型，因为这是在编译时确定的。在这种情况下，`var` 关键字是强制使用的。同样，请注意你不能创建具有隐式类型返回值的方法。因此，以下方法将无法编译：

```csharp
static var GetProjectedSubset(ProductInfo[] products)
{
    var nameDesc =
        from p in products select new { p.Name, p.Description };
    return nameDesc; // 不行！
}
```

### 返回投影结果

当你需要将投影数据返回给调用者时，一种方法是通过 `ToArray()` 扩展方法将查询结果转换为 `System.Array` 对象。因此，如果你将查询表达式更新如下：

```csharp
// 返回值现在是一个 Array。
static Array GetProjectedSubset(ProductInfo[] products)
{
    var nameDesc =
        from p in products select new { p.Name, p.Description };
    // 将匿名对象集合映射为 Array 对象。
    return nameDesc.ToArray();
}
```

你可以像这样调用并处理数据：

```csharp
Array objs = GetProjectedSubset(itemsInStock);
foreach (object o in objs)
{
    Console.WriteLine(o); // 在每个匿名对象上调用 ToString()。
}
```

请注意，你必须使用字面意义上的 `System.Array` 对象，而不能使用 C# 数组声明语法，因为你操作的是编译器生成的匿名类，无法知道底层类型！另外请注意，你没有为泛型 `ToArray<T>()` 方法指定类型参数，因为同样地，直到编译时你才知道底层数据类型，这对于你的目的来说已经太晚了。

### 类型转换的必要性

显而易见的问题是，你失去了任何强类型特性，因为 `Array` 对象中的每个项目都被假定为 `Object` 类型。然而，当你需要返回一个通过投影操作生成匿名类型的 LINQ 结果集时，将数据转换为 `Array` 类型（或通过 `Enumerable` 类型的其他成员转换为其他合适的容器）是强制性的。