# 14. .Net 5 与 EFCore5

在本章中，我们将简要讨论 2020 年 11 月发布的.Net 生态系统版本：.Net 5。本书的示例全程使用了 EFCore6，但 EFCore5 发布时带来了一些此前无法实现的功能。因此，我希望您花点时间探索一下 EFCore5 版本中可以实现的一些新功能。

## 一个框架统治一切，未来还有更多

值得注意的是，随着 2020 年 11 月.Net 5 的发布，不再有名为.Net Framework 的框架，也不再有名为.Net Core 的框架（EFCore 除外，因为版本命名可能会造成混淆，直到 2022 年我们达到版本 7，届时我预计 EFCore 也将更名为 EF7——但这只是我的推测）。



### EF6、EFCore 与 .Net 5/6/7/…

随着 `.Net 5/6/7/...` 成为未来的发展方向，我们需要了解这对我们现有的旧版 `EF6` 和 `EFCore` 应用程序意味着什么。好消息是，在大多数情况下，我们应该能够继续使用现有的解决方案。

随着 `.Net` 的持续演进，所有内容都将整合到同一位置，并且从此刻起，所有动态组件都应协同工作。即使是使用 `.Net Framework` 编写的旧版应用程序，也可以升级到新的 `.Net 5/6/7/...` 框架。

此外，`EF6` 仍然可以在 `.Net 5 Framework` 中运行，截至最新版本 `6.4.4`（实际上，`EF6` 的 `6.3` 版本已被移植以兼容 `EFCore3`，因此这并非全新特性）。当然，`EFCore` 可以在 `.Net 5/6/7/...` 框架中运行，因为即使是 `EFCore5` 也能在 `.Net Core 3.1` 中运行，而所有这些都已重新整合到 `.Net 5` 中。按照每年发布一次的路线图，`EFCore6` 很可能会与 `.Net 6` 捆绑发布，并且可能仅限于 `.Net 6` 或更高版本的解决方案。

因此，作为 `.Net` 开发者，无论你使用哪个版本的框架，从此刻起，你都应该能够获得相似的开发体验。

### .Net 6/7 与 EFCore6/7

不必担心，你在本书中学到的几乎所有内容（如果不是全部）都将在最新版本的 `.Net 6` 和 `EFCore6` 中运行，并且即使在 2022 年 11 月发布 `.Net 7` 和 `EFCore7` 之后，这些内容也仍将继续适用。不过，下一章将预测 `.Net 6` 和 `EFCore6` 的预期变化，以便你为这些变化做好准备。目前，`.Net 6` 和 `EFCore6` 计划于 2021 年 11 月正式发布，也就是本书出版后仅几周。

然而，不要过于依赖 `.Net 6` 和 `EFCore6`，因为 `.Net 7` 和 `EFCore7`（`EF7`？）计划于 2022 年 11 月发布。按照这个节奏，真正的好消息是，你在本书中学到的概念和工具将继续作为使用该技术所需的基础，无论版本如何，你只需确保跟上 `.Net 6` 和 `7` 发布时附带的新功能即可。

## EFCore5 的变化

本章的其余部分将通过实际应用，简要介绍 2020 年 11 月随 `EFCore5` 一同发布的一些关键变化。虽然前几章已经使用了其中一些新功能，但大部分尚未涉及。

为简单和一致起见，我们将使用第 13 章活动 1 的最终版本文件来检查部分变化。示例文件还将按照本章介绍的顺序应用每种技术。例如，`拆分查询`示例的代码将包含为学习多对多导航、每种类型一张表继承和筛选包含而生成的代码。每个活动都有其自己的起始文件，因此如果你不想完成所有活动，可以直接使用该活动的起始文件。

这种方法应能让你熟悉代码，并且只需使用相应的起始文件，即可随时开始任何活动。如果你不按顺序进行活动，请考虑在连接字符串中使用新的数据库名称并运行迁移，以确保不会出现任何冲突。

这个功能列表并非我独自想出来的。更多信息以及用于帮助定义此列表和功能的原始文档，可在此处找到：[`https://docs.microsoft.com/en-us/ef/core/what-is-new/ef-core-5.0/whatsnew`](https://docs.microsoft.com/en-us/ef/core/what-is-new/ef-core-5.0/whatsnew)。

## 活动 14-1：多对多导航属性

在之前文本中的活动中，你已经能够创建几个多对多关系。为此，本活动的主要内容将重新审视这些实体。

### 任务 0：准备工作

首先，请确保你拥有最新版本的文件，可以是活动 13-1 结束时的版本，也可以直接使用本活动的起始文件 `EFCore_Activity14-1_StarterFiles`。无论哪种方式，请记得查阅附录 A，了解如何使用起始文件。

此代码与活动 13-1 相比的一个变化，是由于完成了活动 13-2。在该活动中，你构建了一个网页并添加了一个新类别——*Appliances*。如果你没有完成该活动，也没关系。如果你确实完成了该活动，并且使用的是与活动相同的数据库，那么首次运行代码时，由于该类别的详细信息为空引用，将会产生错误（见图 14-1）。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig1_HTML.jpg](img/491632_2_En_14_Fig1_HTML.jpg)

图 14-1

额外的类别没有任何详细信息，因此活动 13-1 中的代码遇到了空引用异常

要修复此错误，只需添加一个 null 条件运算符，以防止在 `CategoryDetail.Color` 上失败，如下所示：

```
Console.WriteLine($"Category [{c.Category}] is {c.CategoryDetail?.Color ?? "Not associated to any detail/color"}");
```

或者，你也可以直接从数据库中删除 *Appliances* 类别，或者同时删除该类别并添加代码。

完成修复后，你的代码将按预期工作。起始文件中已包含此修复。

### 任务 1：审查现有关系

在此任务中，你只需快速查看解决方案中现有的多对多关系。此示例的所有代码已按照第 5 章活动 5-2 任务 3 步骤 3（`Items` 和 `Players` 多对多关系）以及第 5 章活动 5-3 任务 2（`Items` 和 `Genres` 多对多关系）完成。



#### 步骤 1：回顾 `Item` 和 `Genre` 的多对多关系

`Item` 与 `Genre` 之间的关系是以传统方式创建的。这里创建了一个名为 `ItemGenre` 的新连接实体，并且每个实体（`Item` 和 `Genre`）都引用了 `ItemGenre` 的列表。默认情况下，这创建了一个多对多关系，其中 `Item` 可以与多个 `Genre` 关联，而 `Genre` 也可以与多个 `Item` 关联。

图 14-2 展示了这两个实体通过 `ItemGenre` 实体建立关系。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig2_HTML.jpg](img/491632_2_En_14_Fig2_HTML.jpg)

图 14-2  
`Item` 和 `Genre` 实体通过 `ItemGenre` 实体创建了多对多关系

拥有 `ItemGenre` 实体还允许添加与该实体关联的额外字段。虽然目前没有添加任何字段，但如果有需要，在连接实体 `ItemGenre` 中实现这一点是很容易的，如图 14-3 所示。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig3_HTML.jpg](img/491632_2_En_14_Fig3_HTML.jpg)

图 14-3  
展示了 `ItemGenre` 连接实体。以传统方式向该实体添加额外字段是很容易的

当然，该实体在数据库中拥有自己的表，如图 14-4 所示。提醒一下，数据注解 `[Table("ItemGenres")]` 被添加到了类中（见图 14-3），以确保表名被复数化为 `ItemGenres`。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig4_HTML.jpg](img/491632_2_En_14_Fig4_HTML.jpg)

图 14-4  
数据库中包含一个存储关系的 `ItemGenres` 表

所有这些内容在第 5 章中有更详细的介绍。这里的主要要点是，你仍然可以使用传统方法来创建多对多关系（并且你可能在某些场景下希望这样做）。采用这种方法，你可以在传统的代码优先方法中，通过数据注解完全控制连接实体。这种方法也无需通过 Fluent API 进行任何操作即可实现。

#### 步骤 2：回顾 `Item` 和 `Player` 的多对多关系

`Item` 与 `Player` 之间的关系是使用自 EFCore5 发布以来（并且在 EFCore6 中默认）可用的新隐式映射创建的。在这种关系中，`Item` 和 `Player` 直接引用另一个实体的列表。这种关系不是通过像 `ItemPlayer` 这样的连接实体创建的，而是通过各个实体中的关联直接创建的（见图 14-5）。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig5_HTML.jpg](img/491632_2_En_14_Fig5_HTML.jpg)

图 14-5  
`Item` 和 `Player` 的多对多关系是通过在其实体定义中包含另一个类型的直接列表来创建的

即使在 `InventoryModels` 项目中没有定义直接的连接实体，表仍然会被创建（见图 14-6），并且多对多关系仍然是可能的。这在 EFCore5 之前的 EFCore 中是不可能的，因为所有连接实体都必须像 `ItemGenre` 关系那样被显式定义。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig6_HTML.jpg](img/491632_2_En_14_Fig6_HTML.jpg)

图 14-6  
由于每种类型之间的直接映射以及 EFCore5 版本中实现的内部操作（因此在 EFCore6 中也可用），`ItemPlayers` 表在数据库中被定义

这里也有几点需要记住。这些列的原始名称是 `ItemsId` 和 `PlayersId`。此外，表名没有被复数化。实现这些的技术将在下面讨论，并在第 5 章中详细实现。

最后一点，由于没有预定义的实体，你通常不会在代码中引用连接实体，而你可能实际上会在代码中引用 `ItemGenre` 的列表。

### 任务 2：探索这种隐式映射

在第二个任务中，你将更深入地研究实体映射，以及它在 EFCore 中如何与具有跳过属性的多对多导航一起工作。



#### 步骤 1：修改程序以审查实体关系

要开始此活动，请打开主活动项目中的 `Program.cs` 文件。为简化起见，你可以随意注释掉所有方法调用。无论如何，请在 `Main` 方法中添加一个新的方法调用，调用名为 `ExploreManyToManyRelationships` 的方法，作为 using 语句中的异步调用，并将完整上下文传递给该方法，以便在此学习活动中直接使用，代码如下：

```
await ExploreManyToManyRelationships(db);
```

请参考图 14-7 以更清晰地理解。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig7_HTML.jpg](img/491632_2_En_14_Fig7_HTML.jpg)

图 14-7

此时 `Main` 方法中唯一活跃的调用是对一个新方法（尚未实现）的调用。

接下来，按如下方式将新方法添加到程序中：

```
private static async Task ExploreManyToManyRelationships(InventoryDbContext db)
{
var items = await db.Items.ToListAsync();
foreach (var item in items)
{
Console.WriteLine($"发现新物品: {item.Name}...");
foreach (var itemGenre in item.ItemGenres)
{
Console.WriteLine($"物品 {item.Name} 具有流派 {itemGenre.Genre.Name}");
}
foreach (var player in item.Players)
{
Console.WriteLine($"物品 {item.Name} 具有玩家 {player.Name}");
}
}
}
```

当然，由于 LINQ 查询中缺少 include 语句，即使你有一些数据，这也不会返回任何流派或玩家信息。

以传统方式执行连接需要一条包含多个 include 的语句。使用 EFCore5 以来的新方式进行连接，可以“跳过”include，这实际上被称为 `skipNavigation` 属性。

将代码修改为以下内容，以从数据库获取物品：

```
var items = await db.Items
.Include(x => x.Players)
.Include(x => x.ItemGenres).ThenInclude(x => x.Genre)
.Where(x => !x.IsDeleted && x.IsActive)
.ToListAsync();
```

请注意，`Player` 关联是直接检索的，但 `Genre` 关联需要通过 `ItemGenre` 关联使用 `ThenInclude` 才能获取。另外，还添加了一个子句，以防止拉取已删除或设置为非活跃的物品。

请注意，如果在此次运行中看不到 `Genres` 或 `Players` 的关联，很可能是因为你没有定义关联。请确保数据库中有 `Players` 和 `Genres`，并且已在连接表中按预期设置了链接。运行 `InventoryDataMigrator` 项目将处理玩家关联。

例如，我最初没有任何关联的流派，因此需要添加一些。如果需要添加，请使用以下附加代码和方法。首先，在 `Main` 方法中调用 `ExploreManyToManyRelationships` 之前，添加一个新的方法调用：

```
await EnsureItemsHaveGenres(db);
```

接下来，按如下方式在 `Program` 类中添加新方法，并确保设置最小和最大 ID 以映射到你的流派 ID（我的 ID 范围是 1–5）：

```
private static async Task EnsureItemsHaveGenres(InventoryDbContext db)
{
var items = await db.Items
.Include(x => x.ItemGenres).ThenInclude(x => x.Genre)
.Where(x => !x.IsDeleted && x.IsActive)
.ToListAsync();
var genres = await db.Genres
.Where(x => x.IsActive && !x.IsDeleted)
.ToListAsync();
foreach (var item in items)
{
await AssociateItemsAndGenres(genres, item);
}
await db.SaveChangesAsync();
}
```

这还将使用以下辅助方法进行关联，你也需要添加该方法：

```
private static async Task AssociateItemsAndGenres(List genres, Item item)
{
if (item.ItemGenres.Count > 0) return;
int minId = 1;
int maxId = 5;
int maxGCount = 3;
Random r = new Random();
var gCount = r.Next(1, maxGCount);
var used = string.Empty;
for (int i = 0; i < gCount; i++)
{
var ig = new ItemGenre();
var next = r.Next(minId, maxId);
while (used.Split("|").ToList().Contains(next.ToString()))
{
next = r.Next(minId, maxId);
}
used = string.Join(used, $"{next}|");
ig.GenreId = next;
ig.ItemId = item.Id;
item.ItemGenres.Add(ig);
}
}
```

最后，你现在应该会看到类似于图 14-8 所示的输出（请注意，我只调用了新方法，并清理了之前运行测试时存在的任何数据，由于随机性，你的输出极不可能与此完全相同）。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig8_HTML.jpg](img/491632_2_En_14_Fig8_HTML.jpg)

图 14-8

输出显示多对多关系按预期工作，并突出了传统方式与 EFCore5 跳过导航之间的差异。

打开 `InventoryDataMigrator` 项目中的 `BuildItems` 类文件。在该文件中，查看 `BuildItems` 方法，并注意 `Players` 是如何直接与 `Item` 关联的。

通过理解传统多对多映射与新的多对多导航属性（跳过导航）之间的差异，你现在已完全了解并能够处理每种类型。

#### 步骤 2：审查用于修改 `ItemPlayers` 表的模型构建器

在此步骤中，你将审查如何使用模型构建器来修改 `ItemPlayers` 表。如前所述，对于预定义的实体，可以通过向实体添加新字段来轻松修改 `ItemGenre` 实体。但是，如果你需要在 `ItemPlayers` 中执行此操作，这并没有帮助，而且除非你需要显式处理该实体，否则你可能不想去创建一个新的 `ItemPlayers` 实体。

同样如前所述以及在第 5 章中所述，`ItemPlayers` 表中的列使用了不理想的语法 `ItemsId` 和 `PlayersId`。这并非世界末日，但可能会给查询数据库的团队带来麻烦，所有查询都必须进行这种细微的修正。

即使使用自动跳过导航，你也可以使用模型构建器显式定义列。

在 `InventoryDbLibrary` 项目的 `InventoryDbContext` 文件中，在 `OnModelCreating` 方法中，你在第 5 章中添加了以下代码：

```
modelBuilder.Entity()
.HasMany(x => x.Players)
.WithMany(p => p.Items)
.UsingEntity>(
"ItemPlayers",
ip => ip.HasOne()
.WithMany()
.HasForeignKey("PlayerId")
.HasConstraintName("FK_ItemPlayer_Players_PlayerId")
.OnDelete(DeleteBehavior.Cascade),
ip => ip.HasOne()
.WithMany()
.HasForeignKey("ItemId")
.HasConstraintName("FK_PlayerItem_Items_ItemId")
.OnDelete(DeleteBehavior.ClientCascade)
);
```

通过添加此代码，你解决了表名和字段名的任何问题。添加该代码后，你创建并运行了一次迁移，以对数据库进行适当的更新。

### 活动 14-1 总结

在此活动中，你再次审视了贯穿全书构建的库存系统中的多对多关系。在此活动中，你了解了传统关系是如何建模的，了解这一点很有用，因为你很可能需要支持那些显式定义的旧关系。此外，你还了解了如何使用跳过导航，从而只需定义关系的左侧和右侧，而无需将连接表显式定义为实体或包含在 include 语句中。

最后，你通过更深入地研究 `OnModelCreating` 方法，并审查如何使用 Fluent API 显式定义跳过表关系，完成了此活动。



## 活动 14-2：筛选式包含

这个活动可能很短，但该功能是 `EFCore5` 中我最喜欢的新功能之一。过去，当你使用包含时，即使你不需要所有子集项，也必须全部拉取。等你拿到结果后，还得再过滤对象以满足系统需求。

从 `EFCore5` 开始，你现在可以在包含语句上进行筛选，在查询时而非查询后执行过滤。

然而，这些查询中存在一种会导致问题的场景，我在为这个活动构建示例时就遇到了。因此，你也会沿着这条路走一遍，这样你就能看到问题所在，并在将来遇到类似问题时有所警觉。

### 任务 0：准备工作

要完成此活动，你需要活动 14-1 结束时的文件版本，或者你在本书中一直使用的自己的文件。如果你想重新开始，请使用 `EFCore_Activity14-2_StarterFiles`。和往常一样，请查阅附录 A 以获取有关使用入门文件的更多信息。

### 任务 1：创建方法并设置筛选式包含查询

在第一个任务中，你将创建运行查询和执行筛选查询所需的代码。然后，你将查看底层的 T-SQL，以确保查询按预期工作，即使你没有得到预期的结果。你还将编写一个替代查询，让你看到获取数据的不同方法。

#### 步骤 1：创建新方法

在 `Program.cs` 文件的 `Main` 方法中，将调用活动 14-1 中两个方法的代码替换为以下代码：

```
await EnsureItemsHaveGenres(db);
//Activity 14-1 - 多对多导航属性
//await ExploreManyToManyRelationships(db);
//Activity 14-2 - 筛选式包含
await QueryWithFilteredIncludes(db);
```

方法调用就位后，在 `Program` 类中创建新方法，如下所示：

```
private static async Task QueryWithFilteredIncludes(InventoryDbContext db)
{
var nonFilteredItems = await db.Items.Include(x => x.Players).ToListAsync();
var allPlayers = new List();
foreach (var item in nonFilteredItems)
{
//Console.WriteLine($"物品: {item.Name}");
foreach (var player in item.Players)
{
//Console.WriteLine($"玩家: {player.Name}");
allPlayers.Add(player);
}
}
Console.WriteLine("未筛选的物品:");
allPlayers.ForEach(x => Console.WriteLine($"{x.Name}"));
Console.WriteLine(new string('*', 80));
Console.WriteLine(new string('*', 80));
//使用筛选式包含
var filteredItems = await db.Items
.Include(item => item.Players
.Where(player => player.Name.Contains("ar")))
.ToListAsync();
var filteredPlayers = new List();
foreach (var fi in filteredItems)
{
//Console.WriteLine($"物品: {fi.Name}");
foreach (var player in fi.Players)
{
//Console.WriteLine($"玩家: {player.Name}");
filteredPlayers.Add(player);
}
}
Console.WriteLine("筛选后的玩家");
filteredPlayers.ForEach(x => Console.WriteLine($"{x.Name}"));
}
```

运行该方法，看看会发生什么。你可能会看到类似于图 14-9 的结果。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig9_HTML.jpg](img/491632_2_En_14_Fig9_HTML.jpg)

图 14-9

筛选式包含已设置，但并未按此处所示工作，所有玩家名称都被列出

这个错误非常隐蔽，如果你不知道要查找什么，可能需要花些时间才能弄清楚。

#### 步骤 2：确认 T-SQL 正在工作

实际上，由 `EFCore5` 生成的 T-SQL 是正常工作的。这更令人困惑。T-SQL 怎么可能返回 null 而数据仍然显示呢？

为了证明这一点，打开 SSMS，连接到你的本地数据库，然后启动一个 SQL Server Profiler 会话。在使用筛选式包含的代码上设置一个断点。这是注释 `//使用筛选式包含` 后面的那一行。

再次运行程序，当命中断点时，清除探查器，然后执行该行代码并获取发送的 T-SQL 的结果。

查询执行后，选中它并将其复制到剪贴板，然后粘贴到 SSMS 的新查询中（参见图 14-10）。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig10_HTML.jpg](img/491632_2_En_14_Fig10_HTML.jpg)

图 14-10

查询被捕获为在 SQL Server Profiler 中执行的状态

为清晰起见，生成的 T-SQL 代码应类似于：

```
SELECT [i].[Id], [i].[CategoryId], [i].[CreatedByUserId], [i].[CreatedDate], [i].[CurrentOrFinalPrice], [i].[Description], [i].[IsActive], [i].[IsDeleted], [i].[IsOnSale], [i].[LastModifiedDate], [i].[LastModifiedUserId], [i].[Name], [i].[Notes], [i].[PurchasePrice], [i].[PurchasedDate], [i].[Quantity], [i].[SoldDate], [t].[ItemId], [t].[PlayerId], [t].[Id], [t].[CreatedByUserId], [t].[CreatedDate], [t].[Description], [t].[IsActive], [t].[IsDeleted], [t].[LastModifiedDate], [t].[LastModifiedUserId], [t].[Name]
FROM [Items] AS [i]
LEFT JOIN (
SELECT [i0].[ItemId], [i0].[PlayerId], [p].[Id], [p].[CreatedByUserId], [p].[CreatedDate], [p].[Description], [p].[IsActive], [p].[IsDeleted], [p].[LastModifiedDate], [p].[LastModifiedUserId], [p].[Name]
FROM [ItemPlayers] AS [i0]
INNER JOIN [Player] AS [p] ON [i0].[PlayerId] = [p].[Id]
WHERE [p].[Name] LIKE N'%ar%'
) AS [t] ON [i].[Id] = [t].[ItemId]
ORDER BY [i].[Id], [t].[ItemId], [t].[PlayerId], [t].[Id]
```

捕获查询后，针对你的本地数据库运行它，以确保查询生成了正确的数据（查看图 14-11）。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig11_HTML.jpg](img/491632_2_En_14_Fig11_HTML.jpg)

图 14-11

执行后的查询显示正在查询正确的数据，并且仅在匹配筛选条件时才填充物品玩家



#### 步骤 3：使用投影编写替代查询

作为补充说明，还有另一种方法可以获取这些数据，并确保只得到你想要的内容。一种高效且简单的数据获取方式是直接使用投影。

在 `QueryWithFilterIncludes` 方法中，`filteredPlayers` 输出之后，添加以下代码：

```
Console.WriteLine(new string('*', 80));
Console.WriteLine(new string('*', 80));
//使用投影
var selectedFilteredItems = await db.Items.AsNoTracking().Select(item => new
{
Id = item.Id,
Name = item.Name,
Players = item.Players.Where(player => player.Name.Contains("ar"))
.Select(player => new Player
{
Id = player.Id,
Name = player.Name
}).ToList()
}).ToListAsync();
var selectedFilteredPlayers = new List();
foreach (var fi in selectedFilteredItems)
{
//Console.WriteLine($"Item: {fi.Name}");
foreach (var player in fi.Players)
{
//Console.WriteLine($"Player: {player.Name}");
selectedFilteredPlayers.Add(player);
}
}
Console.WriteLine("选定的[投影]筛选项目");
selectedFilteredPlayers.ForEach(x => Console.WriteLine($"{x.Name}"));
```

添加这段新代码后，运行程序。此外，你可能希望捕获投影生成的 T-SQL，以查看它与 EF 生成的代码有何不同。你的输出应如图 14-12 所示。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig12_HTML.jpg](img/491632_2_En_14_Fig12_HTML.jpg)

**图 14-12** 投影版本中的输出按预期进行了筛选

如你所见，投影效果非常好（甚至可能比筛选包含更高效，尽管编写、使用和理解起来更复杂）。

此外，投影生成的 T-SQL 更直接，应该类似于以下内容：

```
SELECT [i].[Id], [i].[Name], [t].[Id], [t].[Name], [t].[ItemId], [t].[PlayerId]
FROM [Items] AS [i]
LEFT JOIN (
SELECT [p].[Id], [p].[Name], [i0].[ItemId], [i0].[PlayerId]
FROM [ItemPlayers] AS [i0]
INNER JOIN [Player] AS [p] ON [i0].[PlayerId] = [p].[Id]
WHERE [p].[Name] LIKE N'%ar%'
) AS [t] ON [i].[Id] = [t].[ItemId]
ORDER BY [i].[Id], [t].[ItemId], [t].[PlayerId], [t].[Id]
```

此外，运行代码会产生更简洁的数据结果（见图 14-13）。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig13_HTML.jpg](img/491632_2_En_14_Fig13_HTML.jpg)

**图 14-13** 显示了使用投影版本的查询和结果。这比筛选包含生成的 T-SQL 更简洁。此代码也能按预期工作，无需进一步修改代码。

### 任务 2：修复原始查询

在此任务中，你将进一步检查筛选包含的问题，并修复筛选包含，使其按预期工作。

#### 步骤 1：检查问题

当你开始处理筛选包含的问题时，可能会尝试多种方法。你可能会尝试将 EFCore 版本更新到最新，看看是否是版本问题。你也已经检查了实际生成的查询。显然，这是一个难以捉摸的问题。

进一步分析证明，在此代码中，筛选查询在某种程度上被忽略了。这应该会触发一个想法：客户端必须拥有所有数据，而筛选在这种情况下根本没有被使用。

花时间仔细查看文档会发现，有一条特定的警告语句正好涉及这个问题。

在 [`https://docs.microsoft.com/en-us/ef/core/querying/related-data/eager#filtered-include`](https://docs.microsoft.com/en-us/ef/core/querying/related-data/eager%2523filtered-include) 找到的警告语句指出：

> 对于跟踪查询，由于*导航修正*，筛选包含的结果可能出乎意料。之前已查询过并存储在更改跟踪器中的所有相关实体都将出现在筛选包含查询的结果中，即使它们不满足筛选条件。在这种情况下，考虑使用 `NoTracking` 查询或重新创建 `DbContext`。

#### 步骤 2：在查询中使用 `AsNoTracking`

正如官方文档中的警告所述，问题在于一旦数据在更改跟踪器中，它实际上就被存储了。由于示例首先拉取了所有数据，筛选包含不起作用也就不足为奇了。

为了使代码正常工作，通过更新前两个查询中的代码，添加简单的代码语句 `.AsNoTracking`。

将代码 `var nonFilteredItems = await db.Items.Include(x => x.Players).ToListAsync();` 更改为：

```
var nonFilteredItems = await db.Items.AsNoTracking().Include(x => x.Players).ToListAsync();
```

然后将代码：

```
//使用筛选包含
var filteredItems = await db.Items
.Include(item => item.Players
.Where(player => player.Name.Contains("ar")))
.ToListAsync();
```

更改为：

```
//使用筛选包含
var filteredItems = await db.Items.AsNoTracking()
.Include(item => item.Players
.Where(player => player.Name.Contains("ar")))
.ToListAsync();
```

添加此代码后，运行解决方案。你现在应该会看到筛选包含和投影都按预期显示了正确的结果（见图 14-14）。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig14_HTML.jpg](img/491632_2_En_14_Fig14_HTML.jpg)

**图 14-14** 一旦不再跟踪更改，筛选包含即可按预期工作

如果你愿意，可以比较它们的执行时间和读取次数，以查看效率差异（见图 14-15）。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig15_HTML.jpg](img/491632_2_En_14_Fig15_HTML.jpg)

**图 14-15** SQL Server Profiler 中显示了三个查询的性能

这里需要注意的一点是，即使使用了筛选包含，投影的性能仍然更好——至少对于这个查询而言。

## 活动 14-2 总结

在此活动中，你学习了如何使用*筛选包含*语句，根据包含操作期间使用的筛选条件来限制数据选择的结果。

在活动中，你还有机会看到在查询中应用 `AsNoTracking` 调用以使筛选包含正常工作是多么重要。

作为进一步的练习和理解，你还编写了另一个投影查询，以获取与筛选包含相同的结果。这使你能够选择性地分析三个查询中每一个的性能。



## 活动 14-3：拆分查询

当你的数据库在包含大量查询和用户的系统中被利用时，有时数据可能会被相当频繁地修改。因此，有时你需要使用事务来确保数据不会被乱序修改，或者在你的操作过程中，数据不会被系统的其他部分更改。

在 `EFCore` 的早期版本中，生成的所有查询都作为单个语句执行。这种执行模式的主要目的是确保查询的整个生命周期内数据的一致性。在执行过程中仅使用一个语句的问题是，每当查询包含 `include` 语句时，这种单查询执行的性能不如将查询拆分为多个查询来执行的效果好。

从 `EFCore5` 开始，这种性能增强已成为可能，并且对于使用 `include` 语句的查询，你的执行语句现在可以利用拆分查询执行功能。由于查询现在可以被拆分，你可以获得性能上的好处，但也可能会遇到数据不一致的情况，因为在查询执行期间数据可能会发生变化。

### 任务 0：开始

与之前的活动一样，如果你的代码是最新的，你可以继续使用之前活动中的代码，或者你也可以使用 `EFCore_Activity14-3_StarterFiles` 重新开始。一如既往，如果你选择使用入门文件，请按照附录 A 中的说明进行操作。

### 任务 1：创建查询

在第一个任务中，你将构建一个利用 `include` 语句的查询，并使用 SQL 查询分析器查看执行情况。

#### 步骤 1：创建查询

你之前编写的大多数查询都包含 `include`。你可以使用其中任何一个。为了演示，你将为此活动创建一个新的查询。

首先，在 `Program` 类的 `Main` 方法中注释掉活动 14-2 的代码 `await QueryWithFilteredIncludes(db)`，然后在 `Main` 方法中为活动 14-3 添加如下代码：

```
//Activity 14-3 - 拆分查询
await DemonstrateSplitQueries(db);
```

要创建新方法，请添加以下代码：

```
private static async Task DemonstrateSplitQueries(InventoryDbContext db)
{
var fullItemDetails = await db.Items
.Include(x => x.Players)
.Include(x => x.ItemGenres).ThenInclude(y => y.Genre)
.Include(x => x.Category)
.Where(x => x.IsActive && !x.IsDeleted)
.AsNoTracking().ToListAsync();
var outputItems = _mapper.Map>(fullItemDetails);
foreach (var item in outputItems)
{
Console.WriteLine($"新物品: {item}");
}
}
```

此输出不会显示流派信息或玩家信息，因此如果你想添加这些信息，可以随意进行调整或使用 `FullItemDto`（你需要为此添加映射）。这里的关键是创建带有连接的查询。

运行程序以查看结果，并确保查询按预期工作并被调用（请参阅图 14-16）。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig16_HTML.jpg](img/491632_2_En_14_Fig16_HTML.jpg)

图 14-16

程序按预期运行，并显示来自单个查询的结果

#### 步骤 2：查看分析器以查看执行情况

启动 SQL Server Profiler，然后再次运行程序。你可能希望在调用处设置断点，以确保可以清除分析器，以便在分析器中只运行你关注的查询。

运行程序应该与图 14-17 中显示的输出类似。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig17_HTML.jpg](img/491632_2_En_14_Fig17_HTML.jpg)

图 14-17

查询被执行并在 SQL Server Profiler 中显示

查看查询，发现执行了以下查询：

```
SELECT [i].[Id], [i].[CategoryId], [i].[CreatedByUserId], [i].[CreatedDate], [i].[CurrentOrFinalPrice], [i].[Description], [i].[IsActive], [i].[IsDeleted], [i].[IsOnSale], [i].[LastModifiedDate], [i].[LastModifiedUserId], [i].[Name], [i].[Notes], [i].[PurchasePrice], [i].[PurchasedDate], [i].[Quantity], [i].[SoldDate], [c].[Id], [c].[CreatedByUserId], [c].[CreatedDate], [c].[IsActive], [c].[IsDeleted], [c].[LastModifiedDate], [c].[LastModifiedUserId], [c].[Name], [t].[Id], [t].[CreatedByUserId], [t].[CreatedDate], [t].[Description], [t].[IsActive], [t].[IsDeleted], [t].[LastModifiedDate], [t].[LastModifiedUserId], [t].[Name], [t].[ItemId], [t].[PlayerId], [t0].[Id], [t0].[GenreId], [t0].[ItemId], [t0].[Id0], [t0].[CreatedByUserId], [t0].[CreatedDate], [t0].[IsActive], [t0].[IsDeleted], [t0].[LastModifiedDate], [t0].[LastModifiedUserId], [t0].[Name]
FROM [Items] AS [i]
LEFT JOIN [Categories] AS [c] ON [i].[CategoryId] = [c].[Id]
LEFT JOIN (
SELECT [p].[Id], [p].[CreatedByUserId], [p].[CreatedDate], [p].[Description], [p].[IsActive], [p].[IsDeleted], [p].[LastModifiedDate], [p].[LastModifiedUserId], [p].[Name], [i0].[ItemId], [i0].[PlayerId]
FROM [ItemPlayers] AS [i0]
INNER JOIN [Player] AS [p] ON [i0].[PlayerId] = [p].[Id]
) AS [t] ON [i].[Id] = [t].[ItemId]
LEFT JOIN (
SELECT [i1].[Id], [i1].[GenreId], [i1].[ItemId], [g].[Id] AS [Id0], [g].[CreatedByUserId], [g].[CreatedDate], [g].[IsActive], [g].[IsDeleted], [g].[LastModifiedDate], [g].[LastModifiedUserId], [g].[Name]
FROM [ItemGenres] AS [i1]
INNER JOIN [Genres] AS [g] ON [i1].[GenreId] = [g].[Id]
) AS [t0] ON [i].[Id] = [t0].[ItemId]
WHERE ([i].[IsActive] = CAST(1 AS bit)) AND ([i].[IsDeleted] = CAST(0 AS bit))
ORDER BY [i].[Id], [c].[Id], [t].[ItemId], [t].[PlayerId], [t].[Id], [t0].[Id], [t0].[Id0]
```

如你所见，这是一个相当复杂的查询。你可以通过使用投影来使查询更具体，这样就不会选择每个字段，但无论你如何执行，这个查询都是以一个语句运行的。

### 任务 2：使用新的拆分查询功能

在此任务中，你将修改查询以使用拆分查询功能，并查看输出以及通过 SQL Server Profiler 查看执行情况。



### 步骤 1：向查询添加 `AsSplitQuery`

修改你在上一个任务中创建的查询，在查询语法中简单调用 `AsSplitQuery`：

```
var fullItemDetails = await db.Items
.Include(x => x.Players)
.Include(x => x.ItemGenres).ThenInclude(y => y.Genre)
.Include(x => x.Category)
.Where(x => x.IsActive && !x.IsDeleted)
.AsSplitQuery()
.AsNoTracking().ToListAsync();
```

运行查询以验证你仍然得到相同的结果。检查输出，并查看 SQL Server Profiler，了解查询现在如何拆分为多个查询（参见图 14-18）。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig18_HTML.jpg](img/491632_2_En_14_Fig18_HTML.jpg)

**图 14-18**  
`AsSplitQuery` 命令将查询拆分为多次调用，而不是单次调用。

这些查询通过不同的联接进行分隔，这些联接用于将包含项纳入结果集。

第一个查询用于获取 `Categories`：

```
SELECT [i].[Id], [i].[CategoryId], [i].[CreatedByUserId], [i].[CreatedDate], [i].[CurrentOrFinalPrice], [i].[Description], [i].[IsActive], [i].[IsDeleted], [i].[IsOnSale], [i].[LastModifiedDate], [i].[LastModifiedUserId], [i].[Name], [i].[Notes], [i].[PurchasePrice], [i].[PurchasedDate], [i].[Quantity], [i].[SoldDate], [c].[Id], [c].[CreatedByUserId], [c].[CreatedDate], [c].[IsActive], [c].[IsDeleted], [c].[LastModifiedDate], [c].[LastModifiedUserId], [c].[Name]
FROM [Items] AS [i]
LEFT JOIN [Categories] AS [c] ON [i].[CategoryId] = [c].[Id]
WHERE ([i].[IsActive] = CAST(1 AS bit)) AND ([i].[IsDeleted] = CAST(0 AS bit))
ORDER BY [i].[Id], [c].[Id]
```

然后，`Items` 与 `Category` 结果联接，再与 `Player` 信息联接：

```
SELECT [t].[Id], [t].[CreatedByUserId], [t].[CreatedDate], [t].[Description], [t].[IsActive], [t].[IsDeleted], [t].[LastModifiedDate], [t].[LastModifiedUserId], [t].[Name], [i].[Id], [c].[Id]
FROM [Items] AS [i]
LEFT JOIN [Categories] AS [c] ON [i].[CategoryId] = [c].[Id]
INNER JOIN (
SELECT [i0].[ItemId], [p].[Id], [p].[CreatedByUserId], [p].[CreatedDate], [p].[Description], [p].[IsActive], [p].[IsDeleted], [p].[LastModifiedDate], [p].[LastModifiedUserId], [p].[Name]
FROM [ItemPlayers] AS [i0]
INNER JOIN [Player] AS [p] ON [i0].[PlayerId] = [p].[Id]
) AS [t] ON [i].[Id] = [t].[ItemId]
WHERE ([i].[IsActive] = CAST(1 AS bit)) AND ([i].[IsDeleted] = CAST(0 AS bit))
ORDER BY [i].[Id], [c].[Id]
```

最后，最后一个查询获取 `Genre` 结果：

```
SELECT [t].[Id], [t].[GenreId], [t].[ItemId], [t].[Id0], [t].[CreatedByUserId], [t].[CreatedDate], [t].[IsActive], [t].[IsDeleted], [t].[LastModifiedDate], [t].[LastModifiedUserId], [t].[Name], [i].[Id], [c].[Id]
FROM [Items] AS [i]
LEFT JOIN [Categories] AS [c] ON [i].[CategoryId] = [c].[Id]
INNER JOIN (
SELECT [i0].[Id], [i0].[GenreId], [i0].[ItemId], [g].[Id] AS [Id0], [g].[CreatedByUserId], [g].[CreatedDate], [g].[IsActive], [g].[IsDeleted], [g].[LastModifiedDate], [g].[LastModifiedUserId], [g].[Name]
FROM [ItemGenres] AS [i0]
INNER JOIN [Genres] AS [g] ON [i0].[GenreId] = [g].[Id]
) AS [t] ON [i].[Id] = [t].[ItemId]
WHERE ([i].[IsActive] = CAST(1 AS bit)) AND ([i].[IsDeleted] = CAST(0 AS bit))
ORDER BY [i].[Id], [c].[Id]
```

请注意，`Categories` 的联接在每个查询中都会发生，因为每个 `Item` 只有一个 `Category`，这不会在你的查询中产生大量开销。

### 步骤 2：使用事务确保结果的一致性

现在你已经拆分了数据查询，在多个用户同时操作你的数据的场景中，你可能会遇到 `Categories`、`Genres`、`Players` 甚至 `Items` 在查询之间发生变化的问题。这种不一致性可能会带来问题或导致不期望的结果。

为了使查询绝对安全，请使用可序列化事务，通过如下方式修改方法，将其包装在事务中：

```
using (var scope = new TransactionScope(TransactionScopeOption.Required
, new TransactionOptions { IsolationLevel = IsolationLevel.Serializable }
, TransactionScopeAsyncFlowOption.Enabled))
{
var fullItemDetails = await db.Items
.Include(x => x.Players)
.Include(x => x.ItemGenres).ThenInclude(y => y.Genre)
.Include(x => x.Category)
.Where(x => x.IsActive && !x.IsDeleted)
.AsSplitQuery()
.AsNoTracking().ToListAsync();
var outputItems = _mapper.Map>(fullItemDetails);
foreach (var item in outputItems)
{
Console.WriteLine($"新项目: {item}");
}
}
```

运行程序以确保结果仍然生成。同时请注意，要测试在某个拆分查询执行期间发生的数据值更改是极其困难的，因为你无法在拆分查询中间停止并更改某些内容，然后继续执行查询。

### 步骤 3：最后说明

关于拆分查询，有几点重要的最终说明需要牢记。

首先，使用拆分查询可能会提高效率，但也可能因为对数据库进行多次调用而降低效率，因此你需要根据解决方案决定哪种方式最佳。

其次，与 `AsNoTracking` 类似，你可以将 `AsSplitQuery` 设置为默认行为。为此，你需要将 `DBContext` 的 `OnConfiguring` 方法修改为 `UseQuerySplittingBehavior(QuerySplittingBehavior.SplitQuery)`。如果你使用了这个全局设置，那么在数据库查询中需要返回单个查询结果时，就必须显式调用 `AsSingleQuery`。

第三个问题与前面强调的一致性问题有关。使用拆分查询时，如果其他人在你的查询结果执行过程中修改了数据，你可能会遇到脏读，导致结果与数据库的当前状态不完全一致，因此你现在还应该将拆分查询包装在事务中，以确保数据完整性。

最后，使用拆分查询时，请记住，对数据库进行多次调用可能会损害应用程序性能。你不仅会进行更多直接数据库调用（而不是仅一次），而且在其余查询完成时，你还会将每个查询存储在应用程序内存中，这可能会给执行环境增加开销或负载。

## 活动 14-3 总结

在此活动中，你学习了如何使用拆分查询来更改包含 Include 或投影的查询的行为，以利用新的 `AsSplitQuery` 调用。通过这样做，你能够看到原始查询在 SQL Server Profiler 中仅执行一次数据库调用，而拆分查询则增加了多次数据库调用，将每个查询拆分为仅获取部分数据结果。

拆分查询增加了对数据库的多次往返，并且还需要使用事务来确保多次数据库调用期间的数据完整性。

尽管你没有显式实现，但你还了解了如何将上下文设置为始终使用拆分查询作为默认执行模式，以及这样做将需要调用 `AsSingleQuery` 才能恢复到活动开始时显示的原始功能。

最终，你可以在解决方案合适时选择使用此拆分查询功能。

## 活动 14-4：使用 `DBCommandInterceptor` 进行简单日志记录和跟踪查询

自 EFCore5 起可用的另一个备受赞誉的新功能是简单日志记录，它具有改进的诊断能力。`DBCommandInterceptor` 自 EFCore3.1 以来就已存在。然而，在此处的日志记录活动中，使用拦截器绝对值得一提。



### 任务 0：准备工作

本活动紧接活动 14-3 结束之处。如果你按顺序完成活动，可以直接使用已有的文件；否则，请获取 `EFCore_Activity14-4_StarterFiles` 中的文件，并用于本活动。一如既往，如果选择使用起始文件，请查阅附录 A 了解相关操作说明。

### 任务 1：添加一个用于演示的方法，然后添加日志记录

在此任务中，你将创建另一个方法，用于演示 EFCore5 新增的若干日志记录功能。然后，你将使用新的 `LogTo` 方法来展示使用 EFCore 写入日志是多么简单。

#### 步骤 1：创建一个新方法

开始本活动时，请在 `Program.cs` 文件的 `Main` 方法中注释掉之前活动中所有对方法的调用（保留对 `EnsureItemsHaveGenres` 的调用不注释）。注释掉其他调用后，为活动 14-4 添加以下代码：

```
//Activity 14-4 - 简单日志记录
await DemonstrateSimpleLogging(db);
```

要创建新方法，请添加以下代码：

```
private static async Task DemonstrateSimpleLogging(InventoryDbContext db)
{
var fullItemDetails = await db.Items
.Include(x => x.Players)
.Include(x => x.ItemGenres).ThenInclude(y => y.Genre)
.Include(x => x.Category)
.Where(x => x.IsActive && !x.IsDeleted)
.AsNoTracking().ToListAsync();
var outputItems = _mapper.Map>(fullItemDetails);
foreach (var item in outputItems)
{
Console.WriteLine($"新物品: {item}");
}
}
```

运行代码以确保其按预期工作。输出应与活动 14-3 任务 1 步骤 1 中图 14-16 所示相同。

#### 步骤 2：使用 `LogTo` 调用添加简单日志记录

实现上述查询后，导航到 `EFCore_DBLibrary` 项目中 `InventoryDbContext.cs` 文件内重写的 `OnConfiguring` 方法。

在 `OnConfiguring` 方法中，在 `if(!optionsBuilder.IsConfigured)` 代码块之后，于方法末尾添加一个简单的调用，如下所示：

```
optionsBuilder.LogTo(Console.WriteLine);
```

添加新代码后，再次运行项目以查看日志输出（请参阅图 14-19）。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig19_HTML.jpg](img/491632_2_En_14_Fig19_HTML.jpg)

图 14-19

`LogTo` 方法被添加到 `OnConfiguring` 方法中的 `optionsBuilder` 上。完成此设置后，运行程序时也会包含详细的日志消息，如图所示。

请注意，日志不仅包含与 `connections`、`datareaders` 和 `context` 相关的内容，还包含已执行 SQL 命令的完整输出。

#### 步骤 3：将日志记录到文件

你可以使用日志记录实现多种不同的输出。你可以将其输出到 `Debug` 控制台，而不是常规输出。你也可以利用输出并将其推送到你选择的日志记录器。

在此任务中，你只需将输出写入一个平面文件，以了解如何将日志记录迁移到其他位置，因为将日志推送到控制台并不是一个很好的用例。

请确保你的机器上有一个文件夹，例如 `C:\Data`，并且无论你在此处选择哪个输出文件夹，都要确保将以下代码映射到该根文件夹（即 `C:\Data\`）。

此外，如果你希望确保即使文件夹不存在程序也能执行，可以创建幂等的目录检查和创建操作，但为简单起见，这超出了本活动的范围。

在 `InventoryDbContext` 文件顶部，添加以下私有变量：

```
private string _logFilePath = $@"C:\Data\{Environment.MachineName}_{DateTime.Now.Ticks}_efcore_logs.txt";
private readonly StreamWriter _logger;
```

添加上述代码后，在两个构造函数中都添加以下代码行：

```
_logger = new StreamWriter(_logFilePath, append: true);
```

请注意，这样做可能会破坏 ASP.Net MVC 项目等解决方案中的脚手架功能，因此如果你在解决方案中使用脚手架，则需要仔细检查以确保脚手架仍然有效。

由于文件需要与上下文的生命周期共存，并且需要在上下文被释放时关闭文件，请在 `InventoryDbContext` 文件末尾添加以下代码：

```
public override void Dispose()
{
base.Dispose();
_logger.Dispose();
}
public override async ValueTask DisposeAsync()
{
await base.DisposeAsync();
await _logger.DisposeAsync();
}
```

这可能需要你引入 using 语句 `using System.Threading.Tasks`。

最后，完成上述代码后，在 `OnConfiguring` 方法中做一个简单的更改，将输出定向到日志记录器而不是控制台：

```
optionsBuilder.LogTo(_logger.WriteLine);
```

现在运行程序，查看结果是否如预期般清晰，然后浏览到你为日志记录选择的根文件夹，查看为应用程序执行而创建的包含日志信息的文本文件（请参阅图 14-20）。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig20_HTML.jpg](img/491632_2_En_14_Fig20_HTML.jpg)

图 14-20

现在，每次执行应用程序时，输出都会按预期记录到文件中。

### 任务 2：使用 `ToQueryString` 输出

在此任务中，你将利用 EFCore5 中可用的 `ToQueryString` 功能，了解一种快速简便的方法来查看将为特定查询执行的 SQL 查询。

在上一任务中，你运行的代码将上下文中的所有内容记录到输出，然后将其移入日志文件。这是为整个项目设置详细日志记录的一种极其简单的方法。

但是，如果你只想查看查询呢？在上一活动（活动 14-4）中，你学习了如何使用 SQL Server Profiler 查看拆分查询的输出。



#### 步骤 1：利用新的 `ToQueryString` 功能

在此任务中，你将在控制台中看到查询的单次查询和拆分查询。

与上一个任务类似，你首先为包含（Include）操作运行一个单次查询。

在 `DemonstrateSimpleLogging` 方法中，在调用获取 `var fullItemDetails` 之前，将以下代码添加到方法的开头：

```
var queryToExecute = db.Items.Include(x => x.Players)
.Include(x => x.ItemGenres).ThenInclude(y => y.Genre)
.Include(x => x.Category)
.Where(x => x.IsActive && !x.IsDeleted)
.AsNoTracking().ToQueryString();Console.WriteLine("Single Query:");
Console.WriteLine(queryToExecute);
```

运行程序以查看输出（参见图 14-21）。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig21_HTML.jpg](img/491632_2_En_14_Fig21_HTML.jpg)

**图 14-21**

查询被捕获，并如预期般在控制台中显示输出。

最后，注释掉 `DemonstrateSimpleLogging` 方法中的所有内容，然后在方法末尾添加以下代码：

```
Console.WriteLine("Split Query:");
var queriesToExecute = db.Items.Include(x => x.Players)
.Include(x => x.ItemGenres).ThenInclude(y => y.Genre)
.Include(x => x.Category)
.Where(x => x.IsActive && !x.IsDeleted)
.AsNoTracking().AsSplitQuery().ToQueryString();
Console.WriteLine(queriesToExecute);
```

再次运行程序，直接在控制台中查看拆分查询的输出（回顾图 14-22）。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig22_HTML.jpg](img/491632_2_En_14_Fig22_HTML.jpg)

**图 14-22**

拆分查询仅在控制台中显示第一个查询，并附带一条消息说明其他查询未显示。

由于 EFCore 和拆分查询的默认操作，仅显示第一个查询。要查看所有查询，你需要使用 SQL Server Profiler 或类似工具。如果你检查最近一次执行创建的日志文件（其中包含上次运行时的数据库活动日志），你会发现结果中不包含完整的查询。

图 14-23 包含了日志文件的文本，以验证所有拆分查询并未被活动第一部分中的 `SimpleLogging` 解决方案记录。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig23_HTML.png](img/491632_2_En_14_Fig23_HTML.png)

**图 14-23**

显示了上次使用 `AsSplitQuery` 运行时的日志文件，以验证日志并未捕获到之前活动中使用 SQL Server Profiler 看到的全部独立查询。

### 任务 3：实现 `DBCommandInterceptor` 以记录慢查询

活动 14-4 的最后一个任务实际上是我自己刚学到的东西。我想再次感谢 Dave Callan 在 LinkedIn 上关于此主题的精彩文章，并感谢他允许我与大家分享。

整体实现需要根据你的具体情况进行一些调整，但总体思路与 Dave 文章中所展示的相同。

以下是 Dave 原始文章的截图（如图 14-24 所示）。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig24_HTML.jpg](img/491632_2_En_14_Fig24_HTML.jpg)

**图 14-24**

Dave Callan 在 LinkedIn 上的原始文章，重点介绍了如何使用 `DBCommandInterceptor` 记录长时间运行的 SQL 查询。

#### 步骤 1：实现继承 `DBCommandInterceptor` 的类

要在你的解决方案中实现此代码，首先在 `EFCore_DBLibrary` 项目中添加一个名为 `LogSQLQueriesInterceptor.cs` 的类文件。如图 14-24 所示，继承自 `DBCommandInterceptor`。由于你的实现是在异步调用中，你需要重写 `ReaderExecutedAsync` 方法，而不是 Dave 原始文章中的 `ReaderExecuted` 方法。

因此，使用以下代码块来实现必要的代码以完成该类文件（可根据需要/要求自由修改路径和阈值）：

```
public class LogSQLQueriesInterceptor : DbCommandInterceptor
{
private int _longRunningQueryThreshold = 500;
private string _logQueriesFilePath = $@"C:\Data\{Environment.MachineName}_longQueries.txt";
public override ValueTask ReaderExecutedAsync(DbCommand command, CommandExecutedEventData eventData
, DbDataReader result, CancellationToken cancellationToken = default(CancellationToken))
{
if (eventData.Duration.TotalMilliseconds >= _longRunningQueryThreshold)
{
File.AppendAllText(_logQueriesFilePath
, $"{command.CommandText} MS: {eventData.Duration.TotalMilliseconds}" +
$"{Environment.NewLine}{Environment.NewLine}");
}
return base.ReaderExecutedAsync(command, eventData, result, cancellationToken);
}
}
```

#### 步骤 2：在 `Program` 类中注册 `DBCommandInterceptor`

返回 `EFCore_Activity1404` 项目，打开 `Program.cs` 文件。在 `Program.cs` 文件中，找到 `BuildOptions` 方法，然后在 `_optionsBuilder.UseSqlServer(…)` 代码行下方添加一行代码，如下所示：

```
_optionsBuilder.AddInterceptors(new LogSQLQueriesInterceptor());
```

#### 步骤 3：运行程序以查看新的拦截器日志

运行程序，然后检查你的目标文件夹，看看是否有任何日志被记录。

假设没有记录任何日志，请取消注释活动中其他方法的调用，以确保能命中一些运行时间较长的查询。接下来，将 `LogSQLQueriesInterceptor` 中的阈值修改为 10 毫秒。

在写入日志的那行代码上设置一个断点，然后再次执行程序。你现在应该会看到代码被命中了几次。如果你没有看到任何断点被命中，你可能需要清理解决方案并重试，因为某些数据可能已被缓存（回顾图 14-25）。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig25_HTML.jpg](img/491632_2_En_14_Fig25_HTML.jpg)

**图 14-25**

`LogSQLQueriesInterceptor` 已执行，并将记录任何运行时间超过指定阈值的查询。

最终的文件输出将类似于图 14-26 所示。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig26_HTML.jpg](img/491632_2_En_14_Fig26_HTML.jpg)

**图 14-26**

日志文件已创建，并且长时间运行的查询已按预期记录。

不要忘记将阈值设置回一个更合理的时间，例如最初的 500 毫秒。

## 活动 14-4 总结

在本活动中，你学习了如何利用 EFCore5 中新增的简单日志记录功能。你首先将日志输出到控制台，然后构建了一个更健壮的解决方案，将日志输出到平面文件。在你的生产解决方案中，你可以将此功能提升到更高层次。

接着，你学习了新的 `ToQueryString` 调用，它允许你获取正在创建的任何查询所生成的 SQL。这对于调试目的非常有用，可以验证你的查询及其效率，而无需使用 SQL Server Profiler。

然后，你回顾了 `ToQueryString` 在撰写本文时存在的一个限制，即该方法在拆分查询中仅显示第一个查询，而不是显示生成的每个查询。

最后，本活动以使用自定义类重写 `DBCommandInterceptor` 来记录解决方案中的慢查询作为结束。



