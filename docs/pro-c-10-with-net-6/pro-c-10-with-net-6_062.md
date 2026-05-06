# ADO.NET 与 Entity Framework Core

`ADO.NET` 是 `.NET` 平台的原生数据访问技术。在本章中，你首先学习了数据提供程序的作用，它们本质上是几个抽象基类（位于 `System.Data.Common` 命名空间）和接口类型（位于 `System.Data` 命名空间）的具体实现。你还了解到，可以使用 `ADO.NET` 数据提供程序工厂模型构建与提供程序无关的代码库。

你还学习了如何使用连接对象、事务对象、命令对象和数据读取器对象来执行选择、更新、插入和删除记录的操作。此外，请回想一下，命令对象支持一个内部参数集合，你可以使用它为 SQL 查询增加一些类型安全性；在触发存储过程时，这些参数也证明非常有用。

接下来，你学习了如何使用事务来保护数据操作代码，本章最后介绍了如何使用 `SqlBulkCopy` 类通过 `ADO.NET` 将大量数据加载到 SQL Server 中。

## 第 21 章：Entity Framework Core 简介

上一章探讨了 `ADO.NET` 的基础知识。如你所见，`ADO.NET` 使 `.NET` 程序员能够处理关系数据。虽然 `ADO.NET` 是处理数据的*有效*工具，但它不一定是*高效*的工具。我所说的效率是指*开发人员*的效率。为了提高开发人员的效率，微软在 `.NET 3.5 Service Pack 1` 中引入了一个新的数据访问框架，称为 *Entity Framework*（或简称为 *EF*）。

`EF` 提供了一种能力，可以使用直接映射到应用程序中业务对象（或领域对象）的对象模型与关系数据库中的数据进行交互。例如，你可以操作一组强类型对象（称为*实体*），而不是将一批数据视为行和列的集合。这些实体保存在支持 LINQ 的专用集合类中，从而可以使用 C# 代码执行数据访问操作。这些集合类使用你在第 [13](https://doi.org/10.1007/978-1-4842-7869-7_13) 章中学到的相同 LINQ 语法提供对数据存储的查询。

除了将数据作为应用程序领域模型（而不是规范化的数据库模型）进行处理之外，`EF` 还提供了诸如状态跟踪、工作单元操作和内置事务支持等效率特性。

`Entity Framework Core` 是对 `Entity Framework 6` 的完全重写。它构建在 `.NET 6` 框架之上，使 `EF Core` 能够在多个平台上运行。重写 `EF Core` 使得团队能够为 `EF Core` 添加在 `EF 6` 中无法合理实现的新功能和性能改进。

从头开始重新创建一个完整的框架需要仔细审视哪些功能将在新框架中得到支持，哪些功能将被舍弃。`EF 6` 中未包含在 `EF Core` 中（并且不太可能添加）的功能之一是对实体设计器的支持。`EF Core` 仅支持所谓的*代码优先*开发。这个名称实际上很糟糕，因为它暗示你不能将 `EF Core` 与现有数据库一起使用。它真正的意思是“没有设计器”，但这不是被选中的名称。`EF Core` 可以与现有数据库一起使用，这些数据库可以搭建（scaffold）成实体类和派生的 `DbContext`，或者你可以使用 `EF Core` 从你的实体类和派生的 `DbContext` 创建/更新数据库。我稍后将介绍这两种情况。

随着每个版本的发布，`EF Core` 都添加了更多 `EF 6` 中已有的功能，以及 `EF 6` 中从未有过的新功能。3.1 版本显著缩短了 `EF Core`（与 `EF 6` 相比）缺少的基本功能列表，而 5.0 版本进一步缩小了差距。`EF Core 6.0` 的发布巩固了该框架，现在，对于大多数项目来说，`EF Core` 拥有你需要的一切。

本章和接下来的三章将向你介绍如何使用 `EF Core` 进行数据访问。你将学习以下内容：创建领域模型、将实体类和属性映射到数据库表和列、实现更改跟踪、使用 `EF Core` 命令行界面（CLI）进行搭建和迁移，以及 `DbContext` 类的作用。你还将学习如何使用导航属性关联实体、事务和并发检查，仅举几个所探讨的特性。

关于 `EF Core` 的第四章也是最后一章，通过一系列集成测试来实践数据访问层。这些测试演示了如何使用 `EF Core` 执行创建、读取、更新和删除（CRUD）操作。

完成这些章节后，你将拥有 `AutoLot` 数据库数据访问层的最终版本。在我们深入探讨 `EF Core` 之前，先来谈谈对象关系映射器的一般概念。

© Andrew Troelsen, Phil Japikse 2022  
A. Troelsen and P. Japikse, *Pro C# 10 with .NET 6*, [`doi.org/10.1007/978-1-4842-7869-7_21`](https://doi.org/10.1007/978-1-4842-7869-7_21)

> **注意** 仅仅四章远不足以涵盖 `Entity Framework Core` 的全部内容，因为整本书（有些和本书一样厚）都只专注于 `EF Core`。这些章节的目的是为你提供实用的知识，帮助你开始将 `EF Core` 用于业务线应用程序。

## 对象关系映射器

`ADO.NET` 为你提供了一种结构，让你可以使用连接、命令和数据读取器来选择、插入、更新和删除数据。虽然这很好，但 `ADO.NET` 的这些方面迫使你以与物理数据库模式紧密耦合的方式处理获取的数据。例如，回想一下，当从数据库获取记录时，你需要打开一个连接，创建并执行一个命令对象，然后使用数据读取器遍历每条记录，并使用特定于数据库的列名。

当你使用 `ADO.NET` 时，必须始终注意后端数据库的物理结构。你必须知道每个数据表的模式，编写可能很复杂的 SQL 查询来与数据表交互，跟踪对检索（或添加）数据的更改等。这可能会迫使你编写一些相当冗长的 C# 代码，因为 C# 本身不能直接使用数据库模式的语言。

更糟糕的是，物理数据库通常的构建方式完全侧重于数据库结构，例如外键、视图、存储过程和数据库规范化，而不是面向对象编程。

应用程序开发人员面临的另一个问题是更改跟踪。从数据库获取数据只是过程的一步，但任何更改、添加和/或删除都必须由开发人员跟踪，以便它们可以持久化回数据存储。

`.NET` 中*对象关系映射*框架（通常称为 ORM）的出现，通过为开发人员管理大部分 CRUD 数据访问任务，极大地增强了数据访问能力。开发人员创建 `.NET` 对象和关系数据库之间的映射，ORM 管理连接、查询生成、更改跟踪和数据持久化。这使得开发人员可以专注于应用程序的业务需求。

> **注意** 重要的是要记住，ORM 并不是骑在彩虹上的魔法独角兽。每个决策都涉及权衡。ORM 减少了开发人员创建数据访问层的工作量，但如果使用不当，也可能引入性能和扩展性问题。将 ORM 用于 CRUD 操作，并将数据库的强大功能用于基于集合的操作。



尽管不同的 ORM 在操作方式和使用上略有差异，但它们本质上拥有相同的组成部分，并追求同一个目标——让数据访问操作更简单。实体（`Entities`）是映射到数据库表的类。一种专门的集合类型包含一个或多个实体。变更追踪机制（`ChangeTracker`）追踪实体的状态以及对其所做的任何更改、添加和/或删除操作，而一个核心构造则像总指挥一样控制着所有操作。

### 理解 Entity Framework Core 的角色

在底层，`EF Core`使用了你在前一章中已经研究过的`ADO.NET`基础设施。与任何对数据存储的`ADO.NET`交互一样，`EF Core`使用`ADO.NET`数据提供程序与数据存储进行交互。在`ADO.NET`数据提供程序能被`EF Core`使用之前，它必须被更新以完全集成到`EF Core`中。由于这种附加功能，可用的`EF Core`数据提供程序可能比`ADO.NET`数据提供程序少。

`EF Core`使用`ADO.NET`数据库提供程序模式的好处在于，它使你能够在同一个项目中结合`EF Core`和`ADO.NET`数据访问范式，从而增强你的能力。例如，使用`EF Core`为大容量复制操作提供连接、模式和表名，利用了`EF Core`的映射能力和内置于`ADO.NET`中的`BCP`功能。这种混合方法使`EF Core`成为你工具箱中的又一个工具。

当你看到大量基本的数据访问管道以一种便捷高效的方式为你处理时，`EF Core`很可能会成为你进行数据访问的首选机制。

> **注意** 许多第三方数据库（例如，Oracle 和 MySQL）都提供了支持`EF`的数据提供程序。如果你没有使用 SQL Server，请咨询你的数据库供应商以获取详细信息，或导航至 [`docs.microsoft.com/en-us/ef/core/providers`](https://docs.microsoft.com/en-us/ef/core/providers) 查看可用`EF Core`数据提供程序的列表。

`EF Core`最适合应用于表单驱动数据（或 API 驱动数据）的开发场景。使用工作单元模式对少量实体进行操作以确保一致性，是`EF Core`的最佳应用点。它不太适合大规模数据操作，例如提取-转换-加载（`ETL`）数据仓库应用程序或大型报表场景。

### Entity Framework 的构建块

`EF Core`的主要组件包括`DbContext`、`ChangeTracker`、专门的集合类型`DbSet`、数据库提供程序以及应用程序的实体。要学习本章，请创建一个名为`AutoLot.Samples`的新控制台应用程序，并添加`Microsoft.EntityFrameworkCore`、`Microsoft.EntityFrameworkCore.Design`和`Microsoft.EntityFrameworkCore.SqlServer`包。记得在项目文件中禁用可为空引用类型：

```xml
<PropertyGroup>
  <OutputType>Exe</OutputType>
  <TargetFramework>net6.0</TargetFramework>
  <ImplicitUsings>enable</ImplicitUsings>
  <Nullable>disable</Nullable>
</PropertyGroup>
```

`Microsoft.EntityFrameworkCore`包提供了`EF Core`的通用功能。`Microsoft.EntityFrameworkCore.SqlServer`包提供了 SQL Server 数据提供程序，而`Microsoft.EntityFrameworkCore.Design`包是`EF Core`命令行工具所必需的。

> **注意** 如果你更喜欢使用 NuGet 包管理器控制台来运行`EF Core`命令，请安装`Microsoft.EntityFrameworkCore.Tools`包。本文不介绍 NuGet 风格的命令，因为 CLI 在所有平台上都能工作，并且不依赖于 Visual Studio。

添加一个名为`GlobalUsings.cs`的新文件，清除模板代码，并将文件更新为以下内容：

```csharp
global using Microsoft.EntityFrameworkCore;
global using Microsoft.EntityFrameworkCore.ChangeTracking;
global using Microsoft.EntityFrameworkCore.Design;
global using Microsoft.EntityFrameworkCore.Metadata;
global using Microsoft.EntityFrameworkCore.Metadata.Builders;
global using System.ComponentModel.DataAnnotations;
global using System.ComponentModel.DataAnnotations.Schema;
```

### DbContext 类

`DbContext`类是`EF Core`的总指挥组件，并通过`Database`属性提供对数据库的访问。`DbContext`管理`ChangeTracker`实例，公开用于访问 Fluent API 的虚拟方法`OnModelCreating()`，包含所有`DbSet<T>`属性，并提供`SaveChanges`方法以将数据持久化到数据存储。它不是直接使用的，而是通过一个继承自`DbContext`的自定义类来使用。正是在这个派生类中放置了`DbSet<T>`属性。

表 21-1 展示了`DbContext`的一些常用成员。

**表 21-1. DbContext 的常用成员**

| DbContext 的成员 | 作用 |
| :--- | :--- |
| `Database` | 提供对数据库相关信息和功能的访问，包括执行 SQL 语句。 |
| `Model` | 关于实体形状、实体间关系以及它们如何映射到数据库的元数据。**注意：** 此属性通常不直接交互。 |
| `ChangeTracker` | 提供对此`DbContext`正在追踪的实体实例的信息和操作的访问。 |
| `DbSet<T>` | 并非`DbContext`的真正成员，而是添加到自定义派生`DbContext`类中的属性。这些属性的类型为`DbSet<T>`，用于查询和保存应用程序实体的实例。针对`DbSet<T>`属性的 LINQ 查询会被转换为 SQL 查询。 |
| `Entry()` | 提供对实体的变更追踪信息和操作的访问，例如显式加载相关实体或更改`EntityState`。也可以在未追踪的实体上调用，以将其状态更改为已追踪。 |
| `Set<TEntity>()` | 创建一个`DbSet<T>`属性的实例，可用于查询和持久化数据。 |
| `SaveChanges()` / `SaveChangesAsync()` | 将所有实体更改保存到数据库，并返回受影响的行数。在事务（隐式或显式）中执行。 |
| `Add()` / `AddRange()` | 用于添加、更新和删除实体实例的方法。只有在`SaveChanges()`成功执行时，更改才会被持久化。也提供异步版本。**注意：** 虽然这些方法在派生`DbContext`上可用，但通常直接在`DbSet<T>`属性上调用。 |
| `Update()` / `UpdateRange()` | 同上。 |
| `Remove()` / `RemoveRange()` | 同上。 |
| `Find()` | 根据给定的主键值查找指定类型的实体。也提供异步版本。**注意：** 虽然这些方法在派生`DbContext`上可用，但通常直接在`DbSet<T>`属性上调用。 |
| `Attach()` / `AttachRange()` | 开始追踪一个实体（或实体列表）。也提供异步版本。**注意：** 虽然这些方法在派生`DbContext`上可用，但通常直接在`DbSet<T>`属性上调用。 |
| `SavingChanges()` | 在调用`SaveChanges()` / `SaveChangesAsync()`开始时触发的事件。 |
| `SavedChanges()` | 在调用`SaveChanges()` / `SaveChangesAsync()`结束时触发的事件。 |
| `SaveChangesFailed` | 当调用`SaveChanges()` / `SaveChangesAsync()`失败时触发的事件。 |
| `OnModelCreating()` | 在模型已初始化但尚未最终确定时调用。Fluent API 的方法放置在此方法中以最终确定模型的形状。 |
| `OnConfiguring()` | 用于创建或修改`DbContext`选项的构建器。每次创建`DbContext`实例时执行。**注意：** 建议不要使用此方法，而应使用`DbContextOptions`在运行时配置`DbContext`实例，并在设计时使用`IDesignTimeDbContextFactory`实例。 |

### 创建派生 DbContext



