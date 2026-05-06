# 第 11 章

![image](img/image01666.jpeg)

## 高级 C# 语言特性

在本章中，你将通过研究一些更高级的主题来加深对 C# 编程语言的理解。首先，你将学习如何实现和使用*索引器方法*。这种 C# 机制使你能够构建自定义类型，这些类型使用类似数组的语法提供对内部子项的访问。在学习了如何构建索引器方法之后，你将看到如何重载各种运算符（`+`、`-`、`<`、`>` 等），以及如何为你的类型创建自定义显式和隐式转换例程（并且你将了解为什么可能需要这样做）。

接下来，你将研究与 LINQ 中心 API 一起工作时特别有用的主题（尽管你可以在 LINQ 上下文之外使用它们）——特别是扩展方法和匿名类型。

最后，你将学习如何创建一个“不安全”的代码上下文来直接操作非托管指针。虽然可以肯定地说，在 C# 应用程序中使用指针是一种相当不常见的活动，但了解如何操作在涉及复杂互操作场景的某些情况下可能会有所帮助。

### 理解索引器方法

作为程序员，你当然熟悉使用索引运算符（`[]`）访问简单数组内包含的各个项的过程。示例如下：

```
static void Main(string[] args)
{
  // Loop over incoming command-line arguments
  // using index operator.
  for(int i = 0; i < args.Length; i++)
    Console.WriteLine("Args: {0}", args[i]);

// Declare an array of local integers.
  int[] myInts = { 10, 9, 100, 432, 9874};

// Use the index operator to access each element.
  for(int j = 0; j < myInts.Length; j++)
    Console.WriteLine("Index {0} = {1} ", j, myInts[j]);
  Console.ReadLine();
}
```

这段代码绝非什么重大新闻。然而，C# 语言提供了设计自定义类和结构的能力，这些类和结构可以通过定义*索引器方法*像标准数组一样被索引。当你创建自定义集合类（泛型或非泛型）时，这个特性最为有用。

在检查如何实现自定义索引器之前，让我们先看一个实际应用的例子。假设你已向第 9 章中开发的自定义`PersonCollection`类型（具体来说是`IssuesWithNonGenericCollections`项目）添加了对索引器方法的支持。虽然你尚未添加索引器，但请观察以下在名为`SimpleIndexer`的新控制台应用程序项目中的用法：

```
// Indexers allow you to access items in an array-like fashion.
class Program
{
  static void Main(string[] args)
  {
    Console.WriteLine("***** Fun with Indexers *****\n");

PersonCollection myPeople = new PersonCollection();

// Add objects with indexer syntax.
    myPeople[0] = new Person("Homer", "Simpson", 40);
    myPeople[1] = new Person("Marge", "Simpson", 38);
    myPeople[2] = new Person("Lisa", "Simpson", 9);
    myPeople[3] = new Person("Bart", "Simpson", 7);
    myPeople[4] = new Person("Maggie", "Simpson", 2);

// Now obtain and display each item using indexer.
    for (int i = 0; i < myPeople.Count; i++)
    {
      Console.WriteLine("Person number: {0}", i);
      Console.WriteLine("Name: {0} {1}",
        myPeople[i].FirstName, myPeople[i].LastName);
      Console.WriteLine("Age: {0}", myPeople[i].Age);
      Console.WriteLine();
    }
  }
}
```

如你所见，索引器允许你像操作标准数组一样操作内部子对象集合。现在关键问题是：你如何配置`PersonCollection`类（或任何自定义类或结构）来支持此功能？索引器表示为稍微修改过的 C# 属性定义。在其最简单的形式中，索引器是使用`this[]`语法创建的。以下是`PersonCollection`类所需的更新：

```
// Add the indexer to the existing class definition.
public class PersonCollection : IEnumerable
{
  private ArrayList arPeople = new ArrayList();

// Custom indexer for this class.
  public Person this[int index]
  {
    get { return (Person)arPeople[index]; }
    set { arPeople.Insert(index, value); }
  }
...
}
```

除了使用`this`关键字之外，索引器看起来就像任何其他 C# 属性声明。例如，`get`作用域的作用是将正确的对象返回给调用方。在这里，你通过将请求委托给`ArrayList`对象的索引器来实现这一点，因为该类也支持索引器。`set`作用域负责添加新的`Person`对象；这是通过调用`ArrayList`的`Insert()`方法来实现的。



索引器是另一种形式的语法糖，因为这种功能也可以通过“普通”的公共方法（如`AddPerson()`或`GetPerson()`）来实现。然而，当你在自定义集合类型上支持索引器方法时，它们能很好地融入.NET 基类库的体系结构中。

虽然构建自定义集合时创建索引器方法很常见，但请记住，泛型类型开箱即用地提供了此功能。考虑以下方法，它使用了一个`Person`对象的泛型`List<T>`。请注意，你可以直接使用`List<T>`的索引器。示例如下：

```csharp
static void UseGenericListOfPeople()
{
  List<Person> myPeople = new List<Person>();
  myPeople.Add(new Person("Lisa", "Simpson", 9));
  myPeople.Add(new Person("Bart", "Simpson", 7));

  // 使用索引器更改第一个人。
  myPeople[0] = new Person("Maggie", "Simpson", 2);

  // 现在使用索引器获取并显示每个项目。
  for (int i = 0; i < myPeople.Count; i++)
  {
    Console.WriteLine("人员编号: {0}", i);
    Console.WriteLine("姓名: {0} {1}", myPeople[i].FirstName,
      myPeople[i].LastName);
    Console.WriteLine("年龄: {0}", myPeople[i].Age);
    Console.WriteLine();
  }
}
```

![Image](img/image01664.jpeg) **源代码**  `SimpleIndexer` 项目位于 `Chapter 11` 子目录下。

## 使用字符串值进行索引

当前的`PersonCollection`类定义了一个索引器，允许调用者使用数值来标识子项。但请注意，这并不是索引器方法的要求。假设你更倾向于使用`System.Collections.Generic.Dictionary<TKey, TValue>`而不是`ArrayList`来包含`Person`对象。鉴于`Dictionary`类型允许使用键（例如人的名字）来访问包含的类型，你可以按如下方式定义索引器：

```csharp
public class PersonCollection : IEnumerable
{
  private Dictionary<string, Person> listPeople =
    new Dictionary<string, Person>();

  // 此索引器根据字符串索引返回一个 Person 对象。
  public Person this[string name]
  {
    get { return (Person)listPeople[name]; }
    set { listPeople[name] = value; }
  }
  public void ClearPeople()
  { listPeople.Clear(); }

  public int Count
  { get { return listPeople.Count; } }

  IEnumerator IEnumerable.GetEnumerator()
  { return listPeople.GetEnumerator(); }
}
```

调用者现在可以像下面这样与包含的`Person`对象进行交互：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** 索引器乐趣无穷 *****\n");

  PersonCollection myPeople = new PersonCollection();

  myPeople["Homer"] = new Person("Homer", "Simpson", 40);
  myPeople["Marge"] = new Person("Marge", "Simpson", 38);

  // 获取 "Homer" 并打印数据。
  Person homer = myPeople["Homer"];
  Console.WriteLine(homer.ToString());

  Console.ReadLine();
}
```

同样，如果你直接使用泛型`Dictionary<TKey, TValue>`类型，你将开箱即用地获得索引器方法功能，而无需构建一个支持字符串索引器的自定义非泛型类。然而，请务必理解，任何索引器的数据类型都将取决于支持集合类型允许调用者检索子项的方式。

![Image](img/image01664.jpeg) **源代码**  `StringIndexer` 项目位于 `Chapter 11` 子目录下。

## 重载索引器方法

请注意，索引器方法可以在单个类或结构上重载。因此，如果允许调用者使用数值索引*或*字符串值来访问子项是有意义的，你可以为单个类型定义多个索引器。举例来说，在 ADO.NET（.NET 的原生数据库访问 API）中，`DataSet`类支持一个名为`Tables`的属性，该属性返回一个强类型的`DataTableCollection`类型。事实证明，`DataTableCollection`定义了*三个*索引器来获取和设置`DataTable`对象——一个按序号位置，另外两个按友好的字符串名称和可选的包含命名空间，如下所示：

```csharp
public sealed class DataTableCollection : InternalDataCollectionBase
{
  ...
  // 重载的索引器！
  public DataTable this[int index] { get; }
  public DataTable this[string name] { get; }
  public DataTable this[string name, string tableNamespace] { get; }
}
```

基类库中的类型支持索引器方法是很常见的。因此请注意，即使你当前的项目不需要为你的类和结构构建自定义索引器，许多类型也已经支持这种语法。

## 多维索引器

你还可以创建接受多个参数的索引器方法。假设你有一个自定义集合，它将子项存储在二维数组中。如果是这种情况，你可以按如下方式定义索引器方法：

```csharp
public class SomeContainer
{
  private int[,] my2DintArray = new int[10, 10];

  public int this[int row, int column]
  {  /* 从二维数组中获取或设置值 */  }
}
```

同样，除非你正在构建一个高度风格化的自定义集合类，否则你不太需要构建多维索引器。然而，ADO.NET 再次展示了这种结构是多么有用。ADO.NET 的`DataTable`本质上是一个行和列的集合，很像一张方格纸或 Microsoft Excel 电子表格的通用结构。

虽然`DataTable`对象通常通过相关的“数据适配器”为你填充，但以下代码说明了如何手动创建一个包含三列（用于每条记录的名字、姓氏和年龄）的内存中`DataTable`。请注意，一旦你向`DataTable`添加了一行，你就可以使用多维索引器深入到第一行（也是唯一一行）的每一列。（如果你在跟着做，你需要将`System.Data`命名空间导入到你的代码文件中。）

```csharp
static void MultiIndexerWithDataTable()
{
  // 创建一个包含 3 列的简单 DataTable。
  DataTable myTable = new DataTable();
  myTable.Columns.Add(new DataColumn("FirstName"));
  myTable.Columns.Add(new DataColumn("LastName"));
  myTable.Columns.Add(new DataColumn("Age"));

  // 现在向表中添加一行。
  myTable.Rows.Add("Mel", "Appleby", 60);

  // 使用多维索引器获取第一行的详细信息。
  Console.WriteLine("名字: {0}", myTable.Rows[0][0]);
  Console.WriteLine("姓氏: {0}", myTable.Rows[0][1]);
  Console.WriteLine("年龄: {0}", myTable.Rows[0][2]);
}
```

请注意，你将从头开始深入探讨 ADO.NET，从第 21 章开始，所以如果前面的一些代码看起来不熟悉，请不要担心。这个例子的主要目的是说明索引器方法可以支持多个维度，并且如果使用得当，可以简化你在自定义集合中与包含的子对象进行交互的方式。

## 接口类型上的索引器定义

索引器可以在给定的.NET 接口类型上定义，以允许支持的类型提供自定义实现。以下是一个接口的简单示例，该接口定义了使用数值索引器获取字符串对象的协议：

```csharp
public interface IStringContainer
{
  string this[int index] { get; set; }
}
```

有了这个接口定义，任何实现此接口的类或结构现在都必须支持一个使用数值操作子项的读写索引器。以下是这样一个类的部分实现：


```class SomeClass : IStringContainer
{
  private List<string> myStrings = new List<string>();

  public string this[int index]
  {
    get { return myStrings[index]; }
    set { myStrings.Insert(index, value); }
  }
}
```

至此，本章的第一个主要主题已告一段落。接下来，我们将探讨一项语言特性，它允许你构建能够对 C# 固有运算符做出独特响应的自定义类或结构。下面，请允许我介绍*运算符重载*的概念。

## 理解运算符重载

与任何编程语言一样，C# 也有一套预定义的标记集，用于对固有类型执行基本操作。例如，你知道 `+` 运算符可以应用于两个整数，从而得到一个更大的整数。

```
// 对 int 类型使用 + 运算符。
int a = 100;
int b = 240;
int c = a + b; // c 现在为 340
```

同样，这并非什么重大新闻，但你是否曾停下来思考过，为什么同一个 `+` 运算符可以应用于大多数 C# 固有数据类型？例如，考虑以下代码：

```
// 对 string 类型使用 + 运算符。
string s1 = "Hello";
string s2 = " world!";
string s3 = s1 + s2;  // s3 现在为 "Hello world!"
```

本质上，`+` 运算符根据所提供的数据类型（此处为字符串或整数）以特定方式运行。当 `+` 运算符应用于数值类型时，结果是操作数的总和。然而，当 `+` 运算符应用于字符串类型时，结果是字符串拼接。

C# 语言赋予你构建自定义类和结构的能力，这些类和结构也能对同一组基本标记（例如 `+` 运算符）做出独特响应。虽然并非所有 C# 运算符都可以重载，但许多都可以，如表 11-1 所示。

表 11-1. C# 运算符的可重载性

| C# 运算符 | 可重载性 |
| --- | --- |
| `+`, `-`, `!`, `~`, `++`, `--`, `true`, `false` | 这些一元运算符可以重载。 |
| `+`, `-`, `*`, `/`, `%`, `&`, `&#124;`, `^`, `<<`, `>>` | 这些二元运算符可以重载。 |
| `==`, `!=`, `<`, `>`, `<=`, `>=` | 这些比较运算符可以重载。C# 要求“成对”的运算符（即 `<` 和 `>`、`<=` 和 `>=`、`==` 和 `!=`）必须一起重载。 |
| `[]` | `[]` 运算符不能重载。不过，正如本章前面所述，索引器构造提供了相同的功能。 |
| `()` | `()` 运算符不能重载。不过，正如本章后面所述，自定义转换方法提供了相同的功能。 |
| `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `&#124;=`, `^=`, `<<=`, `>>=` | 简写赋值运算符不能重载；但是，当你重载相关的二元运算符时，会自动获得它们。 |

### 重载二元运算符

为了说明重载二元运算符的过程，假设在一个名为 `OverloadedOps` 的新控制台应用程序项目中定义了以下简单的 `Point` 类：

```
// 只是一个简单的日常 C# 类。
public class Point
{
  public int X {get; set;}
  public int Y {get; set;}

  public Point(int xPos, int yPos)
  {
    X = xPos;
    Y = yPos;
  }

  public override string ToString()
  {
    return string.Format("[{0}, {1}]", this.X, this.Y);
  }
}
```

现在，从逻辑上讲，“相加”两个 `Point` 对象是有意义的。例如，如果将两个 `Point` 变量相加，应该会得到一个新的 `Point`，其 `X` 和 `Y` 值是两者之和。当然，从一个 `Point` 中减去另一个 `Point` 也可能很有用。理想情况下，你希望能够编写以下代码：

```
// 相加和相减两个点？
static void Main(string[] args)
{
  Console.WriteLine("***** 重载运算符的乐趣 *****\n");

  // 创建两个点。
  Point ptOne = new Point(100, 100);
  Point ptTwo = new Point(40, 40);
  Console.WriteLine("ptOne = {0}", ptOne);
  Console.WriteLine("ptTwo = {0}", ptTwo);

  // 将点相加得到一个更大的点？
  Console.WriteLine("ptOne + ptTwo: {0} ", ptOne + ptTwo);

  // 将点相减得到一个更小的点？
  Console.WriteLine("ptOne - ptTwo: {0} ", ptOne - ptTwo);
  Console.ReadLine();
}
```

然而，就你当前的 `Point` 类而言，你会收到编译时错误，因为 `Point` 类型不知道如何响应 `+` 或 `-` 运算符。为了让自定义类型能够对固有运算符做出独特响应，C# 提供了 `operator` 关键字，该关键字只能与 `static` 关键字结合使用。当你重载一个二元运算符（例如 `+` 和 `-`）时，通常需要传入两个与定义类类型相同的参数（在此示例中为 `Point`），如下面的代码更新所示：

```
// 一个更智能的 Point 类型。
public class Point
{
  ...
  // 重载运算符 +。
  public static Point operator + (Point p1, Point p2)
  {
    return new Point(p1.X + p2.X, p1.Y + p2.Y);
  }

  // 重载运算符 -。
  public static Point operator - (Point p1, Point p2)
  {
    return new Point(p1.X - p2.X, p1.Y - p2.Y);
  }
}
```

运算符 `+` 背后的逻辑很简单：基于传入的 `Point` 参数的字段之和返回一个新的 `Point` 对象。因此，当你编写 `pt1` + `pt2` 时，在底层可以想象为对静态运算符 `+` 方法进行了如下隐藏调用。

```
// 伪代码：Point p3 = Point.operator+ (p1, p2)
Point p3 = p1 + p2;
```

同样，`p1` – `p2` 映射到以下内容：

```
// 伪代码：Point p4 = Point.operator- (p1, p2)
Point p4 = p1 - p2;
```

经过此更新，你的程序现在可以编译了，并且你会发现能够对 `Point` 对象进行加法和减法运算，如下面的输出所示：

```
ptOne = [100, 100]
ptTwo = [40, 40]
ptOne + ptTwo: [140, 140]
ptOne - ptTwo: [60, 60]
```

重载二元运算符时，并不要求传入两个相同类型的参数。如果合理，其中一个参数可以不同。例如，下面是一个重载的运算符 `+`，它允许调用者获得一个基于数值调整的新 `Point`：

```
public class Point
{
  ...
  public static Point operator + (Point p1, int change)
  {
    return new Point(p1.X + change, p1.Y + change);
  }

  public static Point operator + (int change, Point p1)
  {
    return new Point(p1.X + change, p1.Y + change);
  }
}
```

请注意，如果你希望参数可以按任意顺序传递，则需要*同时*提供这两个版本的方法（即，你不能只定义其中一个方法，然后期望编译器自动支持另一个）。现在，你可以像下面这样使用这些新版本的运算符 `+`：

```
// 输出 [110, 110]。
Point biggerPoint = ptOne + 10;
Console.WriteLine("ptOne + 10 = {0}", biggerPoint);

// 输出 [120, 120]。
Console.WriteLine("10 + biggerPoint = {0}", 10 + biggerPoint);
Console.WriteLine();
```

### 那么 `+=` 和 `-=` 运算符呢？

如果你是从 C++ 背景转到 C#，可能会对无法重载简写赋值运算符（`+=`、`-=` 等）感到遗憾。别担心。在 C# 中，如果某个类型重载了相关的二元运算符，简写赋值运算符会自动模拟出来。因此，鉴于 `Point` 结构已经重载了 `+` 和 `-` 运算符，你可以编写以下代码：

```
// 重载二元运算符会自动获得简写运算符。
static void Main(string[] args)
{
  ...
  // 自动获得的 +=
  Point ptThree = new Point(90, 5);
  Console.WriteLine("ptThree = {0}", ptThree);
  Console.WriteLine("ptThree += ptTwo: {0}", ptThree += ptTwo);

  // 自动获得的 -=
  Point ptFour = new Point(0, 500);
  Console.WriteLine("ptFour = {0}", ptFour);
  Console.WriteLine("ptFour -= ptThree: {0}", ptFour -= ptThree);
  Console.ReadLine();
}
```

### 重载一元运算符


C# 还允许你重载各种一元运算符，例如 `++` 和 `--`。重载一元运算符时，也必须将 `static` 关键字与 `operator` 关键字一起使用；不过，在这种情况下，你只需传入一个与定义类/结构体类型相同的单一参数。例如，如果你用以下重载运算符更新 `Point`：

```
public class Point
{
...
  // 将传入 Point 的 X/Y 值加 1。
  public static Point operator ++(Point p1)
  {
    return new Point(p1.X+1, p1.Y+1);
  }

// 将传入 Point 的 X/Y 值减 1。
  public static Point operator --(Point p1)
  {
    return new Point(p1.X-1, p1.Y-1);
  }
}
```

你就可以像这样递增和递减 `Point` 的 `x` 和 `y` 值：

```
static void Main(string[] args)
{
...
  // 对 Point 应用 ++ 和 -- 一元运算符。
  Point ptFive = new Point(1, 1);
  Console.WriteLine("++ptFive = {0}", ++ptFive);  // [2, 2]
  Console.WriteLine("--ptFive = {0}", --ptFive);  // [1, 1]

// 以后置递增/递减的方式应用相同的运算符。
  Point ptSix = new Point(20, 20);
  Console.WriteLine("ptSix++ = {0}", ptSix++);  // [20, 20]
  Console.WriteLine("ptSix-- = {0}", ptSix--);  // [21, 21]
  Console.ReadLine();
}
```

请注意，在前面的代码示例中，你以两种不同的方式应用了自定义的 `++` 和 `--` 运算符。在 C++ 中，可以分别重载前置和后置的递增/递减运算符。这在 C# 中是不可能的。然而，递增/递减的返回值会自动“正确”处理，无需额外工作（即，对于重载的 `++` 运算符，`pt++` 在表达式中的值是未修改的对象的值，而 `++pt` 则是在表达式中使用之前应用新值）。

### 重载相等运算符

你可能还记得第 6 章的内容，`System.Object.Equals()` 可以被重写，以对引用类型执行基于值（而非基于引用）的比较。如果你选择重写 `Equals()`（以及通常相关的 `System.Object.GetHashCode()` 方法），那么重载相等运算符（`==` 和 `!=`）就很简单了。为了说明，这里是更新后的 `Point` 类型：

```
// 这个版本的 Point 也重载了 == 和 != 运算符。
public class Point
{
...
  public override bool Equals(object o)
  {
    return o.ToString() == this.ToString();
  }

public override int GetHashCode()
  {
    return this.ToString().GetHashCode();
  }

// 现在让我们重载 == 和 != 运算符。
  public static bool operator ==(Point p1, Point p2)
  {
    return p1.Equals(p2);
  }

public static bool operator !=(Point p1, Point p2)
  {
    return !p1.Equals(p2);
  }
}
```

请注意，`operator ==` 和 `operator !=` 的实现只是简单地调用了重写的 `Equals()` 方法来完成大部分工作。鉴于此，你现在可以像下面这样使用你的 `Point` 类：

```
// 使用重载的相等运算符。
static void Main(string[] args)
{
...
  Console.WriteLine("ptOne == ptTwo : {0}", ptOne == ptTwo);
  Console.WriteLine("ptOne != ptTwo : {0}", ptOne != ptTwo);
  Console.ReadLine();
}
```

如你所见，使用广为人知的 `==` 和 `!=` 运算符来比较两个对象，比调用 `Object.Equals()` 要直观得多。如果你为某个类重载了相等运算符，请记住 C# 要求如果你重写了 `==` 运算符，则*必须*也重写 `!=` 运算符（如果你忘记了，编译器会提醒你）。

### 重载比较运算符

在第 8 章中，你学习了如何实现 `IComparable` 接口来比较两个相似对象之间的关系。实际上，你也可以为同一个类重载比较运算符（`<`、`>`、`<=` 和 `>=`）。与相等运算符一样，C# 要求如果你重载了 `<`，则必须也重载 `>`。`<=` 和 `>=` 运算符也是如此。如果 `Point` 类型重载了这些比较运算符，对象用户就可以像下面这样比较 `Point` 对象：

```
// 使用重载的 < 和 > 运算符。
static void Main(string[] args)
{
...
  Console.WriteLine("ptOne < ptTwo : {0}", ptOne < ptTwo);
  Console.WriteLine("ptOne > ptTwo : {0}", ptOne > ptTwo);
  Console.ReadLine();
}
```

假设你已经实现了 `IComparable` 接口（或者更好的泛型版本），重载比较运算符就很简单了。以下是更新后的类定义：

```
// Point 也可以使用比较运算符进行比较。
public class Point : IComparable<Point>
{
...
  public int CompareTo(Point other)
  {
    if (this.X > other.X && this.Y > other.Y)
      return 1;
    if (this.X < other.X && this.Y < other.Y)
      return -1;
    else
      return 0;
  }

public static bool operator <(Point p1, Point p2)
  { return (p1.CompareTo(p2) < 0); }

public static bool operator >(Point p1, Point p2)
  { return (p1.CompareTo(p2) > 0); }

public static bool operator <=(Point p1, Point p2)
  { return (p1.CompareTo(p2) <= 0); }

public static bool operator >=(Point p1, Point p2)
  { return (p1.CompareTo(p2) >= 0); }
}
```

### 关于运算符重载的最终思考

如你所见，C# 提供了构建类型的能力，这些类型可以对各种内在的、广为人知的运算符做出独特的响应。现在，在你着手改造所有类以支持此类行为之前，必须确保你即将重载的运算符在宏观世界中具有某种逻辑意义。

例如，假设你为 `MiniVan` 类重载了乘法运算符。将两个 `MiniVan` 对象相乘到底意味着什么？没什么意义。事实上，团队成员看到下面这种 `MiniVan` 对象的使用方式会感到困惑：

```
// 嗯？！这太不直观了...
MiniVan newVan = myVan * yourVan;
```

通常，只有在构建原子数据类型时，重载运算符才有用。文本、点、矩形、分数和六边形是运算符重载的良好候选。人、经理、汽车、数据库连接和网页则不是。作为经验法则，如果重载的运算符使用户*更难*理解类型的功能，那就不要这样做。请明智地使用此功能。

![Image](img/image01664.jpeg) **源代码**  `OverloadedOps` 项目位于第 11 章子目录中。

## 理解自定义类型转换

现在让我们探讨一个与运算符重载密切相关的主题：自定义类型转换。为了给讨论奠定基础，让我们快速回顾一下数值数据与相关类类型之间显式和隐式转换的概念。

### 回顾：数值转换

就内在的数值类型（`sbyte`、`int`、`float` 等）而言，当你试图将较大的值存储在较小的容器中时，需要*显式转换*，因为这可能导致数据丢失。基本上，这是你告诉编译器的方式：“别管我，我知道我在做什么。”相反，当你试图将较小的类型放入不会导致数据丢失的目标类型时，*隐式转换*会自动发生。

```
static void Main()
{
  int a = 123;
  long b = a;       // 从 int 到 long 的隐式转换。
  int c = (int) b;  // 从 long 到 int 的显式转换。
}
```

### 回顾：相关类类型之间的转换




如第 6 章所示，类类型可以通过经典继承（“is-a”关系）相关联。在这种情况下，C#转换过程允许你在类层次结构中进行向上和向下转换。例如，派生类总是可以隐式转换为基类型。但是，如果你想将基类类型存储在派生变量中，则必须执行显式转换，如下所示：

```
// Two related class types.
class Base{}
class Derived : Base{}

class Program
{
  static void Main(string[] args)
  {
    // Implicit cast between derived to base.
    Base myBaseType;
    myBaseType = new Derived();

    // Must explicitly cast to store base reference
    // in derived type.
    Derived myDerivedType = (Derived)myBaseType;
  }
}
```

这种显式转换之所以有效，是因为`Base`和`Derived`类通过经典继承相关联。但是，如果你有两个位于*不同层次结构*中且没有公共父类（除了`System.Object`）的类类型需要进行转换，该怎么办？由于它们不通过经典继承相关联，典型的转换操作无法提供帮助（而且你会收到编译器错误！）。

与此相关，考虑值类型（结构）。假设你有两个名为`Square`和`Rectangle`的.NET 结构。由于结构不能利用经典继承（因为它们总是密封的），你无法在这些看似相关的类型之间进行自然转换。

虽然你可以在结构中创建辅助方法（例如`Rectangle.ToSquare()`），但 C#允许你构建自定义转换例程，使你的类型能够响应`()`转换运算符。因此，如果你正确配置了结构，你将能够使用以下语法在它们之间进行显式转换：

```
// Convert a Rectangle to a Square!
Rectangle rect;
rect.Width = 3;
rect.Height = 10;
Square sq = (Square)rect;
```

### 创建自定义转换例程

首先创建一个名为`CustomConversions`的新控制台应用程序项目。C#提供了两个关键字`explicit`和`implicit`，你可以使用它们来控制类型在尝试转换时的响应方式。假设你有以下结构定义：

```
public struct Rectangle
{
  public int Width {get; set;}
  public int Height {get; set;}

  public Rectangle(int w, int h) : this()
  {
    Width = w; Height = h;
  }

  public void Draw()
  {
    for (int i = 0; i < Height; i++)
    {
      for (int j = 0; j < Width; j++)
      {
        Console.Write("*");
      }
      Console.WriteLine();
    }
  }

  public override string ToString()
  {
    return string.Format("[Width = {0}; Height = {1}]",
      Width, Height);
  }
}

public struct Square
{
  public int Length {get; set;}
  public Square(int l) : this()
  {
    Length = l;
  }

  public void Draw()
  {
    for (int i = 0; i < Length; i++)
    {
      for (int j = 0; j < Length; j++)
      {
        Console.Write("*");
      }
      Console.WriteLine();
    }
  }

  public override string ToString()
  { return string.Format("[Length = {0}]", Length); }

  // Rectangles can be explicitly converted
  // into Squares.
  public static explicit operator Square(Rectangle r)
  {
    Square s = new Square();
    s.Length = r.Height;
    return s;
  }
}
```

![Image](img/image01664.jpeg) **注意** 你会注意到在`Square`和`Rectangle`的构造函数中，我显式地链接到了默认构造函数。原因是，如果你有一个使用自动属性语法的结构（就像这里一样），必须显式调用默认构造函数（从所有自定义构造函数中）来初始化私有支持字段（例如，如果结构有任何额外的字段/属性，这个默认构造函数会将这些字段初始化为默认值）。是的，这是 C#的一个古怪规则，但毕竟，这是一个高级主题章节。

请注意，`Square`类型的这个迭代定义了一个显式转换运算符。就像重载运算符的过程一样，转换例程使用 C#的`operator`关键字，结合`explicit`或`implicit`关键字，并且必须定义为`static`。传入的参数是你正在*从*其转换的实体，而运算符类型是你正在*转换到*的实体。

在这种情况下，假设一个正方形（一种所有边等长的几何图形）可以从矩形的高度获得。因此，你可以自由地将`Rectangle`转换为`Square`，如下所示：

```
static void Main(string[] args)
{
  Console.WriteLine("***** Fun with Conversions *****\n");
  // Make a Rectangle.
  Rectangle r = new Rectangle(15, 4);
  Console.WriteLine(r.ToString());
  r.Draw();

  Console.WriteLine();

  // Convert r into a Square,
  // based on the height of the Rectangle.
  Square s = (Square)r;
  Console.WriteLine(s.ToString());
  s.Draw();
  Console.ReadLine();
}
```

你可以看到以下输出：

```
***** Fun with Conversions *****

[Width = 15; Height = 4]

***************
***************
***************
***************

[Length = 4]
****
****
****
****
```

虽然在同一个作用域内将`Rectangle`转换为`Square`可能不是很有用，但假设你有一个设计为接受`Square`参数的函数。

```
// This method requires a Square type.
static void DrawSquare(Square sq)
{
  Console.WriteLine(sq.ToString());
  sq.Draw();
}
```

使用`Square`类型上的显式转换操作，你现在可以传入`Rectangle`类型进行处理，使用显式转换，如下所示：

```
static void Main(string[] args)
{
...
  // Convert Rectangle to Square to invoke method.
  Rectangle rect = new Rectangle(10, 5);
  DrawSquare((Square)rect);
  Console.ReadLine();
}
```

## `Square`类型的其他显式转换

既然你可以显式地将`Rectangle`转换为`Square`，让我们检查一些额外的显式转换。鉴于正方形在所有边上都是对称的，提供一个显式转换例程，允许调用者从整数类型转换为`Square`（当然，其边长等于传入的整数）可能会很有用。同样，如果你更新`Square`，使得调用者可以*从*`Square`转换为`int`，会怎么样？以下是调用逻辑：

```
static void Main(string[] args)
{
...
  // Converting an int to a Square.
  Square sq2 = (Square)90;
  Console.WriteLine("sq2 = {0}", sq2);

  // Converting a Square to an int.
  int side = (int)sq2;
  Console.WriteLine("Side length of sq2 = {0}", side);
  Console.ReadLine();
}
```

以下是`Square`类的更新：

```
public struct Square
{
...
  public static explicit operator Square(int sideLength)
  {
    Square newSq = new Square();
    newSq.Length = sideLength;
    return newSq;
  }

  public static explicit operator int (Square s)
  {return s.Length;}
}
```

老实说，从`Square`转换为整数可能不是最直观（或最有用）的操作（毕竟，你可能只需将这些值传递给构造函数）。然而，它确实指出了关于自定义转换例程的一个重要事实：编译器不关心你转换到什么或从什么转换，只要你编写了语法正确的代码。

因此，就像重载运算符一样，仅仅因为你*可以*为给定类型创建显式转换操作，并不意味着你*应该*这样做。通常，这种技术在你创建.NET 结构类型时最有用，因为它们无法参与经典继承（其中转换是免费的）。

### 定义隐式转换例程

到目前为止，你已经创建了各种自定义*显式*转换操作。但是，以下*隐式*转换呢？

```
static void Main(string[] args)
{
...
  Square s3 = new Square();
  s3.Length = 83;
```



```csharp
// 尝试进行隐式转换？
Rectangle rect2 = s3;

Console.ReadLine();
```

这段代码无法编译，因为你尚未为 `Rectangle` 类型提供隐式转换例程。这里有一个关键点：如果在同一类型上定义的显式转换函数和隐式转换函数在返回类型或参数集上没有差异，那么这种定义是非法的。这看起来像是一个限制；然而，第二个关键点是：当一个类型定义了*隐式*转换例程时，调用者使用*显式*转换语法也是合法的！

感到困惑？为了澄清这一点，让我们使用 C# 的 `implicit` 关键字为 `Rectangle` 结构添加一个隐式转换例程（请注意，以下代码假设生成的 `Rectangle` 的宽度是通过将 `Square` 的边长乘以 2 计算得出的）：

```csharp
public struct Rectangle
{
...
  public static implicit operator Rectangle(Square s)
  {
    Rectangle r = new Rectangle();
    r.Height = s.Length;

    // 假设新 Rectangle 的宽度为
    // (Length x 2)。
    r.Width = s.Length * 2;
    return r;
  }
}
```

经过此更新，你现在可以在类型之间进行转换，如下所示：

```csharp
static void Main(string[] args)
{
...
  // 隐式转换 OK！
  Square s3 = new Square();
  s3.Length= 7;

  Rectangle rect2 = s3;
  Console.WriteLine("rect2 = {0}", rect2);

  // 显式转换语法仍然 OK！
  Square s4 = new Square();
  s4.Length = 3;
  Rectangle rect3 = (Rectangle)s4;

  Console.WriteLine("rect3 = {0}", rect3);
  Console.ReadLine();
}
```

至此，关于定义自定义转换例程的介绍就结束了。与重载运算符一样，请记住，这段语法只是“普通”成员函数的一种简写形式，因此它始终是可选的。然而，如果使用得当，自定义结构可以更自然地使用，因为它们可以被视为通过继承关联的真正类类型。

![Image](img/image01664.jpeg) **源代码**  `CustomConversions` 项目位于 `第 11 章` 子目录中。

## 理解扩展方法

.NET 3.5 引入了*扩展方法*的概念，它允许你向类或结构添加新方法或属性，而无需以任何直接方式修改原始类型。那么，这在哪些情况下会有帮助呢？请考虑以下可能性。

首先，假设你有一个已投入生产的给定类。随着时间的推移，很明显这个类应该支持一些新成员。如果你直接修改当前的类定义，就有可能破坏与使用它的旧代码库的向后兼容性，因为这些旧代码库可能不是用最新的类定义编译的。确保向后兼容性的一种方法是从现有父类创建一个新的派生类；然而，现在你需要维护两个类。众所周知，代码维护是软件工程师工作描述中最不吸引人的部分。

现在考虑这种情况。假设你有一个结构（或者可能是一个密封类），并且想要添加新成员，使其在你的系统中能够多态地运行。由于结构和密封类无法被继承，你唯一的选择就是将成员添加到该类型中，这又会带来破坏向后兼容性的风险！

使用扩展方法，你可以在不创建子类且不直接修改类型的情况下修改类型。可以肯定的是，这种技术本质上是一种障眼法。只有当扩展方法被引用到当前项目中时，新功能才会提供给该类型。

### 定义扩展方法

在定义扩展方法时，第一个限制是它们必须定义在静态类中（参见第 5 章），因此，每个扩展方法都必须使用 `static` 关键字声明。第二点是，所有扩展方法都是通过在所讨论方法的第一个（且仅第一个）参数上使用 `this` 关键字作为修饰符来标记的。这个“由 this 限定的”参数代表被扩展的项。

为了说明这一点，创建一个名为 `ExtensionMethods` 的新控制台应用程序项目。现在，假设你正在编写一个名为 `MyExtensions` 的类，该类定义了两个扩展方法。第一个方法允许任何 `object` 使用一个名为 `DisplayDefiningAssembly()` 的新方法，该方法利用 `System.Reflection` 命名空间中的类型来显示包含该类型的程序集的名称。

![Image](img/image01664.jpeg) **注意**  你将在第 15 章中正式学习反射 API。如果你不熟悉这个主题，只需理解反射允许你在运行时发现程序集、类型和类型成员的结构。

第二个扩展方法名为 `ReverseDigits()`，它允许任何 `int` 获取其自身的一个新版本，其中数值被逐位反转。例如，如果一个值为 1234 的整数调用了 `ReverseDigits()`，则返回的整数被设置为 4321。请考虑以下类实现（如果你在跟着做，请确保导入了 `System.Reflection` 命名空间）：

```csharp
static class MyExtensions
{
  // 此方法允许任何对象显示其定义所在的程序集。
  public static void DisplayDefiningAssembly(this object obj)
  {
    Console.WriteLine("{0} lives here: => {1}\n", obj.GetType().Name,
      Assembly.GetAssembly(obj.GetType()).GetName().Name);
  }

  // 此方法允许任何整数反转其数字。
  // 例如，56 将返回 65。
  public static int ReverseDigits(this int i)
  {
    // 将整数转换为字符串，然后
    // 获取所有字符。
    char[] digits = i.ToString().ToCharArray();

    // 现在反转数组中的项。
    Array.Reverse(digits);

    // 放回字符串中。
    string newDigits = new string(digits);

    // 最后，将修改后的字符串作为整数返回。
    return int.Parse(newDigits);
  }
}
```

再次注意，每个扩展方法的第一个参数在定义参数类型之前是如何用 `this` 关键字限定的。扩展方法的第一个参数始终代表被扩展的类型。鉴于 `DisplayDefiningAssembly()` 的原型被设计为扩展 `System.Object`，现在每个类型都拥有了这个新成员，因为 `Object` 是 .NET 平台中所有类型的父类。然而，`ReverseDigits()` 的原型被设计为仅扩展整数类型；因此，如果任何非整数的类型尝试调用此方法，你将收到编译时错误。

![Image](img/image01664.jpeg) **注意**  请理解，一个给定的扩展方法可以有多个参数，但*只有*第一个参数可以用 `this` 限定。其他参数将被视为供方法使用的普通传入参数。

### 调用扩展方法

既然你已经有了这些扩展方法，请考虑以下 `Main()` 方法，它将扩展方法应用于基类库中的各种类型：

```csharp
static void Main(string[] args)
{
  Console.WriteLine("***** 扩展方法乐趣多 *****\n");

  // int 类型获得了新身份！
  int myInt = 12345678;
  myInt.DisplayDefiningAssembly();

  // DataSet 也是！
  System.Data.DataSet d = new System.Data.DataSet();
  d.DisplayDefiningAssembly();

  // SoundPlayer 也是！
  System.Media.SoundPlayer sp = new System.Media.SoundPlayer();
  sp.DisplayDefiningAssembly();
```



```csharp
// 使用新的整数功能。
Console.WriteLine("myInt 的值: {0}", myInt);
Console.WriteLine("myInt 反转后的数字: {0}", myInt.ReverseDigits());

Console.ReadLine();
```

以下是输出结果：

```
***** 扩展方法之趣 *****

Int32 所在位置： => mscorlib

DataSet 所在位置： => System.Data

SoundPlayer 所在位置： => System

myInt 的值：12345678
myInt 反转后的数字：87654321
```

### 导入扩展方法

当你定义一个包含扩展方法的类时，它无疑会被定义在一个 .NET 命名空间内。如果这个命名空间与使用扩展方法的命名空间不同，你就需要使用预期的 C# `using` 关键字。一旦你这样做，你的代码文件就可以访问被扩展类型的所有扩展方法。这一点很重要，请务必记住，因为如果你没有显式导入正确的命名空间，这些扩展方法对于该 C# 代码文件来说是不可用的。

实际上，尽管扩展方法表面上看起来是全局性的，但它们实际上仅限于定义它们的命名空间或导入它们的命名空间。因此，如果你将 `MyExtensions` 类包装到一个名为 `MyExtensionMethods` 的命名空间中，如下所示：

```csharp
namespace MyExtensionMethods
{
    static class MyExtensions
    {
        ...
    }
}
```

项目中的其他命名空间需要显式导入 `MyExtensionMethods` 命名空间，才能获得你的类所定义的扩展方法。

![Image](img/image01664.jpeg) **注意** 通常的做法不仅是将扩展方法隔离到一个专用的 .NET 命名空间中，还要隔离到一个专用的类库中。这样，新的应用程序可以通过显式引用正确的库并导入命名空间来“选择加入”扩展。第 14 章将详细讲解如何构建和使用自定义的 .NET 类库。

### 扩展方法的 IntelliSense

鉴于扩展方法并非字面意义上定义在被扩展的类型上，在检查现有代码库时，你确实可能会感到困惑。例如，假设你导入了一个命名空间，其中包含由团队成员编写的一些扩展方法。当你编写代码时，你可能会创建一个扩展类型的变量，应用点运算符，然后发现几十个不属于原始类定义的新方法！

幸运的是，Visual Studio 的 IntelliSense 机制会标记所有扩展方法，如图 11-1 所示。

![9781484213339_Fig11-01.jpg](img/image01726.jpeg)

图 11-1. 扩展方法的 IntelliSense

任何被这样标记的方法都是一个友好的提醒，表明该方法是通过扩展方法在原始类定义之外定义的。

![Image](img/image01664.jpeg) **源代码** `ExtensionMethods` 项目可以在`第 11 章`子目录中找到。

### 扩展实现特定接口的类型

到目前为止，你已经了解了如何通过扩展方法为类（以及间接地，遵循相同语法的结构）添加新功能。还可以定义一个扩展方法，该方法只能扩展实现了正确接口的类或结构。例如，你可以这样说：“如果一个类或结构实现了 `IEnumerable<T>`，那么该类型将获得以下新成员。”当然，你也可以要求一个类型支持任何接口，包括你自己的自定义接口。

为了说明这一点，创建一个名为 `InterfaceExtensions` 的新控制台应用程序项目。这里的目标是为任何实现了 `IEnumerable` 的类型添加一个新方法，这包括任何数组和许多非泛型集合类（回顾第 8 章，泛型 `IEnumerable<T>` 接口扩展了非泛型 `IEnumerable` 接口）。将以下扩展类添加到你的新项目中：

```csharp
static class AnnoyingExtensions
{
    public static void PrintDataAndBeep(this System.Collections.IEnumerable iterator)
    {
        foreach (var item in iterator)
        {
            Console.WriteLine(item);
            Console.Beep();
        }
    }
}
```

鉴于 `PrintDataAndBeep()` 方法可以被任何实现了 `IEnumerable` 的类或结构使用，你可以通过以下 `Main()` 方法进行测试：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** 扩展接口兼容类型 *****\n");

    // System.Array 实现了 IEnumerable!
    string[] data = { "哇", "这", "有点", "烦人", "但", "又", "以", "一种", "奇怪", "的", "方式", "有趣!" };
    data.PrintDataAndBeep();

    Console.WriteLine();

    // List<T> 实现了 IEnumerable!
    List<int> myInts = new List<int>() { 10, 15, 20 };
    myInts.PrintDataAndBeep();

    Console.ReadLine();
}
```

至此，我们对 C# 扩展方法的探讨就结束了。请记住，当你想要扩展一个类型的功能，但又不想为了多态的目的而创建子类（或者因为类型是密封的而无法创建子类）时，这个特定的语言特性会非常有用。正如你将在本书后面看到的，扩展方法在 LINQ API 中扮演着关键角色。事实上，你会看到在 LINQ API 中，最常被扩展的项之一就是实现了（惊喜！）泛型版本 `IEnumerable` 的类或结构。

![Image](img/image01664.jpeg) **源代码** `InterfaceExtension` 项目可以在`第 11 章`子目录中找到。

## 理解匿名类型

作为一名面向对象的程序员，你知道定义类来表示你试图建模的某个给定项目的状态和功能的好处。可以肯定的是，当你需要定义一个旨在跨项目重用、并通过一组方法、事件、属性和自定义构造函数提供大量功能的类时，创建一个新的 C# 类是常见的做法。

然而，有时你只想定义一个类来建模一组封装的（并且以某种方式相关的）数据点，而不需要任何关联的方法、事件或其他专门功能。此外，如果这个类型只被程序中的少数几个方法使用呢？当你完全清楚这个类只会在少数几个地方使用时，像下面这样定义一个完整的类定义会相当麻烦。为了强调这一点，以下是当你需要创建一个遵循典型基于值语义的“简单”数据类型时，你可能需要做的大致工作：

```csharp
class SomeClass
{
    // 定义一组私有成员变量...

    // 为每个成员变量创建属性...

    // 重写 ToString() 以考虑关键成员变量...

    // 重写 GetHashCode() 和 Equals() 以实现基于值的相等性...
}
```

正如你所见，这并不一定简单。你不仅需要编写相当多的代码，而且系统中又多了一个需要维护的类。对于像这样的临时数据，能够即时创建一个自定义数据类型会非常有用。例如，假设你需要构建一个接收一组传入参数的自定义方法。你想利用这些参数，在此方法作用域内创建一个新的数据类型。此外，你还想使用典型的 `ToString()` 方法快速打印出这些数据，或许还想使用 `System.Object` 的其他成员。你可以使用匿名类型语法来实现这一点。

### 定义匿名类型



当你定义匿名类型时，需要使用`var`关键字（参见第 3 章）结合对象初始化语法（参见第 5 章）。你必须使用`var`关键字，因为编译器会在编译时自动生成一个新的类定义（并且你在 C#代码中永远看不到这个类的名称）。初始化语法用于告诉编译器为新创建的类型创建私有支持字段和（只读）属性。

为了说明这一点，创建一个名为`AnonymousTypes`的新控制台应用程序项目。现在，向你的`Program`类中添加以下方法，该方法利用传入的参数数据动态组合一个新类型：

```csharp
static void BuildAnonType(string make, string color, int currSp)
{
    // 使用传入参数构建匿名类型
    var car = new { Make = make, Color = color, Speed = currSp };

    // 注意，现在你可以使用此类型获取属性数据！
    Console.WriteLine("You have a {0} {1} going {2} MPH",
        car.Color, car.Make, car.Speed);

    // 匿名类型对 System.Object 的每个虚方法都有自定义实现。例如：
    Console.WriteLine("ToString() == {0}", car.ToString());
}
```

你可以像预期的那样从`Main()`中调用此方法。但请注意，匿名类型也可以使用硬编码值创建，如下所示：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with Anonymous Types *****\n");

    // 创建一个表示汽车的匿名类型
    var myCar = new { Color = "Bright Pink", Make = "Saab", CurrentSpeed = 55 };

    // 现在显示颜色和品牌
    Console.WriteLine("My car is a {0} {1}.", myCar.Color, myCar.Make);

    // 现在调用我们的辅助方法，通过参数构建匿名类型
    BuildAnonType("BMW", "Black", 90);

    Console.ReadLine();
}
```

因此，在这一点上，只需理解匿名类型允许你以极小的开销快速建模数据的“形状”。这种技术不过是一种快速创建新数据类型的方式，它通过属性支持基本的封装，并根据基于值的语义运行。为了理解最后一点，让我们看看 C#编译器如何在编译时构建匿名类型，特别是它如何重写`System.Object`的成员。

### 匿名类型的内部表示

所有匿名类型都自动派生自`System.Object`，因此支持该基类提供的每个成员。鉴于此，你可以在隐式类型的`myCar`对象上调用`ToString()`、`GetHashCode()`、`Equals()`或`GetType()`。假设你的`Program`类定义了以下静态辅助函数：

```csharp
static void ReflectOverAnonymousType(object obj)
{
    Console.WriteLine("obj is an instance of: {0}", obj.GetType().Name);
    Console.WriteLine("Base class of {0} is {1}",
        obj.GetType().Name,
        obj.GetType().BaseType);
    Console.WriteLine("obj.ToString() == {0}", obj.ToString());
    Console.WriteLine("obj.GetHashCode() == {0}", obj.GetHashCode());
    Console.WriteLine();
}
```

现在假设你在`Main()`中调用此方法，并将`myCar`对象作为参数传入，如下所示：

```csharp
static void Main(string[] args)
{
    Console.WriteLine("***** Fun with Anonymous Types *****\n");

    // 创建一个表示汽车的匿名类型
    var myCar = new { Color = "Bright Pink", Make = "Saab", CurrentSpeed = 55 };

    // 反射编译器生成的内容
    ReflectOverAnonymousType(myCar);
    ...

    Console.ReadLine();
}
```

输出将类似于以下内容：

```
***** Fun with Anonymous Types *****

obj is an instance of: <>f__AnonymousType0`3
Base class of <>f__AnonymousType0`3 is System.Object
obj.ToString() = { Color = Bright Pink, Make = Saab, CurrentSpeed = 55 }
obj.GetHashCode() = -439083487
```

首先，请注意，在此示例中，`myCar`对象的类型是`<>f__AnonymousType0`3`（你的名称可能不同）。请记住，分配的类型名称完全由编译器决定，并且不能直接在 C#代码库中访问。

也许最重要的是，请注意使用对象初始化语法定义的每个名称-值对都映射到一个同名的只读属性和一个相应的私有只读支持字段。以下 C#代码近似于编译器生成的用于表示`myCar`对象的类（同样可以使用`ildasm.exe`验证）：

```csharp
internal sealed class <>f__AnonymousType0<<Color>j__TPar,
  <Make>j__TPar, <CurrentSpeed>j__TPar>
{
    // 只读字段
    private readonly <Color>j__TPar <Color>i__Field;
    private readonly <CurrentSpeed>j__TPar <CurrentSpeed>i__Field;
    private readonly <Make>j__TPar <Make>i__Field;

    // 默认构造函数
    public <>f__AnonymousType0(<Color>j__TPar Color,
        <Make>j__TPar Make, <CurrentSpeed>j__TPar CurrentSpeed);
    // 重写的方法
    public override bool Equals(object value);
    public override int GetHashCode();
    public override string ToString();

    // 只读属性
    public <Color>j__TPar Color { get; }
    public <CurrentSpeed>j__TPar CurrentSpeed { get; }
    public <Make>j__TPar Make { get; }
}
```

## `ToString()`和`GetHashCode()`的实现

所有匿名类型都自动派生自`System.Object`，并提供了`Equals()`、`GetHashCode()`和`ToString()`的重写版本。`ToString()`的实现只是从每个名称-值对构建一个字符串。示例如下：

```csharp
public override string ToString()
{
    StringBuilder builder = new StringBuilder();
    builder.Append("{ Color = ");
    builder.Append(this.<Color>i__Field);
    builder.Append(", Make = ");
    builder.Append(this.<Make>i__Field);
    builder.Append(", CurrentSpeed = ");
    builder.Append(this.<CurrentSpeed>i__Field);
    builder.Append(" }");
    return builder.ToString();
}
```

`GetHashCode()`的实现使用每个匿名类型的成员变量作为`System.Collections.Generic.EqualityComparer<T>`类型的输入来计算哈希值。使用此`GetHashCode()`实现，当且仅当两个匿名类型具有相同的属性集且这些属性被赋予了相同的值时，它们才会产生相同的哈希值。鉴于这种实现，匿名类型非常适合包含在`Hashtable`容器中。

### 匿名类型的相等性语义

虽然重写的`ToString()`和`GetHashCode()`方法的实现相当直接，但你可能想知道`Equals()`方法是如何实现的。例如，如果你定义了两个指定相同名称-值对的“匿名汽车”变量，这两个变量是否会被视为相等？为了直接查看结果，使用以下新方法更新你的`Program`类型：

```csharp
static void EqualityTest()
{
    // 创建两个具有相同名称/值对的匿名类
    var firstCar = new { Color = "Bright Pink", Make = "Saab", CurrentSpeed = 55 };
    var secondCar = new { Color = "Bright Pink", Make = "Saab", CurrentSpeed = 55 };

    // 使用 Equals() 时它们是否被视为相等？
    if (firstCar.Equals(secondCar))
        Console.WriteLine("Same anonymous object!");
    else
        Console.WriteLine("Not the same anonymous object!");

    // 使用 == 时它们是否被视为相等？
    if (firstCar == secondCar)
        Console.WriteLine("Same anonymous object!");
    else
        Console.WriteLine("Not the same anonymous object!");

    // 这些对象是相同的底层类型吗？
    if (firstCar.GetType().Name == secondCar.GetType().Name)
        Console.WriteLine("We are both the same type!");
    else
        Console.WriteLine("We are different types!");

    // 显示所有详细信息
    Console.WriteLine();
    ReflectOverAnonymousType(firstCar);
    ReflectOverAnonymousType(secondCar);
}
```



假设你已从`Main()`内部调用了此方法，以下是（有些令人惊讶的）输出：

```
My car is a Bright Pink Saab.
You have a Black BMW going 90 MPH
ToString() == { Make = BMW, Color = Black, Speed = 90 }

Same anonymous object!
Not the same anonymous object!
We are both the same type!

obj is an instance of: <>f__AnonymousType0`3
Base class of <>f__AnonymousType0`3 is System.Object
obj.ToString() == { Color = Bright Pink, Make = Saab, CurrentSpeed = 55 }
obj.GetHashCode() == -439083487

obj is an instance of: <>f__AnonymousType0`3
Base class of <>f__AnonymousType0`3 is System.Object
obj.ToString() == { Color = Bright Pink, Make = Saab, CurrentSpeed = 55 }
obj.GetHashCode() == -439083487
```

运行此测试代码时，你会看到第一个条件测试（调用`Equals()`）返回`true`，因此屏幕上打印出消息“Same anonymous object!”。这是因为编译器生成的`Equals()`方法在测试相等性时使用基于值的语义（例如，检查被比较对象的每个字段的值）。

然而，第二个条件测试使用了 C#相等运算符（`==`），打印出“Not the same anonymous object!”。乍一看这可能有点违反直觉。这是因为匿名类型*没有*接收 C#相等运算符（`==`和`!=`）的重载版本。因此，当你使用 C#相等运算符（而不是`Equals()`方法）测试匿名类型的相等性时，比较的是对象的*引用*，而不是对象维护的值。

最后但同样重要的是，在最后一个条件测试中（检查底层类型名称），你会发现匿名类型是同一个编译器生成的类类型的实例（在此示例中为``<>f AnonymousType0`3``），因为`firstCar`和`secondCar`具有相同的属性（`Color`、`Make`和`CurrentSpeed`）。

这揭示了一个重要但微妙的点：只有当匿名类型包含*唯一*的名称时，编译器才会生成新的类定义。因此，如果在同一程序集中声明相同的匿名类型（同样，指相同的名称），编译器只会生成一个匿名类型定义。

### 包含匿名类型的匿名类型

可以创建由其他匿名类型组成的匿名类型。例如，假设你想建模一个包含时间戳、价格点和所购汽车的采购订单。以下是表示此类实体的新（稍微复杂一些的）匿名类型：

```
// Make an anonymous type that is composed of another.
var purchaseItem = new {
  TimeBought = DateTime.Now,
  ItemBought = new {Color = "Red", Make = "Saab", CurrentSpeed = 55},
  Price = 34.000};

ReflectOverAnonymousType(purchaseItem);
```

至此，你应该理解用于定义匿名类型的语法，但你可能仍然想知道究竟在何处（以及何时）使用这个新的语言特性。坦率地说，匿名类型声明应谨慎使用，通常仅在利用 LINQ 技术集时使用（参见第 12 章）。你绝不应仅仅为了使用匿名类型而放弃强类型类/结构，因为匿名类型有许多限制，包括以下内容：

*   你无法控制匿名类型的名称。
*   匿名类型始终继承自`System.Object`。
*   匿名类型的字段和属性始终是只读的。
*   匿名类型不支持事件、自定义方法、自定义运算符或自定义重写。
*   匿名类型始终是隐式密封的。
*   匿名类型始终使用默认构造函数创建。

然而，在使用 LINQ 技术集编程时，你会发现，在许多情况下，当你想要快速建模实体的整体*形状*而非其功能时，这种语法会很有帮助。

![Image](img/image01664.jpeg) **源代码** `AnonymousTypes`项目位于`第 11 章`子目录中。

## 使用指针类型

现在进入本章的最后一个主题，对于绝大多数.NET 项目来说，这很可能是所有 C#特性中使用最少的。

![Image](img/image01664.jpeg) **注意** 在接下来的示例中，我假设你有一些 C++指针操作的基础。如果没有，请随意跳过此主题。对于绝大多数 C#应用程序来说，使用指针不会是一项常见任务。

在第 4 章中，你了解到.NET 平台定义了两种主要的数据类别：值类型和引用类型。但说实话，还有第三种类别：*指针类型*。要使用指针类型，你需要使用特定的运算符和关键字，这些运算符和关键字允许你绕过 CLR 的内存管理方案，自行掌控（参见表 11-2）。

表 11-2. 以指针为中心的 C#运算符和关键字

| 运算符/关键字 | 含义 |
| --- | --- |
| `*` | 此运算符用于创建指针变量（即表示内存中直接位置的变量）。与 C++一样，此运算符也用于指针间接引用。 |
| `&` | 此运算符用于获取内存中变量的地址。 |
| `->` | 此运算符用于访问由指针表示的类型的字段（C#点运算符的不安全版本）。 |
| `[]` | 此运算符（在不安全上下文中）允许你索引指针变量指向的槽位（如果你是 C++程序员，你会记得指针变量与`[]`运算符之间的相互作用）。 |
| `++`, `--` | 在不安全上下文中，递增和递减运算符可以应用于指针类型。 |
| `+`, `-` | 在不安全上下文中，加法和减法运算符可以应用于指针类型。 |
| `==`,`!=`, `<`, `>`, `<=`, `=>` | 在不安全上下文中，比较和相等运算符可以应用于指针类型。 |
| `stackalloc` | 在不安全上下文中，`stackalloc`关键字可用于直接在栈上分配 C#数组。 |
| `fixed` | 在不安全上下文中，`fixed`关键字可用于临时固定变量，以便找到其地址。 |

在深入细节之前，让我再次指出，你*几乎永远*不需要使用指针类型。尽管 C#允许你下降到指针操作级别，但请理解.NET 运行时完全不知道你的意图。因此，如果你错误地管理了指针，你需要自己负责处理后果。鉴于这些警告，究竟何时需要使用指针类型？有两种常见情况：

*   你希望通过直接操作 CLR 管理之外的内存来优化应用程序的特定部分。
*   你正在调用基于 C 的`.dll`或 COM 服务器的方法，这些方法要求指针类型作为参数。即使在这种情况下，你通常也可以绕过指针类型，转而使用`System.IntPtr`类型和`System.Runtime.InteropServices.Marshal`类型的成员。

如果你决定使用此 C#语言特性，则需要通过启用项目支持“不安全代码”来告知 C#编译器（`csc.exe`）你的意图。要在命令行执行此操作，只需提供以下`/unsafe`标志作为参数：

```
csc /unsafe *.cs
```



从 Visual Studio 中，你需要访问项目的属性页，并在“生成”选项卡上勾选“允许不安全代码”复选框（参见图 11-2）。要尝试使用指针类型，请创建一个名为`UnsafeCode`的新控制台应用程序项目，并启用不安全代码，确保你已启用此设置。

![9781484213339_Fig11-02.jpg](img/image01727.jpeg)

图 11-2 使用 Visual Studio 启用不安全代码

### `unsafe` 关键字

当你想在 C# 中使用指针时，必须使用`unsafe`关键字显式声明一个“不安全代码”块（任何未使用`unsafe`关键字标记的代码都会自动被视为“安全”代码）。例如，以下`Program`类在安全的`Main()`方法中声明了一个不安全代码的作用域：

```
class Program
{
  static void Main(string[] args)
  {
    unsafe
    {
      // 在此处使用指针类型！
    }

// 不能在此处使用指针！
  }
}
```

除了在方法内声明不安全代码的作用域外，你还可以构建“不安全”的结构、类、类型成员和参数。以下是一些可供参考的示例（无需在当前项目中定义`Node`或`Node2`类型）：

```
// 整个结构是“不安全的”，并且只能在 unsafe 上下文中使用。
unsafe struct Node
{
  public int Value;
  public Node* Left;
  public Node* Right;
}

// 此结构是安全的，但 Node2* 成员不是。
// 从技术上讲，你可以在 unsafe 上下文之外访问“Value”，但不能访问“Left”和“Right”。
public struct Node2
{
  public int Value;

// 这些只能在 unsafe 上下文中访问！
  public unsafe Node2* Left;
  public unsafe Node2* Right;
}
```

方法（静态或实例级别）也可以标记为`unsafe`。例如，假设你知道某个特定的静态方法将使用指针逻辑。为了确保此方法只能从不安全的上下文中调用，你可以按如下方式定义该方法：

```
unsafe static void SquareIntPointer(int* myIntPointer)
{
  // 仅用于测试，对值进行平方运算。
  *myIntPointer *= *myIntPointer;
}
```

你的方法配置要求调用者按如下方式调用`SquareIntPointer()`：

```
static void Main(string[] args)
{
  unsafe
  {
    int myInt = 10;

// 可以，因为我们处于 unsafe 上下文中。
    SquareIntPointer(&myInt);
    Console.WriteLine("myInt: {0}", myInt);
  }

int myInt2 = 5;

// 编译器错误！必须处于 unsafe 上下文中！
  SquareIntPointer(&myInt2);
  Console.WriteLine("myInt: {0}", myInt2);
}
```

如果你不希望强制调用者将调用包装在`unsafe`上下文中，你可以使用`unsafe`关键字更新`Main()`。在这种情况下，以下代码将编译通过：

```
unsafe static void Main(string[] args)
{
  int myInt2 = 5;
  SquareIntPointer(&myInt2);
  Console.WriteLine("myInt: {0}", myInt2);
}
```

如果你运行此`Main()`方法，你将看到以下输出：

```
myInt: 25
```

### 使用 `*` 和 `&` 运算符

在建立了不安全上下文之后，你就可以使用`*`运算符构建指向数据类型的指针，并使用`&`运算符获取被指向对象的地址。与 C 或 C++ 不同，在 C# 中，`*`运算符仅应用于基础类型，而不是作为每个指针变量名的前缀。例如，考虑以下代码，它说明了声明指向整数变量的指针的正确和错误方式：

```
// 不行！这在 C# 中是不正确的！
int *pi, *pj;

// 正确！这是 C# 的方式。
int* pi, pj;
```

考虑以下不安全方法：

```
unsafe static void PrintValueAndAddress()
{
  int myInt;

// 定义一个 int 指针，并将其赋值为 myInt 的地址。
  int* ptrToMyInt = &myInt;

// 使用指针间接引用为 myInt 赋值。
  *ptrToMyInt = 123;

// 打印一些统计信息。
  Console.WriteLine("Value of myInt {0}", myInt);
  Console.WriteLine("Address of myInt {0:X}", (int)&ptrToMyInt);
}
```

## 一个不安全（和安全的）交换函数

当然，仅仅为了给局部变量赋值而声明指向它们的指针（如前面的示例所示）是完全没有必要的，也不实用。为了说明不安全代码的一个更实际的例子，假设你想使用指针算术构建一个交换函数。

```
unsafe public static void UnsafeSwap(int* i, int* j)
{
  int temp = *i;
  *i = *j;
  *j = temp;
}
```

非常像 C 语言，你不觉得吗？然而，根据你之前的工作，你应该知道可以使用 C# 的`ref`关键字编写以下安全版本的交换算法：

```
public static void SafeSwap(ref int i, ref int j)
{
  int temp = i;
  i = j;
  j = temp;
}
```

每个方法的功能是相同的，这进一步强化了这样一个观点：在 C# 中，直接指针操作不是强制性的任务。以下是使用安全的`Main()`并包含不安全上下文的调用逻辑：

```
static void Main(string[] args)
{
  Console.WriteLine("***** Calling method with unsafe code *****");

// 用于交换的值。
  int i = 10, j = 20;

// “安全地”交换值。
  Console.WriteLine("\n***** Safe swap *****");
  Console.WriteLine("Values before safe swap: i = {0}, j = {1}", i, j);
  SafeSwap(ref i, ref j);
  Console.WriteLine("Values after safe swap: i = {0}, j = {1}", i, j);

// “不安全地”交换值。
  Console.WriteLine("\n***** Unsafe swap *****");
  Console.WriteLine("Values before unsafe swap: i = {0}, j = {1}", i, j);
  unsafe { UnsafeSwap(&i, &j); }

Console.WriteLine("Values after unsafe swap: i = {0}, j = {1}", i, j);
  Console.ReadLine();
}
```

### 通过指针访问字段（`->` 运算符）

现在假设你已经定义了一个简单的、安全的`Point`结构，如下所示：

```
struct Point
{
  public int x;
  public int y;

public override string ToString()
  {
    return string.Format("({0}, {1})", x, y);
  }
}
```

如果你声明了一个指向`Point`类型的指针，你将需要使用指针字段访问运算符（由`->`表示）来访问其公共成员。如表 11-2 所示，这是标准（安全）点运算符（`.`）的不安全版本。实际上，使用指针间接引用运算符（`*`），可以解引用指针以（再次）应用点运算符表示法。查看以下不安全方法：

```
unsafe static void UsePointerToPoint()
{
  // 通过指针访问成员。
  Point point;
  Point* p = &point;
  p->x = 100;
  p->y = 200;
  Console.WriteLine(p->ToString());

// 通过指针间接引用访问成员。
  Point point2;
  Point* p2 = &point2;
  (*p2).x = 100;
  (*p2).y = 200;
  Console.WriteLine((*p2).ToString());
}
```

### `stackalloc` 关键字

在不安全上下文中，你可能需要声明一个局部变量，该变量直接从调用堆栈分配内存（因此不受 .NET 垃圾回收的影响）。为此，C# 提供了`stackalloc`关键字，它是 C 运行时库中`_alloca`函数的 C# 等效项。以下是一个简单示例：

```
unsafe static void UnsafeStackAlloc()
{
  char* p = stackalloc char[256];
  for (int k = 0; k < 256; k++)
    p[k] = (char)k;
}
```

## 使用 `fixed` 关键字固定类型

正如你在前面的示例中看到的，在不安全上下文中分配内存块可以通过`stackalloc`关键字实现。由于此操作的本质，一旦分配方法返回（因为内存是从堆栈获取的），分配的内存就会被清理。然而，假设一个更复杂的例子。在我们对`->`运算符的检查中，你创建了一个名为`Point`的值类型。像所有值类型一样，一旦执行的作用域终止，分配的内存就会从堆栈中弹出。为了便于讨论，假设`Point`被定义为一个*引用*类型，如下所示：

```
class PointRef // <= 重命名并重新类型化。
{
  public int x;
  public int y;
  public override string ToString()
  {
    return string.Format("({0}, {1})", x, y);
  }
}
```




如你所知，如果调用方声明了一个 `Point` 类型的变量，内存会在垃圾回收堆上分配。随之而来的关键问题是：“如果非安全上下文想要与此对象（或堆上的任何对象）交互，会发生什么？” 考虑到垃圾回收随时可能发生，想象一下在堆回收正在进行的那一刻访问 `Point` 成员会遇到的问题。理论上，非安全上下文可能试图与一个不再可访问的成员交互，或者该成员在经历代际回收后已在堆上被重新定位（这显然是个问题）。

为了在非安全上下文中将引用类型变量锁定在内存中，C# 提供了 `fixed` 关键字。`fixed` 语句设置一个指向托管类型的指针，并在代码执行期间“固定”该变量。如果没有 `fixed`，指向托管变量的指针将几乎无用，因为垃圾回收可能会不可预测地重新定位这些变量。（实际上，C# 编译器不允许你在 `fixed` 语句之外设置指向托管变量的指针。）

因此，如果你创建了一个 `PointRef` 对象并希望与其成员交互，你必须编写以下代码（否则会收到编译器错误）：

```
unsafe public static void UseAndPinPoint()
{
  PointRef pt = new PointRef ();
  pt.x = 5;
  pt.y = 6;

// 将 pt 固定到位，使其不会被
  // 移动或垃圾回收。
  fixed (int* p = &pt.x)
  {
    // 在此处使用 int* 变量！
  }

// pt 现在已解除固定，方法完成后即可被垃圾回收。
  Console.WriteLine ("Point is: {0}", pt);
}
```

简而言之，`fixed` 关键字允许你构建一个语句，将引用变量锁定在内存中，使其地址在该语句（或作用域块）的执行期间保持不变。任何时候在非安全代码上下文中与引用类型交互时，都必须固定该引用。

## sizeof 关键字

最后一个需要关注的以非安全为中心的 C# 关键字是 `sizeof`。与 C++ 类似，C# 的 `sizeof` 关键字用于获取*内部数据类型*的字节大小，但不能用于自定义类型，除非在非安全上下文中。例如，以下方法无需声明为“unsafe”，因为 `sizeof` 关键字的所有参数都是内部类型：

```
static void UseSizeOfOperator()
{
  Console.WriteLine("The size of short is {0}.", sizeof(short));
  Console.WriteLine("The size of int is {0}.", sizeof(int));
  Console.WriteLine("The size of long is {0}.", sizeof(long));
}
```

但是，如果你想获取自定义 `Point` 结构的大小，则需要按如下方式更新此方法（注意已添加 `unsafe` 关键字）：

```
unsafe static void UseSizeOfOperator()
{
...
  Console.WriteLine("The size of Point is {0}.", sizeof(Point));
}
```

![Image](img/image01664.jpeg) **源代码** `UnsafeCode` 项目位于第 11 章子目录中。

至此，我们结束了对 C# 编程语言一些更高级特性的探讨。为了确保我们达成共识，我必须再次说明，你的大部分 .NET 项目可能永远不需要直接使用这些特性（尤其是指针）。尽管如此，正如你将在后续章节中看到的，某些主题在使用 LINQ API 时非常有用，甚至必不可少，最显著的是扩展方法和匿名类型。

## 总结

本章的目的是加深你对 C# 编程语言的理解。首先，你研究了各种高级类型构造技术（索引器方法、重载运算符和自定义转换例程）。

接下来，你考察了扩展方法和匿名类型的作用。正如你将在下一章中详细看到的，这些特性在使用以 LINQ 为中心的 API 时非常有用（当然，如果它们有用，你也可以在代码中的任何地方使用它们）。回想一下，匿名方法允许你快速建模类型的“形状”，而扩展方法允许你为类型添加新功能，而无需子类化。

本章的剩余部分，你研究了一小组不太为人所知的关键字（`sizeof`、`unsafe` 等），并在此过程中学习了如何使用原始指针类型。正如在探讨指针类型时反复强调的，绝大多数 C# 应用程序永远不需要使用它们。

