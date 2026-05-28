# 活动 14-5：灵活实体映射

本活动承接活动 14-4 的内容。在本活动中，你将探讨在代码中利用 `FullItemDetailDtos` 视图的另一种方式。通过使用 `灵活实体映射`，你将能够为函数或视图获取预期的结果，甚至可以直接从内联查询中映射出结果。

## 任务 0：准备工作

与所有其他活动一样，请继续使用上一个活动结束时的文件，或者获取 `EFCore_Activity14-5_StarterFiles` 文件。一如既往，请参考附录 A 了解有关使用入门文件的更多信息。

## 任务 1：使用灵活实体映射检索视图结果

在此任务中，你将使用灵活实体映射来创建一个映射，以利用 `vwFullItemDetails` 视图的结果。

### 步骤 1：修改主程序，仅调用 `GetFullItemDetails` 视图

首先，在 `Program.cs` 文件的主活动项目的 `Main` 方法中，注释掉调用活动 14-4 方法的代码 `await DemonstrateSimpleLogging(db);`。

接下来，添加以下代码以启动活动。请注意，已经存在对 `await GetFullItemDetails` 的调用，因此你可以直接取消注释该行，但复制/粘贴此代码可能更简单，该代码将在下一步中被移除：

```csharp
//Activity 14-5 - Flexible Entity Mapping
await GetFullItemDetails();
```

完成更改后，运行程序。唯一应该被调用的方法是 `GetFullItemDetails`，其结果将类似于图 14-27 所示。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig27_HTML.jpg](img/491632_2_En_14_Fig27_HTML.jpg)

图 14-27

当前对 `GetFullItemDetails` 的调用按预期工作

需要注意的一点是，原始视图返回了表中的所有数据，包括已删除的行（以及可能处于非活动状态的行）。完整视图的结果集中确实包含这些字段，因此如果需要，可以进一步过滤，仅显示活动且未删除的行。

至此，你已经成功映射了视图，并通过服务和数据库层按预期利用了它。然而，你实际上还没有真正进行灵活实体映射。虽然你确实在模型构建器中将实体映射到了视图，但你仍然没有做任何在早期版本的 EFCore 中无法完成的新操作。作为参考，`InventoryDbContext.cs` 文件中执行映射的代码如下：

```csharp
modelBuilder.Entity(x =>
{
    x.HasNoKey();
    x.ToView("FullItemDetailDtos");
});
```

### 步骤 2：添加灵活实体映射

使用灵活实体映射来获取视图的一个示例可以轻松实现。在本活动中，你将不会遍历各层。相反，你将直接使用灵活实体映射从上下文中快速获取数据。

对于此活动，在 `InventoryModels` 项目中，首先创建一个 `FullItemDetailDTO` 的副本，作为一个名为 `FullItemDetailEMQueryDTO` 的新 DTO，放在同名的类中。为了直接映射到视图字段，其属性应与原始 DTO 完全相同。

添加新类后，返回 `EFCore_DBLibrary` 项目中的 `InventoryDbContext`，并添加如下属性：

```csharp
public DbSet<FullItemDetailEMQueryDto> FullItemDetailEMQueryDtos { get; set; }
```

然后在 `OnModelCreating` 方法中的某处添加新的灵活实体映射，例如紧跟在 `FullItemDetailDtos` 视图的映射之后，如下所示：

```csharp
//just map the query directly:
modelBuilder.Entity<FullItemDetailEMQueryDto>()
    .ToSqlQuery(
        @"SELECT * FROM [dbo].[vwFullItemDetails] WHERE IsActive = 1 and IsDeleted = 0"
    ).HasNoKey().ToView("FullItemDetailEMQueryDtos");
```

请注意，此映射将完成其他映射所做的所有工作，但直接在映射中利用了 SQL 查询，并将结果限制为仅活动且未删除的记录。你可以编写任何想要的 T-SQL 查询，只要字段映射到输出 DTO 即可。

在 `Program` 文件的 `Main` 方法中，添加一个对名为 `GetFullItemDetailsEMQuery` 的新方法的调用，使用代码 `await GetFullItemDetailsEMQuery()`。注释掉（如果复制了则删除）对 `GetFullItemDetails` 的原始调用，以便新调用成为唯一执行的代码。然后按如下方式实现该方法的代码：

```csharp
private static async Task GetFullItemDetailsEMQuery()
{
    using (var context = new InventoryDbContext(_optionsBuilder.Options))
    {
        var results = await context.FullItemDetailEMQueryDtos.ToListAsync();
        foreach (var item in results.OrderBy(x => x.ItemName).ThenBy(x => x.GenreName)
            .ThenBy(x => x.Category).ThenBy(x => x.PlayerName))
        {
            Console.WriteLine($"New Flexible Entity Mapping Query Item] {item.Id,-10}" +
                $"|{item.ItemName,-50}" +
                $"|{item.ItemDescription,-4}" +
                $"|{item.PlayerName,-5}" +
                $"|{item.Category,-5}" +
                $"|{item.GenreName,-5}");
        }
    }
}
```

此方法将完成你刚才使用传统映射对另一个实体所做的相同操作。

运行程序，查看结果是否按预期工作（请参阅图 14-28）。

![../images/491632_2_En_14_Chapter/491632_2_En_14_Fig28_HTML.jpg](img/491632_2_En_14_Fig28_HTML.jpg)

图 14-28

新查询使用灵活实体映射到直接 SQL 查询返回结果

## 活动 14-5 总结

在本活动中，你了解了新的灵活实体映射以及如何使用它将实体映射到视图。还有一些未涉及但也可以实现的功能，包括映射到函数的能力，以及将视图用于查询、将实体用于更新数据的能力。