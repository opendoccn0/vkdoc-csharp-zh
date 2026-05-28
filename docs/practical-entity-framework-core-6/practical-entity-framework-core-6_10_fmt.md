# 7. 存储过程、视图和函数

在本章中，你将研究如何利用 SQL Server 内置的可编程功能，以实现最佳性能和效率。

你已经看到，使用 Entity Framework 的代码优先方法可以轻松创建表。然而，在实际应用中，你需要开始构建更健壮的数据库解决方案。到本章结束时，你将能够理解如何使用存储过程、视图和函数等数据库对象。你还将学会如何设置代码和迁移，以创建并管理这些对象的版本。在此过程中，你还将进一步了解 `Fluent API`，以及如何利用它来更精细地定义解决方案中的实体和数据。

## 理解存储过程、视图和函数

在深入学习存储过程、视图和函数之前，你应该确保自己完全了解它们是什么以及为什么要使用它们。此外，使用这些架构对象时，你将处理的数据集不一定映射到被跟踪的数据库对象。因此，在处理数据库上下文和模型构建器时，你需要学习一些新技术。

在本章末尾的活动中，你将看到如何向数据库上下文中添加查询集，以便在使用存储过程、函数和视图时获得预期的结果。简单了解这些概念后，我们就可以简要讨论一下存储过程、函数和视图，以便你准备好将它们应用于数据库解决方案。

### 存储过程

作为开发者，我们可以轻松地用 `C#` 或 `VB.Net` 编写代码来执行重复操作，例如循环、计算或修改数据。然而，你可能也知道，使用 `T-SQL` 语法在 Microsoft SQL 中编写代码也是可行的。如果你之前不知道这一点，那么到本章结束时，你将对此非常熟悉。

#### 存储过程的优势

在服务器端编写一些代码具有多项优势，主要优势在于效率。创建存储过程时，你实际上是在编写一个功能单元代码，它可以接受参数，并在服务器上执行查询和数据操作。通过利用服务器来运行这段预置代码，服务器自身可以创建并存储执行计划，从而加速后续每次调用该代码的操作。这种方法的另一个好处是：使用存储过程可以直接返回处理后的数据，而无需先返回庞大数据集，再在内存中使用 `C#` 或 `VB.Net` 代码配合 `LINQ` 进一步处理。

#### 创建存储过程

使用语法 `CREATE OR ALTER PROCEDURE <名称>` 可以轻松创建新过程。启动过程脚本最简单的方式是：在 `SSMS` 的 `Programmability` 下右键点击 `Stored Procedures`，然后选择 `Stored Procedure`，系统会生成一个脚本。

存储过程的优秀示例和用例通常涉及操作类场景，例如获取大型结果集并在结果中执行计算。

### 函数

标量函数和表值函数非常灵活，能够帮助你轻松设置一个操作数据的例程，即使视图选择是更大查询的一部分也能生效。

#### 函数的优势

与存储过程类似，函数可以接受参数，并且可以通过服务器上存储的查询执行计划进行优化。

两种类型的函数用途明显不同。当需要返回单值结果时，可以创建标量函数。而在其他需要返回结果集的场景下，可以创建表值函数，将结果作为内存中的表返回。

#### 函数示例

一个典型的标量值函数示例是：将数组中的数据操作成一个以逗号分隔的字符串（单个字符串）。一个好的表值函数示例是：获取最近两周内添加到表中的数据项，然后进一步使用这些数据与另一张表进行联接，或者基于这些结果与结果集字段中某些指标的比较，获取一个有限的数据集。

### 视图

现实世界中另一个常见场景是：需要获取一些聚合后的数据，这通常需要联接一个或多个表。然后你需要能够对这些数据进行某种排序或过滤，例如获取前十条结果，或者获取某个字段包含特定键值的结果。

#### 视图的优势

每当需要对数据进行反规范化，以呈现一个数据片段供用户查阅或生成报表，然后对该结果进行过滤时，视图是一种非常便捷的工具。

可以把视图理解为一个预构建的查询，它按照设计获取结果，并允许对该结果进行进一步的过滤——这正好区别于接受参数并使用预准备语句操作数据的存储过程。

另一种理解方式是：视图可以视为基于预先指定的表联接而形成的、包含反规范化数据的内存中的表。

使用视图的好处在于，你已经抽象了反规范化逻辑，使得过滤操作可以简单进行，而无需重新定义联接语句。

一旦视图就位，你可以使用简单的 `SELECT ... WHERE` 查询语句对视图数据进行调用，也可以使用视图与其他表联接以获得更具体的结果。

#### 使用视图的示例

视图的一个典型用途是为报表生成数据，例如包含类别名称的所有项目。然后你可以进一步限制该视图，仅返回那些类别名称为“电影”的行。

在构建解决方案时，你很少需要仅来自单个表的数据。你可以创建一个调用，将联接后的数据返回给调用代码，再用 `LINQ` 进行进一步处理——这在大多数场景下都能很好地工作。但是，如果你有一个常见的查询，需要用于某个用户可以轻松交互的特定视图，那么考虑构建一个视图以提高系统性能。

## 设置数据库以高效运行脚本

过去，开箱即用的 `EFCore` 并没有一种非常优雅的方式来处理非表数据库结构。在旧版本的 .Net Framework 中，你可以编写文件，然后使用这些文件生成 SQL 数据库脚本。在代码优先的 Entity Framework 解决方案中，你可以添加一个迁移，然后直接将脚本放入迁移中执行。尽管这是可行的，但在迁移中随意放置脚本并不是最理想的解决方案，并且可能导致几个问题，这些问题将在下文讨论。

因此，为了在 `EFCore` 代码优先中处理非表数据库对象，我们通常需要实现一个快速解决方案。这种方法的一个注意事项是：`EFCore5` 针对其中一些对象实现了新功能，包括能够在 `Fluent API` 中调用 `ToFunction` 或 `ToView`，以将查询映射到表值函数和视图——这些功能可以在 `EFCore6` 中加以利用。

### 问题

为了更清楚地说明在迁移中直接编写存储过程脚本可能带来的问题，让我们先看一个可能的迁移，然后再看第二个迁移中对该过程的更新。

首先，以下脚本可以轻松生成一个获取带有流派和类别信息的项目的存储过程：

```
CREATE OR ALTER PROCEDURE dbo.GetItemsForListing
@minDate DATETIME = null,
@maxDate DATETIME = null
AS
BEGIN
SET NOCOUNT ON;
SELECT item.Name, item.Description, item.Notes
, item.IsActive, item.IsDeleted, g.Name as Genre, cat.Name as Category
FROM dbo.Items item
LEFT JOIN dbo.ItemGenres ig on item.Id = ig.ItemId
LEFT JOIN dbo.Genres g on ig.GenreId = g.Id
LEFT JOIN dbo.Categories cat on item.CategoryId = cat.Id
WHERE (@minDate IS NULL OR item.CreatedDate >= @minDate)
AND (@maxDate IS NULL OR item.CreatedDate <= @maxDate)
END
GO
```

这是一个直接的查询，但如果你把这个查询直接放入迁移中，它会如图 7-1 所示。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig1_HTML.jpg](img/491632_2_En_7_Fig1_HTML.jpg)

图 7-1

通过在迁移本身中直接使用内联 SQL 来创建存储过程是可行的，但这很快就会变得杂乱无章。

可以想象，将代码内联到迁移中会使对脚本进行代码审查变得有些棘手。此外，在第二次及后续迁移中这样做会导致 `Up` 和 `Down` 方法中都包含庞大的脚本。在本场景中，第一个查询将 `Items` 同时关联到 `Genres` 和 `Categories`。考虑一下，如果下一次更新要求移除与 `Genres` 和 `ItemGenres` 的关联，会发生什么情况。例如，要了解迁移在这种情况下可能变得多么冗长，请查看以下代码，该代码更新了原始查询以移除与 `Genres` 的关联：

# 数据库迁移与Fluent API

## 迁移中的脚本管理

进行代码审查的复杂性也增加了，因为可用的选择要么是比较 `Down` 方法中的代码和 `Up` 方法中的代码的变化，要么是找到该存储过程的上一次迁移，然后比较每个迁移的 `Up` 方法中硬编码的脚本。

更糟糕的是，虽然通过这些代码可以追溯历史，但你并没有一个组织良好、易于审查甚至易于查找所需版本的历史记录。例如，一旦你到了版本 6，就必须翻阅所有迁移，找到那六个迁移进行比较，才能找出你正在寻找的问题存在于代码历史中的哪个位置或是在哪个迁移中产生的。

因此，你和你的团队需要一个更好的解决方案，一个能够让你的迁移保持最小代码量，同时又能让你的同事轻松审查你的更改，并最终能够以历史方式更轻松地跟踪代码版本的解决方案。

### 解决方案

正如你之前所见，你可以在迁移中使用 `migrationBuilder` 调用 `Sql` 方法来运行脚本。与 .Net 中的其他对象一样，`migrationBuilder` 是可扩展的。为了针对硬编码脚本的迁移提出一个解决方案，你将编写一个简单的扩展，通过读取文本文件并将其转换为字符串来获取脚本。

创建扩展方法之后，你只需要将文本文件作为嵌入资源添加到项目中，就不再需要内联编写 SQL 脚本。然后，你可以在迁移中直接引用该文件。

除了从迁移文件中移除代码之外，这个解决方案还能让你和你的团队轻松地保存和跟踪所有版本的脚本化数据库对象。在完成本章的第一个活动时，你将更详细地研究这个解决方案。

## Fluent API

在本书的目前为止，你并没有花太多时间研究 Fluent API 以及如何在代码中使用它。当你处理第 4 章的模型和第 5 章的关系时，你看到了数据注解，并且使用了数据注解来构建诸如必填字段、字符串长度、键以及实体之间的各种关系。然而，你确实有机会快速了解使用 FluentAPI 来直接定义 `Players` 与 `Items` 之间多对多关系连接表的字段名和表名。

### 你能用 Fluent API 做什么

Fluent API 可以做所有数据注解能做的事情，而且还允许进行更具体的配置，这些配置你可以直接进行设置。在本章的活动里，你将利用 Fluent API 来确保你正在创建的实体不会在数据库中生成新表，也不会在每次迁移时插入自身，同时仍然可以用于查询对象。此外，如前所述，EFCore5 引入了一项新特性，用于在 Fluent API 中进行灵活的实体映射，以便进行诸如 `ToFunction` 或 `ToView` 的调用，因此你也可以在这个 EFCore6 的实现中利用灵活的实体映射。

### 如何使用 Fluent API

为了使用 Fluent API，你需要在数据库上下文中重写另一个方法。你要重写的方法叫做 `OnModelCreating`，它有一个类型为 `ModelBuilder` 的参数。如果你完成了第 5 章的活动，那么你已经做过这个了。如果没有，起始文件中已经存在相关代码，并且在本章中你也将使用到 `OnModelCreating` 方法。

Fluent API 是通过这个模型构建器来使用的，例如：

`modelBuilder.Entity().Property(x => x.Name).IsRequired()`

以及

`modelBuilder.Entity().HasOne(x => x.Category).WithMany(y => y.Items)`

即使到现在，在你一直在构建的项目中，可能已经存在对 Fluent API 的引用，而你甚至没有意识到。如果你有一个打开的项目，快速查看一下 `InventoryDatabaseCore` 项目中自动生成的文件 `InventoryDbContextModelSnapshot.cs`，可以看到更多 Fluent API 调用的实际应用。此外，查看每个迁移的子目录，每个迁移都包含一些 Fluent API 代码。图 7-2 显示了截至活动 5-3 结束和活动 7-1 开始时当前 `InventoryDbContextModelSnapshot` 的部分内容。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig2_HTML.jpg](img/491632_2_En_7_Fig2_HTML.jpg)

图 7-2

`InventoryDbContextModelSnapshot` 一直都在使用 Fluent API，这里展示了其中的一部分

对于本章的活动，你将构建对 `OnModelCreating` 的重写，以设置实体没有键，并使其行为类似于只读视图。你将在活动中看到完整的细节，但一个示例片段如下所示：

```csharp
modelBuilder.Entity(x =>
{
    x.HasNoKey();
    x.ToView("ItemsForListing");
});
```

在这里，你可以看到 `GetItemsForListingDto` 实体对象将被设置为一个没有键的对象——即没有 `Id` 字段——然后将被设置为像一个名为 `ItemsForListing` 的视图一样行为。

## 使用数据库对象

在本章的最后部分，你将再次深入三个新示例，学习如何构建脚本解决方案以及处理非表数据库对象。

虽然这些活动侧重于存储过程、视图和函数，但请记住，使用这种基于文件的脚本解决方案，你将能够运行任何数据库脚本来创建或修改任何数据库对象。例如，如果需要，你可以轻松地为索引或触发器等其他对象创建脚本，或者如果适合你的解决方案，你也可以从文件中运行脚本来修改数据。

### 进入活动前的最后思考

处理存储过程、函数和视图的能力是任何开发者工具箱中的重要组成部分，你应该花些时间确保自己擅长这类开发。

总会存在权衡——你在视图中做的任何事情，很可能都可以通过 UI 中的内存 `LINQ` 来实现，而这种开发方式通常比投入时间创建数据库对象进展更快。然而，当系统处于负载之下，并且你希望为用户提供尽可能好的体验时，使用数据库对象的回报几乎总是值得的。

在接下来的三个活动中，你将触及作为数据库开发者所需的概念，并且在本章结束时，你应该能够非常扎实地理解如何将部分逻辑迁移到数据库中，以构建高性能系统。

## 活动 7-1：使用存储过程

在第一个活动中，你将学习如何在解决方案中使用存储过程。方案的第一部分，你将使用内联脚本方法来创建存储过程。虽然这种方法可行，但你很快就能看出它会给开发团队带来的痛点。

然后，你将编写扩展方法，以便从解决方案中的文件里利用存储过程（以及任何其他自定义数据库脚本）。最后，你将通过使用脚本文件的方法来结束本次活动。

通过这种实践方式，希望你能够体会到，使用文件形式的脚本通常对你和你的开发团队来说要好得多。此外，完成本次活动后，你应该能够熟练地在代码优先的数据库解决方案中编写和使用存储过程。

### 任务 0：准备工作

第一个活动将从第 5 章结尾处（活动 5-3 结束时的代码状态）继续。因此，你可以从那个时间点继续使用你的解决方案（第 6 章是一个与此路径分离的 Web 解决方案，你可以暂时忽略那部分的代码）。

另一种选择是使用入门文件 `EFCore_Activity07-1_StarterFiles`。如果从入门文件开始，请像往常一样查阅附录 A 以了解如何使用入门文件。请记住，如果活动说明中的某些内容不清楚，你也可以查阅最终版本的文件。

### 任务 1：在迁移中使用内联代码创建新存储过程

在第一个任务中，你将设计一个新的存储过程，并在数据库中进行本地测试。当你对代码感到满意并准备将其放入迁移时，你将创建新的迁移，并使用内联 SQL 手动创建该存储过程。

#### 步骤 1：设计存储过程

```csharp
protected override void Up(MigrationBuilder migrationBuilder)
{
    migrationBuilder.Sql(@"CREATE OR ALTER PROCEDURE dbo.GetItemsForListing
    @minDate DATETIME = null,
    @maxDate DATETIME = null
    AS
    BEGIN
        SET NOCOUNT ON;
        SELECT item.Name, item.Description, item.Notes
        , item.IsActive, item.IsDeleted, cat.Name
        FROM dbo.Items item
        LEFT JOIN dbo.Categories cat on item.CategoryId = cat.Id
        WHERE (@minDate IS NULL OR item.CreatedDate >= @minDate)
        AND (@maxDate IS NULL OR item.CreatedDate = @minDate)
        AND (@maxDate IS NULL OR item.CreatedDate <= @maxDate)
    END
    GO");
}
}
```

首先，打开 SSMS 并连接到本地的 `InventoryManagerDb` 数据库。连接后，右键单击数据库并选择“新建查询”，打开一个新的查询编辑器窗口（参见图 7-3）。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig3_HTML.jpg](img/491632_2_En_7_Fig3_HTML.jpg)
图 7-3

对于这个存储过程，你将执行一个简单的查询来获取用于列表展示的物品数据，就像你在构建一个需要向顾客展示这些数据的页面时所做的那样。

为了简化请求，你将获取所有重要的 `Item` 数据，并关联获取 `Genre` 和 `Category` 信息。此外，你还将能够根据物品的创建日期设置最小和最大日期范围。如果需要，你甚至可以进一步对 `IsActive` 和 `IsDeleted` 数据进行过滤（但这不属于本活动的范围）。

在 SSMS 中，将以下代码输入到编辑器中。如果你想尝试更多代码，可以随意调整：

```sql
DECLARE @minDate DateTime
DECLARE @maxDate DateTime
SET @minDate = '2020.01.01'
SET @maxDate = '2022.12.31'
SELECT item.[Name], item.[Description]
, item.Notes, item.isActive, item.isDeleted
, genre.[Name] GenreName, cat.[Name] CategoryName
FROM dbo.Items item
LEFT JOIN dbo.ItemGenres ig on item.Id = ig.ItemId
LEFT JOIN dbo.Genres genre on ig.GenreId = genre.Id
LEFT JOIN dbo.Categories cat on item.CategoryId = cat.Id
WHERE (@minDate IS NULL OR item.CreatedDate >= @minDate)
AND (@maxDate IS NULL OR item.CreatedDate <= @maxDate)
```

运行查询时，你应该会看到类似于图 7-4 所示的结果。请注意，如果没有类型或分类，这些值将显示为 null。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig4_HTML.jpg](img/491632_2_En_7_Fig4_HTML.jpg)
图 7-4
在没有类型和/或分类的情况下运行查询的结果

如果你想添加分类和类型并将其关联到物品，可以自行操作，但你很快就会正式完成这部分工作。

#### 步骤 2：创建用于添加 `GetItemsForListing` 存储过程的迁移

现在你已经有了要在存储过程中使用的代码，接下来需要将其添加到一个迁移中。确保当前指向 `EFCore_DbLibrary` 项目，并运行命令 `add-migration createProc_GetItemsForListing`。这应该会生成一个新的空白迁移。

如果由于某种原因你的迁移不是干净的，说明你有一些未决的更改需要应用到本地数据库。只要那些更改看起来合理/相关，你就应该通过 `update-database` 命令应用它们，然后再创建一个新的空白迁移以继续本活动。如果更改有问题，请检查你当前的模型，确保没有不符合规范的地方。

在迁移的 `Up` 方法中，添加以下代码（但暂时不要更新数据库）：

```csharp
migrationBuilder.Sql(@"CREATE OR ALTER PROCEDURE dbo.GetItemsForListing
@minDate DATETIME = '1970.01.01',
@maxDate DATETIME = '2050.12.31'
AS
BEGIN
SET NOCOUNT ON;
SELECT item.[Name], item.[Description]
, item.Notes, item.isActive, item.isDeleted
, genre.[Name] GenreName, cat.[Name] CategoryName
FROM dbo.Items item
LEFT JOIN dbo.ItemGenres ig on item.Id = ig.ItemId
LEFT JOIN dbo.Genres genre on ig.GenreId = genre.Id
LEFT JOIN dbo.Categories cat on item.CategoryId = cat.Id
WHERE (@minDate IS NULL OR item.CreatedDate >= @minDate)
AND (@maxDate IS NULL OR item.CreatedDate <= @maxDate)
END
GO");
```

这段代码将创建新的存储过程。另请注意，此代码是幂等的，使用了 `CREATE OR ALTER PROCEDURE` 语句，因此即使该过程已存在，它也会被修改以匹配此代码，并且迁移在正向执行（`Up` 方法）时始终会成功。

接下来，将以下代码放入 `Down` 方法中：

```csharp
migrationBuilder.Sql(@"DROP PROCEDURE IF EXISTS dbo.GetItemsForListing");
```

这段代码也是幂等执行的，并且在通过这些迁移回滚数据库时，如果该过程存在，它将始终被删除。

为清晰起见，图 7-5 显示了已准备就绪可运行的完整迁移。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig5_HTML.jpg](img/491632_2_En_7_Fig5_HTML.jpg)
图 7-5
用于创建 `GetItemsForListing` 过程的迁移已准备就绪

现在 `Up` 和 `Down` 方法都已就位，继续运行 `update-database` 命令以应用新迁移。

#### 步骤 3：验证迁移已应用

为了确保迁移按预期工作，在 SSMS 查询窗口中执行语句 `execute dbo.GetItemsForListing`。你应该会看到基于该存储过程的结果。你也可以在数据库的 `Programmability` ➤ `Stored Procedures` 下查看该过程（可能需要刷新）。图 7-6 显示了执行该过程的结果。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig6_HTML.jpg](img/491632_2_En_7_Fig6_HTML.jpg)
图 7-6
该过程已存在于数据库上，运行查询按预期工作

运行传入一些日期以限制结果的查询，验证日期筛选是否有效。然后使用有效的创建日期范围运行另一个查询，确保返回结果，例如：

```sql
execute dbo.GetItemsForListing '2001.09.11', '2021.01.01'
execute dbo.GetItemsForListing '2022.01.01', '2025.01.01'
execute dbo.GetItemsForListing '2021.01.01', '2021.12.31'
```

需要注意的一点是，你已经成功创建了该过程，一切应该按预期工作。但是，你还应该注意，对此迁移的任何代码审查都需要查看文件中的文本以确保其正确。

考虑到下一个过程需要比较 `Up` 方法中的代码与 `Down` 方法中的代码才能看出更改，你应该能够开始意识到，对于你的团队来说，在需要审查更改，或者在遥远的将来需要查看是哪个版本更改了过程以实现某些功能时，这种方法并不是非常可扩展的。

### 任务 2：创建使用本地文件进行脚本编写的扩展方法

在此任务中，你将创建一个扩展，然后从此时起，在创建、更新或删除数据库对象（如存储过程、视图和函数）时利用该扩展。此外，这些脚本将可用于任何数据库脚本编写操作。

此时，你可以创建一个新的迁移并对该存储过程运行更新，看看会是什么样子。但是，你已经考虑到了这种方法的一些缺点，正如本章前面的代码所示。因此，既然知道可以继续沿着这条路走下去，就没有必要在这里重复了。不过，现在是研究一个更好解决方案的绝佳时机。

在 `EF6` 中，你可以在迁移上调用一个名为 `SqlResource` 的方法。此方法将接收文件并读取它以执行。在撰写本文时，任何版本的 `EFCore`（包括 `EFCore6`）中都不存在这个 `SqlResource` 方法。

因此，为了增强此解决方案，你需要做的第一件事是创建一个新的扩展，以扩展 `MigrationBuilder` 类。扩展方法可以任意命名，但既然你是在模拟 `EF6` 的行为，你将使用相同的名称来调用该扩展：`SqlResource`。

方法创建后，你将利用这样一个事实：脚本只不过是需要在迁移构建器中运行的文本。因此，你可以将代码放入一个纯文本的`.sql`文件中，然后将该文件作为嵌入资源添加到你的项目中。最后，使用新的扩展方法将文件作为流读取，以便在迁移中执行。

## 步骤 1：创建用于存储脚本文件的文件夹

首先，在`Migrations`文件夹下添加一个名为`Scripts`的新文件夹（图 7-7 与其余初始更改一起显示了这一点）。

此文件夹的位置将很重要，但该文件夹内部扩展的位置将至关重要，这样你就不必担心脚本文件的路径问题。

## 步骤 2：创建扩展

在新建的`Scripts`文件夹中，创建一个名为`MigrationBuilderSqlResource.cs`的新类文件。你将在此类中编写扩展。

在`Scripts`文件夹中，为每种对象类型创建一个子目录，然后在每个对象类型文件夹内，再按名称创建每个对象的子文件夹，以便更好地组织和管理。

因此，同样在`Scripts`文件夹中，创建一个名为`Procedures`的新子文件夹。在`Procedures`文件夹内，创建一个名为`GetItemsForListing`的新子文件夹，然后在`GetItemsForListing`文件夹中新建两个代码文件，分别命名为`GetItemsForListing.v0.sql`和`GetItemsForListing.v1.sql`。为清晰起见，前述项目结构的整体外观如图 7-7 所示。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig7_HTML.jpg](img/491632_2_En_7_Fig7_HTML.jpg)

图 7-7

新的`Scripts`文件夹嵌套在`Migrations`文件夹中，便于将来通过相对路径从迁移中轻松访问。`Procedures`文件夹将容纳每个存储过程脚本，这些脚本各自放在自己的文件夹中。

使用以下代码修改`MigrationBuilderSqlResource.cs`文件，确保添加任何缺失的`using`语句，以便代码能够编译：

```csharp
public static class MigrationBuilderSqlResource
{
    public static OperationBuilder SqlResource(this MigrationBuilder mb, string relativeFileName)
    {
        using (var stream = Assembly.GetAssembly(typeof(MigrationBuilderSqlResource)).GetManifestResourceStream(relativeFileName))
        {
            using (var ms = new MemoryStream())
            {
                stream.CopyTo(ms);
                var data = ms.ToArray();
                var text = Encoding.UTF8.GetString(data, 3, data.Length - 3);
                return mb.Sql(text);
            }
        }
    }
}
```

为清晰起见，你需要添加的`using`语句如下：

```csharp
using Microsoft.EntityFrameworkCore.Migrations;
using Microsoft.EntityFrameworkCore.Migrations.Operations;
using Microsoft.EntityFrameworkCore.Migrations.Operations.Builders;
using System.IO;
using System.Reflection;
using System.Text;
```

## 步骤 3：更新脚本并创建迁移

由于`v0`最初从未被创建，因此你将把那段代码放入`v0`文件中。这样一来，你就能在代码评审时，通过简单比较过程变更，方便地使用原始存储过程代码。将以下代码（与上一次迁移的代码相同）放入`v0`文件：

```sql
CREATE OR ALTER PROCEDURE dbo.GetItemsForListing
    @minDate DATETIME = '1970.01.01',
    @maxDate DATETIME = '2050.12.31'
AS
BEGIN
    SET NOCOUNT ON;
    SELECT item.[Name], item.[Description]
        , item.Notes, item.isActive, item.isDeleted
        , genre.[Name] GenreName, cat.[Name] CategoryName
    FROM dbo.Items item
    LEFT JOIN dbo.ItemGenres ig on item.Id = ig.ItemId
    LEFT JOIN dbo.Genres genre on ig.GenreId = genre.Id
    LEFT JOIN dbo.Categories cat on item.CategoryId = cat.Id
    WHERE (@minDate IS NULL OR item.CreatedDate >= @minDate)
        AND (@maxDate IS NULL OR item.CreatedDate <= @maxDate)
END
GO
```

接下来，你将修改`v1`版本，移除所有对`Genres`表的引用，包括SELECT查询以及针对连接表和关联的左连接。将以下代码添加到文件的`v1`版本中：

```sql
CREATE OR ALTER PROCEDURE dbo.GetItemsForListing
    @minDate DATETIME = '1970.01.01',
    @maxDate DATETIME = '2050.12.31'
AS
BEGIN
    SET NOCOUNT ON;
    SELECT item.[Name], item.[Description]
        , item.Notes, item.isActive, item.isDeleted
        , cat.[Name] CategoryName
    FROM dbo.Items item
    LEFT JOIN dbo.Categories cat on item.CategoryId = cat.Id
    WHERE (@minDate IS NULL OR item.CreatedDate >= @minDate)
        AND (@maxDate IS NULL OR item.CreatedDate <= @maxDate)
END
GO
```

需要明确的是，`v0`文件中的文本正是第一次迁移中`Up`方法里用于创建存储过程的原始文本，去掉了包裹的`migrationBuilder.Sql(@"...")`代码。这个`v0`文件是你的回滚选项，因此，如果你要回滚即将使用此文件创建的迁移，你需要回到上一次迁移结束时的状态。

在设置迁移之前，最好再次确认你将要创建的代码能按预期执行。如果你愿意，可以从`v1`文件中提取SELECT语句，在SSMS中执行，验证结果不再包含对`Genres`表的任何引用、没有重复条目，并且能按预期返回结果。你甚至可以执行整个脚本，然后调用存储过程。由于代码是`CREATE OR ALTER`，即使运行迁移也只会将相同的存储过程代码恢复到预期状态。

在两个文件都包含预期代码后，重新生成解决方案，然后使用命令`add-migration updateProc_GetItemsForListing_RemoveGenres`添加一个新的迁移。你可能会感到惊讶，但迁移将是空的。

## 步骤 4：在新的迁移中利用扩展

现在文件已就位，并且有了一个空白迁移，你需要在`Up`和`Down`方法中告诉迁移该做什么。

在`Up`方法中，只需使用指向`v1`文件的路径来引用新扩展，如下所示（使用扩展的命名空间，然后是从该位置到文件的路径）：

```csharp
migrationBuilder.SqlResource("EFCore_DBLibrary.Migrations.Scripts.Procedures.GetItemsForListing.GetItemsForListing.v1.sql");
```

将`v0`版本添加到`Down`方法中：

```csharp
migrationBuilder.SqlResource("EFCore_DBLibrary.Migrations.Scripts.Procedures.GetItemsForListing.GetItemsForListing.v0.sql");
```

为了使这些代码无错误运行，你需要在文件顶部添加`using EFCore_DbLibrary.Migrations.Scripts;`语句以引入扩展。

为清晰起见，迁移如图 7-8 所示。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig8_HTML.jpg](img/491632_2_En_7_Fig8_HTML.jpg)

图 7-8

利用脚本的新迁移远比没有脚本和扩展的迁移要清晰得多。

你应该能够轻易看出这种方法带来的清晰度提升，无论是迁移文件本身还是整个项目的组织性。此外，你现在应该能够想象到，你和你的团队今后将能够多么轻松地通过简单的版本比较来评审脚本文件。

## 任务 3：应用迁移

在此任务中，你将应用迁移。此时看起来可能很简单，但还有一件事要做。

到目前为止，已经故意制造了一个错误，以便你能看到它，并能在将来自己遇到时轻松识别。

在此任务中，你将看到错误，纠正它，然后完成数据库更新。

### 步骤 1：运行 update database 命令查看错误

如前所述，当前代码状态下仍存在一个刻意设置的错误。要查看此错误，请运行 `update-database` 命令，然后查看图 7-9，即可看到预期的错误 `Object reference not set to an instance of an object`。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig9_HTML.jpg](img/491632_2_En_7_Fig9_HTML.jpg)

图 7-9

数据库更新失败，错误信息为：`Object reference not set to an instance of an object`

任何使用 C# 或 VB.Net 进行开发的人可能都非常熟悉这个错误。如果你使用过 Java，你会看到此错误为“`Null Reference Exception`”。

不论哪种情况，问题本身很简单，但几乎难以定位。仔细观察会发现，在错误信息的混乱中还有一条关于 `SqlResource` 的说明。这提示你文件有问题。你可能会花费数小时尝试解决，比如问“是路径问题吗？”、“是名称问题吗？”，或者干脆“这……到底怎么回事？？？”

最终，问题仅仅在于你没有将文件包含为 `Embedded resource`。是的，从错误信息中应该非常明显了，对吧？这正是你现在需要看到这个错误的原因，以便将来遇到类似错误时知道首先该从哪里排查。

### 步骤 2：修复错误

要修复错误，请单击 `v0` 文件，然后在属性中选择生成操作为 `Embedded resource`（参见图 7-10）。对 `v1` 文件重复此操作。将来你需要记住对每个脚本文件都执行此操作，以避免 `Object reference` 错误。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig10_HTML.jpg](img/491632_2_En_7_Fig10_HTML.jpg)

图 7-10

将文件设置为嵌入资源后，它就能在迁移中使用。如果不这样做，就会产生前面看到的错误。

### 步骤 3：运行 update database 命令应用迁移

现在两个文件都已设置为 `Embedded resource` 类型，再次运行 `update-database` 命令。这次它应该能顺利完成，前提是脚本中的代码有效并且文件嵌套在正确位置。

如果仍然遇到 `Object reference not set to an instance of an object` 错误，请确保两个文件都是 `Embedded resource`，然后仔细检查迁移中文件路径引用的大小写和拼写是否完全正确（例如，是 `EFCore_DBLibrary` 而不是 `EFCore_DbLibrary`）。完整路径应是从项目名称开始，经过所有文件夹到达你的文件的路径（包括两次出现 `GetItemsForListing`，如 `ProjectName.Migrations.Scripts.Procedures.SpecificProcedure.SpecificProcedure.v#.sql`）。

### 步骤 4：检查数据库以确保更改按预期生效

最后一步，在 SSMS 的数据库层次结构中右键单击存储过程，然后选择 `Script Stored Procedure as` ➤ `CREATE To` ➤ `New Query Editor Window`（参见图 7-11）。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig11_HTML.jpg](img/491632_2_En_7_Fig11_HTML.jpg)

图 7-11

在 SSMS 中将存储过程生成为 CREATE 脚本

检查脚本以确保其处于正确状态。

如果需要，可以运行 `update-database -target <你的上一个迁移>` 执行回滚，并验证向下脚本是否也能正常工作。如果执行了回滚，请记得再次运行 `update-database` 重新应用迁移。

最后，作为另一个测试，你可以执行该存储过程，确保返回值符合预期。

## 任务 4：在代码中利用存储过程

在此任务中，你将利用刚刚创建的存储过程来了解整个工作流程，包括使用 Fluent API 映射结果。此外，你还将学习如何在查询中使用参数，以避免遭受 SQL 注入攻击的风险。

### 步骤 1：执行存储过程并使用其结果

有多种方法可以让代码执行存储过程。你可以编写针对常规 `ADO.Net SqlCommand` 对象的代码，传入参数，然后通过获取 `DataReader` 并将其读入对象列表来处理数据。这种方法在过去是执行存储过程（或其他命令）的常用方式，而且由于它使用的是 ADO.Net，并没有利用 Entity Framework。即便如此，使用 ADO.Net 仍然是一种非常可行的方案，出于性能或使用遗留代码的考虑，你可能会继续以这种方式利用存储过程。

然而，这是一本关于 Entity Framework 的书，因此我们将推荐利用 EF 执行存储过程并返回结果供解决方案使用的方法。

首先，在 `EFCore_Activity0701` 项目的 `Program.cs` 文件的 `Main` 方法中，在 `ListInventory` 之后添加一个名为 `GetItemsForListing` 的新方法。添加对新方法的调用后，在类的底部附近添加新方法，如下所示：

```
private static void GetItemsForListing()
{
    using (var db = new InventoryDbContext(_optionsBuilder.Options))
    {
        var results = db.Items.FromSqlRaw("EXECUTE dbo.GetItemsForListing").ToList();
        foreach (var item in results)
        {
            Console.WriteLine($"ITEM {item.Id}] {item.Name}");
        }
    }
}
```

完成新更改后，继续运行程序。你会看到产生了一个意外错误：`The required column 'Id' was not present in the results of a 'FromSql' operation.` 基本上，此时原始存储过程没有返回任何可以用作结果中键的内容——它只是一组扁平的、没有真正组织的数据（参见图 7-12）。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig12_HTML.jpg](img/491632_2_En_7_Fig12_HTML.jpg)

图 7-12

当前存储过程返回数据，但尝试利用这些数据时，由于缺少可跟踪的 Id，解决方案会报错

如果你为了保险起见，添加 `Item` 的 `Id` 和 `Category` 的 `Id`，然后创建迁移并应用，结果会出现另一个错误：`The required column 'CreateByUserId' was not present in the results of a 'FromSql'`。为了验证这一点，我修改了本地存储过程并更新了数据库，然后运行程序得到了该错误（参见图 7-13）。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig13_HTML.jpg](img/491632_2_En_7_Fig13_HTML.jpg)

图 7-13

修改存储过程，在返回结果中添加两个表的 Id，仍然会产生错误

你不需要亲自尝试到这一步——相信我就好。不过，如果你想亲眼看到，只需更新 `GetItemsForListing.v2.sql` 文件中的存储过程，使其同时返回 `item.Id` 和 `cat.Id`，然后添加迁移并运行程序即可看到效果。如果你真的执行了这一步，请确保回滚迁移并删除更新后的代码——后续步骤中你将不再需要它。

最终，你至少需要返回每一个必需的字段，甚至可能被迫返回所有字段，而这很可能不是你想要做的。毕竟，这原本应该是一个简单的存储过程，仅用于获取特定视图所需的信息，而不是返回每个匹配行的每一列。

#### 步骤 2：使用 Fluent API 为存储过程映射结果集实体

开始此步骤前，如果你之前更进一步，添加了存储过程的 `v2` 版本来查看图 [7-13]（#491632_2_En_7_Chapter.xhtml#Fig13）所示的额外错误，请确保撤销该迁移，将数据库恢复为存储过程的 `v1` 版本，然后删除任何针对 `GetItemsForListing` 存储过程 `v2` 更新的待处理迁移。明确来说，此时最后应用的迁移应该是 `updateProc_GetItemsForListing_RemoveGenres`。

为了使用 Fluent API 修改此解决方案并按原样使用存储过程，你需要做三件事。首先，需要一个`数据传输对象（DTO）`来将结果映射到对象。其次，需要在 `InventoryDbContext` 中的 `OnModelCreating` 方法重写中添加代码。最后，需要修改原始代码中的调用以利用新的 DTO 对象。

首先在 `InventoryModels` 项目中新建一个名为 `DTOs` 的文件夹，用于存放后续的 DTO。在新 `DTOs` 文件夹中，创建一个名为 `GetItemsForListingDTO.cs` 的新文件。将以下代码添加到新文件中，用于 `GetItemsForListingDTO` 对象：

```
public class GetItemsForListingDto
{
public string Name { get; set; } = "";
public string Description { get; set; } = "";
public string Notes { get; set; } = "";
public bool IsActive { get; set; } = true;
public bool IsDeleted { get; set; } = true;
public string CategoryName { get; set; } = "";
}
```

为了清楚展示代码及文件位置，请查看图 [7-14]（#491632_2_En_7_Chapter.xhtml#Fig14）。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig14_HTML.jpg](img/491632_2_En_7_Fig14_HTML.jpg)

图 7-14 展示了新的 `GetItemsForListingDto` 类，嵌套在 `InventoryModels` 项目的 `DTOs` 文件夹中

该 DTO 将用于映射存储过程的结果，这样就不会再因缺少必填字段而报错。注意，如果打算用这些结果写入数据，最好还是将 `Id` 加回结果集中，尽管这样做并不能修复错误。对于当前解决方案，你只是返回结果，并且至少目前不会用它们来做任何更新。

现在 DTO 已就位，需要使用 Fluent API 映射结果。打开 `EFCore_DbLibrary` 项目中的 `InventoryDbContext.cs` 文件。过去你可能使用过诸如 `DbQuery<T>` 之类的对象集来映射结果。从 `EF Core 3` 开始，`DbQuery` 对象已过时，因此你需要一个新的解决方案来应对此问题（`EF Core 6` 中所有实体集应使用 `DbSet<T>`）。

首先在 `InventoryDBContext` 中，`DbSet<Genres>` 属性之后添加以下代码行：

`public DbSet<GetItemsForListingDto> ItemsForListing { get; set; }`

进行此更改后，你还需要引入 `using InventoryModels.DTOs` 语句，因为 `GetItemsForListingDto` 对象位于嵌套的 DTO 文件夹中。

接下来，你需要重写 `OnModelCreating` 方法，以便利用模型构建器在代码中手动进行一些 Fluent API 重写。为此，在 `InventoryDbContext` 的 `OnConfiguring` 重写方法中，`Items` 与 `Players` 之间关系的声明之后，添加以下代码：

```
modelBuilder.Entity<GetItemsForListingDto>(x =>
{
x.HasNoKey();
x.ToView("ItemsForListing");
});
```

为了清楚展示代码位置，请查看图 [7-15]（#491632_2_En_7_Chapter.xhtml#Fig15）。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig15_HTML.jpg](img/491632_2_En_7_Fig15_HTML.jpg)

图 7-15 在 `InventoryDbContext` 中添加了 `OnModelCreating` 的重写，以便使用 Fluent API 进一步注入架构详细信息（注意，为简洁和显示起见，此图中我的 `OnConfiguring` 和 `SaveChanges` 方法是折叠的）

注意，这段代码做了两件事。首先，它重写了默认方法，允许你注入对上下文和架构的额外更改。其次，内部代码将 `GetItemsForListingDto` 的实体设置为映射无键的视图，该视图名为 `ItemsForListing`。这非常棒，因为现在你可以直接使用查询结果，而无需再担心之前看到的因缺少必填字段而导致的映射错误。

有了 DTO 并重写了 `OnModelCreating` 方法之后，最后一项任务是在原始查询中使用新的 DTO。返回活动项目中的 `Program.cs` 文件。将原始代码替换为以下代码：

```
private static void GetItemsForListing()
{
using (var db = new InventoryDbContext(_optionsBuilder.Options))
{
var results = db.ItemsForListing.FromSqlRaw("EXECUTE dbo.GetItemsForListing").ToList();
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
}
```

在此查询中，你修改了原始查询，首先将 `db.Items.FromSqlRaw` 替换为 `db.ItemsForListing.FromSqlRaw`。此外，你还更改了输出，以利用存储过程中的数据。

最后，运行程序，查看查询按预期在程序输出中被调用。注意，如果你为物品添加并映射了类别，输出可能与此不同。你可能也希望这样做来查看实际效果，但你将在下一个活动中为类别播种数据，因此如果你做了，请在查看输出后将其删除。

图 [7-16]（#491632_2_En_7_Chapter.xhtml#Fig16）显示了此活动的预期最终输出。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig16_HTML.jpg](img/491632_2_En_7_Fig16_HTML.jpg)

图 7-16 最终输出按预期正确利用了存储过程

## 活动 7-1 总结

在此活动中，你学习了如何使用迁移中的内联 SQL 来处理存储过程。随后你评估了这种方法，并意识到在团队中扩展工作时，它并不是一个很有用的解决方案。

为了解决这个问题，你创建了一个扩展，允许将脚本作为嵌入资源运行，该资源直接指向解决方案中的一个平面文件。通过这种方式，你可以轻松比较所有数据库对象的版本和历史。

你还花时间查看了一个错误，如果你忘记将平面文件标记为嵌入资源，可能会发生该错误。了解此错误非常有用，以防将来遇到。

一切设置正确后，你便能够更新数据库使其达到预期状态。

当数据库处于预期状态后，你修改了 UI 层以返回结果。为实现这一点，你需要将存储过程的结果集映射到一个 DTO 对象，该对象随后被视为包含查询结果的视图。

## 活动 7-2：使用函数、Fluent API 和种子数据

在此活动中，你将学习如何创建和使用标量值函数和表值函数。除了处理函数之外，你还有机会了解如何使用 Fluent API 在数据库中播种一些数据。

### 任务 0：开始

要完成此活动，你需要继续使用上一个活动中的项目，或者获取一份入门文件 `EFCore_Activity07-2_StarterFiles`。和往常一样，有关使用入门文件的信息，请参阅附录 A。

至关重要的是，你必须先完成活动 7-1，这样才能理解在平面文件中编写数据库更改脚本的性质，因为本章剩余活动以及本书其余部分都将使用此概念。

### 任务 1：编写一个新的标量值函数

# 任务 1：创建标量值函数

你要构建的第一类函数是标量值函数。这类函数用于获取单个值，通常作为计算或其他数据操作的结果。标量值函数对于一次性执行非常有用，但如果你将它们作为联接条件包含在查询中（本质上，对于每一行的每次使用都会执行一次函数，这会迅速导致数据查询的性能问题），则可能带来风险。

一个很好的标量值函数示例是：进行一个计算，该计算如果不执行多个内置 SQL 命令并返回单个结果，则很难实现。另一个示例是：获取某个字段的唯一值列表，按字母顺序排序，并以逗号分隔的字符串形式呈现。不过，考虑到字段值中可能已经包含逗号，请改用管道符作为分隔符。

在此任务中，你将编写一个函数，创建一个新的管道分隔字符串，该字符串将 `Items` 表中所有项目的名称合并起来。此外，查询还可以根据活动状态选择包含或排除项目。

## 步骤 0：移除对 `DeleteAllItems` 的调用

在开始此活动之前，还需要完成另一项重要操作。请确保转到 `EFCore_Activity0702` 项目的 `Program.cs` 文件中的 `Program` 类，注释掉每次运行时删除项目的那行代码（`DeleteAllItems()`; ➤ `//DeleteAllItems()`）。如果不执行此操作，活动后面将会出错。

## 步骤 1：探索标量值函数

查看脚本内容的最简单方法是：打开 SSMS，然后右键单击 `Programmability` 下的 `Functions` 文件夹，选择 `New` ➤ `Scalar-valued Function`，这将生成脚本（参见图 7-17）。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig17_HTML.jpg](img/491632_2_En_7_Fig17_HTML.jpg)

图 7-17 创建新的标量值函数

生成后，函数会有大量注释形式的额外内容，可以将其移除。然后你应该注意到，函数的第一部分需要指定名称以及你想要包含的任何参数。函数中的下一个语句是返回声明，最后是函数体。为清晰起见，清理后的初始函数脚本如图 7-18 所示。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig18_HTML.jpg](img/491632_2_En_7_Fig18_HTML.jpg)

图 7-18 初步清理后的函数脚本仍需进一步修改

要使该脚本满足你的需求——获取表中所有项目的名称，并以管道分隔的字符串形式呈现，你需要先修改函数，使其接受 `@IsActive BIT` 作为参数，然后将返回类型设置为 `VARCHAR(2500)`。完成这些更改后，再编写函数体，以获取按字母顺序排列的所有活动项目的管道分隔名称列表，并与 `IsActive` 标志匹配。你将在下一步正式完成此操作。

## 步骤 2：编写脚本

首先，在 `EFCore_DbLibrary` 项目的 `Migrations\Scripts` 文件夹下，新建一个名为 `Functions` 的文件夹。在 `Functions` 文件夹中，添加一个名为 `ItemNamesPipeDelimitedString` 的子文件夹，然后在该子文件夹中添加一个名为 `ItemNamesPipeDelimitedString.v0.sql` 的文件。请确保按照上一个活动的要求，将该新文件设置为嵌入资源。

为清晰起见，请查阅图 7-19。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig19_HTML.jpg](img/491632_2_En_7_Fig19_HTML.jpg)

图 7-19 `ItemNamesPipeDelimitedString.v0.sql` 文件已创建并设置为嵌入资源

不要忘记将新建的 `ItemNamesPipeDelimitedString.v0.sql` 文件设置为嵌入资源。

在新建的文件中，添加以下函数代码：

```sql
CREATE OR ALTER FUNCTION [dbo].[ItemNamesPipeDelimitedString]
(@IsActive BIT)
RETURNS VARCHAR (2500)
AS
BEGIN
RETURN (SELECT STRING_AGG (Name, '|')
FROM Items
WHERE IsActive = @IsActive)
END
```

## 步骤 3：添加新的迁移并更新数据库

在包含代码的文件已就位且被引用为嵌入资源后，请确保在 PMC 中选中了 `EFCore_DbLibrary` 项目，然后使用命令 `add-migration createFunction_ItemNamesPipeDelimitedString` 添加一个新的迁移。这应该会生成一个空的迁移。如果由于某种原因你的迁移不是空的，请确保之前已应用所有更新，并且没有任何本不应创建的挂起更改。

在新迁移中，在 `Up` 方法中添加调用以使用新文件，并在 `Down` 方法中添加内联 SQL 语句以删除该函数。要使用该文件，你需要引入相应的 using 语句来利用该扩展。

将以下代码添加到 `Up` 方法：

`migrationBuilder.SqlResource("EFCore_DBLibrary.Migrations.Scripts.Functions.ItemNamesPipeDelimitedString.ItemNamesPipeDelimitedString.v0.sql");`

然后将以下代码添加到 `Down` 方法：

```csharp
migrationBuilder.Sql(@"DROP FUNCTION IF EXISTS dbo.ItemNamesPipeDelimitedString");
```

代码就位后，运行 `update-database` 命令。

## 步骤 4：验证函数是否按预期添加

为确保函数已就位，请打开 SSMS 并刷新数据库，然后展开 `Functions` ➤ `Scalar-valued Functions` 文件夹。你应该能在数据库中看到该函数。

右键单击该函数，然后选择 `Script Function as` ➤ `SELECT To` ➤ `New Query Editor Window`。图 7-20 显示了选择菜单以及编写脚本后应有的结果。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig20_HTML.jpg](img/491632_2_En_7_Fig20_HTML.jpg)

图 7-20 标量值函数显示在脚本选项中，可将其编写到新的查询编辑器窗口中。此外，编写后的 SELECT 语句也显示在查询编辑器窗口中

修改查询，将 `<@IsActive, bit,>` 替换为单个数字 `1`，然后运行查询。你应该会得到一个管道分隔的字符串结果，其中列出了 `Items` 表中所有项目的名称（参见图 7-21）。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig21_HTML.jpg](img/491632_2_En_7_Fig21_HTML.jpg)

图 7-21 标量值函数已执行，结果符合预期

# 任务 2：从代码中利用新函数

在实际应用中，你可能会将此函数与存储过程或其他结果集结合使用，仅将其作为 SELECT 查询的一部分。为了演示，这里将直接调用该函数，以验证其能否正常工作以及能否从代码中利用它。

在运行此函数查看实际效果之前，与存储过程类似，你需要设置一个可返回但不被数据库跟踪的结果。

## 步骤 1：添加新的 DTO 以映射函数的结果

为了确保你能轻松处理此结果集，你需要在 `Models` 项目中创建一个实体，该实体仅包含将从 `ItemNamesPipeDelimitedString` 函数获取的字符串返回类型。

在 `Models` 项目的 `Dtos` 文件夹下，添加一个新的类文件 `AllItemsPipeDelimitedStringDTO.cs`，其中包含一个名为 `AllItems` 的公共字符串属性：

```csharp
public class AllItemsPipeDelimitedStringDto
{
    public string AllItems { get; set; } = string.Empty;
}
```

## 步骤 2：在 InventoryDbContext 中将 DTO 添加为 DbSet

现在，你已拥有可用于映射 `ItemNamesPipeDelimitedString` 函数结果的结果 DTO，请返回 `EFCore_DBLibrary` 项目中的 `InventoryDbContext.cs` 文件，为其添加一个新的 `DbSet` 对象。

在 `InventoryDbContext` 文件中，于先前为 `ItemsForListing` 存储过程所做的声明之后，添加以下代码：

```csharp
public DbSet<AllItemsOutput> AllItemsOutput { get; set; }
```

接下来，你需要更新`OnModelCreating`方法，添加`Fluent API`映射，将新的结果集设置为无键且作为只读数据库对象工作。在`OnModelCreating`方法中，于先前为存储过程映射添加的代码之后，添加以下代码：

```csharp
modelBuilder.Entity<AllItemsOutput>(x => {
    x.HasNoKey();
    x.ToView("AllItemsOutput");
});
```

### 步骤 3：在 Program 文件中添加调用以将结果发送到 UI

返回主活动项目中的`Program.cs`文件，并在`Main`方法的末尾，于调用`GetItemsForListing`之后，添加以下调用：

```csharp
GetAllActiveItemsAsPipeDelimitedString();
```

然后在文件末尾添加以下方法代码：

```csharp
private static void GetAllActiveItemsAsPipeDelimitedString()
{
    using (var db = new InventoryDbContext(_optionsBuilder.Options))
    {
        var isActiveParm = new SqlParameter("IsActive", 1);
        var result = db.AllItemsOutput
            .FromSqlRaw("SELECT [dbo].[ItemNamesPipeDelimitedString] (@IsActive) AllItems", isActiveParm)
            .FirstOrDefault();
        Console.WriteLine($"所有活动项: {result.AllItems}");
    }
}
```

请注意，使用`SqlParameter`是一种最佳实践，可以避免将危险数据引入内联SQL语句。尽管从技术上讲，你在此处有直接控制权，但将来可能会更新此代码，因此应养成始终对查询进行参数化的习惯。

此外，使用`SqlParameter`将需要你引入using语句`using Microsoft.Data.SqlClient`。

运行程序以查看结果。输出应类似于图 7-22 所示。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig22_HTML.jpg](img/491632_2_En_7_Fig22_HTML.jpg)

图 7-22

该函数已按预期从代码中调用

## 任务 3：创建新的表值函数

在此任务中，你将创建一个新的表值函数。虽然这将是另一个虚构的示例，但这是一个很好的练习，可以让你初步了解，并且你可以学习相关概念，以便能够在实际解决方案中使用它们。

正如你已经做过的，创建新函数或存储过程时，一个好的开始方式是在SSMS中编写脚本，然后应用适当的更改，通过项目中的新迁移来实现。

对于此表值函数 (TVF)，你将获取包含`Name`、`Quantity`、`Price`和`Total Value [calculated]`的项目列表，再次利用`IsActive`字段上的筛选器。这将是一个内联表值函数。提醒一下，完成整个过程的步骤是：

- 编写一个新的表值函数脚本并修改它以获取适当的数据（参见脚本）。
- 添加函数文件夹，在文件夹中包含一个与函数同名的文件并带有版本号，并确保将其设置为嵌入资源。
- 使用`SqlResource`方法创建迁移以利用新文件。
- 为函数返回的结果集创建并映射一个结果集DTO。
- 从UI层添加一个方法调用，该方法调用执行新函数的新方法，将数据获取到适当的结果集中，并返回数据以供UI输出到控制台。

### 步骤 1：创建新函数

首先，通常你会打开SSMS，右键单击`Programmability` ➤ `Functions`，然后选择`New Inline Table-valued Function`（新建内联表值函数）或`New Multi-statement Table-valued function`（新建多语句表值函数）。两者之间的主要区别在于数据的组成和使用方式。在内联TVF中，这类似于带有参数的传统查询，返回一个表，然后你可以像使用视图或其他基于查询的结果集一样使用它。在多语句TVF中，你执行非常相似的操作，但通常你还会在查询中连接结果或执行一些进一步的操作。因此，多语句表值函数会有更多开销，因为它会在内部处理原始查询并执行进一步的操作，而不仅仅是返回单个查询。

对于此任务，你将创建一个内联TVF，并使用以下代码来完成。与其花时间在SSMS中测试它（如果你愿意，也可以这样做），不如直接运行流程，就好像你已经验证了代码一样。

首先，使用命令`add-migration createFunction_GetItemsTotalValue`添加一个新的迁移。创建迁移后，在`Up`方法中添加以下代码：

```csharp
migrationBuilder.SqlResource("EFCore_DBLibrary.Migrations.Scripts.Functions.GetItemsTotalValue.GetItemsTotalValue.v0.sql");
```

接下来，在`Down`方法中添加以下代码：

```csharp
migrationBuilder.Sql("DROP FUNCTION IF EXISTS dbo.GetItemsTotalValue");
```

你还需要添加using语句`using EFCore_DBLibrary.Migration.Scripts`，以防止在利用`SqlResource`扩展时出现生成错误。

添加代码后，导航到`EFCore_DBLibrary`项目，找到`Migrations` ➤ `Scripts` ➤ `Functions`文件夹，并添加一个名为`GetItemsTotalValue`的新文件夹。在新的`GetItemsTotalValue`文件夹中，添加`v0`脚本`GetItemsTotalValue.v0.sql`。不要忘记确保该文件是嵌入资源。为清晰起见，请查看图 7-23。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig23_HTML.jpg](img/491632_2_En_7_Fig23_HTML.jpg)

图 7-23

`GetItemsTotalValue.v0.sql`的新文件显示在其作为嵌入资源的正确位置

正如你大致可以从图 7-23推断出的那样，下一步是将以下代码添加到新文件中：

```sql
CREATE OR ALTER FUNCTION dbo.GetItemsTotalValue (
    @IsActive BIT = true
)
RETURNS TABLE
AS
RETURN
(
    SELECT Id, [Name], [Description], Quantity, PurchasePrice, Quantity * PurchasePrice as TotalValue
    From Items
    Where IsActive = @IsActive
)
```

再次强调，这是一个简单的示例，但它让你了解了概念。注意输入参数`IsActive`，用于切换显示活动项或非活动项。接下来，注意`RETURNS TABLE`语句的使用。其余代码只是一个直接的`T-SQL SELECT`语句。

完成脚本和此`Fluent API`声明的更改后，继续运行`update-database`命令以完成迁移。

### 步骤 3：审查对数据库所做的更改

运行`update-database`命令后，返回SSMS并刷新`InventoryManager`数据库，然后导航到`Programmability` ➤ `Functions` ➤ `Table-valued Functions`，即可看到新函数。

右键单击`dbo.GetItemsTotalValue`函数，选择`Script Function as` ➤ `SELECT To` ➤ `New Query Editor Window`。窗口打开后，将参数`<@IsActive, bit>`替换为`1`，然后运行查询。

运行查询，最初你会看到`PurchasePrice`和`TotalValue`没有值，因为你可能从未添加过这些值。打开一个新查询窗口并运行以下T-SQL代码：

## 任务 3：测试函数并创建 DTO

### 步骤 1：测试函数

首先，我们需要为函数提供一些数据。运行以下 SQL 语句来设置一些初始值：

```sql
UPDATE Items
SET PurchasePrice = CAST (RAND(25235) * 10 as DECIMAL(18,2))
WHERE Name = 'Batman Begins'
UPDATE Items
SET PurchasePrice = CAST (RAND(3112) * 10 as DECIMAL(18,2))
WHERE Name = 'Inception'
UPDATE Items
SET PurchasePrice = CAST (RAND(62252) * 10 as DECIMAL(18,2))
WHERE Name = 'Remember The Titans'
UPDATE Items
SET PurchasePrice = CAST (RAND(22353) * 10 as DECIMAL(18,2))
WHERE Name = 'Star Wars: The Empire Strikes Back'
UPDATE Items
SET PurchasePrice = CAST (RAND(92359) * 10 as DECIMAL(18,2))
WHERE Name = 'Top Gun'
SELECT Name, PurchasePrice from Items
```

为了好玩，运行几次，看看随机数其实并不随机。更有趣的是，在每个 `RAND` 语句中使用相同的种子。

数据就位后，再次执行函数。这次你应该能看到结果，其功能应与图 7-24 中显示的内容类似。

![图 7-24](img/491632_2_En_7_Fig24_HTML.jpg)

图 7-24 当计算中的相应字段存在数据时，函数会返回结果

### 步骤 2：创建用于映射函数结果的 DTO

现在你确信函数能正常工作，是时候从 UI 层使用它了。为此，你需要一个针对结果集的 DTO。

转到 `InventoryModels` 项目，在 `DTOs` 文件夹中添加一个名为 `GetItemsTotalValueDTO.cs` 的新文件。用以下 DTO 代码替换生成的空类：

```csharp
public class GetItemsTotalValueDto
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public string Description { get; set; } = "";
    public int Quantity { get; set; }
    public decimal? PurchasePrice { get; set; }
    public decimal? TotalValue { get; set; }
}
```

返回 `EFCore_DBLibrary` 项目中的 `InventoryDbContext`，在 `AllItemsOutput` 的 `DbSet` 之后添加以下代码，为 `GetItemsTotalValueDto` 创建一个 `DbSet`：

```csharp
public DbSet<GetItemsTotalValueDto> GetItemsTotalValues { get; set; }
```

此外，配置 `Fluent API` 以确保不会为新 `DTO` 创建表。在 `InventoryDbContext` 的 `OnModelCreating` 方法中，添加以下代码（放在之前为 `AllItemsPipeDelimitedStringDto` 编写的代码之后）：

```csharp
modelBuilder.Entity<GetItemsTotalValueDto>(x =>
{
    x.HasNoKey();
    x.ToView("GetItemsTotalValues");
});
```

### 步骤 3：在 UI 层使用新函数并显示结果

返回到 `EFCore_Activity0702` 项目中的 `Program.cs` 文件，在 `Main` 方法中添加对名为 `GetItemsTotalValues` 的新方法的调用。然后在 `Main` 方法的底部添加新方法，如下所示：

```csharp
private static void GetItemsTotalValues()
{
    using (var db = new InventoryDbContext(_optionsBuilder.Options))
    {
        var isActiveParm = new SqlParameter("IsActive", 1);
        var result = db.GetItemsTotalValues
            .FromSqlRaw("SELECT * from [dbo].[GetItemsTotalValue] (@IsActive)", isActiveParm)
            .ToList();
        foreach (var item in result)
        {
            Console.WriteLine($"New Item] {item.Id,-10}" +
                $"|{item.Name,-50}" +
                $"|{item.Quantity,-4}" +
                $"|{item.TotalValue,-5}");
        }
    }
}
```

运行代码，你应该会看到类似于图 7-25 所示的输出。

![图 7-25](img/491632_2_En_7_Fig25_HTML.jpg)

图 7-25 输出显示了程序如何轻松地在代码中引用新函数

如果每个项目的计算值都没有得到，那么你不会在数量和竖线之后看到值。如果出现这种情况，请确保你已经删除或注释掉了 `Main` 方法中对 `DeleteAllItems` 的调用。如果得到的是空白数字，在注释掉该调用之后，返回 SSMS，用之前运行的脚本重新设置 `PurchasePrice` 的值。

## 任务 4：使用 Fluent API 植入种子数据

现在你可以呈现一些 `Categories` 的数据了，是时候向数据库放入一些默认数据了。你还需要为 `Genres` 添加一些默认数据，并修复项目的创建，使你的数据更加清晰。

当你希望有一些始终存在的默认值时，最好的做法是将它们放入种子方法中。你可以使用种子方法来确保某些数据在表中不存在时被插入。种子会在每次于本地 PMC 中调用 `update-database` 之后自动运行。当解决方案发布到生产环境时，你需要确保迁移被触发，以便你的迁移和种子方法得以应用。

处理种子数据有几种方法。第一种方法是使用 `Fluent API`。除了使用 `Fluent API`，你还可以创建种子方法，这些方法可以从 `OnModelCreating` 方法中触发，并在其中执行一些自定义代码。

### 步骤 1：使用 Fluent API 植入种子数据

要向 `Genres` 表植入种子数据，请在 `InventoryDbContext` 文件的 `OnModelCreating()` 方法底部添加以下代码（放在你最近为 `GetItemsTotalValues` 函数添加的代码之后）：

```csharp
var genreCreateDate = new DateTime(2021,01,01);
modelBuilder.Entity<Genre>(x =>
{
    x.HasData(
        new Genre() { Id = 1, CreatedDate = genreCreateDate, IsActive = true, IsDeleted = false, Name = "Fantasy" },
        new Genre() { Id = 2, CreatedDate = genreCreateDate, IsActive = true, IsDeleted = false, Name = "Sci/Fi" },
        new Genre() { Id = 3, CreatedDate = genreCreateDate, IsActive = true, IsDeleted = false, Name = "Horror" },
        new Genre() { Id = 4, CreatedDate = genreCreateDate, IsActive = true, IsDeleted = false, Name = "Comedy" },
        new Genre() { Id = 5, CreatedDate = genreCreateDate, IsActive = true, IsDeleted = false, Name = "Drama" }
    );
});
```

确保你的值不会频繁更改（不要为任何字段（包括 `CreatedDate`）使用随机或易变的值）。

在此处，切勿为 `CreatedDate` 使用随机或易变的值。如果这样做，每次运行迁移时，由于 `ModelBuilder` 发现记录有“新”值，流派数据将被重新创建。因此，当使用此方法植入种子数据时，请确保你不会定期更改任何列的值；如果你确实更改了某个值，请确保同时更新种子中的值以匹配，从而避免重新创建或添加新记录。

如果出于某种原因，系统提示你引入 `using` 语句来消除任何红色波浪线，请务必这样做，以便程序能够生成。

目前，如果你想要添加这些数据，你需要创建一个迁移，该迁移会将这些数据插入数据库的脚本编写出来。暂且先不要这样做，这样你还可以将一些类别和类别详细信息添加到数据库中。

## 任务 5：使用自定义解决方案植入种子数据

在此任务中，你将构建自己的数据库迁移项目，并确保在项目执行时运行数据库迁移，然后你将能够创建并执行一个或多个自定义种子生成器。

### 步骤 1：编写自定义迁移器

要使用种子数据执行自定义迁移，最佳实践是新建一个项目。你可以将其存根放入 `Program` 文件的 `Main` 方法中，但在实际项目中这样做是不良实践（顺便说一句，把 `Items` 放进去也是如此）。这样做不好的原因是：将自定义迁移放在执行程序的 `Main` 方法中，一次只能安全地运行一个实例。实际应用中很可能会有多个并发用户。

创建这个自定义项目的另一个好处是，你可以将此项目的执行纳入构建管道，从而确保在部署流程的最后、启动应用程序之前，对数据库运行迁移。

该项目的另一个优点是，你可以从任何环境运行它，并指向任何环境，以便在某个部署环境出现问题时快速应用数据库更改。

右键单击解决方案，使用菜单创建一个名为 `InventoryDataMigrator` 的新控制台项目。在新的 `InventoryDataMigrator` 项目中引用 `InventoryDatabaseCore` 和 `InventoryHelpers` 项目（见图 7-26），然后引入你一直在使用的所有 *Entity Framework* 和配置文件的 NuGet 包（这些可以在 `EFCore_Activity0702.csproj` 文件中轻松找到）。注意，由于 `InventoryModels` 被 `EFCore_InventoryDB` 项目引用，因此它将是可用的。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig26_HTML.jpg](img/491632_2_En_7_Fig26_HTML.jpg)

图 7-26

新项目创建时直接引用了 `EFCore_DBLibrary` 和 `InventoryHelpers`，并通过 `EFCore_DBLibrary` 项目间接引用了 `InventoryModels`

引入所有 NuGet 包的一个简单方法是：首先打开 `EFCore_Activity0702` 项目文件，选择包含所有包引用的 `ItemGroup` 并复制该部分。然后打开 `InventoryDataMigrator.csproj` 文件，将活动控制台项目中的 `ItemGroup` 条目粘贴到新项目文件中。

确保项目能够成功生成，然后再继续。

接下来，从活动项目中复制并粘贴 `appsettings.json` 文件，然后将该文件包含到项目中，确保同时将项目设置为 `内容`，并将 `复制到输出目录` 设置为 `如果较新则复制`（见图 7-27）。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig27_HTML.jpg](img/491632_2_En_7_Fig27_HTML.jpg)

图 7-27

项目中利用了 `appsettings.json` 文件，其属性被设置为“内容 - 如果较新则复制”

利用活动项目 `Program.cs` 文件中的设置，以便在迁移器项目中直接访问数据库上下文。确保添加所有必要的 `using` 语句，使代码能够编译。此时，`InventoryDataMigrator` 项目的 `Program.cs` 文件中的代码应包含以下行：

```csharp
using EFCore_DBLibrary;
using InventoryHelpers;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using System;

namespace InventoryDataMigrator
{
    class Program
    {
        static IConfigurationRoot _configuration;
        static DbContextOptionsBuilder _optionsBuilder;

        static void BuildOptions()
        {
            _configuration = ConfigurationBuilderSingleton.ConfigurationRoot;
            _optionsBuilder = new DbContextOptionsBuilder();
            _optionsBuilder.UseSqlServer(_configuration.GetConnectionString("InventoryManager"));
        }

        static void Main(string[] args)
        {
            BuildOptions();
        }
    }
}
```

### 步骤 2：运行迁移并执行自定义种子构建器

在迁移器项目的 `Main` 方法中，调用 `BuildOptions` 之后，添加对名为 `ApplyMigrations` 的新方法的调用。将该方法添加到程序类的底部。要创建该方法，请添加以下代码：

```csharp
private static void ApplyMigrations()
{
    using (var db = new InventoryDbContext(_optionsBuilder.Options))
    {
        db.Database.Migrate();
    }
}
```

这段代码足以自动启动迁移，但最终你希望在运行迁移的同时，将自定义种子数据添加到管道中。为此，在 `Main` 方法中添加一个新的方法调用 `ExecuteCustomSeedData`，放在 `ApplyMigrations` 调用之后。然后编写该方法，代码如下：

```csharp
private static void ExecuteCustomSeedData()
{
    using (var context = new InventoryDbContext(_optionsBuilder.Options))
    {
        var categories = new BuildCategories(context);
        categories.ExecuteSeed();
    }
}
```

接下来，你需要添加自定义种子类 `BuildCategories`。

### 步骤 3：创建 `BuildCategories` 自定义种子类

继续在迁移器项目中添加一个新的类文件，命名为 `BuildCategories.cs`。在 `BuildCategories` 类中，添加一个名为 `ExecuteSeed` 的方法和一个带有 `InventoryDbContext` 参数的构造函数。确保添加所有缺失的 `using` 语句。以下代码可以帮助你入门：

```csharp
private readonly InventoryDbContext _context;
private const string SEED_USER_ID = "31412031-7859-429c-ab21-c2e3e8d98042";

public BuildCategories(InventoryDbContext context)
{
    _context = context;
}

public void ExecuteSeed()
{
    //在这里添加种子数据...
}
```

此外，前面的代码添加了 `private readonly InventoryDbContext _context;` 和 `private const string SEED_USER_ID = “<GUIDString>”;` 语句，用于创建变量来保存注入的 `InventoryDbContext` 的值和一个模拟用户 ID。

现在，将 `//在这里添加种子数据...` 这一行替换为将以下代码粘贴到 `BuildCategories` 类的 `ExecuteSeed` 方法中：

```csharp
if (_context.Categories.Count() == 0)
{
    _context.Categories.AddRange(
        new Category()
        {
            CreatedDate = DateTime.Now,
            IsActive = true,
```

#### 步骤 4：创建迁移以应用更改并填充流派数据

在包管理器中，确保已选择 `EFCore_DBLibrary` 项目，然后使用命令 `add-migration dataUpdate_SeedGenresMigrationCategoriesInInventoryMigrator` 添加一个新的迁移。这将生成一个新的迁移，如图 7-28 所示。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig28_HTML.jpg](img/491632_2_En_7_Fig28_HTML.jpg)

*图 7-28*

新的迁移使用 Fluent API 中的代码来填充 `Genre` 数据。迁移不会填充其他数据。

不要运行 `update-database`。相反，运行你创建的迁移器项目，以同时执行迁移并填充 `Categories` 和 `CategoryDetails`。

右键单击 `InventoryDataMigrator` 项目，然后选择 `Debug` ➤ `Start New Instance`（参见图 7-29）。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig29_HTML.jpg](img/491632_2_En_7_Fig29_HTML.jpg)

*图 7-29*

使用 `Debug` 菜单下的 `Start New Instance` 可以轻松运行 `InventoryDataMigrator` 项目。

预计此操作会运行完成，并且没有输出，因此一旦程序通知你按任意键关闭，你就可以直接关闭窗口。

为了确保迁移已应用，并且流派不会在每次迁移时重新生成，请在 PMC 中运行命令 `add-migration test-expected-blank`。你应该会看到一个空白迁移。如果没有，则说明你的种子数据有问题（确保你的 `Genre` 值不是易变的）。如果在新迁移中生成了代码，你不能仅仅注释掉代码，因为如果这样做，`Genre` 值将在下一次迁移中被删除。如果你已应用了一个迁移并需要回滚到上一个迁移，请使用 `update-database -migration <你的上一个迁移名称>` 模式，例如 `update-database dataUpdate_SeedGenresMigrationCategoriesInInventoryMigrator`。回滚完成后，你可以使用 `remove-migration` 命令。由于你的 `test-expected-blank` 迁移从未被应用，现在只需运行 `remove-migration` 命令即可删除空白迁移。

#### 步骤 5：检查数据库以确保更改已应用且数据符合预期

打开 SSMS，并使用以下查询确保 `Genres`、`Categories` 和 `CategoryDetails` 表中存在数据：

```sql
SELECT * from dbo.Genres
SELECT * from dbo.Categories
SELECT * from dbo.CategoryDetails
SELECT * FROM __EFMigrationsHistory ORDER BY MigrationId DESC
```

这些语句应生成如图 7-30 所示的数据。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig30_HTML.jpg](img/491632_2_En_7_Fig30_HTML.jpg)

*图 7-30*

数据已按预期填充，证明两种方法都可以用于填充数据，并且可以使用数据迁移器项目运行迁移。

如果由于某种原因你没有看到类别和详细信息，请确保在 `InventoryDataMigrator` 项目的 `Program.cs` 中的 `ExecuteCustomSeed` 方法中包含了代码行 `var categories = new BuildCategories(context);` 和 `categories.ExecuteSeed()`。

### 任务 6：填充玩家和物品数据

现在类别和流派的数据已经就位，是时候重新处理物品了。在此任务中，你将构建另一个种子构建器类来生成物品。此外，你将删除数据库中当前存在的物品。你还将填充 `Players`，并正确链接 `Items` 与 `Players`、`Categories` 和 `Genres`。最后，你将删除 UI 程序中的 `Item` 填充，以便任何 UI 都可以轻松地与此解决方案一起使用，并期望在数据库中应用基础数据。

#### 步骤 1：创建物品种子构建器

在此步骤中，你将创建一个种子构建器，用于构建物品并将相应的 `Players` 关联到 `Items`，从而默认也填充玩家。由于性质原因，目前没有 `Player` 映射到多个 `Item`，以避免冲突或重复的玩家条目问题。

在 `InventoryDataMigrator` 项目中添加一个名为 `BuildItems.cs` 的新类文件。将以下代码添加到新的 `BuildItems` 类中，以生成物品和玩家（注意，为简洁起见，此种子数据仅显示每个 `Item` 对应一个 `Player`，即使我们之前在备注字段中有多个玩家）：

```csharp
            IsDeleted = false,

            Name = "Movies",

            CategoryDetail = new CategoryDetail() { ColorValue = "#0000FF", ColorName = "Blue" }

        },

        new Category()

        {

            CreatedDate = DateTime.Now,

            IsActive = true,

            IsDeleted = false,

            Name = "Books",

            CategoryDetail = new CategoryDetail() { ColorValue = "#FF0000", ColorName = "Red" }

        },

        new Category()

        {

            CreatedDate = DateTime.Now,

            IsActive = true,

            IsDeleted = false,

            Name = "Games",

            CategoryDetail = new CategoryDetail() { ColorValue = "#008000", ColorName = "Green" }

        }

    );

    _context.SaveChanges();

}
```

再次确保你引用了所有缺失的 `using` 语句，并且项目能够成功生成，然后再继续。

现在，当你运行项目时，将运行迁移和种子构建器，将更改应用到数据库。请注意，这里的种子逻辑被编码为仅当数据库中没有 `Categories` 时才执行，这是为了防止并发运行造成重复项，但这也意味着添加额外的类别需要重构此代码。

## 步骤 2：为 Items 和 Players 填充种子数据

在此步骤中，您将为 `Items` 和 `Players` 填充种子数据。为此，请在 `InventoryDataMigrator` 项目的 `Program.cs` 文件中的 `ExecuteCustomSeedData` 方法内添加一行代码，如下所示：

```csharp
var items = new BuildItems(context);
items.ExecuteSeed();
```

以下是 `BuildItems` 类的完整实现代码：

```csharp
private readonly InventoryDbContext _context;
private const string SEED_USER_ID = "31412031-7859-429c-ab21-c2e3e8d98042";
public BuildItems(InventoryDbContext context)
{
    _context = context;
}
public void ExecuteSeed()
{
    if (_context.Items.Count() == 0)
    {
        _context.Items.AddRange(
            new Item() { Name = "Batman Begins", CurrentOrFinalPrice = 9.99m, Description = "You either die the hero or live long enough to see yourself become the villain",
                IsOnSale = false, Notes = "", PurchasePrice = 23.99m, PurchasedDate = null, Quantity = 1000, SoldDate = null, CreatedByUserId = SEED_USER_ID, CreatedDate = DateTime.Now,
                IsDeleted = false, IsActive = true, Players = new List<Player>() {
                    new Player() { CreatedDate = DateTime.Now,IsActive = true,IsDeleted = false,CreatedByUserId = SEED_USER_ID,
                        Description = "https://www.imdb.com/name/nm0000288/",Name = "Christian Bale"}
                }
            },
            new Item() { Name = "Inception", CurrentOrFinalPrice = 7.99m, Description = "You mustn't be afraid to dream a little bigger, darling",
                IsOnSale = false, Notes = "", PurchasePrice = 4.99m, PurchasedDate = null, Quantity = 1000, SoldDate = null, CreatedByUserId = SEED_USER_ID, CreatedDate = DateTime.Now,
                IsDeleted = false, IsActive = true, Players = new List<Player>() {
                    new Player() { CreatedDate = DateTime.Now,IsActive = true,IsDeleted = false,CreatedByUserId = SEED_USER_ID,
                        Description = "https://www.imdb.com/name/nm0000138/",Name = "Leonardo DiCaprio"}
                }
            },
            new Item() { Name = "Remember the Titans", CurrentOrFinalPrice = 3.99m, Description = "Left Side, Strong Side",
                IsOnSale = false, Notes = "", PurchasePrice = 7.99m, PurchasedDate = null, Quantity = 1000, SoldDate = null, CreatedByUserId = SEED_USER_ID, CreatedDate = DateTime.Now,
                IsDeleted = false, IsActive = true, Players = new List<Player>() {
                    new Player() { CreatedDate = DateTime.Now,IsActive = true,IsDeleted = false,CreatedByUserId = SEED_USER_ID,
                        Description = "https://www.imdb.com/name/nm0000243/",Name = "Denzel Washington"}
                }
            },
            new Item() { Name = "Star Wars: The Empire Strikes Back", CurrentOrFinalPrice = 19.99m, Description = "He will join us or die, master",
                IsOnSale = false, Notes = "", PurchasePrice = 35.99m, PurchasedDate = null, Quantity = 1000, SoldDate = null, CreatedByUserId = SEED_USER_ID, CreatedDate = DateTime.Now,
                IsDeleted = false, IsActive = true, Players = new List<Player>() {
                    new Player() { CreatedDate = DateTime.Now,IsActive = true,IsDeleted = false,CreatedByUserId = SEED_USER_ID,
                        Description = "https://www.imdb.com/name/nm0000434/",Name = "Mark Hamill"}
                }
            },
            new Item() { Name = "Top Gun", CurrentOrFinalPrice = 6.99m, Description = "I feel the need, the need for speed!",
                IsOnSale = false, Notes = "", PurchasePrice = 8.99m, PurchasedDate = null, Quantity = 1000, SoldDate = null, CreatedByUserId = SEED_USER_ID, CreatedDate = DateTime.Now,
                IsDeleted = false, IsActive = true, Players = new List<Player>() {
                    new Player() { CreatedDate = DateTime.Now,IsActive = true,IsDeleted = false,CreatedByUserId = SEED_USER_ID,
                        Description = "https://www.imdb.com/name/nm0000129/",Name = "Tom Cruise"}
                }
            }
        );
        _context.SaveChanges();
    }
}
```

## 活动 7-2 总结

在此活动中，您学习了如何构建自己的数据库迁移器项目，从而能够为数据解决方案创建自定义种子数据。您还学习了如何构建表值函数和内联函数，并使用迁移将它们导入数据库，以及编写直接执行函数的代码。最后，您学习了通过 `Fluent API` 填充种子数据，还学习了如何使用 `Fluent API` 将实体映射为无键值的函数，这样在使用 `DTO` 收集函数执行结果时，它就不会作为表迁移到数据库中。

## 活动 7-3：使用视图

在本章的最后一个活动中，您将创建并使用一个视图。使用与之前类似的方法，您将把视图作为新脚本进行迁移，然后使用 `Fluent API` 映射一个 `DTO` 对象，以便在代码中使用视图返回的结果。

### 任务 0：准备工作

与目前大多数活动一样，要开始此活动，您可以继续使用已构建的代码，或者获取一份起始文件 `EFCore_Activity07-3_StarterFiles` 并使用它们。如果您使用起始文件，请照常参考附录 A 以获取有关使用起始文件的更多信息。

此外，如果您为此项目使用起始文件，您还需要在继续之前运行 `InventoryDataMigrator` 项目，以确保活动 7-2 中创建的种子数据已就位。

### 任务 1：创建视图

在此任务中，您将创建视图。此视图将提供关于 `Item` 的完整信息，包括与之关联的任何类别、流派和玩家信息。

开始之前，另请注意，我已从上一个活动中移除了所有注释掉的代码，以清理 `EFCore_Activity0703` 项目中的 `Main` 方法。

#### 步骤 1：编写脚本

通常，您会花时间编写脚本并在 `SSMS` 中进行测试（您仍然可以这样做）。为简洁起见，在此活动中，您只需将脚本添加到项目中，然后进行迁移。如果您愿意，可以在应用更改之前自行在 `SSMS` 中测试该脚本。

首先，在 `EFCore_DBLibrary` 项目的 `Migrations/Scripts` 文件夹下添加一个名为 `Views` 的新文件夹。在 `Views` 文件夹中，为视图创建一个名为 `FullItemDetails` 的新文件夹。创建新文件夹后，添加一个文件 `FullItemDetails.v0.sql`，并确保已将该文件添加为嵌入资源。请参阅图 7-33 以了解详情。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig33_HTML.jpg](img/491632_2_En_7_Fig33_HTML.jpg)

图 7-33

新视图已编写脚本，并按预期作为嵌入资源嵌套在文件夹中

文件就位后，添加以下代码来编写新视图的脚本（也显示在图 7-33 中）：

```sql
CREATE OR ALTER VIEW [dbo].[vwFullItemDetails]
AS
SELECT item.Id, item.[Name] ItemName, item.[Description] ItemDescription
, item.IsActive, item.IsDeleted, item.Notes, item.CurrentOrFinalPrice
, item.IsOnSale, item.PurchasedDate, item.PurchasePrice, item.Quantity
, item.SoldDate, cat.[Name] Category, cat.IsActive CategoryIsActive
, cat.IsDeleted CategoryIsDeleted, catDetail.ColorName, catDetail.ColorValue
, player.[Name] PlayerName, player.[Description] PlayerDescription
, player.IsActive PlayerIsActive, player.IsDeleted PlayerIsDeleted
, genre.[Name] GenreName, genre.[IsActive] GenreIsActive, genre.IsDeleted GenreIsDeleted
FROM Items item
LEFT JOIN Categories cat on item.CategoryId = cat.id
LEFT JOIN CategoryDetails catDetail on cat.Id = catDetail.Id
LEFT JOIN ItemPlayers ip on item.Id = ip.ItemId
LEFT JOIN Player player on ip.PlayerId = player.Id
LEFT JOIN ItemGenres ig on item.id = ig.ItemId
LEFT JOIN Genres genre on ig.GenreId = genre.Id
```

#### 步骤 2：添加新的迁移并更新数据库

脚本就位后，通过确保在 `PMC` 中选中 `EFCore_DBLibrary` 项目，然后运行命令 `add-migration createView_FullItemDetails` 来添加新的迁移。在 `Up` 方法中，放置以下代码（不要忘记引入 `using EFCore_DBLibrary.Migrations.Scripts` 语句，以便 `SqlResource` 扩展能够正常工作）：

`migrationBuilder.SqlResource("EFCore_DBLibrary.Migrations.Scripts.Views.FullItemDetails.FullItemDetails.v0.sql");`

然后在 `Down` 方法中放置以下代码：

`migrationBuilder.Sql("DROP VIEW IF EXISTS [dbo].vwFullItemDetails");`

代码就位后，通过运行 `update-database` 命令来更新数据库。

#### 步骤 3：验证视图已创建并正常工作

在运行此代码之前，您需要清理一些内容。首先，您需要删除表中所有现有的项目。在 `SSMS` 的新查询窗口中使用以下 `T-SQL` 代码清空 `Items` 和 `ItemPlayers` 表：

```sql
DELETE FROM ItemPlayers; DELETE FROM Items;
```

检查数据库以确保项目已清空。另请注意，`Players` 表从未在 `DbContext` 中定义，也未在 `FluentAPI` 中直接定义，因此它在您的数据库中可能被命名为 `Player`。请确保该表中当前也没有任何玩家记录。使用 `T-SQL` 语句 `DELETE FROM Player` 来清除表中的所有条目。

代码就绪后，如前所述，使用 `InventoryDataMigrator` 的 `Debug` 菜单中的 `Start New Instance` 来运行额外的种子数据填充。此操作应能顺利构建并运行，无任何问题或输出，因此完成后直接关闭窗口即可。

运行以下 `T-SQL` 命令以确保您的数据已按预期填充：

```sql
SELECT * FROM Items
SELECT * FROM ItemPlayers
SELECT * FROM Player
```

您得到的结果应与图 7-31 类似。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig31_HTML.jpg](img/491632_2_En_7_Fig31_HTML.jpg)

图 7-31

Items 和 Players 的数据已按预期填充

#### 步骤 4：从 `EFCore_Activity0702` 项目的 `Main` 方法代码中移除对 `EnsureItems`、`UpdateItems` 和 `DeleteAllItems` 方法的调用

现在您已经为 `Items`、`Players` 以及 `Genres`、`Categories` 和 `CategoryDetails` 填充了种子数据，您需要确保运行程序时不会尝试创建更多项目。

返回主活动项目中的 `Program.cs`，从 `Main` 方法中移除对 `EnsureItems`、`UpdateItems` 和 `DeleteAllItems` 的调用，然后将它们各自的方法也注释掉（或直接移除）。您将不再需要它们，并且将在本书的后续部分构建一个更好的解决方案来管理这些。剩下的应该是一些 `Get` 和/或 `List` 方法。

运行程序以确保没有错误，并且您仍然能看到数据。目前，您不会进一步修改这些方法。在接下来的几章中学习 `LINQ` 时，您会处理这些问题。您的解决方案输出应与图 7-32 所示类似。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig32_HTML.jpg](img/491632_2_En_7_Fig32_HTML.jpg)

图 7-32

程序按预期运行，通过 `FluentAPI` 和 `InventoryDataMigrator` 项目填充的种子数据可用

`update-database` 命令完成后，打开 SSMS 并刷新数据库，然后查看“视图”文件夹，确认新创建的视图。验证视图存在后，运行一个简单的 T-SQL 语句来证明数据可用，并且可以轻松地按如下方式排序：

```sql
SELECT * FROM [dbo].[vwFullItemDetails]
ORDER BY ItemName, GenreName, Category, PlayerName
```

运行此查询的结果应类似于图 7-34 所示。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig34_HTML.jpg](img/491632_2_En_7_Fig34_HTML.jpg)

图 7-34

视图数据被轻松返回并排序

如果你的 `Ids` 不同，请不要担心——这完全没问题。此外，如果你向右滚动结果，可能会看到 `Categories` 和 `Genres` 列有很多空值。这是因为你从未将类别和流派与 `Items` 关联起来，尽管数据存在，并且此时可以这样做。当你下一章学习更多关于使用 LINQ 的知识时，你将构建这些数据关系。

### 任务 2：从 UI 层公开视图数据

最后一块拼图是从 UI 层公开视图数据。到目前为止，你应该对这个过程非常熟悉，但再练习一次也是好的。

与函数一样，你需要做的第一件事是将视图数据建模为一个对象，以便用作实体。然后，你需要将该实体添加到 `DBContext` 中。最后，你将在 `OnModelCreating` 方法中使用 Fluent API，以确保该视图被视为视图，而不是数据库中的表。

#### 步骤 1：创建 DTO 对象来建模视图数据

在 `InventoryModels` 项目中，在 `DTOs` 文件夹下，添加一个名为 `FullItemDetailDTO.cs` 的新文件。在文件中，添加以下代码：

```csharp
public int Id { get; set; }
public string ItemName { get; set; }
public string ItemDescription { get; set; }
public bool IsActive { get; set; }
public bool IsDeleted { get; set; }
public string Notes { get; set; }
public decimal? CurrentOrFinalPrice { get; set; }
public bool IsOnSale { get; set; }
public DateTime? PurchasedDate { get; set; }
public decimal? PurchasePrice { get; set; }
public int? Quantity { get; set; }
public DateTime? SoldDate { get; set; }
public string Category { get; set; }
public bool? CategoryIsActive { get; set; }
public bool? CategoryIsDeleted { get; set; }
public string ColorName { get; set; }
public string ColorValue { get; set; }
public string PlayerName { get; set; }
public string PlayerDescription { get; set; }
public bool? PlayerIsActive { get; set; }
public bool? PlayerIsDeleted { get; set; }
public string GenreName { get; set; }
public bool? GenreIsActive { get; set; }
public bool? GenreIsDeleted { get; set; }
```

此外，为了遵循其他 DTO 类的标准，将文件中的类声明（不是文件本身）更改为 `public class FullItemDetailDto`。

#### 步骤 2：将 `DbSet<FullItemDetailDto>` 添加到 `InventoryDbContext`，并更新 `OnModelCreating` 方法

返回到 `EFCore_InventoryDB` 项目中的 `InventoryDbContext.cs` 文件。在创建 `GetItemsTotalValuesDto` 的 `DbSet` 的代码行之后，添加以下代码来创建 `DbSet`：

```csharp
public DbSet FullItemDetailDtos { get; set;  }
```

有了 `DbSet` 后，向下滚动找到 `OnModelCreating` 方法，并添加以下代码以确保该实体被视为视图：

```csharp
modelBuilder.Entity(x =>
{
x.HasNoKey();
x.ToView("FullItemDetailDtos");
});
```

生成项目并运行，以确保没有错误。

#### 步骤 3：从 UI 层利用数据

证明其正常工作的最后一步是从 UI 层利用该视图。

在活动项目的 `Program.cs` 文件中，在 `Main` 方法中添加一个对名为 `GetFullItemDetails` 的新方法的调用。然后在 `Program` 类的末尾添加以下代码来创建 `GetFullItemDetails` 方法：

```csharp
private static void GetFullItemDetails()
{
using (var db = new InventoryDbContext(_optionsBuilder.Options))
{
var result = db.FullItemDetailDtos
.FromSqlRaw("SELECT * FROM [dbo].[vwFullItemDetails] " +
"ORDER BY ItemName, GenreName, Category, PlayerName ")
.ToList();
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
}
```

代码就位后，运行程序以查看预期输出（请参阅图 7-35）。

![../images/491632_2_En_7_Chapter/491632_2_En_7_Fig35_HTML.jpg](img/491632_2_En_7_Fig35_HTML.jpg)

图 7-35

程序的输出按预期包含了视图的结果

## 活动 7-3 总结

在本章 7 的最后一个活动中，你能够利用前两个活动中学到的技能，通过添加一个获取完整项目详细信息的新视图来完成本章。

与函数和存储过程一样，你能够轻松地就地添加脚本来生成新的数据库对象，然后通过创建 DTO 来映射对象结果输出，并将该对象添加到库存数据库上下文中，从而利用新的数据库对象。然后，你在 `OnModelCreating` 方法中使用了 Fluent API，以确保该视图不会作为表添加到数据库中。最后，你能够在主程序中添加一个快速方法，以调用该视图并将结果按预期获取到 UI 层。

## 本章总结

在本章中，你学习了如何使用数据库对象，如函数、视图和存储过程。通过使用迁移并应用本章所示的脚本编写范式，你将能够为自己和团队在采用代码优先方法管理数据库方面取得巨大成功。

在进行代码审查或查看对象历史以发现代码问题或功能引入点时，使用脚本文件会使你（和你的团队）的生活轻松得多。

你还更深入地了解了 Fluent API，以及如何使用 `OnModelCreating` 方法的重写来进一步定义数据库中的结构。为模型添加数据注释仍然是一个好主意，因为它将强制客户端和服务器都确保关系到位并维护数据完整性。然而，使用 Fluent API 也是你需要熟悉的事情，因为使用 Fluent API 你将能够对对象进行更细粒度的调整。

本章以三个活动结束，这些活动为每个概念提供了实际示例。

### 重要要点

完成本章后，你应该掌握以下内容：

*   使用迁移创建和更新存储过程

*   使用迁移创建和更新函数

*   使用迁移创建和更新视图

*   利用 `OnModelCreating` 方法的重写，通过 Fluent API 增强数据库

*   使用 DTO 对象来建模结果输出数据

*   一种从 Fluent API 创建种子数据的方法

*   一种从新的自定义项目强制执行迁移并运行自定义种子方法的方法

### 结束语

在本章中，你花了大量时间学习如何处理数据库对象。你了解了如何使用函数、视图和存储过程。你还深入学习了如何创建种子数据，以及如何处理来自`Fluent API`和你自己自定义解决方案的迁移。

在下一章中，你将初步学习使用 LINQ 对数据库查询结果进行排序、筛选和分页。