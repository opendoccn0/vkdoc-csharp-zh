# LINQ to Objects

## 使用 LINQ 查询数组

也许你只想获取包含数字的子项（例如 `System Shock 2`、`Uncharted 2` 和 `Fallout 3`）、具有特定字符数或不包含嵌入空格（例如 `Morrowind` 或 `Daxter`）的子项。虽然你可以使用 `System.Array` 类型的成员并费些力气来完成此类任务，但 LINQ 查询表达式可以极大地简化这一过程。

假设你想从数组中仅获取包含嵌入空格的项，并按字母顺序列出这些项，你可以构建以下 LINQ 查询表达式：

```csharp
static void QueryOverStrings()
{
    // 假设我们有一个字符串数组。
    string[] currentVideoGames = {"Morrowind", "Uncharted 2", "Fallout 3", "Daxter", "System Shock 2"};

    // 构建一个查询表达式，以查找数组中包含嵌入空格的项。
    IEnumerable<string> subset =
        from g in currentVideoGames
        where g.Contains(" ")
        orderby g
        select g;

    // 打印结果。
    foreach (string s in subset)
    {
        Console.WriteLine("Item: {0}", s);
    }
}
```

请注意，此处创建的查询表达式使用了 `from`、`in`、`where`、`orderby` 和 `select` 这些 LINQ 查询运算符。你将在本章后面深入探讨查询表达式语法的细节。不过，即使现在，你也应该能够大致理解这条语句：“给我 `currentVideoGames` 中包含空格的所有项，并按字母顺序排列。”

在这里，每个符合搜索条件的项都被命名为 `g`（就像“game”一样）；但实际上，任何有效的 C# 变量名都可以。

```csharp
IEnumerable<string> subset =
    from game in currentVideoGames
    where game.Contains(" ")
    orderby game
    select game;
```

请注意，返回的序列保存在一个名为 `subset` 的变量中，其类型为实现了泛型 `IEnumerable<T>` 的类型，其中 `T` 是 `System.String` 类型（毕竟，你正在查询一个字符串数组）。获得结果集后，你只需使用标准的 `foreach` 结构打印出每个项。如果你运行应用程序，将看到以下输出：

```
***** Fun with LINQ to Objects *****
Item: Fallout 3
Item: System Shock 2
Item: Uncharted 2
```

## 再次使用扩展方法

前面（以及本章其余部分）使用的 LINQ 语法被称为 LINQ `查询表达式`，这是一种类似于 SQL 但略有不同的格式。还有另一种使用扩展方法的语法，本书中的大多数示例都将使用这种语法。

创建一个名为 `QueryOverStringsWithExtensionMethods()` 的新方法，并输入以下代码：

```csharp
static void QueryOverStringsWithExtensionMethods()
{
    // 假设我们有一个字符串数组。
    string[] currentVideoGames = {"Morrowind", "Uncharted 2", "Fallout 3", "Daxter", "System Shock 2"};

    // 构建一个查询表达式，以查找数组中包含嵌入空格的项。
    IEnumerable<string> subset =
        currentVideoGames.Where(g => g.Contains(" ")).OrderBy(g => g).Select(g => g);

    // 打印结果。
    foreach (string s in subset)
    {
        Console.WriteLine("Item: {0}", s);
    }
}
```

除了加粗的那行代码外，其他所有内容都与之前的方法相同。这里使用的是扩展方法语法。这种语法在每个方法中使用 lambda 表达式来定义操作。例如，`Where()` 方法中的 lambda 定义了条件（值包含空格的位置）。就像在查询表达式语法中一样，lambda 中用于表示被评估值的字母是任意的；我本可以使用 `v` 来表示视频游戏。

虽然结果是相同的（运行此方法会产生与之前使用查询表达式的方法相同的输出），但你很快就会看到结果集的*类型*略有不同。对于大多数（如果不是几乎所有）场景来说，这种差异不会引起任何问题，并且这两种格式可以互换使用。

## 再次不使用 LINQ

可以肯定的是，LINQ 并非强制要求。如果你愿意，完全可以放弃 LINQ，转而使用诸如 `if` 语句和 `for` 循环之类的编程基本元素来获得相同的结果集。下面是一个方法，它产生与 `QueryOverStrings()` 方法相同的结果，但方式要冗长得多：

```csharp
static void QueryOverStringsLongHand()
{
    // 假设我们有一个字符串数组。
    string[] currentVideoGames = {"Morrowind", "Uncharted 2", "Fallout 3", "Daxter", "System Shock 2"};

    string[] gamesWithSpaces = new string[5];

    for (int i = 0; i < currentVideoGames.Length; i++)
    {
        if (currentVideoGames[i].Contains(" "))
        {
            gamesWithSpaces[i] = currentVideoGames[i];
        }
    }

    // 现在对它们进行排序。
    Array.Sort(gamesWithSpaces);

    // 打印结果。
    foreach (string s in gamesWithSpaces)
    {
        if( s != null)
        {
            Console.WriteLine("Item: {0}", s);
        }
    }
    Console.WriteLine();
}
```

虽然我相信你能想到调整前面方法的方法，但事实仍然是，LINQ 查询可用于从根本上简化从源数据中提取新子集的过程。一旦你创建了合适的 LINQ 查询，C# 编译器将替你完成那些繁琐的工作，而无需构建嵌套循环、复杂的 `if/else` 逻辑、临时数据类型等。

## 反射 LINQ 结果集

现在，假设 `Program.cs` 文件定义了一个名为 `ReflectOverQueryResults()` 的额外辅助函数，它将打印 LINQ 结果集的各种详细信息（注意，参数是 `System.Object` 类型，以应对多种类型的结果集）。

```csharp
static void ReflectOverQueryResults(object resultSet, string queryType = "Query Expressions")
{
    Console.WriteLine($"***** Info about your query using {queryType} *****");
    Console.WriteLine("resultSet is of type: {0}", resultSet.GetType().Name);
    Console.WriteLine("resultSet location: {0}", resultSet.GetType().Assembly.GetName().Name);
}
```

将 `QueryOverStrings()` 方法的核心部分更新为以下内容：

```csharp
// 构建一个查询表达式，以查找数组中包含嵌入空格的项。
IEnumerable<string> subset =
    from g in currentVideoGames
    where g.Contains(" ")
    orderby g
    select g;

ReflectOverQueryResults(subset);

// 打印结果。
foreach (string s in subset)
{
    Console.WriteLine("Item: {0}", s);
}
```

# 运行应用程序时的类型观察

当你运行应用程序时，你会看到 `subset` 变量实际上是泛型 `OrderedEnumerable<TElement, TKey>` 类型的一个实例（表示为 `OrderedEnumerable`2`），这是一个驻留在 `System.Linq.dll` 程序集中的内部抽象类型。

```
***** Info about your query using Query Expressions*****
resultSet is of type: OrderedEnumerablè2
resultSet location: System.Linq
```

对 `QueryOverStringsWithExtensionMethods()` 方法进行相同的更改，只是为第二个参数添加 `"Extension Methods"`。

```csharp
// 构建一个查询表达式，以查找数组中包含嵌入空格的项。
IEnumerable<string> subset =
    currentVideoGames
    .Where(g => g.Contains(" "))
    .OrderBy(g => g)
    .Select(g => g);

ReflectOverQueryResults(subset,"Extension Methods");

// 打印结果。
foreach (string s in subset)
{
    Console.WriteLine("Item: {0}", s);
}
```

当你运行应用程序时，你会看到 `subset` 变量是 `SelectIPartitionIterator` 类型的一个实例。如果你从查询中移除 `Select(g=>g)`，你将回到拥有 `OrderedEnumerable<TElement, TKey>` 类型实例的状态。这一切意味着什么？对于大多数开发者来说，意义不大（如果有的话）。它们都派生自 `IEnumerable<T>`，都可以以相同的方式进行迭代，并且都可以从其值创建列表或数组。

```
***** Info about your query using Extension Methods *****
resultSet is of type: SelectIPartitionIterator`2
resultSet location: System.Linq
```

## LINQ 与隐式类型局部变量