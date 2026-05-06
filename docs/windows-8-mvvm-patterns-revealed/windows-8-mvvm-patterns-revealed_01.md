# Windows 8 MVVM 模式揭秘

涵盖 C# 和 JavaScript

Ashish Ghoda

**Windows 8 MVVM 模式揭秘**

版权所有 © 2012 由 Ashish Ghoda 持有

本作品受版权保护。出版商保留所有权利，无论是整体还是部分材料，具体包括翻译、重印、重用插图、朗诵、广播、以缩微胶卷或任何其他物理方式复制，以及信息存储与检索的传输、电子改编、计算机软件，或目前已知或今后开发的任何类似或不同方法的权利。与评论或学术分析相关的简短摘录，或专门为输入计算机系统并执行而提供的材料（仅供购买者独家使用）不受此法律限制。本出版物或其部分的复制仅允许在出版商所在地现行版权法的规定下进行，且使用许可必须始终从 Springer 获取。使用许可可通过版权清算中心的 `RightsLink` 获取。违反行为将根据相应版权法受到起诉。

ISBN-13（平装）：978-1-4302-4908-5

ISBN-13（电子版）：978-1-4302-4909-2

本书中可能出现商标名称、标识和图像。我们不会在每次出现商标名称、标识或图像时都使用商标符号，而是仅以编辑方式使用这些名称、标识和图像，以维护商标所有者的利益，并无意侵犯商标权。

本出版物中使用的商品名称、商标、服务标志及类似术语，即使未被明确标识，也不应被视为对其是否受专有权利保护的表达意见。

尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版商均不对可能出现的任何错误或遗漏承担法律责任。出版商对本书所含内容不作任何明示或暗示的担保。

总裁与出版商：Paul Manning

首席编辑：Ewan Buckingham

技术审校：Fabio Claudio Ferracchiati

编辑委员会：Steve Anglin, Mark Beckner, Ewan Buckingham, Gary Cornell, Louise Corrigan, Morgan Ertel, Jonathan Gennick, Jonathan Hassell, Robert Hutchinson, Michelle Lowman, James Markham, Matthew Moodie, Jeff Olson, Jeffrey Pepper, Douglas Pundick, Ben Renow-Clarke, Dominic Shakeshaft, Gwenan Spearing, Matt Wade, Tom Welsh

协调编辑：Anamika Panchoo

文字编辑：Lori Cavanaugh

排版：SPi Global

索引编制：SPi Global

插图制作：SPi Global

封面设计：Anna Ishchenko

全球图书贸易发行由 Springer Science+Business Media New York 负责，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：`orders-ny@springer-sbm.com`，或访问 `www.springeronline.com`。Apress Media, LLC 是一家加利福尼亚有限责任公司，其唯一成员（所有者）是 Springer Science + Business Media Finance Inc (SSBM Finance Inc)。SSBM Finance Inc 是一家**特拉华州**公司。

如需翻译相关信息，请发送电子邮件至 `rights@apress.com`，或访问 `www.apress.com`。

Apress 及 friends of ED 的书籍可批量购买用于学术、企业或促销用途。大多数图书也提供电子版及许可证。如需更多信息，请参考我们的特殊批量销售–电子书许可网页：`www.apress.com/bulk-sales`。

作者在本文中引用的任何源代码或其他补充材料，读者可在 `www.apress.com` 获取。有关如何查找本书源代码的详细信息，请访问 `www.apress.com/source-code/`。



*谨以此书献给我的祖父母（Nayansukhray 和 Kumud Ghoda、Mahavir 和 Sarala Majmudar）、父母（Jitendra 和 Varsha Ghoda）、妹妹（Kruti Vaishnav）以及我亲爱的家人（Pratixa、Gyan 和 Anand Ghoda），是他们的祝福、牺牲、持续的支持与鼓励，让我得以实现这个梦想。*

——阿什什·戈达

