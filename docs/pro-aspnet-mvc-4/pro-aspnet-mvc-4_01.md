# Pro ASP.NET MVC 4

版权所有 © 2012 亚当·弗里曼

本作品受版权保护。出版商保留所有权利，无论是涉及材料的全部还是部分，特别是翻译、重印、重用插图、朗诵、广播、在缩微胶片或任何其他物理方式上复制，以及信息存储与检索的传输、电子改编、计算机软件，或现在已知或以后开发的类似或不同方法的权利。免除此法律保留的是与评论或学术分析相关的简短摘录，或专门为输入计算机系统并执行而提供的材料，仅供作品购买者独家使用。本出版物或其部分的复制仅允许在出版商所在地现行版权法的规定下进行，且使用许可必须始终从 Springer 获取。使用许可可通过 Copyright Clearance Center 的 RightsLink 获得。违反者将根据相应的版权法被起诉。

ISBN-13（平装）：978-1-4302-4236-9

ISBN-13（电子版）：978-1-4302-4237-6

本书中可能出现商标名称、标识和图像。我们并非在每次出现商标名称、标识或图像时都使用商标符号，而是仅以编辑方式使用这些名称、标识和图像，以维护商标所有者的利益，且无意侵犯商标权。

本出版物中使用的商品名称、商标、服务标志及类似术语，即使未明确标识，也不应被视为对其是否受专有权利保护的看法。

尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑或出版商均不对可能出现的任何错误或遗漏承担法律责任。出版商对本书所含内容不作任何明示或暗示的保证。

总裁兼出版商：保罗·曼宁

首席编辑：尤安·白金汉

技术审阅者：法比奥·克劳迪奥·费拉基亚蒂

编辑委员会：史蒂夫·安格林、马克·贝克纳、尤安·白金汉、加里·康奈尔、路易丝·科里根、摩根·埃特尔、乔纳森·根尼克、乔纳森·哈塞尔、罗伯特·哈钦森、米歇尔·洛曼、詹姆斯·马卡姆、马修·穆迪、杰夫·奥尔森、杰弗里·佩珀、道格拉斯·庞迪克、本·雷诺-克拉克、多米尼克·谢克沙夫特、格温南·斯皮林、马特·韦德、汤姆·韦尔什

协调编辑：克里斯汀·里基茨

文字编辑：劳拉·劳里和金伯利·伯顿-韦斯曼

排版：克里斯汀·里基茨

索引编制：SPi Global

插图制作：SPi Global

封面设计：安娜·伊什琴科

全球图书贸易发行由 Springer Science+Business Media New York 负责，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：`orders-ny@springer-sbm.com`，或访问 [`www.springeronline.com`](http://www.springeronline.com)。Apress Media, LLC 是加利福尼亚州的有限责任公司，其唯一成员（所有者）是 Springer Science + Business Media Finance Inc (SSBM Finance Inc)。SSBM Finance Inc 是特拉华州的一家公司。

有关翻译信息，请发送电子邮件至 `rights@apress.com`，或访问 [`www.apress.com`](http://www.apress.com)。

Apress 和 friends of ED 的书籍可批量购买用于学术、企业或促销用途。大多数图书也提供电子书版本和许可证。如需更多信息，请参考我们的特殊批量销售–电子书许可网页：[`www.apress.com/bulk-sales`](http://www.apress.com/bulk-sales)。

作者在本文中引用的任何源代码或其他补充材料，读者可在 [`www.apress.com`](http://www.apress.com) 获取。有关如何找到本书源代码的详细信息，请访问 [`www.apress.com/source-code/`](http://www.apress.com/source-code/)。

*谨以此书献给我亲爱的妻子，杰奎·格里菲斯。*

## 内容概览

![图片](img/square.jpg) 目录

![图片](img/square.jpg) 关于作者

![图片](img/square.jpg) 关于技术审阅者

![图片](img/square.jpg) 致谢

![图片](img/square.jpg) 第 1 部分：ASP.NET MVC 4 介绍

![图片](img/square.jpg) 第 1 章：核心理念是什么？

![图片](img/square.jpg) 第 2 章：你的第一个 MVC 应用程序

![图片](img/square.jpg) 第 3 章：MVC 模式

![图片](img/square.jpg) 第 4 章：基本语言特性

![图片](img/square.jpg) 第 5 章：使用 Razor

![图片](img/square.jpg) 第 6 章：MVC 的基本工具

![图片](img/square.jpg) 第 7 章：SportsStore——一个真实的应用

![图片](img/square.jpg) 第 8 章：SportsStore：导航

![图片](img/square.jpg) 第 9 章：SportsStore：完成购物车

![图片](img/square.jpg) 第 10 章：SportsStore：管理

![图片](img/square.jpg) 第 11 章：SportsStore：安全与收尾工作

![图片](img/square.jpg) 第 2 部分：ASP.NET MVC 4 详解

![图片](img/square.jpg) 第 12 章：MVC 项目概述

![图片](img/square.jpg) 第 13 章：URL 路由

![图片](img/square.jpg) 第 14 章：高级路由特性

![图片](img/square.jpg) 第 15 章：控制器与动作

![图片](img/square.jpg) 第 16 章：过滤器

![图片](img/square.jpg) 第 17 章：控制器可扩展性

![图片](img/square.jpg) 第 18 章：视图

![图片](img/square.jpg) 第 19 章：辅助方法

![图片](img/square.jpg) 第 20 章：模板化辅助方法

![图片](img/square.jpg) 第 21 章：URL 和 Ajax 辅助方法

![图片](img/square.jpg) 第 22 章：模型绑定

![图片](img/square.jpg) 第 23 章：模型验证

![图片](img/square.jpg) 第 24 章：捆绑包与显示模式

![图片](img/square.jpg) 第 25 章：Web API

![图片](img/square.jpg) 第 26 章：部署

![图片](img/square.jpg) 索引



