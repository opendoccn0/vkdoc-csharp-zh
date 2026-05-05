# 3. 构建良好环境的更多关键设置

在本章中，我们将继续使用组件服务控制台，探讨与 SharePoint 2010 和 2013 中用户配置文件同步相关的一项关键设置，并讨论该设置的重要性。然后，我们将转换话题，研究 Windows 操作系统的 App Fabric 1.1 for Windows Server，并学习如何对 SharePoint 2013 和 2016 的分布式缓存服务进行故障排除和配置。我们将介绍一些用于在采用最小角色技术的服务器场中配置分布式缓存的 PowerShell 命令。

在讨论完分布式缓存的配置和故障排除后，我们将回到 SharePoint 2010 和 2013 中用户配置文件同步的配置和故障排除。由于 Forefront 标识组件已从 SharePoint 2016 中移除，因此关于 SharePoint 用户配置文件同步服务，这里没有什么可讨论的。我们不会讨论 Microsoft Identity Manager 服务器，它是 2016 本地环境中用于从 Active Directory 同步元数据的解决方案。

在彻底讲透用户配置文件同步之后，我们将讨论最小下载策略，并将其与发布基础架构进行比较。我们将讨论发布基础架构可能引发的问题以及这些问题的解决方案。在了解了发布基础架构为网站集及其网站带来了什么以及如何配置它之后，我们将讨论如何推出主机命名的网站集以及该过程中的步骤。

用于创建主机命名网站集的 PowerShell 命令将被分解和剖析。主机命名的网站集与主机标头网站集是同一回事，我特意提及这一点是因为微软决定放弃 HNSC 命名约定，转而采用 HHSC。因此，从本书的此处开始，当我们谈论主机命名的网站集时，我们将尽量将其称为主机标头网站集或 HHSC。我们将讨论如何推出 HHSC，为什么你可能希望使用它们而不是基于路径的网站集 (PBSC)，以及使 HHSC 上线所需的关键设置。

最后，我们将通过简短讨论账户管理、治理、日志记录位置和日志记录级别来结束本章。在账户管理部分，我们将讨论更改账户密码。我们将查看可用于故障排除的各种日志，并讨论在一些日志中可以查找的关键信息。

## 用于用户配置文件同步的 COM+ 安全设置

在运行用户配置文件同步的服务器上，COM+ 安全设置应允许服务器场账户远程启动和远程激活文件。默认情况下并非如此，但你可以轻松修改。这一构建良好环境的关键设置允许服务器场账户对计算机对象的 COM 安全设置拥有本地启动、远程激活和远程启动权限。这将有助于解决用户配置文件同步服务在启动时卡住的问题。它并非万能药，但可以作为一种预防措施，避免用户配置文件同步无法启动的棘手情况。它还有助于通信。

要设置此选项，请打开组件服务控制台，右键单击位于组件服务控制台中“组件服务”节点下的“计算机”文件夹内的“我的电脑”对象。找到并右键单击后，单击“属性”，然后选择“COM 安全”选项卡。在“启动和激活权限”限制内，你可以将服务器场账户添加到 ACL，然后授予该账户“本地启动”、“远程启动”和“远程激活”权限。

### App Fabric 和分布式缓存

如果你在 2013 或 2016 服务器场中遇到问题，并且已经仔细检查了权限，且最低权限设置均已正确到位，那么首先应该检查的地方之一就是分布式缓存——特别是当问题与以下任何一项相关时：

*   页面加载性能
*   身份验证
*   新闻源
*   OneNote 客户端访问
*   安全修整

例如，如果用户抱怨页面加载时间过长，而你在性能监视器中未看到任何表明内存耗尽的情况，请通过运行 `Use-CacheCluster` 后跟 `Get-CacheClusterHealth` 来检查分布式缓存的运行状况。希望你在“健康”列中的得分是 8 或更高，并且其余类别中的得分均为 0，如图 3-1 所示。

![A449972_1_En_3_Fig1_HTML.jpg](img/A449972_1_En_3_Fig1_HTML.jpg)

图 3-1.

分布式缓存运行状况良好

当你对分布式缓存执行任何操作时，始终以 `use-cachecluster` 命令开始。如果用户时而能够访问网站，时而又遇到访问被拒绝或其他与权限相关的奇怪行为，这可能与分布式缓存容量不足且已刷新有关身份验证的信息有关。如果发生这种情况，你需要更改缓存的大小，并可能需要更改运行分布式缓存服务的服务器数量。你还需要确保服务器上没有冲突的服务，我们稍后会详细讨论这一点。

由于分布式缓存是一个内存消耗大户，因此根据你的系统情况并参考微软的最佳实践建议，为其分配尽可能多的内存是一个好主意。微软建议尽可能使用专用的分布式缓存服务器，并且如果你从服务器添加或移除内存，务必调整分布式缓存的大小，因为缓存不会自动调整。

当你首次在服务器上安装 SharePoint 2013 或 SharePoint 2016 时，如果通过运行 `Get-cachehostconfig` 命令查看缓存主机配置，会发现分布式缓存似乎已配置为占用已安装内存的 5%。但实际上，分布式缓存服务占用了总内存的 10%。在首次配置缓存时，它使用 5% 的内存用于数据存储，另外 5% 用于内存管理开销。随着缓存数据的增长，分布式缓存服务会使用全部 10% 的已分配内存，这就是为什么你应该注意此服务，并知道如何更改缓存大小及其限制。

说到限制，如果你的服务器拥有超过 320GB 的 RAM，分布式缓存将自动被限制为仅使用 16GB 内存。并且，由于不建议为分布式缓存分配超过 16GB 的内存，因此即使对于拥有 34GB 或更多 RAM 的服务器，也绝不应分配超过此值。对于拥有 320GB 或更多 RAM 的服务器，其分布式缓存自动限制在 16GB 的原因是，当缓存超过此大小时，它会变得不稳定。我从未使用过那么大的服务器；因此，当微软表示如果分布式缓存内存分配超过 16GB，服务器可能会意外停止响应超过 10 秒时，我只能相信他们的话。



在决定分布式缓存的大小设置时，请务必为服务器上运行的其他进程和服务预留至少 2GB 内存，然后将剩余内存除以二，即可得出分布式缓存的大小。例如，如果服务器拥有 32GB RAM，微软的指导建议是为主机上的进程和服务预留 2GB，这样剩余 30GB。若将其对半分，则微软指导建议将分布式缓存设置为 15GB。这仅比 16GB 的最大值少 1GB。

关于分布式缓存，需要牢记的一点是：只有当您实际拥有多个分布式缓存主机时，才能真正发挥其最大效能。无论您做什么，都不要在没有分布式缓存主机的情况下运行 SharePoint 2013 或 2016 场，即使它必须与 Excel Services、Search Services、Project Server Web 应用程序和/或 SQL 服务共享主机。在您的场中只有一台服务器的情况下（这在开发环境中很常见），只需将分布式缓存上限设为一个较低的值，并为其他服务分配超过 2GB 的内存。在这种情况下，请以降低的性能级别运行搜索。

考虑到可用内存，最佳实践建议将缓存主机内存资源保持在 95% 利用率以下，以避免限制。当缓存主机服务器内存资源达到 95% 左右时，分布式缓存将开始限制请求，这意味着它会导致操作和事务等待。发生这种情况时，前面提到的五个领域可能会开始出现问题。这并不是说在限制开始之前它们不会显示问题。而且，一旦限制开始，它将不会停止，直到内存利用率降至 70% 以下。正因如此，您不应将诸如搜索服务这类内存消耗大户与分布式缓存运行在同一台服务器上。建议这样做以实现最大性能。微软还建议不要在分布式缓存主机上运行 Excel Services、Project Server 或 SQL 服务器，因为它们也都是内存密集型服务。

如果您已经在未运行 Excel Services、Search Services、Project Server 服务和 SQL 服务的服务器上运行分布式缓存，并且遇到了问题，您应该检查集群的运行状况，并可能更改分配给分布式缓存的内存量，和/或考虑向集群添加另一个主机。我的经验表明，当分布式缓存集群拥有三个或更多服务器并且大小设置适当时，其运行状态最佳。

说到大小设置，我们已经讨论了如何确定最大值以及最大值方面需要避免什么；但我们没有讨论最小值。分布式缓存的最小值基于微软建议的、运行分布式缓存的服务器最低物理内存要求 8GB。这意味着，如果您使用微软公式确定缓存大小，则最小缓存大小为 3GB（建议的最低物理内存 8GB – 为其他进程和服务预留 2GB = 6GB / 2 = 3GB）。

那么，既然我们了解了缓存应该设置多大（考虑到服务器上运行的其他程序，并且缓存至少应为 3GB），我们该如何设置缓存呢？我们如何确定当前缓存有多大？我们又该如何实现最小权限缓存？

在设置分布式缓存内存大小时，您需要考虑缓存集群中存在多少个缓存主机。与修补分布式缓存不同，当您设置内存时，需要关闭集群中所有缓存主机上的分布式缓存服务；因为如果您未能关闭所有主机上的服务，整个缓存将变得不稳定，并且您将很难让所有缓存主机上线。当您将 App Fabric CU 应用到只有一个分布式缓存主机的场时，您将关闭该服务器上的分布式缓存服务。当您的场中有多个缓存主机时也是如此。与修补的区别在于，当您修补集群中的一个节点时，您的场仍然可以从运行分布式缓存服务的其他一台或多台服务器中受益。

例如，假设您有一个包含三台运行分布式缓存服务的服务器的场，并且假设刚刚发布了适用于 Windows Server 的 App Fabric 1.1 的 CU8。目前，适用于 Windows Server 的 Windows Service App Fabric 1.1 的最新累积更新是 CU7。您可能会问，这个适用于 Windows Server 的 App Fabric 1.1 服务是什么？为什么他在谈论 app fabric，我以为我们在讨论修补分布式缓存。答案是，我们确实在讨论修补分布式缓存。App Fabric 服务是 Windows 操作系统服务，而名为分布式缓存的 SharePoint 服务实际上是一回事。事实上，当 SharePoint 被修补时，您并不会修补分布式缓存。

回到我们的例子，拥有三台分布式缓存服务器的场以及如何修补它。在非常高的层面上，您在一台机器上关闭分布式缓存，修补它，进行任何修补后的配置，然后启动分布式缓存服务。在一台机器上完成此操作后，您再继续下一台。这与增加缓存内存大小不同；因为当增加缓存内存分配大小时（所有机器上的大小必须相同），首要任务是关闭缓存集群，然后更改大小，最后启动集群。实际上，运行 PowerShell 来更新缓存大小的操作，如果集群完全健康，将导致集群上线。

用于使用新 CU 修补此场的 PowerShell 在一台机器上的管理 PowerShell 会话中执行：

```
Asnp *SharePoint *
Stop-SPDistributedCacheServiceInstance –Graceful
```

接下来，您应该等待一两分钟，让操作转移到其他主机。几分钟过后，您应该已经下载了更新文件，然后执行它并完成后续步骤。然后，在应用累积更新后，您可能需要配置垃圾回收，或者可能还有其他配置。如果您从未在 SharePoint 2013 场中更新过分布式缓存，您将需要配置垃圾回收，因为它直到适用于 Windows Server 的 App Fabric 1.1 的 CU3 才被引入。

有一些 PowerShell 脚本可以运行来配置垃圾回收，或者您也可以手动配置而无需使用脚本。为了手动配置垃圾回收，请导航到 `C:\Program Files\AppFabric 1.1 for Windows Server` 文件夹，如图 3-2 所示。

![A449972_1_En_3_Fig2_HTML.jpg](img/A449972_1_En_3_Fig2_HTML.jpg)

图 3-2.

App Fabric 1.1 文件夹

```
进入文件夹后，您需要编辑一个名为 DistributedCacheService.exe.config 的文件
```

通过右键单击它并选择用记事本打开，如图 3-3 所示。

![A449972_1_En_3_Fig3_HTML.jpg](img/A449972_1_En_3_Fig3_HTML.jpg)

图 3-3.

右键单击并选择“打开方式”



在记事本中打开文件后，你会注意到名为 `<configuration>` 的部分，并且该部分贯穿整个文件。在文件的最末尾，你会找到 `<configuration>` 部分的结束标记，它看起来像这样：`</configuration>`。正是在这个结束标记之前，你需要放置以下几行代码，以便在重启分布式缓存服务之前配置垃圾回收。

图 3-4 展示了 `DistributedCacheService.exe.config` 在配置垃圾回收之前的样子。

![A449972_1_En_3_Fig4_HTML.jpg](img/A449972_1_En_3_Fig4_HTML.jpg)

图 3-4.

未配置垃圾回收

在文件配置了垃圾回收之后，最后几行看起来如图 3-5 所示。

![A449972_1_En_3_Fig5_HTML.jpg](img/A449972_1_En_3_Fig5_HTML.jpg)

图 3-5.

已配置垃圾回收

将垃圾回收配置添加到配置文件后，你可以保存文件并启动服务。你可以使用 PowerShell 或从管理中心的服务页面上启动服务。要使用 PowerShell 启动服务，可以使用以下两行代码。在第一行中，你获取名为 Distributed Cache 的服务实例，然后调用 SharePoint 中每个服务实例都包含的 Provision 方法。

```
$ServiceOnServer = Get-SPServiceInstance | ? {$_.TypeName -eq "Distributed Cache" -and $_.Server.Name -eq $env:computername}
$ ServiceOnServer.Provision()
```

如果你还记得第 2 章中的 `get-member` cmdlet，你可以将 `get-spserviceinstance` 通过管道传递给 `get-member`，在屏幕停止滚动后，向上滚动一点就能看到各种方法，其中就包括 `provision`。对于 SharePoint 服务器上的服务而言，`Provision` 是启动，而 `Unprovision` 则是停止。

启动服务后，你需要在集群中的其他两台服务器上完成此过程，然后重置 IIS 并测试之前场中遇到的任何问题。通过将集群升级到最新测试过的 CU 并配置垃圾回收，你很有可能已经解决了问题。

如果你的缓存内存大小太小，缓存可能会受到限制，从而导致更频繁地刷新。为了增加缓存大小，你需要在所有主机上停止分布式缓存服务。你可以在每台主机上打开 PowerShell 并使用 `Stop-SPDistributedCacheServiceInstance –Graceful` 命令，或者登录到管理中心，导航到服务页面，并停止所有正在运行的实例。停止分布式缓存服务后，你可以运行以下 PowerShell 命令来验证它是否已取消预配：

```
$ServiceOnServer = Get-SPServiceInstance | ? {$_.TypeName -eq "Distributed Cache} | ft typename, status, server –auto -wrap
```

一旦该服务在场中的任何服务器上都不再处于已预配或已启动状态，你就可以将缓存大小更新为你想要的大小。在更新缓存大小之前，你应该使用一个命令将缓存主机配置获取到你的 shell 中，并查看当前缓存的大小。有多种方法可以做到这一点，但最简单的方法是直接运行以下命令：

```
Use-CacheCluster
Get-AFCacheHostConfiguration -ComputerName ComputerName -CachePort "22233"
```

你需要将 `ComputerName` 替换为你自己的计算机名；例如，如果你的服务器名为 `2013Cache`，那么你的命令将如下所示：

```
Use-CacheCluster
Get-AFCacheHostConfiguration -ComputerName 2013Cache -CachePort "22233"
```

运行上述命令后，如果你觉得已经准备好更改缓存使用的内存大小，就可以运行 `update-spdistributedcachesize` cmdlet。为此，你需要将 GB 转换为 MB，因为用于增加缓存大小的命令如下：

```
Update-SPDistributedCacheSize -CacheSizeInMB CacheSize
```

此命令只需在集群中的一台机器上运行。运行此命令后，它将更新所有主机上的缓存大小。如果你要将缓存大小更改为 6GB，命令将如下所示：

```
Update-SPDistributedCacheSize -CacheSizeInMB 6144
```

运行该命令后，主机将以新的内存大小启动，然后其他主机也会启动，并且这些主机上的缓存大小也会随之增加。关于这一切，一个非常重要的考虑因素是，这些机器上的实际物理内存大小应该相同。另一个关键要点是，切勿从服务控制台（services.msc）中停止和启动 Windows Server 的 App Fabric 1.1 服务。

到目前为止，我们已经了解了在每个缓存主机上配置分布式缓存内存分配大小、垃圾回收以及修补服务；但我们还没有讨论如何最小化 AppFabric 服务的权限。在这种情况下，PowerShell 是唯一一种既能最小化权限又不会破坏服务或损坏缓存的方法。当你打算将运行 Windows Server 的 AppFabric 1.1 的标识更改为场帐户以外的其他帐户时，必须使用 PowerShell。正如你从服务帐户页面所看到的，该页面没有为 AppFabric 服务提供选项，如图 3-6 所示。

![A449972_1_En_3_Fig6_HTML.jpg](img/A449972_1_En_3_Fig6_HTML.jpg)

图 3-6.

图形界面中无选项，请使用 PowerShell

你最好在配置内存大小之前以及修补之前或之后（但不要在这些操作期间）对分布式缓存进行最小权限设置。

我之所以喜欢先进行最小权限设置，是因为该过程的一部分涉及从集群中除一个分布式缓存主机之外的所有主机上移除并重新添加分布式缓存服务实例。例如，如果你有三个分布式缓存主机，在更改运行 Windows Server 的 App Fabric 1.1 的标识之前，你应该先从分布式缓存集群中移除其他缓存主机。在移除缓存主机之前，请确保停止分布式缓存服务并从服务器上移除分布式缓存服务实例。

```
Stop-SPDistributedCacheServiceInstance –Graceful
```

在完全移除实例之前，请等待几分钟。然后在下一个节点上执行相同操作，只保留一个节点。以下是用于移除分布式缓存服务实例的命令。

```
Remove-SPDistributedCacheServiceInstance
Add-SPDistributedCacheServiceInstance
```

一旦集群中只有一台主机运行分布式缓存服务，你就可以开始更改别名。不要在分布式缓存服务停止的情况下更改别名。以下代码行是使用 PowerShell 更改分布式缓存服务实例的唯一方法。无论你做什么，都不要使用服务控制台（services.msc）更改标识。你会在下面的代码行中注意到，只需要更改一处，即第一行中的 `domain\user_account` 值。

```
$acct = Get-SPManagedAccount "domain\user_account"
$farm = Get-SPFarm
$svc = $farm.Services | ? {$_.TypeName -eq "Distributed Cache"}
$svc.ProcessIdentity.CurrentIdentityType = "SpecificUser"
$svc.ProcessIdentity.ManagedAccount = $acct
$svc.ProcessIdentity.Update()
$svc.ProcessIdentity.Deploy()
```



运行此命令后，更改至少需要 8 分钟才能生效，如果未生效，则说明存在问题。当你启动缓存时，如果它迅速循环到“已停止”状态，或卡在“未知”状态，就说明有问题。此时，最佳做法是将一切恢复原状。可以这么说，清空记录，回到起点。

如果至少需要 8 分钟，那么请继续将其他分布式缓存主机添加回服务器场，然后更新缓存大小，并配置垃圾回收（如果尚未配置）。

如果仍有问题，以下段落将提供帮助。

一位名叫 Scott Fawley 的高级 SharePoint 工程师与我分享了这一系列脚本。Scott 在加入 Rackspace 之前，曾在 Microsoft SharePoint 支持部门工作超过十年。请相信我。如果分布式缓存出现问题，这是让你的服务器回到起点的正确方法。

如果你在服务器场中的多台服务器上遇到问题，则需要对所有服务器执行此操作。在逐行讲解这些代码时，我将分享另一个技巧，它可以让你收集服务器场中所有已安装或正在运行分布式缓存服务实例的服务器，然后将其移除。

当你运行完这些命令，并且 Windows 服务控制台 (services.msc) 中的“App Fabric 1.1 for Windows Server”服务显示为“已禁用”时，就说明你已成功清空记录。使用此脚本回到起点并移除分布式缓存集群：

```
Remove-SPDistributedCacheServiceInstance
$SPFarm = Get-SPFarm
$cacheClusterName = "SPDistributedCacheCluster_" + $SPFarm.Id.ToString()
$cacheClusterManager = [Microsoft.SharePoint.DistributedCaching.Utilities.SPDistributedCacheClusterInfoManager]::Local
$cacheClusterInfo = $cacheClusterManager.GetSPDistributedCacheClusterInfo($cacheClusterName);
$instanceName ="SPDistributedCacheService Name=AppFabricCachingService"
$serviceInstance = Get-SPServiceInstance | ? {($_.Service.Tostring()) -eq $instanceName -and ($_.Server.Name) -eq $env:computername}
if([System.String]::IsNullOrEmpty($cacheClusterInfo.CacheHostsInfoCollection))
{
$serviceInstance.Delete()
}
```

不要担心此命令输出的任何红色错误信息。它有时会出现一些，但这没关系，这可能意味着你已经部分卸载了该实例。运行上述代码后，你需要确保分布式缓存未安装在服务器场中的其他任何位置，除非你的服务器场是单服务器场。以下是用于验证分布式缓存是否安装在服务器场中任何其他虚拟机上的脚本，以及用于删除它们的命令：

```
$svc = Get-SPServiceInstance | Where {$_.TypeName -eq "Distributed Cache"}
$svc.Delete()
```

此命令应在获取并移除缓存集群的命令之后运行。确保之前集群中的所有主机上的“App Fabric 1.1 for Windows Server”服务都显示为“已禁用”状态。前面的命令将从服务器场中的任何服务器上移除分布式缓存服务实例。

在所有服务器都回到起点后，在你希望开始创建集群的那台服务器上运行以下命令：

```
$SPFarm = Get-SPFarm
$cacheClusterName = "SPDistributedCacheCluster_" + $SPFarm.Id.ToString()
$cacheClusterManager = [Microsoft.SharePoint.DistributedCaching.Utilities.SPDistributedCacheClusterInfoManager]::Local
$cacheClusterInfo = $cacheClusterManager.GetSPDistributedCacheClusterInfo($cacheClusterName);
$instanceName ="SPDistributedCacheService Name=AppFabricCachingService"
$serviceInstance = Get-SPServiceInstance | ? {($_.Service.Tostring()) -eq $instanceName -and ($_.Server.Name) -eq $env:computername}
if([System.String]::IsNullOrEmpty($cacheClusterInfo.CacheHostsInfoCollection))
Add-SPDistributedCacheServiceInstance
$cacheClusterInfo.CacheHostsInfoCollection
```

运行这些命令后，关闭你的 PowerShell 会话，然后打开一个新的管理会话并运行以下命令：

```
Use-Cachecluster
Get-CacheHost
```

你应该会看到集群的状态，并且它应该只显示一个状态为“UP”的主机。接下来，使用以下代码更改服务运行所用的标识，这与本章前面部分相同：

```
$acct = Get-SPManagedAccount "domain\user_account"
$farm = Get-SPFarm
$svc = $farm.Services | ?{$_.TypeName -eq "Distributed Cache"}
$svc.ProcessIdentity.CurrentIdentityType = "SpecificUser"
$svc.ProcessIdentity.ManagedAccount = $acct
$svc.ProcessIdentity.Update()
$svc.ProcessIdentity.Deploy()
```

8 分钟后，你可以通过运行 `Get-CacheHost` 再次检查集群状态，如果一切正常，则将其他主机添加到集群。最后，通过关闭所有主机、更改集群中第一台主机的大小，然后运行更新集群的命令来更新集群大小，如下所示：

```
Update-SPDistributedCacheSize -CacheSizeInMB 6144
```

好了，这一切都很好，但如果你仍然收到某种关于“无缓存主机信息”或“读取缓存信息时出错”的奇怪消息，该怎么办？这些信息位于何处？在这种情况下，你可以查看 `C:\Program Files\AppFabric 1.1 for Windows Server\DistributedCacheService.exe.config` 文件，验证该文件在集群配置节点中是否包含相同的信息，然后检查注册表以确认信息是否存在。但如果真的到了这一步，老实说，你最好使用前面的步骤从服务器场中彻底移除缓存集群。移除集群后，你可以比较服务器场中不同成员之间配置文件中的信息。服务器场中的每台服务器，即使是那些不是分布式缓存集群成员的服务器，都应该处于相同的 CU 级别，并且配置文件中的信息相同。图 3-7 显示了 `clusterconfig` 行的部分视图，其中显示了提供程序和连接字符串。

![A449972_1_En_3_Fig7_HTML.jpg](img/A449972_1_En_3_Fig7_HTML.jpg)

图 3-7.

CacheCluster 配置

复制此信息后，你可以查看注册表，并将配置文件中提供程序和连接字符串的值与注册表位置 `HKLM\SOFTWARE\Microsoft\AppFabric\V1.0\Configuration` 中显示的相同值进行比较。图 3-8 显示了一个遇到问题的服务器场，或者是一个尚未安装和启动分布式缓存服务实例的服务器。在此例中，该服务器尚未安装分布式缓存服务实例。

![A449972_1_En_3_Fig8_HTML.jpg](img/A449972_1_En_3_Fig8_HTML.jpg)

图 3-8.

分布式缓存未安装

一旦分布式缓存服务安装并启动，注册表将像配置文件一样保存连接字符串和提供程序的数据，如图 3-9 所示。

![A449972_1_En_3_Fig9_HTML.jpg](img/A449972_1_En_3_Fig9_HTML.jpg)

图 3-9.

分布式缓存已安装

请注意，你可以看到配置文件和注册表之间的关联。如果遇到两者不一致的情况，最佳做法是移除所有分布式缓存主机并清除集群。完成此操作后，你需要确保所有主机都处于相同的 CU 级别，即使它们不打算运行分布式缓存实例。

自发布以来，App Fabric 1.1 for Windows Server 服务已发布了七个 CU。从 CU3 开始支持垃圾回收。表 3-1 列出了 CU 级别及其关联的版本信息。

表 3-1.

App Fabric for Windows Server 累积更新版本



| CU 级别 | 产品版本 |
| --- | --- |
| CU1 | 1.0.4639.0 |
| CU2 | 1.0.4644.0 |
| CU3 | 1.0.4652.2 |
| CU4 | 1.0.4653.2 |
| CU5 | 1.0.4655.2 |
| CU6 | 1.0.4656.2 |
| CU 7 | 1.0.4657.2 |

你可以使用下面这行命令来返回你的 App Fabric 的产品版本。

```
(Get-ItemProperty "C:\Program Files\AppFabric 1.1 for Windows Server\PowershellModules\DistributedCacheConfiguration\Microsoft.ApplicationServer.Caching.Configuration.dll" -Name VersionInfo).VersionInfo.ProductVersion
```

这个脚本（并非我设计）的输出如图 3-10 所示。

![A449972_1_En_3_Fig10_HTML.jpg](img/A449972_1_En_3_Fig10_HTML.jpg)

图 3-10.

App Fabric 已修补至版本 1.0.4639.0，即 CU1

对于 SharePoint 2016，使用搜索、应用程序、前端或带搜索的应用程序等最小角色技术的服务器没有分布式缓存服务实例。如果你希望一台 2016 服务器运行分布式缓存服务实例，你需要确保该 2016 服务器正在运行带分布式缓存的前端、自定义、单服务器或分布式缓存最小角色。

*   WebFrontEnd（前端服务器角色）页面加载性能
*   Application（应用程序服务器角色）
*   DistributedCache（分布式缓存服务器角色）
*   Search（搜索服务器角色）
*   Custom（自定义服务器角色）
*   SingleServerFarm（单服务器场服务器角色）
*   WebFrontEndWithDistributedCache（带分布式缓存的前端）<- - 仅当拥有 2016 年 11 月 CU 或更高版本时才可能
*   ApplicationWithSearch（带搜索的应用程序）- 需要 2016 年 11 月 CU

在使用 2016 并执行我概述的任何操作时，如果你想从服务器上移除分布式缓存服务以将其从集群中删除，你应该将角色更改为 Web 前端。你可以直接从 SharePoint 2016 的中央管理或通过 PowerShell 更改服务器的角色。然后，当你只剩下一台运行着能实例化分布式缓存服务的角色的服务器时，你可以更改 App Fabric 1.1 for Windows Server 服务的标识。如果你打算更改集群的大小，在更新大小之前停止集群中所有主机的规则同样适用。你可以使用以下命令来停止 2016 分布式缓存服务实例。

```
$instanceName ="SPDistributedCacheService Name=AppFabricCachingService"
$serviceInstance = Get-SPServiceInstance | ? {($_.service.tostring()) -eq $instanceName -and ($_.server.name) -eq $env:computername}
$serviceInstance.Unprovision()
```

在你的服务器场中的每台服务器上运行该命令，然后使用 `Update-SPDistributedCacheSize` cmdlet 继续更新大小。关于大小调整的规则与 2013 相同，配置垃圾回收的规则也相同。奇怪的是，SharePoint 2016 安装时自带的 App Fabric 1.1 for Windows Server 服务已应用 CU7；但垃圾回收并未自动配置。这在我看来确实很奇怪。

在结束这次分布式缓存的讨论时，我必须提到微软有一个非常棒的资源，名为“规划和使用分布式缓存”，可以从 [`https://www.microsoft.com/en-us/download/details.aspx?id=35557`](https://www.microsoft.com/en-us/download/details.aspx?id=35557) 下载 .pdf 或 .visio 格式的文档。我强烈建议你获取一份作为参考工具。

## 用户配置文件同步

用户配置文件同步是最常被误解的服务之一。一个常见的误解是它与站点访问和安全性息息相关。另一个常见的误解是它与站点访问和安全性毫无关系。这两种误解都源于人们在谈论 SharePoint 时经常听到的一句话：“视情况而定。”实际上，用户配置文件同步与站点访问只有一点点关系。用户配置文件服务主要用于用户元数据，这些元数据可以在人员搜索中呈现。

用户配置文件服务中与权限相关的部分涉及如何提供对 SharePoint 站点的访问，而其内容则与同步的 Active Directory 组有关。如果你直接向用户提供访问权限，并且不使用 Active Directory 组来访问你的站点，那么用户配置文件服务应用程序就与站点访问无关。但是，如果你使用 Active Directory 组作为提供站点访问的唯一方式，或者你在 SharePoint 组内结合使用域组和直接添加到站点的用户，那么用户配置文件服务就与站点访问有关。因为如果用户的配置文件四个关键设置之一与组信息内同步的用户配置文件信息不同步，就可能导致 SharePoint 拒绝访问站点。

SharePoint 内置的用户配置文件服务应用程序会导入以下四个关键用户属性，这就是为什么该服务是服务器场中需要正确配置的关键设置：

*   Windows 安全标识符 (SID)
*   Active Directory 域服务 (AD DS) 用户主体名称 (UPN)
*   简单邮件传输协议 (SMTP) 地址
*   会话发起协议 (SIP) 地址

首次配置用户配置文件服务时，应确保至少已为 SharePoint 2010 和 2013 安装了 2015 年 5 月 CU，而启动服务器场的最佳 CU 级别是 2016 年 11 月 CU。创建服务器场后，应记住创建和同步用户配置文件服务的重要操作顺序。思考这个过程有几种不同的方式，我将两种都说明一下。如下所示。

第一条规则是，如果你尚未启动用户配置文件服务，就不要尝试配置服务应用程序，并且永远不要交互式地使用服务器场帐户进行此配置。也就是说，不要使用服务器场帐户登录。第二条规则是，在创建并启动用户配置文件服务应用程序之前，不要尝试启动同步服务。第三条规则是，为我的网站创建一个专用的 Web 应用程序，并确保在该 Web 应用程序中托管路径已存在且自助式网站创建已开启，然后再在该 Web 应用程序中创建网站集。你也可以在 Web 应用程序的根目录下创建 MySite 主机网站集。你应该使用安装帐户执行这些步骤。安装帐户应该是本地管理员。在此配置过程中，服务器场帐户也应该是本地管理员；在同步开始并且与 Active Directory 的连接建立后，可以将其移除。



另一种理解这种复杂情况的方式是：一旦你创建了 Web 应用程序，并将托管路径设置为通配符路径，请确保在该 Web 应用程序上允许自助式网站创建。在 Web 应用程序的根目录下创建一个“我的网站”主机网站集，然后确保在中央管理的“服务器上的服务”页面中启动了用户配置文件服务实例。完成这两步后，在“管理服务应用程序”中创建服务应用程序，然后在“服务器上的服务”页面上启动同步服务。同步服务启动后，请确保将要创建与 Active Directory 连接的帐户具有正确的权限，然后创建同步连接。使用安装帐户执行所有这些操作，并确保该帐户和服务器场帐户都是本地管理员。然后，为连接设置中使用的帐户建立与 Active Directory 的连接。同步启动、连接建立并运行一次同步后，将服务器场帐户从本地管理员组中移除。

在 SharePoint 2010 和 2013 中配置用户配置文件服务应用程序时，切勿手动操作相关的 Windows 服务。相关的 Windows 服务是**Forefront Identity Management Service**和**Forefront Identity Management Synchronization Service**。唯一需要手动操作这些服务的情况是：如果你的服务器场是 2011 年 6 月累积更新或更高版本，并且 Forefront Identity Management Service 正在运行，但 Forefront Identity Management Synchronization Service 未运行，在这种情况下，你需要启动 Forefront Identity Management Synchronization Service。

当服务无法启动时，你可以尝试排查几个问题：一是确保服务器场帐户具有本地安全策略中的“允许本地登录”用户权限分配，并且是本地管理员组的成员。然后使用服务器场帐户登录，再注销该帐户，并使用安装帐户重新登录，以继续启动用户配置文件服务。这种登录再注销服务器场帐户的操作，有助于固化服务器场帐户的所有 Windows 设置。你对服务器场帐户的操作到此为止。在尝试启动用户配置文件同步服务之前，请确保安装帐户是域管理员，并且是服务器场中所有计算机上的本地管理员组成员。

如果执行这些操作后服务仍然无法启动，则使用 PowerShell 停止同步服务，因为服务可能卡在“正在启动”状态，导致“服务器上的服务”页面上没有停止操作。以下 PowerShell 命令用于停止同步服务：

```
$UPS = Get-SPServiceInstance -EA "SilentlyContinue" | Where {$_.TypeName -eq "User Profile Synchronization Service" -and $_.Server -match $server}
$UPS.Unprovision()
```

同步服务停止后，你需要删除任何可能挂起并尝试同步用户配置文件的计时器作业。以下两行代码仅在同步服务确实卡在“正在启动”状态时才会返回结果。

```
$timerjob = Get-SPTimerJob -EA "SilentlyContinue" | where {$_.Name -eq "ProfileSynchronizationSetupJob"}
$timerjob.Delete()
```

运行这些代码时，你可能会看到一些红色错误信息，提示“无法对空值表达式调用方法”。不必担心，这是 PowerShell 和 SharePoint 在告诉你该计时器作业不存在。

之后，你需要删除 ForeFront Identity 服务在尝试启动同步时创建的证书。你可以使用 PowerShell 删除它们，但暂时不要尝试同步。要手动删除这些证书，请打开证书管理器，在每个存储中查找主题包含“Forefront Identity Manager”字样的证书。要使用 PowerShell 删除，请确保以管理员身份打开 PowerShell 会话，然后将以下代码粘贴到窗口中，并多次按回车键，直到提示符返回。

```
$allCertStores = Get-ChildItem -Path cert:\LocalMachine | %{$_.name}
foreach ($certstore in $allCertStores)
{
$store = New-Object System.Security.Cryptography.x509Certificates.x509Store($certstore,"LocalMachine")
$store.Open("ReadWrite")
$certs = $store.Certificates | ? {$_.subject -like "*ForefrontIdentityManager*"}
ForEach ($cert in $certs)
{
if($cert){$store.Remove($cert)}
}
$store.Close()
}
```

完成后，你应该清除 SharePoint 配置缓存：停止计时器服务，导航到缓存位置，删除 XML 文件，将 cache.ini 文件的值重置为 1，并在服务器场中的每台服务器上重复此操作，然后启动计时器服务，并观察所有 XML 文件是否被重新创建。互联网上有很多关于清除配置缓存的博客文章。我有一篇是关于一个我未编写的优秀脚本的重新整理，地址是[`https://anothersharepointblog.com/clearing-the-config-cache-with-powershell`](https://anothersharepointblog.com/clearing-the-config-cache-with-powershell)。

此时，如果你仍然遇到问题，可以尝试按照 Spencer Harbar 的建议，使用以下 PowerShell 将 UPS 重置回初始状态。

```
Add-PSSnapin Microsoft.SharePoint.Powershell
# 以下命令仅当服务器上只有一个数据库和一个服务应用程序时有效。
# 如果有多个，请使用 Get-SPDatabase 和 Get-SPServiceApplication
# 获取 GUID 并传入，而不是使用管道绑定
$syncDBType = "Microsoft.Office.Server.Administration.SynchronizationDatabase"
$upaSAType = "User Profile Service Application"
$syncDB = Get-SPDatabase | where-object {$_.Type -eq $syncDBType}
$upa = Get-SPServiceApplication | where-object {$_.TypeName -eq $upaSAType}
$syncDB.Unprovision()
$syncDB.Status = "Offline"
$upa.ResetSynchronizationMachine()
$upa.ResetSynchronizationDatabase()
$syncDB.Provision()
# 我们必须重新启动计时器服务，以便状态反映在
# “服务器上的服务”和“管理 UPA”中
Restart-service SPTimerV4
# 在此阶段，我们必须将服务器场帐户添加到 SyncDB（上述
# 步骤会移除该用户），请记住默认架构必须是'dbo'。
# 如果不这样做，UPS 配置将失败。
```

请密切关注 Spencer 给出的建议，他在脚本中注释道，此脚本适用于只有一个用户配置文件服务应用程序的服务器场，并且运行脚本后，你应该在同步数据库上设置服务器场帐户权限。设置帐户权限将在接下来的段落中说明。

如果问题仍然存在，另一个需要检查的事项是：服务器场帐户和安装帐户是否都具有对用户配置文件服务应用程序数据库的访问权限。例如，如果你打开了 ULSViewer（我们将在后续章节深入讨论的一个工具），当配置文件同步尝试启动时，你可能会看到以下条目：

```
05/07/2017 08:22:22.00  OWSTIMER.EXE (0x0950)  0x1880  SharePoint Portal Server  User Profiles     9i1w  Medium  ILM Configuration: Error 'ERR_CONFIG_DB'.  de5aef9d-212f-807b-4ebf-317f8875cab4
```

如果你看到此错误，意味着你的帐户对同步数据库没有足够的权限。



登录到您的 SQL 服务器并打开 SQL Server Management Studio (SSMS)。打开 SSMS 后，查看每个帐户的用户映射。确保这些帐户在 Profile、Social 和 Sync 数据库上拥有 `db_owner` 角色。完成任何更改后，应再次尝试启动同步。

此时，您已经尝试了许多方法来启动此服务，并且肯定已成功将您的服务器场修补到 2015 年 5 月 CU 或更高版本。如果是这种情况，您应该在“服务器上的服务”页面启动“用户配置文件服务”，然后再次尝试启动同步。

作为最后的手段，在重新创建用户配置文件服务应用程序之前，您可以尝试使用服务器场帐户登录并启动同步。然而，应尽量避免这样做，因为服务器场帐户绝不应以交互方式使用。请使用安装帐户来安装用户配置文件服务。不过，您也可以使用安装帐户登录，然后以服务器场帐户身份打开 PowerShell，并以服务器场帐户身份运行脚本来安装用户配置文件服务。Spencer Harbar 有一篇非常好的博客文章描述了这一点，网址为 [`http://www.harbar.net/archive/2010/10/30/avoiding-the-default-schema-issue-when-creating-the-user-profile.aspx`](http://www.harbar.net/archive/2010/10/30/avoiding-the-default-schema-issue-when-creating-the-user-profile.aspx)。

另一种有时能让同步开始工作的方法是，通过运行安装后配置向导 (psconfiggui.exe) 来“拨动一下开关”。运行 psconfig 向导时，请确保将服务器保留在场中，并将管理中心网站保留在该服务器上。psconfig 向导成功运行后，查看场中的服务器页面，确保所有 SharePoint 服务器都显示“无需操作”，如果有任何服务器不是此状态，则在未显示“无需操作”的服务器上运行 psconfig 向导。如果 psconfig 向导未成功完成，请打开日志文件并启用区分大小写搜索“ERR”。查看错误并尝试解读其含义。这些日志及其他日志中的文本，是在 SharePoint 中遇到任何错误时进行谷歌或必应搜索的最佳途径。

运行 psconfig 后，尝试启动同步。此时，您需要打开 ULSViewer 并跟踪该过程。您可以从官方下载位置 [`https://www.microsoft.com/en-us/download/details.aspx?id=44020`](https://www.microsoft.com/en-us/download/details.aspx?id=44020) 获取 ULSViewer 的副本。将可执行文件下载到 SharePoint 服务器并双击后，您应从 ULS 中打开并筛选“Profile”。第 9 章提供了更详细的步骤说明，以防您不熟悉 ULSViewer。

如果同步仍然无法启动，Bjorn Roalkvam 编写了一个很棒的脚本，在尝试启动用户配置文件服务时从未让我失望过。如果此脚本无法启动同步，并且您已验证数据库权限正确，那么您肯定需要重新构建用户配置文件服务应用程序。

您可以从 Bjorn 的博客 [`https://sharepointbjorn.com/2014/06/25/user-profile-synchronization-autofixer/`](https://sharepointbjorn.com/2014/06/25/user-profile-synchronization-autofixer/) 下载该脚本的副本。Bjorn 的博客也对该脚本的使用方法进行了非常直接的说明；所以，我建议您去那里阅读相关内容。基本上，您需要使用正确的帐户运行它，并知道服务器场密码，仅此而已，它会完成其余所有工作。正如我已经提到过，但为了强调会再提一次，如果此脚本无法启动您的用户配置文件同步，那么您需要确保服务器场处于正确的修补程序级别，并重新创建用户配置文件服务应用程序。

考虑到所有这些步骤，最好在重新构建之前，先回顾一下启动用户配置文件同步的所有故障排除步骤。请验证以下各项：

*   服务器场帐户是本地管理员，并且已登录一次然后注销
*   正在使用安装帐户启动同步
*   服务器场帐户在本地安全策略中拥有“允许本地登录”用户权限分配
*   先前 Forefront Identity Manager (FIM) 的证书已从本地证书存储中删除
*   用于配置文件同步设置的计时器作业（名为 ProfileSynchronizationSetupJob）已被删除（如果存在）
*   SharePoint 配置缓存已被清除
*   SharePoint 服务器场至少已修补到 2015 年 5 月 CU 或更高版本
*   已验证安装帐户和服务器场帐户在 Profile、Social 以及最重要的 Sync 数据库上拥有 `db_owner` 角色
*   将 UPS 重置回初始状态
*   停止用户配置文件服务，重新启动它，然后尝试同步
*   运行了 PSConfigGUI.exe
*   运行了 Bjorn Roalkvam 的脚本

如果服务器场是新建的，这是第一轮尝试，并且您已执行了所有步骤，但用户配置文件同步仍然无法启动，那么您应该重新构建用户配置文件服务应用程序。如果服务器场不是新建的，则不要仓促地重新构建用户配置文件服务应用程序，因为可能存在许多自定义的用户和组织属性以及自定义的组织配置文件子类型，重新构建会清除这些内容。因此，在现有服务器场上重新构建之前，请务必记录在用户配置文件服务应用程序中所做的所有自定义设置。

如果您决定删除用户配置文件服务应用程序，可以通过管理中心 ➤ 管理服务应用程序页面，选择用户配置文件服务应用程序，然后单击功能区操作组中的“删除”图标来完成。如果选择使用此方法（而非 PowerShell），请记得选中“删除与服务应用程序关联的数据”复选框，如图 3-11 所示。

![A449972_1_En_3_Fig11_HTML.jpg](img/A449972_1_En_3_Fig11_HTML.jpg)

图 3-11.

通过 GUI 删除用户配置文件服务应用程序

如果您想使用 PowerShell 删除用户配置文件服务应用程序及其所有数据，可以运行以下命令：

```
Get-SPServiceApplication | ? {$_.typename –like “user*”} | Remove-SPServiceApplication –RemoveData –confirm:$false
Get-SPServiceApplicationProxy | ? {$_.typename –like “user*”} | Remove-SPServiceApplicationProxy –RemoveData –confirm:$false
```

重新创建用户配置文件服务应用程序是一个直接的操作，可以通过 GUI 或 PowerShell 完成。如果您使用 PowerShell 创建用户配置文件服务应用程序，则必须注意服务器上的用户帐户控制设置，因为它们可能导致数据库架构配置不正确，从而引发问题。

同步启动后，您可以在用户配置文件服务应用程序中创建与 Active Directory 同步的连接。如果在创建连接时遇到任何错误，请确保用于连接 Active Directory 的帐户拥有“复制目录更改”权限；如果您使用的是运行 Windows Server 2008 的服务器，该帐户还应拥有“复制目录更改所有”权限。我们将在讨论日志的章节中再次探讨这个问题。



## 修补

由于修补服务器场是良好构建中非常重要的一环，我们来讨论一下修补过程中的故障排除问题，以及应用补丁时需要注意的一些方法和事项。首先要理解的是，修补并没有所谓的“神奇”服务器顺序。很多网络上的说法是，你应该先修补运行管理中心的应用服务器，然后再修补场中的其余服务器。这仅仅是一种偏好。

应用补丁时，你可以手动操作，也可以使用像 Russ Maxwell 编写、我在 [`https://anothersharepointblog.com/applying-cus-to-sharepoint-2013-servers-with-powershell`](https://anothersharepointblog.com/applying-cus-to-sharepoint-2013-servers-with-powershell) 上转载过的脚本。这个脚本效果很好，因为它会停止搜索服务、IIS 管理服务和 SharePoint 定时服务；这能提高补丁的生效速度。然后，在补丁应用到服务器后，脚本会重新启动这些服务，前提是你没有意外地让补丁事先重启服务器。因此，在使用这个脚本时（我强烈推荐），请确保在补丁应用后，对任何要求重启服务器的提示都回答“否”。然后，在脚本重启了搜索服务、IIS 管理服务和 SharePoint 定时服务之后，你就可以重启服务器，一切都会恢复正常。

重启完成且服务器重新上线后，你应该通过 GUI 或使用 PowerShell 运行安装后配置向导（psconfiggui.exe）。如果你选择使用 PowerShell，对应的 cmdlet 是：

```
PSConfig.exe -cmd upgrade -inplace b2b -force -cmd applicationcontent -install -cmd installfeatures
```

有时 psconfig 会报告数据库失败，原因是 SharePoint 功能未从数据库中正确移除。这通常发生在内容数据库上。有时你可以通过使用 `-skipintegritychecks` 参数，逐个数据库地运行 `upgrade-spcontentdatabase` 命令来解决这个问题。如果采用这种方法，请确保数据库未设置为只读，因为只读数据库无法升级。你可以在 SQL 中通过查看数据库属性的“选项”页面来检查这一点，如图 3-12 所示。

![A449972_1_En_3_Fig12_HTML.jpg](img/A449972_1_En_3_Fig12_HTML.jpg)

图 3-12.

数据库不是只读状态

只要“只读”属性为 false，你就可以继续；但如果为 true，你应该将其改为 false，然后尝试升级数据库。用于升级数据库的 cmdlet 是：

```
Upgrade-SPContentDatabase  -skipintegritychecks
```

`skipintegritychecks` 参数听起来很糟糕，好像我们忽略了什么重要的事情，但实际上我们只是告诉 SharePoint 忽略那些在之前 psconfig 失败时报告的功能缺失和安装文件缺失问题。当某个解决方案部署到网站集、在网站内激活，然后未先在网站中停用就被收回和移除时，就会导致功能缺失和安装文件缺失。这并不一定意味着数据库已损坏，但它缺乏完整性，因为数据库中会包含对场中已不存在的功能和安装文件的引用。发生这种情况时，psconfig 通常会失败，并提示它发现了所有这些功能，但它们不在场中；然而它们却存在于数据库中。

在运行 `upgrade-spcontentdatabase` 之后，通过命令行或 GUI 再次运行 psconfig，你应该会成功运行。

每当 psconfig 失败时，最好先排查它在首次失败时提供的日志。通常，日志会指示 SharePoint 是否无法访问数据库，或者是否存在功能或安装文件缺失的问题，以及哪个数据库包含对这些功能的引用。如果你处理的是拥有数百个内容数据库的服务器场，这会有很大帮助，因为可能只有少数几个数据库存在问题。一旦确定了有问题的数据库，并检查确认该数据库不是只读状态，请确保安装帐户具有 `db_owner` 角色，并且场帐户也具有 `db_owner` 角色。

最后，在结束本节关于修补的内容时，请记住，运行 `psconfiggui.exe` 与运行 `psconfig.exe` 相比，绝对没有什么可羞愧的。实际上，我更倾向于先通过 GUI 运行向导，然后在需要动用“大杀器”时再求助于 PowerShell。

## 发布基础架构与最小下载策略

发布基础架构引入了一个名为“设计管理器”的新功能，它允许开发人员基于他们创建的 HTML 设计来创建 SharePoint 母版页。问题在于，设计管理器生成的母版页并不支持最小下载策略。最小下载策略（MDS）母版页包含一个名为 `AjaxDelta` 的控件，该控件通过控制在刷新时加载页面的哪些部分以及缓存哪些部分，来帮助提高页面加载速度。

如果你想使用通过发布基础架构创建的页面，或者想利用发布基础架构用于使用变体的网站，你应该停用 MDS 功能。如果不这样做，你可能会遇到两次页面加载：第一次加载 MDS 使用的 `start.aspx` 页面，然后加载 `start.aspx` 背后的发布页面的完整路径。

在排查页面加载问题时，你应该始终关注发布功能对加载时间的影响。如果你的服务器有足够的内存，比如 24GB 或更多，你可以关闭 MDS，并使用针对发布优化过的母版页，从而获得非常出色的页面加载速度。另一方面，如果你没有大量内存，MDS 可以通过仅重新加载由 `AjaxDelta` 包裹的页面部分，为你带来相当不错的性能。因此，如果你遇到页面开始加载，然后很快又再次加载的闪烁现象，你应该考虑要么停用 MDS 并使用发布功能，要么使用具有处理 `AjaxDelta` 的母版页的发布页面，或者直接使用为 MDS 制作的母版页。

在第 2 章中，我们讨论了如何在对象模型级别和 Web 应用程序级别使用 PowerShell 开启发布功能；但我们没有讨论需要在网站集内进行的设置，以便全面启用发布功能。在设置好 SuperUser 和 SuperReader 之后，打开网站设置，如果你不在顶级网站，请导航到那里。换句话说，在网站集上打开网站设置，然后确保你没有看到“转到顶级网站”的链接。

发布功能的激活必须按照特定顺序进行。如果该功能未在网站集级别激活，则无法在网站集的子网站上激活发布功能。

在“网站操作”下点击“管理网站功能”，并停用“最小下载策略”。然后返回顶级网站的“网站集设置”页面，在“网站集管理”下点击“网站集功能”。在停用 MDS 后，从“网站集功能”页面激活发布功能。然后，在“网站操作”下点击“管理网站功能”，并在网站级别激活发布功能。别担心。如果你顺序搞错了，SharePoint 会给出提示，告诉你发布基础架构所依赖的条件，以减轻你的排查痛苦。




点击“网站集输出缓存”，在打开后启用输出缓存，以便母版页开始缓存在服务器内存中。根据使用需求，为匿名用户和/或已认证用户选择一个配置文件。在主要用于协作或主要用于信息消费的网站之间进行选择，例如在仅发布内容的外网场景中。然后勾选与您希望允许设计人员利用页面输出缓存相关的复选框，并点击“确定”。您将返回网站集设置页面，只需再进行一项设置即可完全启用发布功能，那就是网站输出缓存。网站输出缓存之于 SPWeb，就如同网站集输出缓存之于 SPSite。点击“网站输出缓存”后，对所有网站和子网站进行设置，然后将这些设置应用于所有子网站。尽可能继承设置是个好主意，因此您在这里真正需要做的就是勾选“将这些设置应用于所有子网站”复选框，然后点击“确定”。

发布基础架构一旦激活，就会创建一个列表和五个库，分别命名为“页面”、“工作流任务”、“图像”、“网站集图像”和“网站集文档”。有时用户会使用 SharePoint Designer 或第三方工具进行一些不当操作，删除然后尝试重新创建“页面”库。其他库也会发生这种情况，但我特别提到页面，是因为它似乎比其他任何地方都更常发生。您可以通过将鼠标悬停在给定库的应用图标旁的省略号上来轻松判断该库是否是由发布基础架构自动创建，还是手动重新创建的，您会看到这条消息：“此系统库由发布功能创建，用于存储在此网站中创建的页面。”如果您查看的是手动创建的库上的页面库，那么悬停时很可能不会显示系统提示文字。

## 帐户管理

当您想到帐户管理时，会想到什么？我会想到我的银行账户以及里面有多少钱。然后我很快就感到沮丧，如此等等。谈到 SharePoint，我会想到用于最小权限原则的服务帐户。在所有帐户中，场帐户是最重要的，其次是运行各种服务应用程序池的帐户，以及用于运行托管网站集内内容的 Web 应用程序的应用程序池的帐户。安装帐户虽然是一个拥有全部权限的管理员帐户，但在此列表中排在最后，因为它不运行任何服务，或者至少不应该运行。

当涉及到更改这些帐户的密码时，我听说过一些可怕的故事，管理员认为要更改密码就需要新建一个场，这完全不符合事实。这些帐户的密码可以在 Active Directory 中更改，只要密码从未被手动输入到 IIS 中，SharePoint 将处理其余部分。管理员在帐户管理方面遇到问题，通常是因为直接在 IIS 或 Windows 服务控制台中进行更改。这之所以会带来问题，是因为 SharePoint 无法感知这些对标识的更改。因此，请避免在 IIS 中手动更改标识，如果您想更改某个 Windows 服务或 SharePoint 应用程序池运行所用的帐户，请使用管理中心中的“服务帐户”页面。

然后，当需要更改密码时，您可以使用 Active Directory 进行更改。或者，您可以使用命令行，使用 `net user` 命令。我们将在本章末尾提供一个练习，介绍如何通过命令行更改密码。

## 日志记录位置和级别

在 SharePoint 中进行日志记录时，进行故障排除时会用到几种不同的日志。以下是各种日志的列表：

*   Windows 事件日志：应用程序、系统、安全、资源耗尽等。
*   IIS 网站日志和失败请求日志
*   IIS 错误日志和 SMTP 日志
*   SharePoint ULS 日志

Windows 事件日志默认位于以下目录：`%SystemRoot%\System32\Winevt\Logs\`。在所有 Windows 操作系统中，`%systemroot%` 路径变量解析为 `C:\windows`。如果您想知道某个变量解析到哪里，可以在网上查找，或者在运行栏中输入它并点击“确定”，让 Windows 资源管理器为您显示路径。

IIS 网站日志位于 `C:\inetpub\logs\LogFiles`，失败请求日志位于 `C:\inetpub\logs\FailedReqLogFiles`。默认情况下，这两种日志都使用 UTC 时间，因此在故障排除时需要记住这一点，以确保您不是在向前或向后查看时间，因为如果服务器时间不在 UTC 时区，它将与 IIS 日志不同。另一个有助于理解这些日志的方法是，如何确定哪个日志对应哪个网站，答案如下：打开 IIS 管理控制台 (`inetmgr.exe`)，然后点击“网站”，如图 3-13 所示。

![A449972_1_En_3_Fig13_HTML.jpg](img/A449972_1_En_3_Fig13_HTML.jpg)

图 3-13.

网站 ID

请注意每个网站都有一个 ID。现在，如果您导航到 `C:\inetpub\logs\LogFiles`，您会看到每个网站都有自己的文件夹。例如，门户主页网站的日志位于名为 `C:\inetpub\logs\LogFiles\W3SVC2043940602\` 的文件夹内。在阅读 IIS 日志时，您会注意到末尾有四个非常有用的值。请参考此图表以及随后的项目符号列表说明。

*   `sc-status` - 是 HTTP 状态码的主要部分
*   `sc-substatus` - 是子状态，例如，对于 503.19 HTTP 状态，子状态就是 19 部分
*   `sc-win32status` - 是 Windows 系统错误代码
*   `time-taken` - 是发送响应所花费的时间（以毫秒为单位）

```
sc-status sc-substatus  sc-win32status time-taken
====================================================
503    19       0        218
```

如果您浏览 IIS 日志并看到大量 200 状态码，您应该来一杯您最喜欢的冰镇提神饮料，因为 200 意味着“好的。客户端请求已成功。”TechNet 文章 [`https://support.microsoft.com/en-us/help/943891/the-http-status-code-in-iis-7.0,-iis-7.5,-and-iis-8.0`](https://support.microsoft.com/en-us/help/943891/the-http-status-code-in-iis-7.0,-iis-7.5,-and-iis-8.0) 详细列出了各种 `sc-status` 代码的含义。这是一个值得保存为收藏夹、复制到 OneNote，甚至保存到 Word 文档或 Excel 文件的好页面。我没有将其复制到本书中的唯一原因是我有孙子孙女，我希望他们的孙子孙女也能爬树。

如果您浏览 IIS 日志并看到类似这样的内容，您会注意到发生了一次访问被拒绝的情况，随后页面加载时间非常长：

```
2017-05-07 21:01:19 127.0.0.1 GET /PublishingImages/Forms/Thumbnails.aspx - 80 - 127.0.0.1 Mozilla/4.0+(compatible;+MSIE+7.0;+Windows+NT+6.3;+WOW64;+Trident/7.0;+.NET4.0E;+.NET4.0C;+.NET+CLR+3.5.30729;+.NET+CLR+2.0.50727;+.NET+CLR+3.0.30729) http://portal.contoso.com/_layouts/15/viewlsts.aspx 401 1 2148074254 15
2017-05-07 21:03:03 127.0.0.1 GET /PublishingImages/Forms/Thumbnails.aspx - 80 0#.w|contoso\2013installer 127.0.0.1 Mozilla/4.0+(compatible;+MSIE+7.0;+Windows+NT+6.3;+WOW64;+Trident/7.0;+.NET4.0E;+.NET4.0C;+.NET+CLR+3.5.30729;+.NET+CLR+2.0.50727;+.NET+CLR+3.0.30729) http://portal.contoso.com/_layouts/15/viewlsts.aspx 200 0 0 103684
```



当您遇到 sc-win32status 时，有时可以使用 `net helpmsg <sc-win32status 编号>` 来获取更多信息。但这并非每次都有效，有时显示的编号并非有效状态。描述 0–400 代码范围内各种 win32status 编号的列表位于 [`https://msdn.microsoft.com/en-us/library/ms681382.aspx`](https://msdn.microsoft.com/en-us/library/ms681382.aspx)。错误代码范围是 0–15999，因此 21408074254 肯定不是与 win32status 相关的错误代码。

IIS 错误日志位于 `C:\Windows\System32\LogFiles\HTTPERR`。这些日志也采用 UTC 时间，并会报告 SharePoint 中可能发生的任何错误。如果没有任何可报告的内容，您只会看到一个连字符，希望情况如此。

默认情况下，IIS SMTP 日志位于 `C:\Windows\System32\LogFiles\smtpsvc1`。这些日志为您提供有关 SharePoint 内邮件操作的故障排除信息。

SharePoint 日志有两种类型：**诊断日志**和**使用情况日志**。这两种日志都位于默认位置 `C:\Program Files\Common Files\microsoft shared\Web Server Extensions\15\LOGS`。最佳实践是将日志从操作系统驱动器转移到单独的驱动器，这是可行的——在这种情况下，日志可能位于任何位置。

但这并非无章可循。您可以通过查看管理中心内的监控设置并运行快速 PowerShell 命令，或者通过打开 ULSViewer 并选择从 ULS 打开，来确定日志的位置。ULSViewer 程序可以检测 ULS 的日志记录位置。

在管理中心查找日志的方法如下：单击“监控”➤“配置诊断日志记录”并向下滚动。日志记录位置列在“跟踪日志”部分的“路径”框中。要确定使用情况数据收集的位置，请单击“监控”➤“配置使用情况和运行状况数据收集”，向下滚动到“使用情况数据收集设置”，然后查看“日志文件位置”框。

要使用 PowerShell 查找日志文件位置，您可以输入 `(Get-SPDiagnosticConfig).LogLocation` 来查找跟踪日志位置，输入 `(Get-SPUsageService).usagelogdir` 来查找使用情况和运行状况日志位置。它们不必位于同一目录中；这属于管理偏好。从编写脚本来查看 ULS 日志的角度来看，如果使用情况和运行状况日志与跟踪日志位于同一目录，脚本编写者的负担会小得多。

默认日志记录级别设置旨在使日志不会过大，同时仍包含有关事件的中等及以上级别的信息。在任何故障排除场景中，将日志记录级别提高到 VerboseEx 并不罕见，这可以提供您能从日志中获取的最多信息。当您使用 PowerShell 提高此级别时，不要忘记将其恢复为正常。`Clear-SPLogLevel` 是将日志记录级别快速轻松地恢复为正常的方法。`Set-SPLogLevel –TraceSeverity VerboseEx` 是用于将整个服务器场中的日志记录级别提高到最高级别的命令。

## 基于路径与基于主机名的网站集

当 SharePoint 最初问世时，基于路径的网站集确实是主要焦点；然而，当 SharePoint 2010 登场时，微软开始谈论备受瞩目的**基于主机名的网站集**。当 2013 年首次亮相时，微软建议 HNSC 是部署网站集在性能方面的推荐最佳实践。这并不是说基于路径的不好，因为它们并不差，只是扩展性不太好。

微软已经测试了基于路径的网站集，并确定每个 Web 应用程序的支持限制为 20 个网站集。由于每个服务器场仅支持 20 个 Web 应用程序，这意味着如果您选择使用基于路径的网站集，您的服务器场中具有不同 URL 的最大网站集数量将为 400 个（20×20）。如此规模的服务器场将占用相当大的内存，因为 IIS 中的所有那些应用程序池都需要额外的处理能力。

对于基于主机名的网站集（HNSC），也称为主机标头网站集（HHSC），支持的最大限制是 750,000 个，其中 500,000 个是 MySite 网站集，250,000 个与其他类型的网站相关。HHSC 只能使用 PowerShell 创建，并且所有 HHSC 都在同一个 Web 应用程序内创建。运行 HHSC 所需的资源要少得多，并且您可以用更少的实际资源获得更多的网站集。

HHSC 的一个优点是其呈现给用户的方式。在 IIS 中，它们都位于同一个站点内，并拥有自己独特的绑定。对用户而言，您可以让 `accounting.contoso.com` 与 `insurance.contoso.com` 和 `litigation.contoso.com` 位于同一个 IIS Web 站点中提供服务。您可以使用通配符证书，例如 `*.contoso.com`，或者如果您想使用单独的单一命名证书，也可以通过使用 IIS 中的服务器名称标识功能来实现。

当 HHSC 被创建时，它们会在一个 Web 应用程序内启动。虽然可以在托管 HHSC 的 Web 应用程序中容纳基于路径的网站集，但我不建议这样做；相反，我建议为所有 HHSC 设置一个单独的 Web 应用程序，然后根据基于路径的网站集的需要创建任意数量的 Web 应用程序。

从服务器访问基于路径或主机标头的网站集时，您需要考虑 Internet Explorer 中的环回安全功能，方法是创建一个名为 `DisableLoopbackCheck` 的 dword 值，或者使用名为 `BackConnectionHostNames` 的多字符串值。两者选其一即可，无需同时使用。`DisableLoopbackCheck` 的好处在于它涵盖了当前和未来的所有网站集，而 `BackConnectionHostNames` 则需要在每次创建网站集时进行更新。网站集必须能够在执行搜索爬网的服务器上打开；因此，如果搜索未获取结果，首先要进行故障排除的事项之一就是检查搜索帐户是否可以从其用于爬网的服务器上打开该网站集。

让我们做一些与帐户管理、日志记录级别、收集日志以及创建基于主机名的网站集相关的练习。

管理帐户密码

在本练习中，我们将了解如何使用 Active Directory 和命令行更改服务器场帐户的帐户密码。

使用 Active Directory 用户和计算机 GUI

使用设置用户帐户或另一个域管理员帐户登录到您的域控制器。

1.  右键单击域，然后通过单击“查找”并输入服务器场帐户的名称来找到该帐户，如下面的屏幕截图所示。

![A449972_1_En_3_Figa_HTML.jpg](img/A449972_1_En_3_Figa_HTML.jpg)

2.  输入服务器场帐户的名称后，单击“立即查找”，然后右键单击该帐户。请务必小心，单击“重置密码…”，如下面的屏幕截图所示。



![A449972_1_En_3_Figb_HTML.jpg](img/A449972_1_En_3_Figb_HTML.jpg)

3.  两次输入密码并单击“确定”后，一切应照常运行，除非有人在 SharePoint 外部手动输入了密码。例如，如果有人手动在 IIS 或服务控制台中输入了服务器场帐户密码，则可能出现挂起、服务停止、应用程序池停止运行等情况，这可能会是糟糕的一天。不过别担心，太阳明天照常升起的可能性还是很大的。

完成密码更改后，你可以通过以其他用户身份打开记事本并使用该密码来验证更改是否生效。由于你在管理中心服务器上，可以直接打开 ULS 查看器查看日志记录是否正常。如果关闭并重新打开管理中心时失败，则说明有人修改了 IIS。如果发生这种情况，你可以运行 `psconfig –cmd secureresources` 或 `Initialize-SPResourceSecurity`。

使用命令行

![A449972_1_En_3_Figc_HTML.jpg](img/A449972_1_En_3_Figc_HTML.jpg)

1.  在 Web 前端或应用程序服务器上，使用安装帐户登录并以管理员身份打开命令提示符。不要尝试使用服务器场帐户登录执行此操作，因为你绝不应使用服务器场帐户登录。
2.  键入以下命令以更改服务器场帐户的密码，然后按 Enter：`Net user 2013farm MyP@ssword0 /domain`，如下方屏幕截图所示。

命令成功完成后，你可以通过以其他用户身份打开记事本并使用新密码 `MyP@ssword0` 进行测试。

管理帐户密码的练习表明，我们可以随时更改服务器场密码。可能导致应用程序池关闭和服务器场锁定的一个原因是，在服务器场帐户的登录窗口中手动输入了错误的密码。如果遇到这种情况，可以确定你将需要修改日志记录级别。

日志记录级别

在本练习中，我们将查看服务器场中的日志记录级别，将其设置为默认值并再次查看，然后将其提升为 VerboseEx 并验证是否已提升；最后，再将其重置回默认级别。

1.  以管理员身份打开 SharePoint 命令行管理程序。
2.  键入 `Get-SPLogLevel` 并按 Enter。
3.  键入 `Clear-SPLogLevel` 并按 Enter。
4.  注意跟踪严重性设置为 Medium。
5.  键入 `Set-SPLogLevel –TraceSeverity VerboseEx` 并按 Enter。
6.  步骤 5 完成后，运行 `Get-SPLogLevel`，注意跟踪严重性现在变为 VerboseEx。
7.  键入 `Clear-SPLogLevel` 并按 Enter。完成后，通过运行 `Get-SPLogLevel` 验证日志记录级别是否再次设置为 Medium。

关于日志记录级别的练习展示了如何使用 PowerShell 验证日志记录级别，但未涉及 GUI。这是因为在 GUI 中无法将跟踪严重性设置为高于 Verbose 的级别，如图 3-14 所示。

![A449972_1_En_3_Fig14_HTML.jpg](img/A449972_1_En_3_Fig14_HTML.jpg)

图 3-14.

无法通过 GUI 设置 VerboseEx

VerboseEx 是你能从 SharePoint 统一日志系统中收集到的信息量最大的级别。事实上，如果你知道所遇到错误的步骤，应首先使用 `New-SPLogFile`（另一个无法通过 GUI 执行的操作）和 `New-SPUsageLogFile` 创建新的日志文件，然后在重现错误之前将日志记录级别提升至 VerboseEx。错误重现后，等待约 15 到 30 秒，然后将日志记录级别清除回默认值。

了解如何提升整个服务器场的日志记录级别非常有帮助。使用 ULSViewer 查看错误之前的事件有助于故障排除，而能够根据一天中的时间合并服务器场中所有服务器的事件则更为有用。你甚至可以根据关联 ID 和一天中的时间从所有服务器收集日志。在下一个练习中，我们将了解如何使用 PowerShell 实现这一点。

Merge-Splogfile

在本练习中，我们将让 SharePoint 提供一个关联 ID，以便在收集日志的练习中使用。当我们从所有服务器收集日志时，由于本练习中使用的服务器场拓扑结构以及我们生成关联 ID 的方式，很可能只会看到一台服务器。在现实世界中，如果你支持、管理或使用 SharePoint 进行开发，你遇到的合并日志中很可能会看到多台机器。

1.  打开 Internet Explorer 并输入 SharePoint 站点的 URL。
2.  将 URL 中的页面名称从“default.aspx”更改为“troubleshootingSharePoint.aspx”，然后按 Enter。
3.  如果你的站点配置了“页面未找到”aspx 页面，SharePoint 会将你重定向到该页面。
4.  打开网站设置，在“用户和权限”部分下单击“网站权限”。如果你使用的是 SharePoint 2013，当前页面的 URL 应以 `_layouts/15/user.aspx` 结尾；如果使用 SharePoint 2010，则以 `_layouts/user.aspx` 结尾；如果使用 SharePoint 2016，则以 `_layouts/16/user.aspx` 结尾。
5.  将页面名称从 `user.aspx` 更改为 `users.aspx` 并按 Enter。这次你不会被重定向到“页面未找到”错误屏幕，而是会收到一个关联 ID，类似于下方屏幕截图所示。

![A449972_1_En_3_Figd_HTML.jpg](img/A449972_1_En_3_Figd_HTML.jpg)

6.  以管理员身份打开 SharePoint 命令行管理程序。
7.  键入 `Merge-SPLogFile`，后跟 `–Correlation` 参数和步骤 5 中错误找到的 GUID，再后跟 `–Path` 参数和系统上可保存文件的路径，类似于下方屏幕截图所示。

![A449972_1_En_3_Fige_HTML.jpg](img/A449972_1_En_3_Fige_HTML.jpg)

输入类似 `Merge-SPLogFile -Correlation 2eacef9d-110b-807b-4ebf-3d40be1bfe57 -path D:\troubleshooting\err-file.txt` 的命令并按 Enter 后，SharePoint 会提示它正在合并诊断日志，这可能需要一些时间。完成后，我们所做的就是针对特定的关联 ID，合并了服务器场中所有服务器的所有日志。由于错误发生在一台服务器上，因此结果中只返回了一台服务器。例如，如果你查看图 3-15，可以看到返回的唯一服务器是 2013APPW2K12，对于视力表般的显示深感抱歉，希望你是在开发服务器场或家庭实验室服务器场中进行操作。

![A449972_1_En_3_Fig15_HTML.jpg](img/A449972_1_En_3_Fig15_HTML.jpg)

图 3-15.

意外事件

如果你注意到这个合并日志文件中大约往下五行，有一个意外事件。它的级别是“意外”。如果我们查找意外事件，然后查看意外事件发生之前在服务器场中发生了什么，通常可以找到可能解决问题或为我们提供很好的搜索关键词的信息。在这种情况下，我们看到系统找不到名为 `users.aspx` 的文件，因为它不存在，如图 3-16 所示。日志显示“文件 '/_layouts/15/users.aspx' 不存在。”

![A449972_1_En_3_Fig16_HTML.jpg](img/A449972_1_En_3_Fig16_HTML.jpg)

图 3-16.

第 4 行应用程序错误



我们能够精准定位到在特定服务器上创建的错误，这固然很好；但如果我们不知道所有这些信息，只知道一个日期和时间范围，又该怎么办呢？在这种情况下，我们可以运行如图 3-17 所示的命令。

![A449972_1_En_3_Fig17_HTML.jpg](img/A449972_1_En_3_Fig17_HTML.jpg)

图 3-17.

这段时间发生了什么？

在输入开始时间和结束时间时，格式始终是“日期 时间”，而不是“时间 日期”。我不知道为什么 PowerShell 团队要这样设计，因为“时间 日期”更容易记忆。总之，请记住格式是“事故发生的日期和时间”。语法如下：

```
Merge-SPLogFile –Path  -StartTime "mm/dd/yyyy hh:mm" –EndTime "mm/dd/yyyy hh:mm"
```

小时和分钟基于 24 小时制。因此，午夜是 00:00，中午是 12:00。

如果你想根据一天中的时间和关联 ID 来收集日志，只需添加 `–Correlation` 参数即可。

## HNSC 或 HHSC

主机命名的网站集是通过 PowerShell 创建的。如果你愿意，可以使用 GUI 创建将托管主机命名网站集的 Web 应用程序，也可以使用 PowerShell 创建。由于我相当确定你已经知道如何通过 GUI 创建 Web 应用程序，并且为了子孙后代、爬树探险和环境着想，我选择节省纸张，解释如何使用 PowerShell 创建 Web 应用程序。

在开始练习之前，我们需要根据表 3-2 规划一些变量。

表 3-2.

主机标头网站集变量

| 变量名 | 变量值 | 变量用途 |
| --- | --- | --- |
| `$applicationPool` | `"HNSC01ApplicationPool"` | 应用程序池的名称 |
| `$ServiceAcct` | `"Contoso\2013WebContent"` | 运行应用程序池的服务帐户 |
| `$WebApp` | `"SharePoint - 10001 - HNSC"` | IIS 中 Web 应用程序的名称 |
| `$webAppURL` | `"` [`http://hnsc.Contoso.com`](http://hnsc.contoso.com) `"` | Web 应用程序的 URL |
| `$contentDB` | `"2013_WSS_Content_HNSC01"` | 从未使用的顶级网站的内容数据库 |
| `$primarySiteCollectionOwnerAcct` | `"Contoso\SamarT"` | 顶级网站主网站集管理员的名称 |
| `$PrimarySCOwnerEmail` | `"samar.tomar@Contoso.com"` | 主网站集管理员的电子邮件 |
| `$webApp0URL` | `"` [`http://hnsc.Contoso.com:10001`](http://hnsc.contoso.com:10001) `"` | 新网站 cmdlet 的 Web 应用程序完整 URL |
| `$` `HNSC3DB` | `"2013_WSS_Content_GetintoContoso"` | 第一个 HHSC 的内容数据库名称 |
| `$primarySiteCollectionOwnerAcct` | `"Contoso\StacyS"` | 此 HHSC 的主网站集管理员名称 |
| `$PrimarySCOwnerEmail` | `"stacy.simpkins@Contoso.com"` | HHSC 主网站集管理员的电子邮件 |
| `$HNSC3Name` | `"Get Into contoso Test Site"` | 新网站集的名称 |
| `$HNSC3URL` | `"` [`http://GetInto.Contoso.com`](http://getinto.contoso.com) `"` | 新网站集的 URL |

主机命名或主机标头网站集

在本章的最后一个练习中，我们将介绍创建主机命名网站集的一种方法。微软在考试中开始称它们为主机标头网站集，但我很难接受这个名称变更，因为我已经叫它们 HNSC 好几年了。

1.  收集变量的值，以便根据需要替换，并对本练习中的代码进行替换。
2.  打开你的 hosts 文件，添加一条记录，将本地主机 127.0.0.1 指向 hnsc.contoso.com，并根据你的环境进行调整。hosts 文件位于 C:\windows\system32\drivers\etc，可以使用记事本修改。
3.  在 hosts 文件中为 127.0.0.1 getinto.contoso.com 添加另一条记录。
4.  以管理员身份打开 SharePoint 管理 Shell。
5.  根据你的环境更新以下变量后，将它们复制并粘贴到管理 Shell 中，如下面的屏幕截图所示。

![A449972_1_En_3_Figf_HTML.jpg](img/A449972_1_En_3_Figf_HTML.jpg)

```
    $applicationPool = "HNSC01ApplicationPool"
    $ServiceAcct = "Contoso\2013WebContent"
    $WebApp = "SharePoint - 10001 - HNSC"
    $webAppURL = "https://hnsc.Contoso.com"
    $contentDB = "2013_WSS_Content_HNSC01"
    ```

6.  如果你使用的是 SharePoint 2010，请复制这一行代码。如果你使用的是 SharePoint 2013 或 2016，请跳到步骤 7。复制后，按几次 Enter 键以确保它开始执行其魔法。

```
    #2010
    New-SPWebApplication -ApplicationPool $applicationPool -ApplicationPoolAccount $serviceAcct -Name $WebApp -URL $webAppURL -Port 10001 -databaseName $contentDB
    ```

7.  如果你使用的是 SharePoint 2013，请复制这一行代码，并按几次 Enter 键。



```
    #2013
    New-SPWebApplication -ApplicationPool $applicationPool -ApplicationPoolAccount $serviceAcct -Name $WebApp -URL $webAppURL -Port 10001 –AuthenticationProvider (New-SPAuthenticationProvider) -databaseName $contentDB
    ```

注意 我们将 Web 应用程序运行在 10001 端口上，只是为了说明顶级站点未被使用。如果服务器上有合适的证书，我们本可以使用 443 端口和 `-securesocketslayer` 参数。创建 Web 应用程序后，我们需要创建顶级站点，但在此之前，必须先设置 IIS 中的一些绑定。

8.  导航到 IIS 管理器（inetmgr.exe），通过打开站点并修改高端口的绑定，在端口 80 上设置一个绑定，再为第一个 HHSC 设置另一个绑定，从而在新 Web 应用程序上创建几个新绑定，如下面的屏幕截图所示。

![A449972_1_En_3_Figg_HTML.jpg](img/A449972_1_En_3_Figg_HTML.jpg)

9.  将以下代码行根据你的环境要求修改后，粘贴到管理 shell 中，然后按几次 Enter 键。

```
    $primarySiteCollectionOwnerAcct = "Contoso\SamarT"
    $PrimarySCOwnerEmail = "samar.tomar@Contoso.com"
    $webApp0URL = "http://hnsc.Contoso.com:10001"
    New-SPSITE -URL $webApp0URL -owneralias $primarySiteCollectionOwnerAcct -owneremail $PrimarySCOwnerEmail -Template STS#1
    ```

站点创建完成后，如下面的屏幕截图所示，继续执行步骤 10。

![A449972_1_En_3_Figh_HTML.jpg](img/A449972_1_En_3_Figh_HTML.jpg)

10. 根据你的环境更新代码后，将以下代码行粘贴到管理 shell 中，然后按几次 Enter 键。

```
    $HNSC3DB = "2013_WSS_Content_GetintoContoso"
    $webApp0URL = "http://hnsc.Contoso.com:10001"
    New-SPContentDatabase $HNSC3DB –WebApplication $webApp0URL
    ```

数据库创建完成后，如下面的屏幕截图所示，你可以继续执行步骤 11。

![A449972_1_En_3_Figi_HTML.jpg](img/A449972_1_En_3_Figi_HTML.jpg)

11. 根据你的环境更新代码后，将以下代码行粘贴到管理 shell 中，然后按几次 Enter 键。

```
    $primarySiteCollectionOwnerAcct = "Contoso\StacyS"
    $PrimarySCOwnerEmail = "stacy.simpkins@Contoso.com"
    $HNSC3Name = "Get Into Contoso Test Site"
    $HNSC3URL = "http://GetInto.Contoso.com"
    $HNSC3DB = "2013_WSS_Content_GetintoContoso"
    $webApp0URL = "http://hnsc.Contoso.com:10001"
    New-SPSite -url $HNSC3URL -Name $HNSC3Name -hostheaderwebapplication $WebApp0URL -ownerAlias $PrimarySiteCollectionOwnerAcct -owneremail $PrimarySCOwnerEmail -contentDatabase $HNSC3DB -Template STS#0 讨论脚本的各个部分
    ```

不要对“指定的端口……”警告感到惊慌，这只是 SharePoint 在提醒你：需要在 IIS 中创建绑定，并确保通过 DNS 或本地 hosts 条目（或两者兼有）实现解析，如图 3-18 所示。

![A449972_1_En_3_Fig18_HTML.jpg](img/A449972_1_En_3_Fig18_HTML.jpg)

图 3-18.

第一个主机命名的网站集已创建

使用以 StacyS（或你的等效账户）身份运行的浏览器会话导航到你的新站点，并在提示时输入凭据。系统提示输入凭据的原因是该站点不在服务器的受信任站点列表中，和/或服务器可能未设置 `DisableLoopbackCheck`。你可以通过导航到 `HKLM\SYSTEM\CurrentControlSet\Control\Lsa` 来检查 `DisableLoopbackCheck` dword 是否存在且其值是否为 1，如图 3-19 所示。

![A449972_1_En_3_Fig19_HTML.jpg](img/A449972_1_En_3_Fig19_HTML.jpg)

图 3-19.

DisableLoopbackCheck 已禁用

如果你将 `getinto.contoso.com` 站点添加到服务器浏览器安全设置中的本地 Intranet 站点，那么在服务器上访问该站点时将不会提示输入凭据（假设 `DisableLoopbackCheck` 已设置为 1）。

## 后续步骤

好了，本章我们确实涵盖了很多内容：分布式缓存、用户配置文件服务和同步、向 SharePoint 应用累积更新、发布基础架构和最小下载策略、更改场密码、各种日志以及更改 ULS 日志记录级别，以及基于路径与基于主机头或主机命名的网站集。

我们唯一没有涉及的是 Desired State Configuration（DSC）。DSC 对作者来说仍然太新，因此，很遗憾，我没有足够的专业知识来详细讨论它。它确实需要 PowerShell 4.0。正如 Rackspace 的 SharePoint 技术负责人之一 Mark Watts 最近宣称的那样：“DSC 无疑是脚本化 SharePoint 构建的未来发展方向。”我完全同意他的观点。

在下一章中，我们将重新审视 IIS 映射，并讨论文件系统以及站点解析的故障排除问题。



