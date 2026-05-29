# 4. 文件、虚拟映射与 IIS 设置

要了解 SharePoint 中发生了哪些变化，一个很好的起点是了解基准环境原本或应有的样子。为此，你必须了解构建是如何组合的，以及良好构建的关键设置。了解如何对服务应用程序进行故障排除以及了解服务器场的 CU 级别也很有帮助。我们将在本章中进一步讨论这些内容，并使用 PowerShell 来查看服务应用程序及其在 IIS 和文件系统中的连接。

在第 1 章中，我讨论了 Windows Server 中各个位置相关的权限，这些权限与 SharePoint 对文件系统、注册表和 IIS 所做的更改有关。我谈到了 SharePoint 如何将标识添加到在最低权限 SharePoint 环境中使用的各种本地组。我们查看了 SharePoint 站点内的 IIS 文件夹，并讨论了虚拟映射文件夹与非虚拟文件夹映射之间的区别。

然后在第 2 章和第 3 章中，我讨论了属于自动构建一部分的关键 SharePoint 设置，以及一些不属于任何自动化的设置。我们还讨论了几个关键的服务应用程序：分布式缓存和用户配置文件服务。我们简要介绍了日志记录和 PowerShell；但并未过多阐述在故障排除中使用日志和 PowerShell 的背景。

在本章中，我们将更深入地讨论 SharePoint Server 在以下位置对 Windows Server 所做的更改：

*   文件系统

*   IIS

*   日志

*   注册表

*   PowerShell

我们将从故障排除和预防性故障排除的角度来审视文件系统、IIS、注册表和日志的更改，并讨论哪些是正常的，哪些是不正常的，以及在故障排除时应该注意什么。换句话说，我们将讨论如何通过手动方式以及查看日志来对 IIS、注册表和文件系统进行故障排除。当我说手动时，我指的是通过了解文件原本的位置以及它们相对于任何给定服务器场构建级别的变化，来识别文件、注册表和 IIS 的更改。

在使用 SharePoint 时，你会经常使用 IIS 管理器。主要用于排查是否有人为进行了不应手动更改的更改。你还会使用 IIS 管理器 6.0 来配置和排查邮件解析问题。你可以通过命令行或运行栏输入`inetmgr`来访问 IIS 管理器。你可以通过输入`inetmgr6`来访问控制 SMTP 设置的 IIS 管理器 6.0。在配置允许手动设置的设置时，你将访问这些控制台：

*   SSL

*   绑定

*   SMTP 设置

两个 IIS 管理器控制台都允许修改 IIS 默认日志记录位置。关于 IIS 日志，是否将它们移动到不同的驱动器更多是个人偏好问题。我选择将它们保留在默认位置。Windows 操作系统系统日志也是如此。只需将它们保留在默认位置。将它们移出操作系统分区实际上并不会带来任何性能提升。

排查哪些内容发生了变化是一个手动过程。查看日志也是一个手动过程。我认为，与仔细检查文件系统的变化相比，仔细阅读日志是另一回事。

我们将使用 PowerShell 更深入地探究对象模型及其所包含的信息。

我们不会讨论开发最佳实践或如何在 SharePoint 中进行开发。关于开发，我们唯一要说的就是，在大多数情况下，并且从非常基本的层面来说，应尽量避免手动更改文件系统、IIS 和注册表。这并不是说开发不应该进行任何手动更改，因为有时这是唯一的方法。在任何情况下，如果需要手动更改，都应该非常审慎地判断是否确实如此，因为手动更改通常会在 SharePoint 中引发问题。

应使用 WSP 来进行这些更改，只有在别无他法、无法避免手动更改时，才应手动更改文件。我们将演示如何使用 SharePoint 对象模型来进行 SharePoint 能够感知的更改。

我想强调的是，优秀的开发人员知道何时进行更改，以及如何通过 SharePoint 解决方案包或 SharePoint 解决方案包能够感知的.NET 代码来进行更改，从而使 SharePoint 能够感知这些更改。

我谈到了我们在第 1 章中涉及的一些目录。我们将更深入地探讨 SharePoint 在 IIS 内添加到 SharePoint 站点的一些非虚拟目录。我们也将以同样的方式深入探讨虚拟目录。

如果你还记得前几章的内容，这两种文件夹之间的区别在于，虚拟映射文件夹指向 IIS 根目录之外的位置，并且可以通过带有箭头的快捷方式图标轻松识别。换句话说，虚拟映射文件夹的目标并不位于默认的 IIS 目录`%SystemDrive%\inetpub\wwwroot\wss\VirtualDirectories`内，而该目录是 SharePoint 为新的 IIS 站点创建目录的默认位置。

非虚拟文件夹没有快捷方式图标，它们位于服务器文件系统的默认位置`%SystemDrive%\inetpub\wwwroot\wss\VirtualDirectories`。图 4-1 显示了虚拟和非虚拟文件夹。你还会注意到，有一些虚拟文件夹指向 2013 SharePoint 根目录（即 15 文件夹或目录）。SharePoint 期望这些目录的权限（如果需要修改）只能通过 WSP 来修改，并且绝不能手动修改。

![A449972_1_En_4_Fig1_HTML.jpg](img/A449972_1_En_4_Fig1_HTML.jpg)

图 4-1.

虚拟和非虚拟文件夹

> **注意**
> 避免在 SharePoint PowerShell cmdlet 之外或通过使用 WSP 包之外的方式手动更改 SharePoint 文件和站点。

SharePoint 使用 IIS 中的默认网站作为其创建新站点的模型站点。这是一个很好的理由，让我们保持此站点处于关闭状态，并避免以任何方式修改它。当 IIS 中的设置或文件系统中的文件被手动更改时（即不是通过管理中心 GUI、SharePoint Management Shell PowerShell 命令或 Windows SharePoint Services 解决方案包（.wsp）文件完成的），几乎肯定会出现问题。其中一个问题是 Web 前端之间的站点内容复制失败，或者更糟的是，无法将新服务器加入服务器场。

如前所述，IIS 中唯一应手动修改的设置是服务器证书和站点绑定。原因很简单。SharePoint 认为它控制着 IIS，它不认为在 IIS 管理器中除了这两个位置之外还会进行任何更改。这包括文件系统中的大多数非虚拟和虚拟映射文件。SharePoint 只尊重通过.wsp 文件或 GUI 对文件系统和操作系统所做的更改。在 IIS 管理 6.0 控制台中手动调整 SMTP 和其他设置是可以的。

在手动更改方面，请谨慎使用 SharePoint 管理命令行程序。例如，如果你使用 SharePoint 管理命令行程序和非 SharePoint PowerShell cmdlet 更改了文件或目录的访问控制列表 (ACL)，这将产生不良后果，因为 SharePoint 不会知道这一更改。请记住，能做不代表应该做。如果你想进行实验，`get-acl` 和 `set-acl` cmdlet 是开始搜索的起点；但请记住，不要对你的 SharePoint 目录执行此操作，因为这些并非 SharePoint cmdlet。SharePoint 能够识别名词以 SP 开头的 cmdlet。

## 遇到奇怪的问题？

如果你在排查网站创建、复制、Blob 缓存问题、web.config 差异或服务器无法加入服务器场等问题时，请根据服务器场的补丁级别查看文件时间戳，并检查 IIS 中是否有任何手动修改的迹象。

> **注意**
> 这些 IIS 设置只应查看，除非通过 WSP，否则不应修改。

如果你在服务器上安装了 Visual Studio (VS)（绝对不应在生产环境或 UAT/暂存服务器场上这样做），你可能会注意到一些异常现象。例如，某些 MIME 类型可能需要更改，如果此服务器场有多个 Web 前端，你可能会看到奇怪的事情发生，因为 VS 会在 SharePoint 不知情的情况下进行修改。这会导致问题。Visual Studio 确实只应安装在开发服务器场上。修改 MIME 类型是那些可以接受的手动更改之一。

本质上，SharePoint 不喜欢人员或 PowerShell 脚本在它不知情的情况下，调整它认为由其控制的文件、权限或其他设置。如果你发现自己想要手动修改 web.config，请确保 SharePoint 能够接受这些修改。可以接受的手动更改通常会在 TechNet 或由 MVP 或微软认证人员撰写的博客中有详细记录。

当在管理中心、SharePoint PowerShell cmdlet 或 WSP 之外进行了手动更改时，你最终会注意到它，因为事情将开始无法按预期工作，并且会出现某种奇怪的行为、日志中的事件和/或意外错误。不过，有一点是肯定的：如果你打开 IIS 并看到 SharePoint 中未表示的网站，那么这些网站很可能在某个时候被手动修改过。要么是它们通过 IIS 管理器中的设置被修改，导致在从 SharePoint 中删除后无法正常撤销；要么，更糟糕的是，它们根本不是 SharePoint 网站。在 SharePoint 服务器上拥有非 SharePoint 网站的唯一可接受情况，是当该网站用于执行 IIS 重定向时。

说到重定向，最不适合创建它们的地方之一就是默认 IIS 网站。事实上，正如我之前提到的，但我再说一遍，默认 IIS 网站应被关闭且永远不应修改；因为它为所有未来的 SharePoint 网站提供了基础映像。这种不修改默认 IIS 网站的做法可确保服务器场的稳定性。我们将在本书末尾提供一个创建重定向网站的练习。

不幸的是，并没有一本手册能列出每一个问题和根本原因，这也不是本书的意图；本书旨在帮助解释如何对 SharePoint 进行故障排除。

非 SharePoint 网站的应用站点或 Web 站点应托管在应用服务器上，而不是 SharePoint IIS 中。然后通过使用新的应用模型，这些应用可以进行集成。SharePoint 服务器的 IIS 管理器中的所有网站和网站绑定都应能追溯到管理中心，无论是作为扩展网站、主机标头网站集 (HHSC)，还是作为基于路径的网站集 (PBSC) 的备用访问映射 (AAM)。

谈到 AAM，通常，PBSC 会通过 AAM 进行扩展，以支持不同的身份验证方法来访问相同的数据；然后，这会在不同的 URL 或端口下完成。当网站被扩展时，SharePoint 会在 IIS 中创建一个新网站，并且会有新 URL 的绑定。你需要验证该绑定是否存在；或者，在某些情况下手动创建绑定。无论哪种方式，如果你使用与原始 Web 应用程序不同的 URL 访问网站，你将拥有这些额外的绑定，并且可能还有 AAM，具体取决于你处理的是哪种类型的网站集：基于路径的还是基于主机名的。我这么说是为了指出，主机标头网站集（也称为基于主机名的网站集）没有 AAM；但它们确实需要绑定。此外，根据你的治理策略，你需要在 HHSC 的注册表中使用 `BackConnectionHostNames` 或 `DisableLoopback`，以便搜索能够爬取这些网站。

当网站只是通过不同的 URL 呈现时，可能有也可能没有 AAM。如前所述，对于 HHSC，不会有 AAM；但会有绑定以确保流量成功。对于基于路径的网站集 (PBSC)，如果流量通过不同于最初创建 Web 应用程序顶级网站时使用的 URL 进入网站集，则需要绑定才能成功。这在尝试确定网站为何无法打开时非常重要。了解 DNS 和 Windows 服务器上的本地 hosts 文件，以及所有这些机制如何协同工作，也同样重要。

当你对网站解析进行故障排除时，你需要检查 IIS 中的绑定、网站是否在线、网站 URL 是否响应 ping、为网站提供服务的应用程序池是否在线，以及正确的 AAM 设置，同时要考虑该网站是主机标头网站集还是基于路径的网站集。在直接从服务器进行测试时，你可能还会使用 hosts 文件条目，以避免服务器联系其 DNS 服务器。在某些环境中，根据网络设置，爬网服务器也会使用 hosts 文件条目来避免跨 WAN 进行爬网。在排查解析问题时，了解你处理的是哪种类型的网站，以及任何虚拟和非虚拟文件夹是否以任何方式被修改，这一点很重要。你需要知道这一点，以便了解该网站是否有绑定、是否应在 IIS 中拥有自己的网站等等。

你可以通过查看管理中心中的“查看所有网站集”页面，轻松确定一个网站集是基于路径的网站集还是基于主机名的网站集。对于 HNSC，其 URL 中带有斜杠 (/) 的唯一网站集是顶级网站。在此页面上，其余基于主机名的网站集的 URL 前面没有 /。在图 4-2 中，你可以看到包含基于主机名网站集的网站集的根网站带有 /，而基于主机名的网站集 `getinto.contoso.com` 则没有斜杠。

![A449972_1_En_4_Fig2_HTML.jpg](img/A449972_1_En_4_Fig2_HTML.jpg)

图 4-2.

基于主机名的网站集

自助服务站点始终基于路径，因为无法将自助服务网站集创建为 HHSC。你可以“混合你的饮料”，但不应在承载 PBSC 的 Web 应用程序中混合 HHSC，否则你可能想“喝一杯”。抱歉，这个幽默尝试不太成功。我们重申一下：承载 HHSC 的 Web 应用程序不应被用于 PBSC 站点，即使是该 Web 应用程序的根网站集也不行。根据微软的说法，HHSC Web 应用程序绝不应包含自助服务网站集，也不应将其根站点作为 MySite 主机，因为承载主机名称网站集的 Web 应用程序的根站点或顶级站点不应被用于任何用途。事实上，你可以选择永远不创建该顶级站点，搜索功能仍然会爬取 Web 应用程序中的所有 HHSC。

基于路径的网站集很容易识别，在管理中心“查看所有网站集”页面上，其 URL 前面会有一个斜杠。图 4-3 显示了测试场中的 MySite Web 应用程序。如你所知，MySite 始终是基于路径的，因为 HHSC 不支持自助服务站点创建。请注意在图 4-3 中，根站点和网站集都带有“/”。

![A449972_1_En_4_Fig3_HTML.jpg](img/A449972_1_En_4_Fig3_HTML.jpg)

图 4-3.

基于路径的网站集

你也可以使用 PowerShell 来确定一个站点是主机标头网站集还是基于路径的网站集。你只需将站点实例化到一个变量中，然后查看其名为 `HostHeaderIsSiteName` 的属性。代码如下：

```
(Get-SPSite ).HostHeaderIsSiteName
```

运行该代码后，你将得到 `True` 或 `False`。`True` 表示你正在处理一个自认为是主机名称网站集的站点。图 4-4 显示了一个基于路径的网站集和一个主机名称网站集，并正在使用 PowerShell 进行查询。

![A449972_1_En_4_Fig4_HTML.jpg](img/A449972_1_En_4_Fig4_HTML.jpg)

图 4-4.

一个主机标头网站集

在本章开头，我提到了要了解事物应该处于的位置，这样当问题开始出现时，你就能清楚地知道在问题发生之前事物处于或应该处于什么状态。了解默认（OOB）日期是一个很好的参考点，因为它是判断文件是否被修改的关键线索。一旦你发现可疑文件的日期与补丁或 OOB 日期不符，就可以开始开发人员“审讯”会议了。开个玩笑。SharePoint 开发人员是你的朋友，他们不是魔鬼（不过，根据代码编写的好坏，他们的代码有时可能看起来有点“恶魔”）。了解这些日期能让你更清楚地了解可能发生了什么，并有助于判断补丁是否已应用。如果你与开发人员关系良好，了解他们也能让你真正知道发生了什么。请记住，与开发人员或管理员合作不是为了互相指责，而是为了作为一个团队共同努力，打造最好的 SharePoint！

默认日期取决于你安装的 SharePoint 版本。例如，如果你的安装是从 SharePoint Server 2013 Service Pack 1 开始的，那么许多 SharePoint 相关文件的日期将在 2014 年 1 月 21 日至 2014 年 1 月 24 日之间，其中大部分文件的日期是 2014 年 1 月 23 日。如果你在 [`https://support.microsoft.com/en-us/help/2817458`](https://support.microsoft.com/en-us/help/2817458) 上查看 Service Pack 1 的技术细节，你会注意到该文章的最终修订日期是 2014 年 1 月 22 日。

如果你在安装 SP1 之后又安装了 2016 年 11 月的 CU，你会开始注意到日期为 2016 年 10 月 11 日的文件。而且，如果你像我一样拥有“疯狂”的日历技能，你的大脑就会开始运作并说：“嘿，11 月应该是 11，而不是 10。这是怎么回事？”这时，你对累积更新的了解就会发挥作用，你会说：“也许这些日期与 10 月的 CU 有关，而 10 月的 CU 也是 11 月 CU 的一部分，毕竟所有更新都是累积的，等等？”然后，当你导航到 Todd Klindt 的网站，进入 SharePoint 2013 版本页面，查看 2016 年 10 月的 CU 时，2016 年 10 月 11 日这个日期就变得非常清晰了。这就是 2016 年 10 月 CU 的日期。由于 11 月的 CU 是累积的，因此之前只有 SP1 的服务器现在有相当多的文件的时间戳是 2016 年 10 月 11 日。

无论你是在 SharePoint 配置单元、SharePoint 二进制文件位置，还是在 IISroot 中非虚拟映射的 IIS 文件夹中查看文件，你都会看到这些日期。希望你在配置单元、IISroot 或 SharePoint 二进制文件（位于 `C:\program files\microsoft office servers`，或者如果你在安装 SharePoint 时选择了自定义位置）中找到的任何日期都能追溯到某个 CU 的日期，并且不会出现无法追溯的日期。如果你不确定，你应该有一个 SharePoint 实验室，它可以作为你自己的 SharePoint 指南针。你可以在那里创建一个与你要进行故障排除的环境具有相同补丁级别的场。`support.microsoft.com` 上的 CU 页面通常会在页面的文件信息部分提供一个指向 CSV 文件的链接，该文件列出了将要更新的文件以及更新后文件应有的版本信息。

## SharePoint IIS 站点目录

在 IIS 中，存在一个名为 `_app_bin` 的非虚拟映射文件夹，它指向 IIS 根目录下的一个子目录。该目录中包含一些文件，这些文件有时用于开发导航类型的更改。其中一个特别受关注的文件名为 `layouts.sitemap`。当该文件所在的站点被创建，或运行 `psconfig` 向导时，此文件的日期会发生变化。系统会保留两个备份，并在其文件名中添加日期时间戳，格式如下：`layouts.YYYY_M_D_HH_MM.sitemap`。此格式可让你了解最近两次可能涉及运行 `psconfig` 的更改发生的时间。对于 `psconfig` 而言，只有当 `psconfig` 在此文件所在的服务器上运行时，该站点才会显示更新后的日期。换句话说，如果在一个双服务器场中，仅在一台服务器上运行了 `psconfig`，那么场中两台服务器上的 `layouts.sitemap` 文件日期可能不同。

开发人员通过修改 Hive 中与 `layouts.sitemap` 文件关联的 XML 文件，来实现对跨站点集导航的更改。此更改将仅导致部署了修改 XML 文件的 WSP 的 Web 服务器上的文件日期发生变化。在本章前面部分，我提到过我们将讨论有时不可避免的手动更改。这就是需要在其他服务器上进行手动更改的情况之一。请针对此类更改做好详细记录并制定良好的管理策略。

为你的服务器场编写管理文档并非一种故障排除工具；但如果编写得当，并包含关于谁有权访问服务帐户和环境的准则，它有助于控制所谓的“无序变更”。这对于通过受控变更来确保稳定性至关重要。在后面的章节中，我们将介绍一些可用于审计谁访问了哪些站点和服务器的 PowerShell 命令。

> **注意**
>
> 代码部署的一个良好管理实践是：开发人员在开发环境中创建 WSP 和部署步骤，然后编写安装指南，供管理员在将代码部署到 UAT/预生产环境以及生产环境时遵循。

下一个非虚拟映射文件夹名为 `_vti_pvt`，默认情况下其中包含三个文件。其中一个文件名为 `buildversion.cnf`。如果你将 `buildversion.cnf` 的副本复制到客户端工作站并打开它，你会看到它包含服务器场的内部版本号。请勿对 SharePoint 服务器文件系统中的任何文件进行手动更改。

`buildversion.cnf` 文件以及其他两个文件的日期表示服务器场构建的时间，或修补到当前级别的时间。Vermeer Technologies Inc. 是微软收购 VTI 之前创建 FrontPage 的公司，文件夹名称中的 `vti` 部分即源于此。我不清楚 `pvt` 的含义，实际上这两部分大多无关紧要。但了解 `buildversion.cnf`、`service.cnf` 和 `services.cnf` 的日期在指示上次运行 `psconfig` 的时间方面具有一定意义，是件好事。

`App_Browsers` 文件夹将包含三个文件：`compat.browser`、`compat.crawler.browser`、`compat.moss.browser`。如果你使用的是 SharePoint 2013 SP1 或更高版本的服务器场，这些文件的日期均为 2014 年 1 月 23 日。当 SharePoint 2016 发布时，这些文件的日期为 2016 年 2 月 9 日。这些文件负责浏览器交互。如果浏览器出现异常行为，并且你已经排除了分布式缓存的问题，且服务器上的资源看起来正常，你可以检查此目录及其文件，以排除对文件系统的任何手动更改。

`App_GlobalResources` 包含与 SharePoint 中的服务和服务应用程序相关的 `.resx` 文件。此文件夹以及每个 SharePoint 站点中的文件，都是累积更新的主要目标资源文件，因为它们涉及许多 SharePoint 服务。没有理由手动更新这些文件。.NET 代码有可能触及我提到的所有文件，包括这些文件。这些文件的日期将反映原始出厂日期 2014 年 1 月 23 日，其中一些文件将显示包含更改的最新补丁的日期。

`aspnet_client` 文件夹包含一个 `system_web` 文件夹，该文件夹下有一个名为 `4_0_30319` 的文件夹，默认情况下为空。此文件夹及其文件夹系统可能会在以后被操作系统使用，或者微软未来可能会将其用于 SharePoint，因此你最好保持原样。它基本上就是一条“沉睡的狗”，我们就让它静静地待在那里吧。

`bin` 文件夹默认情况下为空；但解决方案有时会将动态链接库文件部署到此文件夹。全局程序集缓存 (GAC) 中也有一个 `BIN` 文件夹。本地文件夹默认情况下为空。如果此文件夹中有内容，它是如何进入本地 IIS 根目录下的 `bin` 文件夹的呢？图 4-5 显示了本地非虚拟文件夹为空。GAC 中的 `BIN` 文件夹不为空。

![A449972_1_En_4_Fig5_HTML.jpg](img/A449972_1_En_4_Fig5_HTML.jpg)

图 4-5. 本地非虚拟 `bin` 文件夹

如果你注意到了，这里有两个 Web 部件资源文件夹。一个是本地非虚拟映射文件夹。此本地 Web 部件资源文件夹保存了包含本地设置的 Web 部件的 `web.config` 文件。虚拟映射文件夹保存了部署到全局程序集缓存 (GAC) 中的 `web.config` 文件，并且它不包含本地设置。这两个文件的日期取决于首次安装的 SharePoint 版本（在累积更新之前）的原始出厂日期。

通过快速查看各个非虚拟文件夹，特别是 `App_GlobalResources`，你可以立即判断一个站点是否为 SharePoint 站点。那是我最喜欢打开查看的文件夹。但你可能已经注意到，虚拟映射文件夹甚至无需打开就能表明“这是一个 SharePoint 站点！”。例如，`_layouts` 文件夹，它是 IIS 为许多 SharePoint 文件调用 GAC 的方式。

## 虚拟映射文件夹

`_controltemplates` 映射到 `controltemplates` 文件夹，该文件夹是 `templates` 文件夹的子文件夹，其中存放着负责 SharePoint 列表表单布局的文件。无论是通过 IIS 还是文件系统，都**绝对没有理由**需要修改此文件夹或之前提到的任何文件夹以及后续文件夹的权限。如果这样做，进行此类更改，必定会**混淆 SharePoint**。这些文件的日期大致与初始安装版本的日期相符。对于 2013 版本，日期范围是 2014 年 1 月 21 日至 2014 年 1 月 23 日；对于 2016 版本，所有文件的日期都是 2016 年 2 月 9 日。了解此文件夹与您的服务器场中几乎所有使用表单的内容都有联系，并且其日期就是如此，这将为您提供一个查找任何修改的好地方，以防您注意到某个特定表单出现异常。

向后兼容性由 IIS 中的各种虚拟映射文件夹处理。这些向后兼容性提供程序为相应文件夹提供了到先前版本配置单元位置的映射。例如，`_controltemplates` 文件夹映射到 `C:\Program Files\Common Files\Microsoft Shared\Web Server Extensions\14\template\controltemplates`，而 `_controltemplates` 文件夹内的 `15` 文件夹则映射到 SharePoint 2013 服务器场中的 15 配置单元位置，例如，它映射到 `C:\Program Files\Common Files\Microsoft Shared\Web Server Extensions\15\template\controltemplates`。

SharePoint 中的所有各种系统页面都位于 `_layouts` 虚拟映射文件夹下，该文件夹映射到配置单元下 `template` 文件夹内的 `Layouts` 文件夹。当查看图 4-6 中 IIS 的文件夹结构时，可以真正看到向后兼容性的实际应用，您会注意到顶层的 `_layouts` 映射到 14 配置单元位置，然后有一个 `15` 文件夹映射到 15 配置单元。

![A449972_1_En_4_Fig6_HTML.jpg](img/A449972_1_En_4_Fig6_HTML.jpg)

图 4-6. 向后兼容性

了解文件日期是否正确，以及如何通过拥有一个可作为指南的实验服务器场来进行故障排除，是一个好主意。如果您还没有探索过其他虚拟映射文件夹，应该去探索一下。这些虚拟文件夹映射到 SharePoint 服务器的文件系统。在讨论全局程序集缓存时所指的就是这个文件系统。即位于 `IISroot` 之外、服务器文件系统中的文件。

`_login` 虚拟映射文件夹是每个 SharePoint 网站（管理中心除外）的一部分，其中存放着基于声明的身份验证所使用的 `default.aspx` 和 `web.config`。这两个文件都具有 OOB 日期，并且都不受 2016 年 11 月 CU 的影响。

`_vti_adm` 虚拟目录映射到 GAC 中的 `admisapi` 文件夹。它存放着 SharePoint 管理中心网站特定的 Web 服务、Web 服务发现页面以及管理中心的 `web.config`。

`_vti_bin` 虚拟目录映射到 GAC 中的 `ISAPI` 文件夹。`ISAPI` 文件夹位于 `C:\Program Files\Common Files\Microsoft Shared\Web Server Extensions\15\isapi`，在安装了 SharePoint 2013 SP1 和 2016 年 11 月 CU 的服务器上，它包含 270 个文件和 11 个文件夹。这些文件包括用于支持 SharePoint Web 服务的 Web 服务 (`.asmx`) 文件、Web 服务发现页面 (`.aspx`) 和动态链接库 (`.dll`) 文件。

CU 经常影响此目录。例如，此位置有一个动态链接库，它能让您很好地了解服务器文件系统上当前应用的 CU 级别。我说“很好地了解”是因为，要确定无疑，唯一的方法是检查给定 CU 更改的所有文件，然后将其与数据库中的架构（如果 CU 更改了架构）进行关联。最后，还要将版本与“管理修补程序状态”页面报告的信息进行关联，该页面从配置数据库中的 `ServerVersionInformation` 表获取信息。

`Microsoft.SharePoint.dll` 文件的产品版本位于此文件的“详细信息”选项卡上。您可以右键单击该文件，单击“属性”，然后单击“详细信息”选项卡查看此信息，或者您可以修改 Windows 资源管理器，使其显示每个文件的产品版本。这是我推荐的方法，它可以节省您确定产品版本的时间。

如果服务器场数据库的版本低于 SharePoint 服务器上的文件版本，则此 `.dll` 文件上的产品版本可能高于管理中心“服务器场”页面上报告的配置数据库版本。同样，受 CU 影响的文件系统版本也可能高于 `(get-spfarm).buildversion` cmdlet 报告的生成版本。事实上，您不应该相信“服务器场中的管理服务器”页面 (`_admin/FarmServers.aspx`) 报告的数据库版本，也不应该相信 `(Get-SPFarm).buildversion` cmdlet 检索到的版本。不信任这两者来识别服务器场 CU 版本的原因是，并非所有 CU 都会更新此信息。请查看 `OWSSVR.dll` 文件的产品版本来验证更新。

`Microsoft.SharePoint.dll`、“服务器场中的管理服务器”页面、`Get-SPFarm` 都能让您很好地了解服务器场的修补程序状态；但它们不像“管理中心管理修补程序状态”页面那样是确定的来源。“管理修补程序状态”页面能最好地反映服务器场当前修补到的状态，因为此页面上的信息来自配置数据库中的 `ServerVersionInformation` 表。一个鲜为人知的事实是，每当在 SharePoint 服务器上运行二进制文件时，以及在运行 `psconfig` 之前，此表都会更新。因此，如果您看到 `.dll` 文件版本与 `(get-spfarm).buildversion` 之间存在差异，“管理修补程序状态”页面可能会在各个行项目中同时与 `.dll` 文件和 `(get-spfarm).buildversion` 一致。但是，再次强调，请将 `OWSSVR.dll` 文件的产品版本与 `support.microsoft.com` 上给定更新的知识库文章中报告的生成版本进行比较。

如前所述，应用 CU 的二进制文件会执行许多操作，其中之一就是该过程会更新配置数据库中的 `ServerVersionInformation` 表。然后，当运行 `psconfig` 时，如果存在架构更改，“服务器场中的管理服务器”页面上的生成版本和信息会发生变化，并且 DLL 产品版本将更符合 `(get-spfarm).buildversion` 和“服务器场中的管理服务器”页面上显示的配置数据库生成版本的结果。

`_windows` 虚拟映射文件夹是每个 SharePoint 网站（管理中心除外）的一部分，其中存放着基于 NTLM 的身份验证所使用的 `default.aspx` 和 `web.config`。这两个文件都具有 OOB 日期，并且都不受 2016 年 11 月 CU 的影响。

我们已经讨论过名为 `_wpresources` 的虚拟映射目录，它映射到全局程序集缓存，不保存本地配置；而是保存全局部署的 Web 部件的设置。它映射到 GAC 中的 `C:\Program Files\Common Files\Microsoft Shared\Web Server Extensions\wpresources`，并包含一个文件，即全局资源 `web.config`，在安装了 SP1 和 2016 年 11 月 CU 的服务器场中，该文件具有 OOB 日期。

我们刚才讨论的内容仅仅触及了与 SharePoint 网站和中央管理网站相关的各类文件的皮毛。微软有一个很棒的 TechNet 页面，网址是 [`https://technet.microsoft.com/en-us/library/cc721634.aspx`](https://technet.microsoft.com/en-us/library/cc721634.aspx)，其中列出了 SharePoint 放置在服务器上的关键文件夹。该页面描述了每个文件夹的用途，并解释了文件夹内的文件以及每个文件的作用。诚然，这个链接是针对 SharePoint 2010 的，但它仍然适用于当前版本。

## SharePoint Web 服务

每次创建 SharePoint 服务应用程序时，都会在 SharePoint Web 服务网站下创建一个应用程序。这些应用程序中的每一个都由 SharePoint 以 GUID 命名，并且它们包含一个虚拟路径，该路径将服务应用程序的文件映射到 GAC 中。你可以先使用 PowerShell 识别服务应用程序的 GUID，然后在 IIS 中右键单击该 GUID，再单击“浏览”，从而在 GAC 中找到映射的文件夹。

我们在第 1 章中完成了部分操作。如果你还记得，我们曾进行过一个练习，使用 PowerShell 来确定哪个 IIS 应用程序池承载了哪些 SharePoint 服务应用程序。我们发现在 IIS 中查看应用程序池时，SharePoint 托管服务应用程序池由一个 GUID 表示。我们用来查找该信息的 cmdlet 是 `Get-SPServiceApplicationPool`。图 4-7 显示了该 cmdlet 的结果。

![A449972_1_En_4_Fig7_HTML.jpg](img/A449972_1_En_4_Fig7_HTML.jpg)

图 4-7.

`Get-SPServiceApplicationPool`

SharePoint 托管服务的 ID 是 `df8a3a42-fa06-48ee-b26a-5caf4ed4931b`。在查看 IIS 时，我们可以看到此应用程序池承载了 14 个 SharePoint 服务应用程序。如果我们让 SharePoint 显示 SharePoint 服务应用程序并按 ID 排序，得到的列表与 SharePoint Web 服务网站下列出的应用程序相对应。图 4-8 显示了按 ID 排序的服务应用程序。

![A449972_1_En_4_Fig8_HTML.jpg](img/A449972_1_En_4_Fig8_HTML.jpg)

图 4-8.

SharePoint 服务应用程序与 IIS 中的应用程序相关联

现在，如果你想知道用户配置文件服务应用程序的文件在文件系统中的存储位置，你可以打开 IIS，打开 SharePoint Web 服务网站，右键单击用户配置文件服务应用程序的应用程序，单击“管理应用程序”，然后单击“高级设置”。在我的例子中，用户配置文件服务应用程序的 ID 是 `84169c29-4052-4f4a-a6e6-7fe90b56c621`，因此它在 SharePoint Web 服务中有一个名为 `84169c29-4052-4f4a-a6e6-7fe90b56c621` 的应用程序。打开高级设置后，你将看到类似于图 4-9 的内容。

![A449972_1_En_4_Fig9_HTML.jpg](img/A449972_1_En_4_Fig9_HTML.jpg)

图 4-9.

SharePoint 服务应用程序的 IIS 应用程序的高级设置

一旦你使用 `get-spserviceapplication` 识别出正在排查问题的 SharePoint 服务应用程序的 GUID，你就可以检查它是否在 IIS 中正确连接到相应的服务应用程序，并且可以验证其在 SharePoint Web 服务下的应用程序是否指向了正确的位置。

在图 4-9 的示例中，我们可以看到位于 GAC 中的用户配置文件服务文件已从 C 盘移走。如果你还记得，这只能在服务器场初始安装期间实现。在这种情况下，它们位于 `D:\Program Files\Microsoft Office Servers\15.0\WebServices\Profile`，因为我们在安装二进制文件时只是将 `C:\` 改为了 `D:\`。有时，你可能会遇到文件存储在 `D:\SharePointBinaries`、`D:\SharePointFiles` 或类似位置的构建版本。如果物理文件夹实际上是一个映射目录，且不在服务器本地，那么它需要以与服务器本地驱动器相同的速度运行。

SharePoint Web 服务网站下的所有应用程序都指向存储在 GAC 中的文件。在我的实验室服务器上（安装了 SP1 和 2016 年 11 月 CU），所有这些 Web 服务文件都具有 OOB 日期，但 Excel Web 服务除外，它的修改日期是我上次运行 `psconfig` 向导的日期。

要排查文件系统、注册表和 IIS 的问题，你不仅需要了解文件存放的位置，并能够判断文件或其 ACL 是否被修改；还需要知道在何处查看日志、日志内容说明了什么，以及如何解析日志。

从磁盘占用的角度来看，为简单邮件传输协议启用 IIS 日志记录并不会增加太多成本；因此，你应该做的一项设置是在 IIS 管理器 6.0 (`inetmgr6`) 中启用所有日志记录选项。IIS 管理器 6.0 是配置 SharePoint 传入和传出邮件设置的地方。

为了获取详细的日志，在你被要求排查邮件或警报问题之前，就应该配置 SMTP 记录所有可能的事件。正如我在第 3 章中提到的，IIS 日志的默认位置是 `C:\Windows\System32\LogFiles`。如果该目录已针对 SMTP 位置在日志记录属性中更改过，如图 4-10 所示，则会告知你目录被重定向到了何处；不过，在我们的案例中，使用的是默认位置。

![A449972_1_En_4_Fig10_HTML.jpg](img/A449972_1_En_4_Fig10_HTML.jpg)

图 4-10. 日志记录位置

为了确保你能收集到关于 SMTP 的所有详细信息，应点击日志记录属性的“高级”选项卡，并勾选所有复选框，如图 4-11 所示。

![A449972_1_En_4_Fig11_HTML.jpg](img/A449972_1_En_4_Fig11_HTML.jpg)

图 4-11. 已勾选的日志记录选项

要打开日志记录属性，你需要执行 `inetmgr6.exe`，然后在打开后右键单击 SMTP 虚拟服务器，点击“属性”，选中“启用日志记录”复选框（如果尚未选中），点击“属性”，接着点击“高级”选项卡并选择所有选项，点击“应用”，然后点击“确定”。

在第 3 章中，我们介绍了在哪里可以找到实际网站的 IIS 日志，以及如何判断哪些日志对应哪些网站。当你使用 IIS 日志排查 SharePoint 问题时，可以搜索你的网站 URL，查看日志是否返回 200 状态码或其他试图告诉你发生了什么的信息。对于邮件问题，则搜索遇到问题的别名。IIS SMTP 和错误日志并非检查邮件问题的唯一位置。事件查看器和 ULS 日志也会提供关于邮件的信息。另一个与邮件相关的查看位置是邮件队列，位于 `C:\inetpub\mailroot`。当 SharePoint 发送邮件时，它会暂时出现在队列中，然后在发送到目的地时离开队列。如果在 `inetmgr` 中未更改默认设置，传入邮件将出现在 `C:\inetpub\mailroot\drop` 文件夹中。

你可以通过在列表或库上启用电子邮件，然后向该列表或库发送邮件，来排查服务器接收邮件的能力。你可以使用以下命令测试服务器发送邮件的能力：

```
Send-MailMessage -to "recipient@anothersharepointblog.com" -from "SharePoint@anothersharepointblog.com" -Subject "Test" -body "Test for Send-MailMessage" -SmtpServer <Hostname>
```

你可以修改参数值，但保留引号。当处理到 `-SmtpServer` 参数时，将 `<Hostname>` 替换为你的主机名（例如，`-SmtpServer mdwapp01`）。

如果你有一个 SharePoint 2016 场，上述脚本可以工作，但你可能没有使用端口 25 发送邮件，并且可能正在使用 SSL，在这种情况下，你可以在根据环境修改后使用以下 PowerShell。

```
Send-MailMessage -to "recipient@anothersharepointblog.com" -from "SharePoint@anothersharepointblog.com" -Subject "Test" -body "Test for Send-MailMessage" -SmtpServer mdwapp01.contoso.com -UseSsl -Port 587
```

在确认邮件可以发送后，如果服务器有多个 IP，你还应该验证邮件是否在主 IP 上发送，而不是在其他 IP 上。这是必要的，以确保警报能够送达预期的收件人，因为 Exchange 可能设置为仅中继主 IP。以下是一个可以运行的命令行测试。

```
Ping -4
```

如果 ping 返回的是另一个 IP 而非主 IP，则服务器可能通过错误的网卡发送邮件。使用 `-4` 参数强制其以 IPv4 响应。如果 MX 记录中配置的域名需要一个与主 IP 不同的 A 记录，那么 `ping <hostname> -4` 返回的信息可能是正确的。DNS 是存储 MX 记录的地方。你可能没有访问 DNS 的权限，如果是这种情况，请询问你的域管理员，她是否可以检查 SharePoint 的 MX 记录及其对应的 A 记录。

如果服务器在一个内部 IP 上发送邮件，网络地址转换 (NAT) 表会将该 IP 转换为一个公共 IP。该公共 IP 需要有一个 A 记录，该记录被一个用于接收发往你域名的邮件的 MX 记录引用。例如，如果你的域名是 `anothersharepointblog.com`，那么你需要一个 MX 记录，将 `anothersharepointblog.com` 指向一个 A 记录名称，该名称再将邮件指向公共 IP。表 4-1 展示了不同记录之间的关系。如果你的 SharePoint 服务器是内部的，那么 A 记录的记录值将是 NAT 设备的公共接口。

表 4-1. 邮件解析记录

| 记录 FQDN | 记录类型 | 记录值 | MX 优先级 |
| --- | --- | --- | --- |
| `mailServer.AnotherSharePointBlog.com` | A | 47.196.125.11 | |
| `AnotherSharePointBlog.com` | MX | `mailServer.AnotherSharePointBlog.com` | 10 |

有时，列表和库上的传入邮件设置会因对列表或库初始名称的手动更改而变得混乱。发生这种情况时，你有时会看到邮件堆积在 drop 文件夹中。如果你有数千个网站以及更多的列表和库，识别已启用邮件的列表以及这些列表或库用于邮件的别名可能看起来是一项艰巨的任务。幸运的是，这个 PowerShell 可以派上用场：

```powershell
$SPWebApp = Get-SPWebApplication http://URLtoYourWebApplication
#创建一个名为 Email-enabled-lists.txt 的文本文件
"E-Mail,List,Site" > "EMail-Enabled.txt" #将标题写入文本文件
foreach ($SPsite in $SPwebApp.Sites)  # 获取网站集集合
{
    foreach($SPweb in $SPsite.AllWebs)  # 获取子网站集合
    {
        foreach ($SPList in $SPweb.Lists) # 获取每个子网站中的列表
        {
            if ( ($splist.CanReceiveEmail) -and ($SPlist.EmailAlias) )
            {
                # 向管理员提供一些反馈
                WRITE-HOST "E-Mail -" $SPList.EmailAlias "is configured for the list "$SPlist.Title "in "$SPweb.Url
                #将数据追加到 txt 文件
                $SPList.EmailAlias + "," + $SPlist.Title +"," + $SPweb.Url >> EMail-Enabled-lists.txt
            }
        }
    }
}
```

在获得所有已启用邮件的列表清单后，查看 `C:\inetpub\mailroot\drop` 下的 drop 文件夹，或者如果在 `inetmgr6` 中指定了自定义位置，则查看该自定义位置。一旦你确定了 drop 文件夹并打开它，如果消息没有被移动，就会变得非常明显。假设你已经验证了在场和 DNS 中正确配置了传入邮件，你可以打开 drop 文件夹中的每个 `.eml` 文件并查看 `to:` 位置。然后，你可以使用在枚举网站时生成的列表，通过匹配别名、列表名称和网站，来确定传入邮件属于哪个列表。

一旦你匹配到列表，可能需要进入列表的设置，进入电子邮件设置，然后移除别名，应用该更改，再将别名添加回去并应用别名，方法是点击“确定”。

如果您的列表是自定义列表，则需要获取列表 ID，并将其附加到 `_layouts/15/emailsettings.aspx?List=<在此处插入列表 ID>` 后面。

SharePoint 中的所有网站集至少包含一个网站，即顶级网站；任何子网站都是额外的网站。因此，层次结构是：Web 应用程序包含网站集，在对象模型中称为 `Sites`，而 `Sites` 包含子网站，在对象模型中称为 `webs`。您可以通过一点 PowerShell 来获取列表 ID：

```
$site = get-spsite http://portal.contoso.com
$site.allwebs.lists | ft title, id
```

这种方法的唯一问题是它使用了网站集对象和 `allwebs` 属性，该属性包括顶级网站和所有子网站。理论上，这会剥离一层，并暴露可能成千上万个列表和库及其标题和 ID。图 4-12 显示了针对该网站集执行上述命令的部分输出。

![A449972_1_En_4_Fig12_HTML.jpg](img/A449972_1_En_4_Fig12_HTML.jpg)

图 4-12. 网站集中的列表

在最后一行附加一个 `Out-File` cmdlet 将生成一个文本文件，您可以在其中搜索列表名称，然后识别其 ID。以下是在最后一行末尾附加 `out-file` cmdlet 的示例：

```
$site.allwebs.lists | ft title, id | out-file c:\myfile.txt
```

您需要 ID 的原因是，在启用了电子邮件的自定义列表中，图形用户界面将没有链接供您访问电子邮件设置页面。因此，您需要通过将字符串附加到您的网站或 Web URL 来访问它。附加的字符串如下：

```
_layouts/15/EmailSettings.aspx?List={ListGUID}
```

确保将您的列表 ID 从

```
_layouts/15/EmailSettings.aspx?List={69163F9C-0BA4-4981-A3F3-FF0F48948A69}
```

转换为

```
_layouts/15/EmailSettings.aspx?List=%7B69163F9C%2D0BA4%2D4981%2DA3F3%2DFF0F48948A69%7D
```

要进行转换，请将 `{` 替换为 `%7B`，将 `}` 替换为 `%7D`，并将 `-` 替换为 `%2D`。

如果您只想返回给定子网站的列表，可以使用 `get-SPWeb` 和 `lists` 属性，如图 4-13 所示。

![A449972_1_En_4_Fig13_HTML.jpg](img/A449972_1_En_4_Fig13_HTML.jpg)

图 4-13. 子网站中的列表

这似乎是使用 `get-member` cmdlet 作为故障排除工具的好时机。要识别某物的问题，您必须知道当一切正常时该物应该是什么样子。这就是 `get-member` cmdlet 如此强大的原因。您知道可以对 `get-member` 本身使用 `get-member` 吗？是的，您可以对 `get-member` 使用 `get-member`。那么，为什么要这样做呢？答案是，这样您就可以让结果换行并显示有关各种方法和属性的更多信息。

例如，`Get-SPWeb` 返回的 Web 对象的 `lists` 属性是一个集合。实际的 .NET 名称是 `Microsoft.SharePoint.SPListCollection Lists`。这其实并不重要，但知道它是一个集合是件好事，因为这意味着它很可能有自己的子属性层。正如您在图 4-13 中看到的，`Lists` 属性至少有两个子属性：`Title` 和 `ID`。实际上，它远不止两个子属性。

如果您使用 `get-member` 来询问 SharePoint 关于列表的信息，SharePoint 会告诉您有三种主要类型的列表：

*   `Microsoft.SharePoint.SPList`

*   `Microsoft.SharePoint.SPDocumentLibrary`

*   `Microsoft.SharePoint.SPPictureLibrary`

所有这些类型的列表都有类似的方法，唯一的例外是 `Microsoft.SharePoint.SPList` 没有 `GetItemsInFolder` 方法，这很合理，因为常规列表没有文件夹；而文档库和图片库则有文件夹。

在属性方面，常规的 SharePoint 列表没有名为 `CheckedOutFiles` 的属性；而 `Microsoft.SharePoint.SPDocumentLibrary` 和 `SPPictureLibrary` 都允许文件被签出，因此它们需要一种方法将文件添加到可获取的已签出文件数组或集合中。`SPDocumentLibrary` 和 `SPPictureLibrary` 的属性是相同的。`SPList` 缺少以下属性：

*   `CheckedOutFiles`

*   `DocumentTemplateUrl`

*   `EmailInsertsFolder`

*   `IsCatalog`

*   `ServerRelativeDocumentTemplateUrl`

*   `ThumbnailsEnabled`

*   `ThumbnailSize`

*   `WebImageHeight`

*   `WebImageWidth`

所以，下次有人问您库和列表有什么区别时，您可以告诉他们，区别其实不大，列表比库少一个方法和九个属性。您还可以提到，库具有与图像和缩略图相关的属性，并且能够识别所有已签出的文件。

有些属性只允许管理员获取信息，而其他属性则允许管理员不仅获取信息，还能设置信息。每当您想要更改属性时，您应该查找一个 `update` 方法，然后在将属性实例化为变量后调用该方法。例如，如果您想更改列表的标题，您可以先找到列表 ID，然后将该列表实例化为一个变量，通过点源其标题来测试您是否获得了该列表，然后修改标题并更新它。

```
$web = get-SPWeb http://portal.contoso.com/news
$Imagelist = $web.lists | ? {$_.id -eq "300a9bf8-341c-4a2a-a5fc-fae9197b45c5"}
$Imagelist.title
#返回列表标题 Images
$Imagelist.title = "Cool Images"
$Imagelist.title
#返回列表标题 Cool Images
$Imagelist.update()
```

这个示例是本文最接近某种开发的内容。它使用了一个 SP PowerShell cmdlet 来对 `Images` 列表进行更改。诚然，这可以通过图形用户界面完成；但这里的重点是，因为这是一个 SharePoint cmdlet，SharePoint 意识到了这一更改。

有时，会在不应该进行更改的地方对文件进行更改。有时这些更改具有破坏性，以至于损坏网站，使其无法打开，而是显示如图 4-14 所示的消息。

![A449972_1_En_4_Fig14_HTML.jpg](img/A449972_1_En_4_Fig14_HTML.jpg)

图 4-14. 网站已被严重破坏

有时，当出现此消息时，如果问题是由于文件 `applicationhost.config` 损坏所致，您可以通过恢复 `applicationhost.config` 备份来使网站重新工作。要从备份中恢复，请先复制位于 `C:\Windows\system32\inetsrv\config\` 的当前 `applicationhost.config` 文件，然后删除可能已损坏的文件，最后从位于 `C:\inetpub\history\` 的备份目录中复制 `applicationhost.config`。在服务器场中的每台服务器上完成此操作后，重新启动 IIS；问题应该会得到解决。

我有一篇关于在整个服务器场中重置 IIS 的博客文章，地址是 [`https://anothersharepointblog.com/reset-iis-on-all-servers-in-a-farm`](https://anothersharepointblog.com/reset-iis-on-all-servers-in-a-farm) 。该脚本并非我创建；但它在不使用最低角色技术的 SharePoint 服务器场中运行良好；因此，适用于非 SharePoint 2016 的服务器场。脚本如下：

```
##########################################################################################
# 此脚本允许你对 SharePoint 场中的所有服务器执行 IIS 重置
# 所需参数：无
##########################################################################################
If ((Get-PSSnapIn -Name Microsoft.SharePoint.PowerShell -ErrorAction SilentlyContinue) -eq $null )
{Add-PSSnapIn -Name Microsoft.SharePoint.PowerShell}
$host.Runspace.ThreadOptions = "ReuseThread"
#定义在所有服务器上执行 IIS 重置的函数
function Do-IISreset
{
try
{
#获取将要执行 IISReset 的服务器
$spServers= Get-SPServer | ? {$_.Role -eq "Application"}
foreach ($spServer in $spServers)
{
Write-Host "正在对服务器 $spServer 执行 IIS 重置" -f blue
Iisreset $spServer /noforce "\\"$_.Address
iisreset $spServer /status "\\"$_.Address
}
Write-Host "IIS 重置成功完成!!" -f blue
}
catch [System.Exception]
{
write-host -f red $_.Exception.ToString()
}
}
Start-SPAssignment –Global
#调用函数
Do-IISReset
Stop-SPAssignment –Global
Remove-PSSnapin Microsoft.SharePoint.PowerShell
```

如果你在 SharePoint 2016 场上运行此脚本，则需要移除 `| ? {$_.Role -eq "Application"}`，否则它只会重置应用程序服务器上的 IIS。请从以下行中移除这部分内容：

```
$spServers= Get-SPServer | ? {$_.Role -eq "Application"}
```

本质上，如果你能够从服务器上（无论是否使用 hosts 条目）打开网站，就说明网站运行正常，且 IIS 中不存在需要关注的问题。如果你无法从服务器上打开网站，并且已经确认存在绑定，则可以尝试运行 `nslookup` 命令来确定 DNS 是否包含你网站的记录。如果你能通过 hosts 条目打开网站，但无法在不使用 hosts 条目的情况下打开，那么问题可能出在 DNS 上。

hosts 文件位于 `C:\windows\system32\etc\drivers`。你可以在运行栏中输入 `drivers` 并点击确定，快速访问此位置。hosts 文件可能包含也可能不包含使用 Web 服务器 IP 对 Web 服务器上网站的引用。修改 hosts 文件以包含对 SharePoint 服务器上网站的引用是完全可行的，这些服务器上已实例化并运行着 Microsoft SharePoint Foundation Web 应用程序服务（可通过“服务器上的服务”页面或运行 `get-spserviceinstance` 来确定正在运行的服务），这样这些服务器就能将网站名称解析到它们自己的 IP 地址。

以下 PowerShell 可用于确定哪些服务器正在运行导致 IIS 启动 SharePoint 网站的服务：

```
Get-SPServiceInstance | ? {$_.typename -like "Microsoft SharePoint foundation web*"} | ft typename, status, server –wrap
```

图 4-15 展示了此 PowerShell 命令的实际运行情况。请注意，该服务在场中的两台服务器上均已启动。

![A449972_1_En_4_Fig15_HTML.jpg](img/A449972_1_En_4_Fig15_HTML.jpg)

图 4-15.

`get-spfarm` 的服务器属性，服务器上的服务

默认情况下，系统日志位于 `%SystemRoot%\System32\Winevt\Logs\`，这通常对应 `C:\Windows\System32\Winevt\Logs\`。这些事件查看器日志以扩展名为 `.evt` 的文件存储。这些文件均未设置为存档；而是配置为在达到最大日志大小 20480KB（即 20MB）后进行覆盖。如果你发现日志很快变满且无法保留足够长的历史记录，可以通过组策略或手动方式增加此设置。

要手动增加日志文件的大小，可以打开计算机管理，依次点击“系统工具”、“事件查看器”、“Windows 日志”，右键单击要增加大小的日志，然后点击“属性”。在“常规”选项卡中，可以增加最大日志大小。图 4-16 显示了应用程序日志的默认设置。

![A449972_1_En_4_Fig16_HTML.jpg](img/A449972_1_En_4_Fig16_HTML.jpg)

图 4-16.

覆盖与不覆盖

我不建议手动清除日志，因为当服务器无法写入日志时可能会关闭。你可以选择在日志达到指定大小时将其存档，在这种情况下，你需要手动监控日志占用的驱动器空间。设置最大日志大小的组策略位于“计算机配置”、“管理模板”：从本地计算机检索的策略定义（ADMX 文件）、“Windows 组件”、“事件日志服务”，然后选择相应的日志。图 4-17 显示了应用程序日志的设置，在此域中，该设置不受组策略控制。

![A449972_1_En_4_Fig17_HTML.jpg](img/A449972_1_En_4_Fig17_HTML.jpg)

图 4-17.

指定最大日志文件大小（未配置）

在搜索 Windows 事件日志时，最好先按日志进行筛选，仅显示红色和黄色条目。换句话说，移除白色条目。白色条目是信息性消息，你可以在识别出可能与正在排查的问题相关或不相关的红色（严重或错误）或黄色（警告）消息后再查看它们。

要筛选日志，请打开计算机管理（`compmgmt.msc`）并导航到事件查看器（`eventvwr.msc`），或者直接在运行栏中输入 `eventvwr.msc` 打开事件查看器。你也可以通过“管理工具”打开计算机管理。打开事件查看器后，你可以看到有多少事件属于红色和黄色类别。在图 4-18 中，过去 24 小时内仅发生了 9 个严重事件、6 个错误事件和 2 个警告事件。此场是使用最小权限原则和 AutoSPInstaller 构建的。

![A449972_1_En_4_Fig18_HTML.jpg](img/A449972_1_En_4_Fig18_HTML.jpg)

图 4-18.

还不错

要在查看日志文件之前进行筛选，只需展开“Windows 日志”，然后点击要筛选的日志以选中它，接着右键单击并点击“筛选当前日志”。在“筛选当前日志”窗口打开后，勾选“严重”、“警告”和“错误”事件级别。这将分别显示红色、黄色和红色条目。你也可以在此处仅按特定事件 ID 进行筛选。图 4-19 显示了即将按严重、警告和错误事件进行筛选的应用程序日志。

![A449972_1_En_4_Fig19_HTML.jpg](img/A449972_1_En_4_Fig19_HTML.jpg)

图 4-19.

红色、黄色和红色

有时，你的用户会提供一个关联 ID 供你在 ULS 日志中搜索，同时他们还会附带错误发生的时间。通常，这会以图片的形式提供，如图 4-20 所示。

![A449972_1_En_4_Fig20_HTML.jpg](img/A449972_1_En_4_Fig20_HTML.jpg)

图 4-20.

抱歉，出现了一些严重问题

你可能事后才发现这个问题，而不是立即发现。如果是这种情况，即你事后才发现出了问题，希望图片中包含关联 ID 和时间戳。如果你有时间戳，就可以在开始搜索 ULS 日志时，对 Windows 事件日志进行排序，查找要在 ULS 日志中搜索的事件 ID。这些事件 ID 在谷歌搜索中也非常有用。

要筛选事件日志，请返回图 4-19 所示的界面，除了搜索严重、警告和错误事件外，还可以包含一个自定义日期范围，如图 4-21 所示。自定义范围应与“抱歉，出现了一些问题”图片上列出的日期和时间更加一致。

![A449972_1_En_4_Fig21_HTML.jpg](img/A449972_1_En_4_Fig21_HTML.jpg)

图 4-21. 自定义日期搜索

当你获得红色和黄色的事件 ID 后，就可以准备打开 ULS 日志了。默认情况下，ULS 日志位于 `C:\Program Files\Common Files\microsoft shared\Web Server Extensions\15\LOGS`，除非你已将其移至非操作系统驱动器；由于这些日志的写入量很大，将其移至非系统盘是最佳实践。默认情况下，跟踪日志会记录跟踪严重性为中等或更高的事件，因此，移动日志位置是个好主意。我们之前已经介绍过用于移动日志的 PowerShell 命令。你也可以通过管理中心 GUI 来移动日志，只需确保在更改日志位置之前，目标日志目录已存在即可。日志位置位于“配置诊断日志记录”（`<管理中心 URL:端口>/_admin/metrics.aspx`）页面和“配置使用情况和运行状况数据收集”（`<管理中心 URL:端口>/_admin/LogUsage.aspx`）页面上。

一旦你确定了 ULS 日志的位置，就可以用记事本打开日志，或者更好的选择是使用 ULSViewer。后续章节会更详细地介绍 ULSViewer，因此这里我不再深入展开，只需说明一点：通过关联 ID 和任何 Windows 事件 ID 进行筛选，是深入挖掘日志中包含关键术语信息部分以搜索解决方案的好方法。Windows 事件日志允许你将信息复制为文本，我们将在后面的章节中讨论这一点；因为你会使用这些文本以及 ULS 中找到的文本，在 Bing 或 Google 中执行查询。

请记住，并非所有内容都在互联网上有文档记录。例如，我一直觉得奇怪的是，SharePoint 没有将 IIS 中用于服务应用程序池的帐户添加到 `WSS_Admin_WPG` 组。原因是 SharePoint 将 `WSS_WPG` 组的完全控制权授予了各种文件系统位置。这在任何名为“SharePoint 中的帐户权限和安全设置...”的 TechNet 文章中都没有记录。SharePoint 2013 版本的这篇文章位于 [`https://technet.microsoft.com/en-us/library/cc678863`](https://technet.microsoft.com/en-us/library/cc678863) `(v=office.15).aspx`。如果你查看索引的 ACL 并将其与那篇文章中列出的内容进行比较，你会发现 `WSS_WPG` 组对搜索索引位置拥有完全控制权这一事实在互联网上并没有文档记录；但实际上，在你的服务器场中情况就是如此。图 4-22 显示了测试实验室服务器场中索引的位置以及保存该索引的文件夹的 ACL。

![A449972_1_En_4_Fig22_HTML.jpg](img/A449972_1_En_4_Fig22_HTML.jpg)

图 4-22. 索引位置和 ACL

你可以使用 PowerShell 确定索引位置。图 4-22 中的索引从其实例化的位置来看存在问题，我们将在第 7 章和第 8 章中讨论这一点。要确定索引位置，请使用我的同事兼 Rackspace SharePoint 工程师朋友 Scott Fawley 贡献的这个脚本：

```
$ssa = Get-SPServiceApplication –Name “”
$active = Get-SPEnterpriseSearchTopology -SearchApplication $ssa -Active
Get-SPEnterpriseSearchComponent -SearchTopology $active
```

你需要获取或知道 SharePoint 搜索服务应用程序的名称，以便在需要时替换 `<Search Service Application>`。在编写本书时使用的测试服务器场中，搜索服务应用程序的名称为 `Search Service Application`。

你只需要运行它所需的搜索服务应用程序的名称。要确定名称，可以运行以下命令：

```
Get-SPServiceApplication | ? {$_.typename –like “Search*”}
```

结果将类似于图 4-23 所示。

![A449972_1_En_4_Fig23_HTML.jpg](img/A449972_1_En_4_Fig23_HTML.jpg)

图 4-23. 搜索服务应用程序

从这里开始，你将需要使用 `Search Service App...` 为了确保在 Scott 的脚本中使用正确的名称，你只需要修改 `Get-SPServiceApplication` cmdlet，使其通过管道传递给 `Format-Table` cmdlet，这将显示完整的、未截断的显示名称；或者，你也可以在管理中心的“管理服务应用程序”页面中找到搜索服务应用程序名称。如果你选择使用 PowerShell 方式，这里有一行命令：

```
Get-SPServiceApplication | ? {$_.typename –like "Search*"} | ft displayname
```

Scott 还分享了一个不需要搜索服务应用程序名称的脚本。这个脚本可以轻松获取搜索服务应用程序的索引位置，并且出现在许多博客上：

```
$ssa = Get-SPEnterpriseSearchServiceInstance
$ssa.Components
```

运行后，如果你将二进制文件创建在 D 盘上，它将显示以下内容。请注意在图 4-24 中，C 盘上仍然有搜索索引的引用，而 D 盘也获得了其中的一部分。

![A449972_1_En_4_Fig24_HTML.jpg](img/A449972_1_En_4_Fig24_HTML.jpg)

图 4-24. 搜索索引被拆分

我们将在第 7 章和第 8 章讨论操作搜索拓扑和排查搜索问题时，进一步讨论搜索。在最小权限服务器场中，用于 SharePoint Hosted Services 应用程序池的帐户不是本地管理员组的成员，我一直觉得奇怪的是，SharePoint 没有将 IIS 中用于服务应用程序池的帐户添加到 `WSS_Admin_WPG` 组。原因是 SharePoint 将 `WSS_WPG` 组的完全控制权授予了各种文件系统位置。这在任何名为“SharePoint 中的帐户权限和安全设置...”的 TechNet 文章中都没有记录。SharePoint 2013 版本的这篇文章位于 [`https://technet.microsoft.com/en-us/library/cc678863`](https://technet.microsoft.com/en-us/library/cc678863) `(v=office.15).aspx`，如果你阅读那篇文章，你不会看到任何提及 `WSS_WPG` 对应用程序目录拥有完全控制权的内容。然而，正如我们在图 4-22 和图 4-25 中看到的，`WSS_WPG` 成员确实对索引拥有完全控制权。请注意 `WSS_WPG` 组如何对应用程序目录拥有完全控制权以便进行索引。

![A449972_1_En_4_Fig25_HTML.jpg](img/A449972_1_En_4_Fig25_HTML.jpg)

图 4-25. SharePoint 授予了 `WSS_WPG` 完全控制权

诸如此类的事情就是为什么你不能完全相信互联网上关于 SharePoint 的一切。然而，当涉及到搜索 SharePoint 错误的解决方案时，互联网是最好的查找地点之一；你只需要小心谨慎，在根据任何建议采取行动之前，确保你理解了博客文章所建议的内容。这就是为什么最好有一个可以在某些情况下重现问题的服务器场。

如果你在 Windows 操作系统日志中搜索在 ULS 日志中找到的事件 ID，并在 ULS 日志中搜索在 Windows 事件查看器日志中找到的关键、错误和警告事件，你将找到最适合查询的搜索词。在后面的章节中，我们将演示这一点，并添加一些图片以及一个非常酷的脚本，让你可以在服务器上搜索日志。在这一点上，我们只是想提一下日志之间的这种关系。IIS 日志和 ULS 日志之间也存在类似的关系，我们将在第 9 章中探讨。

## 关于注册表

到目前为止，我们还没有真正深入探讨注册表。之前我曾简要提到过，在从应用服务器抓取内容或从具有 IIS 绑定的服务器导航到 SharePoint 网站时，可以使用 `BackConnectionHostNames` 或 `DisableLoopbackCheck`。


## DisableLoopbackCheck 与 BackConnectionHostNames

`DisableLoopbackCheck` 是安全性较低的选项，但通常也是最容易管理的。你只需创建一个名为 `DisableLoopbackCheck` 的 `DWORD`，并将其值设置为 1。此注册表项的位置是 `HKLM\SYSTEM\CurrentControlSet\Control\Lsa`。

`BackConnectionHostNames` 实现了与 `DisableLoopbackCheck` 相同的功能，但不会降低服务器的安全性。`BackConnectionHostNames` 项是一个多字符串注册表键，位于 `HKLM\SYSTEM\CurrentControlSet\Control\Lsa\MSV1_0`。它需要更多的工作，因为每次创建 HHSC 或 PBSC 时，都需要将网站集添加到多字符串中的网站集列表中。

默认情况下，`DisableLoopbackCheck` 和 `BackConnectionHostNames` 都不存在；只需要其中一个。同时使用两者并不会提供额外的安全性。

## 检索 MS Office 产品密钥

如果出于某种原因，你需要从 SharePoint 服务器检索 MS Office 产品密钥；换句话说，就是用于安装 SharePoint 的密钥。你可以使用 J. T. 编写的以下脚本：

```
function Search-RegistryKeyValues {
param(
[string]$path,
[string]$valueName
)
Get-ChildItem $path -recurse -ea SilentlyContinue |
% {
if ((Get-ItemProperty -Path $_.PsPath -ea SilentlyContinue) -match $valueName)
{
$_.PsPath
}
}
}
# find registry key that has value "digitalproductid"
# 32-bit versions
$key = Search-RegistryKeyValues "hklm:\software\microsoft\office" "digitalproductid"
if ($key -eq $null) {
# 64-bit versions
$key = Search-RegistryKeyValues "hklm:\software\Wow6432Node\microsoft\office" "digitalproductid"
if ($key -eq $null) {Write-Host "MS Office is not installed.";break}
}
$valueData = (Get-ItemProperty $key).digitalproductid[52..66]
# decrypt base24 encoded binary data
$productKey = ""
$chars = "BCDFGHJKMPQRTVWXY2346789"
for ($i = 24; $i -ge 0; $i--) {
$r = 0
for ($j = 14; $j -ge 0; $j--) {
$r = ($r * 256) -bxor $valueData[$j]
$valueData[$j] = [math]::Truncate($r / 24)
$r = $r % 24
}
$productKey = $chars[$r] + $productKey
if (($i % 5) -eq 0 -and $i -ne 0) {
$productKey = "-" + $productKey
}
}
Write-Host "MS Office Product Key:" $productKey
```

只需将其保存到一个 `.ps1` 文件中，然后调用该 `.ps1` 文件，或者将其全部粘贴到管理 Shell 中并按几次回车键。如果你正在排查 SharePoint 记录问题，却找不到曾经拥有的企业密钥信息，这个脚本会非常有用。

## Hive 的位置与权限

Hive 存在于文件系统的 `C:\Program Files\Common Files\microsoft shared\Web Server Extensions` 路径下，也存在于注册表的 `HKLM\SOFTWARE\Microsoft\Shared Tools\Web Server Extensions` 路径下。在此位置下，有一个名为 `15` 的键，代表 Hive。在该键下，有各种保存着场相关数据的键。任何代码都不应修改这些键以及其他注册表设置的权限。实际上，`WSS_Admin_WPG` 和 `WSS_WPG` 组在注册表中 `15` Hive 键的 ACL 上没有访问权限。如果这两个组对 `15` 键拥有权限，那么该场将不是最小权限的。

本地管理员组对 `15` 键拥有完全控制权，这种完全控制权是从 Microsoft 键 `HKLM\SOFTWARE\Microsoft` 继承而来的。能够检查一个干净的实验室或创建一个实验室作为参考，对于排查场注册表中的权限问题非常重要。

在 `15` 键下，有许多子键，如图 4-26 所示。

![A449972_1_En_4_Fig26_HTML.jpg](img/A449972_1_En_4_Fig26_HTML.jpg)

图 4-26.

WSS 键

`WSS_Admin_WPG` 和 `WSS_WPG` 组被明确授予了对 `Search` 键、`Secure` 键和 `WSS` 键的权限。它们对 `15` 键或图 4-26 中显示的任何其他键都没有权限。请注意，`15` 键通过 `REG_SZ` 值让服务器知道 Hive 的位置，并且服务器显示 SharePoint 已安装。

## WSS 键的内容

`WSS` 源自 Windows SharePoint Services，在这个键下包含各种设置。你可以在这里找到日志的位置、最大日志大小、日志记录使用的最大磁盘空间、SharePoint 二进制文件是安装在 C 盘还是 D 盘，以及管理中心网站的 URL。`WSS` 键下还有其他包含信息的子键；例如，`InstalledProducts` 键包含可能已安装产品的 GUID。表 4-2 列出了你可能会在此键下找到的内容。

表 4-2.

SharePoint 产品和 SKU 编号

| 产品 SKU | 产品 |
| --- | --- |
| `BEED1F75-C398-4447-AEF1-E66E1F0DF91E` | SharePoint Foundation 2010 |
| `1328E89E-7EC8-4F7E-809E-7E945796E511` | Search Server Express 2010 |
| `B2C0B444-3914-4ACB-A0B8-7CF50A8F7AA0` | SharePoint Server 2010 Standard Trial |
| `3FDFBCC8-B3E4-4482-91FA-122C6432805C` | SharePoint Server 2010 Standard |
| `88BED06D-8C6B-4E62-AB01-546D6005FE97` | SharePoint Server 2010 Enterprise Trial |
| `D5595F62-449B-4061-B0B2-0CBAD410BB51` | SharePoint Server 2010 Enterprise |
| `BC4C1C97-9013-4033-A0DD-9DC9E6D6C887` | Search Server 2010 Trial |
| `08460AA2-A176-442C-BDCA-26928704D80B` | Search Server 2010 |
| `84902853-59F6-4B20-BC7C-DE4F419FEFAD` | Project Server 2010 Trial |
| `ED21638F-97FF-4A65-AD9B-6889B93065E2` | Project Server 2010 |
| `926E4E17-087B-47D1-8BD7-91A394BC6196` | Office Web Companions 2010 |
| `35466B1A-B17B-4DFB-A703-F74E2A1F5F5E` | Project Server 2013 |
| `BC7BAF08-4D97-462C-8411-341052402E71` | Project Server 2013 Preview |
| `C5D855EE-F32B-4A1C-97A8-F0A28CE02F9C` | SharePoint Server 2013 |
| `CBF97833-C73A-4BAF-9ED3-D47B3CFF51BE` | SharePoint Server 2013 Preview |
| `B7D84C2B-0754-49E4-B7BE-7EE321DCE0A9` | SharePoint Server 2013 Enterprise |
| `298A586A-E3C1-42F0-AFE0-4BCFDC2E7CD0` | SharePoint Server 2013 Enterprise Preview |



| D6B57A0D-AE69-4A3E-B031-1F993EE52EDC | Microsoft Office Web Apps Server 2013 |
| 9FF54EBC-8C12-47D7-854F-3865D4BE8118 | SharePoint Foundation 2013 |
| 716578D2-2029-4FF2-8053-637391A7E683 | SharePoint 2016 Enterprise |
| 4F593424-7178-467A-B612-D02D85C56940 | SharePoint 2016 Standard |
| 435d4d60-f4cf-421d-abc8-129e4b57f7a6 | SharePoint 2016 Trail |
| 5DB351B8-C548-4C3C-BFD1-82308C9A519B | SharePoint 2016 Trail |

以下是一个 PowerShell 脚本，你可以运行它来查找 SharePoint 服务器上安装的 SKU，不要与安装密钥混淆。此代码改编自网络上的帖子，这些帖子使用了 Ed Wilson 编写的函数。

```
Function Get-RegistryKeyPropertiesAndValues
{
    Param(
        [Parameter(Mandatory=$true)]
        [string]$path)
    Push-Location
    Set-Location -Path $path
    Get-Item . |
    Select-Object -ExpandProperty property |
    ForEach-Object {
        New-Object psobject -Property @{“property”=$_;
        “Value” = (Get-ItemProperty -Path . -Name $_).$_}}
    Pop-Location
}

$products = @{
    "BEED1F75-C398-4447-AEF1-E66E1F0DF91E" = "SharePoint Foundation 2010";
    "1328E89E-7EC8-4F7E-809E-7E945796E511" = "Search Server Express 2010";
    "B2C0B444-3914-4ACB-A0B8-7CF50A8F7AA0" = "SharePoint Server 2010 Standard Trial";
    "3FDFBCC8-B3E4-4482-91FA-122C6432805C" = "SharePoint Server 2010 Standard";
    "88BED06D-8C6B-4E62-AB01-546D6005FE97" = "SharePoint Server 2010 Enterprise Trial";
    "D5595F62-449B-4061-B0B2-0CBAD410BB51" = "SharePoint Server 2010 Enterprise";
    "BC4C1C97-9013-4033-A0DD-9DC9E6D6C887" = "Search Server 2010 Trial";
    "08460AA2-A176-442C-BDCA-26928704D80B" = "Search Server 2010";
    "84902853-59F6-4B20-BC7C-DE4F419FEFAD" = "Project Server 2010 Trial";
    "ED21638F-97FF-4A65-AD9B-6889B93065E2" = "Project Server 2010";
    "926E4E17-087B-47D1-8BD7-91A394BC6196" = "Office Web Apps 2010";
    "35466B1A-B17B-4DFB-A703-F74E2A1F5F5E" = "Project Server 2013";
    "BC7BAF08-4D97-462C-8411-341052402E71" = "Project Server 2013 Preview";
    "C5D855EE-F32B-4A1C-97A8-F0A28CE02F9C" = "SharePoint Server 2013";
    "CBF97833-C73A-4BAF-9ED3-D47B3CFF51BE" = "SharePoint Server 2013 Preview";
    "B7D84C2B-0754-49E4-B7BE-7EE321DCE0A9" = "SharePoint Server 2013 Enterprise";
    "298A586A-E3C1-42F0-AFE0-4BCFDC2E7CD0" = "SharePoint Server 2013 Enterprise Preview";
    "D6B57A0D-AE69-4A3E-B031-1F993EE52EDC" = "Microsoft Office Online";
    "9FF54EBC-8C12-47D7-854F-3865D4BE8118" = "SharePoint Foundation 2013";
    "716578D2-2029-4FF2-8053-637391A7E683" = "SharePoint 2016 Enterprise";
    "4F593424-7178-467A-B612-D02D85C56940" = "SharePoint 2016 Standard";
    "435d4d60-f4cf-421d-abc8-129e4b57f7a6" = "SharePoint 2016 Trail";
    "5DB351B8-C548-4C3C-BFD1-82308C9A519B" = "SharePoint 2016 Trail"
}

$registryPath = "HKLM:software\Microsoft\Shared Tools\Web Server Extensions\$((Get-SPFarm).BuildVersion.Major).0\WSS\InstalledProducts"

Get-RegistryKeyPropertiesAndValues -path $registryPath |
ForEach-Object { Write-Host "Installed product: $($products.Get_Item($_.value)) (SKU ID: $($_.value))" }

Write-Host "Installed version: $((Get-SPFarm).BuildVersion)"
```

运行上述代码后，它会遍历你的注册表，并提取出服务器场的内部版本号和已安装的 SKU，如图 4-27 所示。

![A449972_1_En_4_Fig27_HTML.jpg](img/A449972_1_En_4_Fig27_HTML.jpg)

图 4-27. 正在运行的 SharePoint 版本

当你为管理中心使用 SSL 时，`CentralAdministrationURL` REG_SZ 键有时会在运行 psconfig 后自行重置，导致管理中心打开出现问题。你可以导航到如图 4-28 所示的位置。

![A449972_1_En_4_Fig28_HTML.jpg](img/A449972_1_En_4_Fig28_HTML.jpg)

图 4-28. 管理中心 URL

你可以查看 `datapath` REG_SZ 键，以确定 SharePoint 二进制文件是否安装在了默认位置之外的其他位置。SharePoint 安装完成后，请勿更改 `datapath`。实际上，除了 `CentralAdministrationURL` 之外，不要在此处更改任何内容，并且仅当你为 SharePoint 使用自定义 URL 或 SSL，并且在运行 psconfig 后遇到问题时，才更改该值。

以下是一个 PowerShell 脚本，你可以运行它来向注册表查询 `CentralAdministrationURL` 的值：

```
Get-ItemProperty -Path "HKLM:HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Shared Tools\Web Server Extensions\15.0\WSS\" -Name CentralAdministrationURL | select CentralAdministrationURL
```

以下是一个 PowerShell 脚本，允许你在注册表中将管理中心 URL 更改为你的 URL：

```
$CentralAdminURL = "http://your-URL:5000/default.aspx"
Set-ItemProperty -Path "HKLM:HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Shared Tools\Web Server Extensions\15.0\WSS\" -Name CentralAdministrationURL -Value $CentralAdminURL
```


进行手动编辑时，注册表应该是最后的选择。例如，你可能会注意到，在 `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Shared Tools\Web Server Extensions\15.0\Secure` 下的 `Secure` 键中，有一个配置数据库的连接字符串。这是 SharePoint 用于定位其配置数据库的键。不要直接在注册表中修改该键，而应使用 SQL 客户端配置工具。

当你查看 SharePoint 2013 服务器场的 SharePoint 注册表设置的根键时，你将看到 `HKLM\SOFTWARE\Microsoft\Office Server\15.0\`。在这里，你可以找到服务器场的内部版本号、二进制安装期间选择的初始安装路径，以及服务器场初始部署时的其他相关信息。

无论何时查看注册表，你都应该只是查看。如果你决定进行更改，应首先备份注册表。你可以通过导出整个计算机的注册表来做到这一点。方法是右键单击顶部节点（计算机节点），选择“导出”，然后为 `.reg` 文件命名。对于 SharePoint，最好先导出被更改的键，然后再导出整个注册表。

这绝不是对 SharePoint 注册表更改的全面介绍；但希望它能带你更深入地了解。你可以参考第 2 章，遍历注册表到每个位置以了解更多信息。在本书的不同部分，当我们讨论服务应用程序、SQL Server 或任何适合注册表的地方进行故障排除时，我们都会涉及注册表。

在结束本章之前，我们至少应该有一个练习。毕竟，没有练习的章节怎么能算完整呢？

## 创建重定向站点

在本练习中，我们将创建一个站点，将所有进入 80 端口的流量重定向到 443 端口。在创建此规则之前，请确保你的 SharePoint 中有一个在 SSL 上运行的站点。如果你不知道如何操作，可以购买一本《构建 SharePoint 2016 家庭实验室》，那本书中关于如何使用 SSL 运行站点有非常详细的介绍。好了，不再厚颜无耻地自我推销了，我们开始吧！

安装 URL 重写。你可以从 [`http://go.microsoft.com/?linkid=9722532`](http://go.microsoft.com/?linkid=9722532) 下载安装程序，然后将其复制到 Azure VM 中。

1.  在 IIS 中创建一个名为 REDIRECT 的新站点。

![A449972_1_En_4_Figa_HTML.jpg](img/A449972_1_En_4_Figa_HTML.jpg)

    1.  在站点名称字段中输入 REDIRECT。以下屏幕截图显示了一个空的站点名称字段。
    2.  在物理路径字段中输入 `C:\inetpub\wwwroot\Redirect`。
    3.  将主机标头留空，以便无论 URL 如何，所有 80 端口的流量都会被重定向。
    4.  单击“确定”。

2.  创建一个从 HTTP 到 HTTPS 的重定向规则，如下面的屏幕截图所示。

![A449972_1_En_4_Figb_HTML.jpg](img/A449972_1_En_4_Figb_HTML.jpg)

    1.  在 REDIRECT 站点下单击“URL 重写”模块。
    2.  单击“添加规则”。
    3.  在“入站规则”下选择“空白规则”。
    4.  请求的 URL：与模式匹配。
    5.  使用：正则表达式
    6.  模式：`(.*)`
    7.  条件，逻辑分组：匹配所有

3.  在“条件”部分单击“添加”按钮，然后在“输入”字段中输入 `{HTTPS}`。

    1.  在“模式”字段中输入 `off`。确保选中“忽略大小写”，然后单击“确定”。

![A449972_1_En_4_Figc_HTML.jpg](img/A449972_1_En_4_Figc_HTML.jpg)

4.  在“操作”部分下，“操作类型”应为“重定向”。

    1.  重定向 URL 应为 `https://{HTTP HOST}`。
    2.  应选中“追加查询字符串”复选框，并且“重定向类型”为“永久 (301)”。

![A449972_1_En_4_Figd_HTML.jpg](img/A449972_1_En_4_Figd_HTML.jpg)

我想指出此规则所做的几件非常棒的事情。

*   它无需修改默认网站或启用默认网站。
*   它不会修改任何 SharePoint 网站来创建重定向，也不会影响 SharePoint。

最后，对于 SharePoint 场来说，最糟糕的事情之一就是在 IIS 中进行那些并非通过管理中心设置、或使用 SharePoint PowerShell cmdlet、或 SharePoint 解决方案包自然产生的修改。正如我之前提到的，但有必要强调，避免直接在 IIS 管理控制台 (`inetmgr.exe`) 中编辑 IIS 设置的原因是，这可能导致同步问题和孤立网站、服务标识密码无法更新以及其他问题。唯一允许在 IIS 管理器中直接进行的编辑是与配置 Kerberos、添加 SSL 证书、设置绑定以及创建重定向网站相关的更改。

在下一章中，我们将进一步讨论对注册表所做的更改，并仔细研究 SQL Server 在这场混乱中扮演的角色，以及一些值得注意的 SQL 良好设置。实际上，接下来的 SQL 章节本可以归入关于关键设置的某一章；但它如此重要，以至于值得单独成章。