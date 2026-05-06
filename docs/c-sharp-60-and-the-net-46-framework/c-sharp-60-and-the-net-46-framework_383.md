# .NET 早期版本与 Oracle 数据提供程序

.NET 平台的早期版本附带了一个名为 `System.Data.OracleClient.dll` 的程序集，顾名思义，它提供了一个用于与 Oracle 数据库通信的数据提供程序。然而，从 .NET 4.0 开始，该程序集已被标记为过时，并最终将被弃用。Oracle 客户端仍包含在 .NET 4.6 中，但明智的做法是不要指望它会永远被包含在内。

乍一看，这可能会让你担心 ADO.NET 正逐渐变得只专注于以微软为中心的数据存储；然而，事实并非如此。Oracle 提供了自己的自定义 .NET 程序集，它遵循与微软提供的数据提供程序相同的总体设计准则。如果你需要获取此 .NET 程序集，可以访问以下网站：

```
http://www.oracle.com/technetwork/topics/dotnet/index-085163.html
```

## 获取第三方 ADO.NET 数据提供程序

除了微软（以及 Oracle 的自定义 .NET 库）提供的数据提供程序之外，还有许多针对各种开源和商业数据库的第三方数据提供程序。虽然你很可能可以直接从数据库供应商处获得 ADO.NET 数据提供程序，但你也应该了解以下网站：

```
https://msdn.microsoft.com/en-us/library/dd363565.aspx
```

该网站是众多记录每个已知 ADO.NET 数据提供程序并提供更多信息和下载链接的网站之一。在这里，你将找到许多 ADO.NET 提供程序，包括 SQLite、IBM DB2、MySQL、Postgres、Sybase 等。

鉴于 ADO.NET 数据提供程序数量众多，本书中的示例将使用 Microsoft SQL Server 数据提供程序（`System.Data.SqlClient.dll`）。回想一下，该提供程序允许你与 Microsoft SQL Server 7.0 及更高版本（包括 SQL Server Express Edition 和 LocalDb）进行通信。如果你打算使用 ADO.NET 与其他 DBMS 交互，那么在理解了后续章节的内容后，你应该能够毫无问题地做到这一点。

## 其他 ADO.NET 命名空间

除了定义特定数据提供程序类型的 .NET 命名空间之外，.NET 基类库还提供了许多其他以 ADO.NET 为中心的命名空间，其中一些你可以在表 21-3 中看到（同样，第 23 章 将讨论特定于 Entity Framework 的程序集和命名空间）。

表 21-3. 精选的其他以 ADO.NET 为中心的命名空间

| 命名空间 | 含义 |
| --- | --- |
| `Microsoft.SqlServer.Server` | 此命名空间提供促进 CLR 与 SQL Server 2005 及更高版本集成服务的类型。 |
| `System.Data` | 此命名空间定义了所有数据提供程序使用的核心 ADO.NET 类型，包括通用接口和许多表示断开连接层的类型（例如，`DataSet` 和 `DataTable`）。 |
| `System.Data.Common` | 此命名空间包含所有 ADO.NET 数据提供程序共享的类型，包括通用抽象基类。 |
| `System.Data.Sql` | 此命名空间包含允许你发现当前本地网络上安装的 Microsoft SQL Server 实例的类型。 |
| `System.Data.SqlTypes` | 此命名空间包含 Microsoft SQL Server 使用的原生数据类型。你始终可以使用相应的 CLR 数据类型，但 `SqlTypes` 针对 SQL Server 进行了优化（例如，如果你的 SQL Server 数据库包含一个整数值，你可以使用 `int` 或 `SqlTypes.SqlInt32` 来表示它）。 |

请注意，本章不会检查每个 ADO.NET 命名空间中的每个类型（这项任务本身就需要一本大部头的书）；但是，理解 `System.Data` 命名空间中的类型非常重要。

## System.Data 命名空间的类型

在所有 ADO.NET 命名空间中，`System.Data` 是最低公共分母。不在数据访问应用程序中指定此命名空间，你就无法构建 ADO.NET 应用程序。此命名空间包含所有 ADO.NET 数据提供程序共享的类型，无论底层数据存储是什么。除了许多以数据库为中心的异常（例如，`NoNullAllowedException`、`RowNotInTableException` 和 `MissingPrimaryKeyException`）之外，`System.Data` 还包含表示各种数据库原语（例如，表、行、列和约束）的类型，以及由数据提供程序对象实现的通用接口。表 21-4 列出了一些你应该了解的核心类型。

表 21-4. System.Data 命名空间的核心成员

| 类型 | 含义 |
| --- | --- |
| `Constraint` | 表示给定 `DataColumn` 对象的约束 |
| `DataColumn` | 表示 `DataTable` 对象中的单个列 |
| `DataRelation` | 表示两个 `DataTable` 对象之间的父子关系 |
| `DataRow` | 表示 `DataTable` 对象中的单行 |
| `DataSet` | 表示由任意数量的相关 `DataTable` 对象组成的数据的内存中缓存 |
| `DataTable` | 表示内存中数据的表格块 |
| `DataTableReader` | 允许你将 `DataTable` 视为消防水带游标（只进、只读数据访问） |
| `DataView` | 表示用于排序、筛选、搜索、编辑和导航的 `DataTable` 的自定义视图 |
| `IDataAdapter` | 定义数据适配器对象的核心行为 |
| `IDataParameter` | 定义参数对象的核心行为 |
| `IDataReader` | 定义数据读取器对象的核心行为 |
| `IDbCommand` | 定义命令对象的核心行为 |
| `IDbDataAdapter` | 扩展 `IDataAdapter` 以提供数据适配器对象的附加功能 |
| `IDbTransaction` | 定义事务对象的核心行为 |

你在针对 ADO.NET 的断开连接层进行编程时，会使用 `System.Data` 中的绝大多数类。在下一章中，你将了解 `DataSet` 及其相关类（例如，`DataTable`、`DataRelation` 和 `DataRow`）的详细信息，以及如何使用它们（以及相关的数据适配器）来表示和操作远程数据的客户端副本。

然而，你的下一个任务是从高层次审视 `System.Data` 的核心接口；这可以帮助你理解任何数据提供程序提供的通用功能。你还将在本章中学习具体细节；不过，现在最好专注于每个接口类型的整体行为。

## IDbConnection 接口的作用

`IDbConnection` 类型由数据提供程序的*连接对象*实现。此接口定义了一组成员，用于配置到特定数据存储的连接。它还允许你获取数据提供程序的事务对象。以下是 `IDbConnection` 的正式定义：

```
public interface IDbConnection : IDisposable
{
  string ConnectionString { get; set; }
  int ConnectionTimeout { get; }
  string Database { get; }
  ConnectionState State { get; }

  IDbTransaction BeginTransaction();
  IDbTransaction BeginTransaction(IsolationLevel il);
  void ChangeDatabase(string databaseName);
  void Close();
  IDbCommand CreateCommand();
  void Open();
}
```

![Image](img/image01664.jpeg) **注意** 与 .NET 基类库中的许多其他类型一样，`Close()` 方法在功能上等同于在 C# 中通过使用作用域直接或间接调用 `Dispose()` 方法（请参阅第 13 章）。

## IDbTransaction 接口的作用



