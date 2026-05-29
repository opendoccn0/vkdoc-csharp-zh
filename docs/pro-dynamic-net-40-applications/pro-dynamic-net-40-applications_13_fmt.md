# 第 1 章 ■ 数据驱动编程简介

## Oracle

与 SQL Server 类似，Oracle 也有自己的元数据表，这些表通过一系列名称以 `all_` 开头的视图进行访问。您可以通过运行以下命令查看这些表和视图的列表：

```sql
SELECT table_name, comments
FROM dictionary
ORDER BY table_name;
```

Oracle 字典表包含所有表和视图的列表。图 1-3 显示了主要元数据表及其描述的列表。

图 1-3. Oracle 表元数据

各个表的信息存储在 `all_tables` 视图中。您可以使用以下 SQL 提取属于用户 `SCOTT` 的示例员工表（Oracle 中相当于 Northwind 的表）的名称和行数：

```sql
SELECT table_name, num_rows
FROM all_tables
WHERE owner = 'SCOTT'
ORDER BY table_name;
```

此查询的结果如图 1-4 所示。

图 1-4. Oracle 表列表

如果您正在生成代码，很可能需要了解表中各个列的详细信息。

以下示例返回 `EMP` 表中各列的列名、数据类型、长度、精度和小数位数：

[www.it-ebooks.info](http://www.it-ebooks.info)

![Image 7](img/index-19_1.png)

![Image 8](img/index-19_2.png)