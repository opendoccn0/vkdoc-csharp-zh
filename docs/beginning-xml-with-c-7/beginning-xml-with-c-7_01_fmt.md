# 本书结构

本书共分为 13 章和两个附录。

第 1 章至第 4 章讲解如何使用`System.Xml`命名空间中的类来导航、读取和编写 XML 文档。在这些章节中，你将学习使用`XmlDocument`、`XmlReader`、`XmlWriter`和`XPathNavigator`等类。

操作 XML 数据只是其中一部分。通常你还需要对其进行验证和转换，使其能够被系统接受。第 5 章和第 6 章分别讨论 XML 文档验证和`XSLT`转换。

`.NET Framework`技术本身在许多方面都使用了 XML。这通常是在底层实现的，但对于任何 XML 开发者来说，了解这些应用场景至关重要。为此，第 7 章至第 10 章涵盖了诸如`ADO.NET`与 XML 的集成、XML 序列化以及 ASMX/WCF/Web API 服务等主题。

微软并未将 XML 的使用局限于`ADO.NET`、序列化和服务等领域。SQL Server 也集成了许多与 XML 相关的功能。这些功能将在第 11 章中讨论。虽然这个主题严格来说并不属于`.NET Framework`的 XML 功能范畴，但许多开发者会发现它很有用，因为许多使用`.NET Framework`开发的实际项目都将 SQL Server 作为数据存储。

第 12 章涵盖了`.NET Framework`使用 XML 的其他许多领域，其中包括 XAML、ASP.NET 服务器控件、XML 配置文件和 XML 注释。

语言集成查询（`LINQ`）包含所谓的 `LINQ to XML`。它可以用于以 `LINQ` 风格处理 XML 数据。第 13 章专门介绍这种编程模型。在这里，你将学习 `LINQ to XML` 的核心功能，包括以 `LINQ to XML` 方式解析和加载 XML 树，以及验证和投影 XML 数据。

最后，两个附录通过提供更多信息和资源，对全书所学内容进行补充。