# 6. 创建应用程序

多么令人兴奋！我们现在已经全面了解了 MongoDB 的开发者数据平台，甚至掌握了所有与数据交互的方式。在接下来的几章中，我们将使用 C# 和 MongoDB 驱动程序构建一个应用程序，并开始执行最常见的操作：创建、读取、更新和删除。

接下来几章的计划是，使用 ASP.NET Core 和 .NET 6.0 构建一个最小的 Web API。我们之所以创建 Web API 项目，是因为我们不需要前端来访问这些数据。与许多企业级应用程序一样，Web API 可以作为一个独立项目存在，为每个 CRUD 操作提供端点，这些端点可以被任何其他项目访问，包括使用其他语言和框架的项目，或者你以后可能创建的 ASP.NET Core MVC 应用程序等。

我是一个游戏迷，无论是电子游戏、纸牌游戏还是棋盘游戏。因此，我们的应用程序将允许我们在数据库中存储游戏，并在文档中包含相关信息，例如游戏类型、所需玩家人数以及最大可玩人数。无论你是否也喜欢游戏，这个应用程序都将分享所需的基础知识，以便你继续存储任何你喜欢的数据！

在本章中，我们将探讨创建 Web API 项目的各种选项。到本章结束时，我们将创建一个应用程序，并准备好在我们阅读第三部分后续章节时在此基础上进行构建。

如果你想跳过创建部分，而是想从现有代码库开始，你可以克隆位于 [`https://github.com/LuceCarter/beginning_mongodb_atlas_dotnet`](https://github.com/LuceCarter/beginning_mongodb_atlas_dotnet) 的 Git 仓库，分支名为“start”。

## 工具

如今 .NET 开发的伟大之处在于工具选择的丰富性。你可以选择使用命令行界面（CLI）创建和管理项目，并在 VS Code 等强大的文本编辑器中编辑，或者使用集成开发环境（IDE）来创建、编辑和运行应用程序。使用哪种工具由你决定。以下部分将向你展示如何在相关工具中创建新的 ASP.NET Core Web API 项目。请按照你偏好的部分进行操作——最终结果始终相同。

### .NET SDK – CLI

目前，当你下载 .NET SDK 时，无论是 .NET 6 还是某些早期版本，你不仅会获得用于创建和运行应用程序的 SDK，还会获得一个可以通过 `dotnet` 调用的 CLI 工具。

该工具允许你创建项目、管理 NuGet 包、构建、运行等等。

开箱即用，当你运行 `dotnet new` 时，你会看到许多可用于创建项目的常用模板。图 6-1 显示了一个示例。

![](img/523701_1_En_6_Fig1_HTML.jpg)

一个命令行界面窗口的截图。它包含了常用模板及其短名称、支持的语言和相关标签。其中包含 ASP.NET Web 应用、Blazor 服务器应用、类库、控制台应用、Windows 窗体应用和 WPF 应用程序。

图 6-1

`dotnet new` 的常用默认模板

要创建我们的 Web API 项目，请运行以下代码，将 `-o` 后面的部分替换为你为项目选择的名称：

```
dotnet new webapi -o .
```

通过调用 `-o` 和项目名称，它将创建一个以你的应用程序名称命名的文件夹，并将文件放入其中。如果你不带 `-o` 和名称运行它，它将在你运行命令的位置创建一个应用程序，应用程序名称以父文件夹命名。因此，添加 `-o` 和一个名称总是更容易，如图 6-2 所示。

![](img/523701_1_En_6_Fig2_HTML.jpg)

一个命令行界面窗口的截图。它展示了执行 `dotnet new webapi -o mongodb_dotnet_webapi` 命令的过程。此命令用于在名为 `mongodb-dotnet-webapi` 的目录中创建一个新的 ASP.NET Core Web API 项目。

图 6-2

使用 `dotnet` CLI 创建新的 Web API 应用程序

这将创建一堆样板代码，如图 6-3 所示。这包括运行应用程序所需的代码，以及一些示例代码（例如 `WeatherForecast.cs`），旨在帮助你入门。

![](img/523701_1_En_6_Fig3_HTML.jpg)

一个命令行界面窗口的截图。它展示了 `ls` 命令，该命令列出了目录 `C:\Users\Luce Carter\Dev\mongodb-dotnet-webapi` 的内容。列包括模式、上次写入时间和长度名称。

图 6-3

来自 `dotnet new` Web API 的默认项目文件和文件夹

要测试一切设置是否正确，请在项目文件夹内运行命令 `dotnet run`。然后它将构建并运行应用程序，输出类似于图 6-4 的内容。

![](img/523701_1_En_6_Fig4_HTML.jpg)

一个命令行界面窗口的截图。它展示了 `dotnet run` 命令的输出，该输出以名为 `mongodb-dotnet-webapi` 的 ASP.NET Core Web API 项目启动。输出包括模式、上次写入时间和长度名称列。

图 6-4

使用 `dotnet run` 命令成功构建和部署

然后，你可以访问终端中提供的 URL，在本例中是 `http://localhost:5651`，尽管你的端口号可能不同。当然，因为这是一个 Web API，加载根路径只会返回空内容，因为没有前端可供服务器交付。但是，所有 ASP.NET Core Web API 项目都附带 Swagger，这是一个用于端点的文档生成器。因此，如果你将 `http://localhost:5651/swagger/index.xhtml` 附加到你的 localhost URL，例如 `swagger/index.xhtml`，你将看到一个类似于图 6-5 的屏幕。

![](img/523701_1_En_6_Fig5_HTML.jpg)

一个 `mongodb-dotnet-webapi` 窗口的截图。它包含了天气预测的 GET 端点。架构位于底部。

图 6-5

在默认的 ASP.NET Core Web API 模板代码上运行的 Swagger

目前这就是我们所需要的。在本章结束时，我们将稍微整理一下代码，删除后续不需要的文件。

### 集成开发环境（IDE）

在 .NET 和 C# 开发方面，我们拥有两个出色的 IDE：Microsoft Visual Studio 和 JetBrains Rider。

尽管 Visual Studio 已经存在了几十年，并且是微软的旗舰 IDE，但近年来，JetBrains 开发了一款名为 Rider 的 IDE，专门针对 .NET 开发者，并且越来越受欢迎。

选择哪一个完全取决于个人偏好。因此，在本节中，我们将介绍如何在这两种工具中创建 ASP.NET Core Web API 项目。

#### Visual Studio 2022

Visual Studio 2022 是微软在撰写本文时的最新版本。它甚至提供了一个免费版本——社区版，可用于跟随本书进行学习。当然，你也可以使用其他版本，比如 2019 版，甚至是你阅读本书时已发布的其他版本，因此屏幕截图可能会略有不同。

在 Visual Studio 中，通过选择 `文件` ➤ `新建` ➤ `项目`，然后搜索 `Web API`，或者在“项目类型”下拉框中选择 `WebAPI`，再选择 `ASP.NET Core Web API` 来创建一个新的 Web API 项目，如图 6-6 所示。

![](img/523701_1_En_6_Fig6_HTML.jpg)

项目创建窗口的截图。其中包含 ASP.NET Core Web API，并附有一段文字说明：这是一个用于创建 ASP.NET Core 应用程序的项目模板，带有一个用于 RESTful HTTP 服务的示例控制器。

图 6-6

在 Visual Studio 新建项目向导中找到 ASP.NET Core Web API 项目类型

最后，点击向导，为你的项目命名，将其他附加信息设置保留为默认值，然后创建项目。

如果你随后在 Visual Studio 中运行此应用程序，它将在你的默认浏览器中自动打开一个窗口，并导航到 Swagger 页面，结果与图 6-5 中显示的视图相同。

至此，我们已在 Visual Studio 2022 中设置完毕，可以开始构建我们的应用程序了。在本章末尾，我们将删除模板中附带的一些我们不需要的样板代码。

#### JetBrains Rider

正如本章前面提到的，JetBrains 出品的 Rider 正被证明是许多开发者中流行的工具。因此，本书有必要为其开辟一节，以备你希望使用它。

当你打开 Rider 时，会弹出一个 `欢迎使用 JetBrains Rider` 窗口，其中会显示最近的项目（如果你打开过的话）和其他选项。顶部有一个 `新建解决方案` 按钮，这正是我们需要的，因为我们想要创建一个新项目。你可以在图 6-7 中看到这个按钮。

![](img/523701_1_En_6_Fig7_HTML.jpg)

# 6.4 在 Rider 中创建项目

JetBrains Rider 窗口的截图。它列出了“项目”下的选项，其中突出显示了“房屋移动助手”和一个“新建解决方案”按钮。

图 6-7

JetBrains Rider 欢迎窗口中的“新建解决方案”按钮

点击此按钮后，将在 Rider 中显示“新建解决方案”窗口。

从左侧菜单中，在“.NET/.NET Core”标题下选择“ASP.NET Core Web Application”。

然后，窗口主体部分会更新，显示你可以填写的详细信息，例如解决方案名称、解决方案目录、类型、语言和其他信息。要创建 Web API，我们需要从“类型”下拉框中选择“Web API”，如图 6-8 所示。

![img/523701_1_En_6_Fig8_HTML.jpg](img/523701_1_En_6_Fig8_HTML.jpg)

“新建解决方案”对话框的截图。它列出了 ASP.NET Core Web Application 下的选项，包含以下字段：模板作者、解决方案名称、项目名称、解决方案目录、类型、语言、框架、身份验证和 Docker 支持。其中“类型”选项被突出显示。

图 6-8

在 Rider 中选择 ASP.NET Core Web API 项目

创建完成后，该项目会生成与 .NET CLI 和 Visual Studio 相同的样板代码。

如果你运行它，它同样会在新窗口中打开你的默认浏览器，定位到 Swagger 端点，显示样板代码附带的默认 `GetWeatherForecast` 端点。你可以从图 6-5 中看到它的样子。

## 清理工作

无论你选择哪种方式创建项目，我们现在都已经有了一个准备就绪的 ASP.NET Core Web API 项目。但是，它们都附带了一些我们的应用程序不需要的样板代码，因此我们将按照以下步骤进行清理：

![img/523701_1_En_6_Fig9_HTML.jpg](img/523701_1_En_6_Fig9_HTML.jpg)

MongoDB ASP.NET Core Web API 1.0 OAS 3 的截图。它包含一个路径和一段文字，显示“规范中未定义操作”。

图 6-9

项目中无控制器时 Swagger 页面的显示

1.  从项目根目录删除 `WeatherForecast.cs`。这是我们不需要的天气预报模型类。

2.  在 `Controllers` 文件夹中，删除 `WeatherForecastController.cs`。ASP.NET Core 中的控制器本质上是请求的处理程序，并为应用程序提供端点。我们将在后续章节中创建自己的控制器。

3.  运行应用程序以确保它仍能生成并运行。

    它应该会再次加载 Swagger 页面，但这次会显示类似于图 6-9 的内容，这仅仅意味着我们没有任何可供 Swagger 记录的端点。

## 总结

*   可以通过多种方式创建项目：CLI 或使用 Visual Studio 和 Rider 等 IDE。

*   使用哪种方式取决于个人偏好。

*   .NET Core Web API 项目的模板附带了一些有用的样板代码，可以让你立即启动并运行。

太好了！我们的基础项目已经准备就绪，可以在此基础上进行构建了。请加入我们的下一章，我们将添加 MongoDB NuGet 包，存储一些配置，并连接到我们的 Atlas 集群。