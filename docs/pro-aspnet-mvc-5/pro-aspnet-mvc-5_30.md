# 部署

应用程序开发的最后一步，也是关键的一步，就是部署：让你的应用程序可供全世界使用。在本章中，我将向你展示如何准备和部署 SportsStore 应用程序。

部署 MVC 框架应用程序有多种不同的方式，并且部署目标也多种多样。你可以部署到本地运行和管理的、运行 Internet 信息服务 (IIS) 的 Windows Server 机器上；可以部署到为你管理服务器的远程托管服务上；或者，越来越多地，可以部署到云基础设施平台上，该平台可以按需配置和扩展你的应用程序，以无缝满足需求。

关于如何在本章中创建一个有用的部署示例，我经过了长时间的深思熟虑。我排除了向你展示如何直接部署到 IIS 的方式，因为服务器配置过程既漫长又复杂，而且大多数针对本地服务器的 MVC 框架开发者都依赖 IT 运维团队来执行配置和部署任务。我也排除了演示部署到托管公司的做法，因为每家托管公司都有自己定制的部署流程，没有哪一家公司能成为托管的标准。

因此，在某种程度上，我默认选择了演示部署到 Windows Azure，这是微软的云平台，并且它对 MVC 应用程序有很好的支持。我并不是说 Azure 适用于所有部署场景，但我喜欢它的工作方式，在本章中使用它可以让我专注于演示部署过程，而不是陷入 IIS 和 Windows 配置的泥潭。在我撰写本文时，Azure 提供 90 天免费试用（MSDN 订阅也包含 Azure），这意味着即使你不打算使用 Azure 来托管你的应用程序，也应该能够跟随本章的示例进行操作。

![image](img/sq.jpg) **警告** 我建议你在尝试将真实应用程序部署到生产环境之前，先使用测试应用程序和服务器练习部署。就像软件开发生命周期的其他方面一样，部署过程也能从测试中受益。我有一堆关于项目团队因过于仓促且测试不足的部署程序而毁掉正在运行的应用程序的恐怖故事。这并不是说 ASP.NET 的部署功能特别危险——它们并不危险——而是说，任何涉及正在运行且包含真实用户数据的应用程序的交互，都值得仔细思考和规划。

部署 Web 应用程序曾经是一个繁琐且容易出错的过程，但微软在改进 Visual Studio 中的部署工具方面投入了大量精力。因此，即使你需要部署到不同类型的基础设施，你也会发现 Visual Studio 能够为你完成很多繁重的工作。

## 准备 Windows Azure


在使用 Azure 之前，您需要先创建一个账户，可以通过访问 [www.windowsazure.com](http://www.windowsazure.com) 来完成。在撰写本文时，微软提供免费试用账户，并且 MSDN 订阅包中包含 Azure 服务。创建账户后，您可以访问 [`manage.windowsazure.com`](http://manage.windowsazure.com) 并提供凭据来管理 Azure 服务。首次登录时，您将看到如图 13-1 所示的概览视图。

![9781430265290_Fig13-01.jpg](img/9781430265290_Fig13-01.jpg)

图 13-1. Azure 门户

## 创建网站和数据库

首先，我将创建一个新的网站和数据库服务，这是 Azure 提供的两项云服务。点击门户窗口左下角的大加号，然后依次选择“计算”![image](img/arrow.jpg)“网站”![image](img/arrow.jpg)“自定义创建”。您将看到如图 13-2 所示的表单。

![9781430265290_Fig13-02.jpg](img/9781430265290_Fig13-02.jpg)

图 13-2. 创建新的网站和数据库

我需要为应用程序选择一个 URL。对于免费的 Azure 服务，我只能使用 `azurewebsites.net` 域名下的名称。我选择了 `mvc5sportsstore` 这个名称，但您必须自己选择一个名称，因为每个 Azure 网站都需要唯一的名称。

选择您希望应用程序部署到的区域，并确保在“数据库”字段中选中了“创建新的 SQL 数据库”选项。（Azure 也可以使用 `MySql`，但 SportsStore 应用程序并未配置使用该数据库，因此我需要选择能提供 SQL Server 数据库的选项。）

将“数据库连接字符串名称”字段设置为 `EFDbContext`。这是 SportsStore 应用程序用于从 `Web.config` 文件获取数据库连接的名称，通过在 Azure 服务中使用此名称，可以确保应用程序代码在部署时无需修改即可正常运行。

填写完表单后，点击箭头按钮进入如图 13-3 所示的表单。

![9781430265290_Fig13-03.jpg](img/9781430265290_Fig13-03.jpg)

图 13-3. 配置数据库

为数据库设置一个名称。我使用了 `mvc5sportsstore_db`，这样就能清楚地知道该数据库对应的是哪个应用程序。在“服务器”字段中选择“新建 SQL 数据服务器”选项，然后输入登录名和密码。我指定了名称 `sportsstore`，并按照表单的指导选择了包含大小写字母和数字的密码。请记下您使用的用户名和密码，因为下一节中会用到。点击勾选按钮完成设置过程。Azure 将创建新的网站和数据库服务，这可能需要几分钟时间。设置完成后，您将返回概览页面，并看到“网站”和“SQL 数据库”类别各显示一个项目，如图 13-4 所示。

![9781430265290_Fig13-04.jpg](img/9781430265290_Fig13-04.jpg)

图 13-4. 创建带数据库的网站的效果

## 准备数据库以进行远程管理

下一步是配置 Azure 数据库，使其包含与我在第 7 章中使用的相同的架构和数据。点击 Azure 概览页面中的“SQL 数据库”链接，然后点击“SQL 数据库”表格中出现的条目。（如果您按照我的示例操作，数据库将名为 `mvc5sportsstore_db`。）

门户将显示数据库的详细信息以及各种配置和管理选项。点击页面“设计数据库”部分中的“为此地址设置 Windows Azure 防火墙规则”链接。您将看到一条消息，提示您的当前 IP 地址（即您工作站的 IP 地址）不在防火墙规则中。点击“是”按钮，如图 13-5 所示。

![9781430265290_Fig13-05.jpg](img/9781430265290_Fig13-05.jpg)

图 13-5. 将工作站 IP 地址添加到 Azure 防火墙规则

![image](img/sq.jpg) **警告** Visual Studio 支持将数据库与应用程序一起部署。我建议不要使用此功能，因为一个不经意的菜单选择就很容易清除您的真实应用程序数据。请始终单独更新数据库，并在更新前进行彻底测试。

## 创建架构

下一步是为数据库创建架构。点击“连接到数据库”部分中的“设计 SQL 数据库”链接。输入数据库名称（`mvc5sportsstore_db`）、用户名（`sportsstore`）以及创建数据库时定义的密码，然后点击“登录”按钮，如图 13-6 所示。

![9781430265290_Fig13-06.jpg](img/9781430265290_Fig13-06.jpg)

图 13-6. 连接到数据库

![image](img/sq.jpg) **提示** 管理数据库需要 Silverlight，您可能需要在浏览器中安装它才能继续操作。

在窗口顶部，您会看到一个“新建查询”按钮。点击该按钮，会出现一个文本区域，您可以在其中输入 SQL 命令。我将在此处提供用于创建所需数据库表的 SQL 命令。

### 获取架构命令

我可以从 Visual Studio 获取所需的 SQL 语句。打开“服务器资源管理器”窗口，展开其中的项目，直到找到开发版 SportsStore 应用程序中 `Products` 表的条目。右键点击 `Products` 表，选择“打开表定义”。将打开表架构编辑器。在 `T-SQL` 选项卡中，您将看到如清单 13-1 所示的 SQL。

**清单 13-1**. 创建 Products 表的语句

```
CREATE TABLE [dbo].[Products] (
    [ProductID]     INT             IDENTITY (1, 1) NOT NULL,
    [Name]          NVARCHAR (100)  NOT NULL,
    [Description]   NVARCHAR (500)  NOT NULL,
    [Category]      NVARCHAR (50)   NOT NULL,
    [Price]         DECIMAL (16, 2) NOT NULL,
    [ImageData]     VARBINARY (MAX) NULL,
    [ImageMimeType] VARCHAR (50)    NULL,
    PRIMARY KEY CLUSTERED ([ProductID] ASC)
);
```

从 Visual Studio 复制 SQL，粘贴到浏览器中的文本区域，然后点击浏览器窗口顶部的“运行”按钮。片刻之后，您将看到消息“命令已成功完成”，这表明 Azure 数据库包含一个 `Product` 数据库，其架构与我在 SportsStore 应用程序中定义的相同。

## 添加表数据

现在我已经创建了表，可以用第 7 章中使用的产品数据来填充它。返回“数据库资源管理器”窗口中的 `Products` 条目，右键点击，从弹出菜单中选择“显示表数据”。您会在打开的窗口顶部找到一个“脚本”按钮，如图 13-7 所示。

![9781430265290_Fig13-07.jpg](img/9781430265290_Fig13-07.jpg)

图 13-7. 表数据显示中的脚本按钮

将打开一个新窗口，其中包含另一条 SQL 语句，如清单 13-2 所示。

**清单 13-2**. 向 Products 表添加数据的 SQL 语句



```sql
SET IDENTITY_INSERT [dbo].[Products] ON
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price], [ImageMimeType]) VALUES (1, N'Kayak', N'A boat for one person', N'Watersports', CAST(275.00 AS Decimal(16, 2)), NULL)
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price], [ImageMimeType]) VALUES (4, N'Lifejacket', N'Protective and fashionable', N'Watersports', CAST(48.95 AS Decimal(16, 2)), NULL)
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price], [ImageMimeType]) VALUES (5, N'Soccer Ball', N'FIFA-approved size and weight', N'Soccer', CAST(19.50 AS Decimal(16, 2)), NULL)
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price], [ImageMimeType]) VALUES (6, N'Corner Flags', N'Give your playing field a professional touch', N'Soccer', CAST(34.95 AS Decimal(16, 2)), NULL)
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price], [ImageMimeType]) VALUES (7, N'Stadium', N'Flat-packed 35,000-seat stadium', N'Soccer', CAST(79500.00 AS Decimal(16, 2)), NULL)
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price], [ImageMimeType]) VALUES (8, N'Thinking Cap', N'Improve your brain efficiency by 75%', N'Chess', CAST(16.00 AS Decimal(16, 2)), N'image/jpeg')
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price], [ImageMimeType]) VALUES (9, N'Unsteady Chair', N'Secretly give your opponent a disadvantage', N'Chess', CAST(29.95 AS Decimal(16, 2)), NULL)
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price], [ImageMimeType]) VALUES (10, N'Human Chess Board', N'A fun game for the family', N'Chess', CAST(75.00 AS Decimal(16, 2)), NULL)
INSERT INTO [dbo].[Products] ([ProductID], [Name], [Description], [Category], [Price], [ImageMimeType]) VALUES (11, N'Bling-Bling King', N'Gold-plated, diamond-studded King', N'Chess', CAST(1200.00 AS Decimal(16, 2)), NULL)
SET IDENTITY_INSERT [dbo].[Products] OFF
```

清除 Azure 浏览器窗口中的文本区域，并将列表中显示的 SQL 粘贴到该位置。点击 `Run` 按钮。脚本将被执行，并将数据添加到表中。

## 部署应用程序

现在设置已完成，部署应用程序很简单。返回 Azure 主门户，点击 `Web Sites` 按钮。点击 `mvc5sportsstore` 网站以打开仪表板页面，然后在 `Publish your app` 部分点击 `Download the publish profile` 链接。将此文件保存在一个显眼的位置。

对于我的 Azure 服务，该文件名为 `mvc5sportsstore.azurewebsites.net.PublishSettings`，我将其保存到了桌面。此文件包含 Visual Studio 将应用程序发布到 Azure 基础设施所需的详细信息。

返回 Visual Studio，在 `Solution Explorer` 中右键点击 `SportsStore.WebUI` 项目，然后从弹出菜单中选择 `Publish`。您将看到 `Publish Web` 对话框窗口，如图 13-8 所示。

![9781430265290_Fig13-08.jpg](img/9781430265290_Fig13-08.jpg)

图 13-8. 发布 Web 对话框

点击 `Import` 按钮，找到您从 Azure 门户下载的文件。Visual Studio 将处理该文件并显示您的 Azure 服务配置详情，如图 13-9 所示。您的详细信息将反映您为网站选择的名称。

![9781430265290_Fig13-09.jpg](img/9781430265290_Fig13-09.jpg)

图 13-9. 应用程序将部署到的 Azure 服务的详细信息

无需更改显示的任何值。点击 `Next` 按钮进入部署过程的下一阶段，您可以在图 13-10 中看到该阶段。

![9781430265290_Fig13-10.jpg](img/9781430265290_Fig13-10.jpg)



图 13-10. 已部署应用程序的设置

你可以选择部署时使用的配置。通常会是 `Release`，但如果你打算在 Azure 基础设施上测试应用程序，并希望使用编译器和应用程序包的调试设置，也可以选择 `Debug`。

此过程的另一部分是配置数据库连接。Visual Studio 让你有机会在项目中定义的数据库连接与 Azure 网站关联的数据库之间创建映射。我的 `Web.config` 文件只包含一组详细信息，而且由于我只创建了一个 Azure 数据库，因此下拉列表中只有一个条目可供选择。如果你的应用程序中有多个数据库，则应确保选择了正确的 Azure 数据库。

点击 `Next` 按钮预览部署效果，如图图 13-11 所示。当你点击 `Start Preview` 按钮时，Visual Studio 会遍历部署过程，但并不会实际将文件发送到服务器。如果你正在升级一个已部署的应用程序，这可以作为一个有用的检查，确保你只替换了预期的文件。

![9781430265290_Fig13-11.jpg](img/9781430265290_Fig13-11.jpg)

图 13-11. “发布 Web”对话框的“预览”部分

这是我第一次部署此应用程序，因此项目中的所有文件都会出现在预览窗口中，如图图 13-12 所示。请注意，每个文件旁边都有一个复选框。你可以阻止部署单个文件，但执行此操作时应小心谨慎。在这方面我相当保守，我宁愿部署不需要的文件，也不愿忘记部署需要的文件。

![9781430265290_Fig13-12.jpg](img/9781430265290_Fig13-12.jpg)

图 13-12. 预览部署更改

点击 `Publish` 按钮将你的应用程序部署到 Azure 平台。`Publish Web` 对话框窗口将关闭，你可以在 Visual Studio 的 `Output` 窗口中看到部署进度的详细信息，如图图 13-13 所示。

![9781430265290_Fig13-13.jpg](img/9781430265290_Fig13-13.jpg)

图 13-13. 将应用程序部署到 Azure 平台

部署应用程序可能需要几分钟时间，但之后过程就完成了。Visual Studio 会打开一个浏览器窗口，导航到你的 Azure 网站的 URL。对我来说，这个 URL 是 [`mvc5sportsstore.azurewebsites.net`](http://mvc5sportsstore.azurewebsites.net)，如图图 13-14 所示。

![9781430265290_Fig13-14.jpg](img/9781430265290_Fig13-14.jpg)

图 13-14. 在 Windows Azure 平台上运行的 SportsStore 应用程序

## 总结

在本章中，我向你展示了如何将 MVC 框架部署到 Windows Azure 平台。部署应用程序有许多不同的方式，也有许多不同的平台可供选择，但我在本章中向你展示的过程代表了你可以预期的情况，即使你不使用 Azure 也是如此。

至此，SportsStore 应用程序和本书的这一部分就结束了。在第二部分中，我将开始深入探讨细节，向你展示我用来创建应用程序的功能是如何深入工作的。

