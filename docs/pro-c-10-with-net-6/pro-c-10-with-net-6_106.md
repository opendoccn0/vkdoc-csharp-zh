# 更新非追踪实体

非追踪实体也可用于更新数据库记录。其过程与更新追踪实体类似，区别在于实体是在代码中创建的（而非通过查询获取），并且必须通知 EF Core 该实体应已存在于数据库中并需要更新。

以下示例将一条记录以非追踪方式读取，根据该记录创建 `Car` 类的新实例，并更改一个属性（`Color`）。然后根据你取消注释的代码行，设置状态或使用 `DbSet<T>` 上的 `Update()` 方法。`Update()` 方法也会将状态更改为 `Modified`。测试随后调用 `SaveChanges()`。所有额外的上下文用于确保测试的准确性，且上下文之间不存在交叉。

```
[Fact]
public void ShouldUpdateACarUsingState()
{
    ExecuteInASharedTransaction(RunTheTest);

    void RunTheTest(IDbContextTransaction trans)
    {
        var car = Context.Cars.AsNoTracking().First(c => c.Id == 1);
        Assert.Equal("Black", car.Color);

        var updatedCar = new Car
        {
            Color = "White", //Original is Black
            Id = car.Id,
            MakeId = car.MakeId,
            PetName = car.PetName,
            TimeStamp = car.TimeStamp,
            IsDrivable = car.IsDrivable
        };

        var context2 = TestHelpers.GetSecondContext(Context, trans);

        //Either call Update or modify the state
        context2.Entry(updatedCar).State = EntityState.Modified;
        //context2.Cars.Update(updatedCar);

        context2.SaveChanges();

        var context3 = TestHelpers.GetSecondContext(Context, trans);
        var car2 = context3.Cars.First(c => c.Id == 1);
        Assert.Equal("White", car2.Color);
    }
}
```

## 更新记录时的并发检查

前几章已详细介绍了并发检查。提醒一下，当实体定义了 `Timestamp` 属性时，在将更改（更新或删除）持久化到数据库时，该属性的值会用于 `where` 子句。查询不仅会搜索主键，还会将 `TimeStamp` 值添加到查询中，如下例所示：

```
UPDATE [dbo].[Inventory] SET [PetName] = @p0
WHERE [Id] = @p1 AND [TimeStamp] = @p2;
```

以下测试展示了创建并发异常、捕获该异常，并使用 `Entries` 获取原始值、当前值以及当前存储在数据库中的值的示例。获取当前值需要额外调用一次数据库。

```
[Fact]
public void ShouldThrowConcurrencyException()
{
    ExecuteInATransaction(RunTheTest);

    void RunTheTest()
    {
        var car = Context.Cars.First();

        //Update the database outside of the context
        Context.Database.ExecuteSqlInterpolated(
            $"Update dbo.Inventory set Color='Pink' where Id = {car.Id}");

        car.Color = "Yellow";

        var ex = Assert.Throws<CustomConcurrencyException>(
            () => Context.SaveChanges());

        var entry = ((DbUpdateConcurrencyException) ex.InnerException)?.Entries[0];
        PropertyValues originalProps = entry.OriginalValues;
        PropertyValues currentProps = entry.CurrentValues;

        //This needs another database call
        PropertyValues databaseProps = entry.GetDatabaseValues();
    }
}
```

## 删除记录

通过调用 `DbSet<T>` 上的 `Remove()` 方法或将其状态设置为 `Deleted`，可将单个实体标记为删除。通过调用 `DbSet<T>` 上的 `RemoveRange()` 方法，可将一组记录标记为删除。删除过程会根据 Fluent API（或 EF Core 约定）配置的规则，对导航属性产生级联影响。如果级联策略阻止了删除，则会引发异常。

### 删除追踪记录

删除过程与更新过程类似。一旦实体被追踪，调用该实例上的 `Remove()` 方法，然后调用 `SaveChanges()` 即可从数据库中删除该记录。

```
[Fact]
public void ShouldRemoveACar()
{
    ExecuteInATransaction(RunTheTest);

    void RunTheTest()
    {
        var carCount = Context.Cars.Count();
        var car = Context.Cars.First(c => c.Id == 9);
        Context.Cars.Remove(car);
        Context.SaveChanges();

        var newCarCount = Context.Cars.Count();
        Assert.Equal(carCount - 1, newCarCount);
        Assert.Equal(
            EntityState.Detached,
            Context.Entry(car).State);
    }
}
```



