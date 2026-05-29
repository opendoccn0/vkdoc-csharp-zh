# 2. 良好构建的关键设置

在本章中，我们通过学习良好构建的关键设置，继续构建我们的基本故障排除知识。与扎实理解最小权限构建有助于您在出现问题时知道在哪里查找权限的原因相同，牢固掌握服务器场的构建方式并能够标准化该过程，有助于您进行故障排除并消除不一致性。通过标准化构建过程，我们为服务器场设定了预期条件，这使得识别意外行为变得更加容易，并通过确保最小权限和关键设置来帮助对这些行为进行故障排除。这样，我们可以确信，如果某些东西不符合预期，那也不是由于构建不当造成的。

在我们深入探讨用于标准化服务器场构建的 PowerShell 脚本之前，我们将从高层次对某些 PowerShell 概念进行粗略回顾。并且，我们将了解 PowerShell 本身如何成为一种故障排除工具。当我们开始讨论 PowerShell 脚本时，我们将尝试指出其与更自动化的 AutoSPInstaller 方法相比的不足之处。

正如我们已经提到的，良好的构建始于最小权限。您已经了解了了解 SharePoint 中的标准权限级别以及最小权限如何影响文件系统的这些权限的重要性，这在第 1 章中已介绍。因此，您知道标准化很重要，偏离标准会导致意外行为。除了最小权限之外，良好的构建还包括有助于提高性能并减少日志中无关条目的关键设置。任何时候我们能够减少日志记录系统中的事件，都是好日子；因为这意味着 SharePoint 需要执行的工作更少。良好的构建应以可重复的方式推出。标准化构建的最佳方法是通过 PowerShell 脚本和自动化。

让我们讨论一下如何使用 PowerShell 以最小权限的方式自动化和标准化您的构建。然后，在我们基本掌握这一点之后，让我们讨论一下 Codeplex 网站上提供的一个名为 AutoSPInstaller 的出色脚本解决方案。Codeplex 正在关闭，目标关闭日期为 2017 年 12 月 15 日。AutoSPInstaller 网站位于 `https://autospinstaller.com`，该网站也提供下载链接。

让我们掌握一些基本的 PowerShell 概念，查看 PowerShell 对象模型，并通过分析用于构建管理中心和服务应用程序的几个脚本来结束我们的 PowerShell 讨论。然后，我们将对使用 AutoSPInstaller 与使用 PowerShell 时需要注意的一些事项进行相当高层次的回顾。我们将讨论在离线模式下安装先决条件可以节省时间。

最后，让我们讨论一下 AutoSPInstaller 和 PowerShell 脚本示例都未涉及的关键设置。

## PowerShell 别名

PowerShell 中的别名用于节省时间并简化操作。在许多情况下，别名允许管理员使用他们已经熟悉的命令，而无需学习新的 PowerShell cmdlet（读作“command litz”），从而缩短了学习曲线。别名有时以美元符号开头，有时则是 PowerShell 原生的。任何 PowerShell 原生的别名前面都没有美元符号（`$`）；例如，`Add-PSSnapin` cmdlet 的别名是 `asnp`，如果你想到“Add snap”，就很容易记住。将常规 PowerShell 会话转换为 SharePoint 管理 Shell 的 PowerShell 单行命令就像 `asnp *SharePoint *` 一样简单——前提是 PowerShell 会话是以管理员身份打开的。

非 PowerShell 原生的别名前面会有一个美元符号。例如，`$devdash`、`$webApp` 和 `$ssa` 都是手动创建的别名，并且仅在当前会话中持久存在；而原生别名是 PowerShell 的一部分，并且会在会话之间持久存在。在创建仅用于会话或脚本中的别名时，我尽量让别名既简短又具有描述性，其中描述性最为重要；但并非绝对准则。按照这个逻辑，SharePoint 搜索服务应用程序的一个好别名是 `$ssa`。

要创建别名，你只需输入如下内容：

```
$x = 1
$x = a
$x = a1
```

在你逐行输入这些带有 `$x` 的代码行并按 Enter 键后，你会看到别名发生了变化。你可能已经知道所有这些，这对你来说已是老生常谈；但对于那些对 PowerShell 接触不多的人来说，这希望是很好的内容。这引出了我的下一点：你可能已经知道可以将 PowerShell cmdlet 放入变量中。当你开始分析 SharePoint 脚本并编写自己的脚本时，你会将 PowerShell cmdlet 放入变量中。

## 动词-名词

PowerShell cmdlet 始终采用动词-名词格式。当 IT 专业人士谈论 PowerShell cmdlet 时，他们通常不发音连字符。因此，如果一位 SharePoint 专业人员要求你运行 `Clear-SPLoglevel` 以将整个服务器场中的日志记录级别重置回默认设置，她可能会说：“运行 clear sploglevel”，然后你会输入 `Clear-SpLoglevel`。此操作会将跟踪严重性属性设置回其默认值。

在你之前使用 `Set-SPLogLevel –traceseverity VerboseEx` 将其设置为“VerboseEx”后，你需要将日志记录恢复正常。`VerboseEx` 用于排查 SharePoint 中的问题，它会将日志记录级别调到最高。这会导致 ULS 日志的大小呈指数级增长，因此你不希望将服务器场保持在此级别。

## 所有 PowerShell cmdlet 都是对象

对象是具有方法和属性的东西。方法允许你管理对象，属性则告诉你关于对象的信息。有时你可以设置属性，而其他时候则无法设置属性；而只能读取或获取属性。无论如何，你可以使用 PowerShell 从对象中查询那些在 GUI 中不易获得或不明显的信息。

一些 PowerShell 对象比其他对象拥有更多属性。通常，一个对象中的属性很容易与其他 cmdlet 中的属性相关联。主要的是要理解 PowerShell 对象内部以属性的形式包含信息，并且这些对象具有可用于更新这些属性的方法。

## 以管理员身份运行和 SharePoint 管理控制台

在 SharePoint 服务器上使用 SharePoint 管理控制台时，你应始终确保你处于以管理员身份打开的控制台中。也就是说，如果你查看窗口的标题，它显示的是：`管理员: SharePoint 2013 Management Shell`，而不是 `SharePoint 2013 Management Shell`。你希望以管理员身份打开的原因是，这样你就永远不会因为未以管理员身份打开而遇到任何阻止问题，即阻止代码运行的事情，毕竟你正在使用此 SharePoint 管理 Shell 来管理 SharePoint。

为了确保 PowerShell 是以管理员身份打开的，请查看其高级属性并仔细检查快捷方式是否以管理员身份打开。如果不是，则选中以管理员身份运行的复选框。在图 2-1 中，SharePoint 管理员已经右键单击了快捷方式，并将高级属性更改为“以管理员身份运行”。

![A449972_1_En_2_Fig1_HTML.jpg](img/A449972_1_En_2_Fig1_HTML.jpg)

图 2-1.

以管理员身份运行

## 变量实例化

当您开始使用 PowerShell 管理 SharePoint 时，必须将对象获取到变量中，以便操作其属性，或者可能添加属性。发布基础架构就是这样一个领域：您必须在名为 properties 的 Web 应用程序属性中创建一个值。无论您在哪个 Web 应用程序中启用发布功能，都需要执行此操作。Properties 属性是一种哈希表类型的属性，因此它可以容纳多个值。当您使用 AutoSPInstaller 安装 SharePoint 时，它会自动设置发布基础架构所使用的超级用户和超级读者帐户。在 AutoSPInstaller 出现之前，这通常是通过 stsadm 命令完成的，并且仍然可以使用该命令；但使用 PowerShell 设置属性更为简便。同时，使用 PowerShell 验证 Web 应用程序的属性是否已设置也容易得多。

用于设置超级用户和超级读者帐户的手动代码如下：

```
$wa = Get-SPWebApplication -Identity ""
$wa.Properties["portalsuperuseraccount"] = ""
$wa.Properties["portalsuperreaderaccount"] = ""
$wa.Update()
```

您可以通过首先实例化 Web 应用程序对象（将其所有属性放入名为 `$wa` 的变量中）来查询 Web 应用程序，方法是运行 `get-spwebapplication` 以获取要查询和实例化的 Web 应用程序之一的 URL。图 2-2 显示了将 Web 应用程序实例化到名为 `$wa` 的变量中，然后我们使用了一种称为点源引用的方法来深入 Web 应用程序的属性。

![A449972_1_En_2_Fig2_HTML.jpg](img/A449972_1_En_2_Fig2_HTML.jpg)

图 2-2.

属性存在是因为它们被返回

当我们运行点源引用 `$wa.Properties.portalsuperuseraccount` 时，它返回了我们在前面代码示例中替换 `<SuperUser>` 的值。如果我们没有使用 `AutoSPInstaller` 来安装 SharePoint 场并创建 Web 应用程序，则需要手动执行此过程。并且，如果您使用 `AutoSPInstaller` 构建了一个场，然后创建了额外的 Web 应用程序，您将需要创建 `portalsuperuseraccount` 和 `portalsuperreaderaccount`，以便发布缓存能够正常运行。

在图 2-2 中，我们要求 PowerShell 显示 `Properties` 属性的成员，这是我们注意到返回结果是一个哈希表的地方之一。我们可以在 .NET 类型名称 `System.Collection.Hashtable` 中看到这一点。在图 2-3 中，我们使用点源引用来展开 `Properties` 哈希表的成员，方法是输入：

![A449972_1_En_2_Fig3_HTML.jpg](img/A449972_1_En_2_Fig3_HTML.jpg)

图 2-3.

对 properties 参数进行点源引用

```
$wa.Properties
```

由 `Get-SPWebApplication` 返回的 Web 应用程序对象被实例化到变量 `$wa` 中。一旦我们将 Web 应用程序实例化到变量中，我们就可以查询其属性。这与运行 `(Get-SPWebApplication http://portal.contoso.com).Properties` 相同，如图 2-4 所示。

![A449972_1_En_2_Fig4_HTML.jpg](img/A449972_1_En_2_Fig4_HTML.jpg)

图 2-4.

Web 应用程序属性的值

一旦我们让 `portalsuperuseraccount` 和 `portalsuperreaderaccount` 属性返回了我们需要的值，我们就必须将它们固化下来。我们必须更新该属性。这就是 PowerShell 对象的方法发挥作用的地方。由于我们正在更新对象本身，我们将使用名为 `Update` 的方法。我们通过将 Web 应用程序实例化到一个变量，然后使用 `Get-Member` 的别名 `gm` 将其通过管道 (`|`) 传递给 `Get-Member` 来确定此方法存在。代码如下：

```
$wa | gm
```

图 2-5 显示了运行该代码的部分输出。您可以在图 2-5 的部分截图中看到倒数第二个的 `update` 方法。

![A449972_1_En_2_Fig5_HTML.jpg](img/A449972_1_En_2_Fig5_HTML.jpg)

图 2-5.

`Get-SPWebApplication http://portal.contoso.com | gm`

## 将对象视为故障排除工具

在 SharePoint 中遇到问题时，PowerShell 是你的得力助手。直接修改文件系统而不使用 wsp 文件则是你的大敌。在较新版本的 SharePoint 中，有许多操作可以通过 PowerShell 完成，却无法在图形界面中实现。例如，从 SharePoint 2013 开始，你只能通过 PowerShell 更改搜索拓扑。在接下来的章节中，我们将探讨如何实现这一点。

PowerShell 是一种常被忽视的故障排除工具。大多数高级管理任务都是通过 PowerShell 执行的；因此，管理员也通过 PowerShell 来排查这些更改是否已生效，或某些设置配置在何处。例如，在 SharePoint 2013 和 2016 中，搜索性能级别是使用 PowerShell 设置的，你可以使用 `Get-SPEnterpriseSearchService` 来查找 `PerformanceLevel`。默认情况下，性能级别设置为“已降低”，如图 2-6 所示。

![A449972_1_En_2_Fig6_HTML.jpg](img/A449972_1_En_2_Fig6_HTML.jpg)

图 2-6.

使用 PowerShell 查询搜索设置

在查看 SharePoint 管理 Shell 中 PowerShell 对象的属性和方法时，我想强调的是，它们能让你一目了然地看到那些可能需要打开多个不同图形界面窗口才能看到的信息——前提是这些信息在图形界面中都能看到。例如，在我们刚刚运行的 Enterprise Search Service cmdlet 案例中，它显示的信息需要我们打开“管理中心”的“传出邮件设置”、“服务器上的服务”以及 Windows 操作系统服务控制台才能看到。而通过 PowerShell，我们可以看到电子邮件别名显示它正在以 `SharePoint@contoso.com` 的别名发送邮件。名为 `SharePoint Server Search 15 (OSearch15)` 的 Windows 服务正在 `Contoso\2013SearchSvc` 账户下运行，该服务处于联机状态，因此无需打开服务控制台 (`services.msc`) 或“管理中心”中的“服务器上的服务”页面。我们还看到该服务显示为“联机”。

现在，这对你来说可能已是老生常谈，接下来的部分或许也大同小异。但如果你想知道与搜索关联的计时器作业，并想知道它们上次运行的时间，你会如何获取这些信息呢？一种方法是运行一个很酷的 `Get-SPTimerJob` cmdlet，也许可以查找包含“search”字样的作业。但你能获取所有相关的作业吗？答案是“视情况而定”。这取决于你如何构建这个 `Get-SPTimerJob` 的单行命令。下面是一个单行命令，可以为你提供所有与搜索关联的计时器作业及其上次运行时间。

```
(Get-SPEnterpriseSearchService).jobdefinitions | ft name, lastruntime
```

如图 2-7 所示，出于某种原因，搜索的“软件质量指标”报告尚未运行。这可能是因为它被禁用了，或者有其他原因。看起来“拼写自定义升级……”也已经有一段时间没有运行了。使用 `Get-Member` 命令，我们可以像这样将 `(Get-SPEnterpriseSearchService).jobdefinitions` 通过管道传递给 `Get-Member`：

![A449972_1_En_2_Fig7_HTML.jpg](img/A449972_1_En_2_Fig7_HTML.jpg)

图 2-7.

上次运行时间为 01/01/0001 午夜，表示从未运行过

```
(Get-SPEnterpriseSearchService).jobdefinitions |Get-Member
```

这会返回每个作业的所有方法和属性。这会导致屏幕滚动，你可以同时按下 `Ctrl+C` 键来停止滚动。然后我们注意到其中一个属性是 `IsDisabled`。运行以下 PowerShell 命令，我们可以看到结果：

```
(Get-SPEnterpriseSearchService).jobdefinitions | ft name, isdisabled
```

在图 2-8 中，很明显“搜索应用程序的拼写自定义升级<GUID>”已被禁用，而另一个名为“软件质量……”的作业未运行肯定另有原因。也许它是每周或每月运行一次，因为这是一个全新的服务器场和全新的搜索服务应用程序。你是否开始看到 PowerShell 如何帮助你进行故障排除？我希望你回答“是”，或者至少勉强说一句“有点”。

![A449972_1_En_2_Fig8_HTML.jpg](img/A449972_1_En_2_Fig8_HTML.jpg)

图 2-8.

拼写自定义已禁用，但为什么软件……未运行

PowerShell 中有一些运算符允许我们对管道中的对象流进行排序和查询。当我们运行像 `(Get-SPEnterpriseSearchService).jobdefinitions` 这样的 cmdlet 时，它会返回管道中的一个对象流。我们可以使用 `Where-Object` cmdlet（其别名是 `?` 标记）来查询名称字段，如下所示：

```
(Get-SPEnterpriseSearchService).jobdefinitions | ? {$_.Name -like "Software quality metrics*"}
```

在图 2-9 中，我们看到了这段代码的实际效果，并且日期显示为作业从未运行的原因是，该作业是每周运行一次，并且设置为周六才运行。因此，对于这个刚刚搭建的服务器场来说，显示“从未运行”的日期是合理的。每当你看到 `1/1/0001 12:00:00 AM`，这表示该作业尚未运行。

![A449972_1_En_2_Fig9_HTML.jpg](img/A449972_1_En_2_Fig9_HTML.jpg)

图 2-9.

尚未运行的每周作业

这里的关键要点是，PowerShell 是一个非常出色的故障排除工具，并且要明白我们并未涵盖所有关于 PowerShell 需要学习的内容。网上有一些非常好的资源，也有一些关于 PowerShell 的优秀书籍。Don Jones 的《PowerShell in a Month of Lunches》是一系列很棒的 YouTube 视频，你可以按顺序观看。诚然，这些视频没有涉及 SharePoint 领域内的任何内容，但它们涵盖了许多我们未曾深入探讨的知识。

另一个关键要点是，任何给定的对象内部通常都有更多属性等待你去发现。以 `Get-SPEnterpriseSearchService` cmdlet 为例，它的属性远不止六个。如果你将其通过管道传递给 `Get-Member`，你就会知道它拥有的属性远多于默认显示的六个。

事实上，当使用 PowerShell 作为故障排除工具时，`Get-Member` 是你最好的朋友。你可以将任何 cmdlet 通过管道传递给 `Get-Member` cmdlet，以发现各种信息。请确保包含所有必需的参数，除非你希望像图 2-10 中那样被提示输入参数。

![A449972_1_En_2_Fig10_HTML.jpg](img/A449972_1_En_2_Fig10_HTML.jpg)

图 2-10.

有时参数是必需的

通常，cmdlet 都有必需的参数。幸运的是，PowerShell 内置了帮助系统。就像 `Get-Member` cmdlet 一样，`Get-Help` cmdlet 可以与任何 cmdlet 配合使用。唯一的区别是，你不需要将寻求帮助的 cmdlet 通过管道传递给 `Get-Help` cmdlet。相反，你只需直接运行 `Get-Help` cmdlet，并跟上你想要获取帮助的 cmdlet 名称即可。例如，如果你想获取关于 `Get-SPWebApplication` cmdlet 的帮助，你只需输入：

```
Get-Help Get-SPWebApplication
```

接下来，PowerShell 会输出 `Get-SPWebApplication` 的基本帮助信息。图 2-11 显示了 `Get-Help Get-SPWebApplication` 这个单行命令的输出结果。

![A449972_1_En_2_Fig11_HTML.jpg](img/A449972_1_En_2_Fig11_HTML.jpg)

图 2-11.

获取 cmdlet 的帮助信息

查看语法后，我们可以立即判断出 `–Identity` 参数所需的数据并非必需，甚至 `–Identity` 参数本身也不是必需的。我们还可以看到其余参数并非必需，而是可选的。同时我们也能判断出，如果使用了任一可选参数，则其后必须跟一个强制值。例如，请注意 `–Identity` 参数周围有方括号，像这样：`[-Identity]`。这意味着该参数是可选的，而数据类型和参数名称周围的下一组方括号则告诉我们，该数据类型的值也是可选的。`Identity` 参数所接受的数据类型值称为 `SPWebApplicationPipeBind`。这表示你可以通过管道方法将此值传递给其他 cmdlet。

在图 2-11 的底部，我们可以使用一些通用参数，例如 `–examples`、`–detailed` 和 `–full`。当我们运行 `Get-Help Get-SPWebApplication –full` 时，我们选择省略所有参数，仅使用 `Get-Help` 命令的通用参数 `-full`。结果显示屏幕上显示了更多信息。

## 避免滚动截断

滚动截断并非指信息滚动到 SharePoint 管理 Shell 之外丢失的正式术语。有时，PowerShell 单行命令的结果会超过管理 Shell 窗口缓冲区允许的默认 300 行。这就是修改该值的好理由。在图 2-12 中，你可以看到我们右键单击了 PowerShell 窗口的标题栏，向下滚动到“默认值”，然后导航到“控制台窗口属性”的“布局”选项卡。缓冲区默认设置为 300 行。

![A449972_1_En_2_Fig12_HTML.jpg](img/A449972_1_En_2_Fig12_HTML.jpg)

图 2-12.

300 行

在我们把缓冲区修改为一个更大的数值后——比如设为 3000 到 5000 行，无法避免滚动截断的问题应该基本消失。我说“基本”是因为即使有 5000 行，仍然有许多 PowerShell 单行命令的输出会超出此缓冲区范围。例如，如果你从 `C:\` 驱动器的根目录运行 `Get-ChildItem –recurse`，这仍然会受到缓冲区限制。在图 2-13 中，我们可以看到增加缓冲区大小的修改。

![A449972_1_En_2_Fig13_HTML.jpg](img/A449972_1_En_2_Fig13_HTML.jpg)

图 2-13.

5000 行

既然我们已经基本解决了 cmdlet 输出滚动出屏幕的问题，接下来让我们使从命令行复制粘贴信息变得更容易。你是否曾好奇，为什么在某些服务器上，你可以直接点击、拖动并选择你想要复制的部分，而无需通过菜单系统？之所以能做到这一点，是因为一个叫做**快速编辑模式**的功能。如果你再次右键单击标题栏，选择“默认值”；然后你可以勾选“快速编辑”复选框。在你为“默认设置”或“属性设置”完成此操作后，再为另一个设置也执行相同操作。只需右键单击标题栏，点击“默认值”，然后在“选项”选项卡中，点击“快速编辑”，如图 2-14 所示。

![A449972_1_En_2_Fig14_HTML.jpg](img/A449972_1_En_2_Fig14_HTML.jpg)

图 2-14.

快速编辑模式

启用快速编辑模式并将缓冲区设置为 5000 行后，你应该可以应对大多数任务了。在某些情况下，5000 行可能仍然不够。我不建议将其增加得过高，因为此缓冲区存在于内存中，除非你拥有大量可用内存。相反，你可以使用 `out-file` cmdlet 将输出推送到一个文件中。

## 枚举网站

有时，当你审计一个新环境时，或者你的老板问你 SharePoint 场中有多少个网站时，你很可能会庆幸自己增加了缓冲区，并会感激能够轻松复制结果的能力。它也可能是使用 `out-file` cmdlet 的绝佳候选。

你可以使用 PowerShell 从场中所有 Web 应用程序的所有不同网站集中获取所有网站和子网站。如果你注意到了，我是故意倒着说的。因为你的老板可能分不清他的页面和网站集。另一种理解方式是，在你的老板看来，网站集和子网站或子 Web 可能是同义词，并且与 Web 应用程序没有区别。这与事实相去甚远。在对 SharePoint 进行故障排除时，理解网站拓扑的堆叠顺序非常重要。

Web 应用程序容纳众多数据库。网站集只能跨越一个数据库，并且它们被容纳在数据库内部。数据库可以容纳众多网站集。网站集可以拥有成千上万个网站和子网站。既然如此，这里有一个单行命令，可以让你枚举场中的所有网站：

```
Get-SPWebApplication | Get-SPSite –Limit All | Get-SPWeb –Limit All | FT URL –auto –wrap | Out-File c:\TroubleShooting\AllSites.txt
```

使用 `–auto` 和 `–wrap` 的原因是为了告诉 PowerShell 不要截断任何内容，如果需要，只需换行到下一行。使用 `Out-File` cmdlet 是为了预防网站 URL 超过 5000 行的情况。

我们已经快速浏览了一些 PowerShell 概念，并了解了如何利用 PowerShell 查询对象模型并从中获取 GUI 中不可用的信息。让我们来看一些用于构建场的脚本，以及一种通过消除在每个服务器上下载二进制文件的需要来加快构建时间的方法。

如果你使用脱机安装方法，可以减少先决条件安装程序所需的时间。你可以手动将先决条件文件下载到网络共享，或者使用 PowerShell 脚本下载文件。

Craig Lussier 编写了一套很棒的脚本，使得执行 2013 先决条件的脱机安装变得更加容易。你可以在 [`https://gallery.technet.microsoft.com/DownloadInstall-SharePoint-e6df9eb8`](https://gallery.technet.microsoft.com/DownloadInstall-SharePoint-e6df9eb8) 获取 SharePoint 2013 脱机先决条件安装脚本的副本。该网站上有关于如何使用 Craig 脚本的说明。本质上，该过程归结为运行三个不同的脚本。其中一个脚本执行在服务器上获取 Windows 功能的步骤，另一个脚本将先决条件下载到你指定的文件夹。最后，还有一个脚本启动 `prerequisiteinstaller.exe`。这些脚本假设你正在使用运行 Windows Server 2012 R2 的服务器。关键是确保为脚本提供正确的位置。确保为先决条件下载脚本提供图 2-16 所示的位置，并确保为安装程序脚本提供图 2-15 所示的位置。

如果你想以比使用下载脚本更手动的方式执行脱机安装，可以在具有互联网连接的机器上从互联网下载每个先决条件。2013 先决条件可在以下位置下载：

*   Microsoft SQL Server 2008 R2 SP1 Native Client：[`http://download.microsoft.com/download/9/1/3/9138773A-505D-43E2-AC08-9A77E1E0490B/1033/x64/sqlncli.msi`](http://download.microsoft.com/download/9/1/3/9138773A-505D-43E2-AC08-9A77E1E0490B/1033/x64/sqlncli.msi)

*   Microsoft Sync Framework Runtime v1.0 SP1 (x64)：[`http://download.microsoft.com/download/E/0/0/E0060D8F-2354-4871-9596-DC78538799CC/Synchronization.msi`](http://download.microsoft.com/download/E/0/0/E0060D8F-2354-4871-9596-DC78538799CC/Synchronization.msi)

*   Windows Server App Fabric：[`http://download.microsoft.com/download/A/6/7/A678AB47-496B-4907-B3D4-0A2D280A13C0/WindowsServerAppFabricSetup_x64.exe`](http://download.microsoft.com/download/A/6/7/A678AB47-496B-4907-B3D4-0A2D280A13C0/WindowsServerAppFabricSetup_x64.exe)

*   Microsoft AppFabric 1.1 for Windows Server 累积更新包 1 (KB2671763)：[`http://download.microsoft.com/download/7/B/5/7B51D8D1-20FD-4BF0-87C7-4714F5A1C313/AppFabric1.1-RTM-KB2671763-x64-ENU.exe`](http://download.microsoft.com/download/7/B/5/7B51D8D1-20FD-4BF0-87C7-4714F5A1C313/AppFabric1.1-RTM-KB2671763-x64-ENU.exe)

*   Windows Identity Foundation (KB974405)：[`http://download.microsoft.com/download/D/7/2/D72FD747-69B6-40B7-875B-C2B40A6B2BDD/Windows6.1-KB974405-x64.msu`](http://download.microsoft.com/download/D/7/2/D72FD747-69B6-40B7-875B-C2B40A6B2BDD/Windows6.1-KB974405-x64.msu)

*   Microsoft Identity Extensions：[`http://download.microsoft.com/download/0/1/D/01D06854-CA0C-46F1-ADBA-EBF86010DCC6/rtm/MicrosoftIdentityExtensions-64.msi`](http://download.microsoft.com/download/0/1/D/01D06854-CA0C-46F1-ADBA-EBF86010DCC6/rtm/MicrosoftIdentityExtensions-64.msi)

*   Microsoft Information Protection and Control Client：[`http://download.microsoft.com/download/9/1/D/91DA8796-BE1D-46AF-8489-663AB7811517/setup_msipc_x64.msi`](http://download.microsoft.com/download/9/1/D/91DA8796-BE1D-46AF-8489-663AB7811517/setup_msipc_x64.msi)

*   Microsoft WCF Data Services 5.0：[`http://download.microsoft.com/download/8/F/9/8F93DBBD-896B-4760-AC81-646F61363A6D/WcfDataServices.exe`](http://download.microsoft.com/download/8/F/9/8F93DBBD-896B-4760-AC81-646F61363A6D/WcfDataServices.exe)

*   Microsoft WCF Data Services 5.6（将此下载文件重命名为 `WcfDataServices56.exe`）：[`http://download.microsoft.com/download/1/C/A/1CAA41C7-88B9-42D6-9E11-3C655656DAB1/WcfDataServices.exe`](http://download.microsoft.com/download/1/C/A/1CAA41C7-88B9-42D6-9E11-3C655656DAB1/WcfDataServices.exe)

如果你没有使用 Craig Lussier 的脚本，那么在下载完所有先决条件后，你可以使用 SharePoint 介质并按照以下步骤将其安装到 SharePoint 2013 上：

### 步骤 1

首先，确保 Windows Server 介质位于 `-Source` 参数指定的位置，并且源位置参数指向你系统上的正确文件夹，否则请在脚本中更新此参数，使其指向你环境中的相应位置。例如，在我的服务器上，Windows CD 被挂载到了 `E:\` 驱动器，这意味着并行文件夹位于 `sources` 文件夹内的 `E:\sources\sxs` 路径下。

然后，一旦你为步骤 1 准备好了路径，就执行以下两行代码：

```
Import-Module ServerManager
Add-WindowsFeature Net-Framework-Features,Web-Server,Web-WebServer,Web-Common-Http,Web-Static-Content,Web-Default-Doc,Web-Dir-Browsing,Web-Http-Errors,Web-App-Dev,Web-Asp-Net,Web-Net-Ext,Web-ISAPI-Ext,Web-ISAPI-Filter,Web-Health,Web-Http-Logging,Web-Log-Libraries,Web-Request-Monitor,Web-Http-Tracing,Web-Security,Web-Basic-Auth,Web-Windows-Auth,Web-Filtering,Web-Digest-Auth,Web-Performance,Web-Stat-Compression,Web-Dyn-Compression,Web-Mgmt-Tools,Web-Mgmt-Console,Web-Mgmt-Compat,Web-Metabase,Application-Server,AS-Web-Support,AS-TCP-Port-Sharing,AS-WAS-Support, AS-HTTP-Activation,AS-TCP-Activation,AS-Named-Pipes,AS-Net-Framework,WAS,WAS-Process-Model,WAS-NET-Environment,WAS-Config-APIs,Web-Lgcy-Scripting,Windows-Identity-Foundation,Server-Media-Foundation,Xps-Viewer -Source E:\sources\sxs
```

根据你在运行步骤 1 之前服务器的状态，系统可能会提示你重新启动，也可能不会。即使没有提示，也请重新启动。服务器重新上线后，对场中除 SQL 服务器之外的其余服务器重复步骤 1。

### 步骤 2

确保 `$SharePoint2013Path` 变量指向你服务器上的正确位置。该位置如图 2-15 所示。

![A449972_1_En_2_Fig15_HTML.jpg](img/A449972_1_En_2_Fig15_HTML.jpg)

图 2-15.

SharePoint 二进制文件的位置

在运行步骤 2 之前，请确保所有先决条件都已下载并保存在 `PrerequisiteInstallerFiles` 文件夹中，该文件夹位于存放 SharePoint 二进制文件的文件夹内。图 2-16 显示了文件系统中用于存储先决条件的位置。

![A449972_1_En_2_Fig16_HTML.jpg](img/A449972_1_En_2_Fig16_HTML.jpg)

图 2-16.

SharePoint 先决条件有自己的文件夹

在确认你已指向包含 SharePoint 二进制文件的目录，并且先决条件文件夹中已存放所有先决条件安装程序文件后，你就可以运行步骤 2 了。要运行步骤 2，只需将以下两行代码复制并粘贴到 SharePoint 管理 Shell 中即可。

```
$SharePoint2013Path = "C:\AutoSPInstaller\SP\2013\SharePoint"
Start-Process "$SharePoint2013Path\PrerequisiteInstaller.exe" –ArgumentList "/SQLNCli:$SharePoint2013Path\PrerequisiteInstallerFiles\sqlncli.msi /IDFX:$SharePoint2013Path\PrerequisiteInstallerFiles\Windows6.1-KB974405-x64.msu /IDFX11:$SharePoint2013Path\PrerequisiteInstallerFiles\MicrosoftIdentityExtensions-64.msi /Sync:$SharePoint2013Path\PrerequisiteInstallerFiles\Synchronization.msi /AppFabric:$SharePoint2013Path\PrerequisiteInstallerFiles\WindowsServerAppFabricSetup_x64.exe /KB2671763:$SharePoint2013Path\PrerequisiteInstallerFiles\AppFabric1.1-RTM-KB2671763-x64-ENU.exe /MSIPCClient:$SharePoint2013Path\PrerequisiteInstallerFiles\setup_msipc_x64.msi /WCFDataServices:$SharePoint2013Path\PrerequisiteInstallerFiles\WcfDataServices.exe /WCFDataServices56:$SharePoint2013Path\PrerequisiteInstallerFiles\WcfDataServices56.exe"
```

完成步骤 2 后，先决条件即安装完毕。如果你要使用 PowerShell 构建场，就可以运行 `setup.exe` 文件了。如果你使用的是 AutoSPInstaller，为了节省时间，你可以在每台服务器上运行 `setup.exe` 文件。如果你忘记了某台服务器，AutoSPInstaller 会自动运行安装程序。

运行安装程序非常简单：右键单击该文件，选择“以管理员身份运行”，然后在提示时提供 SharePoint 许可证密钥，并做出一些其他选择，例如你要构建的场类型和文件位置。你可以理解为什么像 AutoSPInstaller 这样的自动化流程能够提供更标准化的构建，并奠定更坚实的基础，从而减少手动偏离标准构建的空间。

## 用于创建管理中心网站的 PowerShell 脚本

用于创建配置数据库以及存放管理中心网站及其内容的数据库的命令行相当直接。请逐行阅读代码，阅读完毕后，我们将讨论每个部分的具体作用。你在此处看到的代码应放入一个 `ps1` 文件中，并从 SharePoint 命令行管理程序运行，如下所示。

```
Set-ExecutionPolicy Unrestricted
Add-PSSnapin microsoft.sharepoint.powershell -ErrorAction SilentlyContinue
Write-Host "当提示输入凭据时，请向 SharePoint 提供场帐户，而不是您登录时使用的安装帐户，然后提供通行短语，注意：如果通行短语已嵌入脚本中，则不会提示您输入" -ForegroundColor green
New-SPConfigurationDatabase -DatabaseName 2013_SharePoint_Config -DatabaseServer SharePointAlias -Passphrase (ConvertTo-SecureString "1Qaz2Wsx3Edc4Rfv"
-AsPlainText -Force) -FarmCredentials (Get-Credential) -AdministrationContentDatabaseName 2013_SharePoint_CentralAdmin_Content -SkipRegisterAsDistributedCacheHost
$CAPort = 5000
$CAAuth = "NTLM"
Install-SPHelpCollection -All
Initialize-SPResourceSecurity
Install-SPService
Install-SPFeature -AllExistingFeatures
New-SPCentralAdministration -Port $CAPort -WindowsAuthProvider $CAAuth
Install-SPApplicationContent
New-ItemProperty HKLM:\System\CurrentControlSet\Control\Lsa -Name "DisableLoopbackCheck" -value "1" -PropertyType dword
## 注意：您的域中可能没有 SCP，因此您可能需要排除以下两行 ##
$ServiceConnectionPoint = get-SPTopologyServiceApplication | select URI
Set-SPFarmConfig -ServiceConnectionPointBindingInformation $ServiceConnectionPoint -Confirm: $False
Write-Host "在继续运行 2013Install 脚本之前，请确保已为服务应用程序和 Web 内容注册了托管帐户" –ForegroundColor Green -BackgroundColor Yellow
```

此代码示例使用 SharePoint SQL 的别名创建了一个 2013 场；如果别名未就位，代码会失败并显示各种红色错误信息。如果您要创建 SharePoint 2010 场，只需移除 `–SkipRegisterAsDistributedCacheHost` 参数即可。

在良好的构建中，关键设置之一是 **SQL 别名**。采用此最佳实践的原因非常简单：它使得整个场具有可移植性。例如，如果 SQL 服务器遭遇“虚拟心脏病发作”而变成“地上一个冒烟的洞”，使用别名创建场将允许您将 SQL 数据库登录名转移到新的 SQL 服务器，将数据库文件移动到新的 SQL 服务器，并开始 SharePoint 操作。相反，如果您没有使用 SQL 别名，则只能重新附加内容数据库和少数 SharePoint 服务应用程序。换句话说，没有别名，您将面临众所周知的“是时候重建了”的困境。

基本上有两种创建 SQL 别名的方法。当您使用 AutoSPInstaller 创建场时，脚本会通过 PowerShell 自动为您创建 SQL 别名。如果您打算使用手动 PowerShell 脚本创建场，则必须在运行创建配置数据库和管理中心网站的脚本之前创建此别名。或者，您必须在创建数据库之前，在脚本中包含创建别名的脚本。创建别名所需的数据只有：别名名称、数据库服务器名称，如果使用命名实例，则还需要命名实例的名称以及任何非标准端口。

您可以添加这段 PowerShell 代码来创建 SQL 别名，也可以手动创建。我们将在本章末尾的练习中探讨如何手动创建别名。此脚本在服务器上创建一个 64 位和一个 32 位的 SQL 别名。在运行 `psconfig` 创建配置数据库之前，请在 SharePoint 场中的所有服务器上运行此脚本，或者使用 `clicong.exe` 实用程序手动创建别名。


```
$SQLAlias = "SQLALIASNAME"
$sqlserver = "SQLservername\instancename,1433"
Write-Host "正在创建 x64 SQL 别名"
New-Item -path HKLM:SOFTWARE\Microsoft\MSSQLServer\Client\ConnectTo
New-ItemProperty HKLM:SOFTWARE\Microsoft\MSSQLServer\Client\ConnectTo -name $SQLAlias -propertytype String -value "DBMSSOCN,$sqlserver"
Write-Host "正在创建 32bit SQL 别名"
New-Item -path HKLM:SOFTWARE\Wow6432Node\Microsoft\MSSQLServer\Client\ConnectTo
Write-Host "已在服务器上配置 SQL 别名"
New-ItemProperty HKLM:SOFTWARE\Wow6432Node\Microsoft\MSSQLServer\Client\ConnectTo -name $SQLAlias -propertytype String -value "DBMSSOCN,$sqlserver"
```

创建 SQL 别名的脚本，其原始形式假设您正在特定端口上使用命名实例。示例代码假设使用默认的 SQL 端口 `1433`。您可以根据环境需要更新此设置：如果使用静态自定义端口，则更改端口号；或者移除命名实例。如果使用动态自定义端口，则移除逗号和端口号 - `,1433`。如果使用默认实例，则省略实例名称，只包含 `SQLServerName`。

当您运行脚本时，如果注册表位置已存在于您的服务器上，输出中可能会出现一些“红色呕吐物”，您可以安全地忽略该消息。该消息类似于以下内容：

```
New-Item : 此路径下已存在一个键
At line:1 char:9
+ New-Item <<<< -path HKLM:SOFTWARE\Microsoft\MSSQLServer\Client\ConnectTo
+ CategoryInfo     : ResourceExists: (Microsoft.Power...RegistryWrapper:RegistryWrapper) [New-Item], IOException  + FullyQualifiedErrorId : System.IO.IOException,Microsoft.PowerShell.Commands.NewItemCommand
```

这是因为脚本中没有内置任何 `try catch` 逻辑，而且由于这不是一本关于 PowerShell 脚本编写的书，而是一本关于故障排除的书，我们不会讨论如何开发 `try catch` 逻辑。此错误消息只是 PowerShell 在说：“我没有创建注册表位置，因为它已经存在了。” 在使用 PowerShell 进行故障排除时，学会理解它在“吐红”时想要表达的意思非常重要。

好了，既然我们已经配置好了 SQL 别名，让我们简要讨论一下我们看到这个管理中心脚本对系统做了什么。讨论此问题的目的是为了加深您对 PowerShell 以及使用 PowerShell 创建场的理解。这些知识有助于故障排除；因为当出现问题时，您有可以对比的基准，并且由于您的构建是标准化的，更容易看出哪里出现了偏差。困难的部分在于确定它们为何出现偏差。

如果您已经是使用 PowerShell 和/或 `AutoSPInstaller` 创建场的大师，那么您应该跳到标题为“组件服务”的部分。

第一行告诉 PowerShell 将服务器上的执行策略设置为不受限制。这是必需的，因为此脚本未使用受信任的证书进行签名。如果需要，您可以在完成后将执行策略设置回 `RemoteSigned`。不过，这很麻烦，因为您可能会发现自己需要将策略设置为不受限制才能运行其他脚本。

```
Set-ExecutionPolicy Unrestricted
```

下一行通过将普通的管理 PowerShell 会话转换为管理 SharePoint 命令行管理程序会话，将 SharePoint 二进制文件引入游戏。

```
Add-PSSnapin microsoft.sharepoint.powershell -ErrorAction SilentlyContinue
```

当你运行此命令时，需要将所有代码放入一个文本文件中，然后将该文本文件重命名为扩展名为 `ps1` 的文件。接着，通过导航到存储该文件的目录并调用 `ps1` 文件来执行代码。例如，你可以输入类似以下内容来导航到目录：

```
Cd "C:\directory\"
```

然后，要运行该命令，只需调用 PowerShell 文件。假设你将其命名为 `centralAdmin.ps1`，可以像这样调用它：

```
C:\directory\>  .\centralAdmin.ps1
```

下一行的目的仅仅是在 SharePoint 管理 Shell 窗口中提供一些反馈文本，并使用绿色文本配合正常窗口背景色来显示该反馈。

```
Write-Host "当提示输入凭据时，请向 SharePoint 提供场帐户，而不是你登录时使用的安装帐户，然后提供通行短语。注意：如果通行短语已嵌入脚本中，则不会提示你输入。" -ForegroundColor green
```

`New-SPConfigurationDatabase` 会为具有特定名称的新场创建一个新的配置数据库。它将场通行短语设置为 `1Qaz2Wsx3Edc4Rfv`，然后提示管理员输入场帐户的凭据，因此此方法不如 `AutoSPInstaller` 那样自动化。`AutoSPInstaller` 不会提示你输入场帐户密码，因为你已经将密码输入到了 `AutoSPInstaller` 使用的 XML 文件中。当指定了管理内容数据库名称参数时，此 `cmdlet` 会生成管理中心内容数据库。

```
New-SPConfigurationDatabase -DatabaseName 2013_SharePoint_Config -DatabaseServer SharePointAlias -Passphrase (ConvertTo-SecureString "1Qaz2Wsx3Edc4Rfv"
-AsPlainText -Force) -FarmCredentials (Get-Credential) -AdministrationContentDatabaseName 2013_SharePoint_CentralAdmin_Content –SkipRegisterAsDistributedCacheHost
```

在接下来的两行中，我们设置了管理中心站点运行的端口号，并设置了身份验证提供程序。

```
$CAPort = 5000
$CAAuth = "NTLM"
```

与所有 PowerShell `cmdlet` 一样，`get-help` `cmdlet` 会显示以下每一行的详细信息。`Install-SPHelpCollection` `cmdlet` 会在你的场中安装帮助网站集文件。

```
Install-SPHelpCollection -All
```

我们已经知道，下一行会强制执行所有资源的安全性，包括文件、文件夹和注册表项。

```
Initialize-SPResourceSecurity
```

关于下一行，`get-help` `cmdlet` 是这样描述的：“`Install-SPService` `cmdlet` 会在场上安装并可选地预配服务。此 `cmdlet` 会安装本地服务器计算机上注册表中指定的所有服务、服务实例和服务代理。在你构建用于安装和部署 SharePoint 场或安装自定义开发服务的脚本中使用此 `cmdlet`。” – PowerShell `get-help Install-SPService`

```
Install-SPService
```

`Install-SPFeature –AllExistingFeatures` 会指示 SharePoint 场安装文件系统中存在于 `14`、`15` 或 `16` 配置单元中的所有功能，具体取决于你安装的 SharePoint 版本。如果你是开发人员，绝对应该运行 `get-help Install-SPFeature`，以便了解此 `cmdlet` 的开发能力。在初始构建期间，此行会安装所有存在的功能。

```
Install-SPFeature –AllExistingFeatures
```

新的管理中心 `cmdlet` 会创建管理中心 Web 应用程序，并且它知道将其存储到之前创建的管理中心内容数据库中，因为配置数据库知道 Web 应用程序应将其网站存储在哪里。此 `cmdlet` 会在我们选择的端口上运行管理中心站点，并使用 `NTLM` 作为身份验证协议。

```
New-SPCentralAdministration -Port $CAPort -WindowsAuthProvider $CAAuth
```

下一行会将共享应用程序数据复制到 Web 应用程序文件夹中。

```
Install-SPApplicationContent
```


以下行尝试创建 `DisableLoopbackCheck` 注册表值。稍后我会对此进行更多说明。如果你第二次运行此脚本，此行会生成“红线”，或者我喜欢称之为“红色呕吐物”，因为它不会检查注册表项是否存在；如果该项确实存在，红色呕吐物只会显示无法创建该属性，因为它已存在，或类似的信息。

```
New-ItemProperty HKLM:\System\CurrentControlSet\Control\Lsa -Name "DisableLoopbackCheck" -value "1" -PropertyType dword
```

以下行只是一个 PowerShell 注释，并非必需。

```
## 注意：你的域中可能没有 SCP，因此你可能需要排除以下两行 ##
```

接下来的两行会尝试设置服务连接点数据（如果你已为 SharePoint 创建了 SCP）。如果你尚未创建 SCP，该行会告诉你无法创建。

```
$ServiceConnectionPoint = get-SPTopologyServiceApplication | select URI
Set-SPFarmConfig -ServiceConnectionPointBindingInformation $ServiceConnectionPoint -Confirm: $False
```

最后一行提醒执行半自动化安装的管理员，在运行安装脚本之前，需要为 SharePoint 服务应用程序应用程序池以及用于内容应用程序应用程序池的服务帐户注册托管帐户。

`Write-Host “在继续运行 2013Install 脚本之前，请确保为服务应用程序和 Web 内容注册托管帐户” –ForegroundColor Green -BackgroundColor Yellow` 上述 PowerShell 用于显示一条关于创建托管帐户的消息。

如果你选择使用 `AutoSPInstaller`，则非标准化的空间会小得多。也就是说，当你使用这些需要一些配置的半手动 PowerShell 脚本进行安装时，标准化起来不如使用 `AutoSPInstaller` 那么容易。当我们讨论用于在共享托管服务应用程序池中安装各种 SharePoint 服务应用程序的 PowerShell 时，你会真正明白我的意思。

## 用于创建服务应用程序的 PowerShell 脚本

用于创建 SharePoint 服务应用程序的 PowerShell 脚本是我们实现最小权限的基础。它会在 IIS 中创建一个应用程序池来容纳非搜索服务应用程序，并为搜索创建一个应用程序池。每个应用程序池都在一个非管理用户帐户下运行，该帐户不是任何本地管理组的成员。创建服务应用程序的过程会将这些帐户添加到 `IIS_IUSRS`、`Performance Monitor Users` 和 `WSS_WPG` 本地安全组。

用于创建服务应用程序的脚本比用于创建配置数据库和管理中心内容数据库的脚本要长得多。由于配置数据库控制着 SharePoint 中的各种事物，并且是地球上任何 SharePoint 场中的第一个数据库，因此如果配置数据库和管理中心站点未预配且未联机，则用于创建服务应用程序的脚本将无法工作，这不足为奇。

请逐行阅读此用于 SharePoint 2010 的脚本，如果其中某些内容没有意义，或者你不确定每个部分的作用，请不要担心，因为我们接下来会进一步详细讨论每个部分。

```powershell
#####################################################
# 此脚本复制了 SharePoint 产品配置向导中的大部分功能，但**不包括**用户配置文件服务
#####################################################

Add-PSSnapin Microsoft.SharePoint.PowerShell -erroraction SilentlyContinue

## 您可能需要更改的设置 ##
$databaseServerName = "SharePointSQL" #假设您使用的是通过 cliconfg.exe 配置的 SQL 别名
$searchServerName = "2010APP" #将运行管理中心的前端服务器，即您当前所在的服务器
$saAppPoolName = "SharePoint Hosted Services"
$appPoolUserName = "Contoso\2010svcapps" #这是服务应用程序池帐户，不是用于计时器和中心管理的场管理员帐户，有时称为场帐户，也不是安装帐户
$ssaAppPoolName = "SharePoint Search Service Application Pool"
$SearchappPoolUserName = "Contoso\2010Search"

## 服务应用程序服务名称 ##
$accesssSAName = "Access Services"
$bcsSAName = "Business Data Connectivity Service"
$excelSAName = "Excel Services Application"
$metadataSAName = "Managed Metadata Web Service"
$performancePointSAName = "PerformancePoint Service"
$searchSAName = "SharePoint Server Search"
$stateSAName = "State Service"
$secureStoreSAName = "Secure Store Service"
$usageSAName = "Usage and Health Data Collection Service"
$visioSAName = "Visio Graphics Service"
$WebAnalyticsSAName = "Web Analytics Service"
$WordAutomationSAName = "Word Automation Services"

$saAppPool = Get-SPServiceApplicationPool -Identity $saAppPoolName -EA 0
if($saAppPool -eq $null)
{
    Write-Host "正在创建服务应用程序池..."
    $appPoolAccount = Get-SPManagedAccount -Identity $appPoolUserName -EA 0
    if($appPoolAccount -eq $null)
    {
        Write-Host "请提供服务帐户的密码..."
        $appPoolCred = Get-Credential $appPoolUserName
        $appPoolAccount = New-SPManagedAccount -Credential $appPoolCred -EA 0
    }
    $appPoolAccount = Get-SPManagedAccount -Identity $appPoolUserName -EA 0
    if($appPoolAccount -eq $null)
    {
        Write-Host "无法创建或找到托管帐户 $appPoolUserName，请确保该帐户存在。"
        Exit -1
    }
    New-SPServiceApplicationPool -Name $saAppPoolName -Account $appPoolAccount -EA 0 > $null
}

Write-Host "正在创建使用情况服务和代理..."
$serviceInstance = Get-SPUsageService
New-SPUsageApplication -Name $usageSAName -DatabaseServer $databaseServerName -DatabaseName "Usage" -UsageService $serviceInstance > $null

Write-Host "正在创建 Access 服务和代理..."
New-SPAccessServiceApplication -Name $accesssSAName -ApplicationPool $saAppPoolName > $null
Get-SPServiceInstance | where-object {$_.TypeName -eq "Access Database Service"} | Start-SPServiceInstance > $null

Write-Host "正在创建 BCS 服务和代理..."
New-SPBusinessDataCatalogServiceApplication -Name $bcsSAName -ApplicationPool $saAppPoolName -DatabaseServer $databaseServerName -DatabaseName "BusinessDataCatalog" > $null
Get-SPServiceInstance | where-object {$_.TypeName -eq "Business Data Connectivity Service"} | Start-SPServiceInstance > $null

Write-Host "正在创建 Excel 服务..."
New-SPExcelServiceApplication -name $excelSAName –ApplicationPool $saAppPoolName > $null
Set-SPExcelFileLocation -Identity "http://" -ExcelServiceApplication $excelSAName -ExternalDataAllowed 2 -WorkbookSizeMax 10 -WarnOnDataRefresh:$true
Get-SPServiceInstance | where-object {$_.TypeName -eq "Excel Calculation Services"} | Start-SPServiceInstance > $null

Write-Host "正在创建元数据服务和代理..."
New-SPMetadataServiceApplication -Name $metadataSAName -ApplicationPool $saAppPoolName -DatabaseServer $databaseServerName -DatabaseName "Metadata" > $null
New-SPMetadataServiceApplicationProxy -Name "$metadataSAName Proxy" -DefaultProxyGroup -ServiceApplication $metadataSAName > $null
Get-SPServiceInstance | where-object {$_.TypeName -eq "Managed Metadata Web Service"} | Start-SPServiceInstance > $null

Write-Host "正在创建 Performance Point 服务和代理..."
New-SPPerformancePointServiceApplication -Name $performancePointSAName -ApplicationPool $saAppPoolName -DatabaseServer $databaseServerName -DatabaseName "PerformancePoint" > $null
New-SPPerformancePointServiceApplicationProxy -Default -Name "$performancePointSAName Proxy" -ServiceApplication $performancePointSAName > $null
Get-SPServiceInstance | where-object {$_.TypeName -eq "PerformancePoint Service"} | Start-SPServiceInstance > $null

##开始搜索
$ssaAppPool = Get-SPServiceApplicationPool -Identity $ssaAppPoolName -EA 0
if($ssaAppPool -eq $null)
{
    Write-Host "正在创建搜索服务应用程序池..."
    $SearchappPoolAccount = Get-SPManagedAccount -Identity $SearchappPoolUserName -EA 0
    if($SearchappPoolAccount -eq $null)
    {
        Write-Host "请提供服务帐户的密码..."
        $ssappPoolCred = Get-Credential $SearchappPoolUserName
        $SearchappPoolAccount = New-SPManagedAccount -Credential $ssappPoolCred -EA 0
    }
    $SearchappPoolAccount = Get-SPManagedAccount -Identity $SearchappPoolUserName -EA 0
    if($appPoolAccount -eq $null)
    {
        Write-Host "无法创建或找到托管帐户 $SearchappPoolUserName，请确保该帐户存在。"
        Exit -1
    }
    New-SPServiceApplicationPool -Name $ssaAppPoolName -Account $SearchappPoolAccount -EA 0 > $null
}

## 搜索特定设置，我们是单服务器场 ##
$searchServerName = (Get-ChildItem env:computername).value
$serviceAppName = "Enterprise Search Services"
$searchDBName = "Search"

Write-Host "正在创建搜索服务和代理..."
Write-Host " 正在启动服务..."
Start-SPEnterpriseSearchServiceInstance $searchServerName
Start-SPEnterpriseSearchQueryAndSiteSettingsServiceInstance $searchServerName

Write-Host " 正在创建搜索应用程序..."
$searchApp = New-SPEnterpriseSearchServiceApplication -Name $searchSAName -ApplicationPool $ssaAppPoolName -DatabaseServer $databaseServerName -DatabaseName $searchDBName
$searchInstance = Get-SPEnterpriseSearchServiceInstance $searchServerName

Write-Host " 正在创建管理组件..."
$searchApp | Get-SPEnterpriseSearchAdministrationComponent | Set-SPEnterpriseSearchAdministrationComponent -SearchServiceInstance $searchInstance

#爬网
Write-Host " 正在创建爬网组件..."
$InitialCrawlTopology = $searchApp | Get-SPEnterpriseSearchCrawlTopology -Active
$CrawlTopology = $searchApp | New-SPEnterpriseSearchCrawlTopology
$CrawlDatabase = (array)[0]
$CrawlComponent = New-SPEnterpriseSearchCrawlComponent -CrawlTopology $CrawlTopology -CrawlDatabase $CrawlDatabase -SearchServiceInstance $searchInstance
$CrawlTopology | Set-SPEnterpriseSearchCrawlTopology -Active
Write-Host -ForegroundColor white " 正在等待旧的爬网拓扑变为非活动状态" -NoNewline
do {write-host -NoNewline .;Start-Sleep 6;} while ($InitialCrawlTopology.State -ne "Inactive")
$InitialCrawlTopology | Remove-SPEnterpriseSearchCrawlTopology -Confirm:$false
Write-Host

#查询
Write-Host " 正在创建查询组件..."
$InitialQueryTopology = $searchApp | Get-SPEnterpriseSearchQueryTopology -Active
$QueryTopology = $searchApp | New-SPEnterpriseSearchQueryTopology -Partitions 1
$IndexPartition= (Get-SPEnterpriseSearchIndexPartition -QueryTopology $QueryTopology)
$QueryComponent = New-SPEnterpriseSearchQuerycomponent -QueryTopology $QueryTopology -IndexPartition $IndexPartition -SearchServiceInstance $searchInstance
$PropertyDatabase = (array)[0]
$IndexPartition | Set-SPEnterpriseSearchIndexPartition -PropertyDatabase $PropertyDatabase
$QueryTopology | Set-SPEnterpriseSearchQueryTopology -Active

Write-Host " 正在创建代理..."
$searchAppProxy = New-SPEnterpriseSearchServiceApplicationProxy -Name "$searchSAName Proxy" -SearchApplication $searchSAName > $null

#####结束搜索

Write-Host "正在创建状态服务和代理..."
New-SPStateServiceDatabase -Name "StateService" -DatabaseServer $databaseServerName | New-SPStateServiceApplication -Name $stateSAName | New-SPStateServiceApplicationProxy -Name "$stateSAName Proxy" -DefaultProxyGroup > $null

Write-Host "正在创建安全存储服务和代理..."
New-SPSecureStoreServiceapplication -Name $secureStoreSAName -Sharing:$false -DatabaseServer $databaseServerName -DatabaseName "SecureStoreServiceApp" -ApplicationPool $saAppPoolName -auditingEnabled:$true -auditlogmaxsize 30 | New-SPSecureStoreServiceApplicationProxy -name "$secureStoreSAName Proxy" -DefaultProxygroup > $null
Get-SPServiceInstance | where-object {$_.TypeName -eq "Secure Store Service"} | Start-SPServiceInstance > $null

Write-Host "正在创建 Visio Graphics 服务和代理..."
New-SPVisioServiceApplication -Name $visioSAName -ApplicationPool $saAppPoolName > $null
New-SPVisioServiceApplicationProxy -Name "$visioSAName Proxy" -ServiceApplication $visioSAName > $null
Get-SPServiceInstance | where-object {$_.TypeName -eq "Visio Graphics Service"} | Start-SPServiceInstance > $null

Write-Host "正在创建 Web Analytics 服务和代理..."
$stagerSubscription = ""
$reportingSubscription = ""
New-SPWebAnalyticsServiceApplication -Name $WebAnalyticsSAName -ApplicationPool $saAppPoolName -ReportingDataRetention 20 -SamplingRate 100 -ListOfReportingDatabases $reportingSubscription -ListOfStagingDatabases $stagerSubscription > $null
New-SPWebAnalyticsServiceApplicationProxy -Name "$WebAnalyticsSAName Proxy" -ServiceApplication $WebAnalyticsSAName > $null
Get-SPServiceInstance | where-object {$_.TypeName -eq "Web Analytics Web Service"} | Start-SPServiceInstance > $null
Get-SPServiceInstance | where-object {$_.TypeName -eq "Web Analytics Data Processing Service"} | Start-SPServiceInstance > $null

Write-Host "正在创建 Word 转换服务和代理..."
New-SPWordConversionServiceApplication -Name $WordAutomationSAName -ApplicationPool $saAppPoolName -DatabaseServer $databaseServerName -DatabaseName "WordAutomation" -Default > $null
Get-SPServiceInstance | where-object {$_.TypeName -eq "Word Automation Services"} | Start-SPServiceInstance > $null

############################################## 脚本结束
#现在继续手动配置您的服务应用程序（例如，用于 Excel Services、Visio Graphics 和 PerformancePoint 的安全存储服务。用于内容类型中心的托管元数据服务）
```

我希望你开始明白为什么使用`AutoSPInstaller`是部署和标准化构建的最佳方式。标准化构建的故障排除原因在于，这样你就能确保每次构建时，服务器场都应按照你的配置进行设置。而且，只要初始配置有文档记录，这种标准化就能为你提供服务器场中任何内容的当前状态比较基准。

让我们先了解这个脚本的初始变量，需要知道的是，脚本中以井号（`#`）开头的任何行都只是注释或说明。脚本中第一个非注释的实际行，使得你可以从常规的管理员 PowerShell 会话中运行此脚本，因为它会将任何管理员 PowerShell 会话转换为 SharePoint 管理 Shell 会话。

```
#####################################################
# 此脚本复制了 SharePoint 产品配置向导中的大部分功能，但**用户配置文件服务**除外#####################################################
Add-PSSnapin Microsoft.SharePoint.PowerShell -erroraction SilentlyContinue
```

接下来的 20 行列出了脚本的大部分变量。你需要根据你的环境修改这些变量，然后在创建服务器场后，应将脚本副本保存在某处作为参考点，以备不时之需。对于`AutoSPInstaller`，你只需要保留一个 XML 文件。

我希望你会发现这些行相当不言自明，它们要求的是 SQL 别名的名称，而不是数据库服务器的实际名称。然后收集应用程序池名称和用于最小权限的用户帐户，接着是每个 SharePoint 服务应用程序的名称。如果你在注意到数据库名称在脚本中是硬编码的后，提出“为什么他不为数据库名称创建变量？”这个问题，那么你已经领先一步了。并且，你已经开始了对这个 SharePoint 脚本的故障排除。

```
## 你可能想要更改的设置 ##
$databaseServerName = "SharePointSQL" #假设你正在使用通过 cliconfg.exe 配置的 SQL 别名
$searchServerName = "2010APP" #将运行管理中心的前端服务器，即你当前所在的服务器
$saAppPoolName = "SharePoint Hosted Services"
$appPoolUserName = "Contoso\2010svcapps" #这是服务应用程序池帐户，不是用于计时器和中心管理的场管理员帐户（有时称为场帐户），也不是安装帐户
$ssaAppPoolName = "SharePoint Search Service Application Pool"
$SearchappPoolUserName = "Contoso\2010Search"
## 服务应用程序服务名称 ##
$accesssSAName = "Access Services"
$bcsSAName = "Business Data Connectivity Service"
$excelSAName = "Excel Services Application"
$metadataSAName = "Managed Metadata Web Service"
$performancePointSAName = "PerformancePoint Service"
$searchSAName = "SharePoint Server Search"
$stateSAName = "State Service"
$secureStoreSAName = "Secure Store Service"
$usageSAName = "Usage and Health Data Collection Service"
$visioSAName = "Visio Graphics Service"
$WebAnalyticsSAName = "Web Analytics Service"
$WordAutomationSAName = "Word Automation Services"
```

从以`$saAppPool=Get-SpServiceApplicationPool …`开头的行开始，一直到以`New-SPServiceApplicationPool`开头并以`> $null`结尾的行，这是一段包含 if then else 逻辑的代码，用于收集要用于服务应用程序池的托管帐户，除非该托管帐户已存在。它还会在检查托管帐户是否存在之前，先查看应用程序池是否已创建；如果找到应用程序池，则继续执行创建使用服务的行。如果找不到应用程序池或托管帐户，它会提示“请提供服务帐户的密码”，并且弹出的凭据窗口中的帐户字段已包含你为此应用程序池使用的帐户（基于你分配给`$appPoolUserName`的值）。如果它没有找到应用程序池，但找到了`$appPoolUserName`变量中提供的托管帐户，则会创建应用程序池并在屏幕上显示“正在创建服务应用程序池...”。

```
$saAppPool = Get-SPServiceApplicationPool -Identity $saAppPoolName -EA 0
if($saAppPool -eq $null)
{
Write-Host "正在创建服务应用程序池..."
$appPoolAccount = Get-SPManagedAccount -Identity $appPoolUserName -EA 0
if($appPoolAccount -eq $null)
{
Write-Host "请提供服务帐户的密码..."
$appPoolCred = Get-Credential $appPoolUserName
$appPoolAccount = New-SPManagedAccount -Credential $appPoolCred -EA 0
}
$appPoolAccount = Get-SPManagedAccount -Identity $appPoolUserName -EA 0
if($appPoolAccount -eq $null)
{
Write-Host "无法创建或找到托管帐户 $appPoolUserName，请确保该帐户存在。"
Exit -1
}
New-SPServiceApplicationPool -Name $saAppPoolName -Account $appPoolAccount -EA 0 > $null
}
```

接下来的三行创建了使用应用程序及其名为 Usage 的数据库。这是脚本中本应使用变量而非硬编码会更好的地方之一。原因是为了在不同环境之间实现可移植性。换句话说，如果我们想将此脚本用于其他服务器场，并且希望其他服务器场使用不同的数据库名称，我们就必须仔细检查脚本，查找`–DatabaseName`参数。

如果脚本为数据库使用了变量，那么脚本顶部的变量部分会更长；但这将允许在一个地方进行更改，而无需通篇查找脚本。

在脚本向屏幕显示“正在创建使用服务和代理...”之后，它会使用分配给`$usageSAName`的值创建一个新的服务应用程序，并在由 SQL 别名表示的数据库服务器上创建一个数据库。

```
Write-Host "正在创建使用服务和代理..."
$serviceInstance = Get-SPUsageService
New-SPUsageApplication -Name $usageSAName -DatabaseServer $databaseServerName -DatabaseName "Usage" -UsageService $serviceInstance > $null
```

接下来，脚本创建 Access 服务应用程序，然后启动 Access 数据库服务。Access 数据库服务的 TypeName 属性不应更改，因为它是系统名称，并且出于这个原因是硬编码的，因此它在不同构建之间或任何时候都不会被更改。我不会一直说脚本会向屏幕写入内容，但每次你看到 write-host 行时，它确实会向屏幕写入内容。

```
Write-Host "正在创建 Access 服务和代理..."
New-SPAccessServiceApplication -Name $accesssSAName -ApplicationPool $saAppPoolName > $null
Get-SPServiceInstance | where-object {$_.TypeName -eq "Access Database Service"} | Start-SPServiceInstance > $null
```

创建访问服务应用程序后，系统会创建业务连接服务 (BCS) 应用程序及其数据库，然后启动 BCS 服务。每次你看到此脚本中将`Get-SPServiceInstance`通过管道传递给`where-object` cmdlet 时，你都会注意到，服务的精确系统名称被用来标识要将哪个服务通过管道传递给`start-spserviceinstance`。每行后面的`>$null`告诉脚本等待服务启动。

```
Write-Host "Creating BCS Service and Proxy..."
New-SPBusinessDataCatalogServiceApplication -Name $bcsSAName -ApplicationPool $saAppPoolName -DatabaseServer $databaseServerName -DatabaseName "BusinessDataCatalog" > $null
Get-SPServiceInstance | where-object {$_.TypeName -eq "Business Data Connectivity Service"} | Start-SPServiceInstance > $null
```

BCS 上线后，脚本会创建 Excel 服务应用程序并启动它。那么，这在故障排除中为何重要呢？好吧，如果你周一上班时发现 Excel 服务无法正常工作，然后着手调查问题，却发现你的服务器场中不再有 Excel 服务应用程序；但现在有一个名为 Xcel 服务应用程序的服务。借助标准化的构建和已记录的脚本，你就知道有人创建了一个新的服务应用程序，并且可能已移除或孤立了你原来的服务应用程序。

```
Write-Host "Creating Excel Service..."
New-SPExcelServiceApplication -name $excelSAName –ApplicationPool $saAppPoolName > $null
Set-SPExcelFileLocation -Identity "http://" -ExcelServiceApplication $excelSAName -ExternalDataAllowed 2 -WorkbookSizeMax 10 -WarnOnDataRefresh:$true
Get-SPServiceInstance | where-object {$_.TypeName -eq "Excel Calculation Services"} | Start-SPServiceInstance > $null
```

Excel Services 上线并托管在 IIS 中的 SharePoint 托管服务应用程序池内之后，脚本会创建托管元数据服务应用程序。与没有数据库的 Excel Services 应用程序不同，创建服务应用程序的托管元数据服务应用程序 cmdlet 也会创建数据库。

然后，在创建服务应用程序之后，使用用于创建服务应用程序代理的 cmdlet 来创建与位于共享托管服务应用程序池中 IIS 内的端点的连接。代理 cmdlet 还使用 `–DefaultProxyGroup` 参数将代理连接到默认代理组。这使得 SharePoint 能够自动连接任何新的 Web 应用程序，使其能够看到托管元数据服务应用程序。

```
Write-Host "Creating Metadata Service and Proxy..."
New-SPMetadataServiceApplication -Name $metadataSAName -ApplicationPool $saAppPoolName -DatabaseServer $databaseServerName -DatabaseName "Metadata" > $null
New-SPMetadataServiceApplicationProxy -Name "$metadataSAName Proxy" -DefaultProxyGroup -ServiceApplication $metadataSAName > $null
Get-SPServiceInstance | where-object {$_.TypeName -eq "Managed Metadata Web Service"} | Start-SPServiceInstance > $null
```

如果我说：“请参阅托管元数据说明，并将其替换为 Performance Point 以节省资源”，这样可以吗？这些行与用于托管元数据的行相同，只是它们调用了 Performance Point 的 cmdlet。

```
Write-Host "Creating Performance Point Service and Proxy..."
New-SPPerformancePointServiceApplication -Name $performancePointSAName -ApplicationPool $saAppPoolName -DatabaseServer $databaseServerName -DatabaseName "PerformancePoint" > $null
New-SPPerformancePointServiceApplicationProxy -Default -Name "$performancePointSAName Proxy" -ServiceApplication $performancePointSAName > $null
Get-SPServiceInstance | where-object {$_.TypeName -eq "PerformancePoint Service"} | Start-SPServiceInstance > $null
```

接下来的 22 行使用与共享托管服务应用程序池所用帐户不同的单独服务帐户来创建搜索服务应用程序池。

```
##START SEARCH
$ssaAppPool = Get-SPServiceApplicationPool -Identity $ssaAppPoolName -EA 0
if($ssaAppPool -eq $null)
{
Write-Host "Creating Search Service Application Pool..."
$SearchappPoolAccount = Get-SPManagedAccount -Identity $SearchappPoolUserName -EA 0
if($SearchappPoolAccount -eq $null)
{
Write-Host "Please supply the password for the Service Account..."
$ssappPoolCred = Get-Credential $SearchappPoolUserName
$SearchappPoolAccount = New-SPManagedAccount -Credential $ssappPoolCred -EA 0
}
$SearchappPoolAccount = Get-SPManagedAccount -Identity $SearchappPoolUserName -EA 0
if($appPoolAccount -eq $null)
{
Write-Host "Cannot create or find the managed account $SearchappPoolUserName, please ensure the account exists."
Exit -1
}
New-SPServiceApplicationPool -Name $ssaAppPoolName -Account $SearchappPoolAccount -EA 0 > $null
}
```

接下来的三行收集用于创建搜索服务应用程序的变量，然后启动企业搜索服务实例以及负责管理搜索的服务。脚本完成启动服务后，会在屏幕上显示正在创建搜索服务应用程序。

调用 `New-SPEnterpriseSearchServiceApplication`，这将创建搜索数据库。然后，在此示例中由 `$searchDBName` 变量命名的搜索管理数据库（名为 Search）上线后，脚本会创建管理组件。

管理组件上线后，该过程会创建剩余的搜索数据库，启动服务应用程序代理，并使搜索上线。

## 搜索详细信息，我们是单服务器场

```powershell
$searchServerName = (Get-ChildItem env:computername).value
$serviceAppName = "Enterprise Search Services"
$searchDBName = "Search"
Write-Host "正在创建搜索服务和代理..."
Write-Host " 正在启动服务..."
Start-SPEnterpriseSearchServiceInstance $searchServerName
Start-SPEnterpriseSearchQueryAndSiteSettingsServiceInstance $searchServerName
Write-Host " 正在创建搜索应用程序..."
$searchApp = New-SPEnterpriseSearchServiceApplication -Name $searchSAName -ApplicationPool $ssaAppPoolName -DatabaseServer $databaseServerName -DatabaseName $searchDBName
$searchInstance = Get-SPEnterpriseSearchServiceInstance $searchServerName
Write-Host " 正在创建管理组件..."
$searchApp | Get-SPEnterpriseSearchAdministrationComponent | Set-SPEnterpriseSearchAdministrationComponent -SearchServiceInstance $searchInstance
#爬网
Write-Host " 正在创建爬网组件..."
$InitialCrawlTopology = $searchApp | Get-SPEnterpriseSearchCrawlTopology -Active
$CrawlTopology = $searchApp | New-SPEnterpriseSearchCrawlTopology
$CrawlDatabase = (array)[0]
$CrawlComponent = New-SPEnterpriseSearchCrawlComponent -CrawlTopology $CrawlTopology -CrawlDatabase $CrawlDatabase -SearchServiceInstance $searchInstance
$CrawlTopology | Set-SPEnterpriseSearchCrawlTopology -Active
Write-Host -ForegroundColor white " 正在等待旧爬网拓扑变为非活动状态" -NoNewline
do {write-host -NoNewline .;Start-Sleep 6;} while ($InitialCrawlTopology.State -ne "Inactive")
$InitialCrawlTopology | Remove-SPEnterpriseSearchCrawlTopology -Confirm:$false
Write-Host
#查询
Write-Host " 正在创建查询组件..."
$InitialQueryTopology = $searchApp | Get-SPEnterpriseSearchQueryTopology -Active
$QueryTopology = $searchApp | New-SPEnterpriseSearchQueryTopology -Partitions 1
$IndexPartition= (Get-SPEnterpriseSearchIndexPartition -QueryTopology $QueryTopology)
$QueryComponent = New-SPEnterpriseSearchQuerycomponent -QueryTopology $QueryTopology -IndexPartition $IndexPartition -SearchServiceInstance $searchInstance
$PropertyDatabase = (array)[0]
$IndexPartition | Set-SPEnterpriseSearchIndexPartition -PropertyDatabase $PropertyDatabase
$QueryTopology | Set-SPEnterpriseSearchQueryTopology -Active
Write-Host " 正在创建代理..."
$searchAppProxy = New-SPEnterpriseSearchServiceApplicationProxy -Name "$searchSAName Proxy" -SearchApplication $searchSAName > $null
#####结束搜索
```

创建搜索服务应用程序后，将预配状态服务，并且与许多其他 SharePoint 服务应用程序一样，它会被授予默认代理组的成员资格。

```powershell
Write-Host "正在创建状态服务和代理..."
New-SPStateServiceDatabase -Name "StateService" -DatabaseServer $databaseServerName | New-SPStateServiceApplication -Name $stateSAName | New-SPStateServiceApplicationProxy -Name "$stateSAName Proxy" -DefaultProxyGroup > $null
```

安全存储服务应用程序保存凭据，在真正的最小权限环境中，微软表示它应该拥有自己的应用程序池。在安全性至关重要的企业（如信用卡处理行业和医疗保健行业）中，这似乎是一项业务需求。为了节省服务器资源，大多数构建都将安全存储服务应用程序运行在共享托管服务中，就像我们在本构建中所做的那样。

```powershell
Write-Host "正在创建安全存储服务和代理..."
New-SPSecureStoreServiceapplication -Name $secureStoreSAName -Sharing:$false -DatabaseServer $databaseServerName -DatabaseName "SecureStoreServiceApp" -ApplicationPool $saAppPoolName -auditingEnabled:$true -auditlogmaxsize 30 | New-SPSecureStoreServiceApplicationProxy -name "$secureStoreSAName Proxy" -DefaultProxygroup > $null
Get-SPServiceInstance | where-object {$_.TypeName -eq "Secure Store Service"} | Start-SPServiceInstance > $null
```

Visio 图形服务已创建。无需数据库。使用服务的系统名称启动服务。

```powershell
Write-Host "正在创建 Visio 图形服务和代理..."
New-SPVisioServiceApplication -Name $visioSAName -ApplicationPool $saAppPoolName > $null
New-SPVisioServiceApplicationProxy -Name "$visioSAName Proxy" -ServiceApplication $visioSAName > $null
Get-SPServiceInstance | where-object {$_.TypeName -eq "Visio Graphics Service"} | Start-SPServiceInstance > $null
```

在 SharePoint 2013 和 2016 中已弃用的 Web 分析服务（因为它已内置到新的搜索组件分析中），在 SharePoint 2010 中并未弃用，并且会像所有其他服务应用程序一样上线。

# 使用 PowerShell 搭建 SharePoint 服务器场

## 创建 Web 分析服务和代理

```powershell
Write-Host "正在创建 Web 分析服务和代理..."
$stagerSubscription = ""
$reportingSubscription = ""
New-SPWebAnalyticsServiceApplication -Name $WebAnalyticsSAName -ApplicationPool $saAppPoolName -ReportingDataRetention 20 -SamplingRate 100 -ListOfReportingDatabases $reportingSubscription -ListOfStagingDatabases $stagerSubscription > $null
New-SPWebAnalyticsServiceApplicationProxy -Name "$WebAnalyticsSAName Proxy" -ServiceApplication $WebAnalyticsSAName > $null
Get-SPServiceInstance | where-object {$_.TypeName -eq "Web Analytics Web Service"} | Start-SPServiceInstance > $null
Get-SPServiceInstance | where-object {$_.TypeName -eq "Web Analytics Data Processing Service"} | Start-SPServiceInstance > $null
```

## 创建并上线 Word 转换服务应用程序

最后，创建并上线 Word 转换服务应用程序。在回顾的这一点上，您已经注意到它在 SQL 服务器上有一个数据库。

```powershell
Write-Host "正在创建 Word 转换服务和代理..."
New-SPWordConversionServiceApplication -Name $WordAutomationSAName -ApplicationPool $saAppPoolName -DatabaseServer $databaseServerName -DatabaseName "WordAutomation" -Default > $null
Get-SPServiceInstance | where-object {$_.TypeName -eq "Word Automation Services"} | Start-SPServiceInstance > $null
############################################## 结束脚本
#现在继续手动配置您的服务应用程序（例如，用于 Excel Services、Visio 图形和绩效点的安全存储服务。用于内容类型中心的托管元数据服务）
```

以 `#现在继续手动…` 开头的最后一行看起来像是事后添加的；它仅在编辑脚本时可见，不会输出到屏幕，这进一步证明了为什么 AutoSPInstaller 是标准化构建的首选方式。

希望您喜欢阅读关于使用 PowerShell 搭建 SharePoint 服务器场的文章。如果您要将上述服务应用程序脚本用于 2013 版本，您需要注释掉或删除搜索和 Web 分析的相关行，并将其替换为 SharePoint 2013 的 cmdlet。我博客上的这篇文章包含了完整的脚本（此处未列出以节省篇幅）：[`https://anothersharepointblog.com/provisioning-a-sharepoint-2013-farm-sharepoint-service-applications`](https://anothersharepointblog.com/provisioning-a-sharepoint-2013-farm-sharepoint-service-applications)。

## 使用 AutoSPInstaller 构建场

要运行 AutoSPInstaller，您需要先在 Active Directory 中创建所有服务帐户并知晓这些帐户的密码，同时完成在线表单的填写。填写在线表单时，您需要了解数据库的名称以及根据需求可能需要的任何前缀。获得这些信息后，即可在 AutoSPInstaller.com 网站上填写表单，该网站会生成安装过程中使用的 XML 文件。

表单创建完成后，一个节省时间的好方法是在所有服务器上运行必备组件安装程序。然后运行 `setup.exe`，但不要运行安装后的配置向导。之后，您就可以执行 AutoSPInstaller 了；由于必备组件安装已完成，您无需等待重启。

> **提示**
>
> 在安装后配置向导之前完成必备组件安装和安装程序设置是为了节省时间；这不是必需的，因为 AutoSPInstaller 本身能够处理安装，即使没有运行必备组件。

### 最小权限中使用的帐户概述

| 帐户名称 | 描述 |
| --- | --- |
| `SP_Farm` | 场帐户 |
| `SP_CacheSuperUser` | 对象缓存帐户 |
| `SP_CacheSuperReader` | 对象缓存帐户 |
| `SP_Services` | 服务应用程序帐户 |
| `SP_PortalAppPool` | 门户应用程序池帐户 |
| `SP_ProfilesAppPool` | MySites 应用程序池帐户 |
| `SP_SearchService` | 搜索服务应用程序池帐户 |
| `SP_SearchContent` | 搜索内容访问帐户 |
| `SP_ProfileSync` | 用户配置文件同步帐户 |
| `SP_ExcelUser` | Excel 无人参与 ID |
| `SP_VisioUser` | Visio 无人参与 ID |
| `SP_PerfPointUser` | Performance Point 无人参与 ID |
| `SP_Install` | 安装帐户 |

使用 AutoSPInstaller 构建场的主要原因是实现构建的标准化。当前的 AutoSPInstaller 并未处理一些关键设置，例如运行用户配置文件服务的计算机的 DCOM 设置、MSDTC 设置和组件服务安全性。我将在讨论 AutoSPInstaller 之后介绍这些设置。使用 AutoSPInstaller（结合离线安装必备组件）可以说是安装 SharePoint 的最佳方法。离线安装必备组件可以加快安装过程，因为无需下载它们。

使用 AutoSPInstaller 非常简单，只需填写表单并确保文件位于服务器上的正确位置即可。然后，当您将所有内容都放置到位，并且您的帐户是域管理员组的成员时，就可以开始了。

要使用 AutoSPInstaller 或 PowerShell 安装 SharePoint，您需要一个许可证密钥，任何密钥都可以，甚至 MSDN 副本也行，具体取决于您使用 SharePoint 的方式。例如，您不应在开发场中使用 MSDN 副本，除非每个访问开发场的用户都拥有 MSDN 许可证。不过，您可以在家庭实验室中使用 MSDN 副本。获得非 MSDN 许可证后，您需要从 GitHub 下载 AutoSPInstaller 文件，然后下载 SharePoint 二进制文件并将其复制到 AutoSPInstaller 文件结构内的某个位置。您可以在服务器上自行决定存储 AutoSPInstaller 文件的位置。在 AutoSPInstaller 目录内，有用于存放二进制文件的文件夹。您需要将二进制文件放入正确的文件夹中。例如，SharePoint 2013 二进制文件应放入名为 `2013` 的文件夹内的 SharePoint 文件夹中。图 2-15 显示了 SharePoint 2013 二进制文件加载到 AutoSPInstaller 目录中的文件夹结构位置。

一旦在 [`www.autospinstaller.com`](http://www.autospinstaller.com) 上填写完表单并下载了 XML 文件，只需将其复制到 AutoSPInstaller 文件夹即可。然后，当您准备好开始构建时，将 XML 文件拖放到名为 `AutoSPInstaller.bat` 的文件上，即可观看构建过程自动运行。图 2-17 显示该 XML 文件名为 `2013Install.xml`。

![A449972_1_En_2_Fig17_HTML.jpg](img/A449972_1_En_2_Fig17_HTML.jpg)

图 2-17. AutoSPInstaller 的 XML 文件

将 XML 文件拖放到 bat 文件上后，AutoSPInstaller 将开始运行。这确实是一个很棒的程序。图 2-18 显示了 App Fabric 的累积更新 (CU)；但我尚未将它们放入更新文件位置。

![A449972_1_En_2_Fig18_HTML.jpg](img/A449972_1_En_2_Fig18_HTML.jpg)

图 2-18. AutoSPInstaller 正在运行

此文件包含所有默认的构建设置，应妥善保管。如果场被破坏、损坏或开始行为异常，此文件可用作参考，并在需要时用于重建。构建完成后，仍有一些关键的构建设置需要您处理。

## MSDTC 和 DCOM 设置

PowerShell 和 AutoSPInstaller 均未涉及的一个方面是需要对 Microsoft 分布式事务协调器 (MDTC) 进行的设置。进行这些设置更改是为了让 SharePoint 更流畅地运行，并减少 Windows 事件查看器的应用程序和系统日志中与 MDTC 相关的错误。

由于 SharePoint 服务器之间的通信方式使得 MDTC 事务管理器难以判断传入的连接请求是否来自远程机器。因此，出于安全原因，MDTC 事务管理器会将此连接请求视为远程连接请求。如果未启用“网络客户端”安全选项，这可能导致 MDTC TM 拒绝此连接尝试。

为了防止出现我们刚刚解释的这类问题以及其他众多问题，我们对 MDTC 服务安全设置进行以下更改：

*   启用网络 DTC 访问

*   允许入站事务管理器通信

*   允许出站事务管理器通信

*   不要求对 MDTC TM 通信进行身份验证

*   启用 XA 事务

*   启用 SNA LU 6.2 事务

配置 MDTC TM 所采取的步骤均在“组件服务”控制台中完成，该控制台可在“管理工具”下找到，或通过从管理命令行调用 `comexp.exe` 打开。图 2-19 显示了从命令行打开的“组件服务”控制台。

![A449972_1_En_2_Fig19_HTML.jpg](img/A449972_1_En_2_Fig19_HTML.jpg)

图 2-19.

打开组件服务的一种方法

打开“组件服务”管理器后，导航到“组件服务” ➤ “我的电脑” ➤ “分布式事务协调器”，然后选择“本地 DTC”。右键单击并选择“属性”（参见图 2-20）。

![A449972_1_En_2_Fig20_HTML.jpg](img/A449972_1_En_2_Fig20_HTML.jpg)

图 2-20.

本地 DTC

打开属性后，快速查看“安全”选项卡就能明白为什么 TechNet 上列出的各种事件（网址：[`https://technet.microsoft.com/en-us/library/dd337715(v=ws.10).aspx`](https://technet.microsoft.com/en-us/library/dd337715(v=ws.10).aspx)）有时会填满 SharePoint 服务器中的日志，并导致终结点变得不可访问。图 2-21 显示了设置更改前的 MDTC TM 设置。您可以看到“网络 DTC 访问”未被允许，这可能导致对 SharePoint 服务应用程序终结点产生错误的拒绝。

![A449972_1_En_2_Fig21_HTML.jpg](img/A449972_1_En_2_Fig21_HTML.jpg)

图 2-21.

MDTC 配置不正确

唯一需要调整设置的选项卡是“安全”选项卡。调整设置后，“安全”选项卡应如图 2-22 所示。

![A449972_1_En_2_Fig22_HTML.jpg](img/A449972_1_En_2_Fig22_HTML.jpg)

图 2-22.

MDTC 配置正确

当您进行此更改时，服务器会自动要求您停止并启动 MSDTC 服务，如图 2-23 所示。

![A449972_1_En_2_Fig23_HTML.jpg](img/A449972_1_En_2_Fig23_HTML.jpg)

图 2-23.

是否要重新启动？

对图 2-23 中的提示选择“是”；您应该会看到一条消息，提示 MSDTC 服务已重新启动，如图 2-24 所示。

![A449972_1_En_2_Fig24_HTML.jpg](img/A449972_1_En_2_Fig24_HTML.jpg)

图 2-24.

MSDTC 已重新启动

对场中的所有 SharePoint 服务器和 SQL 服务器执行 MDTC TM 设置更改。当日志中开始出现关于终结点未侦听的消息时，这个良好构建的关键设置是首先要检查的地方。话虽如此，这并非解决所有终结点相关问题的万能药；但它能解决许多事务管理器可能错误终止通信的情况。

现在，您已经使用“组件服务”管理控制台对本地 DTC 进行了设置更改，是时候再对另外几个组件进行设置更改了。这次，我们将进行一些更改，这些更改自 WSS 2.0 和 3.0 以来一直导致 Windows 日志中出现事件 ID 10016、10017 和事件 1015。

过去，进行这些更改就像使用“组件服务”管理控制台一样简单，正如 Microsoft 支持文章（网址：[`http://support.microsoft.com/kb/920783`](http://support.microsoft.com/kb/920783)）中所述。然而，对于新的操作系统，即使是域管理员也无法进行所需的更改。在讨论如何实施这些更改之前，我们先谈谈这些更改（为什么需要以及在哪里需要它们）。

SharePoint 严重依赖于其文件系统中的众多 DLL。在最小权限构建中运行各种应用程序池的帐户需要允许在这些应用程序池内运行的进程本地激活和启动对 dll 文件和 IIS 的调用，而不会让日志文件每次都被错误填满。这些帐户已经通过文件系统拥有运行文件的权限；但它们没有通过组件对象模型 (COM) 所需的访问权限。因此，这些错误会使我们的故障排除变得更加困难，因为我们需要在寻找根本原因时筛选更多的事件。

由这个设置产生的这些错误只是不必要的噪音。除了日志中不再有额外的条目之外，这里并没有修复任何实质性问题。有一个名为 IIS WAMREG 管理服务的组件，负责 IIS Web 应用程序管理器 (WAM) 功能。IIS 在访问和交互中使用 WAM 组件，与它不专门托管但需要与之交互（甚至启动）的进程进行交互。WAM 是一个组件对象模型 (COM) 应用程序包，它与名为 `DLLHOST.exe` 的文件一起工作，以托管进程外 ISAPI 扩展和 ASP 文件，而 SharePoint 两者都有很多。

AutoSPInstaller 和 PowerShell 脚本不会对 IIS WAMREG 管理服务进行设置更改。正如我之前提到的，运行 IIS 应用程序池的帐户需要拥有本地激活和本地启动权限。如果您考虑这些是哪些帐户，它们基本上都是 WSS_WPG 组的成员，您可以添加该组而不是添加每个帐户；但我更喜欢直接添加帐户，因为这可以排除任何可能导致组成员无法正确继承权限的问题。并不是说我以前见过这种情况；但在阻止无关的额外错误方面，小心总比后悔好。

更改这些错误的过程是，我们需要访问与事件 ID 10016 相关的组件。实际上有两个组件会导致事件 ID 10016：IIS WAMREG 管理服务和 MSIServer DCOM 组件。在 Server 2008 及更早版本中，您可以在“组件服务”管理控制台中修改权限，然后就可以收工了；但对于从 Server 2008 R2 和 Server 2012 开始的较新服务器操作系统，此设置已被锁定，您必须先取得几个注册表项的所有权，然后才能修改设置。

这是 IIS WAMREG 管理服务 DCOM 组件的注册表项：

```
HKEY_CLASSES_ROOT\AppID\{61738644-F196-11D0-9953-00C04FD919C1}
```

这是 MSIServer DCOM 组件的注册表项：

```
HKEY_CLASSES_ROOT\AppID\{000C101C-0000-0000-C000-000000000046}
```

取得该注册表项的所有权后，您就可以访问“启动和激活权限”，因为“自定义”按钮将不再像图 2-25 中那样呈灰色。

![A449972_1_En_2_Fig25_HTML.jpg](img/A449972_1_En_2_Fig25_HTML.jpg)

图 2-25.

MSIServer DCOM 组件呈灰色

如果你在使用注册表从受信任的安装程序处夺走所有权时，组件服务管理控制台（`comexp.exe`）处于打开状态，则需要关闭并重新打开它。在编辑完这两个 DCOM 组件的启动和激活权限，并重启名为“DCOM 服务器进程启动器”的 Windows 服务器后，事件 ID 为 10016、10017 和 1015 的事件应该会变得非常罕见。

当你在网上研究这些错误时，可能会看到有人提到更改 `WSS_WPG` 组的注册表权限，或者更糟的是，将场帐户添加到 SharePoint 服务器上的本地管理员组。**不要这样做**；虽然这能修复这些错误，但它违反了最小权限原则，强烈不推荐。相反，只需修改这两个 DCOM 组件上的“启动和激活权限”，以允许运行应用程序池且是 `WSS_WPG` 组成员的主体拥有本地激活和本地启动权限。如果你收到类似“事件 ID 6616 关键请求的注册表访问不被允许”的消息，则应避免手动修改注册表，而是运行 `Initialize-SPresourceSecurity` 或 `psconfig –cmd secureresources`。修改第 1 章中提到的任何关键注册表位置或文件系统权限都可能导致意外行为并违反最小权限原则。

事件 ID 1015 虽然主要与 `MSIServer` DCOM 组件有关，但也可以通过将 Windows 服务控制台（`services.msc`）中的后台智能传输服务（BITs）设置为“自动”来解决。本章末尾有一个练习，提供了关于如何接管注册表项所有权以及如何处理 DCOM 设置修改的分步操作指南。

## 网络服务权限

另一个经常被忽视的关键设置是以下注册表项上网络服务的权限：

```
HKEY_LOCAL_MACHINE\Software\Microsoft\Office Server\15.0\Search\Setup
```

这对于搜索功能的正常运行至关重要。你不应该需要手动设置该注册表项的权限，它应该已经设置了读取权限，但你应该检查权限是否正确。以下是另一个与搜索和卷影复制相关的注册表项，同样需要检查：

```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\VSS\VssAccessControl
```

在此位置，你应该为每个帐户设置一个 `Reg_Dword` 键，如图 2-26 所示。

![A449972_1_En_2_Fig26_HTML.jpg](img/A449972_1_En_2_Fig26_HTML.jpg)

图 2-26. VSS 访问控制

通过创建一个条目，使网络服务帐户和用于搜索的帐户的值为 1，你将减少事件 ID 8193 的出现。

## 场帐户的本地安全性

我已经详细介绍了本地场帐户的安全需求。它唯一被提升权限的时候是在初始构建期间以及配置用户配置文件同步服务时。除此之外，本地场帐户绝不应是本地管理员。它应该是以下本地安全组的成员：

*   `IIS_IUSRS`

*   `Performance Log Users`

*   `Performance Monitors`

*   `WSS_Admin_WPG`

*   `WSS_RESTRICTED_WPG_V4`

*   `WSS_WPG`

由于 `WSS_RESTRICTED_WPG_V4` 组在 SharePoint 服务器上拥有非常敏感的访问权限，因此场帐户应该是该组的唯一成员。

在本章中，我们学习了关于最小权限构建的知识，并通过查看 PowerShell 脚本选项或使用 AutoSPInstaller（它使用在非管理帐户下运行的 SharePoint 托管服务应用程序池来安装 SharePoint）来了解这些知识如何成为现实。此应用程序池容纳了所有与搜索无关的服务应用程序，因为会为搜索应用程序创建一个单独的应用程序池。

让我们通过几个练习来圆满结束本章。

### 设置 MSDTC 设置

在本练习中，我们将设置 Microsoft 分布式事务协调器事务管理器安全设置，以允许网络客户端访问，从而创建一个更流畅、性能更好的 SharePoint 场。

1.  打开管理命令行。输入 `comexp` 并按 Enter。

![A449972_1_En_2_Figa_HTML.jpg](img/A449972_1_En_2_Figa_HTML.jpg)

2.  当组件服务管理控制台打开时，通过依次单击“组件服务” ➤ “计算机” ➤ “我的电脑” ➤ “分布式事务协调器”导航到本地 DTC 设置。

3.  右键单击“本地 DTC”并选择“属性”。然后点击“安全”选项卡并进行选择，如下面的屏幕截图所示。

![A449972_1_En_2_Figb_HTML.jpg](img/A449972_1_En_2_Figb_HTML.jpg)

4.  单击“应用”，然后在提示时单击“是”以重启服务。当 Windows 通知你服务已重启时，单击“确定”。

5.  转到场中的每台服务器（包括 SQL 服务器），并重复这些步骤。

### 设置 IIS Wamreg 管理服务和 Msiserver DCOM 组件

在本练习中，我们将为 `IIS WAMREG` 管理服务和 `MSIServer` DCOM 组件设置 DCOM 组件，以便正确的帐户拥有本地激活和本地启动权限。

1.  打开注册表编辑器。你可以使用上一练习中使用的相同命令提示符，但这次输入 `regedit`，如下面的屏幕截图所示。

![A449972_1_En_2_Figc_HTML.jpg](img/A449972_1_En_2_Figc_HTML.jpg)

2.  当注册表编辑器打开时，导航到以下注册表位置：`HKEY_CLASSES_ROOT\AppID\{61738644-F196-11D0-9953-00C04FD919C1}`。快速找到此位置的方法是搜索 `6173`，如下面的屏幕截图所示。从计算机节点开始。按 F3 并输入 `6173`。然后点击“查找下一个”。

![A449972_1_En_2_Figd_HTML.jpg](img/A449972_1_En_2_Figd_HTML.jpg)

找到注册表位置后，你需要使用安装帐户接管该键的所有权。希望这就是你登录服务器时使用的帐户。编辑注册表就像对计算机进行脑部手术：一步走错，服务器就可能停止运行；因此请确保你已找到如下屏幕截图所示的键。

![A449972_1_En_2_Fige_HTML.jpg](img/A449972_1_En_2_Fige_HTML.jpg)

3.  右键单击 `{61738644-F196-11D0-9953-00C04FD919C1}`，然后点击“权限”，如下面的屏幕截图所示。

![A449972_1_En_2_Figf_HTML.jpg](img/A449972_1_En_2_Figf_HTML.jpg)

4.  权限菜单打开后，单击“高级”按钮。然后点击“更改”链接，如下面的屏幕截图所示。

![A449972_1_En_2_Figg_HTML.jpg](img/A449972_1_En_2_Figg_HTML.jpg)

5.  在“输入要选择的对象名称”框中输入你的账户名称，然后点击“确定”。勾选“替换子容器和对象的所有者”复选框。点击“应用”按钮，然后点击“确定”按钮。在以下截图中，我输入了 `contoso\2013installer`，因为我使用的是安装账户登录的。

![A449972_1_En_2_Figh_HTML.jpg](img/A449972_1_En_2_Figh_HTML.jpg)

6.  现在返回“权限”屏幕，使用“添加”按钮将你正在使用的安装账户添加到访问控制列表 (ACL) 中。勾选“完全控制”复选框以授予其完全控制权限。然后点击“应用”和“确定”。

7.  导航到以下注册表位置：`HKEY_CLASSES_ROOT\AppID\{000C101C-0000-0000-C000-000000000046}`。重复与 `MSIServer` 注册表项相同的步骤。`MSIServer` 的注册表项如下截图所示。

![A449972_1_En_2_Figi_HTML.jpg](img/A449972_1_En_2_Figi_HTML.jpg)

8.  将你登录时使用的安装账户添加到这两个注册表项并完成更改后，打开“组件服务”管理控制台 (`comexp.exe`)。

9.  导航到“组件服务”的“DCOM 配置”部分。滚动到“IIS WAMREG Admin Service”，右键单击，然后点击“属性”。当“IIS WAMREG admin Service 属性”打开时，“启动和激活权限”的“编辑”按钮应可点击且未变灰，如下截图所示。

![A449972_1_En_2_Figj_HTML.jpg](img/A449972_1_En_2_Figj_HTML.jpg)

10. 现在点击“编辑”，将 `WSS_WPG` 组成员的域账户添加到“启动和激活权限”中。如果你手头没有这些用户名，可以从本地用户和组 (`lusrmgr.msc`) 或通过命令行 `net localgroup WSS_WPG` 获取。如果尚未操作，请点击“安全”选项卡上“启动和激活权限”下的“编辑”按钮，然后在 ACL 中输入账户，如下截图所示。授予它们“本地启动”和“本地激活”权限。输入所有账户后，点击“确定”，然后点击“应用”，再点击“确定”。

11. 向下滚动到 `MSIServer` DCOM 对象，对其重复此操作，但这次点击“启动和激活权限”下的“自定义”单选按钮，使“编辑”按钮可用。然后点击“编辑”。进行与对 `IIS WAMREG Admin Service` 的 ACL 所做的相同更改。

12. 现在两个 DCOM 组件都已更新，通过重启服务器来停止并重新启动 DCOM 服务器进程启动器。

## 手动设置 SQL 别名

在本练习中，你将学习如何使用 GUI 设置 SQL 别名。

1.  打开“运行”栏。输入 `cliconfg`，然后按 Enter 键或点击“确定”。

2.  当“SQL 客户端实用工具”打开时，点击“别名”选项卡，如下截图所示。请注意，已配置了一个 SQL 别名。此别名可能包含场中的所有数据库，也可能仅包含服务应用程序数据库以及管理中心和配置数据库。或者，它可能仅包含配置数据库和管理中心数据库。无法在不同的实例上分别启动配置数据库和管理中心内容数据库。

![A449972_1_En_2_Figk_HTML.jpg](img/A449972_1_En_2_Figk_HTML.jpg)

要创建新别名，请点击“添加”按钮，然后在“网络库”下点击“TCP/IP”单选按钮。在相应的框中添加“服务器别名”的名称以及服务器名称或 `服务器名称\命名实例` 的信息。你可以保留“动态确定端口”的勾选状态，也可以取消勾选并添加一个新端口（非默认的 1433 端口），如下截图所示，我们使用的是默认端口。

![A449972_1_En_2_Figl_HTML.jpg](img/A449972_1_En_2_Figl_HTML.jpg)

3.  创建新别名后，你可以点击“确定”、“应用”和“确定”。

以上就是为 x64 位应用程序手动创建 SQL 服务器别名的全部步骤。要为 x86 位应用程序创建 SQL 别名，你需要导航到 `C:\Windows\SYSWOW64\cliconfg.exe` 并执行相同的步骤，或者使用 PowerShell。

在本章结束之前，让我们思考一下如何使用 PowerShell 进行故障排除或查询 SharePoint 对象模型，以确定名为 `SharePointSQL` 的 SQL 别名中包含哪些数据库。我们知道可能有一个命令可以获取所有 SharePoint 数据库（至少我们希望有），这样我们就可以运行 `get-command –noun *database –verb get`，并看到确实存在获取数据库信息的命令。有一个命令似乎可以获取所有数据库命令，如图 2-27 所示，因为它本质上更通用。该 cmdlet 是 `Get-SPDatabase`。

![A449972_1_En_2_Fig27_HTML.jpg](img/A449972_1_En_2_Fig27_HTML.jpg)

图 2-27.

`Get-command –noun *database –verb get`

因此，利用我们已经了解的关于获取 cmdlet 信息的知识，我们将此命令通过管道传递给 `get-member` 或其别名 `gm`，命令如下：

```
Get-SPDatabase | gm
```

屏幕滚动停止后，请注意 `Get-SPDatabase` 有一个名为 `Server` 的属性和一个名为 `Name` 的属性，因此我们决定运行 `Get-SPDatabase` 并将其通过管道传递给 `format-table`，以显示名称和服务器属性，命令如下：

```
Get-SPDatabase | ft Name, Server
```

结果如图 2-28 所示。我们可以看到，在此例中，所有数据库都保存在 `SharePointSQL` 别名中。

![A449972_1_En_2_Fig28_HTML.jpg](img/A449972_1_En_2_Fig28_HTML.jpg)

图 2-28.

服务器是别名

## 后续步骤

希望你享受本章内容，你学习了 PowerShell 以及如何使用它来查询对象模型。你还学习了离线必备组件安装。我讨论了一些影响场间通信的良好构建的关键设置。在第 3 章中，我将讨论更多关键设置，并介绍 SharePoint 2013 和 2016 的分布式缓存，以及当它出现故障时如何修复。你将使用 PowerShell 来确定当前配置，然后进一步配置它。