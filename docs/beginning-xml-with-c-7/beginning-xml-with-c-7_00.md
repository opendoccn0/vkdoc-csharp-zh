
![](img/A978-1-4842-3105-0_CoverFigure.jpg)

![A978-1-4842-3105-0_CoverFigure.jpg](img/A978-1-4842-3105-0_CoverFigure.jpg) 比平·乔希（Bipin Joshi）《使用 C# 7 从零开始学 XML：C# 开发者的 XML 处理与数据访问》第 2 版

![A160895_2_En_BookFrontmatter_Figa_HTML.png](img/A160895_2_En_BookFrontmatter_Figa_HTML.png)

本书作者引用的任何源代码或其他补充材料，读者均可通过本书在 GitHub 上的产品页面获取，网址为 [`www.apress.com/9781484231043`](http://www.apress.com/9781484231043)。如需更详细信息，请访问 [`http://www.apress.com/source-code`](http://www.apress.com/source-code)。ISBN 978-1-4842-3104-3 电子书 ISBN 978-1-4842-3105-0 [`doi.org/10.1007/978-1-4842-3105-0`](https://doi.org/10.1007/978-1-4842-3105-0) 美国国会图书馆控制号：2017961825 © 比平·乔希 2017 本作品受版权保护。出版商保留所有权利，无论是涉及材料的全部或部分，特别是翻译权、重印权、插图再利用权、朗诵权、广播权、微缩胶片复制权或任何其他物理形式的复制权，以及信息存储与检索的传输权、电子改编权、计算机软件权，或现在已知或今后开发的类似或不同方法。本书中可能出现商标名称、标识和图像。我们并非在每次出现商标名称、标识或图像时都使用商标符号，而是仅以编辑方式使用这些名称、标识和图像，以维护商标所有者的利益，且无意侵犯商标权。本出版物中对商品名称、商标、服务标记及类似术语的使用，即使未明确标识，也不应被视为对其是否受专有权利保护的立场表达。尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版商均不对可能出现的任何错误或遗漏承担法律责任。出版商对本书所含内容不作任何明示或暗示的担保。本书采用无酸纸印刷。通过 Springer Science+Business Media New York 向全球图书贸易发行，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：orders-ny@springer-sbm.com，或访问 www.springeronline.com。Apress Media, LLC 是一家加利福尼亚有限责任公司，其唯一成员（所有者）是 Springer Science + Business Media Finance Inc (SSBM Finance Inc)。SSBM Finance Inc 是一家特拉华州公司。谨以此书献给湿婆神，我相信祂以纯粹意识的形式存在于我们每个人之中。

## 引言

互联网极大地改变了我们开发和运用软件应用的方式。应用已变得更加复杂和分布式，连接着异构系统。

随着如此根本性的变革，XML 的角色变得极为重要。XML 早已确立了自己作为数据编码和传输标准方式的地位。尽管 JSON（JavaScript 对象表示法）等格式广受欢迎，但 XML 仍被广泛应用于包括企业级应用在内的各类应用中。XML 拥有一系列相关技术，如 XSLT、XPath 和 XSD，为转换、查询和验证底层数据提供了更全面的支持。

难怪微软的 .NET Framework 对 XML 提供了如此强大的支持。数据访问、原始解析、序列化、配置、代码文档和服务，都是 .NET Framework 利用 XML 强大功能和灵活性的例子。

.NET Framework 提供了大量类，使您能够处理 XML 数据。本书将揭开 XML 及相关技术的神秘面纱。读写 XML 数据、使用 DOM、ADO.NET 与 XML 的集成、SQL Server XML 功能、应用 XSLT 样式表、SOAP、XML 在服务（ASMX/WCF/Web API）中的使用以及配置系统，都是本书详细探讨的主题。书中穿插的简洁明了的示例将帮助您理解所讨论主题的实际应用。本书也可作为开发人员在实际工作中的便捷参考手册。

## 本书读者对象

本书面向熟悉 .NET Framework 并希望深入探索 .NET XML 功能的开发人员。本书不会教授如何使用非微软工具操作 XML。本书中的所有示例均使用 C# 呈现，因此假定读者具备 C# 的实践知识。在某些章节中，需要熟悉 LINQ、ADO.NET 和 SQL Server，尽管我会在相关主题中提供简要概述。

## 所需软件

为了运行本书中的示例，您需要以下软件：

*   **Visual Studio 2017**：我使用了该产品的专业版，但对于大多数示例，您也可以使用社区版。
*   **.NET Framework 4.7 和 C# 7**：我使用 .NET Framework 4.7 构建了本书讨论的示例。示例和代码片段均使用 C# 7 编写。
*   **带有 Northwind 示例数据库的 SQL Server**：在依赖数据库的示例中，我使用了 SQL Server 2012 开发版。如果您愿意，也可以使用该产品的更高版本。在整本书中，我们使用 Northwind 示例数据库中的数据。因此，您需要在 SQL Server 中准备好该数据库。您可以从微软官方网站下载所需的脚本。
*   **SQLXML 4.0 SP1**：在讨论 SQLXML 编程的示例中，您需要在机器上安装 SQLXML 4.0 SP1。它可以从微软官方网站下载。
*   **Sandcastle Help File Builder (SHFB)**：在讨论 XML 代码注释的示例中，您需要 SHFB 来生成文档。您可以从其 GitHub 页面下载。
*   **浏览器**：在需要 Web 浏览器的示例中，我使用了 Firefox。但其他任何浏览器也应该可以正常工作。



