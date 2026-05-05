# 6. SQL 备份与还原及实用 CLI 命令

在前几章中，我们探讨了在基础构建中应具备哪些内容，以此作为排查变更问题的主要参考点。这些知识基于 SharePoint 在对服务器场或其任何 Web 应用程序、网站集和网站进行任何解决方案或自定义之前，对 Windows 操作系统文件系统和注册表所做的更改。我们详细介绍了后端 SQL Server，并探讨了 SQL 的受支持与不受支持的更改。我们还回顾了为使 SharePoint 正常运行并保持 SQL 性能优化而需要对 SQL 进行的一些更改；但我忘了提及设置 SQL 服务器将使用的最大内存。因此，我们肯定会在本章中介绍这一点。

本章涵盖更多与 SQL 相关的重要主题，例如 SQL 数据库备份和还原选项、无附加还原以及 SQL 文件还原。备份和还原部分将简要讨论 PowerShell 网站集备份和还原，以及网站导出和导入。

在额外的 SQL 内容中，我们将再看几个临时查询、一些 PowerShell 单行命令，以及一些有时会出现在 Windows 事件日志中的数据库相关错误。我们将逐步解决与使用情况日志数据库大小相关的事件 ID 5586。此外，我们还将介绍在数据库中查找孤立功能并删除那些烦人且会给出虚假消息的小型 psconfig 错误的过程。

既然我提到了事件 ID，那么在此说明一点：几乎不可能拥有一个事件日志完全没有错误和警告的 SharePoint 服务器。不过，将错误和警告保持在最低限度并非不可能，这也是我们希望通过本书实现的目标之一。

本章开始时，我们将介绍一些可以从运行栏运行，或者在某些情况下只能从命令行控制台 (cmd.exe) 运行的 Windows 操作系统命令。我们将讨论这些命令在故障排除中的实用性。然后，在查看 Windows 事件日志之后，我们将深入探讨所有 SQL 相关内容。

在您使用 SharePoint 的职业生涯中，有时可能会遇到一个解决方案错误地过载了站点的应用程序池，导致应用程序池关闭。您需要快速进入 IIS 并启动该应用程序池。其他情况也可能导致应用程序池无法启动，例如手动更改应用程序池或其标识的设置。手动更改应用程序池设置（包括运行应用程序池的帐户或标识的密码）绝不是一个好主意。您应该通过管理中心网站来处理所有此类操作。您可以在命令行或运行栏中输入 `inetmgr` 或 `inetmgr.exe`，这将打开 Internet 信息服务 (IIS) 管理器。

打开 IIS 后，您可以展开服务器节点，然后展开应用程序池节点，很快就能看到任何处于停止状态的应用程序池。SharePoint Web Services Root 处于停止状态是正常的。如果您尝试启动一个应用程序池但它立即停止，您可能需要打开 SharePoint 并确保为该应用程序池输入了正确的密码。测试密码的最佳方法是尝试使用该用户打开记事本。右键单击“开始”菜单上的记事本应用程序。右键单击时按住 Shift 键，以便可以以其他用户身份打开。

如果您尝试的密码不起作用，请务必在 Active Directory 用户和计算机 (ADUC) 中检查，无论是在域控制器上还是从本机检查。有时，您的 IT 部门部署的 Windows 映像会安装远程服务器管理工具 (RSAT)。在这种情况下，您可以在运行栏或命令行界面中键入 `dsa.msc`，即可打开 ADUC。打开 ADUC 后，快速单击“查看”菜单，确保选中“高级功能”。如果其旁边没有复选标记，则将其选中。

启用“高级功能”后，对象属性中将出现其他选项卡。其中之一是“对象”选项卡。此选项卡告诉您对象在目录中的位置。在您能看到对象的位置之前，需要执行快速搜索。您可以使用“操作”菜单搜索用户，或者右键单击域并单击“查找”。找到用户后，右键单击该用户，单击“属性”，然后单击“帐户”选项卡。在帐户选项卡中，域管理员可以完成许多操作；但我们这里唯一关心的是解锁帐户的能力。Active Directory 中锁定的帐户将显示“解锁帐户：帐户已锁定”消息，而不是标准的“解锁帐户”。也就是说，未锁定帐户的选项卡只显示“解锁帐户”。

`dsa.msc` 命令是一个方便记忆的命令，因为它允许您在安装了 RSAT 的服务器上或从域控制器上，仅用八次按键（包括回车键）即可打开 Active Directory 用户和计算机。在一些高度锁定的环境中，您需要让域管理员为您执行各种故障排除，或者让域管理员将您设为域管理员，这样您就可以更高效地完成工作。

解锁帐户后（假设它被锁定），再次使用记事本进行测试，如果记事本第一次没有打开，您需要验证您使用了正确的密码（这几乎是不言而喻的）。由于这是一个服务帐户，并且您是域管理员，您可以通过 ADUC 图形界面或管理命令行重置密码。

要通过管理命令行界面重置密码，您将使用以下命令。在讨论该命令之前，我想提一下，为了节省纸张，今后我们将不在以 .exe 结尾的命令中包含 .exe。对于任何 Microsoft 管理控制台 (msc) 命令，我们将包含 .msc。在 cli (cmd) 中，键入以下内容，其中用户名只是用户名，不包括您所属的域，密码是您要重置的该帐户的密码：

```
Net user USERNAME PASSWORD /DOMAIN
```

例如，`Net user dev-SP_Connect ?7!kx1*Z9w$A /DOMAIN` 会将名为 MyDomain\dev-SP_Connect 的帐户的密码重置为 ?7!kx1*Z9w$A。如果您想将所有 SharePoint 帐户重置为新密码，这将非常方便。只要没有人手动更改过 IIS 控制台或 Windows 操作系统服务控制台 (services.msc) 中的任何帐户和密码，那么使用 `user` 参数和 `/domain` 开关运行 `net` 命令很快就会成为您最好的朋友。



既然我们一直在讨论检查 IIS，那么顺理成章地要提一下安装在 SharePoint 服务器上用于处理传入邮件的 **IIS 6.0 管理器**。我们不会在这方面花太多时间，只需说明 IIS 6.0 的命令很容易记住，因为它与 IIS 的命令类似，只需加上一个 6：`inetmgr6`。在运行栏或命令行中输入 `inetmgr6` 后，IIS 6.0 管理器就会打开，从这里你可以排查传入邮件的问题，我们将在第 8 章中介绍。如果你一边读这本书一边查看服务器，可以关闭 IIS 6.0。我还想指出，如果你读的是盗版书，那你只是在招来厄运降临到你的生活中。

关于服务器上运行的各种服务，**Windows 服务控制台**（`services.msc`）是你可以查看这些服务状态的地方，你可以按状态排序视图，查看服务是正在运行还是已停止。你可以按“登录身份”列排序，快速查看使用本地系统、本地服务或自定义标识的服务。所有字段都可排序，但没有一个字段能快速告诉你服务是否有任何依赖项。你必须打开服务并查看其依赖项选项卡。

你可以从命令行或 PowerShell 快速获取服务信息。要从命令行获取信息，请使用**服务控制器命令**（`SC`），如下所示：

```
sc query type= service state= all > c:\myDirectory\allserviceslist.txt
sc query type= service state= inactive > c:\myDirectory\Stoppedserviceslist.txt
sc query type= service > c:\myDirectory\Runningserviceslist.txt
```

`SC` 命令非常强大，它能做的远不止读取服务信息并将其输出到某个目录的文件中。如果你输入 `SC /Help`，然后在底部询问你是否需要关于 `query` 和 `queryx` 命令的帮助时输入 `y`，你将看到更多信息；但它不会像 PowerShell 中的信息那样有用。例如，打开一个 PowerShell 会话并输入 `get-help get-service`，注意输出底部的这些备注：

```
REMARKS
要查看示例，请键入："get-help Get-Service -examples"。
要获取详细信息，请键入："get-help Get-Service -detailed"。
要获取技术信息，请键入："get-help Get-Service -full"。
要获取联机帮助，请键入："get-help Get-Service -online"
```

如果你运行示例参数，你会发现使用 `get-service` cmdlet 有助于了解服务的名称。为什么这对 SharePoint 工程师很重要？因为你需要了解底层操作系统，能够快速确定这一点，并熟悉 PowerShell。正如你在前面章节中看到的，`get-member` cmdlet 会生成关于任何 PowerShell cmdlet 的信息。`Get-service` 也不例外。

我最喜欢对 PowerShell 命令的任何输出做的事情之一就是排序。PowerShell 还能做命令行不容易做到的另一个很酷的事情是获取远程机器的信息。示例 8 的 `get-help get-service –examples` 是一个关于如何排序的绝佳案例。示例 9 展示了一种非常酷的方法，可以从一台服务器检查场中所有服务器上某个服务的状态，如图 6-1 所示。

![A449972_1_En_6_Fig1_HTML.jpg](img/A449972_1_En_6_Fig1_HTML.jpg)

图 6-1.

示例 8 和示例 9

因此，在比较 PowerShell 和命令行时，PowerShell 完胜！！你甚至可以使用以下 PowerShell 从场中的所有服务器获取报告：

```
$spservers=Get-SPServer | where {$_.Role -ne "Invalid"}
Foreach ($spserver in $spservers)
{
$filename=$spserver.name
Get-EventLog -LogName "System" | where-object {$_.EventID -eq 6005} | select MachineName,  TimeGenerated, Source, Message
}
```

虽然命令行的 `SC query` 命令会告诉你服务是否有依赖项或被依赖；但它不会告诉你这两者中哪一个实际上是依赖的，它只告诉你该服务是否是独立服务，在这种情况下它的类型是“10 WIN32_OWN_PROCESS”。如果它有依赖项或被其他服务依赖，它的类型将是“20 WIN32_SHARE_PROCESS”。在排查为什么像 IISADMIN 或 W3SVC 这样的服务无法启动时，了解这一点很有帮助。可能导致此问题的一些可能原因包括：这些服务运行所用的标识密码被手动更改，它们的某个依赖服务因某种原因停止，或者更糟的是，这些服务的注册表 ACL 被错误修改。这并非详尽列表，但在尝试手动启动无法自行重启的服务后，值得排除这些可能性。

当你从运行栏或命令行打开**Windows 任务管理器**（`taskmgr`）并查看进程选项卡时，你可以展开某些进程，而其他进程（如 IIS 工作进程）则无法展开。请注意，在图 6-2 中，我们能够展开 SharePoint 计时器服务，并且底层 Windows 服务就是 SharePoint 计时器服务，这已不再是秘密；但进程列表顶部按内存排序的那个 IIS 工作进程呢？我们如何判断该 IIS 工作进程关联的是哪个应用程序池？

![A449972_1_En_6_Fig2_HTML.jpg](img/A449972_1_En_6_Fig2_HTML.jpg)

图 6-2.

按内存排序的进程

要确定消耗约 297.6MB 内存的应用程序池，或找到消耗 66.2% 内存的池，我们需要找到**进程 ID（PID）**。我们可以使用 PowerShell 运行 `get-process`，并按虚拟内存降序排序。

```
Get-process | sort virtualmemorysize –Descending
```

此命令将给出如图 6-3 所示的输出。在这里，我们可以看到有一个名为 `noderunner` 的进程和一个万维网发布服务进程（`w3wp`）消耗了大部分内存。如果我们将任务管理器切换到详细信息视图并按内存排序，在 Server 2012 R2 中，这将为我们提供几乎可以确定哪个应用程序池正在使用内存所需的信息。它会显示用户名、PID 和正在使用的内存。

![A449972_1_En_6_Fig3_HTML.jpg](img/A449972_1_En_6_Fig3_HTML.jpg)

图 6-3.

按内存排序的任务管理器详细信息视图

现在，如果你打开管理命令行（`cmd`）并输入 `appcmd` 来列出各种工作进程，它将返回一个包含 PID 的清晰列表。现在，你可以使用 `inetmgr` 回收与该工作进程关联的应用程序池，假设它正在影响服务器上的其他站点。这比重启服务器侵入性小得多。

图 6-4 显示，当我运行 `appcmd list wp` 命令时，它首先返回了一个错误，因为我的系统变量中没有为 `appcmd` 指定路径。不过不用担心：只需将目录更改为正确的位置并再次运行该命令即可。

![A449972_1_En_6_Fig4_HTML.jpg](img/A449972_1_En_6_Fig4_HTML.jpg)

图 6-4.

找到你了！

你也可以通过打开 `inetmgr`，单击服务器节点，然后单击工作进程来找到相同的信息。通常，重启可以快速解决诸如工作进程占用资源之类的问题；但这与最佳方法背道而驰。这就像从 SharePoint 脚下抽走地毯。显然，这只是一个比喻，因为 SharePoint 没有脚。重启服务器可能会导致计时器作业挂起或失败。



你可以通过多种方法判断服务器何时重启。一种快速的方法是查看任务管理器中的“性能”选项卡，如图 6-5 所示。

![A449972_1_En_6_Fig5_HTML.jpg](img/A449972_1_En_6_Fig5_HTML.jpg)

图 6-5.

服务器已运行超过两天

正如你在该性能选项卡中所见，这台服务器资源不足，并且在截图时已运行了 2 天 14 小时 7 分钟 50 秒。这看起来确实很酷，但如果你不是哈佛数学天才呢？服务器是在哪一天、什么时间重启的？好吧，现在是什么时间？让我从那个时间减去 48 小时。不，等等，是 62 小时 7 分钟 50 秒。你明白我的意思了。这就是为什么 `systeminfo` 命令更有用。

要查找系统上次启动的时间，请使用以下命令：

```
Systeminfo | find "System Boot Time:"
```

输出结果如图 6-6 所示。这比通过任务管理器性能选项卡进行数学计算要简单快捷得多。这并不是贬低任务管理器，因为如果你的服务器运行缓慢且行为异常，`taskmgr` 是首先需要查看的地方；如果服务器超过 30 天未重启，则应安排重启服务器场。

![A449972_1_En_6_Fig6_HTML.jpg](img/A449972_1_En_6_Fig6_HTML.jpg)

图 6-6.

查找系统启动时间

再次强调，PowerShell 来救场！如果你想知道机器何时关闭，可以查询事件 ID 为 6006 的事件日志，该事件记录了事件日志记录停止的时间，然后使用以下命令将其通过管道传递给格式化表格：

```
Get-EventLog -LogName "System" | where-object {$_.EventID -eq 6006} | select MachineName, TimeGenerated, Message –First 2 | FT MachineName, TimeGenerated, Message –wrap
```

接着使用相同的查询，仅将事件 ID 改为 6005，命令如下：

```
Get-EventLog -LogName "System" | where-object {$_.EventID -eq 6005} | select MachineName, TimeGenerated, Message –First 2 | FT MachineName, TimeGenerated, Message –wrap
```

结果将类似于图 6-7。如果你想获取服务器最近两次以上的重启时间，请更改管道中 `select-object` 部分的 `–first` 参数。

![A449972_1_En_6_Fig7_HTML.jpg](img/A449972_1_En_6_Fig7_HTML.jpg)

图 6-7.

服务器在 2017 年 6 月 5 日宕机了 4 分 10 秒

查找服务器场中所有服务器（包括 SQL 服务器）的重启信息，将有助于你解决在事件查看器（`eventvwr.msc`）中注意到的问题，并解释 ULS 日志中的意外事件。SQL 服务器的重启会表现为应用程序日志和 ULS 日志中的数据库连接丢失和数据库不可用，即使 SQL 是集群的，如果计时器作业知道其连接的节点，或者故障转移不够快，也会出现这种情况。

`systeminfo` 命令提供的信息远不止系统上次重启的时间。你可以获取关于总物理内存、可用物理内存、虚拟内存最大值、可用虚拟内存以及正在使用的虚拟内存等信息。你也可以通过从运行栏或命令行执行 `MSINFO32` 来获取这些相同的指标。并且，使用 `MSINFO32` 或 `systeminfo`，你可以从远程计算机获取信息。图 6-8 展示了使用 `/S` 开关提取远程系统虚拟内存信息的情况；如你所见，运行此命令的服务器的 hostname 并非 `/S` 指定的服务器。

![A449972_1_En_6_Fig8_HTML.jpg](img/A449972_1_En_6_Fig8_HTML.jpg)

图 6-8.

在 2013appw2k12 上获取的 2013cache 的 systeminfo 信息

要使用 `msinfo32` GUI 获取远程系统信息，请转到“查看”菜单并连接到远程计算机。系统信息 GUI 刷新后，只要你拥有远程计算机的管理权限，就会看到远程计算机的信息。说到管理权限，你可以通过打开本地用户和组控制台并查看每个组的成员来轻松检查。只需在命令行或运行栏中输入 `lusrmgr.msc`，控制台就会打开。你也可以使用 `net localgroup <本地组名称>` 来查看特定组的成员。第 2 章的一个练习中演示了此方法。

在排查 SharePoint 问题时，你可能需要查看网络设置。一种快速的方法是，在运行栏或命令行中输入 `control netconnections` 或 `ncpa.cpl`。在这里，你可以打开 SharePoint 服务器的正确网络连接，并验证其是否具有域控制器的正确信息以及是否具有静态 IP 地址。如果你正在处理 Azure 或 AWS 中的服务器，请不要将 IP 设置为静态，因为这会破坏虚拟机与 Azure 或 AWS 平台之间的信任关系。让 Azure 和 AWS 来处理服务器 IP。

你可以通过查看网络连接或运行 `ipconfig`（全部在命令行中执行）来查看服务器的 IP。如果从运行栏运行 `ipconfig /all`，效果不会很好。它会运行，但你将看不到输出。

如果服务器场中的服务器位于不同的网络，则需要在防火墙中打开许多端口才能使 SharePoint 正常运行。如果服务器位于同一子网，则端口应该没问题。如果需要创建规则，`wf.msc` 将打开 Windows 防火墙。表 6-1 列出了 SharePoint 使用的端口，并简要说明了需要它们的原因。

表 6-1.

SharePoint 服务器场所需的端口



| 协议 | 端口 | 用途 | 备注 |
| --- | --- | --- | --- |
| TCP | 80 | http | 客户端到 SharePoint Web 服务器的流量（SharePoint–Office Web Apps 通信）。 |
| TCP | 443 | https | 客户端到 SharePoint Web 服务器的加密流量。（加密的 SharePoint–Office Web Apps 通信。） |
| TCP | 1433 | SQL Server | 默认的 SQL Server 通信端口，可配置为使用自定义端口以提高安全性。 |
| TCP | 1434 | SQL Server | 用于建立通信的默认 SQL Server 端口，可配置为使用自定义端口以提高安全性。 |
| TCP | 445 | SQL Server | 当 SQL Server 配置为通过 NetBIOS 会话使用命名管道侦听传入客户端连接时，SQL Server 通过 TCP 端口 445 进行通信。 |
| TCP | 25 | SMTP | 如果该端口被简单邮件传输协议用于电子邮件集成，则无法配置。 |
| TCP | 16500-16519 | 搜索 | 搜索索引组件使用的端口，仅限场内通信。SharePoint 会在 Windows 防火墙中添加一条入站规则。 |
| TCP | 22233-22236 | App Fabric 分布式缓存 | 这些是分布式缓存使用的端口。 |
| TCP | 808 | WCF | Windows 通信基础通信。 |
| TCP | 32843 | 服务应用程序 | 用于服务应用程序的应用服务器与 Web 服务器之间通信的默认 http 端口。 |
| TCP | 32844 | 服务应用程序 | 用于服务应用程序的应用服务器与 Web 服务器之间通信的默认 HTTPS 端口。 |
| TCP | 32845 | 自定义服务应用程序 | net.tcp 绑定：TCP 32845（仅当第三方为服务应用程序实现了此选项时使用。SharePoint 会在 Windows 防火墙中添加一条入站规则。） |
| TCP | 5725 | 用户配置文件同步服务 (FIM) | 在 SharePoint 和 Active Directory 之间进行同步 |
| TCP & UDP | 389 | 用户配置文件同步服务 (FIM) | LDAP 服务 |
| TCP & UDP | 88 | 用户配置文件同步服务 (FIM) | Kerberos |
| TCP & UDP | 53 | 用户配置文件同步服务 (FIM) | DNS |
| UDP | 464 | 用户配置文件服务 (FIM) | Kerberos 更改密码 |
| TCP | 809 | Office Web Apps | 场内 Office Web Apps 通信 |

你可以使用 telnet 测试所有端口上的通信。你也可以通过 ping 服务器场中的各个服务器来检查它们是否能相互发现。

关于 SharePoint 中的网站运行，必须满足以下条件：

*   DNS 中的正确记录
*   SharePoint 服务器场中的绑定
*   网站存在于 SharePoint 中
*   如果网站以安全方式运行，则证书未过期
*   应用程序池正在运行
*   网站正在运行
*   标识未被锁定

最后一点，标识未被锁定，这其实是不言而喻的，因为如果它们被锁定，那么应用程序池和网站将会停止。并且如果你尝试启动该网站，也不会成功。如果你遇到这种情况，请先更正 Active Directory，然后在 SharePoint 中将托管帐户设置为正确的密码。你可能需要删除该托管帐户并重新创建。如果发生这种情况，你可以通过 GUI 或使用 `New-SPManagedAccount` cmdlet 来创建它。

我们在第 2 章中已经深入介绍了组件服务控制台，但我需要提一下，该控制台可以从命令行和管理工具中访问。你可能已经注意到，服务控制台（`services.msc`）和事件查看器（`eventvwr.msc`）都内置于组件服务（`comexp`）中，我想提一下，以防你之前没有注意到。你使用组件服务控制台来检查应用程序池帐户是否具有分布式组件对象模型启动和激活的适当权限。这确保了各种 SharePoint 动态链接库和其他文件能够通信，并且应用程序池能够更好地运行。

在我们继续上一章的 SQL 内容之前，我想提一下，计算机管理控制台（`compmgmt.msc`）包含了到目前为止讨论的所有服务控制台，但组件服务除外。计算机管理还包含一个磁盘管理节点（`diskmgmt.msc`）、一个任务计划程序节点（`taskschd.msc`）、一个性能监视器节点（`perfmon.msc` 或 `perfomon`）、一个设备管理器节点（`devmgmt.msc`）、一个 WMI 控制节点（`wmimgmt.msc`）和一个 Windows Server 备份节点。

SQL 服务器上的计算机管理控制台包含一个 SQL Server 配置管理器节点。在第 5 章中，表 5-4 列出了文件系统中所有可以找到该可执行文件的位置。如果你通过在运行栏或命令行中输入 `regedit` 打开注册表编辑器，你可以导航到 `HKLM\SOFTWARE\Microsoft\Microsoft SQL Server` 来查找有关 SQL 安装的所有信息。在未备份该注册表项之前，不要更改注册表中的任何内容。你应该 100% 确定你的更改对环境产生的影响。

你可以通过运行以下临时查询来获取有关 SQL 服务器的更多信息：

```
SELECT
SERVERPROPERTY('ProductLevel') AS ProductLevel,
SERVERPROPERTY('ProductUpdateLevel') AS ProductUpdateLevel,
SERVERPROPERTY('ProductBuildType') AS ProductBuildType,
SERVERPROPERTY('ProductUpdateReference') AS ProductUpdateReference,
SERVERPROPERTY('ProductVersion') AS ProductVersion,
SERVERPROPERTY('ProductMajorVersion') AS ProductMajorVersion,
SERVERPROPERTY('ProductMinorVersion') AS ProductMinorVersion,
SERVERPROPERTY('ProductBuild') AS ProductBuild
```

结果会告诉你 SQL 是否为基本安装，即是否尚未应用累积更新，因为 `ProductUpdateLevel` 的值将为 NULL。这个临时查询提供的另一个很酷的信息是 `ProductUpdateReference`，它是一个 KB 编号。你可以使用该编号，立即在 [`https://support.microsoft.com/KB/<KBNumber`](https://support.microsoft.com/KB/%3CKBNumber) `>` 找到 Microsoft 关于你最近的 SQL 更新的支持文章。例如，考虑用于编写本书部分内容的测试场中该命令的输出，如图 6-9 所示。它的 KB 编号是 3194720，这使得支持文章的 URL 为 [`https://support.microsoft.com/KB/3194720`](https://support.microsoft.com/KB/3194720)。

![A449972_1_En_6_Fig9_HTML.jpg](img/A449972_1_En_6_Fig9_HTML.jpg)

图 6-9.

SQL 2014 SP1

正如你在第 5 章中已经看到的，这个 KB 编号在安装 SSRS 时很有帮助，因为它提供了 SQL Server 版本。SQL 版本在恢复时也很重要。当你尝试从较高版本的 SQL 恢复到较低版本时，恢复操作将失败。这是一个很容易解决的问题。只需获取正确的版本来进行恢复或恢复到正确的版本即可。

要在你的服务器上恢复 SQL .bak 文件，请按照以下步骤操作。

1.  右键单击“数据库”节点，然后选择“还原文件和文件组…”。
2.  在“目标数据库：”字段中输入你的数据库应有的名称。
3.  选择“源设备：”单选按钮。
4.  导航到磁盘上保存你要还原的 .bak 文件的位置。
5.  使用省略号按钮浏览文件系统并添加该文件。
6.  找到文件后，单击“确定”。
7.  选中“文件名”复选框，然后单击“确定”。
8.  数据库还原后，请确保为数据库中的服务器场帐户授予 `dbo` 权限。

要在你的服务器上恢复 SharePoint .bak 文件，请打开 SharePoint 管理 Shell 并运行以下命令的一个版本：

```
Restore-SPSite  -Path 
```

或者，

```
Restore-SPSite  -Path   -force
```



实现此操作唯一的要求是：使用 `Backup-SPSite` 创建的 SharePoint 备份（而非 SQL 备份），并且需要了解网站集是否已存在。如果网站集已存在，请务必使用 `–force` 参数。如果尝试将网站集还原到数据库已达到最大网站数的 Web 应用程序，`restore-spite` 将抛出错误。在这种情况下，您可以增加其中一个数据库中的网站数，或者添加一个新的内容数据库。

在 SQL 服务器之间移动数据库时，您要么执行分离和附加操作，要么进行 SQL 备份（.bak）。分离和附加用于迁移到新版本的 SharePoint，而 .bak 文件用于同步开发或暂存环境。

注意

创建 SQL 备份文件时，请记得设置“仅复制备份”，以免影响差异基准。如果未能设置仅复制备份，SQL Server 会将所有增量标记为已备份，下次备份设备为您的 SQL 运行备份时，此数据库将无法正确备份，因为系统会认为它已经备份过，或者并非所有更改都会被备份。在环境间同步时，请使用仅复制备份。

此数据库备份文件不能像 SharePoint 的 .bak 文件那样用于仅还原一个网站集。SQL 的 .bak 文件可能包含多个网站集。以下是创建可在 SQL 中用于将数据库还原到另一个 SQL 服务器的 .bak 文件的步骤。

1.  右键单击您的数据库，然后选择或悬停在“任务”上。
2.  单击“备份”。
3.  单击“仅复制备份”复选框，**这一点非常重要**。
4.  单击“删除”以删除默认目标，然后选择新目标。
5.  单击“添加”，单击省略号导航到磁盘上的某个位置，并为文件命名。
6.  确保文件名以 .bak 扩展名结尾。
7.  单击“确定”三次。
8.  备份完成后，再次单击“确定”。

如果您想还原在 SQL 中创建的 .bak 文件，可以将其复制到另一个 SQL 服务器，并使用针对 SQL .bak 文件的先前步骤进行还原。如前所述，如果 .bak 文件是使用 `Backup-SPSite` 创建的，则只能在 SharePoint 中还原。`Backup-SPSite` 需要网站的 URL 和用于创建备份的路径。

```
Backup-SPSite  -Path 
```

例如

```
Backup-SPSite https://www.saanvirocks.com –path c:\backups\saanvi.bak
```

`Backup-SPSite` 只能在网站集上运行，并且需要网站集 URL 或 ID，以及一个具有足够可用空间的目录路径。以前有 15GB 的限制；但此限制是 MOSS 2007 时代的，自 SharePoint 2010 起已提升至 100GB；但在大多数驱动器中，清单文件不能超过 2GB 的限制仍然存在。清单大小取决于网站集中对象的绝对数量。因此，了解网站集的大小是个好主意。以下是用于查找网站集大小（以兆字节为单位）的 PowerShell 命令。

```
$sc = Get-SPSite https://www.saanvirocks.com
$sc | select url, @{label="Size in MB";Expression={$_.usage.storage}}
```

如果您遇到备份失败的情况，可以尝试使用 SQL .bak 方式，将数据库还原到您的场中，然后执行无附加还原以获取 SharePoint .bak 文件。获得 SharePoint .bak 文件后，您可以使用 `restore-spsite` 进行还原。

如果您使用了错误类型的 .bak 文件并尝试在 SharePoint 中还原，您将收到类似以下的消息：

您的备份来自不同版本的 Windows SharePoint Services，无法还原到运行当前版本的服务器。备份文件应还原到版本为 '1262884508.196508.17294360.0' 的服务器。

如果遇到这种情况，请确保您使用的是正确类型的 .bak 文件，而不是通过 `STSADM -o export` 或 SQL 生成的 .bak 文件（当通过 `Restore-SPSite` 还原时）。

要执行无附加备份和还原，首先需要将 SQL .bak 文件作为数据库还原到您的 SharePoint 场中，或者将数据库附加到 SQL，但不要附加到 SharePoint Web 应用程序。并且您需要确保场帐户可以登录到该数据库。我发现对于无附加数据库，为场帐户授予 dbo 登录权限效果最好。

在数据库还原并附加到 SQL 后，导航到管理中心内的“备份和还原”，然后单击“从无附加内容数据库恢复数据”。在“无附加内容数据库数据恢复”屏幕上，在验证您位于正确的实例上后，输入数据库名称。有时，SharePoint 场可能有一个用于服务应用程序数据库的实例和一个用于内容数据库的实例；因此，请确保您知道数据库还原到了哪个实例。

如果您希望创建一个包含网站集的 .bak 文件，请输入数据库名称并选择“备份网站集”。如果您需要列表或子网站，可以选择“导出网站或列表”，然后您将获得一个 .cmp 文件。压缩迁移包 (.cmp) 可以使用 `import-spweb` 进行还原。单击“下一步”后，您需要导航到要备份的网站集、网站或列表，然后为导出文件提供路径和文件名。如果导出列表或网站，请使用 .cmp 作为文件名；如果备份网站集，请使用 .bak。

每当您在 SharePoint 版本之间移动数据库时，请确保移动前它们所附加到的 Web 应用程序使用相同的身份验证方法。例如，如果您有一个 2010 SharePoint Web 应用程序，它很可能使用的是经典的非声明身份验证。在这种情况下，您应该在移动数据库之前，在 SharePoint 2010 中将 Web 应用程序转换为声明身份验证。

当 Web 应用程序和数据仍在 2010 服务器上时，将 2010 Web 应用程序和数据转换为声明身份验证主要包含五个部分。

1.  确保您对服务器拥有管理权限，并且您使用的帐户是 SQL 中数据库的 db_owner 和 securityadmin。
2.  运行 PowerShell 将您的帐户设置为网站的管理员。
3.  配置网站以允许您的帐户拥有完全访问权限。
4.  运行 PowerShell 迁移用户。
5.  运行 PowerShell 执行转换。

将您的帐户设置为网站管理员的命令如下：

```
$WebAppName = "http://"
$wa = get-SPWebApplication $WebAppName
$wa.UseClaimsAuthentication = $true
$wa.Update()
```

以下是启用用户策略以使您的帐户拥有完全控制权的命令：

```
$account = "yourDomain\yourUser"
$account = (New-SPClaimsPrincipal -identity $account -identitytype 1).ToEncodedString()
$wa = get-SPWebApplication $WebAppName
$zp = $wa.ZonePolicies("Default")
$p = $zp.Add($account,"PSPolicy")
$fc=$wa.PolicyRoles.GetSpecialRole("FullControl")
$p.PolicyRoleBindings.Add($fc)
$wa.Update()
```

执行从经典模式到声明模式迁移的命令如下：

```
$wa.MigrateUsers($true)
```

最后，配置 Web 应用程序以使用基于声明的标识的命令如下：

```
$wa.ProvisionGlobally()
```



迁移后如果警报停止工作，应重新创建警报。如果用户在转换后收到“您没有访问权限”的消息，请确保超级用户和超级阅读器账户已配置为使用基于声明的账户名。如果不确定该名称是什么，可以前往管理中心，在应用程序管理下的管理 Web 应用程序中查看该 Web 应用程序的用户策略。

现在 Web 应用程序已迁移到基于声明的模式，您可以轻松分离数据库，并将 .mdf、.ldf 以及任何 .ndf 文件复制到新的 SQL 服务器。请按照以下步骤分离数据库。

1.  打开 SSMS。
2.  右键单击数据库，选择“任务”。
3.  从“任务”菜单中选择“分离”。
4.  选中“删除连接”复选框，并保持“更新统计信息”未选中状态。
5.  单击“确定”。

现在您可以将数据库数据文件 (.mdf) 及其关联的日志文件 (.ldf) 复制到新服务器。在新服务器上，您需要附加此文件。只需右键单击 SSMS 中的“数据库”节点，然后选择“附加...”。打开“附加数据库”窗口后，导航到您复制 .mdf 和 .ldf 文件的位置。选择 .mdf 文件后，“附加数据库”窗口将显示数据库详细信息。请确保当前文件路径正确；否则，数据库附加将不会成功。

附加数据库并迁移登录名或至少为场账户添加权限后，您可以运行 `mount-spcontentdatabase` 将其挂载到您选择的 Web 应用程序。该 Web 应用程序必须已存在，并且场中其他任何位置都不应存在具有相同网站 ID 的网站。不要尝试挂载包含场中已存在网站 ID 的数据库；否则，您将面临孤立网站集的风险。而且，正如我已经提到的，需要建立登录名才能使数据库成功添加到场中。

SQL Server 是一个内存消耗巨大的“野兽”。安装时，默认最大内存为 2,147,483,647 MB，相当于 2,048 TB（太字节），这比大多数服务器实际安装的内存要多得多。作为一般规则，建议将内存设置配置为比服务器物理内存少约 2GB 到 4GB。您可以通过右键单击 SSMS 中的 SQL Server 节点，然后单击“属性”来进行配置。打开“服务器属性”窗口后，单击“内存”，然后进行配置。图 6-10 显示了一台运行 SQL 时内存不足的服务器的属性；但对于家庭实验室来说，这已经非常好了。

![A449972_1_En_6_Fig10_HTML.jpg](img/A449972_1_En_6_Fig10_HTML.jpg)

图 6-10.

内存应比总物理内存少约 2GB 到 4GB

## 事件 ID 5586

唯一可以直接查询的 SharePoint SQL 数据库是使用情况应用程序的数据库——即用于使用情况日志记录的数据库。有时，使用情况日志记录数据库的默认最大大小 6GB 不足以容纳 SharePoint 2010 场所需的数据量（以字节计）。发生这种情况时，应用程序日志会开始生成事件 ID 5586，并且 ULS 日志会显示一条消息，指出分区已超过最大字节数。错误信息类似于：

```
05/12/2017 09:30:04.78    OWSTIMER.EXE (0x1E24)    0x2C98    SharePoint Foundation    Health    i0m6     High    Table RequestUsage_Partition12 has 444858368 bytes that has exceeded the max bytes 444858368
```

这意味着需要增加数据库大小或减少保留期限。使用情况数据库被分成多个分区。如果您把它想象成一个披萨，每个分区就是一块，那么默认数据库有 14 块，即 14 个分区。因此，如果您减少保留期限的天数，SharePoint 2010 使用情况数据库的默认最大大小仍然是 6GB，但假设您将分区数从 14 减少到 7，那么就会有 7 个分区。这意味着，假设数据库已满，每个分区大约为 850 MB（6200000000 字节 / 7 天）。

如果这些分区的大小不足以容纳所有数据，那么您将需要增加数据库的大小。如果您使用的是 SharePoint 2013 或 2016 数据库，`MaxTotalSizeInBytes` 默认转换为 10TB，因此您可能会看到使用情况数据库增长得非常大。在这两种情况下，PowerShell 都能派上用场！

幸运的是，PowerShell 允许您调整 `MaxTotalSizeinBytes` 属性的大小。此属性允许您在创建数据库时生成更大（或更小）的数据库。在创建新的使用情况数据库之前，您需要使用以下 PowerShell 为页面请求设置该属性：

```
$PageRequestsSize=Get-SPUsageDefinition -Identity "page requests"
$PageRequestsSize.MaxTotalSizeInBytes= 12000000000
$PageRequestsSize.update()
```

然后，在设置页面请求使用情况定义的最大大小之后，您可以通过将使用情况应用程序设置为使用新数据库来创建新数据库。以下是用于将使用情况定义设置为使用新数据库的 PowerShell：

```
Get-spusageapplication | Set-SPUsageApplication –DatabaseServer  –DatabaseName 
```

以下是一个示例：

```
Get-spusageapplication | Set-SPUsageApplication –DatabaseServer SharePointSQL –DatabaseName UsageLogging_12GB
```

在设置新数据库之前或之后的任何时间，您都可以通过运行以下命令来确定使用情况数据库正在使用哪个数据库：

```
(Get-SPUsageApplication).UsageDatabase
```

另一种测试设置是否生效的方法是运行此临时查询。

```
SELECT * FROM [UsageLogging_12GB].[dbo].[Configuration] WITH (nolock) WHERE ConfigName LIKE 'Max Total Bytes – RequestUsage'
```

在您增加数据库大小之后（用比喻来说，就是披萨的大小），那么您就可以拥有更多的分区，并且给定相同数量的分区或块，它们会比原来的分区或块更大。本质上，增加页面请求定义就像神奇地将小披萨变成了超大披萨。

有时，当您尝试使用 `upgrade-spcontentdatabase` 升级数据库，或者通过 GUI 或使用 psconfig 通过 CLI 运行安装后配置向导时，您可能会在日志中遇到有关场中缺少功能的消息。发生这种情况时，升级或 psconfig 通常会给出失败消息，尽管操作在很大程度上是成功的。您可以使用以下 PowerShell 识别并删除这些烦人的孤立项。



要识别孤立功能，只需运行 `Get-SPFeature | ? { $_.Scope -eq $null }`。此命令会查找服务器场中缺少以下作用域之一的功能：服务器场、网站集或网站。此时，如果你尝试使用 `Uninstall-SPFeature` 并附带某个功能的 ID，将会收到一条错误消息：

```
Uninstall-SPFeature : Cannot find a Feature object with Path or Id: f6fa69a1-f5d2-479e-99b6-f5244a304918 in scope Local farm. At line:1 char:1 + Uninstall-SPFeature f6fa69a1-f5d2-479e-99b6-f5244a304918 + ∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼ + CategoryInfo : InvalidData: (Microsoft.Share...ninstallFeature:SPCmdletUninstallFeature) [Uninstall-SPF eature], SPCmdletPipeBindException + FullyQualifiedErrorId : Microsoft.SharePoint.PowerShell.SPCmdletUninstallFeature
```

当你运行 `Get-SPFeature | ? { $_.Scope -eq $null }` 时，输出结果中包含一个名为 **DisplayName** 的列。你可以根据具体情况使用显示名称中的值，通过运行以下命令来删除单个孤立功能：

```
$Orphanfeature = Get-SPFeature | ? { $_.DisplayName -eq "My_Orphaned_Feature_DisplayName" }
$Orphanfeature.Delete()
```

在此示例中，你需要将 `My_Orphaned_Feature_DisplayName` 替换为你的孤立功能的实际显示名称。

如果你不想逐个删除，可以运行以下命令：

```
Get-SPFeature | ? { !$_.Scope } | % { $_.Delete() }
```

或者

```
Get-SPFeature | ? { $_.Scope -eq $null } | % { $_.Delete() }
```

在识别出孤立功能并将其从服务器场中清理干净后，你应该能够成功运行 `Upgrade-SPContentDatabase` 或 `psconfig.exe`，而不会因孤立功能导致的缺失功能而失败。

现在我们已经学习了一些用于排查服务器场中不同问题的命令行命令，接下来让我们学习如何处理使用情况数据库。

**处理使用情况日志记录数据库**

本练习的目的是找到使用情况数据库，更改保留期，然后通过创建一个使用更大页面请求定义的新数据库来更改数据库大小。此操作假设你在 ULS 日志中看到事件 ID 5586 以及类似于以下内容的消息：

```
05/12/2017 09:30:04.78  OWSTIMER.EXE (0x1E24)  0x2C98  SharePoint Foundation  Health  i0m6   High  Table RequestUsage_Partition12 has 444858368 bytes that has exceeded the maximum bytes 444858368
```

我们需要做的第一件事是识别使用情况应用程序正在使用的数据库。

1.  打开 SharePoint 命令行管理程序，并运行以下单行命令来查找数据库。

```
    (Get-SPUsageApplication).UsageDatabase
    ```

识别出数据库后，你可能需要确定其大小。
2.  使用 `Get-Member` cmdlet 来确定要对前一个 cmdlet 进行点引用的属性。

```
    (Get-SPUsageApplication).UsageDatabase | get-member
    (Get-SPUsageApplication).UsageDatabase.disksizerequired
    ```

注意 在 PowerShell 中，你可以使用以下格式动态转换数据：`@{label="Some Name for your column"; expression = {$_.disksizerequired/1024/1024}}`。
3.  现在，让我们使用这个酷炫的新功能来获取使用情况数据库，然后将其通过管道传递给一个格式表对象，该对象执行数学转换，将字节转换为兆字节。

```
    (Get-SPUsageApplication).UsageDatabase | ft Name, @{Label="Size in MB"; Expression={$_.disksizerequired/1024/1024}}
    ```

输出结果将类似于以下屏幕截图。

![A449972_1_En_6_Figa_HTML.jpg](img/A449972_1_En_6_Figa_HTML.jpg)

在 SharePoint 2013 和 2016 中，使用情况数据库可以增长到的默认最大字节大小为 10TB。以下屏幕截图显示了 SharePoint 2013 使用情况日志记录数据库的默认大小。

![A449972_1_En_6_Figb_HTML.jpg](img/A449972_1_En_6_Figb_HTML.jpg)

让我们继续减小使用情况应用程序使用的数据库大小，方法是在我们将页面请求定义设置为 12GB 后创建一个新数据库。
4.  打开命令行管理程序，输入更新页面请求定义所需的命令，然后将使用情况应用程序设置为使用这个新数据库。

```
    $PageRequestsSize=Get-SPUsageDefinition -Identity "page requests"
    $PageRequestsSize.MaxTotalSizeInBytes= 12000000000
    $PageRequestsSize.update()
    Get-spusageapplication | Set-SPUsageApplication –DatabaseServer SharePointSQL –DatabaseName 2013_UsageLogging_12GB
    ```

5.  将使用情况应用程序设置为使用新数据库后，再次验证它是否正在使用正确的数据库，然后检查其大小。

```
    (Get-SPUsageApplication).UsageDatabase
    (Get-SPUsageApplication).UsageDatabase.disksizerequired
    ```

以下屏幕截图演示了上述步骤。请注意，数据库大小减小后，不会立即达到其最大大小。希望新的最大大小能够满足服务器场使用情况日志记录的需求，并防止事件 ID 5586 再次发生。

![A449972_1_En_6_Figc_HTML.jpg](img/A449972_1_En_6_Figc_HTML.jpg)

本章介绍了一些有用的 CLI 命令，可用于排查操作系统中与服务及帐户相关的问题。我们还探讨了一些额外的 SQL 主题。

在第 7 章中，我们将开始使用 PowerShell 和 GUI 进行搜索。



