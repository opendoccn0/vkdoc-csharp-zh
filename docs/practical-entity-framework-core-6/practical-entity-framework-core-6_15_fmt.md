# 12. 单元测试、集成测试与模拟

## 测试你的代码是必须的，而非锦上添花

你的系统有数千行代码。至少有一个用户界面 (UI) 连接到你的业务层，并且你的系统有多个用户界面，从 Web 到设备到桌面到扫描仪到监视器等等。而现在，是时候更改一些代码了。也许这些代码已经存在了一段时间。很可能你并没有编写这些代码。系统肯定存在一些极其危险的场景，其中代码损坏可能意味着收入损失（甚至数百万），或者，在更高风险的场景中，可能危及生命。

### 代码需要更改

修改代码的指令已经传递给你。因此，你将更改系统核心支柱之一的深层组件中的代码，并且你需要确保系统的所有其他部分在这些更改后仍能保持功能。

此外，仿佛这个任务的风险还不够高，目前没有任何可用资源来帮助你对其余业务层组件或每个受支持设备的 UI 界面执行完整的回归测试。无论你喜欢与否，这都必然会发生在你身上，也许在你的职业生涯中已经发生过。

### 数据库是应用程序的生命线

尽管 UI 通常定义了用户如何查看数据并与数据交互，但数据库才是系统根基所在。没有数据库，没有业务层转换，没有整体领域设计的健壮性，UI 就只是页面上一个假装为用户做点什么的表单。

### 测试能拯救你的理智并保护系统

在前述场景中，拥有一个可以运行的全套自动化测试套件将是理想状态。本书不会深入探讨像 Selenium 或 Cypress.IO 这样的自动化 UI 测试解决方案，但作为负责应用程序业务层和数据库层的后端开发人员或全栈开发人员，你确实需要一些易于实现且可以依赖的解决方案。

然而，有许多不同层次的测试可以使用，因此你需要确定多少测试才算足够，以及每种类型的测试如何工作以推进你的任务并保护你免受未来问题的影响。此外，你需要理解为测试模拟数据意味着什么，以及你将如何以及何时使用每种类型的测试。

## 两种不同的方法，实现测试更改的能力

在本章中，你将花一些时间研究两种可以测试代码中数据库部分的方法。在采用这些不同的测试方法时，你将看到单元测试和集成测试之间的区别。

### 单元测试

你首先接触到的代码测试方法很可能是你之前就听说过的——`单元测试`。单元测试能够针对代码库运行简单且可重复的测试，并且这些测试不依赖于系统的其他部分——也就是说，测试的是独立的单元。此外，单元测试不需要连接任何数据库或其他数据存储机制。在某些情况下，单元测试中可能会使用文件，但这仅作为测试被测系统的辅助手段。

编写单元测试有许多不同的方法。大多数开发者认同两种基本的测试编写模式，这两种模式实际上归结为一种整体的测试策略。在你的单元测试中，你会将这两种方法结合使用。

第一种方法是简单的红-绿-重构方法：先编写测试，并确保如果代码有问题，测试会失败；然后编写代码使测试通过；最后重构测试以消除任何重复代码。

第二种方法是使用“安排-执行-断言”方法。在这种方法中，对于你编写的每个单元测试，首先安排测试所需的数据，然后执行需要测试的单个操作，最后通过断言来验证数据是否符合预期。

有关单元测试的更多信息，包括 AAA 模式以及如何在 Visual Studio 中编写单元测试，请查阅微软的以下链接：[`https://docs.microsoft.com/en-us/visualstudio/test/unit-test-basics?view=vs-2019`](https://docs.microsoft.com/en-us/visualstudio/test/unit-test-basics%253Fview%253Dvs-2019)。

### 使用的库

在执行单元测试时，你还需要模拟数据。为了实现模拟，你将使用一个比较流行的模拟库：`Moq`。此外，在单元测试中，你还会使用`Shouldly`库，它提供了一种极其用户友好的方式来断言事物是否符合预期。

### 集成测试

你将接触的第二种测试形式是集成测试。对于集成测试，你将利用.NET 内存数据库实例来生成数据库的内存版本，然后针对该数据库编写集成测试。

这种实现的好处是轻量级且可移植到任何开发环境。此外，使用内存数据库意味着你永远不必担心集成测试中的数据会因其他用户或某些测试数据库状态而不同步。通过集成测试，你也不必担心会搞乱共享的测试数据库甚至本地开发数据库，因为你不会连接到实际的数据库。

使用内存数据库解决方案的一个缺点是它们可能功能不全，或者不够健壮。因此，如果你的解决方案集成了大量存储过程，或者使用了大量数据库操作的函数，你应该考虑将集成测试指向一个托管在本地测试数据库中的数据库，专门用于在你的开发机器上进行测试。

当然，无法访问函数和过程的另一个解决方案就是模拟存储过程的结果，但这在某种程度上违背了集成测试的目的。

## 第 12 章的活动

对于第 12 章的活动，你将通过两个不同的活动涵盖两种不同类型的单元测试，并将它们应用到你自己开发的库存管理系统解决方案中。

每个活动在构建解决方案时都会涉及单元测试的各个方面。虽然这些简单的工作不会让你成为测试专家，但它应该能为你提供基础，让你在未来通过反复试验成为测试专家。

你要做的第一个活动是在`InventoryManager`系统的业务层实现一些简单的单元测试。虽然这些活动会保持简单，但这个单元测试解决方案将向你展示如何模拟一些数据并在单元测试中使用它们，以确保系统在业务层正常运行，而不与数据库层耦合或连接到实际数据库。

你要做的第二个活动将向你展示设置集成测试所需的工作，并演示如何确保你编写的代码与数据库按预期协同工作。

通过实现功能完整的数据集成测试，你可以使用真实数据（而不仅仅是虚构的预期数据）从头到尾观察系统的运行情况。

完成每个解决方案后，你将看到这两种测试系统方法的区别。你还将了解为什么这两种类型的测试在你的系统中都有其用武之地。此外，你将看到同时实施这两种类型的测试如何让你在未来需要修改系统时获得所期望的安心感。

## 活动 12-1：使用模拟进行单元测试

在第一个活动中，你将设置解决方案，然后放置单元测试，这些测试将帮助你确定代码在业务层级别是否按预期正常运行。

### 为测试进行模拟

在设置这些单元测试时，你将看到如何模拟数据并在单元测试中使用它们，以展示解决方案在良好和不良数据场景下均按预期工作。

### 任务 0：开始

此活动将沿用活动 11-2 结束时的文件，当时已经实现了分层重构和自定义工作单元。如果你一直按顺序操作，请继续使用你的文件。如果你不是按顺序操作，或者需要一套新的文件，请获取`EFCore_Activity12-1_StarterFiles`并用于此活动。无论哪种方式，请始终参考附录 A 以获取有关使用入门文件的更多信息。此外，请确保程序按预期运行。输出应类似于图 12-1 所示。

![../images/491632_2_En_12_Chapter/491632_2_En_12_Fig1_HTML.jpg](img/491632_2_En_12_Fig1_HTML.jpg)

图 12-1

初始输出应显示大部分功能符合预期

### 任务 1：向解决方案添加单元测试项目

在第一个任务中，你将向解决方案添加一个用于运行单元测试的新项目。

#### 步骤 1：添加测试项目

右键单击解决方案，然后选择 `添加` ➤ `新建项目`。

使用筛选器选择 `测试` 项目，然后选择 `MSTest 测试项目`（请参考图 12-2）。

![../images/491632_2_En_12_Chapter/491632_2_En_12_Fig2_HTML.jpg](img/491632_2_En_12_Fig2_HTML.jpg)

图 12-2 选择 MSTest 测试项目

将项目命名为 `InventoryManagerUnitTests`，然后创建它（参见图 12-3）。

![../images/491632_2_En_12_Chapter/491632_2_En_12_Fig3_HTML.jpg](img/491632_2_En_12_Fig3_HTML.jpg)

图 12-3 命名并创建 MSTest 测试项目

确保为测试项目选择了正确的目标框架（请参考图 12-4）。

![../images/491632_2_En_12_Chapter/491632_2_En_12_Fig4_HTML.jpg](img/491632_2_En_12_Fig4_HTML.jpg)

图 12-4 选择正确的目标框架对于确保项目兼容性至关重要

接下来，更新测试框架的 NuGet 包。打开 NuGet 包管理器并选择 `更新` 选项卡。测试项目通常会有四个包需要更新，其中三个是测试相关的，另一个是 `coverlet.collector` 测试包（如果你从入门文件开始，并且 EFCore 已发布更新版本，则可能还会有 EFCore 更新——你也可以随意更新这些包，只需记得同时更新所有项目以保持版本一致）。至少勾选三个测试项目旁边的复选框，或者如果你想全部更新，就勾选所有项目，然后点击 `更新` 按钮，将所有包更新到最新版本。图 12-5 清晰地展示了处理这些更新的概览。

![../images/491632_2_En_12_Chapter/491632_2_En_12_Fig5_HTML.jpg](img/491632_2_En_12_Fig5_HTML.jpg)

图 12-5 将新添加的测试包更新到最新版本

# 使用 Moq 进行单元测试

如前所述，你也可以随意更新 EFCore 包，将所有内容升级到最新版本。

## 任务 1：重命名测试文件和类

### 步骤 1：重命名 `UnitTest1.cs` 文件和类

要完成第一个任务，右键单击 `UnitTest1.cs` 文件，将其重命名为 `InventoryManagerUnitTests.cs`。当系统提示时，选择 `是` 以更新项目中的引用。图 12-6 展示了解决方案的当前状态。

![../images/491632_2_En_12_Chapter/491632_2_En_12_Fig6_HTML.jpg](img/491632_2_En_12_Fig6_HTML.jpg)

图 12-6 `InventoryManagerUnitTests` 已准备好编写代码

## 任务 2：编写你的第一个单元测试

在此任务中，你将开始为解决方案编写单元测试。

### 步骤 1：添加对服务层的引用并确保目标框架

在解决方案资源管理器中，右键单击你在上一个任务中创建的单元测试项目，然后选择 `添加` ➤ `项目引用`。然后选择服务层项目（`InventoryBusinessLayer`）作为引用（如图 12-7 所示）。

![../images/491632_2_En_12_Chapter/491632_2_En_12_Fig7_HTML.jpg](img/491632_2_En_12_Fig7_HTML.jpg)

图 12-7 在 `InventoryManagerUnitTests` 项目中添加对 `InventoryBusinessLayer` 项目的引用

请记住，这些单元测试的最终目标只是测试服务层，而不是测试实际的数据库代码。你将在本章的最后一个活动中通过集成测试来处理数据库代码。

另外，请注意，这个解决方案很简单，因此模拟（mocking）可能看起来有些多余且繁琐，收益不大。但我希望你能看到其价值，然后将你在这里学到的知识应用到更高级的实际场景中。

### 步骤 2：编写第一个单元测试

使用以下代码，在 `InventoryManagerUnitTests` 类中添加一个类型为 `IItemsService` 的私有实例变量，然后在该变量后面添加一个使用 `[TestInitialize]` 属性的方法，该方法将在每个测试之前运行：

```csharp
private IItemsService _itemsService;
[TestInitialize]
public void InitializeTests()
{
    _itemsService = new ItemsService();
}
```

为 `InventoryBusinessLayer` 项目添加 using 语句，以便定义 `IItemsService` 对象。

请注意，`new ItemsService` 的代码当前会被标记为错误，因为没有无参数的构造函数。稍后你会回来修复这个问题。首先，你需要获取一个数据库上下文。

要完成此步骤，将默认测试从 `TestMethod1` 重命名为 `TestGetItems`，然后在方法中放置如下代码（或者直接用此代码替换 `TestMethod1`）：

```csharp
[TestMethod]
public void TestGetItems()
{
    var result = _itemsService.GetItems();
    Assert.IsNotNull(result);
    Assert.IsTrue(result.Count > 0);
}
```

## 任务 3：获取并实现 Moq

在下一个任务中，你将获取 *Moq* 框架并实现代码来模拟 `InventoryManager` 数据库。

### 步骤 1：使用 NuGet 包管理器获取 Moq

暂时注释掉 `InitializeTests` 方法中有问题的代码行，以便项目能够正常生成。然后使用 `NuGet 包管理器` 来 `管理解决方案的 NuGet 包`。

搜索 *Moq*，然后使用 `安装` 按钮将其添加到 `InventoryManagerUnitTests` 项目中（请参考图 12-8）。

![../images/491632_2_En_12_Chapter/491632_2_En_12_Fig8_HTML.jpg](img/491632_2_En_12_Fig8_HTML.jpg)

图 12-8 将 Moq 添加到 `InventoryManagerUnitTests` 项目

### 步骤 2：使用 Moq 库实现模拟数据库层

添加 `Moq` 后，下一步需要创建数据库层的模拟，以便理解其工作原理。

编写任何单元测试的第一步都是明确被测系统是什么。本单元测试项目的被测系统将是 `InventoryBusinessLayer` 项目中的 items 服务。这意味着你需要能够调用 `InventoryBusinessLayer.ItemsService` 中的方法，并获取可供测试的结果。要在没有数据库的情况下实现这一点，你需要为数据库上下文提供模拟数据。

首先，为 `InventoryBusinessLayer` 项目添加一个新的模拟，代码如下，将其添加到 `InventoryManagerUnitTests` 中 `private IItemsService` 代码行之后：

```csharp
private Mock<IItemsRepo> _itemsRepo;
```

添加此代码需要引入 `Moq` 和 `InventoryDatabaseLayer`（通过 `InventoryBusinessLayer` 项目自动引用）的 using 语句。

接下来，在 `InitializeTests` 方法中，于创建新 `ItemsService` 的注释代码行之后，添加项目的初始化代码：

```csharp
_itemsRepo = new Mock<IItemsRepo>();
```

在该代码之后，添加代码以创建一个新的 items 列表，该列表将作为 `ItemsRepo` 中 `GetItems` 方法的模拟数据，如下所示：

```csharp
[TestInitialize]
public void InitializeTests()
{
    //_itemsService = new ItemsService();
    _itemsRepo = new Mock<IItemsRepo>();
    var items = new List<Item>() {
        new Item () { Id = 1, Name="星球大战 IV：新希望"
            , Description = "卢克的朋友们", CategoryId = 2  },
        new Item () { Id = 2, Name="星球大战 V：帝国反击战"
            , Description = "卢克的父亲", CategoryId = 2  },
        new Item () { Id = 3, Name="星球大战 VI：绝地归来"
            , Description = "卢克的妹妹", CategoryId = 2}
    };
}
```

这将需要在代码中添加 `InventoryModels` 和 `System.Collections.Generic` 的 using 语句。

接下来，添加一个调用，以告知 `ItemsRepo` 在单元测试中调用 `GetItems` 方法时应返回什么（模拟数据），如下所示：

```csharp
_itemsRepo.Setup(m => m.GetItems()).Returns(items);
```

为清晰起见，请查看图 12-9 所示的当前代码状态。

![../images/491632_2_En_12_Chapter/491632_2_En_12_Fig9_HTML.jpg](img/491632_2_En_12_Fig9_HTML.jpg)

图 12-9 显示当前代码，以确保到目前为止没有出现任何错误

请注意，目前该解决方案仍然无法按编写的方式运行；不过，构建项目应该不会产生错误，此时可能适合创建一个提交作为检查点，以便轻松恢复。

简而言之，请注意到目前为止你所做的操作展示了 `Moq` 的工作原理：

- 首先，创建一个你实际不想实例化但需要的对象的实例（即数据库层）。
- 然后，告知该对象在其方法被调用时应返回什么（`GetItems` 的模拟数据）。
- 最后，你可以利用这一点来增强对被测系统的单元测试，而无需与其他依赖项耦合（接下来你将通过测试 `ItemsService.GetItems` 方法来实现这一点）。

现在，你已经掌握了进行有效测试所需的知识。

### 步骤 3：引入 AutoMapper 和 AutoMapper 映射文件

为了利用服务层，你需要能够以与之前活动中从主活动项目的 `Program` 类中注入上下文和 AutoMapper 信息类似的方式，注入上下文和 AutoMapper 信息。

## 导入 AutoMapper NuGet 包

首先，导入 AutoMapper NuGet 包。一种简单的方法是使用“管理解决方案的 NuGet 包”中已安装的包，选择每个 AutoMapper 并将其添加到单元测试项目中（见图 12-10）。

![../images/491632_2_En_12_Chapter/491632_2_En_12_Fig10_HTML.jpg](img/491632_2_En_12_Fig10_HTML.jpg)

`图 12-10` 将两个 AutoMapper 库引入单元测试项目

导入 AutoMapper 库后，使用计算机上的文件资源管理器从主活动项目中复制 `InventoryMapper.cs` 文件，并将其放置到本地硬盘上的 `InventoryManagerUnitTests` 项目文件夹中。然后，它应该会自动显示在解决方案资源管理器中（见图 12-11）。或者，将单元测试项目的 `InventoryMapper` 类的命名空间更改为 `InventoryManagerUnitTests`。

![../images/491632_2_En_12_Chapter/491632_2_En_12_Fig11_HTML.jpg](img/491632_2_En_12_Fig11_HTML.jpg)

`图 12-11` `InventoryMapper` 文件被复制并用于 `InventoryManagerUnitTests` 项目

### 步骤 4：初始化映射器

接下来，我们将使用 `ClassInitialize` 属性确保在测试夹具实例化时映射器已设置好。`ClassInitialize` 方法需要一个 `TestContext`。

在 `_itemsRepo` 声明之后添加类级变量，以便映射器能按预期工作：

```
private static MapperConfiguration _mapperConfig;
private static IMapper _mapper;
private static IServiceProvider _serviceProvider;
public TestContext TestContext { get; set; }
```

你需要为这些变量添加 `System` 和 `AutoMapper` 的 using 语句，以便正确引用。

从主活动项目的 `Program` 类的 `BuildMapper` 方法中复制代码，并在 `InventoryManagerUnitTests` 文件中添加一个新的初始化方法，如下所示（其中包含你需要的代码）：

```
[ClassInitialize]
public static void InitializeTestEnvironment(TestContext testContext)
{
    var services = new ServiceCollection();
    services.AddAutoMapper(typeof(InventoryMapper));
    _serviceProvider = services.BuildServiceProvider();
    _mapperConfig = new MapperConfiguration(cfg =>
    {
        cfg.AddProfile<InventoryMapper>();
    });
    _mapperConfig.AssertConfigurationIsValid();
    _mapper = _mapperConfig.CreateMapper();
}
```

这将需要添加 `Microsoft.Extensions.DependencyInjection` 的 using 语句。请注意，它利用了 `TestContext` 的公共属性。

## 任务 4：重构 InventoryBusinessLayer 使其与上下文无关

通过编写此单元测试并意识到没有特定的数据库上下文就无法创建业务层，你发现业务/服务层与数据库的耦合过于紧密。

### 步骤 1：向 InventoryBusinessLayer 的 ItemsService 类添加新构造函数

在 `InventoryBusinessLayer` 项目的 `ItemsService.cs` 文件中，添加以下构造函数，该构造函数允许你在不指定数据库上下文的情况下构建业务/服务层：

```
public ItemsService(IItemsRepo dbRepo, IMapper mapper)
{
    _dbRepo = dbRepo;
    _mapper = mapper;
}
```

你的 `ItemsService` 现在应该有两个显式构造函数（见图 12-12）。

![../images/491632_2_En_12_Chapter/491632_2_En_12_Fig12_HTML.jpg](img/491632_2_En_12_Fig12_HTML.jpg)

`图 12-12` `ItemsService` 现在可以使用预制的 `dbRepo` 进行构造，从而减少了对数据库实现的耦合

由于此单元测试表明数据库耦合过于紧密，你最终应移除原始构造函数，并重构受该构造函数移除影响的任何代码。为简洁起见，本活动中省略了该步骤。

### 步骤 2：修复单元测试以创建 items 服务

现在你已经有了一个模拟数据库，并且可以在没有数据库上下文的情况下实例化 `ItemsService`，请返回 `InventoryManagerUnitTests` 类，并取消对创建新 `ItemsService` 调用的注释。

将该调用移至 `InitializeTests` 方法的末尾，然后将代码修改为以下代码行：

```
_itemsService = new ItemsService(_itemsRepo.Object, _mapper);
```

这将允许你使用注入的数据库层模拟对象来测试 items 服务。

## 任务 5：运行单元测试并重构

在此任务中，你将运行单元测试，然后重构代码使其结构良好。你还将实现 `Shouldly` 库，以便能够轻松创建有用的单元测试。

### 步骤 1：运行单元测试

一切就绪后，是时候运行测试来查看所有组件协同工作了。

使用快捷键 `Ctrl+R+T` 或右键单击 `TestGetItems` 方法并选择 `运行测试`（参见图 12-13）。

![../images/491632_2_En_12_Chapter/491632_2_En_12_Fig13_HTML.jpg](img/491632_2_En_12_Fig13_HTML.jpg)

`图 12-13` 手动运行单元测试

测试应通过，如图 12-14 所示。

![../images/491632_2_En_12_Chapter/491632_2_En_12_Fig14_HTML.jpg](img/491632_2_En_12_Fig14_HTML.jpg)

`图 12-14` 此时测试按预期通过

因此，如果你想查看实际数据和值，可以随时调试测试，以了解其从头到尾的执行过程。然而，正如你所见，这个测试过于基础，目前还不能简单地称之为“良好”。

### 步骤 2：重构 `InventoryMapperUnitTest` 类中的代码

接下来，请注意，目前单元测试非常基础，并且你知道要完全测试此系统，需要在数据库层做更多工作，最终还需要处理 `CategoriesRepo`。到那时，你不会希望所有代码都堆积在 `InitializeTests` 方法中。

### 步骤 3：重构数据库模拟

首先，右键单击从创建新 `Mock<IItemsRepo>` 到包含 `Setup` 的代码行之间的代码，然后使用上下文菜单将其重构为一个新方法。将新的重构方法命名为 `InstantiateItemsRepoMock`（请参阅图 12-15 以获得更清晰的说明）。

![../images/491632_2_En_12_Chapter/491632_2_En_12_Fig15_HTML.jpg](img/491632_2_En_12_Fig15_HTML.jpg)

`图 12-15` 构建 `ItemsRepo` 模拟的代码被重构为一个新方法

接下来，为 items 的标题和描述字符串创建常量值，并将此代码放在类顶部附近：

```
# 活动 12-1：使用 Moq 进行单元测试

## 步骤 3：重构测试代码

首先，将常量定义提取到测试类中。

```csharp
private const string TITLE_NEWHOPE = "Star Wars IV: A New Hope";
private const string TITLE_EMPIRE = "Star Wars V: The Empire Strikes Back";
private const string TITLE_RETURN = "Star Wars VI: The Return of the Jedi";
private const string DESC_NEWHOPE = "Luke's Friends";
private const string DESC_EMPIRE = "Luke's Dad";
private const string DESC_RETURN = "Luke's Sister";
```

或者，在大型系统中，考虑将所有常量重构到一个单独的文件中。

接下来，重构原始 `items` 列表的创建以使用这些常量，并将列表的创建移到其自己的方法中。

```csharp
private void InstantiateItemsRepoMock()
{
    _itemsRepo = new Mock<IItemsRepo>();
    var items = GetItemsTestData();
    _itemsRepo.Setup(m => m.GetItems()).Returns(items);
}

private List<Item> GetItemsTestData()
{
    return new List<Item>() {
        new Item() { Id = 1, Name = TITLE_NEWHOPE, Description = DESC_NEWHOPE, CategoryId = 2 },
        new Item() { Id = 2, Name = TITLE_EMPIRE, Description = DESC_EMPIRE, CategoryId = 2 },
        new Item() { Id = 3, Name = TITLE_RETURN, Description = DESC_RETURN, CategoryId = 2 }
    };
}
```

此时，你可以更好地控制测试数据，并且能够轻松检查从服务调用正确返回的值。

## 步骤 4：获取 `Shouldly`

虽然此时完全可以使用默认的 `Assert` 语句完成单元测试，但你应该切换到 `Shouldly`。这将为你提供更好的单元测试语法。

使用 NuGet 包管理器为 `InventoryManagerUnitTests` 项目引入 `Shouldly` 库（请参阅图 12-16）。

![../images/491632_2_En_12_Chapter/491632_2_En_12_Fig16_HTML.jpg](img/491632_2_En_12_Fig16_HTML.jpg)

图 12-16 使用 NuGet 获取 `Shouldly` 库

现在你已经有了 `Shouldly`，返回 `TestGetItems` 方法并使用以下代码进行重构：

```csharp
public void TestGetItems()
{
    var result = _itemsService.GetItems();
    result.ShouldNotBeNull();
    result.Count.ShouldBe(3);
    var expected = GetItemsTestData();
    var item1 = result[0];
    item1.Name.ShouldBe(TITLE_NEWHOPE);
    item1.Description.ShouldBe(DESC_NEWHOPE);
    var item2 = result[1];
    item2.Name.ShouldBe(expected[1].Name);
    item2.Description.ShouldBe(expected[1].Description);
}
```

## 步骤 5：运行测试

现在代码已重构，运行测试。你的测试仍应通过，并且你现在已为解决方案设置了框架，以便将来添加更复杂的单元测试。

## 活动 12-1 总结

在此活动中，你学习了如何在解决方案中开始使用单元测试。单元测试中的一个主要角色是 `Moq` 库，它使你能够创建数据库的底层依赖关系，而无需实际使用数据库。在这里，你可以看到创建极其轻量级单元测试的价值，这些测试真正测试被测系统，而无需担心底层数据库。数据库本身将在未来的项目中作为集成测试进行测试。

将单元测试和集成测试分开，对于确保解决方案既经过全面测试，又易于维护和扩展至关重要。

在此解决方案中，你使用 `Moq` 为 `items` 服务创建了一个模拟数据库仓库。你注入了一些 `items` 的数据，并能够证明 `items` 服务按预期工作，从数据库层返回 `items`。要将其提升到下一个级别，你需要重复类似的过程来模拟 `CategoriesRepo`，利用 `CategoriesService`，并确保服务层按预期返回数据。此外，你应该编写所有必需的单元测试。特别值得关注的方法是那些不仅仅是检索数据，还对数据进行操作的方法。

# 活动 12-2：使用内存数据库进行集成测试

在此活动中，你将学习在解决方案中设置集成测试。集成测试的好处在于，你将能够模拟使用实际数据库，比你在上一个活动中运行的模拟测试深入一个层次。对于此活动，你将使用内存数据库来完成这些测试，但如果出现问题，你完全可以通过连接字符串将集成测试指向一个已建立的数据库实例。

## 任务 0：开始

此活动将沿用活动 12-1 结束时的文件。如果你一直按顺序操作，请继续使用你的文件。如果你未按顺序操作或需要一组新文件，请获取 `EFCore_Activity12-2_StarterFiles` 并用于此活动。无论哪种方式，一如既往，请确保你的数据库连接字符串正确，并且没有待处理的迁移。此外，请确保程序按预期运行。

## 任务 1：创建新的 xUnit 项目

在本章 12 的第二个活动中，你将设置解决方案，然后配置集成测试，这些测试将帮助你确定代码在数据库层面是否按预期正常运行。

作为 `MSTest` 项目的替代方案，在本活动中，你将使用一种不同类型的测试项目——`xUnit` 测试。当你看到 `xUnit` 的实际应用时，我相信你会同意这一转变是值得的。

### 步骤 1：创建并设置新的 xUnit 测试项目

首先，右键单击解决方案，然后选择 `添加` ➤ `新建项目`，与上一个活动相同。不过，这次请选择 `xUnit 测试项目`（见图 12-17）。

![../images/491632_2_En_12_Chapter/491632_2_En_12_Fig17_HTML.jpg](img/491632_2_En_12_Fig17_HTML.jpg)

图 12-17 一个新的 xUnit 项目已添加到解决方案中

将新项目命名为 `InventoryManagerIntegrationTests`，选择正确的目标框架，然后创建项目。这将生成一个使用 `[Fact]` 特性的默认测试。`Fact` 是一种只运行一次且不带参数的测试。

`xUnit` 还有第二种测试类型，即 `[Theory]`。`Theory` 测试使用内联数据来设置条件，并使用参数允许单个测试多次运行。

为了执行集成测试，你需要访问数据库。为此，在 `InventoryManagerIntegrationTests` 项目中，使用 `添加` ➤ `项目引用` 添加对 `InventoryDatabaseLayer` 项目的引用，然后设置对 `InventoryDatabaseLayer` 项目的引用（见图 12-18）。

![../images/491632_2_En_12_Chapter/491632_2_En_12_Fig18_HTML.jpg](img/491632_2_En_12_Fig18_HTML.jpg)

图 12-18 在 IntegrationTests 项目中设置对 `InventoryDatabaseLayer` 项目的引用

项目创建时生成的默认文件和类名是 `UnitTest1`。请将该文件和类名更改为与项目名称 `InventoryManagerIntegrationTests` 一致。当系统提示时，选择 `是` 以重命名其他引用。

### 步骤 2：获取此解决方案所需的 NuGet 包

集成测试项目还需要引用 `EntityFrameworkCore`、`AutoMapper` 和 `Shouldly`。请使用 NuGet 包管理器确保你拥有以下所有引用：
```

```
Automapper
Automapper.Extensions.Microsoft.DependencyInjection
Microsoft.EntityFrameworkCore
Microsoft.EntityFrameworkCore.SqlServer
Microsoft.EntityFrameworkCore.Tools
Microsoft.Net.Test.Sdk
xunit
xunit.runner.visualstudio
coverlet.collector
Shouldly
```

此外，你还需要一个名为 `Microsoft.EntityFrameworkCore.InMemory` 的最终包。查看图 12-19 中显示的项目文件，以查看所有预期的包（请注意，你的版本号几乎肯定会与图中所示不同，这是正常现象）。

![../images/491632_2_En_12_Chapter/491632_2_En_12_Fig19_HTML.jpg](img/491632_2_En_12_Fig19_HTML.jpg)

图 12-19

`InventoryManagerIntegrationTests` 的项目文件显示了所有预期的 NuGet 包引用

### 任务 2：设置用于数据种子和集成测试的预期数据

为了准备测试数据库，首先设置数据。为此，你需要植入一些数据，并确保内存数据库已连接并按预期工作。

#### 步骤 1：为测试配置数据库、AutoMapper 和常量变量

首先，将 `InventoryManagerIntegrationTests` 的类代码设置如下：

```csharp
public class InventoryManagerIntegrationTests
{
    public InventoryManagerIntegrationTests()
    {
        SetupOptions();
    }
    private void SetupOptions()
    {
    }
    [Fact]
    public void Test1()
    {
    }
}
```

为了节省时间并避免后续问题，请将以下 `using` 语句放在 `InventoryManagerIntegrationTests` 类文件的顶部：

```csharp
using AutoMapper;
using EFCore_DBLibrary;
using InventoryDatabaseLayer;
using InventoryModels;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using Shouldly;
using System;
using System.Linq;
using Xunit;
```

在类文件的顶部添加一个类级变量来存储选项，如下所示：

`DbContextOptions<InventoryDbContext> _options;`

在 `SetupOptions` 方法中，你将创建数据库。在设置方法中添加以下代码来实例化内存数据库：

```csharp
private void SetupOptions()
{
    _options = new DbContextOptionsBuilder()
        .UseInMemoryDatabase(databaseName: "InventoryManagerTest")
        .Options;
}
```

接下来，你需要像上一个活动一样设置映射器。在项目中创建一个名为 `InventoryMapper.cs` 的文件，并从主活动项目或 `InventoryManagerUnitTests` 项目中复制 `InventoryMapper` 类的代码，确保保持当前命名空间为 `InventoryManagerIntegrationTests`。

一旦 `InventoryMapper` 就位，在 `DbContextOptions` 声明之后，立即向 `InventoryManagerIntegrationTests` 类添加三个类级变量：

```csharp
private static MapperConfiguration _mapperConfig;
private static IMapper _mapper;
private static IServiceProvider _serviceProvider;
```

接下来，通过在 `SetupOptions` 方法中 `_options` 变量初始化之后添加以下代码，来设置映射配置和映射器：

```csharp
var services = new ServiceCollection();
services.AddAutoMapper(typeof(InventoryMapper));
_serviceProvider = services.BuildServiceProvider();
_mapperConfig = new MapperConfiguration(cfg =>
{
    cfg.AddProfile<InventoryMapper>();
});
_mapperConfig.AssertConfigurationIsValid();
_mapper = _mapperConfig.CreateMapper();
```

确保添加所有必要的 `using` 语句，以保证代码能够编译。

接下来，添加一个类级变量，用于在测试中创建 `InventoryDatabaseRepo` 对象的新版本。

```csharp
private IItemsRepo _dbRepo;
```

最后，添加以下常量变量：

```csharp
private const string COLOR_BLUE = "Blue";
private const string COLOR_RED = "Red";
private const string COLOR_GREEN = "Green";
private const string COLOR_BLUE_VALUE = "#0000FF";
private const string COLOR_RED_VALUE = "#FF0000";
private const string COLOR_GREEN_VALUE = "#00FF00";
private const string CAT1_NAME = "CAT1 Books";
private const string CAT2_NAME = "CAT2 Movies";
private const string CAT3_NAME = "CAT3 Music";
private const string ITEM1_NAME = "Item 1 Name";
private const string ITEM2_NAME = "Item 2 Name";
private const string ITEM3_NAME = "Item 3 Name";
private const string ITEM1_DESC = "Item 1 DESC";
private const string ITEM2_DESC = "Item 2 DESC";
private const string ITEM3_DESC = "Item 3 DESC";
private const string ITEM1_NOTES = "Item 1 Notes Good";
private const string ITEM2_NOTES = "Item 2 Notes Fair";
private const string ITEM3_NOTES = "Item 3 Notes Poor";
```

#### 步骤 2：设置数据

将默认的 `Test1` 测试方法名称更改为 `TestGetItems`。在该方法中，添加一个 `using` 语句并实例化上下文。然后使用上下文和映射器实例化一个 `dbRepo`。此外，在 `using` 语句之前添加一个方法调用，以调用 `BuildDefaults`。存根化 `BuildDefaults` 方法。所有这些都可以通过以下代码完成：

```csharp
[Fact]
public void TestGetItems()
{
    //arrange
    BuildDefaults();
    using (var context = new InventoryDbContext(_options))
    {
        //act
        //assert
    }
}
private void BuildDefaults()
{
}
```

在 `BuildDefaults` 方法中，添加代码以创建三个 `Colors`、`Categories` 和 `Items`。此外，添加代码以防止在数据库已存在默认项时重复创建。

```
private void BuildDefaults()
{
    using (var context = new InventoryDbContext(_options))
    {
        var item1Detail = context.Items.SingleOrDefault(x => x.Name.Equals(ITEM1_NAME));
        var item2Detail = context.Items.SingleOrDefault(x => x.Name.Equals(ITEM2_NAME));
        var item3Detail = context.Items.SingleOrDefault(x => x.Name.Equals(ITEM3_NAME));
        if (item1Detail != null && item2Detail != null && item3Detail != null) return;

        var color1 = new CategoryDetail() { ColorName = COLOR_BLUE, ColorValue = COLOR_BLUE_VALUE };
        var color2 = new CategoryDetail() { ColorName = COLOR_RED , ColorValue = COLOR_RED_VALUE };
        var color3 = new CategoryDetail() { ColorName = COLOR_GREEN , ColorValue = COLOR_GREEN_VALUE };

        var cat1 = new Category()
        {
            CategoryDetail = color1,
            IsActive = true,
            IsDeleted = false,
            Name = CAT1_NAME
        };
        var cat2 = new Category()
        {
            CategoryDetail = color2,
            IsActive = true,
            IsDeleted = false,
            Name = CAT2_NAME
        };
        var cat3 = new Category()
        {
            CategoryDetail = color3,
            IsActive = true,
            IsDeleted = false,
            Name = CAT3_NAME
        };

        context.Categories.Add(cat1);
        context.Categories.Add(cat2);
        context.Categories.Add(cat3);
        context.SaveChanges();

        var category1 = context.Categories.Single(x => x.Name.Equals(CAT1_NAME));
        var category2 = context.Categories.Single(x => x.Name.Equals(CAT2_NAME));
        var category3 = context.Categories.Single(x => x.Name.Equals(CAT3_NAME));

        var item1 = new Item()
        {
            Name = ITEM1_NAME,
            Description = ITEM1_DESC,
            Notes = ITEM1_NOTES,
            IsActive = true,
            IsDeleted = false,
            CategoryId = category1.Id
        };
        context.Items.Add(item1);

        var item2 = new Item()
        {
            Name = ITEM2_NAME,
            Description = ITEM2_DESC,
            Notes = ITEM2_NOTES,
            IsActive = true,
            IsDeleted = false,
            CategoryId = category2.Id
        };
        context.Items.Add(item2);

        var item3 = new Item()
        {
            Name = ITEM3_NAME,
            Description = ITEM3_DESC,
            Notes = ITEM3_NOTES,
            IsActive = true,
            IsDeleted = false,
            CategoryId = category3.Id
        };
        context.Items.Add(item3);

        context.SaveChanges();
    }
}
```

现在系统已设置完毕，可以运行一些集成测试了。

### 任务 3：编写集成测试

在本活动的最后一个任务中，你将编写几个集成测试，以了解如何使用 `Fact` 和 `Theory` 属性。

#### 步骤 1：使用 xUnit `Fact` 测试测试 `GetItems` 方法

在 `TestGetItems` 测试中，在上下文 `using` 块内部，创建一个新的 `DatabaseRepo` 对象，然后获取库存项。在测试的“act”部分添加以下代码：

```
_dbRepo = new ItemsRepo(context, _mapper);
var items = _dbRepo.GetItems();
```

通过在 `TestGetItems` 方法的“assert”部分添加以下代码，断言库存项与数据库中的预期一致（别忘了引入 `Shouldly` 的 `using` 语句）：

```
items.ShouldNotBeNull();
items.Count.ShouldBe(3);
var first = items.First();
first.Name.ShouldBe(ITEM1_NAME);
first.Description.ShouldBe(ITEM1_DESC);
first.Notes.ShouldBe(ITEM1_NOTES);
first.Category.Name.ShouldBe(CAT1_NAME);
var second = items.SingleOrDefault(x => x.Name.ToLower() == ITEM2_NAME.ToLower());
second.ShouldNotBeNull();
second.Description.ShouldBe(ITEM2_DESC);
second.Notes.ShouldBe(ITEM2_NOTES);
second.Category.Name.ShouldBe(CAT2_NAME);
```

运行测试并进行调试，以查看测试的实际效果。测试应如预期通过（如图 12-20 所示）。

![../images/491632_2_En_12_Chapter/491632_2_En_12_Fig20_HTML.jpg](img/491632_2_En_12_Fig20_HTML.jpg)

图 12-20

`GetItems` 集成测试按预期工作

至此，你已经准备好完成集成测试的编写。在剩下的每个场景中，你只需要映射数据并确保数据按预期存在于数据库中。

#### 步骤 2：使用 xUnit `Theory` 测试测试 `CategoryDetails`

使用 xUnit，你可以创建一个理论，让你能够使用不同的参数多次运行测试。回顾之前的 `GetItems` 测试。只需稍加代码，该测试就可以测试所有三个种子项。但是，如果你可以只编写一次代码并测试所有项呢？使用 xUnit `Theory`，你就可以做到这一点。

对于此测试，你将编写一个 `Theory` 测试来测试所有 `Categories` 和 `CategoryDetails`，并且你将使用可重用代码仅通过一个测试来完成。

添加以下测试方法作为理论，并设置三个内联数据，每个类别一个：

# 章节总结

在本章中，你学习了两种针对数据库和解决方案代码编写测试的方法。第一种测试策略是编写单元测试。第二种测试策略是使用集成测试。

## 单元测试

单元测试非常适合在脱离实际数据库实现的情况下测试分层代码。你在模拟数据库层并从数据库层返回模拟数据以测试服务层功能时，就已经见识到了这一点。

## 集成测试

当你想要测试实际数据库与代码的整体功能时，集成测试至关重要。集成测试能够确保你可以信赖数据库层和`DBContext`按预期工作。

## Shouldly 和 xUnit

除了这两种测试类型，你还看到了`MSTest`和`xUnit`测试之间的区别。你还引入了`Shouldly`库，以便能够使用更友好的语法轻松测试代码。

## 依赖与注入以实现层解耦

为了测试一个系统，依赖项必须是可注入的。在最后两章中，你花了大量时间将系统和代码解耦到接口，以便能够使各层易于测试。

随着系统被分层并使用单元测试和集成测试进行测试，你可以对系统的整体架构更有信心，并且在维护操作期间也能更加安心。

既然你已经构建了这个架构良好且经过测试的健壮系统，那么就可以准备学习一些你需要了解的具体用例场景了。第一个主题将是转向异步开发，你将在下一章中学习。

## 活动 12-2 总结

在第二个活动中，你创建了使用`EFCore`内置内存数据库在内存中运行集成测试的能力。

运行集成测试使你能够测试数据库中的实际数据。设置数据库后，你可以通过直接使用上下文将`Items`、`Categories`和`CategoryDetails`添加到数据库中。

有了数据，你现在就可以测试任何可用的库存方法，这些方法通过 LINQ 对`DBContext`执行。

在本活动结束时，你只测试了其中两个方法。如果你想要更多练习，可以花些时间测试插入、更新和删除方法。

最后要记住的一点是，使用数据库的内存版本时，你无法访问存储过程，因此对于任何涉及存储过程的测试，你都需要在集成测试之外测试该逻辑，以确保它们按预期工作。如果你需要一个依赖于存储过程结果的测试，你可以模拟存储过程的结果，并将其用于测试的其余细节。

### 任务 4：重构代码

为了完成本活动，请从每个测试中移除对`BuildDefaults`的单独调用，并在`InventoryManagerIntegrationTests`构造函数中进行调用。

```csharp
public InventoryManagerIntegrationTests()
{
    SetupOptions();
    BuildDefaults();
}
```

最后运行一次测试，以确保重构没有破坏现有的测试。

```csharp
[Theory]
[InlineData(CAT1_NAME, COLOR_BLUE, COLOR_BLUE_VALUE)]
[InlineData(CAT2_NAME, COLOR_RED, COLOR_RED_VALUE)]
[InlineData(CAT3_NAME, COLOR_GREEN, COLOR_GREEN_VALUE)]
public void TestCategoryColors(string name, string color, string colorValue)
{
    //arrange
    BuildDefaults();
    using (var context = new InventoryDbContext(_options))
    {
        //act
        var categoriesRepo = new CategoriesRepo(context, _mapper);
        var categories = categoriesRepo.ListCategoriesAndDetails();
        categories.ShouldNotBeNull();
        categories.Count.ShouldBe(3);
        var category = categories.FirstOrDefault(x => x.Category.Equals(name));
        category.ShouldNotBeNull();
        category.CategoryDetail.Color.ShouldBe(color);
        category.CategoryDetail.Value.ShouldBe(colorValue);
    }
}
```