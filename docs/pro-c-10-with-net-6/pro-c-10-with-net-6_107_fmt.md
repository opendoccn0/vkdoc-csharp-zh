# 调用 `SaveChanges()` 后，实体实例仍然存在，但不再位于 `ChangeTracker` 中。

检查 `EntityState` 时，其状态将为 `Detached`。

## 第 24 章：对 AutoLot 进行测试驱动

此处列出了删除操作所执行的 SQL 调用：

```sql
exec sp_executesql N'SET NOCOUNT ON;
DELETE FROM [dbo].[Inventory]
WHERE [Id] = @p0 AND [TimeStamp] = @p1;
SELECT @@ROWCOUNT;'
,N'@p0 int,@p1 varbinary(8)',@p0=2,@p1=0x0000000000008680
```

### 删除非追踪实体

非追踪实体删除记录的方式与非追踪实体更新记录的方式相同。区别在于，实体是通过调用 `Remove()`/`RemoveRange()` 或将状态设置为 `Deleted`，然后调用 `SaveChanges()` 来被追踪的。

以下示例以非追踪方式读取一条记录，根据该记录创建一个新的 `Car` 类实例，并更改一个属性（`Color`）。然后，它要么设置状态，要么在 `DbSet<T>` 上使用 `Remove()` 方法（取决于你取消注释哪一行）。测试随后调用 `SaveChanges()`。所有额外的上下文都是为了确保上下文之间没有任何交叉。

```csharp
[Fact]
public void ShouldRemoveACarUsingState()
{
    ExecuteInASharedTransaction(RunTheTest);
    void RunTheTest(IDbContextTransaction trans)
    {
        var carCount = Context.Cars.Count();
        var car = Context.Cars.AsNoTracking().First(c => c.Id == 1);
        var context2 = TestHelpers.GetSecondContext(Context, trans);
        //Either call Remove or modify the state
        context2.Entry(car).State = EntityState.Deleted;
        //context2.Cars.Remove(car);
        context2.SaveChanges();
        var newCarCount = Context.Cars.Count();
        Assert.Equal(carCount - 1, newCarCount);
        Assert.Equal(
            EntityState.Detached,
            Context.Entry(car).State);
    }
}
```

### 捕获级联删除失败

当由于级联规则导致删除记录失败时，EF Core 将抛出 `DbUpdateException`。

以下测试展示了这一过程：

```csharp
[Fact]
public void ShouldFailToRemoveACar()
{
    ExecuteInATransaction(RunTheTest);
    void RunTheTest()
    {
        var car = Context.Cars.First(c => c.Id == 1);
        Context.Cars.Remove(car);
        Assert.Throws<CustomDbUpdateException>(
            ()=>Context.SaveChanges());
    }
}
```

### 删除记录时的并发检查

如果实体具有 `TimeStamp` 属性，删除操作也会使用并发检查。更多信息请参阅“更新记录”部分中的“并发检查”一节。

## 总结

本章利用前一章获得的知识完成了 AutoLot 数据库的数据访问层。你使用了 EF Core 命令行工具来搭建现有数据库的基架，将模型更新到最终版本，然后创建并应用了迁移。添加了仓库以封装数据访问，并且包含示例数据的数据库初始化代码能够以可重复、可靠的方式删除和创建数据库。本章的其余部分重点介绍了对数据访问层的测试驱动。至此，我们完成了数据访问和 Entity Framework Core 的旅程。