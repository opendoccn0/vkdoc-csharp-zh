
![](img/cover.jpeg)

![图片 1](img/index-1_1.png)

![图片 2](img/index-1_2.png)

![图片 3](img/index-1_3.jpg)

![图片 4](img/index-1_4.png)

![图片 5](img/index-1_5.png)

![图片 6](img/index-1_6.png)

`cyan`

`yellOW`

`MaGenTa`

`Black`

`PanTOne 123 c`

`BOOks fOR PROfessIOnals By PROfessIOnals®`

`The eXPeRT’s VOICE® In .neT`

**配套**

**电子书已提供**

**专家级 .NET Micro Framework**

专家

亲爱的读者，

` .NET Micro Fr`

Microsoft .NET Micro Framework 是一个小巧高效的 .NET 运行时环境，用于在资源受限、无法运行 Windows CE 和 .NET Compact Framework 的嵌入式设备上运行托管代码。

作为一名桌面和智能设备应用程序的 .NET 程序员，我长期以来一直热衷于使用`Expert`日常开发工具和编程语言（如 Microsoft Visual Studio 和 C#）对嵌入式微控制器进行编程。自从我第一次在微软移动与嵌入式开发者大会（MEDC）上看到 .NET Micro Framework 的演示以来，我就一直是一名活跃的 Beta 测试者，并定期为该技术的论坛做出贡献。我对这项技术的热情促使我为您撰写了这本书，其中提供了您编写 .NET Micro Framework 程序所需的所有资源。

我首先向您介绍 .NET Micro Framework 及其工具，展示可用的设备，并全面介绍整个基类库。之后，我将教您如何使用和编写托管驱动程序来访问硬件组件，` .NET Micro` 如何使用新的设备 Web 服务配置文件（DPWS）在设备上提供和使用 Web 服务，以及如何编写具有丰富图形用户界面的应用程序。我们还将探讨可扩展的模拟器和模拟器组件。

您会在本书中找到许多实用且可重用的示例和技巧，因此您将能够创建自己的项目。

无论您是 .NET 开发者，还是具有汇编语言、C 或 C++ 背景的传统嵌入式开发者，`amew` 我相信您都会对托管代码和 .NET Micro Framework 为嵌入式开发带来的好处印象深刻。`Framework` 在本书中，我为您提供了一份指南，使您能够从 .NET Micro Framework 中获得一切可能，从而编写出属于您自己的强大、高效的嵌入式应用程序。

Jens Kühner

*使用 C# 和 Microsoft Visual Studio 进行微控制器的嵌入式编程*

配套电子书

`ork`

`TlEsTid TE`

`REla`

关于 $10 电子书版本的详细信息，请参见最后一页

Kühner

ISBN-13: 978-1-59059-973-0

Jens Kühner

ISBN-10: 1-59059-973-X

**源代码在线**

9 0 0 0 0

www.apress.com

分类：编程/.NET

用户级别：高级

9 781590 599730

[www.it-ebooks.info](http://www.it-ebooks.info/)

**此印刷品仅供内容参考——尺寸和颜色不准确**

**7" x 9-1/4" / 精装 / MALLOY**

**(0.875 英寸厚度 -- 448 页 -- 50# Thor)**

[www.it-ebooks.info](http://www.it-ebooks.info/)

`Kuhner_973-XFRONT.fm Page i Thursday, March 27, 2008 4:06 PM`

专家级 .NET Micro Framework

■ ■ ■

Jens Kühner

[www.it-ebooks.info](http://www.it-ebooks.info/)

`Kuhner_973-XFRONT.fm Page ii Thursday, March 27, 2008 4:06 PM`

**专家级 .NET Micro Framework**

**版权所有 © 2008 Jens Kühner**

保留所有权利。未经版权所有者及出版人事先书面许可，不得以任何形式或任何方式（电子或机械，包括影印、录制或任何信息存储检索系统）复制或传播本作品的任何部分。

ISBN-13: 978-1-59059-973-0

ISBN-10: 1-59059-973-X

ISBN-13 (电子版): 978-1-4302-0608-8

ISBN-10 (电子版): 1-4302-0608-X

在美国印刷并装订 9 8 7 6 5 4 3 2 1

本书中可能出现商标名称。我们不在每次出现商标名称时都使用商标符号，仅以编辑方式使用这些名称，以利于商标所有者，无意侵犯商标权。

首席编辑：Dominic Shakeshaft

技术审校：Fabio Claudio Ferracchiati



编辑委员会：Clay Andres、Steve Anglin、Ewan Buckingham、Tony Campbell、Gary Cornell、Jonathan Gennick、Matthew Moodie、Joseph Ottinger、Jeffrey Pepper、Frank Pohlmann、Ben Renow-Clarke、Dominic Shakeshaft、Matt Wade、Tom Welsh

项目经理：Richard Dal Porto

文字编辑：Heather Lang

副制作总监：Kari Brooks-Copony

制作编辑：Liz Berry

排版员：Susan Glinert Stevens

校对员：Lisa Hamilton

索引编制员：Becky Hornyak

插画师：April Milne

封面设计师：Kurt Krames

制作总监：Tom Debolski

本书通过 Springer-Verlag New York, Inc. 在全球图书贸易中发行，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：201-348-4505，电子邮件：`orders-ny@springer-sbm.com`，或访问 `http://www.springeronline.com`。

如需了解翻译相关信息，请直接联系 Apress，地址：2855 Telegraph Avenue, Suite 600, Berkeley, CA 94705。电话：510-549-5930，传真：510-549-5939，电子邮件：`info@apress.com`，或访问 `http://www.apress.com`。

Apress 及 friends of ED 的书籍可批量购买用于学术、企业或推广用途。大多数图书也提供电子书版本和许可证。更多信息，请参考我们的特殊批量销售——电子书许可网页：`http://www.apress.com/info/bulksales`。

本书中的信息按“原样”提供，不提供任何担保。尽管在编写本书时已采取一切预防措施，但作者和 Apress 均不对任何个人或实体因本书所含信息直接或间接导致的任何损失或损害承担任何责任。

本书的源代码可供读者在 `http://www.apress.com` 获取。您可能需要回答与本书相关的问题才能成功下载代码。

`www.it-ebooks.info`

`Kuhner_973-XFRONT.fm` 第 iii 页 2008 年 3 月 27 日，星期四，下午 4:06

*献给我出色的儿子 Marek 和美丽的妻子 Iryna：你们为我的人生增添了美妙的新维度，而我甚至未曾意识到自己缺失了它。*

`www.it-ebooks.info`

`Kuhner_973-XFRONT.fm` 第 iv 页 2008 年 3 月 27 日，星期四，下午 4:06

`www.it-ebooks.info`

`76a2626bcfb21763948a3d635f6fe985`

`Kuhner_973-XFRONT.fm` 第 v 页 2008 年 3 月 27 日，星期四，下午 4:06

## 内容概览

关于作者 . . . xv

关于技术审校 . . . xvii

致谢 . . xix

引言 . . . xxi

**第 1 章** .NET Micro Framework 简介 . . .


