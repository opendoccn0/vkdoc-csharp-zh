# 使用 Fluent API 完成模型

## Fluent API 是另一种塑造模型以及生成的数据库表和列的方式

如前所述，EF Core 对数据注解的支持比 EF 6 少。你必须使用 Fluent API 来创建多列索引。添加`OnModelCreating`重写，如下所示：

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    //创建多列索引
    modelBuilder.Entity<CreditRisk>(entity =>
    {
        entity.HasIndex(e => new { e.FirstName, e.LastName }).IsUnique();
    });
    //设置关系上的级联选项
    modelBuilder.Entity<Order>()
        .HasOne(e => e.Car)
        .WithMany(e => e.Orders)
        .OnDelete(DeleteBehavior.ClientSetNull);
}
```

第一个块在`CreditRisk`表上设置了多列唯一索引。第二个块创建了`Inventory`和`Order`表之间的一对多关系，然后将级联选项设置为无操作（默认值）。