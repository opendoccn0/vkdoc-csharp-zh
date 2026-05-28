# 11. 仓储模式与工作单元模式

在本章中，你将学习两种关键模式，这些模式应该是每位数据库开发人员（无论是否使用 Entity Framework）都应关注的重点。好消息是，EF 实际上为你处理了大量的*工作单元（UoW）*和*仓储（Repo）*工作。坏消息是，在实现解决方案时，EF 有时并不能满足你的所有需求。

为了更深入地了解这些模式以及如何使用它们，本章将首先讨论每种模式及其重要性，然后在本章末尾，你将重新构建你的库存系统，使其分层，并拥有你自己的用于处理 `Items` 的简单仓储。在解决方案分层之后，你将能够在 Entity Framework 之上实现一个简单的 UoW 模式。

## 仓储（Repo）模式

仓储模式是处理数据库时最流行的模式之一。如果你没有使用完整的仓储模式，那么你很可能在使用非常接近仓储模式的方法。如果不是，那么你很可能在编写大量与数据交互操作相关的冗余代码，这会给你自己和未来的开发人员带来维护和系统升级方面的巨大问题。

### 关于仓储模式的信息来源

有许多资源讨论了仓储模式，但几乎所有的资源都指向马丁·福勒在《企业应用架构模式》一书中给出的定义。

微软本身也有一篇关于仓储模式的优秀文章，可以在这里找到：[`https://docs.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/infrastructure-persistence-layer-design`](https://docs.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/infrastructure-persistence-layer-design)。

如果你想要所有官方定义以及对该模式更深入的讨论，我建议你花些时间查阅这两个资源。

### 仓储模式将数据库管道代码与实现分离

你想要使用仓储模式的主要原因是为了让你在解决方案中处理数据库时更加轻松。

该模式的工作方式是，仓储提供了一个层，使你能够编写通用的代码操作，并依赖仓储来处理连接数据库以及执行操作所需的管道代码。

自从 *.Net* 中引入了*泛型*和*表达式*以来，编写自定义仓储模式就成为了可能。即使没有这些工具，编写仓储模式的自定义实现也是可行的，尽管不那么方便。

然而，在 Entity Framework 出现之前，通常的做法是使用 ADO.Net 编写代码，先创建连接，然后向连接添加命令。添加命令后，你需要设置命令类型和命令文本——要么是存储过程的名称，要么是实际的内联 SQL 命令。最后，根据需要添加参数来完成查询。

完成所有这些设置后，你将使用该命令，通过一个与 `DataReader` 或 `DataSet` 关联的开放连接来检索数据结果，然后你还需要逐行和/或逐字段地处理该数据集，以填充你的对象，从而将信息展示给用户。

刚才描述的过程只是你众多数据操作中的一个。对于每个实体以及与该实体相关的每次特定数据库调用，都需要重复这个过程。

### Entity Framework 的内置仓储

Entity Framework 通过实现一个默认的仓储模式，抽象了所有这些编码工作。你无需为每次需要进行的调用创建新连接并设置命令，只需配置好 EF，然后请求一个指向 `DBSet<T>` 对象的仓储，就可以轻松地对该实体执行 `Add`、`Update`、`Remove` 以及许多其他操作。

最终，这种能够泛型地处理任何实体的能力正是仓储模式的精髓。你不再需要编写构建和执行命令所需的管道代码。你可以直接获取结果并将其映射或推送到匹配的类型对象中，而无需逐行逐字段地循环遍历，将调用结果中的数据传递到业务层对象中。

此外，使用 EF 仓储还能获得所需的更改跟踪功能，从而轻松地将更改推送回数据库。正如你在前几章中所看到的，处理这些调用有好有坏的方法，但 EF 实现的仓储使得这些基本的数据库操作变得透明，从而为你节省了数百行代码和大量工作时间。

## 工作单元模式

除了仓储模式，EF 还实现了工作单元（UoW）模式。与仓储模式一样，UoW 模式的根源也可以追溯到马丁·福勒的《企业应用架构模式》一书。

### 使用工作单元

插入数据、更新数据和删除数据是与数据库交互时的常见操作。然而，每次调用都会产生一定的开销。此外，有时你不希望后续调用失败时，之前的某个调用被提交，因此你会利用事务来*回滚*更改。

`UoW` 模式提供了轻松对数据操作进行分组的能力。当操作准备就绪时需要完成的所有事项，都由工作单元进行跟踪和/或管理。当工作单元完成时，所有被跟踪的操作都会被应用，以使数据库与内存中对象的当前状态保持一致。通常，如果工作单元操作中的某一部分失败，整个工作单元都会被回滚。

## 结合仓储模式与工作单元

既然你已经对这两种模式有了一定了解，现在是时候看看为什么像 EF 那样将它们结合起来会是一个如此强大的工具了。

### 双重组合拳

如你所见，仓储模式将业务代码中与数据库交互的底层操作进行了抽象。使用 EF，你无需直接创建连接和命令。你通过将 `DBSet<T>` 放入上下文来设计系统。然后，你可以直接针对这些 `DBSet<T>` 对象进行调用，以添加、删除、更新或以其他方式操作数据。

当 EF 的仓储部分工作时，EF 的工作单元部分也在同时运作。你会遇到这样的情况：每次你开始使用 `DBSet<T>` 实体进行操作时，最终都需要调用 `SaveChanges` 来使更改被应用并提交到数据库。

归根结底，`SaveChanges` 操作所做的是，EF 在内存中提供对象来模拟数据库的状态，并跟踪它们之前的状态。当你告诉 EF 是时候保存更改时，EF 会利用对象的已修改状态来确定需要执行哪些调用来持久化这些更改。然后，这些调用会被执行，就像你自己编写代码来连接和执行命令一样。此外，如果任何调用失败，整个事务都会被回滚，这样你就不会遇到更改仅被部分应用的情况。

## 一些缺点

对于你将会遇到的几乎所有场景，使用 EF 都是一个很好的工具；然而，Repo 和 UoW 模式的应用方式本身，可能会导致复杂系统中的一些问题和缺点。

许多开发者共同关心的一个主要问题是与这些操作相关的总体开销。正如你在前几章已经看到的，以及你在前面关于 UoW 的更多了解，跟踪内存中每个实体的状态可能会导致一些性能问题。因此，EF 提供了通过 `AsNoTracking` 语句来避免跟踪数据库对象的能力。从 EFCore5 开始，还有一个名为 `ChangeTracker.Clear` 的附加操作，它可以停止跟踪所有当前被跟踪的实体。在这种情况下，你不必在每个查询上都特意指定 `AsNoTracking`。相反，你可以通过一次对 `Clear` 方法的调用来断开连接。

作为开发者，你会遇到的另一个问题与并发有关。如果一个用户通过应用程序当前跟踪的更改，被另一个用户抢先应用了他们的更改，会发生什么？

使用 EF，通常如果发生这样的错误，操作必须重试，有时甚至需要以刷新数据为代价。这可能会变得相当昂贵，并且在发生大量事务的系统中会严重妨碍用户体验。

第三个问题是，应用部分更改可能很棘手，或者在某些情况下，即使事务因更改无法回滚而失败，部分更改也可能被应用。

例如，如果你只使用 EF 并且需要执行一系列操作，也许你只想保存部分更改而不是全部更改。在上下文中调用保存更改将保存 UoW 在内存中执行的所有更改，而不仅仅是部分更改。

反过来，如果某些操作对存储过程进行了变更调用，并且这些过程被执行了，那么可能无法依赖 EF 来回滚这些更改，因为该过程可能已经针对数据库运行了，而 EF 无法在失败时运行一个还原过程（至少默认情况下不能）。

在这种情况下，你通常必须确保 EF 不对过程调用应用事务，或者确定某种方法来确保你的数据库恢复到正确的状态，即使应用了未被跟踪的更改。

最后，不仅当可能发生多个操作导致你的更改无法应用时存在风险，使用事务时也存在风险。其中两个风险是：你可能遇到脏读，或者可能遇到死锁。

当你从数据库中拉取数据，但该数据正被另一个用户更改时，就会发生脏读。死锁可能发生在你启动一个事务并从任何表中读取数据时。由于你正在使用事务，该表会对其他用户的读/写操作进行锁定，直到你提交更改。如果你的操作需要很长时间才能完成，或者由于某种原因你长时间保持事务处于会话状态，那么在此期间，其他用户可能会体验到糟糕的用户体验，他们需要等待你的操作完成，然后他们的操作才能获取到请求的数据。

### 总的来说，信赖 EF

鉴于 EF 提供的所有功能，通常来说，信赖 EF 围绕这两种模式（Repo 和 UoW）所做的事情是一个好主意。实现我们自己的解决方案有时看起来是正确的解决方案，但可能会为未来的支持引入大量风险，给应用程序增加不必要的复杂性，并且还可能延长开发时间，从而增加在解决方案中交付新功能所需的时间。

永远记住，EF 会为你将更改作为一个工作单元来应用，因此你通常可以信赖它在失败时正确地回滚更改，并且相信只有在数据干净且处于可提交的正确状态时，才允许应用更改。

## 关注点分离

本章关于构建健壮系统的这两种模式的最后一个主题是关注点分离的思想。

# 关注点分离（SoC）

关注点分离（SoC）是计算机科学中一个广为人知的原则。其总体思想是，你希望将最小化的功能保留在其自身的层和关注领域中，而不是将所有东西紧密耦合在一起。

通过本书，你已经隐式地大量使用了 SoC 进行编程，因为你为建模对象创建了单独的类。虽然它们可能是关系型的，但你通常不会（如果有的话）创建一个包含多个对象的单一类。

例如，当你编写解决方案代码时，你没有将 `Genre` 的属性放在 `Item` 类中。相反，你使用了多对多关系，这样 `Genres` 可以成为它们自己的关注点，并且 `Items` 能够与 `Genres` 和 `Categories` 分离。这就是 SoC 的基本思想。

## 关注点的逻辑分离

为了使解决方案更健壮，理想的做法不仅是跨对象分离关注点，还要跨层分离关注点。这样一来，你可以构建功能单元或组件，当需求出现时，这些单元或组件能更轻松地替换为新的组件或逻辑。虽然这可能会增加复杂性，但这种逻辑分离使得你的整体解决方案在未来更易于维护或适配。

将关注点分离到不同层的另一个好处是，你可以开始正确使用依赖注入，将依赖组件注入到其他层。通过这样做，只要组件按照通用接口进行编码，业务层就无需关心数据库层在做什么或如何做；业务层只关心数据是否按预期返回。

## 关注点分离的最终好处

当需要围绕数据操作编写单元测试时，将各层分离为松散耦合的独立组件的最终好处将变得显而易见。

截至第 10 章末尾的系统状态，对你的解决方案进行单元测试将非常困难。你或许可以在解决方案中实施一些集成测试，但如果不连接实际数据库，就没有好的方法来单独测试服务层。

# 第 11 章活动

要完成本章，你将完成两项活动。在第一项活动中，你将重新设计解决方案以进行分层。这更像是一个架构练习而非数据库练习，但它将为解决方案奠定良好基础，以便在你的解决方案中设置自己的仓库和工作单元模式实现。此外，这项第一项活动将使解决方案为单元测试做好准备，这将在下一章中介绍。

在第二项活动中，你将围绕一个自定义业务流程快速创建自己的工作单元，以进一步增强解决方案处理数据的方式。具体来说，你将创建用于批量插入、更新和删除操作的工作单元实现。这还将让你了解如何与 `EF` 一起使用自定义事务。

## 活动 11-1：对解决方案进行分层

就 `InventoryManager` 项目的当前状态而言，解决方案耦合非常紧密，因为 `UI` 层（你的控制台项目）中包含数据库代码。理想情况下，出于多种原因（主要涉及 `SOLID` 架构、健壮性、维护和测试），你希望将各层分离。

此外，将解决方案分离成不同层将使你能够在未来轻松地重新设计应用程序的不同部分，而无需重写整个应用程序。诸如切换或实现新用户界面之类的操作将变得容易实现，同样，根据需要更换数据库也将变得可行。

通过完成此活动，你将获得一个更加健壮的解决方案，该方案采用分层架构，并通过接口和工作分离在各层之间实现了解耦。

### 任务 0：开始

要开始此活动，你应该使用在完成活动 10-1 后一直在使用的文件。如果你希望重新开始，请随意使用入门文件 `EFCore_Activity11-1_StarterFiles`。请记住，在第 10 章中，数据库是加密的，因此这些文件期望使用 `Always Encrypted` 加密的 `Items` 表。虽然你的列是否加密应该无关紧要，但连接字符串已配置为始终加密，并且从这一点开始的编码决策基于某些列已加密的基本假设。

与往常一样，有关使用入门文件的更多信息，请参阅附录 A。

### 任务 1：创建数据库层

在第一个任务中，你将创建一个新项目，该项目将作为你后续解决方案的数据库层。

通常，我喜欢自下而上地工作，因此对于此活动，你将先从数据库开始，然后回到 UI 层。如果你更习惯其他方式，你可以反向工作，或者通过此活动中的各个步骤将其拼凑起来。最终如何实现你自己的解决方案取决于你。

#### 步骤 1：为数据库层创建新项目

首先，右键单击解决方案并选择 `Add New Project`，为数据库层创建一个新项目。当 `Add a new project` 对话框出现时，选择一个新的 `Class Library` 作为项目类型，然后点击 `Next` 按钮（参见图 11-1）。

![../images/491632_2_En_11_Chapter/491632_2_En_11_Fig1_HTML.jpg](img/491632_2_En_11_Fig1_HTML.jpg)

图 11-1

创建一个新的类库来存放数据库层的代码

在提示时，将项目命名为 `InventoryDatabaseLayer`，选择 .NET 6.0 作为目标框架，并确保将项目保存在与解决方案文件相同的文件夹中，以便该项目像所有其他包含的项目一样，在目录中有一个嵌套文件夹（默认位置应该是正确的文件夹，但最好仔细检查此设置）。

确保项目的位置和名称后，点击 `Create` 按钮以在解决方案中生成新项目。最终结果将是一个包含在解决方案中的新项目，名为 `InventoryDatabaseLayer`（参见图 11-2）。

![../images/491632_2_En_11_Chapter/491632_2_En_11_Fig2_HTML.jpg](img/491632_2_En_11_Fig2_HTML.jpg)

图 11-2

项目已创建并成为整个解决方案的一部分

#### 步骤 2：重命名 `Class1.cs` 文件

右键单击 `Class1.cs` 文件并选择 `Rename`。在可编辑时，将文件重命名为 `ItemsRepo.cs`，并在提示 *在此项目中对代码元素“Class1”的所有引用执行重命名* 时选择 `Yes`（参见图 11-3）。

![../images/491632_2_En_11_Chapter/491632_2_En_11_Fig3_HTML.jpg](img/491632_2_En_11_Fig3_HTML.jpg)

图 11-3

文件重命名完成，创建了 `ItemsRepo` 类

#### 步骤 3：添加接口以定义 `ItemsRepo` 操作

要开始此步骤，右键单击 `InventoryDatabaseLayer` 项目并选择 `Add` ➤ `New Item`，然后选择 `Interface`，并将接口命名为 `IItemsRepo.cs`（额外的“I”是命名接口的约定）。图 11-4 显示了此操作的过程。

![../images/491632_2_En_11_Chapter/491632_2_En_11_Fig4_HTML.jpg](img/491632_2_En_11_Fig4_HTML.jpg)

图 11-4

接口 `IItemsRepo.cs` 文件正在创建并添加到 `InventoryDatabaseLayer` 项目中

#### 步骤 4：添加类别仓库和接口

要完成第一个任务，请在名为 `CategoriesRepo.cs` 的文件中添加一个新类 `CategoriesRepo`，并在名为 `ICategoriesRepo.cs` 的文件中添加一个新接口 `ICategoriesRepo`。确保 `CategoriesRepo` 实现了 `ICategoriesRepo` 接口。此外，还要确保 `ItemsRepo` 实现了 `IItemsRepo` 接口。为清晰起见，请查看图 11-5。

![../images/491632_2_En_11_Chapter/491632_2_En_11_Fig5_HTML.jpg](img/491632_2_En_11_Fig5_HTML.jpg)

图 11-5

`CategoriesRepo` 类和接口已在 `InventoryDatabaseLayer` 项目中创建

目前，除了文件创建时生成的默认代码外，所有文件中均无其他代码。

### 任务 2：创建业务层

在此任务中，您将完成与刚刚为数据库层所做的类似过程，这次是添加一个服务层或业务层项目。

#### 步骤 1：创建业务层类和接口

重复前面的步骤，但创建一个名为 `InventoryBusinessLayer` 的项目。与数据库项目一样，首先包含两个文件，一个作为接口，另一个作为实现该接口的类。将新接口命名为 `IItemsService`，放在名为 `IItemsService.cs` 的文件中。创建实现该接口的类 `ItemsService`，放在名为 `ItemsService.cs` 的文件中。这将是用于与 `ItemsRepo` 交互的直接服务。

此外，在名为 `Categories.cs` 的文件中添加另一个类 `CategoriesService`，并在名为 `ICategoriesService.cs` 的文件中添加另一个接口 `ICategoriesService`。为清晰起见，当前项目结构如图 11-6 所示。

![../images/491632_2_En_11_Chapter/491632_2_En_11_Fig6_HTML.jpg](img/491632_2_En_11_Fig6_HTML.jpg)

图 11-6

新的业务层类 `ItemsService` 实现了新接口 `IItemsService`，这两个文件都位于新项目 `InventoryBusinessLayer` 中。此外，项目中还包含一个接口 `ICategoriesService` 及其对应的实现 `CategoriesService`。

## 任务 3：在数据库层创建并实现数据库操作

在此任务中，您将创建数据库层操作，以便在后续项目中与数据库协同工作。这种抽象将使测试更容易，并将对数据库的调用整合到一个项目中，使项目在未来更易于更新和维护。

### 步骤 1：引用现有项目

首先，您需要引用 `EFCore_DbLibrary` 项目。右键单击 `InventoryDatabaseLayer` 项目，选择 `添加` ➤ `项目引用`。当 `引用管理器` 对话框显示时，选择 `EFCore_DbLibrary` 项目（见图 11-7）。

![../images/491632_2_En_11_Chapter/491632_2_En_11_Fig7_HTML.jpg](img/491632_2_En_11_Fig7_HTML.jpg)

图 11-7

`InventoryDatabaseLayer` 项目正在 `引用管理器` 对话框中添加 `EFCore_DbLibrary` 项目作为项目引用。

添加引用后，请注意 `InventoryModels` 项目是通过 `EFCore_DbLibrary` 项目引用的（为清晰起见，请查看图 11-8）。

![../images/491632_2_En_11_Chapter/491632_2_En_11_Fig8_HTML.jpg](img/491632_2_En_11_Fig8_HTML.jpg)

图 11-8

通过项目引用添加依赖项时，项目会按预期在层次结构中进行关联和利用。

### 步骤 2：添加库存数据库仓库接口方法签名并实现它们

在项目准备好使用数据库库后，将以下代码添加到 `IItemsRepo.cs` 类中：

```
List GetItems();
List GetItemsByDateRange(DateTime minDateValue, DateTime maxDateValue);
List GetItemsForListingFromProcedure();
List GetItemsTotalValues(bool isActive);
List GetItemsWithGenresAndCategories();
```

添加这些方法（以及任何必要的 `using` 语句）后，转到 `ItemsRepo` 类并实现该接口，如图 11-9 所示。

![../images/491632_2_En_11_Chapter/491632_2_En_11_Fig9_HTML.jpg](img/491632_2_En_11_Fig9_HTML.jpg)

图 11-9

`IItemsRepo` 接口需要在 `ItemsRepo` 类中实现。使用辅助工具实现接口可以轻松完成此操作。

实现接口后，将 `GetItems` 方法中的 `throw new NotImplementedException();` 代码替换为以下代码：

```
var items = _context.Items
.ProjectTo(_mapper.ConfigurationProvider)
.ToList();
return items;
```

请注意，此代码目前无法编译。您首先需要注入一个上下文，还需要添加 NuGet 包并注入用于 AutoMapper 的映射器文件。

使用以下代码为类添加一个构造函数以及两个私有变量，以注入上下文：

```
private readonly IMapper _mapper;
private readonly InventoryDbContext _context;
public ItemsRepo(InventoryDbContext context, IMapper mapper)
{
_context = context;
_mapper = mapper;
}
```

使用 `工具` ➤ `管理解决方案的 NuGet 包` 将 AutoMapper NuGet 包添加到项目中。使用 `已安装` 选项卡快速查找已在主项目上安装的包（见图 11-10）。

![../images/491632_2_En_11_Chapter/491632_2_En_11_Fig10_HTML.jpg](img/491632_2_En_11_Fig10_HTML.jpg)

图 11-10

AutoMapper 包需要安装在 `InventoryDatabaseLayer` 项目上。通过 `管理解决方案的 NuGet 包` 对话框中的 `已安装` 选项卡可以轻松完成此操作。

接下来，将 AutoMapper 和 `EFCore_DbLibrary` 的 `using` 语句添加到 `ItemsRepo` 类文件中，以便其能够编译。生成项目以确保没有错误。为清晰起见，当前的 `using` 语句至少应包括：

```
using AutoMapper;
using AutoMapper.QueryableExtensions;
using EFCore_DBLibrary;
using InventoryModels.DTOs;
using System;
using System.Collections.Generic;
using System.Linq;
using InventoryModels.DTOs;
using System;
using System.Collections.Generic;
```

您可能还会有更多，这没问题。

一旦代码编译并如预期生成，将 `GetItemsByDateRange` 方法更新为仅包含以下代码：

```
var items = _context.Items.Include(x => x.Category)
.Where(x => x.CreatedDate >= minDateValue && x.CreatedDate < maxDateValue)
.ProjectTo(_mapper.ConfigurationProvider)
.ToList();
return items;
```

确保引入 `Microsoft.EntityFramework.Core` 的 `using` 语句。

然后将 `GetItemsForListingFromProcedure` 更新为包含以下代码行：

```
return _context.ItemsForListing.FromSqlRaw("EXECUTE dbo.GetItemsForListing").ToList();
```

这将需要添加 `using Microsoft.EntityFrameworkCore;` 的 `using` 语句。

接下来，将 `GetItemsTotalValues` 方法更新为包含以下代码：

```
var isActiveParm = new SqlParameter("IsActive", 1);
return _context.GetItemsTotalValues
.FromSqlRaw("SELECT * from [dbo].[GetItemsTotalValue] (@IsActive)", isActiveParm)
.ToList();
```

此代码将需要添加 `using Microsoft.Data.SqlClient;` 的 `using` 语句。

最后，添加以下代码以完成 `IItemsRepo` 和 `ItemsRepo` 的初始实现：

```
public List GetItemsWithGenresAndCategories()
{
return _context.FullItemDetailDtos
.FromSqlRaw("SELECT * FROM [dbo].[vwFullItemDetails]")
.AsEnumerable()
.OrderBy(x => x.ItemName).ThenBy(x => x.GenreName)
.ThenBy(x => x.Category).ThenBy(x => x.PlayerName)
.ToList();
}
```

### 步骤 3：完成 `CategoriesRepo` 和 `ICategoriesRepo` 代码

为完成此任务，请自上而下操作，首先将以下方法声明添加到 `ICategoriesRepo` 接口中（并引入所有缺失的 `using` 语句）：

```
List ListCategoriesAndDetails();
```

接下来，将以下 `using` 语句添加到 `CategoriesRepo.cs` 文件中：

### 任务 4：在服务层创建并实现业务操作

在此任务中，您将创建并实现业务（服务）操作，以便利用数据库层。

#### 步骤 1：为 `InventoryBusinessLayer` 添加对 `InventoryDatabaseLayer` 的项目引用

右键单击 `InventoryBusinessLayer` 项目，选择 `添加` ➤ `项目引用`。当对话框弹出时，添加对 `InventoryDatabaseLayer` 项目的引用。

#### 步骤 2：为 `IItemsService` 添加方法声明，并为 `ItemsService` 添加代码

出于学习目的，除一个方法外，服务层的所有方法都将是简单的直通方法。总体思路是，服务层暴露操作，并可进一步处理从数据层返回的数据。

将以下代码添加到 `IItemsService` 接口中：

```csharp
List GetItems();
List GetItemsByDateRange(DateTime minDateValue, DateTime maxDateValue);
List GetItemsForListingFromProcedure();
List GetItemsTotalValues(bool isActive);
string GetAllItemsPipeDelimitedString();
List GetItemsWithGenresAndCategories();
```

然后将以下代码添加到 `ItemsService` 中以实现这些方法：

```csharp
private readonly IItemsRepo _dbRepo;
public ItemsService(InventoryDbContext dbContext, IMapper mapper)
{
    _dbRepo = new ItemsRepo(dbContext, mapper);
}
public List GetItems()
{
    return _dbRepo.GetItems();
}
public List GetItemsByDateRange(DateTime minDateValue, DateTime maxDateValue)
{
    return _dbRepo.GetItemsByDateRange(minDateValue, maxDateValue);
}
public List GetItemsForListingFromProcedure()
{
    return _dbRepo.GetItemsForListingFromProcedure();
}
public List GetItemsTotalValues(bool isActive)
{
    return _dbRepo.GetItemsTotalValues(isActive);
}
public string GetAllItemsPipeDelimitedString()
{
    var items = GetItems();
    return string.Join('|', items);
}
public List GetItemsWithGenresAndCategories()
{
    return _dbRepo.GetItemsWithGenresAndCategories();
}
```

请注意，最后实现的方法是 `GetAllItemsPipeDelimitedString`，该方法将实现代码以处理上一章中使用的加密项目名称。确保添加缺失的 `using` 语句，以便代码能够编译。

#### 步骤 3：为 `ICategoriesService` 添加方法声明，并为 `CategoriesService` 添加代码

为完成业务层，将以下代码添加到 `ICategoriesService` 接口中：

```csharp
List ListCategoriesAndDetails();
```

然后将以下代码添加到 `CategoriesService` 类中：

```csharp
private readonly ICategoriesRepo _dbRepo;
public CategoriesService(InventoryDbContext dbContext, IMapper mapper)
{
    _dbRepo = new CategoriesRepo(dbContext, mapper);
}
public List ListCategoriesAndDetails()
{
    return _dbRepo.ListCategoriesAndDetails();
}
```

### 任务 5：重构控制台程序

现在服务层和业务层项目已完成，您需要重构程序类以利用这些项目。通过这样做，您将看到这为解决方案带来的强大功能和灵活性。

#### 步骤 1：在主活动项目中添加对业务层项目的引用

首先，您需要为 `EFCore_Activity1101` 项目（或您最初使用的任何项目名称）添加一个项目引用，以引用 `InventoryBusinessLayer`。通过这样做，您将能够访问服务层，并利用服务层进行所有必要的数据库调用。

按照此项目的架构设计，UI 层项目仍将负责设置数据库连接和 AutoMapper 配置，UI 层项目将把这些对象注入服务层，服务层将利用这些对象，并将它们传递给底层的 `DatabaseLayer` 项目。

右键单击 `EFCore_Activity1101` 项目，选择 `添加` ➤ `项目引用`。当对话框出现时，选择 `InventoryBusinessLayer` 项目。

#### 步骤 2：清理 `Program.cs` 文件

此时，文件中可能有一堆被注释掉的代码以及几个需要清理的代码段。删除系统中当前存在的任何被注释掉的代码（不要从 `Main` 方法中删除被注释掉的方法调用）。此外，确保 `BuildOptions` 和 `BuildMapper` 这两个方法都存在，并且设置为私有访问级别。

另请注意，如果您一直在按照本书操作并且任何包已更新，则可能需要在主活动项目中更新包以避免降级。您始终可以在 `NuGet 包管理器` ➤ `管理解决方案的 NuGet 包` 中更新到最新包。

此外，请注意 `ListInventory` 和 `ListInventoryWithProjection` 方法产生相同的结果。删除 `ListInventoryWithProjection` 方法，并从 `Main` 方法中移除对 `ListInventoryWithProjection` 的调用。

#### 步骤 3：更新 `Program.cs` 文件的构造函数和方法

首先更新 `Program` 类，使其包含两个服务层服务的私有变量，如下所示：

```csharp
private static IItemsService _itemsService;
private static ICategoriesService _categoriesService;
```

确保同时引入 `InventoryBusinessLayer` 的 `using` 语句。

接下来，将 `Main` 方法代码替换为以下代码：

```csharp
using AutoMapper;
using AutoMapper.QueryableExtensions;
using EFCore_DBLibrary;
using InventoryModels.DTOs;
using Microsoft.EntityFrameworkCore;
using System.Collections.Generic;
using System.Linq;
```

然后，将以下私有变量和构造函数添加到 `CategoriesRepo` 类中：

```csharp
private readonly IMapper _mapper;
private readonly InventoryDbContext _context;
public CategoriesRepo(InventoryDbContext context, IMapper mapper)
{
    _context = context;
    _mapper = mapper;
}
```

最后，按如下方式在 `CategoriesRepo` 中添加实现代码：

```csharp
public List ListCategoriesAndDetails()
{
    return _context.Categories.Include(x => x.CategoryDetail)
        .ProjectTo(_mapper.ConfigurationProvider)
        .ToList();
}
```

至此，您已完成数据库层的首次实现。在实际场景中，您可能还需要在此层中执行一些剩余的 CRUD 操作，例如 `Insert`、`Update` 和 `Delete`。在非常健壮的实现中，您可以考虑在泛型类中实现默认方法，以便所有实体都能通过继承轻松实现基本的 CRUD 操作。

### 步骤 4：更新方法以利用服务层

下一步是在每个方法调用中利用服务层。完成此重构将大幅减少每个方法所需的代码量，并进一步将 UI 层与数据库解耦（除了在启动时构建数据库之外）。

将 `ListInventory` 方法更新为以下代码：

```csharp
private static void ListInventory()
{
    var result = _itemsService.GetItems();
    result.ForEach(x => Console.WriteLine($"New Item: {x}"));
}
```

将 `GetItemsForListing` 方法更新为以下代码：

```csharp
private static void GetItemsForListing()
{
    var results = _itemsService.GetItemsForListingFromProcedure();
    foreach (var item in results)
    {
        var output = $"ITEM {item.Name}] {item.Description}";
        if (!string.IsNullOrWhiteSpace(item.CategoryName))
        {
            output = $"{output} has category: {item.CategoryName}";
        }
        Console.WriteLine(output);
    }
}
```

使用以下代码重新实现 `GetAllActiveItemsAsPipeDelimitedString`：

```csharp
private static void GetAllActiveItemsAsPipeDelimitedString()
{
    Console.WriteLine($"All active Items: {_itemsService.GetAllItemsPipeDelimitedString()}");
}
```

然后将 `GetItemsTotalValues` 更新为以下代码以利用新层：

```csharp
private static void GetItemsTotalValues()
{
    var results = _itemsService.GetItemsTotalValues(true);
    foreach (var item in results)
    {
        Console.WriteLine($"New Item] {item.Id,-10}" +
                          $"|{item.Name,-50}" +
                          $"|{item.Quantity,-4}" +
                          $"|{item.TotalValue,-5}");
    }
}
```

将 `GetFullItemDetails` 方法替换为以下代码：

```csharp
private static void GetFullItemDetails()
{
    var result = _itemsService.GetItemsWithGenresAndCategories();
    foreach (var item in result)
    {
        Console.WriteLine($"New Item] {item.Id,-10}" +
                          $"|{item.ItemName,-50}" +
                          $"|{item.ItemDescription,-4}" +
                          $"|{item.PlayerName,-5}" +
                          $"|{item.Category,-5}" +
                          $"|{item.GenreName,-5}");
    }
}
```

将 `GetItemsForListingLinq` 更新为以下代码：

```csharp
private static void GetItemsForListingLinq()
{
    var minDateValue = new DateTime(2021, 1, 1);
    var maxDateValue = new DateTime(2024, 1, 1);
    var results = _itemsService.GetItemsByDateRange(minDateValue, maxDateValue)
                               .OrderBy(y => y.CategoryName).ThenBy(z => z.Name);
    foreach (var itemDto in results)
    {
        Console.WriteLine(itemDto);
    }
}
```

请注意，此处的排序仍由 UI 执行，而选择和投影操作仅在服务层完成。

按如下方式实现 `ListCategoriesAndColors` 方法：

```csharp
private static void ListCategoriesAndColors()
{
    var results = _categoriesService.ListCategoriesAndDetails();
    foreach (var c in results)
    {
        Console.WriteLine($"Category [{c.Category}] is {c.CategoryDetail.Color}");
    }
}
```

### 步骤 5：运行程序查看结果

现在所有方法都已更新以利用服务层，请运行程序。一切应如预期般工作，您应该能看到将解决方案重组为多层架构后，解决方案变得更加健壮。

运行最终项目时，请确保所有方法都能正常工作，并且在将 UI 层重构为使用带有底层数据库层的服务层后，您能获得完整的输出。本活动结束时的输出应与图 11-11 所示类似。

![../images/491632_2_En_11_Chapter/491632_2_En_11_Fig11_HTML.jpg](img/491632_2_En_11_Fig11_HTML.jpg)

图 11-11 代码已重构，输出按预期工作

## 活动 11-1 总结

在第 11 章的第一个活动中，您完全重构了系统，使其在未来的增强中更加健壮。在此解决方案中，您创建了一个基础数据库层，允许您将数据库代码整合到每种实体类型的单一仓库中。虽然这个仓库在没有更多 CRUD 操作（您将在下一个活动中添加一些）的情况下还不完整，但您已经具备了添加 CRUD 操作的条件，并且应该掌握了将数据库调用分离到其自身基础层的概念。

然后，您在数据库层之上添加了一个服务层。服务层充当控制器。服务层接收来自 UI 层的调用，并向数据库层发出调用。通过此服务将 UI 与数据库解耦，您创建了一个更加健壮的解决方案。如果您希望更改数据库实现，只需更改底层数据库层并按照接口进行编码，以便服务仍能按预期工作。额外的好处是，可以在服务层中添加额外的操作，以进一步定制解决方案逻辑，而无需直接与数据库操作绑定。

作为活动的收尾，您看到了自己劳动的成果。通过能够利用服务层，UI 层除了在启动时创建数据库外，无需再做其他事情，只需通过服务层利用其所需的所有操作即可。

## 活动 11-2：打造你自己的工作单元

在第 11 章的第二个活动中，您将在 *Inventory Database Manager* 解决方案中使用事务创建自己的工作单元。

### 事务简单且有效

Entity Framework 本身具有内置事务，但有时您需要确保一组操作在保存整个工作单元之前全部完成。即使对 `SaveChanges` 的单个调用是事务性的，当您需要一组操作协同工作并在成功时保存时，您很可能也希望它们在出现故障时全部回滚。

在进一步创建自定义仓库时，您可以通过将每个工作单元的操作包装在事务中来创建利用其自身工作单元的方法。

作为关于此问题的最后陈述，我再次敦促您在高流量、高变化的环境中使用事务时要谨慎。自行处理事务可能导致许多死锁场景，导致用户在解决方案的不同页面上等待加载时间过长。因此，如果必须使用事务，我提醒您研究不同的事务隔离级别，并在多个并发用户负载下全面测试您的系统，以确保您的解决方案中没有产生死锁。

### 使用 using 语句管理事务生命周期

在处理事务时，就像连接和使用数据库上下文一样，您可以依赖事务实现了 `IDisposable` 接口这一事实。有了这个认识，您就知道可以将事务代码包装在 `using` 语句中，从而非常容易地处理整个工作单元。

对于此任务，您将像使用 Entity Framework 提供的完整数据库仓库一样使用我们的数据库层，执行一些简单的 CRUD 操作，最终依赖 EF 底层的工作单元。然后，您将使用服务层来管理对该数据库层的调用。

此外，您将创建一个略显牵强的示例，以确保能够插入、更新或删除整个 `Items` 组。如果在执行过程中任何变更操作失败，您将回滚整个事务。这将是您的自定义工作单元实现。

## 任务 0：开始

像往常一样，要开始，您可以继续使用上一个活动中的文件，也可以直接使用新代码。但是，如果您想要一个全新的开始，或者您跳到了此活动，您可以从 `EFCore_Activity11-2_StarterFiles` 开始。无论您如何开始此活动，请确保您的数据库是最新的，并且没有任何待处理的迁移。

## 任务 1：修改 `InventoryDatabaseLayer`

在此活动中，与上一个活动类似，您将从数据库层开始，一直工作到 `UI` 程序层。为了使您的解决方案按预期工作，首先需要修复一些本可以通过良好的单元测试和集成测试发现的问题（请参阅第 12 章）。

### 步骤 1：更新 `GetItems` 方法以返回 `Item` 类型的对象

首先，您需要修改 `InventoryDatabaseLayer` 项目中 `ItemsRepo.cs` 文件里的 `GetItems` 方法。对于此方法，您将返回完整的 `Item` 类，而不是 `ItemDto`（然后让服务层进行映射）。此外，您还应在 `Item` 中包含 `Category`，最后，确保该方法只返回未删除的实体。

将 `GetItems` 方法修改为使用以下代码：

```csharp
public List GetItems()
{
    return _context.Items.Include(x => x.Category)
        .AsEnumerable()
        .Where(x => !x.IsDeleted)
        .OrderBy(x => x.Name).ToList();
}
```

您还需要修改 `IItemsRepo` 接口中的方法签名，使其返回类型为 `Item` 而非 `ItemDto`。请确保根据需要添加任何缺失的 using 语句（例如 `using InventoryModels;`）。

此时，解决方案将无法编译。这是预期情况，因为您修改了接口签名，但尚未在代码的其他位置响应此更改。您将在后续活动中修复此问题。

### 步骤 2：向接口添加新的方法签名并实现它们

接下来，您需要向 `IItemsRepo` 接口添加四个用于创建、更新和删除操作的新方法签名，如下所示：

```csharp
int UpsertItem(Item item);
void UpsertItems(List items);
void DeleteItem(int id);
void DeleteItems(List itemIds);
```

在接口中定义这些方法后，您需要在 `ItemsRepo` 类中实现它们。

在 `ItemsRepo.cs` 文件中，为 `ItemsRepo` 类使用自动生成的方法实现来搭建这四个方法的框架。可选地，将它们移到类的底部并打破字母顺序排列，以便于查找。生成的代码应类似于以下内容：

```csharp
public int UpsertItem(Item item)
{
    throw new NotImplementedException();
}
public void UpsertItems(List items)
{
    throw new NotImplementedException();
}
public void DeleteItem(int id)
{
    throw new NotImplementedException();
}
public void DeleteItems(List itemIds)
{
    throw new NotImplementedException();
}
```

在 `UpsertItem(Item item)` 方法中，添加代码：如果项目 id 大于零则调用更新，否则插入新的 `Item`。

```csharp
public int UpsertItem(Item item)
{
    if (item.Id > 0)
    {
        return UpdateItem(item);
    }
    return CreateItem(item);
}
```

接下来，在 `ItemsRepo` 类的末尾，创建两个新的私有方法，供您刚刚添加的 `UpsertItem` 代码调用：一个用于 `CreateItem`，一个用于 `UpdateItem`。使用以下代码：

```csharp
private int CreateItem(Item item)
{
    _context.Items.Add(item);
    _context.SaveChanges();
    var newItem = _context.Items.ToList()
        .FirstOrDefault(x => x.Name.ToLower()
        .Equals(item.Name.ToLower()));
    if (newItem == null) throw new Exception("Could not Create the item as expected");
    return newItem.Id;
}
private int UpdateItem(Item item)
{
    var dbItem = _context.Items
        .Include(x => x.Category)
        .Include(x => x.ItemGenres)
        .Include(x => x.Players)
        .FirstOrDefault(x => x.Id == item.Id);
    if (dbItem == null) throw new Exception("Item not found");
    dbItem.CategoryId = item.CategoryId;
    dbItem.CurrentOrFinalPrice = item.CurrentOrFinalPrice;
    dbItem.Description = item.Description;
    dbItem.IsActive = item.IsActive;
    dbItem.IsDeleted = item.IsDeleted;
    dbItem.IsOnSale = item.IsOnSale;
    if (item.ItemGenres != null)
    {
        dbItem.ItemGenres = item.ItemGenres;
    }
    dbItem.Name = item.Name;
    dbItem.Notes = item.Notes;
    if (item.Players != null)
    {
        dbItem.Players = item.Players;
    }
    dbItem.PurchasedDate = item.PurchasedDate;
    dbItem.PurchasePrice = item.PurchasePrice;
    dbItem.Quantity = item.Quantity;
    dbItem.SoldDate = item.SoldDate;
    _context.SaveChanges();
    return item.Id;
}
```

对于 `UpsertItems(List<Item> items)` 方法，您将使用事务来批量处理所有项目的创建或更新操作。这样，如果批处理中的某个操作失败，整个事务将被回滚。

使用以下代码实现该方法：

## 任务 2：修改 `InventoryBusinessLayer`

在此任务中，您将修改 `InventoryBusinessLayer` 项目，使其与 `InventoryDatabaseLayer` 项目暴露的新功能协同工作。

### 步骤 1：修改 `IItemsService` 接口并添加新的 DTO

服务层（`InventoryBusinessLayer.ItemsService`）现在需要响应数据库层的新方法，并对 `Item` 到 `ItemDto` 进行一些映射，以使代码恢复到可编译和可工作的状态。

首先，在服务层接口中添加四个新方法，如下所示：

```csharp
int UpsertItem(CreateOrUpdateItemDto item);
void UpsertItems(List<CreateOrUpdateItemDto> item);
void DeleteItem(int id);
void DeleteItems(List<int> itemIds);
```

你还需要添加 `CreateOrUpdateItemDto` 类，以便能够编译此代码并使其进入工作状态。在 `InventoryModels` 项目中，在 *DTOs* 文件夹下，创建一个名为 `CreateOrUpdateItemDTO.cs` 的新文件，并将以下代码添加到文件中：

```csharp
public class CreateOrUpdateItemDto
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Description { get; set; }
    public string Notes { get; set; }
    public int CategoryId { get; set; }
    public bool IsActive { get; set; }
    public bool IsDeleted { get; set; }
    public List<Player> Players { get; set; }
    public List<ItemGenre> ItemGenres { get; set; }
}
```

请注意，在此 DTO 中，`Players` 和 `Genres` 的列表默认保留为 null。通过这种方式，解决方案可以忽略它们，以决定是否更新关系。如果用户想要删除关系，他们可以创建一个新的 `List`。如果用户想要更新列表，他们可以传入新列表并完全更新关系。

实现 `IItemsService` 接口中定义的四个方法，并可以选择将它们移动到 `ItemsService` 代码文件的底部，以便于查找。

### 步骤 2：修改 `ItemsService` 以实现新方法

在此步骤中，你将在 `ItemsService` 类中实现新功能。

实现 `IItemsService` 接口中定义的四个方法，并可以选择将它们移动到 `ItemsService` 代码文件的底部，以便于查找。

你需要做的第一件事是能够列出库存并将其作为 `ItemDto` 返回。这需要映射器实现驻留在 `ServiceLayer` 中。

在 `ItemsService` 类的顶部，在创建 `readonly dbRepo` 的行之后，添加代码行 `private readonly IMapper _mapper;`。然后在构造函数方法中添加实例化 `_mapper = mapper;`（该参数应该已经存在，只是直到现在才被使用）。

在 `GetItems` 方法中，将返回语句更改为：

```csharp
return _mapper.Map<IEnumerable<ItemDto>>(_dbRepo.GetItems());
```

此更改应解决 `GetItems` 方法存在的任何问题。

接下来，实现从数据库层获取数据的代码。不要忘记引入 `InventoryModels` 缺失的 using 语句。在此服务层，你基本上将再次只进行简单的传递。

```csharp
public int UpsertItem(CreateOrUpdateItemDto item)
{
    if (item.CategoryId < 1)
        throw new ArgumentException("Invalid CategoryId");
    return _dbRepo.UpsertItem(_mapper.Map<Item>(item));
}

public void UpsertItems(List<CreateOrUpdateItemDto> items)
{
    try
    {
        _dbRepo.UpsertItems(_mapper.Map<List<Item>>(items));
    }
    catch (Exception ex)
    {
        //TODO: better logging/not squelching
        Console.WriteLine($"The transaction has failed: {ex.Message}");
    }
}

public void DeleteItem(int id)
{
    if (id < 1)
        throw new ArgumentException("Invalid id");
    _dbRepo.DeleteItem(id);
}

public void DeleteItems(List<int> itemIds)
{
    try
    {
        _dbRepo.DeleteItems(itemIds);
    }
    catch (Exception ex)
    {
        //TODO: better logging/not squelching
        Console.WriteLine($"The transaction has failed: {ex.Message}");
    }
}
```

至此，您的数据库层就完成了。接下来，您将进入服务层。请记住，目前解决方案仍然无法编译，但如果您想检查代码的准确性或错误，`InventoryDatabaseLayer` 项目可以单独编译。

```csharp
public void UpsertItems(List<Item> items)
{
    using (var transaction = _context.Database.BeginTransaction())
    {
        try
        {
            foreach (var item in items)
            {
                var success = UpsertItem(item) > 0;
                if (!success) throw new Exception($"Error saving the item {item.Name}");
            }
            transaction.Commit();
        }
        catch (Exception ex)
        {
            //log it:
            Debug.WriteLine(ex.ToString());
            transaction.Rollback();
            throw;
        }
    }
}
```

如果保留 `Debug.WriteLine` 语句，请确保在类的顶部添加 `using System.Diagnostics;` 语句。

请注意，此方法使用 `using` 语句将批量执行包装在事务中。当所有操作成功完成时，事务被提交。如果任何一次迭代未能正确保存，则会抛出异常并记录，整个事务将被回滚。

值得注意的一点是，即使您在每次迭代中都调用了上下文来保存更改，您仍然可以回滚整个事务。这在先插入后更新的场景中也很有用，例如，您需要先插入一个项目，获取其 id，然后使用它来更新系统的其他部分。

另请注意，此代码利用了之前为 `UpsertItem` 方法构建的代码。

最后，让我们遵循相同的模式来实现两个 `Delete` 方法：

```csharp
public void DeleteItem(int id)
{
    var item = _context.Items.FirstOrDefault(x => x.Id == id);
    if (item == null) return;
    item.IsDeleted = true;
    _context.SaveChanges();
}

public void DeleteItems(List<int> itemIds)
{
    using (var transaction = _context.Database.BeginTransaction())
    {
        try
        {
            foreach (var itemId in itemIds)
            {
                DeleteItem(itemId);
            }
            transaction.Commit();
        }
        catch (Exception ex)
        {
            //log it:
            Debug.WriteLine(ex.ToString());
            transaction.Rollback();
            throw ex;  //make sure it is known that the transaction failed
        }
    }
}
```

这里值得注意的有趣之处在于，你将确保设置一些保护子句以防止问题，并处理事务不成功的情况。在现实世界中，你还需要实现更好的日志记录，以避免仅仅压制问题。

另一个有趣的点是，我们的映射器现在需要在 `Item` 和 `ItemDto` 之间双向工作。你还需要在 AutoMapper 配置中为新的 `CreateOrUpdateDto` 添加映射。

在主活动项目中，在 `InventoryMapper.cs` 文件中，将命令 `.ReverseMap()` 添加到 `Item` 到 `ItemDto` 的映射项中，以使映射双向工作，如下所示：

```
CreateMap().ReverseMap();
```

然后，为 `Item` 到 `CreateOrUpdateItemDto` 添加一个新的映射，如下所示，添加到 `CreateMaps` 方法中，确保在反转映射后忽略 `Category`：

```
CreateMap()
.ReverseMap()
.ForMember(x => x.Category, opt => opt.Ignore());
```

为了更清楚地了解 `InventoryMapper` 的更改，请查看图 11-12。

![../images/491632_2_En_11_Chapter/491632_2_En_11_Fig12_HTML.jpg](img/491632_2_En_11_Fig12_HTML.jpg)

**图 11-12**

`InventoryMapper` 类已更新，以处理 `Item` 到 `ItemDto` 的双向映射，并且 `Item` 也映射到 `CreateOrUpdateItemDto`。

现在数据库和服务层已经完成，你需要添加一些代码来运行程序。此时，解决方案应该能够成功构建。继续构建解决方案，以验证你的代码是否就位，并确保在继续之前没有编译器错误。

此外，运行你的项目，以确保在前两个任务中实现的任何映射配置或其他更改没有错误。如果出现任何错误，请确保已将 DTO 中的字段名称映射到基类中存在的确切字段名称（即，`Item` 到 `CreateOrUpdateItemDto` 中 `Players` 和 `ItemGenres` 的字段）。

### 任务 3：构建插入逻辑

在此任务中，你将处理来自主程序的新插入逻辑。

#### 步骤 1：添加实现插入功能的代码

通过更新 `Program.cs` 文件中的 `Main` 方法，开始实现用户层，以允许插入新项目。

在列出类别和颜色的调用之后，添加以下代码：

```
Console.WriteLine("是否要创建项目？");
var createItems = Console.ReadLine().StartsWith("y", StringComparison.OrdinalIgnoreCase);
if (createItems)
{
    Console.WriteLine("正在添加新项目");
    CreateMultipleItems();
    Console.WriteLine("项目已添加");
    var inventory = _itemsService.GetItems();
    inventory.ForEach(x => Console.WriteLine($"项目: {x}"));
}
```

接下来，将 `CreateMultipleItems` 代码添加为私有静态方法。

```
private static void CreateMultipleItems()
{
    Console.WriteLine("是否要批量创建项目？");
    bool batchCreate = Console.ReadLine().StartsWith("y", StringComparison.OrdinalIgnoreCase);
    var allItems = new List();
    bool createAnother = true;
    while (createAnother == true)
    {
        var newItem = new CreateOrUpdateItemDto();
        Console.WriteLine("正在创建新项目。");
        Console.WriteLine("请输入名称");
        newItem.Name = Console.ReadLine();
        Console.WriteLine("请输入描述");
        newItem.Description = Console.ReadLine();
        Console.WriteLine("请输入备注");
        newItem.Notes = Console.ReadLine();
        Console.WriteLine("请输入类别 [B]书籍, [M]电影, [G]游戏");
        newItem.CategoryId = GetCategoryId(Console.ReadLine().Substring(0, 1).ToUpper());
        if (!batchCreate)
        {
            _itemsService.UpsertItem(newItem);
        }
        else
        {
            allItems.Add(newItem);
        }
        Console.WriteLine("是否要创建另一个项目？");
        createAnother = Console.ReadLine().StartsWith("y", StringComparison.OrdinalIgnoreCase);
        if (batchCreate && !createAnother)
        {
            _itemsService.UpsertItems(allItems);
        }
    }
}
```

请注意，为简洁起见，此时不会添加任何 `Players` 或 `Genres`。如果您想深入到这个层面，可以随意添加该代码。

如果您之前清理过 using 语句并遇到一些错误，请确保添加任何缺失的 using 语句。

此方法中有几个有趣的地方。首先，您通过用户输入来验证他们是想要进行单次插入还是使用批量插入方法。然后，您收集用户的详细信息，直到他们完成操作，每次循环时，您要么将新项目添加到数据库并保存更改，要么将新项目添加到列表中，以便稍后批量添加。

无论哪种方式，当用户完成操作后，他们要么输入了多个项目并逐个保存，要么添加了多个项目，然后在事务中通过批量操作一次性保存。

另请注意，此方法中调用了名为 `GetCategoryId` 的通用方法，以获取 `Category`，这样我们就可以在添加项目时为其分配正确的类别 ID。

接下来，添加该通用 `GetCategoryId` 方法，作为另一个返回整数的私有静态方法。

```
private static int GetCategoryId(string input)
{
    switch (input)
    {
        case "B":
            return _categories.FirstOrDefault(x => x.Category.ToLower().Equals("books"))?.Id ?? -1;
        case "M":
            return _categories.FirstOrDefault(x => x.Category.ToLower().Equals("movies"))?.Id ?? -1;
        case "G":
            return _categories.FirstOrDefault(x => x.Category.ToLower().Equals("games"))?.Id ?? -1;
        default:
            return -1;
    }
}
```

您可能已经注意到，现在必须拥有系统中所有类别的引用。在方法顶部，与其他类级变量声明一起，添加这一行：

```
private static List _categories;
```

然后在 `ListCategoriesAndColors` 方法中设置类别，以便在插入和更新逻辑中使用。在从 `ListCategoriesAndColors` 方法返回之前，添加以下代码行：

```
_categories = results;
```

这将设置系统中要使用的类别列表。

#### 步骤 2：运行程序并插入一些项目

在运行程序时添加一个项目来测试当前的插入逻辑。例如，请参见图 11-13。

![../images/491632_2_En_11_Chapter/491632_2_En_11_Fig13_HTML.jpg](img/491632_2_En_11_Fig13_HTML.jpg)

**图 11-13** 使用刚构建的逻辑添加了一个新项目

添加第一个项目后，再次运行程序并批量添加项目。您可以在数据库层设置调试器断点，以便在运行时观察操作的实际执行情况。

在本练习结束时，尝试创建三到四个临时项目，以便在本活动的剩余部分中使用（操作完成后的示例输出请参见图 11-14）。

![../images/491632_2_En_11_Chapter/491632_2_En_11_Fig14_HTML.jpg](img/491632_2_En_11_Fig14_HTML.jpg)

**图 11-14** 批量添加了更多项目

### 任务 4：构建更新逻辑

在此任务中，您将执行与上一个任务类似的一组步骤，这次是允许更新现有项目。

为此，您需要添加逻辑来提示用户输入，就像我们在 `Insert` 方法中所做的那样。

#### 步骤 1：添加实现更新功能的代码

在 `Main` 程序的插入逻辑调用之后（即 `if (createItems)` 代码块结束之后），添加以下代码：

```
Console.WriteLine("Would you like to update items?");
var updateItems = Console.ReadLine().StartsWith("y", StringComparison.OrdinalIgnoreCase);
if (updateItems)
{
Console.WriteLine("Updating Item(s)");
UpdateMultipleItems();
Console.WriteLine("Items updated");
var inventory2 = _itemsService.GetItems();
inventory2.ForEach(x => Console.WriteLine($"Item: {x}"));
}
```

然后，在 `GetCategoryId` 方法之后，使用以下代码添加 `UpdateMultipleItems` 方法：

```
private static void UpdateMultipleItems()
{
Console.WriteLine("Would you like to update items as a batch?");
bool batchUpdate = Console.ReadLine().StartsWith("y", StringComparison.OrdinalIgnoreCase);
var allItems = new List();
bool updateAnother = true;
while (updateAnother == true)
{
Console.WriteLine("Items");
Console.WriteLine("Enter the ID number to update");
Console.WriteLine("*******************************");
var items = _itemsService.GetItems();
items.ForEach(x => Console.WriteLine($"ID: {x.Id} | {x.Name}"));
Console.WriteLine("*******************************");
int id = 0;
if (int.TryParse(Console.ReadLine(), out id))
{
var itemMatch = items.FirstOrDefault(x => x.Id == id);
if (itemMatch != null)
{
var updItem = _mapper.Map(_mapper.Map(itemMatch));
Console.WriteLine("Enter the new name [leave blank to keep existing]");
var newName = Console.ReadLine();
updItem.Name = !string.IsNullOrWhiteSpace(newName) ? newName : updItem.Name;
Console.WriteLine("Enter the new desc [leave blank to keep existing]");
var newDesc = Console.ReadLine();
updItem.Description = !string.IsNullOrWhiteSpace(newDesc) ? newDesc : updItem.Description;
Console.WriteLine("Enter the new notes [leave blank to keep existing]");
var newNotes = Console.ReadLine();
updItem.Notes = !string.IsNullOrWhiteSpace(newNotes) ? newNotes : updItem.Notes;
Console.WriteLine("Toggle Item Active Status? [y/n]");
var toggleActive = Console.ReadLine().Substring(0, 1).Equals("y", StringComparison.OrdinalIgnoreCase);
if (toggleActive)
{
updItem.IsActive = !updItem.IsActive;
}
Console.WriteLine("Enter the category - [B]ooks, [M]ovies, [G]ames, or [N]o Change");
var userChoice = Console.ReadLine().Substring(0, 1).ToUpper();
updItem.CategoryId = userChoice.Equals("N", StringComparison.OrdinalIgnoreCase) ? itemMatch.CategoryId
: GetCategoryId(userChoice);
if (!batchUpdate)
{
_itemsService.UpsertItem(updItem);
}
else
{
allItems.Add(updItem);
}
}
}
Console.WriteLine("Would you like to update another?");
updateAnother = Console.ReadLine().StartsWith("y", StringComparison.OrdinalIgnoreCase);
if (batchUpdate && !updateAnother)
{
_itemsService.UpsertItems(allItems);
}
}
}
```

请注意，此方法为用户提供了执行单次更新并保存，或者将更新批量合并为一次事务的机会。

#### 步骤 2：运行程序并更新一些项目

运行程序，先使用单次更新功能进行更新，然后再次运行并使用批量更新功能。你可以在业务层或数据库层设置断点来观察代码的实际运行情况。图 11-15 展示了一个输出示例。

![../images/491632_2_En_11_Chapter/491632_2_En_11_Fig15_HTML.jpg](img/491632_2_En_11_Fig15_HTML.jpg)

图 11-15

单项目更新按预期工作

请务必同时测试批量更新功能。

### 任务 5：构建删除逻辑

对于程序的最后一部分，你将遵循与之前相同的逻辑，来一次删除一个项目或批量删除项目。

#### 步骤 1：添加实现删除功能的代码

更新 `Main` 方法，使其包含删除 `Items` 的逻辑。同时添加一条语句，告知用户程序执行完毕。在你上一步刚添加的 `if (updateItems)` 代码块之后，添加以下代码来完成 `Main` 方法：

### 任务 5：实现删除功能

#### 步骤 1：添加删除逻辑

在 `Main` 方法中，`using` 语句的结束位置之后添加以下代码行：

```csharp
Console.WriteLine("Would you like to delete items?");
var deleteItems = Console.ReadLine().StartsWith("y", StringComparison.OrdinalIgnoreCase);
if (deleteItems)
{
    Console.WriteLine("Deleting Item(s)");
    DeleteMultipleItems();
    Console.WriteLine("Items Deleted");
    var inventory3 = _itemsService.GetItems();
    inventory3.ForEach(x => Console.WriteLine($"Item: {x}"));
}
```

然后，在 `using` 语句的结束位置之后添加以下代码行：

```csharp
Console.WriteLine("Program Complete");
```

在 `Main` 方法中实现此逻辑后，添加一个名为 `DeleteMultipleItems` 的方法，用于删除多个项目。

```csharp
private static void DeleteMultipleItems()
{
    Console.WriteLine("Would you like to delete items as a batch?");
    bool batchDelete = Console.ReadLine().StartsWith("y", StringComparison.OrdinalIgnoreCase);
    var allItems = new List<int>();
    bool deleteAnother = true;
    while (deleteAnother == true)
    {
        Console.WriteLine("Items");
        Console.WriteLine("Enter the ID number to delete");
        Console.WriteLine("*******************************");
        var items = _itemsService.GetItems();
        items.ForEach(x => Console.WriteLine($"ID: {x.Id} | {x.Name}"));
        Console.WriteLine("*******************************");
        if (batchDelete && allItems.Any())
        {
            Console.WriteLine("Items scheduled for delete");
            allItems.ForEach(x => Console.Write($"{x},"));
            Console.WriteLine();
            Console.WriteLine("*******************************");
        }
        int id = 0;
        if (int.TryParse(Console.ReadLine(), out id))
        {
            var itemMatch = items.FirstOrDefault(x => x.Id == id);
            if (itemMatch != null)
            {
                if (batchDelete)
                {
                    if (!allItems.Contains(itemMatch.Id))
                    {
                        allItems.Add(itemMatch.Id);
                    }
                }
                else
                {
                    Console.WriteLine($"Are you sure you want to delete the item {itemMatch.Id}-{itemMatch.Name}");
                    if (Console.ReadLine().StartsWith("y", StringComparison.OrdinalIgnoreCase))
                    {
                        _itemsService.DeleteItem(itemMatch.Id);
                        Console.WriteLine("Item Deleted");
                    }
                }
            }
        }
        Console.WriteLine("Would you like to delete another item?");
        deleteAnother = Console.ReadLine().StartsWith("y", StringComparison.OrdinalIgnoreCase);
        if (batchDelete && !deleteAnother)
        {
            Console.WriteLine("Are you sure you want to delete the following items: ");
            allItems.ForEach(x => Console.Write($"{x},"));
            Console.WriteLine();
            if (Console.ReadLine().StartsWith("y", StringComparison.OrdinalIgnoreCase))
            {
                _itemsService.DeleteItems(allItems);
                Console.WriteLine("Items Deleted");
            }
        }
    }
}
```

#### 步骤 2：运行程序并删除一些项目

运行程序以查看其完整运行效果。请务必测试删除单个项目以及批量删除项目的功能。图 11-16 展示了一个示例运行结果，其中我删除了一个条目。

![../images/491632_2_En_11_Chapter/491632_2_En_11_Fig16_HTML.jpg](img/491632_2_En_11_Fig16_HTML.jpg)

图 11-16 使用新的删除功能删除了一个项目

### 任务 6：更新事务范围

在最后一个任务中，你将了解事务范围以及如何在代码中使用它。

#### 步骤 1：了解事务范围

程序已经完成，但你还需要注意最后一个细节。这个细节就是事务范围。

目前，你有几个批量方法，它们只是在 `using` 语句中使用事务。在处理事务时，你需要确保将代码置于作用域内，而不是仅仅运行一个普通的事务。通过这样做，你可以确保对事务的隔离级别进行控制。

如果你不设置隔离级别，在一个繁忙的应用程序中，你很可能会遇到死锁和/或并发冲突的问题。

#### 步骤 2：为 `UpsertItems` 更新事务范围

要了解如何使用事务范围，请返回 `InventoryDatabaseLayer` 项目，在 `ItemsRepo.cs` 文件中找到 `UpsertItems` 方法。将 `UpsertItems` 方法修改为使用范围而非原始事务，用以下代码替换现有方法：

```csharp
public void UpsertItems(List<Item> items)
{
    using (var scope = new TransactionScope(TransactionScopeOption.Required
        , new TransactionOptions
        { IsolationLevel = IsolationLevel.ReadUncommitted }))
    {
        try
        {
            foreach (var item in items)
            {
                var success = UpsertItem(item) > 0;
                if (!success) throw new Exception($"Error saving the item {item.Name}");
            }
            scope.Complete();
        }
        catch (Exception ex)
        {
            //记录日志：
            Debug.WriteLine(ex.ToString());
            throw;
        }
    }
}
```

为清晰起见，请查看图 11-17。

![../images/491632_2_En_11_Chapter/491632_2_En_11_Fig17_HTML.jpg](img/491632_2_En_11_Fig17_HTML.jpg)

图 11-17 `UpsertItems` 方法中使用了事务范围

你可能还需要添加 `using` 语句 `using System.Transactions;`。

#### 步骤 3：为删除项目更新事务范围

最后，将删除方法的事务也修改为使用类似的事务范围，代码如下：

```csharp
public void DeleteItems(List<int> itemIds)
{
    using (var scope = new TransactionScope(TransactionScopeOption.Required
        , new TransactionOptions
        { IsolationLevel = IsolationLevel.ReadUncommitted }))
    {
        try
        {
            foreach (var itemId in itemIds)
            {
                DeleteItem(itemId);
            }
            scope.Complete();
        }
        catch (Exception ex)
        {
            //记录日志：
            Debug.WriteLine(ex.ToString());
            throw;  //确保事务失败已知晓
        }
    }
}
```

#### 步骤 4：运行程序以确保其仍能正常工作

务必运行程序，添加项目、更新项目、删除项目，并确保刚刚实施的代码更改没有破坏任何功能。

## 活动 11-2 总结

在此活动中，你构建了自己的存储库，并在解决方案中实现了几个工作单元。正如你在之前的讨论中已经了解到的，`EF` 本身内置了存储库和工作单元模式，在大多数情况下，你应该直接利用 `EF` 的内置功能。

然而，即使有了 `EF` 的能力，有时你也希望对逻辑有更多控制，并随之控制更改如何、什么以及何时应用到数据库。在这些情况下，在 `EF` 提供的基础上使用你自己的存储库和工作单元模式版本，通常可以满足你的需求。

## 章节总结

第 11 章让你有机会真正构建你的解决方案，使其非常健壮。此外，在本章中，你还有机会讨论了任何数据库`对象关系映射器 (ORM)`中的两种主要模式。

第一种模式——`存储库模式`——允许你使用每个操作的相同默认签名来处理任何实体。`EF` 内置了出色的存储库模式，我们通常可以利用上下文，只需几个简单的调用就能开始添加、删除、更新和列出数据，而无需我们做大量工作。

你学到的第二种模式是`工作单元模式`。在 `UoW` 模式中，你需要确保你的解决方案在整个业务流程中都是健壮的。虽然 `EF` 内置了工作单元，但等待保存更改可能并不总是最高效的解决方案，并且/或者如果操作因微小或不可预见的错误而持续被拒绝或无法按预期工作，可能会导致大量挫败感。

为了克服你可能遇到的任何限制，你了解了如何轻松创建自己的存储库来管理业务和数据关系。你还学习了如何使用事务来完成你自己的自定义工作单元，以保存更改，或者如果事务的任何部分失败，则回滚更改。

现在，你的解决方案已经分层以实现关注点分离，并且通过你构建的数据库操作相当健壮，你可以考虑将此代码发布到生产环境。然而，按原样发布代码目前风险极高，因为你还没有设置单元测试和集成测试。

在下一章中，你将添加单元测试和集成测试，以便将来可以修改代码而无需担心产生问题，并确信系统已准备好发布。

### 重要要点

完成本章后，你应该掌握以下内容：

*   `存储库模式`

*   `工作单元模式`

*   使用事务

*   事务范围

*   分层解决方案/构建健壮的生产就绪架构

### 结束语

在下一章中，你将通过添加适当的单元测试和集成测试来完成此解决方案，以确保对解决方案的修改、适配和功能实现可以充满信心地进行。