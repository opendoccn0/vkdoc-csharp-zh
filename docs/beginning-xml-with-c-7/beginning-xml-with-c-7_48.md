# SQL Server 中的 XML DML

正如 SQL 为关系数据提供了数据操作语句，SQL Server 的 XML DML 允许你对 XML 列执行 `insert`、`replace` 和 `delete` 操作。XML DML 语句与表 11-5 中提到的 `modify()` 方法配合使用。清单 11-36 展示了一个脚本，该脚本对 `XMLDocs` 表的 `XmlData` 列执行了插入、替换和删除 XML 数据的操作。

```
-- 此处为插入操作
UPDATE xmldocs
SET xmldata.modify
('
insert 
Janet
Leverling
 after (/Employee)[2]')
-- 此处为替换操作
UPDATE xmldocs
SET xmldata.modify
('
replace value of
(/Employee/@EmployeeID)[1] with "10"')
-- 此处为删除操作
UPDATE xmldocs
SET xmldata.modify
('
delete (/Employee[@EmployeeID=3])
')
清单 11-36.
对 XML 列进行插入、替换和删除内容操作
```

第一个 `UPDATE` 查询使用 XML 列的 `modify()` 方法来指定一条 `insert` XML DML 语句，该语句会在现有标记的末尾插入一个新的 `<Employee>` 节点。请仔细观察此语法。整个 `insert` 语句被括在引号内，并作为参数传递给 `modify()` 方法。`insert` 语句中的第一个表达式是要插入的新 XML 标记，后面跟着 `after` 子句。在我们的示例中，我们希望在第二个 `<Employee>` 节点之后插入新的 `<Employee>` 节点，因此我们指定了 `(/Employee)[2]`。你也可以使用 `before`、`as first` 和 `as last` 子句。

第二个 `UPDATE` 查询使用 `modify()` 方法以及 `replace value of` XML DML 语句。`replace value of` 语句接受两个表达式：

*   第一个表达式指定要替换的标记。在我们的示例中，我们希望替换第一个 `<Employee>` 节点的 `EmployeeID` 属性。
*   第二个表达式是要替换的新值。在我们的示例中，我们希望将 `EmployeeID` 属性的值赋为 `10`。

最后，第三个 `UPDATE` 语句使用 `modify()` 方法以及 `delete` XML DML 语句。`delete` 语句接受一个表达式，该表达式是删除标记的依据。在我们的示例中，我们希望删除 `EmployeeID` 等于 `3` 的员工。

## XML 数据类型中的 XQuery 支持

在处理 `XML` 数据类型时，你会发现它大量使用了 XQuery 表达式。而 XQuery 表达式又基于 XPath 语法。在第 4 章中，你已经了解了 XPath 函数。XQuery 规范支持你之前学过的几乎所有函数。

## 总结

SQL Server 提供了与 XML 的强集成。本章向你介绍了 SQL Server 的许多 XML 特性，这些特性允许你将关系数据视为 XML。这是通过 `SELECT` 语句的 `FOR XML` 子句实现的。你也可以通过使用 `OPENXML` 函数以关系方式查看 XML 数据。

你还了解了 SQL Server 如何借助 SQLXML 托管类，让在客户端应用程序中检索数据变得简单。这些类允许你将数据作为流、`XmlReader` 或 `DataSet` 进行选择。它们还允许你更新数据库中的 `UpdateGrams` 和 `DiffGrams`。SQL Server 的 `XML` 数据类型可用于存储整个 XML 文档或片段，并允许你通过 XML DML 对其进行操作。

## 12. .NET Framework 中的 XML

到目前为止，你已经学习了如何处理自己的 XML 数据。这包括读取、写入、验证、序列化和查询 XML 数据。微软在 .NET Framework 中广泛使用了 XML。XML 的使用形式多种多样，例如 XAML 标记、ASP.NET 的服务器控件标记以及 .NET Framework 的配置系统。因此，理解 XML 在 .NET Framework 中的使用对于任何 .NET 开发者来说都是必不可少的。本章将向你介绍其中的许多特性。具体来说，你将了解以下主题：

*   使用 XAML 定义 WPF 用户界面



