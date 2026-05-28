# 9. 托管标识与 RBAC

在 Azure 中处理许多服务时，我们通常使用机密或连接字符串来进行连接和身份验证。这样，我们就有了安全保障。如果我们能放弃连接字符串，直接调用数据呢？这时，托管标识就派上用场了。托管标识允许服务无需机密或连接字符串即可向 Azure 服务进行身份验证。这是从 Azure 服务访问数据的一种更安全、更便捷的方式。这对于需要在 Azure 中运行并安全访问其他 Azure 资源的应用程序尤其有用。它消除了在代码库或 Key Vault 中存储敏感信息的需要。

这个过程很简单：当一个具有托管标识的资源尝试访问另一个服务时，它会向 Entra ID 请求一个令牌。然后，Entra ID 会验证该标识并返回一个令牌，资源可以使用该令牌向它试图访问的服务证明其身份。这种基于令牌的方法是一种安全的身份验证和授权方法，确保凭据不会存储在代码或配置文件中，从而降低了凭据泄露的风险。

系统分配标识仅为单个资源创建，因此不能在多个服务之间共享。它会在 Entra ID 中自动创建一个标识。当资源被删除时，该标识也会被删除。这是一个缺点，因为之后你必须重新设置权限才能访问其他资源。

用户分配标识是为多个资源创建的。它可以分配给 Azure 中的多个资源。一个资源也可以分配多个标识。

托管标识还简化了权限和访问控制的管理。通过使用 Azure 的基于角色的访问控制 (RBAC)，你可以定义该标识可以访问哪些资源以及访问级别。这种细粒度的控制允许创建更安全、更易于管理的环境，因为可以在不更改应用程序代码的情况下调整权限。这有助于降低未经授权访问和潜在安全漏洞的风险。

## Azure Functions 中的托管标识

在本章中，我们将探讨如何在 Azure Functions 中使用托管标识，无需在代码中存储凭据即可安全地访问 Azure 资源。我们还将展示如何在不使用 API 密钥或其他机密的情况下安全地调用其他函数。

首先，按照第 2 章概述的步骤创建一个 Azure 函数。然后，按照以下步骤在函数中启用标识：

*   转到 Azure Function 资源。

*   在左侧菜单中，选择“标识”。

*   将开关更改为“开”，然后单击“保存”按钮。

它将在 Entra ID 中自动为此函数创建一个标识。然后，按照第 2 章所示，创建另一个具有应用身份验证的函数。

如果应用程序已通过 Azure 应用程序注册进行身份验证，则可以在应用程序中使用此标识进行身份验证和授权。

要允许应用程序从身份验证应用程序获取访问令牌，我们必须创建一个角色，并将调用方应用程序注册添加到身份验证应用程序。

第一步是在身份验证应用程序注册中创建一个“Customer”角色。

![](img/616843_1_En_9_Fig1_HTML.jpg)

编辑应用程序角色窗口的屏幕截图。它显示了一个应用程序的详细信息。详细信息包括显示名称、允许的成员类型和值。

图 9-1

添加新的应用程序角色

*   转到 Entra ID；使用名称或 ID 在应用程序注册中找到它。

*   转到角色设置。

*   单击“创建应用角色”按钮。

*   如图 9-1 所示，输入 `Consumer` 作为值。

完成后，复制身份验证应用程序的标识并获取使用者角色的标识。要分配调用方应用程序注册到身份验证应用程序注册，请使用清单 9-1 中的脚本。在运行之前，请安装带有 Azure AD 模块的 Azure PowerShell 包。这将使你能够成功地将调用方应用程序注册分配给身份验证应用程序注册。脚本的第一个命令将打开一个浏览器以登录 Azure。然后，我们提供函数名称以获取其应用程序注册。接着，我们获取身份验证应用程序的服务主体。最后，我们使用使用者角色将调用方应用程序注册分配给身份验证应用程序注册。

```
Connect-AzureAD
$clientAppReg = Get-AzureADServicePrincipal -SearchString 'adventure-caller'
$authenticationAppRegistration = Get-AzureADServicePrincipal -ObjectId {enter-auth-app-object-id}
$consumerRoleId = '{enter-consumer-role-id}'
New-AzureADServiceAppRoleAssignment -ObjectId $clientAppReg.ObjectId -PrincipalId $clientAppReg.ObjectId -ResourceId $authenticationAppRegistration.ObjectId -id $consumerRoleId
```

清单 9-1
用于分配使用者角色的 PowerShell 脚本

创建一个 Visual Studio 函数项目；将默认的 HTTP 触发器类更改为具有一个简单的返回对象，如清单 9-2 所示。

```
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Azure.Functions.Worker;
namespace AzureAdventure8_Identity
{
public class HelloFunctionHttpTrigger
{
[Function("HelloFunction")]
public IActionResult HelloFunction([HttpTrigger(AuthorizationLevel.Anonymous, "get", "post")] HttpRequest req)
{
return new OkObjectResult("Hello from the other side!");
}
}
}
```

清单 9-2
Hello 函数代码

在第二个函数中，我们返回消息 `"Hello from the other side!"` 作为 `OkObjectResult`。

现在我们来创建第二个函数来调用 API。首先，将 Azure.Identity NuGet 包添加到项目中。这个包可以帮助程序员轻松、安全地通过 Azure 服务进行身份验证。我们将添加 GetDataService 服务类，该类包含从标识获取访问权限的逻辑，然后调用函数来获取数据。清单 9-3 展示了该服务的类。`GetDataAsync` 方法异步处理 API 调用。在该方法内部，我们使用私有方法 `GetAccessToken` 来检索 API 调用的访问令牌，该方法利用 Azure 的 `DefaultAzureCredential` 类来简化针对各种 Azure 服务的身份验证。获取令牌后，它会创建一个 `HttpClient` 实例，向指定的 URL（`httpFunctionApiUrl`）发送 HTTP GET 请求。如果请求成功，它会将响应内容读取为字符串并记录信息。如果失败，它会记录包含状态码的错误信息。

`GetAccessToken` 方法特别值得关注，因为它演示了如何获取特定资源的 Azure Entra ID 令牌，在本例中由占位符 `<function-api-guid>` 表示。然后，该令牌用于验证 `HttpClient` 发出的 HTTP 请求。令牌通过请求的 Authorization 标头传递，以确保正确的身份验证和授权。`<function-api-guid>` 占位符是应用程序标识设置中的一个 GUID。

进入 `/path.to/xxx` 目录，找到 `xxx.json`。

在表达式 `cvar = avar + bvar` 中，加法运算符（`+`）将 `avar` 与 `bvar` 相加，得到它们的和 `cvar`

在 `List.of(arg0, arg1, arg2)` 中，`List` 接口的工厂方法 `of()` 接受一系列的元素，返回包含它们的只读列表。

之后我们这样调用 `cmd` 命令：`cmd arg0 arg1 arg2`。

```csharp
if (condVar > someVal) {console.log("xxx")}
```

将服务注入添加到 HTTP 触发器函数中，如清单 9-4 所示，并调用 `GetDataAsync` 方法从另一个 API 获取数据。不要忘记将服务添加到 `Program` 类中的注入服务中，如清单 9-5 所示。

```
services.AddScoped();
```
**清单 9-5 将服务类添加到注入配置**

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.Azure.Functions.Worker;
namespace AzureAdventure8_Caller
{
    public class CallerFunctionHttpTrigger
    {
        private readonly IGetDataService _getDataService;
        public CallerFunctionHttpTrigger(IGetDataService getDataService)
        {
            _getDataService = getDataService;
        }
        [Function("Caller")]
        public async Task Caller([HttpTrigger(AuthorizationLevel.Anonymous, "get", "post")] HttpRequest req)
        {
            await _getDataService.GetDataAsync();
        }
    }
}
```
**清单 9-4 在函数中使用该类获取数据**

```csharp
using Azure.Core;
using Azure.Identity;
using Microsoft.Extensions.Logging;
namespace AzureAdventure8_Caller
{
    public interface IGetDataService
    {
        Task GetDataAsync();
    }
    public class GetDataService : IGetDataService
    {
        private readonly ILogger _logger;
        public GetDataService(ILogger logger)
        {
            _logger = logger;
        }
        public async Task GetDataAsync()
        {
            try
            {
                var token = GetAccessToken();
                using var httpClient = new HttpClient();
                httpClient.DefaultRequestHeaders.Add("Authorization", $"Bearer {token}");
                var response = await httpClient.GetAsync("httpFunctionApiUrl");
                if (response.IsSuccessStatusCode)
                {
                    var content = await response.Content.ReadAsStringAsync();
                    _logger.LogInformation($"Function response: {content}");
                }
                else
                {
                    _logger.LogError($"Error calling the function. Status code: {response.StatusCode}");
                }
            }
            catch (Exception ex)
            {
                _logger.LogError($"Error: {ex.Message}");
            }
            return "";
        }
        private string GetAccessToken()
        {
            var credential = new DefaultAzureCredential();
            var resource = "api:///.default";
            var token = credential.GetToken(new TokenRequestContext(new[] { resource }));
            return token.Token;
        }
    }
}
```
**清单 9-3 `GetDataService` 类代码**

要进行测试，我们需要将两个函数都部署到各自的资源中。然后转到监视器，使用测试和运行函数功能，确保集成正常运行。在日志中，您应该会看到函数的输出，表明集成成功。

## 使用托管标识进行存储

通过为 Azure 函数启用托管标识，您可以授予其直接访问和管理存储资源的权限，从而无需管理存储密钥或连接字符串。在本章中，我们将举例说明如何在 Azure 函数中使用它来访问存储资源。

存储帐户可以使用多种角色；对我们来说，最重要的角色如下：

*   **存储 Blob 数据参与者** – 允许对存储容器和 Blob 进行读取、写入和删除访问
*   **存储 Blob 数据所有者** – 允许完全控制存储容器和 Blob，包括分配角色
*   **存储 Blob 数据读取者** – 允许对存储容器和 Blob 进行只读访问
*   **存储队列数据参与者** – 允许对存储队列进行读取、添加和更新访问
*   **存储队列数据消息处理器** – 允许对存储队列进行读取、添加、更新和删除访问
*   **存储队列数据消息发送者** – 允许对存储队列进行读取、添加和发送访问
*   **存储队列数据读取者** – 允许对存储队列进行读取访问
*   **存储表数据参与者** – 允许对存储表进行读取、写入和删除访问
*   **存储表数据读取者** – 允许对存储表进行读取访问

要为应用程序分配角色，我们必须先在设置中启用标识。然后，您可以根据应用程序所需的访问级别分配相应的角色。转到资源，找到并进入访问控制 (IAM)，点击“添加角色分配”，选择角色，然后选择应用程序。

要进行身份验证，请使用清单 9-6 中的代码。在提供的代码片段中，`Azure.Identity` 是一个命名空间，包含用于管理跨 Azure 服务身份验证的类。`DefaultAzureCredential` 类属于此命名空间，用于简化与 Azure 服务交互时的身份验证过程。它通过按特定顺序尝试多种身份验证方法，提供无缝的身份验证体验，适用于从本地开发到在 Azure 中部署的各种开发环境。

该代码定义了一个接口 `IStorageService`，其中概述了访问不同 Azure 存储服务（Blob、表和队列）的三种方法。`StorageService` 类实现了此接口，提供了获取这些服务客户端的具体方法。通过使用 `DefaultAzureCredential`，代码会根据环境自动选择最佳的身份验证方法。所有创建的客户端将根据应用程序在资源中分配的角色拥有不同的权限。

```csharp
using Azure.Data.Tables;
using Azure.Identity;
using Azure.Storage.Blobs;
using Azure.Storage.Queues;
namespace AzureAdventure8_Storage
{
    public interface IStorageService
    {
        BlobContainerClient GetBlobContainerClient();
        TableClient GetCloudTableClient();
        QueueClient GetQueueClient();
    }
    public class StorageService : IStorageService
    {
        public BlobContainerClient GetBlobContainerClient()
        {
            var blobServiceClient = new BlobServiceClient(new Uri("https://storageName.blob.core.windows.net"),
                new DefaultAzureCredential());
            return blobServiceClient.GetBlobContainerClient("container");
        }
        public QueueClient GetQueueClient()
        {
            return new QueueClient(new Uri("https://storageAccountName.queue.core.windows.net/queueName"), new DefaultAzureCredential());
        }
        public TableClient GetCloudTableClient()
        {
            return new TableClient(new Uri("https://accountName.table.core.windows.net/"), "tableName", new DefaultAzureCredential());
        }
    }
}
```
**清单 9-6 使用托管标识创建客户端**

为了在触发器中使用托管标识，您需要按照以下模式设置变量：

*   `AdventureConnection_blobServiceUri` – 例如，`https://adventurestorage.blob.core.windows.net`

*   `AdventureConnection_queueServiceUri` – 例如，`https://adventurestorage.queue.core.windows.net`

然后，在函数队列触发器属性中，为连接字符串设置名称。这将是一个前缀，其值与变量名相同，如清单 9-7 所示。

```csharp
public void Run([QueueTrigger("incoming-reports", Connection = "AzureAdventure")] string message)
```
清单 9-7：带连接的队列触发器

## 使用托管标识的服务总线

托管标识也可以与具有以下角色的服务总线一起使用：

*   `Service Bus Data Owner` – 允许对主题、队列和消息进行完全访问
*   `Service Bus Data Sender` – 允许向队列和主题发送消息
*   `Service Bus Data Receiver` – 允许从队列和主题接收消息

清单 9-8 包含了 `GetClient` 方法，该方法返回用于与 Azure 服务总线交互的 `ServiceBusClient` 对象实例。它使用 `DefaultAzureCredential` 来对客户端进行身份验证。

```csharp
using Azure.Identity;
using Azure.Messaging.ServiceBus;

namespace AzureAdventure8_ServiceBus
{
    public interface IServiceBusService
    {
        ServiceBusClient GetClient();
    }

    public class ServiceBusService : IServiceBusService
    {
        public ServiceBusClient GetClient()
        {
            return new ServiceBusClient("busname.servicebus.windows.net", new DefaultAzureCredential());
        }
    }
}
```
清单 9-8：`ServiceBusService` 类

## 使用托管标识的 Key Vault

默认情况下，我们无法使用连接字符串或机密连接到 Key Vault。我们需要使用 Azure 托管标识来连接到 Key Vault。与之前的示例一样，我们使用 `DefaultAzureCredential` 类来轻松地对客户端进行身份验证。使用默认凭据的代码如清单 9-9 所示。要改用 RBAC，请转到“访问配置”设置，然后选择“Azure 基于角色的访问控制”，并单击“保存”按钮。

清单 9-10 展示了我们如何在配置设置中添加对 Key Vault 的引用，以安全地存储敏感信息，例如连接字符串或 API 机密。这有助于确保只有授权用户才能访问这些敏感信息，因为他们无法看到值本身。然后，在应用程序中，我们不必使用 `SecretClient` 类。相反，我们可以使用 `IConfiguration` 接口并从环境中读取变量。我们必须记住始终为应用程序添加角色。

```
@Microsoft.KeyVault(SecretUri=https://adventurevault.vault.azure.net/secrets/mysecret/)
```
清单 9-10：Azure 函数配置中的 Key Vault 变量引用

```csharp
using Azure.Identity;
using Azure.Security.KeyVault.Secrets;

namespace AzureAdventure8_KeyVault
{
    public interface IKeyVaultService
    {
        SecretClient GetSecretClient();
    }

    public class KeyVaultService : IKeyVaultService
    {
        public SecretClient GetSecretClient()
        {
            return new SecretClient(new Uri("https://adventurevault.vault.azure.net/"), new DefaultAzureCredential());
        }
    }
}
```
清单 9-9：`KeyVaultService`

以下是在 Key Vault 中使用并分配给其他应用程序或用户的有用角色：

*   Key Vault Administrator – 允许访问和管理机密、密钥和证书
*   Key Vault Reader – 授予对机密、密钥和证书的只读权限
*   Key Vault Certificates Officer – 允许管理证书
*   Key Vault Certificate User – 仅授予使用证书的权限
*   Key Vault Secrets Officer – 允许管理机密
*   Key Vault Secrets User – 仅授予使用机密的权限

## 总结

在本章中，我们介绍了如何使用托管标识的示例，以便在不使用机密或连接字符串的情况下获得更安全的资源。这些示例展示了利用托管标识来增强应用程序内安全措施的重要性。我们还讨论了常用的角色，我们可以使用这些角色为应用程序内的资源或用户授予不同级别的访问权限。