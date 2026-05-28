# 7. 添加 MongoDB

是时候将两种出色的开发者技术结合在一起了：.NET 和 MongoDB。到本章结束时，我们将能够将我们的应用程序连接到 Atlas 集群，并返回现有数据库列表以测试连接。这为我们后续章节的构建提供了一个很好的起点。

从现在开始，我将使用 Visual Studio 的截图，但你可以按照自己的方式处理你的应用程序。

## 添加 MongoDB NuGet 包

第一步是添加 MongoDB C# 驱动程序。这使我们能够访问可用于与 Atlas 数据库和集合交互的方法。

1.  打开 NuGet 包管理器（从“项目”菜单），然后在“浏览”选项卡中搜索 `MongoDB`。

2.  会出现几个选项。我们需要 `MongoDB.Driver`，如图 7-1 所示。

3.  安装最新的稳定版本。

4.  接受出现的任何许可协议。

5.  关闭 NuGet 包管理器。

    ![](img/523701_1_En_7_Fig1_HTML.jpg)

    NuGet 包管理器窗口的截图，显示了“浏览”选项卡下的选项。它显示了“MongoDB”的搜索结果。其中“MongoDB.Driver”结果被突出显示。

图 7-1 NuGet 包管理器中的 `MongoDB.Driver`

对于那些更喜欢使用包管理器控制台的人来说，以下命令行将安装该驱动程序：

```
Install-Package MongoDB.Driver
```

## 存储连接字符串

下一步是存储我们的连接字符串。稍后当我们创建 MongoDB 客户端对象时，将使用此连接字符串，以便它知道如何连接到我们的 Atlas 集群。

### 从 Atlas 获取连接字符串

首先，我们来看看如何从 Atlas 获取连接字符串，以便将其添加到应用程序中。

![](img/523701_1_En_7_Fig2_HTML.jpg)

一个窗口截图显示了集群 0 下的选项。顶部的“连接”选项卡被高亮显示。文字提示集群 0 的监控已暂停。

图 7-2 Atlas 用户界面中的“连接到集群”按钮

1.  打开 Atlas 并登录，以便进入数据库页面。

2.  点击顶部的“连接”按钮，如图 7-2 所示。

![](img/523701_1_En_7_Fig3_HTML.jpg)

一个标题为“连接到集群 0”窗格的页面截图。它显示了第三个连接步骤。允许用户选择驱动程序和版本，并添加连接。在“将连接字符串添加到应用程序代码”下方的 URL 被高亮显示。

图 7-3 Atlas 用户界面中提供的 C# 连接字符串

1.  选择“连接你的应用程序”。

2.  选择“驱动程序”作为连接方式。

3.  从“驱动程序”下拉菜单中选择“C#/.NET”，并复制提供的连接字符串，如图 7-3 所示。

### 将连接字符串添加到应用程序

在 ASP.NET Core 中，无论是 Web API、模型-视图-控制器 (MVC) 还是其他类型的 Web 项目，将需要安全保存或在多个位置访问的字符串存储在 `appsettings` 中都是一个好主意。

开箱即用，一个新的 Web API 项目会自带 `appsettings.json` 和 `appsettings.Development.json` 文件，并且这两个文件都包含一个存储日志记录详细信息的对象字段。这些文件在运行时的不同阶段被使用，具体取决于应用程序的运行模式——生产环境或开发环境。我们将在两个文件中都进行修改。

我们不想移除这些文件中的任何现有设置。相反，我们想要添加内容。稍后我们还会添加一些配置，因此我们将在文件中创建自己的对象字段。

![](img/523701_1_En_7_Fig4_HTML.jpg)

一个命令提示符的截图显示了一段 12 行的 JSON 代码。它配置了 .NET 应用程序的设置，为游戏数据库设置了数据库连接字符串，指定了日志记录级别，并允许应用程序响应来自任何主机的请求。

图 7-4 包含新 `GamesDatabaseSettings` 对象的 `appsettings.json` 文件

1.  在 `appsettings.json` 文件中，添加以下内容作为文件的一个字段（最终结果如图 7-4 所示）：

    ```json
    "GamesDatabaseSettings": {
        "ConnectionString": ""
    },
    ```

2.  将双引号之间的连接字符串值替换为你自己的连接字符串，并确保使用你的用户名和密码进行更新。

3.  在 `appsettings.Development.json` 文件中添加相同的内容。最终结果应与图 7-3 类似，只是没有 `AllowedHosts` 字段。

## 创建 MongoDB 客户端

现在我们已经安装了 NuGet 包并存储了连接字符串，是时候使用它了。

我们要创建一个 `MongoClient`，它允许我们访问一系列方法来与我们的集群进行交互。

1.  打开 `Program.cs`，在文件顶部添加以下两个 `using` 语句：

    ```csharp
    using MongoDB.Driver;
    using MongoDB.Bson;
    ```

2.  由于新的最小 API 减少了需要声明的通用代码量，文件中没有 `set` 方法，因此我们需要在创建 `builder` 之后添加以下内容：

    ```csharp
    var connectionString = builder.Configuration["GamesDatabaseSettings:ConnectionString"];
    MongoClient mongoDBClient = new MongoClient(connectionString);
    ```

就这样，我们创建了一个可以与 Atlas 集群通信的 `MongoClient`。

## 检索数据库列表

在我们开始与集合和文档交互之前，最好先测试一下我们刚刚创建的 `MongoClient` 的连接是否正常。我们将通过让应用程序获取所有数据库的列表并打印出它们的名称来实现这一点。

![](img/523701_1_En_7_Fig5_HTML.jpg)

一个命令提示符的截图显示了一段 22 行的 C# 代码。它是一个 .NET 应用程序，启动了一个 Web 服务器，监听 HTTPS 和 HTTP 端口。它在开发环境中运行，并记录服务器状态和应用程序所在的内容根路径。

图 7-5 终端窗口显示从 MongoDB Atlas 集群打印数据库名称列表的结果

1.  在创建客户端的最后一行代码之后，添加以下内容：

    ```csharp
    List<string> databases = mongoDBClient.ListDatabaseNames().ToList();
    ```

2.  现在我们有了数据库名称列表，可以添加以下 `foreach` 循环来打印出这些名称：

    ```csharp
    foreach(string db in databases)
    {
        Console.WriteLine(db);
    }
    ```

3.  运行应用程序，它将同时打开一个指向 Swagger 页面的浏览器窗口和一个显示数据库名称列表的终端窗口。结果应该类似于图 7-5。

## 最终代码

我总觉得在任何教程的末尾提供一个“文件应该看起来像这样”的部分很有帮助，因为有时可能会对代码放置的位置感到困惑。因此，在本书中我也会这样做来帮助你。当然，所有代码都可以在本章开头提到的 GitHub 仓库中找到。

如果你想在书中某个特定节点找到代码，每章末尾都有一个代码提交，方便导航。

以下是 `Program.cs` 文件现在应该呈现的样子：

```
using MongoDB.Driver;
using MongoDB.Bson;
var builder = WebApplication.CreateBuilder(args);
// 从 appsettings 中获取连接字符串，该字符串可在 builder 的 Configuration 中找到
var connectionString = builder.Configuration["GamesDatabaseSettings:ConnectionString"];
MongoClient mongoDBClient = new MongoClient(connectionString);
List databases = mongoDBClient.ListDatabaseNames().ToList();
foreach(string db in databases)
{
Console.WriteLine(db);
}
// 向容器添加服务。
builder.Services.AddControllers();
// 了解有关配置 Swagger/OpenAPI 的更多信息，请访问 https://aka.ms/aspnetcore/swashbuckle
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();
var app = builder.Build();
// 配置 HTTP 请求管道。
if (app.Environment.IsDevelopment())
{
app.UseSwagger();
app.UseSwaggerUI();
}
app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

## 总结

*   可以使用 NuGet 包提供的库与 MongoDB Atlas 集群进行交互。
*   创建与 Atlas 通信的客户端就像创建对象并传递连接字符串一样简单。

就这样，我们将连接字符串存储在 `appsettings` 中，创建了一个 MongoDB 客户端，并通过打印出集群中数据库的名称来证明它已成功连接。

在下一章中，我们将学习如何创建文档模型，该模型可以由库自动映射；创建一个服务，使用该模型与我们的数据库和文档进行交互；然后使用驱动程序插入数据并与之交互。