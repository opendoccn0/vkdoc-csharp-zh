# 编写模板查询

在前面的示例中，我们直接在代码中指定了 `SELECT` 查询。对此也有另一种选择：你可以将查询存储在 XML 文件中，并将该 XML 文件的路径指定为 `SqlXmlCommand` 类的 `CommandText`。这些 XML 文件被称为 XML 模板。该 XML 文件的结构如清单 11-25 所示。

```xml
SELECT EmployeeID,FirstName,LastName FROM Employees
WHERE employeeid>@Empid FOR XML AUTO

清单 11-25.
创建 XML 模板
```

根元素 `<ROOT>` 是用户自定义的元素，但命名空间 `urn:schemas-microsoft-com:xml-sql` 是必需的。`<ROOT>` 元素包含一个可选部分 `<sql:header>`，用于定义查询所使用的参数（如果有的话）。每个参数通过使用 `<sql:param>` 元素来指定。`<sql:param>` 元素的 `name` 属性表示参数的名称，而参数的值存储在 `<sql:param>` 和 `</sql:param>` 标签之间。实际的查询存储在 `<sql:query>` 部分中。查询通过在参数名称前加上 `@` 符号来使用该参数。

要使用这个 XML 模板文件，你需要创建一个如图 11-7 所示的应用程序。

![A160895_2_En_11_Fig7_HTML.jpg](img/A160895_2_En_11_Fig7_HTML.jpg)

图 11-7. 演示 XML 模板使用的应用程序

该应用程序包含一个 `DataGridView`，用于显示 `Employees` 表中的所有记录。窗体的 `Load` 事件包含了使用 XML 模板所需的所有代码（参见清单 11-26）。

```csharp
private void Form1_Load(object sender, EventArgs e)
{
string strConn =
@"Provider=SQLOLEDB;server=.\sqlexpress;database=northwind;integrated ➥
security=SSPI";
SqlXmlCommand cmd = new SqlXmlCommand(strConn);
cmd.CommandType = SqlXmlCommandType.TemplateFile;
cmd.CommandText = $"{Application.StartupPath}\\querytemplate.xml";
DataSet ds = new DataSet();
SqlXmlAdapter da = new SqlXmlAdapter(cmd);
da.Fill(ds);
dataGridView1.DataSource = ds.Tables[0].DefaultView;
}
清单 11-26.
使用 XML 模板
```

请注意用粗体标记的代码。这次，`SqlXmlCommand` 类的 `CommandType` 属性被设置为 `TemplateFile`。这表明 `CommandText` 属性将指定 XML 模板文件的路径。然后，`CommandText` 属性被设置为我们刚刚在清单 11-25 中创建的 XML 模板文件的路径。`SqlXmlAdapter` 的实例像之前一样用于填充 `DataSet`。最后，`DataSet` 被绑定到 `DataGridView` 控件。