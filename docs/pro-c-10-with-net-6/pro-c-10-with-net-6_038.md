# 投影到不同数据类型

除了投影到匿名类型，你还可以将 LINQ 查询的结果投影到其他具体类型。这可以实现静态类型化，并使用 `IEnumerable<T>` 作为结果集。首先，创建一个 `ProductInfo` 类的精简版本。

```
namespace FunWithLinqExpressions;

class ProductInfoSmall
{
    public string Name {get; set;} = "";
    public string Description {get; set;} = "";
    public override string ToString()
        => $"Name={Name}, Description={Description}";
}
```

接下来的改动是将查询结果投影到 `ProductInfoSmall` 对象的集合中，而不是匿名类型。在你的类中添加以下方法：

```
static void GetNamesAndDescriptionsTyped(
    ProductInfo[] products)
{
    Console.WriteLine("名称与描述：");
    IEnumerable<ProductInfoSmall> nameDesc =
        from p
        in products
        select new ProductInfoSmall
        { Name=p.Name, Description=p.Description };
    foreach (ProductInfoSmall item in nameDesc)
    {
        Console.WriteLine(item.ToString());
    }
}
```

使用 LINQ 投影时，你可以选择使用哪种方法（匿名类型或强类型对象）。具体选择完全取决于你的业务需求。

## 使用 Enumerable 获取计数

在投影新数据批次时，你可能需要了解序列中实际返回了多少项。任何时候需要确定 LINQ 查询表达式返回的项目数量，只需使用 `Enumerable` 类的 `Count()` 扩展方法即可。例如，以下方法会找出本地数组中所有长度大于六个字符的字符串对象：

```
static void GetCountFromQuery()
{
    string[] currentVideoGames = {"Morrowind", "Uncharted 2", "Fallout 3", "Daxter", "System Shock 2"};
    // 从查询中获取计数。
    int numb = (from g in currentVideoGames where g.Length > 6 select g).Count();
    // 输出项目数量。
    Console.WriteLine("{0} 项符合 LINQ 查询条件。", numb);
}
```

## 获取非枚举计数（10.0 新特性）

.NET 6/C# 10 引入了 `TryGetNonEnumeratedCount()` 方法，它尝试在不实际枚举列表的情况下获取 `IEnumerable` 的总计数。如果必须枚举列表才能获取计数，该方法会失败。

以下代码演示了一个“轻松”的计数方式，无需枚举整个列表，因此不会引起性能问题：

```
static void GetUnenumeratedCount(ProductInfo[] products)
{
    Console.WriteLine("获取非枚举计数");
    IEnumerable<ProductInfo> query = from p in products select p;
    var result = query.TryGetNonEnumeratedCount(out int count);
    if (result)
    {
        Console.WriteLine($"总计数：{count}");
    }
    else
    {
        Console.WriteLine("尝试获取计数失败");
    }
}
```

以下更新后的代码在调用 `GetProducts()` 局部函数时会失败，因为 `yield return` 必须被枚举：

```
static void GetUnenumeratedCount(ProductInfo[] products)
{
    Console.WriteLine("获取非枚举计数");
    // 为简洁起见省略部分代码
    var newResult = GetProduct(products).TryGetNonEnumeratedCount(out int newCount);
    if (newResult)
    {
        Console.WriteLine($"总计数：{newCount}");
    }
    else
    {
        Console.WriteLine("尝试获取计数失败");
    }

    static IEnumerable<ProductInfo> GetProduct(ProductInfo[] products)
    {
        for (int i = 0;i < products.Count();i++)
        {
            yield return products[i];
        }
    }
}
```

## 反转结果集

你可以使用 `Enumerable` 类的 `Reverse()` 扩展方法轻松反转结果集中的项目。例如，以下方法会以相反顺序选择传入的 `ProductInfo[]` 参数中的所有项目：

```
static void ReverseEverything(ProductInfo[] products)
{
    Console.WriteLine("反转后的产品：");
    var allProducts = from p in products select p;
    foreach (var prod in allProducts.Reverse())
    {
        Console.WriteLine(prod.ToString());
    }
}
```

## 排序表达式



正如你在本章开头的示例中所见，查询表达式可以使用 `orderby` 运算符，根据特定值对子集中的项进行排序。默认情况下，排序顺序为升序；因此，按字符串排序将按字母顺序排列，按数值数据排序将从低到高，以此类推。如果需要以降序查看结果，只需包含 `descending` 运算符。思考以下方法：

```csharp
static void AlphabetizeProductNames(ProductInfo[] products)
{
    // 获取产品名称，并按字母顺序排列。
    var subset = from p in products orderby p.Name select p;
    Console.WriteLine("按名称排序：");
    foreach (var p in subset)
    {
        Console.WriteLine(p.ToString());
    }
}
```

虽然升序是默认顺序，但你可以使用 `ascending` 运算符来明确你的意图。

```csharp
var subset = from p in products orderby p.Name ascending select p;
```

如果你想以降序获取项目，可以通过 `descending` 运算符来实现。

```csharp
var subset = from p in products orderby p.Name descending select p;
```

## LINQ：更优的维恩图工具

`Enumerable` 类支持一组扩展方法，允许你使用两个（或更多）LINQ 查询作为基础，来查找数据的并集、差集、连接和交集。首先，考虑 `Except()` 扩展方法，它将返回一个 LINQ 结果集，其中包含两个容器之间的差异，在本例中，差异值为 `Yugo`。

```csharp
static void DisplayDiff()
{
    List<string> myCars =
        new List<string> {"Yugo", "Aztec", "BMW"};
    List<string> yourCars =
        new List<string>{"BMW", "Saab", "Aztec" };

    var carDiff =
        (from c in myCars select c)
        .Except(from c2 in yourCars select c2);

    Console.WriteLine("以下是你没有，但我有的：");
    foreach (string s in carDiff)
    {
        Console.WriteLine(s); // 输出 Yugo。
    }
}
```

`Intersect()` 方法将返回一个结果集，其中包含一组容器中的共同数据项。例如，以下方法返回序列 `Aztec` 和 `BMW`：

```csharp
static void DisplayIntersection()
{
    List<string> myCars = new List<string> { "Yugo", "Aztec", "BMW" };
    List<string> yourCars = new List<string> { "BMW", "Saab", "Aztec" };

    // 获取共同成员。
    var carIntersect =
        (from c in myCars select c)
        .Intersect(from c2 in yourCars select c2);

    Console.WriteLine("以下是我们共同拥有的：");
    foreach (string s in carIntersect)
    {
        Console.WriteLine(s); // 输出 Aztec 和 BMW。
    }
}
```

`Union()` 方法，正如你所料，返回一个结果集，其中包含一批 LINQ 查询中的所有成员。与任何标准的并集一样，如果某个共同成员出现多次，你不会看到重复的值。因此，以下方法将输出值 `Yugo`、`Aztec`、`BMW` 和 `Saab`：

```csharp
static void DisplayUnion()
{
    List<string> myCars =
        new List<string> { "Yugo", "Aztec", "BMW" };
    List<string> yourCars =
        new List<string> { "BMW", "Saab", "Aztec" };

    // 获取这些容器的并集。
    var carUnion =
        (from c in myCars select c)
        .Union(from c2 in yourCars select c2);

    Console.WriteLine("以下是所有内容：");
    foreach (string s in carUnion)
    {
        Console.WriteLine(s); // 输出所有共同成员。
    }
}
```

最后，`Concat()` 扩展方法返回一个结果集，它是 LINQ 结果集的直接连接。例如，以下方法输出结果 `Yugo`、`Aztec`、`BMW`、`BMW`、`Saab` 和 `Aztec`：

```csharp
static void DisplayConcat()
{
    List<string> myCars =
        new List<string> { "Yugo", "Aztec", "BMW" };
    List<string> yourCars =
        new List<string> { "BMW", "Saab", "Aztec" };

    var carConcat =
        (from c in myCars select c)
        .Concat(from c2 in yourCars select c2);

    // 输出：
    // Yugo Aztec BMW BMW Saab Aztec。
    foreach (string s in carConcat)
    {
        Console.WriteLine(s);
    }
}
```

## 带选择器的维恩图（10.0 新特性）

.NET 6/C# 10 引入了一组新方法，增加了在查找数据的并集、差集和交集时使用选择器的能力。选择器使用列表中对象的特定属性来决定要执行的操作。



`ExceptBy()`扩展方法使用选择器从第一个集合中移除记录，其中选择器的值存在于第二个集合中。以下方法创建两个元组列表，并使用`Age`属性作为选择器。Claire 和 Pat 与 Lindsey 年龄相同，但 Francis 和 Ashley 的`Age`值不在第二个列表中。因此`ExceptBy()`扩展方法的结果是 Francis 和 Ashley：

```
static void DisplayDiffBySelector()
{
    var first = new (string Name, int Age)[] { ("Francis", 20), ("Lindsey", 30),
        ("Ashley", 40) };
    var second = new (string Name, int Age)[] { ("Claire", 30), ("Pat", 30), ("Drew", 33) };
    var result = first.ExceptBy(second.Select(x => x.Age), product => product.Age);
    Console.WriteLine("Except for by selector:");
    foreach (var item in result)
    {
        Console.WriteLine(item); // { ("Francis", 20), ("Ashley", 40) }
    }
}
```

`IntersectBy()`方法将返回一个结果集，其中包含基于选择器的容器集合中的公共数据项。以下方法返回元组 Lindsey。请注意，尽管 Claire 和 Pat 的`Age`值与 Lindsey 相同，但它们不会被返回，因为`IntersectBy()`方法每个选择器值只返回一个结果。

```
static void DisplayIntersectionBySelector()
{
    var first = new (string Name, int Age)[] { ("Francis", 20), ("Lindsey", 30),
        ("Ashley", 40) };
    var second = new (string Name, int Age)[] { ("Claire", 30), ("Pat", 30), ("Drew", 33) };
    var result = first.IntersectBy(second.Select(x => x.Age), person => person.Age);
    Console.WriteLine("Intersection by selector:");
    foreach (var item in result)
    {
        Console.WriteLine(item); // { ("Lindsey", 30) }
    }
}
```

颠倒第一个和第二个列表之间的调用仍然会产生一个结果，即第二个列表中第一个选择器值为 30 的元组。

```
var result = second.IntersectBy(first.Select(x => x.Age), person => person.Age);
// returns ("Claire", 30)
```

`UnionBy()`方法返回一个结果集，其中包含选择器的所有值，以及组合列表中第一个具有匹配该列表值的成员。在以下方法中，请注意，虽然每个`Age`值都在结果中表示，但 Claire 和 Pat 不在其中，因为它们的`Age`已由 Lindsey 表示：

```
static void DisplayUnionBySelector()
{
    var first = new (string Name, int Age)[] { ("Francis", 20), ("Lindsey", 30),
        ("Ashley", 40) };
    var second = new (string Name, int Age)[] { ("Claire", 30), ("Pat", 30), ("Drew", 33) };
    var result = first.UnionBy(second, person => person.Age);
    Console.WriteLine("Union by selector:");
    foreach (var item in result)
    {
        Console.WriteLine(item); // { ("Francis", 20), ("Lindsey", 30), ("Ashley", 40), ("Drew", 33) }
    }
}
```

这些新方法`ExceptBy()`、`IntersectBy()`和`UnionBy()`为你的列表工具集增添了很多功能，但正如你所见，它们可能并不总是按你期望的方式工作。

## 删除重复项

当你调用`Concat()`扩展方法时，最终可能会在获取的结果中出现冗余条目，这在某些情况下可能正是你想要的。然而，在其他情况下，你可能希望删除数据中的重复条目。为此，只需调用`Distinct()`扩展方法，如下所示：

```
static void DisplayConcatNoDups()
{
    List<string> myCars =
        new List<String> { "Yugo", "Aztec", "BMW" };
    List<string> yourCars =
        new List<String> { "BMW", "Saab", "Aztec" };
    var carConcat =
        (from c in myCars select c)
        .Concat(from c2 in yourCars select c2);
    // Prints:
    // Yugo Aztec BMW Saab.
    foreach (string s in carConcat.Distinct())
    {
        Console.WriteLine(s);
    }
}
```

### 使用选择器删除重复项（10.0 新特性）

.NET 6/C# 10 中另一个用于处理列表的新方法是`DistinctBy()`方法。此方法与其同类方法`UnionBy()`、`IntersectBy()`和`ExceptBy()`一样，使用选择器来执行其功能。以下示例按`Age`获取不同的记录。请注意，最终列表仅包含三个`Age`值为 30 的元组中的 Lindsey。接受的元组是列表中第一个出现的元组。

```
static void DisplayConcatNoDupsBySelector()
{
    var first = new (string Name, int Age)[] { ("Francis", 20), ("Lindsey", 30),
        ("Ashley", 40) };
    var second = new (string Name, int Age)[] { ("Claire", 30), ("Pat", 30), ("Drew", 33) };
    var result = first.Concat(second).DistinctBy(x => x.Age);
    Console.WriteLine("Distinct by selector:");
    foreach (var item in result)
    {
        Console.WriteLine(item); // { ("Francis", 20), ("Lindsey", 30), ("Ashley", 40), ("Drew", 33) }
    }
}
```

## LINQ 聚合操作

LINQ 查询也可以设计为对结果集执行各种聚合操作。`Count()`扩展方法就是这样一个聚合示例。其他可能性包括使用`Enumerable`类的`Max()`、`Min()`、`Average()`或`Sum()`成员来获取值的平均值、最大值、最小值或总和。以下是一个简单示例：

```
static void AggregateOps()
{
    double[] winterTemps = { 2.0, -21.3, 8, -4, 0, 8.2 };
    // Various aggregation examples.
    Console.WriteLine("Max temp: {0}",
        (from t in winterTemps select t).Max());
    Console.WriteLine("Min temp: {0}",
        (from t in winterTemps select t).Min());
    Console.WriteLine("Average temp: {0}",
        (from t in winterTemps select t).Average());
    Console.WriteLine("Sum of all temps: {0}",
        (from t in winterTemps select t).Sum());
}
```

### 使用选择器进行聚合（10.0 新特性）

.NET 6/C# 10 中引入的两个新的聚合函数是`MaxBy()`和`MinBy()`。使用之前的`ProductInfo`列表，以下是一个使用`NumberInStock`属性获取最大值和最小值的方法：

```
static void AggregateOpsBySelector(ProductInfo[] products)
{
    Console.WriteLine("Max by In Stock: {0}", products.MaxBy(x => x.NumberInStock));
    Console.WriteLine("Min temp: {0}", products.MinBy(x => x.NumberInStock));
}
```

## LINQ 查询语句的内部表示

虽然这不是一个完整的 LINQ 参考，但本章前面的示例应该足以让你对构建 LINQ 查询表达式的过程感到得心应手。你将在本文后续内容中看到更多示例，尤其是在 Entity Framework Core 章节中。为了结束你对 LINQ 的初步了解，本章的其余部分将深入探讨 C# LINQ 查询运算符与底层对象模型之间的细节。

到目前为止，你已经了解了使用各种 C# 查询运算符（如`from`、`in`、`where`、`orderby`和`select`）构建查询表达式的过程。此外，你还发现 LINQ to Objects API 的某些功能只能在调用`Enumerable`类的扩展方法时才能访问。

然而，事实是，当 LINQ 查询被编译时，C# 编译器会将所有 C# LINQ 运算符转换为对`Enumerable`类方法的调用。

`Enumerable`的许多方法都被设计为接受委托作为参数。许多方法需要一个名为`Func<>`的泛型委托，这在你学习第 10 章中的泛型委托时已经介绍过。考虑`Enumerable`的`Where()`方法，当你使用 C# `where` LINQ 查询运算符时，会代表你调用该方法。

```
// Overloaded versions of the Enumerable.Where<T>() method.
// Note the second parameter is of type System.Func<>.
public static IEnumerable<TSource> Where<TSource>(
    this IEnumerable<TSource> source,
    System.Func<TSource, int, bool> predicate)
public static IEnumerable<TSource> Where<TSource>(
    this IEnumerable<TSource> source,
    System.Func<TSource, bool> predicate)
```



`Func<>`委托（顾名思义）表示一个具有最多 16 个参数和一个返回值的给定函数的模式。如果你使用 Visual Studio 对象浏览器检查此类型，你会注意到`Func<>`委托的各种形式。以下是一个示例：

```
// The various formats of the Func<> delegate.
public delegate TResult Func<T1,T2,T3,T4,TResult>(T1 arg1, T2 arg2, T3 arg3, T4 arg4)
public delegate TResult Func<T1,T2,T3,TResult>(T1 arg1, T2 arg2, T3 arg3)
public delegate TResult Func<T1,T2,TResult>(T1 arg1, T2 arg2)
public delegate TResult Func<T1,TResult>(T1 arg1)
public delegate TResult Func<TResult>()
```

鉴于`System.Linq.Enumerable`的许多成员要求将委托作为输入，在调用它们时，你可以手动创建一个新的委托类型并编写必要的目标方法，使用 C#匿名方法，或定义合适的 lambda 表达式。无论采用哪种方法，结果都是相同的。

虽然使用 C# LINQ 查询运算符无疑是构建 LINQ 查询表达式最简单的方法，但让我们逐一探讨这些可能的方法，以便你能看到 C#查询运算符与底层`Enumerable`类型之间的联系。

## 使用查询运算符构建查询表达式（重访）

首先，创建一个名为`LinqUsingEnumerable`的新控制台应用程序项目。`Program.cs`文件将定义一系列静态辅助方法（每个方法都在顶级语句中调用），以说明构建 LINQ 查询表达式的各种方式。

第一个方法`QueryStringsWithOperators()`提供了构建查询表达式最直接的方式，并且与本章前面`LinqOverArray`示例中展示的代码相同。

```csharp
static void QueryStringWithOperators()
{
    Console.WriteLine("***** Using Query Operators *****");
    string[] currentVideoGames = {"Morrowind", "Uncharted 2", "Fallout 3", "Daxter", "System Shock 2"};
    var subset = from game in currentVideoGames
                 where game.Contains(" ") orderby game select game;
    foreach (string s in subset)
    {
        Console.WriteLine("Item: {0}", s);
    }
}
```

使用 C#查询运算符构建查询表达式的明显好处是，`Func<>`委托和对`Enumerable`类型的调用被从你的代码中抽象出来，因为 C#编译器负责执行此转换。可以肯定的是，使用各种查询运算符（`from`、`in`、`where`或`orderby`）构建 LINQ 表达式是最常见且最直接的方法。

## 使用 Enumerable 类型和 Lambda 表达式构建查询表达式

请记住，这里使用的 LINQ 查询运算符仅仅是调用`Enumerable`类型定义的各种扩展方法的简写形式。考虑以下`QueryStringsWithEnumerableAndLambdas()`方法，它处理本地字符串数组，并直接使用`Enumerable`扩展方法：

```csharp
static void QueryStringsWithEnumerableAndLambdas()
{
    Console.WriteLine("***** Using Enumerable / Lambda Expressions *****");
    string[] currentVideoGames = {"Morrowind", "Uncharted 2", "Fallout 3", "Daxter", "System Shock 2"};
    // Build a query expression using extension methods
    // granted to the Array via the Enumerable type.
    var subset = currentVideoGames
        .Where(game => game.Contains(" "))
        .OrderBy(game => game).Select(game => game);
    // Print out the results.
    foreach (var game in subset)
    {
        Console.WriteLine("Item: {0}", game);
    }
    Console.WriteLine();
}
```

在这里，你首先在`currentVideoGames`字符串数组上调用`Where()`扩展方法。回想一下，`Array`类通过`Enumerable`授予的扩展方法获得此功能。`Enumerable.Where()`方法需要一个`System.Func<T1, TResult>`委托参数。该委托的第一个类型参数表示要处理的`IEnumerable<T>`兼容数据（本例中为字符串数组），而第二个类型参数表示方法结果数据，该数据从提供给 lambda 表达式的单个语句中获得。

`Where()`方法的返回值在此代码示例中隐藏，但在底层，你操作的是一个`Enumerable`类型。从这个对象，你调用泛型`OrderBy()`方法，该方法也需要一个`Func<>`委托参数。这次，你只是通过一个合适的 lambda 表达式依次传递每个项。调用`OrderBy()`的结果是初始数据的一个新的有序序列。最后，你在`OrderBy()`返回的序列上调用`Select()`方法，这会产生最终的数据集，并存储在一个隐式类型变量`subset`中。

可以肯定的是，这种“长格式”的 LINQ 查询比之前的 C# LINQ 查询运算符示例更难解析。部分复杂性无疑是由于使用点运算符将调用链接在一起。以下是相同的查询，每一步都分解为离散的块（正如你可能猜到的，你可以以各种方式分解整个查询）：

```csharp
static void QueryStringsWithEnumerableAndLambdas2()
{
    Console.WriteLine("***** Using Enumerable / Lambda Expressions *****");
    string[] currentVideoGames = {"Morrowind", "Uncharted 2", "Fallout 3", "Daxter", "System Shock 2"};
    // Break it down!
    var gamesWithSpaces = currentVideoGames.Where(game => game.Contains(" "));
    var orderedGames = gamesWithSpaces.OrderBy(game => game);
    var subset = orderedGames.Select(game => game);
    foreach (var game in subset)
    {
        Console.WriteLine("Item: {0}", game);
    }
    Console.WriteLine();
}
```

正如你可能同意的，直接使用`Enumerable`类的方法构建 LINQ 查询表达式比使用 C#查询运算符要冗长得多。同样，由于`Enumerable`的方法需要委托作为参数，你通常需要编写 lambda 表达式，以便输入数据能够由底层的委托目标处理。

## 使用 Enumerable 类型和匿名方法构建查询表达式

鉴于 C# lambda 表达式仅仅是处理匿名方法的简写符号，请考虑在`QueryStringsWithAnonymousMethods()`辅助函数中创建的第三个查询表达式，如下所示：

```csharp
static void QueryStringsWithAnonymousMethods()
{
    Console.WriteLine("***** Using Anonymous Methods *****");
    string[] currentVideoGames = {"Morrowind", "Uncharted 2", "Fallout 3", "Daxter", "System Shock 2"};
    // Build the necessary Func<> delegates using anonymous methods.
    Func<string, bool> searchFilter = delegate(string game) { return game.Contains(" "); };
    Func<string, string> itemToProcess = delegate(string s) { return s; };
    // Pass the delegates into the methods of Enumerable.
    var subset = currentVideoGames.Where(searchFilter).OrderBy(itemToProcess).Select(itemToProcess);
    // Print out the results.
    foreach (var game in subset)
    {
        Console.WriteLine("Item: {0}", game);
    }
    Console.WriteLine();
}
```

这个查询表达式的迭代更加冗长，因为你手动创建了`Enumerable`类的`Where()`、`OrderBy()`和`Select()`方法所使用的`Func<>`委托。从好的方面来看，匿名方法语法确实将所有委托处理包含在单个方法定义中。尽管如此，此方法在功能上等同于前面部分创建的`QueryStringsWithEnumerableAndLambdas()`和`QueryStringsWithOperators()`方法。

## 使用 Enumerable 类型和原始委托构建查询表达式

最后，如果你想使用*最冗长的方法*构建查询表达式，你可以避免使用 lambda/匿名方法语法，并为每个`Func<>`直接创建委托目标。



`type`。以下是查询表达式的最终迭代版本，它被建模在一个名为 `VeryComplexQueryExpression` 的新类类型中：

```csharp
class VeryComplexQueryExpression
{
    public static void QueryStringsWithRawDelegates()
    {
        Console.WriteLine("***** 使用原始委托 *****");
        string[] currentVideoGames = {"Morrowind", "Uncharted 2", "Fallout 3", "Daxter", "System Shock 2"};

        // 构建必要的 Func<> 委托。
        Func<string, bool> searchFilter =
            new Func<string, bool>(Filter);
        Func<string, string> itemToProcess =
            new Func<string,string>(ProcessItem);

        // 将委托传递给 Enumerable 的方法。
        var subset =
            currentVideoGames
            .Where(searchFilter)
            .OrderBy(itemToProcess)
            .Select(itemToProcess);

        // 打印结果。
        foreach (var game in subset)
        {
            Console.WriteLine("项目: {0}", game);
        }
        Console.WriteLine();
    }

    // 委托目标方法。
    public static bool Filter(string game)
    {
        return game.Contains(" ");
    }
    public static string ProcessItem(string game)
    {
        return game;
    }
}
```

你可以通过在 `Program.cs` 文件的顶级语句中调用此方法来测试字符串处理逻辑的这个迭代版本，如下所示：

```csharp
VeryComplexQueryExpression.QueryStringsWithRawDelegates();
```

如果你现在运行应用程序来测试每种可能的方法，无论采用哪种路径，输出结果都完全相同，这应该不会太令人惊讶。请记住以下几点，了解 LINQ 查询表达式在底层是如何表示的：

- 查询表达式是使用各种 C# 查询运算符创建的。
- 查询运算符只是调用由 `System.Linq.Enumerable` 类型定义的扩展方法的简写符号。
- `Enumerable` 的许多方法都需要委托（特别是 `Func<>`）作为参数。
- 任何需要委托参数的方法都可以改用 lambda 表达式传递。
- Lambda 表达式只是匿名方法的伪装（这大大提高了可读性）。
- 匿名方法是分配原始委托并手动构建委托目标方法的简写符号。

呼！这可能比你想了解的底层细节要深入一些，但我希望这个讨论能帮助你理解用户友好的 C# 查询运算符在幕后做了什么。

#### 总结

LINQ 是一组相关技术，旨在提供一种统一、对称的方式来与各种形式的数据进行交互。正如本章所解释的，LINQ 可以与任何实现 `IEnumerable<T>` 接口的类型进行交互，包括简单数组以及泛型和非泛型数据集合。

如你所见，使用 LINQ 技术是通过几种 C# 语言特性完成的。例如，鉴于 LINQ 查询表达式可以返回任意数量的结果集，通常使用 `var` 关键字来表示底层数据类型。Lambda 表达式、对象初始化语法和匿名类型都可以用来构建功能强大且紧凑的 LINQ 查询。

更重要的是，你已经看到 C# LINQ 查询运算符只是调用 `System.Linq.Enumerable` 类型静态成员的简写符号。如所示，`Enumerable` 的大多数成员都操作 `Func<T>` 委托类型，这些委托可以将字面方法地址、匿名方法或 lambda 表达式作为输入来评估查询。

##### 第 14 章：进程、应用程序域和加载上下文

在本章中，你将深入探讨程序集如何由运行时承载的细节，并理解进程、应用程序域和对象上下文之间的关系。

简而言之，*应用程序域*（或简称为 *AppDomains*）是给定进程内的逻辑子分区，用于承载一组相关的 .NET Core 程序集。如你将看到的，AppDomain 进一步细分为*上下文边界*，用于对具有相似特性的 .NET Core 对象进行分组。利用上下文的概念，运行时可以确保具有特殊要求的对象得到适当处理。



