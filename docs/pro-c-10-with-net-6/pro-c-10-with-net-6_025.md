# 泛型类型与索引器

请务必记住，泛型类型直接提供了这一功能。考虑以下方法，它使用了包含 `Person` 对象的泛型 `List<T>`。请注意，你可以直接使用 `List<T>` 的索引器。示例如下：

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
        Console.WriteLine("Person number: {0}", i);
        Console.WriteLine("Name: {0} {1}", myPeople[i].FirstName, myPeople[i].LastName);
        Console.WriteLine("Age: {0}", myPeople[i].Age);
        Console.WriteLine();
    }
}
```

## 使用字符串值进行索引

当前的 `PersonCollection` 类定义了一个索引器，允许调用者使用数值来标识子项。但请注意，这并不是索引器方法的强制要求。假设你更倾向于使用 `System.Collections.Generic.Dictionary<TKey, TValue>` 而不是 `ArrayList` 来包含 `Person` 对象。鉴于 `Dictionary` 类型允许使用键（例如人的名字）来访问包含的类型，你可以如下定义索引器：

```csharp
using System.Collections;

namespace SimpleIndexer;

public class PersonCollectionStringIndexer : IEnumerable
{
    private Dictionary<string, Person> listPeople = new Dictionary<string, Person>();

    // 此索引器基于字符串索引返回一个人。
    public Person this[string name]
    {
        get => (Person)listPeople[name];
        set => listPeople[name] = value;
    }

    public void ClearPeople()
    {
        listPeople.Clear();
    }

    public int Count => listPeople.Count;

    IEnumerator IEnumerable.GetEnumerator() => listPeople.GetEnumerator();
}
```

现在，调用者可以像下面这样与包含的 `Person` 对象进行交互：

```csharp
Console.WriteLine("***** Fun with Indexers *****\n");

PersonCollectionStringIndexer myPeopleStrings =
    new PersonCollectionStringIndexer();
myPeopleStrings["Homer"] =
    new Person("Homer", "Simpson", 40);
myPeopleStrings["Marge"] =
    new Person("Marge", "Simpson", 38);

// 获取 "Homer" 并打印数据。
Person homer = myPeopleStrings["Homer"];
Console.ReadLine();
```

同样，如果你直接使用泛型 `Dictionary<TKey, TValue>` 类型，你无需构建一个支持字符串索引器的自定义非泛型类，就能直接获得索引器方法的功能。不过，请务必理解，任何索引器的数据类型都取决于底层集合类型允许调用者检索子项的方式。

## 重载索引器方法

索引器方法可以在单个类或结构上重载。因此，如果允许调用者使用数值索引*或*字符串值来访问子项是合理的，你可以为单个类型定义多个索引器。举例来说，在 ADO.NET（.NET 的原生数据库访问 API）中，`DataSet` 类支持一个名为 `Tables` 的属性，该属性返回一个强类型的 `DataTableCollection` 类型。事实证明，`DataTableCollection` 定义了*三个*用于获取和设置 `DataTable` 对象的索引器——一个按序号位置，另外两个按友好的字符串名称和可选的包含命名空间，如下所示：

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

基类库中的类型支持索引器方法是很常见的。因此，请注意，即使你当前的项目不需要为你的类和结构构建自定义索引器，许多类型也已经支持这种语法。

## 多维索引器

你也可以创建接受多个参数的索引器方法。假设你有一个自定义集合，将子项存储在二维数组中。如果是这种情况，你可以如下定义索引器方法：

```csharp
public class SomeContainer
{
    private int[,] my2DintArray = new int[10, 10];

    public int this[int row, int column]
    { /* 从二维数组中获取或设置值 */ }
}
```

同样，除非你在构建一个高度风格化的自定义集合类，否则你不太需要构建多维索引器。然而，ADO.NET 再次展示了这种构造是多么有用。ADO.NET 的 `DataTable` 本质上是一个行和列的集合，很像一张方格纸或 Microsoft Excel 电子表格的通用结构。

虽然 `DataTable` 对象通常由相关的“数据适配器”为你填充，但以下代码说明了如何手动创建一个包含三列（用于每条记录的名字、姓氏和年龄）的内存中 `DataTable`。请注意，一旦你向 `DataTable` 添加了一行，你就可以使用多维索引器深入到第一行（也是唯一一行）的每一列。（如果你在跟着操作，你需要将 `System.Data` 命名空间导入到你的代码文件中。）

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
    Console.WriteLine("First Name: {0}", myTable.Rows[0][0]);
    Console.WriteLine("Last Name: {0}", myTable.Rows[0][1]);
    Console.WriteLine("Age : {0}", myTable.Rows[0][2]);
}
```

请注意，你将从头开始深入学习 ADO.NET，详见[第 20 章](https://doi.org/10.1007/978-1-4842-7869-7_20)，因此如果前面的一些代码看起来不熟悉，请不要担心。这个例子的主要目的是说明索引器方法可以支持多个维度，并且如果使用得当，可以简化你在自定义集合中与包含的子对象进行交互的方式。

## 接口类型上的索引器定义

索引器可以在给定的 .NET 接口类型上定义，以允许支持的类型提供自定义实现。以下是一个简单示例，展示了一个接口，该接口定义了使用数值索引器获取字符串对象的协议：

```csharp
public interface IStringContainer
{
    string this[int index] { get; set; }
}
```

有了这个接口定义，任何实现此接口的类或结构现在都必须支持一个读写索引器，该索引器使用数值来操作子项。以下是此类的一个部分实现：

```csharp
class SomeClass : IStringContainer
{
    private List<string> myStrings = new List<string>();

    public string this[int index]
    {
        get => myStrings[index];
        set => myStrings.Insert(index, value);
    }
}
```

至此，本章的第一个主要主题就结束了。现在让我们来研究一个语言特性，它允许你构建能够对 C# 的内置运算符做出独特响应的自定义类或结构。接下来，请允许我介绍*运算符重载*的概念。

##### 理解运算符重载

与任何编程语言一样，C# 有一套预定义的标记集，用于对内置类型执行基本操作。例如，你知道 `+` 运算符可以应用于两个整数，以产生一个更大的整数。

```csharp
// 对整数使用 + 运算符。
int a = 100;
int b = 240;
int c = a + b; // c 现在是 340
```

同样，这并非什么重大新闻，但你有没有停下来想过，同一个 `+` 运算符如何能应用于大多数 C# 内置数据类型？例如，考虑以下代码：

```csharp
// 对字符串使用 + 运算符。
string s1 = "Hello";
string s2 = " world!";
string s3 = s1 + s2; // s3 现在是 "Hello World!"
```



`+`运算符根据所提供的数据类型（本例中为字符串或整数）以特定方式工作。当`+`运算符应用于数值类型时，结果是操作数的总和。

然而，当`+`运算符应用于字符串类型时，结果是字符串拼接。

C# 语言使你能够构建自定义类和结构，它们也能对同一组基本标记（例如`+`运算符）做出独特响应。虽然并非每个可能的 C# 运算符都可以重载，但许多都可以，如表 11-1 所示。

***表 11-1.** C# 运算符的重载能力*

| **C# 运算符** | **重载能力** |
| --- | --- |
| `+`, `-`, `!`, `~`, `++`, `--`, `true`, `false` | 这些一元运算符可以重载。C# 要求如果重载了`true`或`false`，则两者都必须重载。 |
| `+`, `-`, `*`, `/`, `%`, `&`, `|`, `^`, `<<`, `>>` | 这些二元运算符可以重载。 |
| `==`, `!=`, `<`, `>`, `<=`, `>=` | 这些比较运算符可以重载。C# 要求“成对”的运算符（即`<`和`>`、`<=`和`>=`、`==`和`!=`）必须一起重载。 |
| `[]` | `[]`运算符不能重载。然而，正如你在本章前面所见，索引器构造提供了相同的功能。 |
| `()` | `()`运算符不能重载。然而，正如你将在本章后面所见，自定义转换方法提供了相同的功能。 |
| `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `<<=`, `>>=` | 简写赋值运算符不能重载；但是，当你重载相关的二元运算符时，你会免费获得它们。 |

## 重载二元运算符

为了说明重载二元运算符的过程，假设在名为`OverloadedOps`的新控制台应用程序项目中定义了以下简单的`Point`类：

```csharp
namespace OverloadedOps;

// 只是一个简单的、日常使用的 C# 类。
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
        => $"[{this.X}, {this.Y}]";
}
```

现在，从逻辑上讲，“相加”两个`Point`对象是有意义的。例如，如果你将两个`Point`变量相加，你应该会得到一个`X`和`Y`值之和的新`Point`。当然，从一个`Point`中减去另一个`Point`也可能很有用。理想情况下，你希望能够编写以下代码：

```csharp
using OverloadedOps;

// 相加和相减两个点？
Console.WriteLine("***** Fun with Overloaded Operators *****\n");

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
```

然而，就你当前的`Point`类而言，你会收到编译时错误，因为`Point`类型不知道如何响应`+`或`-`运算符。为了使自定义类型能够对固有运算符做出独特响应，C# 提供了`operator`关键字，该关键字只能与`static`关键字结合使用。当你重载二元运算符（例如`+`和`-`）时，你通常会传入两个与定义类类型相同的参数（本例中为`Point`），如下面的代码更新所示：

```csharp
// 一个更智能的 Point 类型。
public class Point
{
    ...
    // 重载运算符 +。
    public static Point operator + (Point p1, Point p2)
        => new Point(p1.X + p2.X, p1.Y + p2.Y);

    // 重载运算符 -。
    public static Point operator - (Point p1, Point p2)
        => new Point(p1.X - p2.X, p1.Y - p2.Y);
}
```

`operator +`背后的逻辑很简单：基于传入的`Point`参数的字段之和返回一个新的`Point`对象。因此，当你编写`pt1 + pt2`时，在底层你可以设想对静态`operator +`方法进行如下隐藏调用：

```csharp
// 伪代码：Point p3 = Point.operator+ (p1, p2)
Point p3 = p1 + p2;
```

同样，`p1 - p2`映射到以下内容：



