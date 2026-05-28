# 活动 15-2：文本处理和搜索方式的变化、空值或空白转换为 SQL、稀疏列、可为空引用类型以及新的随机函数

本活动将涵盖一些彼此密切相关但又相当独立的新变化。我没有创建多个单独的活动，而是选择将它们整合在一起，因为它们耗时较短，并且主要涉及在列中搜索或使用文本的方式，包括空值或空白如何转换为 SQL。

## 任务 0：准备工作

首先，获取 `EFCore_Activity15-2_StarterFiles`，然后运行前面提到的步骤，为活动准备好项目。

有几点快速说明：为了使本活动更健壮，并能够使用一些新功能，该项目包含了第一个活动中的所有内容，并新增了一个 `Category` 实体。`Items` 关联一个 `Category`，而 `Categories` 可以关联多个 `Items`。所有这些关系信息都是通过常规的虚拟属性和在 `Item` 和 `Category` 各自的 `EntityTypeConfigurations` 中的 Fluent API 配置来定义的。

## 任务 1：改进的自由文本搜索

在第一个任务中，你将探索 EFCore6 如何增强你使用 `Contains` 搜索文本的能力。

### 步骤 1：确保已安装全文搜索

除非你当前已在数据库上安装了全文搜索功能，否则此第一个任务将无法工作。如果不确定，请右键单击 `Items` 表。如果 `Full-Text index` 呈灰色显示，则很可能你尚未安装。要安装它，请使用自定义安装重新运行 SQL Server 安装程序，然后在出现提示时，选择 `update an existing installation`。选择你的安装，然后确保在数据库引擎服务下选中“全文和语义提取搜索”（参见图 15-9）。

![../images/491632_2_En_15_Chapter/491632_2_En_15_Fig9_HTML.jpg](img/491632_2_En_15_Fig9_HTML.jpg)

图 15-9

你需要启用“全文和语义提取搜索”才能完成本活动的任务 1

请注意，启用此功能可能需要一些时间。此外，如果你在安装此功能时已打开 SSMS，则需要重新连接到数据库，甚至可能需要重启 SSMS。

### 步骤 2：使用传统方法按类别名称搜索项目

要开始本活动，首先要做的是通过使用 `Category` 的某个属性来检查传统的 `Items` 搜索方式。

导航到 `EFCore_Activity1502` 项目中的 `Program.cs` 文件，并在 `Main` 方法中调用 `ListInventory` 之后，添加一个对新方法 `FindItemsByCategory` 的方法调用。

然后在 `Program` 类中的某处添加以下代码来创建 `FindItemsByCategory` 方法：

```csharp
private static void FindItemsByCategory()
{
    Console.WriteLine("请输入用于按类别搜索项目的筛选条件（例如 'Blue' 或 'Digital'）：");
    var filter = Console.ReadLine();
    if (string.IsNullOrWhiteSpace(filter))
    {
        Console.WriteLine("未提供筛选条件。正在退出。");
        return;
    }
    using (var db = new InventoryDbContext(_optionsBuilder.Options))
    {
        var filteredItems = db.Items
            .AsNoTracking()
            .Select(x => new
            {
                ItemName = x.Name,
                Category = x.Category,
                CategoryName = x.Category.Name,
                CategoryColor = x.Category.Color,
                CategoryColorValue = x.Category.ColorValue
            })
            .Where(x => x.CategoryName.Contains(filter)
                || x.CategoryColor.Contains(filter)
                || x.CategoryColorValue.Contains(filter))
            .OrderBy(x => x.ItemName).ToList();
        filteredItems.ForEach(x => Console.WriteLine($"新项目: {x.ItemName} " +
            $"具有类别 {x.CategoryName} " +
            $"颜色为 {x.CategoryColor}"));
    }
}
```

运行程序，你应该能得到类似于图 15-10 所示的结果。

![../images/491632_2_En_15_Chapter/491632_2_En_15_Fig10_HTML.jpg](img/491632_2_En_15_Fig10_HTML.jpg)

图 15-10

在传统查询中使用 `contains` 方法，筛选条件按预期工作

这种传统方法按预期工作。但是，请注意，你必须在查询的 `Where` 子句中显式定义要搜索的 `Category` 实体的所有属性。

### 步骤 3：利用 EFCore6 中改进的自由文本搜索

为了了解新的 `EF.Functions.Contains` 操作如何工作，你需要创建一个不映射到导航属性的新值类型属性。由于 `Category` 是 `Item` 上的导航属性，因此你不能使用 Fluent API 将其映射为属性。

因此，在 `InventoryModels` 项目中，为新的 `AdditionalProperty` 类添加一个名为 `AdditionalProperty.cs` 的新类文件，该类将作为 JSON 存储在数据库中，而不是作为映射到表的完整实体。

在新的 `AdditionalProperty` 类中，添加以下代码：

```csharp
public class AdditionalProperty
{
    public string Name { get; set; }
    public string Value { get; set; }
}
```

然后返回到 `Item` 类，并使用如下新属性映射这个新类：

```csharp
public List<AdditionalProperty> AdditionalProperties { get; set; }
```

不要忘记添加 using 语句 `using System.Collections.Generic`。

为了利用这个新属性的 JSON 映射，返回到 `InventoryModels` 项目中的 `ItemConfiguration` 类，以进一步定义如何在 Fluent API 中映射此属性。

在 `ItemConfiguration` 中，添加以下代码：

```csharp
builder
    .Property(i => i.AdditionalProperties)
    .HasConversion(ap => JsonSerializer.Serialize(ap, null),
        ap => JsonSerializer.Deserialize<List<AdditionalProperty>>(ap, null),
        new ValueComparer<List<AdditionalProperty>>(
            (c1, c2) => c1.SequenceEqual(c2),
            c => c.Aggregate(0, (a, v) => HashCode.Combine(a, v.GetHashCode())),
            c => c.ToList()));
```

此代码需要向类中添加多个 using 语句。确保你的 `ItemConfiguration` 类在文件顶部包含以下所有 using 语句：

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.ChangeTracking;
using Microsoft.EntityFrameworkCore.Metadata.Builders;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text.Json;
```

### 步骤 4：添加迁移以影响对 `Items` 表的更改

现在你已经为 `Item` 类创建了一个新属性，你需要添加一个迁移来存储数据。

使用命令 `add-migration add-additional-properties-to-Item` 创建一个新的迁移。该迁移应该很简单，看起来应该如图 15-11 所示。

![../images/491632_2_En_15_Chapter/491632_2_En_15_Fig11_HTML.jpg](img/491632_2_En_15_Fig11_HTML.jpg)

图 15-11

该迁移包含了 `AdditionalProperties` 的新列，并以 `nvarchar(max)` 类型存储。

审查完迁移后，运行 `update-database` 命令。

### 步骤 5：创建执行搜索的代码

现在你已经有了数据结构，可以将附加属性以 JSON 格式存储在数据库的单个列中，接下来需要添加数据，然后利用这些附加属性。

首先，回到 `EFCore_Activity1502` 项目中的 `Program.cs` 文件，然后在 `Main` 方法中添加一个新的方法调用 `FindItemsByAdditionalProperty`。注释掉对 `FindItemsByCategory` 的调用，以便更容易查看输出。

接下来，添加以下代码，在 `Program` 类中定义新方法：

```
private static void FindItemsByAdditionalProperty()
{
Console.WriteLine("请输入用于按附加属性搜索项目的筛选条件：");
var filter = Console.ReadLine();
if (string.IsNullOrWhiteSpace(filter))
{
Console.WriteLine("未提供筛选条件。退出。");
return;
}
using (var db = new InventoryDbContext(_optionsBuilder.Options))
{
var filteredItems = db.Items
.AsNoTracking()
.Select(x => new
{
ItemName = x.Name,
AdditionalProperties = x.AdditionalProperties
})
.Where(i => EF.Functions.Contains(i.AdditionalProperties, filter))
.OrderBy(x => x.ItemName).ToList();
foreach (var item in filteredItems)
{
Console.WriteLine($"新项目：{item.ItemName}");
item.AdditionalProperties.ForEach(ap => Console.WriteLine($"AP：{ap.Name} | {ap.Value}"));
}
}
}
```

为了完成初始代码更改，添加以下方法来生成几个附加属性列表：

```
private static List GenerateAdditionalProperties(int modifier)
{
if (modifier % 2 == 0)
{
return new List() {
new AdditionalProperty() { Name = "Genre", Value="Sci/Fi"},
new AdditionalProperty() { Name = "Rating", Value="PG"},
new AdditionalProperty() { Name = "RottenTomatoes", Value="68/45"},
};
}
else
{
return new List() {
new AdditionalProperty() { Name = "Genre", Value="Action"},
new AdditionalProperty() { Name = "Rating", Value="R"},
new AdditionalProperty() { Name = "RottenTomatoes", Value="92/71"},
};
}
}
```

最后，在 `EnsureItem` 方法中 `CategoryId` 下方的新 `Item` 声明中添加一行代码：

```
AdditionalProperties = GenerateAdditionalProperties(r.Next(0, 99))
```

运行程序看看会发生什么。你认为这会成功吗？如果你的回答是“否”，那么你是正确的（除非你已经在 `Items` 表上定义了全文索引）。在没有全文索引的情况下运行当前代码会产生错误，如图 15-12 所示。

![`../images/491632_2_En_15_Chapter/491632_2_En_15_Fig12_HTML.png`](img/491632_2_En_15_Fig12_HTML.png)

图 15-12

`Items` 表尚未设置全文索引，因此在执行期间会显示错误。

### 步骤 5：在 `Items` 表上创建全文索引

打开 SSMS 并连接到你的数据库（如果尚未连接）。右键单击 `Items` 表，然后选择 `全文索引` ➤ `定义全文索引`。

使用向导为 `Items` 表创建全文索引。当提示选择表列时，选择 `AdditionalProperties` 字段，并且不要选择 `统计语义`，因为使用该选项需要额外配置，并且对于此活动来说并非必要。自动跟踪更改。如果你有现有目录，请选择它。如果没有，请创建一个新目录并将其设置为默认目录。保留索引文件组和全文非索引字表的默认选择。跳过填充计划。审查设置并单击“完成”。为清晰起见，请查看图 15-13。

![`../images/491632_2_En_15_Chapter/491632_2_En_15_Fig13_HTML.jpg`](img/491632_2_En_15_Fig13_HTML.jpg)

图 15-13

显示了全文索引向导的最后一页，以帮助清晰了解预期配置。

向导完成后，再次运行程序。这次你应该可以毫无问题地搜索附加属性字段（示例结果见图 15-14）。

![`../images/491632_2_En_15_Chapter/491632_2_En_15_Fig14_HTML.jpg`](img/491632_2_En_15_Fig14_HTML.jpg)

图 15-14

有了全文索引，就可以成功利用 `EF.Functions.Contains` 函数来搜索 JSON 列的文本，而无需指定特定属性。

`提醒：` 由于结果的伪随机性，你的输出可能会略有不同。

### 任务 2：审查 `string.Concat` 的升级

在此活动中，你将运行一个简单查询，以展示 `string.Concat` 不再像以前版本的 EFCore 那样仅限于两个参数。

#### 步骤 1：添加方法

对于第一步，回到 `EFCore_Activity1502` 项目的 `Program` 类中的 `Main` 方法。添加一个名为 `StringConcatWithMultipleArguments` 的新方法的调用。由于此输出会很长，请注释掉你对 `ListInventory`、`FindItemsByCategory` 和 `FindItemsByAdditionalProperty` 的其他调用。

接下来，在 `Program` 类中的某处添加方法代码，如下所示：

```
private static void StringConcatWithMultipleArguments()
{
using (var db = new InventoryDbContext(_optionsBuilder.Options))
{
//过去，你只能连接两个
var result = db.Items
.AsNoTracking()
.Select(x => new
{
ItemName = x.Name,
ItemDetail = string.Concat("项目：", x.Name
, " 描述：", x.Description
, " 备注：", x.Notes),
Category = x.Category,
CategoryDetail = string.Concat("类别：", x.Category.Name
, " 颜色：", x.Category.Color
, " 值：", x.Category.ColorValue)
})
.OrderBy(x => x.ItemName).ToList();
result.ForEach(x => Console.WriteLine($"{x.ItemDetail} | {x.CategoryDetail}"));
}
}
```

#### 步骤 2：运行程序查看结果

代码就位后，运行程序以查看在 EFCore6 中允许使用超过两个参数时 `string.Concat` 的结果（查看图 15-15）。

![`../images/491632_2_En_15_Chapter/491632_2_En_15_Fig15_HTML.png`](img/491632_2_En_15_Fig15_HTML.png)

图 15-15

`string.Concat` 方法现在可以在 EFCore6 中利用超过两个参数。

### 任务 3：审查 `EF.Functions.Random` 的使用

在此任务中，你将检查 `EF.Functions.Random`，以返回一个介于 0 和 1 之间的伪随机数。

#### 步骤 1：添加新方法来审查 `EF.Functions.Random`

回到 `Program` 类中的 `Main` 方法。注释掉对 `StringConcatWithMultipleArguments` 方法的调用，并添加一个名为 `EFFunctionsRandom` 的新方法。

在 `Program` 类中的某处添加方法代码，如下所示：

```csharp
private static void EFFunctionsRandom()
{
    using (var db = new InventoryDbContext(_optionsBuilder.Options))
    {
        var items = db.Items.AsNoTracking()
            .Where(i => i.PurchasePrice >= (decimal)(EF.Functions.Random() * 33) + 1)
            .ToList();
        items.ForEach(x => Console.WriteLine($"{x.Name} | {x.PurchasePrice}"));
    }
}
```

接下来，在 `EnsureItem` 方法中的 `AdditionalProperties` 之后，向 `Item` 声明添加以下代码行：

```csharp
PurchasePrice = r.Next(4, 33)
```

### 步骤 2：多次运行程序以查看结果

代码就绪后，多次运行程序以查看不同的结果。这些结果应与图 15-16 所示类似。

![../images/491632_2_En_15_Chapter/491632_2_En_15_Fig16_HTML.jpg](img/491632_2_En_15_Fig16_HTML.jpg)

图 15-16

`EF.Functions.Random` 可用于根据伪随机数的返回值获取结果。

## 任务 4：审查针对 `IsNullOrWhiteSpace` 改进的 SQL Server 翻译

本任务展示了 EFCore6 现在如何处理 `IsNullOrWhiteSpace` 以优化查询执行。

### 步骤 1：创建新方法

对于这第一个任务，返回到 `Program` 类的 `Main` 方法。注释掉对 `EFFunctionsRandom` 的调用，并添加一个对名为 `IsNullOrWhiteSpaceReview` 的方法的新调用。

在 `Program` 类中的某处添加 `IsNullOrWhiteSpaceReview` 方法的代码，如下所示：

```csharp
private static void IsNullOrWhiteSpaceReview()
{
    using (var db = new InventoryDbContext(_optionsBuilder.Options))
    {
        var items = db.Items.AsNoTracking()
            .Where(i => string.IsNullOrWhiteSpace(i.Description)
                || string.IsNullOrWhiteSpace(i.Notes))
            .ToList();
        items.ForEach(x => Console.WriteLine($"{x.Name} | has null or whitespace in description or notes"));
    }
}
```

分析器的输出应与图 15-17 所示类似。

![../images/491632_2_En_15_Chapter/491632_2_En_15_Fig17_HTML.jpg](img/491632_2_En_15_Fig17_HTML.jpg)

图 15-17

SQL Server Profiler 揭示了已优化 `IsNullOrWhiteSpace` 查询的输出。

在过去，`Where` 子句会执行诸如 `LTRIM(RTRIM([i].[Description])) = N""` 之类的操作，而不是简单的 `[i].[Description] = N""`。

### 步骤 2：在 SQL Server Profiler 中审查 SQL 输出

使用 SSMS 为 SQL Server Profiler 开启一个新会话。在分析器会话运行后，运行程序并审查查询输出。

## 任务 5：支持稀疏列

如果你在阅读本章之前已经学习过本书，那么你已经看到了与`每个类型一个表 (TPT)`与`每个层次结构一个表 (TPH)`相关的更改（有关更多信息，请回顾活动 14-6）。

在本任务中，你将看到 EFCore6 如何在 TPH 实现中针对稀疏列优化数据库。

简而言之，区别在于 TPT 实现会为每个从基类型继承的类创建一个表。在 TPH 实现中，只使用一个表，并添加一个列来区分具体类型。在 TPT 中，列可以精确映射到正在存储的类型。在 TPH 中，由于表跨越多个类型的通用性质，最终会有许多列无法获取数据。

### 步骤 1：实现 TPH 模型类

开始这个最终任务的第一个步骤，在 `InventoryModels` 项目中创建一个名为 `Player.cs` 的新类文件。然后添加两个实现类 `Person.cs` 和 `Company.cs`。

使用以下代码定义 `Player.cs` 类：

```csharp
public class Player : FullAuditModel
{
    [Required]
    [StringLength(50)]
    public virtual string Name { get; set; }
    [StringLength(500)]
    public string Description { get; set; }
    public virtual List<Item> Items { get; set; } = new List<Item>();
}
```

如下定义 `Person.cs` 类：

```csharp
public class Person : Player
{
    [StringLength(50)]
    public string FirstName { get; set; }
    [StringLength(250)]
    public string LastName { get; set; }
    public override string Name => $"{FirstName} {LastName}";
}
```

如下实现 `Company.cs` 文件：

```csharp
public class Company : Player
{
    [StringLength(150)]
    public string CompanyName { get; set; }
    [StringLength(10)]
    public string StockSymbol { get; set; }
    [StringLength(50)]
    public string City { get; set; }
    public override string Name => $"{CompanyName} - {StockSymbol}";
}
```

为了在 `Players` 和 `Items` 之间创建多对多关系，还需要将以下内容添加到 `Item` 类中：

```csharp
public virtual List<Player> Players { get; set; }
```

### 步骤 2：将新实体添加到 `DbContext`

有多种注册实体的方法。使用 `DbSet<T>` 方法是最简单的，但如果你更喜欢使用 Fluent API，也可以在 `OnModelCreating` 中注册每个实体。

在 `InventoryDbContext` 中，在声明 `DbSet<Category>` 的行之后添加以下三行：

```csharp
public DbSet<Player> Players { get; set; }
public DbSet<Person> People { get; set; }
public DbSet<Company> Companies { get; set; }
```

声明就绪后，运行命令 `add-migration create-tph-players-person-company`。生成的迁移应创建 `Players` 表，并在 `Items` 和 `Players` 之间创建一个联接表。主要需要注意的是添加到 `Players` 表中的额外列 `Discriminator`，以及诸如 `StockSymbol`、`FirstName` 和 `LastName` 等列，这些列特定于子类型，但都包含在表中。

但是，还要注意，当前没有列被标记为稀疏。运行命令 `remove-migration` 以删除生成的迁移。

### 步骤 3：将 `StockSymbol` 标记为稀疏

为了展示稀疏列支持，你只需告诉系统将股票代码标记为稀疏列。这有点刻意，但足以说明问题。

导航到 `EFCore_DBLibrary` 项目中的 `InventoryDbContext`。将以下代码行添加到 `OnModelCreating` 方法中：

```csharp
modelBuilder.Entity<Company>().Property(x => x.StockSymbol).IsSparse();
```

请注意，在撰写本文时，你不能在 `EntityTypeConfiguration` 中使用 `IsSparse`，这就是为什么在此处将其放在 `OnModelCreating` 方法中。

### 步骤 4：重新生成迁移

返回到 PMC 并再次运行 `add-migration` 命令：

```
add-migration create-tph-players-person-company
```

你应该能够使用上箭头键轻松恢复此命令。

请注意，这次迁移已创建，并且 `StockSymbol` 列带有一个特殊注释 `SqlServer:Sparse` 创建（见图 15-18）。

![../images/491632_2_En_15_Chapter/491632_2_En_15_Fig18_HTML.jpg](img/491632_2_En_15_Fig18_HTML.jpg)

图 15-18

`SqlServer:Sparse` 注释按预期添加到了 `StockSymbol` 字段。

将该字段标记为 `Sparse` 后，运行 `update-database` 命令。

通过让数据库知道此字段是一个不常被利用的字段，数据库可以进一步优化此表，因为预计该列对于大多数行来说都将是 null。

## 活动 15-2 总结

这个活动相当密集，但发现了许多 `EFCore6` 中新增的优秀功能。你学到的第一件事是自由文本搜索方面的改进。这确实需要你可能更新服务器安装以包含创建全文索引的能力。一旦所有设置就绪，你就能看到如何通过定义列以及使用 Fluent API 告诉系统如何序列化和反序列化列文本，轻松搜索加载了 JSON 数据的列。

然后，你学习了一些简单的功能，例如向 `string.Concat` 函数发送两个以上参数的升级能力、在 `EF.Functions.Random` 中使用伪随机数生成器，以及 `string.IsNullOrWhiteSpace` 翻译成 SQL 的效率改进。该活动最后研究了表中对稀疏列的新增支持，这在 TPH 实现中尤其有用，因为在这种实现中，一个或多个字段对于大多数行来说可能预期为 null。

## 章节总结

在本章中，你了解了即将随 `EFCore6` 推出的一些新功能。这里列出的功能和增强列表并非详尽无遗。此外，由于该框架仍在开发中，所提及的功能完全有可能不会在新框架的第一个版本中实现，并可能被推迟到 `EFCore` 的下一个版本。

希望通过本书，你已提升了使用 Entity Framework 的整体技能，并期待下一个版本。同时，希望你能根据解决方案的实际需求，利用本章提到的部分或全部功能。

### 重要要点

既然你已经了解了 `EFCore6` 即将带来的一些功能，你应该能够运用所学技能，在 `EFCore5`、`6` 及更高版本中实现可靠的解决方案。

### 结语

我希望你和我一样享受阅读和实践本书的过程。唉，终于要结束了。

不过，我们共度的时光不必就此结束。请随时通过 LinkedIn 或 Twitter 与我联系。我很乐意倾听你的故事，并了解本书如何帮助你解决日常工作。

祝你在开发事业中一切顺利。愿你的生活充满平和、喜悦与富足。