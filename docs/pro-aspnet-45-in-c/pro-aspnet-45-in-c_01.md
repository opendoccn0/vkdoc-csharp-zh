# Pro ASP.NET 4.5 in C# 专业 C#版 ASP.NET 4.5

![image](img/FM-00.jpg)

Adam Freeman 亚当·弗里曼

![image](img/FM-01.jpg)

**Pro ASP.NET 4.5 in C# 专业 C#版 ASP.NET 4.5**

版权所有 © 2013 亚当·弗里曼

本作品受版权保护。出版商保留所有权利，无论涉及材料的全部或部分，特别是翻译、重印、重用插图、朗诵、广播、以缩微胶片或任何其他物理方式复制，以及传输或信息存储与检索、电子改编、计算机软件，或使用目前已知或今后开发的类似或不同方法。法律保留的例外情况包括与评论或学术分析相关的简短摘录，或专门为在计算机系统上输入和执行而提供的材料，仅供作品购买者专用。仅可根据出版商所在地现行版权法的规定，允许复制本出版物或其部分内容，且必须始终从 Springer 获得使用许可。可通过版权清算中心的 RightsLink 获取使用许可。违反者将根据相应版权法被起诉。

ISBN-13（平装本）：978-1-4302-4254-3

ISBN-13（电子版）：978-1-4302-4255-0

本书中可能出现商标名称、标识和图像。我们并非在每次出现商标名称、标识或图像时都使用商标符号，而是仅以编辑方式使用这些名称、标识和图像，以维护商标所有者的利益，且无意侵犯商标权。

本出版物中使用的商品名称、商标、服务标志和类似术语，即使未明确标识，也不应被视为对其是否受专有权利保护的表达意见。

尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑或出版商均不对可能出现的任何错误或遗漏承担法律责任。出版商对本书所含材料不作任何明示或暗示的保证。

总裁兼出版商：Paul Manning 保罗·曼宁

首席编辑：Ewan Buckingham 尤恩·白金汉

技术审校：Fabio Claudio Ferracchiati 法比奥·克劳迪奥·费拉基亚蒂

编辑委员会：Steve Anglin, Mark Beckner, Ewan Buckingham, Gary Cornell, Louise Corrigan, Morgan Ertel, Jonathan Gennick, Jonathan Hassell, Robert Hutchinson, Michelle Lowman, James Markham, Matthew Moodie, Jeff Olson, Jeffrey Pepper, Douglas Pundick, Ben Renow-Clarke, Dominic Shakeshaft, Gwenan Spearing, Matt Wade, Tom Welsh

协调编辑：Christine Ricketts 克里斯汀·里基茨

文字编辑：Ann Dickson 安·迪克森 和 James Compton 詹姆斯·康普顿

排版：SPi Global

索引编制：SPi Global

美术设计：SPi Global

封面设计：Anna Ishchenko 安娜·伊先科

全球图书贸易发行由 Springer Science+Business Media New York 负责，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：`orders-ny@springer-sbm.com`，或访问 `www.springeronline.com`。Apress Media, LLC 是一家加利福尼亚有限责任公司，其唯一成员（所有者）是 Springer Science + Business Media Finance Inc (SSBM Finance Inc)。SSBM Finance Inc 是一家特拉华州公司。

如需翻译相关信息，请发送电子邮件至 `rights@apress.com`，或访问 `www.apress.com`。

Apress 及 friends of ED 的书籍可批量购买用于学术、企业或促销用途。大多数图书也提供电子版和许可证。如需更多信息，请参考我们的特殊批量销售–电子书许可网页：`www.apress.com/bulk-sales`。

作者在本文中引用的任何源代码或其他补充材料，读者可在 `www.apress.com` 获取。有关如何查找本书源代码的详细信息，请访问 `www.apress.com/source-code/`。

谨以此书纪念我的母亲 Joan Freeman 琼·弗里曼。1950 年 3 月 3 日 – 2013 年 2 月 25 日



（同时献给我的妻子雅基·格里菲斯。她依然健在。多年来，我所有的书都献给了她，我不想打破这个传统。）

## 内容概览

关于作者

关于技术审校

致谢

![image](img/sqpart.jpg)第一部分：入门

![image](img/sq1.jpg)第 1 章：你的第一个 ASP.NET 应用程序

![image](img/sq1.jpg)第 2 章：将 ASP.NET 置于上下文中

![image](img/sq1.jpg)第 3 章：C#语言核心特性

![image](img/sq1.jpg)第 4 章：使用 jQuery

![image](img/sq1.jpg)第 5 章：必备开发工具

![image](img/sq1.jpg)第 6 章：SportsStore：一个真实的应用

![image](img/sq1.jpg)第 7 章：SportsStore：导航与购物车

![image](img/sq1.jpg)第 8 章：SportsStore：完成购物车

![image](img/sq1.jpg)第 9 章：SportsStore：管理

![image](img/sq1.jpg)第 10 章：SportsStore：部署

![image](img/sq1.jpg)第 11 章：可测试的 Web 应用

![image](img/sqpart.jpg)第二部分：ASP.NET 核心平台

![image](img/sq1.jpg)第 12 章：使用 Web Forms

![image](img/sq1.jpg)第 13 章：生命周期与上下文

![image](img/sq1.jpg)第 14 章：模块

![image](img/sq1.jpg)第 15 章：处理程序

![image](img/sq1.jpg)第 16 章：页面与控件生命周期事件

![image](img/sq1.jpg)第 17 章：管理请求执行

![image](img/sq1.jpg)第 18 章：管理状态数据

![image](img/sq1.jpg)第 19 章：缓存

![image](img/sq1.jpg)第 20 章：输出缓存

![image](img/sq1.jpg)第 21 章：错误处理

![image](img/sq1.jpg)第 22 章：管理路径

![image](img/sq1.jpg)第 23 章：URL 路由

![image](img/sq1.jpg)第 24 章：高级 URL 路由

![image](img/sq1.jpg)第 25 章：身份验证与授权

![image](img/sq1.jpg)第 26 章：成员资格

![image](img/sq1.jpg)第 27 章：ASP.NET 配置

![image](img/sq1.jpg)第 28 章：异步请求处理

![image](img/sqpart.jpg)第三部分：表单与控件

![image](img/sq1.jpg)第 29 章：使用控件

![image](img/sq1.jpg)第 30 章：表单与请求验证

![image](img/sq1.jpg)第 31 章：创建自定义控件

![image](img/sq1.jpg)第 32 章：有状态控件

![image](img/sq1.jpg)第 33 章：服务器端 HTML 元素

![image](img/sq1.jpg)第 34 章：模型绑定

![image](img/sq1.jpg)第 35 章：数据绑定

![image](img/sq1.jpg)第 36 章：基本数据控件

![image](img/sq1.jpg)第 37 章：复杂数据控件

![image](img/sq1.jpg)第 38 章：其他 ASP.NET 控件



## 第四部分：客户端开发

- 第 39 章：管理脚本和样式
- 第 40 章：Ajax 与 Web 服务
- 第 41 章：客户端验证
- 第 42 章：面向移动设备
- 索引

## 目录

- 关于作者
- 关于技术审校
- 致谢

