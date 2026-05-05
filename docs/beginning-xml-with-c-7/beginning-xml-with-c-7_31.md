# 排版后的文本

请注意粗体标记。`<xsl:choose>` 元素用于启动 `switch` 语句。每个单独的 `<xsl:when>` 元素用于测试特定条件。在我们的示例中，我们检查 `<notes>` 元素是否包含 `BA`、`BS` 或 `BTS`，并据此输出员工的资质。如果测试失败，则输出 `<xsl:otherwise>` 中的标记。图 6-4 显示了添加了“资质”列的表格。

![A160895_2_En_6_Fig4_HTML.jpg](img/A160895_2_En_6_Fig4_HTML.jpg)

图 6-4. 使用 `<xsl:choose>` 和 `<xsl:when>` 添加的“资质”列

## 转换元素和属性

到目前为止，我们已将 XML 数据转换为 HTML。然而，您可能经常需要将 XML 数据转换为另一种 XML 表示形式。例如，B2B 应用程序可能以 XML 格式电子接收订单。在接收此类订单时，您必须确保源 XML 标记与预期的 XML 标记匹配。如果它们不匹配，您可以应用 XSLT 转换来生成所需的标记。

为了说明 XSLT 转换如何将一种 XML 表示形式转换为另一种，我们将把 `Employees.xml` 转换为另一种 XML 表示形式，如清单 6-7 所示。

```
Nancy
Davolio
(206) 555-9857

Education includes a BA in psychology from Colorado State University in 1970. She also completed "The Art of the Cold Call." Nancy is a member of Toastmasters International.

Andrew
Fuller
(206) 555-9482

Andrew received his BTS commercial in 1974 and a Ph.D. in international marketing from the University of Dallas in 1981. He is fluent in French and Italian and reads German. He joined the company as a sales representative, was promoted to sales manager in January 1992 and to vice president of sales in March 1993. Andrew is a member of the Sales Management Roundtable, the Seattle Chamber of Commerce, and the Pacific Rim Importers Association.

Janet
Leverling
(206) 555-3412

Janet has a BS degree in chemistry from Boston College (1984). She has also completed a certificate program in food retailing management. Janet was hired as a sales associate in 1991 and promoted to sales representative in February 1992.

清单 6-7. 来自 Employees.xml 所需的 XML 标记
```

请注意对 XML 标记所做的几处更改：

*   根节点现在是 `<EMPLOYEES>`，而不是 `<employees>`。
*   每个 `<employee>` 元素都被替换为形如 `E<employeeid>` 的元素——即 `<E1>`、`<E2>` 和 `<E3>`。这意味着元素名称由一个常量部分（`E`）后跟员工 ID 组成。
*   `employeeid` 属性现在变成了 `EMPCODE` 属性。
*   `<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>` 元素现在分别变成了 `<FNAME>`、`<LNAME>`、`<PHONE>` 和 `<REMARKS>`。

实现此转换的 XSLT 样式表如清单 6-8 所示。

```
清单 6-8. 转换 Employees.xml
```

请注意以粗体标记的代码。最顶层的 `<xsl:template>` 元素现在包含 `<EMPLOYEES>` 元素。匹配 `<employee>` 元素的模板执行了一项有趣的工作：`<xsl:element>` 元素用于在结果输出中定义新元素。您可能想知道为什么需要这个元素；毕竟，您可以直接指定新的元素名称（就像我们稍后为 `<FNAME>`、`<LNAME>`、`<PHONE>` 和 `<REMARKS>` 所做的那样）。请注意，我们需要创建一个由 `E` 后跟员工 ID 组成的元素名称。类似这样的操作只能通过使用 `<xsl:element>` 元素来完成。请仔细观察如何通过在大括号中指定动态部分（员工 ID）来形成元素名称。接下来，`<xsl:attribute>` 元素定义了 `EMPCODE` 属性。然后应用 `<firstname>`、`<lastname>`、`<homephone>` 和 `<notes>` 的模板。在每个模板中，新的标记标签与元素的值一起输出。

如果您在 Web 浏览器中打开此文件，可能看不到所需的标记，因为这次输出不是 HTML。Visual Studio IDE 提供了一种查看结果输出的简便方法。在 IDE 中打开 XML 文档（`Employees.xml`），并使用 `xml-stylesheet` 处理指令将最新的样式表应用于该文档。然后从菜单中选择 XML ➤ 启动 XSLT 调试。Visual Studio 会将样式表应用于 XML 文档并显示结果输出。

## XslCompiledTransform 类

到目前为止，我们都是在设计时将 XSLT 样式表附加到 XML 文档。然而，在许多实际情况下，您可能需要以编程方式应用它们。例如，您可能在运行时生成 XML 数据，并希望使用 XSLT 对其进行转换。`XslCompiledTransform` 类正是为这种情况而设计的。`XslCompiledTransform` 类位于 `System.Xml.Xsl` 命名空间中，代表 .NET Framework 的 XSLT 处理器。它编译 XSLT 样式表并执行 XSLT 转换。

`XslCompiledTransform` 类可以接受多种形式的 XML 数据进行转换。同样，`XslCompiledTransform` 生成的输出也可以是多种形式。具体来说，转换的源可以是：

*   一个实现 `IXPathNavigator` 的对象（例如 `XmlNode` 或 `XPathDocument`）
*   一个 `XmlReader`
*   XML 文件的 URL 或路径

转换的输出可以是以下形式：

*   一个 `XmlWriter` 类
*   一个物理磁盘文件
*   一个流（例如 `MemoryStream` 或 `FileStream`）
*   一个继承自 `TextWriter` 抽象类的类的对象（例如 `StringWriter` 或 `StreamWriter`）

## 使用 XslCompiledTransform 执行转换

在本节中，您将学习如何使用 `XslCompiledTransform` 类。您将开发一个如图 6-5 所示的应用程序。

![A160895_2_En_6_Fig5_HTML.jpg](img/A160895_2_En_6_Fig5_HTML.jpg)

图 6-5. 应用 XSLT 转换的应用程序

如图 6-5 所示，该应用程序包含三个文本框，分别用于接受源 XML 文件名、XSLT 样式表文件名和目标 HTML 文件名。单击“转换”按钮执行转换，转换的输出存储在“目标文件”文本框指定的文件中。您还可以通过选中复选框，在成功转换后打开目标文件。清单 6-9 显示了“转换”按钮的 `Click` 事件处理程序。



```csharp
private void button1_Click(object sender, EventArgs e)
{
    if(Path.GetExtension(textBox3.Text)!=".htm" &&
        Path.GetExtension(textBox3.Text)!=".html")
    {
        MessageBox.Show("文件扩展名必须是 .htm 或 .html");
        return;
    }
    XslCompiledTransform xslt = new XslCompiledTransform();
    xslt.Load(textBox2.Text);
    xslt.Transform(textBox1.Text, textBox3.Text);
    if (checkBox1.Checked)
    {
        System.Diagnostics.Process.Start(textBox3.Text);
    }
}
```

**列表 6-9.** 使用 `XslCompiledTransform` 类

请确保导入 `System.Xml.Xsl` 命名空间，因为 `XslCompiledTransform` 类位于其中。请注意以粗体标记的代码。首先，代码创建了 `XslCompiledTransform` 类的一个实例。`XslCompiledTransform` 的 `Load()` 方法接受要应用的 XSLT 样式表的路径，并将其加载以进行转换。然而，实际执行转换的是 `Transform()` 方法，它应用通过 `Load()` 方法加载的样式表。`Transform()` 方法有多个重载；我们使用的这个重载接受两个字符串参数。第一个参数是源 XML 文档的路径，第二个参数是目标文档的路径。转换完成后，结果输出保存在 `Transform()` 方法的第二个参数指定的文件中。最后，通过使用 `Process` 类的 `Start()` 方法，用关联的应用程序（对于 HTML 文件通常是 Web 浏览器）打开该文件。

要测试该应用程序，你可以使用本章前面用过的 `Employees.xml` 和 `Employees.xslt` 文件（参见列表 6-2）。请注意，`Employees.xml` 不再需要包含 `xml-stylesheet` 处理指令。当你提供所有文件名并单击“转换”按钮时，你应该会在指定文件夹中看到生成的 `Employees.html` 文件。`Employees.html` 文件将包含列表 6-10 中所示的 HTML 标记。

```html
<html>
<body>
<table border="1">
<tr>
<td>员工 ID</td>
<td>名字</td>
<td>姓氏</td>
<td>家庭电话</td>
<td>备注</td>
</tr>
<tr>
<td>1</td>
<td>Nancy</td>
<td>Davolio</td>
<td>(206) 555-9857</td>
<td>教育背景包括 1970 年从科罗拉多州立大学获得的心理学学士学位。她还完成了“冷电话的艺术”课程。Nancy 是国际演讲会的成员。</td>
</tr>
<tr>
<td>2</td>
<td>Andrew</td>
<td>Fuller</td>
<td>(206) 555-9482</td>
<td>Andrew 于 1974 年获得商业技术学士学位，并于 1981 年获得达拉斯大学国际营销博士学位。他精通法语和意大利语，并能阅读德语。他以销售代表的身份加入公司，于 1992 年 1 月晋升为销售经理，并于 1993 年 3 月晋升为销售副总裁。Andrew 是销售管理圆桌会议、西雅图商会和环太平洋进口商协会的成员。</td>
</tr>
<tr>
<td>3</td>
<td>Janet</td>
<td>Leverling</td>
<td>(206) 555-3412</td>
<td>Janet 拥有波士顿学院（1984 年）的化学学士学位。她还完成了一个食品零售管理证书课程。Janet 于 1991 年被聘为销售助理，并于 1992 年 2 月晋升为销售代表。</td>
</tr>
</table>
</body>
</html>
```

**列表 6-10.** 应用样式表后的输出

如你所见，源 XML 标记已按照样式表中的指定转换为 HTML 标记。

> **注意：** 在我们的示例中，我们将 XML 标记转换为 HTML 标记。但是，你可以轻松地使用 `XslCompiledTransform` 类将源 XML 转换为另一种 XML 表示形式。

## 向转换传递参数

在列表 6-5 中，你创建了一个样式表，该样式表通过使用 `<xsl:if>` 元素转换单个员工 Nancy 的详细信息。我们 XSLT 的问题在于，我们在样式表中硬编码了 Nancy 这个名字。在实际场景中，这个名字可能来自用户界面元素。因此，有必要让员工的名字作为参数在 XSLT 中被接受，而不是一个固定值。

幸运的是，XSLT 允许你在样式表中声明参数。然后可以在运行时从应用程序中提供这些参数。这些参数的集合由 `XsltArgumentList` 类表示，你可以向此集合中添加单个参数。为了说明 `XsltArgumentList` 的用法，我们将开发一个如图 6-6 所示的应用程序。

![A160895_2_En_6_Fig6_HTML.jpg](img/A160895_2_En_6_Fig6_HTML.jpg)

**图 6-6.** 用于向 XSLT 样式表传递参数的应用程序

该应用程序包含一个用于接受员工名字的文本框。单击“转换”按钮将应用样式表，并将结果输出存储在 HTML 文件中。我们的 XML 文件保持不变（`Employees.xml`）。但是，你需要修改列表 6-5 中的样式表，如列表 6-11 所示。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
<xsl:param name="firstname"/>
<xsl:template match="/">
<html>
<body>
<table border="1">
<tr>
<td>员工 ID</td>
<td>名字</td>
<td>姓氏</td>
<td>家庭电话</td>
<td>备注</td>
</tr>
<xsl:for-each select="Employees/Employee">
<xsl:if test="FirstName=$firstname">
<tr>
<td><xsl:value-of select="EmployeeID"/></td>
<td><xsl:value-of select="FirstName"/></td>
<td><xsl:value-of select="LastName"/></td>
<td><xsl:value-of select="HomePhone"/></td>
<td><xsl:value-of select="Notes"/></td>
</tr>
</xsl:if>
</xsl:for-each>
</table>
</body>
</html>
</xsl:template>
</xsl:stylesheet>
```

**列表 6-11.** 带参数的 XSLT 样式表

请注意以粗体显示的样式表标记。在样式表的顶部，我们通过使用 `<xsl:param>` 元素声明了一个参数。`<xsl:param>` 元素的 `name` 属性指示参数的名称（在我们的示例中是 `firstname`）。为了在 XSLT 中进一步使用此参数，你需要在其前面加上美元符号（`$`）。请注意 `<xsl:if>` 元素的 `firstname` 参数。列表 6-12 显示了在实际转换时传递此参数值的代码。

```csharp
private void button1_Click(object sender, EventArgs e)
{
    string sourcefile = $"{Application.StartupPath}\\employees.xml";
    string xsltfile = $"{Application.StartupPath}\\employees.xslt";
    string destinationfile = $"{Application.StartupPath}\\employees.html";
    FileStream stream = new FileStream(destinationfile, FileMode.Create);
    XslCompiledTransform xslt = new XslCompiledTransform();
    xslt.Load(xsltfile);
    XsltArgumentList arguments = new XsltArgumentList();
    arguments.AddParam("firstname", "", textBox1.Text);
    xslt.Transform(sourcefile, arguments, stream);
    stream.Close();
    if (checkBox1.Checked)
    {
        System.Diagnostics.Process.Start(destinationfile);
    }
}
```

**列表 6-12.** 使用 `XsltArgumentList` 类传递 XSLT 参数

该代码声明了三个字符串变量，分别用于存储源 XML 文件、XSLT 样式表文件和目标 HTML 文件的路径。然后，代码创建一个 `FileStream` 对象，用于写入目标 HTML 文件。此 `FileStream` 对象稍后将传递给 `Transform()` 方法。

接着，创建 `XslCompiledTransform` 类的一个新实例，`Load()` 方法加载 XSLT 样式表。然后到了关键部分。代码创建了 `XsltArgumentList` 类的一个实例，并通过使用其 `AddParam()` 方法向其添加一个参数，该方法接受三个参数：参数名称、命名空间（如果有）和参数值。然后，通过传递我们刚刚创建的 `XsltArgumentList` 对象来调用 `XslCompiledTransform` 的 `Transform()` 方法。这次，我们传递源文件名、参数列表以及一个流，结果输出将写入该流。在我们的例子中，这个流指向 `Employees.html` 文件。转换结束后，流被关闭，新生成的 HTML 文件将显示给用户。

如果你运行该应用程序并提供 `Nancy` 作为参数值，生成的 HTML 文件将类似于列表 6-13。

```html
<html>
<body>
<table border="1">
<tr>
<td>员工 ID</td>
<td>名字</td>
<td>姓氏</td>
<td>家庭电话</td>
<td>备注</td>
</tr>
<tr>
<td>1</td>
<td>Nancy</td>
<td>Davolio</td>
<td>(206) 555-9857</td>
<td>教育背景包括 1970 年从科罗拉多州立大学获得的心理学学士学位。她还完成了“冷电话的艺术”课程。Nancy 是国际演讲会的成员。</td>
</tr>
</table>
</body>
</html>
```

**列表 6-13.** 传递参数后的输出



如您所见，只有一条记录被转换，这表明输出确实是根据参数值进行了过滤。

## 在 XSLT 样式表中使用脚本块

尽管 XSLT 提供了一些编程结构和内置函数，但它本身并非一个功能完备的编程语言。有时，您可能需要执行一些超出 XSLT 能力的操作。例如，您可能希望连接到 SQL Server 数据库并获取一些样式表后续使用的数据，或者您可能需要执行磁盘 IO。为了满足此类需求，`XslCompiledTransform` 允许您在 XSLT 样式表中嵌入脚本。样式表加载后，嵌入的代码会被编译成 Microsoft 中间语言 (MSIL) 并在运行时执行。

我们的 `Employees.xml` 文件存储了 Northwind 数据库中 `Employees` 表的一个信息子集；它只代表了实际表中的四个字段：`firstname`、`lastname`、`homephone` 和 `notes`。假设出于某种原因，您还需要在运行时提取每位员工的出生日期。这意味着我们需要编写一些 ADO.NET 代码来从数据库表中检索 `BirthDate` 列的值。我们将通过在样式表中嵌入一个脚本块来实现这一点。清单 6-14 展示了完整的样式表。

```
Employee Listing

Employee ID
First Name
Last Name
Home Phone
Birth Date
Notes

Listing 6-14.
Embedded Script Blocks in the XSLT Style Sheet
```

请注意以粗体显示的标记。`<xsl:stylesheet>` 元素现在多了两个属性。`xmlns:msxsl` 属性为 `urn:schemas-microsoft-com:xslt` 命名空间定义了 `msxml` 前缀。类似地，`xmlns:myscripts` 属性定义了一个 `myscripts` 前缀。

`<msxml:script>` 块定义了一个或多个在样式表中使用的函数。脚本块的 `language` 属性指明了编码语言（在我们的示例中是 C#）。您的代码可能需要添加对外部程序集的引用，这可以通过使用 `<msxsl:assembly>` 元素来完成。该标签的 `name` 属性指定了程序集的名称（不包括扩展名）。类似地，`<msxml:using>` 标签指定了要导入的命名空间。

实际函数放在一个 `CDATA` 部分中。在我们的示例中，我们定义了一个名为 `GetBirthDate()` 的函数，该函数接受要检索出生日期的员工的 ID，并以 MM/dd/yyyy 格式返回出生日期。该函数的代码连接到 Northwind 数据库，对 `employees` 表执行一个 `SELECT` 查询，并检索出生日期。

> **注意：** 请确保更改数据库连接字符串以适合您的开发环境。

`GetBirthDate()` 函数稍后在样式表中使用 `namespaceprefix: function_name(parameter list)` 语法进行调用。`GetBirthDate()` 函数需要员工 ID，该 ID 通过 `employeeid` 属性（`@employeeid`）作为参数传递。

为了测试我们的新样式表，我们将开发一个如图 6-7 所示的应用程序。

![A160895_2_En_6_Fig7_HTML.jpg](img/A160895_2_En_6_Fig7_HTML.jpg)

图 6-7. 用于测试我们嵌入函数的应用程序

应用程序的用户界面与我之前讨论的相同（见图 6-5）。但是，Transform 按钮内部的代码略有不同。清单 6-15 突出了这些差异。

```
private void button1_Click(object sender, EventArgs e)
{
XsltSettings settings = new XsltSettings();
settings.EnableScript = true;
XslCompiledTransform xslt = new XslCompiledTransform();
xslt.Load(textBox2.Text,settings,null);
xslt.Transform(textBox1.Text, textBox3.Text);
if (checkBox1.Checked)
{
System.Diagnostics.Process.Start(textBox3.Text);
}
}
Listing 6-15.
Enabling Scripting
```

`XsltSettings` 类指定了转换期间要支持的功能。`EnableScript` 属性指示是否启用嵌入的脚本块。`XslCompiledTransform` 类的 `Load()` 方法接受 `XsltSettings` 对象作为其参数之一。如果您运行应用程序并指定三个路径，您将得到如图 6-8 所示的输出。

![A160895_2_En_6_Fig8_HTML.jpg](img/A160895_2_En_6_Fig8_HTML.jpg)

图 6-8. 添加了“出生日期”列的输出

## 使用扩展对象

在样式表中嵌入脚本确实提供了一种便捷的方式来执行超出 XSLT 能力的操作。然而，它并没有提供一个良好的代码重用机制。如果您想在应用程序的其他地方或其他样式表中使用相同的函数，该怎么办？这时，扩展对象就派上用场了。简单来说，扩展对象是样式表外部的对象，它们为样式表提供某些功能。与嵌入的脚本块相比，扩展对象促进了更高的代码重用性，并且更加灵活和易于维护。

为了说明扩展对象的使用，我们将修改之前的示例。首先，我们将 `GetBirthDate()` 函数放在一个名为 `Employee` 的单独类中，而不是将其嵌入样式表。新创建的 `Employee` 类应类似于清单 6-16。

```
class Employee
{
public string GetBirthDate(int employeeid)
{
SqlConnection cnn = new SqlConnection(@"data source=.\sqlexpress;initial ➥
catalog=northwind;integrated security=true");
SqlCommand cmd = new SqlCommand();
cmd.Connection = cnn;
cmd.CommandText = "SELECT birthdate FROM employees WHERE employeeid=@id";
SqlParameter pDOB = new SqlParameter("@id", employeeid);
cmd.Parameters.Add(pDOB);
cnn.Open();
object obj = cmd.ExecuteScalar();
cnn.Close();
DateTime dob = DateTime.Parse(obj.ToString());
return dob.ToString("MM/dd/yyyy");
}
}
Listing 6-16.
Placing the GetBirthDate() Function in a Class
```

函数本身与我们之前使用的相同，但它已被封装在 `Employee` 类中。接下来，您需要修改 Transform 按钮的 `Click` 事件处理程序，使其类似于清单 6-17。

```
private void button1_Click(object sender, EventArgs e)
{
XsltSettings settings = new XsltSettings();
settings.EnableScript = true;
XslCompiledTransform xslt = new XslCompiledTransform();
xslt.Load(textBox2.Text,settings,null);
XsltArgumentList arguments = new XsltArgumentList();
Employee employee = new Employee();
arguments.AddExtensionObject("urn:myscripts", employee);
FileStream stream = new FileStream(textBox3.Text, FileMode.Create);
xslt.Transform(textBox1.Text, arguments,stream);
stream.Close();
if (checkBox1.Checked)
{
System.Diagnostics.Process.Start(textBox3.Text);
}
}
Listing 6-17.
Using Extension Objects
```

请注意以粗体显示的代码。像之前一样使用 `Load()` 方法加载样式表后，它创建了一个 `XsltArgumentList` 类的实例，我们在向样式表传递参数时使用过这个类。然而，这次代码使用了 `XsltArgumentList` 类的 `AddExtensionObject()` 方法。该方法接受命名空间 URI 和扩展对象的一个实例。在我们的例子中，`Employee` 类实例充当扩展对象。在调用 `XslCompiledTransform` 的 `Transform()` 方法时，`XsltArgumentList` 对象被传递给它。如果您现在运行应用程序，应该会得到与上一个示例完全相同的结果。

## 编译 XSLT 样式表

在前面所有的示例中，我们直接使用 XSLT 文件进行转换。如果您要处理许多样式表，则需要在编码时跟踪每一个样式表的名称。您还需要将所有样式表与其他项目文件一起部署。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


幸运的是，.NET Framework 自带了一个命令行 XSLT 编译器 `xsltc.exe`，它可以将一个或多个 XSLT 样式表编译成一个程序集。然后，你可以将所需的样式表加载到 `XslCompiledTransform` 实例中，并将其应用于你的 XML 文档。

为了说明 XSLT 编译器的用法，让我们编译本章前面开发的 `Employees.xslt`。打开一个 Visual Studio 命令提示符，并执行以下命令：

```
xsltc /class:MyStyles.Employees Employees.xslt /out:EmployeeStyles.dll
```

`/class` 开关用于指定结果类的完全限定名称（在我们的示例中是 `MyStyles.Employees`）。XSLT 样式表的名称跟在类名之后。如果要编译多个样式表，可以指定多对类名和样式表名称。`/out` 开关指定输出程序集的名称。你可以在项目中添加对此程序集的引用。

为了使用刚刚创建的程序集，我们将修改图 6-5 中所示的示例。修改后的应用程序如图 6-9 所示。

![A160895_2_En_6_Fig9_HTML.jpg](img/A160895_2_En_6_Fig9_HTML.jpg)

图 6-9. 用于测试已编译样式表的应用程序

该应用程序现在接受代表 XSLT 样式表的类的完全限定类型名称，而不是 XSLT 样式表文件路径。Transform 按钮的 `Click` 事件中的代码现在变为如代码清单 6-18 所示。

```
private void button1_Click(object sender, EventArgs e)
{
if(Path.GetExtension(textBox3.Text) != ".htm" &&
Path.GetExtension(textBox3.Text) != ".html")
{
MessageBox.Show("文件扩展名必须是 .htm 或 .html");
return;
}
XslCompiledTransform xslt = new XslCompiledTransform();
Assembly a = Assembly.Load("EmployeeStyles");
Type t = a.GetType(textBox2.Text);
xslt.Load(t);
xslt.Transform(textBox1.Text, textBox3.Text);
if (checkBox1.Checked)
{
System.Diagnostics.Process.Start(textBox3.Text);
}
}
代码清单 6-18. 使用 XslCompiledTransform 类加载已编译的样式表
```

请注意以粗体标记的代码。该代码使用 `Assembly` 类（`System.Reflection` 命名空间）的 `Load()` 方法来加载我们之前创建的 `EmployeeStyles` 程序集。请记住，你仍然需要在项目中引用 `EmployeeStyles` 程序集。然后，代码获取已编译样式表类的 `Type` 实例。接着，它将此 `Type` 实例传递给 `XslCompiledTransform` 类的 `Load()` 方法。

## 总结

本章让你详细了解了 .NET Framework 中的 XSLT 处理。通过使用 XSLT 样式表，XML 数据可以从一种形式转换为另一种形式。`XslCompiledTransform` 类代表了 .NET Framework 的 XSLT 处理器。它允许你加载样式表并将其应用于源 XML。你还可以在执行转换时，通过使用 `XsltArgumentList` 类来传递参数。`XslCompiledTransform` 类还允许你嵌入脚本块。使用代码的更好方法是创建扩展对象，与嵌入的脚本块相比，它们更灵活且更易于维护。

## 7. ADO.NET 中的 XML

ADO.NET 是一种用于访问和操作数据库的技术。XML 已以多种方式集成到 ADO.NET 中。在本章中，你将了解 ADO.NET 如何利用 XML 的强大功能进行数据表示。具体来说，本章涵盖以下内容：

*   ADO.NET 中 XML 集成概述
*   使用 `SqlDataReader` 和 XML
*   `DataSet` 架构和断开连接的数据访问
*   `DataSet` 中的 XML 集成
*   创建类型化 `DataSet`

### ADO.NET 架构概述

ADO.NET 提供了两种处理数据的方式：

*   连接的数据访问
*   断开连接的数据访问

### 连接的数据访问

在连接的数据访问中，你与数据库建立连接。然后，在处理数据期间，你保持此实时连接。以下是使用连接的数据访问时通常采取的步骤：

1.  与数据库建立连接。
2.  通过已建立的连接打开游标。
3.  遍历游标并处理数据（执行读取、修改和删除操作，甚至进行计算）。
4.  如果有任何更改，则更新数据库。
5.  关闭游标和数据库连接。

此模型的优点是可以实时查看数据库中的更改。但是，不建议将这种方法用于可扩展的应用程序，因为它可能会影响系统的整体性能和可伸缩性。此外，即使 ADO.NET 提供了面向游标的连接数据访问，它也是严格只读和只进的。与可更新的游标相比，这减少了开销并提高了性能。

你通常会在以下情况下使用连接的数据访问：

*   你正在开发始终在线的应用程序。例如，在票务预订应用程序中，必须使用数据库中的最新数据。在这种情况下，连接的数据访问变得必要。
*   你想避免使用离线数据的开销。当你直接对数据库使用查询时，它们自然会绕过断开连接的数据访问技术中涉及的任何中间层。例如，假设你想向最终用户显示一个简单的员工列表。此任务本身不涉及任何处理。在这种情况下使用连接的数据访问当然会提供最佳性能。
*   由于某种原因，你需要游标模型。

`Connection`、`Command` 和 `DataReader` 类用于此类连接的数据访问。你将在后续部分中了解这些类。

### 断开连接的数据访问

许多现代系统需要是分布式和可扩展的。考虑一个执行一些数据库密集型任务的分布式应用程序的示例。一种典型的编程方法是打开与数据库的实时连接，并在与数据库相关的任务进行期间保持该连接。如果用户数量很少，这没问题，但随着用户群的增长，可用的数据库连接变得宝贵。在这种高负载系统中，不建议使用实时连接方法。替代方案是对数据进行离线或断开连接的访问。断开连接的数据访问包括以下步骤：

1.  与数据库建立连接。
2.  获取所需数据并将其存储在某些离线介质中。
3.  关闭数据库连接。
4.  处理获取的数据（执行读取、修改和删除操作，甚至进行计算）。
5.  如果要将对数据所做的更改更新回数据库，则再次打开数据库连接。
6.  如果有任何更改，则更新数据库。
7.  关闭数据库连接。

如你所见，仅在需要时才打开数据库连接。你通常会在以下情况下使用断开连接的数据访问：

*   你的应用程序数据可以批量更新。
*   你的应用程序不需要来自数据库的最新数据。
*   你想跨系统的多个层传递数据。
*   你想将数据从你的应用程序传递到另一个应用程序。
*   你的应用程序数据是通过编程方式生成的，并非来自任何数据源。

这种断开连接的数据访问由 `DataAdapter` 和 `DataSet` 类提供。你将在后续部分中了解有关这些类的更多信息。

### ADO.NET 数据提供程序



