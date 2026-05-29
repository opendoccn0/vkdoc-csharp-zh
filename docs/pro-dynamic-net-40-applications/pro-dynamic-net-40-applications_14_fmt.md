# 第 1 章 ■ 数据驱动编程简介

```sql
SELECT column_name, data_type, data_length, data_precision, data_scale
FROM all_tab_columns
WHERE table_name = 'EMP';
```

此命令的输出如图 1-5 所示。

图 1-5. Oracle 列元数据

要提取关于主键和参照完整性规则等约束的信息，您可以连接 `all_constraints` 和 `all_cons_columns` 表。以下 SQL 返回的输出如图 1-6 所示：

```sql
SELECT cc.table_name, cc.column_name, c.constraint_type
FROM all_constraints c
INNER JOIN all_cons_columns cc ON c.constraint_name = cc.constraint_name
WHERE cc.owner = 'SCOTT'
AND c.status = 'ENABLED'
ORDER BY cc.table_name, cc.position;
```

图 1-6 Oracle 约束元数据

您可以通过以下 SQL 对 SQL Server 执行相同操作：

```sql
SELECT OBJECT_NAME(parent_object_id) AS TableName,
OBJECT_NAME(OBJECT_ID) AS ConstraintName,
type_desc AS ConstraintType
FROM sys.objects
WHERE type_desc LIKE '%CONSTRAINT'
```

[www.it-ebooks.info](http://www.it-ebooks.info)