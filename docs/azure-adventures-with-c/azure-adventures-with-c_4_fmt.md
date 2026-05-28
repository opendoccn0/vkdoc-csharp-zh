# 4. 存储帐户

存储帐户是 Azure 中一个重要的组成部分，它允许您存储和管理各种类型的数据。本章将向您介绍使用存储帐户的优势和好处，例如安全性、可伸缩性、性能和可用性。此外，您还将了解存储帐户可以提供的多种存储服务，包括队列、表和 Blob。通过本章的学习，您将能够根据自己的需求和场景建立并配置一个存储帐户。

`Blob` 是一种二进制大型对象，能够存储任何类型的数据，包括文本文件、照片、音频文件、电影、文档等。`Blob` 存储在容器中，容器是具有共享元数据和访问控制的 `Blob` 的逻辑集合。

队列是一种符合先进先出 (FIFO) 原则的数据结构。应用程序需要异步处理的消息存储在队列中。队列服务存储队列，并提供用于添加、删除和管理队列及消息的功能。

表可以按行和列存储结构化或半结构化数据。可以使用一个键或键组合高效查询的数据存储在表中。表服务存储表，并提供用于添加、删除和管理表及实体的功能。表允许灵活的模式，因此可以自定义每个实体的属性。

## 如何部署

您可以通过 Azure 门户部署存储帐户资源。登录到门户上的帐户，搜索“存储帐户”类型的资源，选择所有必填字段（名称和 `SKU` 级别 – `LRS` 应该足够），然后选择要创建它的订阅和资源组。单击“查看 + 创建”按钮；要确认，请单击“创建”。

```
resource storageAccount 'Microsoft.Storage/storageAccounts@2023-01-01' = {
name: 'azureadventureaccount'
location: resourceGroup().location
sku: {
name: 'Standard_LRS'
}
kind:'StorageV2'
properties: {
supportsHttpsTrafficOnly: true
encryption: {
services: {
blob: {
enabled: true
}
queue: {
enabled: true
}
}
}
accessTier:'Hot'
minimumTlsVersion:'TLS1_2'
}
}
清单 4-1
部署存储帐户
```

清单 4-1 展示了一个可用于部署的包含存储帐户的脚本示例。其中为 `azureadventureaccount` 设置了一个名称；该名称最多 24 个字符，并且只允许使用小写字母和数字。它必须是全局唯一的。该名称将用作访问存储帐户的 URL 的一部分。

然后，`SKU` 设置为标准 `LRS`。所有类型的 `SKU` 都在第一章“数据备份”部分中进行了描述。`kind` 属性设置了存储帐户的版本。目前，最新版本是版本 2。

然后，仅 HTTPS 流量选项设置为 `true`，并且出于安全原因，为 `Blob`、队列和表启用了加密。这确保了存储在这些实体中的数据受到保护且安全。

访问层设置为 `热层`。当 `Blob` 被频繁访问和更改时，此选项成本较低。另一个选项是将访问层设置为 `冷层`。此选项降低了访问频率较低的 `Blob` 的成本。但是，它可能会增加这些 `Blob` 的检索时间。

`Bicep` 脚本可能包含更多功能，例如虚拟网络集成和 `RBAC` 设置。

### 清单 4-2：存储帐户的服务

```
resource queueService 'Microsoft.Storage/storageAccounts/queueServices@2023-01-01' = {
parent: storageAccount
name: 'default'
properties: {}
}
resource blobService 'Microsoft.Storage/storageAccounts/blobServices@2023-01-01' = {
parent: storageAccount
name: 'default'
properties: {}
}
resource azureAdventureQueue 'Microsoft.Storage/storageAccounts/queueServices/queues@2023-01-01'  = {
parent: queueService
name: 'azure-adventure-queue'
properties: {}
}
resource azureAdventureContainer 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-01-01' = {
parent: blobService
name: 'azure-adventure-reports'
properties: {}
}
resource tableService 'Microsoft.Storage/storageAccounts/tableServices@2023-01-01' = {
parent: storageAccount
name: 'default'
properties: {}
}
resource azureAdventureTable 'Microsoft.Storage/storageAccounts/tableServices/tables@2023-01-01' = {
parent: tableService
name: 'azure-adventure-table'
properties: {}
}
```

清单 4-2 中的脚本片段是一个示例，展示了如何使用 Bicep 语言在 Azure 中创建和配置各种类型的存储资源。

前两行代码在存储帐户下创建了一个队列服务和一个 Blob 服务。

接下来的两行代码在相应的服务下创建了一个队列和一个容器。队列名为 `azure-adventure-queue`，将用于存储消息。容器名为 `azure-adventure-reports`，将用于存储报告。

最后两行代码在存储帐户下创建了一个表服务和一个表。表服务允许将结构化数据存储在表中，可以使用 OData 协议进行查询。表名为 `azure-adventure-table`，将用于存储信息。

这段代码演示了如何以简洁一致的方式使用 Bicep 在 Azure 中创建各种类型的存储资源。它还展示了如何使用 `parent` 属性来指定资源之间的层级关系。

### Azure 存储资源管理器

为了给你提供示例，首先让我们安装 Azure 存储资源管理器，这是一个用于管理和操作 Azure 存储帐户的图形用户界面 (GUI) 应用程序。该应用程序提供了一种更简单的方式来导航和与你的存储帐户进行交互。

在你常用的搜索引擎中搜索“Azure 存储资源管理器”，并按照官方下载说明进行操作。安装完成后，运行该应用程序。图 4-1 在左侧显示了你的所有存储帐户列表。在这里，你可以轻松地管理和访问你的存储资源。在每个存储帐户下，你都会找到可以与之交互的容器、文件共享和队列。

![图 4-1](img/616843_1_En_4_Fig1_HTML.jpg)
图 4-1：正在运行的 Azure 存储资源管理器

如果你在创建 Azure 函数时在向导中选择了 Azurite 选项（如图 4-2 所示），你应该会看到如图 4-3 所示的日志。这些日志包含有关在后台运行 Azurite 模拟器的信息。加载解决方案后，你可以运行 Azure 存储资源管理器来访问存储帐户，创建一个示例容器或文件夹，并上传一个文件。

![图 4-2](img/616843_1_En_4_Fig2_HTML.jpg)
图 4-2：为运行时使用 Azurite 模拟器

![图 4-3](img/616843_1_En_4_Fig3_HTML.jpg)
图 4-3：Visual Studio 输出日志

图 4-4 展示了当你连接到存储帐户时它的样子。我创建了一个名为 `documents` 的容器。在其中，我上传了两个文档并创建了一个文件夹。为了练习，请尝试执行相同的操作。容器名称最多可包含 63 个字符，并且必须是小写字母或数字。内部的目录可以包含大小写字母、数字和特殊字符的组合。

![图 4-4](img/616843_1_En_4_Fig4_HTML.jpg)
图 4-4：包含文件夹和文档的存储帐户模拟器

在图 4-5 中，你可以看到“操作”菜单。除了删除、打开或刷新等显而易见的操作外，还可以执行一些其他操作，这些操作对于管理内容或自定义设置非常有用。

![图 4-5](img/616843_1_En_4_Fig5_HTML.jpg)
图 4-5：容器可用的操作

“设置公共访问级别”按钮允许你更改资源的公共访问设置。有三个级别可供选择：

*   无公共访问权限 – 将设置为私有访问，只有经过身份验证的用户才能访问。
*   对容器和 Blob 的公共读取访问 – 容器和 Blob 内的所有资源都将对公众开放读取。
*   仅对 Blob 的公共读取访问 – 容器中的每个 Blob 都可以被任何有互联网连接的人读取。

可以通过“获取共享访问签名”方法生成一个特殊的令牌，该令牌提供对容器或 Blob 的相对短期访问。图 4-6 显示了此令牌可用的所有选项。你可以选择令牌何时过期、何时生效，以及最重要的是，将授予哪些权限。你还可以选择设置 IP 范围或版本。

![图 4-6](img/616843_1_En_4_Fig6_HTML.jpg)
图 4-6：创建共享访问签名

这是一个带有 SAS 令牌的示例 URL 可能的样子：`http://127.0.0.1:10000/mydevaccount1/documents?sv=2018-03-28&st=2024-01-13T15%3A43%3A12Z&se=2024-01-14T15%3A43%3A12Z&sr=c&sp=rl&sig=Cg%2FLkEa1mu3Rn6muS7zmvB18Kb9MDqxW%2FwXAYxhY4s8%3D`。其中参数 `st` 代表开始时间，`se` 代表结束时间，`sr` 代表资源类型，`sp` 代表权限，`sig` 代表签名。

你可以使用此令牌或 URL，并将其共享给需要对资源进行短期访问的其他用户。他们可以使用它来查看或下载资源；这取决于与令牌或 URL 关联的给定权限。它可能是一个 Word 文档、演示文稿或一些重要的协议，需要安全地共享并由多人访问。

你可以通过单击“管理存储的访问策略”来设置访问策略。你可以将访问策略设置为在特定时间段内进行读取、添加、创建、写入或删除版本。你可以在创建 SAS 令牌时使用它。

“获取租约”按钮允许你在指定时间段内锁定对特定容器或 Blob 的访问。此锁定可防止在此期间执行任何其他操作。你仍然可以专注于自己的任务，而无需担心其他用户的干扰。当指定时间到期时，锁定会自动释放，其他用户可以对容器或 Blob 执行操作。这可以帮助你避免两个或多个用户同时尝试修改同一个容器或 Blob 并覆盖彼此工作的情况。你可以在按下“中断租约”按钮后释放锁定。

## Blob

有些解决方案的需求是存储、管理或处理文件。Azure 提供了一项服务来解决这个问题，那就是 Azure Blob 存储。对于希望最大化其数据存储能力的公司来说，这是一个可靠且安全的选择。它为保存大量非结构化文件并将其发送回来提供了高可伸缩性和高性能。它还提供了高级功能，例如数据加密和访问控制。

要保存 Blob，首先必须创建一个存储帐户；拥有存储帐户后，就可以在该帐户中创建一个容器。然后，你可以直接将 Blob 保存到容器中，或者在容器内创建子目录来组织你的 Blob。

### 通过 Azure Function 处理 Blob

借助 Azure Function，可以管理和修改 Azure 存储账户中的 Blob。Azure Function 提供了一种便捷的方式，用于对 Blob 执行各种操作，例如上传、下载和删除。此外，你还可以使用 Azure Function 执行复制和移动 Blob 等操作。Azure Function 简化了 Blob 管理，并允许与其他 Azure 服务无缝集成。

要在函数中开始处理 Blob，请创建一个 HTTP 触发器类型的新项目，并在创建 Azure Function 时选择“使用 Azurite 作为运行时存储账户”选项。然后，使用 Visual Studio 中的包管理器工具，从 NuGet 源安装 `Azure.Storage.Blobs` 包。

Azure Portal 上存储账户资源站点的“访问密钥”部分包含连接字符串，你需要使用该字符串在本地对存储进行身份验证。要使用本地模拟器，请确保在项目中创建了 `local.settings.json` 文件，并且其 `AzureWebJobsStorage` 键的值设置为 `UseDevelopmentStorage=true`。文件内容应类似于代码清单 4-3 中的代码片段。在本地运行时，它将连接到 Visual Studio 中正在运行的 Azurite 模拟器。

```
```

{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "dotnet-isolated"
  }
}

### 代码清单 4-3
Azure Function 的本地设置文件

---

要对存储账户进行身份验证，你还需要从属性中获取连接字符串，并将其复制到 Azure Function 资源的环境变量中。请按照以下步骤操作：

![](img/616843_1_En_4_Fig7_HTML.jpg)

**图 4-7 存储账户访问密钥**
Azure Portal 中 Blob 访问密钥的屏幕截图。已选中“访问密钥”选项，其中列出了存储账户名称，后跟密钥 1 和密钥 2。这些密钥包括一个连接字符串和一个轮换密钥选项。

- 转到你的存储账户。
- 找到并单击“访问密钥”部分。
- 从“连接字符串”字段复制第一个值，如图 4-7 的屏幕截图所示。

![](img/616843_1_En_4_Fig8_HTML.jpg)

**图 4-8 应用程序设置**
“添加或编辑应用程序设置”的屏幕截图。其中列出了名称和值。下方提供了一个用于部署槽位设置的复选框。

- 转到你的 Azure Function。
- 转到“配置”。
- 你将看到所有应用程序设置。单击“新建应用程序设置”按钮。
- 输入 `AzureWebJobsStorage` 字符串作为键，输入连接字符串作为值，如图 4-8 所示。

下一步是创建一个示例 Blob 服务类。首先，创建一个接口，如代码清单 4-4 所示，该接口定义了与 Blob 服务交互的方法。

```csharp
public interface IBlobService
{
    string AcquireLeaseOnBlob(string blobName);
    BlobContainerClient CreateBlobContainer(string containerName = "reports");
    void DeleteBlob(string blobName);
    byte[] DownloadBlob(string blobName);
    string DownloadTextFile(string blobName);
    List<string> GetBlobsInFolder(string folderName);
    string GetSasTokenForBlob(string blobName);
    void ReleaseLeaseOnBlob(string leaseId, string blobName);
    void UploadBlob(string blobName, Stream blobContent);
    void UploadBlob(string blobName, Stream blobContent, string leaseId);
}
```

### 代码清单 4-4
Blob 服务的接口

---

然后将此接口实现到一个新的服务类中，但我们将逐步进行。首先，创建一个类、一个构造函数和 `CreateBlobContainer` 方法。代码清单 4-5 包含了新服务类的第一部分。我们定义了一个新的私有只读变量 `_configuration`，并在构造函数中使用 `IConfiguration` 接口对其进行初始化。此变量将用于访问配置设置。在 `CreateBlobContainer` 方法中，我们使用 `_configuration` 变量从配置设置中检索连接字符串。此变量直接作为参数添加到 `BlobServiceClient` 构造函数中，使我们能够连接到 Blob 存储解决方案。在新实例上，我们调用 `GetBlobContainerClient` 来获取 `BlobContainerClient` 类型的实例。此客户端允许你创建、更新、删除或检查容器是否存在。它还允许你删除、上传或下载容器内的 Blob。我们使用 `BlobServiceClient` 类中的 `CreateIfNotExists` 方法来创建容器（如果尚未创建）。方法完成后，我们返回一个新的容器客户端实例，以便在其他方法中使用。

```csharp
public class BlobService : IBlobService
{
    private readonly IConfiguration _configuration;

    public BlobService(IConfiguration configuration)
    {
        _configuration = configuration;
    }

    public BlobContainerClient CreateBlobContainer(string containerName = "reports")
    {
        var blobServiceClient = new BlobServiceClient(_configuration.GetValue("AzureWebJobsStorage"));
        BlobContainerClient containerClient = blobServiceClient.GetBlobContainerClient(containerName);
        containerClient.CreateIfNotExists();
        return containerClient;
    }
}
```

### 代码清单 4-5
构造函数和 `CreateBlobContainer` 方法

---

代码清单 4-6 展示了一个 `UploadBlob` 方法。它有一个参数 `blobName`（字符串类型，用于指定 Blob 名称）和一个 `blobContent`（流类型，用于文件内容）。在代码的第一行，我们使用之前的 `CreateBlobContainer` 来获取容器客户端实例，然后使用 `GetBlobClient` 方法获取给定 Blob 名称的 Blob 客户端实例。它允许你操作 Blob。第三行将流的内容上传到 Blob，并覆盖任何现有内容。在上传的第二个方法中，有第三个参数用于租约标识。当你上传文件时，作为第二个参数传递 `BlobUploadOptions`，并提供带有 `leaseId` 字符串的 `Conditions` 参数。这样，如果 Blob 上的租约处于活动状态，我们就可以上传文件。

```csharp
public void UploadBlob(string blobName, Stream blobContent)
{
    var containerClient = CreateBlobContainer();
    BlobClient blobClient = containerClient.GetBlobClient(blobName);
    blobClient.Upload(blobContent, true);
}

public void UploadBlob(string blobName, Stream blobContent, string leaseId)
{
    var containerClient = CreateBlobContainer();
    BlobClient blobClient = containerClient.GetBlobClient(blobName);
    blobClient.Upload(blobContent, new BlobUploadOptions
    {
        Conditions = new BlobRequestConditions
        {
            LeaseId = leaseId
        }
    });
}
```

### 代码清单 4-6
`UploadBlob` 方法

---

代码清单 4-7 展示了一个下载 Blob 并将其作为字节数组返回的方法。要下载的 Blob 的名称作为字符串参数传递给该方法。它创建一个 Blob 客户端对象，该对象通过名称引用要下载的特定 Blob。然后，它创建一个内存流对象，用于将下载的数据存储在内存中。之后，它调用 Blob 客户端对象的 `DownloadTo` 方法，该方法将 Blob 数据下载到内存流。最后，它调用内存流对象的 `ToArray` 方法，该方法将内存流中的数据转换为字节数组并返回。

```csharp
public byte[] DownloadBlob(string blobName)
{
    var containerClient = CreateBlobContainer();
    BlobClient blobClient = containerClient.GetBlobClient(blobName);
    MemoryStream ms = new MemoryStream();
    blobClient.DownloadTo(ms);
    return ms.ToArray();
}
```

### 代码清单 4-7
下载 Blob

# 清单 4-8：将 Blob 作为文本下载
清单 4-8 展示了一个从 Blob 存储下载文本文件并以字符串形式返回其内容的方法。它通过将 Blob 名称作为参数传递给 `GetBlobClient` 方法来创建一个 `BlobClient` 对象。该对象代表包含文本文件的 Blob。它调用了 Blob 客户端的 `DownloadContent` 方法，该方法返回一个包含 Blob 内容和元数据的 `Response<BlobDownloadResult>` 对象。然后我们访问 `Response<BlobDownloadResult>` 对象的 `Content` 属性，该属性会提供一个代表 Blob 内容的 `BinaryData` 对象。最后，我们调用 `BinaryData` 对象的 `ToString` 方法，将内容转换为字符串并返回。

```csharp
public string DownloadTextFile(string blobName)

{

    var containerClient = CreateBlobContainer();

    BlobClient blobClient = containerClient.GetBlobClient(blobName);

    var content = blobClient.DownloadContent();

    return content.Value.Content.ToString();

}
```

# 清单 4-9：删除 Blob
清单 4-9 展示了一个删除 Blob 的方法。它通过将 Blob 名称作为参数传递给容器客户端的 `DeleteBlob` 方法来创建一个 `BlobClient` 对象。在下一行，我们运行 `GetBlobClient` 来获取 Blob 客户端实例。我们调用 `DeleteIfExists` 方法。如果 Blob 存在，它将删除该 Blob。

```csharp
public void DeleteBlob(string blobName)

{

    var containerClient = CreateBlobContainer();

    var blobClient = containerClient.GetBlobClient(blobName);

    blobClient.DeleteIfExists();

}
```

# 清单 4-10：获取 Blob 名称列表
清单 4-10 展示了一个列出容器内所有 Blob 并返回包含其名称的列表的方法。该方法的参数是一个文件夹名称；它可以是一个包含几个子文件夹的前缀，例如 `reports/2024/01`。然后 `GetBlobs` 获取所有具有特定前缀的 Blob。在代码的最后一行，使用 LINQ（语言集成查询）的 `Select` 方法来生成一个仅包含 Blob 名称的列表。

```csharp
public List GetBlobsInFolder(string folderName)

{

    var containerClient = CreateBlobContainer();

    var blobs = containerClient.GetBlobs(prefix: folderName);

    return blobs.Select(blob => blob.Name).ToList();

}
```

# 清单 4-11：生成 SAS 令牌
清单 4-11 展示了一个为特定 Blob 生成并返回 SAS 令牌的方法。它通过将 Blob 名称作为参数传递给容器客户端的 `GetBlobClient` 方法来创建一个 `BlobClient` 对象。然后我们使用以下参数创建一个 `BlobSasBuilder` 对象：`BlobName`、`ResourceType`、`StartsOn` 和 `ExpiresOn`。根据解决方案的需求，还有更多可用的参数。资源类型可以是以下之一：

*   `b` – 如果是 Blob，则提供对 Blob 内容和元数据的访问权限
*   `c` – 如果是容器，则提供对容器内任何 Blob 内容和元数据的访问权限

然后我们使用 `SetPermissions` 方法来设置权限；在此例中，我们设置为只读。在代码的最后一行，我们在 `blobClient` 实例上调用 `GenerateSasUri` 来创建 SAS 令牌。然后我们调用 `Query` 属性仅返回访问令牌。如果需要且更方便，也可以使用 `AbsoluteUri` 属性返回包含访问令牌的完整 URL。

```csharp
public string GetSasTokenForBlob(string blobName)

{

    var containerClient = CreateBlobContainer();

    BlobClient blobClient = containerClient.GetBlobClient(blobName);

    BlobSasBuilder sasBuilder = new BlobSasBuilder()

    {

        BlobName = blobName,

        Resource = "b",

        StartsOn = DateTimeOffset.UtcNow,

        ExpiresOn = DateTimeOffset.UtcNow.AddHours(2),

    };

    sasBuilder.SetPermissions(BlobSasPermissions.Read);

    return blobClient.GenerateSasUri(sasBuilder).Query;

}
```

# 清单 4-12：在 Blob 上创建并释放租约
清单 4-12 中的代码展示了如何在 Azure Blob 存储中获取和释放 Blob 上的租约。租约是一种机制，用于在特定客户端访问 Blob 时，防止其他客户端修改或删除该 Blob。要获取租约，客户端需要指定 Blob 的名称。该代码从 `BlobClient` 实例创建一个 `BlobLeaseClient`。然后我们调用 `Acquire` 方法并将租约持续时间设置为 60 秒。`AcquireLeaseOnBlob` 方法返回租约 ID，这是租约的唯一标识符。要释放租约，`BlobLeaseClient` 需要提供租约 ID。在 `ReleaseLeaseOnBlob` 方法内部调用了 `BlobLeaseClient` 类的 `Release` 方法，该方法会移除 Blob 上的锁定，并允许其他客户端访问它。

```csharp
public string AcquireLeaseOnBlob(string blobName)

{

    var containerClient = CreateBlobContainer();

    BlobClient blobClient = containerClient.GetBlobClient(blobName);

    BlobLeaseClient blobLeaseClient = blobClient.GetBlobLeaseClient();

    BlobLease lease = blobLeaseClient.Acquire(duration: TimeSpan.FromSeconds(60));

    return lease.LeaseId;

}

public void ReleaseLeaseOnBlob(string leaseId, string blobName)

{

    var containerClient = CreateBlobContainer();

    BlobClient blobClient = containerClient.GetBlobClient(blobName);

    BlobLeaseClient blobLeaseClient = blobClient.GetBlobLeaseClient(leaseId);

    blobLeaseClient.Release();

}
```

清单 4-13 中的代码是我们添加到 Blob 服务中的一个方法的示例用法。每次使用方法后，我们都会使用一个日志信息方法来跟踪程序的当前流程。我们之前实现的 `IBlobService` 和 `ILogger` 接口被注入到构造函数中，并分配给私有变量 `_logger` 和 `_blobService`。当函数启动时，我们调用的第一个方法是 `CreateBlobContainer`，用于创建一个容器来存储新文件或文件夹。

然后创建内容和文件名来模拟使用文件，接着使用这些变量创建一个内存流。这将模拟处理来自传入 HTTP 请求的文件。

然后我们使用 `UploadBlob` 方法将文件发送到容器。如果你在此方法之后设置一个断点，可以使用 Azure 存储资源管理器检查容器以查看该文件。然后我们使用 `DownloadTextFile` 方法下载并显示一个文件。

接着我们使用 `AcquireLeaseOnBlob` 方法锁定文件，防止其他客户端修改。然后我们创建另一个模拟文件来模拟上传新版本。`UploadBlob` 方法位于 `try catch` 块内，因为它会抛出异常。在 `catch` 块中，我们使用 `leaseId` 调用 `UploadBlob`。然后再次下载文件并记录其内容。在最后的 `finally` 块中，使用 `ReleaseLeaseOnBlob` 方法释放 Blob 文件上的锁定。

最后几行是创建一个带有 SAS 令牌的 URL，最后从容器中删除该文件。

### 清单 4-13

```csharp
public class Function1

{

    private readonly ILogger _logger;

    private readonly IBlobService _blobService;

    public Function1(ILoggerFactory loggerFactory, IBlobService blobService)

    {

        _logger = loggerFactory.CreateLogger();

        _blobService = blobService;

    }

    [Function("Function1")]

    public async Task RunAsync([HttpTrigger(AuthorizationLevel.Anonymous, "get", "post")] HttpRequestData req)

    {

        _blobService.CreateBlobContainer();

        var fileContent = Encoding.UTF8.GetBytes("My finance report");

        var fileContentStream = new MemoryStream(fileContent);

        var fileName = "Finance.txt";

        _blobService.UploadBlob(fileName, fileContentStream);

        var leaseId = _blobService.AcquireLeaseOnBlob(fileName);

        _logger.LogInformation($"Lease is acquired with ID: {leaseId}");

        var content = _blobService.DownloadTextFile(fileName);

        _logger.LogInformation($"File Content: {content}");

        var fileContent2 = Encoding.UTF8.GetBytes("My finance report v2");

        var fileContentStream2 = new MemoryStream(fileContent2);

        try

        {

            _blobService.UploadBlob(fileName, fileContentStream2);

        }

        catch (RequestFailedException ex)

        {

            _logger.LogError("Blob need a lease id.");

            fileContentStream2.Position = 0;

            _blobService.UploadBlob(fileName, fileContentStream2, leaseId);

            var content2 = _blobService.DownloadTextFile(fileName);

            _logger.LogInformation($"File Content with lease: {content2}");

        }

        finally

        {

            _logger.LogInformation("Releasing lease");

            _blobService.ReleaseLeaseOnBlob(leaseId, fileName);

        }

        var token = _blobService.GetSasTokenForBlob(fileName);

        _logger.LogInformation($"SAS token URL: {token}");

        _blobService.DeleteBlob(fileName);

        _logger.LogInformation("Blob is deleted");

        return req.CreateResponse(HttpStatusCode.OK);

    }

}
```

HTTP 函数，演示如何使用新服务

## 队列

存储帐户队列是一项重要的服务，它允许可靠且可扩展地处理消息。它们提供了一种以 FIFO（先进先出）顺序存储和检索消息的方式。这种顺序确保消息按照它们被添加到队列的相同顺序进行处理。此服务对于需要不同组件或服务之间进行异步通信的系统至关重要。它有助于确保所有消息都按正确顺序处理，并防止任何消息被跳过或丢失。如果项目需要确保重要消息得到处理，但结果无需尽快返回，那么此解决方案将满足这一要求。

清单 4-14 展示了一个仅包含一个方法的 `QueuesService` 类示例。在构造函数中，我们注入 `IConfiguration` 对象并将其分配给私有变量 `_configuration`。在 `SendMessage` 方法中，消息被添加到队列中进行处理。首先，我们从环境中检索连接字符串，然后使用连接字符串作为第一个参数、队列名称作为第二个参数创建 `QueueClient` 类实例。在第三个参数中，提供了 `QueueClientOptions`，可用于配置其他选项，例如消息处理和重试策略。我们仅在 `Base64` 选项中配置了 `MessageEncoding` 属性。最后，我们使用 `queueClient` 对象的 `SendMessage` 方法将其发送到队列服务。如果你想发送一个类，可以将其序列化为字符串并作为参数传递。

### 清单 4-14

```csharp
using Azure.Storage.Queues;

using Microsoft.Extensions.Configuration;

namespace AzureAdventures4_Queues

{

    public class QueuesService : IQueuesService

    {

        private readonly IConfiguration _configuration;

        public QueuesService(IConfiguration configuration)

        {

            _configuration = configuration;

        }

        public void SendMessage(string message)

        {

            var connectionString = _configuration.GetValue("AzureWebJobsStorage");

            var queueClient = new QueueClient(connectionString, "incoming-reports", new QueueClientOptions

            {

                MessageEncoding = QueueMessageEncoding.Base64

            });

            queueClient.SendMessage(message);

        }

    }

}
```

队列服务类

# 清单 4-15 中的代码是一个函数

我们注入了之前创建的 `IQueueService` 接口，并在 HTTP 触发器中运行带有示例文本的 `SendMessage` 方法。如果队列不存在，这将创建一个新队列，并添加一条新消息。调用此方法后，你可以转到 Azure 存储资源管理器程序，在新队列中查看该消息。在程序中，转到资源管理器窗口中的“模拟器和附加项”，然后展开“存储帐户”、“模拟器”和“队列”，应该可以看到一个名为 `incoming-reports` 的新队列，其中包含一条新插入的消息，如图 4-9 所示。

![](img/616843_1_En_4_Fig9_HTML.jpg)

Azure 门户资源管理器的屏幕截图。传入报告列出了新的存储队列。右侧提供了 ID、消息文本、插入时间和过期时间。

**图 4-9** 包含传入消息的新队列

```csharp
using System.Net;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Http;

namespace AzureAdventures4_Queues
{
    public class QueueFunction
    {
        private readonly IQueuesService _queuesService;

        public QueueFunction(IQueuesService queuesService)
        {
            _queuesService = queuesService;
        }

        [Function("QueueFunction")]
        public HttpResponseData Run([HttpTrigger(AuthorizationLevel.Anonymous, "get", "post")] HttpRequestData req)
        {
            _queuesService.SendMessage("Test Message");
            return req.CreateResponse(HttpStatusCode.OK);
        }
    }
}
```

清单 4-15 带有 `QueueService` 的 HTTP 触发器

# 接收和处理消息

为了接收和处理消息，我们可以创建一个带有队列触发器的新函数，该函数将监听传入消息并自动执行所需操作。清单 4-16 展示了一个示例触发器，它将使用记录器在控制台上显示一条示例消息。该函数还有一个名为 `message` 的参数，该参数使用 `QueueTrigger` 特性进行修饰。根据此属性，每当有新消息添加到 `incoming-reports` 队列时，该函数都会执行。方法体包含一条语句，该语句使用 `_logger` 对象（`ILogger` 的一个实例）将消息记录到控制台。在实际示例中，方法体内可能包含其他逻辑，例如错误处理或数据处理。

```csharp
using Azure.Storage.Queues.Models;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Extensions.Logging;

namespace AzureAdventures4_Queues
{
    public class Function1
    {
        private readonly ILogger _logger;

        public Function1(ILogger logger)
        {
            _logger = logger;
        }

        [Function(nameof(Function1))]
        public void Run([QueueTrigger("incoming-reports")] string message)
        {
            _logger.LogInformation($"New message in the queue: {message}");
        }
    }
}
```

清单 4-16 `Queue` 触发器

清单 4-17 展示了一个如何读取可表示为 C# 类的 JSON 对象的示例。此代码片段展示了如何定义一个函数，该函数在消息添加到名为 `incoming-reports` 的队列时运行。该函数将消息作为参数，该参数是 `ReportModel` 类型的对象。`ReportModel` 类有两个属性：`Id` 和 `Name`，分别存储报告的标识符和名称。该函数使用记录器将报告的名称和 ID 写入控制台。

```csharp
[Function(nameof(Function1))]
public void Run([QueueTrigger("incoming-reports")] ReportModel message)
{
    _logger.LogInformation($"Report Name: {message.Name}, ID: {message.Id}");
}
}

public class ReportModel
{
    public string Id { get; set; }
    public string Name { get; set; }
}
```

清单 4-17 带有处理类模型的 `Queue` 触发器

## 测试触发器

要测试这个新触发器，我们可以使用清单 4-18 中的新方法。它接受一个 `ReportModel` 类型的参数，然后将其序列化为字符串，并传递给之前创建的现有 `SendMessage` 方法。

```csharp
public void SendObjectMessage(ReportModel model)
{
    SendMessage(JsonConvert.SerializeObject(model));
}
```

清单 4-18 `SendObjectMessage` 方法

另一种测试方法是通过 Azure 存储资源管理器程序将消息直接输入到队列中。转到您的队列；在顶部，有一个带有按钮的命令，用于管理消息，如图 4-10 所示。您可以删除、添加或清除队列。单击“添加”按钮，将显示一个新窗口。输入清单 4-19 中的示例 JSON 对象。将选项保留为默认值，并将编码类型保留为 Base64。

![](img/616843_1_En_4_Fig10_HTML.jpg)

传入报告的屏幕截图。它包括查看、添加、出队、删除、清除队列、重新排队等选项。下面列出了 ID、消息文本和插入时间。

**图 4-10** `incoming-reports` 队列的命令栏

```json
{
    "Id": "1",
    "Name": "New secret report"
}
```

清单 4-19 示例 JSON 消息

当您运行程序时，队列触发器的输出应该可见，如图 4-11 所示。

![](img/616843_1_En_4_Fig11_HTML.jpg)

运行输出时队列触发器详细信息的屏幕截图。它读取消息 ID 和报告名称，以获取带有已执行函数的新秘密响应。

**图 4-11** 运行队列触发器的屏幕截图

# 表

表是 Azure 中的一种数据存储服务，非常适合以可扩展且灵活的方式保存结构化、非关系型数据。表非常适合存储不需要复杂查询或事务的大量数据。

Azure 中的表旨在处理海量数据，并提供快速访问以检索和更新记录。使用表，您可以通过简单的键值结构轻松存储和检索数据。这使得它们特别适用于需要存储大型数据集并快速访问它们的场景，例如物联网应用程序或日志记录和遥测系统。

## 通过站点部署表

要通过站点部署表，您需要遵循以下步骤：

*   从左侧菜单中找到并选择“存储帐户”。
*   选择或创建一个将在其中创建表的存储帐户。
*   在存储帐户的概览页面中，找到并单击“服务”部分下的“表”。
*   单击“+ 表”以创建新表。
*   为表提供一个名称，然后单击“确定”。

使用 Bicep 创建表的过程在本章开头已有描述。

## 在 C# 中使用 Azure 表

要在 C# 中使用 Azure 表，我们需要安装 `Azure.Data.Tables` NuGet 包。首先，创建一个包含我们将要实现的方法的接口，如清单 4-20 所示。其中有添加、更新、删除、获取和查询实体的方法。

```csharp
public interface IAdventureTableService
{
    Task AddEntityAsync<T>(T entity) where T : ITableEntity;
    TableClient CreateTableClient(IConfiguration configuration);
    Task DeleteEntityAsync(string partitionKey, string rowKey);
    Task<T> GetEntityAsync<T>(string partitionKey, string rowKey) where T : class, ITableEntity, new();
    List<T> Query<T>(string query) where T : class, ITableEntity, new();
}
```

# Azure 表存储服务实现与测试

## 清单 4-20
`IAdventureTable` 服务接口

```csharp
Task UpdateEntityAsync(T entity) where T : ITableEntity;
```

然后更改 `Program.cs` 文件，以使用接口注入类，如清单 4-21 所示。

## 清单 4-21
注入新接口

```csharp
var host = new HostBuilder()
    .ConfigureFunctionsWorkerDefaults()
    .ConfigureServices(services =>
    {
        services.AddScoped<IAdventureTableService, AdventureTableService>();
    })
    .Build();
```

清单 4-22 展示了构造函数和 `CreateTableClient` 方法。我们获取 `IConfiguration` 实例，然后调用 `CreateTableClient`，在其中从环境变量中获取连接字符串，然后创建一个 `TableClient` 实例。此对象可用于创建新表、获取、添加或获取实体。此对象被分配给私有变量 `_tableClient`，并可在其他方法中使用。

## 清单 4-22
`AdventureTableService` 类中的构造函数

```csharp
public class AdventureTableService : IAdventureTableService
{
    private readonly TableClient _tableClient;

    public AdventureTableService(IConfiguration configuration)
    {
        _tableClient = CreateTableClient(configuration);
    }

    public TableClient CreateTableClient(IConfiguration configuration)
    {
        var connectionString = configuration.GetValue<string>("AzureWebJobsStorage");
        var tableClient = new TableClient(connectionString, "reports");
        tableClient.CreateIfNotExists();
        return tableClient;
    }
}
```

清单 4-23 中的代码片段展示了如何使用 `Azure.Data.Tables` 库对 Azure 表执行基本操作。该库提供了在表中创建、更新、删除和查询实体的方法。该代码假设在每个方法中，一个名为 `_tableClient` 的 `TableClient` 对象已在构造函数中使用连接字符串和表名进行了初始化。

`AddEntityAsync` 方法接受一个实现 `ITableEntity` 接口的实体对象，并将其异步添加到表中。实体对象必须具有分区键和行键的属性，这些属性用于以唯一的方式区分表中的实体。该方法返回一个 `Task` 对象，可以等待该对象或用于处理错误。

`DeleteEntityAsync` 方法的参数是分区键和行键，用于标识一个实体并异步将其从表中删除。

`UpdateEntityAsync` 方法接收一个实现了 `ITableEntity` 接口的实体对象，并异步更新表中的该实体。该实体对象必须包含分区键和行键的属性，以及一个表示实体版本的 `ETag` 属性。该方法还接收一个 `ETag` 参数，用于指定更新实体的条件。

`GetEntityAsync` 方法需要分区键和行键来搜索实体，并异步从表中返回该实体。该方法还接收一个泛型类型参数，用于指定要返回的实体对象的类型。该类型必须实现 `ITableEntity` 接口。如果未找到实体，该方法会抛出一个状态码为 404 的 `RequestFailedException` 异常，该异常被处理后，我们返回 `null`。

`Query` 方法接收一个查询字符串，用于指定从表中检索实体的筛选条件。该方法还接收一个泛型类型参数，用于指定要返回的实体对象的类型。该方法返回一个实现了 `IEnumerable` 的 `Pageable` 对象，允许按页迭代实体。该方法还支持使用 LINQ 表达式来查询实体。

## 代码清单 4-23
`AdventureTableService` 类的方法

```csharp
public async Task AddEntityAsync(T entity) where T : ITableEntity
{
    await _tableClient.AddEntityAsync(entity);
}

public async Task DeleteEntityAsync(string partitionKey, string rowKey)
{
    await _tableClient.DeleteEntityAsync(partitionKey, rowKey);
}

public async Task UpdateEntityAsync(T entity) where T : ITableEntity
{
    await _tableClient.UpdateEntityAsync(entity, ETag.All);
}

public async Task<T> GetEntityAsync<T>(string partitionKey, string rowKey) where T : class, ITableEntity, new()
{
    try
    {
        return await _tableClient.GetEntityAsync<T>(partitionKey, rowKey);
    }
    catch (RequestFailedException ex)
    {
        if (ex.Status == 404)
        {
            Console.WriteLine("Entity not found.");
        }
        return null;
    }
}

public List<T> Query<T>(string query) where T : class, ITableEntity, new()
{
    Pageable<T> entities = _tableClient.Query<T>(query);
    return entities.ToList();
}
```

为了测试目的，我们将创建一个如代码清单 4-24 所示的 `ReportModel` 类。它包含了接口中所有必需的属性。时间戳包含有关实体最后编辑时间的信息。`ETag` 属性用于管理版本；它可以用来比较我们是否拥有最新版本以及我们的实体是否需要更新。我添加了一个名为 `FileName` 的额外字段，类型为字符串。

## 代码清单 4-24
`ReportModel` 类

```csharp
public class ReportModel : ITableEntity
{
    public string PartitionKey { get; set; }
    public string RowKey { get; set; }
    public DateTimeOffset? Timestamp { get; set; }
    public ETag ETag { get; set; }
    public string FileName { get; set; }
}
```

我们新服务的使用方法在代码清单 4-25 中进行了演示。`AdventureTableService` 被注入到构造函数中，并赋值给名为 `tableService` 的私有变量，这与 `_logger` 私有变量通过 `ILogger` 接口注入的方式相同。在 `RunAsync` 方法中，我们创建了一个 `ReportModel` 类变量，并为其简单的属性赋值。这个模型将在下一行用于插入到表中。然后，通过一个简单的 `where` 查询（用于获取具有特定分区键的项）检索该模型，并将其赋值给 `retrievedEntity` 变量。如果它不为 `null`，则记录有关该实体的信息。在下一行，更新了文件名属性，并调用 `UpdateEntityAsync` 方法使用此模型进行更新，并记录其信息。再下一行，我们使用一个示例查询来检索它，并记录检索到的实体数量。最后，使用删除实体的最后一个方法从表中移除该行。

## 代码清单 4-25
服务的使用演示

```csharp
public class Function1
{
    private readonly ILogger _logger;
    private readonly IAdventureTableService _tableService;

    public Function1(ILoggerFactory loggerFactory, IAdventureTableService tableService)
    {
        _logger = loggerFactory.CreateLogger<Function1>();
        _tableService = tableService;
    }

    [Function("Function1")]
    public async Task RunAsync(...)
    {
        // ... 其他代码
        // 创建、插入、查询、更新、删除 ReportModel 的代码逻辑
    }
}
```

## 代码清单 4-25

### HTTP 触发器函数

```
public async Task RunAsync([HttpTrigger(AuthorizationLevel.Anonymous, "get", "post")] HttpRequestData req)

{

var entity = new ReportModel()

{

PartitionKey = "partition1",

RowKey = "row1",

FileName = "SecretReport.xls",

};

await _tableService.AddEntityAsync(entity);

var retrievedEntity = await _tableService.GetEntityAsync("partition1", "row1");

if (retrievedEntity != null)

{

.LogInformation($"Retrieved entity: PartitionKey={retrievedEntity.PartitionKey}, RowKey={retrievedEntity.RowKey}, FileName={retrievedEntity.FileName}");

retrievedEntity.FileName = "IWillNeverGiveYouUp.xls";

await _tableService.UpdateEntityAsync(retrievedEntity);

_logger.LogInformation($"Updated entity: PartitionKey={retrievedEntity.PartitionKey}, RowKey={retrievedEntity.RowKey}, FileName= {retrievedEntity.FileName}");

var entities = _tableService.Query("PartitionKey eq 'partition1'");

_logger.LogInformation($"Queried entities: {entities.Count}");

await _tableService.DeleteEntityAsync("partition1", "row1");

_logger.LogInformation("Deleted entity.");

}

return req.CreateResponse(HttpStatusCode.OK);

}

}
```

图 4-12 中的截图显示了来自代码清单 4-25 示例类的程序执行日志。您可以看到实体被正确添加到表中，然后被检索、更新、查询，最后被删除。

![图 4-12：带有日志的终端](img/616843_1_En_4_Fig12_HTML.jpg)
终端输出的截图。它列出了程序执行输出，包括正在执行的函数、检索到的实体、更新后的实体、查询到的实体以及已删除的实体。

## 总结

Azure 存储帐户对于管理各种类型的数据至关重要，提供了安全性、可伸缩性、性能和可用性等优势。可以通过 Azure 门户创建存储帐户。您可以使用 Bicep 在 Azure 中创建和设置存储资源，包括队列、表和 Blob。

您已经熟悉了 Azure 存储资源管理器。它是一个用于管理和处理存储帐户的 GUI 工具，提供了一种更简单的导航和交互方式。通过使用此应用程序，用户可以访问存储帐户并与之交互；创建容器、表和队列；并管理其项目。

对于希望优化其数据存储能力的企业来说，Azure Blob 存储是一个可靠且安全的选择。它提供了高可伸缩性、性能、数据加密和访问控制。在本章中，我们学习了如何管理、创建和下载 Blob。我们了解了什么是共享访问签名、如何使用它们以及它们如何对业务场景有用。本章还展示了如何通过租约防止数据覆盖。

队列是 Azure 中用于以 FIFO（先进先出）顺序存储和检索消息的基本服务。队列触发器可以监听传入的消息并自动执行所需的操作。

表是 Azure 中的数据存储服务，允许以可伸缩且灵活的方式存储结构化的非关系型数据。它们非常适合大型数据集，并提供快速访问以检索和更新记录，使其适用于物联网应用程序或日志记录和遥测系统等场景。表允许灵活的模式，并且可以为每个实体的属性进行自定义。

# 5. 事件网格

事件网格非常适合实时应用，用于将来自 Azure 服务及其他应用的事件进行路由。借助事件网格，开发者可以订阅特定事件并实时接收通知，从而能够立即采取行动。这使得事件网格在物联网设备监控、日志处理和工作流自动化等场景中尤为有用。此外，事件网格支持广泛的 Azure 服务，并能无缝连接这些服务之间的事件，使开发者能够在 Azure 生态系统中构建健壮且可扩展的事件驱动型解决方案。

事件网格是一种推送传递机制，可确保事件可靠且高效地传递，使其成为实时事件处理的可靠选择。

![图 5-1：事件网格中的组件及其关系图](img/616843_1_En_5_Fig1_HTML.jpg)
事件网格的框图。事件源将事件主题发送出去，以传播事件订阅，并将事件转发给事件处理程序。

事件是简短的消息，对于实现响应式和事件驱动型架构至关重要，它使开发者能够轻松集成并响应其应用程序中的事件。

事件源是事件的起源，开发者可以订阅这些事件并从中接收通知。这些事件源可以是 Azure 服务（如 Blob 存储、`Azure Functions` 和 `Azure Cosmos DB`），也可以是运行在 Azure 外部的自定义应用程序和资源。

事件网格中的主题用于定义开发者希望接收通知的事件类型或类别。通过定义主题，开发者可以指定他们想要订阅的特定事件，确保只收到相关的通知。这使得开发者能够更好地控制他们正在处理的事件，并实现更高效、更精简的开发流程。此外，事件网格还提供了筛选和路由等功能。

事件订阅用于定义开发者希望接收特定事件通知的端点。这可以是 HTTP 端点、webhook 或存储帐户。开发者可以配置事件订阅，根据特定条件筛选事件，确保只收到满足其要求的事件通知。

事件处理程序负责处理接收到的事件并执行必要的操作。它是开发者构建的用于处理由事件网格触发的事件的组件。通过实现事件处理程序，开发者可以执行数据处理、发送通知和更新数据库等任务。这使得可以根据接收到的事件执行自定义逻辑，从而在事件处理过程中提供灵活性和定制化。

`Azure` 存储 `Blob` 变更事件可以作为 `Azure Function` `CloudEvent` 或 `EventGridEvent` 的源——`CloudEvent` 和 `EventGridEvent` 的一个关键区别在于它们提供的事件详细程度不同。`CloudEvent` 提供更通用、更抽象的事件表示，而 `EventGridEvent` 则提供更具体的信息，例如事件类型及其关联的资源。两者都有一组必需和可选的属性，例如 ID、源、类型、数据、主题和时间。`CloudEvent` 和 `EventGridEvent` 的主要区别在于，`EventGridEvent` 具有一些额外的属性，例如 `dataVersion`、`topic` 和 `dataVersion`，这些属性是事件网格特有的。

一个使用 Azure 事件网格并将 `CloudEvent` 类或 `EventGridEvent` 作为 `Azure Function` 触发器的真实示例是，创建一个无服务器应用程序，用于响应来自事件网格源（例如 Blob 存储帐户）的事件。例如，你可以使用带有事件网格触发器的 `Azure Function`，在每次将新的 Excel 文件添加到 Blob 存储容器时运行报告统计。另一个示例是在应用程序内部传播变更。例如，如果创建了新用户或任务状态发生了变化，其他系统可能希望获知此信息以进行同步并执行其逻辑。

![图 5-2：事件网格的使用示例](img/616843_1_En_5_Fig2_HTML.jpg)
事件网格使用示例的框图。Blob 存储包含一个用于 SharePoint 库、Amazon S3 和本地服务器的事件网格。

图 5-2 是一个示例，展示了事件网格如何将 Azure Blob 存储中关于新文件（或其修改）的信息传播到其他系统。例如，当你的应用程序或用户将文档上传到 Blob 存储时，它会向事件网格发送一个事件。所有已连接的事件处理程序都将收到该信息。它可以是 `Azure Function` 或逻辑应用。它们可以下载该文件，或将此事件的信息发送到其他系统。该文件可以上传到 SharePoint 库、Amazon S3 或本地服务器，具体取决于组织的特定需求。

## 创建事件网格

事件网格可以通过 Azure 门户创建，也可以使用 `Azure CLI` 或 Bicep 中的 `Azure SDK` 以编程方式创建。这使得它可以轻松集成各种 Azure 服务和自定义应用程序，成为事件驱动架构的多功能工具。

要创建事件网格，请遵循以下步骤：

![图 5-3：创建事件网格](img/616843_1_En_5_Fig3_HTML.jpg)
事件网格主题磁贴的截图。它列出了 Microsoft 和 Azure 服务。创建事件网格主题的选项位于底部。

*   转到你的资源组。

*   在顶部命令栏上，单击“创建”按钮。

*   在“事件网格主题”磁贴下单击“创建”按钮，然后单击“事件网格主题”按钮，如图 5-3 所示。

![图 5-4：事件网格的基本属性](img/616843_1_En_5_Fig4_HTML.jpg)
Azure 门户的截图，列出了项目详细信息。它包括订阅、资源组、为此主题输入所需设置、名称和区域。资源组下方提供了一个“新建”选项。

*   在表单上，填写所有必填字段，如图 5-4 所示。其他字段保留默认值，然后单击“查看 + 创建”按钮。

*   然后单击“创建”按钮，等待部署完成。这可能需要几分钟时间。

创建完成后，转到该资源。图 5-5 是事件网格资源的截图。这些是你可以在第一页找到的新属性。你拥有供程序发送自定义事件的主题端点。有关身份验证的信息，如果已启用，则需要使用 SAS 令牌或访问密钥才能从本地 PC 连接到存储。此外，还有定价层和可用性区域信息。

![图 5-5：事件网格服务可用的新属性](img/616843_1_En_5_Fig5_HTML.jpg)
事件网格服务属性的截图。它列出了类型、主题端点、本地身份验证、定价层和可用性区域。

在“访问密钥”部分，你将看到两个可见的访问密钥，如图 5-6 所示。当你从应用程序发送事件时，可以使用这些密钥来授权对事件网格主题的请求。

![图 5-6：事件网格的访问密钥](img/616843_1_En_5_Fig6_HTML.jpg)
事件网格访问密钥的截图。它列出了密钥 1 和密钥 2，并带有用于重新生成密钥 1 和密钥 2 的刷新按钮选项。

在“事件订阅”部分，你可以查看所有能够从主题接收新事件的活跃程序。你也可以在此处创建新的订阅。

## 创建事件处理程序

在创建新订阅之前，我们必须创建一个带有事件网格触发器的新 `Azure Function` 来处理传入的事件。它也可以是逻辑应用或存储帐户中的队列。这是新订阅所必需的。它将要求我们选择一个现有的处理程序来处理事件。此事件处理程序将定义如何处理传入事件以及根据这些事件采取什么操作。

出于演示目的，创建一个包含 `Azure Function` 和事件网格触发器的解决方案。首先，安装 `Azure.Messaging.EventGrid` NuGet 包。然后创建一个 `EventGridService` 类。将清单 5-1 中的代码添加到新创建的类中。

清单 5-1 中的代码是一个如何使用 Azure 事件网格（一种允许你发布事件的服务）的示例。该代码包含两个类：`IEventGridService` 和 `EventGridService`。第一个是一个接口，定义了一个名为 `SendEventGridEventAsync` 的方法，该方法负责向事件网格端点发送事件。第二个是实现该接口并提供方法逻辑的类。

`EventGridService` 类有一个构造函数，它接受一个 `ILogger` 参数，用于记录信息和错误。

`SendEventGridEventAsync` 方法初始化一些变量，例如端点 URL、主题密钥和用于身份验证的凭据。`SendEventGridEventAsync` 方法创建 `EventGridPublisherClient` 类的实例，该类用于向事件网格端点发送事件。然后，该方法调用客户端的 `SendEventAsync` 方法，并将一个 `EventGridEvent` 对象作为参数传递。`EventGridEvent` 对象包含有关事件的信息，例如主题、主题、ID 和数据。数据是一个匿名对象，具有两个属性：`Name` 和 `Time`。

然后，该方法记录一条消息，指示事件已成功发送。该方法是异步的，这意味着它不会阻塞代码的执行，直到完成。

```

# 使用 Azure Event Grid 发送事件

本节介绍如何使用 Azure Event Grid 服务在 Azure Functions 中发送和接收事件。

## 清单 5-1：`EventGridService` 类

```csharp
using Azure;
using Azure.Messaging.EventGrid;
using Microsoft.Extensions.Logging;

namespace AzureAventure5_EventGrid
{
    public interface IEventGridService
    {
        Task SendEventGridEventAsync();
    }

    public class EventGridService : IEventGridService
    {
        private readonly ILogger _logger;

        public EventGridService(ILogger logger)
        {
            _logger = logger;
        }

        public async Task SendEventGridEventAsync()
        {
            _logger.LogInformation("Sending event");
            var endpoint = "https://adventure-event-grid.westeurope-1.eventgrid.azure.net/api/events";
            var topicKey = "yourtopickey";
            var credential = new AzureKeyCredential(topicKey);
            var client = new EventGridPublisherClient(new Uri(endpoint), credential);
            await client.SendEventAsync(new EventGridEvent("MyResources", "NewResource", "1", new
            {
                Name = "Event Adventure",
                Time = DateTime.UtcNow
            }));
            _logger.LogInformation("Event sent");
        }
    }
}
```

要使用该代码，我们必须将其添加到 `Program.cs` 文件的服务中，以便将其注入到类中。清单 5-2 显示了它应该是什么样子。

```csharp
services.AddScoped<IEventGridService, EventGridService>();
```

## 清单 5-2：将服务添加到服务中

## 清单 5-3：具有 HTTP 和事件触发器的函数

清单 5-3 显示了我们之前创建的修改后的函数。此类有两个方法：`EventTrigger` 和 `SendEventGridEvent`。`EventTrigger` 方法使用 `[EventGridTrigger]` 属性进行修饰，这意味着每当从事件网格接收到事件时，它都会被调用。该方法接受一个 `EventGridEvent` 参数，该参数表示事件数据，并使用 `ILogger` 接口记录它。`SendEventGridEvent` 方法使用 `[HttpTrigger]` 属性进行修饰，这意味着它将由 HTTP 请求调用。该方法使用 `IEventGridService` 接口，这是一个封装了向事件网格发送事件逻辑的自定义服务。它使用 `SendEventGridEventAsync` 方法发送事件。

```csharp
using System.Text.Json;
using Azure.Messaging;
using Azure.Messaging.EventGrid;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Http;
using Microsoft.Extensions.Logging;

namespace AzureAventure5_EventGrid
{
    public class Function1
    {
        private readonly ILogger _logger;
        private readonly IEventGridService _eventGridService;

        public Function1(ILogger logger, IEventGridService eventGridService)
        {
            _logger = logger;
            _eventGridService = eventGridService;
        }

        [Function("EventGridTrigger")]
        public void EventTrigger([EventGridTrigger] EventGridEvent eventGridEvent)
        {
            _logger.LogInformation($"{JsonSerializer.Serialize(eventGridEvent)}");
        }

        [Function("SendEventGridEvent")]
        public async Task SendEventGridEvent([HttpTrigger(AuthorizationLevel.Anonymous, "get", "post")] HttpRequestData req)
        {
            await _eventGridService.SendEventGridEventAsync();
        }
    }
}
```

## 创建订阅

通过在现有 Event Grid 资源中创建订阅，可以确保 `SendEventGridEventAsync` 方法发送的事件得到妥善处理和加工。此订阅允许您定义在从 Event Grid 接收事件时要执行的特定终结点或操作。

将解决方案发布到资源组；您可以创建一个新的资源组，也可以使用已有的资源组。部署完成后，您将在列表中看到函数，如图 5-7 所示。

![](img/616843_1_En_5_Fig7_HTML.jpg)

一张创建新订阅表单的截图。其中列出了事件订阅详细信息、主题详细信息、事件类型和终结点详细信息。

**图 5-7：创建新订阅的表单**

通过在现有 Event Grid 资源中创建订阅，可以确保 `SendEventGridEventAsync` 方法发送的事件得到妥善处理和加工。此订阅允许您定义在从 Event Grid 接收事件时要执行的特定终结点或操作。

*   转到 Event Grid 资源。
*   单击“新建订阅”按钮。
*   将打开一个新表单，如图 5-8 所示。提供一个名称，将架构选择为“Event Grid 架构”，并将终结点类型更改为“Azure 函数”。

    ![](img/616843_1_En_5_Fig8_HTML.jpg)

    一张选择终结点函数的截图。其中列出了资源组 Azure function 5、函数应用 Event adventure、槽位 Production 和 EventGrid 函数。

    **图 5-8：选择函数终结点**

*   在窗格中，配置一个终结点，如图 5-8 所示。选择您的资源组、已部署的函数和函数名称。

在筛选器选项卡（如图 5-9 所示）中，您可以选择希望终结点接收哪些事件。有三个可用选项：

![](img/616843_1_En_5_Fig9_HTML.jpg)

一张主题筛选器选项卡的截图。其中，“启用主题筛选”复选框已选中。“主题开头为”设置为“My Resource”，“主题结尾为”设置为“.jpg”。“区分大小写的主题匹配”复选框未选中。

**图 5-9：事件的筛选器**

*   主题以提供的值开头。
*   主题以提供的值结尾。
*   如果需要查找匹配值，请启用区分大小写。

### 运行事件

在前面的步骤中，我们在 Event Grid 中为 Azure 函数配置了终结点。现在，我们需要确保事件能够顺利运行。通过选择已部署的资源和函数名称，我们可以监控并接收特定事件。这使我们能够查看处理过程并接收事件。

转到已部署的函数。单击 `SendEventGridEvent` 函数名称。转到“监视”部分，然后单击“日志”选项卡。这样，我们将检查应用程序是否已启动并接收到消息。

然后，转到 `SendEventGridEvent` 函数。像上一个函数一样，转到“日志”选项卡。然后在另一个窗口中打开“代码 + 测试”部分。在图 5-10 中，您将看到运行函数的方法。

![](img/616843_1_En_5_Fig10_HTML.jpg)

一张“Send Event Grid Event 代码 + 测试”部分的截图。其中列出了 12 行 .NET 代码，并在 Azure 门户中显示为不受支持的独立函数。

**图 5-10：`SendEventGridEvent` 函数的“代码 + 测试”部分**

*   单击“运行”按钮。
*   将打开一个新窗格；无需更改其中的任何值。
*   单击下一个“运行”按钮。

您应该会在发送者函数的日志中看到消息是否已发送，如图 5-11 所示。

![](img/616843_1_En_5_Fig11_HTML.jpg)

一张在当前“代码 + 测试”面板中运行函数的截图。其中列出了发送事件的原因和成功状态。

**图 5-11：运行发送者函数**

在触发器函数的日志中，您应该会看到以 JSON 对象格式接收的事件数据，如图 5-12 所示。通过检查触发器函数的日志，您可以验证事件是否已成功接收和处理。JSON 对象格式便于识别和提取相关数据点，例如事件 ID、主题、主题、自定义数据、事件类型、事件时间和数据版本。这些详细信息对于排查问题和分析系统内的事件流至关重要。

![](img/616843_1_En_5_Fig12_HTML.jpg)

一张接收事件网格日志的截图。其中包含一个事件列表，列出了事件 ID、主题、主题、自定义数据、事件类型、事件时间和数据版本等详细信息。

**图 5-12：接收事件日志**

### 接收云事件

在本节中，我们将接收一个云事件，其中包含有关 Blob 是已创建还是已删除的信息。要在存储帐户上使用事件，我们需要创建一个版本 2 或对其进行升级。此升级将允许我们接收包含更详细信息的云事件，例如对 Blob 执行的操作类型以及任何关联的元数据。通过利用此升级版本，我们可以增强有效监控和跟踪存储帐户内更改的能力。

要升级到存储帐户的版本 2，请转到你的资源，进入“配置”部分，单击“升级”按钮，然后在新窗格中确认。请记住，此操作无法撤消。确保所有相关利益相关者都知晓此次升级，以避免监控和跟踪过程中出现任何中断。

左侧菜单上将出现一个名为“事件”的新按钮。图 5-13 显示了它的外观。你将看到该资源的现有订阅列表以及一个用于创建新订阅的按钮。

![](img/616843_1_En_5_Fig13_HTML.jpg)

事件冒险存储帐户的屏幕截图。已选中“事件”选项卡，并列出事件订阅。

**图 5-13：资源的事件**

在创建新订阅之前，首先使用清单 5-4 中的代码向现有项目添加一个新函数。这是一个简单的方法，它接收 `CloudEvent` 参数，将其序列化，并显示所有信息。

```
[Function("CloudTrigger")]
public void CloudTrigger([EventGridTrigger] CloudEvent cloudEvent)
{
    _logger.LogInformation($"{JsonSerializer.Serialize(cloudEvent)}");
}
```

**清单 5-4：云触发器函数**

然后返回到你的资源，并单击“新建订阅”按钮。该表单与之前用于标准事件触发器的表单相同。唯一的区别在于源是存储帐户，并且你可以选择事件类型，如图 5-14 所示。构建并发布你更新后的函数。你现在应该在资源中看到三个函数。

![](img/616843_1_En_5_Fig14_HTML.jpg)

事件类型的屏幕截图。它包括用于筛选事件类型和终结点详细信息的选项。已为“Blob 已创建”、“Blob 已删除”、“目录已创建”、“目录已删除”、“Blob 已重命名”和“目录已重命名”选中了 6 个筛选事件类型。还有 4 个未勾选的复选框。

**图 5-14：资源的事件类型**

当你为函数创建新订阅时，请转到新函数的“监视器”，然后查看“日志”，以查看当前已处理消息的实时流。在一个窗口中，打开你的存储资源，创建一个新容器，并上传一个文件。在日志中，你应该会看到这个新的云事件，其中包含所有数据和操作类型，如图 5-15 所示。

![](img/616843_1_En_5_Fig15_HTML.jpg)

使用云触发器函数添加新事件日志文件的代码屏幕截图。

**图 5-15：添加新文件事件日志**

### 使用 Bicep 预配事件网格

要创建它，你可以使用一个 bicep 脚本。在预配订阅期间，你需要确保你的处理程序已存在并已部署。这将有助于简化流程，并确保不同环境之间的一致性。此外，请务必在预配过程中监视日志以查找任何错误或问题。

```
resource storageAccount 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: 'eventadventurestorage'
  location: resourceGroup().location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    accessTier: 'Hot'
  }
}

resource systemTopic 'Microsoft.EventGrid/systemTopics@2022-06-15' = {
  name: 'eventadventuresystemtopic'
  location: resourceGroup().location
  properties: {
    source: storageAccount.id
    topicType: 'Microsoft.Storage.StorageAccounts'
  }
}

resource eventSubscription 'Microsoft.EventGrid/systemTopics/eventSubscriptions@2022-06-15' = {
  parent: systemTopic
  name: 'eventadventureeventsubscription'
  properties: {
    destination: {
      properties: {
```

```markdown
## 清单 5-5

### 用于预配事件网格的 Bicep 脚本

```json
{
  "endpointUrl": "https://eventadventurefunction5.azurewebsites.net/runtime/webhooks/EventGrid?functionName=CloudTrigger&code=secretcode",
  "endpointType": "WebHook",
  "filter": {
    "includedEventTypes": [
      "Microsoft.Storage.BlobRenamed",
      "Microsoft.Storage.BlobCreated"
    ]
  }
}
```

清单 5-5 中的代码是一个 `Bicep` 脚本示例，用于为事件驱动的应用程序创建和配置资源。该代码包含三个主要部分：
*   第一部分创建一个存储帐户。有一个 `name` 属性，`location` 设置为资源组的默认值。`sku` 属性设置为 `Standard_LRS`，`accessTier` 设置为 `Hot` 选项，这适用于对 Blob 的常见操作，并且 `kind` 设置为 `StorageV2`。最后一个属性很重要，必须使用；否则，将不会产生事件。
*   第二部分创建一个系统主题，这是一个预定义的主题，代表 Azure 中的事件源。系统主题具有名称、位置、源和主题类型。名称在资源组内必须唯一，位置必须与资源组位置匹配，源必须是事件源的有效资源 ID，主题类型必须与事件源类型匹配。
*   第三部分创建一个事件订阅，这是一种配置，用于定义如何将系统主题中的事件传递到目标。事件订阅具有父级、名称和属性。父级必须是有效的系统主题资源，名称在系统主题内必须唯一，属性包括目标、筛选器和其他可选设置。目标指定事件的发送位置，例如 Webhook 或 Azure 函数。筛选器根据事件类型或主题定义包含或排除哪些事件。

## 总结
在本章中，我们了解了事件网格是什么以及如何使用它。它可以帮助你使用实时应用程序在更大解决方案的组件之间路由事件。通过有效使用筛选器，你可以确保应用程序仅处理相关事件。它可以高效地处理大量事件。
此服务在基于推送的架构中工作，并确保事件处理中的最小延迟。当你预配该服务时，处理程序必须已存在并已部署。
在本章末尾，我们提供了一个如何使用 `Bicep` 脚本实现自动化过程的示例。

# 6. 服务总线
Azure 服务总线是一种强大的云消息传递服务，支持跨各种应用程序和服务进行异步数据交换。通过利用其强大的消息队列和发布/订阅功能，开发人员可以构建可扩展且解耦的系统。它特别适用于集成异构环境、简化复杂的通信模式以及提高整体应用程序的弹性。
与事件网格相比，使用服务总线，您可以控制消息的负载，并拥有更高级的路由功能。这将有助于确保消息高效可靠地传递到适当的端点。如果某些系统一次性接收过多消息，可能会发生限流。在这些情况下，服务总线可以通过管理消息流来帮助防止限流并优化性能。
服务总线能够高效可靠地将大量消息传递到适当的端点。一条消息包含一个需要由接收系统处理的数据负载。该消息可以被存储，或者需要在另一个系统中进行进一步处理。服务总线允许您设置规则和过滤器，以便根据特定条件（例如消息内容或元数据）来路由消息。使用服务总线，您还可以对消息进行优先级排序，并安排它们在特定时间或间隔进行传递。通过利用这些功能，您可以确保关键或时间敏感的消息得到及时处理，同时防止系统过载。这种高效的消息传递系统有助于简化架构中不同组件之间的通信，并提升整体性能。
服务总线具有一项名为 `AMQP`（高级消息队列协议）的功能。此功能通过提供标准化的消息传递协议，实现应用程序和服务之间更快、更可靠的通信。它是一种开放标准协议，可跨不同的编程语言和平台使用。
此服务还可以检测消息重复，并确保每条消息仅被处理一次。这对于系统设计和应用程序的未来编码很有帮助，有助于避免此类问题并确保组件之间的高效通信。它还可能有助于应用程序更加优化，因为无需检查类似消息是否已被处理或是否被第二次处理。应用程序将能够更顺畅、更有效地运行。
此服务是一个基于拉取的消息代理，可以显著提高应用程序的整体性能。这意味着应用程序本身能够在准备好处理消息时从代理中检索消息。这种类型的架构对于工作负载变化的应用程序特别有利。它允许应用程序根据需求动态扩展。通过在资源就绪时加以利用，可以优化成本。
队列是服务总线提供的一项标准服务，用于实现组件之间的解耦，并允许它们进行异步通信。
主题是服务总线提供的另一项功能，允许组件之间进行发布-订阅消息传递。它使多个订阅者能够接收来自单个发送者的消息。主题可用于扩展消息传递，以支持大量订阅者。
发布者可以向主题发送消息，每个订阅者都可以收到该消息的一个副本。每个订阅者必须有一个订阅。可以根据特定条件对订阅进行过滤，以确保订阅者只接收与其相关的消息。
服务总线的一个使用示例可以是用于接收来自商店应用程序订单的系统。服务总线可以作为一个系统，用于接收来自商店应用程序的订单，以高效地管理和处理传入请求。图 6-1 中的图表显示了此类流程的示例系统解决方案。SPA 应用程序连接到 `Azure Functions`。`Azure Functions` 验证订单；如果产品可用，则支付处理正确，然后将订单转发到服务总线进行处理。然后，服务总线将处理后的订单发送到后端系统进行履行，发送到通知系统以发送电子邮件，并发送到快递服务提供商系统以创建订单的追踪号码。此系统解决方案允许不同组件之间无缝通信，确保高效的订单处理和客户满意度。可能存在不同的快递系统，并且消息可能包含诸如订单类型和所选快递类型等属性。系统可以按属性过滤消息，以便仅处理自己的订单。

![](img/616843_1_En_6_Fig1_HTML.jpg)
*图 6-1 一个带有服务总线的商店示意图。一个流程图。SPA 将订单发送到 `Azure Functions`。一条消息被传输到服务总线，较旧的消息由连接到后端服务和快递服务的通知服务拉取。*

## 创建服务总线
在我们开始使用队列和主题之前，我们必须创建一个服务总线资源。创建后，您可以通过 `Azure` 门户或通过 `Azure SDK` 以编程方式管理您的服务总线命名空间、队列、主题和订阅。要通过 `Azure` 门户创建，请遵循以下步骤：
*   转到 `Azure` 资源。
*   搜索“服务总线”。
*   单击“创建”按钮，然后单击“服务总线”按钮。
*   使用必需的值填写表单，例如命名空间名称、位置、定价层、订阅和资源组。如图 6-2 所示，选择“标准”层。

![](img/616843_1_En_6_Fig2_HTML.jpg)
*图 6-2 创建服务总线资源。服务总线项目详细信息的屏幕截图，用于选择订阅和组织已部署的资源。详细信息包括订阅、资源组、实例详细信息、命名空间名称、位置和定价层。*

*   跳过其他选项卡，因为我们不需要对它们进行任何额外的更改。
当资源部署完成后，您将在信息表中找到有用的数据，包括一个包含 `URL` 的主机名属性，该 `URL` 可用于连接、获取或发布消息。
基本层仅提供队列供使用。基本层和标准层与其他服务总线资源共享容量。最大消息大小仅为 `256KB`。标准层和高级层也提供主题可供选择。
只有高级层具有专用容量（这意味着它与其他资源（如较低层中的资源）是隔离的），最大消息大小增加到 `100MB`，并且支持区域冗余。
在资源的左侧，您将看到指向主题和队列的链接。还会有为大多数资源创建的其他功能，例如访问策略、成本、网络等。

## 创建队列
在创建了可供操作的资源后，我们首先来熟悉一下服务总线上的基本队列。
在顶部命令栏中，有两个按钮，分别用于创建新队列或新主题。
当您点击创建新队列或新主题时，将打开如图 6-3 所示的窗格。请提供一个名称，其他选项保留默认值。

![](img/616843_1_En_6_Fig3_HTML.jpg)
*图 6-3 在服务总线中创建新队列。创建队列服务总线的截图。其中列出了名称、最大队列大小（`1 GB`）、最大传递次数（`10`）、消息生存时间（`14 天`）、锁定持续时间（`1 分钟`），以及用于启用空闲队列自动删除、重复检测、分区、会话和消息到队列/主题的复选框。*

*   **消息生存时间**是指消息在过期前在队列或主题中保留的时间。
*   **消息锁定持续时间**：当接收方拉取消息时，该消息会被锁定，以防止其他接收方同时处理。这确保了同一时间只有一个接收方可以处理该消息，从而避免重复处理。根据应用程序的具体需求，为消息生存时间和锁定持续时间设置合适的值非常重要。
*   **启用重复检测**可确保消息不会被多次处理。
*   **启用分区**可用于分散工作负载并提高可扩展性。
*   **启用会话**可帮助您实现消息顺序处理。
*   **将消息转发到同一服务总线资源内的队列或主题**可以简化您的架构并减少延迟。

## 使用 `Azure Functions` 消费队列
为了从队列中消费消息，我们需要创建一个 `Azure Functions`，该函数使用服务总线的队列触发器来监听和处理到达的消息。
*   创建一个新的 `Visual Studio 2022` 项目。
*   选择 **`Azure Functions`** 模板，然后点击“下一步”。
*   输入新的项目名称，然后点击“下一步”。
*   您可以选择 **`Service Bus Queue Trigger`** 作为模板；不过，在本示例中，我们选择 **`HTTP Trigger`**。
然后，我们需要添加来自服务总线的连接字符串。要找到它，您可以进入资源中的“共享访问策略”设置，此时将打开一个新窗格，如图 6-3 所示。您可以复制主连接字符串，并将其粘贴到新项目的配置中，如代码清单 6-1 所示。我们还将为队列名称添加一个新变量。

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "dotnet-isolated",
```

"serviceBusConnectionString": "{YourConnectionString}",
"serviceBusQueueName": "azureadventure6queue"
}

}

代码清单 6-1
服务总线项目的本地设置值

该项目将使用 `Azure.Messaging.ServiceBus` 库来连接服务并接收或发送消息。通过项目的 NuGet 包管理器安装它。

作为第一步，让我们使用代码清单 6-2 创建 `ServiceBusService` 类。它包含私有变量 `_queueName`、`_connectionString` 和 `_logger`。在构造函数中，我们注入 `IConfiguration`，并使用传入的配置设置 `queueName` 和 `_connectionString` 的值。我们还注入并分配了日志记录器对象。在 `SendMessageAsync` 方法中，我们使用之前提供的连接字符串创建一个 `ServiceBusClient`，并使用它通过提供的 `queueName` 创建一个 `ServiceBusSender`。通过客户端对象，我们可以管理队列或主题消息。创建 `ServiceBusSender` 后，我们就可以使用客户端对象异步发送消息。消息将被发送到指定的队列，然后记录一条确认信息。

```
using Azure.Messaging.ServiceBus;
using Microsoft.Extensions.Configuration;

namespace AzureAventure6_ServiceBus
{
    public interface IServiceBusService
    {
        Task SendMessageAsync();
    }

    public class ServiceBusService : IServiceBusService
    {
        private readonly string _connectionString;
        private readonly string _queueName;

        public ServiceBusService(IConfiguration configuration)
        {
            _connectionString = configuration["serviceBusConnectionString"];
            _queueName = configuration["serviceBusQueueName"];
        }

        public async Task SendMessageAsync()
        {
            await using var client = new ServiceBusClient(_connectionString);
            ServiceBusSender sender = client.CreateSender(_queueName);
            ServiceBusMessage message = new ServiceBusMessage("Azure Adventure!");
            await sender.SendMessageAsync(message);
            Console.WriteLine($"Sent a single message to the queue: {_queueName}");
        }
    }
}
```

代码清单 6-2
`ServiceBusService` 类代码

将新服务添加到依赖注入中，如代码清单 6-3 所示。

```
services.AddSingleton<ServiceBusService>();
```

代码清单 6-3
`ServiceBusService` 类的依赖注入

修改 `QueueReceiver` 类，使其看起来像代码清单 6-4 所示。首先，将 `IServiceBusService` 接口添加到构造函数中并注入，然后将其分配给一个私有字段。接着更新 `Run` 方法；将名称替换为对队列名称和连接字符串的配置引用。在该方法中，我们记录从队列接收到的消息正文，最后调用 `CompleteMessageAsync` 来完成消息的处理并将其从队列中移除。在 `SendMessage` 方法（HTTP 触发器类型）中，我们使用 `IServiceBusService` 的 `SendMessageAsync` 方法向指定队列发送一条消息。

```
using System.Net;
using Azure.Messaging.ServiceBus;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Http;
using Microsoft.Extensions.Logging;

namespace AzureAventure6_ServiceBus
{
    public class QueueReceiver
    {
        private readonly ILogger _logger;
        private readonly IServiceBusService _serviceBusService;

        public QueueReceiver(ILogger logger, IServiceBusService serviceBusService)
        {
            _logger = logger;
            _serviceBusService = serviceBusService;
        }

        [Function(nameof(QueueReceiver))]
        public async Task Run(
            [ServiceBusTrigger("%serviceBusQueueName%", Connection = "serviceBusConnectionString")]
            ServiceBusReceivedMessage message,
            ServiceBusMessageActions messageActions)
        {
            _logger.LogInformation($"Received message: {message.Body.ToString()}");
            await messageActions.CompleteMessageAsync(message);
        }

        [Function(nameof(SendMessage))]
        public async Task SendMessage([HttpTrigger(AuthorizationLevel.Function, "get", "post")] HttpRequestData req)
        {
            await _serviceBusService.SendMessageAsync();
            var response = req.CreateResponse(HttpStatusCode.OK);
            response.Headers.Add("Content-Type", "text/plain; charset=utf-8");
            await response.WriteStringAsync("Message sent to queue");
        }
    }
}
```

代码清单 6-4
包含触发器的 `QueueReceiver` 类

如果你要将其部署到Azure函数资源中，则必须将这些变量添加到配置中。

图6-4显示了应用程序的日志。第一条日志显示HTTP触发器正在向服务总线队列发送消息，然后该消息被队列触发器处理并消费。

![](img/616843_1_En_6_Fig4_HTML.jpg)

一个用于发送和接收日志的终端窗口截图。它突出了“向队列发送一条消息”和“收到的消息是Azure Adventure！”

图6-4 发送和接收消息的日志

在图6-5中，你可以使用服务总线资源管理器在网站上看到一条消息。要访问它，请转到你的资源，然后点击队列名称，在左侧菜单中你将找到服务总线资源管理器。

![](img/616843_1_En_6_Fig5_HTML.jpg)

服务总线资源管理器的截图。它列出了入队时间（2024年3月10日周日）、投递计数（0）、活动状态、正文大小（16字节）、标签/主题以及消息文本“Azure Adventure”。

图6-5 服务总线资源管理器中的一条新消息

## 创建主题和订阅

在本节中，我们将创建一个主题，并让一个消费者订阅该主题。创建主题后，你可以为消费者添加订阅，以便从主题接收消息。要创建主题，请遵循以下步骤：

![](img/616843_1_En_6_Fig7_HTML.jpg)

在Visual Studio 2022中创建新触发器的截图。从新的Azure函数主题接收器下拉菜单中选择了服务总线主题触发器。它列出了连接字符串设置名称、主题名称和订阅名称。

图6-7 在Visual Studio 2022中创建新触发器

![](img/616843_1_En_6_Fig6_HTML.jpg)

在服务总线中创建主题的截图。它列出了名称、最大主题大小（1 GB）、消息生存时间（14天），以及用于启用空闲主题自动删除、重复检测、分区和支持排序的复选框。

图6-6 创建新主题的表单

*   转到资源。

*   点击 + 主题按钮，输入主题名称；其他设置保留默认值，如图6-6所示。

然后创建一个订阅，以便从主题接收消息：

*   转到你的主题。

*   点击 + 订阅按钮。

*   将打开一个新窗格；输入 `azureadventure6subscription` 作为名称，其他值保留默认值。

*   然后点击创建。

## 使用Azure函数消费主题

我们将使用之前创建的项目来发送和接收来自主题的消息。请遵循以下步骤在项目中创建一个新的函数类：

*   添加一个新的Azure函数类，并将其命名为 `TopicReceiver`。

*   选择服务总线主题触发器作为模板。

*   输入主题名称、订阅名称和连接字符串，如图6-7所示。

修改默认代码以处理来自主题的消息，如清单6-5所示。我们在 `Run` 方法中编写了将消息记录到控制台的代码。我们可以通过添加代码来处理消息或根据消息内容执行特定操作来进一步增强功能。还有一个名为 `SendMessageToTopic` 的额外方法，它是一个HTTP触发器类型。当它被调用时，它将使用 `ServiceBusService` 类将消息发送到特定主题。我们在 `ServiceBusTrigger` 函数中使用设置引用来访问主题名称、连接字符串和订阅名称。如果消息发送成功，将向用户返回文本“Message sent to topic”。

```csharp
using Azure.Messaging.ServiceBus;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Http;
using Microsoft.Extensions.Logging;
using System.Net;

namespace AzureAventure6_ServiceBus
{
    public class TopicReceiver
    {
        private readonly ILogger _logger;
        private readonly IServiceBusService _serviceBusService;

        public TopicReceiver(ILogger logger, IServiceBusService serviceBusService)
        {
            _logger = logger;
            _serviceBusService = serviceBusService;
        }

        [Function(nameof(TopicReceiver))]
        public async Task Run(
            [ServiceBusTrigger("%serviceBusTopic%", "%serviceBusSubscription%", Connection = "serviceBusConnectionString")]
            ServiceBusReceivedMessage message,
            ServiceBusMessageActions messageActions)
        {
            _logger.LogInformation($"Received message {message.Body}");
            await messageActions.CompleteMessageAsync(message);
        }

        [Function(nameof(SendMessageToTopic))]
        public async Task SendMessageToTopic([HttpTrigger(AuthorizationLevel.Function, "get", "post")] HttpRequestData req, FunctionContext context)
        {
            await _serviceBusService.SendMessageToTopicWithPropertiesAsync("Adventure");
            await _serviceBusService.SendMessageToTopicWithPropertiesAsync("Walk");

            var response = req.CreateResponse(HttpStatusCode.OK);
            response.Headers.Add("Content-Type", "text/plain; charset=utf-8");
            await response.WriteStringAsync("Message sent to topic");
        }
    }
}
```

清单6-5 `TopicReceiver` 类代码

向服务中添加一个新的私有变量，如清单6-6所示，该变量包含主题名称，并在构造函数中为其赋值。

```csharp
// 为清晰起见省略了代码
private readonly string _topicName;

public ServiceBusService(IConfiguration configuration, ILogger logger)
{
    // 为清晰起见省略了代码
    _topicName = configuration["serviceBusTopic"];
}
```

清单6-6 添加新的私有变量

应该向服务中添加一个来自清单6-7的新方法，以处理向指定主题发送消息。此方法使用 `_topicName` 变量来确定将消息发送到哪个主题。与之前的方法类似，我们使用主题名称创建一个发送器，并使用该发送器发送消息。

```csharp
public interface IServiceBusService
{
    Task SendMessageToTopicAsync();
}

public class ServiceBusService : IServiceBusService
{
    // 为清晰起见省略了代码
    public async Task SendMessageToTopicAsync()
    {
        await using var client = new ServiceBusClient(_connectionString);
        ServiceBusSender sender = client.CreateSender(_topicName);
        ServiceBusMessage message = new ServiceBusMessage("Azure Adventure!");

        await sender.SendMessageAsync(message);
        _logger.LogInformation($"Sent a single message to the topic: topicName");
    }
}
```

清单6-7 向主题发送消息的方法

然后，向 `local.settings.json` 文件中添加一个带有值的新设置，如清单6-8所示。

```json
"serviceBusTopic": "azureadventure6topic"
```

"serviceBusSubscription": "azureadventure6subscription"

清单 6-8

添加到设置中的新变量

```

当您运行代码时，它会向指定的主题发送一条消息。然后，服务总线触发器将运行并处理发送到该主题的消息。图 6-8 中的截图显示了在本地运行程序时，服务总线触发器处理消息的过程。

![](img/616843_1_En_6_Fig8_HTML.jpg)

一个终端窗口的截图，显示了程序运行的日志。向主题发送了一条消息：主题名称，并收到消息：Azure Adventure！

图 6-8

运行程序的日志

## 在主题上使用筛选器

我们可以使用主题上的筛选选项来指定触发器应处理哪些消息。这允许对正在处理的消息进行更多的自定义和控制。

第一步是修改订阅以包含所需的筛选条件：

*   转到服务总线资源。
*   单击主题名称。
*   单击左侧菜单中的“订阅”。
*   单击您的订阅名称。
*   编辑筛选器，如图 6-9 所示。将筛选器类型设置为 SQL 筛选器，并在文本字段中输入 “Category = ‘Adventure’”。

    ![](img/616843_1_En_6_Fig9_HTML.jpg)

    一个添加名称和筛选器类型的截图。选择了类别 Adventure 筛选器类型 S Q L 筛选器，并列出了类别 Adventure。下方提供了“保存更改”按钮。

    图 6-9

    订阅的筛选器

*   单击“保存更改”按钮。

我们可以使用 SQL 的 `like` 命令来进一步筛选数据。这将有助于确保您只在订阅中接收到最相关的信息。这个特定的 SQL 查询将进行筛选，只允许属性 “Category” 等于 “Adventure” 的消息通过。

然后，我们向 `ServiceBusService` 类添加一个新的方法 `SendMessageToTopicWithPropertiesAsync`，如清单 6-9 所示。此方法异步地向主题发送带有特定属性的消息。这些属性被添加到 `ServiceBusMessage` 对象的 `ApplicationProperties` 属性中。

```csharp
public interface IServiceBusService
{
    Task SendMessageToTopicWithPropertiesAsync(string category);
}

public class ServiceBusService : IServiceBusService
{
    public async Task SendMessageToTopicWithPropertiesAsync(string category)
    {
        await using var client = new ServiceBusClient(_connectionString);
        ServiceBusSender sender = client.CreateSender(_topicName);
        ServiceBusMessage message = new ServiceBusMessage($"Adventure from {category} category");
        message.ApplicationProperties.Add("Category", category);
        await sender.SendMessageAsync(message);
        _logger.LogInformation($"Sent a single message to the topic: {_topicName}");
    }
}
```

清单 6-9

`ServiceBusService` 的新方法

现在，我们将修改 `TopicReceiver` 类中的 `SendMessageToTopic` 方法，以使用 `ServiceBusService` 类中的 `SendMessageToTopicWithPropertiesAsync` 方法发送多条消息。清单 6-10 中的代码显示了该类的更改。我们用新创建的方法替换了旧的 `SendMessageToTopicAsync` 方法。我们提供不同的值，以便在主题中拥有多条消息。

```csharp
public class TopicReceiver
{
    [Function(nameof(SendMessageToTopic))]
    public async Task SendMessageToTopic([HttpTrigger(AuthorizationLevel.Function, "get", "post")] HttpRequestData req, FunctionContext context)
    {
        await _serviceBusService.SendMessageToTopicWithPropertiesAsync("Adventure");
        await _serviceBusService.SendMessageToTopicWithPropertiesAsync("Walk");
    }
}
```

清单 6-10

修改后的 `SendMessageToTopic` 方法

图 6-10 中的截图显示了使用触发的 HTTP 函数发送消息时运行程序的日志。您可以看到这两条消息已被发送，并且在第二条消息到达主题之前，第一条消息已被接收和处理。

![](img/616843_1_En_6_Fig10_HTML.jpg)

一个运行程序的日志截图，该程序使用触发的 H T T P 函数发送消息。日志显示了发送和接收消息的详细信息。

图 6-10

运行程序日志的截图

## 使用 Bicep 部署资源

为了自动化资源部署，您可以使用 Bicep 脚本。它将帮助您快速高效地设置新环境或无缝推出新配置，无需任何手动干预。清单 6-11 包含了本章中的所有资源，并且可以使用清单 6-12 中的命令轻松部署。

`serviceBusNamespace` 资源在其所属资源组的同一位置定义了一个名为 `azureadventure6` 的命名空间。该命名空间设置为使用标准层，这是一个中端产品，以合理的成本提供可靠的消息传递。

`queue` 资源在已定义的命名空间中指定了一个队列。消息会一直保存，直到被应用程序接收和消费。该队列被命名为 `azureadventure6queue`，表明它可能专用于 `azureadventure6` 命名空间内的特定功能或应用程序。

`topic` 资源在命名空间中创建了一个名为 `azureadventure6topic` 的主题。主题类似于队列，但允许一对多通信。多个订阅可以与单个主题关联，每个订阅都会收到发送到该主题的消息副本。

`subscription` 资源为名为 `azureadventure6subscription` 的主题建立了一个订阅。订阅用于接收发布到主题的消息。

最后，`sqlFilter` 资源为订阅设置了一个名为 `azureadventure6sqlfilter` 的规则。此规则使用类似 SQL 的表达式来筛选消息。在这种情况下，只有属性 `Category` 等于 `Adventure` 的消息才会被传递给订阅。

清单 6-12

部署 Bicep 脚本的命令

```bash
az deployment group create --resource-group Adventure6-servicebus --template-file .\azureadventure6-servicebus.bicep
```

清单 6-11

Bicep 资源定义

```bicep
resource serviceBusNamespace 'Microsoft.ServiceBus/namespaces@2022-10-01-preview' = {
  name: 'azureadventure6'
  location: resourceGroup().location
  sku: {
    name: 'Standard'
    tier: 'Standard'
  }
}

resource queue 'Microsoft.ServiceBus/namespaces/queues@2022-10-01-preview' = {
  parent: serviceBusNamespace
  name: 'azureadventure6queue'
}

resource topic 'Microsoft.ServiceBus/namespaces/topics@2022-10-01-preview' = {
  parent: serviceBusNamespace
  name: 'azureadventure6topic'
}

resource subscription 'Microsoft.ServiceBus/namespaces/topics/subscriptions@2022-10-01-preview' = {
  parent: topic
  name: 'azureadventure6subscription'
}
```


resource `sqlFilter` 'Microsoft.ServiceBus/namespaces/topics/subscriptions/rules@2022-10-01-preview' = {

parent: `subscription`

name: 'azureadventure6sqlfilter'

properties: {

filterType: 'SqlFilter'

sqlFilter: {

sqlExpression: 'Category = \'Adventure\''

}

}

}

清单 6-11

包含服务总线资源的 Bicep 脚本

## 总结

在本章中，我们学习了什么是 Azure Service Bus。我们介绍了该服务的主要功能，还学习了如何从队列或主题中消费消息以及如何发送消息。该服务以拉取模式运行，即接收方主动从队列或主题中获取消息。因此，当我们创建带有触发器的 Azure 函数时，它会按指定的时间间隔在系统中检查新消息。

它还支持用于消息队列和主题的 AMQP 开放标准。这有助于确保消息的传递，并确保系统组件之间的通信是可靠的。

Service Bus 在创建主题时为我们提供了许多选项，例如指定消息的生存时间、启用重复检测以及定义自定义消息属性。

在本章末尾，我们学习了如何使用 `bicep` 脚本来自动创建具有特定配置的资源。

# 7. SQL Server

在本章中，我们将使用 Azure 上的 SQL Server。建议在继续之前具备基本的 SQL 知识。该数据库是一个功能强大的系统，用于存储具有关系能力的数据。Azure 上的 SQL Server 为企业提供了众多优势，例如可伸缩性和高可用性。

在 Azure 平台上，每个 SQL Server 都可以拥有多个数据库。本章将指导您如何设置和使用 Azure 上的 SQL Server 来满足您的数据存储需求。了解 SQL 基础知识将帮助您有效地导航和使用这个强大数据库系统的功能。

SQL Server 在 Azure 上作为完全托管的平台即服务（PaaS）产品进行托管。我们不需要管理底层基础设施，但仍然可以调整服务器配置，例如虚拟网络、存储大小和性能级别，以满足我们的特定需求。

SQL 数据库也可以托管在虚拟机上，此时用户需要提供 SQL Server 许可证并自行管理虚拟机。然而，此选项可能需要更多的技术专长和维护工作。

另一种方案是使用 SQL 托管实例来简化访问管理和身份验证过程。此资源非常适合那些希望获得托管 SQL 数据库的好处，但又不想增加管理虚拟机的复杂性的用户。使用 SQL 托管实例，用户可以根据需要轻松地向上或向下扩展资源，而无需担心服务器配置或维护任务。所有更新和维护都是自动完成的，无需用户参与。这可以为组织节省时间和资源。

## 创建 SQL Server

在本节中，我们将创建一个 SQL Server 实例并进行配置，以确保它能与我们的应用程序一起工作。我们还将设置用户权限和网络规则。请按照以下步骤创建和配置 SQL Server：

![图 7-1 SQL 数据库表单](img/616843_1_En_7_Fig1_HTML.jpg)

*   点击“创建”。

*   如图 7-1 所示填写表单。

![图 7-2 创建 SQL Server](img/616843_1_En_7_Fig2_HTML.jpg)

*   点击“新建”按钮来创建和配置一个服务器，如图 7-2 所示。

![图 7-3 计算层和配置的截图](img/616843_1_En_7_Fig3_HTML.jpg)

*   转到“服务和计算层”。图 7-3 中的截图显示了开发环境的可用选项和建议。

![图 7-4 服务器的网络选项](img/616843_1_En_7_Fig4_HTML.jpg)

*   在“网络”选项卡中，选择公共终结点，以便我们可以从本地计算机连接到数据库。

*   同时，勾选“添加当前客户端 IP 地址”并允许 Azure 服务连接到服务器；否则，您将被阻止，无法连接到数据库。这些选项在图 7-4 中可见。

*   点击“查看 + 创建”按钮，然后等待部署完成。

当资源部署完成后，转到 SQL Server 资源。在“信息”部分，如图 7-5 所示，您可以看到服务器名称（这是一个 URL）、是否存在弹性池、定价层是什么、有关最后还原点的信息，以及数据库连接字符串的链接。

![图 7-5 SQL Server 的信息部分](img/616843_1_En_7_Fig5_HTML.jpg)

`DTU` 作为衡量其能够提供的资源的一种度量。`DTU` 由 CPU、内存和读/写操作组成。可以根据应用程序的需求调整 `DTU` 级别。`DTU` 对于企业确定 Azure SQL 数据库服务的成本也至关重要。调整 `DTU` 级别有助于优化在 Azure SQL 数据库上运行的应用程序的性能和成本效益。

要更改或删除 Entra 管理员，请转到 `Microsoft Entra ID` 设置，如图 7-6 所示，点击“设置管理员”以更改或添加管理员，或点击“删除管理员”按钮以删除管理员。如果需要，您可以仅使用 Entra ID 帐户连接到服务器，包括应用程序。这将在第 9 章中进一步讨论。

![图 7-6 SQL Server 的 Microsoft Entra 管理员访问](img/616843_1_En_7_Fig6_HTML.jpg)

要添加更多 IP 或删除旧 IP，请转到网络设置。您将看到如图 7-7 所示的防火墙规则。您可以使用标有“添加防火墙规则”的按钮来添加新的 IP 或 IP 范围，或删除现有的 IP。它还会建议将您当前的 IP 添加到规则中。

![图 7-7 更改防火墙规则](img/616843_1_En_7_Fig7_HTML.jpg)

默认情况下，服务器对公众是禁用的。这就是为什么您必须添加您的 IP、虚拟网络或其他 IP 来授予对服务器的访问权限。

在资源组视图中，您将看到该组内所有资源的列表，如图 7-8 所示。将有一个列出的名称的服务器，以及所有数据库，其服务器名称位于大括号内。

![图 7-8 包含 SQL Server 和数据库的资源组视图](img/616843_1_En_7_Fig8_HTML.jpg)

## 准备数据

为了准备数据，我们将通过 Azure 门户使用 SQL 编辑器登录。这是门户中的一个查询编辑器，允许我们在数据库上编写和执行查询。转到数据库资源，在左侧菜单中，单击“SQL 编辑器”选项。使用清单 7-1 中的脚本来创建一个新表。表名为 `Book`；它包含 `Id` 列（作为主键）和 `Title` 列（`varchar` 类型，限制长度为 255）。图 7-9 展示了在 SQL 查询中运行该脚本时的效果。

![图 7-9 在 SQL 编辑器上运行的脚本](img/616843_1_En_7_Fig9_HTML.jpg)

```sql
CREATE TABLE Book (
  ID INT IDentity(1,1) PRIMARY KEY,
  Title VARCHAR(255)
);
```

清单 7-1

创建表的脚本


现在，您可以运行任何 SQL 查询，例如 `SELECT * FROM [dbo].[Book]`，以列出表中的所有行。

图 7-10 展示了在门户提供的 SQL 编辑器中查看和选择 Book 表以查询数据的界面。

![](img/616843_1_En_7_Fig10_HTML.jpg)

SQL 编辑器表菜单的屏幕截图。它有一个包含列标题（Book、ID 和 Title）的列表。

图 7-10

SQL 编辑器中的表截图

## 创建连接函数

我们将创建一个具有 HTTP 触发器类型的函数，用于连接到 SQL 数据库，并从 Book 表中添加和检索数据。创建一个名为 `AzureAventure7_SQLDatabase` 的函数，函数名为 `SayHiSql`。

首先，向项目添加一个 `Microsoft.Data.SqlClient` NuGet 包。然后，我们将创建一个 `SQLService` 类（来自清单 7-2），它将处理所有数据库操作。在构造函数中，我们注入 `ILogger` 接口并将其赋值给私有变量，并使用 `IConfiguration` 接口从环境设置中获取连接字符串。

我们有一个 `AddBook` 方法，它接受一个字符串作为参数，并将数据插入到 Book 表中。

首先，我们创建一个 `SqlConnection` 对象，并使用 `OpenAsync` 方法打开一个 SQL 连接。然后，我们创建一个 `SqlCommand` 对象，其中包含插入书名的查询，接着使用 `AddWithValue` 方法添加一个属性；第一个参数是属性名称，第二个参数是值。然后，我们运行 `ExecuteNonQueryAsync` 方法来执行 SQL 查询。最后，我们记录已添加书名的信息。

我们还有一个 `GetBooks` 方法，它从表中检索所有书名，将它们连接起来，并作为一个字符串返回。我们使用检索查询创建一个 SQL 命令。`ExecuteReaderAsync` 方法返回一个对象，我们对其使用 `Read` 方法读取到最后一行。每个书名都被追加到 `StringBuilder` 对象中，然后在方法末尾返回。

```csharp
using Microsoft.Data.SqlClient;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Logging;
using System.Text;

namespace AzureAventure7_SQLDatabase
{
    public interface ISqlService
    {
        Task AddBook(string title);
        Task GetBooks();
    }

    public class SqlService : ISqlService
    {
        private readonly string _connectionString;
        private readonly ILogger _logger;

        public SqlService(IConfiguration configuration, ILogger logger)
        {
            _connectionString = configuration.GetValue("SQLConnectionString");
            _logger = logger;
        }

        public async Task AddBook(string title)
        {
            using var connection = new SqlConnection(_connectionString);
            await connection.OpenAsync();

            var command = new SqlCommand("INSERT INTO Book (Title) VALUES (@title)", connection);
            command.Parameters.AddWithValue("@title", title);
            await command.ExecuteNonQueryAsync();
            _logger.LogInformation("Added book to the database");
        }

        public async Task GetBooks()
        {
            using var connection = new SqlConnection(_connectionString);
            await connection.OpenAsync();

            var command = new SqlCommand("SELECT Title FROM Book", connection);
            var stringBuilder = new StringBuilder();
            var reader = await command.ExecuteReaderAsync();

            while (reader.Read())
            {
                stringBuilder.Append(reader["Title"]);
                stringBuilder.Append(", ");
            }

            return stringBuilder.ToString();
        }
    }
}
```

清单 7-2

`SqlService` 类

清单 7-3 中的代码是一个用于管理 SQL 数据库的 C# 函数。它通过名为 `ISqlService` 的服务接口与 SQL 数据库进行交互。该函数由 HTTP 请求触发，如 `HttpTrigger` 属性所示，该属性允许 GET 和 POST 方法，并且不需要身份验证。

当函数被调用时，它通过 `ISqlService` 使用 `AddBook` 方法对 SQL 数据库执行两个操作：添加两本新书，书名分别为“Azure Adventure”和“History of hello worlds”。添加这些书后，它使用 `GetBooks` 方法检索数据库中所有书籍的列表。然后，该函数发送一个状态码为 OK 的 HTTP 响应，表示操作成功。

```csharp
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Http;
using Microsoft.Extensions.Logging;
using System.Net;

namespace AzureAventure7_SQLDatabase
{
    public class SayHiSql
    {
        private readonly ISqlService _sqlService;

        public SayHiSql(ISqlService sqlService)
        {
            _sqlService = sqlService;
        }

        [Function(nameof(SayHiSql))]
        public async Task Run([HttpTrigger(AuthorizationLevel.Anonymous, "get", "post")] HttpRequestData req)
        {
            await _sqlService.AddBook("Azure Adventure");
            await _sqlService.AddBook("History of hello worlds");

            var books = await _sqlService.GetBooks();
            return req.CreateResponse(HttpStatusCode.OK);
        }
    }
}
```

清单 7-3

SQL 函数

# 部署函数

为了测试该函数，我们将其部署到 Azure 门户。在运行之前，我们需要设置必要的环境变量。从 SQL 数据库复制连接字符串，转到您的数据库资源，找到并单击“显示数据库连接字符串”，然后将其复制并粘贴到配置中，变量名为 `SQLConnectionString`。

要测试它，请转到您的函数，然后选择“测试并运行”；单击“测试”按钮。当程序运行时，您将在“日志”选项卡中看到输出，如图 7-11 所示。之后，您可以返回 SQL 编辑器并查询数据库以验证数据。

![](img/616843_1_En_7_Fig11_HTML.jpg)
*图 7-11 运行 `SayHiSql` 函数日志（函数日志的屏幕截图，文本显示“Connected!”，后面跟着五行文本。每行以日期和时间开头，后跟一条消息。）*

# 总结

在本章中，我们介绍了 Azure 上的 SQL 数据库，如何创建它以及可用的其他选项。我们还讨论了如何创建一个简单的函数来管理数据库中的数据，以及如何在 SQL Server 中管理网络以允许我们的应用程序访问。在下一章中，我们将学习如何在密钥保管库中隐藏连接字符串，使用托管标识进行授权，以及使用虚拟网络来增强安全性。

# 8. 密钥保管库

当我们在多个系统之间协作时，需要确保它们都能正确集成并有效通信。这对于保障无缝运行和避免潜在问题至关重要。另一个问题是安全性。为了提高安全性，我们必须使用机密、证书或其他方法来验证组件或系统之间的身份。这些字符串或文件非常重要，需要加以保护，防止未经授权的访问。这时，密钥保管库就能派上用场。

Azure 密钥保管库是一项基于云的服务，为机密信息提供受保护的存储。它提供了一种安全的方式来存储和监管机密数据，例如密码、证书和加密密钥。该服务允许你通过实施访问限制和审计来管理对这些机密信息的访问，以确保符合法规要求。此外，它还提供监控功能，并能针对任何未经授权访问你存储的机密信息的行为发送通知。

- **密钥**用于加密、解密以及签名和验证过程等加密操作。
- **机密**可用于授权其他系统或服务。机密应安全存储，并且仅允许授权用户访问。机密可以是随机字符串、连接字符串或经过验证的令牌。
- **证书**可用作身份验证和授权目的的机密。

总的来说，Azure 密钥保管库为管理密钥、机密和证书提供了一项安全服务。通过有效利用其功能，你可以增强应用程序和数据的安全性。

## 创建密钥保管库

要创建密钥保管库，我们可以使用 Azure 门户或 Bicep 模板：

![](img/616843_1_En_8_Fig1_HTML.jpg)
*图 8-1 创建密钥保管库的表单（一张创建密钥保管库表单的截图。它包含以下选项：订阅、区域、定价层、恢复选项。）*

1.  搜索“密钥保管库”。
2.  点击“创建”按钮。
3.  填写名称值，其他值保留默认设置，如图 8-1 所示。将资源组更改为你的目标资源组。
4.  在“访问配置”中，更改保管库访问策略，如图 8-2 所示。基于角色的访问控制将在下一章讨论。

    ![](img/616843_1_En_8_Fig2_HTML.jpg)
    *图 8-2 密钥保管库的权限（一张包含以下单选按钮的截图：Azure 基于角色的访问控制、保管库访问策略。）*

5.  默认情况下，你的帐户将被添加到访问列表中，并拥有管理密钥、机密和证书资源的所有权限。
6.  在网络和标签选项卡中，保留默认选项。确保启用了公共访问。
7.  点击“查看 + 创建”按钮，最后点击“创建”按钮来创建你的密钥保管库。

部署资源后，你将收到保管库 URI。你可以使用它从应用程序连接到该资源。在信息部分，你将看到 SKU/定价层，以及是否启用了 `soft-delete` 或 `purge protection` 的信息。

- `soft-delete` 意味着已删除的资源在永久删除之前会保留一段时间，以便在需要时更容易恢复。
- `purge protection` 可防止意外删除对基础设施至关重要的资源。它会强制将密钥在回收站中保留一段时间。

## 创建机密

在使用 C# 和 SDK 在应用程序中处理机密之前，让我们先在密钥保管库中创建一个机密：

1.  转到密钥保管库，在左侧菜单中选择“机密”。
2.  点击“生成/导入”按钮。
3.  将打开一个新表单，如图 8-3 所示。输入名称和机密值，出于安全目的，该值将用一系列星号屏蔽。其他值保留默认设置。

    ![](img/616843_1_En_8_Fig3_HTML.jpg)
    *图 8-3 创建机密的表单（一张创建机密密钥保管库表单的截图。它包含以下字段：名称、内容类型、设置激活日期、设置过期日期。）*

4.  然后点击“创建”按钮来添加机密。

还有其他可用选项。如果你希望为机密值设置时间限制，可以设置激活和过期日期，甚至可以添加标签来对机密进行分类和组织。

## 创建函数

应用程序中最常见的操作是检索机密值。在本节中，我们将学习如何使用 C# 代码检索、删除和创建机密，并在需要更新时替换它们。

当你创建 HTTP 触发器类型的函数时，请从 NuGet 库安装以下包：

- `Azure.Security.KeyVault.Secrets` – 包含用于管理密钥保管库中机密的对象。
- `Azure.Identity` – 可用于从代码向密钥保管库进行身份验证。

从信息资源中获取你的密钥保管库 URI，并在 `local.settings.json` 中创建一个变量，使其看起来像清单 8-1 中的代码。

```json
"KeyVaultUri": "YourKeyVaultUri"
```

*清单 8-1 密钥保管库变量*

让我们创建一个 `VaultService` 类。使用清单 8-2 中的代码。它包含一个私有的只读字段 `_keyVaultUri`，用于存储密钥保管库的 URI。该 URI 从应用程序的配置中获取。`VaultService` 的构造函数接受一个 `IConfiguration` 对象，并用它来初始化 `_keyVaultUri` 字段。`VaultService` 类中的 `GetSecretAsync` 方法创建一个 `SecretClient` 对象，该对象是 Azure SDK 的一部分，负责与密钥保管库通信。`SecretClient` 使用密钥保管库 URI 和一个 `DefaultAzureCredential` 对象进行初始化，后者处理与 Azure 服务的身份验证。然后，该方法在 `SecretClient` 上调用 `GetSecretAsync`，并传入 `secretName`。等待此调用的结果，提取机密的值并返回。

```csharp
using Azure.Identity;
using Azure.Security.KeyVault.Secrets;
using Microsoft.Extensions.Configuration;

namespace AzureAventure8_KeyVault
{
    public interface IVaultService
    {
        Task<string> GetSecretAsync(string secretName);
    }

    public class VaultService : IVaultService
    {
        private readonly string _keyVaultUri;

        public VaultService(IConfiguration configuration)
        {
            _keyVaultUri = configuration["KeyVaultUri"];
        }

        public async Task<string> GetSecretAsync(string secretName)
        {
            var keyVaultClient = new SecretClient(new Uri(_keyVaultUri), new DefaultAzureCredential());
            return (await keyVaultClient.GetSecretAsync(secretName)).Value.Value;
        }
    }
}
```

*清单 8-2 `VaultService` 类*

然后，修改 HTTP 函数，使其看起来像清单 8-3 中的代码。我们将 `IVaultService` 注入到构造函数中，然后可以在方法中使用 `GetSecretAsync` 方法访问机密值，随后该值会显示在函数的日志中。

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Extensions.Logging;

namespace AzureAventure8_KeyVault
{
    public class VaultFunction
    {
        private readonly ILogger _logger;
        private readonly IVaultService _vaultService;

        public VaultFunction(ILogger<VaultFunction> logger, IVaultService vaultService)
        {
            _logger = logger;
            _vaultService = vaultService;
        }
    }
}
```

_logger = `_logger`;

_vaultService = `_vaultService`;

}

[Function(nameof(ReadSecret))]

public async Task `ReadSecret`([HttpTrigger(AuthorizationLevel.Anonymous, "get", "post")] HttpRequest req)

{

var secretName = "AdventureSecret";

var secret = await `_vaultService`.GetSecretAsync(secretName);

_logger.LogInformation($"Secret: {secret}");

return new OkResult();

}

}

}

### 清单 8-3

调用保管库服务获取机密的函数代码

确保你已向依赖注入（DI）的服务集合中添加了一个新服务，如清单 8-4 所示。

```
services.AddSingleton();
```

### 清单 8-4

为 `VaultService` 设置依赖注入

在运行函数之前，请确保你已在 Visual Studio 中登录到 Azure 云。请按照以下步骤操作以确保登录：

*   转到“工具”。
*   然后选择“选项”。
*   在搜索栏中输入“Azure”一词，然后选择“Azure 服务身份验证”选项，如图 8-4 所示。

![](img/616843_1_En_8_Fig4_HTML.jpg)

一张标题为“选项”的截图，突出显示了以下选项：Azure 服务身份验证。

图 8-4
Visual Studio 中的 Azure 身份验证

*   如果你的帐户未显示或出现错误，请输入你的凭据以验证你的帐户。

如果你运行程序并请求 API，系统将使用你的 Azure 帐户自动进行身份验证。然后你应该会在日志控制台中看到显示的机密。为了将来的安全，请不要在日志中记录机密、密钥或证书指纹。

让我们从清单 8-5 中向服务类添加两个新方法：删除和更新机密。在这两个方法中，我们都使用 URI 和一个 `DefaultAzureCredential` 对象创建了一个 `SecretClient` 对象。然后，我们使用 `StartDeleteSecretAsync` 方法启动删除机密的过程，或使用 `SetSecretAsync` 方法更新机密。

同时将这些方法添加到接口中。

```
public async Task DeleteSecretAsync(string secretName)
{
    var keyVaultClient = new SecretClient(new Uri(_keyVaultUri), new DefaultAzureCredential());
    await keyVaultClient.StartDeleteSecretAsync(secretName);
}

public async Task UpdateSecretAsync(string secretName, string secretValue)
{
    var keyVaultClient = new SecretClient(new Uri(_keyVaultUri), new DefaultAzureCredential());
    await keyVaultClient.SetSecretAsync(secretName, secretValue);
}
```

### 清单 8-5

`VaultService` 类的新方法

修改函数的代码，使其看起来像清单 8-6 中的代码，以创建一个管理机密的流程。该流程首先使用 `UpdateSecretAsync` 方法更新一个机密，其中 `secretName` 是机密的标识符，`"Adventure"` 是分配的新值。更新之后，`GetSecretAsync` 方法检索更新后的机密以确认更改，并使用 `LogInformation` 记录结果。

随后，代码尝试使用 `DeleteSecretAsync` 删除该机密。删除后，它尝试检索已删除的机密以确保其已被移除。如果机密仍然可检索，则记录该信息。但是，如果未找到机密（这是删除后的预期结果），则使用 `LogError` 记录错误。此错误处理至关重要，因为它确认了机密的删除，并确保敏感信息不会被遗留访问。

```
await _vaultService.UpdateSecretAsync(secretName, "Adventure");
var secretUpdated = await _vaultService.GetSecretAsync(secretName);
_logger.LogInformation($"Secret updated with {secretUpdated}");

await _vaultService.DeleteSecretAsync(secretName);
try
{
    var secretDeleted = await _vaultService.GetSecretAsync(secretName);
    _logger.LogInformation($"Secret deleted: {secretDeleted}");
} catch
{
    _logger.LogError("Secret not found");
}
```

### 清单 8-6

HTTP 函数的新代码流程

## 添加应用程序权限

现在我们将为访问 Key Vault 授予权限。添加应用程序权限将使代码能够安全地访问和管理 Key Vault 中的机密。此步骤对于维护数据安全和防止未经授权访问敏感信息至关重要。

在将 Azure Function 的访问权限添加到 Key Vault 之前，你需要启用标识。这将在下一章关于托管标识的内容中详细讨论。

![图 8-5](img/616843_1_En_8_Fig5_HTML.jpg)
*一张标题为“key vault app adventure”的截图突出显示了以下选项：标识、系统分配。*

图 8-5 为 Azure Function 启用的标识

*   转到你的 Azure Function。
*   转到“标识”设置。
*   将按钮切换到“开”，如图 8-5 所示。

现在，在 Entra ID 中，将注册一个新的应用；你可以前往那里搜索它并检查其属性。

为了授予对该服务的访问权限，请遵循以下步骤：

*   转到 Key Vault 服务。
*   单击“访问策略”。
*   单击“创建”按钮。
*   你可以从模板中选择一个配置。但是，限制权限是一个好建议。现在，按图 8-6 所示选择权限。
    ![图 8-6](img/616843_1_En_8_Fig6_HTML.jpg)
    *权限选项卡的快照。它包括密钥权限、机密权限和证书权限。*

    图 8-6 Key Vault 的权限
*   在“主体”选项卡中，选择你的帐户。
*   在“应用程序”选项卡中，搜索你的应用注册，如图 8-7 所示。
    ![图 8-7](img/616843_1_En_8_Fig7_HTML.jpg)
    *一张标题为“创建访问策略”的截图包含以下选项：权限、主体、应用程序。*

    图 8-7 搜索应用程序
*   单击“下一步”，然后单击“创建”按钮完成。

如果你部署应用程序并运行程序，你应该会看到如图 8-8 所示的日志。消息指示机密是否被正确读取、更新或删除，以及读取失败的情况。

![图 8-8](img/616843_1_En_8_Fig8_HTML.jpg)
*一张包含运行程序日志的截图。*

图 8-8 运行程序的日志

## 恢复机密

要恢复机密，你可以通过 UI 进行操作，如图 8-9 所示。转到你的 Key Vault 中的机密，然后单击“恢复”按钮。现在你可以选择已删除的机密，并单击“恢复”按钮将其移回。另一种方法是使用 `SecretClient` 对象中的 `StartRecoverDeletedSecret` 方法。

![图 8-9](img/616843_1_En_8_Fig9_HTML.jpg)
*一张标题为“恢复或清除已删除的机密”的截图启用了以下文本：名称、Adventure Secret。*

图 8-9 恢复已删除的机密

## 创建证书

让我们看看在 Azure Key Vault 中生成或导入证书是多么简单：

![图 8-10](img/616843_1_En_8_Fig10_HTML.jpg)
*一张标题为“创建证书”的快照包含以下选项：证书创建方法、证书名称、证书颁发机构类型、使用者、DNS 名称、有效期、内容类型、生命周期操作类型、生命周期百分比。*

图 8-10 生成证书
*   转到该服务。
*   转到“证书”部分。
*   单击“导入/生成”按钮。
*   在图 8-10 中，你可以看到如何填写字段以生成新证书。将“生命周期操作类型”字段设置为在证书过期前自动续订。然后单击“创建”以生成新证书。

在高级策略配置中，如果需要，你可以设置其他选项，我们将设置默认值。你还可以设置标签以将证书分组，便于管理。

创建证书后，它应该会显示在证书列表中。将 `Azure.Security.KeyVault.Certificates` 包安装到项目中，以便在 Azure Key Vault 中对证书进行操作。安装包后，你就可以开始安全地管理证书了。

我们从清单 8-7 中添加了两个方法。`GetSecretCertificateAsync` 是一个方法，它使用指定的名称从 Key Vault 检索机密证书，并将其作为 `X509Certificate2` 返回。在方法内部，它创建了一个 `SecretClient`。当我们使用 `GetSecretAsync` 方法获取证书的 base64 字符串时，它通过 `FromBase64String` 方法转换为字符串，这样我们就可以使用此字符串创建一个新的 `X509Certificate2` 对象。这个新对象随后可用于身份验证目的。`GetCertificateAsync` 方法返回一个 `KeyVaultCertificateWithPolicy` 类型的对象，该对象包含证书及其策略详细信息。在此方法中，我们创建 `CertificateClient` 对象，然后使用 `CertificateClient` 对象的 `GetCertificateAsync` 方法来检索证书信息。

```csharp
public async Task GetSecretCertificateAsync(string certificateName)
{
    var keyVaultClient = new SecretClient(new Uri(_keyVaultUri), new DefaultAzureCredential());
    var secret = await keyVaultClient.GetSecretAsync(certificateName);
    return new X509Certificate2(Convert.FromBase64String(secret.Value.Value));
}

public async Task GetCertificateAsync(string certificateName)
{
    var keyVaultClient = new CertificateClient(new Uri(_keyVaultUri), new DefaultAzureCredential());
    var certificate = await keyVaultClient.GetCertificateAsync(certificateName);
    return certificate.Value;
}
```

清单 8-7 管理证书的方法

清单 8-8 包含一个流程，该流程使用先前创建的方法从安全保管库服务中检索并记录有关数字证书的信息。首先，声明一个变量 `certificateName`，其值为“adventurecertificate”，这大概是我们想要检索的证书的标识符。然后，代码异步调用对象 `_vaultService` 上的方法 `GetCertificateAsync`，并将证书名称作为参数传递。此方法调用返回一个证书对象，该对象包含证书的各种属性，例如其名称和生效日期（NotBefore）。

```csharp
var certificateName = "adventurecertificate";
var certificate = await _vaultService.GetCertificateAsync(certificateName);
_logger.LogInformation($"Certificate name {certificate.Name}, expiry date {certificate.Properties.NotBefore}");

var certificateDownloaded = await _vaultService.DownloadCertificateAsync(certificateName);
_logger.LogInformation($"Certificate2: {certificateDownloaded.Thumbprint}");
```

清单 8-8 使用这些方法的新流程

图 8-11 显示了使用我们之前创建的流程运行程序的日志。你可以看到它显示了证书对象及其我们希望它展示的属性。

![图 8-11](img/616843_1_En_8_Fig11_HTML.jpg)
*一个 Windows 终端包含运行程序的日志，其中显示了证书对象。*

图 8-11 检索证书的日志记录

## 用于部署的 Bicep 脚本

清单 8-9 是一个脚本，用于自动部署一个 `标准` 层级的 Key Vault 资源，并使用对象中提供的名称。`标准` 层级仅使用软件密钥进行加密。要使用 HSM（硬件安全模块），你必须使用 `高级` 层级。属性名称设置为 `adventure-keyvault`；这就是我们的资源在全局范围内的命名方式。该脚本使用你默认选择的订阅、租户和资源组。

## 本章小结

```bicep
resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: 'adventure-keyvault'
  location: resourceGroup().location
  properties: {
    tenantId: subscription().tenantId
    sku: {
      family: 'A'
      name: 'Standard'
    }
  }
}
```
清单 8-9 用于部署 Key Vault 服务的 Bicep 脚本

Azure Key Vault 是一个非常实用的服务，用于存储和管理敏感信息，例如机密、证书和连接字符串。学完本章后，你应该知道如何创建机密或生成带有自动续订选项的证书。我们提供了如何在函数中使用它们的示例代码清单，以及用于自动化部署的 Bicep 脚本示例。最佳实践是仅限授权和受信任的用户访问 Key Vault 以管理敏感数据。这样，我们可以限制可用于获取内部系统访问权限的信息泄露的可能性。