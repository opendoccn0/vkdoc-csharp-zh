# 初识 Windows 8.1

![image](img/FM-00.jpg)

Mike Halsey

![image](img/FM-01.jpg)

## **初识 Windows 8.1**

版权所有 © 2013 Mike Halsey

本作品受版权保护。出版商保留所有权利，无论是涉及材料的全部或部分，特别是翻译、重印、重用插图、朗诵、广播、微缩胶片复制或任何其他物理方式的复制权，以及电子改编、计算机软件或现在已知或以后开发的类似或不同方法的传输或信息存储与检索权。此法律保留的例外情况包括与评论或学术分析相关的简短摘录，或专门为在计算机系统上输入和执行而提供的材料，仅供作品购买者独家使用。仅可根据出版商所在地现行版权法的规定复制本出版物或其部分内容，并且必须始终从 Springer 获得使用许可。使用许可可通过 Copyright Clearance Center 的 RightsLink 获取。违反者将根据相应的版权法被起诉。

ISBN-13 (平装): 978-1-4302-6358-6

ISBN-13 (电子版): 978-1-4302-6359-3

本书中可能出现商标名称、徽标和图像。我们不以每次出现商标名称、徽标或图像时都使用商标符号，而是仅以编辑方式使用这些名称、徽标和图像，以利于商标所有者，且无意侵犯商标权。

本出版物中使用商品名称、商标、服务标志和类似术语，即使未明确标识，也不应被视为对其是否受所有权保护的表达意见。

尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑或出版商均不对可能出现的任何错误或遗漏承担法律责任。出版商对本书所含内容不作任何明示或暗示的保证。

总裁兼出版人：Paul Manning

首席编辑：Jonathan Hassell

技术审校：Brent Schooley 和 Ian Bennett

编辑委员会：Steve Anglin, Mark Beckner, Ewan Buckingham, Gary Cornell, Louise Corrigan, Morgan Ertel, Jonathan Gennick, Jonathan Hassell, Robert Hutchinson, Michelle Lowman, James Markham, Matthew Moodie, Jeff Olson, Jeffrey Pepper, Douglas Pundick, Ben Renow-Clarke, Dominic Shakeshaft, Gwenan Spearing, Matt Wade, Tom Welsh

协调编辑：Katie Sullivan

文字编辑：Kimberly Burton

排版：SPi Global

索引编制：SPi Global

美术设计：SPi Global

封面设计：Anna Ishchenko

全球图书贸易发行由 Springer Science+Business Media New York 负责，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：`orders-ny@springer-sbm.com`，或访问 `www.springeronline.com`。Apress Media, LLC 是加利福尼亚州的有限责任公司，其唯一成员（所有者）是 Springer Science + Business Media Finance Inc (SSBM Finance Inc)。SSBM Finance Inc 是特拉华州的一家公司。

有关翻译信息，请发送电子邮件至 `rights@apress.com`，或访问 `www.apress.com`。

Apress 和 friends of ED 的书籍可批量购买用于学术、企业或促销用途。大多数图书也提供电子版和许可证。如需更多信息，请参考我们的特殊批量销售–电子书许可网页：`www.apress.com/bulk-sales`。

作者在本文中引用的任何源代码或其他补充材料，读者可在 `www.apress.com` 获取。有关如何找到您图书源代码的详细信息，请访问 `www.apress.com/source-code/`。

四年前，我自出版了第一本关于 Windows 的书。本书是那本书的后续之作。因此，我想将本书献给每一个怀有成为作家梦想的人……永不放弃。

## 目录概览

关于作者

关于技术审校

致谢

引言

![image](img/sq1.jpg)第 1 章：Windows 8.1 简介

![image](img/sq1.jpg)第 2 章：熟悉 Windows 8.1 操作环境

![image](img/sq1.jpg)第 3 章：连接网络

![image](img/sq1.jpg)第 4 章：与家人和朋友共享

![image](img/sq1.jpg)第 5 章：整理和搜索您的计算机

![image](img/sq1.jpg)第 6 章：打印和管理打印机

![image](img/sq1.jpg)第 7 章：畅享游戏、照片、音乐和视频

![image](img/sq1.jpg)第 8 章：最大化您的生产力

![image](img/sq1.jpg)第 9 章：个性化您的 Windows 体验

![image](img/sq1.jpg)第 10 章：让 Windows 8.1 更易访问和更易用

![image](img/sq1.jpg)第 11 章：保护您、您的文件和计算机的安全

![image](img/sq1.jpg)第 12 章：维护和备份您的计算机与文件

![image](img/sq1.jpg)第 13 章：高级配置与自定义

![image](img/sq1.jpg)第 14 章：虚拟化入门

![image](img/sq1.jpg)第 15 章：在您的计算机上安装 Windows 8.1

![image](img/sq1.jpg)附录 A：Windows 8 触控手势

![image](img/sq1.jpg)附录 B：Windows 8 快捷键

![image](img/sq1.jpg)附录 C：用于搜索的高级查询语法

![image](img/sq1.jpg)附录 D：升级您的计算机

索引

### 目录

关于作者

关于技术审校

致谢

引言

![images](img/sq1.jpg)第 1 章：Windows 8.1 简介

什么是 Windows 8.1？

Windows 8.1 和 Windows RT 有什么区别？

Windows 8.1 与 Windows 7 和 Windows Vista 有何不同

Windows 8.1 与 Windows XP 有何不同

32 位 (x86) 和 64 位 (x64) 解释

Windows 8.1 有哪些新功能？

开始屏幕

刷新和重置

Windows To Go

Hyper-V

存储空间

SkyDrive 集成

安全启动

还有哪些新功能？

配置 Windows 8.1 锁定屏幕

在锁定屏幕上使用 PIN 码或图片密码

更改您的登录方式

掌握 Windows 8.1 中的触控操作

在 Windows 8.1 中使用屏幕键盘