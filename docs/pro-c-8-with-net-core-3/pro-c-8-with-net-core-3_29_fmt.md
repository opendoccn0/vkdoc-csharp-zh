# 21. 使用 ADO.NET 进行数据访问

.NET Core 平台定义了许多命名空间，允许你与关系数据库系统进行交互。统称而言，这些命名空间被称为 ADO.NET。在本章中，你将了解 ADO.NET 的整体作用以及核心类型和命名空间，然后继续学习 ADO.NET 数据提供程序的主题。.NET Core 平台支持众多数据提供程序（既有 .NET Core 框架自带的，也有来自第三方的），每个提供程序都针对与特定数据库管理系统（例如 Microsoft SQL Server、Oracle 和 MySQL）的通信进行了优化。

在了解了各种数据提供程序提供的通用功能之后，你将学习数据提供程序工厂模式。如你将看到的，通过使用 `System.Data` 命名空间（包括 `System.Data.Common` 以及特定于提供程序的命名空间，如 `Microsoft.Data.SqlClient`、`System.Data.Odbc` 和（仅限 Windows）`System.Data.Oldb`）中的类型，你可以构建一个单一的代码库，该代码库能够动态选择底层数据提供程序，而无需重新编译或重新部署应用程序的代码库。

接下来，你将学习如何直接使用 SQL Server 数据库提供程序，创建并打开连接以检索数据，然后继续学习插入、更新和删除数据，接着探讨数据库事务的主题。最后，你将使用 ADO.NET 执行 SQL Server 的批量复制功能，将记录列表加载到数据库中。

**注意**

本章重点介绍原始的 ADO.NET。从第 22 章开始，我将介绍 Entity Framework (EF) Core，这是微软的对象关系映射 (ORM) 框架。由于 Entity Framework Core 在底层使用 ADO.NET 进行数据访问，因此在排查数据访问问题时，扎实理解 ADO.NET 的工作原理至关重要。此外，还有一些 EF Core 无法解决的场景（例如执行 SQL 批量复制），你需要了解 ADO.NET 才能解决这些问题。

## ADO.NET 与 ADO 的对比

如果你有使用微软之前基于 COM 的数据访问模型（Active Data Objects [ADO]）的背景，并且刚开始接触 .NET Core 平台，你需要理解 ADO.NET 与 ADO 除了字母 `A`、`D` 和 `O` 之外，几乎没有共同之处。虽然这两个系统之间确实存在一些关系（例如，两者都有连接和命令对象的概念），但一些熟悉的 ADO 类型（例如 `Recordset`）已不复存在。此外，你会发现许多在经典 ADO 中没有直接对应项的新类型（例如数据适配器）。

## 理解 ADO.NET 数据提供程序

ADO.NET 并未提供一组与多种数据库管理系统（DBMS）通信的单一对象集。相反，ADO.NET 支持多个*数据提供程序*，每个提供程序都针对与特定 DBMS 的交互进行了优化。这种方法的首要好处是，你可以针对特定数据提供程序进行编程，以访问特定 DBMS 的任何独特功能。第二个好处是，特定的数据提供程序可以直接连接到相关 DBMS 的底层引擎，而无需在层之间设置中间映射层。

简而言之，数据提供程序是在给定命名空间中定义的一组类型，这些类型知道如何与特定类型的数据源进行通信。无论你使用哪个数据提供程序，每个提供程序都定义了一组提供核心功能的类类型。表 21-1 记录了一些核心基类及其实现的关键接口。

**表 21-1.** ADO.NET 数据提供程序的核心对象

| 基类 | 相关接口 | 生命周期含义 |
| --- | --- | --- |
| `DbConnection` | `IDbConnection` | 提供连接和断开数据存储的能力。连接对象还提供对相关事务对象的访问。 |
| `DbCommand` | `IDbCommand` | 表示 SQL 查询或存储过程。命令对象还提供对提供程序的数据读取器对象的访问。 |
| `DbDataReader` | `IDataReader`, `IDataRecord` | 使用服务器端游标提供对数据的只进、只读访问。 |
| `DbDataAdapter` | `IDataAdapter`, `IDbDataAdapter` | 在调用方和数据存储之间传输 `DataSet`。数据适配器包含一个连接和一组四个内部命令对象，用于从数据存储中选择、插入、更新和删除信息。 |
| `DbParameter` | `IDataParameter`, `IDbDataParameter` | 表示参数化查询中的命名参数。 |
| `DbTransaction` | `IDbTransaction` | 封装数据库事务。 |

尽管这些核心类的具体名称在不同数据提供程序之间可能有所不同（例如，`SqlConnection` 与 `OdbcConnection`），但每个类都派生自实现相同接口（例如，`IDbConnection`）的同一个基类（对于连接对象而言是 `DbConnection`）。鉴于此，你可以合理地假设，一旦你学会了如何使用一个数据提供程序，其他提供程序的使用就会变得相当简单。

**注意**

当你在 ADO.NET 中引用连接对象时，实际上引用的是特定的 `DbConnection` 派生类型；并没有一个字面名为 `Connection` 的类。`命令对象`、`数据适配器对象`等也是如此。按照命名约定，特定数据提供程序中的对象会以相关 DBMS 的名称作为前缀（例如，`SqlConnection`、`SqlCommand` 和 `SqlDataReader`）。

图 21-1 展示了 ADO.NET 数据提供程序的整体架构。客户端程序集可以是任何类型的 .NET Core 应用程序：控制台程序、Windows Forms、Windows Presentation Foundation、ASP.NET Core、.NET Core 代码库等。

![../images/340876_9_En_21_Chapter/340876_9_En_21_Fig1_HTML.jpg](img/340876_9_En_21_Fig1_HTML.jpg)

**图 21-1.** ADO.NET 数据提供程序提供对给定 DBMS 的访问

除了图 21-1 中显示的对象之外，数据提供程序还会为你提供其他类型；然而，这些核心对象定义了所有数据提供程序的通用基线。

### ADO.NET 数据提供程序

与所有 .NET Core 一样，数据提供程序以 NuGet 包的形式提供。微软支持多个提供程序，此外还有大量第三方提供程序可用。表 21-2 记录了一些微软支持的数据提供程序。

**表 21-2.** 部分微软支持的数据提供程序

| 数据提供程序 | 命名空间/NuGet 包名称 |
| --- | --- |
| Microsoft SQL Server | `Microsoft.Data.SqlClient` |
| ODBC | `System.Data.Odbc` |
| OLE DB（仅限 Windows） | `System.Data.OleDb` |

**注意**

.NET Core 中的数据访问平台是 Entity Framework (EF) Core，后续章节将对此进行介绍。EF Core 也使用提供程序模式，并且其提供程序生态系统比原始 ADO.NET 丰富得多。由于本章专注于纯 ADO.NET，因此只会使用少数几个提供程序。

Microsoft SQL Server 数据提供程序提供对 Microsoft SQL Server 数据存储的直接访问——并且*仅*针对 SQL Server 数据存储（包括 SQL Azure）。`Microsoft.Data.SqlClient` 命名空间包含 SQL Server 提供程序使用的类型。

**注意**

虽然 `System.Data.SqlClient` 仍受支持，但与 SQL Server（和 SQL Azure）交互的所有开发工作都集中在新的 `Microsoft.Data.SqlClient` 提供程序库上。

ODBC 提供程序（`System.Data.Odbc`）提供对 ODBC 连接的访问。`System.Data.Odbc` 命名空间中定义的 ODBC 类型通常仅在需要与没有自定义 .NET Core 数据提供程序的特定 DBMS 通信时才有用。这是因为 ODBC 是一种广泛使用的模型，可提供对许多数据存储的访问。

OLE DB 数据提供程序由 `System.Data.OleDb` 命名空间中定义的类型组成，允许你访问支持经典基于 COM 的 OLE DB 协议的任何数据存储中的数据。由于依赖于 COM，此提供程序仅适用于 Windows 操作系统，并且在 .NET Core 的跨平台世界中应被视为已弃用。

### System.Data 命名空间的类型

在所有 ADO.NET 命名空间中，`System.Data` 是最低公共分母。此命名空间包含所有 ADO.NET 数据提供程序共享的类型，无论底层数据存储是什么。除了许多以数据库为中心的异常（例如，`NoNullAllowedException`、`RowNotInTableException` 和 `MissingPrimaryKeyException`）之外，`System.Data` 还包含表示各种数据库原语（例如，表、行、列和约束）的类型，以及由数据提供程序对象实现的通用接口。`表 21-3` 列出了一些你应该了解的核心类型。

`表 21-3.` `System.Data` 命名空间的核心成员

| 类型 | 生命周期含义 |
| --- | --- |
| `Constraint` | 表示给定 `DataColumn` 对象的约束 |
| `DataColumn` | 表示 `DataTable` 对象中的单个列 |
| `DataRelation` | 表示两个 `DataTable` 对象之间的父子关系 |
| `DataRow` | 表示 `DataTable` 对象中的单个行 |
| `DataSet` | 表示由任意数量的相关 `DataTable` 对象组成的内存中数据缓存 |
| `DataTable` | 表示内存中数据的表格块 |
| `DataTableReader` | 允许你将 `DataTable` 视为消防水带游标（只进、只读数据访问） |
| `DataView` | 表示用于排序、筛选、搜索、编辑和导航的 `DataTable` 的自定义视图 |
| `IDataAdapter` | 定义数据适配器对象的核心行为 |
| `IDataParameter` | 定义参数对象的核心行为 |
| `IDataReader` | 定义数据读取器对象的核心行为 |
| `IDbCommand` | 定义命令对象的核心行为 |
| `IDbDataAdapter` | 扩展 `IDataAdapter` 以提供数据适配器对象的附加功能 |
| `IDbTransaction` | 定义事务对象的核心行为 |

你的下一个任务是从高层次审视 `System.Data` 的核心接口；这可以帮助你理解任何数据提供程序提供的通用功能。你还将在本章中学习具体细节；不过，现在最好先关注每个接口类型的整体行为。

### `IDbConnection` 接口的作用

`IDbConnection` 类型由数据提供程序的连接对象实现。该接口定义了一组成员，用于配置与特定数据存储的连接。它还允许你获取数据提供程序的事务对象。以下是 `IDbConnection` 的正式定义：

```csharp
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

**注意**

与 .NET Core 基类库中的许多其他类型一样，`Close()` 方法在功能上等同于在 C# 中使用作用域直接或间接调用 `Dispose()` 方法（参见 `第 9 章`）。

### `IDbTransaction` 接口的作用

`IDbConnection` 定义的重载 `BeginTransaction()` 方法提供了对提供程序事务对象的访问。你可以使用 `IDbTransaction` 定义的成员以编程方式与事务会话和底层数据存储进行交互。

```csharp
public interface IDbTransaction : IDisposable
{
    IDbConnection Connection { get; }
    IsolationLevel IsolationLevel { get; }
    void Commit();
    void Rollback();
}
```

### `IDbCommand` 接口的作用

接下来是 `IDbCommand` 接口，它将由数据提供程序的命令对象实现。与其他数据访问对象模型一样，命令对象允许以编程方式操作 SQL 语句、存储过程和参数化查询。命令对象还通过重载的 `ExecuteReader()` 方法提供对数据提供程序的数据读取器类型的访问。

```csharp
public interface IDbCommand : IDisposable
{
    string CommandText { get; set; }
    int CommandTimeout { get; set; }
    CommandType CommandType { get; set; }
    IDbConnection Connection { get; set; }
    IDbTransaction Transaction { get; set; }
    IDataParameterCollection Parameters { get; }
    UpdateRowSource UpdatedRowSource { get; set; }
    void Prepare();
    void Cancel();
    IDbDataParameter CreateParameter();
    int ExecuteNonQuery();
    IDataReader ExecuteReader();
    IDataReader ExecuteReader(CommandBehavior behavior);
    object ExecuteScalar();
}
```

### `IDbDataParameter` 和 `IDataParameter` 接口的作用

请注意，`IDbCommand` 的 `Parameters` 属性返回一个实现 `IDataParameterCollection` 的强类型集合。该接口提供对一组符合 `IDbDataParameter` 的类类型（例如，参数对象）的访问。

```csharp
public interface IDbDataParameter : IDataParameter
{
    byte Precision { get; set; }
    byte Scale { get; set; }
    int Size { get; set; }
}
```

`IDbDataParameter` 扩展了 `IDataParameter` 接口，以获得以下附加行为：

```csharp
public interface IDataParameter
{
    DbType DbType { get; set; }
    ParameterDirection Direction { get; set; }
    bool IsNullable { get; }
    string ParameterName { get; set; }
    string SourceColumn { get; set; }
    DataRowVersion SourceVersion { get; set; }
    object Value { get; set; }
}
```

正如你将看到的，`IDbDataParameter` 和 `IDataParameter` 接口的功能允许你通过特定的 ADO.NET 参数对象（而不是硬编码的字符串字面量）来表示 SQL 命令（包括存储过程）中的参数。

### `IDbDataAdapter` 和 `IDataAdapter` 接口的作用

你可以使用数据适配器将 `DataSet` 推入和拉出给定的数据存储。`IDbDataAdapter` 接口定义了以下一组属性，你可以使用这些属性来维护相关选择、插入、更新和删除操作的 SQL 语句：

```csharp
public interface IDbDataAdapter : IDataAdapter
{
    IDbCommand SelectCommand { get; set; }
    IDbCommand InsertCommand { get; set; }
    IDbCommand UpdateCommand { get; set; }
    IDbCommand DeleteCommand { get; set; }
}
```

除了这四个属性之外，ADO.NET 数据适配器还继承了基接口 `IDataAdapter` 中定义的行为。该接口定义了数据适配器类型的关键功能：使用 `Fill()` 和 `Update()` 方法在调用方和底层数据存储之间传输 `DataSet` 的能力。`IDataAdapter` 接口还允许你使用 `TableMappings` 属性将数据库列名映射到更用户友好的显示名称。

## `IDataAdapter` 接口

```csharp
public interface IDataAdapter
{
    MissingMappingAction MissingMappingAction { get; set; }
    MissingSchemaAction MissingSchemaAction { get; set; }
    ITableMappingCollection TableMappings { get; }
    DataTable[] FillSchema(DataSet dataSet, SchemaType schemaType);
    int Fill(DataSet dataSet);
    IDataParameter[] GetFillParameters();
    int Update(DataSet dataSet);
}
```

## `IDataReader` 和 `IDataRecord` 接口的作用

下一个需要了解的关键接口是 `IDataReader`，它表示给定数据读取器对象支持的常见行为。当你从 ADO.NET 数据提供程序获取与 `IDataReader` 兼容的类型时，你可以以只进、只读的方式遍历结果集。

```csharp
public interface IDataReader : IDisposable, IDataRecord
{
    int Depth { get; }
    bool IsClosed { get; }
    int RecordsAffected { get; }
    void Close();
    DataTable GetSchemaTable();
    bool NextResult();
    bool Read();
}
```

最后，`IDataReader` 扩展了 `IDataRecord`，后者定义了许多成员，允许你从流中提取强类型值，而不是强制转换从数据读取器的重载索引器方法中检索到的通用 `System.Object`。以下是 `IDataRecord` 接口定义：

```csharp
public interface IDataRecord
{
    int FieldCount { get; }
    object this[ int i ] { get; }
    object this[ string name ] { get; }
    string GetName(int i);
    string GetDataTypeName(int i);
    Type GetFieldType(int i);
    object GetValue(int i);
    int GetValues(object[] values);
    int GetOrdinal(string name);
    bool GetBoolean(int i);
    byte GetByte(int i);
    long GetBytes(int i, long fieldOffset, byte[] buffer, int bufferoffset, int length);
    char GetChar(int i);
    long GetChars(int i, long fieldoffset, char[] buffer, int bufferoffset, int length);
    Guid GetGuid(int i);
    short GetInt16(int i);
    int GetInt32(int i);
    long GetInt64(int i);
    float GetFloat(int i);
    double GetDouble(int i);
    string GetString(int i);
    Decimal GetDecimal(int i);
    DateTime GetDateTime(int i);
    IDataReader GetData(int i);
    bool IsDBNull(int i);
}
```

**注意**

你可以使用 `IDataReader.IsDBNull()` 方法，在从数据读取器获取值之前，以编程方式发现指定字段是否设置为 `null`（以避免触发运行时异常）。还要记住，C# 支持可为空的数据类型（参见第 4 章），这对于与数据库表中可能为 `null` 的数据列进行交互非常理想。

## 使用接口抽象化数据提供程序

至此，您应该对 .NET Core 所有数据提供程序中的通用功能有了更清晰的认识。回想一下，尽管不同数据提供程序中实现类型的具体名称可能不同，但您可以用类似的方式对这些类型进行编程——这正是基于接口的多态性的美妙之处。例如，如果您定义一个接受 `IDbConnection` 参数的方法，则可以传入任何 ADO.NET 连接对象，如下所示：

```csharp
public static void OpenConnection(IDbConnection cn)
{
    // 为调用者打开传入的连接。
    connection.Open();
}
```

**注意：** 接口并非严格必需；您也可以使用抽象基类（例如 `DbConnection`）作为参数或返回值来实现相同级别的抽象。

成员返回值也是如此。创建一个名为 `MyConnectionFactory` 的新 .NET Core 控制台应用程序。将以下 NuGet 包添加到项目中（`OleDb` 包仅在 Windows 上有效）：

- `Microsoft.Data.SqlClient`
- `System.Data.Common`
- `System.Data.Odbc`
- `System.Data.OleDb`

以下代码示例允许您根据自定义枚举的值获取特定的连接对象。出于诊断目的，我们使用反射服务简单地打印底层连接对象。

```csharp
using System;
using System.Data;
using System.Data.Odbc;
using System.Data.OleDb;
using Microsoft.Data.SqlClient;

namespace MyConnectionFactory
{
    // OleDb（基于 COM 的 Windows 专用库）在 .NET Core 中不受支持
    enum DataProviderEnum
    {
        SqlServer,
#if PC
        OleDb,
#endif
        Odbc,
        None
    }

    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("**** 非常简单的连接工厂 *****\n");
            Setup(DataProviderEnum.SqlServer);
#if PC
            Setup(DataProviderEnum.OleDb); // 在 macOS 上不受支持
#endif
            Setup(DataProviderEnum.Odbc);
            Setup(DataProviderEnum.None);
            Console.ReadLine();
        }

        private static void Setup(DataProviderEnum provider)
        {
            // 获取特定连接。
            IDbConnection myConnection = GetConnection(provider);
            Console.WriteLine($"您的连接是 {myConnection?.GetType().Name ?? "无法识别的类型"}");
            // 打开、使用并关闭连接...
        }

        // 此方法根据 DataProvider 枚举的值返回特定的连接对象
        static IDbConnection GetConnection(DataProviderEnum dataProvider) => dataProvider switch
        {
            DataProviderEnum.SqlServer => new SqlConnection(),
#if PC
            // 在 macOS 上不受支持
            DataProviderEnum.OleDb => new OleDbConnection(),
#endif
            DataProviderEnum.Odbc => new OdbcConnection(),
            _ => null,
        };
    }
}
```

`#if PC` 和 `#endif` 行定义了编译器常量。如果您使用的是基于 Windows 的计算机，并希望启用 OleDB 代码，请将以下内容添加到项目文件中：

# ADO.NET 数据提供程序工厂

`<PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Debug|AnyCPU'"><DefineConstants>TRACE;PC</DefineConstants></PropertyGroup>`

对项目文件进行的上述更新将启用 `#if` 和 `#endif` 语句之间的代码块。

使用 `System.Data` 的通用接口（或者，就此而言，`System.Data.Common` 的抽象基类）的好处在于，您有更大的机会构建一个能够随时间演变的灵活代码库。例如，今天您可能正在构建一个针对 Microsoft SQL Server 的应用程序；然而，您的公司几个月后可能会切换到不同的数据库。如果您构建的解决方案硬编码了 `System.Data.SqlClient` 中特定于 Microsoft SQL Server 的类型，那么当后端数据库管理系统发生变化时，您显然需要编辑、重新编译并重新部署程序集。

至此，您已经编写了一些（非常简单的）ADO.NET 代码，这些代码允许您创建不同类型的、特定于提供程序的连接对象。然而，获取连接对象只是使用 ADO.NET 的一个方面。要构建一个有价值的数据提供程序工厂库，您还需要考虑命令对象、数据读取器、事务对象以及其他以数据为中心的类型。构建这样一个代码库不一定困难，但需要大量的代码和时间。

自 .NET 2.0 发布以来，雷德蒙德的好心人已经将此功能直接构建到了 .NET 基类库中。此功能在 .NET Core 中得到了显著更新。

您稍后将研究这个正式的 API；但是，首先您需要创建一个自定义数据库，以便在本章（以及后续许多章节）中使用。

## 设置 SQL Server 和 Azure Data Studio

在阅读本章时，您将针对一个名为 `AutoLot` 的简单 SQL Server 测试数据库执行查询。为了与本书贯穿始终的汽车主题保持一致，该数据库将包含四个相互关联的表（`Inventory`、`Orders`、`Customers` 和 `CreditRisks`），其中包含代表一家虚构汽车销售公司订单信息的各种数据。在深入了解数据库细节之前，您必须设置 SQL Server 和 SQL Server IDE。

**注意：** 如果您使用的是基于 Windows 的开发计算机并安装了 Visual Studio 2019，那么您也安装了一个 SQL Server Express 实例（称为 `localdb`），它可以用于本书中的所有示例。如果您愿意使用该版本，请跳至“安装 Azure Data Studio”一节。

### 安装 Docker

如果您使用的是非 Windows 开发计算机，并且没有可用于示例的 SQL Server 实例，则可以在基于 Mac 或 Linux 的工作站上的 Docker 容器中运行 SQL Server。Docker 也适用于 Windows 计算机，因此无论您选择哪种操作系统，都欢迎使用 Docker 运行本书中的示例。

**注意：** 容器化是一个非常大的主题，本书没有足够的篇幅深入探讨容器或 Docker 的细节。本书将只涵盖足够让您完成所有示例的内容。

Docker Desktop 可以从 [`www.docker.com/get-started`](http://www.docker.com/get-started) 下载。下载并安装适合您工作站的版本（Windows、Mac、Linux）（您需要一个免费的 DockerHub 用户帐户）。确保在提示时选择 Linux 容器。

**注意：** 容器选择（Windows 或 Linux）是指容器内运行的操作系统，而不是您工作站的操作系统。

### 拉取镜像并运行 SQL Server 2019

容器基于镜像构建，每个镜像都是由多层集合构成的最终产物。要获取在容器中运行 SQL Server 2019 所需的镜像，请打开一个 `cmd` 窗口并输入以下命令：

```
docker pull mcr.microsoft.com/mssql/server:2019-latest
```

将镜像加载到机器上后，你需要启动 SQL Server。为此，请输入以下命令（全部写在一行内）：

```
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=P@ssw0rd" -p 5433:1433 --name AutoLot -d mcr.microsoft.com/mssql/server:2019-latest
```

上述命令接受了最终用户许可协议，设置了密码（在实际应用中，你需要使用强密码），设置了端口映射（你机器上的端口 `5433` 映射到容器中 SQL Server 的默认端口 `1433`），然后命名了数据库（`AutoLot`），最后告知 Docker 使用先前下载的镜像。

**注意：** 这些并非你应在实际开发中使用的设置。有关更改 `SA` 密码的信息和教程，请访问 [`https://docs.microsoft.com/en-us/sql/linux/quickstart-install-connect-docker?view=sql-server-ver15&pivots=cs1-bash`](https://docs.microsoft.com/en-us/sql/linux/quickstart-install-connect-docker%253Fview%253Dsql-server-ver15%2526pivots%253Dcs1-bash)。

要确认它正在运行，请在命令提示符中输入命令 `docker ps -a`（不含引号）。你将看到类似于以下的输出（为简洁起见，省略了部分列）：

```
C:\Users\japik>docker ps -a
CONTAINER ID IMAGE
STATUS       PORTS                    NAMES
347475cfb823 mcr.microsoft.com/mssql/server:2019-latest
Up 6 minutes 0.0.0.0:5433->1433/tcp   AutoLot
```

要停止容器，请输入 `docker stop 34747`（不含引号），其中数字 `34747` 是容器 ID 的前五个字符。要重启容器，请输入 `docker start 34747`（不含引号），同样使用你容器 ID 的开头部分更新命令。

**注意：** 你也可以在 Docker CLI 命令中使用容器的名称（本例中为 `AutoLot`），例如 `docker start AutoLot`（不含引号）。

如果你想使用 Docker 仪表板，请右键单击 Docker 鲸鱼图标（在系统托盘中），选择“仪表板”，你应该会看到镜像在端口 `5433` 上运行。将鼠标悬停在镜像名称上，你将看到停止、启动和删除等命令，如图 21-2 所示。

![../images/340876_9_En_21_Chapter/340876_9_En_21_Fig2_HTML.jpg](img/340876_9_En_21_Fig2_HTML.jpg)

**图 21-2.** Docker 仪表板

### 安装 SQL Server 2019

Visual Studio 2019 会安装一个特殊的 SQL Server 实例（名为 `(localdb)\mssqllocaldb`）。如果你选择不使用 SQL Server Express LocalDB（或 Docker），并且你使用的是 Windows 机器，你可以安装 SQL Server 2019 开发人员版。SQL Server 2019 开发人员版是免费的，可以从 Microsoft.com 的 SQL Server 主页下载。在撰写本文时，该页面位于此地址（如果已更改，只需搜索 SQL Server 2019 开发人员版下载）：

```
https://www.microsoft.com/en-us/sql-server/sql-server-downloads
```

如果你有其他版本（例如 Express），你也可以在本书中使用该实例；你只需相应地更改连接字符串即可。

### 安装 SQL Server IDE

Azure Data Studio 是一个用于 SQL Server 的新 IDE。它是免费的且跨平台，因此可以在 Windows、Mac 或 Linux 上运行。你可以从此处下载：

```
https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver15
```

**注意：** 如果你使用的是 Windows 机器，并且更喜欢使用 SQL Server Management Studio (SSMS)，你可以从此处下载最新版本：[`https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver15`](https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms%253Fview%253Dsql-server-ver15)。

## 连接到 SQL Server

安装好 Azure Data Studio 或 SSMS 后，就可以连接到你的数据库实例了。以下部分涵盖了连接到 Docker 或 LocalDb 中的 SQL Server。如果你使用的是其他 SQL Server 实例，请相应地更新后续部分中使用的连接字符串。

### 连接到 Docker 容器中的 SQL Server

要连接到在 Docker 容器中运行的 SQL Server 实例，首先确保它已启动并正在运行。接下来，单击“在 Azure Data Studio 中创建连接”，如图 21-3 所示。

![../images/340876_9_En_21_Chapter/340876_9_En_21_Fig3_HTML.jpg](img/340876_9_En_21_Fig3_HTML.jpg)

**图 21-3.** 在 Azure Data Studio 中创建连接

在“连接详细信息”对话框中，将“服务器”更新为 `.,5433`（不含引号）。点号表示当前主机，`,5433` 是你在 Docker 容器中创建 SQL Server 实例时指定的端口。用户名为 `sa`（不含引号），密码与创建 SQL Server 实例时输入的密码相同。名称是可选的，但它允许你在后续的 Azure Data Studio 会话中快速选择此连接。所有这些都显示在图 21-4 中。

![../images/340876_9_En_21_Chapter/340876_9_En_21_Fig4_HTML.jpg](img/340876_9_En_21_Fig4_HTML.jpg)

**图 21-4.** 设置 Docker SQL Server 的连接选项

### 连接到 SQL Server LocalDb

要连接到 Visual Studio 安装的 SQL Server Express LocalDb 版本，请将连接信息更新为以下内容，如图 21-5 所示。

![../images/340876_9_En_21_Chapter/340876_9_En_21_Fig5_HTML.jpg](img/340876_9_En_21_Fig5_HTML.jpg)

**图 21-5.** 设置 SQL Server LocalDb 的连接选项

连接到 LocalDb 时，你可以使用 Windows 身份验证，因为该实例与 Azure Data Studio 运行在同一台机器上，并且与当前登录用户具有相同的安全上下文。

### 连接到任何其他 SQL Server 实例

如果你要连接到任何其他 SQL Server 实例，请相应地更新连接属性。

## 恢复 AutoLot 数据库备份

你可以使用 SSMS 或 Azure Data Studio 来恢复仓库中本章文件内提供的备份文件之一，而无需从头开始构建数据库。提供了两个备份文件：名为 `AutoLotWindows.bak` 的文件专为在 Windows 机器（LocalDb、Windows Server 等）上使用而设计，而 `AutoLotDocker.bak` 专为在 Docker 容器中使用而设计。

### 将备份文件复制到你的容器

如果你在 Docker 容器中使用 SQL Server，则首先必须将备份文件复制到容器中。幸运的是，Docker CLI 提供了一种处理容器文件系统的机制。首先，使用以下命令为备份创建一个新目录：

```
docker exec -it AutoLot mkdir var/opt/mssql/backup
```

路径结构必须与容器的操作系统（本例中为 Ubuntu）匹配，即使你的主机是基于 Windows 的。接下来，使用以下命令将备份复制到你的新目录：

```
docker cp .\AutoLotDocker.bak AutoLot:var/opt/mssql/backup
```

请注意，源目录结构匹配主机（在我的示例中为 Windows），而目标是容器名称，然后是目录路径（采用目标操作系统的格式）。

### 使用 SSMS 还原数据库

要使用 SSMS 还原数据库，请右键单击对象资源管理器中的 `Databases` 节点。选择 `Restore Database…`。选择 `Device` 并单击省略号。这将打开 `Select Backup Device` 对话框。保持 `Backup media type` 为 `file`，然后单击 `Add`，导航到 `AutoLotWindows.bak` 文件（位于您的操作系统或容器特定路径中），然后单击 `OK`。当您返回主还原屏幕时，单击 `OK`，如图 21-6 所示。

![../images/340876_9_En_21_Chapter/340876_9_En_21_Fig6_HTML.jpg](img/340876_9_En_21_Fig6_HTML.jpg)

图 21-6. 使用 SSMS 还原数据库（选择了 Windows 版本）

如果您在 Docker 容器中使用 SQL Server 并选择了 `AutoLotWindows.bak` 文件，则必须更改另一项设置。选择 `Files` 页面，然后勾选“将所有文件重新定位到文件夹”选项，这会将文件移动到容器中的正确路径。如图 21-7 所示。

![../images/340876_9_En_21_Chapter/340876_9_En_21_Fig7_HTML.jpg](img/340876_9_En_21_Fig7_HTML.jpg)

图 21-7. 更改目标文件位置

**注意：** 每当您使用在不同于目标的操作系统上创建的备份时，请检查 `Files` 页面以确保路径正确。

### 使用 Azure Data Studio 还原数据库

要使用 Azure Data Studio 还原数据库，请单击 `View`，然后选择 `Command Palette`（或按 `Ctrl+Shift+P`），然后选择 `Restore`。选择“Backup file”作为 `Restore from` 选项，然后选择您刚刚复制的文件。目标数据库和相关字段将为您自动填充，如图 21-8 所示。

![../images/340876_9_En_21_Chapter/340876_9_En_21_Fig8_HTML.jpg](img/340876_9_En_21_Fig8_HTML.jpg)

图 21-8. 使用 Azure Data Studio 还原数据库

Azure Data Studio 也有一个 `Files` 选项卡，如果您有在不同于目标的操作系统上构建的备份，可以使用它来更正文件路径。

## 创建 AutoLot 数据库

本节全部内容致力于使用 Azure Data Studio 创建 `AutoLot` 数据库。如果您使用的是 SSMS，则可以按照此处讨论的 SQL 脚本或使用 GUI 工具来执行这些步骤。如果您已还原了备份，则可以跳到“ADO.NET 数据提供程序工厂模型”一节。

### 创建数据库

要创建 `AutoLot` 数据库，请使用 Azure Data Studio 连接到您的数据库服务器。通过单击 `File` ➤ `New Query`（或按 `Ctrl+N`）打开一个新查询，并输入以下命令文本：

```
CREATE DATABASE AutoLot;
go
ALTER DATABASE [AutoLot] SET RECOVERY SIMPLE
GO
```

除了将恢复模式更改为简单模式外，此操作将使用所有默认设置创建 `AutoLot` 数据库。单击 `Run`（或按 `F5`）以创建数据库。

### 创建 Inventory 表

接下来是 `Inventory` 表。打开一个新查询并输入以下 SQL，这将创建一个包含四列的表，并创建主键：

# 创建AutoLot数据库表

```
USE [AutoLot]
GO
CREATE TABLE [dbo].Inventory NOT NULL,
[Make] nvarchar NULL,
[Color] nvarchar NULL,
[PetName] nvarchar NULL,
CONSTRAINT [PK_Inventory] PRIMARY KEY CLUSTERED
(
[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO
```

单击`Run`（或按`F5`）以创建`Inventory`表。

## 向Inventory表添加测试记录

要向您的第一个表添加记录，请创建一个新查询并执行以下SQL语句，以向`Inventory`表添加七条记录：

```
USE [AutoLot]
GO
SET IDENTITY_INSERT [dbo].[Inventory] ON
GO
INSERT INTO [dbo].[Inventory] ([Id], [Make], [Color], [PetName]) VALUES (1, N'VW', N'Black', N'Zippy')
INSERT INTO [dbo].[Inventory] ([Id], [Make], [Color], [PetName]) VALUES (2, N'Ford', N'Rust', N'Rusty')
INSERT INTO [dbo].[Inventory] ([Id], [Make], [Color], [PetName]) VALUES (3, N'Saab', N'Black', N'Mel')
INSERT INTO [dbo].[Inventory] ([Id], [Make], [Color], [PetName]) VALUES (4, N'Yugo', N'Yellow', N'Clunker')
INSERT INTO [dbo].[Inventory] ([Id], [Make], [Color], [PetName]) VALUES (5, N'BMW', N'Black', N'Bimmer')
INSERT INTO [dbo].[Inventory] ([Id], [Make], [Color], [PetName]) VALUES (6, N'BMW', N'Green', N'Hank')
INSERT INTO [dbo].[Inventory] ([Id], [Make], [Color], [PetName]) VALUES (7, N'BMW', N'Pink', N'Pinky')
SET IDENTITY_INSERT [dbo].[Inventory] OFF
GO
```

单击`Run`（或按`F5`）以插入记录。

## 编写GetPetName()存储过程

在本章后面，您将学习如何使用ADO.NET调用存储过程。您可能已经知道，存储过程是存储在数据库内执行某些操作的代码例程。与C#方法一样，存储过程可以返回数据，或者仅对数据进行操作而不返回任何内容。您将添加一个存储过程，该过程将根据提供的汽车`Id`返回汽车的昵称。为此，请创建一个新的查询窗口并输入以下SQL命令：

```
USE [AutoLot]
GO
CREATE PROCEDURE [dbo].[GetPetName]
@carID int,
@petName nvarchar(50) output
AS
SELECT @petName = PetName from dbo.Inventory where Id = @carID
GO
```

**注意：** 存储过程不必像此处所示那样使用输出参数返回数据；但是，这样做为本章后面介绍的内容奠定了基础。

单击`Run`（或按`F5`）以创建存储过程。

## 创建Customers表

`AutoLot`数据库还需要两个表：`Customers`和`Orders`。`Customers`表（顾名思义）将包含客户列表。创建一个新查询并输入以下SQL命令：

```
USE [AutoLot]
GO
CREATE TABLE [dbo].Customers NOT NULL,
[FirstName] nvarchar NULL,
[LastName] nvarchar NULL,
PRIMARY KEY CLUSTERED
(
[ID] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO
```

单击`Run`（或按`F5`）以创建`Customers`表。

### 向Customers表添加测试记录

要向`Customers`表添加记录，请创建一个新查询并执行以下SQL语句：

```
USE AutoLot
GO
SET IDENTITY_INSERT [dbo].[Customers] ON
INSERT INTO [dbo].[Customers] ([Id], [FirstName], [LastName]) VALUES (1, N'Dave', N'Brenner')
INSERT INTO [dbo].[Customers] ([Id], [FirstName], [LastName]) VALUES (2, N'Matt', N'Walton')
INSERT INTO [dbo].[Customers] ([Id], [FirstName], [LastName]) VALUES (3, N'Steve', N'Hagen')
INSERT INTO [dbo].[Customers] ([Id], [FirstName], [LastName]) VALUES (4, N'Pat', N'Walton')
SET IDENTITY_INSERT [dbo].[Customers] OFF
GO
```

单击`Run`（或按`F5`）以插入记录。

## 创建Orders表

您将使用最后一个表`Orders`来表示给定客户购买的汽车。创建一个新查询，输入以下代码，然后单击`Run`（或按`F5`）：

```
USE [AutoLot]
GO
CREATE TABLE [dbo].Orders NOT NULL,
[CustomerId] [int] NOT NULL,
[CarId] [int] NOT NULL,
PRIMARY KEY CLUSTERED
(
[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO
```

### 向Orders表添加测试记录

现在向你的`Orders`表中添加数据。由于尚未创建任何表关系，你需要手动确保输入的值在每个表中都存在。创建一个新查询，输入以下SQL语句，然后点击`Run`（或按`F5`）：

```
USE AutoLot
GO
SET IDENTITY_INSERT [dbo].[Orders] ON
INSERT INTO [dbo].[Orders] ([Id], [CustomerId], [CarId]) VALUES (1, 1, 5)
INSERT INTO [dbo].[Orders] ([Id], [CustomerId], [CarId]) VALUES (2, 2, 1)
INSERT INTO [dbo].[Orders] ([Id], [CustomerId], [CarId]) VALUES (3, 3, 4)
INSERT INTO [dbo].[Orders] ([Id], [CustomerId], [CarId]) VALUES (4, 4, 7)
SET IDENTITY_INSERT [dbo].[Orders] OFF
GO
```

## 创建CreditRisk表

你将使用最后一个表`Orders`来表示某位客户购买的汽车。创建一个新查询，输入以下代码，然后点击`Run`（或按`F5`）：

# 创建CreditRisks表

```sql
USE [AutoLot]
GO
/****** Object:  Table [dbo].[CreditRisks]    Script Date: 5/12/2020 11:30:22 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].CreditRisks NOT NULL,
[CustomerId] [int] NOT NULL,
[FirstName] nvarchar NULL,
[LastName] nvarchar NULL,
PRIMARY KEY CLUSTERED
(
[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]
GO
```

### 创建表关系

最后一步是在 `Orders` 表与 `Inventory` 和 `Customers` 表之间创建外键。打开一个新查询，添加以下 SQL 文本，然后按 `F5` 执行：

```sql
USE [AutoLot]
GO
ALTER TABLE [dbo].[Orders]  WITH CHECK ADD  CONSTRAINT [FK_Orders_Customers] FOREIGN KEY([CustomerId])
REFERENCES [dbo].[Customers] ([Id])
ON UPDATE CASCADE
ON DELETE CASCADE
GO
ALTER TABLE [dbo].[Orders] CHECK CONSTRAINT [FK_Orders_Customers]
GO
ALTER TABLE [dbo].[Orders]  WITH CHECK ADD  CONSTRAINT [FK_Orders_Inventory] FOREIGN KEY([CarId])
REFERENCES [dbo].[Inventory] ([Id])
GO
ALTER TABLE [dbo].[Orders] CHECK CONSTRAINT [FK_Orders_Inventory]
GO
ALTER TABLE [dbo].[CreditRisks]  WITH CHECK ADD  CONSTRAINT [FK_CreditRisks_Customers] FOREIGN KEY([CustomerId])
REFERENCES [dbo].[Customers] ([Id])
ON UPDATE CASCADE
ON DELETE CASCADE
GO
```

> **注意**
>
> 如果你想知道为什么会有 `FirstName` 和 `LastName` 列以及与客户表的关系，这仅仅是为了演示目的。我可以想出一个有创意的理由，但归根结底，这为第 23 章做好了铺垫。

至此，`AutoLot` 数据库就完成了！当然，这与真实的企业级数据库相去甚远，但它足以满足本章的需求。现在你有了一个可供测试的数据库，就可以深入探讨 ADO.NET 数据提供程序工厂模型的细节了。

## ADO.NET 数据提供程序工厂模型

.NET Core 数据提供程序工厂模式允许你使用通用数据访问类型构建单一代码库。要理解数据提供程序工厂的实现，请回顾表 21-1：数据提供程序中的类都派生自 `System.Data.Common` 命名空间中定义的相同基类：

- `DbCommand`：所有命令类的抽象基类
- `DbConnection`：所有连接类的抽象基类
- `DbDataAdapter`：所有数据适配器类的抽象基类
- `DbDataReader`：所有数据读取器类的抽象基类
- `DbParameter`：所有参数类的抽象基类
- `DbTransaction`：所有事务类的抽象基类

每个符合 .NET Core 标准的数据提供程序都包含一个派生自 `System.Data.Common.DbProviderFactory` 的类类型。该基类定义了多个用于检索特定于提供程序的数据对象的方法。以下是 `DbProviderFactory` 的成员：

```csharp
public abstract class DbProviderFactory
{
..public virtual bool CanCreateDataAdapter { get;};
..public virtual bool CanCreateCommandBuilder { get;};
public virtual DbCommand CreateCommand();
public virtual DbCommandBuilder CreateCommandBuilder();
public virtual DbConnection CreateConnection();
public virtual DbConnectionStringBuilder
CreateConnectionStringBuilder();
public virtual DbDataAdapter CreateDataAdapter();
public virtual DbParameter CreateParameter();
public virtual DbDataSourceEnumerator
CreateDataSourceEnumerator();
}
```

要获取数据提供程序的 `DbProviderFactory` 派生类型，每个提供程序都提供了一个用于返回正确类型的静态属性。要返回 SQL Server 版本的 `DbProviderFactory`，请使用以下代码：

```csharp
static void Main(string[] args)
{
// 获取 SQL 数据提供程序的工厂。
DbProviderFactory sqlFactory =
Microsoft.Data.SqlClient.SqlClientFactory.Instance;
}
```

为了使程序更具通用性，你可以创建一个 `DbProviderFactory` 工厂，该工厂根据应用程序的 `appsettings.json` 文件中的设置返回特定类型的 `DbProviderFactory`。你很快就会学到如何实现这一点；目前，一旦获取了数据提供程序的工厂，你就可以获取相关的特定于提供程序的数据对象（例如连接、命令和数据读取器）。

### 完整的数据提供程序工厂示例

为演示完整示例，请新建一个 C# 控制台应用程序项目（命名为 `DataProviderFactory`），用于打印 `AutoLot` 数据库的汽车库存清单。在这个初始示例中，为了保持简单，我们将数据访问逻辑直接硬编码在 `DataProviderFactory.exe` 程序集中。随着本章内容的深入，你将看到更好的实现方式。

Entity Framework Core 简化了本章中我们正在实现的许多功能。从下一章开始，以及本书的剩余部分，你将使用 EF Core 进行数据访问。

首先，在项目文件中添加一个新的 `ItemGroup` 以及以下包：`Microsoft.Extensions.Configuration.Json`、`System.Data.Common`、`System.Data.Odbc`、`System.Data.OleDb` 和 `Microsoft.Data.SqlClient`，如下所示：

向项目中添加一个名为 `appsettings.json` 的新 JSON 文件，并将其内容更新为以下内容（根据你的具体环境更新连接字符串）：

## 配置文件

以下是 `appsettings.json` 文件的内容：

```json
{
"ProviderName": "SqlServer",
//"ProviderName": "OleDb",
//"ProviderName": "Odbc",
"SqlServer": {
// 对于 localdb 使用 @"Data Source=(localdb)\mssqllocaldb;Integrated Security=true;Initial Catalog=AutoLot"
"ConnectionString": "Data Source=.,5433;User Id=sa;Password=P@ssw0rd;Initial Catalog=AutoLot"
},
"Odbc": {
// 对于 localdb 使用 @"Driver={ODBC Driver 17 for SQL Server};Server=(localdb)\mssqllocaldb;Database=AutoLot;Trusted_Connection=Yes";
"ConnectionString": "Driver={ODBC Driver 17 for SQL Server};Server=localhost,5433;Database=AutoLot;UId=sa;Pwd=P@ssw0rd;"
},
"OleDb": {
// 如果使用 localdb 则用 @"Provider=SQLNCLI11;Data Source=(localdb)\mssqllocaldb;Initial Catalog=AutoLot;Integrated Security=SSPI"),
"ConnectionString": "Provider=SQLNCLI11;Data Source=.,5433;User Id=sa;Password=P@ssw0rd;Initial Catalog=AutoLot;"
}
}
```

## 项目文件更新

最后的更改是告知 MSBuild 在每次生成时将 JSON 文件复制到输出目录。通过添加以下内容来更新项目文件：

```xml
<CopyToOutputDirectory>Always</CopyToOutputDirectory>
```

> **注意**
> `CopyToOutputDirectory` 对空白字符敏感。请确保它全部在一行上，并且单词 `Always` 周围没有任何空格。

## 配置读取代码

现在你已经有了一个合适的 `appsettings.json`，可以使用 .NET Core 配置来读取 `provider` 和 `connectionString` 值。首先，将 `Program.cs` 顶部的 `using` 语句更新为以下内容：

```csharp
using System;
using System.Data.Common;
using System.Data.Odbc;
using System.Data.OleDb;
using System.IO;
using Microsoft.Data.SqlClient;
using Microsoft.Extensions.Configuration;
```

添加以下代码来读取配置，将 `DataProviderEnum` 设置为正确的值，获取连接字符串，并返回一个 `DbProviderFactory` 实例：

```csharp
enum DataProviderEnum
{
SqlServer,
#if PC
OleDb,
#endif
Odbc
}
static DbProviderFactory GetDbProviderFactory(
DataProviderEnum provider) => provider switch
{
DataProviderEnum.SqlServer
=> Microsoft.Data.SqlClient.SqlClientFactory.Instance,
DataProviderEnum.Odbc
=> System.Data.Odbc.OdbcFactory.Instance,
#if PC
DataProviderEnum.OleDb
=> System.Data.OleDb.OleDbFactory.Instance,
#endif
_ => null
};
static (DataProviderEnum Provider, string ConnectionString)
GetProviderFromConfiguration()
{
IConfiguration config = new ConfigurationBuilder()
.SetBasePath(Directory.GetCurrentDirectory())
.AddJsonFile("appsettings.json", true, true)
.Build();
var providerName = config["ProviderName"];
if (Enum.TryParse
(providerName, out DataProviderEnum provider))
{
return (provider,config[$"{providerName}:ConnectionString"]);
};
throw new Exception(
"提供了无效的数据提供程序值。");
}
```

## 主方法代码

假设你已经导入了 `System.Data`、`System.Data.Common` 和 `static System.Console` 命名空间，你可以像这样更新你的 `Main()` 方法：

```csharp
static void Main(string[] args)
{
Console.WriteLine("***** 数据提供程序工厂乐趣多 *****\n");
var (provider, connectionString)=
GetProviderFromConfiguration();
DbProviderFactory factory = GetDbProviderFactory(provider);
// 现在获取连接对象。
using (DbConnection connection = factory.CreateConnection())
{
if (connection == null)
{
Console.WriteLine($"无法创建连接对象");
return;
}
Console.WriteLine(
$"你的连接对象是: {connection.GetType().Name}");
connection.ConnectionString = connectionString;
connection.Open();
// 创建命令对象。
DbCommand command = factory.CreateCommand();
if (command == null)
{
Console.WriteLine($"无法创建命令对象");
return;
}
Console.WriteLine(
$"你的命令对象是: {command.GetType().Name}");
command.Connection = connection;
command.CommandText = "Select * From Inventory";
// 使用数据读取器打印数据。
using (DbDataReader dataReader = command.ExecuteReader())
{
Console.WriteLine(
$"你的数据读取器是: {dataReader.GetType().Name}");
Console.WriteLine("\n***** 当前库存 *****");
while (dataReader.Read())
{
Console.WriteLine($"-> 汽车 #{dataReader["Id"]} 是一辆 {dataReader["Make"]}。");
}
}
}
Console.ReadLine();
}
```

请注意，出于诊断目的，你使用了反射服务来打印底层连接、命令和数据读取器的名称。如果你运行此应用程序，你将在控制台中看到 `AutoLot` 数据库的 `Inventory` 表中的当前数据，如下所示：

```
***** 数据提供程序工厂乐趣多 *****
你的连接对象是: SqlConnection
你的命令对象是: SqlCommand
你的数据读取器对象是: SqlDataReader
***** 当前库存 *****
-> 汽车 #1 是一辆 VW。
-> 汽车 #2 是一辆 Ford。
-> 汽车 #3 是一辆 Saab。
-> 汽车 #4 是一辆 Yugo。
-> 汽车 #5 是一辆 BMW。
-> 汽车 #6 是一辆 BMW。
-> 汽车 #7 是一辆 BMW。
```

现在更改 `settings` 文件以指定不同的提供程序。代码将拾取相关的连接字符串并产生与之前相同的输出，只是类型特定信息会有所不同。

当然，根据你对 ADO.NET 的经验，你可能对连接、命令和数据读取器对象实际*做*什么有些不确定。暂时不必纠结于细节（毕竟本章还有不少篇幅！）。在这一点上，只要知道你可以使用 ADO.NET 数据提供程序工厂模型来构建一个单一的代码库，该代码库能够以声明方式使用各种数据提供程序，这就足够了。

### 数据提供程序工厂模型的潜在缺点

尽管这是一个强大的模型，但你必须确保代码库仅通过抽象基类的成员使用所有提供程序共有的类型和方法。因此，在编写代码库时，你只能使用 `DbConnection`、`DbCommand` 以及 `System.Data.Common` 命名空间中其他类型所公开的成员。

鉴于此，你可能会发现这种通用方法阻止你直接访问特定 DBMS 的一些高级功能。如果你必须能够调用底层提供程序（例如 `SqlConnection`）的特定成员，你可以像下面这个示例一样，使用显式强制转换来实现：

```csharp
if (connection is SqlConnection sqlConnection)
{
    // 打印所使用的 SQL Server 版本。
    WriteLine(sqlConnection.ServerVersion);
}
```

然而，这样做时，你的代码库会变得稍微难以维护（并且灵活性降低），因为你必须添加许多运行时检查。尽管如此，如果你需要以尽可能灵活的方式构建 ADO.NET 数据访问库，数据提供程序工厂模型为此提供了一个很好的机制。

> **注意**
>
> Entity Framework Core 及其对依赖注入的支持极大地简化了需要访问不同数据源的数据访问库的构建。

完成这第一个示例后，你现在可以深入探讨使用 ADO.NET 的细节了。

## 深入理解连接、命令与数据读取器

如前一示例所示，ADO.NET 允许你通过数据提供程序中的连接、命令和数据读取器对象与数据库进行交互。现在，你将创建一个扩展示例，以更深入地理解 ADO.NET 中的这些对象。

在前一个示例中，当你想要连接数据库并使用数据读取器对象读取记录时，需要执行以下步骤：

1.  分配、配置并打开连接对象。
2.  分配并配置命令对象，将连接对象作为构造函数参数或通过 `Connection` 属性指定。
3.  在配置好的命令类上调用 `ExecuteReader()` 方法。
4.  使用数据读取器的 `Read()` 方法处理每条记录。

首先，创建一个名为 `AutoLot.DataReader` 的新控制台应用程序项目，添加 `Microsoft.Data.SqlClient` 包，并导入 `Microsoft.Data.SqlClient` 命名空间。以下是 `Main()` 方法中的完整代码（后续将进行分析）：

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("***** 数据读取器之趣 *****\n");
        // 创建并打开连接。
        using (SqlConnection connection = new SqlConnection())
        {
            connection.ConnectionString =
                @"Data Source=.,5433;User Id=sa;Password=P@ssw0rd;Initial Catalog=AutoLot";
            connection.Open();
            // 创建 SQL 命令对象。
            string sql = "Select * From Inventory";
            SqlCommand myCommand = new SqlCommand(sql, connection);
            // 通过 ExecuteReader() 获取数据读取器。
            using (SqlDataReader myDataReader = myCommand.ExecuteReader())
            {
                // 遍历结果。
                while (myDataReader.Read())
                {
                    Console.WriteLine($"-> 品牌: {myDataReader["Make"]}, 昵称: {myDataReader["PetName"]}, 颜色: {myDataReader["Color"]}.");
                }
            }
        }
        Console.ReadLine();
    }
}
```

### 使用连接对象

使用数据提供程序的第一步是使用连接对象（如你所记，它派生自 `DbConnection`）与数据源建立会话。.NET Core 连接对象通过格式化的*连接字符串*提供；该字符串包含多个由分号分隔的名称-值对。你使用这些信息来标识要连接的机器名称、所需的安全设置、该机器上的数据库名称以及其他特定于数据提供程序的信息。

从前面的代码可以推断出，`Initial Catalog` 名称指的是你要建立会话的数据库。`Data Source` 名称标识了维护该数据库的机器名称。我使用的是 `".,5433"`，它指向主机（句点）和端口 5433，这是我的 Docker 容器 SQL Server 实例。如果你使用的是不同的实例，可以将该属性定义为 `machinename\instance`。例如，`MYSERVER\SQLSERVER2016` 表示 `MYSERVER` 是服务器名称，`SQLSERVER2016` 是实例名称。如果机器是本地开发机器，你可以使用句点 (`.`) 或令牌 (`local`) 作为服务器名称。如果 SQL Server 实例是默认实例，则省略实例名称。例如，如果你在本地计算机上安装的 Microsoft SQL Server 默认实例上创建了 `AutoLot` 数据库，则应使用 `"Data Source=(local)"`。

除此之外，你还可以提供任意数量的表示安全凭据的令牌。如果 `Integrated Security` 设置为 `true`，则将使用当前 Windows 帐户凭据进行身份验证和授权。

建立连接字符串后，你可以调用 `Open()` 方法与 DBMS 建立连接。除了 `ConnectionString`、`Open()` 和 `Close()` 成员之外，连接对象还提供了许多成员，允许你配置有关连接的其他设置，例如超时设置和事务信息。表 21-4 列出了 `DbConnection` 基类的一些（但不是全部）成员。

**表 21-4.** `DbConnection` 类型的成员

| 成员 | 含义 |
| --- | --- |
| `BeginTransaction()` | 使用此方法开始数据库事务。 |
| `ChangeDatabase()` | 使用此方法更改打开的连接上的数据库。 |
| `ConnectionTimeout` | 此只读属性返回在终止连接并生成错误之前等待建立连接的时间（默认值取决于提供程序）。如果要更改默认值，请在连接字符串中指定 `Connect Timeout` 段（例如 `Connect Timeout=30`）。 |
| `Database` | 此只读属性获取连接对象所维护的数据库名称。 |
| `DataSource` | 此只读属性获取连接对象所维护的数据库位置。 |
| `GetSchema()` | 此方法返回一个包含数据源架构信息的 `DataTable` 对象。 |
| `State` | 此只读属性获取连接的当前状态，由 `ConnectionState` 枚举表示。 |

`DbConnection` 类型的属性通常是只读的，仅在你想在运行时获取连接的特征时有用。当你需要覆盖默认设置时，必须修改连接字符串本身。例如，以下连接字符串将 `connection timeout` 设置从默认值（SQL Server 为 15 秒）更改为 30 秒：

```csharp
using(SqlConnection connection = new SqlConnection())
{
    connection.ConnectionString =
        @"Data Source=.,5433;User Id=sa;Password=P@ssw0rd;Initial Catalog=AutoLot;Connect Timeout=30";
    connection.Open();
}
```

以下代码输出传入的 `SqlConnection` 的详细信息：

```csharp
static void ShowConnectionStatus(SqlConnection connection)
{
    // 显示当前连接对象的各种统计信息。
    Console.WriteLine("***** 关于你的连接的信息 *****");
    Console.WriteLine($@"数据库位置：
{connection.DataSource}");
    Console.WriteLine($"数据库名称：{connection.Database}");
    Console.WriteLine($@"超时时间：
{connection.ConnectionTimeout}");
    Console.WriteLine($"连接状态：
{connection.State}\n");
}
```

虽然这些属性大多不言自明，但 `State` 属性值得特别一提。你可以将此属性赋值为 `ConnectionState` 枚举中的任何值，如下所示：

```
public enum ConnectionState
{
Broken,
Closed,
Connecting,
Executing,
Fetching,
Open
}
```

然而，唯一有效的 `ConnectionState` 值是 `ConnectionState.Open`、`ConnectionState.Connecting` 和 `ConnectionState.Closed`（此枚举的其余成员保留供将来使用）。此外，即使连接状态当前是 `ConnectionState.Closed`，关闭连接也始终是安全的。

## 使用 `ConnectionStringBuilder` 对象

以编程方式处理连接字符串可能很繁琐，因为它们通常表示为字符串字面量，这既难以维护又容易出错。符合 .NET Core 标准的数据提供程序支持连接字符串生成器对象，它允许你使用强类型属性来建立名称-值对。请考虑对当前 `Main()` 方法进行如下更新：

```
var connectionStringBuilder = new SqlConnectionStringBuilder
{
InitialCatalog = "AutoLot",
DataSource = ".,5433",
UserID = "sa",
Password = "P@ssw0rd",
ConnectTimeout = 30
};
connection.ConnectionString =
connectionStringBuilder.ConnectionString;
```

在此次迭代中，你创建了一个 `SqlConnectionStringBuilder` 实例，相应地设置了属性，并通过 `ConnectionString` 属性获取了内部字符串。另请注意，你使用了该类型的默认构造函数。如果你愿意，也可以通过传入一个现有的连接字符串作为起点来创建数据提供程序的连接字符串生成器对象实例（当你从外部源动态读取这些值时，这会很有帮助）。一旦你用初始字符串数据填充了该对象，就可以使用相关属性更改特定的名称-值对。

### 使用 `Command` 对象

既然你已经更好地理解了连接对象的作用，下一步就是研究如何向相关数据库提交 SQL 查询。`SqlCommand` 类型（派生自 `DbCommand`）是 SQL 查询、表名或存储过程的面向对象表示。你可以使用 `CommandType` 属性指定命令的类型，该属性可以取 `CommandType` 枚举中的任何值，如下所示：

```
public enum CommandType
{
StoredProcedure,
TableDirect,
Text // 默认值。
}
```

创建命令对象时，你可以将 SQL 查询作为构造函数参数或直接通过 `CommandText` 属性来建立。此外，在创建命令对象时，你需要指定要使用的连接。同样，你可以将其作为构造函数参数或通过 `Connection` 属性来完成。请考虑以下代码片段：

```
// 通过构造函数参数创建命令对象。
string sql = "Select * From Inventory";
SqlCommand myCommand = new SqlCommand(sql, connection);
// 通过属性创建另一个命令对象。
SqlCommand testCommand = new SqlCommand();
testCommand.Connection = connection;
testCommand.CommandText = sql;
```

请注意，此时你实际上并未将 SQL 查询提交给 `AutoLot` 数据库，而是为将来使用准备好了命令对象的状态。`表 21-5.` 重点介绍了 `DbCommand` 类型的一些其他成员。

`表 21-5.` `DbCommand` 类型的成员

| 成员 | 含义 |
| --- | --- |
| `CommandTimeout` | 获取或设置在终止尝试并生成错误之前等待命令执行的时间。默认值为 30 秒。 |
| `Connection` | 获取或设置此 `DbCommand` 实例使用的 `DbConnection`。 |
| `Parameters` | 获取用于参数化查询的 `DbParameter` 对象集合。 |
| `Cancel()` | 取消命令的执行。 |
| `ExecuteReader()` | 执行 SQL 查询并返回数据提供程序的 `DbDataReader` 对象，该对象提供对查询结果的只进、只读访问。 |
| `ExecuteNonQuery()` | 执行 SQL 非查询（例如，插入、更新、删除或创建表）。 |
| `ExecuteScalar()` | `ExecuteReader()` 方法的轻量级版本，专为单例查询（例如，获取记录计数）而设计。 |
| `Prepare()` | 在数据源上创建命令的预编译（或已编译）版本。你可能知道，预编译查询执行速度稍快，并且在需要多次执行相同查询（通常每次使用不同的参数）时非常有用。 |

### 使用 `Data Reader`

建立活动连接和 SQL 命令后，下一步是将查询提交到数据源。你可能猜到了，有多种方法可以做到这一点。`DbDataReader` 类型（实现 `IDataReader`）是从数据存储中获取信息的最简单、最快的方法。回想一下，数据读取器表示一次返回一条记录的只读、只进数据流。因此，数据读取器仅在向底层数据存储提交 SQL 选择语句时有用。

当你需要快速迭代大量数据并且不需要维护内存中的表示时，数据读取器非常有用。例如，如果你从一个表中请求 20,000 条记录以存储到文本文件中，那么将这些信息保存在 `DataSet` 中会相当消耗内存（因为 `DataSet` 会同时将整个查询结果保存在内存中）。

更好的方法是创建一个数据读取器，让它尽可能快地遍历每条记录。但请注意，数据读取器对象（与你稍后将检查的数据适配器对象不同）会保持与数据源的打开连接，直到你显式关闭该连接。

你可以通过调用 `ExecuteReader()` 从命令对象获取数据读取器对象。数据读取器表示它从数据库读取的当前记录。数据读取器有一个索引器方法（例如，C# 中的 `[]` 语法），允许你访问当前记录中的列。你可以按名称或从零开始的整数访问该列。

以下对数据读取器的使用利用了 `Read()` 方法来确定何时到达记录的末尾（使用 `false` 返回值）。对于从数据库读取的每条传入记录，你使用类型索引器打印出每辆汽车的制造商、昵称和颜色。另请注意，一旦处理完记录，你就调用 `Close()`，这会释放连接对象。

```
static void Main(string[] args)
{
...
// 通过 ExecuteReader() 获取数据读取器。
using(SqlDataReader myDataReader = myCommand.ExecuteReader())
{
// 循环遍历结果。
while (myDataReader.Read())
{
WriteLine($"-> 制造商: { myDataReader["Make"]}, 昵称: { myDataReader["PetName"]}, 颜色: { myDataReader["Color"]}.");
}
}
ReadLine();
}
```

在前面的代码片段中，你重载了数据读取器对象的索引器，使其接受 `string`（表示列名）或 `int`（表示列的序号位置）。因此，你可以通过以下更新来清理当前的读取器逻辑（并避免硬编码的字符串名称）（注意 `FieldCount` 属性的使用）：

```
while (myDataReader.Read())
{
for (int i = 0; i < myDataReader.FieldCount; i++)
{
Console.Write(i != myDataReader.FieldCount - 1
? $"{myDataReader.GetName(i)} = {myDataReader.GetValue(i)}, "
: $"{myDataReader.GetName(i)} = {myDataReader.GetValue(i)} ");
}
Console.WriteLine();
}
```

此时，如果你编译并运行项目，应该会看到 `AutoLot` 数据库的 `Inventory` 表中所有汽车的列表。以下输出显示了修改后的输出：

# 数据读取器乐趣无限

## 关于你连接的信息

```
数据库位置：.,5433
数据库名称：AutoLot
超时时间：30
连接状态：已打开
Id = 1, 制造商 = VW, 颜色 = Black, 昵称 = Zippy
Id = 2, 制造商 = Ford, 颜色 = Rust, 昵称 = Rusty
Id = 3, 制造商 = Saab, 颜色 = Black, 昵称 = Mel
Id = 4, 制造商 = Yugo, 颜色 = Yellow, 昵称 = Clunker
Id = 5, 制造商 = BMW, 颜色 = Black, 昵称 = Bimmer
Id = 6, 制造商 = BMW, 颜色 = Green, 昵称 = Hank
Id = 7, 制造商 = BMW, 颜色 = Pink, 昵称 = Pinky
```

## 使用数据读取器获取多个结果集

数据读取器对象可以使用单个命令对象获取多个结果集。例如，如果你想获取 `Inventory` 表中的所有行以及 `Customers` 表中的所有行，可以使用分号分隔符指定两个 SQL `Select` 语句，如下所示：

```csharp
string sql = "Select * From Inventory;Select * from Customers";
```

获取数据读取器后，可以使用 `NextResult()` 方法遍历每个结果集。请注意，你始终会自动获得第一个结果集。因此，如果你想读取每个表中的所有行，可以构建以下迭代结构：

```csharp
do
{
    while (myDataReader.Read())
    {
        for (int i = 0; i < myDataReader.FieldCount; i++)
        {
            Console.Write(i != myDataReader.FieldCount - 1
                ? $"{myDataReader.GetName(i)} = {myDataReader.GetValue(i)}, "
                : $"{myDataReader.GetName(i)} = {myDataReader.GetValue(i)} ");
        }
        Console.WriteLine();
    }
    Console.WriteLine();
} while (myDataReader.NextResult());
```

至此，你应该对数据读取器对象所提供的功能有了更清晰的认识。请始终记住，数据读取器只能处理 SQL `Select` 语句；你不能使用它们通过 `Insert`、`Update` 或 `Delete` 请求来修改现有的数据库表。修改现有数据库需要对命令对象进行进一步研究。

## 处理创建、更新和删除查询

`ExecuteReader()` 方法提取一个数据读取器对象，该对象允许你使用只进、只读的信息流来检查 SQL `Select` 语句的结果。但是，当你想要提交导致修改给定表（或任何其他非查询 SQL 语句，例如创建表或授予权限）的 SQL 语句时，你需要调用命令对象的 `ExecuteNonQuery()` 方法。此单一方法根据命令文本的格式执行插入、更新和删除操作。

> **注意**
>
> 从技术上讲，`非查询` 是指不返回结果集的 SQL 语句。因此，`Select` 语句是查询，而 `Insert`、`Update` 和 `Delete` 语句则不是。鉴于此，`ExecuteNonQuery()` 返回一个表示受影响行数的 `int`，而不是一组新的记录。

到目前为止，本章中的所有数据库交互示例都只打开了连接并使用它们来检索数据。这只是使用数据库工作的一部分；除非数据访问框架也完全支持创建、读取、更新和删除（CRUD）功能，否则它的作用将非常有限。接下来，你将学习如何通过调用 `ExecuteNonQuery()` 来实现这一点。

首先，创建一个名为 `AutoLot.DAL`（`AutoLot 数据访问层` 的缩写）的新 C# 类库项目，删除默认的类文件，并将 `Microsoft.Data.SqlClient` 包添加到项目文件中，如下所示：

在构建执行数据操作的类之前，我们将首先创建一个表示 `Car` 表的 C# 类。

### 创建 Car 模型

现代数据访问库使用类（通常称为 `模型或实体`）来表示和传输数据库中的数据。你将在下一章中看到，这个概念是诸如 Entity Framework Core 之类的 ORM 的基础，但现在，你只需创建一个模型来表示 `Inventory` 表中的一行。向你的项目添加一个名为 `Models` 的新文件夹，并添加一个名为 `Car` 的新 `public` 类。将代码更新为以下内容：

```csharp
public class Car
{
    public int Id { get; set; }
    public string Color { get; set; }
    public string Make { get; set; }
    public string PetName { get; set; }
}
```

这个类稍后将会用到。

### 添加 InventoryDAL 类

接下来，添加一个名为 `DataOperations` 的新文件夹。在此新文件夹中，添加一个名为 `InventoryDAL.cs` 的新类，并将该类更改为 `public`。此类将定义各种成员，用于与 `AutoLot` 数据库的 `Inventory` 表进行交互。最后，导入以下命名空间：

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using AutoLot.DAL.Models;
using Microsoft.Data.SqlClient;
```

#### 添加构造函数

创建一个接受字符串参数（`connectionString`）的构造函数，并将该值分配给一个类级变量。接下来，创建一个无参构造函数，该构造函数将默认连接字符串传递给另一个构造函数。这使得调用代码可以在必要时更改默认连接字符串。相关代码如下：

```csharp
private readonly string _connectionString;
public InventoryDAL() : this(
    @"Data Source=.,5433;User Id=sa;Password=P@ssw0rd;Initial Catalog=AutoLot")
{
}
public InventoryDAL(string connectionString)
    => _connectionString = connectionString;
```

#### 打开和关闭连接

接下来，添加一个类级变量来保存数据访问代码将使用的连接。同时，添加两个方法，一个用于打开连接（`OpenConnection()`），另一个用于关闭连接（`CloseConnection()`）。在 `CloseConnection()` 方法中，检查连接的状态，如果它没有关闭，则在连接上调用 `Close()`。代码清单如下：

```csharp
private SqlConnection _sqlConnection = null;
private void OpenConnection()
{
    _sqlConnection = new SqlConnection
    {
        ConnectionString = _connectionString
    };
    _sqlConnection.Open();
}
private void CloseConnection()
{
    if (_sqlConnection?.State != ConnectionState.Closed)
    {
        _sqlConnection?.Close();
    }
}
```

为简洁起见，`InventoryDAL` 类中的大多数方法不会测试可能的异常，也不会抛出自定义异常来报告执行过程中的各种问题（例如，格式错误的连接字符串）。如果你要构建一个工业级的数据访问库，你绝对应该使用结构化异常处理技术（如第 7 章所述）来处理任何运行时异常。

#### 添加 IDisposable

将 `IDisposable` 接口添加到类定义中，如下所示：

```csharp
public class InventoryDAL : IDisposable
{
    ...
}
```

接下来，实现可释放模式，在 `SqlConnection` 对象上调用 `Dispose`：

```csharp
bool _disposed = false;
protected virtual void Dispose(bool disposing)
{
    if (_disposed)
    {
        return;
    }
    if (disposing)
    {
        _sqlConnection.Dispose();
    }
    _disposed = true;
}
public void Dispose()
{
    Dispose(true);
    GC.SuppressFinalize(this);
}
```

#### 添加选择方法

首先，结合你对 `Command` 对象、`DataReader` 和泛型集合的已有知识，从 `Inventory` 表中获取所有记录。如本章前面所述，数据提供程序的数据读取器对象允许使用 `Read()` 方法以只读、只进机制选择记录。在此示例中，`DataReader` 上的 `CommandBehavior` 属性设置为在读取器关闭时自动关闭连接。`GetAllInventory()` 方法返回一个 `List<Car>` 来表示 `Inventory` 表中的所有数据：

```csharp
public List<Car> GetAllInventory()
{
    OpenConnection();
    // 这将保存记录。
    List<Car> inventory = new List<Car>();
    // 准备命令对象。
    string sql = "Select * From Inventory";
    using SqlCommand command =
        new SqlCommand(sql, _sqlConnection)
        {
            CommandType = CommandType.Text
        };
    command.CommandType = CommandType.Text;
    SqlDataReader dataReader =
        command.ExecuteReader(CommandBehavior.CloseConnection);
    while (dataReader.Read())
    {
        inventory.Add(new Car
        {
            Id = (int)dataReader["Id"],
            Color = (string)dataReader["Color"],
            Make = (string)dataReader["Make"],
            PetName = (string)dataReader["PetName"]
        });
    }
    dataReader.Close();
    return inventory;
}
```

下一个选择方法根据 `CarId` 获取单个汽车：

```csharp
public Car GetCar(int id)
{
    OpenConnection();
    Car car = null;
    //出于安全原因，应使用参数
    string sql = $"Select * From Inventory where Id = {id}";
    using SqlCommand command =
        new SqlCommand(sql, _sqlConnection)
        {
            CommandType = CommandType.Text
        };
    SqlDataReader dataReader =
        command.ExecuteReader(CommandBehavior.CloseConnection);
    while (dataReader.Read())
    {
        car = new Car
        {
            Id = (int) dataReader["Id"],
            Color = (string) dataReader["Color"],
            Make = (string) dataReader["Make"],
            PetName = (string) dataReader["PetName"]
        };
    }
    dataReader.Close();
    return car;
}
```

> **注意：** 像这样将用户输入直接接受进原始 SQL 语句通常是一种不良实践。本章稍后将更新此代码以使用参数。

### 插入新汽车

向 `Inventory` 表中插入新记录就像格式化 SQL `Insert` 语句（基于用户输入）、打开连接、使用命令对象调用 `ExecuteNonQuery()` 以及关闭连接一样简单。你可以通过向 `InventoryDAL` 类型添加一个名为 `InsertAuto()` 的公共方法来查看其实际效果，该方法接受三个参数，这些参数映射到 `Inventory` 表的非标识列（`Color`、`Make` 和 `PetName`）。你使用这些参数来格式化一个字符串类型以插入新记录。最后，使用你的 `SqlConnection` 对象执行 SQL 语句。

```csharp
public void InsertAuto(string color, string make, string petName)
{
    OpenConnection();
    // 格式化并执行 SQL 语句。
    string sql = $"Insert Into Inventory (Make, Color, PetName) Values ('{make}', '{color}', '{petName}')";
    // 使用我们的连接执行。
    using (SqlCommand command = new SqlCommand(sql, _sqlConnection))
    {
        command.CommandType = CommandType.Text;
        command.ExecuteNonQuery();
    }
    CloseConnection();
}
```

上述方法接受三个字符串值，只要调用代码按正确顺序传递字符串即可正常工作。更好的方法是使用 `Car` 模型来创建一个强类型方法，确保所有属性按正确顺序传递给该方法。

#### 创建强类型 `InsertCar()` 方法

向你的 `InventoryDAL` 类添加另一个 `InsertAuto()` 方法，该方法接受一个 `Car` 模型作为参数。同时，在类顶部添加 `using AutoLot.DAL.Models`，如下所示：

```csharp
public void InsertAuto(Car car)
{
    OpenConnection();
    // 格式化并执行 SQL 语句。
    string sql = "Insert Into Inventory (Make, Color, PetName) Values " +
        $"('{car.Make}', '{car.Color}', '{car.PetName}')";
    // 使用我们的连接执行。
    using (SqlCommand command = new SqlCommand(sql, _sqlConnection))
    {
        command.CommandType = CommandType.Text;
        command.ExecuteNonQuery();
    }
    CloseConnection();
}
```

定义表示关系数据库中记录的类是构建数据访问库的常见方式。

### 添加删除逻辑

删除现有记录就像插入新记录一样简单。与创建 `InsertAuto()` 代码时不同，这次你将了解一个重要的 `try`/`catch` 作用域，它处理尝试删除 `Customers` 表中个人当前已订购的汽车的可能性。外键的默认 `INSERT` 和 `UPDATE` 选项默认会阻止删除链接表中的相关记录。发生这种情况时，会抛出 `SqlException`。真正的程序会智能地处理该错误；然而，在此示例中，你只是抛出一个新异常。将以下方法添加到 `InventoryDAL` 类类型中：

# 使用参数化命令对象进行数据访问

## 添加更新逻辑

在更新 `Inventory` 表中现有记录时，首先要决定的是允许调用者更改什么，无论是汽车的颜色、昵称、品牌，还是所有这些。一种让调用者拥有完全灵活性的方法是定义一个接受 `string` 类型来表示任何 SQL 语句的方法，但这充其量是有风险的。

理想情况下，你希望有一组方法允许调用者以多种方式更新记录。然而，对于这个简单的数据访问库，你将定义一个单一方法，允许调用者更新给定汽车的昵称，如下所示：

```csharp
public void UpdateCarPetName(int id, string newPetName)
{
    OpenConnection();
    // 获取要修改昵称的汽车 ID。
    string sql = $"Update Inventory Set PetName = '{newPetName}' Where Id = '{id}'";
    using (SqlCommand command = new SqlCommand(sql, _sqlConnection))
    {
        command.ExecuteNonQuery();
    }
    CloseConnection();
}
```

## 使用参数化命令对象

目前，`InventoryDAL` 类型的插入、更新和删除逻辑对每个 SQL 查询都使用硬编码的字符串字面量。使用参数化查询，SQL 参数是对象，而不是简单的文本块。以更面向对象的方式处理 SQL 查询有助于减少拼写错误（得益于强类型属性）；此外，参数化查询通常比字面量 SQL 字符串执行得更快，因为它们只解析一次（而不是每次将 SQL 字符串分配给 `CommandText` 属性时都解析）。参数化查询还有助于防范 SQL 注入攻击（一个众所周知的数据访问安全问题）。

为了支持参数化查询，ADO.NET 命令对象维护了一个单独参数对象的集合。默认情况下，此集合为空，但你可以插入任意数量的参数对象，这些对象映射到 SQL 查询中的占位符参数。当你希望将 SQL 查询中的参数与命令对象参数集合中的成员关联时，可以在 SQL 文本参数前加上 `@` 符号（至少在使用 Microsoft SQL Server 时如此；并非所有 DBMS 都支持此表示法）。

### 使用 `DbParameter` 类型指定参数

在构建参数化查询之前，你需要熟悉 `DbParameter` 类型（它是特定提供程序参数对象的基类）。该类维护了许多属性，允许你配置参数的名称、大小和数据类型，以及其他特征，包括参数的方向。表 21-6 描述了 `DbParameter` 类型的一些关键属性。

**表 21-6.** `DbParameter` 类型的关键成员

| 属性 | 含义 |
| --- | --- |
| `DbType` | 获取或设置参数的本机数据类型，以 CLR 数据类型表示。 |
| `Direction` | 获取或设置参数是仅输入、仅输出、双向还是返回值参数。 |
| `IsNullable` | 获取或设置参数是否接受 null 值。 |
| `ParameterName` | 获取或设置 `DbParameter` 的名称。 |
| `Size` | 获取或设置参数数据的最大字节大小；这仅对文本数据有用。 |
| `Value` | 获取或设置参数的值。 |

现在，让我们通过重新编写 `InventoryDAL` 方法以使用参数，来看看如何填充命令对象的 `DbParameter` 兼容对象集合。

### 更新 `GetCar` 方法

`GetCar` 方法的原始实现在构建用于检索汽车数据的 SQL 字符串时使用了 C# 字符串插值。要更新此方法，请创建一个具有适当值的 `SqlParameter` 实例，如下所示：

```csharp
SqlParameter param = new SqlParameter
{
    ParameterName = "@carId",
    Value = id,
    SqlDbType = SqlDbType.Int,
    Direction = ParameterDirection.Input
};
```

`ParameterName` 必须与 SQL 查询中使用的名称匹配（你接下来将更新它），类型必须与数据库列类型匹配，方向取决于参数是用于将数据传入查询（`ParameterDirection.Input`）还是用于从查询返回数据（`ParameterDirection.Output`）。参数也可以定义为输入/输出或作为返回值（例如，来自存储过程）。

接下来，更新 SQL 字符串以使用参数名称（`"@carId"`）而不是 C# 字符串插值结构（`"{id}"`）。

```csharp
string sql = "Select * From Inventory where Id = @carId";
```

最后的更新是将新参数添加到命令对象的 `Parameters` 集合中：

```csharp
command.Parameters.Add(param);
```

### 更新 `DeleteCar` 方法

同样，`DeleteCar` 方法的原始实现使用了 C# 字符串插值。要更新此方法，请创建一个具有适当值的 `SqlParameter` 实例，如下所示：

```csharp
SqlParameter param = new SqlParameter
{
    ParameterName = "@carId",
    Value = id,
    SqlDbType = SqlDbType.Int,
    Direction = ParameterDirection.Input
};
```

接下来，更新 SQL 字符串以使用参数名称（`"@carId"`）。

```csharp
string sql = "Delete from Inventory where Id = @carId";
```

最后的更新是将新参数添加到命令对象的 `Parameters` 集合中：

```csharp
command.Parameters.Add(param);
```

### 更新 `UpdateCarPetName` 方法

此方法需要两个参数，一个用于汽车 Id，另一个用于新的 PetName。第一个参数的创建方式与前两个示例相同（变量名不同），第二个参数创建一个映射到数据库 `NVarChar` 类型（来自 `Inventory` 表的 `PetName` 字段类型）的参数。请注意，设置了 `Size`。确保此大小与数据库字段大小匹配非常重要，以免在执行命令时产生问题。

```csharp
SqlParameter paramId = new SqlParameter
{
    ParameterName = "@carId",
    Value = id,
    SqlDbType = SqlDbType.Int,
    Direction = ParameterDirection.Input
};
SqlParameter paramName = new SqlParameter
{
    ParameterName = "@petName",
    Value = newPetName,
    SqlDbType = SqlDbType.NVarChar,
    Size = 50,
    Direction = ParameterDirection.Input
};
```

接下来，更新 SQL 字符串以使用参数：

```csharp
string sql = $"Update Inventory Set PetName = @petName Where Id = @carId";
```

最后的更新是将新参数添加到命令对象的 `Parameters` 集合中：

```csharp
command.Parameters.Add(paramId);
command.Parameters.Add(paramName);
```

### 更新 `InsertAuto` 方法

添加以下版本的 `InsertAuto()` 方法以利用参数对象：

```csharp
public void DeleteCar(int id)
{
    OpenConnection();
    // 获取要删除的汽车 ID，然后执行删除。
    string sql = $"Delete from Inventory where Id = '{id}'";
    using (SqlCommand command = new SqlCommand(sql, _sqlConnection))
    {
        try
        {
            command.CommandType = CommandType.Text;
            command.ExecuteNonQuery();
        }
        catch (SqlException ex)
        {
            Exception error = new Exception("抱歉！该汽车已被订购！", ex);
            throw error;
        }
    }
    CloseConnection();
}
```

```
public void InsertAuto(Car car)
{
OpenConnection();
// 注意 SQL 查询中的“占位符”。
string sql = "Insert Into Inventory" +
"(Make, Color, PetName) Values" +
"(@Make, @Color, @PetName)";
// 此命令将包含内部参数。
using (SqlCommand command = new SqlCommand(sql, _sqlConnection))
{
// 填充参数集合。
SqlParameter parameter = new SqlParameter
{
ParameterName = "@Make",
Value = car.Make,
SqlDbType = SqlDbType.NVarChar,
Size = 50,
Direction = ParameterDirection.Input
};
command.Parameters.Add(parameter);
parameter = new SqlParameter
{
ParameterName = "@Color",
Value = car.Color,
SqlDbType = SqlDbType.NVarChar,
Size = 50,
Direction = ParameterDirection.Input
};
command.Parameters.Add(parameter);
parameter = new SqlParameter
{
ParameterName = "@PetName",
Value = car.PetName,
SqlDbType = SqlDbType.NVarChar,
Size = 50,
Direction = ParameterDirection.Input
};
command.Parameters.Add(parameter);
command.ExecuteNonQuery();
CloseConnection();
}
}
```

虽然构建参数化查询通常需要更多代码，但最终结果是一种更便捷的方式，可以以编程方式调整 SQL 语句，并获得更好的整体性能。当你想触发存储过程时，它们也极其有用。

### 执行存储过程

回顾一下，*存储过程*是存储在数据库中的命名 SQL 代码块。你可以构建存储过程，使其返回一组行或标量数据类型，或执行任何其他有意义的操作（例如，插入、更新或删除记录）；你还可以让它们接受任意数量的可选参数。最终结果是一个工作单元，其行为类似于典型的方法，区别在于它位于数据存储中，而不是二进制业务对象中。目前，你的 `AutoLot` 数据库定义了一个名为 `GetPetName` 的存储过程。

现在考虑 `InventoryDAL` 类型的以下最终方法（目前），该方法调用你的存储过程：

```
public string LookUpPetName(int carId)
{
OpenConnection();
string carPetName;
// 建立存储过程名称。
using (SqlCommand command = new SqlCommand("GetPetName", _sqlConnection))
{
command.CommandType = CommandType.StoredProcedure;
// 输入参数。
SqlParameter param = new SqlParameter
{
ParameterName = "@carId",
SqlDbType = SqlDbType.Int,
Value = carId,
Direction = ParameterDirection.Input
};
command.Parameters.Add(param);
// 输出参数。
param = new SqlParameter
{
ParameterName = "@petName",
SqlDbType = SqlDbType.NVarChar,
Size = 50,
Direction = ParameterDirection.Output
};
command.Parameters.Add(param);
// 执行存储过程。
command.ExecuteNonQuery();
// 返回输出参数。
carPetName = (string)command.Parameters["@petName"].Value;
CloseConnection();
}
return carPetName;
}
```

调用存储过程的一个重要方面是要记住，命令对象可以表示一条 SQL 语句（默认）或一个存储过程的名称。当你想要通知命令对象它将调用一个存储过程时，你需要传入该过程的名称（作为构造函数参数或通过使用 `CommandText` 属性），并且必须将 `CommandType` 属性设置为 `CommandType.StoredProcedure`。（如果你未能执行此操作，将收到运行时异常，因为命令对象默认期望一条 SQL 语句。）

接下来，请注意 `@petName` 参数的 `Direction` 属性被设置为 `ParameterDirection.Output`。和之前一样，你将每个参数对象添加到命令对象的参数集合中。

在通过调用 `ExecuteNonQuery()` 完成存储过程后，你可以通过检查命令对象的参数集合并进行相应的强制转换来获取输出参数的值。

```
// 返回输出参数。
carPetName = (string)command.Parameters["@petName"].Value;
```

至此，你拥有一个极其简单的数据访问库，可以用来构建客户端以显示和编辑数据。你尚未研究如何构建图形用户界面，因此接下来你将从一个新的控制台应用程序测试你的数据库。

## 创建基于控制台的客户端应用程序

向 `AutoLot.DAL` 解决方案中添加一个新的控制台应用程序（命名为 `AutoLot.Client`）。将新项目设置为启动项目（在解决方案资源管理器中右键单击该项目，然后选择“设为启动项目”），并添加对 `AutoLot.DAL` 项目的引用。将以下 `using` 语句添加到 `Program.cs` 文件的顶部：

```
using AutoLot.DAL.DataOperations;
using AutoLot.DAL.Models;
```

将 `Main()` 方法替换为以下代码以测试 `AutoLot.DAL`：

```
class Program
{
    static void Main(string[] args)
    {
        InventoryDAL dal = new InventoryDAL();
        var list = dal.GetAllInventory();
        Console.WriteLine(" ************** 所有汽车 ************** ");
        Console.WriteLine("Id\t 品牌\t 颜色\t 宠物名");
        foreach (var itm in list)
        {
            Console.WriteLine($"{itm.Id}\t{itm.Make}\t{itm.Color}\t{itm.PetName}");
        }
        Console.WriteLine();
        var car = dal.GetCar(list.OrderBy(x=>x.Color).Select(x => x.Id).First());
        Console.WriteLine(" ************** 按颜色排序的第一辆车 ************** ");
        Console.WriteLine("CarId\t 品牌\t 颜色\t 宠物名");
        Console.WriteLine($"{car.Id}\t{car.Make}\t{car.Color}\t{car.PetName}");
        try
        {
            dal.DeleteCar(5);
            Console.WriteLine("汽车已删除。");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"发生异常：{ex.Message}");
        }
        dal.InsertAuto(new Car {Color="蓝色",Make="Pilot",PetName = "TowMonster"});
        list = dal.GetAllInventory();
        var newCar = list.First(x => x.PetName == "TowMonster");
        Console.WriteLine(" ************** 新车 ************** ");
        Console.WriteLine("CarId\t 品牌\t 颜色\t 宠物名");
        Console.WriteLine($"{newCar.Id}\t{newCar.Make}\t{newCar.Color}\t{newCar.PetName}");
        dal.DeleteCar(newCar.Id);
        var petName = dal.LookUpPetName(car.Id);
        Console.WriteLine(" ************** 新车 ************** ");
        Console.WriteLine($"汽车宠物名：{petName}");
        Console.Write("按回车键继续...");
        Console.ReadLine();
    }
}
```

## 理解数据库事务

让我们通过探讨数据库事务的概念来结束对 ADO.NET 的研究。简而言之，`事务`是一组数据库操作，它们必须`全部`成功或`全部`失败，作为一个整体单元。可以想象，事务对于确保表数据的安全、有效和一致至关重要。

当数据库操作涉及与多个表或多个存储过程（或数据库原子的组合）交互时，事务非常重要。经典的事务示例涉及在两个银行账户之间转移资金的过程。例如，如果你要将 500 美元从储蓄账户转入支票账户，则应以事务方式执行以下步骤：

1.  银行应从你的储蓄账户中扣除 500 美元。
2.  银行应将 500 美元存入你的支票账户。

如果资金从储蓄账户中扣除但未转入支票账户（由于银行方面的某些错误），那将是非常糟糕的事情，因为你会损失 500 美元！但是，如果这些步骤被封装在一个数据库事务中，DBMS 会确保所有相关步骤作为一个单一单元执行。如果事务的任何部分失败，整个操作将`回滚`到原始状态。另一方面，如果所有步骤都成功，则事务被`提交`。

**注意**

你可能在事务文献中熟悉 ACID 这个缩写。它代表了一个规范事务的四个关键属性：`原子性`（全有或全无）、`一致性`（数据在整个事务期间保持稳定）、`隔离性`（事务之间互不干扰）和`持久性`（事务被保存并记录日志）。

事实证明，.NET Core 平台以多种方式支持事务。本章将介绍 ADO.NET 数据提供程序的事务对象（对于 `Microsoft.Data.SqlClient`，是 `SqlTransaction`）。

除了 .NET 基类库中内置的事务支持外，还可以使用数据库管理系统的 SQL 语言。例如，你可以编写一个使用 `BEGIN TRANSACTION`、`ROLLBACK` 和 `COMMIT` 语句的存储过程。

### ADO.NET 事务对象的关键成员

我们将使用的所有事务都实现了 `IDbTransaction` 接口。回顾本章开头的内容，`IDbTransaction` 定义了以下几个成员：

```csharp
public interface IDbTransaction : IDisposable
{
    IDbConnection Connection { get; }
    IsolationLevel IsolationLevel { get; }
    void Commit();
    void Rollback();
}
```

请注意 `Connection` 属性，它返回一个引用，指向发起当前事务的连接对象（如你所见，你可以从给定的连接对象中获取一个事务对象）。当每个数据库操作都成功时，你可以调用 `Commit()` 方法。这样做会将所有待定的更改持久化到数据存储中。相反，如果在运行时发生异常，你可以调用 `Rollback()` 方法，该方法会通知数据库管理系统忽略所有待定的更改，从而保持原始数据不变。

**注意：** 事务对象的 `IsolationLevel` 属性允许你指定事务应如何积极地防范其他并行事务的活动。默认情况下，事务在提交之前是完全隔离的。

除了 `IDbTransaction` 接口定义的成员之外，`SqlTransaction` 类型还定义了一个名为 `Save()` 的额外成员，它允许你定义*保存点*。这个概念允许你将失败的事务回滚到指定的命名点，而不是回滚整个事务。本质上，当你使用 `SqlTransaction` 对象调用 `Save()` 时，你可以指定一个友好的字符串名称。当你调用 `Rollback()` 时，你可以将此名称作为参数传入，以执行有效的*部分回滚*。不带参数调用 `Rollback()` 将导致所有待定的更改被回滚。

## 向 `InventoryDAL` 添加事务方法

现在让我们看看如何以编程方式使用 ADO.NET 事务。首先，打开你之前创建的 `AutoLot.DAL` 代码库项目，并在 `InventoryDAL` 类中添加一个名为 `ProcessCreditRisk()` 的新公共方法，用于处理被认为有信用风险的客户。（请注意，此示例为避免实现复杂化而未使用参数化查询；然而，在生产级方法中，你应该使用此类查询。）

# 使用 ADO.NET 执行批量复制

在需要将大量记录加载到数据库的情况下，到目前为止展示的方法效率会相当低下。SQL Server 有一个名为*批量复制*的功能，专门为此场景设计，并且在 ADO.NET 中通过 `SqlBulkCopy` 类进行了封装。本章的这一部分将展示如何使用 ADO.NET 实现这一点。

## 探索 `SqlBulkCopy` 类

`SqlBulkCopy` 类有一个方法 `WriteToServer()`（以及其异步版本 `WriteToServerAsync()`），该方法处理记录列表并将数据写入数据库，其效率远高于编写一系列 `insert` 语句并通过 `Command` 对象执行它们。`WriteToServer` 的重载方法接受 `DataTable`、`DataReader` 或 `DataRow` 数组。

为了与本章主题保持一致，你将使用 `DataReader` 版本。为此，你需要创建一个自定义数据读取器。

## 创建自定义数据读取器

你希望自定义数据读取器是通用的，并能保存要导入的模型列表。首先，在 `AutoLot.DAL` 项目中创建一个名为 `BulkImport` 的新文件夹，然后在该文件夹中创建一个名为 `IMyDataReader` 的新泛型接口，该接口实现 `IDataReader`，如下所示：

```csharp
public void ProcessCreditRisk(bool throwEx, int customerId)
{
OpenConnection();
// 首先，根据客户 ID 查找当前姓名。
string fName;
string lName;
var cmdSelect = new SqlCommand(
"Select * from Customers where Id = @customerId",
_sqlConnection);
SqlParameter paramId = new SqlParameter
{
ParameterName = "@customerId",
SqlDbType = SqlDbType.Int,
Value = customerId,
Direction = ParameterDirection.Input
};
cmdSelect.Parameters.Add(paramId);
using (var dataReader = cmdSelect.ExecuteReader())
{
if (dataReader.HasRows)
{
dataReader.Read();
fName = (string) dataReader["FirstName"];
lName = (string) dataReader["LastName"];
}
else
{
CloseConnection();
return;
}
}
cmdSelect.Parameters.Clear();
// 创建表示操作每一步的命令对象。
var cmdRemove = new SqlCommand(
"Delete from Customers where Id = @customerId",
_sqlConnection);
cmdRemove.Parameters.Add(paramId);
var cmdInsert = new SqlCommand(
"Insert Into CreditRisks (CustomerId,FirstName, LastName) Values(@customerId,@FirstName, @LastName)",
_sqlConnection);
SqlParameter parameterId2 = new SqlParameter
{
ParameterName = "@CustomerId",
SqlDbType = SqlDbType.Int,
Value = customerId,
Direction = ParameterDirection.Input
};
SqlParameter parameterFirstName = new SqlParameter
{
ParameterName = "@FirstName",
Value = fName,
SqlDbType = SqlDbType.NVarChar,
Size = 50,
Direction = ParameterDirection.Input
};
SqlParameter parameterLastName = new SqlParameter
{
ParameterName = "@LastName",
Value = lName,
SqlDbType = SqlDbType.NVarChar,
Size = 50,
Direction = ParameterDirection.Input
};
cmdInsert.Parameters.Add(parameterId2);
cmdInsert.Parameters.Add(parameterFirstName);
cmdInsert.Parameters.Add(parameterLastName);
// 我们将从连接对象中获取此事务。
SqlTransaction tx = null;
try
{
tx = _sqlConnection.BeginTransaction();
// 将命令登记到此事务中。
cmdInsert.Transaction = tx;
cmdRemove.Transaction = tx;
// 执行命令。
cmdInsert.ExecuteNonQuery();
cmdRemove.ExecuteNonQuery();
// 模拟错误。
if (throwEx)
{
throw new Exception("抱歉！数据库错误！事务失败...");
}
// 提交事务！
tx.Commit();
}
catch (Exception ex)
{
Console.WriteLine(ex.Message);
// 任何错误都将回滚事务。使用新的条件访问运算符检查是否为 null。
tx?.Rollback();
}
finally
{
CloseConnection();
}
}
```

在这里，你使用一个传入的 `bool` 参数来表示当你尝试处理违规客户时是否会抛出一个任意异常。这允许你模拟一个会导致数据库事务失败的不可预见情况。显然，这里这样做仅用于说明目的；一个真正的数据库事务方法不会允许调用者随意强制逻辑失败！

请注意，你使用了两个 `SqlCommand` 对象来表示你将启动的事务中的每一步。在根据传入的 `customerID` 参数获取客户的姓氏和名字后，你可以使用 `BeginTransaction()` 从连接对象中获取一个有效的 `SqlTransaction` 对象。接下来，也是最重要的一点，你必须通过将 `Transaction` 属性分配给你刚刚获取的事务对象来登记每个命令对象。如果你不这样做，`Insert`/`Delete` 逻辑将不会处于事务上下文中。

在每个命令上调用 `ExecuteNonQuery()` 之后，当且仅当 `bool` 参数的值为 `true` 时，你会抛出一个异常。在这种情况下，所有待定的数据库操作都会被回滚。如果你没有抛出异常，那么一旦你调用 `Commit()`，这两个步骤都将被提交到数据库表中。

## 测试你的数据库事务

选择你添加到 `Customers` 表中的一个客户（例如，Dave Benner，Id = 1）。接下来，在 `AutoLot.Client` 项目的 `Program.cs` 中添加一个名为 `MoveCustomer()` 的新方法。

```csharp
public static void MoveCustomer()
{
Console.WriteLine("***** 简单事务示例 *****\n");
// 一种允许事务成功或失败的简单方法。
bool throwEx = true;
Console.Write("是否要抛出异常 (Y 或 N): ");
var userAnswer = Console.ReadLine();
if (string.IsNullOrEmpty(userAnswer) || userAnswer.Equals("N",StringComparison.OrdinalIgnoreCase))
{
throwEx = false;
}
var dal = new InventoryDAL();
// 处理客户 1 – 输入要移动的客户的 ID。
dal.ProcessCreditRisk(throwEx, 1);
Console.WriteLine("检查 CreditRisk 表以查看结果");
Console.ReadLine();
}
```

如果你运行程序并选择抛出异常，你会发现该客户并未从 `Customers` 表中删除，因为整个事务已被回滚。但是，如果你没有抛出异常，你会发现该客户不再存在于 `Customers` 表中，而是被移到了 `CreditRisks` 表中。

## 表 21-7. `SqlBulkCopy` 中 `IDataReader` 的关键方法

```
using System.Collections.Generic;
using System.Data;
public interface IMyDataReader : IDataReader
{
    List Records { get; set; }
}
```

接下来是实现自定义数据读取器的任务。正如你已经看到的，数据读取器有很多活动部件。对你来说，好消息是，对于 `SqlBulkCopy`，你只需要实现其中一部分。创建一个名为 `MyDataReader` 的新泛型类，并让它实现 `IMyDataReader`。添加两个构造函数和 `Records` 属性：

```
public sealed class MyDataReader : IMyDataReader
{
    public List Records { get; set; }
    public MyDataReader()
    {
    }
    public MyDataReader(List records) : this()
    {
        Records = records
    }
}
```

同时，将 `using` 语句更新为以下内容：

```
using System;
using System.Collections.Generic;
using System.Data;
using System.Linq;
using System.Reflection;
```

让 Visual Studio 或 Visual Studio Code 为你实现所有方法（或从以下代码中复制），你将获得自定义数据读取器的起点。此场景下需要实现的方法详见表 21-7。

| 方法 | 含义 |
| --- | --- |
| `Read` | 获取下一条记录；如果还有记录则返回 `true`，如果到达列表末尾则返回 `false` |
| `FieldCount` | 获取数据源中的字段总数 |
| `GetName` | 根据序号位置获取字段名称 |
| `GetOrdinal` | 根据字段名称获取序号位置 |
| `GetValue` | 根据序号位置获取字段值 |

从 `Read()` 方法开始，如果读取器位于列表末尾则返回 `false`，如果不在末尾则返回 `true`（并递增一个类级别的计数器）。添加一个类级别变量来保存 `List<T>` 的当前索引，并像这样更新 `Read()` 方法：

```
public class MyDataReader : IMyDataReader
{
    ...
    private int _currentIndex = -1;
    public bool Read()
    {
        if (_currentIndex + 1 >= Records.Count)
        {
            return false;
        }
        _currentIndex++;
        return true;
    }
}
```

每个 `get` 方法和 `FieldCount` 方法都需要对要加载的特定模型有深入了解。`GetValue()` 方法的一个示例（使用 `Car` 模型）如下：

```
public object GetValue(int i)
{
    Car currentRecord = Records[_currentIndex] as Car;
    switch (i)
    {
        case 0: return currentRecord.Id;
        case 1: return currentRecord.Color;
        case 2: return currentRecord.Make;
        case 3: return currentRecord.PetName;
        default: return string.Empty;
    }
}
```

数据库只有四个表，但这意味着你仍然需要四种数据读取器的变体。想象一下，如果你有一个真正的生产数据库，有更多的表！你可以使用反射（在第 17 章中介绍）和 LINQ to Objects（在第 13 章中介绍）做得更好。

更新无参构造函数，以获取泛型类型的所有属性，并从这些属性创建一个 `Dictionary`。这个字典将每个属性的名称与其索引关联起来。同时添加两个类级别变量来保存构造函数中收集的值。添加的代码如下：

```
private readonly PropertyInfo[] _propertyInfos;
private readonly Dictionary _nameDictionary;
public MyDataReader()
{
    _propertyInfos = typeof(T).GetProperties();
    _nameDictionary = _propertyInfos
        .Select((x, index) => new { x.Name, index })
        .ToDictionary(pair => pair.Name, pair => pair.index);
}
```

现在，可以使用反射信息以通用方式实现以下方法：

```
public int FieldCount => _propertyInfos.Length;
public string GetName(int i)
    => i >= 0 && i < _propertyInfos.Length ? _propertyInfos[i].Name : string.Empty;
public int GetOrdinal(string name)
    => _nameDictionary.ContainsKey(name) ? _nameDictionary[name] : -1;
public object GetValue(int i)
    => _propertyInfos[i].GetValue(Records[_currentIndex]);
```

其余必须存在（但无需实现）的方法在此列出以供参考：

# 批量复制实现

```csharp
public string GetDataTypeName(int i) => throw new NotImplementedException();
public Type GetFieldType(int i) => throw new NotImplementedException();
public int GetValues(object[] values) => throw new NotImplementedException();
public bool GetBoolean(int i) => throw new NotImplementedException();
public byte GetByte(int i) => throw new NotImplementedException();
public long GetBytes(int i, long fieldOffset, byte[] buffer, int bufferoffset, int length)
=> throw new NotImplementedException();
public char GetChar(int i) => throw new NotImplementedException();
public long GetChars(int i, long fieldoffset, char[] buffer, int bufferoffset, int length)
=> throw new NotImplementedException();
public Guid GetGuid(int i) => throw new NotImplementedException();
public short GetInt16(int i) => throw new NotImplementedException();
public int GetInt32(int i) => throw new NotImplementedException();
public long GetInt64(int i) => throw new NotImplementedException();
public float GetFloat(int i) => throw new NotImplementedException();
public double GetDouble(int i)  => throw new NotImplementedException();
public string GetString(int i) => throw new NotImplementedException();
public decimal GetDecimal(int i) => throw new NotImplementedException();
public DateTime GetDateTime(int i) => throw new NotImplementedException();
public IDataReader GetData(int i) => throw new NotImplementedException();
public bool IsDBNull(int i) => throw new NotImplementedException();
object IDataRecord.this[int i] => throw new NotImplementedException();
object IDataRecord.this[string name] => throw new NotImplementedException();
public void Close() => throw new NotImplementedException();
public DataTable GetSchemaTable() => throw new NotImplementedException();
public bool NextResult() => throw new NotImplementedException();
public int Depth { get; }
public bool IsClosed { get; }
public int RecordsAffected { get; }
```

### 执行批量复制

在 `BulkImport` 文件夹中添加一个名为 `ProcessBulkImport.cs` 的新 `public static` 类。在文件顶部添加以下 using 语句：

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.Linq;
using Microsoft.Data.SqlClient;
```

添加用于处理打开和关闭连接的代码（类似于 `InventoryDAL` 类中的代码），如下所示：

```csharp
private const string ConnectionString =
@"Data Source=.,5433;User Id=sa;Password=P@ssw0rd;Initial Catalog=AutoLot";
private static SqlConnection _sqlConnection = null;
private static void OpenConnection()
{
_sqlConnection = new SqlConnection
{
ConnectionString = ConnectionString
};
_sqlConnection.Open();
}
private static void CloseConnection()
{
if (_sqlConnection?.State != ConnectionState.Closed)
{
_sqlConnection?.Close();
}
}
```

`SqlBulkCopy` 类需要指定名称（以及架构，如果不同于 `dbo`）来处理记录。创建新的 `SqlBulkCopy` 实例（传入连接对象）后，设置 `DestinationTableName` 属性。然后，创建一个包含待批量复制列表的自定义数据读取器的新实例，并调用 `WriteToServer`。`ExecuteBulkImport` 方法如下所示：

```csharp
public static void ExecuteBulkImport(IEnumerable records, string tableName)
{
OpenConnection();
using (SqlConnection conn = _sqlConnection)
{
SqlBulkCopy bc = new SqlBulkCopy(conn)
{
DestinationTableName = tableName
};
var dataReader = new MyDataReader(records.ToList());
try
{
bc.WriteToServer(dataReader);
}
catch (Exception ex)
{
//此处应进行相应处理
}
finally
{
CloseConnection();
}
}
}
```

### 测试批量复制

回到 `AutoLot.Client` 项目，在 `Program.cs` 中添加以下 using 语句：

```csharp
using AutoLot.DAL.BulkImport;
```

在 `Program.cs` 中添加一个名为 `DoBulkCopy.cs` 的新方法。创建一个 `Car` 对象列表，并将其（以及表名）传递给 `ExecuteBulkImport` 方法。其余代码显示批量复制的结果：

```
public static void DoBulkCopy()
{
    Console.WriteLine(" ************** 执行批量复制 ************** ");
    var cars = new List
    {
        new Car() {Color = "Blue", Make = "Honda", PetName = "MyCar1"},
        new Car() {Color = "Red", Make = "Volvo", PetName = "MyCar2"},
        new Car() {Color = "White", Make = "VW", PetName = "MyCar3"},
        new Car() {Color = "Yellow", Make = "Toyota", PetName = "MyCar4"}
    };
    ProcessBulkImport.ExecuteBulkImport(cars, "Inventory");
    InventoryDAL dal = new InventoryDAL();
    var list = dal.GetAllInventory();
    Console.WriteLine(" ************** 所有汽车 ************** ");
    Console.WriteLine("CarId\tMake\tColor\tPet Name");
    foreach (var itm in list)
    {
        Console.WriteLine(
            $"{itm.Id}\t{itm.Make}\t{itm.Color}\t{itm.PetName}");
    }
    Console.WriteLine();
}
```

虽然添加四辆新车并不能体现使用 `SqlBulkCopy` 类的工作优势，但想象一下尝试加载数千条记录的场景。我曾为客户做过这样的操作，加载时间仅需几秒钟，而逐条循环处理每条记录则需要数小时！与 .NET 中的一切一样，这只是工具箱中的另一个工具，在最适合的时候使用。

## 总结

ADO.NET 是 .NET Core 平台的原生数据访问技术。在本章中，你首先学习了数据提供程序的作用，它们本质上是几个抽象基类（位于 `System.Data.Common` 命名空间）和接口类型（位于 `System.Data` 命名空间）的具体实现。你还了解到，可以使用 ADO.NET 数据提供程序工厂模型构建与提供程序无关的代码库。

你还学习了如何使用连接对象、事务对象、命令对象和数据读取器对象来执行选择、更新、插入和删除记录的操作。此外，请记住，命令对象支持内部参数集合，你可以使用它为 SQL 查询添加一些类型安全性；这在触发存储过程时也非常有用。

接下来，你学习了如何使用事务保护数据操作代码，并在本章末尾介绍了如何使用 `SqlBulkCopy` 类通过 ADO.NET 将大量数据加载到 SQL Server 中。