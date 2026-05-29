# 创建记录

通过在代码中创建记录、将其添加到 `DbSet<T>` 属性，并在上下文中调用 `SaveChanges`，即可将记录添加到数据库。执行 `SaveChanges` 时，`ChangeTracker` 会报告所有已添加的实体，EF Core（连同数据库提供程序）会创建相应的 SQL 语句来插入记录。

提醒一下，除非使用了显式事务，否则 `SaveChanges` 会在隐式事务中执行。如果保存成功，则会查询服务器生成的值，以设置实体上的对应属性。

## 实体状态

当实体被创建但尚未添加到 `DbSet<T>` 属性时，`EntityState` 被设置为 `Detached`。一旦新实体被添加到 `DbSet<T>`，`EntityState` 被设置为 `Added`。在 `SaveChanges` 成功执行后，`EntityState` 被设置为 `Unchanged`。

## 添加单条记录

以下测试演示了向 Inventory 表中添加单条记录：

```
[Fact]
public void ShouldAddACar()
{
    ExecuteInATransaction(RunTheTest);
    void RunTheTest()
    {
        var car = new Car
        {
            Color = "Yellow",
            MakeId = 1,
            PetName = "Herbie"
        };
        var carCount = Context.Cars.IgnoreQueryFilters().Count();
        Context.Cars.Add(car);
        Context.SaveChanges();
        var newCarCount =
            Context.Cars.IgnoreQueryFilters().Count();
        Assert.Equal(carCount+1,newCarCount);
    }
}
```

此示例使用了本章前面构建的 `ExecuteInATransaction` 方法，以保持测试运行前后数据库状态一致。

## 一次添加多条记录

要在单个事务中插入多条记录，请使用 `DbSet<T>` 的 `AddRange` 方法，如下测试所示：

```
[Fact]
public void ShouldAddMultipleCars()
{
    ExecuteInATransaction(RunTheTest);
    void RunTheTest()
    {
        var cars = new List<Car>
        {
            new Car
            {
                Color = "Yellow",
                MakeId = 1,
                PetName = "Herbie"
            },
            new Car
            {
                Color = "White",
                MakeId = 2,
                PetName = "Mach 5"
            },
        };
        var carCount = Context.Cars.IgnoreQueryFilters().Count();
        Context.Cars.AddRange(cars);
        Context.SaveChanges();
        var newCarCount =
            Context.Cars.IgnoreQueryFilters().Count();
        Assert.Equal(carCount + 2, newCarCount);
    }
}
```

此示例插入了多条 `Car` 记录，但你不必局限于单一实体。你可以同样轻松地同时添加一个 `Car` 和一个 `Customer`。

## 服务器端计算列

对于值在服务器端设置的数据库列（例如序列、时间戳和计算列），不应使用 C# 设置其值。当实体成功保存到数据库时，EF Core 会在调用 `SaveChanges` 的过程中填充实体的服务器端计算属性。

与所有其他 C# 类属性一样，标记为服务器生成的列在创建新实例时，其初始值会被设置为 C# 默认值（例如，数值类型为 0（零），`byte[]` 类型为 `null` 等）。一旦实体成功保存，这些默认值就会被数据库生成的值替换。

## 添加对象图

向数据库添加实体时，只要子记录被添加到父记录的集合属性中，就可以在同一调用中添加子记录，而无需专门将它们添加到自己的 `DbSet<T>` 中。例如，创建一个新的 `Make` 实体，并将一个子 `Car` 记录添加到 `Make` 的 `Cars` 属性中。当 `Make` 实体被添加到 `DbSet<Make>` 属性时，EF Core 会自动开始跟踪子 `Car` 记录，而无需显式将其添加到 `DbSet<Car>` 属性中。执行 `SaveChanges` 会同时保存 `Make` 和 `Car`。以下测试演示了这一点：

```
[Fact]
public void ShouldAddAnObjectGraph()
{
    ExecuteInATransaction(RunTheTest);
    void RunTheTest()
    {
        var make = new Make {Name = "Honda"};
        var car = new Car
        {
            Color = "Yellow",
            MakeId = 1,
            PetName = "Herbie"
        };
        //将 Cars 属性从 IEnumerable 转换为 List
        ((List<Car>)make.Cars).Add(car);
        Context.Makes.Add(make);
        var carCount = Context.Cars.IgnoreQueryFilters().Count();
        var makeCount =
            Context.Makes.IgnoreQueryFilters().Count();
        Context.SaveChanges();
        var newCarCount =
            Context.Cars.IgnoreQueryFilters().Count();
        var newMakeCount =
            Context.Makes.IgnoreQueryFilters().Count();
        Assert.Equal(carCount+1,newCarCount);
        Assert.Equal(makeCount+1,newMakeCount);
    }
}
```

添加对象图时，必须使用根实体的导航属性，而不是子实体的导航属性。这种自上而下的导航可以防止递归问题。