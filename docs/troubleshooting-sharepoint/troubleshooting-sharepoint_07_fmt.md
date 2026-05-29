# 7. 搜索配置与故障排除

好了，在继续深入之前，我想先告诉你，本章或许更适合命名为“斯科特·弗利、布莱恩·彭德格拉斯、乔恩·韦特以及其他微软前员工和现员工曾说过的话”、“互联网上最佳搜索帖精选”，或者“他们说的和我理解的”，因为本章内容基于我多年来遇到的对话、网络帖子和视频，以及我个人的一些发现。我只是另一个传递信息的 SharePoint 搜索爱好者，希望你能喜欢这些内容并从中有所收获。

至此，我们已经反复强调了一个观点：SharePoint 期望事物位于特定的位置。我提到过要避免手动更改。我们讨论了一些对文件系统、IIS、部分注册表设置以及 SharePoint 带来的某些 SQL 设置的更改，还有一些需要你自行完成的设置。

我们强调了了解一个良好服务器场基础应该是什么样子的重要性。我们讨论了最小权限原则的使用，并在多处说明了为什么这是最佳实践。我们阐述了避免在 SharePoint GUI 之外、通过 SharePoint cmdlet 或通过 wsp 进行任何更改的概念。搜索在这些方面也不例外。SharePoint 对搜索有许多预期的设置。

在 SharePoint 的所有服务中，搜索是我最头疼的问题之一；也许和用户配置文件同步服务以及分布式缓存一样令人头疼，但这真的很难说。尽管如此，搜索是一项出色的 SharePoint 服务，并且可以说是最强大的服务之一！

当你深入搜索故障排除时，实际上有两个方面：爬网端和查询端。接下来，我将解释我在这方面学到的东西。

在这个例子中，爬网涵盖了从爬网程序发现内容，将该文档发送到内容处理组件，内容处理组件处理文档后将其发送到索引器，并将部分信息发送到分析组件的整个过程。索引器从内容处理器获取数据后，会在其文件共享上的索引中插入对内容的引用，并让爬网存储数据库知道数据在索引中的位置，然后通知内容处理器让爬网程序知道该文档已完全爬网。

在这个例子中，搜索的查询端涵盖了从用户提交查询到返回查询结果的整个过程。实际情况是，对数据存储位置一无所知的 Web 服务器从其某个搜索 Web 部件获取查询。Web 服务器知道搜索 Web 服务 `searchservice.svc`，并向查询处理组件发送一个 Windows Communication Foundation (WCF) 请求。在 SharePoint 2010 中，搜索查询和网站设置服务负责处理；但随着 SharePoint 2013 的出现，是查询处理组件将请求发送到索引。索引告知查询处理组件应向用户返回哪些信息。

在本章中，我们将更详细地研究这个过程。我们将介绍一些用于搜索故障排除的 PowerShell 命令，并像前几章一样，了解搜索在 OOB（开箱即用）状态下以及通过 PowerShell 是如何配置的。然后，我们将修改 SharePoint 2013 中的默认搜索拓扑。在修改拓扑部分学到的步骤可用于 2016、2013 或 2010 版本。

我们将处理索引，包括查找、重置和清除它。我们将停止和启动搜索服务。我们也会对节点控制器执行相同操作。我们将查看爬网程序历史记录，并展示一个非常棒的 PowerShell 脚本。此外，我们还将讨论在部署了使用高可用性拓扑的搜索的 SharePoint 服务器场上安装累积更新。

说到 PowerShell，本章将大量使用它。并且，正如我之前提到的，我们将查看搜索的默认安装，并将其与使用 PowerShell 的安装进行对比，以对比差异，并为在良好的构建中关于搜索服务应用程序应具备的内容奠定坚实基础。如果一章关于搜索的内容不讨论最佳实践，那它就是不完整的；因此，我们也会深入探讨最佳实践。

使用 GUI 安装搜索会导致数据库名称末尾附加 GUID。对于 SharePoint Foundation，这是安装搜索的唯一方式，因为无法以受支持的方式使用 PowerShell 在 Foundation 中安装搜索。虽然有一些非常厉害的程序员创建了 PowerShell 脚本，试图欺骗 SharePoint Foundation 允许通过 PowerShell 安装搜索，但这非常危险，因为它不受支持。

当 SharePoint 数据库（无论是搜索数据库还是其他数据库）的名称中包含 GUID 时，随着时间的推移，会导致日志文件变大。因为 GUID 需要被多次写入，所以需要额外的空间。GUID 不便于人类阅读这一事实，通过让眼睛不得不费力地查看和绕过难看的 GUID，进一步增加了本已复杂的日志数据解读任务。使用图形用户界面 (GUI) 安装搜索的另一个副产品是，无法对拓扑进行分层。也就是说，所有搜索组件都会自动在运行管理中心 (Central Administration) 的服务器上启动。

当你想检查搜索服务应用程序的性能级别时，你需要使用 PowerShell，因为性能级别无法通过管理中心网站获取。确定索引在磁盘上的位置时也是如此。仍然有一些操作可以通过 GUI 完成，例如设置搜索爬网的文件类型，以及创建、编辑和修改：

*   服务器名称映射

*   爬网程序影响规则

*   权威页面（原最佳匹配）

*   结果源

*   查询规则

*   查询客户端类型及其限制级别

*   托管属性、爬网属性和类别（搜索架构）

*   查询建议

如果你打开刚用 PowerShell 创建的搜索服务应用程序，它看起来会类似于图 7-1。

![A449972_1_En_7_Fig1_HTML.jpg](img/A449972_1_En_7_Fig1_HTML.jpg)

图 7-1.

搜索服务应用程序：搜索管理

图 7-1 中有很多值得讨论的地方；但一个值得注意的事情是默认内容访问帐户。乍一看，仅从名称判断，用于爬网所有数据并将其发送到内容处理器的帐户标识与用于运行搜索服务的标识不同。查看 `services.msc`，我们发现确实如此，这些服务在一个具有“作为服务登录”权限的帐户 `CONTOSO\2013Searchsvc` 下运行，如图 7-2 所示。

![A449972_1_En_7_Fig2_HTML.jpg](img/A449972_1_En_7_Fig2_HTML.jpg)

图 7-2.

搜索服务并非由爬网帐户运行

这对于实现最小权限搜索结果非常重要。如果搜索使用相同的标识来运行服务和爬网内容，那么返回的结果将不会遵循最小权限原则，并且会允许那些本不应读取未发布草稿的用户在搜索结果中读取这些项目。最佳实践是搜索至少使用两个这样的帐户，一个用于爬网，一个用于运行服务。在实际爬网过程中，最佳实践是尽可能使用一个爬网帐户，除非你需要爬网需要以下任一条件的源：

*   站点使用匿名访问

*   访问内容需要表单凭据

*   读取内容需要用于爬网的 Cookie

*   访问内容（例如文件共享）需要不同的内容访问账户

*   爬取内容需要客户端证书

如果你的解决方案包含上述任何一项，你可以使用爬网规则来实现。如果你在排查某些来源的内容未出现在搜索结果中的问题时，第一步就是检查爬网账户或爬网规则所使用的账户是否具有适当的访问权限。下一步是使用相应的账户（例如，爬网期间用于访问内容的账户）打开浏览器，然后导航到该内容。如果内容在步骤 1 或步骤 2 中均未显示，那么这就是需要更改的地方。可能是 ACL 条目，也可能是需要添加或续订的证书。

当爬网程序找到文档、电子表格、图片、列表项或其他它认为值得包含在索引中的内容时，它会在 ULS 中记录一个事件 ID 为 DS86 的条目。然后，爬网程序将该内容放入一个文件共享（例如，`\\srv\gthrsvc\network share`）中。这一切都很好，但如果名为“SSP Job Control Service”的隐藏 SharePoint 服务未运行，则可能永远不会发生这种情况。事实上，如果 SSP Job Control Service 未联机，你可能根本看不到任何条目。

这个隐藏的 SharePoint 服务运行在所有安装了 SharePoint 二进制文件的服务器上。并且，它不会显示在“服务器上的服务”页面上，因为它是隐藏的。你可以使用以下一行 PowerShell 代码来验证它是否联机：

```
(Get-SPFarm).Servers[""].ServiceInstances | where {$_.typename –eq "SSP Job Control Service"}
```

图 7-3 演示了这行代码的实际效果。`<servername>` 会被替换为实际的服务器名称。

![A449972_1_En_7_Fig3_HTML.jpg](img/A449972_1_En_7_Fig3_HTML.jpg)

图 7-3.

隐藏服务已联机

在 SharePoint 2013 中有七个隐藏的 SharePoint 服务实例，它们如下所示：

*   信息管理策略配置服务

*   SharePoint Server 搜索

*   Microsoft SharePoint Foundation 使用情况

*   Microsoft SharePoint Foundation 跟踪

*   SSP Job Control Service

*   门户服务

*   安全令牌服务

而且，正如我之前提到的，你不会在“服务器上的服务”页面上看到它们，但它们需要保持联机状态，而不是禁用、脱机或其他状态。如果其中任何一个被错误地停止，你会注意到问题，并且需要启动或配置它们。

如果由于某种原因该服务被禁用，你需要通过配置使其联机。如果它卡在配置状态，你需要禁用它，然后重新配置。你已经知道如何找到配置所需的方法；只需将该行代码通过管道传递给 `get-member` cmdlet 或其别名，如下所示：

```
(Get-SPFarm).Servers[""].ServiceInstances | where {$_.typename –eq "SSP Job Control Service "} | gm
```

并且，你可以看到有一个名为 `provision` 的方法。现在你需要做的就是将这一行代码返回的对象实例化为一个变量，然后对该对象调用 `provision` 方法。换句话说，你将运行以下行来实例化名为 `$svc` 的变量，然后调用 `provision()`。

```
$svc = (Get-SPFarm).Servers[""].ServiceInstances | where {$_.typename –eq "SSP Job Control Service"}
$svc.provision()
```

**注意**

当你运行命令来配置服务时，你需要位于该服务将要运行的计算机上，或者已打开一个远程 PowerShell 会话连接到该计算机。

现在我们已经确定搜索正在向 ULS 日志写入事件，我们可以打开日志并查找一些事件 ID `DS86`，前提是我们已经提高了日志记录级别。在排查问题时，请确保将日志记录提高到 `VerboseEX`，以便获得完整信息，然后在完成后使用 `clear-SPLogLevel` 将其恢复到正常级别。

在爬网程序找到值得索引的内容、检索并将其放入文件共享（`\\src\gthrsvc\network share`）并记录事件 ID `DC86` 之后，当爬网程序将文档告知内容处理组件并将其交给内容处理组件进行处理时，ULS 中会记录一个事件 ID `AF7YN`。爬网程序说：“嘿，内容处理器。这里有信息需要你处理。它在那个网络共享中，明白吗？我将用这个 `AF7YN` 事件 ID 在日志中记录我已经告诉过你了。”

然后内容处理器说：“收到。我将从文件共享中复制该内容，以便找出其中的内容，并且我会在 ULS 中记录一个事件 ID `AI3EF`，表明我已复制内容并开始处理文档。”在此过程中，内容处理组件将从文档中提取所有关键字和内容，准备将它们写入索引。当内容处理器将数据写入索引时，随着内容处理器处理并将单词写入索引，它会在 ULS 中写入一个事件 ID `AJPND`。

此时，索引会告知内容处理器和爬网程序索引的状态。索引会告诉爬网程序文档发生了什么，并且一个事件 ID `E5G1` 会被写入 ULS 日志。当内容处理器和爬网程序在爬网存储中记录索引情况以及在哪里找到该信息时，此事件会告知索引的结果。

为搜索的爬网部分生成的关联 ID 是双重的。也就是说，一个关联 ID 是为爬网和收集生成的，另一个是为馈送和处理生成的。事件 ID `DS86`、`AF7YN` 和 `E5G1` 属于爬网和收集部分，而事件 ID `AI3EF` 和 `AJPND` 属于馈送和处理部分。它们共同构成了你在排查搜索问题时想要筛选的事件 ID。

在将内容纳入搜索结果的过程中，有一些关键部分没有关联 ID。这些关键部分可以通过识别文档 ID 号来定位。获得文档 ID 号和两个关联 ID 后，你可以相应地按这些值对 ULS 输出进行排序。具体做法是：

*   提高日志记录级别并执行爬网

*   在 ULS 中查询 5 个事件 ID：`DS86`、`AF7YN`、`E5G1`、`AI3EF` 和 `AJPND`

*   识别两个关联 ID

*   找到一个文档 ID

*   在 ULS 中查询两个关联 ID 和文档 ID

该过程第一部分的直观表示如图 7-4 所示，其中日志记录级别已提高，并且已执行爬网。在图 7-4 中，我们看到了 ULS Viewer 中用于搜索事件 ID 的筛选器。

![A449972_1_En_7_Fig4_HTML.jpg](img/A449972_1_En_7_Fig4_HTML.jpg)

图 7-4.

ULS 筛选器中的搜索事件 ID

一个好的做法是保存此筛选器。我们将在第 9 章深入探讨如何使用 ULS 查看器时讨论如何实现。结果返回后，你需要找到给定文档在流程两侧的相关性 ID。你可以通读消息查找文档 ID，或者在日志捕获 `VerboseEX` 期间收集的 ULS 日志上运行另一个查询。假设你要查找文档 ID 为 221 的文档，那么该查询将包含以下两行。你可以在管理中心（Central Admin）的搜索服务应用程序内的爬网日志中找到文档 ID（本例中为 221）：

*   `strDocID = ssic://221`

*   `Submitting document: id=221`

结果将返回两个相关性 ID。此时，查找事件 ID `AJPND` 或 `AI3EF`，并记下相关性 ID。同时也要记下另一个相关性 ID。现在你有了两个相关性 ID 和文档 ID，就可以创建筛选器，该筛选器将为你提供爬网和收集以及馈送和处理过程的详细说明。图 7-5 展示了此筛选器的示例。

![A449972_1_En_7_Fig5_HTML.jpg](img/A449972_1_En_7_Fig5_HTML.jpg)

图 7-5.

将文档放入索引

回想一下，索引完成处理文档后，它将注册 `E5G1`，这意味着内容的 URL 已写入 `CrawlStore` DB 中的 `MSSCrawlURL` 表。以下是 `E5G1` 条目的示例：

```
06/19/2017 13:17:53.52  mssearch.exe (0x0F00)   0x70D0   SharePoint Server Search        Crawler:Gatherer Plugin  e5g1   VerboseEx       CGatherer::CommitTransaction succeeded CrawlID 857, DocID 221                   [gatherobj.cxx:8832]  search\native\gather\server\gatherobj.cxx       cf325366-fd96-433c-a4e7-c7683692e7bc
```

以这种方式查看搜索，可以让你看到从 GUI 或 PowerShell 中无法看到的内容。获得与文档 ID 对应的两个相关性 ID 后，你就可以从文档或列表项首次被发现开始，一直追踪到索引器处理完成为止。这样你就知道它已在索引中，并且应该可供拥有查看权限的用户使用。

当你查看相关性 ID 和文档 ID 筛选器的结果时，你会注意到分析组件正在接收信息。如果由于某种原因你没有看到，请将筛选器更改为使用两个“或”条件，然后使用包含文档 ID 号的消息，如图 7-6 所示。根据文档 ID，按此方式排序时，你可能会获得与其他文档相关的信息。请记住这一点。

![A449972_1_En_7_Fig6_HTML.jpg](img/A449972_1_En_7_Fig6_HTML.jpg)

图 7-6.

较低的文档 ID 会以这种方式产生虚假结果

让我们看看当用户创建查询并将其提交给搜索引擎时会发生什么。用户在浏览器中输入一些搜索词，并将其提交到 Web 前端。Web 前端不知道如何处理搜索查询。但是，搜索服务应用程序知道如何处理查询，Web 服务器知道搜索服务的端点，以及如何使用 WCF 发送请求联系搜索服务应用程序。Web 应用程序与搜索服务应用程序有服务连接。在图 7-7 中，你可以看到在 Web 应用程序级别可以进行配置的位置。你可以通过查看管理 Web 应用程序页面上的服务连接，来验证搜索服务应用程序代理是否已连接到 Web 应用程序。

![A449972_1_En_7_Fig7_HTML.jpg](img/A449972_1_En_7_Fig7_HTML.jpg)

图 7-7.

服务连接

如果需要，你可以在此页面上为任何给定的 Web 应用程序配置自定义的服务连接组。你还可以通过单击“应用程序管理”，配置服务应用程序关联，然后单击 Web 应用程序并将其从默认的应用程序代理组更改为你创建的自定义组，来配置服务应用程序与 Web 应用程序的关联。这里的主要要点是，这些是管理中心中用于确定是否应在 IIS 中看到服务连接的位置。

一旦知道服务应用程序代理存在，你就可以运行 PowerShell 来确定其 GUID，并将其跟踪到 IIS 应用程序池。你还知道如何排查 Web 服务是否可供 SharePoint 访问。我们现在将其作为复习内容，然后继续讨论搜索。要将搜索服务应用程序代理跟踪到其搜索服务应用程序，你可以运行以下命令：

```
Get-SPServiceApplicationProxy | ? {$_.typename –like "search*"} | ft name, serviceendpointuri –wrap
```

输出将显示服务端点 URI，该 URI 可追溯到服务应用程序的虚拟路径。如果你展开服务应用程序所代表的应用程序池，就可以看到此虚拟路径。可以通过打开 IIS 或运行以下命令来找到服务应用程序池：

```
Get-SPServiceApplication | ? {$_.typename –like "search*"} | ft name, applicationPool –wrap
```

知道应用程序池名称后，你可以按如下方式查询 PowerShell：

```
Get-SPServiceApplicationPool | ? {$_.name -like "*search*"} | ft name, id
```

完成这些步骤后，你已从 SharePoint 对象模型获得了视觉证明，即你在 IIS 中看到的内容，实际上就是你的场对象模型认为的正确信息。如果你在 IIS 中打开应用程序池并找到搜索服务应用程序池。现在你知道了编号，你还会看到代表搜索服务端点的两个虚拟路径，一个用于搜索服务应用程序，另一个用于搜索管理控制器。

你可以通过将其实例化为变量并调用端点属性，来与搜索服务应用程序进行双重或三重检查。要实例化服务应用程序，只需运行：

```
$ssa = Get-SPEnterpriseSearchServiceApplication
```

然后，要调用端点并查看 URI（如果将其放入浏览器，这些 URI 应解析到搜索服务应用程序端点的 WSDL 页面，这些端点实际上负责将搜索查询传递到索引），请运行以下单行命令：

```
Foreach ($pt in $ssa.endpoints) {$pt.ListenUris.AbsoluteUri}
```

你将返回一个 URL，该 URL 是 IIS 中 SharePoint Web 服务下站点的虚拟表示。

最后，如果你展开 SharePoint Web 服务 IIS 站点，并且一切正常，你将看到搜索服务端点已表示。右键单击搜索服务端点并浏览文件系统，以查看 `SearchService.svc` 文件的日期是否应为正确的日期，假设它没有被累积更新修改过。

那么，既然我们已经确定了搜索在 IIS 中已连接，并且这与场中搜索的内容一致，我们就了解了 Web 服务器在输入查询时使用的管道。SharePoint Web 服务器通过搜索查询和网站设置（SQSS）服务，以 WCF 发送请求的形式将查询发送到 `SearchService.svc`。发生这种情况时，你将在 ULS 中看到列出的 WCF 发送请求，并且它将指向 `SearchService.svc`。在 SharePoint 2010 中，搜索查询和网站设置服务负责安全修整和生成查询；然而，在 SharePoint 2013 中，SQSS 更像是一个中间人，将查询路由到查询处理组件。

SQSS 获取 WCF 发送请求，并将其发送到名为 `IMSQueryInternal` 的查询处理组件 Net.TCP 端点，这被称为 Juno 发送请求。在 ULS 中，你会看到它被列为 `JunoSendRequest`。从这里开始，查询处理器会为所请求的信息调用索引，这个调用被称为 Mars 查找运算符。同样，在 ULS 中，可以通过 `MarsLookupOperator` 找到它。而这一切最棒的地方在于，所有这些活动都关联着同一个关联 ID。这就是为什么当你尝试运行搜索并收到关联 ID 时，`Merge-SPLogFile` 会成为你的好帮手。换句话说，如果你在搜索框中输入一些查询词，然后提交搜索，却收到“抱歉，出错了”的提示，请抓住那个关联 ID，并沿着它追踪整个过程。

如果此过程中出现故障，请确保搜索端口是开放的。场内的各个服务器都需要能够通过 Windows Communication Framework 所使用的端口相互通信，以便 WCF 发送请求和使用 Net.TCP 的请求能够正常进行，该端口号是 808。搜索涉及的其他端口包括：搜索索引器使用的端口 16500 到 16519，以及 SharePoint 通信使用的两个端口 32843 和 32844。如果这些端口中有任何一个被关闭，搜索将会出现问题。

如果你遇到查询速度非常慢的情况，应检查 TCP Chimney 和 Task Offload 是否已禁用。要查看这两项的状态，请在命令行中运行以下命令：

```
Netsh int tcp show global  | findstr Chimney
Netsh int tcp show global | findstr "Task Offload"
```

要将它们都设置为禁用状态，只需运行：

```
Netsh int tcp set global chimney=disabled
```

“TCP Chimney Offload 是一种网络技术，有助于在网络数据传输期间将工作负载从 CPU 转移到网络适配器。” – TechNet

如果你遇到查询耗时过长的问题，请在 ULS 中查询“ExecuteQuery timings”，它将返回关于从索引中获取数据所涉及的各个步骤的指标。这将让你对问题有更深入的了解。可能是你的索引已损坏，或者运行索引的服务器没有足够的资源来达到搜索服务应用程序设定的性能水平。在 ULS 中查询“EndPointFailure”将快速显示有关搜索拓扑中任何出现问题的组件的信息。

关于 SQSS 服务，你可以在所有 SharePoint 服务器的服务页面上找到它。它只应在承载查询处理组件的服务器上运行或启动。如果你发现它在其他未运行查询处理组件的服务器上运行，则应取消预配它，因为搜索会处理此服务的启动，不应手动启动，除非是在运行查询处理组件的服务器上对该服务进行故障排除。这是一个最佳实践。

说到搜索出问题，我敢打赌最常见的情况是有人错误地修改了备用访问映射，和/或搜索的起始地址被设置为默认区域以外的区域。换句话说，本地 SharePoint 网站内容源的起始地址被设置为抓取内网、Internet、自定义或 Extranet 区域中的 URL，而不是设置为抓取默认区域的 URL。这里发生的情况是，爬网程序进入并索引了非默认区域（在此示例中，我们称之为 Stacy's Mom），然后它记录在 Stacy's Mom URL 内部及其下找到的所有内容。爬网程序完成后，它在索引中找到了所有以 Stacy's Mom 开头的各种 URL；例如：

*   `Stacysmom.com/records`

*   `Stacysmom.com/songs`

*   `Stacysmom.com/favoritefoods`

我们再假设默认区域叫做 JT。请记住，Stacy's Mom 只是默认区域 JT 的一个扩展区域。换句话说，Stacy's Mom 是 JT 的一个扩展。JT 区域不在 Stacy's Mom 内部，但 Stacy's Mom 和 JT 都将用户引导至相同的数据。默认区域 JT 是 Stacy's Mom 创建时所扩展的区域。在这种情况下，是为了使用基于表单的身份验证。

现在假设用户 Joe 导航到其中一个 JT 站点，并发出一个查询，例如搜索“热狗”，这是 Stacy's Mom 最喜欢的食物之一，同时也是 JT 最喜欢的食物之一。结果是什么都没返回。这不是因为 JT 不喜欢偶尔吃个热狗，他其实很喜欢热狗。Stacy's Mom 也是如此，两个 URL 下都有大量的热狗相关网站。用户知道这一点，所以他导航到 `stacysmom.com` 内的一个站点进行搜索，结果也是一无所获。原因是查询处理器接收了查询提交，即使查询是从任一站点发出的，它也会将 URL 中的非默认区域（Stacy's Mom）部分转换为 JT。它这样做是因为查询处理器知道 JT 是默认站点，并且（此处插入讽刺语气）起始地址不可能使用非默认区域进行爬网。换句话说，SharePoint 期望搜索的起始地址是默认区域 URL。SharePoint 假设使用了默认区域，因此它知道需要将来自非默认区域的查询进行转换，以便在索引中查找内容。

由于索引中充满了 Stacy's Mom 的 URL，当查找以 JT 开头的 URL 时，什么也找不到，因为请记住，爬网程序没有爬取 JT，它爬取的是 Stacy's Mom。并且，当起始地址不是默认区域时，爬网程序在构建索引时不会映射备用访问映射。

当用户从 JT 站点提交查询时，情况也是如此。索引会搜索以 JT（本例中的默认区域）开头的 URL，但由于爬网程序是从 Stacy's Mom 开始的，它不会在 Stacy's Mom 中找到 JT，因为 Stacy's Mom 不是默认区域，JT 才是默认区域；但 JT 没有被爬取，被爬取的是 Stacy's Mom，并且由于 Stacy's Mom 不是默认区域，爬网程序没有映射备用访问映射。这就是为什么你总是要爬取默认区域。爬网程序在爬取默认区域时，足够智能，能够知道从默认区域扩展出来的其他区域，并且在创建索引时，它会根据备用访问映射来映射这些扩展区域。查询处理器也期望这种行为，这就是为什么它在搜索索引之前会将 URL 转换为默认区域，因为它期望所有内容都从默认区域开始爬取。

避免尝试使用某些服务器名称映射，将`JT`映射到`Stacy's Mom`来临时补救这种情况。这只会让事情变得更糟。要使所有搜索结果正常工作，以及在排查搜索查询无结果返回的问题时，首先要做的是确定默认区域应该是什么，然后确保它确实是搜索服务应用程序内容源中的起始地址。如果你遇到`Office Web Apps`无法在悬停面板上提供文档预览的问题，请检查你是否是服务器名称映射的受害者。

如果你发现这种情况发生在你身上，请将所有内容设置成你想要的样子，例如确保默认区域的默认站点名称正确。验证搜索帐户是否可以在浏览器中打开它们。确保搜索服务应用程序中的起始地址正确使用了默认区域站点。重置索引，然后执行完全爬网。

除了在索引重置后立即执行完全爬网外，还有其他原因需要执行完全爬网。当内容源从未被爬取过、添加了爬网规则，或者如前所述，在修复损坏的索引时，都需要对内容源执行完全爬网。如果更改了默认爬网帐户，或者遇到大量增量爬网失败的情况，那么在这两种情况下也需要执行完全爬网。当发生以下任一情况时，系统会自动强制进行完全爬网：

*   搜索管理员停止了爬网

*   内容数据库被还原，或者被分离并重新附加

*   从未通过此`SSA`对该网站执行过完全爬网

*   被爬取地址的更改日志为空

其他需要手动启动完全爬网的原因包括：

*   在安装累积更新后立即执行

*   添加了新的托管属性并希望其立即生效时

*   正在使用`WSS 3.0`或`Moss 2007 SharePoint`，并希望重新索引`aspx`页面

当爬网完成时间异常长时，它可能已卡住。发生这种情况时，可以运行一个`SQL`查询来帮助确定问题是与爬网组件相关还是与爬网数据库相关。现在，请记住我之前关于直接从`SharePoint`数据库读取数据的建议，做个好管理员，先备份搜索管理数据库，然后将其还原到其他地方进行查询。

找到要查询的搜索管理数据库后，运行以下查询来查找任何未失败、未完成或未停止的爬网。

```sql
SELECT
hist.CrawlId, hist.CrawlType, hist.ContentSourceId, hist.StartTime, hist.Status, hist.SubStatus, hist.Request, ccState.ComponentID, ccState.Status as ccStatus, ccState.SuspendedCount
FROM [SEARCHDBNAME].[dbo][MSSCrawlHistory] AS hist WITH (nolock)
INNER JOIN
[SEARCHDBNAME].[dbo].[MSSCrawlComponentsState] AS ccState
ON hist.CrawlId = ccState.CrawlID
WHERE hist.Status Not In (5,11,12)
And hist.crawlId > 2
```

如果当前有爬网正在进行，运行上述`SQL`查询的结果将类似于图 7-8 所示。

![A449972_1_En_7_Fig8_HTML.jpg](img/A449972_1_En_7_Fig8_HTML.jpg)

图 7-8.

爬网在做什么？

这仅在最极端的故障排除情况下才会执行，不建议常规操作，因为这可能导致不受支持的状态。这就是我提到最好使用数据库备份来运行查询的原因。话虽如此，我刚刚在我的实验室场中运行了它，地球依然在围绕太阳旋转。一切正常。

这些结果中最有价值的部分是子状态及其含义。表 7-1 是一个速查表，用于解释状态和子状态的含义。

表 7-1.

爬网程序状态矩阵

| 状态 | 子状态 | 此组合的含义 | 爬网组件 | 数据库问题 |
| --- | --- | --- | --- | --- |
| 0 | 0 | 新爬网，请求启动 |   | X |
| 1 | 1 | 正在启动，添加起始地址 |   | X |
| 1 | 2 | 正在启动，等待爬网组件 | X |   |
| 4 | 1 | 正在爬网 |   |   |
| 4 | 2 | 正在爬网，未访问项加入队列 |   |   |
| 4 | 3 | 正在爬网，删除未访问项 |   | X |
| 4 | 4 | 正在爬网，等待所有数据库 |   | X |
| 5 | 0 | 启动失败（例如，另一个爬网已在运行） |   |   |
| 7 |   | 正在恢复 |   |   |
| 8 | 1 | 正在暂停，等待爬网组件暂停 | X |   |
| 8 | 2 | 正在暂停，完成暂停 |   | X |
| 9 |   | 已暂停 |   |   |
| 11 | 0 | 已完成 |   |   |
| 12 |   | 已停止 |   |   |
| 13 | 1 | 正在停止，等待爬网组件停止 | X |   |
| 13 | 2 | 正在停止，完成停止 |   | X |
| 14 | 1 | 正在完成，等待爬网组件完成 | X |   |
| 14 | 2 | 正在完成 |   | X |
| 14 | 4 | 正在完成，获取待处理删除项 |   | X |

表 7-1 取自`Brian Pendergrass`的博客文章，网址为 [`https://blogs.msdn.microsoft.com/sharepoint_strategery/2014/03/06/cheat-sheet-finding-the-real-crawl-state/`](https://blogs.msdn.microsoft.com/sharepoint_strategery/2014/03/06/cheat-sheet-finding-the-real-crawl-state/) 。

注意

关于此主题，`YouTube`上有一个不错的视频，网址为 [`https://www.youtube.com/watch?v=JxYMmCLhazY`](https://www.youtube.com/watch?v=JxYMmCLhazY) 。

当爬网完成时间远长于正常时间，且`ULS`日志未显示其仍在收集数据过程中时，表 7-1 非常有用。换句话说，您没有看到关于新内容的`DS86`和`AF7YN`事件`ID`，内容处理器也相当安静，即没有看到`AI3EF`、`AJPND`或`E5G1`事件`ID`，但爬网程序仍显示正在爬网。这就是为什么您应该对语料库中的项目数量有个大致概念。换句话说，了解索引的大小以及爬网通常需要多长时间完成。了解您的环境将有助于故障排除。

注意

当您开始遇到指向数据库为瓶颈的问题时，应检查事务日志是否已满、是否存在非连续空白空间，或者`SQL`是否磁盘空间不足。

此`PowerShell`脚本将在网格视图中生成一份非常酷的报告，可用于分析爬网。它允许您根据爬网类型和持续时间等进行排序。只需将`Stephen Swinney`分享给我、我现在分享给您的这段代码复制到`PowerShell`窗口中并按回车键，或者如果您想更高级一点，可以将其放入`ps1`文件中并调用该文件：

```
$numberOfResults = 1000
$contentSourceName = "Local SharePoint Sites"
[System.Reflection.Assembly]::LoadWithPartialName("Microsoft.Office.Server.Search.Administration")
$searchServiceApplication = Get-SPEnterpriseSearchServiceApplication
$contentSources = Get-SPEnterpriseSearchCrawlContentSource -SearchApplication $searchServiceApplication
$contentSource = $contentSources | ? { $_.Name -eq $contentSourceName }
$crawlLog = new-object Microsoft.Office.Server.Search.Administration.CrawlLog($searchServiceApplication)
$crawlHistory = $crawlLog.GetCrawlHistory($numberOfResults, $contentSource.Id)
$crawlHistory.Columns.Add("CrawlTypeName", [String]::Empty.GetType()) | Out-Null
# 标记爬网类型
$labeledCrawlHistory = $crawlHistory | % {
$_.CrawlTypeName = [Microsoft.Office.Server.Search.Administration.CrawlType]::Parse([Microsoft.Office.Server.Search.Administration.CrawlType], $_.CrawlType).ToString()
return $_
}
$labeledCrawlHistory | Out-GridView
```

你可以随心所欲地修改 `$numberOfResults` 变量或 `$ContentSourceName` 变量，以满足你的 SharePoint 需求。在读取信息时，删除爬网的爬网类型编号为 6，增量爬网的爬网类型编号为 2，完全爬网的爬网类型编号为 1。你可以通过向右滚动输出结果，在爬网类型名称列中查看爬网类型。图 7-9 显示了输出结果。

![A449972_1_En_7_Fig9_HTML.jpg](img/A449972_1_En_7_Fig9_HTML.jpg)

图 7-9.

一个电源网格输出

当你想要快速确定爬网的正常时间时，这非常有用。此外，你完全可以将内容通过管道输出到文件，然后在 Excel 中查看。如果你觉得电源网格不够实用，或者想要一份 SharePoint 之外的历史报告，我建议你使用 `export-csv` 命令，然后在 Excel 中打开它。

现在，既然你已经知道如何通过查看爬网日志历史来判断爬网是否应该完成，你就对如何排查问题有了更好的思路。同样重要的是，要深入了解爬网内部发生的情况以及其他可能影响问题的设置。你可以通过查看爬虫影响规则、爬网规则、内容源、爬网顺序、搜索性能级别以及内置的爬网运行状况报告来确定这些信息。此外，还有针对搜索另一端的报告，即查询运行状况报告和使用情况报告。

在设计爬网时，你需要确保在本地 SharePoint 网站内容源中包含 Web 应用程序默认区域的起始地址。你还需要创建一个人员内容源，用于爬网 MySite 主机 URL，具体使用 `http://MysiteHostURL` 还是 `https://mysitehostURL`，取决于你如何设置网站。同时，你还需要将 `sps3://mysitehostURL` 或 `sps3s://mysitehostURL` 作为人员内容源的起始地址之一。在设置好内容源之后，在对人员源进行首次爬网之前，请确保已设置用户配置文件服务应用程序的权限，以便爬网帐户勾选了“为搜索爬网程序检索人员数据”选项。然后，你需要安排爬网计划，确保人员内容源爬网完成，并且至少在本地 SharePoint 网站内容源爬网开始前两小时结束。这可以确保文档的结果块准确且完整。

如果你在本地 SharePoint 网站内容源爬网之后或同时爬网用户配置文件，搜索系统将无法像先爬网人员内容那样有效地标准化用户名。换句话说，如果你先爬网人员内容，并在爬网完成后等待几个小时再爬网本地 SharePoint 网站，那么由 A. Finkelstein、Alfred Finkelstein 和 AFinkel 创作的本地 SharePoint 网站中的文档将显示在同一个结果块中，而不会显示为不同作者创作，因为人员内容源已经将 AFinkel、A. Finkelstein 和 Alfred Finkelstein 标准化了。

如果有用户抱怨在搜索中看不到正确的结果，并且你已经验证了他们至少对这些项目拥有读取权限，那么你应该检查并确保这些项目所在的 Web 应用程序有一个起始地址，并且爬虫可以访问这些项目。在此之前或之后，假设你知道内容源中的起始地址，并且它们都是默认区域，那么请检查是否有爬网规则排除了该内容，以及库或列表是否正在被索引。如果所有这些条件都成立，请在爬网日志中找到该文档的文档 ID，然后打开 ULS Viewer，并在查看该文档 ID 的日志时执行爬网，正如我之前提到的，通过查看五个事件 ID 和文档的字符串。一旦你找到了两个关联 ID，你就能确定该文档是否已进入索引。中央管理中的爬网日志历史也会提供可用于做出此判断的信息，除非存在问题。

有时爬网规则会意外地排除文档，因此如果你已经验证了这一点，并且可以看到该项目正在进入索引，那么可能只是你的用户希望爬网更频繁地发生。也许此内容适合使用连续爬网的内容源，或者你可以通过增加此内容所在起始地址的增量爬网频率来解决问题。请记住，使用连续爬网的内容源不能优先于增量爬网，并且默认情况下连续爬网每 15 分钟发生一次。另一个需要记住的要点是，如果你对此内容存储的位置启用了连续爬网，那么连续爬网不会对任何超过三次未能成功进入索引的项目进行重试。并且，每 4 小时会有一个增量爬网自动在选择了连续爬网的内容源上运行，以清理并重新爬网任何返回错误的项目。这也是在故障排除中使用 ULS Viewer 的另一个原因。

当涉及到内容变更和爬虫的额外工作时，你可以做的一件事是使用 Active Directory 安全组来提供对 SharePoint 内容的访问，而不是直接将用户帐户添加到 SharePoint 组或 SharePoint 对象。原因是，当你直接使用 Active Directory 用户来提供访问权限时，每次移除一个用户，爬虫都必须对所有内容执行一次“仅安全”爬网。从资源角度来看，这可能会非常昂贵；而如果你使用 Active Directory 组，SharePoint 不会将对这些组的更改视为执行仅安全爬网的理由。如果你从 SharePoint 组或 SharePoint 对象中移除一个 Active Directory 组，那么将会发生一次仅安全爬网。

在排查爬网性能问题时，使用内容源和爬网计划来提高爬虫性能绝对是需要考虑的因素。需要考虑诸如正在爬网的数据语料库大小等因素；例如，网站集的大小。尽管你可以通过 `(get-spcontentdatabase <数据库名称>).disksizerequired` 找到数据库大小，但这并不能告诉你特定网站集占用了多少空间，除非数据库中只存储了一个网站集。因此，这里有几行非常酷的 PowerShell 命令可以告诉你一个网站集占用了多少空间。请在 SharePoint 管理 Shell 中运行以下命令：

```
$site = get-spsite 
$site.usage.storage / 1MB
```

你还需要考虑处理爬取、内容处理和索引的服务器（或服务器集群）的性能，如果可能的话，最好为其中一些角色使用专用服务器。我们稍后会详细讨论拓扑结构。如果你发现某些内容频繁变化，你可能希望将这些内容拆分成独立的内容源并进行持续爬取。或者，你可能只想使用一个具有增量爬取功能的内容源，该内容源具有更高的优先级且频率不低于 5 分钟。我也不建议将持续爬取的默认间隔从 15 分钟缩短到低于 5 分钟。以下是一行可用于将间隔设置为 5 分钟的代码：

```
(Get-SPEnterpriseSearchSrviceApplication).SetProperty("ContinuousCrawlInterval",)
```

换句话说，

```
(Get-SPEnterpriseSearchSrviceApplication).SetProperty("ContinuousCrawlInterval",5)
```

你设置的间隔越短，资源需求就越大，因此在考虑这一点时，你还需要了解搜索服务的性能水平。默认情况下，搜索服务应用程序的性能级别设置为“缩减”。搜索性能有三种设置：

*   缩减

*   部分缩减

*   最大

表 7-2 列出了这三个不同级别及其含义。

表 7-2.

搜索性能级别

| 级别 | 线程总数 |
| --- | --- |
| 缩减 | 线程数与处理器数量相同（例如，4 个处理器，4 个线程） |
| 部分缩减 | 处理器数量的 4 倍（例如，4 个处理器，16 个线程） |
| 最大 | 处理器数量的 16 倍（例如，4 个处理器，64 个线程） |

如果你的搜索开始出现问题，可能是环境中发生的变化量与性能级别不匹配，或者可能是初级管理员创建了一个爬虫影响规则，该规则从变化频率较高的站点一次性选择大量文档。有时，降低性能级别能达到预期效果，而有时提高性能级别才是你需要的。你只需要监控搜索基础架构中服务器上的资源即可。以下是检查性能级别的方法：

```
Get-SPEnterpriseSearchService
```

运行此命令后，你将看到如图 7-10 所示的输出。

![A449972_1_En_7_Fig10_HTML.jpg](img/A449972_1_En_7_Fig10_HTML.jpg)

图 7-10.

默认级别为“缩减”

请记住，提高性能级别后，搜索在运行时将占用处理器上更多的线程，这可能导致需要增加服务器内存，因为处理器可能需要额外的内存才能有效运行在更高的搜索性能级别上。

说到有效运行，请不要爬取不相关的内容和复杂的 URL。你会发现，通过不爬取复杂的 URL，你的索引会干净得多。相反，如果你爬取复杂的 URL（包含“?”），你的爬取数据库将充满冗余链接，进而导致索引错误地膨胀。你可以使用爬取规则来排除不相关的内容。

微软建议，对于 1000 万个或更少项目的索引，驱动器大小应为 500GB。此大小会根据被索引内容的类型而变化。

在一篇 TechNet 文章中，微软详细介绍了针对小型、中型和大型搜索场的大小建议和拓扑结构（[`https://technet.microsoft.com/en-us/library/dn727116.aspx`](https://technet.microsoft.com/en-us/library/dn727116.aspx)）。你需要准备好随着用户开始向你的场中注入更多数据而扩展存储。随着场中数据量的增加，你将需要增加内容处理组件的数量以缩短爬取窗口。这是一个平衡行为，你需要随着进展不断修改搜索拓扑。

最小化爬取对用户体验影响的一种方法是让爬取服务器爬取自身，或者爬取不用于服务用户页面请求的服务器。另一种理解方式是，运行爬虫或其他搜索角色（可能是所有搜索角色）的应用程序服务器，不会爬取最终用户请求页面时使用的服务器；因为它是一个应用程序服务器，而不是 Web 前端。在一个包含一个应用程序服务器、一个 Web 前端服务器和一个数据库服务器的场中，常见配置是将索引组件和查询处理组件放在 Web 前端服务器上，而将搜索管理、爬虫和内容处理组件放在应用程序服务器上。

如果你遇到与爬取相关的性能问题，即服务器响应时间变慢，那么是时候为那台服务器增加性能了。增加 CPU、RAM，并为其配备更快的磁盘。当你的爬取处理内容耗时过长时，你可以提高性能级别，并为实际运行内容处理组件的服务器提供更多 CPU。如果你只有一个内容处理器，你可以添加更多，但你会发现平衡行为在这里也同样适用，因为索引组件必须足够强大，以处理所有被处理并发送给它们的内容，同时还要处理来自查询处理组件的用户请求。如果索引组件处理缓慢，你应该为这些服务器增加 I/O 资源。

在对服务器资源进行更改之前，如果可能，你应该考虑向现有服务器添加更多搜索组件。因此，要扩展你的拓扑，你需要了解拓扑布局。如果你不确定你的搜索拓扑，可以在管理中心中的搜索服务应用程序中找到它，或者运行以下 PowerShell 命令来查找拓扑：

```
$ssa = Get-SPServiceApplication –Name "Search Service Application"
$active = Get-SPEnterpriseSearchTopology -SearchApplication $ssa -Active
Get-SPEnterpriseSearchComponent -SearchTopology $active
```

这将为你提供 SharePoint 对象模型搜索拓扑中的活动搜索组件，并为你提供每个组件的名称、服务器名称以及关联的 GUID。要更清晰地查看此信息，请在将搜索服务应用程序实例化到 `$ssa` 变量后，运行以下 PowerShell 命令：

```
get-spenterprisesearchstatus -SearchApplication $ssa -Detailed -Text
```

如果出现错误，请确保在运行此行时使用了正确的名称：

```
$ssa = Get-SPServiceApplication –Name "Search Service Application"
```

你的搜索服务应用程序的名称就是你在查看管理服务应用程序时看到的名称。如果你正在查找磁盘上索引的位置，可以运行以下命令：

```
(Get-SPEnterpriseSearchServiceInstance).components
```

如果你看到两个位置，请不要惊慌。这意味着在安装 SharePoint 时，选择了将部分文件移出操作系统驱动器的选项，而对于搜索索引，无论你选择哪个选项，某些文件都会保留。在我看来，这属于那种“你可以做，但不一定非要做”的事情。如果你在安装二进制文件时保留默认位置，SharePoint 也能正常运行；但是，如果你希望操作系统驱动器减少写入操作，请将可以移动的内容移到另一个驱动器。

请记住，如果应用程序服务器管理服务定时器作业无法正常工作，那么一切都将无望。此作业必须正常运行，SharePoint 才能工作，并且它每分钟触发一次。因此，如果你在 `services.msc` 中看到 SharePoint 定时器服务正在运行，请确保它所严重依赖的服务也在运行。如果没有 SSP 作业控制服务在线，就会出现各种问题，而这些问题不一定表明 SSP 作业控制服务是罪魁祸首。使用以下 PowerShell 命令检查 SSP 作业控制服务，如前所述：

```
(Get-SPFarm).Servers[""].ServiceInstances | where {$_.typename –eq "SSP Job Control Service"}
```

通常情况下，此服务永远不会停止，但很容易被某些 PowerShell 脚本意外停止。如果发生这种情况，只需将其实例化到一个变量中并进行配置，或者将那一行代码用括号括起来并调用配置方法，如下所示：

```
((Get-SPFarm).Servers[""].ServiceInstances | where {$_.typename –eq "SSP Job Control Service"}).Provision()
```

如果你收到一条关于无法使用零 (0) 个参数调用 `Provision` 的奇怪消息（我有时见过），你可以像这样运行它：

```
((Get-SPFarm).Servers[""].ServiceInstances | where {$_.typename –eq "SSP Job Control Service"}).Provision($true)
```

我只在处理分布式缓存时见过这种情况，即 PowerShell 报错说 provision 方法没有参数，但我想无论如何还是在这里提一下，以防你的服务器场中遇到此问题。

中央管理中的爬网运行状况报告对于识别可能导致搜索性能不佳的各种组件非常有用。你可以获取有关爬网速率、延迟、新鲜度、CPU 和内存负载、内容处理活动、爬网队列和连续爬网的信息。这些报告有助于诊断与搜索相关的问题，并且通常能让你清楚地了解哪些服务器可能需要更多资源。

通过查看这些报告并监控搜索过程，你可能会决定扩展搜索拓扑。在准备更改服务器场拓扑时，请确保没有正在进行的爬网。更改搜索拓扑的高级过程取决于索引中是否有项目。如果你的索引相对较小，或者你不介意重新爬取数据语料库，则可以考虑在更改搜索拓扑之前重置索引。

如果你正在处理一个索引为空的搜索拓扑，以下是更改搜索拓扑的高级步骤：

*   确保没有正在进行的爬网

*   在将成为新拓扑一部分的每台服务器上启动搜索服务实例

*   创建一个新的空搜索拓扑

*   将搜索组件添加到新的搜索拓扑中

*   激活新拓扑

*   验证新拓扑是否已激活

*   移除非活动组件（可选，但建议执行）

以下是 Scott Fawley 用来实现此目的的 PowerShell 脚本，假设你已经确认没有正在进行的爬网。

# 加载 SharePoint 管理 Shell

```powershell
Add-PSSnapin Microsoft.SharePoint.PowerShell -EA 0
```

# 在将成为新拓扑的一部分的每台服务器上启动搜索服务实例

```powershell
$HOSTA = GET-SPENTERPRISESEARCHSERVICEINSTANCE -IDENTITY "sfawley-2013"
$HOSTB = GET-SPENTERPRISESEARCHSERVICEINSTANCE -IDENTITY "sfawley-2013-ap"
START-SPENTERPRISESEARCHSERVICEINSTANCE -IDENTITY $HOSTA
START-SPENTERPRISESEARCHSERVICEINSTANCE -IDENTITY $HOSTB
```

# 通过运行以下命令等待所有服务器显示服务在线

```powershell
GET-SPENTERPRISESEARCHSERVICEINSTANCE -IDENTITY ""
$host1 = "sfawley-2013"
$host2 = "sfawley-2013-ap"
```

# 创建一个新的空搜索拓扑

```powershell
$SSA = GET-SPENTERPRISESEARCHSERVICEAPPLICATION
$Clone = NEW-SPENTERPRISESEARCHTOPOLOGY -SEARCHAPPLICATION $SSA
```

# 添加新组件

```powershell
New-SPEnterpriseSearchAdminComponent –SearchTopology $clone -SearchServiceInstance $host1
New-SPEnterpriseSearchContentProcessingComponent –SearchTopology $clone -SearchServiceInstance $host2
New-SPEnterpriseSearchAnalyticsProcessingComponent –SearchTopology $clone -SearchServiceInstance $host2
New-SPEnterpriseSearchCrawlComponent –SearchTopology $clone -SearchServiceInstance $host2
New-SPEnterpriseSearchIndexComponent –SearchTopology $clone -SearchServiceInstance $host1 -RootDirectory "D:\SharePointIndex\Partition 0"
New-SPEnterpriseSearchIndexComponent –SearchTopology $clone -SearchServiceInstance $host2 -RootDirectory "D:\SharePointIndex\Partition 0"
New-SPEnterpriseSearchQueryProcessingComponent –SearchTopology $clone -SearchServiceInstance $host1
New-SPEnterpriseSearchQueryProcessingComponent –SearchTopology $clone -SearchServiceInstance $host2
```

# 激活新拓扑

```powershell
SET-SPENTERPRISESEARCHTOPOLOGY -IDENTITY $Clone
```

# 移除非活动组件

```powershell
$sa = Get-SPEnterpriseSearchServiceApplication
foreach($topo in (Get-SPEnterpriseSearchTopology -SearchApplication $sa |
?{$_.State -eq "Inactive"}))
{
Remove-SPEnterpriseSearchTopology -Identity $topo -Confirm:$false
}
```

## 注意

在运行脚本之前，请确保 `D:\SharePointIndex\Partition 0` 路径存在，并确保该路径为空。要修改搜索拓扑，你必须克隆拓扑，进行修改，然后将克隆设置为活动拓扑。

如果你曾经处理过分布式缓存，出于某种原因与它斗争，并且你决定为了配置它而需要从服务器场中移除一台服务器然后再将其添加回来，那么在从服务器场中移除该服务器之前，请确保该服务器没有运行任何爬网组件或其他搜索组件。如果你未能做到这一点，你的搜索管理组件很可能会出现问题，并报告无法联系到某某位置的某某组件。以下是我所说的一个例子：

```
管理状态：搜索服务无法连接到托管管理组件的计算机。请验证搜索应用程序“Search Service Application”中的管理组件“6fb84e80-2d1b-4f24-a49f-d0b9132c370b”处于良好状态，然后重试。
```

在这种情况下，工程师在修改拓扑之前从服务器场中移除了该服务器，结果导致搜索管理服务损坏。修复方法是重建搜索服务应用程序。

当需要向索引中已有数据的服务器场添加新的索引分区时，你必须确保拥有搜索服务应用程序的良好备份，当前活动拓扑是健康的，并且你有足够的磁盘空间来创建新的索引分区。这篇 TechNet 文章提供了关于进行备份的合理指导（[`https://technet.microsoft.com/en-us/library/ee748635.aspx`](https://technet.microsoft.com/en-us/library/ee748635.aspx)）。

关于为新分区和副本（或新副本）请求索引磁盘大小的一个实用经验法则是：使用与当前索引磁盘相同大小的磁盘，并为所有磁盘上的增长预留相等的空间，然后创建新索引。创建新索引所需的可用空间量取决于索引当前拥有的分区数量以及正在添加的分区数量。例如，假设索引当前有两个分区，并且正在添加一个额外分区；那么确定所需可用空间的公式为 100% × 1 / (2 + 2*1)，即所有驱动器上 25% 的可用空间。为安全起见，您应该在该数值上增加一个缓冲量。其计算方式是：100% 乘以正在添加的分区数量，再除以 2 个现有分区加上 2 倍正在添加的分区数量的乘积。例如，如果我们向只有一个分区的索引添加两个分区，那么公式为 100% × 2 / (1 + 2*2) 或 200% / 5，即 40% 的可用空间。

在创建搜索服务应用程序的备份，并且磁盘已就位且具有足够的可用空间后，以下是添加分区的高级步骤。

1.  在所有您想要为其添加新索引分区副本的服务器上启动搜索服务实例。

2.  等待搜索服务实例运行起来。

3.  克隆活动搜索拓扑。

4.  以正确的数量添加一个新的索引分区；如果您在主机 A 和 B 上有一个带副本的索引，那么当您创建新的索引分区时，您将在主机 C 和 D 上创建副本。

5.  通过检查搜索服务应用程序是否正在运行来确定索引是否已完全复制，并且在它运行之前不要继续。

6.  一旦索引完全复制，激活克隆的拓扑并启动索引重新分区过程。

7.  在新的管理 shell 中，监控索引重新分区过程的进度。

8.  找到每个现有索引分区的主索引副本，以便您进行监控。

9.  监控每个主索引组件的重新分区进度。

10. 监控索引到新副本的分布情况。

11. 验证搜索拓扑激活是否已完成。

12. 在所有最初托管索引组件的服务器上重启主机节点控制器（在所有这项工作开始之前）。一次重启一个，并在重启下一个主机节点控制器之前检查至少有一个索引组件显示正在运行。

13. 恢复搜索服务应用程序。

请注意，此过程不同于获取现有索引并在场中的另一台服务器上为其创建副本。这两个过程在某种程度上相似，然后出现分歧，从而使它们不同。当您希望使场具有容错能力时，您会创建索引的副本。当您需要索引超过 1000 万个项目时，您会创建一个新的索引分区。官方的 Microsoft 指南建议在数据语料库中每增加 1000 万个项目就创建一个新索引。

以下是创建现有索引副本的高级步骤。

1.  确保当前拓扑运行正常。

2.  在所有您想要为其添加现有索引分区副本的服务器上启动搜索服务实例。

3.  等待搜索服务实例运行起来。

4.  克隆活动搜索拓扑。

5.  添加新的索引组件并将其与一个分区关联。

6.  激活克隆的拓扑。

7.  验证新的克隆拓扑是否运行正常。

8.  监控现有索引的分布，直到其状态从降级变为活动。

9.  验证搜索拓扑激活是否已完成。

10. 在所有托管索引组件（代表主索引副本或任何其他索引副本）的服务器上重启 SharePoint 搜索主机控制器服务（在重新分区之前）。

11. 恢复搜索服务应用程序。

额外的副本是您在服务器之间分担索引负载的方式。当您拥有中到大型数据语义库（超过 1000 万个项目）时，您将需要添加一个或多个额外的索引分区，而不是仅仅添加副本，以便所有项目都能进入索引。而且，正如我之前提到的，如果您现有的索引在分区中有两个副本，那么您应该计划在新分区中也有两个副本，这意味着您需要两台服务器。添加新分区的过程与添加新副本的过程不同，因为您必须等待索引完全复制后才能激活克隆的拓扑。

以下是用于添加新分区的 PowerShell 代码以及一些有用的注释：

```powershell
# 确保当前拓扑运行正常
Get-SPEnterpriseSearchStatus .
# 在所有您想要为其添加新索引分区副本的服务器上启动搜索服务实例
$ = Get-SPEnterpriseSearchServiceInstance -Identity ""
Start-SPEnterpriseSearchServiceInstance -Identity $
$hostC = Get-SPEnterpriseSearchServiceInstance -Identity "Server3"
Start-SPEnterpriseSearchServiceInstance -Identity $hostC
$hostD = Get-SPEnterpriseSearchServiceInstance -Identity "Server4"
Start-SPEnterpriseSearchServiceInstance -Identity $hostD
# 等待搜索服务实例运行起来
Get-SPEnterpriseSearchServiceInstance -Identity $
Get-SPEnterpriseSearchServiceInstance -Identity $hostC
Get-SPEnterpriseSearchServiceInstance -Identity $hostD
# 克隆活动搜索拓扑
$ssa = Get-SPEnterpriseSearchServiceApplication
$active = Get-SPEnterpriseSearchTopology -SearchApplication $ssa -Active
$clone = New-SPEnterpriseSearchTopology -SearchApplication $ssa -Clone -SearchTopology $active
```

> **注意**
> 记下克隆的 GUID

```powershell
# 通过添加一个或多个索引组件并将其与新索引分区关联来添加新的索引分区。我们建议您为新索引分区创建与现有分区相同数量的索引副本。对于每个新的索引组件，在 Windows PowerShell 命令提示符下，键入以下命令：
# 如果您在主机 A 和主机 B 上有一个现有的索引分区 0 及其索引副本，那么您将需要添加一个在主机 C 和主机 D 上具有索引副本的新索引分区：
New-SPEnterpriseSearchIndexComponent -SearchTopology $clone -SearchServiceInstance $hostC -IndexPartition 1
New-SPEnterpriseSearchIndexComponent -SearchTopology $clone -SearchServiceInstance $hostD -IndexPartition 1
# 通过检查搜索服务应用程序是否正在运行来确定索引是否已完全复制，并且在它运行之前不要继续
# 验证搜索服务应用程序是否正在运行。在 Windows PowerShell 命令提示符下，键入以下命令：
$ssa.IsPaused() -ne 0
```

> **注意**
> 如果此命令返回 `False`，则搜索服务应用程序正在运行，可以继续。但是，如果此命令返回 `True`，则搜索服务应用程序已暂停，您需要先启动它才能继续；它可能因重新分区而暂停，只需让其完成即可。如果搜索服务应用程序已暂停，您需要等待它完成，然后才能继续激活克隆。您可以使用 [`https://technet.microsoft.com/en-us/library/dn745901.aspx`](https://technet.microsoft.com/en-us/library/dn745901.aspx) 上的指南来排查索引暂停问题。该文章的部分内容也出现在本章中，稍后会提到。

```powershell
# 一旦索引完全复制，激活克隆拓扑并开始索引重新分区过程
$ssa.PauseForIndexRepartitioning()
Set-SPEnterpriseSearchTopology -Identity $clone
# 在新的管理 Shell 中，监控索引重新分区过程的进度
# 查找每个现有索引分区的主索引副本，以便进行监控
$ssa = Get-SPEnterpriseSearchServiceApplication
Get-SPEnterpriseSearchStatus -SearchApplication $ssa -Text
```

此命令返回索引组件列表及其属性。主索引组件会显示属性 `Primary: True`。

```
Name      : IndexComponent1
State     : Active
Primary   : False
Partition : 0
Host      : 2013appw2k12
Name      : Cell:IndexComponent1- SP65b7a6475e9bI.0.0
State     : Active
Primary   : False
Partition : 0
Name      : IndexComponent2
State     : Active
Primary   : True
Partition : 0
Host      : 2013app2
Name      : Cell:IndexComponent2-SP65b7a6475e9bI.1.0
State     : Active
Primary   : True
Partition : 0
```

```powershell
# 监控每个主索引组件的重新分区进度
Get-SPEnterpriseSearchStatus -SearchApplication $ssa -Healthreport -Component <Index component name> | ? { ($_.name -match "repart") -or ( $_.name -match "splitting") } | ft -AutoSize Name, Message
```

`<Index component name>` 是你在上一步中找到的主索引组件的名称。在此示例中，该名称为 `IndexComponent2`。

持续观察每个主索引组件的命令输出。输出包含索引重新分区进度的相关信息。在索引重新分区的初始阶段，你会看到类似以下内容：

```
Name                                              Message
----                                              -------
repartition_component_state[SP...]                Pending
```

索引重新分区过程的主要阶段会拆分索引分区，你会看到类似以下内容：

```
Name                                              Message
----                                              -------
index splitting: current fusion progress[SP...]   
index splitting: splitting state [SP...]          Index splitter running fusion, building: 
repartition_component_state [SP...]               Splitting
```

值得庆幸的是，输出中有一个百分比值，指示重新分区过程的大致进度。

对所有主索引组件持续运行此命令，直到命令不再返回任何值。一旦命令只返回一个新行，索引重新分区过程即告完成。重新分区后的索引将开始复制并分发到各服务器，这很可能需要几个小时。

# 监控索引向新副本的分发情况

为此，请验证新拓扑是否已激活，并且所有搜索组件均运行正常。

在第二个 SharePoint 2013 管理 Shell 的 Windows PowerShell 命令提示符下，键入以下命令：

```
Get-SPEnterpriseSearchStatus -SearchApplication $ssa | ft -AutoSize Name, State, Details
```

在索引向新索引副本分发期间，添加的索引副本将返回状态 `Degraded`。当输出中所有索引组件都返回状态 `Active` 时，分发完成。这可能需要几个小时。

在此过程中，你会在搜索服务应用程序中看到黄色三角形，因为并非所有组件都完全在线。例如，当你暂停搜索服务应用程序以进行索引重新分区时，查询处理组件已被挂起。这就是你在输出中看到查询处理组件状态为 `Unknown` 的原因。

此时，你打开了两个 SharePoint PowerShell 会话。返回到最初的 SharePoint 管理 Shell，即整个过程开始的第一个 Shell，验证搜索拓扑激活是否已完成。你应该会看到一个新的空 PowerShell 行。

在重新分区之前，在所有托管索引组件（代表主索引副本或任何其他索引副本）的服务器上，重新启动 SharePoint 搜索主机控制器服务。

执行此步骤可在重新分区搜索索引后获得正确的文档计数并释放内存。如果你决定不执行此步骤，则需要几天时间和一些索引迭代，内存使用量才会逐渐减少，并且文档计数（由 PowerShell cmdlet 返回以及在管理中心搜索管理页面中显示）才会正确。

**注意**

为避免查询中断，请确保在重新启动 SharePoint 搜索主机控制器服务之前，每个索引分区至少有一个索引组件返回 `Running` 状态。

请勿使用 SharePoint 管理中心网站上的“服务器上的服务”页面来重新启动此服务。

- 要停止 SharePoint 搜索主机控制器，请键入以下命令：`net stop spsearchhostcontroller`
- 要重新启动 SharePoint 搜索主机控制器，请键入以下命令：`net start spsearchhostcontroller`

```
# 恢复搜索服务应用程序。
$ssa.ResumeAfterIndexRepartitioning()
```

呼，需要考虑的事情真多！

**注意**

当你运行 `$ssa.IsPaused() -ne 0` 时，搜索服务应用程序未被暂停非常重要；如果它被暂停了，你需要在继续之前将其启动。同样至关重要的是，在激活新拓扑之前，所有搜索组件都必须返回 `active` 状态。

使用空索引确实要容易得多，但有时在推出新的 SharePoint 时，很难预测未来的情况。如果你知道索引最终会有多大，并且有额外的资金来按照最终状态所需的方式构建服务器场，那么我建议在索引为空时从一开始就这样做。以下是在现有分区内创建副本的方法。我会说使用 PowerShell；但重点是什么，这是在 SharePoint 2013 或 2016 中执行任何搜索拓扑更改的唯一方法。