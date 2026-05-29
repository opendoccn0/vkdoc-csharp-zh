# 8. 服务应用程序故障排除

要排查某个问题，你必须了解其工作原理。以赛车机械师为例：她需要了解发动机的各个部件是如何组装在一起的，以及是什么让它正常运转，才能排查出它为何无法按预期工作。而且，赛车机械师确实会说“按预期”。了解各个部件如何组合在一起，正是我们在前七章中涵盖了大量信息的原因，目的并非要把你培养成一名女赛车机械师，而是让你更好地熟悉 SharePoint 的基础架构。在这些章节中，我们了解了 SharePoint 对 Windows 服务器的文件系统、IIS 和注册表所做的更改。我们讨论了后端 SQL 服务器。我还详细介绍了搜索以及如何修改搜索拓扑。

在本章中，我们将讨论你在使用服务应用程序时可能遇到的一些问题。提前提醒一下，有时我们可能会像你担任 SharePoint 支持角色时可能遇到的情况一样，在不同主题之间大幅跳跃。会有一些剧烈的“飞虫撞挡风玻璃”式的停顿，随后紧接着是完全不同的服务应用程序。我们会稍微讨论一下各种服务的配置，但远没有前几章那么多，因为我们假设你已经使用 AutoSPInstaller、PowerShell 或 GUI 配置了服务应用程序。在某些情况下，我会提到一些非开箱即用（OOTB）但需要配置的内容。

例如，当涉及到让 Excel Services 呈现电子表格时，你可能会遇到类似于“无法打开工作簿”的消息，如图 8-1 所示。

![A449972_1_En_8_Fig1_HTML.jpg](img/A449972_1_En_8_Fig1_HTML.jpg)

图 8-1.

无法打开工作簿。

或者，你可能会收到一条消息，内容为“无法处理请求，请与管理员联系”。在这两种情况下，你都应注意托管你正在处理并尝试在浏览器中使用 Excel Services 打开的文件的 Web 应用程序。要获取 Web 应用程序，你可以运行 `get-SPWebApplication`，然后找到 URL 中与你文档所在位置 URL 相对应的部分。一旦你获得了这个 Web 应用程序，你需要将其实例化到一个变量中，然后可以对该变量调用 `GrantAccessToProcessIdentity` 方法，该方法用于 Excel Services 用来连接到 IIS 内终结点的标识。你已经从本书前面部分知道如何确定这一点：在 IIS 中找到应用程序池，然后查看应用程序，类似于图 8-2。

![A449972_1_En_8_Fig2_HTML.jpg](img/A449972_1_En_8_Fig2_HTML.jpg)

图 8-2.

应用程序池内的终结点

我们可以在图 8-2 中看到，在 `CONTOSO\2013svcapps` 下运行的名为 `df8a3a42fa0648eeb26a5caf4ed4931b` 的应用程序池，具有 Excel Services 应用程序的终结点，其路径为 `D:\Program Files\Microsoft Office Servers\15.0\WebServices\ExcelCalculationServer`。这是图 8-2 中视力表上的第四行。图 8-3 显示了 IIS 中名为 `df8a3a42fa0648eeb26a5caf4ed4931b` 的应用程序池所使用的标识。

![A449972_1_En_8_Fig3_HTML.jpg](img/A449972_1_En_8_Fig3_HTML.jpg)

图 8-3.

名为 `df8a3a42fa0648eeb26a5caf4ed4931b` 的应用程序池

另一种找到 `GrantAccessToProcessIdentity` 方法所需标识的方法是，打开管理中心，查看“配置服务帐户”，然后查看 Excel Services 应用程序，如图 8-4 所示。

![A449972_1_En_8_Fig4_HTML.jpg](img/A449972_1_En_8_Fig4_HTML.jpg)

图 8-4.

Excel Services 正在使用 `Contoso\2013svcapps`

另一个需要考虑的因素是，这些文件是否位于以 `https` 开头的 URL 站点内。如果是，则需要为 HTTPS 添加一个受信任的文件位置。默认情况下，会存在一个 HTTP 的受信任文件位置，但需要手动添加 HTTPS 的。你可以从 Excel Services 应用程序中执行此操作。在添加之前，请通过点击“用户定义函数程序集”来检查是否已注册任何用户定义函数程序集。如果存在程序集，则在为 HTTPS 创建受信任文件位置时，请记得勾选“允许用户定义函数程序集”复选框。

为 HTTPS 添加受信任文件位置后，即可运行以下 PowerShell 命令：

```
$webApp = Get-SPWebApplication http://portal.contoso.com
$webApp.GrantAccessToProcessIdentity("CONTOSO\2013svcapps")
```

现在，你应该能够打开那些 Excel 工作簿了。如果你有一个 Office Web Apps 场，并且希望使用配置了外部数据连接的 Excel 工作簿，则需要更改 OWA，使其不尝试查看 Excel 工作簿，而是改用 Excel Services。这是因为 Office Web Apps 不支持带有数据连接的 Excel 工作簿，而 Excel Services 则可以很好地支持这些带有外部数据连接的工作簿。为此，你需要禁止 Office Web Apps 查看 `.xls` 和 `.xlsx` 工作簿。

```
New-SPWOPISuppressionSetting -extension xlsx -action view
New-SPWOPISuppressionSetting -extension xls -action view
```

说到 Office Web Apps，如果你遇到 Office Web Apps 的问题，可能是由于场无法解析到 SharePoint 服务器，或者反之，SharePoint 服务器无法解析到 OWA 场。导致此问题的原因包括：端口被关闭、Office Web Apps 服务器在 Office Web Apps 场仍与 SharePoint 连接时打了补丁，或者 Office Web Apps 使用的证书已过期，或者证书已续订，但其使用者备用名称 (SAN) 未包含 OWA 服务器的计算机 FQDN 以及 OWA 场的名称。换句话说，用于保护 Office Online 服务器通信安全的证书的使用者备用名称仅包含运行 OWA 场的主机名称，或仅包含 OWA 场的名称（例如 `owa.contoso.com`），而未包含场中一个或多个主机的名称。

Office Online Server 或 Office Web Apps 服务器需要端口 80 用于 HTTP 流量，端口 443 用于 HTTPS 流量，如果 Office Web Apps 场中有多个主机，则还需要端口 809。可以使用 `telnet`、`ping` 以及尝试解析 SharePoint 站点之一来测试从 Office Web Apps 场到 SharePoint 的连接。同样，也可以使用 `telnet` 和 `ping` 从 SharePoint 测试到 Office Web Apps 场的连接。在测试与 Office Web Apps 场的连接时，只需获取场地址（例如 `https://owa.contoso.com`），并在该 URL 后附加 `/hosting/discovery`，形成 `https://owa.contoso.com/hosting/discovery`。这应该会打开一个 XML 文件，其中显示与 Office Web Apps 的各种连接。

在向 Office Web Apps 场应用补丁时，最好先从 SharePoint 中移除 WOPI 绑定，然后移除 Office Web Apps 场，接着为服务器打补丁，再创建 Office Web Apps 场，最后重新创建绑定。这就是为什么如果你的 Office Web Apps 场（或在 2016 新时代中称为 Office Online Server 场）中有两个主机，可以避免最终用户经历停机时间。如果尚未发生这种情况，但你的 Office Web Apps 场已宕机，则应运行：

```
Remove-SPWopiBinding -All:$true
```

这将从 SharePoint 中移除与 Windows 开放平台接口 (WOPI) 场的连接。接下来，你可以登录到 Office Web Apps 场，如果场中只有一台计算机，则运行：

```
Remove-OfficeWebAppsMachine
```

如果你有多台计算机，则需要在所有计算机上运行 `Remove-OfficeWebAppsMachine`，然后确保证书的使用者备用名称包含 OWA 场的名称（例如 `owa.contoso.com`）以及将成为场一部分的任何主机的名称（例如 `Server1.contoso.com`），之后继续运行：

```
New-OfficeWebAppsFarm –InternalURL https://owa.contoso.com -ExternalUrl https://owa.contoso.com -EditingEnabled -CertificateName owa
```

此命令将在主服务器上创建一个新的 Office Web Apps 场。如果有更多服务器要加入该场，则需要运行：

```
New-OfficeWebAppsMachine -MachineToJoin server1.contoso.com
```

其中 `server1.contoso.com` 是 Web Apps 场中的第一台服务器，并且此命令在 `server2.contoso.com` 上运行。`Server2.contoso.com` 上应已安装了友好名称为“owa”的证书。

简而言之，如果你有一个单服务器的 OWA 场，并且它在绑定到 SharePoint 或作为 Office Web Apps 场的一部分时意外打了补丁，则需要修复该主机。在这种情况下，最干净的方法是重新创建 Office Web Apps 场。从 SharePoint 中移除 WOPI 绑定（`Remove-SPWopiBinding`），然后通过运行 `Remove-OfficeWebAppsMachine` 移除 Office Web Apps 场。如果在运行 `Remove-OfficeWebAppsMachine` 时遇到问题，并且你处于包含多个 Web Apps 主机的 Office Web Apps 场中，请转到另一个主机并运行 `Repair-OfficeWebAppsFarm`。`Repair-OfficeWebAppsFarm` 会从 Web Apps 场中移除任何标记为不健康的服务器；因此，除非你本意如此，否则请小心选择运行此命令的位置。

当 SharePoint 无法连接到 SQL，或者有时当某处的配置发生更改时，你会看到漂亮的“/ 应用程序中的服务器错误”屏幕。此屏幕有时被称为 YSOD，即“黄屏死机”。此屏幕的示例如图 8-5 所示。

![A449972_1_En_8_Fig5_HTML.jpg](img/A449972_1_En_8_Fig5_HTML.jpg)

图 8-5. 黄屏死机

黄屏死机会提示你如何查看更多信息。它建议将自定义错误从其默认的“On”更改为“RemoteOnly”。你可以通过打开 IIS 管理器并导航到管理中心 的 `web.config` 来轻松完成此操作。在处理 `web.config` 时，请务必制作备份副本。备份后，你可以使用记事本打开 `web.config`，搜索 `customErrors`，然后将模式更改为 `RemoteOnly`，如下所示：

现在，你已经更新了 `web.config` 以显示更多信息，你将看到类似于图 8-6 的内容。

![A449972_1_En_8_Fig6_HTML.jpg](img/A449972_1_En_8_Fig6_HTML.jpg)

图 8-6. 未加入场，或无法连接到 SQL

屏幕试图告诉你发生了什么，但在你排除与 SQL 服务器的连接问题并确认 SQL 服务器实例在线之前，不能完全按字面意思理解。如果你连接到 SQL 并看到类似下图（见图 8-7）的内容，则可能无需在 SQL 和 SharePoint 之间进行 telnet 或 ping 测试。

![A449972_1_En_8_Fig7_HTML.jpg](img/A449972_1_En_8_Fig7_HTML.jpg)

图 8-7. SQL 服务已启动？

只需启动 SQL 实例和 SQL 代理，然后刷新你的管理中心或 SharePoint 站点。当 SQL 未设置为断电后自动重启等情况时，就会发生这种情况。如果你遇到黄屏死机（YSOD），应立即检查 SQL 实例是否在线。如果确定实例在线，接下来需要在 SharePoint 和 SQL 之间通过端口 1433 或 SQL 正在监听的任何端口进行 telnet 测试。Ping 也应该成功。如果这两项都正常，请咨询你的 DBA，或者如果你有必要的权限，可以运行 `sp_who` 存储过程并提供输出，因为服务器可能已脱离服务器场。如果出于某种愚蠢的原因，在此 SharePoint 场中使用了 VMware 快照或 Hyper-V 快照，那么遇到 YSOD 时，你可能需要重建，前提是你知道尚未将虚拟机从服务器场中断开。

如果你在页面加载时遇到问题，或者希望获取更多关于错误的日志信息，可以启用失败请求跟踪，并将运行时错误调试设置为“关闭”而非“仅远程”。这样，你可以从自己的计算机或未参与处理页面请求的服务器上运行请求，以便更清晰、更明确地了解导致问题的原因。在后续章节中，我们将使用 ProcMon 来跟踪可能影响性能（或性能不足）的文件系统级别问题。

要启用运行时错误调试，请先为存在问题的站点所在的 Web 应用程序备份 `web.config` 文件，然后在 `web.config` 中将 `CustomErrors mode` 设置为 `“Off”`。默认值为 `CustomErrors=“On”`，因此请确保将其关闭。然后在 `web.config` 中搜索 `“compilation”`，找到 `<compilation batch=“false” debug=“false”>` 这一行，并将 debug 设置为 true，使其变为 `<compilation batch=“false” debug=“true”>`。现在重新加载页面，你将获得可能有助于更好地识别当前问题的结果。

以下是文件系统中 `web.config` 所在的各种位置。

*   `\\Inetpub\wwwroot\wss\VirtualDirectories\ 端口号` 或站点名称。定义 SharePoint 内容 Web 应用程序配置设置的 `web.config` 文件。

*   `\\Inetpub\wwwroot\wss\VirtualDirectories\ 管理中心端口号`。定义 SharePoint 管理中心应用程序配置设置的 `web.config` 文件。

*   `%ProgramFiles%\Common Files\Microsoft Shared\web server extensions\15\CONFIG`。`web.config` 文件和其他 .config 文件共同定义了扩展其他 Web 应用程序的配置设置。

*   `%ProgramFiles%\Common Files\Microsoft Shared\web server extensions\15\ISAPI`。定义 `/_vti_bin` 虚拟目录配置设置的 `web.config` 文件。

*   `%ProgramFiles%\Common Files\Microsoft Shared\web server extensions\15\TEMPLATE\LAYOUTS`。定义 `/_layouts` 虚拟目录配置设置的 `web.config` 文件。

通常，你只需要修改实际站点本身的 `web.config`，但在某些情况下，其他位置也可能有所帮助。在编辑实际的 `web.config` 之前，请务必先复制一份 web config，然后将副本重命名为 `web.config.bak`。

失败请求跟踪在 IIS 内部启用，然后将有关失败请求的信息存储在 `%SystemDrive%\inetpub\logs\FailedReqLogFiles` 目录下的日志中。要启用失败请求跟踪，你需要指定要跟踪的内容类型。例如，如果你知道要跟踪的页面名称，可以只指定该页面的名称，或者你也可以将失败请求跟踪设置为跟踪所有内容。如果不确定，只需将其设置为跟踪所有内容，如图 8-8 所示。

![A449972_1_En_8_Fig8_HTML.jpg](img/A449972_1_En_8_Fig8_HTML.jpg)

图 8-8. 针对所有内容的失败请求跟踪

单击“下一步”后，你需要知道要跟踪的事件 ID。如果你遇到访问被拒绝的情况，你可能希望跟踪事件 401，或者你可能想要跟踪 400-499。这取决于你。你还可以根据所用时间和事件严重性进行跟踪。图 8-9 演示了设置位置，并且你必须在站点级别启用跟踪之前设置跟踪条件。

![A449972_1_En_8_Fig9_HTML.jpg](img/A449972_1_En_8_Fig9_HTML.jpg)

图 8-9. 针对事件 ID 401 的状态代码跟踪

在进入选择跟踪提供程序的屏幕时，除非你确定不关心其中一个或多个，否则请保持全部选中，然后单击“完成”。在你选择了服务器节点、单击了“失败请求跟踪”、单击了“添加…”并完成了我们刚刚讨论的步骤后，你可以转到“站点”下的站点级别，并启用失败请求跟踪。图 8-10 显示了在站点级别启用失败请求跟踪的复选框。你还可以在站点级别添加更多详细信息和规则。

![A449972_1_En_8_Fig10_HTML.jpg](img/A449972_1_En_8_Fig10_HTML.jpg)

图 8-10. 站点级别的失败请求跟踪
```

在启用运行时错误调试和失败请求跟踪后，你应该重现生成错误的步骤，然后利用这些信息查看 ULS 日志，并可能进行互联网查询，以期帮助你解决任何问题。

如果你遇到的问题是由于计时器作业未运行，则应检查所有七个隐藏服务实例是否已启动，以防作业依赖于某个隐藏服务。你可以使用以下 PowerShell 来检查它们：

```
(get-spfarm).Servers[""].ServiceInstances | where {$_.hidden -eq "true"} | ft typename, status
```

例如，

```
(get-spfarm).Servers["2013appw2k12"].ServiceInstances | where {$_.hidden -eq "true"} | ft typename, status
```

如果其中任何一个被禁用且未在线，你将需要对其进行预配。只需将已禁用的服务实例实例化为一个变量，然后调用 `provision` 方法即可。在确认所有七个隐藏服务实例都处于在线状态后，你可以使用 Stephen Swinney 编写的这个 PowerShell 脚本来查找可能导致问题的任何失败的计时器作业。

```
##查找失败的计时器作业历史记录条目
$Timers = Get-SPTimerJob | where { $_.HistoryEntries.Status -eq "Failed" }
ForEach ($Timer in $Timers)
{
Write-Host $Timer 正在处理 -foregroundcolor Blue
$Output += $Timer.HistoryEntries | select -first 10000 -Property JobDefinitionTitle, JobDefinitionId, Status,StartTime,EndTime,ErrorMessage, WebApplicationName, WebApplicationId, ServiceId, ServerId
}
$Output | Out-Gridview
```

这个脚本的酷炫之处在于它输出到一个网格视图，你可以在其中进一步筛选和排序。

一旦你获得了作业定义 ID（`JobDefinitionID`），你可以使用接下来的这段 PowerShell 来查找计时器作业最近十次运行的情况，因为该作业可能已在服务器场中的其他服务器上成功运行。你也可以将数字 10 改为更大的数字来查找更多记录——比如 20 或 200。这由你决定。如果你愿意，可以使用 `out-file <文件路径>` 将输出通过管道传输到文件中。

```
Get-SPTimerJob -Identity "80074ddf-ef54-46d3-a186-feaec4e4d2f4").HistoryEntries | select -first 10
```

如果你想将其格式化为可以输出到网格视图的格式，可以包含更多项目，然后通过管道将其传输到表格中：

```
Get-SPTimerJob -Identity "80074ddf-ef54-46d3-a186-feaec4e4d2f4").HistoryEntries | select -first 200 | Format-Table -Property Status,StartTime,EndTime,ErrorMessage –AutoSize
```

然后，你可以使用 `out-gridview` 将其输出到网格视图：

```
Get-SPTimerJob -Identity "80074ddf-ef54-46d3-a186-feaec4e4d2f4").HistoryEntries | select -first 200 | Format-Table -Property Status,StartTime,EndTime,ErrorMessage –AutoSize | Out-GridView
```

SharePoint 中有大量的计时器作业，它们试图控制 SharePoint；因此，如果你的服务器场出现问题，请确保不是由于某个失败的计时器作业导致的。如果你只关心最近失败的任务，而不想查找最近 10,000 个带有失败消息的作业，可以运行以下命令：

```
Get-SPTimerJob | where { $_.HistoryEntries.Status -eq "Failed" } | Format-List displayname, ID, LastRuntime
```

PowerShell 将输出已失败的计时器作业。然后，你可以选取其中一个 ID 并运行以下命令：

```
(Get-SPTimerJob -Identity ).historyentries | ? {$_.status -eq "failed"} | select -first 1000
```

例如：

```
(Get-SPTimerJob -Identity 71d95ef9-7af9-41e9-9667-a3ff3b7d4e6b).historyentries | ? {$_.status -eq "failed"} | select -first 1000
```

结果会告诉你哪些作业失败、失败的时间以及收到的错误消息。这些信息在图形用户界面中需要多次点击才能获取。虽然你可以通过“管理中心” ➤ “监控” ➤ “计时器作业” ➤ “检查作业状态” ➤ “作业历史记录” ➤ “视图：失败的作业”来查看作业失败时的所有信息，但你无法从管理中心获取错误消息。图 8-11 展示了一个错误消息的示例。

![A449972_1_En_8_Fig11_HTML.jpg](img/A449972_1_En_8_Fig11_HTML.jpg)

图 8-11. 管理中心无法获取的错误消息

在这种情况下，问题是由于默认内容访问帐户对托管元数据存储没有读取权限导致的。当你拥有错误消息“运行 `Microsoft.CustomDictionaryDeployment` 失败”用于 Bing 查询时，找到这个答案会容易得多。图 8-12 显示了对托管元数据服务应用程序权限的更改。

![A449972_1_En_8_Fig12_HTML.jpg](img/A449972_1_En_8_Fig12_HTML.jpg)

图 8-12. 默认内容访问帐户对托管元数据的读取权限

更改权限的方法是：打开“托管服务应用程序”。选择托管元数据的行（不要打开术语库），以显示功能区。然后点击“权限”并添加内容访问帐户。如果你使用 `AutoSPInstaller` 安装 SharePoint，你会看到与图 8-12 类似的帐户，但你可能看不到默认内容访问帐户，并且可能会发现“搜索自定义字典更新”计时器作业每十分钟失败一次。

托管元数据服务可以轻松地从一台服务器场迁移到另一台，只需创建一个新的托管元数据服务应用程序并指定迁移后的数据库名称即可。或者，创建一个托管元数据服务应用程序，然后使用“托管服务应用程序”功能区上的“属性”按钮更改数据库。

有时，托管元数据服务应用程序会显示消息：“托管元数据服务或连接当前不可用。应用程序池或托管元数据 Web 服务可能尚未启动。请联系管理员。” 发生这种情况时，请确保服务器已启用匿名身份验证，并且其标识设置为 `IUSR`，如图 8-13 所示。

![A449972_1_En_8_Fig13_HTML.jpg](img/A449972_1_En_8_Fig13_HTML.jpg)

图 8-13. 服务器级匿名访问已启用，标识为 `IUSR`

然后，在确认服务器已启用匿名身份验证后，请继续确保 IIS 中 Web 应用程序应用程序池所使用的标识帐户对术语库具有读取权限，方法与检查默认内容访问帐户权限相同。最后，确保托管元数据服务实例已预配并在线，并确保数据库服务器没有空间不足的问题。

微软在 TechNet 上有一篇关于计时器作业的相当不错的文章，地址是 [`https://technet.microsoft.com/en-us/library/cc678870.aspx`](https://technet.microsoft.com/en-us/library/cc678870.aspx)，我随后将这些信息整理成了一个非常漂亮的表格，可以在 [`https://anothersharepointblog.com/timer-jobs-in-sharepoint`](https://anothersharepointblog.com/timer-jobs-in-sharepoint) 上找到。

如果你曾经想停止服务器场中的所有计时器，然后再启动它们，以下是需要使用的 PowerShell 命令：

# 执行模式：Stop、Start 或 Restart

```powershell
$executeMode = "Start"
# 用逗号分隔服务器名称
$servers = "Server-WFE,Server-WFE1,Server-WFE2,Server-APP,Server-APP1,Server-APP2"
foreach($s in $servers.Split(','))
{
Try
{
Write-Host "正在获取 " $s " 的计时器服务"
$service = Get-WmiObject -ComputerName $s Win32_Service -Filter "Name='SPTimerv4'"
Write-Host "已获取服务: " $service
if($executeMode.ToLower() -ne "start")
{
# 这是停止或重启操作，因此停止计时器
Write-Host "正在尝试停止 " $s " 上的计时器"
$service.InvokeMethod("StopService",$null)
Write-Host "已停止 " $s " 上的计时器"
}
if($executeMode.ToLower() -ne "stop")
{
# 这是启动或重启操作，因此启动计时器
Write-Host "正在尝试启动 " $s " 上的计时器"
$service.InvokeMethod("StartService",$null)
Write-Host "已启动 " $s " 上的计时器"
}
}
Catch [System.exception]
{
"发生异常"
}
}
```

在排查 SharePoint 中的任何问题时，一个好的做法是先获取一个新的日志文件，然后将日志记录级别提升到 `VerboseEX`，前提是你已经尝试过在未设置 `VerboseEX` 级别的情况下查找数据。以下是用于在特定服务器上获取新日志文件，然后在整个服务器场中提升日志记录级别的 PowerShell 命令。

因此，你可能希望在提升日志记录级别之前，在所有服务器上运行 `New-SPLogFile` 命令。

```powershell
New-SPLogFile
Set-SPLoglevel -traceseverity VerboseEx
```

在完成重现导致错误的步骤后，你可以将日志记录级别重置为 OOB 默认值，并且为了保持日志文件大小较小，你应该在服务器场中的一台服务器上运行以下单行命令：

```powershell
Clear-SPLogLevel
```

在 SharePoint 服务器场中配置出站电子邮件是一个相当直接的过程，而入站电子邮件则稍微复杂一些。要配置出站和入站电子邮件，你需要在 Windows Server 中安装简单邮件传输协议 (SMTP) 功能。你可以使用以下两行 PowerShell 命令来完成此操作：

```powershell
Import-Module ServerManager
Add-WindowsFeature SMTP-Server
```

然后，你可以使用 Windows 服务管理控制台 (`services.msc`) 或运行以下 PowerShell 命令将服务设置为自动并启动：

```powershell
Set-Service SMTPSVC -startuptype "Automatic"
Start-Service smtpsvc
```

入站邮件依赖于 DNS 环境和/或 Exchange 将邮件路由到你的 SharePoint。为了使邮件能够到达你的 SharePoint 服务器，你的域中需要有一个邮件交换器 (MX) 记录，用于将邮件路由到你的 SharePoint 服务器。如果你希望 SharePoint 服务器从 `SharePoint.Contoso.com` 发送邮件，而不是从 `2013Appw2k12.Contoso.com` 发送，则需要将 MX 记录指向一个名为 `SharePoint.Contoso.com` 的 A 记录，该 A 记录指向 `2013Appw2k12` 服务器的主 IP。然后，你需要修改 SMTP 服务，使其拥有一个名为 `SharePoint.Contoso.com` 的域。要修改默认域，只需右键单击它，并将其从 `Servername.contoso.com` 重命名为 MX 记录指向流量的 A 记录的名称。

安装并启动 SMTP 功能后，您需要打开它并捕获有关电子邮件的活动。为此，只需打开 Internet 信息服务(IIS) 6.0 管理器(`inetmgr6`)，向下导航直到看到 SMTP 虚拟服务器，右键单击并选择“属性”，然后启用日志记录。启用日志记录后，单击“属性”按钮，再单击“高级”选项卡。选择所有扩展日志记录选项，如图 8-14 所示。

![A449972_1_En_8_Fig14_HTML.jpg](img/A449972_1_En_8_Fig14_HTML.jpg)

图 8-14. 日志记录属性

选择所有日志记录属性并应用更改后，单击“访问”选项卡，然后单击“中继限制”按钮。选择“仅以下列表”单选按钮，然后添加以下内容：

*   本地主机 `127.0.0.1`
*   服务器的 IP 地址
*   服务器所属的网络范围（计算机组）
*   不在该网络范围内、充当 Exchange 中心服务器的任何 Exchange 服务器的 IP 地址

接下来，单击“连接”按钮，确保选中“除以下列表之外的所有内容”单选按钮，然后单击“确定”。单击“确定”后，打开 Windows 服务控制台(`services.msc`)，确保在“恢复”选项卡上将简单邮件传输协议设置为重新启动。确保它已启动。最后，通过导航到 `C:\inetpub\mailroot\drop` 打开 Drop 文件夹的安全设置。假设 Drop 文件夹位置未被修改，然后在 Drop 文件夹上，授予 `WSS_WPG` NTFS 读取和执行权限、列出文件夹内容权限和读取权限。并且，授予 `WSS_ADMIN_WPG` NTFS 完全控制权限。您需要对每个处理传入电子邮件的 SharePoint 服务器执行此操作。

现在，返回管理中心，打开“传出电子邮件”设置，输入您所在服务器的名称、SharePoint 场的电子邮件别名（在 Exchange 中是否存在无关紧要）以及一个回复地址，如图 8-15 所示。

![A449972_1_En_8_Fig15_HTML.jpg](img/A449972_1_En_8_Fig15_HTML.jpg)

图 8-15. 传出电子邮件

此时，您可以从 SharePoint 服务器发送邮件。完成后，您可以使用以下 PowerShell 测试电子邮件是否正常工作：

```powershell
Send-MailMessage -To "" -From "Sharepoint@contoso.com" -Subject "Testing Smtp Mail" -Body "Message Body" -SmtpServer ""
```

对于图 8-15 所示的场，此脚本的示例如下：

```powershell
Send-MailMessage -To "zstacemeister@gmail.com" -From "Sharepoint@contoso.com" -Subject "Testing Smtp Mail" -Body "Message Body" -SmtpServer "2013APPW2K12"
```

为了接收邮件，您必须确保 Exchange 有一个连接器。假设 MX 记录的名称为 `SharePoint`，并且您创建了一个名为 `SharePoint.contoso.com` 的 A 记录指向您的 SharePoint 服务器（如果您的服务器名称不是 `SharePoint.Contoso.com`），则可以使用以下 PowerShell。换句话说，如果您选择不重命名服务器上 SMTP 服务中的默认域，则连接器将使用您在下文（例如 `SMTP:2013APPw2k12;1`）中看到 `SMTP:sharepoint.contoso.com;1` 处的服务器名称。

```powershell
New-SendConnector -Name 'SharePoint' -Usage 'Custom' -AddressSpaces 'SMTP:sharepoint.contoso.com;1' -IsScopedConnector $false -DNSRoutingEnabled $true -UseExternalDNSServersEnabled $false -SourceTransportServers 'EXCHANGE'
```

上述 PowerShell 在 Exchange 服务器上运行，通常由 Exchange 管理员执行。如果您不允许 SharePoint 在 Active Directory 中创建通讯组，那么只需几步即可完成传入邮件的配置。只需在服务器上的“服务器上的服务”页面中，为场中安装了 SMTP 功能的服务器启用“Microsoft SharePoint Foundation 传入电子邮件服务”。未运行 SMTP 的服务器无需启用“Microsoft SharePoint Foundation 传入电子邮件服务”。启动传入邮件服务实例后，导航到“传入电子邮件设置”，选择“是”以允许网站接收电子邮件，单击“高级设置”模式，然后输入您的 Drop 文件夹位置。

为了使用允许 SharePoint 创建通讯组的高级方法，您需要确保运行计时器服务的帐户对 Active Directory 中的某个 OU 具有读写权限，并且需要在传入电子邮件设置中指定此 OU。当您允许 SharePoint 创建通讯组和联系人时，可以设置让 SharePoint 管理员在创建通讯组之前进行审批。如果选择此路线，您需要手动审批通讯组，但这将允许用户在其 Outlook 通讯簿中找到已启用电子邮件的列表。

微软有一篇关于配置传入邮件的优秀 TechNet 文章，网址为 `https://technet.microsoft.com/en-us/library/cc262947.aspx`；然而，我见过最好的文章是由 Trevor Seward 撰写，位于 SharePointFarm.com 上，网址为 `https://thesharepointfarm.com/2013/02/a-practical-guide-to-implementing-incoming-email-using-the-sharepoint-directory-management-service/`。

排查电子邮件问题时，请使用 `telnet` 和 `ping` 检查连接性，检查 SMTP 服务中的访问列表，检查是否使用了备用域名以及是否已在 SMTP 服务中设置，验证 DNS 记录和 Exchange 连接器是否已设置。尝试 `telnet` 时，请通过端口 25（电子邮件使用的端口）进行。同时，检查防火墙是否未阻止 SharePoint 服务器上的端口 25。第 6 章的表 6-1 列出了 SharePoint 有效运行所需打开的所有端口。

SQL Server Reporting Services 是 SharePoint 本地部署支持而 Office 365 不支持的一项非常酷的功能。如果您需要将 SSRS 服务应用程序和所有 SSRS 报告从一个 SharePoint 场迁移到另一个 SharePoint 场，请确保两个场版本相同，然后按照以下步骤操作：

1.  报表服务器数据库名称是固定的，不能在新计算机上重命名。
2.  报表数据库尚未复制或移动到 SQL。
3.  先决条件：确定是否存在执行帐户；如果存在，凭据是什么？
4.  获取 SSRS 数据库的登录信息。

要备份 SSRS 数据库、服务应用程序和代理，请按照以下步骤操作。

1.  登录 Source Farm，导航至 SSRS 管理服务应用程序 ➤ SSRS 服务。备份受密码保护的文件密钥的密码是 `P@ssw0rd!`。点击管理服务应用程序 ➤ SSRS 服务 ➤ 密钥管理 ➤ 备份加密密钥。
2.  创建一个密码并将密钥导出到一个目录。
3.  将密钥文件复制到目标场服务器，并存储在 `backup\restore` 目录中。
4.  使用 SharePoint 备份和还原功能备份 SSRS 服务应用程序。点击备份和还原 ➤ 执行备份。展开共享服务应用程序。选择 SSRS 服务。点击下一步，然后选择一个备份位置（确保 `WSS_Admin_WPG` 和 `WSS_WPG` 对该备份位置具有修改、读取和执行、读取权限）。
5.  使用 SharePoint 备份和还原功能备份 SSRS 服务应用程序代理。点击备份和还原 ➤ 执行备份。展开共享服务代理。选择 SSRS 服务。点击下一步。选择一个备份位置。
6.  将备份文件复制到目标服务器的 `backup\restore` 目录。

要还原 SSRS 数据库、服务应用程序和代理，请执行以下操作。

1.  登录目标场，并运行 `install-sprsservice` 和 `install-sprsserviceproxy`。
2.  打开管理中心，导航至备份和还原。
3.  点击从备份还原。输入 `backup\restore` 目录，然后点击刷新。
4.  从顶部组件中选择服务应用程序备份，然后点击下一步。
5.  选择 Reporting Services 应用程序，然后点击下一步。
6.  当提示输入登录名和密码时，为显示的登录名输入密码。登录名框应已预先填充先前使用的登录名。
7.  点击开始还原。
8.  重复此过程，但不要还原服务应用程序，而是展开共享服务节点，然后展开共享服务应用程序节点。
9.  点击管理服务应用程序 ➤ SSRS 服务 ➤ 密钥管理 ➤ 还原加密密钥。输入或浏览到备份步骤中第 3 步的路径，使用备份步骤中第 2 步的密码。
10. 如果存在无人参与的执行帐户，则输入该信息。
11. 导航到存放报表的列表之一，并打开一个报表。

如果在尝试为 SSRS 运行报表生成器时遇到与访问权限相关的奇怪问题，请确保运行以下命令，该命令授予对承载 SSRS 终结点的应用程序池所使用的帐户的访问权限。

```
$webApp = Get-SPWebApplication ""
$webApp.GrantAccessToProcessIdentity("")
```

每当出现任何奇怪的访问被拒绝或权限相关问题时，这个小技巧对 Excel Services 和其他服务应用程序都非常有效。

如果你在查看管理中心中的升级和修补程序管理，检查数据库状态并注意到某些数据库的状态为“数据库是最新的，但某些网站未完全升级”，则可以通过运行以下命令来识别该数据库的 Web 应用程序：

```
(Get-SPContentDatbase ).webapplication
```

其中 `<databaseName>` 替换为数据库的名称。然后，如果你只有一个 Web 应用程序且包含多个内容数据库，可以运行以下 PowerShell 行来升级所有内容数据库：

```
$wa = Get-SPWebApplication -Identity ""
foreach($ContentDB in $wa.ContentDatabases)
{
Upgrade-SPContentDatabase -id $ContentDB –confirm:$false
}
```

当你有大量内容数据库需要附加到一个 Web 应用程序时，可以使用 Danny Pugh 与我们分享的这个 PowerShell 脚本。你需要将其保存到一个 `ps1` 文件中，然后调用该 `ps1` 文件。你还需要一个 `txt` 文件，该文件仅包含数据库的名称，不包含其他内容。将 `$inputCSV` 变量更新为指向包含数据库名称的文本文件。将 `$destinationpath` 变量更新为你希望记录 PowerShell 脚本输出结果的位置。最后，将 `$SPLogFileLoc` 变量更新为你的 SharePoint 日志记录位置。如果不确定日志记录位置，请使用 `get-spdiagnosticconfig`。

将所有路径（例如 `E:\`）更新为你环境中的有效路径，并根据你的 `cliconfg.exe` 确保 SQL 别名正确。

```
add-pssnapin microsoft.sharepoint.powershell -ea 0
$OutputFile = "E:\upgrade_output_logs\MountResults.txt"
$timefile = "E:\upgrade_output_logs\times.txt"
function OutRedirect
{
## 默认值
$SQLInstance = "SharePointSQL"
$WebApp = "http://hnsc.OaklynOrion.local"
$InputCSV = "E:\MountData\InputDBs.txt"
$DestinationPath = "E:\upgrade_output_logs"
$SPLogFileLoc = "D:\Logs\SharePoint"
## 设置数据库服务器实例 ##
## 导入 CSV
$DBNameFile = Import-csv $inputCSV
## 挂载 InputCSV 中的每个数据库
ForEach ($item in $DBNameFile){
$time = Measure-Command { Mount-SPContentDatabase –Name $item.ContentDB –WebApplication $WebApp -DatabaseServer $SQLInstance -Outvariable mountoutput -errorvariable mounterrors}
write-output "$($item.ContentDB) 耗时 (小时:分钟::秒) $($time.Hours):$($time.Minutes)::$($time.Seconds) 和 $($time.Milliseconds) 毫秒","" |out-file $timefile -append -NoClobber
write-output "$($item.ContentDB) 耗时 (小时:分钟::秒) $($time.Hours):$($time.Minutes)::$($time.Seconds) 和 $($time.Milliseconds) 毫秒",""
write-output "挂载命令产生以下输出：", $mountoutput,""
write-output "提供了以下错误数据：",$mounterrors
## 移动每次挂载/升级操作的日志
Set-Location $SPLogFileLoc
$files = Get-ChildItem -Path $SPLogFileLoc "Upgrade*"
ForEach ($file in $files) {
$oldname = $file.name
$newname = "$($item.ContentDB)-$($oldname)"
Copy-Item $file "$($destinationpath)/$($newname)"
Rename-Item $file $newname
write-output "`n$($item.ContentDB) 已附加，挂载操作的日志已复制到 $($destinationpath)，并以数据库名称开头"
}
write-output "###########################################################`n"
Set-Location $home
}
}
OutRedirect|out-file $OutputFile
```

关于处理已挂载到 SharePoint 的数据库，另一个非常重要的事情是，在从 SQL 中删除它们之前，请记得使用 `Dismount-SPContentDatabase`。事实上，作为管理员，你应该将此作为任何数据库在场之间移动的标准做法：确保先从 SharePoint 中卸载，然后再从 SQL 中操作。例如，在从 SharePoint Web 应用程序卸载数据库之前，不要从 SQL 实例中分离数据库。当数据库发生这种情况时，它会变得“dorked out”，这是指它成为了一个孤立的内容数据库。你可能可以通过将数据库重新附加到 SQL，然后运行 `dismount-spcontentdatabase` 来纠正这种情况，但这有点牵强，如果失败，你可以尝试将 `mount-spcontentdatabase` 重新挂载回它曾经挂载过的同一个 Web 应用程序。如果你正在处理一个真正孤立的数据库，这两种方法都不起作用。你应该再次从 SQL 中分离该数据库，然后运行：

```
$wa = Get-SPWebApplication http://spwebApplicationUrl
$wa.ContentDatabase
```

`spwebApplicationURL` 等于它之前附加到的 Web 应用程序。这就是为什么你需要了解你的场。如果数据库确实是孤立的，`$wa.ContentDatabase` 将返回一个 GUID，你可以使用以下命令删除该孤立条目：

```
$wa.ContentDatabases.Delete("GUID_Value")
```

运行此命令后，请继续通过执行以下单行命令刷新配置数据库中的网站：

```
Get-spcontentdatabase -webapplication http://spwebapplicationURL | % {$_.RefreshsitesInConfigurationDatabase()}
```

此命令完成后，您应该能够将内容数据库重新附加到 SQL 服务器后，再重新挂载到您的服务器场中。如果仍然无法挂载数据库，则说明您需要进行无附加还原，并且需要确保该数据库中的网站集并未存在于服务器场的其他位置。

有时，非常奇怪的问题可以通过重启服务器场来解决，但在完全关闭并重启整个服务器场之前，您应该尝试清除 SharePoint 配置缓存。手动清除配置缓存的方法有时是彻底清除缓存的唯一途径。步骤如下：

1.  停止服务器场中所有服务器上的 SharePoint 定时服务 (`SPTimerV4`)。

2.  导航到 `C:\ProgramData\Microsoft\SharePoint\Config`。

3.  备份带有当前日期戳的文件夹，并将其保存到其他位置。

4.  打开 GUID 文件夹，不是备份文件夹，而是实际的 GUID 文件夹。

5.  按文件类型对内容进行排序，并删除所有 XML 文件。

6.  编辑 `cache.ini` 文件，将其值从当前值更改为 1。

7.  将值重置为 1 后，重新启动 SharePoint 定时服务。

有一些很酷的脚本可以用来重置定时服务。这里有一个链接指向一个效果极佳的脚本：[`https://anothersharepointblog.com/clearing-the-config-cache-with-powershell`](https://anothersharepointblog.com/clearing-the-config-cache-with-powershell)。如果您遇到某些服务器的 `cache.ini` 文件无法更新的情况，可以尝试停止 SharePoint 管理服务 (`SPAdminV4`)，然后运行 `stsadm –o execadmsvcjobs` 来使其开始更新。运行此命令将完成任何挂起的解决方案部署。之后，您应该能够重置配置缓存并使其正确递增。

我见过配置数据库损坏到无法重置配置缓存的情况。这通常伴随着网站页面加载速度非常慢、某些自定义项出现问题，或者在某些情况下，配置数据库中存在手动条目。在大多数情况下，修复损坏的配置数据库的方法是重建服务器场。

另一个极少能解决此类问题的方法是运行安装后配置向导 (`psconfiggui.exe`)。运行向导后，查看它在默认日志记录位置创建的日志文件，检查是否有任何错误。您可以从管理中心导航到“升级和迁移”，然后选择“检查升级状态”来找到此日志。此页面将提供日志文件名和位置。

我通常只在 GUI 失败时才运行 PowerShell 单行命令。命令如下：

```
PSConfig.exe -cmd upgrade -inplace b2b -force -cmd applicationcontent -install -cmd installfeatures
```

该命令成功后，再次检查升级状态页面并查看日志。如果升级页面显示运行成功，并且单行命令或基于 GUI 的向导也显示成功，请在阅读日志时考虑这一点。有时，由于内容数据库中缺少功能，您可能会遇到虚假的失败。发生这种情况时，请运行：

```
Upgrade-SPContentDatabase  -SkipIntegrityChecks
```

在应用 SharePoint 累积更新时，您应始终至少落后于最新 CU 90-180 天。升级到新累积更新的唯一原因是，它被宣传为可以修复您的服务器场遇到的问题，或者它已经发布三到六个月，并且增加了您可以在服务器场中使用的功能。SharePoint 2016 的 2016 年 11 月 CU 就是一个很好的例子，因为它增加了两个额外的 MinRole。2017 年 6 月 CU 在自 2010 以来的所有版本上都非常稳定。

在修补 SharePoint 2013 及更低版本时，您只需关注您拥有的 SharePoint 版本（例如，Foundation、Standard 或 Enterprise），因为语言包不是独立的 CU。这种情况在 SharePoint 2016 累积更新中完全改变了。对于 2016，从 2016 年 5 月更新开始，有一个服务器累积更新和一个多语言用户界面 (MUI) CU。目前尚不清楚这种情况是否会持续下去，但截至本书编写时的 2017 年中，MUI 补丁仅适用于语言包，并不会将服务器场更新到该构建级别。

**注意**

SharePoint 更新可在 `https://technet.microsoft.com/en-us/library/mt715807(v=office.16).aspx` 获取。

`Get-SPProduct –local` 是一个您会发现很有用的命令，当您非常确定所有服务器都安装了相同的补丁和二进制文件，但运行 `psconfig` 向导时却开始报错缺少某个 KB 时，可以使用它。这是由于一个名为“产品版本作业”的定时作业引起的，如果注册表项 `HKLM\Software\Microsoft\Shared Tools\Web Server Extensions\15.0\WSS` 中名为 `CreateProductVersionJob` 的值等于 1，则会触发该作业。在 `psconfig` 向导运行后，`CreateProductVersionJob` 注册表项会被设置为 1。然后，当 `psconfig` 向导完成后定时器重新启动时，定时器会检查此注册表值，如果为 1，则会创建“产品版本”定时作业，该作业将使用服务器上存在的 KB 更新配置数据库。然后，定时器将 `CreateProductVersionJob` 注册表项设置回 0。

`Get-SPProduct –local` 本质上执行与产品版本定时作业相同的功能，因此配置数据库会使用您认为并且知道存在于服务器上、但配置数据库不知道的 KB 进行更新。一个以 `Get` 开头的命令竟然会执行 `Set` 操作，这很奇怪，对吧？SharePoint 2016 的 2016 年 8 月 CU 更新了 `psconfig` 向导，使其执行与产品版本作业和 `get-spproduct –local` 相同的功能。

对于 SharePoint 2016 以及大部分 SharePoint 2013 的更新，您不能再依赖 `(get-spfarm).buildversion` 来确定服务器场的构建版本。服务器场中的服务器页面也是如此，您不能将其作为确定性的来源。您也不能依赖注册表位置：`HKLM\software\microsoft\office servers\16 buildversion` 键。相反，请查看管理中心的“检查产品和补丁安装状态”页面。并且，检查 `support.microsoft.com` 上 CU 页面的“文件信息”部分中的文件列表，以验证位于 `C:\Program Files\Common Files\Microsoft Shared\Web Server Extensions\<Hive Number>\ISAPI` 文件夹和 `C:\Program Files\Microsoft Office Servers` 文件夹中的关键文件的产品版本。

在第 2 章中，我们讨论了在对象模型中设置发布超级用户和读取者帐户，但我们遗漏了使用户策略设置成为使发布功能正常工作的另一半。这是第 2 章的重复内容：

```
$wa = Get-SPWebApplication -Identity ""
$wa.Properties["portalsuperuseraccount"] = ""
$wa.Properties["portalsuperreaderaccount"] = ""
$wa.Update()
```

运行上述代码后，需要设置用户策略。请务必注意，要在使用此代码的所有区域上设置用户策略：

```
$wa = Get-SPWebApplication https://www.stacylab.com
$policy = $wa.Policies.Add("i:0#.w|STACYLAB\SP_CacheUser", "Portal Super User")
$policyRole = $wa.PolicyRoles.GetSpecialRole("FullControl")
$policy.PolicyRoleBindings.Add($policyRole)
$policy = $wa.Policies.Add("i:0#.w|STACYLAB\SP_CacheRead", "Portal Super Reader")
$policyRole = $wa.PolicyRoles.GetSpecialRole("FullRead")
$policy.PolicyRoleBindings.Add($policyRole)
$wa.Update()
```

如果你注意在所有区域上设置基础结构，那么在将来扩展区域并启用发布功能时，就不会遇到奇怪的锁定情况。例如，如果你使用以下代码设置用户策略：

```
$wa = Get-SPWebApplication https://www.stacylab.com
$zp = $wa.ZonePolicies("Default")
$policy = $zp.Add("i:0#.w|STACYLAB\SP_CacheUser", "Portal Super User")
$policyRole = $wa.PolicyRoles.GetSpecialRole("FullControl")
$policy.PolicyRoleBindings.Add($policyRole)
$policy = $zp.Add("i:0#.w|STACYLAB\SP_CacheRead", "Portal Super Reader")
$policyRole = $wa.PolicyRoles.GetSpecialRole("FullRead")
$policy.PolicyRoleBindings.Add($policyRole)
$wa.Update()
```

这只会将用户策略设置在默认区域上。之后，如果你将 Web 应用程序扩展到 Intranet 区域，在启用发布功能之前一切正常，但启用后你就会被锁定。当然，你可以通过管理中心将用户策略添加到 Intranet 区域来恢复正常；但这可能并不那么显而易见。另一种理解方式是，如果你在启用发布功能后被锁定在某个站点之外，原因可能是发布功能所使用的标识尚未在 Web 应用程序级别上，为你被锁定的区域设置用户策略，你需要更改这一点。

对于发布功能，如果你需要在包含大量子网站的网站集上禁用它，然后再重新启用（例如，为了测试发布功能带来的速度提升与最小下载策略的对比），以下是用于禁用发布基础结构的 PowerShell 脚本：

# 步骤 1：禁用 SharePoint Server 发布功能

首先，需要在网站集中的所有 Web 上禁用 SharePoint Server 发布功能。

```powershell
$siteUrl = "http://sharepoint/sites/projects"
$siteCollection = Get-SPSite $siteUrl #进入网站集级别
$siteCollection | Get-SPWeb -limit all | ForEach-Object{
    write-host "正在对 " $_.Url " 停用 PublishingWeb 功能"
    Disable-SPFeature -Identity "PublishingWeb" -Url $_.Url -confirm:$false #其中 PublishingWeb 是 SharePoint Server 发布功能的内部名称
    write-host "已对 " $_.Url " 停用 PublishingWeb 功能"
}
$siteCollection.Dispose()
```

# 步骤 2：禁用 SharePoint Server 发布基础结构功能

需要在网站集级别禁用 SharePoint Server 发布基础结构功能。

```powershell
$PublishingSitefeature = Get-SPFeature PublishingSite #其中 PublishingSite 是 SharePoint Server 发布基础结构功能的内部名称
write-host "功能名称是 " $PublishingSitefeature.DisplayName
$siteUrl = "http://sharePoint/sites/projects"
$siteCollection = Get-SPSite $siteUrl #进入网站集级别
write-host "正在对 " $siteCollection.Url " 停用 " $PublishingSitefeature.DisplayName
Disable-SPFeature $PublishingSitefeature -Url $siteCollection.Url -confirm:$false #对网站集启用该功能
write-host "已对 " $siteCollection.Url " 激活 " $PublishingSitefeature.DisplayName
$siteCollection.Dispose()
```

你只需要在两个步骤中设置 `$siteUrl`，将网站集 URL `http://sharepoint/sites/projects` 替换为你自己的网站集 URL。然后，当你准备好启用发布功能时，可以运行以下 PowerShell 脚本：

# 启用发布功能

## 步骤 1：启用 SharePoint Server 发布基础结构功能

```powershell
$PublishingSitefeature = Get-SPFeature PublishingSite #其中 PublishingSite 是 SharePoint Server 发布基础结构功能的内部名称
write-host "功能名称是 " $PublishingSitefeature.DisplayName
$siteUrl = "http://sharePoint/sites/projects"
$siteCollection = Get-SPSite $siteUrl #进入网站集级别
write-host "正在对 " $siteCollection.Url " 激活 " $PublishingSitefeature.DisplayName
Enable-SPFeature $PublishingSitefeature -Url $siteCollection.Url -confirm:$false #对网站集启用该功能
write-host "已对 " $siteCollection.Url " 激活 " $PublishingSitefeature.DisplayName
$siteCollection.Dispose()
```

## 步骤 2：在网站集中的所有 Web 上启用 SharePoint Server 发布功能

```powershell
$siteUrl = "http://sharepoint/sites/projects"
$siteCollection = Get-SPSite $siteUrl #进入网站集级别
$siteCollection | Get-SPWeb -limit all | ForEach-Object{
    write-host "正在对 " $_.Url " 激活 PublishingWeb 功能"
    Enable-SPFeature -Identity "PublishingWeb" -Url $_.Url -confirm:$false #其中 PublishingWeb 是 SharePoint Server 发布功能的内部名称
    write-host "已对 " $_.Url " 激活 PublishingWeb 功能"
}
$siteCollection.Dispose()
```

这将在网站集下的所有站点上启用发布功能。同样，你需要将 `$siteURL = “http://sharepoint/sites/projects”` 替换为你希望此 PowerShell 脚本影响的任意网站集 URL。

# 配置输出缓存

在运行代码启用发布功能后，你应该打开“网站设置” ➤ “网站集管理” ➤ “网站集输出缓存”，并启用输出缓存。然后，在启用网站集输出缓存后，单击“网站管理”下的“网站输出缓存”，再单击“将这些设置应用于所有子网站”。执行此操作后，你可以让网站集利用服务器上安装的 RAM，允许站点在内存中缓存，从而使最终用户的请求体验到更快的页面加载速度，因为站点驻留在 Web 前端的缓存中。这样就不必每次都调用后端数据库了。

不用担心，内存不会填满并导致崩溃。默认设置允许 Intranet 缓存配置文件每 180 秒刷新一次缓存。而且，该配置文件也能识别用于访问站点的浏览器类型。如果你遇到某些用户无法看到内容的问题，请检查是否具有网站集管理员权限的用户错误地取消了“按用户权限变化”选项。选中该框，重置 IIS，然后让用户清除其浏览器缓存。之后再次尝试访问站点。

# 配置 BLOB 缓存

另一种加快页面加载速度的方法是使用 BLOB 缓存。有时，这会被错误地称为远程 BLOB 存储，因为内容实际上存储在数据库中，而指向数据指针的指针则存储在 Web 前端磁盘上的 BLOB 缓存位置。这些指针指向数据库内容，从而实现更快的页面加载。远程 BLOB 存储实际上是将内容从内容数据库中移出，放到更便宜的存储中，并且通常需要第三方解决方案。

要配置 BLOB 缓存，你需要编辑 `web.config` 文件。在设置 BLOB 缓存时，你需要清楚将在其中存储多少数据。微软建议不要将缓存的 `maxSize` 设置为低于 10GB，并且还建议至少留出 20% 的缓冲空间。换句话说，如果你认为将有 8GB 的数据，则将 `maxSize` 设置为 10GB；但如果你认为缓存中会有 10GB 的数据，则将 `maxSize` 设置为 12GB。

BLOB 缓存应放置在未安装操作系统的驱动器上，但这并非强制要求，仅为获得最佳性能。你还需要考虑渲染图像时希望使用的百万像素数。默认情况下，图像将以 40 百万像素渲染。以下 `web.config` 代码行允许你以 100 百万像素渲染图像。

在 `web.config` 中设置此项之前，需要确保所有运行 Microsoft SharePoint Foundation Web Service 的服务器上都存在 `D:\BlobCache\15` 这个位置。请注意，`maxSize` 设置为 10GB，这意味着管理员已决定仅将大约 8GB 或更少的数据缓存到 BLOB 缓存中。不要将 BLOB 缓存与远程 BLOB 存储混淆。同时，也不要将其与发布基础结构使用的输出缓存和对象缓存混淆。

在理想情况下，将 `enabled` 值设置为 `true` 后，BLOB 缓存始终能正常运行。但有时情况并不完美，你需要刷新 BLOB 缓存。例如，这看起来可能有点跳跃，但稍后你就会明白我的意思。有时，在最小下载策略停用之前，站点上就启用了发布基础结构。发生这种情况时，使用 NTLM 的主机命名的网站集有时会出现问题，并向用户返回“401 未授权”。你可以通过禁用发布、停用最小下载策略，然后重新启用发布来轻松解决此问题。

你可以通过页面 URL 是否包含 `start.aspx#` 来判断最小下载策略 (MDS) 是否已启用，如图 8-16 所示。

![A449972_1_En_8_Fig16_HTML.jpg](img/A449972_1_En_8_Fig16_HTML.jpg)

图 8-16. MDS `start.aspx#`

如果你遇到这种情况，并且确定要使用发布和 BLOB 缓存来存储视频、图像和主题类型文件，那么你应该停用发布并从站点中移除 MDS。你可以手动执行此操作，也可以使用 PowerShell。以下是一个很酷的 PowerShell 脚本，用于在网站集的所有子站点中禁用 MDS：

```powershell
$siteCollection = Get-SPSite http://getinto.contoso.com

foreach ($site in $siteCollection)
{
```


$webs = $site | Get-SPweb -limit all

foreach ($web in $webs)
{
    $url = $web.URL
    write-host "Web URL = " $url -foregroundcolor "blue"
    Disable-SPFeature -Identity "87294c72-f260-42f3-a41b-981a2ffce37a" -url $url -Confirm:$False
}

如果你遇到了此 401 未授权错误，在查看网站功能时，你不会看到 MDS 已激活，但是当你在 Web 级别停用发布时，你会注意到 MDS 奇怪地被激活了。这种奇怪的行为发生在激活发布之前未停用 MDS 的情况下。如果你遇到这种情况，在修复此问题后，应刷新 BLOB 缓存。

要在服务器上刷新 BLOB 缓存，你可以在 PowerShell 中运行以下代码：

```powershell
Write-Host -ForegroundColor White " - Enabling SP PowerShell cmdlets..."

If ((Get-PsSnapin |?{$_.Name -eq "Microsoft.SharePoint.PowerShell"})-eq $null)
{
    $PSSnapin = Add-PsSnapin Microsoft.SharePoint.PowerShell -ErrorAction SilentlyContinue | Out-Null
}

$webAppall = Get-SPWebApplication
foreach ($URL in $webAppall)
{
    $webApp = Get-SPWebApplication $URL
    [Microsoft.SharePoint.Publishing.PublishingCache]::FlushBlobCache($webApp)
    Write-Host "Flushed the BLOB cache for:" $webApp
}
```

只需将该代码保存到一个文件中，并将该文本文件扩展名保存为 `.ps1`，然后在每个提供页面的服务器上，从管理 PowerShell 会话中运行它。如果你最近还原了内容数据库，则需要刷新 BLOB 缓存。提供内容的前端服务器之间的 BLOB 缓存应保持一致，如果存在差异，则可能是某个 `web.config` 文件已损坏。有时，最好的解决方法是确定哪个服务器按预期提供页面，然后将另一台服务器从场中分离并重新加入。唯一的缺点是，如果问题已损坏配置数据库，服务器可能无法重新加入。这就是为什么最好先尝试刷新 BLOB 缓存的原因。

如果你认为 SharePoint 场中的 `web.config` 文件存在差异，可以运行以下 PowerShell 来查找自 SharePoint 安装以来对 `web.config` 所做的修改。

```powershell
$wa = Get-SPWebApplication -Identity http://yourWebAppURL
$wa.webConfigModifications
```

结果将输出对当前服务器 `web.config` 所做的修改。你可以在其他服务器上运行这两行代码。结果并非全是错误，其中一些是由于已部署的解决方案造成的，还有一些则是错误。也许某个解决方案已从 SharePoint 中撤回并移除，但它留下了“虚拟垃圾”，即 `web.config` 中的损坏条目。或者，服务器之间的 `web.config` 不一致。这是一种快速查明问题的方法。

如果所有修改都是损坏的，你可以使用以下功能强大但非常危险的命令（如果落入坏人之手）将它们全部清除：

```powershell
$wa.WebConfigModifications.Clear()
$wa.Update()
```

如果你知道某个特定修改是不需要的并且需要移除，你可以使用以下两行代码来移除该修改：

```powershell
$wcm = $wa.WebConfigModifications | Where { $_.Name -eq "" }
$wa.WebConfigModifications.Clear($wcm)
```

在图 8-17 中，我们看到一个修改，其名称如下：

![A449972_1_En_8_Fig17_HTML.jpg](img/A449972_1_En_8_Fig17_HTML.jpg)

图 8-17. 查看修改

```
SafeControl[@Assembly='Microsoft.Office.DocMarketplace, Version=15.0.0.0, Culture=neutral, PublicKeyToken=71e9bce111e9429c'][@Namespace='Microsoft.Office.DocMarketplace'][@TypeName=' '][@Safe='True'][@AllowRemoteDesigner='True'][@SafeAgainstScript='True']
```

图中的修改并非损坏的修改。我们假设其名称显示如下：

```
Name            : add[@key='SomeCrazyServiceURL']
```

如果它像前面的示例那样显示，我们可以使用以下 PowerShell 将其移除。

```powershell
$wcm = $w.WebConfigModifications | Where { $_.Name -eq "add[@key='SomeCrazyServiceURL']" }
$wa.WebConfigModifications.Clear($wcm)
$wa.Update()
```

然后，在运行该命令后，我们需要转到管理中心管理 Web 应用程序，通过选择 Web 应用程序、单击功能区中的管理功能，然后停用该功能，来停用 Web 应用程序功能。

如果你发现 SharePoint 2010 Web 应用程序无法复制，可能是因为默认的时间分配不足以完成 Web 应用程序的创建。这可能是由于自定义设置导致的。无论原因是什么，当这种情况发生时，你会看到这条“可爱”的消息：“SharePoint 2010：创建新 Web 应用程序时，显示 404 ‘页面未找到’错误，并且该 Web 应用程序仅在本机服务器上预配完成。”这条消息会替代原本告知你 Web 应用程序已创建成功的消息。这种情况也可能发生在其他版本的 SharePoint 中，解决方法仍然相同——将应用程序池的关闭时间限制从 90 秒增加到更大的值。具体步骤如下：“在托管管理中心的一台或多台服务器上，打开 IIS 管理器。在树形视图中，展开服务器名称并点击应用程序池。找到 SharePoint Central Administration v4 应用程序池。右键点击它并选择高级设置。在进程模型部分，将关闭时间限制设置为更大的值。例如，设置为 300。然后重启 IIS。”（Microsoft TechNet，[`http://support.microsoft.com/kb/2543306/en-us`](http://support.microsoft.com/kb/2543306/en-us)）。

在调整了 Web 应用程序用于处理创建过程的时间后，问题可能仍然存在。当这种情况发生时，通常是由于场中已存在某些混乱的自定义代码，或者服务器没有足够的内存。使用 `Get-SPSolution` 并按上次操作结束时间排序，可以从解决方案部署的角度找到场中最近的更改列表：

```powershell
Get-SPSolution | sort lastoperationendtime | ft Displayname, LastOperationEndTime
```


```
这是本章中我感觉我们又要开始跳跃式讨论的地方（好像我们之前没有跳跃过一样）；所以请做好准备。我曾在一家公司工作过，记不清是哪家了，但当时的环境是——我这里要用“空气引号”（也就是你边说讽刺话边用手比划引号的动作）——“被锁定得死死的”。在我看来，过度“锁定”反而会适得其反，并且浪费每个人的时间，因为总有办法绕过这些限制。总之，在我彻底跑题之前，如果你发现无法为 SharePoint 网站打开 SharePoint Designer，请检查在 Web 应用程序级别是否允许使用 SharePoint Designer 功能，并且 Web 应用程序的“添加和自定义页面”用户权限是否确实已勾选。不过，你仍可能发现无法使用 Designer 打开网站。

如果你仍然无法打开 Designer，并且已经确认除了“添加和自定义页面”之外，“浏览目录”和“使用客户端集成功能”权限在 Web 应用程序级别也是可用的，那么请检查在网站级别，从权限角度来看，Designer 权限级别或更高级别是否未被修改。

如果发现与权限相关的问题，请确保在纠正问题时不要过度授予任何权限。这就是为什么最佳实践是永远不要修改 SharePoint 中的基础权限，以及在修改之前最好复制一个权限级别的原因。通常为了锁定 Designer 而移除的权限就是我提到的这三个，再加上管理网站、管理列表和库、使用远程接口以及枚举权限的能力。“使用远程接口”是新手网站集管理员容易出错的地方，因为取消勾选此项也会导致文档、电子表格和其他 SharePoint 项目无法在客户端应用程序中打开。原因是“使用远程接口”是“使用客户端集成”的父级权限。事实上，如果你希望 SharePoint 能与 Word、Excel、PowerPoint 等 Office 应用程序配合使用，你永远不应该取消勾选这两项中的任何一项。

在检查完权限后，你需要检查网站的 `Onet.xml` 文件。每个网站定义都有一个 `Onet.xml` 文件。这些文件位于每台服务器上网站定义文件夹内的配置单元中，然后位于 XML 文件夹内。以下是 SharePoint 2013 场中的确切位置：

`C:\Program Files\Common Files\microsoft shared\Web Server Extensions\15\TEMPLATE\SiteTemplates`

如果你确认权限没有被篡改过，但你能在 SharePoint Designer 中打开发布网站，却无法打开团队网站，或者情况相反，那么你就知道发生了这种愚蠢的操作。无论哪种情况，你都需要知道模板 ID。对于发布网站，你可能会想打开 `Publishing` 文件夹，如果你无法打开由变体功能创建的发布网站，这样做是对的；但如果你处理的是一个常规的发布网站，你可能需要打开 `BlankInternet` 文件夹下的 XML 文件夹。

你可以通过检查源代码中的 `wsaSiteTemplateID` 来识别你正在处理的网站类型。图 8-18 中的网站使用了 `STS#0`，这意味着我们需要检查 `STS` 文件夹中的 `Onet.xml` 文件。

![A449972_1_En_8_Fig18_HTML.jpg](img/A449972_1_En_8_Fig18_HTML.jpg)

图 8-18.

查看源代码

找到 `Onet.xml` 后，用记事本打开它，找到 `<Project>` 标签。查找一行内容为 `DisableWebDesignFeatures=wdfopensite` 的代码，并删除那行垃圾代码。保留 `<Project>` 标签，但删除 `DisableWebDesignFeatures=wdfopensite` 这一行。一个开箱即用的团队网站 `Onet.xml` 的 `<Project>` 标签看起来是这样的：

```

对于那些希望利用此功能来“锁定”环境的朋友，请记住，此更改需要在场中的所有服务器上进行，并且如果你不希望任何网站能在 SharePoint Designer 中编辑，你需要为每个网站定义都执行此操作。如果你使用的是 SharePoint 2007，这里是官方的 Microsoft 链接：[`https://support.microsoft.com/en-us/help/940958/how-to-prevent-sharepoint-designer-2007-users-from-changing-a-windows`](https://support.microsoft.com/en-us/help/940958/how-to-prevent-sharepoint-designer-2007-users-from-changing-a-windows)。另外，请不要误解我的意思，我和其他人一样喜欢安全性，但我不喜欢无谓地降低生产力。SharePoint 权限可以控制谁可以使用或不能使用 Designer，而在服务器文件系统级别进行手动更改，即使在这种情况下不会造成损害，通常也应避免。最后，在对所有 `onet.xml` 文件进行更改后，继续重启 IIS。然后，你应该创建一个新的 Web 应用程序，再创建一个新的网站集，以确保一切仍然正常工作。在开始修改 `onet.xml` 文件之前，备份整个网站模板文件夹也无妨。如果你的 SharePoint 不喜欢对其文件系统进行手动更改，可别怪我。

有时还会发生另一件事，其破坏性甚至比任何手动文件系统更改都大，那就是在 SharePoint 中使用快照。这里说的快照，不是指 SQL 快照，而是指 VMware/Hyper-V 或存储快照。使用快照唯一相对安全的方式（顺便说一句，这仍然不受支持）是在 SharePoint 和 SQL 处于关机状态下创建快照。

我并不喜欢使用快照。我宁愿重建一个服务器场，也不愿冒使用快照可能带来的风险。任何在机器开机时拍摄的快照，即使是在存储区域网络层面拍摄的，最终都会导致一个非常黑暗且不可饶恕的 SharePoint 地狱景象。如果你想阅读一篇关于此问题的精彩博文，可以查看 Chris Mullendore 的这篇文章：[`https://blogs.msdn.microsoft.com/mossbiz/2013/01/14/sharepoint-vs-snapshots/`](https://blogs.msdn.microsoft.com/mossbiz/2013/01/14/sharepoint-vs-snapshots/)。Chris 做了一个类比，将 SharePoint 比作一个杂耍演员，而 SharePoint 服务器场中的所有计时器作业和服务则是被抛接的球。阅读这篇文章，了解快照如何导致 SharePoint 丢球。一个没有球的杂耍演员还有什么用呢？

一个常见且易于纠正的错误是错误消息：“发生更新冲突，必须重试此操作。” 此错误会出现在服务器的应用程序日志和 ULS 中，事件 ID 为 6398。当文件系统缓存的内容比配置数据库的内容更新时，就会触发此错误。例如，从备份还原内容数据库时就可能发生这种情况。

当你遇到事件 ID 6398，并显示消息“发生更新冲突，必须重试此操作”时，你应该清除服务器场中所有服务器上的 SharePoint 配置缓存。你可以手动执行此操作，也可以使用 [`https://anothersharepointblog.com/clearing-the-config-cache-with-powershell`](https://anothersharepointblog.com/clearing-the-config-cache-with-powershell) 上的脚本或类似脚本进行操作。

当运行服务应用程序池的帐户和本地网络服务对注册表项 `000C101C-0000-0000-C000-000000000046` 的分布式组件对象模型没有本地启动权限时，会发生事件 ID 10016。此事件 ID 只是一个噪音。换句话说，无需担心。但是，如果你和我一样，喜欢保持日志的清洁。

以下是清理事件 ID 10016 的流程。取得位于 `HKEY_LOCAL_MACHINE\SOFTWARE\Classes\AppID\{000C101C-0000-0000-C000-000000000046` 的注册表项的所有权，然后打开组件服务控制台，导航到 DCOM 组件 `000C101C-0000-0000-C000-000000000046`，右键单击它并选择“安全”选项卡。添加网络服务并授予其本地激活和本地启动权限。添加运行应用程序池的标识，包括服务器场帐户，并授予它们本地激活和本地启动权限。你也可以直接添加 `WSS_Admin_WPG` 和 `WSS_WPG` 本地组，并授予它们本地启动和本地激活权限，而不是手动添加应用程序池标识。如果采用这种方法，你就不必担心新应用程序池的标识没有本地激活和启动权限，因为如果使用 SharePoint 创建应用程序池，`wss_wpg` 将自动拥有该标识。

如果你的日志中包含事件 ID 5586，则表明某个数据库或多个数据库存在问题。当发生以下一个或多个事件时，会出现事件 ID 5586：

*   有人在 SQL 中更改了登录名，导致 SharePoint 使用的帐户权限不足

*   SQL Server 排序规则错误

*   SQL 数据库被设置为只读

*   SQL 数据库空间不足
```

*   数据库损坏

记住事件 ID `5586` 是与 SQL Server 相关的问题的一个简单方法是：`55` 看起来像 `SS`，可以代表 SQL Server，而 `86` 是一个航海俚语，表示某物已被废弃。

在第 5 章中，我们介绍了一个 PowerShell 脚本，可用于查找登录名何时被更改。事件 ID `5586` 会告诉你哪个数据库受到影响，这将有助于排查登录名更改问题。这也是一个纯净的实验室环境派上用场的地方，前提是它是一个权限最低、未被污染的场所。SharePoint 为其数据库使用的排序规则是 `Latin1_General_CI_AS_KS_WS`。SharePoint 创建的每个数据库都将使用该排序规则。如果有人更改了排序规则，你可能可以毫无问题地将其改回，或者更改排序规则的最初行为本身可能已经损坏了某些东西。而且，由于每个问题都有其独特性，你需要单独处理每种情况。

关于数据库被设置为只读的问题，如果是内容数据库，你应该通过 GUI 或 SharePoint 对象模型将其设置回读写状态。尽量避免使用 SQL Server Management Studio 进行此类更改，无论是将数据库设置为只读还是将其设置回读写。确保 SharePoint 了解这些更改，方法是使用名词以 `SP` 开头的 PowerShell cmdlet，或使用管理中心。

如果 SQL 数据库空间不足（有时用于跟踪用户分析的使用情况日志数据库会出现这种情况——我知道这有点像复习，但希望你也会高兴在这里看到它），你可以使用以下 PowerShell 设置使用情况定义，以便生成一个更大的数据库，希望它足够大以捕获所有事件：

```
$pages=Get-SPUsageDefinition -Identity "page requests"
$pages.MaxTotalSizeInBytes=12400000000
$pages.update()
```

然后，在设置了数据库可以使用的最大总大小之后，你需要立即创建一个新数据库。这是因为分区的大小取决于你为日志记录设置的天数保留期，并且每个分区可以容纳的大小只能在创建数据库时根据 `MaxTotalSizeInBytes` 进行设置。这是创建新使用情况服务应用程序时需要运行的一行命令：

```
Get-spusageapplication | Set-SPUsageApplication –DatabaseServer  –DatabaseName 
```

有时，当使用情况数据库变得太大时，简单地降低保留期就足以将其减小到事件 `5586` 停止触发的程度。但是，如果分区大小太小，无法容纳一整天的跟踪事件，事件 `5586` 仍然会触发，因为数据库已满。分区大小的计算方法是：将 `MaxTotalSizeInBytes` 除以保留天数。默认保留天数为 14 天。要更改保留期，你可以通过 GUI 或 PowerShell 进行。以下是使用 PowerShell 将所有使用情况定义类别更改为固定期限的方法：

```
Get-SPUsageDefinition | ForEach-Object {Set-SPUsageDefinition -Identity $_.name -DaysRetained }
```

最好先运行 `Get-SPUsageDefinition`，查看你正在处理的服务器场中不同类别是否具有不同的期限。并且，在修改数据库后，如果你只更改了保留期，则应进入 SQL 并收缩它。如果你创建了新的使用情况日志数据库，则可以使用 SSMS 删除旧的日志数据库。你可以使用 `(Get-spusageapplication).usagedatabase` 来确保没有删除错误的数据库，因为此 cmdlet 会告诉你服务器场正在为使用情况服务应用程序使用哪个数据库。

关于使用情况日志（这部分不是复习，所以是“有点”评论），如果你发现没有获取到新日志，或者使用情况报告中显示为零，你应该首先备份当前拥有的日志及其 `importprogress.ini` 文件。然后，在备份了使用情况日志文件夹和日志之后，你应该检查 `importprogress.ini` 文件中是否存在错误。图 8-19 显示了使用情况日志文件夹。

![A449972_1_En_8_Fig19_HTML.jpg](img/A449972_1_En_8_Fig19_HTML.jpg)

图 8-19.

Hive 中的使用情况日志文件夹

您可以通过**管理中心**或使用 PowerShell 来确定使用情况日志的存储位置。要使用 PowerShell 确定日志位置，只需运行以下命令：

```
(Get-SPUsageService).UsageLogDir
```

找到使用情况日志后，您会注意到每种类型都有一个 `importprogress.ini` 文件。如果您的导入失败，或者使用情况报告中显示为零，请查看每个 `.ini` 文件，您应该看到的是一个文件名，然后是 `-1`。如果您看到其他内容，例如文件名后跟其他数字，则该日志可能已损坏，需要删除。

请务必创建一个备份，并在成功导入几天后将其删除。记下文件夹中最新的日志文件名。记下文件名（该文件名应早于当前日期和时间）后，继续从实际文件夹中删除日志文件，只保留 `importprogress.ini` 文件。现在，编辑 `importprogress.ini` 文件，使第一行是使用情况文件的名称，第二行是 `-1`。图 8-20 显示了编辑后的 `.ini` 文件示例。

![A449972_1_En_8_Fig20_HTML.jpg](img/A449972_1_En_8_Fig20_HTML.jpg)

图 8-20.

`importprogress.ini` 内部内容

现在，继续停止并启动计时器服务回收作业。处理此问题的最佳方法是通过管理中心或 PowerShell，因为 SharePoint 知道该作业，而不是通过服务控制台或 CLI `SC` 命令来停止计时器。PowerShell cmdlet 是 `Start-SPTimerJob`。要启动计时器服务回收作业，请运行以下命令：

```
Get-SPTimerJob job-timer-recycle | Start-SPTimerJob
```

要通过管理中心启动它，请导航到“监控”，然后找到名为“计时器服务回收”的作业。打开它，然后单击“立即运行”。根据场中的服务器数量以及您创建的自定义计时器作业数量，此作业可能深藏几页，这就是为什么使用 PowerShell 更快的原因。

有时，问题不在于使用情况数据库获取数据，而在于搜索分析数据库获取数据。因此，除了修改文件之外，还有 Brian T. Jackett 编写的一个脚本，可以为我们重新建立连接。Brian 发现，无论出于何种原因，都没有启用接收器。这是他用来确定接收器被禁用的 PowerShell 命令：

```
$aud = Get-SPUsageDefinition | where {$_.Name -like "Analytics*"}
$aud | fl
$prud = Get-SPUsageDefinition | where {$_.Name -like "Page Requests"}
$prud | fl
```

确定问题后，他编写了以下脚本来启用它们，然后通过回收计时器重新启动了 SharePoint 计时器。

# SharePoint 使用情况报告与事件 ID 故障排除

## 修复 SharePoint 2013 使用情况报告无数据问题

要阅读首次分享此代码的完整博客文章，请查看他的博客文章：[`https://briantjackett.com/2013/08/26/powershell-script-to-workaround-no-data-in-sharepoint-2013-usage-reports/`](https://briantjackett.com/2013/08/26/powershell-script-to-workaround-no-data-in-sharepoint-2013-usage-reports/)，然后记得回收计时器，如下所示：

```powershell
Get-SPTimerJob job-timer-recycle | Start-SPTimerJob
```

重置计时器作业后，只需等待 24 小时，使用情况报告就会再次显示数据，而不再显示零。最后，我想引用 Daniel Kloyber 另一篇关于使用情况日志的优秀文章中的一句话来结束本讨论：“使用情况分析报告背后的整个平台是可扩展的。开箱即用的代码并非旨在涵盖所有使用情况报告场景。对于更特殊的报告需求，我建议开发一个包含 `SPUsageReceiver` 和事件自定义使用情况定义的自定义解决方案。此外，我想再次发出警告，更改不同分析的设置将导致引擎失败。不要更改你不理解的设置。”

您可以在 [`https://blogs.msdn.microsoft.com/spblog/2014/04/03/sharepoint-2013-usage-analytics-the-story/`](https://blogs.msdn.microsoft.com/spblog/2014/04/03/sharepoint-2013-usage-analytics-the-story/) 阅读比本章更详细的完整文章。

## 事件 ID 7043：控制模板加载失败

再次切换话题，如果您在应用程序日志中遇到事件 ID 7043，它看起来会像这样：

```
事件类型: 错误
事件源: SharePoint Foundation
事件类别: 无
事件 ID: 7043
计算机: SERVERNAME
描述: 加载控制模板文件 /_controltemplates/TaxonomyPicker.ascx 失败: 无法从程序集 'Microsoft.SharePoint.Portal, Version=14.0.0.0, Culture=neutral, PublicKeyToken=71e9bce111e9429c' 加载类型 'Microsoft.SharePoint.Portal.WebControls.TaxonomyPicker'。
```

此错误的原因是控制模板文件夹中的控制模板过时。根据 Microsoft 的说法，要修复此错误，请执行以下步骤：

*   导航到 `/14/TEMPLATE/ControlTemplates/TaxonomyPicker.ascx` 用户控件

*   在文本编辑器中打开用户控件，并找到第一行

*   找到字符串 `，`，并将其替换为逗号 `,`（不含引号）。

*   保存用户控件

这是一个相当简单的修复，对吧？只需将 `，` 替换为 `,`（不包括引号）。非常酷！完整的 TechNet 参考位于 [`https://support.microsoft.com/kb/2481844/`](https://support.microsoft.com/kb/2481844/)。

## 事件 ID 17806：SSPI 握手失败

事件 ID 17806，SSPI 握手失败，错误代码 `0x80090311`，当 SQL 服务器上未禁用 `disableLoopbackcheck` 时会发生此错误。只需打开注册表并将 `disableLoopbackcheck` 的值设置为 1。你也可以使用 PowerShell 来检查它是否已启用：

```powershell
Get-Item -Path Registry::HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Lsa | Get-ItemProperty -name DisableLoopbackCheck
```

如果该命令报错，只需在 `HKLM\SYSTEM\CurrentControlSet\Control\Lsa` 下创建一个 DWORD (32 位) 值，并将其命名为 `DisableLoopbackCheck`，这应该就能解决你的问题。

## 事件 ID 22 和 234：用户配置文件服务证书问题

事件 ID 22 和 234 是相关的，它们与用户配置文件服务每天创建证书有关。这两个事件 ID 中编号较高的事件所面临的情况是：用户配置文件服务运行正常，但它每天都会尝试在服务器的证书存储中创建证书。这会导致日志记录类似以下内容，告诉我们无法创建证书并且存在错误。

```
ILM 证书无法创建：netsh http 错误：netsh http add urlacl url=http://+:5725/ user=Domain\spfarm sddl=D:(A;;GA;;;S-1-5-21-2972807998-902629894-2323022004-1104)
```

然后出现事件 ID 22，它报告 Forefront Identity Management 服务无法连接到 SQL 数据库服务器。这有点令人担忧，也可能让人困惑，尤其是当连接本身正常时。这两个错误的根本原因都是执行了包含用户配置文件服务应用程序的 SharePoint 备份。可以通过从证书存储中删除新证书来解决这些错误。

**注意**

不过，删除正确的证书非常重要。请务必检查所有证书，并查看“详细信息”选项卡上的“有效期起始于”字段，以确保保留最旧的证书。

删除新证书后，应运行一次完整的用户配置文件导入。此外，如果你已设置 MySites，则应导航到一个 MySite。关于用户配置文件服务的一个常见误解是认为它需要一个 MySite Web 应用程序，但事实绝非如此。不过，在使用 AutoSPInstaller 创建 SharePoint 时，可能会发生一件事：如果你允许 AutoSPInstaller 创建 MySite Web 应用程序，然后在创建该 Web 应用程序后将其删除，那么 MySite Web 应用程序的 URL 就会在用户配置文件服务中成为孤立项。

当你处于已删除 MySite Web 应用程序的情况时（可能是因为你不想要 MySites，但需要用户配置文件元数据），你无法通过管理中心网站从用户配置文件服务中删除此条目。但是，你可以使用 PowerShell 将其删除。

以下是从用户配置文件 MySite 设置中删除孤立的 MySite 主机 URL 的 PowerShell 命令。此命令由一位 Racker 同事 Ryan Holderread 提供：

```
$site = get-spsite 
$context = Get-SpServiceContext $site
$profileManager = New-Object Microsoft.Office.Server.UserProfiles.UserProfileManager($context)
$profileManager.MySiteHostUrl = ""
```

运行该 PowerShell 命令后，应确保同步仍在运行，并可能需要重新启动同步。我们在第 2 章中介绍了如何启动用户配置文件同步，所以这里无需赘述。关于用户配置文件服务，还有很多内容我没有涉及，也不会在一章中全部涵盖，但还有一些关于用户配置文件服务的事情我们需要讨论。

首先，我们来讨论一下用户显示名称在网站集上显示不正确的问题。发生这种情况时，用户帐户已在 Active Directory 中更新，甚至在用户配置文件服务应用程序中也正确显示，但在网站集级别，它仍然显示旧名称。希望 Active Directory 中发生的名称更改不涉及创建全新的帐户。我们可以处理新帐户，但处理现有帐户中的重命名要容易得多。

早在 2007 年，SharePoint 允许你直接从网站设置中访问“所有人员”组。但是，随着 SharePoint 2010 及之后所有版本的出现，该组被隐藏了。隐藏该组的主要原因是，从该组中删除用户会有效地将其从网站内的所有 SharePoint 组、列表和库中删除。意外执行此操作可能会带来半创伤性的体验。这就是为什么在从“所有人员”组中删除用户帐户之前，你需要枚举他们有权访问的所有位置，以便在需要时可以将他们的用户帐户恢复。表 8-1 显示了如何访问隐藏列表。

表 8-1. 访问隐藏的用户列表

| SharePoint 版本 | 如何访问隐藏的用户列表（追加到网站集 URL） |
| :--- | :--- |
| 2007 | `/_layouts/people.aspx?MembershipGroupId=0&FilterField1=ContentType&FilterValue1=Person` |
| 2010 | `/_layouts/people.aspx?MembershipGroupId=0` |
| 2013 | `/_layouts/15/people.aspx?MembershipGroupId=0` |
| 2016/2019 | `/_layouts/16/people.aspx?MembershipGroupId=0` |

你可以尝试通过 PowerShell 强制 SharePoint 更新用户表中的信息，从而无需从所有用户中删除该用户即可解决问题。以下是需要使用的命令，它们仅更新名称、显示名称和电子邮件字段。它们不会影响你可能已更改的职务、部门或任何其他字段：

```
$login= "i:0#.w|contoso\TestUser1"
$site= "http://intranet.contoso.com/sites/abcsite"
Set-SPUser -Identity $login -web $site -SyncFromAD
```

如果用户帐户已从 Active Directory 中删除然后重新创建，这通常会导致所谓的 SID 不匹配。修复方法可以简单到运行以下 PowerShell 命令：

```
$user = Get-SPUser -Web "http://mysite.domain.com/personal/username" -Identity "i:0#.w|domain\username"
Move-SPUser -Identity $user -NewAlias "i:0#.w|domain\username" -IgnoreSID
```

然后对该用户有权访问的每个网站运行该命令。如果有人错误地从 Active Directory 中删除了用户，然后在 SharePoint 不知情的情况下在 Active Directory 中重新创建了该用户，然后同一个管理员更加疯狂地尝试将用户配置文件服务与 Active Directory 同步，那么是时候对用户配置文件进行一次“前额叶切除术”了。此时，需要删除用户配置文件帐户以及该用户的所有权限。

要解决这种情况，请通过从所有网站集的隐藏列表中删除该用户来将其从 SharePoint 中完全移除，然后从用户配置文件服务应用程序中删除该用户配置文件。在用户完全从 SharePoint 中消失后，继续运行一次完整的用户配置文件同步。但是，在用户帐户被完全删除之前，不要运行同步。进行完整配置文件同步的原因是，使用 Active Directory 安全组进行权限控制的 SharePoint 列表和库会从用户配置文件服务获取此组信息。这可以减少与 Active Directory 的通信开销。

此操作顺序之所以重要，是因为“如果用户配置文件及该用户的相关组成员身份未同步，SharePoint Server 2013 可能会错误地拒绝对给定资源的访问。”以下是 TechNet 参考文档：[`https://technet.microsoft.com/en-us/library/jj729797.aspx`](https://technet.microsoft.com/en-us/library/jj729797.aspx)。这不适用于 2010 版本，因为 SharePoint 2010 仍会检查 Active Directory 中的 AD 组成员身份；而在 2013 和 2016 版本中，同步完成后不再检查 SharePoint Active Directory。

在 2010 及更早版本中遇到 SID 不匹配时，通常即使不进行用户配置文件同步也能应付过去，但我仍然建议执行同步，以防其他任何内容发生变化。用户配置文件服务存储了大量关于用户的元数据，并且根据你配置用于拉取数据的帐户的方式，它甚至可以将这些数据写入 Active Directory，或者在写入场景下将数据推送至 Active Directory。

多值字符串将其数据存储在服务器场中的托管元数据服务中。如果托管元数据服务配置不正确，你很可能会看到异常行为，例如用户配置文件似乎无法保留对多值字符串字段的更新。解决方法是：为多值字符串值配置托管元数据术语集，并在托管元数据服务应用程序代理上配置服务连接，使其选中“此服务应用程序是列特定术语集的默认存储位置”选项。另外，作为附带说明（与用户配置文件服务无关），如果你的环境配置了内容类型中心，你还需要勾选“将内容类型库的更新内容类型发布推送到子网站和列表”复选框，以便更改内容能够复制。在“管理服务应用程序”页面上，单击托管元数据代理。

通常情况下，你甚至不必担心托管元数据服务应用程序是否为默认存储位置，因为在创建用户配置文件服务应用程序 (UPA) 时，UPA 会看到托管元数据服务应用程序并自动选择它。不过，在重新创建或迁移托管元数据服务应用程序的情况下，你可能需要进行我刚才提到的更改。

关于从 Active Directory 同步用户图片的用户配置文件服务应用程序，另一件需要记住的事情是：在用户导入后需要生成缩略图。PowerShell 再次成为救星。在执行完整的用户配置文件同步后，运行以下 PowerShell 命令以立即创建用户照片。

```
Update-SPProfilePhotoStore -CreateThumbnailsForImportedPhotos 1 -MySiteHostLocation 
```

如果你的用户报告说 MySite 无法创建，你应该检查计时器作业“MySite 实例化交互请求队列”是否已在已建立 MySite 主机的 Web 应用程序中排队。在对这个过程进行故障排除时，你可以在名为“个人网站实例化”的 ULS 类别中找到关于计时器作业的信息。通过在网站创建期间搜索该 ULS 类别，你将找到有助于对 Web 应用程序的 MySite 创建进行故障排除的信息。问题可能是一个登录名被错误地更改了。基本上，每当之前正常工作的东西停止工作时，你都需要问这些问题：“发生了什么变化？”以及“正在发生什么？”

提示：如果你想更深入地了解这一点，请查看 Wictor Wilen 的这篇文章：[`www.wictorwilen.se/sharepoint-2013-personal-site-instantiation-queues-and-bad-throughput`](http://www.wictorwilen.se/sharepoint-2013-personal-site-instantiation-queues-and-bad-throughput)。

如果你收到一个难看的“抱歉，出现问题 – 无法处理放置消息”错误，如图 8-21 所示，已知有一些方法可以解决。

![A449972_1_En_8_Fig21_HTML.jpg](img/A449972_1_En_8_Fig21_HTML.jpg)

图 8-21.

无法处理放置消息
```

你可以做的第一件事是进行故障排除，检查用于连接 Active Directory 的帐户是否在运行 Windows 2008 R2 操作系统的服务器上拥有相应权限：对于 SharePoint 2013，需要“复制目录更改”权限；对于 SharePoint 2010，需要“复制目录更改”和“复制所有目录更改”权限。一旦你验证了这些权限已到位，你可以尝试删除同步连接并重新创建连接。如果问题仍然存在，请将同步连接中使用的帐户设为运行同步的服务器上以下本地组的成员：

*   `FIMSyncBrowse`

*   `FIMSyncJoiners`

*   `FIMSyncOperators`

*   `FIMSyncPasswordSet`

最后，确保组件服务“我的电脑”对象在 COM 安全的“启动和激活权限”的 ACL 中具有“本地启动”、“远程启动”和“远程激活”权限。你可以通过打开组件服务 (`comexp.exe`)，依次点击“组件服务”➤“计算机”➤“我的电脑”➤“COM 安全”➤“启动和激活权限”，然后添加运行 `SPTimerV4` 服务的帐户并赋予这些权限来进行设置。

如果你看到事件 ID 1001、1004 或 1015，并且问题描述提到了“PeopleILM”、`{90150000-104C-0000-1000-0000000FF1CE}` 或提到了 `Microsoft.ResourceManagement.Service.exe`，你应该将 `Network Service` 添加到本地的 `WSS_WPG` 组。将 `Network Service` 添加到 `WSS_WPG` 组后，通过运行用户配置文件同步来测试问题是否已解决。

在结束本章之前，让我们做一些练习。

### 确定最近是否部署了解决方案

本练习的目的是确定最近是否部署了解决方案。发生了什么变化？

1.  打开 SharePoint 命令行管理程序。

2.  输入 `Get-SPSolution | sort LastOperationEndTime | ft displayname, lastoperationendtime`。

### 使用 PowerShell 熟悉服务实例

本练习的目的是使用 PowerShell 熟悉服务。

有时，当服务无法停止或卡在启动状态，而你需要停止或启动该服务时，PowerShell 是你最好的选择。

1.  打开 SharePoint 命令行管理程序。

2.  输入 `get-spserviceinstance` 并按 Enter。

3.  屏幕滚动结束后，输入 `get-spserviceinstance | ft typename, ID`。

4.  现在输入 `get-spserviceinstance | ft name, ID`。

5.  查看步骤 2 中的一些输出，注意大多数名称字段都是空的。这就是我们使用 `typename` 的原因。

### 将分布式缓存服务实例化到变量中

本练习的目的是停止和启动分布式缓存服务实例。

注意 此操作应在开发或实验室环境中执行。

1.  以管理员身份打开 SharePoint 命令行管理程序。

2.  输入 `get-spserviceinstance | ft typename, ID`。

3.  输入 `get-spserviceinstance | ? {$_.typename –eq “Distributed Cache”} | ft typename, ID, status –auto`。

4.  记下步骤 3 中的 ID。

5.  输入 `$var = get-spserviceinstance –id <步骤 3 中的 ID>`。

例如，假设步骤 3 中的 ID 是 `c54d7c45-af66-43af-8c31-9a65d5db424f`，你应该输入：

`$var = get-spserviceinstance –id c54d7c45-af66-43af-8c31-9a65d5db424f`

现在你已经将分布式缓存服务实例化到 `$var` 中，你可以使用以下行对其调用 `Unprovision` 方法：`$var.Unprovision()`。

如果你选择这样做，请通过服务器上的服务或运行 `$var` 并按 Enter 来检查服务实例的状态。

现在你可以通过输入 `$var.Provision()` 来预配该服务。

如果你收到一个错误，内容为

```
    Exception calling "Provision" with "0" argument(s): "A failure occurred
    SPDistributedCacheServiceInstance::Provision() Available memory is '93' MB,
    needed memory'202' MB"
    At line:1 char:1
    + $var.Provision()
    + ∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼
    + CategoryInfo     : NotSpecified: (:) [], MethodInvocationException
    + FullyQualifiedErrorId : InvalidOperationException
```

尝试输入 `$var.Provision($true)`。

如果出现如下错误：

```
    Exception calling "Provision" with "1" argument(s): "Cannot start service
    AppFabricCachingService on computer '.'."
    At line:1 char:1
    + $var.Provision($true)
    + ∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼∼
    + CategoryInfo     : NotSpecified: (:) [], MethodInvocationException
    + FullyQualifiedErrorId : InvalidOperationException
```

6.  输入 `$var.server` 并查看返回的名称是否等于当前所在主机的名称。如果收到错误，说明 `$var.server` 返回的服务器名称很可能不等于主机名。

7.  登录到 `$var.server` 返回的服务器，并通过运行以下命令将服务实例化到一个变量中。

```
    $var = get-spserviceinstance –id 
```

8.  然后预配该服务，运行以下命令后应立即完成预配：

```
    $var.provision()
```

在本章中，我们探讨了用户配置文件同步连接、Excel Services、Office Web Apps 连接以及修补 Office Web Apps 的故障排除方法。我们研究了托管元数据术语库，并讨论了与用户配置文件服务的连接。我们探讨了 `web.config` 的修改，并使用 PowerShell 判断 `web.config` 是否被修改。除了查看 `web.config`，我们还使用 PowerShell 查询了计时器作业、日志级别和数据库。最后，使用 PowerShell 取消预配和预配服务。

在下一章中，我们将深入分析 ULS 查看器程序并了解其功能。

就像虫子撞上挡风玻璃一样，本章到此结束。

### 9. ULS 查看器

至此，我们已经回顾了基础构建、最小权限原则、文件系统更改、IIS 修改、SQL Server、搜索、命令行快捷方式、大量 PowerShell 故障排除 cmdlet、T-SQL 查询、不受支持与受支持的操作、服务应用程序、各种错误事件 ID，并且我提到了 ULS 查看器。但是，我们之前对 ULS 查看器的讨论远不及现在要深入的内容！

在本章中，我们将讨论一个很容易被认为是 SharePoint 最佳（如果不是最佳的话）故障排除工具之一。在本书的 GitHub 仓库中，我保存了两个版本的 ULS 查看器。其中一个版本（`2.0.3530.27850`）在 Windows Server 2008 及更早操作系统上表现出色，另一个版本（`16.0.3129.1000`）在 Windows Server 2012 及更高版本操作系统上表现出色。

SharePoint 统一日志记录系统 (ULS) 会将有关服务器场中服务器的信息记录到所有 SharePoint 服务器上的 ULS 日志中，这些日志是诊断问题的首选来源。ULS 日志将捕获 Windows Server 系统和应用程序日志中发生的事件 ID 信息。同时出现在 Windows 日志和 ULS 日志中的条目通常被标记为 ULS 严重级别。严重事件需要管理员关注，并应给予足够重视，以解决根本原因或确定可能的原因并排除其再次发生的可能性。

在搜索 ULS 时，您可以实时查看流，也可以查看涵盖问题发生时间段的文件。有时，您只知道用户执行了哪些操作导致了错误，然后您可以自行捕获。执行此操作时，最佳实践是在服务器场中的每台服务器上获取新的日志文件，提高日志记录的详细级别，重现问题，然后降低日志记录级别并创建新的日志文件，这样问题就被捕获在您在此过程中创建的第一组日志文件中。

如果您没有为任何日志记录类别设置自定义日志记录级别，而是使用默认的开箱即用日志记录级别，我强烈建议您利用 Russ Maxwell 创建的脚本。该脚本将执行我刚才提到的所有步骤，并将日志文件复制到一个目录中，然后您可以使用 ULS 查看器合并并查看这些文件。我在 [`http://anothersharepointblog.com/troubleshooting-an-issue`](http://anothersharepointblog.com/troubleshooting-an-issue) 上重新发布了该脚本。在重新发布的文章中，我提到您需要注意可能已设置的任何自定义跟踪严重级别，因为该脚本会将所有区域的跟踪严重级别重置为默认的开箱即用级别（即中等）。

在重现问题之前，最佳实践是在每台服务器上获取新的日志文件。这为您提供了一个清晰的起点，并让您明确无误地了解哪些日志文件包含您正在排查的问题的相关信息。使用 Russ 的脚本可以大大简化这一过程，尤其是当您的服务器场中有多台服务器时。简而言之，如果您学会善用 ULS 日志记录系统及其提供的信息，您将能够更快地解决问题。

以下是加快处理速度的另一种方法。如果您训练用户向您提供导致错误发生的精确步骤；更好的是，同时提供错误发生的时间；最重要的是，提供关联 ID，那么您就可以顺利使用 Brian Pendergrass 的脚本。该脚本不仅会合并该关联 ID 的日志文件，还会在日志合并后打开 ULS 查看器。其工作方式如下：您将 ULS 查看器可执行文件的路径赋值给名为 `$pathToULSViewer` 的变量，然后按如下方式调用脚本：

```
.\mergeULSBasedOnCorrID.ps1 "406da94e-7e50-4025-8e98-21ea3e45847f"
```

Brian 最初在 2014 年 SharePoint 大会的第 375 场会议（搜索故障排除）上向全世界分享了此脚本。您可以在 [`https://blogs.msdn.microsoft.com/sharepoint_strategery/2014/03/05/from-spc14-troubleshoot-search-session-spc375/`](https://blogs.msdn.microsoft.com/sharepoint_strategery/2014/03/05/from-spc14-troubleshoot-search-session-spc375/) 上阅读有关该脚本的更多信息，以下是该脚本的完整内容：

```
$pathToULSViewer = "D:\Toolbox\UlsViewer.exe"
if ($args[0] -ne $null) {
if ($args[1] -ne $null) {
$outputPath = $args[1]
} else {
$outputPath = Join-Path $Pwd.Path $("byCorrelation_" + $args[0] + ".log")
}
Merge-SPLogFile -Path $outputPath -overwrite -Correlation $args[0] | Out-Null
if (Test-Path $outputPath) { Invoke-Expression "$pathToULSViewer $outputPath" }
else { Write-Warning ("=== Found No Matching Events for this Correlation ===") }
} else { Write-Warning ("=== No CorrelationId Provided ===") }
```

ULS Viewer 可从微软下载，地址为 [`https://www.microsoft.com/en-us/download/details.aspx?id=44020`](https://www.microsoft.com/en-us/download/details.aspx?id=44020)。此下载版本在 Server 2012 及更高版本上运行良好。并且，在大多数情况下，它在早期版本的 Windows Server 上也能很好地运行。在当前版本打开时出现错误的情况下，我还有一个在 Server 2008 上运行良好的版本。你可以从本书的 GitHub 仓库下载与所有 Windows Server 2008 及更早版本兼容的版本。你应该下载一份并将其添加到你的工具箱中。我将所有工具保存在 OneNote 中，然后将其加载到服务器场中服务器的工具箱文件夹中。

Windows 事件查看器日志和统一日志记录系统日志是相关的，因为 Windows 日志中出现的大多数关键事件都可以通过其事件 ID 和/或其在 Windows 日志事件的 XML 数据中存在的关联活动 ID 追溯到 ULS 日志中。并非所有 Windows 事件 ID 都有关联活动 ID。应用程序和系统日志中的关键事件 ID 具有关联活动 ID，当在 ULS 日志中查询时，该 ID 将返回与关键事件相关的信息。你可以通过右键单击 Windows 事件 ID，然后选择“复制”和“将详细信息复制为文本”来获取关联活动 ID，然后将其粘贴到记事本中。

考虑此示例，此处针对此关键事件 ID 6398 显示。另外请记住，通过清除 SharePoint 配置缓存通常可以清除 6398 错误。并且，请注意描述仅给出了遇到锁定并失败的计时器作业的 ID，即 ID 77d31f86-ae62-44a0-ba76-6125171966ff。你可以看到 XML 数据提供了关联活动 ID，即 67CF079E-913A-807B-4EBF-31FF53646F94。关联活动 ID 是你在 ULS 日志中查询的 ID。这将返回比仅记录应用程序日志事件或系统日志事件的单条记录更多的记录。

```
日志名称:      Application
来源:        Microsoft-SharePoint Products-SharePoint Foundation
日期:          2017/7/22 7:53:15
事件 ID:      6398
任务类别: Timer
级别:         Critical
关键字:
用户:          CONTOSO\2013farm
计算机:      2013appw2k12.contoso.com
描述:
作业定义 Microsoft.SharePoint.Administration.SPAppStateQueryJobDefinition (ID 77d31f86-ae62-44a0-ba76-6125171966ff) 的 Execute 方法引发异常。更多信息包含在下方。
抱歉，我们似乎无法连接到 SharePoint 商店。请稍后再试。
事件 XML:

0x4000000000000000

Application
2013appw2k12.contoso.com

Microsoft.SharePoint.Administration.SPAppStateQueryJobDefinition
77d31f86-ae62-44a0-ba76-6125171966ff
抱歉，我们似乎无法连接到 SharePoint 商店。请稍后再试。

```

Windows 应用程序和系统日志中的警告和错误很可能没有关联活动 ID，但这两个事件日志中的关键事件将在其 XML 中包含这些隐藏的宝藏，你可以在搜索 ULS 时使用它们。也就是说，你可以获取该关联活动 ID，并通过在错误发生时间附近查询 ULS 文件，快速找到导致意外情况的相关事件。或者，如果你愿意，可以运行 `merge-splogfile` 并包含开始和结束时间参数。并且，根据事件发生的时间远近，你甚至可能不需要在合并日志文件中使用开始和结束时间参数。合并日志文件的好处是，你可以找到服务器场中其他服务器上任何可能相关的（如果有的话）事件。

让我们打开 ULS Viewer 并探讨其各种功能，同时讨论一个没有关联活动 ID 的事件 ID，即事件 ID 6801。

当你第一次打开 ULS Viewer 时，它看起来很像一个陌生的界面或某种奇怪的控制面板之类的东西。我们将讨论使用 ULS 查看 ULS 日志或合并日志的几种基本方法，然后我们将探索 ULS Viewer 的其他功能。要打开 ULS Viewer，你可以为其可执行文件创建快捷方式，然后双击该快捷方式运行它，或者你也可以直接通过双击下载的 .exe 文件来运行它。图 9-1 显示了 ULS Viewer 的默认视图。

![A449972_1_En_9_Fig1_HTML.jpg](img/A449972_1_En_9_Fig1_HTML.jpg)

图 9-1.

未打开任何文件的 ULS Viewer

如果你从未使用过 ULS Viewer，首先要做的是熟悉菜单栏。“文件”菜单允许你从实时流（也称为实时馈送，即日志正在被主动写入时）打开 ULS 日志。允许你在日志“实时流式传输”时打开它们的菜单选项称为“从 ULS 打开”或“从 ULS 追加”。在首次查看实时流时，我无法辨别“从 ULS 打开”和“从 ULS 追加”之间的区别，因为最终结果是你将开始看到 ULS 事件在 ULS Viewer 中滚动显示。“从 ULS 打开”和“从 ULS 追加”之间的区别在于，“从 ULS 追加”允许你获取一个你曾使用“从文件打开”或“从文件追加”打开的 ULS 日志，然后启动实时流。

例如，如果你查看图 9-2，你会立即看到几件事：

*   时间戳从 06:58 AM 到 08:06 AM 之间存在中断

*   日志记录已暂停，如果你取消暂停，它不会显示“处理完成”

*   日志位于自定义位置

*   ULS Viewer 最初打开了一个 ULS 日志

日志已暂停这一事实表明这是一个实时流，因为使用暂停图标对从文件打开或从文件追加的 ULS 日志没有影响。

![A449972_1_En_9_Fig2_HTML.jpg](img/A449972_1_En_9_Fig2_HTML.jpg)

图 9-2.

从文件打开，然后从 ULS 追加

有时，你在排查问题时，可能已经根据 Windows 应用程序事件日志中事件发生的时间打开了一个 ULS 日志，然后需要获取实时流，同时又不丢失当前位置或对当前打开的日志进行筛选的能力。

ULS 日志的命名格式为 `ServerName-YYYYMMDD-HHMM.log`。因此，如果你正在查找发生在 7:18 AM 的事件，并且你打开日志目录看到了如图 9-3 所示的日志，那么你应该打开从 06:58 AM 开始记录的日志，即 `2013APPW2K12-20170723-0658.log`。

![A449972_1_En_9_Fig3_HTML.jpg](img/A449972_1_En_9_Fig3_HTML.jpg)

图 9-3.

从文件打开

默认情况下，日志存储在配置单元内的日志记录目录中，新日志的日志间隔是每 30 分钟生成一个新日志。如果日志记录目录已从 `C:\` 驱动器移出并移到了不存放操作系统的驱动器上，有几种方法可以找到日志的位置：

*   使用 PowerShell

*   使用 ULS Viewer

*   使用管理中心

要通过管理中心查找日志，最合理的做法是点击左侧菜单（即快速启动栏）中的“监控”链接，因为日志正是用于监控和报告的。接着，如果你要查找可通过管理中心更改的 ULS 日志设置，可以点击“配置诊断日志记录”。图 9-4 显示我们已启用默认的**事件日志洪泛保护**功能。在故障排除时，可能需要关闭该功能几秒钟，然后立即重新开启，以捕获一些不同的事件以及可能不同的关联活动 ID。

![A449972_1_En_9_Fig4_HTML.jpg](img/A449972_1_En_9_Fig4_HTML.jpg)

图 9-4.

保持洪泛保护功能启用

观察图 9-4，我们可以看到其中几个类别：

*   SharePoint Foundation 搜索

*   SharePoint 门户服务器

*   SharePoint 服务器

*   SharePoint 服务器搜索

*   SharePoint 翻译服务

*   SQL Server Reporting Services

*   Visio 图形服务

*   Web 内容管理

*   Word 自动化服务

训练有素的眼睛一眼就能注意到，所有这些类别都处于默认设置状态：Windows 事件日志中记录的最低级别事件为“信息”，而 ULS（即跟踪日志）中记录的最低级别事件为“中等”。如果某个类别被修改过，它会以粗体显示，如图 9-5 中的 Visio 图形服务类别。

![A449972_1_En_9_Fig5_HTML.jpg](img/A449972_1_En_9_Fig5_HTML.jpg)

图 9-5.

如果事件日志已满，你可能只想记录警告

当你在管理 SharePoint Management Shell 会话中运行 `Clear-SPLogLevel` 时，其效果等同于从两个下拉菜单中均选择“重置为默认值”选项，并将所有设置恢复为默认级别。影响 Windows 事件日志最低级别的下拉菜单名为“要报告到事件日志的最低严重性事件”。另一个菜单则用于 ULS 或跟踪日志。既然我们开始查看此页面以找到 ULS 日志的路径，那么有必要提一下：只要满足以下条件，“路径”文本框就会显示日志的存储位置：

*   日志目录位置在场中的所有服务器上都存在

*   SharePoint 创建的本地组对此文件系统路径具有读取和写入权限

*   SharePoint 跟踪服务使用的帐户是 `WSS_WPG`、`Performance Log Users` 和 `Performance Monitor Users` 的成员

*   SharePoint 跟踪服务已启动

*   所有场服务器上 SharePoint 跟踪服务使用的帐户相同

“配置诊断日志记录”功能允许你更改日志记录的天数，并限制用于日志记录的磁盘总空间。默认情况下，只要磁盘空间允许，SharePoint 会尝试保留 14 天的跟踪日志。并且，默认磁盘空间设置为 SharePoint 会填满 C 盘，这可不是件好事，也是将日志移出操作系统驱动器的另一个原因。我们已经在第 2 章中介绍了如何使用 PowerShell 确定诊断日志的位置；但当时没有讨论如何使用 PowerShell 检查我们刚刚在图形界面中看到的设置。

要获取 ULS 日志的信息，可以使用 `Get-SPDiagnosticConfig` cmdlet，因此，要使用 PowerShell 设置 ULS 日志记录位置，最合理的做法是使用 `Set-SPDiagnosticConfig` cmdlet。实际命令如下：

```
Set-SPDiagnosticConfig –LogLocation “E:\Path to Logging Location”
```

或者，最好使用不带空格的文件夹名称：

```
Set-SPDiagnosticConfig –LogLocation E:\PathtoLoggingLocation
```

通过 `Get-SPLogLevel` 和 `Get-SPDiagnosticConfig` 这两个 cmdlet，你可以获取到管理中心 `_admin/metrics.aspx` 页面提供的所有信息，甚至更多。例如，`Get-SPDiagnosticConfig` cmdlet 会以分钟为单位提供日志记录间隔，这在一定程度上促使我们讨论如何排查日志记录的配置、权限设置和启用状态。`Get-SPLogLevel` cmdlet 会按字母顺序列出所有日志级别，你无需展开每个类别即可确定哪些子类别被修改（如果有的话）。从图 9-6 中，我们可以看到运行 `Get-SPLogLevel` 后的末尾部分，以及 `Get-SPDiagnosticConfig` 列出的信息——这些信息在图形界面中是无法获取的。

![A449972_1_En_9_Fig6_HTML.jpg](img/A449972_1_En_9_Fig6_HTML.jpg)

图 9-6.

`Get-SPLogLevel` 和 `Get-SPDiagnosticConfig`

当事件 ID 为警告或错误时，它很可能没有关联的活动 ID。如果你在 Windows 事件日志 – 应用程序日志中查看事件 ID 6801，简单的答案可能是你需要删除并重新创建用户配置文件服务应用程序的代理。事件中的描述和 XML 会提供相关文本。

```
"System.Reflection.TargetInvocationException: Exception has been thrown by the target of an invocation. ---> Microsoft.Office.Server.UserProfiles.UserProfileApplicationNotAvailableException: No User Profile Application available to service the request...."
```

你可以搜索 ULS 日志，会发现其中包含大量与用户配置文件类别相关的条目。微软已在 [`https://support.microsoft.com/en-us/help/2520394`](https://support.microsoft.com/en-us/help/2520394) 发布了相关指南。重新创建用户配置文件服务应用程序代理的步骤很简单。首先，移除损坏的代理，然后创建一个新代理。最后，将新创建的代理与任何现有的 Web 应用程序关联。

以下是用于移除用户配置文件服务应用程序代理的 PowerShell 命令：

```
$proxy = Get-SPServiceApplicationProxy | where {$_.typename -eq "User Profile Service Application Proxy"}
Remove-SPServiceApplicationProxy -Identity $proxy -confirm:$false
```

以下是用于创建用户配置文件服务应用程序代理的 PowerShell 命令：

```
$upa = Get-SPServiceApplication | where {$_.name -eq ""}
New-SPProfileServiceApplicationProxy -Name  -Uri $upa.uri.absoluteURI
```

如果你查看管理服务应用程序页面，但没有看到用户配置文件服务应用程序代理，你仍然应该运行 `get-spserviceapplicationproxy` 以确保对象模型中没有残留的孤立对象。ULS Viewer 和图形界面都不会告诉你是否存在这种情况，但 PowerShell 可以。

好了，让我们回到 ULS Viewer 的讨论。ULS Viewer 是查找日志位置的第三种方法。如果你选择“文件”，然后从 ULS 打开或从 ULS 追加，只要当前启用了日志记录，ULS Viewer 就会自动感知日志所在的位置。

注意

在排查问题时，你需要回答一系列问题，包括“这件事是什么时候发生的？”以及“是否有相关 ID？”。

一旦我们确定了包含错误发生时间段的文件，就可以在 ULS Viewer 中打开它，并根据关联的活动 ID（如果有的话）或用户截图提供的相关 ID 进行筛选。这就是为什么建议培训你的用户发送包含展开技术详细信息的“抱歉，出现问题”截图。当你处理应用程序事件日志或系统事件日志时，可以从关键事件的 XML 数据中获取相关 ID。

一旦你获得了相关 ID，就可以使用筛选图标或按 `Ctrl+M` 键来筛选日志，如图 9-7 所示。

![A449972_1_En_9_Fig7_HTML.jpg](img/A449972_1_En_9_Fig7_HTML.jpg)

图 9-7.

筛选图标

有些人倾向于根据日志中的特定字段（即关联字段）进行筛选。我曾经也是其中一员，直到后来发现，有时关联字段是空的，而我正在寻找的关联信息可能存在于消息字段或其他字段中。因此，仅凭这一点，我现在会对所有字段进行筛选，操作方式选择“包含”，值设为关联信息；同时确保粘贴到“值”字段中的关联信息不包含任何前导或尾随空格。通常，从“抱歉，出了点问题”消息中复制关联信息时，很容易带上尾随空格。所以，要小心那个尾随空格。图 9-8 展示了一位管理员正试图筛选诊断日志中带有尾随空格的关联信息。这可能会导致结果为零。

![A449972_1_En_9_Fig8_HTML.jpg](img/A449972_1_En_9_Fig8_HTML.jpg)

图 9-8.

尾随空格

导致结果为零

清除筛选器最快的方法是按下 `Ctrl+E`，或者选择“编辑” ➤ “清除筛选器”。你也可以手动在筛选窗口中点击清除，例如，如果你只需要移除一行。

了解一些 ULS 键盘快捷键有助于在 ULS 日志中快速导航，这比滚动浏览快得多。例如，在筛选之后，甚至在筛选之前，你可以使用 `Ctrl+G` 跳转到你在“转到时间”窗口中输入的时间最接近的位置。因此，如果你知道某个事件发生的时间（可能来自截图），你可以打开正确的 ULS 日志，并使用 `Ctrl+G` 定位到最接近该日期和时间的位置。图 9-9 演示了如何在此日志中查找上午 9:58 的位置。

![A449972_1_En_9_Fig9_HTML.jpg](img/A449972_1_En_9_Fig9_HTML.jpg)

图 9-9.

跳转到某个时间

人们很容易轻视“转到时间”功能，认为“或者，我直接滚动过去也行”。确实如此：你可以直接滚动过去。但我保证，学会使用 `Ctrl+G` 很快就会成为你在日志中查找条目的首选方法（请允许我使用这个双关语）。然后，在你定位到时间后，你可能找到了关联信息，也可能没有。一旦你找到了具有相同关联信息的条目，你可以使用 `Ctrl+I` 键跳转到下一个具有相同关联信息的条目。如果你在跳转到下一个条目后，想查看之前所在的条目，可以使用 `Ctrl+Shift+I` 返回到上一个关联信息。

在对某个进程进行故障排除时，你可以从日志顶部开始（无论是否已筛选），然后使用搜索功能找到该进程的第一次出现。你已经知道如何搜索，因为 ULS 查看器使用国际通用的按键组合来查找内容，同样的组合也用于记事本、Excel、众多浏览器中，无需赘言，`Ctrl+F` 可以让你在日志中找到任何你想要的内容。有时，这比运行筛选器更有趣。当你使用 `Ctrl+F` 查找文本时，请确保将其设置为搜索所有字段，如图 9-10 所示。

![A449972_1_En_9_Fig10_HTML.jpg](img/A449972_1_En_9_Fig10_HTML.jpg)

图 9-10.

`Ctrl+F` 搜索所有字段

找到你要找的内容后，你可以使用 `F3`（就像在注册表中一样）查找下一个匹配项。并且，你可以使用 `Shift+F3` 返回到之前找到的搜索实例。当你浏览日志时，如果遇到一个你认为值得回头再看，或者可能包含在给业务部门或其他管理员的报告中的条目，你应该通过按 `Ctrl+F2` 为该条目添加书签。然后，你可以使用 `F2` 在所有已添加书签的条目之间跳转，并在处理完日志后使用 `F3` 清除书签。

当你使用书签时，ULS 查看器会在已添加书签的条目的最左侧放置一个书签图标，这为你通过鼠标或键盘快捷键滚动或移动浏览日志时提供了视觉提示。另一种让条目在视觉上突出的方法是为满足特定条件的条目指定自定义格式。默认情况下，ULS 查看器具有自定义格式，对于“级别”字段等于“断言”或“严重”的任何条目，将其背景设置为鲑鱼色。还有一种默认格式，将“产品”字段等于“ULS 查看器”的条目的背景颜色设置为蓝色。你可以通过编辑格式来创建任何你想要的格式。要更改格式，请单击“格式”菜单，然后单击“编辑默认格式”。出现图 9-11 所示的屏幕后，你可以单击以添加更多列，并基于筛选器设置格式规则。然后，你可以选择将背景颜色应用于整行，或仅应用于特定字段。

![A449972_1_En_9_Fig11_HTML.jpg](img/A449972_1_En_9_Fig11_HTML.jpg)

图 9-11.

自定义格式和筛选器

当你从“格式”菜单中清除格式时，这也会清除默认格式，对我来说这似乎有悖常理，但嘿，它确实写着“清除格式”，而它所做的正是如此，包括清除默认格式。不过，你可以通过关闭 ULS 查看器并重新打开，或手动重新创建来恢复默认格式。

默认情况下，ULS 查看器会创建一个通知列表，允许你为这些级别为“严重”或“断言”的事件创建链接。你所要做的就是打开通知列表，然后单击“书签和清除”按钮。这将为所有这些条目设置书签。现在，你只需按 `F2` 跳转到第一个书签，然后按 `F2` 跳转到下一个。你可以通过“工具”菜单修改通知筛选器，添加额外的筛选器，或者更改或移除默认的通知筛选器。

如果你还记得第 7 章，我们为搜索创建了一个筛选器，使用了与搜索相关的五个关键 ULS 事件 ID，以便在爬网进行时跟踪 ULS 中的搜索活动，并跟踪一个项目被爬网然后放入索引的过程。在我们设置了图 7-4 中显示的筛选器后，我们点击了“另存为”，这使我们能够拥有自定义筛选器“搜索事件 ID”，如图 9-12 所示。

![A449972_1_En_9_Fig12_HTML.jpg](img/A449972_1_En_9_Fig12_HTML.jpg)

图 9-12.

自定义事件 ID

选择自定义事件 ID 后，我们的日志将根据设置进行筛选。并且，如果我们想要修改自定义事件 ID，我们可以按 `Ctrl+M`，点击筛选图标，或点击“编辑”，然后点击“修改筛选器”。筛选器将更改为我们的自定义筛选器，如图 9-13 所示。

![A449972_1_En_9_Fig13_HTML.jpg](img/A449972_1_En_9_Fig13_HTML.jpg)

图 9-13.

搜索事件 ID 筛选器

事件 ID 1148 是一个关键事件 ID，如果在预配安全存储服务后未生成安全存储服务密钥或密钥刷新不当，则会触发该事件。发生这种情况时，Performance Point 服务应用程序将无法保存无人参与帐户，并且当你尝试输入该帐户并保存服务应用程序时，应用程序日志中会生成事件 ID 1148，SharePoint 会在 ULS 中记录事件。

以下是你将在 ULS 日志中看到的内容：

```
01/04/2017 17:05:41.07 w3wp.exe (0x1E0C)      0x1AD0 PerformancePoint Service        PerformancePoint Services       1148    Critical      无法为服务应用程序设置无人参与服务帐户。服务预配后，安全存储服务密钥可能尚未生成或未正确刷新。错误详情：Microsoft.Office.SecureStoreService.Server.SecureStoreServiceException: 应用程序服务器没有最新的密钥。     at Microsoft.Office.SecureStoreService.Server.SecureStoreServiceApplicationProxy.ExecuteT     at Microsoft.Office.SecureStoreService.Server.SecureStoreServiceApplicationProxy.CreateApplication(Guid rawPartitionId, TargetApplication application, IList`1 applicationFields, TargetApplicationClaims applicationClaims)     at Microsoft.Office.SecureStoreService.Server.SecureStore.CreateApplication(TargetApplication application, IList`1 applicationFields, TargetApplicationClaims applicationClaims)     at Microsoft.PerformancePoint.Scorecards.Server.ManagedSharedIdentityTargetApplication.CreateTargetApp(ISecureStore sss, String friendlyName, String email, List`1 targetAppFields, TargetApplicationClaims claims)     at Microsoft.PerformancePoint.Scorecards.Server.ManagedSharedIdentityTargetApplication.CreateNewTargetApplication(String displayName, ISecureStore sss, List`1 targetAppFields, String appPoolId)     at Microsoft.PerformancePoint.Scorecards.Server.ManagedSharedIdentityTargetApplication.Provision(ISecureStore sss, String displayName, List`1 targetAppFields, Boolean preserveExistingCredentials, List`1 newCredentials, String appPoolId)       e5c9c79d-0791-d094-dbd7-65a59bfa0ec7
```

图 9-14 显示了在“抱歉，出现问题”消息中你将看到的内容。

![A449972_1_En_9_Fig14_HTML.jpg](img/A449972_1_En_9_Fig14_HTML.jpg)

图 9-14.

抱歉，出现问题

当我们从浏览器中复制完整消息（展开技术详细信息后），能够看到关联 ID 以及日期和时间，如下所示：

```
抱歉，出现问题
```

无法为服务应用程序设置无人参与服务帐户。服务预配后，安全存储服务密钥可能尚未生成或未正确刷新。

```
技术详细信息
使用 Microsoft SharePoint Foundation 解决问题。
关联 ID: e5c9c79d-0791-d094-dbd7-65a59bfa0ec7
日期和时间: 2017/1/4 下午 5:05:41

返回网站
```

如果你在互联网上搜索“抱歉，出现问题”消息中显示的文本，会发现以下内容：“无法为服务应用程序设置无人参与服务帐户。服务预配后，安全存储服务密钥可能尚未生成或未正确刷新。”你会找到许多建议创建安全存储密钥的帖子。不幸的是，在这种情况下，该步骤已经完成。安全存储服务应用程序已预配，密钥也已生成。

此案例的解决方法是，在停止安全令牌服务应用程序池后生成一个新的主密钥。以下是具体步骤。

1.  清点所有目标应用程序 ID，以便在需要时手动重新创建。

2.  在运行安全存储服务的服务器上停止安全存储服务实例。

3.  在运行安全存储服务的服务器上停止安全令牌服务应用程序池。

4.  在运行安全存储服务的服务器上启动安全令牌服务应用程序池。

5.  在运行安全存储服务的服务器上启动安全存储实例。

6.  生成主密钥并刷新密钥。

7.  根据需要，使用 GUI 中存储的信息手动重新创建目标应用程序 ID。

之前我们讨论了那些 W 问题，其中之一是事件发生的时间。如果你在合并日志文件时未返回任何结果，请尝试使用 `startTime` 和 `endTime` 参数，如下所示：

```
Merge-SPLogFile –Path  -Correlation  -startTime "mm/dd/yyyy 24HR:MM" –endTime "mm/dd/yyyy 24HR:MM"
```

例如：

```
Merge-SPLogFile –Path d:\troubleshooting\perfpoint.txt  -Correlation e5c9c79d-0791-d094-dbd7-65a59bfa0ec7 -startTime "01/04/2017 17:00" –endTime "01/04/2017 17:15"
```

越早开始故障排除越好，尤其是在合并日志文件时。默认情况下，ULS 日志（如果为日志分配了足够的磁盘空间）应保留 14 天的历史记录。这可能比 Windows 日志可用的时间要长得多，因为 Windows 日志通常不会设置为保留那么长的历史记录。

关于与 ULS 日志相关的 PowerShell，表 9-1 列出了 cmdlet 的名称、每个 cmdlet 的描述及其用途。

表 9-1.

ULS PowerShell cmdlet 及官方 Microsoft 描述和用途

| cmdlet | 描述 | 用途 |
| --- | --- | --- |
| `Get-SPDiagnosticConfig` | 检索诊断配置值。 | 诊断配置 |
| `Set-SPDiagnosticConfig` | 允许设置诊断配置值。 | 诊断配置 |
| `Get-SPLogLevel` | 返回 `IDiagnosticsLevel2` 对象或显示诊断级别列表。 | 跟踪日志和事件日志限制 |
| `Set-SPLogLevel` | 允许用户为一组类别设置跟踪和事件级别。 | 跟踪日志和事件日志限制 |
| `Clear-SPLogLevel` | 将跟踪和事件级别重置回其默认值。 | 跟踪日志和事件日志限制 |
| `New-SPLogFile` | 结束当前日志文件并启动一个新文件。 | 日志文件控制 |
| `Get-SPLogEvent` | 读取/查询 ULS 跟踪日志。 | 跟踪日志查询和筛选 |
| `Merge-SPLogFile` | 将来自所有场服务器的跟踪日志文件合并到单个文件中。 | 跟踪日志合并 |

`Get-SPLogEvent` 可以通过多种方式用于筛选 ULS 日志。如果你想查找过去一小时内场 ULS 日志中的所有意外事件，假设当前时间和日期是 2017 年 7 月 23 日下午 5:09，可以运行以下命令：

```
Get-SPLogEvent –StartTime "07/23/2017 16:09" –EndTime "07/23/2017 17:09" | ? {$_.Level –Eq "Unexpected"}
```

日期和时间采用 24 小时制，并本地化为美国格式，因此日期部分为 `MM/DD/YYYY`。在我的实验室中，该命令的结果返回了七个需要调查的条目。这些条目如图 9-15 所示。

![A449972_1_En_9_Fig15_HTML.jpg](img/A449972_1_En_9_Fig15_HTML.jpg)

图 9-15.

用于查找意外条件的 PowerShell

此时，我可以打开 ULS Viewer，确定要打开的日志文件，然后使用 `Ctrl+G` 直接定位到各个条目开始故障排除。了解意外条件发生的时间也有助于我确定在应用程序和系统事件日志中查找的位置。

现在我们已经演示了使用 ULS Viewer 工具的几种基本方法，接下来让我们谈谈它的一些其他功能。我们已经介绍了如何使用键盘快捷键和菜单在工具内进行移动。我们还介绍了大部分格式化选项，包括编辑默认格式。我应该提一下工具栏上的`智能高亮`功能，启用后，它会快速显示“消息”类别中的相似条目。这在查找趋势时最为有用，类似于`Ctrl+I`（下一个相同相关 ID）、`Ctrl+T`（下一个相同线程）和`Ctrl+P`（下一个相同进程），唯一的区别是你不能使用它跳转到相同的消息。也就是说，你只能使用智能高亮器来高亮显示相同的消息，如图 9-16 所示。

![A449972_1_En_9_Fig16_HTML.jpg](img/A449972_1_En_9_Fig16_HTML.jpg)

图 9-16. 智能高亮

ULS Viewer 的另一个功能是能够保存工作区。保存工作区会将一个带有`.ulsworkspace`扩展名的小文件保存到你选择的目录中。然后，当你打开该工作区时，它会重新打开你之前打开过的所有文件。工作区不会保存你在这些文件中可能设置的任何书签；它只保留对最后打开的各种日志文件的引用。如果我在工作日结束时需要保存工作，以便在下一个班次开始时能够返回到这些日志文件，或者将其移交给另一位 SharePoint 工程师，我会发现这个功能非常有用。

你可以在图 9-17 中看到保存工作区功能，然后加载工作区功能。图 9-17 还演示了`最近文件列表`，可以说它同样有用。使用保存的工作区而不是最近文件列表的唯一好处是，工作区不会被覆盖，而最近文件列表会循环更新。并且，在一段时间后，如果日志被截断，工作区可能会变成一个空窗口，因为工作区不保存日志的副本，只保存指向文件本身的指针。因此，当日志从日志目录中被截断时，它们也会从工作区中消失。

![A449972_1_En_9_Fig17_HTML.jpg](img/A449972_1_En_9_Fig17_HTML.jpg)

图 9-17. 文件菜单

通过单击农场图标并输入日志位置的 UNC 路径来更新农场信息后，如图 9-18 和 9-19 所示，你就可以使用“文件”菜单上的“从...打开”或“从...追加”选项。

![A449972_1_En_9_Fig18_HTML.jpg](img/A449972_1_En_9_Fig18_HTML.jpg)

图 9-18. 农场图标

图 9-19 显示了正在输入的农场信息。在此示例农场中，ULS 日志存储在服务器的 D:\ 驱动器的 SPLogs 目录中。你的农场可能将日志放在默认位置，即`C:\Program Files\Common Files\Microsoft Shared\Web Server Extensions\15\Logs`下。如果是这种情况，你只需将图 9-19 中的`d$\splogs`替换为你的日志目录路径即可。只需要服务器名称。你不需要输入 FQDN。只需输入服务器的 NetBIOS 名称并单击“添加”。输入农场中的所有服务器后，你就可以尝试为整个农场进行日志记录了。

![A449972_1_En_9_Fig19_HTML.jpg](img/A449972_1_En_9_Fig19_HTML.jpg)

图 9-19. 日志位置

当你从 ULS 查看时，这项工作是在内存中进行的。ULS Viewer 的默认设置为 120 分钟，超过该时间程序将停止日志记录。你可以通过单击“工具”菜单，然后单击“选项”并修改`实时源持续时间`来更改此设置。你还可以更改智能高亮，使其高亮显示整行，而不是默认的仅高亮显示字段。除了更改智能高亮之外，你还可以更改工具，以便在默认视图中无需单击图标即可查看关联树，如图 9-20 所示。

![A449972_1_En_9_Fig20_HTML.jpg](img/A449972_1_En_9_Fig20_HTML.jpg)

图 9-20. 关联树在操作中

关联树是一种快速按关联进行筛选的好方法。例如，假设你使用搜索键盘快捷键查找某些内容（`Ctrl+F`），然后你可以打开关联树并找到该关联，单击该关联即可快速将视图切换到该关联。树视图显示`还有一个名称选项`，你可以根据名称字段选择记录。这在排查特定页面或定时作业问题时很有帮助，但请记住，此应用筛选的依据仍然是与你所选的定时作业名称实例相关联的关联。

如果你仍在寻找一种更强大的查询日志文件的方法，那么`按此项筛选`功能就是你需要的。它允许你快速获得精细的结果。你可以根据当前 ULS Viewer 中的任何字段来限制查询。要到达图 9-21 所示的点，你只需右键单击一个条目，然后选择“按此项筛选”。

![A449972_1_En_9_Fig21_HTML.jpg](img/A449972_1_En_9_Fig21_HTML.jpg)

图 9-21. 你甚至可以更改类别

使用“按此项筛选”是一种非常快速的方法，可以根据单个类别筛选当前日志，然后在新窗口中打开它，如图 9-21 所示，有一个“在新窗口中打开”选项。当你使用“按项筛选”和“按条目限制”功能在新窗口中打开 ULS 日志时，你始终可以按`Ctrl+E`移除筛选器，然后立即回到完整的日志；因为“按条目限制”只是一个筛选器。

“窗口”菜单允许你处理已打开的各种日志文件。如果你习惯使用键盘快捷键，“窗口”菜单会告诉你所有快捷键是什么，或者你也可以直接单击菜单。我最喜欢的是`Ctrl+F4`来关闭当前页面。图 9-22 显示了“窗口”菜单和各种键盘快捷键。

![A449972_1_En_9_Fig22_HTML.jpg](img/A449972_1_En_9_Fig22_HTML.jpg)

图 9-22. 窗口菜单和切换按钮

图 9-22 还显示了四个切换按钮，允许你根据级别筛选出条目。我说“筛选出”是因为每当你单击一个切换按钮时，ULS Viewer 会创建一个筛选行，内容为“级别不等于”你切换关闭或筛选出的那个级别。例如，如果你只想查看级别为“高”的消息，你可以按图 9-23 所示设置切换。你还会在图 9-23 中看到，这设置了筛选器，使其“筛选出”其他级别。

![A449972_1_En_9_Fig23_HTML.jpg](img/A449972_1_En_9_Fig23_HTML.jpg)

图 9-23. 仅获取高消息

至此，我们已经对 ULS Viewer 有了相当深入的了解。唯一尚未讨论的部分是自解释的字体菜单和字号菜单、将日志保存为 CSV 文件的功能，以及如何在自定义过滤器中删除单行。考虑一下通过移除 VerboseEX、Verbose 和 Medium 日志条目所创建的过滤器。假设你无法直接点击显示 Medium，或者你想从过滤器中删除一行。执行此操作的步骤如图 9-24 所示。

![A449972_1_En_9_Fig24_HTML.jpg](img/A449972_1_En_9_Fig24_HTML.jpg)

图 9-24. 修改过滤器

在过滤器图标处，你可以通过高亮行、右键单击，然后选择“删除行”或“插入行”来修改过滤器。如果你想删除过滤器，只需使用键盘快捷键`Ctrl+E`一次性移除所有行。

ULS 日志为我们提供了可在 Bing 或 Google 中使用的搜索词，以期找到问题的解决方案。事件日志也为我们提供了可在 ULS 日志、Bing 和 Google 中使用的搜索词。有时搜索时，少即是多，因此如果你排除时间戳、服务器名称，只保留进程、线程、产品、类别、事件 ID、级别和消息，你可能会得到更好的结果。其他可以尝试的方法是进一步精简，也许只搜索事件 ID、级别和消息。

在本章接近尾声时，主要的收获是理解 Windows 事件日志中的关键事件与 ULS 日志之间存在联系。Windows 事件有一个关联活动 ID，并且该关联 ID 通常可以在 ULS 诊断日志中追溯到。了解如何使用 PowerShell 将日志详细级别更改为 VerboseEx 非常重要，通过运行

```
Set-SPLogLevel –TraceSeverity VerboseEx
```

并且，了解如何创建一个干净的起点来开始故障排除，这些都至关重要。

## 使用合并日志文件和 ULS Viewer 追踪关联 ID

本练习的目的是了解如何在不损害 SharePoint 环境的情况下使用本章中的概念。

1.  在你的 SharePoint 站点上打开“所有网站内容”页面。

2.  将`viewlsts.aspx`更改为`viewlists.aspx`，然后按 Enter 键。

以下截图演示了步骤 2。

![A449972_1_En_9_Figa_HTML.jpg](img/A449972_1_En_9_Figa_HTML.jpg)

3.  当出现“抱歉，出现问题”消息时，单击“技术详细信息”。

以下截图显示了该消息在默认状态下的样子，没有关联 ID。

![A449972_1_En_9_Figb_HTML.jpg](img/A449972_1_En_9_Figb_HTML.jpg)

以下截图显示了显示技术详细信息的消息。我们可以在下一步中使用该关联 ID。

![A449972_1_En_9_Figc_HTML.jpg](img/A449972_1_En_9_Figc_HTML.jpg)

4. 打开 SharePoint 命令行管理程序并运行以下命令，将关联 ID 替换为浏览器中显示的那个。为输出文件选择你想要的路径。

```
Merge-SPLogFile –Correlation 0d7a089e-319b-807b-4ebf-30c630449114 –Path d:\PathToSaveFile\troubleshootingSharepoint.txt
```

输入命令后，`Merge-SPLogFile` 进程将启动。你只需等待计时器作业运行。将出现以下截图中显示的图像。完成后，PowerShell 将返回一个新行。

![A449972_1_En_9_Figd_HTML.jpg](img/A449972_1_En_9_Figd_HTML.jpg)

5. 现在日志文件已生成，打开 ULS Viewer。

6. 选择“文件” ➤ “从文件打开”。导航到你在步骤 4 中使用的目录并打开该文件。

请注意，级别为 Medium 的条目，位于级别为 Unexpected 的条目正上方，显示该页面不存在。Unexpected 级别的条目是 Medium 行的另一个版本。实际上，这就是我所说的 SharePoint 机器人语言：“访问 `/_layouts/15/viewlists.aspx` 时出现应用程序错误，错误=文件 ‘`/_layouts/15/viewlists.aspx`’ 不存在。”我的意思是，谁会那样说话？没人会，因为那是机器人语言！而这正是你在对 SharePoint 进行故障排除时要寻找的。你要学会理解机器人（即 SharePoint）试图表达什么。以下截图显示了我所指的行。

![A449972_1_En_9_Fige_HTML.jpg](img/A449972_1_En_9_Fige_HTML.jpg)

现在，让我们看看如果从浏览器中复制关联 ID 并对其进行过滤会发生什么。

7. 像我在以下截图中那样高亮你的关联 ID，并将其粘贴到 ULS Viewer 中。

![A449972_1_En_9_Figf_HTML.jpg](img/A449972_1_En_9_Figf_HTML.jpg)

8. 按 `Ctrl+M` 打开过滤器。选择所有字段，双击值字段，然后粘贴关联 ID。然后，为了看看如果不删除尾随空格会发生什么，单击“确定”。

以下截图演示了带有尾随空格的关联 ID，如果不小心，很容易将其复制到 ULS Viewer 中。

![A449972_1_En_9_Figg_HTML.jpg](img/A449972_1_En_9_Figg_HTML.jpg)

如果你有尾随空格，你会看到 ULS Viewer 中的所有结果都消失了。这是因为合并日志文件中的所有结果都包含该关联 ID。

9. 现在按 `Ctrl+M`，编辑尾随空格，然后单击“确定”。所有结果都会返回。

希望本章能为你增添一些新的技巧，丰富你的 ULS Viewer 技能。关于 Windows 事件日志和 ULS 日志在关键、错误和警告事件方面的联系，是本章值得你记住的内容。关键事件 ID 中的关联活动 ID 将成为故障排除时的快速切入点，但希望你不需要用到这个建议。

下一章我们将研究一些用于检查网络流量、文件系统访问问题、页面加载时间和 IIS 日志的工具。

## 10. 工具：网络数据包工具和页面性能

在第 5 章中，我谈到了使用 `telnet` 检查即将成为 SharePoint 服务器的服务器与 SQL 服务器之间的端口是否打开，但我们只讨论了如何添加和删除 `telnet`，没有深入探讨。第 6 章在表 6-1 中列出了 SharePoint 使用的端口。我提到 `telnet` 可用于测试所有端口上的通信，并且你可以通过 `ping` 来检查服务器是否能在你的服务器场中找到彼此。

在第 7 章中，我们简要了解了微软 sysinternals 网站上 Mark Russinovich 开发的 Process Explorer 工具。我们使用 Process Explorer 更深入地了解了 SharePoint Search 启动的节点控制器进程。在本章中，我们将探讨 Process Explorer 及其好搭档 Process Monitor，讨论这两个出色的工具如何用于故障排除。在深入介绍这两个工具之前，我们先来看几个用于排查网络通信和页面性能问题的工具。

在本章中，当我们查看各种工具时，我们将阐明这些工具在故障排除中的应用。我们将研究各种工具的关键部分。我们不会涵盖每个工具的每一个菜单项，但到本章结束时，你将看到使用每个工具排查问题的方法。

除了验证两台机器能否相互通信之外，我们其实并未过多讨论如何对网络通信进行故障排除。在本章中，我们将介绍一些可用于排查通信问题的工具。我们将学习如何检查数据包、排查页面性能问题以及分析 IIS 日志。最棒的是，所有这些工具都可以免费下载和部署！

### Wireshark

导航至 [`https://www.wireshark.org/download.html`](https://www.wireshark.org/download.html) 下载与您操作系统匹配的 Wireshark 版本。在使用 Wireshark 对 SharePoint 进行故障排除时，我倾向于将 Wireshark 安装在服务器场中的其中一台服务器上。在将 Wireshark 下载到您的服务器场之前，请先阅读 [`https://www.wireshark.org/export.html`](https://www.wireshark.org/export.html) ，确保您不会因此立刻被投入监狱。显然，过去或现在可能仍有一些国家/地区禁止使用这个出色的工具。如果您不确定所在国家/地区是否允许使用，则应谨慎行事，仅阅读相关介绍即可。换句话说，本文不以任何方式授予任何特殊豁免。

下载您选择的可执行文件后，双击它并一路点击“下一步”直至安装完成。如果您希望能够捕获 USB 密钥的流量，请确保在安装过程中选择 USBPcap 选项。安装完成后，打开 Wireshark，您将看到类似图 10-1 所示的界面（请注意：此截图来自一台启动了家庭实验室的笔记本电脑，因此会有一些奇怪的连接，我希望您的 SharePoint 服务器上不会出现这些连接）。

![A449972_1_En_10_Fig1_HTML.jpg](img/A449972_1_En_10_Fig1_HTML.jpg)

图 10-1. 准备加载或捕获

图 10-1 显示 Wireshark 已准备好加载 `.pcap` 文件或开始新的捕获。如果您曾经使用过 Wireshark，那么您已经知道蓝色的鲨鱼鳍表示捕获尚未开始。当捕获正在进行时，蓝色的鲨鱼鳍会变为灰色，灰色的鲨鱼鳍会亮起绿色，而停止按钮则会亮起红色。如图 10-2 所示，一旦捕获开始，您就无法修改捕获过滤器。与捕获过滤器不同，您可以在捕获期间应用和修改显示过滤器。

![A449972_1_En_10_Fig2_HTML.jpg](img/A449972_1_En_10_Fig2_HTML.jpg)

图 10-2. 捕获正在进行中

停止捕获后，您可以保存捕获文件。如果您在保存当前捕获文件之前选择开始另一个捕获，Wireshark 会提示您保存捕获文件或重新开始，选择权在您手中。除了需要请其他人审查捕获文件，或者可能想在一段时间后查看捕获文件之外，我真的想不出保存它的理由。保存后，您可以通过“文件”菜单上的“打开最近的”菜单重新打开它。打开文件后，您可以通过输入 `ip.src==77.234.44.34`（其中 `77.234.44.34` 是服务器的实际 IP 地址），然后单击“应用”按钮，来应用过滤器以查看源自某个源 IP 的流量。此按钮看起来像一个指向右方的箭头。它显示在带有显示过滤器栏的图 10-3 中。

![A449972_1_En_10_Fig3_HTML.jpg](img/A449972_1_En_10_Fig3_HTML.jpg)

图 10-3. 显示过滤器

使用 Wireshark 排查通信问题时，您需要去除干扰信息。换句话说，Wireshark 会捕获当前网络上正在进行的所有通信，而您需要查看相关的数据包，并剔除不相关的数据包。当然，能够回溯所有已发生的通信总是好的，这也是建议不使用捕获过滤器的唯一原因。当您知道要捕获的流量类型时，或者换句话说，当您知道要排除哪些流量时，捕获过滤器非常有用。如果您打算让追踪长时间运行，则绝对应该使用捕获过滤器，以便保持捕获文件较小并减少工作量。

当您决定不使用捕获过滤器时，可以使用显示过滤器来剔除不相关的数据包，并且可以在捕获完成后更改您认为哪些数据包是不相关的。如果您使用了捕获过滤器，那么您已经排除了这些数据包，并且无法再将它们视为相关数据包。

由于存在 Active Directory 域的网络中流量很大，您可以使用以下显示过滤器快速将其从视图中排除：`!(arp or dns or icmp)`。您也可能决定只想查看 TCP 或 UDP，在这种情况下，您可以输入 `tcp` 或 `udp`。如果这样做，您可能会注意到您也看到了一些 dhcpv6 流量，您可以输入 `!(dhcpv6)&& tcp or udp`（不含引号），Wireshark 会将显示过滤器栏高亮显示为黄色，因为此语法可能会返回意外结果，并且如果您注意到底部的工具提示，它会建议您最好这样输入以包含括号：`!(dhcpv6) && (tcp or udp)`。一旦您以这种方式输入显示过滤器，您会注意到显示过滤器工具栏上的指示灯变为绿色，表明您拥有一个有效的过滤器。

了解 SharePoint 在您正在排查的任何问题上所使用的端口非常有帮助。第 6 章的表格 6-1 列出了 SharePoint 使用的端口。表格 10-1 列出了一些过滤方法。

表 10-1.

| 显示过滤器 | 期望结果 | 过滤器 |
| --- | --- | --- |
| 按源 IP 过滤 | ip.src == xxx.xxx.xxx.xxx |
| 按目标 IP 过滤 | ip.dst == xxx.xxx.xxx.xxx |
| 按 TCP 端口过滤 | tcp.port == 443 |
| 按 UDP 端口过滤 | ucp.port == 53 |
| 查找正在寻找网站的应用程序 | http.requests |
| 查找 HTTP 响应代码 404 | http.response==404 |
| 查找 HTTP 响应代码 404 或 401 | http.response==404&#124;&#124;http.response==401 |
| 排除此协议并包含此端口或彼端口 | !(Protocol Name) && (tcp.port == 443 &#124;&#124; tcp.port == 1443) |
| 除来自或发往此 IP 的流量之外的所有流量 | !(ip.addr == xxx.xxx.xxx.xxx) |
| 查找数据包丢失 | tcp.analysis.flags |

表 10-1 并未涵盖显示过滤器的所有功能。Wireshark 博客 [`https://wiki.wireshark.org/DisplayFilters`](https://wiki.wireshark.org/DisplayFilters) 上有更多示例。表 10-2 显示了可在捕获过滤器和显示过滤器中使用的各种运算符。

表 10-2.

| 过滤器运算符 | 期望结果 | 运算符 |
| --- | --- | --- |
| 与 | && |
| 等于 | == |
| 或 | &#124;&#124; |
| 与 | And |
| 等于 | Eq |
| 或 | Or |
| 不等于 | != |
| 大于 | > |
| 大于或等于 | >= |
| 小于 | < |
| 小于或等于 | <= |

当 SharePoint 加载或抛出错误时，Wireshark 可以揭示问题所在，而你需要知道如何进行过滤。这篇 Wireshark 博客文章对比较运算符有更详细的介绍（ [`https://www.wireshark.org/docs/man-pages/wireshark-filter.html`](https://www.wireshark.org/docs/man-pages/wireshark-filter.html) ）。在应用捕获过滤器时，请确保你知道要排除哪些类型的流量。

在捕获了一些跟踪数据之后，以及在应用显示过滤器之前或之后，你应该检查所有机器是否都出现在你的捕获中。点击 **Statistics** 菜单 ➤ **Endpoints**。你会看到按媒体访问控制（MAC）地址列出的端点，如图 10-4 所示。

![A449972_1_En_10_Fig4_HTML.jpg](img/A449972_1_En_10_Fig4_HTML.jpg)

**图 10-4.** MAC 地址

如果你勾选 **Name Resolution** 复选框，如图 10-4 所示，Wireshark 会自动将前六位数字转换为端点设备的制造商名称，这有助于故障排除。如果你点击 **IPv4** 选项卡，你会看到捕获中的所有设备按其 IP 地址列出，这让你知道你是否看到了场中的所有服务器，前提是你知道场中服务器的 IP 地址。**Copy** 按钮允许你将任何给定选项卡中的所有端点复制到 CSV 或 YAML 格式。**Endpoints** 下拉菜单会打开一个浏览器，显示网络中所有可映射的设备。**Close** 按钮会关闭你的计算机，而 **Help** 按钮会让你的鼠标神奇地变成一只猫。不，开个玩笑，现在你知道为什么我不是喜剧演员了。**Close** 按钮名副其实，它会关闭 Endpoints 窗口，而 **Help** 按钮会打开 Wireshark 博客的 Endpoints 页面，网址为 [`https://www.wireshark.org/docs/wsug_html_chunked/ChStatEndpoints.html`](https://www.wireshark.org/docs/wsug_html_chunked/ChStatEndpoints.html) 。

如果你查看 **Statistics** 菜单下的 **Conversations** 菜单，会打开一个窗口，显示所有相互通信的机器。这是在 SharePoint 环境中快速筛选出仅 TCP 或 TCP 和 UDP 流量的一种方法。窗口打开后，点击 **Conversation Types** 按钮，然后更改选择，使其仅选中 TCP，或 TCP 和 UDP。这将显示 TCP 和 UDP 端口上的通信，这本质上与读取 TCP 或 UDP 的显示过滤器相同，唯一的区别在于显示方式。当你正在寻找 SharePoint 通信发生的位置时，这是一个很好的方法。

**注意**

Wireshark 博客 [`https://wiki.wireshark.org/FrontPage`](https://wiki.wireshark.org/FrontPage) 提供了大量额外信息。

**Fiddler**

另一个你需要熟悉的工具是 Fiddler。Fiddler 使用中间人方法来检查网络中传输的数据包。Fiddler 的安装与 Wireshark 一样简单，过程也类似：下载可执行文件，然后一路点击“下一步”即可完成。然后打开 Fiddler。这是下载页面的链接：[`www.telerik.com/fiddler`](http://www.telerik.com/fiddler) 。关于 Wireshark 使用的相同规则也适用于 Fiddler，这涉及到你的公司，可能还有你的国家。请确保你被批准使用它；这里不暗示任何特殊权利。

与 Wireshark 类似，Fiddler 会捕获来自和发往你的 PC 或服务器的所有流量。与 Wireshark 不同的是，Fiddler 会立即开始捕获这些流量。图 10-5 显示了 Fiddler 正在立即捕获。你可以快速停止捕获，然后点击 **Edit** ➤ **Remove** ➤ **All Sessions** 来清除屏幕。图 10-5 显示了停止捕获的位置，只需点击 **Capturing** 按钮即可。

![A449972_1_En_10_Fig5_HTML.jpg](img/A449972_1_En_10_Fig5_HTML.jpg)

**图 10-5.** 正在捕获

在对你的机器和服务器之间的 SharePoint 页面解析进行故障排除时，将 Fiddler 安装在你的工作站上，而不是 SharePoint 服务器上，效果最好，因为有时 Fiddler 用于检查流量的中间人方法可能会对 SharePoint 造成干扰。在使用 IE 浏览器（而非 Firefox 或 Chrome）时，Fiddler 在 SharePoint 故障排除中也表现最佳。基本上，任何 SharePoint 功能都可以这样说，即，在尝试使用 Google Chrome 或 Mozilla Firefox 之前，始终先在 Microsoft 的 Internet Explorer 中尝试。

可以通过将 Fiddler 配置为 SharePoint 搜索的代理服务器，来使用 Fiddler 检查搜索爬网相关的流量。为此，你需要在运行爬网组件的服务器上安装 Fiddler，然后打开 Fiddler 时，需要使用用于爬网内容的相同身份来运行 Fiddler。默认情况下，Fiddler 监听端口 `8888`，你可以通过查看 `Tools` 菜单，然后查看 `Options` 菜单上的 `Connections` 选项卡来验证这一点，如图 10-6 所示。

![A449972_1_En_10_Fig6_HTML.jpg](img/A449972_1_En_10_Fig6_HTML.jpg)

**图 10-6.** `Tools`, `Options`, `Connections`

在确认 Fiddler 不会监听任何 SharePoint 端口后，你就可以使用爬网身份运行 Fiddler 了。只需按住 `Ctrl` 和 `Shift` 键，然后右键单击 Fiddler 可执行文件或指向 Fiddler 可执行文件的链接，并选择“以其他用户身份运行”。需要修改搜索以使用特定的代理服务器和端口。该代理服务器将是本地主机；因为你已将 Fiddler 安装在运行爬网组件的服务器上，而端口将是 Fiddler 正在监听的端口，如图 10-6 所示。图 10-7 显示了搜索代理配置屏幕，其配置设置为使用 `localhost` 上的端口 `8888`，并且由于 Fiddler 正在监听端口 `8888`，你就可以运行完全爬网，然后使用 Fiddler 检查流量。

![A449972_1_En_10_Fig7_HTML.jpg](img/A449972_1_En_10_Fig7_HTML.jpg)

**图 10-7.** 为 Fiddler 设置的搜索代理

使用 Fiddler 完成爬网故障排除后，保留已安装的 Fiddler 不会造成任何损害，但你需要将搜索代理设置改回“无”。

关于 Fiddler 的另一个很酷的地方是，Fiddler 不像 Wireshark 那样要求你了解捕获和显示过滤器的语法。但这并不是说 Fiddler 在过滤方面没有自己的学习曲线。你可以使用 Fiddlerscript 做一些非常疯狂的事情！不幸的是，我还不会 Fiddlerscript，也无法谈论它，但有一本由 Fiddler 开发者编写的书，网址是 [`http://fiddlerbook.com/book/`](http://fiddlerbook.com/book/) 。该 URL 也可以在应用程序本身中通过 `GET\book` 菜单找到。

就过滤器而言，你可以点击 `Filters` 菜单，其中包含各种用于实时过滤捕获的选项。这些与 Wireshark 捕获过滤器非常相似，因为你需要知道要过滤掉什么。图 10-8 显示了 `Filters` 选项卡的位置。

![A449972_1_En_10_Fig8_HTML.jpg](img/A449972_1_En_10_Fig8_HTML.jpg)

**图 10-8.** 使用过滤器

在 Fiddler 中另一种很酷的过滤方法是使用 `Alt` 键和鼠标点击。一旦你有了捕获，或者在捕获过程中，你可以使用 `Alt` 键加鼠标左键的组合。然后，如果你想查看捕获中的所有图像，将鼠标放在其中一个数据包上，在 `content-type` 列中，按住 `Alt` 键，然后点击“image-jpeg”的内容类型，如图 10-9 所示。

![A449972_1_En_10_Fig9_HTML.jpg](img/A449972_1_En_10_Fig9_HTML.jpg)

**图 10-9.** 选择图像

要筛选多种内容类型，请按住 `Alt` 键，然后在 `image/jpeg` 上单击鼠标左键。在继续按住 `Alt` 键的同时，按住 `Ctrl` 键，再单击几个其他内容类型。

另一种获取所有图片的方法（可能更简单）是使用内容类型列上的列筛选器。只需右键单击该列，然后点击“搜索此列”，当“搜索内容类型”窗口弹出时，输入 `image` 并点击“确定”。

图 10-10 展示了“搜索内容类型”窗口。

![A449972_1_En_10_Fig10_HTML.jpg](img/A449972_1_En_10_Fig10_HTML.jpg)

**图 10-10.** 搜索列

> **注意**
>
> 搜索功能在所有列上都可用，只需右键单击该列并输入搜索条件。你也可以使用 `Ctrl+F` 在所有会话中进行搜索。

现在，回到你检查网络流量图片的例子。你可以使用 `Shift` 键和 `Delete` 键（`Shift+Del`）删除所有剩余的会话，或者使用 `Delete` 键删除所有图片文件。之后，如果你只是想查看与图片相关的会话，可以通过“编辑”菜单，然后点击“取消删除”来恢复已删除的会话。在将结果筛选为仅显示图片后，你可以开始查看图片的大小和元数据，这些信息可能会增加整体页面加载时间。

如果页面加载失败，使用 Fiddler，你会看到失败的位置，因为 Fiddler 会跟踪进程直到失败点，这可能会给你一些线索。然后，你可以利用提供的数据在 ULS、IIS 中搜索，或者可能在 Wireshark 中寻找某种筛选器。

Fiddler 由 Eric Lawrence 创建，后来被 Telerik 收购，所以如果你要查找关于 Fiddler 的视频，请确保在搜索中包含这些名字。

## NetMon 和 Message Analyzer

微软的 NetMon 现已弃用，但你仍然可以使用它来排查网络流量问题。它使用与 Wireshark 相同的筛选语法。NetMon 已被功能丰富的 Message Analyzer 所取代。表 10-3 列出了 NetMon 和 Message Analyzer 的下载位置。

**表 10-3.** 微软网络工具

| 工具名称 | 下载 URL |
| --- | --- |
| NetMon 3.4 | `https://www.microsoft.com/en-us/download/details.aspx?id=4865` |
| Message Analyzer | `https://www.microsoft.com/en-us/download/details.aspx?id=44226` |

> **注意**
>
> 请确保为你的操作系统安装正确的版本，很可能是 x64，除非你使用的是安腾处理器或 32 位（x86）系统。Message Analyzer 有 x64 和 x86 版本。NetMon 则三种版本都有。

当你安装 Message Analyzer 时，它会询问你是否希望进行优化；请选择“是”。是否允许 Message Analyzer 自动更新由你决定。我选择了“更新项目”，因为我知道以后可以通过“工具”->“资产管理器”->点击“脱机”按钮来关闭它。安装完 Message Analyzer 后，你可以选择运行它；你会立即注意到它会在你的屏幕上最大化显示。

如果你已经熟悉 Wireshark 的筛选功能，Message Analyzer 在捕获和显示时使用相同的语法。NetMon 3.4 在显示筛选语法方面也是如此。在 Message Analyzer 中开始新会话时，你可以将会话命名为“会话 2”以外的名称，并在图 10-11 所示的区块中输入捕获筛选器。

![A449972_1_En_10_Fig11_HTML.jpg](img/A449972_1_En_10_Fig11_HTML.jpg)

**图 10-11.** 命名你的会话和捕获筛选器

安装 Network Monitor 3.4 并启动后，如果你已经习惯了 Wireshark，你会注意到它看起来很熟悉。事实上，它看起来有点像早期 Wireshark 的“近亲”，如图 10-12 所示，该图显示你可以创建一个捕获筛选器；这非常直观。

![A449972_1_En_10_Fig12_HTML.jpg](img/A449972_1_En_10_Fig12_HTML.jpg)

**图 10-12.** 默认 NetMon 中的捕获筛选器

将图 10-12 中的 NetMon 与图 10-11 中的 Message Analyzer 进行比较，它们似乎天差地别，但实际上并没有那么大的差距。如果你使用 Message Analyzer 并且不希望使用捕获筛选器，则将筛选器留空以捕获所有数据包。你会注意到，你还可以使用 Message Analyzer 查看事件日志，甚至 SQL 以及其他选项。当你使用“新建会话”时，需要选择一个场景来启动会话。该场景会提供各种选项，如图 10-13 所示。

![A449972_1_En_10_Fig13_HTML.jpg](img/A449972_1_En_10_Fig13_HTML.jpg)

**图 10-13.** 选择你的局域网

选择局域网并点击“开始”后，新会话将开始。如果你查看图 10-12 中的 NetMon，可以看到你点击“新建捕获”，然后点击“开始”。捕获开始后，这两个工具都使用显示筛选语法，就像 Wireshark 一样。使用 Message Analyzer 快速开始跟踪的方法是直接点击“开始本地跟踪”。

> **注意**

> 微软的 Paul E. Long 在 [ `https://blogs.technet.microsoft.com/messageanalyzer/2015/07/21/message-analyzer-v1-3-vs-network-monitor-v3-4/` ](https://blogs.technet.microsoft.com/messageanalyzer/2015/07/21/message-analyzer-v1-3-vs-network-monitor-v3-4/) 上发表了一篇优秀的博客文章，讨论了 Message Analyzer 的所有新功能，并将其与 NetMon 3.4 进行了比较。

## 开发人员仪表板

SharePoint 2010 和 2013 有一个内置实用程序，管理员可以为网站集管理员启用，允许网站集管理员查看页面性能，并可能识别页面中加载缓慢的组件。开发人员仪表板是一个场范围的设置，可以使用命令行界面通过 `stsadm` 命令启用。你也可以使用 PowerShell 启用仪表板。

命令行选项如下：

*   `stsadm -o setproperty -pn developer-dashboard -pv on`

*   `stsadm -o setproperty -pn developer-dashboard -pv onDemand`

*   `stsadm -o setproperty -pn developer-dashboard -pv off`

第一个选项为网站集管理员打开仪表板，第三个选项将其关闭。第二个选项——我最喜欢的也是推荐的方式——是使其按需可用。当你在“按需”模式下启用开发人员仪表板时，用户名右侧会出现一个图标，如图 10-14 所示。

![A449972_1_En_10_Fig14_HTML.jpg](img/A449972_1_En_10_Fig14_HTML.jpg)

**图 10-14.** SharePoint 2010 中的按需模式

要使用 PowerShell 启用开发人员仪表板，你需要从管理 SharePoint Management Shell 运行以下代码行。图 10-15 展示了代码运行时的样子。

![A449972_1_En_10_Fig15_HTML.jpg](img/A449972_1_En_10_Fig15_HTML.jpg)

**图 10-15.** 典型的 PowerShell，功能强大，毫不夸张

```
$service=[Microsoft.SharePoint.Administration.SPWebService]::ContentService
$devdashsetting=$service.DeveloperDashboardSettings
$devdashsetting.DisplayLevel=[Microsoft.SharePoint.Administration.SPDeveloperDashboardLevel]::OnDemand
$devdashsetting.Update()
```

开发者仪表板是 SharePoint 中一个非常出色的故障排除工具！由于它是集成式的，因此它拥有可深入探查 ULS、IIS、SQL 和服务端点等组件的钩子。启用后，激活仪表板。然后导航到几个页面。您将在“请求”选项卡中看到它们的 URL。在您选择其中一个已发出的请求之前，您不会看到任何数据。当您选择一个请求时，如图 10-16 所示，您可以查看各个选项卡。

![A449972_1_En_10_Fig16_HTML.jpg](img/A449972_1_En_10_Fig16_HTML.jpg)

**图 10-16.** 开发者仪表板范围

在“范围”选项卡中，您可以查看页面加载的哪些组件增加了加载时间，或者可能导致超时。“ULS”选项卡会深入查看“详细”和“详细扩展”日志条目，即使日志记录未设置为“详细”或“详细扩展”也是如此。这在故障排除中也非常方便，因为您可以快速打开开发仪表板（尤其是在按需可用的情况下），并查看详细和详细扩展条目。然后，如果需要，您可以随时将日志记录级别调到最高，假设您需要查看 ULS 中的所有流量。图 10-17 显示了“ULS”选项卡为各个类别显示“详细”和“详细扩展”信息。

![A449972_1_En_10_Fig17_HTML.jpg](img/A449972_1_En_10_Fig17_HTML.jpg)

**图 10-17.** 详细和详细扩展

如果页面加载依赖于或使用服务请求，“服务调用”选项卡会显示有关该服务的信息，或者如果该请求不需要任何服务调用，则会显示“此请求期间未发生服务调用”。如果您想查看与特定页面相关的调用堆栈，请单击“SPRequests”选项卡，然后单击显示的某个链接。

最后，在使用开发者仪表板时，它会开始填满您已发出的请求，您可以单击清除图标，如图 10-18 所示。

![A449972_1_En_10_Fig18_HTML.jpg](img/A449972_1_En_10_Fig18_HTML.jpg)

**图 10-18.** 清除图标

## Webalizer

Tobias Schwarz 创建了一个非常棒的 Webalizer，可从 [`www.tobias-schwarz.net/programmierung/webalizer_guie.html`](http://www.tobias-schwarz.net/programmierung/webalizer_guie.html) 下载。您应该下载 Webalizer GUI + 可执行文件。下载后，直接双击可执行文件安装 Webalizer 图形用户界面，然后使用指向 `C:\Program Files (x86)\Webalizer\WebalizerGUI.exe` 的快捷方式或单击安装在此位置的可执行文件来打开 Webalizer。

程序打开后，修改目标目录，如图 10-19 所示。然后导航到“设置”选项卡，选择“英语”作为语言。接着单击“日志文件”选项卡，选择“IIS”作为文件类型。完成这两个步骤后，单击“选择文件”选项卡，然后单击看起来像带有绿色加号的黄色数据库的添加文件图标。

![A449972_1_En_10_Fig19_HTML.jpg](img/A449972_1_En_10_Fig19_HTML.jpg)

**图 10-19.** 修改目标目录，从设置中选择语言

单击打开文件图标后，导航到您希望使用 Webalizer 分析的任何站点的 IIS 日志位置，并选择前几天的日志文件；确保不要选择当前正在写入的文件。这实际上是这个工具唯一的缺点。图 10-20 显示了管理员即将选择一批日志。确保在选择日志时，文件已排序，以便首先分析最早的日期。换句话说，不要对文件进行排序（如图 10-20 所示），因为这将导致日志从最早的日期开始分析，而 Webalizer 可能只查看当前月份。

![A449972_1_En_10_Fig20_HTML.jpg](img/A449972_1_En_10_Fig20_HTML.jpg)

**图 10-20.** 为站点 W3SVC356961315 选择的 IIS 日志

您还记得，站点 ID 用于文件夹名称中，并且此 ID 可在 IIS 管理器中通过选择“站点”节点找到，如图 10-21 所示。

![A449972_1_En_10_Fig21_HTML.jpg](img/A449972_1_En_10_Fig21_HTML.jpg)

**图 10-21.** 站点 ID

文件加载到 Webalizer 后，默认语言从德语变为英语，日志文件类型变为 IIS，日志文件目录更改为 `C:\` 根目录以外的其他位置。继续单击“运行 Webalizer”。这将导致 Webalizer 分析文件并创建报告。图 10-22 显示了 Webalizer 正在分析一批 IIS 日志。

![A449972_1_En_10_Fig22_HTML.jpg](img/A449972_1_En_10_Fig22_HTML.jpg)

**图 10-22.** 分析日志

如果您在将文件导入 Webalizer 之前按日期升序对文件进行了排序，则输出的可用统计信息将显示所有月份，如图 10-23 所示。

![A449972_1_En_10_Fig23_HTML.jpg](img/A449972_1_En_10_Fig23_HTML.jpg)

**图 10-23.** 选择一个月份查看或查看过去 12 个月

打开其中一个报告后，您可以轻松查看其他报告。如果您注意到某些月份是德语或其他语言，则应确保已选择“清除现有历史记录”以及前面提到的所有其他选项，然后重新运行报告。图 10-24 中显示的错误报告在故障排除时可能是最有用的。

![A449972_1_En_10_Fig24_HTML.jpg](img/A449972_1_En_10_Fig24_HTML.jpg)

**图 10-24.** 错误报告

## Indihiang

与 CodePlex 上的所有工具一样，在 CodePlex 于 12 月变为只读后，此工具将在存档中可用。关于这一令人担忧事件的详细信息位于 [`https://blogs.msdn.microsoft.com/bharry/2017/03/31/shutting-down-codeplex/`](https://blogs.msdn.microsoft.com/bharry/2017/03/31/shutting-down-codeplex/)。

我下载了 Indihiang 的 32 位和 64 位版本，并将其放在本书的 GitHub 上。请确保为您的服务器操作系统安装正确的版本。安装过程是“一路下一步”式的安装。

与我们刚刚了解的 Webalizer 相比，Indihiang 工具需要的配置更少。有时，您需要先仅向 Indihiang 加载几个日志文件来试用它，然后移除该编译结果，再加载更多文件。在图 10-25 中，您可以看到 Indihiang 正在处理几个月的日志文件。这是在要求它处理一个月的文件之后。

![A449972_1_En_10_Fig25_HTML.jpg](img/A449972_1_En_10_Fig25_HTML.jpg)

图 10-25. Indihiang 正在处理数据

文件加载到工具中后，您可以单击一个选项卡，选择年份，然后生成报告。请看图 10-26。此实验室服务器报告其日志中 17.59% 的 HTTP 状态码是 401。

![A449972_1_En_10_Fig26_HTML.jpg](img/A449972_1_En_10_Fig26_HTML.jpg)

图 10-26. 大量的访问被拒绝

您可以选择“数据网格”子报告，并获取可以复制并使用 Excel 分析的详细信息。图 10-27 显示了我的测试实验室的数据网格。

![A449972_1_En_10_Fig27_HTML.jpg](img/A449972_1_En_10_Fig27_HTML.jpg)

图 10-27. 状态码

稍微回溯一下，要加载文件，请单击看起来有点像 SQL 数据库通用符号的图标，或者您可以右键单击“Web 日志文件”文件夹，选择“打开日志文件”，然后导航到日志目录。图 10-28 显示了加载文件的选项。

![A449972_1_En_10_Fig28_HTML.jpg](img/A449972_1_En_10_Fig28_HTML.jpg)

图 10-28. 加载文件很简单

Webalizer 和 Indihiang 更像是监控工具而非故障排除工具，但它们能让你快速了解环境概况，并在查找可能存在的问题时提供起点。

## SPS 场报告实用工具

SPS 场报告实用工具既可以作为可执行文件运行，也可以作为 PowerShell 脚本运行。它会生成一个 XML 文件，可以使用产品附带的样式表在任何浏览器中查看。该工具通过提供场的详细概览以及场中的所有设置，帮助你进行场的故障排除。你可以通过搜索 `SPSFarmReport.zip` 从 CodePlex 存档下载该实用工具，或者也可以在 GitHub 上找到它。在编写本文时，我将 CodePlex 上可用的副本也放到了本书的 GitHub 上。要安装它，只需解压文件并将其放置到你的 SharePoint 上。然后，运行该实用工具，进入相应的文件夹，执行可执行文件；如果在 SharePoint 2013 上使用该实用工具，则运行 PowerShell。图 10-29 显示了正在执行的 2013 版本。

![A449972_1_En_10_Fig29_HTML.jpg](img/A449972_1_En_10_Fig29_HTML.jpg)

图 10-29. 报告存储在哪里？

使用此工具的唯一问题在于要知道报告存储在哪里。自述文件说明，要找到它，你需要运行 `[Environment]::CurrentDirectory`，如图 10-29 所示。找到报告后，你需要确保将其复制，或将 `.xslt` 文件复制到同一目录，然后双击 XML 文件。

报告打开后，其中包含大量关于你的场的信息，你可以深入查看。例如，你可以通过滚动到报告底部，然后展开或取消隐藏计时器作业部分，快速找到场上所有计时器作业的计划。图 10-30 给出了一个报告示例，其中一个区域完全展开，另一个区域仅部分展开。

![A449972_1_En_10_Fig30_HTML.jpg](img/A449972_1_En_10_Fig30_HTML.jpg)

图 10-30. 计时器作业，它们何时运行？

未展开的报告如图 10-31 所示。如你所见，该报告在相对较短的时间内获取了大量信息。

![A449972_1_En_10_Fig31_HTML.jpg](img/A449972_1_En_10_Fig31_HTML.jpg)

图 10-31. 未展开的报告

## 进程监视器 (ProcMon)

ProcMon 是一个文件系统、注册表、进程和线程的实时监控工具，你可以用它来排查服务器上在文件系统和注册表级别发生的问题。与 Process Explorer 一样，Process Monitor（通常称为 ProcMon）由 Mark Russinovich 创建。Process Monitor 可以深入查看进程的调用堆栈，并找出关于文件、注册表项及其各自设置的各种信息。ProcMon 在故障排除中的用途非常广泛，该工具是你 SharePoint 故障排除工具库中的必备工具。

要安装该工具，请访问 [`https://docs.microsoft.com/en-us/sysinternals/downloads/procmon`](https://docs.microsoft.com/en-us/sysinternals/downloads/procmon)，然后直接从指向 sysinternals 实时站点的链接运行它，或者将可执行文件下载到服务器。选择权在你手中。这取决于你正在排查的问题：你的场可能没有互联网连接，或者问题与网络有关；无论哪种情况，你都需要下载。如果下载，你无需“一路下一步”即可开始使用该工具。只需双击 `.exe` 文件并单击“同意”，如图 10-32 所示。

![A449972_1_En_10_Fig32_HTML.jpg](img/A449972_1_En_10_Fig32_HTML.jpg)

图 10-32. 同意

单击“同意”后，ProcMon 将打开并立即开始捕获服务器上正在发生的文件系统、注册表和进程线程事务。你可以通过单击放大镜图标来关闭捕获，如图 10-33 所示。

![A449972_1_En_10_Fig33_HTML.jpg](img/A449972_1_En_10_Fig33_HTML.jpg)

图 10-33. 捕获开关（开或关）

你可以按 `Ctrl+E` 来停止和启动捕获。然后，如果你愿意，可以按 `Ctrl+X` 来清除捕获。这为你提供了一个干净的状态来运行捕获。清除捕获 (`Ctrl+X`) 的图标看起来像一张纸，上面有一个橡皮擦。它位于“自动滚动”图标的右侧，而“自动滚动”图标就在放大镜的右侧。你可以单击它来清除显示，然后通过单击放大镜图标或按 `Ctrl+E` 来启动捕获。之后，你应立即执行导致问题的步骤，或者换句话说，重复你正在排查的过程或操作。

另一种思考方式是，在单击 `ProcMon.exe` 后，只需执行导致问题的步骤，然后在你准备好停止捕获时按 `Ctrl+E` 或单击放大镜图标。你可以随时按 `Ctrl+E` 再次开始捕获，而不会丢失任何先前捕获的数据。在图 10-34 中，我通过单击其图标或按 `Ctrl+A` 关闭了自动滚动，并且也关闭了捕获。现在，要开始观察实时捕获中的进程，我只需取消单击“捕获”按钮和“自动滚动”按钮（如果我想观察进程快速滚动的话）。

![A449972_1_En_10_Fig34_HTML.jpg](img/A449972_1_En_10_Fig34_HTML.jpg)

图 10-34. `Ctrl+E` 和 `Ctrl+A`

在进程进行中或之前，你需要创建过滤器。查找场问题的最简单方法可能是查找“访问被拒绝”。你可以通过启动捕获轻松设置此过滤器。在捕获运行一段时间后，你可以停止它，或者在它运行时，单击“工具”菜单，然后选择“计数出现次数”。打开“计数值出现次数”窗口后，你可以选择任何列，但如果你想查找导致“访问被拒绝”的项目，则需要选择“结果”列，然后单击“计数”，如图 10-35 所示。

![A449972_1_En_10_Fig35_HTML.jpg](img/A449972_1_En_10_Fig35_HTML.jpg)

图 10-35. 计数某事物的出现次数

单击“计数”后，窗口将提供一个可深入查看的列表。然后，你可以在“计数值出现次数”窗口中双击其中一个值。图 10-36 显示我已选择“访问被拒绝”，但尚未双击它。

![A449972_1_En_10_Fig36_HTML.jpg](img/A449972_1_En_10_Fig36_HTML.jpg)

图 10-36. 访问被拒绝

现在，如果我双击“访问被拒绝”，`ProcMon` 将自动应用过滤器并显示单个“访问被拒绝”条目。接下来，当我在捕获窗口中右键单击该条目时，我可以直接跳转到文件系统或注册表中的该位置。如图 10-37 所示，`Ctrl+J` 也允许我跳转到该条目。

![A449972_1_En_10_Fig37_HTML.jpg](img/A449972_1_En_10_Fig37_HTML.jpg)

图 10-37。

跳转到 = `Ctrl+J`

`Ctrl+F` 的工作方式与任何其他程序相同，允许你查找文本字符串。例如，如果你要排查 `NodeRunner.exe` 进程，你可以使用“编辑”➤“查找”菜单，或者按 `Ctrl+F`，然后输入 `NodeRunner`。找到第一个 `NodeRunner.exe` 后，右键单击它并选择菜单选项“包含 `NodeRunner.exe`”，以按名为 `NodeRunner.exe` 的进程进行过滤。图 10-38 显示了此操作。

![A449972_1_En_10_Fig38_HTML.jpg](img/A449972_1_En_10_Fig38_HTML.jpg)

图 10-38。

包含过滤器

你可以通过同样的步骤，从“结果”列开始筛选，然后按“名称未找到”的结果进行过滤。或者，你也可以从“筛选”菜单中修改筛选器，为“结果：名称未找到”添加一个条目。图 10-39 展示了第二种选项，但请注意它并没有显示“名称未找到”。如果你选择“未知”，你将无法获得预期的结果，因此你最好的选择是右键单击并选择“包含：名称未找到”。

![A449972_1_En_10_Fig39_HTML.jpg](img/A449972_1_En_10_Fig39_HTML.jpg)

图 10-39.

“未知”与“名称未找到”不同

如果在任何时候你想将筛选器重置为默认值，可以使用 `Ctrl+R` 键盘快捷键，或者使用“筛选”菜单并选择“重置筛选器”。这将移除你添加到基础筛选器中的自定义筛选器。默认情况下，`Process Monitor` 会筛选掉其系统噪音。要查看这一点，请查看基础筛选器。图 10-40 显示了与 `ProcMon` 和其他 `Sysinternals` 工具相关的进程和路径。请注意它们是如何被排除的。

![A449972_1_En_10_Fig40_HTML.jpg](img/A449972_1_En_10_Fig40_HTML.jpg)

图 10-40.

基础筛选器

使用 `ProcMon` 可以做的其他一些很棒的事情包括查看正在被访问的注册表部分。只需单击“工具”菜单的“注册表摘要”选项。打开后，选择你感兴趣查看的行项目，然后双击进行筛选。例如，如果你对调用 `HKLM\Software\Microsoft\Office Server\15.0\Search\Applications` 感兴趣，可以双击图 10-41 中显示的记录。

![A449972_1_En_10_Fig41_HTML.jpg](img/A449972_1_En_10_Fig41_HTML.jpg)

图 10-41.

搜索应用程序

双击后，`ProcMon` 将自动将筛选器应用于你的捕获，如图 10-42 所示。请注意，现在的计数与此注册表路径的总事件数相同。同样值得注意的是，此捕获已停止。

![A449972_1_En_10_Fig42_HTML.jpg](img/A449972_1_En_10_Fig42_HTML.jpg)

图 10-42.

自动筛选

在图 10-43 中，我们单击了“筛选”菜单，然后选择“筛选”，以了解 `ProcMon` 在从注册表摘要自动设置筛选器时使用了“路径”列。

![A449972_1_En_10_Fig43_HTML.jpg](img/A449972_1_En_10_Fig43_HTML.jpg)

图 10-43.

正在筛选

如果我们不确定某个特定进程名称代表什么，我们可以将鼠标悬停在该进程上，`ProcMon` 将显示它在进程内部找到的信息。如图 10-44 所示，`mssearch.exe` 是搜索爬网程序的可执行文件。我们在第 7 章中已经了解过这一点，但能像此工具这样提供提醒和帮助总是很好的！

![A449972_1_En_10_Fig44_HTML.jpg](img/A449972_1_En_10_Fig44_HTML.jpg)

图 10-44.

这是什么进程？

在我们结束关于 `ProcMon` 的讨论之前，如果你想筛选捕获期间对系统的所有更改，你需要设置一个筛选器，选择值为“写入”的列类别。如果你在 `SharePoint` 服务器上运行此筛选器，它肯定会显示 `SharePoint` 计时器对 `SharePoint` 配置缓存所做的更改，除非缓存存在问题。在我的服务器场中，服务器正在更新 `cache.ini`，如图 10-45 所示。

![A449972_1_En_10_Fig45_HTML.jpg](img/A449972_1_En_10_Fig45_HTML.jpg)

图 10-45.

`SharePoint` 配置缓存中发生了很多事情

通过选择一个进程线程，然后按 `Ctrl+T`，或单击“工具”菜单的“进程树”选项，我们可以打开进程树。请注意，该进程如何显示导致对 `cache.ini` 进行文件写入的进程，包括它们的进程 ID。图 10-46 显示了进程树。

![A449972_1_En_10_Fig46_HTML.jpg](img/A449972_1_En_10_Fig46_HTML.jpg)

图 10-46.

进程树

`ProcMon` 能够丢弃已过滤的事件。这允许你长时间运行捕获，并仅捕获已过滤的包含项。如果你要运行任意时长的跟踪，请务必通过导航到“筛选器”菜单 ➤ “丢弃已过滤的事件”来启用此功能。

`ProcMon` 还有很多我们未涉及的功能。希望这能让你对如何筛选捕获有所了解；如同任何事物一样，熟能生巧。

在本章中，我们讨论了 `Wireshark`、`Fiddler`、`Microsoft Network Monitor`、`Microsoft Message Analyzer`、`Developer Dashboard`、`Webalizer`、`Indihiang`、`SPSFarm` 报告和 `Process Monitor`。因此，我们涉及了每个工具的大部分主要部分。在第 11 章中，我们将介绍一些其他的故障排除工具，包括内置的 `SharePoint Health Analyzer`，然后进行总结性讨论。

## 11. 工具：SharePoint Health Analyzer

### 揭秘

如果你遇到 `SharePoint` 的问题，甚至是 `Windows Server` 或网络的问题，我们到目前为止所查看和讨论的工具将让你对情况有更深入的了解。例如，我们在第 9 章中介绍的 `ULS Viewer`，允许你从 `SharePoint` 日志中筛选和剖析数据，并让你找到与问题相关的问题或条目，这些条目可以用作你常用搜索引擎中的查询。前两章讨论的 `sysinternals` 工具——`Process Explorer` 和 `Process Monitor`——是窥视 `Windows Server` 并帮助你识别可能无法解释的麻烦问题的最佳工具。最后，第 10 章中讨论的各种工具将让你更深入地了解 `IIS` 日志记录和事务，以及你的网络。

在最后一章中，随着我们结束关于故障排除的章节和本书，我们将介绍内置的 `SharePoint Health Analyzer` 工具、`Performance Analysis of Logs (PAL)` 工具、`SharePoint Admin Feature` 工具和 `SharePoint Manager` 工具。`PAL` 工具虽然不如 `ProcMon` 或 `Process Explorer` 强大，但它是另一个可用于查看不仅仅是 `SharePoint` 的工具，正如你将在讨论它时看到的那样。让我们来谈谈 `SharePoint Health Analyzer` 工具。

### SharePoint Health Analyzer 工具

`SharePoint Health Analyzer` 工具内置于 `SharePoint` 中，它依赖于大约 24 个计时器作业，这些作业尝试分析 `SharePoint` 场的各个部分及其运行状况。在 `SharePoint` 的默认安装中，有 76 条运行状况分析器规则，这些规则分为以下几类：

*   安全性：5 条规则

*   性能：14 条规则

*   配置：39 条规则

*   可用性：17 条规则

*   系统：1 条规则

默认情况下，所有规则都已启用。因此，如果你有一个已修补到 2011 年 2 月或更高版本的 `SharePoint 2010`，并且你运行：

```
Get-SPHealthAnalysisRule | Sort Category | Format-Table Name, Category, Enabled
```

你将获得所有 76 个作业的列表。所有作业都应已启用，并且值为 `true`。如果你看到一个或多个作业的值为 `disabled`，则需要调查该作业被禁用的原因。

系统类别规则在管理中心 GUI 中不可见。大多数运行状况分析器规则依赖于按预设计划运行的计时器作业，这些计划通常不需要调整。并且，第三方应用程序开发人员可以创建运行状况分析器规则。如果你想计数，可以运行

```
(Get-SPHealthAnalysisRule).count
```

你最常遇到的一个配置运行状况分析器规则是“缺少服务器端依赖项”。最常见的原因包括：

*   内容数据库迁移到的目标场未部署与源场相同的解决方案
*   解决方案在从所有列表、库和站点中停用之前已从场中收回

解决此问题的最佳方法是重新部署解决方案，从列表和库中停用功能，然后收回解决方案。当使用诸如 SharePoint Admin 和清理工具之类的工具试图解决此规则发现的问题时，情况可能会失控。我们将在本章稍后部分讨论其使用。

所有作业都可以设置为尝试自动修复，但这并不是一个好主意。这是一个“能做并不意味着应该做”的案例。表 11-1 列出了默认设置为尝试自动修复的作业，按名称和类别列出。

表 11-1. 默认启用自动修复的规则

| 规则名称 | 类别 |
| --- | --- |
| SharePoint 使用的数据库具有碎片索引 | 性能 |
| SharePoint 使用的数据库具有过时的索引统计信息 | 性能 |
| 搜索 - 一个或多个爬网数据库可能具有碎片索引 | 性能 |
| 缓存主机上的防火墙客户端设置不正确。 | 配置 |
| 场中所有机器上的 Web.config 文件不相同 | 配置 |
| 一个或多个服务意外启动或停止 | 可用性 |
| 集群中的一个缓存主机已关闭 | 可用性 |

另一个“能做并不意味着应该做”的例子是听从 SharePoint Health Analyzer 的补救建议。一个例子是针对名为“应用程序池或服务标识使用的帐户位于本地计算机管理员组中”的安全类别规则的补救措施，该规则建议管理员浏览到“管理中心”、“安全性”、“配置服务帐户”，并开始修改所列服务使用的帐户。图 11-1 显示了 SharePoint Health Analyzer 建议管理员更改场帐户。坏主意。

![A449972_1_En_11_Fig1_HTML.jpg](img/A449972_1_En_11_Fig1_HTML.jpg)

图 11-1. 不要相信你在 SharePoint 中看到的一切

在这种情况下，更好的方法是从两台服务器（`2013APPW2K12` 和 `2013CACHE`）上的本地管理员组中移除场帐户，因为该帐户仅在 SharePoint 安装期间以及配置 Distributed Cache 和 User Profile Synchronization 服务时才需要是本地管理员组的成员。

本节的关键要点是了解你的场，并知道什么对 SharePoint 最好，因为它显然并不总是知道什么是最好的，有时会表现得像个醉酒的水手，做出草率的决定（例如，啊，直接更改场帐户！）。让我们看看另一个在分析 SharePoint 及其性能时非常有用的工具：Performance Analysis Logs 工具。

## 用于 SharePoint 的 Performance Analysis of Logs (PAL) 工具

用于 SharePoint 的 Performance Analysis of Logs (PAL) 工具是分析你的场并获取有关该工具跟踪的各种指标的有用建议的好方法。一位名叫 Brad Slagle 的 Racker 首次向我介绍了这个工具。该工具可从 CodePlex 存档下载，搜索“PAL”即可，也可在其 GitHub 位置 [`https://github.com/clinthuffman/PAL`](https://github.com/clinthuffman/PAL) 获取。本书使用了该工具的 2.7.7 版本。该工具会创建一个模板，用于 Windows 系统性能监视器 (`perfmon.msc`) 中。

你将 PAL 工具安装在工作站上，而不是 SharePoint 服务器本身上，正如你在图 11-2 中看到的，我们正在安装该工具，以便使用该计算机的每个人都可以使用 PAL。

![A449972_1_En_11_Fig2_HTML.jpg](img/A449972_1_En_11_Fig2_HTML.jpg)

图 11-2. 选择安装文件夹

安装 PAL 后，您可以通过单击 PAL 向导可执行文件 (`PALWizard.exe`) 来打开它。打开程序后，您将看到图 11-3。

![A449972_1_En_11_Fig3_HTML.jpg](img/A449972_1_En_11_Fig3_HTML.jpg)

图 11-3. PAL 主页面

收集有关您服务器场的统计信息的下一步是生成您将在 SharePoint 服务器场上使用的 XML 文件。单击“阈值”选项卡，然后单击“导出到 Perfmon 模板文件...”，如图 11-4 所示。

![A449972_1_En_11_Fig4_HTML.jpg](img/A449972_1_En_11_Fig4_HTML.jpg)

图 11-4. 导出 Perfmon 模板

记住您保存 XML 文件的位置，然后导航到该位置并获取一份 XML 文件的副本。在此示例中，我们将导出的 XML 文件命名为 `SharePoint.xml`，如图 11-5 所示。

![A449972_1_En_11_Fig5_HTML.jpg](img/A449972_1_En_11_Fig5_HTML.jpg)

图 11-5. 保存在 PAL 收集器目录中的 XML 文件

获得 XML 文件后，将其复制到您的 SharePoint 服务器。通过在运行栏中输入 `perfmon.msc` 并单击“确定”来打开性能监视器。性能监视器打开后，展开“数据收集器集”，然后右键单击“用户定义”。单击“新建” -> “数据收集器集”，如图 11-6 所示。

![A449972_1_En_11_Fig6_HTML.jpg](img/A449972_1_En_11_Fig6_HTML.jpg)

图 11-6. 新建数据收集器集

为数据收集器集起一个好听的名字，例如“SharePoint 数据”，并确保选中“从模板创建(推荐)”，然后单击“下一步”，如图 11-7 所示。

![A449972_1_En_11_Fig7_HTML.jpg](img/A449972_1_En_11_Fig7_HTML.jpg)

图 11-7. 从模板创建新的数据收集器集

当您面对“您想使用哪个模板？”的问题时，单击“浏览”按钮，如图 11-8 所示。

![A449972_1_En_11_Fig8_HTML.jpg](img/A449972_1_En_11_Fig8_HTML.jpg)

图 11-8. 浏览到您使用 PAL 创建的模板

在浏览到您将 XML 文件复制到 SharePoint 服务器的位置后，选择您使用 PAL 工具创建的模板，如图 11-9 所示。

![A449972_1_En_11_Fig9_HTML.jpg](img/A449972_1_En_11_Fig9_HTML.jpg)

图 11-9. 已选择 PAL XML

单击“下一步”，并记下数据的保存位置。此时，如果您需要将日志记录到单独的驱动器（例如，出于存储原因），您可以选择其他位置。图 11-10 显示了浏览日志备用存储位置的选项。

![A449972_1_En_11_Fig10_HTML.jpg](img/A449972_1_En_11_Fig10_HTML.jpg)

图 11-10. 您希望将数据保存在哪里？

在“创建数据收集器集”屏幕上，选中“打开此数据收集器集的属性”，然后单击“完成”，如图 11-11 所示。

![A449972_1_En_11_Fig11_HTML.jpg](img/A449972_1_En_11_Fig11_HTML.jpg)

图 11-11. 单击完成

如果您选择了“打开此数据收集器集的属性”选项，将打开“SharePoint 数据收集器集属性”窗口。现在，您可以安排收集器运行并收集有关您服务器场数据的时间，如图 11-12 所示。

![A449972_1_En_11_Fig12_HTML.jpg](img/A449972_1_En_11_Fig12_HTML.jpg)

图 11-12. 安排收集时段

您始终可以通过双击收集器集来返回属性。“停止条件”选项卡用于告知收集器何时停止。如果需要，您可以设置收集器每 24 小时重新启动一次，如图 11-13 所示。

![A449972_1_En_11_Fig13_HTML.jpg](img/A449972_1_En_11_Fig13_HTML.jpg)

图 11-13. 每 24 小时重新启动一次

收集器启动并运行后，您将看到“正在运行”的状态，如图 11-14 所示。

![A449972_1_En_11_Fig14_HTML.jpg](img/A449972_1_En_11_Fig14_HTML.jpg)

图 11-14. 正在运行

在 SharePoint 服务器上收集数据后，您需要将这些文件复制到安装了 PAL 的计算机上。这台计算机与您的 SharePoint 服务器场是分开的，因为 PAL 在分析数据时会占用大量资源。到目前为止，我们所做的只是收集数据，现在我们将使用 PAL 来分析数据。

现在您已将 `.blg` 文件从 SharePoint 服务器复制到安装了 PAL 的计算机上，请通过运行 `PALWizard.exe` 打开 PAL，然后打开“计数器日志”选项卡。打开“计数器日志”选项卡后，单击省略号按钮并选择您的捕获文件之一，如图 11-15 所示。

![A449972_1_En_11_Fig15_HTML.jpg](img/A449972_1_En_11_Fig15_HTML.jpg)

图 11-15. 选择计数器日志文件

接下来，单击“下一步”，然后在“阈值文件”上，单击“自动检测”按钮，然后单击“下一步”，如图 11-16 所示。

![A449972_1_En_11_Fig16_HTML.jpg](img/A449972_1_En_11_Fig16_HTML.jpg)

图 11-16. 已进行自动检测

使用自动检测后，单击“下一步”。当您进入“问题”选项卡时，回答任何可能与您的系统不同的问题。例如，如果您的虚拟机有 16GB 的 RAM，则单击“物理内存”并将默认值 4GB 更改为 16GB。图 11-17 显示了默认值。

![A449972_1_En_11_Fig17_HTML.jpg](img/A449972_1_En_11_Fig17_HTML.jpg)

图 11-17. 默认值可能不是您需要的

单击“下一步”。然后在“输出选项”中，您可以继续让 PAL 保持默认的每 30 秒数据输出。选中“处理计数器日志中的所有计数器”复选框，然后单击“下一步”。这将带您进入“文件输出”。您可以在此处保留所有默认设置。它告诉您的是，它将在当前登录用户的“我的文档”目录下创建 `PAL Reports` 目录。单击“下一步”，您将进入“队列”选项卡，在查看“队列”选项卡后，继续单击“下一步”。“队列”选项卡只是显示您可以修改 `ps1` 将用于分析日志的 `bat` 文件的输出。

单击“下一步”。这将带您进入“执行”选项卡，如图 11-18 所示。

![A449972_1_En_11_Fig18_HTML.jpg](img/A449972_1_En_11_Fig18_HTML.jpg)

图 11-18. 单击完成以执行

单击“完成”后，您的计算机将立即执行 `ps1`，日志分析将开始。您将看到一个类似于图 11-19 的图像。

![A449972_1_En_11_Fig19_HTML.jpg](img/A449972_1_En_11_Fig19_HTML.jpg)

图 11-19. 分析开始

随着分析的继续，屏幕将发生变化，如图 11-20 所示。

![A449972_1_En_11_Fig20_HTML.jpg](img/A449972_1_En_11_Fig20_HTML.jpg)

图 11-20. 分析继续

日志分析完成后，报告将在您的默认浏览器中打开，如图 11-21 所示。

![A449972_1_En_11_Fig21_HTML.jpg](img/A449972_1_En_11_Fig21_HTML.jpg)

图 11-21. 报告

数据超过阈值的部分按时间顺序列出，然后在每个部分内列出。因此，当您向下滚动报告顶部部分时，会有指向每个部分的链接。例如，在 SharePoint 服务器的捕获中，有一个包含大量 SharePoint 链接的部分，如图 11-22 所示。

![A449972_1_En_11_Fig22_HTML.jpg](img/A449972_1_En_11_Fig22_HTML.jpg)

图 11-22. 指向 SharePoint 指标的链接

如果最后这几张图看起来像“视力表”，或者说难以辨认，我们深表歉意。它们确实显示了每个指标都有一个链接，点击后会跳转到报告中列出可能存在的警报的部分。图 11-23 展示了点击 `SharePoint 发布缓存` 后看到的内容。

![A449972_1_En_11_Fig23_HTML.jpg](img/A449972_1_En_11_Fig23_HTML.jpg)

图 11-23. SharePoint 发布缓存

图 11-23 指出：“SharePoint 依赖缓存来实现高性能。每秒大量的缓存刷新可能预示着即将出现内存不足、工作进程问题或缓存命中率低的问题。” 任何以白色背景列出的部分都是没有警报的部分，或者是指标的默认值。标记为绿色“正常”的部分表示一切正常。任何带有黄色警报的内容都需要关注，而带有红色警报的内容则需要处理并调查根本原因。而这正是 PAL 工具的用武之地。

例如，在收集的数据中，我们在 2017 年 8 月 7 日 16:20 遇到一个警报，点击该警报后，报告将我们跳转到“按时间顺序排列的警报”部分中的该摘要部分。在这里，我们看到了一个显示，如图 11-24 所示。

![A449972_1_En_11_Fig24_HTML.jpg](img/A449972_1_En_11_Fig24_HTML.jpg)

图 11-24. 16:20 的警报

列出的唯一红色警报是“备用页面预期寿命小于 5000 秒”，当我们点击它时，PAL 会告诉我们所有相关信息。在这种情况下，PAL 会显示以下内容：

内存长期平均备用缓存生存期（秒）

描述：当与其他内存相关性能计数器（如 `\Memory\Available MBytes`、`\Memory\Page Writes/sec`）以及磁盘相关性能计数器（如 `\LogicalDisk(*)\Avg. Disk sec/Transfer`）相关联时，较低的长期备用缓存生存期可能表明物理内存不足。

`\Memory\Long-Term Average Standby Cache Lifetime (s)` 性能计数器测量备用列表缓存中页面在长时间内的平均生存期（以秒为单位）。较低的预期寿命可能表明备用列表中的页面被频繁使用，即系统必须用来自修改列表（必须先写入磁盘的页面）的页面来补充备用列表，而修改列表则由进程的工作集来补充。

备用页面列表是一个不再使用的物理页面列表（它们可以被重复使用），但包含已存在于磁盘上的数据。如果再次需要这些数据，则可以从物理内存中的备用列表提供，而无需访问磁盘。因此，它是系统可用内存的一部分，并充当磁盘缓存——磁盘缓存越大，对磁盘的需求就越小。

这试图告诉我们内存不足，或者磁盘速度较慢。然后，当我们回头看图 11-24 时，我们注意到一个名为“物理磁盘写入响应时间大于 15 毫秒”的条件。当我们点击此链接时，它会带我们进入物理磁盘写入延迟分析，如图 11-25 所示。

![A449972_1_En_11_Fig25_HTML.jpg](img/A449972_1_En_11_Fig25_HTML.jpg)

图 11-25. 它的闪光点

> **注意**
> 报告中所有带下划线的文本都是超链接。

在图 11-25 中，在我看来，我们看到了 PAL 闪光的一个例子。指向 TechNet 的链接会将您带到 [`https://technet.microsoft.com/en-us/library/5bcdd349-dcc6-43eb-9dc3-54175f7061ad.aspx`](https://technet.microsoft.com/en-us/library/5bcdd349-dcc6-43eb-9dc3-54175f7061ad.aspx)，这是一个标题为“排除磁盘绑定问题”的页面。尽管这个特定链接似乎与 Exchange 有些相关，但磁盘访问和具有独特 I/O 利用模式的程序的规则有时也适用于 SharePoint。

## SharePoint 功能管理与清理工具

此工具可帮助您查找 SharePoint 列表和库中的孤立功能，并采取清理措施。请务必谨慎使用此工具。请记住，移除功能的最佳方法仍然是重新部署解决方案，在网站中停用该功能，然后从服务器场中撤回解决方案。要下载此工具，请导航至其在 GitHub 上的新位置：[`https://github.com/achimismaili/featureadmin/tree/master/Releases`](https://github.com/achimismaili/featureadmin/tree/master/Releases)。到达后，您可以找到适用于您 SharePoint 版本的当前发行版。在撰写本书时，已有适用于 SharePoint 2013、2010 和 2007 的版本。要下载这个强大的工具，只需点击其中一个版本，然后下载 `.exe` 文件并将其放置在您的 SharePoint 服务器上。

请务必使用服务器场帐户，或已被授予访问所有 Web 应用程序和网站集权限的帐户来执行该文件。如图 11-26 所示，我用于安装 SharePoint 的帐户并未对所有内容拥有完全访问权限，因此出现了访问被拒绝的情况。

![A449972_1_En_11_Fig26_HTML.jpg](img/A449972_1_En_11_Fig26_HTML.jpg)

图 11-26.

访问被拒绝

如果您按住 `Shift` 键并右键单击 `.exe` 文件，就可以使用服务器场帐户凭据来运行它，这将赋予它执行操作所需的访问权限。此工具应仅在万不得已时使用，即当您无法重新部署解决方案、停用功能并撤回时。在图 11-27 中，我们使用服务器场帐户打开了该工具，所有网站均已枚举，没有出现访问被拒绝的消息，所有功能看起来都正常！

![A449972_1_En_11_Fig27_HTML.jpg](img/A449972_1_En_11_Fig27_HTML.jpg)

图 11-27.

无故障功能

您可以使用此工具移除标准的 OOB 功能，但我不建议这样做。如果您不希望部署某些内容，请限制可以部署功能的用户权限。不要试图限制 SharePoint 的原生功能，这几乎肯定会在日后给您带来麻烦。

注意

如果您查看图 11-27，请注意它显示的是“服务器场功能”选项卡，并且没有任何功能显示为故障状态。实际上，没有理由移除一个非故障功能。

当您想要移除一个孤立功能时，通常已经通过阅读 `psconfig` 错误日志，或者从“抱歉，出现问题”的消息中找到了它的功能 ID。SharePoint 功能管理与清理工具允许您移除故障或非故障功能。再次强调，我建议不要移除非故障功能。我已经提到过，此时我们无法访问安装该功能的 `.wsp` 文件。

要从网站、网站集、Web 应用程序或服务器场中移除功能，请单击“移除/停用选定网站中的功能”，选择您要移除的功能，然后选择您希望不再保留引用的层级。如果您已经到了需要使用此工具的地步，那么在移除功能时，应从最低层级开始，然后逐级向上直至服务器场。因此，您需要先从网站中移除该功能，然后检查它是否存在于网站集中并移除它，依此类推，直到达到服务器场层级。图 11-28 演示了在选择一个功能后，用于从相应作用域移除该功能的各个按钮是如何亮起的。

![A449972_1_En_11_Fig28_HTML.jpg](img/A449972_1_En_11_Fig28_HTML.jpg)

图 11-28.

小心，这是一把锋利的刀

在您从特定作用域（例如，网站、网站集、Web 应用程序或服务器场）移除一个功能后，应单击“重新加载 Web 应用程序”按钮，该按钮在前面的所有图中均可见。

SharePoint 功能管理与清理工具不仅可用于清理，还能用于更多操作。你可以使用该工具在整个服务器场中部署功能。这比使用 PowerShell 要酷得多，但我仍然更喜欢使用 PowerShell，因为我觉得那样更能掌控一切。要使用该工具部署功能，只需从“服务器场功能管理”选项卡中选择要部署的功能，然后执行可用操作，如图 11-29 所示。

![A449972_1_En_11_Fig29_HTML.jpg](img/A449972_1_En_11_Fig29_HTML.jpg)

图 11-29.

不仅仅是移除，你还可以进行管理！

你可以通过该功能查看服务器场中安装了多少功能。如果某个功能的“激活”和“停用”按钮都处于点亮状态，则说明该功能已在服务器场中的某处被激活。你可以点击“查看所选功能的激活情况”来排查功能被激活的位置，此时会打开位置表单，如图 11-30 所示。

![A449972_1_En_11_Fig30_HTML.jpg](img/A449972_1_En_11_Fig30_HTML.jpg)

图 11-30.

链接列表功能已激活

## SharePoint 管理器工具

另一个可以加入你故障排除工具箱的利器是 SharePoint 管理器工具。该工具目前不在 GitHub 上，可在 CodePlex 上获取，地址为 [`https://spm.codeplex.com`](https://spm.codeplex.com)。下载该应用后，只需将整个文件夹从 zip 文件中解压出来，并存储到 SharePoint 服务器上的某个位置。然后，如果你使用的是 2013 版本，双击名为 `SharePoint Manager 2013.exe` 的可执行文件，你将看到如图 11-31 所示的界面。

![A449972_1_En_11_Fig31_HTML.jpg](img/A449972_1_En_11_Fig31_HTML.jpg)

图 11-31.

预检检查

程序扫描完你的服务器场后，它会打开，并且图 11-31 所示的界面将消失。这个程序功能极其强大！但就像所有锋利的刀具和强大的工具一样，使用时需要多加小心。你可以使用此工具非常轻松地更改服务器场中的属性。它提供了对对象模型的深入视图，并具有向下钻取的能力。默认的对象模型视图设置为中等加载级别。我猜测这是出于应用性能的考虑，与加载速度有关。你可以从“视图”菜单中将对象模型从“中等”修改为“完整”。

任何以粗体显示的属性都可以修改。当你在左侧窗格中选择一个节点时，所选对象的类型会显示在底部信息栏中。例如，在图 11-32 中，我选择了 MySite 主机 Web 应用程序，信息栏显示为 `SPWebApplication`。

![A449972_1_En_11_Fig32_HTML.jpg](img/A449972_1_En_11_Fig32_HTML.jpg)

图 11-32.

Web 应用程序

从 Web 应用程序属性中，我可以同时管理各种设置。在图 11-32 中，你可以看到我已经将列表视图阈值从默认的 5000 项调整到了 6000 项。我们还可以看到，在图 11-32 中没有任何更改，因为保存更改的功能并未点亮。做出更改后，保存更改、保存所有更改或放弃所有更改的功能会变为高亮显示，如图 11-33 所示。

![A449972_1_En_11_Fig33_HTML.jpg](img/A449972_1_En_11_Fig33_HTML.jpg)

图 11-33.

保存更改

保存更改后，屏幕会更新，信息栏会显示“更改已保存”，这意味着更改已保存。图 11-34 显示列表视图阈值已改回 5000。

![A449972_1_En_11_Fig34_HTML.jpg](img/A449972_1_En_11_Fig34_HTML.jpg)

图 11-34.

`MaxItemsPerThrottledOperation` 即列表视图阈值

如果您了解 SharePoint 的逻辑组织方式，那么 SharePoint Manager 工具就很容易导航。例如，您知道 Web 应用程序存储网站集，并且对象模型将网站集称为“网站”。您还知道对象模型将子网站称为“Web”；因此，要找到子网站（即对象模型中所指的 Web），您需要深入 Web 应用程序，然后是网站集，最后进入 Web 对象，这是合乎逻辑的。如图 11-35 所示，Get Into Contoso 网站集的顶级网站似乎是一个名为 Get Into Contoso Test Site 的 `SPWeb` 对象。

![A449972_1_En_11_Fig35_HTML.jpg](img/A449972_1_En_11_Fig35_HTML.jpg)

图 11-35.

SPWeb

使用此工具进行修改时请务必小心，因为尽管许多不应修改的属性已变灰，但仍有一些属性可能不太适合修改。

## 总结

就像虫子撞上行驶中汽车的挡风玻璃一样，关于故障排除的讨论已经结束。我希望您从最后三章中获得了一些有用的信息，可以用来解决您服务器场中的问题。并非所有问题都能解决。有时，服务器和/或服务器场已损坏到无法挽回的地步，只能完全重建。而且，有时内容数据库表中的数据已被修改，以至于将数据库挂载到新服务器场的行为本身就可能损坏该新服务器场。在这种情况下，补救措施通常是逐个网站集进行备份和还原。

幸运的是，不幸的是，没有一个万能的解决方案适用于所有 SharePoint 问题。我说“幸运”是因为这让我们这样的人有工作可做，我说“不幸”是因为如果真有这样的解决方案，我们的生活肯定会轻松得多。我的朋友 Mike Ross 和 Mike Clarke（同为 Rackspace 的 SharePoint 工程师）会说：“这是内置的工作保障”，他们说得对！而且，有时重建、修补到正确级别、附加数据库或还原网站备份，比试图从服务器场中破解问题要更快、更可靠。如果您发现其他人遇到了与您完全相同的错误，唯一的区别是 GUID，那么按照步骤操作是稳妥的做法。并且，只要您能在非生产环境中重现该问题，然后在生产环境中尝试修复之前，您就应该走这条路。

用生产环境中遇到问题的数据库刷新您的测试服务器场，并保持测试服务器场的配置（而非数据）与生产环境相同，这是一个好主意。我说“非数据”是因为确实没有理由将所有数据保存两次；毕竟，SQL 不是免费的。拥有一个具有类似工作流的环境，或者从生产环境全新刷新数据库，将使您对针对任何问题的修复是否能够成功有一个相当可靠的预期。

希望阅读本书能让您对 Microsoft SharePoint 这个迷宫有更深入的了解。愿 SharePoint 之神眷顾您，并祝您在所做的一切中好运！

## 索引

### A

访问控制列表 (ACL)

帐户管理

帐户密码

Active Directory 用户和计算机 GUI

更改密码

命令行

Active Directory

`dsa.msc` 命令

另请参阅 (CLI 命令

对象选项卡

Active Directory 安全组

即席查询

缓冲区缓存命中率

内置报告

驱动器延迟

日志大小

内存消耗报告

孤立网站

页面预期寿命

服务器仪表板

`stsadm` 命令

排查非连续空白问题

`AjaxDelta`

备用访问映射 (`AAM`)

`Always-On` 可用性组

分析组件

分析处理组件

从 `ULS` 追加

`App Fabric`

`App Fabric CU`

应用程序日志，事件 ID 7043

应用程序池帐户

配置缓存

爬网帐户

`Excel Services`

服务器场帐户

日志记录问题

我的网站

共享托管服务

`SharePoint` 服务应用程序

`SP_DATA_ACCESS`

存储过程

计时器服务

`WSS_CONTENT_APPLICATION_POOLS`

`WSS_SHELL_ACCESS` 数据库角色

`ASP.NET` 争用条件

分配权限

超级用户和超级读取者帐户

B

后台智能传输 (`BIT`) 服务

`Backup-SPSite`

基本权限

`Blob` 缓存

超出日期范围

`Brian Pendergrass` 的脚本

缓冲区缓存命中率

C

管理中心

`Add-PSSnapin`

服务器场密码短语

`get-SPTopologyServiceApplication`

`Initialize-SPResourceSecurity`

`Install-SPFeature`

`Install-SPHelpCollection`

`Install-SPService`

`New-Item`

`New-ItemProperty`

`New-SPCentralAdministration`

`New-SPConfigurationDatabase`

`Set-ExecutionPolicy`

`Set-ExecutionPolicy Unrestricted`

`Set-SPFarmConfig`

`SQL` 别名

`SQL` 端口 1433

`Write-Host`

`Clarke, M.`

CLI 命令

管理员

`appcmd`

`Backup-SPSite`

基于声明的标识

`cmd`

`comexp`

`compmgmt.msc`

`devmgmt.msc`

`diskmgmt.msc`

`dsa.msc`

`eventvwr.msc`

`–force` 参数

`get-help get-spservice`

`get-member`

`Get-SPUsageDefinition`

另请参阅（使用情况日志记录数据库）

`inetmgr`

`ipconfig`

限制，清单文件

登录

`lusrmgr.msc`

迁移，经典模式到声明模式

`MSINFO32`

`ncpa.cpl`

另请参阅（控制网络连接）

`net localgroup`

`perfmon.msc`

`Restore-SPSite`

`SC`

`services.msc`

`STSADM -o export`

`systeminfo` 命令

`taskmgr`

`taskschd.msc`

`telnet`

使用情况日志记录

用户策略

10 `WIN32_OWN_PROCESS`

20 `WIN32_SHARE_PROCESS`

`W3SVC`

`wf.msc`

`wmimgmt.msc`

组件服务 (`comexp`)

计算机管理 (`compmgmt.msc`)

计算机管理控制台 (`compmgmt.msc`)

配置数据库

缓存

损坏

`Get-SPProduct –local`

`PSConfig.exe`

`RefreshsitesInConfigurationDatabase`

`stsadm –o execadmsvcjobs`

另请参阅（CLI 命令）

内容数据库

最佳实践

`Dismount-SPContentDatabase`

另请参阅（PowerShell）

`get-spdiagnosticconfig`

升级

`Upgrade-SPContentDatabase`

`Web` 应用程序

连续爬网

控制网络连接

另请参阅 CLI 命令

对话菜单

爬网

分析

更改

内容快速

数据库

删除

设计

爬网时间过长

运行状况报告

长时间

人员优先

性能问题

准备爬网人员内容

原因

重新启动

标准化用户名

修补后测试

爬网程序帐户

爬网程序状态矩阵

爬网

默认区域

与收集

另请参阅搜索故障排除

提高爬网频率

D

数据库权限

`db_owner`

`SA`

`WSS_CONTENT_APPLICATION_POOLS`

所需状态配置 (`DSC`)

开发人员仪表板

启用

`stsadm` 命令

`VerboseEx` 日志条目

分布式缓存

`Add-SPDistributedCacheServiceInstance`

`App Fabric CU`

`Asnp *SharePoint*`

身份验证

集群

`CU3`

`CU` 更新版本

`DistributedCacheService.exe.config`

垃圾回收

`Get-AFCacheHostConfiguration`

`Get-SPFarm`

`Get-SPManagedAccount`

主机

增加大小

最小权限

最小角色技术

新闻源

`OneNote` 客户端访问

页面加载性能提升

修补

物理内存要求

预配方法

`RAM`

安全修整

服务实例

限制请求

`use-cachecluster` 命令

分布式缓存服务

域控制器

事件 ID 4732

事件 ID 4735

事件 ID 5138

`Get-SPServer`

`Get-SPsolution`

`get-winevent`

治理

`lastoperationendtime`

`sort-object` cmdlet

点源

E

枚举网站

`Add-WindowsFeature`

`Get-SPSite`

`Get-SPWeb`

`Get-SPWebApplication`

`SharePoint` 二进制文件位置

`PrerequisiteInstallerFiles` 文件夹

2013 先决条件

`SharePoint` 二进制文件

`SharePoint 2013` 脱机先决条件安装脚本

`$SharePoint2013Path` 变量指向

`Web` 应用程序承载大量数据库

错误消息

事件 ID 22

事件 ID 234

事件 ID 1148

事件 ID 5586

数据库大小

`Get-SPFeature`

缺少功能

孤立功能

`uninstall-SPFeature`

使用情况数据库

事件 ID 6005

事件 ID 6006

事件 ID 7043

事件 ID 10016

事件 ID DS86

事件查看器

`Excel Services`

`GrantAccessToProcessIdentity` 方法

`HTTPs`

`Office Web Apps` 服务器场

呈现电子表格

无法处理请求

用户定义函数程序集

工作簿无法打开

现有索引

确定

创建副本

创建副本的步骤

验证

F

服务器场帐户

避免更改

检查组隶属关系

爬网程序帐户

已定义

`IIS` 管理器 (`inetmgr.exe`)

安装帐户

`net` 命令

`psconfiggui.exe`

搜索服务管理帐户

`SPAdminV4`

`SPTimerV4`

`SQL` 数据库登录名

`WSS_ADMIN_WPG`

`WSS_RESTRICTED_WPG_V4`

`WSS_WPG`

服务器场管理员，`SharePoint` 审查

`Farm building, AutoSPInstaller`

最小权限原则中使用的账户

`DCOM` 设置

`MSDTC` 设置

标准化

`www.autospinstaller.com`

`XML` 文件

馈送与处理

`Fiddler`

捕获

内容类型

爬网组件

爬网标识

筛选器

中间人攻击方法

页面加载失败

搜索代理设置，无

`Web` 流量图像

效果最佳

文件系统

以及 `IIS` 映射

`ADMISAPI` 文件夹

C

登录

`SharePoint` 根目录

`SharePoint` 权限

虚拟文件夹

`vti_adm`

`windows`

权限

`ACL`

`ADMIN` 子文件夹

`ADMISAPI` 目录

`BIN` 文件夹

`client` 文件夹

`%COMMONPROGRAMFILES%`

`CONFIG` 目录

15 根目录

`ISAPI` 文件夹

`layouts`

`LAYOUTS` 子文件夹

`Policy` 文件夹

`Resources` 文件夹

网站模板

子文件夹，`FEATURES` 和 `IMAGES`

`TEMPLATE` 文件夹

`vti_adm` 虚拟文件夹

`vti_bin`

`WebServices` 文件夹

`wkpstd.aspx` 文件

`WorkflowActivities` 子文件夹

`WSS_Admin_WPG`

`XML` 子文件夹

刷新缓存

碎片索引

额叶切除术

G

`Get-process`

`Get-SPContentDatabase`

`Get-SPEnterpriseSearchQueryTopology`

Get-SPEnterpriseSearchService

Get-SPEnterpriseSearchServiceInstance

Get-SPWebApplication

全局程序集缓存 (GAC)

文件定位

`GrantAccessToProcessIdentity` 方法

H

Harbar, S.

隐藏服务

检查

查找失败的计时器作业历史记录条目

另请参阅 (Swinney, S.

SharePoint 服务

隐藏的 SharePoint 服务

SSP 作业控制

主机标头网站集 (HHSC)

流量绑定

我的网站

PowerShell

自助式网站

变量

Web 应用程序

主机命名网站集 (HNSC)

设置 `DisableLoopbackCheck`

`New-SPContentDatabase`

`New-SPSite`

`New-SPWebApplication`

`securesocketslayer`

`HTTPs`

`Get-SPWebApplication`

`GrantAccessToProcessIdentity`

受信任的文件位置

Holderread, R.

I

IIS 管理器

配置服务账户

默认日志记录位置

撤回失败

`inetmgr`

物理路径

`ProcessAccountName`

服务应用程序池 - SharePoint 托管服务

SharePoint Web 服务节点

查看应用程序

虚拟路径

IIS 管理器 6.0

`inetmgr6`

只需添加一个 6

另请参阅 (CLI 命令

排查邮件解析问题

`IISroot`

IIS 站点目录

`App_GlobalResources`

`aspnet_client` 文件夹

`bin` 文件夹

`buildversion.cnf`

`compat.browser`

`compat.crawler.browser`

`compat.moss.browser`

跨网站集导航

GAC

治理文档

手动更改

`psconfig` 向导

`vti_pvt`

Web 部件资源文件夹

集成报表服务

加载项

高级步骤

选择报表服务功能

Internet 信息服务 (IIS)

默认目录

复制失败

场设置

模型站点

向场添加新服务器

关闭默认站点

网站日志

Intranet 缓存配置文件

IPv4 选项卡

J, K

Jackett, B. T.

J. T.

另请参阅 Shoupe, J. T.

L

最小权限

搜索最佳实践

场账户

`gwmi win32_Service`

PowerShell

`services.msc`

`SPTimerV4`

本地组管理

`BUILTIN\Administrators`

`Lusrmgr.msc`

`net localgroup`

`administrators`

`IIS_IUSRS`

`WSS_ADMIN_WPG`

`WSS_Restricted_WPG_V4`

`WSS_WPG`

`WSS_ADMIN_WPG`

`WSS_Restricted_WPG_V4`

`WSS_WPG` 组

本地组成员身份

场账户

`IIS_WPG`

SharePoint 创建

本地网络服务，事件 ID 10016

本地安全性，场账户

编辑注册表

IIS WAMREG 管理服务和 MSISERVER DCOM 组件

本地 DTC

注册表编辑器

替换子容器和对象的所有者

手动设置 SQL 别名

SQL 别名中的数据库

动态确定端口

网络库

新别名

SQL

使用 PowerShell 进行故障排除

`WSS_RESTRICTED_WPG_V4` 组

`WSS_WPG` 组

本地安全组

日志记录

`Clear-SPLogLevel`

事件 ID 5586

扩展选项

文件路径

最佳实践

HOSTS 文件

仅一次性移动选项

ULS 日志

`Get-SPLogLevel`

`Get-spusageapplication`

`Get-SPUsageDefinition`

中继限制

VerboseEx 设置

日志记录位置和级别

`Clear-SPLogLevel`

诊断日志

失败的请求日志

查找文件位置

IIS 网站日志

`New-SPLogFile`

`sc-win32status`

使用情况日志

Windows 事件日志

M

邮件交换器 (MX) 记录

托管元数据服务

应用程序

默认存储位置

多字符串值

Mars 查找运算符

最大并行度 (MAXDOP)

Max Melcher, MCSE, MCPD

Maxwell, R.

`Merge-SPLogFile`

关联

关联 ID

日期和时间范围

`layouts/user.aspx`

开始时间

消息分析器

事件日志

安装

局域网

Microsoft

读取操作

第三方修改

Microsoft 保存的控制台 (`msc`) 命令

Microsoft SharePoint 数据库

Microsoft SharePoint 支持

Microsoft 支持的数据库修改

Microsoft TechNet

MIME 类型

最小下载策略 (MDS)

`AjaxDelta`

禁用

启用

发布基础架构与

网站集输出缓存

MSDTC 和 DCOM 设置

后台智能传输服务

分布式事务协调器

IIS WAMREG 管理服务

配置不当

本地 DTC

MDTC 配置正确

MDTC 服务安全设置

MDTC 事务管理器

MSIServer DCOM 组件

网络客户端安全

已重启

服务应用程序终结点

`WSS_WPG` 组

Mullendore, C.

多语言用户界面 (MUI)

N

名称解析复选框

NetMon，捕获筛选器

Netsh

网络地址转换 (NAT)

网络监视器 3.4

网络服务权限

注册表项

卷影复制

`New-OfficeWebAppsFarm`

`New-OfficeWebAppsMachine`

`New-SPAccessServiceApplication`

`New-SPBusinessDataCatalogServiceApplication`

`New-SPConfigurationDatabase`

`New-SPEnterpriseSearchQueryTopology`

`New-SPExcelServiceApplication`

`New-SPMetadataServiceApplication`

`New-SPPerformancePointServiceApplicationProxy`

O

Office 应用程序

Office Online 服务器

Office Web Apps (OWA)

Excel 服务

外部数据连接

托管/发现

单服务器

端口 330

测试连接

`Onet.xml` 文件

检查网站

`wsaSiteTemplateID`

孤立网站集

`OSearch15`

开箱即用 (OOB)

P

修补

提高速率

`psconfig` 失败

`skipintegritychecks` 参数

故障排除问题

`upgrade-spcontentdatabase` 命令

基于路径的网站集 (PBSC)

AAM

与基于主机名的网站集

将网站实例化到变量

Web 应用程序

Pendergrass, B.

日志性能分析 (PAL) 工具

分析

自动检测

缓存，高性能

CodePlex 存档

计数器日志文件选择

数据收集器集

数据保存

默认值

导出到 Perfmon 模板文件

安装，工作站

主页

性能监视器

PhysicalDisk 写入延迟分析

报告

报告目录，创建

资源密集型

重启

计划，收集周期

SharePoint 指标

SharePoint 发布缓存

模板，浏览

XML 选择

端口，SharePoint 场

PowerShell

添加新分区

`clear-SPLogLevel`

确定索引分区

`export-csv`

基于条件的筛选

`Get-PSDrive`

`Get-SPFeature`

另请参阅 (PowerShell

`Install-SPFeature`

登录名列表

登录名最后更改

`Merge-SPLogFile`

`New-SPManagedAccount`

单行命令

恢复模式

`restore-spite`

服务实例

`Set-Location`

`uninstall-SPFeature`

处理爬网

PowerShell 对象

Don Jones 的 PowerShell

`Get-member`

方法和属性

`OSearch15`

管道

搜索性能级别

`services.msc`

`SPEnterpriseSearchService`

语法

与搜索关联的计时器作业

`where-object` cmdlet

进程 ID (PID)

进程监视器 (ProcMon)

清除捕获

创建筛选器

可深入查看的列表

筛选器

将筛选器重置为默认值

查找菜单

包含筛选器

Mark Russinovich

注册表部分

工具菜单

预配方法

发布基础架构

`AjaxDelta`

禁用

启用

与最小下载策略

网站集输出缓存

奇怪的锁定情况

Pugh, D.

Q

查询端

查询处理组件

R

赛车机械师

读取操作附录

恢复模式

重定向网站

注册表

将计算机添加到场，访问

`BackConnectionHostNames`

管理中心

`DisableLoopbackCheck`

导出

查找 SKU

授予权限

`HKLM\System\CurrentControlSet\Services\VSS`

检索 MS Office

安全密钥

SharePoint 产品和 SKU 编号

Windows SharePoint Services

WSS 密钥

注册表权限

文档转换

`LauncherSettings`

将服务器加入场时出现问题

打开管理中心时出现问题

预配服务时出现问题

搜索时出现问题

远程 Blob 存储，

请参阅 Blob 缓存

远程服务器管理工具 (RSAT)

远程系统信息

`Remove-SPWopiBinding`

重新分区

降级

索引的初始阶段

索引的主要阶段

监视每个主索引

请求新分区和副本

重置权限

保留期

Roalkvam, B.

Ross, M.

运行时错误调试

Russinovich, M.

S

横向扩展

纵向扩展

Scott, F.

滚动截断

描述

`out-file` cmdlet

快速编辑模式

搜索和脱机可用性

搜索节点控制器

搜索性能级别

搜索服务应用程序

向场添加新索引分区

创建全新的 `$SSA`

添加分区的高级步骤

磁盘上的位置

删除

重置索引

发送请求

停止 Windows 服务

语法

黄色三角形

搜索拓扑

激活克隆的拓扑

克隆

高级步骤

移除非活动组件

重置索引

搜索最佳实践

搜索故障排除

添加更多搜索组件

关于修复索引的博客文章

构建索引

默认内容访问帐户

确定搜索组件

事件 ID 1000 和 1026

事件 ID AF7YN

事件 ID DC86

事件 ID DS86

事件 ID E5G1

查找拓扑

ID 8193

ID AI3EF

ID AJPND

提高数据摄取量

移动搜索组件的过程

重置索引

基础搜索

搜索性能级别

搜索服务连接

方面

大小建议与拓扑

不支持的操作

从何处开始

安全存储服务

安全令牌服务应用程序

自助服务网站

服务器名称映射

服务应用程序

创建服务应用程序池

创建使用情况服务和代理

数据库名称

事件 ID 10016

本地安全组

PowerShell 脚本

脚本的变量

安全存储服务应用程序

状态服务

服务控制器命令 (`SC`)

`Services.msc`

`w3wp`

设置周期

Seward, T.

SharePoint

对 `web.config` 的修改

`net start`

`net stop`

重置索引

虚拟和非虚拟文件夹 (2013)

SharePoint 2010

404 页面未找到

Web 应用程序

SharePoint 管理服务 (`SPAdminV4`)

SharePoint 功能管理与清理工具

部署功能

场帐户

有故障/无故障的功能，移除

已激活的链接列表功能

移除，Web、网站集和 Web 应用程序

SharePoint 运行状况分析器工具

管理员更改，场帐户

类别

缺少服务器端依赖项

规则，自动修复

SharePoint 管理控制台

高级属性

以管理员身份运行

SharePoint 管理 Shell 会话

SharePoint 管理器工具

列表视图阈值，调整

`MaxItemsPerThrottledOperation`

导航，逻辑组织

预检检查

Web 应用程序

SharePoint 计时器服务 (`SPTimerV4`)

SharePoint Web 服务根目录

关闭时间限制

Shoupe, J. T.

简单邮件传输协议 (SMTP)

`Import-Module ServerManager`

Microsoft SharePoint Foundation 传入电子邮件服务

迁移 SSRS 服务

`New-SendConnector`

出站电子邮件设置

恢复选项卡

`Send-MailMessage`

SQL Server Reporting Services

测试

`Skipintegritychecks` 参数

Slagle, B.

SPS 场报告实用工具

报告，已存储

查找计时器作业计划

SQL

即席查询

别名

自动增长

`cliconfg.exe`

群集

排序规则

命令行

创建 `.udl` 文件

数据库所有者

数据库大小

专用服务器

提高性能

安装

最小权限帐户

`MAXDOP`

命名实例

`PID`

端口 1433

查询窗口

排除连接问题

SharePoint 无法访问

数据库大小

解决连接问题

`SP_DATA_ACCESS`

`sp_help_revlogin`

`SP_READ_ONLY`

SQL 数据服务帐户

SQL 未设置为自动重启导致 YSOD

步骤

测试连接

SharePoint 数据库类型

不支持的数据库更改

Windows 身份验证模式

`WSS_CONTENT_APPLICATION_POOLS`

`WSS_SHELL_ACCESS`

SQL 备份和还原

管理员

`ADUC`

附加数据库窗口

`Backup-SPSite`

基于声明的标识

声明数据

仅复制

数据库还原

默认最大内存

事件 ID 6005

事件 ID 6006

`eventvwr.msc`

`–force` 参数

`IISADMIN`

`inetmgr`

`inetmgr6`

限制，清单文件

登录

迁移，经典模式到声明模式

`MSINFO32`

`net user`

恢复数据，未附加的内容

还原 SQL `.bak`

`services.msc`

SQL `.bak` 文件

`taskmgr`

未附加还原

解锁帐户

用户策略

`W3SVC`

`wf.msc`

SQL 配置管理器

位置

TCP/IP 协议

SQL 端口 1433

SQL 查询数据库

SQL Reporting Services

`AdventureWorks2014` 数据库

选择布局

内容类型

创建报表库

数据源

数据源链接

输出

采购

报表生成器模型

报表

运行文件

保存

SSRS 服务应用程序

SQL Server Management Studio (`SSMS`)

SQL Server Reporting Services (`SSRS`)

备份

`GrantAccessToProcessIdentity`

与访问相关的问题

还原

服务应用程序

应用程序池

创建

数据库名称

`Get-SPserviceinstance`

安装

安装问题

列表

命名

配置订阅和警报

SQL 查询

SSPI，事件 ID 17806

SSP 作业控制服务

存储快照

Swinney, S.

系统管理员 (SA)

T

TCP 烟囱卸载

TechNet, SharePointFarm.com

Telnet

计时器作业

失败消息

查找最后一个作业

`Get-SPTimerJob`

搜索自定义词典更新

尾随空格

故障排除

`get-member` cmdlet

邮件解析

网站解析

使用新的日志文件

T-SQL 语句

提取所有数据库列表

内存消耗

已用内存

页面读取/秒

页面写入/秒

读取/写入密集型

`select @@version`

版本

空白

U

统一日志系统 (ULS) 查看器

字母顺序列表

管理中心

清除筛选器

清除格式

`Clear-SPLogLevel`

cmdlet 描述

配置诊断日志记录

关联

关联 `ActivityID`

`Ctrl+F`

自定义事件 ID

自定义格式

默认视图

从筛选器中删除行

事件 ID 1148

事件 ID 6398

事件 ID 6801

文件菜单

筛选器图标

泛洪保护

转到时间

ID

定位日志

默认位置中的日志

合并日志文件

实时源持续时间

最近文件列表

移除筛选器

保存工作区

通过...搜索

智能高亮功能

技术细节

跟踪关联 ID

尾随空格

树视图显示

使用书签

使用 `F3`

用户配置文件服务应用程序代理

窗口菜单

`Upgrade-spcontentdatabase256`

另请参阅 PowerShell

使用情况日志记录数据库

用户策略

`PolicyRoleBindings`

用户配置文件服务

访问隐藏的用户列表

Active Directory

目录复制更改

事件 ID 22

事件 ID 234

事件 ID 1001、1004 或 1015

事件 ID 6398

额叶切除术

多字符串值

MySite Web 应用程序

个人网站实例化

移除孤立的 MySite 主机 URL

SID 不匹配

网站集

无法处理 put 消息

用户配置文件同步

Active Directory

清除 SharePoint 配置缓存

COM + 安全

创建

删除计时器作业

ERR_CONFIG_DB

场帐户

关键用户属性

官方下载位置

`psconfiggui.exe`

使用 PowerShell 删除数据

删除 ForeFront 标识服务

`SSMS`

停止使用 PowerShell

故障排除步骤

`ULSViewer`

V

变量实例化

`Get-Member` 的别名

点源

发布基础架构

Web 应用程序

动词-名词格式

`Clear-SpLoglevel`

`traceseverity VerboseEx`

`VerboseEx`

`VerboseEx` 日志条目

虚拟映射文件夹

向后兼容性

`controltemplates`

文件系统上的 CU 级别

`layouts`

登录

`Microsoft.SharePoint.dll` 文件

`vti_adm` 虚拟目录

`vti_bin` 虚拟目录

Visual Studio (VS)

W, X

Waite, J.

Webalizer

数据网格选择

德语版

安装

日志文件分析

Web 应用程序，`get-spsolution`

`web.configs`

事件严重性

失败请求跟踪

文件系统

查找修改

网站级别

`YSOD`

Web 服务

`ACL`

`allwebs` 属性

`applicationhost.config` 备份

IIS 中的应用程序池

清除日志

`compmgmt.msc`

配置诊断日志记录

配置 SMTP 以记录日志

配置使用情况和数据收集

关联 ID

默认位置

点源

放置文件夹

启用电子邮件的列表

筛选当前日志

`GAC` 文件

`get-member` cmdlet 故障排除工具

`hosts` 文件

索引位置

Internet

查询列表

最小权限场

库和列表

网站集中的列表

日志文件

日志记录选项

`MX` 记录

`Ping <hostname>`

重置到服务器

服务应用程序

SMTP 和错误日志

`SPList`

系统日志

跟踪严重性

ULS 日志记录位置

ULS 日志

Windows 事件日志

`WSS_WPG` 组完全控制

Wiedemeyer, M.

Windows 2008 R2 操作系统

Windows 事件日志

Windows 开放平台接口 (WOPI)

Windows 操作系统命令

Windows 进程激活服务 (WAS)

`Wireshark`

捕获

比较运算符

对话菜单

显示筛选器

筛选运算符

IPv4 选项卡

`MAC`

名称解析复选框

相关和不相关的数据包

万维网服务进程 (`w3wp`)

`WSP`

Y, Z

黄屏死机 (`YSOD`)

自定义错误

`web.config`