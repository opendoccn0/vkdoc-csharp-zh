# ADO.NET

对于大多数业务应用程序而言，数据访问是关键所在。在 .NET 中，ADO.NET 是处理数据访问的技术。许多新应用程序现在使用 `Entity Framework` 或类似框架为其应用程序添加 OR/M（对象关系映射）功能。`Entity Framework` 在内部使用 ADO.NET 来完成其工作。

ADO.NET 非常强调断开连接的数据访问，尽管连接的数据访问也是可能的。一个名为 `DataSet` 的类构成了 ADO.NET 整体断开连接数据架构的基石。`DataSet` 类可以轻松序列化为 XML 文档，因此，它非常适合数据交换、跨系统通信等场景。`SqlCommand` 允许你读取存储在 Microsoft SQL Server 中的数据，并将其作为 XML 读取器 (`XmlReader`) 返回。ADO.NET 中与 XML 相关的功能将在第 7 章中详细介绍。