# Pro ASP.NET MVC 5 高级编程

![image](img/FM-00.jpg)

Adam Freeman 著

![image](img/FM-01.jpg)

**Pro ASP.NET MVC 5 高级编程**

版权所有 © 2013 Adam Freeman

本作品受版权保护。出版商保留所有权利，无论涉及材料的全部或部分，特别是翻译、重印、重用插图、朗诵、广播、微缩胶片复制或任何其他物理方式的复制权，以及传输或信息存储与检索、电子改编、计算机软件，或现在已知或今后开发的类似或不同方法的权利。与评论或学术分析相关的简短摘录，或专门为输入并执行于计算机系统而提供、仅供购买者独家使用的材料，不受此法律保留的限制。只有在出版商所在地现行版权法的规定下，才允许复制本出版物或其部分内容，且必须始终获得 Springer 的许可。可通过 Copyright Clearance Center 的 RightsLink 获取使用许可。违反者将根据相应的版权法被起诉。

ISBN-13 (平装): 978-1-4302-6529-0

ISBN-13 (电子版): 978-1-4302-6530-6

本书中可能出现商标名称、标识和图像。我们并非在每次出现商标名称、标识或图像时都使用商标符号，而是仅以编辑方式使用这些名称、标识和图像，以维护商标所有者的利益，且无意侵犯商标权。

本出版物中使用的商品名称、商标、服务标志及类似术语，即使未被明确标识，也不应被视为对其是否受专有权利保护的立场表达。

尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版商均不对可能出现的任何错误或遗漏承担法律责任。出版商对本书所含内容不作任何明示或暗示的保证。

总裁与出版人：Paul Manning

首席编辑：Ewan Buckingham

技术审校：Fabio Claudio Ferracchiati

编辑委员会：Steve Anglin, Mark Beckner, Ewan Buckingham, Gary Cornell, Louise Corrigan, Jim DeWolf, Jonathan Gennick, Jonathan Hassell, Robert Hutchinson, Michelle Lowman, James Markham, Matthew Moodie, Jeff Olson, Jeffrey Pepper, Douglas Pundick, Ben Renow-Clarke, Dominic Shakeshaft, Gwenan Spearing, Matt Wade, Steve Weiss

协调编辑：Kevin Shea

文字编辑：Larissa Shmailo

排版：SPi Global

索引编制：SPi Global

插图制作：SPi Global

封面设计：Anna Ishchenko

全球图书贸易发行由 Springer Science+Business Media New York 负责，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：`orders-ny@springer-sbm.com`，或访问 `www.springeronline.com`。Apress Media, LLC 是加利福尼亚州的有限责任公司，其唯一成员（所有者）是 Springer Science + Business Media Finance Inc (SSBM Finance Inc)。SSBM Finance Inc 是一家特拉华州公司。

如需了解翻译相关信息，请发送电子邮件至 `rights@apress.com`，或访问 `www.apress.com`。

Apress 及 friends of ED 的书籍可批量购买用于学术、企业或促销用途。大多数图书也提供电子书版本和许可证。如需更多信息，请参考我们的特殊批量销售–电子书许可网页：`www.apress.com/bulk-sales`。

作者在本文中引用的任何源代码或其他补充材料，读者可在 `www.apress.com/9781430257882` 获取。有关如何找到本书源代码的详细信息，请访问 `www.apress.com/source-code/`。

谨以此书献给我亲爱的妻子 Jacqui Griffyth。

## 目录概览

关于作者



关于技术审校者

![image](img/sq1.jpg)第 1 章：将 ASP.NET MVC 置于上下文中

![image](img/sq1.jpg)第 2 章：你的第一个 MVC 应用程序

![image](img/sq1.jpg)第 3 章：MVC 模式

![image](img/sq1.jpg)第 4 章：必备语言特性

![image](img/sq1.jpg)第 5 章：使用 Razor

![image](img/sq1.jpg)第 6 章：MVC 必备工具

![image](img/sq1.jpg)第 7 章：SportsStore：一个真实的应用

![image](img/sq1.jpg)第 8 章：SportsStore：导航

![image](img/sq1.jpg)第 9 章：SportsStore：完成购物车

![image](img/sq1.jpg)第 10 章：SportsStore：移动端

![image](img/sq1.jpg)第 11 章：SportsStore：管理

![image](img/sq1.jpg)第 12 章：SportsStore：安全与收尾工作

![image](img/sq1.jpg)第 13 章：部署

![image](img/sq1.jpg)第 14 章：MVC 项目概览

![image](img/sq1.jpg)第 15 章：URL 路由

![image](img/sq1.jpg)第 16 章：高级路由特性

![image](img/sq1.jpg)第 17 章：控制器与动作

![image](img/sq1.jpg)第 18 章：过滤器

![image](img/sq1.jpg)第 19 章：控制器可扩展性

![image](img/sq1.jpg)第 20 章：视图

![image](img/sq1.jpg)第 21 章：辅助方法

![image](img/sq1.jpg)第 22 章：模板化辅助方法

![image](img/sq1.jpg)第 23 章：URL 与 Ajax 辅助方法

![image](img/sq1.jpg)第 24 章：模型绑定

![image](img/sq1.jpg)第 25 章：模型验证

![image](img/sq1.jpg)第 26 章：捆绑

![image](img/sq1.jpg)第 27 章：Web API 与单页应用

索引

## 目录

关于作者

关于技术审校者

![images](img/sq1.jpg)第 1 章：将 ASP.NET MVC 置于上下文中

了解 ASP.NET 的历史

ASP.NET Web Forms 有什么问题？

当今的 Web 开发

Web 标准与 REST

敏捷与测试驱动开发

Ruby on Rails

Node.js

ASP.NET MVC 的主要优势

MVC 架构

可扩展性

对 HTML 和 HTTP 的严格控制

可测试性

强大的路由系统

基于 ASP.NET 平台的最佳部分构建

现代化 API

ASP.NET MVC 是开源的

我需要了解什么？

本书的结构是怎样的？

第一部分：介绍 ASP.NET MVC 5

第二部分：ASP.NET MVC 详解

本版有哪些新内容？



