# 迁移

用于管理迁移的命令。子命令包括 `add`、`list`、`remove` 和 `script`。

EF Core 命令在 .NET 项目文件上执行。目标项目需要引用 EF Core 工具 NuGet 包 `Microsoft.EntityFrameworkCore.Design`。这些命令操作于命令运行所在目录下的项目文件，或者通过命令行选项引用的其他目录中的项目文件。

对于需要派生 `DbContext` 类实例的 EF Core CLI 命令（`Database` 和 `Migrations`），如果项目中只有一个，则会使用该实例。如果有多个，则需要在命令行选项中指定 `DbContext`。如果能够找到实现 `IDesignTimeDbContextFactory<TContext>` 接口的类实例，则派生 `DbContext` 类将通过该实例进行实例化。如果工具找不到，则派生 `DbContext` 将使用无参构造函数进行实例化。如果两者都不存在，命令将失败。请注意，使用无参构造函数（而不是接受 `DbContextOptions<T>` 的构造函数）需要存在 `OnConfiguring` 重写，但这被认为不是一个好的实践。最佳（实际上也是唯一）的选择是为应用程序中的每个派生 `DbContext` 创建一个 `IDesignTimeDbContextFactory<TContext>`。

EF Core 命令有通用的选项可用，如表 21-10 所示。许多命令还有额外的选项或参数。

**表 21-10.** EF Core 命令选项

| 选项（缩写 \|\| 全称） | 含义 |
| --- | --- |
| `--c` \|\| `--context <DBCONTEXT>` | 要使用的完全限定派生 `DbContext` 类。如果项目中存在多个派生 `DbContext`，则此为必填选项。 |
| `-p` \|\| `--project <PROJECT>` | 要使用的项目（文件放置位置）。默认为当前工作目录。 |
| `-s` \|\| `--startup-project <PROJECT>` | 要使用的启动项目（包含派生 `DbContext`）。默认为当前工作目录。 |
| `-h` \|\| `--help` | 显示帮助信息及所有选项。 |
| `-v` \|\| `--verbose` | 显示详细输出。 |

要列出某个命令的所有参数和选项，请在命令窗口中输入 `dotnet ef <command> -h`，如下所示：

```bash
dotnet ef migrations add -h
```

**注意：** 需要特别注意的是，CLI 命令并非 C# 命令，因此转义斜杠和引号的规则不适用。

## 迁移命令

迁移命令用于添加、移除、列出和生成迁移脚本。当迁移应用到数据库时，会在 `__EFMigrationsHistory` 表中创建一条记录。表 21-11 描述了这些命令。以下各节将详细解释这些命令。

**表 21-11.** EF Core 迁移命令

| 命令 | 含义 |
| --- | --- |
| `Add` | 基于上一次迁移以来的更改创建新的迁移 |
| `Remove` | 检查项目中最后一次迁移是否已应用到数据库，如果未应用，则删除迁移文件（及其设计器文件），然后将快照类回滚到上一次迁移 |
| `List` | 列出派生 `DbContext` 的所有迁移及其状态（已应用或待处理） |
| `Bundle` | 创建用于更新数据库的可执行文件。 |
| `Script` | 为所有、一个或一系列迁移创建 SQL 脚本 |

## Add 命令

`add` 命令基于当前对象模型创建新的数据库迁移。该过程会检查派生 `DbContext` 上每个具有 `DbSet<T>` 属性的实体（以及通过导航属性可从这些实体访问到的每个实体），并确定是否有任何需要应用到数据库的更改。如果有更改，则会生成相应的代码来更新数据库。稍后你将了解更多相关信息。

`Add` 命令需要一个名称参数，该参数用于命名创建的类和文件。`migration`。除了通用选项外，选项 `-o <PATH>` 或 `--output-dir <PATH>` 用于指定迁移文件的存放位置。默认目录是相对于当前路径的 `Migrations`。

每次添加的迁移都会创建两个文件，它们是同一个类的分部类。这两个文件的名称都以时间戳和用作 `add` 命令参数的迁移名称开头。第一个文件命名为 `<YYYYMMDDHHMMSS>_<MigrationName>.cs`，第二个文件命名为 `<YYYYMMDDHHMMSS>_<MigrationName>.Designer.cs`。时间戳基于文件创建时间，并且两个文件的时间戳完全相同。

第一个文件代表*本次*迁移中数据库更改所生成的代码，而设计器文件代表基于截至并包括本次迁移的所有迁移来创建和更新数据库的代码。

主文件包含两个方法：`Up()` 和 `Down()`。`Up()` 方法包含用于通过本次迁移的更改来更新数据库的代码，而 `Down()` 方法包含用于回滚本次迁移更改的代码。以下是本章前面部分初始迁移的部分代码清单（之前示例中使用的所有迁移都位于配套代码的 `AutoLot.Samples` 项目中）：

```csharp
public partial class Radio : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.CreateTable(
            name: "Make",
            columns: table => new
            {
                Id = table.Column<int>(type: "int", nullable: false)
                    .Annotation("SqlServer:Identity", "1, 1"),
                Name = table.Column<string>(type: "nvarchar(max)", nullable: true),
                TimeStamp = table.Column<byte[]>(type: "varbinary(max)", nullable: true)
            },
            constraints: table =>
            {
                table.PrimaryKey("PK_Make", x => x.Id);
            });
        ...
        migrationBuilder.CreateIndex(
            name: "IX_Cars_MakeId",
            table: "Cars",
            column: "MakeId");
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.DropTable(name: "Cars");
        migrationBuilder.DropTable(name: "Make");
    }
}
```

如你所见，`Up()` 方法正在创建表、列、索引等。`Down()` 方法则删除已创建的内容。迁移引擎将根据需要发出 `alter`、`add` 和 `drop` 语句，以确保数据库与你的模型匹配。

设计器文件包含两个属性，用于将这些分部类与文件名和派生的 `DbContext` 关联起来。这些属性以及设计类的部分清单如下所示：

```csharp
[DbContext(typeof(ApplicationDbContext))]
[Migration("20210613000105_Radio")]
partial class Radio
{
    protected override void BuildTargetModel(ModelBuilder modelBuilder)
    {
        // 为简洁起见，此处省略
    }
}
```

第一次迁移会在目标目录中创建一个额外的文件，该文件以派生的 `DbContext` 命名，格式为 `<DerivedDbContextName>ModelSnapshot.cs`。此文件的格式与设计器分部类相同，并包含所有迁移的总和代码。当添加或删除迁移时，此文件会自动更新以匹配更改。

> **注意**：切勿手动删除迁移文件，这一点极其重要。这会导致 `<DerivedDbContextName>ModelSnapshot.cs` 与你的迁移不同步，从而从根本上破坏它们。如果你打算手动删除，请删除所有文件并重新开始。要删除迁移，请使用 `remove` 命令，稍后将介绍该命令。

## remove 命令

`remove` 命令用于从项目中删除迁移，并且始终对最后一个迁移（基于迁移的时间戳）进行操作。删除迁移时，EF Core 将通过检查数据库中的 `__EFMigrationsHistory` 表来确保该迁移尚未被应用。如果迁移已被应用，则过程失败。如果迁移尚未被应用或已被回滚，则迁移将被删除，并且模型快照文件会更新。

`remove` 命令不接受任何参数（因为它始终作用于最后一个迁移），并使用与 `add` 命令相同的选项。还有一个额外的选项，即 `force` 选项（`-f || --force`）。这将回滚上一次迁移，然后一步将其移除。

## List 命令

`list` 命令用于显示派生 `DbContext` 的所有迁移。默认情况下，它会列出所有迁移并查询数据库以确定它们是否已被应用。如果尚未应用，它们将被列为待处理状态。有一个选项可以传入特定的连接字符串，另一个选项则完全不连接数据库，仅列出迁移。表 21-12 显示了这些选项。

**表 21-12.** EF Core 迁移 List 命令的附加选项

| 选项（简写 || 全称） | 含义 |
| --- | --- |
| `--connection <CONNECTION>` | 数据库的连接字符串。默认为 `IDesignTimeDbContextFactory` 实例或 `DbContext` 的 `OnConfiguring` 方法中指定的连接字符串。 |
| `--no-connect` | 指示命令跳过数据库检查。 |

## Bundle 命令

`bundle` 命令创建一个可执行文件来更新数据库。生成的可执行文件针对目标运行时（例如 Windows、Linux）构建，会将所有包含的迁移应用到数据库。表 21-13 描述了 `bundle` 命令最常用的参数。

**表 21-13.** EF Core 迁移 Bundle 命令的常用参数

| 参数 | 含义 |
| --- | --- |
| `-o \| --output <file>` | 要创建的可执行文件的路径。 |
| `-f \| --force` | 覆盖现有文件。 |
| `--self-contained` | 同时将 .NET 运行时捆绑到可执行文件中。 |
| `-r \| --target-runtime <RUNTIME ID>` | 要捆绑的目标运行时。如果未指定运行时，文件将使用当前机器操作系统的运行时。 |

该可执行文件将使用 `IDesignTimeDbContextFactory` 中的连接字符串；但是，可以使用 `--connection` 标志将另一个连接字符串传入可执行文件。如果迁移已应用于目标数据库，则不会重新应用。

当应用 `--self-contained` 标志时，可执行文件的大小会显著增加。在我使用本章示例项目的机器上，常规捆绑文件大小为 11MB，而自包含文件大小为 74MB。

## Script 命令

`script` 命令基于一个或多个迁移创建 SQL 脚本。该命令接受两个可选参数，分别表示起始迁移和结束迁移。如果两者都未输入，则所有迁移都将被脚本化。表 21-14 描述了这些参数。

**表 21-14.** EF Core 迁移 Script 命令的参数

| 参数 | 含义 |
| --- | --- |
| `<FROM>` | 起始迁移。默认为 0（零），即初始迁移。 |
| `<TO>` | 目标迁移。默认为最后一个迁移。 |

如果未指定迁移名称，则创建的脚本将是所有迁移的累积总和。如果提供了命名迁移，则脚本将包含两个迁移之间的更改（包括两端）。每个迁移都包装在一个事务中。如果执行脚本的数据库中不存在 `__EFMigrationsHistory` 表，则会创建该表。该表也会被更新以匹配已执行的迁移。以下是一些示例：

```
// 为所有迁移生成脚本
dotnet ef migrations script

// 从初始迁移到 Many2Many 迁移生成脚本
dotnet ef migrations script 0 Many2Many
```

还有一些可用的附加选项，如表 21-15 所示。`-o` 选项允许您为脚本指定一个文件（目录相对于命令执行的位置），而 `-i` 则创建一个幂等脚本。这意味着它包含检查，以查看迁移是否已应用，如果已应用则跳过该迁移。`--no-transaction` 选项禁用通常添加到脚本中的事务。