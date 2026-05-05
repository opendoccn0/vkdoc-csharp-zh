# 5. SQL

SQL 是 SharePoint 的支柱。并且，当 SQL 配置得当，且服务器大小适当时，SharePoint 将发挥其最佳性能。在本章末尾，我们将综合考虑 SQL 服务器和 SharePoint 服务器，讨论场的整体大小建议。

在前四章中，我讨论了构建一个基本的、最小权限的 SharePoint 场的基础，并研究了那些至少需要伴随、或者更好是整合到自动化构建中的设置。作为其中的一部分，我们研究了使用 PowerShell 和 [`http://autospinstaller.com`](http://autospinstaller.com) 上可用的 AutoSPInstaller 代码进行构建，并讨论了应对场进行的关键设置。我们还研究了 PowerShell 在查找信息和排查设置问题方面的作用。在本章中，我们将结合 SQL 使用 PowerShell。

在第 1 章到第 3 章中，我们研究了建立最小权限构建的过程，并讨论了在场中遇到问题时需要考虑的事项。由于没有一种万能解决方案能解决所有 SharePoint 问题，我们专注于“了解应该是什么”的方法，以便在问题出现时，可以将其与“实际是什么”进行比较。

在第 4 章中，我们更仔细地研究了 GAC 和 IISroot 中的文件系统。在第 4 章中，我们也稍微涉及了注册表。在本章中，我们将检查更多的注册表项，并查看一些有助于排查问题的 SQL 查询。

我谈到了一些在以下情况下使网站解析所需的更改：使用主机标头网站集，或基于路径的网站集名称发生更改时。在那次讨论中，我提到有些设置可以在 SharePoint 之外修改，而许多设置只能通过 SharePoint GUI、使用 SharePoint PowerShell cmdlet 或通过使用 .wsp 文件的 SharePoint 对象模型进行修改。

希望贯穿这几章的一个主题是：SharePoint 不喜欢它不知道的更改。事实上，它会彻底抓狂。也许不是立即，但最终它总会以某种形式或方式出现问题。我描述了一些这样的更改，然后提到应避免手动更改 ACL、文件、文件夹、IIS 设置和 IIS 权限。在本章中，这个主题将继续，只是这次是关于 SQL 的。

有些更改是好的，有些是坏的。事实上，有一个特别的手动更改是安装 SharePoint 所必需的。没有这个更改，我们将寸步难行。我在前面的章节中已经提到过这个设置，我们将进一步讨论它，因为如果 SQL 章节没有它，就像谈论钓鱼却忘了讨论鱼钩一样。还有其他一些 SQL 设置是为了获得更好的性能而进行的，我们将在本章中介绍这些设置。

在灾难恢复期间，你可能需要针对 SQL Server 执行的操作也属于本章内容。有时，你通过 SQL Server Management Studio (SSMS) 执行这些操作，有时你同时使用 SSMS 和 SQL Server 配置管理器。命令行可以确定 SQL 正在侦听的端口；因此，我们将对此进行检查，并与 SQL 配置管理器进行比较。

PowerShell 有时用于管理 SQL，我们将深入了解 SQL PowerShell 模块。说到 PowerShell，我们将了解使用 `backup-spsite` cmdlet 备份网站集与使用 SQL 创建备份有何不同，以及需要记住的事项。我们将面对一个在 .bak 还原过程中有时会出现的问题，并还原在 SQL 中创建的 SQL .bak 文件。



本章包含一些非常酷的 SQL 查询，用于枚举电子邮件列表、查找数据库大小、确定驱动器延迟、列出 SQL 正在使用的文件、显示哪些查询消耗 CPU、获取按数据库划分的 I/O 利用率，以及确定服务器场中数据库的逻辑名称与物理名称。除了这些明确提到的 SQL 查询之外，本章还提供了更多用于故障排除和查找信息的 T-SQL 脚本。

我们还会在本章讨论 SQL 安全性和 SQL 登录。关于 SharePoint 认为其拥有控制权的事项，您应避免修改各种登录或其任何权限的默认设置，因为这肯定会让 SharePoint 感到不满。Todd Klindt 在谈到保持标准化时说得最好：“没有 SQL Server 的‘添乱’，SharePoint 本身就已经足够不可预测了。”

我们将通过一个练习来结束本章，该练习涉及在运行 SQL 2012 或 SQL 2014 的 SQL 服务器上为 SharePoint 2013 安装 SQL Server Reporting Services (SSRS)。

在开始之前，我想指出，我并非脚本专家；但这些脚本都经过审查，并且没有任何专有内容。它们大部分是在互联网上找到的，或者很快就会在有人盗版本书后出现在网上。盗版书籍、音乐和电影是不好的行为，也是你不应该做的事情。同样，在使用 SQL 与 SharePoint 时，也有一些你不应该做的事情。

我真的不应该对此开玩笑，因为如果你真的遇到这种困境，那将一点也不有趣。我指的是 SharePoint 不支持的操作。以下是不受支持的更改列表，直接摘自 Microsoft TechNet 支持文章 [`https://support.microsoft.com/en-us/help/841057/`](https://support.microsoft.com/en-us/help/841057/) 。

不受支持的数据库更改示例包括但不限于以下内容：

*   添加数据库触发器
*   在表中添加新索引或更改现有索引
*   添加、更改或删除任何主键或外键关系
*   更改或删除现有存储过程
*   直接调用现有存储过程，但 SharePoint 协议文档中描述的情况除外：[`https://msdn.microsoft.com/en-us/library/cc339475.aspx`](https://msdn.microsoft.com/en-us/library/cc339475.aspx)
*   添加新的存储过程
*   在“适用于”部分列出的产品的任何数据库的任何表中添加、更改或删除任何数据
*   在“适用于”部分列出的产品的任何数据库的任何表中添加、更改或删除任何列
*   对数据库架构进行任何修改
*   向“适用于”部分列出的产品的任何数据库添加表
*   更改数据库排序规则
*   运行 DBCC_CHECKDB WITH REPAIR_ALLOW_DATA_LOSS（但是，支持运行 DBCC_CHECKDB WITH REPAIR_FAST 和 REPAIR_REBUILD，因为这些命令仅更新关联数据库的索引。）
*   启用 SQL Server 变更数据捕获 (CDC)
*   启用 SQL Server 事务复制
*   启用 SQL Server 合并复制

注意

此列表并非包罗万象，仅作为不应执行的操作的示例。如果在支持通话期间发现不受支持的数据库修改，客户需要还原更改之前存在的最后一个已知良好备份，或者回滚所有数据库修改。

那么，如果客户没有可以回滚到的良好副本，会发生什么？如果客户无法回滚数据库修改，又该怎么办？在这两种情况下，都需要手动恢复时间，因为 Microsoft SharePoint 支持只能在其边界内操作。

在该文章的底部，有一个“适用于”部分，其中包含以下 SharePoint 版本：

*   Microsoft SharePoint Server 2016
*   Microsoft SharePoint Foundation 2013
*   Microsoft SharePoint Server 2013
*   Microsoft SharePoint Foundation 2010
*   Microsoft SharePoint Server 2010
*   Microsoft Office SharePoint Server 2007
*   Microsoft Office Forms Server 2007
*   Microsoft Office SharePoint Portal Server 2003
*   Microsoft Content Management Server 2001 Enterprise Edition
*   Microsoft Windows SharePoint Services 3.0
*   Microsoft Windows SharePoint Services 2.0

就是所有这些版本！没错，这篇文章适用于所有版本的 SharePoint。文章接着说，所有版本“都是使用 SharePoint 开发团队设计的数据库结构进行测试的，并基于该结构批准发布。”这意味着 Microsoft SharePoint 数据库不应被修改，句号！

这是因为“当 Microsoft SharePoint 开发团队或 Microsoft SharePoint 支持代理以外的各方对数据库架构进行更改、修改其数据或针对 SharePoint 数据库执行临时查询时，Microsoft 无法可靠地预测对这些产品操作的影响。”像所有规则一样，也有例外情况，这些“例外情况在文章中间的‘支持的数据库修改’部分中进行了描述。”

例如，有时在支持通话期间，Microsoft 支持人员可能会向客户提供修改数据库的脚本。而且，即使是 Microsoft 支持代理，在每种情况下也需要获得 SharePoint 产品团队的批准，然后才能运行修改数据库的脚本，而不会违反“针对 SharePoint 数据库执行临时查询”的条款。话虽如此，本书中有一些临时查询，它们从 SharePoint 读取数据；但是，这是一个非常重要的但是，它们不会向 SharePoint 写入数据。

这是否意味着如果你只从 SharePoint 数据库读取数据就没问题？嗯，从技术上讲，根据这篇文章，是不行的。但是，根据我的经验，偶尔从 SharePoint 读取数据的查询从未对其造成伤害。我曾见过有人出于某种原因设置了按计划运行的查询。由于 SharePoint 不知道这个手动创建的运行查询的作业，它无法避免“意外的锁定”。修复方法很简单：删除那个愚蠢的作业及其手动查询。

说到不受支持的“读取操作”，Microsoft TechNet 的《读取操作附录》中有这样一段话：“以编程方式或手动方式从 SharePoint 数据库读取数据可能会导致 Microsoft SQL Server 内部出现意外锁定，从而对性能产生不利影响。任何源自非 Microsoft SharePoint 开发团队或 Microsoft SharePoint 支持提供的查询、脚本、.dll 文件（等等）的针对 SharePoint 数据库的读取操作，如果被确定为解决 Microsoft 支持问题的障碍，都将被视为不受支持。”

基本上，归结为这一点：SharePoint 不喜欢它不知道对其数据库、文件系统、注册表和 IIS 所做的更改。SharePoint 希望处于控制之中，如果它发现任何事物不是它认为应该的样子，它就会遇到麻烦。这就是为什么任何安装在服务器场中或服务器场附近、对数据库进行修改的软件都会导致整个服务器场不受支持。根据官方文本，“Microsoft 严格禁止所有对 SharePoint 数据库的第三方修改。因此，安装或使用任何修改 SharePoint 数据库中存储数据的第三方工具将导致整个 SharePoint 服务器场变得不受支持。”



这是否意味着您无法检查数据库完整性、收缩数据库、重新组织索引、清理历史记录或更新统计信息？当然不是！所有这些操作都是完全可以执行的。支持文档“对 Office 服务器产品和 Windows SharePoint Services 所用数据库进行更改的支持”（位于 [`https://support.microsoft.com/en-us/help/932744`](https://support.microsoft.com/en-us/help/932744)）中列出了使用维护计划向导可以安全执行的任务。话虽如此，在计划的维护时段内手动执行这些任务仍然是更好的选择。

保持数据库处于最佳状态、没有空白空间且尽可能小，将有助于保持高性能并减少支持请求。这并不是说您不能运行庞大的数据库，因为如果您为 SQL 提供运行这些“大家伙”所需的 CPU 和 RAM 马力，您完全可以做到。确保 SharePoint 了解这些更改和修改也同样重要。现在，有一些 SharePoint 不一定能感知到的、您可以对 SQL 执行的操作，这些操作将使 SharePoint 正常运行并为其提供更好的性能。

在我们深入探讨能为 SharePoint 带来更好性能的 SQL 配置之前，让我们先退一步，简单谈谈 SQL 安装。如果您还记得在 SharePoint 的最低权限安装中，我们有一个安装帐户，我们曾将其设为域管理员，然后又将其从域管理员组中移除。只要该帐户不是域管理员，而是 SQL 服务器上的本地管理员，我们就可以使用该帐户在 SQL 服务器上安装 SQL。这样做是为了避免 SQL Server 在 Active Directory 中创建自己的服务主体名称 (SPN) 时出现问题。而且，就像 SharePoint 的情况一样，该安装帐户不会运行任何 SQL 服务，就像它不运行任何 SharePoint 服务一样。

一个更好的方法是创建两个最低权限帐户。创建一个 SQL 数据帐户 (`svc_sqldata`) 和一个 SQL 安装帐户 (`svc_sqlinstaller`)。然后，为 SQLInstaller 服务帐户授予 SQL 服务器上的本地管理员权限，以便它可以安装 SQL。确保它不是域管理员，这样就不会创建 SPN，因为当您开始在 SharePoint 中启用 Kerberos 进行身份验证时，这会给您带来问题。现在您有了这两个帐户，您应该使用 SQLInstaller 服务帐户来安装 SQL。当您进入要求您提供用于运行 SQL Server Agent 和 SQL Server Database Engine 的帐户的屏幕时，请使用最低权限方法，为其提供您创建的 SQLdata 服务帐户。使用 SQLdata 服务帐户来运行服务可以创建最低权限的 SQL 安装，因为该帐户不是本地管理员，只是一个没有提升权限的普通域用户。这样，如果有人试图注入一些垃圾代码，该代码所能执行的操作将受到限制。在从 Tailspin Toys 安装中截取的屏幕截图（如图 5-1 所示）中，您可以看到我们创建了一个名为 Tailspintoys\svc_sqldata 的服务帐户来运行 SQL Server Agent 和 SQL Server Database Engine。

![A449972_1_En_5_Fig1_HTML.jpg](img/A449972_1_En_5_Fig1_HTML.jpg)

图 5-1.
用于运行 SQL 的最低权限服务帐户

关于用于 SharePoint 的 SQL 排序规则，互联网上有一些来自顾问和其他人士的帖子，他们会告诉您不应修改默认排序规则，这与 Microsoft 的建议相悖。Microsoft 在帖子 [`https://technet.microsoft.com/en-us/library/cc288970.aspx#section1`](https://technet.microsoft.com/en-us/library/cc288970.aspx#section1) 中建议：“SQL Server 排序规则必须配置为不区分大小写。”他们接着说道：“SQL Server 数据库排序规则必须配置为不区分大小写、区分重音、区分假名类型和区分全半角”，以确保文件名的唯一性与 Windows 操作系统保持一致。

不过，不用担心，如果您已经创建了 SQL 服务器并使用默认排序规则 `SQL_Latin1_General_CP1_CI_AS` 启动了 SharePoint，您的服务器场仍然可以像将默认排序规则更改为 Microsoft 推荐的 `Latin1_General_CI_AS_KS_WS` 后启动的服务器场一样正常运行。图 5-2 显示了 SQL 将使用的默认排序规则，您可以保留它，也可以将其更改为 Microsoft 推荐的排序规则 `Latin1_General_CI_AS_KS_WS`。

![A449972_1_En_5_Fig2_HTML.jpg](img/A449972_1_En_5_Fig2_HTML.jpg)

图 5-2.
将默认 SQL 排序规则更改为 Latin1_General_CI_AS_KS_WS

无论默认排序规则设置为何，SharePoint 都将使用 `Latin1_General_CI_AS_KS_WS` 创建其所有数据库。话虽如此，Microsoft 支持部门建议将图 5-2 中的值更改为图 5-3 中所示的值。图 5-3 显示了 Contoso 服务器场配置数据库的属性，它使用了 `Latin1_General_CI_AS_KS_WS` 排序规则。

![A449972_1_En_5_Fig3_HTML.jpg](img/A449972_1_En_5_Fig3_HTML.jpg)

图 5-3.
SharePoint 创建的 Latin1_General_CI_AS_KS_WS 排序规则

建议使用 `Latin1_General_CI_AS_KS_WS` 作为实例默认排序规则的支持文章位于 [`http://support.microsoft.com/kb/2008668`](http://support.microsoft.com/kb/2008668)。使用默认 SQL 排序规则的服务器场没有任何问题；但这并不意味着您应该（在安装之外）更改排序规则值。不要为 SharePoint 数据库更改它们，也不要在安装 SQL 之后更改它们。这就是那些记录您构建过程的治理文档和运行手册派上用场的地方。请注意，在图 5-4 中，数据库所有者是 SA 帐户，这是因为该数据库是在创建实例时由 SA 创建的，而图 5-3 中的数据库是由 SharePoint 安装创建的。图 5-4 也表明默认排序规则是完全可接受的。

![A449972_1_En_5_Fig4_HTML.jpg](img/A449972_1_En_5_Fig4_HTML.jpg)

图 5-4.
SQL 默认安装创建的 SQL_Latin1_General_CP1_CI_AS 排序规则

另一件要记住的事情是，在为 SharePoint 安装 SQL 时，始终使用 Windows 身份验证模式，如图 5-5 所示。

![A449972_1_En_5_Fig5_HTML.jpg](img/A449972_1_En_5_Fig5_HTML.jpg)

图 5-5.
Windows 身份验证模式



图 5-5 所示的屏幕显示了为 SQL 设置 SA 账户的位置。出于安全目的和最小权限原则，请不要使用 SQLdata 账户或 SQLInstaller 账户，而应使用一个单独的账户。我见过一些公司为每个 SQL 服务器 SA 账户创建独立的域用户账户，这比在整个企业所有 SQL 服务器上的所有 SQL 实例中使用同一个账户要安全得多。同样是在这个屏幕（如图 5-5 所示）上，可以为实例设置默认数据目录。并且，为了提高性能，最好将它们从操作系统分区移动到其他配置中，也许像图 5-6 那样。

![A449972_1_En_5_Fig6_HTML.jpg](img/A449972_1_En_5_Fig6_HTML.jpg)

图 5-6.

不在操作系统分区上的目录

还有一点需要提及的是，为了获得最佳性能，SharePoint 应安装在专用的 SQL 服务器上。并且，如果用于生产环境，此 SQL 服务器应仅运行 SharePoint 这一个实例。在需要使用命名实例，然后将服务应用程序数据库与内容数据库分离的情况下，该 SQL 服务器仍应专用于这一个服务器场。

提示

安装 SharePoint 时，安装账户需要具备 db_creator、public 和 securityadmin 服务器角色。使用 db_creator、public 和 sysadmin 角色也可以，但这并非完全遵循最小权限原则。

好了，既然 SQL 已按照最小权限原则安装完毕，我们可以使用 svc_sqlinstaller 账户登录，并在应用程序和 Web 前端服务器上安装 SharePoint 之前，进行一项关键的更改。这项更改是将最大并行度（MAXDOP）设置为 1。图 5-7 显示了 MAXDOP 设置。

![A449972_1_En_5_Fig7_HTML.jpg](img/A449972_1_En_5_Fig7_HTML.jpg)

图 5-7.

MAXDOP 必须设置为 1，就这样，没得商量，接受吧！

这个要求的主要原因在于，SharePoint 的编写方式无法处理并行操作。将 MAXDOP 设置为 1，然后接受这个事实。如果你的数据库管理员问起原因，只需重申我们刚才所说的，并补充一点：SharePoint 的存储过程并非为并行操作而编写。他们听到你这么说，大多数人就会同意。对于不同意的人，你需要自行解决；但请理解，SharePoint 2013 及更高版本在默认 MAXDOP 为 0 的情况下无法正确安装，并且如果为了“适应安装”而将 MAXDOP 改为 1，之后再改回 0，也会出现问题。相信我！SharePoint 在其整个生命周期内都必须将 MAXDOP 设置为 1，而不仅仅是在安装期间。是的，2010 及更早版本无需此设置即可安装，但从 2013 版本开始，架构已重新设计，需要 MAXDOP 为 1。

另一件你绝对、千万、重复一遍，千万不要乱动的事情是 SQL 服务器内的默认角色及其在 SQL 服务器中被允许执行的操作。我见过在非常安全的环境中的 DBA 试图通过更改这些权限来“锁定”环境。不要这样做。SharePoint 对此一无所知，并且会以非常异常且难以排查的方式崩溃。如果你这样做了，你会后悔的。另一点，同样与权限相关，就是让 SharePoint 自行处理权限，不要修改它们，但有一个例外。在 SharePoint 2013 服务器场中，服务器场账户需要对 PerformancePoint 数据库拥有 db_owner 权限，你需要为 SharePoint 手动处理此问题。我们将在第 8 章再次讨论这一点。

另一个对性能很重要，但 SharePoint 不知道且你更改后它也不会在意的设置是数据库的增长方式。如果你试图在 SQL 内部限制 SharePoint 任何数据库的最大大小，SharePoint 会“抓狂”（俚语，意为非常恼火）。所以不要这样做，相反，应在网站集上使用 SharePoint 配额，同时将内容数据库的 MaximumSiteCount 属性设置为适当的网站集数量，以便控制每个内容数据库中网站集的大小和数量，从而使数据库保持在建议的大小限制以下。对于服务应用程序数据库，可以将其设置为预估的未来大小，但这并非获得更好性能的必要条件。

在讨论控制增长因素之前，我需要提一下，每当处理数据库大小的问题时，应考虑以下特征：

*   位置要求
*   大小信息和增长因素
*   读/写特性
*   扩展建议
*   相关的运行状况任务
*   支持的备份工具
*   默认恢复模式

微软已在以下帖子中发布了关于不同 SharePoint 数据库的这些信息：[`https://technet.microsoft.com/en-us/library/cc678868.aspx`](https://technet.microsoft.com/en-us/library/cc678868.aspx) ，我已将该帖子内容重新整理成表格，发布在 [`https://anothersharepointblog.com/sharepoint-2013-databases`](https://anothersharepointblog.com/sharepoint-2013-databases) 。关于数据库大小和增长，可以并且应该修改默认设置，以主动管理数据和日志文件的增长。微软已发布了 SharePoint 服务器场中 SQL Server 的最佳实践 [`https://technet.microsoft.com/en-us/library/hh292622.aspx`](https://technet.microsoft.com/en-us/library/hh292622.aspx) 。图 5-8 显示了 model 数据库的数据和日志的默认自动增长特性。

![A449972_1_En_5_Fig8_HTML.jpg](img/A449972_1_En_5_Fig8_HTML.jpg)

图 5-8.

具有默认增长设置的 model 数据库

增长设置的主要问题在于，数据库增长并非“一刀切”。这就是为什么微软的指导方针指出：“在可能的情况下，将所有数据文件和日志文件增加到其预期的最终大小，或者定期（例如，每月或每六个月，或在推出新的存储密集型网站之前）增加这些文件的大小。”这也是为什么最好了解任何给定数据库的最终大小。表 5-1 列出了 SharePoint 数据库的五种大小分组。

表 5-1.

数据库大小

| 描述 | 大小范围 |
| --- | --- |
| 非常小 | 不超过 100MB |
| 小 | 1GB 或更小 |
| 中等 | 不超过 100GB |
| 大 | 不超过 1TB |
| 超大 | 超过 1TB |

在考虑设置最终大小时，你绝对应该参考前面提到的微软指导方针，该方针可在 [`https://technet.microsoft.com/en-us/library/cc678868.aspx`](https://technet.microsoft.com/en-us/library/cc678868.aspx) 获取。请记住，不要在 SQL 内部对数据库大小设置限制。

在图 5-8 中，默认数据库大小为 4MB，然后设置为以 1MB 的增量增长；而日志则设置为按数据库大小的 10% 增长。使用百分比进行日志增长是一个坏主意。这意味着一个 100GB 的数据库每次需要增长日志时，会自动增长 1GB。更好的方法是使用与数据库大小相匹配的兆字节值。



微软建议将增长增量更改为 MB 值的原因在于，这样能降低存储空间耗尽的风险，并减少日志文件包含大量空白空间的可能性。MB 增长值应考虑数据库的大小，并遵循一个经验法则：数据库越大，日志增长增量也应越大。由于每个数据库的情况不同，你应在 SharePoint 创建数据库后介入并设置增长增量。如果存储空间允许，你甚至可以为每个数据库设置其目标最终增长大小。再次强调，这并非对数据库设置上限，而只是增大数据库的初始大小，以避免其后续自动增长。在图 5-9 中，我们可以看到配置数据库的增长因子已被设置，使得数据库将以 100MB 为增量增长，而日志则以 10MB 为增量增长。

![A449972_1_En_5_Fig9_HTML.jpg](img/A449972_1_En_5_Fig9_HTML.jpg)

图 5-9.

数据库自动增长设置

我相信您已经知道；但对于阅读本书且尚不了解的读者，这里需要说明，SharePoint 数据库本质上分为三种类型：

*   配置数据库
*   内容数据库
*   服务应用程序数据库

配置数据库包括配置数据库和中央管理内容数据库。正如 Microsoft TechNet 在 [`https://technet.microsoft.com/en-us/library/ff945791.aspx`](https://technet.microsoft.com/en-us/library/ff945791.aspx) 上所述：“它们包含有关场设置的数据，例如所使用的数据库、Internet 信息服务 (IIS) 网站或 Web 应用程序、解决方案、Web 部件包、网站模板、默认配额以及阻止的文件类型。一个场只能拥有一组配置数据库。”

内容数据库存储网站内容。这些内容包括网站的所有文档、Web 部件属性、列表数据以及网站的用户名和权限。一个内容数据库可以包含多个网站集；但一个网站集不能包含多个内容数据库。一个 Web 应用程序可以包含多个内容数据库，但一个内容数据库不能包含多个 Web 应用程序。出于性能考虑，最佳实践是尽量将 SharePoint 中的内容数据库大小保持在 200GB 以下。更多指导信息可在 TechNet 文章 [`https://technet.microsoft.com/en-us/library/cc262787(v=office.15).aspx#ContentDB`](https://technet.microsoft.com/en-us/library/cc262787(v=office.15).aspx#ContentDB) 中找到。

服务应用程序数据库存储服务应用程序的数据。在大多数情况下，SharePoint 为新的服务应用程序提供的默认恢复模型是完整恢复模型。

在始终可用性组 (AAG) 出现之前，曾有建议将模型数据库设置为简单恢复模型，但这实际上对 SharePoint 没有影响，因为 SharePoint 会根据服务应用程序在场中的角色，为各种服务应用程序数据库设置其自身的恢复模型。例如，SharePoint 为配置数据库、中央管理内容数据库、安全存储服务数据库、业务数据连接数据库和应用程序管理数据库提供完整恢复模型；而 SharePoint 为搜索管理数据库、搜索爬网存储数据库、搜索分析报告存储数据库和搜索链接存储数据库提供简单恢复模型。这意味着，为了将搜索数据库添加到始终可用性组中，您需要将恢复模型更改为完整恢复模型，并对数据库进行完整备份。

对于 SharePoint 日志记录数据库以及三个用户配置文件服务数据库（社交、配置文件和同步）也是如此。在将它们添加到始终可用性组之前，需要将其更改为完整恢复模型。对于日志记录数据库，建议将其排除在 AAG 之外，因为它会产生大量的写入操作，可能会给 AAG 带来过重的负载。

我之前提到过在安装 SharePoint 时使用 SQL 别名，我们需要再次讨论这一点，仅从为什么这是一个好主意的角度出发。然而，在此之前，让我们先谈谈 SharePoint 2013 为 SQL 带来的新数据库角色。在表 5-2 中，我们可以看到这四个角色。

表 5-2.

SharePoint 在 SQL 中创建的角色

| 角色名称 | 角色描述 |
| --- | --- |
| WSS_CONTENT_APPLICATION_POOLS | 适用于已在 SharePoint 场中注册的每个 Web 应用程序的应用程序池帐户。拥有此角色的成员能够运行存储过程。此角色应用于配置数据库和中央管理数据库。其他一些数据库也使用此角色；例如，状态数据库。 |
| WSS_SHELL_ACCESS | 取代了将管理员帐户添加到 SharePoint 配置数据库的 db_owner 角色的需求。此角色的成员对所有数据库拥有读写权限。默认情况下，当用户被添加到此角色时，仅授予其对配置数据库的读写权限。 |
| SP_READ_ONLY | 此角色取代了在 SQL 2012 中已移除的 sp_dboption 角色，用于将数据库设置为只读模式。此角色授予其成员对数据库内所有存储过程的只读权限，以及对用户定义类型（用户拥有 dbo 架构）的执行权限。 |
| SP_DATA_ACCESS | 这是 SharePoint 在创建或升级期间授予应用程序池帐户的默认数据库访问角色。此角色本质上取代了 db_owner，但尚未完全实现，因此有时您仍需要 db_owner 角色；此角色无法提供该级别的权限。此角色已真正取代了配置数据库、应用程序数据库、状态服务数据库、使用情况数据库和 SharePoint 中央管理内容数据库上的 db_owner 角色。 |

SQL 别名最好通过使用客户端实用工具 (cliconfg.exe) 来实现。有些观点认为客户端实用工具最终会被淘汰，这可能是真的；但到目前为止，包括 Windows Server 2016 操作系统在内，cliconfg.exe 仍然是设置别名的可行方法。这就是我之前在讨论钓鱼时提到鱼钩的比喻。

我们在第 2 章中，在安装 SharePoint 之前，已经介绍了如何创建 SQL 别名；但我们没有讨论使用 SQL 别名是明智之举的其他各种原因。表 5-3 列出了使用 SQL 别名的一些额外好处。

表 5-3.

使用别名的好处

| 事件 | 原因 |
| --- | --- |
| 产品升级 | 允许您在不同的 SQL 服务器之间移动数据库，而无需重建场 |
| 停用旧硬件 | SharePoint 对迁移到新 SQL Server 的过程无感知 |
| 迁移到新硬件和虚拟机 | 允许您在不同的 SQL 服务器之间移动数据库，而无需重建场 |
| 环境故障 | 允许您恢复到最后一个已知的良好备份 |
| 主机重命名环境 | 允许您将数据库移动到新命名的 SQL 服务器 |



将 SharePoint 数据库从一个 SQL 服务器迁移到另一个的过程相当直接，并且涉及迁移 SharePoint 所使用的登录名。关于此过程，存在两种主流观点。一种观点是关闭 SharePoint 使用的关键服务，以尝试切断前端服务器与数据库服务器之间的通信。另一种观点，也是最佳方法，是在迁移数据库之前关闭 SharePoint 服务器。

在迁移数据库之前，请确保运行创建名为 `sp_help_revlogin` 的存储过程的 SQL 查询，然后执行 `sp_help_revlogin`，以便获取需要在目标 SQL 服务器上运行的查询语句。

打开一个 SQL 查询窗口，粘贴以下脚本，该脚本可在 [`https://support.microsoft.com/en-us/help/918992/how-to-transfer-logins-and-passwords-between-instances-of-sql-server`](https://support.microsoft.com/en-us/help/918992/how-to-transfer-logins-and-passwords-between-instances-of-sql-server) 获取。

```
USE master
GO
IF OBJECT_ID ('sp_hexadecimal') IS NOT NULL
DROP PROCEDURE sp_hexadecimal
GO
CREATE PROCEDURE sp_hexadecimal
@binvalue varbinary(256),
@hexvalue varchar (514) OUTPUT
AS
DECLARE @charvalue varchar (514)
DECLARE @i int
DECLARE @length int
DECLARE @hexstring char(16)
SELECT @charvalue = '0x'
SELECT @i = 1
SELECT @length = DATALENGTH (@binvalue)
SELECT @hexstring = '0123456789ABCDEF'
WHILE (@i  'sa'
ELSE
DECLARE login_curs CURSOR FOR
SELECT p.sid, p.name, p.type, p.is_disabled, p.default_database_name, l.hasaccess, l.denylogin FROM
sys.server_principals p LEFT JOIN sys.syslogins l
ON ( l.name = p.name ) WHERE p.type IN ( 'S', 'G', 'U' ) AND p.name = @login_name
OPEN login_curs
FETCH NEXT FROM login_curs INTO @SID_varbinary, @name, @type, @is_disabled, @defaultdb, @hasaccess, @denylogin
IF (@@fetch_status = -1)
BEGIN
PRINT 'No login(s) found.'
CLOSE login_curs
DEALLOCATE login_curs
RETURN -1
END
SET @tmpstr = '/* sp_help_revlogin script '
PRINT @tmpstr
SET @tmpstr = '** Generated ' + CONVERT (varchar, GETDATE()) + ' on ' + @@SERVERNAME + ' */'
PRINT @tmpstr
PRINT ''
WHILE (@@fetch_status  -1)
BEGIN
IF (@@fetch_status  -2)
BEGIN
PRINT ''
SET @tmpstr = '-- Login: ' + @name
PRINT @tmpstr
IF (@type IN ( 'G', 'U'))
BEGIN -- NT authenticated account/group
SET @tmpstr = 'CREATE LOGIN ' + QUOTENAME( @name ) + ' FROM WINDOWS WITH DEFAULT_DATABASE = [' + @defaultdb + ']'
END
ELSE BEGIN -- SQL Server authentication
-- obtain password and sid
SET @PWD_varbinary = CAST( LOGINPROPERTY( @name, 'PasswordHash' ) AS varbinary (256) )
EXEC sp_hexadecimal @PWD_varbinary, @PWD_string OUT
EXEC sp_hexadecimal @SID_varbinary,@SID_string OUT
-- obtain password policy state
SELECT @is_policy_checked = CASE is_policy_checked WHEN 1 THEN 'ON' WHEN 0 THEN 'OFF' ELSE NULL END FROM sys.sql_logins WHERE name = @name
SELECT @is_expiration_checked = CASE is_expiration_checked WHEN 1 THEN 'ON' WHEN 0 THEN 'OFF' ELSE NULL END FROM sys.sql_logins WHERE name = @name
SET @tmpstr = 'CREATE LOGIN ' + QUOTENAME( @name ) + ' WITH PASSWORD = ' + @PWD_string + ' HASHED, SID = ' + @SID_string + ', DEFAULT_DATABASE = [' + @defaultdb + ']'
IF ( @is_policy_checked IS NOT NULL )
BEGIN
SET @tmpstr = @tmpstr + ', CHECK_POLICY = ' + @is_policy_checked
END
IF ( @is_expiration_checked IS NOT NULL )
BEGIN
SET @tmpstr = @tmpstr + ', CHECK_EXPIRATION = ' + @is_expiration_checked
END
END
IF (@denylogin = 1)
BEGIN -- login is denied access
SET @tmpstr = @tmpstr + '; DENY CONNECT SQL TO ' + QUOTENAME( @name )
END
ELSE IF (@hasaccess = 0)
BEGIN -- login exists but does not have access
SET @tmpstr = @tmpstr + '; REVOKE CONNECT SQL TO ' + QUOTENAME( @name )
END
IF (@is_disabled = 1)
BEGIN -- login is disabled
SET @tmpstr = @tmpstr + '; ALTER LOGIN ' + QUOTENAME( @name ) + ' DISABLE'
END
PRINT @tmpstr
END
FETCH NEXT FROM login_curs INTO @SID_varbinary, @name, @type, @is_disabled, @defaultdb, @hasaccess, @denylogin
END
CLOSE login_curs
DEALLOCATE login_curs
RETURN 0
GO
```

完成后，继续运行它创建的名为 `sp_help_revlogin` 的存储过程。这两个步骤都在源 SQL 服务器上执行。运行 `sp_help_revlogin` 后，它会创建一个要在目标 SQL 服务器上运行的脚本。将 `sp_help_revlogin` 的输出复制到目标 SQL 服务器的 SSMS 控制台中的查询窗口，并仅在目标服务器上执行该脚本。



所有 SharePoint 服务器都需要能够与您的 SQL 服务器通信。默认情况下，SQL 流量通过端口 1433 或 1434 进行，除非在安装 SharePoint 之前已对 SQL 进行了加固，在这种情况下，流量可能会通过不同的端口传输。在加固 SQL 服务器时，最佳实践是在安装 SharePoint 之前完成此操作。确定 SQL Server 正在侦听的端口可以通过查看 SQL 配置管理器、使用命令行查询网络统计信息以及从 SharePoint 服务器测试连接来实现。测试连接更像是一种碰运气的方法，并不能真正告诉您 SQL 正在侦听哪个端口；它只能告诉您通信是否能够进行。

要确定 SQL 配置为侦听的端口，您需要知道 SQL 服务器的 IP 地址（一个或多个）、实例名称以及如何打开 SQL 配置管理器。SQL 配置管理器可以轻松地从桌面打开，或者根据您安装的 SQL 版本，从文件系统中的以下位置之一打开。表 5-4 列出了 SQL 版本以及 SQL 配置管理器的文件系统位置。

表 5-4.

SQL 配置管理器位置

| SQL 版本 | 文件系统位置 |
| --- | --- |
| SQL Server 2016 | C:\Windows\SysWOW64\SQLServerManager13.msc |
| SQL Server 2014 | C:\Windows\SysWOW64\SQLServerManager12.msc |
| SQL Server 2012 | C:\Windows\SysWOW64\SQLServerManager11.msc |
| SQL Server 2008 | C:\Windows\SysWOW64\SQLServerManager10.msc |

安装 SQL 后，可以从服务器“开始”菜单中找到配置管理器。假设已安装了一个实例，让我们找出它设置为侦听的端口。

打开配置管理器，单击“SQL Server 服务”以验证是否存在实例并且正在运行。您应该会看到一个类似于图 5-10 所示的实例。如果您的 SQL Server 没有运行“SQL 全文筛选器守护程序启动器”，请不要担心。

![A449972_1_En_5_Fig10_HTML.jpg](img/A449972_1_En_5_Fig10_HTML.jpg)

图 5-10.

默认实例

如果您有一个命名实例，您会看到类似 SQL Server (SharePoint) 的内容；如果您使用的是默认实例，您会看到 SQL Server (MSSQLSERVER)。确保 SQL Server (MSSQLSERVER) 和 SQL Server 代理 (MSSQLSERVER) 正在运行，然后单击“SQL Server 网络配置”，接着单击“MSSQLSERVER 的协议”，如图 5-11 所示。

![A449972_1_En_5_Fig11_HTML.jpg](img/A449972_1_En_5_Fig11_HTML.jpg)

图 5-11.

SQL Server 网络配置

此时，您需要知道服务器的 IP 地址。您可能有多个网卡，如果是这种情况，您需要知道 SQL 正在侦听的那个 IP；很可能它就是首选 IP。如果您不知道 IP，请打开命令行并输入 `ipconfig /all`，如图 5-12 所示。

![A449972_1_En_5_Fig12_HTML.jpg](img/A449972_1_En_5_Fig12_HTML.jpg)

图 5-12.

首选 IP 地址

回到 SQL 配置管理器，双击“MSSQLSERVER 的协议”右侧的“TCP/IP”协议名称。打开后，单击“IP 地址”选项卡。查找任何处于活动状态的 IP 地址，然后记下端口号。如图 5-13 所示，此实例正在侦听首选 IP 192.168.1.133 上的端口 1433。

![A449972_1_En_5_Fig13_HTML.jpg](img/A449972_1_En_5_Fig13_HTML.jpg)

图 5-13.

SQL 正在侦听哪个端口？

如果在图 5-13 中向下滚动，您可以看到服务器也在侦听 IPv6 上的端口 1433。图 5-14 显示了服务器侦听 IPv6，而图 5-13 显示了 IPv4 地址和端口 1433。

![A449972_1_En_5_Fig14_HTML.jpg](img/A449972_1_En_5_Fig14_HTML.jpg)

图 5-14.

IPv6 和端口 1433

之前我提到过，我们也可以使用命令行来确定 SQL 正在侦听的端口。我忘了说，要确定该端口，我们需要知道 SQL Server 实例运行所在的进程 ID。如果您查看图 5-10，您可以看到 SQL Server 默认实例的 PID 是 1220。您也可以通过任务管理器获取 SQL 的 PID，方法是查看任务管理器的“详细信息”选项卡并找到 `sqlservr.exe`。当您已经知道 SQL 服务器上只运行一个实例时，最好使用任务管理器方法。如果有多个实例在运行，您会在任务管理器的“详细信息”选项卡中看到多个该可执行文件的实例正在运行。

好的，现在您有了这个 PID，请打开一个管理员命令行并输入 `netstat -ano | find /i “1220”`，或者如果您的 PID 是 1243，则输入 `netstat -ano | find /i “1243”`。输入 netstat 命令后，您会注意到服务器正在侦听与该进程 ID 相关的端口 1433 和 1434。您甚至可能看到一些临时端口连接到它，如图 5-15 所示。

![A449972_1_En_5_Fig15_HTML.jpg](img/A449972_1_En_5_Fig15_HTML.jpg)

图 5-15.

侦听端口 1433

就测试而言，如果您确切知道 SQL 正在侦听哪个端口，并且确定防火墙允许该端口上的流量，那么测试会容易得多。要测试与 SQL 服务器的基本连接，telnet 实用程序是您的最佳选择。如果您想测试与 SQL 实例的连接，则需要确保已建立基本连接，并使用 `.udl` 文件来测试与实际 SQL 服务器的连接。

在您的 SharePoint 服务器上，打开命令提示符并输入 `telnet <servername> port`，其中 `telnet` 是 telnet 命令，`<servername>` 是您的服务器名称，`port` 等于 SQL 服务器正在侦听的端口。如果您不确定，并且没有尝试我们之前讨论过的任何检查环境中 SQL 使用端口的方法，您可以只尝试端口 1433。图 5-16 显示了未安装 telnet 的服务器上的命令提示符。

![A449972_1_En_5_Fig16_HTML.jpg](img/A449972_1_En_5_Fig16_HTML.jpg)

图 5-16.

没有 telnet

要安装 telnet，请键入 `pkgmgr /iu:“TelnetClient”` 并按 Enter，然后关闭并重新打开您的命令行界面。在命令窗口打开后，输入 `telnet servername port` 并按 Enter，您将看到一个空白命令窗口，或者收到一条指示 telnet 未成功的消息。如果发生这种情况，您需要确保防火墙有一条入站规则来允许 SQL 服务器进行通信。您可以运行以下命令来创建基于域流量的入站规则：

```
netsh advfirewall firewall add rule name = SQLPort dir = in protocol = tcp action = allow localport = 1433 remoteip = localsubnet profile = DOMAIN
```

或者，您可以打开 `wf.msc` 并创建一条允许端口 1433 上入站流量的规则。

最后，在确认从 SharePoint 服务器到 SQL 服务器的网络连接正常工作，并且您已安装 SharePoint 实例后，您可以通过在 SharePoint 服务器的桌面上创建一个 `.udl` 文件来测试与数据库的连接。步骤如下：

1.  创建一个名为 `test.txt` 的文本文档。
2.  将文本文档 `test.txt` 重命名为 `test.udl`。
3.  双击 `test.udl` 文件。
4.  输入您为 SQL 使用的别名。
5.  选择“使用 Windows NT 集成安全性”。
6.  单击下拉菜单并选择您要测试连接的数据库。
7.  单击“测试连接”。



完成上述步骤后，您应该会收到一条“测试连接成功”的消息，类似于图 5-17 所示。

![A449972_1_En_5_Fig17_HTML.jpg](img/A449972_1_En_5_Fig17_HTML.jpg)

图 5-17.

Telnet 和 .udl 是您工具箱中两个极佳的故障排除工具。如果出于某种原因，您担心 telnet 程序存在问题，可以随时使用 `pkgmgr /uu:“TelnetClient”` 卸载它，然后使用 `pkgmgr /iu:“TelnetClient”` 重新安装。之后，您可以通过测试本地回环地址 127.0.0.1 以及您已知允许入站流量的端口，来测试服务器上网络交换卡的基本连接。

有时，当您尝试通过 telnet 连接到 SQL 服务器的 1433 或 1434 端口时，即使 SharePoint 已安装并正常运行，连接也可能失败。如果发生这种情况，您可以断定您的 SQL 要么是集群环境并监听了 1433 以外的端口，要么是 SQL 已被“加固”。当 SQL 被加固后，上述步骤将产生不同的端口号。如果您查看 SQL 配置管理器，可能会注意到那里设置了一个别名，并且该别名列出了加固后的端口号。加固 SQL 的步骤应在安装 SharePoint 之前完成，而不是之后。微软在 [`https://technet.microsoft.com/en-us/library/ff607733.aspx#proc4`](https://technet.microsoft.com/en-us/library/ff607733.aspx#proc4) 上有一篇关于此主题的优秀文章。

现在，您已经确定可以连接到 SQL 服务器，并验证了是否可以连接到 SQL 数据库，这使您在解决任何类型的连接问题时又前进了一步。不幸的是，建立与服务器和数据库的连接仅仅是开始。您可能需要登录到 SQL Server Management Studio (SSMS) 来排查 SQL 问题。

要打开 SSMS，请打开运行栏，输入 `ssms`，然后单击“确定”。SSMS 打开后，您需要输入服务器名称并单击“连接”。您无需将服务器类型更改为“数据库引擎”，除非它当前不是此类型；并且，只要您登录的是 SQLInstaller 帐户，使用 Windows 身份验证应该没有问题。

如果您不确定 SQL 是否为集群环境，可以通过运行一个非常简单的 T-SQL 语句 `SELECT SERVERPROPERTY(‘IsClustered’)` 轻松查明。如果该语句返回 1，则表示您正在处理 SQL 集群；如果返回 0，则表示您有一个单独的 SQL 服务器实例。要运行此查询，只需单击“新建查询”，粘贴语句 `SELECT SERVERPROPERTY(‘IsClustered’)`，然后单击“执行”。

在查询窗口中，您可以向 SQL 询问任何问题，并且可以在此处进行大量操作，包括使您的场变得不受支持。SSMS 可以是一个很好的故障排除工具，但如果使用不当，它可能会破坏您的 SharePoint。基本上，任何从数据库读取数据的查询都存在锁定数据库的风险，这就是为什么您应该确保它使用 `WITH (NOLOCK)` 语句。如果不这样做，它就有可能锁定数据库中的表。

通常，不修改数据而仅执行读取操作的临时查询不会使您的场处于不受支持的状态，因为它们所做的只是读取。您可以使用临时查询来排查数据库大小、按数据库名称划分的内存使用情况、缓冲区缓存命中率和页面预期寿命等问题。别担心，偶尔运行临时查询来排查环境问题不会导致您失去支持。

作为 SharePoint 管理员，当您需要排查运行状况时，有时会充当 SharePoint 环境的 SQL DBA。如果您有幸拥有专门的 DBA，您可以将这些脚本交给他们，你们可以一起工作，使您的 SharePoint 的 SQL 绝对完美！

谈到空白空间，您可以查看每个数据库的属性；但在属性中，您不会看到日志文件或数据文件中存在的空白空间。确定此问题的唯一方法是查看收缩文件实用程序中的可用空间。当日志增长是百分比值时，日志中的空白空间可能会增长得非常快。T-SQL 临时查询来救场！

Rackspace 的一位名副其实的 SharePoint 大神 Stephen Swinney 与我们分享了这个非常棒的脚本，它简直太棒了！要识别数据库中所有空白空间，您只需将其复制并粘贴到新查询中并执行该查询即可。

```
Create Table ##temp
(
DatabaseName sysname,
Name sysname,
physical_name nvarchar(500),
size decimal (18,2),
FreeSpace decimal (18,2)
)
Exec sp_msforeachdb '
Use [?];
Insert Into ##temp (DatabaseName, Name, physical_name, Size, FreeSpace)
Select DB_NAME() AS [DatabaseName], Name,  physical_name,
Cast(Cast(Round(cast(size as decimal) * 8.0/1024.0,2) as decimal(18,2)) as nvarchar) Size,
Cast(Cast(Round(cast(size as decimal) * 8.0/1024.0,2) as decimal(18,2)) -
Cast(FILEPROPERTY(name, ''SpaceUsed'') * 8.0/1024.0 as decimal(18,2)) as nvarchar) As FreeSpace
From sys.database_files
'
Select * From ##temp
```

此 T-SQL 的输出将类似于图 5-18。

![A449972_1_En_5_Fig18_HTML.jpg](img/A449972_1_En_5_Fig18_HTML.jpg)

图 5-18.

网格视图有许多选项

一旦您识别出具有大量空白空间的数据库，您可能希望降低它们的增长因子。您可能需要确保它们的日志不是基于百分比增长的。然后，在处理完上一个脚本的输出后，请务必通过运行以下 T-SQL 来清除痕迹：

```
drop table ##temp
```

如果您想了解有关 SQL 版本的所有信息，包括它修补了哪些 KB 以及其 SQL 构建版本，可以运行 `select @@version`。例如，如果您只关心是否拥有企业版，可以运行 `select serverproperty(‘Edition’)`。如果您想查找产品版本、产品级别和版本，此 T-SQL 查询可以为您提供：

```
SELECT SERVERPROPERTY('productversion'), SERVERPROPERTY ('productlevel'), SERVERPROPERTY ('edition')
```

当您打算在 SharePoint 前端服务器上安装 SSRS 时，版本、级别和版本信息非常重要，因为您需要正确匹配附加组件才能成功。

如果您想知道 SQL 服务器正在使用多少内存，可以转到任务管理器的“详细信息”选项卡，找到名为 `sqlserver.exe` 的进程，查看以 KB 为单位的内存消耗，或者运行以下 T-SQL 语句：

```
SELECT
(physical_memory_in_use_kb/1024) AS Memory_usedby_Sqlserver_MB,   (locked_page_allocations_kb/1024) AS Locked_pages_used_Sqlserver_MB,   (total_virtual_address_space_kb/1024) AS Total_VAS_in_MB,
process_physical_memory_low,   process_virtual_memory_low
FROM sys.dm_os_process_memory;
```

图 5-19 展示了确定 SQL 服务器实例消耗内存的两种方法。在排查 SQL 性能问题时，能够找到此信息非常重要。

![A449972_1_En_5_Fig19_HTML.jpg](img/A449972_1_En_5_Fig19_HTML.jpg)

图 5-19.

SQL，你用了多少内存？

现在您已经知道 SQL 使用了多少内存，让我们看看它使用了多少输入/输出，以及哪些数据库随着时间的推移使用了最多的 I/O。运行此 T-SQL 以查看哪些数据库的读/写最密集：



```
WITH Aggregate_IO_Statistics
AS
(SELECT DB_NAME(database_id) AS [数据库名称],
CAST(SUM(num_of_bytes_read + num_of_bytes_written)/1048576 AS DECIMAL(12, 2)) AS
io_in_mb
FROM sys.dm_io_virtual_file_stats(NULL, NULL) AS [DM_IO_STATS]
GROUP BY database_id)
SELECT ROW_NUMBER() OVER(ORDER BY io_in_mb DESC) AS [I/O 排名], [数据库名称],
io_in_mb AS [总 I/O (MB)],
CAST(io_in_mb/ SUM(io_in_mb) OVER() * 100.0 AS DECIMAL(5,2)) AS [I/O 百分比]
FROM Aggregate_IO_Statistics
ORDER BY [I/O 排名] OPTION (RECOMPILE);
```

这个即席查询的输出可以让你快速查看哪些数据库在一段时间内的输入和输出量最大。

如果你想从 SQL 中提取所有数据库的列表，以便与使用 `Get-SPdatabase` cmdlet 从 SharePoint 获取的列表进行比较，可以运行以下 T-SQL：

```
SELECT name
FROM master.dbo.sysdatabases
WHERE name NOT IN ('master','model','msdb','tempdb')
```

如果 SQL Server 有足够的内存，它就不必频繁地将页面读取到磁盘或从磁盘写入页面，并且页面读取/秒和页面写入/秒将保持在 90 以下。如果存在内存问题，这些计数器将高于 90。以下是获取这些值的即席查询：

```
SELECT object_name, counter_name, cntr_value
FROM sys.dm_os_performance_counters
WHERE [object_name] LIKE '%Buffer Manager%'
AND [counter_name] = 'Page reads/sec'
OR [counter_name] = 'Page writes/sec'
```

当 SQL Server 需要频繁分页且磁盘活动很高时，这表明内存不足。在理想情况下，SQL 永远不需要直接从磁盘读取任何页面，而是能够从内存中的缓冲区缓存获取所需内容。如果是这种情况，缓冲区缓存命中率将是 100。基本上，任何高于 90 的值都是可以接受的。查看缓冲区缓存命中率的即席查询如下所示：

```
SELECT object_name, counter_name, cntr_value
FROM sys.dm_os_performance_counters
WHERE [object_name] LIKE '%Buffer Manager%'
AND [counter_name] = 'Buffer cache hit ratio'
```

另一种判断服务器是否有足够内存来应对负载的方法是查看页面预期生存时间。如果页面在内存中停留的时间超过 300 秒或 5 分钟，那么情况可能相当不错。你不希望看到页面预期生存时间出现大幅波动，并且应该随时间对其进行监控。如果你注意到频繁、快速的下降，则可能存在需要调查的内存问题。以下是即席查询：

```
SELECT object_name, counter_name, cntr_value
FROM sys.dm_os_performance_counters
WHERE [object_name] LIKE '%Buffer Manager%'
AND [counter_name] = 'Page life expectancy'
```

如果你不喜欢运行查询，而更愿意直接查看一个漂亮的报表，那该怎么办？嗯，有很多内置报表可以为你提供有关 SQL Server 的信息，如图 5-20 所示。

![A449972_1_En_5_Fig20_HTML.jpg](img/A449972_1_En_5_Fig20_HTML.jpg)

图 5-20.

SQL 报表

要查看任何标准报表，请右键单击实例，单击“报表”➤“标准报表”，然后选择要查看的标准报表。“内存消耗”报表将为你提供页面预期生存时间。如果你需要一份 SQL 正在使用的文件报表，则需要创建一个自定义报表，或者运行以下即席查询：

```
SELECT
'DB_NAME' = db.name,
'FILE_NAME' = mf.name,
'FILE_TYPE' = mf.type_desc,
'FILE_PATH' = mf.physical_name
FROM
sys.databases db
INNER JOIN sys.master_files mf
ON db.database_id = mf.database_id
```

服务器仪表板显示了我们通过即席查询已经获取的许多信息，但它没有显示 SQL Server 的驱动器延迟。以下即席查询将显示驱动器延迟，以便你排查是否有任何驱动器成为 SQL 性能的瓶颈。此即席查询的输出以毫秒为单位显示读取和写入的延迟，对于 SharePoint 而言，任何超过 20 到 25 毫秒的值通常都是问题。

```
SELECT [驱动器],
CASE
WHEN num_of_reads = 0 THEN 0
ELSE (io_stall_read_ms/num_of_reads)
END AS [读取延迟],
CASE
WHEN io_stall_write_ms = 0 THEN 0
ELSE (io_stall_write_ms/num_of_writes)
END AS [写入延迟],
CASE
WHEN (num_of_reads = 0 AND num_of_writes = 0) THEN 0
ELSE (io_stall/(num_of_reads + num_of_writes))
END AS [总体延迟],
CASE
WHEN num_of_reads = 0 THEN 0
ELSE (num_of_bytes_read/num_of_reads)
END AS [平均字节数/读取],
CASE
WHEN io_stall_write_ms = 0 THEN 0
ELSE (num_of_bytes_written/num_of_writes)
END AS [平均字节数/写入],
CASE
WHEN (num_of_reads = 0 AND num_of_writes = 0) THEN 0
ELSE ((num_of_bytes_read + num_of_bytes_written)/(num_of_reads + num_of_writes))
END AS [平均字节数/传输]
FROM (SELECT LEFT(mf.physical_name, 2) AS 驱动器, SUM(num_of_reads) AS num_of_reads,
SUM(io_stall_read_ms) AS io_stall_read_ms, SUM(num_of_writes) AS num_of_writes,
SUM(io_stall_write_ms) AS io_stall_write_ms, SUM(num_of_bytes_read) AS num_of_bytes_read,
SUM(num_of_bytes_written) AS num_of_bytes_written, SUM(io_stall) AS io_stall
FROM sys.dm_io_virtual_file_stats(NULL, NULL) AS vfs
INNER JOIN sys.master_files AS mf WITH (NOLOCK)
ON vfs.database_id = mf.database_id AND vfs.file_id = mf.file_id
GROUP BY LEFT(mf.physical_name, 2)) AS tab
ORDER BY [总体延迟] OPTION (RECOMPILE);
```

下一个即席查询允许你识别服务器场配置数据库中存在的任何孤立网站。获取孤立网站 ID 后，你可以使用 `stsadm` 删除该网站。第一次运行此即席查询时，你会收到一条消息，指出 `orphanlist` 数据库不存在，因此无法删除。只需再执行一次，就会显示所有孤立网站。在运行查询之前，你需要更新以下行：`select @configdb = 'YOUR_CONFIG_DB_NAME'`。

此查询可以安全运行；它所做的只是返回结果，你可以将这些结果输入到 `stsadm` 命令中。



```
Use TEMPDB
Drop table orphanlist
CREATE TABLE [dbo].orphanlist COLLATE SQL_Latin1_General_CP1_CI_AS NULL,
[databasename] varchar COLLATE SQL_Latin1_General_CP1_CI_AS NULL,
[SiteID] [uniqueidentifier] NULL,
[sitepath] varchar COLLATE SQL_Latin1_General_CP1_CI_AS NULL,
[type] varchar COLLATE SQL_Latin1_General_CP1_CI_AS NULL
)
drop table orphan_hopper
declare
@dbname as varchar(250),
@cmdstr as varchar(2000),
@dbid as varchar(250),
@configdb as varchar(250)
select @configdb = 'YOUR_config_db_HERE'
select @cmdstr =
'select distinct b.name as ''databasename'', b.id as ''dbid'' into orphan_hopper
from
[' + @configdb + '].dbo.sitemap as a inner join
[' + @configdb + '].dbo.objects as b on a.databaseid=b.id inner join
[' + @configdb + '].dbo.objects as c on c.id=a.applicationid inner join
[' + @configdb + '].dbo.objects as d on b.parentid=d.id inner join
[' + @configdb + '].dbo.objects as e on d.parentid=e.id  '
exec (@cmdstr)
DECLARE DBCursor CURSOR For
Select databasename, dbid
From orphan_hopper
OPEN DBCursor
FETCH NEXT FROM DBCursor into @DBName, @dbid
WHILE @@FETCH_STATUS =0
BEGIN
INSERT INTO orphanlist([Type], farm, databasename,[sitepath], SiteID)
EXEC
('
select ''Potential ConfigDB orphan:'' + '''+@dbname+'''   as [Type], '''+@configdb+''' as [farm], '''+@dbname+''' as [databasename],path as [sitepath], id as [SiteID] from ['+@configdb+'].dbo.sitemap where id not in (select id from ['+@dbname+'].dbo.sites) and databaseid = '''+@dbid+'''
union
select ''Potential ConfigDB orphan:'' + '''+@dbname+'''   as [Type], '''+@configdb+''' as [farm], '''+@dbname+''' as [databasename],path as [sitepath], id as [SiteID] from ['+@configdb+'].dbo.sitemap where id not in (select siteid from ['+@dbname+'].dbo.webs where parentwebid is null) and databaseid = '''+@dbid+'''
union
select ''Potential ContentDB orphans:'' + '''+@dbname+''' as [Type], '''+@configdb+''' as [farm], '''+@dbname+''' as [databasename],fullurl as [sitepath], siteid as [SiteID] from ['+@dbname+'].dbo.webs where parentwebid is null and siteid not in (select id from ['+@configdb+'].dbo.sitemap where databaseid = '''+@dbid+''')
union
select ''Potential ContentDB orphan:'' + '''+@dbname+'''  as [Type], '''+@configdb+''' as [farm], '''+@dbname+''' as [databasename],fullurl as [sitepath], siteid as [SiteID] from ['+@dbname+'].dbo.webs where parentwebid is null and siteid not in (select id from ['+@dbname+'].dbo.sites)
')
FETCH NEXT FROM DBCursor into @DBName, @dbid
END
CLOSE DBCursor
DEALLOCATE DBCursor
select * from orphanlist
```

多次执行该查询后，如果配置数据库中没有孤立网站，您将得到如图 5-21 所示的输出。请看图片底部，没有返回任何结果。

![A449972_1_En_5_Fig21_HTML.jpg](img/A449972_1_En_5_Fig21_HTML.jpg)

图 5-21.

无孤立项

在讨论如何使用 PowerShell 和 SSRS 安装（在 SQL 2012 或 2014 上的 SharePoint 2013 中）从 SQL 获取信息的方法之前，我必须分享一个非常酷的单行命令，它可以显示日志大小以及日志实际使用的文件百分比。这意味着列表顶部的 SharePoint 数据库可以考虑收缩其日志。

```
dbcc sqlperf(logspace)
```

运行该临时查询后，输出将如图 5-22 所示。请注意，配置数据库显示只有 5.51784% 的空间被日志实际使用。

![A449972_1_En_5_Fig22_HTML.jpg](img/A449972_1_En_5_Fig22_HTML.jpg)

图 5-22.

日志大小与日志使用百分比

数据库的连续性越好，其运行效果就越佳。如果您花几分钟查看实际文件，就会发现图 5-22 中的数字是准确的。您可以通过右键单击数据库，依次点击“任务”、“收缩”、“文件”，然后选择日志文件，来排查文件中的非连续空白空间，如图 5-23 所示。这与图 5-22 中显示的数据库相同，该数据库仅将部分空间（约 5%）用于日志记录。虽然数字并非完全精确，但已足够接近，能让您对可优化的方面有清晰的认识。

![A449972_1_En_5_Fig23_HTML.jpg](img/A449972_1_En_5_Fig23_HTML.jpg)

图 5-23.

存在空白空间的数据库——看看那些空闲空间！

## PowerShell

当您准备确定哪些数据库可以添加到 Always On 可用性组时，需要快速查看哪些数据库使用完整恢复模式，哪些使用简单恢复模式。您可以使用 SQL Server 的 PowerShell 驱动器来测试这一点。要启用 PowerShell 驱动器，可以运行：

```
import-module sqlps –disableNameChecking
```

运行该单行命令后，您的 PowerShell 驱动器可能会自动切换到 SQLSERVER PowerShell 驱动器，如图 5-24 所示。如果没有自动切换到 SQL Server 驱动器，您可以随时运行 `Get-PSDrive` 来确定其名称，然后运行 `Set-Location SQLSERVER:`。

![A449972_1_En_5_Fig24_HTML.jpg](img/A449972_1_En_5_Fig24_HTML.jpg)

图 5-24.

`CD location SQLSERVER:` 等同于 `Set-Location SQLSERVER :`

启动 SQL Server 驱动器后，您可以使用 `get-childitem` 命令的别名 `dir` 来查找子目录，并使用 `Set-Location` 的别名 `CD` 来切换到 SQL 实例目录。从这里，您可以获取有关数据库的信息。在图 5-25 中，您可以看到实际操作：我们导入了 SQL PowerShell 驱动器，然后使用 `dir` 和 `cd` 来查询模块。

![A449972_1_En_5_Fig25_HTML.jpg](img/A449972_1_En_5_Fig25_HTML.jpg)

图 5-25.

导航到默认实例

导航到默认实例后，您可以通过运行 `dir logins` 轻松获取登录名列表及其创建时间，这可以显示它们是 SQL 登录名还是 Windows 用户登录名，如图 5-26 所示。

![A449972_1_En_5_Fig26_HTML.jpg](img/A449972_1_En_5_Fig26_HTML.jpg)

图 5-26.

获取登录名

如果您想知道登录名上次修改的时间，可以运行：

```
dir logins | ? {$_.name -match "^contoso"} | Select Name, CreateDate, DateLastModified | fl
```

图 5-26 之前展示了这个强大单行命令的部分输出。如果您刚刚修改了某个登录名，但发现时间显示不正确，请不要惊慌；在 SQL Server 运行其更新统计信息的内部作业后，时间将正确显示。

回到包含信息的数据库列表，以下是显示恢复模式的单行命令：

```
dir databases | sort size | select Name, createdate, status, recoverymodel, size, owner | out-gridview
```

这行 PowerShell 命令的酷炫之处在于其输出 cmdlet。它将原本会显示在屏幕上的信息发送到一个网格视图中，允许您进行排序。如图 5-27 所示，输出包含多个列。如果您点击某一列（例如 size），它将按大小降序对数据库进行排序。

![A449972_1_En_5_Fig27_HTML.jpg](img/A449972_1_En_5_Fig27_HTML.jpg)

图 5-27.

`out-gridview` 允许排序

您还可以通过使用“添加条件”按钮并设置条件来过滤结果，如图 5-28 所示。

![A449972_1_En_5_Fig28_HTML.jpg](img/A449972_1_En_5_Fig28_HTML.jpg)

图 5-28.

基于条件进行过滤

我们将在第 6 章中介绍 SQL 备份和还原操作，以及另外几个非常酷的 SQL 临时查询。



## 使用 SQL Server 2012/2014 配置 SharePoint 集成式报表

本节关于为 SharePoint 2013 安装 Reporting Services SharePoint 模式的内容改编自 MSDN 文章 [`https://msdn.microsoft.com/en-us/library/jj219068.aspx`](https://msdn.microsoft.com/en-us/library/jj219068.aspx) 。本节的目的是解释如何在使用 Microsoft SQL Server 2012 或 2014 时配置 SharePoint 集成式 Reporting Services。

根据您期望的拓扑场景，可以采用两种不同的方法。以下是高级步骤：

场景 1：

*   SharePoint 2010 或 SharePoint 2013
*   运行 Reporting Services – SharePoint 共享功能的 MS SQL Server 2012 SP1 Standard 或更高版本
*   在 SQL Server 上安装 SharePoint 2010 或 SharePoint 2013
*   在每个运行 SharePoint 的服务器上安装 Reporting Services Add-in for SharePoint Products

场景 2：

*   SharePoint 2010 或 SharePoint 2013
*   未运行 Reporting Services – SharePoint 共享功能的 MS SQL Server 2012 SP1 Standard 或更高版本
*   在 SharePoint 服务器上安装 MS SQL 2012 Reporting Services – SharePoint 共享功能
*   在每个运行 SharePoint 的服务器上安装 Reporting Services Add-in for SharePoint Products

重要提示

共享功能“Reporting Services – SharePoint”必须安装在运行 SharePoint 的服务器上，但是，如果此功能未安装在 SQL 服务器上，则需要单独的 SQL 许可证。

### 场景 1

SQL Server 将托管用于 SharePoint 的 Reporting Services。我们安装 RS Add-in for SharePoint Products，因为我们需要在 SQL 服务器上安装 SharePoint。图 5-29 显示了为包含 Reporting Services 功能而修改的 SQL 实例。

![A449972_1_En_5_Fig29_HTML.jpg](img/A449972_1_En_5_Fig29_HTML.jpg)

图 5-29.

选择 Reporting Services 功能

您需要在场中的每台服务器上安装 Reporting Services Add-In for SharePoint Products。其版本必须与 MS SQL 数据库引擎的版本相匹配。例如，如果您将 SQL Server 修补到 SQL 2012 Service Pack 2 + Cumulative Update 5，那么您需要在场中的每台服务器上安装 Microsoft SQL Server 2012 SP2 Reporting Services Add-in for Microsoft SharePoint，然后使用 SQL Server 2012 SP2 的累积更新 5 对其进行修补。此要求与选项 1 相同，并且适用于任何版本的 SQL。

如果您在数据库服务器上使用 SQL 2014，那么您需要在场中的每台服务器上安装 SQL Server 2014 Reporting Services Add-in for Microsoft SharePoint，然后将其修补到与数据库服务器级别相匹配的级别。

### 场景 2

SQL 服务器将**不**托管用于 SharePoint 的 Reporting Services。我们将在 SharePoint 服务器上安装 Reporting Services – SharePoint 和 Reporting Services Add-in for SharePoint Products 共享功能。当 SQL Server 不托管 Reporting Services 时，无需像场景 1 那样对 SQL 实例进行更改。

注意

您不会在 services.msc 中看到 SQL Reporting Services。SSRS 现在作为 SharePoint 中的服务应用程序运行。

您需要在场中的每台服务器上安装 Reporting Services Add-In for SharePoint Products。其版本必须与 MS SQL 数据库引擎的版本相匹配。例如，如果您将 SQL 2012 修补到 Service Pack 2 + Cumulative Update 5，那么您需要在场中的每台服务器上安装 Microsoft SQL Server 2012 SP2 Reporting Services Add-in for Microsoft SharePoint，然后使用 SQL Server 2012 SP2 的累积更新 5 对其进行修补。

如果您在数据库服务器上使用 SQL 2014，那么您需要在场中的每台服务器上安装 SQL Server 2014 Reporting Services Add-in for Microsoft SharePoint，然后将其修补到与数据库服务器级别相匹配的级别。

我们确实需要强调确保 RS Add-in for Microsoft SharePoint 版本完全一致的重要性，因为这是成功的关键。如果版本过低或过高，服务将无法启动，并且您会看到如图 5-30 所示的启动错误。

![A449972_1_En_5_Fig30_HTML.jpg](img/A449972_1_En_5_Fig30_HTML.jpg)

图 5-30.

启动错误

安装和配置 SSRS 服务应用程序（两种场景）：

在您安装了 Reporting Services – SharePoint 的 SharePoint 服务器上，运行以下 PowerShell 命令，如图 5-30 所示：

*   `Install-SPRSService`
*   `Install-SPRSServiceProxy`

安装 SQL Server Reporting Services 服务应用程序后，您可以运行以下 PowerShell 命令来启动 SSRS 服务：`Get-SPserviceinstance -all |where {$_.TypeName -like “SQL Server Reporting*”} | Start-SPServiceInstance`，如图 5-31 所示。

![A449972_1_En_5_Fig31_HTML.jpg](img/A449972_1_En_5_Fig31_HTML.jpg)

图 5-31.

安装 SSRS 服务应用程序

如果您获得的状态不是“正在预配”或“联机”，则说明存在问题。例如，如果您获得的状态是“已禁用”，如图 5-32 所示，您需要确保已安装 Reporting Service、正确版本的加载项以及 SQL Server 的正确更新。

![A449972_1_En_5_Fig32_HTML.jpg](img/A449972_1_En_5_Fig32_HTML.jpg)

图 5-32.

安装 SSRS 时出现问题

如果您尚未在服务器上安装 Reporting Services 和 SQL 更新，或者安装了错误的版本（例如，后端是 2014 却安装了 2012 版本），那么您需要安装正确的版本。或者，当您尝试从服务器上的服务启动服务实例时，您会看到类似图 5-33 的情况。

![A449972_1_En_5_Fig33_HTML.jpg](img/A449972_1_En_5_Fig33_HTML.jpg)

图 5-33.

SharePoint 服务器上未安装 SQL CU

在服务实例启动并显示为“联机”后，如图 5-34 所示，您可以继续从“应用程序管理”下的“管理服务应用程序”创建 SSRS 服务应用程序。如果您尚未启动服务，并且 `get-spserviceinstance` 返回“已禁用”或“正在预配”，请不要尝试执行此操作。

![A449972_1_En_5_Fig34_HTML.jpg](img/A449972_1_En_5_Fig34_HTML.jpg)

图 5-34.

确保您已在服务器页面上的服务中启动了该服务



在管理中心中，您现在会在可用服务应用程序列表中看到 **SQL Server Reporting Services 服务应用程序**，如图 5-35 所示。点击它。

![A449972_1_En_5_Fig35_HTML.jpg](img/A449972_1_En_5_Fig35_HTML.jpg)

图 5-35.

SSRS 服务应用程序

填写相应的详细信息。

应用程序池必须使用共享服务应用程序池。如果您使用了前文中的 PowerShell 命令，则该应用程序池名为 **SharePoint Hosted Services**。请参见图 5-36，我们在其中命名了服务应用程序并选择了现有的服务应用程序。

![A449972_1_En_5_Fig36_HTML.jpg](img/A449972_1_En_5_Fig36_HTML.jpg)

图 5-36.

命名服务应用程序并选择服务应用

确保数据库名称简洁明了，并且不要忘记将服务应用程序与 Web 应用程序关联，如图 5-37 所示。

![A449972_1_En_5_Fig37_HTML.jpg](img/A449972_1_En_5_Fig37_HTML.jpg)

图 5-37.

为数据库命名并关联服务应用程序

点击 **确定**，SharePoint 将开始为 SSRS 创建服务应用程序，如图 5-38 所示。

![A449972_1_En_5_Fig38_HTML.jpg](img/A449972_1_En_5_Fig38_HTML.jpg)

图 5-38.

创建 SSRS 服务应用程序

SSRS 服务应用程序创建完成后，您将看到如图 5-39 所示的界面。点击 **预配订阅和警报**。

![A449972_1_En_5_Fig39_HTML.jpg](img/A449972_1_En_5_Fig39_HTML.jpg)

图 5-39.

预配订阅和警报

确保 SQL Server 上的 SQL Server 代理服务正在运行，如图 5-40 所示。

在 **允许 Reporting Services 使用 SQL Server 代理** 部分，输入 <DOMAIN>\SP_Admin 帐户信息，并点击 **用作 Windows 凭据**。点击 **确定**。

点击 **下载脚本** 按钮，保存 `<ssrs service app>-GrantRights.sql` 文件。将该文件复制到 SQL Server，或者打开它并将内容复制粘贴到 SQL 的查询窗口中。执行该脚本，它将创建 `RSExec` 角色。在继续之前，请确保脚本执行成功。

![A449972_1_En_5_Fig40_HTML.jpg](img/A449972_1_En_5_Fig40_HTML.jpg)

图 5-40.

确保所有步骤完成：下载、复制、粘贴，然后运行 SQL 查询

SharePoint 的 SSRS 现已安装并配置完成。

既然我们已经安装并配置了 SharePoint 的 SSRS，让我们通过一个练习来测试它，以此结束本章。我们将创建一个报表，并使用 AdventureWorks 数据库验证 SQL Reporting Services。

验证 SQL Reporting Services

本练习的目的是创建一个报表，并使用 AdventureWorks2014 数据库验证 SQL Reporting Services。

1.  下载 AdventureWorks2014 数据库，并将其还原到您的 SQL 报表服务器（[`http://msftdbprodsamples.codeplex.com/releases/view/93587`](http://msftdbprodsamples.codeplex.com/releases/view/93587)）。注意 如果您认为在未来两到三年内会使用 SQL 2016 之前的任何 SQL 版本，我建议您获取所有您可能需要的 AdventureWorks 数据库的副本。根据 [`https://blogs.msdn.microsoft.com/bharry/2017/03/31/shutting-down-codeplex/`](https://blogs.msdn.microsoft.com/bharry/2017/03/31/shutting-down-codeplex/) 上的帖子，CodePlex 网站计划于 2017 年 12 月 15 日归档。尽管该帖子称归档包含所有文件，但趁现在还能下载，获取您的副本仍然是个好主意。
2.  在您的某个 SharePoint 网站中，通过选择 **网站操作** ➤ **更多选项**，然后选择 **库** ➤ **报表库 (SharePoint 2010)**，或者点击 **添加列表、库或其他应用** ➤ **报表库 (SharePoint 2013)**，来创建一个报表库，如下面的截图所示。

![A449972_1_En_5_Figa_HTML.jpg](img/A449972_1_En_5_Figa_HTML.jpg)



3.  为库命名，例如：SSRS Reports。
4.  创建完成后，点击“库设置”，以便我们更改内容类型。
5.  点击“从现有网站内容类型添加”，如下方截图所示。

![A449972_1_En_5_Figb_HTML.jpg](img/A449972_1_En_5_Figb_HTML.jpg)

6.  从内容类型组列表中，选择“SQL Server Reporting Services 内容类型”组。
7.  将“报表生成器模型”、“报表生成器报表”和“报表数据源”添加到右侧的列表中，如下方截图所示。

![A449972_1_En_5_Figc_HTML.jpg](img/A449972_1_En_5_Figc_HTML.jpg)

8.  我移除了“报表”和“包含状态列表的 Web 部件页”内容类型以进行整理，如下方截图所示。这样只保留了三种 SSRS 内容类型。

![A449972_1_En_5_Figd_HTML.jpg](img/A449972_1_En_5_Figd_HTML.jpg)

9.  导航到你的列表，然后依次点击“文件” ➤ “新建文档” ➤ “报表数据源”，如下方截图所示。

![A449972_1_En_5_Fige_HTML.jpg](img/A449972_1_En_5_Fige_HTML.jpg)

10. 授予运行你在创建 SSRS 服务应用程序时使用的应用程序池的 svc 帐户权限。你可以通过排查 IIS 并查看该 SSRS 服务应用程序所属的应用程序池来确定此帐户。下方截图显示，在你为该帐户授予 dbo 登录权限之前，该登录名并不存在。

![A449972_1_En_5_Figf_HTML.jpg](img/A449972_1_En_5_Figf_HTML.jpg)

11. 输入适当的连接字符串和有权访问 AdventureWorks2014 数据库的用户帐户（你在上一步的 SQL 中已授予该用户访问权限），然后点击“确定”，如下方截图所示。

![A449972_1_En_5_Figg_HTML.jpg](img/A449972_1_En_5_Figg_HTML.jpg)

12. 现在我们需要一个模型，以便能在报表生成器中使用此数据源。
13. 依次点击“文件” ➤ “新建文档” ➤ “报表生成器模型”。
14. 为模型命名，如下方截图所示。

![A449972_1_En_5_Figh_HTML.jpg](img/A449972_1_En_5_Figh_HTML.jpg)

15. 数据源链接有一个选择器，它会显示网站中的所有数据源，无论这些数据源位于同一网站还是当前网站集中，如下方截图所示。

![A449972_1_En_5_Figi_HTML.jpg](img/A449972_1_En_5_Figi_HTML.jpg)

16. 选择数据源并点击“确定”，然后再次点击“确定”，如下方截图所示。

![A449972_1_En_5_Figj_HTML.jpg](img/A449972_1_En_5_Figj_HTML.jpg)

17. 现在我们拥有了创建报表所需的所有组件。
18. 依次点击“文件” ➤ “新建文档” ➤ “报表生成器报表”。当提示运行报表生成器应用程序时，在出现以下屏幕时点击“运行”。

![A449972_1_En_5_Figk_HTML.jpg](img/A449972_1_En_5_Figk_HTML.jpg)

19. 在“入门”屏幕上，点击“表或矩阵向导”，如下方截图所示。

![A449972_1_En_5_Figl_HTML.jpg](img/A449972_1_En_5_Figl_HTML.jpg)

20. 在下一个屏幕上，点击“创建数据集”，然后点击“下一步”。
21. 在下一个屏幕上（参见下方截图），我们需要选择一个数据源。点击“浏览”，导航到你保存数据源和模型的报表库。选择 `.rsds` 数据源文件，然后点击“打开”。

![A449972_1_En_5_Figm_HTML.jpg](img/A449972_1_En_5_Figm_HTML.jpg)

22. 在“表或矩阵向导”中点击“下一步”。系统可能会提示你输入数据源密码。输入密码并勾选“将密码与连接一起保存”。

![A449972_1_En_5_Fign_HTML.jpg](img/A449972_1_En_5_Fign_HTML.jpg)

如果连接到数据源时出现问题，请确保已在 `C:\windows\system32` 和 `C:\windows\syswow64` 中设置了 `cliconfg`。
23. 点击“确定”。你将进入以下屏幕。

![A449972_1_En_5_Figo_HTML.jpg](img/A449972_1_En_5_Figo_HTML.jpg)

24. 展开“Purchasing” ➤ “视图”，然后选择 `vVendorWithAddresses`，如下方截图所示。

![A449972_1_En_5_Figp_HTML.jpg](img/A449972_1_En_5_Figp_HTML.jpg)

25. 点击“下一步”，然后将字段拖放到你想要使用的列中，如下方截图所示。

![A449972_1_En_5_Figq_HTML.jpg](img/A449972_1_En_5_Figq_HTML.jpg)

26. 点击“下一步”，选择你想要的布局，如下方截图所示。

![A449972_1_En_5_Figr_HTML.jpg](img/A449972_1_En_5_Figr_HTML.jpg)

27. 点击“下一步”，选择你的样式，然后点击“完成”。
28. 在下一个屏幕上点击“运行”以测试数据连接，如下方截图所示。

![A449972_1_En_5_Figs_HTML.jpg](img/A449972_1_En_5_Figs_HTML.jpg)

29. 如果你得到的结果如下方截图所示，那么 SSRS 就生效了！

![A449972_1_En_5_Figt_HTML.jpg](img/A449972_1_En_5_Figt_HTML.jpg)

30. 点击“保存”，如下方截图所示，将报表保存回我们之前创建的报表库，并为其命名（例如 `testReport.rdl`）。确保进入正确的库目录。

![A449972_1_En_5_Figu_HTML.jpg](img/A449972_1_En_5_Figu_HTML.jpg)

31. 如果你浏览到该报表库，你将看到我们创建的所有文件，如下方截图所示。

![A449972_1_En_5_Figv_HTML.jpg](img/A449972_1_En_5_Figv_HTML.jpg)

我们刚刚涵盖了 SQL 中许多不同的领域，主要与连接性和性能相关。本章中的任何即席查询，即使是用于查询配置数据库中孤立站点的那个，都不属于会违反支持协议的即席查询类型。本书的 GitHub 仓库将包含各章节的所有各种代码示例。

第 6 章将涵盖更多 SQL 主题，使用一些命令行单行命令，启动一两个 PowerShell 单行命令，并进一步研究 Windows 操作系统及其日志。你将看到在 Bing 上搜索帮助的正确方法和错误方法。



