# 精通 Silverlight 5 的 C# 开发

Robert Lair

[www.it-ebooks.info](http://www.it-ebooks.info/)

版权所有 © 2012 Robert Lair。本作品受版权保护。出版商保留所有权利，无论涉及材料的全部或部分，特别是翻译、重印、重用插图、朗诵、广播、微缩胶片复制或任何其他物理方式的复制权，以及传输或信息存储与检索、电子改编、计算机软件，或目前已知或未来开发的任何类似或不同方法的权利。与本评论或学术分析相关的简短摘录，或专门为输入计算机系统并执行而提供的材料（仅供购买者独家使用）不受此法律限制。仅可根据出版商所在地现行版权法的规定复制本出版物或其部分内容，且必须始终获得 Springer 的许可。可通过版权清算中心的 RightsLink 获取使用许可。违反者将根据相应版权法被起诉。

ISBN-13（平装）：978-1-4302-3461-6
ISBN-13（电子版）：978-1-4302-3462-3

本书中可能出现商标名称、标识和图像。我们并非在每次出现商标名称、标识或图像时都使用商标符号，而是仅以编辑方式使用这些名称、标识和图像，以维护商标所有者的利益，且无意侵犯商标权。本出版物中使用的商品名称、商标、服务标志及类似术语，即使未明确标识，也不应被视为对其是否受专有权利保护的表达意见。

尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版商均不对可能出现的任何错误或遗漏承担法律责任。出版商对本书所含内容不作任何明示或暗示的保证。

总裁兼出版商：Paul Manning
首席编辑：Ewan Buckingham
技术审校：Todd Meister
编辑委员会：Steve Anglin, Ewan Buckingham, Gary Cornell, Louise Corrigan, Morgan Ertel, Jonathan Gennick, Jonathan Hassell, Robert Hutchinson, Michelle Lowman, James Markham, Matthew Moodie, Jeff Olson, Jeffrey Pepper, Douglas Pundick, Ben Renow-Clarke, Dominic Shakeshaft, Gwenan Spearing, Matt Wade, Tom Welsh
协调编辑：Jennifer L. Blackwell
文字编辑：Roger LeBlanc
排版：Bytheway Publishing Services
索引编制：SPI Global
插图制作：SPI Global
封面设计：Anna Ishchenko

全球图书贸易发行由 Springer Science+Business Media New York 负责，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：orders-ny@springer-sbm.com，或访问 [www.springeronline.com](http://www.springeronline.com)。

如需翻译相关信息，请发送电子邮件至 rights@apress.com，或访问 [www.apress.com](http://www.apress.com)。

Apress 和 friends of ED 的书籍可批量购买用于学术、企业或促销用途。大多数图书也提供电子版和许可证。更多信息，请参考我们的特殊批量销售–电子书许可网页：[www.apress.com/bulk-sales](http://www.apress.com/bulk-sales)。

作者在本文中引用的任何源代码或其他补充材料，读者可在 [www.apress.com](http://www.apress.com) 获取。有关如何查找本书源代码的详细信息，请访问 [www.apress.com/source-code](http://www.apress.com/source-code)。

[www.it-ebooks.info](http://www.it-ebooks.info/)

*致麦克斯，我为你感到骄傲。——爸爸*

[www.it-ebooks.info](http://www.it-ebooks.info/)

## 目录

- 关于作者
- 关于技术审校
- 致谢
- 引言
- 第 1 章：欢迎使用 Silverlight 5
  - 用户界面的演变
  - 富互联网应用程序解决方案
  - 什么是 Silverlight？
  - Silverlight 的优势
    - 跨平台/跨浏览器支持
    - .NET Framework 的跨平台版本
    - 使用熟悉的技术
    - 小型运行时与简单部署
  - Silverlight 开发环境
  - 本章小结
- 第 2 章：Visual Studio 2010 简介
  - 什么是 Visual Studio？

# Visual Studio 2010 的新特性？

* [支持多显示器](#支持多显示器) 12
* [源代码编辑器缩放支持](#源代码编辑器缩放支持) 13
* [扩展管理器](#扩展管理器) 20

v

[www.it-ebooks.info](http://www.it-ebooks.info/)

**目录**

* [在 Visual Studio 中构建你的第一个 Silverlight 应用程序](#在-visual-studio-中构建你的第一个-silverlight-应用程序) 21
    * [动手实践：Silverlight 5 中的 Hello World](#动手实践silverlight-5-中的-hello-world) 21

## 在 Visual Studio 中构建你的第一个 Silverlight 应用程序

### 动手实践：Silverlight 5 中的 Hello World