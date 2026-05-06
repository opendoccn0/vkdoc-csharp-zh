# 向现有 TFS 安装添加其他应用程序层

-   按照前文所述安装 `TFS 2012`。
-   在 Team Foundation Server 管理控制台中，选择**仅配置应用程序层**。
-   在 **SQL Server 实例**对话框中，选择托管 TFS 配置数据库的 SQL Server。
-   从列表中选择此应用程序层将连接的数据库。
-   选择 TFS 服务的执行帐户。
-   选择身份验证方法。
-   最后，按照向导中的步骤完成操作，新的应用程序层即配置完成。

### 从早期 TFS 版本升级

如果您的组织已在用 TFS，则很有可能可以升级到 `TFS 2012`。您可以从以下早期 TFS 版本执行升级：

-   Team Foundation Server 2012 的开发者预览版或 BETA 版
-   带或不带 Service Pack 1 的 Team Foundation Server 2010
-   带 Service Pack 1 的 Team Foundation Server 2008

您可以选择两种升级路径。您可以升级 TFS 安装并继续使用现有硬件，也可以升级并将 TFS 迁移到新硬件。如果可能，我们建议迁移到新硬件，因为这样可以在出现问题时保留旧安装以进行回退。

## 保留现有硬件

要升级并保留现有硬件，请执行以下步骤：

-   确认您的操作系统和硬件受 `TFS 2012` 支持。
-   检查 SQL Server 是否为 2008 R2 或更高版本。如果不是，则需要先升级 SQL Server。
-   备份您的 TFS 数据。安装过程会删除您的数据库。
-   选择 TFS 将使用的帐户。默认是 `Network Service` 帐户。您可能希望继续使用旧帐户，但如果愿意，也可以选择 `Network Service` 帐户。
-   您需要通过控制面板卸载先前版本的 TFS。这看起来可能有风险，但卸载 TFS 不会删除 TFS 数据库。我们始终可以通过还原和重新配置 TFS 数据库来重新创建应用程序层。
-   如果 SharePoint 运行在非 TFS 计算机上，您还需要卸载适用于 SharePoint 的 TFS 扩展。如果 SharePoint 运行在 TFS 服务器上，则在卸载先前 TFS 版本时，这些扩展将自动移除。
-   从产品 DVD 运行 Team Foundation Server 安装程序，然后使用**升级配置**向导升级您的安装。
-   按照屏幕上的所有说明操作。

## 迁移到新硬件

要升级到 `TFS 2012` 并迁移到新硬件：

-   确认您的操作系统和硬件受 `TFS 2012` 支持。
-   备份您的 TFS 数据，以便在新机器上还原。
-   选择 TFS 将使用的帐户。默认是 `Network Service` 帐户。您可能希望继续使用旧帐户，但如果愿意，也可以选择 `Network Service` 帐户。
-   在您选择的服务器上安装 SQL Server 2008 R2 或 2012。请务必先检查所有 SQL Server 要求。有关更多详细信息，请查看 [`msdn.microsoft.com/en-us/library/dd631907(v=vs.110`](http://msdn.microsoft.com/en-us/library/dd631907(v=vs.110))。如果您要使用现有服务器，则需要确认其满足系统要求。
-   在 SQL Server 上安装并配置 Reporting Services 和 Analysis Services（如果尚未安装）。请记住，报表服务器不能与其他应用程序共享，因为 TFS 需要专用的报表服务器。如果您的报表服务器与 Team Foundation Server 不在同一台服务器上，则用于安装 Team Foundation Server 的帐户需要添加到报表服务器上的 `Administrators` 安全组中。这使安装程序能够配置报表服务器以与 Team Foundation Server 协同工作。
-   在升级期间，您可以通过以下任一方式设置用于报告的 SQL Server：
    -   您不必使用与早期 Team Foundation Server 版本相同的报表服务器。
    -   您不必为报表服务器使用与数据库引擎相同的 SQL Server 实例。
    -   您可以使用多台服务器来托管报表服务器。
-   确认您已配置所有 SQL Server 实例以满足 Team Foundation Server 的最低要求。
-   如果您想继续使用门户，请设置您的 SharePoint 产品。请在启动 TFS 升级之前执行此操作。与安装期间不同，您不能在 Team Foundation Server 升级期间安装 SharePoint Foundation 2010。对于 SharePoint，您有以下安装方式：
    -   在将用于 TFS 的同一新硬件上安装 SharePoint
    -   在与新 TFS 不同的硬件上安装 SharePoint
    -   继续使用已安装并在与您将安装新 TFS 不同的硬件上运行的 SharePoint 安装。
-   安装 Team Foundation Server，并使用 Team Foundation Server 配置工具还原您在此清单中先前备份的数据，并配置升级。
-   如果您安装了 Microsoft Office SharePoint Server 2007 或 SharePoint Server 2010，则必须配置您为 Team Foundation Server 创建的企业应用程序定义。

完成上述任一升级路径中的步骤后，请按照 [`msdn.microsoft.com/en-us/library/dd631898(v=vs.110`](http://msdn.microsoft.com/en-us/library/dd631898(v=vs.110)) 中的步骤配置升级。请注意，根据您从哪个先前版本升级，步骤会有所不同。

