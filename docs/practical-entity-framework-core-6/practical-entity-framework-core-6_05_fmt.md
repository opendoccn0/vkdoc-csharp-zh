# 3. Entity Framework：代码优先

在本章中，我们将了解如何使用代码优先方法启动并运行 Entity Framework。随着本章的深入，我们将学习 Entity Framework 的代码优先方法，并注意到代码优先方法给我们开发过程带来的一些优势。最后，我们将通过一些实践活动，在 `EFCore6` 中创建一个代码优先的 Entity Framework 项目。

## 代码优先并不总是意味着代码先行

尽管 *代码优先* 这个名称暗示数据库是在编写代码之后才存在的，但在现有数据库以及新的绿地项目中，完全有可能采用代码优先方法。与任何开发场景一样，在确定代码优先方法是否适合你的项目时，需要考虑多种因素。

### 何时不宜使用代码优先方法

有时，要判断某个方法是否正确，不妨先看它在哪些情况下不合适。话虽如此，在当今大多数生产应用中，代码优先不合理的情况其实很少。

避免使用代码优先方法的主要原因，可能与遗留系统无法支持所需工具有关。例如，某个项目是基于 `.Net 3.5` 之前版本的 `.Net Framework` 编写的。在这些项目中，`Entity Framework` 并不存在，因此根本不可能使用代码优先方法。

另一个可能迫使你避免使用代码优先方法的原因，是组织层面的限制。也许存在更严重的安全顾虑，使得通过代码向任何开发者暴露对数据结构的过多控制权，既违反法规，又给公司带来极高风险。又或者，公司除了那位神秘的 `DBA` 之外，不允许任何人以任何理由触碰数据库。在上述两种情况下，或许可以通过培训或教育来克服问题，也可能在你的开发工作中确实无法采用代码优先。

对于 `EF` 而言，避免使用代码优先方法的另一个原因可能是个人偏好。也许你不喜欢使用 ORM 所要求的规范化结构。你可能更倾向于使用其他与数据库交互的解决方案，例如 `F# type providers`（它们也可以与 `EF` 并行使用）。也许你一直在用 `NHibernate`，并且不想改变一个已知可用的方案——尽管你也可以用 `NHibernate` 来实现代码优先。

最后一个避免使用代码优先的理由，是在成熟数据库中丢失数据的风险较高（这与其他任何会删除列或表的数据库脚本所存在的风险并无不同；并不是说 `EF` 代码优先会随机丢失数据）。虽然通过额外的工作（就像手动运行脚本一样）完全有可能解决这个问题，但总有可能忘记规划会影响数据的数据库迁移，而这种遗忘可能（并且或许真的会）发生。在将此论点作为拒绝代码优先的理由之前，请记住：在传统的数据库开发中，你同样需要面对相同的数据丢失问题，而且解决方案通常完全相同（例如，将数据备份到临时表，运行脚本，然后恢复数据）。

例如，为了处理一个简单的数据丢失操作，完全可以创建一个迁移，该迁移运行一个脚本来备份表中的数据；然后运行另一个迁移，按预期修改表或数据库架构，截断或造成数据丢失；最后再通过一次最终的迁移来恢复原始数据。最终的操作通常会对原始数据进行调整，使其适配新的表结构。这个过程与你传统上使用脚本修改数据库结构的方式几乎完全相同。额外的好处是，所有操作都有文档记录、保证按顺序执行、可测试、可重复，并且存储在源代码控制中。因此，正如我们接下来要探讨的，代码优先方法的优势甚至使其在这种情况下成为更好的选择。当辩称一方只是在手动运行可能未经测试的脚本时，很难反驳可测试和自动化的流程。

### 何时使用代码优先方法

如果你想知道以后什么时候应该使用代码优先方法，答案很简单：“只要能用就用”。尽管像上一节讨论的那样，仍可能存在一些无法使用代码优先的特殊情况，但只要你能用，就应该用代码优先。

在 `EF Core` 中，不再能够创建像早期 `EF` 版本中熟悉的 `EDMX` 那样的模型文件。虽然我们总可以生成反向工程的数据库（如第 [2] 章所述），但事实是，今后的所有开发很可能都会采用基于模型的方法。这出于几个原因，是一件非常好的事情。

### 在现有项目中使用代码优先

现在你已经完全认同并准备用 `Entity Framework` 构建代码优先方案，但当你有一个已有数据库的成熟项目时，该怎么办？由于数据库已存在，你可以先通过 scaffolding 方式进行反向工程，让代码模型自动生成到你的解决方案中。这种方法还会确保 `DBContext` 被生成并填充好（如第 [2] 章所示）。

采用反向工程方法后，为了使项目以代码优先方式运行，你只需要启用迁移，并开始针对数据结构使用迁移。

启用迁移之后，从那时起，项目就可以继续构建新的模型和数据库对象，并根据需要使用代码优先方法应用进一步的迁移。

如果采用此方法，请务必谨慎，因为这种方案下仍然需要非常小心。对于一个已经成熟的数据库，你需要防止意外更改，以免截断表中的数据或破坏关键的性能增强项（例如删除某个视图或索引的更改可能会造成这种后果）。如果其他遗留业务线应用程序依赖这些原始数据结构进行正常操作，这一点尤其重要。

### 针对成熟数据库的新项目中使用代码优先

在使用 `Entity Framework` 的代码优先方式时，另一种可能采取的方法是开发一个利用现有数据库的新应用程序。

在这种情况下，开发团队也需要非常谨慎，以避免破坏可能成为其他现有应用程序依赖项的遗留功能。除了保护架构更改不会破坏现有遗留应用程序之外，在代码优先项目中进行的任何更改还需要同步到所有遗留应用程序中，以避免可能导致组织中其他业务部门的服务中断或其他潜在灾难性后果。与所有事情一样，这最终取决于你作为开发者的职责。你必须通过广泛的回归测试，确保你所做的更改和升级在遗留系统中能够正常工作。

### 全新项目配合全新数据库使用代码优先

一个全新的项目场景显然是使用代码优先方法的理想选择。即使出于某种原因你不想使用迁移，最终你仍然需要数据模型来定义如何处理各种数据库对象，以便使用 `Entity Framework` 和 `LINQ to EF`（`LINQ` 代表“语言集成查询”，本书后面会更详细地介绍）。

由于全新项目是新的，并且会附带一个新数据库，使用代码优先将为你的代码库提供最佳的灵活性和易用性。在这种情况下，采用代码优先方法当然是合理的。

## 良好执行的代码优先开发所带来的好处

如果你对团队使用代码优先方法能取得多大成功仍有疑虑，我想花点时间强调一下使用代码优先方法的一些最大好处。

### 快速上手的优势

由于整个数据库结构是通过迁移（migrations）在代码中定义的，任何开发者都可以打开项目，验证连接字符串是否有效，然后运行一条简单命令，即可在本地获得与当前部署的任何环境中完全一致的数据库副本。当然，数据方面仍有工作要做：部分数据可能通过种子（seeding）创建，但仍有一些数据表需要人工介入或填充测试数据。这与任何使用数据库的项目（即便是传统方式）所遇到的问题并无不同。

### 源代码控制中完整的数据库变更记录

如前所述，采用代码优先的方法，数据库的每一部分都可以命令式地在代码中定义。随着数据库结构和需求的变化，这些变更通过代码文件实现，并创建新的迁移来执行这些变更。

过去，你可能会觉得迁移比较棘手。实际上，在 `EF Core` 之前，多个开发者创建相互冲突的迁移时甚至可能带来麻烦。在旧版本的 `EF` 中，即使多个开发者创建的迁移没有冲突，如果其他开发者先推送了更改，你仍然需要重新生成迁移，因为数据库中保存的整体模型哈希值会不同，而且迁移应用的顺序也很重要。在 `EF Core 6` 中，这些问题大多已被消除。虽然迁移冲突仍可能发生，但主要是由于对同一数据库对象进行了冲突的更改，而不仅仅是因为多个开发者同时修改数据库架构。

由于采用这种方式后，代码直接定义在项目中，所有文件和更改都会纳入源代码控制。不再需要创建包含大量生成脚本和非生成脚本的数据库项目，更不必手动将脚本放入源代码控制并寄希望于开发者及时更新。

将变更保存在源代码控制中是一个非常重要的优势，不可轻视。如果硬盘或备份发生故障，整个数据库可能彻底丢失。即使数据库没有丢失，当数据库发生故障时，你也很可能会丢失自上次备份以来的所有事务。虽然数据库和备份同时失效的情况很少见，甚至可能永远不会发生，但万一发生，只要你还有项目代码，就可以通过运行迁移来恢复结构，并从数据库种子初始数据。实际上，这一特性对于在开发者的机器上快速搭建应用程序数据更为有用。一旦某位开发者的变更被合并到开发源码分支，其他开发者只需拉取变更并运行几个简单命令（如 `update-database`），即可更新自己的本地数据库。这在避免冲突和错误方面非常有优势。

### 回退到历史状态时的灵活性

由于代码保存在源代码控制中，`EF` 迁移还有一个额外好处：只要编写正确，就可以通过自动化轻松回滚对数据库的变更。回滚变更可能会导致数据丢失，但这在生产环境中很少（甚至从未）执行。事实上，有一部分用户完全不使用迁移回滚。他们的理论是：更好的做法是新增一个迁移，通过正向移动的方式将数据库回退到之前的状态。无论你允许回滚还是实际执行反向迁移，都需要规划好数据在每种情况下的受影响方式。

然而，借助回滚迁移的能力，你可以非常轻松地将本地开发数据库设置为与开发过程中任何时间点的数据库状态完全一致。例如，可以方便地将数据库回滚到某个缺陷被引入代码库或某个补丁发布时的状态。这使得你可以针对当时状态的数据库进行编码，从而更安全、更容易地在项目的所有正式版本中发布通用修改，或修补一个缺陷。

迁移的另一个优点是可以随时撤销变更。例如，如果一个功能发布后被废弃，迁移允许该功能在补丁级别继续存在，但通过新增基本上回滚这些变更的迁移，将其从未来开发中移除。

拥有完整的数据库变更历史记录，以及轻松将数据库重置到开发补丁或测试缺陷所需状态的能力，全由特定迁移中生成和/或修改的代码来管理。因此，作为开发者，你无需花费时间去回忆需要运行哪些脚本并进行测试，以确保表和其他对象结构符合当前补丁、修复或功能的要求。

## 从声明式转向命令式数据库编程

采用代码优先的数据库开发另一个重要概念是，我们正在有意识地转向命令式数据库编程，告别围绕数据库的声明式编程。

命令式编程的理念是，作为开发者，我们直接定义应该发生什么，从而锁定实现的细节，减少实现上的解释空间或变化。

声明式编程则是只关注最终结果，不管如何达到。在声明式范式中，只要达到预期的最终结果，实现的细节往往不那么清晰，也不那么受审视。

例如，围绕数据库的声明式开发方法可能像这样：你知道有一个表存储了某处定义的一些数据。你可以查询这些数据，或许再关联另一个表或一个视图来构建结果集，但只要数据能显示出来，如何渲染出来并不重要。另外，你大致可以指望表中某些字段包含重要信息，如姓名、年龄、出生日期、电子邮件，甚至可能还有电话号码，但这些字段可能已经变了，所以在依赖这些数据之前最好再确认一下。如果数据不存在或已更改，或许你可以请求将那些重要信息存储到某处，然后有人会构建数据库脚本，这样你最终就能获取到。

命令式方法则更为明确，而代码优先本质上无疑是命令式的。每个数据库结构都在代码中精确建模。这意味着你确切知道存在哪些表，以及这些表上有哪些字段。实际上，你可以轻松创建一个模型实例，该实例恰好包含正确的数据，并具有数据库中存在的精确限制，包括数据类型以及长度、范围等其他约束。此外，关系是直接定义的，因此你可以确信每个相关表中都存在外键，并且可以轻松查询和填充相关数据。

在大多数情况下，`Entity Framework` 一直带有一定的命令式特性，其结构定义良好。然而，代码优先的方法通过强制数据库符合特定要求，而不是依赖数据库端可能正确的实现，进一步巩固了命令式方法。

## 是时候见识代码优先数据库编程的实际应用了

既然你已经了解了采用代码优先方法的一些优势及其背后的原因，现在就该通过几项活动来深入学习。这些活动将帮助你进一步理解代码优先方法的工作原理，并领略这种方法赋予你的强大开发能力。

有一点你不会在这里看到的是：如何将代码优先方法引入一个已成熟的项目（例如，一个使用 `ADO.Net` 或未采用代码优先方法的旧版 `Entity Framework` 的遗留应用程序）。在这种情况下，整体方法与针对现有数据库使用代码优先方法（如第一项活动所示）是相同的。在遗留系统中，需要更新代码以开始使用 `Entity Framework` 进行新开发和维护开发，同时原有的连接和代码（例如 `ADO.Net` 实现）仍将保留，从而形成一种混合模式。

在接下来的两项活动中，你将研究在 `EFCore6` 的一个全新的绿地项目中使用代码优先方法。你还将使用 `EFCore6` 针对一个成熟数据库创建一个新的实现。

### 开始活动前的最后思考

在开始编写代码活动之前，我想花最后一点时间确保另外几点是清晰的。我们即将学习如何利用 `Entity Framework` 来处理 `EFCore6` 中的现有数据库和新数据库。

请注意，为了将重点放在 `Entity Framework` 的实际实现和使用上，我选择让本书中的启动项目以控制台应用程序的形式运行。这种简单化的方法不太可能与你实际项目中的工作方式相同。然而，学习如何创建 Web 控制器、在视图上显示数据、将信息渲染到 Xamarin 表单或其他类似的实际操作，超出了本书的范围。我相信，如果你是一名 Web 开发人员、Xamarin 开发人员、UWP 或 WPF 开发人员，你已经在这些领域具备了所需的技能（或者你所在的组织中很可能有资源可以学习）。因此，有意识地将这些活动中的 GUI 部分限制为最小实现，是为了让焦点集中在 `Entity Framework` 技术上，而不会因桌面、设备或 Web 开发的细节而混淆视听。

不过，这个选择也带来了一点小代价，我觉得有必要指出。如果你正在构建 WPF、UWP、Xamarin 和/或 `ASP.Net MVC` 的解决方案，这些项目模板很可能已经内置了工具，可以直接为你搭建出针对 `Entity Framework` 的实现，因此在这些情况下，你可能并不需要从头进行设置和以新方式工作。更常见的情况是，你遇到的项目中 `Entity Framework` 已经预先集成，或者由项目模板或你所在组织的技术架构师为你配置好了。即便如此，学习如何从零开始构建解决方案，将使你能够重新架构你的解决方案以实现更健壮的实现，同时也能让你接触到需要理解的活动组件，从而为 `Entity Framework` 打下更坚实的基础。通过这些活动，你很可能将掌握所需的一切，了解如何将 `EFCore6` 代码优先解决方案构建到任何新的 `.Net 6` 项目中，无论你是使用现有数据库还是新数据库。

## 活动 3-1：在 `EFCore6` 中针对现有数据库创建新的代码优先项目

在第一项活动中，你将针对一个现有数据库构建一个 `EFCore` 代码优先实现。这将让我们有机会了解，在一个成熟的商业环境中，面对一个可能已有其他业务线应用程序在使用的成熟数据库，启动一个新项目会是怎样的体验。

### 使用入门文件或第 2 章中的项目

首先，你将接着第 2 章结束时的内容继续，当时你已经使用 `Entity Framework Core` 针对 `AdventureWorks` 数据库构建了一个逆向工程数据库项目。

如果由于某种原因你没有这些文件，或者只是想重新开始，本书的代码资源中包含一个用于本活动的入门压缩包，名为 `EFCore_Activity03-1_StarterFiles`。

另一个需要注意的重要事项是：本活动假设你已在本地计算机上还原了 `AdventureWorks` 数据库的本地副本。如果你之前没有做过，请返回第 2 章末尾的活动 2-1，并确保已完成在计算机上还原 `AdventureWorks` 数据库的步骤。

永远记住，如果你使用了提供的任一文件集（入门版或最终版），则应仔细检查 `appsettings.json` 文件中的连接字符串是否正确设置。

我对第 2 章末尾（活动 2-1）的最终版本做了一点修改。这一修改允许为配置生成器使用单例类。这需要一个简单的更改：为 `ConfigurationSingletonBuilder` 添加一个新类，并使用单例模式从 `appsettings.json` 文件中获取配置，然后在 `Program` 文件的 `BuildOptions` 方法中调用单例来获取配置。如果你想更清楚地了解这一点，请查看 `EFCore_Activity0301` 的入门文件。

我做的另一项更改是：我将本章的项目命名为早期名称，而不是保留 `Activity0201` 项目名称。除了这两处更改之外，`Activity0301` 项目中的其他所有内容都与你在第 2 章末尾（活动 2-1）结束时的状态相同。永远记住，在任何时候，你都可以使用入门文件，也可以在完成本书中的活动时，查看和/或利用最终文件 `EFCore_Activity03-1_FinalFiles` 作为参考以澄清问题。

在这一点上，我假设你已经很熟悉如何启动 Visual Studio 并打开或运行项目，因此你将直接开始活动。

将生成器代码移至单例并非必需的任务；我这样做只是为了不让代码妨碍我们的学习。再次说明，如果你想了解如何实现，可以查看入门文件 `EFCore_Activity03-1_StarterFiles` 中的实现。

### 任务 1：开始活动

在第一个任务中，你将完成开始活动的准备工作，包括启动并运行项目，以及将项目设置为能够作为运行迁移的代码优先项目的模式。你还将快速查看数据库，记录本活动开始前的数据库状态。

#### 步骤 1：启动活动项目

首先，检查项目结构。基础项目应类似于图 3-1 所示。

```
../images/491632_2_En_3_Chapter/491632_2_En_3_Fig1_HTML.jpg
```

图 3-1

活动 3-1 的起始项目已准备就绪

请注意，解决方案预期包含两个项目：`EFCore_Activity0301`（或使用活动 2-1 代码时的 `EFCore_Activity0201`）和 `EFCore_DbLibrary`。如前所述，此版本额外将配置生成器移入单例中，这纯粹是为了视觉上的调整，并非出于学习目的的功能性选择。

打开项目并验证结构后，运行项目以确认一切正常。输出结果应为人员姓名列表，与上一章结尾的输出相同（参见图 3-2）。

```
../images/491632_2_En_3_Chapter/491632_2_En_3_Fig2_HTML.jpg
```

图 3-2

初始运行时项目的预期输出如上所示

#### 步骤 2：确保项目已准备好使用 `EFCore5`

# 在此步骤中，您将确保项目已准备好运行迁移。项目已启动并运行，说明它可以利用 EFCore6 并使用逆向工程生成的 `AdventureWorksContext` 与数据库交互。接下来需要确保能够使用迁移功能。

首先，验证所有正确的 NuGet 包都已安装。导航至 `工具` ➤ `NuGet 包管理器` ➤ `管理解决方案的 NuGet 包`，然后选择 `已安装` 选项卡。您的项目应包含类似于图 3-3 所示的包（v6.x.x – 使用最新版本）。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig3_HTML.jpg](img/491632_2_En_3_Fig3_HTML.jpg)

图 3-3

使用“管理解决方案的 NuGet 包”选项列出的活动项目 NuGet 包

请验证 `EFCore_Activity` 项目至少包含以下所有包：

*   `Microsoft.EntityFrameworkCore`

*   `Microsoft.EntityFrameworkCore.Design`

*   `Microsoft.EntityFrameworkCore.SqlServer`

*   `Microsoft.EntityFrameworkCore.Tools`

您还会包含一些扩展包，但上述 `EFCore` 包对于本活动的后续部分至关重要。

## 任务 2：创建并审查初始迁移

在此任务中，您将创建并审查初始迁移。这将帮助您学习创建迁移所需的命令，并理解在代码优先的数据库开发方法中迁移的工作原理。

### 步骤 1：尝试创建新迁移

在此步骤中，您将开始尝试创建新迁移，并了解 `add-migration` 命令，但尝试创建迁移时最终会出错。这是为了学习目的而设计的体验。

为了使用代码优先方法，您需要学习如何处理迁移。第一个迁移通常命名为类似“*Initial_Migration*”的名称。处理迁移时，您将使用*包管理器控制台 (PMC)* 来运行命令。运行迁移的命令是 `add-migration`，后跟迁移的名称。通常，迁移名称中不应包含空格，因为它还会创建一个具有相似名称的文件。因此，初始迁移的命令可能如下所示：

```
add-migration Initial_Migration
```

首先打开 PMC 对话框（它将出现在 VS IDE 的底部）。要打开 PMC，请使用菜单 `工具` ➤ `NuGet 包管理器` ➤ `包管理器控制台`。务必选择包含 `DBContext` 的项目来运行命令。默认情况下，可能选中了 `EFCore_Activity` 项目，因此您需要选择 `DBLibrary` 项目。如果不这样做，运行添加迁移的命令将会出错。选中 `EFCore_Activity0301` 项目（错误项目）后，在 PMC 提示符下键入如下命令：`add-migration Initial_Migration`。产生的错误如图 3-4 所示。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig4_HTML.jpg](img/491632_2_En_3_Fig4_HTML.jpg)

图 3-4

如果选错项目，PMC 在尝试运行代码优先迁移命令时会输出错误

产生的错误信息说明了所有需要了解的内容：

*在程序集 `'EFCore_Activity0301'` 中未找到 `DbContext`。请确保使用了正确的程序集，并且该类型既不是抽象类也不是泛型类。*

### 步骤 2：创建初始迁移

在此步骤中，您将使用 PMC 中的 `add-migration` 命令创建初始迁移。

要纠正上一步的错误，请在 PMC 顶部中央的“默认项目:”下拉列表中选择正确的项目，即下拉列表中的 `EFCore_DbLibrary` 项目。选中正确项目后，再次运行 `add-migration` 命令（按上箭头键可以轻松调出之前运行过的命令）。生成的输出如图 3-5 所示。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig5_HTML.jpg](img/491632_2_En_3_Fig5_HTML.jpg)

图 3-5

选中正确项目后命令执行成功

现在初始迁移已按预期创建。请注意，在解决方案资源管理器中，创建了一个带有时间戳和日期戳以及您命名的迁移名称的文件，如图 3-6 所示（您的时间戳/日期戳显然会不同）。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig6_HTML.jpg](img/491632_2_En_3_Fig6_HTML.jpg)

图 3-6

命令成功执行后，将创建初始迁移文件 `YYYYMMDDHHMMSS_migration_name`

## 任务 3：注释掉初始迁移，运行更新，并检查数据库

在此任务中，您首先将注释掉初始迁移，因为您的数据库实际上已经存在。然后，您将学习应用迁移需要做什么，并运行命令将初始迁移（已被注释）应用到数据库。最后，通过检查数据库来查看发生了什么变化。

### 步骤 1：检查初始迁移，然后注释掉 `Up` 方法，并删除 `Down` 方法中的代码

点击上一个任务中生成的迁移文件。你会看到迁移中包含多个命令。这立刻告诉了你几件事。

最重要的一点是：你可以在一次迁移中执行多个命令。此外，你还可以执行确保架构存在、创建表、修改表、创建和修改索引、存储过程，或者直接运行原始脚本的命令。在本书后续的练习中，你将有机会看到所有这些用法。

第二点提示是：不会迁移任何数据。本次迁移仅针对数据库架构，不会在迁移过程中创建数据。你可以通过运行原始脚本在迁移中创建数据，但有更好的数据填充方法，本书后面也会介绍。

仔细查看迁移文件，创建数据库架构所需的所有内容都在第一个方法 `Up` 方法中编写成了脚本。`Up` 方法始终是包含正向运行迁移代码的地方。

在初始迁移开始时，`Up` 方法中的命令如下：

```
migrationBuilder.EnsureSchema(
name: "Person");
```

这里使用 `migrationBuilder` 对象（执行器）运行一个命令，确保本例中 `Person` 的架构存在。

再往下滚动一点，另一个命令写道：

```
migrationBuilder.CreateTable(
name: "AddressType",
schema: "Person",
columns: table => new
{
```

该命令明确创建 `AddressType` 表，此处未显示的命令其余部分则用于创建列、约束以及其他相关表信息。

在迁移的后半部分，开始出现创建索引的语句。使用 `Ctrl+Shift+F` 查找文本“`migrationBuilder.CreateIndex`”。创建新索引的语句类似如下：

```
migrationBuilder.CreateIndex(
name: "AK_Address_rowguid",
schema: "Person",
table: "Address",
column: "rowguid",
unique: true);
```

继续往下看，你会发现还有一个 `Down` 方法。在 `Down` 方法中，`Up` 方法里执行的命令被回滚。当你回滚迁移时，执行的就是 `Down` 方法，它会将对象恢复到本次迁移之前的状态。

可以看到，`Down` 方法中存在多条 `Drop` 语句。对于现有数据库来说，这显然是有问题的。由于第一次迁移是针对现有数据库运行的，几乎不太可能需要运行 `Down` 方法，而且在生产环境中运行它更可能引发重大问题。因此，你首先要做的就是删除 `Down` 方法中的所有代码。这也提醒你：生成的代码并不总是必须保留才能让程序正常工作。事实上，有些团队从不运行 `Down` 方法，他们可能会删除每次迁移中所有生成的代码，以避免任何潜在问题。虽然我个人不推荐这种做法，但可以认为，在你的组织中采用“向前回滚”的方式也许是正确的。

现在花点时间删除 `Down` 方法中的代码，并添加一条注释，例如：

`//Down method should likely never be run on an existing database for the first migration.`

预期代码如图 3-7 所示。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig7_HTML.jpg](img/491632_2_En_3_Fig7_HTML.jpg)

图 3-7

初始迁移的 `Down` 方法中生成的代码被删除，替换为一行注释

现在你已经准备好了一个迁移，可能会忍不住直接运行它。这将是一个非常严重的错误，因为初始搭建的迁移中包含大量计划创建的表，而这些表在你的数据库中已经存在。实际上，在当前配置下，运行迁移很可能会失败，因为表已经存在了。

还记得之前讨论的使用代码优先方法的利弊吗？这就是其中一个小小的缺点。目前，数据库中没有应用任何迁移，所以迁移构建器认为你需要创建所有表。但是你的数据库已经包含了所有表，因此你需要确保迁移不会尝试重新创建它们。

那么下一步该怎么做？有几种方法可以尝试。一种方法是注释掉 `Up` 方法中的所有内容，然后使用 `update-database` 命令应用迁移。

这种方法可行，但会带来一个问题：下一个开发者怎么办？再下一个呢？尤其是当他们的机器上没有现有数据库的副本，需要从头开始时。

既然你的数据库已经存在，就没有必要按原样生成这些表。你可以假设其他开发者也能获取备份并还原到自己的机器上。因此，继续注释掉 `Up` 方法中的代码。

另一种潜在的解决方案是让调用具有幂等性，仅当表或索引不存在时才运行创建表和索引的语句。

幂等操作是指可以执行多次的操作，只要输入条件相同，输出结果总是相同。

让这个第一次迁移变得幂等并非易事，因为每个对象都需要包裹在 `IF NOT EXISTS` 语句中，这样迁移只会在对象不存在时运行 `CREATE` 语句。这并不是说不能这样做，在实际项目中你可能确实想这么做。对于本次练习，你可以假设，就像之前一样，你的团队成员也会还原备份。因此，你可以放心地注释掉 `Up` 方法中的代码。

现在继续注释掉 `Up` 方法中的代码。最终结果是 `Up` 方法被完全注释掉，`Down` 方法中只有一条注释，没有代码。本质上，第一次迁移目前什么都不做，而这正是本例中你想要的效果。

### 任务 4：添加新迁移、检查、删除，然后添加真正的迁移

在本活动的最后一个任务中，您将先在不做任何更改的情况下添加一个新迁移，然后了解如何检查和删除该迁移。接着，您将进行一次真实的数据库更改，并为此更改添加迁移。最后，通过应用真正的迁移来完成任务，以证明您已成功开始使用 EFCore6 以代码优先的方式处理现有数据库。

#### 步骤 1：在不做任何更改的情况下添加新迁移、检查并删除它

每当您创建了代码优先的数据库架构更改时，都需要迁移数据库。然而，如果没有任何更改，创建新迁移将生成一个空迁移。

这正是您想要的状态。您需要确认当前数据库是最新的，且没有挂起的更改。事实上，如果存在不匹配的挂起更改并尝试添加新迁移，您将收到错误，提示需要先解决挂起的更改。

在此步骤中，您将创建一个新迁移，以确保数据库是最新的且没有挂起的更改。

按如下方式运行命令：

```
add-migration testing-db-state
```

**警告**

此时请勿运行 `update-database` 命令。

此 `add-migration` 命令将创建一个新迁移。如果一切正常，您的迁移将是空的。如果由于某种原因迁移不为空，请检查生成的迁移更改，并确定是应用它们，还是需要重置某些代码（例如，如果您修改了某个模型类导致列更改，或添加了一个会触发表更改的类）。

预期结果如图 3-11 所示。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig11_HTML.jpg](img/491632_2_En_3_Fig11_HTML.jpg)

图 3-11

由于没有挂起的更改，生成的迁移是空的

因为没有挂起的更改，直接删除此迁移即可。注意 PMC 中有一条提示：“要撤消此操作，请使用 `Remove-Migration`。”这正是您应该做的。在这种情况下，既然没有挂起的更改，只需删除迁移。

请注意，一旦迁移通过 `update-database` 命令应用，就不能在 EFCore6 中简单地将其删除。如果已应用迁移，必须首先使用语法 `update-database -migration <migration_id_here>` 回滚更改来修改数据库（参见步骤 3）。

运行命令 `remove-migration`，它将删除您尚未应用的迁移。图 3-12 显示了运行 `remove-migration` 命令的结果，该命令实际上会还原并删除迁移。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig12_HTML.jpg](img/491632_2_En_3_Fig12_HTML.jpg)

图 3-12

通过 `remove-migration` 命令有效删除了迁移

#### 步骤 2：进行代码更改，然后添加新迁移并更新数据库

接下来，你将进行一次简单的代码更改，该更改会触发迁移需求，然后添加并运行迁移。

首先创建一个新对象，该对象将作为数据库中的表。在 `EFCore_DbLibrary` 项目中，新建一个名为 `ImprovementPlan` 的类，放在名为 `ImprovementPlan.cs` 的代码文件或类文件中。虽然你不会在解决方案中使用它，但可以设想这样一个场景：你需要将员工与改进计划关联起来，而该计划最终会包含一些子类，用于建模可作为改进计划一部分的指标。

在这个例子中，你将从一个简单的类开始，该类用于建模改进计划的名称和该计划将分配给哪个员工 ID，同时包含计划的开始和结束日期。为此，在刚添加的新类中，添加以下代码：

```
public class ImprovementPlan
{
    [Key]
    [ForeignKey("Employee")]
    public int BusinessEntityId { get; set; }
    public virtual Employee Employee { get; set; }
    [Required]
    public DateTime PlanStart { get; set; }
    public DateTime PlanComplete => PlanStart.AddDays(90);
}
```

为清晰起见，完整的文件如图 3-13 所示。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig13_HTML.jpg](img/491632_2_En_3_Fig13_HTML.jpg)

图 3-13

`ImprovementPlan` 类已准备好作为新表迁移到数据库

添加代码后，还需要将新模型添加到 `DBContext` 中。在 `AdventureWorksContext` 中，于 `OnConfiguring` 方法之前（使用搜索找到“OnConfiguring”）添加以下代码：

```
public virtual DbSet<ImprovementPlan> ImprovementPlans {get;set;}
```

代码就位后，返回 PMC 并运行命令 `add-migration create_improvement_plans`。

运行此命令将生成一个新迁移，如图 3-14 所示。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig14_HTML.jpg](img/491632_2_En_3_Fig14_HTML.jpg)

图 3-14

为将要添加到现有数据库的新表 `ImprovementPlans` 创建了一个迁移

接下来，运行 `update-database` 命令以应用迁移。命令完成且迁移应用后，检查数据库以查看新表（参见图 3-15）。该表将包含预期的列和关系。注意，你可能需要在 SSMS 中刷新数据库才能看到新表。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig15_HTML.jpg](img/491632_2_En_3_Fig15_HTML.jpg)

图 3-15

应用迁移后，数据库中创建了 `ImprovementPlans` 表

此操作进一步证明了你已正确设置现有数据库以使用代码优先方法工作。

### 步骤 3：回滚更改并移除迁移，然后移除代码更改

为了完成本次练习，你将回滚刚刚运行的迁移，然后删除新模型文件并重置 `AdventureWorksContext`，以便将来需要对此数据库进行更改和迁移时，不会有任何挂起的更改。

尽管你已经成功设置了新实体并使用它，但你实际上并不希望该实体留在数据库中，因此需要将其移除。这也模拟了任何一种你创建了更改并希望回滚的情况。

由于更改已经应用，你不能直接运行 `remove-migration` 命令，因为一旦迁移在数据库中被应用，该命令将无法工作。你需要做的第一件事是回滚到之前的某个迁移。为此，找到你想要保留的最后一个有效迁移，在本例中应该是之前应用的类似 `initial_migration` 的迁移。你需要该迁移在数据库中存储的完整名称。回顾图 3-15，前一个迁移的名称是 `20210525021627_Initial_Migration`。

注意

迁移名称以日期时间戳开头，格式为 `YYYYMMDDHHMMSS`。因此，你的迁移名称不会与这里显示的完全相同，而是以你创建迁移时的日期和时间开头。

要回滚到任意之前的迁移，只需运行命令 `update-database -migration <migration_id_here>`。在本例中：

```
update-database -migration  20210525021627_Initial_Migration
```

运行此命令将回滚到之前的迁移。

你可以一次回滚多个迁移。这在需要回滚多个迁移时很有用，这些迁移的 `Down` 方法将按顺序执行。如果出现错误，遇到错误时操作将中止。

图 3-16 显示了命令执行时的样子。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig16_HTML.jpg](img/491632_2_En_3_Fig16_HTML.jpg)

图 3-16

`update-database -migration <target>` 命令将回滚任意数量的迁移。图中显示的是回滚到初始迁移

现在迁移已成功回滚，检查你的数据库以确保表已消失，并且迁移表中不再列出你之前创建的迁移。确认迁移已成功回滚后，运行 `remove-migration` 命令以删除你之前创建的迁移，如图 3-17 所示。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig17_HTML.jpg](img/491632_2_En_3_Fig17_HTML.jpg)

图 3-17

回滚后不再应用的迁移现在可以安全移除

现在你已经学会了如何处理迁移，以及在迁移出现问题或实际上不需要该迁移时如何回滚任何更改。

为了清理你的解决方案，请删除 `ImprovementPlan` 类，并记得从 `AdventureWorksContext` 中删除代码行 `DbSet<ImprovementPlan> ImprovementPlans { get; set; }`。清理并生成项目，确保没有残留错误。如果希望更进一步，可以添加一个新迁移，确保 `Up` 和/或 `Down` 方法中没有生成任何代码，然后直接移除该迁移。

## 活动 3-1 总结

在此活动中，你学习了如何创建一个使用遗留（现有）数据库的新项目，然后设置该项目对更改使用代码优先方法。你通过创建初始迁移并使其不执行任何实际操作完成了第一部分，这样未来的迁移就不会一直尝试创建已经存在的数据库表，并且运行回滚操作也不会意外删除现有数据库中的所有表。

然后你学习了如何创建新实体并将其添加到 `DBContext` 中，以便通过迁移在数据库中创建新表。接着你添加并应用了迁移，检查了数据库更改，最后回滚了更改并清理了代码。通过这种方式，你快速学会了如何正向和反向使用代码优先迁移，并且进一步证明了你可以针对现有的遗留数据库执行此操作。

## 活动 3-2：在 `EFCore6` 中新建一个代码优先项目

在第二个活动中，你将在 `EFCore6` 中新建一个代码优先项目。首先，你将启动一个具有新目标和配置的新项目，本书后续内容都将基于这个项目进行扩展。

你将从像之前一样在配置文件中设置连接字符串开始，然后针对一个新数据库继续使用代码优先的方式开展工作。

虽然你可能已经有类似的代码，但这个活动的起点可能会让你感到困惑。因此，我建议你直接使用 `EFCore6_Activity03-2_StarterFiles` 项目中的文件，该项目已预先配置了一个代码库和控制台启动项目。

在开始本项目时，你可以使用“管理解决方案的 NuGet 包”对话框，将 `EFCore6` 包更新到最新版本，因为在你学习本活动时很可能已有新版本发布。

### 任务 1：新建一个用于管理库存的项目

在这个活动中，你将构建一个简单的数据库，最终它会发展成用于管理库存的系统。你将在本书后续内容中基于这个项目进行扩展。库存物品可以是家中任何物品，比如一批电影、书籍或桌游，也可以包括电脑、相机或衣物等。

如果你正在使用启动文件，请直接跳到任务 2。任务 1 将快速展示如何从头构建库存项目的启动文件。这将是最后一次演示，但该技巧你可能在后续活动中会用到。

#### 步骤 1：新建项目

要从头开始，请创建一个新的 .Net Core 控制台项目，并将其命名为 `EFCore_Activity0302`。

首先打开 Visual Studio，选择“创建新项目”。在对话框打开后，选择一个 .Net Core 控制台应用程序，为其正确命名，并保存在便于日后查找的位置。图 [3-18]（#fig18）展示了新项目配置对话框应显示的类似结果（你保存文件的文件夹位置除外）。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig18_HTML.jpg](img/491632_2_En_3_Fig18_HTML.jpg)

图 3-18

显示了“配置新项目”对话框，正在创建新的 .Net Core 控制台项目

项目创建完成后，右键单击项目名称打开项目属性。在项目属性中，将目标框架更改为 .NET 6.0（如果已预设，请确保目标为 .NET 6.0；见图 [3-19]（#fig19））。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig19_HTML.jpg](img/491632_2_En_3_Fig19_HTML.jpg)

图 3-19

目标框架设置为 .NET 6.0

将框架设置为 .Net 6 后，你需要引入以下将用于解决方案的 NuGet 包：

*   `Microsoft.Extensions.Configuration`

*   `Microsoft.Extensions.Configuration.FileExtensions`

*   `Microsoft.Extensions.Configuration.Json`

*   `Microsoft.EntityFrameworkCore`

*   `Microsoft.EntityFrameworkCore.Design`

*   `Microsoft.EntityFrameworkCore.SqlServer`

*   `Microsoft.EntityFrameworkCore.Tools`

所有这些包都可以在“管理解决方案的 NuGet 包”对话框中轻松找到（参见图 [3-20]（#fig20））。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig20_HTML.jpg](img/491632_2_En_3_Fig20_HTML.jpg)

图 3-20

所需的 NuGet 包已添加到新项目中

此外，快速添加这些包的方法是：将以下 xml 添加到你的 `EFCore_Activity0302` 项目文件中：

```xml
<ItemGroup>
  <PackageReference Include="Microsoft.Extensions.Configuration" Version="6.0.0" />
  <PackageReference Include="Microsoft.Extensions.Configuration.FileExtensions" Version="6.0.0" />
  <PackageReference Include="Microsoft.Extensions.Configuration.Json" Version="6.0.0" />
  <PackageReference Include="Microsoft.EntityFrameworkCore" Version="6.0.0" />
  <PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="6.0.0">
    <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
    <PrivateAssets>all</PrivateAssets>
  </PackageReference>
  <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="6.0.0" />
  <PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="6.0.0">
    <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
    <PrivateAssets>all</PrivateAssets>
  </PackageReference>
</ItemGroup>
```

如果在项目文件中使用这段代码，你应该使用 NuGet 包管理器中的“更新”选项卡来更新版本，因为在阅读本书时，很可能已有更新的版本。

接下来的几个步骤代码量较大。如果你无法复制/粘贴代码，或者操作偏离了轨道，请记住，你随时可以查看启动文件中的代码并进行比较，以找出任何出错或未能按预期实现的地方。

接下来，创建一个名为 `ConfigurationBuilderSingleton.cs` 的新类文件，并将以下代码放入其中：

```
private static ConfigurationBuilderSingleton _instance = null;
private static readonly object instanceLock = new object();
private static IConfigurationRoot _configuration;
private ConfigurationBuilderSingleton()
{
var builder = new ConfigurationBuilder()
.SetBasePath(Directory.GetCurrentDirectory())
.AddJsonFile("appsettings.json", optional: true, reloadOnChange: true);
_configuration = builder.Build();
}
public static ConfigurationBuilderSingleton Instance
{
get
{
lock (instanceLock)
{
if (_instance == null)
{
_instance = new ConfigurationBuilderSingleton();
}
return _instance;
}
}
}
public static IConfigurationRoot ConfigurationRoot
{
get
{
if (_configuration == null) { var x = Instance; }
return _configuration;
}
}
```

这将创建配置构建器单例代码，以便于轻松加载配置文件。此外，将类更改为 `public sealed class`，使其无法通过继承进一步修改。你还需要为 `IConfigurationRoot` 和 `Directory` 解析几个依赖项。类顶部的 `using` 语句可以替换为仅包含以下两个 `using` 语句：

```
using Microsoft.Extensions.Configuration;
using System.IO;
```

此时，你可以花点时间保存并生成项目，以确保当前没有任何错误。

如果你希望确保在后续步骤中出现问题时能恢复到当前状态，这也是添加源代码控制的好时机。通过 Visual Studio 中的控件、命令行或你选择的 GIT IDE，可以轻松添加一个新的 GIT 仓库。你还需要确保为 Visual Studio 项目添加一个 `.gitignore` 文件，以避免将不希望在仓库中的文件签入。

接下来，添加配置文件 `appsettings.json`。将以下 JSON 格式的代码放入新文件中：

```
{
"ConnectionStrings": {
"InventoryManager": "Data Source=localhost;Initial Catalog= InventoryManagerDb;Trusted_Connection=True"
}
}
```

你可能从这里的连接字符串推断出，你很快就会创建一个名为 `InventoryDb` 的新数据库。

确保将 `appsettings.json` 文件设置为 `内容` 和 `如果较新则复制`（或 `始终复制`），如图 [3-21] 所示。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig21_HTML.jpg](img/491632_2_En_3_Fig21_HTML.jpg)

图 3-21

确保 `appsettings.json` 文件被配置为 `内容`，并将在项目生成时复制到输出目录

打开 `Program.cs` 文件，并将现有的程序类代码替换为以下代码：

```
public class Program
{
private static IConfigurationRoot _configuration;
//private static DbContextOptionsBuilder _optionsBuilder;
static void Main(string[] args)
{
BuildOptions();
}
static void BuildOptions()
{
_configuration = ConfigurationBuilderSingleton.ConfigurationRoot;
//_optionsBuilder = new DbContextOptionsBuilder();
//_optionsBuilder.UseSqlServer(_configuration.GetConnectionString("InventoryManager"));
}
}
```

保存并生成项目。可以运行它——尽管还没有任何操作。注意，有几行代码被有意注释掉了，你需要通过在文件顶部添加 `using` 语句 `using Microsoft.Extensions.Configuration` 来解析 `IConfigurationRoot` 变量的 `using` 语句。

### 步骤 2：使用代码优先方法创建新数据库

如果你已经完成了前面章节中的活动，你在第 1 章的活动 1-1 中创建了一个简单的代码库，应该命名为类似 `EFCore_DbLibrary` 的名称。

此时，你将需要使用该项目。如果你尚未构建该项目，应回顾活动 1-1，或直接使用本活动提供的起始文件。

复制活动 1-1 中创建的项目，并将其放在当前活动 3-2 项目的解决方案所在的同一文件夹中。为清晰起见，你应该有两个文件夹和解决方案，如图 [3-22] 所示。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig22_HTML.jpg](img/491632_2_En_3_Fig22_HTML.jpg)

图 3-22

来自活动 1-1 的原始代码库被复制到活动 3-2 的新项目文件夹中

复制项目文件夹后，将现有项目添加到解决方案中，然后将项目引用添加到解决方案中的主项目，以包含你刚刚复制的 `EFCore_DBLibrary` 项目。你可以通过右键单击解决方案并选择 `添加` ➤ `现有项目` 轻松完成此操作（参见图 [3-23]）。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig23_HTML.jpg](img/491632_2_En_3_Fig23_HTML.jpg)

图 3-23

向解决方案添加现有项目

接下来浏览到文件夹以找到项目，然后选择项目并打开它（参见图 [3-24]）。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig24_HTML.jpg](img/491632_2_En_3_Fig24_HTML.jpg)

图 3-24

选择要添加到现有解决方案的项目

添加项目后，你需要在 `EFCore_Activity0302` 项目中将其添加为项目引用。右键单击活动项目，选择 `添加` ➤ `项目引用`（参见图 [3-25]）。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig25_HTML.jpg](img/491632_2_En_3_Fig25_HTML.jpg)

图 3-25

将 DBLibrary 项目作为项目引用添加到活动项目中

勾选 `EFCore_DBLibrary` 项目，然后按“确定”完成操作（如图 [3-26] 所示）。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig26_HTML.jpg](img/491632_2_En_3_Fig26_HTML.jpg)

图 3-26

完成将 DBLibrary 项目作为项目引用添加到活动项目的过程

在 DBLibrary 项目中，通过右键单击并选择“重命名”（参见图 [3-27]）或按 `F2` 键，将当前文件 `ApplicationDbContext.cs` 重命名为 `InventoryDbContext.cs`。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig27_HTML.jpg](img/491632_2_En_3_Fig27_HTML.jpg)

图 3-27

重命名 `ApplicationDbContext`

当提示时，通过在图 [3-28] 所示的对话框中选择“是”来同时重命名所有引用。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig28_HTML.jpg](img/491632_2_En_3_Fig28_HTML.jpg)

图 3-28

重命名类文件时允许项目重命名引用

最后，返回 `Program.cs` 文件，取消注释 `_optionsBuilder` 变量以及在 `BuildOptions` 方法中引用它的两行代码，然后解析 `InventoryDbContext` 的 using 语句。

为清晰起见，`Program.cs` 文件如图 [3-29] 所示。检查代码，确保保存并生成项目，以确认当前没有错误。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig29_HTML.png](img/491632_2_En_3_Fig29_HTML.png)

图 3-29 为清晰起见，显示了 `Program.cs` 文件，项目已准备就绪

现在你的项目已设置完毕，可以开始使用代码优先方法针对新数据库编写代码了。如果你还没有将项目建立到 GIT 仓库中，现在正是绝佳时机。

## 任务 2：为数据库模型添加新库——“代码优先”中的代码

在此任务中，你将构建代码优先的模型项目，用于存储最终将建模数据库模式的代码。最佳实践是将此代码放在自己的项目中，因为这将允许你在需要时在其他项目中重用这些代码。

### 步骤 1：新建项目库

在任务 2 的第一步中，你需要创建一个新的可重用代码库来存放数据库模型。这些模型只是 C#中的类，用于定义将转换为数据库架构的属性。

首先，右键单击解决方案，选择`添加` ➤ `新建项目`（见图 3-30）。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig30_HTML.jpg](img/491632_2_En_3_Fig30_HTML.jpg)

图 3-30 要创建新项目，只需向解决方案中添加一个新项目，如下所示

在项目类型中选择`类库`，如图 3-31 所示，然后点击“下一步”。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig31_HTML.jpg](img/491632_2_En_3_Fig31_HTML.jpg)

图 3-31 向现有解决方案添加新的类库

将类库项目命名为`InventoryModels`，并将其保存在解决方案所在的根文件夹中（这将创建一个包含项目信息的文件夹）。

例如，图 3-32 显示了项目应如何命名，并与其他项目文件夹存放在同一位置。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig32_HTML.jpg](img/491632_2_En_3_Fig32_HTML.jpg)

图 3-32 项目应命名为`InventoryModels`，并与其他项目文件夹存放在同一位置

当出现提示时，请确保选择`.NET 6.0`作为目标框架，然后单击`创建`按钮。

### 步骤 2：将自动生成的`Class1`更新为`Item`对象

创建项目后，你会看到一个名为`Class1.cs`的类。右键单击（或选中类后按`F2`）并将其重命名为`Item.cs`。当出现提示时，选择“是”以更新引用。

将公共类`Item`更新为包含以下类代码，其中包含两个属性：一个`int Id`和一个`string Name`：

```csharp
public class Item
{
    public int Id { get; set; }
    public string Name { get; set; }
}
```

为清晰起见，项目中的代码和类如图 3-33 所示。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig33_HTML.jpg](img/491632_2_En_3_Fig33_HTML.jpg)

图 3-33 `Item`类已创建，包含`Id`和`Name`两个属性

你将在迁移中创建`Item`对象，并在活动结束前确保这个新对象能够在数据库中使用。不过，关于此对象有几点说明。就目前而言，这段代码并不完善，原因在于它过于基础。首先要注意的是，这些字段没有任何约束。例如，`Id`将成为`主键`，因此它应该始终是一个正整数。`Name`字段是一个字符串，目前没有长度限制或对名称的要求（它可以是 null，也可以是长度为 0 的字符串——顺便说一句，这两者并不相同）。

不用担心，在接下来的几章中你将有机会学习如何改进这些字段；并且你将有机会了解 null 和空字符串之间的区别，以及为什么它们不是一回事。目前，只需注意这个设计是简化的，并不代表生产代码，但它将为你的库存系统提供一个很好的起点。

### 步骤 3：将项目设置为（或确保它是）.NET 5 库

为了确保兼容性以及使用.NET 6 库，右键单击你新建的`InventoryModels`项目，然后选择`属性`。当属性窗口打开时，确保目标框架设置为`.NET 6.0`。完成这些更改后，代码就准备好可以在你的数据库库中使用了。

## 任务 3：引用`InventoryModels`项目并使用它创建迁移

在此任务中，你将通过引用`EFCore_DbLibrary`项目中的新项目，然后将`Item`添加到`InventoryDbContext`中。代码就位后，你将创建迁移并更新数据库。最后通过检查数据库来确保表已按预期创建。

### 步骤 1：为`EFCore_DbLibrary`添加对`InventoryModels`的项目引用

项目创建完成后，你需要在`DbLibrary`项目中使用它。为此，右键单击`EFCore_DbLibrary`项目，选择`添加` ➤ `项目引用`，然后勾选`InventoryModels`旁边的复选框并点击`确定`。添加项目引用的操作如图 3-34 所示。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig34_HTML.jpg](img/491632_2_En_3_Fig34_HTML.jpg)

图 3-34 将`InventoryModels`项目的项目引用添加到`EFCore_DbLibrary`项目

继续生成项目以确保没有错误。此外，如果你在使用代码仓库，此时可以提交更改，作为一个便于回滚或重置目标的提交点。

### 步骤 2：将`Item`类添加到`InventoryDbContext`

第二步，你需要让数据库上下文知道需要一个新的实体来映射上一个任务中创建的`Item`类。如果不在数据库上下文中将新实体添加为`DBSet<T>`，你的解决方案将会忽略它们。这是一件好事，因为你可能不希望为创建的每个模型都生成一个表。然而，我记不清有多少次我忘记添加实体、创建了迁移，然后不得不删除空的迁移并确保将实体添加到应用程序的数据库上下文中。

在`EFCore_DbLibrary`项目中，双击打开`InventoryDbContext.cs`文件。在此文件的`InventoryDbContext`类中，只需在第一个大括号之后、默认空构造函数的注释或声明之前添加以下代码：

```csharp
public DbSet<Item> Items { get; set; }
```

添加这段代码还会强制你需要解析`Item`类的引用。现在解析 using 语句，这样就不会出现任何错误。完成后，你将在`InventoryDbContext.cs`文件的顶部看到以下 using 语句：

```csharp
using InventoryModels;
using Microsoft.EntityFrameworkCore;
using System;
```

目前，`using System`这个 using 语句不是必需的，你可以选择移除它。

为清晰起见，代码如图 3-35 所示。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig35_HTML.jpg](img/491632_2_En_3_Fig35_HTML.jpg)

图 3-35 为清晰起见，显示了`InventoryDbContext`的代码，包括对`Items`的`DBSet`声明

请注意，你添加的代码是针对`Item`的`DbSet`，并且你将属性命名为`Items`。`DbSet`使用泛型，允许你注入`DbSet`的类型以映射到任何模型。此外，属性名称按照约定用于创建数据库表名。因此添加这段代码后，你可以预期新的迁移将需要添加`Items`表，并且该迁移将包含添加到该表中的列，这些列映射到`Item`类中的每个属性。

### 步骤 3：将 `EFCore5_DbLibrary` 项目配置为使用代码优先数据库方法的独立库

目前，`EFCore_DbLibrary` 项目还不能作为一个独立项目使用。主要原因是它目前没有任何方式确定要连接哪个数据库，并且 `InventoryDbContext` 也未正确配置以针对任何数据库工作。

要解决此问题，在尝试使用代码优先方法之前，需要对项目执行几项操作。

为了查看问题，现在尝试添加一个迁移。使用 *PMC*，确保选中的项目是 `EFCore_DbLibrary`，然后使用 `add-migration` 命令创建一个新迁移。这是初始迁移，因此你可以使用类似下面的命令：

```
## 步骤 4：将连接字符串移出 `EFCore5_DbLibrary` 项目

虽然你可以继续操作，但最好将连接字符串从代码中移到配置文件中。事实上，即使是 VS IDE 也在上一个活动中给出了警告（回顾图 [3-37]），其中指出：

```
#warning To protect potentially sensitive information in your connection string, you should move it out of source code. You can avoid scaffolding the connection string by using the Name= syntax to read it from configuration - see [`go.microsoft.com/fwlink/?linkid=2131148`](https://go.microsoft.com/fwlink/%253Flinkid%253D2131148). For more guidance on storing connection strings, see [`go.microsoft.com/fwlink/?LinkId=723263`](http://go.microsoft.com/fwlink/%253FLinkId%253D723263).
```

要解决此问题，你只需快速完成几件事。

首先，你应该已经打开了“管理解决方案的 NuGet 包”对话框，如果没有，请重新打开它。你需要将三个 `Microsoft.Extensions.Configuration` 包的引用添加到 `EFCore5_DbLibrary` 项目中。选择以下每个包并将其安装到 `EFCore_DBLibrary` 项目中：

*   `Microsoft.Extensions.Configuration`

*   `Microsoft.Extensions.Configuration.FileExtensions`

*   `Microsoft.Extensions.Configuration.Json`

接下来，需要一个类级别的配置变量。将以下代码添加到 `InventoryDbContext` 类的顶部，就在之前添加的 `Items` 属性声明之前：

```
private static IConfigurationRoot _configuration;
```

为了使用该文件，将 `InventoryDbContext` 中 `OnConfiguring` 方法内的代码更新为以下内容：

```
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
{
    if (!optionsBuilder.IsConfigured)
    {
        var builder = new ConfigurationBuilder()
            .SetBasePath(Directory.GetCurrentDirectory())
            .AddJsonFile("appsettings.json", optional: true, reloadOnChange: true);
        _configuration = builder.Build();
        var cnstr = _configuration.GetConnectionString("InventoryManager");
        optionsBuilder.UseSqlServer(cnstr);
    }
}
```

这将需要添加几个 using 语句。图 [3-39] 显示了当前所需的 using 语句以及其余代码，以便清晰起见。它们是：

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig39_HTML.jpg](img/491632_2_En_3_Fig39_HTML.jpg)

图 3-39

`InventoryDbContext` 类现在被设置为一个独立类，带有允许连接数据库的配置文件，并且完成了重写的 `OnConfiguring` 方法

```
using InventoryModels;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using System.IO;
```

## 步骤 5：为库存系统创建新迁移

在此步骤中，你将为 `InventoryManager` 系统添加迁移。由于当前没有迁移，这将是为此解决方案创建的第一个迁移。

再次运行上一步中使用过的命令。在 PMC 中按上箭头键即可访问该命令，为清晰起见，该命令应为：

```
add-migration initial_setup_create_items_table
```

如你所见，会生成一个错误（见图 [3-36]）。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig36_HTML.jpg](img/491632_2_En_3_Fig36_HTML.jpg)

图 3-36

尝试添加初始迁移失败。当前解决方案配置不正确，产生了如下所示的错误：

错误的实际文本为：

```
No database provider has been configured for this DbContext. A provider can be configured by overriding the 'DbContext.OnConfiguring' method or by using 'AddDbContext' on the application service provider. If 'AddDbContext' is used, then also ensure that your DbContext type accepts a DbContextOptions object in its constructor and passes it to the base constructor for DbContext.
```

好的，看起来信息很多，但其实没那么糟糕。那么如何解决这个问题呢？

事实证明，你只需按照错误提示操作即可。最简单的解决方案就是重写 `OnConfiguring` 方法。事实上，如果你回到本章前面的活动 3-1，查看生成的上下文，你会看到你需要的确切代码。查看图 [3-37]，其中显示了在 `Activity0301` 中生成的 `AdventureWorksContext` 的 `OnConfiguring` 方法中的代码。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig37_HTML.jpg](img/491632_2_En_3_Fig37_HTML.jpg)

图 3-37

在上一个活动中，`AdventureWorksContext` 中的 `OnConfiguring` 方法已成功重写，如图所示

在 `InventoryDbContext` 中的构造函数之后，向底部添加以下代码：

```
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
{
    if (!optionsBuilder.IsConfigured)
    {
        optionsBuilder.UseSqlServer("Data Source=localhost;Initial Catalog=InventoryManagerDb;Trusted_Connection=True");
    }
}
```

添加此代码后，你还需要解决对 `UseSqlServer` 的调用所产生的错误。这是由于缺少 NuGet 包造成的。打开“工具”➤“NuGet 包管理器”➤“管理解决方案的 NuGet 包”，弹出对话框，然后选择“已安装”选项卡。在选项卡上，选择 `Microsoft.EntityFrameworkCore.SqlServer` 包。安装该包后，勾选 `EFCore_DbLibrary` 项目并安装它。如图 [3-38] 所示。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig38_HTML.jpg](img/491632_2_En_3_Fig38_HTML.jpg)

图 3-38

将缺少的 `Microsoft.EntityFrameworkCore.SqlServer` 包安装到 `EFCore5_DbLibrary` 项目

接受任何许可。导入此库应解决 `InventoryDbContext` 中对 `UseSqlServer` 调用的问题。确保项目在当前状态下能够生成，如果使用源代码管理，请签入所有更改。
```

```
add-migration initial_setup_create_items_table
```

现在可以建立连接，因此这次运行命令将按预期生成迁移。图 [3-40] 显示了预期的输出，包括成功生成的包含添加 `Items` 表代码的迁移。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig40_HTML.jpg](img/491632_2_En_3_Fig40_HTML.jpg)

图 3-40

迁移已创建，运行 `update` 命令应用此迁移将创建数据库（因为这是第一次迁移）以及 `Items` 表。

**提醒** 文件名对你来说会完全不同，具体取决于生成迁移时的日期和时间以及你命名迁移的方式。

### 任务 4：更新并检查数据库

在此任务中，你将应用生成的迁移并检查数据库，以确保项目现已设置好，可以作为代码优先的 Entity Framework Core 6 项目与新数据库一起使用。

#### 步骤 1：更新数据库

首先，你需要应用上一步生成的迁移。在 PMC 中，运行 `update-database` 命令。如果一切设置正确，且 `appsettings.json` 文件中的连接字符串有效，那么运行此命令应该没有问题。图 3-41 显示了 PMC 中预期的成功输出。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig41_HTML.jpg](img/491632_2_En_3_Fig41_HTML.jpg)

图 3-41

PMC 显示 `update-database` 命令按预期工作。

#### 步骤 2：检查数据库

打开刚刚在 `SSMS` 中生成的本地数据库，确保 `InventoryManagerDb` 已创建，并且其中包含一个 `Items` 表，该表当前没有记录。如果 `SSMS` 已经打开，你可能需要右键单击 `Databases` 文件夹并选择 `Refresh`。查看图 3-42 以了解预期的解决方案。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig42_HTML.jpg](img/491632_2_En_3_Fig42_HTML.jpg)

图 3-42

数据库已生成，并有一个 `Items` 表可供使用。

现在项目按预期工作，实体模型已完全集成。证明此解决方案有效的最后一步是利用库并与数据库交互。

此时，如果你正在本地仓库中处理代码，那么在进入下一个任务之前，这里是提交更改的好时机。

### 任务 5：添加代码以插入和查询条目列表

在最后一个任务中，你将创建一个方法以确保存在一些库存条目。你还将创建一个从 `Items` 表中读取条目的方法，然后将这些条目输出到屏幕上。

#### 步骤 1：创建一个方法以确保某些条目存在

在第一步中，你将创建一个能以*幂等*方式运行的方法，确保数据库中存在数据。提醒一下，这里使用的幂等意味着代码或脚本可以多次运行而不会出错，并且只要输入相同，每次执行都会得到相同的结果。换句话说，你将确保：如果条目不存在，则在脚本结束时它存在；如果它已经存在，则脚本运行不会出错。

接下来，我需要你和我一起“信任飞跃”，因为这里的代码可能比你接触过的要多一些。放心，在本书剩余部分中，你会有很多机会使用并完全理解类似的代码。

返回到 `EFCore_Activity0302`（活动）项目，首先确保你已具有对 `EFCore_DbLibrary`（DbLibrary）项目的项目引用。如果还没有此引用，请立即添加。默认情况下，对 `DbLibrary` 项目的引用也会确保对 `InventoryModels`（Models）项目的引用（见图 3-43）。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig43_HTML.jpg](img/491632_2_En_3_Fig43_HTML.jpg)

图 3-43

显示了指向 `DbLibrary` 的项目引用，该引用具有对 Models 项目的级联依赖。

在项目引用就位后，在 `Program.cs` 文件的 `Main` 方法中，在 `BuildOptions` 方法之后添加对新方法 `EnsureItems` 的调用，使用代码 `EnsureItems()`。此方法将调用一个小辅助函数，为五个简单条目生成条目（如果数据库中尚不存在）。

在类中，在 `BuildOptions` 方法代码完成后、类结束之前添加以下方法：

```csharp
static void EnsureItems()
{
    EnsureItem("Batman Begins");
    EnsureItem("Inception");
    EnsureItem("Remember the Titans");
    EnsureItem("Star Wars: The Empire Strikes Back");
    EnsureItem("Top Gun");
}

private static void EnsureItem(string name)
{
    using (var db = new InventoryDbContext(_optionsBuilder.Options))
    {
        //determine if item exists:
        var existingItem = db.Items.FirstOrDefault(x => x.Name.ToLower()
            == name.ToLower());
        if (existingItem == null)
        {
            //doesn't exist, add it.
            var item = new Item() { Name = name };
            db.Items.Add(item);
            db.SaveChanges();
        }
    }
}
```

此代码首先检查五部电影中的每一部是否存在，如果不存在，则添加缺失的电影。最终结果是，无论运行多少次，数据库中始终只有五个条目，并且它们都在其中。因此这段代码是幂等的。

不要忘记添加所有缺失的 `using` 语句以确保代码能够生成。例如，你可能需要手动添加 `using System.Linq` 语句来解析对 `FirstOrDefault` 的数据库调用。你可能还需要添加 `using InventoryModels` 语句以使用 `Item` 类。

另请注意，上下文被包裹在 `using` 语句中，变量 `db` 用于与数据库交互。在接下来的几章中，你将更多地了解所有这些内容。现在只需知道：`using` 语句允许正确连接和释放上下文，而使用的 LINQ 查询允许你获取数据、向上下文添加条目并保存更改。

为清晰起见，你的代码应如图 3-44 所示。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig44_HTML.jpg](img/491632_2_En_3_Fig44_HTML.jpg)

图 3-44

显示了已实现的 `EnsureItems` 和 `EnsureItem` 方法。

现在生成并运行代码，查看解决方案是否按预期工作。事实上，可以运行几次。虽然控制台中目前没有输出，但运行程序后在 `SSMS` 中快速检查数据库，应该会看到结果现已输入到表中（见图 3-45）。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig45_HTML.jpg](img/491632_2_En_3_Fig45_HTML.jpg)

图 3-45

数据现在按预期保存在数据库中，并且是以幂等方式完成的，因此记录不会重复。

#### 步骤 2：编写代码以输出结果

在此活动的最后一步中，你只需查询结果并在控制台中显示它们。尽管上一步已验证了数据，但能看到它们会更好。

在 `Main` 方法中，在对 `EnsureItems` 的调用之后添加一个新的方法调用 `ListInventory`，添加代码 `ListInventory()`。然后按如下代码添加该方法：

```csharp
private static void ListInventory()
{
    using (var db = new InventoryDbContext(_optionsBuilder.Options))
    {
        var items = db.Items.OrderBy(x => x.Name).ToList();
        items.ForEach(x => Console.WriteLine($"New Item: {x.Name}"));
    }
}
```

生成并运行解决方案。现在你应该在控制台中看到所有条目，如图 3-46 所示。

![../images/491632_2_En_3_Chapter/491632_2_En_3_Fig46_HTML.jpg](img/491632_2_En_3_Fig46_HTML.jpg)

图 3-46

显示了预期输出，库存信息打印到控制台。

反复运行程序将会产生相同的结果。现在你已经成功创建了一个通过 EFCore6 使用数据库的新解决方案，甚至提前了解了如何使用上下文来添加和检索数据。

## 活动 3-2 总结
```

在第 3 章的最后一个活动中，你完整地创建了一个新的`.Net 6`项目，并成功集成了新的`EFCore6`库来生成数据库。你学习了如何让项目作为独立项目运行，配置文件中存放连接字符串；还学习了如何利用代码优先的方法创建新表。

为了创建新表，你首先添加了一个新的代码库来分离关注点。这是一个很好的做法，因为该代码库日后可以很方便地在其他项目中复用。此外，`EFCore6_DbLibrary`项目也已准备好，必要时也可以在其他项目中重复使用。

## 章节总结

在本章中，你学习了代码优先方法的基础知识。本章首先简要介绍了何时可以实施代码优先方案，以及代码优先方案并不总是需要从全新的数据库开始。

随后，你通过几个活动，实践了在现有数据库上采用代码优先方法创建新项目，还参与了一个完全从零开始、没有代码也没有数据库的全新项目。

通过这些活动，你进一步熟悉了在包管理器控制台中使用命令来创建迁移、更新数据库、回滚迁移和删除迁移。

在第二个活动的末尾，你还看到了向数据库写入数据并在写入后保存更改的代码，然后学习了如何使用`EFCore6`从数据库中读取数据。

### 重要要点

完成本章学习后，你应该掌握以下内容：

*   在现有数据库上采用代码优先方法进行开发

*   深入理解迁移中的`Up`和`Down`方法，以及它们各自的应用方式与时机

*   了解应用迁移后需要如何回滚该迁移

*   如何删除迁移

*   能够在数据库中检查某个迁移是否已被应用

*   能够利用包含模型（这些模型可作为数据库架构的实体）的代码库

*   如何使用`DBContext`向数据库添加新实体

*   对重写`OnConfiguration`的基本理解

*   如何将 Entity Framework 实现到类库中，以便在任何项目中使用

### 结语

下一章，你将通过深入学习模型、上下文和迁移的使用，开始深入构建基于`EFCore6`的健壮数据解决方案。