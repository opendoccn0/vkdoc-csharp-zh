# 第 21 章 ■ Entity Framework Core 入门

**表 21-15.** EF Core 迁移脚本命令的其他选项

| 选项（短格式 \|\| 长格式） | 含义 |
| --- | --- |
| `-o` \|\| `--output <FILE>` | 将生成的脚本写入的文件 |
| `-i` \|\| `--idempotent` | 生成一个脚本，该脚本会在应用迁移前检查该迁移是否已应用 |
| `--no-transactions` | 不在事务中包装每个迁移 |

## 数据库命令

有两个数据库命令：`drop` 和 `update`。`drop` 命令用于删除数据库（如果存在）。`update` 命令用于通过迁移更新数据库。

### Drop 命令

`drop` 命令会删除由 `DbContext` 的 `OnConfiguring` 方法中的上下文工厂所指定的连接字符串对应的数据库。使用 `force` 选项将不会要求确认，并强制关闭所有连接。参见表 21-16.

**表 21-16.** EF Core 数据库删除选项

| 选项（短格式 \|\| 长格式） | 含义 |
| --- | --- |
| `-f` \|\| `--force` | 不确认删除操作。强制关闭所有连接。 |
| `--dry-run` | 显示将要删除哪个数据库，但不执行删除操作。 |

### 数据库更新命令

`update` 命令接受一个参数（迁移名称）和常用选项。该命令还有一个额外选项 `--connection <CONNECTION>`。这允许使用未在设计时工厂或 `DbContext` 中配置的连接字符串。

如果执行该命令时未指定迁移名称，则会将数据库更新到最新的迁移，并在必要时创建数据库。如果指定了迁移名称，则数据库将更新到该迁移。所有尚未应用的先前迁移也将一并应用。随着迁移被应用，其名称会存储在 `__EFMigrationsHistory` 表中。

如果指定的迁移的时间戳早于其他已应用的迁移，则所有后续迁移将被回滚。如果传入 `0`（零）作为迁移名称，则所有迁移将被还原，留下一个空数据库（`__EFMigrationsHistory` 表除外）。

## DbContext 命令

共有四个 `DbContext` 命令。其中三个（`list`、`info`、`script`）作用于项目中的派生 `DbContext` 类。`scaffold` 命令则基于现有数据库创建派生 `DbContext` 和实体。表 21-17 显示了可用的命令。

**表 21-17.** DbContext 命令

| 命令 | 含义 |
| --- | --- |
| `Info` | 获取关于 `DbContext` 类型的信息 |
| `List` | 列出可用的 `DbContext` 类型 |
| `Optimize` | 生成 `DbContext` 所用模型的编译版本 |
| `Scaffold` | 为数据库搭建 `DbContext` 和实体类型的框架 |
| `Script` | 基于对象模型从 `DbContext` 生成 SQL 脚本，绕过所有迁移 |

`list` 和 `info` 命令具有常用的可用选项。`list` 命令列出目标项目中的派生 `DbContext` 类。`info` 命令提供关于指定派生 `DbContext` 类的详细信息，包括连接字符串、提供程序名称、数据库名称和数据源。`script` 命令基于对象模型创建用于创建数据库的 SQL 脚本，忽略可能存在的任何迁移。`scaffold` 命令用于对现有数据库进行反向工程，将在下一节中介绍。

### DbContext Scaffold 命令

`scaffold` 命令基于现有数据库创建 C# 类（派生 `DbContext` 和实体），并包含数据注释（如果请求）和 Fluent API 命令。有两个必需的参数：数据库连接字符串和完全限定的提供程序（例如 `Microsoft.EntityFrameworkCore.SqlServer`）。表 21-18 描述了这些参数。

**表 21-18.** DbContext Scaffold 参数

| 参数 | 含义 |
| --- | --- |
| `Connection` | 数据库的连接字符串 |
| `Provider` | 要使用的 EF Core 数据库提供程序（例如 `Microsoft.EntityFrameworkCore.SqlServer`） |



