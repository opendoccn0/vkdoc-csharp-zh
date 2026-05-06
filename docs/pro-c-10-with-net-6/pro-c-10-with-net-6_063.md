# EF Core 入门

在 EF Core 中，第一步是创建一个继承自 `DbContext` 的自定义类。然后添加一个构造函数，该构造函数接受一个强类型的 `DbContextOptions` 实例（将在下一节介绍），并将该实例传递给基类。添加一个名为 `ApplicationDbContext.cs` 的文件，并将代码更新为以下内容：

```csharp
namespace AutoLot.Samples;

public class ApplicationDbContext : DbContext
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
        : base(options)
    {
    }
}
```

这个类用于访问数据库、处理实体、变更跟踪器以及 EF Core 的所有组件。

## 配置 `DbContext`

`DbContext` 实例使用 `DbContextOptions` 类的实例进行配置。`DbContextOptions` 实例是通过 `DbContextOptionsBuilder` 创建的，因为 `DbContextOptions` 类不应在代码中直接构造。通过 `DbContextOptionsBuilder` 实例，可以选择数据库提供程序（以及任何特定于提供程序的设置），并设置 EF Core `DbContext` 的通用选项（例如日志记录）。然后，`DbContextOptions` 的实例在运行时被注入到基类 `DbContext` 中。你将在下一节中看到这一过程。

这种动态配置能力使得只需选择不同的选项（例如，使用 MySQL 而不是 SQL Server 提供程序）并创建派生 `DbContext` 的新实例，即可在运行时更改设置。

## 设计时 `DbContext` 工厂

设计时 `DbContext` 工厂是一个实现 `IDesignTimeDbContextFactory<T>` 接口的类，其中 `T` 是派生的 `DbContext` 类。该接口有一个方法 `CreateDbContext()`，你必须实现它来创建派生 `DbContext` 的实例。这个类不适用于生产环境，仅用于开发阶段，并且主要服务于 EF Core 命令行工具（稍后将介绍）。在本章和下一章的示例中，它将用于创建 `ApplicationDbContext` 的新实例。

> **注意**：使用 `DbContext` 工厂创建派生 `DbContext` 类的实例被认为是不良实践。请记住，这是用于教学的演示代码，以这种方式使用它可以使演示代码更简洁。你将在关于 Windows Presentation Foundation 和 ASP.NET Core 的章节中看到如何正确实例化派生 `DbContext` 类。

以下 `ApplicationDbContextFactory` 类使用 `CreateDbContext()` 方法为 `ApplicationDbContext` 类创建一个强类型的 `DbContextOptionsBuilder`，将数据库提供程序设置为 SQL Server 提供程序（使用第 [20](https://doi.org/10.1007/978-1-4842-7869-7_20) 章中的 Docker 实例连接字符串），然后创建并返回一个新的 `ApplicationDbContext` 实例：

```csharp
namespace AutoLot.Samples;

public class ApplicationDbContextFactory : IDesignTimeDbContextFactory<ApplicationDbContext>
{
    public ApplicationDbContext CreateDbContext(string[] args)
    {
        var optionsBuilder = new DbContextOptionsBuilder<ApplicationDbContext>();
        var connectionString = @"server=.,5433;Database=AutoLotSamples;User Id=sa;Password=P@ssw0rd;Encrypt=False;";
        optionsBuilder.UseSqlServer(connectionString);
        Console.WriteLine(connectionString);
        return new ApplicationDbContext(optionsBuilder.Options);
    }
}
```

> **注意**：这些示例中使用的数据库名称是 `AutoLotSamples`，而不是第 [20](https://doi.org/10.1007/978-1-4842-7869-7_20) 章中使用的 `AutoLot`。`AutoLot` 数据库将从第 [20](https://doi.org/10.1007/978-1-4842-7869-7_20) 章开始更新为其最终形式。

再次强调，上下文工厂是为 EF Core 命令行界面设计的，用于创建派生 `DbContext` 类的实例，而不是用于生产环境。命令行界面在执行创建或应用数据库迁移等操作时使用该工厂。不希望在生成环境中使用它的一个主要原因是硬编码的连接字符串。由于这是设计时使用，使用指向开发数据库的固定连接字符串是完全可行的。

`CreateDbContext()` 方法接受一个字符串数组作为参数。虽然在早期版本中未使用，但从 EF Core 5 开始，支持从命令行向 `IDesignTimeDbContextFactory` 的 `CreateDbContext()` 方法传递参数。

## `OnModelCreating`

基类 `DbContext` 公开了 `OnModelCreating` 方法，用于使用 Fluent API 塑造实体。这将在本章后面深入介绍，但现在，请将以下代码添加到 `ApplicationDbContext` 类中：

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // Fluent API calls go here
}
```

## 保存更改

要持久化对实体的任何更改（添加、更新或删除），请调用派生 `DbContext` 上的 `SaveChanges()`（或 `SaveChangesAsync()`）方法。`SaveChanges()`/`SaveChangesAsync()` 方法将数据库调用包装在隐式事务中，并将其作为工作单元持久化。事务将在下一节介绍，变更跟踪器将在本节后面介绍。

将以下全局 using 语句添加到 `GlobalUsings.cs` 文件中：

```csharp
global using AutoLot.Samples;
```

清除 `Program.cs` 文件中的所有代码，并将其更新为以下内容：

```csharp
Console.WriteLine("Fun with Entity Framework Core");

static void SampleSaveChanges()
{
    //The factory is not meant to be used like this, but it's demo code :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    //make some changes
    context.SaveChanges();
}
```

在本章（以及本书）的其余部分，将有许多保存更改的示例。

## 事务和保存点支持

如前所述，EF Core 将对 `SaveChanges()`/`SaveChangesAsync()` 的每次调用包装在隐式事务中。默认情况下，该事务使用数据库的隔离级别。为了获得更多控制，你可以将派生 `DbContext` 加入显式事务，而不是使用默认的隐式事务。要在显式事务中执行，请使用派生 `DbContext` 的 `Database` 属性创建一个事务。照常执行操作，然后提交或回滚事务。以下代码片段演示了这一点：

```csharp
static void TransactedSaveChanges()
{
    //The factory is not meant to be used like this, but it's demo code :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    using var trans = context.Database.BeginTransaction();
    try
    {
        //Create, change, delete stuff
        context.SaveChanges();
        trans.Commit();
    }
    catch (Exception ex)
    {
        trans.Rollback();
    }
}
```

EF Core 5 中引入了 EF Core 事务的保存点。当调用 `SaveChanges()`/`SaveChangesAsync()` 并且事务已在进行中时，EF Core 会在该事务中创建一个保存点。如果调用失败，事务将回滚到保存点，而不是事务的开始。保存点也可以通过调用事务上的 `CreateSavePoint()` 和 `RollbackToSavepoint()` 以编程方式管理，如下所示：

```csharp
static void UsingSavePoints()
{
    //The factory is not meant to be used like this, but it's demo code :-)
    var context = new ApplicationDbContextFactory().CreateDbContext(null);
    using var trans = context.Database.BeginTransaction();
    try
    {
        //Create, change, delete stuff
        trans.CreateSavepoint("check point 1");
        context.SaveChanges();
        trans.Commit();
    }
    catch (Exception ex)
    {
        trans.RollbackToSavepoint("check point 1");
    }
}
```

## 显式事务和执行策略



