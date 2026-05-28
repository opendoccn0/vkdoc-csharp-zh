# 11. 下一步做什么？

欢迎来到《Beginning MongoDB Atlas with .NET》的最后一章。这是一段多么精彩的旅程！

至此，你已经全面了解了 MongoDB、文档数据库模型以及名为 Atlas 的开发者数据平台产品套件，并且拥有一个使用 MongoDB C# 驱动程序与 Atlas 通信的、可运行的 .NET Web API 项目。

在本章中，你将了解在掌握这些新知识后，接下来可以做什么。

## 添加用户界面

目前，你只有一个可以通过调用端点来对数据执行 CRUD 操作的 API。但你也可以引入一个用户界面，以可视化的方式向最终用户展示信息。

对此，有几种选择：

1. 使用 ASP.NET Core UI 框架（例如 `Blazor` 或 `MVC`（模型-视图-控制器））向解决方案中添加一个新项目，该项目调用该 API。
2. 创建一个全新的前端项目，并在该项目中使用 MongoDB C# 驱动程序。
3. 使用 `.NET MAUI` 和 Atlas Device SDK 创建跨平台移动和桌面应用程序；你甚至可以将其与 `Blazor Hybrid` 应用结合，从现有网站代码中创建移动应用。

如何实现这些目标超出了本书的范围，因此这里不会详细讨论，但选项三与前两个选项略有不同。

### 使用 .NET MAUI 和 Atlas Device SDK

如果你使用 `.NET MAUI` (MAUI) 创建跨平台移动和桌面应用，则不会使用本书其余部分使用的 MongoDB C# 驱动程序。

这不仅是因为 MAUI 项目的结构与 ASP.NET Core 系列（如 Blazor 和 Web API 项目）不同，还因为其需求不同，并且使用了不同的驱动程序：Atlas Device SDK。

正如你在第 2 章中学到的，Atlas Device SDK 非常出色，因为它们允许你克服移动应用带来的互联网连接复杂性。它通过提供灵活同步来实现这一点，该同步自动使设备上存储的本地数据库与 Atlas 保持同步，这意味着任何应用即使在离线时也能继续与数据库交互。

但很棒的是，尽管 Atlas Device SDK 是与 MongoDB C# 驱动程序不同的驱动程序，但它们仍然可以指向同一个 Atlas 集群，因此你可以拥有多个使用相同数据的应用和网站。

因此，你可以选择进一步了解 `.NET MAUI` 和 Atlas Device SDK，并创建一个与你在 Web API 项目中使用过的同一数据库进行通信的应用。

## 数据可视化

第 2 章中介绍的另一个出色产品是 Atlas Charts。它允许你将数据可视化，而无需任何第三方图表库或自己编写代码。

你可以创建各种图表类型，并基于各种数据。这不仅是因为它能查看存储在集合中的原始数据，还因为你可以对数据执行聚合和预处理，这不会影响数据库，但能让你更灵活地控制图表中显示的内容。

例如，你可以运行一个聚合来计算游戏集合中游戏的平均价格，并创建一个折线图来显示你花费的平均价格如何随时间变化。

你甚至可以通过向文档添加一个新的日期字段（例如 `createdAt` 或类似字段）来获得更精细的数据，这有助于你跟踪数据随时间的变化或计算。

现在，在 Charts 和 Compass 等工具中还有一个新功能，它将使用 `GenAI` 来帮助生成查询和聚合，因此如果你知道想要实现什么但不知道如何实现，你可以使用它来帮助你！

在 Charts 中，你可以创建一个仪表板来容纳一个或多个图表，它甚至会提供将仪表板嵌入到你网站中的代码。

如果你添加一个像 `Blazor` 前端这样的用户界面，不妨尝试一下并添加一个 Charts 仪表板。

## 搜索数据

Atlas 还提供了另外两个你可能想要实现的出色产品：Search 和 Vector Search。

### Atlas Search

Search 是一种全文搜索，允许用户通过关键词进行搜索。因此，如果你的游戏集合或任何其他集合特别大，你可能希望提供根据数据中的字段（例如 `name`）进行关键词搜索的能力。

在 Atlas 内部，你可以向数据添加搜索索引，甚至可以指定字段映射为“`autocomplete`”类型，这意味着你可以支持自动补全。

MongoDB C# 驱动程序甚至支持 Atlas Search，因此你可以从应用程序内部运行查询来搜索数据。

此外，你可以添加模糊搜索选项，从而在精确匹配和拼写错误方面提供一定的灵活性。

### Atlas Vector Search

有时，仅通过关键词搜索是不够的。你可能希望按含义搜索，或者在非结构化数据（如图像或视频）中进行搜索。这就是向量搜索的用武之地。这是同名 Atlas 产品支持的另一个功能。

你可以使用像 OpenAI 这样的第三方服务为你的集合生成嵌入向量，将它们添加为新字段，并利用向量搜索带来的扩展搜索优势。

## 使用示例数据

在现阶段，仅靠游戏数据库可能不足以充分利用第 2 章中讨论的一些产品，包括本章前面提到的那些。

这就是示例数据集大显身手的地方。它们涵盖了广泛的数据形状和大小，每个数据集内都有许多文档，提供了良好的样本量。示例数据集中甚至还有包含用于 Atlas Vector Search 的嵌入向量的集合。这使它们成为一个绝佳的试验场，可以在将功能和产品应用于你自己的场景之前进行尝试。

## 了解更多

本书作为向你介绍 MongoDB 和 C# 驱动程序的起点，但还有很多主题超出了本书的范围。

接下来一个很好的去处是 MongoDB 的开发者中心。这是一个包含教程、快速入门、文章、播客、视频等内容的中心，不仅涵盖 .NET 和 C#，还包括其他语言，甚至与语言无关的主题，例如产品、性能等等。那里的内容由许多 MongoDB 专家编写和审阅。开发者中心是一个有用的资源整理工具。

文档也非常有用，特别是如果你想了解与驱动程序相关的特定命令和所需参数。

最后但同样重要的是论坛。MongoDB 有一个非常活跃的社区论坛，员工、社区冠军、爱好者等经常光顾。你可以搜索之前公开回答过的问题的答案，提出新问题，甚至可以用你新学到的 MongoDB 知识提供你自己的答案！

## 总结

至此，你已经读完了本书。哇！

在本章中，你已经看到了一些关于接下来可以去哪里的建议：

* 添加一个用户界面，以便从网页查看数据。
* 将 Atlas Device SDK 与 `.NET MAUI` 结合使用，创建一个共享相同数据的跨平台移动和桌面应用。
* 使用 Atlas Charts 将数据可视化。
* 添加搜索集合的能力，可以通过 Atlas Search 进行全文搜索，或通过 Vector Search 进行语义搜索。
* 利用示例数据集。
* 访问开发者中心、文档或论坛以了解更多信息。

非常感谢你抽出时间阅读、跟随并希望享受本书。这只是你与 MongoDB 之旅的开始，向你展示了坚持使用文档数据库模型如何节省时间并带来许多好处，尤其是与强大的 Atlas 开发者数据平台相结合时。

祝你编码愉快，学习愉快！

索引 A  
添加模型  
聚合  
聚合构建工具  
Apache Cassandra  
ASP.NET Core  
ASP.NET Core UI 框架  
ASP.NET Core Web API 项目  
ASP.NET Core Web API，Swagger 创建文档  
`/Game/CreateMany` 端点  
`/Game/CreateOne` 端点  
CRUD 端点  
删除文档  
读取文档  
读取所有文档  
读取单个文档  
更新文档  
ASP.NET Core Web 应用程序  
Atlas 账户，Google 部署详情  
电子邮件验证问题  
Atlas App Services  
身份验证  
数据 API  
服务端函数  
静态托管  
触发器  
Atlas Device SDKs  
Atlas Search  
Atlas UI 应用程序  
集合  
视图  
连接字符串  
仪表盘  
数据集合  
数据类型  
删除数据  
文档区域  
文档  
JSON 文档  
JSON 视图  
`sample_restaurants` 数据库  
Atlas Vector Search  
原子性  
原子性、一致性、隔离性、持久性（ACID）  
身份验证  
身份验证提供程序  
`avgRating`  
AWS DynamoDB  
B  
使用.NET 入门 MongoDB Atlas  
添加 UPI  
Atlas Device SDKs  
Atlas Search  
Atlas Vector Search  
数据可视化  
文档  
`.NET MAUI（MAUI）` 示例数据  
浏览数据  
`bypassDocumentValidation`  
C  
缓存  
图表  
云控制台  
`collMod` 命令  
命令行界面（CLI）  
命令行界面（CLI）工具  
`connectionString`  
连接字符串  
一致性  
`createdAt`  
创建和操作数据  
创建控制器  
创建数据  
CRUD 操作端点  
D  
数据  
数据访问对象（DAO）  
数据 API  
数据 API 端点  
数据库  
NoSQL 数据库  
参见 NoSQL 数据库  
关系型数据库  
参见关系型数据库  
副本集  
分片  
表  
数据联邦  
数据湖  
数据建模  
`deleteOne` 函数  
删除数据  
DoubleClick  
持久性  
E  
边缘  
效率  
嵌入  
启用数据 API  
F  
`findOne` 方法  
G  
`/Game/CreateMany` 端点  
`Game.cs`  
Game 文档  
`/Games` 端点  
`GamesController.cs`  
`GamesDatabaseService.cs`  
`GamesDatabaseService` 对象  
`/Games/{id}` 端点  
`gamesService` 对象  
`GetWeatherForecast` 端点  
GitHub 账户  
Google 账户  
图形用户界面（GUI）应用程序  
GraphiQL  
GraphQL  
H  
水平扩展  
`HttpGet` 属性  
I  
`insertMany` 方法  
`InsertOne` 方法  
集成开发环境（IDE）  
物联网（IoT）  
IP 访问限制列表  
隔离  
J, K  
JavaScript 对象表示法（JSON）  
JetBrains Rider  
JSON 模式  
L  
标签  
M  
Memcached  
Microsoft `Azure`  
Microsoft 的 SQL 服务器  
模型  
MongoDB Atlas  
Atlas 数据库和集合  
变更流  
`.NET`  
模式验证  
版本  
MongoDB 账户  
MongoDB Atlas  
聚合  
CLI  
云控制台  
数据库  
副本集  
分片  
数据联邦  
数据湖  
文档数据库即服务  
第一个数据库集群  
构建数据库  
云提供商/区域配置  
创建集群  
创建 IP 地址访问列表  
安全快速入门窗口  
共享集群  
示例数据集  
确认省略号按钮  
加载中  
搜索  
无服务器  
MongoDB C#驱动程序  
MongoDB 客户端  
MongoDB 管理服务（MMS）  
MongoDB 开发者中心  
MongoDB 的开发者数据  
MongoDB 的文档数据库模型  
MongoDB 服务器（本地部署）  
MongoDB Shell  
MongoDB Shell 语法  
MongoDB 大学  
`Mongosh`  
监控  
多维键值存储  
MySQL  
N  
`.NET` 开发  
Netflix  
`.NET MAUI（MAUI）`  
节点  
NoSQL 数据库  
文档数据库  
优势  
数据  
缺点  
员工数据  
特性  
灵活性  
JSON  
基于键值的字段  
`MongoDB`  
娱乐  
用途  
图数据库  
优势  
缺点  
特性  
Netflix  
节点  
火车旅程  
键值/键值存储  
优势  
Couchbase  
缺点  
特性  
游戏设置  
`Redis`  
Windows 注册表  
用途  
宽列数据库  
优势  
Apache Cassandra  
缺点  
IoT 系列数据  
NuGet 包  
O  
对象关系映射器（ORM）  
官方驱动程序  
Oracle  
Oracle SQL  
P, Q  
包管理器控制台  
平台即服务（PaaS）  
PostgreSQL  
`Program.cs` 文件  
R  
读取数据  
Realm Atlas 数据库  
图表  
设备同步  
本地数据库  
移动数据库  
产品  
SDKs  
关系型数据库  
优势  
ACID  
数据准确性  
规范化  
简单性  
列  
数据  
缺点  
外键  
订单表  
主键  
产品表  
提供程序  
查询 SQL  
表  
关系型数据库管理系统（RDBMS）  
`ReplaceOne` 方法  
RESTful 端点  
S  
示例数据集  
可扩展性  
模式反模式  
模式  
模式验证  
应用  
查找无效文档  
无效文档  
更新现有文档  
`validationLevel`  
处理无效文档  
针对必填字段  
模式反模式  
指定字段允许值  
指定字段数据类型  
搜索  
服务端公共许可证（SSPL）  
服务  
添加 Create 方法  
添加 Delete 方法  
添加 Read 方法  
添加 Update 方法  
创建  
更新以使用  
形状  
静态托管  
结构化查询语言（SQL）  
Swagger  
Swagger 页面  
T  
传统数据库即服务  
Transact-SQL（T-SQL）  
U  
`updateMany` 操作  
`updateOne`  
更新数据  
用户界面（UI）  
V  
`validationAction` 属性  
验证规则  
垂直扩展  
Visual Studio 2022  
Visual Studio Code（VS Code）  
VS Code 扩展  
W  
`WeatherForecast.cs`  
Web API  
Web API 项目  
X, Y, Z  
XML