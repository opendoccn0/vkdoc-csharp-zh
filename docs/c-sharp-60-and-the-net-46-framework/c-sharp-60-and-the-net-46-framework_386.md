# 创建 AutoLot 数据库

在学习本章的过程中，你将针对一个名为 `AutoLot` 的简单 SQL Server 测试数据库执行查询。为了与本书贯穿始终的汽车主题保持一致，该数据库将包含三个相互关联的表（`Inventory`、`Orders` 和 `Customers`），其中包含代表一家虚构汽车销售公司订单信息的各种数据。

本书假设你拥有 Microsoft SQL Server（7.0 或更高版本）或 Microsoft SQL Server Express Edition 的副本。本书中的示例将使用 SQL Server 2014 Express。如果你没有这些版本，请访问以下链接下载副本：

```
http://www.microsoft.com/en-us/server-cloud/products/sql-server-editions/overview.aspx
```

这个轻量级数据库服务器非常适合本书的需求：它是免费的，提供了用于创建和管理数据库的 GUI 前端（SQL Server 管理工具），并且与 Visual Studio/Visual Community Edition 集成。为了说明最后一点，本节的剩余部分将引导你使用 Visual Studio 构建 `AutoLot` 数据库。

![Image](img/image01664.jpeg) **注意** 你将在本书的其余部分使用 `AutoLot` 数据库。

