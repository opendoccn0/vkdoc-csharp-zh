# 活动 15-1：新属性

了解新功能最简单的方法之一，就是查看 `Unicode` 和 `Precision` 的新属性，然后深入了解一下 `EntityTypeConfiguration` 属性。在本活动中，你将快速了解这三个新属性。

## 任务 0：准备工作

首先，获取 `EFCore_Activity15-1_StarterFiles` 文件，然后运行前面提到的步骤，为活动准备好项目。

## 任务 1：使用 Precision 属性

在此任务中，你将了解使用 EFCore6 设置数据库列精度和小数位数的两种不同方法。

### 步骤 1：注意 update-database 警告

当你首次获取入门文件并运行 `update-database` 命令时，你会注意到两个字段上出现如下警告：`没有为实体类型 'Item' 上的 decimal 属性 'CurrentOrFinalPrice' 指定存储类型。如果值超出默认精度和小数位数，这会导致值被静默截断。请在 'OnModelCreating' 中使用 'HasColumnType' 显式指定可容纳所有值的 SQL Server 列类型，使用 'HasPrecision' 指定精度和小数位数，或使用 'HasConversion' 配置值转换器。`

`PurchasePrice` 字段也会重复出现相同的警告。

请注意，警告直接告诉你`使用 HasPrecision 指定精度和小数位数，或使用 HasConversion 配置值转换器`（参见图 15-1）。

![../images/491632_2_En_15_Chapter/491632_2_En_15_Fig1_HTML.jpg](img/491632_2_En_15_Fig1_HTML.jpg)

图 15-1

首次运行 `update-database` 时，会因未使用精度而发出警告，并提示可能产生截断的副作用。

有几种方法可以消除此错误。但在修复此问题之前，你需要回滚创建 `Item` 实体和审计架构的迁移。为此，请运行以下命令：

```
update-database -migration 20210606183054_initial-migration
```

运行该命令后，你将能够应用更改来解决问题，并重新应用迁移。

### 步骤 2：使用 Fluent API 修复精度和小数位数

在 EFCore6 之前，解决此问题的一种方法是使用 Fluent API 设置精度。在此步骤中，你将使用 Fluent API 设置 `CurrentOrFinalPrice` 列的精度和小数位数。

这很容易实现：转到 `EFCore_DBLibrary` 项目中的 `InventoryDbContext`。在 `OnConfiguring` 方法之后、`SaveChanges` 方法之前，将以下代码添加到上下文中：

```
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Item>()
        .Property(x => x.CurrentOrFinalPrice)
        .HasPrecision(18, 2);
}
```

这将把精度和小数位数设置为 18, 2，如果你长期使用 SQL 数据库，这是 decimal 类型的一个常见设置。如果你愿意，也可以使用较小的精度值。

现在不要运行迁移。另外请注意，如果你正在查看最终的解决方案文件，由于本活动任务 2 中的更改，此代码在最终文件中将被注释掉。当然，在目前这个阶段，你不应该注释掉这段代码。

### 步骤 3：使用新的 Precision 属性修复精度和小数位数

修复精度和小数位数的第二种方法是使用 EFCore6 中新增的 `Precision` 属性。在此步骤中，你将使用这个新属性来修复 `PurchasePrice` 列的精度警告。

导航到 `InventoryModels` 项目中的 `Item.cs` 类文件。找到 `public decimal? PurchasePrice { get; set; }` 这行代码，并将其替换为以下两行代码（放在该行代码上方），以使用新的 `Precision` 属性修饰该属性：

```
[Precision(18, 2)]
public decimal? PurchasePrice { get; set; }
```

不幸的是，这段代码目前还不能工作。如果你尝试使用建议的修复方法，解决方案将是安装 `MathNet.Numerics` 包，但这不是正确的包（如图 15-2 所示）。

![../images/491632_2_En_15_Chapter/491632_2_En_15_Fig2_HTML.jpg](img/491632_2_En_15_Fig2_HTML.jpg)

图 15-2

当前的建议中没有包含让这个新属性正常工作的正确方法。

要解决此问题，你需要在解决方案中添加对 `Microsoft.EntityFrameworkCore` 的引用。你可以使用 `管理解决方案的 NuGet 包` 对话框来执行此操作，或者一个简单的方法是将以下代码行添加到你的 `InventoryModels.csproj` 项目文件中：

请注意，我使用的是架构 6.0.0-*，因为我使用的是预览版本，并且希望获取最新版本的代码。你的版本号可能不同，但只要第一个数字是 6，就没有问题。

你也可以只添加此代码，然后使用解决方案的“管理 NuGet 包管理器”来查看是否有任何可用的更新。

保存项目文件，然后你将能够在 `Item.cs` 类文件中添加一条 `using Microsoft.EntityFramework` 语句，如图 15-3 所示。

![../images/491632_2_En_15_Chapter/491632_2_En_15_Fig3_HTML.jpg](img/491632_2_En_15_Fig3_HTML.jpg)

图 15-3

一旦 `EntityFrameworkCore` 的 NuGet 包加载到项目中，你就可以添加正确的 using 语句来利用 `Precision` 属性。

### 步骤 4：生成项目并运行 update-database 命令

在完成两个精度问题的修复后，确保已将当前迁移回滚到 `initial-migration`，以便重新应用创建 items 表的迁移，然后在 PMC 中运行 `update-database` 命令来执行 `create-items-table-and-audit-schema` 迁移。请注意，这次执行 `update-database` 命令时，不再生成关于这两个字段精度和小数位数的警告（参见图 15-4）。

![../images/491632_2_En_15_Chapter/491632_2_En_15_Fig4_HTML.jpg](img/491632_2_En_15_Fig4_HTML.jpg)

图 15-4

项目已更新，应用迁移时不再有关于精度和小数位数的警告。

请注意，运行这些迁移后，已按预期生成了具有相应精度的数据库和列（为清晰起见，请查看图 15-5）。

![../images/491632_2_En_15_Chapter/491632_2_En_15_Fig5_HTML.jpg](img/491632_2_En_15_Fig5_HTML.jpg)

图 15-5

由于第一个任务中的更改，数据库已生成，并且列具有预期的精度。

最后要注意的一点是，由于数据库字段之前已创建为 `decimal(18, 2)`，正如你在迁移本身中看到的那样，不需要新的迁移，你只是简单地告诉系统你期望使用已定义的精确精度和小数位数。如果你更改了精度或小数位数，则可能需要创建一个新的迁移来同时影响数据库中的数据结构更改。

## 任务 2：利用 EntityTypeConfigurationAttribute

在活动 15-1 的第二个任务中，你将利用 `EntityTypeConfigurationAttribute`，了解如何将使用 Fluent API 的实体配置移动到其自己的类中，而不是放在 `DbContext` 或 `OnModelCreating` 中。

### 步骤 1：再次回滚数据库

为了给迁移一个全新的开始，请再次使用以下命令将数据库回滚到初始迁移：

```
update-database -migration 20210606183054_initial-migration
```

如果你没有关闭项目，很可能只需在 PMC 中使用向上箭头键即可重新调出此命令。

### 步骤 2：使用新的 `EntityTypeConfigurationAttribute` 将 Fluent API 精度声明移出 `DbContext`

在此步骤中，你将通过实现一个新类来包含信息，从而重新设计使用 Fluent API 的精度和小数位数修正，转而使用新的 `EntityTypeConfigurationAttribute`。我认为一旦你看到这一点，你就会明白这种方法在现实世界中是多么有用，因为它能够让你的上下文文件保持更整洁，同时还能将实体代码和配置细节保留在同一个项目中。

首先，导航到 `EFCore_DBLibrary` 项目中的 `InventoryDbContext` 文件。在该文件中，找到你在上一个任务中实现的 `OnModelCreating` 方法的代码。删除为 `Item` 实体设置精度的代码（请注意，为了在最终文件中清晰起见，我将仅注释掉此代码，但你不再需要它，因此可以将其删除）。

### 步骤 3：在 `InventoryModels` 项目中添加一个名为 `ItemConfiguration` 的新类文件，并在新类中实现 `IEntityTypeConfiguration<Item>`

要完成此步骤，请导航到 `InventoryModels` 项目，并添加一个名为 `ItemConfiguration.cs` 的新类文件来创建新的配置类。将类的代码设置为以下代码块：

```csharp
public class ItemConfiguration : IEntityTypeConfiguration
{
    public void Configure(EntityTypeBuilder builder)
    {
        //此处为配置代码...
    }
}
```

请注意，此代码正在创建类并为 `Item` 类型实现 `IEntityTypeConfiguration` 接口。你需要将 using 语句 `using Microsoft.EntityFrameworkCore` 和 `using Microsoft.EntityFrameworkCore.Metadata.Builders` 添加到文件中。

放置好该代码后，将 `Configure` 方法代码替换为以下代码，以便为 `Item` 实体上的 `CurrentOrFinalPrice` 列设置精度：

```csharp
public void Configure(EntityTypeBuilder builder)
{
    builder
        .Property(x => x.CurrentOrFinalPrice)
        .HasPrecision(18, 2);
}
```

要完成此操作，你还需要告知 `Item` 类利用此配置。打开 `Item.cs` 文件，并将以下声明添加到 `Item` 类的顶部：

```csharp
[EntityTypeConfiguration(typeof(ItemConfiguration))]
```

以前，另一种实现方式是在 `OnModelCreating` 中注册它，但这仍然使实现与 `DbContext` 紧密耦合。通过这种新方法，你可以在任何 `DbContext` 中使用带有适当配置的模型，而无需在 `OnModelCreating` 方法中注册它。图 15-6 清晰地展示了 `Item` 类中的实现。

![../images/491632_2_En_15_Chapter/491632_2_En_15_Fig6_HTML.jpg](img/491632_2_En_15_Fig6_HTML.jpg)

**图 15-6** 在 `Item` 类上使用 `EntityTypeConfiguration` 属性来注册 `ItemConfiguration` 实现

### 步骤 4：运行 `update-database` 命令以查看最终结果

在新的 `EntityTypeConfiguration` 就位后，确保你已删除 `InventoryManagerDb1501` 数据库，然后再次运行 `update-database` 命令。

操作将再次按预期完成，不会出现关于精度或小数位数的警告。至此，你已成功将配置从 `DbContext` 移入 `ItemConfiguration` 类。

## 任务 3：使用新的 Unicode 属性

对于活动 15-1 的最后一个任务，你将了解如何为实体中的属性利用新的 Unicode 属性。同样，有两种方法可以实现这一点。传统方法是使用 Fluent API，新方法是使用 Unicode 属性。

### 步骤 1：向 `Item` 类添加四个新属性

为了创建一个示例，你首先要向 `Item` 类添加四个新列。导航到 `InventoryModels` 项目中的 `Item.cs` 文件，并将以下代码添加到 `Item` 类中：

```csharp
[StringLength(50)]
public string nonUnicodeValueFluentAPI { get; set; }
[StringLength(50)]
public string nonUnicodeValueAttribute { get; set; }
[StringLength(50)]
public string UnicodeValueFluentAPI { get; set; }
[StringLength(50)]
public string UnicodeValueAttribute { get; set; }
```

由于新属性上使用了 `StringLength` 属性，你需要添加 using 语句 `using System.ComponentModel.DataAnnotations`。

### 步骤 2：创建 FluentAPI Unicode 映射实现

在此步骤中，你将通过在配置中正确设置两个属性，将它们分别设置为 Unicode 或非 Unicode 字段（你将利用上一个任务中构建的 `ItemConfiguration` 来完成此操作）。

导航到 `ItemConfiguration` 类，并添加以下代码，按预期将属性构建为 Unicode 或非 Unicode：

```csharp
builder
    .Property(x => x.nonUnicodeValueFluentAPI)
    .IsUnicode(false);
builder
    .Property(x => x.UnicodeValueFluentAPI)
    .IsUnicode(true);
```

希望这里的代码足够清晰，你可以看到它应该如何工作：将一个属性设置为 Unicode，另一个属性设置为非 Unicode。

暂时不要运行任何迁移命令。

### 步骤 3：使用新的 Unicode 属性映射另外两个属性

返回到 `Item` 类，并使用以下属性更新 `nonUnicodeValueAttribute` 属性：`[Unicode(false)]`。

在 `UnicodeValueAttribute` 属性上方，使用属性 `[Unicode(true)]`。

为清晰起见，现在应使用以下代码声明这四个新字段：

```csharp
[StringLength(50)]
public string nonUnicodeValueFluentAPI { get; set; }
[StringLength(50)]
[Unicode(false)]
public string nonUnicodeValueAttribute { get; set; }
[StringLength(50)]
public string UnicodeValueFluentAPI { get; set; }
[StringLength(50)]
[Unicode(true)]
public string UnicodeValueAttribute { get; set; }
```

### 步骤 4：添加新的迁移并更新数据库

要查看如何在代码中使用 Fluent API 和新的 Unicode 属性，请运行命令 `add-migration adding-properties-unicode-attribute`。

检查生成的迁移，确保创建 Unicode 和非 Unicode 字段的两种方法都按预期工作（图 15-7 显示了预期的迁移 `Up` 方法）。

![../images/491632_2_En_15_Chapter/491632_2_En_15_Fig7_HTML.jpg](img/491632_2_En_15_Fig7_HTML.jpg)

**图 15-7** 迁移已生成，两种方法（通过 Fluent API 声明或通过新的 Unicode 属性）均有效

运行 `update-database` 命令，并在 SSMS 中检查数据库，确保字段按预期生成（见图 15-8）。

![../images/491632_2_En_15_Chapter/491632_2_En_15_Fig8_HTML.jpg](img/491632_2_En_15_Fig8_HTML.jpg)

**图 15-8** 列按预期在数据库中生成，包含两个 Unicode 列和两个非 Unicode 列