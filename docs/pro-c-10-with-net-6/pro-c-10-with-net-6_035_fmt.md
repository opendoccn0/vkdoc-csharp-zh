# LINQ to Objects

虽然当前的示例程序相对容易确定结果集可以捕获为字符串对象的枚举（例如 `IEnumerable<string>`），但我猜测，子集实际上是 `OrderedEnumerable<TElement, TKey>` 类型这一点并不明显。

鉴于 LINQ 结果集可以使用各种 LINQ 中心命名空间中的多种类型来表示，定义合适的类型来保存结果集会变得很繁琐，因为在许多情况下，底层类型可能并不明显，甚至无法直接从你的代码库中访问（而且你会看到，在某些情况下，类型是在编译时生成的）。

为了进一步强调这一点，请考虑在 `Program.cs` 文件中定义的以下附加辅助方法：

```csharp
static void QueryOverInts()
{
    int[] numbers = {10, 20, 30, 40, 1, 2, 3, 8};

    // 仅打印小于 10 的项。
    IEnumerable<int> subset = from i in numbers where i < 10 select i;

    foreach (int i in subset)
    {
        Console.WriteLine("Item: {0}", i);
    }

    ReflectOverQueryResults(subset);
}
```

在这种情况下，`subset` 变量是一个完全不同的底层类型。这一次，实现 `IEnumerable<int>` 接口的类型是一个名为 `WhereArrayIterator<T>` 的低级类。

```
Item: 1
Item: 2
Item: 3
Item: 8

***** 关于查询的信息 *****
resultSet is of type: WhereArrayIterator`1
resultSet location: System.Linq
```

鉴于 LINQ 查询的确切底层类型显然并不明显，这些最初的示例将查询结果表示为 `IEnumerable<T>` 变量，其中 `T` 是返回序列中数据的类型（`string`、`int` 等）。然而，这仍然相当繁琐。雪上加霜的是，鉴于 `IEnumerable<T>` 扩展了非泛型的 `IEnumerable` 接口，因此也可以像下面这样捕获 LINQ 查询的结果：

```csharp
System.Collections.IEnumerable subset =
    from i in numbers
    where i < 10
    select i;
```

值得庆幸的是，在使用 LINQ 查询时，隐式类型大大简化了问题。

```csharp
static void QueryOverInts()
{
    int[] numbers = {10, 20, 30, 40, 1, 2, 3, 8};

    // 在此处使用隐式类型...
    var subset = from i in numbers where i < 10 select i;

    // ...以及此处。
    foreach (var i in subset)
    {
        Console.WriteLine("Item: {0} ", i);
    }

    ReflectOverQueryResults(subset);
}
```

根据经验法则，在捕获 LINQ 查询的结果时，你应始终使用隐式类型。但请记住，（在大多数情况下）*真正*的返回值是实现泛型 `IEnumerable<T>` 接口的类型。

这个类型在底层究竟是什么（`OrderedEnumerable<TElement, TKey>`、`WhereArrayIterator<T>` 等）并不重要，也无需去发现。如前面的代码示例所示，你可以简单地在 `foreach` 结构中使用 `var` 关键字来遍历获取到的数据。

## LINQ 与扩展方法

虽然当前示例没有让你直接编写任何扩展方法，但实际上你正在后台无缝地使用它们。LINQ 查询表达式可用于遍历实现泛型 `IEnumerable<T>` 接口的数据容器。然而，`System.Array` 类类型（用于表示字符串数组和整数数组）并没有实现这个约定。

```csharp
// System.Array 类型似乎没有实现
// 查询表达式所需的正确基础结构！
public abstract class Array : ICloneable, IList,
    IStructuralComparable, IStructuralEquatable
{
    ...
}
```

虽然 `System.Array` 没有直接实现 `IEnumerable<T>` 接口，但它通过静态的 `System.Linq.Enumerable` 类类型间接获得了此类型所需的功能（以及许多其他 LINQ 中心的成员）。

这个工具类定义了许多泛型扩展方法（例如 `Aggregate<T>()`、`First<T>()`、`Max<T>()` 等），`System.Array`（以及其他类型）在后台获得了这些方法。因此，如果你对 `currentVideoGames` 局部变量应用点运算符，你会发现许多在 `System.Array` 的正式定义中*没有*的成员。

## 延迟执行的作用

关于 LINQ 查询表达式的另一个重要点是，当它们返回一个序列时，实际上并不会被计算，直到你遍历结果序列。正式地说，这被称为*延迟执行*。这种方法的好处是，你可以对同一个容器多次应用相同的 LINQ 查询，并确信你获得的是最新、最准确的结果。请考虑对 `QueryOverInts()` 方法进行以下更新：

```csharp
static void QueryOverInts()
{
    int[] numbers = { 10, 20, 30, 40, 1, 2, 3, 8 };

    // 获取小于十的数字。
    var subset = from i in numbers where i < 10 select i;

    // LINQ 语句在此处计算！
    foreach (var i in subset)
    {
        Console.WriteLine("{0} < 10", i);
    }

    Console.WriteLine();

    // 更改数组中的一些数据。
    numbers[0] = 4;

    // 再次计算！
    foreach (var j in subset)
    {
        Console.WriteLine("{0} < 10", j);
    }

    Console.WriteLine();

    ReflectOverQueryResults(subset);
}
```

> **注意：** 当 LINQ 语句选择单个元素时（使用 `First`/`FirstOrDefault`、`Single`/`SingleOrDefault` 或任何聚合方法），查询会立即执行。`First`、`FirstOrDefault`、`Single` 和 `SingleOrDefault` 将在下一节介绍。聚合方法将在本章后面介绍。

如果你再次执行该程序，你将看到以下输出。请注意，第二次遍历请求的序列时，你会发现一个额外的成员，因为你将数组中的第一个项设置为小于十的值。

```
1 < 10
2 < 10
3 < 10
8 < 10

4 < 10
1 < 10
2 < 10
3 < 10
8 < 10
```

Visual Studio 的一个有用方面是，如果你在 LINQ 查询计算之前设置断点，你可以在调试会话期间查看其内容。只需将鼠标光标悬停在 LINQ 结果集变量上（图 13-1 中的 `subset`）。此时，你将获得通过展开“结果视图”选项来立即计算查询的选项。

**图 13-1.** 调试 LINQ 表达式

### DefaultIfEmpty（10.0 新增）

C# 10 新增了 `DefaultIfEmpty()` 方法，该方法返回序列的元素，如果序列为空，则返回默认值。查询执行会延迟，直到遍历列表。以下示例展示了 `DefaultIfEmpty()` 的实际应用：

# 立即执行的作用

当你需要在 `foreach` 逻辑之外计算一个产生序列的 LINQ 表达式时，你可以调用 `Enumerable` 类型定义的任意数量的扩展方法，例如 `ToArray<T>()`、`ToDictionary<TSource,TKey>()` 和 `ToList<T>()`。这些方法将导致 LINQ 查询在你调用其中一个扩展方法以获取数据快照的那一刻立即执行。完成后，数据快照可以独立操作。

此外，如果你只寻找单个元素，查询会立即执行。`First()` 返回序列的第一个成员（并且应始终与 `OrderBy()` 或 `OrderByDescending()` 一起使用）。`FirstOrDefault()` 在没有任何项可返回时（例如，当原始序列为空或 `Where()` 子句过滤掉所有项时），返回列表中项类型的默认值。

`out all elements`。`Single()` 也会返回序列中的第一个成员（基于 `Orderby()`/`OrderByDescending()` 排序，如果没有排序子句则按元素顺序）。与名称相似的对应方法一样，如果序列中没有任何元素（或所有记录都被 `where` 子句过滤掉），`SingleOrDefault()` 会返回该元素类型的默认值。如果没有返回任何记录，`First()` 和 `Single()` 会抛出异常提示没有返回记录，而 `FirstOrDefault()` 和 `SingleOrDefault()` 则直接返回 `null`。`First()`/`FirstOrDefault()` 与 `Single()`/`SingleOrDefault()` 的区别在于：如果查询返回了多个元素，`Single()`/`SingleOrDefault()` 会抛出异常。

```csharp
static void ImmediateExecution()
{
    Console.WriteLine();
    Console.WriteLine("Immediate Execution");
    int[] numbers = { 10, 20, 30, 40, 1, 2, 3, 8 };

    //获取序列顺序中的第一个元素
    int number = (from i in numbers select i).First();
    Console.WriteLine("First is {0}", number);

    //获取查询顺序中的第一个元素
    number = (from i in numbers orderby i select i).First();
    Console.WriteLine("First is {0}", number);

    //获取与查询匹配的单个元素
    number = (from i in numbers where i > 30 select i).Single();
    Console.WriteLine("Single is {0}", number);

    //如果没有返回任何结果，则返回 null
    number = (from i in numbers where i > 99 select i).FirstOrDefault();
    number = (from i in numbers where i > 99 select i).SingleOrDefault();

    try
    {
        //如果没有返回记录，则抛出异常
        number = (from i in numbers where i > 99 select i).First();
    }
    catch (Exception ex)
    {
        Console.WriteLine("An exception occurred: {0}", ex.Message);
    }

    try
    {
        //如果没有返回记录，则抛出异常
        number = (from i in numbers where i > 99 select i).Single();
    }
    catch (Exception ex)
    {
        Console.WriteLine("An exception occurred: {0}", ex.Message);
    }

    try
    {
        //如果多个元素通过查询，则抛出异常
        number = (from i in numbers where i > 10 select i).Single();
    }
    catch (Exception ex)
    {
        Console.WriteLine("An exception occurred: {0}", ex.Message);
    }

    // 立即以 int[] 形式获取数据。
    int[] subsetAsIntArray =
        (from i in numbers where i < 10 select i).ToArray<int>();

    // 立即以 List<int> 形式获取数据。
    List<int> subsetAsListOfInts =
        (from i in numbers where i < 10 select i).ToList<int>();
}
```

请注意，整个 LINQ 表达式被包裹在括号内，以便将其转换为正确的底层类型（无论是什么类型），从而调用 `Enumerable` 的扩展方法。

另外，回顾第 10 章的内容，当 C# 编译器能够明确确定泛型的类型参数时，你无需指定该类型参数。因此，你也可以像下面这样调用 `ToArray()`（或 `ToList()`）：

```csharp
int[] subsetAsIntArray =
    (from i in numbers where i < 10 select i).ToArray();
```

当你需要将 LINQ 查询的结果返回给外部调用者时，立即执行的实用性显而易见。而且，幸运的是，这恰好是本章的下一个主题。

## 为 `First`/`Last`/`Single` OrDefault 方法设置默认值（10 新特性）

`FirstOrDefault()`、`SingleOrDefault()` 和 `LastOrDefault()` 方法已在 .NET 6/C# 10 中更新，允许在查询未返回任何元素时指定默认值。这些方法的基础版本会自动设置默认值（数字为 0，类为 `null` 等）。现在，你可以在没有返回记录时通过编程方式设置默认值。

请看下面这个简单的示例。示例 LINQ 查询没有返回任何记录。每个方法不是返回默认值零，而是返回一个不同的负数。

```csharp
static void SettingDefaults()
{
    int[] numbers = Array.Empty<int>();
    var query = from i in numbers where i>100 select i;
    var number = query.FirstOrDefault(-1);
    Console.WriteLine(number);
    number = query.SingleOrDefault(-2);
    Console.WriteLine(number);
    number = query.LastOrDefault(-3);
    Console.WriteLine(number);
}
```

## 返回 LINQ 查询的结果

可以在类（或结构）中定义一个字段，其值为 LINQ 查询的结果。然而，要做到这一点，你不能使用隐式类型（因为 `var` 关键字不能用于字段），并且 LINQ 查询的目标不能是实例级数据；因此，它必须是静态的。鉴于这些限制，你很少需要编写如下代码：

```csharp
static void DefaultWhenEmpty()
{
    Console.WriteLine("Default When Empty");
    int[] numbers = { 10, 20, 30, 40, 1, 2, 3, 8 };

    //返回所有数字
    foreach (var i in numbers.DefaultIfEmpty(-1))
    {
        Console.Write($"{i},");
    }
    Console.WriteLine();

    //由于序列为空，返回 -1
    foreach (var i in (from i in numbers where i > 99 select i).DefaultIfEmpty(-1))
    {
        Console.Write($"{i},");
    }
    Console.WriteLine();
}
```

```
class LINQBasedFieldsAreClunky
{
    private static string[] currentVideoGames =
        {"Morrowind", "Uncharted 2",
         "Fallout 3", "Daxter", "System Shock 2"};

    // 这里不能使用隐式类型！必须知道子集的类型！
    private IEnumerable<string> subset =
        from g in currentVideoGames
        where g.Contains(" ")
        orderby g
        select g;

    public void PrintGames()
    {
        foreach (var item in subset)
        {
            Console.WriteLine(item);
        }
    }
}
```

通常，LINQ 查询是在方法或属性的作用域内定义的。此外，为了简化编程，用于保存结果集的变量将使用 `var` 关键字存储为隐式类型的局部变量。现在，回顾一下[第 3 章](https://doi.org/10.1007/978-1-4842-7869-7_3)的内容，隐式类型变量不能用于定义类或结构的参数、返回值或字段。

鉴于这一点，你可能想知道究竟如何将查询结果返回给外部调用者。答案是：视情况而定。如果你有一个由强类型数据组成的结果集，例如字符串数组或 `List<Car>`，你可以放弃使用 `var` 关键字，而使用合适的 `IEnumerable<T>` 或 `IEnumerable` 类型（再次说明，因为 `IEnumerable<T>` 扩展了 `IEnumerable`）。考虑以下针对名为 `LinqRetValues` 的新控制台应用程序的示例：

```
Console.WriteLine("***** LINQ 返回值 *****\n");
IEnumerable<string> subset = GetStringSubset();
foreach (string item in subset)
{
    Console.WriteLine(item);
}
Console.ReadLine();

static IEnumerable<string> GetStringSubset()
{
    string[] colors = {"浅红", "绿", "黄", "深红", "红", "紫"};

    // 注意 subset 是一个兼容 IEnumerable<string> 的对象。
    IEnumerable<string> theRedColors = from c in colors where c.Contains("红") select c;
    return theRedColors;
}
```

结果符合预期。

```
浅红
深红
红
```

## 通过即时执行返回 LINQ 结果

这个示例之所以能按预期工作，仅仅是因为 `GetStringSubset()` 的返回值以及该方法中的 LINQ 查询都是强类型的。如果你使用 `var` 关键字来定义 `subset` 变量，那么只有当方法原型仍然声明为返回 `IEnumerable<string>`（并且隐式类型的局部变量实际上与指定的返回类型兼容）时，才允许返回该值。

由于操作 `IEnumerable<T>` 有点不方便，你可以使用即时执行。例如，如果你将序列转换为强类型数组，那么与其返回 `IEnumerable<string>`，不如直接返回一个 `string[]`。考虑 `Program.cs` 文件中这个新方法，它正是这样做的：

```
static string[] GetStringSubsetAsArray()
{
    string[] colors = {"浅红", "绿", "黄", "深红", "红", "紫"};
    var theRedColors = from c in colors where c.Contains("红") select c;

    // 将结果映射到数组。
    return theRedColors.ToArray();
}
```

这样一来，调用者可以愉快地不知道其结果来自 LINQ 查询，并像预期的那样直接处理字符串数组。示例如下：

```
foreach (string item in GetStringSubsetAsArray())
{
    Console.WriteLine(item);
}
```

当尝试向调用者返回 LINQ 投影的结果时，即时执行也至关重要。本章稍后将探讨这个主题。接下来，让我们看看如何将 LINQ 查询应用于泛型和非泛型集合对象。

## 将 LINQ 查询应用于集合对象