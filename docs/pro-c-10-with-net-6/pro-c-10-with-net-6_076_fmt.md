# 设置实体主键

要为实体设置主键，请使用 `HasKey()` 方法，如下所示：

```csharp
modelBuilder.Entity<Car>(entity =>
{
    entity.ToTable("Inventory", "dbo");
    entity.HasKey(e => e.Id);
});
```

## 设置复合主键

要设置复合主键，请在 `HasKey()` 方法的表达式中选择作为键的属性。例如，如果 `Car` 实体的主键应该是 `Id` 列和 `OrganizationId` 属性，您可以这样设置：

```csharp
modelBuilder.Entity<Car>(entity =>
{
    entity.ToTable("Inventory", "dbo");
    entity.HasKey(e => new { e.Id, e.OrganizationId });
});
```

## 创建索引

创建索引的过程与设置主键相同，只是使用 `HasIndex()` Fluent API 方法。例如，要创建名为 `IX_Inventory_MakeId` 的索引，请使用以下代码：

```csharp
modelBuilder.Entity<Car>(entity =>
{
    entity.ToTable("Inventory", "dbo");
    entity.HasKey(e => e.Id);
    entity.HasIndex(e => e.MakeId, "IX_Inventory_MakeId");
});
```

要使索引唯一，请使用 `IsUnique()` 方法。`IsUnique()` 方法接受一个可选的 `bool` 参数，默认为 `true`：

```csharp
entity.HasIndex(e => e.MakeId, "IX_Inventory_MakeId").IsUnique();
```