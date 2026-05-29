# .NET Core 迁移指南

如果你打算使用 .NET Core 命令行界面（CLI）进行迁移，则最后一项不是必需的。最后的更改是将 .NET Core 版本的 `Microsoft.EntityFramework.Tools` 添加到项目文件中。不幸的是，这必须手动完成。Visual Studio 通过允许在 IDE 中直接编辑项目文件使这变得更容易。右键单击项目并选择 `Edit AutoLotDAL_Core2.csproj`。这将在 Visual Studio 编辑器中打开项目文件。将以下标记添加到项目文件中（你必须将其放在自己的 `ItemGroup` 中）。这允许从任何命令行直接运行 EF 命令。

## 添加模型类

我将使用第 29 章版本的 `AutoLotDAL` 中的相同模型类。如果你一直在跟随本书学习，你可以从该项目中复制模型类（确保更改命名空间），或者你可以从第 32 章的下载文件中获取它们。如果你使用的是第 29 章的版本，则需要为 .NET Core 进行一些更改。如果你想从头开始创建它们，完整的类将在接下来的章节中列出。

### `EntityBase.cs` 类

在 `AutoLotDAL_Core2.Models` 项目中，创建一个名为 `Base` 的文件夹，并添加一个名为 `EntityBase.cs` 的文件。删除初始代码并将以下内容添加到文件中：

```csharp
using System.ComponentModel.DataAnnotations;
namespace AutoLotDAL_Core2.Models.Base
{
public class EntityBase
{
[Key]
public int Id { get; set; }
[Timestamp]
public byte[] Timestamp { get; set; }
}
}
```

主键（`Id`）将是 SQL Server 中的一个序列，而 `Timestamp` 列将用于并发检查。它们的工作方式与 EF 6 版本相同。

### `CreditRisk.cs` 类

在 Models 项目中添加一个名为 `CreditRisk.cs` 的新文件。删除现有代码并将其替换为以下内容：

```csharp
using System.ComponentModel.DataAnnotations;
using AutoLotDAL_Core2.Models.Base;
namespace AutoLotDAL_Core2.Models
{
public partial class CreditRisk : EntityBase
{
[StringLength(50)]
public string FirstName { get; set; }
[StringLength(50)]
public string LastName { get; set; }
}
}
```

注意从第 29 章代码中删除了 `Index` 数据注解。多列索引无法在 EF Core 中使用数据注解进行配置；它们必须使用 Fluent API 进行配置，你稍后将进行此操作。

### `Customer` 类

添加一个名为 `Customer.cs` 类的新文件，清除现有代码，并将其替换为以下内容：

```csharp
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using AutoLotDAL_Core2.Models.Base;
namespace AutoLotDAL_Core2.Models
{
public partial class Customer : EntityBase
{
[StringLength(50)]
public string FirstName { get; set; }
[StringLength(50)]
public string LastName { get; set; }
public List<Order> Orders { get; set; } = new List<Order>();
[NotMapped]
public string FullName => $"{FirstName} {LastName}";
}
}
```

注意与 EF 6 版本相比有两个变化。第一个是删除了 `virtual` 关键字。`virtual` 关键字使 EF 6 能够延迟加载数据，并且由于 EF Core 尚不支持延迟加载，因此可以删除该修饰符。

第二个变化是 `Orders` 属性被定义为 `List<Order>` 而不是 `ICollection<Order>`/`HashSet<Order>` 组合。这是 EF Core 中细微改进之一，即集合可以是简单的 `List<T>` 类型。

### `Inventory` 类

添加一个名为 `Inventory.cs` 类的新文件，清除现有代码，并将其替换为以下内容：

```csharp
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
using AutoLotDAL_Core2.Models.Base;
namespace AutoLotDAL_Core2.Models
{
[Table("Inventory")]
public partial class Inventory : EntityBase
{
[StringLength(50)]
public string Make { get; set; }
[StringLength(50)]
public string Color { get; set; }
[StringLength(50)]
public string PetName { get; set; }
public List<Order> Orders { get; set; } = new List<Order>();
}
}
```

同样，`Orders` 属性被定义为 `List<Order>` 而不是 `ICollection<Order>`/`HashSet<Order>` 组合。

### `InventoryMetaData` 类

添加一个名为 `MetaData` 的新文件夹，并在该文件夹中添加一个名为 `InventoryMetaData.cs` 的新文件。再次清除现有代码，并将其替换为以下内容：

```csharp
using System.ComponentModel.DataAnnotations;
namespace AutoLotDAL_Core2.Models.MetaData
{
public class InventoryMetaData
{
[Display(Name = "Pet Name")]
public string PetName;
[StringLength(50, ErrorMessage = "Please enter a value less than 50 characters long.")]
public string Make;
}
}
```

### `InventoryPartial` 类

回到项目的主目录，添加一个名为 `InventoryPartial.cs` 的新文件，清除现有代码，并将其替换为以下内容：

```csharp
using System.ComponentModel.DataAnnotations.Schema;
using AutoLotDAL_Core2.Models.MetaData;
using Microsoft.AspNetCore.Mvc;
namespace AutoLotDAL_Core2.Models
{
[ModelMetadataType(typeof(InventoryMetaData))]
public partial class Inventory
{
public override string ToString()
{
// Since the PetName column could be empty, supply
// the default name of **No Name**.
return $"{this.PetName ?? "**No Name**"} is a {this.Color} {this.Make} with ID {this.Id}.";
}
[NotMapped]
public string MakeColor => $"{Make} + ({Color})";
}
}
```

注意属性名称更改为 `ModelMetadataType`（来自 `MetadataType`）以及包含该注解的更新命名空间 `Microsoft.AspNetCore.Mvc`。

### `Order` 类

对于最后一个模型，添加一个名为 `Order.cs` 的新文件，清除现有代码，并将其替换为以下内容：

```
using System.ComponentModel.DataAnnotations.Schema;
using AutoLotDAL_Core2.Models.Base;
namespace AutoLotDAL_Core2.Models
{
public partial class Order : EntityBase
{
public int CustomerId { get; set; }
public int CarId { get; set; }
[ForeignKey(nameof(CustomerId))]
public Customer Customer { get; set; }
[ForeignKey(nameof(CarId))]
public Inventory Car { get; set; }
}
}
```

唯一的变化是从两个导航属性中删除了 `virtual` 修饰符。

## 创建 `AutoLotContext`

在 `AutoLotDAL_Core2` 项目中创建一个名为 `EF` 的新文件夹。在该文件夹中，添加一个名为 `AutoLotContext.cs` 的新类。将以下 `using` 语句添加到文件顶部：

```
using System;
using AutoLotDAL_Core2.Models;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Diagnostics;
```

使该类为公共类并继承 `DbContext`，如下所示：

```
public class AutoLotContext : DbContext
```

在 EF Core 中，`DbContext` 派生类的工作方式有一些变化，主要围绕支持依赖注入和配置。EF Core 中的 `DbContext` 派生类不是通过将连接字符串名称传递给基类的默认构造函数来配置的，而是通过注入到构造函数中的 `DbContextOptions` 实例来配置的。创建一个如下所示的新构造函数：

```
public AutoLotContext(DbContextOptions options) : base(options)
{
}
```

`DbContextOptions` 实例由 `DbContextOptionsBuilder` 类创建，它允许你指定数据库提供程序、连接字符串以及任何提供程序特定的选项。由于它被注入到类中，因此可以在运行时更改提供程序。虽然从 SQL Server 切换到 Oracle 可能不切实际（因为可能涉及太多其他考量），但切换到新的 `InMemory` 提供程序效果很好。该提供程序非常适合作为数据访问层的测试工具，无需物理数据库。

除了依赖注入（DI）支持外，`OnConfiguring()` 基方法中还内置了一个回退机制。该方法暴露了一个 `DbContextOptionsBuilder`，可用于确认上下文是否已配置，如果未配置，则允许你进行配置。添加以下代码（后续将进行讨论）：

```
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
{
if (!optionsBuilder.IsConfigured)
{
var connectionString = @"server=(LocalDb)\MSSQLLocalDB;database=AutoLotCore2;
integrated security=True; MultipleActiveResultSets=True;App=EntityFramework;";
optionsBuilder.UseSqlServer(connectionString, options => options.EnableRetryOnFailure())
.ConfigureWarnings(warnings=>warnings.Throw(RelationalEventId.QueryClientEvaluationWarning));
}
}
```

`IsConfigured` 属性在构造函数中配置上下文时设置为 `true`，否则设置为 `false`。接下来的两节将解释配置的设置。

### 注意

在第 22 章中，连接字符串使用了 `data source` 和 `initial catalog`，而不是 `server` 和 `database`。两者都有效，但新方式是未来推荐的格式。

## 连接弹性

启用连接弹性后，EF 会在发生某些瞬时错误时自动重试数据库操作。这些重试尝试会进行一定次数，每次重试之间会有设定的延迟。这可以改善用户体验，减少因连接短暂故障（例如）而导致的失败。

你可以创建自定义执行策略，但对于 SQL Server，无需这样做，因为团队已经为你提供了 `SqlServerRetryingExecutionStrategy`。此外，提供程序团队还启用了一个快捷方式，可以将此执行策略添加到你的连接中。通过添加以下 `DbContext` 选项，瞬态 SQL Server 和/或 SQL Azure 错误将最多重试六次（该次数和每次重试之间的延迟均可配置）：

```
options => options.EnableRetryOnFailure()
```

`SqlServerRetryingExecutionStrategy` 可以配置为设置最大重试限制、设置每次重试之间的延迟，以及在默认错误之外添加其他需要重试的错误。

如果超过重试限制，EF 将抛出 `RetryLimitExceededException`。在你的仓库中捕获此错误，使你能够根据应用程序要求采取相应操作。

## 混合客户端与服务器评估

回顾第 22 章，EF 6 查询直到通过使用 `First()` 或类似的 LINQ 命令进行迭代时才会执行。还要记住，LINQ 语句不能混合服务器端和客户端处理。从 EF Core 1.0 开始，EF Core 中这一点有所不同。混合客户端和服务器评估是 EF Core 的一项功能，允许 LINQ 语句同时使用服务器端和客户端代码。

使用混合查询评估时，如果 EF 检测到客户端调用，它将执行查询的服务器端部分，返回该调用产生的数据，然后在客户端侧本质上使用 LINQ to Objects。虽然这可能有益，但如果 LINQ 操作的顺序不正确，也可能导致问题。

例如，假设你有一个表，其中字段定义为 `GUID`，并且你想基于该字段过滤记录。现在假设过滤参数是 `string` 而不是 `GUID`。你可能会认为（我确实这么认为）以下查询可以正常工作：

```
return Table.FirstOrDefault(x => x.TheGuid.ToString() == g)
```

它确实能工作，但效果并不好。将 LINQ 语句转换为 SQL 语句的引擎不理解 `TheGuid.ToString()`，也不会将其转换为 SQL。相反，它会在客户端侧运行该代码。这意味着会检索表中的所有记录，将 `GUID` 转换为字符串（一次一个），然后将其与字符串 `g` 进行比较，直到找到第一个匹配项。

像这样简单的错误可能会严重影响你的应用程序，尤其是当你没有彻底测试数据访问代码时。要将其更改为服务器端执行，请在 LINQ 调用之前将参数 `g` 转换为 GUID，然后进行搜索，如下所示：

```
Guid g = Guid.Parse(guid);
return Table.FirstOrDefault(x => x.Guid == g);
```

这是一个相当微妙的差异，还有许多其他情况可能会让你对客户端评估感到（不愉快地）惊讶。我的建议是，除非有强烈需求，否则远离混合模式评估，并且要像没有明天一样彻底测试你的数据访问代码！

不幸的是，它无法被真正禁用。你能做的最好的事情是在发生混合模式评估时抛出异常。这是 `DbContextOptionsBuilder` 中的最终设置。

```
.ConfigureWarnings(warnings=>warnings.Throw(RelationalEventId.QueryClientEvaluationWarning));
```

启用该设置后，你至少可以在发生混合模式评估时捕获它，并相应地更新你的查询。我将其作为所有应用程序的默认设置，如果发现我的应用程序受益于混合模式的情况，我只需注入一组不同的选项，这些选项在客户端代码执行时不会抛出错误。

## 添加无参构造函数

在本章后面，`AutoLotDAL_Core2.TestDriver` 项目将使用无参构造函数创建 `AutoLotContext` 的新实例。当使用无参构造函数创建上下文类时，会执行 `OnConfiguring()` 回退，在上下文中设置正确的值。

然而，为了使用新的 ASP.NET Core `DbContext` 池功能，你的上下文类只能有一个构造函数，即接受 `DbContextOptions` 实例的那个构造函数。为了同时满足这两个需求，创建一个 `internal` 无参构造函数，如下所示：

```
internal AutoLotContext()
{
}
```

要使用此构造函数并利用`OnConfiguring()`事件处理程序，你需要将`AutoLotDAL_Core2`中的内部项暴露给`AutoLotDAL_Core2.TestDriver`项目。右键单击`AutoLotDAL_Core2`项目，选择“添加新项”。选择“程序集信息文件”，并将其命名为`AssemblyInfo.cs`。清除现有代码，并将其更新为以下内容：

```csharp
using System.Runtime.CompilerServices;
[assembly: InternalsVisibleTo("AutoLotDAL_Core2.TestDriver")]
```

注意：在撰写本文时，Visual Studio 在添加此文件时会抛出错误。忽略它并继续。

## 添加设计时上下文工厂

要运行 EF 迁移，你的上下文类需要有一个公共无参构造函数，或者实现`IDesignTimeDbContextFactory<TContext>`。由于公共无参构造函数会阻止使用`DbContext`池，你需要添加一个实现`IDesignDbTimeContextFactory<TContext>`接口的类。该接口有一个方法`CreateDbContext()`。如果 EF 迁移引擎在与所使用的上下文相同的程序集中找到此接口的实例，它将使用`CreateDbContext()`方法创建上下文，而不会使用公共构造函数。