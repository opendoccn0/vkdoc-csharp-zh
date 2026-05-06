# 13. LINQ to Objects

无论你使用 .NET Core 平台创建何种类型的应用程序，你的程序在运行时肯定需要访问某种形式的数据。可以肯定的是，数据可以在许多位置找到，包括 XML 文件、关系数据库、内存中的集合以及原始数组。从历史上看，根据所述数据的位置，程序员需要使用不同的、不相关的 API。语言集成查询（LINQ）技术集最初在 .NET 3.5 中引入，它提供了一种简洁、对称且强类型的方式来访问各种数据存储。在本章中，你将通过专注于 LINQ to Objects 来开始对 LINQ 的研究。

在深入探讨 LINQ to Objects 本身之前，本章的第一部分将快速回顾支持 LINQ 的关键 C# 编程结构。在学习本章的过程中，你会发现隐式类型局部变量、对象初始化语法、Lambda 表达式、扩展方法和匿名类型将非常有用（如果不是偶尔必需的话）。

在回顾了这些支持性基础设施之后，本章的其余部分将向你介绍 LINQ 编程模型及其在 .NET 平台中的作用。在这里，你将了解查询运算符和查询表达式的作用，它们允许你定义将查询数据源以产生请求的结果集的语句。在此过程中，你将构建许多 LINQ 示例，这些示例与数组以及各种集合类型（泛型和非泛型）中包含的数据进行交互，并了解代表 LINQ to Objects API 的程序集、命名空间和类型。

**注意**

本章中的信息是本书后续章节和部分的基础，包括并行 LINQ（第 15 章）和 Entity Framework Core（第 22 章和第 23 章）。

## LINQ 特定的编程结构

从高层次来看，LINQ 可以理解为一种强类型查询语言，直接嵌入到 C# 的语法中。使用 LINQ，你可以构建任意数量的表达式，这些表达式的外观和感觉类似于数据库 SQL 查询。然而，LINQ 查询可以应用于任意数量的数据存储，包括与字面意义上的关系数据库完全无关的存储。

**注意**

虽然 LINQ 查询看起来类似于 SQL 查询，但语法*并不*相同。实际上，许多 LINQ 查询看起来与类似的数据库查询格式完全相反！如果你试图将 LINQ 直接映射到 SQL，你肯定会感到沮丧。为了保持头脑清醒，我建议你尽量将 LINQ 查询视为独特的语句，它们只是“碰巧看起来”类似于 SQL。

当 LINQ 在 3.5 版本中首次引入 .NET 平台时，C# 和 VB 语言都扩展了大量新的编程结构，用于支持 LINQ 技术集。具体来说，C# 语言使用了以下核心的 LINQ 中心特性：

- 隐式类型局部变量
- 对象/集合初始化语法
- Lambda 表达式
- 扩展方法
- 匿名类型

这些特性已经在本书的各个章节中详细探讨过。然而，为了顺利开始，让我们依次快速回顾每个特性，以确保我们都处于正确的思维状态。

**注意**

由于以下各节是对本书其他部分所涵盖内容的回顾，因此我没有为此内容包含 C# 代码项目。



### 局部变量的隐式类型化

在第 3 章中，你了解了 C# 的 `var` 关键字。该关键字允许你在不显式指定底层数据类型的情况下定义局部变量。然而，该变量是强类型的，因为编译器会根据初始赋值来确定正确的数据类型。回顾第 3 章中的这个代码示例：

```
static void DeclareImplicitVars()
{
    // 隐式类型化的局部变量。
    var myInt = 0;
    var myBool = true;
    var myString = "Time, marches on...";
    // 打印底层类型。
    Console.WriteLine("myInt is a: {0}", myInt.GetType().Name);
    Console.WriteLine("myBool is a: {0}",
        myBool.GetType().Name);
    Console.WriteLine("myString is a: {0}",
        myString.GetType().Name);
}
```

这个语言特性在使用 LINQ 时很有帮助，并且通常是必需的。正如你将在本章中看到的，许多 LINQ 查询会返回一个数据类型序列，而这些类型直到编译时才能确定。鉴于底层数据类型直到应用程序编译时才知道，你显然无法显式声明一个变量！

### 对象和集合初始化语法

第 5 章探讨了对象初始化语法的作用，它允许你创建一个类或结构体变量，并一次性设置其任意数量的公共属性。最终结果是一种紧凑（但仍然易于阅读）的语法，可用于让你的对象准备好使用。同样，回顾第 9 章，C# 语言允许你使用类似的语法来初始化对象集合。考虑以下代码片段，它使用集合初始化语法来填充一个 `Rectangle` 对象的 `List<T>`，每个对象维护两个 `Point` 对象来表示一个 (x,y) 位置：

```
List myListOfRects = new List
{
    new Rectangle {TopLeft = new Point { X = 10, Y = 10 },
        BottomRight = new Point { X = 200, Y = 200}},
    new Rectangle {TopLeft = new Point { X = 2, Y = 2 },
        BottomRight = new Point { X = 100, Y = 100}},
    new Rectangle {TopLeft = new Point { X = 5, Y = 5 },
        BottomRight = new Point { X = 90, Y = 75}}
};
```

虽然你永远不必使用集合/对象初始化语法，但这样做会使代码库更加紧凑。此外，这种语法与局部变量的隐式类型化结合使用时，允许你声明一个匿名类型，这在创建 LINQ 投影时非常有用。你将在本章后面了解 LINQ 投影。

### Lambda 表达式

C# lambda 运算符 (`=>`) 在第 12 章中已全面探讨。回顾一下，该运算符允许你构建一个 lambda 表达式，当你调用任何需要强类型委托作为参数的方法时，都可以使用它。Lambda 极大地简化了你使用委托的方式，因为它们减少了你需要手动编写的代码量。回顾一下，lambda 表达式可以分解为以下用法：

```
( ArgumentsToProcess ) => { StatementsToProcessThem }
```

在第 12 章中，我向你介绍了如何使用三种不同的方法与泛型 `List<T>` 类的 `FindAll()` 方法进行交互。在使用原始的 `Predicate<T>` 委托和 C# 匿名方法之后，你最终得到了以下（极其简洁的）迭代，它使用了以下 lambda 表达式：

```
static void LambdaExpressionSyntax()
{
    // 创建一个整数列表。
    List list = new List();
    list.AddRange(new int[] { 20, 1, 4, 8, 9, 44 });
    // C# lambda 表达式。
    List evenNumbers = list.FindAll(i => (i % 2) == 0);
    Console.WriteLine("Here are your even numbers:");
    foreach (int evenNumber in evenNumbers)
    {
        Console.Write("{0}\t", evenNumber);
    }
    Console.WriteLine();
}
```

Lambda 在处理 LINQ 的底层对象模型时会很有用。你很快就会发现，C# LINQ 查询运算符仅仅是在名为 `System.Linq.Enumerable` 的类上调用真正方法的简写符号。这些方法通常总是需要委托（特别是 `Func<>` 委托）作为参数，用于处理你的数据以产生正确的结果集。使用 lambda，你可以简化代码并让编译器推断底层委托。

### 扩展方法

C# 扩展方法允许你在不进行子类化的情况下，为现有类添加新功能。同样，扩展方法允许你向密封类和结构体添加新功能，而这些类从一开始就无法被继承。回顾第 11 章，当你编写一个扩展方法时，第一个参数用 `this` 关键字限定，并标记正在被扩展的类型。还要记住，扩展方法必须始终在静态类中定义，因此也必须使用 `static` 关键字声明。这是一个例子：

```
namespace MyExtensions
{
    static class ObjectExtensions
    {
        // 为 System.Object 定义一个扩展方法。
        public static void DisplayDefiningAssembly(
            this object obj)
        {
            Console.WriteLine("{0} lives here:\n\t->{1}\n", obj.GetType().Name,
                Assembly.GetAssembly(obj.GetType()));
        }
    }
}
```

要使用此扩展，应用程序必须导入定义扩展的命名空间（并且可能需要添加对外部程序集的引用）。此时，只需导入定义命名空间并编写代码即可。

```
static void Main(string[] args)
{
    // 由于所有内容都扩展自 System.Object，所有类和结构体
    // 都可以使用此扩展。
    int myInt = 12345678;
    myInt.DisplayDefiningAssembly();
    System.Data.DataSet d = new System.Data.DataSet();
    d.DisplayDefiningAssembly();
    Console.ReadLine();
}
```

当你使用 LINQ 时，很少（如果有的话）需要手动构建自己的扩展方法。然而，当你创建 LINQ 查询表达式时，你实际上会使用许多由微软已经定义的扩展方法。事实上，每个 C# LINQ 查询运算符都是在底层扩展方法上进行手动调用的简写符号，这些扩展方法通常由 `System.Linq.Enumerable` 工具类定义。

### 匿名类型

我想快速回顾的最后一个 C# 语言特性是匿名类型，它在第 11 章中已探讨过。此特性可用于快速建模数据的“形状”，它允许编译器在编译时根据提供的一组名称-值对生成一个新的类定义。回顾一下，这种类型将使用基于值的语义组成，并且 `System.Object` 的每个虚方法都将被相应地重写。要定义一个匿名类型，声明一个隐式类型化的变量，并使用对象初始化语法指定数据的形状。

```
// 创建一个由另一个类型组成的匿名类型。
var purchaseItem = new {
    TimeBought = DateTime.Now,
    ItemBought =
        new {Color = "Red", Make = "Saab", CurrentSpeed = 55},
    Price = 34.000};
```

当你想要动态投影新形式的数据时，LINQ 会频繁使用匿名类型。例如，假设你有一个 `Person` 对象的集合，并且想要使用 LINQ 来获取每个人的年龄和社会安全号码信息。使用 LINQ 投影，你可以让编译器生成一个包含你所需信息的新匿名类型。



## 理解 LINQ 的作用

以上快速回顾了使 LINQ 得以发挥魔力的 C# 语言特性。但首先，为什么要有 LINQ 呢？作为软件开发人员，我们很难否认，绝大多数编程时间都花在了获取和处理数据上。说到“数据”，我们很容易立刻联想到关系数据库中的信息。然而，另一个常见的数据来源是 XML 文档或纯文本文件。

除了这两个常见的数据存储位置，数据还存在于许多其他地方。例如，假设你有一个包含 300 个整数的数组或泛型 `List<T>` 类型，并且想要获取满足特定条件的子集（例如，容器中仅奇数或偶数成员、仅质数、仅大于 50 的不重复数字）。或者，你可能正在使用反射 API，并且需要仅获取 `Type` 数组中派生自特定父类的每个类的元数据描述。确实，数据*无处不在*。

在 .NET 3.5 之前，与特定类型的数据交互需要程序员使用非常多样化的 API。例如，考虑表 13-1，该表说明了用于访问各种类型数据的几种常见 API（我相信你还能想到许多其他示例）。

**表 13-1.** 处理各种类型数据的方式

| 你想要的数据 | 如何获取 |
| --- | --- |
| 关系数据 | `System.Data.dll`、`System.Data.SqlClient.dll` 等 |
| XML 文档数据 | `System.Xml.dll` |
| 元数据表 | `System.Reflection` 命名空间 |
| 对象集合 | `System.Array` 和 `System.Collections`/`System.Collections.Generic` 命名空间 |

当然，这些数据处理方法本身并没有错。事实上，你完全可以（并且将会）直接使用 ADO.NET、XML 命名空间、反射服务和各种集合类型。但基本问题是，这些 API 各自为政，集成度很低。诚然，可以（例如）将 ADO.NET 的 `DataSet` 保存为 XML，然后通过 `System.Xml` 命名空间进行处理，但数据处理仍然相当不对称。

LINQ API 旨在提供一种一致、对称的方式，让程序员能够获取和处理广义上的“数据”。使用 LINQ，你可以直接在 C# 编程语言中创建称为*查询表达式*的结构。这些查询表达式基于众多查询运算符，这些运算符被特意设计成看起来和感觉上类似于（但不完全相同）SQL 表达式。

然而，关键在于，查询表达式可用于与多种类型的数据交互——甚至包括与关系数据库完全无关的数据。严格来说，“LINQ”是描述这种整体数据访问方法的术语。但是，根据你应用 LINQ 查询的位置，你会遇到各种术语，例如：

*   *LINQ to Objects*：此术语指将 LINQ 查询应用于数组和集合的行为。
*   *LINQ to XML*：此术语指使用 LINQ 处理和查询 XML 文档的行为。
*   *LINQ to Entities*：LINQ 的这一方面允许你在 ADO.NET Entity Framework (EF) Core API 中使用 LINQ 查询。
*   *并行 LINQ（又称 PLINQ）*：这允许对 LINQ 查询返回的数据进行并行处理。

如今，LINQ 是 .NET Core 基类库、托管语言以及 Visual Studio 本身不可或缺的一部分。

### LINQ 表达式是强类型的

还需要指出的是，LINQ 查询表达式（不同于传统的 SQL 语句）是*强类型*的。因此，C# 编译器会确保你的表达式在语法上是正确且结构良好的。像 Visual Studio 这样的工具可以利用元数据来实现 IntelliSense、自动完成等有用的功能。

## 核心 LINQ 程序集

当你选择针对 .NET 3.5 或更高版本（包括 .NET Core 和 .NET Standard）进行编译时，每个项目模板都会自动引用关键的 LINQ 程序集。在本书的剩余部分，你还会遇到其他 LINQ 库。

要使用 LINQ to Objects，你必须确保每个包含 LINQ 查询的 C# 代码文件都导入了 `System.Linq` 命名空间。如果不这样做，你会遇到许多问题。因此，请确保在每个使用 LINQ 的代码文件中都包含以下 `using` 语句：

```
using System.Linq;
```

## 将 LINQ 查询应用于基本数组

为了开始研究 LINQ to Objects，让我们构建一个应用程序，将 LINQ 查询应用于各种数组对象。创建一个名为 `LinqOverArray` 的控制台应用程序项目，并在 `Program` 类中定义一个名为 `QueryOverStrings()` 的静态辅助方法。在此方法中，创建一个包含大约六个你喜欢的项目的 `string` 数组（这里，我列出了我游戏库中的一批视频游戏）。确保至少有两个条目包含数值，以及一些包含嵌入空格的条目。

```
static void QueryOverStrings()
{
    // 假设我们有一个字符串数组。
    string[] currentVideoGames = {"Morrowind", "Uncharted 2", "Fallout 3", "Daxter", "System Shock 2"};
}
```

现在，更新 `Main()` 以调用 `QueryOverStrings()`。

```
static void Main(string[] args)
{
    Console.WriteLine("***** 使用 LINQ to Objects 的乐趣 *****\n");
    QueryOverStrings();
    Console.ReadLine();
}
```

当你拥有任何数据数组时，通常需要根据给定要求提取一个子集。也许你想只获取包含数字的子项（例如，System Shock 2、Uncharted 2 和 Fallout 3）、字符数多于或少于某个数量的子项，或者不包含嵌入空格的子项（例如，Morrowind 或 Daxter）。虽然你当然可以使用 `System.Array` 类型的成员并费些力气来完成这些任务，但 LINQ 查询表达式可以大大简化这个过程。

假设你想从数组中只获取包含嵌入空格的项，并且希望这些项按字母顺序列出，你可以构建以下 LINQ 查询表达式：

```
static void QueryOverStrings()
{
    // 假设我们有一个字符串数组。
    string[] currentVideoGames = {"Morrowind", "Uncharted 2", "Fallout 3", "Daxter", "System Shock 2"};

    // 构建一个查询表达式来查找数组中包含嵌入空格的项。
    IEnumerable<string> subset =
        from g in currentVideoGames
        where g.Contains(" ")
        orderby g
        select g;

    // 打印结果。
    foreach (string s in subset)
    {
        Console.WriteLine("项目: {0}", s);
    }
}
```

请注意，这里创建的查询表达式使用了 `from`、`in`、`where`、`orderby` 和 `select` LINQ 查询运算符。你将在本章后面深入探讨查询表达式的语法细节。但即使现在，你也应该能够大致理解这条语句：“给我 `currentVideoGames` 中包含空格的项，并按字母顺序排列。”

这里，每个匹配搜索条件的项都被命名为 `g`（就像“game”一样）；不过，任何有效的 C# 变量名都可以。

```
IEnumerable<string> subset =
    from game in currentVideoGames
    where game.Contains(" ")
    orderby game
    select game;
```

请注意，返回的序列保存在一个名为 `subset` 的变量中，其类型是实现了 `IEnumerable<T>` 泛型版本的类型，其中 `T` 是 `System.String` 类型（毕竟，你正在查询一个 `string` 数组）。获得结果集后，你只需使用标准的 `foreach` 结构打印出每个项。如果运行你的应用程序，你将看到以下输出：

```
***** 使用 LINQ to Objects 的乐趣 *****
项目: Fallout 3
项目: System Shock 2
项目: Uncharted 2
```



### 再次使用扩展方法

前面（以及本章其余部分）使用的 LINQ 语法被称为 LINQ *查询表达式*，这是一种类似于 SQL 但又（有点烦人地）不同的格式。还有另一种使用扩展方法的语法。大多数 LINQ 语句都可以使用这两种格式中的任何一种来编写；然而，一些更复杂的查询将需要使用查询表达式。

创建一个名为 `QueryOverStringsWithExtensionMethods()` 的新方法，并输入以下代码：

```
static void QueryOverStringsWithExtensionMethods()
{
    // 假设我们有一个字符串数组。
    string[] currentVideoGames = {"Morrowind", "Uncharted 2", "Fallout 3", "Daxter", "System Shock 2"};
    // 构建一个查询表达式来查找数组中包含空格的项。
    IEnumerable subset =
        currentVideoGames.Where(g => g.Contains(" ")).OrderBy(g => g).Select(g => g);
    // 打印结果。
    foreach (string s in subset)
    {
        Console.WriteLine("Item: {0}", s);
    }
}
```

除了加粗的那一行之外，其他所有内容都与之前的方法相同。这里使用的是扩展方法语法。这种语法在每个方法中使用 lambda 表达式来定义操作。例如，`Where()` 方法中的 lambda 定义了条件（值包含空格的位置）。就像在查询表达式语法中一样，用于表示 lambda 中被评估值的字母是随机的；我本可以使用 `v` 来表示视频游戏。

虽然结果是相同的（运行此方法会产生与之前使用查询表达式的方法相同的输出），但你很快就会看到结果集的*类型*略有不同。对于大多数（如果不是几乎所有）场景来说，这种差异不会引起任何问题，并且这两种格式可以互换使用。

### 再次使用，不使用 LINQ

可以肯定的是，LINQ 从来都不是强制性的。如果你愿意，完全可以完全放弃 LINQ，转而使用诸如 `if` 语句和 `for` 循环之类的编程原语来获得相同的结果集。下面是一个方法，它产生与 `QueryOverStrings()` 方法相同的结果，但方式要冗长得多：

```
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

虽然我相信你能想到调整前面方法的方法，但事实仍然是，LINQ 查询可用于极大地简化从源数据中提取新子集的过程。一旦你创建了一个合适的 LINQ 查询，C# 编译器就会替你完成那些繁琐的工作，而无需构建嵌套循环、复杂的 `if`/`else` 逻辑、临时数据类型等等。

### 反射 LINQ 结果集

现在，假设 `Program` 类定义了一个名为 `ReflectOverQueryResults()` 的额外辅助函数，它将打印出 LINQ 结果集的各种详细信息（注意参数是 `System.Object`，以容纳多种类型的结果集）。

```
static void ReflectOverQueryResults(object resultSet, string queryType = "Query Expressions")
{
    Console.WriteLine($"***** 关于使用 {queryType} 的查询信息 *****");
    Console.WriteLine("resultSet 的类型是: {0}", resultSet.GetType().Name);
    Console.WriteLine("resultSet 的位置: {0}", resultSet.GetType().Assembly.GetName().Name);
}
```

将 `QueryOverStrings()` 方法的核心更新为以下内容：

```
// 构建一个查询表达式来查找数组中包含空格的项。
IEnumerable subset =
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

当你运行应用程序时，你会看到 `subset` 变量实际上是泛型 `OrderedEnumerable<TElement, TKey>` 类型的一个实例（表示为 ``OrderedEnumerable`2``），这是一个驻留在 `System.Linq.dll` 程序集中的内部抽象类型。

```
***** 关于使用 Query Expressions 的查询信息 *****
resultSet 的类型是: OrderedEnumerable`2
resultSet 的位置: System.Linq
```

对 `QueryOverStringsWithExtensionMethods()` 方法进行相同的更改，只是为第二个参数添加 `"Extension Methods"`。

```
// 构建一个查询表达式来查找数组中包含空格的项。
IEnumerable subset =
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

当你运行应用程序时，你会看到 `subset` 变量是 `SelectIPartitionIterator` 类型的一个实例。如果你从查询中移除 `Select(g=>g)`，你将回到拥有 `OrderedEnumerable<TElement, TKey>` 类型的实例。这一切意味着什么？对于绝大多数开发者来说，意义不大（如果有的话）。它们都派生自 `IEnumerable<T>`，都可以以相同的方式进行迭代，并且都可以从它们的值创建列表或数组。

```
***** 关于使用 Extension Methods 的查询信息 *****
resultSet 的类型是: SelectIPartitionIterator`2
resultSet 的位置: System.Linq
```



### LINQ 与隐式类型局部变量

虽然当前的示例程序相对容易确定结果集可以捕获为 `string` 对象的枚举（例如 `IEnumerable<string>`），但我猜想，`subset` 实际上属于 `OrderedEnumerable<TElement, TKey>` 类型这一点并*不*明显。

鉴于 LINQ 结果集可以使用各种以 LINQ 为中心的命名空间中的多种类型来表示，要定义合适的类型来保存结果集会非常繁琐，因为在许多情况下，底层类型可能并不明显，甚至无法直接从你的代码库中访问（而且你会看到，在某些情况下，该类型是在编译时生成的）。

为了进一步强调这一点，请考虑在 `Program` 类中定义的以下附加辅助方法（我假设你将从 `Main()` 方法中调用它）：

```
static void QueryOverInts()
{
int[] numbers = {10, 20, 30, 40, 1, 2, 3, 8};
// 仅打印小于 10 的项。
IEnumerable subset = from i in numbers where i < 10 select i;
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
resultSet 的类型为：WhereArrayIterator`1
resultSet 的位置：System.Linq
```

鉴于 LINQ 查询的确切底层类型显然并不明显，这些最初的示例将查询结果表示为 `IEnumerable<T>` 变量，其中 `T` 是返回序列中数据的类型（`string`、`int` 等）。然而，这仍然相当繁琐。雪上加霜的是，由于 `IEnumerable<T>` 扩展了非泛型的 `IEnumerable` 接口，因此也可以像下面这样捕获 LINQ 查询的结果：

```
System.Collections.IEnumerable subset =
from i in numbers
where i < 10
select i;
```

值得庆幸的是，在使用 LINQ 查询时，隐式类型大大简化了问题。

```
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

作为经验法则，在捕获 LINQ 查询的结果时，你应始终使用隐式类型。但请记住，（在绝大多数情况下）*真正*的返回值是实现泛型 `IEnumerable<T>` 接口的类型。

底层具体是什么类型（`OrderedEnumerable<TElement, TKey>`、`WhereArrayIterator<T>` 等）并不重要，也无需去发现。如前面的代码示例所示，你可以简单地在 `foreach` 结构中使用 `var` 关键字来遍历获取的数据。

### LINQ 与扩展方法

虽然当前示例没有让你直接编写任何扩展方法，但实际上你正在后台无缝地使用它们。LINQ 查询表达式可用于遍历实现泛型 `IEnumerable<T>` 接口的数据容器。然而，`System.Array` 类类型（用于表示字符串数组和整数数组）并*没有*实现这个约定。

```
// System.Array 类型似乎没有实现
// 查询表达式所需的正确基础结构！
public abstract class Array : ICloneable, IList,
IStructuralComparable, IStructuralEquatable
{
...
}
```

虽然 `System.Array` 没有直接实现 `IEnumerable<T>` 接口，但它通过静态的 `System.Linq.Enumerable` 类类型间接获得了该类型所需的功能（以及许多其他以 LINQ 为中心的成员）。

这个工具类定义了许多泛型扩展方法（例如 `Aggregate<T>()`、`First<T>()`、`Max<T>()` 等），`System.Array`（以及其他类型）在后台获得了这些方法。因此，如果你对 `currentVideoGames` 局部变量应用点运算符，你会发现许多在 `System.Array` 的正式定义中*没有*的成员。

### 延迟执行的作用

关于 LINQ 查询表达式的另一个重要点是，它们实际上直到你遍历序列时才会被求值。正式地说，这被称为*延迟执行*。这种方法的好处是，你可以对同一个容器多次应用相同的 LINQ 查询，并确信你获得的是最新、最准确的结果。请考虑对 `QueryOverInts()` 方法进行以下更新：

```
static void QueryOverInts()
{
int[] numbers = { 10, 20, 30, 40, 1, 2, 3, 8 };
// 获取小于十的数字。
var subset = from i in numbers where i < 10 select i;
// LINQ 语句在此处求值！
foreach (var i in subset)
{
Console.WriteLine("{0} < 10", i);
}
Console.WriteLine();
// 更改数组中的一些数据。
numbers[0] = 4;
// 再次求值！
foreach (var j in subset)
{
Console.WriteLine("{0} < 10", j);
}
Console.WriteLine();
ReflectOverQueryResults(subset);
}
```

如果你再次执行该程序，你将看到以下输出。请注意，第二次遍历请求的序列时，你会发现多了一个成员，因为你将数组中的第一个项设置为了小于十的值。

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

Visual Studio 的一个有用之处在于，如果你在 LINQ 查询求值之前设置断点，你可以在调试会话期间查看其内容。只需将鼠标光标悬停在 LINQ 结果集变量上（图 13-1 中的 `subset`）。当你这样做时，你将获得通过展开“结果视图”选项来在该时刻求值查询的选项。

![../images/340876_9_En_13_Chapter/340876_9_En_13_Fig1_HTML.jpg](img/340876_9_En_13_Fig1_HTML.jpg)

图 13-1. 调试 LINQ 表达式

### 立即执行的作用

当你需要在 `foreach` 逻辑之外对 LINQ 表达式求值时，你可以调用由 `Enumerable` 类型定义的任意数量的扩展方法，例如 `ToArray<T>()`、`ToDictionary<TSource,TKey>()` 和 `ToList<T>()`。这些方法将导致 LINQ 查询在你调用它们的精确时刻执行，以获取数据的快照。完成此操作后，数据的快照可以独立地进行操作。

```
static void ImmediateExecution()
{
int[] numbers = { 10, 20, 30, 40, 1, 2, 3, 8 };
// 立即获取数据为 int[]。
int[] subsetAsIntArray =
(from i in numbers where i < 10 select i).ToArray();
// 立即获取数据为 List<int>。
List<int> subsetAsListOfInts =
(from i in numbers where i < 10 select i).ToList();
}
```

请注意，整个 LINQ 表达式被包裹在括号中，以将其转换为正确的底层类型（无论它是什么），以便调用 `Enumerable` 的扩展方法。

另外，回顾第 10 章，当 C# 编译器能够明确确定泛型的类型参数时，你不需要指定类型参数。因此，你也可以像下面这样调用 `ToArray<T>()`（或 `ToList<T>()`）：

```
int[] subsetAsIntArray =
(from i in numbers where i < 10 select i).ToArray();
```

当你需要将 LINQ 查询的结果返回给外部调用者时，立即执行的有用性是显而易见的。而且，幸运的是，这恰好是本章的下一个主题。



## 返回 LINQ 查询的结果

可以在类（或结构体）中定义一个字段，其值为 LINQ 查询的结果。然而，要做到这一点，你不能使用隐式类型（因为 `var` 关键字不能用于字段），并且 LINQ 查询的目标不能是实例级别的数据；因此，它必须是静态的。鉴于这些限制，你很少需要编写像下面这样的代码：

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

通常情况下，LINQ 查询是在方法或属性的作用域内定义的。此外，为了简化编程，用于保存结果集的变量将使用 `var` 关键字存储为隐式类型的局部变量。现在，回顾第 3 章，隐式类型变量不能用于定义类或结构体的参数、返回值或字段。

基于这一点，你可能想知道究竟如何将查询结果返回给外部调用者。答案是：视情况而定。如果你有一个由强类型数据组成的结果集，例如字符串数组或 `Car` 对象的 `List<T>`，你可以放弃使用 `var` 关键字，而使用合适的 `IEnumerable<T>` 或 `IEnumerable` 类型（再次说明，因为 `IEnumerable<T>` 扩展了 `IEnumerable`）。考虑以下新建控制台应用程序 `LinqRetValues` 中的示例：

```
using System.Collections.Generic;
using System.Linq;

class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** LINQ 返回值 *****\n");
        IEnumerable<string> subset = GetStringSubset();
        foreach (string item in subset)
        {
            Console.WriteLine(item);
        }
        Console.ReadLine();
    }

    static IEnumerable<string> GetStringSubset()
    {
        string[] colors = {"Light Red", "Green", "Yellow", "Dark Red", "Red", "Purple"};

        // 注意 subset 是一个与 IEnumerable<string> 兼容的对象。
        IEnumerable<string> theRedColors = from c in colors where c.Contains("Red") select c;
        return theRedColors;
    }
}
```

结果符合预期。

```
Light Red
Dark Red
Red
```

### 通过即时执行返回 LINQ 结果

这个示例之所以能按预期工作，仅仅是因为 `GetStringSubset()` 的返回值以及该方法内的 LINQ 查询都是强类型的。如果你使用 `var` 关键字来定义 `subset` 变量，那么*只有*当方法原型仍然声明返回 `IEnumerable<string>` 时（并且隐式类型的局部变量实际上与指定的返回类型兼容），才允许返回该值。

由于操作 `IEnumerable<T>` 有点不方便，你可以利用即时执行。例如，你可以不返回 `IEnumerable<string>`，而是直接返回一个 `string[]`，前提是你将序列转换为强类型数组。考虑 `Program` 类中这个新方法，它正是这样做的：

```
static string[] GetStringSubsetAsArray()
{
    string[] colors = {"Light Red", "Green", "Yellow", "Dark Red", "Red", "Purple"};
    var theRedColors = from c in colors where c.Contains("Red") select c;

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

除了从简单的数据数组中提取结果之外，LINQ 查询表达式还可以操作 `System.Collections.Generic` 命名空间中的成员（例如 `List<T>` 类型）内的数据。创建一个名为 `LinqOverCollections` 的新控制台应用程序项目，并定义一个基本的 `Car` 类，该类维护当前速度、颜色、品牌和昵称，如下代码所示：

```
class Car
{
    public string PetName {get; set;} = "";
    public string Color {get; set;} = "";
    public int Speed {get; set;}
    public string Make {get; set;} = "";
}
```

现在，在你的 `Main()` 方法中，定义一个类型为 `Car` 的局部 `List<T>` 变量，并使用对象初始化语法用几个新的 `Car` 对象填充该列表。

```
using System.Collections.Generic;
using System.Linq;

static void Main(string[] args)
{
    Console.WriteLine("***** 泛型集合上的 LINQ *****\n");

    // 创建一个 Car 对象的 List。
    List<Car> myCars = new List<Car>() {
        new Car{ PetName = "Henry", Color = "Silver", Speed = 100, Make = "BMW"},
        new Car{ PetName = "Daisy", Color = "Tan", Speed = 90, Make = "BMW"},
        new Car{ PetName = "Mary", Color = "Black", Speed = 55, Make = "VW"},
        new Car{ PetName = "Clunker", Color = "Rust", Speed = 5, Make = "Yugo"},
        new Car{ PetName = "Melvin", Color = "White", Speed = 43, Make = "Ford"}
    };

    Console.ReadLine();
}
```

### 访问包含的子对象

将 LINQ 查询应用于泛型容器与应用于简单数组没有区别，因为 LINQ to Objects 可用于任何实现 `IEnumerable<T>` 的类型。这次，你的目标是构建一个查询表达式，仅从 `myCars` 列表中选择速度大于 55 的 `Car` 对象。

获取子集后，你将通过调用 `PetName` 属性打印出每个 `Car` 对象的名称。假设你有以下辅助方法（接受一个 `List<Car>` 参数），该方法从 `Main()` 内部调用：

```
static void GetFastCars(List<Car> myCars)
{
    // 在 List 中查找所有 Speed 大于 55 的 Car 对象。
    var fastCars = from c in myCars where c.Speed > 55 select c;

    foreach (var car in fastCars)
    {
        Console.WriteLine("{0} 开得太快了！", car.PetName);
    }
}
```

请注意，你的查询表达式仅从 `List<T>` 中抓取 `Speed` 属性大于 55 的那些项。如果你运行该应用程序，你会发现 `Henry` 和 `Daisy` 是唯一符合搜索条件的两个项。

如果你想构建一个更复杂的查询，你可能只想查找 `Speed` 值大于 90 的宝马车。为此，只需使用 C# 的 `&&` 运算符构建一个复合布尔语句即可。

```
static void GetFastBMWs(List<Car> myCars)
{
    // 查找速度快的宝马车！
    var fastCars = from c in myCars where c.Speed > 90 && c.Make == "BMW" select c;

    foreach (var car in fastCars)
    {
        Console.WriteLine("{0} 开得太快了！", car.PetName);
    }
}
```

在这种情况下，打印出来的唯一昵称是 `Henry`。



### 将 LINQ 查询应用于非泛型集合

回想一下，LINQ 的查询运算符被设计为可与任何实现 `IEnumerable<T>` 的类型（直接或通过扩展方法）一起使用。鉴于 `System.Array` 已经配备了这些必要的基础设施，你可能会惊讶于 `System.Collections` 中的旧式（非泛型）容器却没有。幸运的是，我们仍然可以使用泛型 `Enumerable.OfType<T>()` 扩展方法来迭代非泛型集合中包含的数据。

当从非泛型集合对象（例如 `ArrayList`）调用 `OfType<T>()` 时，只需指定容器中项的类型，即可提取出一个兼容的 `IEnumerable<T>` 对象。在代码中，你可以使用隐式类型变量来存储这个数据点。

考虑以下新方法，它用一组 `Car` 对象填充一个 `ArrayList`（请确保在你的 `Program.cs` 文件中导入了 `System.Collections` 命名空间）：

```
static void LINQOverArrayList()
{
    Console.WriteLine("***** LINQ over ArrayList *****");
    // 这是一个非泛型的汽车集合。
    ArrayList myCars = new ArrayList() {
        new Car{ PetName = "Henry", Color = "Silver", Speed = 100, Make = "BMW"},
        new Car{ PetName = "Daisy", Color = "Tan", Speed = 90, Make = "BMW"},
        new Car{ PetName = "Mary", Color = "Black", Speed = 55, Make = "VW"},
        new Car{ PetName = "Clunker", Color = "Rust", Speed = 5, Make = "Yugo"},
        new Car{ PetName = "Melvin", Color = "White", Speed = 43, Make = "Ford"}
    };
    // 将 ArrayList 转换为 IEnumerable 兼容类型。
    var myCarsEnum = myCars.OfType<Car>();
    // 创建一个针对兼容类型的查询表达式。
    var fastCars = from c in myCarsEnum where c.Speed > 55 select c;
    foreach (var car in fastCars)
    {
        Console.WriteLine("{0} is going too fast!", car.PetName);
    }
}
```

与之前的示例类似，当从 `Main()` 调用此方法时，根据 LINQ 查询的格式，它将仅显示名称 `Henry` 和 `Daisy`。

### 使用 `OfType<T>()` 过滤数据

如你所知，非泛型类型能够包含任意项的组合，因为这些容器的成员（再次强调，例如 `ArrayList`）被原型化为接收 `System.Object`。例如，假设一个 `ArrayList` 包含各种项，其中只有一部分是数值。如果你想获取仅包含数值数据的子集，可以使用 `OfType<T>()` 来实现，因为它在迭代过程中会过滤掉类型与指定类型不同的每个元素。

```
static void OfTypeAsFilter()
{
    // 从 ArrayList 中提取整数。
    ArrayList myStuff = new ArrayList();
    myStuff.AddRange(new object[] { 10, 400, 8, false, new Car(), "string data" });
    var myInts = myStuff.OfType<int>();
    // 打印出 10, 400 和 8。
    foreach (int i in myInts)
    {
        Console.WriteLine("Int value: {0}", i);
    }
}
```

至此，你已经有机会将 LINQ 查询应用于数组、泛型集合和非泛型集合。这些容器既包含了 C# 原始类型（整数、字符串数据），也包含了自定义类。接下来的任务是学习更多额外的 LINQ 运算符，这些运算符可用于构建更复杂、更有用的查询。

## 探究 C# LINQ 查询运算符

C# 内置了许多查询运算符。表 13-2 记录了一些更常用的查询运算符。除了表 13-2 中列出的部分运算符外，`System.Linq.Enumerable` 类还提供了一组方法，这些方法没有直接的 C# 查询运算符简写形式，而是作为扩展方法公开。可以调用这些泛型方法以各种方式转换结果集（`Reverse<>()`、`ToArray<>()`、`ToList<>()` 等）。有些用于从结果集中提取单个元素，有些执行各种集合操作（`Distinct<>()`、`Union<>()`、`Intersect<>()` 等），还有一些用于聚合结果（`Count<>()`、`Sum<>()`、`Min<>()`、`Max<>()` 等）。

**表 13-2.** 常用 LINQ 查询运算符

| 查询运算符 | 含义 |
| --- | --- |
| `from`, `in` | 用于定义任何 LINQ 表达式的主干，允许你从合适的容器中提取数据子集。 |
| `Where` | 用于定义从容器中提取哪些项的约束条件。 |
| `Select` | 用于从容器中选择一个序列。 |
| `join`, `on`, `equals`, `into` | 基于指定的键执行联接。请记住，这些“联接”不必与关系数据库中的数据有任何关系。 |
| `orderby`, `ascending`, `descending` | 允许结果子集按升序或降序排序。 |
| `groupby` | 生成一个子集，其中的数据按指定值分组。 |

为了开始深入研究更复杂的 LINQ 查询，创建一个名为 `FunWithLinqExpressions` 的新控制台应用程序项目。接下来，你需要定义一个包含一些示例数据的数组或集合。对于此项目，你将创建一个 `ProductInfo` 对象数组，定义如下代码所示：

```
class ProductInfo
{
    public string Name {get; set;} = "";
    public string Description {get; set;} = "";
    public int NumberInStock {get; set;} = 0;
    public override string ToString()
    => $"Name={Name}, Description={Description}, Number in Stock={NumberInStock}";
}
```

现在，在你的 `Main()` 方法中用一批 `ProductInfo` 对象填充一个数组。

```
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with Query Expressions *****\n");
    // 此数组将是我们测试的基础...
    ProductInfo[] itemsInStock = new[] {
        new ProductInfo{ Name = "Mac's Coffee", Description = "Coffee with TEETH", NumberInStock = 24},
        new ProductInfo{ Name = "Milk Maid Milk", Description = "Milk cow's love", NumberInStock = 100},
        new ProductInfo{ Name = "Pure Silk Tofu", Description = "Bland as Possible", NumberInStock = 120},
        new ProductInfo{ Name = "Crunchy Pops", Description = "Cheezy, peppery goodness", NumberInStock = 2},
        new ProductInfo{ Name = "RipOff Water", Description = "From the tap to your wallet", NumberInStock = 100},
        new ProductInfo{ Name = "Classic Valpo Pizza", Description = "Everyone loves pizza!",  NumberInStock = 73}
    };
    // 我们将在此处调用各种方法！
    Console.ReadLine();
}
```

### 基本选择语法

由于 LINQ 查询表达式的语法正确性是在编译时验证的，你需要记住这些运算符的顺序至关重要。简单来说，每个 LINQ 查询表达式都是使用 `from`、`in` 和 `select` 运算符构建的。以下是需要遵循的通用模板：

```
var result =
    from matchingItem in container
    select matchingItem;
```

`from` 运算符后面的项代表符合 LINQ 查询条件的项，你可以随意命名。`in` 运算符后面的项代表要搜索的数据容器（数组、集合、XML 文档等）。

这是一个简单的查询，仅选择容器中的每一项（行为类似于数据库中的 `Select *` SQL 语句）。请考虑以下代码：

```
static void SelectEverything(ProductInfo[] products)
{
    // 获取所有内容！
    Console.WriteLine("All product details:");
    var allProducts = from p in products select p;
    foreach (var prod in allProducts)
    {
        Console.WriteLine(prod.ToString());
    }
}
```

说实话，这个查询表达式并不是特别有用，因为你的子集与传入参数中的数据完全相同。如果你愿意，可以使用以下选择语法仅提取每辆车的 `Name` 值：

```
static void ListProductNames(ProductInfo[] products)
{
    // 现在只获取产品的名称。
    Console.WriteLine("Only product names:");
    var names = from p in products select p.Name;
    foreach (var n in names)
    {
        Console.WriteLine("Name: {0}", n);
    }
}
```



### 获取数据子集

要从容器中获取特定子集，可以使用 `where` 运算符。此时，通用模板变为以下代码：

```
var result =
from item
in container
where BooleanExpression
select item;
```

请注意，`where` 运算符需要一个解析为布尔值的表达式。例如，要从 `ProductInfo[]` 参数中仅提取库存量超过 25 件的商品，可以编写以下代码：

```
static void GetOverstock(ProductInfo[] products)
{
Console.WriteLine("库存过剩的商品！");
// 仅获取库存量超过 25 件的商品。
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

如本章前面所示，在构建 `where` 子句时，可以使用任何有效的 C# 运算符来构建复杂表达式。例如，回顾一下这个查询，它只提取时速至少 100 英里的宝马车：

```
// 获取时速至少 100 英里的宝马车。
var onlyFastBMWs =
from c
in myCars
where c.Make == "BMW" && c.Speed >= 100
select c;
```

### 投影新数据类型

还可以从现有数据源投影出新的数据形式。假设您想要接收传入的 `ProductInfo[]` 参数，并获取一个仅包含每个商品名称和描述的结果集。为此，您可以定义一个动态生成新匿名类型的 `select` 语句。

```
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

请始终记住，当您使用包含投影的 LINQ 查询时，无法知道底层数据类型，因为这将在编译时确定。在这些情况下，`var` 关键字是强制性的。同样，请记住，您不能创建具有隐式类型返回值的方法。因此，以下方法将无法编译：

```
static var GetProjectedSubset(ProductInfo[] products)
{
var nameDesc =
from p in products select new { p.Name, p.Description };
return nameDesc; // 不行！
}
```

当您需要将投影数据返回给调用者时，一种方法是使用 `ToArray()` 扩展方法将查询结果转换为 `System.Array` 对象。因此，如果您将查询表达式更新如下：

```
// 返回值现在是一个 Array。
static Array GetProjectedSubset(ProductInfo[] products)
{
var nameDesc =
from p in products select new { p.Name, p.Description };
// 将匿名对象集合映射到 Array 对象。
return nameDesc.ToArray();
}
```

您可以从 `Main()` 中调用并处理数据，如下所示：

```
Array objs = GetProjectedSubset(itemsInStock);
foreach (object o in objs)
{
Console.WriteLine(o); // 在每个匿名对象上调用 ToString()。
}
```

请注意，您必须使用字面意义上的 `System.Array` 对象，而不能使用 C# 数组声明语法，因为您操作的是编译器生成的匿名类，所以不知道底层类型！另外请注意，您没有为泛型 `ToArray<T>()` 方法指定类型参数，因为同样，直到编译时您才知道底层数据类型，这对于您的目的来说已经太晚了。

明显的问题是，您失去了任何强类型特性，因为 `Array` 对象中的每个项都被假定为 `Object` 类型。然而，当您需要返回一个 LINQ 结果集，该结果集是对匿名类型进行投影操作的结果时，必须将数据转换为 `Array` 类型（或通过 `Enumerable` 类型的其他成员转换为其他合适的容器）。

### 投影到不同数据类型

除了投影到匿名类型，您还可以将 LINQ 查询的结果投影到另一个具体类型。这允许静态类型化，并使用 `IEnumerable<T>` 作为结果集。首先，创建一个 `ProductInfo` 类的精简版本：

```
class ProductInfoSmall
{
public string Name {get; set;} = "";
public string Description {get; set;} = "";
public override string ToString()
=> $"Name={Name}, Description={Description}";
}
```

接下来的更改是将查询结果投影到 `ProductInfoSmall` 对象的集合中，而不是匿名类型。将以下方法添加到您的类中：

```
static void GetNamesAndDescriptionsTyped(
ProductInfo[] products)
{
Console.WriteLine("名称和描述：");
IEnumerable nameDesc =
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

使用 LINQ 投影，您有多种选择，具体使用哪种方法（匿名对象或强类型对象）完全取决于您的业务需求。

### 使用 Enumerable 获取计数

当您投影新的数据批次时，可能需要准确了解序列中返回了多少项。任何时候需要确定 LINQ 查询表达式返回的项目数，只需使用 `Enumerable` 类的 `Count()` 扩展方法即可。例如，以下方法将查找本地数组中所有长度超过六个字符的 `string` 对象：

```
static void GetCountFromQuery()
{
string[] currentVideoGames = {"Morrowind", "Uncharted 2", "Fallout 3", "Daxter", "System Shock 2"};
// 从查询中获取计数。
int numb =  (from g in currentVideoGames where g.Length > 6 select g).Count();
// 打印项目数量。
Console.WriteLine("{0} 个项目符合 LINQ 查询。", numb);
}
```

### 反转结果集

您可以使用 `Enumerable` 类的 `Reverse<>()` 扩展方法非常简单地反转结果集中的项目。例如，以下方法反向选择传入的 `ProductInfo[]` 参数中的所有项目：

```
static void ReverseEverything(ProductInfo[] products)
{
Console.WriteLine("反向排列的商品：");
var allProducts = from p in products select p;
foreach (var prod in allProducts.Reverse())
{
Console.WriteLine(prod.ToString());
}
}
```

### 排序表达式

正如您在本章前面的示例中所看到的，查询表达式可以使用 `orderby` 运算符按特定值对子集中的项目进行排序。默认情况下，顺序是升序；因此，按字符串排序将是字母顺序，按数值数据排序将是从低到高，依此类推。如果您需要以降序查看结果，只需包含 `descending` 运算符。思考以下方法：

```
static void AlphabetizeProductNames(ProductInfo[] products)
{
// 获取商品名称，按字母顺序排序。
var subset = from p in products orderby p.Name select p;
Console.WriteLine("按名称排序：");
foreach (var p in subset)
{
Console.WriteLine(p.ToString());
}
}
```

虽然升序是默认顺序，但您可以使用 `ascending` 运算符来明确您的意图。

```
var subset = from p in products orderby p.Name ascending select p;
```

如果您想以降序获取项目，可以通过 `descending` 运算符来实现。

```
var subset = from p in products orderby p.Name descending select p;
```



### LINQ：更优的维恩图绘制工具

`Enumerable`类支持一组扩展方法，允许您使用两个（或更多）LINQ 查询作为基础来查找数据的并集、差集、连接和交集。首先，考虑`Except()`扩展方法，它将返回一个 LINQ 结果集，其中包含两个容器之间的差异，在本例中为值`Yugo`：

```
static void DisplayDiff()
{
    List<string> myCars =
        new List<string> {"Yugo", "Aztec", "BMW"};
    List<string> yourCars =
        new List<string>{"BMW", "Saab", "Aztec" };
    var carDiff =
        (from c in myCars select c)
        .Except(from c2 in yourCars select c2);
    Console.WriteLine("Here is what you don't have, but I do:");
    foreach (string s in carDiff)
    {
        Console.WriteLine(s); // Prints Yugo.
    }
}
```

`Intersect()`方法将返回一个结果集，其中包含一组容器中的共同数据项。例如，以下方法返回序列`Aztec`和`BMW`：

```
static void DisplayIntersection()
{
    List<string> myCars = new List<string> { "Yugo", "Aztec", "BMW" };
    List<string> yourCars = new List<string> { "BMW", "Saab", "Aztec" };
    // Get the common members.
    var carIntersect =
        (from c in myCars select c)
        .Intersect(from c2 in yourCars select c2);
    Console.WriteLine("Here is what we have in common:");
    foreach (string s in carIntersect)
    {
        Console.WriteLine(s); // Prints Aztec and BMW.
    }
}
```

`Union()`方法，如您所料，返回一个结果集，其中包含一批 LINQ 查询的所有成员。与任何适当的并集一样，如果公共成员出现多次，您不会发现重复值。因此，以下方法将打印出值`Yugo`、`Aztec`、`BMW`和`Saab`：

```
static void DisplayUnion()
{
    List<string> myCars =
        new List<string> { "Yugo", "Aztec", "BMW" };
    List<string> yourCars =
        new List<string> { "BMW", "Saab", "Aztec" };
    // Get the union of these containers.
    var carUnion =
        (from c in myCars select c)
        .Union(from c2 in yourCars select c2);
    Console.WriteLine("Here is everything:");
    foreach (string s in carUnion)
    {
        Console.WriteLine(s); // Prints all common members.
    }
}
```

最后，`Concat()`扩展方法返回一个结果集，它是 LINQ 结果集的直接连接。例如，以下方法打印出结果`Yugo`、`Aztec`、`BMW`、`BMW`、`Saab`和`Aztec`：

```
static void DisplayConcat()
{
    List<string> myCars =
        new List<string> { "Yugo", "Aztec", "BMW" };
    List<string> yourCars =
        new List<string> { "BMW", "Saab", "Aztec" };
    var carConcat =
        (from c in myCars select c)
        .Concat(from c2 in yourCars select c2);
    // Prints:
    // Yugo Aztec BMW BMW Saab Aztec.
    foreach (string s in carConcat)
    {
        Console.WriteLine(s);
    }
}
```

### 删除重复项

当您调用`Concat()`扩展方法时，最终可能会在获取的结果中出现冗余条目，这在某些情况下可能正是您想要的。然而，在其他情况下，您可能希望删除数据中的重复条目。为此，只需调用`Distinct()`扩展方法，如下所示：

```
static void DisplayConcatNoDups()
{
    List<string> myCars =
        new List<string> { "Yugo", "Aztec", "BMW" };
    List<string> yourCars =
        new List<string> { "BMW", "Saab", "Aztec" };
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

### LINQ 聚合操作

LINQ 查询还可以设计为对结果集执行各种聚合操作。`Count()`扩展方法就是这样一个聚合示例。其他可能性包括使用`Enumerable`类的`Max()`、`Min()`、`Average()`或`Sum()`成员获取值的平均值、最大值、最小值或总和。以下是一个简单示例：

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

这些示例应该能让您对构建 LINQ 查询表达式的过程感到足够熟悉。虽然还有一些您尚未了解的运算符，但您将在后续学习相关 LINQ 技术时看到更多示例。为了结束您对 LINQ 的初步了解，本章剩余部分将深入探讨 C# LINQ 查询运算符与底层对象模型之间的细节。

## LINQ 查询语句的内部表示

至此，您已经了解了使用各种 C#查询运算符（如`from`、`in`、`where`、`orderby`和`select`）构建查询表达式的过程。此外，您还发现 LINQ to Objects API 的某些功能只能通过调用`Enumerable`类的扩展方法来访问。然而，事实是，在编译时，C#编译器实际上会将所有 C# LINQ 运算符转换为对`Enumerable`类方法的调用。

`Enumerable`的许多方法都被设计为接受委托作为参数。特别是，许多方法需要一个名为`Func<>`的泛型委托，这在您学习第 10 章的泛型委托时已经介绍过。考虑`Enumerable`的`Where()`方法，当您使用 C# `where` LINQ 查询运算符时，它会代表您被调用。

```
// Overloaded versions of the Enumerable.Where() method.
// Note the second parameter is of type System.Func.
public static IEnumerable<TSource> Where<TSource>(
    this IEnumerable<TSource> source,
    System.Func<TSource, bool> predicate)
public static IEnumerable<TSource> Where<TSource>(
    this IEnumerable<TSource> source,
    System.Func<TSource, int, bool> predicate)
```

`Func<>`委托（顾名思义）表示一个具有最多 16 个参数和一个返回值的给定函数的模式。如果您使用 Visual Studio 对象浏览器检查此类型，您会注意到`Func<>`委托的各种形式。示例如下：

```
// The various formats of the Func delegate.
public delegate TResult Func<T1, T2, T3, T4, TResult>(T1 arg1, T2 arg2, T3 arg3, T4 arg4)
public delegate TResult Func<T1, T2, T3, TResult>(T1 arg1, T2 arg2, T3 arg3)
public delegate TResult Func<T1, T2, TResult>(T1 arg1, T2 arg2)
public delegate TResult Func<T1, TResult>(T1 arg1)
public delegate TResult Func<TResult>()
```

鉴于`System.Linq.Enumerable`的许多成员要求将委托作为输入，在调用它们时，您可以手动创建一个新的委托类型并编写必要的目标方法，使用 C#匿名方法，或定义一个合适的 lambda 表达式。无论您采用哪种方法，最终结果都是相同的。

虽然使用 C# LINQ 查询运算符无疑是构建 LINQ 查询表达式的最简单方法，但让我们逐一介绍这些可能的方法，以便您了解 C#查询运算符与底层`Enumerable`类型之间的联系。



### 使用查询运算符构建查询表达式（重访）

首先，创建一个名为 `LinqUsingEnumerable` 的新控制台应用程序项目。`Program` 类将定义一系列静态辅助方法（每个方法都在 `Main()` 方法中调用），以说明构建 LINQ 查询表达式的各种方式。

第一个方法 `QueryStringsWithOperators()` 提供了构建查询表达式最直接的方式，其代码与本章前面 `LinqOverArray` 示例中展示的代码相同。

```
using System.Linq;
static void QueryStringWithOperators()
{
Console.WriteLine("***** 使用查询运算符 *****");
string[] currentVideoGames = {"Morrowind", "Uncharted 2", "Fallout 3", "Daxter", "System Shock 2"};
var subset = from game in currentVideoGames
where game.Contains(" ") orderby game select game;
foreach (string s in subset)
{
Console.WriteLine("项目: {0}", s);
}
}
```

使用 C# 查询运算符构建查询表达式的明显好处是，`Func<>` 委托和对 `Enumerable` 类型的调用都被隐藏起来，因为 C# 编译器负责执行这种转换。可以肯定的是，使用各种查询运算符（`from`、`in`、`where` 或 `orderby`）构建 LINQ 表达式是最常见且最直接的方法。

### 使用 Enumerable 类型和 Lambda 表达式构建查询表达式

请记住，这里使用的 LINQ 查询运算符只是调用 `Enumerable` 类型定义的各种扩展方法的简写形式。考虑以下 `QueryStringsWithEnumerableAndLambdas()` 方法，它正在处理本地字符串数组，并直接使用了 `Enumerable` 扩展方法：

```
static void QueryStringsWithEnumerableAndLambdas()
{
Console.WriteLine("***** 使用 Enumerable / Lambda 表达式 *****");
string[] currentVideoGames = {"Morrowind", "Uncharted 2", "Fallout 3", "Daxter", "System Shock 2"};
// 使用扩展方法构建查询表达式
// 这些方法通过 Enumerable 类型授予给 Array。
var subset = currentVideoGames
.Where(game => game.Contains(" "))
.OrderBy(game => game).Select(game => game);
// 打印结果。
foreach (var game in subset)
{
Console.WriteLine("项目: {0}", game);
}
Console.WriteLine();
}
```

在这里，你首先在 `currentVideoGames` 字符串数组上调用 `Where()` 扩展方法。回想一下，`Array` 类是通过 `Enumerable` 授予的扩展方法获得此功能的。`Enumerable.Where()` 方法需要一个 `System.Func<T1, TResult>` 委托参数。该委托的第一个类型参数表示要处理的 `IEnumerable<T>` 兼容数据（在此例中是一个字符串数组），而第二个类型参数表示方法结果数据，该数据是从传递给 lambda 表达式的单个语句中获得的。

在此代码示例中，`Where()` 方法的返回值被隐藏了，但在底层，你正在操作一个 `OrderedEnumerable` 类型。从这个对象中，你调用泛型 `OrderBy()` 方法，该方法也需要一个 `Func<>` 委托参数。这一次，你只是通过一个合适的 lambda 表达式依次传递每个项目。调用 `OrderBy()` 的最终结果是初始数据的一个新的有序序列。

最后但同样重要的是，你在 `OrderBy()` 返回的序列上调用 `Select()` 方法，这会产生最终的数据集，并存储在一个隐式类型变量 `subset` 中。

可以肯定的是，这种“长格式”的 LINQ 查询比之前的 C# LINQ 查询运算符示例更难解析。毫无疑问，部分复杂性来自于使用点运算符将调用链接在一起。以下是相同的查询，每一步都被分解成离散的块（正如你可能猜到的，你可以以各种方式分解整个查询）：

```
static void QueryStringsWithEnumerableAndLambdas2()
{
Console.WriteLine("***** 使用 Enumerable / Lambda 表达式 *****");
string[] currentVideoGames = {"Morrowind", "Uncharted 2", "Fallout 3", "Daxter", "System Shock 2"};
// 分解它！
var gamesWithSpaces = currentVideoGames.Where(game => game.Contains(" "));
var orderedGames = gamesWithSpaces.OrderBy(game => game);
var subset = orderedGames.Select(game => game);
foreach (var game in subset)
{
Console.WriteLine("项目: {0}", game);
}
Console.WriteLine();
}
```

你可能同意，直接使用 `Enumerable` 类的方法构建 LINQ 查询表达式比使用 C# 查询运算符要冗长得多。同样，由于 `Enumerable` 的方法需要委托作为参数，你通常需要编写 lambda 表达式，以便让底层委托目标处理输入数据。

### 使用 Enumerable 类型和匿名方法构建查询表达式

鉴于 C# lambda 表达式只是处理匿名方法的简写形式，请考虑在 `QueryStringsWithAnonymousMethods()` 辅助函数中创建的第三个查询表达式，如下所示：

```
static void QueryStringsWithAnonymousMethods()
{
Console.WriteLine("***** 使用匿名方法 *****");
string[] currentVideoGames = {"Morrowind", "Uncharted 2", "Fallout 3", "Daxter", "System Shock 2"};
// 使用匿名方法构建必要的 Func 委托。
Func<string, bool> searchFilter = delegate(string game) { return game.Contains(" "); };
Func<string, string> itemToProcess = delegate(string s) { return s; };
// 将委托传递给 Enumerable 的方法。
var subset = currentVideoGames.Where(searchFilter).OrderBy(itemToProcess).Select(itemToProcess);
// 打印结果。
foreach (var game in subset)
{
Console.WriteLine("项目: {0}", game);
}
Console.WriteLine();
}
```

这个查询表达式的迭代版本更加冗长，因为你手动创建了 `Enumerable` 类的 `Where()`、`OrderBy()` 和 `Select()` 方法所使用的 `Func<>` 委托。从好的方面来看，匿名方法语法确实将所有委托处理都包含在单个方法定义中。尽管如此，此方法在功能上等同于前面部分中创建的 `QueryStringsWithEnumerableAndLambdas()` 和 `QueryStringsWithOperators()` 方法。



### 使用 Enumerable 类型和原始委托构建查询表达式

最后，如果你希望采用*非常冗长的方式*构建查询表达式，可以避免使用 lambda/匿名方法语法，直接为每个 `Func<>` 类型创建委托目标。以下是查询表达式的最终版本，它被封装在一个名为 `VeryComplexQueryExpression` 的新类中：

```
class VeryComplexQueryExpression
{
public static void QueryStringsWithRawDelegates()
{
Console.WriteLine("***** 使用原始委托 *****");
string[] currentVideoGames = {"Morrowind", "Uncharted 2", "Fallout 3", "Daxter", "System Shock 2"};
// 构建必要的 Func 委托。
Func<string, bool> searchFilter =
new Func<string, bool>(Filter);
Func<string, string> itemToProcess =
new Func<string, string>(ProcessItem);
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
// 委托目标。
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

你可以通过在 `Program` 类的 `Main()` 方法中调用此方法来测试字符串处理逻辑的这个版本，如下所示：

```
VeryComplexQueryExpression.QueryStringsWithRawDelegates();
```

现在，如果你运行应用程序来测试每种可能的方法，无论采用哪种路径，输出结果都完全相同，这应该不会让你感到意外。请记住关于 LINQ 查询表达式在底层如何表示的以下几点：

- 查询表达式是使用各种 C# 查询运算符创建的。
- 查询运算符只是调用 `System.Linq.Enumerable` 类型定义的扩展方法的简写符号。
- `Enumerable` 的许多方法需要委托（特别是 `Func<>`）作为参数。
- 任何需要委托参数的方法都可以改用 lambda 表达式传递。
- Lambda 表达式只是匿名方法的伪装（这大大提高了可读性）。
- 匿名方法是分配原始委托并手动构建委托目标方法的简写符号。

呼！这可能比你原本想了解的底层细节更深了一些，但我希望这个讨论能帮助你理解用户友好的 C# 查询运算符在幕后实际做了什么。

## 总结

LINQ 是一组相关技术，旨在提供一种单一、对称的方式来与各种形式的数据进行交互。正如本章所解释的，LINQ 可以与任何实现 `IEnumerable<T>` 接口的类型进行交互，包括简单数组以及泛型和非泛型数据集合。

如你所见，使用 LINQ 技术是通过几种 C# 语言特性完成的。例如，鉴于 LINQ 查询表达式可以返回任意数量的结果集，通常使用 `var` 关键字来表示底层数据类型。同样，lambda 表达式、对象初始化语法和匿名类型都可以用来构建功能强大且紧凑的 LINQ 查询。

更重要的是，你已经看到 C# LINQ 查询运算符只是调用 `System.Linq.Enumerable` 类型静态成员的简写符号。如所示，`Enumerable` 的大多数成员操作于 `Func<T>` 委托类型，这些委托可以接受字面方法地址、匿名方法或 lambda 表达式作为输入来评估查询。

