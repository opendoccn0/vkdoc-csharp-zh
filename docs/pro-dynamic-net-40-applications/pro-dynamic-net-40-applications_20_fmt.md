# 第 7 章 ■ 报表

## 代码清单 7-23 RDL 代码片段

```xml
<TableRow>
  <TableCells>
    <TableCell>
      <ReportItems>
        <Textbox Name="LastName_Header">
          <Value>Last Name</Value>
          <CanGrow>true</CanGrow>
          <UserSort>
            <SortExpression>=Fields!LastName.Value</SortExpression>
            <SortExpressionScope>table_Employee</SortExpressionScope>
          </UserSort>
          <Style>
            <Color>White</Color>
            <BackgroundColor>#528ae7</BackgroundColor>
            <FontSize>8pt</FontSize>
            <PaddingLeft>2pt</PaddingLeft>
            <PaddingRight>2pt</PaddingRight>
            <PaddingTop>2pt</PaddingTop>
            <PaddingBottom>2pt</PaddingBottom>
            <BorderColor>
              <Default>#c0c0c0</Default>
            </BorderColor>
            <BorderStyle>
              <Default>Solid</Default>
            </BorderStyle>
            <FontFamily>Tahoma</FontFamily>
            <FontWeight>Bold</FontWeight>
            <Language>en-US</Language>
          </Style>
        </Textbox>
      </ReportItems>
    </TableCell>
  </TableCells>
</TableRow>
```

如你所见，这是纯 `XML` 格式。你可以将任意报表的 `RDL` 保存为带有 `XML` 扩展名的文件，并使用你喜欢的网页浏览器更好地查看它。如果你允许用户动态构建简单的列式报表，那么围绕 `RDL` 封装方法并非难事。对于更复杂的情况，你需要查阅 `RDL` 规范，该规范可在[`www.microsoft.com/downloads/details.aspx?FamilyID=2A20C7AF-52E8-4882-BD24-9479B3C7517D&displaylang=en`](http://www.microsoft.com/downloads/details.aspx?FamilyID=2A20C7AF-52E8-4882-BD24-9479B3C7517D&displaylang=en)找到。

> **注意：** 尽管曾有讨论称 `SQL Server 2008` 将提供 `RDL` 对象模型，但最终并未实现。`RDL` 对象模型（`RDLOM`）确实存在于`Microsoft.ReportingServices.RdlObjectModel.dll`程序集中，但微软并不支持开发者直接使用它。Teo Lachev 在其著作`Applied Microsoft SQL Server 2008 Reporting Services`（Prologika Press 出版）中讨论了如何利用该对象模型。你可以在书中学习如何为 `RDLOM` 创建包装类，但需要提前说明，这是一项不小的工程。此外，也无法保证它能与未来版本兼容。

### 动态 RDL

创建动态 `SQL Server Reporting Services` 报表的一种方案是使用名为 `Dynamic RDL` 的第三方库，你可以在[www.dynamicrdl.com](http://www.dynamicrdl.com)网站上找到它。该工具提供了上一节所述的 `RDL` 对象模型的类包装。`Dynamic RDL` 对象会自动转换为基于 `XML` 的 `RDL` 表示形式，因此你无需手动创建和验证 `RDL`。假设你根据用户选择构建了以下 `SQL` 语句：

```sql
SELECT LastName, FirstName
FROM Employees
ORDER BY LastName, FirstName
```

`Dynamic RDL` 提供的对象包装器允许你根据此 `SQL` 动态创建 `SSRS` 报表。在以下代码示例中，你将看到如何设置动态报表。

代码清单 7-24 设置了对象变量，并展示了如何提取报表数据。除了 `SQL` 之外，你需要的唯一其他参数是连接字符串。

## 代码清单 7-24 将报表连接到数据源

```csharp
Report oReport;
ReportItemsType oReportItemsType;
TableType oTableType;
StyleType oTitleStyle;
StyleType oHeaderStyle;
StyleType oDetailsStyle;
TableRowsType oTableRowsType;
TableRowType oTableRowType;
TableCellType oTableCellType;

// 从动态 SQL 中派生 DataSet 列名的列表
IList<string> oColumnList = base.GetQueryFieldNames(szSQL, szConnect);

// 实例化报表对象并设置宽度
oReport = new Report { Width = oColumnList.Count + "in" };

// 连接到数据源
oReport.DataSources = new DataSourcesType { DataSource = new DataSourceType[1] };
oReport.DataSources.DataSource[0] =
    new DataSourceType { Name = "NorthWind",
        ConnectionProperties = new ConnectionPropertiesType() };
oReport.DataSources.DataSource[0].ConnectionProperties.ConnectString = szConnect;
oReport.DataSources.DataSource[0].ConnectionProperties.DataProvider = "SQL";

// 执行 SQL 并返回一个 DataSet
oReport.DataSets = new DataSetsType { DataSet = base.CreateDataSet(szSQL, "NorthWind", "DataSet", szConnect) };
```

清单 7-25 展示了跨列的主表头的页面设置和创建过程。它还说明了如何实例化作为报表详细信息容器的 `TableType` 对象。报表中的每一列都设置为标准宽度。

### 清单 7-25. 执行页面和表格设置

# 动态报表生成代码示例

## 清单 7-26. 设置详细信息部分

```csharp
// 执行页面设置
oReport.LeftMargin = "0.5in";
oReport.RightMargin = "0.5in";
oReport.TopMargin = "0.5in";
oReport.BottomMargin = "0.5in";
oReport.PageWidth = (oColumnList.Count * COLUMN_WIDTH + 1) + "in";
oReport.InteractiveWidth = (oColumnList.Count * COLUMN_WIDTH + 1) + "in";

// 主体
oReport.Body = new BodyType { Height = "0.5in" };

// 报表项
oReportItemsType = new ReportItemsType();
oReport.Body.ReportItems = oReportItemsType;

// 设置一个表格
oTableType = new TableType();
oTableType.Name = "Table1";
oTableType.KeepTogether = true;
oTableType.DataSetName = "DataSet";
oTableType.Top = "0.0in";
oReportItemsType.Table = oTableType;

// ...并动态定义表格的列
oTableType.TableColumns = new TableColumnsType();
oTableType.TableColumns.TableColumn = new TableColumnType[oColumnList.Count];
for (int i = 0; i < oColumnList.Count; i++)
{
    oTableType.TableColumns.TableColumn[i] = new TableColumnType();
    oTableType.TableColumns.TableColumn[i].Width = COLUMN_WIDTH + "in";
}
```

`oTitleStyle = new StyleType { FontSize = "12pt", FontWeight = "Bold", TextAlign = "Center" };`

`oHeaderStyle = new StyleType { BackgroundColor = "SteelBlue", Color = "White", FontWeight = "Bold" };`

```csharp
// 创建一个表头
oTableType.Header = new HeaderType();
oTableType.Header.RepeatOnNewPage = true;
oTableRowsType = new TableRowsType();
oTableType.Header.TableRows = oTableRowsType;
oTableRowsType.TableRow = new TableRowType[2];

// 创建一个跨列的表头
oTableRowType = new TableRowType();
oTableRowsType.TableRow[0] = oTableRowType;
oTableRowType.Height = "0.3in";
oTableRowType.TableCells = new TableCellsType { TableCell = new TableCellType[1] { new TableCellType() } };
oTableRowType.TableCells.TableCell[0].ColSpan = (uint)oColumnList.Count;
oTableRowType.TableCells.TableCell[0].ReportItems = new ReportItemsType { Textbox = CreateTextBox("TextBoxTitle", true, true, oTitleStyle, "动态报表") };
```

清单 7-26 中的代码展示了如何遍历 `DataSet`、创建各个列标题，然后用数据填充各列。可以看到，这段代码生成了一个由 SSRS 执行的模板。与之前的 Excel 示例不同，这里并非用数据填充每一行中的每一个单元格。

```csharp
// 创建各个列标题
oTableRowType = new TableRowType();
oTableRowsType.TableRow[1] = oTableRowType;
oTableRowType.Height = "0.25in";
oTableRowType.TableCells = new TableCellsType { TableCell = new TableCellType[oColumnList.Count] };

for (int i = 0; i < oColumnList.Count; i++)
{
    oTableCellType = new TableCellType();
    oTableRowType.TableCells.TableCell[i] = oTableCellType;
    oTableCellType.ReportItems = new ReportItemsType { Textbox = CreateTextBox("TextBoxHeader" + i, true, true, oHeaderStyle, oColumnList[i]) };
    oTableCellType.ReportItems.Textbox.Width = COLUMN_WIDTH + "in";
}

// 遍历 DataSet 并填充报表的详细信息部分
oDetailsStyle = new StyleType { FontSize = "9pt" };
oTableType.Details = new DetailsType();
oTableRowsType = new TableRowsType();
oTableType.Details.TableRows = oTableRowsType;
oTableRowsType.TableRow = new TableRowType[1];
oTableRowType = new TableRowType();
oTableRowsType.TableRow[0] = oTableRowType;
oTableRowType.Height = "0.2in";
oTableRowType.TableCells = ...
```

```csharp
new TableCellsType { TableCell = new TableCellType[oColumnList.Count] };

for (int i = 0; i < oColumnList.Count; i++)
{
    oTableCellType = new TableCellType();
    oTableRowType.TableCells.TableCell[i] = oTableCellType;
    oTableCellType.ReportItems =
        new ReportItemsType { Textbox = CreateTextBox("TextBoxDetails" + i, true,
            true,
            oDetailsStyle,
            "=Fields!" + oColumnList[i] + ".Value") };
    oTableCellType.ReportItems.Textbox.Width = COLUMN_WIDTH + "in";
}
```

## 清单 7-27. 提取数据并将其绑定到报表

创建报表模板对象后，需要数据来填充它。清单 7-27 所示的代码执行 SQL 语句，将其绑定到报表，并在本地处理模式下显示其 `ReportViewer` 控件。

```csharp
using (SqlConnection oSqlConnection =
    new SqlConnection(szConnectString))
{
    using (SqlCommand oSqlCommand = new SqlCommand(szSQL, oSqlConnection))
    {
        using (SqlDataAdapter oSqlDataAdapter = new SqlDataAdapter(oSqlCommand))
        {
            oDS = new DataSet("DataSet");
            oSqlDataAdapter.Fill(oDS);

            using (MemoryStream oMemoryStream = new MemoryStream())
            {
                oXmlSerializer = new XmlSerializer(typeof(Report));
                // 将报表序列化到 MemoryStream 中
                oXmlSerializer.Serialize(oMemoryStream, oReport);
                bytes = oMemoryStream.ToArray();
                // 编码确保为报表加载格式正确的 XML 文档。
                oUTF8Encoding = new System.Text.UTF8Encoding();
                using (StringReader oStringReader =
                    new StringReader(oUTF8Encoding.GetString(bytes)))
                {
                    ReportViewer.LocalReport.LoadReportDefinition(oStringReader);
                    ReportViewer.LocalReport.DataSources.Add(
                        new ReportDataSource("DataSet", oDS.Tables[0]));
                }
            }
        }
    }
}
```

如果尝试使用列别名（例如 `LastName AS [Last Name]`）来获得更好的列标题，则会收到错误，提示 SSRS 数据集字段名称必须符合 CLS 规范。因此，不能使用空格。你需要向主方法传递另一个参数，该参数包含查询中使用的列名与报表标题之间的映射。一个实现 `IDictionary` 接口的类可以很好地处理名称-值对。你可以在 [`www.dynamicrdl.com/download/Dynamic.Rdl.Samples.zip`](http://www.dynamicrdl.com/download/Dynamic.Rdl.Samples.zip) 找到更多关于如何使用 Dynamic Rdl 的示例。

## 总结

本章介绍了如何创建数据驱动报表。我们探讨了 Microsoft Excel 的功能以及如何创建 PDF 文件。还研究了市场上两种最流行的报表工具：Crystal Reports 和 SQL Server Reporting Services。接下来，你将了解创建用户界面以供用户设计自己屏幕所涉及的内容。