# TFS 安装、升级和管理

在上一章中，我们讨论了 TFS 的架构。我们还介绍了一些基本的实施规划。在本章中，我们将进一步探讨，了解我们拥有的不同 TFS 安装选项。我们还将介绍一些常见的升级场景，并了解将 TFS 2012 之前的实例升级到 2012 所需执行的操作。

## 安装选项

运行 TFS 安装程序时，安装向导会尝试在您的机器上安装核心组件。在第一个安装页面上，您可以选择这些组件的安装位置（参见图 31-1）。请务必选择一个合适的位置，因为以后更改位置总是不太方便。

![9781430243441_Fig31-01.jpg](img/9781430243441_Fig31-01.jpg)

图 31-1. 开始安装 TFS 核心组件

点击 `Install Now` 开始安装。核心组件安装完成后，您将进入 TFS 配置中心，如图 31-2 所示。

![9781430243441_Fig31-02.jpg](img/9781430243441_Fig31-02.jpg)

图 31-2. 用于安装 TFS 的 TFS 配置中心

我们可以看到，我们可以选择配置 Team Foundation 应用程序服务器以及生成服务。现在，让我们先关注 TFS 应用程序服务器。

我们可以通过四种不同的方式配置 TFS：

- 基本
- 高级
- 仅应用程序层
- 升级

现在，让我们更详细地了解一下这些安装方式。

### 基本

如果我们希望快速启动并运行单服务器 TFS 安装，可以选择 TFS 的基本安装。如果我们想搭建一个最小的开发环境，TFS 基本安装甚至可以在客户端操作系统上运行。

如果需要，我们可以添加核心 TFS 功能（例如工作项跟踪、版本控制和生成）之外的功能，并在项目中获得报告功能以及团队门户。如果我们想要报告功能，则需要在安装 TFS 之前安装 `SQL Server`。如果我们不需要报告功能，可以让 TFS 安装程序为我们安装 `SQL Server Express`。

如果需要，`Team Foundation Server` 可以为我们安装 `SharePoint 2010`，但我们也可以使用基本配置向导来使用现有的 `SharePoint` 产品安装。这是 TFS 2012 的新功能，非常棒，因为我们既获得了基本安装的简便性，又可以使用非 `Team Foundation Server` 附带的 `SharePoint` 产品版本。如果 `SharePoint` 未安装在与 TFS 应用程序层相同的服务器上，则需要在 `SharePoint` 服务器上安装 `SharePoint TFS` 扩展。`SharePoint TFS` 扩展会安装 TFS 特定的 `SharePoint` 功能，例如 Web 部件。

![image](img/sq.jpg) **注意** 如果您自行安装 `SQL Server` 实例，请安装 `SQL Server 2008 R2` 或 `SQL Server 2012`。要完成 TFS 安装，您还必须安装以下 `SQL Server` 功能：`数据库引擎`、`全文搜索`、`Analysis Services` 和 `Reporting Services`。安装 `SQL Server` 后，请将 `Analysis Server` 配置为自动故障转移。

标准安装非常简单，几乎不需要用户交互。以下是您需要遵循的步骤：

- 在 `Team Foundation Server` 配置工具中，选择 `Basic`、`Start Wizard`。将出现基本配置向导。
- 阅读欢迎屏幕，然后选择 `Next`。
- 执行图 31-3 所示的以下操作之一：

![9781430243441_Fig31-03.jpg](img/9781430243441_Fig31-03.jpg)

图 31-3. 选择安装 `SQL Server Express` 或使用现有的 `SQL Server`

- 选择 `Install SQL Server Express` 以在 `SQL Server Express` 实例上托管配置数据库，然后选择 `Next`。
- 选择 `Use an existing SQL Server Instance` 以在现有的 `SQL Server` 实例上托管配置数据库，然后选择 `Next`。然后，在 `SQL Server Instance` 中，键入运行 `SQL Server` 的服务器名称或将要托管配置数据库的命名实例，然后选择 `Next`。选择 `Test` 以测试与 `SQL Server` 的连接。
- 查看下一个屏幕上的信息，然后选择 `Next`。向导将验证您的配置。
- 验证完成后，选择 `Configure`（见图 31-4）。向导将应用配置设置。

![9781430243441_Fig31-04.jpg](img/9781430243441_Fig31-04.jpg)

图 31-4. 开始 TFS 配置

- 选择 `Next`。
- 选择 `Close`。
- 选择 `Close`，然后完成操作。将出现 `Team Foundation Server` 管理控制台。我们将在本章后面更详细地介绍这一点。

### 高级

如果我们需要配置更复杂的 TFS 设置，可以使用高级配置。此选项允许我们在多台服务器上安装和配置 TFS，并且让我们对可用选项拥有更多控制权。

我们拥有的一些选项包括使用现有的 `SQL Server` 或 `SharePoint` 服务器来托管团队项目或 TFS 数据。我们还可以将 TFS 及其配置数据库放置在不同的服务器上。

如果我们没有可用的现有服务器，我们也可以选择在新的独立服务器上安装 `SQL Server` 和 `SharePoint`。这些安装也可以托管在不同的服务器上。如果使用多台服务器，您可以在 `Team Foundation Server` 和配置数据库之间分配负载，或者确保报告或门户网站等功能所需的先决条件服务器软件在性能足够的硬件上运行。

![image](img/sq.jpg) **注意** 不要将多服务器安装与 `Team Foundation Server` 提供的横向扩展功能混淆。横向扩展功能包括创建 `Team Foundation Server` 场以及将团队项目集合添加到不属于 `Team Foundation Server` 原始部署的 `SQL Server` 实例的能力。但是，这些横向扩展功能不属于上述高级设置方案的一部分。

如果在多台服务器上配置 TFS，还必须考虑用户帐户。您的网络中需要一个 `Active Directory` 域，因为您不能使用本地帐户。确保用于安装 `Team Foundation Server` 的帐户是您将安装 `Team Foundation Server` 的服务器上 `Administrators` 安全组的成员。请务必让您的基础架构团队参与此过程，以免以后遇到问题。

如果您计划配置报告功能，您还必须是运行 `SQL Server Reporting Services` 的服务器上 `Administrators` 安全组的成员。如果您计划配置 `SharePoint` 产品，您必须是 `SharePoint` 管理中心站点上 `Farm Administrators` 组的成员。

另外，请确保您已记下将用于安装 `Team Foundation Server`、`SQL Server` 和 `SharePoint` 产品的服务帐户。

使用高级选项配置 TFS 安装所需遵循的步骤可在 [`msdn.microsoft.com/en-us/library/dd631919(v=vs.110`](http://msdn.microsoft.com/en-us/library/dd631919(v=vs.110)) 找到。由于步骤太多，我们在此不一一介绍。请参阅此网页以获取相关说明。

### 应用程序层

如果您的组织中已有 TFS 服务器安装，您可以通过“仅应用程序层”配置选项来改善性能或修复 TFS 安装。使用此选项的原因有很多：

- 您可能希望通过添加新的 TFS 服务器并创建服务器场来为 TFS 安装构建冗余。这需要在参与服务器上安装和配置网络负载平衡。这还要求应用程序层和配置数据库安装在不同的服务器上。
- 您可能希望通过向场中添加 TFS 服务器来提高 TFS 安装的速度。横向扩展部署还应使用负载平衡解决方案来均匀地分配场上的负载。
- 您的 TFS 应用程序层可能因某种原因发生故障，需要更换。
- 也许服务器硬件正在过时，您需要将 TFS 应用程序层迁移到另一台服务器。

![image](img/sq.jpg) **注意** 您必须使用域帐户作为服务帐户 (`TFSSERVICE`) 来安装 TFS 2012；否则，您必须更改为域帐户。