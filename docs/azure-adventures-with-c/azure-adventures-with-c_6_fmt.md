# 10. 虚拟网络

在本章中，我们将添加一个虚拟网络作为资源的额外安全层。这将有助于确保只有授权的流量才能访问我们的资源。此外，设置虚拟网络将有助于防止未经授权的访问并保护敏感数据。通过为资源之间的通信创建边界和规则，我们可以更有效地控制流量。

虚拟网络不是物理网络，而是一个软件定义的网络，它允许更大的灵活性和安全措施。这一额外的安全层将让我们高枕无忧，因为知道我们的资源能更好地免受潜在威胁。它本质上是自己在云中的网络表示，包含一系列 IP 地址、子网以及相关的网络设备，例如网络安全组 (NSG)。虚拟网络提供资源、Internet 和本地网络之间的安全通信。

网络安全组包含允许或阻止来自特定 IP 地址、端口或虚拟网络的流量的规则。每条规则都有自己的优先级。优先级设置得越高，它相对于其他规则的优先级就越高。

图 10-1 展示了我们如何使用虚拟网络连接存储帐户和 Azure 函数。它们通过使用服务端点进行连接。服务端点是进出虚拟网络通信的入口点。现在它们可以安全地相互通信，而无需穿越公共 Internet。但是，服务对于虚拟网络外部的资源仍然是可见的。

![](img/616843_1_En_10_Fig1_HTML.jpg)
一个图表说明了带有服务端点的虚拟网络。它包括存储帐户和 Azure 函数。

图 10-1
带有服务端点的虚拟网络

图 10-2 展示了虚拟网络内私有端点之间通信流的可视化表示。在这种情况下，私有端点能够安全地交换数据，而不会暴露于公共 Internet。传输的数据通过加密隧道发送，以确保隐私和安全。此解决方案非常适合需要严格数据安全措施的组织。但是，它比其他解决方案消耗更多资源，并且可能需要更多维护。

![](img/616843_1_En_10_Fig2_HTML.jpg)
一个图表说明了带有私有端点的虚拟网络。它包括存储帐户和 Azure 函数。

图 10-2
带有私有端点的虚拟网络

## 使用 Bicep 部署虚拟网络

在清单 10-1 的 ARM 模板中，`networkSecurityGroup`资源被定义为名称`adventure-nsg`，并带有一个空的`securityRules`数组，这表明此时尚未设置任何特定的流量规则。`location`属性通常指代部署网络安全组（NSG）的 Azure 区域，并假定该属性已在模板的其他位置定义。

`vnet`资源被命名为`adventure-vnet`，并且也被分配了一个`location`。`addressSpace`属性定义了虚拟网络将使用的 IP 范围。`subnets`数组包含一个名为`adventure-subnet`的独立子网，该子网使用了与虚拟网络相同的地址前缀。该网络子网通过`networkSecurityGroup`字段（其中包含网络安全组的 ID）链接到之前指定的网络安全组（NSG）。此外，还为多个服务端点设置了`serviceEndpoints`，允许它们使用该子网。

```
param location string = resourceGroup().location
resource networkSecurityGroup 'Microsoft.Network/networkSecurityGroups@2023-09-01' = {
  name: 'adventure-nsg'
  location: location
  properties: {
    securityRules: []
  }
}
resource vnet 'Microsoft.Network/virtualNetworks@2023-09-01' = {
  name: 'adventure-vnet'
  location: location
  properties: {
    addressSpace: {
      addressPrefixes: [
        '10.0.0.0/24'
      ]
    }
    subnets: [
      {
        name: 'adventure-subnet'
        properties: {
          addressPrefix: '10.0.0.0/24'
          networkSecurityGroup: {
            id: networkSecurityGroup.id
          }
          serviceEndpoints: [
            {
              service: 'Microsoft.AzureActiveDirectory'
              locations: [
                '*'
              ]
            }
            {
              service: 'Microsoft.Sql'
              locations: [
                '*'
              ]
            }
            {
              service: 'Microsoft.KeyVault'
              locations: [
                '*'
              ]
            }
            {
              service: 'Microsoft.Storage'
              locations: [
                '*'
              ]
            }
            {
              service: 'Microsoft.Web'
              locations: [
                '*'
              ]
            }
          ]
          delegations: [
            {
              name: 'Microsoft.Web.serverFarms'
              properties: {
                serviceName: 'Microsoft.Web/serverFarms'
              }
            }
          ]
        }
      }
    ]
  }
}
```

清单 10-1
虚拟网络脚本

### 连接 Azure Functions

清单 10-2 是上一个虚拟网络脚本的延续。它展示了如何将虚拟网络连接到 Azure Functions。这种集成允许 Azure Functions 在同一网络内安全地与其他 Azure 服务通信。这是在`properties`设置中完成的，我们在其中提供了之前创建的 vnet 对象中的子网 ID。

```
resource functionApp 'Microsoft.Web/sites@2023-01-01' = {
  name: 'adventure-network'
  kind: 'functionapp'
  location: location
  properties: {
    virtualNetworkSubnetId: vnet.properties.subnets[0].id
  }
  // 为简洁起见，省略了其他属性
}
```

清单 10-2
用于函数的虚拟网络

### 连接 Key Vault

清单 10-3 展示了如何将虚拟网络与 Key Vault 资源集成。这是在`networkAcls`属性中完成的。我们将默认操作设置为拒绝所有网络流量，然后指定了包含子网 ID 的 `virtualNetworkRules` 属性以绕过此规则。如果你打算通过门户访问该保管库，请记得在脚本中添加你当前的公共 IP，或者在资源的“网络”选项卡中添加。

```
resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: 'adventure-kv'
  location: location
  properties: {
    tenantId: subscription().tenantId
    sku: {
      family: 'A'
      name: 'standard'
    }
    networkAcls: {
      bypass: 'None'
      defaultAction: 'Deny'
      ipRules: []
      virtualNetworkRules: [
        {
          id: vnet.properties.subnets[0].id
          ignoreMissingVnetServiceEndpoint: false
        }
      ]
    }
    accessPolicies: []
  }
}
```

清单 10-3
带有虚拟网络的 Key Vault 资源

### 连接存储帐户

清单 10-4 展示了如何与存储帐户集成。我们将`allowBlobPublicAccess`标志设置为 false，以便只有授权用户才能访问 Blob。在`networkAcls`对象属性中，我们拒绝所有操作，并在`virtualNetworkRules`属性中添加了一条虚拟网络规则，以仅允许来自特定虚拟网络的访问。

```
resource storageAccount 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: 'adventurestorage'
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    supportsHttpsTrafficOnly: true
    allowBlobPublicAccess: false
    networkAcls: {
      bypass: 'None'
      virtualNetworkRules: [
        {
          id: vnet.properties.subnets[0].id
          action: 'Allow'
        }
      ]
      defaultAction: 'Deny'
    }
    minimumTlsVersion: 'TLS1_2'
  }
  // 为简洁起见，省略了其他属性
}
```

清单 10-4
用于存储帐户的虚拟网络

### 连接 SQL Server

默认情况下，SQL Server 禁止公共访问，你需要启用“允许 Azure 服务连接到服务器”选项。这可以通过创建虚拟网络并将其添加到其中来改进。

最后，在清单 10-5 中，我们将虚拟网络与 SQL Server 集成。在“property”对象中，我们将`virtualNetworkSubnetId`属性设置为虚拟网络子网 ID。在此示例中，我们使用`resourceId`函数来拼接资源 ID。

```
resource server 'Microsoft.Sql/servers@2020-11-01-preview' = {
  name: 'adventure-server'
  location: location
  // 为简洁起见，省略了其他属性
}
resource serverName_subnet 'Microsoft.Sql/servers/virtualNetworkRules@2021-02-01-preview' = {
  parent: server
  name: 'adventure-subnet'
  properties: {
    virtualNetworkSubnetId: resourceId('Microsoft.Network/virtualNetworks/subnets', 'adventure-vnet', 'adventure-subnet')
    ignoreMissingVnetServiceEndpoint: false
  }
}
清单 10-5
用于 SQL Server 的虚拟网络
```

部署脚本后，你可以转到 Azure 门户中的“网络”选项卡查看虚拟网络配置。每个资源都可能有一组不同的可用选项供查看和修改。在 Key Vault 和 SQL Server 资源中，你必须将你的 IP 地址添加到防火墙规则中，以便它们可以被访问。

## 手动创建和配置

虚拟网络的创建也可以通过用户界面完成。要创建虚拟网络，请遵循以下步骤：

![](img/616843_1_En_10_Fig3_HTML.jpg)

虚拟网络创建页面的截图。第一部分包含虚拟网络的描述。第二部分包含订阅和资源组的下拉菜单。第三部分包含区域和虚拟网络名称的下拉菜单。

图 10-3

创建虚拟网络

*   在市场中搜索“虚拟网络”。
*   点击“创建”按钮。
*   输入所需的值，例如名称、区域、订阅和资源组，如图 10-3 所示。
*   转到“查看 + 创建”，然后点击“创建”按钮。

现在，我们需要将你的虚拟网络连接到 Azure Functions：

![](img/616843_1_En_10_Fig4_HTML.jpg)

出站流量配置的截图。

图 10-4

Azure Functions 的出站配置

*   转到你的 Azure Functions 资源。
*   在“设置”部分中，转到“网络”。
*   点击“虚拟网络集成”旁边的“未配置”，如图 10-4 所示。

![](img/616843_1_En_10_Fig5_HTML.jpg)

虚拟网络集成页面的截图。它包含一个用于选择虚拟网络的下拉菜单和一个用于输入子网的文本框。

图 10-5

向 Azure Functions 添加虚拟网络

*   点击“添加”按钮。
*   如图 10-5 所示，选择你的虚拟网络并保存。

要将虚拟网络连接到你的存储帐户：

*   转到该资源。
*   转到“网络”选项卡。
*   选择“启用来自所选虚拟网络和 IP 地址的公共访问”选项。
*   点击“添加”按钮，选择你的虚拟网络，然后保存。

现在，你的存储帐户已禁止从公共互联网访问，但仍可被你的 Azure Functions 使用。

## 使用其他服务配置网络

虚拟网络主题是一个广泛而复杂的课题，需要仔细关注细节。遵循文档中概述的正确步骤对于确保成功集成至关重要。PaaS 中可用的大多数资源都可以轻松地与虚拟网络集成。

如果你打算使用专用链接（使用专用终结点），你还需要使用其他 Azure 服务来为你的 Azure Functions 提供互联网访问。对于更复杂的解决方案，例如与本地网络集成，你可能需要使用 Express Route。你可以使用 Azure VPN 解决方案将访问权限限制为仅限特定的 IP 地址，但这需要在客户端的 PC 上安装软件。

## 总结

学完本章后，你将清楚地了解如何在虚拟网络配置中管理和保护资源。你可以利用这一额外层来增强安全性并更好地控制对资源的访问。你还学习了如何实施和执行适当的防火墙规则以确保资源的可访问性。你始终可以在 Microsoft 官方文档中搜索更高级的解决方案。

索引

A
`AcquireLeaseOnBlob` 方法
Application Insights
警报
应用程序映射
Bicep
失败
指标
项目集成
读取日志
资源搜索
日志
服务事务搜索
工作簿
工作区

App Service 环境 (`ASE`)
`Azure CLI`
组件
数据备份策略
定价
资源
安全性

Azure Functions
`Always On` 功能
异步处理
身份验证
优势
数据处理/转换
部署应用程序
持久函数
事件处理
示例
外部服务
第一个函数
函数链
托管计划
中间件函数
门户
程序类
读取参数
实时数据流
请求对象
资源
资源可视化工具
响应对象
REST API
结果/检查状态
路由
缩放

Azure 门户
`Bicep CLI`
自定义自动缩放
基础设施
实例
手动
计划任务
标签
计时器触发器

Azure 门户

Azure 资源管理器 (`ARM`)

B
Bicep

Blob
访问密钥
应用程序设置
`Azurite`
构造函数/`CreateBlobContainer` 方法
删除
下载
环境变量
`HTTP` 函数
接口
本地设置文件
管理
名称
释放方法
资源类型
`SAS` 令牌
`UploadBlob` 方法

C
云计算
优势
`SaaS`/`PaaS`/`IaaS`
命令行界面 (`CLI`)
`CreateBlobContainer` 方法

D
`DownloadTo` 方法

持久函数
链式模式
扇出/扇入模式
人机交互模式
监控模式

E
事件网格
Azure 服务
`bicep`，预配事件
`CloudEvent` 云事件，接收
组件
创建
创建事件处理程序
传递机制
开发者
示例
运行
事件订阅，创建
`EventTrigger` 方法

F
先进先出 (`FIFO`) 原则

G, H
`GetAccessToken` 方法
`GetBlobClient` 方法
`GetCertificateAsync` 方法
`GetDataAsync` 方法
`GetEntityAsync` 方法
“获取共享访问签名” 方法
图形用户界面 (`GUI`)

I, J
基础设施即服务 (`IaaS`)
`Invoke` 方法

K
密钥保管库
应用权限
`bicep` 脚本，部署
合规性
创建证书
创建函数
创建机密
创建
恢复机密
机密
`Kusto` 查询语言 (`KQL`)

L
本地冗余存储 (`LRS`)

M
托管标识/`RBAC`
`Entra ID`
密钥保管库
托管标识，Azure Functions
服务总线
存储资源
系统分配标识
用户分配标识

N, O
网络安全组 (`NSG`)
`NuGet` 包

P
平台即服务 (`PaaS`)

Q
队列

R
基于角色的访问控制 (`RBAC`)

S
`SendEventGridEventAsync` 方法
`SendEventGridEvent` 方法
`SendingNotification` Activity 方法
`SendMessageAsync` 方法
`SendMessage` 方法

服务总线
`AMQP`
应用程序和服务
`bicep`，部署资源
使用队列
使用主题
创建
创建队列
筛选选项
消息属性
按顺序
发布者
队列
主题/订阅
`SetPermissions` 方法

单页应用程序 (`SPA`)
软件即服务 (`SaaS`)

SQL Server
优势
创建函数
创建数据库
部署函数
准备数据

存储帐户
优势
Blob
数据结构
部署资源管理器
队列
`FIFO`
`HTTP` 触发器
`incoming-reports`
`incoming-message`
`QueuesService` 类
触发器
表
构造函数
定义 `HTTP` 触发器函数
`IAdventureTable` 接口
键值结构
方法
`ReportModel` 类

T
`TryGetValue` 方法

U
`UpdateEntityAsync` 方法
`UploadBlob` 方法

V, W, X, Y
虚拟网络
`bicep`
连接 Azure Functions
密钥保管库，连接
脚本
SQL Server，连接
存储帐户
`vnet` 资源
配置网络，其他服务
创建/配置，手动
定义
专用终结点
规则
服务终结点

Z
区域冗余存储 (`ZRS`)