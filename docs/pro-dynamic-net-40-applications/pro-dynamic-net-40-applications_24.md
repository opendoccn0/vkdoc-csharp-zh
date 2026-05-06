# WHERE EmployeeID = 1

```
INSERT INTO Employees
(FullTime, FirstName, LastName)
VALUES
(0, 'Carl', 'Ganz')
```

## 使用反转表

由于客户的安全策略，可能无法始终对数据库执行运行时修改。某些组织甚至可能不允许存在一个仅用于执行 SQL 命令的存储过程。你可以通过将动态结构存储在反转表中来完全避免使用 DDL 命令。

### 构建反转数据

设想一个典型的表，其中可能包含主键、`LastName`、`FirstName`、`BirthDate`、`DeptID` 和 `Salary` 列。将其转换为反转表关系提供了一种更灵活的数据存储方法，现有表永远无需通过 DDL 进行修改。这种方法需要两个表来标识列。第一个是 `DataDictionary` 表，第二个是 `DataStorage` 表。`DataDictionary` 表定义了 `DataStorage` 中引用的各个列，其结构如图 8-3 所示。

**图 8-3.** `DataDictionary` 表

`DataDictionary` 中的每个主键都引用 `DataStorage` 中的 `DataDictionaryID` 列。

`DataStorage` 保存主键下各个数据元素的值。因此，存储 `LastName`、`FirstName`、`BirthDate`、`DeptID` 和 `Salary` 的值需要在 `DataStorage` 中占用五行。由于此类不同类型的数据（字符串、数值等）需要存储在此表中，因此 `DataValue` 列是 `varchar` 类型。实际数据类型存储在 `DataDictionary` 中，并在运行时进行转换。图 8-4 显示了 `DataStorage` 表。

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 76](img/index-240_1.png)

**图 8-4.** `DataStorage` 表

使用这种方法，传统上看起来像这样的数据集：

```
EmployeeID LastName FirstName BirthDate Salary DeptID
1          Gates    Bill      1955-01-01 00:00:00.000 500000.00 7
2          Jobs     Steve     1956-06-01 00:00:00.000 90000.00 8
```

现在将变成这样：

```
DataStorageID DataElementID DataDictionaryID DataValue
1             1             1                Bill
2             1             2                Gates
3             1             3                1955-01-01
4             1             4                500000
5             1             5                7
6             2             1                Steve
7             2             2                Jobs
9             2             3                1956-06-01
10            2             4                90000
11            2             5                8
```

数据列的定义存储在 `DataDictionary` 表中，如下所示：

```
DataDictionaryID ColumnName DataType
1                LastName   varchar
2                FirstName  varchar
3                HireDate   date
4                DeptID     int
5                Salary     money
```

尽管 `DataDictionary`/`DataStorage` 方法最为灵活，但支持它的代码稍微复杂一些，并且数据处理起来也更繁琐。这里最大的优势在于无需 DDL 即可更改结构。只需向 `DataDictionary` 表中 `INSERT` 一行，你就可以立即开始在 `DataStorage` 表中存储与该条目关联的数据。

> **注意：** 我曾见过在应用程序需要对大量数据元素进行搜索功能时使用这种数据库设计方法。我知道有一家销售证券信息的公司，其唯一键由股票代码和交易日期组成。对于给定日期的每只证券，该公司必须存储开盘价、最高价、最低价和收盘价；CUSIP 号码；市盈率；以及超过 100 个其他数据元素。
>
> 由于每个数据元素都需要能被用户搜索，将它们存储在原本需要的 100 多个表列中并不实际。毕竟，一个表上不可能有超过 100 个索引，而这正是实现高效搜索所必需的。此外，表中存储了数百万种股票代码/日期的组合。通过创建一个反转表并仅索引 `Ticker Symbol`、`Date`、`DataDictionary` 和 `DataValue` 列，用户可以轻松缩小特定数据元素的范围并快速搜索。

### 提取反转数据



可想而知，以这种方式存储数据需要在思维和 SQL 结构上做出一些改变。通常，要提取所有 `LastName` 为 'Gates' 且年薪超过 90,000 美元的记录，你会执行以下相当直观的 SQL：

```
SELECT EmployeeID
FROM Employees
WHERE Salary > 90000
AND LastName = 'Gates'
```

然而，要从反转表中提取数据，你需要这样做：

```
SELECT EmployeeID
FROM DataStorage
WHERE DataDictionaryID = 4
AND Value > 90000
INTERSECT
SELECT EmployeeID
FROM DataStorage
WHERE DataDictionaryID = 2
AND Value = 'Gates'
```

这个示例只检索到一个匹配的数据元素：`EmployeeID`。因为你是在对不同数据元素执行 `INTERSECT` 操作，所以无法一次性拉取所有数据。要访问某个给定员工的可用数据字段，你需要创建一个 `EmployeeID` 列表，然后检索匹配的数据元素，如清单 8-7 所示。

**清单 8-7.** 检索反转数据

```
CREATE PROCEDURE spc_GetInvertedData
AS
CREATE TABLE #temp
(
EmployeeID int
)
INSERT INTO #temp
SELECT DataElementID
FROM DataStorage
WHERE DataDictionaryID = 5
AND DataValue >= 90000
INTERSECT
SELECT DataElementID
FROM DataStorage
WHERE DataDictionaryID = 1
AND DataValue = 'Gates'
SELECT ColumnName, DataType
FROM DataDictionary
ORDER BY DataDictionaryID
SELECT ds.DataStorageID, ds.DataDictionaryID, ds.DataElementID,
ds.DataValue, dd.ColumnName, dd.DataType
FROM DataStorage ds
INNER JOIN DataDictionary dd ON ds.DataDictionaryID = dd.DataDictionaryID
WHERE ds.DataElementID IN
(SELECT EmployeeID
FROM #temp)
ORDER BY ds.DataElementID, ds.DataDictionaryID
```

### 将反转数据转换为规范化结构

这段 SQL 代码返回两个数据集。第一个是数据本身的结构，以便你可以创建 `DataTable` 对象来接收规范化数据。第二个是反转数据。由于传统方法对每个实体（此处为员工）使用一行，因此将反转结构转换为更易于操作的规范化结构是合理的。因为你永远无法预知在任何给定时间点结构会是什么样子，所以无法创建类来封装数据。属性总是在变化。理论上，你可以在运行时生成类代码，执行运行时编译，然后使用反射来访问属性和方法，但这可能得不偿失。清单 8-8 中的代码展示了如何将反转的员工数据加载到规范化结构中。

**清单 8-8.** 将反转数据加载到规范化结构中

```
DataSet oDS = GetInvertedData();
DataTable oStructureDT = oDS.Tables[0];
DataTable oInvertedDT = oDS.Tables[1];
DataTable oNormalDT = new DataTable();
DataRow oNewDR = null;
int iPrimaryKeyID;
if (oInvertedDT.Rows.Count == 0)
return;
//创建规范化结构
foreach (DataRow oDR in oStructureDT.Rows)
{
oNormalDT.Columns.Add(new DataColumn(oDR["ColumnName"].ToString(), ConvertType(oDR["DataType"].ToString())));
}
iPrimaryKeyID = 0;
//遍历反转数据集
foreach (DataRow oDR in oInvertedDT.Rows)
{
//当主键发生变化时，可以添加新行...
if (iPrimaryKeyID != int.Parse(oDR["DataElementID"].ToString()))
{
//...除了第一次遍历时
if (iPrimaryKeyID != 0)
oNormalDT.Rows.Add(oNewDR);
//创建一个新行对象并设置主键值
oNewDR = oNormalDT.NewRow();
iPrimaryKeyID = int.Parse(oDR["DataElementID"].ToString());
}
//将数据添加到命名列
oNewDR[oDR["ColumnName"].ToString()] = oDR["DataValue"].ToString();
}
oNormalDT.Rows.Add(oNewDR);
dataGridView1.DataSource = oNormalDT;
```

由于 .NET 中可用的数据类型与 SQL Server（以及 Oracle 和其他所有关系型数据库管理系统）中的数据类型之间没有直接映射关系，因此需要将 SQL Server 数据类型转换为...



