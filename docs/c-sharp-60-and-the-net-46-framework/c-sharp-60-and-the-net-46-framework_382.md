# 断开连接层与 ADO.NET 数据提供程序

*断开连接层*（你将在第 22 章中了解更多）允许你操作一组包含在`DataSet`中的`DataTable`对象，这些对象作为外部数据的客户端副本。当你使用相关的数据适配器对象获取`DataSet`时，连接会自动为你打开和关闭。正如你所料，这种方法有助于快速为其他调用者释放连接，并大大提高了系统的可扩展性。

调用者收到`DataSet`后，能够遍历和操作其内容，而无需承担网络流量的开销。此外，如果调用者希望将更改提交回数据存储，则使用数据适配器（结合一组 SQL 语句）来更新数据源；此时，连接会重新打开以进行数据库更新，然后立即再次关闭。

最后，在第 23 章中，你将了解一个名为*Entity Framework*（EF）的数据访问 API。使用 EF，你可以通过封装了许多底层数据库细节的客户端对象与关系数据库进行交互。此外，EF 编程模型允许你使用强类型的 LINQ 查询（采用 LINQ to Entities 的语法）与关系数据库进行交互。

## 理解 ADO.NET 数据提供程序

ADO.NET 不提供一组与多个数据库管理系统（DBMS）通信的单一对象集。相反，ADO.NET 支持多个*数据提供程序*，每个提供程序都针对与特定 DBMS 交互进行了优化。这种方法的首要好处是，你可以针对特定数据提供程序进行编程，以访问特定 DBMS 的任何独特功能。第二个好处是，特定的数据提供程序可以直接连接到目标 DBMS 的底层引擎，而无需中间映射层。

简而言之，数据提供程序是在给定命名空间中定义的一组类型，这些类型知道如何与特定类型的数据源进行通信。无论你使用哪个数据提供程序，每个提供程序都定义了一组提供核心功能的类类型。表 21-1 记录了一些核心通用类型、它们的基类（全部定义在`System.Data.Common`命名空间中）以及它们实现的关键接口（每个接口都定义在`System.Data`命名空间中）。

表 21-1. ADO.NET 数据提供程序的核心对象

![Table21-1](img/image01792.jpeg)

尽管这些核心类的具体名称在不同数据提供程序之间会有所不同（例如，`SqlConnection`与`OdbcConnection`），但每个类都派生自相同的基类（对于连接对象来说是`DbConnection`），并实现相同的接口（例如，`IDbConnection`）。鉴于此，你可以正确地假设，一旦你学会了如何使用一个数据提供程序，其他提供程序的使用就会变得非常简单。

![Image](img/image01664.jpeg) **注意** 当你在 ADO.NET 中引用连接对象时，实际上引用的是一个特定的`DbConnection`派生类型；并没有一个字面名为*Connection*的类。同样的概念也适用于*命令对象*、*数据适配器对象*等。按照命名约定，特定数据提供程序中的对象会以相关 DBMS 的名称作为前缀（例如，`SqlConnection`、`SqlCommand`和`SqlDataReader`）。

图 21-2 展示了 ADO.NET 数据提供程序的整体架构。请注意，该图说明了*客户端程序集*实际上可以是任何类型的 .NET 应用程序：控制台程序、Windows Forms 应用程序、WPF 应用程序、ASP.NET 网页、WCF 服务、Web API 服务、.NET 代码库等。

![9781484213339_Fig21-02.jpg](img/image01793.jpeg)

图 21-2. ADO.NET 数据提供程序提供对给定 DBMS 的访问

数据提供程序会提供除图 21-2 所示对象之外的其他类型；然而，这些核心对象定义了所有数据提供程序的通用基线。

## Microsoft 提供的 ADO.NET 数据提供程序

Microsoft 的 .NET 发行版附带了多个数据提供程序，包括用于 Oracle、SQL Server 以及 OLE DB/ODBC 样式连接性的提供程序。表 21-2 记录了每个 Microsoft ADO.NET 数据提供程序的命名空间和包含程序集。

表 21-2. Microsoft ADO.NET 数据提供程序

| 数据提供程序 | 命名空间 | 程序集 |
| --- | --- | --- |
| OLE DB | `System.Data.OleDb` | `System.Data.dll` |
| Microsoft SQL Server LocalDb | `System.Data.SqlClient` | `System.Data.dll` |
| ODBC | `System.Data.Odbc` | `System.Data.dll` |

![Image](img/image01664.jpeg) **注意** 虽然 .NET Framework 仍然附带 Oracle 提供程序，但建议使用 Oracle 提供的 Oracle Developer Tools for Visual Studio。事实上，如果你打开服务器资源管理器，选择新建连接，然后选择 Oracle 数据库，Visual Studio 会提示你使用 Oracle Data Tools，并提供一个可以下载它们的链接。

没有直接映射到 Jet 引擎（因此也没有映射到 Microsoft Access）的特定数据提供程序。如果你想与 Access 数据文件交互，可以使用 OLE DB 或 ODBC 数据提供程序。

OLE DB 数据提供程序由`System.Data.OleDb`命名空间中定义的类型组成，允许你访问支持经典基于 COM 的 OLE DB 协议的任何数据存储中的数据。你可以使用此提供程序与任何符合 OLE DB 的数据库进行通信，只需调整连接字符串的`Provider`部分即可。

然而，OLE DB 提供程序在后台与各种 COM 对象交互，这可能会影响应用程序的性能。总的来说，OLE DB 数据提供程序仅在你与未定义特定 .NET 数据提供程序的 DBMS 交互时才有用。但是，鉴于如今任何有价值的 DBMS 都应该有可下载的自定义 ADO.NET 数据提供程序，你应该将`System.Data.OleDb`视为一个在 .NET 4.6 世界中几乎没有用处的遗留命名空间。（随着 .NET 2.0 引入的数据提供程序工厂模型的出现，情况更是如此，你将在稍后了解这一点。）

![Image](img/image01664.jpeg) **注意** 有一种情况需要使用`System.Data.OleDb`的类型：当你需要与 Microsoft SQL Server 6.5 或更早版本通信时。`System.Data.SqlClient`命名空间只能与 Microsoft SQL Server 7.0 或更高版本通信。

Microsoft SQL Server 数据提供程序提供对 Microsoft SQL Server 数据存储的直接访问——并且*仅*针对 SQL Server 数据存储（7.0 及更高版本）。`System.Data.SqlClient`命名空间包含 SQL Server 提供程序使用的类型，并提供与 OLE DB 提供程序相同的基本功能。关键区别在于，SQL Server 提供程序绕过了 OLE DB 层，并带来了许多性能优势。Microsoft SQL Server 数据提供程序还允许你访问此特定 DBMS 的独特功能。

剩下的 Microsoft 提供的提供程序（`System.Data.Odbc`）提供对 ODBC 连接的访问。`System.Data.Odbc`命名空间中定义的 ODBC 类型通常仅在你需要与没有自定义 .NET 数据提供程序的给定 DBMS 通信时才有用。这是因为 ODBC 是一种广泛使用的模型，可提供对许多数据存储的访问。

## 关于 System.Data.OracleClient.dll 的说明



