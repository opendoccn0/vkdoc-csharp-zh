# 更新记录

通过将记录作为跟踪实体加载到 `DbSet<T>` 中，在代码中进行更改，然后在上下文中调用 `SaveChanges` 来更新记录。执行 `SaveChanges` 时，`ChangeTracker` 会报告所有已修改的实体，EF Core（连同数据库提供程序）会创建相应的 SQL 语句来更新记录。可以一次更新一条记录（调用 `Update`），也可以批量更新（调用 `UpdateRange`）。

## 实体状态

当跟踪的实体被编辑时，`EntityState` 被设置为 `Modified`。更改成功保存后，状态会恢复为 `Unchanged`。

## 更新跟踪实体

更新单条记录与添加单条记录非常相似。从数据库加载记录到跟踪实体，进行一些更改，然后调用 `SaveChanges`。以下代码仅更新一条记录，但同样的过程也适用于多条记录。

```
[Fact]
public void ShouldUpdateACar()
{
    ExecuteInASharedTransaction(RunTheTest);
    void RunTheTest(IDbContextTransaction trans)
    {
        var car =
            Context.Cars.IgnoreQueryFilters().First(c => c.Id == 1);
        Assert.Equal("Black",car.Color);
        car.Color = "White";
        Context.SaveChanges();
        Assert.Equal("White", car.Color);
        var context2 =
            TestHelpers.GetSecondContext(Context, trans);
        var car2 = context2.Cars.IgnoreQueryFilters()
            .First(c => c.Id == 1);
        Assert.Equal("White", car2.Color);
    }
}
```

上述代码在两个 `ApplicationDbContext` 实例之间使用了共享事务。这是为了确保测试有效，而不仅仅是检查第一个 `ApplicationDbContext` 中的跟踪实体。

## 更新非跟踪实体

非跟踪实体也可以更新数据库记录，尽管这比前面的示例要少见得多。创建要更新的类的实例，并设置该对象的属性。

接下来的任务是开始跟踪此实体，有两种方法可以实现。第一种是在 `DbSet<T>` 属性上调用 `Update`。第二种是将 `EntityState` 设置为 `Modified`。无论哪种方式，都必须调用 `SaveChanges` 才能使值持久化。

以下示例以非跟踪方式读取一条记录，根据此记录创建 `Car` 类的新实例，并更改一个属性（`Color`）。然后，它要么设置状态，要么在 `DbSet<T>` 上使用 `Update` 方法。`Update` 方法也会将状态更改为 `Modified`。测试随后调用 `SaveChanges`。所有额外的上下文都是为了确保测试的准确性，并且上下文之间没有任何交叉影响。

```
[Fact]
public void ShouldUpdateACarUsingState()
{
    ExecuteInASharedTransaction(RunTheTest);
    void RunTheTest(IDbContextTransaction trans)
    {
        var car = Context.Cars
            .IgnoreQueryFilters().AsNoTracking()
            .First(c => c.Id == 1);
        Assert.Equal("Black", car.Color);
        var updatedCar = new Car
        {
            Color = "White", //原始颜色为 Black
            Id = car.Id,
            MakeId = car.MakeId,
            PetName = car.PetName,
            TimeStamp = car.TimeStamp
        };
        var context2 =
            TestHelpers.GetSecondContext(Context, trans);
        //调用 Update 或修改状态
        context2.Entry(updatedCar).State = EntityState.Modified;
        //context2.Cars.Update(updatedCar);
        context2.SaveChanges();
        var context3 =
            TestHelpers.GetSecondContext(Context, trans);
        var car2 = context3.Cars
            .IgnoreQueryFilters().First(c => c.Id == 1);
        Assert.Equal("White", car2.Color);
    }
}
```

### 并发检查

上一章提到了并发检查，现在是时候看看它的实际应用了。提醒一下，当一个实体定义了 `Timestamp` 属性时，当更改（更新或删除）持久化到数据库时，该属性的值会用在 `where` 子句中。查询时不仅会搜索主键，还会将 `TimeStamp` 值添加到查询中，如下例所示：

```
UPDATE [dbo].[Inventory] SET [PetName] = @p0
WHERE [Id] = @p1 AND [TimeStamp] = @p2;
```

`ChangeTracker` 会将受影响记录数（由 SQL Server 返回）与 `ChangeTracker` 标记为 `Modified` 的记录数进行比较。如果这两个数字不相等，EF Core 将抛出 `DbUpdateConcurrencyException`。此异常提供了对更新失败的实体、其原始属性值（从数据库加载实体时的值）以及当前实体值的访问。以下测试展示了一个创建并发异常、捕获它，并使用 `Entries` 获取原始值、当前值以及当前存储在数据库中的值的示例。获取当前值需要另一次数据库调用（你需要为 `Microsoft.EntityFrameworkCore.ChangeTracking` 添加 using 语句）。

```
[Fact]
public void ShouldThrowConcurrencyException()
{
    ExecuteInATransaction(RunTheTest);
    void RunTheTest()
    {
        var car = Context.Cars.IgnoreQueryFilters().First();
        //在上下文之外更新数据库
        Context.Database.ExecuteSqlInterpolated(
            $"Update dbo.Inventory set Color='Pink' where Id = {car.Id}");
        car.Color = "Yellow";
        var ex = Assert.Throws<DbUpdateConcurrencyException>(
            () => Context.SaveChanges());
        var entry = ex.Entries[0];
        PropertyValues originalProps = entry.OriginalValues;
        PropertyValues currentProps = entry.CurrentValues;
        //这需要另一次数据库调用
        PropertyValues databaseProps = entry.GetDatabaseValues();
    }
}
```

## 删除记录

当删除一个被跟踪的实体时，EF Core（连同数据库提供程序）会创建适当的 SQL 语句，以便在调用 `SaveChanges` 时删除记录。可以一次删除一条记录（调用 `Remove`），也可以批量删除（调用 `RemoveRange`）。删除过程会根据 `OnModelCreating` 中配置的规则（或 EF Core 约定）对导航属性产生级联影响。

### 实体状态

当移除一个被跟踪的实体时，其 `EntityState` 会被设置为 `Deleted`。在成功执行删除语句后，该实体将从 `ChangeTracker` 中移除，其状态变为 `Detached`。

### 删除被跟踪的记录

删除过程与更新过程类似。一旦实体被跟踪，就在该实例上调用 `Remove`，然后调用 `SaveChanges` 从数据库中删除该记录。

# 删除记录

```
[Fact]
public void ShouldRemoveACar()
{
ExecuteInATransaction(RunTheTest);
void RunTheTest()
{
var carCount = Context.Cars.IgnoreQueryFilters().Count();
var car = Context.Cars
.IgnoreQueryFilters().First(c => c.Id == 2);
Context.Cars.Remove(car);
Context.SaveChanges();
var newCarCount = Context.Cars
.IgnoreQueryFilters().Count();
Assert.Equal(carCount - 1, newCarCount);
Assert.Equal(
EntityState.Detached,
Context.Entry(car).State);
}
}
```

调用 `SaveChanges` 后，实体实例仍然存在，但不再位于 `ChangeTracker` 中。检查 `EntityState` 时，状态将为 `Detached`。

## 更新未跟踪的实体

未跟踪的实体也可以更新数据库记录，尽管这比前面的示例要少见得多。创建要更新的类的实例，并在该对象上设置值。

接下来的任务是开始跟踪此实体，有两种方法可以做到这一点。第一种是在 `DbSet<T>` 属性上调用 `Update`。第二种是将 `EntityState` 设置为 `Modified`。无论哪种方式，仍然需要调用 `SaveChanges` 才能使值持久化。

以下示例以未跟踪的方式读取一条记录，根据此记录创建 `Car` 类的新实例，并更改一个属性（`Color`）。然后，它要么设置状态，要么在 `DbSet<T>` 上使用 `Update` 方法。`Update` 方法也会将状态更改为 `Modified`。然后测试调用 `SaveChanges`。所有额外的上下文都是为了确保测试的准确性，并且上下文之间没有任何交叉。

```
[Fact]
public void ShouldRemoveACarUsingState()
{
ExecuteInASharedTransaction(RunTheTest);
void RunTheTest(IDbContextTransaction trans)
{
var carCount = Context.Cars
.IgnoreQueryFilters().Count();
var car = Context.Cars
.IgnoreQueryFilters().AsNoTracking()
.First(c => c.Id == 2);
var context2 =
TestHelpers.GetSecondContext(Context, trans);
//调用 Update 或修改状态
context2.Entry(car).State = EntityState.Deleted;
//context2.Cars.Remove(car);
context2.SaveChanges();
var newCarCount = Context.Cars
.IgnoreQueryFilters().Count();
Assert.Equal(carCount - 1, newCarCount);
Assert.Equal(
EntityState.Detached,
Context.Entry(car).State);
}
}
```

## 捕获级联删除失败

当由于级联规则导致删除记录尝试失败时，EF Core 将抛出 `DbUpdateException`。以下测试展示了这一点：

```
[Fact]
public void ShouldFailToRemoveACar()
{
ExecuteInATransaction(RunTheTest);
void RunTheTest()
{
var car = Context.Cars
.IgnoreQueryFilters().First(c => c.Id == 1);
Context.Cars.Remove(car);
Assert.Throws(
()=>Context.SaveChanges());
}
}
```

## 并发检查

如果实体具有 `TimeStamp` 属性，删除操作也会使用并发检查。有关更多信息，请参阅“更新记录”部分中的“并发检查”小节。

# 添加仓库以实现代码复用

一种常见的数据访问设计模式是*仓库模式*。正如 Martin Fowler（[`www.martinfowler.com/eaaCatalog/repository.html`](http://www.martinfowler.com/eaaCatalog/repository.html)）所描述的，此模式的核心是在领域层和数据映射层之间进行协调。这有助于消除代码重复。还需要特定的仓库和接口，以便与 ASP.NET Core 中的依赖注入框架一起使用。

AutoLot 数据访问层中的每个实体都将有一个强类型的仓库来封装所有数据访问工作。首先，在 `AutoLot.Dal` 项目中创建一个名为 `Repos` 的文件夹，用于存放所有类。

> **注意**
> 接下来的部分并非（也不假装是）对 Fowler 先生设计模式的字面解释。如果你对我代码所依据的原始模式感兴趣，可以在 Martin Fowler 的网站上找到有关仓库模式的更多信息，网址为 [`www.martinfowler.com/eaaCatalog/repository.html`](http://www.martinfowler.com/eaaCatalog/repository.html)。

## 添加 IRepo 接口

我的模式版本从一个接口开始，该接口公开了你在数据访问库中将使用的大部分标准方法。首先在 `AutoLot.Dal` 项目中添加一个名为 `Repos` 的新文件夹，并在该文件夹中创建一个名为 `Base` 的新文件夹。在 `Repos\Base` 文件夹中添加一个名为 `IRepo` 的新接口。将 `using` 语句更新为以下内容：

```
using System.Collections.Generic;
```

完整的接口如下所示：

```
public interface IRepo : IDisposable
{
int Add(T entity, bool persist = true);
int AddRange(IEnumerable entities, bool persist = true);
int Update(T entity, bool persist = true);
int UpdateRange(
IEnumerable entities, bool persist = true);
int Delete(int id, byte[] timeStamp, bool persist = true);
int Delete(T entity, bool persist = true);
int DeleteRange(
IEnumerable entities, bool persist = true);
T Find(int? id);
T FindAsNoTracking(int id);
T FindIgnoreQueryFilters(int id);
IEnumerable GetAll();
IEnumerable GetAllIgnoreQueryFilters();
void ExecuteQuery(
string sql, object[] sqlParametersObjects);
int SaveChanges();
}
```

## 添加 `BaseRepo`

接下来，在 `Repos\Base` 目录中添加另一个名为 `BaseRepo` 的类。该类将实现 `IRepo` 接口，并为特定类型的仓库（后续会介绍）提供核心功能。将 `using` 语句更新为以下内容：

```
using System;
using System.Collections.Generic;
using System.Linq;
using AutoLot.Dal.EfStructures;
using AutoLot.Dal.Models.Entities.Base;
using Microsoft.Data.SqlClient;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Storage;
```

将类设为泛型类型 `T`，并将类型约束为 `BaseEntity` 和 `new()`，这会将类型限制为具有无参构造函数的类。实现 `IRepo<T>` 接口，如下所示：

```
public abstract class BaseRepo : IRepo where T : BaseEntity, new()
```

仓库需要一个 `ApplicationDbContext` 类的实例，以便对数据库和对象模型中的实体进行操作。在典型使用中，这将通过依赖注入传入。ASP.NET Core 依赖注入框架负责资源的构造和释放，因此在使用 ASP.NET Core 时，无需直接释放 `ApplicationDbContext` 实例。创建一个构造函数，该函数接受一个 `ApplicationDbContext` 类的实例，并将其分配给一个公共类级别变量，如下所示：

```csharp
public ApplicationDbContext Context { get; }
protected BaseRepo(ApplicationDbContext context)
{
    Context = context;
}
```

另一个构造函数接受一个 `DbContextOptions` 实例，用于直接实例化 `ApplicationDbContext`。由于此实例不受 DI 框架管理，因此设置一个类级别变量，以指示在仓库被释放时应释放 `ApplicationDbContext`。此构造函数调用前一个构造函数，并传入一个新的 `ApplicationDbContext` 类实例。`Dispose` 方法会释放由仓库创建的上下文类（如果存在）。将以下构造函数和变量添加到类中：

```csharp
private readonly bool _disposeContext;
protected BaseRepo(DbContextOptions options)
    : this(new ApplicationDbContext(options))
{
    _disposeContext = true;
}
public virtual void Dispose()
{
    if (_disposeContext)
    {
        Context.Dispose();
    }
}
```

`ApplicationDbContext` 的 `DbSet<T>` 属性可以通过使用 `Context.Set<T>` 方法进行引用。创建一个名为 `Table` 的公共属性，类型为 `DbSet<T>`，并在初始构造函数中设置其值。到目前为止的代码（包含释放模式）如下所示：

```csharp
public abstract class BaseRepo<T>
    : IRepo<T> where T: BaseEntity, new()
{
    private bool _isDisposed;
    private readonly bool _disposeContext;
    public DbSet<T> Table { get; }
    public ApplicationDbContext Context { get; }
    protected BaseRepo(ApplicationDbContext context)
    {
        Context = context;
        Table = Context.Set<T>();
    }
    protected BaseRepo(
        DbContextOptions options)
        : this(new ApplicationDbContext(options))
    {
        _disposeContext = true;
    }
    public void Dispose()
    {
        Dispose(true);
        GC.SuppressFinalize(this);
    }
    protected virtual void Dispose(bool disposing)
    {
        if (_isDisposed)
        {
            return;
        }
        if (disposing)
        {
            if (_disposeContext)
            {
                Context.Dispose();
            }
        }
        _isDisposed = true;
    }
    ~BaseRepo()
    {
        Dispose(false);
    }
}
```

## 实现 `SaveChanges` 方法

将 `DbSet<T>` 操作封装在仓库类中的一个显著优势是包装了对 `ApplicationDbContext.SaveChanges` 的调用。这可以实现集中的错误处理和日志记录。以下代码包装了 `Context.SaveChanges` 调用以封装错误处理。将以下代码添加到 `BaseRepo` 类中：

```csharp
public int SaveChanges()
{
    try
    {
        return Context.SaveChanges();
    }
    catch (DbUpdateConcurrencyException ex)
    {
        //A concurrency error occurred
        //Should log and handle intelligently
        throw;
    }
    catch (RetryLimitExceededException ex)
    {
        //DbResiliency retry limit exceeded
        //Should log and handle intelligently
        throw;
    }
    catch (DbUpdateException ex)
    {
        //Should log and handle intelligently
        throw;
    }
    catch (Exception ex)
    {
        //Should log and handle intelligently
        throw;
    }
}
```

## 实现通用读取方法

接下来的一系列方法使用 LINQ 语句返回记录。`Find` 方法接受主键值，并首先搜索 `ChangeTracker`。如果找到实体，则返回该实例。如果没有，则从数据库中检索记录。

```csharp
public virtual T Find(int? id) => Table.Find(id);
```

另外两个 `Find` 方法扩展了基础的 `Find` 方法。下一个方法演示了如何检索记录，但使用 `AsNoTracking` 不将其添加到 `ChangeTracker` 中。请注意，此方法使用 `Where` 方法而不是 `Find` 方法，因此它不会在 `ChangeTracker` 中搜索实例，而是始终查询数据库。将以下代码添加到类中：

```csharp
public virtual T FindAsNoTracking(int id) =>
    Table.Where(x => x.Id == id).AsNoTracking().FirstOrDefault();
```

下一个变体从实体中移除查询过滤器，然后使用简写形式（跳过 `Where` 方法）获取 `FirstOrDefault`。将以下代码添加到类中：

```csharp
public T FindIgnoreQueryFilters(int id) =>
    Table.IgnoreQueryFilters().FirstOrDefault(x => x.Id == id);
```

`GetAll` 方法返回表中的所有记录。第一个方法按数据库顺序检索它们，第二个方法则忽略任何查询过滤器：

```csharp
public virtual IEnumerable<T> GetAll() => Table;
public virtual IEnumerable<T> GetAllIgnoreQueryFilters()
    => Table.IgnoreQueryFilters();
```

`ExecuteQuery` 方法用于执行存储过程：

```csharp
public void ExecuteQuery(
    string sql, object[] sqlParametersObjects)
    => Context.Database.ExecuteSqlRaw(
        sql, sqlParametersObjects);
```

## 添加、更新和删除方法

接下来要添加的代码块包装了特定 `DbSet<T>` 属性上对应的 `Create`、`Update` 和 `Remove` 函数。`persist` 参数决定了在调用仓库的 `Create/Update/Delete` 方法时是否立即执行 `SaveChanges`。所有方法都标记为 `virtual`，以允许下游重写。将以下代码添加到你的类中：

# BaseRepo 类与实体特定仓库

## BaseRepo 类

```csharp
public virtual int Add(T entity, bool persist = true)
{
    Table.Add(entity);
    return persist ? SaveChanges() : 0;
}
public virtual int AddRange(IEnumerable entities, bool persist = true)
{
    Table.AddRange(entities);
    return persist ? SaveChanges() : 0;
}
public virtual int Update(T entity, bool persist = true)
{
    Table.Update(entity);
    return persist ? SaveChanges() : 0;
}
public virtual int UpdateRange(IEnumerable entities, bool persist = true)
{
    Table.UpdateRange(entities);
    return persist ? SaveChanges() : 0;
}
public virtual int Delete(T entity, bool persist = true)
{
    Table.Remove(entity);
    return persist ? SaveChanges() : 0;
}
public virtual int DeleteRange(IEnumerable entities, bool persist = true)
{
    Table.RemoveRange(entities);
    return persist ? SaveChanges() : 0;
}
```

还有一个 `Delete` 方法不遵循相同的模式。此方法使用 `EntityState` 来执行删除操作，这在 ASP.NET Core 操作中经常使用，以减少网络流量。代码如下：

```csharp
public int Delete(
    int id, byte[] timeStamp, bool persist = true)
{
    Context.Entry(new T {Id = id, TimeStamp = timeStamp})
        .State = EntityState.Deleted;
    return SaveChanges();
}
```

至此，`BaseRepo` 类的内容结束，现在可以构建特定于实体的仓库了。

## 实体特定的仓库接口

每个实体都将有一个派生自 `BaseRepo<T>` 的强类型仓库，以及一个实现 `IRepo<T>` 的接口。在 `AutoLot.Dal` 项目的 `Repos` 目录下添加一个名为 `Interfaces` 的新文件夹。在此新目录中，添加六个接口：

*   `ICarRepo.cs`
*   `ICreditRiskRepo.cs`
*   `ICustomerRepo.cs`
*   `IMakelRepo.cs`
*   `IOrderRepo.cs`

接下来的部分将完成这些接口。

### 汽车仓库接口

打开 `ICarRepo.cs` 接口。在文件顶部添加以下 `using` 语句：

```csharp
using System.Collections.Generic;
using AutoLot.Dal.Models.Entities;
using AutoLot.Dal.Repos.Base;
```

将接口改为 `public` 并实现 `IRepo<Category>`，如下所示：

```csharp
public interface ICarRepo : IRepo
{
    IEnumerable GetAllBy(int makeId);
}
```

这样就完成了接口，因为所有必要的 API 端点都已包含在基类中。

### 信用风险接口

打开 `ICreditRiskRepo.cs` 接口。在文件顶部添加以下 `using` 语句：

```csharp
using AutoLot.Dal.Models.Entities;
using AutoLot.Dal.Repos.Base;
```

将接口改为 `public` 并实现 `IRepo<CreditRisk>`，如下所示：

```csharp
public interface ICreditRiskRepo : IRepo
{
}
```

这样就完成了接口，因为所有必要的 API 端点都已包含在基类中。

### 客户仓库接口

打开 `ICustomerRepo.cs` 接口。在文件顶部添加以下 `using` 语句：

```csharp
using AutoLot.Dal.Models.Entities;
using AutoLot.Dal.Repos.Base;
```

将接口改为 `public` 并实现 `IRepo<Customer>`，如下所示：

```csharp
public interface ICustomerRepo : IRepo
{
}
```

这样就完成了接口，因为所有必要的 API 端点都已包含在基类中。

### 制造商仓库接口

打开 `IMakeRepo.cs` 接口。在文件顶部添加以下 `using` 语句：

```csharp
using AutoLot.Dal.Models.Entities;
using AutoLot.Dal.Repos.Base;
```

将接口改为 `public` 并实现 `IRepo<Make>`，如下所示：

```csharp
public interface IMakeRepo : IRepo
{
}
```

这样就完成了接口，因为所有必要的 API 端点都已包含在基类中。

### 订单仓库接口

打开 `IOrderRepo.cs` 接口。在文件顶部添加以下 `using` 语句：

```csharp
using AutoLot.Dal.Models.Entities;
using AutoLot.Dal.Repos.Base
```

将接口改为 `public` 并实现 `IRepo<Order>`，如下所示：

```csharp
public interface IOrderRepo : IRepo
{
}
```

这样就完成了接口，因为所有必要的 API 端点都已包含在基类中。

## 实现特定实体的仓库

已实现的仓库大部分功能来自基类。本节介绍从基仓库添加或重写的功能。在 `AutoLot.Dal` 项目的 `Repos` 目录中，添加以下六个仓库类：

*   `CarRepo.cs`
*   `CreditRiskRepo.cs`
*   `CustomerRepo.cs`
*   `MakeRepo.cs`
*   `OrderRepo.cs`

接下来的部分将完成这些仓库。

### 汽车仓库

打开 `CarRepo.cs` 类，并在文件顶部添加以下 `using` 语句：

```csharp
using System.Collections.Generic;
using System.Linq;
using AutoLot.Dal.EfStructures;
using AutoLot.Dal.Models.Entities;
using AutoLot.Dal.Repos.Base;
using AutoLot.Dal.Repos.Interfaces;
using Microsoft.EntityFrameworkCore;
```

将类改为 `public`，继承自 `BaseRepo<Car>`，并实现 `ICarRepo`：

```csharp
public class CarRepo : BaseRepo, ICarRepo
{
}
```

每个仓库都必须实现 `BaseRepo` 中的两个构造函数：

```csharp
public CarRepo(ApplicationDbContext context) : base(context)
{
}
internal CarRepo(DbContextOptions options) : base(options)
{
}
```

添加对 `GetAllIgnoreQueryFilters` 的重写，以包含 `MakeNavigation` 属性并按 `PetName` 排序：

```csharp
public override IEnumerable GetAllIgnoreQueryFilters()
    => Table
        .Include(c => c.MakeNavigation)
        .OrderBy(o => o.PetName)
        .IgnoreQueryFilters();
```

实现 `GetAllBy` 方法。此方法必须在执行前设置上下文上的查询过滤器。包含 `Make` 导航属性并按 `PetName` 排序：

```csharp
public IEnumerable GetAllBy(int makeId)
{
    Context.MakeId = makeId;
    return Table
        .Include(c => c.MakeNavigation)
        .OrderBy(c => c.PetName);
}
```

添加对 `Find` 的重写，以包含 `MakeNavigation` 属性并忽略查询过滤器：

## 信用风险仓库

打开`CreditRiskRepo.cs`类，并在文件顶部添加以下`using`语句：

```csharp
using AutoLot.Dal.EfStructures;
using AutoLot.Dal.Models.Entities;
using AutoLot.Dal.Repos.Base;
using AutoLot.Dal.Repos.Interfaces;
using Microsoft.EntityFrameworkCore;
```

将类改为`public`，继承自`BaseRepo<CreditRisk>`，实现`ICreditRiskRepo`，并添加两个必需的构造函数：

```csharp
public class CreditRiskRepo : BaseRepo, ICreditRiskRepo
{
    public CreditRiskRepo(ApplicationDbContext context) : base(context)
    {
    }
    internal CreditRiskRepo(
        DbContextOptions options)
        : base(options)
    {
    }
}
```

## 客户仓库

打开`CustomerRepo.cs`类，并在文件顶部添加以下`using`语句：

```csharp
using System.Collections.Generic;
using System.Linq;
using AutoLot.Dal.EfStructures;
using AutoLot.Dal.Models.Entities;
using AutoLot.Dal.Repos.Base;
using AutoLot.Dal.Repos.Interfaces;
using Microsoft.EntityFrameworkCore;
```

将类改为`public`，继承自`BaseRepo<Customer>`，实现`ICustomerRepo`，并添加两个必需的构造函数：

```csharp
public class CustomerRepo : BaseRepo, ICustomerRepo
{
    public CustomerRepo(ApplicationDbContext context)
        : base(context)
    {
    }
    internal CustomerRepo(
        DbContextOptions options)
        : base(options)
    {
    }
}
```

最后一步是添加返回所有`Customer`记录并按`LastName`排序其`Orders`的方法。将以下方法添加到类中：

```csharp
public override IEnumerable GetAll()
    => Table
        .Include(c => c.Orders)
        .OrderBy(o => o.PersonalInformation.LastName);
```

## 制造商仓库

打开`MakeRepo.cs`类，并在文件顶部添加以下`using`语句：

```csharp
using System.Collections.Generic;
using System.Linq;
using AutoLot.Dal.EfStructures;
using AutoLot.Dal.Models.Entities;
using AutoLot.Dal.Repos.Base;
using AutoLot.Dal.Repos.Interfaces;
using Microsoft.EntityFrameworkCore;
```

将类改为`public`，继承自`BaseRepo<Make>`，实现`IMakeRepo`，并添加两个必需的构造函数：

```csharp
public class MakeRepo : BaseRepo, IMakeRepo
{
    public MakeRepo(ApplicationDbContext context)
        : base(context)
    {
    }
    internal MakeRepo(
        DbContextOptions options)
        : base(options)
    {
    }
}
```

最后的方法是重写`GetAll`方法，按`Name`对`Makes`进行排序：

```csharp
public override IEnumerable GetAll()
    => Table.OrderBy(m => m.Name);
```

## 订单仓库

打开`OrderRepo.cs`类，并在文件顶部添加以下`using`语句：

```csharp
using AutoLot.Dal.EfStructures;
using AutoLot.Dal.Models.Entities;
using AutoLot.Dal.Repos.Base;
using AutoLot.Dal.Repos.Interfaces;
using Microsoft.EntityFrameworkCore;
```

将类改为`public`，继承自`BaseRepo<Order>`，并实现`IOrderRepo`：

```csharp
public class OrderRepo : BaseRepo, IOrderRepo
{
    public OrderRepo(ApplicationDbContext context)
        : base(context)
    {
    }
    internal OrderRepo(
        DbContextOptions options)
        : base(options)
    {
    }
}
```

这样就完成了仓库，从而完成了整个数据访问库，您将使用它来探索 Windows Presentation Foundation 和 ASP.NET Core。

## 总结

在过去的两个章节中，你体验了使用 Entity Framework Core 进行数据操作的旅程。Entity Framework Core（以及其他 ORM）能够帮助项目更快地推向市场，但理解 ADO.NET 的内部工作原理仍然至关重要。可以肯定的是，你只是触及了 ADO.NET 技术体系中所有主题的皮毛。

本章首先使用 xUnit 为数据访问库搭建了一个测试框架。然后，你探索了查询数据以及创建、更新和删除数据的不同机制。

本章完成了特定实体仓储的创建，你将在本书的后续章节中使用这些仓储。