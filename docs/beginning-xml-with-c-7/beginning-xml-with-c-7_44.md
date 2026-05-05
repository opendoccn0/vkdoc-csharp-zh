# 由于 SQL Server 是一款非常流行的数据库，因此学习其 XML 特性是值得的。此外，了解如何从基于 .NET Framework 构建的应用程序中使用这些特性也很有趣。在本章中，你将了解以下内容：

*   使用 SQL Server 的 `SELECT` 语句的 XML 扩展
*   使用 SQLXML 托管类
*   使用新的 `XML` 数据类型

但需要注意的是，全面考察 SQL Server 的所有 XML 特性超出了本书的范围。此处旨在让你熟悉 SQL Server 的 XML 功能。

> **注意**  
> 我使用 SQL Server 2012 Developer Edition 来开发本章的示例。许多示例也应该适用于该产品的早期版本（例如 SQL Server 2010），但我建议你安装最新版本以避免任何不匹配。你还需要安装 SQLXML 托管类。你可以从微软官方网站下载 SQLXML。

## 使用 SELECT 语句的 XML 扩展

在 SQL Server 中，你可以执行以 XML 格式返回结果的 `SELECT` 语句。在第 7 章中，你在使用 `SqlCommand` 类的 `ExecuteXmlReader()` 方法时已经体验过此功能。现在是时候详细研究这些扩展了。

### FOR XML 子句

要以 XML 格式获取 SQL Server 数据，你需要在 `SELECT` 语句中使用 `FOR XML` 子句。`FOR XML` 子句有四种模式，允许你以不同格式返回 XML 结果。`FOR XML` 子句的模式列于表 11-1 中。

**表 11-1.** FOR XML 子句的模式

| 模式 | 描述 |
| --- | --- |
| `AUTO` | 将 `SELECT` 查询的结果作为 XML 片段返回。默认情况下，它将数据作为 XML 元素返回。XML 元素的名称与表名相同，列值作为 XML 属性返回。你可以选择将所有列作为元素而不是属性返回。 |
| `RAW` | 将结果作为 `<row>` 元素返回。列值作为 XML 属性返回。 |
| `PATH` | 允许你使用简单的 XPath 语法定义返回的 XML 的嵌套结构。 |
| `EXPLICIT` | 在 `SELECT` 查询中显式定义返回结果的架构。 |

为了测试 `FOR XML` 子句的这些模式，你将针对 Northwind 数据库执行一些 `SELECT` 查询。要执行这些查询，你可以使用 SQL Server Management Studio 或 Visual Studio 的服务器资源管理器（如图 11-1 所示）。

![A160895_2_En_11_Fig1_HTML.jpg](img/A160895_2_En_11_Fig1_HTML.jpg)

**图 11-1.** 带有查询窗口的 Visual Studio 服务器资源管理器

### AUTO 模式

打开 SQL Server Management Studio 并发出清单 11-1 中所示的 `SELECT` 语句。

```
SELECT EMPLOYEEID,FIRSTNAME,LASTNAME FROM EMPLOYEES FOR XML AUTO

....
清单 11-1. 使用 FOR XML 子句的 AUTO 模式
```

清单 11-1 中的 `SELECT` 语句从 `Employees` 表中选择三列：`EmployeeID`、`FirstName` 和 `LastName`。清单 11-1 还显示了以 XML 格式返回的数据。请注意表名如何用于 XML 元素名称（`<EMPLOYEES>`），以及列名如何用于属性名称。

你是否注意到返回的 XML 中字符大小写的某些特点？它完全取决于 `SELECT` 语句中使用的表名和列名。例如，如果你以大写形式指定列名，则 XML 属性将是大写的。在应用程序中解析 XML 数据时，你可能需要记住这一点。默认情况下，`AUTO` 模式将所有列值作为 XML 属性返回。如果你愿意，可以将它们作为元素返回。这可以通过在 `AUTO` 模式下使用 `ELEMENTS` 子句来实现。清单 11-2 展示了 `ELEMENTS` 子句的工作原理。

```
SELECT EMPLOYEEID,FIRSTNAME,LASTNAME FROM EMPLOYEES FOR XML AUTO,ELEMENTS

Nancy
Davolio

....
清单 11-2. 使用 AUTO 模式的 ELEMENTS 子句
```

如你所见，我们在 `AUTO` 模式之后指定了 `ELEMENTS` 子句。请注意这次列值是如何作为元素返回的。元素的名称与列名相同。

> **注意**  
> 上述代码中由 `FOR XML` 子句返回的 XML 数据默认情况下格式不正确。它不包含根元素。但是，正如你稍后将看到的，你可以自己指定根元素。

### RAW 模式

`FOR XML` 子句的 `RAW` 模式将 XML 数据作为零个或多个 XML 元素返回。默认情况下，元素的名称是 `<row>`。你可以通过自己指定元素名称来更改此默认行为。列值作为 XML 属性返回。清单 11-3 展示了 `RAW` 模式的使用。

```
SELECT EmployeeID,FirstName,LastName FROM Employees FOR XML RAW

....
清单 11-3. 使用 FOR XML 子句的 RAW 模式
```

如你所见，`FOR XML` 子句后面跟着 `RAW` 模式。返回的 XML 包含带有保存列值的属性的 `<row>` 元素。如果你想更改默认元素名称，可以指定自己的元素名称，如清单 11-4 所示。

```
SELECT EmployeeID,FirstName,LastName FROM Employees FOR XML RAW ('Employee')

....
清单 11-4. 为 RAW 模式的输出分配自定义元素名称
```

如你所见，我们现在在括号中指定了 `Employee` 作为元素名称。此元素名称将赋予所有返回的行。

### 返回 XML 的架构

`FOR XML` 子句的 `XMLSCHEMA` 子句允许你返回正在返回的 XML 数据的 XSD 架构。你可以使用此架构在应用程序中进一步验证数据。清单 11-5 展示了如何使用 `XMLSCHEMA` 子句。

```
SELECT EmployeeID,FirstName,LastName FROM Employees FOR XML AUTO, XMLSCHEMA

....
清单 11-5. 返回 XML 架构
```

如你所见，`XMLSCHEMA` 子句随数据一起返回 XML 架构。

### PATH 模式

尽管 `AUTO` 和 `RAW` 模式以 XML 格式返回数据，但你对返回数据的嵌套和命名约定的控制非常有限。另一方面，`PATH` 模式允许你使用简单的 XPath 语法指定嵌套结构以及元素和属性名称。假设你想以清单 11-6 所示的格式从 `Employees` 表中检索记录。

```
Nancy
Davolio

清单 11-6. 自定义嵌套和命名
```

每条记录都应作为 `<Employee>` 元素返回。`EmployeeID` 列值应作为 `<Employee>` 元素的 `ID` 属性返回。应该有一个名为 `<Name>` 的元素，其中包含两个子元素：`<FirstName>` 和 `<LastName>`。`<FirstName>` 和 `<LastName>` 元素应分别包含来自 `FirstName` 和 `LastName` 列的数据。要以这种格式检索 XML 数据，你可以使用 `PATH` 模式，如清单 11-7 所示。



```sql
SELECT EmployeeID "@ID",FirstName "Name/FirstName",LastName "Name/LastName"
FROM Employees FOR XML PATH ('Employee')
```
**清单 11-7.** 使用 `FOR XML` 子句的 `PATH` 模式

如你所见，`SELECT` 查询现在在列名之外指定了额外的信息片段。我们希望将 `EmployeeID` 列的值作为 `ID` 属性返回，因此查询在 `EmployeeID` 列后添加了 `@ID`。类似地，`FirstName` 和 `LastName` 列后面跟着所需的嵌套和元素名称，即分别是 `Name/FirstName` 和 `Name/LastName`。生成的元素名称在 `PATH` 模式后的括号中指定。请注意 XPath 语法（`@`、`/`）是如何用于指定属性和元素嵌套的。

## `EXPLICIT` 模式

`EXPLICIT` 模式可能是 `FOR XML` 子句中最令人困惑的模式。一方面，它增加了 `SELECT` 语句的复杂性，但另一方面，它对最终输出提供了更精细的控制。

> **注意**  
> 我讨论 `EXPLICIT` 模式仅是为了让你了解它如何呈现 XML 输出。本书绝不试图教授除基础知识之外的 `EXPLICIT` 模式。如果你想详细了解 `EXPLICIT` 模式，可以考虑阅读官方产品文档。

假设你想返回如清单 11-8 所示的 XML 内容。

```xml
<Employee EmpID="1">
  <FirstName>Nancy</FirstName>
  <LastName>Davolio</LastName>
</Employee>
```
**清单 11-8.** 使用 `EXPLICIT` 模式自定义 XML 输出

你可以在此标记中识别出两个层级。层级 1 由 `<Employee>` 元素组成，层级 2 由 `<FirstName>` 和 `<LastName>` 元素组成。`EmployeeID` 列作为 `<Employee>` 元素的 `EmpID` 属性输出，因此属于层级 1。

当使用 `EXPLICIT` 模式生成此 XML 输出时，我们需要编写两个 `SELECT` 查询：

*   第一个查询将概述所涉及各列的结构、嵌套和元素名称。
*   第二个查询将实际获取数据。这两个查询的结果将通过 `UNION` 子句合并。

让我们来看第一个 `SELECT` 查询（见清单 11-9）。

```sql
SELECT
1 AS Tag,
NULL AS Parent,
EmployeeID AS [Employee!1!EmpID],
FirstName AS [Employee!1!FirstName!element],
LastName AS [Employee!1!LastName!element]
FROM Employees
```
**清单 11-9.** 定义 XML 输出的结构

该查询选择了五列：`1`、`NULL`、`EmployeeID`、`FirstName` 和 `LastName`。最后三列显而易见，但 `1` 和 `NULL` 是什么？`Tag` 和 `Parent` 列是结果表中的隐式列，由 SQL Server 内部创建：

*   `Tag` 列指定当前元素的嵌套层级。`Tag` 值为 `1` 表示此查询正在为 XML 输出的层级 1 定义结构。
*   `Parent` 列指定当前标签的父层级。`Parent` 值为 `NULL` 表示这是顶层元素。

`Parent` 列之后指定的每一列都包含在方括号内的元数据规范。多个元数据片段用感叹号（`!`）分隔：

*   第一部分指示当前元素或属性的父元素名称。
*   第二部分指示元素的标签编号。
*   第三部分指示当前元素或属性的名称。
*   如果你只指定这三个部分，列值将作为属性输出。要指定它应作为元素输出，你必须指定第四部分。第四部分是一个预定义的关键字，称为 `element`。

在我们的示例中，顶层元素是 `<Employee>`。此顶层元素名称由 `SELECT` 列表中的第一个实际列（在我们的例子中是 `EmployeeID`）决定。顶层元素名称取自 `EmployeeID` 列后指定的第一个元数据信息片段。我们希望将 `EmployeeID` 列的值作为名为 `EmpID` 的属性输出。因此，`EmpID` 属性的父层级是标签 1。最后，第三个元数据信息片段指定属性名称为 `EmpID`。

`FirstName` 和 `LastName` 列的元数据指定它们的父元素是层级 1 元素，并且它们将分别作为 `<FirstName>` 和 `<LastName>` 元素输出。

第二个 `SELECT` 查询如清单 11-10 所示。

```sql
SELECT
1,
NULL,
EmployeeID,
FirstName,
LastName
FROM Employees
ORDER BY
[Employee!1!EmpID],
[Employee!1!FirstName!element],
[Employee!1!LastName!element]
FOR XML EXPLICIT
```
**清单 11-10.** 为前一个查询中定义的结构获取数据

该查询为标签 1 选择数据，并选择 `EmployeeID`、`FirstName` 和 `LastName` 列。`ORDER BY` 子句指示元素在最终 XML 中出现的顺序。最后，查询添加了一个 `FOR XML EXPLICIT` 子句。

现在你已经理解了这两个查询，可以使用 `UNION ALL` 子句，如清单 11-11 所示。

```sql
SELECT
1 AS Tag,
NULL AS Parent,
EmployeeID AS [Employee!1!EmpID],
FirstName AS [Employee!1!FirstName!element],
LastName AS [Employee!1!LastName!element]
FROM Employees
UNION All
SELECT
1,NULL,
EmployeeID,
FirstName,
LastName
FROM Employees
ORDER BY [Employee!1!EmpID],
[Employee!1!FirstName!element],
[Employee!1!LastName!element]
FOR XML EXPLICIT
```
**清单 11-11.** 使用 `UNION ALL` 子句

`UNION ALL` 子句合并了这两个查询的结果，你将得到清单 11-8 中所示的 XML 输出。让我们更进一步，假设你想检索清单 11-12 所示格式的 XML。

```xml
<Employee empid="1">
  <Name>
    <FName>Nancy</FName>
    <LName>Davolio</LName>
  </Name>
</Employee>
```
**清单 11-12.** 具有更深嵌套的 XML 输出

XML 输出多了一个嵌套层级。`<FName>` 和 `<LName>` 元素包含在 `<Name>` 元素中，而 `<Name>` 元素又包含在 `<Employee>` 元素中。`EmployeeID` 列作为 `empid` 属性输出。生成此输出所需的 `SELECT` 查询如清单 11-13 所示。

```sql
SELECT
1 AS Tag,
NULL AS Parent,
EmployeeID AS [employee!1!empid],
FirstName AS [Name!2!FName!element],
LastName AS [Name!2!LName!element]
FROM Employees
UNION ALL
SELECT 2 AS Tag,
1 AS Parent,
EmployeeID,
FirstName,
LastName
FROM Employees
ORDER BY
[Employee!1!empid],
[Name!2!FName!element],
[Name!2!LName!element]
FOR XML EXPLICIT
```
**清单 11-13.** 用于生成清单 11-12 所示输出的 `SELECT` 查询

第一个 `SELECT` 语句定义了最终 XML 输出的结构。请注意，这次 `FirstName` 和 `LastName` 列将其父元素定义为 `<Name>`，并且标签层级为 2。它们还将 `FirstName` 和 `LastName` 列的元素名称分别定义为 `<FName>` 和 `<LName>`。第二个查询定义了标签 2。它通过 `Parent` 列指定标签 2 的父元素是标签 1。它像之前一样使用 `ORDER BY` 子句对结果集进行排序。如果你在 Management Studio 中运行此脚本，应该会看到清单 11-12 中所示的 XML 输出。

### 指定根元素名称

在前面所有的查询中，你获得了单个表行的 XML 标记，但没有为标记指定根元素。如果需要，你可以通过添加 `ROOT` 子句来指定根元素，如清单 11-14 所示。



```sql
SELECT EmployeeID,FirstName,LastName FROM Employees FOR XML AUTO, ROOT('MyRoot')
```

**清单 11-14.** 使用 `ROOT` 子句

如你所见，`ROOT` 子句被附加在查询的末尾，括号内是根元素的名称。返回的 XML 现在被包裹在这个根元素内部。

## 使用 `OPENXML`

如你所见，SQL Server 的 `FOR XML` 子句允许你以 XML 格式检索关系数据。然而，还有另一种方法可以实现这一点——`OPENXML` 函数，它允许你以关系方式读取 XML 数据。假设你有一段包含员工列表的 XML 标记，你的目标是将此列表导入到你的 `Employees` 表中。如果没有像 `OPENXML` 这样的工具，完成这项任务将会非常繁琐。你很快就会看到，`OPENXML` 函数让你的工作变得容易得多。清单 11-15 显示了包含员工列表的源 XML 标记。

```
清单 11-15. 源 XML 标记
```

如你所见，该标记的根元素是 `<Employees>`。此外，它还包含代表员工记录的 `<Employee>` 元素。`EmployeeID`、`FirstName` 和 `LastName` 作为 `<Employee>` 元素的属性出现。要使用 `OPENXML` 函数读取任何 XML 标记，你需要执行以下步骤：

1.  准备并加载 XML 文档以供处理。
2.  根据需要调用 `OPENXML` 函数。
3.  从内存中移除已加载的 XML 文档。

这三个步骤在清单 11-16 中进行了说明。

```
SET IDENTITY_INSERT Employees ON
DECLARE @hDoc INT
DECLARE @xml VARCHAR(1000)
SET @xml=
'
<Employees>
    <Employee EmployeeID="1" FirstName="Nancy" LastName="Davolio" />
    <Employee EmployeeID="2" FirstName="Andrew" LastName="Fuller" />
</Employees>
'
EXEC sp_xml_preparedocument @hDoc OUTPUT, @xml
INSERT INTO EMPLOYEES (EMPLOYEEID,FIRSTNAME,LASTNAME)
(
SELECT * FROM
OPENXML(@hDoc,'Employees/Employee',0)
WITH (EmployeeID int,FirstName varchar(50),LastName varchar(50))
)
EXEC sp_xml_removedocument @hDoc
```

**清单 11-16.** 使用 `OPENXML` 函数

清单 11-16 中的脚本声明了两个变量，名为 `hDoc` 和 `xml`。整型变量 `hDoc` 稍后用于存储已加载 XML 文档的句柄。`VARCHAR` 变量 `xml` 用于将清单 11-15 中显示的 XML 标记存储为字符串。`SET` 语句将 XML 标记赋值给 `xml` 变量。然后我们调用系统存储过程 `sp_xml_preparedocument`，它会解析并将提供的 XML 标记加载到内存中。它返回一个整型形式的已加载文档句柄。

接下来，这个句柄被收集到我们之前声明的 `hDoc` 变量中。然后执行一条 `INSERT` 语句，该语句使用了 `OPENXML` 函数。请仔细观察对 `OPENXML` 的调用。`OPENXML` 函数在 `SELECT` 语句中被当作一个表来使用。它接受三个参数：

**表 11-2.** XML 数据与关系行集之间的映射

| 标志值 | 描述 |
| --- | --- |
| `0` | 指定 XML 元素的属性为关系行集提供列值。这是默认值。 |
| `1` | 指定 XML 元素的属性为关系行集提供列值。当与标志值 `2` 结合使用时，属性被作为列值选取，然后元素值被分配给剩余的列。 |
| `2` | 指定源 XML 的元素为关系行集提供列值。 |
| `8` | 此标志可以与 `1` 或 `2` 结合使用，并指示已使用的数据不应复制到溢出属性 `@mp:xmltext`。 |

*   第一个参数是使用 `sp_xml_preparedocument` 加载的 XML 数据的句柄。
*   第二个参数是一个 XPath 模式，指向将被视为一行的 XML 数据节点。在我们的示例中，这个基本路径是 `Employees/Employee`。
*   第三个参数是一个标志，指示 XML 数据与关系行集之间的映射。第三个参数可以取表 11-2 中所示的值。

此外，`OPENXML` 的 `WITH` 子句指定了结果行集的结构。该结构可以指定为列名及其数据类型的逗号分隔列表。在我们的示例中，我们有三个列：`EmployeeID`、`FirstName` 和 `LastName`。请注意，这些列名与源 XML 标记中的属性名称相同。

因此，从 `SELECT` 语句和 `OPENXML` 返回的行集被提供给 `INSERT` 语句。然后 `INSERT` 语句将数据添加到 `Employees` 表中。在我们的示例中，它将添加两行。

`INSERT` 操作完成后，通过使用另一个系统存储过程 `sp_xml_removedocument` 将 XML 文档从内存中移除。该过程接受之前使用 `sp_xml_preparedocument` 加载的 XML 文档的句柄，并清理该文档消耗的内存。调用 `sp_xml_removedocument` 非常重要，因为如果不这样做，可能会浪费应用程序的宝贵内存。

> **注意：** 对 `OPENXML` 子句的详细讨论超出了本书的范围。这里的目标是让你对 SQL Server 的 XML 功能有一个基本的了解。

## 使用 SQLXML 功能

SQLXML 为你提供了一组托管类，你可以在 .NET 应用程序中使用它们来查询 SQL Server 数据库，并以 XML 格式读取返回的结果。你还可以以特殊的 XML 格式从客户端应用程序发送更新，SQL Server 可以更新数据库。

> **注意：** 在继续本章剩余示例之前，请确保已下载并安装 SQLXML 4.0 SP1。

### SQLXML 托管类

SQLXML 为你提供了一组托管类，可用于对数据库执行查询并以 XML 形式返回结果。SQLXML 提供的这些类物理上位于一个名为 `Microsoft.Data.SqlXml` 的程序集中。SQLXML 公开的三个核心类列在表 11-3 中。

**表 11-3.** SQLXML 托管类

| 类名 | 描述 |
| --- | --- |
| `SqlXmlCommand` | 允许你对数据库执行查询和非查询操作。该类公开了诸如 `ExecuteNonQuery()`、`ExecuteStream()` 和 `ExecuteXmlReader()` 等方法。该类类似于 ADO.NET 的 `SqlCommand` 类。 |
| `SqlXmlParameter` | 表示使用 `SqlXmlCommand` 类执行的查询的参数。该类类似于 ADO.NET 的 `SqlParameter` 类。 |
| `SqlXmlAdapter` | 用于与 ADO.NET 的 `DataSet` 类交互。该类类似于 ADO.NET 的 `SqlDataAdapter` 类。 |

上述所有类都可以使用 SQL Server OLEDB (SQLOLEDB) 提供程序或 SQL Native Client 与底层数据库进行通信。在接下来的几节中，你将学习如何在 .NET 应用程序中使用 SQLXML 类。

### 执行 `SELECT` 查询

让我们从开发一个允许你对 SQL Server 数据库执行 `SELECT` 查询的应用程序开始。应用程序用户界面如图 11-2 所示。

![A160895_2_En_11_Fig2_HTML.jpg](img/A160895_2_En_11_Fig2_HTML.jpg)

**图 11-2.** 通过 `SqlXmlCommand` 执行 `SELECT` 查询的应用程序

该应用程序包含一个用于输入 `SELECT` 查询的文本框。请注意，这些 `SELECT` 查询必须使用你之前学过的 `FOR XML` 子句的某种模式。“执行”按钮执行查询并在 Web 浏览器控件中显示结果。“执行”按钮的 `Click` 事件处理程序如清单 11-17 所示。



```csharp
private void button1_Click(object sender, EventArgs e)
{
string strConn =
@"Provider=SQLOLEDB;server=.\sqlexpress;database=northwind;integrated ➥
security=SSPI";
SqlXmlCommand cmd = new SqlXmlCommand(strConn);
cmd.CommandText = textBox1.Text;
Stream stream= cmd.ExecuteStream();
StreamReader reader=new StreamReader(stream);
StreamWriter writer =
File.CreateText($"{Application.StartupPath}\\sqlxmlresults.xml");
writer.Write(reader.ReadToEnd());
writer.Close();
webBrowser1.Navigate($"{Application.StartupPath}\\sqlxmlresults.xml");
}
清单 11-17.
使用 SqlXmlCommand 类
```

**注意**

在运行上述代码之前，请确保更改数据库连接字符串以匹配你的开发环境。

该代码声明了一个字符串变量，用于存储数据库连接字符串。请注意连接字符串中的 `Provider` 参数，它指定了 SQLOLEDB 提供程序。然后，代码通过将连接字符串传递给其构造函数来创建 `SqlXmlCommand` 类的实例。`SqlXmlCommand` 的 `CommandText` 属性被设置为文本框中输入的 `SELECT` 查询，并通过调用 `SqlXmlCommand` 类的 `ExecuteStream()` 方法来执行该查询。

`ExecuteStream()` 方法执行你的查询并返回一个包含 XML 结果的 `Stream` 对象。然后可以进一步使用此 `Stream` 来读取数据。在上述代码中，`Stream` 被提供给 `StreamReader` 类。我们本可以逐字节读取 `Stream`，但 `StreamReader` 类使我们的工作变得简单。

`File` 类的 `CreateText()` 方法在指定位置创建一个新的 XML 文件，并返回一个指向该文件的 `StreamWriter`。从数据库返回的 XML 通过 `StreamReader` 类的 `ReadToEnd()` 方法读取，然后写入 XML 文件。最后，调用 Web 浏览器控件的 `Navigate()` 方法向用户显示 XML 文件。

还有一种替代方法可以完成相同的任务。请查看清单 11-18。

```csharp
private void button1_Click(object sender, EventArgs e)
{
string strConn =
@"Provider=SQLOLEDB;server=.\sqlexpress;database=northwind;integrated ➥
security=SSPI";
SqlXmlCommand cmd = new SqlXmlCommand(strConn);
cmd.CommandText = textBox1.Text;
StreamWriter writer =
File.CreateText($"{Application.StartupPath}\\sqlxmlresults.xml");
cmd.ExecuteToStream(writer.BaseStream);
writer.Close();
webBrowser1.Navigate($"{Application.StartupPath}\\sqlxmlresults.xml");
}
清单 11-18.
使用 ExecuteToStream() 方法
```

清单 11-18 中的代码看起来与清单 11-17 中的代码非常相似。不同之处在于，它调用了 `ExecuteToStream()` 方法而不是 `ExecuteStream()`，通过这种方式将 XML 输出发送到现有的 `Stream`。`StreamWriter` 类的 `BaseStream` 属性返回底层的 `Stream`，然后将其提供给 `ExecuteToStream()` 方法。

**注意**

你也可以使用 `SqlXmlCommand` 类的 `ExecuteXmlReader()` 方法。此方法与你将在第 7 章中学到的 `SqlCommand` 类的 `ExecuteXmlReader()` 方法相同。

## 执行参数化 SELECT 查询

你的 `SELECT` 查询包含一些参数是很常见的，执行参数化查询的技术与 ADO.NET 类似。但是，存在一些差异。首先，参数由 `SqlXmlParameter` 类表示。其次，`SqlXmlCommand` 类不像 `SqlCommand` 类那样具有 `Parameters` 集合，因此你需要调用 `SqlXmlCommand` 类的 `CreateParameter()` 方法来创建属于该命令的新参数。然后可以设置参数的值。为了说明 `SqlXmlParameter` 类的使用，我们将创建一个如图 11-3 所示的应用程序。

![A160895_2_En_11_Fig3_HTML.jpg](img/A160895_2_En_11_Fig3_HTML.jpg)

图 11-3. 用于执行参数化查询的应用程序

该应用程序允许你仅获取在文本框中指定了 `EmployeeID` 的单个员工的详细信息。返回的 XML 数据像之前一样显示在 Web 浏览器控件中。清单 11-19 显示了“执行”按钮的 `Click` 事件处理程序。

```csharp
private void button1_Click(object sender, EventArgs e)
{
string strConn =
@"Provider=SQLOLEDB;server=.\sqlexpress;database=northwind;integrated ➥
security=SSPI";
string sql = "SELECT employeeid,firstname,lastname FROM employees
WHERE employeeid=? FOR XML AUTO,ROOT('MyRoot')";
SqlXmlCommand cmd = new SqlXmlCommand(strConn);
cmd.CommandText = sql;
SqlXmlParameter param = cmd.CreateParameter();
param.Value = textBox1.Text;
StreamWriter writer =
File.CreateText($"{Application .StartupPath}\\sqlxmlresults.xml");
cmd.ExecuteToStream(writer.BaseStream);
writer.Close();
webBrowser1.Navigate($"{Application.StartupPath}\\sqlxmlresults.xml");
}
清单 11-19.
使用 SqlXmlParameter 类
```

仔细检查 `SELECT` 查询。它有一个 `WHERE` 子句，其中包含一个用问号（`?`）标记的参数。此外，在 `SqlXmlCommand` 类上调用了 `CreateParameter()` 方法。`CreateParameter()` 方法创建并返回一个新的 `SqlXmlParameter`。然后你可以设置此 `SqlXmlParameter` 类的 `Value` 属性。如果你的查询有多个参数，则需要为每个参数调用一次 `CreateParameter()` 方法。请注意，查询中参数的顺序与创建 `SqlXmlParameter` 对象的顺序必须相同。创建所需参数后，通过使用 `SqlXmlCommand` 的 `ExecuteToStream()` 方法将 XML 输出保存到 `FileStream`。

## 填充 DataSet

`DataSet` 是用于数据绑定和断开式处理的最常用对象之一。显然，SQLXML 对象模型必须提供某种机制来填充 `DataSet` 对象，而 `SqlXmlAdapter` 正好满足这一需求。它允许你填充 `DataSet`，并将对 `DataSet` 所做的更改反映回数据库。为了说明 `SqlXmlAdapter` 在填充 `DataSet` 中的使用，你需要创建一个如图 11-4 所示的应用程序。

![A160895_2_En_11_Fig4_HTML.jpg](img/A160895_2_En_11_Fig4_HTML.jpg)

图 11-4. 使用 SqlXmlAdapter 填充 DataSet 的应用程序

该应用程序包含一个 `DataGridView` 控件。当窗体加载时，`DataSet` 会填充 `Employees` 表中的所有记录，并将生成的 `DataSet` 绑定到 `DataGridView` 控件。执行此操作的 `Load` 事件处理程序如清单 11-20 所示。

```csharp
private void Form1_Load(object sender, EventArgs e)
{
string strConn =
@"Provider=SQLOLEDB;server=.\sqlexpress;database=northwind;integrated ➥
security=SSPI";
string sql = "SELECT employeeid,firstname,lastname FROM employees FOR XML AUTO";
SqlXmlCommand cmd = new SqlXmlCommand(strConn);
cmd.CommandText = sql;
DataSet ds = new DataSet();
SqlXmlAdapter da = new SqlXmlAdapter(cmd);
da.Fill(ds);
dataGridView1.DataSource = ds.Tables[0].DefaultView;
}
清单 11-20.
使用 SqlXmlAdapter 填充 DataSet
```

该代码像之前一样创建了一个 `SqlXmlCommand` 对象。然后，它创建了 `DataSet` 和 `SqlXmlAdapter` 类的新实例。`SqlXmlAdapter` 接受 `SqlXmlCommand` 对象作为参数，因此 `SELECT` 查询（或存储过程）被传递给它。然后通过传递一个 `DataSet` 对象作为参数来调用 `SqlXmlAdapter` 的 `Fill()` 方法。`Fill()` 方法使用查询返回的结果填充 `DataSet`。最后，将 `DataSet` 绑定到 `DataGridView` 控件。

## 使用 SqlXmlAdapter 更新 DataSet


好的，作为高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，对给定的英文文本进行翻译。


在前面的示例中，我们借助`SqlXmlAdapter`类简单地填充了一个`DataSet`。如果对`DataSet`数据进行了更改并希望将这些更改保存到数据库中，该怎么办？`SqlXmlAdapter`确实提供了`Update()`方法，用于将`DataSet`的任何更改更新到数据库。然而，你需要做的工作不止于此。在填充`DataSet`时，你需要为正在创建的`DataTable`指定 XSD 架构。此架构提供了`DataTable`列名与实际表列名之间的映射。在我们的示例中，我们从`Employee`表中检索了三列：`EmployeeID`、`FirstName`和`LastName`。此数据结构的架构如清单 11-21 所示。

```
Listing 11-21.
Schema—Employees.xsd—for Our Data
```

该架构定义了一个名为`<Employees>`的根元素，它有三个子元素：`<EmployeeID>`、`<FirstName>`和`<LastName>`。请注意，该架构将列定义为元素而非属性。要了解`SqlXmlAdapter`类的实际应用，你需要开发一个如图 11-5 所示的应用程序。

![A160895_2_En_11_Fig5_HTML.jpg](img/A160895_2_En_11_Fig5_HTML.jpg)

图 11-5. 用于演示`SqlXmlAdapter`的`Update()`方法的应用程序

该应用程序包含一个`DataGridView`控件，用于显示`Employees`表中的所有员工。你可以更改`DataGridView`中的数据，然后单击“更新”按钮将更改保存回数据库。使此应用程序正常工作的完整代码如清单 11-22 所示。

```
DataSet ds = new DataSet();
SqlXmlAdapter da;
SqlXmlCommand cmd;
string strConn =
@"Provider=SQLOLEDB;server=.\sqlexpress;database=northwind;integrated ➥
security=SSPI";
private void Form1_Load(object sender, EventArgs e)
{
cmd = new SqlXmlCommand(strConn);
cmd.RootTag = "ROOT";
cmd.CommandText = "Employees";
cmd.CommandType = SqlXmlCommandType.XPath;
cmd.SchemaPath = $"{Application.StartupPath}\\employees.xsd";
ds = new DataSet();
da = new SqlXmlAdapter(cmd);
da.Fill(ds);
dataGridView1.DataSource = ds.Tables[0].DefaultView;
}
private void button1_Click(object sender, EventArgs e)
{
da.Update(ds);
}
Listing 11-22.
Saving Changes Made to a DataSet
```

清单 11-22 中的代码展示了一些有趣的地方。`SqlXmlCommand`、`DataSet`和`SqlXmlAdapter`变量在窗体级别声明，因为我们将在多个地方使用它们。请注意以粗体标记的代码。它设置了`SqlXmlCommand`的`RootTag`属性。`FOR XML`子句的`AUTO`模式默认不会随数据一起返回根元素，因此此属性用于指示根元素的名称，其余 XML 数据将包裹在该根元素内。

`CommandType`属性被设置为`XPath`，表示`CommandText`属性是一个 XPath 表达式。这意味着这次`CommandText`属性不是`SELECT`查询，而是 XPath 表达式`Employees`，它将返回各种`<Employees>`元素。

`SqlXmlCommand`类的`CommandType`属性类型为`SqlXmlCommandType`。`SqlXmlCommandType`枚举的可能值列于表 11-4 中。

表 11-4. `SqlXmlCommandType`枚举的值

| 值 | 描述 |
| --- | --- |
| `DiffGram` | 表示`CommandText`是一个 DiffGram |
| `Sql` | 表示`CommandText`是一条 SQL 语句（默认值） |
| `Template` | 表示`CommandText`是一个模板 |
| `TemplateFile` | 表示`CommandText`是一个模板文件 |
| `UpdateGram` | 表示`CommandText`是一个 UpdateGram |
| `XPath` | 表示`CommandText`是一个有效的 XPath 表达式 |

此外，`SchemaPath`属性指定了我们之前创建的架构文件的路径。然后，`SqlXmlAdapter`填充一个`DataSet`，该`DataSet`绑定到`DataGridView`。

数据在`DataGridView`中显示后，你可以对其进行修改。修改完成后，需要单击“更新”按钮。“更新”按钮的`Click`事件调用`SqlXmlAdapter`的`Update()`方法，该方法接受其更改需要反映到数据库中的`DataSet`。在第 7 章中，你了解到`DataSet`类内部使用 DiffGram 格式跟踪对数据所做的更改。`SqlXmlAdapter`类使用相同的 DiffGram 将更改传播回数据库。

## 应用 XSLT 模板

在第 6 章中，你学习了如何将 XSLT 样式表应用于 XML 数据。你了解到 XSLT 允许你将 XML 数据从一种形式转换为另一种形式。同样的概念也可以应用于 SQLXML，你可能希望将 XSLT 模板应用于客户端应用程序中接收到的任何数据。这是通过使用`SqlXmlCommand`类的`XslPath`属性来实现的。为了演示`XslPath`的用法，你需要开发一个如图 11-6 所示的应用程序。

![A160895_2_En_11_Fig6_HTML.jpg](img/A160895_2_En_11_Fig6_HTML.jpg)

图 11-6. 用于演示`XslPath`属性用法的应用程序

该应用程序包含一个 Web 浏览器控件。当窗体加载时，使用`SqlXmlCommand`执行一条`SELECT`查询。然后将 XSLT 样式表应用于返回的 XML 数据，将其转换为 HTML。生成的 HTML 文档随后显示在 Web 浏览器控件中。

在编写任何代码之前，你必须创建一个名为`Employees.xslt`的 XSLT 样式表，如清单 11-23 所示。

```
Employee Listing

Employee ID
First Name
Last Name

Listing 11-23.
Employees.xslt Markup
```

该样式表遍历所有`<Employees>`元素并呈现一个 HTML 表格。该 HTML 表格在各个单元格中显示属性值。请注意，我们将使用`FOR XML`子句的`AUTO`模式，该模式将列值作为 XML 属性返回。这就是样式表使用属性名称（`@EmployeeID`、`@FirstName`和`@LastName`）的原因。实际执行`SELECT`查询并执行转换的代码如清单 11-24 所示。

```
private void Form1_Load(object sender, EventArgs e)
{
string strConn =
@"Provider=SQLOLEDB;server=.\sqlexpress;database=northwind;integrated ➥
security=SSPI";
SqlXmlCommand cmd = new SqlXmlCommand(strConn);
cmd.CommandText = "SELECT EmployeeID,FirstName,LastName
FROM employees FOR XML AUTO";
cmd.RootTag = "root";
cmd.XslPath = $"{Application.StartupPath}\\employees.xslt";
StreamWriter writer =
File.CreateText($"{Application.StartupPath}\\sqlxmlresults.htm");
cmd.ExecuteToStream(writer.BaseStream);
writer.Close();
webBrowser1.Navigate($"{Application.StartupPath}\\sqlxmlresults.htm");
}
Listing 11-24.
Applying an XSLT Style Sheet
```

请注意以粗体标记的代码。这次`SELECT`语句不包含`ROOT`子句。我们确实可以使用它，但代码借助`SqlXmlCommand`类的`RootTag`属性实现了相同的效果。回想一下，在`FOR XML`查询中没有`ROOT`子句的情况下，返回的 XML 数据不包含根元素。`SqlXmlCommand`的`RootTag`属性指定了根标签的名称，`SELECT`查询的输出将包裹在该根标签内。



