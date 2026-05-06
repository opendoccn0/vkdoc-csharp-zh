# TFS 报告工具与数据源

-   **工作项查询**：工作项查询易于创建，但仍是基于工作项数据生成实时报告的绝佳方式。
-   **Excel 敏捷工作簿**：Excel 工作簿随 TFS 2010 引入，是使用 Excel 工作簿作为共享报告源的绝佳示例。通常，特定角色的用户会使用它来确保后续操作的一致性。敏捷工作簿中的具体报告包括积压工作和迭代计划报告，随着新的敏捷 Web Access 的出现，这些报告已部分变得多余。
-   **Web Access 报告**：新的 Web Access 在团队主页上提供了一些关于速度和冲刺燃尽的优秀报告（如第 8 章关于敏捷报告的讨论）。我们可以为其他报告向 Web Access 页面添加自定义磁贴，但这必须作为自定义实现来完成。
-   **Excel 报告**：Excel 通常是与工作项查询配合使用的优秀工具，其分析能力和连接到数据仓库多维数据集的可能性使其非常适合临时分析和趋势分析。
-   **在 Microsoft Excel 中创建报告**：这是 Excel TFS 插件中的内置功能，我们可以使用它从平面列表工作项查询快速生成报告。
-   **SQL Server Report Builder**：Excel 是一个很好的工具，但当然它要求用户安装 Excel 才能查看报告。如果我们想要真正可访问的报告，我们需要转向 SQL Server Reporting Services 并创建自定义报告。SQL Server Report Builder 是迈向 Reporting Services 的第一步，它使最终用户无需了解开发工具即可创建强大的报告。它有其局限性，但这是一个很好的起点。
-   **SQL Server Report Designer**：最后一个选项是针对高级报告的全功能解决方案。要使用 Report Designer 创建报告，我们使用 Visual Studio 和 Business Intelligence Studio（BIDS）来设计报告。使用 BIDS，我们可以精确控制布局和数据源，从而允许我们在一个报告中合并来自所有 TFS 的数据。

接下来关于报告的问题是：我们应该使用哪个数据源来创建报告？表 32-1 显示了工具和数据源的组合。

**表 32-1.** TFS 报告工具与数据源的关系

| 报告工具 | 工作项查询 | 关系仓库 | OLAP 多维数据集 |
| --- | --- | --- | --- |
| Excel | 是 | 是 | 是 |
| Report Builder | 否 | 是 | 是 |
| Report Designer | 否 | 是 | 是 |

现在，让我们看看不同的工具，以及如何使用它们来创建自定义报告。

### 工作项查询

工作项查询可能很简单，但它们仍然是快速获取项目活动实时信息的强大方式。

在 Excel 中使用工作项查询非常适合以下场景：

-   管理产品积压工作
-   获取未解决错误的列表
-   分析工作项之间的关系

以下是一些示例。第一个是关于 Excel 中基本产品积压工作报告的示例。选择工作项查询。

![978143024143441_Fig32-05.jpg](img/9781430243441_Fig32-05.jpg)

**图 32-5.** 在 Excel 中打开工作项查询

接下来，根据需要添加列，并使用 Excel 过滤报告中的数据。

![9781430243441_Fig32-06.jpg](img/9781430243441_Fig32-06.jpg)

**图 32-6.** TFS 报告在 Excel 中

另一个示例是没有测试用例的已关闭产品积压工作项的报告。可以使用链接查询创建此报告，例如：

![9781430243441_Fig32-07.jpg](img/9781430243441_Fig32-07.jpg)

**图 32-7.** 在 TFS Web Access 中使用工作项查询报告链接

但这已经是工作项查询所能达到的详细程度。如果我们需要更多细节或其他 TFS 数据，我们需要在工具链中向上移动。

### Excel 报告

一旦掌握了多维数据集中的数据，针对 OLAP 多维数据集创建 Excel 报告就很容易了。Excel 的一大优点是它是探索多维数据集以熟悉数据的最佳工具。那么，还有什么比展示一个如何做到这一点的例子更好呢？让我们创建一个构建状态报告！

1.  打开 Excel，使用“数据”选项卡连接到 TFS Analysis Service 数据库（参见图 32-8）。

![9781430243441_Fig32-08.jpg](img/9781430243441_Fig32-08.jpg)

图 32-8. 将 Excel 连接到 Analysis Services

2.  根据需要输入凭据；我们在这里使用 Dave，因为他之前被添加为 `TfsWarehouseDataReader`（参见图 32-9）。

![9781430243441_Fig32-09.jpg](img/9781430243441_Fig32-09.jpg)

图 32-9. 将 Excel 连接到 Analysis Services，身份验证

3.  选择要报告的多维数据集或透视。我们需要几个方面的数据，所以让我们选择整个 Team System 多维数据集（参见图 32-10）。

![9781430243441_Fig32-10.jpg](img/9781430243441_Fig32-10.jpg)

图 32-10. 将 Excel 连接到 Analysis Services，选择数据库和多维数据集进行分析

4.  接下来，我们可以创建一个数据透视表和一个数据透视图。在这种情况下，我们想同时创建两者（参见图 32-11）。

![9781430243441_Fig32-11.jpg](img/9781430243441_Fig32-11.jpg)

图 32-11. 将 Excel 连接到 Analysis Services，选择如何查看数据

5.  现在，我们可以通过将字段列表中的字段添加到报告的四个区域来开始向报告添加字段（参见图 32-12）。

![9781430243441_Fig32-12.jpg](img/9781430243441_Fig32-12.jpg)

图 32-12. 使用 Excel 和 Analysis Services，添加字段

6.  通过将 `Project Path`、`Year-Week-Date` 和 `Build Flavor` 添加到报告筛选器，将 `Build Status` 添加到图例字段，将 `Date` 添加到轴字段，并将 `Build Details Count` 添加到值，我们得到了图 32-13 中的图表。而且，是的，您可以直接在图表中进行筛选以自定义报告内容！

![9781430243441_Fig32-13.jpg](img/9781430243441_Fig32-13.jpg)

图 32-13. 使用 Excel 和 Analysis Services，完成的数据透视图

7.  如果您对结果满意（当然应该满意），请将 Excel 电子表格保存在中心位置，以便其他人可以访问（团队的 SharePoint 站点将是一个很好的地方）。报告的用户需要有权访问 TFS 仓库才能运行数据访问查询。

### SQL Server Report Builder

SQL Server Report Builder 是一个面向业务用户的报告创作工具。它类似于我们在 Excel 中针对 Analysis Services OLAP 多维数据集创建报告的方式，但最终结果将是一个原生的 SQL Server 报告，团队中的任何人都可以访问，而无需安装 Excel 或拥有对报告数据的个人访问权限。

为了展示 Report Builder 的工作原理，我们将再次创建一个构建状态报告。

1.  从 [`www.microsoft.com/en-us/download/details.aspx?id=6116`](http://www.microsoft.com/en-us/download/details.aspx?id=6116) 下载并安装 SQL Server Report Builder 3.0。
2.  启动 Report Builder，并使用表或矩阵向导创建一个新报告。
3.  选择使用 SQL Server Analysis Services 创建新数据集，连接到托管 TFS analysis services 数据库的服务器（参见图 32-14）。

![9781430243441_Fig32-14.jpg](img/9781430243441_Fig32-14.jpg)

图 32-14. 使用 Report Builder，连接到数据源



4.  使用 OLAP 多维数据集设计一个查询。将 `Build Details Count` 度量值、`Build Status` 和 `Date` 维度添加到结果窗格。将 `Team Project Path` 层次结构添加到筛选器窗格，并筛选 `Expense Reporting` 项目。将 `Date Week-Month-Date` 层次结构添加到筛选器窗格，并筛选从一月到六月的日期范围（参见图 32-15）。

![9781430243441_Fig32-15.jpg](img/9781430243441_Fig32-15.jpg)

图 32-15. 使用报表生成器，添加数据字段

5.  在向导中将计数字段添加到详细信息窗格并完成该过程。删除生成的表格，并使用图表向导插入一个图表。选择新创建的数据集，添加一个柱形图，将 `Date` 字段添加到类别，将 `Build Details Count` 添加到值，将 `Build Status` 添加到系列（参见图 32-16）。

![9781430243441_Fig32-16.jpg](img/9781430243441_Fig32-16.jpg)

图 32-16. 使用报表生成器，将字段映射到区域

6.  完成向导并清理生成的布局。按下 `Run` 按钮预览报表（参见图 32-17）。

![9781430243441_Fig32-17.jpg](img/9781430243441_Fig32-17.jpg)

图 32-17. 使用报表生成器，完成的报表

7.  保存报表。生成的文件现在可以发布到 Reporting Service 门户。

## SQL Server 报表设计器

TFS 报表的终极解决方案是使用 SQL Server 报表设计器来开发自定义报表。使用 SQL Server 报表设计器，我们可以在报表背后创建高级逻辑，例如为报表创建任意数量的数据集，或使用自定义的 .NET 代码来转换数据以适应报表。其原理与之前的工具相同，但使用报表设计器时，我们还需要熟悉使用 Visual Studio 进行开发。

为了让您开始使用自定义 SQL Server 报表，我们将从头开始创建一个生成状态报表，并将其部署到 TFS SQL Server Reporting Services 门户。

1.  要创建自定义报表，我们首先需要安装 SQL Server Business Intelligence Studio（SQL Server 的一部分），并创建一个报表服务器项目（参见图 32-18）。将项目命名为 `TFS Reports`；通常，您会为所有自定义 TFS 报表创建一个项目。

![9781430243441_Fig32-18.jpg](img/9781430243441_Fig32-18.jpg)

图 32-18. 用于报表的新 Business Intelligence 项目

2.  接下来，我们需要为报表设置数据源。通过使用共享数据源，我们可以在 TFS 中的报表之间共享报表数据源。默认情况下，TFS 会添加以下数据源：

    *   `TFS2010ReportDS`。连接到关系型仓库数据库的数据源。
    *   `TFSOlapReportDS`。Analysis Services 数据库的数据源。

通过重用这些名称，我们的报表将来会更容易安装，并且不需要任何自定义数据库，这将使报表更易于维护。当然，如果您需要获取其他数据，您将为此目的创建一个特定的数据源。

在“常规”选项卡中，为数据源命名并设置连接。我们将连接到 Analysis Services 多维数据集以获取此报表的数据（参见图 32-19）。

![9781430243441_Fig32-19.jpg](img/9781430243441_Fig32-19.jpg)

图 32-19. 创建 Reporting Services 报表数据源

3.  接下来，我们可以向项目添加一个新报表。报表向导将引导您完成设置初始报表参数的过程（参见图 32-20）。

![9781430243441_Fig32-20.jpg](img/9781430243441_Fig32-20.jpg)

图 32-20. 创建新的 Reporting Services 报表，选择数据源

4.  接下来，我们使用查询生成器来选择为报表提取哪些数据。这与我们之前在报表生成器中创建报表时看到的步骤非常相似。将 `Build Details Count` 度量值、`Build Status` 和 `Date` 维度添加到结果窗格。将 `Team Project Path` 层次结构添加到筛选器窗格，并筛选 `Expense Reporting` 项目。将 `Date Week-Month-Date` 层次结构添加到筛选器窗格，并筛选从一月到六月的日期范围（参见图 32-21）。

![9781430243441_Fig32-21.jpg](img/9781430243441_Fig32-21.jpg)

图 32-21. 创建新的 Reporting Services 报表，查询设计器

5.  完成向导。我们想为此报表创建一个图表，因此这次创建的表格对我们来说没有用处。
6.  清理报表区域，删除报表表格并为图表腾出一些空间。使用工具箱向报表添加一个堆积条形图。通过将 `Date` 字段添加到类别，将 `Build Details Count` 添加到值，将 `Build Status` 添加到系列，将数据字段映射到图表（参见图 32-22）。

![9781430243441_Fig32-22.jpg](img/9781430243441_Fig32-22.jpg)

图 32-22. 创建新的 Reporting Services 报表，添加图表

7.  在开发过程中使用预览功能测试报表。只要数据源连接正确，您将在预览模式下获得实时数据。
8.  保存报表，您就可以将其部署到 Reporting Services 门户供您的团队使用了！

## 在 Reporting Services 中部署 SQL Server 报表

要在 Reporting Services 中部署报表，我们只需将 `report.rdl` 文件上传到 Reporting Service 门户，并根据报表要求配置报表参数。

导航到 Reporting Services 门户以及您要添加报表的项目。

![9781430243441_Fig32-23.jpg](img/9781430243441_Fig32-23.jpg)

图 32-23. 将 Reporting Services 报表上传到报表门户

接下来上传文件。现在需要为报表配置适当的数据源映射和参数。打开报表属性并完成配置，例如选择数据源，如图 32-24 所示。

![9781430243441_Fig32-24.jpg](img/9781430243441_Fig32-24.jpg)

图 32-24. 配置 Reporting Services 报表

配置完报表后，我们可以运行报表并验证其是否按预期工作（参见图 32-25）。

![9781430243441_Fig32-25.jpg](img/9781430243441_Fig32-25.jpg)

图 32-25. 运行 Reporting Services 报表

以上是创建 SQL Server Reporting Service 报表的基本步骤。当然，我们还可以对这些报表进行许多其他操作，包括创建嵌套报表、添加参数等，但从 TFS 数据仓库的角度来看，这些是您入门所需的内容。

### 总结

获取项目状态信息对大多数项目至关重要。通过尽早定义用于分析的指标，我们可以确保最终也能获得所需的报表。



## 第 33 章：在异构环境中工作

在本章中，我们探讨了`TFS`中的报表功能，并了解到有多种生成报表的选项。我们可以使用工作项查询快速提取当前活动状态。然后，可以将同一列表加载到`Excel`中，并利用`Excel`的图表和数据透视功能，将其转化为高级且吸引人的报表。我们还可以使用`Excel`从`TFS`数据仓库创建趋势报表。对于更高级的场景，我们可以使用`SQL Server Reporting Services`创建用于详细分析的报表，或从多个来源收集数据的报表。`SQL Server Reporting Services`还提供了其他功能，例如权限控制和报表自动调度。

![image](img/frontdot.jpg)

## 在异构环境中工作

组织使用不同的环境开发软件：有些应用程序或组件是用`Java`构建的，有些则是用`.NET`构建的。我们当前的一个客户需要同时在`Windows`和`Mac OSX`（`Windows`应用程序的`Java`版本）上支持其平台。这意味着该客户同时使用`Visual Studio`和`Eclipse`进行开发。

在异构环境中工作会带来困难。例如，我们如何在不同的开发环境之间共享工作项？当在不同的开发环境中工作时，我们如何共享有关项目进度的报表和统计数据？当然，我们可以使用 Web 访问，但从开发环境切换到 Web 访问会耗费时间。如果我们能像在`Visual Studio`中那样，直接从开发环境内部访问工作项和报表，那就更好了。

将有关源代码管理、生成、工作项等大部分信息集中在一个存储库中，将极大地改善异构环境中的`ALM`流程。这也使我们能够摆脱一些仅用于支持单一平台的应用程序，从而降低维护成本。让我们面对现实吧，仅仅因为有两个开发环境就维护两个源代码管理环境，需要花费时间和金钱来支持和维护。只使用一个环境更简单，也更经济高效。

### 什么是 Team Explorer Everywhere？

`Team Explorer Everywhere`（`TEE`）可以帮助我们解决在异构环境中可能遇到的问题。`TEE`使我们能够在`Eclipse`环境中访问`TFS`的大部分功能，无论我们使用`Windows`还是`Mac`作为开发平台。作者在`Mac OSX`上使用它从`Eclipse`内部访问`TFS`，效果非常好。

最初，一家名为`Teamprise`的公司开发了`TEE`。2009 年 11 月 9 日，`Microsoft`宣布收购`Teamprise`，其`Eclipse`插件将作为`Microsoft`产品进行开发。结果就是我们今天所说的`Team Explorer Everywhere`。

`TEE`为我们提供了一个单一的存储库，用于管理源代码、工作项跟踪、报表、统计信息和信息等。这极大地改善了`ALM`流程，并减少了维护多个支持不同开发环境的系统的需求。

### 关于许可的一点说明

2012 年 3 月，`Brian Harry`宣布（[`blogs.msdn.com/b/bharry/archive/2012/03/08/even-better-access-to-team-foundation-server.aspx`](http://blogs.msdn.com/b/bharry/archive/2012/03/08/even-better-access-to-team-foundation-server.aspx)），在 2012 年 3 月 8 日之前，`Team Explorer Everywhere`用户必须同时购买`客户端访问许可证`（`CAL`）和`Team Explorer Everywhere`软件。`Visual Studio Team Explorer`用户只需购买`CAL`，因为`Visual Studio Team Explorer`软件对于拥有访问`TFS`服务器许可证的用户来说一直是免费下载的。自 2012 年 3 月 8 日起，`Team Explorer Everywhere`也是如此。我们只需要一个`TFS`的`CAL`即可使用`TEE`。对于拥有混合开发环境的组织来说，这是个好消息。

根据`Harry`的说法，这一变化意味着，既然`Microsoft`已经取消了`TEE`的许可，它终于可以建立一个标准的`Eclipse`更新站点，使我们能够像更新其他`Eclipse`扩展一样，保持`Team Explorer Everywhere`的最新状态。

据`Harry`称，其他令人兴奋的场景包括：

*   无论我们是使用基于`Visual Studio`的`Team Explorer`，还是基于`Eclipse`的`Team Explorer Everywhere`，除了`CAL`之外，无需任何额外费用即可访问`TFS`。
*   如果我们使用`Team Foundation Server`“标准版”，我们可以使用基于`Visual Studio`的`Team Explorer`或基于`Eclipse`的`Team Explorer Everywhere`，无需额外购买。
*   `Team Foundation Server Express`允许最多五人的团队免费体验`TFS`的大部分功能。我们现在可以免费使用`TFS Express`以及`Team Explorer`和/或`Team Explorer Everywhere`。

对于某些组织来说，这些是真正的巨大优势，尤其是对于那些尚未将其`Eclipse`环境集成到`TFS`中的组织。现在他们无需单独购买`TEE`。

### Team Explorer Everywhere 中可用的功能

`Eclipse`用户可以通过`TEE`（[`msdn.microsoft.com/en-us/library/gg413271.aspx`](http://msdn.microsoft.com/en-us/library/gg413271.aspx)）使用`TFS`的大部分功能。这些功能包括团队项目、版本控制、团队生成和项目管理（包括工作项功能）。但是，某些功能（例如创建团队项目和设置权限的能力）无法通过`Eclipse`的`Team Foundation Server`插件使用。对于这些功能，我们必须使用`Visual Studio`中的`Team Explorer`。我们可以接受这些限制，但如果这些功能也能包含在内就更好了。

`TEE`内部不提供报表，因此我们需要使用 Web 访问来查看报表。

还有一个跨平台的命令行实用程序可供那些喜欢并使用命令提示符进行工作的人使用。该实用程序也适用于`UNIX`和`Linux`，扩展了`TFS`在异构环境中的使用。

### 在 Eclipse 中安装

按照以下步骤（[`www.microsoft.com/download/en/details.aspx?displaylang=en&id=28983`](http://www.microsoft.com/download/en/details.aspx?displaylang=en&id=28983)）在`Mac OSX`上的`Eclipse`环境中安装`Team Explorer Anywhere`（相同的步骤适用于`Windows Eclipse`版本）。

打开`Eclipse`。在`帮助`菜单上，单击`安装新软件`（图 33-1），将出现`安装`对话框。

![9781430243441_Fig33-01.jpg](img/9781430243441_Fig33-01.jpg)

图 33-1. 在 Eclipse 中安装新软件

*   单击`添加`（图 33-2），将出现`添加站点`对话框。
*   在`名称`中，输入`本地 Team Explorer 插件存档`。
*   单击`存档`。
*   指定存档文件（`TFSEclipsePlugin-UpdateSiteArchive-11.0.0-Beta.zip`）的位置，然后单击`打开`。

![9781430243441_Fig33-02.jpg](img/9781430243441_Fig33-02.jpg)

图 33-2. 安装对话框打开

单击`确定`。在`安装`对话框的功能列表中（图 33-3），选中与`Team Explorer Everywhere`对应的复选框。双击`下一步`。

![9781430243441_Fig33-03.jpg](img/9781430243441_Fig33-03.jpg)

图 33-3. 为 Eclipse 选择 Team Foundation Server 插件

如果您同意`Microsoft 软件许可条款`，请接受这些条款，然后单击`下一步`。

当提示时，您必须重新启动`Eclipse`（图 33-4）。

![9781430243441_Fig33-04.jpg](img/9781430243441_Fig33-04.jpg)

图 33-4. 安装后重启 Eclipse

### 连接到 TFS

当`Team Explorer Everywhere`安装完毕并且`Eclipse`重新启动后，就可以连接到`TFS`服务器了。



在 Java 项目中，右键点击项目并选择 `Team/Share Project`，即可创建与 TFS 服务器的连接。

![9781430243441_Fig33-05.jpg](img/9781430243441_Fig33-05.jpg)

图 33-5.  从 Eclipse 连接到 TFS

在下一个屏幕（图 33-6）中，您需要选择用于共享项目的存储库。选择 `Team Foundation Server`，然后点击 `Next`。

![image](img/sq.jpg) **注意** 共享项目仅表示您希望将代码存储在源代码管理存储库中。要使用 Team Explorer Everywhere 的功能，您需要执行这些操作。

![9781430243441_Fig33-06.jpg](img/9781430243441_Fig33-06.jpg)

图 33-6. 选择 Team Foundation Server

在继续之前，请查看并同意许可协议，然后输入 Team Foundation Server 的地址（图 33-7）。

![9781430243441_Fig33-07.jpg](img/9781430243441_Fig33-07.jpg)

图 33-7. 输入 TFS 服务器的名称或 URL

点击 `OK` 后，将显示 Team Foundation Server 的登录屏幕。登录完成后，点击 `Close`（图 33-8）。

![9781430243441_Fig33-08.jpg](img/9781430243441_Fig33-08.jpg)

图 33-8. 关闭对话框

现在，您将看到一个用于选择 TFS 集合和一个或多个团队项目的表单（图 33-9）。

![9781430243441_Fig33-09.jpg](img/9781430243441_Fig33-09.jpg)

图 33-9. 选择 TFS 集合和一个或多个团队项目

接下来，我们选择要用于项目的工作区。添加您自己的工作区，或者如果您想进行任何更改，请编辑默认工作区（图 33-10）。

![9781430243441_Fig33-10.jpg](img/9781430243441_Fig33-10.jpg)

图 33-10. 选择工作区

选择要用于存储源代码的团队项目（图 33-11），然后选择 `Next`。

![9781430243441_Fig33-11.jpg](img/9781430243441_Fig33-11.jpg)

图 33-11. 选择共享 Java 项目的位置

如果您对更改满意，请点击 `Finish` 将 Java 项目添加到 TFS。

### 从 Eclipse 使用 TEE

安装 TEE 后，我们可以从 Eclipse 中访问它（图 33-12）。让我们从签入本节开始时使用的源代码开始。

![9781430243441_Fig33-12.jpg](img/9781430243441_Fig33-12.jpg)

图 33-12. 使用 TE 在 Eclipse 中的源代码管理选项

从 `Pending changes` 菜单中，选择 `Check In`。这将触发签入过程，我们在 TEE 中将拥有与 Visual Studio 环境中相同的规则和策略。这意味着我们可以强制要求开发人员在跨平台环境中遵守我们所需的策略。在图 33-13 中点击 `Yes` 确认签入。

我们还可以看到，在安装 TEE 后，`Team` 菜单中多了几个选项（图 33-14）。

![9781430243441_Fig33-13.jpg](img/9781430243441_Fig33-13.jpg)

图 33-13. 查看挂起的更改并选择 Yes

但是 Team Explorer 本身在哪里呢？Team Explorer 默认不显示。您需要转到 `Window`、`Show View`、`Other...`，然后从下一个表单中选择 `Team Explorer`。

![9781430243441_Fig33-14.jpg](img/9781430243441_Fig33-14.jpg)

图 33-14. Team 菜单中提供了新选项

现在，您将在 Eclipse 中拥有 Team Explorer，就像在 Visual Studio 中一样（图 33-15），并且您可以访问工作项、生成等。

![9781430243441_Fig33-15.jpg](img/9781430243441_Fig33-15.jpg)

图 33-15. Eclipse 中的 Team Explorer

点击 `Work Items` 以访问工作项查询。在图 33-16 中，我们可以看到 `All Work` 查询返回的所有工作项。

![9781430243441_Fig33-16.jpg](img/9781430243441_Fig33-16.jpg)

图 33-16. 我们可以在 TEE 中访问工作项查询，就像在 Visual Studio Team Explorer 中一样

我们可以从 Eclipse 中打开一个工作项，它看起来与在 Visual Studio 中完全一样（图 33-17）。我们拥有相同的布局、相同的选项卡和相同的信息。

![9781430243441_Fig33-17.jpg](img/9781430243441_Fig33-17.jpg)

图 33-17. 在 Mac OSX 上的 Eclipse 中查看工作项

在 TEE 中，我们可以访问项目的一些重要设置（参见图 33-18），例如项目安全性、区域和迭代以及签入策略。

![9781430243441_Fig33-18.jpg](img/9781430243441_Fig33-18.jpg)

图 33-18. Eclipse 中 TTE 的项目设置

总而言之，我们可以从 Eclipse 环境中访问 TFS 最重要的功能。但是，如果要访问报告，则必须转到项目的 Web 访问页面。

## Ant 和 Maven 2 生成改进

以前，TEE 和 TFS 不支持 Ant 或 Maven 2 生成，这使得 ALM 过程有些缺陷。微软现在已经改变了这一点。Team Foundation Build Extensions ([`visualstudiogallery.msdn.microsoft.com/3e3b3492-d78a-4829-9657-fc1cadba4ccb`](http://visualstudiogallery.msdn.microsoft.com/3e3b3492-d78a-4829-9657-fc1cadba4ccb)) 提供了从 Team Foundation Server 2012 执行 Ant 或 Maven 2 生成的能力，并将生成结果以及任何关联的 JUnit 测试结果发布回 Team Foundation Server。这个非常有用的功能大大提高了异构环境中的可见性和可追溯性，有助于我们在混合开发组织中改进 ALM 过程。

一旦我们在必要的生成代理机器上安装了生成扩展，我们必须创建一个使用它们的生成定义。最简单的方法是使用 Team Explorer Everywhere 2012 创建生成定义。我们不会在本章中详细介绍具体细节；请查看第 26 章中关于发布的章节。

在与 Team Foundation Server 2012 通信时，基于 MSBuild 的 Ant 或 Maven 生成定义将使用 `UpgradeTemplate` 工作流过程来执行实际调用 Ant 或 Maven 的 `TFSBuild.proj` 脚本。这使得整个过程可以从 Eclipse 或命令行轻松编辑。

请注意，这些扩展不适用于早期版本的 TFS，但您可以在 [`visualstudiogallery.msdn.microsoft.com/2d7c8577-54b8-47ce-82a5-8649f579dcb6`](http://visualstudiogallery.msdn.microsoft.com/2d7c8577-54b8-47ce-82a5-8649f579dcb6) 找到适用于 TFS 2005–2010 的扩展。

### 总结

在本章中，我们了解了 Team Explorer Everywhere，这是一个 Microsoft 产品，使我们能够在 Windows 或 OSX 的 Eclipse 环境中访问 TFS 的功能，从而允许我们将 Java 开发人员纳入 TFS ALM 解决方案中。这对于拥有混合开发环境的组织非常有用。

在下一章中，我们将了解 Team Foundation Services，这是 TFS 在云中的实现。

## 第 34 章

![image](img/frontdot.jpg)

## 云中的 TFS



