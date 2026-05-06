# LINQ 查询与扩展方法

底层类型的具体实现（如`OrderedEnumerable<TElement, TKey>`、`WhereArrayIterator<T>`等）并不重要，也无需深究。如前面的代码示例所示，你只需在`foreach`结构中使用`var`关键字即可遍历获取到的数据。

### LINQ 与扩展方法

虽然当前示例并未要求你直接编写任何扩展方法，但实际上你正在后台无缝地使用它们。LINQ 查询表达式可用于遍历实现了泛型`IEnumerable<T>`接口的数据容器。然而，.NET 的`System.Array`类类型（用于表示字符串数组和整数数组）*并未*实现此接口。

```
// System.Array 类型似乎没有实现查询表达式所需的
// 正确基础设施！
public abstract class Array : ICloneable, IList, ICollection,
  IEnumerable, IStructuralComparable, IStructuralEquatable
{
  ...
}
```

虽然`System.Array`没有直接实现`IEnumerable<T>`接口，但它通过静态的`System.Linq.Enumerable`类类型间接获得了该类型所需的功能（以及许多其他 LINQ 核心成员）。

这个工具类定义了大量泛型扩展方法（如`Aggregate<T>()`、`First<T>()`、`Max<T>()`等），`System.Array`（以及其他类型）在后台获得了这些方法。因此，如果你对`currentVideoGames`局部变量应用点运算符，你会发现许多在`System.Array`正式定义中*不存在*的成员（参见图 12-1）。

![9781484213339_Fig12-01.jpg](img/image01728.jpeg)

图 12-1. System.Array 类型已通过 System.Linq.Enumerable 的成员进行了扩展

### 延迟执行的作用

关于 LINQ 查询表达式的另一个重要点是，它们实际上直到你遍历序列时才会被求值。正式来说，这被称为*延迟执行*。这种方法的好处是，你可以对同一容器多次应用相同的 LINQ 查询，并确信你获得的是最新结果。考虑对`QueryOverInts()`方法进行以下更新：

```
static void QueryOverInts()
{
  int[] numbers = { 10, 20, 30, 40, 1, 2, 3, 8 };

  // 获取小于十的数字。
  var subset = from i in numbers where i < 10 select i;

  // LINQ 语句在此处求值！
  foreach (var i in subset)
    Console.WriteLine("{0} < 10", i);
  Console.WriteLine();
  // 更改数组中的一些数据。
  numbers[0] = 4;

  // 再次求值！
  foreach (var j in subset)
    Console.WriteLine("{0} < 10", j);

  Console.WriteLine();
  ReflectOverQueryResults(subset);
}
```

如果你再次执行程序，你将看到以下输出。注意，第二次遍历请求的序列时，你会发现多了一个成员，因为你将数组中的第一个项设置为小于十的值。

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

Visual Studio 的一个有用之处在于，如果你在 LINQ 查询求值之前设置断点，你可以在调试会话期间查看其内容。只需将鼠标光标悬停在 LINQ 结果集变量（`subset`，见图 12-2）上方。此时，你将获得通过展开"结果视图"选项来立即求值查询的选项。

![9781484213339_Fig12-02.jpg](img/image01729.jpeg)

图 12-2. 调试 LINQ 表达式

### 立即执行的作用

当你需要在`foreach`逻辑之外求值 LINQ 表达式时，你可以调用`Enumerable`类型定义的任意数量的扩展方法，例如`ToArray<T>()`、`ToDictionary<TSource,TKey>()`和`ToList<T>()`。这些方法将导致 LINQ 查询在你调用它们的时刻立即执行，以获取数据的快照。完成后，数据的快照可以独立操作。

```
static void ImmediateExecution()
{
  int[] numbers = { 10, 20, 30, 40, 1, 2, 3, 8 };

  // 立即获取数据为 int[]。
  int[] subsetAsIntArray =
    (from i in numbers where i < 10 select i).ToArray<int>();

  // 立即获取数据为 List<int>。
  List<int> subsetAsListOfInts =
    (from i in numbers where i < 10 select i).ToList<int>();
}
```

注意，整个 LINQ 表达式被包裹在括号中，以将其转换为正确的底层类型（无论是什么类型），以便调用`Enumerable`的扩展方法。

另外，回顾第 9 章，当 C# 编译器能够明确确定泛型的类型参数时，你无需指定类型参数。因此，你也可以如下调用`ToArray<T>()`（或`ToList<T>()`）：

```
int[] subsetAsIntArray =
  (from i in numbers where i < 10 select i).ToArray();
```

当你需要将 LINQ 查询的结果返回给外部调用者时，立即执行的用处显而易见。而且，幸运的是，这恰好是本章的下一个主题。

![Image](img/image01664.jpeg) **源代码** LinqOverArray 项目可以在第 12 章子目录中找到。

### 返回 LINQ 查询的结果

可以在类（或结构）中定义一个字段，其值为 LINQ 查询的结果。然而，要做到这一点，你不能使用隐式类型（因为`var`关键字不能用于字段），并且 LINQ 查询的目标不能是实例级数据；因此，它必须是静态的。鉴于这些限制，你很少需要编写如下代码：

```
class LINQBasedFieldsAreClunky
{
  private static string[] currentVideoGames = {"Morrowind", "Uncharted 2",
    "Fallout 3", "Daxter", "System Shock 2"};

  // 不能在这里使用隐式类型！必须知道 subset 的类型！
  private IEnumerable<string> subset = from g in currentVideoGames
    where g.Contains(" ") orderby g select g;

  public void PrintGames()
  {
    foreach (var item in subset)
    {
      Console.WriteLine(item);
    }
  }
}
```

通常情况下，LINQ 查询是在方法或属性的作用域内定义的。此外，为了简化编程，用于保存结果集的变量将使用`var`关键字存储为隐式类型局部变量。现在，回顾第 3 章，隐式类型变量不能用于定义类或结构的参数、返回值或字段。

鉴于这一点，你可能想知道究竟如何将查询结果返回给外部调用者。答案是：视情况而定。如果你有一个由强类型数据组成的结果集，例如字符串数组或`Car`的`List<T>`，你可以放弃使用`var`关键字，而使用适当的`IEnumerable<T>`或`IEnumerable`类型（同样，因为`IEnumerable<T>`扩展了`IEnumerable`）。考虑以下名为`LinqRetValues`的新控制台应用程序示例：

```
class Program
{
  static void Main(string[] args)
  {
    Console.WriteLine("***** LINQ Return Values *****\n");
    IEnumerable<string> subset = GetStringSubset();

    foreach (string item in subset)
    {
      Console.WriteLine(item);
    }

    Console.ReadLine();
  }
  static IEnumerable<string> GetStringSubset()
  {
    string[] colors = {"Light Red", "Green",
      "Yellow", "Dark Red", "Red", "Purple"};
```


```csharp
// 注意：subset 是一个兼容 IEnumerable<string> 的对象。
IEnumerable<string> theRedColors = from c in colors
    where c.Contains("Red") select c;

return theRedColors;
```

结果符合预期：

```
Light Red
Dark Red
Red
```

## 通过即时执行返回 LINQ 结果

此示例之所以能正常工作，是因为 `GetStringSubset()` 方法的返回值以及该方法中的 LINQ 查询已被强类型化。如果你使用 `var` 关键字定义 `subset` 变量，那么*只有*当方法仍然被声明为返回 `IEnumerable<string>`（并且隐式类型化的局部变量实际上与指定的返回类型兼容）时，才允许返回该值。

由于操作 `IEnumerable<T>` 有些不便，你可以利用即时执行。例如，你可以直接返回一个 `string[]`，而不是返回 `IEnumerable<string>`，前提是你将序列转换为强类型数组。请考虑 `Program` 类中的这个新方法，它正是这样做的：

```csharp
static string[] GetStringSubsetAsArray()
{
    string[] colors = {"Light Red", "Green",
        "Yellow", "Dark Red", "Red", "Purple"};

    var theRedColors = from c in colors
        where c.Contains("Red") select c;

    // 将结果映射到数组。
    return theRedColors.ToArray();
}
```

这样一来，调用者可以完全不知道其结果来自 LINQ 查询，并像预期的那样直接处理 `string` 数组。示例如下：

```csharp
foreach (string item in GetStringSubsetAsArray())
{
    Console.WriteLine(item);
}
```

当尝试向调用者返回 LINQ 投影的结果时，即时执行也至关重要。本章稍后将讨论这个主题。接下来，让我们看看如何将 LINQ 查询应用于泛型和非泛型集合对象。

![Image](img/image01664.jpeg) **源代码** `LinqRetValues` 项目位于 `第 12 章` 子目录中。

## 将 LINQ 查询应用于集合对象

除了从简单的数据数组中提取结果外，LINQ 查询表达式还可以操作 `System.Collections.Generic` 命名空间中的成员（例如 `List<T>` 类型）内的数据。创建一个名为 `LinqOverCollections` 的新控制台应用程序项目，并定义一个基本的 `Car` 类，该类维护当前速度、颜色、品牌和昵称，如下代码所示：

```csharp
class Car
{
    public string PetName {get; set;} = "";
    public string Color {get; set;} = "";
    public int Speed {get; set;}
    public string Make {get; set;} = "";
}
```

现在，在你的 `Main()` 方法中，定义一个类型为 `Car` 的局部 `List<T>` 变量，并使用对象初始化语法用几个新的 `Car` 对象填充该列表。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 泛型集合上的 LINQ *****\n");

    // 创建一个 Car 对象的 List<>。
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

将 LINQ 查询应用于泛型容器与应用于简单数组并无区别，因为 LINQ to Objects 可用于任何实现 `IEnumerable<T>` 的类型。这次，你的目标是构建一个查询表达式，仅从 `myCars` 列表中选择速度大于 55 的 `Car` 对象。

获取子集后，你将通过调用 `PetName` 属性打印每个 `Car` 对象的名称。假设你有以下辅助方法（接受一个 `List<Car>` 参数），该方法从 `Main()` 中调用：

```csharp
static void GetFastCars(List<Car> myCars)
{
    // 在 List<> 中查找所有 Speed 大于 55 的 Car 对象。
    var fastCars = from c in myCars where c.Speed > 55 select c;

    foreach (var car in fastCars)
    {
        Console.WriteLine("{0} 开得太快了！", car.PetName);
    }
}
```

请注意，你的查询表达式仅从 `List<T>` 中抓取 `Speed` 属性大于 55 的那些项。如果你运行该应用程序，你会发现 `Henry` 和 `Daisy` 是唯一符合搜索条件的两个项。

如果你想构建一个更复杂的查询，你可能只想查找 `Speed` 值高于 90 的宝马汽车。为此，只需使用 C# 的 `&&` 运算符构建一个复合布尔语句即可。

```csharp
static void GetFastBMWs(List<Car> myCars)
{
    // 查找速度快的宝马！
    var fastCars = from c in myCars where c.Speed > 90 && c.Make == "BMW" select c;
    foreach (var car in fastCars)
    {
        Console.WriteLine("{0} 开得太快了！", car.PetName);
    }
}
```

在这种情况下，唯一打印出的昵称是 `Henry`。

### 将 LINQ 查询应用于非泛型集合

回想一下，LINQ 的查询运算符被设计为可与任何实现 `IEnumerable<T>` 的类型（直接或通过扩展方法）一起使用。鉴于 `System.Array` 已经配备了此类必要的基础设施，你可能会惊讶地发现 `System.Collections` 中的旧版（非泛型）容器却没有。幸运的是，仍然可以使用泛型 `Enumerable.OfType<T>()` 扩展方法来迭代非泛型集合中包含的数据。

当从非泛型集合对象（例如 `ArrayList`）调用 `OfType<T>()` 时，只需指定容器中项的类型，即可提取一个兼容的 `IEnumerable<T>` 对象。在代码中，你可以使用隐式类型化的变量来存储此数据点。

考虑以下新方法，它用一组 `Car` 对象填充一个 `ArrayList`（请确保将 `System.Collections` 命名空间导入到你的 `Program.cs` 文件中）：

```csharp
static void LINQOverArrayList()
{
    Console.WriteLine("***** ArrayList 上的 LINQ *****");

    // 这是一个非泛型的汽车集合。
    ArrayList myCars = new ArrayList() {
        new Car{ PetName = "Henry", Color = "Silver", Speed = 100, Make = "BMW"},
        new Car{ PetName = "Daisy", Color = "Tan", Speed = 90, Make = "BMW"},
        new Car{ PetName = "Mary", Color = "Black", Speed = 55, Make = "VW"},
        new Car{ PetName = "Clunker", Color = "Rust", Speed = 5, Make = "Yugo"},
        new Car{ PetName = "Melvin", Color = "White", Speed = 43, Make = "Ford"}
    };

    // 将 ArrayList 转换为兼容 IEnumerable<T> 的类型。
    var myCarsEnum = myCars.OfType<Car>();

    // 创建针对兼容类型的查询表达式。
    var fastCars = from c in myCarsEnum where c.Speed > 55 select c;

    foreach (var car in fastCars)
    {
        Console.WriteLine("{0} 开得太快了！", car.PetName);
    }
}
```

与前面的示例类似，当从 `Main()` 调用此方法时，它将仅根据 LINQ 查询的格式显示名称 `Henry` 和 `Daisy`。

### 使用 `OfType<T>()` 过滤数据

如你所知，非泛型类型能够包含任意项的组合，因为这些容器的成员（再次强调，例如 `ArrayList`）被声明为接收 `System.Object`。例如，假设一个 `ArrayList` 包含各种项，其中只有一部分是数值。如果你想获取仅包含数值数据的子集，可以使用 `OfType<T>()` 来实现，因为它在迭代过程中会过滤掉类型与给定类型不同的每个元素。

```csharp
static void OfTypeAsFilter()
{
    // 从 ArrayList 中提取整数。
    ArrayList myStuff = new ArrayList();
    myStuff.AddRange(new object[] { 10, 400, 8, false, new Car(), "string data" });
    var myInts = myStuff.OfType<int>();

    // 打印出 10、400 和 8。
    foreach (int i in myInts)
    {
        Console.WriteLine("整数值: {0}", i);
    }
}
```


至此，您已经有机会将 LINQ 查询应用于数组、泛型集合和非泛型集合。这些容器既可以包含 C# 基本类型（整数、字符串数据），也可以包含自定义类。下一步是学习更多 LINQ 运算符，这些运算符可用于构建更复杂、更有用的查询。

![Image](img/image01664.jpeg) **源代码** `LinqOverCollections` 项目位于 `Chapter 12` 子目录中。

### 研究 C# LINQ 查询运算符

C# 开箱即用地定义了许多查询运算符。表 12-3 记录了一些更常用的查询运算符。

![Image](img/image01664.jpeg) **注意** .NET Framework SDK 文档提供了关于每个 C# LINQ 运算符的完整详细信息。请查阅主题“LINQ 通用编程指南”以获取更多信息。

除了表 12-3 中显示的部分运算符列表外，`System.Linq.Enumerable` 类还提供了一组方法，这些方法没有直接的 C# 查询运算符简写形式，而是作为扩展方法公开。可以调用这些泛型方法以各种方式转换结果集（`Reverse<>()`、`ToArray<>()`、`ToList<>()` 等）。有些用于从结果集中提取单例，有些执行各种集合操作（`Distinct<>()`、`Union<>()`、`Intersect<>()` 等），还有一些用于聚合结果（`Count<>()`、`Sum<>()`、`Min<>()`、`Max<>()` 等）。

表 12-3. 常用 LINQ 查询运算符

| 查询运算符 | 含义 |
| --- | --- |
| `from`, `in` | 用于定义任何 LINQ 表达式的基础，允许您从合适的容器中提取数据子集。 |
| `where` | 用于定义从容器中提取哪些项目的限制条件。 |
| `select` | 用于从容器中选择一个序列。 |
| `join`, `on`, `equals`, `into` | 基于指定的键执行连接。请记住，这些“连接”不必与关系数据库中的数据有任何关系。 |
| `orderby`, `ascending`, `descending` | 允许结果子集按升序或降序排序。 |
| `group`, `by` | 生成一个子集，其中的数据按指定值分组。 |

为了开始深入研究更复杂的 LINQ 查询，创建一个名为 `FunWithLinqExpressions` 的新控制台应用程序项目。接下来，您需要定义一些示例数据的数组或集合。对于此项目，您将创建一个 `ProductInfo` 对象数组，定义如下代码所示：

```csharp
class ProductInfo
{
  public string Name {get; set;} = "";
  public string Description {get; set;} = "";
  public int NumberInStock {get; set;} = 0;

  public override string ToString()
  {
    return string.Format("Name={0}, Description={1}, Number in Stock={2}",
      Name, Description, NumberInStock);
  }
}
```

现在，在您的 `Main()` 方法中用一批 `ProductInfo` 对象填充一个数组。

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with Query Expressions *****\n");

  // This array will be the basis of our testing...
  ProductInfo[] itemsInStock = new[] {
    new ProductInfo{ Name = "Mac’s Coffee",
                    Description = "Coffee with TEETH",
                    NumberInStock = 24},
    new ProductInfo{ Name = "Milk Maid Milk",
                    Description = "Milk cow’s love",
                    NumberInStock = 100},
    new ProductInfo{ Name = "Pure Silk Tofu",
                    Description = "Bland as Possible",
                    NumberInStock = 120},
    new ProductInfo{ Name = "Cruchy Pops",
                    Description = "Cheezy, peppery goodness",
                    NumberInStock = 2},
    new ProductInfo{ Name = "RipOff Water",
                    Description = "From the tap to your wallet",
                    NumberInStock = 100},
    new ProductInfo{ Name = "Classic Valpo Pizza",
                    Description = "Everyone loves pizza!",
                    NumberInStock = 73}
    };

  // We will call various methods here!
  Console.ReadLine();
}
```

### 基本选择语法

由于 LINQ 查询表达式的语法正确性在编译时验证，您需要记住这些运算符的顺序至关重要。简而言之，每个 LINQ 查询表达式都是使用 `from`、`in` 和 `select` 运算符构建的。以下是需要遵循的通用模板：

```csharp
var result = from matchingItem in container select matchingItem;
```

`from` 运算符后面的项目代表一个匹配 LINQ 查询条件的项目，您可以随意命名。`in` 运算符后面的项目代表要搜索的数据容器（数组、集合、XML 文档等）。

这是一个简单的查询，仅从容器中选择每个项目（行为类似于数据库的 `Select *` SQL 语句）。请考虑以下代码：

```csharp
static void SelectEverything(ProductInfo[] products)
{
  // Get everything!
  Console.WriteLine("All product details:");
  var allProducts = from p in products select p;

  foreach (var prod in allProducts)
  {
    Console.WriteLine(prod.ToString());
  }
}
```

说实话，这个查询表达式并不是完全有用，因为您的子集与传入参数中的数据完全相同。如果您愿意，可以使用以下选择语法仅提取每个汽车的 `Name` 值：

```csharp
static void ListProductNames(ProductInfo[] products)
{
  // Now get only the names of the products.
  Console.WriteLine("Only product names:");
  var names = from p in products select p.Name;

  foreach (var n in names)
  {
    Console.WriteLine("Name: {0}", n);
  }
}
```

### 获取数据子集

要从容器中获取特定子集，您可以使用 `where` 运算符。这样做时，通用模板现在变为以下代码：

```csharp
var result = from item in container where BooleanExpression select item;
```

请注意，`where` 运算符需要一个解析为布尔值的表达式。例如，要从 `ProductInfo[]` 参数中仅提取库存超过 25 件的项目，您可以编写以下代码：

```csharp
static void GetOverstock(ProductInfo[] products)
{
  Console.WriteLine("The overstock items!");

  // Get only the items where we have more than
  // 25 in stock.
  var overstock = from p in products where p.NumberInStock > 25 select p;

  foreach (ProductInfo c in overstock)
  {
    Console.WriteLine(c.ToString());
  }
}
```

如本章前面所示，在构建 `where` 子句时，可以使用任何有效的 C# 运算符来构建复杂表达式。例如，回想一下仅提取速度至少为 100 mph 的 BMW 的查询：

```csharp
// Get BMWs going at least 100 mph.
var onlyFastBMWs = from c in myCars
                   where c.Make == "BMW" && c.Speed >= 100 select c;
foreach (Car c in onlyFastBMWs)
{
  Console.WriteLine("{0} is going {1} MPH", c.PetName, c.Speed);
}
```

### 投影新数据类型



也可以从现有数据源投影出新的数据形式。假设你想获取传入的 `ProductInfo[]` 参数，并得到一个仅包含每个项目名称和描述的结果集。为此，你可以定义一个 `select` 语句，动态生成一个新的匿名类型。

```
static void GetNamesAndDescriptions(ProductInfo[] products)
{
  Console.WriteLine("Names and Descriptions:");
  var nameDesc = from p in products select new { p.Name, p.Description };

foreach (var item in nameDesc)
  {
    // 也可以直接使用 Name 和 Description 属性。
    Console.WriteLine(item.ToString());
  }
}
```

请始终记住，当你使用投影的 LINQ 查询时，你无法知道底层数据类型，因为这由编译时决定。在这些情况下，`var` 关键字是强制性的。同样，请注意你不能创建具有隐式类型返回值的方法。因此，以下方法将无法编译：

```
static var GetProjectedSubset(ProductInfo[] products)
{
    var nameDesc = from p in products select new { p.Name, p.Description };
    return nameDesc; // 不行！
}
```

当你需要将投影数据返回给调用者时，一种方法是使用 `ToArray()` 扩展方法将查询结果转换为 .NET `System.Array` 对象。因此，如果你将查询表达式更新如下：

```
// 返回值现在是一个 Array。
static Array GetProjectedSubset(ProductInfo[] products)
{
  var nameDesc = from p in products select new { p.Name, p.Description };

// 将匿名对象集映射到 Array 对象。
  return nameDesc.ToArray();
}
```

你可以从 `Main()` 中调用并处理数据，如下所示：

```
Array objs = GetProjectedSubset(itemsInStock);
foreach (object o in objs)
{
  Console.WriteLine(o); // 在每个匿名对象上调用 ToString()。
}
```

请注意，你必须使用字面量的 `System.Array` 对象，而不能使用 C# 数组声明语法，因为你操作的是编译器生成的匿名类，所以不知道底层类型！另外请注意，你没有为泛型 `ToArray<T>()` 方法指定类型参数，因为你同样要到编译时才知道底层数据类型，这对于你的目的来说已经太晚了。

明显的问题是，你失去了任何强类型，因为 `Array` 对象中的每个项都被假定为 `Object` 类型。然而，当你需要返回一个投影操作结果的 LINQ 结果集时，将数据转换为 `Array` 类型（或通过 `Enumerable` 类型的其他成员转换为其他合适的容器）是强制性的。

## 使用 Enumerable 获取计数

当你投影新批次的数据时，可能需要准确了解序列中返回了多少项。任何时候你需要确定 LINQ 查询表达式返回的项目数量，只需使用 `Enumerable` 类的 `Count()` 扩展方法。例如，以下方法将查找本地数组中所有长度大于六个字符的 `string` 对象：

```
static void GetCountFromQuery()
{
  string[] currentVideoGames = {"Morrowind", "Uncharted 2",
                                "Fallout 3", "Daxter", "System Shock 2"};

// 从查询中获取计数。
  int numb =
  (from g in currentVideoGames where g.Length > 6 select g).Count();

// 打印项目数量。
  Console.WriteLine("{0} items honor the LINQ query.", numb);
}
```

### 反转结果集

你可以使用 `Enumerable` 类的 `Reverse<>()` 扩展方法非常简单地反转结果集中的项目。例如，以下方法反向选择传入的 `ProductInfo[]` 参数中的所有项目：

```
static void ReverseEverything(ProductInfo[] products)
{
  Console.WriteLine("Product in reverse:");
  var allProducts = from p in products select p;
  foreach (var prod in allProducts.Reverse())
  {
    Console.WriteLine(prod.ToString());
  }
}
```

### 排序表达式

正如你在本章的初始示例中所看到的，查询表达式可以使用 `orderby` 运算符按特定值对子集中的项目进行排序。默认情况下，顺序是升序；因此，按字符串排序将是字母顺序，按数值数据排序将从低到高，依此类推。如果你需要以降序查看结果，只需包含 `descending` 运算符。思考以下方法：

```
static void AlphabetizeProductNames(ProductInfo[] products)
{
  // 获取产品名称，按字母顺序排序。
  var subset = from p in products orderby p.Name select p;

Console.WriteLine("Ordered by Name:");
  foreach (var p in subset)
  {
    Console.WriteLine(p.ToString());
  }
}
```

虽然升序是默认的，但你可以使用 `ascending` 运算符来明确你的意图。

```
var subset = from p in products orderby p.Name ascending select p;
```

如果你想以降序获取项目，可以通过 `descending` 运算符来实现。

```
var subset = from p in products orderby p.Name descending select p;
```

### LINQ 作为更好的维恩图工具

`Enumerable` 类支持一组扩展方法，允许你使用两个（或更多）LINQ 查询作为基础来查找数据的并集、差集、连接和交集。首先，考虑 `Except()` 扩展方法，它将返回一个包含两个容器之间差异的 LINQ 结果集，在本例中，差异值是 `Yugo`：

```
static void DisplayDiff()
{
  List<string> myCars = new List<String> {"Yugo", "Aztec", "BMW"};
  List<string> yourCars = new List<String>{"BMW", "Saab", "Aztec" };

var carDiff =(from c in myCars select c)
    .Except(from c2 in yourCars select c2);

Console.WriteLine("Here is what you don’t have, but I do:");
  foreach (string s in carDiff)
    Console.WriteLine(s); // 打印 Yugo。
}
```

`Intersect()` 方法将返回一个包含一组容器中共同数据项的结果集。例如，以下方法返回序列 `Aztec` 和 `BMW`：

```
static void DisplayIntersection()
{
  List<string> myCars = new List<String> { "Yugo", "Aztec", "BMW" };
  List<string> yourCars = new List<String> { "BMW", "Saab", "Aztec" };

// 获取共同成员。
  var carIntersect = (from c in myCars select c)
    .Intersect(from c2 in yourCars select c2);

Console.WriteLine("Here is what we have in common:");
  foreach (string s in carIntersect)
    Console.WriteLine(s); // 打印 Aztec 和 BMW。
}
```

正如你所料，`Union()` 方法返回一个包含一批 LINQ 查询中所有成员的结果集。与任何正常的并集一样，如果某个共同成员出现多次，你不会找到重复的值。因此，以下方法将打印出值 `Yugo`、`Aztec`、`BMW` 和 `Saab`：

```
static void DisplayUnion()
{
  List<string> myCars = new List<String> { "Yugo", "Aztec", "BMW" };
  List<string> yourCars = new List<String> { "BMW", "Saab", "Aztec" };

// 获取这些容器的并集。
  var carUnion = (from c in myCars select c)
  .Union(from c2 in yourCars select c2);

Console.WriteLine("Here is everything:");
  foreach (string s in carUnion)
    Console.WriteLine(s); // 打印所有共同成员。
}
```

最后，`Concat()` 扩展方法返回一个 LINQ 结果集的直接连接结果。例如，以下方法打印出结果 `Yugo`、`Aztec`、`BMW`、`BMW`、`Saab` 和 `Aztec`：

```
static void DisplayConcat()
{
  List<string> myCars = new List<String> { "Yugo", "Aztec", "BMW" };
  List<string> yourCars = new List<String> { "BMW", "Saab", "Aztec" };
```



```csharp
var carConcat = (from c in myCars select c)
    .Concat(from c2 in yourCars select c2);

// 输出：
// Yugo Aztec BMW BMW Saab Aztec.
foreach (string s in carConcat)
    Console.WriteLine(s);
```

### 去除重复项

当你调用 `Concat()` 扩展方法时，最终获取的结果中很可能会出现重复条目，这在某些情况下可能正是你想要的。然而，在其他情况下，你可能希望去除数据中的重复条目。为此，只需调用 `Distinct()` 扩展方法，如下所示：

```csharp
static void DisplayConcatNoDups()
{
    List<string> myCars = new List<String> { "Yugo", "Aztec", "BMW" };
    List<string> yourCars = new List<String> { "BMW", "Saab", "Aztec" };

    var carConcat = (from c in myCars select c)
        .Concat(from c2 in yourCars select c2);

    // 输出：
    // Yugo Aztec BMW BMW Saab Aztec.
    foreach (string s in carConcat.Distinct())
        Console.WriteLine(s);
}
```

### LINQ 聚合操作

LINQ 查询也可以设计为对结果集执行各种聚合操作。`Count()` 扩展方法就是这样一个聚合示例。其他可能性包括使用 `Enumerable` 类的 `Max()`、`Min()`、`Average()` 或 `Sum()` 成员来获取值的平均值、最大值、最小值或总和。以下是一个简单示例：

```csharp
static void AggregateOps()
{
    double[] winterTemps = { 2.0, -21.3, 8, -4, 0, 8.2 };

    // 各种聚合示例。
    Console.WriteLine("最高温度: {0}",
        (from t in winterTemps select t).Max());

    Console.WriteLine("最低温度: {0}",
        (from t in winterTemps select t).Min());

    Console.WriteLine("平均温度: {0}",
        (from t in winterTemps select t).Average());

    Console.WriteLine("温度总和: {0}",
        (from t in winterTemps select t).Sum());
}
```

这些示例应该能让你充分掌握构建 LINQ 查询表达式的过程。虽然还有一些你尚未了解的运算符，但在后续学习相关 LINQ 技术时，你将会看到更多示例。为了结束你对 LINQ 的初步了解，本章剩余部分将深入探讨 C# LINQ 查询运算符与底层对象模型之间的细节。

![Image](img/image01664.jpeg) **源代码** `FunWithLinqExpressions` 项目位于 `Chapter 12` 子目录中。

### LINQ 查询语句的内部表示

至此，你已经了解了使用各种 C# 查询运算符（例如 `from`、`in`、`where`、`orderby` 和 `select`）构建查询表达式的过程。同时，你也发现 LINQ to Objects API 的某些功能只能通过调用 `Enumerable` 类的扩展方法来访问。然而，事实是，在编译时，C# 编译器实际上会将所有 C# LINQ 运算符转换为对 `Enumerable` 类方法的调用。

`Enumerable` 的许多方法在设计时都要求将委托作为参数。特别是，许多方法需要一个名为 `Func<>` 的泛型委托，你在第 9 章学习泛型委托时已经接触过它。以 `Enumerable` 的 `Where()` 方法为例，当你使用 C# 的 `where` LINQ 查询运算符时，编译器会为你调用该方法。

```csharp
// Enumerable.Where<T>() 方法的重载版本。
// 注意第二个参数的类型是 System.Func<>。
public static IEnumerable<TSource> Where<TSource>(this IEnumerable<TSource> source,
     System.Func<TSource,int,bool> predicate)

public static IEnumerable<TSource> Where<TSource>(this IEnumerable<TSource> source,
     System.Func<TSource,bool> predicate)
```

`Func<>` 委托（顾名思义）代表了一个给定函数的模式，该函数最多可包含 16 个参数和一个返回值。如果你使用 Visual Studio 对象浏览器查看此类型，你会注意到 `Func<>` 委托的各种形式。示例如下：

```csharp
// Func<> 委托的各种格式。
public delegate TResult Func<T1,T2,T3,T4,TResult>(T1 arg1, T2 arg2, T3 arg3, T4 arg4)

public delegate TResult Func<T1,T2,T3,TResult>(T1 arg1, T2 arg2, T3 arg3)

public delegate TResult Func<T1,T2,TResult>(T1 arg1, T2 arg2)

public delegate TResult Func<T1,TResult>(T1 arg1)

public delegate TResult Func<TResult>()
```

鉴于 `System.Linq.Enumerable` 的许多成员都要求将委托作为输入，因此在调用它们时，你可以手动创建一个新的委托类型并编写必要的目标方法，使用 C# 匿名方法，或者定义一个合适的 lambda 表达式。无论采用哪种方法，最终结果都是相同的。

虽然使用 C# LINQ 查询运算符无疑是构建 LINQ 查询表达式最简单的方法，但让我们逐一探讨这些可能的方法，以便你了解 C# 查询运算符与底层 `Enumerable` 类型之间的联系。

### 使用查询运算符构建查询表达式（回顾）

首先，创建一个名为 `LinqUsingEnumerable` 的新控制台应用程序项目。`Program` 类将定义一系列静态辅助方法（每个方法都在 `Main()` 方法中调用），以说明构建 LINQ 查询表达式的各种方式。

第一个方法 `QueryStringsWithOperators()` 提供了构建查询表达式最直接的方式，与本章前面 `LinqOverArray` 示例中显示的代码相同。

```csharp
static void QueryStringWithOperators()
{
    Console.WriteLine("***** 使用查询运算符 *****");

    string[] currentVideoGames = {"Morrowind", "Uncharted 2",
        "Fallout 3", "Daxter", "System Shock 2"};

    var subset = from game in currentVideoGames
                   where game.Contains(" ") orderby game select game;

    foreach (string s in subset)
        Console.WriteLine("项目: {0}", s);
}
```

使用 C# 查询运算符构建查询表达式的明显好处是，`Func<>` 委托和对 `Enumerable` 类型的调用都被隐藏起来，因为这是 C# 编译器的工作。可以肯定地说，使用各种查询运算符（`from`、`in`、`where` 或 `orderby`）构建 LINQ 表达式是最常见且最直接的方法。

