# 6. 深入理解 LINQ

LINQ 是 C# 在 .NET 3.5 中引入的一个特性。它允许你处理不同类型的数据，并提供了一种简单而强大的方式来编写和维护查询。

在本章中，我们将达成以下目标：

1.  理解 LINQ
2.  理解 LINQ 运算符
3.  理解 LINQ 语法
4.  使用 LINQ 查询
5.  使用 LINQ to XML

## LINQ 简介

LINQ（语言集成查询）是一种查询支持 `IEnumerable<T>` 或 `IQueryable<T>` 的不同类型数据源的方式。它提供了一种简单而优雅的方式来访问或操作来自数据库对象、XML 文档和内存对象的数据。

### 为什么使用 LINQ

`LINQ` 通常比其他查询结构更重要，因为它能够处理不同的数据源。根据 MSDN 的说法：

> 查询通常用专门的查询语言来表达。随着时间的推移，针对不同类型的数据源已经开发出了不同的语言，例如用于关系数据库的 SQL 和用于 XML 的 XQuery。因此，开发人员必须为每种需要支持的数据源或数据格式学习一种新的查询语言。`LINQ` 通过为处理各种数据源和格式提供一致的模型，简化了这种情况。在 `LINQ` 查询中，你始终是在处理对象。你可以使用相同的基本编码模式来查询和转换 XML 文档、SQL 数据库、ADO.NET 数据集、.NET 集合以及任何其他有可用 `LINQ` 提供程序的数据格式中的数据。

### LINQ 的类型

`LINQ` 操作不同的数据源，并且根据其处理这些数据源的方式，它被分为以下几种类型：

#### LINQ to Object

`LINQ to Object` 支持与实现了 `IEnumerable<T>` 接口的内存中 .NET 对象进行交互。我们将使用 `LINQ to Object` 来解释 `LINQ` 查询。

#### LINQ to Entities

`LINQ to Entities` 支持使用 ADO.NET 实体框架与关系数据库进行交互。它比 `LINQ to SQL` 更灵活，但也更复杂。它支持不同的数据提供程序，例如 Oracle、MySQL、MS SQL 等。

#### LINQ to Dataset

`LINQ to Dataset` 支持以简单快捷的方式与内存中的数据缓存进行交互。

#### LINQ to SQL

`LINQ to SQL`，也称为 `DLINQ`，支持将关系数据库作为对象进行交互。

## LINQ to XML

`LINQ to XML`，也称为 `XLINQ`，支持与 XML 文档进行交互，即加载 XML 文档，并对 XML 数据执行读取、筛选、修改、添加节点等查询操作。

#### Parallel LINQ

`Parallel LINQ`，也称为 `PLINQ`，支持 `LINQ` 的并行处理。

我们将使用 `LINQ to Object` 来详细阐述“使用 LINQ 查询”这一主题，并专门阐述“LINQ to XML”这一主题。

## 理解 LINQ 运算符

`LINQ 运算符` 实际上是一组扩展方法。这些运算符构成了 `LINQ` 模式。这些运算符提供了查询数据的灵活性，例如数据筛选、排序等。

我们将讨论以下 `LINQ` 查询运算符：

1.  筛选运算符
2.  投影运算符
3.  联接运算符
4.  分组运算符
5.  分区运算符
6.  聚合

在本主题中，我们将了解这些运算符在 `LINQ` 中的用途。

#### 筛选运算符

`筛选运算符` 用于根据谓词或特定条件筛选数据集合或序列。本章将讨论以下筛选运算符：

表 6-1. 筛选运算符

| 运算符 | 描述 | 语法 |
| --- | --- | --- |
| `Where` | 根据谓词或条件筛选数据 | `Where` |

#### 投影运算符

`投影运算符` 用于根据某些条件将对象转换为新形式。本章将讨论以下投影运算符：

表 6-2. 投影运算符

| 运算符 | 描述 | 语法 |
| --- | --- | --- |
| `Select` | 从数据源中选择获取的结果 | `Select` |

### 联接运算符

`联接运算符` 用于根据某个键联接两个或多个序列或集合，并生成结果。本章将讨论以下联接运算符：

表 6-3. 联接运算符

| 运算符 | 描述 | 语法 |
| --- | --- | --- |
| `Join` | 基于匹配键联接序列 | `join..in..on.equals` |

#### 分组运算符

`分组运算符` 用于根据给定的键组织元素。本章将讨论以下分组运算符：

表 6-4. 分组运算符

| 运算符 | 描述 | 语法 |
| --- | --- | --- |
| `GroupBy` | 返回按组划分的项目序列，作为 `IGroup<key,element>` | `group…..by` `<或>` `group…by..into` `<或>` `GroupBy(<谓词>)` |

注意

`GroupBy` 和 `ToLookup` 都是分组运算符，并且都受查询语法和方法语法支持，但 `ToLookup()` 仅受方法语法支持。查询语法将在下一个主题中讨论。

#### 分区运算符

`分区运算符` 用于将集合或序列分成两部分，并返回应用这些分区运算符后剩余的部分（记录）。本章将讨论以下分区运算符：

表 6-5. 分区运算符

| 运算符 | 描述 | 语法 |
| --- | --- | --- |
| `Skip` | 跳过指定数量的记录，并返回剩余的记录。 | `Skip<T>(<计数>)` |
| `Take` | 获取指定数量的记录，并跳过剩余的记录。 | `Take<T>(<计数>)` |

#### 聚合

聚合意味着在 `LINQ` 上应用聚合函数。聚合函数是一种计算查询并返回单个值的函数。本章将讨论以下聚合函数：

表 6-6. 聚合函数

| 运算符 | 描述 | 语法 |
| --- | --- | --- |
| `Average` | 计算数值集合的平均值。 | `Average<T>(<参数>)` |
| `Count` | 计算集合中元素的数量。 | `Count<T>(<参数>)` |
| `Max` | 从数值集合中返回最大值。 | `Max<T>(<参数>)` |
| `Min` | 从数值集合中返回最小值。 | `Min<T>(<参数>)` |
| `Sum` | 计算集合中数值的总和。 | `Sum<T>(<参数>)` |

这些运算符的用法在“使用 LINQ 查询”主题中定义。

## 理解 LINQ 语法

`LINQ` 提供了不同的方式来与数据源交互以进行查询。它通过提供 `LINQ 查询语法`，方便了 SQL 开发人员使用 C# 与不同的数据源进行查询交互；同时，通过提供 `LINQ 方法语法`，也方便了那些没有深厚 SQL 背景的 C# 开发人员查询数据。

`LINQ` 查询的这两种方式或语法是：

1.  方法语法
2.  查询语法

`LINQ` 查询的这两种语法在语义上是相同的，但通常认为使用查询语法编写查询更简单、更容易。

### 方法语法

LINQ 提供了方法语法来与不同的数据源进行交互并查询它们。它本质上使用扩展方法来查询数据。由于扩展方法使用 lambda 语法作为谓词，因此它也被称为 Lambda 语法查询。它也被称为流畅语法或方法扩展语法。

**语法**

```
result = DataSource.Operator();
```

或

```
result = DataSource.Operator().Operator();
```

其中 `result` 的类型必须与返回的数据类型一致。当你对返回的数据类型不确定时，也可以使用 `var` 类型。

**注意：** 方法语法也被称为流畅语法，因为它允许连续调用一系列扩展方法。

清单 6-1 展示了方法语法的示例。

**代码片段**

我们以一个水果集合为例：

```
string[] fruits = new string[]
{
"Apple","Mango","Strawberry","Date",
"Banana","Avocado","Cherry","Grape",
"Guava","Melon","Orange","Tomato"
};
```

清单 6-1. 水果数组

现在，我们想要获取名称以“A”开头的水果。因此，我们对水果（数据源）进行查询以获取所需结果。

![A430224_1_En_6_Fig1_HTML.jpg](img/A430224_1_En_6_Fig1_HTML.jpg)

图 6-1. 方法语法查询

现在，结果包含了所有名称以“A”开头的水果。由于查询将返回所有以“A”开头的水果，因此它将是一个水果集合，接收这些集合的变量必须与集合的类型相同，即字符串集合。我们还可以在同一查询上进一步应用另一个运算符（扩展方法）来统计名称以“A”开头的水果数量。

```
int fruitsLength = fruits.Where(p => p.StartsWith("A")).Count();
```

`Where` 运算符根据提供的谓词（在 `Where` 的主体中）过滤水果数据源，并获取所有名称以“A”开头的水果，然后 `Count()` 将统计 `Where()` 返回的所有水果，并将统计的水果数量返回给 `fruitsLength` 变量。

### 查询语法

LINQ 提供了另一种对不同数据源执行查询的方式，即查询语法。这与在关系数据库中使用 SQL 类似。它也被称为查询理解或查询表达式语法。

**语法**

```
result = from <variable> in <Data Source> <select/group..by>
```

这与 SQL 中的查询类似，但略有不同。此语法中的查询始终以 `select` 或 `group..by` 运算符结尾，并以 `from` 关键字开头。

**代码片段**

我们以上述水果示例为例，使用这种查询语法执行相同的场景。

要获取所有名称以“A”开头的水果，使用这种语法的查询如下：

![A430224_1_En_6_Fig2_HTML.jpg](img/A430224_1_En_6_Fig2_HTML.jpg)

图 6-2. 查询语法

其中 `from p in fruits` 等同于 `foreach (var p in fruits)`。这里的 `p` 是结果，将被返回并存储到 `result` 变量中。

正如我们在方法语法中进一步应用运算符（扩展方法）来过滤查询一样，我们也可以对这种语法执行相同的操作。以统计名称以“A”开头的水果数量为例，查询如下：

```
int result = (from p in fruits
where p.StartsWith("A")
select p).Count();
```

## 使用 LINQ 查询

在本主题中，我们将详细讨论 LINQ 查询。到目前为止，我们已经了解了与不同数据源交互的方式。现在，我们将进一步了解 LINQ 查询，并执行重要的 LINQ 运算符来查询数据。

### 支持 LINQ 的 C# 特性

C# 中添加了一些支持 LINQ 的特性。其中一些特性是创建查询所必需的，而另一些则有助于你以简洁易用的方式创建查询。这些特性包括：

1.  隐式类型变量

2.  对象初始化器

3.  匿名类型

4.  Lambda 表达式

5.  扩展方法

这些是使 LINQ 成为可能的语言特性。所有这些特性都在前面的章节中解释过。

### 查询操作的组成部分

使用 LINQ 查询时，它始终包含三个步骤或操作：

1.  获取数据源

2.  创建查询

3.  执行查询

清单 6-2 展示了 LINQ 查询的这三个操作或步骤。

**代码片段**

```
//1- 第一步（获取数据源）
string[] fruits = new string[]
{
"Apple","Mango","Strawberry","Date",
"Banana","Avocado","Cherry","Grape",
"Guava","Melon","Orange","Tomato"
};
//2- 第二步（创建查询）
var result = from p in fruits
select p;
//3- 第三步（执行查询）
foreach (var item in result)
{
Console.WriteLine(item);
}
清单 6-2. 查询的步骤
```

**解释**

如代码所示，LINQ 查询的三个主要部分或操作已表达出来。这些步骤或操作的详细信息如下所述。

#### 数据源

在上面的代码片段中，数据源是一个数组，它隐式支持 `IEnumerable<T>`，因此可以被查询。对于可查询的数据源，它必须位于内存中；这就是为什么如果存在 XML 数据源，则必须将其加载到内存中。数据源可能不同，例如内存中的对象、数据库对象或 XML 数据。

#### 创建查询

查询告诉需要从数据源中检索或处理哪些信息。查询可以使用 C# 提供的不同类型的语法来编写。可以在查询中执行不同类型的 LINQ 运算符，以便在返回数据之前对数据进行过滤、排序、分组和塑形。

#### 查询执行

重要的是要知道，每当编写查询时，查询并不会立即执行。查询的执行取决于你的选择。默认情况下，查询的执行会延迟，直到你遍历查询变量，但你可以强制它在创建时执行。

##### 延迟执行

查询在编写时默认是延迟执行的，直到你遍历查询变量或执行聚合方法（`Max()`、`Min()` 等）或扩展方法（`ToList()`、`ToArray()` 等）来获取结果，否则你无法获得查询结果。这个概念称为查询的延迟执行。清单 6-3 展示了这个概念：

```
class Person
{
public int ID { get; set; }
public string Name { get; set; }
public string Address { get; set; }
public decimal Salary { get; set; }
}
List<Person> persons = new List<Person>()
{
new Person() { ID=1,Name="Ali Asad"},
new Person() { ID=5,Name="Hamza Ali"},
};
var query = from p in persons
select p;
int count = 0;
count = query.Count();//统计 2 条记录
persons.Add(new Person() { ID = 3, Name = "John Snow" });
count = query.Count();//统计 3 条记录
Console.WriteLine(query);
清单 6-3. 延迟执行
```

这段代码只是统计记录的数量。编写查询后，执行 `Count()` 操作以获取一些结果，此时它将返回记录数，而不是在编写查询时返回。由于在编写查询后数据源中添加了新元素，因此它本不应被计入 count 变量；但在延迟执行中不会发生这种情况，因为只有在执行某种操作后你才会获得结果。因此，在数据源中添加新元素后，再次调用 `Count()` 时，它将获取最新的结果。

**注意：** 延迟执行返回最新的数据。

##### 即时执行

查询的即时执行是指在编写查询时立即执行。它会强制 LINQ 查询执行并立即返回结果。通过对查询执行聚合方法或调用 `ToList<T>` 或 `ToArray<T>`（扩展方法），可以强制其立即执行。即时执行会返回最新的数据（结果）。清单 6-4 展示了这一概念：

```
List<Person> persons = new List<Person>()
{
new Person() { ID=1,Name="Ali Asad"},
new Person() { ID=5,Name="Hamza Ali"},
};
var query = (from p in persons
select p).ToList();
persons.Add(new Person() { ID = 3, Name = "John Snow" });
foreach (var item in query)
{
Console.WriteLine(item.ID + "\t" + item.Name);
}
清单 6-4. 强制执行
```

这段代码不会显示最后添加的人员（在编写查询之后添加的人员）的 ID 和 Name，因为通过对查询执行扩展方法（`ToList()`）实现了即时执行，而在执行时，`persons` 变量中只包含两条 `Person` 记录，因此查询将返回这两个人员。

**注意**

分组运算符 `GroupBy()` 的执行是延迟的，而另一个分组运算符 `ToLookup()` 的执行则是即时的。

### 用于查询数据的 LINQ 运算符

前面已经讨论了 LINQ 标准运算符的概述。下面将详细说明这些运算符在 LINQ 查询中的使用。考虑一个包含 `ID`、`Name`、`Address` 和 `Salary` 属性的 `Person` 示例，并使用对象初始化器初始化所有人员。

```
class Person
{
    public int ID { get; set; }
    public string Name { get; set; }
    public string Address { get; set; }
    public decimal Salary { get; set; }
}
List<Person> persons = new List<Person>()
{
    new Person() { ID=1,Name="Ali Asad",Address="Pakistan",Salary=10000},
    new Person() { ID=5,Name="Hamza Ali",Address="Pakistan",Salary=20000},
    new Person() { ID=3,Name="John Snow",Address="Canada",Salary=15000},
    new Person() { ID=2,Name="Lakhtey",Address="Pakistan",Salary=5000},
    new Person() { ID=4,Name="Umar",Address="UK",Salary=25000},
    new Person() { ID=6,Name="Mubashar",Address="Pakistan",Salary=8000},
};
```

清单 6-5. `Person` 对象的初始化

现在我们将在此场景中查看 LINQ 运算符的实现。

### 筛选运算符

此运算符用于根据某些条件筛选数据。清单 6-6 展示了此运算符的示例：

```csharp
IEnumerable<Person> result = from p in persons
                             where p.Name.Length > 4
                             select p;
foreach (var item in result)
{
    Console.WriteLine(item.ID + "\t" + item.Name + "\t" + item.Address);
}
```

清单 6-6. 筛选运算符

### 投影运算符

投影运算符用于基于转换函数投影源或源之外的元素。基本上有两种投影运算符：`Select` 和 `SelectMany`。清单 6-7 和清单 6-8 展示了这两个运算符的示例：

#### Select

```csharp
IEnumerable<string> result = from p in persons
                             where p.Name.Length > 4
                             select p.Name;
foreach (var name in result)
{
    Console.WriteLine(name);
}
```

清单 6-7. `Select` 运算符

#### SelectMany

```csharp
var result = (from p in persons
              where p.Name.Length > 4
              select new
              {
                  PersonID = p.ID,
                  PersonName = p.Name,
                  PersonAddress=p.Address
              });
foreach (var item in result)
{
    Console.WriteLine(item.PersonID + "\t" + item.PersonName );
}
```

清单 6-8. `SelectMany` 运算符

`SelectMany` 查询包含未在任何类中定义的多个属性，并且可以通过访问匿名类型的这些属性来检索查询结果。这种类型的查询称为匿名类型查询。

### 连接运算符

连接运算符用于基于匹配键连接序列。以 `Class` 及其学生为例，目标是了解哪个学生属于哪个班级。

清单 6-9 展示了此运算符的示例：

```csharp
class Class
{
    public int ClassID { get; set; }
    public string ClassName { get; set; }
}
class Student
{
    public int StudentID { get; set; }
    public string StudentName { get; set; }
    public int ClassID { get; set; }
}
List<Class> classes = new List<Class>();
classes.Add(new Class { ClassID = 1, ClassName = "BSCS" });
classes.Add(new Class { ClassID = 2, ClassName = "BSSE" });
classes.Add(new Class { ClassID = 3, ClassName = "BSIT" });
List<Student> students = new List<Student>();
students.Add(new Student { ClassID = 1, StudentID = 1, StudentName = "Hamza" });
students.Add(new Student { ClassID = 2, StudentID = 2, StudentName = "Zunaira" });
students.Add(new Student { ClassID = 1, StudentID = 3, StudentName = "Zeeshan" });
var result = (from std in students
              join clas in classes on std.ClassID equals clas.ClassID
              select new
              {
                  _Student = std.StudentName,
                  _Class = clas.ClassName
              });
foreach (var item in result)
{
    Console.WriteLine(item._Student + "\t" + item._Class);
}
```

清单 6-9. 连接运算符

### 分组运算符

分组运算符用于将项目序列组织成组，形式为 `IGrouping<key,element>`。以按地址组织学生为例。清单 6-10 展示了此场景：

```csharp
var result = from p in persons
             group p by p.Address;
foreach (var student in result)
{
    Console.WriteLine("Address:" + student.Key);
    foreach (var st in student)
    {
        Console.WriteLine(st.ID + "\t" + st.Name);
    }
}
```

清单 6-10. 分组运算符

### 分区运算符

分区运算符用于将集合或序列拆分为两部分，并通过应用这些分区运算符之一返回剩余的部分。它包含 `Take` 和 `Skip` 运算符。清单 6-11 和清单 6-12 展示了这两个运算符的示例：

#### Take

```csharp
var result = (from p in persons
              where p.Address.StartsWith("P")
              select p).Take(2);
foreach (var item in result)
{
    Console.WriteLine(item.ID + "\t" + item.Name);
}
```

清单 6-11. `Take` 运算符

#### Skip

```csharp
var result = (from p in persons
              where p.Address.StartsWith("P")
              select p).Skip(2);
foreach (var item in result)
{
    Console.WriteLine(item.ID + "\t" + item.Name);
}
```

清单 6-12. `Skip` 运算符

### 聚合

聚合函数用于计算查询并返回单个值。下面是一些聚合函数的清单：

#### Average

```csharp
var averageSalary = (from p in persons
                     select p.Salary).Average();
Console.WriteLine(averageSalary);
```

清单 6-13. `Average` 函数

#### Count

```csharp
var noOfPersons = (from p in persons
                   where p.Address.StartsWith("P")
                   select p).Count();
Console.WriteLine(noOfPersons);
```

清单 6-14. `Count` 函数

#### Max

```csharp
var maximumSalary = (from p in persons
                     select p.Salary).Max();
Console.WriteLine(maximumSalary);
```

清单 6-15. `Max` 函数

#### Min

```
var minimumSalary = (from p in persons
select p.Salary).Min();
Console.WriteLine(minimumSalary);
```
清单 6-16.
`Min` 函数

## LINQ to XML

在 C# 中与 XML 交互时，开发者需要使用 XML 查询语言（这有些复杂）来对 XML 数据执行基于 XML 的操作（如添加节点、删除节点等），即使用 `XmlDocument`、`XmlWriter` 和 `XmlReader` 类。LINQ 解决了这类问题，并提供了使用 LINQ 与 XML 数据交互的支持。你可以将 XML 文档加载到内存中，使用 LINQ 以简单的方式查询和修改文档。LINQ to XML 的主要优势在于，你可以像使用 LINQ 处理对象（LINQ to Object）或其他提供程序一样，以相同的方式将 LINQ 与 XML 结合使用。

命名空间 `System.Xml.Linq` 提供了在 C# 中与 XML 文档/数据交互所需的类。其中一些类包括：

1. `XAttribute`

2. `XComment`

3. `XContainer`

4. `XDeclaration`

5. `XDocument`

6. `XElement`

7. `XNamespace`

8. `XNode`

9. `XObject`

10. `XText`

其中一些类将在后续主题中用于演示使用 LINQ 对 XML 数据执行的不同操作。

### 创建 XML 数据

LINQ to XML 提供了以简单方式创建 XML 文档的功能。你可以使用上述类来创建 XML 文档/数据，例如 `XElement`（用于在 XML 文档中创建元素/节点）或 `XAttribute`（用于创建特定元素的属性）。清单 6-17 展示了如何使用提供的类以及 LINQ 的帮助来创建 XML 数据。

代码片段

```
XElement rootElement = new XElement("RootElement");
rootElement.Add(new XElement("Name", "Hamza Ali"));
rootElement.Add(new XElement("Age", "21"));
rootElement.Add(new XElement("Address", "Pakistan"));
rootElement.Save("Sample.xml");
```
清单 6-17.
创建 XML 数据

`XElement` 的构造函数是重载的。它接受元素的名称及其值等参数，并且你可以通过根元素或父元素的对象进一步添加子元素（如代码中添加的那样）。

上述代码的输出如下所示：

```
Hamza Ali

Pakistan

```

**注意**

你还可以在 XML 数据中的任意位置添加节点，例如在 XML 文档的特定位置追加节点。

### 更新 XML 数据

使用 LINQ to XML，你可以更新或删除特定节点或节点值。清单 6-18 展示了如何更新或删除某些特定节点或其值。

代码片段

```
string xmlData = @" 
Hamza Ali

Pakistan
";
XDocument document = new XDocument();
document = XDocument.Parse(xmlData);
// 如果年龄为 21，则读取 Name 节点
var readNode = (from p in document.Descendants()
where p.Element("Age").Value == "21"
select p.Element("Name")).FirstOrDefault();
Console.WriteLine("年龄为 21 的人的名字是: "+ readNode.Value);
// 将 Name（节点）的值更新为 "Ali Asad"
readNode.ReplaceWith("Ali Asad");
Console.WriteLine("节点值已更新");
// 现在可以将此 XML 保存到文档/文件中
document.Save("Sample.xml");
// 这将删除 Address 节点
document.Descendants().Where(s => s.Value == "Pakistan").Remove();
document.Save("Updated Sample 1.xml");
```
清单 6-18.
更新 XML 数据

现在你可以读取保存的 XML 文档，并获取更新后的内容。

### 读取 XML 数据

我们还可以使用 LINQ 读取全部或特定的 XML 数据。LINQ 提供了处理 XML 的简洁方式。你可以通过读取 XML 文件或 XML 字符串来读取 XML 数据。

例如，我们有一个字符串格式的 XML：

```
string xmlData = @" 
Hamza Ali

Pakistan
";
```

也可以从文件中读取 XML 数据。以下代码展示了如何从文件中读取字符串格式的 XML 数据：

```
// 从文件读取 xml
Stream xmlFromFile = File.Open("Sample.xml", FileMode.Open);
StreamReader reader = new StreamReader(xmlFromFile);
string xmlData= reader.ReadToEnd();
```

清单 6-19 展示了如何使用 LINQ 读取整个 XML 数据。

代码片段

```
string xmlData = @" 
Hamza Ali

Pakistan
";
XDocument document = new XDocument();
document = XDocument.Parse(xmlData);
var xml = (from p in document.Elements()
select p).ToList();
foreach (var item in xml)
{
Console.WriteLine(item.ToString());
}
```
清单 6-19.
读取 XML 数据

字符串格式的 XML 数据需要解析为 XML 文档，以便应用 LINQ 执行进一步的 LINQ to XML 操作。当字符串格式的 XML 数据被解析后，你可以使用其方法或属性。`Elements()` 方法获取 XML 文档（通过解析字符串格式的 XML 数据获得）的所有元素。

我们还可以根据具体场景在 XML 数据中搜索特定的元素、元素值或属性。

清单 6-20 展示了如何读取特定的元素（节点）或元素值。

代码片段

```
// 这将读取 Name 节点
var readNode = (from p in document.Descendants()
select p.Element("Name")).FirstOrDefault();
Console.WriteLine(readNode);
// 此查询将读取 Name（节点）的值
var readNodeValue = (from p in document.Descendants()
select p.Element("Name").Value).FirstOrDefault();
Console.WriteLine(readNodeValue);
```
清单 6-20.
读取特定节点

你还可以基于某些条件读取 XML，例如：

```
// 如果年龄为 21，则读取 Name 节点
var readNode = (from p in document.Descendants()
where p.Element("Age").Value == "21"
select p.Element("Name")).FirstOrDefault();
Console.WriteLine(readNode);
```

**注意**

在 XML 中，元素和节点是有区别的。节点可以是元素节点、属性节点、文本节点等，而元素则包括其开始标签和结束标签在内的所有内容。

## 总结

1. LINQ 是 C# 的一个特性，允许你处理不同类型的数据，并提供了一种简单而强大的方式来编写和维护查询。

2. LINQ 运算符对序列进行操作，并提供查询数据的灵活性，例如数据过滤、排序等。

3. 聚合函数是计算查询并返回单个值的函数。

4. LINQ 有两种基本语法：查询语法和方法语法。

5. LINQ 查询包含三个主要操作或步骤：获取数据源、创建查询和执行查询。

6. LINQ 查询有两种执行类型：延迟执行和立即执行。

7. LINQ to XML 提供了使用 LINQ 查询与 XML 数据交互的功能。

## 代码挑战

### 挑战 1：使用 LINQ to Object 执行 CRUD 操作

编写一个控制台应用程序，实现 CRUD（创建、读取、更新和删除）以及搜索功能。以国家（及其属性）作为数据源，并对其执行 LINQ 查询。

## 练习考试题

### 问题 1

你有以下代码：

```
int[] Marks = new int[] { 59, 24, 40, 100, 35, 75, 90 };
```

你需要获取所有大于 60 的分数。应该使用哪段代码？

```
A)  var query = Marks.Take(60);
B)  var query = Marks.Where(s => s > 60);
C)  var query = Marks.Any(s => s > 60);
D)  var query = from p in Marks
where p > 60
select p;
```

### 问题 2

为了执行查询，数据源必须由以下哪个实现：

1. `Enumerable` 或 `Queryable`

2. `Enumerable` 和 `Queryable`

3. `IEnumerable` 或 `IQueryable`

4. `IEnumerable` 和 `IQueryable`

### 问题 3

你开发了一个显示学生列表的应用程序。你需要每次显示 10 名学生，以此类推。你会使用哪段代码来实现此目的？

```
A) public static IEnumerable Page(IEnumerable source, int page, int pageSize)
{
return source.Skip((page - 1) * pageSize).Take(pageSize);
}
B) public static IEnumerable Page(IEnumerable source, int page, int pageSize)
{
return source.Skip((page - 1) * page).Take(pageSize);
}
C) public static IEnumerable Page(IEnumerable source, int page, int pageSize)
{
return source.Take((page - 1) * page).Skip(pageSize);
}
D) public static IEnumerable Page(IEnumerable source, int page, int pageSize)
{
return source.Take((page - 1) * pageSize).Skip(pageSize);
}
```

### 答案

1.  B & D  

2.  C  

3.  A