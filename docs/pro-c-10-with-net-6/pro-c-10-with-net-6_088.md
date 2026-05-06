# 构建数据访问层与 Entity Framework Core

在从数据库搭建实体和派生 DbContext 之前，先向 AutoLot 数据库添加一个自定义数据库视图，该视图将在本章后续部分使用。我们现在添加它是为了演示对视图的搭建支持。连接到 AutoLot 数据库（使用 SQL Server Management Studio 或 Azure Data Studio），并执行以下 SQL 语句：

```sql
CREATE VIEW [dbo].[CustomerOrderView]
AS
SELECT dbo.Customers.FirstName, dbo.Customers.LastName, dbo.Inventory.Color,
       dbo.Inventory.PetName, dbo.Makes.Name AS Make
FROM dbo.Orders
INNER JOIN dbo.Customers ON dbo.Orders.CustomerId = dbo.Customers.Id
INNER JOIN dbo.Inventory ON dbo.Orders.CarId = dbo.Inventory.Id
INNER JOIN dbo.Makes ON dbo.Makes.Id = dbo.Inventory.MakeId;
```

> **注意**：在本章 [20](https://doi.org/10.1007/978-1-4842-7869-7_20) 的仓库文件夹中，提供了 Windows 和 Docker 的数据库备份。如果需要还原数据库，请参考第 [20 章](https://doi.org/10.1007/978-1-4842-7869-7_20) 的说明。

## 搭建 DbContext 和实体

下一步是使用 EF Core CLI 工具搭建 AutoLot 数据库。在命令提示符或 Visual Studio 的包管理器控制台中，导航到 `AutoLot.Dal` 项目目录。使用 EF Core CLI 工具将 AutoLot 数据库搭建为实体和派生自 `DbContext` 的类，执行以下命令（根据需要更新连接字符串，所有内容写在一行）：

```
dotnet ef dbcontext scaffold "server=.,5433;Database=AutoLot;User Id=sa;Password=P@ssw0rd;"
Microsoft.EntityFrameworkCore.SqlServer --data-annotations --context ApplicationDb
Context --context-namespace AutoLot.Dal.EfStructures --context-dir EfStructures --no-
onconfiguring --namespace AutoLot.Models.Entities --output-dir ..\AutoLot.Models\
Entities --force
```

上述命令搭建了位于提供的连接字符串处的数据库（示例命令使用了第 [20 章](https://doi.org/10.1007/978-1-4842-7869-7_20) 中 Docker 容器的连接字符串），并使用 SQL Server 数据库提供程序。`--data-annotations` 标志用于优先使用数据注解（而非 Fluent API）。`--context` 指定上下文名称，`--context-namespace` 指定上下文的命名空间，`--context-dir` 指定搭建上下文的目录（相对于当前项目），`--no-onconfiguring` 阻止搭建 `OnConfiguring` 方法，`--output-dir` 是实体的输出目录（相对于项目目录），`-n` 指定实体的命名空间。此命令将所有实体放置在 `AutoLot.Models` 项目的 `Entities` 文件夹中，并将 `ApplicationDbContext.cs` 类放置在 `AutoLot.Dal` 项目的 `EfStructures` 文件夹中。最后一个选项（`--force`）用于强制覆盖任何现有文件。

> **注意**：EF Core CLI 命令已在第 [21 章](https://doi.org/10.1007/978-1-4842-7869-7_21) 中详细讲解。

## 检查结果

运行命令将数据库搭建为 C# 类后，你将在 `AutoLot.Models` 项目（`Entities` 文件夹）中看到六个实体，并在 `AutoLot.Dal` 项目（`EfStructures` 文件夹）中看到一个派生的 `DbContext`。每个表都被搭建为一个 C# 实体类，并作为 `DbSet<T>` 属性添加到派生的 `DbContext` 上。视图被搭建为无键实体，添加为 `DbSet<T>`，并使用 Fluent API 映射到相应的数据库视图。

我们使用的搭建命令指定了 `--data-annotations` 标志，以优先使用注解而非 Fluent API。在检查搭建的类时，你会注意到注解存在一些遗漏。例如，`TimeStamp` 属性没有 `[Timestamp]` 特性，而是在 Fluent API 中配置为 `RowVersion` 并发令牌。

> **注意**：在我看来，在类中包含注解比将所有配置放在 Fluent API 中使代码更具可读性。如果你更喜欢使用 Fluent API，请从命令中移除 `--data-annotations` 选项。

## 切换到 Code First

现在已将数据库搭建为派生的 `DbContext` 和实体，是时候从数据库优先切换到代码优先了。这个过程并不复杂，但也不应频繁进行。最好确定一种范式并坚持下去。大多数敏捷团队更喜欢代码优先，因为应用程序及其实体的新兴设计会流入数据库。我们在此遵循的过程模拟了使用 EF Core 针对现有数据库启动新项目。

从数据库优先切换到代码优先的步骤包括：创建 DbContext 工厂（用于 CLI 工具）、为对象图的当前状态创建初始迁移，然后删除数据库并通过迁移或“伪造”应用（通过欺骗 EF Core）重新创建数据库。

### 创建 DbContext 设计时工厂

回顾之前的 EF Core 章节，`IDesignTimeDbContextFactory` 被 EF Core CLI 工具用于创建派生 `DbContext` 类的实例。在 `AutoLot.Dal` 项目的 `EfStructures` 目录中创建一个名为 `ApplicationDbContextFactory.cs` 的新类文件。

工厂的详细信息已在上一章中介绍，因此这里仅列出代码。确保将连接字符串更新为与你的环境匹配。

```csharp
namespace AutoLot.Dal.EfStructures;

public class ApplicationDbContextFactory : IDesignTimeDbContextFactory<ApplicationDbContext>
{
    public ApplicationDbContext CreateDbContext(string[] args)
    {
        var optionsBuilder = new DbContextOptionsBuilder<ApplicationDbContext>();
        var connectionString = @"server=.,5433;Database=AutoLot;User Id=sa;Password=P@ssw0rd;";
        optionsBuilder.UseSqlServer(connectionString);
        Console.WriteLine(connectionString);
        return new ApplicationDbContext(optionsBuilder.Options);
    }
}
```

### 创建初始迁移

回想一下，第一次迁移将创建三个文件：迁移本身的两个文件和完整的模型快照。在命令提示符（位于 `AutoLot.Dal` 目录）中输入以下命令，以创建一个名为 `Initial` 的新迁移（使用刚刚搭建的 `ApplicationDbContext` 实例），并将迁移文件放置在 `AutoLot.Dal` 项目的 `EfStructures\Migrations` 文件夹中：

```
dotnet ef migrations add Initial -o EfStructures\Migrations -c AutoLot.Dal.EfStructures.ApplicationDbContext
```

> **注意**：在创建并应用第一次迁移之前，确保不对搭建的文件或数据库进行任何更改。任何一方的更改都会导致代码和数据库不同步。一旦应用，所有对数据库的更改都需要通过 EF Core 迁移完成。

要确认迁移已创建并等待应用，请执行 `list` 命令：

```
dotnet ef migrations list -c AutoLot.Dal.EfStructures.ApplicationDbContext
```

结果将显示 `Initial` 迁移处于待处理状态（你的时间戳会不同）。由于 `CreateDbContext()` 方法中的 `Console.WriteLine()`，连接字符串会显示在输出中。

```
Build started...
Build succeeded.
server=.,5433;Database=AutoLot;User Id=sa;Password=P@ssw0rd;
20210703194100_Initial (Pending)
```

### 应用迁移

将迁移应用到数据库的最简单方法是删除数据库并重新创建。如果可以选择此方法，你可以输入以下命令并继续下一节：

```
dotnet ef database drop -f
dotnet ef database update Initial -c AutoLot.Dal.EfStructures.ApplicationDbContext
```

如果删除并重新创建数据库不可行（例如，它是 Azure SQL 数据库），则 EF...



