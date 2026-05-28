# `Where()` 的返回值与 LINQ 方法链

在此代码示例中，`Where()` 方法的返回值并未直接可见，但在底层，你操作的是一个 `OrderedEnumerable` 类型。从这个对象中，你调用了泛型 `OrderBy()` 方法，该方法同样需要一个 `Func<>` 委托参数。这一次，你只是通过一个合适的 lambda 表达式依次传递每个项。调用 `OrderBy()` 的最终结果是得到初始数据的一个新的有序序列。

最后但同样重要的是，你调用了 `OrderBy()` 返回的序列上的 `Select()` 方法，这产生了最终的数据集，该数据集存储在一个名为 `subset` 的隐式类型变量中。

可以肯定的是，这种“长格式”的 LINQ 查询比之前的 C# LINQ 查询运算符示例更难解析。部分复杂性无疑是由于使用点运算符将调用链接在一起。以下是相同的查询，每一步都分解为离散的块（正如你可能猜到的，你可以以多种方式分解整个查询）：

```csharp
static void QueryStringsWithEnumerableAndLambdas2()
{
  Console.WriteLine("***** 使用 Enumerable / Lambda 表达式 *****");

  string[] currentVideoGames = {"Morrowind", "Uncharted 2",
    "Fallout 3", "Daxter", "System Shock 2"};

  // 分解它！
  var gamesWithSpaces = currentVideoGames.Where(game => game.Contains(" "));
  var orderedGames = gamesWithSpaces.OrderBy(game => game);
  var subset = orderedGames.Select(game => game);

  foreach (var game in subset)
    Console.WriteLine("Item: {0}", game);
  Console.WriteLine();
}
```

你可能同意，直接使用 `Enumerable` 类的方法构建 LINQ 查询表达式比使用 C# 查询运算符要冗长得多。同样，由于 `Enumerable` 的方法需要委托作为参数，你通常需要编写 lambda 表达式，以便让底层委托目标处理输入数据。

## 使用 `Enumerable` 类型和匿名方法构建查询表达式

鉴于 C# lambda 表达式只是处理匿名方法的简写形式，请考虑在 `QueryStringsWithAnonymousMethods()` 辅助函数中创建的第三个查询表达式：

```csharp
static void QueryStringsWithAnonymousMethods()
{
  Console.WriteLine("***** 使用匿名方法 *****");

  string[] currentVideoGames = {"Morrowind", "Uncharted 2",
    "Fallout 3", "Daxter", "System Shock 2"};

  // 使用匿名方法构建必要的 Func<> 委托。
  Func<string, bool> searchFilter =
      delegate(string game) { return game.Contains(" "); };
  Func<string, string> itemToProcess = delegate(string s) { return s; };

  // 将委托传递给 Enumerable 的方法。
  var subset = currentVideoGames.Where(searchFilter)
      .OrderBy(itemToProcess).Select(itemToProcess);

  // 打印结果。
  foreach (var game in subset)
    Console.WriteLine("Item: {0}", game);
  Console.WriteLine();
}
```

这个查询表达式的迭代版本更加冗长，因为你手动创建了 `Enumerable` 类的 `Where()`、`OrderBy()` 和 `Select()` 方法所使用的 `Func<>` 委托。从好的方面来看，匿名方法语法确实将所有委托处理包含在单个方法定义中。尽管如此，此方法在功能上等同于前面部分中创建的 `QueryStringsWithEnumerableAndLambdas()` 和 `QueryStringsWithOperators()` 方法。

## 使用 `Enumerable` 类型和原始委托构建查询表达式

最后，如果你想使用*真正冗长的方法*构建查询表达式，你可以避免使用 lambda/匿名方法语法，直接为每个 `Func<>` 类型创建委托目标。这是查询表达式的最终迭代版本，在一个名为 `VeryComplexQueryExpression` 的新类类型中建模：

```csharp
class VeryComplexQueryExpression
{
  public static void QueryStringsWithRawDelegates()
  {
    Console.WriteLine("***** 使用原始委托 *****");

    string[] currentVideoGames = {"Morrowind", "Uncharted 2",
      "Fallout 3", "Daxter", "System Shock 2"};

    // 构建必要的 Func<> 委托。
    Func<string, bool> searchFilter = new Func<string, bool>(Filter);
    Func<string, string> itemToProcess = new Func<string,string>(ProcessItem);

    // 将委托传递给 Enumerable 的方法。
    var subset = currentVideoGames
      .Where(searchFilter).OrderBy(itemToProcess).Select(itemToProcess);

    // 打印结果。
    foreach (var game in subset)
      Console.WriteLine("Item: {0}", game);
    Console.WriteLine();
  }

  // 委托目标。
  public static bool Filter(string game) {return game.Contains(" ");}
  public static string ProcessItem(string game) { return game; }
}
```

你可以通过在 `Program` 类的 `Main()` 方法中调用此方法来测试此字符串处理逻辑的迭代版本，如下所示：

```csharp
VeryComplexQueryExpression.QueryStringsWithRawDelegates();
```

如果你现在运行应用程序来测试每种可能的方法，无论采用哪种路径，输出都是相同的，这应该不会太令人惊讶。请记住关于 LINQ 查询表达式在底层如何表示的以下几点：

* 查询表达式是使用各种 C# 查询运算符创建的。

* 查询运算符只是调用由 `System.Linq.Enumerable` 类型定义的扩展方法的简写形式。

* `Enumerable` 的许多方法需要委托（特别是 `Func<>`）作为参数。

* 任何需要委托参数的方法都可以改为传递 lambda 表达式。

* Lambda 表达式只是匿名方法的伪装（这大大提高了可读性）。

* 匿名方法是分配原始委托并手动构建委托目标方法的简写形式。

呼！这可能比你想要了解的底层细节更深一些，但我希望这个讨论能帮助你理解用户友好的 C# 查询运算符在幕后实际做了什么。

![Image](img/image01664.jpeg) `注意` `LinqUsingEnumerable` 项目可以在 `第 12 章` 子目录中找到。

## 总结

LINQ 是一组相关技术，旨在提供一种单一的、对称的方式来与各种形式的数据进行交互。正如本章所解释的，LINQ 可以与任何实现 `IEnumerable<T>` 接口的类型进行交互，包括简单数组以及泛型和非泛型数据集合。

如你所见，使用 LINQ 技术是通过几种 C# 语言特性完成的。例如，鉴于 LINQ 查询表达式可以返回任意数量的结果集，通常使用 `var` 关键字来表示底层数据类型。同样，lambda 表达式、对象初始化语法和匿名类型都可以用来构建功能强大且紧凑的 LINQ 查询。

更重要的是，你已经看到 C# LINQ 查询运算符只是调用 `System.Linq.Enumerable` 类型静态成员的简写形式。如所示，`Enumerable` 的大多数成员操作于 `Func<T>` 委托类型，这些委托可以将字面方法地址、匿名方法或 lambda 表达式作为输入来评估查询。