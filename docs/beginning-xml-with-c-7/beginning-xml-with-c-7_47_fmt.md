# 使用 DiffGram 更新数据

在第 7 章中，你了解到 `DataSet` 对象可以序列化为 XML 文档。在序列化 `DataSet` 对象时，我们使用了一个 `XmlWriteMode` 枚举来指定数据的写入方式。现在，`XmlWriteMode` 的选项之一是 `DiffGram`，它可以将 `DataSet` 的内容以 `DiffGram` 格式持久化。想象一下，你有一个包含插入、更新和删除操作的 `DiffGram`，并且你想将这些更改保存回数据库。一种方法是使用你已经见过的 `DataSet` 和 `SqlXmlAdapter`。

还有另一种技术也涉及 `SqlXmlCommand` 类。如果你有一个未加载到 `DataSet` 中的原始 `DiffGram`，`SqlXmlCommand` 类就能派上用场。为了演示 `SqlXmlCommand` 类的使用，你需要开发一个如图 11-8 所示的应用程序。

![A160895_2_En_11_Fig8_HTML.jpg](img/A160895_2_En_11_Fig8_HTML.jpg)
图 11-8. 用于更新 DiffGram 的应用程序

该应用程序包含一个用于显示 `Employees` 表中所有记录的 `DataGridView` 控件。有两个按钮：保存 DiffGram 和更新 DiffGram。前者将 `DataSet` 的内容以 `DiffGram` 格式保存到磁盘文件中。后者按钮读取之前保存的 `DiffGram` 并更新数据库。

窗体的 `Load` 事件处理程序包含清单 11-27 中所示的代码。

```csharp
string strConn = @"Provider=SQLOLEDB;server=.; ➥
database=northwind;user id=sa;password=sa";
DataSet ds = new DataSet();
private void Form1_Load(object sender, EventArgs e)
{
    SqlXmlCommand cmd = new SqlXmlCommand(strConn);
    cmd.RootTag = "ROOT";
    cmd.CommandText = "Employees";
    cmd.CommandType = SqlXmlCommandType.XPath;
    cmd.SchemaPath = $"{Application.StartupPath}\\employees.xsd";
    SqlXmlAdapter da = new SqlXmlAdapter(cmd);
    da.Fill(ds);
    dataGridView1.DataSource = ds.Tables[0].DefaultView;
}
```
清单 11-27. 填充 `DataSet`

这段代码你应该很熟悉，因为你在之前的示例中使用过。它只是通过 `SqlXmlAdapter` 类填充一个 `DataSet`。该 `DataSet` 充当 `DataGridView` 控件的 `DataSource`。将此 `DataSet` 保存为 `DiffGram` 的代码位于“保存 DiffGram”按钮的 `Click` 事件中，如清单 11-28 所示。

```csharp
private void button2_Click(object sender, EventArgs e)
{
    StreamWriter writer = File.CreateText($"{Application.StartupPath}\\employees.xml");
    ds.WriteXml(writer, XmlWriteMode.DiffGram);
    writer.Close();
}
```
清单 11-28. 将 `DataSet` 保存为 `DiffGram`

该代码调用 `DataSet` 的 `WriteXml()` 方法将其内容保存到 XML 文件（`Employees.xml`）中。`WriteXml()` 的 `XmlWriteMode` 参数指示在写入数据时要使用 `DiffGram` 格式。当你单击“更新 DiffGram”按钮时，此 `DiffGram` 将针对数据库执行。“更新 DiffGram”按钮的 `Click` 事件处理程序如清单 11-29 所示。

```csharp
private void button1_Click(object sender, EventArgs e)
{
    StreamReader reader = File.OpenText($"{Application.StartupPath}\\employees.xml");
    SqlXmlCommand cmd = new SqlXmlCommand(strConn);
    cmd.CommandType = SqlXmlCommandType.DiffGram;
    cmd.CommandText = reader.ReadToEnd();
    cmd.SchemaPath = $"{Application.StartupPath}\\employees.xsd";
    cmd.ExecuteNonQuery();
    MessageBox.Show("DiffGram 已成功更新到数据库！");
}
```
清单 11-29. 在数据库中更新 `DiffGram`

该代码在 `StreamReader` 对象中打开 `Employees.xml` 文件。然后，它创建 `SqlXmlCommand` 类的一个实例，并将该 `SqlXmlCommand` 实例的 `CommandType` 属性设置为 `DiffGram`。这就是你告诉 `SqlXmlCommand` 你想要更新 `DiffGram` 的方式。当 `CommandType` 为 `DiffGram` 时，`CommandText` 属性必须包含 `DiffGram` 本身。`StreamReader` 的 `ReadToEnd()` 方法读取完整的 `DiffGram` 并将其赋值给 `CommandText` 属性。

如果希望使用 `DiffGram` 方法更新数据库，还必须指定 `SchemaPath` 属性。在这种情况下，该架构与我们之前在清单 11-21 中创建的架构相同。最后，调用 `SqlXmlCommand` 对象的 `ExecuteNonQuery()` 方法将所有更改保存到数据库。`ExecuteNonQuery()` 方法用于执行不返回任何内容的查询。在我们的示例中，我们只想将 `DiffGram` 更新到数据库，因此使用了 `ExecuteNonQuery()` 方法。

**注意**：与 `DiffGram` 一样，`SqlXmlCommand` 对象也允许您更新 `UpdateGram`。`UpdateGram` 格式与 `DiffGram` 类似，因为它也保留了数据的差异版本。但是，`DataSet` 类没有任何方法可以将自身序列化为 `UpdateGram` 格式。您可以将 `DiffGram` 视为 `UpdateGram` 的一个子集。

# XML 数据类型

到目前为止，您已经了解了 SQL Server 的各种功能，这些功能提供了关系数据和 XML 数据之间的强大集成。但这还不是全部。本节将介绍 SQL Server XML 功能的下一部分：`XML` 数据类型。在 SQL Server 2005 之前，在表中存储 XML 数据基本上意味着您必须使用 `VARCHAR` 或 `TEXT` 列来存储数据。从存储的角度来看，这没问题；但从数据操作的角度来看，这很繁琐。XML 数据被当作任何其他文本数据一样处理。SQL Server 2005 中引入的新 `XML` 数据类型专门用于存储 XML 文档和片段。

**注意**：XML 文档是包含根元素的标记，而 XML 片段是不包含任何根元素的标记。请记住，`FOR XML` 子句默认返回 XML 片段，而不是文档。

除了存储 XML 数据之外，您还可以对数据执行 XQuery 操作和特殊的 XML 数据操作语句。XML 数据可以附加 XSD 架构，以便执行数据验证。您还可以基于 XML 列对表进行索引。

**注意**：XQuery 是 W3C 的一项推荐标准，用于查询 XML 文档。您可以将 XQuery 视为用于 XML 数据的 SQL。XQuery 语法基于 XPath 表达式语法。

首先，让我们看看如何向 SQL Server 表添加类型为 `XML` 的列。

## 创建包含 XML 列的表

为了了解如何向 SQL Server 表添加类型为 `XML` 的列，您将在 Northwind 数据库中创建一个名为 `XMLDocs` 的新表。图 11-9 显示了设计模式下的 `XMLDocs` 表。

![A160895_2_En_11_Fig9_HTML.jpg](img/A160895_2_En_11_Fig9_HTML.jpg)
图 11-9. 创建包含 XML 列的表

`XMLDocs` 表包含两列：`Id` 和 `XmlData`。前一列是主键，并标记为标识列，后一列的类型为 `XML`。

## 插入、修改和删除 XML 数据

插入、修改或删除 XML 数据与其他任何数据类型类似。但是，有一些要点需要记住。清单 11-30 展示了如何对类型为 `XML` 的列使用 `INSERT` 和 `UPDATE` 语句。

```
-- 这里是 INSERT
INSERT INTO xmldocs(xmldata)
VALUES(
'
Nancy
Davolio
')
-- 这里是 UPDATE
UPDATE xmldocs
SET xmldata='

Nancy
Davolio
'
WHERE Id=1
清单 11-30.
插入和更新 XML 列
```

如您所见，对于针对 `XML` 数据类型列的 `INSERT` 或 `UPDATE` 操作，您可以使用字符串格式的 XML 数据。您还可以在 Transact-SQL (T-SQL) 脚本中声明类型为 `XML` 的变量，如清单 11-31 所示。

```
DECLARE @xmldata xml
SET @xmldata='

Nancy
 Davolio
'
UPDATE xmldocs
SET xmldata=@xmldata
WHERE Id=1
清单 11-31.
声明类型为 XML 的变量
```

该脚本声明了一个名为 `xmldata` 的类型为 `XML` 的变量，并在其中存储了一些 XML 标记。然后在 `UPDATE` 语句中使用了 `xmldata` 变量。如果您想将字符串值显式转换为 `XML` 数据类型，可以使用 `CONVERT` 函数，如清单 11-32 所示。

```
DECLARE @xmldata VARCHAR(255)
SET @xmldata='

Nancy
 Davolio
'
UPDATE xmldocs
SET xmldata=CONVERT(xml,@xmldata,0)
WHERE Id=1
清单 11-32.
将字符串值转换为 XML 数据类型
```

`CONVERT` 函数的第一个参数是目标数据类型。第二个参数是要转换的源数据，第三个参数是样式。值 `0` 表示将丢弃无关紧要的空白。您可能会想——如果 XML 数据可以表示为字符串，为什么我们还要使用 `XML` 变量呢？答案是，建议使用 `XML` 数据类型，因为 XML 数据类型会检查 XML 数据格式是否良好。

### XML 数据类型的方法

`XML` 数据类型提供了一些方法来查询 XML 列或变量。其中一些方法列在表 11-5 中。

以下各节将讨论其中一些方法。

**表 11-5. XML 数据类型的方法**

| 方法 | 描述 |
| --- | --- |
| `query()` | 基于某个 XQuery 表达式查询 XML 列或变量，并返回查询结果。 |
| `value()` | 查询 XML 列或变量，并返回 SQL 数据类型的标量值。 |
| `exist()` | 告知给定的 XQuery 表达式是否返回任何结果。 |
| `modify()` | 借助 XML 数据修改语言（本章稍后讨论）修改 `XML` 数据类型列或变量的内容。 |
| `nodes()` | 将 XML 数据作为关系数据返回。 |

#### 使用 `query()` 方法

`query()` 方法用于通过 XQuery 表达式查询 XML 数据。清单 11-33 说明了如何使用此方法。

```
SELECT xmldata.query('/Employee[@EmployeeID=2]') FROM xmldocs
```

`SELECT` 查询在 `XmlData` 列上使用了 `query()` 方法。`query()` 方法接受一个有效的 XQuery 表达式，并返回匹配的节点。在我们的示例中，我们获取 `EmployeeID` 属性值为 `1` 的 `<Employee>` 元素。如您所见，XQuery 语法基于 XPath 语法。

#### 使用 `value()` 方法

`value()` 方法接受一个 XQuery 表达式，并返回一个标量（单一）值。清单 11-34 展示了此方法的用法。

```
SELECT xmldata.value('(/Employee/@EmployeeID)[1]','int') FROM xmldocs WHERE id=1
```

`value()` 方法接受两个参数：

*   第一个参数是一个 XQuery。

*   第二个参数是目标 SQL Server 数据类型。

在此示例中，我们尝试选择第一个员工的 `EmployeeID` 属性值。请注意，表达式 `/Employee/@EmployeeID` 返回多行，因此我们使用数组表示法指定要访问的行索引。`EmployeeID` 标量值将表示为整数，因此第二个参数是 `int`。请注意，数据类型名称必须用引号括起来。

#### 使用 `exist()` 方法

`exist()` 方法检查是否存在与提供的 XQuery 表达式匹配的任何节点。清单 11-35 说明了 `exist()` 方法的用法。

```
SELECT xmldata.exist('/Employee[@EmployeeID=1]') FROM xmldocs
```

如果 XQuery 表达式至少返回一个节点，则 `exist()` 方法返回 `1`；如果 XQuery 表达式返回零个节点，则返回 `0`；如果 `XML` 列为 null，则返回 `NULL`。

### XML 数据修改语言 (XML DML)