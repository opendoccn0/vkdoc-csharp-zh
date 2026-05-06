# 第 1 章 ■ 数据驱动编程简介

## 实际应用

SQL Server 元数据可以为许多实际问题提供数据驱动的解决方案。大多数开发人员至少会处理三组数据：生产数据、测试数据和开发数据。后两组数据的问题在于，由于测试和开发工作，其中的信息变得非常混乱，以至于您很快会失去与真实数据的任何可比性。此外，如果您需要让用户针对这些混乱的数据集进行评估测试，当数据看起来不像他们最近处理的数据时，用户会感到沮丧。



在测试和开发版本上备份和恢复生产数据非常容易。

问题在于，这样做会覆盖新的表、列、视图和存储过程。本节将介绍一种数据驱动的存储过程，它可以将数据从一个服务器复制到另一个服务器，同时保持现有对象和结构不变。

其核心思路是确定源端和目标端同时存在的表/列组合，然后仅迁移这些表和列中的数据。以这种方式迁移数据时，你需要处理许多问题，尤其是当外键约束介入时。首先，你需要关闭表约束。这并不会移除约束，而是忽略它们，直到重新启用，以避免任何进一步的意外后果。同样，如果表上有任何触发器，你可能也希望禁用它们。最终目标是创建一份将影响迁移的 SQL 命令列表。这些命令会被添加到一个临时表中，然后按顺序执行。

首先，你必须决定哪些表不应被迁移。例如，用户权限表可能就不合适，因为你在生产数据库上的权限将远小于你在开发环境上拥有的权限。你可以通过创建一个表变量并填充它来准备这些表的列表，如清单 1-1 所示。

**清单 1-1.** 从迁移中排除表

```
DECLARE @SkipTables TABLE
(
TableName varchar(100)
)
INSERT INTO @SkipTables (TableName) VALUES ('User_Permission')
```

接下来，你可以从 `INFORMATION_SCHEMA` 视图中拉取所有约束的列表，并通过对其应用 `NOCHECK` 选项来暂停它们。你可以通过清单 1-2 中的代码来实现这一点。

**清单 1-2.** 关闭约束

```
INSERT INTO #SQLtemp
SELECT 'ALTER TABLE [' + SCHEMA_NAME(schema_id) + '].' +
OBJECT_NAME(parent_object_id) +
' NOCHECK CONSTRAINT ' + OBJECT_NAME(OBJECT_ID)
FROM sys.objects
WHERE type_desc LIKE '%CONSTRAINT'
```

然后，你需要删除目标表中的数据。不幸的是，你不能在此处使用 `TRUNCATE` 语句，因为这些表可能具有外键约束，而 `TRUNCATE` 在这种情况下不起作用。你必须执行速度慢得多的 `DELETE` 操作来删除数据。你可以通过清单 1-3 中的 SQL 来创建这些命令。

**清单 1-3.** 删除目标表中的数据

```
INSERT INTO #SQLtemp
SELECT 'DELETE FROM ' + t1.TABLE_SCHEMA + '.[' + t1.TABLE_NAME + ']'
FROM INFORMATION_SCHEMA.tables t1
INNER JOIN [PRODUCTION].[Contracts].INFORMATION_SCHEMA.tables t2
ON t1.TABLE_NAME = t2.TABLE_NAME
WHERE t1.TABLE_TYPE = 'BASE TABLE'
AND t1.TABLE_NAME NOT IN (SELECT TABLE_NAME
FROM INFORMATION_SCHEMA.columns
WHERE DATA_TYPE = 'xml')
AND t1.TABLE_NAME NOT IN (SELECT TableName FROM @SkipTables)
ORDER BY t1.TABLE_NAME
```

你只需要从那些在源数据库和目标数据库中都存在的表中 `DELETE` 数据。那些并非同时存在于两个数据库中的表，被视为正在进行中的工作，并保持原样。另一个重要的考虑因素是引用完整性问题。例如，如果存在一个包含对其他一系列表的外键引用的 `Dictionary` 表，那么这些其他表必须在 `Dictionary` 表被删除之前删除。否则，会发生引用完整性错误。你可以通过使用表对象的扩展属性来建立一个排序值来避免这种情况，这样像 `Dictionary` 表这样的对象会被最后清理。

> **注意：** 包含 XML 列的表被排除在外，因为它们无法参与分布式查询。即使只提取非 XML 列也是不允许的。你可以通过创建视图来提取除 XML 列之外的所有列来处理此类表。通过从这些视图中提取数据，你可以成功执行迁移。



由于你的数据库可能相当庞大，你应该与数据库管理员（DBA）沟通，以分配所需的空间，或关闭伴随此类大规模数据删除和插入操作的日志记录。你很容易超出数据库的已分配空间，在这种情况下，迁移会在中途终止。数据迁移通常规模过大，无法将其包裹在事务中以便回滚，因此你会面临部分数据缺失的情况。尽管此示例未展示，但你可能希望利用 SQL Server 的电子邮件功能，在迁移提前终止时发送通知。

在目标数据库中的数据被清理干净后，下一步是创建一个临时表，用于存放两个数据库中都存在的表和列组合。清单 1-4 中的代码实现了这一功能。

**清单 1-4.** 创建表/列名称列表

```
INSERT INTO #Tabletemp
SELECT c1.TABLE_SCHEMA, c1.TABLE_NAME, c1.COLUMN_NAME
FROM [Contracts].INFORMATION_SCHEMA.columns c1
INNER JOIN INFORMATION_SCHEMA.tables t1 ON c1.TABLE_NAME = t1.TABLE_NAME
INNER JOIN [PRODUCTION].[Contracts].INFORMATION_SCHEMA.columns c2
ON c1.TABLE_NAME + c1.COLUMN_NAME = c2.TABLE_NAME + c2.COLUMN_NAME
WHERE t1.TABLE_TYPE = 'BASE TABLE'
AND c1.TABLE_NAME NOT IN (SELECT TABLE_NAME
FROM INFORMATION_SCHEMA.columns
WHERE DATA_TYPE = 'xml')
AND c1.TABLE_NAME NOT IN (SELECT TableName FROM @SkipTables)
ORDER BY c1.TABLE_NAME, c1.ORDINAL_POSITION
```

完成这一步后，你可以遍历给定表中的每一列，以创建类似如下的 SQL 语句：

```
INSERT INTO Employees (EmployeeID, LastName, FirstName)
SELECT EmployeeID, LastName, FirstName
FROM [SourceServer].[MyDB]. Employees WITH (NOLOCK)
```

如果该表包含 `IDENTITY` 键，则 `INSERT..SELECT` 语句前需加上 `SET IDENTITY_INSERT Employees ON`，并在其后加上 `SET IDENTITY_INSERT Employees OFF`。这允许迁移主键列。同样，`INSERT…SELECT` 必须按特定顺序执行，以避免参照完整性冲突。像 Dictionary 示例那样包含所有外键指针的表，这次需要优先填充。

在最后一步中，你必须重新启用所有约束。现在，你已经有了一个填充了所有用于执行数据迁移的 SQL 语句的临时表，可以按顺序执行这些 SQL 语句。清单 1-5 中的代码遍历临时表中的 SQL 命令，并逐一执行它们。

**清单 1-5.** 依次执行每条 SQL 语句

```
SELECT @Cnt = MAX(ID) FROM #SQLtemp
SET @x = 1
WHILE @x <= @Cnt
BEGIN
    SELECT @SQL = SQL
    FROM #SQLtemp
    WHERE ID = @x
    BEGIN TRY
        SET @StartTime = GETDATE()
        EXEC(@SQL)
        SET @ElapsedTime = DATEDIFF(SECOND, @StartTime, GETDATE())
        --将每一条成功执行的 SQL 命令写入 SyncLog
        INSERT INTO SyncLog
        (ErrorNumber, Message, SQL, ErrorDate, ElapsedTime)
        VALUES
        (Null, 'OK', @SQL, GETDATE(), @ElapsedTime)
    END TRY
    BEGIN CATCH
        SET @SQLError = @@ERROR
        --如果发现错误，将其写入 SyncLog 表。
        --最常见的错误之一是由于尝试将较大列中的值插入到较小列中引起的。
        --如果你将目标中某列的大小缩减到小于源列，就会发生这种情况。
        --在其他情况下，数据类型可能已更改，这也会引发错误。
        IF @SQLError <> 0
            INSERT INTO SyncLog
            (ErrorNumber, Message, SQL, ErrorDate)
            VALUES
            (@SQLError, Error_Message(), @SQL, GETDATE())
    END CATCH
    SET @x = @x + 1
END
```

对于每个表，存储过程会执行类似于清单 1-6 所示的 SQL 语句。

**清单 1-6.** 用于迁移数据的 SQL 语句

```
ALTER TABLE [dbo].MyTable NOCHECK CONSTRAINT PK_MyConstraint
DELETE FROM dbo.[MyTable]
SET IDENTITY_INSERT dbo.[MyTable] ON (如果适用)
INSERT INTO dbo.[MyTable] ([MyColumn1],[MyColumn2])
SELECT [MyColumn1],[MyColumn2]
```



