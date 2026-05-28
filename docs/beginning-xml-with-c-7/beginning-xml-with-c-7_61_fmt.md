# XML 文档的形状

XML 文档的形状指的是其元素名称、属性名称以及层级结构的嵌套方式。

在转换 XML 时，有两种常见场景：

- 你可能希望将 XML 树转换为 HTML 树。同样，你也可能希望将 XML 树转换为另一个形状完全不同的 XML 树。

- 你可能希望将源 XML 代码投影为一种完全不同的类型。

在任何情况下，`LINQ to XML` 及其函数式构造特性都提供了一种简单的方法来完成你的任务。

## 更改 XML 树的形状

你的转换可能需要更改源 XML 树的形状。当你为了在浏览器中显示而将 XML 转换为 HTML 时，这是一种常见场景。当将 XML 数据从一个软件系统传输到另一个期望不同 XML 形状的系统时，也可能需要这样做。为了演示 `LINQ to XML` 中的函数式构造如何轻松实现这种形状更改，我们将创建一个如图 13-18 所示的应用程序。

![A160895_2_En_13_Fig18_HTML.jpg](img/A160895_2_En_13_Fig18_HTML.jpg)

图 13-18. 将 XML 转换为 HTML 的应用程序

该应用程序包含一个标题为“将 XML 转换为 HTML”的按钮和一个复选框。当你点击该按钮时，`Employees.xml` 中的 XML 数据会被转换为一个 HTML 表格，并保存为 `Employees.htm`。如果复选框被选中，`Employees.htm` 文件将在浏览器中显示。

执行数据转换工作的代码如代码清单 13-27 所示。

```
private void button1_Click(object sender, EventArgs e)
{
XElement root = XElement.Load($"{Application.StartupPath}\\employees.xml");
XElement html =
new XElement("html",
new XElement("body",
new XElement("table",
new XAttribute("border",1),
new XElement("th", "Employee ID"),
new XElement("th", "First Name"),
new XElement("th", "LastName"),
new XElement("th", "Home Phone"),
new XElement("th", "Notes"),
from item in root.Descendants("employee")
select new XElement("tr",
new XElement("td",
item.Attribute("employeeid").Value),
new XElement("td",
item.Element("firstname").Value),
new XElement("td",
item.Element("lastname").Value),
new XElement("td",
item.Element("homephone").Value),
new XElement("td",
item.Element("notes").Value)))));
html.Save($"{Application.StartupPath}\\employees.htm");
if (checkBox1.Checked)
{
Process.Start($"{Application.StartupPath}\\employees.htm");
}
else
{
MessageBox.Show($"Output saved as {Application.StartupPath}\\employees.htm");
}
}
```

代码清单 13-27. 使用函数式构造转换 XML 树

代码将 `Employees.xml` 文件加载到 `XElement` 类的一个实例中。然后，它使用函数式构造创建另一个名为 `html` 的 `XElement`。请注意，XML 数据是如何从后代 `<employee>` 元素中选择到新的 `XElement` 对象中的。实际上，仅用一条语句，我们就能够将源 XML 树转换为 HTML。

转换后形成的新 `XElement` 被保存到磁盘，文件名为 `Employees.htm`。如果复选框被选中，代码会在浏览器中打开 `Employees.htm` 文件；否则，会显示一个成功消息框。图 13-19 显示了应用程序示例运行后生成的 `Employees.htm` 文件。

![A160895_2_En_13_Fig19_HTML.jpg](img/A160895_2_En_13_Fig19_HTML.jpg)

图 13-19. 生成的 HTML 标记

**注意**

除了使用函数式构造，你还可以创建单独的 `XElements` 和 `XAttributes`，然后创建所需的嵌套结构。然而，函数式构造使你的代码整洁且易于阅读。如果你的 XML 数据是通过某些复杂处理或逻辑生成的，那么你可能需要将各种元素和属性创建为独立的实体，然后将它们相互关联起来。这个过程与 XML DOM 所采用的方法非常相似。

## 投影新类型

投影是一个过程，通过该过程，源数据被过滤、改变形状，甚至改变类型。例如，假设你想将 `Employees.xml` 中的数据加载到一个新的 `Employee` 对象集合中，使得每个 `Employee` 对象的属性值都来自源 XML 的 `<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>` 元素。

为了说明投影是如何工作的，我们将创建一个如图 13-20 所示的应用程序。

该应用程序包含一个标题为“将 XML 投影为集合”的按钮和一个 `DataGridView` 控件。当你点击该按钮时，`Employees.xml` 中的数据会被投影为一个匿名类型的集合。然后，该集合会显示在 `DataGridView` 中。

![A160895_2_En_13_Fig20_HTML.jpg](img/A160895_2_En_13_Fig20_HTML.jpg)

图 13-20. 数据被投影为集合并显示在网格中

**注意**

匿名类型是一种未在代码中显式定义的类型。类型名称及其属性由编译器推断并生成。

“将 XML 投影为集合”按钮的 `Click` 事件处理程序执行实际的 XML 投影工作，如代码清单 13-28 所示。

```
private void button1_Click(object sender, EventArgs e)
{
XElement root = XElement.Load($"{Application.StartupPath}\\employees.xml");
var employees = from item in root.Descendants("employee")
select new
{
EmployeeID = item.Attribute("employeeid").Value,
FirstName = item.Element("firstname").Value,
LastName = item.Element("lastname").Value,
HomePhone = item.Element("homephone").Value,
Notes = item.Element("notes").Value
};
dataGridView1.DataSource = employees.ToArray();
}
```

代码清单 13-28. 将 XML 投影为集合

代码将 `Employee.xml` 文件加载到 `XElement` 类的一个实例中。然后，它将所需数据选择为一个具有五个属性（即 `EmployeeID`、`FirstName`、`LastName`、`HomePhone` 和 `Notes`）的匿名类型。最后，该匿名类型的集合被转换为数组，以便与 `DataGridView` 控件进行数据绑定。

## 总结

`LINQ to XML` 提供了一种全新的处理 XML 数据的方式。本章详细考察了 `LINQ to XML` 的许多特性。你使用了诸如 `XElement` 和 `XDocument` 等类来加载 XML 树进行处理，并学习了如何在 `LINQ to XML` 中处理空白和命名空间。还涵盖了常见的操作，如解析、导航和修改 XML 数据。你还学习了如何根据 XML 架构验证 XML 文档。使用 `LINQ to XML` 转换 XML 数据有其自身的优势，并且你使用了函数式构造来转换源 XML 的形状。最后，你将一个 XML 树投影到了一个集合中。

## 创建自定义的 XmlReader 和 XmlWriter

在第 3 章中，你学习了 `XmlReader` 和 `XmlWriter` 类。抽象类 `XmlReader` 和 `XmlWriter` 可以通过三种方式使用：

- 调用各自类的 `Create()` 方法，该方法返回通用 `XmlReader` 或 `XmlWriter` 类的实例

- 使用 .NET Framework 提供的具体类`XmlTextReader`和`XmlTextWriter`
- 创建继承自`XmlReader`和`XmlWriter`类的自定义类

您已经熟悉前两种方法。在接下来的章节中，您将学习如何从抽象基类`XmlReader`和`XmlWriter`创建自定义读取器和编写器。

### 创建自定义 `XmlReader`

在本节中，您将创建`XmlReader`类的自定义实现。`SqlCommand`类提供了`ExecuteXmlReader()`方法，该方法向调用者返回一个`XmlReader`实例。如果您的数据库是 SQL Server，这可以正常工作，但如果您的数据库是 Microsoft Office Access 或任何其他符合 OLEDB 的数据库呢？此外，像`FOR XML`子句这样的 XML 扩展可能并非对所有数据库都可用。这是否意味着您无法检索数据并使用`XmlReader`读取它？当然不是。

对于这个问题，没有现成的解决方案，但您可以构建自己的机制来克服此限制，方法是创建一个继承自`XmlReader`抽象类的自定义类。然后，您可以根据需要重写所需的属性和方法。自定义`XmlReader`类的要求总结如下：

*   它应接受数据库连接字符串和要读取的表名。
*   列值应被视为属性值。
*   它应允许遍历表以读取每一行。
*   应能通过指定列索引或名称来访问列值。

### 继承自 `XmlReader`

`XmlReader`类是一个抽象类，提供了多个属性和方法，当您继承它时需要重写这些属性和方法。清单 A-1 显示了这些属性和方法的签名。

```csharp
public abstract int AttributeCount;
public abstract string BaseURI
{
    get;
}
public abstract void Close();
public abstract int Depth
{
    get;
}
public abstract bool EOF
{
    get;
}
public abstract string GetAttribute(int i);
public abstract string GetAttribute(string name, string namespaceURI);
public abstract string GetAttribute(string name);
public abstract bool HasValue
{
    get;
}
public abstract bool IsEmptyElement
{
    get;
}
public abstract string LocalName
{
    get;
}
public abstract string LookupNamespace(string prefix);
public abstract bool MoveToAttribute(string name, string ns);
public abstract bool MoveToAttribute(string name);
public abstract bool MoveToElement();
public abstract bool MoveToFirstAttribute();
public abstract bool MoveToNextAttribute();
public abstract XmlNameTable NameTable
{
    get;
}
public abstract string NamespaceURI
{
    get;
}
public abstract XmlNodeType NodeType
{
    get;
}
public abstract string Prefix
{
    get;
}
public abstract bool Read();
public abstract bool ReadAttributeValue();
public abstract ReadState ReadState
{
    get;
}
public abstract void ResolveEntity();
public abstract string Value
{
    get;
}
```

**清单 A-1.** `XmlReader`类的属性和方法

您可以重写这些属性和方法，并编写自己的数据操作逻辑。如果您不想重写某个特定的属性或方法，您仍然需要有其空实现。更好的方法是在这些属性和方法中抛出异常，以便调用者知道这些属性和方法未被您实现。我不会在这里讨论每个属性，因为您已经熟悉其中许多（有关更多信息，请参见第 3 章）。

### 创建 `TableReader` 类

既然您已经熟悉了`XmlReader`抽象类，让我们创建自己的实现。为此，请使用 Visual Studio 创建一个类库类型的新项目。添加一个名为`TableReader`的类。确保将对`System.Xml`和`System.Data`程序集的引用添加到项目中。如清单 A-2 所示，在`TableReader`类的顶部导入命名空间，并确保`TableReader`类继承自`XmlReader`类。

```csharp
using System.Xml;
using System.Data;
using System.Data.OleDb;

class TableReader:XmlReader
{
    ...
}
```

**清单 A-2.** 导入命名空间并设置继承

您需要添加每个提到的属性和方法的实现。Visual Studio 提供了一个快捷方式，用于添加这些成员的空实现。转到类声明行，并在左侧边距中查找“快速操作”图标。打开“快速操作”列表，然后选择“实现抽象类”选项（见图 A-1）。

![A160895_2_En_BookBackmatter_Fig1_HTML.jpg](img/A160895_2_En_BookBackmatter_Fig1_HTML.jpg)

**图 A-1.** 添加属性和方法的空实现

这将添加所有需要重写的属性和方法的虚拟签名。请注意，虚拟实现如何使用`throw`关键字抛出异常。这样，如果有人尝试使用未实现的成员，将抛出一个异常，指示“方法或操作未实现。”按照清单 A-3 所示编写`TableReader`类。

# Listing A-3. The TableReader Class

```csharp
public class TableReader:XmlReader
{
private OleDbConnection cnn;
private OleDbCommand cmd;
private OleDbDataReader reader;
private int intColumnIndex = -1;
private string strValue;
public TableReader(string connectionString,string tableName)
{
cnn = new OleDbConnection(connectionString);
cmd = new OleDbCommand();
cmd.Connection = cnn;
cmd.CommandText = tableName;
cmd.CommandType = CommandType.TableDirect;
cnn.Open();
reader = cmd.ExecuteReader();
}
public override int AttributeCount
{
get
{
return reader.FieldCount;
}
}
public override void Close()
{
reader.Close();
cnn.Close();
}
public override int Depth
{
get
{
return reader.Depth;
}
}
public override string GetAttribute(int i)
{
return reader.GetValue(i).ToString();
}
public override string GetAttribute(string name)
{
return reader.GetValue(reader.GetOrdinal(name)).ToString();
}
public override bool MoveToAttribute(string name)
{
intColumnIndex = reader.GetOrdinal(name);
return true;
}
public override bool MoveToElement()
{
intColumnIndex = -1;
return true;
}
public override bool MoveToFirstAttribute()
{
intColumnIndex = 0;
return true;
}
public override bool MoveToNextAttribute()
{
intColumnIndex++;
if (intColumnIndex > reader.FieldCount - 1)
{
return false;
}
else
{
return true;
}
}
public override bool Read()
{
intColumnIndex = -1;
strValue = "";
return reader.Read();
}
public override bool HasValue
{
get
{
return reader.IsDBNull(intColumnIndex);
}
}
public override bool ReadAttributeValue()
{
if (intColumnIndex < reader.FieldCount)
{
strValue = reader.GetValue(intColumnIndex).ToString();
return true;
}
else
{
return false;
}
}
public string Name
{
get
{
if (intColumnIndex == -1)
{
return cmd.CommandText;
}
else
{
return reader.GetName(intColumnIndex);
}
}
}
public override string Value
{
get
{
return strValue;
}
}
...
}
```

在下面的文本中，我们将逐步剖析代码。

### 声明类级变量

```csharp
private OleDbConnection cnn;
private OleDbCommand cmd;
private OleDbDataReader reader;
private int intColumnIndex = -1;
private string strValue;
```

`TableReader` 类在类级别声明了 `OleDbConnection`、`OleDbCommand` 和 `OleDbDataReader` 类型的私有变量：
*   `OleDbConnection` 类用于与任何符合 OLEDB 的数据库建立连接。
*   `OleDbCommand` 类用于对数据库执行任何查询、SQL 查询或存储过程。
*   `OleDbDataReader` 类允许您以游标导向的方式遍历结果集。

`intColumnIndex` 整数变量跟踪要读取其值的当前列索引。类似地，`strValue` 字符串变量存储来自 `intColumnIndex` 指示的列的值。

### 初始化变量

```csharp
public TableReader(string connectionString,string tableName)
{
cnn = new OleDbConnection(connectionString);
cmd = new OleDbCommand();
cmd.Connection = cnn;
cmd.CommandText = tableName;
cmd.CommandType = CommandType.TableDirect;
cnn.Open();
reader = cmd.ExecuteReader();
}
```

`TableReader` 类的构造函数接受两个参数：数据库连接字符串和要读取数据的表名。使用连接字符串实例化 `OleDbConnection`。将 `OleDbCommand` 类的 `Connection` 属性设置为我们刚刚实例化的 `OleDbConnection` 类。将 `OleDbCommand` 类的 `CommandText` 属性设置为要读取数据的表名。

查看 `CommandType` 属性。它被设置为 `TableDirect`，这会返回 `CommandText` 属性所指示表中的所有行。实际上，它的作用相当于指定了 `SELECT * FROM <tableName>` 作为查询。然后打开数据库连接。调用 `OleDbCommand` 的 `ExecuteReader()` 方法，并检索到一个 `OleDbDataReader`。

### 检索属性总数

```csharp
public override int AttributeCount
{
get
{
return reader.FieldCount;
}
}
```

`TableReader` 类将把列值作为属性返回到生成的 XML 数据中。因此，只读属性 `AttributeCount` 返回底层表中的总列数。表中总列数通过使用 `OleDbDataReader` 类的 `FieldCount` 属性获得。

### 关闭读取器

```csharp
public override void Close()
{
reader.Close();
cnn.Close();
}
public override int Depth
{
get
{
return reader.Depth;
}
}
```

`Close()` 方法关闭 `OleDbDataReader` 以及 `OleDbConnection`。`Depth` 属性返回 `OleDbDataReader` 的深度。

### 读取属性

```csharp
public override string GetAttribute(int i)
{
return reader.GetValue(i).ToString();
}
public override string GetAttribute(string name)
{
return reader.GetValue(reader.GetOrdinal(name)).ToString();
}
```

可以通过使用 `GetAttribute()` 方法的两个重载来检索列值。第一个重载接受属性索引。在我们的例子中，属性索引与列索引相同。`OleDbDataReader` 类的 `GetValue()` 方法接受列索引，并将列值作为对象返回。`ToString()` 方法将对象的字符串表示形式返回给调用者。第二个重载接受属性名称。`OleDbDataReader` 的 `GetOrdinal()` 方法接受列名并返回其索引。然后将返回的索引传递给 `GetValue()` 方法。

### 在属性之间导航

```markdown
```csharp
public override bool MoveToAttribute(string name)
{
    intColumnIndex = reader.GetOrdinal(name);
    return true;
}
public override bool MoveToElement()
{
    intColumnIndex = -1;
    return true;
}
public override bool MoveToFirstAttribute()
{
    intColumnIndex = 0;
    return true;
}
public override bool MoveToNextAttribute()
{
    intColumnIndex++;
    if (intColumnIndex > reader.FieldCount - 1)
    {
        return false;
    }
    else
    {
        return true;
    }
}
```

`MoveToAttribute()`、`MoveToFirstAttribute()`、`MoveToNextAttribute()`和`MoveToElement()`方法允许您在可用属性之间导航：

*   `MoveToAttribute()`方法接受列名（与属性名相同），并将列索引变量设置为该列的索引。
*   `MoveToFirstAttribute()`方法将当前列索引设置为`0`，而`MoveToNextAttribute()`则递增它，以便可以读取下一个列值。
*   `MoveToElement()`方法简单地将当前列索引设置为`-1`，表示无法读取任何列值。`MoveToElement()`方法旨在将读取器从其任何属性移动到元素节点。通过将列索引设置为`-1`，我们重置了列索引计数器并模拟了此行为。

## 推进读取器

```csharp
public override bool Read()
{
    intColumnIndex = -1;
    strValue = "";
    return reader.Read();
}
```

`Read()`方法允许您遍历表。它调用`OleDbDataReader`类的`Read()`方法，并返回一个布尔值，指示读取操作是否成功。当记录指针移动到新记录时，当前列索引和值会被重置。

## 检查值是否为空

```csharp
public override bool HasValue
{
    get
    {
        return reader.IsDBNull(intColumnIndex);
    }
}
```

`HasValue`属性指示`TableReader`是否包含任何值。如果列包含`NULL`值，`HasValue`应返回`false`。`OleDbDataReader`类的`IsDBNull()`方法接受一个列索引，如果该列包含`NULL`值，则返回`true`。

## 读取值

```csharp
public override bool ReadAttributeValue()
{
    if (intColumnIndex < reader.FieldCount)
    {
        strValue = reader.GetValue(intColumnIndex).ToString();
        return true;
    }
    else
    {
        return false;
    }
}
```

`ReadAttributeValue()`方法返回当前列的值。它通过像之前一样使用`OleDbDataReader`类的`GetValue()`方法来实现。

## 返回表名或列名

```csharp
public string Name
{
    get
    {
        if (intColumnIndex == -1)
        {
            return cmd.CommandText;
        }
        else
        {
            return reader.GetName(intColumnIndex);
        }
    }
}
```

`Name`属性返回底层表名或列名。这对于查看正在读取哪一列很有用。表名从`OleDbCommand`类的`CommandText`属性获得，而列名从`OleDbDataReader`类的`GetName()`方法获得。

## 返回值

```csharp
public override string Value
{
    get
    {
        return strValue;
    }
}
```

最后，`Value`属性简单地返回存储在`strValue`变量中的值。请注意，`strValue`是在`ReadAttributeValue()`方法中被赋值的。

其余属性和方法未由`TableReader`类实现。编译该类库，您将得到一个程序集`TableReader.dll`。该程序集可在客户端应用程序中用于处理 OLEDB 数据库和 XML。

## 使用 TableReader 类

要使用`TableReader`类，您需要创建一个如图 A-2 所示的 Windows Forms 应用程序。

![A160895_2_En_BookBackmatter_Fig2_HTML.jpg](img/A160895_2_En_BookBackmatter_Fig2_HTML.jpg)

图 A-2. 使用 TableReader 类的应用程序

该应用程序包含用于输入数据库连接字符串和表名的文本框。单击“读取”按钮后，`TableReader`类被实例化。它读取表数据并将其写入 XML 文件。由此创建的 XML 文件显示在 Web 浏览器控件中。“读取”按钮的`Click`事件处理程序包含清单 A-4 中所示的代码。

```csharp
private void button1_Click(object sender, EventArgs e)
{
    TableReader tr = new TableReader(textBox1.Text, textBox2.Text);
    XmlTextWriter writer =
        new XmlTextWriter($"{Application.StartupPath}\\temp.xml", null);
    writer.WriteStartDocument();
    writer.WriteStartElement("root");
    int count = tr.AttributeCount;
    while (tr.Read())
    {
        writer.WriteStartElement(tr.Name);
        for (int i = 0; i < count; i++)
        {
            tr.MoveToAttribute(i);
            tr.ReadAttributeValue();
            writer.WriteAttributeString(tr.Name, tr.Value);
        }
        writer.WriteEndElement();
    }
    writer.WriteEndElement();
    tr.Close();
    writer.Close();
    webBrowser1.Navigate($"{Application.StartupPath}\\temp.xml");
}
```

**列表 A-4.** 使用 `TableReader` 类

在编写上述代码之前，需要在 Windows 应用程序中添加对 `TableReader.dll` 的引用，并在顶部导入命名空间。代码通过将数据库连接字符串和表名传递给构造函数，创建了 `TableReader` 类的一个实例。然后创建了一个 `XmlTextWriter`，用于将数据写入名为 `temp.xml` 的临时 XML 文件。`TableReader` 类只会返回碎片化的 XML 数据；因此，需要使用 `XmlTextWriter` 类的 `WriteStartElement()` 方法来添加根元素。通过 `AttributeCount` 属性获取所提供表中的总列数，并将其存储在一个变量中供后续使用。

一个 `while` 循环调用 `TableReader` 类的 `Read()` 方法。每次迭代时，都会向文件中添加一个与表名同名的元素。回想一下，`TableReader` 类的 `Name` 属性会根据当前列索引返回表名或列名。由于我们刚刚调用了 `Read()` 方法，列索引将为 `-1`，因此会返回表名。

接下来，一个 `for` 循环遍历所有属性（即列）。在 `for` 循环的每次迭代中，通过 `ReadAttributeValue()` 方法读取属性的值。然后使用 `XmlTextWriter` 类的 `WriteAttributeString()` 方法将属性及其值写入文件。`XmlTextWriter` 类的 `WriteEndElement()` 方法为最近打开的元素写入结束标签。随后，通过各自的 `Close()` 方法关闭 `TableReader` 和 `XmlTextReader`。最后，Web 浏览器控件的 `Navigate()` 方法向用户显示 XML 文件。

## 创建自定义 `XmlWriter`

既然已经创建了 `XmlReader` 的自定义实现，接下来我们进一步看看如何创建自定义的 `XmlWriter`。作为示例，我们将创建一个能够输出 RSS 源的 RSS 写入器。
```

# RSS 简介

真正简易聚合（`RSS`）是一种与他人共享网站内容的标准方式。它本质上是一种标准化的 `XML` 标记，用于描述你想要共享的内容。由于 `RSS` 是一种广泛接受的格式，你的内容可以立即被他人使用。列表 A-5 展示了一个 `RSS` 文档。

```xml
<rss version="2.0">
  <channel>
    <title>我的网站</title>
    <link>http://localhost/mywebsite</link>
    <description>来自我网站的最新文章</description>
    <copyright>版权所有 (C) 我的网站。保留所有权利。</copyright>
    <generator>我的 RSS 生成器</generator>
    <item>
      <title>使用 WebRequest 和 WebResponse</title>
      <link>http://localhost/mywebsite/displayarticle.aspx?id=239</link>
      <description>描述内容在此</description>
      <pubDate>Sun, 25 Jan 2004 12:00:00 AM GMT</pubDate>
    </item>
  </channel>
</rss>
```

**列表 A-5.** 示例 `RSS` 标记

## RSS 文档结构

让我们仔细看看每个标记标签：

*   `<rss>` 构成根标签，并带有一个 `version` 属性。该属性指定了标记所使用的 `RSS` 规范版本，本例中为 `2.0`。
*   `<channel>` 包含诸如 `<title>`、`<link>` 和 `<item>` 节点等标签。一个频道代表来自特定来源的元数据信息。它本质上充当其余标签的容器。一个 `RSS` 文档可以包含一个或多个频道。
*   `<title>` 表示此 `RSS` 源的标题。
*   `<link>` 表示提供 `RSS` 源的网站的 URL。
*   `<description>` 详细描述此源的更多信息。
*   `<copyright>` 指定版权信息。
*   `<generator>` 指定生成此源的应用程序。

除了上述标签外，还可以有一个或多个 `<item>` 标签，每个标签代表你想要共享的实际项目（例如，一篇文章或一篇博客条目）。每个 `<item>` 标签进一步包含以下子节点：

*   `<title>` 表示此项目的标题（例如，文章标题）。
*   `<link>` 表示此项目的 URL（例如，文章 URL）。
*   `<description>` 包含项目的描述（例如，文章的摘要）。
*   `<pubDate>` 包含项目的发布日期。典型的日期格式是 `Sun 28 Dec 2003 12:00:00 AM GMT`。

> **注意：** 此处展示的 `RSS` 标记是基本标记。你可能需要添加额外的标签来包含更多信息。你可以在 [`en.wikipedia.org/wiki/RSS`](https://en.wikipedia.org/wiki/RSS) 获取更多关于 `RSS` 的信息。

## .NET 中的实现

`.NET Framework` 提供了 `System.ServiceModel.Syndication` 命名空间，其中包含用于读取和写入 `RSS` 源的类。然而，作为示例，我们将创建自己的自定义类 `RssWriter`。`RssWriter` 类将继承自 `XmlWriter`，并允许你轻松地输出 `RSS` 源。

要创建 `RssWriter`，你需要创建一个类库项目。和之前一样，请确保添加对 `System.Xml` 程序集的引用。

### 继承自 `XmlWriter`

要创建 `XmlWriter` 的自定义实现，你需要继承它并重写列表 A-6 中所示的属性和方法。

```csharp
public abstract void Close();
public abstract void Flush();
public abstract string LookupPrefix(string ns);
public abstract void WriteBase64(byte[] buffer, int index, int count);
public abstract void WriteCData(string text);
public abstract void WriteCharEntity(char ch);
public abstract void WriteChars(char[] buffer, int index, int count);
public abstract void WriteComment(string text);
public abstract void WriteDocType(string name, string pubid, string sysid, string subset);
public abstract void WriteEndAttribute();
public abstract void WriteEndDocument();
public abstract void WriteEndElement();
public abstract void WriteEntityRef(string name);
public abstract void WriteFullEndElement();
public abstract void WriteProcessingInstruction(string name, string text);
public abstract void WriteRaw(string data);
public abstract void WriteRaw(char[] buffer, int index, int count);
public abstract void WriteStartAttribute(string prefix, string localName, string ns);
public abstract void WriteStartDocument(bool standalone);
public abstract void WriteStartDocument();
public abstract void WriteStartElement(string prefix, string localName, string ns);
public abstract WriteState WriteState { get; }
public abstract void WriteString(string text);
public abstract void WriteSurrogateCharEntity(char lowChar, char highChar);
public abstract void WriteWhitespace(string ws);
```

**列表 A-6.** `XmlWriter` 类的属性和方法

这些属性和方法中的许多你应该都很熟悉，因为我们在第 3 章中讨论过它们。

### 创建 `RssWriter` 类

首先，我们需要指定 `RssWriter` 类继承自 `XmlWriter` 基类。如图 A-1 所示，添加实现抽象基类 `XmlWriter` 的属性和方法的虚拟定义。然后，向 `RssWriter` 类添加几个变量和一个构造函数，如列表 A-7 所示。

```csharp
public class RssWriter:XmlWriter
{
  private XmlWriter writer;
  private Stream objStream;
  public RssWriter(Stream stream)
  {
    objStream = stream;
    writer = XmlWriter.Create(objStream);
  }
}
```

**列表 A-7.** `RssWriter` 的构造函数

该代码分别声明了 `XmlWriter` 和 `Stream` 类型的类级变量。构造函数接受一个 `Stream` 类型的参数。此流充当输出流，用于输出 `RSS` 源。通过使用 `XmlWriter` 类的 `Create()` 方法来构造 `XmlWriter` 的实例。传递给构造函数的流被提供给 `Create()` 方法，以便新创建的 `XmlWriter` 实例写入该流。

## 编码流相关操作

需要关闭并刷新流，以确保输出的数据被正确保存。两个重写的方法——`Close()` 和 `Flush()`——正是执行此操作。清单 A-8 展示了这些方法。

```csharp
public override void Close()
{
  objStream.Close();
  writer.Close();
}
public override void Flush()
{
  writer.Flush();
}
```

**列表 A-8.** `Close()` 和 `Flush()` 方法


`Close()`方法会调用底层流的`Close()`方法以及`XmlWriter`的`Close()`方法。类似地，`Flush()`方法会调用`XmlWriter`的`Flush()`方法，以便将数据刷新到流中。

## 为 RSS 特定标签定义枚举

能够直接提供 RSS 标签和属性名称会非常方便，这样你就不必记住它们了。这通过创建两个枚举来实现：`RssElements`和`RssAttributes`。这些枚举如清单 A-9 所示。

```csharp
public enum RssElements
{
Rss,Channel,Title,Description,Link,Copyright,Generator,Item,PubDate
}
public enum RssAttributes
{
Version
}
Listing A-9.
用于表示 RSS 标签和属性的枚举
```

`RssElements`枚举包含用于表示 RSS 元素的值。`RssAttributes`枚举只包含一个值——`Version`——它表示`<rss>`元素的`version`属性。

## 写入元素

要输出 RSS 源，你需要将诸如`<rss>`和`<item>`之类的元素写入输出流。我们将为此目的创建三个方法：`WriteStartElement()`、`WriteElementString()`和`WriteEndElement()`。这些方法的完整代码如清单 A-10 所示。

```csharp
public void WriteStartElement(RssElements element)
{
string elementName = "";
switch (element)
{
case RssElements.Channel:
elementName = "channel";
break;
case RssElements.Copyright:
elementName = "copyright";
break;
case RssElements.Description:
elementName = "description";
break;
case RssElements.Generator:
elementName = "generator";
break;
case RssElements.Item:
elementName = "item";
break;
case RssElements.Link:
elementName = "link";
break;
case RssElements.PubDate:
elementName = "pubDate";
break;
case RssElements.Rss:
elementName = "rss";
break;
case RssElements.Title:
elementName = "title";
break;
}
writer.WriteStartElement(elementName);
}
public void WriteElementString(RssElements element, string value)
{
string elementName = "";
switch (element)
{
case RssElements.Channel:
elementName = "channel";
break;
case RssElements.Copyright:
elementName = "copyright";
break;
case RssElements.Description:
elementName = "description";
break;
case RssElements.Generator:
elementName = "generator";
break;
case RssElements.Item:
elementName = "item";
break;
case RssElements.Link:
elementName = "link";
break;
case RssElements.PubDate:
elementName = "pubDate";
break;
case RssElements.Rss:
elementName = "rss";
break;
case RssElements.Title:
elementName = "title";
break;
}
writer.WriteElementString(elementName, value);
}
public override void WriteEndElement()
{
writer.WriteEndElement();
}
Listing A-10.
写入元素
```

`WriteStartElement()`方法接受一个`RssElements`类型的参数，该参数指示要写入的元素名称。它包含一个`switch`语句，该语句将提供的元素名称与`RssElements`枚举中的各个值进行匹配。元素名称存储在一个字符串变量中。最后，通过提供存储在该变量中的元素名称来调用`XmlWriter`的`WriteStartElement()`方法。

`WriteElementString()`方法接受两个参数：`RssElements`和元素的值。它包含一个与上一个方法类似的`switch`语句，并将元素名称存储在一个变量中。通过传递元素名称及其值来调用`XmlWriter`类的`WriteElementString()`方法。请注意，`WriteStartElement()`和`WriteElementString()`是新方法——也就是说，它们不是由`XmlWriter`基类定义的。

`WriteEndElement()`方法简单地调用`XmlWriter`实例的`WriteEndElement()`方法，以便输出最近元素的结束标签。

## 写入属性

正如我们添加了用于写入元素的方法一样，我们还需要添加用于输出属性的方法。三个方法——`WriteStartAttribute()`、`WriteAttributeString()`和`WriteEndAttribute()`——将完成这项工作。清单 A-11 展示了这些方法。

```csharp
public void WriteStartAttribute(RssAttributes attb)
{
if (attb == RssAttributes.Version)
{
writer.WriteStartAttribute("version");
}
}
public void WriteAttributeString(RssAttributes attb, string value)
{
if (attb == RssAttributes.Version)
{
writer.WriteAttributeString("version",value);
}
}
public override void WriteEndAttribute()
{
writer.WriteEndAttribute();
}
Listing A-11.
写入属性
```

`WriteStartAttribute()`方法接受一个`RssAttributes`类型的参数。在其内部，它检查要输出的属性是否为`Version`，如果是，则调用`XmlWriter`实例的`WriteStartAttribute()`方法来写入该属性。

`WriteAttributeString()`方法接受两个参数：`RssAttributes`和属性的值。然后，它通过传递提供的值和`version`作为属性名称来调用`XmlWriter`实例的`WriteAttributeString()`方法。

`WriteEndAttribute()`方法简单地调用`XmlWriter`实例的`WriteEndAttribute()`方法。

## 写入数据

尽管我们为写入元素而创建的方法将处理大部分 RSS 源生成工作，但你可能还需要额外的方法来输出注释、字符数据、空白等。为了完成此任务，我们将编写一组方法，如清单 A-12 所示。


```csharp
public override void WriteCData(string text)
{
    writer.WriteCData(text);
}
public override void WriteChars(char[] buffer, int index, int count)
{
    writer.WriteChars(buffer, index, count);
}
public override void WriteComment(string text)
{
    writer.WriteComment(text);
}
public override void WriteWhitespace(string ws)
{
    writer.WriteWhitespace(ws);
}
public override void WriteString(string text)
{
    writer.WriteString(text);
}
```

Listing A-12.
用于写入数据的方法

这些方法不包含太多代码。它们只是调用 `XmlWriter` 实例上的相应方法。例如，`WriteCData()` 方法接受一个字符串，并通过传递该字符串来调用 `XmlWriter` 的 `WriteCData()` 方法。`WriteChars()`、`WriteComment()`、`WriteWhitespace()` 和 `WriteString()` 方法也分别调用 `XmlWriter` 实例的相应方法。

## 写入 XML 声明

RSS 源是一个 XML 文档，从这个角度来看，它应该包含一个 XML 声明。`WriteStartDocument()` 和 `WriteEndDocument()` 方法会输出一个版本为 1.0 的 XML 声明。这些方法如清单 A-13 所示。

```csharp
public override void WriteStartDocument()
{
    writer.WriteStartDocument();
}
public override void WriteStartDocument(bool standalone)
{
    writer.WriteStartDocument(standalone);
}
public override void WriteEndDocument()
{
    writer.WriteEndDocument();
}
```

清单 A-13. 编写 XML 声明

`WriteStartDocument()`方法有两个重载。带布尔参数的重载会发出一个独立属性。这两个方法都会调用`XmlWriter`实例上对应的`WriteStartDocument()`重载。`WriteEndDocument()`方法仅调用`XmlWriter`实例的`WriteEndDocument()`方法。

至此，`RssWriter`类已准备就绪。编译该类库以获取其输出程序集。

## 使用 RssWriter 类

要使用我们刚刚创建的`RssWriter`类，需要在 Visual Studio 中创建一个新网站。添加对`RssWriter`所在程序集的引用。在 IDE 中打开默认 Web 窗体，并在其`Page_Load`事件处理程序中编写如清单 A-14 所示的代码。

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    Response.ContentEncoding = System.Text.Encoding.UTF8;
    Response.ContentType = "text/xml";
    RssWriter writer = new RssWriter(Response.OutputStream);
    writer.WriteStartElement(RssElements.Rss);
    writer.WriteAttributeString(RssAttributes.Version, "2.0");
    writer.WriteStartElement(RssElements.Channel);
    writer.WriteElementString(RssElements.Title, "My Web Site");
    writer.WriteElementString(RssElements.Link, "http://localhost/mywebsite");
    writer.WriteElementString(RssElements.Description, "Latest Articles from My Web Site");
    writer.WriteElementString(RssElements.Copyright, "Copyright (C) My Web Site. All rights reserved.");
    writer.WriteElementString(RssElements.Generator, "My XML RSS Generator");
    writer.WriteStartElement(RssElements.Item);
    writer.WriteElementString(RssElements.Title, " Create and consume RSS Feeds");
    writer.WriteElementString(RssElements.Link, "http://localhost/mywebsite/Articles/displayarticle.aspx?id=242");
    writer.WriteElementString(RssElements.Description, "This article explains how to create and consume RSS feeds.");
    writer.WriteElementString(RssElements.PubDate, "Mon, 04 Sep 2017 12:00:00 AM GMT");
    writer.WriteEndElement();
    writer.WriteEndElement();
    writer.WriteEndElement();
    writer.Close();
    Response.End();
}
```

清单 A-14. 使用 RssWriter 类

代码将`Response`对象的`ContentEncoding`属性设置为 UTF-8（即 ASCII）。同时将`ContentType`属性设置为`text/xml`。这样，浏览器就知道响应是 XML 数据而非 HTML。然后创建`RssWriter`类的新实例，并将`Response`对象的`OutputStream`作为参数传递给`RssWriter`类的构造函数。这样，XML 数据将直接写入响应流。

接着，依次发出 RSS 标签以输出 RSS 源，如前文清单 A-5 所示。注意`RssElements`枚举如何简化了我们的工作。`WriteElementString()`和`WriteStartElement()`等方法大量使用了`RssElements`枚举。写入源后，关闭`RssWriter`实例。最后，调用`Response`对象的`End()`方法，以便将响应流刷新到客户端。

> **注意**：为简单起见，代码中使用了硬编码值。在大多数实际场景中，您将从数据库表中检索标题、URL 和发布日期等数据。

编写代码后运行 Web 窗体，其显示效果应类似于图 A-3。

![A160895_2_En_BookBackmatter_Fig3_HTML.jpg](img/A160895_2_En_BookBackmatter_Fig3_HTML.jpg)

图 A-3. 浏览器中显示的 RSS 源

如您所见，Firefox 已将响应识别为有效的 RSS 源，并以特殊方式显示以便于阅读。如果您查看页面的源代码，将会看到原始的 XML 标记，如图 A-4 所示。

![A160895_2_En_BookBackmatter_Fig4_HTML.jpg](img/A160895_2_En_BookBackmatter_Fig4_HTML.jpg)

图 A-4. RSS 源的原始 XML

这与您从 Web 表单代码隐藏中输出的 RSS 源标记相同。

## 总结

在本附录中，您学习了如何创建 `XmlReader` 和 `XmlWriter` 类的自定义实现。`XmlReader` 和 `XmlWriter` 类是抽象类。要创建自定义读取器和写入器，您需要继承它们并重写各种属性和方法。通过这种方式，您可以轻松地扩展这些类为特定场景提供的开箱即用功能。

## 资源

以下资源将帮助您了解更多关于 XML、.NET Framework 及相关技术的信息。

- W3C XML 规范网站：[`http://www.w3.org/XML`](http://www.w3.org/XML)

- W3C XML Schema 规范网站：[`http://www.w3.org/XML/Schema`](http://www.w3.org/XML/Schema)
- W3C XPath 相关信息网站：[`http://www.w3.org/TR/xpath`](http://www.w3.org/TR/xpath)
- W3C XSL 相关信息网站：[`http://www.w3.org/Style/XSL`](http://www.w3.org/Style/XSL)
- W3C SOAP 规范网站：[`https://www.w3.org/TR/soap`](https://www.w3.org/TR/soap)
- System.Xml 参考：[`https://msdn.microsoft.com/library/system.xml.aspx`](https://msdn.microsoft.com/library/system.xml.aspx)
- .NET/ASP.NET/WCF/Web API：[`https://www.microsoft.com/net`](https://www.microsoft.com/net), [`https://www.asp.net`](https://www.asp.net), [`https://docs.microsoft.com/en-us/dotnet/framework/wcf`](https://docs.microsoft.com/en-us/dotnet/framework/wcf), [`https://docs.microsoft.com/en-us/aspnet/web-api`](https://docs.microsoft.com/en-us/aspnet/web-api)
- 维基百科 — XML 部分：[`http://en.wikipedia.org/wiki/XML`](http://en.wikipedia.org/wiki/XML)
- 作者关于 .NET 和 Web 开发的网站：[`http://www.binaryintellect.net`](http://www.binaryintellect.net)
- XML Notepad — XML 编辑器：[`https://github.com/microsoft/xmlnotepad`](https://github.com/microsoft/xmlnotepad)
- Sandcastle 帮助文件生成器：[`https://github.com/EWSoftware/SHFB`](https://github.com/EWSoftware/SHFB)
- SQLXML 编程：[`https://docs.microsoft.com/en-us/sql/relational-databases/sqlxml/sqlxml-4-0-programming-concepts`](https://docs.microsoft.com/en-us/sql/relational-databases/sqlxml/sqlxml-4-0-programming-concepts)

## 索引

### A

- `Address` 类
- ADO.NET
  - 程序集
  - 连接式数据访问
    - `ExecuteXmlReader()` 方法
  - `DataAdapter` 类，`SqlDataAdapter` 和 `OleDbDataAdapter`
  - `DataRow` 插入
  - `DataSet` 对象
  - 断开式数据访问（参见 断开式数据访问）
  - 命名空间
  - OLEDB 数据提供程序
  - Oracle 数据提供程序
  - `SqlCommand` 和 `OleDbCommand`
  - `SqlConnection` 和 `OleDbConnection`
  - `SqlDataReader` 和 `OleDbDataReader`
  - `SqlParameter` 和 `OleDbParameter`
  - SQL Server 数据提供程序
  - 类型化 `DataSet`
    - 应用程序
    - `DataTable`
    - 声明
    - `EmployeeID` 列
    - `Employees` 表
    - `Fill()` 方法
    - 插入、更新和删除
    - 解决方案资源管理器
    - 工具箱
    - `xsd.exe` 工具
  - 非类型化 `DataSet`
- `AppendChild()` 方法
- ASP.NET
  - Click 事件处理程序
  - 配置系统
    - 应用程序配置文件
    - 计算机配置文件
    - `web.config` 文件（参见 `Web.config` 文件）
  - `_Default` 类
  - `Default.aspx`
  - 定义
  - `DocumentSource` 属性
  - `Employees.xml`
  - 执行
  - `MailMessage`
  - 发送电子邮件
  - 服务器控件
    - 定义
    - 网站创建
  - 站点地图
    - 属性
    - `SiteMapDataSource` 控件
    - `SiteMapPath` 控件
    - 结构
    - Visual Studio
    - `Web.sitemap` 文件
  - `SmtpClient` 类
  - 验证错误
  - Web 窗体设计
  - XML 注释
    - 类库（参见 类库）
    - SHFB
  - XML 数据源控件
    - `Menu` 控件
    - `Navigation.xml` 文件
    - 转换
    - `TreeView` 控件
    - `TreeView DataBindings Editor`
    - `XPath` 表达式
- `Attributes()` 方法
- 作者的网站
- 自动选项

### B

- 面包屑导航
- 企业对企业 (B2B) 应用程序
- `button1_Click()` 方法

### C

- 子节点
- 类库
  - `Calculator` 类
  - `<list>`、`<item>` 和 `<listheader>`
  - 段落
  - 参数