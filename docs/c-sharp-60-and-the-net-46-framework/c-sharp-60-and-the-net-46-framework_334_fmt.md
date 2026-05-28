# LINQ 与匿名类型

`LINQ`在需要动态投影新形式的数据时，会频繁使用匿名类型。例如，假设你有一个`Person`对象的集合，并希望使用`LINQ`获取每个人的年龄和社会安全号码信息。通过使用`LINQ`投影，你可以让编译器生成一个包含所需信息的新匿名类型。

## 理解`LINQ`的作用

以上是对允许`LINQ`发挥作用的`C#`语言特性的快速回顾。然而，首先为什么要使用`LINQ`呢？作为软件开发人员，我们很难否认大部分编程时间都花在了获取和操作数据上。当谈到“数据”时，我们很容易立刻联想到关系数据库中的信息。然而，另一个常见的数据来源是`XML`文档或纯文本文件。

除了这两个常见的数据存储位置之外，数据还存在于许多其他地方。例如，假设你有一个包含 300 个整数的数组或泛型`List<T>`类型，并且你想要获取满足特定条件的子集（例如，容器中仅奇数或偶数成员、仅质数、仅大于 50 的非重复数字）。或者，你可能正在使用反射`API`，并且需要仅获取从一个特定父类派生的每个类的元数据描述，这些类位于一个`Type`数组中。确实，数据*无处不在*。

在`.NET 3.5`之前，与特定类型的数据交互需要程序员使用非常多样化的`API`。例如，考虑表 12-1，它说明了用于访问各种类型数据的几种常见`API`（我相信你还能想到许多其他例子）。

表 12-1. 操作各种类型数据的方式

| 你想要的数据 | 如何获取 |
| --- | --- |
| 关系数据 | `System.Data.dll`，`System.Data.SqlClient.dll`等 |
| `XML`文档数据 | `System.Xml.dll` |
| 元数据表 | `System.Reflection`命名空间 |
| 对象集合 | `System.Array`和`System.Collections/System.Collections.Generic`命名空间 |

当然，这些数据操作方法本身并没有错。事实上，你完全可以（并且将会）直接使用`ADO.NET`、`XML`命名空间、反射服务以及各种集合类型。然而，基本问题是这些`API`各自为政，彼此之间缺乏集成。诚然，有可能（例如）将`ADO.NET`的`DataSet`保存为`XML`，然后通过`System.Xml`命名空间进行操作，但尽管如此，数据操作仍然相当不对称。

`LINQ API`旨在提供一种一致、对称的方式，使程序员能够获取和操作广义上的“数据”。使用`LINQ`，你可以直接在`C#`编程语言中创建称为*查询表达式*的结构。这些查询表达式基于众多查询运算符，这些运算符被特意设计成看起来和感觉上类似于（但不完全相同）`SQL`表达式。

然而，关键在于，一个查询表达式可以用于与多种类型的数据交互——甚至包括与关系数据库完全无关的数据。严格来说，“`LINQ`”是用来描述这种整体数据访问方法的术语。但是，根据你应用`LINQ`查询的位置，你会遇到各种术语，例如：

*   *`LINQ to Objects`*：此术语指将`LINQ`查询应用于数组和集合的行为。
*   *`LINQ to XML`*：此术语指使用`LINQ`操作和查询`XML`文档的行为。
*   *`LINQ to DataSet`*：此术语指将`LINQ`查询应用于`ADO.NET`的`DataSet`对象的行为。
*   *`LINQ to Entities`*：`LINQ`的这一方面允许你在`ADO.NET`实体框架（`EF`）`API`中使用`LINQ`查询。
*   *`Parallel LINQ`*（又称*`PLINQ`*）：这允许对`LINQ`查询返回的数据进行并行处理。

如今，`LINQ`是`.NET`基类库、托管语言以及`Visual Studio`本身不可或缺的一部分。

## `LINQ`表达式是强类型的

同样重要的是要指出，`LINQ`查询表达式（与传统的`SQL`语句不同）是*强类型*的。因此，`C#`编译器会确保这些表达式在语法上是格式良好的。像`Visual Studio`这样的工具可以利用元数据来实现诸如`IntelliSense`、自动完成等有用的功能。

## 核心`LINQ`程序集

如第 2 章所述，`Visual Studio`的“新建项目”对话框提供了选择要编译的`.NET`平台版本的选项。当你选择针对`.NET 3.5`或更高版本进行编译时，每个项目模板都会自动引用关键的`LINQ`程序集，这些程序集可以在解决方案资源管理器中查看。表 12-2 记录了关键`LINQ`程序集的作用。然而，在本书的剩余部分，你还会遇到其他的`LINQ`库。

表 12-2. 核心`LINQ`中心程序集

| 程序集 | 含义 |
| --- | --- |
| `System.Core.dll` | 定义了代表核心`LINQ API`的类型。如果你想使用任何`LINQ API`（包括`LINQ to Objects`），这是你必须访问的一个程序集。 |
| `System.Data.DataSetExtensions.dll` | 定义了一些类型，用于将`ADO.NET`类型集成到`LINQ`编程范式中（`LINQ to DataSet`）。 |
| `System.Xml.Linq.dll` | 提供了使用`LINQ`处理`XML`文档数据的功能（`LINQ to XML`）。 |

要使用`LINQ to Objects`，你必须确保每个包含`LINQ`查询的`C#`代码文件都导入了`System.Linq`命名空间（主要在`System.Core.dll`中定义）。如果不这样做，你会遇到许多问题。一个很好的经验法则是，如果你看到类似这样的编译器错误：

```
Error 1 Could not find an implementation of the query pattern for source type 'int[]'. 'Where' not found. Are you missing a reference to 'System.Core.dll' or a using directive for 'System.Linq'?
```

那么极有可能你的`C#`文件没有包含以下`using`指令：

```
using System.Linq;
```

## 将`LINQ`查询应用于原始数组

为了开始研究`LINQ to Objects`，让我们构建一个应用程序，它将`LINQ`查询应用于各种数组对象。创建一个名为`LinqOverArray`的控制台应用程序项目，并在`Program`类中定义一个名为`QueryOverStrings()`的静态辅助方法。在此方法中，创建一个包含六个左右你喜欢的项目的`string`数组（这里我列出了我库中的一批视频游戏）。确保至少有两个条目包含数值，并且有一些条目包含嵌入的空格。

```
static void QueryOverStrings()
{
  // 假设我们有一个字符串数组。
  string[] currentVideoGames = {"Morrowind", "Uncharted 2",
                                "Fallout 3", "Daxter", "System Shock 2"};
}
```

现在，更新`Main()`以调用`QueryOverStrings()`。

```
static void Main(string[] args)
{
  Console.WriteLine("***** 使用 LINQ to Objects 的乐趣 *****\n");
  QueryOverStrings();
  Console.ReadLine();
}
```

当你拥有任何数据数组时，通常需要根据给定条件提取子集。你可能只想获取包含数字的子项（例如 `System Shock 2`、`Uncharted 2` 和 `Fallout 3`），或者字符数多于或少于某个数量的子项，又或者不包含嵌入空格的子项（例如 `Morrowind` 或 `Daxter`）。虽然你当然可以使用 `System.Array` 类型的成员并费些力气来完成这些任务，但 LINQ 查询表达式可以极大地简化这个过程。

假设你想从数组中仅获取包含嵌入空格的项，并且希望这些项按字母顺序排列，你可以构建以下 LINQ 查询表达式：

```
static void QueryOverStrings()
{
  // 假设我们有一个字符串数组。
  string[] currentVideoGames = {"Morrowind", "Uncharted 2",
    "Fallout 3", "Daxter", "System Shock 2"};

  // 构建一个查询表达式，以查找数组中包含嵌入空格的项。
  IEnumerable<string> subset = from g in currentVideoGames
                      where g.Contains(" ") orderby g select g;

  // 打印结果。
  foreach (string s in subset)
    Console.WriteLine("Item: {0}", s);
}
```

请注意，这里创建的查询表达式使用了 `from`、`in`、`where`、`orderby` 和 `select` 这些 LINQ 查询运算符。你将在本章后面深入探讨查询表达式语法的细节。不过，即使现在，你也应该能大致理解这条语句：“给我 `currentVideoGames` 中包含空格的项，并按字母顺序排列。”

在这里，每个匹配搜索条件的项都被命名为 `g`（就像“game”一样）；但实际上，任何有效的 C# 变量名都可以：

```csharp
IEnumerable<string> subset = from game in currentVideoGames
                         where game.Contains(" ") orderby
                         game select game;
```

请注意，返回的序列保存在一个名为 `subset` 的变量中，其类型是实现泛型 `IEnumerable<T>` 接口的类型，其中 `T` 是 `System.String` 类型（毕竟，你正在查询一个 `string` 数组）。获得结果集后，你只需使用标准的 `foreach` 结构打印每个项。如果你运行应用程序，将看到以下输出：

```
***** Fun with LINQ to Objects *****
Item: Fallout 3
Item: System Shock 2
Item: Uncharted 2
```

## 再次尝试，不用 LINQ

可以肯定的是，LINQ 并非强制要求。如果你愿意，完全可以放弃 LINQ，转而使用诸如 `if` 语句和 `for` 循环之类的编程原语来获得相同的结果集。下面是一个方法，它产生与 `QueryOverStrings()` 方法相同的结果，但方式要冗长得多：

```csharp
static void QueryOverStringsLongHand()
{
  // 假设我们有一个字符串数组。
  string[] currentVideoGames = {"Morrowind", "Uncharted 2",
    "Fallout 3", "Daxter", "System Shock 2"};

  string[] gamesWithSpaces = new string[5];

  for (int i = 0; i < currentVideoGames.Length; i++)
  {
    if (currentVideoGames[i].Contains(" "))
      gamesWithSpaces[i] = currentVideoGames[i];
  }

  // 现在对它们进行排序。
  Array.Sort(gamesWithSpaces);

  // 打印结果。
  foreach (string s in gamesWithSpaces)
  {
    if( s != null)
      Console.WriteLine("Item: {0}", s);
  }
  Console.WriteLine();
}
```

虽然我确信你能想到调整上述方法的方法，但事实仍然是，LINQ 查询可用于从根本上简化从源数据中提取新子集的过程。一旦你创建了合适的 LINQ 查询，C# 编译器就会替你完成那些脏活累活，而无需构建嵌套循环、复杂的 `if`/`else` 逻辑、临时数据类型等等。

## 反思 LINQ 结果集

现在，假设 `Program` 类定义了一个名为 `ReflectOverQueryResults()` 的额外辅助函数，该函数将打印 LINQ 结果集的各种详细信息（注意，参数是 `System.Object` 类型，以应对多种类型的结果集）。

```csharp
static void ReflectOverQueryResults(object resultSet)
{
  Console.WriteLine("***** Info about your query *****");
  Console.WriteLine("resultSet is of type: {0}", resultSet.GetType().Name);
  Console.WriteLine("resultSet location: {0}",
    resultSet.GetType().Assembly.GetName().Name);
}
```

假设你在 `QueryOverStrings()` 方法中打印出获得的子集之后直接调用了此方法，那么运行应用程序时，你将看到 `subset` 实际上是泛型 `OrderedEnumerable<TElement, TKey>` 类型的一个实例（在 CIL 代码中表示为 `OrderedEnumerable`2``），这是一个位于 `System.Core.dll` 程序集中的内部抽象类型。

```
***** Info about your query *****

resultSet is of type: OrderedEnumerable`2
resultSet location: System.Core
```

![Image](img/image01664.jpeg) `注意`  许多表示 LINQ 结果的类型都被 Visual Studio 对象浏览器隐藏了。这些是底层类型，不打算在应用程序中直接使用。

### LINQ 与隐式类型局部变量

虽然当前的示例程序使得确定结果集可以捕获为 `string` 对象的枚举（例如 `IEnumerable<string>`）相对容易，但我猜想，`subset` 实际上是 `OrderedEnumerable<TElement, TKey>` 类型这一点并*不*明显。

鉴于 LINQ 结果集可以使用各种 LINQ 中心命名空间中的多种类型来表示，定义正确的类型来保存结果集会非常繁琐，因为在许多情况下，底层类型可能并不明显，甚至无法直接从你的代码库中访问（并且你将看到，在某些情况下，类型是在编译时生成的）。

为了进一步强调这一点，请考虑在 `Program` 类中定义的以下额外辅助方法（我假设你将从 `Main()` 方法中调用它）：

```csharp
static void QueryOverInts()
{
  int[] numbers = {10, 20, 30, 40, 1, 2, 3, 8};

  // 仅打印小于 10 的项。
  IEnumerable<int> subset = from i in numbers where i < 10 select i;

  foreach (int i in subset)
    Console.WriteLine("Item: {0}", i);
  ReflectOverQueryResults(subset);
}
```

在这种情况下，`subset` 变量是一个完全不同的底层类型。这次，实现 `IEnumerable<int>` 接口的类型是一个名为 `WhereArrayIterator<T>` 的底层类。

```
Item: 1
Item: 2
Item: 3
Item: 8

***** Info about your query *****
resultSet is of type: WhereArrayIterator`1
resultSet location: System.Core
```

鉴于 LINQ 查询的确切底层类型显然不明确，这些最初的示例将查询结果表示为 `IEnumerable<T>` 变量，其中 `T` 是返回序列中数据的类型（`string`、`int` 等）。然而，这仍然相当繁琐。雪上加霜的是，鉴于 `IEnumerable<T>` 扩展了非泛型的 `IEnumerable` 接口，也可以像下面这样捕获 LINQ 查询的结果：

```csharp
System.Collections.IEnumerable subset =
  from i in numbers where i < 10 select i;
```

值得庆幸的是，在使用 LINQ 查询时，隐式类型大大简化了事情。

```
static void `QueryOverInts`()
{
  int[] `numbers` = {10, 20, 30, 40, 1, 2, 3, 8};

// 在此处使用隐式类型...
  var `subset` = from i in `numbers` where i < 10 select i;

// ...以及此处。
  foreach (var i in `subset`)
    `Console.WriteLine`("Item: {0} ", i);
  `ReflectOverQueryResults`(`subset`);
}
```

作为经验法则，在捕获 LINQ 查询的结果时，你应始终使用隐式类型。但请记住，在绝大多数情况下，*真正的*返回值是实现泛型 `IEnumerable<T>` 接口的类型。