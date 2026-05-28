# 3. Windows 8 现代应用数据访问选项

摘要

Windows 8 平台重新定义了应用访问和操作数据的方式，因为无法像使用 .NET 中的 ADO.NET、Linq2SQL 或 Entity Framework 那样直接访问本地或远程数据库服务器。出于安全和平台相关的原因，WinRT API 不提供以下任何选项：

*   内置本地数据库（如 SQLCE）
*   连接到 SQL Express 实例
*   使用 ODBC 或 OLEDB 提供程序访问数据库
*   直接访问磁盘

由于这些限制，数据管理成为开发 Windows 8 应用的关键部分。在本章中，我们将介绍在构建 Windows 应用商店应用时可以考虑的各种数据存储选项，以及可以使用的各种 WinRT API。

## 数据存储选项

大多数应用程序，无论平台如何，都需要将与应用相关的数据以预定义格式存储在某个位置。数据的位置和格式取决于平台、应用程序和定价等多种因素。对于 Windows 8 应用商店应用，数据可以存储在本地或远程。

本地存储是指数据存储在设备本地。在 Windows 8 应用商店应用中，一个应用内存储的数据无法与另一个应用共享，因为每个应用都被限制在一个沙盒中。有多种本地存储数据的选项，以下是一些将在本章详细讨论的选项：

*   应用程序数据
*   使用内置的文件选择器合约
*   IndexedDB
*   JET API
*   SQLite

### 应用程序数据

Windows 8/RT 中安装的每个应用都会被分配用于存储应用程序数据的空间。此应用程序存储可用于存储应用的设置、偏好、上下文、应用状态和文件。其他应用无法访问此存储，只能使用 WinRT 提供的 API 进行访问。

要存储和检索应用程序数据，请使用 `ApplicationData` 类，该类属于 `Windows.Store` 命名空间。这些数据可以通过三种不同的方式存储：

*   `本地应用程序数据`：将数据存储在本地。仅当有充分理由不将设置漫游到云端时，才使用本地存储。
*   `漫游应用程序数据`：数据将在用户安装了该应用的所有设备上同步。如果使用漫游但没有 Microsoft 帐户，数据将存储在本地。
*   `临时应用程序数据`：数据在应用程序会话期间临时存储，系统维护任务可随时将其删除。

我们将在第 5 章中了解更多关于应用程序数据的内容。

### 文件系统

在 Windows 8 中使用 WinRT 基于文件系统的数据库提供了另一种存储信息的方式。有许多可用的开源选项，WinRT 基于文件的数据库是[`www.codeplex.com`](http://www.codeplex.com/)上流行的基于文件的数据库之一。

WinRT 基于文件的数据库是使用 WinRT 框架编写的基于文件系统的数据库。此 API 允许用户基于类创建表。每个数据库由多个表组成，这些表被序列化并存储在应用程序数据存储中。我们将在第 5 章中详细了解这一点。

### 文件选择器协定

文件选择器协定可用于以 Windows 8 应用商店应用能够理解的格式，将数据作为文件存储到设备硬盘或从中检索。文件选择器是应用访问系统中任意位置文件和文件夹的唯一途径。与 .NET API 不同，WinRT 不提供无需用户干预即可管理文件的选项。也就是说，如果用户没有使用文件选择器协定对文件或文件夹进行明确操作，应用就无法访问系统中的文件。

文件选择器协定共有三种类型：

*   `FileOpenPicker`：调用此类后，将向用户显示一个用于选取文件的 UI。
*   `FileSavePicker`：此类用于帮助保存文件。
*   `FolderPicker`：此类用于选取文件夹。

要使用 `FileOpenPicker` 类打开文件，我们必须至少向 `FileTypeFilter` 集合添加一个文件扩展名，以指示应用支持哪些文件类型。如果 `FileTypeFilter` 为空，则会引发“未指定错误”异常。除 `FileTypeFilter` 之外，所有其他属性（包括 `ViewMode` 和 `SuggestedStartLocation`）都是可选的。在清单 3-1 中，我们使用 `FileOpenPicker` 以流的形式从图片库打开一张图片。

**清单 3-1. 使用 `FileOpenPicker` 从图片库打开文件**

```
string selectedFileName=null;
string photoStream=null;
FileOpenPicker openPicker = new FileOpenPicker();
openPicker.ViewMode = PickerViewMode.Thumbnail;
openPicker.SuggestedStartLocation = PickerLocationId.PicturesLibrary;
openPicker.FileTypeFilter.Add(".jpg");
openPicker.FileTypeFilter.Add(".jpeg");
openPicker.FileTypeFilter.Add(".png");
StorageFile file = await openPicker.PickSingleFileAsync();
if (file != null)
{
    selectedFileName = file.Name;
    photoStream = await file.OpenReadAsync();
}
```

与 `FileOpenPicker` 类似，我们必须至少向 `FileTypeChoices` 集合添加一种文件类型，其余属性是可选的。如清单 3-2 所示，除了通过向 `FileTypeChoices` 集合添加条目来提供以多种类型保存文件的选项外，我们还使用了 `DefaultFileExtension` 属性来定义文件可以存储的首选格式。

**清单 3-2. 使用 `FileSavePicker` 在设备文件系统中保存文件**

```
var fileSavePicker = new FileSavePicker();
fileSavePicker.FileTypeChoices.Add("Raw Images", new List<string> { ".raw", ".dat" });
fileSavePicker.FileTypeChoices.Add(".jpg Image", new List<string> { ".jpg" });
fileSavePicker.DefaultFileExtension = ".jpg";
fileSavePicker.SuggestedFileName = "NewImage1.jpg";
var fileToSave = await fileSavePicker.PickSaveFileAsync();
```

`FolderPicker` 与 `FileOpenPicker` 非常相似，具有相似的属性，如清单 3-3 所示。

**清单 3-3. 使用 `FolderPicker` 从图片库选取文件夹**

```
var folderPicker = new FolderPicker();
folderPicker.FileTypeFilter.Add(".jpg");
folderPicker.ViewMode = PickerViewMode.Thumbnail;
folderPicker.SuggestedStartLocation = PickerLocationId.PicturesLibrary;
folderPicker.SettingsIdentifier = "FolderPicker";
var folder = await folderPicker.PickSingleFolderAsync();
```

### IndexedDB

IndexedDB 是一种非关系型数据存储，旨在将结构化对象存储在称为对象存储的集合中。对象存储以键/值对的形式保存记录。对象存储中的每条记录都有一个唯一的键，该键可以配置为自动递增，也可以由应用程序提供。此键类似于关系数据库表中的主键，对象存储中不能有两条记录由同一个键标识。

Internet Explorer 10 和使用 JavaScript 的 Windows 应用商店应用支持万维网联盟 (W3C) Indexed Database API 规范定义的 Indexed Database API，因此使用 HTML5 和 JavaScript 编写的应用程序将能够使用 IndexedDB 作为本地存储选项。以下是一些常见的 IndexedDB 协定。

# 数据选项概述

*   数据库：一个数据库由一个或多个保存数据库中数据的对象存储组成。它还包含索引，并用于管理事务。一个应用程序中可以有多个数据库。
*   对象存储：对象存储是用于在数据库中存储数据的主要存储解决方案。它是 JavaScript 对象的集合，其中的属性具有键/值对。
*   键：键用于唯一标识数据库中的对象。其值类型为浮点数、日期、字符串和数组。它与关系数据库表中的主键列非常相似。它还对关联的对象施加升序排序。
*   值：值是与给定键关联的 JavaScript 对象。每条记录都与一个值相关联。它可以是一个没有模式化要求的复杂对象。
*   键路径：键路径是一个字符串，定义了从值中提取键的方法。当键路径为空字符串或包含由句点分隔的多个 JavaScript 标识符时，该键路径被认为是有效的。
*   索引：索引是检索对象存储中记录的替代方法，而不是使用键。它是一种专门的存储解决方案，支持按属性值在存储中搜索对象。
*   事务：用于向数据库读取或写入数据。事务始终以三种模式之一运行：只读、读写或版本更改。
*   请求：请求用于对数据库执行读取或写入操作。它类似于 SQL 语句。
*   键范围：键范围用于从对象存储和索引中检索记录。
*   游标：游标是一种用于在数据库中迭代多条记录的轻量级机制。它们是双向的，并且可以在非唯一索引中跳过重复记录。

尽管 IndexedDB 的概念看起来与关系数据库管理元素相似，但一个关键区别在于它没有关系语义，这意味着我们将无法使用连接。在第 4 章中，我们将详细了解如何将 IndexedDB 用作电影收藏和库存 Windows 应用商店应用的存储选项。

## IndexedDB

IndexedDB 是一个事务性数据库，可以存储大量的结构化数据，包括文件/二进制大对象 (blobs)。

### ESENT/JET API

可扩展存储引擎 (ESENT)，也称为 JET API，是微软提供的一种索引顺序访问方法 (ISAM) 数据存储技术。自 Windows 2000 以来，ESENT 运行时一直是 Windows 的一部分，并已用于 Microsoft Exchange、Active Directory、Windows Update 和桌面搜索等产品中。此应用程序使用索引或顺序游标导航来存储和检索表中的数据。

我们可以将 ESENT 用于需要可靠、高性能、低开销存储结构化或半结构化数据的应用程序。ESENT 引擎可以满足各种数据需求，从简单到无法在内存中存储的大型哈希表，到更复杂的、具有表、列和索引的应用程序。

ESENT 融合了 ISAM 数据存储技术的所有优点，包括以下内容。

*   ACID 事务
*   快照隔离
*   并发访问存储
*   游标导航
*   高级索引：多值列、稀疏列和元组上的索引
*   固定、可变和标记列
*   数据完整性和一致性
*   列大小范围从 1 位到 2 GB

我们将在第 5 章中详细了解如何使用 JET API。我们将构建一个使用 JET API 存储数据的 Windows 应用商店密码管理器应用。

### SQLite

SQLite 是一个软件库，实现了自包含、无服务器、零配置、事务性的 SQL 数据库引擎。它是一个基于文件的数据库，无需像 SQLServer、Oracle 等数据库引擎即可使用。SQLite 是一个关系型数据库管理系统，包含在一个小巧的 C 编程库中。SQLite 是世界上部署最广泛的 SQL 数据库引擎，其源代码属于公共领域。它可免费用于私人和商业目的。

SQLite 在特性上与 SQL Server Compact 非常相似。它是一个嵌入式数据库，需要显式地包含在应用程序中，并在应用程序内以进程内方式运行，而 SQL Server Compact 在大多数情况下是操作系统（Windows Phone OS、Windows Mobile OS）的一部分。我们将在第 6 章中详细了解如何在 Windows 8 项目中使用 SQLite。

## 远程数据

并非所有 Windows 8 应用商店应用都将数据存储在本地。许多业务线 (LOB) 应用将数据存储在中央存储库中，例如 Windows Azure、SQL Server、Oracle 等。WinRT 不提供直接访问这些数据所需的 API，因此我们必须采用类似于在 Silverlight 应用程序中访问数据的方式；即构建一个服务层，该层使用 HTTP、HTTPS 和 TCP 等传输协议，以 XML、JSON 和二进制等格式公开实体。

在本章的下一部分，我们将探讨一些可用于远程访问数据的数据传输技术。

### Windows Communication Framework

Windows Communication Framework (WCF) 在企业应用程序中广泛用作服务层。在将现有应用程序移植到 WinRT 或为现有 LOB 应用程序构建配套的 Windows 8 应用商店应用时，只需进行最少的更改即可利用此服务，因为 WinRT 提供了使用 WCF 服务所需的 API。WCF 提供了多种使用数据的方式。

*   `WCF` Web 服务：`WCF` Web 服务基于简单对象访问协议 (`SOAP`)，该协议以 `XML` 格式返回数据。使用 `WCF` Web 服务的方式与我们在 `.NET` 中的做法非常相似。
*   `WCF` 数据服务：`WCF` 数据服务基于 `oData` 协议，该协议使用 `REST` 查询返回 `XML` 或 `JSON` 数据。我们将在第 8 章中了解更多相关信息。

除了这两种直接的技术之外，我们还可以使用更复杂、更强大的 `WCF` HTTP/`.NET` TCP。使用这种技术，我们可以实现 `WinRT` 支持的自定义协议、格式和查询方法，因为 `WinRT` 的支持范围不如 `.NET` 广泛。

### ASP.NET Web API

随 `ASP.NET MVC 4.0` 和 `.NET Framework 4.5` 引入的 `ASP.NET Web API` 是 `ASP.NET` 堆栈的新增功能，它允许我们创建 `RESTful` 和 `AJAX` `API`，有助于构建基于 Web 或 `HTTP` 的客户端或服务器端点。为什么应该使用 `Web API`？

`ASP.NET Web API` 是微软对现代编程环境的回应，用于构建大多数客户端都能轻松使用的服务层。`Web API` 是构建纯基于 `HTTP` 的服务的理想平台，在构建多平台应用程序（如桌面应用程序、`HTML5`、`iOS`、`Android`、`Windows 8` 和 `Windows Phone` 应用）时非常有用，因为所有这些客户端都可以发出 `GET`、`PUT`、`POST` 和 `DELETE` 请求并获取 `Web API` 响应。

在第 7 章中，我们将学习如何设置一个 `CRUD` `ASP.NET Web API Rest` 服务，并通过构建一个 `Party Planner` 应用，从 Windows 应用商店 JavaScript 应用中使用此服务。

### Windows Azure 移动 Web 服务

`WCF` 和 `ASP.NET Web API` 非常适合数据存储在企业数据中心的企业级应用。但是，如果您希望将数据存储在云端，并且希望使用 `Windows Azure` 作为可扩展的云后端，那么 `Windows Azure` 移动 `Web` 服务就是您的不二之选。

`Windows Azure` 移动服务允许用户快速将任何移动客户端（如 `Windows 8`、`Windows Phone`、`iOS`、`Android` 或 `HTML5` 应用）连接到托管在 `Windows Azure` 上的基于云的后端。`Windows Azure` 移动服务还提供内置功能，可通过 `Microsoft`、`Google`、`Facebook` 或 `Twitter` 凭据对用户进行身份验证，并发送推送通知。由于 `Microsoft` 提供了必要的工具和 `SDK`，`Windows Azure` 移动服务可以轻松集成到 `Windows 8` 应用商店应用中。在第 9 章中，我们将通过构建一个受 `Instagram` 启发的应用 `Instashot`，学习如何使用 `Windows Azure` 移动服务作为后端存储选项。

## 结论

本章简要介绍了一些可与 Windows 8 应用商店应用一起使用的数据选项。在接下来的章节中，我们将更详细地学习其中一些选项。

除此之外，`WinRT` 还提供了与 `Facebook`、`Twitter` 和 `LinkedIn` 等公共数据应用程序交互的 `API`。如第 2 章所述，我们可以使用 `WebAuthenticationBroker` 针对 `Facebook`、`Twitter`、`Google` 和 `Microsoft` 等用户身份验证提供程序对用户进行身份验证。`WebAuthenticationBroker` 类为应用程序使用 `OAuth` 和 `OpenID` 等 Internet 身份验证和授权协议提供了必要的基础设施。此外，`WinRT` 还提供了用于查询 `RSS`、`oData` 等数据的内置 `API`。