# 第 23 章 ■ 使用 Entity Framework Core 构建数据访问层

## 更新`ApplicationDbContext`类

由于这是一个新表，必须在`ApplicationDbContext`类中添加一个新的`DbSet<Radio>`属性。

在`DbSet<T>`属性中添加以下内容：

```csharp
public virtual DbSet<Radio> Radios { get; set; }
```

## `RadioConfiguration`类

创建一个名为`RadioConfiguration`的新类，实现`IEntityTypeConfiguration<Radio>`接口，并从`ApplicationDbContext.OnModelBuilding()`方法中添加代码：

```csharp
namespace AutoLot.Models.Entities.Configuration;

public class RadioConfiguration : IEntityTypeConfiguration<Radio>
{
    public void Configure(EntityTypeBuilder<Radio> builder)
    {
        builder.HasQueryFilter(r => r.CarNavigation.IsDrivable);
        builder.HasIndex(e => e.CarId, "IX_Radios_CarId")
            .IsUnique();
        builder.HasOne(d => d.CarNavigation)
            .WithOne(p => p.RadioNavigation)
            .HasForeignKey<Radio>(d => d.CarId);
    }
}
```

`Radios`表将被配置为临时表，因此在`Configure()`方法中添加以下内容：

```csharp
public void Configure(EntityTypeBuilder<Radio> builder)
{
    // 为简洁起见省略
    builder.ToTable(b => b.IsTemporal(t =>
    {
        t.HasPeriodEnd("ValidTo");
        t.HasPeriodStart("ValidFrom");
        t.UseHistoryTable("RadiosAudit");
    }));
}
```

更新`ApplicationDbContext`中的`OnModelCreating()`方法：

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    new CarConfiguration().Configure(modelBuilder.Entity<Car>());
    new DriverConfiguration().Configure(modelBuilder.Entity<Driver>());
    new CarDriverConfiguration().Configure(modelBuilder.Entity<CarDriver>());
    new RadioConfiguration().Configure(modelBuilder.Entity<Radio>());
}
```

