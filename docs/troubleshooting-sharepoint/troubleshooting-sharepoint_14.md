# 重复此命令，直到所有搜索组件（包括新的索引组件）都输出“活动”状态。对于大型搜索索引，此过程可能需要数小时。

一旦 `Get-SPEnterpriseSearchStatus -SearchApplication $ssa –Text` 命令为索引组件返回“活动”状态，则复制完成，索引将重新开始索引。您可以使用此过程将索引从一台服务器移动到另一台服务器。在移除现有索引副本之前，请确保您有另一个正常工作的副本。这对于您要移动的任何组件都适用；在移除之前，请确保该组件存在于另一台服务器上并已激活。

要移除一个现有的活动组件，您需要创建一个搜索拓扑的克隆，然后从该克隆中移除该组件。组件移除后，您可以激活该克隆。以下是用于移除组件的命令：

```
Remove-SPEnterpriseSearchComponent -Identity  -SearchTopology $clone
```

移动搜索组件的过程已在“更改搜索拓扑”中讨论过，但这里再次列出高级步骤，因为有时根据您要移动的组件，您可能需要多次克隆。并且，这能让我们很好地总结如何处理搜索以及排查拓扑问题（这些问题通常需要您创建新组件）：

*   创建一个克隆
*   向克隆添加新组件
*   激活该克隆
*   确保新拓扑正常运行
*   再次克隆拓扑
*   移除不需要的组件
*   再次激活该克隆

注意

在移动查询处理组件时，此过程非常重要。在移除查询处理组件之前，您必须拥有两个查询处理组件。

在排查搜索问题时，创建新组件并不总是正确的解决方案。首先应该查看 ULS 日志，以及事件查看器中的应用程序和系统日志。Max Melcher（MCSE、MCPD）在 [`https://melcher.it/2014/10/hes-dead-jim-sharepoint-2013-search-troubleshooting/`](https://melcher.it/2014/10/hes-dead-jim-sharepoint-2013-search-troubleshooting/) 上撰写了一篇关于他遇到的索引降级或碎片问题的优秀博客文章。在那篇文章中，有一些很好的屏幕截图和 ULS 日志摘录，其中 SharePoint 报告了索引碎片问题。

```
"SearchServiceApplication::Execute–Exception: Microsoft.SharePoint.SPException: Tried IMS endpoints for operation Execute: Cannot plan query for index system SP2f28f6df0f54\. Index fragment '1' has no available cells. Cell statuses: [Cell I.0.1 on node IndexComponent3: Cell status is set to 'not available' (cell out of sync or seeding)] at Microsoft.Office.Server.Search.Query.Ims.LoadBalancer.RoundRobinLoadBalancerContext.NextEndpoint(String operationName, String failMessage) at Microsoft.Office.Server.Search.Administration.SearchServiceApplication._ImsQueryInternalType.DoSpLoadBalancedImsOpT at Microsoft.Office.Server.Search.Administration.SearchServiceApplication.... fe0fc09c-8c99-b017-25c9-d3feac78a369" – M. Melcher
```

在这种情况下，只需简单的索引重置即可解决问题。当遇到索引问题时，您绝对应该先尝试重置，确保索引事先未被暂停，然后再采取更激烈的措施，例如还原搜索服务应用程序。并且一如既往，在进行任何更改之前，请确保搜索未在爬网。

在重置索引之前，请确保搜索未被暂停。当您知道搜索暂停的原因后，可以恢复搜索。但是，如果您不确定搜索为何暂停，则应使用表 7-3 中的 PowerShell 命令来确定原因以及应采取的措施。否则，可能会导致索引丢失或索引损坏（假设索引尚未损坏）。



表 7-3.

处理暂停的搜索

| 命令 | 如果命令返回 True，则搜索服务应用程序因以下原因暂停 | 操作 |
| --- | --- | --- |
| ($ssa.IsPaused() -band 0x01) -ne 0 | 爬网组件或爬网数据库的数量正在发生变化。 | 等待拓扑更改完成。 |
| ($ssa.IsPaused() -band 0x02) -ne 0 | 备份或还原过程正在进行中。 | 等待备份或还原完成。过程完成后，运行命令 `$ssa.ForceResume(0x02)` 进行验证。有关详细信息，请参阅在 SharePoint 2013 中还原搜索服务应用程序。[`https://technet.microsoft.com/en-us/library/ee748654%28v=office.15%29.aspx`](https://technet.microsoft.com/en-us/library/ee748654%28v=office.15%29.aspx) |
| ($ssa.IsPaused() -band 0x04) -ne 0 | 卷影复制服务 (VSS) 的备份正在进行中。 | 等待备份完成。VSS 备份完成后，运行命令 `$ssa.ForceResume(0x02)` 进行验证。 |
| ($ssa.IsPaused() -band 0x08) -ne 0 | 搜索拓扑中承载查询组件的一个或多个服务器处于脱机状态。 | 等待服务器再次可用。 |
| ($ssa.IsPaused() -band 0x20) -ne 0 | 搜索拓扑中的一个或多个爬网数据库正在重新平衡。 | 等待操作完成。 |
| ($ssa.IsPaused() -band 0x40) -ne 0 | 搜索拓扑中的一个或多个链接数据库正在重新平衡。 | 等待操作完成。 |
| ($ssa.IsPaused() -band 0x80) -ne 0 | 管理员已手动暂停搜索服务应用程序。 | 如果你知道原因，可以恢复搜索服务应用程序。运行命令 `$ssa.resume()` 以恢复搜索服务应用程序。如果你不知道原因，请查明为何有人手动暂停了搜索服务应用程序。 |
| ($ssa.IsPaused() -band 0x100) -ne 0 | 搜索索引正在被删除。 | 等待搜索索引被删除。 |
| ($ssa.IsPaused() -band 0x200) -ne 0 | 搜索索引正在被重新分区。 | 等待操作完成。 |

如果你遇到某个网站未被索引，并且你没有设置爬网规则将其排除，请确保该网站设置允许其被索引。打开“网站设置”，在“搜索”部分下查找“搜索和脱机可用性”。确保“允许此网站出现在搜索结果中？”选项设置为“是”。如果你正在处理一个匿名网站，该网站未出现在搜索结果中，将“索引 ASPX 页面内容”从默认的“如果此网站包含细粒度权限，则不索引 Web 部件”更改为“始终索引此网站上的 Web 部件”，这在我过去处理匿名网站在搜索结果中显示内容的问题时曾修复过问题。你可以使用此页面上的“重新索引网站”按钮，强制在下一次爬网期间对整个网站进行爬网。你可以在列表和库的高级设置页面上找到“重新索引列表”或“重新索引库”按钮。如果你发现该按钮呈灰色，那是因为“允许此列表中的项目出现在搜索结果中”已更改为“否”，或者对于未索引的系统列表，默认设置为“否”。

有时你只是想了解搜索服务应用程序的一些信息，而之前分享的这些 PowerShell 命令就是获取该拓扑的地方：

```
$ssa = Get-SPServiceApplication –Name "Search Service Application"
$active = Get-SPEnterpriseSearchTopology -SearchApplication $ssa -Active
Get-SPEnterpriseSearchComponent -SearchTopology $active
```

我在这里再次分享它们，因为所有这些搜索相关的东西很容易在你脑海中变成一团乱麻，而这个小技巧值得提两次。要使这些命令在你的环境中生效，你唯一需要做的就是替换搜索服务应用程序的名称。

有时你可能想要重置索引，但搜索服务应用程序页面无法打开。如果发生这种情况，或者你只是想成为一个 PowerShell 高手，请从 SharePoint 管理 Shell 运行以下命令来重置索引：

```
$ssa = Get-SPEnterpriseSearchServiceApplication
$disableAlerts = $true
$ignoreUnreachableServer = $true
$ssa.reset($disableAlerts, $ignoreUnreachableServer)
if (-not $?) {
Write-Error "Reset failed"
}
```

Kristopher Loranger 在他的博客文章中写了一篇关于修复似乎卡住的索引的优秀博文，上述命令就是从该文章中摘录的：[`https://blogs.msdn.microsoft.com/kristopherloranger/2014/09/26/sharepoint-2013-on-prem-reset-index-stuck-resolution/`](https://blogs.msdn.microsoft.com/kristopherloranger/2014/09/26/sharepoint-2013-on-prem-reset-index-stuck-resolution/)。我强烈建议你导航到这篇文章，将其复制到你的 OneNote 中，并将这篇精彩的帖子收藏起来！

“当你重置搜索索引时，所有内容会立即从搜索索引中移除，用户将无法检索搜索结果。重置搜索索引后，你必须对一个或多个内容源执行完全爬网，以创建新的搜索索引。当完全爬网完成并创建新的搜索索引后，用户将能够再次检索搜索结果。” – TechNet，微软

如果你遇到搜索在某个服务器上运行，但该服务器不在搜索拓扑中的情况，你可以感谢 Scott Fawley 提供这个小技巧：

```
$svc = Get-SPEnterpriseSearchServiceInstance -Local
$svc
$svc.Unprovision()
```

通过单独运行 `$svc`，你可以在禁用它之前确保你拥有正确的服务实例。这些命令需要在不应参与搜索的服务器上运行。

当涉及到通过 PowerShell 处理爬网时，这里有一些命令，正如 Stephen Swinney 常说的，你应该将其加入你的武器库：

停止特定爬网：

```
$searchapp = Get-SPEnterpriseSearchServiceApplication "NameofSearchService application"
$contentsource = Get-SPEnterpriseSearchCrawlContentSource "NameofContentsource" -SearchApplication $searchapp
$contentsource.StopCrawl()
```

只需将 NameOfSearchService application 和 NameOfContentSource 修改为符合你的要求和环境的值。

以下命令停止所有爬网（确保你拥有正确的搜索应用程序名称）：

```
Get-SPEnterpriseSearchCrawlContentSource -SearchApplication "SharePoint Search Service" | ForEach-Object {
if ($_.CrawlStatus -ne "Idle")
{
Write-Host "正在停止内容源 $($_.Name) 当前正在运行的爬网..."
$_.StopCrawl()
do { Start-Sleep -Seconds 1 }
while ($_.CrawlStatus -ne "Idle")
}
}
```

请记住，如果你要重新启动爬网，请先爬网人员内容源，让其完成，然后等待两个小时再爬网本地 SharePoint 网站和其他内容源，以便用户名能够标准化。此外，在决定重新创建拓扑之前，始终先查看日志并寻找根本原因。首先尝试侵入性较小的策略。

当搜索节点控制器在启动时卡住，并且服务器上的服务仅显示为“正在启动”时，你可以运行来自德国汉堡的 SharePoint 架构师 Marco Wiedemeyer 编写的以下 PowerShell 命令来启动节点：



```
$acl = Get-Acl HKLM:\System\CurrentControlSet\Control\ComputerName
$person = [System.Security.Principal.NTAccount]"Users"
$access = [System.Security.AccessControl.RegistryRights]::FullControl
$inheritance = [System.Security.AccessControl.InheritanceFlags]"ContainerInherit, ObjectInherit"
$propagation = [System.Security.AccessControl.PropagationFlags]::None
$type = [System.Security.AccessControl.AccessControlType]::Allow
$rule = New-Object System.Security.AccessControl.RegistryAccessRule($person, $access, $inheritance, $propagation, $type)
$acl.AddAccessRule($rule)
Set-Acl HKLM:\System\CurrentControlSet\Control\ComputerName $acl
$sh = Get-SPServiceInstance | ? {$_.TypeName -eq "Search Host Controller Service"}
$sh.Unprovision()
$sh.Provision($true)
```

如果由于某种原因脚本超时，您应检查事件查看器应用程序日志中与以下服务未启动相关的事件 ID 1000 和 1026，因此请确认 Net.TCP 端口共享服务、Net.TCP 侦听器适配器、Net.Pipe 侦听器适配器和远程注册表正在运行。您还需要验证分布式缓存是否没有问题。

如果问题仍然存在，您应检查是否未遇到可通过安装解决 ASP.NET 争用条件的修补程序来解决的情况（参见 [`http://support.microsoft.com/kb/2765317`](http://support.microsoft.com/kb/2765317) ）。这种情况非常罕见，但您永远不知道他人服务器场的级别，因此我认为值得提及。如果您查看应用程序日志并看到 NullReferenceException 引用，或看到死锁以及对 PreSendRequestHeaders 或 PreSendRequestContent 的引用，那么，并且只有在此时，我才建议应用 KB 2765317。

如果在预配搜索时遇到事件 ID 8193，您应检查以下注册表项是否允许访问在 IIS 中运行搜索应用程序池的标识：

HKLM\System\CurrentControlSet\Services\VSS

进入 VSS 项后，右键单击该文件夹并选择权限，然后添加运行搜索服务应用程序池的标识并授予完全控制权限。接着，您需要确认所有 SharePoint 虚拟机上的此项设置均相同。我要感谢 Vlad Catrinescu 提供的这条值得注意的 SharePoint 故障排除黄金小贴士。要阅读关于进行此更改的另一个摘要，请访问 [`https://absolute-sharepoint.com/2014/10/event-id-8193-volume-shadow-copy-service-error-unexpected-error-calling-routine.html`](https://absolute-sharepoint.com/2014/10/event-id-8193-volume-shadow-copy-service-error-unexpected-error-calling-routine.html) 。

如果您遇到此问题，应用程序日志中会显示类似以下内容：

```
Log Name:      Application
Source:        VSS
Date:          10/2/2017 4:20:00 PM
Event ID:      8193
Task Category: None
Level:         Error
Keywords:      Classic
User:          N/A
Computer:      2013appw2k12.contso.com
Description:
Volume Shadow Copy Service error: Unexpected error calling routine RegOpenKeyExW(-2147483646,SYSTEM\CurrentControlSet\Services\VSS\Diag,...).  hr = 0x80070005, Access is denied.
Operation:
Initializing Writer
Context:
Writer Class Id: {0ff1ce15-0201-0000-0000-000000000000}
Writer Name: OSearch15 VSS Writer
Writer Instance Name: OSearch15 Replication Service
Writer Instance ID: {e8f76bea-e787-486a-9627-3ef20d65cdb0}
```

在修补服务器场时，务必在修补完成后测试爬网，因为管理员有时会暂停搜索服务应用程序以缩短修补应用时间。在这种情况下，您会知道搜索服务应用程序暂停的原因，并且假设修补已完成，则可以安全地恢复。事实上，每当您应用 CU 时，按以下顺序停止以下 Windows 服务总是更快：

*   SharePoint 计时器服务 (SPTimerV4)
*   SharePoint 服务器搜索 15 (OSearch15)
*   SharePoint 搜索主机控制器 (SPSearchHostController)

这是少数几个可以使用服务控制台或 net stop 命令（而非使用管理中心 GUI）停止服务的情况之一。服务停止后，您将修补程序应用于该服务器，然后按相反顺序启动服务；例如，SPSearchHostController、OSearch15，最后是 SPTimerV4。Kirk Stark 撰写了一篇关于修补搜索服务器场的优秀博客文章，其中涉及搜索组件和高可用性场景，地址为 [`https://blogs.technet.microsoft.com/tothesharepoint/2013/03/13/how-to-install-update-packages-on-a-sharepoint-farm-where-search-component-and-high-availability-search-topologies-are-enabled/`](https://blogs.technet.microsoft.com/tothesharepoint/2013/03/13/how-to-install-update-packages-on-a-sharepoint-farm-where-search-component-and-high-availability-search-topologies-are-enabled/) 。如果您尚未阅读，值得花时间一看。

搜索启动且一切正常运行后，您可能希望监控服务器上哪些搜索组件消耗的资源最多。如果您在 Windows 任务管理器中打开进程监视器并查看“详细信息”选项卡，很快就会发现它提供的信息不够详细。虽然它显示 mssearch.exe 和 mssdmn.exe 与爬网组件相关，但无法区分各个 noderunner.exe 进程。您可以看到内存和 CPU 使用情况，但无法确定各个 noderunner.exe 进程代表哪个组件。

确定每个 noderunner 进程代表哪个搜索组件的最简单方法是使用 sysinternals 中的 Process Explorer 工具。只需从 [`https://technet.microsoft.com/en-us/sysinternals/bb896653`](https://technet.microsoft.com/en-us/sysinternals/bb896653) 免费下载 Process Explorer。加载后，将鼠标悬停在进程名称上，您就能看到任何给定的 noderunner.exe 归属于哪个搜索组件。在我的服务器场中，内容处理组件是资源消耗大户。图 7-11 展示了任务管理器“详细信息”选项卡与 sysinternals Process Explorer 之间的区别。

![A449972_1_En_7_Fig11_HTML.jpg](img/A449972_1_En_7_Fig11_HTML.jpg)

图 7-11.

使用 Process Explorer 显示哪些组件正在消耗资源

当您考虑更改搜索拓扑以提高性能时，了解这些信息会很有帮助。

当您只想了解搜索服务应用程序的一切信息时，可以使用以下 PowerShell：


```powershell
Get-SPEnterpriseSearchStatus -SearchApplication $ssa -JobStatus
Get-SPEnterpriseSearchStatus -SearchApplication $ssa -HealthReport -Component 
打印与降级状态相关的选定信息
- 爬网状态（正在爬网/空闲/已暂停）
$ssa.Ispaused()
$contentSource.CrawlState
- 已编制索引的文档数量，包括索引大小警报（当前每个分区 1000 万个项目）
使用 Get-SPEnterpriseSearchStatus -SearchApplication $ssa -HealthReport -Component 
- 拓扑的高可用性状态，指示哪些角色可能不具有高可用性
来自 Get-SPEnterpriseSearchStatus 的聚合状态信息
- 主机控制器存储库状态（用于搜索字典）
Get-SPEnterpriseSearchHostController
限制：
- 此脚本仅支持场中的一个 SSA。
如果找到多个 SSA，脚本将打印找到的第一个 SSA 的状态。
.NOTES
文件名 : Get-SPSearchTopologyState.ps1
标签   : SharePoint 2013, Enterprise Search, SP2013ES
#>
# ==========================================================================================
# 获取搜索拓扑状态
# ==========================================================================================
# --------------------------------------------------------------------------
#  以红色向用户写入错误消息并退出脚本。
# --------------------------------------------------------------------------
函数 WriteErrorAndExit($errorText)
{
Write-Host -BackgroundColor Red -ForegroundColor Black $errorText
Write-Host -BackgroundColor Red -ForegroundColor Black "正在中止脚本"
exit
}
# ------------------------------------------------------------------------------------------
# GetSSA: 获取 SSA 引用
# ------------------------------------------------------------------------------------------
函数 GetSSA
{
$ssas = @(Get-SPEnterpriseSearchServiceApplication)
if ($ssas.Count -ne 1)
{
WriteErrorAndExit("此脚本仅支持单个 SSA 配置")
}
$global:ssa = $ssas[0]
if ($global:ssa.Status -ne "Online")
{
$ssaStat = $global:ssa.Status
WriteErrorAndExit("预期 SSA 状态为 'Online'，但发现状态为: $ssaStat")
}
Write-Output "SSA: $($global:ssa.Name)"
Write-Output ""
}
# ------------------------------------------------------------------------------------------
# GetCrawlStatus: 获取爬网状态
# ------------------------------------------------------------------------------------------
函数 GetCrawlStatus
{
if ($global:ssa.Ispaused())
{
switch ($global:ssa.Ispaused())
{
1       { $pauseReason = "正在进行的搜索拓扑操作" }
2       { $pauseReason = "备份/还原" }
4       { $pauseReason = "备份/还原" }
32      { $pauseReason = "爬网数据库重构" }
64      { $pauseReason = "链接数据库重构" }
128     { $pauseReason = "外部原因（用户发起）" }
256     { $pauseReason = "索引重置" }
512     { $pauseReason = "索引重新分区（查询也已暂停）" }
default { $pauseReason = "多种原因 ($($global:ssa.Ispaused()))" }
}
Write-Output "$($global:ssa.Name): 因 $pauseReason 已暂停"
}
else
{
$crawling = $false
$contentSources = Get-SPEnterpriseSearchCrawlContentSource -SearchApplication $global:ssa
if ($contentSources)
{
foreach ($source in $contentSources)
{
if ($source.CrawlState -ne "Idle")
{
Write-Output "正在爬网 $($source.Name) : $($source.CrawlState)"
$crawling = $true
}
}
if (! $crawling)
{
Write-Output "爬网器处于空闲状态"
}
}
else
{
Write-Output "爬网器: 未找到内容源"
}
}
}
# ------------------------------------------------------------------------------------------
# GetTopologyInfo: 获取基本拓扑信息和组件运行状况状态
# ------------------------------------------------------------------------------------------
函数 GetTopologyInfo
{
$at = Get-SPEnterpriseSearchTopology -SearchApplication $global:ssa -Active
$global:topologyCompList = Get-SPEnterpriseSearchComponent -SearchTopology $at
# 检查拓扑是否已为高可用性做好准备
$adminFound = $false
foreach ($searchComp in ($global:topologyCompList))
{
if ($searchComp.Name -match "Admin")
{
if ($adminFound)
{
$global:haTopology = $true
}
else
{
$adminFound = $true
}
}
}
#
# 获取拓扑组件状态:
#
$global:componentStateList=Get-SPEnterpriseSearchStatus -SearchApplication $global:ssa
# 查找主管理组件:
foreach ($component in ($global:componentStateList))
{
if ( ($component.Name -match "Admin") -and ($component.State -ne "Unknown") )
{
if (Get-SPEnterpriseSearchStatus -SearchApplication $global:ssa -Primary -Component $($component.Name))
{
$global:primaryAdmin = $component.Name
}
}
}
if (! $global:primaryAdmin)
{
Write-Output ""
Write-Output "---------------------------------------------------------------------"
Write-Output "错误: 无法获取运行状况状态信息。"
Write-Output "建议操作: 确保至少有一个管理组件可运行。"
Write-Output "此状态也可能表明管理组件故障转移正在进行中。"
Write-Output "---------------------------------------------------------------------"
Write-Output ""
throw "搜索组件运行状况状态检查失败"
}
}
# ------------------------------------------------------------------------------------------
# PopulateHostHaList: 对于每个组件，确定属性并更新 $global:hostArray / $global:haArray
# ------------------------------------------------------------------------------------------
函数 PopulateHostHaList($searchComp)
{
if ($searchComp.ServerName)
{
$hostName = $searchComp.ServerName
}
else
{
$hostName = "未知服务器"
}
$partition = $searchComp.IndexPartitionOrdinal
$newHostFound = $true
$newHaFound = $true
$entity = $null
foreach ($searchHost in ($global:hostArray))
{
if ($searchHost.hostName -eq $hostName)
{
$newHostFound = $false
}
}
if ($newHostFound)
{
# 将主机添加到 $global:hostArray
$hostTemp = $global:hostTemplate | Select-Object *
$hostTemp.hostName = $hostName
$global:hostArray += $hostTemp
$global:searchHosts += 1
}
# 在 $global:hostArray 中填充组件特定数据
foreach ($searchHost in ($global:hostArray))
{
if ($searchHost.hostName -eq $hostName)
{
$partition = -1
if ($searchComp.Name -match "Query")
{
$entity = "QueryProcessingComponent"
$searchHost.qpc = "QueryProcessing "
$searchHost.components += 1
}
elseif ($searchComp.Name -match "Content")
{
$entity = "ContentProcessingComponent"
$searchHost.cpc = "ContentProcessing "
$searchHost.components += 1
}
elseif ($searchComp.Name -match "Analytics")
{
$entity = "AnalyticsProcessingComponent"
$searchHost.apc = "AnalyticsProcessing "
$searchHost.components += 1
}
elseif ($searchComp.Name -match "Admin")
{
$entity = "AdminComponent"
if ($searchComp.Name -eq $global:primaryAdmin)
{
$searchHost.pAdmin = "Admin(Primary) "
}
else
{
$searchHost.sAdmin = "Admin "
}
$searchHost.components += 1
}
elseif ($searchComp.Name -match "Crawl")
{
$entity = "CrawlComponent"
$searchHost.crawler = "Crawler "
$searchHost.components += 1
}
elseif ($searchComp.Name -match "Index")
{
$entity = "IndexComponent"
$partition = $searchComp.IndexPartitionOrdinal
$searchHost.index = "IndexPartition($partition) "
$searchHost.components += 1
}
}
}
# 在 $global:haArray 中填充组件特定数据
foreach ($haEntity in ($global:haArray))
{
if ($haEntity.entity -eq $entity)
{
if ($entity -eq "IndexComponent")
{
if ($haEntity.partition -eq $partition)
{
$newHaFound = $false
}
}
else
{
$newHaFound = $false
}
}
}
if ($newHaFound)
{
# 将高可用性实体添加到 $global:haArray
$haTemp = $global:haTemplate | Select-Object *
$haTemp.entity = $entity
$haTemp.components = 1
if ($partition -ne -1)
{
$haTemp.partition = $partition
}
$global:haArray += $haTemp
}
else
{
foreach ($haEntity in ($global:haArray))
{
if ($haEntity.entity -eq $entity)
{
if (($entity -eq "IndexComponent") )
{
if ($haEntity.partition -eq $partition)
{
$haEntity.components += 1
}
}
else
{
$haEntity.components += 1
if (($haEntity.entity -eq "AdminComponent") -and ($searchComp.Name -eq $global:primaryAdmin))
{
$haEntity.primary = $global:primaryAdmin
}
}
}
}
}
}
# ------------------------------------------------------------------------------------------
# AnalyticsStatus: 输出分析作业的状态
# ------------------------------------------------------------------------------------------
函数 AnalyticsStatus
{
Write-Output "分析处理作业状态:"
$analyticsStatus = Get-SPEnterpriseSearchStatus -SearchApplication $global:ssa -JobStatus
foreach ($analyticsEntry in $analyticsStatus)
{
if ($analyticsEntry.Name -ne "Not available")
{
foreach ($de in ($analyticsEntry.Details))
{
if ($de.Key -eq "Status")
{
$status = $de.Value
}
}
Write-Output "    $($analyticsEntry.Name) : $status"
}
# 从字典输出其他诊断信息
foreach ($de in ($analyticsEntry.Details))
{
# 跳过列为不可用的条目
if ( ($de.Value -ne "Not available") -and ($de.Key -ne "Activity") -and ($de.Key -ne "Status") )
{
Write-Output "        $($de.Key): $($de.Value)"
if ($de.Key -match "Last successful start time")
{
$dLast = Get-Date $de.Value
$dNow = Get-Date
$daysSinceLastSuccess = $dNow.DayOfYear - $dLast.DayOfYear
if ($daysSinceLastSuccess -gt 3)
{
Write-Output "        警告: 距离上次成功运行已超过三天"
$global:serviceDegraded = $true
}
}
}
}
}
Write-Output ""
}
# ------------------------------------------------------------------------------------------
# SearchComponentStatus: 分析一个组件的状态
# ------------------------------------------------------------------------------------------
函数 SearchComponentStatus($component)
{
# 查找主机名
foreach($searchComp in ($global:topologyCompList))
{
if ($searchComp.Name -eq $component.Name)
{
if ($searchComp.ServerName)
{
$hostName = $searchComp.ServerName
}
else
{
$hostName = "没有与此组件关联的服务器。该服务器可能已从场中移除。"
}
}
}
if ($component.State -ne "Active")
{
# 包含所有非活动组件的字符串:
if ($component.State -eq "Unknown")
{
$global:unknownComponents += "$($component.Name):$($component.State)"
}
elseif ($component.State -eq "Degraded")
{
$global:degradedComponents += "$($component.Name):$($component.State)"
}
else
{
$global:failedComponents += "$($component.Name):$($component.State)"
}
$global:serviceDegraded = $true
}
# 如果一切正常，则跳过关于单元格和分区的不必要信息
$outputEntry = $true
# 缩进单元格信息，逻辑上属于该组件。
if ($component.Name -match "Cell")
{
if ($component.State -eq "Active")
{
$outputEntry = $false
}
else
{
Write-Output "    $($component.Name)"
}
}
elseif ($component.Name -match "Partition")
{
if ($component.State -eq "Active")
{
$outputEntry = $false
}
else
{
Write-Output "索引 $($component.Name)"
}
}
else
{
# 搜索组件的状态
$primaryString = ""
if ($component.Name -match "Query") { $entity = "QueryProcessingComponent" }
elseif ($component.Name -match "Content") { $entity = "ContentProcessingComponent" }
elseif ($component.Name -match "Analytics") { $entity = "AnalyticsProcessingComponent" }
elseif ($component.Name -match "Crawl") { $entity = "CrawlComponent" }
elseif ($component.Name -match "Admin")
{
$entity = "AdminComponent"
if ($global:haTopology)
{
if ($component.Name -eq $global:primaryAdmin)
{
$primaryString = " (Primary)"
}
}
}
elseif ($component.Name -match "Index")
{
$entity = "IndexComponent"
foreach ($searchComp in ($global:topologyCompList))
{
if ($searchComp.Name -eq $component.Name)
{
$partition = $searchComp.IndexPartitionOrdinal
}
}
# 查找关于主角色的信息
foreach ($de in ($component.Details))
{
if ($de.Key -eq "Primary")
{
if ($de.Value -eq "True")
{
$primaryString = " (Primary)"
foreach ($haEntity in ($global:haArray))
{
if (($haEntity.entity -eq $entity) -and ($haEntity.partition -eq $partition))
{
$haEntity.primary = $component.Name
}
}
}
}
}
}
foreach ($haEntity in ($global:haArray))
{
if ( ($haEntity.entity -eq $entity) -and ($component.State -eq "Active") )
{
if ($entity -eq "IndexComponent")
{
if ($haEntity.partition -eq $partition)
{
$haEntity.componentsOk += 1
}
}
else
{
$haEntity.componentsOk += 1
}
}
}
# 将组件实体添加到 $global:compArray 以进行输出格式化
$compTemp = $global:compTemplate | Select-Object *
$compTemp.Component = "$($component.Name)$primaryString"
$compTemp.Server = $hostName
$compTemp.State = $component.State
if ($partition -ne -1)
{
$compTemp.Partition = $partition
}
$global:compArray += $compTemp
if ($component.State -eq "Active")
{
$outputEntry = $false
}
else
{
Write-Output "$($component.Name)"
}
}
if ($outputEntry)
{
if ($component.State)
{
Write-Output "    状态: $($component.State)"
}
if ($hostName)
{
Write-Output "    服务器: $hostName"
}
if ($component.Message)
{
Write-Output "    详细信息: $($component.Message)"
}
# 从字典输出其他诊断信息
foreach ($de in ($component.Details))
{
if ($de.Key -ne "Host")
{
Write-Output "    $($de.Key): $($de.Value)"
}
}
if ($global:haTopology)
{
if ($component.Name -eq $global:primaryAdmin)
{
Write-Output "    主: True"
}
elseif ($component.Name -match "Admin")
{
Write-Output "    主: False"
}
}
}
}
# ------------------------------------------------------------------------------------------
# DetailedIndexerDiag: 从详细的组件诊断中输出选定信息
# ------------------------------------------------------------------------------------------
函数 DetailedIndexerDiag
{
$indexerInfo = @()
$generationInfo = @()
$generation = 0
foreach ($searchComp in ($global:componentStateList))
{
$component = $searchComp.Name
if ( (($component -match "Index") -or ($component -match "Content") -or ($component -match "Admin")) -and ($component -notmatch "Cell") -and ($searchComp.State -notmatch "Unknown") -and ($searchComp.State -notmatch "Registering"))
{
$pl=Get-SPEnterpriseSearchStatus -SearchApplication $global:ssa -HealthReport -Component $component
foreach ($entry in ($pl))
{
if ($entry.Name -match "plugin: number of documents")
{
foreach ($haEntity in ($global:haArray))
{
if (($haEntity.entity -eq "IndexComponent") -and ($haEntity.primary -eq $component))
{
# 统计所有索引分区的已索引文档数:
$global:indexedDocs += $entry.Message
$haEntity.docs = $entry.Message
}
}
}
if ($entry.Name -match "repartition")
{ $indexerInfo += "索引重新分区状态: $($entry.Message)" }
elseif (($entry.Name -match "splitting") -and ($entry.Name -match "fusion"))
{ $indexerInfo += "$component : 正在拆分索引分区（大约完成 $($entry.Message)%）" }
elseif (($entry.Name -match "master merge running") -and ($entry.Message -match "true"))
{
$indexerInfo += "$component : 索引主合并（索引文件碎片整理）正在进行中"
$global:masterMerge = $true
}
elseif ($global:degradedComponents -and ($entry.Name -match "plugin: newest generation id"))
{
# 如果至少有一个索引组件落后，我们想要输出代数。
$generationInfo += "$component : 索引代数: $($entry.Message)"
$gen = [int] $entry.Message
if ($generation -and ($generation -ne $gen))
{
# 验证索引器是否有不同的代数 ID
$global:generationDifference = $true
}
$generation = $gen
}
elseif (($entry.Level -eq "Error") -or ($entry.Level -eq "Warning"))
{
$global:serviceDegraded = $true
if ($entry.Name -match "fastserver")
{ $indexerInfo += "$component ($($entry.Level)) : 索引器插件错误 ($($entry.Name):$($entry.Message))" }
elseif ($entry.Message -match "fragments")
{ $indexerInfo += "$component ($($entry.Level)) : 缺少索引分区" }
elseif (($entry.Name -match "active") -and ($entry.Message -match "not active"))
{ $indexerInfo += "$component ($($entry.Level)) : 索引器生成控制器未运行。可能原因: 并非所有索引分区都可用" }
elseif ( ($entry.Name -match "in_sync") -or ($entry.Name -match "left_behind") )
{
# 表示副本不同步，正在追赶。此脚本中的冗余信息
$global:indexLeftBehind = $true
}
elseif ($entry.Name -match "full_queue")
{ $indexerInfo += "$component : 项目在馈送中排队 ($($entry.Message))" }
elseif ($entry.Message -notmatch "No primary")
{
$indexerInfo += "$component ($($entry.Level)) : $($entry.Name):$($entry.Message)"
}
}
}
}
}
if ($indexerInfo)
{
Write-Output ""
Write-Output "与索引器相关的其他状态信息:"
foreach ($indexerInfoEntry in ($indexerInfo))
{
Write-Output "    $indexerInfoEntry"
}
if ($global:indexLeftBehind -and $global:generationDifference)
{
# 如果任何索引器被报告为落后，并且报告的代数 ID 不同，则输出索引器的代数。
foreach ($generationInfoEntry in ($generationInfo))
{
Write-Output "    $generationInfoEntry"
}
}
Write-Output ""
}
}
# ------------------------------------------------------------------------------------------
# VerifyHaLimits: 验证拓扑的高可用性状态和索引大小限制
# ------------------------------------------------------------------------------------------
函数 VerifyHaLimits
{
$hacl = @()
$haNotOk = $false
$ixcwl = @()
$ixcel = @()
$docsExceeded = $false
$docsHigh = $false
foreach ($hac in $global:haArray)
{
if ([int] $hac.componentsOk -lt 2)
{
if ([int] $hac.componentsOk -eq 0)
{
# 服务已关闭
$global:serviceFailed = $true
$haNotOk = $true
}
elseif ($global:haTopology)
{
# 仅当首先存在高可用性拓扑时才相关输出
$haNotOk = $true
}
if ($hac.partition -ne -1)
{
$hacl += "$($hac.componentsOk)($($hac.components)) : 索引分区 $($hac.partition)"
}
else
{
$hacl += "$($hac.componentsOk)($($hac.components)) : $($hac.entity)"
}
}
if ([int] $hac.docs -gt 10000000)
{
$docsExceeded = $true
$ixcel += "$($hac.entity) (分区 $($hac.partition)): $($hac.docs)"
}
elseif ([int] $hac.docs -gt 9000000)
{
$docsHigh = $true
$ixcwl += "$($hac.entity) (分区 $($hac.partition)): $($hac.docs)"
}
}
if ($haNotOk)
{
$hacl = $hacl | sort
if ($global:serviceFailed)
{
Write-Output "严重: 由于组件未激活，服务已关闭:"
}
else
{
Write-Output "警告: 一个或多个组件没有高可用性:"
}
foreach ($hc in $hacl)
{
Write-Output "    $hc"
}
Write-Output ""
}
if ($docsExceeded)
{
$global:serviceDegraded = $true
Write-Output "警告: 一个或多个索引组件超出文档限制:"
foreach ($hc in $ixcel)
{
Write-Output "    $hc"
}
Write-Output ""
}
if ($docsHigh)
{
Write-Output "警告: 一个或多个索引组件接近文档限制:"
foreach ($hc in $ixcwl)
{
Write-Output "    $hc"
}
Write-Output ""
}
}
# ------------------------------------------------------------------------------------------
# VerifyHostControllerRepository: 验证主机控制器高可用性（用于字典存储库）是否正常
# ------------------------------------------------------------------------------------------
函数 VerifyHostControllerRepository
{
$highestRepVer = 0
$hostControllers = 0
$primaryRepVer = -1
$hcStat = @()
$hcs = Get-SPEnterpriseSearchHostController
foreach ($hc in $hcs)
{
$hostControllers += 1
$repVer = $hc.RepositoryVersion
$serverName = $hc.Server.Name
if ($repVer -gt $highestRepVer)
{
$highestRepVer = $repVer
}
if ($hc.PrimaryHostController)
{
$primaryHC = $serverName
$primaryRepVer = $repVer
}
if ($repVer -ne -1)
{
$hcStat += "        $serverName : $repVer"
}
}
if ($hostControllers -gt 1)
{
Write-Output "主搜索主机控制器（用于字典存储库）: $primaryHC"
if ($primaryRepVer -eq -1)
{
$global:serviceDegraded = $true
Write-Output "警告: 主主机控制器不可用。"
Write-Output "    建议操作: 重启服务器或使用 Set-SPEnterpriseSearchPrimaryHostController 设置新的主主机控制器。"
Write-Output "    现有主机控制器的存储库版本:"
foreach ($hcs in $hcStat)
{
Write-Output $hcs
}
}
elseif ($primaryRepVer -lt $highestRepVer)
{
$global:serviceDegraded = $true
Write-Output "警告: 主主机控制器没有最新的存储库版本。"
Write-Output "    主主机控制器存储库版本: $primaryRepVer"
Write-Output "    最新存储库版本: $highestRepVer"
Write-Output "    建议操作: 使用 Set-SPEnterpriseSearchPrimaryHostController 设置新的主主机控制器。"
Write-Output "    现有主机控制器的存储库版本:"
foreach ($hcs in $hcStat)
{
Write-Output $hcs
}
}
Write-Output ""
}
}
#---由 bspender 添加----------------------------------------------------------------------
# VerifyApplicationServerSyncJobsEnabled: 验证应用程序服务器管理服务计时器作业是否正在运行
# -----------------------------------------------------------------------------------------
函数 VerifyApplicationServerSyncJobsEnabled
{
$timeThresholdInMin = 5
$sspJob = $((Get-SPFarm).Services | where {$_.TypeName -like "SSP Job Control*"})
if ($sspJob.Status -ne "Online") {
Write-Warning ("SSP 作业控制服务状态为 " + $sspJob.Status)
$global:serviceDegraded = $true
}
$serverNames = $((Get-SPFarm).Servers | Where {$_.Role -eq "Application"}).Name
foreach ($server in $serverNames) {
$sspJobServiceInstance = $((Get-SPFarm).Servers[$server].ServiceInstances | where {$_.TypeName -like "SSP Job Control*"})
if ($sspJobServiceInstance.Status -ne "Online") {
Write-Warning ("SSP 作业控制服务实例状态为 " + $sspJobServiceInstance.Status + " 在 " + $server + " 上")
$global:SSPJobInstancesOffline.Add($sspJobServiceInstance) | Out-Null
$global:serviceDegraded = $true
}
}
if ($serverNames.count -eq 1) {
$jobs = Get-SPTimerJob | where {$_.Name -like "job-application-*"}
} else {
$jobs = Get-SPTimerJob | where {$_.Name -eq "job-application-server-admin-service"}
}
foreach ($j in $jobs) {
Write-Host ($j.Name)
Write-Host ("-------------------------------------")
if (($j.Status -ne "Online") -or ($j.isDisabled)) {
if ($j.Status -ne "Online") { Write-Warning ($j.Name + " 计时器作业状态为 " + $j.Status) }
if ($j.isDisabled) { Write-Warning ($j.Name + " 计时器作业已禁用") }
$global:ApplicationServerSyncTimerJobsOffline.Add($j) | Out-Null
$global:serviceDegraded = $true
} else {
$mostRecent = $j.HistoryEntries | select -first ($serverNames.count * $timeThresholdInMin)
foreach ($server in $serverNames) {
$displayShorthand = $server+": "+$($j.Name)
$mostRecentOnServer = $mostRecent | Where {$_.ServerName -ieq $server} | SELECT -First 1
if ($mostRecentOnServer -eq $null) {
Write-Warning ($displayShorthand + " 计时器作业似乎未运行")
#并将此服务器添加到列表中
$global:ApplicationServerSyncNotRunning.Add($displayShorthand) | Out-Null
$global:serviceDegraded = $true
} else {
$spanSinceLastRun = [int]$(New-TimeSpan $mostRecentOnServer.EndTime $(Get-Date).ToUniversalTime()).TotalSeconds
if ($spanSinceLastRun -lt ($timeThresholdInMin * 60)) {
Write-Host ($displayShorthand + " 最近运行于 " + $spanSinceLastRun + " 秒前")
} else {
Write-Warning ($displayShorthand + " 上次运行于 " + $spanSinceLastRun + " 秒前")
$global:ApplicationServerSyncNotRunning.Add($displayShorthand) | Out-Null
}
#（如需增加详细程度，请取消注释以下行以报告此服务器的上次成功运行时间）
#$mostRecentOnServer
}
}
}
}
}
# ------------------------------------------------------------------------------------------
# 主程序
# ------------------------------------------------------------------------------------------
Write-Output ""
Write-Output "搜索拓扑运行状况检查"
Write-Output "============================"
Write-Output ""
Get-Date
# ------------------------------------------------------------------------------------------
# 全局变量:
# ------------------------------------------------------------------------------------------
$global:serviceDegraded = $false
$global:serviceFailed = $false
$global:unknownComponents = @()
$global:degradedComponents = @()
$global:failedComponents = @()
$global:generationDifference = $false
$global:indexLeftBehind = $false
$global:searchHosts = 0
$global:ssa = $null
$global:componentStateList = $null
$global:topologyCompList = $null
$global:haTopology = $false
$global:primaryAdmin = $null
$global:indexedDocs = 0
$global:masterMerge = $false
#---由 bspender 添加------------------------
$global:SSPJobInstancesOffline = $(New-Object System.Collections.ArrayList)
$global:ApplicationServerSyncTimerJobsOffline = $(New-Object System.Collections.ArrayList)
$global:ApplicationServerSyncNotRunning = $(New-Object System.Collections.ArrayList)
#--------------------------------------------
# 主机数组的模板对象:
$global:hostTemplate = New-Object psobject
$global:hostTemplate | Add-Member -MemberType NoteProperty -Name hostName -Value $null
$global:hostTemplate | Add-Member -MemberType NoteProperty -Name components -Value 0
$global:hostTemplate | Add-Member -MemberType NoteProperty -Name cpc -Value $null
$global:hostTemplate | Add-Member -MemberType NoteProperty -Name qpc -Value $null
$global:hostTemplate | Add-Member -MemberType NoteProperty -Name pAdmin -Value $null
$global:hostTemplate | Add-Member -MemberType NoteProperty -Name sAdmin -Value $null
$global:hostTemplate | Add-Member -MemberType NoteProperty -Name apc -Value $null
$global:hostTemplate | Add-Member -MemberType NoteProperty -Name crawler -Value $null
$global:hostTemplate | Add-Member -MemberType NoteProperty -Name index -Value $null
# 创建空的主机数组:
$global:hostArray = @()
# 高可用性组数组的模板对象:
$global:haTemplate = New-Object psobject
$global:haTemplate | Add-Member -MemberType NoteProperty -Name entity -Value $null
$global:haTemplate | Add-Member -MemberType NoteProperty -Name partition -Value -1
$global:haTemplate | Add-Member -MemberType NoteProperty -Name primary -Value $null
$global:haTemplate | Add-Member -MemberType NoteProperty -Name docs -Value 0
$global:haTemplate | Add-Member -MemberType NoteProperty -Name components -Value 0
$global:haTemplate | Add-Member -MemberType NoteProperty -Name componentsOk -Value 0
# 创建空的高可用性组数组:
$global:haArray = @()
# 组件/服务器表的模板对象:
$global:compTemplate = New-Object psobject
$global:compTemplate | Add-Member -MemberType NoteProperty -Name Component -Value $null
$global:compTemplate | Add-Member -MemberType NoteProperty -Name Server -Value $null
$global:compTemplate | Add-Member -MemberType NoteProperty -Name Partition -Value $null
$global:compTemplate | Add-Member -MemberType NoteProperty -Name State -Value $null
# 创建空的组件/服务器表:
$global:compArray = @()
# 获取 SSA 对象并打印 SSA 名称:
GetSSA
VerifyApplicationServerSyncJobsEnabled
# 获取基本拓扑信息和组件运行状况状态
GetTopologyInfo
# 遍历组件列表，确定属性并更新 $global:hostArray / $global:haArray
foreach ($searchComp in ($global:topologyCompList))
{
PopulateHostHaList($searchComp)
}
# 分析组件状态:
foreach ($component in ($global:componentStateList))
{
SearchComponentStatus($component)
}
# 查找来自详细索引器诊断的选定信息:
DetailedIndexerDiag
# 输出状态正常的组件列表:
if ($global:compArray)
{
$global:compArray | Sort-Object -Property Component | Format-Table -AutoSize
}
Write-Output ""
# 验证拓扑的高可用性状态和索引大小限制:
VerifyHaLimits
# 验证主机控制器高可用性（用于字典存储库）是否正常:
VerifyHostControllerRepository
# 按服务器输出组件（对于具有多个搜索组件的服务器）:
if ($global:haTopology -and ($global:searchHosts -gt 2))
{
$componentsByServer = $false
foreach ($hostInfo in $global:hostArray)
{
if ([int] $hostInfo.components -gt 1)
{
$componentsByServer = $true
}
}
if ($componentsByServer)
{
Write-Output "具有多个搜索组件的服务器:"
foreach ($hostInfo in $global:hostArray)
{
if ([int] $hostInfo.components -gt 1)
{
Write-Output "    $($hostInfo.hostName): $($hostInfo.pAdmin)$($hostInfo.sAdmin)$($hostInfo.index)$($hostInfo.qpc)$($hostInfo.cpc)$($hostInfo.apc)$($hostInfo.crawler)"
}
}
Write-Output ""
}
}
# 分析处理作业状态:
AnalyticsStatus
if ($global:masterMerge)
{
Write-Output "一个或多个索引组件上的索引主合并（索引文件碎片整理）正在进行中。"
}
if ($global:serviceFailed -eq $false)
{
Write-Output "可搜索项目: $global:indexedDocs"
}
GetCrawlStatus
Write-Output ""
if ($global:unknownComponents)
{
Write-Output "以下组件无法访问:"
foreach ($uc in ($global:unknownComponents))
{
Write-Output "    $uc"
}
Write-Output "建议操作: 重启或替换关联的服务器"
Write-Output ""
}
if ($global:degradedComponents)
{
Write-Output "以下组件已降级:"
foreach ($dc in ($global:degradedComponents))
{
Write-Output "    $dc"
}
Write-Output "针对降级组件的建议操作:"
Write-Output "    组件正在注册或解析:"
Write-Output "        这通常是组件重启或重新配置期间的临时状态。请重新运行脚本。"
if ($global:indexLeftBehind)
{
Write-Output "    索引组件落后:"
if ($global:generationDifference)
{
Write-Output "        这在添加索引组件或索引组件/服务器恢复后是正常的。"
Write-Output "        表示副本正在从主副本更新。"
}
else
{
Write-Output "        列为降级的索引副本，但索引代数正常。"
Write-Output "        一旦新的/更改的项目被索引，将立即退出降级状态。"
}
}
Write-Output ""
}
if ($global:failedComponents)
{
Write-Output "以下组件报告错误:"
foreach ($fc in ($global:failedComponents))
{
Write-Output "    $fc"
}
Write-Output "建议操作: 重启关联的服务器"
Write-Output ""
}
if ($global:serviceFailed)
{
Write-Host -BackgroundColor Red -ForegroundColor Black "搜索服务整体状态: 失败（不提供查询服务）"
}
elseif ($global:serviceDegraded)
{
Write-Host -BackgroundColor Yellow -ForegroundColor Black "搜索服务整体状态: 降级"
}
else
{
Write-Host -BackgroundColor Green -ForegroundColor Black "搜索服务整体状态: 正常"
}
Write-Output ""
```


该脚本将提供关于搜索服务应用程序的所有重要详细信息。这个强大脚本的输出如图 7-12 所示。

![A449972_1_En_7_Fig12_HTML.jpg](img/A449972_1_En_7_Fig12_HTML.jpg)

图 7-12.

GetSearchTopology.ps1 输出

本质上，解决性能问题归结为两种方式：增加搜索组件的数量（称为**横向扩展**），或增加承载组件的服务器资源（称为**纵向扩展**）。在某些情况下，您可能同时采用这两种方式。微软在 [`https://technet.microsoft.com/en-us/library/dn727118.aspx`](https://technet.microsoft.com/en-us/library/dn727118.aspx) 上有一篇优秀的 TechNet 文章，标题为《在 SharePoint 2013 中针对特定性能要求重新设计企业搜索拓扑》。

要提高爬网速率并让索引摄取数据，需要在爬网器、内容处理组件和索引组件之间取得平衡。纵向扩展总能提高单个组件的处理速度，这就是为什么研究 `noderunner.exe` 以及哪些进程占用最多内存或需要更多资源来完成工作是一件好事。使用 Process Explorer 分析 `Noderunner.exe`。爬网速率、爬网管理和链接发现才是真正消耗承载爬网组件的服务器资源的因素。通常，添加额外的爬网组件是解决资源消耗问题的万能药。提高搜索服务应用程序性能级别会给资源带来更大压力，并可能导致 CPU 和内存利用率突然增加。在使用此选项提高性能时请牢记这一点。

每个爬网数据库可容纳 2000 万个项目，因此在拥有 1600 万个项目的搜索环境中，一个爬网数据库就足够了。但如果您想横向扩展拓扑，可以按以下方式添加爬网数据库：

```
$SSA = Get-SPEnterpriseSearchServiceApplication
$searchCrawlDBName = "SharePoint_Search_Service_CrawlDB2"
$searchCrawlDBServer = "SharePointSQL"
$crawlDatabase = New-SPEnterpriseSearchCrawlDatabase -SearchApplication $SSA -DatabaseName $searchCrawlDBName -DatabaseServer $searchCrawlDBServer
$crawlStoresManager = new-Object Microsoft.Office.Server.Search.Administration.CrawlStorePartitionManager($SSA)
$crawlStoresManager.BeginCrawlStoreRebalancing()
```

将 `$searchCrawlDBName` 和 `$searchCrawlDBServer` 更改为匹配您的环境。然后，要检查添加爬网数据库的状态，可以运行：

```
cls
$SSA = Get-SPEnterpriseSearchServiceApplication
$crawlStoresManager = new-Object Microsoft.Office.Server.Search.Administration.CrawlStorePartitionManager($SSA)
Write-Host "CrawlStoresAreUnbalanced:" $crawlStoresManager.CrawlStoresAreUnbalanced()
Write-Host "CrawlStoreImbalanceThreshold:" $ssa.GetProperty("CrawlStoreImbalanceThreshold")
Write-Host "CrawlStoresAreUnbalanced:" $crawlStoresManager.CrawlStoresAreUnbalanced()
Write-Host "CrawlPartitionSplitThreshold:" $ssa.GetProperty("CrawlPartitionSplitThreshold")
$crawlLog = New-Object Microsoft.Office.Server.Search.Administration.CrawlLog $SSA
$dbInfo= $crawlLog.GetCrawlDatabaseInfo()
Write-Host "Number of Crawl Databases:"
$dbInfo.Count
$dbInfo.Values
```

请务必关注存放爬网数据库的磁盘的 IOPS，以及承载爬网组件并执行实际爬网操作的服务器上的资源。管理中心中的爬网运行状况报告会告诉您新鲜度速率是否符合要求。此外，由于爬网涉及下载内容，提高内容源与执行爬网的服务器之间的网络速度，将加快内容被爬网并摄取到索引中的速度。

这无疑是一种平衡行为。当您添加更多爬网器时，可能需要添加额外的内容处理器，或者为承载内容处理组件的服务器增加更多 CPU。如果您发现内容处理组件的 PID 频繁变化，请考虑增加足够的内存，为每个 CPU 分配约 2GB 的 RAM。这意味着，根据微软的指导原则，一台 4 CPU 的服务器应配备 8GB 的 RAM。实际上，对于 SharePoint 应用程序服务器来说，24GB 是最佳配置。

另一种提高索引摄取率的方法是使用额外的副本。额外的副本有两个作用：它们允许搜索分散索引内容的负载，并允许搜索并行处理更多查询，从而减少查询延迟。在查询索引时，有时需要添加额外的 CPU。索引越大，查询所需的处理能力就越强。

关于索引，当您预计数据集中项目数超过 1000 万时，应创建多个分区。如果您需要冗余，可以使用副本或添加分区。计划每 1000 万个项目添加一个分区。例如，如果您的数据集有 1600 万个项目，则需要两个分区。如果需要冗余，则总共需要四个副本，每个分区两个，这意味着您需要四台服务器来处理索引，每台服务器对应一个副本。

分析处理组件将有关搜索和已爬网文档的信息存储在链接数据库中，该数据库支持的上限为 6000 万个项目。因此，如果数据集有 1.21 亿个项目，根据每个链接数据库 6000 万个项目的限制，您将需要三个链接数据库。链接数据库还有另一个限制：每个服务应用程序最多只能有四个。微软在 [`https://technet.microsoft.com/en-us/library/6a13cd9f-4b44-40d6-85aa-c70a8e5c34fe#Search`](https://technet.microsoft.com/en-us/library/6a13cd9f-4b44-40d6-85aa-c70a8e5c34fe#Search) 上记录了搜索拓扑限制、项目大小限制、字典限制、架构限制、爬网限制、查询和结果限制、排名限制以及索引限制。如果您希望横向扩展拓扑中的链接数据库数量，在 SharePoint 2013 和 2016 中，唯一的方法如下：

```
$SSA = Get-SPEnterpriseSearchServiceApplication
New-SPEnterpriseSearchLinksDatabase -DatabaseName LinksDB_2 -SearchApplication $SSA
```

重新设计搜索拓扑绝非易事。正因如此，关于这个主题的文章才如此之多。微软在 [`https://technet.microsoft.com/en-us/library/dn727118.aspx`](https://technet.microsoft.com/en-us/library/dn727118.aspx) 上有一篇很棒的文章，您刚才阅读的信息就来源于此。我敢打赌，您用必应搜索其中任何内容，都能找到转载的文章。在我们探讨创建搜索拓扑和重新创建搜索拓扑之前，我想再提一点（来自那篇 TechNet 文章）：当您发现总处理时间开始比平时长得多时，分析处理组件将需要另一个数据库。发生这种情况时，您需要添加一个数据库；如果处理时间开始超过 24 小时，您则需要添加更多分析组件，或为虚拟机增加更多资源。

在创建搜索服务应用程序与重新创建或迁移搜索服务应用程序之间，实际上只有一个主要区别：PowerShell cmdlet 要么创建一个新的管理数据库，要么从现有的管理数据库进行还原。根据您进行故障排除的具体情况，您可能尝试从现有的管理数据库进行还原，也可能正在创建一个全新的 `$SSA`。

如果您要创建一个全新的 `$SSA`，并将其服务端点置于 IIS 中自己的应用程序池内，请使用以下 PowerShell：



```
####使用场管理员账户运行，将搜索服务帐户用于应用程序池用户####
$ssaAppPoolName = "SharePoint Search Service Application Pool"
$SearchappPoolUserName = "Contoso\2013Search"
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
if($SearchappPoolAccount -eq $null)
{
Write-Host "无法创建或找到托管帐户 $SearchappPoolUserName，请确保该帐户存在。"
Exit -1
}
New-SPServiceApplicationPool -Name $ssaAppPoolName -Account $SearchappPoolAccount -EA 0 > $null
}
## 搜索特定设置，我们使用的是单服务器场##
$searchServerName = (Get-ChildItem env:computername).value
$serviceAppName = "Enterprise Search Services"
$searchDBName = "Search"
## 获取用于服务应用程序终结点的应用程序池##
$ssaAppPool = Get-SPServiceApplicationPool $ssaAppPoolName
## 启动搜索服务实例##
Write-Host "正在启动搜索服务实例..."
Start-SPEnterpriseSearchServiceInstance $searchServerName
Start-SPEnterpriseSearchQueryAndSiteSettingsServiceInstance $searchServerName
## 创建搜索服务应用程序和代理##
Write-Host "正在创建搜索服务应用程序和代理..."
$searchServiceApp = New-SPEnterpriseSearchServiceApplication -Name $serviceAppName -ApplicationPool $ssaAppPoolName -DatabaseName $searchDBName
$searchProxy = New-SPEnterpriseSearchServiceApplicationProxy -Name "$serviceAppName Proxy" -SearchApplication $searchServiceApp
## 克隆默认拓扑（为空）并创建一个新拓扑，然后激活它##
Write-Host "正在配置搜索组件拓扑..."
$appserv = Get-SPEnterpriseSearchServiceInstance -Identity $searchServerName
Get-SPEnterpriseSearchServiceInstance -Identity $appserv
$ssa = Get-SPEnterpriseSearchServiceApplication
$newTopology = New-SPEnterpriseSearchTopology -SearchApplication $ssa
New-SPEnterpriseSearchAdminComponent -SearchTopology $newTopology -SearchServiceInstance $appserv
New-SPEnterpriseSearchCrawlComponent -SearchTopology $newTopology -SearchServiceInstance $appserv
New-SPEnterpriseSearchContentProcessingComponent -SearchTopology $newTopology -SearchServiceInstance $appserv
New-SPEnterpriseSearchAnalyticsProcessingComponent -SearchTopology $newTopology -SearchServiceInstance $appserv
New-SPEnterpriseSearchQueryProcessingComponent -SearchTopology $newTopology -SearchServiceInstance $appserv
New-SPEnterpriseSearchIndexComponent -SearchTopology $newTopology -SearchServiceInstance $appserv
Set-SPEnterpriseSearchTopology -Identity $newTopology
Write-Host "搜索服务应用程序安装完成！"
##结束搜索##
```

针对您的环境，唯一需要更改的肯定是存储在 `$SearchappPoolUserName` 中的值，以及可能存储在 `$ssaAppPoolName` 中的应用程序池名称。而且，正如我之前提到的，创建新的搜索服务应用程序与从现有拓扑恢复搜索服务应用程序之间唯一的真正区别在于管理数据库。

如果您注意到前面的脚本，我们正在执行 `New-SPEnterpriseSearchServiceApplication` cmdlet，而在接下来的脚本中，我们正在执行 `Restore-SPEnterpriseSearchServiceApplication` cmdlet，并指定管理数据库的名称为 `Prod_Search`。此恢复脚本假定 `Prod_Search` 数据库和 SQL 登录名已在 SQL Server 中就位。

```
Add-PSSnapin "Microsoft.SharePoint.PowerShell"
$SPSearchPoolAccount = Get-SPManagedAccount "PROD-SP_SearchSvc"
New-SPServiceApplicationPool -Name "SharePoint Search Services" -Account $SPSearchPoolAccount
$applicationPool = Get-SPServiceApplicationPool "SharePoint Search Services"
# 获取搜索服务实例并设置变量以在下一个命令中使用
$searchInst = Get-SPEnterpriseSearchServiceInstance -local
Restore-SPEnterpriseSearchServiceApplication -Name 'SharePoint Search Service' -applicationpool $applicationPool -databasename 'Prod_Search' -databaseserver SharePointSQL -AdminSearchServiceInstance $searchInst
$ssa = Get-SPEnterpriseSearchServiceApplication
New-SPEnterpriseSearchServiceApplicationProxy -Name “SharePoint Search Service Proxy” -SearchApplication $ssa
$ssap = Get-SPEnterpriseSearchServiceApplicationProxy
Add-SPServiceApplicationProxyGroupMember -member $ssap -identity " "
$newTopology = New-SPEnterpriseSearchTopology -SearchApplication $ssa
$host1 = "Cicintapp2"
$searchServiceInstance = Get-SPEnterpriseSearchServiceInstance | Where {$_.Server.Address -eq "$server"}
New-SPEnterpriseSearchAdminComponent –SearchTopology $newTopology -SearchServiceInstance $host1
New-SPEnterpriseSearchContentProcessingComponent –SearchTopology $newTopology -SearchServiceInstance $host1
New-SPEnterpriseSearchAnalyticsProcessingComponent –SearchTopology $newTopology -SearchServiceInstance $host1
New-SPEnterpriseSearchCrawlComponent –SearchTopology $newTopology -SearchServiceInstance $host1
New-SPEnterpriseSearchIndexComponent –SearchTopology $newTopology -SearchServiceInstance $host1
New-SPEnterpriseSearchQueryProcessingComponent –SearchTopology $newTopology -SearchServiceInstance $host1
Set-SPEnterpriseSearchTopology -Identity $newTopology
Write-Host "搜索完成！"
```

基本上，这就是将搜索服务应用程序恢复到相同 SharePoint 版本所需做的全部工作，因为管理数据库包含有关先前服务应用程序的所有信息。如果您之前扩展了爬网数据库或链接数据库的数量，则需要再次执行此操作。

当需要删除损坏的搜索服务应用程序及其所有数据库时，您可以使用管理中心 GUI，也可以使用以下两行 PowerShell：

```
get-spserviceapplication | Where-Object {$_.typename -like "search service*"} | Remove-spserviceapplication -RemoveData -confirm:$false
get-spserviceapplicationproxy | Where-Object {$_.typename -like "search service*"} | Remove-spserviceapplicationproxy -RemoveData -confirm:$false
```

在结束本章之前，让我们做一个练习。

准备人员内容源

本练习的目的是准备爬网人员内容。人员搜索正常工作的先决条件如下：

1.  打开管理中心，导航到“应用程序管理”>“管理服务应用程序”。
2.  单击包含用户配置文件服务应用程序的行，注意不要打开用户配置文件服务应用程序。这将使功能区亮起。
3.  单击功能区中的“管理员”。
4.  键入将用于检索人员数据的默认爬网帐户的用户名，格式为“域\用户名”，然后单击“添加”。
5.  在权限列表中，选中“为搜索爬网程序检索人员数据”复选框。
6.  单击“确定”。

*   创建一个可正常工作的搜索服务应用程序
*   创建一个托管元数据服务应用程序，并确保托管元数据服务正在运行
*   用户配置文件同步已配置并正在同步

为了确保使用该帐户爬网配置文件存储，接下来需要创建一个爬网规则。



1.  导航到搜索服务应用程序。
2.  点击“爬网规则”。
3.  在“管理爬网规则”页面上，点击“新建爬网规则”。
4.  如果你对 MySite 主机使用了 HTTP，请在路径中键入 `sps3://<mysite 主机 URL>`；如果你对 MySite 主机使用了 HTTPS，请在路径中键入 `sps3s://<mysite 主机 URL>`。
5.  选中“使用正则表达式语法匹配此规则”复选框。
6.  选择“包含此路径中的所有项目”。
7.  选择“指定不同的内容访问帐户”，并再次以 `域\用户名` 格式提供你为“检索人员数据以供搜索爬网程序使用”所分配的帐户。
8.  输入密码并确认。如果你使用 SSL 加密网站流量，可以继续操作，根据需要取消选中“不允许基本身份验证”。如果你未使用 SSL，请不要取消选中“不允许基本身份验证”，因为如果取消选中，你将允许凭据以明文形式在网络上传输。
9.  点击“确定”。现在，你可以创建人员内容源了。
10. 确保 MySite 主机的起始地址及其关联的用户配置文件服务的起始地址不在任何现有内容源内。如果它们在现有内容源内，请从该现有内容源中移除 MySite 主机和用户配置文件服务的起始地址。
11. 在“内容源”页面上，点击“新建内容源”。
12. 将内容源命名为“人员”。内容源类型使用“SharePoint 网站”。
13. 将 MySite 主机 URL 和用户配置文件服务配置文件存储添加到起始地址。
14. 保持选中“爬网每个起始地址的主机名下的所有内容”复选框，并创建一些爬网计划，确保这些计划至少比其他非人员内容源的开始时间早两个小时完成。
15. 启动完全爬网。
16. 完全爬网完成后，如果你正在从 Active Directory 同步用户照片，请运行以下 PowerShell 命令。

```
    Update-SPProfilePhotoStore -CreateThumbnailsForImportedPhotos 1 -MySiteHostLocation ""
    ```

MySites 主机的 URL 类似于 [`https://mysites.domain.com`](https://mysites.domain.com) 。

在本章中，我们只是浅尝辄止地探讨了搜索管理这座冰山的一角。当然，其背后还有比我们这里所涉及的更深层次的内容；然而，这并非要贬低本章的内容，因为本章提供了大量关于排查搜索流程各个部分问题的有用信息。其中包含一些非常酷的 PowerShell 命令，以及大量对 Microsoft TechNet 和其他博客文章的引用，这些资源有助于你更深入地探索搜索这片海洋。

在下一章中，我们将通过你可能会遇到的各种问题的示例，在 SharePoint 中广泛展开讨论，并探讨这些问题的修复方法。

