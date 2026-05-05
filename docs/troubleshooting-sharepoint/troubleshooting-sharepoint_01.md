# 1. 最低权限 SharePoint 构建



## 为何需要最小权限原则

本章将介绍最小权限的 SharePoint 构建。理解最小权限构建的组成部分至关重要，因为它有助于排查那些原本遵循最小权限原则的构建被修改后可能出现的异常行为。遵循最小权限原则的 SharePoint 构建符合微软的最佳实践建议，因此能够提供更佳的性能。

在阅读第 1 章（以及全书）时，你无需拥有 SharePoint 环境即可跟上进度；但如果你有一个服务器场，那绝对会锦上添花，并且你能从每个章节及章节练习中获得更多收获。如果你没有服务器场，也不知道如何搭建，建议购买我的另一本书《搭建 SharePoint 2016 家庭实验室：模拟真实 SharePoint 测试环境的操作指南》（Apress, 2016）。这本书的节奏比你现在手中的这本稍慢一些。话不多说，让我们开始吧。

### 预防胜于治疗

了解服务器场是否遵循最小权限原则，往往是解决 SharePoint 各种问题的一半关键。当使用管理账户安装 SharePoint 时，一个常见的错误是为所有服务使用同一个账户。这种情况通常发生在：用于安装或设置 SharePoint 的账户，同时也被用来访问或连接存储在 SQL Server 上的数据库。用于访问 SQL 数据库的账户被称为**场账户**，该账户不应是本地管理员。

注意

场账户成为本地管理员的唯一情况是在用户配置文件服务的设置和配置过程中。

将安装账户用作场账户是一个非常容易犯的错误。安装后的配置向导（psconfiggui.exe）会提示输入**场账户**。这正是“预防胜于治疗”的体现，因为尽管有博客和 TechNet 论坛帖子建议事后修改此账户的方法，但始终更干净、也更符合你利益的做法是——在安装 SharePoint 之前——规划一个与安装账户不同的场账户。

一旦错误地将安装账户指定为场账户，并且数据库已创建，那么木已成舟。纠正此问题的最佳方法是重新进行全新构建。有几种方法可以判断你正在处理的服务器场是否权限过高。方法一是使用 Windows 操作系统的服务控制台。

例如，如果你打开服务控制台（services.msc），发现所有 SharePoint 服务都在一个看起来像场账户（例如，类似 2013Farm 这样的账户）下运行，那么几乎可以肯定你面对的不是一个遵循最小权限原则的服务器场。图 1-1 展示了一个以权限过高方式安装的服务器场。

![A449972_1_En_1_Fig1_HTML.jpg](img/A449972_1_En_1_Fig1_HTML.jpg)

图 1-1. 场账户被用作所有服务的标识

场账户应该运行的、与 SharePoint 相关的唯一 Windows 操作系统服务是 SharePoint 计时器服务（SPTimerV4）。场账户不应被用来运行 SharePoint 管理服务（SPAdminV4），因为该服务会执行需要在服务器上拥有本地管理员权限的自动化更改。

场账户绝不应被用来运行搜索服务，因为这比将搜索服务管理账户用作爬网账户更糟糕。在这两种情况下，SharePoint 搜索结果都会包含未发布的版本，并在搜索查询中向那些本应等到发布后才能阅读这些版本的用户显示。这就是为什么我们始终使用搜索服务账户来运行 SharePoint 搜索主机控制器服务（SPSearchHostController）和 SharePoint 服务器搜索 15 服务（OSearch15）。然后，会使用一个单独的 SharePoint 服务账户作为默认内容账户，也就是通常所说的爬网账户或爬虫账户。

如果你从未构建过遵循最小权限原则的 SharePoint 环境，你现在可能开始意识到，这并非仅仅插入二进制文件、运行配置向导直至完成，以及可能再运行服务器场配置向导，并且全程使用同一个登录账户那么简单。正如我之前提到的，这是一种常见情况，并且可以通过使用 PowerShell 脚本重建服务器场来轻松纠正，从而提供最小权限访问。

那么，如果你发现大多数服务都列在同一个账户下，该怎么办？你可以通过运行以下 PowerShell 命令来确认这一点：

```
(Get-SPFarm).DefaultServiceAccount.Name
```

这一行命令会返回场账户。如果两者匹配，那么就需要由你来决定如何着手让服务器场遵循最小权限原则。

图 1-2 显示了运行该 PowerShell 命令的结果。



![A449972_1_En_1_Fig2_HTML.jpg](img/A449972_1_En_1_Fig2_HTML.jpg)

图 1-2.

defaultServiceAccount 是场帐户

您可能正在处理一个部署了许多解决方案的场。这些解决方案可能不喜欢生活在一个无法以某种“过度特权”形式运行的环境中。在完全放弃看似过度特权的构建之前，您应该深入挖掘一下，打开 IIS 管理器 (inetmgr.exe)。打开 Internet 信息服务 (IIS) 管理器后，应用程序池帐户所使用的标识将再次表明环境是某种程度上遵循了最小权限原则，还是可能在某种程度上过度特权。换句话说，Windows 操作系统服务控制台和 PowerShell 单行命令并非是从最小权限角度判断场是否过于糟糕的终极决策者。

如果您打开 IIS 管理器并看到类似于图 1-3 的内容，则说明曾尝试对该场实施最小权限原则，并且它可能还有救。您或许能够使用管理中心和/或 PowerShell 调整各种服务标识，并且完全没问题。

![A449972_1_En_1_Fig3_HTML.jpg](img/A449972_1_En_1_Fig3_HTML.jpg)

图 1-3.

IIS 管理器显示出最小权限的迹象

我说“或许”，是因为如果用于安装 SharePoint 的帐户与场帐户相同，根据我的经验，最好重建此类场。如果您确定情况并非如此，那么在做决定之前，您应该继续检查其余的最小权限设置。如果您不确定，还有另一个故障排除步骤可能产生预期的结果；这些步骤旨在确定导致场表现出某种过度特权形式的原因。希望这不是因为错误地将安装帐户同时用作安装帐户和场帐户。

用于运行配置向导的帐户是 SQL 中管理中心数据库和配置数据库的所有者。此帐户不应是场帐户。场帐户是应该运行 SharePoint 定时服务的帐户，也是在 IIS 管理器中查看应用程序池时，管理中心网站正在使用的标识。我知道我已经说过几次了，但将这一点深深植入您的 SharePoint 最小权限知识根基中非常重要。

图 1-4 和图 1-5 显示，创建场的管理中心和配置数据库时使用的帐户并非 2013Farm。

![A449972_1_En_1_Fig5_HTML.jpg](img/A449972_1_En_1_Fig5_HTML.jpg)

图 1-5.

配置数据库由用于安装或设置 SharePoint 的帐户所有

![A449972_1_En_1_Fig4_HTML.jpg](img/A449972_1_En_1_Fig4_HTML.jpg)

图 1-4.

管理中心内容数据库由安装程序所有，所有数据库也是如此

这意味着，在图 1-3 中运行管理中心网站的场帐户并未被用作安装帐户。

从查看图 1-1 中用于运行 SharePoint 服务的帐户来看，要使该场达到最小权限状态，还有更多工作要做；而且我们仍未决定该场是否需要重建，因为我们尚未检查 SQL 数据库登录名、SQL 设置、注册表权限或任何文件系统权限。不过，有一点是确定的：我们已经确定该场并非使用场帐户安装的。安装或设置帐户被使用了，并且到目前为止，我们知道各种 Windows SharePoint 服务正在以过度特权的方式运行。

IIS 中各种应用程序池使用的标识看起来是合法的。也就是说，它们看起来遵循了最小权限原则。我们注意到，托管大多数 SharePoint 服务应用程序的应用程序池，与为托管主机命名网站集的 Web 应用程序提供内容的应用程序池，运行在不同的帐户下。这是因为安装该场的方法使用了 PowerShell 来创建托管 SharePoint 服务应用程序的应用程序池。在本章稍后部分，我们将更深入地研究 IIS 管理器、用于运行各种应用程序池的标识，以及 SharePoint 从 IIS 内部访问的一些不同文件位置。

### 本地组成员身份

唯一应该是场中任何服务器上本地管理员组成员的 IT 服务帐户根本不是 SharePoint 服务帐户；它是 SharePoint 安装或设置帐户。它通常被视为服务帐户，因为它用于在 SharePoint 中执行管理功能，例如安装场和执行初始配置。需要此安装帐户才能以最小权限方式设置场。

之前，我提到场帐户需要本地管理员成员身份来配置用户配置文件服务，并且我忘了提到，在配置用户配置文件服务应用程序并且用户配置文件同步服务正在同步之后，应该从场中所有服务器上的本地管理员组中移除场帐户。将安装帐户保留在本地管理员组中以进行管理登录、设置新的服务应用程序以及执行其他管理职责是可以的。

说到本地组，SharePoint 在安装期间创建了三个本地组，并且场帐户被添加到所有这三个组中。当向顾问提供对您的场的类似场帐户的访问权限时，请记住，顾问的帐户不会也不应该被添加到 `WSS_RESTRICTED_WPG_V4` 本地组，因为该组应仅包含场帐户。如果您正在检查一个场的最小权限情况，并且注意到除了场帐户之外的其他帐户也拥有 `WSS_RESTRICTED_WPG_V4` 本地组的成员身份，那么该场中很可能存在某些过度特权的代码在运行。如果代码编写得当，则不应需要修改此组。

创建 SharePoint 场时，在配置向导 (psconfiggui.exe) 中作为场帐户输入的帐户会自动添加到以下每个组中：

*   `WSS_ADMIN_WPG`
*   `WSS_RESTRICTED_WPG_V4`
*   `WSS_WPG`

这种自动的组填充实际上发生在安装期间；然后每次通过配置向导或命令行 psconfig.exe 或 PowerShell 将服务器加入场时都会发生。安装用户帐户会自动添加到

*   `WSS_ADMIN_WPG`
*   `IIS_WPG`

它在 SQL Server 中也拥有提升的权限，场帐户也是如此，但略有不同，我稍后会讨论。如果您曾经注意到这些组中的帐户存在差异，实际上只有三种可能的方式会发生这种情况。第一种是服务器中存在小精灵（指不明原因的错误）。第二种是有人手动修改了成员身份。最后，第三种是通过代码或解决方案部署。我喜欢第一种方式，因为它是最常见的解释。



### 询问域控制器

如果你遇到一个服务器场中三个 Windows SharePoint Services 工作进程组之间存在差异的情况，就应该开始提出疑问了。如果你发现某个用户不属于该组，就应该询问该用户是何时被添加的。你可以打开域控制器，查看安全日志中事件 ID 47——即某个成员被添加到一个已启用安全性的本地组。你可以通过事件查看器（`eventvwr.msc`）手动完成此操作，也可以使用我的一位好友 J. T. Shoupe 先生介绍的一个非常强大的 PowerShell 脚本。他是全球排名第一的托管云公司 Rackspace 的一名 SharePoint 工程师同事。

```
$spservers=Get-SPServer | where {$_.Role -ne "Invalid"}
foreach($spserver in $spservers)
{
$filename=$spserver.name
write-host ------------------------- $filename -------------------------
get-winevent -FilterHashtable @{Logname='System';ID=5138} -MaxEvents 3 | select TimeCreated, ID, Message
}
```

在这个例子中，J. T. 正在查找 IIS Web 服务器无法与 Windows 进程激活服务 (WAS) 通信的实例。由于应用程序池依赖 WAS 才能正常运行，如果你看到大量 5138 事件 ID，可能需要按计划重启应用程序池。我在这里真正想表达的是，脚本中读取 `ID=5138` 的部分可以轻松改为 4732，而读取 `Logname='System'` 的部分可以替换为 `Logname='Security'`，如果你想在安全日志中搜索事件 ID 4732 的话。你还可以通过将 `–MaxEvents 3` 改为 `–MaxEvents 4` 或更大的数字，来查找超过三个事件。

使用这个 PowerShell 的方法是，打开 SharePoint 管理 Shell，在根据你的日志名称、ID 和最大事件数进行调整后，将其粘贴进去。如果你现在不完全理解所有 PowerShell 代码，不用担心；在接下来的章节中，我们将进一步深入探讨 PowerShell，并了解它如何具备一些非常强大的故障排除能力。让我们继续讨论这个查询中“谁”的部分。

域控制器日志能回答的另一个问题是本地安全组何时被更改，搜索事件 ID 4735。它甚至可能告诉你谁做了更改。更改很可能是由服务帐户完成的，这便将“谁干的”范围缩小到那些曾经或现在拥有密码访问权限的人。希望这个名单过去或现在都很小。

解决方案的编写方式可能会修改本地组的成员身份。你可以使用已部署解决方案的列表，在域控制器中找到一个良好的搜索起点，以确定在解决方案部署的同时或前后，是否有任何组成员身份被更改。要获取这样的列表，可以手动点击每个已部署的解决方案，查看其上次部署时间，或者使用以下 PowerShell：

```
Get-SPsolution | sort lastoperationendtime | ft name, lastoperationendtime
```

这里特意将 `sort-object` cmdlet 保留为默认的升序排列，这样最近部署的解决方案会出现在生成列表的底部。这为你提供了解决方案部署的时间线。然后，你可以使用 J. T. 的脚本来确定在相同时间段内是否有任何本地组成员身份发生更改。

最好将服务器场中的所有解决方案都记录下来，包括它们的功能以及对文件系统、注册表、IIS 等所做的更改。大多数治理文档都规定，每个解决方案都应被详尽记录，以防范“被公交车撞”理论（即关键人员突然无法工作的情况）。当然，我并不希望任何开发者被公交车撞到、撞飞或倒车撞到，因为那可不是好事。同样，“不是好事”的是，一个未经记录的解决方案对安全组、服务标识和/或应用程序池标识进行了不必要的更改。

### 服务器场帐户与安装帐户的数据库权限

在 SQL Server 中，有一个名为 `sysadmin` 或 `SA` 的登录名，它在很大程度上是 SQL 的“上帝”。此外，还有一些帐户拥有 `sysadmin` 固定服务器角色（不要与 SQL 登录名 SA 混淆）。最后，还有一些帐户同时拥有 `db_creator` 和 `securityadmin` 角色。当一个帐户同时拥有 `db_creator` 和 `securityadmin` 时，它实际上等同于拥有公共登录名和 `sysadmin` 权限。用于连接数据库的服务器场帐户在初始服务器场配置期间被授予 `db_creator` 和 `securityadmin` 角色；为了使服务器场正常运行，这些固定服务器角色应在服务器场创建后保留。服务器场帐户不是 SQL Server 上本地管理员组的成员。

安装帐户是服务器场中每个应用程序服务器、Web 前端服务器、分布式缓存服务器、搜索服务器和 SQL Server 上本地管理员组的成员。安装帐户还拥有 `db_creator` 和 `securityadmin` 固定服务器角色。这两个帐户都拥有服务器场配置数据库和服务器场管理中心内容数据库的 `db_owner` 权限。安装或设置帐户需要能够登录到运行 SQL Server 的计算机，以便安装配置向导或 PowerShell cmdlet 能够成功执行。

服务器场创建后，服务器场帐户拥有每个 SharePoint 数据库的 `db_owner` 权限。对于 SharePoint 2013，需要对 Performance Point 数据库进行手动更改，即必须手动添加 `db_owner`。

服务器场帐户和安装帐户之间的最后一个区别是，服务器场帐户在配置数据库和管理中心内容数据库中拥有 `WSS_CONTENT_APPLICATION_POOLS` 角色的成员身份。该角色的成员身份使服务器场帐户能够提升对一部分存储过程的权限。



### WSS_Admin_WPG 本地组成员的文件系统权限

本节讨论 WSS_Admin_WPG 本地组拥有完全控制权的几个文件系统路径。奇怪的是，该组没有完全控制权、只能修改的一个文件系统路径，是那个臭名昭著的配置单元根文件夹，它位于 `%COMMONPROGRAMFILES%Microsoft Shared\Web Server Extensions\15`，其中 `%COMMONPROGRAMFILES% = c:\program files\common files`。这是 SharePoint 2013 核心文件的目录。在 SharePoint 2010 中，路径是 `%COMMONPROGRAMFILES%Microsoft Shared\Web Server Extensions\14`。

如果此文件夹的访问控制列表 (ACL) 以任何方式被修改，各种问题就会开始出现；例如，解决方案部署无法正常运行，或者功能激活失败或无法正确激活。图 1-6 显示了配置单元根目录下的内容。我一直觉得非常奇怪的是，当 WSS_Admin_WPG 的成员对大量其他 Windows 系统文件夹拥有完全控制权，却只对配置单元的少数子文件夹拥有完全控制权时，他们只能在此文件夹级别进行修改。继续阅读时，请特别注意哪些文件夹从 15 配置单元继承了其权限，这样，如果你需要确定是否对文件系统权限进行了手动更改，就会有一个很好的起点。

![A449972_1_En_1_Fig6_HTML.jpg](img/A449972_1_En_1_Fig6_HTML.jpg)

图 1-6.

15 配置单元文件夹

直接从配置单元下方继承权限、并且只允许场帐户修改这些目录及其所有子文件夹和文件的目录如下：`BIN`、`client`、`HCCab`、`Help`、`ISAPI`、`Policy`、`Resources`、`Template`、`UserCode`、`WebClients` 和 `WebServices`。

在直接从配置单元根目录继承权限的文件夹中，`BIN` 文件夹是访问最频繁的文件夹之一，因为它包含 `OWSTIMER`、`PSCONFIG`、`SPMETAL`、`WSStracing` 和 `WSSAdmin` 文件。此文件夹中还有许多其他负责支持 SharePoint 的 `.dll` 和 `.exe` 文件。每台服务器上的本地服务对此目录具有读取/执行权限。如果此目录被修改，SharePoint 的部分功能将开始失效；如果被删除，SharePoint 将崩溃。

本地服务还对包含文档转换服务的注册表项具有读取权限。

`Client` 文件夹包含支持 Microsoft Online 的文件；而 `HCCab` 文件夹包含 `.cab` 文件，这些文件以某种方式分解，以表示系统中安装的各种语言；它们也用于帮助系统。说到帮助系统，`Help` 文件夹包含一个为 SharePoint 帮助系统提供服务的已编译 HTML 文件。

查看 IIS 时，你会注意到某些文件夹有快捷方式图标，而其他文件夹则没有。带有快捷方式图标的文件夹是映射到全局程序集缓存 (GAC) 内各个位置的虚拟文件夹。GAC 是一个术语，用于描述文件系统上保存关键 SharePoint 文件的区域。`ISAPI` 文件夹是此 GAC 的一部分，其中包含许多称为 Web 服务发现页面 (`.aspx`) 文件的 Web 服务 (`.asmx`) 文件。`ISAPI` 文件夹也是动态链接库 (`.dll`) 文件的所在地，这些文件支持通过 Web 服务处理的 SharePoint 操作。`ISAPI` 文件夹在 IIS 中有一个快捷方式图标，因为它是一个虚拟映射文件夹；也就是说，它的文件并不位于默认的 `%SystemDrive%\inetpub\wwwroot\wss\VirtualDirectories` 位置；而是位于 `C:\Program Files\Common Files\Microsoft Shared\Web Server Extensions\15\isapi`，并在 IIS 中映射到名为 `_vti_bin` 的虚拟文件夹。

`Policy` 文件夹也从根目录继承权限，它包含重定向程序集的文件。不同版本的 SharePoint 支持不同级别的重定向；例如，SharePoint 2013 支持重定向 SharePoint 2010 和 2007 程序集。

`Resources` 文件夹包含用于本地化 SharePoint 的 `.resx` 文件。换句话说，这些文件用于表示不同的语言。SharePoint 的默认安装包含一组没有语言标识符的基础文件，然后，在大多数情况下，会有一个带有语言标识符的对应文件。例如，包含 Web 部件描述的 `core.resx` 文件，伴随着 `core.en-US.resx` 文件。我说“在大多数情况下”，是因为有些文件没有与语言无关的文件。当你添加语言包时，这些资源文件会被复制。SharePoint 的默认安装是英文版。永远不要手动修改这些文件，这是一个非常好的建议。大多数 IIS 设置和在 Windows 服务控制台中所做的更改也是如此。我们需要尽可能让 SharePoint 来处理这些更改。有时，我们需要自己动手，但希望这种情况不会经常发生。

`TEMPLATE` 文件夹是你会发现大多数开发工作发生的地方。我敢打赌，这个文件夹及其子文件夹 `FEATURES` 和 `IMAGES` 是开发人员最常针对的三个文件夹。`TEMPLATE` 文件夹内部包含支持对场进行自定义的文件夹。`TEMPLATE` 文件夹还包含大量文件夹，其中包含开箱即用的 SharePoint 功能和 SharePoint 网站的核心文件。对此文件夹 ACL 的修改会导致 SharePoint 内部出现异常行为。`ADMIN` 子文件夹包含管理中心网站的主页面和模板，以及搜索、安全存储服务、业务连接服务和内容部署的其他核心功能。`LAYOUTS` 子文件夹包含大量用于 SharePoint 网站内各种管理操作的文件。每当你导航到网站设置或网站内容时，你都已经访问了 `LAYOUTS` 子文件夹内的文件。在 IIS 中公开的虚拟目录名为 `_layouts`。

`TEMPLATE` 文件夹也是 `CONTROLTEMPLATES` 子文件夹的所在地，该子文件夹包含用于列表项表单的文件。这些模板控制列表项表单的布局。按照同样的思路，`TEMPLATE` 文件夹下有一个名为 `DocumentTemplates` 的子文件夹，其中包含一个名为 `wkpstd.aspx` 的文件。`wkpstd.aspx` 文件用于创建文档库；因此，如果你在创建文档库时遇到问题，请检查 `DocumentTemplates` 文件夹的 ACL 是否未被更改，并且 `wkpstd.aspx` 的日期是否不是最近的。此文件上的近期日期可能表明进行了不应进行的修改。

当你以网站模板的形式创建网站副本时，会使用 `SiteTemplates` 文件夹。它包含用于为博客、团队网站、Wiki 网站、会议工作区、租户管理和管理中心创建网站模板过程中使用的基础文件。表 1-1 总结了 SharePoint 本地版和 SharePoint Online 不同版本中可用的网站模板。

表 1-1.

可用的网站模板



| 类别 | 网站类型 | 网站集 | 网站 | 适用于小型企业的 Office 365 | 适用于中型或大型企业的 Office 365 | SharePoint Server Foundation 2013 | SharePoint Server 2013 或 SharePoint Server 2016 | SharePoint Online |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 协作 | 团队 | 是 | 是 | 是 | 是 | 是 | 是 | 是 |
| 协作 | 博客 | 是 | 是 | 是 | 是 | 是 | 是 | 是 |
| 协作 | 项目 | 是 | 是 | 是 | 是 | 否 | 是 | 是 |
| 协作 | 社区 | 是 | 是 | 否 | 是 | 否 | 是 | 是 |
| 企业 | 文档中心 | 是 | 是 | 否 | 是 | 否 | 是 | 是 |
| 企业 | 记录中心 | 是 | 是 | 否 | 是 | 否 | 是 | 是 |

TEMPLATE 文件夹的 IMAGES 子文件夹包含服务器上所有 SharePoint Web 应用程序共享的共享文件。这些文件是图像文件，可通过 `_layouts/images` 虚拟目录访问。TEMPLATE 文件夹中有一个名为 SQL 的子文件夹，其中包含 SQL Server 的存储过程。TEMPLATE 文件夹下还有一个名为 THEMES 的子文件夹，提供 SharePoint 主题中使用的文件。在排查与这些相关的任何问题时，了解这一点非常重要。

WorkflowActivities 子文件夹仅包含一个 `.dll` 文件；因此，如果出现工作流问题，您可以通过检查该子文件夹中是否存在名为 `Microsoft.SharePoint.WorkflowServices.Activities.dll` 的文件来轻松排除文件系统问题，该文件在您服务器场中的所有服务器上具有相同的日期。

XML 子文件夹包含 XML 文件，这些文件为用于呈现某些 SharePoint 字段和架构定义的文件提供支持，通过映射 SharePoint 中不同操作所使用的 JavaScript 文件来帮助改善外观和体验。此文件夹会通过 SP、CU 和/或平台新增功能（例如，Project Web App (PWA) 和 SQL Server Reporting Services (SSRS) 集成会向此文件夹添加更多 XML 文件）获得增强，并增加字段类型和定义。

这绝不足以体现我刚才提到的文件所蕴含的强大力量。所有目录（ADMISAPI、CONFIG 和 Logs 目录除外）都继承权限是有原因的。原因之一是，这使得代码难以执行任何会更改 ACL 的操作，这是有意为之，因为对 SharePoint 配置单元中 ACL 的更改可能会产生破坏性影响。

配置单元根目录下的 UserCode 文件夹继承其权限，仅授予服务器场帐户修改权限，因为它包含用于支持沙盒解决方案的文件。WebClients 文件夹包含众多子文件夹，这些子文件夹包含 SharePoint 中各种服务应用程序和服务的客户端设置 `.config` 文件。如果其中一个文件与另一个不同，则可能导致服务应用程序的行为不一致。负载平衡服务器场中的某台服务器可能进行了修改。WebServices 文件夹在名为 root 的子文件夹中包含应用程序根目录的 `web.config` 文件。它包含许多关键服务应用程序的 `web.config` 文件。在接下来的练习中，您将看到 WebServices 文件夹存放着安全存储服务、拓扑服务、PowerPoint 转换、BCS、订阅设置和安全令牌的 `web.config` 文件。

现在我们已经介绍了从配置单元继承权限的目录，接下来讨论一个不从配置单元继承权限的目录：ADMISAPI 目录。此目录包含与中央管理站点的 SOAP 服务相关的文件。WSS_ADMIN_WPG 组的成员对此文件夹、其子文件夹和文件拥有完全控制权。如果您的服务器场出现远程网站创建问题，或者遇到奇怪的行为（例如，有时工作有时不工作），请查看目录的访问控制列表并查找任何更改。稍后，在其中一个练习中，您会注意到此文件夹在 IIS 中被映射到 IIS 中的 `_vti_adm` 虚拟文件夹。文件系统文件夹的默认权限如图 1-7 所示。请注意，有些权限是继承的，有些是显式授予的。

![A449972_1_En_1_Fig7_HTML.jpg](img/A449972_1_En_1_Fig7_HTML.jpg)

图 1-7.
ADMISAPI 默认权限

CONFIG 目录也会影响 IIS 以及 Web 应用程序的行为（就预配而言）。CONFIG 文件夹包含许多不同的 SharePoint 操作所需的文件，包括升级映射操作（其中对象从 SharePoint 的一个版本映射到下一个版本——从 2010 到 2013 以及从 2013 到 2016）。如果图 1-8 中所示的 ACL 被更改，则会出现 Web 应用程序预配问题。如果此目录的内容被修改，情况也是如此。

![A449972_1_En_1_Fig8_HTML.jpg](img/A449972_1_En_1_Fig8_HTML.jpg)

图 1-8.
CONFIG 目录默认权限

正如您将在本章末尾的练习中注意到的，本地管理员组的成员身份会极大地改变一个帐户或在该帐户下运行的服务的权限数量。这就是为什么在 SharePoint 2010 或 2013 中配置用户配置文件服务后，服务器场帐户会从本地管理员组中移除的原因；由于 FIM（Forefront Identity Manager）服务的更改，在 SharePoint 2016 中甚至不需要将其加入本地管理员组。


### 日志文件路径

SharePoint 统一日志系统的默认目录位于 `%COMMONPROGRAMFILES%\Microsoft Shared\Web Server Extensions\15\LOGS`，或者换句话说，即 `C:\Program Files\Common Files\microsoft shared\Web Server Extensions\15\LOGS`。如果使用 SharePoint 2010，只需将 15 改为 14；如果使用 SharePoint 2007，则改为 12。看起来微软似乎不喜欢数字 13，或者也许是 SharePoint 团队不喜欢，因为他们在从 SharePoint 2007 的目录结构过渡到 SharePoint 2010 时直接跳过了它。

最佳实践是尽可能将日志记录和写入操作移出操作系统驱动器。此日志目录在构建完成后可以重新定位；而某些 SharePoint 目录一旦服务器场启动并上线后便无法重新定位。只有在安装过程中，您才能通过选择更改驱动器位置来移动位于 `%ProgramFiles%\Microsoft Office Servers\15.0` 的父目录。图 1-9 展示了 SharePoint 2010 的安装过程。您只需将 C:\ 驱动器更改为 D:\ 或 E:\ 驱动器。这是一次性操作，如果您选择此选项，则所有后续服务器都需要具备所需的 D:\ 或 E:\ 驱动器。如果您移动了一个，不妨也移动另一个：移动搜索索引位置，并以防将来决定扩展搜索拓扑。

![A449972_1_En_1_Fig9_HTML.jpg](img/A449972_1_En_1_Fig9_HTML.jpg)

图 1-9.

默认文件路径的一次性移动选项

我不想将位于 `%ProgramFiles%\Microsoft Office Servers\15.0` 或 `%ProgramFiles%\Microsoft Office Servers\15.0\Logs` 下的文件与 ULS 日志的位置混淆。正如我之前所说，ULS 日志记录的默认位置位于 Hive\Logs 文件夹下。由于它默认位于操作系统驱动器上，因此最佳实践是将 ULS 日志记录移动到 D:\ 或 E:\。这可以通过 PowerShell 完成，我们将在后续章节的练习中看到具体操作。

`%ProgramFiles%\Microsoft Office Servers\15.0\Logs` 是运行时诊断日志的生成位置（而非存储位置）。如果您在日志记录方面遇到问题，请检查 ACL 是否未被修改，并且 `WSS_ADMIN_WPG` 本地组是否已明确授予对此文件夹及其子文件夹和文件的完全控制权。不要混淆，对于 ULS 日志写入的任何位置，其权限要求也是如此；也就是说，`WSS_ADMIN_WPG` 对该位置也拥有完全控制权。

`%ProgramFiles%\Microsoft Office Servers\15.0` 下的文件和文件夹包含一个名为 `WebServices` 的目录。如果您在搜索或 Excel 等服务方面遇到问题，应检查此目录是否存在任何“恶作剧”——呃，修改。`Data` 目录（位于 `%ProgramFiles%\Microsoft Office Servers\15.0\Data`）是所有搜索功能的根目录，因此如果您遇到搜索问题，请确保此文件夹的 ACL 未被修改。

`WSS_ADMIN_WPG` 组对 SharePoint 中 IIS 网站的默认位置拥有完全控制权。该位置位于 `C:\Inetpub\wwwroot\wss`。如果您在枚举或更改网站和子网站的管理功能方面遇到问题，请确保此目录未被更改。说到网站解析位置，`WSS_ADMIN_WPG` 本地组对 Windows 操作系统的 `HOSTS` 文件位置具有读/写能力。自系统诞生以来，此位置一直位于 `%windir%\System32\drivers\etc\HOSTS`。

最后，`WSS_ADMIN_WPG` 可以访问并完全控制 SharePoint 缓存，包括缓存配置，后者是 `%AllUsersProfile%\ Microsoft\SharePoint` 的一个子文件夹。正在使用的配置文件夹是 `%AllUsersProfile%\ Microsoft\SharePoint\config` 下一个以 GUID 命名的文件夹；此处可能出现不一致，从而导致计时器作业失败。清除此缓存位置也可能解决 `psconfig.exe` 和 `psconfiggui.exe` 在收到错误时的问题。

### 注册表权限

`WSS_ADMIN_WPG` 本地组提供对注册表中执行和存储关键设置的多个位置的提升访问权限。这些设置不得更改，否则将出现问题。

如果您在文档转换方面遇到问题，请检查 `WSS_ADMIN_WPG` 组是否仅对以下位置具有读取和写入权限：

*   `HKEY_LOCAL_MACHINE\Software\Microsoft\Office Server\15.0\LoadBalancerSettings`
*   `HKEY_LOCAL_MACHINE\Software\Microsoft\Office Server\15.0\LauncherSettings`

本地系统必须对 `LauncherSettings` 具有读取权限，文档转换才能正常工作。本地 SYSTEM 还对以下注册表位置拥有完全控制权，以便计算机加入服务器场：

```
HKEY_LOCAL_MACHINE\Software\Microsoft\Shared Tools\Web Server Extensions\15.0\Secure
```

如果您在预配服务时遇到问题，请检查此密钥是否未被更改，并确保 LOCAL SYSTEM 和 `WSS_RESTRICETED_WPG` 具有完全控制权：

```
HKEY_LOCAL_MACHINE\Software\Microsoft\Shared Tools\Web Server Extensions\15.0\Secure\FarmAdmin
```

如果您在将服务器加入服务器场或执行常规 SharePoint 功能时遇到问题，请检查 `WSS_ADMIN_WPG` 组是否对以下位置具有完全控制权：

*   `HKEY_LOCAL_MACHINE\Software\Microsoft\Shared Tools\Web Server Extensions\15.0\Secure`
*   `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Office Server\15.0`

如果您在搜索方面遇到问题，请检查 `WSS_ADMIN_WPG` 组是否对这些位置具有完全控制权：

*   `HKEY_LOCAL_MACHINE\Software\Microsoft\Office Server\15.0\Search`
*   `HKEY_LOCAL_MACHINE\Software\Microsoft\Shared Tools\Web Server Extensions\15.0\Search`

如果 SharePoint 行为异常，请检查 `WSS_ADMIN_WPG` 是否对此位置具有读取权限：

```
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Office Server
```

如果您在打开管理中心时遇到问题，或者您的服务器场帐户出现异常的日志记录行为，请检查所有服务器上此位置的一致性：

```
HKEY_LOCAL_MACHINE\Software\Microsoft\Shared Tools\Web Server Extensions\15.0\WSS
```



### 应用程序池账户

通过 GUI 或 PowerShell 创建应用程序池时，SharePoint 会自动将 IIS 中的应用程序池账户添加到 WSS_WPG 本地组。WSS_WPG 组对以下目录拥有**读取和执行**权限：

*   `C:\Inetpub\wwwroot\wss`
*   `%ProgramFiles%\Microsoft Office Servers\15.0`

该组成员能够修改 web.config 文件的内容，并对不涉及权限的网站进行更改；成员还可以访问位于配置单元之外的服务器端 SharePoint 二进制文件。

应用程序池账户对以下位置拥有**读取**权限：

```
%AllUsersProfile%\ Microsoft\SharePoint
```

以下位置赋予应用程序池与配置缓存中的文件以及该目录下的其他文件进行交互的能力：

```
%ProgramFiles%\Microsoft Office Servers\15.0\WebServices
```

如果你遇到搜索或 Excel 等服务的问题，检查 WebServices 目录以确保 WSS_WPG 组拥有读取权限非常重要。

应用程序池账户对以下配置单元位置（包括所有子文件夹和文件）拥有**读取**权限：

*   `%COMMONPROGRAMFILES%\Microsoft Shared\Web Server Extensions\15\ADMISAPI`
*   `%COMMONPROGRAMFILES%\Microsoft Shared\Web Server Extensions\15\CONFIG`

如果你遇到了我在 WSS_ADMIN_WPG 部分解释过的那种问题，你需要记住这两个目录，确保 WSS_WPG 组对其拥有读取权限。

最后，WSS_WPG 组对 ULS 日志记录位置拥有**修改**权限。如果日志记录未发生，请确保该组对以下位置（使用默认日志记录位置时）拥有适当的权限：

```
%COMMONPROGRAMFILES%\Microsoft Shared\Web Server Extensions\15\LOGS
```

### WSS_WPG 注册表访问权限

作为 WSS_WPG 组成员的应用程序池账户对以下注册表位置拥有**读取**权限：

*   `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Office Server\15.0`
*   `HKEY_LOCAL_MACHINE\Software\Microsoft\Shared Tools\Web Server Extensions\15.0\Secure`
*   `HKEY_LOCAL_MACHINE\Software\Microsoft\Shared Tools\Web Server Extensions\15.0\WSS`

如果修改了 `15.0\Secure`，你可能会发现将计算机添加到服务器场或运行 SharePoint 变得非常困难。如果修改了 `15.0\WSS`，诊断日志记录可能会失败，并且添加服务器到服务器场、运行配置向导和/或其命令行等效工具时可能会出现问题。

应用程序池账户对以下位置拥有**读取和写入**权限：

*   `HKEY_LOCAL_MACHINE\Software\Microsoft\Office Server\15.0\Diagnostics`
*   `HKEY_LOCAL_MACHINE\Software\Microsoft\Office Server\15.0\LoadBalancerSettings`
*   `HKEY_LOCAL_MACHINE\Software\Microsoft\Office Server\15.0\LauncherSettings`

对于这些位置，情况与 WSS_ADMIN_WPG 组相同，即每个组权限的差异，以及修改或更改可能导致的后果（例如，诊断日志记录问题和/或负载均衡器处理文档转换的问题）。

### IIS 中的应用程序池账户

最低权限的 SharePoint 服务应用程序池账户不是计算机上的本地管理员；它们不需要成为服务器场管理员或拥有 WSS_Admin_WPG 成员资格。如果 SharePoint 服务应用程序池账户需要这些组中的任何一个成员资格，那么代码只有在拥有高于最低权限时才能工作，正如你看到的 WSS_Admin_WPG 组可以对文件系统执行的操作。当创建内容 Web 应用程序来存储网站集时，会使用一个托管账户来运行应用程序池。使用没有加入任何提升权限组的常规域用户账户，可以为内容 Web 应用程序提供最低权限，因为此账户不用于作为服务应用程序运行 Windows 服务；它们仅运行服务于承载网站集、网站、子网站和内容的 Web 应用程序的应用程序池。

说到服务应用程序和 SharePoint，最佳实践是将搜索服务应用程序分离到其自己的应用程序池中，然后在共享托管服务应用程序池下运行其他 SharePoint 服务应用程序。在真正的最低权限服务器场中，安全存储服务应用程序拥有自己的服务应用程序池；它不与其他服务应用程序托管在同一个应用程序池中。共享托管服务应用程序池承载 SharePoint 中的各种服务应用程序，并在一个托管账户下运行，该账户的名称类似于 2013svcapps 或 SP_SA_AP（用于 SharePoint 服务应用程序池账户）。创建服务应用程序时，用于运行该服务应用程序的账户会自动添加到 WSS_WPG 本地组。根据使用它的服务应用程序，该账户在 SQL 中被授予不同的权限。

创建共享托管服务应用程序池时，用于运行它的账户会自动被授予任何现有内容数据库的 `SP_DATA_ACCESS` 角色。它还被授予与服务器场配置数据库和中央管理内容数据库关联的 `WSS_CONTENT_APPLICATION_POOLS` 角色。

对于 SharePoint 2013，承载搜索服务应用程序的 IIS 应用程序池使用一个常规域用户，该用户不是域管理员、本地管理员、WSS_Admin_WPG 或任何提升权限组的成员。在 SharePoint 2013 中创建搜索服务应用程序时，该过程的一部分应在 IIS 中创建一个单独的应用程序池，该池使用一个特殊的搜索服务账户，通常命名为类似 SP_search 的名称。请注意，这不是默认的内容访问账户。默认访问账户也称为爬网账户，通过手动在托管网站的 Web 应用程序上分配完全读取权限，用于访问所有网站中的内容。

Excel Services 无人参与账户是一个常规域用户，它与安全存储服务结合使用，以创建无人参与服务账户，并允许 SharePoint 2013 中的 Excel Services 从需要用户名和密码的数据源联系外部内容。此账户必须是域用户账户，并且不得是本地管理员组的成员。



My Sites 应用程序池帐户是另一个常规域用户帐户，除了是 WSS_ADMIN_WPG 的成员之外，它在本地服务器上没有管理权限。当 My Sites Web 应用程序所使用的服务应用程序被配置时，该帐户会自动添加到 WSS_ADMIN_WPG 和 WSS_WPG 本地组中。My Sites Web 应用程序启用了“允许自助式网站创建”作为其要求之一，没有此功能，My Sites 将无法为每个用户进行配置。该帐户被分配给与服务器场配置数据库和中央管理内容数据库关联的 `WSS_CONTENT_APPLICATION_POOLS` 角色。它获得了对所有内容数据库的 `SP_DATA_ACCESS` 权限。

`WSS_CONTENT_APPLICATION_POOLS` 数据库角色与服务器场的配置数据库和中央管理网站内容数据库相关联。该角色使其成员能够查询和更新网站地图，并对配置数据库的部分内容拥有只读访问权限。

TechNet 指出：“配置数据库上的安全 `WSS_SHELL_ACCESS` 数据库角色取代了将管理帐户添加为配置数据库的 `db_owner` 的需要。”（ [`https://technet.microsoft.com/en-us/library/cc678863.aspx`](https://technet.microsoft.com/en-us/library/cc678863.aspx) ）。

当你使用 `add-spshelladmin` PowerShell cmdlet 添加用户名时，你只是将该用户添加到配置数据库的 `WSS_SHELL_ACCESS` 角色中。J. T. 有一个便捷的单行命令，可以通过以下方式将管理用户添加到所有内容数据库：

```
Get-SPContentDatabase | Add-SPShellAdmin –UserName Domain\UserName -verbose
```

运行此命令后，你在用户参数值中指定的用户将被添加到所有内容数据库的 `WSS_SHELL_ACCESS` 角色中。通过将用户添加到该角色，你授予了他们对该数据库所有存储过程的执行权限，以及对所有数据库表的读写权限。

由于 `SP_DATA_ACCESS` 角色在某种程度上取代了 SharePoint 2013 中的 `db_owner` 角色，因此在升级和新部署期间，应使用该角色来授予对数据库的对象模型级别访问权限。它提供以下权限：

*   授予对所有 SharePoint 存储过程和函数的 EXECUTE 或 SELECT 权限
*   授予对所有 SharePoint 表的 SELECT 权限
*   授予对架构为 dbo 的用户定义类型的 EXECUTE 权限
*   授予对 `AllUserDataJunctions` 表的 INSERT 权限
*   授予对 `Sites` 视图的 UPDATE 权限
*   授予对 `UserData` 视图的 UPDATE 权限
*   授予对 `AllUserData` 表的 UPDATE 权限
*   授予对 `NameValuePair` 表的 INSERT 和 DELETE 权限
*   授予 CREATE TABLE 权限

中央管理的应用程序池与计时器服务在同一个帐户下运行：即服务器场帐户。这就是为什么服务器场帐户不应是本地管理员的原因，因为那样会赋予此网站超出其运行所需的权限。服务器场帐户也用于运行安全令牌服务应用程序池，该池负责与身份验证相关的 Web 服务调用。服务器场帐户还运行拓扑服务应用程序池，该池负责通过 IIS 全面控制哪些内容在何处以及哪些服务器上运行。我们将在第 2 章和第 3 章中对此进行更深入的探讨。

### 使用 PowerShell 重置本地权限和文件

那么，如果你认为服务器场中的某个文件系统、文件夹或注册表设置发生了更改，该怎么办？PowerShell 可以解决这个问题——或者使用安装后配置向导。

如果你认为与 ACL 相关的某些内容发生了更改，可以在服务器场的每台服务器上使用 `Initialize-SPResourceSecurity` 来强制保护本地服务器上的所有文件、文件夹和注册表项的安全性。你也可以运行 `psconfig.exe –cmd secureresources`，这是该 PowerShell cmdlet 的命令行等效项。

不幸的是，这不会处理 WSS_WPG 组成员的数据库权限。

`Install-SPFeature` cmdlet 用于全新安装期间以及加入服务器场之后。它还会扫描系统以查找任何缺失的功能，然后在服务器场中重新安装它们。这对于查找可能因未记录的开发而被错误删除的任何缺失功能非常有效。



### 检查最小权限

在本节中，你将针对运行 SharePoint 的标识执行一些练习。你将查看本地组成员身份、运行 IIS 应用程序池的标识以及它们在 SharePoint 中的更改位置。你将创建一个场管理员帐户，检查 IIS 和文件系统，并恢复文件系统级别的安全性。

在第一个练习中，让我们查看运行 Windows SharePoint Services 的帐户。

Windows SharePoint Services

本练习将查看 Windows SharePoint Services 和 SharePoint 管理中心，以确定在操作系统级别用于运行 Windows SharePoint Services 的帐户。接下来，你将学习如何修改每个服务所使用的帐户，以便 SharePoint 能够感知这些更改。

使用 services.msc 验证标识

1.  通过在运行栏中输入 `services.msc` 并单击“确定”，打开服务管理控制台。
2.  在“名称”列中，向下滚动按字母顺序排序的列表，找到以 `SharePoint*` 开头的服务。查看用于运行 SharePoint 定时器服务的标识。以下屏幕截图显示 SPTimerV4 服务按预期在场帐户下运行。

![A449972_1_En_1_Figa_HTML.jpg](img/A449972_1_En_1_Figa_HTML.jpg)

此屏幕截图是在场安装期间、搜索尚未配置时拍摄的。配置搜索后，用于运行 SharePoint Search Host Controller 和 SharePoint Server Search 15 的帐户更改为 2013SearchSvc，如下面的屏幕截图所示。

![A449972_1_En_1_Figb_HTML.jpg](img/A449972_1_En_1_Figb_HTML.jpg)

注意 在完全创建最小权限场之后，SharePoint 用户代码主机将在最小权限帐户下运行；其他服务（例如搜索服务）也是如此。

使用 PowerShell 验证标识

1.  通过右键单击 Windows 徽标并单击“命令提示符(管理员)”，以管理员身份打开命令行。
2.  打开命令行后，输入 `PowerShell`，然后按 Enter。
3.  提示符返回后，输入以下代码（也显示在下面的屏幕截图中），然后按 Enter。

![A449972_1_En_1_Figc_HTML.jpg](img/A449972_1_En_1_Figc_HTML.jpg)

```
gwmi win32_Service -filter "name='sptimerv4'" | ft name, startname
```

你可以看到 SharePoint 定时器服务被设置为使用名为 2013Farm 的帐户启动。

在管理中心验证场帐户标识

1.  打开管理中心，单击“安全性”。然后，在“常规安全性”下，单击“配置服务帐户”。
2.  单击下拉菜单并选择场帐户。你应该会看到与在 Windows 操作系统级别服务控制台 (`services.msc`) 中看到的相同帐户。

如果你遇到此帐户与 Windows 中的帐户不匹配的情况，最好的办法是尽可能重建场。如果无法重建，那么你需要在 Windows SharePoint Services 使用的任何帐户中进行更改，并在场中的每台服务器上执行 IIS 重置以跟进任何更改。你应该避免直接在 Windows 操作系统控制台或 IIS 管理控制台中更改；由于 SharePoint 无法感知此更改，这很可能会导致问题。

在下一个练习中，你将学习如何从命令行调用本地组管理控制台并检查组组成员身份，以及使用 `net` 命令快速验证组成员身份的方法。

本地组成员身份

打开本地组管理控制台

在本练习中，你将以管理员身份打开本地用户和组管理控制台来查看组成员身份。

1.  打开管理命令行。输入 `Lusrmgr.msc` 并按 Enter。本地用户和组管理控制台将打开。
2.  单击“组”，然后打开“Administrators”组。记下你在此组中看到的成员，思考我之前讨论的内容。请注意，场帐户（希望）不是 Administrators 组的成员。
3.  打开组列表最底部的 `WSS_WPG` 组。请注意，在 IIS 中运行服务和内容应用程序池的各种服务帐户都是此组的成员，以及 `NT Authority\LOCAL SERVICE`、`NT Authority\NETWORK SERVICE` 和 `NT AUTHORITY\SYSTEM`，如下面的屏幕截图所示。

![A449972_1_En_1_Figd_HTML.jpg](img/A449972_1_En_1_Figd_HTML.jpg)

4.  打开 `WSS_ADMIN_WPG` 组。你应该会看到安装帐户、场帐户和 `BUILTIN\Administrators` 作为此组的成员，如下面的屏幕截图所示。

![A449972_1_En_1_Fige_HTML.jpg](img/A449972_1_En_1_Fige_HTML.jpg)

5.  打开 `WSS_Restricted_WPG_V4` 组。请注意，场帐户是唯一允许成为此组成员的标识。注意 `WSS_Restricted_WPG_V4` 组绝不应允许场帐户以外的任何标识，否则肯定会过度提升场的权限。
6.  打开 `IIS_IUSRS` 组，如下面的屏幕截图所示，并注意 IIS 中使用的标识都是此组的成员。阅读此组的描述。

![A449972_1_En_1_Figf_HTML.jpg](img/A449972_1_En_1_Figf_HTML.jpg)

使用命令行检查组组成员身份

1.  在命令行中，输入 `net localgroup administrators` 并按 Enter。
2.  在命令行中，输入 `net localgroup WSS_ADMIN_WPG` 并按 Enter。
3.  在命令行中，输入 `net localgroup WSS_WPG` 并按 Enter。
4.  在命令行中，输入 `net localgroup WSS_Restricted_WPG_V4` 并按 Enter。
5.  在命令行中，输入 `net localgroup IIS_IUSRS` 并按 Enter。

只要你知道组名，使用命令行方法检查本地组成员身份会快得多。

现在让我们看看 Internet 信息服务 (IIS) 管理器正在使用的用户帐户。我们已经知道，不同的应用程序池应该使用不同的帐户。让我们来看看！

IIS 标识及其如何映射到 SharePoint

本练习比较了 SharePoint 应用程序池正在使用的服务帐户。它还查看了管理中心中的“服务帐户凭据管理”页面。

1.  打开 IIS 管理器。在任何 SharePoint 场中，快速访问此程序的快捷方式总是一个好主意。你可以通过打开运行栏，输入 `inetmgr`，然后按 Enter 或单击“确定”来打开它。
2.  打开 IIS 管理器后，展开服务器节点并单击“应用程序池”。当应用程序池可见时，调整列宽以便清晰显示值，如下面的屏幕截图所示。

![A449972_1_En_1_Figg_HTML.jpg](img/A449972_1_En_1_Figg_HTML.jpg)

3.  通过打开管理中心并单击“安全性”，导航回管理中心中的“服务帐户管理”页面。然后，在“常规安全性”下，单击“配置服务帐户”。
4.  希望你会发现，管理中心“服务帐户”页面上的“场帐户”中显示的标识与 IIS 中显示的标识相匹配。在下面的屏幕截图中，你可以看到管理中心应用程序池正在场帐户下运行。注意 在本章前面，我们通过运行以下 cmdlet 使用 PowerShell 识别了场帐户，该结果应与你在本练习中发现的一致：`(Get-SPFarm).DefaultServiceAccount.Name`

![A449972_1_En_1_Figh_HTML.jpg](img/A449972_1_En_1_Figh_HTML.jpg)



5.  在“服务帐户”页面上点击下拉菜单，选择“服务应用程序池 - SharePoint 托管服务”。请注意此帐户如何与名为 `df8a3a42-fa06-48ee-b26a-5caf4ed4931b` 的应用程序池相匹配。IIS 中的这个应用程序池使用相同的标识固然很好，但除了浏览应用程序池以查看应用程序之外，我们如何确定这就是 SharePoint 应用程序池呢？
6.  打开管理 SharePoint Management Shell 并输入以下内容：

```
    Get-SPServiceApplicationPool
    Get-SPServiceApplicationPool | ft Name, ProcessAccountName , ID, -auto
    Get-SPServiceApplicationPool | ft Name, ID, -auto
    ```

PowerShell 会返回 SharePoint 服务应用程序池的名称及其关联的 GUID，如下面的屏幕截图所示。

![A449972_1_En_1_Figi_HTML.jpg](img/A449972_1_En_1_Figi_HTML.jpg)

7.  另一种识别哪个 IIS 应用程序池是 SharePoint 服务应用程序所用池的方法是，打开“服务帐户”页面并选中该服务应用程序池（类似于下图所示），然后打开 IIS 管理器。

![A449972_1_En_1_Figj_HTML.jpg](img/A449972_1_En_1_Figj_HTML.jpg)

8.  右键单击服务于 14 个应用程序的服务应用程序池，然后单击“查看应用程序”，如下面的屏幕截图所示。

![A449972_1_En_1_Figk_HTML.jpg](img/A449972_1_En_1_Figk_HTML.jpg)

9.  窗口更改后，调整物理路径以便查看映射，如下面的屏幕截图所示。以下服务器场在安装时，部分文件未存储在操作系统驱动器上，而是存储在 D:\ 驱动器上。

![A449972_1_En_1_Figl_HTML.jpg](img/A449972_1_En_1_Figl_HTML.jpg)

既然我们已经明确识别出 IIS 中哪个应用程序池正在为此服务器场中的大部分服务应用程序提供服务，那么让我们来理解第一列中的那些虚拟路径。为此，我们需要打开“站点”节点，然后导航到 SharePoint Web 服务，如下面的屏幕截图所示。如果你的服务器场没有指向不同驱动器的物理路径，请不要担心，因为不同的驱动器不会影响最小权限原则。这些不同路径存在的唯一原因是在 SharePoint 安装过程中选择了将二进制文件存储在不同驱动器上的选项。如果你在将服务器加入现有服务器场时遇到问题，请检查 IIS 中的物理路径，如果看到除 C:\ 之外的路径，则相应地调整你的 SharePoint 安装。好了，让我们稍微讨论一下虚拟路径。

![A449972_1_En_1_Figm_HTML.jpg](img/A449972_1_En_1_Figm_HTML.jpg)

10.  展开“站点”下的“SharePoint Web 服务”节点，并选择一个 Web 服务进行浏览。在下面的屏幕截图中，我选择了名称以 `1cca9199ade` 开头的 Web 服务。单击“浏览”后，我发现它映射到服务器 D 盘上的一个位置。

![A449972_1_En_1_Fign_HTML.jpg](img/A449972_1_En_1_Fign_HTML.jpg)

看完所有这些之后，我不禁想起那个众所周知的问题：如果一棵树在森林里倒下，而周围没有人听到，它还会发出声音吗？很明显，树倒下时会发出声音；没有人听到声音，但声音仍然存在。

对于 SharePoint，你可以问这个问题：如果一个 SharePoint 服务器场出于安全原因采用了最小权限原则，但有 35 个人知道服务器场帐户 ID 和密码，它真的安全吗？我以前见过这种情况，我认为该服务器场是最小权限的，但需要一份治理文档。无论如何，我想提出这一点，因为你可能会遇到需要授予用户服务器场管理员权限而又不泄露服务器场帐户的情况。下一个练习将讨论如何实现这一点。

创建服务器场管理员

也许有一天，你公司会聘请顾问进入你的环境对 SharePoint 进行审查。顾问肯定会要求以服务器场管理员权限访问你的服务器场。就个人而言，我想盯着顾问看他们工作；但由于这可能会被视为非常冒犯，我们需要创建一个服务器场管理员帐户。

注意 我们正在创建的服务器场管理员帐户类似于安装用户，而不是“服务器场帐户”。此帐户应能够执行安装用户帐户能够执行的所有操作。

1.  登录到服务器场中的每台服务器，并将用户的帐户添加到本地管理员组。
2.  将用户的帐户添加到 SharePoint 服务器场管理员组。
3.  将用户的帐户添加到 SQL Server，并赋予 `sysadmin` 和 `db_creator` 固定服务器角色。
4.  将用户的帐户添加到每个内容数据库的 `Shell_Admin_Access` 角色。
5.  将用户的帐户添加到配置数据库和中央管理内容数据库的 `Shell_Admin_Access` 角色。
6.  验证该帐户已添加到 `WSS_ADMIN_WPG` 和 `WSS_WPG` 组。

检查 IIS 和文件系统并恢复秩序

在此练习中，你将查看几个配置单元文件夹上的 ACL。在几个注册表项上，你将查看 IIS 中映射到配置单元中各个位置的虚拟映射。然后，你将了解用于重置这些权限的 PowerShell 和命令行命令。

注意 我们绝不会更改任何权限。

文件系统和 IIS 映射

1.  登录到服务器场中运行中央管理的服务器。打开 IIS 管理器 (`inetmgr.msc`)。
2.  打开 Windows 资源管理器并导航到 SharePoint 配置单元的根目录。此示例使用 SharePoint 2013 服务器场，因此导航到 `C:\Program Files\Common Files\microsoft shared\Web Server Extensions\15`。
3.  右键单击 `ADMISAPI` 文件夹，然后单击“属性”。单击“安全”选项卡，然后单击“高级”按钮。请注意，在下面的屏幕截图中，该文件夹由 SYSTEM 所有，并且有一些权限被显式授予了 `WSS_ADMIN_WPG` 和 `WSS_WPG` 组。还有一些继承的权限。

![A449972_1_En_1_Figo_HTML.jpg](img/A449972_1_En_1_Figo_HTML.jpg)

4.  通过取消或使用红色 X 关闭权限窗口。关闭 Windows 资源管理器，以便你查看 IIS 管理器。
5.  打开中央管理站点，如下面的屏幕截图所示。

![A449972_1_En_1_Figp_HTML.jpg](img/A449972_1_En_1_Figp_HTML.jpg)

6.  单击“浏览”（参见下面的屏幕截图）以导航到名为 `_vti_adm` 的虚拟目录。注意它的映射位置。

![A449972_1_En_1_Figq_HTML.jpg](img/A449972_1_En_1_Figq_HTML.jpg)

7.  注意该目录映射到 `C:\Program Files\Common Files\Microsoft Shared\Web Server Extensions\15\admisapi`。
8.  由于 Windows 资源管理器已打开到配置单元，让我们查看一个从 SharePoint 配置单元根文件夹继承其权限的文件夹。此示例使用 SharePoint 2013 服务器场，因此导航回 15 配置单元。从 Windows 资源管理器中的 `C:\Program Files\Common Files\Microsoft Shared\Web Server Extensions\15\admisapi` 中删除 `\admisapi` 部分，以便你位于根目录，如下面的屏幕截图所示。

![A449972_1_En_1_Figr_HTML.jpg](img/A449972_1_En_1_Figr_HTML.jpg)

9.  右键单击名为 `BIN` 的文件夹，然后单击“属性”。单击“安全”选项卡，然后单击“高级”按钮。请注意，在下面的屏幕截图中，所有权限都是继承的。没有显式授予的权限，并且 `WSS_WPG` 组对此文件夹没有权限。提示 了解 SharePoint 权限应如何设置、它们在何处继承和何处不继承以及这会影响什么，有助于排查问题。它可能无法解决问题，但可以帮助你排除可能的罪魁祸首。

![A449972_1_En_1_Figs_HTML.jpg](img/A449972_1_En_1_Figs_HTML.jpg)



10.  花几分钟时间查看 SharePoint 网站内的虚拟文件夹和非虚拟文件夹。

带有快捷方式图标（如上一屏幕截图所示的 `_vti_adm`）的文件夹不会映射到 IIS Web 根目录中的某个位置。没有快捷方式图标的文件夹包含 SharePoint 默认 IIS 根目录中的 SharePoint 相关文件，该根目录通常位于 `%SystemDrive%\inetpub\wwwroot\wss\VirtualDirectories`。

每个 Web 应用程序在此位置下都有一个唯一的文件夹，然后每个站点都映射到这些不同的位置。表 1-2 提供了 IIS 到文件系统映射的高级分析。

表 1-2.

IIS 映射文件夹

| 文件夹名称 | 虚拟 | 仅限管理中心 | 映射文件夹路径 |
| --- | --- | --- | --- |
| `_admin` | 是 | 是 | `%CommonProgramFiles%\Microsoft Shared\Web Server Extensions\15\template\admin` |
| `_app_bin` | 否 | 否 | `C:\inetpub\wwwroot\wss\VirtualDirectories\<SITEFOLDER>\_app_bin` |
| `_controltemplates` | 是 | 否 | `%CommonProgramFiles%\Microsoft Shared\Web Server Extensions\14\template\controltemplates` |
| `_layouts` | 是 | 否 | `%CommonProgramFiles%\Microsoft Shared\Web Server Extensions\14\template\layouts` |
| `_` `login` | 是 | --** | `%CommonProgramFiles%\Microsoft Shared\Web Server Extensions\15\template\identitymodel\login` |
| `_vti_adm` | 是 | 是 | `%CommonProgramFiles%\Microsoft Shared\Web Server Extensions\15\admisapi` |
| `_vti_bin` | 是 | 否 | `%CommonProgramFiles%\Microsoft Shared\Web Server Extensions\15\isapi` |
| `_vti_pvt` | 否 | 否 | `C:\inetpub\wwwroot\wss\VirtualDirectories\<SITEFOLDER>\_vti_pvt` |
| `_` `windows` | 是 | --** | `%CommonProgramFiles%\Microsoft Shared\Web Server Extensions\15\template\identitymodel\windows` |
| `_wpresources` | 是 | 否 | `%CommonProgramFiles%\Microsoft Shared\Web Server Extensions\wpresources` |
| `App_Browsers` | 否 | 否 | `C:\inetpub\wwwroot\wss\VirtualDirectories\<SITEFOLDER>\App_Browsers` |
| `App_GlobalResources` | 否 | 否 | `C:\inetpub\wwwroot\wss\VirtualDirectories\<SITEFOLDER>\App_GlobalResources` |
| `Aspnet_client` | 否 | 否 | `C:\inetpub\wwwroot\wss\VirtualDirectories\<SITEFOLDER>\aspnet_client` |
| `bin` | 否 | 否 | `C:\inetpub\wwwroot\wss\VirtualDirectories\<SITEFOLDER>\bin` |
| `wpresources` | 否 | 否 | `C:\inetpub\wwwroot\wss\VirtualDirectories\<SITEFOLDER>\wpresources` |

** 在管理中心站点映射中不存在

注册表位置

在本练习的这一部分，我们将打开注册表编辑器并查看根 SharePoint 密钥的权限。

1.  打开注册表编辑器并导航到 `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Office Server\15.0`，如下面的屏幕截图所示。

![A449972_1_En_1_Figt_HTML.jpg](img/A449972_1_En_1_Figt_HTML.jpg)

2.  右键单击 `15.0` 密钥，然后单击“权限”>“高级”。请注意，`WSS_ADMIN_WPG` 和 `WSS_WPG` 都具有显式分配的权限。

重置权限

如果您需要将文件、文件夹或注册表权限重置回其原始权限，可以执行以下任务。

1.  要使用 PowerShell 重置权限，请以管理员身份打开 SharePoint 管理控制台。键入 `Initialize-SPResourceSecurity`（如下面的屏幕截图所示），然后按 Enter。

![A449972_1_En_1_Figu_HTML.jpg](img/A449972_1_En_1_Figu_HTML.jpg)

2.  要使用命令行重置权限，请导航到 `BIN` 目录并键入 `Psconfig –cmd secureresources`（如下面的屏幕截图所示），然后按 Enter。

![A449972_1_En_1_Figv_HTML.jpg](img/A449972_1_En_1_Figv_HTML.jpg)

### 后续步骤

本章研究了最小权限构建的安全设置，并讨论了在进行更改或未实施最小权限时可能出现的一些问题。接下来，您将了解 SharePoint 构建中的一些关键设置，这些设置有助于缓解问题。

