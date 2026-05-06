# 聚合方法

下一组测试演示了服务器端聚合方法（`Max()`、`Min()`、`Count()`、`Average()` 等）。聚合方法可以添加到带有 `Where()` 方法的 LINQ 查询末尾，或者筛选表达式可以包含在聚合方法本身中（就像 `First()` 和 `Single()` 一样）。聚合在服务器端执行，并从查询中返回单个值。全局查询筛选器也会影响聚合方法，并可以通过 `IgnoreQueryFilters()` 禁用。

本节中显示的所有 SQL 语句均使用 SQL Server Profiler 收集。

第一个测试（位于 `CarTests.cs` 中）仅统计数据库中所有 `Car` 记录的数量。由于查询筛选器仍处于活动状态，计数返回九辆车。

```
[Fact]
public void ShouldGetTheCountOfCars()
{
    var count = Context.Cars.Count();
    Assert.Equal(9, count);
}
```

执行的 SQL 如下所示：

```
SELECT COUNT(*)
FROM [dbo].[Inventory] AS [i]
WHERE [i].[IsDrivable] = CAST(1 AS bit)
```



通过添加`IgnoreQueryFilters()`，`Count()`方法返回 10，并且`where`子句从 SQL 查询中被移除。

```csharp
[Fact]
public void ShouldGetTheCountOfCarsIgnoreQueryFilters()
{
    var count = Context.Cars.IgnoreQueryFilters().Count();
    Assert.Equal(10, count);
}
```

--生成的 SQL 语句

```sql
SELECT COUNT(*) FROM [dbo].[Inventory] AS [i]
```

以下测试（同样位于`CarTests.cs`中）演示了带有`where`条件的`Count()`方法。第一个测试将表达式直接添加到`Count()`方法中，第二个测试则将`Count()`方法添加到 LINQ 语句的末尾。

```csharp
[Theory]
[InlineData(1, 1)]
[InlineData(2, 1)]
[InlineData(3, 1)]
[InlineData(4, 2)]
[InlineData(5, 3)]
[InlineData(6, 1)]
public void ShouldGetTheCountOfCarsByMakeP1(int makeId, int expectedCount)
{
    var count = Context.Cars.Count(x => x.MakeId == makeId);
    Assert.Equal(expectedCount, count);
}

[Theory]
[InlineData(1, 1)]
[InlineData(2, 1)]
[InlineData(3, 1)]
[InlineData(4, 2)]
[InlineData(5, 3)]
[InlineData(6, 1)]
public void ShouldGetTheCountOfCarsByMakeP2(int makeId, int expectedCount)
{
    var count = Context.Cars.Where(x => x.MakeId == makeId).Count();
    Assert.Equal(expectedCount, count);
}
```

两个测试都会向服务器发送相同的 SQL 调用，如下所示（`MakeId`根据`InlineData`在每个测试中变化）：

```sql
exec sp_executesql N'SELECT COUNT(*)
FROM [dbo].[Inventory] AS [i]
WHERE ([i].[IsDrivable] = CAST(1 AS bit)) AND ([i].[MakeId] = @__makeId_0)'
,N'@__makeId_0 int',@__makeId_0=6
```

## `Any()` 和 `All()`

`Any()`和`All()`方法检查一组记录，以查看是否有任何记录匹配条件（`Any()`）或所有记录是否都匹配条件（`All()`）。全局查询过滤器同样会影响`Any()`和`All()`方法的功能，并且可以通过`IgnoreQueryFilters()`禁用。本节中显示的所有 SQL 语句都是使用 SQL Server Profiler 收集的。

第一个测试（位于`CarTests.cs`中）检查是否*任何*汽车记录具有特定的`MakeId`：

```csharp
[Theory]
[InlineData(1, true)]
[InlineData(11, false)]
public void ShouldCheckForAnyCarsWithMake(int makeId, bool expectedResult)
{
    var result = Context.Cars.Any(x => x.MakeId == makeId);
    Assert.Equal(expectedResult, result);
}
```

第一个理论测试执行的 SQL 如下所示：

```sql
exec sp_executesql N'SELECT CASE
WHEN EXISTS (
    SELECT 1
    FROM [dbo].[Inventory] AS [i]
    WHERE ([i].[IsDrivable] = CAST(1 AS bit)) AND ([i].[MakeId] = @__makeId_0)) THEN
    CAST(1 AS bit)
ELSE CAST(0 AS bit)
END',N'@__makeId_0 int',@__makeId_0=1
```

第二个测试检查是否*所有*汽车记录都具有特定的`MakeId`：

```csharp
[Theory]
[InlineData(1, false)]
[InlineData(11, false)]
public void ShouldCheckForAllCarsWithMake(int makeId, bool expectedResult)
{
    var result = Context.Cars.All(x => x.MakeId == makeId);
    Assert.Equal(expectedResult, result);
}
```

第一个理论测试执行的 SQL 如下所示：

```sql
exec sp_executesql N'SELECT CASE
WHEN NOT EXISTS (
    SELECT 1
    FROM [dbo].[Inventory] AS [i]
    WHERE ([i].[IsDrivable] = CAST(1 AS bit)) AND ([i].[MakeId] <> @__makeId_0)) THEN
    CAST(1 AS bit)
ELSE CAST(0 AS bit)
END',N'@__makeId_0 int',@__makeId_0=1
```

## 从存储过程中获取数据

最后一个测试是确保`CarRepo`能够从存储过程中获取`PetName`。有了这段代码，测试就变得微不足道了。将以下测试添加到`CarTests.cs`类中：

```csharp
[Theory]
[InlineData(1, "Zippy")]
[InlineData(2, "Rusty")]
[InlineData(3, "Mel")]
[InlineData(4, "Clunker")]
[InlineData(5, "Bimmer")]
[InlineData(6, "Hank")]
[InlineData(7, "Pinky")]
[InlineData(8, "Pete")]
[InlineData(9, "Brownie")]
public void ShouldGetValueFromStoredProc(int id, string expectedName)
{
    Assert.Equal(expectedName, _carRepo.GetPetName(id));
}
```

## 创建记录

记录通过以下方式添加到数据库中：在代码中创建它们，将它们添加到对应的`DbSet<T>`中，然后在上下文中调用`SaveChanges()`/`SaveChangesAsync()`。当执行`SaveChanges()`时，`ChangeTracker`会报告所有添加的实体，EF Core（以及数据库提供程序）会创建适当的 SQL 语句来插入记录。



##### 第 24 章：测试驱动 AutoLot

提醒一下，除非使用了显式事务，否则 `SaveChanges()` 会在隐式事务中执行。

如果保存成功，则会查询服务器生成的值，以设置实体上的相应属性。

这些测试都将使用显式事务，以便可以回滚更改，使数据库保持与测试执行开始时相同的状态。

本节中显示的所有 SQL 语句均使用 SQL Server Profiler 收集。

> **注意**：也可以使用派生的 `DbContext` 来添加记录。这些示例将全部使用 `DbSet<T>` 集合属性来添加记录。`DbSet<T>` 和 `DbContext` 都有 `Add()`/`AddRange()` 的异步版本。此处仅展示同步版本。

## 添加单条记录

以下测试演示了如何向 `Inventory` 表中添加单条记录：

```csharp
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

        var carCount = Context.Cars.Count();
        Context.Cars.Add(car);
        Context.SaveChanges();

        var newCarCount = Context.Cars.Count();
        Assert.Equal(carCount + 1, newCarCount);
    }
}
```

执行的 SQL 语句如下所示。请注意，会查询新添加的实体以获取数据库生成的属性（`Id` 和 `TimeStamp`）。当查询结果返回给 EF Core 时，该实体会使用服务器端值进行更新。

```sql
exec sp_executesql N'SET NOCOUNT ON;
INSERT INTO [dbo].[Inventory] ([Color], [MakeId], [PetName], [Price])
VALUES (@p0, @p1, @p2, @p3);
SELECT [Id], [DateBuilt], [Display], [IsDrivable], [TimeStamp]
FROM [dbo].[Inventory]
WHERE @@ROWCOUNT = 1 AND [Id] = scope_identity();
',
N'@p0 nvarchar(50),@p1 int,@p2 nvarchar(50),@p3 nvarchar(50)',@p0=N'Yellow',@p1=1,
@p2=N'Herbie',@p3=NULL
```

## 使用 Attach 添加单条记录

以下测试创建了一个新的 `Car` 实体，其 `Id` 保留为默认值零。当该实体附加到 `ChangeTracker` 时，其状态被设置为 `Added`，调用 `SaveChanges()` 会将此实体添加到数据库中。

```csharp
[Fact]
public void ShouldAddACarWithAttach()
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

        var carCount = Context.Cars.Count();
        Context.Cars.Attach(car);
        Assert.Equal(EntityState.Added, Context.Entry(car).State);
        Context.SaveChanges();

        var newCarCount = Context.Cars.Count();
        Assert.Equal(carCount + 1, newCarCount);
    }
}
```

## 一次添加多条记录

要在单个事务中插入多条记录，请使用 `DbSet<T>` 的 `AddRange()` 方法，如下测试所示（请注意，对于 SQL Server，要在持久化数据时使用批处理，至少需要执行四个操作）：

```csharp
[Fact]
public void ShouldAddMultipleCars()
{
    ExecuteInATransaction(RunTheTest);

    void RunTheTest()
    {
        // 必须添加 4 条才能激活批处理
        var cars = new List<Car>
        {
            new() { Color = "Yellow", MakeId = 1, PetName = "Herbie" },
            new() { Color = "White", MakeId = 2, PetName = "Mach 5" },
            new() { Color = "Pink", MakeId = 3, PetName = "Avon" },
            new() { Color = "Blue", MakeId = 4, PetName = "Blueberry" },
        };

        var carCount = Context.Cars.Count();
        Context.Cars.AddRange(cars);
        Context.SaveChanges();

        var newCarCount = Context.Cars.Count();
        Assert.Equal(carCount + 4, newCarCount);
    }
}
```

这些添加语句被批处理为对数据库的单个调用，并查询所有生成的列。当查询结果返回给 EF Core 时，这些实体会使用服务器端值进行更新。

执行的 SQL 语句如下所示：

```sql
exec sp_executesql N'SET NOCOUNT ON;
DECLARE @inserted0 TABLE ([Id] int, [_Position] [int]);
MERGE [dbo].[Inventory] USING (
VALUES (@p0, @p1, @p2, @p3, 0),
(@p4, @p5, @p6, @p7, 1),
(@p8, @p9, @p10, @p11, 2),
(@p12, @p13, @p14, @p15, 3))
AS i ([Color], [MakeId], [PetName], [Price], _Position) ON 1=0
WHEN NOT MATCHED THEN
INSERT ([Color], [MakeId], [PetName], [Price])
VALUES (i.[Color], i.[MakeId], i.[PetName], i.[Price])
```



`OUTPUT INSERTED.[Id], i._Position`

`INTO @inserted0;`

`SELECT [t].[Id], [t].[DateBuilt], [t].[Display], [t].[IsDrivable], [t].[TimeStamp]`

`FROM [dbo].[Inventory] t`

`INNER JOIN @inserted0 i ON ([t].[Id] = [i].[Id])`

`ORDER BY [i].[_Position];`

`'`

`N'@p0 nvarchar(50),@p1 int,@p2 nvarchar(50),@p3 nvarchar(50),`

`@p4 nvarchar(50),@p5 int,@p6 nvarchar(50),@p7 nvarchar(50),`

`@p8 nvarchar(50),@p9 int,@p10 nvarchar(50),@p11 nvarchar(50),`

`@p12 nvarchar(50),@p13 int,@p14 nvarchar(50),@p15 nvarchar(50)'`

`@p0=N'Yellow',@p1=1,@p2=N'Herbie',@p3=NULL,@p4=N'White',@p5=2,`

`@p6=N'Mach 5',@p7=NULL,@p8=N'Pink',@p9=3,@p10=N'Avon',@p11=NULL,@p12=N'Blue',`

`@p13=4,@p14=N'Blueberry',@p15=NULL`

## 添加对象图

以下测试演示了添加一个对象图（关联的 `Make`、`Car` 和 `Radio` 记录）：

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
            PetName = "Herbie",
            RadioNavigation = new Radio
            {
                HasSubWoofers = true,
                HasTweeters = true,
                RadioId = "Bose 1234"
            }
        };
        //将 Cars 属性从 IEnumerable<Car> 转换为 List<Car>
        ((List<Car>)make.Cars).Add(car);
        Context.Makes.Add(make);
        var carCount = Context.Cars.Count();
        var makeCount = Context.Makes.Count();
        Context.SaveChanges();
        var newCarCount = Context.Cars.Count();
        var newMakeCount = Context.Makes.Count();
        Assert.Equal(carCount+1,newCarCount);
        Assert.Equal(makeCount+1,newMakeCount);
    }
}
```

执行的 SQL 语句（每个表一条）如下所示：

```
exec sp_executesql N'SET NOCOUNT ON;
INSERT INTO [dbo].[Makes] ([Name])
VALUES (@p0);
SELECT [Id], [TimeStamp]
FROM [dbo].[Makes]
WHERE @@ROWCOUNT = 1 AND [Id] = scope_identity();
',
N'@p0 nvarchar(50)',@p0=N'Honda'
```

```
exec sp_executesql N'SET NOCOUNT ON;
INSERT INTO [dbo].[Inventory] ([Color], [MakeId], [PetName], [Price])
VALUES (@p1, @p2, @p3, @p4);
SELECT [Id], [DateBuilt], [Display], [IsDrivable], [TimeStamp]
FROM [dbo].[Inventory]
WHERE @@ROWCOUNT = 1 AND [Id] = scope_identity();
',N'@p1 nvarchar(50),@p2 int,@p3 nvarchar(50),@p4 nvarchar(50)',@p1=N'Yellow',@p2=7,
@p3=N'Herbie',@p4=NULL
```

```
exec sp_executesql N'SET NOCOUNT ON;
INSERT INTO [dbo].[Radios] ([InventoryId], [HasSubWoofers],
[HasTweeters], [RadioId])
VALUES (@p5, @p6, @p7, @p8);
SELECT [Id], [TimeStamp]
FROM [dbo].[Radios]
WHERE @@ROWCOUNT = 1 AND [Id] = scope_identity();
',
N'@p5 int,@p6 bit,@p7 bit,@p8 nvarchar(50)',@p5=11,
@p6=1,@p7=1,@p8=N'Bose 1234'
```

## 更新记录

更新记录的过程是：先将记录作为跟踪实体加载到 `DbSet<T>` 中，然后通过代码修改它们，最后在上下文中调用 `SaveChanges()`。当执行 `SaveChanges()` 时，`ChangeTracker` 会报告所有已修改的实体，EF Core（连同数据库提供程序）会创建相应的 SQL 语句来更新记录。

### 更新跟踪实体

以下测试更新了一条记录，但如果更新并保存多个跟踪实体，过程也是相同的。

```
[Fact]
public void ShouldUpdateACar()
{
    ExecuteInASharedTransaction(RunTheTest);
    void RunTheTest(IDbContextTransaction trans)
    {
        var car = Context.Cars.First(c => c.Id == 1);
        Assert.Equal("Black",car.Color);
        car.Color = "White";
        //无需调用 Update，因为实体已被跟踪
        //Context.Cars.Update(car);
        Context.SaveChanges();
        Assert.Equal("White", car.Color);
        var context2 = TestHelpers.GetSecondContext(Context, trans);
        var car2 = context2.Cars.First(c => c.Id == 1);
        Assert.Equal("White", car2.Color);
    }
}
```

上述代码在 `ApplicationDbContext` 的两个实例之间使用了一个共享事务。这是为了在执行测试的上下文和检查测试结果的上下文之间提供隔离。执行的 SQL 语句如下所示：

```
exec sp_executesql N'SET NOCOUNT ON;
UPDATE [dbo].[Inventory] SET [Color] = @p0
WHERE [Id] = @p1 AND [TimeStamp] = @p2;
SELECT [TimeStamp]
FROM [dbo].[Inventory]
WHERE @@ROWCOUNT = 1 AND [Id] = @p1;
',N'@p1 int,@p0 nvarchar(50),@p2 varbinary(8)',@p1=1,@p0=N'White',@p2=0x000000000000862D
```



