
![](img/cover.jpeg)

![图片 1](img/index-1_1.png)

**Visual C# 2005 的 LINQ**

法比奥·克劳迪奥·费拉基亚蒂

**Visual C# 2005 的 LINQ**

**版权 © 2006 归 法比奥·克劳迪奥·费拉基亚蒂 所有**

版权所有。未经版权所有者及出版商事先书面许可，不得以任何形式或任何方式（包括电子、机械、影印、录制或任何信息存储检索系统）复制或传播本作品的任何部分。

ISBN-13: 978-1-4302-0257-8

ISBN-10: 1-4302-0257-2

在美国印刷和装订 9 8 7 6 5 4 3 2 1

本书中可能出现商标名称。我们并非在每次出现商标名称时都使用商标符号，而仅以编辑方式使用这些名称，以利于商标所有者，无意侵犯商标权。

首席编辑：詹姆斯·赫德尔斯顿

技术审稿：维迪亚·弗拉特·阿加瓦尔

编辑委员会：史蒂夫·安格林、尤安·白金汉、加里·康奈尔、贾森·吉尔摩、乔纳森·根尼克、乔纳森·哈塞尔、詹姆斯·赫德尔斯顿、克里斯·米尔斯、马修·穆迪、多米尼克·沙克沙夫特、吉姆·萨姆瑟、凯尔·托马斯、马特·韦德

项目经理：凯莉·约翰斯顿

文案编辑经理：妮可·弗洛雷斯

文案编辑：坎迪斯·英格利希

助理制作总监：卡里·布鲁克斯-科波尼

排版：理查德·阿布尔斯

封面设计：库尔特·克拉梅斯

制造总监：汤姆·德博尔斯基

全球图书贸易发行：Springer-Verlag New York, Inc., 233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：201-348-4505，电子邮件：orders-ny@springer-sbm.com，或访问 http://www.springeronline.com。

有关翻译信息，请直接联系 Apress：2560 Ninth Street, Suite 219, Berkeley, CA 94710。电话：510-549-5930，传真：510-549-5939，电子邮件：info@apress.com，或访问 http://www.apress.com。

本书中的信息按“现状”提供，不附任何保证。尽管在编写本作品时已采取所有预防措施，但作者和 Apress 均不对因本书所含信息直接或间接引起或声称引起的任何损失或损害向任何个人或实体承担任何责任。

本书的源代码可在 http://www.apress.com 的“源代码/下载”部分获取。

*献给西莫娜：“你我永相随”——2005 年 8 月 5 日*

**目录**

关于作者 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . ix

致谢 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . xi

引言 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . xiii

■**第 1 章**

LINQ to Objects . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1

简介 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1

一个简单的 C# 3.0 LINQ to Objects 程序 . . . . . . . . . . . . . . . . . . . . . . . . . . . 1

扩展方法 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3

Lambda 表达式 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4

表达式树 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5

对象初始化表达式 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6

匿名类型 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7

隐式类型局部变量 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8

查询求值时间 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8


## 标准查询运算符（12）

- 限制运算符（18）
    - `Where`（18）

- 投影运算符（20）
    - `Select`（20）
    - `SelectMany`（21）

- 联接运算符（23）
    - `Join`（23）
    - `GroupJoin`（24）

- 分组运算符（26）
    - `GroupBy`（26）

- 排序运算符（30）
    - `OrderBy` 和 `OrderByDescending`（30）
    - `ThenBy` 和 `ThenByDescending`（31）
    - `Reverse`（34）

- 聚合运算符（34）
    - `Count` 和 `LongCount`（34）
    - `Sum`（35）
    - `Min` 和 `Max`（37）
    - `Average`（38）
    - `Aggregate`（40）

- 分区运算符（41）
    - `Take`（41）
    - `Skip`（41）
    - `TakeWhile`（42）
    - `SkipWhile`（43）

- 连接运算符（44）
    - `Concat`（44）

- 元素运算符（45）
    - `First`、`Last`、`FirstOrDefault` 和 `LastOrDefault`（45）
    - `Single` 和 `SingleOrDefault`（47）
    - `ElementAt` 和 `ElementAtOrDefault`（48）
    - `DefaultIfEmpty`（49）

- 生成运算符（49）
    - `Empty`（49）
    - `Range`（50）
    - `Repeat`（50）

- 限定运算符（51）
    - `All`（51）
    - `Any`（51）
    - `Contains`（52）

- 相等运算符（53）
    - `EqualAll`（53）

- 集合运算符（54）
    - `Distinct`（54）
    - `Intersect`（54）
    - `Union`（55）
    - `Except`（55）

- 转换运算符（56）
    - `OfType`（56）
    - `Cast`（56）
    - `ToSequence`（57）
    - `ToArray`（57）
    - `ToList`（58）
    - `ToDictionary`（58）
    - `ToLookup`（59）

- 小结（61）

## 第 2 章：LINQ to ADO.NET（63）

- 引言（63）

- 数据库交互（64）
    - 将类映射到数据库表（65）
    - 将字段和属性映射到表列（65）
    - 创建数据上下文（70）
    - 使用 LINQ to SQL 查询数据库（71）
    - 添加、修改和删除行（74）

- `DataContext`：高级功能（76）
    - 定义实体之间的关系（84）
        - 使用两个相关的实体类（84）
    - 其他 LINQ to SQL 功能（87）
    - `SQLMetal`（87）
    - `INotifyPropertyChanging` 接口（89）
    - 开放式并发与数据库事务（90）
    - 存储过程（95）
    - 用户定义函数（103）

```markdown
# 数据库创建 105

Visual Studio 2005 中的 LINQ to SQL 107

DLinq 设计器示例 107

调试 LINQ 应用程序 118

LINQ to DataSet 123

小结 126

## 第 3 章

### LINQ to XML 127

#### 引言 127

#### 查询 XML 127

#### 搜索属性值 130

#### Descendants 和 Ancestors 方法 131

#### 按内容类型查询 XML 132

#### 查询使用架构的 XML 文档 133

#### ElementsBeforeThis 和 ElementsAfterThis 方法 136

#### 其他功能 137

- `Parent` 137
- `HasElements` 和 `HasAttributes` 138
- `IsEmpty` 139
- `Declaration` 139

#### 创建和修改 XML 文档 140

#### 从头创建 XML 文档 140

- 使用 `XDeclaration` 类 142
- 使用 `XNamespace` 类创建 XML 文档 143
- 转换 XML 144

#### 加载和保存 XML 145

#### 修改 XML 147

- 在 XML 文档中插入元素 147
- 更新 XML 文档中的元素 149
- 删除 XML 文档中的元素 151

#### LINQ to XML 与 LINQ to SQL 153

#### 小结 156

## 关于作者

**FABIO CLAUDIO FERRACCHIATI** 是一位资深顾问以及使用微软技术的高级分析师/开发人员。他在 Brain Force（www.brainforce.com）的意大利分公司（www.brainforce.it）工作。他拥有微软认证 .NET 解决方案开发专家、微软认证 .NET 应用程序开发专家、微软认证专家等多项认证，并且是一位多产的作者和技术审稿人。在过去的十年里，他为意大利和国际杂志撰写了多篇文章，并合著了十多本关于各种计算机主题的书籍。

## 致谢

我要感谢许多人！Apress 的每一位员工都因他们的友善而值得特别感谢。尤其是我的老“虚拟”朋友 Ewan Buckingham，他建议我写这本书；还有 Jim Huddleston，他给了我支持、建议和技术指导。感谢 Kylie Johnston 在幕后的出色工作。感谢技术审稿人 Vidya Vrat Agarwal，他帮助我完善了这本书。最后，我要感谢我的朋友 Walter Folli，一位非常聪明的分析师/开发人员，他帮助我更好地理解了 ORM 相关的问题。

### 引言

在过去的 20 年里，面向对象的编程语言已经发展成为企业应用程序开发的主要工具。各种框架、API 和快速应用程序开发工具为它们提供了增强。然而，一直缺少的是一种将面向对象程序与关系数据库（以及其他不以对象形式存在的数据）紧密结合起来的方法。对象范式与关系范式在概念上存在差异，这导致了程序使用的对象与数据所在的表之间产生了显著的阻抗。ADO.NET 提供了访问关系数据的便捷接口，但不是面向对象的接口。例如，下面这段伪代码会非常酷：

```
// 表示雇员表的类
Employees e = new Employees();
// 将行标识符设置为 1
e.ID = 1;
// 检索 ID=1 的行
e.Retrieve();
// 将 Name 列的值改为 Alan
e.Name = "Alan";
// 修改数据库中的数据
e.Upate();
```

这段伪代码展示了一种面向对象的数据管理方法；开发人员看不到任何查询或 SQL 语句。你只需要思考要做什么，而不是怎么做。这种将面向对象技术与关系技术相结合的方法被称为对象关系映射（ORM）模型。

尽管微软已经在 Dynamics CRM 3.0 应用服务器中嵌入了 ORM 功能，并且很快会在 ADO.NET 3.0 中同样实现，但它尚未向 .NET 开发人员提供这种编程模型。为了运行一个简单的 SQL 查询，ADO.NET 程序员必须将 SQL 语句存储在 `Command` 对象中，将 `Command` 与 `Connection` 对象关联，并在该 `Connection` 对象上执行它，然后使用 `DataReader` 或其他对象来检索结果集。

例如，检索前面伪代码中访问的单个行，需要编写以下代码。

```csharp
// 指定数据库连接
SqlConnection c = new SqlConnection(...);
// 打开连接
c.Open();
// 指定 SQL 命令
SqlCommand cmd = new SqlCommand(@"
SELECT
*
FROM
Employees e
WHERE
e.ID = @p0
");
// 为参数添加值
cmd.Parameters.AddWithValue("@p0", 1);
// 执行命令
DataReader dr = c.Execute(cmd);
// 检索 Name 列的值
while (dr.Read()) {
    string name = dr.GetString(0);
}
// 使用另一个 Command 对象更新记录
...
// 关闭连接
c.Close();
```

这不仅比 ORM 代码多得多，而且 C# 编译器也无法根据查询返回的数据来检查我们的使用情况。当我们检索雇员姓名时，必须知道该列在数据库表中的位置，才能在结果中找到它。一个常见的错误是取错了列，导致运行时出现类型异常或错误数据。

ADO.NET 通过强类型 `DataSet` 向 ORM 迈进了一步。但我们仍然需要编写类似的代码，只是用 `DataAdapter` 代替了 `Command` 对象。`DataAdapter` 包含四个 `Command` 对象，分别对应数据库的四种操作——SELECT、DELETE、INSERT 和 UPDATE——我们必须用正确的 SQL 代码填充对应的对象。

.NET 还可以处理 XML 和非关系数据源，但此时我们需要了解其他查询信息的方式，例如 XPath 或 XQuery。SQL 和 XML 可以协同工作，但需要在适当的时机转换思维模式。

### 什么是 LINQ？
```

## 为什么选择 LINQ？

在 2005 年微软专业开发者大会（PDC）上，Anders Hejlsberg 及其团队提出了一种名为“语言集成查询”（LINQ）的新方法，它统一了 .NET 中数据检索的方式。LINQ 为从任何实现了 `IEnumerable<T>` 接口的对象中检索数据提供了统一途径。借助 LINQ，数组、集合、关系数据和 XML 均可成为数据源。

使用 LINQ，你可以用相同的语法从任何数据源中检索数据：

```csharp
var query = from e in employees
select e.name
```

![图 2](img/index-16_1.jpg)

这不是伪代码，而是 LINQ 语法，它与 SQL 非常相似。LINQ 团队的目标并非增加另一种数据访问方式，而是提供一套原生、集成的指令来查询任何类型的数据源。通过使用 C# 关键字，我们可以将数据访问代码作为 C# 的一部分来编写，C# 编译器将能够强制类型安全甚至逻辑一致性。LINQ 提供了一套丰富的指令来实现复杂查询，支持数据聚合、连接、排序等众多功能。

图 1 展示了 LINQ 功能的概览。顶层展示了为 LINQ 提供原生支持的语言。目前，只有 C# 3.0 和 Visual Basic 9.0 对 LINQ 提供了完整支持。

中间层代表了 LINQ 项目的三个主要部分：  
**LINQ to Objects** 是一个 API，它提供了一组*标准查询运算符*（SQO）方法，用于从类实现了 `IEnumerable<T>` 接口的任何对象中检索数据。这些查询针对内存中的数据执行。

**LINQ to ADO.NET** 增强了 SQO，使其能够处理关系数据。它由三部分组成（显示在图 1 的底层）：  
**LINQ to SQL**（前身为 DLinq）用于查询关系数据库，例如 Microsoft SQL Server。  
**LINQ to DataSet** 支持通过使用 ADO.NET 数据集和数据表进行查询。  
**LINQ to Entities** 是微软的 ORM 解决方案，允许开发者使用 Entities（ADO.NET 3.0 的一项功能）以声明方式指定业务对象的结构，并使用 LINQ 对其进行查询。

**LINQ to XML**（前身为 XLinq）不仅增强了 SQO，还包含大量针对 XML 的特性，用于 XML 文档的创建和查询。

*图 1\. LINQ 增加功能的数据域*

**注意**：我不介绍 LINQ to Entities，因为 ADO.NET 实体框架是 ADO.NET 3.0 的一项功能，并且尚未像其他可与 LINQ 配合使用的技术那样成熟。你需要自行学习 LINQ。

## 使用 LINQ 必备条件

LINQ 是 .NET 语言扩展以及支持这些扩展的类库的组合。

要使用它，你需要具备以下条件：

-   LINQ，可从 LINQ 项目网站 http://msdn.microsoft.com/data/ref/linq 获取。本书使用的是 2006 年 5 月的社区技术预览版（CTP）。
-   运行在 Windows 2000（Service Pack 4）、Windows Server 2003、Windows XP Pro（Service Pack 2）或 Windows Vista 上的 .NET 2.0。
-   要使用 LINQ 编写 C# 程序，你需要 Visual Studio 2005 或 Visual C# 2005 Express Edition。
-   要使用 LINQ to ADO.NET，你需要 SQL Server 2005、SQL Server 2005 Express Edition 或 SQL Server 2000。
-   如果你想将 LINQ 与 .NET 3.0（原 WinFX）一起使用，则需要 WinFX Runtime Beta 2。

## 资源

关于 LINQ 有许多优质资料：

-   LINQ 2006 年 5 月 CTP 包含一套完整的文档。
-   LINQ 项目主站（http://msdn.microsoft.com/data/ref/linq）包含论坛板块，成千上万的开发者在其中讨论 LINQ、寻求支持并报告缺陷。
-   在 http://shop.ecompanystore.com/mseventdvd/MSD_Shop.asp 你可以订购包含 PDC 2005 完整会议内容的 DVD，LINQ 就是在该会议上首次亮相的。
-   在 Channel 9 网站（http://channel9.msdn.com）上，Anders Hejlsberg 及其团队经常接受关于 LINQ 问题与开发的采访。

## 下一步是什么？


## 本书包含三章，每章分别介绍 LINQ 的一个主要方面。书中内容假定你熟悉 C# 的泛型、委托和匿名方法。

即使对这些主题没有深入了解，你也可以学习和使用 LINQ，但你对它们的了解越深入，就越能快速掌握 LINQ 的概念和实现方式。

第 1 章讨论 LINQ to Objects，并通过一个示例程序演示其主要功能。

第 2 章完整描述 LINQ to SQL（LINQ 用于访问关系数据的组件）及其强大的功能，并提供一个丰富的示例程序来展示其特性。

第 3 章介绍 LINQ to XML（LINQ 用于访问 XML 数据的组件）。你将看到如何从查询生成 XML，以及如何使用 LINQ 语法查询 XML 文档以检索数据。

## 第 1 章

## LINQ to Objects

本章我们将通过探索 LINQ 查询内存对象的功能来学习其基础知识。先从几个简单示例入手，了解使用 LINQ to Objects 编程涉及的内容，然后展示 LINQ 所有标准查询运算符的示例。

### 引言

数据域与对象域不同。当处理数组和集合这类对象时，我们使用迭代来检索其元素。如果希望基于内容而非索引来查找特定元素，就必须使用循环并逐个处理每个元素。例如，对于一个字符串数组，没有任何内置方法能检索出所有长度等于某个特定值的元素。

LINQ 通过提供一种统一的方式，使用熟悉的语法从任何数据源访问数据，从而解决了这一挑战。它让我们专注于处理数据，而不是如何访问数据。

LINQ to Objects 可用于任何实现了 `IEnumerable<T>` 接口的类。让我们看看它是如何工作的。

### 一个简单的 C# 3.0 LINQ to Objects 程序

清单 1-1 是一个控制台程序片段，它使用 LINQ to Objects 显示数组中的特定元素。

*清单 1-1. 对 `List<T>` 使用 LINQ to Objects*

```
List<Person> people = new List<Person> {

{ ID = 1, IDRole = 1, LastName = "Anderson", FirstName

= "Brad"},

{ ID = 2, IDRole = 2, LastName = "Gray", FirstName =

"Tom"}

};

var query = from p in people

where p.ID == 1

**firstPress: LINQ to Objects* select new { p.FirstName, p.LastName };

ObjectDumper.Write(query);
```

在清单 1-1 中，你定义了一个 `Person` 对象的集合，并插入了几个元素。`List<T>` 是一个实现了 `IEnumerable<T>` 的泛型类，因此它适合用于 LINQ 查询。

接下来声明一个变量 `query` 来保存 LINQ 查询的结果。现在不必担心 `var` 关键字，本章稍后的“隐式类型局部变量”中会讨论它。

你将 `query` 初始化为一个 LINQ *查询表达式*。`from` 子句指定数据源。变量 `p` 表示 `people` 集合中的一个对象。`where` 子句指定从数据源中选择的条件。你希望只检索 ID 等于 1 的人，因此指定了一个布尔表达式 `p.ID == 1`。

最后，`select` 子句指定你感兴趣检索的 `Person` 数据。

`ObjectDumper` 类是一个方便生成格式化输出的实用工具。它只有一个方法 `Write()`，包含三个重载（`ObjectDumper.cs` 源代码和 `ObjectDumper.dll` 程序集都随 LINQ 下载提供）。运行程序时，你会看到如图 1-1 所示的结果。

***图 1-1. 使用 LINQ 查询列表***

这个非常简单的示例使用了 C# 3.0 的新特性。首先是查询表达式，它类似于 SQL 中使用的表达式，允许开发者使用他们已经习惯的查询语言语法。当编译器在代码中发现查询表达式时，会将该表达式转换为 C# 方法调用。清单 1-2 展示了清单 1-1 中的查询表达式是如何转换的。

*清单 1-2. 转换后的 LINQ to Objects 代码*



```markdown
var query = people
    .Where(p => p.ID == 1)
    .Select(p => new { p.FirstName, p.LastName } );

`from` 关键字已被移除，只剩下要执行查询的集合 `people`。`where` 和 `select` 子句被转换为两个方法调用：分别是 `Where<T>()` 和 `Select<T>()`。它们被串联起来，使得 `Where` 方法的结果由 `Select` 方法进行筛选。

![图 4](img/index-20_1.jpg)

*第一版：LINQ to Objects* 3

你可能会想这是如何实现的。C# 2.0 并没有为 `List<T>` 类提供这些方法。此外，LINQ 运行在 .NET 2.0 上，安装 LINQ 并不会替换任何 .NET 2.0 程序集。答案就是扩展方法。

## 扩展方法

顾名思义，扩展方法用新方法扩展现有的 .NET 类型。例如，通过对 `string` 使用扩展方法，可以添加一个新方法，将字符串中的每个空格转换为下划线。清单 1-3 提供了一个扩展方法的示例。

*清单 1-3. 扩展方法*

```
public static string SpaceToUnderscore(this string source)
{
    char[] cArray = source.ToCharArray();
    string result = null;
    foreach (char c in cArray)
    {
        if (Char.IsWhiteSpace(c))
            result += "_";
        else
            result += c;
    }
    return result;
}
```

这里定义了一个扩展方法 `SpaceToUnderscore()`。要指定扩展方法，需要在第一个方法参数前插入关键字 `this`，这向编译器表明你想要扩展的类型。注意，该方法及其所属类都必须是 `static` 的。你可以像使用任何其他 `string` 方法一样使用 `SpaceToUnderscore()`。

图 1-2 展示了执行该方法的结果。

*图 1-2. 调用扩展方法*

*第一版：LINQ to Objects* `where` 和 `select` 子句转换而来的 `Where<T>` 和 `Select<T>` 方法是为 `IEnumerable<T>` 接口定义的扩展方法。它们位于 `System.Query` 命名空间中。

> **注意** ➡ 2006 年 5 月 CTP 版 LINQ 安装中包含 `Sequence.cs` 文件（位于 `Docs` 目录）。该文件包含了 `System.Query` 命名空间中所有扩展方法的源代码。

只需添加新的 `System.Query` 命名空间，就可以对任何实现 `IEnumerable<T>` 的类型使用 LINQ。你不需要安装新版本的 .NET 或替换任何现有程序集。不过，在实现和使用扩展方法时，确实需要考虑几件事：

- 如果扩展方法与实例方法具有相同的签名，则优先使用实例方法。
- 属性、事件和运算符不可扩展。

## Lambda 表达式

C# 3.0 的另一项新特性是 lambda 表达式。该特性简化了委托和匿名方法的编码。

我们前面看到的 `Where<T>` 方法的参数就是一个 lambda 表达式的例子：

`Where(p => p.ID == 1)`

Lambda 表达式允许我们编写可以作为参数传递给方法的函数，例如，为后续计算提供谓词。

你可以使用类似清单 1-4 中的代码来获得相同的结果，但 lambda 表达式的语法更简单。

*清单 1-4. Lambda 表达式语法的替代方案*

```
Func<Person, bool> filter = delegate(Person p) { return p.ID == 1; };
var query = people
    .Where(filter)
    .Select(p => new { p.FirstName, p.LastName } );
ObjectDumper.Write(query);
```

*第一版：LINQ to Objects* 5

Lambda 表达式的另一个优点是，它们使你能使用表达式树来执行表达式分析。

## 表达式树

LINQ 可以在运行时将 lambda 表达式视为数据。`Expression<T>` 类型表示一个可以在运行时计算和更改的表达式树。它是一个内存中的分层数据表示，其中每个树节点都是整个查询表达式的一部分。将有表示条件的节点、表达式左右部分的节点等等。

表达式树使得自定义 LINQ 的方式成为可能
```


`它在构建查询时生效。例如，LINQ 原生不支持的数据库提供程序可以提供库，用于将 LINQ 表达式树转换为数据库查询。

清单 1-5 演示了如何使用表达式树表示 lambda 表达式。

*清单 1-5. 使用表达式树*

```
Expression<Func<Person, bool>> e = p => p.ID == 1;
BinaryExpression body = (BinaryExpression)e.Body;
MemberExpression left = (MemberExpression)body.Left;
ConstantExpression right = (ConstantExpression)body.Right;

Console.WriteLine(left.ToString());
Console.WriteLine(body.NodeType.ToString());
Console.WriteLine(right.Value.ToString());
```

首先定义一个 `Expression<T>` 变量 `e`，并将要计算的 lambda 表达式赋值给它。然后通过 `Expression<T>` 对象的 `Body` 属性获取表达式的“主体”。其 `Left` 和 `Right` 属性分别包含表达式的左操作数和右操作数。根据表达式的不同，这些属性会采用公式中表示的相关类型。在更复杂的情况下，你不知道要转换成的类型，因此必须使用 switch 表达式来处理所有可能的情况。在本例中，左侧是 `List<Person>` 类型的成员，右侧是常量。你需要将这些属性强制转换为适当的类型。

![图 5](img/index-23_1.jpg)

*初版：LINQ to Objects* 图 1-3 显示了运行清单 1-5 中代码片段的结果。

***图 1-3. 显示表达式树的节点*** 结果清晰明了：`Left` 属性提供表达式的左侧部分 `p.ID`；`Right` 属性提供表达式的右侧部分 `1`；而 `Body` 属性则提供一个符号，描述表达式的条件。此处 `EQ` 代表 *等于*。

## 对象初始化表达式

清单 1-1 中的代码使用了另一个 C# 3.0 特性，称为*对象初始化表达式*：

```
List<Person> persons = new List<Person> {
    { ID = 1, IDRole = 1, LastName = "Anderson", FirstName = "Brad"},
    { ID = 2, IDRole = 2, LastName = "Gray", FirstName = "Tom"}
};
```

就像数组初始化器一样，对象初始化表达式允许我们在不调用构造函数且不设置属性的情况下初始化一个新对象。让我们看看清单 1-6 中的示例。

*清单 1-6. 使用对象初始化表达式*

```
// 标准的对象创建和初始化
Person p1 = new Person();
p1.FirstName = "Brad";
p1.LastName = "Anderson";
ObjectDumper.Write(p1);

// 对象初始化表达式
Person p2 = new Person { FirstName="Tom", LastName = "Gray" };
ObjectDumper.Write(p2);
```

使用对象初始化表达式，你可以直接创建对象，并仅用一条语句设置其属性。不过，你也可以像清单 1-4 那样编写代码，*无需*指定正在实例化的类。

`.Select(p => new { p.FirstName, p.LastName }`

这不是错误，而是另一个新特性，称为*匿名类型*，我将在接下来介绍它。

## 匿名类型

在清单 1-1 中，注意对象初始化表达式中 `new` 关键字之后没有指定类型。编译器为我们创建了一个局部范围的匿名类型。

匿名类型允许我们动态处理查询结果，而无需显式定义类来表示它们。当编译器遇到清单 1-1 中的

`select new { p.FirstName, p.LastName };`

时，它会透明地创建一个包含两个属性的新类，每个参数对应一个属性（参见清单 1-7）。

*清单 1-7. 匿名类型的类*

```
internal class ???
{
    private string _firstName;
    private string _lastName;
    publi c string FirstName {
        get { return _firstName; }
        set { firstName = value; }
    }
    publi c string LastName {
        get { return _lastName; }
        set { lastName = value; }
    }
}
```

如清单 1-7 所示，属性名称直接取自 `Person` 类中指定的字段。但你也可以使用以下语法显式指定匿名类型的属性：

## 隐式类型局部变量

`new { firstName = p.FirstName, lastName = p.LastName };` 要在代码中使用匿名类型，你必须注意新名称和大小写敏感的语法。例如，要打印全名，你可以使用以下代码：

`Console.WriteLine("Full Name = {0} {1}", query.firstName, query.lastName);`

请记住，匿名类型本身无法在代码中直接引用。如果你不知道新类型的名称，如何访问查询的结果呢？编译器会通过类型推断为你处理此事。我们接下来会讨论这一点。

## 隐式类型局部变量

C# 中新增了一个关键字 `var`。编译器看到它时，会根据初始化变量的表达式的类型隐式定义变量的类型。虽然匿名类型必须使用 `var`，但在其他情况下也可以使用，例如：

- `var i = 5;` 等效于 `int i = 5;`
- `var s = "this is a string";` 等效于 `string s = "this is a string";`

隐式类型局部变量必须带有初始值设定项。例如，下面的声明是无效的：

`var s; // wrong definition, no initializer`

正如你所想的，隐式类型对于复杂的查询结果非常有用，因为它免去了为每个结果定义自定义类型的需要。

注意 ➡ 隐式类型局部变量不能用作方法参数。

## 查询计算时机

理解查询在运行时何时计算是很重要的。

在清单 1-1 中，在调用 `ObjectDumper` 的 `Write` 方法之前，查询执行不会发生任何操作。清单 1-8 展示了该方法背后的代码：

*清单 1-8. ObjectDumper 辅助类的核心方法*

```csharp
private void WriteObject(string prefix, object o) {

if (o == null || o is ValueType || o is string) {

WriteIndent();

*firstPress: LINQ to Objects* 9

Write(prefix);

WriteValue(o);

WriteLine();

}

else if (o is IEnumerable) {

foreach (object element in (IEnumerable)o) {

if (element is IEnumerable && !(element is string)) {

WriteIndent();

Write(prefix);

Write("...");

WriteLine();

if (level < depth) {

level++;

WriteObject(prefix, element);

level--;

}

}

else {

WriteObject(prefix, element);

}

}

}

else {

MemberInfo[] members = o.GetType().GetMembers(

BindingFlags.Publi c | BindingFlags.Instance);

WriteIndent();

Write(prefix);

bool propWritten = false;

foreach (MemberInfo m in members) {

FieldInfo f = m as FieldInfo;

PropertyInfo p = m as PropertyInfo;

if (f != null || p != null) {

if (propWritten) {

WriteTab();

}

else {

propWritten = true;

}

Write(m.Name);

Write("=");

Type t = f != null ? f.FieldType : p.PropertyType;

if (t.IsValueType || t == typeof(string)) {

WriteValue(

f != null ? f.GetValue(o) : p.GetValue(o, null));

}

else {

if (typeof(IEnumerable).IsAssignableFrom(t)) {

Write("...");

**firstPress: LINQ to Objects*

}

else {

Write("{ }");

}

}

}

}

if (propWritten) WriteLine();

if (level < depth) {

foreach (MemberInfo m in members) {

FieldInfo f = m as FieldInfo;

PropertyInfo p = m as PropertyInfo;

if (f != null || p != null) {

Type t = f != null ? f.FieldType : p.PropertyType;

if (!(t.IsValueType || t == typeof(string))) {

object value =

f != null ? f.GetValue(o) : p.GetValue(o,

null);

if (value != null) {

level++;

WriteObject(m.Name + ": ", value);

level--;

}

}

}

}

}

}

}
```

`Write` 方法内部调用了私有方法 `WriteObject`，这才是整个 `ObjectDumper` 类的真正核心。在代码的第一部分，它会检查对象是否为 null、字符串或表示值类型的对象。如果是值类型，则直接输出，不做其他检查。而如果参数对象 `o` 实现了 `IEnumerable<T>` 接口，该方法会遍历参数中的每个元素，以检查其他元素是否也实现了 `IEnumerable<T>`。如果没有，则会再次将对象传递给同一方法，该方法将使用 .NET 反射来获取其值。


查询表达式在 `foreach` 语句中被求值。这一行为由定义在 `System.Query` 命名空间中的方法（在 LINQ 中称为标准查询运算符，详见下一节）所使用的 `yield` 关键字保证。举例来说，我们看看清单 1-9 中 `Where<T>` 方法的主体：

firstPress: LINQ to Objects 11

**清单 1-9. Sequence.cs 类文件中 `Where<T>` 方法的主体**

```csharp
publi c static IEnumerable<T> Where<T>(
    this IEnumerable<T> source, Func<T, bool> predicate)
{
    if (source == null) throw Error.ArgumentNull("source");
    if (predicate == null) throw Error.ArgumentNull("predicate");
    return WhereIterator<T>(source, predicate);
}

static IEnumerable<T> WhereIterator<T>(
    IEnumerable<T> source, Func<T, bool> predicate)
{
    foreach (T element in source) {
        if (predicate(element)) yield return element;
    }
}
```

`Where<T>` 方法在检查两个参数均不为 `null` 之后，会调用私有的 `WhereIterator<T>` 方法。  
（如果任一参数为 `null`，则不会调用 `WhereIterator<T>`。）在 `WhereIterator<T>` 方法中，使用 `yield` 关键字来收集满足由 `predicate` 委托函数所表示条件的元素。

可以通过 `ToList` 和 `ToArray` 方法缓存查询结果。我们来看清单 1-10 中的示例：

**清单 1-10. 实际运行中的 `ToArray()` 方法**

```csharp
List<Person> people = new List<Person> {
    { ID = 1, IDRole = 1, LastName = "Anderson", FirstName = "Brad"},
    { ID = 2, IDRole = 2, LastName = "Gray", FirstName = "Tom"}
};

var query = people
    .Where(p => p.ID == 1)
    .Select(p => new { p.FirstName, p.LastName })
    .ToArray();

ObjectDumper.Write(query);
people[0].FirstName = "Fabio";
ObjectDumper.Write(query);
```

![Image 6](img/index-29_1.jpg)

firstPress: LINQ to Objects  
在清单 1-10 中，代码使用 `ToArray` 方法缓存了查询结果。如图 1-4 的输出所示，即使代码修改了 `List<T>` 集合中的某个元素，由于结果已被缓存，查询返回的结果仍保持不变。

**图 1-4. 清单 1-10 中 `ToArray()` 示例的输出**

## 标准查询运算符

LINQ 提供了一套称为*标准查询运算符*（SQO）的 API，以支持我们在 SQL 中所惯用的那些操作。你已经用过了 C# 的 `select` 和 `where` 关键字，它们分别映射到 LINQ 的 `Select` 和 `Where` 这两个 SQO——与所有 SQO 一样，它们实际上是 `System.Query.Sequence` 静态类的方法。表 1-1 完整列出了 SQO。

### 表 1-1. 按操作分组列出的 LINQ 标准查询运算符

| 操作 | 运算符 | 描述 |
|------|--------|------|
| 聚合 | `Aggregate` | 对序列应用一个函数 |
| 平均值 | `Average` | 计算序列上的平均值 |
| 计数/长计数 | `Count` / `LongCount` | 统计序列中的元素数量 |
| 最大值 | `Max` | 返回数值序列中的最大值 |
| 最小值 | `Min` | 返回数值序列中的最小值 |
| 求和 | `Sum` | 返回序列中所有数值的总和 |
| 连接 | `Concat` | 合并两个序列中的元素 |
| 转换 | `Cast` | 将序列中的元素强制转换为指定类型 |
|      | `OfType` | 筛选序列中的元素，仅返回那些属于指定类型的元素 |
|      | `ToArray` | 将序列转换为数组 |
|      | `ToDictionary` | 从序列创建一个 `Dictionary<K,E>` |
|      | `ToList` | 从序列创建一个 `List<T>` |
|      | `ToLookup` | 从序列创建一个 `Lookup<K,T>` |
|      | `ToSequence` | 将参数转换为 `IEnumerable<T>` 类型返回 |
| 元素 | `DefaultIfEmpty` | 为空序列提供一个默认元素 |
|      | `ElementAt` | 返回序列中指定索引处的元素 |
|      | `ElementAtOrDefault` | 与 `ElementAt` 类似，但当指定索引超出范围时返回默认元素 |
|      | `First` | 返回序列中的第一个元素 |
|      | `FirstOrDefault` | 与 `First` 类似，但当序列中第一个元素不可用时返回默认元素 |
|      | `Last` | 返回序列中的最后一个元素 |
|      | `LastOrDefault` | 与 `Last` 类似，但当序列中最后一个元素不可用时返回默认元素 |
|      | `Single` | 返回序列中的唯一元素 |



## LINQ to Objects 运算符

满足作为参数指定的条件的元素

`SingleOrDefault`：类似于 `Single`，但当序列中未找到单个元素时返回默认值

### 相等运算

| 运算符 | 描述 |
| --- | --- |
| `EqualAll` | 检查两个序列是否相等 |

### 生成运算

| 运算符 | 描述 |
| --- | --- |
| `Empty` | 返回指定数据类型的空序列 |
| `Range` | 根据两个数字的范围生成数字序列 |
| `Repeat` | 通过重复指定元素指定次数来生成序列 |

### 分组运算

| 运算符 | 描述 |
| --- | --- |
| `GroupBy` | 对序列的元素进行分组 |

### 联接运算

| 运算符 | 描述 |
| --- | --- |
| `GroupJoin` | 基于匹配键对两个序列执行分组联接 |
| `Join` | 基于匹配键对两个序列执行内联接 |

*firstPress: LINQ to Objects* 15

### 排序运算

| 运算符 | 描述 |
| --- | --- |
| `OrderBy` | 根据一个或多个键对序列的元素进行排序 |
| `OrderByDescending` | 类似于 `OrderBy`，但按逆序对序列排序 |
| `Reverse` | 反转序列的元素 |
| `ThenBy` | 用于在 `OrderBy` 或 `OrderByDescending` 运算符指定的第一个键之后指定附加排序键 |
| `ThenByDescending` | 类似于 `ThenBy`，但按逆序对序列排序 |

### 分区运算

| 运算符 | 描述 |
| --- | --- |
| `Skip` | 跳过序列中指定数量的元素，然后返回序列的剩余部分 |
| `SkipWhile` | 类似于 `Skip`，但要跳过的元素数量由布尔条件定义 |
| `Take` | 从序列中取出指定数量的元素，并跳过序列的剩余部分 |
| `TakeWhile` | 类似于 `Take`，但要取出的元素数量由布尔条件定义 |

### 投影运算

| 运算符 | 描述 |
| --- | --- |
| `Select` | 定义要从序列中选取的元素 |
| `SelectMany` | 对序列执行一对多元素的投影 |

*（续）*

**firstPress: LINQ to Objects* 

### 限定符运算

| 运算符 | 描述 |
| --- | --- |
| `All` | 根据提供的条件检查序列的所有元素 |
| `Any` | 检查序列是否有任何元素满足提供的条件 |
| `Contains` | 检查序列中是否存在某个元素 |

### 限制运算

| 运算符 | 描述 |
| --- | --- |
| `Where` | 根据提供的条件筛选序列 |

### 集合运算

| 运算符 | 描述 |
| --- | --- |
| `Distinct` | 返回序列中的非重复元素 |
| `Except` | 生成两个序列元素差集组成的序列 |
| `Intersect` | 生成两个序列交集元素组成的序列 |
| `Union` | 生成两个序列并集组成的序列 |

在本章的剩余部分，我们将仔细研究每个运算符，并举例说明其功能。示例将基于使用数字的数值序列，以及使用更复杂序列的类（如 `Person`、`Role` 和 `Salary`）。`清单 1-11` 展示了这些类。

*清单 1-11\. Person、Role 和 Salary 类*

```csharp
class Person
{
    int _id;
    int _idRole;
    string _lastName;
    string _firstName;

*firstPress: LINQ to Objects* 17

    publi c int ID
    {
        get { return _id; }
        set { _id = value; }
    }

    publi c int IDRole
    {
        get { return _idRole; }
        set { _idRole = value; }
    }

    publi c string LastName
    {
        get { return _lastName; }
        set { _lastName = value; }
    }

    publi c string FirstName
    {
        get { return _firstName; }
        set { _firstName = value; }
    }
}

class Role
{
    int _id;
    string _roleDescription;

    publi c int ID
    {
        get { return _id; }
        set { _id = value; }
    }

    publi c string RoleDescription
    {
        get { return _roleDescription; }
        set { _roleDescription = value; }
    }
}

class Salary
{
    int _idPerson;
    int _year;

**firstPress: LINQ to Objects* 
    double _salary;

    publi c int IDPerson
    {
        get { return _idPerson; }
        set { _idPerson = value; }
    }

    publi c int Year
    {
        get { return _year; }
        set { _year = value; }
    }

    publi c double SalaryYear
    {
        get { return _salary; }
        set { _salary = value; }
    }
}
```

`Person` 类提供了四个属性，其中一个是与第二个类 `Role` 匹配的键。`Role` 类提供了两个公共属性，用于存储角色标识符及其描述。

`Salary` 类提供了 `IDPerson` 外键，用于与 `Person` 类联接。

现在让我们来看看所有运算符，从最常用的开始。

**限制运算符**

只有一个限制运算符：`Where`。

`Where`



## LINQ 对象查询

最常用的 LINQ 运算符之一是 `Where`。它根据作为参数提供的谓词来限制查询返回的序列。

```csharp
public static IEnumerable<T> Where<T>(this IEnumerable<T> source, Func<T, bool> predicate);
public static IEnumerable<T> Where<T>(this IEnumerable<T> source, Func<T, int, bool> predicate);
```

![Image 7](img/index-36_1.jpg)

*firstPress：LINQ 对象查询* 19

这两种形式的区别在于第二个参数 `predicate`（谓词）。它指定了需要对序列中每个元素检查的条件。第二种形式还接受一个 `int` 参数，表示源序列中元素的从零开始的 `index`（索引）。

这两个运算符都是对 `IEnumerable<T>` 类型的扩展。我们来看几个例子。

代码清单 1-12 中的代码片段使用了 `Where`（通过 C# 的 `where` 关键字）来检索序列中所有 `FirstName` 等于 `Brad` 的元素。图 1-5 展示了输出结果。

*代码清单 1-12。Where 运算符实战*

```csharp
List<Person> people = new List<Person> {
    { ID = 1, IDRole = 1, LastName = "Anderson", FirstName = "Brad" },
    { ID = 2, IDRole = 2, LastName = "Gray", FirstName = "Tom" }
};
var query = from p in people
            where p.FirstName == "Brad"
            select p;
ObjectDumper.Write(query);
```

***图 1-5。代码清单 1-12 的输出***

代码清单 1-13 使用了第二种形式的 `Where`。

*代码清单 1-13。带索引的 Where 用法*

```csharp
List<Person> people = new List<Person> {
    { ID = 1, IDRole = 1, LastName = "Anderson", FirstName = "Brad" },
    { ID = 2, IDRole = 2, LastName = "Gray", FirstName = "Tom" },
    { ID = 3, IDRole = 2, LastName = "Grant", FirstName = "Mary" }
};
var query = people.Where((p, index) => p.IDRole == index);
ObjectDumper.Write(query);
```

*ec776dc60f334d05f9abd7a3c45508ef*

![Image 8](img/index-37_1.jpg)

*firstPress：LINQ 对象查询* 在本例中，条件返回了索引等于 `IDRole` 的每一个序列元素。从 `people` 数据源可以看出，只有最后一个元素满足此条件，如图 1-6 所示。

***图 1-6。代码清单 1-13 中 Where 示例的输出***

### 投影运算符

有两个投影运算符：`Select` 和 `SelectMany`。

#### Select

就像 SQL 中的 `SELECT` 一样，`Select` 运算符指定要检索哪些元素。

```csharp
public static IEnumerable<S> Select<T, S>(this IEnumerable<T> source, Func<T, S> selector);
public static IEnumerable<S> Select<T, S>(this IEnumerable<T> source, Func<T, int, S> selector);
```

两个运算符都扩展了 `IEnumerable<T>` 类型。它们的区别在于第二个参数。第一种形式接受一个 `selector`（选择器）函数，我们可以在其中定义要选取的元素；第二种形式还接受一个从零开始的 `index`，表示元素在序列中的位置。我们来看几个例子。代码清单 1-14 中的代码片段返回序列中的所有元素，就像 SQL 中的 `SELECT *`。图 1-7 展示了输出结果。

*代码清单 1-14。使用 Select 的第一种形式*

```csharp
List<Person> people = new List<Person> {
    { ID = 1, IDRole = 1, LastName = "Anderson", FirstName = "Brad" },
    { ID = 2, IDRole = 2, LastName = "Gray", FirstName = "Tom" },
    { ID = 3, IDRole = 2, LastName = "Grant", FirstName = "Mary" }
};
var query = from p in people
            select p;
ObjectDumper.Write(query);
```

![Image 9](img/index-38_1.jpg)

![Image 10](img/index-38_2.jpg)

*firstPress：LINQ 对象查询* 21

***图 1-7。代码清单 1-14 的输出***

代码清单 1-15 使用索引来指定元素在序列中的位置。

*代码清单 1-15。在 Select 中使用索引*

```csharp
List<Person> people = new List<Person> {
    { ID = 1, IDRole = 1, LastName = "Anderson", FirstName = "Brad" },
    { ID = 2, IDRole = 2, LastName = "Gray", FirstName = "Tom" },
    { ID = 3, IDRole = 2, LastName = "Grant", FirstName = "Mary" }
};
var query = people.Select((p, index) => new { Position = index, p.FirstName, p.LastName });
ObjectDumper.Write(query);
```

这段代码创建了一个匿名类型，由人的全名以及该人在序列中的位置索引组成。输出结果见图 1-8。

***图 1-8。代码清单 1-15 的输出***

#### SelectMany


`这个运算符类似于 Select，因为它允许我们定义要从序列中选取的元素。区别在于返回类型。

*第一版：LINQ to Objects* public static `IEnumerable<S>` `SelectMany<T, S>`(
    `this IEnumerable<T>` `source`, `Func<T, IEnumerable<S>>` `selector`);

public static `IEnumerable<S>` `SelectMany<T, S>`(
    `this IEnumerable<T>` `source`, `Func<T, int, IEnumerable<S>>` `selector`);

借助 `SelectMany` 的 `selector` 参数返回的 `IEnumerable<S>` 类型，可以将多个投影操作串联在一起，无论是针对不同的序列，还是基于前一个查询的结果。

`SelectMany` 运算符扩展了 `IEnumerable<T>` 类型。`selector` 参数有两种格式：第一种返回 `IEnumerable<S>` 类型，第二种额外需要一个从零开始的索引，用于指定元素在序列中的位置。

清单 1‑16 和 1‑17 阐明了 `Select` 和 `SelectMany` 之间的区别。

*清单 1-16. SelectMany 方法演示*

```
List<Person> people = new List<Person> {
    { ID = 1, IDRole = 1, LastName = "Anderson", FirstName = "Brad"},
    { ID = 2, IDRole = 2, LastName = "Gray", FirstName = "Tom"},
    { ID = 3, IDRole = 2, LastName = "Grant", FirstName = "Mary"}
};

List<Role> roles = new List<Role> {
    { ID = 1, RoleDescription = "Manager" },
    { ID = 2, RoleDescription = "Developer" }
};

var query = from p in people
            where p.ID == 1
            from r in roles
            where r.ID == p.IDRole
            select new { p.FirstName, p.LastName, r.RoleDescription };

ObjectDumper.Write(query);
```

这段代码片段获得了类似于数据库联接的结果，其中第一个查询的结果被用于另一个序列，以获取与匹配条件对应的元素。有趣的是

![Image 11](img/index-40_1.jpg)

*第一版：LINQ to Objects* 23

分析编译器如何转换清单 1‑16 中使用的查询表达式模式，以生成运算符方法调用（参见清单 1‑17）。图 1‑9 显示了输出结果。

*清单 1-17. 转换后的清单 1-16*

```
var query = people
    .Where(p => p.ID == 1)
    .SelectMany(p => roles
        .Where(r => r.ID == p.ID)
        .Select(r => new {
            p.FirstName, p.LastName, r.RoleDescription
        }));
```

***图 1-9. 清单 1-16 和 1-17 的输出***

`SelectMany` 允许我们处理另一个序列，因为它返回 `IEnumerable<S>`，其中 `S` 就是那个序列。如果使用 `Select` 运算符而不是 `SelectMany`，我们将得到一个 `IEnumerable<List<T>>`。这个对象不是由序列本身组成，而是由 `List<T>` 元素组成。

### 联接运算符

有两个联接运算符：`Join` 和 `GroupJoin`。

#### Join

与 SQL 中的 `INNER JOIN` 类似，`Join` 运算符基于作为参数提供的匹配键组合两个序列。`Join` 运算符没有重载。

```
public static IEnumerable<V> Join<T, U, K, V>(
    this IEnumerable<T> outer,
    IEnumerable<U> inner,
    Func<T, K> outerKeySelector,
    Func<U, K> innerKeySelector,
    Func<T, U, V> resultSelector);
```

`Join` 运算符扩展了 `IEnumerable<T>` 类型。第一个参数是要联接的两个序列之一，它将根据指定为 `outerKeySelector` 参数的函数进行求值。第二个参数包含内部序列，在

![Image 12](img/index-41_1.jpg)

*第一版：LINQ to Objects* 根据指定为 `innerKeySelector` 参数的函数对内部元素进行求值时使用。对于每个匹配的内部元素，将对内部和外部元素对求值最后一个参数所指定的 `resultSelector` 函数，并返回结果对象。清单 1‑18 提供了一个示例。图 1‑10 显示了输出结果。

*清单 1-18. Join 运算符演示*

```
List<Person> people = new List<Person> {
    { ID = 1, IDRole = 1, LastName = "Anderson", FirstName = "Brad"},
    { ID = 2, IDRole = 2, LastName = "Gray", FirstName = "Tom"},
    { ID = 3, IDRole = 2, LastName = "Grant", FirstName = "Mary"}
};

List<Role> roles = new List<Role> {
    { ID = 1, RoleDescription = "Manager" },
    { ID = 2, RoleDescription = "Developer" }
};

var query = from p in people
            join r in roles on p.IDRole equals r.ID
```


```markdown
select new { p.FirstName, p.LastName,
r.RoleDescription };
ObjectDumper.Write(query);

***图 1-10. 清单 1-18 的输出***

#### GroupJoin

此操作符类似于`Join`，但它返回的结果类型为`IEnumerable<S>`，其中`S`是一个新序列。

```
public static IEnumerable<V> GroupJoin<T, U, K, V>(
    this IEnumerable<T> outer,
    IEnumerable<U> inner,
    Func<T, K> outerKeySelector,
    Func<U, K> innerKeySelector,
    *firstPress: LINQ to Objects* 25
    Func<T, IEnumerable<U>, V> resultSelector);
```

当我们必须实现特定连接（如 SQL 的 `LEFT OUTER` 连接）时，此操作符非常有用。清单 1-19 提供了一个示例：

*清单 1-19. GroupJoin 实战*

```
List<Person> people = new List<Person> {
    { ID = 1, IDRole = 1, LastName = "Anderson", FirstName = "Brad"},
    { ID = 2, IDRole = 2, LastName = "Gray", FirstName = "Tom"},
    { ID = 3, IDRole = 2, LastName = "Grant", FirstName = "Mary"},
    { ID = 4, IDRole = 3, LastName = "Cops", FirstName = "Gary"}
};

List<Role> roles = new List<Role> {
    { ID = 1, RoleDescription = "Manager" },
    { ID = 2, RoleDescription = "Developer" }
};

var query = from p in people
            join r in roles on p.IDRole equals r.ID into pr
            from r in pr.DefaultIfEmpty()
            select new {
                p.FirstName,
                p.LastName,
                RoleDescription = r == null ? "No Role" : r.RoleDescription
            };

ObjectDumper.Write(query);
```

在清单 1-19 的代码片段中，`join … into` 查询表达式用于将连接分组到一个名为 `pr` 的新序列中。

由于我们在 `people` 序列中引入的新元素的角色标识符与 `roles` 序列中的任何 `Role` 元素都不匹配，因此会返回一个空元素。使用 `DefaultIfEmpty` 方法，我们可以用给定的元素替换每个空元素。在此例中未提供参数，因此空元素将被替换为 `null` 值。通过在 `select` 命令中检查该值，当代码遇到 `null` 元素时，我们可以提供自定义描述（本例中为“No Role”）。请参见图 1-11 的输出。

![Image 13](img/index-43_1.jpg)

**firstPress: LINQ to Objects**

***图 1-11. 清单 1-19 的输出***

### 分组操作符

只有一个分组操作符：`GroupBy`。

#### GroupBy

就像 SQL 的 `GROUP BY` 子句一样，`GroupBy` 操作符根据给定的选择器函数对序列中的元素进行分组。

```
public static IEnumerable<IGrouping<K, T>> GroupBy<T, K>(
    this IEnumerable<T> source,
    Func<T, K> keySelector);

public static IEnumerable<IGrouping<K, T>> GroupBy<T, K>(
    this IEnumerable<T> source,
    Func<T, K> keySelector,
    IEqualityComparer<K> comparer);

public static IEnumerable<IGrouping<K, E>> GroupBy<T, K, E>(
    this IEnumerable<T> source,
    Func<T, K> keySelector,
    Func<T, E> elementSelector);

public static IEnumerable<IGrouping<K, E>> GroupBy<T, K, E>(
    this IEnumerable<T> source,
    Func<T, K> keySelector,
    Func<T, E> elementSelector,
    IEqualityComparer<K> comparer);
```

每个 `GroupBy` 操作符返回一个 `IEnumerable<IGrouping<K, E>>`。我们来看看 `IGrouping<K, T>` 是如何声明的：

```
public interface IGrouping<K, T> : IEnumerable<T>
{
    K Key { get; }
}
```

该接口实现了 `IEnumerable<T>` 并添加了一个名为 `Key` 的只读属性。当代码进程启动查询时（即我们使用 `foreach` 语句遍历元素时），会对 `source` 参数进行枚举，并根据 `keySelector` 和 `elementSelector` 函数（如果指定）进行计算。当所有元素都被计算并且满足选择器函数的每个元素都被收集后，会生成 `IGrouping<K, E>` 类型的新实例。最后，当指定了 `IEqualityComparer` 接口时，它允许我们定义一种新的方式来比较序列中的元素。我们来看清单 1-20 中的示例。

*清单 1-20. 使用 .NET 反射的 GroupBy 示例*

```
var query = from m in typeof(int).GetMethods()
            select m.Name;

ObjectDumper.Write(query);

Console.WriteLine("-=-=-=-=-=-=-=-=-=");
Console.WriteLine("After the GroupBy");
Console.WriteLine("-=-=-=-=-=-=-=-=-=");

var q = from m in typeof(int).GetMethods()
        group m by m.Name into gb
```


```csharp
select new {Name = gb.Key};

ObjectDumper.Write(q);
```

第一个查询表达式调用了 .NET 反射提供的 `GetMethods` 方法，以检索 `int` 类型的可用方法列表。由于 `GetMethods()` 返回 `MethodInfo[]` 数组，LINQ 查询表达式也可以轻松使用它。输出的第一部分显示了 `int` 类型的方法，未进行分组（见图 1-12）。

清单 1-20 中代码片段的第二部分使用 `group by` 子句按方法名对元素进行分组。`group by` 子句的结果被插入到新的 `IGrouping<K, E>` 类型中，该类型提供了 `Key` 属性，代表 `group by` 运算符的 `by` 参数。由于方法名已被提升为分组键，`Key` 属性将等于方法名。

![Image 14](img/index-45_1.jpg)

![Image 15](img/index-45_2.jpg)

*firstPress：LINQ to Objects*

**图 1-12. 清单 1-20 的输出**

在清单 1-21 中，我添加了 `Count` 运算符来计算方法重载的数量。

*清单 1-21. group by 子句的另一个示例*

```csharp
var q = from m in typeof(int).GetMethods()
        group m by m.Name into gb
        select new {Name = gb.Key, Overloads = gb.Count()};

ObjectDumper.Write(q);
```

`gb` 变量代表 `group by` 操作的结果；我们可以对该变量进行操作以筛选其元素、指定 `where` 子句等。在这里，代码片段显示了为分组中的每个键计算元素数量的结果。在这里，它代表了方法的重载数量。输出结果见图 1-13。

*firstPress：LINQ to Objects* 29

*图 1-13. 清单 1-21 的输出*

分组运算符的最后一个示例使用了比较器参数，它允许我们在 `GroupBy` 方法工作时自定义其行为。见清单 1-22。

*清单 1-22. 使用自定义比较方法的 GroupBy 运算符*

```csharp
public class MyComparer : IEqualityComparer<string>
{
    public bool Equals(string x, string y) {
        return (x.Substring(0,2)) == (y.Substring(0,2));
    }
    public int GetHashCode(string obj) {
        return (obj.Substring(0,2)).GetHashCode();
    }
}

string[] dictionary = new string[] {"F:Apple", "F:Banana",
    "T:House", "T:Phone",
    "F:Cherry", "T:Computer"};

var query = dictionary.GroupBy(d => d, new MyComparer());
ObjectDumper.Write(query, 1);
```

`dictionary` 数组包含两种对象。前缀 `F:` 代表 *水果*，前缀 `T:` 代表 *物品*。我们定义了一种将水果与水果分组、物品与物品分组的方式。要创建自定义比较器，我们需要实现 `IEqualityComparer<T>` 接口的新类。该接口强制我们实现两个方法：`Equals` 和 `GetHashCode`。在 `Equals` 中，我们插入自定义的比较逻辑。`GetHashCode` 必须返回在 `Equals` 方法中检查的相同字符串的哈希码。在清单 1-22 中，我们采用了一种简单的方法来检查字符串的类别。通过分析前两个字符，我们知道 `F:` 代表 *水果*，`T:` 代表 *物品*。我们只需检查传递给 `Equals` 方法的两个字符串是否包含相同的子字符串即可。图 1-14 显示了清单 1-22 的输出。

![Image 16](img/index-47_1.jpg)

*firstPress：LINQ to Objects*

**图 1-14. 我们将水果和物品分组了。**

### 排序运算符

有五个排序运算符：`OrderBy`、`OrderByDescending`、`ThenBy`、`ThenByDescending` 和 `Reverse`。

#### OrderBy 与 OrderByDescending

类似于 SQL 中的 ORDER BY 和 ORDER BY DESC，`OrderBy` 和 `OrderByDescending` 运算符根据给定的键对序列中的元素进行排序。`OrderByDescending` 运算符反转排序顺序。

```csharp
public static OrderedSequence<T> OrderBy<T, K>(
    this IEnumerable<T> source,
    Func<T, K> keySelector);

public static OrderedSequence<T> OrderBy<T, K>(
    this IEnumerable<T> source,
    Func<T, K> keySelector,
    IComparer<K> comparer);

public static OrderedSequence<T> OrderByDescending<T, K>(
    this IEnumerable<T> source,
    Func<T, K> keySelector);
```

```markdown
`public static OrderedSequence<T> OrderByDescending<T, K>(this IEnumerable<T> source, Func<T, K> keySelector, IComparer<K> comparer);`

`keySelector` 参数用于从序列中提取元素。当指定了 `comparer` 参数时，它会比较元素。当代码处理查询时，该方法会收集所有元素，并针对 `keySelector` 对每个元素进行求值。

最后，会生成一个 `OrderedSequence<T>` 类型的对象。它类似于

![图 17](img/index-48_1.jpg)

*第一版：LINQ to Objects* 31

`IEnumerable<T>`，只是不提供公共方法。

清单 1-23 给出了一个示例。

*清单 1-23\. 此代码片段将 orderby 运算符添加到 .NET 反射示例中*

```
var q = from m in typeof(int).GetMethods()
        orderby m.Name
        group m by m.Name into gb
        select new {Name = gb.Key};

ObjectDumper.Write(q);
```

清单 1-23 中的代码片段获取 `int` 类型的方法并按名称排序。输出结果见图 1-15。

***图 1-15\. 清单 1-23 的输出***

要获得降序排列，只需添加 `descending` 关键字。

```
orderby m.Name descending
```

#### ThenBy 和 ThenByDescending

正如上一节所见，`orderby` 只允许我们指定一个排序键。我们必须使用 `ThenBy` 或 `ThenByDescending` 来串联多个排序键值。

```
public static OrderedSequence<T> ThenBy<T, K>(this OrderedSequence<T> source, Func<T, K> keySelector);

public static OrderedSequence<T> ThenBy<T, K>(this OrderedSequence<T> source, Func<T, K> keySelector, IComparer<K> comparer);

public static OrderedSequence<T> ThenByDescending<T, K>(this OrderedSequence<T> source, Func<T, K> keySelector);

public static OrderedSequence<T> ThenByDescending<T, K>(this OrderedSequence<T> source, Func<T, K> keySelector, IComparer<K> comparer);
```

![图 18](img/index-49_1.jpg)

*第一版：LINQ to Objects*

与 `OrderBy` 运算符类似，第一个参数是源序列，其中的元素将根据 `keySelector` 参数进行求值。清单 1-24 展示了一个更完整的 `OrderBy`/`ThenBy` 示例。

*清单 1-24\. OrderBy 和 ThenBy 运算符*

```
List<Person> people = new List<Person> {
    { ID = 1, IDRole = 1, LastName = "Anderson", FirstName = "Brad"},
    { ID = 2, IDRole = 2, LastName = "Gray", FirstName = "Tom"},
    { ID = 3, IDRole = 2, LastName = "Grant", FirstName = "Mary"},
    { ID = 4, IDRole = 3, LastName = "Cops", FirstName = "Gary"}
};

var query = from p in people
            orderby p.FirstName, p.LastName
            select p;

ObjectDumper.Write(query);
```

当编译器遇到清单 1-24 中的查询模式时，它会将 `orderby` 运算符的第一个参数转换为对 `OrderBy()` 方法的调用，并将逗号之后的每个其他参数转换为对相应 `ThenBy()` 方法的调用。

```
var query = people.
    OrderBy(p => p.FirstName).
    ThenBy(p => p.LastName);
```

图 1-16 显示了此代码片段的输出。

***图 1-16\. 清单 1-24 中排序序列的输出***

![图 19](img/index-50_1.jpg)

*第一版：LINQ to Objects* 33

关于排序运算符的最后一个示例使用了比较器函数（见清单 1-25）。

*清单 1-25\. 使用比较器函数自定义排序行为*

```
public class MyOrderingComparer : IComparer<string>
{
    public int Compare(string x, string y)
    {
        x = x.Replace("_", string.Empty);
        y = y.Replace("_", string.Empty);
        return string.Compare(x, y);
    }
}

string[] dictionary = new string[] {"Apple", "_Banana", "Cherry"};

var query = dictionary.OrderBy(w => w, new MyOrderingComparer());

ObjectDumper.Write(query);
```

要使用 `comparer` 参数函数，我们必须创建一个实现 `IComparer<T>` 接口的新类。其契约要求我们定义 `Compare()` 方法，然后添加比较逻辑。在清单 1-25 的代码片段中，我们希望在执行排序时将带下划线的字符串视为普通字符串。因此，在比较器函数中调用 `Compare()` 方法之前，我们将从源字符串中移除每个下划线。输出结果见图 1-17。
```


`Figure 1-17. A custom comparer function allows us to change the ordering of the strings.`

`Note ➡ The May 2006 CTP release doesn’t provide support for ordering operators with Visual Studio 2005 IntelliSense.`

*firstPress: LINQ to Objects*

### 反转

该方法简单地返回一个新序列，其元素的顺序与源序列相反。

```
publi c static IEnumerable<T> Reverse<T>(
    this IEnumerable<T> source);
```

当代码处理查询表达式时，该方法会枚举源序列中的元素，并将它们收集到一个 `IEnumerable<T>` 类型中。在方法返回结果之前，它会反转序列中元素的顺序。

### 聚合运算符

共有七个聚合运算符：`Count`、`LongCount`、`Sum`、`Min`、`Max`、`Average` 和 `Aggregate`。

#### Count 和 LongCount

这两个方法返回序列中元素的数量。它们的区别在于返回类型。`Count()` 方法返回一个整数，而 `LongCount()` 方法返回一个 `long` 类型。

我们来看一下这两个方法的原型：

```
publi c static int Count<T>(
    this IEnumerable<T> source);

publi c static int Count<T>(
    this IEnumerable<T> source,
    Func<T, bool> predicate);

publi c static long LongCount<T>(
    this IEnumerable<T> source);

publi c static long LongCount<T>(
    this IEnumerable<T> source,
    Func<T, bool> predicate);
```

两个方法都有两种不同的原型。第一种没有 `predicate` 参数，它会检查 `source` 参数的类型。如果该类型实现了 `ICollection<T>`，则使用其 `Count` 方法；否则会枚举源序列，并对一个表示最终计数值的变量进行递增。第二种使用了 `predicate` 函数参数，返回满足指定条件的元素个数。

*firstPress: LINQ to Objects* 35

我们在“分组运算符”一节中已经使用过 `Count` 运算符；有关 `Count` 运算符的示例，请参见清单 1-21。

#### Sum

`Sum` 方法计算序列中数值的总和。

```
publi c static Numeric Sum(
    this IEnumerable<Numeric> source);

publi c static Numeric Sum<T>(
    this IEnumerable<T> source,
    Func<T, Numeric> selector);
```

`Sum()` 方法返回的 `Numeric` 类型必须是以下之一：`int`、`int?`、`long`、`long?`、`double`、`double?`、`decimal` 或 `decimal?`。

`Note ➡ The May 2006 CTP release doesn’t provide support for ordering operators with Visual Studio 2005 IntelliSense.`

第一种没有 `selector` 参数的原型会计算序列中元素的总和。当使用 `selector` 参数时，它会挑选序列中用于开始求和的指定元素。`Sum` 运算符不会在结果中包含 null 值，这意味着对于空序列将返回零（参见清单 1-26）。

*清单 1-26. Sum 运算符的代码片段*

```
int[] numbers = { 1, 2, 3, 4, 5, 6, 7, 8, 9 };
var query = numbers.Sum();
ObjectDumper.Write(query);
```

清单 1-26 中代码片段的输出将是序列中所有元素的总和：45。

`Sum` 运算符的另一个出色用法是将其与 `GroupBy` 运算符配合使用，以获取薪水总额，如清单 1-27 所示。

![Image 20](img/index-53_1.jpg)

*firstPress: LINQ to Objects* *清单 1-27. 使用 Sum 和 GroupBy 运算符获取薪水结果*

```
List<Person> people = new List<Person> {
    { ID = 1, IDRole = 1, LastName = "Anderson", FirstName = "Brad"},
    { ID = 2, IDRole = 2, LastName = "Gray", FirstName = "Tom"},
    { ID = 3, IDRole = 2, LastName = "Grant", FirstName = "Mary"},
    { ID = 4, IDRole = 3, LastName = "Cops", FirstName = "Gary"}
};

List<Salary> salaries = new List<Salary> {
    { IDPerson = 1, Year = 2004, SalaryYear = 10000.00 },
    { IDPerson = 1, Year = 2005, SalaryYear = 15000.00 },
};

var query = from p in people
            join s in salaries on p.ID equals s.IDPerson
            select new { p.FirstName, p.LastName, s.SalaryYear };

var querySum = from q in query
```


```csharp
group q by q.LastName into gp
select new { LastName = gp.Key, TotalSalary = gp.Sum(q => q.SalaryYear) };
ObjectDumper.Write(querySum, 1);
```

该工资集合包含每年的总工资。记录通过 `IDPerson` 属性与人员集合相关联。

第一个查询联接两个序列，返回一个新的匿名类型，该类型由人员的姓名和工资组成。该结果再由另一个查询表达式处理，该表达式按 `LastName` 属性分组，并返回一个包含该人员总工资的新匿名类型。输出见图 1-18。

***图 1-18. 清单 1-27 的输出***

*第一版：LINQ to Objects* 37

#### Min 和 Max

`Min()` 和 `Max()` 方法分别返回序列中的最小元素和最大元素。

```csharp
public static Numeric Min(
    this IEnumerable<Numeric> source);

public static T Min<T>(
    this IEnumerable<T> source);

public static Numeric Min<T>(
    this IEnumerable<T> source,
    Func<T, Numeric> selector);

public static S Min<T, S>(
    this IEnumerable<T> source,
    Func<T, S> selector);

public static Numeric Max(
    this IEnumerable<Numeric> source);

public static T Max<T>(
    this IEnumerable<T> source);

public static Numeric Max<T>(
    this IEnumerable<T> source,
    Func<T, Numeric> selector);

public static S Max<T, S>(
    this IEnumerable<T> source,
    Func<T, S> selector);
```

当代码处理查询表达式时，`Min` 和 `Max` 运算符会枚举源序列并为每个元素调用选择器，从而找出最小值和最大值。如果未指定选择器函数，则直接由元素本身计算最小值和最大值。

清单 1-28 演示了如何检索 Brad Anders 这一人员元素的最低工资和最高工资。

*清单 1-28. 使用 Min 和 Max 运算符检索最低和最高工资*

```csharp
List<Person> people = new List<Person> {
    { ID = 1, IDRole = 1, LastName = "Anderson", FirstName = "Brad"},
    { ID = 2, IDRole = 2, LastName = "Gray", FirstName = "Tom"},
    { ID = 3, IDRole = 2, LastName = "Grant", FirstName = "Mary"},
    { ID = 4, IDRole = 3, LastName = "Cops", FirstName = "Gary"}
};

List<Salary> salaries = new List<Salary> {
    { IDPerson = 1, Year = 2004, SalaryYear = 10000.00 },
    { IDPerson = 1, Year = 2005, SalaryYear = 15000.00 },
};

var query = from p in people
            join s in salaries on p.ID equals s.IDPerson
            where p.ID == 1
            select s.SalaryYear;

Console.WriteLine("Minimum Salary:");
ObjectDumper.Write(query.Min());
Console.WriteLine("Maximum Salary:");
ObjectDumper.Write(query.Max());
```

从查询表达式中，我们检索标识符等于 1 的人员的工资，然后对结果应用 `Min` 和 `Max` 运算符。输出见图 1-19。

***图 1-19. Min 和 Max 运算符输出最低和最高工资***

#### Average

该运算符计算序列中元素的平均值。

```csharp
public static Result Average(
    this IEnumerable<Numeric> source);

public static Result Average<T>(
    this IEnumerable<T> source,
    Func<T, Numeric> selector);
```

![图 22](img/index-56_1.jpg)

*第一版：LINQ to Objects* 39

上述原型返回的 `Result` 类型：当 `Numeric` 类型为 `int` 或 `long`（或其可为空版本）时，分别返回 `double` 或 `double?` 类型；当 `Numeric` 类型为其他类型时，则原样返回。

计算平均值时，如果元素之和超出了 `Numeric` 类型所能容纳的范围，则会引发溢出异常。清单 1-29 展示了该运算符的用法。

*清单 1-29. 使用 Average 运算符计算工资平均值*

```csharp
List<Person> people = new List<Person> {
    { ID = 1, IDRole = 1, LastName = "Anderson", FirstName = "Brad"},
    { ID = 2, IDRole = 2, LastName = "Gray", FirstName = "Tom"},
    { ID = 3, IDRole = 2, LastName = "Grant", FirstName = "Mary"},
    { ID = 4, IDRole = 3, LastName = "Cops", FirstName = "Gary"}
};

List<Salary> salaries = new List<Salary> {
    { IDPerson = 1, Year = 2004, SalaryYear = 10000.00 },
```


```
{ IDPerson = 1, Year = 2005, SalaryYear = 15000.00 },

};

var query = from p in people
    join s in salaries on p.ID equals s.IDPerson
    where p.ID == 1
    select s.SalaryYear;

Console.WriteLine("Average Salary:");
ObjectDumper.Write(query.Average());
```

从查询表达式中，我们检索标识符等于 1 的那个人的薪水，然后对结果应用 `Average` 方法。输出见图 1-20。

*图 1-20. 清单 1-29 的输出*

### firstPress: LINQ to Objects – 聚合

此操作符允许我们定义一个用于序列元素聚合过程中的函数。

```
publi c static T Aggregate<T>(
    this IEnumerable<T> source,
    Func<T, T, T> func);

publi c static U Aggregate<T, U>(
    this IEnumerable<T> source,
    U seed,
    Func<U, T, U> func);
```

这两个原型的区别在于 `seed` 参数。当未指定时，该方法使用指定函数聚合序列元素，将第一个元素作为 `seed`。当指定了 `seed` 时，操作符使用 `seed` 值作为应用聚合函数的起点。我们来看清单 1-30 中的一个示例：

*清单 1-30. 实际操作中的 Aggregate 方法*

```
int[] numbers = { 1, 2, 3, 4, 5, 6, 7, 8, 9 };
var query = numbers.Aggregate((a,b) => a * b);
ObjectDumper.Write(query);
```

这段代码片段使用了不带 `seed` 参数的方法，因此它取第一个元素 1 作为 `seed`，将其与序列中的每个其他元素相乘。最终结果为 362880。

在清单 1-31 中，我们将使用 `seed` 参数。

*清单 1-31. 与 seed 参数一起使用的 Aggregate 方法*

```
int[] numbers = { 9, 3, 5, 4, 2, 6, 7, 1, 8 };
var query = numbers.Aggregate(5, (a,b) => ( (a < b) ? (a * b) : a));
ObjectDumper.Write(query);
```

该方法首先将 5 与序列中的第一个元素 9 进行比较。由于我们定义了一条规则：只有当序列中的元素大于聚合值时，才将该元素与 `seed` 相乘，因此该方法将这两个值相乘，得到 45。这个新值将大于序列中任何其他元素，所以最终结果为 45。

*firstPress: LINQ to Objects* 41

### 分区操作符

共有四个分区操作符：`Take`、`Skip`、`TakeWhile` 和 `SkipWhile`。

#### Take

`Take` 方法返回序列中指定数量的元素，并忽略其余部分。

```
publi c static IEnumerable<T> Take<T>(
    this IEnumerable<T> source,
    int count);
```

当代码处理查询表达式时，会对 `source` 序列进行枚举。它会逐个产生元素，直到达到 `count` 参数值。

当需要实现分页记录机制时，`Take` 和 `Skip` 方法非常有用。清单 1-32 展示了一种实现序列内元素分页的简单方法。

*清单 1-32. 重现分页机制的 Take 和 Skip 方法*

```
int[] numbers = {1, 2, 3, 4, 5, 6, 7, 8, 9};
var query = numbers.Take(5);
ObjectDumper.Write(query);
Console.Write("Press Enter key to see the other elements...");
Console.ReadLine();
var query2 = numbers.Skip(5);
ObjectDumper.Write(query2);
```

第一个查询仅产生序列中的前五个元素。

按下回车键后，会调用另一个查询，其中 `Skip` 方法忽略前五个元素，输出其余部分（见图 1-21）。

![Image 23](img/index-59_1.jpg)

**firstPress: LINQ to Objects**

*图 1-21. 清单 1-32 的输出*

#### Skip

此方法跳过序列中指定数量的元素，然后输出剩余部分。

```
publi c static IEnumerable<T> Skip<T>(
    this IEnumerable<T> source,
    int count);
```

当代码处理查询表达式时，会对 `source` 序列进行枚举，跳过元素直到达到 `count` 参数值。

关于 `Skip` 方法的示例，请参阅清单 1-32 和图 1-21。

#### TakeWhile

此方法在指定的谓词函数为真时，从序列中返回元素。

```
publi c static IEnumerable<T> TakeWhile<T>(
    this IEnumerable<T> source,
    Func<T, bool> predicate);

publi c static IEnumerable<T> TakeWhile<T>(
```


`this IEnumerable<T> source,`

`Func<T, int, bool> predicate);`

当代码处理查询表达式时，会枚举 `source` 序列，并对每个元素使用 `predicate` 函数进行测试。所有满足条件的元素都会被生成。第二个原型提供了与序列元素相关的从零开始的索引。

`清单 1-33` 提供了 `TakeWhile` 和 `SkipWhile` 方法的示例。

![Image 24](img/index-60_1.jpg)

*firstPress: LINQ to Objects* 43

*清单 1-33. 实际操作中的 TakeWhile 和 SkipWhile 方法*

```
int[] numbers = { 9, 3, 5, 4, 2, 6, 7, 1, 8 };
var query = numbers.TakeWhile((n, index) => n >= index);
ObjectDumper.Write(query);
Console.Write("Press Enter key to see the other elements...");
Console.ReadLine();
var query2 = numbers.SkipWhile((n, index) => n >= index);
ObjectDumper.Write(query2);
```

这段代码使用了 `TakeWhile` 的第二个原型，其中序列元素的索引作为 `predicate` 函数的一个条件。只要元素的索引小于或等于其自身的值，该元素就会被生成。其余元素将被跳过。

按下回车键后，会使用相同的谓词条件调用 `SkipWhile` 方法来生成其余的元素。输出结果参见 `图 1-22`。

***图 1-22. 清单 1-33 的输出***

#### SkipWhile

`SkipWhile` 运算符在 `predicate` 函数返回 `true` 期间跳过序列中的元素，然后生成剩余的元素。

```csharp
public static IEnumerable<T> SkipWhile<T>(
    this IEnumerable<T> source,
    Func<T, bool> predicate);

public static IEnumerable<T> SkipWhile<T>(
    this IEnumerable<T> source,
    Func<T, int, bool> predicate);
```

每个源元素都会通过 `predicate` 函数参数进行测试。如果 `predicate` 函数返回 `true`，则该元素将被跳过。第二个原型提供了与序列元素相关的从零开始的索引。

![Image 25](img/index-61_1.jpg)

*firstPress: LINQ to Objects* 关于 `SkipWhile` 方法的示例，请参见 `清单 1-33`。

### 连接运算符

有一个连接运算符：`Concat`。

#### Concat

该运算符用于连接两个序列。

```csharp
public static IEnumerable<T> Concat<T>(
    this IEnumerable<T> first,
    IEnumerable<T> second);
```

结果 `IEnumerable<T>` 类型是由参数中指定的 `first` 和 `second` 序列连接而成。

在 `清单 1-34` 中，两个数值序列被连接在一起。

*清单 1-34. 使用 Concat 方法连接两个数值序列*

```
int[] numbers = {1, 2, 3, 4, 5, 6, 7, 8, 9};
int[] moreNumbers = {10, 11, 12, 13};
var query = numbers.Concat(moreNumbers);
ObjectDumper.Write(query);
```

从 `numbers` 序列开始，`Concat` 方法会追加 `moreNumbers` 序列（参见 `图 1-23`）。

***图 1-23. 清单 1-34 的输出***

*firstPress: LINQ to Objects* 45

### 元素运算符

共有九个元素运算符：`First`、`FirstOrDefault`、`Last`、`LastOrDefault`、`Single`、`SingleOrDefault`、`ElementAt`、`ElementAtOrDefault` 和 `DefaultIfEmpty`。

#### First、Last、FirstOrDefault 和 LastOrDefault

这些运算符返回序列中的第一个/最后一个元素。

```csharp
public static T First<T>(
    this IEnumerable<T> source);

public static T First<T>(
    this IEnumerable<T> source,
    Func<T, bool> predicate);

public static T FirstOrDefault<T>(
    this IEnumerable<T> source);

public static T FirstOrDefault<T>(
    this IEnumerable<T> source,
    Func<T, bool> predicate);

public static T Last<T>(
    this IEnumerable<T> source);

public static T Last<T>(
    this IEnumerable<T> source,
    Func<T, bool> predicate);

public static T LastOrDefault<T>(
    this IEnumerable<T> source);

public static T LastOrDefault<T>(
    this IEnumerable<T> source,
    Func<T, bool> predicate);
```

当指定了 `predicate` 函数参数时，该方法会返回满足 `predicate` 函数（即返回 `true`）的第一个/最后一个元素。否则，该方法直接返回序列中的第一个/最后一个元素。`清单 1-35` 提供了一些示例。

*清单 1-35. First 和 Last 方法的示例*

```
int[] numbers = {1, 2, 3, 4, 5, 6, 7, 8, 9};
```


![图 26](img/index-63_1.jpg)

`firstPress: LINQ to Objects` `var query = numbers.First();`

`Console.WriteLine("The first element in the sequence");` `ObjectDumper.Write(query);`

`query = numbers.Last();`

`Console.WriteLine("The last element in the sequence");` `ObjectDumper.Write(query);`

`Console.WriteLine("The first even element in the sequence");`

`query = numbers.First(n => n % 2 == 0);`

`ObjectDumper.Write(query);`

`Console.WriteLine("The last even element in the sequence");`

`query = numbers.Last(n => n % 2 == 0);`

`ObjectDumper.Write(query);`

在清单 1-35 中，`First` 和 `Last` 方法分别用于检索数值序列的第一个和最后一个元素。

此外，当指定了谓词函数时，`First` 和 `Last` 方法会分别返回第一个和最后一个偶数元素（见图 1-24）。

*图 1-24. First 和 Last 方法的输出示例* 使用 `FirstOrDefault` / `LastOrDefault` 方法会得到相同的结果。不过，当使用这些方法且未找到满足指定条件的元素时，会返回一个默认值（从而避免引发异常）。参见清单 1-36 中的示例。

*清单 1-36. FirstOrDefault / LastOrDefault 示例* 
```
int[] numbers = {1, 3, 5, 7, 9};
var query = numbers.FirstOrDefault(n => n % 2 == 0);
Console.WriteLine("The first even element in the sequence");
ObjectDumper.Write(query);
Console.WriteLine("The last odd element in the sequence");
query = numbers.LastOrDefault(n => n % 2 == 1);
```

![图 27](img/index-64_1.jpg)

`firstPress: LINQ to Objects` 47

`ObjectDumper.Write(query);`

由于序列中没有偶数，`FirstOrDefault` 返回默认值零。另一方面，`LastOrDefault` 运算符会查找序列中的最后一个奇数，并找到数字 9。

图 1-25 展示了输出结果。

*图 1-25. 清单 1-36 的输出*

#### Single 和 SingleOrDefault

这些方法返回从序列中选取的单个元素。

```
public static T Single<T>(
    this IEnumerable<T> source);

public static T Single<T>(
    this IEnumerable<T> source,
    Func<T, bool> predicate);

public static T SingleOrDefault<T>(
    this IEnumerable<T> source);

public static T SingleOrDefault<T>(
    this IEnumerable<T> source,
    Func<T, bool> predicate);
```

当指定了谓词函数时，会针对每个元素进行匹配，直到该函数返回 true。满足谓词的元素将被返回。如果多个元素满足谓词函数，则会引发异常。在清单 1-37 中，只有一个元素（9）满足元素必须大于 8 的谓词条件。

*清单 1-37. 带谓词条件的 Single 示例*
```
int[] numbers = {1, 2, 3, 4, 5, 6, 7, 8, 9};
var query = numbers.Single(n => n > 8);
ObjectDumper.Write(query);
```

使用 `Single` 方法时，如果没有元素满足谓词条件，则会引发异常。使用 `SingleOrDefault` 方法

`firstPress: LINQ to Objects`（参见清单 1-38）时，若没有元素满足谓词函数，则返回 null 或零值。null 与零值的区别取决于源类型：引用类型（如字符串）返回 null，值类型（如整数）返回零。

*清单 1-38. SingleOrDefault 方法实战*
```
int[] numbers = {1, 2, 3, 4, 5, 6, 7, 8, 9};
var query = numbers.SingleOrDefault(n => n > 9);
ObjectDumper.Write(query);
```

由于没有大于九的数值元素，将返回零值。

#### ElementAt 和 ElementAtOrDefault

这些方法返回序列中指定从零开始的索引处的元素。

```
public static T ElementAt<T>(
    this IEnumerable<T> source,
    int index);

public static T ElementAtOrDefault<T>(
    this IEnumerable<T> source,
    int index);
```

当代码处理查询表达式时，该方法会检查序列是否实现了 `IList<T>` 类型。如果是，则使用 `IList<T>` 实现来获取元素；否则将枚举序列直到达到指定索引。


```markdown
`列表 1-39` 使用 `ElementAt` 从序列中检索数字 5。

*列表 1-39. 使用 `ElementAt` 检索第五个元素*

```
int[] numbers = {1, 2, 3, 4, 5, 6, 7, 8, 9};
var query = numbers.ElementAt(4);
ObjectDumper.Write(query);
```

当指定了无效索引（即小于零的索引）时，会引发 `ArgumentNullException` 类型的异常。另一方面，使用 `ElementAtOrDefault` 方法时，将返回 null 或零值（参见 `列表 1-40`）。

*列表 1-40. `ElementAtOrDefault` 实战*

```
int[] numbers = {1, 2, 3, 4, 5, 6, 7, 8, 9};
```

*第一版：LINQ to Objects* 49

```
var query = numbers.ElementAtOrDefault(9);
ObjectDumper.Write(query);
```

由于第十个元素超出范围，因此返回默认零值。

#### DefaultIfEmpty

此运算符将序列中的空元素替换为默认元素，如下例所示。

```
publi c static IEnumerable<T> DefaultIfEmpty<T>(
    this IEnumerable<T> source);

publi c static IEnumerable<T> DefaultIfEmpty<T>(
    this IEnumerable<T> source,
    T defaultValue);
```

如果未指定默认值参数，则会生成一个 null 元素。此方法对于生成左外联接非常有用。代码片段示例请参见 `列表 1-19`。

### 生成运算符

共有三个生成运算符：`Range`、`Repeat` 和 `Empty`。

#### Empty

此运算符返回指定类型的空序列。

```
publi c static IEnumerable<T> Empty<T>();
```

当枚举 `Empty<T>` 方法返回的 `IEnumerable<T>` 时，它不会产生任何内容。`列表 1-41` 演示了如何生成一个空的 `Person` 序列：

*列表 1-41. 由 `Empty<T>` 方法生成的空 Person 序列*

```
IEnumerable<Person> p = Sequence.Empty<Person>();
ObjectDumper.Write(p);
```

变量 `p` 不包含任何值，因此 `Write()` 方法不会输出任何信息。

**第一版：LINQ to Objects* Range

此运算符生成一个数值范围。

```
publi c static IEnumerable<int> Range(
    int start,
    int count);
```

当枚举 `IEnumerable<int>` 类型时，它会生成一个从 `start` 参数值开始的、包含 `count` 个元素的序列。在 `列表 1-42` 中，将生成一个包含十个数字的序列。

*列表 1-42. 生成一个从 1 到 10 的数字序列*

```
ObjectDumper.Write(Sequence.Range(1, 10));
```

#### Repeat

此运算符通过重复给定值指定次数来生成一个序列。

```
publi c static IEnumerable<T> Repeat<T>(
    T element,
    int count);
```

`T element` 参数将按 `count` 参数指定的次数生成。在 `列表 1-43` 中，`Person` 序列（`people`）的第一个元素被重复了十次。

*列表 1-43. `Repeat` 方法实战*

```
List<Person> people = new List<Person> {
    { ID = 1, IDRole = 1, LastName = "Anderson", FirstName = "Brad"},
    { ID = 2, IDRole = 2, LastName = "Gray", FirstName = "Tom"},
    { ID = 3, IDRole = 2, LastName = "Grant", FirstName = "Mary"},
    { ID = 4, IDRole = 3, LastName = "Cops", FirstName = "Gary"}
};

IEnumerable<Person> p = Sequence.Repeat(people[0], 10);
ObjectDumper.Write(p);
```

`图 1-26` 展示了 `列表 1-43` 的输出。

![Image 28](img/index-68_1.jpg)

*第一版：LINQ to Objects* 51

***图 1-26. `列表 1-43` 的输出***

### 限定符运算符

共有三个限定符：`All`、`Any` 和 `Contains`。

#### All

此运算符针对序列中的元素使用谓词函数，如果所有元素都满足谓词条件，则返回 `true`。

来看一下该方法的原型：

```
publi c static bool All<T>(
    this IEnumerable<T> source,
    Func<T, bool> predicate);
```

枚举 `source` 序列，并将每个元素用于谓词函数条件。如果所有元素都满足谓词条件，则返回 `true`。`列表 1-44` 使用谓词来判断序列中的所有元素是否均为偶数。输出为 `Yes, they are`。

*列表 1-44. 使用 `All` 方法判断序列中的所有元素是否均为偶数*

```
int[] numbers = { 2, 6, 24, 56, 102 };
```
```


#### Any

此运算符在序列中搜索满足指定条件的元素。

```csharp
publi c static bool Any<T>(
    this IEnumerable<T> source);
```

*firstPress：LINQ to Objects*  

```csharp
publi c static bool Any<T>(
    this IEnumerable<T> source,
    Func<T, bool> predicate);
```

针对源序列的每个元素检查谓词函数，一旦满足条件即停止。当未指定 `predicate` 参数时，如果序列非空，方法返回 `true`。  
清单 1-45 使用谓词判断数值序列中是否至少有一个奇数，输出为 `No, there isn’t`。

*清单 1-45 使用 Any 方法搜索奇数*  

```csharp
int[] numbers = { 2, 6, 24, 56, 102 };
Console.WriteLine("Is there at least one odd number?");
ObjectDumper.Write(numbers.Any(e => e % 2 == 1) ? "Yes, there is" : "No, there isn't");
```

#### Contains

此运算符在序列中查找指定类型的元素，找到时返回 `true`。

```csharp
publi c static bool Contains<T>(
    this IEnumerable<T> source,
    T value);
```

如果源序列实现了 `ICollection<T>` 类型，则使用其 `Contains` 方法搜索指定值。  
否则将枚举源序列，并将每个元素与 `value` 参数比较，直到找到元素或枚举结束。找到元素时返回 `true`，否则返回 `false`。  
清单 1-46 在序列中搜索并找到数字 `102`，输出为 `Yes, there is`。

*清单 1-46 Contains 方法在序列中搜索指定值*  

```csharp
int[] numbers = { 2, 6, 24, 56, 102 };
Console.WriteLine("Is there the number 102?");
ObjectDumper.Write(numbers.Contains(102) ? "Yes, there is" : "No, there isn't");
```

*firstPress：LINQ to Objects* 53

## Equality Operator

只有一个相等运算符：`EqualAll`。

#### EqualAll

此运算符比较两个序列，当元素相等时返回 `true`。

```csharp
publi c static bool EqualAll<T>(
    this IEnumerable<T> first,
    IEnumerable<T> second);
```

在底层，代码使用 `object` 类型提供的 `Equals` 方法逐元素比较两个序列。如果两个序列包含相同的元素，方法返回布尔值 `true`（参见清单 1-47）。

*清单 1-47 对相等和不相等序列使用 EqualAll 方法*  

```csharp
int[] sequence1 = {1, 2, 3, 4, 5};
int[] sequence2 = {1, 2, 3, 4, 5};
Console.WriteLine("Are those sequence equal?");
ObjectDumper.Write(sequence1.EqualAll(sequence2) ? "Yes, they are" : "No, they aren't");

int[] sequence3 = {1, 2, 3, 4, 5};
int[] sequence4 = {5, 4, 3, 2, 1};
Console.WriteLine("Are those sequence equal?");
ObjectDumper.Write(sequence3.EqualAll(sequence4) ? "Yes, they are" : "No, they aren't");
```

清单 1-47 首先比较两个序列 `sequence1` 和 `sequence2`：将第一个序列的第一个元素（1）与第二个序列的第一个元素（1）比较，相等则继续比较其余元素。两个序列相等，最终输出为 `Yes, they are`。  
接下来的两个序列不同，因为第四个序列的第一个元素（1）与第五个序列的第一个元素（5）不相等，立即返回 `false`，代码输出为 `No, they aren’t`。

*firstPress：LINQ to Objects*

## Set Operators

有四个集合运算符：`Distinct`、`Intersect`、`Union` 和 `Except`。

> **注意** ➡ LINQ 项目 2006 年 5 月 CTP 版本不支持集合运算符中的 `null` 元素，最终版本将实现此功能。

#### Distinct

此运算符类似于 SQL 中的 `DISTINCT` 关键字，用于消除序列中的重复项。

```csharp
publi c static IEnumerable<T> Distinct<T>(
    this IEnumerable<T> source);
```



当代码处理查询时，它会枚举序列中的元素，将每个之前未存储过的元素存入一个 `IEnumerable<T>` 类型的变量中。在清单 1-48 中，`Distinct` 运算符从序列中选出唯一值。输出结果将是 1, 2, 3。

*清单 1-48. Distinct 运算符实战*

```
int[] numbers = {1, 1, 2, 3, 3};
ObjectDumper.Write(numbers.Distinct());
```

#### Intersect

该运算符返回一个由两个不同序列中的共同元素构成的序列。

```
publi c static IEnumerable<T> Intersect<T>(
    this IEnumerable<T> first,
    IEnumerable<T> second);
```

第一个序列被枚举，并与第二个序列进行比较。只有共同元素会被收集并插入到 `IEnumerable<T>` 返回类型中。在清单 1-49 中，`Intersect` 方法比较两个数值序列，并返回共同元素：1 和 3。

*清单 1-49. 使用 Intersect 方法检索两个序列中的共同元素*

```
int[] numbers = {1, 1, 2, 3, 3};
int[] numbers2 = {1, 3, 3, 4};
```

*第一版：LINQ to Objects* 55

```
ObjectDumper.Write(numbers.Intersect(numbers2));
```

#### Union

该运算符返回一个由两个不同序列合并而成的新序列。

```
publi c static IEnumerable<T> Union<T>(
    this IEnumerable<T> first,
    IEnumerable<T> second);
```

第一个序列被枚举，不重复的元素存入一个 `IEnumerable<T>` 类型中。第二个序列也被枚举，其中之前未存储过的元素会被添加到 `IEnumerable<T>` 返回类型中。在清单 1-50 中，`Union` 运算符返回一个 `IEnumerable<int>` 类型，由两个数值序列中的不重复元素组成：1, 3, 2, 4。

*清单 1-50. Union 运算符实战*

```
int[] numbers = {1, 1, 3, 3};
int[] numbers2 = {1, 2, 3, 4};
ObjectDumper.Write(numbers.Union(numbers2));
```

> 注意 ➡ `Union` 运算符在生成 `IEnumerable<T>` 返回类型时，**不会**对数字进行排序。

#### Except

该运算符生成一个新序列，由第一个序列中存在但第二个序列中不存在的元素组成。

```
publi c static IEnumerable<T> Except<T>(
    this IEnumerable<T> first,
    IEnumerable<T> second);
```

当代码处理查询表达式时，它开始枚举第一个序列，将其不重复的元素存储到一个 `IEnumerable<T>` 类型中。然后枚举第二个序列，并从之前存储的 `IEnumerable<T>` 类型中移除共同元素。最后，将处理后的 `IEnumerable<T>` 类型返回给调用方。清单 1-51 所示示例的输出结果是 2, 4。

*清单 1-51. Except 方法实战*

**第一版：LINQ to Objects** 
```
int[] numbers = {1, 2, 3, 4};
int[] numbers2 = {1, 1, 3, 3};
ObjectDumper.Write(numbers.Except(numbers2));
```

### 转换运算符

共有七个转换运算符：`OfType`、`Cast`、`ToSequence`、`ToArray`、`ToList`、`ToDictionary` 和 `ToLookup`。

#### OfType

该运算符生成一个新的 `IEnumerable<T>` 类型，仅由指定类型的元素组成。

```
publi c static IEnumerable<T> OfType<T>(
    this IEnumerable source);
```

运算符枚举源序列中的元素，查找类型等于 `T` 的那些元素。只有这些元素会被插入到 `OfType` 方法最终返回的 `IEnumerable<T>` 序列中。清单 1-52 在序列中查找 `double` 类型的元素，结果是 2.0。

*清单 1-52. OfType 在序列中搜索指定类型 T*

```
object[] sequence = {1, "Hello", 2.0};
ObjectDumper.Write(sequence.OfType<double>());
```

#### Cast

该运算符将序列中的元素强制转换为给定类型。

```
publi c static IEnumerable<T> Cast<T>(
    this IEnumerable source);
```

运算符枚举源序列中的元素，并将其强制转换为 `T` 类型。这些新元素被收集到一个新的 `IEnumerable<T>` 类型中并返回。清单 1-53 将 `object` 类型强制转换为 `double` 类型，输出结果将是 1.0、2.0、3.0。

*清单 1-53. Cast 运算符实战*

```
object[] doubles = {1.0, 2.0, 3.0};
IEnumerable<double> d = doubles.Cast<double>();
ObjectDumper.Write(d);
```

*第一版：LINQ to Objects* 57

ToSequence



```markdown
该运算符将输入序列简单返回为指定的 `IEnumerable<T>` 类型。

```csharp
public static IEnumerable<T> ToSequence<T>(
    this IEnumerable<T> source);
```

除了将类型更改为 `IEnumerable<T>` 之外，此运算符对源序列没有其他影响。当某个类型实现其自己的查询表达式方法时，这可用于调用标准查询表达式。

`ToArray`

该运算符返回由源序列元素组成的数组。

```csharp
public static T[] ToArray<T>(
    this IEnumerable<T> source);
```

在代码清单 1-54 中，检索 `people` 序列中 `LastName` 长度等于 4 的元素，并将其插入字符串数组。

代码清单 1-54 未使用 `ObjectDumper` 的 `Write` 方法；省略它可以更清楚地演示查询结果已转换为数组。输出为 Gray, Cops。

*代码清单 1-54. 使用 ToArray 运算符将查询结果插入数组*

```csharp
List<Person> people = new List<Person> {
    new Person { ID = 1, IDRole = 1, LastName = "Anderson", FirstName = "Brad" },
    new Person { ID = 2, IDRole = 2, LastName = "Gray", FirstName = "Tom" },
    new Person { ID = 3, IDRole = 2, LastName = "Grant", FirstName = "Mary" },
    new Person { ID = 4, IDRole = 3, LastName = "Cops", FirstName = "Gary" }
};

var query = from p in people
            where p.LastName.Length == 4
            select p.LastName;

string[] names = query.ToArray();

for (int i = 0; i < names.Length; i++)
    Console.WriteLine(names[i]);
```

`ToList`

该运算符返回由源序列元素组成的 `List<T>` 类型。

```csharp
public static List<T> ToList<T>(
    this IEnumerable<T> source);
```

在代码清单 1-55 中，查询结果被转换为 `List<string>` 类型。此代码片段的输出为 Gray, Cops。

*代码清单 1-55. ToList 方法演示*

```csharp
var query = from p in people
            where p.LastName.Length == 4
            select p.LastName;

List<string> names = query.ToList<string>();
ObjectDumper.Write(names);
```

`ToDictionary`

该运算符返回由序列元素组成的 `Dictionary<K, E>` 类型。

```csharp
public static Dictionary<K, T> ToDictionary<T, K>(
    this IEnumerable<T> source,
    Func<T, K> keySelector);

public static Dictionary<K, T> ToDictionary<T, K>(
    this IEnumerable<T> source,
    Func<T, K> keySelector,
    IEqualityComparer<K> comparer);

public static Dictionary<K, E> ToDictionary<T, K, E>(
    this IEnumerable<T> source,
    Func<T, K> keySelector,
    Func<T, E> elementSelector);

public static Dictionary<K, E> ToDictionary<T, K, E>(
    this IEnumerable<T> source,
    Func<T, K> keySelector,
    Func<T, E> elementSelector,
    IEqualityComparer<K> comparer);
```

同时包含 `keySelector` 和 `elementSelector` 参数的原型用于指定序列中被提升为字典键和值的元素。省略 `elementSelector` 参数时，值就是元素本身。最后，包含 `comparer` 参数的原型允许我们定义在 `Dictionary<K, E>` 类型构造过程中使用的自定义比较器函数。

在代码清单 1-56 中，使用 .NET 反射和 LINQ 检索 `int` 类型的方法，并将其插入 `Dictionary<string, int>` 类型。

*代码清单 1-56. 使用 ToDictionary() 检索 Dictionary<string, int> 类型*

```csharp
var q = from m in typeof(int).GetMethods()
        group m by m.Name into gb
        select gb;

Dictionary<string, int> d = q.ToDictionary(k => k.Key, k => k.Count());
```

该查询对 `int` 类型的方法进行分组。`ToDictionary()` 方法用于检索一个字典，其中键等于方法名，值等于方法的重载数量。

`ToLookup`

该运算符返回由源序列元素组成的 `Lookup<K, T>` 类型。

```csharp
public static Lookup<K, T> ToLookup<T, K>(
    this IEnumerable<T> source,
    Func<T, K> keySelector);

public static Lookup<K, T> ToLookup<T, K>(
    this IEnumerable<T> source,
    Func<T, K> keySelector,
    IEqualityComparer<K> comparer);

public static Lookup<K, E> ToLookup<T, K, E>(
    this IEnumerable<T> source,
    Func<T, K> keySelector,
    Func<T, E> elementSelector);
```
```



```csharp
public static Lookup<K, E> ToLookup<T, K, E>(
    this IEnumerable<T> source,
    Func<T, K> keySelector,
    Func<T, E> elementSelector,
    IEqualityComparer<K> comparer);

public class Lookup<K, T> : IEnumerable<IGrouping<K, T>>
{
    public int Count { get; }
    public IEnumerable<T> this[K key] { get; }
    public bool Contains(K key);
    public IEnumerator<IGrouping<K, T>> GetEnumerator();
}
```

这个新的 `Lookup<K, T>` 类型在类型本身的实现上与 `Dictionary<K, E>` 类型不同。前者允许我们将一个键与一组值关联起来，而后者允许我们将一个键与单个值关联。

同时包含 `keySelector` 和 `elementSelector` 参数的原型用于指定序列中分别被提升为查找的键和值的元素。当省略 `elementSelector` 参数时，值就是元素本身。最后，带有 `comparer` 参数的原型允许我们定义一个在 `Lookup<K, T>` 类型构造期间使用的自定义比较器函数。

清单 1-57 创建了一个 `Lookup<string, Salary>` 类型，其键等于 salaries 序列中的 `Year` 元素，关联的值是 salary 元素本身。

*清单 1-57. `ToLookup` 方法将查询表达式结果转换为 `Lookup<string, Salary>` 类型。*

```csharp
List<Person> people = new List<Person> {
    { ID = 1, IDRole = 1, LastName = "Anderson", FirstName = "Brad"},
    { ID = 2, IDRole = 2, LastName = "Gray", FirstName = "Tom"},
    { ID = 3, IDRole = 2, LastName = "Grant", FirstName = "Mary"},
    { ID = 4, IDRole = 3, LastName = "Cops", FirstName = "Gary"}
};

List<Salary> salaries = new List<Salary> {
    { IDPerson = 1, Year = 2004, SalaryYear = 10000.00 },
    { IDPerson = 1, Year = 2005, SalaryYear = 15000.00 },
};

IEnumerable<Salary> q = from p in people
                       where p.ID == 1
                       from s in salaries
                       where s.IDPerson == p.ID
                       select s;

Lookup<string, Salary> d = q.ToLookup(k => k.Year.ToString(), k => k);
```

## 总结

这一长章涵盖了 LINQ to Objects 的两个主要部分。

首先，你了解了支持 LINQ 的 C# 3.0 新特性。你看到了扩展方法如何使用新方法扩展现有的 .NET 类型。你看到了 lambda 表达式如何提高代码可读性并帮助我们编写匿名方法。你还了解了其他新特性，如匿名类型和表达式树。

然后，你学习了所有标准查询运算符，并通过代码示例了解了它们的功能。

下一章将介绍 LINQ to SQL，它专门用于查询关系数据库（如 Microsoft SQL Server）中的信息。你在本章学到的查询表达式语法同样用于查询数据库。

# 第 2 章

## LINQ to ADO.NET

本章涵盖以下内容：

**将 LINQ 映射到数据库。** 类、属性和特性告诉 LINQ 关于数据库表的信息。

**`DataContext` 类。** 该类支持 LINQ 的 ORM 功能。

**高级特性。** LINQ to SQL 支持高级数据库特性，如事务、乐观并发、存储过程调用等。

**Visual Studio 中的 LINQ to SQL。** 安装 LINQ 后，对 LINQ to SQL 的支持（包括 IntelliSense 和调试）会被添加到 Visual Studio 中。

**LINQ to DataSet。** LINQ to SQL 被集成到 ADO.NET 中，特别是与 `DataSet` 对象集成。

### 引言

在第 1 章中，我们重点介绍了标准查询运算符，仔细研究了用于查询和修改对象的每个方法。现在你已经掌握了查询任何数据源所需的一切知识。无论数据源是内存中的对象、关系数据库还是 XML，我们都使用相同的统一语法来查询它们。只要一个对象实现了 `IQueryable<T>` 或 `IEnumerable<T>` 接口，它就是可查询的。

LINQ to SQL 实现了 `IQueryable<T>` 接口，将查询表达式转换为表达式树，然后再将其转换为 SQL 语句。

*firstPress: LINQ to ADO.NET*


## 结果使用基本 ORM 模型存储，因此行被放入我们代码创建的对象中。LINQ to SQL 运行时基础结构可以跟踪我们对象的每一次更改。要持久化更改，我们调用一个方法，所有被跟踪的更改都会被传播到数据库中。

LINQ to SQL 与 ADO.NET 2.0 类（如`Connection`和`DataSet`）兼容。你可以轻松地将 LINQ to SQL 与现有 ADO.NET 程序集成；这便是本章标题的由来。

## 数据库交互

LINQ to SQL 为 Microsoft SQL Server 2000 和 2005 引入了 LINQ 功能。得益于`IQueryable<T>`接口，理论上可以为其他数据库创建提供程序；现阶段这并不容易，但预计在最终版本中会有一个更完整的提供程序框架。

LINQ to SQL 定义了新的 C#特性、属性和类，通过将数据库对象映射到程序中的对象，让我们能够与 SQL Server 数据库交互。需要三个基本步骤：1. 为数据库中要使用的表创建类，并使用适当的 LINQ 特性修饰它们。2. 修饰这些类中的字段和属性，以便 LINQ 能够使用它们并知道如何使用。3. 创建一个`DataContext`对象，在数据库表和映射到它们的类之间进行中介。

接下来的三节将分别提供每个步骤的示例。

*第一版：LINQ to ADO.NET* 65

## 将类映射到数据库表

将类映射到数据库表，使我们能够针对该表使用 LINQ。定义在`System.Data.DLinq`命名空间中的`Table`特性，告知 LINQ 如何将类映射到数据库表。

注意 ➡ 本章使用一个名为 People 的数据库，其结构与第 1 章中的数据源相同。这使你可以专注于 LINQ 特性，而不必关心数据库的复杂性。创建数据库的说明包含在 www.apress.com 的“源代码/下载”区域提供的可下载源代码中。要运行代码示例，你必须先创建 People 数据库。

以下代码简单地声明了一个名为`Person`的新公共类，并将其与`Person`数据库表关联。

```csharp
[Table(Name="Person")]
public class Person
```

`Table`特性的`Name`属性是可选的。LINQ 使用类名作为默认的表名。

## 将字段和属性映射到表列

将字段和属性映射到表列，可使这些列对 LINQ 可用。图 2-1 展示了`Person`表的结构。我们希望将所有列作为`Person`类的属性提供给 LINQ。请注意，第一列是主键，同时也是 IDENTITY 列，因此 SQL Server 会自动设置其值。

![图片 29](img/index-83_1.jpg)

**第一版：LINQ to ADO.NET*

*图 2-1\. Person 表的结构*

对于我们要与 LINQ 一起使用的每一列，都需要声明一个属性，并用`Column`特性修饰它。由于我们使用的是属性，因此还要为底层数据声明私有字段。对于第一列`ID`，我们声明一个字段`_ID`和一个属性`ID`。

```csharp
[Table(Name="Person")]
public class Person
{
    private int _ID;
    [Column(Name="ID", Storage="_ID", DBType="int NOT NULL IDENTITY", Id=true, AutoGen=true)]
    public int ID
    {
        get { return _ID; }
        set { _ID = value; }
    }
}
```

*第一版：LINQ to ADO.NET* 67

`Column`特性有八个属性（参见表 2-1），所有属性都是可选的。我们使用了其中五个。`Name`指定列名。`DBType`不仅指定列的数据类型（`int`），还指定它不可为空且是 IDENTITY 列。`Id`属性指示该列是表主键的一部分。

`AutoGen`指示列的值由数据库生成（对于所有 IDENTITY 列都是如此）。

默认情况下，LINQ 使用属性的设置和获取访问器，但我们可以通过`Storage`属性覆盖此行为。例如，如果我们如下将`Storage`属性添加到`ID`的`Column`特性中，LINQ 将使用底层的私有字段`_ID`，而不是访问器。

```csharp
[Column(Name="ID", Storage="_ID", DBType="int NOT NULL\nIDENTITY", Id=true, AutoGen=true)]
public int ID
{
    get { return _ID; }
    set { _ID = value; }
}
```

> **注意** ➡ LINQ 仅能持久化标记了 `Column` 特性的类成员。

现在，为其余列声明私有字段和公共属性。完整的类代码见清单 2-1。

### 清单 2-1. 映射到 People 数据库中 Person 表的 Person 类

```csharp
[Table(Name="Person")]
public class Person
{
    private int _ID;
    private int _IDRole;
    private string _lastName;
    **firstPress: LINQ to ADO.NET*
    private string _firstName;

    [Column(Name="ID", Storage="_ID", DBType="int NOT NULL\nIDENTITY", Id=true, AutoGen=true)]
    public int ID
    {
        get { return _ID; }
        set { _ID = value; }
    }
}

[Column(Name="IDRole", Storage="_IDRole", DBType="int NOT NULL")]
public int IDRole
{
    get { return _IDRole; }
    set { _IDRole = value; }
}

[Column(Name="LastName", Storage="_lastName", DBType="nvarchar NOT NULL")]
public string LastName
{
    get { return _lastName; }
    set { _lastName = value; }
}

[Column(Name="FirstName", Storage="_firstName", DBType="nvarchar NOT NULL")]
public string FirstName
{
    get { return _firstName; }
    set { _firstName = value; }
}
```

*firstPress: LINQ to ADO.NET* 69

### 表 2-1. Column 特性属性

| 属性 | 描述 |
|------|------|
| `AutoGen` | 标识其值由数据库生成的列。通常我们会与定义为 `IDENTITY` 属性的主键列一起使用此属性。 |
| `DBType` | 指定列在数据库中的数据类型。如果省略此属性，LINQ 将从类成员推断类型。仅当你想使用 `CreateDatabase()` 方法创建新的数据库实例时，此属性才是必需的。 |
| `Id` | 指定列是表主键（或唯一键）的一部分。LINQ 目前仅适用于具有主键（或唯一键）的表。 |
| `IsDiscriminator` | 指示该成员保存继承层次结构的判别值。 |
| `IsVersion` | 指示该成员是数据库的时间戳或版本号。 |
| `Name` | 指定列在数据库中的名称。默认为成员名称。 |
| `Storage` | 指定属性后面的私有字段的名称。LINQ 将绕过属性的 `get` 和 `set` 访问器，直接使用该字段。 |
| `UpdateCheck` | 指定 LINQ 如何检测乐观并发冲突。可能的值为 `Always`、`Never` 和 `WhenChanged`。如果没有成员标记为 `IsVersion=true`，除非明确指定，否则所有成员都参与检测。 |

*firstPress: LINQ to ADO.NET*

## 创建数据上下文

*数据上下文*是 `System.Data.Dlinq.DataContext` 类型的对象。它支持 LINQ 所知的对象的数据库检索和更新。它处理数据库连接并实现用于数据库访问的 SQO。要在 LINQ 中使用表，它们不仅需要被映射，还必须可在数据上下文中使用。有两种方式可以让它们可用。

一种方法是创建数据上下文，然后用它创建一个 LINQ 可以用作表的对象。例如，以下两行代码

```csharp
DataContext PeopleDataContext = new DataContext(connString);
Table<Person> People = PeopleDataContext.GetTable<Person>();
```

创建了一个数据上下文 `PeopleDataContext` 和一个 `Table` 集合 `People`（用于 `Person` 数据库表），该集合在此上下文中可用。

`System.Data.DLinq` 命名空间中的一个新的泛型集合类 `Table<T>` 用于表示数据库表。

我们使用数据上下文的 `GetTable<T>()` 方法在 `PeopleDataContext` 上下文中创建了一个 `Table<Person>` 类型的 `People` 对象。传递给 `DataContext` 构造函数的参数与传递给 ADO.NET 连接的参数相同。示例如下：

```csharp
String connString = @"
    Data Source=.;
    Initial Catalog=People;
    Integrated Security=True
";
```

结果是 LINQ 将我们的数据库识别为 `PeopleDataContext`，而 `Person` 表被识别为 `People`。

> **注意** ➡ `Table<T>` 泛型集合类型实现了 `IEnumerable<T>` 和 `IQueryable<T>`，同时还实现了同时包含 `IEnumerable` 和 `IQueryable` 的 `ITable`。

另一种方式（也是推荐的方式）是使用*强类型* *数据上下文*，如下所示：

```csharp
public partial class PeopleDataContext : DataContext
{
    public Table<Person> People;
    public PeopleDataContext(String connString) : base(connString) { }
}
```

*firstPress: LINQ to ADO.NET* 71

在这个示例中，我们声明了一个类 `PeopleDataContext` 来表示数据上下文。该类包含一个字段 `People`，对应数据库表 `Person`。构造函数使用连接字符串调用了 `DataContext` 的基类构造函数。

要使用强类型上下文，我们在执行第一次查询之前先实例化它，就像这样：

```csharp
PeopleDataContext people = new PeopleDataContext(connString);
```

在这个例子中，我们的数据库在 LINQ 中被称为 `people`，而 `Person` 表被称为 `People`。

现在我们已经完成了让 LINQ 将 `Person` 数据库表作为 `People` 集合来管理所需的所有设置。查询它的方式将类似于我们在第 1 章中对内存对象进行查询的方式。

## 使用 LINQ to SQL 查询数据库

查询数据库与查询内存对象唯一的区别在于，我们需要在第一次查询之前先实例化数据上下文。在清单 2-2 中，`Main()` 方法的第一行代码就完成了这一操作。

*清单 2-2. 包含查询数据库代码的 Main 类*

```csharp
class Program
{
    static void Main(string[] args)
    {
        PeopleDataContext people = new PeopleDataContext();
        var query =
            from p in people.People
            from s in people.Salaries
            where p.ID == s.ID
            select new { p.LastName, p.FirstName, s.Year, s.SalaryYear };
        foreach (var row in query)
        {
            Console.WriteLine("Name: {0}, {1} - Year: {2}", row.LastName, row.FirstName, row.Year);
            Console.WriteLine("Salary: {0}", row.SalaryYear);
        }
    }
}
```

![Image 30](img/index-89_1.jpg)

*firstPress: LINQ to ADO.NET*

`DataContext` 是一个双向通道，LINQ 通过它查询数据库，并将查询结果转换为对象。图 2-2 显示了清单 2-2 中代码的输出结果。

*图 2-2. 输出结果与第 1 章中的示例类似，但这次数据是从 SQL Server 数据库中检索的。*

`DataContext` 类会将 LINQ 查询转换为 SQL 查询。`DataContext` 类的 `Log` 属性是查看发送到数据库的 SQL 查询的简便方法。参见清单 2-3 中的代码片段：

*清单 2-3. 显示数据上下文发送的 SQL 查询*

```csharp
PeopleDataContext people = new PeopleDataContext();
people.Log = Console.Out;
var query =
    from p in people.People
    from s in people.Salaries
    where p.ID == s.ID
    select new { p.LastName, p.FirstName, s.Year, s.SalaryYear };
foreach (var row in query)
{
    Console.WriteLine("Name: {0}, {1} - Year: {2}", row.LastName, row.FirstName, row.Year);
    Console.WriteLine("Salary: {0}", row.SalaryYear);
}
```

第二行将日志重定向到控制台，如图 2-3 所示。

![Image 31](img/index-90_1.jpg)

*firstPress: LINQ to ADO.NET* 73

*图 2-3. 数据上下文发送的 SQL 查询*

还有另外两种方法可以查看 LINQ 发送的 SQL。使用 `DataContext` 的 `GetQueryText` 方法可以查看 `SELECT` 语句。该方法需要将 LINQ 查询作为参数传入。`GetChangeText` 方法用于 `INSERT`、`UPDATE` 和 `DELETE` 语句，只有当与数据库表关联的对象被修改后，才会生成相应的 SQL。清单 2-4 演示了这两个方法的使用。

*清单 2-4. 使用 GetQueryText 和 GetChangeText 方法查看 SQL 语句*

```csharp
PeopleDataContext people = new PeopleDataContext();
var query =
    from p in people.People
    from s in people.Salaries
    where p.ID == s.ID
    select new { p.LastName, p.FirstName, s.Year, s.SalaryYear };
Console.WriteLine(people.GetQueryText(query));
Console.WriteLine();
foreach (var row in query)
{
    Console.WriteLine("Name: {0}, {1} - Year: {2}", row.LastName, row.FirstName, row.Year);
    Console.WriteLine("Salary: {0}", row.SalaryYear);
}
Person person = new Person();
person.IDRole = 1;
person.FirstName = "From";
person.LastName = "Code";
people.People.Add(person);
```

![Image 32](img/index-91_1.jpg)

*firstPress: LINQ to ADO.NET*

```csharp
Console.WriteLine();
Console.WriteLine(people.GetChangeText());
```

```markdown
从图 2-4 所示的输出可以看出，`INSERT` 语句后跟有一条 `SELECT` 指令，该指令用于检索包含在 `@@IDENTITY` T-SQL 变量中的新行标识符。

*图 2-4. 检索由 LINQ 生成的 SQL 语句的另外两种方法*

`INSERT` 语句由 LINQ 生成，因为代码向 `PeopleDataContext` 类所包含的 `People` 实体类中添加了新行。

## 添加、修改和删除行

如清单 2-4 所示，添加新行包括：创建一个映射到数据表的类的对象，设置其值，然后在相应的 `Table<T>` 实例上调用 `Add` 方法。

这是一种经典的面向对象方法——将对象添加到集合中——但这一次你是在向数据库表中添加行！

你无需编写任何 SQL；一切均由数据上下文透明处理。然而，只有调用清单 2-5 所示的 `SubmitChanges` 方法后，数据库中才会发生实际更改。

*清单 2-5. `SubmitChanges` 方法将更改传播到数据库*

```
PeopleDataContext people = new PeopleDataContext();

Person person = new Person();

person.IDRole = 1;

person.FirstName = "From";

person.LastName = "Code";

![Image 33](img/index-92_1.jpg)

*firstPress: LINQ to ADO.NET* 75

people.People.Add(person);

people.SubmitChanges();

var query =

from p in people.People

select p;

foreach(var row in query)

{

Console.WriteLine(

"Name: {0}, {1}", row.LastName, row.FirstName);

}
```

`Add` 方法通过新增行修改了 `Person` 表之后，`SubmitChanges()` 方法将联系数据库并执行相关的 SQL 语句。同时，该方法还能够将泛型占位符 `@p0`、`@p1` 和 `@p2` 替换为对象中包含的相关值。图 2-5 的输出显示，数据库中已添加了新行。

*图 2-5. 通过代码添加了新行*

接下来你将学习修改和删除行。要修改某行，首先需要检索该行，然后更改其值，如清单 2-6 所示。

*清单 2-6. 使用 LINQ to SQL 修改行*

```
PeopleDataContext people = new PeopleDataContext();

var person = people.People.Single(p => p.ID == 5); person.FirstName = "Name";

person.LastName = "Modified";

Console.WriteLine(people.GetChangeText());

people.SubmitChanges();
```

在这段代码片段中，我们使用 `Single` 方法检索出 ID 等于 5 的唯一行，然后更改了一些属性，

![Image 34](img/index-93_1.jpg)

*firstPress: LINQ to ADO.NET*

并调用 `SubmitChanges()` 来更新数据库表。图 2-6 显示了由 LINQ 生成的 SQL。

*图 2-6. LINQ to SQL 生成的 `UPDATE` 语句*

如你所见，LINQ 生成的 `UPDATE` 语句仅包含代码中更改过的列。最后的 `SELECT` 用于检索更新过程所影响的行数。

删除行的过程更简单，不需要先往返数据库检索该行。我们可以使用 `DataContext` 类的 `Remove` 方法，并指定一个预先设置了要删除行的标识符值的对象。

清单 2-7 展示了相关代码。

*清单 2-7. 使用 `Remove()` 方法从数据库中删除行*

```
PeopleDataContext people = new PeopleDataContext();

Person person = new Person();

person.ID = 5;

people.People.Remove(person);

Console.WriteLine(people.GetChangeText());

people.SubmitChanges();
```

该代码创建一个新的 `Person` 对象，并将其主键设置为要删除的行的值。最后，将该对象传递给 `Remove` 方法，并通过调用 `SubmitChanges()` 方法提交更改。

## DataContext：高级特性

我们重点关注了 LINQ to SQL（位于 `System.Data.DLinq.dll` 程序集中）提供的基本特性。数据上下文还有更多特性。在接下来的章节中，你将了解如何定义实体之间的关系，以及这样做的益处。

## 定义实体之间的关系
```


我们首先要探讨的功能涉及表之间的关系。像 Microsoft SQL Server 这样的关系数据库，支持使用主键和外键在两个表之间定义关系。例如，包含订单列表的表可以有一个指向客户表的外键。利用这种关系，我们可以轻松检索特定客户的所有记录。此外，我们还可以定义当某些操作发生时，应用于相关表行的规则。例如，当某个客户被删除时，我们可以通知数据库同时删除该客户的所有订单行。

对象之间的关系则以不同方式定义。

通常，一个类会包含另一个类中相关对象的集合。

LINQ to SQL 提供了一种类似关系型数据库的方式来定义两个实体类之间的关系。借助 `EntitySet<T>` 和 `EntityRef<T>` 等泛型类型，我们可以定义参与关系的类成员。

实现实体类之间关系的步骤如下：

1. 在父实体类中添加一个私有的 `EntitySet<T>` 字段，用于收集属于子实体类的对象。
2. 添加封装对该私有字段访问的属性。此外，需要添加 `Association` 特性来指定某些属性，例如关系名称以及关系中涉及的外键。
3. 使用两参数构造函数初始化该私有字段。
4. 在子实体类中添加一个私有的 `EntityRef<T>` 字段，用于获取父实体对象的实例。
5. 添加封装对该私有字段访问的属性。同样，需要为该属性添加 `Association` 特性。

firstPress: LINQ to ADO.NET

6. 使用默认构造函数初始化该私有字段。

在 People 数据库中，`Person` 表有一个外键 `IDRole`，指向 `Role` 表的主键。通过在 `Role` 和 `Person` 类定义中使用 LINQ to SQL 的 `Association` 特性（位于 `System.Data.DLinq` 命名空间），我们可以在代码中指定这些表之间的关系。接下来将上述步骤应用于 `Role` 和 `Person` 类。清单 2-8 给出了父实体类 `Role` 的代码。

清单 2-8. Role 实体类

```
[Table(Name="Role")]
public class Role
{
    private int _ID;
    private string _Description;
    private EntitySet<Person> _People;

    public Role() {
        _People = new EntitySet<Person>(
            new Notification<Person>(Attach_Person),
            new Notification<Person>(Detach_Person));
    }

    [Association(
        Name="FK_Person_Role",
        Storage="_People",
        OtherKey="IDRole")]
    public EntitySet<Person> People
    {
        get { return _People; }
        set { _People.Assign(value); }
    }

    private void Attach_Person(Person entity) {
        entity.Role = this;
    }

    private void Detach_Person(Person entity) {
        entity.Role = null;
    }

    [Column(Name="ID",
        Storage="_ID",
        DBType="int NOT NULL IDENTITY",
        Id=true,
        firstPress: LINQ to ADO.NET 79
        AutoGen=true)]
    public int ID
    {
        get { return _ID; }
        set { _ID = value; }
    }

    [Column(Name="RoleDescription",
        Storage="_Description",
        DBType="nvarchar NOT NULL")]
    public string RoleDescription
    {
        get { return _Description; }
        set { _Description = value; }
    }
}
```

`Role` 实体类代表父表。这就是为什么它拥有一个私有的 `EntitySet<Person> _People`，其中包含属于某个角色的 `Person` 对象。

`Role` 类需要定义一个公共属性，用于封装对私有 `EntitySet<Person>` 字段的访问。以下是该属性的代码片段：

```
[Association(
    Name="FK_Person_Role",
    Storage="_People",
    OtherKey="IDRole")]
public EntitySet<Person> People
{
    get { return _People; }
    set { _People.Assign(value); }
}
```

`EntitySet<T>` 的 `Assign` 方法用于设置集合中的新值，以便新对象能被 LINQ to SQL 及其变更跟踪服务所监控。


`Association` 属性告知 LINQ to SQL 关系名称、用于存储 `Person` 对象集合的私有字段以及相关表中的外键。`Association` 属性也提供了 `ThisKey` 属性（完整属性列表见表 2-2）。它表示与 `OtherKey` 相关的父表键。在我们的示例中，`ThisKey` 被省略了，因为它与主键一致，LINQ to SQL 能够自动推断其名称。

firstPress: LINQ to ADO.NET

**表 2-2：Association 属性完整列表**

- `Name`：标识关系的名称。通常其值与数据库中定义的外键约束关系名称相同。如果你打算使用 `DataContext` 类中的 `CreateDatabase()` 方法以此关系创建新数据库，则必须指定该属性。在与此关系组成关系的实体类中，你必须使用相同的名称。
- `IsParent`：当设置为 `true` 时，此属性指示相关的实体类是父类。
- `OtherKey`：标识父实体类的键列表，以逗号分隔。如果未指定键，LINQ to SQL 会推断它们，并假定它们等于父实体类中定义的主键。
- `Storage`：包含类中定义的私有字段的名称。指定此属性时，LINQ to SQL 将使用类的字段来访问数据，而不是使用相关的 get 和 set 访问器。
- `ThisKey`：标识此实体类的键列表，以逗号分隔。如果未指定键，LINQ to SQL 会假定它们等于此类中定义的主键。
- `Unique`：当设置为 `true` 时，此属性指示实体之间将存在 1:1 关系。

下一步是使用 `Role` 类构造函数初始化私有字段：

```csharp
public Role() {
    _People = new EntitySet<Person>(
        new Notification<Person>(Attach_Person),
        new Notification<Person>(Detach_Person));
}
```

firstPress: LINQ to ADO.NET 81

我们向 `EntitySet<T>` 构造函数传递了两个委托方法。

`Attach_Person` 方法会将相关的 `Role` 对象设置到新的 `Person` 对象中。`Detach_Person` 方法会将 `Person` 对象中的相关 `Role` 对象设置为 `null`：

```csharp
private void Attach_Person(Person entity) {
    entity.Role = this;
}

private void Detach_Person(Person entity) {
    entity.Role = null;
}
```

在与 `Person` 数据库表相关的子实体类中，我们添加了一个私有的 `EntityRef<Role>` 字段，这样我们就可以简单地检索其角色：

`Console.WriteLine(person.Role.RoleDescription);`

接下来，我们必须添加一个包含用于获取和设置私有字段值的访问器的公共属性。根据前面列出的步骤，即使对这个公共属性，我们也必须使用 `Association` 属性。这里我们应该使用与前面示例中相同的名称，因为 LINQ to SQL 需要知道我们将要定义关系的另一端。此外，使用 `ThisKey` 属性，我们可以指定与数据库表的外键列相关的子实体类的列名。最后，`IsParent` 属性设置为 `true` 表示相关的实体类是父类。

清单 2-9 展示了如何修改 `Person` 类以定义与 `Role` 类的关系：

*清单 2-9. 修改后的 Person 类以包含与 Role 类的关系*

```csharp
[Table(Name="Person")]
public class Person
{
    private int _ID;
    private int _IDRole;
    private string _lastName;
    private string _firstName;

    public Person() {
        _Role = default(EntityRef<Role>);
    }

    [Column(Name="FirstName",
        Storage="_firstName",
        DBType="nvarchar NOT NULL")]
    public string FirstName
    {
        get { return _firstName; }
        set { _firstName = value; }
    }

    [Column(Name="LastName",
        Storage="_lastName",
        DBType="nvarchar NOT NULL")]
    public string LastName
    {
        get { return _lastName; }
        set { _lastName = value; }
    }

    [Column(Name="IDRole",
        Storage="_IDRole",
        DBType="int NOT NULL")]
    public int IDRole
    {
```


```csharp
get { return _IDRole; }

set { _IDRole = value; }

}

[Column(Name="ID",
    Storage="_ID",
    DBType="int NOT NULL IDENTITY",
    Id=true,
    AutoGen=true)]
publi c int ID
{
    get { return _ID; }
    set { _ID = value; }
}

private EntityRef<Role> _Role;

[Association(Name="FK_Person_Role",
    Storage="_Role",
    ThisKey="IDRole",
    IsParent=true)]
publi c Role Role
{
    get { return _Role.Entity; }
    set {
        Role v = this._Role.Entity;
        *firstPress: LINQ to ADO.NET* 83
        if (v != value) {
            if (v != null) {
                this._Role.Entity = null;
                v.People.Remove(this);
            }
            this._Role.Entity = value;
            if ((value != null)) {
                value.People.Add(this);
            }
        }
    }
}
```

下面的类构造函数使用了应用于泛型类型的 `default` 关键字来初始化其值：

```csharp
publi c Person() {
    _Role = default(EntityRef<Role>);
}
```

将 `default` 关键字应用于结构数据类型（例如 `EntityRef<T>`）时，会初始化结构中的每个字段，将引用数据类型设置为 `null`，将数值数据类型设置为零。

在 set 访问器中，我们检查指定的值是否与 `_Role` 字段的 `Entity` 属性中的值不同。如果不同，则必须先移除旧值，再添加新值。最后，将 `this` 关键字指向的 `Person` 对象添加到 `People` 集合中以维护引用完整性：

```csharp
publi c Role Role
{
    get { return _Role.Entity; }
    set {
        Role v = this._Role.Entity;
        if (v != value) {
            if (v != null) {
                this._Role.Entity = null;
                v.People.Remove(this);
            }
            this._Role.Entity = value;
            if ((value != null)) {
                value.People.Add(this);
            }
        }
    }
}
```

![Image 35](img/index-101_1.jpg)

*firstPress: LINQ to ADO.NET*

## 使用两个相关的实体类

既然我们已经定义了两个实体类之间的关系，就可以用它来查询和修改数据。

清单 2-10 中的代码检索单个 `Person` 对象，然后使用其角色。

*清单 2-10. 检索 Person 并使用其 Role 属性*

```csharp
PeopleDataContext people = new PeopleDataContext();
people.Log = Console.Out;
var query =
    from p in people.People
    where p.ID == 1
    select p;
foreach(var row in query)
{
    Console.WriteLine(
        "Full Name: {0} {1} Role: {2}",
        row.FirstName,
        row.LastName,
        row.Role.RoleDescription);
}
```

我们不需要连接两个表来访问角色。LINQ to SQL 会生成两个 SQL 查询来检索 `Person` 和相关联的 `Role` 数据。参见图 2-7 中的两个 SQL 语句。

*图 2-7. 清单 2-10 的输出*

注意在图 2-7 中，`@p0` 参数在两个查询中都被使用。它们是两个不同的查询，因此 `@p0` 参数具有

![Image 36](img/index-102_1.jpg)

*firstPress: LINQ to ADO.NET* 85

不同的值。第一个查询中使用的 `@p0` 参数是 LINQ 查询中指定的值。第二个查询中使用的 `@p0` 参数是在 `Role` 属性修饰中使用的 `Association` 特性的 `ThisKey` 属性所指定的值。

在清单 2-11 中，我们将检索一个角色，然后使用其 `People` 属性来添加一个新的人。

*清单 2-11. 从 Role 开始向数据库添加新 Person*

```csharp
PeopleDataContext people = new PeopleDataContext();
people.Log = Console.Out;
Role role = people.Roles.Single(r => r.ID == 1);
Person person = new Person();
person.FirstName = "From";
person.LastName = "Relationship";
role.People.Add(person);
people.SubmitChanges();
```

由于两个实体类之间存在关系，我们不必为 `Person` 对象指定 `IDRole`。当一个新的 `Person` 对象被添加到 `Role` 实体类的 `people` 集合中时，它将由 `Attach_Person` 委托函数分配。

图 2-8 显示了 LINQ to SQL 生成的 `INSERT` 语句。注意，系统会为 `INSERT` 自动创建一个本地事务。

*图 2-8. LINQ to SQL 生成的 INSERT 语句*

当两个实体类之间定义了关系时，删除一行及其所有相关行非常简单。清单 2-12 删除一个角色及其所有相关的 `Person` 记录。

*清单 2-12. 删除一个 Role 及其所有相关的 Person 记录*

**firstPress: LINQ to ADO.NET*

```csharp
PeopleDataContext people = new PeopleDataContext();
```


```csharp
people.Log = Console.Out;

Role role = new Role();
role.RoleDescription = "Administrator";

Person person = new Person();
person.FirstName = "From";
person.LastName = "Code";

role.People.Add(person);
people.Roles.Add(role);
people.SubmitChanges();

Role admin = people.Roles.Single(r => r.ID == role.ID);
people.Roles.Remove(admin);
people.SubmitChanges();
```

它会新建一个角色，如下所示：

```csharp
Role role = new Role();
role.RoleDescription = "Administrator";
```

然后向其中添加一个新的人员：

```csharp
Person person = new Person();
person.FirstName = "From";
person.LastName = "Code";
role.People.Add(person);
people.Roles.Add(role);
```

代码使用新角色的标识符来检索添加到数据库中的新行：

```csharp
Role admin = people.Roles.Single(r => r.ID == role.ID);
people.Roles.Remove(admin);
people.SubmitChanges();
```

这一行为并非通过 `Association` 特性及其属性获得。没有使用反射技术来推断与 `Role` 实体对象相关的行。此外，也没有检查外键约束规则（例如级联删除每个相关行）。秘密就在于 `EntitySet<T>` 构造函数。我们提供了两个委托函数，分别响应 `Person` 实体类的 `Add` 和 `Remove` 事件。在 `Detach_Person` 委托函数体中，我们将 `Role` 值设置为 `null`，从而引发对 `Role` 属性 set 访问器的调用。正是在 `Detach_Person` 的函数体中，你将找到与角色相关的 `Person` 行的 `Remove()` 方法。父类调用的 `Remove()` 方法会为与其相关的每个子行调用 `Detach` 委托函数。对于与 `Role` 对象相关的每个 `Person` 对象，该过程都会执行一次。

*第一版：LINQ to ADO.NET* 87

## 其他 LINQ to SQL 功能

在本节中，我们将介绍以下内容：

- 使用 `SQLMetal` 自动生成实体类和关联
- 使用 `INotifyPropertyChanging` 接口与 LINQ 通信变更
- 使用开放式并发和数据库事务
- 使用存储过程
- 通过程序创建数据库

### SQLMetal

LINQ to SQL 有一个名为 `SQLMetal` 的命令行工具，可以自动生成实体类、属性和关联。

表 2-3 列出了 `SQLMetal` 的选项。

*表 2‑3. SQLMetal 生成工具选项*

| 选项 | 说明 |
|------|------|
| `/server:<name>` | 表示要连接的 Microsoft SQL Server 服务器名称。 |
| `/database:<name>` | 表示用于生成实体类的 Microsoft SQL Server 数据库名称。 |
| `/user:<name>` | 表示用于连接数据库服务器的用户名。 |
| `/password:<name>` | 表示用于连接数据库服务器的用户密码。 |
| `/views` | 提取数据库视图。 |
| `/functions` | 提取数据库用户函数。 |
| `/sprocs` | 提取数据库存储过程。 |
| `/code:<filename>` | 指定包含实体类和数据上下文的文件名。 |
| `/language:<name>` | 有两个选项：C#（默认）和 VB。使用这两个选项之一可以生成指定语言的代码文件。 |
| `/xml:<filename>` | 指定一个 XML 文件名，该文件将包含数据库元数据以及一些关于类和属性的信息。 |
| `/map:<filename>` | 获取带有映射属性的外部 XML 文件。代码中生成的实体将不再包含类和属性的特性修饰，因为这些特性已包含在 XML 映射文件中。 |
| `/pluralize` | 获取带有英语复数形式的实体类和属性名称。 |
| `/namespace` | 指定包含生成的实体类的命名空间。 |
| `/dataAttributes` | 为实体类属性添加特性，例如针对数值的 `Precision` 特性以及提供基础数据架构信息的 `DataObjectField` 特性。 |
| `/timeout:<value>` | 指定每个数据库命令的超时时间（以秒为单位）。 |

以下命令使用 `SQLMetal` 生成实体类，以便通过 Windows 集成安全访问 Microsoft SQL Server 2005 数据库中的 `People` 数据库：

*第一版：LINQ to ADO.NET* 89

```bash
sqlmetal /server:pc-ferracchiati /database:People /pluralize /code:People.cs
```

如果要使用 SQL Server 安全，则需要在命令中添加两个选项，指定用户名和密码：

```bash
sqlmetal /server:pc-ferracchiati /database:People /user:sa /password:sapass /pluralize /code:People.cs
```

你也可以仅通过指定数据库的 `.MDF` 文件来生成实体类：

```bash
sqlmetal /pluralize /code:People.cs c:\data\people.mdf
```

> **注意** ➡ 如果在分隔选项和值的冒号后面使用空格，将收到未处理的异常。

### INotifyPropertyChanging 接口

打开 `SQLMetal` 工具生成的代码，我们可以看到它与我们编写的代码之间有一些细微差别。有四种类型的构造函数接受不同的连接属性（如连接字符串和 `IDBConnection` 对象），但最大的区别在于使用了 `INotifyPropertyChanging` 和 `INotifyPropertyChanged`：

```csharp
[Table(Name="Person")]
public partial class Person : INotifyPropertyChanging, INotifyPropertyChanged
{
    private int _ID;
```

`INotifyPropertyChanging` 接口位于 `System.Data.DLinq` 命名空间中。`INotifyPropertyChanged` 接口位于 `System.ComponentModel` 命名空间中。两个接口都需要两个事件：

```csharp
public event PropertyChangedEventHandler PropertyChanging;
public event PropertyChangedEventHandler PropertyChanged;
```

它们还需要用于处理接口的虚方法：

```csharp
protected virtual void OnPropertyChanging(string PropertyName) {
    if ((this.PropertyChanging != null)) {
        this.PropertyChanging(this, new PropertyChangedEventArgs(PropertyName));
    }
}

protected virtual void OnPropertyChanged(string PropertyName) {
    if ((this.PropertyChanged != null)) {
        this.PropertyChanged(this, new PropertyChangedEventArgs(PropertyName));
    }
}
```

在生成的代码中，每个列的 set 访问器都会调用两个方法：`OnPropertyChanging` 方法在变量被设置为给定值之前调用，`OnPropertyChanged` 方法在变量被设置之后调用。

```csharp
[Column(Storage="_ID", DBType="Int NOT NULL IDENTITY", Id=true, AutoGen=true)]
public int ID {
    get {
        return this._ID;
    }
    set {
        if ((this._ID != value)) {
            this.OnPropertyChanging("ID");
            this._ID = value;
            this.OnPropertyChanged("ID");
        }
    }
}
```

使用 `INotifyPropertyChanging` 和 `INotifyPropertyChanged` 并不是强制性的。实际上，我们编写的代码运行良好。但这些接口有助于 LINQ 进行变更跟踪。`OnPropertyChanging` 和 `OnPropertyChanged` 方法能显著改进变更跟踪，因为 LINQ 无需手动检查变更。如果你不使用这两个接口，也不通知 LINQ 行的更改，它将使用同一个对象的两个副本来判断是否有变化。每个表将存在两个对象，这会在调用 `SubmitChanges()` 时浪费内存和 CPU 周期。

### 开放式并发和数据库事务

到目前为止我们所做的，只有在单用户操作数据集时才能良好运行。如果一个应用程序使用 LINQ 查询从已被其他用户访问过的表中检索数据，然后尝试修改某些行，则可能引发异常。这是因为 LINQ to SQL 使用了*开放式并发*。

![图 37](img/index-108_1.jpg)

*第一版：LINQ to ADO.NET* 91
```


## LINQ to SQL

`LINQ to SQL` 会跟踪对象在通过查询检索并由 `foreach` 语句或 `ToList()` 等缓存方法填充后的更改。如果另一个用户已从数据库中检索了一行并更改了其内容，当我们尝试提交更改时，将收到异常。实际上，LINQ 的更改跟踪服务会发现该行已从其原始状态（即我们检索时的状态）发生更改，并引发异常。要测试乐观并发功能，请编写并执行清单 2-13 中的代码。

*清单 2-13. 测试乐观并发功能*

```csharp
PeopleDataContext people = new PeopleDataContext();

Person p = people.People.Single(person => person.ID == 1);

p.LastName = "Optimistic";
p.FirstName = "Concurrency";

Console.ReadLine();

people.SubmitChanges();
```

该代码简单地检索标识符等于 `1` 的 `Person` 行，更改一些属性，并在按下按键后提交更改。这允许我们在另一个应用程序实例中按下按键之前，执行同一应用程序的另一个实例来检索同一行。在第一个应用程序中按下按键将修改该行，而在第二个应用程序中按下按键将引发图 2-9 所示的异常。

*图 2-9. 乐观并发被违反时 LINQ 引发的异常*

**第一版：LINQ to ADO.NET**

并发由 `DataContext` 类管理。当我们调用 `SubmitChanges()` 时，数据上下文使用 `ReadCommit` 隔离级别创建一个本地事务；即使用乐观并发。

这是默认行为。当我们修饰实体类的属性时，可以指示哪些属性参与乐观并发。使用 `Column` 特性的 `UpdateCheck` 属性，我们可以指定 `Never`，这样 LINQ 在并发检查时会忽略该列。

```csharp
[Column(Name="FirstName",
        Storage="_firstName",
        DBType="nvarchar NOT NULL",
        UpdateCheck=UpdateCheck.Never)]
public string FirstName
{
    get { return _firstName; }
    set { _firstName = value; }
}

[Column(Name="LastName",
        Storage="_lastName",
        DBType="nvarchar NOT NULL",
        UpdateCheck=UpdateCheck.Never)]
public string LastName
{
    get { return _lastName; }
    set { _lastName = value; }
}
```

按照所示修改 `Person` 实体类后，清单 2-13 中的代码将正常工作而不会引发异常，因为这两列不参与乐观并发检查。

`LINQ to SQL` 提供了一种管理更新冲突的高级技术。当我们调用 `SubmitChanges()` 时，可以指定一个 `ConflictMode` 枚举值来改变 LINQ 管理乐观并发的方式。

使用 `ConflictMode.ContinueOnConflict` 时，`OptimisticConcurrencyException` 会填充一些属性，我们可以利用这些属性来自定义乐观并发的管理方式。

使用 `try` 语句可以捕获 `OptimisticConcurrencyException`，然后使用其 `Resolve()` 方法指定三个值之一，这三个值分别对应三种解决更新冲突的不同方式：

- `KeepChanges`：对象中的旧值被另一个客户端更改的新值刷新。系统会自动执行新的 `SubmitChanges()` 调用，并使用对象中的当前值来更新行。
- `KeepCurrentValues`：这将回滚另一个客户端对原始数据库状态所做的所有更改。系统会自动执行新的 `SubmitChanges()` 调用，并使用对象中的当前值来更新行。
- `OverwriteCurrentValues`：对象将其数据替换为数据库中行的新状态。

清单 2-14 中的代码在检测到乐观并发异常后，使用 `KeepChanges` 调用 `Resolve` 方法。

*清单 2-14. 管理乐观并发冲突的 try 语句*

```csharp
PeopleDataContext people = new PeopleDataContext();

Person p = people.People.Single(person => person.ID == 1);

p.LastName = "Optimistic";
p.FirstName = "Concurrency";

try
{
    people.SubmitChanges(ConflictMode.ContinueOnConflict);
}
catch(OptimisticConcurrencyException oce)
{
    oce.Resolve(RefreshMode.KeepChanges);
}
```

有时我们需要锁定一行，直到完成对其的管理。这可以通过使用事务和 *悲观并发* 功能来实现。

.NET 2.0 在 `System.Transactions` 命名空间中提供了 `TransactionScope` 类。实现悲观并发的一种简单方法是使用 `using` 语句。在 `using` 块内，我们可以实例化一个 `TransactionScope`，并作为最后一个操作调用其 `Complete()` 方法（参见清单 2-15）。

*清单 2-15. 使用 TransactionScope 实现悲观并发*

![Image 38](img/index-111_1.jpg)

**第一版：LINQ to ADO.NET**

```csharp
PeopleDataContext people = new PeopleDataContext();

using (TransactionScope t = new TransactionScope())
{
    Person p = people.People.Single(person => person.ID == 1);

    p.LastName = "Pessimistic";
    p.FirstName = "Concurrency";

    Console.ReadLine();

    people.SubmitChanges();
    t.Complete();
}
```

我们可以通过执行两个独立的应用程序实例（如清单 2-13 中）来测试悲观并发。两个事务都试图锁定同一行，SQL Server 决定终止哪一个（“死锁牺牲品”）（见图 2-10）。

*图 2-10. 悲观并发死锁解决*

`LINQ to SQL` 甚至能够与旧的 ADO.NET 应用程序代码集成。我们可以将 `DataContext` 类与 `SqlTransaction` 类一起使用，但需要做更多工作来实现本地事务。在清单 2-16 的代码片段中，使用 ADO.NET 本地事务向相关表中添加了一个新的 `Role`。

*清单 2-16. 将 ADO.NET 本地事务与 LINQ to SQL 结合使用*

```csharp
PeopleDataContext people = new PeopleDataContext();
people.Log = Console.Out;

Role r = new Role();
r.RoleDescription = "Integration with old ADO.NET apps";
people.Roles.Add(r);

people.Connection.Open();
people.LocalTransaction = people.Connection.BeginTransaction();

try
{
    people.SubmitChanges();
    people.LocalTransaction.Commit();
    people.AcceptChanges();
}
catch(Exception ex)
{
    people.LocalTransaction.Rollback();
    people.RejectChanges();
    throw ex;
}
finally
{
    if (people.Connection.State == System.Data.ConnectionState.Open)
        people.Connection.Close();
    people.LocalTransaction = null;
}
```

如清单 2-16 所示，我们需要注意一些事项，例如手动打开和关闭连接，以及调用 `Commit()` 或 `Rollback()`（分别在一切正常或出现问题时）。此外，我们还需要通知 `DataContext` 类适当地接受或拒绝更改。

### 存储过程

`LINQ to SQL` 自动生成 SQL 语句来执行选择行、插入行等操作。我们通常更倾向于使用现有的存储过程或创建新的存储过程来访问数据并提高应用程序性能。*存储过程*是预编译并存储在 SQL Server 数据库中的 SQL 语句过程。当您调用存储过程时，数据库服务器会简单地执行它，而无需执行其他操作（例如检查其中的 SQL 语法）。在许多情况下，调用存储过程来检索行比使用动态 SQL 效果更好。

`LINQ to SQL` 提供了 `DataContext` 类的 `ExecuteCommand` 方法来调用存储过程。该方法有两个参数：要执行的 SQL 命令以及可在 SQL 命令中使用的参数集合。

**第一版：LINQ to ADO.NET**

在继承自 `DataContext` 的类中，我们可以添加一个方法来调用 `ExecuteCommand()` 方法，该方法提供存储过程名称及其参数：

```csharp
public void InsertRole(Role r)
{
    this.ExecuteCommand("exec uspInsertRole @description={0}", r.RoleDescription);
}
```


```markdown
`uspInsertRole` 存储过程仅用于添加新角色，接受角色描述作为参数（角色的标识符为标识类型，由服务器自动递增）。`ExecuteCommand()` 方法会将命令中的每个占位符替换为集合中包含的相应参数。

然而，这仍然不够；我们需要告诉 LINQ to SQL 在向数据库添加新角色时使用这个新方法。我们可以通过在方法声明前指定 `InsertMethod` 属性来实现：

```
[InsertMethod]
public void InsertRole(Role r)
{
    this.ExecuteCommand("exec uspInsertRole @description={0}", r.RoleDescription);
}
```

至此，我们已经编写了所有必要的代码来执行存储过程，而不是执行 LINQ to SQL 生成的代码。在清单 2-17 中，一个新角色被添加到相关表中，并使用 Log 属性显示 LINQ 调用的代码。

清单 2-17. 添加新角色并自动调用存储过程

```
PeopleDataContext people = new PeopleDataContext();
people.Log = Console.Out;
Role r = new Role();
r.RoleDescription = "By SP";
people.Roles.Add(r);
people.SubmitChanges();
```

执行上述代码时，你将获得如图 2-11 所示的结果，该图展示了 LINQ 如何自动调用存储过程。

![Image 39](img/index-114_1.jpg)

firstPress: LINQ to ADO.NET 97

图 2-11. 框架使用我们的存储过程，而不是生成插入新角色的代码。

要使用存储过程更新行，我们可以在继承自 `DataContext` 的类中指定一个更新方法，并用 `UpdateMethod` 属性修饰。更新方法的原型与其他方法略有不同，因为它需要接受两个参数：前者是原始状态下的待更新对象，后者是当前状态下的待更新对象。在调用 `ExecuteCommand()` 方法之前，我们需要手动检查每个条件。例如，在下面的代码片段中，在存储过程执行之前，会将角色描述与原始描述进行比较，以确定它是否真的发生了变化：

```
[UpdateMethod]
public void UpdateRole(Role oldRole, Role newRole)
{
    if (oldRole.RoleDescription != newRole.RoleDescription)
    {
        int iRowsAffected = this.ExecuteCommand("exec uspUpdateRole @id={0}, @description={1}",
            newRole.ID,
            newRole.RoleDescription);
        if (iRowsAffected < 1)
            throw new OptimisticConcurrencyException();
    }
}
```

此外，我们还需要检查 `ExecuteCommand()` 的返回值，因为如果返回值小于 1，则表示发生了乐观并发错误。在这种情况下，我们必须抛出一个新的 `OptimisticConcurrencyException` 异常。

注意 ➡ 如果你声明一个只有一个参数并用 `UpdateMethod` 修饰的更新方法，你不会收到编译器错误，但该方法不会被调用。

firstPress: LINQ to ADO.NET

你可能想知道为什么缺少对角色标识符更改的检查；这是因为这类检查由更改跟踪服务自动完成。因此，如果在清单 2-18 的代码片段中，在检索到角色行之后尝试修改主键标识符的值，则在调用 `SubmitChanges()` 时会抛出异常。

清单 2-18. 调用存储过程更新角色，而不是使用 LINQ to SQL 生成的更新语句

```
PeopleDataContext people = new PeopleDataContext();
people.Log = Console.Out;
Role r = people.Roles.Single(role => role.ID == 1);
r.RoleDescription = "By Update stored procedure";
people.SubmitChanges();
```

要使用存储过程删除行，我们需要在继承自 `DataContext` 的类中添加一个新方法，并用 `DeleteMethod` 属性修饰：

```
[DeleteMethod]
public void DeleteRole(Role r)
{
    this.ExecuteCommand("exec uspDeleteRole @id={0}", r.ID);
}
```

这样，清单 2-19 中的代码将调用存储过程从数据库中删除每个角色。

清单 2-19. 使用存储过程而非自动生成的 Delete 语句删除所有具有特定描述的角色

```
PeopleDataContext people = new PeopleDataContext();
people.Log = Console.Out;
var query = people.Roles.Where(role => role.RoleDescription == "By SP")
                        .Select(role => role);
foreach (Role r in query)
    people.Roles.Remove(r);
people.SubmitChanges();
```

firstPress: LINQ to ADO.NET 99

LINQ to SQL 没有提供用于修饰返回行的存储过程的属性。但是，通过使用带有 `/sprocs` 选项的 `SQLMetal`，我们可以生成包含与存储过程同名方法的实体类。根据存储过程的语法，生成的代码可能返回单个值或对象集合。

最简单的情况是使用 `COUNT` 运算符计算标量操作的存储过程：

```
create procedure uspCountPerson
as
declare @count int
set @count = (select count(ID) from person)
return @count
```

使用 `/sprocs` 选项执行 `SQLMetal` 应用程序时，生成的代码将包含以下方法：

```
[StoredProcedure(Name="uspCountPerson")]
public int UspCountPerson()
{
    StoredProcedureResult result = this.ExecuteStoredProcedure(((MethodInfo)(MethodInfo.GetCurrentMethod())));
    return result.ReturnValue.Value;
}
```

该方法将用 `StoredProcedure` 属性修饰，其中指定了存储过程名称。方法名称与存储过程名称类似或相同。`SQLMetal` 将通过分析存储过程使用的 SQL 语句来推断方法的返回类型。因此，存在一些 `SQLMetal` 工具无法处理的情况。如果存储过程使用临时表或动态 SQL（通过调用系统存储过程 `sp_executesql`），该工具将无法推断结果的类型。

因此，它将无法定义具有有效返回类型的相关方法。这类存储过程不能与 LINQ to SQL 一起使用。最后，生成的方法体包含对 `DataContext` 类提供的 `ExecuteStoredProcedure` 方法的调用。该方法有两个参数：指示当前方法的 `MethodInfo` 对象（用于通过反射发现存储过程名称）和需要传递给存储过程的参数集合。清单 2-20 使用此方法来调用相关的存储过程。

firstPress: LINQ to ADO.NET

清单 2-20. 使用与存储过程关联的方法检索数据库中的 Person 行数

```
PeopleDataContext people = new PeopleDataContext();
Console.WriteLine("Person count = {0}", people.UspCountPerson());
```

如果我们有一个选择一组行的存储过程，可以使用相同的技术来生成一个方法，调用该存储过程并返回一个对象集合：

```
create procedure uspGetRoleDescription
    @description varchar(50)
as
SELECT
    ID, RoleDescription
FROM Role
WHERE
    RoleDescription LIKE @description
```

示例中的存储过程返回一组角色描述与提供的参数相似的角色行。由于所选列已在 `Role` 类中指定，我们可以定义一个调用此存储过程并返回 `Role` 对象集合的方法。

```
[StoredProcedure(Name="uspGetRoleDescription")]
public StoredProcedureResult<Role> UspGetRoleDescription([Parameter(DBType="VarChar(50)")] string description)
{
    return this.ExecuteStoredProcedure<Role>(
        ((MethodInfo)(MethodInfo.GetCurrentMethod())),
        description);
}
```

当存储过程接受参数时，我们必须使用 `Parameter` 属性修饰每个相关的方法参数，并在其中指定数据库数据类型。
```

