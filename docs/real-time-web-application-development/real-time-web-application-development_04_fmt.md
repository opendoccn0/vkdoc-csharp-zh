# 4. Azure 存储概述

数据无疑是软件产品或平台生成的最重要的输出。随着当前一代人迅速适应基于众多设备和技术的全新应用开发模式，生成海量数据已成为可能。软件专业人员处理千兆字节信息的时代已经一去不复返。当今的应用模式，如物联网（IoT）和事件中心，已经创造了从太字节到拍字节不等的大型数据集的新渠道。

不同组织和专业人员之间新的协作工作流程、客户需求的变化以及现代环境条件，都增加了对快速数据分析和即时行动的需求。尽管迅速行动是首要目标，但随着公司在全球市场竞争，决策正变得越来越复杂。新的云基础设施，连同商业智能（BI）工具，帮助企业处理大量数据并生成有助于关键任务决策的复杂报告。

一个智能的应用设计应包含具备以下重要特性的弹性存储：

*   可扩展性、持久性和冗余性
*   高可用性和灾难恢复
*   易于管理和维护
*   支持多种数据格式和异构应用模型
*   具有受控访问的安全性
*   针对大数据解决方案的成本优化环境
*   无缝集成和迁移选项

大多数新的数据库和存储系统都提供了这些特性。与本地存储选项相比，新的云计算平台以极低的成本提供了更多特性和可靠的存储选项。Microsoft Azure 云平台为数据存储提供了众多产品，包括数据库、分布式文件系统、二进制数据、队列、大数据平台和扩展，以及 NoSQL 数据库。

本章介绍 Azure 表存储的基本概念，并实现简单的 CRUD（创建、读取、更新和删除）操作。我们将创建一个工作单元模式，其中包含 Azure 表存储的通用存储库实现，这将为汽车服务中心应用程序提供一个可重用且松散耦合的数据访问层。

## Azure 存储简介

Azure 存储是 Microsoft 提供的一种存储即服务产品，适用于需要为其数据提供可扩展、持久且高可用性存储的现代应用程序。开发人员可以使用 Azure 存储来构建面向云、移动、服务器和桌面选项的大规模应用程序。使用 Azure 存储，我们可以存储和处理从太字节到拍字节的数据，以支持科学、金融分析和媒体应用程序所需的大数据场景。同时，Azure 存储因其经济实惠的定价模式吸引了全球许多小型企业应用程序，在这种模式下，我们只需为存储的数据以及对其执行的事务付费。

Azure 存储可以大规模扩展，以支持大量数据上的高容量事务。它使用自动分区系统，通过分配适当的资源来服务请求，从而自动实现数据的负载均衡。

Azure 存储支持多种操作系统和多种编程语言进行开发。Azure 存储还通过简单的 REST API 公开数据资源，这些 API 可供任何能够通过 HTTP/HTTPS 发送和接收数据的客户端使用。如图 4-1 所示，Azure 存储支持多种类型的存储。

![A448765_1_En_4_Fig1_HTML.jpg](img/A448765_1_En_4_Fig1_HTML.jpg)

图 4-1. Azure 存储提供的存储服务

Blob 存储用于存储非结构化对象数据。Blob 可以是任何类型——例如，文档或媒体文件等二进制数据。表存储用于存储结构化数据集。表存储是一种 NoSQL 键/属性数据存储，允许快速开发和快速访问大量数据。队列存储为工作流处理提供可靠的消息传递，并支持云服务组件之间的通信。文件存储是一种服务，通过使用标准服务器消息块（SMB）协议，为云中的文件提供共享存储。在 Azure 虚拟机或云服务中运行的应用程序，或来自本地客户端的应用程序，可以挂载云中的文件共享并开始使用它。通常依赖文件共享的旧版应用程序现在可以轻松、快速地迁移到 Azure，而无需任何返工。

Azure 存储服务提供两种类型的性能层：

*   用于存储表、队列、文件、Blob 和 Azure 虚拟机磁盘的标准存储性能层
*   用于存储 Azure 虚拟机磁盘的高级存储性能层

与标准存储相比，Azure 高级存储的主要优势在于，它为在 Azure 虚拟机上运行的 I/O 密集型操作提供高性能、低延迟的磁盘支持。使用 Azure 高级存储，您可以将多个持久数据磁盘（SSD 磁盘）附加到虚拟机，并对其进行配置以提供最大的 I/O 和性能。

> **注意**
> 我们使用 Microsoft Azure 表作为汽车服务中心应用程序的持久化介质。我们也可以使用 Azure SQL 数据库作为后端，但我选择使用 Azure 存储来演示一种不同的设计技术，而不是常规的传统 SQL Server 和 Entity Framework 组合。

默认情况下，只有存储账户所有者才能访问存储账户服务。此外，存储账户还提供两个私有访问密钥，用于连接应用程序的身份验证。之所以提供主密钥和辅助密钥两个密钥，是为了防止存储服务停机，尤其是在我们重新生成密钥时（可以在重新生成主密钥期间使用辅助密钥）。为了允许其他用户进行受控访问，会使用共享访问签名（SAS）。SAS 密钥有两种类型：一种在服务级别（用于访问特定的存储服务，如 Blob 或队列），另一种在账户级别（用于访问多个存储服务）。账户级别的 SAS 可以委托访问权限给服务级别的 SAS，并附带访问修饰符，例如读取、写入和删除操作。

Azure 存储提供四种复制选项来支持高可用性：

*   本地冗余存储：数据在同一区域内的同一数据中心复制三份副本。
*   零冗余存储：数据在单个区域内或跨两个区域的二到三个数据中心之间复制三次。
*   异地冗余存储：数据在主区域和辅助区域之间复制六份副本。发生故障时，所有请求将故障转移到辅助区域。
*   读取访问异地冗余存储：这与异地冗余存储完全相同，但它同时提供对主存储和辅助存储的读取访问。

Azure 存储服务每年都在持续升级，以支持在数据大小、通过 API 查询数据、跨不同区域的可用性、安全性、迁移和批量复制等方面的增强功能。

Azure 通过分区逻辑实现存储服务的可伸缩性。当分区的大小和负载变化到较高值时，该分区将被移动到其他能够提供高吞吐量的机器上。

Azure 表存储将数据作为实体集合保存。实体类似于行。一个实体包含行键、分区键和一组属性；每个属性都有类型和值。Azure 表存储没有固定的架构要求。因此，同一表中的两个实体可能具有不同的属性集。一个表可以包含任意数量的实体。

`PartitionKey` 和 `RowKey` 是系统属性，会自动包含在表中的每个实体中，并且它们在分区中起着至关重要的作用。Azure 存储会为具有相同分区键值的连续范围内的所有实体创建一个分区。分区键是给定表内分区的唯一标识符，由 `PartitionKey` 属性指定。分区键构成实体主键的第一部分。主键的第二部分是 `RowKey`。`RowKey` 是给定分区内实体的唯一标识符。`PartitionKey` 和 `RowKey` 共同唯一标识表中的每个实体。

在每个插入、更新和删除操作中，都应包含 `RowKey` 和 `PartitionKey` 属性。这些属性属于 `string` 类型，最大允许大小为 1KB。

还有一个重要的属性 `Timestamp`，Azure 存储内部使用它来维护乐观并发。此属性保存实体的最后修改时间。此属性不应在插入或更新操作中设置（即使设置了，该值也会被忽略）。

## Azure SDK 和存储模拟器入门

要使用 Azure 存储服务进行应用程序开发，我们需要满足以下先决条件：

> **注意**
> 如第 1 章所述，创建一个 Microsoft Azure 订阅：( [`https://azure.microsoft.com/`](https://azure.microsoft.com/) )。

*   Azure 开发先决条件
*   Azure 存储模拟器

> **注意**
> 如第 1 章所示，我们在 VS 2017 安装过程中安装了 Azure SDK 和开发工具。

Azure 存储模拟器在开发人员的本地计算机上运行，并提供一个本地环境，用于模拟 Azure Blob、队列和表服务以进行开发。在开发过程中，当我们不想针对实际的 Azure 存储服务测试与存储相关的代码时，存储模拟器非常有用。

要启动存储模拟器，请执行以下命令，如图 4-2 所示：

![A448765_1_En_4_Fig2_HTML.jpg](img/A448765_1_En_4_Fig2_HTML.jpg)

图 4-2. Azure 存储模拟器

```
cd C:\Program Files (x86)\Microsoft SDKs\Azure\Storage Emulator
AzureStorageEmulator.exe start
```

为了测试与存储模拟器的连接，我们将创建一个简单的 .NET Core 控制台应用程序，如图 4-3 所示。然后，我们将创建一个包含示例数据的测试表。

![A448765_1_En_4_Fig3_HTML.jpg](img/A448765_1_En_4_Fig3_HTML.jpg)

图 4-3. .NET Core 控制台应用程序

在 VS 2017 中创建解决方案后，右键单击项目并选择“管理 NuGet 包”选项。搜索 `WindowsAzure.Storage` NuGet 包并安装它，如图 4-4 所示。

![A448765_1_En_4_Fig4_HTML.jpg](img/A448765_1_En_4_Fig4_HTML.jpg)

图 4-4.

安装 `WindowsAzure.Storage` NuGet 包。

创建一个表实体的基类型，该类型将包含所有实体共享的公共属性，例如 `CreatedDate`、`UpdatedDate`、`CreatedBy`、`UpdatedBy` 和 `IsDeleted`（参见清单 4-1）。这些属性对于跟踪插入或修改实体的用户帐户非常有用。`IsDeleted` 属性用于软删除实体。

```csharp
public class BaseEntity : TableEntity
{
    public bool IsDeleted { get; set; }
    public DateTime CreatedDate { get; set; }
    public DateTime UpdatedDate { get; set; }
    public string CreatedBy { get; set; }
    public string UpdatedBy { get; set; }
}
```

清单 4-1. 包含公共属性的基实体

通过继承 `BaseEntity` 创建一个 `Book` 实体，如清单 4-2 所示。我们将使用此实体对存储模拟器执行示例数据操作。

```csharp
public class Book : BaseEntity
{
    public Book()
    {
    }
    public Book(int bookid, string publisher)
    {
        this.RowKey = bookid.ToString();
        this.PartitionKey = publisher;
    }
    public int BookId { get; set; }
    public string BookName { get; set; }
    public string Author { get; set; }
    public string Publisher { get; set; }
}
```

清单 4-2. `Book` 实体

打开 `Program.cs` 文件并添加清单 4-3 中所示的命名空间，以支持存储操作 API。

```csharp
// Azure Storage Namespaces
using Microsoft.WindowsAzure.Storage;
using Microsoft.WindowsAzure.Storage.Table;
```

清单 4-3. Azure 存储命名空间

接下来，我们更新 `Main` 方法以支持表存储操作，如清单 4-4 所示。

```csharp
class Program
{
    static void Main()
    {
        // Azure 存储账户和表服务实例
        CloudStorageAccount storageAccount;
        CloudTableClient tableClient;
        // 连接到存储账户
        storageAccount = CloudStorageAccount.Parse("UseDevelopmentStorage=true");
        // 创建表 'Book'（如果不存在）
        tableClient = storageAccount.CreateCloudTableClient();
        CloudTable table = tableClient.GetTableReference("Book");
        table.CreateIfNotExistsAsync();
        // 创建一个 Book 实例
        Book book = new Book() { Author = "Rami", BookName = "ASP.NET Core With Azure", Publisher = "APress" };
        book.BookId = 1;
        book.RowKey = book.BookId.ToString();
        book.PartitionKey = book.Publisher;
        book.CreatedDate = DateTime.UtcNow;
        book.UpdatedDate = DateTime.UtcNow;
        // 插入并执行操作
        TableOperation insertOperation = TableOperation.Insert(book);
        table.ExecuteAsync(insertOperation);
        Console.ReadLine();
    }
}
```

代码清单 4-4. .NET Core 控制台应用程序的 `Main` 方法

我们首先创建 Azure 存储账户和表服务的实例。使用 `CloudStorageAccount` 实例，我们可以基于连接字符串连接到 Azure 存储账户。在此示例中，我们连接到本地存储模拟器。

> **注意**
> `UseDevelopmentStorage=true` 是用于在存储模拟器上执行存储操作的连接字符串。

我们创建了一个 `Book` 实例，并通过 `ExecuteAsync` 方法将其保存到表存储中。

> **注意**
> `CreateIfNotExistsAsync` 和 `ExecuteAsync` 会触发异步操作。调用方法应为返回类型为 `Task` 的异步方法。应使用 `Await` 来暂停调用方法的执行，直到等待的任务完成。

运行该程序，它应成功执行。

要浏览 Azure 存储的内容，请在 VS 2017 中打开 Cloud Explorer 视图，如图 4-5 所示。

![A448765_1_En_4_Fig5_HTML.jpg](img/A448765_1_En_4_Fig5_HTML.jpg)

图 4-5. Visual Studio Cloud Explorer 选项

您可以在 Cloud Explorer 视图中看到插入的 `Book` 实体，如图 4-6 所示。

![A448765_1_En_4_Fig6_HTML.jpg](img/A448765_1_En_4_Fig6_HTML.jpg)

图 4-6. Cloud Explorer 显示本地存储中的 `Book` 实体

> **注意**
> Visual Studio 的 Cloud Explorer 既可以连接 Azure 存储账户，也可以连接本地模拟器。它可以显示表、Blob 和队列。

## Azure 表存储工作单元模式

原子性、一致性、隔离性和持久性（ACID）属性被认为是任何存储平台的基本前提。这些属性确保存储始终处于稳定状态，从而提供可靠的应用程序设计模型。遵循 ACID 属性的存储操作序列可以标记为单个逻辑操作，称为事务。

不同的数据库（如 SQL Server 和 Oracle）采用不同的方法来为数据操作提供事务支持。Azure 存储默认情况下为实体组提供事务支持，并具有以下关键要求：

1.  所有实体必须具有相同的 `PartitionKey` 值。
2.  一个实体在事务中只能出现一次，并且只能对其执行一个操作。
3.  事务最多可包含 100 个实体，其总负载大小不得超过 4MB。

Azure 存储不支持跨多个表的事务。为了实现对跨多个 Azure 存储表的事务支持，我们需要编写自己的自定义代码。我们将使用工作单元设计模式以及通用仓储模式，为 Azure 表存储服务构建一个简单的事务系统。

> **注意**
> 工作单元模式用于将一个或多个操作（通常是数据库操作）分组到单个事务或工作单元中，以便所有操作要么全部成功，要么全部失败。

一个普通的仓储类为给定的表实体提供扩展方法（通常用于 CRUD 操作），而通用仓储可用于对所有实体执行相同的操作。这有助于实现可重用代码。

我们首先使用泛型创建一个 `IRepository` 接口。该接口定义了从 Azure 表存储插入、更新、删除和读取数据的基本操作，如代码清单 4-5 所示。

```csharp
using Microsoft.WindowsAzure.Storage.Table;
using System;
using System.Collections.Generic;
using System.Text;
using System.Threading.Tasks;
namespace ASC.DataAccess.Interfaces
{
    public interface IRepository<T> where T : TableEntity
    {
        Task AddAsync(T entity);
        Task UpdateAsync(T entity);
        Task DeleteAsync(T entity);
        Task<T> FindAsync(string partitionKey, string rowKey);
        Task<IEnumerable<T>> FindAllByPartitionKeyAsync(string partitionkey);
        Task<IEnumerable<T>> FindAllAsync();
        Task CreateTableAsync();
    }
}
```

代码清单 4-5. `IRepository` 接口

将 `IRepository<T>` 实现到 `Repository<T>` 中，如代码清单 4-6 所示。在 `Repository<T>` 类的构造函数中，我们创建 `CloudStorageAccount` 和 `CloudTableClient` 的实例。我们还将获取 `CloudTable` 的引用，并将其保存在一个私有变量中。

> **注意**

`Repository<T>` 的构造函数将接受 `IUnitOfWork` 实例作为参数。这是为了跟踪使用该仓储执行的所有存储操作，以便在发生异常时用于回滚整个事务。创建 Azure 存储实例所需的 `ConnectionString` 通过 `UnitOfWork` 实例传递。

关于 `IUnitOfWork` 的更多细节将在本章后面讨论。

```csharp
using ASC.DataAccess.Interfaces;
using ASC.Models.BaseTypes;
using ASC.Utilities;
using Microsoft.WindowsAzure.Storage;
using Microsoft.WindowsAzure.Storage.Table;
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using System.Reflection;
namespace ASC.DataAccess
{
public class Repository : IRepository where T : TableEntity, new()
{
private readonly CloudStorageAccount storageAccount;
private readonly CloudTableClient tableClient;
private readonly CloudTable storageTable;
public IUnitOfWork Scope { get; set; }
public Repository(IUnitOfWork scope)
{
storageAccount = CloudStorageAccount.Parse(scope.ConnectionString);
tableClient = storageAccount.CreateCloudTableClient();
CloudTable table = tableClient.GetTableReference(typeof(T).Name);
this.storageTable = table;
this.Scope = scope;
}
}
}
```

代码清单 4-6. `Repository` 类

默认情况下，Azure 表存储操作不支持事务。如果在一次事务中对多个实体执行插入/更新/删除操作时发生异常，我们必须回滚整个事务，以免 Azure 表存储中残留部分实体。对于汽车服务中心应用程序，我们将创建自定义回滚逻辑，如代码清单 4-7 所示。

我们将为每个插入、更新和删除操作创建一个反向操作，并将该反向操作存储在队列中。在遇到瞬时异常的情况下，我们必须执行队列中的所有反向操作，以便回滚已提交的实体。

`CreateRollbackAction` 方法负责实际创建回滚操作——通常，对于插入操作，回滚操作为删除；对于删除操作，将 `IsDeleted` 标志设置为 false；对于更新操作，则用原始实体替换已更新的实体。

```csharp
private async Task CreateRollbackAction(TableOperation operation)
{
if (operation.OperationType == TableOperationType.Retrieve) return null;
var tableEntity = operation.Entity;
var cloudTable = storageTable;
switch (operation.OperationType)
{
case TableOperationType.Insert:
return async () => await UndoInsertOperationAsync(cloudTable, tableEntity);
case TableOperationType.Delete:
return async () => await UndoDeleteOperation(cloudTable, tableEntity);
case TableOperationType.Replace:
var retrieveResult = await cloudTable.ExecuteAsync(TableOperation.Retrieve(tableEntity.PartitionKey, tableEntity.RowKey));
return async () => await UndoReplaceOperation(cloudTable, retrieveResult.Result as DynamicTableEntity, tableEntity);
default:
throw new InvalidOperationException("无法识别该存储操作。");
}
}
private async Task UndoInsertOperationAsync(CloudTable table, ITableEntity entity)
{
var deleteOperation = TableOperation.Delete(entity);
await table.ExecuteAsync(deleteOperation);
}
private async Task UndoDeleteOperation(CloudTable table, ITableEntity entity)
{
var entityToRestore = entity as BaseEntity;
entityToRestore.IsDeleted = false;
var insertOperation = TableOperation.Replace(entity);
await table.ExecuteAsync(insertOperation);
}
private async Task UndoReplaceOperation(CloudTable table, ITableEntity originalEntity, ITableEntity newEntity)
{
if (originalEntity != null)
{
if (!String.IsNullOrEmpty(newEntity.ETag)) originalEntity.ETag = newEntity.ETag;
var replaceOperation = TableOperation.Replace(originalEntity);
await table.ExecuteAsync(replaceOperation);
}
}
```

代码清单 4-7. 扩展的 `Repository` 类

如代码清单 4-8 所示，我们将实现 `AddAsync`、`UpdateAsync`、`DeleteAsync`、`FindAsync`、`FindAllAsync` 和 `FindAllByPartitionKeyAsync` 方法来创建相应的 `TableOperation` 实例。`FindAsync` 和 `FindAllAsync` 分别返回存储分区中的特定实体和所有实体。事务的范围仅限于插入、更新和删除操作。因此，`AddAsync`、`UpdateAsync` 和 `DeleteAsync` 方法使用一个通用的 `ExecuteAsync` 方法，该方法将执行插入、更新和删除操作，并创建一个回滚操作，该操作将存储在 `IUnitOfWork` 实例的队列中。我们将实现 `CreateTableAsync` 方法，以便在 Azure 存储中不存在该表时创建它。

```
public async Task AddAsync(T entity)
{
    var entityToInsert = entity as BaseEntity;
    entityToInsert.CreatedDate = DateTime.UtcNow;
    entityToInsert.UpdatedDate = DateTime.UtcNow;
    TableOperation insertOperation = TableOperation.Insert(entity);
    var result = await ExecuteAsync(insertOperation);
    return result.Result as T;
}

public async Task UpdateAsync(T entity)
{
    var entityToUpdate = entity as BaseEntity;
    entityToUpdate.UpdatedDate = DateTime.UtcNow;
    TableOperation updateOperation = TableOperation.Replace(entity);
    var result = await ExecuteAsync(updateOperation);
    return result.Result as T;
}

public async Task DeleteAsync(T entity)
{
    var entityToDelete = entity as BaseEntity;
    entityToDelete.UpdatedDate = DateTime.UtcNow;
    entityToDelete.IsDeleted = true;
    TableOperation deleteOperation = TableOperation.Replace(entityToDelete);
    await ExecuteAsync(deleteOperation);
}

public async Task FindAsync(string partitionKey, string rowKey)
{
    TableOperation retrieveOperation = TableOperation.Retrieve(partitionKey, rowKey);
    var result = await storageTable.ExecuteAsync(retrieveOperation);
    return result.Result as T;
}

public async Task> FindAllByPartitionKeyAsync(string partitionkey)
{
    TableQuery query = new TableQuery().Where(TableQuery.GenerateFilterCondition("PartitionKey", QueryComparisons.Equal, partitionkey));
    TableContinuationToken tableContinuationToken = null;
    var result = await storageTable.ExecuteQuerySegmentedAsync(query, tableContinuationToken);
    return result.Results as IEnumerable;
}

public async Task> FindAllAsync()
{
    TableQuery query = new TableQuery();
    TableContinuationToken tableContinuationToken = null;
    var result = await storageTable.ExecuteQuerySegmentedAsync(query, tableContinuationToken);
    return result.Results as IEnumerable;
}

public async Task CreateTableAsync()
{
    CloudTable table = tableClient.GetTableReference(typeof(T).Name);
    await table.CreateIfNotExistsAsync();
}

private async Task ExecuteAsync(TableOperation operation)
{
    var rollbackAction = CreateRollbackAction(operation);
    var result = await storageTable.ExecuteAsync(operation);
    Scope.RollbackActions.Enqueue(rollbackAction);
    return result;
}
```

代码清单 4-8. 扩展的 `Repository` 类

`BaseEntity` 的属性在 repository 中设置，这样应用程序代码中就不会有任何冗余。在汽车服务中心应用程序中，`CreatedBy` 和 `UpdatedBy` 属性将从登录用户的身份中设置。

**注意**

在汽车服务中心应用程序中，我们将通过 `IOptions<ApplicationSettings>` 从配置文件中传递连接字符串。

现在，我们将创建如代码清单 4-9 所示的 `IUnitOfWork` 接口，它将是所有存储交互的主要接口。`IUnitOfWork` 将容纳所有 repository 的实例，并在发生异常时处理回滚操作。`IUnitOfWork` 持有 Azure 表存储的 `ConnectionString`。`IUnitOfWork` 继承自 `IDisposable`。

```
using Microsoft.WindowsAzure.Storage.Table;
using System;
using System.Collections.Generic;
using System.Text;
using System.Threading.Tasks;

namespace ASC.DataAccess.Interfaces
{
    public interface IUnitOfWork : IDisposable
    {
        Queue> RollbackActions { get; set; }
        string ConnectionString { get; set; }
        IRepository Repository() where T : TableEntity;
        void CommitTransaction();
    }
}
```

代码清单 4-9. `IUnitOfWork` 接口

`IUnitOfWork` 接口由 `UnitOfWork` 类实现，如代码清单 4-10 所示。`UnitOfWork` 同时实现了 `IUnitOfWork` 接口和 `IDisposable`（因为 `IUnitOfWork` 继承自 `IDisposable`）。实现 `IDisposable` 有助于 `UnitOfWork` 在发生异常时触发 `Dispose` 方法。`UnitOfWork` 实现的构造函数将 `ConnectionString` 作为参数，该参数被初始化为 `UnitOfWork` 的 `ConnectionString` 属性；随后，此 `ConnectionString` 会在 `Repository<>` 中用于连接 Azure 表存储。

在释放 `UnitOfWork`（`Dispose` 方法）期间，我们会检查 `UnitOfWork` 事务是否已完成（基于 `complete` 标志，该标志在 `CommitTransaction` 方法中设置）。如果事务已完成，则不执行任何操作，并且回滚操作队列（该队列将由存储库填充回滚操作）将被清空。如果事务未完成，则将执行队列中的所有回滚操作。释放方法完成后，我们将 `complete` 标志重置为 `false`，以便 `UnitOfWork` 可以在同一作用域内多次使用。

应调用 `CommitTransaction` 方法将事务提交到 Azure 表存储。否则，整个事务将被回滚。

`UnitOfWork` 还将通过 `Repository<T>` 实现持有不同的存储库。首先，它会检查请求的存储库是否在存储库池（`Dictionary<string, object>`）中可用。如果可用，则返回该存储库。如果存储库不存在，则创建该存储库的新实例，将其放入池中，并返回给请求方。

# UnitOfWork 类与 CRUD 操作

## UnitOfWork 类

```csharp
using ASC.DataAccess.Interfaces;
using Microsoft.WindowsAzure.Storage.Table;
using System;
using System.Collections.Generic;
using System.Text;
using System.Threading.Tasks;
namespace ASC.DataAccess
{
public class UnitOfWork : IUnitOfWork
{
private bool disposed;
private bool complete;
private Dictionary _repositories;
public Queue> RollbackActions { get; set; }
public string ConnectionString { get; set; }
public UnitOfWork(string connectionString)
{
ConnectionString = connectionString;
RollbackActions = new Queue>();
}
public void CommitTransaction()
{
complete = true;
}
∼UnitOfWork()
{
Dispose(false);
}
private void Dispose(bool disposing)
{
if (disposing)
{
try
{
if (!complete) RollbackTransaction();
}
finally
{
RollbackActions.Clear();
}
}
complete = false;
}
public void Dispose()
{
Dispose(true);
GC.SuppressFinalize(this);
}
private void RollbackTransaction()
{
while (RollbackActions.Count > 0)
{
var undoAction = RollbackActions.Dequeue();
undoAction.Result();
}
}
public IRepository Repository() where T : TableEntity
{
if (_repositories == null)
_repositories = new Dictionary();
var type = typeof(T).Name;
if (_repositories.ContainsKey(type)) return (IRepository)_repositories[type];
var repositoryType = typeof(Repository);
var repositoryInstance =
Activator.CreateInstance(repositoryType
.MakeGenericType(typeof(T)), this);
_repositories.Add(type, repositoryInstance);
return (IRepository)_repositories[type];
}
}
}
```

代码清单 4-10. `UnitOfWork` 类

注意

到目前为止演示的泛型存储库和工作单元模式的实现只是众多可能实现中的一种。不同的项目可能需要不同的定制方法。创建事务作用域的概念源自 Valery Mizonov [5]。

为简单起见，我们仅为表存储上的插入、更新和删除操作创建了回滚操作。其他表存储操作（例如 `InsertOrReplace`、`InsertOrMerge` 和 `Merge`）也被广泛使用，但超出了本书的范围。

## 示例 CRUD 操作

在本节中，我们将更新之前创建的控制台应用程序，以使用代码清单 4-11 到 4-13 中的代码测试 `UnitOfWork` 实现。首先，我们创建一个新实体，如代码清单 4-11 所示。

![A448765_1_En_4_Fig7_HTML.jpg](img/A448765_1_En_4_Fig7_HTML.jpg)

图 4-7. 在本地存储中插入的 `Book` 实体

```csharp
using (var _unitOfWork = new UnitOfWork("UseDevelopmentStorage=true;"))
{
var bookRepository = _unitOfWork.Repository();
await bookRepository.CreateTableAsync();
Book book = new Book() { Author = "Rami", BookName = "ASP.NET Core With Azure", Publisher = "APress" };
book.BookId = 1;
book.RowKey = book.BookId.ToString();
book.PartitionKey = book.Publisher;
var data = await bookRepository.AddAsync(book);
Console.WriteLine(data);
_unitOfWork.CommitTransaction();
}
```

代码清单 4-11. 创建新实体

注意

`Repository.CreateTableAsync()` 的使用将在后续章节中自动化，因此无需显式调用此方法来创建表。

要更新实体，我们首先查找该实体，然后更新它，如代码清单 4-12 所示。

![A448765_1_En_4_Fig8_HTML.jpg](img/A448765_1_En_4_Fig8_HTML.jpg)

图 4-8. 在本地存储中更新的 `Book` 实体

```csharp
using (var _unitOfWork = new UnitOfWork("UseDevelopmentStorage=true;"))
{
var bookRepository = _unitOfWork.Repository();
await bookRepository.CreateTableAsync();
var data = await bookRepository.FindAsync("APress", "1");
Console.WriteLine(data);
data.Author = "Rami Vemula";
var updatedData = await bookRepository.UpdateAsync(data);
Console.WriteLine(updatedData);
_unitOfWork.CommitTransaction();
}
```

代码清单 4-12. 查找实体并更新

要删除实体，我们必须使用代码清单 4-13 中的代码。我们抛出一个示例来测试 `IUnitOfWork` 的回滚操作。由于在提交 `IUnitOfWork` 之前发生异常，整个删除事务将被回滚，实体将被保留。

![A448765_1_En_4_Fig9_HTML.jpg](img/A448765_1_En_4_Fig9_HTML.jpg)

图 4-9. 删除实体并回滚事务

```csharp
using (var _unitOfWork = new UnitOfWork("UseDevelopmentStorage=true;"))
{
var bookRepository = _unitOfWork.Repository();
await bookRepository.CreateTableAsync();
var data = await bookRepository.FindAsync("APress", "1");
Console.WriteLine(data);
await bookRepository.DeleteAsync(data);
Console.WriteLine("Deleted");
// 抛出异常以测试回滚操作
// throw new Exception();
_unitOfWork.CommitTransaction();
}
```

代码清单 4-13. 删除实体并支持事务回滚

注意

要测试回滚操作，请取消注释抛出异常的代码。它将撤销删除操作。

## 通过快照审计数据

应用程序数据的设计应包含对关键实体整个生命周期的无缝控制。在任何给定时间点，系统都应能够识别并分析特定实体自生成以来发生的所有变更。这种审计机制有助于强化可靠的数据访问，通过识别数据盗窃和不一致访问来确保数据通道安全，并追踪重要业务数据的变更。在本节中，我们将为上一节创建的 `UnitOfWork` 实现一个健壮的审计机制。

我们将创建 `IAuditTracker` 接口来标识需要被审计的实体。所有参与审计的实体都应实现此接口。`IAuditTracker` 如代码清单 4-14 所示。

```csharp
public interface IAuditTracker
{
}
```

代码清单 4-14. `IAuditTracker` 接口

现在修改`Book`实体以实现上述接口，如代码清单 4-15 所示。

```csharp
public class Book : BaseEntity, IAuditTracker
{
    public Book()
    {
    }

    public Book(int bookid, string publisher)
    {
        this.RowKey = bookid.ToString();
        this.PartitionKey = publisher;
    }

    public int BookId { get; set; }
    public string BookName { get; set; }
    public string Author { get; set; }
    public string Publisher { get; set; }
}
```

代码清单 4-15. 更新后的`Book`实体（包含`IAuditTracker`实现）

我们将修改`Repository<T>`中`ExecuteAsync`方法的实现，以支持向审计表写入数据条目。每当需要被审计的记录被插入、更新或删除时，审计表中就会写入一条审计记录。我们还需要更新`CreateTableAsync`方法，以便在主实体支持审计快照时创建审计表，如代码清单 4-16 所示。

```csharp
public async Task CreateTableAsync()
{
    CloudTable table = tableClient.GetTableReference(typeof(T).Name);
    await table.CreateIfNotExistsAsync();

    if (typeof(IAuditTracker).IsAssignableFrom(typeof(T)))
    {
        var auditTable = tableClient.GetTableReference($"{typeof(T).Name}Audit");
        await auditTable.CreateIfNotExistsAsync();
    }
}

private async Task ExecuteAsync(TableOperation operation)
{
    var rollbackAction = CreateRollbackAction(operation);
    var result = await storageTable.ExecuteAsync(operation);
    Scope.RollbackActions.Enqueue(rollbackAction);

    // 审计实现
    if (operation.Entity is IAuditTracker)
    {
        // 确保不使用相同的 RowKey 和 PartitionKey
        var auditEntity = ObjectExtension.CopyObject(operation.Entity);
        auditEntity.PartitionKey = $"{auditEntity.PartitionKey}-{auditEntity.RowKey}";
        auditEntity.RowKey = $"{DateTime.UtcNow.ToString("yyyy-MM-ddTHH:mm:ss.fff")}";

        var auditOperation = TableOperation.Insert(auditEntity);
        var auditRollbackAction = CreateRollbackAction(auditOperation, true);
        var auditTable = tableClient.GetTableReference($"{typeof(T).Name}Audit");
        await auditTable.ExecuteAsync(auditOperation);
        Scope.RollbackActions.Enqueue(auditRollbackAction);
    }

    return result;
}

private async Task CreateRollbackAction(TableOperation operation, bool IsAuditOperation = false)
{
    if (operation.OperationType == TableOperationType.Retrieve) return null;

    var tableEntity = operation.Entity;
    var cloudTable = !IsAuditOperation ? storageTable : tableClient.GetTableReference($"{typeof(T).Name}Audit");

    switch (operation.OperationType)
    {
        case TableOperationType.Insert:
            return async () => await UndoInsertOperationAsync(cloudTable, tableEntity);
        case TableOperationType.Delete:
            return async () => await UndoDeleteOperation(cloudTable, tableEntity);
        case TableOperationType.Replace:
            var retrieveResult = await cloudTable.ExecuteAsync(TableOperation.Retrieve(tableEntity.PartitionKey, tableEntity.RowKey));
            return async () => await UndoReplaceOperation(cloudTable, retrieveResult.Result as DynamicTableEntity, tableEntity);
        default:
            throw new InvalidOperationException("无法识别存储操作。");
    }
}
```

代码清单 4-16. 包含审计变更的`CreateTableAsync`和`ExecuteAsync`方法

审计表将以实体名称后跟`Audit`单词的方式创建——例如`BookAudit`。另一个需要记住的重要点是，确保审计记录具有不同的`RowKey`和`PartitionKey`，因为一个给定的实体记录可能存在多条审计记录。在我们的实现中，我们使用`DateTime.UtcNow`作为`RowKey`，并使用原始实体的`PartitionKey`和`RowKey`的组合作为审计记录的`PartitionKey`。

**注意**

审计记录也应参与回滚事务操作。否则，即使主实体未被插入、更新或删除，审计记录也会被插入到审计表中。这种行为会导致数据完整性问题。因此，`CreateRollbackAction`方法已被修改，以支持回滚审计条目。

我们需要一个`Object`扩展方法来创建实体的副本，如代码清单 4-17 所示。这是为了创建原始实体的副本，并将该副本转换为审计记录。

```csharp
using Newtonsoft.Json;

public static class ObjectExtension
{
    public static T CopyObject(this object objSource)
    {
        var serialized = JsonConvert.SerializeObject(objSource);
        return JsonConvert.DeserializeObject(serialized);
    }
}
```

代码清单 4-17. `CopyObject`方法

当我们在`Book`实体上执行插入、更新和删除操作时，将会创建审计记录，如图 4-10 所示。

![A448765_1_En_4_Fig10_HTML.jpg](img/A448765_1_En_4_Fig10_HTML.jpg)

图 4-10. Book 实体的审计记录

## 在汽车服务中心解决方案中创建工作单元项目

我们开发的`UnitOfWork`和`Repository<T>`模式目前正在一个 .NET Core 控制台应用程序中进行测试。在本节中，我们将把这些代码移植到我们的汽车服务中心解决方案中。

在`ASC.Solution`中创建一个名为`ASC.Models`的新 .NET Core 类库项目，如图 4-11 所示。该项目将用于存放汽车服务中心应用程序中所有用于持久化的 Azure 数据模型。

![A448765_1_En_4_Fig11_HTML.jpg](img/A448765_1_En_4_Fig11_HTML.jpg)

图 4-11. `ASC.Models`项目

右键单击`ASC.Models`项目，选择“管理 NuGet 包”选项。搜索`WindowsAzure.Storage`包并安装它。

领域驱动开发

在领域驱动开发中有一个概念，即核心业务模型应独立于任何存储或平台。拥有独立的模型有助于在各种类型的应用程序中实现可重用性，而无需携带存储依赖关系。这个概念在我们要在给定应用程序中实现的复杂性和可维护性水平方面是主观的。

就复杂性而言，当我们试图保持业务模型独立于存储平台时，我们必须引入一个额外的映射层。我们必须创建业务模型（独立于存储依赖关系）和数据访问模型（将具有存储依赖关系），并引入一个额外的层来将业务模型转换为数据访问模型，反之亦然。每次数据操作都需要进行这种转换。

对于汽车服务中心应用程序，我们将在每个模型上实现 Azure 表存储的 `TableEntity`，以便它们服务于数据访问和业务操作的共同目标。这样，就无需担心模型转换的开销。

创建一个名为 `BaseTypes` 的文件夹，并将 `BaseEntity` 和 `IAuditTracker` 放在不同的类文件中。创建一个名为 `Models` 的文件夹，我们将在此放置汽车服务中心应用程序的所有模型（目前，将其留空）。

为了放置所有工具类，我们将在 `ASC.Solution` 中创建一个名为 `ASC.Utilities` 的新 .NET Core 类库项目，如图 4-12 所示。

![A448765_1_En_4_Fig12_HTML.jpg](img/A448765_1_En_4_Fig12_HTML.jpg)

图 4-12. `ASC.Utilities` 项目

右键单击该项目，选择“管理 NuGet 包”选项。搜索 `Newtonsoft.Json` 包并安装它。

为 `ObjectExtensions` 创建一个类文件，并将 `CopyObject<T>` 方法代码放入其中。

为了放置所有与 `Repository<T>` 和 `UnitOfWork` 相关的代码，在 `ASC.Solution` 中创建一个名为 `ASC.DataAccess` 的新 .NET Core 类库项目，如图 4-13 所示。

![A448765_1_En_4_Fig13_HTML.jpg](img/A448765_1_En_4_Fig13_HTML.jpg)

图 4-13. `ASC.DataAccess` 项目

右键单击该项目，选择“管理 NuGet 包”选项。搜索 `WindowsAzure.Storage` 包并安装它。

创建一个 `Interfaces` 文件夹，并将 `IUnitOfWork` 和 `IRepository<T>` 类放在不同的类文件中。

将 `ASC.Models` 和 `ASC.Utilities` 项目的引用添加到 `ASC.DataAccess`，如图 4-14 所示。

![A448765_1_En_4_Fig14_HTML.jpg](img/A448765_1_En_4_Fig14_HTML.jpg)

图 4-14. 将 `ASC.Models` 和 `ASC.Utilities` 项目引用添加到 `ASC.DataAccess` 项目

清理并重新生成解决方案。重新生成应该成功。整个解决方案结构应如图 4-15 所示。

![A448765_1_En_4_Fig15_HTML.jpg](img/A448765_1_En_4_Fig15_HTML.jpg)

图 4-15. 更新后的 `ASC.Solution` 结构

注意：`IUnitOfWork` 和 `Repository<T>` 在汽车服务中心应用程序中的实际使用将在后续章节中讨论，届时我们将开始使用业务逻辑开发屏幕。业务逻辑将被分离到另一个类库项目中，该项目将使用 `IUnitOfWork` 和 `Repository<T>` 对数据执行操作。

## 总结

在本章中，您了解了可扩展、可靠且具有弹性的数据存储对于稳健应用程序设计的重要性。您探索了 Microsoft Azure 云平台，该平台提供数据库、分布式文件系统、二进制数据、队列、大数据平台和扩展以及 NoSQL 数据库等服务。Azure 存储是 Microsoft 提供的一种存储即服务产品，包括队列、表、Blob、磁盘和文件。

您了解了 Azure 存储的性能层以及安全选项。您还了解了复制选项，例如本地冗余、区域冗余、异地冗余和读取访问异地冗余存储，以支持高可用性。

您安装了 Azure 存储模拟器，它通过模拟存储服务提供了一个本地开发环境。使用该模拟器，您开发了一个执行简单 CRUD 操作的简单控制台应用程序。您还使用了 Visual Studio 的存储资源管理器来浏览存储实体。

您了解了 Azure 存储实体的常见属性，例如 `PartitionKey` 和 `RowKey`。您通过 `WindowsAzure.Storage` NuGet 包，使用 Azure 存储服务的通用存储库实现开发了一个工作单元模式。工作单元模式提供事务支持，确保单个事务中的所有操作要么全部提交，要么全部回滚。工作单元实现后来被扩展为审计数据跟踪；从实体生成之时起，就对其整个历史进行跟踪。

本章最后在汽车服务中心解决方案中创建了不同的 .NET Core 类库项目，并将所有与工作单元和存储库相关的代码移植到其中。工作单元在汽车服务中心应用程序中的实际使用将在后续章节中详细介绍。

## 参考

1. [`http://smallbusiness.chron.com/role-data-business-20405.html`](http://smallbusiness.chron.com/role-data-business-20405.html)