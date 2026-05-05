# 430

第 15 章 ■ 了解 LINQ

加粗的代码表示同时存在于两个列表中的客户。但假设列表如下所示：

```
List<Customer> customers1 =
    new List<Customer>() {
        new Customer {
            Identifier = "Person 1",
            Points = 0
        },
        new Customer {
            Identifier = "Person 2",
            Points = 10
        }
    };

List<Customer> customers2 =
    new List<Customer>() {
        new Customer {
            Identifier = "Person 3",
            Points = 20
        },
        new Customer {
            Identifier = "Person 2",
            Points = 20
        }
    };
```

现在，尽管 Person 2 同时存在于两个列表中，但 Points 的值并不相同，这就引出了一个问题：“`Equals()` 和 `GetHashCode()` 是否应该返回对象不相同的状态？”答案取决于你的应用程序。如果你的代码认为两个具有相同 Identifier 但不同 Points 的客户代表同一个人，那么 `Equals()` 和 `GetHashCode()` 就不能考虑 Points 的值。你需要考虑这一点，因为如果你要调用 `Distinct()` 方法，并且考虑了 Points 属性的值，那么同一个人的两个实例都会存在。

要获取所有不重复客户的列表，你可以使用 `Union()`，如下所示：`var uniqueCustomers = customers1.Union(customers2);`

变量 `uniqueCustomers` 所代表的列表中将包含两个列表中的三个客户。

## 在其他上下文中使用 LINQ

到目前为止，本章中的所有示例都涉及 LINQ 和对象的使用。然而，LINQ 不仅仅是一种对象搜索技术。它也可以用于 XML 和关系数据库。将 LINQ 与这些其他数据源一起使用没有问题，因为查询方式是相同的。

问题在于如何让查询首先能够工作。

请参考图 15-1，该图展示了 LINQ 的架构。

第 15 章 ■ 了解 LINQ

**431**

**图 15-1.** *LINQ 架构（基于 MSDN Magazine 中的图片，* *http://msdn.microsoft.com/msdnmag/issues/07/06/csharp30/default.aspx）*

如图 15-1 所示，所有 .NET 编程语言都可以访问 LINQ 库。LINQ 库操作的数据来自所谓的 LINQ 支持的数据源。你之前看到的示例使用的是 LINQ to Objects 数据源。

然而，也有可能使用支持 LINQ 的 ADO.NET 连接。好消息是你可以将 LINQ 用于关系数据库。坏消息是关系数据库的 ADO.NET 驱动程序必须支持特殊的 LINQ 特性。在撰写本文时，只有 Microsoft SQL Server 驱动程序支持 LINQ。目前，Microsoft Access、MySQL 和其他关系数据库的驱动程序不支持 LINQ。

考虑以下 LINQ 查询：

```
NorthwindDataContext northwind = new NorthwindDataContext();
var products = from p in northwind.Products
               where p.OrderDetails.Count == 0 && p.UnitPrice > 100
               select p;
```

注意 `from` 语句中加粗的代码。数据源是一个引用关系数据库 Products 表的对象。如果数据库驱动程序针对 LINQ 进行了优化，它将理解 LINQ 查询并像优化 SQL 语句一样对其进行优化。

如果你的数据库驱动程序不支持 LINQ，那么你就会遇到问题：理论上，你需要从表中下载所有数据，然后执行 LINQ 查询。这会浪费资源，因此不推荐这样做。

> **注意** 有关使用关系数据库的 LINQ 示例，请参阅 James Huddleston 和 Vidya Vrat Agarwal 合著的 *Beginning C# 2008 Databases*（Apress，2007 年）。

**432**

第 15 章 ■ 了解 LINQ

假设我们想对 XML 文档执行 LINQ。请考虑以下 XML LINQ 代码（来自 http://www.hookedonlinq.com/LINQtoXML5MinuteOverview.ashx）：

```
XDocument loaded = XDocument.Load(@"C:\contacts.xml");

// 查询数据并输出联系人子集
var q = from c in loaded.Descendants("contact")
        where (int)c.Attribute("contactId") < 4
        select (string)c.Element("firstName") + " " +
               (string)c.Element("lastName");
```

请注意，我们使用了与之前示例相同的 LINQ 语法，但由 LINQ 操作的数据源不同。请记住，当你使用 LINQ 操作数据时，你操作的是可能指向 XML 文件、关系数据库或普通数据对象的对象。

## 需要记住的重点

在本章中，你学习了 LINQ 的基础知识以及如何编写查询。以下是需要记住的关键点：

- LINQ 是一个 API，它位于其他技术（如 C# 对象、关系数据库和 XML 文档）之上。
- 只有当底层数据源技术针对 LINQ 进行了优化时，LINQ 才能有效工作。否则，你必须加载单个记录集，然后操作该记录集。
- 无论数据源是什么，用于查询和编写 LINQ 的技术都是相同的。
- 当你操作 LINQ 对象时，与各种数据源关联的方法和属性是不同的。
- LINQ 不仅仅是一种语法，而是一系列与数据集关联的扩展方法。这些方法允许更复杂的数据流水线和信息处理。

## 供你练习的内容

这里有两个练习，可以帮助你应用本章学到的知识：

1.  本章中介绍的查找频率的解决方案是从文本到文本计算统计信息。你能想到另一种只需要对接口结构进行最小更改的方法吗？提示：将对象解析为对象的方式借用了另一个应用程序的代码。那个其他应用程序能否以某种方式被利用？

2.  在查找两个数字的频率时，你看到了一个 LINQ 查询嵌入另一个 LINQ 查询。请重写代码，以生成单个、成对和三元组所有组合的频率。

---

第 16 章

■ ■ ■

