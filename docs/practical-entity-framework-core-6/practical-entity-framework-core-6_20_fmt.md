# 活动 14-6：每种类型一张表 (TPT) 继承映射

在第 14 章的最后一个活动中，你将学习 EFCore5 中存在的新的*每种类型一张表*功能。

每种类型一张表正如其名，但为了确保你理解其含义，这里做一个快速概述。

根据 `InventoryDbContext` 中当前的编程方式，Items 整体上具有 `Categories`，例如 `Movie`、`Book` 和 `Game`。这可能是正确的实现，因为它们都具有基本特征。然而，添加 `Players` 则有些棘手。游戏的 `Player` 是玩游戏的人，还是创建 `Game` 的某个实体？此外，书籍的 `Player` 是 `Author`，而不是 `Player`，而电影中的人通常被称为 `Actors`，而不是 `Players`。

在过去，你可以使用继承，将 `Player` 作为基类，然后定义特定类型的玩家——例如 `Author`、`Actor`、`Company` 等。这些类型中的每一个都是一个继承自 `Player` 的类，然后存储在 `Players` 表中。将创建一个包含所有类型所需所有字段的数据库表。

这种每种类型一张层次结构的操作可能会导致出现诸如 `Author` 的 `FirstName` 和 `LastName` 字段，可能还有 `Actor` 的类似字段，以及 `Company` 的 `StockSymbol` 和 `City` 字段。然后你还会得到一个名为 `Discriminator` 的字段，它本质上存储了该行对象的类型。

针对 `Players` 表需要获取 `Actor` 类型的查询可以使用 `SELECT * FROM Players where Discriminator = 'Actor'`。

此外，这种每种类型一张层次结构的设置会导致一个包含大量空字段的表，因为并非所有类型都相同，并且并非每一行都需要每个字段。

在 TPT 操作中，每个继承的类型都会获得一个新表，作为与基表的一对一关系。你不会得到一个包含大量空字段和鉴别器的 `Players` 表，而是得到基础的 `Players` 表，然后你可以进一步在针对每个继承类创建的表（例如 `Person` ➤ `Actor`、`Person` ➤ `Author` 和 `Publisher`）中定义玩家属性。

## 任务 0：准备工作

开始之前，本活动假设你的代码已完成活动 14-5 末尾的状态。与往常一样，你可以继续使用自己正在处理的文件，也可以从 `EFCore_Activity14-6_StarterFiles` 开始。

此外，在项目启动并运行后，请确保除 `EnsureItemsHaveGenres` 之外的所有方法调用都已注释掉。配置正确后，运行程序应仅输出 *Program Complete* 语句。

本活动将使用一个脚本来迁移数据。如果你使用的是自己的文件版本，则需要获取该脚本的副本。脚本文件名为 `MigratePlayers.v0.sql`，位于 `EFCore_Activity14-6_StarterFiles` 项目的 `EFCore_DbLibrary` 项目下的 `Migrations` ➤ `Scripts` ➤ `CustomScripts` 文件夹中。

## 任务 1：创建继承层次结构

在此任务中，你将添加额外的类型，以进一步将玩家定义为 `Person` 或 `Company`。每种类型都将拥有一些独特的属性进行跟踪。

### 步骤 1：添加继承结构

首先，在 `InventoryModels` 项目中，创建两个继承自 `Player` 的类，分别命名为 `Person` 和 `Company`。

在 `InventoryModelsConstants` 文件中，添加以下常量：

```csharp
public const int MAX_STOCKSYMBOL_LENGTH = 10;
public const int MAX_COMPANYNAME_LENGTH = 150;
public const int MAX_CITY_LENGTH = 50;
public const int MAX_FIRSTNAME_LENGTH = 50;
public const int MAX_LASTNAME_LENGTH = 50;
```

然后，在 `Person` 类中实现以下代码：

```csharp
[Table("People")]
public class Person : Player
{
    [StringLength(InventoryModelsConstants.MAX_FIRSTNAME_LENGTH)]
    public string FirstName { get; set; }
    [StringLength(InventoryModelsConstants.MAX_LASTNAME_LENGTH)]
    public string LastName { get; set; }
    public override string Name => $"{FirstName} {LastName}";
}
```

请注意，你会收到一个错误，提示无法重写继承的成员 `Player.Name`。要解决此问题，请打开 `Player` 类，并在 `Name` 属性中添加 `virtual` 关键字：

```csharp
public virtual string Name { get; set; }
```

接下来，在 `Company` 类中实现以下代码：

```csharp
[Table("Companies")]
public class Company : Player
{
    [StringLength(InventoryModelsConstants.MAX_COMPANYNAME_LENGTH)]
    public string CompanyName { get; set; }
    [StringLength(InventoryModelsConstants.MAX_STOCKSYMBOL_LENGTH)]
    public string StockSymbol { get; set; }
    [StringLength(InventoryModelsConstants.MAX_CITY_LENGTH)]
    public string City { get; set; }
    public override string Name => $"{CompanyName} - {StockSymbol}";
}
```

为了确保这些类型被添加到迁移中，请在 `EFCore_DbLibrary` 项目中找到 `InventoryDbContext`，并添加以下 `DbSet` 属性：

```csharp
public DbSet<Company> Companies { get; set; }
public DbSet<Person> People { get; set; }
```

### 步骤 2：创建迁移并更新数据库

新的层次结构就绪后，使用命令 `add-migration create-tpt-hierarchy-player-person-company` 添加一个新的迁移。请确保在 PMC 中选中 `EFCore_DbLibrary` 项目。

这里最重要的一点是，你必须包含表属性才能使其正常工作。此处使用表属性是合理的，因为 `Person` 的复数形式是 `People`，而 `Company` 的复数形式是 `Companies`。但如果你有另一个名为 `Organization` 的表类型，其复数形式很容易变成 `Organizations`，那该怎么办？如果你没有显式命名表，EFCore 将无法识别你正在尝试进行 TPT 映射，并且你会收到一个关于缺少鉴别器的错误（参见图 14-29，我特意没有将 `Person` 映射到表以生成该错误）。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig29_HTML.jpg](img/491632_2_En_14_Fig29_HTML.jpg)

图 14-29

如果你尝试创建迁移时实体没有显式命名表，则会收到一个关于缺少鉴别器的错误，如图所示。

添加迁移后，检查它，你将看到基础表以及 TPT 表，这些 TPT 表与基础表 `Player` 具有一对一的 foreign key 关系（请参阅图 14-30）。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig30_HTML.jpg](img/491632_2_En_14_Fig30_HTML.jpg)

图 14-30

迁移将生成表，并按照预期使用 foreign key id 映射回基础表。这创建了正确的 TPT 关系，其中 `Person` 和 `Company` 都只是更具体的玩家类型。

检查迁移并确认无误后，运行 `update-database` 命令以应用更改。

如果你正在使用 GIT 仓库跟踪代码，现在是一个提交更改的好时机。

## 任务 2：移动数据

### 步骤 1：创建新脚本以迁移现有数据

目前，`InventoryDataMigrator` 项目中的 `BuildItems` 类构建了 `Items` 数据，并且是幂等的。由于你已经有了数据，你需要编写一个脚本，使数据能够分别作为 `People` 或 `Companies` 表中的 `Person` 或 `Company` 工作，并绑定回 `Players` 表。

如果你不想通过脚本执行此操作，也可以使用代码完成，但由于 Id 和跟踪冲突，你可能需要清除现有数据并修改迁移器项目，以将数据作为特定类型进行种子设定。本活动将使用脚本选项。

首先，使用命令 `add-migration migrate-players-to-people-and-companies` 添加一个新的空白迁移。这将生成一个空白迁移。生成迁移后，将以下代码添加到 `Up` 方法中：

```
migrationBuilder.SqlResource("EFCore_DBLibrary.Migrations.Scripts.CustomScripts.MigratePlayers.v0.sql");
```

然后将以下代码添加到 `Down` 方法中：

```
migrationBuilder.Sql("DELETE FROM Companies; DELETE FROM People;");
```

你还需要在文件顶部添加 using 语句 `using EFCore_DbLibrary.Migrations.Scripts;`。

由于脚本很长，脚本副本已放置在起始项目的迁移正确文件夹中，并且该文件已设置为嵌入式资源。如果你使用的是自己的文件，请找到起始文件的项目并下载该项目以获取脚本副本，然后将脚本放置在相应的文件夹中。

无论采用哪种方式，请确保该脚本在项目中设置为嵌入式资源（参见图 14-31）。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig31_HTML.jpg](img/491632_2_En_14_Fig31_HTML.jpg)

图 14-31 确保脚本设置为嵌入式资源。

确认数据脚本已作为嵌入式资源就位并且迁移已就位后，通过在 PMC 中执行 `update-database` 命令来运行脚本。

运行命令后，使用 SSMS 确保 `People` 和 `Companies` 表中有数据（请参阅图 14-32）。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig32_HTML.jpg](img/491632_2_En_14_Fig32_HTML.jpg)

图 14-32 迁移将执行脚本以更新 `People` 和 `Companies` 的 TPT 表。

### 步骤 2：在代码中使用新的 TPT 表

现在数据已创建完毕，您应运行几个快速调用来确保数据按预期工作。

再次注意，主活动文件中 `Program` 类的 `Main` 方法中的代码已被设置为不执行其他代码。在 `Main` 方法中，添加一个对名为 `ShowPlayerTPTData` 的新方法的调用，代码如下：

```
//Activity 14-6 - TPT data
await ShowPlayerTPTData(db);
```

然后按如下方式添加该方法：

```
private static async Task ShowPlayerTPTData(InventoryDbContext db)
{
    var items = await db.Items.Include(x => x.Players).ToListAsync();
    if (items != null && items.Any())
    {
        foreach (var item in items)
        {
            var players = item.Players;
            if (players == null || !players.Any()) continue;
            Console.WriteLine($"New Item with players: {item.Name}: ");
            foreach (var player in players)
            {
                if (player is Person)
                {
                    var p = player as Person;
                    Console.WriteLine($"{p.LastName}, {p.FirstName} -- {p.Name}");
                }
                else if (player is Company)
                {
                    var c = player as Company;
                    Console.WriteLine($"{c.CompanyName} - {c.City} -- {c.Name}");
                }
                else
                {
                    Console.WriteLine($"Player only: {player.Name}");
                }
            }
        }
    }
}
```

代码就位后，运行程序。您应该会看到类似于图 14-33 所示的结果。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig33_HTML.jpg](img/491632_2_En_14_Fig33_HTML.jpg)

图 14-33 TPT 数据运行良好，只需包含基类型，即可按类型获取完整数据。

## Activity 14-6 总结

在此活动中，您学习了 EFCore5 现在如何允许您使用每种类型一张表（TPT）的层次结构。虽然刚开始可能有点棘手，但您已经看到，通过使用 C# 内置的继承，您可以轻松地将类型放置到位，从而将实体数据跨表分离，而不是使用鉴别器列。

通过使用这种 TPT 层次结构而不是传统的每种层次结构一张表（TPH）方法，您可以看到数据更加精简，并且易于与正确的类型关联。

## 章节总结

在本章中，您了解了 EFCore5 中存在的一些在 EFCore5 发布之前不存在的新功能。虽然并未涵盖 EFCore5 的所有新功能，但您现在已经通过传统和新方法完成了与 EFCore 的协作。默认情况下，EFCore5 中提供的任何功能在 EFCore6 中也可用。

将这些信息应用于未来，您将能够在解决方案中使用最佳选项，无论是传统方法还是新方法。

### 重要要点

完成本章后，您应掌握以下内容：

*   多对多导航属性
*   筛选包含
*   拆分查询
*   简单日志记录
*   数据库命令拦截器
*   灵活的实体映射
*   每种类型一张表的继承映射

### 结语

通过本章，您已经看到了 EFCore 在健壮数据库解决方案中的实际应用，并且看到了 EFCore5 中发布的一些功能如何应用于该解决方案。本书的最后一章将总结下一版本（即与 .Net 6 一起发布的 EFCore6）中将推出的内容。