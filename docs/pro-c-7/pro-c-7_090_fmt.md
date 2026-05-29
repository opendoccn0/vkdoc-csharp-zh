# EF Core 特性概述

EF 6 的某些特性将不再延续，部分特性已经完成，还有更多特性仍在开发中。EF Core 中还引入了许多新特性和性能增强。

如前所述，EF Core 代表了该框架的全新代码库。这为团队提供了添加在 EF 6 中实现起来过于困难或成本过高的特性的机会，但也意味着团队需要做大量的追赶工作。

> **注意**
> 每个版本都会添加新特性，并且团队在保持文档更新方面做得非常出色。如需比较 EF 6 与 EF Core，请访问 [`https://docs.microsoft.com/en-us/ef/efcore-and-ef6/`](https://docs.microsoft.com/en-us/ef/efcore-and-ef6/)。此外，路线图在 GitHub 网站上公开，位于 [`https://github.com/aspnet/EntityFrameworkCore/wiki/Roadmap`](https://github.com/aspnet/EntityFrameworkCore/wiki/Roadmap)。

## 未复制的特性

幸运的是，这个列表很短。未移植到 EF Core 的主要特性是 EF 可视化设计器和 EDMX 建模特性。虽然可视化设计器在 EF 采用的早期满足了需求，但现代开发者正在转向 `Code First` 范式，远离设计器生成的模型。替换这个使用率逐渐下降的特性所需的工作量，会阻碍团队发布大量其他特性。因此，EF Core 仅支持 `Code First` 范式。

> **注意**
> 如第 22 章所述，`Code First` 并不意味着你不能使用现有数据库。它实际上意味着“以代码为中心”。你仍然可以从现有数据库搭建所有 EF 代码，或者从代码创建数据库。

## EF 6 的变更

从表面上看，许多 EF Core 和 EF 6 的特性看起来相同。然而，EF Core 中存在一些细微（以及不那么细微）的变化。EF 自 2008 年以来一直投入生产，团队利用重写的机会，在将许多特性移植到 EF Core 时对其进行了改进。以下是 EF Core 与 EF 6 之间的一些差异：

*   `DbContext` 的创建和配置基于依赖注入，而非简单的继承。
*   安装是模块化的，并且以提供程序为中心。
*   支持的数据注解更少，并且更依赖 `Fluent API`。
*   `DbSet<T>` 和 `Database` API 有所变化，例如添加了 `Update()` 和 `FromSql()` 方法。
*   通过更简洁的代码以及查询改进（如批处理），实现了重大的性能提升。

在构建 `AutoLotDAL` 的 EF Core 版本时，你将逐一检查这些差异。

## EF Core 中的新特性

EF Core 2.0 具有多个 EF 6 中没有的新特性。表 32-1 列出了一些新特性。

**表 32-1.** EF Core 中的部分新特性

| 特性 | 含义 |
| --- | --- |
| 影子状态属性 | 未在模型上定义但可由 EF Core 跟踪和更新的属性。通常用于外键。 |
| 备用键 | 为外键提供非主键目标。 |
| 键生成：客户端 | 允许在客户端生成键值。 |
| 全局查询过滤器 | 允许使用全局查询过滤器，例如软删除或租户 ID。 |
| 支持字段/字段映射 | EF 可以写入字段而不是属性。 |
| 混合客户端-服务器评估 | 允许查询在服务器端代码中混合运行客户端代码。 |
| 使用 `Include()` 和 `ThenInclude()` 的预先加载 | 改进了使用 `ThenInclude()` 的预先加载，以生成更简洁的 LINQ 语句。 |
| 使用 LINQ 的原始 SQL 查询 | 使用 `FromSQL()` 返回跟踪实体。 |
| 语句批处理 | 减少数据库交互的频繁程度，以提高性能。 |
| 标量函数映射 | 将标量函数映射到 C# 函数，以便在查询语句中使用。 |
| SQL Server `LIKE`（特定于提供程序） | 在 LINQ 语句中添加“like”功能。 |
| `DbContext` 池化 | 在 ASP.NET Core 中，池化 `DBContext` 实例以提高性能。 |
| 显式编译查询 | 将 LINQ 查询映射到 C# 函数，以便预编译并提高性能。 |

有关所有这些特性的更多信息，请查阅 [`https://docs.microsoft.com/en-us/ef/#pivot=efcore`](https://docs.microsoft.com/en-us/ef/#pivot=efcore) 上的文档。

## 使用场景

EF Core 可用于任何 `.NET` 应用程序，甚至完整的 `.NET Framework` 应用程序。尽管 EF Core 构建在 `.NET Core` 之上，但你并不局限于 `.NET Core` 应用程序。EF Core 可以与 `ASP.NET MVC 5`、`Web API 2.2` 甚至 `Windows Presentation Foundation` 一起使用。

为什么要在完整的 `.NET Framework` 应用程序中使用 EF Core？原因有很多，包括表 32-1 中显示的所有新特性。但主要原因是性能方面。我曾在生产环境中将 EF Core 与 `MVC 5` 应用程序一起使用，并且看到性能比 EF 6 有显著提升。

这就引出了下一点：EF 6 和 EF Core 可以在同一个应用程序中和谐共存。你需要将 EF 6 上下文和 EF Core 上下文放在不同的程序集中，但它们可以共享相同的模型。

## 创建 AutoLotCoreDAL_Core2

现在是时候构建 `AutoLotDAL` 的 .NET Core 版本了。

### 创建项目和解决方案

首先，创建一个名为 `AutoLotDAL_Core2` 的新 .NET Core 类库项目，如图 32-1 所示。删除默认的 `Class1.cs` 文件。

![A340876_8_En_32_Fig1_HTML.jpg](img/A340876_8_En_32_Fig1_HTML.jpg)

**图 32-1.** 创建初始的 .NET Core 项目和解决方案

向解决方案中添加另一个名为 `AutoLotDAL_Core2.Models` 的 .NET Core 类库，并删除默认的 `Class1.cs` 文件。最后，向解决方案中添加一个名为 `AutoLotDAL_Core2.TestDriver` 的 .NET Core 控制台应用程序。将 `AutoLotDAL.Core2.TestDriver` 项目设置为启动项目。

从 `AutoLotDAL_Core2` 添加对 `AutoLotDAL_Core2.Models` 的引用，并从 `AutoLotDAL_Core2.TestDriver` 添加对 `AutoLotDAL_Core2` 和 `AutoLotDAL_Core2.Models` 的引用。

### 添加 NuGet 包

从 `AutoLotDAL_Core2.Models` 开始，右键单击项目并选择“管理 NuGet 包”。单击左上角的“浏览”，然后输入 `Microsoft.AspNetCore.Mvc.DataAnnotations`。将该包安装到项目中。此包包含 MVC 特定数据注解的 .NET Core 版本，包括更新后的 `MetadataType` 注解，现在称为 `ModelMetaDataType`。

接下来，右键单击 `AutoLotDAL_Core2` 项目并选择“管理 NuGet 包”。与 EF 6 不同，EF Core 是一系列较小的包。使用 EF Core 时必须安装一些主包以及特定于提供程序的包。对于此应用程序，你使用的是 SQL Server 提供程序，因此请安装以下所有包：

*   `Microsoft.EntityFrameworkCore`
*   `Microsoft.EntityFrameworkCore.Design`
*   `Microsoft.EntityFrameworkCore.Relational`
*   `Microsoft.EntityFrameworkCore.SqlServer`
*   `Microsoft.EntityFrameworkCore.Tools`（可选；这允许使用包管理器控制台进行 EF 迁移）