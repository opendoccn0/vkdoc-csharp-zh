# ADO.NET 类

现在是时候熟悉在数据库访问中发挥重要作用的公共类了。本节将为你提供这些类的基本介绍，以便你可以执行常见的数据访问任务。请注意，在以下部分中，当我指定`Connection`时，它是`SqlConnection`和`OleDbConnection`类的简写。同样的约定也适用于其他类。

## Connection（`SqlConnection` 和 `OleDbConnection`）

顾名思义，`Connection`类表示与数据库的连接。为了执行任何数据库操作，你需要与该数据库建立打开的连接。要建立与（例如）SQL Server 数据库的连接，你需要指定连接字符串，然后调用`SqlConnection`对象的`Open()`方法。请注意，在完成对`Connection`对象的操作后，你应该使用`Close()`方法显式关闭它。否则，该对象将保持与数据库的活动连接。

## Command（`SqlCommand` 和 `OleDbCommand`）

ADO.NET `Command`对象用于执行 SQL 查询和存储过程。你可以使用`CommandText`属性指定 SQL 查询或存储过程名称。你还可以使用`CommandType`属性指定命令的类型（SQL 语句或存储过程）。如果你的查询有参数，可以将它们添加到`Parameters`集合中。在执行命令之前，你应该将其`Connection`属性设置为一个打开的连接对象。`Command`对象只能以`DataReader`的形式返回只读且只进的结果集。

## Parameter（`SqlParameter` 和 `OleDbParameter`）

通常，你的查询和存储过程是参数化的。使用参数允许你将外部值传递给查询，并且还可以避免 SQL 注入攻击的风险。参数在性能方面也更好，因为它们避免了频繁解析查询。`Parameter`类表示查询或存储过程的参数。

## DataReader（`SqlDataReader` 和 `OleDbDataReader`）

正如我所提到的，`Command`对象只能返回只读且只进的游标。该游标由一个名为`DataReader`的对象表示，它是一个消防水带游标，提供了一种遍历结果的优化方式。

> **注意**：只读且只进的游标通常被称为消防水带游标。它们是从服务器向客户端传输数据的最有效方式之一。

要遍历结果，你可以使用其`Read()`方法，该方法将记录指针前进到下一行。

请注意，`DataReader`没有某些较旧数据访问模型曾经拥有的`MoveXxxx()`风格的方法。这有助于避免在`Do...While`循环中忘记调用`MoveNext()`的常见编程错误。此外，请注意，对于`DataReader`，一次只有一行保留在内存中，因此与传统的动态游标相比，`DataReader`可以显著提高应用程序的性能和内存占用。

## DataAdapter（`SqlDataAdapter` 和 `OleDbDataAdapter`）



在关于断开连接的数据访问的部分中，您了解到 ADO.NET 通过 `DataSet` 类提供了一种处理断开连接数据的方式。`DataSet` 需要从数据源中驻留的数据进行填充。类似地，在您完成数据修改后，需要将数据更新回底层数据源，而 `DataAdapter` 类正是为此设计的。请注意，`DataSet` 类对于任何类型的数据提供程序（SQL Server 或 OLEDB）都是相同的，但 `DataAdapter` 有独立的实现（`SqlDataAdapter` 和 `OleDbDataAdapter`）。这是因为，与完全不了解底层数据源的 `DataSet` 不同，`DataAdapter` 需要与底层数据源进行通信。

## DataSet

`DataSet` 对象是 ADO.NET 断开连接架构的核心。`DataSet` 在某种程度上类似于 ADO 的 `Recordset` 对象，但与 `Recordset` 不同，`DataSet` 始终以断开连接的方式工作。此外，`DataSet` 可以包含多组数据。

`DataSet` 在网络上被表示为 XML 文档，这使其成为将数据从一个组件层传递到另一个组件层的绝佳选择。它还可以用于集成异构系统。

`DataSet` 可以被视为数据库的内存表示。正如数据库由一个或多个表组成一样，`DataSet` 由一个或多个 `DataTable` 对象组成。每个 `DataTable` 是一组 `DataRow` 对象。就像数据库一样，`DataTable` 对象可以具有关系和约束。此外，它们不一定总是从数据库填充，也可以以编程方式创建和填充。

## XML 与连接数据访问

在前面的部分中，您了解到 `SqlCommand` 对象用于针对数据库执行 SQL 命令和存储过程。要执行 `SELECT` 查询并将结果作为 XML 数据检索，您需要使用 `SqlCommand` 对象的 `ExecuteXmlReader()` 方法。此方法执行 `SELECT` 查询或存储过程，并以 `XmlReader` 对象的形式返回结果。然后，您可以像在第 3 章中学到的那样，导航并访问 `XmlReader` 中的值。

### 使用 `ExecuteXmlReader()` 方法

当您使用 `SqlCommand` 的 `ExecuteXmlReader()` 方法时，`SELECT` 查询必须在其指定了 `FOR XML` 子句。您将在第 11 章中详细了解 `FOR XML` 子句。目前，只需知道该子句确保返回结果集的 XML 表示形式，并且它必须存在即可。

为了了解 `ExecuteXmlReader()` 的工作原理，您将开发一个如图 7-1 所示的应用程序。

![A160895_2_En_7_Fig1_HTML.jpg](img/A160895_2_En_7_Fig1_HTML.jpg)

**图 7-1.** 用于以 XML 格式检索 SQL Server 数据的应用程序

如您所见，该应用程序包含一个用于输入 `SELECT` 查询的文本框。Execute 按钮允许您执行查询。查询返回的 XML 结果将显示在浏览器窗口中。

在编写 Execute 按钮的 `Click` 事件处理程序代码之前，请确保包含如清单 7-1 所示的命名空间。

```
using System.Data;
using System.Data.SqlClient;
using System.Xml;
using System.IO;
using System.Diagnostics;
```

**清单 7-1.** 导入相关命名空间

Execute 按钮的 `Click` 事件处理程序包含如清单 7-2 所示的代码。

```
private void button1_Click(object sender, EventArgs e)
{
SqlConnection cnn = new SqlConnection(@"data source=.\sqlexpress;initial ➥
catalog=northwind;integrated security=true");
SqlCommand cmd = new SqlCommand();
cmd.Connection = cnn;
cmd.CommandType = CommandType.Text;
cmd.CommandText = $"{textBox1.Text} FOR XML AUTO";
cnn.Open();
XmlReader reader=cmd.ExecuteXmlReader();
StreamWriter writer= File.CreateText($"{Application.StartupPath}\\temp.xml");
writer.Write("");
while (reader.Read())
{
writer.Write(reader.ReadOuterXml());
}
writer.Write("");
writer.Close();
reader.Close();
cnn.Close();
Process.Start($"{Application.StartupPath}\\temp.xml");
}
```

**清单 7-2.** 使用 `ExecuteXmlReader()` 方法

该代码通过将数据库连接字符串传递给构造函数来创建 `SqlConnection` 类的实例。

> **注意**
> 在本章中，假设您的机器上已安装 SQL Server（Express 版本就足够了）。还假设您拥有 SQL Server 的 Northwind 示例数据库。您可以从 Microsoft 网站下载必要的脚本。此外，请确保根据您的设置更改数据库连接字符串。

然后，代码创建一个 `SqlCommand` 对象并设置三个重要属性：`Connection`、`CommandType` 和 `CommandText`。`Connection` 属性指定用于触发查询的 `SqlConnection` 实例。`CommandType` 属性是 `CommandType` 类型的枚举，指示正在执行的命令类型。在我们的示例中，它是一个普通的 SQL 语句，因此设置为 `CommandType.Text`。`CommandText` 属性指定要执行的 SQL 查询或存储过程的名称。在我们的示例中，查询是通过文本框提供的。在分配 `CommandText` 属性时，`FOR XML AUTO` 子句被附加到原始查询中。该子句指示结果作为一系列元素返回，其中元素名称与表名相同，属性名称与列名相同，属性值与列值相同。然后通过使用 `SqlConnection` 类的 `Open()` 方法建立连接。

该查询通过使用 `ExecuteXmlReader()` 方法针对数据库执行，该方法（如您所知）返回一个指向结果集的 `XmlReader` 实例。在我们的示例中，代码创建一个名为 `temp.xml` 的物理磁盘文件，通过使用其 `Read()` 方法迭代 `XmlReader`，并将 XML 数据写入该文件。请注意使用 `ReadOuterXml()` 方法来检索 XML 数据。另外，请注意 `ExecuteXmlReader()` 返回的 XML 数据是元素形式的，并且本身没有根节点，因此代码添加了一个 `<root>` 元素来包含所有返回的数据。

XML 数据写入完成后，通过使用各自类的 `Close()` 方法关闭 `StreamWriter`、`XmlReader` 和 `SqlConnection`。`Process` 类（位于 `System.Diagnostics` 命名空间中）在新的浏览器窗口中打开 `temp.xml` 文件。

如果您运行该应用程序并提供 `SELECT` 查询，您应该会看到如图 7-2 所示的输出。

![A160895_2_En_7_Fig2_HTML.jpg](img/A160895_2_En_7_Fig2_HTML.jpg)

**图 7-2.** 由 `ExecuteXmlReader()` 方法返回的 XML 数据

图 7-2 显示了以下查询的输出：

```
SELECT firstname, lastname FROM employees
```

如您所见，元素名称与表名相同，列显示为属性。

## XML 与断开连接数据访问

在上一节中，您学习了使用 ADO.NET 和 `XmlReader` 进行连接式工作的方法。然而，对于构建可扩展的应用程序，连接式数据访问有其自身的问题。在这种情况下，强烈推荐使用断开连接的数据访问。事实上，断开连接的数据访问是 ADO.NET 最重要的特性之一。



