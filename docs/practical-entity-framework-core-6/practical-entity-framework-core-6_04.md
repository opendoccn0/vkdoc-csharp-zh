# 2. 使用现有数据库

在本章中，我们将探讨当项目中已有现有数据库时，如何启动并运行 Entity Framework。我们将在章节末尾通过一个活动，使用 .Net 6 对 EFCore5 中的现有数据库进行反向工程。

## 反向工程或称数据库优先

当使用现有数据库时，我们有很多选择，如何完成此任务取决于我们使用的技术。如果我们在 .Net Framework 中使用 *EF6*，则需要采用数据库优先的操作方式。由于我们在 .Net 6 中使用 Entity Framework (*EFCore5*)，因此需要执行反向工程操作。

在深入探讨具体做法之前，我们应先讨论为什么这样做。此外，还应了解这种反向工程方法的一些优缺点。

### 我们为何要以这种方式处理 Entity Framework？

有时，应用程序需要针对一个已存在的数据库进行开发。在这种情况下，该数据库可能已有多年历史，并且结构相当复杂。从头开始通常不可行，因为所需的工作量之大，即使是顶尖的开发团队也难以承受。然而，在这种情况下，启动新项目也是可取的——例如将单体架构拆分为无服务器或混合无服务器方案，或者为特定的应用程序创建新的访问层。

与其费时费力地将新代码塞进旧系统中，出于效率和安全性的考虑，往往更倾向于构建新的解决方案。当数据库已经成熟，而所需的应用是全新的时，采用“数据库优先”或“反向工程”的方法就是合理的。

另一种非常适用此方法的场景是：开始通过公共或私有 API 暴露部分数据。与其创建新数据库并将旧数据迁移过去，不如直接利用现有数据库来构建新 API，这样效率更高，出错几率也更低。

### 反向工程解决方案

这种方法的一大好处是，现有工具可以让我们非常快速地生成与数据库交互所需的代码。坏消息是，正如我们将在本章中看到的，这些代码的灵活性较差。总而言之，采用反向工程方法意味着：每当应用程序需要与之交互的数据库对象发生更改时，都必须重新生成代码。需要添加一个列？你需要通过正式渠道在数据库中添加它，然后重新生成数据库上下文。使用反向工程方法的另一个缺点是，你的数据库代码通常不会存储在代码仓库中。虽然你会为反向工程操作中包含的对象生成模型，但实际创建数据库对象的脚本往往不在仓库中。此外，也没有对象及其在数据库中状态的历史记录用于版本控制。当试图恢复到之前的补丁，但又需要数据库架构处于该版本发布时的状态时，这会变得棘手。

### 保持一切同步

关于这种方法，最后还有几点思考。在旧版本的 `EF6` 中，我们通常会有一个 `EDMX` 文件，它是数据库的概念模型。这个 `EDMX` 文件是一个巨大的 `XML` 文件。如果你曾经在多人开发时，因为涉及大型 `XML` 文件而需要在 `GIT`、`Subversion` 或 `TFS` 中进行代码合并，你不需要我告诉你那是一种多么糟糕的处境（每次更改都会产生巨大的合并冲突）。

因此，在采用数据库优先的 `EF6` 方法中创建数据库更改，需要团队成员进行大量协调。此外，即使团队有一个良好的数据库架构变更流程，你很可能仍然需要某种工具或其他方式来跟踪数据库的历史、更改、脚本以及其他重要细节。

对于采用 `EFCore6` 反向工程数据库的方法，会出现一些类似的问题，但不再有巨大的底层 XML 文件，这算是一个立竿见影的进步。使用这种方法进行更改时，需要更新模型，所有团队成员都必须确保同步这些更新，以避免将来的合并冲突。团队还需要继续管理开发者如何使其本地数据库副本映射到生产或测试数据库架构。

### 与现有数据库交互

现在我们已经较好地理解了为什么要采用数据库优先或反向工程的方法来开发应用程序，接下来让我们花时间完成一个练习，看看如何在 `.Net 6` 中使用 `EFCore5` 的反向工程解决方案。

## 活动 2-0：使用现有数据库

在本节中，你将动手配置一个已存在的数据库。除了启动并运行数据库之外，你还需要安装 SQL Server 和 SSMS，以便在 .Net 和 Entity Framework 代码之外在本地与数据库进行交互。

要完成此活动，你需要安装一个版本的 Visual Studio、一个可正常工作的本地 *SQL Express* 或 *SQL Server Developer* 版本（推荐使用 Developer 版），以及 *Microsoft SQL Server Management Studio*。此外，你还需要一份现有 *AdventureWorks* 数据库的备份副本。

### 任务 1：前提条件

在第一个任务中，你将通过完成两个子任务来确保你的系统已准备好使用 Entity Framework：确认你的机器上已安装 *SQL Server Developer* 版本和 *SQL Server Management Studio (SSMS)*。

#### 任务 1-1：前提条件 – SQL Server Developer 版（或 SQL Express）

本活动将使用推荐的配置，即利用 *SQL Server 2019 Developer* 版本，下载地址：[`www.microsoft.com/en-us/sql-server/sql-server-downloads`](http://www.microsoft.com/en-us/sql-server/sql-server-downloads)。

为清晰起见，图 [2-1] 显示了 *SQL Server Developer* 安装页面上的“下载”按钮。你应该使用阅读本书时最新的 SQL Server Developer 版本。另外，如果你在安装过程中不确定如何操作，只需使用基本安装选项和默认设置即可。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig1_HTML.jpg](img/491632_2_En_2_Fig1_HTML.jpg)

**图 2-1**  
显示的是在线找到的 SQL Server Developer 下载按钮

如果你的空间不足以安装 Developer 版，或者你的机器性能有限，可以使用 Express 版。如果这样做，请注意你的连接字符串将与本文其余部分显示的略有不同。

另外需要说明的是，本书主要在 Windows 机器上进行开发，因此我在使用默认版本的软件时没有任何问题。如果你在 Linux 或 Mac 上运行，则可能需要额外的步骤来安装 SQL Server，其中可能包括安装到容器中。网上有大量资源介绍如何操作，包括前面同一链接中下载链接下方的说明。为清晰起见，这些链接如图 [2-2] 所示。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig2_HTML.jpg](img/491632_2_En_2_Fig2_HTML.jpg)

**图 2-2**  
在非 Windows 机器上安装 SQL Server 软件的附加选项可以在原始下载链接下方找到，图中展示了这些链接和图像

#### 任务 1-2：前提条件 – SQL Server Management Studio (SSMS)

为了在本地与 SQL Server 2019 进行交互，目前 SSMS 的最新版本是 18.9.1，下载地址：[`https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver15`](https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms%253Fview%253Dsql-server-ver15)。图 [2-3] 显示了下载页面和链接。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig3_HTML.jpg](img/491632_2_En_2_Fig3_HTML.jpg)

**图 2-3**  
SSMS 工具是与代码之外的数据库服务器交互所必需的。图中清晰展示了 SSMS 下载链接

### 任务 2：下载最新版 AdventureWorks 数据库的备份文件并还原到本机

Microsoft 提供了一个免费数据库，供学习或使用 SQL 产品时使用。该数据库名为 `AdventureWorks`，可从以下链接获取：[`https://docs.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver15&tabs=ssms`](https://docs.microsoft.com/en-us/sql/samples/adventureworks-install-configure%253Fview%253Dsql-server-ver15%2526tabs%253Dssms)。无论你打算为本练习使用哪个版本的 Entity Framework，本任务中下载并还原数据库的两个子任务都是相同的。完成数据库还原后，你可以继续执行活动 2-1。

#### 任务 2-1：下载最新版 AdventureWorks 数据库

在开始之前，需要注意：我是在一台全新的机器上运行的。如果你当前已安装 SQL Server 且之前还原过 `AdventureWorks`，则需要评估应采取何种操作。为了确保你拥有相同版本的 `AdventureWorks`（该版本确实会不时更新），你可能希望直接安装最新版本并使用新名称（例如 `AdventureWorks2019` 或 `AdventureWorks2`）。尽管你可以同时安装 SQL Server 的多个实例（如 Developer 和 Express），但你的机器可能没有足够的空间同时存放两者。本书使用 Developer 版本，但你也可以轻松使用 SQLExpress。主要区别在于连接字符串：对于 Developer 版本，连接字符串中的服务器为 `localhost`；而 SQLExpress 通常使用 `.\SQLExpress` 作为服务器。

当你准备好 SQL Server 并确定了还原数据库的计划后，请先将最新的 `AdventureWorksXXXX.bak` 文件（例如 `AdventureWorks2019.bak`）下载到本地计算机。为了清晰起见，图 2-4 显示了 Microsoft 网站上的下载页面。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig4_HTML.jpg](img/491632_2_En_2_Fig4_HTML.jpg)

图 2-4

下载最新版 AdventureWorks 数据库

本书中的示例将使用 `AdventureWorks` 的 OLTP 版本。你可能也能使用轻量级（LT）版本完成所有任务，但这未经测试。如果出于节省空间的需要，你可以尝试使用下载的 LT 版本，但后续练习中可能需要自行做一些调整。

下载完成后，即可继续执行还原任务。

#### 任务 2-2：将 AdventureWorks 数据库还原到本地 SQL 实例

下载备份文件后，需要将其还原到本地 `SQL Server Developer` 或 `SQL Express` 实例（你应该在前一个任务中已安装其中之一）。

如图 2-5 所示，连接到 SSMS 中的数据库。注意，SQL Server Developer 版本将本地数据库服务器引用为 `localhost`。如果你使用的是 `SQLExpress`，则可能需要根据 `SQL Express` 版本的安装方式，在连接字符串中将服务器引用为 `.\SQLEXPRESS` 或类似形式。无论哪种情况，都应使用 Windows 身份验证作为身份验证方法。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig5_HTML.jpg](img/491632_2_En_2_Fig5_HTML.jpg)

图 2-5

通过 SSMS 连接到 SQL Server

连接后，右键单击本地服务器名称下的 *Databases* 文件夹，然后选择 *Restore Database*。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig6_HTML.jpg](img/491632_2_En_2_Fig6_HTML.jpg)

图 2-6

在 SQL Server Management Studio 中选择“还原数据库”：如图 2-6 所示，右键单击对象资源管理器中的“Databases”文件夹

选择 *Restore Database* 后，将弹出如图 2-7 所示的还原对话框。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig7_HTML.jpg](img/491632_2_En_2_Fig7_HTML.jpg)

图 2-7

“还原数据库”对话框

打开“还原数据库”对话框后，选择 *Device*，然后单击带有三个点的按钮，这将弹出一个名为 *Select backup devices* 的对话框。在此对话框中，选择 *Add*，然后注意图 2-8 中显示的备份文件默认位置。选择“Backup File location”中的文本并将其复制到剪贴板。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig8_HTML.jpg](img/491632_2_En_2_Fig8_HTML.jpg)

图 2-8

在“选择备份设备 — 添加”对话框中找到备份位置

将下载的备份文件移动到在图 2-8 的 *Locate Backup File* 对话框中找到的备份位置。

你可以直接从对话框复制该路径，然后在新的文件资源管理器中打开该路径，也可以记下 *Locate Backup File* 对话框左半部分目录树中的目录位置。

取消 *Locate Backup File* 对话框，将备份文件复制到正确路径，然后再次选择 *Add*。此时你应该看到如图 2-9 所示的结果。现在，由于备份文件位于默认位置，它应该出现在窗口中供选择作为备份源文件。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig9_HTML.jpg](img/491632_2_En_2_Fig9_HTML.jpg)

图 2-9

备份文件放入默认备份文件夹后，在对话框中显示出来。该文件已被选中，只需按一下按钮即可恢复

现在文件已放置在正确位置，选中该文件，然后按 *OK* 按钮，再在 *Select Backup Devices* 对话框上按 *OK*。这将为还原对话框填入信息，此时即可还原数据库。

在还原之前，让我们快速查看一下是否有任何需要更改的地方。先看图 2-10。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig10_HTML.jpg](img/491632_2_En_2_Fig10_HTML.jpg)

图 2-10

AdventureWorks 备份文件已加载，可供执行还原操作


最重要的是，请注意您可以在“数据库”对话框中更改数据库名称（见图 2-11）。例如，此处我将从数据库名称中删除年份 `2019`。此外，您还可以使用左上角“选择页面”对话框中的“`文件`”和“`选项`”选项卡来更改默认文件位置和其他选项。我将保留这两个选项卡中的所有默认设置（自动设置），因此我唯一更改的是年份。您可以根据自己的需要保留或更改年份。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig11_HTML.jpg](img/491632_2_En_2_Fig11_HTML.jpg)

**图 2-11**

还原前更改数据库名称

当您选好所有选项并将数据库名称设置为所需名称后，选择“`确定`”以还原数据库。图 2-12 显示了正在进行的还原进度。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig12_HTML.jpg](img/491632_2_En_2_Fig12_HTML.jpg)

**图 2-12**

正在还原 `AdventureWorks` 数据库操作

还原完成后，将出现一个确认对话框（图 2-13）。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig13_HTML.jpg](img/491632_2_En_2_Fig13_HTML.jpg)

**图 2-13**

`AdventureWorks` 数据库还原操作已完成

然后，您可以在 `SSMS` 中轻松浏览数据库及其现有的表和其他结构。您的数据库应该类似于图 2-14 所示。如果由于某种原因您的数据库没有显示，请尝试右键单击 `Databases` 并选择 `Refresh`。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig14_HTML.jpg](img/491632_2_En_2_Fig14_HTML.jpg)

**图 2-14**

在 `SSMS` 中查看 `AdventureWorks` 数据库，可以看到大量表，并假设这些表中已正确填充数据

现在，您已经完成了接下来进行反向工程数据库活动所需的前期任务。

## 活动 2-1：使用 `EFCore5` 对现有数据库进行反向工程

在本活动中，您将使用之前还原的 `AdventureWorks` 数据库，对现有数据库进行反向工程，以便在 `EFCore5` 中使用。

### 任务 1：使用新项目创建解决方案并引用 `DBLibrary` 项目

在本任务的第一个步骤中，您将首先创建一个项目和解决方案，然后引用上一章活动 1-1 中创建的库。如果您没有完成上一章的活动，可以选择返回去完成，或者下载并使用本活动的最终文件。

#### 步骤 1：创建项目和解决方案

在第一个步骤中，要开始本活动，您将创建一个简单的 C# 控制台应用程序，它将是您的启动项目。打开 Visual Studio，使用“`Create a new project`”对话框在 `.Net Core` 中创建一个新的 C# 控制台应用程序。请参考图 2-15 以获得清晰说明。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig15_HTML.jpg](img/491632_2_En_2_Fig15_HTML.jpg)

**图 2-15**

在 `.Net Core` 中创建新的控制台项目

当“`Configure your new project`”对话框出现时，将项目命名为 `EFCore_Activity0201`。为项目选择一个合适的位置，例如 `C:\<client>\Projects`。在我的例子中，我将所有代码放在 `C:\APressEntityFramework\Code` 文件夹中。参见图 2-16，并用它来指导您输入正确的信息。准备就绪后，点击“Create”按钮。确保不要勾选“将解决方案放在同一目录中”的选项。通常最佳实践是将解决方案放在其自己的目录中，并将项目放在与特定项目关联的文件夹中。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig16_HTML.jpg](img/491632_2_En_2_Fig16_HTML.jpg)

**图 2-16**

配置新项目

当提示时，选择 `.NET 6.0` 作为“`Target Framework`”。如果没有提示，您可以在创建项目后设置其属性，以确保使用 `.NET 6.0` 作为框架版本（参见任务 2：确保 .Net 6…）。选择 `.NET 6.0` 作为“`Target Framework`”后，点击“`Create`”按钮。

点击“`Create`”将生成一个新的控制台项目，其中包含一个默认的启动类 `Program.cs`。项目和解决方案将具有相同的名称，但它们各自的文件将相互隔离，存放在硬盘上不同的文件夹中。图 2-17 显示了刚刚创建的默认启动项目。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig17_HTML.jpg](img/491632_2_En_2_Fig17_HTML.jpg)

**图 2-17**

`EFCore_Activity0201` 项目已创建，准备运行

#### 步骤 2：将 `EFCore_DbLibrary` 项目复制到本地文件夹

在此步骤中，您将准备好文件，以便最终在新项目中利用数据库库代码。如前所述，您可以使用活动 1-1 中的文件，或者直接使用本活动的起始文件。如果您使用起始文件，请确保下载它们并将其解压到本地文件夹，以便在本步骤的下一部分中使用。

您将在下一章中重用此代码库。因此，本步骤的下一部分将要求您将项目文件夹复制到新位置。

找到包含 `EFCore_DbLibrary` 项目文件的文件夹（从起始文件中提取，或者来自您之前在活动 1-1 中的工作）。另外，打开一个新的文件资源管理器窗口，定位到包含活动 2 项目解决方案的文件夹。将两个窗口并排放置，如图 2-18 所示，使一个窗口包含原始的 `EFCore_DbLibrary` 项目，另一个窗口是您的新项目文件夹，其中显示了解决方案（如果看不到如图所示的精确文件和文件夹，请不要担心，只要您有 `EFCore_DbLibrary.csproj` 文件即可）。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig18_HTML.jpg](img/491632_2_En_2_Fig18_HTML.jpg)

**图 2-18**

两个文件夹都在文件资源管理器中打开，便于将正确的项目文件复制到正确的位置

在 `EFCore_Activity0201` 文件夹中，从活动 1 复制原始项目，或者创建一个名为 `EFCore5_DbLibrary` 的文件夹，并将起始文件添加到该新文件夹中。为清晰起见，图 2-19 显示了复制后的文件夹。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig19_HTML.jpg](img/491632_2_En_2_Fig19_HTML.jpg)

**图 2-19**

创建新文件夹并将原始项目文件复制到新文件夹中

通常情况下，您不会费心复制文件夹并将其放在同一个解决方案文件夹中，而是将库保留在根代码文件夹中，并从该位置引用它。但是，本活动将使用此库，并且它将在另一个活动中再次使用，因此制作副本以避免冲突是合理的选择。直接引用现有库的常规方法将在未来的活动中使用。


#### 步骤 3：引用用于与数据库交互的代码库

在任务 1 的最后一步中，你将把刚刚复制的项目引用到本任务步骤 1 中创建的新控制台项目中。

返回打开着控制台项目 `EFCore_Activity0201` 的 Visual Studio。右键单击解决方案，选择 `添加` ➤ `现有项目`，如图 2-20 所示。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig20_HTML.jpg](img/491632_2_En_2_Fig20_HTML.jpg)

图 2-20

将现有项目添加到当前解决方案

使用“添加现有项目”对话框，浏览到你刚刚复制到当前解决方案文件夹下 `EFCore_DbLibrary` 文件夹中的 `EFCore_DBLibrary.csproj` 项目文件。务必使用当前解决方案本地的副本，以避免在后续活动中产生冲突。添加项目后，删除 `ApplicationDbContext.cs` 文件，因为本次活动中不需要它。最终结果应如图 2-21 所示。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig21_HTML.jpg](img/491632_2_En_2_Fig21_HTML.jpg)

图 2-21

项目已被引用。注意，选中该项目后，可以在属性窗口中确认引用了正确的项目文件

完成此步骤后，你将在解决方案中看到两个项目，并且可以通过点击 `DBLibrary` 项目并在属性窗口中查看完整路径，来确认引用的是正确的 `DBLibrary` 项目文件。确保 `DBLibrary` 的项目文件位于 `EFCore_Activity0201` 文件夹的子文件夹中（如图 2-21 所示）。

### 任务 2：确保使用 .Net 6 并更新两个项目的所有 NuGet 包

在此任务中，你将确保控制台项目使用 .Net 6，然后继续为解决方案添加几个新的 NuGet 包，这些包将用于对现有数据库进行反向工程。

#### 步骤 1：确保控制台项目使用 .Net 6

在 Visual Studio IDE 中，右键单击 `EFCore_Activity0201` 项目并选择“属性”。窗口打开后，选择 .NET 6.0 作为项目的目标框架。图 2-22 显示了此步骤的结果。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig22_HTML.jpg](img/491632_2_En_2_Fig22_HTML.jpg)

图 2-22

控制台项目设置为面向 .Net 5。保存并生成解决方案，确保当前没有错误

项目准备就绪后，你需要为解决方案引入两个包：Entity Framework 工具包和用于 SQL Server 的 Entity Framework 包。这些包将用于对现有数据库进行反向工程。

#### 步骤 2：安装 Entity Framework Tools（`Microsoft.EntityFrameworkCore.Tools`）NuGet 包

在 VS 中，使用菜单 `工具` ➤ `NuGet 包管理器` ➤ `管理解决方案的 NuGet 包`，打开用于管理所有解决方案项目 NuGet 包的对话框。参见图 2-23。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig23_HTML.jpg](img/491632_2_En_2_Fig23_HTML.jpg)

图 2-23

点击 `工具` ➤ `NuGet 包管理器` ➤ `管理解决方案的 NuGet 包` 打开对话框

对话框打开后，选择顶部的“浏览”选项卡，并在搜索框中输入 `EntityFrameworkCore`，如图 2-24 所示。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig24_HTML.jpg](img/491632_2_En_2_Fig24_HTML.jpg)

图 2-24

“管理解决方案包”对话框已打开，并输入了搜索词 `EntityFrameworkCore`，列出了多个可供选择的包

选择 `Microsoft.EntityFrameworkCore.Tools` 包，然后**同时勾选**两个项目，并点击“安装”（确保工具的版本与你项目中安装的 `EFCore6` 版本匹配）。图 2-25 突出了此操作。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig25_HTML.jpg](img/491632_2_En_2_Fig25_HTML.jpg)

图 2-25

通过对话框将 `EntityFrameworkCore.Tools` 包同时安装到两个项目

接受任何需要审阅的许可，并允许操作完成。

#### 步骤 3：将 Entity Framework SQL Server（`Microsoft.EntityFrameworkCore.SqlServer`）NuGet 包安装到解决方案中的两个项目

重复上述步骤，或者在当前包列表中找到 `Microsoft.EntityFrameworkCore.SqlServer` 包，然后安装到两个项目。图 2-26 显示了选中要安装到两个项目的正确包。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig26_HTML.jpg](img/491632_2_En_2_Fig26_HTML.jpg)

图 2-26

通过对话框将 `Microsoft.EntityFrameworkCore.SqlServer` 包同时安装到两个项目

再次接受任何要求你接受的许可，以便包可以正确安装。

通过在“管理解决方案包”对话框中选择“已安装”选项卡，查看已安装的项目包。你应该会看到图 2-27 所示的三个预期包（注意：你的版本很可能不同，这是正常的。另外，如果搜索框中有文字，可以点击“x”清除，因为搜索文字可能会限制你看到所有已安装的包）。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig27_HTML.jpg](img/491632_2_En_2_Fig27_HTML.jpg)

图 2-27

三个包已安装到解决方案中。但是，除非你在安装时同时选择了两个项目，否则 `EFCore` 可能没有安装在控制台项目中

需要注意的一点是，基础的 `EntityFrameworkCore` 库可能没有安装在控制台库项目中。为了确保它已安装，请如图 2-27 所示选中项目，然后同时勾选两个项目，并点击“安装”按钮。这将确保两个项目中都有所有适当的库。再次，在提示时接受任何许可。你也可以随时通过查看 `*.csproj` 文件来验证已安装的 NuGet 包，该文件会列出所有已安装的包。

#### 步骤 4：可选的，创建一个新的 GIT 仓库

如果你还没有这样做，现在是为本地代码创建一个新 GIT 仓库的好时机，以防接下来的任务中发生严重问题。

要执行此操作，你必须在机器上安装 GIT。如果没有安装 GIT，请访问 [`https://git-scm.com/downloads`](https://git-scm.com/downloads)，下载并安装到你的机器上。

使用 GIT 命令创建本地仓库。你可能还想创建一个 `.gitignore` 文件，并使用此处找到的默认 Visual Studio `.gitignore` 文本：[`https://raw.githubusercontent.com/github/gitignore/master/VisualStudio.gitignore`](https://raw.githubusercontent.com/github/gitignore/master/VisualStudio.gitignore)。

图 2-28 展示了将当前状态下的文件提交到新本地 GIT 仓库的结果，其中使用了 `.gitignore` 文件来避免提交不应进入仓库的文件。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig28_HTML.jpg](img/491632_2_En_2_Fig28_HTML.jpg)

图 2-28

创建一个新的本地 GIT 仓库并提交当前状态

如果你像这里一样在项目外部添加 GIT，可能需要重启 Visual Studio 才能为跟踪的文件添加图标。或者，你也可以直接使用 Visual Studio IDE 工具创建 GIT 仓库。你应该根据自己的理解以及偏好的 GIT 客户端来选择合适的方式。

### 任务 3：使用 `Scaffold-Context` 命令基架一个新的数据库上下文

在此任务中，你将运行一个命令来基架一个新的上下文，该命令将创建文件和一个数据库上下文，使你能够针对现有数据库使用 `EFCore6`。你需要之前在 SSMS 中用于连接数据库的服务器信息（`localhost` 或 `.\SQLEXPRESS`）。

不过，在基架之前，你应该注意，该上下文需要在命令执行期间将一个完整的数据库连接字符串作为选项参数传入。换句话说，基架时你将直接连接到现有数据库以生成反向工程代码。出于多种原因，我不建议针对生产环境执行此操作，因此希望你在实际场景中能够恢复备份或使用具有匹配架构的测试服务器。在此处的练习中，你将使用之前恢复的 `AdventureWorks` 数据库（见活动 2）。

#### 步骤 1：使用 PMC 将 `Microsoft.EntityFrameworkCore.Design` 包安装到 `EFCore_Activity0201` 项目

为了执行基架操作，还需要再安装一个 NuGet 包——`Microsoft.EntityFrameworkCore.Design`。这只需要安装在主程序项目上。因此，你可以像之前一样通过对话框安装，也可以直接在 PMC 中运行命令。为简便起见，选择对你来说最容易的方式，但本示例将在 PMC 中运行命令。这也让你有机会了解如何使用特定项目在 PMC 中运行命令。

在 VS 中打开“程序包管理器控制台”，并在下拉列表中选择 `EFCore_Activity0201` 项目，将启动项目设置为操作目标。键入命令 `Install-Package Microsoft.EntityFrameworkCore.Design` 并按回车（如果遇到错误，请查看下面关于指定版本的说明）。该命令将仅把包安装到启动项目。请参考图 2-29。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig29_HTML.jpg](img/491632_2_En_2_Fig29_HTML.jpg)

图 2-29

通过 PMC 将 `Microsoft.EntityFrameworkCore.Design` 包安装到 `EFCore5_Activity0201` 项目

请注意，如果出于某种原因你使用的是不同版本的 `EntityFrameworkCore`，则可能需要在你请求安装包的命令行中特别指定版本。

如果使用本地仓库，此时请确保保存、生成，然后提交所有更改到 GIT。

#### 步骤 2：确定你的连接字符串

如前所述，基架需要使用一个有效的数据库连接字符串。如果你在正确设置连接字符串时遇到困难，有一些工具可以帮助你找到它，例如通过 SSMS 或 VS 中的“服务器资源管理器”连接，以及像 [`www.connectionstrings.com/`](http://www.connectionstrings.com/) 这样的网站。如果你使用的是 *SQL Server Developer* 版本，你的数据源将是 `localhost`。如果你使用的是 *SQLExpress*，数据源很可能为 `.\SQLEXPRESS`。你需要设置 `Data Source`、`Initial Catalog`（必须与恢复后的数据库名称一致）以及使用受信任连接（`Trusted_Connection=True`）。你的连接字符串应类似于：

```
'Data Source=localhost;Initial Catalog=AdventureWorks;Trusted_Connection=True'
```

`Initial Catalog` 必须与数据库名称匹配，因此如果你在恢复数据库时保留了年份（即命名时带年份），请相应调整。另外，如果你未使用 *SQL Server Developer* 版本，请不要忘记相应调整 `Data Source`。


#### 步骤 3：运行 scaffold 命令

你将运行 scaffold 命令两次，以观察其实际效果。第一次你将逆向工程整个数据库，第二次则仅逆向工程一个模式（即数据库的一部分）。通常情况下，你只需执行此操作一次，但既然你正在学习这个命令，不妨看看如何使用该命令以不同方式逆向工程整个数据库或部分数据库。

重要

确保在下一步中选择 PMC 中的 `EFCore_DBLibrary` 项目。

要开始操作，请返回或打开 PMC，并选择 `EFCore_DBLibrary` 项目。

选中 `EFCore_DBLibrary` 项目后，运行以下命令：

```
Scaffold-DbContext 'Data Source=localhost;Initial Catalog=AdventureWorks;Trusted_Connection=True' Microsoft.EntityFrameworkCore.SqlServer
```

运行命令前，请确保已正确更新连接字符串。该命令为 `Scaffold-DbContext`，第一个参数是你的连接字符串。第三个参数是 `provider`，此处为 `Microsoft.EntityFrameworkCore.SqlServer`（重要的是，你之前已添加了相应的 NuGet 包，这一点很关键）。

如果一切设置正确，使用这条简单命令即可生成上下文和相应的模型文件。不过，有一个错误需要修正。运行该命令以查看错误，如图 2-30 所示。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig30_HTML.jpg](img/491632_2_En_2_Fig30_HTML.jpg)

图 2-30

此时运行 `Scaffold-DbContext` 命令会产生一个错误，因为遗漏了一个关键步骤

之前，当你添加项目时，启动项目对类库的引用可能并未添加。如果你之前已经添加了类库项目，那么一切很可能正常工作，你不会看到图 2-30 所示的错误。此前你在将项目添加到解决方案时确实引用了它，但除了解决方案之外，另一个主要的活动项目也需要一个项目引用才能直接引用该类库项目。

在解决方案资源管理器中右键单击 `EFCore_Activity0201` 项目，然后选择 `添加` ➤ `项目引用`。添加项目引用的操作如图 2-31 所示。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig31_HTML.jpg](img/491632_2_En_2_Fig31_HTML.jpg)

图 2-31

将 `EFCore_DbLibrary` 项目的项目引用添加到 `EFCore_Activity0201` 项目中

出现对话框时，选择 `EFCore_DbLibrary` 项目，使活动启动项目引用 `DBLibrary` 项目，如图 2-32 所示。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig32_HTML.jpg](img/491632_2_En_2_Fig32_HTML.jpg)

图 2-32

选择并添加项目引用

添加项目引用后，再次保存、生成并提交所有更改。这一点很重要，因为下一步操作将生成许多新文件，并且你可能希望在完成下一步操作后将代码重置到当前状态。

再次运行命令以逆向工程 `AdventureWorks` 数据库（参见图 2-33）。注意：你只需在 PMC 中按向上箭头即可调出之前的命令并再次运行。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig33_HTML.jpg](img/491632_2_En_2_Fig33_HTML.jpg)

图 2-33

使用正确的连接字符串运行 `Scaffold-DbContext` 命令，会在 `EFCore_DBLibrary` 项目中按预期生成代码文件和 `DbContext`

这次它按预期工作了，并生成了一些警告，但也生成了 `AdventureWorksContext` 和大量模型文件（参见图 2-34）。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig34_HTML.jpg](img/491632_2_En_2_Fig34_HTML.jpg)

图 2-34

生成了上下文和模型文件

请花点时间查看所生成的文件。至此，你已经成功逆向工程了一个现有数据库，以便在 .Net 6 中与 Entity Framework Core 6 配合使用。

现在，你可以开始在控制台应用程序中操作该数据库了。实际上，在本活动的后续部分，你将在进行一个小小的调整后执行此操作——该调整对本活动的整体项目没有影响，但非常有助于学习。


#### 步骤 4：重复脚手架操作，但更改参数

作为一个可选的学习实验，清除你刚刚通过脚手架操作创建的文件（只需删除所有模型和新上下文），或者你可以费点功夫新建一个解决方案，然后再次运行脚手架操作。要删除所有模型和新上下文，请在 `EFCore_DBLibrary` 项目中找到新创建的文件并直接删除它们。如果你正在使用 GIT 并按照提示保存了提交，只需运行 `git reset --hard` 命令重置到之前的提交，然后运行 `git clean -xfdi` 命令并通过选择删除选项来清理文件。最终结果应该是 `EFCore_DbLibrary` 中没有任何文件残留，如图 2-35 所示（回到脚手架操作开始前的状态）。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig35_HTML.jpg](img/491632_2_En_2_Fig35_HTML.jpg)

**图 2-35**  
先前生成的文件已被删除，以便在限定范围内第二次运行脚手架操作

在此次运行中，你只需指定一个要搭建的架构（如果你希望深入学习，可以自行进一步指定特定的表）。另外，我们不使用 *Fluent API*，而是指定使用 *Data Annotations*。本书后面会详细介绍什么是 *Fluent API* 和 *Data Annotations*，但目前你只需知道区别在于模型和上下文如何实现必填字段、字段长度或大小以及实体之间的整体关系。对于脚手架命令，这次使用 `-Schema` 标志，并仅实现 `Person` 架构。此外，使用 `-DataAnnotations` 标志在模型上生成数据注解，而不是完全依赖 Fluent API。因此，本次要运行的命令为（为清晰起见，参见图 2-36）：

```
Scaffold-DbContext 'Data Source=localhost;Initial Catalog=AdventureWorks;Trusted_Connection=True' Microsoft.EntityFrameworkCore.SqlServer -Schema 'Person' -DataAnnotations
```

运行该命令可获得预期结果（参见图 2-36）。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig36_HTML.jpg](img/491632_2_En_2_Fig36_HTML.jpg)

**图 2-36**  
运行脚手架命令，但仅针对一个架构并使用数据注解代替 Fluent API

这次如果你查看，只生成了少数几个文件。此外，代码中使用了 *Data Annotations*。为清晰起见，参见图 2-37。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig37_HTML.jpg](img/491632_2_En_2_Fig37_HTML.jpg)

**图 2-37**  
操作完成，生成的文件仅来自 `Person` 架构，并使用数据注解

花点时间快速浏览已生成的文件和上下文。如果你目前不理解文件中的所有内容也没关系，但需要注意的重要一点是，VS IDE 和 Entity Framework Core 6 中内置的工具为你完成了多少工作。

#### 步骤 5：运行原始脚手架操作以恢复所有文件

虽然在某些情况下限制 EFCore6 库可访问的架构和表可能有用，但就你这里的目的而言，你希望恢复所有内容。只需在 PMC 中使用上箭头键回到原始命令，即可重新运行原始脚手架命令。

你会注意到，由于文件已存在，运行该命令会报错。这是一件好事——如果你重新运行脚手架命令，可能不希望破坏之前构建的数据模型。图 2-38 显示了文件已存在时命令的结果。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig38_HTML.jpg](img/491632_2_En_2_Fig38_HTML.jpg)

**图 2-38**  
当文件存在时运行命令会报错，以防你意外破坏现有模型

注意，文本最后部分指出：

*“以下文件已存在于目录‘C:\APressEntityFramework\Code\EFCore_Activity0201\EFCore_DBLibrary\’中：AdventureWorksContext.cs,Address.cs,AddressType.cs,BusinessEntity.cs,BusinessEntityAddress.cs,BusinessEntityContact.cs,ContactType.cs,CountryRegion.cs,EmailAddress.cs,Password.cs,Person.cs,PersonPhone.cs,PhoneNumberType.cs,StateProvince.cs,VAdditionalContactInfo.cs,VStateProvinceCountryRegion.cs。请使用 Force 标志覆盖这些文件。”*

注意有一个 `-Force` 标志。这就是如何执行具有破坏性后果的操作。对于你这里的学习目的，这没问题。在实际应用中，强制覆盖时需要格外小心。

在 PMC 中使用上箭头获取原始命令，并在末尾添加 `-Force`，然后运行命令。结果是操作按预期完成。为清晰起见，图 2-39 显示了该命令。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig39_HTML.jpg](img/491632_2_En_2_Fig39_HTML.jpg)

**图 2-39**  
带上 `-Force` 标志运行命令将按预期工作

注意，如果没有 `-DataAnnotations` 标志，前面显示的 `BusinessEntity` 对象不再使用 *DataAnnotations*（参见图 2-40）。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig40_HTML.jpg](img/491632_2_En_2_Fig40_HTML.jpg)

**图 2-40**  
`BusinessEntity` 对象不再使用数据注解

需要说明的是，关系和限制仍然被定义了，但现在是通过 Fluent API 完成的。你可以在 `AdventureWorksContext.cs` 文件中搜索 `modelBuilder.Entity<BusinessEntity>(entity =>` 来看到这一点。图 2-41 对此进行了说明，以便你看到使用数据注解和 Fluent API 之间的区别。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig41_HTML.jpg](img/491632_2_En_2_Fig41_HTML.jpg)

**图 2-41**  
`BusinessEntity` 对象现在使用 Fluent API 定义关系和约束

再次强调，本书后面会更详细地介绍 Fluent API 和数据注解。

再次提醒，现在是保存、生成并提交本地仓库中所有更改的好时机。

### 任务 4：创建设置文件并从代码中利用它

在此任务中，你将创建一个 `appsettings.json` 文件来存储数据库连接字符串。然后，你将添加相应的库和代码，以便在活动项目中从设置文件利用该连接字符串，并使用它来从 `AdventureWorks` 数据库向控制台显示结果。


#### 步骤 1：添加 appsettings.json 文件以存储连接详细信息

数据库库项目准备就绪后，接下来需要设置主活动项目，以便能够连接并利用数据。第一步是向项目添加一个 `appsettings.json` 文件，其中包含用于连接上下文和数据库的连接字符串。

通过右键单击控制台项目，选择 `添加` ➤ `新建项`，然后在模板中找到 `JSON 文件`，并添加以下 JSON 格式的文本以处理连接字符串的存储。如果这不是你连接数据库的方式，请记得更改连接字符串。

```
{
"ConnectionStrings": {
"AdventureWorks": "Data Source=localhost;Initial Catalog=AdventureWorks;Trusted_Connection=True"
}
}
```

如果你使用的是 SQLExpress，并且连接字符串中包含 `\` 字符，则必须在 JSON 文件中使用两个斜杠 `\\`。

有了 `appsettings.json` 文件后，你需要设置该文件，使其随项目生成和部署。单击项目中的新 `appsettings.json` 文件，然后使用“属性”窗口将生成操作选择为 `内容`，并将“复制到输出目录”选择为 `如果较新则复制` 或 `始终复制`（参见图 2-42）。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig42_HTML.jpg](img/491632_2_En_2_Fig42_HTML.jpg)

图 2-42

该文件需要作为内容复制到输出目录，以便在运行时引用。

此外，你还需要向项目添加几个库才能访问它。

#### 步骤 2：添加库以在活动项目中使用配置文件

再次从菜单中打开 `工具` ➤ `NuGet 包管理器` ➤ `管理解决方案的 NuGet 包` 对话框。选择 `浏览` 选项卡，然后输入 `Microsoft.Extensions`。找到并将以下三个 NuGet 包添加到 `EFCore_Activity0201` 项目：

*   `Microsoft.Extensions.Configuration`
*   `Microsoft.Extensions.Configuration.FileExtensions`
*   `Microsoft.Extensions.Configuration.Json`

为清晰起见，请查看图 2-43。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig43_HTML.jpg](img/491632_2_En_2_Fig43_HTML.jpg)

图 2-43

获取三个额外的 NuGet 包

安装完所有三个包后，检查已安装的包以确保它们都存在。选择 `已安装` 选项卡，并记得清除搜索条件，否则你可能只会看到与搜索词匹配的已安装包（参见图 2-44）。另请注意，你的版本可能与显示的不同，因此只需确保使用的是最新版本即可。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig44_HTML.jpg](img/491632_2_En_2_Fig44_HTML.jpg)

图 2-44

查看已安装的 NuGet 包，此时会显示所有预期的包

#### 步骤 3：加载配置并在活动项目的 Program.cs 文件的 Main 方法中使用结果

现在你已经准备好文件以及连接所需的所有 NuGet 包，接下来需要添加代码以使用 `appsettings.json` 文件中的连接字符串。

在 `EFCore_Activity0201` 项目的 `Program.cs` 类中，在包含 `class Program` 的行之后、`static void Main` 方法声明之前，添加以下代码：

```
private static IConfigurationRoot _configuration;
```

添加代码后，请确保将鼠标悬停在 `IConfigurationRoot` 下方的红色波浪线上，然后选择 `显示潜在修复`。当提示出现时，选择添加 `Microsoft.Extensions.Configuration` 的 using 语句的选项。

接着，在 `Main` 方法中添加对新方法 `BuildConfiguration` 的调用，以替换 `Console.WriteLine("Hello World!");` 这一行。将该行替换为以下代码：

```
BuildConfiguration();
```

接下来，添加如下方法代码，放在 Main 方法之后、Program 类代码块结束之前（注意：C# 中方法的顺序无关紧要，因此如果你喜欢在使用方法之前定义它们，可以随意将新代码添加到 Main 方法之上）：

```
static void BuildConfiguration()
{
var builder = new ConfigurationBuilder()
.SetBasePath(Directory.GetCurrentDirectory())
.AddJsonFile("appsettings.json", optional: true, reloadOnChange: true);
_configuration = builder.Build();
}
```

请记住，每当 Visual Studio IDE 显示红色波浪线时，表示你的代码中有错误。对于每条红色波浪线，请尝试使用建议的修复方法。大多数情况下，你只需要添加缺失的 using 语句。一个快捷方式是按下组合键 `Ctrl+"."` —— 这将为你调出建议。

另一个可能用到的快捷方式是组合键 `Ctrl+"]"`，它可以帮助你找到匹配的大括号。

解决任何缺失的 `Directory` 的 using 语句。为清晰起见，图 2-45 显示了根据前面说明应呈现的当前代码。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig45_HTML.jpg](img/491632_2_En_2_Fig45_HTML.jpg)

图 2-45

此处显示了迄今为止添加的代码，以确保当前没有错误。

这段代码本质上告诉解决方案在哪里可以找到 `appsettings.json` 文件，以及如何将其加载到解决方案中，以用于获取配置值。

为确保一切正常，你应将文件中连接字符串设置的结果输出到控制台。为此，在 `Main` 方法中的 `BuildConfiguration()` 调用之后直接添加以下代码行：

```
Console.WriteLine($"CNSTR: {_configuration.GetConnectionString("AdventureWorks")}");
```

运行代码以查看输出，并确保你能够从 `appsettings.json` 配置文件中获取连接字符串（参见图 2-46）。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig46_HTML.jpg](img/491632_2_En_2_Fig46_HTML.jpg)

图 2-46

从 appsettings.json 文件中获取连接字符串

现在你已经准备好完成本活动的最后一项任务，即利用数据库数据并将其显示在控制台中，以证明一切正常。

### 任务 5：连接到数据库并在代码中显示结果

库已构建完成，活动项目中的连接信息也已准备就绪，现在你可以在控制台应用程序中使用 `EFCore_DbLibrary` 和 `EFCore6` 来显示结果。


#### 步骤 1：创建连接并使用 AdventureWorks DBContext 的能力

添加另一个静态变量来存储选项构建器信息。这是一个 `DbContextOptionsBuilder` 对象，它是一个泛型对象，其类型参数包含所生成的 `DbContext` 的类型。该值很可能是 `AdventureWorksContext`，需要与上一步在 `EFCore_DBLibrary` 项目中生成的 `DBContext` 值相匹配。

请验证上下文名称，然后将静态变量声明为 `static DbContextOptionsBuilder<AdventureWorksContext> _optionsBuilder;`。

如果你的上下文名称因某些原因不同，请确保替换代码中尖括号里的类型。参考图 2-47 以获得更清晰的说明。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig47_HTML.jpg](img/491632_2_En_2_Fig47_HTML.jpg)

**图 2-47**

上下文的类型参数是在上一步生成的，它是来自 `EFCore5_DbLibrary` 项目的上下文类名

将变量直接添加到 `Program` 类中，放在另一个用于 `IConfigurationRoot` 的静态变量下方，代码如下：

```
private static DbContextOptionsBuilder _optionsBuilder;
```

接下来，需要添加另一个静态方法来构建 `DbContext` 选项。在 `Program.cs` 类的 `Main` 方法中，`BuildConfiguration` 方法之后添加如下代码：

```
static void BuildOptions()
{
    _optionsBuilder = new DbContextOptionsBuilder();
    _optionsBuilder.UseSqlServer(_configuration.GetConnectionString("AdventureWorks"));
}
```

此方法将选项构建器设置为 `DBContext` 上选项构建器的一个新实例，然后指示构建器使用 SQL Server，并使用 `appsettings.json` 文件中定义的连接字符串配置。花点时间解析所有 using 语句，然后生成项目确保没有错误。目前代码应类似于图 2-48 所示。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig48_HTML.jpg](img/491632_2_En_2_Fig48_HTML.jpg)

**图 2-48**

目前的代码已基本准备好获取数据

#### 步骤 2：查询数据

为了获取数据，你需要一个查询和一个输出方法。创建一个名为 `ListPeople` 的方法，代码如下：

```
static void ListPeople()
{
    using (var db = new AdventureWorksContext(_optionsBuilder.Options))
    {
        var people = db.People.OrderByDescending(x => x.LastName).Take(20).ToList();
        foreach (var person in people)
        {
            Console.WriteLine($"{person.FirstName} {person.LastName}");
        }
    }
}
```

`ListPeople` 方法应添加到 `Program` 类中，位于 `BuildOptions` 方法之后。还要记住，任何时候如果对代码位置有疑问或遇到任何问题，请随时查看文件的最终版本，了解我是如何以及在哪里实现解决方案的。最后，不要忘记解析所有缺失的 using 语句。

请注意，根据你的反向工程生成设置，你可能需要在实体集名称中使用 `Persons` 或 `People`（实体集直接在上下文中定义，如果你想要搜索它）。如果找不到 `Person` `DbSet` 属性（即 `DbSet<Person>`），请参考图 2-49。另外，如果看不到 `Person`，你可以使用另一个 `DbSet`，或者可能选项设置错误，需要重新生成整个数据库上下文。生成的 `AdventureWorksContext` 及其 `DbSet<Person> People` 条目如图 2-49 所示。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig49_HTML.png](img/491632_2_En_2_Fig49_HTML.png)

**图 2-49**

展示了 `AdventureWorks` DBContext 中的 `DbSet<Person> People` 条目

#### 步骤 3：将结果打印到控制台

现在可以打印结果了。在 `Main` 方法中，紧接在调用 `BuildConfiguration` 之后，添加对 `BuildOptions` 和 `ListPeople` 的调用。同时删除向控制台输出连接字符串的代码。你的 `Main` 方法现在应如下所示：

```
static void Main(string[] args)
{
    BuildConfiguration();
    BuildOptions();
    ListPeople();
}
```

运行该项目以查看预期输出。预期结果应类似于图 2-50 所示。

![../images/491632_2_En_2_Chapter/491632_2_En_2_Fig50_HTML.jpg](img/491632_2_En_2_Fig50_HTML.jpg)

**图 2-50**

数据输出按预期工作，窗口中显示了人员姓名

至此，完成了使用 .Net 6 中 EFCore6 对现有数据库进行反向工程的活动。

## 活动总结

在本活动中，你逐步完成了在本地计算机上还原现有数据库的备份副本，并使用 SSMS 验证了可以连接到该数据库。然后你创建了一个简单的控制台应用程序，并利用 EFCore6 库对数据库进行反向工程，生成了数据上下文和现有数据库中每个表的模型文件。最后，你了解了如何将数据库连接字符串存储在 `appsettings.json` 文件中，然后利用该文件通过 `DBContext` 连接到数据库，并从一个简单的数据库查询中显示数据。

## 章节总结

在本章中，你探讨了在 EFCore6 中使用现有数据库的思路。你了解了在反向工程解决方案中使用现有数据库的各种好处和一些需要注意的潜在问题。

你学习了使用 EFCore6 运行基架命令以生成数据库上下文和模型的方法，并了解了如何仅针对数据库的一部分创建上下文，同时对*数据注解*和*Fluent API* 之间的区别进行了简短的实际介绍。

### 重要要点

完成本章学习后，你应该掌握以下内容：

*   能够使用 EFCore6 对现有数据库进行反向工程
*   基本理解数据注解与 Fluent API 之间的区别

### 结语

既然你已经了解了如何创建一个与现有数据库交互的 `EF` 代码库，接下来我们将探讨如何为一个全新的数据库（绿地项目）创建 `EF` 代码库。在下一章中，你将学习在 `EFCore6` 中使用 *代码优先* 方法处理数据库。

