# 保存/已保存更改事件

EF Core 5 引入了三个由 `SaveChanges()`/`SaveChangesAsync()` 方法触发的新事件。`SavingChanges` 事件在调用 `SaveChanges()` 时触发，但在针对数据存储执行 SQL 语句之前。`SavedChanges` 事件在 `SaveChanges()` 完成后触发。`SaveChangesFailed` 事件在对 `SaveChanges()` 的调用失败时触发。以下 `ApplicationDbContext` 类构造函数中的（简单）代码示例展示了这些事件及其处理程序的实际应用：

```csharp
public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
    : base(options)
{
    SavingChanges += (sender, args) =>
    {
        Console.WriteLine($"正在保存对 {((DbContext)sender).Database.GetConnectionString()} 的更改");
    };

    SavedChanges += (sender, args) =>
    {
        Console.WriteLine($"已保存 {args.EntitiesSavedCount} 个实体");
    };

    SaveChangesFailed += (sender, args) =>
    {
        Console.WriteLine($"发生异常！{args.Exception.Message} 个实体");
    };
}
```

