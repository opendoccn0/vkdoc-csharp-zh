# 第 14 章：使用关系数据库

![图 68](img/index-404_1.png)

Visual C# Express 项目包含对 Microsoft SQL Server Compact Edition 提供的文件的引用。前面图 14-1 所示的图表表明，数据库服务器是使用客户端库访问的另一个进程。在大约 80%的情况下确实如此，但有一类数据库服务器是基于文件的。这类数据库用于更简单的单用户数据库应用程序。在我们的示例中，数据库是基于文件的。

从编程角度来看，没有任何变化，源代码甚至不需要知道数据库是文件还是服务器进程。

## 添加表

在 Visual C# Express 中，可以使用数据库资源管理器向数据库添加表。通过数据库资源管理器，可以修改数据库中所有可用的数据对象。

以下是添加表的一般步骤：

1.  在解决方案资源管理器中右键单击 `lottery.sdf` 文件，然后选择“打开”以打开数据库资源管理器。数据库资源管理器会显示有关数据库的信息，如图 14-7 所示。

**图 14-7.** *在数据库资源管理器中查看数据库结构*

2.  右键单击“表”节点，然后选择“创建表”以打开“新建表”对话框（如图 14-8 所示）。

3.  输入表的名称。然后指定列名和类型。还可以指定每个列的其他详细信息，例如其长度以及是否必须唯一。

表的每一列都必须有名称和类型。就像 C# 有类型一样，数据库也有类型。令人沮丧的是，数据库类型与 C# 类型相似但不完全相同。更令人沮丧的是，并非所有数据库都具有相同的类型。幸运的是，如果使用 Visual Studio 工具，向导会将特定的数据库类型映射到 C# 类型。

对于此示例，我们将添加三个表：`draws`、`persons` 和 `winners`。以下各节描述了这些表的列和类型。我们将使用 Microsoft SQL Server 数据类型。

![图 69](img/index-405_1.png)

**图 14-8.** *创建新表*

> **提示** Microsoft Visual Studio 文档对各种数据类型及其精度提供了极好的参考。请参阅 Microsoft SQL Server 联机丛书文档中的“数据类型”部分 (http://msdn2.microsoft.com/en-us/library/ms130214.aspx)。

### `draws` 表

`draws` 表包含所有已开出的彩票号码。表 14-1 显示了此表的列名和类型。

`draw_date` 列保存开奖日期。声明的类型是 `datetime`，类似于 .NET 中的 `datetime` 类型。但是，如第 3 章所述，在映射类型时需要小心。

其余列代表中奖号码，包括特别号码。与 C# 一样，SQL Server 包含各种数字类型。`draws` 表中的数字列声明为 `int` 类型。

> **注意** .NET 中不存在 SQL Server `numeric` 类型。此类型的行为类似于 .NET 中的 `decimal` 类型，但精度除外。使用 `numeric`，可以指定小数点前后的位数。

**表 14-1.** *draws 表列*

| 名称            | 类型       |
|-----------------|------------|
| draw_date       | datetime   |
| first_number    | int        |
| second_number   | int        |
| third_number    | int        |
| fourth_number   | int        |
| fifth_number    | int        |
| sixth_number    | int        |
| bonus           | int        |

### `persons` 表

`persons` 表列出了所有中奖的人。表 14-2 显示了 `persons` 表的列名和类型。

**表 14-2.** *persons 表列*

| 名称       | 类型             |
|------------|------------------|
| id         | uniqueidentifier |
| first_name | nvarchar(100)    |
| last_name  | nvarchar(100)    |

`persons` 表是一个人员集合，包含他们的名字、姓氏、地址等。关系数据库中的挑战在于能够唯一标识用户。可以将其视为尝试定义唯一的哈希码。大多数数据库使用的解决方案是数字。当有数百万条记录时，数字可能不足以作为唯一标识符。在这种情况下，可以使用 SQL Server `uniqueidentifier` 类型，就像我们对 `persons` 表的 `id` 列所做的那样。

`first_name` 和 `last_name` 列的类型都是 `nvarchar(100)`。数据库中的字符串行为类似于数字类型，因为字符串有长度限制。在示例中，我们使用 `nvarchar` 类型表示最大长度为 100 个字符的可变长度字符串。相比之下，指定 `char(100)` 将得到一个长度为 100 个字符的字符串，无论包含字母的字节数是多少。如果 `char` 列中的条目少于指定的字符数，则默认情况下，`char` 字符串的其余部分将填充空格字符。

### `winners` 表

`winners` 表将中奖人员与其彩票开奖匹配。表 14-3 显示了 `winners` 表的列名和类型。

![图 70](img/index-407_1.png)

**表 14-3.** *winners 表列*

| 名称      | 类型             |
|-----------|------------------|
| id        | uniqueidentifier |
| draw_date | datetime         |

这两列都是被引用表的类型。其思想是将 `winners` 表与 `persons` 表和 `draws` 表结合使用，以创建显示谁中了哪个彩票开奖及其号码的列表。

创建完这三个表后，数据库资源管理器将类似于图 14-9。

**图 14-9.** *添加表后的修改后的数据库结构*

现在我们有了一个包含一些表的数据库，让我们看看如何使用 ADO.NET 直接访问该数据库。

## 使用 ADO.NET 访问数据库

使用 ADO.NET 直接访问数据库涉及使用 ADO.NET 接口。第一步是定义连接。建立连接后，可以操作数据库中的表——添加、删除和更新表中的记录。

现在，我们将继续使用上一节中创建的示例彩票数据库，并使用 SQL Server Compact Edition ADO.NET 驱动程序。我们将编写代码来添加、选择和删除记录。

> **注意** 编写 ADO.NET 代码可能很容易，也可能很繁琐，因为并非所有 ADO.NET 驱动程序的构建方式都相同。在本节中，重点将放在 ADO.NET 的基本要素上，而不是 SQL Server Compact Edition 的特性。如果您将专门为 SQL Server Compact Edition 编写代码，请查看 http://arcanecode.wordpress.com/tag/sql-server-compact-edition/。

### 连接到数据库

我们将使用以下代码定义数据库连接，该代码说明了一种通用方法（添加到 `DatabaseConsoleEx` 应用程序中）：

```
IDbConnection connection =
    new SqlCeConnection(
        DatabaseConsoleEx.Properties.Settings.Default.lotteryConnectionString);
```

`connection` 变量是数据库客户端的一个实例。可以将其视为拿起电话并听到拨号音。连接需要用户名、密码以及要连接的数据库名称。该信息存储在 `lotteryConnectionString` 中，该字符串是在 Visual C# Express 中配置数据源时定义的（图 14-3）。

一旦有了连接实例，就可以创建实时连接，这类似于拨打一个电话号码并听到电话铃声。以下是打开连接的代码：

```
connection.Open();
```

现在可以处理数据库中的表了。

### 添加表数据

我们创建的 `draws` 数据库表是空的。现在我们将添加一些内容。要使用 SQL 向数据库添加数据，请使用 SQL `INSERT` 命令。

```
IDbCommand cmd =
```



```csharp
new SqlCeCommand(@"INSERT INTO draws (draw_date, first_number, second_number, third_number, fourth_number, " +
@"fifth_number, sixth_number, bonus)
VALUES (?, ?, ?, ?, ?, ?, ?, ?)");
cmd.Connection = connection;

IDbDataParameter paramDate = new SqlCeParameter();
paramDate.ParameterName = "@pDrawDate";
paramDate.DbType = System.Data.DbType.DateTime;
paramDate.Size = 8;
paramDate.SourceColumn = "draw_date";
paramDate.Value = DateTime.Now;
cmd.Parameters.Add(paramDate);

IDbDataParameter param = new SqlCeParameter();
param.ParameterName = "@pFirstNumber";
param.DbType = System.Data.DbType.Int32;
param.Size = 4;
param.SourceColumn = "first_number";
param.Value = 1;
cmd.Parameters.Add(param);

// ... (其他字段的类似参数定义)

param = new SqlCeParameter();
param.ParameterName = "@pBonus";
param.DbType = System.Data.DbType.Int32;
param.Size = 4;
param.SourceColumn = "bonus";
param.Value = 1;
cmd.Parameters.Add(param);

cmd.ExecuteNonQuery();
connection.Close();
```

要执行命令，我们需要实例化一个 `IDbCommand` 实例，其构造函数参数是我们想要执行的 SQL 语句。这个 SQL 语句有点特别，因为它包含几个问号，这些问号是 SQL 参数的占位符。SQL 参数的定义方式通常取决于 ADO.NET 的具体实现，但一种普遍接受的方法是使用问号。通过 `cmd.Connection` 属性将命令与数据库连接关联起来。

每个参数，无论使用何种数据库驱动程序，其类型都是 `IDbDataParameter` 或 `IDataParameter`。与 `IDbDataParameter` 关联的类型是 `SqlCeParameter`，它是 SQL Server Compact Edition 特有的。如果你使用其他数据库，实现 `IDataParameter` 或 `IDbDataParameter` 接口的类型会有所不同，但依然会实现相同的接口。

`IDbDataParameter` 的属性如下：

- `ParameterName`：指定参数的名称，并且必须以 at 符号（`@`）开头。
- `DbType`：指定参数的类型。
- `Size`：指定参数的大小。
- `SourceColumn`：指定参数将存储在哪个列中。由于 `INSERT` 语句没有命名参数，此属性将用于确定值的放置位置。
- `Value`：指定将存储在表中的值。

> **注意** 作为一般规则，应坚持使用和操作标准的 ADO.NET 接口，而不是特定于 ADO.NET 驱动程序的类型。

该示例展示了当你想要显式定义每个参数的属性时应编写的代码。我们使用这种方法是为了让你了解参数在转换并存储到表中时发生了什么。一种更简洁的写法如下：

```csharp
IDbConnection connection = new SqlCeConnection(
    DatabaseConsoleEx.Properties.Settings.Default.lotteryConnectionString);
connection.Open();

IDbCommand cmd = new SqlCeCommand(
    @"INSERT INTO draws (draw_date, first_number,
    second_number, third_number, fourth_number, " +
    @"fifth_number, sixth_number, bonus) VALUES (@draw_date,
    @first_number, @second_number, @third_number," +
    @"@fourth_number,@fifth_number,@sixth_number,@bonus)");
cmd.Connection = connection;

cmd.Parameters.Add(new SqlCeParameter("@pDrawDate", DateTime.Now));
cmd.Parameters.Add(new SqlCeParameter("@pFirstNumber", 1));
cmd.Parameters.Add(new SqlCeParameter("@pSecondNumber", 1));
cmd.Parameters.Add(new SqlCeParameter("@pThirdNumber", 1));
cmd.Parameters.Add(new SqlCeParameter("@pFourthNumber", 1));
cmd.Parameters.Add(new SqlCeParameter("@pFifthNumber", 1));
cmd.Parameters.Add(new SqlCeParameter("@pSixthNumber", 1));
cmd.Parameters.Add(new SqlCeParameter("@pBonus", 1));
```

在定义好参数并为每个参数赋值后，就可以执行 SQL 查询了。对于 SQL `INSERT` 语句，不会返回任何数据，因为你是将数据从应用程序发送到数据库。因此，你需要执行不期望返回任何数据的方法，即 `ExecuteNonQuery()`，如下所示：

```csharp
int retval = cmd.ExecuteNonQuery();
Console.WriteLine("retval (" + retval + ")");
```

## 从表中查询数据

当表中有了数据后，你希望能够检索数据。为此，需要使用 `SELECT` 语句。以下是查看 `draws` 表中数据的代码：

```csharp
IDbConnection connection =
    new SqlCeConnection(
        DatabaseConsoleEx.Properties.Settings.Default.lotteryConnectionString);
connection.Open();

IDbCommand cmd = new SqlCeCommand(@"SELECT * FROM draws");
cmd.Connection = connection;

IDataReader reader = cmd.ExecuteReader();
while (reader.Read()) {
    Console.WriteLine("(" + reader.GetDateTime(0) + ") " +
        reader.GetInt32(1) + "");
}
reader.Close();
connection.Close();
```

要查询数据，步骤是打开连接、创建命令并执行命令。在示例中，`SELECT` 语句没有任何参数。`SELECT *` 表示选择所有列。或者，我们可以定义标识符来选择特定的列。

当我们使用 `SELECT` 语句时，服务器会返回数据。为了读取返回的数据，我们调用 `ExecuteReader()` 方法。这与我们插入数据时使用的 `ExecuteNonQuery()` 方法不同，主要区别在于 `ExecuteReader()` 返回一个 `IDataReader` 实例。`IDataReader` 是一个用于迭代单个记录的接口，这让我们有机会检索记录的各个字段。

要访问字段，请使用适当的 `GetNNN()` 方法，并传入字段的索引。知道使用哪个索引有点令人困惑。相应字段的索引与列在表中的位置有关。例如，以下代码从一个至少包含四列的结果集中检索第四列：

```csharp
reader.GetDouble(3)
```

## 从数据库中删除数据

当然，用户需要能够从表中删除数据。从表中删除数据的 SQL 语句是 `DELETE`。以下示例从 `draws` 表中删除一个特定的彩票开奖条目：

```csharp
IDbCommand cmd = null;
cmd = new SqlCeCommand (
    @"DELETE FROM draws WHERE draw_date=? ",
    connection);

IDbDataParameter paramDate = new SqlCeParameter();
paramDate.ParameterName = "@pDrawDate";
paramDate.DbType = System.Data.DbType.DateTime;
paramDate.Size = 8;
paramDate.SourceColumn = "draw_date";
paramDate.Value = DateTime.Now;
cmd.Parameters.Add(paramDate);

cmd.ExecuteNonQuery();
connection.Close();
```

与 `INSERT` 语句的情况一样，我们在 `DELETE` 语句中使用 `ExecuteNonQuery()`，它不会返回任何结果。

## 关闭数据库连接

处理完 SQL 语句后，我们应该关闭连接，以表明我们已经完成了对数据库的使用。方法如下：

```csharp
connection.Close();
```

## ADO.NET 使用总结

回顾本节中展示的所有代码，你可能会注意到关于直接使用 ADO.NET 的以下几点：

- 存在通用的接口，由特定的库实现。
- `IDbConnection` 和 `IDbCommand` 接口由所有 ADO.NET 驱动程序实现。



• `SqlCeConnection`、`SqlCeCommand` 和 `SqlCeParameter` 是数据库驱动程序中的特定类。

• ADO.NET 并不要求你使用预定义的工厂。你可以访问默认工厂，但该工厂是可选的。你可能希望编写自己的工厂。程序员会调整 ADO.NET 的初始化代码以适应其设置，因此希望获得完全控制权。但一旦代码初始化完成，开发者希望保持通用性并使用接口。

• 数据库代码涉及打开连接；定义 SQL 命令，例如 `INSERT`、`SELECT` 等；分配 SQL 参数；执行 SQL 命令；然后关闭连接。

**注意** 有关 SQL 的更多详细信息，请参阅维基百科的 SQL 条目 (http://en.wikipedia.org/wiki/SQL) 和 W3School 的 SQL 教程 (http://www.w3schools.com/sql/default.asp)。这些资料对 SQL 基础知识提供了很好的解释。MSDN 文档也相当不错。

接下来，让我们看看另一个用于处理数据库应用程序的 Visual Studio 工具。

## 使用数据集设计器

数据集设计器是 Visual Studio 提供的一个辅助应用程序，用于帮助你编写数据库应用程序。MSDN 提供了关于如何创建客户端数据应用程序的详细教程 (http://msdn2.microsoft.com/en-us/library/h0y4a0f6(VS.80).aspx)。该教程描述了如何点击选项和使用向导，但并未解释一些底层细节。

在这里，我们将使用数据集设计器来设置彩票数据库表之间的关系，并查看自动生成的用于创建这些关系的代码。

![图 71](img/index-413_1.png)

![图 72](img/index-413_2.png)

**402**

第 14 章 ■ 使用关系数据库

## 构建表之间的关系

使用数据集设计器的第一步是将数据库资源管理器中的表转换为数据集设计器可以使用的格式。为此，请在解决方案资源管理器中双击扩展名为 `.xsd` 的文件——在我们的示例中是 `lotteryDataSet.xsd`。`.xsd` 文件是 XML 架构定义文件，它将数据库的数据集转换为 XML 文件。

`lotteryDataSet.xsd` 文件包含多个子文件，你可以打开并检查这些文件。

这些文件是数据集设计器所使用的集合的一部分。你唯一可以修改的文件是 `lotteryDataSet.cs`。其他文件由数据集设计器管理。

我们想要在这三个表之间构建关系。关系很重要，因为它们允许你维护数据库的一致性。例如，假设向 `winners` 表中添加一个获奖者，但对应的彩票开奖日期并不存在。通过使用关系，你可以强制执行一致性检查，确保在添加该日期的获奖者之前，该开奖日期必须已存在于数据库中。我们将定义两个关系：`winners` 与 `draws` 的关系，以及 `winners` 与 `persons` 的关系。

请记住，`winners` 表是 `persons` 表和 `draws` 表之间的交叉引用表。

请按照以下步骤定义关系：

**1.** 在解决方案资源管理器中双击 `lotteryDataSet.xsd`。你将看到一条类似于图 14-10 所示的消息，表明数据集设计器中没有数据。

**图 14-10.** *数据集设计器没有要显示的数据。*

**2.** 将我们之前创建的三个表从数据库资源管理器拖放到数据集设计器的界面上，如图 14-11 所示。这将自动为这三个表添加默认支持。

**图 14-11.** *包含三个表的数据集设计器*

![图 73](img/index-414_1.png)

第 14 章 ■ 使用关系数据库

**403**

**3.** 要构建关系，请右键单击数据生成器界面，然后选择“添加” ➤ “关系”。

此时将出现“关系”对话框。此对话框允许你通过特定字段关联两个表。

**4.** 如图 14-12 所示，将 `winners` 指定为父表，将 `persons` 指定为子表。

键列是 `id`。单击“确定”创建关系。



**图 14-12.** *创建 winners 和 persons 关系* `winners` 和 `draws` 关系的创建方式与 `winners` 和 `persons` 关系相同，只是链接的列是 `draw_date`，如图 14-13 所示。

创建完这两个关系后，数据集设计器界面应如图 14-14 所示。

图 14-14 展示了一个包含关系的、结构良好的数据库结构。该结构对数据集设计器非常重要，因为它定义了生成的代码将如何呈现。请仔细观察图 14-14，注意每个表表示在底部都显示了 `Fill,GetData()`。`Fill()` 和 `GetData()` 方法用于从数据库中检索数据，并将其转换为 C# 可以处理的数据。

如果你点击文本 `Fill()` 或 `GetData()`，数据集设计器将显示它们的属性，类似于图 14-15。

![Image 74](img/index-415_1.png)

![Image 75](img/index-415_2.png)

**404**

第 14 章 ■ 使用关系数据库

**图 14-13.** *创建 winners 和 draws 关系* **图 14-14.** *包含所有表和关系的数据集设计器界面* 这些属性显示了 SQL `INSERT` 和 `SELECT` 命令的确切语法。请记住，这两个语句用于向数据库表中添加和选择数据。这表明数据集设计器代码与 ADO.NET 代码并无不同。

![Image 76](img/index-416_1.png)

第 14 章 ■ 使用关系数据库

**405**

**图 14-15.** *数据集设计器表结构的属性* 现在考虑以下由数据集设计器生成的代码，用于将 `draws` 表的列绑定到生成的数据结构：

```
private void InitAdapter() {
    this._adapter = new global::System.Data.SqlServerCe.SqlCeDataAdapter();
    global::System.Data.Common.DataTableMapping tableMapping =
        new global::System.Data.Common.DataTableMapping();
    tableMapping.SourceTable = "Table";
    tableMapping.DataSetTable = "draws";
    tableMapping.ColumnMappings.Add("draw_date", "draw_date");
    tableMapping.ColumnMappings.Add("first_number", "first_number");
    tableMapping.ColumnMappings.Add("second_number", "second_number");
    tableMapping.ColumnMappings.Add("third_number", "third_number");
    tableMapping.ColumnMappings.Add("fourth_number", "fourth_number");
    tableMapping.ColumnMappings.Add("fifth_number", "fifth_number");
    tableMapping.ColumnMappings.Add("sixth_number", "sixth_number");
    tableMapping.ColumnMappings.Add("bonus", "bonus");
    this._adapter.TableMappings.Add(tableMapping);

    this._adapter.InsertCommand =
        new global::System.Data.SqlServerCe.SqlCeCommand();
    this._adapter.InsertCommand.Connection = this.Connection;
    this._adapter.InsertCommand.CommandText =
        "INSERT INTO [draws] ([draw_date], [first_number], [second_number], " +
        "[third_number]" +
        ", [fourth_number], [fifth_number], [sixth_number], [bonus]) VALUES " +
        "(@p1, @p2, @p" +
        "3, @p4, @p5, @p6, @p7, @p8)";
    this._adapter.InsertCommand.CommandType =
        global::System.Data.CommandType.Text;

    global::System.Data.SqlServerCe.SqlCeParameter param =
        new global::System.Data.SqlServerCe.SqlCeParameter();
```

**406**

第 14 章 ■ 使用关系数据库

```
    param.ParameterName = "@p1";
    param.DbType = global::System.Data.DbType.DateTime;
    param.IsNullable = true;
    param.SourceColumn = "draw_date";
    this._adapter.InsertCommand.Parameters.Add(param);
    param = new global::System.Data.SqlServerCe.SqlCeParameter();
    param.ParameterName = "@p2";
    param.DbType = global::System.Data.DbType.Int32;
    param.IsNullable = true;
    param.SourceColumn = "first_number";
    this._adapter.InsertCommand.Parameters.Add(param);
    param = new global::System.Data.SqlServerCe.SqlCeParameter();
    param.ParameterName = "@p3";
    param.DbType = global::System.Data.DbType.Int32;
    param.IsNullable = true;
    param.SourceColumn = "second_number";
```

加粗的代码显示了生成的代码与 ADO.NET 部分中用于插入数据的代码变体有多么接近。生成的代码比之前的代码更明确、更冗长，但这并不重要，因为我们不应该编辑生成的代码。

相反，我们应该使用数据集设计器。

> **注意** 数据集设计器使得无需在 C# 和数据库之间提供绑定，并提供了用户界面与数据库之间的简单绑定。数据集设计器生成与你手动编写的相同的 ADO 代码。通过提供一个可以拖放等操作的 GUI，数据集设计器只是让编写这些代码变得更加简单。

## 使用生成的代码

你会发现使用数据集设计器生成的代码很容易，只要你知道发生了什么。数据集设计器生成两大块代码：表适配器和数据集。表适配器代码直接与表交互。如果你想添加、选择或删除项目，请使用表适配器。当你选择数据时，数据将填充到数据集中。

以下代码将一条记录插入到 `draws` 表中（在 `DatabaseConsoleEx` 应用程序中）：

```
DatabaseConsoleEx.lotteryDataSetTableAdapters.drawsTableAdapter table =
    new DatabaseConsoleEx.lotteryDataSetTableAdapters.drawsTableAdapter();
table.Insert(DateTime.Now, 2, 2, 2, 2, 2, 2, 2);
```

这段代码是简单的两行代码。它实例化了 `drawsTableAdapter`，然后调用 `Insert()` 方法来添加一条记录。连接到数据库、执行命令和分配参数都是自动完成的。

第 14 章 ■ 使用关系数据库

**407**

> **注意** 生成的代码既是福也是祸。生成的代码隐藏了复杂性，让你更简单地完成工作。但正如你在代码片段中看到的，幕后发生了很多事情，如果你不了解 ADO.NET，当出现问题时你将不知道该怎么办。例如，何时建立与数据库的连接？要知道这一点，唯一的方法是查看生成的源代码并跟踪 ADO.NET 调用。与数据库的连接是在你第一次调用某个 SQL 方法（例如 `Insert()`）时建立的，而不是在适配器初始化时。

要检索和遍历表中的数据，请使用以下代码：

```
DatabaseConsoleEx.lotteryDataSet dataset =
    new DatabaseConsoleEx.lotteryDataSet();

DatabaseConsoleEx.lotteryDataSetTableAdapters.drawsTableAdapter table =
    new DatabaseConsoleEx.lotteryDataSetTableAdapters.drawsTableAdapter();
int count = table.Fill(dataset.draws);

Console.WriteLine("Record count is (" + dataset.draws.Count +
    ")(" + count + ")");

foreach (DatabaseConsoleEx.lotteryDataSet.drawsRow row in dataset.draws) {
    Console.WriteLine("Date (" + row.draw_date +
        ") (" + row.first_number + ")");
}
```

`table` 变量被初始化为一个连接到 `draws` 表的适配器。`dataset` 变量是 `draws` 表的一个空集合。

要填充该集合，需要调用 `table.Fill()` 方法，目标位置是 `dataset.draws` 数据成员。调用 `Fill()` 后，会返回读取的记录数并赋值给 `count`。

要遍历各个行，我们使用一个 `foreach` 循环，它引用了 `drawsRow` 类型，并且 `drawsRow` 的每个实例都有代表 `draw_date`、`first_number` 和其他列的数据成员。对各个行的遍历类似于对集合的遍历。

ADO.NET 示例使用了 `while` 循环，并且要求我们知道哪个列与哪个 `SELECT` 字段相关联。

## 需要记住的重点

在本章中，你学习了 ADO.NET 和数据集设计器的基础知识。以下是需要记住的要点：

- 使用关系数据库和像 C# 这样的编程语言时，真正的问题是集合操作与单个对象操作之间的不匹配。



• 要访问关系数据库，你可以使用`ADO.NET`。每个关系数据库都有自己的`ADO.NET`数据库驱动程序。如果你使用的特定数据库没有`ADO.NET`驱动程序，访问该关系数据库就会变得更加困难。

• `Dataset Designer`代码基于`ADO.NET`，因此如果你理解`ADO.NET`，你就能理解`Dataset Designer`的工作原理以及如何对其进行优化。

• 当你使用`ADO.NET`时，步骤通常是：连接到数据库、创建命令、填充参数、执行命令、检索数据（如有必要）、关闭命令以及关闭连接。

• `SQL`是一种用于操作关系数据库表的语言。在学习如何使用`ADO.NET`的基础上，你还需要学习`SQL`。

**一些你可以尝试的任务**

以下是两个练习，你可以通过它们来应用本章所学的内容：

1.  彩票应用程序的基础是根据数据库、表和数据来定义的。编写一个控制台应用程序，使用彩票文件填充`draws`表。编写一个控制台应用程序，将`draws`表的内容转储为彩票文件。

2.  创建一个控制台应用程序，该应用程序接受中奖者和开奖日期作为命令行参数。你的控制台应用程序必须处理重复项，并填充`persons`和`winners`表。

## 第十五章 学习 LINQ

在上一章中，你学习了如何使用传统的`ADO.NET`技术访问数据库。当你发出`ADO.NET`请求时，你是在进行`SQL`调用，并使用`SQL`组织结果集数据。

语言集成查询（`LINQ`）是一种技术，它允许你以一致的方式组织结果，无论数据的底层来源是什么。但为什么要使用另一种技术来查询信息呢？答案与`XML`有关。

`XML`技术使用结构化的分层方法来组织信息。你在第十二章中看到了一个`XML`的例子。`XML`以优雅且易于理解的方式解决了许多问题。`XML`提出的解决方案之一是能够使用`XPath`引用`XML`结构中的信息，这是一种使用一组过滤器引用对象结构的方法。使用`XPath`，你可以找到任何元素，并且过滤器可以包含依赖元素的存在，这在其他技术中是不容易实现的。简而言之，`XPath`和`XML`是用于查找信息的非常强大的技术。

你可以将`XML`和`XPath`视为`LINQ`的灵感来源。`LINQ`与`XPath`的不同之处在于，`LINQ`可用于查询`C#`对象、`XML`文档和关系数据库。将`LINQ`视为一种用于搜索信息层次结构的通用机制。本章的重点是解释`LINQ`的机制，并演示如何编写查询以及使用与`LINQ`库关联的方法。

**查找中奖号码的频率**

我们在前几章中一直在使用的彩票应用程序收集有关彩票开奖的信息，以预测下一组中奖彩票号码。其想法是寻找模式。再次强调，现实情况是彩票开奖是随机的，因此即使你能识别出模式，也不意味着你能预测中奖号码。然而，这个问题有趣之处在于，你可以使用`LINQ`来对数据进行切片和切块。`LINQ`允许你将数据保留为对象，并执行类似`SQL`和`XPath`的操作，正如你将在本章中看到的那样。

在第十章中，你看到了一个流式架构，其中控制台应用程序读取文本数据并输出文本数据。你还看到了文本到二进制和二进制到文本转换的例子。本章中的应用程序（在`FrequencyProcessor`项目中）将读取文本、处理数据，然后生成文本。因此，我们需要使用文本到文本的接口，该接口在第十章中定义如下：

```
public interface IProcessor {
    string Process(string input);
}
```

输入是一个文本流，看起来像这样：

```
2006.03.11 3 7 15 28 30 38 44
2006.03.15 10 18 30 34 41 43 5
2006.03.18 3 11 12 16 20 40 9
2006.03.22 2 3 7 13 42 43 41
2006.03.25 3 10 36 40 43 44 35
2006.03.29 3 4 8 16 34 39 45
```

如果我们想找出各个数字的频率，我们可以解析每个单独的数字，然后像数组一样递增该数字的计数，如下所示：

```
string[] splitUpText = lineOfText.Split(new char[] { ' ' });
frequency[int.Parse(splitUpText[0])]++;
frequency[int.Parse(splitUpText[1])]++;
...
```

分割后的文本行包含文本形式的各个数字，然后将其转换为数字并用作频率的索引。这个解决方案快速且有效，但它有一个大问题：它不可扩展。该解决方案只解决了一个问题——而且仅仅是一个问题。

例如，假设我们想要找出其他统计信息，比如哪些数字组合出现得最频繁。使用之前的解决方案，这将需要重新解析文本流。这是一个昂贵且繁琐的解决方案。更好的解决方案是将流转换为一系列可以处理的对象。

然而，当前的问题是计算各个数字的频率。那么，如果解决单个问题的方案有效，为什么还要付出额外的努力呢？编写好的代码意味着使用特定但通用的方法解决问题。你想要编写特定的代码，以避免将来陷入细节的泥潭，同时你也想编写通用的代码，以便任何未来的更改都不需要你完全重写现有的应用程序。

知道何时编写特定代码以及何时编写通用代码实际上是一个经验问题——唯一的学习方法就是编写代码。

**扩展彩票预测系统**

在第十章中，`IProcessor`接口是很好的第一步，因为它解决了当前的问题。问题是将每一行文本转换为另一行文本。然而，在本章的示例中，这个接口还不够好。我们需要添加另外两个方法：`Initialize()`和`Finalize()`。

原因如下：我们想要找出已开奖彩票中各个数字的频率。原始接口方法`IProcessor.Process()`用于处理单行文本，而频率只能在所有开奖数据处理完毕后才能计算出来。因此，我们添加了`Finalize()`，它在所有文本行被读取后调用。常见的编码规范表明，如果你有一个`Finalize()`方法，你应该有一个`Initialize()`方法，该方法在处理文本行之前被调用。

像这样的额外需求不会构成问题，实际上相当常见。但你希望在添加额外需求的同时不破坏现有的功能。毕竟，如果某些代码可以工作，你不想仅仅为了支持额外的需求而破坏它。因此，你不应该像这样将方法添加到`IProcessor`接口中：

```
public interface IProcessor {
    string Initialize();
    string Finalize();
    string Process(string input);
}
```

这段代码是不可取的，因为我们破坏了现有的功能。任何实现`IProcessor`的类现在都必须实现`Initialize()`和`Finalize()`方法，即使这些类不需要这些方法。

因此，在添加需求时，你不应该更改现有的接口。相反，你应该创建新的接口，然后继承现有的接口，如下所示：

```
public interface IExtendedProcessor : IProcessor {
    string Initialize();
    string Finalize();
}
```



新接口`IExtendedProcessor`新增了`Initialize()`和`Finalize()`方法，同时也继承了`Process()`方法。旧功能仍然只有一个方法，而新功能可以自由选择实现任一接口。

添加新接口和新方法并不意味着一切都能直接运行。回顾第 10 章的源代码，你会发现`IProcessor`接口被`Bootstrap`类使用。因此，如果我们希望`IExtendedProcessor`接口被识别，就必须更新`Bootstrap`。更新`Bootstrap`是可以的，因为这并不意味着必须更新`IProcessor`的实现（至少，`Bootstrap`不应要求更新`IProcessor`的实现）。

`Bootstrap`的原始简化实现如下：

```
public static class Bootstrap {
    public static void DisplayHelp() {
        Console.WriteLine("You need help? Right now?");
    }

    public static void Process(string[] args, IProcessor processor) {
        TextReader reader = null;
        TextWriter writer = null;
        if (args.Length == 0) {
            reader = Console.In;
            writer = Console.Out;
        }
        // Removed for clarity
        writer.Write(processor.Process(reader.ReadToEnd()));
#if DEBUG_OUTPUT
        Console.WriteLine("Argument count(" + args.Length + ")");
        foreach(string argument in args) {
            Console.WriteLine("Argument (" + argument + ")");
        }
#endif
    }
}
```

在原始实现中，我们调用`Process()`方法来读取输入并写入输出流。由于`Initialize()`和`Finalize()`应在字符串处理前后调用，因此每个方法最合理的位置是在`processor.Process()`方法之前和之后，如下所示：

```
public static class Bootstrap {
    public static void DisplayHelp() {
        Console.WriteLine("You need help? Right now?");
    }

    public static void Process(string[] args, IProcessor processor) {
        TextReader reader = null;
        TextWriter writer = null;
        if (args.Length == 0) {
            reader = Console.In;
            writer = Console.Out;
        }
        // Removed for clarity
        if (processor is IExtendedProcessor) {
            writer.Write(((IExtendedProcessor)processor).Initialize());
        }
        writer.Write(processor.Process(reader.ReadToEnd()));
        if (processor is IExtendedProcessor) {
            writer.Write(((IExtendedProcessor)processor).Finalize());
        }
#if DEBUG_OUTPUT
        Console.WriteLine("Argument count(" + args.Length + ")");
        foreach(string argument in args) {
            Console.WriteLine("Argument (" + argument + ")");
        }
#endif
    }
}
```

在该解决方案中，会测试处理器接口是否为`IExtendedProcessor`的实例。如果是，则可以调用`Initialize()`和`Finalize()`方法。

同时扩展接口以及扩展那些同时使用新旧接口的类，有助于支持向后兼容性。向后兼容性是一个重要概念，因为它意味着你可以逐步将新功能引入到正在运行的应用程序中，而不会破坏旧功能。

在不破坏现有功能的前提下保持向后兼容性有时会很困难，并且当添加新功能变得过于复杂时，就会达到一个临界点。

一旦达到这个阶段，你需要通过以下方式打破向后兼容性：

```
public interface IExtendedProcessor {
    string Initialize();
    string Finalize();
    string Process(string input);
}

[Obsolete("IProcessor is obsolete, plus used IExtendedProcessor ", true)]
public interface IProcessor {
    string Process(string input);
}
```

该示例将打破向后兼容性，因为`Obsolete`属性与`IProcessor`接口关联。因此，当任何类或接口引用`IProcessor`接口时，都会导致编译器错误。`Obsolete`的第二个参数为`true`，这会强制产生编译器错误。如果省略该参数，则在引用该接口时，会生成编译器警告，而不是错误。



