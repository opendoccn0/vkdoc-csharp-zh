# 第 1 章 数据驱动编程介绍

数据驱动开发侧重于将应用程序结构存储在数据库中，并从数据结构本身派生应用程序功能，尽管很少有应用程序是完全数据驱动的。

实验室信息管理系统（LIMS）就是这样一种类型的应用程序。LIMS 系统的用户需要为他们在实验室研究过程中所需的各种数据元素创建定义。实际上，它是`Visual Studio IDE`的缩小版。您必须动态生成数据表，并在表单上拖放控件。每个数据元素可能都需要用`C#`或`VB.NET`源代码编写的数据验证，并在运行时编译以检查数据，并向执行数据输入的用户提供反馈。

通常，您永远不需要以如此广泛的方式使用数据驱动编程。这些技术更常见的用途是在现成的应用程序中，这些应用程序为您提供了一定程度的定制化，而软件发布者无法预见。例如，一个会计系统可能有一个用于输入发票的数据输入表单。假设用户的业务模型要求每张发票都与一辆特定的送货卡车相关联，但没有可用的送货卡车字段。使用数据驱动编程技术，您可以允许用户定义一个文本框（或组合框）来输入和存储卡车编号，将其定位在应收账款屏幕上，并建立验证输入数据的规则。然后，每当显示应收账款表单时，它将包含一个准备进行数据输入的送货卡车字段。

也许数据驱动编程最常见的用途是在运行时根据用户所做的选择实例化用户控件。例如，屏幕上可能出现两个复选框。选中第一个复选框会显示下面的一组控件，而选中第二个复选框则会显示完全不同的另一组。诚然，您可以通过创建分组框或面板作为在设计时创建的适当控件的容器来实现这一点。在这种情况下，分组框会根据需要显示和隐藏。在许多场景中，这已经足够了，因为控件集合属于一组或另一组。然而，假设要显示的控件形成了太多排列，无法将所有可能性都放在分组框中。那么，控件的动态实例化就变得有意义了，并且实现起来要简单得多。

报表条件屏幕是数据驱动技术的主要候选对象。它们在几乎每个应用程序中也是必需的。我见过一些应用程序有超过 30 个不同的报表，并且创建了同等数量的条件表单来支持它们。这是不必要的。通过将条件定义存储在数据源中，您可以将报表 ID 传递给一个条件表单，该表单会动态创建并填充所需的控件。然后，一个表单就可以支持应用程序中的每个报表。

您将通过了解数据库元数据以及如何利用它来开始对数据驱动编程的研究。然后，您将研究代码生成，既通过编写自己的代码生成实用程序，也通过使用像`CodeSmith`这样的工具。您还将探索`.NET`提供的代码生成命名空间，即`CodeDOM`，以学习如何创建生成语言无关代码的模板。

## 数据库元数据

为了动态生成许多数据驱动的应用程序，您需要从 RDBMS 中检索数据定义。如果您的应用程序是表驱动的——也就是说，如果它为给定的表生成输出——您可以通过从数据库的元数据表中检索表和列信息来实现这一点。

鉴于`SQL Server`和`Oracle`是市场上最流行的数据库，本节将详细研究这些 RDBMS。这旨在说明这些技术是与 RDBMS 无关的，并且在`SQL Server`之外使用它们并不困难。

### SQL Server

`SQL Server`将其元数据存储在一系列系统表中，这些表可以相互连接以检索有关表和列的信息。在您深入探讨之前，请注意，您可以从`INFORMATION_SCHEMA`视图中获得相同的信息，这提供了一种更简单的访问方法。

诸如`sys.tables`和`sys.columns`之类的系统表会返回其名称所暗示的数据。但是，您可能需要`JOIN`它们才能获得您想要的结果。假设您想要一个给定表中每个列的表名、列名和数据类型的列表。您可以通过在`sys`表之间创建`JOIN`来获得此信息，如下所示：

```sql
SELECT SCHEMA_NAME(t.schema_id) AS SchemaName, t.name AS TableName,
c.name AS ColumnName, y.name as type, c.max_length
FROM sys.columns c
LEFT OUTER JOIN sys.tables t ON c.object_id = t.object_id
LEFT OUTER JOIN sys.types y ON c.system_type_id = y.system_type_id
WHERE t.type = 'U'
ORDER BY TableName, c.column_id
```

此 SQL 产生如图 1-1 所示的输出。

**图 1-1.** `SQL Server`表和列元数据

因为`INFORMATION_SCHEMA`视图已经为您执行了这些`JOIN`，所以您可以像这样获得相同的信息：

```sql
SELECT TABLE_SCHEMA AS SchemaName, TABLE_NAME AS TableName,
COLUMN_NAME AS ColumnName, DATA_TYPE as type,
CHARACTER_MAXIMUM_LENGTH AS max_length
FROM INFORMATION_SCHEMA.COLUMNS
ORDER BY TABLE_NAME, ORDINAL_POSITION
```

此 SQL 语句生成的输出如图 1-2 所示。

图 1-2. 来自 `INFORMATION_SCHEMA` 视图的 SQL Server 表和列元数据 如您所见，利用 `INFORMATION_SCHEMA` 视图要容易得多。然而，它有一个缺点：`INFORMATION_SCHEMA` 仅显示字符串数据类型的最大长度值，其他值显示为 `NULL`。这不应成为负担，因为其他数据类型的长度由其数据类型决定且无法更改。

## 处理表连接

如果您需要为多个表之间的 `JOIN` 结果生成输出，请创建一个用于保存 `JOIN` 结果结构的表结构，如下面这个来自 Northwind 的示例所示：

```sql
SELECT TOP 0 o.OrderID, o.OrderDate, c.CompanyName, e.LastName, e.FirstName INTO MyStructure
FROM Orders o
LEFT OUTER JOIN Customers c ON o.CustomerID = c.CustomerID
LEFT OUTER JOIN Employees e ON o.EmployeeID = e.EmployeeID
WHERE e.EmployeeID = 5
```

然后，您可以从 `MyStructure` 表生成代码，并在完成后将其 `DROP` 掉。

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 5](img/index-18_1.png)

![Image 6](img/index-18_2.png)