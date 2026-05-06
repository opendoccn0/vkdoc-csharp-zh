# 数据库设计

正如我所说，存储新列和表结构的最简单方法是使用`DDL`创建新列和新表。虽然这看起来显而易见，但在下一节中，你将看到另一种方法。以本书中一直反复使用的员工管理系统为例，如果你有一个存储`LastName`、`FirstName`和`DateOfBirth`的表，你可以通过执行以下命令来添加一个由用户定义的新列：

```
ALTER TABLE Employees ADD FavoriteBeer varchar(100)
```

前面的章节介绍了如何实例化表单控件对象来编辑这个新列。通过将这个数据库列绑定到`TextBox`控件，你现在可以跟踪所有员工最喜欢的啤酒品牌。

不过，大多数情况下，你可能希望从字典中选择这样一系列选项，这样用户就不需要自由输入他们最喜欢的啤酒品牌，而你也不必处理各种对`Michelob`和`Budweiser`的拼写错误。在这种情况下，你可以维护一个字典表来标准化选项。

当管理员决定存储这些数据时，他们可以要求最终用户从字典中选择，因此需要使用`ComboBox`而不是`TextBox`。他们需要将`Beer Brands`定义为字典类型，并将这种新类型存储在`DictionaryType`表中：

- `DictionaryTypeID int`
- `Description varchar(100)`

`DictionaryType`中的每种条目类型都对应`Dictionary`表中的一条或多条记录，其结构如下：

- `DictionaryID int`
- `Description varchar(100)`
- `DictionaryType int`

当你定义`Favorite Beer`条目时，可以将其标题插入到`DictionaryType`表中。唯一的`ID`——`DictionaryTypeID`（在下面的示例中值为`3`）——随后被用作`Dictionary`表中的外键，以确定所有具有此标识的条目都属于啤酒列表。表数据大致如表 8-1 和表 8-2 所示。

**表 8-1. `DictionaryType`表**

| `DictionaryTypeID` | `Description` |
| --- | --- |
| 1 | State |
| 2 | Department |
| 3 | Favorite Beer |

**表 8-2. `Dictionary`表**

| `DictionaryID` | `Description` | `DictionaryTypeID` |
| --- | --- | --- |
| 1 | New Jersey | 1 |
| 2 | California | 1 |
| 3 | Texas | 1 |
| 4 | Finance | 2 |
| 5 | Sales | 2 |
| 6 | IT | 2 |
| 7 | Michelob | 3 |
| 8 | Budweiser | 3 |

现在，你可以向用户呈现一个组合框，该组合框由一个例程填充，该例程使用`DictionaryTypeID`值作为参数来拉取数据：

```
SELECT DictionaryID, Description
FROM Dictionary
WHERE DictionaryTypeID = @DictionaryType
ORDER BY Description
```

> **注意**：即使你不是在构建数据驱动的应用程序，使用这种存储机制来处理简单的字典条目也是有意义的。你只需要维护一个表以及一组`SELECT`、`INSERT`、`UPDATE`和`DELETE`存储过程。我曾经维护过一个应用程序，它有 76 个与你刚才看到的表结构相同的表——这占了应用程序中所有表的整整四分之一。

构建一个允许用户创建和配置自己的数据列的前端很容易。请看图 8-1 中的屏幕。

**图 8-1.** 创建自定义列和外键关系的用户界面

使用以下`SQL`语句填充源表和外键表组合框，该语句从`INFORMATION_SCHEMA`视图中提取元数据：

```
SELECT TABLE_NAME
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_TYPE = 'BASE TABLE'
ORDER BY TABLE_NAME
```

选择表后，其关联的键组合框将使用以下`SQL`语句填充，该语句将表名作为参数：

```
SELECT COLUMN_NAME
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_NAME = <tablename>
AND DATA_TYPE = 'int'
ORDER BY ORDINAL_POSITION
```

这里的假设是，只有整数类型的列用于主键和外键关系。

你可以通过从`sys.types`表中提取数据来确定`SQL Server`安装中可用的数据类型，如下所示：

```
SELECT name
```



`FROM sys.types`

`ORDER BY name`

每个版本的 RDBMS 在数据类型上略有差异。例如，SQL Server 2008 引入了`date`和`time`数据类型。因此，硬编码的选项列表效果不佳。

最终目标是生成必要的 DDL 命令文本，如清单 8-1 所示。

**清单 8-1.** 添加列并创建外键关系的 DDL 命令

```
ALTER TABLE Employees ADD BeerID int

ALTER TABLE Employees
ADD CONSTRAINT FK_Employees_FavoriteBeerID FOREIGN KEY (FavoriteBeerID)
REFERENCES Dictionary (DictionaryID)
```

生成此 DDL 的代码如清单 8-2 所示。

**清单 8-2.** 生成 DDL 命令

```
string szSQL;
string szSourceTable = cmbSourceTable.Text;
string szSourceTableColumn = txtColumnName.Text;
string szForeignKeyTable = cmbForeignKeyTable.Text;
string szForeignKeyColumn = cmbForeignKey.Text;
string szDataType = cmbDataType.Text;

szSQL = "ALTER TABLE " + szSourceTable + " ADD " +
        szSourceTableColumn + " " + szDataType;
ApplySQL(szSQL);

szSQL = "ALTER TABLE " + szSourceTable +
        " ADD CONSTRAINT FK_" + szSourceTable + "_" + szSourceTableColumn +
        " FOREIGN KEY (" + szSourceTableColumn + ") " +
        " REFERENCES " + szForeignKeyTable + " (" + szForeignKeyColumn + ")";
ApplySQL(szSQL);
```

> **注意** 你可以在每个表中预置一系列额外列来分发应用程序，以处理用户将来创建的自定义数据元素。我曾见过一些应用程序，其中每个表都包含名为`Field1Varchar`…`FieldnVarchar`、`Field1Int`…`FieldnInt`、`Field1DateTime`…`FieldnDateTime`等列。这种技术的额外步骤是需要一个专用表来将标签与用户定义的每个数据元素关联起来。从编程角度看，这种方法非常容易实现，并且允许你在避免 DDL 命令的同时保持规范化结构。然而，这确实会导致数据库设计繁琐，并且你需要限制用户可能添加的额外数据元素数量。

## 将数据提交到数据库

在运行时实例化控件和修改数据结构是一个不错的功能，但除非你能将这些控件与数据源绑定，否则它无法发挥太大作用。通常，在设计时创建的控件会将其值传递给那些设计为接受静态参数列表的存储过程。如果你拥有服务器的管理员权限，你可以构建存储过程的文本，在运行时创建它，执行它，然后删除它。当然，这样做无法获得通常存储过程预编译带来的性能优势，因为你从未缓存执行计划。它只是被使用然后删除。

如果你没有管理员权限，你可以创建一个`INSERT`或`UPDATE`语句，并将其传递给一个仅接受 SQL 语句并执行它的存储过程。这个非常简单的存储过程如清单 8-3 所示。

**清单 8-3.** 执行 SQL 字符串

```
CREATE PROCEDURE spc_ExecuteSQL
    @SQL varchar(max)
AS
    EXEC (@SQL)
```

要执行此代码，你需要在字符串变量中构建一条 SQL 语句，并将其传递给存储过程，如下所示：

```
spc_ExecuteSQL 'SELECT * FROM DataDictionary'
```

> **注意** 设计用于执行 SQL 语句的存储过程存在明确的安全风险。为防止未经授权的用户在应用程序之外调用它并造成破坏——例如`DELETE FROM Employees`——你可以传递第二个变量，其中包含一个加密字符串作为授权码。如果该代码与内部安全表的内容不匹配，存储过程将不会执行。即使你愿意这样做，客户的安全策略也可能在任何情况下禁止此类方法。因此，在依赖此技术之前，请谨慎行事。



