![](img/A978-1-4842-3138-8_CoverFigure.jpg)

![A978-1-4842-3138-8_CoverFigure.jpg](img/A978-1-4842-3138-8_CoverFigure.jpg) Stacy Simpkins《SharePoint 故障排除：工具、最佳实践、PowerShell 单行命令与脚本完全指南》

![A449972_1_En_BookFrontmatter_Figa_HTML.png](img/A449972_1_En_BookFrontmatter_Figa_HTML.png)

本书作者引用的任何源代码或其他补充材料，读者均可通过本书产品页面在 GitHub 上获取，网址为 [`www.apress.com/9781484231371`](http://www.apress.com/9781484231371)。如需更详细信息，请访问 [`http://www.apress.com/source-code`](http://www.apress.com/source-code)。ISBN 978-1-4842-3137-1 电子书 ISBN 978-1-4842-3138-8 [`doi.org/10.1007/978-1-4842-3138-8`](https://doi.org/10.1007/978-1-4842-3138-8) 美国国会图书馆控制号：2017960834 © Stacy Simpkins 2017 本作品受版权保护。出版商保留所有权利，无论涉及全部或部分材料，具体包括翻译、重印、插图复用、朗诵、广播、微缩胶片或其他任何物理形式的复制权，以及电子改编、计算机软件或现在已知或未来开发的类似或不同方法的传输、信息存储与检索权。本书中可能出现商标名称、标识和图像。对于商标名称、标识或图像的每次出现，我们并未使用商标符号，而是仅以编辑方式使用这些名称、标识和图像，以维护商标所有者的利益，无意侵犯商标权。本出版物中使用的商品名称、商标、服务标志及类似术语，即使未明确标识，也不应被视为对其是否受专有权利保护的立场表达。尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版商均不对可能存在的任何错误或遗漏承担法律责任。出版商对本书所含内容不作任何明示或暗示的担保。本书采用无酸纸印刷。全球图书贸易由 Springer Science+Business Media New York 发行，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：orders-ny@springer-sbm.com，或访问 www.springeronline.com。Apress Media, LLC 是一家加利福尼亚有限责任公司，其唯一成员（所有者）是 Springer Science + Business Media Finance Inc (SSBM Finance Inc)。SSBM Finance Inc 是一家特拉华州公司。谨以此书献给 Saanvi、Owen、Willow、Oaklyn 和 Weston。

## 引言

本引言从宏观层面概述了本书讨论的主题。本书假设您已拥有一个可用于执行练习的开发 SharePoint 环境。如果您没有开发场，并且不确定创建开发场所需的步骤，建议您获取我的另一本书《构建 SharePoint 2016 家庭实验室：模拟真实 SharePoint 测试环境的操作指南》（Apress，2016 年）。虽然可以独立阅读每个章节，但部分章节的内容会建立在前面章节的基础上，或假设读者具备一定的 SharePoint 基础知识。以下是本书的宏观概览。

## 第 1 章：最小权限的 SharePoint 构建

本章深入讨论了使用最小权限原则构建 SharePoint 场。它开始层层剖析故障排除的“洋葱”，并解释了为什么最小权限构建对于故障排除至关重要。

## 第 2 章：良好构建的关键设置

本章是涵盖良好构建关键设置的两部分内容中的第一部分。您将了解 SQL 别名、MSDTC、IIS WAMREG 和 DCOM、网络服务以及场帐户的本地安全需求。

## 第 3 章：良好构建的更多关键设置

本章完成了关于文件系统中关键设置的讨论，内容涉及 App Fabric 和分布式缓存、用户配置文件同步、发布基础架构、帐户管理、日志记录位置和级别，以及基于路径与基于主机标头（也称为主机命名的网站集）的对比。

## 第 4 章：文件、虚拟映射和 IIS 设置

本章探讨了 SharePoint 对 Windows 服务器文件系统所做的更改，并讨论了这与 IIS 的关系。本章将审视 IIS 日志记录，并开启关于 IIS 日志、SharePoint 日志和 Windows 日志之间联系的讨论。

## 第 5 章：数据库与安全操作

本章将打开 SQL Server Management Studio，查看 SQL Server 设置、数据库设置、服务器角色、数据库映射、SQL 日志记录，以及从 SSMS 和/或 SQL Server 配置中执行的各种与 SharePoint 数据库安全操作相关的 PowerShell 和/或命令行操作。

## 第 6 章：SQL 备份与还原及有用的 CLI

本章涵盖更多与 SQL 相关的主题，例如 SQL 数据库备份和还原选项、非附加还原、SQL 文件还原以及 PowerShell 网站集备份和还原。我们将研究一些 Windows 操作系统命令，这些命令能提供有用的故障排除信息，包括 `systeminfo`、`ncpa.cpl`、`msinfo32`、`SC` 等，同时我会讲解如何寻找故障排除问题的答案。

## 第 7 章：搜索配置与故障排除

本章进一步深入剖析故障排除的“洋葱”，涉及搜索相关问题、使用 PowerShell 进行搜索配置以及搜索服务应用程序。我们将研究一些很酷的脚本，并对搜索功能进行相当深入的探讨。

## 第 8 章：服务故障排除

本章探讨用户配置文件同步连接、Excel Services、Office Web 应用程序连接以及 Office Web 应用程序修补的故障排除。我们将研究托管元数据术语库，并讨论其与用户配置文件服务的连接。我将讨论 `web.config` 修改，以及如何使用 PowerShell 判断 `web.config` 是否被修改。除了查看 `web.config`，PowerShell 还将用于查询计时器作业、日志级别和数据库。最后，使用 PowerShell 取消预配和预配服务。

## 第 9 章：工具：ULS、merge-splogfile 及其他 PowerShell cmdlet

本章主要关注 ULS 日志、ULS 查看器、`merge-splogfile` 以及其他与 Windows 日志相关的 PowerShell cmdlet。它讨论了 ULS 查看器的众多设置以及各种场景和方法。本章解释了 SharePoint 与 Windows 事件日志之间的联系，帮助读者理解如何解读日志信息，以及如何使用和配置日志记录系统。

## 第 10 章：工具：网络数据包工具与页面性能

本章讨论了 ProcMon、WireShark、Fiddler、NetMon、开发者仪表板等工具的使用！还涵盖了一些用于查看网络数据包、IIS 日志和页面加载性能的其他工具。

## 第 11 章：工具：SharePoint 运行状况分析器揭秘

本章讨论了 SharePoint 运行状况分析器报告、SharePoint 日志性能分析 (PAL) 工具、SharePoint 管理器工具、SharePoint 功能管理工具，最后对这三章关于故障排除工具的内容进行了总结。

## 常用快捷键

本书中会频繁使用键盘快捷键、运行栏和命令。表-A 列出了一些命令及其简要说明。

表-A.

本书中使用的键盘快捷键和命令

| 命令\键盘快捷键 | 运行命令说明 |
| --- | --- |
| Windows 键 + R | 打开运行栏 |
| Cmd | 打开命令窗口 |
| Comexp | 打开组件服务管理器 |
| Compmgmt.msc | 打开计算机管理控制台 |
| ipconfig | 打开 ipconfig 信息 |
| nslookup | 打开 DNS 命令行界面 |
| Ncpa.cpl | 打开网络连接 |
| Regedit | 打开注册表编辑器 |
| Control netconnections | 打开网络连接 |
| Msinfo32 | 打开系统信息 |
| Sysdm.cpl | 打开系统属性 |
| Services.msc | 打开服务控制台 |
| Dsa.msc | 打开 Active Directory 用户和计算机 |
| Dnsmgmt.msc | 打开域名系统管理器 |
| Gpmc.msc | 打开组策略管理器 |
| Control Panel | 打开控制面板 |
| Lusrmgr.msc | 打开本地用户和组管理控制台 |
| Notepad | 打开记事本 |

| `Adsiedit.msc` | 打开 Active Directory 服务接口编辑器 |

## 总结

本书旨在为您提供更广泛的 SharePoint 故障排除工具集，并可能让您更深入地理解文件系统与数据库之间的关系。我们不会深入探讨不受支持的操作，例如修改表，因为这不符合最佳实践；不过，在本书中有几处我们接近了这些操作，因为我们查看了 SharePoint SQL Server 数据库表中的某些表。在编写本书的过程中，没有动物受到伤害，您在本书中看到的所有工具均可免费获取，并可从互联网上下载。

## 致谢

我要感谢我的 Rackspace SharePoint 工程师同事们的贡献：Scott Fawley、J. T. Shoupe、Stephen Swinney、Danny Pugh、Mike Ross、Mike Clarke、Jarod Oliver、Daocheng Li (Richard)、Mark Watts、Ryan Holderread、Brad Slagle 和 Tray Harrison。最初，我计划为这份名单上的每个人提供一份简短的简介；然而，我们未能在印刷前将所有信息汇总。对于名单上的每一位，我衷心感谢你们狂热的支持、出色的 SharePoint 知识以及过去一年来与我分享的智慧。

## 目录

### 第 1 章：​最低权限 SharePoint 构建
1. 为何采用最低权限
2. 预防胜于治疗
3. 本地组成员身份
4. 询问域控制器
5. 场帐户与安装帐户的数据库权限
6. `WSS_Admin_WPG` 本地组成员的文件系统权限
7. 日志文件路径
8. 注册表权限
9. 应用程序池帐户
10. `WSS_WPG` 注册表访问权限
11. IIS 中的应用程序池帐户
12. 使用 PowerShell 重置本地权限和文件
13. 检查最低权限
14. 后续步骤

### 第 2 章：​良好构建的关键设置
1. PowerShell 别名
2. 动词-名词
3. 所有 PowerShell cmdlet 都是对象
4. 以管理员身份运行和 SharePoint 管理控制台
5. 变量实例化
6. 将对象用作故障排除手段
7. 避免滚动截断
8. 枚举网站
9. 步骤 1
10. 步骤 2
11. 用于创建中央管理的 PowerShell 脚本
12. 用于创建服务应用程序的 PowerShell 脚本
13. 使用 `AutoSPInstaller` 构建场
14. `MSDTC` 和 `DCOM` 设置
15. 网络服务权限
16. 场帐户的本地安全设置
17. 后续步骤

### 第 3 章：​良好构建的更多关键设置
1. 用户配置文件同步的 `COM+` 安全设置
2. `App Fabric` 和分布式缓存
3. 用户配置文件同步
4. 修补
5. 发布基础架构与最小下载策略
6. 帐户管理
7. 日志记录位置和级别
8. 基于路径与基于主机名的网站集
9. `HNSC` 或 `HHSC`
10. 后续步骤

### 第 4 章：​文件、虚拟映射和 IIS 设置
1. 遇到奇怪的问题？​
2. SharePoint IIS 站点目录
3. 虚拟映射文件夹
4. SharePoint Web 服务
5. 注册表呢？​

### 第 5 章：​SQL
1. PowerShell
2. 使用 SQL Server 2012/2014 配置 SharePoint 集成报告
3. 场景 1
4. 场景 2

### 第 6 章：​SQL 备份和还原及有用的 CLI 命令
1. 事件 ID 5586

### 第 7 章：​搜索配置和故障排除

### 第 8 章：​服务应用程序故障排除

### 第 9 章：​ULS 查看器

### 第 10 章：​工具：网络数据包工具和页面性能
1. `Wireshark`
2. `Fiddler`
3. `NetMon` 和消息分析器
4. 开发人员仪表板
5. `Webalizer`
6. `Indihiang`
7. `SPS` 场报告实用工具
8. 进程监视器 (`ProcMon`)

### 第 11 章：​工具：SharePoint 运行状况分析器揭秘
1. SharePoint 运行状况分析器工具
2. SharePoint 日志性能分析 (`PAL`) 工具
3. SharePoint 功能管理和清理工具
4. SharePoint 管理器工具
5. 总结

### 索引

### 关于作者和关于技术审阅者
1. 关于作者
2. 关于技术审阅者