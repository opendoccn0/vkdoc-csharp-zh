# .NET 数据类型转换

在分配 `DataColumn` 对象的数据类型时，必须进行 .NET 数据类型转换。清单 8-9 中所示的 `ConvertType()` 方法针对一些主要数据类型执行了此操作。

**清单 8-9.** 将 SQL Server 数据类型转换为 .NET 类型

```
private Type ConvertType(string szSQLServerType)
{
    Type oType = null;
    string szDotNetType = string.Empty;
    switch (szSQLServerType)
    {
        case "nvarchar":
        case "nchar":
        case "char":
        case "varchar":
            oType = typeof(string);
            break;
        case "datetime":
        case "date":
        case "time":
            oType = typeof(DateTime);
            break;
        case "int":
            oType = typeof(int);
            break;
        case "money":
            oType = typeof(decimal);
            break;
    }
    return oType;
}
```

执行此代码将产生如图 8-5 所示的屏幕。

**图 8-5.** 规范化反转数据

反转方法的一种变体是使用类型化的 `DataValue` 列，以避免在 SQL 中进行类型转换。例如，你可以创建一个如图 8-6 所示的 `DataStorage` 表。

**图 8-6.** 类型化的 `DataStorage` 表

然后，将数据存储到与其数据类型对应的特定列中。

## 混合使用规范化和反转表

如果你希望在数据驱动应用程序中采用传统的规范化数据库设计，当然可以这样做。在人事管理系统的示例中，你可能已经为员工的个人信息创建了一系列数据收集字段，并将它们存储在一系列规范化表中。

然而，你意识到自己无法预知用户可能希望收集的所有数据元素。为了解决这个问题，你可以创建一个一对多表，用于存储无限数量的数据驱动列。`DataStorage` 表中的 `DataElementID` 列引用了 `Employee` 表中的 `EmployeeID`。在这里，你需要使用动态 SQL 在存储过程中执行 `JOIN` 操作。清单 8-10 中所示的存储过程代码演示了如何将反转数据转换为规范化结构，然后将其与现有表进行 `JOIN`。

**清单 8-10.** 提取反转数据

```
DECLARE @SQL varchar(max)
DECLARE @ColumnName varchar(100)
DECLARE @DataValue varchar(100)
DECLARE @DataType varchar(100)
DECLARE @Cnt int
DECLARE @x int
DECLARE @ID int
DECLARE @DataElementID int
DECLARE @DataElementIDPrev int

--存储符合条件的人员 ID
CREATE TABLE #IDtemp
(
    EmployeeID int
)

--将所有匹配的人员 ID 放入临时表
INSERT INTO #IDtemp
SELECT DataElementID
FROM DataStorage
WHERE DataDictionaryID = 5
AND DataValue >= 90000

--提取所有主键存在于临时表中的反转数据
SELECT ds.DataElementID, ds.DataValue, dd.ColumnName, dd.DataType
INTO #DataStoragetemp
FROM DataStorage ds
INNER JOIN DataDictionary dd ON ds.DataDictionaryID = dd.DataDictionaryID
WHERE ds.DataElementID IN
    (SELECT EmployeeID
     FROM #IDtemp)
ORDER BY ds.DataElementID, ds.DataDictionaryID

DROP TABLE #IDtemp

--添加唯一键以便于迭代
ALTER TABLE #DataStoragetemp ADD ID int IDENTITY
```

此代码的第一部分与清单 8-11 非常相似。你需要提取匹配的主键值列表，然后根据这些值拉取详细数据。棘手的部分如清单 8-11 所示。这里，根据 `DataDictionary` 中保存的结构构建了一个规范化的临时表。

然后，将主键值 `INSERT` 到该表中，所有后续值则逐列进行 `UPDATE`。最终结果是一个可以与 `Employees` 表进行连接的规范化表。

**清单 8-11.** 将反转表转换为规范化表

```
--创建一个临时表来保存规范化数据
CREATE TABLE #Datatemp
(
    DataElementID int
)

--通过从数据字典中提取列来向规范化数据表添加列
SELECT 'ALTER TABLE #Datatemp ADD ' +
       ColumnName + ' ' +
       CASE
           WHEN DataType = 'varchar' THEN DataType + '(max)'
           ELSE DataType
       END AS ColumnName
```



```sql
INTO #Structuretemp

FROM DataDictionary

SET @Cnt = @@ROWCOUNT
```

[www.it-ebooks.info](http://www.it-ebooks.info)

## 第 8 章 ■ 数据库设计

```sql
--添加唯一键以方便迭代
ALTER TABLE #Structuretemp ADD ID int IDENTITY

SET @x = 1

WHILE @x <= @Cnt
BEGIN
    SELECT @SQL = ColumnName
    FROM #Structuretemp
    WHERE ID = @x

    SET @x = @x + 1
    EXEC (@SQL)
END

DROP TABLE #Structuretemp

SET @x = 1
SET @ID = 0
SET @DataElementIDPrev = 0

SELECT @Cnt = COUNT(*) FROM #DataStoragetemp

--迭代反转后的数据，创建 INSERT 和
--UPDATE 语句以填充规范化的临时表
WHILE @x <= @Cnt
BEGIN
    SELECT @DataElementID = DataElementID,
           @DataValue = DataValue,
           @ColumnName = ColumnName,
           @DataType = DataType
    FROM #DataStoragetemp
    WHERE ID = @x

    IF @DataType = 'varchar' OR @DataType = 'date'
        SET @DataValue = '''' + @DataValue + ''''

    IF @DataElementID <> @DataElementIDPrev
    BEGIN
        SET @SQL = 'INSERT INTO #Datatemp (DataElementID, ' + @ColumnName +
                   ') VALUES (' +
                   CONVERT(varchar, @DataElementID) + ', ' + @DataValue + ')'
        -- INSERT INTO #Datatemp (DataElementID, LastName) VALUES (1, 'Gates')
        EXEC (@SQL)
```

[www.it-ebooks.info](http://www.it-ebooks.info)

## 第 8 章 ■ 数据库设计

```sql
        SET @DataElementIDPrev = @DataElementID
    END
    ELSE
    BEGIN
        SET @SQL = 'UPDATE #Datatemp SET ' + @ColumnName + ' = ' +
                   @DataValue + ' WHERE DataElementID = ' +
                   CONVERT(varchar, @DataElementID)
        -- UPDATE #Datatemp SET FirstName = 'Bill' WHERE DataElementID = 1
        EXEC (@SQL)
    END

    SET @x = @x + 1
END

--将永久规范化表与临时规范化表
--连接，以证明此方法确实有效
SELECT e.LastName, e.FirstName, t.*
FROM Employees e
INNER JOIN #Datatemp t ON e.EmployeeID = t.DataElementID
ORDER BY e.LastName, e.FirstName

DROP TABLE #DataStoragetemp
DROP TABLE #Datatemp
```

## 总结

在本章中，你回顾了用于存储通过动态界面输入信息的各种数据结构。你研究了使用 DDL 修改现有结构的优缺点，同时探讨了如何将信息存储在足够灵活的表中，以处理用户希望创建的任何数据元素。你还学习了如何将动态控件绑定到数据列，并创建 `INSERT` 和 `UPDATE` 语句。

[www.it-ebooks.info](http://www.it-ebooks.info)

[www.it-ebooks.info](http://www.it-ebooks.info)

