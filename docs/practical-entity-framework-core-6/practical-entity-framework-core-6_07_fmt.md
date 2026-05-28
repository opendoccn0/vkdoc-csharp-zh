# 4. 模型与数据上下文

在本章中，我们将深入研究数据上下文和模型的创建，并更详细地了解这些对象如何在 Entity Framework 的代码优先数据库编程中协同工作。

到本章结束时，你将回顾并更加熟悉数据库上下文（`DBContext`）的一些内部工作原理。通过实际示例，你还将非常熟悉如何使用模型来构建数据库表。

最终，你将学习更多关于使用模型和迁移来构建数据库中的架构和关系的内容，但本章将专注于数据库表的基本设置，以及如何使用 `DBContext` 标识要包含在迁移中的对象。你将在后续章节中以此知识为基础。

## 什么是数据库上下文？为什么需要它？

在深入探讨 `DBContext` 及其重要性之前，也需要首先明确一点：你可能从未使用过 `DBContext`。如果你正在阅读本书，并且习惯于使用旧版 `EF`（`EF4.1` 之前的版本），或者之前在数据库工作中采用非代码优先的方式，那么你可能从未见过或使用过 `DBContext`。在这些使用场景中，你可能对名为 `ObjectContext` 的对象比较熟悉。`ObjectContext` 包含了与数据库交互所需的所有方法，例如 `CreateDatabase`、`SaveChanges` 等（更多信息请参见 [`https://docs.microsoft.com/en-us/dotnet/api/system.data.entity.core.objects.objectcontext?view=entity-framework-6.2.0`](https://docs.microsoft.com/en-us/dotnet/api/system.data.entity.core.objects.objectcontext%253Fview%253Dentity-framework-6.2.0)）。

请知悉，此后你将不再使用 `ObjectContext`，而是使用 `DBContext` 对象。

### DBContext 与 ObjectContext 的对比

在早期版本的 `EF` 中，`DbContext` 在某些情况下可以充当 `ObjectContext` 的装饰器，因为可以通过包装 `ObjectContext` 来创建 `DBContext`。必要时也可以从 `DBContext` 访问底层的 `ObjectContext`。但在 `EFCore6` 中，你将不能再采用这种方式，也不应该再这样做。大多数情况下，你现在将使用 `DBContextOptionsBuilder`。

在 `EF6` 中，`DBContext` 和 `ObjectContext` 都是同一接口 `IObjectContextAdapter` 的实现。借助这个共同的定义，以及 `DBContext` 能够像装饰器一样工作的能力，就可以从具有 `.edmx` 文件的旧式 `EF`（基于现有数据库）过渡到无需 `.edmx` 文件的代码优先方法，同时仍然支持原有的 `.edmx` 实现。

在 `EF6`（`EFCore` 之前的 `EF` 版本）和 `EFCore` 中，`DbContext` 对象都是代码优先实现的关键组件。`DBContext` 包含了与数据库交互所需的所有关键方法。通过使用 `DBContext` 的 `EF`，许多底层模式都默认实现了，无需开发人员手动干预。

本书的剩余部分将聚焦于使用 `DBContext`。此外，我们将专注于 `EFCore6` 来研究 `DBContext`，不会围绕 `DBContext` 实现任何遗留代码。不过，在此过程中，我们仍然会适时讨论 `EF6` 中的不同之处，以防你在遗留代码中使用 `EF6`，或者需要从其他旧版本升级到 `EFCore6`，并且需要了解两种实现之间的差异。

### 什么是 DBContext？

要开始了解 `DBContext`，我们先看看微软文档中对 `DbContext` 类的官方定义。来自 [`https://docs.microsoft.com/en-us/dotnet/api/microsoft.entityframeworkcore.dbcontext?view=efcore-6.0`](https://docs.microsoft.com/en-us/dotnet/api/microsoft.entityframeworkcore.dbcontext%253Fview%253Defcore-6.0) 的官方文档对 `DbContext` 类有如下说明：

> *`DbContext` 实例代表与数据库的一次会话，可用于查询和保存实体实例。`DbContext` 是工作单元模式和存储库模式的组合。*

因此，使用 `DbContext` 时，我们就能围绕数据库开发中的两个重要模式进行编排：**工作单元（UoW）** 模式和**存储库**设计模式。这意味着，借助 `DBContext`，在使用 `DBContext` 工作时不必显式管理简单事务，因为这些事务将由实现 *UoW* 模式的上下文自动处理。

另一种理解方式是：当你使用 `DBContext` 中的代码和对象时，所有被标记为要修改的内容都在同一个隐式事务中进行管理。因此，所有操作都处于挂起状态，直到显式调用 `SaveChanges` 才会实际应用。如果在最后调用 `SaveChanges` 的过程中出现问题，整个修改集都会被回滚——这对开发人员来说既是福音也是祸根。

为了更充分地准备并更好地理解这一切是如何运作的，我们将在本书后面更详细地探讨 *UoW* 和 *存储库* 模式。届时，我们还会讨论显式事务的使用，以及开发人员在什么情况下适合使用显式事务。在此之前，我们只需利用内置的 *UoW* 和 *存储库* 模式即可。

虽然我们在许多应用程序中对 `DBContext` 的交互大多仅限于添加 `DBSets` 和少量其他代码修改，但花时间深入了解 `DBContext` 的工作原理也是值得的。同时，了解 `DBContext` 是如何构建的，并通过 `DBContext` 认识一些可用的选项，也是一个好主意。我们可以通过深入研究 `DBContext` 的内部机制来更详细地探讨这一点，接下来我们就这么做。

### 构造一个新的 DBContext

在 *EF Core 6* 中，`DBContext` 只有两个构造函数。我们在前一章的练习中已经见过这两个构造函数的使用。如果你还没有完成前一章的练习，现在可以去做一下。或者，你也可以直接查看活动 3-2 的最终文件。

在大多数情况下，创建 `DBContext` 时会使用复杂的构造函数，它接收一个 `DbContextOptions` 对象；但在某些特定场景下，会使用无参数的默认构造函数。默认构造函数主要用于运行迁移或为上下文生成控制器（scaffolding）。

`DBContext` 类允许我们通过 `DBContextOptions` 类注入一些选项，以便在与 EF 进行正常数据库交互时使用。使用 `DBContextOptions` 类时，我们通常会使用 `DBContextOptionsBuilder` 对象，因为 `DBContextOptions` 类通常是组合或注入的，而不是直接创建的。如前所述，如果你完成了第 [3] 章的练习，应该已经见过这个过程。

`DBContextOptionsBuilder` 为我们提供了几个关键操作。在上一章中，我们设置了要使用的数据库类型，并通过 `DBContextOptionsBuilder` 和 `DBContextOptions` 注入了 `DBContext` 的连接字符串，如下所示：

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

最重要的是，在这个实现中，我们没有使用启动类或启动方法在运行时通过依赖注入来提供 `DBContextOptions`。因此，没有 `DBContextOptions` 被注入到 `DBContext` 中。为了解决这个问题，我们像上面那样重写了 `OnConfiguring` 方法来配置选项。由于重写了 `OnConfiguring` 方法并按示例构建了选项生成器，我们还可以在需要实现任何其他自定义功能（例如添加拦截器或启用日志记录）时，进一步配置 `DBOptionsBuilder`。

我们还应该注意到，通过这次检查可以知道，任何创建 `DBContext` 的操作都会使用 `OnConfiguring` 方法，因此即使系统使用了依赖注入，我们仍然可以继续修改 `DBContext` 的选项。

除了重写 `OnConfiguring` 方法外，另一种替代方案是内联构建选项并将它们直接注入 `DBContextOptions` 的构造函数，如下面的代码块所示（这可以通过新建一个 `ASP.Net MVC` 项目轻松生成）：

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddDbContext(options =>
        options.UseSqlServer(
            Configuration.GetConnectionString("DefaultConnection")));
    services.AddDatabaseDeveloperPageExceptionFilter();
    services.AddDefaultIdentity(options => options.SignIn.RequireConfirmedAccount = true)
        .AddEntityFrameworkStores();
    services.AddControllersWithViews();
}
```

这里需要重点注意的是，在 `ASP.Net MVC` 项目中，项目模板将 `DBContextOptions` 配置为使用 `SQL Server`，并通过名称引用配置条目来获取连接字符串。

在上述两种情况下，我们都将数据库设置为使用 `SQL Server`。如果你的组织或项目无法使用 `SQL Server`，还有许多其他数据库选项可供选择。

## 使用 DBContext 时可用的关键属性和方法

在接下来的几个小节中，我们将介绍在构建和使用 `DBContext` 时可以用到的一些属性和方法。这份参考列表并非所有可用属性和方法的详尽清单，但应该涵盖了我们可能用到的许多常见属性和方法。

作为参考，`EF Core 6` 中每个可用对象的完整详细规格说明可以在微软文档中找到，网址为：[`https://docs.microsoft.com/en-us/dotnet/api/microsoft.entityframeworkcore?view=efcore-6.0`](https://docs.microsoft.com/en-us/dotnet/api/microsoft.entityframeworkcore%253Fview%253Defcore-6.0)

### DbContextOptionsBuilder 对象上的重要属性

在正常操作中用于组合 `DBContext` 的每个对象都包含几个值得注意的属性。在撰写本文时，`DbContextOptionsBuilder` 类有两个属性：`IsConfigured` 和 `Options`，如表 4-1 所示。

**表 4-1** `DbContextOptionsBuilder` 类的属性

| 属性 | 用途 |
| --- | --- |
| `IsConfigured` | 获取一个值，该值指示是否已配置任何选项。 |
| `Options` | 通过直接访问 `DBContextOptions` 对象来获取正在配置的选项。 |

我们在上一章中已经看到这些属性的实际应用，不过当时通过 `Options` 获取连接字符串的调用是在 `DBContext` 内部隐式完成的，而我们则直接编码使用了 `IsConfigured` 属性来确保选项已配置。

### `DBContextOptions` 对象上的重要属性

虽然我们不会直接创建 `DBContextOptions` 对象，但仍可能希望针对其中的几个属性编写代码。`DBContextOptions` 类提供了三个可用属性：`ContextType`、`Extensions` 和 `IsFrozen`，如表 4-2 所述。

**表 4-2** `DbContextOptions` 类的属性

| 属性 | 用途 |
| --- | --- |
| `ContextType` | 获取上下文的类型；如果未定义类型，则返回 `DBContext`。 |
| `Extensions` | 获取已配置的扩展列表，例如所使用的数据库类型。 |
| `IsFrozen` | 用于判断 `DBContext` 是否允许进一步配置。若为 true，则系统无法在 `OnConfiguring` 方法中进一步重写上下文选项。 |

大多数情况下我们并不需要直接使用这些属性，但了解它们的存在是有益的——万一我们需要提供比默认实现更明确的实现时，就可以派上用场。我能想到一个用例：锁定选项以防止进一步配置，这可以成为一个不错的安全特性，例如防止日志记录甚至阻止注入新的数据库连接字符串。

### `DBContext` 对象上的重要属性

`DbContext` 本身也提供了四个可供我们使用的属性。与其他对象一样，如果不需要，我们不必对这些属性做任何操作，但在某些场景下操作这些属性可能是有意义的。`DBContext` 的四个属性分别是 `ChangeTracker`、`ContextId`、`Database` 和 `Model`，如表 4-3 所示。

**表 4-3** `DbContext` 类的属性

| 属性 | 用途 |
| --- | --- |
| `ChangeTracker` | 允许我们直接获取上下文中实体交互的信息。可用于判断是否启用了延迟加载、上下文实体是否有更改，并用于接受更改和级联删除等主要操作。 |
| `ContextId` | 每个上下文都有唯一的 ID。当存在多个上下文或多个上下文实例时，这有助于记录执行操作时使用的是哪个上下文。 |
| `Database` | 该属性实现了对数据库的外观模式，主要用于确定和处理关键数据库操作，如连接、命令和事务。 |
| `Model` | 获取数据库中映射的基础实体和关系的元数据。 |

虽然并非总是需要操作这些属性，但有时你可能希望直接访问底层数据库来执行操作。满足这种直接访问数据库需求的一个特别常见的用法是执行一个运行存储过程的命令，本书后面会对此进行更详细的介绍。

除了这些对象各自的属性之外，还有一些方法将用于本书剩余的工作。我们先从 `DBContext` 开始，它包含我们将使用的大部分方法。

### `DBContext` 上的可用方法

在使用 `DBContext` 时，我们首先会注意到大多数方法同时提供了传统的同步方法和异步实现。使用异步方法的主要原因是尽量避免在调用数据库时阻塞主线程。通常，为了获得更好的用户体验，你应尽可能这样做。话虽如此，需要注意 `DBContext` **不是**线程安全的对象，因此如果你正在构建多线程应用程序，可能会遇到并发问题和其他棘手的情况。

表 4-4 所示的方法并非 `DBContext` 中可用方法的完整列表，但它们是你在实际开发以及学习本书过程中会接触到的一些比较关键的方法。要获取完整列表，你随时可以查阅 Microsoft 的完整文档。表 4-4 展示了一些我们将使用的比较常见的方法，以便让你大致了解 `DBContext` 的功能。

**表 4-4** `DbContext` 类的方法

| 方法 | 用途 |
| --- | --- |
| `Add` / `AddAsync` | 允许将实体插入数据库，并开始跟踪该实体。添加的对象将被跟踪，并在调用 `SaveChanges` 方法时真正添加。请注意，有多种添加方式，其中包括 `AddRange` 方法，允许一次添加多个实体。 |
| `Find` / `FindAsync` | 通过实体的主键值（通常是 Id）查找特定实体。 |
| `OnConfiguring` | 允许我们重写数据库的选项及其他信息。 |
| `OnModelCreating` | 允许我们使用 `FluentAPI`，通过配置模型、其属性和任何关系来进一步定义实体及其关系。 |
| `Remove` | 从数据库中删除实体。该方法也提供 `RemoveRange` 能力。 |
| `SaveChanges` / `SaveChangesAsync` | 在单个事务中应用所有被跟踪的更改。 |
| `Update` | 用于更新被跟踪的实体。还可以使用 `UpdateRange` 更新一系列被跟踪的实体。 |

我们可以看到，`DBContext` 本身拥有对数据库实体执行 *CRUD* 操作所需的所有方法，以及用于保存更改以应用所有被跟踪更改的关键方法。尽管存在这些方法，但在后续示例中我们会看到，实际上我们将利用特定 `DBSet<TEntity>` 对象上的方法和扩展来执行大多数 *CRUD* 操作。随着你积累经验并完成本书中的各项活动，这一点将变得更加清晰。

### `DBSet<TEntity>` 对象上的方法和扩展

`DBSet<TEntity>` 对象有几个关键的方法和扩展，我们将在代码中利用它们，特别是用于`CRUD`操作。表 4-5 展示了在使用`DBSet<TEntity>`对象时将依赖的一些较为重要的方法和扩展。

表 4-5 `DBSet<TEntity>` 对象的方法和扩展

| 名称 | 方法或扩展 | 用途 |
| --- | --- | --- |
| `Add/AddAsync` | 方法 | 将实体添加到上下文中以进行插入，开始跟踪该实体，并在调用`SaveChanges`时添加该实体。同时还提供了`AddRange`选项，用于一次性处理多个实体。 |
| `AsNoTracking` | 方法 | 获取一个不被跟踪的实体，这样任何修改都不会导致并发问题。调用`SaveChanges`将不会持久化实体状态上的任何更改或修改。 |
| `Find/FindAsync` | 方法 | 通过主键（通常是 Id）定位实体，并将其附加到当前上下文。如果未找到匹配项，则返回 null。 |
| `Include` | 方法 | 用于获取相关实体。使用`Include`和`ThenInclude`对于确保完整的数据对象附加到上下文至关重要。 |
| `Remove` | 方法 | 在上下文中将实体标记为已删除。只有在调用`SaveChanges`时才会持久化更改。同时还提供了`RemoveRange`选项，用于一次性处理多个实体。 |
| `SqlQuery` | 方法 | 允许执行原始`SQL`查询。 |
| `Update` | 方法 | 将被跟踪实体的状态设置为已修改；更改在调用`SaveChanges`时持久化。同时还提供了`UpdateRange`选项，用于一次性处理多个实体。 |
| `FirstOrDefaultAsync` | 扩展 | 返回与提供条件匹配的第一个元素，如果没有匹配项则返回 null。 |
| `SingleOrDefaultAsync` | 扩展 | 返回与指定条件唯一可能匹配的元素。如果存在多个匹配项，则引发异常。如果没有匹配项，则返回 null。 |

虽然我们使用的大部分方法将来自`DBSet<T>`或`DBContext`对象，但少数情况下可能也会利用`DBContextOptions`和/或`DBContextOptionsBuilder`中的方法。对于`DBContextOptions`，最有可能被利用的方法是`Freeze`，它可以防止在`OnConfiguring`方法中进一步配置构建器选项。

## 使用模型

假设你已经完成了本书前面章节的学习，那么你已经创建了一个名为`Item`的类。然后，你通过在`InventoryDbContext`中添加一个`DbSet<Item>`属性，并创建和应用代码优先迁移，从而能够将`Item`类用作模型来定义数据库中表的结构（更多信息请参阅`EFCore_Activity03-2_FinalFiles`）。然而，在那个活动中，我们只触及了在代码优先方法中使用模型的表面。

### 代码优先模型的两个直接好处

将数据库对象编写为代码的真正强大之处在于两个方面。第一个好处是，我们拥有一个可以直接在整个系统的代码中使用的即时对象。

第二个好处是，我们可以用一种每个开发者都能理解的通用语言来定义数据库的每个关键部分，同时还能将这些代码保存在源代码控制仓库中。

### 构建数据库实体模型

仔细观察，模型无非是开发者编写的另一个`C# .Net`类。这意味着我们可以使用任何面向对象系统所期望的相同工具和技术来实现模型。

例如，我们可以定义属性，这些属性随后会成为数据库中的字段。我们还可以对模型设置约束，以及跟踪关系。由于所有内容都在代码中定义，因此正确构建模型至关重要。当许多模型共享基本属性（例如用于审计的字段、将实体设置为活动状态，或者使用类似`IsDeleted`字段对实体进行软删除）时，面向对象方法的强大之处就更加明显了。

### 关于模型的最后思考

在本书的此前的部分，我们对模型的操作并不多。别担心，随着我们继续阅读本书的其余部分，我们将更深入地使用模型，包括了解如何利用继承来增强本章活动中的数据库解决方案。我们还将花时间介绍在数据库中添加约束和构建关系所需的内容。我们将在下一章更详细地讨论这一点。

目前，我们只需要意识到，我们可以在代码优先实现中直接对表进行建模。这可以通过以下步骤完成：

1.  创建模型为一个`C# .Net`类，以生成一个表。

2.  为模型添加具有数据类型和名称的公共属性作为字段。

3.  将实体添加到`DBContext`中（如果尚未存在），作为`DBSet<TEntity>`，其中`TEntity`是你的模型类型。如果模型中已在`DBContext`中，则跳过此步，继续执行第 4 步。

4.  使用`add-migration`命令生成一个新的代码优先迁移，以应用建模的更改。

5.  使用`update-database`命令更新数据库。

通常，这五个步骤也直接对应你在任何先前版本的 EF（包括`EFCore3`、`EFCore5`甚至`EF6`）中会采取的操作。

## 活动 4-1：修改`Item`模型

在此活动中，你将修改上一章中创建的`Item`类，添加几个额外的属性。然后，你将添加一个新的数据库迁移并更新数据库，以便将新字段添加到数据库表中。

在完成对`Item`类关键字段的操作后，你将构建一个审计层次结构来完成该活动。该审计层次结构将利用继承，并允许你使用基本的公共属性轻松配置所有实体，这些属性对于审计和跟踪数据更改（例如谁创建了记录或谁是最后修改记录的人）非常有用。

### 日常工作中的实践应用

展望未来，当你构建系统时，在大部分日常工作中都会使用类似的工作流程。此活动是一个练习，让你有机会再次练习构建模型属性并使用它们生成数据库迁移，然后执行更新。

虽然你在本活动中要做的所有事情都可以通过一次迁移在一组操作中完成，但如果你想要更多练习，可以花时间一次仅添加一个属性，每次都创建一个新的迁移，然后每次都更新数据库。无论你采用哪种方法解决此问题，本活动都将为你提供更多在生成迁移和更新数据库方面的练习，就像你在日常开发工作中所做的那样。

### 入门文件

从现在开始，除了少数几个活动外，本书的其余部分你将使用同一个项目。在阅读每一章时，可以随意使用你已创建的项目。但是，如果你想从头开始，每一章的每个活动都会提供一组标记为入门文件的文件。这些文件将处于正确的状态，供你在整个活动中使用。此外，还将提供带有活动解决方案的最终文件。你可以使用最终文件来对比你的工作，或者查看完整的最终解决方案。

请参阅附录 A，了解如何使用每个活动的入门文件的更多信息。

### 任务 1：创建基础项目

开始此活动的最简单方法是使用位于名为 `EFCore_Activity04-1_StarterFiles.zip` 的压缩包中的入门文件。或者，如果您已经完成了第 3 章的所有活动，也可以继续使用您在活动 3-2 中使用的解决方案。

使用入门文件时，请确保在 `appsettings.json` 文件中设置或验证连接字符串以映射到您的数据库，然后运行初始的 `update-database` 命令，以便在项目开始时使数据库保持最新。同时，请注意迁移冲突的可能性，因为我的迁移运行的时间戳可能与您的不同。有关使用入门文件的更多信息，请参阅附录 A。

#### 步骤 1：确保代码已为活动设置好

如前所述，您需要做的第一件事是确保您的项目结构如下所示（项目名称，尤其是活动项目的名称可能不同）。只要功能相似，名称并不那么重要。请查看图 4-1 以了解入门项目结构。

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig1_HTML.jpg](img/491632_2_En_4_Fig1_HTML.jpg)

**图 4-1**

入门项目包含一个简单的活动项目、`DbLibrary` 项目和解决方案中的 `InventoryModels` 项目。

接下来，运行 `update-database` 命令以确保数据库是最新的，并且应用了所有挂起的迁移（不要忘记在 PMC 的默认项目下拉列表中选择 `EFCore_DBLibrary` 项目）。此外，这还能确保您的连接字符串设置正确。预期输出如图 4-2 所示。

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig2_HTML.jpg](img/491632_2_En_4_Fig2_HTML.jpg)

**图 4-2**

运行 `update-database` 命令可确保数据库是最新的。

在 `update-database` 命令之后，运行以下命令：

```
add-migration test_blank_migration
```

此命令完成后，您应该会看到一个空的迁移。如果出现任何更改，请判断它们是否必要（例如，如果从未添加过 `Item` 表，则应该保留此迁移并应用它）。假设没有挂起的更改，只需运行 `remove-migration` 命令即可删除生成的空迁移。为了清晰起见，请查看图 4-3。

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig3_HTML.jpg](img/491632_2_En_4_Fig3_HTML.jpg)

**图 4-3**

运行 `remove-migration` 命令并生成一个空迁移。然后运行 `remove-migration` 命令清理不必要的迁移。

最后，运行程序以确保输出与原始五项预期的结果一致，如图 4-4 所示。

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig4_HTML.jpg](img/491632_2_En_4_Fig4_HTML.jpg)

**图 4-4**

显示了活动开始时的预期输出。

一旦您确信代码处于正确状态，就可以开始活动了。

这是我们唯一一次看到这些步骤实际运行以确保起始状态，但在将来开始任何活动之前，您都应该采用这种方法。

最后提醒一下，如果您还没有为代码建立 GIT 仓库，现在正是绝佳时机。

### 步骤 2：将 Configuration Builder Singleton 类移动到新项目

作为一个纯粹的表面整理工作，您要做的第一件事就是将 `ConfigurationBuilderSingleton.cs` 文件移动到一个新项目中。这有两个目的：一是将其移开以使主项目更整洁，二是使该项目在将来更容易重用。

右键单击解决方案，选择 `添加` ➤ `新建项目`，然后选择新的 `类库` 项目。将项目命名为 `InventoryHelpers`，并将其保存在与此活动解决方案文件相同的位置。打开项目属性，确保新项目配置为 .NET 6。为清晰起见，请查看图 4-5，该图显示了新添加的项目，其属性已打开并配置为 .NET 6。

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig5_HTML.jpg](img/491632_2_En_4_Fig5_HTML.jpg)

**图 4-5**

创建一个新的帮助程序项目，使单例能够在将来项目中轻松重用。今后还可以向该项目添加其他帮助程序方法。

接下来，从新的 `InventoryHelpers` 项目中删除 `Class1.cs` 类。

删除 `Class1.cs` 后，单击活动项目中的 `ConfigurationBuilderSingleton.cs` 类，将其拖到新的 `InventoryHelpers` 项目中，这会将代码复制到新项目中。打开 `InventoryHelpers` 项目中的新 `ConfigurationBuilderSingleton.cs` 类文件，并将命名空间更改为 `InventoryHelpers`。请查看图 4-6 以了解到目前为止所做更改的预期状态。

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig6_HTML.jpg](img/491632_2_En_4_Fig6_HTML.jpg)

**图 4-6**

当前的更改已将 `ConfigurationBuilderSingleton.cs` 的副本放入新项目中，并且命名空间已更改为与新项目名称匹配。

您会注意到出现了一些红色波浪线。您需要一些 NuGet 包。获取它们的最简单方法是从拥有它们的其他项目中复制过来。为了节省您的时间，只需双击新的 `InventoryHelpers` 项目，在 VS IDE 中打开 `.csproj` 文件。在项目打开后，将以下 xml 添加到 `.csproj` 文件的 `PropertyGroup` 下方和项目结束标记之前：

保存文件，这将自动导入缺失的 NuGet 包（见图 4-7）。

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig7_HTML.jpg](img/491632_2_En_4_Fig7_HTML.jpg)

**图 4-7**

通过在 `.csproj` 的 `ItemGroup` 部分添加引用，可以轻松导入缺失的 NuGet 包。

保存并导入项目文件后，生成解决方案以查看是否还有任何错误。此时，应该没有错误。您也可以打开解决方案的 NuGet 包管理器，并将所有包更新到最新版本（如果有更新）。

接下来，在活动项目中添加项目引用，以包含新的 `InventoryHelpers` 项目，方法是使用 `添加` ➤ `项目引用`，然后勾选 `InventoryHelpers` 项目。

引用新的帮助程序项目后，从活动项目中删除原始的 `ConfigurationBuilderSingleton.cs` 文件，然后将所有引用设置为新项目的 `ConfigurationBuilderSingleton`，如图 4-8 所示。

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig8_HTML.jpg](img/491632_2_En_4_Fig8_HTML.jpg)

**图 4-8**

`ConfigurationBuilderSingleton` 类现在已成功移动到帮助程序项目，并且引用已更新，从而清理了活动项目并使此代码可在将来项目中重用。

生成并运行项目，以确保一切仍按预期工作。当您满意移动成功且代码正常工作时，如果您正在跟踪更改，请提交更改，然后进入下一步。

## 任务 2：向 Item 类添加属性，然后使用迁移用匹配这些属性的字段更新数据库

在处理数据的过程中，你常常需要修改数据库中的对象。在本活动的下一部分，你将向 Items 类添加几个新属性，然后使用迁移在 Items 表中创建匹配的字段。

### 步骤 1：向 Item 类添加属性

在本示例中，你首先将添加一个用于追踪`Quantity`的`integer`，用于`Description`和`Notes`的字符串，以及一个用于追踪商品是否打折的`boolean`属性。此外，你还将使用*可为空对象*来可选地追踪两个`DateTime`字段和两个`decimal`字段。这些字段将命名为`PurchasedDate`、`SoldDate`、`PurchasePrice`和`CurrentOrFinalPrice`。

在构建过程中，你会将带有不可为空的字段的属性放在类的顶部，可为空的属性放在底部。这种结构并非强制要求——你可以按任意顺序排列属性。例如，如果你愿意，可以强制按字母顺序列出属性。无论你在类的代码中如何排列属性，最终你会发现生成的迁移并不关心属性的顺序，它们会首先按字母顺序生成，然后每个后续更改都会按照原始字段的顺序进行，每个生成的迁移也按字母顺序排列。

在修改代码之前，最后再提一点。如果你有数据库开发经验，你可能已经在考虑使用诸如`CreatedDate`、`CreatedBy`、`ModifiedDate`、`ModifiedBy`、`IsActive`、`IsDeleted`等属性以及其他任何你可能觉得有用的审计信息来审计行记录。你将在本活动结束前接触到这部分内容，所以请耐心等待，在得到提示之前不要添加这些字段。

首先，从`InventoryModels`类中打开`Item.cs`文件，然后通过添加一个名为`Quantity`的属性来开始任务，该属性为`integer`类型用于表示数量：

```
public int Quantity { get; set; }
```

接着，为`Notes`和`Description`添加`string`字段：

```
public string Description { get; set; }
public string Notes { get; set; }
```

继续添加一个`boolean`属性，用于追踪商品是否已上架销售：

```
public bool IsOnSale { get; set; }
```

接下来，添加`DateTime`字段，属性名为`PurchasedDate`和`SoldDate`，并使用“`?`”确保这两个字段可为空，以防商品尚未售出，或者我们只是不记得或不想记录商品的购买日期：

```
public DateTime? PurchasedDate { get; set; }
public DateTime? SoldDate { get; set; }
```

通过添加用于购买价格和当前或最终价值的可为空`decimal`字段，完成对`Item`对象的初步重构：

```
public decimal? PurchasePrice { get; set; }
public decimal? CurrentOrFinalPrice { get; set; }
```

此时最终的`Item`类应类似于图 4-9 所示。

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig9_HTML.jpg](img/491632_2_En_4_Fig9_HTML.jpg)

图 4-9

当前的 Item.cs 类已按要求添加了新属性

### 步骤 2：添加新的迁移，将这些属性作为字段传入数据库的 Items 表中

修改了`Item`模型后，接下来你需要添加一个新的迁移，使这些更改传播到数据库中。

首先确保保存所有更改，然后运行生成以确保没有错误。通常，你会按下组合键`Ctrl+S`然后`Ctrl+Shift+B`来保存并生成。话虽如此，生成解决方案应该会自动保存更改，因此保存步骤可能是多余的。

需要明确的是，也并非必须生成项目。在应用`add-migration`命令之前，项目会被生成。但通过先生成项目，我们可以确保在尝试创建迁移之前清除任何错误。如果我们直接运行`add-migration`命令而项目无法生成，我们会收到错误通知，并且迁移将不会被生成。

## 生成项目，然后运行命令

```
add-migration updated_items_table
```

图 4-10 显示了迁移成功生成。

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig10_HTML.jpg](img/491632_2_En_4_Fig10_HTML.jpg)

图 4-10 项目按预期生成并添加了迁移

你应该花点时间查看迁移中生成的代码。你应该会看到每个新字段在`Up`方法中被添加为列，并在`Down`方法中被删除。你还可以根据生成的迁移检查字段的类型以及是否可为空。

然后你可能会注意到，生成的每个字段都是可为空的。这暂时没有问题，但可能不是整体上理想的解决方案。这里默认它们可为空的原因有两个。第一个原因是，你从未声明任何字段是必需的。第二个原因是，表中可能已经存在数据，如果是这样，添加一个必需字段还需要该字段具有默认值。如果没有默认值，向表中添加新的必需字段就需要截断数据，并且由于可能导致数据丢失，迁移将无法应用。在下一章中，你将通过涉及约束条件的后续活动进一步了解这些问题。

### 步骤 3：应用迁移并检查数据库结构

要完成此任务，请运行`update-database`命令来应用上一步生成的迁移（见图 4-11）。

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig11_HTML.jpg](img/491632_2_En_4_Fig11_HTML.jpg)

图 4-11 使用`update-database`命令应用迁移按预期工作

打开 SSMS 并检查`Items`表。新列应如预期存在（为清晰起见，见图 4-12）。

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig12_HTML.jpg](img/491632_2_En_4_Fig12_HTML.jpg)

图 4-12 应用迁移后`Items`表已更新

在图[4-12]中，检查数据库表时，你可以看到几个重要的点。首先，刚刚应用的字段是按字母顺序排列的，无论你在模型中如何编写它们。如果我们检查迁移，你会看到它们也是以这种方式排列的。此外，你会看到原始字段仍然在列列表的顶部。这告诉我们，字段通常按字母顺序创建，但它们的位置会随着迁移保持顺序。如果在新的迁移中添加更多字段，同样的情况也会发生，它们会按字母顺序生成，并紧随`SoldDate`列之后。

### 任务 3：通过继承为实体添加审计功能

如前所述，有经验的数据库程序员可能意识到，为了审计数据变更，通常有几项信息非常值得追踪。但需要说明的是，在较新版本的 *SQL Server* 中，可以使用时间戳和查询来检查数据，从而查看数据库在特定时间点的状态。即便如此，追踪谁创建了记录、谁修改或删除了记录以及这些操作发生的时间，通常仍是一个好习惯。此外，跟踪条目是否处于活动状态或使用软删除往往也是一种有利的方法，有助于从用户产生的问题中恢复，并且可以在不丢失大量数据历史的情况下过滤条目。

为了以 *SOLID* 开发方法为系统实现审计功能，你将创建几个小接口，然后在审计基类中实现它们。接着，你将让`Item`类继承该审计基类，创建相应的迁移，并更新数据库。

根据你想要构建的解决方案的健壮程度，你可以选择为共享对象创建一个新项目，以便将接口与实现分开。为了使本示例更加紧凑，我们直接将接口放在`Models`项目的`Interfaces`文件夹中。

#### 步骤 1：在 `Models` 项目中创建接口

首先，在`Models`项目中创建一个新文件夹，命名为`Interfaces`。文件夹创建后，右键单击并依次选择`添加` ➤ `新建项`，然后选择`代码` ➤ `接口`，将文件命名为`IIdentityModel.cs`。在该文件中，确保代码定义了一个新接口，并包含以下代码：

```
public interface IIdentityModel
{
    public int Id { get; set; }
}
```

为清晰起见，新文件中的接口代码如图 [4-13] 所示。

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig13_HTML.jpg](img/491632_2_En_4_Fig13_HTML.jpg)

图 4-13 创建了新的`Interfaces`文件夹，并在其中创建了新文件`IIdentityModel.cs`，其中包含`IIdentityModel`接口的代码

请记住，如果在操作过程中遇到困惑或奇怪的错误，你可以随时参考我提供的最终解决方案，以了解我期望你如何实现代码。

根据你如何通过`Id`追踪用户，我们需要相应地使用用户 ID 的类型。当使用内置的 *ASP.Net MVC* 用户时，用户 ID 很可能是`string`类型，用于映射到`guid`。其他系统可能使用`int`或`long`类型。由于本系统中没有用户，目前我们将使用`string`类型，原因很简单：任何数据都可以用作字符串，并且以后可以根据需要更新。如果你想使用`int`或`long`也可以，但请确保目前它们是可为空的（`int?`或`long?`），因为你尚未学习约束条件或如何处理现有表上的必填字段。

接下来，你需要在`Interfaces`文件夹中创建另一个文件`IAuditedModel.cs`，然后编写代码以创建名为`IAuditedModel`的接口，并添加用于追踪谁创建或修改了数据行的属性，代码如下：

```
public interface IAuditedModel
{
    public string CreatedByUserId { get; set; }
    public DateTime CreatedDate { get; set; }
    public string LastModifiedUserId { get; set; }
    public DateTime? LastModifiedDate { get; set; }
}
```

当实体模型包含此接口时，你目前只需要创建日期。这样系统进程可以在不追踪用户的情况下执行插入操作，并且由于初始插入是创建操作而非修改操作，因此默认修改不会被设置。因此，在此代码中，除`CreatedDate`之外的所有字段都设置为可为空。

如前所述，使用某种软删除或可激活属性通常是有益的，以便在保留数据历史和数据可用性的同时判断记录是否应包含在数据中。

为了完成这个公共属性的初始层次结构，请在`Interfaces`文件夹中添加第三个接口文件`IActivatableModel.cs`，然后在该文件中添加以下接口代码：

```
public interface IActivatableModel
{
    public bool IsActive { get; set; }
}
```

现在所有接口都已就位，你可以创建多个基类来实现各种实体。由于 C# .Net 不支持多重继承，你将只创建一个基类来统领一切：`FullAuditModel.cs`。

在`InventoryModels`项目的顶层，创建一个新的类文件`FullAuditModel.cs`，然后将类设为`abstract`，并实现所有三个新接口。另外请记住，你永远不希望将此基类作为`DBSet`添加到`DBContext`中。将基类保持为抽象类也应该可以避免将来在此问题上产生混淆。

```
public abstract class FullAuditModel : IIdentityModel, IAuditedModel, IActivatableModel
{
    public int Id { get; set; }
    public string CreatedByUserId { get; set; }
    public DateTime CreatedDate { get; set; }
    public string LastModifiedUserId { get; set; }
    public DateTime? LastModifiedDate { get; set; }
    public bool IsActive { get; set; }
}
```

一旦你在这个抽象类上实现了接口，还需要添加对接口的`using`语句。为清晰起见，图 [4-14] 展示了基类及其在项目层次结构中的预期位置。

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig14_HTML.jpg](img/491632_2_En_4_Fig14_HTML.jpg)

图 4-14

`FullAuditModel` 类位于 `InventoryModels` 项目的顶层，并实现了所有审计接口。该基类允许实体轻松配置公共审计属性。

#### 步骤 2：在 `Item` 类上继承 `FullAuditModel` 以添加审计属性

为了完成审计层次结构的工作，你需要在 `Item` 类上继承 `FullAuditModel`。打开 `Item` 类并将其修改为使用以下代码——继承抽象基类 `FullAuditModel`，并移除 `Id` 属性，因为它将通过继承被包含：

```csharp
public class Item : FullAuditModel
{
    public string Name { get; set; }
    public int Quantity { get; set; }
    public string Description { get; set; }
    public string Notes { get; set; }
    public bool IsOnSale { get; set; }
    public DateTime? PurchasedDate { get; set; }
    public DateTime? SoldDate { get; set; }
    public decimal? PurchasePrice { get; set; }
    public decimal? CurrentOrFinalPrice { get; set; }
}
```

#### 步骤 3：添加新迁移并更新数据库

现在层次结构已就位，`Item` 类已被设置为继承适当的审计字段。运行以下代码以添加新迁移：

```
add-migration Auditing_hierachy_created
```

迁移生成后，检查以确保 `Items` 表生成了审计字段，然后运行 `update-database` 命令以应用更改（参见图 [4-15]）。

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig15_HTML.jpg](img/491632_2_En_4_Fig15_HTML.jpg)

图 4-15

审计层次结构完成，迁移已生成并应用，使用适当的字段修改了 `Items` 表。

#### 步骤 4：检查数据库

再次返回 SSMS，查看 `Items` 表。新的审计字段应如预期出现，如图 4-16 所示。

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig16_HTML.jpg](img/491632_2_En_4_Fig16_HTML.jpg)

图 4-16

通过迁移，审计字段已成功添加到数据库的 `Items` 表中。

至此，我们已经完成了本活动，并准备好进入下一个活动。如果你正在使用源代码管理跟踪代码，现在正是提交更改的好时机，可作为绝佳的还原点。

另请注意，如果你尝试从控制台运行代码并需要添加新项，在当前状态下它并不会真正生效，因为你尚未处理额外必需的字段（即 `CreatedDate`）。你将在下一个活动中更详细地研究这一点。

## 活动 4-1 总结

在本活动中，你学习了如何操作数据库以对现有表进行更改。首先修改 `Item` 类，向数据库表中添加属性。完成初始更改后，接下来学习了如何创建继承层次结构，以便将来轻松地为所有实体创建用于审计的通用列。

在此示例中，你只创建了一个基类对象；但也可以只创建部分审计字段，比如通过添加额外的抽象类，或者仅直接实现部分接口。最终，如何对待每个实体以及向每个表添加哪些字段，将由你作为开发者自行决定。

本活动的一些关键要点包括：

*   你可以一次创建包含多项更改的迁移，也可以进行小的修改，并为每次小的修改单独创建一个迁移。

*   在构建数据库模型时，使用 `SOLID` 代码模式是可行且可取的。

*   数据库的实现方式由你决定，因此你必须围绕架构做出最佳决策。

*   在任何公共属性上添加 `?` 运算符，将使通常不可为空的类型在数据库中变为可为空（例如 `int?` 或 `DateTime?`）。

*   字符串和其他可为空的类型在数据库中默认可为空。

*   对于采用 Code-First 方法的开发者来说，使用 `add-migration` 和 `update-database` 命令将是常见操作。

*   在模型类中创建属性的顺序无关紧要。每次迁移都会按字母顺序对属性进行排序。

*   连续迁移中的额外属性会追加到原始列之后——整个表不会被重新结构化为按字母顺序排列各列。

## 活动 4-2：使用 `ChangeTracker` 注入自动审计

在上一个活动中，你学习了如何建立一个层次结构来跟踪数据库中实体的审计信息。然后应用了该层次结构并创建了相应的迁移，以便 `Items` 表在未来可以进行审计。添加这些公共字段是跟踪所有这些信息的好方法，但你还需要能够创建一种自动化审计的方式，这样就不必以重复的方式为每个实体编写相同的审计代码。

在本活动中，你将学习如何使用 `EF` 中的 `ChangeTracker`，以便在应用数据库更改时注入一些自动化的审计信息。

### 回顾你已经如何设置 `DBContext`

你在本书中已经看到了一些示例，涵盖了如何配置上下文以针对现有或新的数据库进行工作。关于你已经学到的 `EF` 和 `DBContext` 的主要要点包括：

*   `DBContext` 需要通过连接字符串连接到数据库。这可以通过 `EFCore6` 中预配置的 `DbContextOptions` 来完成。

*   `EFCore6` 提供了一种方法，允许我们检查上下文选项是否已配置。当未配置时，我们可以执行自定义代码以确保按需构建配置。

*   你可以使用新的或现有的数据库，这两种方法都支持 Code-First 开发方式。

*   所有的 `EF` 操作都内嵌了 `UoW`（工作单元）模式，这意味着事务的处理无需你做任何额外的工作。

*   在 Code-First 方法中，C# 类可以用作实体模型来定义架构，当模型通过 `DbSet<TEntity>` 添加到上下文后，可以应用迁移，让模型来指定数据库表的结构。

### 常见的底层关键对象

除了你已经了解的内容外，关于 `DBContext` 还有几点关键说明：在 `EFCore6` 以及之前的 `EF` 版本（包括 `EFCore3`、`EFCore5`，甚至 `EF6`）中，底层的 `Database` 可以被公开并用作一个对象。此外，`DBContext` 在很大程度上依赖于一个用于跟踪更改的对象，该对象可以通过 `DBContext` 的 `ChangeTracker` 属性来利用。

在本书后面介绍存储过程等数据库对象时，你将更深入地了解如何访问底层数据库。不过在本活动中，你将仅使用 `ChangeTracker`。

### `ChangeTracker` 是我们与 Entity Framework 交互的生命线

在典型的工作流中，会获取一些数据项并显示给用户。用户查看这些对象后，可能会对其中的一个或多个对象进行更新，也可能插入新对象或删除对象。

当用户执行操作时，`EF` 在后台协调这些更改，同时如果出现问题，还具备撤销更改的能力（记住，`EF` 默认应用了 `UoW` 模式，无需开发人员进行任何交互）。通常情况下，更改仅保存在内存中，直到通过 `DBContext` 的 `SaveChanges` 方法显式调用以更新数据库。

当调用 `SaveChanges` 方法时，存储在 `ChangeTracker` 中的更改将通过 `EF` 与数据库的底层连接应用到数据库中。

### 任务 1：开始

在此任务中，你将确保为本活动做好成功准备。为此，你可以继续使用完成上一个活动（活动 4-1）时生成的代码，或者直接获取初始文件：`EFCore_Activity04-2_StarterFiles`。

请记住，无论你选择哪条路径，最好确保已应用所有挂起的迁移，并且添加迁移会生成一个空的迁移。有关如何执行这些初始检查的更多信息，请参见活动 4-1 的开头部分。关于使用初始文件的更多信息，请参见附录 A。

#### 步骤 1：清理数据，然后运行程序

目前，数据库需要审计数据以及与项相关的额外字段。由于原始数据是用一个非常有限的模型（只有 `Id` 和 `Name`）创建的，现在正好可以清空这张表。

在 SSMS 中打开数据库，运行以下查询来删除数据：

```sql
TRUNCATE TABLE dbo.Items
SELECT * FROM dbo.Items
```

该查询会删除所有项，并重置自增标识，使其从 1 重新开始。如果已定义关系，则必须先删除约束才能执行 `TRUNCATE`。不过目前你应该还没有这些约束。最终，数据应为空，如 SSMS 窗口中的查询结果所示。

接下来，尝试运行程序。此时你不会看到错误，但 `CreatedDate` 是非可空字段，因此它会被插入一个非常糟糕的日期 `0001-01-01 00:00:00.0000000`（见图 4-17）。

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig17_HTML.jpg](img/491632_2_En_4_Fig17_HTML.jpg)

图 4-17

程序能够运行，但按照当前代码，新生成的 `Items` 会带有错误的数据。这属于预期行为。

另外请注意，其他默认值也被写入了，例如 `IsOnSale`、`Quantity` 和 `IsActive` 都默认为 0。这些都需要在某个时候解决（后续会处理）。

### 步骤 2：在程序开始时添加一个删除所有 Items 的方法

将来，我们可能希望数据能跨多次运行持久化。目前，这正好是一个体验 EF 删除记录有多简单的机会。

在 `Program.cs` 文件的 `Main` 方法中，调用 `EnsureItems` 之前添加一个新的方法调用：`DeleteAllItems()`。然后在 `Program` 类中添加这个新方法：

```
private static void DeleteAllItems()
{
    using (var db = new InventoryDbContext(_optionsBuilder.Options))
    {
        var items = db.Items.ToList();
        db.Items.RemoveRange(items);
        db.SaveChanges();
    }
}
```

请注意，删除项与截断表不同。截断会重置标识列；而删除只是移除数据，标识增量不会被重置。另外，只要为引用完整性配置了级联删除选项，就可以随时执行删除操作；而如前所述，如果存在关系，则不能执行 `TRUNCATE`。

添加方法后，多次运行代码，然后查询 `Items` 表，你会发现即使只有五条记录，标识计数仍然在持续递增。图 4-18 展示了一个可能的结果，并为了清晰起见同时显示了 `DeleteAllItems` 方法的视图。

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig18_HTML.jpg](img/491632_2_En_4_Fig18_HTML.jpg)

图 4-18

`DeleteAllItems` 方法在每次运行开始时执行，会删除记录，但不会重置标识计数。

至此，你就可以开始使用 `ChangeTracker`，为你的解决方案添加自动审计功能了。

## 任务 2：使用变更跟踪器在保存更改的调用中注入审计信息

在本任务中，你将利用 EF 中已实现的变更跟踪器和工作单元（`UoW`），拦截 `SaveChanges()` 调用并添加一些代码来注入审计信息。

### 步骤 1：重写 `SaveChanges()` 方法

每当要对数据库进行更改时，最后一步都是调用 `SaveChanges` 方法来应用被跟踪的更改。目前你使用的是默认操作。在这一步中，你将通过重写 `SaveChanges` 方法来改变这一点。

在 `EFCore_DbLibrary` 项目的 `InventoryDBContext` 文件中，在类的底部添加一个重写 `SaveChanges` 的方法，如下所示：

```
public override int SaveChanges()
{
    var tracker = ChangeTracker;
    foreach (var entry in tracker.Entries())
    {
        System.Diagnostics.Debug.WriteLine($"{entry.Entity} has state {entry.State}");
    }
    return base.SaveChanges();
}
```

在 `System.Diagnostics.Debug.WriteLine($"...");` 这一行上设置断点，然后运行程序以验证其按预期工作。当你观察了足够的迭代次数以理解 `ChangeTracker` 之后，可以移除断点并让程序运行完成。当调试器在断点处暂停时，请务必悬停鼠标或添加监视来查看 `entry.Entity` 和 `entry.State` 的值。图 4-19 展示了这段代码的执行情况，以及输出窗口中预期的输出值。

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig19_HTML.jpg](img/491632_2_En_4_Fig19_HTML.jpg)

图 4-19

在我们的示例中，变更跟踪器引用了每一个已被添加或删除的对象。

仔细观察 `ChangeTracker` 中实体的有效状态，你可以在代码中利用这些状态。另外，在这个例子中，你的“日志记录”相当简单，你也可以在需要时从 `entry.Entity` 中获取实体 `Id` 和其他属性（不过你需要检查类型并确保强制转换为正确的类型才能获取 `Id` 和 `Name` 等内部属性）。

查阅文档 [`https://docs.microsoft.com/en-us/dotnet/api/microsoft.entityframeworkcore.entitystate?view=efcore-6.0`](https://docs.microsoft.com/en-us/dotnet/api/microsoft.entityframeworkcore.entitystate%253Fview%253Defcore-6.0)，你可以看到可以在代码中使用的有效实体状态。有效状态包括 `Added`、`Deleted`、`Detached`、`Modified` 和 `Unchanged`。

在我们的代码中，对于 `CreatedDate`，我们会关注 `Added` 状态；对于 `LastModifiedDate`，我们会关注 `Deleted` 和 `Modified` 状态。

### 步骤 2：响应变更跟踪器中的实体状态

在此步骤中，你将编写代码，用于重写 `SaveChanges` 方法，并基于用户、日期信息以及实体的状态，为每个实体的审计跟踪注入值。

不过在构建自动日志记录之前，需要先解决一个显而易见的问题：当前系统并未跟踪用户。因此，你现在无法正确设置有效的用户 ID。如果你在带有默认标识的 `ASP.Net MVC` 中工作，你可以轻松从会话中获取已登录用户的 ID，并将其随模型传入。取决于你执行保存操作的位置，你甚至可能直接访问该会话信息。

此外，若要确保用户 ID 存在，你可能还需要阻止默认方法执行，并创建一个包含用户 ID 作为参数的 `重载`，然后相应地设置值，并从重载方法中调用 `base.SaveChanges` 方法。

在本示例中，先回到程序中设置一个默认用户 `Id`，以便直接在对 `Item` 的操作中添加它。这模拟了你在代码中可以做的事情——前提是你有某种方式获取已登录用户的用户 ID。

在 `Program.cs` 文件的 `Program` 类中，`configuration` 和 `optionsBuilder` 变量创建之后，添加以下代码：

```
private const string _systemUserId = "2fd28110-93d0-427d-9207-d55dbca680fa";
private const string _loggedInUserId = "e2eb8989-a81a-4151-8e86-eb95a7961da2";
```

接着，在 `EnsureItem` 方法中，修改创建新项的代码，使其具有一些有效值：

```
private static void EnsureItem(string name)
{
    Random r = new Random();
    using (var db = new InventoryDbContext(_optionsBuilder.Options))
    {
        //判断项是否存在：
        var existingItem = db.Items.FirstOrDefault(x => x.Name.ToLower() == name.ToLower());
        if (existingItem == null)
        {
            //不存在，则添加
            var item = new Item() { Name = name,
                CreatedByUserId = _loggedInUserId,
                IsActive = true,
                Quantity = r.Next()};
            db.Items.Add(item);
            db.SaveChanges();
        }
    }
}
```

回到 `InventoryDbContext`，在配置变量创建之后添加以下代码：

```
private const string _systemUserId = "2fd28110-93d0-427d-9207-d55dbca680fa";
```

还有一个重要操作：修改实体的 `CreatedDate` 或 `LastModifiedDate` 属性，并在未提供用户 ID 时进行设置。这有点棘手，因为你需要先进行类型检查以确保类型具有正确的字段，然后才设置值。尽管我们已设置了一个相当可靠的示例，且 `Item` 包含审计字段，但目前可能仍存在某个由其他开发者创建的、未包含审计字段的“流氓”实体。

在验证这是一个具有审计功能的实体类型后，你可以创建一个 `switch` 来处理各种实体状态，并根据当前执行的操作以及你拥有或缺少的信息，用本地引用更新你的条目。

实现以下代码来检查条目实体类型，并在准备修改条目时使用 `switch`：

```csharp
public override int SaveChanges()
{
    var tracker = ChangeTracker;
    foreach (var entry in tracker.Entries())
    {
        if (entry.Entity is FullAuditModel)
        {
            var referenceEntity = entry.Entity as FullAuditModel;
            switch (entry.State)
            {
                case EntityState.Added:
                    referenceEntity.CreatedDate = DateTime.Now;
                    if (string.IsNullOrWhiteSpace(referenceEntity.CreatedByUserId))
                    {
                        referenceEntity.CreatedByUserId = _systemUserId;
                    }
                    break;
                case EntityState.Deleted:
                case EntityState.Modified:
                    referenceEntity.LastModifiedDate = DateTime.Now;
                    if (string.IsNullOrWhiteSpace(referenceEntity.LastModifiedUserId))
                    {
                        referenceEntity.LastModifiedUserId = _systemUserId;
                    }
                    break;
                default:
                    break;
            }
        }
    }
    return base.SaveChanges();
}
```

请注意，这段代码确保用户 ID 始终会被设置，并且根据实体状态，默认会更新正确的日期。正确实现后，代码应如图 [4-20] 所示，以便清晰查看。

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig20_HTML.jpg](img/491632_2_En_4_Fig20_HTML.jpg)

**图 4-20**

`SaveChanges` 方法被重写，并在保存时向每个符合条件的实体添加审计信息，这样开发人员就不必在每个实体上直接实现该逻辑。

再次运行应用程序，然后检查表中的结果。此时，你应该有默认的五条记录，但它们现在都应该具有有效的创建日期和用户 ID。图 [4-21] 显示了使用最新版本代码重新运行后，执行以下查询所得数据的示例。

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig21_HTML.jpg](img/491632_2_En_4_Fig21_HTML.jpg)

**图 4-21**

结果按预期工作，包含有效的 `CreatedDate` 和 `CreatedByUserId`

```sql
SELECT Id, Name, Quantity, CreatedByUserId, CreatedDate, IsActive
FROM dbo.Items
```

虽然自动审计正在工作，但目前所有数据都被清除了，因此无法证实在修改或删除时使用了系统 ID。

### 任务 3：添加更新方法以验证最后修改的审计按预期工作

在下一个任务中，你将添加一个更新记录的方法，以便能够确定最后修改信息被按预期审计，模拟另一个用户使用默认系统用户 ID 和最后修改日期的情况。

#### 步骤 1：添加更新方法

在 `Program.cs` 文件的 `Program` 类中，将以下代码添加到文件末尾，用于 `Update` 方法：

```csharp
private static void UpdateItems()
{
    using (var db = new InventoryDbContext(_optionsBuilder.Options))
    {
        var items = db.Items.ToList();
        foreach (var item in items)
        {
            item.CurrentOrFinalPrice = 9.99M;
        }
        db.Items.UpdateRange(items);
        db.SaveChanges();
    }
}
```

然后在 `Main` 方法中，在调用 `EnsureItems` 之后添加对 `UpdateItems` 的调用，以调用新添加的更新方法。

这是一个人为的更新，只是用当前价格或最终价格更新所有项，但足以触发实体上的最后修改信息。

运行程序，然后检查结果。现在你应该看到更新后的项，其当前价格或最终价格已设置，并且创建和最后修改的审计字段都已设置。请注意，用于更新的用户 ID 被允许设置为系统 ID，以证明 ID 可以在流程的任何部分注入。你也可以轻松地从 `Main` 方法传入用户 ID。图 [4-22] 显示了更新后的结果（记住，项已被删除，因此创建和更新日期可能彼此仅相差几毫秒——如果你不喜欢这样，请等待约五分钟并注释掉删除调用）。使用以下查询查看数据：

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig22_HTML.jpg](img/491632_2_En_4_Fig22_HTML.jpg)

**图 4-22**

最后修改审计信息现在已被证明得到了适当的跟踪

```sql
SELECT Id, Name, CurrentOrFinalPrice, Quantity, CreatedByUserId, CreatedDate, IsActive, LastModifiedDate, LastModifiedUserId
FROM dbo.Items
```

#### 步骤 2：更新 `Insert` 方法，为 `Items` 添加一些 `Notes` 和 `Description` 信息

为了完成本活动，你需要对初始项进行一些增强，使其更健壮。

更新 `EnsureItem` 方法，使其接受 `Description` 和 `Notes` 的 `string` 参数，然后通过将 `EnsureItems` 和 `EnsureItem` 的代码更新为以下内容来传递信息：

```
static void EnsureItems()
{
    EnsureItem("Batman Begins", "You either die the hero or live long enough to see yourself become the villain", "Christian Bale, Katie Holmes");
    EnsureItem("Inception", "You mustn't be afraid to dream a little bigger, darling", "Leonardo DiCaprio, Tom Hardy, Joseph Gordon-Levitt" );
    EnsureItem("Remember the Titans", "Left Side, Strong Side", "Denzell Washington, Will Patton" );
    EnsureItem("Star Wars: The Empire Strikes Back", "He will join us or die, master", "Harrison Ford, Carrie Fisher, Mark Hamill");
    EnsureItem("Top Gun", "I feel the need, the need for speed!", "Tom Cruise, Anthony Edwards, Val Kilmer");
}

private static void EnsureItem(string name, string description, string notes)
{
    Random r = new Random();
    using (var db = new InventoryDbContext(_optionsBuilder.Options))
    {
        //确定项是否存在：
        var existingItem = db.Items.FirstOrDefault(x => x.Name.ToLower() == name.ToLower());
        if (existingItem == null)
        {
            //不存在，则添加它。
            var item = new Item() { Name = name,
                                    CreatedByUserId = _loggedInUserId,
                                    IsActive = true,
                                    Quantity = r.Next(),
                                    Description = description,
                                    Notes = notes };
            db.Items.Add(item);
            db.SaveChanges();
        }
    }
}
```

运行程序并检查输出和数据库数据，确保一切符合预期。图 4-23 展示了使用以下查询在数据库中的预期输出：

![../images/491632_2_En_4_Chapter/491632_2_En_4_Fig23_HTML.jpg](img/491632_2_En_4_Fig23_HTML.jpg)

**图 4-23**

现在数据更加健壮，审计功能也已就位并按预期工作。

```sql
SELECT Id, Name, [Description], Notes, CurrentOrFinalPrice, LastModifiedDate, LastModifiedUserId
FROM dbo.Items
```

此时，你应该继续注释掉对 `DeleteAllItems` 方法的调用，因为它不再需要了，并且确保项（items）的代码依然保持幂等性。注释掉代码后再次运行，创建的日期和修改的日期应该会有更明显的区分。

## 活动 4-2 总结

在第四章的最后一个活动中，你了解到可以利用所有数据都通过数据库上下文调用 `SaveChanges` 来保存这一特性。虽然你还没有直接学习 `UoW` 模式，但你已经在实践中看到了它的作用，并利用了它内置于 `EF` 上下文中的事实。

通过重写 `SaveChanges` 方法，你能够为每个实体注入自动化的审计功能，这些实体是通过活动 4-1 中建立的审计接口适当构造的。

综合以上内容，你现在已经了解了如何开始使用数据库，如何利用上下文和模型在数据库中生成表，以及如何通过上下文利用表的属性进行 CRUD 操作。此外，你还学习了如何重写 `SaveChanges` 方法，以便在保存到数据库之前进行最终的数据操作。

## 章节总结

在本章中，你学习了如何在创建模型以定义数据库架构时利用 `DBContext`。通过对 `Item` 类进行修改并运行若干次迁移，你亲眼目睹了其中的一些实际操作。你还学习了如何使用继承和 SOLID 原则建立对象层次结构，从而在 EF 数据库操作中构建一个健壮的自动化审计解决方案。

### 重要要点

完成本章学习后，你应该掌握以下内容：

*   添加迁移

*   通过迁移更新数据库

*   通过接口和抽象类创建实体层次结构

*   利用重写 `SaveChanges` 方法，为保存到数据库的数据注入数据更改

*   对任何代码优先数据库解决方案的基本底层组件有总体理解

### 结语

尽管你已经学到了很多，并为构建健壮的数据解决方案打下了扎实的 SOLID 基础，但到目前为止的示例还相当基础，数据可以在不太担心有效值和范围、或者值是否可以为 null、为空或是否有默认值的情况下使用。因此，就本章结束时的情况而言，当前解决方案的完整性并不高。在下一章中，你将学习如何约束数据，以便强制保证数据库的完整性。