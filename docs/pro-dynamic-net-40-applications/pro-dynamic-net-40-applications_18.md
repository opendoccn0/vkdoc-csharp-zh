# 第 7 章 ■ 报表

本章的目的是向你展示如何在运行时生成动态报表。目标不是展示如何构建一个报表界面来让用户设计自己的报表。这样的任务过于雄心勃勃，最好的方式是为用户提供最终用户报表和商业智能工具，并培训他们如何使用。

通常，像 Crystal Reports 和 SQL Server Reporting Services 这样的传统报表编写工具旨在创建设计时报表。如果你在设计时就知道报表的外观以及它将使用哪些数据字段，你可以布局这种格式，这些工具将很好地发挥作用。然而，由于你关注的是报表开发的数据驱动方面，这些工具可能不是最适合你的方法。在本章中，你将审视每种工具的优缺点，以及如何在数据驱动应用程序中使用它们。

## SQL Server 扩展属性

SQL Server 提供了一项称为扩展属性的功能，你可以使用它向数据对象添加元数据。你可以通过右键单击对象以可视方式完成此操作，如图 7-1 所示。选择选项卡左侧的“扩展属性”条目，你会看到一个简单的数据输入表单，你可以在其中以键/值对关系命名属性并为其输入值。

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 66](img/index-198_1.png)

**图 7-1.** 创建扩展属性

你可以通过`sp_addextendedproperty`存储过程以编程方式完成相同的任务。清单 7-1 中的代码展示了如何向`Employees`表的`PostalCode`列添加扩展属性，该表由架构`dbo`拥有。

**清单 7-1.** 向列添加扩展属性

```
exec sp_addextendedproperty
'Description',
'Zip or Postal Code',
'schema',
'dbo',
'table',
'Employees',
'column',
'PostalCode'
```

要向`Employees`表本身添加描述性属性，你可以使用清单 7-2 中的存储过程调用。

**清单 7-2.** 向表添加扩展属性

```
exec sp_addextendedproperty
'Description',
'List of Employees and Consultants',
'schema',
'dbo',
'table',
```



'Employees',

Null,

Null

该存储过程的语法非常简单，遵循清单 7-3 所示的模式。

**清单 7-3.** `sp_addextendedproperty` 参数

```
exec sp_addextendedproperty
<扩展属性的名称>,
<扩展属性的值>,
'schema',
<架构名称，通常为 'dbo'>,
'table',
<表名称>,
' 在此处填写描述 ',
<列名称>
```

你也可以使用 `sp_updateextendedproperty` 存储过程修改现有的扩展属性。该过程使用与 `sp_addextendedproperty` 相同的参数结构。清单 7-4 展示了一个示例，其中修改了 `Employees` 表的 `Description` 属性。

**清单 7-4.** 修改表的扩展属性

```
exec sp_updateextendedproperty
'Description',
'员工、顾问和临时工列表',
'schema',
'dbo',
'table',
'Employees',
Null,
Null
```

在输入一系列扩展属性后，你需要某种方式来检索它们。这就是 `fn_listextendedproperty` 函数的职责。使用 `fn_listextendedproperty`，你可以检索数据库对象的名称和类型，以及扩展属性的名称和值。例如，以下调用检索 `Employees` 表的扩展属性：

```
SELECT *
FROM fn_listextendedproperty (Null, 'schema', 'dbo',
'table', 'Employees', Null, Null);
```

结果如下所示：

```
Objtype   objname     name        value
TABLE     Employees   Description 员工、顾问和临时工列表
```

检索单个列的扩展属性同样简单：

```
SELECT *
FROM fn_listextendedproperty (Null, 'schema', 'dbo',
'table', 'Employees', 'column', Null);
```

此调用返回的结果如下所示：

```
Objtype   objname     name        value
COLUMN    LastName    Description 姓氏
COLUMN    FirstName   Description 名字
COLUMN    Title       Description 头衔
COLUMN    TitleOfCourtesy Description 称谓
COLUMN    BirthDate   Description 出生日期
COLUMN    HireDate    Description 雇佣日期
COLUMN    PostalCode  Description 邮政编码
```

创建扩展属性固然很好，但这项功能如何实际应用呢？假设你有一个基于 Web 的人员管理应用程序，其中包含一个通用人员报表，可以显示员工姓名以及员工表中存储的数百列信息中的最多十二列。每个用户可能希望创建只包含某些相关信息的自定义报表。一位用户可能希望创建紧急联系人列表，因此请求获取异地联系地址和电话号码。另一位用户可能希望确定空间和资源利用率，并请求获取办公园区内的楼宇、楼层、办公桌、分机号和电子邮件。你可以创建一个显示每位员工每个数据元素的报表，并通过在运行时传入参数来隐藏不需要的列。这种方法显然会很笨拙。相反，你可以为用户提供一个包含所有这些数据元素的 `CheckedListBox`，用户可以选择他们想要的数据元素。这样的界面可能如图 7-2 所示。

**图 7-2.** 用户可选择的数据元素

这个 `CheckedListBox` 可以使用从清单 7-5 所示的存储过程返回的员工表元数据来填充。

> **注意：** 请理解，此例程仅返回已分配扩展属性的列。因此，为此目的使用扩展属性是一种全有或全无的做法。

**清单 7-5.** 检索扩展属性

```
ALTER PROCEDURE [dbo].[spc_GetFieldList]
AS
SELECT * FROM fn_listextendedproperty (Null, 'schema', 'dbo',
'table', 'Employees', 'column', Null);
```

列名（例如 `PostalCode`）被分配给 `ValueMember` 属性，而通俗易懂的名称（例如 `邮政编码`）被分配给 `DisplayMember`。当用户做出选择并单击“运行报表”时，清单 7-6 所示的代码会检索这些值并创建一条 SQL 语句。

**清单 7-6.** 根据用户选择构建 SQL 语句

```
StringBuilder oSQL = new StringBuilder("SELECT ");
// 遍历选中的项并将其添加到列列表中
foreach (object oItem in lstColumns.CheckedItems)
{
    oSQL.Append((oItem).Value);
    oSQL.Append(", ");
}
// 移除末尾的逗号
oSQL.Remove(oSQL.Length - 2, 2);
oSQL.Append(" FROM Employees");
```

生成的 SQL 语句类似于：

```
SELECT LastName, FirstName, BirthDate, PostalCode FROM Employees
```

然后，这些选择可以持久化到 XML 结构中，并存储在数据库的 XML 列中。通过简单遍历 `CheckedItems` 集合（如清单 7-7 所示），你可以为每个用户的选择创建 XML 映射。

**清单 7-7.** 将用户选择存储为 XML

```
XmlDocument oXmlDocument = new XmlDocument();
XmlNode oXMLMainNode;
XmlNode oXMLNode;
XmlAttribute oXmlAttribute;
oXmlDocument.CreateXmlDeclaration("1.0", "UTF-8", null);
oXMLMainNode = oXmlDocument.CreateNode(XmlNodeType.Element,
"Columns", string.Empty);
oXmlDocument.AppendChild(oXMLMainNode);
// 遍历选中的项并将其添加到列列表中
foreach (object oItem in lstColumns.CheckedItems)
{
    oXMLNode = oXmlDocument.CreateNode(XmlNodeType.Element,
    "ColumnName", string.Empty);
    oXMLMainNode.AppendChild(oXMLNode);
    oXmlAttribute = oXmlDocument.CreateAttribute("name");
    oXmlAttribute.Value = ((ListItem)oItem).Value;
    oXMLNode.Attributes.Append(oXmlAttribute);
}
oXmlDocument.Save(@"c:\temp\columns.xml");
```

此代码生成清单 7-8 所示的 XML。

**清单 7-8.** XML 输出

```
<Columns>
    <ColumnName name="LastName" />
    <ColumnName name="FirstName" />
    <ColumnName name="BirthDate" />
    <ColumnName name="HireDate" />
</Columns>
```

现在，你已经为用户提供了列选择功能，并允许他们将所选列持久化到数据库，接下来可以研究可用于动态报表创建的各种导出格式。

## Microsoft Excel

即使在不处理数据驱动应用程序时，我也一直认为，没有比编写良好的存储过程加一份 Excel 副本更好的报表工具了。如果使用得当，报表编写器只是一个数据格式化工具。所有智能（至少在我看来应该）都存储在存储过程或业务类中，它们将原始数据提供给报表工具。存储过程应以数据在报表中呈现的格式提供明细数据，不包括任何总计和小计。它甚至应提供计算列。如果你需要在报表中显示一系列行项目的本年费用和去年费用，并希望显示这两个数据元素之间的百分比变化，存储过程可以为你计算。通常，能在存储过程中完成的工作越多越好。

### 在存储过程中进行格式化

我曾与一位开发人员共事，他采用了一种非常有创意的方法来部署数据驱动报表。他不仅在存储过程中创建了数据集，还在其中建立了显示属性。他通过创建由逗号分隔的视觉设置列表组成的虚拟列名来实现这一点。例如，他会有如下所示的 SQL 语句：

```
SELECT
LastName [姓氏, 1000, B, L],
FirstName [名字, 1000, N, L],
Title [头衔, 1500, N, L],
HireDate [雇佣日期, 600, N, L, MM/DD/YYYY]
FROM Employees
ORDER BY LastName, FirstName
```



这条 SQL 语句会告知报表引擎（以及数据网格）将第一列的标题设置为 `Last Name`，宽度设为 1000 缇，以**粗体**显示（而非普通或斜体），并且数据左对齐。这样一来，如果开发者需要修改视觉属性，只需在存储过程中调整，而无需重新分发新的 EXE 文件。

我喜欢 Microsoft Excel 主要有两个原因。首先，它的单元格与列格式非常适合报表制作。其次，它作为电子表格的本质，使其成为用户进行数据分析的强大交互工具。你可以通过将计算列输出为公式来促进这一点。公式允许汇总值在用户执行“假设分析”时随明细数据的操作而变化，而不是直接显示总计和小计的原始数字。

多年来，客户最常向我提出的需求之一就是在 Microsoft Excel 中创建报表输出。通常，用户只希望报表以 Excel 格式呈现，因为其他格式对他们来说无关紧要。凭借其行与列的架构以及数据分析功能，Excel 是报表交付的天然平台。

你可能考虑使用 Excel 的另一个原因是处理用户选择显示哪些列的报表。由于报表编写工具本质上是在设计时创建报表，你无法预知用户可能需要的所有排列组合。此外，由于你可以完全控制每个单元格的内容，因此可以指定哪些内容以公式形式显示，哪些以原始数据形式显示。

如果你想创建基于服务器的报表解决方案，直接使用 Microsoft Excel 本身生成 XLS 文件并非可行方案。Excel 以及 Microsoft Office 套件中的其他组件仍然需要使用 COM 互操作。尽管 .NET 4.0 提供了许多处理 COM 对象的新功能，尤其是新的动态类型，但它们并非所有人的首选开发工具。Excel 对象模型占用大量内存，且设计初衷是在桌面计算机上单独实例化，而非在服务器上同时实例化数百次。虽然技术上没有障碍阻止你这样做，但该解决方案不具备可扩展性，并且很快就会耗尽服务器内存。简而言之，Excel 从未被设计用于这种方式。此外，如果在使用完毕后不注意清理和销毁对象，残留的 Excel 实例会驻留在内存中，你必须通过任务管理器或重启来销毁它们。Excel 对象也非常缓慢，即使存储过程执行完毕，将信息输出到电子表格中，对于一个包含几千行数据的报表也可能需要几分钟时间。尽管如此，仍有相当多的人采用这种方法。在最近的一次 Microsoft TechEd 大会上，一位演讲者询问有多少人直接在服务器上实例化 Excel，房间里大约 80 人中至少有二十多人举起了手。

[www.it-ebooks.info](http://www.it-ebooks.info)

## 第 7 章 ■ 报表

幸运的是，有两种第三方解决方案专门设计为可扩展的、基于服务器的 Excel 替代品：Syncfusion 的 Essential XlsIO 和 SoftArtisans 的 OfficeWriter for Excel。

两者的对象模型都与 Excel 类似，因此如果你熟悉 VBA 编程，可以很快上手这两种工具。它们也比 Microsoft Excel 快得多；在我进行的计时研究中，这两个产品创建示例电子表格的速度比 Microsoft Excel 快 10 到 100 倍。我将在接下来的章节中介绍这些工具。

## Syncfusion 的 Essential XlsIO

Syncfusion ([www.syncfusion.com](http://www.syncfusion.com)) 的 Essential XlsIO 完全用 .NET 代码（C#）编写，并可选择附带源代码。该产品提供 `PageSetup` 对象、行高设置、分页符、文档属性设置、数据验证、条件格式、批注、富文本、自动筛选、图表、超链接、数据透视表和图像。Essential XlsIO 提供除宏之外的所有功能，但如果模板电子表格中包含宏，它会保留这些宏。清单 7-9 展示了如何创建一个简单的电子表格。

**清单 7-9.** 设置 Syncfusion Essential XlsIO 代码

```
//实例化电子表格创建引擎
oExcelEngine = new ExcelEngine();

//创建工作簿
oWorkBook = oExcelEngine.Excel.Workbooks.Create();

//引用第一个工作表
oWS = oWorkBook.Worksheets[0];

//设置方向和纸张大小
oWS.PageSetup.Orientation = ExcelPageOrientation.Portrait;
oWS.PageSetup.PaperSize = ExcelPaperSize.PaperLetter;

//设置页边距
oWS.PageSetup.LeftMargin = 0.25;
oWS.PageSetup.RightMargin = 0.25;
oWS.PageSetup.TopMargin = 1.25;
oWS.PageSetup.BottomMargin = 1.0;

//设置第一行在每页顶部打印
oWS.PageSetup.PrintTitleRows = "$A$1:$IV$1";

//设置页眉和页脚文本
oWS.PageSetup.LeftFooter = "Page &P of &N\n&D &T";
oWS.PageSetup.CenterHeader = "Sample Report";

//设置列宽
oWS.SetColumnWidth(1, 20);
oWS.SetColumnWidth(2, 10);
```

下载于 WoweBook.com

[www.it-ebooks.info](http://www.it-ebooks.info)

```
//设置工作簿的摘要和自定义文档属性
oWorkBook.BuiltInDocumentProperties.Author = "Essential Essential XlsIO";
oWorkBook.CustomDocumentProperties["Today"].DateTime = DateTime.Today;
```

你需要先实例化电子表格创建引擎，然后像在 Excel 中一样引用现有的工作簿和工作表。`PageSetup` 对象封装了与其 Excel 对应项相同的设置，Essential XlsIO 提供了自己的枚举值来引用诸如 `Orientation` 和 `PaperSize` 等属性。页眉和页脚的设置方式与你预期一致。最后，设置工作簿的摘要和自定义文档属性。清单 7-10 展示了如何用数据源中的数据填充单元格。

**清单 7-10.** 填充单元格

```
//设置列标题
oWS.Range[sRow, 1].Text = "Product";
oWS.Range[sRow, 2].Text = "Sales";

//以粗体、居中、黄色背景显示标题
oWS.Range[sRow, 1, sRow, 2].CellStyle.Color = Color.Yellow;
oWS.Range[sRow, 1, sRow, 2].CellStyle.HorizontalAlignment =
    ExcelHAlign.HAlignCenter;
oWS.Range[sRow, 1, sRow, 2].CellStyle.Font.Bold = true;
sRow++;

//以 DataTable 对象获取示例数据，遍历结果，并将数据写入单元格
oDT = GetData();
foreach(DataRow oDR in oDT.Rows)
{
    oWS.Range[sRow, 1].Text = oDR["Product"].ToString();
    oWS.Range[sRow, 2].Value = oDR["Sales"].ToString();
    sRow++;
}
sRow++;

//通过公式以粗体显示总计行
oWS.Range[sRow, 1].Text = "Grand Total";
oWS.Range[sRow, 2].Formula = "SUM(B2:B" + (sRow - 1).ToString() + ")";
oWS.Range[sRow, 1, sRow, 2].CellStyle.Font.Bold = true;

//格式化 Sales 列
oWS.Range[2, 2, sRow, 2].NumberFormat = "0.00";

oWorkBook.SaveAs(@"c:\temp\sample.xls");
oWorkBook.Close();
```

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 68](img/index-207_1.png)

Essential XlsIO 不是引用单个单元格，而是引用区域。与 Excel 一样，你可以使用区域引用来应用数据格式和单元格属性（如颜色和字体）。你甚至可以使用区域来赋值。此代码生成的电子表格最后一页如图 7-3 所示。

**图 7-3.** Essential XlsIO 生成的电子表格输出

你还可以使用多个辅助方法，例如工作表对象的 `ImportDataTable()` 方法，该方法使得导入 ADO.NET 数据源（如 `Array`、`DataTable`、`DataColumn` 和 `DataView`）比遍历数据源更加容易。



### 使用模板生成报告

除了完全通过代码创建 Excel 报告之外，还可以使用现有的电子表格作为模板来生成报告。通常，使用 Excel GUI 设计报告的外观和感觉更容易，然后在运行时使用 `XlsIO` 动态填充数据。使用这种方法，您还可以在报告中嵌入 `Essential XlsIO` 不直接支持的元素（如宏），但如果这些元素存在于模板电子表格中，则在重新保存时会保留它们。清单 7-11 展示了如何基于模板电子表格生成报告。

**清单 7-11\. 基于电子表格模板的报告**

```
//Instantiate the spreadsheet creation engine
oExcelEngine = new ExcelEngine();

//Create a workbook
oWorkBook = oExcelEngine.Excel.Workbooks.
Open(@"..\..\Data\Template.xls", ExcelOpenType.Automatic);
```

[www.it-ebooks.info](http://www.it-ebooks.info)

**第 7 章 ■ 报告**

```
//Reference the first worksheet
oWS = oWorkBook.Worksheets[0];

//Get sample data
oDT = GetTable();

//Import DataTable into worksheet
oWS.ImportDataTable(oDT,false,2,1,-1,-1,false);

//Display total line via formula in bold
oWS.Range[oDT.Rows.Count+1, 1].Text = "Grand Total";
oWS.Range[oDT.Rows.Count+1, 2].Formula =
"SUM(B2:B" + (oDT.Rows.Count - 1).ToString() + ")";
oWS.Range[oDT.Rows.Count+1, 1, oDT.Rows.Count+1, 2].CellStyle.Font.Bold = true;
```

使用 `Open()` 方法将工作簿加载到内存后，工作簿中的所有元素都可以通过 `Essential XlsIO` API 访问。这使得可以从现有电子表格中读取数据，用户可以在本地机器上进行修改后将其上传回服务器。还可以将电子表格读写到流中，这在某些时候会很方便。保存到流时，服务器上不会生成临时文件。它只需要中等信任的安全设置，因此该流可以部署在共享托管环境和云计算环境（如 Windows Azure）中。

`Essential XlsIO` 还支持另一种基于模板的报告生成变体，最终用户可以设计模板并在其中放置特殊标记，这些标记在运行时会动态替换为数据。

此外，`Essential XlsIO` 可以读写 `SpreadsheetML` 文件（与 Excel 兼容的 XML 文件）、`XLSX` 文件（Excel 2007 的默认文件格式）和 `CSV` 文件，以及默认的 Excel（97-2003）二进制格式。

## SoftArtisans 的 OfficeWriter for Excel

SoftArtisans（[www.softartisans.com](http://www.softartisans.com)）的 `OfficeWriter for Excel` 工具无需实例化 Excel 即可生成原生 Excel 文件（Office 97、2000、XP、2003 和 2007）。对于高请求的 Web 服务器环境，`OfficeWriter` 是一款专为在服务器上生成 Excel 和 Word 文档而设计的精简工具。

该产品有两个版本：企业版和标准版。

企业版中的应用程序对象提供无限数量的电子表格，并具有完整的编程功能，包括数据透视表、VBA、图表和宏。通过编程控制，您可以根据运行时数据或用户请求即时修改报告，从而为应用程序增加灵活性。

标准版保留了模板或现有电子表格中的所有 Excel 功能。由于标准版中对 `OfficeWriter` 应用程序对象的访问有限，因此单元格合并、列和行自动调整等功能在运行时不可用。

清单 7-12 展示了如何使用 `SoftArtisans` 的 `OfficeWriter` 创建电子表格。输出结果与图 7-3 所示相同。如果您曾经使用 VBA 代码创建过电子表格，那么这一切应该都很熟悉。

[www.it-ebooks.info](http://www.it-ebooks.info)

**第 7 章 ■ 报告**

**清单 7-12\. 使用 SoftArtisans 的 OfficeWriter for Excel 创建电子表格**

```
ExcelApplication oExcelApplication;
Workbook oWB;
Worksheet oWS;
GlobalStyle oGlobalStyle;
Area oArea;
DataTable oDT;
int sRow = 0;
```



//创建工作簿

`oExcelApplication = new ExcelApplication();`

`oWB = oExcelApplication.Create();`

//引用第一个工作表

`oWS = oWB.Worksheets[0];`

//设置纸张方向和大小

`oWS.PageSetup.Orientation = PageSetup.PageOrientation.Portrait;`

`oWS.PageSetup.PaperSize = PageSetup.PagePaperSize.Letter;`

//设置页边距

`oWS.PageSetup.LeftMargin = 0.25;`

`oWS.PageSetup.RightMargin = 0.25;`

`oWS.PageSetup.TopMargin = 1.25;`

`oWS.PageSetup.BottomMargin = 1.0;`

`oWS.PageSetup.Zoom = 100;`

//设置第一行在每页顶部打印

`oWS.PageSetup.SetPrintTitleRows(0, 2);`

//设置页眉和页脚文本

`oWS.PageSetup.LeftFooter = "Page &P of &N\n&D &T"; oWS.PageSetup.CenterHeader = "Sample Report";`

//设置列宽

`oWS.GetColumnProperties(0).Width = 100;`

`oWS.GetColumnProperties(1).Width = 50;`

`OfficeWriter` 实例化一个类型为 `ExcelApplication` 的对象，该对象相当于 `Excel.Application`。然后，您可以创建一个新的工作簿并引用该工作簿中的第一个工作表。`PageSetup` 接口与 Excel 的接口非常相似。

您可以通过设置 `Cells` 对象的属性来填充单元格，如清单 7-13 所示。

[www.it-ebooks.info](http://www.it-ebooks.info)

## 第 7 章 ■ 报表

### 清单 7-13. 填充单元格

```
//设置列标题
oWS.Cells[sRow, 0].Value = "Product";
oWS.Cells[sRow, 1].Value = "Sales";

//将标题显示为粗体、居中，并带有黄色背景
oWS.Cells[sRow, 0].Style.BackgroundColor = Color.SystemColor.Yellow;
oWS.Cells[sRow, 0].Style.HorizontalAlignment = Style.HAlign.Center;
oWS.Cells[sRow, 0].Style.Font.Bold = true;
oWS.Cells[sRow, 1].Style.BackgroundColor = Color.SystemColor.Yellow;
oWS.Cells[sRow, 1].Style.HorizontalAlignment = Style.HAlign.Center;
oWS.Cells[sRow, 1].Style.Font.Bold = true;
sRow++;

//获取示例数据，遍历结果，并将数据写入单元格
oDT = GetData();
foreach(DataRow oDR in oDT.Rows)
{
    oWS.Cells[sRow, 0].Value = oDR["Product"].ToString();
    oWS.Cells[sRow, 1].Value = int.Parse(oDR["Sales"].ToString());
    sRow++;
}
sRow++;

//通过公式以粗体显示总计行
oWS.Cells[sRow, 0].Value = "Grand Total";
oWS.Cells[sRow, 1].Formula = "=SUM(B2:B" + (sRow - 1).ToString() + ")";
oWS.Cells[sRow, 0].Style.Font.Bold = true;
oWS.Cells[sRow, 1].Style.Font.Bold = true;

//格式化销售额列
oGlobalStyle = oWB.CreateStyle();
oGlobalStyle.NumberFormat = "0.00";
oArea = oWS.CreateArea(1, 1, sRow, 1);
oArea.SetStyle(oGlobalStyle);

oExcelApplication.Save(oWB, @"c:\temp\sample.xls");
oDT.Dispose();
```

格式化是通过创建一个 `GlobalStyle` 对象并确定样式属性来执行的。在此示例中，它将 `NumberFormat` 设置为 `0.00`，但也可以设置字体和颜色。然后，一个类似于 Excel 中 `Range` 对象的 `Area` 对象，使用 `SetStyle()` 方法将新样式应用于指定区域。

除了创建和格式化电子表格之外，SoftArtisans 还在 Excel 中提供了其热单元格技术。此功能允许您指定动态单元格，这些单元格链接到服务器上的数据源并更新数据源。只需在客户端机器上修改报表，用户就可以将 Excel 用作一个丰富的前端。

凭借在 Web 服务器上检索或更新数据的能力，所有最终用户现在都可以访问同一个集中位置，以获取最新的业务信息。

[www.it-ebooks.info](http://www.it-ebooks.info)

## 第 7 章 ■ 报表

## PDF

Adobe 可移植文档格式 (PDF) 多年来一直是文档分发的标准。

尽管 Adobe Reader 是免费的，并且 Adobe 发布了 PDF 文档的规范，但使用此规范开发自己的输出是一项重大的开发任务。因此，本节将介绍两种可以为您完成此任务的第三方产品：iTextSharp 和 Syncfusion 的 Essential PDF。

虽然您可以直接以 PDF 格式创建报表，但这样做可能有些繁琐。PDF 更常作为导出现有报表的格式，而不是您直接在其中开发的格式。尽管如此，您仍然可以使用这些 PDF 工具直接输出，接下来的部分将告诉您如何操作。



### iTextSharp

`iTextSharp` 是一个开源免费软件库，可从以下网址获取：

[`sourceforge.net/projects/itextsharp/`](http://sourceforge.net/projects/itextsharp/)。该工具由一个名为 `iTextSharp.DLL` 的 .NET 程序集组成。您可以使用 `iTextSharp` 创建自由格式的文本文档、多栏新闻稿，以及几乎任何您能想到的其他内容。清单 7-14 中显示的示例代码演示了如何将 `DataTable` 导出为分栏报告。

**清单 7-14.** 使用 iTextSharp 创建报告

```
Document oDocument = new Document();

PdfWriter oPdfWriter;

PdfPTable oPdfPTable;

oDT = GetData();

oPdfWriter = PdfWriter.GetInstance(oDocument,

new FileStream(@"c:\temp\Chap0101.pdf", FileMode.Create));

//分配处理页面事件的对象实例

oPdfWriter.PageEvent = new PDFPageEvent();

oDocument.Open();

//创建一个 PdfPTable，其列数足以容纳

//DataTable 中的列

oPdfPTable = new PdfPTable(oDT.Columns.Count);

//动态地将数据添加到 PdfPTable

foreach (DataRow oDR in oDT.Rows)

{

foreach (DataColumn oDC in oDT.Columns)

{

oPdfPTable.AddCell(oDR[oDC.ColumnName].ToString());

}

}

//将表格添加到文档对象

oDocument.Add(oPdfPTable);

oDocument.Close();
```

这段代码动态地遍历一个 `DataTable`，并将其内容放入表格的单元格中，该表格随后被渲染到报告中。要处理页眉，您需要创建一个实现 `IPdfPageEvent` 接口的 `PDFPageEvent` 类。该接口导入了一系列方法，用于捕获 PDF 文档创建过程中出现的各种事件。`PDFPageEvent` 类的代码如清单 7-15 所示。

**清单 7-15.** 使用页面事件显示页眉

```
public class PDFPageEvent : IPdfPageEvent

{

private void DisplayHeader(PdfWriter oWriter, Document oDocument)

{

PdfPTable oPdfPTable = new PdfPTable(oDT.Columns.Count);

foreach (DataColumn oDC in oDT.Columns)

{

oPdfPTable.AddCell(oDC.ColumnName.ToString());

}

oDocument.Add(oPdfPTable);

}

public void OnOpenDocument(PdfWriter oWriter, Document oDocument)

{

}

public void OnStartPage(PdfWriter oWriter, Document oDocument)

{

DisplayHeader(oWriter, oDocument);

}

public void OnEndPage(PdfWriter oWriter, Document oDocument)

{

}

public void OnCloseDocument(PdfWriter oWriter, Document oDocument)

{

}

public void OnParagraph(PdfWriter oWriter, Document oDocument,

float paragraphPosition)

{

}

public void OnParagraphEnd(PdfWriter oWriter, Document oDocument,

float paragraphPosition)

{

}

public void OnChapter(PdfWriter oWriter, Document oDocument,

float paragraphPosition, Paragraph title)

{

}

public void OnChapterEnd(PdfWriter oWriter, Document oDocument,

float paragraphPosition)

{

}

public void OnSection(PdfWriter oWriter, Document oDocument,

float paragraphPosition, int depth, Paragraph title)

{

}

public void OnSectionEnd(PdfWriter oWriter, Document oDocument,

float paragraphPosition)

{

}

public void OnGenericTag(PdfWriter oWriter, Document oDocument,

Rectangle rect, string text)

{

}

}
```

在这里，`DisplayHeader()` 方法在每页顶部输出一个表格。它不显示数据，而是显示列名。这段代码生成了图 7-4 所示的报告。

![Image 69](img/index-214_1.png)

**图 7-4.** iTextSharp 报告输出

### Syncfusion 的 Essential PDF

Syncfusion 的 Essential PDF ([www.syncfusion.com](http://www.syncfusion.com)) 既可以作为独立工具分发，也可以与其 Essential BackOffice Studio 捆绑销售。与 `iTextSharp` 不同，它附带完整的文档和技术支持。而且，正如您对许可产品的期望，它拥有更多功能。

要在 PDF 中动态显示 `DataTable`，您可以使用 `PdfLightTable` 对象，该对象正是为此目的而设计的。清单 7-16 中显示的代码在 Essential PDF 中执行的任务，与清单 7-14 中的代码使用 `iTextSharp` 执行的任务相同。



### 列表 7-16. 在 Syncfusion 的 Essential PDF 中显示 DataTable

```csharp
PdfDocument oPdfDocument = new PdfDocument();
PdfPage oPdfPage = oPdfDocument.Pages.Add();
PdfLightTable oPdfLightTable = new PdfLightTable();
PdfLayoutFormat oPdfLayoutFormat = new PdfLayoutFormat();

//获取数据
oPdfLightTable.DataSource = GetData();

//动态添加表头...
oPdfLightTable.Style.ShowHeader = true;
//由列名组成...
oPdfLightTable.Style.HeaderSource = PdfHeaderSource.ColumnCaptions;
//并在每一页重复显示
oPdfLightTable.Style.RepeatHeader = true;

//设置布局属性
oPdfLayoutFormat.Break = PdfLayoutBreakType.FitElement;

//绘制表格
oPdfLightTable.Draw(oPdfPage, new PointF(0, 10), oPdfLayoutFormat);

//保存到磁盘
oPdfDocument.Save("Sample.pdf");
System.Diagnostics.Process.Start("Sample.pdf");
```

这段代码显示了图 7-5 中的报表。如你所见，它与 iTextSharp 生成的报表相同。

**图 7-5.** Syncfusion 的 PDF 报表输出

---

## SAP/Business Objects：Crystal Reports

Crystal Reports 仍然是报表领域的巨无霸。它自 1991 年就已存在，目前已是第十三个版本。Crystal Reports 有一个名为报表应用服务器（RAS）的 SDK，允许你在运行时创建报表。有两种类型的 RAS SDK 模型可用。一种随 Crystal Reports 2008 高级版一起提供，称为*非托管 RAS*，另一种随 BusinessObjects Enterprise XI 一起提供，称为*托管 RAS*。非托管指的是编程语言直接访问磁盘上的 Crystal 报表文件。托管指的是在服务器产品的 InfoStore 仓库中管理的报表。对企业对象模型的详细分析超出了本书的范围，因此本节重点介绍非托管 RAS。对于托管 RAS，我建议你参考我之前在 Apress 出版的书籍《Pro Crystal Enterprise/BusinessObjects XI Programming》。

### 嵌入式报表与非嵌入式报表

当你使用随 Visual Studio 一起提供的 Crystal Reports 版本开发报表时，你可以选择创建单独的 RPT 文件，或者将报表直接嵌入到编译后的应用程序中。

直接嵌入报表的优点是，.NET 会为你创建一个类包装器来与报表交互，你不再需要以编程方式处理磁盘文件。报表本身嵌入在编译后的应用程序程序集中，不作为单独的 RPT 文件存在。

这种方法的缺点是，每次你想要更新报表时，都需要重新编译并分发一个 EXE 文件，而不仅仅是单独的 RPT 文件。此外，通过公司的变更控制流程获取单个 RPT 文件并将其安装到生产服务器上，通常比推送一个完整的 EXE 文件要容易得多。

### 动态 Crystal Reports

有两种动态创建 Crystal 报表的方法：使用预设列和使用 Crystal SDK。两者各有优缺点，你将在以下小节中了解。

#### 预设列

使用预设列是创建数据驱动型 Crystal 报表的较简单方法，但也较为粗糙。通过创建一个报表文件并将其绑定到一个类型化的 `DataSet`（例如，包含十个列），你可以绑定用户选择的至多十个数据元素。你还需要创建十个参数字段作为列标题。`DataSet` 列和参数字段都使用一致的名称，例如 `DColumn1`、`DColumn2`……`DColumnn`。然后，使用列表 7-17 中的代码，你可以使用 SQL 虚拟列名返回一个结果集，其中列被命名为 `DColumn1`、`DColumn2`……`DColumnn`。

### 列表 7-17. 使用预设列的动态 Crystal Reports

```csharp
private string DynamicCrystalReports()
{
    DynamicCrystalReport oDynamicCrystalReport;
    ParameterFields oParameterFields;
```



`ParameterField oParameterField;`

`ParameterDiscreteValue oParameterDiscreteValue;`

[www.it-ebooks.info](http://www.it-ebooks.info)

## 第 7 章 ■ 报表

`StringBuilder oSQL = new StringBuilder("SELECT ");`

`DataSet1 oDS = new DataSet1();`

`SqlConnection oSqlConnection;`

`SqlDataAdapter oSqlDataAdapter;`

`SqlCommand oSqlCommand;`

`int iColumn = 1;`

`int iColCnt = 1;`

`oDynamicCrystalReport = new DynamicCrystalReport();`

`oParameterFields = new ParameterFields();`

```csharp
//为所选字段的参数对象分配描述文本。
//iColumn 变量根据名称按顺序分配参数。
foreach (object oItem in lstColumns.CheckedItems)
{
    oParameterField = new ParameterField();
    oParameterField.Name = "DataColumn" + iColumn.ToString();
    oParameterDiscreteValue = new ParameterDiscreteValue();
    oParameterDiscreteValue.Value = ((ListItem)oItem).Text;
    oParameterField.CurrentValues.Add(oParameterDiscreteValue);
    oParameterFields.Add(oParameterField);
    oSQL.Append(((ListItem)oItem).Value + " AS DColumn" + iColumn.ToString()); oSQL.Append(", ");
    iColumn++;
}

//此报表中有 10 个硬编码列。为未使用的列在标题字段中放置一个空字符串。
iColCnt = oDynamicCrystalReport.ParameterFields.Count;
for (int i = iColumn; i <= iColCnt; i++)
{
    oParameterField = new ParameterField();
    oParameterField.Name = "DataColumn" + iColumn.ToString();
    oParameterDiscreteValue = new ParameterDiscreteValue();
    oParameterDiscreteValue.Value = string.Empty;
    oParameterField.CurrentValues.Add(oParameterDiscreteValue);
    oParameterFields.Add(oParameterField);
    iColumn++;
}

//传入包含 10 个命名参数对象的集合
crystalReportViewer1.ParameterFieldInfo = oParameterFields;
```

[www.it-ebooks.info](http://www.it-ebooks.info)

## 第 7 章 ■ 报表

```csharp
//去掉末尾的逗号
oSQL.Remove(oSQL.Length - 2, 2);
oSQL.Append(" FROM Employees");

//执行 SQL
oSqlConnection = new
SqlConnection("Data Source=SETON-NOTEBOOK; "+
"Initial catalog=Northwind;"+
"Integrated security=SSPI;Persist security info=False");
oSqlConnection.Open();
oSqlDataAdapter = new SqlDataAdapter();
oSqlCommand = new SqlCommand();
oSqlCommand.CommandText = oSQL.ToString();
oSqlCommand.Connection = oSqlConnection;
oSqlDataAdapter.SelectCommand = oSqlCommand;

//确保表名与 DataSet1.Designer.cs 中使用的表名匹配。
//DataTable1 是默认名称。如果命名不正确，标题会显示，但报表数据不会显示。
oSqlDataAdapter.Fill(oDS, "DataTable1");

//将 DataTable 分配给报表
oDynamicCrystalReport.SetDataSource(oDS);
crystalReportViewer1.ReportSource = oDynamicCrystalReport;
return oSQL.ToString();
}
```

结果如图 7-6 所示。

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 71](img/index-219_1.png)

## 第 7 章 ■ 报表

**图 7-6.** Crystal Reports 输出

### 使用 Crystal SDK

如果你使用的是 Crystal Reports 2008，你也可以通过其 SDK 的对象模型创建报表。例如，就像在 Word 或 Excel VBA 中一样，任何你可以在设计器界面中用 Crystal Reports 完成的操作，也都可以通过 SDK 以编程方式实现。使用上一节中所示的相同界面，你可以使用清单 7-18 中的代码构建报表。

**清单 7-18.** 使用 SDK 的动态 Crystal 报表

```csharp
CrystalDecisions.CrystalReports.Engine.ReportDocument oReportDocument;
ISCDReportClientDocument oReportClientDocument;
Section oSection;
FontColor oDetailHeaderTextFont;
FontColor oDetailHeaderFieldFont;
System.Data.DataSet oDS;
string szSQL;
int iLeft = 10;
int iTop = 1;
int iWidth = 2000;
```

[www.it-ebooks.info](http://www.it-ebooks.info)

## 第 7 章 ■ 报表

```csharp
int iHeight = 200;

//定义字体对象
oDetailHeaderTextFont = CreateFont("Arial", 10, false, true,
false, false, System.Drawing.Color.Black);
oDetailHeaderFieldFont = CreateFont("Arial", 10, false, false,
false, false, System.Drawing.Color.Black);

//创建一个新的 ReportDocument
oReportDocument = new CrystalDecisions.CrystalReports.Engine.ReportDocument();

//访问 ReportDocument 中的 ReportClientDocument
```


```csharp
oReportClientDocument = oReportDocument.ReportClientDocument;

//创建新的报表文档
oReportClientDocument.New();

//遍历选中的列，构建 SQL 字符串
szSQL = BuildSQL();

//向报表添加数据源。这是必要的，以便在添加字段对象时数据结构可用。
oDS = AddTable(oReportClientDocument, szConnectString, szSQL);

//遍历选中的列
foreach (object oItem in lstColumns.CheckedItems)
{
    //获取页眉节的引用
    oSection = oReportClientDocument.ReportDefinition.PageHeaderArea.Sections[0];

    //添加文本对象作为列标题
    AddTextField(oReportClientDocument, oSection, oDetailHeaderTextFont,
        CrAlignmentEnum.crAlignmentLeft, ((ListItem)oItem).Text,
        iLeft, iTop, iWidth, iHeight);

    //获取报表明细节的引用
    oSection = oReportClientDocument.ReportDefinition.DetailArea.Sections[0];

    //添加绑定到数据源列的数据字段
    AddField(oReportClientDocument, oSection, oDetailHeaderFieldFont,
        CrAlignmentEnum.crAlignmentLeft, "Table", ((ListItem)oItem).Value,
        iLeft, iTop, iWidth, iHeight);

    iLeft += (iWidth + 20);
}

oReportDocument.SetDataSource(oDS);
crystalReportViewer1.ReportSource = oReportDocument;
```

这段代码遍历用户选中的列，创建仅提取这些数据的 SQL 语句，实例化一个报表对象，向其中添加列标题和数据列，设置数据源，并在 Crystal 报表查看器中显示。此报表无需持久化到磁盘。如果需要，可以使用清单 7-19 所示的代码。

**清单 7-19.** 将动态创建的报表写入磁盘文件

```csharp
object oTarget = @"c:\temp";
oReportClientDocument.SaveAs(@"myreport.rpt", ref oTarget,
    ((int)CdReportClientDocumentSaveAsOptionsEnum.
    cdReportClientDocumentSaveAsOverwriteExisting));
oReportDocument.Load(@"c:\temp\myreport.rpt");
```

由于 SQL 是在运行时生成的，可以使用清单 7-20 所示的代码将其绑定到报表对象。在流程开始时执行此操作是必要的，以便在添加数据列时，数据结构对报表可用。

**清单 7-20.** `AddTable()` 方法

```csharp
private System.Data.DataSet AddTable(ISCDReportClientDocument oReportClientDocument,
    string szConnectString,
    string szSQL)
{
    SqlDatabase oSqlDatabase = new SqlDatabase(szConnectString);
    ISCRDataSet oISCRDataSet;
    System.Data.DataSet oDS;

    using (DbCommand oDbCommand = oSqlDatabase.GetSqlStringCommand(szSQL))
    {
        oDS = oSqlDatabase.ExecuteDataSet(oDbCommand);
    }

    oISCRDataSet = CrystalDecisions.ReportAppServer.
        DataSetConversion.DataSetConverter.Convert(oDS);
    oReportClientDocument.DatabaseController.AddDataSource(oISCRDataSet);

    return oDS;
}
```

使用清单 7-21 所示的 `AddField()` 方法逐个添加数据字段。

**清单 7-21.** `AddField()` 方法

```csharp
private void AddField(ISCDReportClientDocument oReportClientDocument,
    Section oSection,
    FontColor oFontColor,
    CrAlignmentEnum sAlignmentEnum,
    string szTableName,
    string szFieldName,
    int iLeft,
    int iTop,
    int iWidth,
    int iHeight)
{
    ISCRTable oISCRTable;
    ISCRField oField;
    ISCRReportObject oISCRReportObject;
    FieldObject oFieldObject;
    CrystalDecisions.ReportAppServer.DataDefModel.Table oTable;

    oISCRTable = oReportClientDocument.Database.
        Tables.FindTableByAlias(szTableName);

    //提取表或存储过程，并将其转换为 Table 对象
    oTable = ((CrystalDecisions.ReportAppServer.DataDefModel.Table)oISCRTable);

    //将此字段引用转换为 Field 对象
    oField = ((Field)oTable.DataFields.FindField(szFieldName,
        CrFieldDisplayNameTypeEnum.crFieldDisplayNameName,
        CrystalDecisions.ReportAppServer.DataDefModel.
        CeLocale.ceLocaleUserDefault));

    //实例化 FieldObject 并设置属性
    //在页面上显示数据和位置。
    oFieldObject = new FieldObject();
    oFieldObject.Kind = CrReportObjectKindEnum.crReportObjectKindField;
```


`oFieldObject.DataSource = oField.FormulaForm;`

`oFieldObject.Left = iLeft;`

`oFieldObject.Top = iTop;`

`oFieldObject.Width = iWidth;`

`oFieldObject.Height = iHeight;`

`oFieldObject.FieldValueType = oField.Type;`

`oFieldObject.FontColor = oFontColor;`

`oFieldObject.Format.HorizontalAlignment = sAlignmentEnum;`

[www.it-ebooks.info](http://www.it-ebooks.info)

